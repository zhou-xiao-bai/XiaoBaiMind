---
tags: [并发, synchronized, volatile, 锁机制]
掌握程度: ⭐️模糊
重要程度: 🔥高
上次复习: 2026-03-18
关联: [Java内存模型(JMM), AQS原理, 并发集合]
---

## 🧠 面试速记

<details>
<summary>synchronized 和 ReentrantLock 有什么区别？</summary>

synchronized 是 JVM 关键字，自动加解锁，不支持超时/中断/公平配置；ReentrantLock 是 API，需手动 lock/unlock，支持超时获取、可中断等待、公平模式、多 Condition 对象。底层：synchronized 重量级时依赖 Monitor；ReentrantLock 基于 AQS（state 变量 + CLH 等待队列）。简单同步优先用 synchronized（JVM 有锁升级优化，代码简洁不用 try-finally）；需要精细控制（超时/公平/多条件）时用 ReentrantLock。

</details>

<details>
<summary>锁升级的过程是什么？JDK17 为什么移除偏向锁？</summary>

无锁 → 偏向锁（仅一线程，CAS 写线程 ID 到 MarkWord，后续进入零额外开销）→ 轻量级锁（第二个线程竞争，CAS 自旋抢 Lock Record，避免阻塞）→ 重量级锁（自旋超阈值，膨胀为 Monitor，线程进 _EntryList 被 park() 阻塞）。单向升级，不可降级。

JDK17 移除偏向锁（JEP 374）：撤销偏向锁需 STW，现代多核场景维护成本远大于收益；主流框架已不依赖此优化。

</details>

<details>
<summary>CAS 是什么原理？有哪些问题？</summary>

Compare And Swap：比较内存现值与期望值，相同则原子写入新值，否则失败。底层依赖 CPU cmpxchg 单条原子指令，不需要 OS 介入。三个问题：

① ABA（值改回原值感知不到，用 AtomicStampedReference 附加版本号解决）；
② 自旋空转浪费 CPU（冲突频繁时严重）；
③ 只能保证单变量原子性（多变量需封装对象或用锁）。

</details>

<details>
<summary>synchronized 怎么保证原子性、可见性、有序性？</summary>

**原子性**：修饰代码块时字节码直接插入 monitorenter/monitorexit；修饰方法时在 class 文件 access_flags 设置 ACC_SYNCHRONIZED 标志位（JVM 调用该方法时自动处理加解锁）。锁内代码可以被 OS 暂停（上下文切换），但其他线程拿不到锁，原子性 = 不被其他同类操作打断，不是线程不会被暂停。

**可见性**：释放锁前 flush 工作内存到主存，获取锁后 invalidate 缓存，等效 volatile。

**有序性**：as-if-serial 保证单线程内重排序不影响结果，synchronized 块对外表现有序，外部线程不会看到中间态。

</details>

<details>
<summary>Monitor 的结构？wait/notify 流程？</summary>

Monitor 核心字段：`_owner`（持锁线程引用）、`_count`（重入次数）、`_EntryList`（竞争锁失败的阻塞队列）、`_WaitSet`（调用 wait() 后挂起的线程集合）。Monitor 只在重量级锁时使用。

`_EntryList` 里的线程是真正阻塞的（非自旋）：底层 pthread_mutex_lock + pthread_cond_wait 进入内核 BLOCKED 状态，不占 CPU，持锁线程释放时 pthread_cond_signal 唤醒。

wait() 流程：原子地释放锁 + 进入 _WaitSet + park()（底层 Linux futex），Java 线程状态变 WAITING，内核线程休眠；notify() 将 _WaitSet 中一个线程移到 _EntryList，unpark() 唤醒后重新竞争锁。

</details>

<details>
<summary>乐观锁和悲观锁的区别？版本号机制怎么保证原子性？</summary>

乐观锁认为冲突少，不加锁，修改时用版本号或 CAS 校验，失败重试，适合读多写少；悲观锁认为一定有冲突，先拿锁再操作，适合写多竞争激烈。

