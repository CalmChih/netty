# Common 模块 - 通用工具库

[根目录](../CLAUDE.md) > **common**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供 Netty 全局通用工具和基础设施，包括：
- **并发工具**：EventExecutor、EventLoop、Future、Promise
- **引用计数**：ReferenceCounted、资源泄漏检测
- **FastThreadLocal**：高性能线程本地存储
- **工具类**：HashedWheelTimer、网络工具、Charset 处理

---

## 入口与启动

**核心包结构**：

- `io.netty.util` - 通用工具类
- `io.netty.util.concurrent` - 并发执行器
- `io.netty.util.internal` - 内部实现

---

## 对外接口

### 并发工具

```java
// EventExecutor - 事件执行器
EventExecutor execute(Runnable task)
Future<?> submit(Runnable task)
<V> Future<V> submit(Callable<V> task)
boolean inEventLoop()

// EventExecutorGroup - 执行器组
EventExecutor next()
Future<?> shutdownGracefully()
boolean isShuttingDown()

// Future - 异步结果
Future<V> addListener(GenericFutureListener<? extends Future<? super V>> listener)
Future<V> removeListener(GenericFutureListener<? extends Future<? super V>> listener)
V getNow()
boolean isSuccess()
Throwable cause()
```

### 引用计数

```java
// ReferenceCounted - 引用计数接口
ReferenceCounted retain()
ReferenceCounted retain(int increment)
ReferenceCounted release()
ReferenceCounted release(int decrement)
int refCnt()
```

### FastThreadLocal

```java
// FastThreadLocal - 高性能线程本地变量
FastThreadLocal<T> initialValue(Supplier<? extends T> supplier)
T get()
void set(T value)
void remove()
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-common</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖项

- **无外部依赖**（纯 JDK）

### 系统属性

- `-Dio.netty.eventLoopThreads` - EventLoop 线程数（默认 CPU * 2）
- `-Dio.netty.leakDetection.level` - 资源泄漏检测级别
- `-Dio.netty.threadLocalMap.stringBuilder.initialSize` - StringBuilder 初始大小
- `-Dio.netty.threadLocalMap.stringBuilder.maxSize` - StringBuilder 最大大小
- `-Dio.netty.preferDirect` - 偏好使用 DirectByteBuf

---

## 数据模型

### EventExecutor 继承层次

```
EventExecutorGroup (接口)
├── EventExecutor (接口)
│   ├── OrderedEventExecutor (接口)
│   │   └── EventLoop (接口，在 transport 模块)
│   └── AbstractEventExecutor (抽象类)
│       └── SingleThreadEventExecutor (抽象类)
│           └── ...
│
└── AbstractEventExecutorGroup (抽象类)
    └── MultithreadEventExecutorGroup (抽象类)
        ├── DefaultEventExecutorGroup
        └── ...
```

### Future 继承层次

```
Future<V> (接口)
├── Promise<V> (接口，可写 Future)
├── ScheduledFuture<V> (接口，定时任务)
├── ProgressiveFuture<V> (接口，进度通知)
│
└── AbstractFuture<V> (抽象类)
    ├── CompleteFuture<V>
    │   ├── SucceededFuture<V>
    │   └── FailedFuture<V>
    └── DefaultPromise<V> (最常用实现)
```

### FastThreadLocal 实现

```
FastThreadLocal<T>
├── InternalThreadLocalMap (线程本地存储)
│   ├── indexedVariables (Object[])
│   └── futureListenerStackDepth
└── ObjectCleaner (清理器)
```

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/util/
├── concurrent/
│   ├── DefaultPromiseTest.java        # Promise 测试
│   ├── EventExecutorTest.java         # EventExecutor 测试
│   ├── FastThreadLocalTest.java       # FastThreadLocal 测试
│   └── SingleThreadEventExecutorTest.java
├── NetUtilTest.java                    # 网络工具测试
├── ResourceLeakDetectorTest.java       # 资源泄漏检测测试
├── HashedWheelTimerTest.java           # 时间轮测试
└── ...
```

### 测试类别

