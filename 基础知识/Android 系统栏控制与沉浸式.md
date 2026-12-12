# Android 系统栏控制与沉浸式

> 一句话：**ActionBar 是应用自己的 View，状态栏/导航栏是系统窗口装饰**；前者用 `supportActionBar.hide()`，后者只能通过 `WindowInsetsController` 控制。
> 主线：三层栏的归属 → 窗口模型 → 核心 API → 手势语义 → 常见实现 → 版本演进 → 坑

## 〇、全景

```
┌───────────────────────────────────────────────┐
│ 状态栏 Status Bar      时间 / 电量 / 信号       │  ← SystemUI 绘制，属于"窗口装饰"
├───────────────────────────────────────────────┤
│ ActionBar / Toolbar    标题 / 返回 / 菜单       │  ← 应用窗口内的一个 View
├───────────────────────────────────────────────┤
│                                               │
│              内容区 Content                    │
│                                               │
├───────────────────────────────────────────────┤
│ 导航栏 Navigation Bar  返回 / Home / 最近任务   │  ← SystemUI 绘制，属于"窗口装饰"
└───────────────────────────────────────────────┘

三种栏，两套控制体系：
  ActionBar  →  supportActionBar?.hide() / 主题 NoActionBar      （应用层）
  系统栏     →  WindowInsetsControllerCompat.hide/show(...)      （窗口层）
```

| 维度 | ActionBar / Toolbar | 状态栏 | 导航栏 |
|---|---|---|---|
| 归属 | 应用窗口（DecorView 内） | 系统窗口装饰 | 系统窗口装饰 |
| 谁绘制 | 你的进程 | SystemUI | SystemUI |
| 隐藏 API | `supportActionBar?.hide()`、`NoActionBar` 主题 | `hide(Type.statusBars())` | `hide(Type.navigationBars())` |
| 隐藏后果 | 内容区变高、重新布局 | 内容延伸到状态栏区域 | 内容延伸到底部手势区 |
| 影响别的应用 | 否 | 否 | 否 |

**关键认知**：`supportActionBar?.hide()` 只是把一个 View 设为 `GONE`，窗口 inset 不变，状态栏和导航栏一根像素都不会动。两者是完全不同的层级。

## 一、窗口模型：内容为什么能画到系统栏下面

```
Window
└── DecorView
    ├── 系统栏区域（WindowManager 分配，DecorView 之外）
    └── ActionBarOverlayLayout / ContentFrameLayout
        ├── ActionBar（可选）
        └── 你的布局
```

两个开关决定"内容画在哪"：

| 开关 | 效果 |
|---|---|
| `setDecorFitsSystemWindows(window, true)`（默认） | 系统把内容限制在系统栏以内，DecorView 拿到的是"扣除系统栏"的尺寸 |
| `setDecorFitsSystemWindows(window, false)`（edge-to-edge） | 内容铺满整个窗口，系统栏浮在上面，**必须自己处理 insets** |

```kotlin
// androidx.core
WindowCompat.setDecorFitsSystemWindows(window, false)

// androidx.activity 1.8+ 的一行封装（推荐新项目）
enableEdgeToEdge()
```

**不开 edge-to-edge 就隐藏系统栏，得到的是"内容下方一块黑色"而不是真全屏**——这是最常见的第一个坑。

## 二、窗口与页面的层级位置

"页面"（Activity / Fragment）和"窗口"（Window）不是一个维度：Activity 是生命周期单元，它**拥有**一个窗口；Fragment 只是窗口内的一棵 View 子树，**不产生窗口**。

### 2.1 从屏幕到像素的四层

```
Display（物理屏幕）
 └─ DisplayContent（逻辑显示区域；分屏时一个 Display 下有多个 Task 容器）
     └─ Task / ActivityRecord（任务栈：页面按栈序叠放）
         └─ WindowState（窗口；WMS 管理 z 序、位置、可见性、insets 分配）
             └─ Surface（BufferQueue 的生产端，App 绘制结果）
                 └─ SurfaceFlinger（按 z 序合成所有 Surface → 送显）
```

| 层 | 归谁管 | 管什么 |
|---|---|---|
| Task / ActivityRecord | AMS | 页面栈顺序、生命周期 |
| WindowState | WMS | 窗口 z 序、位置、可见性、insets |
| Surface | App / WMS | 一块可绘制的缓冲区 |
| SurfaceFlinger | 系统 | 把所有 Surface 按 z 合成一帧 |

### 2.2 Z 轴：谁盖谁

