---
tags: [并发, 线程池, ThreadPoolExecutor]
掌握程度: ⭐️⭐️熟悉
重要程度: 🔥高
上次复习: 2026-03-16
关联: [AQS原理, BlockingQueue原理]
---

## 🧠 面试速记

<details>
<summary>7 大参数是什么？</summary>

`corePoolSize`（核心线程数）、`maximumPoolSize`（最大线程数）、`keepAliveTime`（非核心线程空闲存活时间）、`unit`（时间单位）、`workQueue`（任务队列）、`threadFactory`（线程工厂）、`handler`（拒绝策略）。

记忆口诀：**核最存单队工拒**。

</details>

<details>
<summary>线程池执行流程？</summary>

五步执行顺序（顺序不能错）：
1. 线程数 < corePoolSize：不管有没有空闲线程，直接**新建核心线程**执行
2. 线程数 >= corePoolSize：尝试将任务加入 workQueue——队列未满则入队，**线程不新建**
3. 队列已满：尝试新建非核心线程，前提是线程数 < maximumPoolSize
4. 线程数也达到 maximumPoolSize：触发**拒绝策略** handler
5. 非核心线程执行完后空闲超过 keepAliveTime 就销毁

**高频考点**：不是"先扩线程后入队"，是"**先入队后扩线程**"。核心线程满了任务优先排队，队满了才创建新线程。

**深水炸弹**：第 1 步为什么不复用空闲核心线程？这是设计决策：核心线程数未满就优先新建，是为了尽快达到预期并发度。

</details>

<details>
<summary>4 种拒绝策略？</summary>

- `AbortPolicy`（默认）：直接抛 `RejectedExecutionException`，调用方要捕获处理。
- `CallerRunsPolicy`：谁提交谁执行，起限流作用，但会阻塞调用方线程，需注意死锁风险。
- `DiscardPolicy`：静默丢弃新任务，不抛异常，任务直接消失。
- `DiscardOldestPolicy`：丢弃队列中最老的任务，再重试提交当前任务，适合关心实时性的场景。

</details>

<details>
<summary>如何合理设置线程数？</summary>

- **CPU 密集型任务（N）**：线程数应设置为 N（CPU 核心数）。任务主要瓶颈在于 CPU 计算能力，与核心数相等的线程数能够最大化 CPU 利用率。
- **I/O 密集型任务（M * N）**：线程数可以设置为 M * N，其中 N 是 CPU 核心数，M 建议默认设置为 2，具体取值取决于 I/O 等待时间，需要通过测试和监控找到最佳平衡点。
- **混合型**：`CPU核心数 × (1 + IO等待时间 / CPU计算时间)`，实际项目以压测结果为准。

</details>

<details>
<summary>shutdown() 和 shutdownNow() 的区别？</summary>

`shutdown()` 温和关闭：不再接受新任务，已有任务和队列里的任务都会跑完再停。

`shutdownNow()` 强制关闭：发送中断信号给所有线程，返回队列中未执行的 `List<Runnable>`。

**生产标准写法**：先 `shutdown()` + `awaitTermination()` 等待，超时才 `shutdownNow()`。

</details>

<details>
<summary>为什么不推荐用 Executors 工厂方法？</summary>

- `newFixedThreadPool` / `newSingleThreadExecutor`：用的是**无界 LinkedBlockingQueue**，任务无限堆积会 OOM。
- `newCachedThreadPool`：最大线程数是 `Integer.MAX_VALUE`，瞬间创建海量线程会打爆内存。

必须用 `ThreadPoolExecutor` 构造方法**手动控制所有参数**，每个参数都要有明确依据。

</details>

---

## ⚖️ 核心设计哲学

| Why（解决什么痛点）| How（怎么解决的） | Cost（有什么代价）|
|---|---|---|
| 频繁 `new Thread()` 的代价极高：每个线程默认栈 512KB~1MB，创建和销毁都涉及系统调用（用户态↔内核态切换）。几千个并发任务直接 `new Thread()` 会把 JVM 内存打爆，且 CPU 疯狂做上下文切换。 | 预先创建一批**复用线程** + **任务队列**缓冲峰值 + **动态扩缩容**。把"来一个任务开一个线程"变成"排队等可用线程"，线程可以反复执行不同任务，从而摊薄创建成本。 | 参数配置极其复杂，配错比不用还糟：队列过大 → OOM；线程过多 → CPU 上下文切换飙高；keepAlive 过短 → 非核心线程频繁销毁重建，白忙活。 |

---

## 📖 深度解析

### 1. 7 大参数详解

| 参数 | 作用 | 关键细节 |
|---|---|---|
| `corePoolSize` | 核心线程数，长期保活 | 默认懒创建，可用 `prestartAllCoreThreads()` 预热 |
| `maximumPoolSize` | 线程数上限 | 队列满后才会扩到此上限 |
| `keepAliveTime` | 非核心线程空闲存活时间 | 超时自动销毁；设 `allowCoreThreadTimeOut(true)` 后对核心线程也生效 |
| `TimeUnit` | 时间单位 | 如秒、时、天 |
| `workQueue` | 任务缓冲队列 | 见下方队列类型 |
| `threadFactory` | 线程创建工厂 | 统一设置线程名/优先级/守护线程/异常处理，便于监控排查 |
| `handler` | 拒绝策略 | 4 种见面试速记 |

