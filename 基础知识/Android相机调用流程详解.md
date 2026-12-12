# Android 相机调用流程详解

> 适用范围：Android 5.0（API 21）至 Android 14+（API 34+）
> 内容涵盖：应用层 API（Camera1 / Camera2 / CameraX）、Framework 层、Native 层、HAL 层、内核驱动的完整调用链路，以及典型业务流程（打开、预览、拍照、录像）的时序分析。

---

## 目录

1. [整体架构总览](#1-整体架构总览)
2. [应用层 API 演进：Camera1 → Camera2 → CameraX](#2-应用层-api-演进)
3. [Camera2 API 核心对象与调用流程](#3-camera2-api-核心对象与调用流程)
4. [CameraX 调用流程](#4-camerax-调用流程)
5. [Framework 层与 Native 层调用链](#5-framework-层与-native-层调用链)
6. [HAL 层（Camera HAL3）](#6-hal-层camera-hal3)
7. [内核与驱动层](#7-内核与驱动层)
8. [典型场景完整时序](#8-典型场景完整时序)
9. [权限与兼容性](#9-权限与兼容性)
10. [常见问题与调试手段](#10-常见问题与调试手段)
11. [附：一图速记调用链](#附一图速记调用链)

---

## 1. 整体架构总览

Android 相机子系统是典型的分层架构，自上而下分为五层：

```
┌─────────────────────────────────────────────────────────┐
│  应用层 (App)                                            │
│  Camera1 API / Camera2 API / CameraX / Intent(系统相机)   │
├─────────────────────────────────────────────────────────┤
│  Java Framework 层                                       │
│  android.hardware.camera2.*                              │
│  CameraManager / CameraDevice / CameraCaptureSession     │
├─────────────────────────────────────────────────────────┤
│  Native 层 (C++)                                         │
│  libcamera2client / cameraserver 进程                    │
│  CameraService / CameraDeviceClient / Camera3Device      │
├─────────────────────────────────────────────────────────┤
│  HAL 层 (Vendor 实现)                                    │
│  camera.provider 进程 (HIDL/AIDL)                        │
│  ICameraProvider / ICameraDevice / ICameraDeviceSession  │
├─────────────────────────────────────────────────────────┤
│  内核层                                                  │
│  Camera 驱动 (V4L2 / 厂商私有) / ISP 驱动 / Sensor 驱动    │
└─────────────────────────────────────────────────────────┘
```

**关键设计要点：**

- **进程隔离**：`cameraserver` 是独立进程，应用通过 Binder IPC 与其通信，相机资源由系统统一仲裁，防止恶意应用独占摄像头。
- **HAL 隔离**：Android 8.0（O）起，HAL 实现运行在独立的 `camera.provider` 进程（Vendor 进程），与 `cameraserver` 通过稳定接口通信：**Android 8.0~12 用 HIDL，Android 13 起用 AIDL**（13+ 框架同时兼容两套，但 13 之后新增的相机特性只通过 AIDL 接口提供）。这层隔离实现了 Framework 与厂商代码解耦，支持 Project Treble 的独立升级。
- **数据零拷贝**：图像数据通过 `BufferQueue` / `Surface` 机制在生产者（HAL）与消费者（App、SurfaceFlinger、MediaCodec、ImageReader）之间以 GraphicBuffer 句柄传递，避免大块内存拷贝。

### 1.1 各层级功能与作用速览（精简对比）

```
┌─────────────────────────────┐
│ ① 应用层                    │  用相机
│ ② 框架层（Java API）        │  管接口
│ ③ 服务层（CameraService）   │  管调度
│ ④ HAL 层                    │  管实现
│ ⑤ 内核层                    │  管硬件
│ ⑥ 硬件层                    │  出画面
└─────────────────────────────┘
```

| 层级 | 核心组件 | 功能（一句话） | 关键点 |
|---|---|---|---|
| **① 应用层** | CameraX / Camera2 API | 发起拍照、预览、录像，处理结果 | CameraX 是封装库（生命周期感知、少写代码）；Camera2 是底层 API（控制精细、代码量大） |
| **② 框架层** | `CameraManager`、`CameraDevice`、`CameraCaptureSession`（frameworks/base） | 把应用请求转成 IPC 调用传给服务层；对上暴露 Java API | 应用与相机服务之间的"前台接待"；Java 层只有 `@RequiresPermission(CAMERA)` 声明，真正的权限 / AppOps 校验在 cameraserver（见 9.1） |
| **③ 服务层** | `cameraserver` 进程 / libcameraservice | 全局调度：管理相机设备开关、维护请求队列、仲裁多应用抢占（前后台切换、多摄逻辑） | 独立进程，崩溃不拖死应用；一个相机同时只归一个应用独占 |
| **④ HAL 层** | Camera Provider（HAL3，`android.hardware.camera.provider`） | 实现厂商相机逻辑：3A（曝光/对焦/白平衡）、Pipeline 配置、把 CaptureRequest 翻译成硬件操作 | **厂商主战场**，高通/联发科各自实现；HAL3 的核心模型是"请求→结果"异步流水线 |
| **⑤ 内核层** | Sensor 驱动、ISP 驱动、V4L2、CSI-2 接收 | 上电时序、寄存器配置、图像数据通路（Sensor→ISP→内存） | Sensor 驱动负责"让 Sensor 按要求出图"；数据 DMA 直达内存，不经过 CPU 拷贝 |
| **⑥ 硬件层** | CMOS Sensor、ISP、镜头马达（AF）、闪光灯 | 物理出图：光电转换、图像信号处理（降噪/HDR/去马赛克） | ISP 决定画质上限，Sensor 决定进光量 |

**一句话串联**：应用说"拍一张"（①）→ 框架打包成请求传下去（②）→ 服务层排队调度（③）→ HAL 算好 3A 参数、配置管线（④）→ 内核驱动让 Sensor 出图、ISP 加工（⑤⑥）→ 图像 buffer 沿原路异步返回，应用在回调里拿到照片。

**关键认知**：分层的原则是"越往上越通用（Google 定死），越往下越厂商化（各家自研）"。应用层和框架层所有手机一样，HAL 和内核是各家画质差异的来源——这也是为什么同一颗 Sensor 在不同手机上成像不同。

---

## 2. 应用层 API 演进

### 2.1 Camera1 API（android.hardware.Camera，API 1）

- 2008 年随 Android 1.0 推出，**API 21 起被标记为 deprecated**，但至今仍可用（内部由 Camera2 兼容层 shim 实现）。
- 特点：命令式、单回调、状态机隐式，控制粒度粗。

典型调用流程：

```java
// 1. 打开相机（默认后摄）
Camera camera = Camera.open();

// 2. 设置参数
Camera.Parameters params = camera.getParameters();
params.setPreviewSize(1920, 1080);
params.setFocusMode(Camera.Parameters.FOCUS_MODE_CONTINUOUS_PICTURE);
camera.setParameters(params);

// 3. 绑定预览 Surface
camera.setPreviewDisplay(surfaceHolder);   // 或 setPreviewTexture(surfaceTexture)
camera.startPreview();

// 4. 拍照
camera.takePicture(shutterCallback, rawCallback, jpegCallback);

// 5. 释放
camera.stopPreview();
camera.release();
```

**Camera1 内部实现（Android 5.0+）**：`Camera` Java 类通过 JNI 调用 `android_hardware_Camera.cpp`，最终走 `Camera2Client` 兼容层，把 Camera1 的命令式语义翻译成 Camera2 的请求-结果模型。因此即使应用使用 Camera1，底层链路与 Camera2 完全一致。

### 2.2 Camera2 API（android.hardware.camera2，API 21+）

- 全新异步、流水线式 API，基于 **CaptureRequest（请求）→ CaptureResult（结果）** 模型。
- 通过 `CameraCharacteristics` 暴露硬件能力（`INFO_SUPPORTED_HARDWARE_LEVEL`：LEGACY / LIMITED / FULL / LEVEL_3 / EXTERNAL）。
- 支持同时多路输出（预览 + 拍照 + 分析）、每帧控制（3A、曝光、对焦、滤镜）、RAW/DNG、高帧率、Reprocessing 等。
- 缺点：样板代码多、状态机复杂（设备断开、会话配置失败、权限等异常路径多）。

### 2.3 CameraX（Jetpack，minSdk 21）

- 构建在 Camera2 之上的封装库，以 **UseCase（用例）** 为核心抽象：
  - `Preview`：预览
  - `ImageCapture`：拍照（闪光灯、裁剪/旋转等基础能力；HDR、夜景属于 CameraX Extensions，需厂商支持）
  - `ImageAnalysis`：逐帧分析（ML/CV）
  - `VideoCapture`：录像（配合 `Recorder` / `PendingRecording`）
- 自动处理设备兼容性（`Camera2Interop` 可下沉定制）、生命周期绑定（`LifecycleOwner`）、分辨率/帧率选择。
- Google 官方推荐：新应用优先 CameraX；需要精细控制且目标设备明确时用 Camera2。

### 2.4 其他入口

| 入口 | 说明 |
|---|---|
| `ACTION_IMAGE_CAPTURE` Intent | 调起系统相机 App 拍照，零实现成本，返回 Bitmap 或 Uri |
| `ACTION_VIDEO_CAPTURE` | 调起系统相机录像 |
| CameraX CameraView / CameraController | 更高层的 UI 组件封装 |

---

## 3. Camera2 API 核心对象与调用流程

### 3.1 核心对象关系

```
CameraManager ──openCamera()──▶ CameraDevice
                                   │
                                   ├── createCaptureSession() ──▶ CameraCaptureSession
                                   │                                  │
                                   │                                  ├── setRepeatingRequest()
                                   │                                  ├── capture()
                                   │                                  └── abortCaptures()
                                   └── createCaptureRequest() ──▶ CaptureRequest.Builder
```

- **CameraManager**：系统服务入口，枚举相机（`getCameraIdList()`）、查询特性（`getCameraCharacteristics()`）、注册可用性回调、打开相机。
- **CameraDevice**：代表一台已打开的物理相机，负责创建请求和会话。
- **CameraCaptureSession**：一组目标 Surface 的会话，所有 capture 请求必须经由会话提交。
- **CaptureRequest**：一帧的完整控制参数集合（曝光、对焦、ISO、目标 Surface 等）。
- **CaptureResult / TotalCaptureResult**：每帧完成后回传的元数据（实际生效的 3A 状态、时间戳等）。
- **CameraCharacteristics**：只读的静态能力描述（Key-Value）。

### 3.2 标准调用流程（以预览 + 拍照为例）

```kotlin
// ① 权限检查
if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
        != PackageManager.PERMISSION_GRANTED) { /* 申请权限 */ }

// ② 获取 CameraManager 并选择相机
val manager = getSystemService(Context.CAMERA_SERVICE) as CameraManager
val cameraId = manager.cameraIdList.first {
    manager.getCameraCharacteristics(it)
        .get(CameraCharacteristics.LENS_FACING) == CameraCharacteristics.LENS_FACING_BACK
}

// ③ 打开相机（异步回调）
manager.openCamera(cameraId, object : CameraDevice.StateCallback() {
    override fun onOpened(device: CameraDevice) { createSession(device) }
    override fun onDisconnected(device: CameraDevice) { device.close() }
    override fun onError(device: CameraDevice, error: Int) { /* 处理错误 */ }
}, handler)

// ④ 创建会话（API 28+ 已有 createCaptureSession(SessionConfiguration)；API 30 起旧的 List 重载被 deprecated）
fun createSession(device: CameraDevice) {
    val previewSurface = surfaceHolder.surface
    // 输出尺寸必须从 StreamConfigurationMap 里选，不能硬编码
    // （这里的 characteristics 指对应 cameraId 的 CameraCharacteristics，在外部取得）
    val jpegSize = characteristics
        .get(CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP)!!
        .getOutputSizes(ImageFormat.JPEG)!!
        .maxByOrNull { it.width * it.height }!!
    val imageReader = ImageReader.newInstance(jpegSize.width, jpegSize.height,
            ImageFormat.JPEG, 2)
    imageReader.setOnImageAvailableListener({ reader ->
        val image = reader.acquireLatestImage()
        // 保存 JPEG ...
        image.close()
    }, handler)

    device.createCaptureSession(
        listOf(previewSurface, imageReader.surface),
        object : CameraCaptureSession.StateCallback() {
            override fun onConfigured(session: CameraCaptureSession) {
                startPreview(device, session, previewSurface)
            }
            override fun onConfigureFailed(session: CameraCaptureSession) { /* ... */ }
        }, handler)
}

// ⑤ 下发重复请求实现预览
fun startPreview(device: CameraDevice, session: CameraCaptureSession, surface: Surface) {
    val request = device.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW).apply {
        addTarget(surface)
        set(CaptureRequest.CONTROL_AF_MODE,
            CaptureRequest.CONTROL_AF_MODE_CONTINUOUS_PICTURE)
    }
    session.setRepeatingRequest(request.build(), captureCallback, handler)
}

// ⑥ 拍照：在预览请求基础上追加 JPEG 目标
fun takePhoto(device: CameraDevice, session: CameraCaptureSession,
              previewSurface: Surface, jpegSurface: Surface) {
    val request = device.createCaptureRequest(CameraDevice.TEMPLATE_STILL_CAPTURE).apply {
        addTarget(jpegSurface)
        addTarget(previewSurface)          // 保持预览不中断
        set(CaptureRequest.CONTROL_AF_TRIGGER,
            CaptureRequest.CONTROL_AF_TRIGGER_START)
    }
    session.capture(request.build(), null, handler)
}

// ⑦ 释放
// session.close(); device.close(); imageReader.close()
```

### 3.3 状态机与异常路径

Camera2 的难点在于异常路径必须全部处理：

| 事件 | 回调 | 处理 |
|---|---|---|
| 相机被更高优先级抢占（如来电） | `onDisconnected` | 关闭设备，监听 `AvailabilityCallback` 等待重新可用 |
| 打开失败 | `onError(ERROR_CAMERA_IN_USE / MAX_CAMERAS_IN_USE / ...)` | 重试或提示 |
| 会话配置失败 | `onConfigureFailed` | 检查 Surface 尺寸是否在 `StreamConfigurationMap` 支持列表内 |
| 请求下发失败 | `onCaptureFailed` + `CaptureFailure` | 记录原因（`ERROR_SENSOR / ERROR_RESULT / ...`） |
| 物理拔出（USB 相机） | `onDisconnected` | 释放并重建 |

---

## 4. CameraX 调用流程

```kotlin
// ① 依赖：androidx.camera:camera-camera2 / lifecycle / view / video

// ② 声明 PreviewView（布局中），绑定生命周期
val preview = Preview.Builder().build().also {
    it.setSurfaceProvider(previewView.surfaceProvider)
}

// ③ 构建各 UseCase
val imageCapture = ImageCapture.Builder()
    .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
    .build()

val imageAnalysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()
    .also { it.setAnalyzer(executor) { proxy ->
        /* 分析帧 */
        proxy.close()        // 必须关闭，否则分析管道会被堵死，表现为预览掉帧
    } }

val recorder = Recorder.Builder()
    .setQualitySelector(QualitySelector.from(Quality.HD))
    .build()
val videoCapture = VideoCapture.withOutput(recorder)

// ④ 绑定到生命周期（同一 LifecycleOwner 绑定的 UseCase 共享一个相机会话）
//    注意：官方只保证部分组合。拍照场景绑定 Preview + ImageCapture + ImageAnalysis，
//    录像场景绑定 Preview + VideoCapture，两者要分开绑；四个一起绑在 FULL 及以下设备不保证成功
val providerFuture = ProcessCameraProvider.getInstance(context)
providerFuture.addListener({
    val cameraProvider = providerFuture.get()
    cameraProvider.unbindAll()

    // 拍照场景
    cameraProvider.bindToLifecycle(
        lifecycleOwner, CameraSelector.DEFAULT_BACK_CAMERA,
        preview, imageCapture, imageAnalysis)

    // 切到录像场景时：先 unbindAll()，再绑预览 + 录像
    // cameraProvider.bindToLifecycle(
    //     lifecycleOwner, CameraSelector.DEFAULT_BACK_CAMERA, preview, videoCapture)
}, ContextCompat.getMainExecutor(context))

// ⑤ 拍照
imageCapture.takePicture(outputFileOptions, executor,
    object : ImageCapture.OnImageSavedCallback {
        override fun onImageSaved(o: ImageCapture.OutputFileResults) { /* ... */ }
        override fun onError(e: ImageCaptureException) { /* ... */ }
    })

// ⑥ 录像
val recording = videoCapture.output
    .prepareRecording(context)
    .withAudioEnabled()
    .start(executor) { event -> /* RecordingEvent */ }
```

CameraX 内部把 UseCase 组合翻译成 Camera2 的 `SessionConfiguration` + 多路 Surface 输出，并内置了：

- 分辨率协商（`ResolutionSelector`，旧 API 为 `AspectRatio`/`TargetResolution`）
- 帧率与 3A 策略
- 兼容性 quirks 库（针对各厂商设备的 workaround）
- `Camera2Interop.Extender` 允许直接注入 CaptureRequest.Key 级别的控制

---

## 5. Framework 层与 Native 层调用链

相机链路上有两段相互独立的 Binder，版本演进不同步，不要混为一谈：

- **App ↔ cameraserver**：`ICameraService` / `ICameraDeviceUser` / `ICameraDeviceCallbacks`，AIDL，早已稳定；
- **cameraserver ↔ camera.provider**：HAL 接口，Android 8.0~12 为 HIDL，Android 13 起为 AIDL。

以 `openCamera` 为例，追踪一次完整调用（Android 13+，AIDL camera HAL）：

```
App 进程                                cameraserver 进程                camera.provider 进程
─────────                                ─────────────────                ───────────────────
CameraManager.openCamera()
  └─ ICameraService.connectDevice()      ← Binder IPC (AIDL)
                                          CameraService::connectDevice()
                                            ├─ 权限/优先级仲裁 (AppOpsManager,
                                            │   CameraManagerBase::ClientPriority)
                                            ├─ evict 冲突客户端（低优先级被踢）
                                            └─ CameraDeviceClient 创建
  ◀── ICameraDeviceUser 代理 ──────────────┤
  CameraDeviceImpl 持有该代理
```

**关键组件：**

| 组件 | 位置 | 职责 |
|---|---|---|
| `CameraService` | frameworks/av/services/camera/libcameraservice | 系统唯一相机服务，管理所有设备与客户端 |
| `CameraDeviceClient` | 同上 | 对应一个 App 的 CameraDevice，处理请求提交 |
| `Camera3Device` | 同上 | 把请求流转换为 HAL3 的 process_capture_request 调用，管理 RequestTracker、InFlightMap |
| `CameraProviderManager` | 同上 | 枚举并连接 camera.provider 进程中的 HAL |
| `ICameraDeviceCallbacks` | AIDL（App 侧实现） | cameraserver → App 的回调通道：App 实现该接口，cameraserver 反过来调用它 |
| `ICameraDeviceCallback` | AIDL（HAL 侧实现） | HAL → cameraserver 的结果回传通道，与上一行只差一个 `s`，别混 |

**请求下发链路（setRepeatingRequest → HAL）：**

```
App: session.setRepeatingRequest(request)
  → CameraCaptureSessionImpl → CameraDeviceImpl.submitRequest
  → Binder → CameraDeviceClient::submitRequestList
  → Camera3Device::setRepeatingRequest / submitRequests
  → RequestThread（专用线程）循环取出请求
  → Camera3Device::processCaptureRequest
  → HAL3 AIDL: ICameraDeviceSession::processCaptureRequest(hardware::camera...)
  → camera.provider 进程 → 厂商 HAL 实现
```

**结果回传链路：**

```
厂商 HAL 填充 CaptureResult metadata + 输出 Buffer
  → ICameraDeviceCallback::processCaptureResult (Binder 回 cameraserver)
  → Camera3Device::processCaptureResult（InFlightMap 匹配请求）
  → 输出 Buffer 通过返回的 stream buffer 句柄送入各 Surface 的 BufferQueue
  → ICameraDeviceCallbacks (Binder 回 App 进程)
  → CameraDeviceImpl.CaptureCallback → App 的 onCaptureCompleted
```

**Buffer 流转**：App 创建的 `Surface` 底层都是 `BufferQueue`——`SurfaceView`、`SurfaceTexture`（API 11+）、`ImageReader`（API 19+）、`MediaCodec` 输入 Surface 最终都落到同一个"生产者/消费者队列"模型上。会话配置时，`Camera3OutputStream` 持有这些队列的生产者端；HAL 每帧 `dequeueBuffer → 填充 → queueBuffer`，消费者（SurfaceFlinger 合成预览、ImageReader 生成 Image、MediaCodec 编码录像）在各自进程/线程消费。GraphicBuffer 通过 `gralloc` 分配，跨进程只传句柄，实现零拷贝。

---

## 6. HAL 层（Camera HAL3）

### 6.1 HAL3 模型

HAL3 是"请求-结果"流水线：

- App 每帧提交一个 `capture_request`，包含：输出 stream 列表 + settings metadata（曝光时间、增益、3A 模式等）。
- HAL 返回 `capture_result`：结果 metadata + 已填充的输出 buffer。
- 3A（自动曝光 AE / 自动对焦 AF / 自动白平衡 AWB）算法运行在 HAL 内部（或 ISP 固件），HAL 通过 `ANDROID_CONTROL_*` 元数据上报状态。

### 6.2 接口结构（Treble 之后）

```
cameraserver                          camera.provider (vendor)
────────────                          ──────────────────────
CameraProviderManager
  └─ ICameraProvider (AIDL)  ◀──────  android.hardware.camera.provider-service
       ├─ getCameraIdList()              ├─ 每个相机一个 ICameraDevice
       └─ getCameraDeviceInterface()     │     └─ open() → ICameraDeviceSession
            └─ ICameraDevice             └─ ICameraDeviceCallback (回传结果)
                 └─ ICameraDeviceSession
                      ├─ constructDefaultRequestSettings(templateId)
                      ├─ configureStreams(streamConfigs)
                      ├─ processCaptureRequest(requests[])
                      └─ flush() / close()
```

- Android 8.0~12：HIDL `android.hardware.camera.provider@2.4`（8.0）→ `@2.5`（9）→ `@2.6`（10）逐版本演进
- Android 13+：AIDL `android.hardware.camera.provider`（13 起框架同时支持 HIDL 与 AIDL，但 13 之后新增的特性只走 AIDL）
- 厂商 HAL 通常再对接自研 pipeline：Sensor 驱动 → CSI 接收 → ISP（3A 统计、去马赛克、降噪、HDR 合成）→ 编码前格式（YUV/RAW）→ gralloc buffer。

### 6.3 硬件等级与能力

`INFO_SUPPORTED_HARDWARE_LEVEL` 决定 API 能力上限：

| 等级 | 说明 |
|---|---|
| LEGACY | Camera1 兼容模式，能力最弱，逐帧控制不可用 |
| LIMITED | 基本能力 + 部分高级特性 |
| FULL | 逐帧手动控制、高帧率连拍（30fps 全分辨率）、RAW |
| LEVEL_3 | 额外支持 RAW/YUV reprocessing、更多并发流 |
| EXTERNAL | USB 外接相机等 |

---

## 7. 内核与驱动层

- **Sensor 驱动**：I2C 控制寄存器（曝光、增益、模式），V4L2 subdev 形式注册。
- **CSI/MIPI 接收驱动**：接收 Sensor 的 MIPI CSI-2 数据流。
- **ISP 驱动**：配置 ISP 硬件管线（部分平台 ISP 固件运行在独立 DSP/协处理器，如 Qualcomm 的 camss、MTK 的 IMEM/cam、HiSilicon 的 ISP）。
- **标准接口**：内核侧普遍遵循 **V4L2**（Video4Linux2）框架：`/dev/videoX`、`/dev/v4l-subdevX`、media-controller 拓扑；用户态 HAL 通过 ioctl（`VIDIOC_STREAMON`、`VIDIOC_DQBUF/QBUF`、media-ctl 配置链路）驱动硬件。
- **数据通路**：Sensor → CSI → ISP → DMA 写入 CMA / DMA-BUF（dma_heap）内存 → gralloc buffer 句柄上送 HAL。ION 是 Android 11 之前的老分配器，现已由 DMA-BUF heaps 取代，只作历史名词。

---

## 8. 典型场景完整时序

### 8.1 打开相机（openCamera）

```
App                 Framework(Java)      cameraserver            provider/HAL        内核
 │ openCamera(id)        │                    │                      │                │
 │──────────────────────▶│ ICameraService     │                      │                │
 │                       │──connectDevice────▶│                      │                │
 │                       │                    │ 权限检查(AppOps)      │                │
 │                       │                    │ 优先级仲裁/踢低优先级  │                │
 │                       │                    │──getCameraDevice───▶ │                │
 │                       │                    │  Interface           │──open()──────▶ │
 │                       │                    │                      │  ICameraDevice │
 │                       │                    │                      │  Session 初始化 │
 │                       │                    │                      │  sensor 上电    │
 │◀─ onOpened(CameraDeviceImpl 持有 ICameraDeviceUser 代理) ──│                │
```

### 8.2 预览（setRepeatingRequest）

```
App                    cameraserver              HAL                    ISP/Sensor
 │ setRepeatingRequest      │                      │                        │
 │─────────────────────────▶│ RequestThread 入队    │                        │
 │                          │──processCaptureReq──▶│                        │
 │                          │                      │──配置 ISP 管线─────────▶│
 │                          │                      │◀──每帧 RAW/统计─────────│
 │                          │                      │ 3A 计算、图像处理        │
 │                          │◀─shutter/result──────│                        │
 │◀─onCaptureStarted/onCaptureCompleted            │                        │
 │  预览 Surface 收到 YUV 帧 → SurfaceFlinger 合成上屏                 │
```

预览是 `setRepeatingRequest`：请求常驻队列，HAL 每完成一帧自动取下一请求，形成连续流水线；`capture()` 则是单发请求。

### 8.3 拍照

1. App 提交 `TEMPLATE_STILL_CAPTURE` 请求，目标含 JPEG Surface（ImageReader）。
2. HAL 触发 AF/AE 精调（若请求带 `CONTROL_AF_TRIGGER`），可能暂停预览流水线、切换 Sensor 模式到全分辨率。
3. 目标格式决定谁编码：`ImageFormat.JPEG` 目标由 HAL 直接输出 JPEG 码流；`YUV_420_888` 目标则是 HAL 只出 YUV，JPEG 编码在 App 侧（CameraX 的 ImageCapture 走的就是后者）。
4. 结果 buffer 入 ImageReader 队列 → App `onImageAvailable` → `acquireLatestImage()` 取出保存。
5. HAL 恢复预览模式，预览请求继续。

### 8.4 录像

- 录像 Surface 直接对接 `MediaCodec`（编码器）输入 Surface：HAL 输出 YUV → 编码器 H.264/H.265 → `MediaMuxer` 封装 MP4。
- 音频由 `AudioRecord` 采集，与视频轨在 muxer 中按 PTS 同步。
- Camera2 中录像模板为 `TEMPLATE_RECORD`；CameraX 中由 `VideoCapture` + `Recorder` 封装。

---

## 9. 权限与兼容性

### 9.1 权限

```xml
<uses-permission android:name="android.permission.CAMERA" />
<!-- 运行时权限：API 23+ 需动态申请 -->
```

- `CAMERA` 为危险权限，需运行时申请；未授权时 `openCamera` 抛 `SecurityException`。`CameraAccessException` 是另一类错误——设备断开、被占用、超过最大相机数、会话配置失败等，别和权限问题混为一谈。
- 录音另需 `RECORD_AUDIO`；保存到公共目录在 API 29+ 需走 MediaStore 或 `WRITE_EXTERNAL_STORAGE`（maxSdkVersion 28）。
- 系统通过 AppOpsManager 在 cameraserver 侧二次校验，即使 App 层绕过也会被拒绝。

### 9.2 兼容性要点

- **相机 ID 不保证连续**：用 `getCameraIdList()` 枚举，用 `LENS_FACING` 判断前后置；逻辑多摄要读 `REQUEST_AVAILABLE_CAPABILITIES_LOGICAL_MULTI_CAMERA` 并用 `getPhysicalCameraIds()` 拿物理相机（公开 API 里没有 `getCameraIdListByPriority` 这种排序方法）。
- **分辨率必须查表**：`StreamConfigurationMap.getOutputSizes(...)`，不要硬编码。
- **并发流数量有限**：公开 API 没有 `getMaxNumOutputStreams`，上限由 `INFO_SUPPORTED_HARDWARE_LEVEL` 和硬件实际支持的流组合决定——用 `StreamConfigurationMap` 查各格式可用尺寸、用 `isOutputSupportedFor(...)` 校验目标 Surface，最终以 `onConfigureFailed` 兜底。预览+拍照+分析三路在多数 LIMITED 及以上设备可行，但必须实测。
- **LEGACY 设备**：逐帧控制、RAW 不可用，`CaptureResult` 元数据部分缺失。
- **厂商差异**：不同 SoC 的 3A 行为、快门延迟、多摄切换时序差异大，建议用 CameraX quirks 或自建设备适配表。

---

## 10. 常见问题与调试手段

### 10.1 常见问题

| 现象 | 常见原因 |
|---|---|
| `openCamera` 卡死/超时 | 相机被系统或高优先级应用占用；HAL open 阻塞 |
| `onConfigureFailed` | Surface 尺寸/格式不支持；流数量超限 |
| 预览绿屏/花屏 | YUV 格式与 Surface 消费者不匹配；stride/对齐问题 |
| 拍照黑图 | JPEG Surface 未加入会话；AF 未收敛即 capture |
| 录像音画不同步 | 时间基准未统一（应使用 `CaptureResult.SENSOR_TIMESTAMP`） |
| 切后台后相机被回收 | Android 9+ 后台应用访问相机会被框架直接拒绝，不只是被 evict；应在 `onStop`/`onPause` 主动 `close()`，回前台再重建 |

### 10.2 调试工具

```bash
# 查看相机服务状态与客户端
adb shell dumpsys media.camera

# HAL 日志（厂商相关）
adb logcat -s CameraService Camera3-Device CameraProviderManager

# 打开框架级详细日志
adb shell setprop persist.vendor.camera.hal.debug 1   # 因平台而异

# V4L2 设备查看（root/eng 版本）
adb shell ls /dev/video*
adb shell v4l2-ctl --list-devices
```

- **CTS/VTS**：`android.hardware.camera` CTS 用例与 `VtsHalCameraProviderV2_*` 验证 HAL 合规性。
- **Camera2 基础 App**：Google 开源的 [camera-samples](https://github.com/android/camera-samples)（Camera2Basic、CameraXBasic）是标准参考实现。

---

## 附：一图速记调用链

```
App(CameraX/Camera2)
   │ Binder(AIDL)
cameraserver: CameraService → CameraDeviceClient → Camera3Device
   │ Binder(AIDL/HIDL)
camera.provider: ICameraDeviceSession (厂商 HAL)
   │ ioctl / dma-buf
内核: V4L2 / ISP 驱动 → Sensor + ISP 硬件
   │ GraphicBuffer(零拷贝)
消费者: SurfaceFlinger(预览) / ImageReader(拍照) / MediaCodec(录像)
```

> 文档生成时间：2026-11-16；2026-12-01 补充 1.1 节（各层级功能与作用速览）；2026-12-03 修订：更正 AIDL camera HAL 起始版本（Android 13）、`SessionConfiguration` 的 API 级别（28）、两处不存在的公开 API，并修正 CameraX 绑定方式、ImageReader 尺寸来源与若干术语。基于 Android 开源项目（AOSP）公开架构与官方文档整理，具体接口签名以目标平台 SDK 版本为准。
