# SpringApplication.Startup：启动耗时测量抽象

## 概述

SpringApplication.Startup 是一个启动时间测量抽象。它把“本次启动从何时算起”这个问题延迟到子类回答，从而让同一个 run() 方法在普通 JVM 启动和 CRaC 恢复两种场景下，都能打印出对用户有意义的耗时。

- StandardStartup：标准实现
- CoordinatedRestoreAtCheckpointStartup：协调恢复检查点的实现

## 在 run() 中的使用位置

```java
// run() 早期
Startup startup = Startup.create();
if (this.logStartupInfo) {
    new StartupInfoLogger(this.mainApplicationClass).logStarting(getApplicationLog(), startup);
}

// ... 启动各阶段 ...

// ready 之前
Duration timeTakenToStartup = logStartupInfo(startup);

private Duration logStartupInfo(Startup startup) {
    Duration timeTakenToStartup = startup.started();
    if (this.logStartupInfo) {
        new StartupInfoLogger(this.mainApplicationClass)
                .logStarted(getApplicationLog(), timeTakenToStartup);
    }
    return timeTakenToStartup;
}
```


Startup统计的日志最终会使用StartupInfoLogger进行日志输出

```text
Started HelloSpringApplication in 1.914 seconds (process running for 2.345)
```