```
        ▲ 更靠上
        │  ⑦ 系统级窗口：Toast、ANR 对话框、音量条、锁屏
        │  ⑥ 系统装饰：状态栏、导航栏（SystemUI 的独立 Surface）
        │  ⑤ 输入法 IME（能盖住导航栏）
        │  ④ 应用悬浮窗 TYPE_APPLICATION_OVERLAY（需 SYSTEM_ALERT_WINDOW）
        │  ③ 子窗口：Dialog、PopupWindow、Menu（挂在 Activity 的窗口 token 上）
        │  ② 应用窗口：Activity
        │  ① 壁纸 Wallpaper
        ▼ 更靠下
```

三条关键结论：

- 状态栏/导航栏是 SystemUI 进程的**独立窗口**，不是 Activity 布局的一部分，`setContentView` 里任何 View 都盖不住它们；
- `TYPE_APPLICATION_OVERLAY` 的官方语义是"在所有 Activity 之上、在状态栏/IME 等关键系统窗口之下"；
- 具体层值由 `WindowManagerPolicy.getWindowLayerFromTypeLw` 按 `type` 计算，机型可能微调，真实顺序用 `adb shell dumpsys window windows` 看。

### 2.3 一个窗口内部：DecorView 的骨架

```
DecorView (FrameLayout，占据整个窗口)
└─ ActionBarOverlayLayout（AppCompat）
   ├─ ContentFrameLayout   id = android.R.id.content    ← setContentView 塞这里
   │   └─ 你的布局（Fragment 的视图也挂在这棵树上）
   └─ ActionBarContainer（只有存在 ActionBar 时才创建）
```

- `setContentView` 的真正父容器是 `android.R.id.content`，不是 DecorView；
- Fragment 没有自己的窗口，`onCreateView` 返回的 View 只是挂进这棵树；
- `DialogFragment` 是例外：它内部有个 `Dialog`，**Dialog 有独立窗口**（子窗口层），所以能浮在 Activity 之上。

### 2.4 调节窗口层级的三种手段

| 手段 | 作用 | 限制 |
|---|---|---|
| `WindowManager.LayoutParams.type` | 决定窗口落在哪一层 | 系统级 type 需要对应权限 |
| `gravity` + `x` / `y` | 决定窗口在屏幕上的位置 | 受父容器与 insets 约束 |
| `FLAG_NOT_TOUCHABLE` / `FLAG_NOT_FOCUSABLE` | 决定是否参与触摸与焦点 | 会影响 IME、返回键行为 |

应用内想"盖住别的东西"只能用 `elevation`，但 **`elevation` 只在同一个窗口内有效**，跨窗口一律无效——这是第一反应最容易走错的地方。

### 2.5 层级如何决定触摸与 insets

- **触摸**：InputDispatcher 按 z 从上往下找第一个可触摸窗口，命中的是**窗口**，不是 View；窗口内部才按 View 树分发。
- **insets**：来自"盖在你窗口之上的系统窗口"。状态栏占住顶部 → 产生 statusBars inset；IME 弹出 → 产生 ime inset。**insets 本质是层级关系的产物**，不是凭空给的数值。
- **沉浸式**：`hide()` 只是把系统栏窗口设为不可见（WindowState 可见性变化），Surface 仍在、手势区域仍归系统管——这正是"隐藏了但上滑还能唤出"的底层原因。

### 2.6 常见层级问题

| 现象 | 根因 | 解决 |
|---|---|---|
| Dialog 被输入法顶起或遮挡 | 子窗口层低于 IME 层 | 给 Dialog 窗口设 `SOFT_INPUT_ADJUST_RESIZE`，或改用 BottomSheet |
| 悬浮窗盖不住状态栏 | OVERLAY 层低于系统装饰层 | 盖不住；只能改系统栏外观 |
| PopupWindow 位置偏移 | 锚点 View 在滚动容器内 | `showAsDropDown` 重新测量，或改 `showAtLocation` |
| 自定义 Toast 后台不显示 | Android 11+ 限制后台自定义 Toast | 用系统 Toast 或通知 |
| 分屏下页面被裁 | Task 边界变化，未响应新 insets | 监听 insets 变化重建布局 |

## 三、核心 API

```kotlin
val controller = WindowCompat.getInsetsController(window, window.decorView)
controller.hide(WindowInsetsCompat.Type.systemBars())   // 状态栏 + 导航栏 + 字幕栏
controller.show(WindowInsetsCompat.Type.systemBars())
```

`WindowInsetsCompat.Type` 常用值：

| Type | 覆盖 |
|---|---|
| `systemBars()` | statusBars + navigationBars + captionBar |
| `statusBars()` | 顶部状态栏 |
| `navigationBars()` | 底部导航栏（三键或手势条） |
| `captionBar()` | 自由窗口模式的标题栏 |
| `ime()` | 软键盘 |
| `displayCutout()` | 刘海/挖孔 |
| `systemGestures()` | 系统手势区域 |

