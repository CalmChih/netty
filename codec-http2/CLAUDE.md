# Codec-HTTP2 模块 - HTTP/2 协议编解码

[根目录](../CLAUDE.md) > **codec-http2**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供 HTTP/2 协议的完整编解码支持，包括：
- **HTTP/2 帧编解码**：DATA、HEADERS、SETTINGS、PING 等
- **流管理**：流多路复用、优先级、流控制
- **HPACK 压缩**：HTTP/2 头压缩
- **服务器推送**：Server Push 支持
- **连接协商**：ALPN 升级协商

---

## 入口与启动

### HTTP/2 服务器配置

```java
// 配置 SSL/TLS（HTTP/2 需要 TLS）
SslContext sslCtx = SslContextBuilder.forServer(certFile, keyFile)
    .protocols("TLSv1.2", "TLSv1.3")
    .applicationProtocolConfig(new ApplicationProtocolConfig(
        ApplicationProtocolConfig.Protocol.ALPN,
        ApplicationProtocolConfig.SelectorFailureBehavior.NO_ADVERTISE,
        ApplicationProtocolConfig.SelectedListenerFailureBehavior.ACCEPT,
        ApplicationProtocolNames.HTTP_2,
        ApplicationProtocolNames.HTTP_1_1
    ))
    .build();

// ServerBootstrap 配置
ServerBootstrap b = new ServerBootstrap();
b.group(bossGroup, workerGroup)
 .channel(NioServerSocketChannel.class)
 .childHandler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         if (sslCtx != null) {
             ch.pipeline().addLast(sslCtx.newHandler(ch.alloc()));
             // 根据协商结果添加 HTTP/2 或 HTTP/1.1
             ch.pipeline().addLast(new ApplicationProtocolNegotiationHandler("") {
                 @Override
                 protected void configurePipeline(ChannelHandlerContext ctx, String protocol) {
                     if (ApplicationProtocolNames.HTTP_2.equals(protocol)) {
                         configureHttp2(ctx);
                     } else {
                         configureHttp1(ctx);
                     }
                 }
             });
         }
     }
 });

private void configureHttp2(ChannelHandlerContext ctx) {
    Http2FrameCodecBuilder http2FrameCodec = Http2FrameCodecBuilder.forServer();
    ctx.pipeline().addLast(http2FrameCodec.build());
    ctx.pipeline().addLast(new Http2MultiplexHandler(new Http2ServerEventHandler()));
}
```

### HTTP/2 客户端配置

```java
// 客户端 SSL 配置
SslContext sslCtx = SslContextBuilder.forClient()
    .applicationProtocolConfig(new ApplicationProtocolConfig(
        ApplicationProtocolConfig.Protocol.ALPN,
        ApplicationProtocolConfig.SelectorFailureBehavior.NO_ADVERTISE,
        ApplicationProtocolConfig.SelectedListenerFailureBehavior.ACCEPT,
        ApplicationProtocolNames.HTTP_2,
        ApplicationProtocolNames.HTTP_1_1
    ))
    .build();

// Bootstrap 配置
Bootstrap b = new Bootstrap();
b.group(group)
 .channel(NioSocketChannel.class)
 .handler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         ch.pipeline().addLast(sslCtx.newHandler(ch.alloc(), host, port));
         ch.pipeline().addLast(new ApplicationProtocolNegotiationHandler("") {
             @Override
             protected void configurePipeline(ChannelHandlerContext ctx, String protocol) {
                 if (ApplicationProtocolNames.HTTP_2.equals(protocol)) {
                     Http2FrameCodecBuilder http2FrameCodec = Http2FrameCodecBuilder.forClient();
                     ctx.pipeline().addLast(http2FrameCodec.build());
                     ctx.pipeline().addLast(new Http2MultiplexHandler(new Http2ClientEventHandler()));
                 } else {
                     ctx.pipeline().addLast(new HttpClientCodec());
                     ctx.pipeline().addLast(new HttpClientHandler());
                 }
             }
         });
     }
 });
```

---

## 对外接口

### HTTP/2 帧类型

```java
// HTTP/2 帧接口
interface Http2Frame {
    String name();
    int stream();
}

// DATA 帧（数据帧）
class Http2DataFrame implements Http2Frame {
    ByteBuf content();
    boolean endOfStream();
    int padding();
}

// HEADERS 帧（头帧）
class Http2HeadersFrame implements Http2Frame {
    Http2Headers headers();
    int streamDependency();
    short weight();
    boolean exclusive();
    boolean endOfStream();
}

// SETTINGS 帧（设置帧）
class Http2SettingsFrame implements Http2Frame {
    Http2Settings settings();
}

// PING 帧（Ping 帧）
class Http2PingFrame implements Http2Frame {
    ByteBuf content();
    boolean ack();
}

// RST_STREAM 帧（重置流帧）
class Http2ResetFrame implements Http2Frame {
    long errorCode();
}

// GO_AWAY 帧（Goaway 帧）
class Http2GoAwayFrame implements Http2Frame {
    int lastStreamId();
    long errorCode();
    ByteBuf content();
}
```

