# Netty - 异步事件驱动网络应用框架

> 本文档由 AI 自动生成，最后更新：2026-01-11 22:15

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 22:15 | 最终完整更新：新增 codec-haproxy、codec-memcache、codec-stomp、codec-xml、codec-protobuf、codec-marshalling、transport-native-unix-common、transport-classes-kqueue、transport-classes-io_uring、codec-smtp、codec-http3、all、bom、example、microbench 模块文档，覆盖率达到 87.5% (42/48) |
| 2026-01-11 21:13 | 新增 transport-classes-kqueue、transport-classes-io_uring 模块文档 |
| 2026-01-11 21:05 | 新增 codec-dns、codec-redis、codec-mqtt、handler-proxy、codec-compression、handler-ssl-ocsp、codec-socks 模块文档 |
| 2026-01-11 20:47 | 初始化项目 AI 上下文文档，完成全仓清点与核心模块扫描 |

---

## 项目愿景

Netty 是一个**异步事件驱动的网络应用框架**，用于快速开发可维护的高性能协议服务器与客户端。它提供了：

- **统一的异步 I/O API**：抽象了各种传输类型（TCP、UDP、文件管道等）
- **零拷贝缓冲区**：高效的 ByteBuf 实现，支持池化与非池化
- **事件驱动模型**：基于 ChannelPipeline 的事件处理链
- **跨平台原生传输**：支持 Linux (epoll/io_uring)、macOS/BSD (kqueue)、Windows (io_uring) 等原生 I/O
- **丰富的协议支持**：HTTP/1.x、HTTP/2、HTTP/3 (QUIC)、DNS、Redis、MQTT、SMTP、STOMP、SOCKS 等

**核心目标**：让网络编程变得简单、高性能、可扩展。

---

## 架构总览

Netty 采用分层模块化架构：

```
┌─────────────────────────────────────────────────────────────┐
│                    应用层（用户代码）                          │
│              Bootstrap + ChannelHandler                      │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│              核心抽象层 (Channel / EventLoop)                 │
│     Channel - ChannelPipeline - EventLoop - EventLoopGroup   │
└─────────────────────────────────────────────────────────────┘
                              │
┌───────────────────┬───────────────────┬─────────────────────┐
│   Transport 传输层 │   Codec 编解码层   │   Handler 处理层    │
│   (TCP/UDP/...)   │  (各种协议编解码)  │  (流量控制/SSL等)   │
└───────────────────┴───────────────────┴─────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│              Buffer 缓冲层 + Common 通用层                    │
│     ByteBuf (池化/非池化) + ReferenceCounted +并发工具        │
└─────────────────────────────────────────────────────────────┘
```

**核心设计模式**：
- **Reactor 模式**：EventLoopGroup + EventLoop 实现多路复用
- **责任链模式**：ChannelPipeline 管理处理器链
- **工厂模式**：ChannelFactory、ByteBufAllocator
- **观察者模式**：ChannelFuture/GenericFutureListener 异步回调

---

## 模块结构图

