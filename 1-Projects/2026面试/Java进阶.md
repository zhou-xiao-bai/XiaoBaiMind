# Java进阶

## 类加载器和双亲委派机制

类加载器的作用就是，将.class字节码（来源可以是本地.class、远程.class、动态生成.class）文件进行加载到JVM在方法区生成一个.class对象。大部分类都会在使用的时候才会触发类加载。一个类只会被一个类加载器加载一次。

<aside> 💡

JVM判断一个类是否相同是通过ClassLoader+类的全限定类名相同的，比如一个tomcat两个应用，分别需要同类名的不同类。这也意味着：**同一个 `.class` 文件，被两个不同的类加载器加载后，JVM 认为是两个完全不同的类**，互相之间不能强转、不能 `instanceof`，否则抛 `ClassCastException`。

</aside>

### 四种类加载器

- **`BootstrapClassLoader`(启动类加载器)**：最顶层的加载类，由 C++实现，通常表示为 null，并且没有父级，主要用来加载 JDK 内部的核心类库（ `%JAVA_HOME%/lib`目录下的 `rt.jar`、`resources.jar`、`charsets.jar`等 jar 包和类）以及被 `Xbootclasspath`参数指定的路径下的所有类。
- **`ExtensionClassLoader`(扩展类加载器)**：主要负责加载 `%JRE_HOME%/lib/ext` 目录下的 jar 包和类以及被 `java.ext.dirs` 系统变量所指定的路径下的所有类。
- **`AppClassLoader`(应用程序类加载器)**：面向我们用户的加载器，负责加载当前应用 classpath 下的所有 jar 包和类。
- **用户自定义类加载器**：继承 `ClassLoader`，可以实现如加载网络上加密的字节码文件、热部署等。

除了启动类加载器，其他的类加载器均是通过继承`ClassLoader`实现的。

### ClassLoader 三个关键方法

```java
// ① loadClass：加载指定二进制名称的类，内部实现了双亲委派机制。
//    name 为类的二进制名称，resolve 如果为 true，在加载时调用 resolveClass(Class<?> c) 方法解析该类。
//    重写 loadClass = 打破双亲委派（Tomcat 就是这么干的）
protected Class<?> loadClass(String name, boolean resolve)

// ② findClass：根据类的二进制名称来查找类，默认实现是空方法。
//    重写 findClass = 自定义加载路径，但不破坏双亲委派
protected Class<?> findClass(String name)

// ③ defineClass：把一段 byte[]（字节码二进制数据）变成 JVM 里的 Class 对象。
//    这是真正的"造物主"——无论字节码从哪来（本地文件、网络、动态生成），最终都得调它。
//    自定义类加载器、Tomcat 加载 JSP、Spring/CGLIB 生成动态代理类时都会调它。
protected final Class<?> defineClass(String name, byte[] b, int off, int len)
```

**三者关系**：`loadClass()` 负责委派流程（先问父亲），委派失败后调 `findClass()` 自己找字节码，找到后调 `defineClass()` 把字节码变成 Class 对象。所以**子类重写 `findClass` 就能自定义加载路径而不打破双亲委派**。

### 双亲委派机制

**核心目的：安全（防止篡改核心类库，如伪造 `java.lang.String`）+ 唯一（避免同一个类被不同加载器重复加载）**

**流程（先问爸爸，爸爸不行再自己找）：**

1. 当前类引用其他类，触发类加载；
2. 获取当前类的 ClassLoader，调用 `loadClass()`。该方法先通过组合方式（`private final ClassLoader parent;`）找到父加载器，递归调用父加载器的 `loadClass()`，一直往上委派，直到 `parent == null`（代表到了启动类加载器），调用 native 方法尝试用 Bootstrap 加载；
3. 启动类加载器加载不到，返回给扩展类加载器尝试；扩展类加载器也不行，返回给应用程序类加载器；应用程序类加载器也不行，返回给自定义类加载器，最终调用 `findClass()` 自己找。**全链路都找不到就抛 `ClassNotFoundException`**。