### 2. 工作队列三种类型

- **`LinkedBlockingQueue`（无界）**：没有容量上限，任务无限堆积，`maximumPoolSize` 形同虚设，`Executors.newFixedThreadPool` 就踩了这个坑。
- **`ArrayBlockingQueue`（有界）**：生产环境推荐，队列满后才触发扩线程和拒绝策略，能有效防止 OOM。
- **`SynchronousQueue`（同步移交）**：容量为 0，任务提交后直接交给线程执行，无空闲线程就立即拒绝。`Executors.newCachedThreadPool` 用的是它，配合无限最大线程数会无限创建线程。

### 3. 线程闲置时的状态

核心线程通过 `BlockingQueue.take()` 阻塞等待任务，操作系统层面是**休眠状态**，不占 CPU。

非核心线程通过 `BlockingQueue.poll(keepAliveTime, unit)` 超时等待，返回 `null` 后进入销毁流程。

判断"空闲线程"的方式：Worker 执行任务前会通过 **AQS 加锁**，`shutdown()` 只对未持有锁（空闲）的线程发中断。

### 4. 优雅关闭标准写法

```java
executor.shutdown(); // 标记关闭，不再接受新任务；中断空闲线程
try {
    if (!executor.awaitTermination(60, TimeUnit.SECONDS)) { // 当前主线程阻塞等待，最多等 60 秒
        executor.shutdownNow(); // 超时后强制关闭，底层调用 interrupt() 中断所有线程
    }
} catch (InterruptedException e) {
    executor.shutdownNow(); // 主线程在阻塞等待时被其他线程中断，进入此分支，需强行关闭线程池
    Thread.currentThread().interrupt(); // 重新标记中断状态：抛出 InterruptedException 后中断标志会被自动清除，必须手动重置
}
```

### 5. 生命周期 5 种状态

`ctl` 变量（`AtomicInteger`）高 3 位存状态，低 29 位存线程数，一个变量同时管两件事。

- **`RUNNING`**：接受新任务，处理队列任务。初始状态。
- **`SHUTDOWN`**：`shutdown()` 后进入。不接受新任务，但队列任务跑完。
- **`STOP`**：`shutdownNow()` 后进入。不接受新任务，不处理队列任务，中断运行中的线程。
- **`TIDYING`**：所有任务终止、线程数为 0，准备执行 `terminated()` 钩子。
- **`TERMINATED`**：`terminated()` 执行完毕，彻底结束。

状态单向流转：`RUNNING` → `SHUTDOWN`/`STOP` → `TIDYING` → `TERMINATED`。

---

## 💻 常见坑点

### 1. Executors 工厂的三个地雷

```java
// 危险：无界队列，任务堆积 OOM
ExecutorService bad1 = Executors.newFixedThreadPool(10);

// 危险：最大线程 Integer.MAX_VALUE，线程爆炸
ExecutorService bad2 = Executors.newCachedThreadPool();

// 正确：所有参数自己定，心里有数
ExecutorService good = new ThreadPoolExecutor(
    10, 20, 60L, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(500),
    new ThreadFactoryBuilder().setNameFormat("order-pool-%d").build(),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

### 2. CallerRunsPolicy 的死锁风险

如果提交线程本身就是线程池里的线程（嵌套提交），`CallerRunsPolicy` 会让这个工作线程去执行任务。如果这个任务又在等待线程池里其他任务的结果，就会死锁。**不要在工作线程中嵌套提交任务并等待结果。**

### 3. 线程池异常吞噬（submit vs execute）

```java
// execute：异常直接抛出，线程终止，线程池会新建线程补位
executor.execute(() -> { throw new RuntimeException("boom"); }); // 能看到异常

// submit：异常被包在 Future 里，不调用 get() 就永远不知道出错了
Future<?> f = executor.submit(() -> { throw new RuntimeException("boom"); }); // 静默失败！
f.get(); // 必须调用 get() 才能拿到异常
```

**最佳实践**：工作线程内部用 `try-catch` 兜底，或给 `ThreadFactory` 设置 `UncaughtExceptionHandler`。

---

## 🔗 项目和关联

### 光云项目中哪里用到了？

ERP 中异步处理商品同步、库存刷新等批量任务时，用线程池控制并发度，防止 DB 打满。

### 如果是系统设计题，我怎么用它？

设计异步任务处理系统时：核心线程 = 日常并发量，最大线程 = 峰值，队列 = 缓冲区，拒绝策略 = 降级保护。

### 关联笔记

- [[AQS原理剖析]]
- [[Java内存模型(JMM)]]