版本号原子性：数据库乐观锁的校验+更新是单条 SQL（`UPDATE t SET data=?, version=version+1 WHERE id=? AND version=?`），由数据库行锁保证原子性，返回 0 行 = 有人抢先改了，直接重试。Java CAS 由 CPU cmpxchg 单指令保证，同样不分步。

</details>

<details>
<summary>公平锁和非公平锁的区别？各主要锁默认哪种？</summary>

公平锁按 AQS 等待队列顺序分配，无饿死风险但吞吐低；非公平锁新来线程可直接 CAS 抢，不排队，吞吐高但可能饿死等待很久的线程。

各锁默认：synchronized 非公平（不可配置）；ReentrantLock 默认非公平，`new ReentrantLock(true)` 改公平；Semaphore 默认非公平，`new Semaphore(n, true)` 改公平。

</details>

<details>
<summary>什么是可重入锁？原理是什么？为什么必须是可重入的？</summary>

同一线程可以多次获取同一把锁而不死锁。原理：锁内部维护持锁线程引用 + 计数器，synchronized 用 Monitor._owner + _count，ReentrantLock 用 AQS._owner + state，每次重入计数器 +1，每次 unlock -1，归零才真正释放。

必要性：A 方法加锁后调用同类中也加锁的 B 方法，没有可重入就自己锁死自己。可重入：synchronized/ReentrantLock/ReentrantReadWriteLock；不可重入：简单 SpinLock（嵌套获取会把自己锁死）。

</details>

---

## ⚖️ 核心设计哲学

| Why（解决什么痛点）| How（怎么解决的） | Cost（有什么代价）|
|---|---|---|
| 多线程同时操作共享变量会产生竞态条件：`i++` 在字节码层是读-改-写三步，两个线程同时执行可能只加了一次。没有锁，就无法保证并发操作的正确性。 | 用「独占访问权」控制临界区——JVM 根据竞争程度自适应选择锁策略（偏向→轻量级→重量级），零竞争时几乎零开销，激烈竞争时才升级到 OS 介入，始终以最小代价保证正确性。 | ① 重量级锁代价大：用户态↔内核态切换，高并发下是性能瓶颈。② 死锁风险：循环等待导致程序永久挂死。③ 锁粒度难把控：粒度太大串行化失去并发优势，太小则管理复杂容易出 bug。 |

---

## 📖 深度解析

### 1. 锁分类总览

- 按竞争策略：乐观锁（版本号/CAS）/ 悲观锁（synchronized/ReentrantLock）
- 按公平性：公平锁（AQS 队列顺序）/ 非公平锁（直接抢）
- 按可重入性：可重入（synchronized/ReentrantLock）/ 不可重入（简单 SpinLock）
- 按排他性：独占锁（同一时刻只有一个线程）/ 共享锁（ReadWriteLock 读锁、Semaphore 允许多线程）
- JVM 内部升级链：偏向锁 → 轻量级锁 → 重量级锁（单向升级）

### 2. Java 对象头与 MarkWord

Java 对象内存布局三部分：
- **对象头**：MarkWord（8字节）+ 类型指针（指针压缩开启时4字节，关闭时8字节）；数组对象额外有数组长度字段（4字节）
- **实例数据**：所有成员变量（包括父类继承的）。父类 private 字段虽然子类代码不能直接访问，但实际存储在对象实例数据区
- **对齐填充**：补足到 8 字节整数倍，无实际内容

MarkWord 随锁状态动态变化（64位 JVM）：

| 锁状态 | MarkWord 内容 | 标志位 |
|---|---|---|
| 无锁 | hashCode + 分代年龄 | 001 |
| 偏向锁 | 偏向线程 ID + 偏向时间戳 | 101 |
| 轻量级锁 | 指向栈帧 Lock Record 的指针 | 00 |
| 重量级锁 | 指向 Monitor 对象的指针 | 10 |
| GC 标记 | 空 | 11 |