### Http2Headers

```java
interface Http2Headers {
    // 获取头
    CharSequence get(CharSequence name);
    CharSequence get(CharSequence name, CharSequence defaultValue);
    List<CharSequence> getAll(CharSequence name);

    // 设置头
    Http2Headers set(CharSequence name, CharSequence value);
    Http2Headers set(CharSequence name, Iterable<? extends CharSequence> values);

    // 伪头字段（HTTP/2 特有）
    CharSequence scheme();
    CharSequence method();
    CharSequence path();
    CharSequence authority();
    CharSequence status();

    // HTTP/2 常用头
    Http2Headers authority(String authority);
    Http2Headers method(HttpMethod method);
    Http2Headers path(String path);
    Http2Headers scheme(String scheme);
    Http2Headers status(HttpResponseStatus status);
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-http2</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具
- `netty-buffer` - 字节缓冲区
- `netty-transport` - 传输层
- `netty-codec` - 编解码基础
- `netty-handler` - 处理器

### Http2FrameCodecBuilder 配置

```java
Http2FrameCodecBuilder builder = Http2FrameCodecBuilder.forServer();

// 初始设置
builder.initialSettings(new Http2Settings()
    .maxConcurrentStreams(100L)           // 最大并发流
    .maxFrameSize(64 * 1024)              // 最大帧大小（64KB）
    .maxHeaderListSize(8192)              // 最大头列表大小
    .initialWindowSize(65535)             // 初始窗口大小
    .pushEnabled(true)                    // 启用服务器推送
);

// 流控
builder.initialHuffmanDecodeCapacity(256);  // Huffman 解码容量
builder.frameLogger(new Http2FrameLogger(LogLevel.DEBUG));  // 帧日志

// 构建编解码器
Http2FrameCodec codec = builder.build();
```

---

## 数据模型

### HTTP/2 二进制帧格式

```
+-----------------------------------------------+
|                 Length (24)                   |
+---------------+---------------+---------------+
|   Type (8)    |   Flags (8)   |
+-+-------------+---------------+-------------------------------+
|R|                 Stream Identifier (31)                      |
+=+=============================================================+
|                     Frame Payload (0...)                      |
+---------------------------------------------------------------+

Length: 帧负载长度（不包括 9 字节头）
Type: 帧类型（DATA, HEADERS, SETTINGS, PING, etc.）
Flags: 帧标志
R: 保留位
Stream Identifier: 流标识符
```

### HTTP/2 流状态

```
+-----------+                         +-----------+
|   idle    | --> (发送/接收头) -->   |   open    |
|  (空闲)   |                         |  (打开)   |
+-----------+                         +-----------+
     ^                                      |
     |                                      | (发送/接收 RST_STREAM)
     |                                      v
     |           (发送/接收 RST_STREAM) +-----------+
     +------------------------------------|  closed   |
                                          |  (关闭)   |
                                          +-----------+
```

### HTTP/2 连接与流

```
Connection (连接)
├── Stream 1 (HTTP/2 流 1)
│   ├── StreamState (状态)
│   ├── SendWindow (发送窗口)
│   ├── ReceiveWindow (接收窗口)
│   └── Priority (优先级)
├── Stream 3 (HTTP/2 流 3)
│   └── ...
├── Stream 5 (HTTP/2 流 5)
│   └── ...
└── Settings (连接设置)
    ├── maxConcurrentStreams
    ├── maxFrameSize
    ├── initialWindowSize
    └── ...
```

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/handler/codec/http2/
├── Http2FrameCodecBuilderTest.java       # 帧编解码器测试
├── Http2FrameCodecTest.java              # 帧编解码测试
├── Http2MultiplexHandlerTest.java        # 多路复用测试
├── Http2ConnectionHandlerTest.java       # 连接处理器测试
├── Http2ServerHandlerTest.java           # 服务端处理器测试
├── Http2ClientHandlerTest.java           # 客户端处理器测试
├── Http2TestUtil.java                    # 测试工具
└── hpack/                                 # HPACK 压缩测试
    ├── HpackTest.java
    └── ...
```

### 测试类别

- **帧测试**：各种帧类型的编解码
- **流测试**：流创建、关闭、重置
- **优先级测试**：流依赖、权重
- **流控测试**：窗口大小、流量控制
- **HPACK 测试**：头压缩解压正确性
- **互操作测试**：与其他实现的兼容性