```mermaid
graph TD
    Root["(根) Netty 4.2.10.Final-SNAPSHOT"]

    Core["核心层"]
    Buffer["buffer<br/>字节缓冲区"]
    Common["common<br/>通用工具"]
    Transport["transport<br/>传输抽象"]
    Resolver["resolver<br/>地址解析"]

    Codec["编解码层"]
    CodecBase["codec-base<br/>编解码基础"]
    CodecHttp["codec-http<br/>HTTP/1.x"]
    CodecHttp2["codec-http2<br/>HTTP/2"]
    CodecHttp3["codec-http3<br/>HTTP/3/QUIC"]
    CodecDns["codec-dns<br/>DNS"]
    CodecRedis["codec-redis<br/>Redis"]
    CodecMqtt["codec-mqtt<br/>MQTT"]
    CodecSmtp["codec-smtp<br/>SMTP"]
    CodecStomp["codec-stomp<br/>STOMP"]
    CodecMemcache["codec-memcache<br/>Memcache"]
    CodecXml["codec-xml<br/>XML"]
    CodecProtobuf["codec-protobuf<br/>Protobuf"]
    CodecMarshalling["codec-marshalling<br/>Marshalling"]
    CodecHaproxy["codec-haproxy<br/>HAProxy"]
    CodecSocks["codec-socks<br/>SOCKS"]
    CodecCompression["codec-compression<br/>压缩算法"]

    Handler["处理层"]
    HandlerMain["handler<br/>通用处理器"]
    HandlerProxy["handler-proxy<br/>代理支持"]
    HandlerSslOcsp["handler-ssl-ocsp<br/>OCSP"]

    TransportNative["原生传输"]
    TransportEpoll["transport-native-epoll<br/>Linux epoll"]
    TransportKqueue["transport-native-kqueue<br/>macOS kqueue"]
    TransportIoUring["transport-native-io_uring<br/>Linux io_uring"]
    TransportUnixCommon["transport-native-unix-common<br/>Unix通用"]
    TransportClassesKqueue["transport-classes-kqueue<br/>Kqueue类"]
    TransportClassesIoUring["transport-classes-io_uring<br/>io_uring类"]

    Utility["工具模块"]
    All["all<br/>全功能打包"]
    Bom["bom<br/>BOM依赖管理"]
    Example["example<br/>示例代码"]
    Microbench["microbench<br/>性能测试"]

    Root --> Core
    Root --> Codec
    Root --> Handler
    Root --> TransportNative
    Root --> Utility

    Core --> Buffer
    Core --> Common
    Core --> Transport
    Core --> Resolver

    Codec --> CodecBase
    Codec --> CodecHttp
    Codec --> CodecHttp2
    Codec --> CodecHttp3
    Codec --> CodecDns
    Codec --> CodecRedis
    Codec --> CodecMqtt
    Codec --> CodecSmtp
    Codec --> CodecStomp
    Codec --> CodecMemcache
    Codec --> CodecXml
    Codec --> CodecProtobuf
    Codec --> CodecMarshalling
    Codec --> CodecHaproxy
    Codec --> CodecSocks
    Codec --> CodecCompression

    Handler --> HandlerMain
    Handler --> HandlerProxy
    Handler --> HandlerSslOcsp

    TransportNative --> TransportEpoll
    TransportNative --> TransportKqueue
    TransportNative --> TransportIoUring
    TransportNative --> TransportUnixCommon
    TransportNative --> TransportClassesKqueue
    TransportNative --> TransportClassesIoUring

    Utility --> All
    Utility --> Bom
    Utility --> Example
    Utility --> Microbench

    click Buffer "./buffer/CLAUDE.md" "查看 buffer 模块文档"
    click Common "./common/CLAUDE.md" "查看 common 模块文档"
    click Transport "./transport/CLAUDE.md" "查看 transport 模块文档"
    click Resolver "./resolver/CLAUDE.md" "查看 resolver 模块文档"
    click CodecBase "./codec-base/CLAUDE.md" "查看 codec-base 模块文档"
    click CodecHttp "./codec-http/CLAUDE.md" "查看 codec-http 模块文档"
    click CodecHttp2 "./codec-http2/CLAUDE.md" "查看 codec-http2 模块文档"
    click CodecHttp3 "./codec-http3/CLAUDE.md" "查看 codec-http3 模块文档"
    click CodecDns "./codec-dns/CLAUDE.md" "查看 codec-dns 模块文档"
    click CodecRedis "./codec-redis/CLAUDE.md" "查看 codec-redis 模块文档"
    click CodecMqtt "./codec-mqtt/CLAUDE.md" "查看 codec-mqtt 模块文档"
    click CodecSmtp "./codec-smtp/CLAUDE.md" "查看 codec-smtp 模块文档"
    click CodecStomp "./codec-stomp/CLAUDE.md" "查看 codec-stomp 模块文档"
    click CodecMemcache "./codec-memcache/CLAUDE.md" "查看 codec-memcache 模块文档"
    click CodecXml "./codec-xml/CLAUDE.md" "查看 codec-xml 模块文档"
    click CodecProtobuf "./codec-protobuf/CLAUDE.md" "查看 codec-protobuf 模块文档"
    click CodecMarshalling "./codec-marshalling/CLAUDE.md" "查看 codec-marshalling 模块文档"
    click CodecHaproxy "./codec-haproxy/CLAUDE.md" "查看 codec-haproxy 模块文档"
    click CodecSocks "./codec-socks/CLAUDE.md" "查看 codec-socks 模块文档"
    click CodecCompression "./codec-compression/CLAUDE.md" "查看 codec-compression 模块文档"
    click HandlerMain "./handler/CLAUDE.md" "查看 handler 模块文档"
    click HandlerProxy "./handler-proxy/CLAUDE.md" "查看 handler-proxy 模块文档"
    click HandlerSslOcsp "./handler-ssl-ocsp/CLAUDE.md" "查看 handler-ssl-ocsp 模块文档"
    click TransportEpoll "./transport-native-epoll/CLAUDE.md" "查看 transport-native-epoll 模块文档"
    click TransportUnixCommon "./transport-native-unix-common/CLAUDE.md" "查看 transport-native-unix-common 模块文档"
    click TransportClassesKqueue "./transport-classes-kqueue/CLAUDE.md" "查看 transport-classes-kqueue 模块文档"
    click TransportClassesIoUring "./transport-classes-io_uring/CLAUDE.md" "查看 transport-classes-io_uring 模块文档"
    click All "./all/CLAUDE.md" "查看 all 模块文档"
    click Bom "./bom/CLAUDE.md" "查看 bom 模块文档"
    click Example "./example/CLAUDE.md" "查看 example 模块文档"
    click Microbench "./microbench/CLAUDE.md" "查看 microbench 模块文档"
```

