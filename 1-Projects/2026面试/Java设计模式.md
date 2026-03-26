# 设计模式

## 常见易混淆模式对比：装饰者 vs 适配器 vs 代理

这三个模式在代码结构上惊人的相似：**都是 A 包含 B，A 实现某个接口，A 在方法里调用 B。** 面试中经常被要求对比它们的核心区别。

### 1. 核心意图与接口表现对比

- **适配器模式 (Adapter) —— 目标：兼容（转换插头）**
    - **接口表现：** **改变了接口**。包装的对象和对外提供的接口不一样。
    - **核心意图：** 我本身不想加新功能，我只是因为两边的接口不匹配，充当一个翻译官。
    - **代码特征：** 实现 `接口A`，内部持有 `类B`，方法里面做翻译调用。
    - **Java 应用：** `Arrays.asList()`、IO转换流 `InputStreamReader`、多线程 `Executors.callable(Runnable)`。
- **装饰者模式 (Decorator) —— 目标：增强（套外挂）**
    - **接口表现：** **不改变接口**。装饰者和被装饰者实现了完全相同的接口。
    - **核心意图：** 客户知道真实对象是谁，客户主动把真实对象传给装饰者，目的就是为了让真实对象的功能更强（如加缓存、加解密）。
    - **代码特征：** 实现 `接口A`，内部持有 `接口A`，**客户用构造函数把真实对象传进来**，方法前后加私货（支持无限套娃）。
    - **Java 应用：** Java IO 体系（如 `new BufferedInputStream(new FileInputStream(file))`）。
- **代理模式 (Proxy) —— 目标：控制（经纪人）**
    - **接口表现：** **不改变接口**。代理类和真实对象实现了完全相同的接口。
    - **核心意图：** 侧重点不在于增强业务功能，而在于**控制对原始对象的访问**（如权限校验、事务控制、懒加载）。
    - **代码特征：** 实现 `接口A`，内部持有 `接口A`，**代理类往往自己控制真实对象的生命周期（内部 new 出来）**，对客户端隐藏真实对象，在方法里做拦截/控制。
    - **Java 应用：** Spring AOP、RPC 远程调用、MyBatis Mapper 接口代理。

### 2. 核心区别一句话总结

- **适配器：** 兄弟，你的接口我用不了，我给你**套个壳转换**一下。
    
- **装饰者：** 兄弟，你的功能太弱了，我给你**套个壳加点装备**。
    
- **代理：** 兄弟，你太重要/太忙了，我不允许别人直接访问你，我给你**套个壳做拦截把关**。
    
    ## Java的静态代理和动态代理
    
    <aside> 💡
    
    代理模式旨在拓展目标对象的功能，如可以在目标对象方法调用前后执行某些额外逻辑，Spring的AOP就是基于代理模式实现的。
    
    </aside>
    
    ### 静态代理
    
    静态代理，目标类实现了接口或继承了父类，此时代理类也继承或实现父类，代理类内部创建一个变量为目标类的对象，在创建时，把目标类创建的对象赋值给代理类对象，使用代理类调用相关方法，代理类内部方法通过调用目标对象的对应方法实现代理，这种方式要求被代理类必须实现或继承父类，且如果目标类拓展了新方法，代理类也需要改动。
    
    ### 动态代理
    
    动态代理分为JDK动态代理和CGLIB动态代理，不需要针对某个目标类单独创建代理类，且不一定需要必须实现和目标类相同的接口（CGLIB），动态代理是在JVM运行时动态创建的代理类字节码。如相关的AOP或者RPC框架都涉及动态代理。
    
    - JDK动态代理：
        
        ```java
        // Proxy关键组件，用于生成代理类，代理类是动态生成的，类似于 public final class $Proxy0 extends Proxy implements Father{private InvocationHandler h; } 所以JDK动态代理必须要求代理类是实现了接口。
        Father father = (Father)Proxy.newProxyInstance(LockUpgradeDemo.class.getClassLoader(), new Class[]{Father.class}, new ProxyTarget(new Son()));
        
        father.say();
        
        // InvocationHandler 关键组件，用于具体实现代理类的方法细节，每次调用father的方法都会走到invoke（）
        // 注意，此ProxyTarget不仅可以代理Father，还可以代理其他实现了接口的类。可以采用一个工厂模式，来封装成成Proxy的细节。
        class ProxyTarget implements InvocationHandler {
        
        		// 目标对象，也就是创建Proxy的时候传入的new Son()
            private Object target;
        
            public ProxyTarget(Object target) {
                this.target = target;
            }
        
            @Override
            public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                method.invoke(target,args);
                return null;
            }
        }
        ```
        
    - CGLIB动态代理：不需要目标类实现接口，也**不需要手动创建一个目标类对象（对于Spring还是先通过IOC创建了目标类对象，然后把目标类对象传入Proxy来使用，相当于创建了目标类对象和代理类对象）**，基于ASM的字节码生成库，允许在运行时对字节码进行动态生成和修改，通过**继承（无法处理final类和final方法）**的方式实现代理，比如SpringAOP，若目标类有接口则通过JDK，否则通过CGLIB。
        
        ```java
        import net.sf.cglib.proxy.Enhancer;
        import net.sf.cglib.proxy.MethodInterceptor;
        import net.sf.cglib.proxy.MethodProxy;
        
        import java.lang.reflect.Method;
        
        public class Demo {
            public static void main(String[] args) {
        		    // 这里也可以封装为工厂模式
                Enhancer enhancer = new Enhancer();
                // 设置类加载器
                enhancer.setClassLoader(LockUpgradeDemo1.class.getClassLoader());
                // 设置被代理类
                enhancer.setSuperclass(Son.class);
                // 设置方法拦截器
                enhancer.setCallback(new ProxyTarget());
                Son o = (Son) enhancer.create();
                o.say();
            }
        }
        
        class ProxyTarget implements MethodInterceptor {
        		// proxy为代理对象，也就是生成的Son的子类对象，method是反射方法对象，args是反射参数列表，methodProxy为代理方法，提高效率。注意，这里没有target，因此使用方式会有区别
            @Override
            public Object intercept(Object proxy, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {
                methodProxy.invokeSuper(o, objects);
                System.out.println("代理");
                return null;
            }
        }
        
        class Son {
            public void say() {
                System.out.println("son say something");
            }
        }
        ```
        
    
    ## 装饰者模式
    
    <aside> 💡
    
    装饰者模式可以在不改变原对象的情况下拓展其功能。
    
    </aside>