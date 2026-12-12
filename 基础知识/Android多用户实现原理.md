# Android 多用户实现原理

> 适用范围：Android 4.2（多用户引入）至 Android 14+；含车机（AAOS）无头用户模式
> 主线：Linux UID 隔离 → userId 编码 → 数据目录隔离 → 系统服务多用户化 → 用户类型 → 创建/切换/管理

## 〇、全景图

```
┌────────────────────────────────────────────────────────────┐
│ 应用视角：每个用户空间 = 独立的"手机"                        │
│   用户 0（机主）   用户 10（家人）   用户 11（访客）          │
│        │                  │                  │              │
│        ▼                  ▼                  ▼              │
│ ┌────────────┐    ┌────────────┐    ┌────────────┐          │
│ │ 独立数据目录│    │ 独立数据目录│    │ 独立数据目录│          │
│ │ 独立进程UID │    │ 独立进程UID │    │ 独立进程UID │          │
│ │ 独立权限状态│    │ 独立权限状态│    │ 独立权限状态│          │
│ └────────────┘    └────────────┘    └────────────┘          │
│        └──────────┬─────────┴────────────────┘              │
│                   ▼                                          │
│ ┌──────────────────────────────────────────────┐            │
│ │ 系统服务层（共享一份）                         │            │
│ │ UserManagerService：账户管理                  │            │
│ │ PackageManagerService：每用户安装/授权状态     │            │
│ │ ActivityManagerService：用户切换/生命周期      │            │
│ └──────────────────────────────────────────────┘            │
│                   ▼                                          │
│ ┌──────────────────────────────────────────────┐            │
│ │ Linux 内核：UID 权限模型（隔离的真正执行者）    │            │
│ └──────────────────────────────────────────────┘            │
└────────────────────────────────────────────────────────────┘
```

**关键认知：多用户隔离不是新发明的机制，而是复用 Linux 的 UID 权限模型，在其上叠加"用户维度"编码——同一个应用在不同用户下是两个不同的 Linux 身份，内核层面天然互相不可见。**

---

## 一、核心机制：UID 双层编码

Android 把 32 位 Linux UID 拆成两段，这是多用户实现的核心：

```
UID = userId × 100000 + appId

例：userId=10（第二个普通用户）的微信
    appId = 10201（微信在本设备的应用 ID，全设备唯一）
    UID   = 10 × 100000 + 10201 = 1010201
```

| 段 | 含义 | 隔离作用 |
|---|---|---|
| userId（高位段） | 属于哪个用户空间 | 用户间隔离：不同用户的 UID 必然不同，Linux 权限模型直接生效 |
| appId（低位段） | 是哪个应用 | 用户内隔离：同用户的应用间沙箱（沿用单用户时代的机制） |

相关代码常量（`Process` / `UserHandle`）：

```java
Process.FIRST_APPLICATION_UID   = 10000      // appId 起始
Process.LAST_APPLICATION_UID    = 19999
UserHandle.PER_USER_RANGE       = 100000     // userId 步长
UserHandle.getUserId(uid)                    // 从 UID 反解 userId
UserHandle.getUid(userId, appId)             // 拼出完整 UID
```

**关键认知：`PER_USER_RANGE = 100000` 意味着每个用户空间最多容纳 9 万个应用身份，且 userId 不同的 UID 数学上不可能重叠——隔离由编码规则保证，不靠运行时检查。**

---

## 二、数据目录隔离

APK 全设备只装一份，数据每用户一份：

```
/data/app/com.tencent.mm-xxx.apk        ← APK 本体，全设备共享
/data/user/0/com.tencent.mm/            ← 用户 0（机主）的数据
/data/user/10/com.tencent.mm/           ← 用户 10 的数据（完全独立）
/data/user_de/0/com.tencent.mm/         ← 设备加密（DE）存储：开机即可访问，与用户解锁无关
/data/user/0/... 对应 CE（凭据加密）存储：该用户解锁后才可读
```

| 存储 | 加密绑定 | 可访问时机 |
|---|---|---|
| CE（Credential Encrypted） | 用户解锁凭据 | 该用户输入锁屏密码后 |
| DE（Device Encrypted） | 设备密钥 | 开机即可（闹钟、来电等锁前功能用） |

每个用户的数据目录还包含：独立的权限授予记录、独立的 SharedPreferences/数据库/文件、独立的缓存。**同一应用在用户 0 和用户 10 看起来是"两个装好的应用"：各自登录、各自数据、互不可见。**

---

## 三、系统服务的多用户支持

| 系统服务 | 多用户职责 |
|---|---|
| `UserManagerService` | 用户账户 CRUD、用户元信息持久化（`/data/system/users/<id>.xml`）、用户限制（restrictions）管理 |
| `PackageManagerService` | 每用户独立的安装状态表（同一 APK 可对某用户"卸载"而对其他用户保留）、每用户运行时授权记录 |
| `ActivityManagerService` | 用户启动/切换/停止、按用户拉起组件（`startActivityAsUser`）、每用户独立的任务栈与最近任务 |
| `WindowManagerService` | 每用户独立的窗口层级与输入焦点隔离 |
| `StorageManagerService` | 每用户 CE 密钥管理、`/data/user/<id>/` 目录创建与挂载 |
| `SystemServer` | 每个启动的用户有独立的系统服务逻辑实例（如每用户独立的 ActivityStarter 状态） |