---

## 常见问题 (FAQ)

### Q1: HTTP/1.1 与 HTTP/2 的主要区别？

A:
- **二进制协议**：HTTP/2 使用二进制帧而非文本
- **多路复用**：单个连接可并发多个请求
- **头压缩**：HPACK 减少头大小
- **服务器推送**：服务器可主动推送资源
- **流优先级**：支持依赖关系和权重

### Q2: HTTP/2 必须使用 HTTPS 吗？

A:
- 浏览器实现要求 HTTP/2 必须使用 HTTPS（h2）
- 非 TLS 场景可使用 `h2c`（HTTP/2 Cleartext），通过升级协商
- 生产环境强烈建议使用 HTTPS

### Q3: 如何实现服务器推送？

A:
```java
// Http2ServerEventHandler 中
@Override
public void channelRead(ChannelHandlerContext ctx, Http2HeadersFrame headersFrame) {
    int streamId = headersFrame.stream();

    // 处理原始请求
    sendResponse(ctx, streamId, headersFrame.headers());

    // 推送资源
    int pushStreamId = nextStreamId();
    Http2Headers pushHeaders = new DefaultHttp2Headers()
        .path("/pushed-resource.js")
        .scheme("https")
        .authority("example.com")
        .method(HttpMethod.GET.asciiName());

    Http2FrameStream pushStream = new DefaultHttp2FrameStream(pushStreamId);
    ctx.write(new Http2PushPromiseFrame(headersFrame.stream(), pushStream, pushHeaders));

    // 发送推送内容
    ctx.write(new Http2DataFrame(pushStream, Unpooled.copiedBuffer(content, UTF_8), true));
}
```

### Q4: 如何处理流控？

A:
```java
// 发送数据前检查窗口
int writableBytes = stream().writableBytes();
if (writableBytes == 0) {
    // 等待窗口更新
    stream().writeQueue().add(data);
    return;
}

// 分块发送大文件
int chunkSize = Math.min(data.readableBytes(), writableBytes);
ctx.write(new Http2DataFrame(stream.id(), data.retainedSlice(chunkSize), false));
```

---

## 相关文件清单

### 核心 API

```
src/main/java/io/netty/handler/codec/http2/
├── Http2FrameCodec.java                # 帧 API 编解码器
├── Http2FrameCodecBuilder.java         # 编解码器构建器
├── Http2MultiplexHandler.java          # 多路复用处理器
├── Http2ConnectionHandler.java         # 连接处理器
├── Http2ServerUpgradeCodec.java        # 服务器升级编解码器
├── Http2ClientUpgradeCodec.java        # 客户端升级编解码器
└── ...
```

### 帧类型

```
src/main/java/io/netty/handler/codec/http2/
├── Http2DataFrame.java                 # DATA 帧
├── Http2HeadersFrame.java              # HEADERS 帧
├── Http2SettingsFrame.java             # SETTINGS 帧
├── Http2PingFrame.java                 # PING 帧
├── Http2ResetFrame.java                # RST_STREAM 帧
├── Http2GoAwayFrame.java               # GO_AWAY 帧
├── Http2WindowUpdateFrame.java         # WINDOW_UPDATE 帧
├── Http2PushPromiseFrame.java          # PUSH_PROMISE 帧
├── Http2PriorityFrame.java             # PRIORITY 帧
└── Http2Frame.java                     # 帧接口
```

### HTTP/2 头

```
src/main/java/io/netty/handler/codec/http2/
├── Http2Headers.java                   # HTTP/2 头接口
├── DefaultHttp2Headers.java            # 默认实现
├── ReadOnlyHttp2Headers.java           # 只读实现
├── EmptyHttp2Headers.java              # 空实现
├── Http2HeadersEncoder.java            # 头编码器
├── Http2HeadersDecoder.java            # 头解码器
└── ...
```

### HPACK 压缩

```
src/main/java/io/netty/handler/codec/http2/
├── hpack/
│   ├── HpackEncoder.java               # HPACK 编码器
│   ├── HpackDecoder.java               # HPACK 解码器
│   ├── HpackDynamicTable.java          # 动态表
│   ├── HpackStaticTable.java           # 静态表
│   ├── HpackHeaderField.java           # 头字段
│   └── HpackUtil.java                  # HPACK 工具
```

---

## 下一步建议

- 查看 `Http2FrameCodec` 了解帧编解码实现
- 阅读 `HpackEncoder`/`HpackDecoder` 了解头压缩
- 查看 `Http2MultiplexHandler` 了解流多路复用
- 运行 `Http2FrameCodecTest` 了解编解码行为
- 阅读 HTTP/2 规范 (RFC 7540)
