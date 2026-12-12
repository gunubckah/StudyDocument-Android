# Android Service 原理深度解析

> 一句话：Service 是"**没有界面的组件 + 一个由 AMS 托管的状态机**"。它不创建线程、不脱离进程，所有生命周期回调都在主线程执行。
> 主线：破除误解 → 生命周期 → startService 链路 → bindService 链路 → 销毁判定 → 重启策略 → 前台服务 → 后台限制 → 进程优先级 → 跨进程 → 源码索引 → 坑位

## 〇、全景

```
┌─────────────────────────── App 进程 ───────────────────────────┐
│  Service 对象（每进程每组件唯一）                                 │
│    ├─ 跑在 ActivityThread 的主线程（Main Looper）                │
│    ├─ 由 LoadedApk 反射实例化，Service.attach() 注入上下文        │
│    └─ 生命周期完全由 AMS 通过 Binder 驱动，App 自己不能"手动创建"  │
└───────────────▲─────────────────────────────┬──────────────────┘
                │ ApplicationThread (Binder)  │ IActivityManager (Binder)
                │ scheduleCreateService…      │ startService / bindService…
┌───────────────┴─────────────────────────────▼──────────────────┐
│  system_server：AMS → ActiveServices                            │
│    ServiceRecord      每个 Service 组件的全局记录（状态机真正所在）│
│    IntentBindRecord   每个 Intent 的绑定记录（缓存 IBinder）      │
│    ConnectionRecord   每个客户端的连接（引用计数单位）             │
│    ServiceMap         当前进程里活着的 Service（token → 实例）     │
└───────────────▲────────────────────────────────────────────────┘
                │ oom_adj / procState
         LMKD / 进程管理：服务进程按优先级被杀或保留
```

**关键认知：Service 的"生命周期"不是对象自己的状态，而是 AMS 里 `ServiceRecord` 的状态。** App 侧只负责在收到指令时回调对应方法，真正的判活、保活、重启、销毁决策都在 system_server。

---

## 一、先破除四个误解

| 误解 | 事实 | 依据 |
|---|---|---|
| Service 是后台线程 | Service 与线程无关，默认跑在宿主进程主线程 | `handleCreateService` 在 ActivityThread 主线程执行 `onCreate` |
| Service 会自动在后台运行 | Android 8.0 起后台应用 `startService` 直接抛 `IllegalStateException` | 后台执行限制 |
| 多次 `startService` 会创建多个实例 | 同一进程内同名组件只有一个实例，`onCreate` 只调一次，`onStartCommand` 调多次 | `ServiceMap` 以 token 为键 |
| `bindService` 一定启动服务 | 不带 `BIND_AUTO_CREATE` 且服务未运行时，绑定失败返回 false | `bindServiceLocked` 判定 |

**为什么"Service 不是线程"这件事经常被搞错**：调用方写 `startService()` 后立即返回，耗时逻辑看起来"没卡 UI"，其实是因为 `startService` 本身只是往 AMS 发了一次 Binder 调用——耗时逻辑如果写在 `onStartCommand` 里，一样卡主线程，主线程超过 20s（前台服务）/200s（后台服务）没处理完就是 ANR。

| 概念 | 是什么 | 谁创建 | 生命周期 |
|---|---|---|---|
| 组件 Service | 一个 `android.app.Service` 子类实例 | 系统反射创建 | 由 AMS 驱动 |
| 线程 | CPU 执行流 | `new Thread()` / 线程池 | 自己管理 |
| 进程 | 隔离的地址空间 | Zygote fork | 由系统管理 |

---

## 二、一个实例，三条生命周期路径

