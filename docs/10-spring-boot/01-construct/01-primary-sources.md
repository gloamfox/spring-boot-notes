在 Spring Boot 中，primarySources 是 SpringApplication 的核心构造参数，它代表了驱动整个应用启动和配置的“主要资源”集合，是 Spring 容器进行自动配置和 Bean 加载的起点。

## 核心定位：主要配置来源

最常见的情况下，primarySources 就是那个带有 @SpringBootApplication 注解的主启动类，但它的设计范畴更广。它不强制要求包含 main 方法，其本质是Spring Boot 应用上下文的 Configuration Class（配置类）或资源集合。

可以完全传入一个纯粹的 @Configuration 类，只要它带有 @EnableAutoConfiguration 等必要注解，Spring Boot 也能据此正常启动。

## 它的主要作用是什么？

primarySources 会被 SpringApplication 用来完成一系列初始化工作，主要包括：

1. 定义应用的核心配置源

这些源是 Spring 容器加载 Bean 定义、执行自动配置的起点。Spring Boot 会基于这些类来分析应用类型（如 Servlet 或 Reactive）并加载相应的配置。

2. 存储与去重

传入的源会被存入一个 LinkedHashSet 中，这既能保持传入的顺序，又能自动去重，避免重复配置。

3. 驱动后续流程

在容器启动时，primarySources 会与其他源（sources）合并，共同作为 BeanDefinitionLoader 的输入，用于解析和注册所有的 Bean 定义。

## 常见使用场景

- **标准启动**
    
最常见的方式，直接传入 @SpringBootApplication 标注的主类。

```java
SpringApplication.run(MyApplication.class, args);
```

- **自定义配置类启动**

将 @EnableAutoConfiguration 等注解抽取到独立的配置类上，primarySources 传入这个配置类，而 main 方法所在的类可以不包含任何 Spring 注解

- **单元测试**

Spring Boot 测试框架的 SpringBootContextLoader 在构建测试上下文时，会将测试专用的配置类（通过 @SpringBootTest(classes = ...) 或 @ContextConfiguration(classes = ...) 指定）添加到 primarySources 中。

源码中可以看到这样的调用：application.addPrimarySources(Arrays.asList(configClasses))。

同时，测试中指定的资源位置（如 XML 文件）则会被添加到 sources 集合：application.getSources().addAll(Arrays.asList(configLocations))。


## 总结

primarySources 的职责就是纯粹地承载测试所需的 Bean 定义和配置，与程序入口完全解耦。这也解释了为什么 mainApplicationClass 需要独立推断——因为在测试中，primarySources 里根本没有 main 类，如果强行把第一个配置类当作 main 类，会导致基于其包的组件扫描根路径出错。