**关键认知：系统服务是"一份代码、多份状态"——服务进程共享，但几乎所有用户态状态（安装、授权、任务栈、窗口）都按 userId 维度分表管理。**

---

## 四、用户类型

| 类型 | userId | 特点 | 典型场景 |
|---|---|---|---|
| **机主（System/Owner）** | 0 | 唯一拥有完整控制权，可管理其他用户；不可删除 | 设备主人 |
| **次要用户（Secondary）** | 10、11、12… | 完整独立空间，有自己的桌面/应用/设置；切换后可后台保活（受内存压力） | 家人共用设备 |
| **访客（Guest）** | 动态分配 | 临时用户，退出即清除数据；能力受限制集合约束 | 临时外借 |
| **托管配置（Managed Profile）** | 10+（与父用户绑定） | 工作资料：叠加在同一桌面上的隔离空间，由 Device Policy 管控，应用带公文包角标；与父用户共享部分系统设置 | BYOD 办公 |
| **无头系统用户（Headless System User）** | 0（不登录 UI） | 用户 0 只跑系统服务不显示界面，人类用户从 10 开始；支持多驾驶员配置 | 车机（AAOS）、系统设备 |

用户信息持久化结构：

```
/data/system/users/0.xml        ← 每用户一个元信息文件
/data/system/users/userlist.xml ← 全部用户列表
```

### 4.1 默认系统用户（userId 0）：每台设备出厂自带

**userId 0 是每台安卓设备出厂就存在、且永远删不掉的系统用户**——多用户体系规定 0 为 System User，开机即存在，`pm remove-user 0` 会被系统拒绝。它是一个完整的用户空间（独立数据目录、独立应用列表），但地位特殊：拥有管理其他用户的权力。

命名随设备形态变化：普通手机上叫"机主/Owner"，车机（AAOS）上惯例命名为"司机"（对应驾驶位）。

### 4.2 `pm list users` 输出解读

```
$ adb shell pm list users
Users:
  UserInfo{0:司机:813} running
  UserInfo{10:访客:414}
  UserInfo{13:乘客者No.bBfOZ:410} running
  UserInfo{14:项羽:410}
```

输出格式：`UserInfo{userId:名字:flags}`，末尾 `running` 表示该用户已启动运行中（未标注 = STOPPED，进程已杀、数据已锁定）。

flags 是十六进制位标志，常用位对照：

| flag 值 | 名称 | 含义 |
|---|---|---|
| 0x0001 | PRIMARY | 设备主用户 |
| 0x0002 | ADMIN | 管理员（可管理其他用户） |
| 0x0004 | GUEST | 访客 |
| 0x0008 | RESTRICTED | 受限用户 |
| 0x0010 | INITIALIZED | 已完成首次初始化 |
| 0x0020 | MANAGED_PROFILE | 托管配置（工作资料） |
| 0x0100 | EPHEMERAL | 临时用户（退出即销毁） |
| 0x0400 | FULL | 完整用户（非受限、非 profile） |
| 0x0800 | SYSTEM | 系统用户（仅 userId 0 有） |

上面车机输出的解码示例：

| 用户 | flags | 解码 | 身份 |
|---|---|---|---|
| 司机 | 813 | 0x800 SYSTEM + 0x2 ADMIN + 0x1 PRIMARY + 0x10 INITIALIZED | 系统用户：出厂自带、不可删除、管理员、主用户 |
| 访客 | 414 | 0x400 FULL + 0x4 GUEST + 0x10 INITIALIZED | 访客用户，退出即清数据 |
| 乘客者No.bBfOZ | 410 | 0x400 FULL + 0x10 INITIALIZED | 普通次要用户（系统自动生成的临时名） |
| 项羽 | 410 | 0x400 FULL + 0x10 INITIALIZED | 普通次要用户（手动创建、已命名） |

**判断无头模式的方法**：车机上若用户 0 有 UI 且 running（如上例），是"司机即系统用户"的传统 AAOS 配置；若用户 0 不出现在登录界面、人类用户从 10 开始，则是无头系统用户（Headless System User）模式。

**关键认知：记住 0x800=SYSTEM、0x1=PRIMARY、0x4=GUEST 这几个位，就能一眼读出任何设备上的用户构成。**

---

## 五、创建用户：完整流程

### 5.1 入口

- 用户侧：设置 → 系统 → 多用户 → 添加用户/访客
- 工作资料：MDM（Device Policy）或公司应用触发
- 调试：`adb shell pm create-user <name>`（注意：系统里没有 `user` 这个 shell 命令，`user create` 会报 `inaccessible or not found`）

