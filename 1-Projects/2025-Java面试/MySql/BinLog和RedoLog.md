### MySQL 日志

`MySQL`日志主要包括错误日志、查询日志、慢查询日志、事务日志、二进制日志几大类。其中比较重要的就是二进制日志`binlog`（归档日志）、事务日志`redo log`（重做日志）和`undo log`（回滚日志）。

日志关系如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488502000beqk4o)

### redo log

>[!tip]
>`SHOW VARIABLES LIKE 'datadir';`查看`redo log`数据目录
>
>`SHOW VARIABLES LIKE 'innodb_log%';`查看`redo log`配置信息，包括文件数量、大小、存储路径等


`redo log`（重做日志）**是`InnoDB`存储引擎独有**的，它让`MySQL`有了崩溃恢复的能力。

当`MySQL`实例挂了或者宕机了，重启的时候`InnoDB`存储引擎会使用`rede log`日志恢复数据，保证事务的持久性和完整性。如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-17434885390004odtag)


`MySQL`中数据是以页为单数存储，当你查询一条记录时，硬盘会把一整页的数据加载出来，加载出来的数据叫做数据页，会放到`Buffer Pool`中。后续的查询都是先从`Buffer Pool`中找，没有找到再去硬盘加载其他的数据页直到命中，这样子可以减少磁盘`IO`的次数，提高性能。更新数据的时候也是一样，优先去`Buffer Pool`中找，如果存在需要更新的数据就直接更新。然后会把 “在某个数据页做了什么修改” 记录到重做日志缓存（`redo log buffer`）里，在刷盘的时候会写入`redo log`日志文件里。

如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488560000wgrvra)

每条redo记录由 “表空间号 + 数据页号 + 偏移量 + 修改数据长度 + 具体修改的数据” 组成。

#### 刷盘时机

理想情况下，事务一提交就会进行刷盘操作，但是实际上是刷盘的时机是根据策略来决定的。

`InnoDB`存储引擎为`redo log`的刷盘策略提供了`innodb_flush_log_at_trx_commit`参数，它支持三种策略：

- 0：设置为 0 的时候，每次提交事务时不刷盘。
- 1：设置为 1 的时候，每次提交事务时刷盘。
- 2：设置为 2 的时候，每次提交事务时都只把`redo log buffer`写入`page cache`。

`innodb_flush_log_at_trx_commit`参数默认为 1，当事务提交的时候会调用`fsync`对`redo log`进行刷盘，将`redo log buffer`写入`redo log`文件中。

另外，`Innodb`存储引擎有一个后台线程，每隔`1`秒（可以通过参数调整），就会把会`redo log buffer`中的内容写入到文件系统缓存`page cache`，然后调用`fsync`刷盘。

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488593000rr2etc)


如上图，所以说一个没有提交事务的`redo log`记录，也会被刷盘。

下面是各种刷盘策略的流程图。

##### innodb_flush_log_at_trx_commit = 0

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488619000qyu9tl)


如上图，如果宕机了或者`MySQL`挂了可能造成`1`秒内的数据丢失。

##### innodb_flush_log_at_trx_commit = 1

如上图，只要事务提交成功，`redo log`记录就一定在磁盘里，不会有任务数据丢失。

如果执行事务的时候`MySQL`挂了或者宕机了，这部分日志丢失了，但是因为事务没有提交，所以日志丢了也不会有损失。

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488639000u08cpw)

##### innodb_flush_log_at_trx_commit = 2

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488656000t7r61c)


如上图，当事务提交成功时，`redo log buffer`日志会被写入`page cache`，然后后台线程会刷盘写入`redo log`，由于后台线程是`1`秒执行一次所以宕机或者`MySQL`挂了可能造成`1`秒内的数据丢失。

#### 日志文件组

硬盘上存储的`redo log`日志文件不止一个，而是一个**日志文件组**的形式出现的，每个的`redo log`文件大小都是一样的。它采用的是环形数组形式，从头开始写，写到末尾回到头循环写，如下图所示：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488672000ja706w)


在**日志文件组**中有两个重要的属性，分别是`witre pos、checkpoint`

- **wirte pos**：是当前记录的位置，一边写一边后移。
- **checkpoint**：是当前要擦除的位置，也是后台推移。

每次刷盘`redo log`记录到**日志文件组**中，`wirte log`位置就会后移更新。

每次`MySQL`加载**日志文件组**恢复数据时，会清空加载过的`redo log`，并把`checkpoint`后移更新。

`write pos` 和 `checkpoint` 之间的还空着的部分可以用来写入新的 `redo log` 记录。