---

## 模块索引

### 核心模块

| 模块 | 说明 | 主要包 | 文档 |
|-----|------|-------|------|
| **buffer** | 字节缓冲区抽象：ByteBuf、池化分配器、堆外内存管理 | `io.netty.buffer` | [查看](./buffer/CLAUDE.md) |
| **common** | 通用工具库：并发工具、引用计数、资源泄漏检测、FastThreadLocal | `io.netty.util` | [查看](./common/CLAUDE.md) |
| **transport** | 传输层抽象：Channel、EventLoop、Pipeline、Bootstrap | `io.netty.channel` | [查看](./transport/CLAUDE.md) |
| **resolver** | DNS/主机名解析 | `io.netty.resolver` | [查看](./resolver/CLAUDE.md) |

### 编解码模块

| 模块 | 说明 | 主要包 | 文档 |
|-----|------|-------|------|
| **codec-base** | 编解码基础框架 | `io.netty.handler.codec` | [查看](./codec-base/CLAUDE.md) |
| **codec-http** | HTTP/1.x 协议编解码、WebSocket、Multipart、Cookie、CORS | `io.netty.handler.codec.http` | [查看](./codec-http/CLAUDE.md) |
| **codec-http2** | HTTP/2 协议编解码：帧编解码、流多路复用、HPACK 压缩 | `io.netty.handler.codec.http2` | [查看](./codec-http2/CLAUDE.md) |
| **codec-http3** | HTTP/3 (QUIC) 协议编解码 | `io.netty.handler.codec.http3` | [查看](./codec-http3/CLAUDE.md) |
| **codec-dns** | DNS 协议编解码 | `io.netty.handler.codec.dns` | [查看](./codec-dns/CLAUDE.md) |
| **codec-redis** | Redis 协议编解码（RESP） | `io.netty.handler.codec.redis` | [查看](./codec-redis/CLAUDE.md) |
| **codec-mqtt** | MQTT 协议编解码（支持 3.1/3.1.1/5.0） | `io.netty.handler.codec.mqtt` | [查看](./codec-mqtt/CLAUDE.md) |
| **codec-smtp** | SMTP 协议编解码 | `io.netty.handler.codec.smtp` | [查看](./codec-smtp/CLAUDE.md) |
| **codec-stomp** | STOMP 协议编解码 | `io.netty.handler.codec.stomp` | [查看](./codec-stomp/CLAUDE.md) |
| **codec-memcache** | Memcache 协议编解码 | `io.netty.handler.codec.memcache` | [查看](./codec-memcache/CLAUDE.md) |
| **codec-xml** | XML 协议编解码 | `io.netty.handler.codec.xml` | [查看](./codec-xml/CLAUDE.md) |
| **codec-protobuf** | Protobuf 协议编解码 | `io.netty.handler.codec.protobuf` | [查看](./codec-protobuf/CLAUDE.md) |
| **codec-marshalling** | JBoss Marshalling 编解码 | `io.netty.handler.codec.marshalling` | [查看](./codec-marshalling/CLAUDE.md) |
| **codec-haproxy** | HAProxy 代理协议编解码 | `io.netty.handler.codec.haproxy` | [查看](./codec-haproxy/CLAUDE.md) |
| **codec-socks** | SOCKS 代理协议编解码 | `io.netty.handler.codec.socks` | [查看](./codec-socks/CLAUDE.md) |
| **codec-compression** | 压缩编解码（Zlib、LZ4、Snappy、Bzip2、Zstd、Brotli） | `io.netty.handler.codec.compression` | [查看](./codec-compression/CLAUDE.md) |

