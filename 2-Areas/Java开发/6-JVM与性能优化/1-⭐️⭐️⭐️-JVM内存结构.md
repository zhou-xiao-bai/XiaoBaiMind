---
tags: [JVM, 内存结构, 运行时数据区]
掌握程度: ⭐️模糊
重要程度: 🔥高
上次复习: 2026-03-18
关联: [GC算法与垃圾收集器, 类加载过程与双亲委派]
---

## 🧠 面试速记

<details>
<summary>程序计数器为什么是线程私有的？</summary>

CPU 随时可能切换线程，线程恢复执行时必须知道自己上次执行到哪一行字节码，所以每条线程都要有自己的计数器，互不干扰。

</details>

<details>
<summary>虚拟机栈和本地方法栈有什么区别？</summary>

虚拟机栈服务于 Java 方法（字节码）；本地方法栈服务于 Native 方法（C/C++ 实现）。HotSpot 已将两者合并。两者都可能抛出 StackOverflowError 或 OOM。

</details>

<details>
<summary>JDK 8 为什么要把永久代换成元空间？</summary>

1. 永久代大小固定（-XX:MaxPermSize），类加载过多容易 OOM，调优困难。
2. 元空间使用**本地内存**，大小默认只受物理内存限制，更灵活。
3. 字符串常量池在 JDK 7 就已移到堆中，JDK 8 完成最后迁移。

</details>

<details>
<summary>StackOverflowError 和 OOM 的区别？</summary>

- **StackOverflowError**：线程请求的栈深度超过最大值（如无限递归），栈空间够但调用太深。
- **OutOfMemoryError**：内存真的不够了。可发生在堆、方法区、直接内存等各区域。

</details>

---

## ⚖️ 核心设计哲学

| Why（解决什么痛点）| How（怎么解决的） | Cost（有什么代价）|
|---|---|---|
| 程序运行时需要同时存储**代码指令**、**运行数据**、**线程状态**等性质完全不同的数据。这些数据有的线程独占，有的多线程共享；有的生命周期极短，有的需要长期存活。混在一起管理既不高效也容易出错。 | 按数据的**归属（线程私有 vs 共享）**和**生命周期**划分独立区域：私有区域天然线程安全无需加锁；共享区域（堆、方法区）由 GC 统一管理。OOM 时可快速定位是哪块出了问题。 | 1. **GC 复杂度**：堆是 GC 主战场，分代算法、STW 停顿都由此而来。2. **OOM 排查难**：不同区域 OOM 的原因和解决方式差异很大。3. **内存泄漏**：长生命周期对象持有短生命周期对象引用，GC 无法回收。 |

---

## 📖 深度解析

### 核心原理

**① 程序计数器（Program Counter Register）**

线程私有。记录当前线程正在执行的字节码指令地址。执行 Native 方法时值为 undefined。**唯一不会 OOM 的区域。**

**② Java 虚拟机栈（JVM Stack）**

线程私有，生命周期与线程相同。每调用一个方法压入一个**栈帧（Stack Frame）**，方法结束弹出。栈帧包含：
- **局部变量表**：存基本数据类型 + 对象引用，大小在编译期已确定
- **操作数栈**：方法执行时的工作区，存中间计算结果
- **动态链接**：指向运行时常量池中该方法的引用（运行时多态靠它）
- **方法返回地址**：记录调用方的 PC 值，方法结束后跳回哪里

**③ Java 堆（Heap）**

线程共享，JVM 中**最大的内存区域**，也是 GC 管理的核心区域。几乎所有对象实例和数组都在这里分配（逃逸分析后可栈上分配）。

- **新生代（Young Gen）**：Eden + Survivor0 + Survivor1，比例 8:1:1
- **老年代（Old Gen）**：经历多次 Minor GC 仍存活的对象晋升至此
- `-Xms` 设置初始堆大小，`-Xmx` 设置最大堆大小，两者设为相同值可避免动态扩容的性能抖动

**④ 方法区（Method Area）**

线程共享。存储已加载的**类信息、字段、方法、常量、静态变量、JIT 编译后代码**。

- **JDK 7 及之前**：实现为**永久代（PermGen）**，受 `-XX:MaxPermSize` 限制
- **JDK 8+**：实现为**元空间（Metaspace）**，使用本地内存，受 `-XX:MaxMetaspaceSize` 控制（默认无上限）
- **字符串常量池**在 JDK 7 已移至堆中

**⑤ 直接内存（Direct Memory）**

不属于 JVM 规范定义的区域。NIO 的 `ByteBuffer.allocateDirect()` 直接向 OS 申请堆外内存，避免 Java 堆和 Native 堆之间的数据复制，提升 IO 性能。受物理内存限制，也可能 OOM。

### 5大区域对比

| 区域 | 线程归属 | 可能的异常 | 备注 |
|---|---|---|---|
| 程序计数器 | 线程私有 | 无 | 唯一不会OOM的区域 |
| 虚拟机栈 | 线程私有 | StackOverflowError / OOM | 每次方法调用压栈帧 |
| 本地方法栈 | 线程私有 | StackOverflowError / OOM | HotSpot 与虚拟机栈合并 |
| 堆 | 线程共享 | OOM | GC 主战场，最大区域 |
| 方法区 | 线程共享 | OOM | JDK8+ 改为元空间 |

### 源码分析

```java
// 查看 JVM 堆内存信息
Runtime rt = Runtime.getRuntime();
// 当前已向 OS 申请的总内存（动态扩容后的值）
System.out.println("total: " + rt.totalMemory() / 1024 / 1024 + "MB");
// 最大可用内存，对应 -Xmx
System.out.println("max:   " + rt.maxMemory() / 1024 / 1024 + "MB");
// 当前空闲内存
System.out.println("free:  " + rt.freeMemory() / 1024 / 1024 + "MB");
```

**代码解读**：`totalMemory()` 是当前已向 OS 申请的内存，会随堆扩容增加；`maxMemory()` 是 `-Xmx` 的上限，两者在启动初期可能不等。

---

## 💻 常见坑点

```java
// 生产环境推荐：-Xms 和 -Xmx 设为相同值
// 避免运行中动态扩容触发 Full GC
-Xms2g -Xmx2g

// 元空间 OOM 多由类加载器泄漏引起
// 常见于频繁动态生成类的场景（CGlib 代理、JSP 动态编译）
-XX:MaxMetaspaceSize=512m

// 直接内存 OOM 不会体现在堆 dump 里
// 排查时需结合 -XX:MaxDirectMemorySize 参数和 NIO 使用情况分析
-XX:MaxDirectMemorySize=256m
```

---

## 🔗 项目和关联

### 我的项目中哪里用到了？

[例如：服务出现 Metaspace OOM，排查发现是热部署时旧的 ClassLoader 未释放…]

### 我遇到过什么相关问题？

[例如：接口响应偶尔抖动几百毫秒，定位到是 Full GC 触发的 STW 停顿…]

### 如果是系统设计题，我怎么用它？

[例如：设计大文件传输服务时，用 NIO DirectBuffer 减少内存拷贝，需注意直接内存上限配置…]

### 关联笔记

- [[GC算法与垃圾收集器]]
- [[类加载过程与双亲委派]]
- [[JVM调优参数]]
