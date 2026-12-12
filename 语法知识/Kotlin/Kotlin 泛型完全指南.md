# Kotlin 泛型完全指南

> 一句话：泛型是"**把类型当参数**"——让同一份代码适配多种类型，同时在编译期把类型错误拦住。
> 主线：为什么需要 → 基本语法 → 约束 → 型变 → 擦除与 reified → 继承与互操作 → 坑

## 〇、全景

```
                        ┌──────────────────────────────┐
                        │  泛型要解决的三件事            │
                        │  ① 类型安全（不靠强转）        │
                        │  ② 代码复用（一份逻辑多种类型）│
                        │  ③ 编译期约束（错误提前暴露）  │
                        └──────────────┬───────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        ▼                              ▼                              ▼
  声明处（怎么写）              关系处（怎么变）                运行时（擦成什么）
  class Box<T>                 out / in / 星投影              类型擦除
  fun <T> foo(t: T)            List<out E> 协变                reified + inline
  where T : A, T : B           @UnsafeVariance                 TypeToken / typeOf
```

**关键认知：Kotlin 泛型有两个正交的维度——"型变（variance）"决定子类型关系能否传递，"擦除（erasure）"决定运行时还剩下多少类型信息。** 90% 的困惑都来自把这两件事混在一起。

---

## 一、泛型解决什么问题

没有泛型时，只有两条路，都有硬伤：

```kotlin
// 路线 A：每种类型写一遍 → 代码爆炸
class StringBox(val v: String)
class IntBox(val v: Int)

// 路线 B：用 Any → 类型信息丢失，取出来必须强转
class AnyBox(val v: Any)
val s: String = AnyBox("x").v as String   // 编译期不检查，运行时才可能崩
```

泛型把"类型"本身参数化：

```kotlin
class Box<T>(val value: T)
val b = Box("x")          // 编译器推断 T = String
val s: String = b.value   // 不需要强转，写错类型直接编译失败
```

三个收益对应三处编译期检查：

| 收益 | 检查发生在 | 例子 |
|---|---|---|
| 类型安全 | 取用时 | `Box<Int>("x")` 编译失败 |
| 复用 | 定义时 | `List<T>`、`map<T, R>` 一份实现通吃 |
| 约束 | 传参时 | `<T : Comparable<T>>` 保证能比较 |

---

## 二、基本语法

### 2.1 四种可泛化的声明

| 声明 | 写法 | 说明 |
|---|---|---|
| 泛型类 | `class Box<T>(val v: T)` | 类型参数作用于整个类体 |
| 泛型接口 | `interface Repo<T> { fun get(): T }` | 实现时指定或继续泛化 |
| 泛型函数 | `fun <T> id(t: T): T = t` | 类型参数写在 `fun` 后、函数名前 |
| 泛型扩展 | `fun <T> List<T>.second(): T = this[1]` | 扩展函数可以带自己的类型参数 |

**不能泛化的东西：**

```kotlin
val <T> x: T = ...        // ✗ 属性不能有类型参数
object Singleton<T>       // ✗ object 不能泛型
// 泛型类里也不能再访问外部泛型（见"坑"章节）
```

### 2.2 类型参数命名惯例

| 名字 | 含义 | 出处 |
|---|---|---|
| `T`、`U`、`V` | 任意类型 | 通用 |
| `E` | Element | 集合 |
| `K`、`V` | Key / Value | Map |
| `R` | Result | 函数返回值 |
| `out T`、`in T` | 带型变的类型参数 | 见第四章 |

### 2.3 类型推断

```kotlin
fun <T> listOf(vararg elements: T): List<T>

val a = listOf(1, 2, 3)             // T = Int
val b = listOf(1, "x")              // T = Any（公共父类型）
val c = listOf<Number>(1, 2.0)      // 显式指定，收窄上界
```

推断失败时编译器会报 "Not enough information to infer type variable T"，此时显式写 `<T>` 即可。

### 2.4 泛型与高阶函数

```kotlin
fun <T, R> List<T>.mapTo(transform: (T) -> R): List<R> =
    map(transform)

// 函数类型本身也是泛型：Function1<in P1, out R>
```

`(T) -> R` 展开就是 `Function1<T, R>`，而标准库把它声明为 `Function1<in P1, out R>`——**参数逆变、返回值协变**，这就是"函数能安全地接受更宽输入、产出更窄输出"的类型学依据。

