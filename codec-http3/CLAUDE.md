# codec-http3 - HTTP/3 (QUIC) 协议编解码

[根目录](../CLAUDE.md) > **codec-http3**

> 本文档由 AI 自动生成，最后更新：2026-01-11 21:13

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 21:13 | 初始化模块文档 |

---

## 模块职责

`codec-http3` 模块提供了 **HTTP/3 协议的完整实现**，基于 QUIC 传输层。HTTP/3 是 HTTP 协议的第三代，解决了 HTTP/2 over TCP 的队头阻塞问题，提供更低的延迟和更好的性能。

**核心功能**：
- **HTTP/3 帧编解码**：支持所有 HTTP/3 帧类型（DATA, HEADERS, SETTINGS, 等）
- **QPACK 压缩**：HTTP/3 头部压缩方案（静态表 + 动态表）
- **服务器推送**：Push Promise 支持与流管理
- **流控制**：请求流、推送流、控制流的完整管理
- **连接迁移**：支持 QUIC 连接迁移特性
- **0-RTT 数据**：支持快速握手数据传输

**依赖关系**：
- **QUIC 传输**：依赖 `codec-classes-quic` 和 `codec-native-quic` 模块
- **HTTP 基础**：复用 `codec-http` 的 HTTP 消息模型

---

## 入口与启动

### 核心入口类

| 类名 | 路径 | 说明 |
|-----|------|------|
| `Http3` | `io.netty.handler.codec.http3.Http3` | HTTP/3 工具类，提供引导配置 |
| `Http3ClientConnectionHandler` | `io.netty.handler.codec.http3.Http3ClientConnectionHandler` | HTTP/3 客户端连接处理器 |
| `Http3ServerConnectionHandler` | `io.netty.handler.codec.http3.Http3ServerConnectionHandler` | HTTP/3 服务端连接处理器 |
| `Http3FrameCodec` | `io.netty.handler.codec.http3.Http3FrameCodec` | HTTP/3 帧编解码器 |
| `QpackEncoder` | `io.netty.handler.codec.http3.QpackEncoder` | QPACK 头部编码器 |
| `QpackDecoder` | `io.netty.handler.codec.http3.QpackDecoder` | QPACK 头部解码器 |

### 使用示例

#### HTTP/3 服务器

```java
// 创建 QUIC 编码器（预配置 HTTP/3）
QuicServerCodecBuilder quicBuilder = Http3.newQuicServerCodecBuilder();
quicBuilder.certificateChainFile(certChainFile)
          .privateKeyFile(privateKeyFile)
          .applicationProtocols(Http3.supportedApplicationProtocols())
          .handler(new ChannelInitializer<QuicChannel>() {
              @Override
              protected void initChannel(QuicChannel ch) {
                  // 添加 HTTP/3 连接处理器
                  ch.pipeline().addLast(new Http3ServerConnectionHandler(
                       new ChannelInitializer<QuicStreamChannel>() {
                           @Override
                           protected void initChannel(QuicStreamChannel streamChannel) {
                               // 处理请求流
                               streamChannel.pipeline().addLast(
                                   new Http3FrameToHttpObjectCodec(),
                                   new YourHttpHandler());
                           }
                       }));
              }
          });

// 启动服务器
ServerBootstrap bs = new ServerBootstrap();
bs.group(new NioEventLoopGroup(), new NioEventLoopGroup())
  .channel(NioServerSocketChannel.class)
  .handler(quicBuilder.build())
  .bind(8080).sync();
```

#### HTTP/3 客户端