**计算对象大小举例**：`new Object()` 开启指针压缩时 = 8（MarkWord）+ 4（类型指针）= 12 字节，填充到 **16 字节**。

用 JOL 工具精确查看：
```java
// 输出每个字段的偏移量、大小以及 MarkWord 当前内容
System.out.println(ClassLayout.parseInstance(new Object()).toPrintable());
```

### 3. 锁升级全过程

**偏向锁（JDK 17 已移除）**

只有一个线程访问时，JVM 通过 CAS 将线程 ID 写入 MarkWord（标志位变为 101），后续同一线程进入时只需比对线程 ID，几乎零开销。

**JDK17 移除原因（JEP 374）**：撤销偏向锁需要 STW，现代多核高并发场景维护成本远大于收益；JDK15 deprecated，JDK17 正式移除。

**轻量级锁**

有第二个线程竞争时，偏向锁撤销，升级为轻量级锁。线程在栈帧创建 Lock Record，将 MarkWord 复制进去，再 CAS 将 MarkWord 替换为指向 Lock Record 的指针（标志位变为 00）。CAS 失败则自旋等待，自旋超阈值则升级为重量级锁。适合线程交替执行、竞争不激烈的场景。

**重量级锁**

自旋超阈值或竞争线程过多，膨胀为重量级锁，MarkWord 指向 Monitor 对象（标志位变为 10）。竞争失败的线程进入 _EntryList，被 park() 挂起阻塞，真正不占 CPU。

**锁升级单向，不可降级**

一旦升级为重量级锁，不会降级回轻量级或偏向锁。只有对象被 GC 回收，新对象创建时才从无锁开始。

### 4. Monitor 机制详解

**Monitor 只在重量级锁时使用**（轻量级锁用 Lock Record，偏向锁用线程 ID 比对）。

核心字段：
- `_owner`：持有锁的线程引用，null 表示无人持有
- `_count`：重入次数，为 0 才真正释放锁
- `_EntryList`：竞争锁失败的线程阻塞队列
- `_WaitSet`：调用 wait() 后释放锁挂起的线程集合

**_EntryList 里的线程是阻塞的，不是自旋**

底层通过 `pthread_mutex_lock` + `pthread_cond_wait` 进入内核 BLOCKED 状态，完全不占 CPU。

**wait() 后内核线程状态**

Java 线程状态变为 `WAITING`。底层 JVM 调用 `park()`（Unsafe.park()），底层是 Linux `futex` 系统调用，内核线程进入休眠（TASK_INTERRUPTIBLE），不占 CPU。`notify()` 后对应线程被 `unpark()` 唤醒，回到就绪队列重新竞争。

**wait() 释放锁会破坏原子性吗？**

不会。wait() 是主动选择"暂停当前工作、让出锁、等待一个条件"——这是语义层面的主动交出。被唤醒后必须重新获取锁才能继续执行 wait() 之后的代码，整个 wait-notify 协作模式本身就是原子性语义的一部分。

**与 JMM 的关系**

wait() 释放锁时会将工作内存修改 flush 到主存，等效 volatile 写；被唤醒后重新获取锁时会 invalidate 工作内存，等效 volatile 读。这是 happens-before 规则的一部分。

### 5. CAS 原理与 Unsafe 类

CAS（Compare And Swap）三要素：内存地址 V、期望值 E、新值 N——只有当 V 的当前值等于 E 时，才原子地将 V 改为 N，否则返回失败。

**原子性保证**：Java CAS 底层是 CPU cmpxchg 单条指令，x86 加 LOCK 前缀保证多核原子性。不需要 OS 介入，不需要上下文切换。

**三大问题**：
- **ABA 问题**：值从 A 改为 B 又改回 A，CAS 仍认为没变。解决：AtomicStampedReference，CAS 时同时校验 stamp
- **自旋空转**：冲突频繁时 CAS 失败率高，线程一直循环消耗 CPU。解决：LongAdder 分段累加降低竞争
- **单变量限制**：CAS 只能保证单个变量原子性。多变量一起原子更新用 AtomicReference 封装对象，或直接上锁

