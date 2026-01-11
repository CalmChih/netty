# Handler 模块 - 通用处理器

[根目录](../CLAUDE.md) > **handler**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供常用的网络协议处理器和流量控制，包括：
- **流量控制**：流量整形、读写超时、空闲检测
- **编解码适配**：字节与消息转换
- **安全**：SSL/TLS 支持
- **日志**：流量日志记录
- **协议支持**：HTTP 代理、SOCKS 代理等
- **大文件传输**：FileRegion 零拷贝传输

---

## 入口与启动

### 常用 Handler 配置

```java
ChannelPipeline pipeline = ch.pipeline();

// 流量控制（限制写入速度）
pipeline.addLast(new ChannelTrafficShapingHandler(
    1024 * 1024,  // 读限制 1MB/s
    1024 * 512    // 写限制 512KB/s
));

// 读写超时
pipeline.addLast(new ReadTimeoutHandler(30));       // 30秒读超时
pipeline.addLast(new WriteTimeoutHandler(30));      // 30秒写超时
pipeline.addLast(new IdleStateHandler(60, 30, 0));  // 读60s、写30s空闲检测

// 空闲状态处理
pipeline.addLast(new IdleStateEventHandler());

// 日志（记录所有流量）
pipeline.addLast(new LoggingHandler(LogLevel.INFO));

// 字节与消息转换
pipeline.addLast(new ByteArrayEncoder());
pipeline.addLast(new ByteArrayDecoder());

// 基于长度字段的分帧
pipeline.addLast(new LengthFieldPrepender(4));          // 4字节长度前缀
pipeline.addLast(new LengthFieldBasedFrameDecoder(      // 解码
    64 * 1024,   // 最大帧长度
    0,            // 长度字段偏移
    4,            // 长度字段长度
    0,            // 长度调整值
    4             // 剥离的字节数
));

// 字符串编解码
pipeline.addLast(new StringEncoder(CharsetUtil.UTF_8));
pipeline.addLast(new StringDecoder(CharsetUtil.UTF_8));

// SSL/TLS
SSLEngine engine = SslContextBuilder.forServer(certFile, keyFile).build().newEngine(engine);
pipeline.addLast(new SslHandler(engine));
```

### 空闲状态处理器示例

```java
public class IdleStateEventHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, Object evt) {
        if (evt instanceof IdleStateEvent) {
            IdleStateEvent event = (IdleStateEvent) evt;
            if (event.state() == IdleState.READER_IDLE) {
                // 读超时，发送心跳或关闭连接
                ctx.writeAndFlush(new PingMessage());
            } else if (event.state() == IdleState.WRITER_IDLE) {
                // 写超时
                ctx.close();
            } else if (event.state() == IdleState.ALL_IDLE) {
                // 读写都超时
                ctx.close();
            }
        }
    }
}
```

---

## 对外接口

### 流量控制

```java
// ChannelTrafficShapingHandler
ChannelTrafficShapingHandler(
    long readLimit,      // 读字节/秒限制
    long writeLimit,     // 写字节/秒限制
    long checkInterval   // 检查间隔（毫秒）
);

// 获取统计信息
long lastReadThroughput();
long lastWriteThroughput();
long lastReadBytes();
long lastWriteBytes();
```

### 超时处理器

```java
// 读超时
ReadTimeoutHandler(int timeoutSeconds)
ReadTimeoutHandler(long timeout, TimeUnit unit)

// 写超时
WriteTimeoutHandler(int timeoutSeconds)

// 空闲状态检测
IdleStateHandler(
    long readerIdleTime,    // 读空闲时间
    long writerIdleTime,    // 写空闲时间
    long allIdleTime,       // 读写空闲时间
    TimeUnit unit
)
```

### 日志处理器

```java
// 日志级别
enum LogLevel {
    DEBUG,   // 详细调试信息
    INFO,    // 一般信息
    WARN,    // 警告
    ERROR    // 错误
}

LoggingHandler(LogLevel level)
LoggingHandler(String name, LogLevel level)
```

### 字符串编解码

```java
// 字符串编码器
StringEncoder(Charset charset)
StringEncoder()  // 默认 UTF-8

// 字符串解码器
StringDecoder(Charset charset)
StringDecoder(int maxLength, Charset charset)
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-handler</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具
- `netty-buffer` - 字节缓冲区
- `netty-transport` - 传输层
- `netty-codec` - 编解码基础

### 系统属性

- `-Dio.netty.leakDetection.level` - 资源泄漏检测级别
- `-Dio.netty.handler.trafficSharpening.checkInterval` - 流量整形检查间隔

---

## 数据模型

### 超时机制

```
ReadTimeoutHandler:
    ├─ 每次读取操作重置读超时定时器
    ├─ 定时器到期触发读超时异常
    └─ 抛出 ReadTimeoutException

WriteTimeoutHandler:
    ├─ 每次写入操作重置写超时定时器
    ├─ 定时器到期触发写超时异常
    └─ 抛出 WriteTimeoutException

IdleStateHandler:
    ├─ 独立维护读、写、读写空闲定时器
    ├─ 定时器到期触发 IdleStateEvent
    └─ 通过 userEventTriggered() 传递事件
```

### 流量控制模型

```
ChannelTrafficShapingHandler:
    ├─ 计算队列中的待写数据
    ├─ 根据配置的速率限制发送速度
    ├─ 使用定时器周期性检查发送速率
    └─ 提供:
        ├─ 读吞吐量统计
        ├─ 写吞吐量统计
        └─ 暂停/恢复读取
