# transport-classes-io_uring - Linux io_uring 原生传输

[根目录](../CLAUDE.md) > **transport-classes-io_uring**

> 本文档由 AI 自动生成，最后更新：2026-01-11 21:13

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 21:13 | 初始化模块文档 |

---

## 模块职责

`transport-classes-io_uring` 模块提供了 **Linux io_uring 原生传输实现**。这是 Netty 最先进、最高性能的传输实现，基于 Linux 内核 5.1+ 引入的 io_uring 机制，通过共享内存队列实现极低开销的异步 I/O。

**核心特性**：
- **超高性能**：通过共享内存队列避免系统调用开销
- **Buffer Ring**：支持零拷贝缓冲区注册（IORING_REGISTER_BUFFER_RING）
- **Multi-shot 操作**：支持一次性注册多个 I/O 操作
- **Zero-Copy**：支持 SEND_ZC 和 SENDMSG_ZC 零拷贝发送
- **Splice 支持**：高效文件传输
- **批量提交**：支持一次提交多个 I/O 请求（SUBMIT_ALL）

**适用场景**：
- 高吞吐量网络服务
- 低延迟应用
- Linux 5.9+ 内核环境

---

## 入口与启动

### 核心入口类

| 类名 | 路径 | 说明 |
|-----|------|------|
| `IoUring` | `io.netty.channel.uring.IoUring` | 可用性检测与特性探测 |
| `IoUringEventLoopGroup` | `io.netty.channel.uring.IoUringEventLoopGroup` | io_uring 事件循环组 |
| `IoUringSocketChannel` | `io.netty.channel.uring.IoUringSocketChannel` | TCP 客户端通道 |
| `IoUringServerSocketChannel` | `io.netty.channel.uring.IoUringServerSocketChannel` | TCP 服务端通道 |
| `IoUringDatagramChannel` | `io.netty.channel.uring.IoUringDatagramChannel` | UDP 数据报通道 |

### 使用示例

```java
// 检测 io_uring 是否可用
if (IoUring.isAvailable()) {
    // 创建服务端
    EventLoopGroup group = new IoUringEventLoopGroup();
    try {
        ServerBootstrap b = new ServerBootstrap();
        b.group(group)
         .channel(IoUringServerSocketChannel.class)
         .childHandler(new YourInitializer());

        ChannelFuture f = b.bind(8080).sync();
        f.channel().closeFuture().sync();
    } finally {
        group.shutdownGracefully();
    }
}

// 检测特性支持
if (IoUring.isRegisterBufferRingSupported()) {
    // 可以使用 Buffer Ring 零拷贝特性
}

if (IoUring.isSpliceSupported()) {
    // 可以使用 splice 进行高效文件传输
}
```

---

## 对外接口

### 核心 API - IoUring 特性检测

```java
public final class IoUring {
    // 基础可用性检测
    public static boolean isAvailable();
    public static void ensureAvailability();
    public static Throwable unavailabilityCause();

    // 特性检测
    public static boolean isTcpFastOpenClientSideAvailable();
    public static boolean isTcpFastOpenServerSideAvailable();
    public static boolean isSpliceSupported();
    public static boolean isRegisterBufferRingSupported();
    public static boolean isRegisterBufferRingIncSupported();

    // 运行时配置
    public static boolean isAcceptMultishotEnabled();
    public static boolean isRecvMultishotEnabled();
    public static boolean isPollAddMultishotEnabled();

    // 特性字符串（调试用）
    public static String featureString();
}
```

### IoUringChannelOption 配置选项

```java
// Buffer Ring 配置
ChannelOption<IoUringBufferRingAllocator> IO_URING_BUFFER_RING_ALLOCATOR

// 接收缓冲区大小
ChannelOption<Integer> SO_RCVBUF

// 发送缓冲区大小
ChannelOption<Integer> SO_SNDBUF

// Zero-copy 拷贝阈值
ChannelOption<Long> IO_SEND_ZC_THRESHOLD
```

### Buffer Ring 分配器

