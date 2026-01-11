# Codec-HTTP 模块 - HTTP/1.x 协议编解码

[根目录](../CLAUDE.md) > **codec-http**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供 HTTP/1.x 协议的完整编解码支持，包括：
- **HTTP 消息编解码**：HttpRequest/HttpResponse、HttpContent
- **聚合支持**：FullHttpRequest、FullHttpResponse
- **压缩支持**：GZip、Deflate、Brotli
- **WebSocket**：完整 WebSocket 协议支持
- **Multipart**：文件上传支持
- **Cookie 管理**：客户端/服务端 Cookie 编解码
- **CORS 支持**：跨域资源共享

---

## 入口与启动

### 核心编解码器

```java
// HTTP 服务端编解码器
ChannelPipeline pipeline = ch.pipeline();
pipeline.addLast(new HttpServerCodec());
// 等价于：
// pipeline.addLast(new HttpRequestDecoder());
// pipeline.addLast(new HttpResponseEncoder());

// HTTP 客户端编解码器
pipeline.addLast(new HttpClientCodec());
// 等价于：
// pipeline.addLast(new HttpResponseDecoder());
// pipeline.addLast(new HttpRequestEncoder());

// HTTP 对象聚合（将 HttpContent 聚合成完整消息）
pipeline.addLast(new HttpObjectAggregator(1048576)); // 1MB

// HTTP 内容压缩
pipeline.addLast(new HttpContentCompressor());
pipeline.addLast(new HttpContentDecompressor());

// HTTP 保持连接
pipeline.addLast(new HttpServerKeepAliveHandler());
```

### 自定义 Handler 示例

```java
@ChannelHandler.Sharable
public class HttpServerHandler extends SimpleChannelInboundHandler<FullHttpRequest> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, FullHttpRequest req) {
        // 解析请求
        HttpMethod method = req.method();
        String uri = req.uri();
        HttpHeaders headers = req.headers();

        // 构建响应
        FullHttpResponse response = new DefaultFullHttpResponse(
            HTTP_1_1, OK, Unpooled.copiedBuffer("Hello World", UTF_8));
        response.headers().set(CONTENT_TYPE, "text/plain; charset=UTF-8");
        response.headers().set(CONTENT_LENGTH, response.content().readableBytes());

        // 写入响应
        ctx.writeAndFlush(response);
    }
}
```

---

## 对外接口

### HTTP 消息接口

```java
// HTTP 请求
interface HttpRequest extends HttpMessage {
    HttpMethod method();
    String uri();
    HttpRequest setMethod(HttpMethod method);
    HttpRequest setUri(String uri);
}

// HTTP 响应
interface HttpResponse extends HttpMessage {
    HttpResponseStatus status();
    HttpResponse setStatus(HttpResponseStatus status);
}

// HTTP 消息（请求/响应基类）
interface HttpMessage {
    HttpVersion protocolVersion();
    HttpHeaders headers();
    HttpContentDecoderResult decoderResult();
}

// HTTP 内容（分块传输）
interface HttpContent extends ByteBufHolder {
    HttpContent copy();
    HttpContent duplicate();
    HttpContent retainedDuplicate();
}

// 完整 HTTP 消息（头+内容）
interface FullHttpMessage extends HttpMessage {
    ByteBuf content();
    FullHttpMessage copy();
    FullHttpMessage retainedDuplicate();
}

interface FullHttpRequest extends HttpRequest, FullHttpMessage { }
interface FullHttpResponse extends HttpResponse, FullHttpMessage { }
```

### HttpHeaders 方法

```java
// 获取头
String get(CharSequence name);
String get(CharSequence name, String defaultValue);
List<String> getAll(CharSequence name);

// 设置头
HttpHeaders set(CharSequence name, Object value);
HttpHeaders set(CharSequence name, Iterable<?> values);

// 添加头
HttpHeaders add(CharSequence name, Object value);

// 删除头
HttpHeaders remove(CharSequence name);

// 检查
boolean contains(CharSequence name);
boolean isEmpty();
int size();

// 常用头访问
String contentType();
ContentLength contentLength();
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-http</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具
- `netty-buffer` - 字节缓冲区
- `netty-transport` - 传输层
- `netty-codec` - 编解码基础

### 编解码器配置

```java
// HttpRequestDecoder 配置
HttpDecoderConfig config = new HttpDecoderConfig();
config.setMaxInitialLineLength(4096);              // 初始行最大长度
config.setMaxHeaderSize(8192);                     // 头最大长度
config.setMaxChunkSize(8192);                      // 块最大长度
config.setValidateHeaders(true);                   // 验证头
config.setInitialBufferSize(128);                  // 初始缓冲区大小
config.setAllowDuplicateContentLengths(false);     // 允许重复 Content-Length

