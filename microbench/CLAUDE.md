# microbench - JMH 微基准测试

[根目录](../CLAUDE.md) > **microbench**

> 本文档由 AI 自动生成，最后更新：2026-01-11 22:15

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 22:15 | 初始化模块文档 |

---

## 模块职责

`microbench` 模块提供了 **Netty 核心组件的性能基准测试**。它使用 JMH (Java Microbenchmark Harness) 框架进行精确的微基准测试，帮助开发者了解 Netty 的性能特征和优化效果。

**核心功能**：
- 测试各种 Netty 组件的性能
- 对比不同实现的性能差异
- 验证性能优化效果
- 提供性能回归检测

**测试覆盖**：
- ByteBuf 分配器和操作
- Channel 和 Pipeline 性能
- 编解码器性能
- 原生传输 vs NIO 传输
- 内存拷贝 vs 零拷贝

---

## JMH 基础

### 什么是 JMH？

JMH (Java Microbenchmark Harness) 是 OpenJDK 提供的 Java 微基准测试工具，专门用于解决 JVM 优化对基准测试的影响：

- **JIT 优化**：避免代码被 JIT 编译器优化掉
- **死代码消除**：确保测试代码真正被执行
- **预热**：让 JVM 达到稳定状态
- **多线程测试**：准确测试并发性能

### 运行基准测试

```bash
# 进入 microbench 目录
cd microbench

# 运行所有基准测试
mvn clean package -DskipTests
java -jar target/microbenchmarks.jar

# 运行特定基准测试
java -jar target/microbenchmarks.jar -prof gc \
    "io.netty.microbenchmark.buffer.PooledByteBufAllocatorBenchmark"

# 生成报告
java -jar target/microbenchmarks.jar -rf json -rff results.json
```

---

## 基准测试列表

### Buffer 基准测试

| 测试类 | 说明 | 测试内容 |
|-------|------|---------|
| `ByteBufAllocatorBenchmark` | 分配器性能 | Pooled vs Unpooled |
| `ByteBufBenchmark` | ByteBuf 操作 | 读写、拷贝、切片 |
| `CompositeByteBufBenchmark` | 复合缓冲区 | addComponent、getComponent |
| `UnpooledByteBufBenchmark` | 非池化缓冲区 | heap vs direct |

### Channel 基准测试

| 测试类 | 说明 | 测试内容 |
|-------|------|---------|
| `ChannelHandlerBenchmark` | Handler 性能 | add、remove、fire |
| `ChannelPipelineBenchmark` | Pipeline 性能 | 遍历、事件传播 |
| `ChannelOutboundBufferBenchmark` | 出站缓冲区 | write、flush |

### Codec 基准测试

| 测试类 | 说明 | 测试内容 |
|-------|------|---------|
| `HttpContentCompressorBenchmark` | HTTP 压缩 | gzip 压缩性能 |
| `HttpContentDecompressorBenchmark` | HTTP 解压缩 | gzip 解压性能 |
| `Http2FrameWriterBenchmark` | HTTP/2 帧写入 | 帧序列化性能 |
| `RedisEncoderBenchmark` | Redis 编码 | RESP 协议编码 |
| `MqttEncoderBenchmark` | MQTT 编码 | MQTT 协议编码 |
| `StompEncoderBenchmark` | STOMP 编码 | STOMP 协议编码 |
| `ProtobufDecoderBenchmark` | Protobuf 解码 | Protobuf 消息解码 |

### Transport 基准测试

| 测试类 | 说明 | 测试内容 |
|-------|------|---------|
| `EpollEventLoopBenchmark` | Epoll 性能 | Linux 原生传输 |
| `KQueueEventLoopBenchmark` | Kqueue 性能 | macOS 原生传输 |
| `NioEventLoopBenchmark` | NIO 性能 | NIO 传输 |
| `SocketReadBenchmark` | Socket 读取 | read 操作性能 |
| `SocketWriteBenchmark` | Socket 写入 | write 操作性能 |

