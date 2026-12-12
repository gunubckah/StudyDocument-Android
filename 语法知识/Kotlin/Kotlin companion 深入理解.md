# Kotlin companion 深入理解

> 一句话：companion object 是**绑定在类上的唯一单例对象**，用"对象语义"补齐 Java `static` 缺失的那部分能力。
> 主线：为什么需要 → 本质与字节码 → 初始化时序 → 访问规则 → 注解体系 → 方案对比 → 踩坑

## 〇、全景图

```
        Java 的 static                     Kotlin 的 companion
   ┌────────────────────┐            ┌──────────────────────────┐
   │ 类的"附属成员"       │            │ 类里声明的一个对象实例     │
   │ 没有对象            │  ───────►  │ 有对象、能实现接口、能被传 │
   │ <clinit> 初始化     │            │ <clinit> 中 new 出来      │
   │ Outer.m()          │            │ Outer.m() → Companion.m() │
   └────────────────────┘            └──────────────────────────┘

   类比：companion 是挂在类门牌下的"前台"。所有针对"这个类"的请求都先到它这里；
        它是真对象，所以能做对象能做的事；但门牌号归属于类，不是全局单例。
```

## 一、它到底解决什么问题

Kotlin 没有 `static`，类级成员只有三个候选位置，各自的短板决定了 companion 的定位：

| 方案 | 写法 | 短板 |
|---|---|---|
| 顶层函数/常量 | `fun create()` → 编译成 `FileKt` | 没有归属、进不了类的 private 作用域、Java 侧名字很怪 |
| 普通嵌套 object | `Outer.Helper.create()` | 多一层名字，语义上是"类内部的一个工具"，不是"这个类的类级成员" |
| `companion object` | `Outer.create()` | 每类只能有一个，且不能持有外部泛型 |

它真正解决的三个问题：

**1. 工厂方法必须能碰 private 构造器**

```kotlin
class Token private constructor(val value: String) {
    companion object {
        fun of(raw: String) = Token(raw.trim())   // 唯一能 new 的地方
    }
}
```

顶层函数写不出这个效果——它进不了 `Token` 的 private 作用域。

**2. 类级状态需要一个"只初始化一次"的载体**

companion 的创建由 JVM 类初始化锁保证，天然线程安全，不用自己写 `synchronized` 双重检查。

**3. 类级能力需要参与面向对象**

companion 是对象，所以可以实现接口、被当参数传递、被写扩展函数、被委托——这是 `static` 结构上做不到的。

```kotlin
interface Parser { fun parse(s: String): Int }

class Num {
    companion object : Parser {                     // companion 直接实现接口
        override fun parse(s: String) = s.toInt()
    }
}

fun use(p: Parser) { p.parse("1") }
use(Num.Companion)                                 // 当作对象传出去
```

**边界：纯工具函数不要塞 companion。** 没有归属诉求、不需要 private 访问的，放顶层函数（官方风格指南也是这个倾向）。

## 二、本质：一个被类持有的单例对象

```kotlin
class Foo {
    companion object {              // 省略名字时叫 Companion
        const val A = 1
        val b = 2
        @JvmField val c = 3
        @JvmStatic fun s() {}
    }
}
```

编译产物：

```
Foo.class
├─ static final Foo$Companion Companion   ← <clinit> 里 new，类加载器内唯一
├─ static final int A = 1                 ← const val：真静态字段 + 调用处内联字面量
├─ static final int c                     ← @JvmField：直接暴露静态字段，没有 getter
└─ static void s()                        ← @JvmStatic：静态壳，内部转发给 Companion

Foo$Companion.class
├─ int getB()                             ← 普通 val 只有实例 getter
└─ void s()                               ← 原方法仍是实例方法，外层那个 static 只是桥
```

三点关键认知：

1. **companion 成员本质是实例成员**。没有注解时，Java 侧只能 `Foo.Companion.getB()`，`Foo.getB()` 不存在。
2. `Companion` 只是默认名。写成 `companion object Factory`，类名和静态字段名都变成 `Factory`，`Foo.Companion` 就失效了。
3. 外部类与 companion 是两个独立 class，但**双向可见 private**：编译器用 synthetic 访问器（新 JVM 用 NestHost/NestMembers）打通。

### 初始化时序