---

## 三、类型参数约束

### 3.1 上界（upper bound）

```kotlin
fun <T : Comparable<T>> max(a: T, b: T): T = if (a > b) a else b
```

- 默认上界是 `Any?`——不写约束，`T` 可以是可空类型；
- 写 `T : Any` 表示**非空**；
- 上界决定了 `T` 上能调用哪些成员：`T : Number` 才能 `toInt()`。

### 3.2 多个约束：`where`

```kotlin
fun <T> sortAndPrint(items: List<T>)
    where T : Comparable<T>, T : CharSequence {
    items.sorted().forEach { println(it.length) }
}
```

`where` 也可以用在类上：

```kotlin
class Cache<K, V> where K : Comparable<K>, V : Any
```

### 3.3 递归边界

```kotlin
fun <T : Comparable<T>> List<T>.maxOrNull(): T?    // T 必须能和自己比
```

这是 JDK `Enum<E extends Enum<E>>` 那种"自引用"约束的 Kotlin 写法，常见于 builder / fluent API。

### 3.4 约束与可空性

| 声明 | T 允许 `null` | 能否调用 `T` 的成员 |
|---|---|---|
| `<T>` | ✅（默认 `Any?`） | 仅 `Any?` 的成员 |
| `<T : Any>` | ❌ | 仅 `Any` 的成员 |
| `<T : Number>` | ❌ | `Number` 的成员 |
| `<T>` + 参数 `t: T?` | — | 参数可为空，T 本身不一定可空 |

---

## 四、型变（Variance）——泛型最容易错的部分

### 4.1 先看问题：`List<String>` 能不能当 `List<Any>` 用？

直觉上"字符串列表也是对象列表"，但类型系统必须回答：**这个替换会不会让你塞进不该塞的东西？**

- 只读场景（`List`）：安全 → 应该允许协变
- 可写场景（`MutableList`）：不安全 → 必须禁止

```kotlin
val strs: List<String> = listOf("a")
val anys: List<Any> = strs          // ✅ List<out E> 协变，允许

val ms: MutableList<String> = mutableListOf()
// val ma: MutableList<Any> = ms    // ✗ 不变，禁止（否则能 add(1) 进字符串列表）
```

Java 的数组选择了"协变"，代价是运行时异常：

```java
Object[] arr = new String[1];
arr[0] = 1;                 // 编译通过，运行时 ArrayStoreException
```

**Kotlin 的 `Array<T>` 是不变的**，把这个坑挪到了编译期：

```kotlin
val sa: Array<String> = arrayOf("a")
// val aa: Array<Any> = sa    // ✗ 编译失败
```

### 4.2 声明处型变：`out` 与 `in`

```kotlin
interface Source<out T> {          // 生产者：只出不进
    fun next(): T                  // ✅ out 位置
    // fun put(t: T)               // ✗ in 位置 → 编译错误
}

interface Sink<in T> {             // 消费者：只进不出
    fun put(t: T)                  // ✅ in 位置
    // fun next(): T               // ✗ out 位置 → 编译错误
}
```

效果：

```kotlin
val s: Source<String> = ...
val s2: Source<Any> = s            // ✅ out：子类型关系同向传递
val k: Sink<Any> = ...
val k2: Sink<String> = k           // ✅ in：子类型关系反向传递
```

**位置判定表**（编译器就是按这张表检查的）：

| 成员形态 | 属于 | `out T` 能否出现 | `in T` 能否出现 |
|---|---|---|---|
| 函数返回值 `fun f(): T` | out 位置 | ✅ | ❌ |
| `val` 属性类型（public） | out 位置 | ✅ | ❌ |
| 函数参数 `fun f(t: T)` | in 位置 | ❌ | ✅ |
| `var` 属性类型（public） | in + out | ❌ | ❌ |
| 参数类型里的泛型实参 `List<T>` | 取决于 `List` 的型变 | 跟随 | 跟随 |
| `private` 成员 | 不受检查 | ✅ | ✅ |

为什么这样规定？用"读/写"直觉记忆：

```
    out T（生产者）         in T（消费者）
    ┌──────────┐            ┌──────────┐
    │  Box<T>  │── T ──►    │  Sink<T> │◄── T ──
    └──────────┘            └──────────┘
    只能"取出"               只能"放入"
    取出的一定是 T 或其子类    放进去的只要是 T 或其子类都安全
```