- **并发测试**：多线程安全性测试
- **性能测试**：FastThreadLocal vs ThreadLocal 性能对比
- **泄漏检测测试**：验证 ResourceLeakDetector 正确性
- **定时器测试**：HashedWheelTimer 精度和性能

---

## 常见问题 (FAQ)

### Q1: FastThreadLocal 与 ThreadLocal 的区别？

A: `FastThreadLocal` 优势：
- 使用数组存储而非 HashMap，访问更快
- 避免 ThreadLocal 的哈希冲突
- 自动清理，避免内存泄漏
- 需要 `FastThreadLocalThread` 支持

### Q2: EventExecutor 与线程池的区别？

A: `EventExecutor` 特点：
- 保证任务串行执行（单个 EventExecutor 内）
- 支持事件循环模型
- 提供更丰富的 Future API
- 可检测是否在 EventLoop 线程中执行

### Q3: 如何使用资源泄漏检测？

A:
```java
// 设置检测级别（paranoid 最严格）
ResourceLeakDetector.setLevel(ResourceLeakDetector.Level.PARANOID);

// 创建泄漏检测对象
ResourceLeakDetector<MyObject> leakDetector =
    new ResourceLeakDetector<>(MyObject.class);
```

### Q4: HashedWheelTimer 的用途？

A:
- 轻量级定时任务调度
- 适合大量短期定时任务
- 时间复杂度 O(1)，插入删除高效
- 不适合高精度定时（精度受 tick 影响）

---

## 相关文件清单

### 并发工具

```
src/main/java/io/netty/util/concurrent/
├── EventExecutor.java                 # 事件执行器接口
├── EventExecutorGroup.java            # 执行器组接口
├── EventExecutorChooserFactory.java   # EventExecutor 选择器
├── OrderedEventExecutor.java          # 有序执行器接口
├── Future.java                        # Future 接口
├── Promise.java                       # Promise 接口（可写）
├── ProgressiveFuture.java             # 进度 Future 接口
├── ScheduledFuture.java               # 定时 Future 接口
├── GenericFutureListener.java         # 通用监听器
├── FutureListener.java                # Future 监听器
├── DefaultEventExecutor.java          # 默认 EventExecutor
├── DefaultEventExecutorGroup.java     # 默认 EventExecutorGroup
├── DefaultPromise.java                # 默认 Promise 实现
├── SingleThreadEventExecutor.java     # 单线程执行器
├── MultithreadEventExecutorGroup.java # 多线程执行器组
├── FastThreadLocal.java               # 快速线程本地变量
├── FastThreadLocalThread.java         # FastThreadLocal 线程
├── RejectedExecutionHandlers.java     # 拒绝策略
└── ...
```

### 引用计数与泄漏检测

```
src/main/java/io/netty/util/
├── ReferenceCounted.java              # 引用计数接口
├── AbstractReferenceCounted.java      # 引用计数基类
├── ReferenceCountUtil.java            # 引用计数工具
├── ResourceLeakDetector.java          # 资源泄漏检测器
├── ResourceLeakDetectorFactory.java   # 检测器工厂
├── ResourceLeakTracker.java           # 泄漏追踪器
├── ResourceLeakException.java         # 泄漏异常
└── ResourceLeakHint.java              # 泄漏提示
```

### 其他工具

```
src/main/java/io/netty/util/
├── HashedWheelTimer.java              # 时间轮定时器
├── NetUtil.java                       # 网络工具类
├── CharsetUtil.java                   # 字符集工具
├── AsciiString.java                   # ASCII 字符串
├── AttributeKey.java                  # 属性键
├── AttributeMap.java                  # 属性映射
├── Constant.java                      # 常量接口
├── ConstantPool.java                  # 常量池
├── Version.java                       # 版本信息
└── internal/
    ├── ObjectUtil.java                # 对象工具
    ├── PlatformDependent.java         # 平台依赖
    ├── InternalThreadLocalMap.java    # 内部线程本地映射
    └── ...
```

---

## 下一步建议

- 查看 `DefaultPromise` 了解 Promise/Future 实现
- 阅读 `FastThreadLocal` 了解高性能线程本地存储
- 查看 `HashedWheelTimer` 了解时间轮算法
- 阅读 `ResourceLeakDetector` 了解资源泄漏检测机制