```
首次触碰 Foo：new Foo() / Foo.b / Foo.s() / 反射
        │
        ▼
JVM 执行 Foo.<clinit>（带类初始化锁，只执行一次）
        │
        ├─ ① new Foo$Companion()  → companion 的 init 块、属性初始化全部跑完
        ├─ ② 按书写顺序初始化其余静态字段
        ▼
之后每次 Foo.member() = getstatic Companion + invokevirtual member()
```

| 触碰方式 | 触发 Foo 类初始化 | 创建 Companion 实例 |
|---|---|---|
| `Foo.b`（普通 val） | ✅ | ✅ |
| `Foo.s()`（@JvmStatic） | ✅ | ✅ |
| `Foo.c`（@JvmField） | ✅ | ✅ |
| `Foo.A`（const val） | ❌ 编译期内联成字面量 | ❌ |
| `new Foo()` | ✅ | ✅ |
| 只 import / 只作类型声明 | ❌ | ❌ |

**关键认知：companion 不是懒加载单例。** 它跟外部类一起初始化——你 `new Foo()` 一次，`Companion` 就已经被创建了；顶层 `object` 则要等它自己被访问。所以别在 companion 的 `init` 里做重活。

## 三、访问规则

### 外部怎么调到 companion 里的东西

```
                         ┌─ Outer.member()            Kotlin 推荐，展开成 Companion.member()
   外部 / 内部  ─────────┼─ Outer.Companion.member()  显式取实例（要把 companion 当对象传时用）
                         └─ Outer.Factory.member()   命名 companion 后的写法

   类体内的成员函数 ─────── member()                   直接可见，不用前缀

   Java 侧 ─────────────── Outer.Companion.member()
                           Outer.member()              仅 @JvmStatic / @JvmField / const val
```

### 可见性矩阵

| 成员声明 | 外部类体内 | 子类 | 同模块 | 模块外 | Java 侧 |
|---|---|---|---|---|---|
| `public` | ✅ | ✅ | ✅ | ✅ | `Outer.Companion.x`；加注解后 `Outer.x` |
| `internal` | ✅ | ✅ | ✅ | ❌ | JVM 上是 public（名字带模块后缀），Java 可绕过，不保证 |
| `private` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `protected` | ✅ | 语义含糊 | — | — | 不建议使用，用 `internal`/`private` 表达意图 |
| `public const val` | ✅ | ✅ | ✅ | ✅ | `Outer.A`，内联后无 getter |

### companion 内部能访问外部类的什么

| 外部类成员 | 可访问 | 说明 |
|---|---|---|
| `private` 构造器 | ✅ | 工厂模式的基础 |
| `private` 成员函数/属性 | ✅ | 双向可见 |
| 外部类的泛型类型参数 `T` | ❌ | companion 是独立类，没有 `T`，编译报错 |
| 外部类的实例成员 | ❌ | companion 没有外部实例引用，只能显式传参 |
| 外部类的 `this` | ❌ | companion 里的 `this` 是 Companion 本身 |

```kotlin
class Session private constructor(private val id: String) {
    private val cache = mutableMapOf<String, String>()

    companion object {
        private const val PREFIX = "s_"

        fun create(id: String) = Session(PREFIX + id)   // ✅ 碰 private 构造器
        fun size(s: Session) = s.cache.size             // ✅ 碰外部 private 属性
    }

    fun label() = PREFIX                                // ✅ 反向访问 companion 的 private
}
```

### 扩展函数挂在 companion 上

```kotlin
fun Session.Companion.fromJson(json: String): Session = Session.create(json)

val s = Session.fromJson("{}")   // 看着像"静态扩展"，实际接收者是 Companion 实例
```

注意：扩展函数拿不到 companion 的 `private`，只能用它公开的成员。

## 四、注解体系

| 注解 / 修饰 | 作用 | 字节码结果 | 限制 |
|---|---|---|---|
| 无 | Kotlin 侧 `Outer.x` 可用 | 只有 Companion 上的实例成员 | Java 必须 `Outer.Companion.x` |
| `@JvmStatic` | 在外部类生成静态桥接 | `Outer` 多一个 static 方法/静态 getter，内部转调 | 只能用于 object / companion 的成员 |
| `@JvmField` | 属性直接暴露为静态字段 | `Outer` 多一个 public static 字段，无 getter/setter | 必须有幕后字段、不能 private、不能有自定义访问器、不能与 `const` 同用 |
| `const val` | 编译期常量 | 静态字段 + 调用处内联字面量 | 仅顶层/object/companion，类型限 `String` 与基本类型 |
| `@JvmName("x")` | 改 Java 可见名 | 生成的静态成员用新名字 | 需搭配 `@JvmStatic` 才作用到外部类 |
| `@JvmOverloads` | 为默认参数生成重载 | 多个重载方法 | 和 `@JvmStatic` 组合时行为随版本有差异，用 Java 调用方验证一次 |
| `@Synchronized` | 给方法加 monitor | 锁的是 **Companion 实例**，不是 `Outer.class` | 与 Java `static synchronized` 不互斥 ⚠️ |