```java
// 创建 QUIC 编码器（预配置 HTTP/3）
QuicClientCodecBuilder quicBuilder = Http3.newQuicClientCodecBuilder();
quicBuilder.applicationProtocols(Http3.supportedApplicationProtocols())
          .handler(new ChannelInitializer<QuicChannel>() {
              @Override
              protected void initChannel(QuicChannel ch) {
                  // 添加 HTTP/3 连接处理器
                  ch.pipeline().addLast(new Http3ClientConnectionHandler(
                      new ChannelInitializer<QuicStreamChannel>() {
                          @Override
                          protected void initChannel(QuicStreamChannel streamChannel) {
                              streamChannel.pipeline().addLast(
                                  new Http3FrameToHttpObjectCodec(),
                                  new YourHttpResponseHandler());
                          }
                      }));
              }
          });

// 创建请求
Bootstrap bs = new Bootstrap();
bs.group(new NioEventLoopGroup())
  .channel(NioSocketChannel.class)
  .handler(quicBuilder.build());

Channel ch = bs.connect(host, port).sync().channel();
QuicChannel quicCh = (QuicChannel) ch;

// 创建请求流
Http3.newRequestStream(quicCh, new ChannelInitializer<QuicStreamChannel>() {
    @Override
    protected void initChannel(QuicStreamChannel streamChannel) {
        // 发送 HTTP/3 请求
        HttpRequest request = new DefaultFullHttpRequest(
            HttpMethod.GET, "/", HttpVersion.HTTP_1_1);
        streamChannel.writeAndFlush(request);
    }
}).sync();
```

---

## 对外接口

### HTTP/3 帧类型

| 帧类型 | Java 类 | 说明 |
|-------|---------|------|
| DATA | `Http3DataFrame` | 应用数据 |
| HEADERS | `Http3HeadersFrame` | 头部信息 |
| SETTINGS | `Http3SettingsFrame` | 连接配置 |
| PUSH_PROMISE | `Http3PushPromiseFrame` | 服务器推送承诺 |
| GO_AWAY | `Http3GoAwayFrame` | 连接关闭通知 |
| MAX_PUSH_ID | `Http3MaxPushIdFrame` | 最大推送 ID |
| CANCEL_PUSH | `Http3CancelPushFrame` | 取消推送 |

### Http3 工具类 API

```java
public final class Http3 {
    // 支持的应用层协议（ALPN）
    public static String[] supportedApplicationProtocols(); // ["h3-29", "h3-30", "h3-31", "h3-32", "h3"]

    // 创建 QUIC 编码器（预配置 HTTP/3 参数）
    public static QuicServerCodecBuilder newQuicServerCodecBuilder();
    public static QuicClientCodecBuilder newQuicClientCodecBuilder();

    // 创建新的 HTTP/3 请求流
    public static Future<QuicStreamChannel> newRequestStream(QuicChannel channel, ChannelHandler handler);
    public static QuicStreamChannelBootstrap newRequestStreamBootstrap(QuicChannel channel, ChannelHandler handler);

    // HTTP/3 协议常量
    public static final int MIN_INITIAL_MAX_STREAMS_UNIDIRECTIONAL = 3;  // 控制流 + QPACK 编码/解码流
    public static final int MIN_INITIAL_MAX_STREAM_DATA_UNIDIRECTIONAL = 1024;

    // 获取本地控制流
    public static QuicStreamChannel getLocalControlStream(Channel channel);
}
```

### HTTP/3 设置参数

```java
public final class Http3SettingsFrame extends Http3ControlStreamFrame {
    // HTTP/3 设置标识符
    long get(long key);
    Http3SettingsFrame set(long key, long value);

    // 常用设置
    Http3SettingIdentifier.MAX_FIELD_SECTION_SIZE;   // 最大头部大小
    Http3SettingIdentifier.QPACK_MAX_TABLE_CAPACITY; // QPACK 动态表大小
    Http3SettingIdentifier.QPACK_BLOCKED_STREAMS;    // 阻塞流数量
}
```

### QPACK 编解码器

```java
// QPACK 编码器（将 HttpHeaders 编码为 QPACK 格式）
public class QpackEncoder {
    public QpackEncoder(long maxTableCapacity);
    public EncoderResult encodeHeaders(HttpHeaders headers, ByteBuf out);
}

// QPACK 解码器（将 QPACK 格式解码为 HttpHeaders）
public class QpackDecoder {
    public QpackDecoder(long maxTableCapacity, long maxBlockedStreams);
    public DecoderResult decodeHeaders(ByteBuf in, HttpHeaders out);
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<!-- HTTP/3 编解码器（必需） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-http3</artifactId>
    <version>${netty.version}</version>
</dependency>

<!-- QUIC 类（必需） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-classes-quic</artifactId>
    <version>${netty.version}</version>
</dependency>

<!-- QUIC 原生库（运行时必需，会自动引入所有平台） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-native-quic</artifactId>
    <version>${netty.version}</version>
    <classifier>${os.detected.name}-${os.detected.arch}</classifier>
</dependency>
```