这就是 Java 世界的 **PECS**（Producer-Extends, Consumer-Super）在 Kotlin 里的声明化写法。

### 4.3 典型反例：`var` 属性破坏协变

```kotlin
class Box<out T>(var value: T)     // ✗ 编译错误
//                 ^^^ setter 是 in 位置，与 out 冲突

class Box<out T>(val value: T)     // ✅ 只读，合法
```

### 4.4 使用处型变（type projection）

类本身没声明型变，但某次使用需要放宽时，在**类型实参**处加 `out` / `in`：

```kotlin
// 经典：把 String[] 拷进 Any[]
fun copy(from: Array<out Any>, to: Array<Any>) {
    for (i in from.indices) to[i] = from[i]
}

val src: Array<String> = arrayOf("a", "b")
val dst = arrayOfNulls<Any>(2)
copy(src, dst)                    // ✅ from 用 out 投影后才接受 Array<String>
```

其他常见写法：

```kotlin
fun fill(dest: Array<in String>, value: String)   // 能接收 Array<Any> / Array<CharSequence>

val list: List<out Number> = listOf(1, 2.0)       // 显式投影（多数时候可省略）
```

### 4.5 星投影 `*`

`*` 表示"我不知道具体类型，只安全地使用它"。

| 声明 | 等价于 | 能读 | 能写 |
|---|---|---|---|
| `List<*>` | `List<out Any?>` | `Any?` | ❌ |
| `MutableList<*>` | `MutableList<out Any?>` | `Any?` | ❌（`add` 的参数类型是 `Nothing`） |
| `Function<*>` | `Function<*, *>` | — | — |
| `Map<*, *>` | `Map<out Any?, *>` | key/value 都是 `Any?` | ❌ |

```kotlin
fun printAll(list: List<*>) {
    list.forEach { println(it) }        // it: Any?
}

fun clearAll(list: MutableList<*>) {
    list.clear()                        // ✅ 清空不需要知道类型
    // list.add("x")                    // ✗ 编译器不允许
}
```

### 4.6 标准库里的型变

| 类型 | 声明 | 方向 |
|---|---|---|
| `Iterable<T>` | `Iterable<out T>` | 协变 |
| `Collection<T>` | `Collection<out E>` | 协变 |
| `List<T>` | `List<out E>` | 协变 |
| `Set<T>` | `Set<out E>` | 协变 |
| `Map<K, V>` | `Map<K, out V>` | K 不变、V 协变 |
| `Sequence<T>` | `Sequence<out T>` | 协变 |
| `Comparable<T>` | `Comparable<in T>` | 逆变 |
| `Comparator<T>` | `Comparator<in T>` | 逆变 |
| `Function1<P, R>` | `Function1<in P1, out R>` | 参数逆变、返回协变 |
| `Lazy<T>` | `Lazy<out T>` | 协变 |
| `Array<T>` | `Array<T>` | 不变（可写） |
| `MutableList<T>` | `MutableList<E>` | 不变（可写） |

**记忆法：能改的（Mutable*、Array）一律不变，只读的一律协变，比较器一律逆变。**

### 4.7 `@UnsafeVariance`

标准库里有几处"逻辑安全但类型系统不允许"的签名，用注解关掉检查：

```kotlin
public interface Collection<out E> : Iterable<E> {
    public operator fun contains(element: @UnsafeVariance E): Boolean
}
```

`contains` 只读不写，逻辑上安全；但 `E` 出现在参数位置，编译器会拦。`@UnsafeVariance` 等于"我保证不会往里写"。

自己写代码时尽量避免它——一旦用错方向，就是把编译期检查换成了运行时崩溃。

### 4.8 Kotlin vs Java 型变

| 维度 | Kotlin | Java |
|---|---|---|
| 声明位置 | 类型参数声明处：`class Box<out T>` | 使用处：`List<? extends T>` |
| 协变 | `out T` / `List<out T>` | `? extends T` |
| 逆变 | `in T` / `Consumer<in T>` | `? super T` |
| 无界 | `*` | `?` |
| 数组 | `Array<T>` 不变 | `T[]` 协变（运行时 `ArrayStoreException`） |
| 函数类型 | `(T) -> R` = `Function1<in T, out R>` | `Function<? super T, ? extends R>` |

---

## 五、类型擦除

### 5.1 事实：运行时没有泛型