一组完整用法：

```kotlin
class NetClient private constructor() {
    companion object {
        const val DEFAULT_TIMEOUT = 10_000           // Java: NetClient.DEFAULT_TIMEOUT

        @JvmField val EMPTY = NetClient()            // Java: NetClient.EMPTY

        @JvmStatic
        @JvmName("newInstance")
        fun create(): NetClient = NetClient()        // Java: NetClient.newInstance()
    }
}
```

### 加注解后编译器到底改了什么

```kotlin
class Config private constructor() {
    companion object {
        const val A = 1
        val b = 2
        @JvmField val c = 3
        @JvmStatic val d = 4
        @JvmStatic fun s() {}
        @JvmStatic @Synchronized fun reload() {}
    }
}
```

反编译后：

```java
public final class Config {
    public static final int A = 1;                     // const：真静态常量
    public static final int c = 3;                     // @JvmField：真静态字段
    public static final Config.Companion Companion;    // 仍然是唯一的实例字段

    public static final int  getD() { return Companion.getD(); }   // @JvmStatic：壳
    public static final void s()    { Companion.s(); }             // @JvmStatic：壳
    public static final void reload() { Companion.reload(); }      // 壳自己不加锁

    public static final class Companion {
        private final int b = 2;          // 普通 val
        private final int d = 4;          // 注意：@JvmStatic 没有把字段搬过来
        public final int getB() { return b; }
        public final int getD() { return d; }              // 壳调的就是它
        public final void s() { ... }
        public final synchronized void reload() { ... }    // 锁 = this = Companion
    }
}
```

四种落点：

```
① @JvmField / const val  ──►  字段搬到 Config.class，变 static，去掉访问器
② @JvmStatic            ──►  真身留在 Companion，Config 上加 static 转发壳
③ @JvmName              ──►  只改 JVM 层名字，源码名不变
④ @Synchronized         ──►  在真身上打 ACC_SYNCHRONIZED，锁住 this
```

| 注解 | `Config.class` 上新增 | `Companion` 变化 | 调用开销 | 关键副作用 |
|---|---|---|---|---|
| 无 | 只有 `Companion` 字段 | 实例字段 + 实例 getter | 一次静态读 + 一次实例调用 | Java 必须写 `Config.Companion.getB()` |
| `const val` | `static final` 字段 | 字段不存在 | **零**（调用处内联成字面量） | 改值不重编译依赖方 = 旧值 |
| `@JvmField` | `static` 字段 | 字段被搬走，没有 getter | **零**（直接 `getstatic`） | 失去封装；`var` 会变成可变静态字段 |
| `@JvmStatic` | `static` 方法 / 静态 getter（壳） | 字段和方法原位不动 | 多一层转发（JIT 一般内联掉） | 字段仍在 Companion 实例上，**不是静态字段** |
| `@Synchronized` | 壳不加锁 | 真身加锁 | 无 | 锁的是 Companion 实例，不是 `Config.class` |

### 三处容易忽略的细节

**1. `@JvmStatic` 加在 `val` 上，语义是"静态 getter"，不是"静态字段"**

`d` 的存储位置还在 Companion 实例里，`Config.getD()` 只是一层转发。所以：

- 反射 `Config::class.java.getDeclaredField("d")` 仍然失败，得用 `getDeclaredMethod("getD")`；
- 序列化 / ORM 框架按字段扫描时看不到它；
- 内存上它依旧是堆里对象的一个字段，不是方法区的静态变量。

这也解释了 Parcelable 为什么必须用 `@JvmField`：框架是用 `clazz.getField("CREATOR")` 找**字段**的，你给一个静态方法它找不到。

**2. 壳是"转发"，不是"复制"**

`Config.s()` 的方法体只有一句 `Companion.s()`，逻辑只有一份，改真身两边同时生效，不存在"两份实现走偏"的问题。代价是多一层栈帧，但这种静态转发正是 JIT 最优先内联的形态，运行时开销可忽略。

