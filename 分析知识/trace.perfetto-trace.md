# trace.perfetto-trace

### 1. 文件作用

- **全系统追踪**：记录操作系统级别的事件，包括 CPU 调度、线程状态、系统调用、内存分配及应用程序的生命周期（如 Activity 启动、销毁）。
- **性能诊断**：用于分析卡顿、ANR（应用无响应）、冷启动耗时、页面重建（Configuration Change）等复杂性能瓶颈。
- **数据格式**：基于 Protocol Buffers 的二进制格式，包含时间戳、进程/线程 ID、事件名称（Slice）及持续时间。

### 2. 抓取命令 (ADB)

- **推送配置文件并运行**（推荐）：

  

  ```bash
  # 1. 将配置文件推送到设备
  
  adb push perfetto.config /data/local/tmp/
  
  # 2. 执行抓取命令（示例抓10秒）
  
  adb shell perfetto --config /data/local/tmp/perfetto.config --out /data/misc/perfetto-traces/trace.perfetto-trace
  
  # **简易内存抓取**：
  adb shell perfetto --out /data/local/tmp/trace.perfetto-trace -t 10s
  ```

  

### 3. Android Studio 打开方式

- **直接导入**：
  - 菜单栏选择 `File`-> `Open`。
  - 直接选中 `.perfetto-trace`文件打开。
- **Profiler 导入**：
  - 打开底部 `Profiler`面板。
  - 点击工具栏的 `+`号，选择 `Import trace file`。
  - 选中文件后，IDE 下方会显示 CPU、Memory 等可视化图表。

### 4. 主要分析内容

- **生命周期与重建**：
  - 搜索 `Activity`、`Fragment`关键字。
  - 观察 `onDestroy`紧接着 `onCreate`的时间差，定位 Activity 销毁重建的具体耗时和原因（如配置变更 `configChanges`未拦截）。
- **CPU 与线程状态**：
  - 查看主线程（Main Thread）是否有长时间的红色（Running）或黄色（Runnable）状态，判断是否存在主线程阻塞。
- **渲染管线**：
  - 分析 `Choreographer#doFrame`的间隔，检测掉帧情况。
- **内存与 GC**：
  - 观察堆内存（Heap）的锯齿状波动，分析频繁 GC 导致的卡顿。