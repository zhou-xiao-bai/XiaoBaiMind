---
tags:
  - Java核心
  - JVM
状态: 已完成
关联:
  - - Java
review: 简单
优先级: 中
---
---
> [!tip] 学习目标
> 掌握JVM常用的启动参数配置，包括内存参数（-Xms, -Xmx, -Xmn）、GC相关参数、线程栈大小等，并能根据应用场景进行初步的JVM性能调优。

---
## 通用诊断命令

这些命令是进行任何调优前，用于观察和诊断JVM状态的基础工具。

- **`jps -l`**: 列出当前用户的所有Java进程及其PID，是所有操作的第一步。
- **`jinfo -flags <pid>`**: 查看指定Java进程当前生效的所有JVM参数。
- **`java -XX:+PrintFlagsFinal -version`**: 打印出当前JVM版本所有可配置参数的名称和默认值，用于查询和参考。
- **`jstat -gc <pid> <interval>`**: 实时监控JVM的GC活动和内存使用情况。

---

## 堆内存 (Heap) 调优

### 调优命令

- **`-Xms<size>`**: 设置堆的初始大小 (e.g., `-Xms2g`)。
- **`-Xmx<size>`**: 设置堆的最大大小 (e.g., `-Xmx4g`)。
- **`-Xmn<size>`**: 设置年轻代的大小。
- **`-XX:NewRatio=<ratio>`**: 设置老年代与年轻代的比例。
- **`-XX:SurvivorRatio=<ratio>`**: 设置Eden区与一个Survivor区的比例。

### 查看与验证

- **查看堆内存配置和使用情况**:
  ```bash
  jmap -heap <pid>
  ```
- **查看具体参数的生效值**:
  ```bash
  # 查看最大堆内存
  jinfo -flag MaxHeapSize <pid>
  ```

---

## 线程栈 (Stack) 调优

### 调优命令

- **`-Xss<size>`**: **设置每个线程的栈大小** (e.g., `-Xss1m` 或 `-Xss1024k`)。

### 查看与验证

- **查看JVM默认的线程栈大小 (单位: KB)**:
  ```bash
  # 这是您提到的命令，用于查看默认值
  java -XX:+PrintFlagsFinal -version | grep ThreadStackSize
  ```
- **查看正在运行的进程的线程栈大小**:
  ```bash
  jinfo -flag ThreadStackSize <pid>
  ```

---

## 元空间 (Metaspace) 调优

### 调优命令

- **`-XX:MetaspaceSize=<size>`**: 设置元空间的初始大小。
- **`-XX:MaxMetaspaceSize=<size>`**: 设置元空间的最大大小。

### 查看与验证

- **查看元空间使用情况**:
  ```bash
  jstat -gc <pid>
  ```
- **查看具体参数的生效值**:
  ```bash
  jinfo -flag MaxMetaspaceSize <pid>
  ```

---

## 垃圾收集器 (GC) 调优

### 调优命令

- **`-XX:+UseSerialGC`**: 使用串行垃圾收集器。
- **`-XX:+UseParallelGC`**: 使用并行垃圾收集器。
- **`-XX:+UseG1GC`**: 使用G1垃圾收集器。
- **`-XX:+UseZGC`**: 使用ZGC垃圾收集器。

### 查看与验证

- **查看正在使用的垃圾收集器**:
  ```bash
  # 通过查看具体标志位来确认
  jinfo -flag UseG1GC <pid>
  ```
- **开启GC日志进行分析**:
  - **JDK 8及以前**: `-XX:+PrintGCDetails`
  - **JDK 9及以后**: `-Xlog:gc*:<file>`

---

## 故障排查与Dump

### 调优命令

- **`-XX:+HeapDumpOnOutOfMemoryError`**: 在发生OOM时自动生成堆转储文件。
- **`-XX:HeapDumpPath=<path>`**: 指定堆转储文件的生成路径。

### 查看与验证

- **验证**: 在应用发生OOM后，检查指定路径下是否成功生成了 `.hprof` 文件。

---
