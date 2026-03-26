---
tags: [并发, JMM]
掌握程度: ⭐️⭐️熟悉
重要程度: ⚡️中
上次复习: 2026-03-16
关联: [synchronized与volatile, CAS与Atomic原理]
---

## 🧠 面试速记

<details>
<summary>进程和线程的区别</summary>

进程是从单进程到批处理，再到时间片轮转多进程的，其中每个进程拥有独立的内存区域，线程是CPU时间片轮转的最小单位，每个进程有多个线程。进程间通信麻烦，但是数据同步简单，因为有独立的内存，线程间通信简单，但是数据同步复杂，涉及共享内存。

</details>

<details>
<summary>线程周期</summary>

JAVA线程周期分为六大状态：其中阻塞和等待状态均对应通用线程状态中的休眠状态，此时没有CPU使用权。

- 初始状态（`NEW`）：线程创建，仅代指编程语言中创建出来，但是未调用start运行，如`new Thread()`，线程创建共三种方式，`new Thread()`，`new Thread(new Runnable(){})`，`Callable`
- 可运行状态（`RUNNABLE`）：线程抢占到CPU时间片后即可运行，或已经抢占到时间片正在运行，包含了运行中、就绪、等待IO资源的阻塞，等待网卡资源的阻塞等，后两者在操作系统中是阻塞状态。
- 阻塞状态（`BLOCKED`）：**只有一种状态**，线程等待`synchronized`隐式锁，等待该锁的线程都会从`RUNNABLE`转换为`BLOCKED`状态，当获取到锁时，又会转换为`RUNNABLE`。**注意：线程调用阻塞API的时候，操作系统层面会转为休眠状态，但是`JVM`中线程状态不会变化**，JAVA线程仍然是`RUNNABLE`状态，`JVM`不关心操作系统调度状态。
- 无时限等待状态（`WAITTING`）：可以通过如下和`RUNNABLE`进行转换：
  - 获得`synchronized`锁的线程调用无参的`Object.wait()`方法
  - 调用无参的`Thread.join()`方法
  - 调用`LockSupport.park()`方法
- 有时限等待状态（`TIME_WAITTING`）：调用`Thread.sleep(long millis)`、`Object.wait(long timeout)`、`Thread.join(long millis)`等带超时参数的方法
- 终止状态（`TERMINATED`）：线程执行完毕

</details>

<details>
<summary>JMM Java内存模型（一句话本质）</summary>

JMM 是 JVM 的一份规范，不是真实内存。它的核心是：线程只能操作自己的工作内存（对应 CPU 寄存器/L1缓存），不能直接读写主内存，操作完再刷回去——这天然导致可见性问题。

JMM 用三大保证来对抗：**原子性**（`synchronized`/`Atomic` 保证读改写不被打断）、**可见性**（`volatile` 强制写完刷主存，读时使缓存失效）、**有序性**（`volatile` 内存屏障禁止指令重排）。

最重要的抽象是 **Happens-Before 规则**：只要 A Happens-Before B，A 的修改 B 必然可见，不管底层怎么乱序。四个最常考的场景：单线程顺序、解锁→加锁同一把锁、volatile 写→读、`start()`/`join()` 生命周期规则。

JMM 不是一块物理内存，也不是 JVM 里的堆栈。它是一份JVM实现的规范。因为 x86 CPU 和 ARM CPU 的乱序执行和缓存机制不同，JMM 屏蔽了这些硬件差异。它规定了 JVM 在遇到 `volatile`、`synchronized` 等关键字时，必须向 CPU 插入特定的**内存屏障**。

</details>

<details>
<summary>主内存 vs 工作内存</summary>

- **主内存（Main Memory）：** 所有变量原本存在的地方（物理上对应 RAM 内存）。
- **工作内存（Working Memory）：** 线程私有。线程不能直接读写主内存，必须把变量 copy 到工作内存里操作，完了再刷回去。（物理上对应 CPU 的 **L1/L2缓存** 和 **寄存器**）。
- **痛点：** 这种"私下 copy、延迟上报"的机制，必然导致**可见性**问题。

</details>

<details>
<summary>JMM 的三大基石</summary>

- **原子性：** `i++` 分三步（读、改、写），JMM 不保证原子性。靠 `synchronized` 或 `Atomic`（CAS）解决。
- **可见性：** A 改了数据，B 立刻能看见。靠 `volatile`（强制刷主存）和 `synchronized`（解锁前必须刷主存）解决。
- **有序性：** 防止 JIT 编译器和 CPU 的"指令重排序"。靠 `volatile`（内存屏障禁止插队）解决。

</details>

---

## ⚖️ 核心设计哲学