**3. `@Synchronized` 的锁落在真身，壳是空手进去的**

`synchronized` 修饰在 `Companion.reload()` 上，monitor 是 Companion 对象。Java 侧写 `synchronized (Config.class) { ... }` 与它**完全不互斥**——Kotlin/Java 混用时最隐蔽的并发 bug。真要跨语言互斥，自己声明 `private val LOCK = Any()`。

### 什么时候必须加

| 场景 | 需要 | 原因 |
|---|---|---|
| Java 直接调 `Config.s()` | `@JvmStatic` | 否则只能 `Config.Companion.s()` |
| 反射 `getDeclaredMethod("s")` | `@JvmStatic` | 桥接方法才在 `Config` 上 |
| JUnit4 `@BeforeClass` | `@JvmStatic` | 框架要求方法 static |
| Parcelable `CREATOR` | `@JvmField` | 框架按**字段**反射查找 |
| 注解参数、`when` 分支 | `const val` | 必须是编译期常量 |
| 想省掉 getter 那一层 | `@JvmField` | 字段直接搬出去 |
| 与 Java `synchronized(Class)` 互斥 | 都不能用 | 锁的不是同一个对象 |

**一句话总结：`@JvmField` 是"搬"，`@JvmStatic` 是"加壳"，`const val` 是"内联"，`@Synchronized` 是"改锁的落点"。判断 Java 侧能不能用，只看 `Config.class` 上有没有对应的字段或方法。**

验证方式：`javap -p -c Config.class`，或在 Android Studio 里双击 class 看 Decompiled 视图。

### Android 上最常见的三个注解场景

```kotlin
// 1. Parcelable 的 CREATOR 必须是 Java 静态字段
class User(val id: Int) : Parcelable {
    companion object {
        @JvmField
        val CREATOR = object : Parcelable.Creator<User> {
            override fun createFromParcel(p: Parcel) = User(p.readInt())
            override fun newArray(size: Int) = arrayOfNulls<User>(size)
        }
    }
    override fun writeToParcel(dest: Parcel, flags: Int) { dest.writeInt(id) }
    override fun describeContents() = 0
}
```

```kotlin
// 2. JUnit4 的 @BeforeClass 要求方法是 static
class DbTest {
    companion object {
        @JvmStatic @BeforeClass fun setUpAll() { /* ... */ }
    }
}
```

```kotlin
// 3. 注解处理器 / 反射调用：没有 @JvmStatic 就找不到方法
val m = Foo::class.java.getDeclaredMethod("s")     // 不加 @JvmStatic 会抛 NoSuchMethodException
```

## 五、四种"类级成员"方案对比

| 维度 | `companion object` | 普通嵌套类 `class Nested` | 内部类 `inner class` | 嵌套 `object` | 顶层函数 | Java `static` |
|---|---|---|---|---|---|---|
| 实例数量 | 1（外部类持有） | 任意 | 任意 | 1（自身持有） | 无 | 无 |
| 调用写法 | `Outer.f()` | `Outer.Nested()` | `outer.Inner()` | `Outer.Helper.f()` | `f()` / `FileKt` | `Outer.f()` |
| 持有外部实例引用 | 否 | 否 | **是**（隐式 `this@Outer`） | 否 | 否 | 否 |
| 访问外部 private | ✅ 含 private 构造器 | ❌ 只能走 `Outer.xxx` 类级成员 | ✅ | ❌ | ❌ | ✅ |
| 初始化时机 | 外部类初始化时 | 首次 `new` | 随外部实例 | 首次访问 Helper | 首次访问该文件类 | 类初始化 |
| 能实现接口/被传递 | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| 被子类"继承" | ❌ | — | — | — | — | ✅ 可用 `Sub.f()` |
| 数量限制 | 每类 1 个 | 不限 | 不限 | 不限 | 不限 | — |

companion 与嵌套 object 的分工，看这段就清楚：

```kotlin
class Crypto {
    companion object { fun md5(s: String) = ... }   // Crypto.md5()，就是这个类的类级能力
    object Const { const val KEY = "k" }            // Crypto.Const.KEY，二级命名空间
}
```

## 六、容易踩的坑

**1. 静态持有 Context → 泄漏到进程结束**

```kotlin
companion object { var context: Context? = null }   // ⚠️ 传 Activity 进来就泄漏
```

