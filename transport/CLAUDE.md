# Transport 模块 - 传输层抽象

[根目录](../CLAUDE.md) > **transport**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供网络传输的核心抽象和实现，包括：
- **Channel 抽象**：统一的 I/O 操作接口
- **EventLoop 模型**：基于 Reactor 模式的事件循环
- **ChannelPipeline**：处理器责任链
- **Bootstrap**：客户端/服务端启动引导
- **各种传输实现**：NIO、epoll、kqueue、io_uring 等

---

## 入口与启动

### 核心接口

- `Channel` - 网络通道抽象
- `EventLoop` - 事件循环
- `EventLoopGroup` - 事件循环组
- `ChannelPipeline` - 处理器管道
- `ChannelHandler` - 处理器接口

### Bootstrap 类

```java
// 客户端启动
EventLoopGroup group = new NioEventLoopGroup();
try {
    Bootstrap b = new Bootstrap();
    b.group(group)
     .channel(NioSocketChannel.class)
     .handler(new MyInitializer());
    ChannelFuture f = b.connect(host, port).sync();
} finally {
    group.shutdownGracefully();
}

// 服务端启动
EventLoopGroup bossGroup = new NioEventLoopGroup(1);
EventLoopGroup workerGroup = new NioEventLoopGroup();
try {
    ServerBootstrap b = new ServerBootstrap();
    b.group(bossGroup, workerGroup)
     .channel(NioServerSocketChannel.class)
     .handler(new LoggingHandler(LogLevel.INFO))
     .childHandler(new MyInitializer());
    ChannelFuture f = b.bind(port).sync();
} finally {
    bossGroup.shutdownGracefully();
    workerGroup.shutdownGracefully();
}
```

---

## 对外接口

### Channel 核心方法

```java
// I/O 操作
ChannelFuture connect(SocketAddress remoteAddress)
ChannelFuture bind(SocketAddress localAddress)
ChannelFuture write(Object msg)
ChannelFuture writeAndFlush(Object msg, ChannelPromise promise)
ChannelFuture close(ChannelPromise promise)

// 状态查询
boolean isOpen()
boolean isRegistered()
boolean isActive()
ChannelConfig config()
ChannelPipeline pipeline()

// 属性操作
Attribute<T> attr(AttributeKey<T> key)
```

### ChannelPipeline 方法

```java
// 添加处理器
ChannelPipeline addFirst(String name, ChannelHandler handler)
ChannelPipeline addLast(String name, ChannelHandler handler)
ChannelPipeline addBefore(String baseName, String name, ChannelHandler handler)
ChannelPipeline addAfter(String baseName, String name, ChannelHandler handler)

// 移除处理器
ChannelPipeline remove(ChannelHandler handler)
ChannelHandler remove(String name)
ChannelPipeline replace(String oldName, String newName, ChannelHandler newHandler)

// 事件触发
ChannelPipeline fireChannelRead(Object msg)
ChannelPipeline fireChannelActive()
ChannelPipeline fireChannelInactive()
ChannelPipeline fireExceptionCaught(Throwable cause)
```

### EventLoop 方法

```java
// 任务执行
Future<?> submit(Runnable task)
<V> Future<V> submit(Callable<V> task)
void execute(Runnable task)

// 状态检查
boolean inEventLoop()
EventLoopGroup parent()
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具
- `netty-buffer` - 字节缓冲区
- `netty-resolver` - 地址解析

### 系统属性

- `-Dio.netty.transport.noNative` - 禁用原生传输
- `-Dio.netty.transport.epoll` - 启用 epoll（Linux）
- `-Dio.netty.transport.kqueue` - 启用 kqueue（macOS/BSD）
- `-Dio.netty.transport.ioUring` - 启用 io_uring（Linux 5.1+）
- `-Dio.netty.eventLoopThreads` - EventLoop 线程数
- `-Dio.netty.selectSpinCount` - select() 自旋次数
- `-Dio.netty.dispatcher.maxEventLoopExecutions` - 单次 EventLoop 最大执行任务数

### ChannelOption 常用配置

```java
// TCP 配置
ChannelOption.SO_BACKLOG           // 连接队列大小
ChannelOption.SO_KEEPALIVE         // 保活
ChannelOption.TCP_NODELAY          // 禁用 Nagle 算法
ChannelOption.SO_LINGER            // 关闭超时
ChannelOption.SO_RCVBUF            // 接收缓冲区大小
ChannelOption.SO_SNDBUF            // 发送缓冲区大小

