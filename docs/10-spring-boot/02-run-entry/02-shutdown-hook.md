
## 概述

SpringApplicationShutdownHook 是 Spring Boot 应用优雅关闭的总调度器。它通过一个全局单例，统一管理所有待关闭的上下文和处理器，并在 JVM 退出时，按“先关闭 Spring 上下文，再执行额外处理器”的顺序，安全地触发整个应用的销毁流程。

这个类是 SpringApplication 的静态成员，全 JVM 共享一个实例。它实现 Runnable 接口，其 run() 方法就是 JVM 关闭时被调用的入口。但它本身不直接执行销毁，而是作为一个调度器，协调内部管理的各个组件有序关闭。

## 内部状态管理

这个协调器内部维护了几组关键状态，用于跟踪需要关闭的资源：

- contexts：一个 Set<ApplicationContext>，存放所有已注册、等待关闭的 Spring 上下文。
- shutdownHandlers：一个存放额外关闭逻辑（ShutdownHandler）的集合，用于扩展关闭行为。
- closedContexts：记录已经关闭的上下文，用于避免重复关闭。
- 控制开关：在 4.x 版本中，包含 shutdownHookAdditionEnabled（授权开关）和 shutdownHookAdded（原子注册状态），共同控制 JVM 钩子的注册时机。

## 关闭流程：run() 方法做了什么

当 JVM 触发关闭时，run() 方法的核心逻辑是按顺序、安全地清理资源：

1. 关闭 Spring 上下文：遍历 contexts 集合，对每个上下文调用 doClose()。这会触发该上下文内所有 Bean 的销毁逻辑（@PreDestroy、DisposableBean 等）。
2. 执行额外的关闭处理器：在上下文关闭后，执行 shutdownHandlers 中注册的额外逻辑。有开发者确认，服务器相关的钩子会存储在独立的 contexts map 中，并在通过 getShutdownHandlers().add() 添加的钩子之前执行。
3. 协调关闭的完成：通过内部的 CountDownLatch 等机制，确保 run() 方法能在所有必要的清理工作完成后才返回，避免 JVM 过早退出导致清理不完整。

## 与 SpringApplication 的协作：注册与授权分离

- `enableShutdownHookAddition()`

在 run() 早期调用，只负责**打开授权开关**（shutdownHookAdditionEnabled = true），表示“这个 JVM 允许 Spring 注册关闭钩子”，但并不立即注册。

- `registerApplicationContext(context)`

在 `refreshContext` 阶段调用。它会将上下文加入 contexts 集合，并尝试注册 JVM 钩子（调用 `addRuntimeShutdownHookIfNecessary()`）。只有授权开关是打开的，并且通过原子操作确认尚未注册时，才会真正执行 `Runtime.addShutdownHook()`。

这种分离设计的好处是，如果启动失败或用户禁用了钩子（register-shutdown-hook=false），授权开关就不会打开，从而避免向 JVM 注册一个不必要的钩子。同时，如果用户在启动后动态添加 ShutdownHandler，Handlers.add() 也会检查这个授权开关，在允许的情况下“补上”钩子注册，提供了灵活性。
