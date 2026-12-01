---
title: "简历技能八股 · 底层原理（权威原文版）"
menu_id: interview
---

> 原则：**先引权威原文，再白话拆开，最后落到简历场景。**  
> 面试口述仍用三步：**结论 → 原理链路 → 边界/代价 → 我做过什么。**

**主要来源**

| 主题 | 权威来源 |
|---|---|
| HashMap | [美团技术团队《重新认识 HashMap》](https://tech.meituan.com/2016/06/24/java-hashmap.html)、[JEP 180](https://openjdk.org/jeps/180)、OpenJDK 源码注释 |
| JMM | [JSR-133 FAQ（Jeremy Manson / Brian Goetz）](https://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html) |
| AQS | [Doug Lea《The java.util.concurrent Synchronizer Framework》](https://gee.cs.oswego.edu/dl/papers/aqs.pdf) |
| G1 | [Oracle GC Tuning Guide · G1](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector.html) |
| Redis 锁 | [Redis 官方 Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) |
| Redisson | [Redisson Reference Guide · Locks](https://redisson.pro/docs/data-and-services/locks-and-synchronizers/) |
| RabbitMQ | [TTL](https://www.rabbitmq.com/docs/ttl)、[Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx) |
| MySQL MVCC | [InnoDB Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html) |
| Nacos | [Nacos 一致性协议（官方电子书）](https://nacos.io/docs/ebook/agxdnq/) |

---

## 1. HashMap（Java 核心）

### 1.1 结构是什么

**美团原文：**

> 从结构实现来讲，HashMap 是数组+链表+红黑树（JDK1.8 增加了红黑树部分）实现的……Java 中 HashMap 采用了链地址法。链地址法，简单来说，就是数组加链表的结合。在每个数组元素上都一个链表结构，当数据被 Hash 后，得到数组下标，把数据放在对应下标元素的链表上。

**白话**  
桶数组负责 O(1) 定位；同一桶里多个 key 挂成链表；JDK8 起链太长再变红黑树，最坏从 O(n) 收到 O(log n)。

### 1.2 为什么容量是 2 的幂、负载因子 0.75

**美团原文：**

> threshold = length * Load factor。……超过这个数目就重新 resize(扩容)，扩容后的 HashMap 容量是之前容量的两倍。默认的负载因子 0.75 是对空间和时间效率的一个平衡选择……  
> HashMap 底层数组的长度总是 2 的 n 次方……当 length 总是 2 的 n 次方时，`h & (length-1)` 运算等价于对 length 取模，也就是 `h % length`，但是 `&` 比 `%` 具有更高的效率。

**白话**  
`0.75`：桶别太空（浪费内存）也别太满（碰撞多）。  
容量取 2 的幂：用位运算代替取模，又方便扩容时「看多出来的那一位」拆桶。

### 1.3 下标怎么算（高位扰动）

**美团原文（对应源码）：**

> Hash 算法本质上就是三步：取 key 的 hashCode 值、高位运算、取模运算。  
> `(h = key.hashCode()) ^ (h >>> 16)`  
> `h & (length-1)`

**白话**  
只取 hashCode 低位时，高位变化体现不出来，容易扎堆。先把高 16 位异或进低 16 位，再和 `length-1` 做与，分布更匀。

### 1.4 为什么引入红黑树

**JEP 180 原文：**

> once the number of items in a hash bucket grows beyond a certain threshold, that bucket will switch from using a linked list of entries to a balanced tree. In the case of high hash collisions, this will improve worst-case performance from O(n) to O(log n).

**美团补充口语：**

> 当链表长度太长（默认超过 8）时，链表就转换为红黑树……

**OpenJDK 源码常量（常背）：** `TREEIFY_THRESHOLD = 8`；树化前若表容量还小，会先扩容（常见口述：容量要到 64 才真正树化）。

### 1.5 JDK8 扩容为什么「不用重新算 hash」

**美团原文：**

> 我们使用的是 2 次幂的扩展（指长度扩为原来 2 倍），所以，元素的位置要么是在原位置，要么是在原位置再移动 2 次幂的位置。……不需要像 JDK1.7 的实现那样重新计算 hash，只需要看看原来的 hash 值新增的那个 bit 是 1 还是 0 就好了，是 0 的话索引没变，是 1 的话索引变成「原索引+oldCap」。

**白话**  
16→32 时，mask 多出 1 位。看这一位：0 留原桶，1 去 `原桶+16`。高低两条链拆开，且 JDK8 保序（对比 1.7 头插可能死链）。

### 1.6 面试口述（30 秒）

「HashMap 是数组桶 + 链/树。key 先扰动 hash，再用 `hash & (n-1)` 定位。冲突拉链，链长到阈值且表够大就树化。size 超过 `容量×0.75` 扩成两倍，按高位拆到原索引或原索引+旧容量。它不是线程安全的；并发用 ConcurrentHashMap。」

**落到简历**  
字段映射、配置表：初始化构建后只读，或整体换快照，避免并发写 HashMap。

---

## 2. JMM 与 happens-before

### 2.1 什么叫「错误同步」

**JSR-133 FAQ 原文（Brian Goetz / Jeremy Manson）：**

> When we talk about incorrectly synchronized code in the context of the Java Memory Model, we mean any code where  
> 1. there is a write of a variable by one thread,  
> 2. there is a read of the same variable by another thread and  
> 3. the write and read are not ordered by synchronization  
> When these rules are violated, we say we have a data race on that variable.

**白话**  
不是「我感觉写在读前面」就算数；跨线程同一变量的写和读，中间必须有同步边，否则就是数据竞争，JVM/CPU 可以乱序、缓存不刷新。

### 2.2 同步不止互斥

**原文：**

> Synchronization has several aspects. The most well-understood is mutual exclusion… But there is more to synchronization than mutual exclusion. Synchronization ensures that memory writes by a thread before or during a synchronized block are made visible in a predictable manner to other threads which synchronize on the same monitor.

**白话**  
`synchronized` / 锁：一边互斥，一边建立可见性（释放像「刷出」，获取像「重载」——FAQ 用 cache 作通俗比方）。

### 2.3 happens-before 规则（直接背原文列表）

**原文：**

> - Each action in a thread happens before every action in that thread that comes later in the program's order.  
> - An unlock on a monitor happens before every subsequent lock on that same monitor.  
> - A write to a volatile field happens before every subsequent read of that same volatile.  
> - A call to start() on a thread happens before any actions in the started thread.  
> - All actions in a thread happen before any other thread successfully returns from a join() on that thread.

**白话速记**  
同线程程序序；同锁 unlock→lock；volatile 写→读；start / join。有 HB 才保证「看见且有序」。

### 2.4 volatile 边界

**FAQ 强调：** volatile 写对后续读建立 HB，但 **`count++` 仍是读改写三步，不是原子**。要原子用 `AtomicInteger` 或加锁。

---

## 3. AQS（JUC 底座）

### 3.1 同步器在干什么

**Doug Lea 论文原文（acquire / release 骨架）：**

```text
An acquire operation proceeds as:
while (synchronization state does not allow acquire) {
  enqueue current thread if not already queued;
  possibly block current thread;
}
dequeue current thread if it was queued;

And a release operation is:
update synchronization state;
if (state may permit a blocked thread to acquire)
  unblock one or more queued threads;
```

**白话**  
抢不到就排队睡觉；释放时改状态，再叫醒队列里的人。`ReentrantLock`、`Semaphore`、`CountDownLatch` 都套这套。

### 3.2 三大零件

**论文原文：**

> Support for these operations requires the coordination of three basic components:  
> • Atomically managing synchronization state  
> • Blocking and unblocking threads  
> • Maintaining queues

**对应落地**

1. **state**：一个 `int`，`getState/setState/compareAndSetState`（CAS + volatile 语义）。  
2. **阻塞**：`LockSupport.park / unpark`（论文专门解释了为什么不用过时的 suspend/resume）。  
3. **队列**：CLH 变体 FIFO 等待队列。

### 3.3 子类只填 tryAcquire / tryRelease

**论文：**

> Concrete classes based on AbstractQueuedSynchronizer must define methods tryAcquire and tryRelease… tryAcquire must return true if synchronization was acquired, and tryRelease must return true if the new synchronization state may allow future acquires.

**白话**  
模板方法：AQS 管排队和睡觉；`ReentrantLock` 只管「state 从 0 改 1、可重入 +1」这种状态语义。

### 3.4 面试口述

「JUC 锁和同步器大多站在 AQS 上：一个 int 状态 + FIFO 队列 + park/unpark。拿不到锁就入队阻塞；释放成功就唤醒后继。公平锁按队列来，非公平允许插队换吞吐。」

---

## 4. JVM 与 G1

### 4.1 G1 是什么（Oracle 定义）

**Oracle 原文：**

> G1 is a generational, incremental, parallel, mostly concurrent, stop-the-world, and evacuating garbage collector which monitors pause-time goals in each of the stop-the-world pauses.  
> G1 aims to provide the best balance between latency and throughput…  
> The Garbage-First collector is not a real-time collector. It tries to meet set pause-time targets with high probability… but not always with absolute certainty for a given pause.

**白话**  
分代、增量、并行、大部分标记可并发、回收时仍有 STW、靠**复制疏散**整理；追求「大概率满足停顿目标」，不是硬实时。

### 4.2 堆为什么切成 Region

**Oracle 原文：**

> G1 partitions the heap into a set of equally sized heap regions… A region is the unit of memory allocation and memory reclamation. At any given time, each of these regions can be empty or assigned to a particular generation, young or old.  
> …G1 reclaims space in the most efficient areas first (that is the areas that are mostly filled with garbage, therefore the name)

**白话**  
不再要求年轻代/老年代物理连续一大块。按 Region 分配；优先清「垃圾最多」的 Region，所以叫 Garbage-First。大对象可能占多个 Region（Humongous）。

### 4.3 回收周期（Young-Only → Mixed）

**Oracle 原文（压缩）：**

> On a high level, the G1 collector alternates between two phases. The Young-Only phase… The Space-Reclamation phase is where G1 reclaims space in the old generation incrementally…  
> …old generation occupancy reaches… Initiating Heap Occupancy threshold… Concurrent Start… marking… Remark and Cleanup… Mixed collections.

**白话时间线**

1. 多轮 Young GC，对象逐渐晋升老年代。  
2. 老年代占用到阈值 → Concurrent Start，开始并发标记。  
3. Remark / Cleanup。  
4. Mixed GC：收年轻代 + 选中的老年代 Region。  
5. 实在扛不住才 Full GC（整堆压缩，要极力避免）。

### 4.4 面试口述 + 简历

「G1 把堆切 Region，按停顿目标挑选垃圾多的 Region 做疏散复制。先 Young，再并发标记，再 Mixed。它换一点 CPU 换更稳的停顿，不是绝对实时。」  
批同步场景：控制单批对象数量，降低晋升与老年代压力（原理在「分配速率 / 存活集合」，不在盲目加 `-Xmx`）。

---

## 5. Redis 分布式锁与 Redisson

### 5.1 锁要满足什么

**Redis 官方原文：**

> 1. Safety property: Mutual exclusion. At any given moment, only one client can hold a lock.  
> 2. Liveness property A: Deadlock free. Eventually it is always possible to acquire a lock, even if the client that locked a resource crashes or gets partitioned.  
> 3. Liveness property B: Fault tolerance. As long as the majority of Redis nodes are up, clients are able to acquire and release locks.

### 5.2 单实例正确写法（官方）

**原文：**

```text
SET resource_name my_random_value NX PX 30000
```

> The command will set the key only if it does not already exist (NX option), with an expire of 30000 milliseconds (PX option). The key is set to a value "my_random_value". This value must be unique across all clients and all lock requests.

释放（官方 Lua，旧版通用）：

```lua
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

**官方强调为什么必须带随机值：**

> This is important in order to avoid removing a lock that was created by another client. For example a client may acquire the lock, get blocked… longer than the lock validity time… and later remove the lock, that was already acquired by some other client.

**白话**  
`NX` 保证互斥抢占；`PX` 防死锁；随机 token + 校验删除，防误删别人的锁。

### 5.3 主从切换为什么不够（官方警告）

**原文：**

> Redis replication is asynchronous.  
> 1. Client A acquires the lock in the master.  
> 2. The master crashes before the write… is transmitted to the replica.  
> 3. The replica gets promoted to master.  
> 4. Client B acquires the lock… SAFETY VIOLATION!

**白话**  
锁写到 master 还没复制，failover 后别人又能拿到同一把锁。单 Redis + 复制**不能**提供严格互斥；业务关键路径必须再靠 DB 状态机/版本号。

### 5.4 Redisson 看门狗（官方 Reference）

**Redisson 原文：**

> If Redisson instance which acquired lock crashes then such lock could hang forever in acquired state. To avoid this Redisson maintains lock watchdog, it prolongs lock expiration while lock holder Redisson instance is alive. By default lock watchdog timeout is 30 seconds and can be changed through Config.lockWatchdogTimeout setting.  
> `leaseTime` parameter during lock acquisition can be defined. After specified time interval locked lock will be released automatically.

**配置文档原文：**

> This parameter is only used if an RLock object is acquired without the `leaseTimeout` parameter. The lock expires after `lockWatchdogTimeout` if the watchdog didn’t extend it…

**白话对照**

| 用法 | 行为 |
|---|---|
| `lock()` 不设 lease | 看门狗续期；JVM 活着锁就续；崩了大约 30s 内过期 |
| `lock(10, SECONDS)` | **不看门狗**；到点必放，业务超时则双持有风险 |

### 5.5 简历场景怎么讲（支付 / 关单）

「用 Redisson 按平台+项目+订单加锁，降低支付回调和延迟关单的并行入口。但官方也说复制异步时锁可能双持有，看门狗也不能防 GC/杀进程后续期失败。所以事务里必须 `WHERE status='待支付'` 做状态 CAS；重复消息靠幂等；失败步骤补偿库存/券/退款。锁是互斥层，不是正确性唯一层。」

---

## 6. RabbitMQ：TTL + 死信 ≈ 延迟队列

### 6.1 TTL 是什么

**RabbitMQ 官方原文：**

> Message TTL determines how long messages can be retained in a queue. If the retention period of a message in a queue exceeds the message TTL of the queue, the message expires and is discarded.  
> "Discarded" means that the message will not be delivered to any of subscribed consumers…

可队列级 `x-message-ttl` / 策略 `message-ttl`，或发消息时 `expiration`（毫秒字符串）。两者都设时取更小者。

### 6.2 过期后何时死信（延迟队列关键坑）

**官方原文：**

> Quorum queues dead letter expired messages when they reach the head of the queue.  
> Classic queues… When the message reaches the head of the queue…  
> When setting per-message TTL expired messages can queue up behind non-expired ones until the latter are consumed or expired. Hence resources used by such expired messages will not be freed…

**白话**  
过期消息往往要**排到队头**才真正丢掉/进死信。队头一条 TTL=1 小时，后面哪怕只要 1 分钟，也得等队头先处理完——这就是「延迟队列不准时」的根因。

### 6.3 死信交换机

**官方 DLX 原文（触发条件）：**

> Messages from a queue can be "dead-lettered"… when any of the following… occur.  
> 1. …rejected… with requeue… false  
> 2. The message expires due to per-message TTL  
> 3. …queue exceeded a length limit  
> 4. …returned more times… than the delivery-limit  

**延迟关单套路**  
业务消息 → 带 TTL 的等待队列（无消费者）→ 过期死信到 DLX → 路由到「关单消费队列」。

### 6.4 面试口述

「我们用 TTL + DLX 做订单超时关单：消息在延迟队列里到期变成死信，再进真正关单队列。官方指出过期常在队头才处理，所以同一队列混多种 TTL 会互相堵住。消费端必须再查订单状态，已支付就跳过。」

---

## 7. MySQL InnoDB：一致性读与 MVCC

### 7.1 一致性非锁定读（官方定义）

**MySQL 手册原文：**

> A consistent read means that InnoDB uses multi-versioning to present to a query a snapshot of the database at a point in time. The query sees the changes made by transactions that committed before that point in time, and no changes made by later or uncommitted transactions.  
> …A consistent read does not set any locks on the tables it accesses, and therefore other sessions are free to modify those tables at the same time…

**白话**  
普通 `SELECT`（RC/RR）多半走快照读：看某个时间点已提交的版本，自己不加锁，别人还能改。靠 undo 多版本，不是靠堵住别人。

### 7.2 RR 默认：第一次读定快照

**原文：**

> If the transaction isolation level is REPEATABLE READ (the default level), all consistent reads within the same transaction read the snapshot established by the first such read in that transaction.  
> With READ COMMITTED… each consistent read… sets and reads its own fresh snapshot.

**白话**  
RR：事务里第一次普通 SELECT 定格，后面普通 SELECT 还看同一张「旧照片」。  
RC：每次 SELECT 换新照片。

### 7.3 快照读 ≠ 当前读（官方 Note）

**原文要点：**

> The snapshot of the database state applies to SELECT statements within a transaction, not necessarily to DML statements.  
> …a DELETE or UPDATE… could affect those just-committed rows, even though the session could not query them.

**白话**  
`UPDATE/DELETE/SELECT … FOR UPDATE` 是当前读，走锁 + 最新版本；别以为 RR 下「我 SELECT 看不到就不能改到」。

### 7.4 行里藏了什么（多版本）

**手册《InnoDB Multi-Versioning》要点：** 行上有事务号、回滚指针等；更新在 undo 留旧版；一致性读沿 undo 链还原出快照可见版本。

### 7.5 慢 SQL / 索引（原理一句话）

InnoDB 聚簇索引叶子是整行；二级索引叶子是主键，通常再回表。联合索引遵守最左前缀；`EXPLAIN` 看 `type/key/rows/Extra`。

---

## 8. Nacos：为什么又是 Raft 又是 Distro

### 8.1 官方选型逻辑

**Nacos 官方电子书原文（春少 / PMC）：**

> 服务发现注册中心……需要在任何场景下，尽最大可能保证……可用性……心跳可自动完成服务数据补偿……强一致性的共识算法……如果当前集群可用的节点数没有过半的话，整个算法直接「罢工」，而最终一致共识算法……更能保证服务的可用性……  
> 而对于 Nacos 服务发现注册中的持久化服务……需要由 Nacos 保障数据在各个节点之间的强一致性……  
> 配置数据……必须保证大部分的节点都保存了此配置数据才能认为配置被成功保存了……只能使用强一致性共识算法。

**白话对照**

| 数据 | 更在意 | 协议 |
|---|---|---|
| 临时实例（心跳续约，默认微服务） | 可用、可最终一致 | **Distro（AP）** |
| 持久化实例 / 配置（不能丢变更） | 多数派写成功 | **Raft / JRaft（CP）** |

### 8.2 Distro 设计直觉（官方）

> Distro 算法引入了权威 Server 的概念，每个节点负责一部分数据以及将自己的数据同步给其他节点，有效的降低了消息冗余的问题。（相对 Gossip 随机转发）

**面试一句**  
「Nacos 不是单一一致性：注册临时实例走 Distro 保可用；配置等走 Raft 保多数派一致。别笼统说 Nacos=CP 或=AP。」

---

## 9. DDD 与交易一致性（结合官方锁警告）

权威文档不会替你写业务，但 **Redis 官方已写明：锁在故障下可能双持有**。因此简历里的三层是工程正解：

1. **Redisson 锁**：降并发入口（官方单实例算法）。  
2. **聚合内状态机 + DB 条件更新**：唯一真相（订单 status/version）。  
3. **补偿 / 对账**：渠道晚到、部分失败时的最终一致。

**聚合根口述**  
「订单是一致性边界：金额、状态迁移在一个事务里守住不变量；库存/券/渠道在边界外，用消息和补偿协作，而不是分布式大事务。」

---

## 10. 一条综合串讲（支付 vs 关单）

用上面原文串起来：

1. 下单落库待支付；发 **TTL 消息**进延迟队列（RabbitMQ TTL 文档）。  
2. 到期 **dead-letter** 到关单队列（DLX 文档）。  
3. 支付回调与关单都抢 **SET NX PX + token** 类锁（Redis 锁文档 / Redisson 看门狗）。  
4. 事务里 **当前读 + status 条件更新**（InnoDB 当前读 vs 快照读）。  
5. 承认复制与看门狗边界（Redis / Redisson 原文），靠状态机防双写。  
6. 销量/通知走异步；消费幂等。

---

## 11. 附录：值得收藏的原文链接

1. https://tech.meituan.com/2016/06/24/java-hashmap.html  
2. https://openjdk.org/jeps/180  
3. https://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html  
4. https://gee.cs.oswego.edu/dl/papers/aqs.pdf  
5. https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector.html  
6. https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/  
7. https://redisson.pro/docs/data-and-services/locks-and-synchronizers/  
8. https://www.rabbitmq.com/docs/ttl  
9. https://www.rabbitmq.com/docs/dlx  
10. https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html  
11. https://nacos.io/docs/ebook/agxdnq/  

---

## 12. 使用建议

- **背结构**：每节先能复述「原文结论句」，再展开白话。  
- **防杠**：锁、TTL、RR 幻读、G1 停顿——以官方 disclaimer 为准，别说满。  
- **深挖**：某节要「源码级逐行」时，指定章节即可继续扩（例如只扩 HashMap `resize` 或 AQS `acquireQueued`）。
