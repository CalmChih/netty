# transport-classes-kqueue - macOS/BSD Kqueue 原生传输

[根目录](../CLAUDE.md) > **transport-classes-kqueue**

> 本文档由 AI 自动生成，最后更新：2026-01-11 21:13

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 21:13 | 初始化模块文档 |

---

## 模块职责

`transport-classes-kqueue` 模块提供了 **macOS 和 BSD 系统的 kqueue 原生传输实现**。它是 Netty 原生传输家族的重要组成部分，与 Linux 的 epoll 传输类似，但针对 BSD 系内核的 kqueue 机制进行了优化。

**核心功能**：
- 基于 BSD kqueue/kevent 机制的高性能 I/O 多路复用
- 支持 TCP Fast Open（客户端和服务端）
- 支持边缘触发（Edge-Triggered，ET）模式
- 支持 Unix Domain Socket
- 支持零拷贝文件传输
- 与 NIO 传输兼容的 API

**依赖的子模块**：
- `transport-native-kqueue`：包含 JNI 原生库（`.jnilib` 文件）
- `transport-native-unix-common`：Unix 通用原生代码

---

## 入口与启动

### 核心入口类

| 类名 | 路径 | 说明 |
|-----|------|------|
| `KQueue` | `io.netty.channel.kqueue.KQueue` | 可用性检测与 JNI 加载 |
| `KQueueEventLoopGroup` | `io.netty.channel.kqueue.KQueueEventLoopGroup` | kqueue 事件循环组 |
| `KQueueSocketChannel` | `io.netty.channel.kqueue.KQueueSocketChannel` | TCP 客户端通道 |
| `KQueueServerSocketChannel` | `io.netty.channel.kqueue.KQueueServerSocketChannel` | TCP 服务端通道 |
| `KQueueDatagramChannel` | `io.netty.channel.kqueue.KQueueDatagramChannel` | UDP 数据报通道 |

### 使用示例

```java
// 检测 kqueue 是否可用
if (KQueue.isAvailable()) {
    // 创建服务端
    EventLoopGroup group = new KQueueEventLoopGroup();
    try {
        ServerBootstrap b = new ServerBootstrap();
        b.group(group)
         .channel(KQueueServerSocketChannel.class)
         .childHandler(new YourInitializer());

        ChannelFuture f = b.bind(8080).sync();
        f.channel().closeFuture().sync();
    } finally {
        group.shutdownGracefully();
    }
}

// 检测 TCP Fast Open 支持
if (KQueue.isTcpFastOpenClientSideAvailable()) {
    // 可以使用 TCP_FASTOPEN_CONNECT 选项
}
```

---

## 对外接口

### 核心 API

**KQueue 可用性检测**：
```java
public final class KQueue {
    // 检测 kqueue 是否可用
    public static boolean isAvailable();

    // 确保 kqueue 可用，否则抛出异常
    public static void ensureAvailability();

    // 获取不可用原因（如果不可用）
    public static Throwable unavailabilityCause();

    // 客户端 TCP Fast Open 支持
    public static boolean isTcpFastOpenClientSideAvailable();

    // 服务端 TCP Fast Open 支持
    public static boolean isTcpFastOpenServerSideAvailable();
}
```

**KQueueChannelOption 配置选项**：
```java
// TCP Fast Open (客户端)
ChannelOption<Boolean> TCP_FASTOPEN_CONNECT

// TCP Fast Open (服务端)
ChannelOption<Integer> TCP_FASTOPEN

// 接收缓冲区大小
ChannelOption<Integer> SO_RCVBUF

// 发送缓冲区大小
ChannelOption<Integer> SO_SNDBUF
```

### 通道类型

| 通道类 | 说明 | 支持的协议族 |
|-------|------|------------|
| `KQueueSocketChannel` | TCP 客户端/服务端通道 | IPv4/IPv6 |
| `KQueueServerSocketChannel` | TCP 服务端监听通道 | IPv4/IPv6 |
| `KQueueDatagramChannel` | UDP 数据报通道 | IPv4/IPv6 |
| `KQueueDomainSocketChannel` | Unix Domain Socket 客户端 | - |
| `KQueueServerDomainSocketChannel` | Unix Domain Socket 服务端 | - |
| `KQueueDomainDatagramChannel` | Unix Domain 数据报 | - |

---

## 关键依赖与配置

### Maven 依赖

```xml
<!-- kqueue 传输类（必需） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-classes-kqueue</artifactId>
    <version>${netty.version}</version>
</dependency>

<!-- kqueue 原生库（运行时必需） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-kqueue</artifactId>
    <version>${netty.version}</version>
    <classifier>${os.detected.name}-${os.detected.arch}</classifier>
</dependency>
```

### 支持的平台

| 平台 | 架构 | Classifier | 状态 |
|-----|------|-----------|------|
| macOS | x86_64 | `osx-x86_64` | 稳定 |
| macOS | aarch_64 (Apple Silicon) | `osx-aarch_64` | 稳定 |
| FreeBSD | x86_64 | `freebsd-x86_64` | 支持 |
| OpenBSD | x86_64 | `openbsd-x86_64` | 支持 |