HttpRequestDecoder decoder = new HttpRequestDecoder(config);

// HttpResponseEncoder 配置（通常使用默认）
HttpResponseEncoder encoder = new HttpResponseEncoder();

// 压缩配置
HttpContentCompressor compressor = new HttpContentCompressor(
    6,          // 压缩级别 (0-9)
    15,         // 窗口大小 (8-15)
    8,          // 内存级别 (1-9)
    Brotli.isAvailable()  // 是否启用 Brotli
);
```

### 系统属性

- `-Dio.netty.leakDetection.level` - 资源泄漏检测级别
- `-Dio.netty.decoder.initialBufferSize` - 解码器初始缓冲区大小

---

## 数据模型

### HTTP 消息结构

```
HttpRequest/HttpResponse
├── HttpVersion (HTTP/1.0 或 HTTP/1.1)
├── HttpMethod / HttpResponseStatus
├── HttpHeaders
│   ├── Content-Type
│   ├── Content-Length
│   ├── Connection
│   ├── Transfer-Encoding (chunked)
│   └── ... (其他头)
└── HttpContent[] (chunked 传输时)
    ├── HttpContent (数据块)
    ├── HttpContent (数据块)
    └── LastHttpContent (结束标记)
```

### 消息解码流程

```
ByteBuf (网络字节流)
    ↓
HttpRequestDecoder (解码)
    ↓
HttpRequest (头) + HttpContent[] (内容块)
    ↓
HttpObjectAggregator (聚合，可选)
    ↓
FullHttpRequest (完整请求)
```

### HTTP 状态码

```
1xx: Informational
    100 Continue
    101 Switching Protocols

2xx: Successful
    200 OK
    201 Created
    204 No Content

3xx: Redirection
    301 Moved Permanently
    302 Found
    304 Not Modified

4xx: Client Error
    400 Bad Request
    401 Unauthorized
    403 Forbidden
    404 Not Found

5xx: Server Error
    500 Internal Server Error
    502 Bad Gateway
    503 Service Unavailable
```

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/handler/codec/http/
├── HttpRequestDecoderTest.java       # 请求解码器测试
├── HttpResponseDecoderTest.java      # 响应解码器测试
├── HttpRequestEncoderTest.java       # 请求编码器测试
├── HttpResponseEncoderTest.java      # 响应编码器测试
├── HttpObjectAggregatorTest.java     # 聚合器测试
├── HttpClientCodecTest.java          # 客户端编解码测试
├── HttpServerCodecTest.java          # 服务端编解码测试
├── HttpContentCompressorTest.java    # 压缩测试
├── multipart/                        # Multipart 测试
│   ├── FileUploadTest.java
│   └── ...
├── cookie/                           # Cookie 测试
│   ├── ClientCookieEncoderTest.java
│   └── ...
├── cors/                             # CORS 测试
│   └── CorsHandlerTest.java
└── websockets/                       # WebSocket 测试
    ├── WebSocketServerProtocolHandlerTest.java
    └── ...
```

### 测试类别

- **编解码测试**：各种 HTTP 消息格式的编解码
- **聚合测试**：分块传输、大消息聚合
- **压缩测试**：GZip、Deflate、Brotli 压缩
- **WebSocket 测试**：握手、帧编解码
- **安全测试**：头注入、CORS、CSRF

---

## 常见问题 (FAQ)

### Q1: 什么时候使用 HttpObjectAggregator？

A:
- 需要完整请求体时（如文件上传、POST 表单）
- 业务逻辑需要完整消息
- 注意：设置合适的 maxContentSize 避免内存溢出

### Q2: 如何处理大文件上传？

A:
- **方案1**：不使用聚合器，直接处理 `HttpContent` 块
- **方案2**：使用 `HttpObjectAggregator` 配合合理的 `maxContentSize`
- **方案3**：使用 `HttpData` (multipart) 逐步处理

### Q3: HTTP/1.0 与 HTTP/1.1 的区别？

A:
- HTTP/1.1 默认持久连接（Connection: keep-alive）
- HTTP/1.1 支持分块传输（Transfer-Encoding: chunked）
- HTTP/1.1 支持管道化
- HTTP/1.1 有更多缓存控制头

### Q4: 如何启用压缩？

A:
```java
// 服务端压缩响应
pipeline.addLast(new HttpContentCompressor());

// 客户端解压缩响应
pipeline.addLast(new HttpContentDecompressor());

// 支持的压缩格式：GZip, Deflate, Brotli
```

### Q5: WebSocket 升级流程？