JVM 的泛型是"编译期幻觉"，字节码里只剩原始类型：

```
源码                             字节码
List<String>  ─┐
List<Int>     ─┼──►  Ljava/util/List;      ← 完全一样
List<User>    ─┘

val s: String = list[0]
   → invokeinterface List.get(I)Ljava/lang/Object;
   → checkcast java/lang/String             ← 编译器插入的类型转换
```

**关键认知：泛型信息只存在于"声明处"（Signature 属性、元数据）和"调用点的 checkcast"，不存在于对象本身。** 所以 `obj is List<String>` 无法判断。

### 5.2 擦除带来的五类限制

| 限制 | 现象 | 说明 |
|---|---|---|
| 不能判断泛型实参 | `x is List<String>` 编译报错 | 只能 `x is List<*>` |
| 转换是"未检查" | `x as List<String>` 警告 `unchecked cast` | 运行时只校验到 `List` |
| 不能重载 | `f(List<String>)` 与 `f(List<Int>)` 冲突 | 擦除后签名相同 → `Platform declaration clash` |
| 不能 catch 泛型 | `catch (e: T)` 编译报错 | 异常类型必须是具体类 |
| 不能直接建泛型数组 | `Array<T>(3)` 编译报错 | `new T[]` 在 JVM 上非法 |

绕过方式：

```kotlin
// 1. 判断用星投影
if (x is List<*>) { ... }

// 2. 转换用抑制，但自己保证正确
@Suppress("UNCHECKED_CAST")
val list = x as List<String>

// 3. 重载冲突用 @JvmName
@JvmName("filterStrings")
fun filter(list: List<String>) = ...
@JvmName("filterInts")
fun filter(list: List<Int>) = ...

// 4. 建数组用 reified 或传工厂
inline fun <reified T> makeArray(size: Int): Array<T> = arrayOfNulls<T>(size) as Array<T>
```

### 5.3 编译器的两个补偿

```
① checkcast：每次从泛型容器取值，插入类型检查
② bridge method：泛型类被具体化继承时，生成桥方法保证多态
```

```kotlin
open class Box<T> { open fun get(): T? = null }

class StringBox : Box<String>() {
    override fun get(): String = "x"
}
```

`StringBox` 的字节码里会有两个 `get`：

```
String get()          ← 真实实现
Object get()          ← 编译器生成的 bridge，内部转调 String get()
```

这就是"擦除后多态仍然成立"的原因。

### 5.4 `reified` + `inline`：把类型带进运行时

```kotlin
inline fun <reified T> List<*>.filterIsInstance(): List<T> =
    filter { it is T }.map { it as T }
```

**原理**：`inline` 把函数体复制到调用点，`reified` 让编译器在复制时把 `T` 替换成真实类型——本质是"编译期展开 + 类型常量内联"，不是运行时真的保留了泛型。

| 能力 | 普通 `<T>` | `<reified T>` |
|---|---|---|
| `is T` / `as T` | ❌ | ✅ |
| `T::class` | ❌ | ✅ |
| `typeOf<T>()` | ❌ | ✅ |
| `T()` 构造 | ❌ | ❌（仍需传工厂） |
| 用在类 / 属性上 | ✅ 类可以 | ❌ 只能用于 inline 函数 |
| 存进变量/字段 | ✅ | ❌ 类型参数本身不能存 |

典型用法：

```kotlin
inline fun <reified T : Any> Gson.fromJson(json: String): T =
    fromJson(json, T::class.java)

inline fun <reified T : Activity> Context.startActivity() {
    startActivity(Intent(this, T::class.java))
}
```

**代价**：`inline` 会把函数体复制到每个调用点，代码体积增大；函数体大的不要 inline。

### 5.5 需要"完整泛型类型"时

`T::class.java` 只能拿到原始类型，`List<String>` 的 String 会丢。要拿完整类型，用匿名子类把类型写进 class 文件的 Signature：

```kotlin
// Gson 的经典套路
val type = object : TypeToken<List<User>>() {}.type
val users: List<User> = gson.fromJson(json, type)

// Kotlin 原生：typeOf（需要 reified，Kotlin 1.6+）
val ktype = typeOf<List<User>>()
```

---

## 六、泛型与继承

### 6.1 三种继承形态

```kotlin
// ① 固定类型参数
class StringBox : Box<String>()

// ② 透传类型参数
class ChildBox<T> : Box<T>()

// ③ 收窄上界
class NumberBox<T : Number> : Box<T>()
```