### 三种 systemBarsBehavior

| Behavior | 边缘滑动 | 点击屏幕 | 显示后自动隐藏 |
|---|---|---|---|
| `BEHAVIOR_SHOW_BARS_BY_TOUCH`（API 30 废弃） | ✅ | ✅ | 系统决定 |
| `BEHAVIOR_SHOW_BARS_BY_SWIPE` | ✅ | ❌ | ❌ 一直显示 |
| `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE` | ✅ | ❌ | ✅ 几秒后自动收回 |

**"上滑显示"是系统能力，设 behavior 即可；"点击显示"必须自己监听。** 废弃的 `SHOW_BARS_BY_TOUCH` 看似正合适，但新系统上行为不保证，不要依赖。

## 四、典型实现

```kotlin
class PlayerActivity : AppCompatActivity() {

    private lateinit var controller: WindowInsetsControllerCompat
    private val hideHandler = Handler(Looper.getMainLooper())
    private val autoHide = Runnable { controller.hide(WindowInsetsCompat.Type.systemBars()) }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        WindowCompat.setDecorFitsSystemWindows(window, false)   // ① 先开 edge-to-edge
        setContentView(binding.root)                             // ② 再 setContentView

        controller = WindowCompat.getInsetsController(window, window.decorView)
        controller.systemBarsBehavior =
            WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE

        hideBars()                                               // ③ 进入即隐藏

        binding.root.setOnClickListener { toggleBars() }          // ④ 点击切换
    }

    private fun hideBars() {
        hideHandler.removeCallbacks(autoHide)
        controller.hide(WindowInsetsCompat.Type.systemBars())
    }

    private fun showBars() {
        controller.show(WindowInsetsCompat.Type.systemBars())
        // 系统只在"手势唤起"时自动收回；代码 show() 的不会，要自己定时
        hideHandler.removeCallbacks(autoHide)
        hideHandler.postDelayed(autoHide, 3_000)
    }

    private fun toggleBars() {
        val visible = ViewCompat.getRootWindowInsets(binding.root)
            ?.isVisible(WindowInsetsCompat.Type.systemBars()) == true
        if (visible) hideBars() else showBars()
    }

    override fun onDestroy() {
        hideHandler.removeCallbacks(autoHide)
        super.onDestroy()
    }
}
```

三个必须理解的细节：

1. **`show()` 不会自动隐藏**。`TRANSIENT_BARS_BY_SWIPE` 的"几秒收回"只作用于手势唤起，代码调用属于"永久显示"，必须自己 `postDelayed`。
2. **可见性用 `isVisible()` 查，不要维护布尔变量**。用户手势唤起时你的变量是错的。
3. **调用时机**：`hide()` 要在 `setContentView` 之后（View 已 attach 到窗口），否则部分设备上不生效，必要时 `view.post { }`。

## 五、手势导航 vs 三键导航

底部上滑本身也是"回桌面"手势，系统按力度区分：

| 手势 | 系统行为 |
|---|---|
| 底部短滑 | 唤起导航栏（临时显示，几秒收回） |
| 快速/长距离上滑 | 回桌面 |
| 底部两侧斜滑 | 返回 |

所以：

- **不用自己实现"上滑显示导航栏"**，behavior 设对就成立；
- 用户"滑太猛直接回桌面"是体验问题，不是代码 bug，通常靠引导或首次提示解决；
- 三键导航同理，滑动底部边缘会临时显示三个键。

## 六、insets：开了 edge-to-edge 之后的必修课