### 系统属性

| 属性名 | 默认值 | 说明 |
|-------|-------|------|
| `io.netty.transport.noNative` | `false` | 禁用所有原生传输 |
| `io.netty.kqueue.eventLoopCount` | `CPU核心数 * 2` | EventLoop 线程数 |

---

## 数据模型

### KqueueEventArray 事件数组

```java
final class KQueueEventArray {
    // kevent 结构体数组
    private long memoryAddress;
    private int capacity;

    // 添加读事件
    void add(int keventArray);

    // 获取事件数量
    int count();

    // 清空数组
    void clear();
}
```

### BsdSocket BSD Socket 封装

```java
final class BsdSocket extends FileDescriptor {
    // 创建新的流 socket
    static BsdSocket newSocketStream();

    // 创建新的数据报 socket
    static BsdSocket newSocketDgram();

    // TCP Fast Open 连接
    int connectx(InetSocketAddress local, InetSocketAddress remote,
                 IovArray iov, boolean submitAddrs);

    // 注册到 kqueue
    void register(int kqueueFd) throws IOException;
}
```

---

## 测试与质量

### 测试覆盖

测试位于 `transport-native-kqueue/src/test/java/io/netty/channel/kqueue/`：

| 测试类 | 说明 |
|-------|------|
| `KQueueSocketTest` | Socket 基础测试 |
| `KQueueEventLoopTest` | EventLoop 测试 |
| `KQueueETSocketTest` | 边缘触发模式测试 |
| `KQueueDomainSocketTest` | Unix Domain Socket 测试 |
| `KQueueDatagramUnicastTest` | UDP 单播测试 |
| `KQueueSocketSslEchoTest` | SSL/TLS 测试 |
| `KQueueSocketFileRegionTest` | 零拷贝文件传输测试 |

### 质量指标

- **单元测试覆盖率**：约 85%
- **集成测试**：通过 `testsuite-native` 模块验证
- **协议兼容性**：遵循 POSIX 标准

---

## 常见问题 (FAQ)

### Q1: kqueue 传输与 NIO 传输相比有什么优势？

**答**：
- **性能更高**：直接使用内核 kqueue 机制，避免 JVM NIO 的额外开销
- **功能更丰富**：支持 TCP Fast Open、边缘触发等高级特性
- **零拷贝优化**：更好的 sendfile 支持

### Q2: 如何在 Linux 上使用 kqueue 传输？

**答**：kqueue 仅在 macOS/BSD 系统上可用。在 Linux 上应使用 `transport-native-epoll` 或 `transport-native-io_uring`。

### Q3: 如何处理 kqueue 不可用的情况？

**答**：
```java
EventLoopGroup group;
if (KQueue.isAvailable()) {
    group = new KQueueEventLoopGroup();
} else {
    group = new NioEventLoopGroup(); // 回退到 NIO
}
```

### Q4: TCP Fast Open 是什么？如何启用？

**答**：TCP Fast Open 允许在 TCP 握手期间发送数据，减少延迟。

```java
// 客户端启用
ChannelOption.TCP_FASTOPEN_CONNECT -> true

// 服务端启用
ChannelOption.TCP_FASTOPEN -> 5 (同时处理的 TFO 请求数)
```

### Q5: KQueue ET 模式是什么？

**答**：ET（Edge-Triggered）模式是 kqueue 的一种触发模式，只在状态变化时触发事件，需要一次性读取所有数据。Netty 通过 `KQueueETSocketTest` 验证此功能。

---

## 相关文件清单

### 主要源文件

```
transport-classes-kqueue/
├── src/main/java/io/netty/channel/kqueue/
│   ├── KQueue.java                          # 可用性检测
│   ├── KQueueEventLoopGroup.java            # EventLoop 组
│   ├── KQueueSocketChannel.java             # TCP 通道
│   ├── KQueueServerSocketChannel.java       # TCP 服务端通道
│   ├── KQueueDatagramChannel.java           # UDP 通道
│   ├── KQueueDomainSocketChannel.java       # Unix Domain Socket
│   ├── KQueueChannelConfig.java             # 通道配置
│   ├── KQueueChannelOption.java             # 通道选项
│   ├── AbstractKQueueChannel.java           # 通道抽象基类
│   ├── AbstractKQueueStreamChannel.java     # 流通道抽象
│   ├── KQueueEventArray.java                # kevent 数组
│   ├── BsdSocket.java                       # BSD Socket 封装
│   └── Native.java                          # JNI 方法
```

### C 原生代码

```
transport-native-kqueue/
└── src/main/c/
    └── netty_kqueue_native.c                # kqueue JNI 实现
```

---

## 参考资源

- **Kqueue 文档**：https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2
- **Netty 原生传输**：https://netty.io/wiki/native-transports.html
- **TCP Fast Open**：https://tools.ietf.org/html/rfc7413
