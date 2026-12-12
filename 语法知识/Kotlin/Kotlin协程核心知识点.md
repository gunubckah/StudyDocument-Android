# Kotlin 协程核心知识点

## 一、协程是什么

**一句话：协程是可挂起/恢复的轻量级"线程任务"，用同步写法实现异步执行。**

- 挂起（suspend）时不阻塞线程，线程可去执行其他协程。
- 一个线程可跑成千上万个协程（轻量），线程切换由调度器管理。
- 核心价值：**用顺序代码解决回调地狱**。

```
回调写法:  getUser { user -> getOrders(user) { orders -> show(orders) } }
协程写法:  val user = getUser();  val orders = getOrders(user);  show(orders)
```

## 二、核心概念与流程

```
CoroutineScope（作用域，管理生命周期）
    └─ launch / async（构建器，创建协程）
         └─ suspend 函数（挂起点，可暂停不阻塞）
              └─ withContext(Dispatchers.IO)（切换线程）
```

| 概念 | 作用 | 关键点 |
|---|---|---|
| `CoroutineScope` | 管理协程生命周期 | 取消作用域 = 取消其所有协程 |
| `Job` | 协程句柄，可 cancel/join | 父子结构，父取消子全取消 |
| `suspend` | 标记可挂起函数 | 只能在协程或其他 suspend 函数中调用 |
| `Dispatchers` | 决定协程跑在哪个线程 | 见下表 |
| `CoroutineContext` | 协程上下文（Job + Dispatcher + 名字等） | 可用 `+` 组合 |

### Dispatchers 对比

| Dispatchers | 线程池 | 适用场景 |
|---|---|---|
| `Main` | 主线程 | UI 更新 |
| `IO` | 弹性线程池（默认64） | 磁盘、网络、数据库 |
| `Default` | CPU 核数个线程 | 计算、排序、解析 |
| `Unconfined` | 不固定 | 少用，仅特殊场景 |

## 三、launch vs async 对比

| 对比项 | `launch` | `async` |
|---|---|---|
| 返回值 | `Job`（无结果） | `Deferred<T>`（有结果） |
| 获取结果 | 无 | `await()` |
| 典型用途 | 发后不管（刷新 UI、写库） | 并发请求合并结果 |
| 异常时机 | 立即向上传播 | `await()` 时才传播 |

```kotlin
// 并发两个请求，总耗时 ≈ 最慢的那个（而非相加）
scope.launch {
    val a = async { fetchUser() }
    val b = async { fetchOrders() }
    show(a.await(), b.await())
}
```

## 四、CoroutineScope 详解：它是什么"作用域"

**它不是代码块意义上的作用域（不是 `{}` 花括号范围），而是"协程生命周期管理器"**——一个只含一个属性的接口：

```kotlin
public interface CoroutineScope {
    public val coroutineContext: CoroutineContext
}
```

### 三个关键问题

| 问题 | 答案 |
|---|---|
| 为什么需要它 | 协程启动后不会自己停止，必须有"负责人"在合适时机取消它们；**取消 Scope = 取消其所有协程** |
| "作用域"指什么 | 指**协程的存活边界**，不是变量可见范围：`scope.launch {}` 的协程归属该 scope，内部再 launch 的子协程归属父协程，形成一棵树——取消树根，整棵树全取消（结构化并发） |
| 怎么用 | Android 用现成的 `viewModelScope` / `lifecycleScope`；非 Android 场景自建 `CoroutineScope(Dispatchers.IO + SupervisorJob())`，用完 `scope.cancel()` |

### 自建示例

```kotlin
class Repository {
    // 自建作用域：SupervisorJob 使子协程异常互不波及
    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())

    fun loadData() = scope.launch { /* ... */ }

    fun destroy() {
        scope.cancel()   // 必须手动取消，否则协程泄漏
    }
}
```

### 常见误区