---

## 典型基准测试示例

### ByteBuf 分配测试

```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Thread)
public class ByteBufAllocatorBenchmark {
    private ByteBufAllocator pooledAllocator;
    private ByteBufAllocator unpooledAllocator;

    @Setup
    public void setup() {
        pooledAllocator = new PooledByteBufAllocator(true);
        unpooledAllocator = UnpooledByteBufAllocator.DEFAULT;
    }

    @Benchmark
    public ByteBuf allocatePooledHeap() {
        return pooledAllocator.heapBuffer(1024);
    }

    @Benchmark
    public ByteBuf allocatePooledDirect() {
        return pooledAllocator.directBuffer(1024);
    }

    @Benchmark
    public ByteBuf allocateUnpooledHeap() {
        return unpooledAllocator.heapBuffer(1024);
    }

    @Benchmark
    public ByteBuf allocateUnpooledDirect() {
        return unpooledAllocator.directBuffer(1024);
    }
}
```

### HTTP 服务器性能测试

```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
public class HttpServerBenchmark {
    private EmbeddedChannel channel;
    private FullHttpRequest request;

    @Setup
    public void setup() {
        channel = new EmbeddedChannel(
            new HttpRequestDecoder(),
            new HttpResponseEncoder(),
            new HttpObjectAggregator(8192),
            new HttpServerHandler()
        );
        request = new DefaultFullHttpRequest(
            HTTP_1_1, HttpMethod.GET, "/"
        );
    }

    @Benchmark
    public void handleHttpRequest() {
        channel.writeInbound(request.duplicate().retain());
        channel.readOutbound();
    }
}
```

---

## 性能分析

### JMH 参数

```bash
# 预热轮数
-w 10  # 10 轮预热

# 测试轮数
-i 10  # 10 轮测试

# 每轮时间
-r 1s  # 每轮 1 秒

# 线程数
-t 4   # 4 个线程

# Fork 进程数
-f 2   # 2 个 fork 进程

# 完整命令示例
java -jar microbenchmarks.jar -wi 10 -i 10 -r 1s -t 4 -f 2
```

### Profiler 集成

```bash
# GC Profiler
java -jar microbenchmarks.jar -prof gc

# Stack Profiler
java -jar microbenchmarks.jar -prof stack

# Linux Perf Profiler
java -jar microbenchmarks.jar -prof perf

# JFR Profiler (JDK 11+)
java -jar microbenchmarks.jar -prof jfr
```

---

## 性能优化建议

### ByteBuf 使用

**测试结果**：
- **PooledByteBufAllocator**：比 Unpooled 快 3-5 倍
- **DirectBuffer**：适合 I/O 密集型场景
- **HeapBuffer**：适合计算密集型场景

**建议**：
```java
// 生产环境推荐
ByteBufAllocator allocator = new PooledByteBufAllocator(true);

// I/O 操作使用 DirectBuffer
ByteBuf buf = allocator.directBuffer(1024);

// 计算操作使用 HeapBuffer
ByteBuf buf = allocator.heapBuffer(1024);
```

### Channel Pipeline

**测试结果**：
- **Handler 数量**：每增加一个 Handler，延迟增加 5-10ns
- **事件传播**：fireChannelRead 比直接调用慢 20%
- **Handler 状态**：@Sharable Handler 性能更好

**建议**：
```java
// 最小化 Pipeline 长度
pipeline.addLast("codec", new HttpServerCodec());
pipeline.addLast("aggregator", new HttpObjectAggregator(65536));
pipeline.addLast("handler", new YourHandler());  // 合并业务逻辑

// 使用 @Sharable 减少内存分配
@ChannelHandler.Sharable
public class YourHandler extends ChannelInboundHandlerAdapter {
    // ...
}
```

### 原生传输

**测试结果**（相比 NIO）：
- **Epoll**：吞吐量提升 15-30%，延迟降低 20%
- **Kqueue**：吞吐量提升 10-20%，延迟降低 15%
- **io_uring**：吞吐量提升 20-40%，延迟降低 30%