A:
```java
// HTTP 握手请求
GET /chat HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13

// 握手响应
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

---

## 相关文件清单

### HTTP 消息

```
src/main/java/io/netty/handler/codec/http/
├── HttpMessage.java                  # HTTP 消息接口
├── HttpRequest.java                  # HTTP 请求接口
├── HttpResponse.java                 # HTTP 响应接口
├── FullHttpRequest.java              # 完整请求接口
├── FullHttpResponse.java             # 完整响应接口
├── HttpContent.java                  # HTTP 内容接口
├── LastHttpContent.java              # 最后内容接口
├── DefaultHttpMessage.java           # 默认消息实现
├── DefaultHttpRequest.java           # 默认请求实现
├── DefaultHttpResponse.java          # 默认响应实现
├── DefaultFullHttpRequest.java       # 默认完整请求
├── DefaultFullHttpResponse.java      # 默认完整响应
├── DefaultHttpContent.java           # 默认内容实现
├── DefaultLastHttpContent.java       # 默认最后内容
├── HttpMethod.java                   # HTTP 方法枚举
├── HttpResponseStatus.java           # HTTP 状态码
├── HttpVersion.java                  # HTTP 版本
└── HttpUtil.java                     # HTTP 工具类
```

### HTTP 头

```
src/main/java/io/netty/handler/codec/http/
├── HttpHeaders.java                  # HTTP 头接口
├── DefaultHttpHeaders.java           # 默认头实现
├── ReadOnlyHttpHeaders.java          # 只读头实现
├── CombinedHttpHeaders.java          # 组合头实现
├── EmptyHttpHeaders.java             # 空头实现
├── HttpHeadersFactory.java           # 头工厂
├── DefaultHttpHeadersFactory.java    # 默认头工厂
├── HttpHeaderNames.java              # 头名称常量
├── HttpHeaderValues.java             # 头值常量
└── HttpHeaderValidationUtil.java     # 头验证工具
```

### 编解码器

```
src/main/java/io/netty/handler/codec/http/
├── HttpRequestDecoder.java           # 请求解码器
├── HttpResponseDecoder.java          # 响应解码器
├── HttpRequestEncoder.java           # 请求编码器
├── HttpResponseEncoder.java          # 响应编码器
├── HttpServerCodec.java              # 服务端编解码器
├── HttpClientCodec.java              # 客户端编解码器
├── HttpObjectDecoder.java            # 对象解码器基类
├── HttpObjectEncoder.java            # 对象编码器基类
├── HttpObjectAggregator.java         # 对象聚合器
├── HttpContentCompressor.java        # 内容压缩器
├── HttpContentDecompressor.java      # 内容解压缩器
├── HttpServerExpectContinueHandler.java # Expect-Continue 处理
├── HttpServerKeepAliveHandler.java   # Keep-Alive 处理
├── HttpClientUpgradeHandler.java     # 客户端升级处理
└── HttpServerUpgradeHandler.java     # 服务端升级处理
```

### Cookie

```
src/main/java/io/netty/handler/codec/http/cookie/
├── Cookie.java                       # Cookie 接口
├── DefaultCookie.java                # 默认 Cookie 实现
├── ClientCookieEncoder.java          # 客户端编码器
├── ClientCookieDecoder.java          # 客户端解码器
├── ServerCookieEncoder.java          # 服务端编码器
├── ServerCookieDecoder.java          # 服务端解码器
└── CookieUtil.java                   # Cookie 工具
```

### Multipart

```
src/main/java/io/netty/handler/codec/http/multipart/
├── HttpData.java                     # HTTP 数据接口
├── FileUpload.java                   # 文件上传接口
├── Attribute.java                    # 属性接口
├── DefaultHttpDataFactory.java       # 数据工厂
├── HttpPostRequestDecoder.java       # POST 请求解码器
├── HttpPostMultipartRequestDecoder.java # Multipart 解码器
├── DiskFileUpload.java               # 磁盘文件上传
├── MemoryFileUpload.java             # 内存文件上传
├── DiskAttribute.java                # 磁盘属性
└── MemoryAttribute.java              # 内存属性
```

### CORS

```
src/main/java/io/netty/handler/codec/http/cors/
├── CorsConfig.java                   # CORS 配置
├── CorsConfigBuilder.java            # CORS 配置构建器
└── CorsHandler.java                  # CORS 处理器
```

---

## 下一步建议

- 查看 `HttpObjectAggregator` 了解消息聚合实现
- 阅读 `HttpRequestDecoder` 了解 HTTP 解析流程
- 查看 `HttpContentCompressor` 了解压缩实现
- 运行 `HttpClientCodecTest` 了解编解码行为
- 查看 WebSocket 相关类了解协议升级