| 误区 | 正确做法 |
|---|---|
| 把 CoroutineScope 当成 `{}` 代码范围 | 它是对象，持有 context，管理归属其下的协程 |
| 用 `GlobalScope.launch` 图省事 | 进程级存活、永不取消 → 泄漏；用绑定生命周期的 scope |
| 忘记 cancel 自建 scope | 组件销毁时调用 `scope.cancel()` |
| 在 scope 外直接 `suspend` 函数 | suspend 函数必须在协程（即某个 scope 启动的协程）内调用 |

## 五、Job 与 SupervisorJob 详解

### 5.1 Job 是什么

**Job 是每个协程的"句柄"**：`launch` 返回它，代表一个协程任务的生命周期，可用于取消、等待、查询状态。每个协程有且仅有一个 Job；scope 里的 Job 是所有直接子协程 Job 的父节点。

### 5.2 Job 生命周期状态

```
New ──start()──▶ Active ──正常结束──▶ Completed
                   │
                   └─cancel()──▶ Cancelling ──子协程全部结束──▶ Cancelled
```

| 状态 | 含义 | 常用判断 |
|---|---|---|
| New | 已创建未启动（`launch(start = LAZY)`） | — |
| Active | 运行中 | `isActive == true` |
| Cancelling | 取消中（等待挂起点响应/子协程退出） | `isCancelled == true` |
| Cancelled / Completed | 已取消 / 正常完成 | `isCompleted == true` |

### 5.3 常用方法

| 方法 | 作用 | 说明 |
|---|---|---|
| `cancel()` | 取消协程 | **协作式**：只在挂起点生效，纯 CPU 循环需手动检查 `isActive` |
| `join()` | 挂起等待协程结束 | suspend 函数，只能在协程内调用 |
| `cancelAndJoin()` | 取消并等待退出 | 停止+收尾的标准写法 |
| `start()` | 启动 LAZY 协程 | 返回是否真正启动 |
| `invokeOnCompletion { }` | 结束时回调（含取消/异常） | 释放资源、打日志 |
| `children` | 获取子 Job | 遍历子协程 |

```kotlin
val job = scope.launch { repeat(1000) { i ->
    if (!isActive) return@launch      // CPU 密集任务需手动响应取消
    doWork(i)
} }
job.invokeOnCompletion { println("结束: $it") }  // it 为异常或 null
// 注意：cancelAndJoin() 应在收尾时机调用（如 onDestroy），
// 紧跟 launch 之后调用会"刚启动就取消"；join() 等自然完成，cancelAndJoin() 等退出完成
```

### 5.4 Job vs SupervisorJob 对比

| 对比项 | `Job()` | `SupervisorJob()` |
|---|---|---|
| 子协程异常传播 | 一个子失败 → **取消父 Job → 全部兄弟一起取消** | 子失败只取消自己，**兄弟不受影响** |
| 取消传播（向下） | 父取消 → 所有子取消 | 相同：父取消 → 所有子取消 |
| 父子关系（向上） | 子取消/失败通知父 | 相同 |
| 典型用途 | 整体性任务组（一损俱损） | 并列的独立任务（列表每项各自加载） |
| 对应作用域 | `coroutineScope { }` | `supervisorScope { }` |

```kotlin
// Job：一个失败全组取消
coroutineScope {
    launch { throw Exception("A 失败") }   // 导致
    launch { doLongWork() }                // B 也被取消
}

// SupervisorJob：各自独立
supervisorScope {
    launch { throw Exception("A 失败") }   // 只 A 取消
    launch { doLongWork() }                // B 正常跑完
}
```

### 5.5 父子 Job 传播规则速记

1. **向下**：父取消 → 所有子取消（两种 Job 都一样）。
2. **向上**：普通 Job 下子异常 → 父取消 → 兄弟全灭；SupervisorJob 下子异常不上传。
3. **async 的异常**不立即传播，在 `await()` 时抛出。
4. scope 的 `cancel()` 取消的是 scope 的 Job → 等效取消全部子协程。

## 六、作用域对比

| 作用域 | 生命周期绑定 | 用途 |
|---|---|---|
| `viewModelScope` | ViewModel 销毁时自动取消 | MVVM 中首选 |
| `lifecycleScope` | Activity/Fragment 生命周期 | UI 层协程 |
| `repeatOnLifecycle` | 指定状态（如 STARTED） | 收集 Flow 防泄漏 |
| `GlobalScope` | 进程级，不自动取消 | **慎用**，易泄漏 |