<aside> ⚠️

**为什么自定义类加载器一般把父类设为 AppClassLoader？**因为类加载有可见性规则：子加载器能看到父加载器已经加载的类（因为委派时会先问父亲，父亲加载过的类子类自然能引用）。如果自定义类加载器的 parent 不是 AppClassLoader，那它加载的业务类将无法引用 classpath 下的第三方 jar 包（如 Spring、Dubbo 等），因为这些 jar 是 AppClassLoader 加载的。

</aside>

**安全门 `preDefineClass`**：即使你写了一个自定义类加载器，也不可能加载以 `java.` 开头的类。JVM 在 `defineClass()` 内部调用 `preDefineClass()` 做强制检查——任何加载器尝试定义 `java.*` 包下的类，直接抛 `SecurityException`。这是 JVM 层面的硬性保障，与双亲委派无关：双亲委派是软性约定（可以重写 `loadClass` 绕过），而 `preDefineClass` 是底线。

### 命名空间与类的可见性（父看不见子，子能见父）

**为什么父加载器看不到子加载器加载的类？（因为类加载+类全限定类名为唯一，父加载器获取不到子加载器）**

这不是双亲委派决定的，而是由**类加载器的命名空间机制**决定的：

- 每个类加载器有自己的命名空间，它能看到的类 = 自己加载的 + 父加载器加载的
- 子加载器知道父亲是谁（持有 `parent` 引用），加载前会先委派给父亲，所以父亲加载过的类子类自然能看到
- 父加载器不持有任何子类加载器的引用，根本不知道有多少个子加载器，也无法调用子加载器的 `findClass()`，所以看不到子类加载的类

**如果同一个类被两个不同类加载器分别加载了，会出现什么情况？**

JVM 会认为它们是**两个完全不同的类**（因为类的唯一标识 = 全限定名 + ClassLoader）。后果：

- 两者之间不能强转（`ClassCastException`）
- `instanceof` 返回 `false`
- 静态变量各自独立，互不影响
- 这正是 Tomcat 利用的特性——让两个 Web 应用加载同名但不同版本的类，互不干扰

### 破坏双亲委派

破坏双亲委派的本质就是**重写 `loadClass()` 方法**，改变“先问父亲”的顺序。

**Tomcat 的做法（本地优先）：**

一个 Tomcat 部署了多个 Web 应用，每个应用的 `WEB-INF/lib` 下可能有相同类名但不同版本的 jar 包。如果走标准双亲委派，所有应用会共用 AppClassLoader 加载的同一个版本，版本冲突无法解决。

Tomcat 的解决方案：每个 Web 应用分配一个独立的 `WebAppClassLoader`，它重写了 `loadClass()`，改为**先从自己的 `WEB-INF/classes` 和 `WEB-INF/lib` 找，找不到才委派给父类**。这样两个应用就能加载同名但不同版本的类。

**打破了还能找到父类的类吗？**

能。因为 Tomcat 只是改了加载顺序（本地优先），不是断绝了和父类的联系。WebAppClassLoader 的兆底逻辑依然是委派给父类加载器。比如 `java.lang.String` 这些核心类，WebAppClassLoader 本地肯定找不到，最终还是会由 Bootstrap 加载。

```java
// Tomcat WebAppClassLoader 的 loadClass 伪逻辑
protected Class<?> loadClass(String name, boolean resolve) {
    // 1. 检查是否已加载过
    Class<?> clazz = findLoadedClass(name);
    if (clazz != null) return clazz;
    
    // 2. java.* 等核心包：必须走双亲委派（不能本地优先，否则有安全问题）
    if (name.startsWith("java.") || name.startsWith("javax.servlet.")) {
        return super.loadClass(name, resolve);
    }
    
    // 3. 本地优先：先从 WEB-INF/classes 和 WEB-INF/lib 找
    try {
        clazz = findClass(name);
        if (clazz != null) return clazz;
    } catch (ClassNotFoundException e) {}
    
    // 4. 本地找不到，兆底委派给父类
    return super.loadClass(name, resolve);
}
```

