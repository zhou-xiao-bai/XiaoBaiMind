
### 服务端相关超时设置

>[!tip]
>可以通过`show variables like 'xxx'`来查看参数值
>全局参数可以通过修改配置文件进行修改，重启后生效；也可以通过`SET GLOBAL wait_timeout = 1800`或`SET SESSION wait_timeout = 60`修改，重启后失效。注意，`SET GLOBAL`不会对当前连接生效，`SET SESSION`对当前连接生效
>

#### 连接超时参数

- `connect_timeout`：控制客户端与服务器建立连接时的握手超时时间，默认值为10秒。
- `wait_timeout`：非交互式连接空闲时的最大等待时间，默认值为8小时（28800s）。如JDBC连接，每次交互会重置该时间，若到达最大时间，则报错`com.mysql.cj.jdbc.exceptions.CommunicationsException: The client was disconnected by the server because of inactivity. See wait_timeout and interactive_timeout for configuring this behavior.`
- `interactive_timeout`：交互式连接空闲时的最大等待时间，默认值为8小时（28800s），适用于通过客户端（如mysql命令行工具）连接的数据库。

>[!tip]
>对于终端连接服务端是交互式的，也就是流式传输数据，对于JDBC等方式是非交互连接，是批量传输数据。两者是通过建立连接的标志位`CLIENT_INTERACTIVE`区分的


#### 查询超时参数

- `max_execution_time`：单个SQL语句的最大执行时间，默认值为0（无限制），单位为毫秒，仅适用于只读的查询语句。若超时会报错`java.sql.SQLException: Query execution was interrupted, maximum statement execution time exceeded`
- `innodb_lock_wait_timeout`：InnoDB存储引擎等待锁的最大时间，默认值为50秒。

### 客户端相关超时设置




### JDBC相关超时设置

- `Statement.setQueryTimeout(int seconds)`：设置单个SQL语句的最大执行时间（单位：秒）。超时后自动取消执行并抛异常`MySQLTimeoutException: Statement cancelled due to timeout or client request`。

### 连接池相关超时设置


### MyBatis相关超时设置


### Spring事务相关超时设置