### 6.2 实现多个泛型接口

```kotlin
interface Reader<out T> { fun read(): T }
interface Writer<in T> { fun write(v: T) }

class Channel<T> : Reader<T>, Writer<T> {
    override fun read(): T = ...
    override fun write(v: T) { ... }
}
```

注意：`Channel<T>` 自己是不变的（既读又写），不能声明 `out` 或 `in`。

### 6.3 泛型 + 委托

```kotlin
class ReadOnlyList<T>(private val inner: MutableList<T>) : List<T> by inner
```

`by` 会把 `List` 的所有方法委托给 `inner`，只读视图零样板代码。

### 6.4 泛型与 `typealias`

```kotlin
typealias StringKeyMap<V> = Map<String, V>
typealias OnResult<T> = (Result<T>) -> Unit
```

`typealias` 只是别名，不产生新类型，运行时无开销。

---

## 七、泛型与基本类型、数组

```kotlin
val a: List<Int> = listOf(1, 2)      // 编译后是 List<Integer>，装箱
val b: IntArray = intArrayOf(1, 2)   // 基本类型数组，无装箱
val c: Array<Int> = arrayOf(1, 2)    // Integer[]，装箱
```

| 类型 | 运行时 | 装箱 | 适用 |
|---|---|---|---|
| `List<Int>` | `List<Integer>` | ✅ | 通用集合 |
| `Array<Int>` | `Integer[]` | ✅ | 需要数组且元素可空/泛型 |
| `IntArray` | `int[]` | ❌ | 数值密集、性能敏感 |

**性能结论**：百万级数值数组，`IntArray` 的内存和遍历开销明显低于 `Array<Int>` / `List<Int>`。

---

## 八、Java 互操作

### 8.1 平台类型

Java 的 `List<String>` 在 Kotlin 里是 `List<String!>!`（平台类型），既可以当可空也可当非空，编译器不做空检查——这是 Kotlin 空安全的最大漏洞来源。

### 8.2 通配符的自动生成

```kotlin
fun setData(data: List<String>) { ... }
```

生成的 Java 签名是 `setData(List<? extends String>)`。有些框架（Dagger、Retrofit 的部分场景）要求精确类型，此时：

```kotlin
fun setData(data: List<@JvmSuppressWildcards String>) { ... }
// 生成 setData(List<String>)
```

反过来，需要显式加通配符时用 `@JvmWildcard`：

```kotlin
fun <T> foo(list: List<@JvmWildcard T>) { ... }
```

### 8.3 泛型在 Java 侧的限制

| Kotlin 写法 | Java 侧看到 |
|---|---|
| `fun <T> f(t: T)` | `<T> void f(T t)` |
| `List<out T>` | `List<? extends T>` |
| `inline fun <reified T>` | 内联展开，不可见（可用 `@PublishedApi` 暴露内部实现） |
| `Nothing` | `Void` / 抛异常 |

---

## 九、三个典型设计模式

### 9.1 `Result<T>`：用协变表达"成功值可读"

```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: Throwable) : Result<Nothing>()
}

fun load(): Result<User> = Result.Success(User())

val r: Result<Any> = load()     // ✅ out 让 Result<User> 可以当 Result<Any>
```

`Failure : Result<Nothing>` 是关键——`Nothing` 是所有类型的子类型，所以任何 `Result<T>` 都能容纳同一个失败分支。

### 9.2 泛型 Repository

```kotlin
interface Repository<T, ID> {
    fun findById(id: ID): T?
    fun save(entity: T)
}

class UserRepository : Repository<User, Long> {
    override fun findById(id: Long): User? = ...
    override fun save(entity: User) { ... }
}
```

### 9.3 类型安全的 JSON 解析（reified 实际价值）

```kotlin
inline fun <reified T> String.parseJson(): T =
    Gson().fromJson(this, T::class.java)

val user: User = json.parseJson()          // 类型写在左边，不用传 Class
```

---

## 十、十五个坑