```
                     ┌─────────────────┐
   startService ────► │    onCreate()   │ ◄──── bindService（首个客户端 + AUTO_CREATE）
                     └────────┬────────┘
                              │
              ┌───────────────┴────────────────┐
   onStartCommand(intent, flags, startId)   onBind(intent) → IBinder
              │  （每次 start 都回调）          │  （每个不同 Intent 只回调一次）
              ▼                                ▼
        ┌──────────────────────────────────────────┐
        │              Running                     │
        └───┬──────────────────────────┬───────────┘
            │ stopSelf()/stopService() │ 最后一个客户端 unbindService()
            │                          │ onUnbind(intent) → Boolean
            │                          ▼
            │                   ┌──────────────┐
            │                   │   Unbound    │  onRebind()（若 onUnbind 返回 true）
            │                   └──────┬───────┘
            ▼                          ▼
        ┌──────────────────────────────────────────┐
        │            onDestroy()                   │
        └──────────────────────────────────────────┘
```

三种典型形态：

| 形态 | 触发 | 存活条件 | 典型用途 |
|---|---|---|---|
| 启动式（started） | `startService` / `startForegroundService` | 直到 `stopSelf` / `stopService` | 下载、播放、常驻任务 |
| 绑定式（bound） | `bindService` | 直到最后一个客户端解绑 | 与界面交互的本地服务、AIDL 远程服务 |
| 混合式 | 先 start 再 bind | 两个条件**同时**不满足才销毁 | 音乐播放器（前台 + 通知控制） |

---

## 三、生命周期回调全表

| 回调 | 触发时机 | 调用次数 | 线程 | 要点 |
|---|---|---|---|---|
| `onCreate()` | 实例创建后、任何业务回调之前 | 整个生命周期 **1 次** | 主线程 | 只做轻量初始化；此处拿不到 Intent 参数 |
| `onStartCommand(intent, flags, startId)` | 每次 `startService` / `startForegroundService` | **多次** | 主线程 | `startId` 单调递增；返回值决定被杀后是否重启 |
| `onBind(intent)` | 某 **Intent** 首次需要绑定且实例已创建 | 每个不同 Intent **1 次**（不是每次 bind） | 主线程 | 返回 IBinder；返回 null 表示不支持绑定 |
| `onUnbind(intent)` | **最后一个**使用该 Intent 的客户端解绑 | 每个 Intent 1 次，可多次触发 | 主线程 | 返回值决定要不要 `onRebind` |
| `onRebind(intent)` | 已 `onUnbind` 且曾返回 true，再次被绑定 | 多次 | 主线程 | 通常用来恢复被 `onUnbind` 释放的资源 |
| `onDestroy()` | 实例销毁前 | **1 次** | 主线程 | 清理线程、注销监听、释放 wake lock |
| `onTaskRemoved(intent)` | 用户从最近任务划掉宿主任务 | 多次 | 主线程 | 需 `android:stopWithTask="false"`（默认） |
| `onTrimMemory(level)` | 系统内存紧张 | 多次 | 主线程 | 释放可重建的缓存 |
| `onLowMemory()` | 内存极低（老接口） | 多次 | 主线程 | 已被 `onTrimMemory` 取代 |
| `onConfigurationChanged(newConfig)` | 全局配置变更 | 多次 | 主线程 | Service 也实现 `ComponentCallbacks2` |

**两个高频误解纠正：**

- `onBind` 不是"每次 bindService 都调"。AMS 用 `Intent.FilterComparison` 作为 key 缓存已发布的 IBinder，同一个 Intent 的第二个客户端直接拿缓存，`onBind` 不会重入；换一个不同 Intent 才会再调一次。
- `onUnbind` 不是只调一次。它按"该 Intent 的最后一个客户端解绑"触发，服务被绑定/解绑多轮就能触发多次。

---

## 四、startService 全链路

### 4.1 时序