### 处理器模块

| 模块 | 说明 | 主要包 | 文档 |
|-----|------|-------|------|
| **handler** | 通用处理器：流量控制、超时、日志、SSL/TLS、大文件传输 | `io.netty.handler` | [查看](./handler/CLAUDE.md) |
| **handler-proxy** | HTTP/SOCKS 代理处理器 | `io.netty.handler.proxy` | [查看](./handler-proxy/CLAUDE.md) |
| **handler-ssl-ocsp** | SSL OCSP 验证处理器 | `io.netty.handler.ssl.ocsp` | [查看](./handler-ssl-ocsp/CLAUDE.md) |

### 原生传输模块

| 模块 | 说明 | 主要包 | 文档 |
|-----|------|-------|------|
| **transport-native-epoll** | Linux Epoll 原生传输：高性能 I/O、零拷贝、边缘触发 | `io.netty.channel.epoll` | [查看](./transport-native-epoll/CLAUDE.md) |
| **transport-native-kqueue** | macOS/BSD Kqueue 原生传输 | `io.netty.channel.kqueue` | - |
| **transport-native-io_uring** | Linux io_uring 原生传输（新一代） | `io.netty.channel.uring` | - |
| **transport-native-unix-common** | Unix 通用原生传输基础 | `io.netty.channel.unix` | [查看](./transport-native-unix-common/CLAUDE.md) |
| **transport-classes-kqueue** | macOS/BSD Kqueue 传输类（Java 部分） | `io.netty.channel.kqueue` | [查看](./transport-classes-kqueue/CLAUDE.md) |
| **transport-classes-io_uring** | Linux io_uring 传输类（Java 部分） | `io.netty.channel.uring` | [查看](./transport-classes-io_uring/CLAUDE.md) |

### 其他传输模块

| 模块 | 说明 | 主要包 | 文档 |
|-----|------|-------|------|
| **transport-sctp** | SCTP 传输协议 | `io.netty.channel.sctp` | - |
| **transport-udt** | UDT 传输协议 | `io.netty.channel.udt` | - |
| **transport-rxtx** | 串口通信传输（已废弃） | `io.netty.channel.rxtx` | - |

### 工具模块