// 通用配置
ChannelOption.CONNECT_TIMEOUT_MILLIS    // 连接超时
ChannelOption.WRITE_SPIN_COUNT         // 写自旋次数
ChannelOption.ALLOCATOR                 // ByteBuf 分配器
ChannelOption.RCVBUF_ALLOCATOR          // 接收缓冲区分配器
ChannelOption.AUTO_READ                 // 自动读取
```

---

## 数据模型

### Channel 状态机

```
                    +---------------------+
                    |     Unregistered    |
                    +---------------------+
                            |
                    channelRegistered
                            |
                    +---------------------+
                    |       Registered    |
                    +---------------------+
                            |
                     channelActive
                            |
                    +---------------------+
                    |        Active       |
                    +---------------------+
                            |
                 channelInactive / close
                            |
                    +---------------------+
                    |       Closed        |
                    +---------------------+
```

### ChannelPipeline 事件流向

```
入站事件 (Inbound)                  出站事件 (Outbound)
-------------------                 -------------------
HeadContext                          TailContext
    |                                    ^
    v                                    |
Handler1 (Inbound)                  Handler2 (Outbound)
    |                                    ^
    v                                    |
Handler2 (Inbound + Outbound)      Handler2 (Outbound)
    |                                    ^
    v                                    |
Handler3 (Outbound)                 Handler1 (Outbound)
    |                                    ^
    v                                    |
TailContext                          HeadContext
```

### EventLoop 线程模型

```
EventLoopGroup (bossGroup)     EventLoopGroup (workerGroup)
    |                                |
+---+---+                        +---+---+
| EL 1  |                        | EL 1  | <-- 处理多个 Channel
+---+---+                        +---+---+
    |                                |
    v                                v
  accept()                         read()/write()
    |                                |
    +---------->  Register  <--------+
                  |
                  v
            [Accepted Channel]
                  |
                  v
            (分配到 worker EL)
```

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/channel/
├── ChannelTest.java                  # Channel 测试基类
├── ChannelOutboundBufferTest.java    # 出站缓冲区测试
├── DefaultChannelPipelineTest.java   # Pipeline 测试
├── EventLoopTest.java                # EventLoop 测试
├── SingleThreadEventLoopTest.java    # 单线程 EventLoop 测试
├── oio/                              # OIO 传输测试
│   ├── OioEventLoopGroupTest.java
│   └── ...
├── nio/                              # NIO 传输测试
│   ├── NioEventLoopTest.java
│   ├── NioChannelTest.java
│   └── ...
└── embedded/                         # 嵌入式传输测试
    └── EmbeddedChannelTest.java
```

### 测试类别

- **传输测试**：NIO、OIO、Embedded 传输
- **Pipeline 测试**：处理器链行为验证
- **EventLoop 测试**：任务调度、线程安全
- **Channel 测试**：连接、读写、关闭流程
- **异常测试**：各种异常场景处理

---

## 常见问题 (FAQ)

### Q1: NioEventLoopGroup 与 EpollEventLoopGroup 的区别？

A:
- `NioEventLoopGroup`：基于 JDK NIO，跨平台
- `EpollEventLoopGroup`：基于 Linux epoll，性能更高（零拷贝、更少系统调用）

### Q2: bossGroup 与 workerGroup 的区别？

A:
- `bossGroup`：处理新连接接受（accept），通常 1 个线程
- `workerGroup`：处理已连接通道的 I/O 事件，通常 CPU * 2 个线程

### Q3: 什么时候使用 EmbeddedChannel？

A:
- 单元测试 ChannelHandler
- 不需要网络 I/O 的场景
- 快速原型验证

### Q4: ChannelHandlerContext 的作用？

A:
- 关联 ChannelHandler 与 ChannelPipeline
- 提供事件传递能力（fire* 方法）
- 存储处理器状态
- 提供通道访问

### Q5: 如何处理 ByteBuf 的内存释放？

A:
- 入站消息：由处理器负责 `ReferenceCountUtil.release(msg)`
- 出站消息：由 Netty 在写入后自动释放
- 使用 `SimpleChannelInboundHandler<I>` 自动释放入站消息