| # | 坑 | 报错/现象 | 正确做法 |
|---|---|---|---|
| 1 | 用泛型实参重载 | `Platform declaration clash` | 改方法名或加 `@JvmName` |
| 2 | `x is List<String>` | 编译错误 | 用 `is List<*>`，需要精确判断就取第一个元素再判 |
| 3 | `Array<Any>` 接 `Array<String>` | 编译错误（数组不变） | 参数写成 `Array<out Any>` |
| 4 | `class Box<out T>(var v: T)` | 编译错误 | 改 `val`，或去掉 `out` |
| 5 | `out` 类里写 `fun put(t: T)` | 编译错误 | 用 `@UnsafeVariance`（慎用）或改为不变 |
| 6 | 非 inline 函数里用 `is T` | `Cannot check for instance of erased type` | 加 `inline` + `reified` |
| 7 | 把 `reified` 用在类上 | 编译错误 | 只能用于 inline 函数 |
| 8 | `List<Int>` 当性能敏感容器 | 装箱、GC 压力 | 用 `IntArray` |
| 9 | 写泛型属性 | 语法不支持 | 改成泛型函数返回值 |
| 10 | `catch (e: T)` | 编译错误 | catch 具体异常类型 |
| 11 | 直接 `T()` 构造 | 编译错误 | 传 `factory: () -> T` 或 `reified` + 反射 |
| 12 | 星投影里写入 | 参数类型是 `Nothing` | 用具体类型或 `MutableList<Any?>` |
| 13 | Java 侧收到 `? extends` 不符合预期 | 框架报签名不匹配 | `@JvmSuppressWildcards` |
| 14 | `object` 想泛型化 | 语法不支持 | 改成 `class` + 单例，或泛型函数 |
| 15 | 泛型 vararg 直接传给 `Array<T>` | 类型是 `Array<out T>` | 加 `@Suppress` 或用 `toTypedArray()` |

补充一个隐蔽的：**泛型类里的 companion 拿不到外部 `T`**。

```kotlin
class Api<T> {
    companion object {
        // fun of(t: T): Api<T>       ✗ companion 是独立类，没有 T
        fun <R> of(r: R): Api<R> = Api()   // ✅ 自己声明
    }
}
```

---

## 十一、Kotlin / Java 泛型总对照

| 概念 | Kotlin | Java |
|---|---|---|
| 泛型类 | `class Box<T>` | `class Box<T>` |
| 协变 | `class Box<out T>`（声明处） | `Box<? extends T>`（使用处） |
| 逆变 | `class Box<in T>` | `Box<? super T>` |
| 无界通配 | `Box<*>` | `Box<?>` |
| 非空上界 | `T : Any` | `T extends Object` |
| 多上界 | `where T : A, T : B` | `T extends A & B` |
| 泛型数组 | 需 reified / 工厂 | `new T[]` 也不允许 |
| 类型判断 | `is T`（需 reified） | `instanceof` 只能原始类型 |
| 运行时类型 | 擦除 | 擦除 |
| 基本类型 | 泛型一律装箱，数组有 `IntArray` | 泛型装箱，数组有 `int[]` |

---

## 要点速记

1. 泛型 = 类型参数化，三个收益：类型安全、复用、编译期约束。
2. 能泛型化的只有类、接口、函数、扩展；属性和 `object` 不行。
3. 默认上界是 `Any?`，写 `T : Any` 才是非空。
4. 多约束用 `where T : A, T : B`。
5. 型变两个方向：`out` 生产者（只出不进），`in` 消费者（只进不出）。
6. 位置规则：返回值/`val` 是 out 位置，参数/`var` 是 in 位置。
7. `Array<T>` 不变，`List<T>` 协变——因为前者可写。
8. 使用处型变用 `Array<out Any>`；不知道类型用星投影 `*`，只能读不能写。
9. 标准库记忆：只读集合协变、比较器逆变、函数参数逆变返回值协变。
10. JVM 泛型擦除，运行时只剩原始类型，`checkcast` 是编译器补的。
11. 擦除导致五类限制：不能 `is` 带实参、不能泛型重载、不能 catch 泛型、不能建数组、cast 是 unchecked。
12. `inline + reified` 用"编译期展开"换回 `is T`、`T::class`、`typeOf`。
13. 完整泛型类型（如 `List<User>`）只能靠 `TypeToken` 匿名子类或 `typeOf` 拿。
14. 泛型一律装箱，数值密集场景用 `IntArray` / `LongArray`。
15. 判断"能不能编译过"的口诀：**先看位置，再看型变，最后看擦除。**

> 基于 Kotlin 官方文档（generics / type projections / inline functions）与 kotlin-stdlib 源码整理，适用于 Kotlin 1.9~2.x。