```
App 进程                          system_server(AMS/ActiveServices)         App 进程(主线程)
────────                          ────────────────────────────────         ────────────────
Context.startService(intent)
  └─ ContextImpl.startServiceCommon
       └─ IActivityManager.startService ──Binder──►
                                    AMS.startService
                                      └─ ActiveServices.startServiceLocked
                                           ├─ resolveService（查 PackageManager）
                                           ├─ 后台限制校验（Android 8.0+）
                                           ├─ 取/建 ServiceRecord
                                           └─ bringUpServiceLocked
                                                ├─ 进程没起 → startProcessLocked
                                                └─ 进程已 attach → realStartServiceLocked
                                                     └─ app.thread.scheduleCreateService ──►
                                                                                      handleCreateService
                                                                                        ├─ 反射 newInstance
                                                                                        ├─ Service.attach(...)
                                                                                        ├─ onCreate()
                                                                                        └─ ServiceMap.put(token, svc)
                                     ◄── serviceDoneExecuting(token, CREATE) ──────────
                                                └─ sendServiceArgsLocked
                                                     └─ scheduleServiceArgs ──────────►
                                                                                      handleServiceArgs
                                                                                        └─ onStartCommand(intent, flags, startId)
                                     ◄── serviceDoneExecuting(token, START, startId) ──
```

### 4.2 关键点

| 环节 | 说明 |
|---|---|
| `onCreate` 只一次 | `realStartServiceLocked` 只在 `ServiceRecord` 没有运行实例时走；后续 start 直接进 `sendServiceArgsLocked` |
| `startId` 单调递增 | 每次 start 分配一个新 id，用来配合 `stopSelf(startId)` 做"处理完最后一条请求再停" |
| 进程未启动会先拉进程 | `startProcessLocked` 走 Zygote fork，再 `bindApplication`，然后 `realStartServiceLocked` |
| 主线程串行 | `scheduleCreateService`、`scheduleServiceArgs` 都投递到主线程 Handler，天然串行，不用加锁 |

### 4.3 `stopSelf(startId)` 为什么要带 id

```kotlin
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    threadPool.execute {
        handle(intent)          // 后台处理
        stopSelf(startId)       // 只停"我处理的那一次"对应的服务
    }
    return START_NOT_STICKY
}
```

不带参数的 `stopSelf()` 会把服务停掉，即使后面又来了新的 start 请求——典型竞态：请求 A 处理完调用 `stopSelf()`，此时请求 B 刚入队，服务被销毁，B 丢失。`stopSelf(startId)` 内部比较 `startId == getLastStartId()`，只有确认自己是最新一条请求时才停。

---

## 五、bindService 全链路

### 5.1 时序

```
客户端进程                         AMS/ActiveServices                  服务进程(主线程)
──────────                         ────────────────                    ────────────────
bindService(intent, conn, flags)
  └─ ContextImpl.bindServiceCommon
       ├─ LoadedApk.getServiceDispatcher
       │    └─ 把 ServiceConnection 包成 IServiceConnection（InnerConnection）
       └─ IActivityManager.bindService ──►
                                  bindServiceLocked
                                    ├─ retrieveServiceLocked（+ 权限校验）
                                    ├─ BIND_AUTO_CREATE → bringUpServiceLocked
                                    ├─ 建 ConnectionRecord（引用计数 +1）
                                    └─ requestServiceBindingLocked
                                         └─ scheduleBindService ─────────►
                                                                     handleBindService
                                                                       ├─ onBind(intent)
                                                                       └─ publishService(token, binder)
                                  ◄── publishServiceLocked ────────────
                                    ├─ 缓存到 IntentBindRecord（IBinder）
                                    └─ 遍历 bindings 中匹配的连接
                                         └─ conn.connected(name, binder) ──►
                                                                     InnerConnection.connected
                                                                       └─ post 到主线程
                                                                         onServiceConnected(name, binder)
```

### 5.2 三个核心数据结构

| 结构 | 粒度 | 作用 |
|---|---|---|
| `ServiceRecord` | 每个 Service 组件 | 全局状态：`startRequested`、`isForeground`、`bindings`、`connections`、`app` 进程 |
| `IntentBindRecord` | 每个 Intent（FilterComparison） | 缓存 `binder`、`requested`、`hasBound`、`doRebind` |
| `ConnectionRecord` | 每个客户端连接 | 绑定引用计数的单位；持有 `IServiceConnection` 与服务端 `IBinder` |

**引用计数的直接后果**：10 个客户端绑同一个服务，`onBind` 只调一次，`onUnbind` 要等第 10 个客户端解绑后才调。

### 5.3 bindService 的 flags