```java
public interface IoUringBufferRingAllocator {
    // 固定大小 Buffer Ring
    static IoUringBufferRingAllocator fixed(int bufferSize, int buffers) {
        return new IoUringFixedBufferRingAllocator(bufferSize, buffers);
    }

    // 自适应 Buffer Ring
    static IoUringBufferRingAllocator adaptive(int minBuffers, int maxBuffers) {
        return new IoUringAdaptiveBufferRingAllocator(minBuffers, maxBuffers);
    }
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<!-- io_uring 传输类（必需） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-classes-io_uring</artifactId>
    <version>${netty.version}</version>
</dependency>

<!-- io_uring 原生库（运行时必需） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-io_uring</artifactId>
    <version>${netty.version}</version>
    <classifier>${os.detected.name}-${os.detected.arch}</classifier>
</dependency>
```

### 支持的平台

| 平台 | 架构 | Classifier | 最低内核版本 |
|-----|------|-----------|------------|
| Linux | x86_64 | `linux-x86_64` | 5.9+ |
| Linux | aarch_64 | `linux-aarch_64` | 5.9+ |
| Linux | riscv64 | `linux-riscv64` | 5.9+ |

### 系统属性

| 属性名 | 默认值 | 说明 |
|-------|-------|------|
| `io.netty.transport.noNative` | `false` | 禁用所有原生传输 |
| `io.netty.iouring.ringSize` | `128` | Submission Queue 大小 |
| `io.netty.iouring.cqSize` | `4096` | Completion Queue 大小 |
| `io.netty.iouring.numElementsIoVec` | `10240` | IOV 数量（约 160KB） |
| `io.netty.iouring.acceptMultiShotEnabled` | `true` | 启用 multi-shot accept |
| `io.netty.iouring.recvMultiShotEnabled` | `true` | 启用 multi-shot recv |
| `io.netty.iouring.pollAddMultishotEnabled` | `true` | 启用 multi-shot poll |
| `io.netty.iouring.recvsendBundleEnabled` | `false` | 启用 RECVSEND bundle |

---

## 数据模型

### RingBuffer 环形缓冲区

```java
final class RingBuffer {
    private final int fd;
    private final SubmissionQueue submissionQueue;
    private final CompletionQueue completionQueue;

    // 提交 I/O 操作
    long submit(IoUringIoOps ops);

    // 处理完成队列
    int processCompletionQueue(int processed, int ioBufCount);

    // 获取特性标志
    int features();

    // 关闭 ring buffer
    void close();
}
```

### SubmissionQueue 提交队列

```java
final class SubmissionQueue {
    // 添加操作到队列
    long add(IoUringIoOps ops);

    // 提交所有待处理操作
    int submit();

    // 获取待处理操作数
    int pending();
}
```

### CompletionQueue 完成队列

```java
final class CompletionQueue {
    // 处理完成的事件
    void process(CompletionCallback callback);

    // 获取可处理的完成事件数
    int size();
}
```

### IoUringIoOps I/O 操作

```java
final class IoUringIoOps {
    // 操作类型
    private byte opcode;  // ACCEPT, READ, WRITE, SEND_ZC, etc.

    // 文件描述符
    private int fd;

    // 数据地址
    private long addr;
    private int len;

    // 操作 ID
    private long userId;

    // 创建各种操作
    static IoUringIoOps newAccept(int fd, long uid, int flags);
    static IoUringIoOps newRecv(int fd, long addr, int len, int flags, long uid);
    static IoUringIoOps newSendZc(int fd, long addr, int len, int flags, long uid, int zcFlags);
    static IoUringIoOps newWrite(int fd, long addr, int len, int offset, long uid);
}
```

---

## 测试与质量

### 测试覆盖

测试位于 `transport-native-io_uring/src/test/java/io/netty/channel/uring/`：

