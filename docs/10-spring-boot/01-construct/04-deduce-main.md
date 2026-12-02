
## 概述

Spring Boot 在启动时尝试推断主应用类：从当前调用栈中查找第一个满足 `public static void main(String[])` 签名的方法所在的类。具体来说，`findMainClass()` 会过滤方法名为 `main` 且方法类型为 `void(String[])` 的栈帧；如果找不到，则返回 `null`。

具体调用链路如下:

```text
SpringApplication/
└── deduceMainApplicationClass/
    └── StackWalker.getInstance.walk()/
        └── findMainClass()
```

## 为什么需要 `deduceMainApplicationClass`？

`deduceMainApplicationClass()` 要推断的是真正的入口类（mainApplicationClass），而 SpringApplication 构造器收到的 primarySources 是配置源。Spring 将这两个概念严格分开了。

main 方法里通常写 `SpringApplication.run(MyApplication.class, args)`，这时 primarySources 恰好是 MyApplication。但这只是一种最常见的约定，并不是强制规则。


| | **`primarySources`（你传入的）** | **`mainApplicationClass`（推断出的）** |
| :--- | :--- | :--- |
| **语义** | 告诉 Spring **“加载哪些配置”** | 标记 **“谁触发了 JVM 启动”** |
| **要求** | 可以是 `@Configuration` 类、XML 资源，甚至普通组件类 | 必须包含 `public static void main(String[])` |
| **用途** | 作为 Bean 定义的来源 | 日志记录、Banner 打印、**推导默认组件扫描根路径** |


## `primarySources` 不含 `main` 类的典型场景

Spring Boot 作为一个通用框架，必须支持以下这些完全合法、但并不把 `main` 类传给 `run()` 的用法：

1. **传入多个配置类**：`SpringApplication.run(ConfigA.class, ConfigB.class, args)`。这时 `primarySources` 里完全没有 `main` 类。
2. **单元测试**：`@SpringBootTest` 启动的上下文，传入的通常是测试专用的配置类，而不是业务的 `main` 类。
3. **多模块项目**：业务模块的 `main` 方法可能只是委托给公共启动组件，传给 `run()` 的是当前模块的配置集合，而非 `main` 类本身。


## 设计取舍：用独立推断换取解耦

`deduceMainApplicationClass()` 的存在，体现的是一种**解耦**的设计选择：

> **“你告诉我加载什么（`primarySources`），我自己去弄清楚谁启动了我（`mainApplicationClass`）。”**