```

### 字符串编解码

```
编码: String → ByteBuf
    └─ 使用指定字符集编码字节数组

解码: ByteBuf → String
    ├─ 读取所有可读字节
    ├─ 使用指定字符集解码
    └─ 返回 String 对象
```

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/handler/
├── timeout/
│   ├── ReadTimeoutHandlerTest.java        # 读超时测试
│   ├── WriteTimeoutHandlerTest.java       # 写超时测试
│   └── IdleStateHandlerTest.java          # 空闲状态测试
├── traffic/
│   ├── ChannelTrafficShapingHandlerTest.java  # 流量整形测试
│   └── ...
├── codec/
│   ├── ByteArrayDecoderTest.java          # 字节数组解码测试
│   ├── ByteArrayEncoderTest.java          # 字节数组编码测试
│   ├── StringDecoderTest.java             # 字符串解码测试
│   ├── StringEncoderTest.java             # 字符串编码测试
│   └── ...
├── ssl/
│   ├── SslHandlerTest.java                # SSL 处理器测试
│   └── ...
├── logging/
│   ├── LoggingHandlerTest.java            # 日志处理器测试
│   └── ...
└── stream/
    ├── ChunkedWriteHandlerTest.java       # 分块写入测试
    └── ...
```

### 测试类别

- **超时测试**：各种超时场景的边界条件
- **流量控制测试**：速率限制准确性
- **编解码测试**：各种数据格式的正确转换
- **SSL 测试**：握手、数据传输、会话恢复
- **性能测试**：高并发下的性能表现

---

## 常见问题 (FAQ)

### Q1: ReadTimeoutHandler 与 IdleStateHandler 的区别？

A:
- `ReadTimeoutHandler`：读操作超时后抛出异常并关闭连接
- `IdleStateHandler`：检测空闲状态并触发事件，由用户决定处理逻辑

### Q2: 如何实现心跳机制？

A:
```java
// 方案1：使用 IdleStateHandler
pipeline.addLast(new IdleStateHandler(60, 0, 0));
pipeline.addLast(new BeatHeartHandler());

// 方案2：定期发送心跳
eventLoop.scheduleAtFixedRate(() -> {
    ctx.writeAndFlush(new PingMessage());
}, 30, 30, TimeUnit.SECONDS);
```

### Q3: 流量整形会影响性能吗？

A:
- 会引入额外的延迟（为了限制速率）
- 需要额外的内存缓存待发送数据
- 只在需要精确控制速率时使用

### Q4: SSL/TLS 处理器的性能优化？

A:
- 使用 `SslContextBuilder` 配置合适的缓存
- 考虑使用会话恢复减少握手开销
- 使用原生 OpenSSL 传输（`netty-tcnative`）

### Q5: 日志处理器会影响性能吗？

A:
- `LogLevel.DEBUG` 和 `LogLevel.INFO` 会产生较多日志
- 生产环境建议使用 `LogLevel.WARN` 或不使用日志处理器
- 考虑使用异步日志框架

---

## 相关文件清单

### 超时与空闲检测

```
src/main/java/io/netty/handler/timeout/
├── ReadTimeoutHandler.java           # 读超时处理器
├── WriteTimeoutHandler.java          # 写超时处理器
├── IdleStateHandler.java             # 空闲状态处理器
├── IdleStateEvent.java               # 空闲事件
└── IdleState.java                    # 空闲状态枚举
```

### 流量控制

```
src/main/java/io/netty/handler/traffic/
├── ChannelTrafficShapingHandler.java # Channel 级别流量整形
├── GlobalTrafficShapingHandler.java  # 全局流量整形
├── TrafficCounter.java               # 流量计数器
├── AbstractTrafficShapingHandler.java # 流量整形基类
└── ...
```

### 编解码适配

```
src/main/java/io/netty/handler/codec/
├── ByteArrayEncoder.java             # 字节数组编码器
├── ByteArrayDecoder.java             # 字节数组解码器
├── StringEncoder.java                # 字符串编码器
├── StringDecoder.java                # 字符串解码器
├── Base64Encoder.java                # Base64 编码器
├── Base64Decoder.java                # Base64 解码器
└── ...
```

### SSL/TLS

```
src/main/java/io/netty/handler/ssl/
├── SslHandler.java                   # SSL 处理器
├── SslContext.java                   # SSL 上下文
├── SslContextBuilder.java            # SSL 上下文构建器
├── ApplicationProtocolConfig.java    # 应用层协议配置（ALPN）
├── ApplicationProtocolNegotiator.java # 应用层协议协商
└── ...
```

### 日志

```
src/main/java/io/netty/handler/logging/
├── LoggingHandler.java               # 日志处理器
└── LogLevel.java                     # 日志级别
```

### 流处理

```
src/main/java/io/netty/handler/stream/
├── ChunkedWriteHandler.java          # 分块写入处理器
├── ChunkedInput.java                 # 分块输入接口
├── ChunkedFile.java                  # 分块文件
├── ChunkedNioFile.java               # NIO 分块文件
└── ChunkedStream.java                # 分块流
```

---

## 下一步建议

- 查看 `IdleStateHandler` 了解空闲检测实现
- 阅读 `ChannelTrafficShapingHandler` 了解流量整形算法
- 查看 `SslHandler` 了解 SSL/TLS 实现
- 运行 `ReadTimeoutHandlerTest` 了解超时行为
- 查看 `ChunkedWriteHandler` 了解大文件传输