| flag | 作用 | 使用场景 |
|---|---|---|
| `BIND_AUTO_CREATE` | 服务未运行则创建 | 绝大多数本地绑定 |
| `BIND_NOT_FOREGROUND` | 不因绑定把服务进程提到前台优先级 | 省资源的后台连接 |
| `BIND_ABOVE_CLIENT` | 服务进程优先级高于客户端 | 服务比界面更重要（如上传） |
| `BIND_WAIVE_PRIORITY` | 不影响服务端优先级计算 | 大量轻量绑定，避免把服务"养"起来 |
| `BIND_IMPORTANT` | 把服务进程提到前台级别 | 通话、导航等关键服务 |
| `BIND_ADJUST_WITH_ACTIVITY` | 绑定优先级跟随 Activity 的可见性 | 界面相关服务 |
| `BIND_ALLOW_OOM_MANAGEMENT` | 允许系统在内存紧张时正常回收 | 可随时重建的服务 |
| `BIND_DEBUG_UNBIND` | 检测未解绑的泄漏 | 调试期临时开启 |

### 5.4 绑定后的优先级联动

默认情况下，绑定会让**服务进程的 adj 不低于客户端 adj**——因为你（可见的 App）依赖它，杀它等于杀你。这就是"绑一个服务能顺带把对方进程保活"的原因。

`BIND_WAIVE_PRIORITY` 会关掉这条联动；`BIND_NOT_FOREGROUND` 则限制"最多提到可见级，不给前台级"。

### 5.5 跨进程绑定

| 维度 | 同进程 | 跨进程 |
|---|---|---|
| `onBind` 返回的 IBinder | 同一个 Java 对象引用 | Binder 代理（`BinderProxy`） |
| 方法调用线程 | 调用方线程 | 服务端 **Binder 线程池**（默认最多 16 个） |
| 参数传递 | 直接引用 | Parcel 序列化（大对象要用 ashmem / 文件） |
| 异常 | 直接抛 | 转成 `RemoteException` / `DeadObjectException` |
| 死亡感知 | 无 | `IBinder.linkToDeath(recipient, 0)` |

**跨进程铁律**：服务端 AIDL 方法运行在 Binder 线程，不是主线程；要更新 UI 必须切回主线程。客户端调用是同步阻塞的（`oneway` 除外），主线程直接调远程方法 = 有 ANR 风险。

---

## 六、销毁判定：什么时候真正执行 onDestroy

AMS 只在**两个条件同时不成立**时才销毁服务：

```
         ┌─────────────────────────┐
         │  startRequested == false │  ← 没有 startService 的"存活请求"
         └───────────┬─────────────┘
                     │ 且
         ┌───────────▼─────────────┐
         │  connections.size() == 0 │  ← 没有任何绑定
         └───────────┬─────────────┘
                     ▼
              bringDownServiceLocked → onDestroy
```

对照表（`stopService` / `unbind` 各种组合的真实结果）：

| 当前状态 | 执行 `stopService` | 执行最后一个 `unbind` |
|---|---|---|
| 仅 started | 立即 `onDestroy` | — |
| 仅 bound | 无影响（本来就是 false） | 立即 `onDestroy` |
| started + bound | 不销毁，只把 `startRequested` 置 false | 此时才 `onDestroy` |
| bound + started | 同上 | 若已 `stopService` 过，则 `onDestroy` |

**这就是"先 stop 后 unbind 不生效、先 unbind 后 stop 才生效"这类灵异现象的根因**——两个开关是"与"的关系，顺序不重要，状态才重要。

---

## 七、onStartCommand 的返回值与重启策略

| 返回值 | 值 | 进程被低内存杀死后 | Intent 是否重投 |
|---|---|---|---|
| `START_STICKY` | 1 | 系统重建服务，`intent == null` | ❌ |
| `START_NOT_STICKY` | 2 | 不重建 | ❌ |
| `START_REDELIVER_INTENT` | 3 | 重建并重投最后一个 Intent | ✅（直到 `stopSelf(startId)`） |
| `START_STICKY_COMPATIBILITY` | 0 | 不保证重建（兼容旧行为） | ❌ |

