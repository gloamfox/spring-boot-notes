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

### 3.5 典型应用场景

`load()` 在 Spring 内部，尤其是 Spring Boot 启动早期，扮演着关键角色。它常用于加载那些本身不需要复杂依赖注入的扩展点，例如：

- `ApplicationContextInitializer`
- `ApplicationListener`
- `EnvironmentPostProcessor`
- `BootstrapRegistryInitializer`

这些组件的设计初衷就是在容器完全就绪之前被调用，因此通过反射直接实例化符合其生命周期定位。

---

## 4. 总结

- `forDefaultResourceLocation()` 负责定位默认的 `META-INF/spring.factories` 并创建加载器实例。
- `loadFactoryNames()` 只读取实现类全限定名，不进行实例化。
- `load()` 在获取类名列表后，通过反射实例化并排序，但实例化过程脱离 Spring 容器管控。