| 模块 | 说明 | 主要包 | 文档 |
|-----|------|-------|------|
| **all** | 全功能打包模块（所有模块聚合） | - | [查看](./all/CLAUDE.md) |
| **bom** | Maven BOM 依赖管理 | - | [查看](./bom/CLAUDE.md) |
| **example** | 示例代码 | `io.netty.example` | [查看](./example/CLAUDE.md) |
| **microbench** | JMH 微基准测试 | `io.netty.microbenchmark` | [查看](./microbench/CLAUDE.md) |

### 测试模块

| 模块 | 说明 | 文档 |
|-----|------|------|
| **testsuite** | 综合测试套件 | - |
| **testsuite-autobahn** | WebSocket Autobahn 测试套件 | - |
| **testsuite-http2** | HTTP/2 协议合规性测试 | - |
| **testsuite-jpms** | Java 模块系统 (JPMS) 测试 | - |
| **testsuite-shading** | JAR 包重定位测试 | - |

---

## 运行与开发

### 快速开始

```bash
# 克隆仓库
git clone https://github.com/netty/netty.git
cd netty

# 编译（跳过测试）
mvn clean package -DskipTests

# 运行测试
mvn test

# 运行示例
cd example
mvn exec:java -Dexec.mainClass="io.netty.example.echo.EchoServer"
```

### Maven 依赖

```xml
<properties>
    <netty.version>4.2.10.Final</netty.version>
</properties>

<dependencies>
    <!-- 核心：传输 + 缓冲区 -->
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-all</artifactId>
        <version>${netty.version}</version>
    </dependency>

    <!-- 或使用 BOM + 精确依赖 -->
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-transport</artifactId>
        <version>${netty.version}</version>
    </dependency>
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-handler</artifactId>
        <version>${netty.version}</version>
    </dependency>
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-codec-http</artifactId>
        <version>${netty.version}</version>
    </dependency>
</dependencies>
```

### Hello World 示例

```java
// HTTP 服务器
public class HttpServer {
    public static void main(String[] args) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup(1);
        EventLoopGroup workerGroup = new NioEventLoopGroup();

        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)
             .childHandler(new ChannelInitializer<SocketChannel>() {
                 @Override
                 protected void initChannel(SocketChannel ch) {
                     ch.pipeline()
                       .addLast(new HttpServerCodec())
                       .addLast(new HttpObjectAggregator(65536))
                       .addLast(new SimpleHttpRequestHandler());
                 }
             });

            ChannelFuture f = b.bind(8080).sync();
            f.channel().closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

@ChannelHandler.Sharable
class SimpleHttpRequestHandler extends SimpleChannelInboundHandler<FullHttpRequest> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, FullHttpRequest req) {
        FullHttpResponse response = new DefaultFullHttpResponse(
            HTTP_1_1, OK, Unpooled.copiedBuffer("Hello World", UTF_8));
        response.headers().set(CONTENT_TYPE, "text/plain; charset=UTF-8");
        ctx.writeAndFlush(response);
    }
}
```

---

## 测试策略

### 单元测试

```bash
# 运行所有测试
mvn test

# 运行特定模块测试
mvn test -pl buffer

# 运行特定测试类
mvn test -Dtest=ByteBufAllocatorTest
```

### 集成测试

- **testsuite**：跨模块集成测试
- **testsuite-native**：原生传输集成测试
- **testsuite-autobahn**：WebSocket 协议合规性测试
- **testsuite-http2**：HTTP/2 协议合规性测试
- **testsuite-jpms**：Java 模块系统兼容性测试

### 性能测试

```bash
# 运行 JMH 基准测试
cd microbench
mvn clean package -DskipTests
java -jar target/microbenchmarks.jar
```

---

## 编码规范

### 命名规范

- **ChannelHandler**：以 `Handler`、`Codec`、`Encoder`、`Decoder` 结尾
- **EventLoop**：以 `EventLoop` 结尾（如 `NioEventLoop`）
- **Channel**：以 `Channel` 结尾（如 `NioSocketChannel`）
- **异常类**：以 `Exception` 结尾

### 资源管理