**注意边界：只有"被系统因内存回收"才会重启。**

| 杀死方式 | 是否重启 |
|---|---|
| LMKD / 低内存杀进程 | 按返回值策略重启 |
| 用户在设置里"强行停止" | ❌ 不会，且组件被标记为 stopped |
| 用户从最近任务划掉 | 通常❌（触发 `onTaskRemoved`，`started` 状态可能被清） |
| 进程崩溃 | 取决于返回值，可能重启 |
| `stopSelf` / `stopService` | ❌ 主动停止 |

`START_REDELIVER_INTENT` 的"重投"依赖 `ProcessRecord.pendingStarts` 队列，配合 `START_FLAG_REDELIVERY` 标志，`onStartCommand` 里可以用 `flags and START_FLAG_REDELIVERY != 0` 判断"这是一次补投"。

---

## 八、前台服务

### 8.1 启动链路

```
startForegroundService(intent)
  └─ AMS：标记 ServiceRecord.startRequested + fgRequired
       └─ 服务进程 onStartCommand
            └─ startForeground(id, notification, type)   ← 必须在 5 秒内调用
                 └─ AMS：ServiceRecord.isForeground = true
                      └─ 进程 adj 提升为 PERCEPTIBLE_APP_ADJ(200)
                           └─ 通知栏常驻（不可滑动清除）
```

**5 秒是硬约束**：`startForegroundService` 之后 5 秒内没有 `startForeground`，系统抛异常并记 ANR（"Context.startForegroundService() did not then call Service.startForeground()"）。不要在 `onStartCommand` 里先做网络请求再调 `startForeground`。

### 8.2 限制演进

| 版本 | 变化 | 后果 |
|---|---|---|
| 8.0（26） | `startForegroundService` 引入；后台 `startService` 抛异常 | 必须显式转前台 |
| 8.0（26） | 前台服务通知必须有渠道，且优先级低才不响 | 通知不显示会 ANR |
| 9（28） | 需声明 `FOREGROUND_SERVICE` 权限 | — |
| 10（29） | `foregroundServiceType` 属性引入（manifest） | 为后续限制铺路 |
| 11（30） | 摄像头/麦克风类型在后台不可用 | `camera`/`microphone` 受 while-in-use 限制 |
| 12（31） | **BFSL**：后台不能启动前台服务 | 抛 `ForegroundServiceStartNotAllowedException` |
| 13（33） | 通知需 `POST_NOTIFICATIONS` 运行时权限 | 用户拒绝后服务仍运行，但通知不显示 |
| 14（34） | 必须声明 `foregroundServiceType` 并申请对应 `FOREGROUND_SERVICE_*` 权限 | 缺失直接抛异常 |
| 15（35） | `dataSync` / `mediaProcessing` 有每日时长配额，超时回调 `onTimeout` | 长任务必须改增量同步 |

### 8.3 正确写法

```kotlin
class SyncService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // 1. 立刻转前台，别先干活
        ServiceCompat.startForeground(
            this, NOTIF_ID, buildNotification(),
            if (Build.VERSION.SDK_INT >= 29)
                ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC else 0
        )
        // 2. 再启动异步任务
        scope.launch { doSync(startId) }
        return START_NOT_STICKY
    }

    private suspend fun doSync(startId: Int) {
        try { /* ... */ } finally { stopSelf(startId) }
    }

    override fun onBind(intent: Intent?): IBinder? = null
}
```

manifest 侧（Android 14 必需）：

```xml
<service
    android:name=".SyncService"
    android:exported="false"
    android:foregroundServiceType="dataSync" />
```

---

## 九、后台限制与替代方案

### 9.1 Android 8.0 的后台执行限制

应用进入后台（无可见 Activity、无前台服务、不在白名单）后：

- `startService()` → 抛 `IllegalStateException: Not allowed to start service Intent ...: app is in background`
- `startForegroundService()` → 允许，但必须 5 秒内转前台
- `bindService()` → **不受限制**（这是很多人不知道的后门）
- 已在运行的服务不会被立刻杀，但进程会被降级