| Why（解决什么痛点）| How（怎么解决的） | Cost（有什么代价）|
|---|---|---|
| **硬件的"偷懒"：** CPU 为了快，把写操作放进 Store Buffer，导致数据没及时进缓存（MESI 协议失效）。**软件的"自作聪明"：** JIT 编译器为了优化，把变量缓存在寄存器里死读（死循环）。 | **按需分配（提供关键字）：** JMM 提供 `volatile`、`synchronized`、`final`。程序员不加，JMM 默认 CPU 随便乱序；程序员加了，JMM 就生成**内存屏障（Memory Barrier）**，强制刷盘。 | **性能牺牲极其惨重：** 内存屏障会直接使得 CPU 的流水线停顿（Stall），Store Buffer 被迫清空。所以**不要给所有变量都加 volatile**。 |

---

## 📖 深度解析

### 1. Happens-Before（先行发生规则）大白话版

**人话翻译：** "如果 A Happens-Before B，意思是 A 的修改，B **必须能看见**。不管操作系统怎么调度，绝不允许 B 读到旧缓存！"

**核心规则（只记这 4 种业务场景）：**

1. **单线程规则：** 写在前面的代码，修改结果对后面的代码可见。
2. **锁规则（管程锁定）：** A 线程 `unlock` 释放锁，B 线程 `lock` 拿到**同一把锁**。A 在解锁前做的所有修改，B 一定能看见。
3. **volatile 规则（隔山打牛）：** 对一个 volatile 变量的**写**，对后续的**读**可见。更牛的是**传递性**：只要 B 读到了 volatile 变量，那 A 在写 volatile 之前改的**所有普通变量**，B 全都能看见！
4. **生命周期规则：** `start()` 之前的代码对子线程可见；子线程死前的所有代码，对 `join()` 它的主线程可见。

### 2. volatile 底层原理（内存屏障）

`volatile` 的底层不是魔法，而是 **汇编级的 Lock 前缀指令（或 mfence 等）**。

**业务效果总结：**
- **写 volatile 时：** 前面所有的普通变量写操作，必须**一起跟着刷入主内存**（像个推土机）。
- **读 volatile 时：** 强制让当前工作内存里的缓存行失效，必须**重新去主内存拉取**最新的。

### 3. final 关键字的隐秘 JMM 语义（高级考点）

- **痛点：** 对象创建分两步：1. 分配内存并默认初始化（全为0）；2. 调用构造方法赋真实值。如果指令重排，别的线程可能拿到一个**还没走完构造方法**的"半成品"对象。
- **final 语义：** JMM 规定，只要对象在构造函数里没有发生 `this` 逃逸，`final` 字段的初始化**绝不会**被重排序到构造函数之外。注意：这里只能保证final的变量初始化完成了，并不能保证整个对象都初始化完成，因此不能用final成员变量的方式去避免DCL出现的重排序问题。

---

## 💻 常见坑点

### 1. JIT 导致的可见性灵异事件（死循环）

```java
static boolean stop = false; // 没加 volatile

// 线程 A
while(!stop) {
    // 空转。JIT 运行久了，会把它优化成 if(!stop) while(true)。
    // 导致哪怕 B 改了 stop = true，A 也永远死循环。
}
// 解决办法：stop 加上 volatile，禁止 JIT 优化该变量。
```

### 2. 史上最经典 JMM 考题：DCL 单例模式（Double Checked Locking）

```java
public class Singleton {
    // 必须加 volatile！
    private static volatile Singleton instance;

    public static Singleton getInstance() {
        if (instance == null) { // 第一重检查
            synchronized (Singleton.class) {
                if (instance == null) { // 第二重检查
                    instance = new Singleton(); // <--- 灾难发生地
                }
            }
        }
        return instance;
    }
}
```

**致命原理：** `instance = new Singleton();` 在底层被编译为 **3 条汇编指令**：
1. 分配内存空间。
2. 初始化对象（执行构造方法）。
3. 将 `instance` 引用指向这块内存。

如果不加 `volatile`：CPU 可能将指令重排序为 **1 -> 3 -> 2**，线程 B 进来发现 `instance != null`，直接返回一个还没执行构造方法的"半成品"对象。

**加 `volatile`：** 禁止 2 和 3 重排序。确保引用赋值前，对象必须 100% 初始化完毕。

---

## 🔗 项目和关联

### 我遇到过/可能遇到的问题？

- **问题：** 压测时，某个通过 `while` 轮询标志位的任务死活不退出，但在本地 Debug 模式下却正常。
- **关联：** 因为 Debug 模式下禁止了 JIT 深度优化，线上高并发跑久了触发了 JIT 的"循环提升（Loop Hoisting）"，导致读寄存器脏数据。加上 `volatile` 解决。

### 关联笔记

- [[synchronized与volatile]]
- [[原子操作与CAS]]
- [[线程创建与生命周期]]