### 6.1 viewModelScope 的"销毁"具体指什么

自动取消不是魔法，是一条明确的调用链：

```
Activity/Fragment 真正销毁
  → ViewModelStore.clear()                    // 系统清空 ViewModel 存储
      → 每个 ViewModel.clear()                // ViewModel 内部方法
          → CloseableCoroutineScope.close()   // viewModelScope 的实现类
              → coroutineContext.cancel()     // 最终取消协程
          → onCleared() 回调                  // 可重写它做收尾
```

**触发 `ViewModelStore.clear()` 的具体场景：**

| 场景 | ViewModel 是否销毁（协程是否取消） | 原因 |
|---|---|---|
| Activity `finish()` 后走到 `onDestroy()` | ✅ 取消 | `isFinishing == true`，永久退出 |
| Fragment 走到 `onDestroy()`（被移除/返回键弹出） | ✅ 取消 | Fragment 永久销毁 |
| **屏幕旋转等配置变更** | ❌ **不取消** | ViewModel 跨配置变更存活，这正是设计目的 |
| Fragment 仅 `onDestroyView()`（如进返回栈） | ❌ 不取消 | View 销毁但实例还在，ViewModel 继续存活 |
| 手动调用 `viewModelStore.clear()`（少见） | ✅ 取消 | Owner 主动清理 |

**关键区分**：判断标准是 `isFinishing` / Fragment 是否**永久销毁**，而不是"onDestroy 被调用"——旋转屏幕也会走 `onDestroy`，但 ViewModel 不销毁、协程不取消。

## 七、异常处理

| 机制 | 说明 |
|---|---|
| `try/catch` | 包住 suspend 调用即可捕获 |
| `CoroutineExceptionHandler` | launch 顶层兜底 |
| `supervisorScope` / `SupervisorJob` | 子协程异常不波及兄弟协程 |
| `async` 异常 | 在 `await()` 处抛出，需 try/catch 包 await |

**规则**：普通 `Job` 下，一个子协程异常会取消整个父作用域；`SupervisorJob` 下各子协程独立。

## 八、挂起原理（简版）

- `suspend` 函数编译后多一个 `Continuation` 参数（回调的语法糖）。
- 编译器把函数体按挂起点切成状态机（CPS 变换），挂起时保存状态、返回；恢复时从断点继续。
- **挂起 ≠ 阻塞**：挂起时释放线程，阻塞时线程干等。

## 九、挂起原理详解：CPS 状态机逐行解析

编译器把"能暂停的函数"改写成"靠 label 记住执行到哪、靠 state 对象记住局部变量"的普通函数。

### 状态机骨架代码

```kotlin
fun fetchData(cont: Continuation<String>): Any? {
    val state = cont as FetchDataState      // 恢复时，cont 就是上次存好的状态机对象
    when (state.label) {
        0 -> {                               // 状态 0：首次调用
            state.label = 1
            state.api.get(state)             // 挂起点 1：发起请求并挂起
        }
        1 -> {                               // 状态 1：挂起点 1 已恢复
            val resp = state.result as String
            state.label = 2
            parse(resp, state)               // 挂起点 2：发起解析并挂起
        }
        2 -> {                               // 状态 2：挂起点 2 已恢复
            cont.resume(state.result as String)  // 完成，交回最终结果
        }
    }
    return COROUTINE_SUSPENDED               // 告诉调度器：协程已挂起
}
// 局部变量存入 state 字段 + 挂起点"记忆"数据
```

### 逐行含义