临时白名单的常见来源：高优先级 FCM 消息、用户可见的窗口、`BroadcastReceiver` 处理期间、`JobScheduler` 执行期间、设备白名单应用。

### 9.2 选型对比

| 方案 | 保证执行 | 可延迟 | 约束条件 | 适用 |
|---|---|---|---|---|
| `Service`（后台） | ❌ 随时被杀 | ❌ | 8.0 后基本不可用 | 已被淘汰 |
| 前台服务 | ✅ 较高 | ❌ | 必须有通知 + 类型 + 权限 | 音乐、导航、通话、录屏 |
| `WorkManager` | ✅ 最终会执行 | ✅ | 受 Doze / 电量优化影响 | 上传、同步、清理 |
| `JobScheduler` | ✅ | ✅ | 需 API 21+，逻辑复杂 | 系统级调度 |
| `AlarmManager` | ✅ 精确 | — | 精确闹钟需权限 | 定时提醒 |
| `bindService` | ✅（客户端活着时） | — | 依赖客户端存活 | 界面交互型服务 |

### 9.3 决策树

```
任务需要"立刻、持续、用户可感知"吗？
├─ 是 → 前台服务（声明类型 + 通知 + 权限）
│        └─ 只是播放/导航/通话这类系统已定义类型 → 直接用对应 type
└─ 否
   ├─ 需要与界面实时交互（回调、AIDL）→ bindService
   ├─ 需要"最终一定执行"、可延迟 → WorkManager
   └─ 只是短时异步 → 协程 / 线程池，别用 Service
```

---

## 十、进程优先级与 OOM

### 10.1 adj 阶梯

| adj 值 | 常量 | 典型场景 |
|---|---|---|
| 0 | `FOREGROUND_APP_ADJ` | 前台 Activity、正在交互 |
| 100 | `VISIBLE_APP_ADJ` | 可见但不可交互（对话框后的 Activity） |
| 200 | `PERCEPTIBLE_APP_ADJ` | **前台服务**、音乐播放 |
| 300 | `BACKUP_APP_ADJ` | 备份进程 |
| 500 | `SERVICE_ADJ` | **普通后台 started service** |
| 600 | `HOME_APP_ADJ` | 桌面 |
| 700 | `PREVIOUS_APP_ADJ` | 上一个应用（返回键切换） |
| 800 | `SERVICE_B_ADJ` | 老版本 B 类服务 |
| ≥900 | `CACHED_APP_MIN_ADJ` | 缓存进程，最先被杀 |

### 10.2 服务进程的 adj 怎么算

```
服务自己的 adj = min(自身状态对应的 adj,
                    所有绑定客户端的 adj（除非 BIND_WAIVE_PRIORITY）)
```

所以：

- 后台 started service → 500，内存一紧张就被杀
- 前台服务 → 200，和"可见但不可交互"的 App 同级
- 被前台 App 绑定的后台服务 → 直接继承 0，反而不容易被杀
- `BIND_NOT_FOREGROUND` 把"最多提到 200"这条路堵死

`procState` 侧对应 `PROCESS_STATE_FOREGROUND_SERVICE` / `PROCESS_STATE_SERVICE`，`dumpsys activity processes` 里能直接看到。

---

## 十一、跨进程服务

### 11.1 三种通信方式

| 方式 | 实现 | 线程模型 | 适用 |
|---|---|---|---|
| `Binder` / AIDL | 定义 `.aidl`，`Stub` / `Proxy` | 服务端 Binder 线程池 | 高频、结构化调用 |
| `Messenger` | `Handler` + `Message` | 串行，一次一条 | 低频、简单消息 |
| 文件 / Socket / ContentProvider | 旁路 | 各自模型 | 大数据、跨应用共享 |

### 11.2 AIDL 的最小骨架

```aidl
// IRemote.aidl
interface IRemote {
    int add(int a, int b);
    oneway void fireAndForget();
}
```

