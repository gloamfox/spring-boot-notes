# 推断 Web 应用类型

## 1. 调用链

`WebApplicationType.deduce()` 用于推断当前 Spring Boot 应用的 Web 应用类型。它在 `SpringApplication` 构造过程中被调用：

```text
SpringApplication()
└── WebApplicationType.deduce()
```

该方法的核心策略是：**优先通过 `Deducer` 扩展点推断类型；如果扩展点没有返回结果，再走兜底判断。**

## 2. 总体流程

整体流程可以概括为：

```mermaid
flowchart TD
    A["加载 WebApplicationType.Deducer 实现类"] --> B["循环调用 deduceWebApplicationType()"]
    B --> C{"任一实现返回非空类型?"}
    C -- 是 --> D["直接返回"]
    C -- 否 / 全部为空或未找到实现 --> E["进入兜底逻辑"]
    E --> F{"是否为 Servlet 项目?"}
    F -- 是 --> G["返回 SERVLET"]
    F -- 否 --> H["返回 NONE"]
```

## 3. 加载 `Deducer` 扩展点

`deduce()` 会通过：

```java
SpringFactoriesLoader.forDefaultResourceLocation().load(Deducer.class)
```

加载 `WebApplicationType.Deducer` 的实现类，然后循环调用每个实现类的 `deduceWebApplicationType()` 方法。

如果某个实现类返回了非空的应用类型，则直接返回该类型，不再继续判断。如果循环结束后没有任何实现类返回有效类型，或者根本没有找到实现类，则进入兜底逻辑。

这种设计使 Web 应用类型推断具备可插拔能力，后续可以通过 `Deducer` 扩展新的推断规则。

## 4. 兜底逻辑：判断是否为 Servlet 项目

兜底逻辑会判断当前应用是否为 Servlet 项目，主要检查 Servlet 相关指示类是否全部存在 ：

- `jakarta.servlet.Servlet`
- `org.springframework.web.context.ConfigurableWebApplicationContext`

如果判断为 Servlet 项目，则返回 `WebApplicationType.SERVLET`；否则返回 `WebApplicationType.NONE`。