| 代码 | 含义 |
|---|---|
| `cont: Continuation<String>` 参数 | 编译器给 suspend 函数追加的"接下来怎么办"回调；返回值变 `Any?`（真结果或挂起标记） |
| `cont as FetchDataState` | 首次调用时 cont 是外部回调；**恢复时** cont 就是上次自己传出去的 state，强转取回 label 和局部变量 |
| `when (state.label)` | label 是"程序计数器"：记录执行到哪个挂起点，恢复时从对应分支继续 |
| `state.label = 1` | **先改 label 再挂起**——预约恢复后的入口，防止恢复时重走分支 0 |
| `state.api.get(state)` | 发起请求，把 state（自己）作为 Continuation 传给下游；下游完成后回调 `state.resume()` 重新进入本函数 |
| `val resp = state.result as String` | 分支 1：从 state 取回下游送来的结果 |
| `cont.resume(...)` | 分支 2：全部挂起完成，把最终结果交还调用链 |
| `return COROUTINE_SUSPENDED` | 约定值：告诉调用方"本次没有产出结果，我挂起了"，线程随即释放 |
| 局部变量存入 state | `resp` 等跨挂起点变量被提升为 state 字段，挂起后"记忆"不丢 |

### 完整生命周期

```
首次调用 fetchData(cont)
  → 分支 0：label 改为 1，发起 api.get(state)
  → 返回 COROUTINE_SUSPENDED，线程释放
      ……网络返回……
  → 回调 state.resume(result) → 再次进入 fetchData(state)
  → 分支 1：取出 result，label 改为 2，发起 parse(resp, state)
  → 又返回 COROUTINE_SUSPENDED
      ……解析完成……
  → 再次 resume → fetchData(state)
  → 分支 2：cont.resume(最终结果)，流程结束
```

### 关键澄清：`parse(resp, state)` 是"发起"还是"解析完成"？

**两个都对，但发生在不同时间点**——它不是普通函数调用：

| 时刻 | 发生的事 |
|---|---|
| T1（分支 1 内，立刻） | ① 启动解析工作（把 resp 和 state 传给 parse）；② parse 返回挂起标记，本函数也挂起，**线程释放**。此刻解析**未完成**，只是"发起"了 |
| T2（将来，解析完成后） | parse 回调 `state.resume(结果)` → 重新进入 fetchData → 命中分支 2，此刻才从 `state.result` **拿到解析结果** |

| 普通函数调用 | suspend 函数调用 |
|---|---|
| 调用 → 执行 → 返回结果 → 继续下一行 | 调用 → 执行到内部挂起点 → return 挂起标记 → 本函数也挂起 |
| 结果在返回值里 | 结果将来通过 `state.result` + resume 送回 |
| 线程一直占着 | 线程立刻释放 |

**注释含义对照**：
- "走到挂起点 2" = 执行位置到达 `parse(...)` 这个 suspend 调用，即将/已经挂起（T1）
- "解析" = parse 的实际计算，T1 启动、T2 才完成

**一句话**：`parse(resp, state)` 是"发起解析并挂起等待"，不是"解析完成"；真正拿到结果是恢复后进入分支 2、从 `state.result` 取出的那一刻。

### 9.5 无栈协程：栈帧如何被状态机对象替代

**Kotlin 协程是无栈协程（stackless）**：协程不拥有自己的调用栈，挂起时当前栈帧直接返回销毁，执行现场全部转移到**堆上的状态机对象**（Continuation 实现）里。

**栈帧内容 → 状态机对象的替代关系：**

| 栈帧里的东西 | 状态机对象里的替代物 |
|---|---|
| 局部变量（如 `resp`） | state 的字段（如 `state.result`） |
| 程序计数器（执行到哪行） | `state.label` |
| 返回后继续执行的机制 | resume 重新调用函数，走 `when` 对应分支 |

**有栈 vs 无栈协程对比：**

| 对比项 | 有栈协程（Stackful） | 无栈协程（Stackless，Kotlin） |
|---|---|---|
| 代表 | Go goroutine、Boost.Context、Kilim | Kotlin、C++20 coroutine、Rust async |
| 挂起位置 | 任意函数层（深层普通函数可直接挂起） | 只能在 suspend 函数内的挂起点 |
| 实现方式 | 保留/切换独立栈（分配在堆上） | 编译器 CPS 变换 + 状态机对象 |
| 局部变量存放 | 自己的栈里 | 堆上 Continuation 对象的字段 |
| 挂起开销 | 保存/恢复整个栈上下文，较重 | 只保存被提升的变量，极轻 |
| 侵入性 | 无需标记函数（Go 无 suspend 关键字） | 挂起必须逐层标 `suspend`（"函数染色"） |
| 恢复方式 | 恢复栈指针，从原位置继续 | 重新调用函数，从 label 分支继续 |