```kotlin
class RemoteService : Service() {
    private val binder = object : IRemote.Stub() {
        override fun add(a: Int, b: Int) = a + b          // 运行在 Binder 线程
        override fun fireAndForget() { /* 不阻塞调用方 */ }
    }
    override fun onBind(intent: Intent?): IBinder = binder
}
```

```kotlin
// 客户端
private val conn = object : ServiceConnection {
    override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
        val remote = IRemote.Stub.asInterface(service)   // 主线程回调
        val sum = remote.add(1, 2)                       // 同步阻塞！
    }
    override fun onServiceDisconnected(name: ComponentName?) { /* 进程死了 */ }
}
bindService(Intent(this, RemoteService::class.java), conn, Context.BIND_AUTO_CREATE)
```

### 11.3 死亡与重连

```kotlin
service?.linkToDeath({
    // 服务端进程死亡，必须重新 bind，否则 binder 变"僵尸"
    unbindService(conn)
    bindService(intent, conn, Context.BIND_AUTO_CREATE)
}, 0)
```

`onServiceDisconnected` 只在**异常断开**（进程崩溃/被杀）时回调，正常 `unbindService` 不会触发；且它回调在主线程，但此时 binder 已不可用。

### 11.4 多进程配置

```xml
<service android:name=".RemoteService" android:process=":remote" />
<!-- 隔离进程：无任何权限，只能通过 Binder 通信 -->
<service android:name=".SandboxService" android:isolatedProcess="true" />
```

多进程的三个副作用：静态变量不共享、`Application` 会被创建多次、单例变成"每进程一份"。

---

## 十二、源码索引

| 层 | 类 / 方法 | 职责 |
|---|---|---|
| App | `android.app.Service` | 组件基类，`attach()` 注入 Context / ApplicationThread |
| App | `ContextImpl.startServiceCommon` / `bindServiceCommon` | 参数封装 + Binder 调用 |
| App | `LoadedApk.ServiceDispatcher` | 把 `ServiceConnection` 包成 `IServiceConnection` |
| App | `ActivityThread.handleCreateService` / `handleBindService` / `handleServiceArgs` / `handleUnbindService` / `handleStopService` | 主线程侧真正执行回调 |
| System | `ActivityManagerService.startService` / `bindService` | 入口，做权限与用户校验 |
| System | `ActiveServices.startServiceLocked` / `bindServiceLocked` | 生命周期状态机的核心 |
| System | `ActiveServices.bringUpServiceLocked` / `realStartServiceLocked` | 拉起进程、创建实例 |
| System | `ActiveServices.sendServiceArgsLocked` | 投递 `onStartCommand` |
| System | `ActiveServices.publishServiceLocked` | 缓存 IBinder 并回调客户端 |
| System | `ActiveServices.unbindServiceLocked` / `removeConnectionLocked` | 引用计数递减 |
| System | `ActiveServices.bringDownServiceLocked` | 销毁判定与 `onDestroy` |
| System | `ActiveServices.serviceTimeout` | 服务 ANR（前台 20s / 后台 200s） |
| 数据 | `ServiceRecord` / `IntentBindRecord` / `ConnectionRecord` / `ServiceMap` | 状态机载体 |

---

## 十三、十五个坑

