# Spring Boot 4.2.0 启动流程


## `SpringApplication` 构造阶段

调用 `SpringApplication.run(MyApp.class, args)` 时，首先实例化 `SpringApplication`，完成前置推断与加载。

### 1. 推断 Web 应用类型

- **类**：`SpringApplication`
- **方法**：构造方法内调用 `WebApplicationType` 相关推断逻辑
- **说明**：根据类路径判断应用类型为：
  - `SERVLET`：传统 Servlet Web 应用
  - `REACTIVE`：响应式 Web 应用
  - `NONE`：非 Web 应用

> Spring Boot 4.x 模块化后，Web 类型推断由各模块注册的 `Deducer` 策略共同参与。

### 2. 加载 SPI 扩展组件

- **类**：`SpringApplication`
- **方法**：`getSpringFactoriesInstances()`
- **说明**：通过 `SpringFactoriesLoader` 扫描并实例化：
  - `ApplicationContextInitializer`
  - `ApplicationListener`

### 3. 推断主配置类

- **类**：`SpringApplication`
- **方法**：`deduceMainApplicationClass()`
- **说明**：通过调用栈分析找到包含 `main` 方法的类，作为主配置类和组件扫描入口。

---

## `run()` 方法执行阶段

构造完成后，调用 `SpringApplication#run(String... args)`。

### 1. 启动计时与启动事件

- **类**：`SpringApplication`
- **方法**：`run()`
- **说明**：
  - 创建并启动 `StopWatch` 统计启动耗时
  - 通过 `SpringApplicationRunListeners` 发布 `ApplicationStartingEvent`

### 2. 准备运行环境

- **类**：`SpringApplication`
- **方法**：`prepareEnvironment()`
- **说明**：
  - 创建 `ConfigurableEnvironment`
  - 加载 `application.properties` / `application.yml`、系统属性、环境变量等
  - 发布 `ApplicationEnvironmentPreparedEvent`

### 3. 创建应用上下文

- **类**：`SpringApplication`
- **方法**：`createApplicationContext()`
- **说明**：根据 Web 应用类型创建对应 `ApplicationContext`。例如 Servlet 应用通常创建 `AnnotationConfigServletWebServerApplicationContext`。

### 4. 准备上下文

- **类**：`SpringApplication`
- **方法**：`prepareContext()`
- **说明**：
  - 将 `Environment` 设置到上下文中
  - 执行所有 `ApplicationContextInitializer#initialize()`
  - 注册主配置类 Bean 定义
  - 发布 `ApplicationContextInitializedEvent` 和 `ApplicationPreparedEvent`

### 5. 刷新上下文

- **类**：`SpringApplication`
- **方法**：`refreshContext()`
- **最终调用**：`AbstractApplicationContext#refresh()`
- **说明**：Spring IoC 容器初始化核心阶段，包括：
  - `BeanFactory` 后置处理
  - Bean 实例化与依赖注入
  - 自动配置类解析与条件化装配
  - Web 应用内嵌 Web 服务器创建与启动（如 Tomcat）

### 6. 执行 Runner 与发布就绪事件

- **类**：`SpringApplication`
- **方法**：`callRunners()` 及 `run()` 末尾
- **说明**：
  - 发布 `ApplicationStartedEvent`
  - 查找并执行所有 `ApplicationRunner` 和 `CommandLineRunner` Bean 的 `run()` 方法
  - 发布 `ApplicationReadyEvent`，表示应用已完全就绪