**为什么 Kotlin 选无栈**：挂起成本极低（不复制栈）、与 JVM 现有机制兼容、编译期即可确定挂起点；代价是 `suspend` 必须从协程一路标到调用链。

## 十、超时控制：withTimeout 与 withTimeoutOrNull

| 对比项 | `withTimeout` | `withTimeoutOrNull` |
|---|---|---|
| 超时行为 | 抛 `TimeoutCancellationException` | 返回 `null` |
| 返回类型 | `T` | `T?` |
| 适用场景 | 超时属于异常，应让上层感知 | 超时是正常分支，用 null 走降级逻辑 |

```kotlin
// withTimeout：超时当异常处理
try {
    val data = withTimeout(3000) { fetch() }
} catch (e: TimeoutCancellationException) { /* 超时处理 */ }

// withTimeoutOrNull：超时当正常分支
val data = withTimeoutOrNull(3000) { fetch() } ?: defaultData
```

**要点：**

1. 超时的本质 = **取消协程**：`TimeoutCancellationException` 是 `CancellationException` 的子类，不是 Error。
2. 取消中的协程再调用挂起函数会立即抛异常，`finally` 清理若含挂起操作必须包 `withContext(NonCancellable)`：

```kotlin
try {
    withTimeout(1000) { openFile(); delay(5000) }
} finally {
    withContext(NonCancellable) {   // 让清理代码无视取消状态执行完
        closeFile()
    }
}
```

3. 超时后代码停在下一个挂起点（协作式），不是任意位置立即中断。
4. 嵌套 `withTimeout` 时，内层超时异常会被外层当作自己的超时处理，需注意区分。

## 十一、协程 vs 线程对比

| 对比项 | 线程 | 协程 |
|---|---|---|
| 调度 | 操作系统内核调度 | Kotlin 库/用户态调度 |
| 创建开销 | 大（MB 级栈） | 极小（可上万并发） |
| 切换成本 | 内核态切换，昂贵 | 用户态挂起/恢复，廉价 |
| 阻塞 | 阻塞线程 | 挂起不阻塞线程 |
| 通信 | 锁、并发容器 | 通道 Channel / Flow、结构化并发 |

## 十二、要点速记

1. 协程 = 挂起不阻塞线程的轻量并发方案。
2. `launch` 发后不管，`async` 要结果；并发用 `async + await`。
3. 线程切换用 `withContext(Dispatchers.IO)`，不要手动 new 线程。
4. 作用域决定生命周期：Android 中用 `viewModelScope`，禁用 `GlobalScope`。
5. 结构化并发：父作用域取消，所有子协程自动取消，防泄漏。
6. 多个子协程需独立存活时用 `SupervisorJob`。
7. suspend 函数 = 编译器生成的状态机：label 定位断点 + state 保存现场 + COROUTINE_SUSPENDED 报告挂起。
8. CoroutineScope 是协程生命周期管理器（存活边界），不是代码块作用域；自建 scope 必须记得 cancel。
9. `cancel()` 是协作式的：只在挂起点生效，CPU 密集循环需手动检查 `isActive`。
10. Job：一个子失败全组取消；SupervisorJob：子失败只影响自己，兄弟照常运行。
11. viewModelScope 的取消链：真正销毁 → `ViewModelStore.clear()` → `ViewModel.clear()` → scope close → cancel；屏幕旋转不触发。
12. Kotlin 是无栈协程：挂起时栈帧销毁，现场（局部变量+执行位置）存到堆上状态机对象，恢复时重建。
13. `withTimeout` 超时抛 `TimeoutCancellationException`（本质是取消）；`withTimeoutOrNull` 超时返回 null；取消清理用 `withContext(NonCancellable)`。