| # | 坑 | 现象 | 正确做法 |
|---|---|---|---|
| 1 | 在 `onStartCommand` 里做耗时 | 主线程卡死 → ANR | 立刻返回，任务丢线程池/协程 |
| 2 | `startForegroundService` 后没在 5s 内 `startForeground` | 崩溃 / ANR | 进 `onStartCommand` 第一件事就转前台 |
| 3 | Android 8.0 后台调 `startService` | `IllegalStateException` | 改 `startForegroundService` 或 `WorkManager` |
| 4 | Android 14 没声明 `foregroundServiceType` | `startForeground` 直接抛异常 | manifest 声明 + 申请 `FOREGROUND_SERVICE_*` |
| 5 | 隐式 Intent 绑定/启动服务 | `IllegalArgumentException: Service Intent must be explicit` | 用 `Intent(context, XxxService::class.java)` |
| 6 | `bindService` 后忘记 `unbindService` | `ServiceConnectionLeaked`、服务永不销毁 | 生命周期对称：`onStart` 绑、`onStop` 解绑 |
| 7 | 以为 `onBind` 每次 bind 都调 | 初始化逻辑只跑一次导致状态错乱 | 用 `onRebind` 或客户端侧判空 |
| 8 | `stopSelf()` 不带 startId | 新请求被丢弃 | `stopSelf(startId)` |
| 9 | 在 Service 里持有 Activity Context | 内存泄漏 | 只用 `applicationContext` |
| 10 | AIDL 方法里直接 `runOnUiThread` 前做耗时 | Binder 线程池打满，其他调用排队 | 服务端也用异步 + 回调 |
| 11 | 主线程同步调远程 AIDL | 卡顿 / ANR | 放到子线程，或用 `oneway` |
| 12 | 假设 `START_STICKY` 一定重启 | 用户强停后永不重启 | 关键任务用 `WorkManager` 兜底 |
| 13 | 前台服务通知被用户关掉权限 | 服务运行但用户看不见，被系统限制 | 引导用户开通知权限，或降级为非前台 |
| 14 | 多进程下用静态变量传数据 | 数据"丢失" | 用 Binder / ContentProvider / 文件 |
| 15 | `onDestroy` 里做异步清理 | 进程可能已开始回收，代码不执行 | 清理要同步完成，或提前在 `stopSelf` 前做 |

---

## 十四、调试命令

```bash
# 当前所有服务及其状态（startRequested / isForeground / bindings / connections）
adb shell dumpsys activity services

# 单个服务
adb shell dumpsys activity service com.example/.SyncService

# 进程优先级（看 adj 与 procState）
adb shell dumpsys activity processes | grep -A 5 "com.example"

# 手动起停（需权限）
adb shell am startservice -n com.example/.SyncService
adb shell am stopservice -n com.example/.SyncService

# 服务 ANR 日志
adb logcat -s ActivityManager:E

# 前台服务限制
adb logcat -s ActivityManager:V | grep -i foreground
```

`dumpsys activity services` 里重点看四个字段：`startRequested`（有没有 start 存活请求）、`isForeground`、`bindings`（每个 Intent 的 `hasBound` / `binder`）、`Connections`（每个客户端的引用）。

---

## 要点速记

1. Service 是组件不是线程，所有回调都在主线程；耗时照样 ANR（前台 20s / 后台 200s）。
2. 生命周期状态在 AMS 的 `ServiceRecord` 里，App 只是被动回调。
3. 每进程每组件只有一个实例，`onCreate` 一次、`onStartCommand` 多次。
4. `onBind` 按"不同 Intent"各调一次，不是每次 bind 都调；`onUnbind` 按"最后一个客户端解绑"触发，可多次。
5. 销毁条件是 `startRequested == false` **且** `connections.size() == 0`，顺序不重要。
6. `stopSelf(startId)` 防竞态，`stopSelf()` 会误杀新请求。
7. `START_STICKY` 只重建不给 intent；`START_REDELIVER_INTENT` 才重投；只有低内存被杀才重启。
8. Android 8.0 起后台不能 `startService`；`bindService` 不受此限，是合法后门。
9. 前台服务必须 5 秒内 `startForeground`；14 起必须声明类型并申请权限；15 起有时间配额。
10. adj：前台服务 200、后台服务 500、缓存 900+；被前台 App 绑定会继承客户端优先级。
11. AIDL 方法跑在 Binder 线程池，客户端同步调用会阻塞，主线程直接调有 ANR 风险。
12. 跨进程断连靠 `onServiceDisconnected` + `linkToDeath`，正常 unbind 不触发。
13. 长时间、可延迟、要保证完成的任务，用 `WorkManager` 而不是 Service。
14. 隐式 Intent 不能启动/绑定服务（5.0+），必须显式指定组件。
15. 排查第一站永远是 `dumpsys activity services`，看 `startRequested` / `isForeground` / `bindings`。

> 基于 AOSP（frameworks/base，Android 8.0~15）与官方文档整理；具体方法签名与阈值以目标平台源码为准。