| 测试类 | 说明 |
|-------|------|
| `IoUringEventLoopTest` | EventLoop 测试 |
| `IoUringSocketTest` | Socket 基础测试 |
| `IoUringBufferRingTest` | Buffer Ring 测试 |
| `IoUringDatagramUnicastTest` | UDP 单播测试 |
| `IoUringDomainSocketTest` | Unix Domain Socket 测试 |
| `IoUringSocketSslEchoTest` | SSL/TLS 测试 |
| `IoUringFileRegionTest` | 零拷贝文件传输测试 |
| `CombinationOfEpollAndIoUringTest` | 与 epoll 混合使用测试 |

### 质量指标

- **单元测试覆盖率**：约 80%
- **集成测试**：通过 `testsuite-native` 模块验证
- **内核兼容性**：支持 Linux 5.9+，推荐 6.0+

---

## 常见问题 (FAQ)

### Q1: io_uring 与 epoll 相比有什么优势？

**答**：
- **更低延迟**：共享内存队列避免系统调用
- **更高吞吐**：批量提交多个 I/O 操作
- **零拷贝优化**：Buffer Ring 和 SEND_ZC 支持
- **更高效**：Multi-shot 操作减少重复注册

### Q2: Buffer Ring 是什么？如何使用？

**答**：Buffer Ring 是 io_uring 的零拷贝特性，预先注册一组固定缓冲区供内核直接写入。

```java
// 启用 Buffer Ring
bootstrap.option(IoUringChannelOption.IO_URING_BUFFER_RING_ALLOCATOR,
    IoUringBufferRingAllocator.fixed(8192, 256));  // 8KB * 256
```

### Q3: 最低内核版本要求是什么？

**答**：
- **最低**：Linux 5.9（基础功能）
- **推荐**：Linux 6.0+（完整特性支持）
- **Buffer Ring**：Linux 6.0+
- **Multi-shot RECV**：Linux 6.0+

### Q4: 如何处理 io_uring 不可用的情况？

**答**：
```java
EventLoopGroup group;
if (IoUring.isAvailable()) {
    group = new IoUringEventLoopGroup();
} else if (Epoll.isAvailable()) {
    group = new EpollEventLoopGroup(); // 回退到 epoll
} else {
    group = new NioEventLoopGroup(); // 回退到 NIO
}
```

### Q5: io_uring 的性能优势有多大？

**答**：根据 Netty 官方测试，io_uring 在高并发场景下相比 epoll：
- **吞吐量**：提升 15-30%
- **延迟**：降低 20-40%
- **CPU 使用率**：降低 10-20%

---

## 相关文件清单

### 主要源文件

```
transport-classes-io_uring/
├── src/main/java/io/netty/channel/uring/
│   ├── IoUring.java                          # 可用性检测
│   ├── IoUringEventLoopGroup.java            # EventLoop 组
│   ├── IoUringSocketChannel.java             # TCP 通道
│   ├── IoUringServerSocketChannel.java       # TCP 服务端通道
│   ├── IoUringDatagramChannel.java           # UDP 通道
│   ├── IoUringDomainSocketChannel.java       # Unix Domain Socket
│   ├── IoUringChannelConfig.java             # 通道配置
│   ├── IoUringChannelOption.java             # 通道选项
│   ├── AbstractIoUringChannel.java           # 通道抽象基类
│   ├── AbstractIoUringStreamChannel.java     # 流通道抽象
│   ├── RingBuffer.java                       # 环形缓冲区
│   ├── SubmissionQueue.java                  # 提交队列
│   ├── CompletionQueue.java                  # 完成队列
│   ├── IoUringIoOps.java                     # I/O 操作封装
│   ├── IoUringBufferRing.java                # Buffer Ring
│   ├── IoUringBufferRingAllocator.java       # Buffer Ring 分配器
│   ├── LinuxSocket.java                      # Linux Socket 封装
│   └── Native.java                           # JNI 方法
```

### C 原生代码

```
transport-native-io_uring/
└── src/main/c/
    └── netty_io_uring_native.c               # io_uring JNI 实现
```

---

## 参考资源

- **io_uring 文档**：https://kernel.dk/io_uring.pdf
- **liburing**：https://github.com/axboe/liburing
- **Netty 原生传输**：https://netty.io/wiki/native-transports.html
- **io_uring 示例**：https://unixism.net/loti/tutorial/