### 线程上下文类加载器（TCCL）

**痛点**：`Class.getClassLoader()` 返回的是加载这个类的类加载器。如果 A 类是被 AppClassLoader 加载的，A 类里引用的 B 类默认也由 AppClassLoader 加载——这是 JVM 的规则。但有些场景下，**处于高层的父类加载器（Bootstrap/Extension）加载的代码，需要去加载低层子类加载器才能看到的实现类**，按照双亲委派是做不到的（父看不见子）。

**TCCL 就是为了解决这个问题的“逻辑后门”：**

- `Thread.currentThread().getContextClassLoader()`：获取当前线程绑定的类加载器（**“我现在为谁干活”**，动态绑定，可以随时通过 `setContextClassLoader()` 切换）
- `Class.getClassLoader()`：获取加载这个类的类加载器（**“我是谁”**，出身决定，无法改变）

**核心用途**：让父类加载器加载的代码（如 JDBC `DriverManager`、Spring 核心框架），通过 TCCL 这个“后门”，借用子类加载器去加载业务代码里的实现类。

```java
// JDBC 驱动加载的典型场景：
// DriverManager 由 Bootstrap 加载，但具体的 MySQL 驱动在 classpath 下，Bootstrap 看不到。
// 解决：DriverManager 内部通过 TCCL 拿到 AppClassLoader，用它来加载 MySQL 驱动。

// 实战：如何接管应用的类加载
ClassLoader myLoader = new MyClassLoader("/custom/path");
Thread.currentThread().setContextClassLoader(myLoader);  // 设置 TCCL
// 之后该线程内所有通过 TCCL 加载的类，都走 myLoader
Class<?> clazz = Thread.currentThread().getContextClassLoader().loadClass("com.example.MyService");
```

### Spring 怎么利用 TCCL 做隔离？

Spring 框架不写死类加载器，而是优先获取 TCCL。Tomcat 在运行 App1 的请求时，会把当前线程的 TCCL 设为 App1 的 WebAppClassLoader；运行 App2 时设为 App2 的 WebAppClassLoader。Spring 通过 TCCL 获取到对应应用的类加载器，就能只看到当前应用的 Bean 定义和类，不会搞乱多个应用之间的隔离。

这也解释了为什么 Tomcat 部署多个 Spring 应用不会互相干扰——**Tomcat 管隔离（WebAppClassLoader），Spring 通过 TCCL 顺势而为**。

## SPI（Service Provider Interface）和SQLDriver和Spring&DubboSPI

### **SPI 是什么？**

SPI 是 Java 提供的一种服务发现机制：**接口定义在父类加载器（如 `Bootstrap`），具体实现在子类加载器（如 `AppClassLoader` 的 `classpath` 下）**。运行时通过 `ServiceLoader` 动态发现并加载实现类。如`slf4j`日志、`Spring`、`Dubbo`等都使用了该技术

### **为什么 SPI 牵扯到双亲委派？**

以 JDBC 为例：`java.sql.Driver` 接口定义在 `rt.jar`（由 Bootstrap 加载），但具体的驱动实现（如 `com.mysql.cj.jdbc.Driver`）在 classpath 下（由 AppClassLoader 加载）。按照双亲委派，Bootstrap 看不到 AppClassLoader 加载的类，**父类代码无法直接加载子类的实现，因为在没有SPI的时候需要手动`Class.forName(””)`来加载类，但这种方案是硬编码，每次切换实现类需要改代码，而SPI只需要切换依赖即可切换实现类**。

### **SPI 怎么解决的？**

`ServiceLoader` 内部通过 TCCL 来加载实现类：