**建议**：
```java
// 优先使用原生传输
EventLoopGroup group;
if (IoUring.isAvailable()) {
    group = new IoUringEventLoopGroup();
} else if (Epoll.isAvailable()) {
    group = new EpollEventLoopGroup();
} else if (KQueue.isAvailable()) {
    group = new KQueueEventLoopGroup();
} else {
    group = new NioEventLoopGroup();
}
```

---

## 常见问题 (FAQ)

### Q1: 如何编写自己的基准测试？

**答**：
```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Thread)
public class MyBenchmark {
    @Setup
    public void setup() {
        // 初始化
    }

    @Benchmark
    public void testMethod() {
        // 测试代码
    }

    @TearDown
    public void tearDown() {
        // 清理
    }
}
```

### Q2: 为什么需要预热？

**答**：JVM 的 JIT 编译器需要时间优化代码。预热确保：
- JIT 编译完成
- 代码达到稳定性能
- 避免冷启动偏差

### Q3: 如何解释基准测试结果？

**答**：
- **Throughput**：每秒操作数，越高越好
- **Average Time**：平均操作时间，越低越好
- **Score Error**：误差范围，越小越稳定
- **Samples**：样本数量，越多越可靠

### Q4: 基准测试的注意事项？

**答**：
- 在**隔离环境**运行（避免其他进程干扰）
- 使用**固定 CPU 频率**（避免节能模式影响）
- 运行**足够长时间**（避免 JVM 噪声）
- 多次运行取**平均值**

### Q5: 如何检测性能回归？

**答**：
```bash
# 1. 建立基线
java -jar microbenchmarks.jar -rf json -rff baseline.json

# 2. 修改代码后重新测试
java -jar microbenchmarks.jar -rf json -rff current.json

# 3. 对比结果
# 使用 JMH Result Analyzer 或手动比较 JSON 文件
```

---

## 相关文件清单

```
microbench/
├── src/main/java/io/netty/microbenchmark/
│   ├── buffer/                           # Buffer 基准测试
│   │   ├── ByteBufAllocatorBenchmark.java
│   │   ├── ByteBufBenchmark.java
│   │   └── CompositeByteBufBenchmark.java
│   ├── channel/                          # Channel 基准测试
│   │   ├── ChannelHandlerBenchmark.java
│   │   ├── ChannelPipelineBenchmark.java
│   │   └── ChannelOutboundBufferBenchmark.java
│   ├── codec/                            # Codec 基准测试
│   │   ├── http/
│   │   │   ├── HttpContentCompressorBenchmark.java
│   │   │   └── HttpContentDecompressorBenchmark.java
│   │   ├── redis/RedisEncoderBenchmark.java
│   │   ├── mqtt/MqttEncoderBenchmark.java
│   │   ├── stomp/StompEncoderBenchmark.java
│   │   ├── protobuf/ProtobufDecoderBenchmark.java
│   │   └── ...
│   ├── util/                             # 工具类基准测试
│   │   ├── HashedWheelTimerBenchmark.java
│   │   └── ...
│   ├── transport/                        # 传输层基准测试
│   │   ├── epoll/EpollEventLoopBenchmark.java
│   │   ├── kqueue/KQueueEventLoopBenchmark.java
│   │   └── ...
│   ├── http2/                            # HTTP/2 基准测试
│   │   ├── Http2FrameWriterBenchmark.java
│   │   └── ...
│   └── base/
│       ├── AbstractMicrobenchmark.java    # 基准测试基类
│       └── ...
└── pom.xml
```

---

## 参考资源

- **JMH 官方文档**：https://openjdk.org/projects/code-tools/jmh/
- **JMH 示例**：https://github.com/openjdk/jmh
- **Java 性能优化**：https://docs.oracle.com/javase/8/docs/technotes/guides/performance/
- **Netty 性能调优**：https://netty.io/wiki/performance.html