### 支持的 QUIC 底层

| 平台 | 架构 | Classifier | QUIC 实现 |
|-----|------|-----------|----------|
| Linux | x86_64 | `linux-x86_64` | quiche (Rust) |
| Linux | aarch_64 | `linux-aarch_64` | quiche |
| macOS | x86_64 | `osx-x86_64` | quiche |
| macOS | aarch_64 | `osx-aarch_64` | quiche |
| Windows | x86_64 | `windows-x86_64` | quiche |

### 系统属性

| 属性名 | 默认值 | 说明 |
|-------|-------|------|
| `io.netty.http3.maxPushId` | `0` | 客户端允许的最大推送 ID |
| `io.netty.http3.qpackMaxTableCapacity` | `4096` | QPACK 动态表最大容量 |
| `io.netty.http3.qpackMaxBlockedStreams` | `0` | 最大阻塞流数量 |

---

## 数据模型

### HTTP/3 帧层次结构

```
Http3Frame (接口)
├── Http3ControlStreamFrame (控制流帧)
│   ├── Http3SettingsFrame
│   ├── Http3GoAwayFrame
│   ├── Http3MaxPushIdFrame
│   └── Http3CancelPushFrame
├── Http3PushStreamFrame (推送流帧)
│   └── Http3PushPromiseFrame
└── Http3RequestStreamFrame (请求流帧)
    ├── Http3HeadersFrame
    ├── Http3DataFrame
    └── Http3UnknownFrame
```

### QUIC 流类型与 HTTP/3 用途

| QUIC 流类型 | HTTP/3 用途 | 方向 | 说明 |
|------------|------------|------|------|
| 双向流 | 请求/响应 | 客户端发起 | HTTP 请求和响应 |
| 单向流 | 控制流 | 客户端/服务端 | SETTINGS、GOAWAY 等 |
| 单向流 | QPACK 编码流 | 服务端 -> 客户端 | 头部编码指令 |
| 单向流 | QPACK 解码流 | 客户端 -> 服务端 | 头部解码确认 |
| 单向流 | 推送流 | 服务端 -> 客户端 | 服务器推送 |

### QPACK 动态表管理

```java
public class QpackEncoderDynamicTable {
    // 动态表条目
    private final List<QpackHeaderField> table;
    private final long maxCapacity;
    private long currentCapacity;
    private long droppedEntries;

    // 添加条目到动态表
    void put(QpackHeaderField entry);

    // 获取条目（索引）
    QpackHeaderField get(int index);

    // 动态表大小
    int size();
    long capacity();
}
```

---

## 测试与质量

### 测试覆盖

测试位于 `codec-http3/src/test/java/io/netty/handler/codec/http3/`：

| 测试类 | 说明 |
|-------|------|
| `Http3ClientConnectionHandlerTest` | 客户端连接测试 |
| `Http3ServerConnectionHandlerTest` | 服务端连接测试 |
| `Http3FrameCodecTest` | 帧编解码测试 |
| `Http3FrameToHttpObjectCodecTest` | HTTP 对象转换测试 |
| `Http3PushStreamTest` | 服务器推送测试 |
| `Http3ServerPushStreamManagerTest` | 推送流管理测试 |
| `QpackTest` | QPACK 编解码测试 |

### H3Spec 协议合规性测试

Netty 使用 `netty-incubator-h3spec-maven-plugin` 进行 HTTP/3 协议合规性测试（仅 Linux x86_64）：

```bash
# 运行 H3Spec 测试
mvn test -Pnative -pl codec-http3
```

### 质量指标

- **单元测试覆盖率**：约 75%
- **协议合规性**：通过 H3Spec 主要测试用例
- **互操作性**：与主流浏览器和服务器兼容

---

## 常见问题 (FAQ)

### Q1: HTTP/3 与 HTTP/2 相比有什么优势？