---

## 相关文件清单

### Channel 核心

```
src/main/java/io/netty/channel/
├── Channel.java                      # Channel 接口
├── ServerChannel.java                # 服务端 Channel 接口
├── AbstractChannel.java              # Channel 抽象基类
├── AbstractServerChannel.java        # ServerChannel 抽象基类
├── ChannelConfig.java                # Channel 配置接口
├── DefaultChannelConfig.java         # 默认配置实现
├── ChannelId.java                    # Channel ID 接口
├── DefaultChannelId.java             # 默认 ID 实现
├── ChannelMetadata.java              # Channel 元数据
├── ChannelFuture.java                # Channel Future 接口
├── ChannelPromise.java               # Channel Promise 接口
└── ...
```

### Pipeline 与 Handler

```
src/main/java/io/netty/channel/
├── ChannelPipeline.java              # Pipeline 接口
├── DefaultChannelPipeline.java       # Pipeline 实现
├── ChannelHandler.java               # Handler 接口
├── ChannelHandlerAdapter.java        # Handler 适配器
├── ChannelInboundHandler.java        # 入站 Handler
├── ChannelInboundHandlerAdapter.java # 入站适配器
├── ChannelOutboundHandler.java       # 出站 Handler
├── ChannelOutboundHandlerAdapter.java # 出站适配器
├── ChannelDuplexHandler.java         # 双向 Handler
├── CombinedChannelDuplexHandler.java # 组合双向 Handler
├── ChannelHandlerContext.java        # Handler 上下文
├── AbstractChannelHandlerContext.java # 上下文抽象基类
├── SimpleChannelInboundHandler.java  # 简单入站 Handler（自动释放）
└── ...
```

### EventLoop

```
src/main/java/io/netty/channel/
├── EventLoop.java                    # EventLoop 接口
├── EventLoopGroup.java               # EventLoopGroup 接口
├── AbstractEventLoop.java            # EventLoop 抽象基类
├── AbstractEventLoopGroup.java       # EventLoopGroup 抽象基类
├── SingleThreadEventLoop.java        # 单线程 EventLoop
├── MultithreadEventLoopGroup.java    # 多线程 EventLoopGroup
├── DefaultEventLoop.java             # 默认 EventLoop
├── DefaultEventLoopGroup.java        # 默认 EventLoopGroup
└── ...
```

### Bootstrap

```
src/main/java/io/netty/bootstrap/
├── Bootstrap.java                    # 客户端引导类
├── ServerBootstrap.java              # 服务端引导类
├── AbstractBootstrap.java            # 抽象引导基类
├── BootstrapConfig.java              # Bootstrap 配置
├── ServerBootstrapConfig.java        # ServerBootstrap 配置
└── ...
```

### NIO 传输实现

```
src/main/java/io/netty/channel/nio/
├── NioEventLoop.java                 # NIO EventLoop
├── NioEventLoopGroup.java            # NIO EventLoopGroup
├── NioChannel.java                   # NIO Channel 基类
├── AbstractNioChannel.java           # NIO Channel 抽象
├── NioServerSocketChannel.java       # NIO 服务端 Channel
├── NioSocketChannel.java             # NIO 客户端 Channel
├── NioDatagramChannel.java           # NIO UDP Channel
└── ...
```

### OIO 传输实现

```
src/main/java/io/netty/channel/oio/
├── OioEventLoopGroup.java            # OIO EventLoopGroup
├── OioByteStreamChannel.java         # OIO 字节流 Channel
├── OioSocketChannel.java             # OIO Socket Channel
└── ...
```

### Embedded 传输

```
src/main/java/io/netty/channel/embedded/
├── EmbeddedChannel.java              # 嵌入式 Channel
├── EmbeddedEventLoop.java            # 嵌入式 EventLoop
└── ...
```

---

## 下一步建议

- 查看 `DefaultChannelPipeline` 了解处理器链实现
- 阅读 `AbstractChannel` 了解 Channel 核心逻辑
- 查看 `NioEventLoop` 了解事件循环实现
- 运行 `ChannelPipelineTest` 了解 Pipeline 行为
- 查看 `EmbeddedChannel` 用于单元测试
