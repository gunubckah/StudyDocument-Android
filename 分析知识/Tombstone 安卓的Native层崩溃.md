# Tombstone 安卓的Native层崩溃

- Tombstone 是 Android Native 层（C/C++）发生致命崩溃（Crash）时，系统生成的“黑匣子”记录文件。



**1. 崩溃信号（Signal）与错误码（Code）**

- **定位日志**：`signal 11 (SIGSEGV), code 2 (SEGV_ACCERR)`
- **解读**：
  - `SIGSEGV`(Signal 11) 代表段错误（Segmentation Violation），通常意味着发生了非法内存访问 。
  - `code 2 (SEGV_ACCERR)`表示**权限错误**。这说明程序试图读取或写入一块已被系统映射，但没有相应读写权限的内存区域（例如向只读的代码段写入数据，或操作了已被释放的内存页） 。