系统栏浮在内容上，`show()` 时会盖住你的 UI。要么给内容加 padding，要么让内容自己避开。

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(binding.root) { v, insets ->
    val bars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    v.setPadding(bars.left, bars.top, bars.right, bars.bottom)
    insets
}
```

| 内容类型 | 是否要 padding |
|---|---|
| 视频、全屏图片、游戏画布 | 不要（就该铺满） |
| 标题栏、按钮、列表 | 要（否则被状态栏/导航栏压住） |
| 带 IME 的输入页 | 还要加 `Type.ime()`，配合 `WindowInsetsAnimationCompat` 做平滑顶起 |

只改颜色不改位置时，用外观控制：

```kotlin
controller.isAppearanceLightStatusBars = true      // 状态栏深色图标（浅色背景）
controller.isAppearanceLightNavigationBars = true  // 导航栏深色图标
```

## 七、版本演进

| 版本 | 变化 | 影响 |
|---|---|---|
| API 19 | `SYSTEM_UI_FLAG_IMMERSIVE` / `IMMERSIVE_STICKY` | 沉浸式雏形，现已废弃 |
| API 21 | `FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS`、状态栏着色 | 状态栏可自定义颜色 |
| API 28 | 刘海屏 `layoutInDisplayCutoutMode` | 需要处理 cutout insets |
| API 29 | 手势导航、导航栏透明与对比度强制 | 底部区域语义变化 |
| API 30 | `WindowInsetsController` 正式引入；`systemUiVisibility` 废弃；`setDecorFitsSystemWindows` | **新代码统一走新 API** |
| API 35 | targetSdk 35 强制 edge-to-edge；非浮动窗口挖孔模式默认 `ALWAYS` | 不给 opt-out，必须处理 insets |

Android 15 起"开不开 edge-to-edge"不再是选项（可用 `windowOptOutEdgeToEdgeEnforcement` 临时关闭，但 Android 16 已标记废弃），所以 insets 处理从"可选优化"变成"必做功课"。

## 八、常见坑

| # | 坑 | 现象 | 正确做法 |
|---|---|---|---|
| 1 | 以为 `supportActionBar.hide()` 能全屏 | 只少了标题栏 | 系统栏用 `WindowInsetsController` |
| 2 | 没开 edge-to-edge 就隐藏系统栏 | 内容下方一条黑边 | 先 `setDecorFitsSystemWindows(false)` |
| 3 | 在 `setContentView` 之前 hide | 部分机型无效 | 之后调用，或 `view.post` |
| 4 | 自己 `show()` 后不收回 | 系统栏一直挂着 | `postDelayed` 定时 `hide()` |
| 5 | 用布尔值记可见性 | 手势唤起后状态错乱 | `WindowInsets.isVisible()` |
| 6 | 全屏内容加 padding | 画面被裁一圈 | 全屏内容不要 padding |
| 7 | 继续用 `systemUiVisibility` | API 30+ 行为不稳定 | 换 `WindowInsetsControllerCompat` |
| 8 | 依赖 `BEHAVIOR_SHOW_BARS_BY_TOUCH` | 新系统点击无反应 | 自己监听点击 + `show()` |
| 9 | 横屏刘海区被裁 | 内容显示不全 | `LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES` |
| 10 | 键盘弹出遮挡输入框 | 输入区不可见 | 监听 `Type.ime()` 加 padding 或 `adjustResize` |

## 九、验证方式

```bash
# 当前窗口的 insets 与系统栏可见性（需要 dumpsys window）
adb shell dumpsys window | grep -i -E "mSystemUiVisibility|InsetsSource|statusBar"

# 强制切换导航模式，验证两种模式的适配
adb shell cmd overlay enable com.android.internal.systemui.navbar.gestural
adb shell cmd overlay enable com.android.internal.systemui.navbar.threebutton
```

真机验证清单：

- 手势导航 / 三键导航各走一遍
- 刘海屏横屏、折叠屏展开态
- 系统栏隐藏 → 点击唤出 → 自动收回
- 系统栏显示时，标题栏和按钮是否被压住

## 要点速记

1. ActionBar 是应用的 View，状态栏/导航栏是系统装饰，两套 API 互不相通。
2. `supportActionBar?.hide()` 只隐藏标题栏，不改任何窗口 inset。
3. 系统栏统一用 `WindowCompat.getInsetsController(...)` 控制。
4. 隐藏 `Type.systemBars()` = 状态栏 + 导航栏 + 字幕栏；单独控制就传 `statusBars()` / `navigationBars()`。
5. `TRANSIENT_BARS_BY_SWIPE`：边缘滑动唤起、自动收回，是沉浸式首选。
6. "上滑显示"是系统能力；"点击显示"要自己 `show()` + 定时 `hide()`。
7. `show()` 不会被系统自动收起，别指望 behavior 生效。
8. 判断可见性用 `WindowInsets.isVisible()`，不要自己维护状态。
9. 真全屏的前提是 `setDecorFitsSystemWindows(window, false)`，否则只是黑边。
10. 开了 edge-to-edge 就必须处理 insets，全屏内容除外。
11. `systemUiVisibility` 与 `SHOW_BARS_BY_TOUCH` 都已废弃，新代码不要用。
12. Android 15（targetSdk 35）强制 edge-to-edge，insets 处理变成必做项。
13. Activity 拥有窗口，Fragment 只是窗口内的 View 子树，不产生窗口；DialogFragment 因为有 Dialog 才有独立窗口。
14. Z 序从下往上：壁纸 → Activity → 子窗口（Dialog/Popup）→ 应用悬浮窗 → IME → 状态栏/导航栏 → 系统级窗口。
15. `elevation` 只管同一窗口内的叠放，跨窗口必须靠 `LayoutParams.type` 和权限。

> 基于 Android 官方 WindowInsets / edge-to-edge 文档与 androidx.core、androidx.activity 实现整理，适用于 API 21~35。