如果 `witre pos`追上`checkpoint`，表示**日志文件组**满了，这时候不能再写入新的`redo log`记录，`MySQL`得停下来，清空一些记录，把`checkpoint`推荐一下。

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-17434886870008ofdu3)

#### redo log 小结

`redo log`的作用和它的刷盘时机、存储形式。

可以思考一个问题：**只要每次把修改后的数据页直接刷盘不就好了，为什么还要用`redo log`刷盘？不都是刷盘吗？有什么区别？**

实际上，数据页大小是`16KB`，刷盘比较耗时，可能就修改了数据页的几`byte`数据，没有必要把整页的数据刷盘。而且数据页刷盘都是随机写，因为一个数据页对应的位置可能是在硬盘文件的随机位置，所以性能很差。

如果是写`redo log`，一行记录就占了几十`byte`，只要包含了表空间号、数据页号、磁盘文件偏移量、修改值，再加上是顺序写，所以刷盘效率很高。

所以用 `redo log` 形式记录修改内容，性能会远远超过刷数据页的方式，这也让数据库的并发能力更强。

### binlog

>[!tip]
>`SHOW VARIABLES LIKE 'log_bin_basename';`查询`binlog`基本路径
>
>`SHOW VARIABLES LIKE '%log_bin%';`查询`binlog`配置信息
>
>可以通过`mysqlbinlog`工具解析`binlog`日志内容

`redo log`是物理日志，记录的是 “在某个数据页做了什么修改”，属于`Innodb`存储引擎。

而`binlog`日志是逻辑日志，记录内容是语句的原始逻辑，属于`MySQL Server`层。所有的存储引擎只要发生了数据更新，都会产生`binlog`日志。

`SHOW VARIABLES LIKE 'log_bin_basename';`查询`binlog`基本路径

`SHOW VARIABLES LIKE '%log_bin%';`查询`binlog`配置信息

可以通过`mysqlbinlog`解析`binlog`日志内容

#### `binlog`日志的作用

可以说`MySQL`数据库的**数据备份、主备、主主、住从**都离不开`binlog`，需要依赖`binlog`来同步数据，保证数据一致性。

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488702000dg9al2)


`binlog`会记录所有涉及更新数据的逻辑规则，并且按顺序写。

#### 记录格式

`binlog`日志有三种格式，可以通过`binlog_format`参数设置，有以下三种：

- **statement**
- **row**
- **mixed**

设置`statement`记录的内容是`SQL`语句原文，比如执行一条`update T set update_time = now() where id = 1`，记录内容如下：  

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-17434887200001mcedy)


同步数据时，会执行记录的`SQL`语句，但是有个问题`update_time = now()`这里会获取到当前系统问题，直接执行会导致与原库数据不一致。

为了解决这种问题，我们需要将`binlog_format`设置成`row`，记录的不再是简单的`SQL`语句了，还包含了操作的具体数据，记录内容如下：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-17434887590004x73sk)


`row`格式记录的内容看不到详细信息，通过`mysqlbinlog`工具解析出来。

`update_time = now()`变成了具体的时间，条件后面的`@1、@2`都是该行数据第 1 个~ 2 个字段的原始值（假设这张表只有 2 个字段）。

设置成`row`带来的好处就是同步数据的一致性，通常情况都设置成`row`，这样可以为数据库的恢复与同步带来更好的可靠性。但是这种格式需要大量的容量来记录，比较占用空间，恢复与同步时会更消耗`IO`资源，影响执行速度。

所以又有了一种折中方案，设置为`mixed`，记录的内容是前两者的混合。

`MySQL`会判断这条`SQL`语句是否会引起数据不一致，如果是就用`row`格式，否则就用`statement`格式。

#### 写入机制

`binlog`的写入时机为事务执行过程中，先把日志写到`binlog cache`，事务提交的时候再把`binlog cache`写到`binlog`文件中（实际先会写入`page cache`，然后再由`fsync`写入`binlog`文件）。

因为一个事务的`binlog`不能被拆开，无论这个事务多大，也要确保一次性写入，所以系统会给每个线程分配一块内存作为`binlog cache`。可以通过`binlog_cache_size`参数控制单线程`binlog_cache`大小，如果存储内容超过了这个参数，就要暂存到磁盘。

`binlog`日志刷盘流程如下：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488777000rpyjc6)

- **上图的`write`，是指把日志写入到文件系统的`page cache`，并没有把数据持久化硬盘，所以速度比较快。**
- **上图的 `fsync`才是将数据库持久化到硬盘的操作。**

`write`和`fsync`的时机可以由参数`sync_binlog`控制，可以配置成`0、1、N(N>1)`。