**Unsafe 类能力**（sun.misc.Unsafe）：
- **内存操作**：直接读写任意内存地址
- **内存屏障**：loadFence() / storeFence() / fullFence()，手动实现 volatile 效果
- **CAS**：compareAndSetObject / compareAndSetInt 等，AtomicInteger 底层就是它
- **线程调度**：park(boolean, long) 挂起线程，unpark(Thread) 唤醒——AQS 等待队列的线程管理全靠这两个

### 6. 锁优化技术

这四种优化都是 JVM/JIT 层面的，无需用户干预。

- **自旋锁**：轻量级锁竞争失败时，线程执行忙循环（默认最多 10 次），避免用户态↔内核态切换的开销
- **适应性自旋（Adaptive Spinning）**：JVM 根据历史记录动态调整自旋次数上限。JDK 6 引入
- **锁消除（Lock Elimination）**：JIT 编译器通过逃逸分析发现某个锁保护的对象不可能被其他线程访问，直接消除锁操作
- **锁粗化（Lock Coarsening）**：JVM 检测到对同一对象的多次连续加锁/解锁操作，会合并成一次大的锁范围。典型：StringBuffer 循环 append 会被 JIT 合并

---

## 💻 常见坑点

### 坑点 1：非线程安全集合多线程并发修改

无同步控制下 ArrayList 出现的几种表现：
1. **元素丢失**：两个线程同时 add，内部数组写相同位置，一个被覆盖
2. **数组越界**：两个线程同时判断需要扩容，导致 size 计算错乱，最终抛 ArrayIndexOutOfBoundsException
3. **数据不一致**：size 和数组内容不同步，出现 null 元素

解决：用 CopyOnWriteArrayList（读多写少）或 Collections.synchronizedList（全加锁）或显式加 synchronized。

### 坑点 2：锁对象选错

```java
// 错误：锁的是可变引用
private String lock = "init";
void method() {
    synchronized (lock) {
        lock = "changed"; // 锁对象已经变了！其他线程拿到的是新对象，根本不是同一把锁
    }
}
// 正确：锁对象必须不可变
private final Object lock = new Object();
```

为什么会踩：实际锁的是引用指向的对象，引用变了就是不同的锁。**锁对象必须用 final 修饰**。

### 坑点 3：DCL（双重检查锁）不加 volatile

```java
// 有隐患：无 volatile 的 DCL
class Singleton {
    private static Singleton instance; // 缺少 volatile
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // 这行不是原子的！
                }
            }
        }
        return instance;
    }
}
```

`new Singleton()` 实际分三步：1) 分配内存 2) 初始化对象 3) 将内存地址赋值 instance。JIT 可能将 1→3 重排序，导致另一个线程看到 instance != null 但对象还没初始化完。

**正确写法：** `private static volatile Singleton instance;`

---

## 🔗 项目和关联

### 我的项目中哪里用到了？

- **商品同步任务：** 光云 ERP 多个 MQ 消费线程可能同时处理同一 itemId 的商品消息，用 synchronized(itemId.intern()) 按 ID 分段加锁，避免重复写入导致商品数据乱序
- **库存扣减：** MySQL 乐观锁（版本号）保证库存不超卖：`UPDATE stock SET qty=qty-? WHERE id=? AND qty>=? AND version=?`
- **Dubbo 接口幂等：** 消费者重试导致重复请求，接口层用 Redis 分布式锁（等效悲观锁）保证同一请求只处理一次

### 我遇到过什么相关问题？

- **synchronized 加在方法上锁 this，高并发下性能差：** Spring Bean 是单例，所有请求共用同一个 this，synchronized method() 实际变成全局串行。改用细粒度锁按业务 ID（如 itemId.intern()）锁定最小范围

### 关联笔记

- [[Java内存模型(JMM)]]
- [[并发集合]]
- [[AQS原理剖析]]
- [[线程池与Future]]