### 5.2 系统内部流程

```
1. UserManagerService.createUser(name, flags)
2. 分配 userId：从 10 起找最小空闲号
3. 写入 /data/system/users/<id>.xml + 更新 userlist.xml
4. 广播 USER_ADDED，各系统服务初始化该用户状态：
   - PMS：建立空的每用户安装状态表
   - StorageManagerService：创建 /data/user/<id>/、生成 CE 密钥
5. 首次启动用户（USER_STARTED）：
   - SystemServer 为该用户拉起专属服务实例
   - Launcher、SystemUI 在该用户空间内启动
6. 用户解锁（USER_UNLOCKED）：CE 存储可访问，应用可完整运行
```

### 5.3 常用 adb 命令

```bash
adb shell pm list users                  # 列出所有用户（含类型与状态）
adb shell am get-current-user            # 当前前台用户
adb shell pm create-user test            # 创建普通用户（成功返回 Success: created user id N）
adb shell pm create-user --guest test    # 创建访客用户
adb shell pm create-user --ephemeral test  # 创建临时用户（重启即删）
adb shell am switch-user 10              # 切换到用户 10
adb shell am start-user 10               # 后台启动用户（不切换）
adb shell am stop-user 10                # 停止用户（杀进程、锁数据）
adb shell pm install --user 10 xx.apk    # 只给用户 10 安装
adb shell pm uninstall --user 10 pkg     # 只在用户 10 卸载（其他用户保留）
adb shell pm remove-user 10              # 删除用户
```

> 注意：`pm create-user` / `pm remove-user` 需要 `CREATE_USERS` 特权，用户版（user build）设备上 adb shell 可能报 `SecurityException`，需 root（`adb root`）或 userdebug 系统；车机固件也可能直接限制 adb 创建用户。

---

## 六、管理用户：状态机与切换

### 6.1 用户状态机

```
STATE_BOOTING → STATE_RUNNING_INIT → STATE_RUNNING_UNLOCKED
                        │
                STATE_STOPPING → STATE_STOPPED
```

| 状态 | 含义 |
|---|---|
| RUNNING_INIT | 用户进程已拉起，CE 未解锁 |
| RUNNING_UNLOCKED | 用户已解锁，完整可用 |
| STOPPING/STOPPED | 后台被停：杀全部进程、锁定 CE 存储、释放资源 |

### 6.2 切换与调度策略

- **切换**（`am switch-user`）：当前用户可进后台保活；系统按内存压力决定后台用户保活还是停止（`am stop-user` 手动停止）。
- **前台唯一**：同一时刻只有一个前台用户持有 UI 与输入焦点。
- **用户限制**：`UserManager` 的 restriction 集合（如 `DISALLOW_INSTALL_APPS`、`DISALLOW_ADD_USER`、`DISALLOW_FACTORY_RESET`），访客/儿童用户/工作资料靠它管控；Device Policy 可强制。

### 6.3 应用层 API 与边界

```kotlin
val um = context.getSystemService(UserManager::class.java)
um.userProfiles              // 当前用户关联的 profile（含工作资料）
um.isGuestUser
um.serialNumberForUser       // 用户序列号

// 跨用户操作（需 INTERACT_ACROSS_USERS / 系统签名权限，普通应用拿不到）
context.startActivityAsUser(intent, UserHandle.of(10))
context.createPackageContextAsUser(pkg, 0, userHandle)
```

**普通应用的边界**：只能访问自己所在用户空间及关联 profile（如工作资料的跨 profile 单点登录）；枚举其他用户、跨用户启动组件均为特权能力——这本身就是多用户安全模型的一部分。

---

## 七、要点速记

1. 多用户 = Linux UID 隔离 + userId 编码（`UID = userId×100000 + appId`），隔离由编码规则在内核层保证。
2. APK 全设备一份，数据/进程/权限状态每用户一份；CE 加密把数据可读性与"用户解锁"绑定。
3. 五类用户：机主(0)、次要用户、访客、工作资料、无头系统用户（车机）。
4. userId 0 是每台设备出厂自带、不可删除的系统用户；手机上叫"机主"，车机上惯例叫"司机"。
5. `pm list users` 输出 `UserInfo{userId:名字:flags}`；flags 记住 0x800=SYSTEM、0x1=PRIMARY、0x4=GUEST 即可速读用户构成。
6. `UserManagerService` 管账户，PMS 管每用户安装/授权，AMS 管切换与生命周期，StorageManager 管每用户密钥与目录。
7. 用户状态机：BOOTING → RUNNING_INIT → RUNNING_UNLOCKED → STOPPING → STOPPED；同一时刻只有一个前台用户。
8. 普通应用被锁在自己用户空间内，跨用户操作是系统/特权应用能力。
9. 调试核心命令：`pm list users`、`pm create-user`、`am switch-user`、`pm install --user`、`am stop-user`、`pm remove-user`。