- 设置成 0 时：表示每次提交事务都只会`write`，由系统自行判断什么时候执行`fsync`。
- 设置成 1 时：表示每次提交事务都会执行`fsync`，就和`redo log`日志刷盘流程一样。
- 设置成 N 时：表示每次提交事务都会`write`，但是积累`N`个事务后才`fsync`。

设置为 0 时如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488798000tc4rwg)


从上图可知，`sync_bilog = 0`设置成`0`，只把日志写入`page cache`虽然性能得到了提高，但是事务提交了`fsync`的时候宕机了，可能造成`binlog`日志的丢失。

设置为 2 时如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488809000rjko5g)


在出现`IO`瓶颈的场景里，将`sync_binlog`设置成一个比较大的值，可以提升性能。

同样的，如果机器宕机，会丢失最近`N`个事务的`binlog`日志。

### 两阶段提交

`redo log`（重做日志）让`InnoDB`存储引擎有了崩溃恢复的能力。

`binlog`（归档日志）保证了`MySQL`集群架构数据的一致性。

虽然它们都属于持久化的保证，但是侧重点不一样。

在执行更新语句过程，会记录`redo log`与`binlog`两块日志，以基本的事务为单位，`redo log`在事务执行过程中可以不断写入，而`binlog`日志只有在提交事务的时候才会写入，所以它们写入的时机不一样。

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488821000573jjg)


思考一个问题，如果 redo log 和 binlog 两份日志之间的逻辑不一样，会出现什么问题呢？MySQL 是怎么解决这个问题的呢？

比如有这样一个场景，假设有这么一条语句`update T set c = 1 where id = 2`（c 原值为 0），假如执行过程中写完`redo log`日志后，在写入`binlog`的时候发生了异常，会出现什么情况呢？

如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488841000lmsm91)

由于`binlog`日志没写完就异常，这个时候`binlog`日志里面没有对应的修改记录，之后使用`binlog`同步的数据的时候就会少这一次的更新，这一行数据`c = 0`，而原库使用`redo log`日志恢复，这一行数据`c = 1` ，最终数据不一致。如下图：

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488856000jc94gc)


为了解决两份日志之间的逻辑不一致的问题，`InnoDB`存储引擎使用**两阶段提交**方案。

将`redo log`日志的写入拆分成两个步骤`prepare`和`commit`，如下图：  

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-17434888690005sni12)


使用**两阶段提交**后，写入`binlog`时发生异常也没关系，因为`MySQL`根据`redo log`日志恢复数据时，发现`redo log`日志处于`prepare`阶段，并且没有对应`binlog`日志（根据事务 id 对应），所以就会回滚事务。

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-1743488881000zaknyu)


再想一个场景，`redo lgo`设置`commit`阶段发生异常，事务会不会回滚呢？

![gitee](https://gitee.com/baiyvtang/obsidian-images/raw/master/xiaobai-notes-17434888970003mxdb7)


并不会回滚事务，虽然`redo log`是处于`prepare`阶段，但是存在对应的事务`binlog`日志，所以`MySQL`认为是完整的，所以不会回滚事务。

### 为什么需要BinLog和RedoLog

`BinLog`主要作用为

### undo log

想要保证事务的原子性，就需要在发生异常时，对已经执行的操作进行回滚，在`MySQL`中恢复机制是通过`undo log`（回滚日志）实现的，所有事务进行的修改都会先被记录到这个回滚日志，然后再执行其他相关的操作。如果执行过程中遇到异常的话，我们直接利用回滚日志中的信息将数据回滚到修改之前的样子。并且，回滚日志会先于数据持久化到磁盘上。这样就保证了即使遇到数据库突然宕机等情况，当用户再次启动数据库的时候，数据库还能够通过查询回滚日志来回滚将之前未完成的事务。

另外，`MVCC`的实现依赖：**隐藏字段、`Read View`、`undo log`**。在底层实现中，`InnoDB`通过数据行的`DB_TRX_ID`和`Read View`来判断数据的可见性，如不可见，则通过数据行`DB_ROLL_PTR`找到`undo log`中的历史版本。每个事务读到的数据版本可能是不一样的，在同一个事物里，用户只能看到该事务创建`Read View`之前已经提交的修改和该事务本身做的修改。

### 总结

`MySQL InnoDB`引擎使用`redo log`日志保证事务的持久性，使用`undo log`日志保证事务的原子性。

`MySQL`数据库的**数据备份、主备、主主、主从**离不开`binlog`，需要依赖`binlog`来同步数据，保证数据的一致性。
