# Spring 工厂加载：SpringFactoriesLoader 解析

## 1. 概述

`SpringFactoriesLoader` 负责读取 `META-INF/spring.factories` 配置文件，加载指定接口的扩展实现。

它有两个核心动作：

- `forDefaultResourceLocation()`：创建加载器实例，并定位默认配置文件。
- `load()` / `loadFactoryNames()`：执行加载。前者会反射实例化实现类，后者只返回实现类全限定名。

调用链可以概括为：

```text
SpringFactoriesLoader/
└── forDefaultResourceLocation()/
    └── forDefaultResourceLocation(null)/
        └── forResourceLocation(FACTORIES_RESOURCE_LOCATION, classLoader)
```

其中：

```text
FACTORIES_RESOURCE_LOCATION = META-INF/spring.factories
```

很多地方会调用 `SpringFactoriesLoader.forDefaultResourceLocation()` 获取 Spring 工厂加载器，再链式调用 `load` 或 `loadFactoryNames`。

---

## 2. `forDefaultResourceLocation()`：获取默认资源位置的加载器

### 2.1 方法作用

- 创建并返回一个绑定到 META-INF/spring.factories 的 SpringFactoriesLoader。
- 无参版本等价于传入 null 类加载器。
- 很多地方通过它获取加载器，再链式调用 load 或 loadFactoryNames。


### 2.2 内部机制：缓存与类加载器


- 内部维护缓存 Map，以 resourceLocation、classLoader 等为键，缓存已解析的加载器实例。
- 相同资源位置 + 类加载器组合可复用实例，避免重复 I/O 和解析。
- ClassLoader 决定从哪个类路径查找 spring.factories。
- 传入 null 时，通常使用线程上下文类加载器或默认类加载器。


### 2.3 典型用法

```java
// 加载并实例化指定类型的工厂实现
List<Deducer> list = SpringFactoriesLoader
        .forDefaultResourceLocation()
        .load(Deducer.class);

// 仅加载实现类的全限定名
List<String> names = SpringFactoriesLoader
        .forDefaultResourceLocation(classLoader)
        .loadFactoryNames(MyService.class);
```


---

## 3. `load()`：读取、实例化并排序

### 3.1 核心作用

读取 spring.factories，找出指定接口的所有实现类，通过反射实例化，并按 @Order 等规则排序后返回对象列表。


### 3.2 执行流程

其逻辑可以清晰地分为以下步骤：

1. 参数校验与类加载器准备。
2. 获取实现类名列表，复用 `loadFactoryNames` 的逻辑。
3. 遍历类名，通过反射实例化实现类。
4. 按 `@Order` 等规则排序。

简化流程如下：

```text
load(factoryClass)
  → 准备 ClassLoader
  → loadFactoryNames(factoryClass)
  → 遍历类名反射实例化
  → 排序
  → 返回 List<T>
```

### 3.3 与 `loadFactoryNames` 的区别

| 方法 | 返回值 | 是否实例化 | 适用场景 |
| :--- | :--- | :--- | :--- |
| `loadFactoryNames` | `List<String>` | 否 | 只需类名，自行控制实例化过程 |
| `load` | `List<T>` | 是 | 直接使用实现类对象 |

`load` 方法在内部会复用 `loadFactoryNames` 的结果，因此 `loadFactoryNames` 可以看作 `load` 流程的“前半段”。

### 3.4 关键限制：绕过 Spring IoC 容器

`load()` 的实例化过程是直接通过反射调用实现类的构造器来完成的，完全绕过了 Spring IoC 容器的 Bean 生命周期管理。

这意味着，由 `load()` 创建出的对象：

- 不会经过 Spring 的依赖注入，`@Autowired`、`@Resource` 等不会生效。
- 不会触发 `BeanPostProcessor` 等后置处理器。
- 不会被 AOP 代理。

因此，如果实现类自身需要依赖 Spring 容器中的其他 Bean，直接使用 `load()` 获取的实例可能不可用。这种情况下，通常应结合 `loadFactoryNames` 拿到类名后，再通过 Spring 的 `ApplicationContext` 或 `BeanFactory` 获取真正的 Bean 实例。

---

## 4. 典型应用场景

`load()` 在 Spring 内部，尤其是 Spring Boot 启动早期，扮演着关键角色。它常用于加载那些本身不需要复杂依赖注入的扩展点，例如：

```java
this.bootstrapRegistryInitializers = new ArrayList<>(
                getSpringFactoriesInstances(BootstrapRegistryInitializer.class));
setInitializers((Collection) getSpringFactoriesInstances(ApplicationContextInitializer.class));
setListeners((Collection) getSpringFactoriesInstances(ApplicationListener.class));
```


SpringApplication实例化过程中：

`BootstrapRegistryInitializer`:
SpringBoot Web项目中没有子类

`ApplicationContextInitializer`:
- SharedMetadataReaderFactoryContextInitializer：统一缓存类元数据、减少 ASM 重复解析，优化启动性能
- ContextIdApplicationContextInitializer：给 ApplicationContext 设置唯一 ContextId
- ServerPortInfoApplicationContextInitializer：注册监听器，WebServer 启动后把实际监听端口写入 Environment
- ConfigurationWarningsApplicationContextInitializer：检查常见错误配置，输出警告日志
- ProtocolResolverApplicationContextInitializer：加载 SPI 中的 `ProtocolResolver`，注册到上下文 ResourceLoader，注册自定义资源协议解析器
- ConditionEvaluationReportLoggingListener：打印自动配置条件匹配报告，排查自动配置


`ApplicationListener`：
- EnvironmentPostProcessorApplicationListener：负责触发所有在spring.factories文件中注册的EnvironmentPostProcessor实现类，让它们有机会在Environment准备完成后、应用上下文创建前，对环境（Environment）进行修改或补充
- Ansi0utputApplicationListener：这个监听器负责控制控制台输出的颜色和样式。
- LoggingApplicationlistener：负责在应用启动的早期阶段配置和初始化日志系统。它会根据环境中的logging.config等属性来引导日志框架，如果没有自定义配置，则使用默认配置。它还会处理logging.level.*等属性来动态设置日志级别。
- BackgroundPreinitializingApplicationlistener：这个监听器是一个性能优化器，旨在利用启动时的空闲CPU时间。在后台线程中异步执行一些耗时的初始化任务，如验证器（Validator）和消息转换器（MessageConverters）的初始化，从而缩短应用启动的总耗时。
- ParentContextCloserApplicationListener：当一个子上下文（Child Context）的父上下文（Parent Context）被关闭时，这个监听器会确保子上下文也随之关闭，实现生命周期联动，防止资源泄漏。
- ClearCachesApplicationListener：在Spring应用上下文刷新完成后，清理Spring框架内部和类加载器在启动过程中使用的缓存，例如ReflectionUtils的反射缓存。这有助于减少内存占用，尤其是在动态加载大量类的场景下。
- FileEncodingApplicationListener：这个监听器用于强制执行一个可选的文件编码检查。默认不执行任何操作。但如果设置了spring.mandatory-file-encoding属性（例如UTF-8），它会检查JVM的系统属性file.encoding是否与之一致。如果不一致，它会直接终止应用启动，以防止因编码不一致导致的乱码问题。



---

## 5. 总结

- `forDefaultResourceLocation()` 负责定位默认的 `META-INF/spring.factories` 并创建加载器实例。
- `loadFactoryNames()` 只读取实现类全限定名，不进行实例化。
- `load()` 在获取类名列表后，通过反射实例化并排序，但实例化过程脱离 Spring 容器管控。

