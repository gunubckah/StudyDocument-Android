# Kotlin 作用域函数对比：let、run、with、apply、also

## 一、核心差异：两个维度

| 维度 | 取值 |
|---|---|
| 上下文对象引用方式 | `it`（作为参数） / `this`（作为接收者） |
| 返回值 | 上下文对象本身 / Lambda 最后一行结果 |

## 二、逐个说明

### let
- 引用：`it`；返回：Lambda 最后一行结果
- 用途：对非空对象执行操作并返回结果；配合 `?.` 做空安全处理

```kotlin
val len = str?.let { it.trim().length } ?: 0
```

### run
- 引用：`this`；返回：Lambda 最后一行结果
- 用途：对对象做计算并返回结果；独立 `run { }` 可作为作用域块

```kotlin
val age = person.run { "$name - $age" }
```

### with
- 引用：`this`；返回：Lambda 最后一行结果
- 用途：对同一对象多次操作（非扩展函数，对象作为参数传入）

```kotlin
val desc = with(person) { "$name - $age" }
```

### apply
- 引用：`this`；返回：对象本身
- 用途：对象初始化/配置（Builder 风格）

```kotlin
val intent = Intent().apply {
    action = Intent.ACTION_VIEW
    data = uri
}
```

### also
- 引用：`it`；返回：对象本身
- 用途：副作用操作（日志、调试、链式调用中插入处理）

```kotlin
val list = mutableListOf(1, 2).also { println("创建: $it") }
```

## 三、选择口诀

- 需要返回**结果** → `let`（用 it）/ `run`、`with`（用 this）
- 需要返回**对象本身** → `apply`（配置，用 this）/ `also`（副作用，用 it）
- `run` 与 `with` 功能相同：`with(obj) { }` 等价于 `obj.run { }`，`with` 需对象可空时用 `run`

## 四、对比总表

| 函数 | 对象引用 | 返回值 | 典型场景 | 示例 |
|---|---|---|---|---|
| `let` | `it` | Lambda 结果 | 空安全转换、结果计算 | `obj?.let { ... }` |
| `run` | `this` | Lambda 结果 | 对象计算、作用域块 | `obj.run { ... }` |
| `with` | `this` | Lambda 结果 | 对同一对象多次操作 | `with(obj) { ... }` |
| `apply` | `this` | 对象本身 | 对象初始化/配置 | `Intent().apply { ... }` |
| `also` | `it` | 对象本身 | 日志、副作用、链式插入 | `obj.also { log(it) }` |