```java
// ServiceLoader.load() 源码简化
public static <S> ServiceLoader<S> load(Class<S> service) {
    ClassLoader cl = Thread.currentThread().getContextClassLoader(); // 拿 TCCL
    return new ServiceLoader<>(service, cl);  // 用 TCCL 去加载 META-INF/services/ 下声明的实现类
}
```

### **完整链条（以 JDBC 为例）：**

1. 驱动 jar 包的 `META-INF/services/java.sql.Driver` 文件里写明实现类全限定名（如 `com.mysql.cj.jdbc.Driver`）
2. `DriverManager`（Bootstrap 加载）调用 `ServiceLoader.load(Driver.class)`
3. `ServiceLoader` 通过 TCCL（此时是 AppClassLoader）去读取 `META-INF/services/` 并加载实现类
4. 驱动被成功加载，父类代码成功调用了子类实现

**一句话总结**：SPI 就是“接口在父，实现在子”，通过 TCCL 打通父子类加载器的可见性壁垒。这不是打破双亲委派，而是通过 TCCL 这个后门让父类“借用”子类加载器的能力。

### Spring&Dubbo拓展SPI

Dubbo支持按需加载，多线程安全，key-value获取实现，支持排序、条件加载、自动激活等。支持依赖注入，支持AOP，协议、负载均衡、注册中心等，大量使用了DubboSPI。可以说Dubbo中绝大部分组件都依赖SPI。

```java
@SPI("random") // 默认实现为 random
public interface LoadBalance {
    String select(List<Invoker> invokers);
}
// META-INF/dubbo/接口全类名
random=com.xxx.RandomLoadBalance
roundrobin=com.xxx.RoundRobinLoadBalance
// 获取扩展加载器
ExtensionLoader<LoadBalance> loader = ExtensionLoader.getExtensionLoader(LoadBalance.class);

// 按 name 获取
LoadBalance lb = loader.getExtension("roundrobin");

// 获取默认实现
LoadBalance defaultLb = loader.getDefaultExtension();
```

Spring，不支持按需加载

```java
// spring.factories
com.youlong.spi.ITestService =com.youlong.spi.impl.TestServiceImpl1,com.youlong.spi.impl.TestServiceImpl2
List<ITestService> testServices = SpringFactoriesLoader.loadFactories(ITestService.class, Thread.currentThread().getContextClassLoader())
testServices.forEach(ITestService::doTest);
```

## 序列化和反序列化

<aside> 💡

1. **本质：** 所有跨网络、存硬盘的数据，底层一定发生了“广义序列化”（转成了二进制）。
2. **现代方案：** 大多数时候我们都在用 **JSON** 或 **JDBC协议**，它们属于提取数据再转二进制，**不需要**实现 Serializable 接口。
3. **何时动手：** 只有当你用到 **Dubbo (RPC)**、**原生 Spring Cache**、或者**往 Redis 里直接存对象**时，它们要求进行严格的**对象级克隆**。这时候，你必须老老实实地：
    - 加上 implements Serializable（给框架授权）
    - 加上 serialVersionUID = 1L（防止加字段时报错，权限定类名+serialVersionUID唯一，可能会出现反序列化的时候字段类型变动导致Exception）
    - 把不该传的敏感字段加上 transient（保护隐私或防止报错，对于JSON序列化需要JsonIgnore注解）
4. 不同序列化的方式
    1. JSON序列化是根据@JsonIgnore提取出需要序列化的key-value，只保存字段和属性的对应关系，不保存Class信息；
    2. JDBC序列化，是把类里面的name的值提取出来组装为字符串，转为二进制发给SQL服务器，不仅丢失Class信息，还丢失了字段的信息；
    3. Java序列化（ObjectInputStream），强制实现Serializable，保存了除transient声明的字段信息和值，以及Class信息，保证反序列化后的Java对象和序列化前的Java对象是同一类型，不支持跨语言，性能差，存在风险。 </aside>

```java
class Model implements Serializable {
	private static final long serialVersionUID = -4308392467495586379L;
	private String uname;
	private transient String password;
}
```