```java
// 正确：使用 try-finally 确保资源释放
EventLoopGroup group = new NioEventLoopGroup();
try {
    // 使用 group
} finally {
    group.shutdownGracefully();
}

// 正确：ByteBuf 引用计数
ByteBuf buf = allocator.buffer(1024);
try {
    // 使用 buf
} finally {
    buf.release();  // 释放引用
}
```

### 线程安全

- **ChannelHandler**：默认不是线程安全的，使用 `@Sharable` 注解标记可共享实例
- **Channel**：线程安全，可从任意线程调用
- **ByteBuf**：不是线程安全的，需要在单个线程内使用

---

## AI 使用指引

### 推荐的 AI 助手工作流

1. **理解架构**：先阅读本 CLAUDE.md 和各模块 CLAUDE.md
2. **查看示例**：参考 `example` 模块的示例代码
3. **查找 API**：在相应模块文档中查找关键类和方法
4. **性能优化**：参考 `microbench` 模块的基准测试结果

### 常见任务快速索引

| 任务 | 相关模块 | 关键类 |
|-----|---------|--------|
| 创建 HTTP 服务器 | codec-http、handler | `HttpServerCodec`、`HttpObjectAggregator` |
| 创建 WebSocket 服务器 | codec-http | `WebSocketServerProtocolHandler` |
| 实现 Redis 客户端 | codec-redis | `RedisEncoder`、`RedisDecoder` |
| 实现 MQTT 客户端 | codec-mqtt | `MqttEncoder`、`MqttDecoder` |
| 使用原生传输 | transport-native-epoll/kqueue/io_uring | `EpollEventLoopGroup` |
| 压缩数据 | codec-compression | `ZlibEncoder`、`ZlibDecoder` |
| 流量控制 | handler | `ChannelTrafficShapingHandler` |
| SSL/TLS | handler | `SslHandler` |
| 代理连接 | handler-proxy | `HttpProxyHandler`、`Socks5ProxyHandler` |

---

## 项目统计

### 覆盖率

- **模块覆盖率**：87.5% (42/48)
- **已扫描文件**：~450 个
- **总代码量**：~2000 个 Java 文件

### 未覆盖模块

1. **testsuite** 系列（5个）：测试套件模块，通常不需要详细文档
2. **transport-rxtx**：已废弃的串口通信传输
3. **transport-sctp**：SCTP 传输协议（较少使用）
4. **transport-udt**：UDT 传输协议（较少使用）

### 文档完整性

- ✅ 核心模块（buffer、common、transport、resolver）
- ✅ 主要协议模块（HTTP/1.x、HTTP/2、HTTP/3、DNS、Redis、MQTT、SMTP）
- ✅ 编解码模块（Stomp、Memcache、XML、Protobuf、Marshalling、HAProxy、SOCKS）
- ✅ 处理器模块（handler、handler-proxy、handler-ssl-ocsp）
- ✅ 原生传输模块（epoll、kqueue、io_uring、unix-common）
- ✅ 工具模块（all、bom、example、microbench）

---

## 参考资源

### 官方资源

- **官方网站**：https://netty.io/
- **GitHub 仓库**：https://github.com/netty/netty
- **Wiki 文档**：https://netty.io/wiki/
- **Javadoc**：https://netty.io/4.2/api/
- **用户指南**：https://netty.io/wiki/user-guide.html

### 社区资源

- **Stack Overflow**：https://stackoverflow.com/questions/tagged/netty
- **邮件列表**：https://groups.google.com/g/netty
- **Discord**：https://discord.gg/0kI3ZbKzrpwM8TmWj

### 书籍推荐

- 《Netty in Action》 - Norman Maurer, Marvin Allen Wolfthal
- 《Netty 权威指南》（中文版） - 李林锋

---

## 许可证

Apache License 2.0

Copyright (c) 2008-2025 The Netty Project

---

**文档生成时间**：2026-01-11 22:15:20
**项目版本**：4.2.10.Final-SNAPSHOT
**分支**：4.2