Companion 被 static 字段强引用，生命周期等于类加载器。只放 `applicationContext`，或者干脆走 Application 单例 / 依赖注入。

**2. 以为 `Outer.member` 就是 static**

现象：Java 编译报 `non-static method cannot be referenced from a static context`；JUnit4 报 "must be static"；反射 `NoSuchMethodException`。
原因：默认只有 `Outer.Companion.member()`，静态的那个壳要 `@JvmStatic` 才生成。

**3. `@Synchronized` 锁错对象**

```kotlin
companion object {
    @Synchronized fun init() { ... }        // 锁的是 Companion 实例
}
```

Java 侧 `synchronized (Outer.class) { ... }` 与它**不互斥**，Kotlin/Java 混用时并发保护直接失效。统一用专用锁对象：`private val LOCK = Any()`。

**4. 泛型类型参数拿不到**

```kotlin
class Api<T> {
    companion object {
        // fun of(t: T) = ...              ❌ 编译错误：companion 里没有 T
        fun <R> of(r: R) = ...             // ✅ 自己声明泛型
    }
}
```

**5. companion 不被继承**

```kotlin
open class Base { companion object { const val TAG = "Base" } }
class Sub : Base()

Base.TAG     // ✅
// Sub.TAG   ❌ 编译不过
```

Java 的 static 成员可以用 `Sub.tag` 访问，迁移代码时这一点最容易被"看起来一样"骗到。

**6. `const val` 是编译期内联**

改了常量值，只重编译库模块、没重编译依赖方 → 依赖方还是旧值。多模块、多渠道、热修复场景下是典型事故。需要运行时读取就用 `@JvmField val` 或普通 `val`。

**7. 初始化顺序 / 循环依赖**

```kotlin
object A { val x = B.y }
object B { val y = A.x }     // 其中一个会读到 0 / null
```

两个线程分别触发相互依赖的两个类时，还会撞上类初始化死锁——ANR 栈里能看到卡在 `<clinit>`。

**8. companion 里做"加载即执行"的事**

注册监听、读文件、初始化 SDK 都别放 `init`：类一被触碰就执行，可能早于 `Application.onCreate`。

**9. 命名 companion 后还写 `Outer.Companion`**

`companion object Factory` 之后 `Outer.Companion` 不存在了，只有 `Outer.Factory`。

**10. 把 companion 当万能工具箱**

一个类里堆二十个不相干函数，内聚性直接归零。按职责拆：纯工具 → 顶层函数；逻辑分组 → 嵌套 object；只有"这个类的类级能力"才进 companion。

## 七、选型决策

```
这些成员需要跟某个类绑定吗？
├─ 不需要（纯工具、无归属） ─────────────► 顶层函数 / 顶层常量
└─ 需要
   ├─ 要访问该类的 private（构造器、属性） ─► companion ✅
   ├─ 要 Outer.xxx 这种直呼写法（工厂/常量/Builder）► companion ✅
   ├─ 只要逻辑分组、不必类名直呼 ─────────► 嵌套 object（Outer.Helper.xxx）
   └─ 要有实例状态、可能多次创建 ─────────► 普通嵌套类 class Nested
```

## 要点速记

1. companion 是"类持有的唯一对象"，不是 static；`Outer.m()` = `getstatic Companion` + `invokevirtual`。
2. private 双向可见：companion 能碰外部 private 构造器，外部类也能碰 companion 的 private。
3. companion 拿不到外部泛型 `T`，也没有外部实例引用，`this` 指的是 Companion 自己。
4. 初始化跟着外部类走：`new Foo()` 就会创建 Companion；`const val` 连类初始化都不触发。
5. Java 想"当 static 用"，只有三条路：`@JvmStatic`、`@JvmField`、`const val`。
6. `@Synchronized` 锁的是 Companion 实例，和 `synchronized(Outer.class)` 不互斥。
7. companion 不被子类继承，`Sub.CONST` 不可用。
8. `const val` 内联，跨模块改值必须重编译依赖方。
9. Parcelable 的 `CREATOR` 用 `@JvmField`，JUnit4 的 `@BeforeClass` 用 `@JvmStatic`。
10. companion 的价值只有三个：归属、private 访问、工厂；纯工具函数放顶层。
11. 注解的本质是四种落点：`@JvmField` 搬字段、`@JvmStatic` 加壳、`const val` 内联、`@Synchronized` 改锁；判断 Java 能否直接用，只看 `Foo.class` 上有没有那个字段或方法。