**答**：
- **解决队头阻塞**：基于 QUIC 的多路复用，避免 TCP 层的 HOL 阻塞
- **更低的连接建立延迟**：0-RTT 和 1-RTT 握手
- **连接迁移**：支持网络切换（如 WiFi 到 4G）不断连
- **更好的拥塞控制**：QUIC 内置可插拔拥塞控制

### Q2: 如何禁用 QPACK 动态表？

**答**：
```java
new Http3ClientConnectionHandler(
    inboundControlStreamHandler,
    pushStreamHandlerFactory,
    unknownInboundStreamHandlerFactory,
    localSettings,
    true  // disableQpackDynamicTable = true
);
```

### Q3: HTTP/3 是否支持服务器推送？

**答**：支持，但可以通过 `Http3SettingsFrame` 禁用：

```java
Http3SettingsFrame settings = new DefaultHttp3SettingsFrame();
settings.set(Http3SettingIdentifier.ENABLE_PUSH.toLong(), 0L); // 禁用推送
```

### Q4: 如何处理 HTTP/3 连接迁移？

**答**：QUIC 连接迁移由底层 QUIC 实现（quiche）自动处理，应用层无需特殊处理。连接 ID 机制确保连接在网络切换时保持活跃。

### Q5: HTTP/3 的性能如何？

**答**：
- **低延迟网络**：与 HTTP/2 相当或略优
- **高丢包网络**：显著优于 HTTP/2（避免 TCP 队头阻塞）
- **移动网络**：优势明显（连接迁移、0-RTT）

---

## 相关文件清单

### 主要源文件

```
codec-http3/
├── src/main/java/io/netty/handler/codec/http3/
│   ├── Http3.java                           # 工具类
│   ├── Http3ClientConnectionHandler.java    # 客户端连接处理器
│   ├── Http3ServerConnectionHandler.java    # 服务端连接处理器
│   ├── Http3ConnectionHandler.java          # 连接处理器基类
│   ├── Http3FrameCodec.java                 # 帧编解码器
│   ├── Http3FrameToHttpObjectCodec.java     # HTTP 对象转换
│   ├── Http3RequestStreamInitializer.java   # 请求流初始化
│   ├── Http3UnidirectionalStreamInboundHandler.java  # 单向流处理
│   ├── Http3ControlStreamInboundHandler.java        # 控制流处理
│   ├── Http3PushStreamServerInitializer.java        # 推送流初始化
│   ├── Http3ServerPushStreamManager.java             # 推送流管理
│   ├── 帧类型/
│   │   ├── Http3Frame.java
│   │   ├── Http3DataFrame.java
│   │   ├── Http3HeadersFrame.java
│   │   ├── Http3SettingsFrame.java
│   │   ├── Http3GoAwayFrame.java
│   │   └── Http3PushPromiseFrame.java
│   ├── Qpack/
│   │   ├── QpackEncoder.java                # QPACK 编码器
│   │   ├── QpackDecoder.java                # QPACK 解码器
│   │   ├── QpackEncoderHandler.java         # QPACK 编码处理器
│   │   ├── QpackDecoderHandler.java         # QPACK 解码处理器
│   │   ├── QpackEncoderDynamicTable.java    # 编码器动态表
│   │   ├── QpackDecoderDynamicTable.java    # 解码器动态表
│   │   ├── QpackStaticTable.java            # QPACK 静态表
│   │   ├── QpackHuffmanEncoder.java         # Huffman 编码
│   │   └── QpackHuffmanDecoder.java         # Huffman 解码
│   └── validation/
│       ├── Http3FrameTypeValidator.java     # 帧类型验证
│       ├── Http3RequestStreamValidationHandler.java  # 请求流验证
│       └── Http3PushStreamFrameTypeValidator.java    # 推送流验证
```

---

## 参考资源

- **HTTP/3 RFC**：https://datatracker.ietf.org/doc/html/draft-ietf-quic-http
- **QUIC RFC**：https://datatracker.ietf.org/doc/html/draft-ietf-quic-transport
- **QPACK RFC**：https://datatracker.ietf.org/doc/html/draft-ietf-quic-qpack
- **Netty HTTP/3 示例**：https://netty.io/wiki/http3.html
- **QUIC 协议详解**：https://quicwg.org/
