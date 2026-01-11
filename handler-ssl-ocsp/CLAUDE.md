# handler-ssl-ocsp - SSL OCSP 验证处理器

[根目录](../CLAUDE.md) > **handler-ssl-ocsp**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`handler-ssl-ocsp` 模块提供 OCSP（Online Certificate Status Protocol）验证支持，包括：
- SSL/TLS 证书的 OCSP 响应验证
- OCSP 客户端处理器
- OCSP 服务器证书验证器
- OCSP HTTP 通信支持
- OCSP 验证事件通知

**核心目标**：为 Netty SSL/TLS 连接提供证书吊销状态在线验证能力，增强连接安全性。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 |
|------|------|
| `OcspClientHandler` | OCSP 客户端处理器（抽象类） |
| `OcspServerCertificateValidator` | OCSP 服务器证书验证器 |
| `OcspResponse` | OCSP 响应封装 |
| `OcspValidationEvent` | OCSP 验证事件 |

### 使用示例

#### OCSP 客户端验证

```java
// 创建支持 OCSP 的 SSL 上下文
ReferenceCountedOpenSslContext sslContext = (ReferenceCountedOpenSslContext)
    SslContextBuilder.forClient()
        .trustManager(InsecureTrustManagerFactory.INSTANCE)
        .enableOcsp()  // 启用 OCSP stapling
        .build();

SSLEngine engine = sslContext.newEngine(
    ByteBufAllocator.DEFAULT,
    "example.com", 443
);

// 创建自定义 OCSP 客户端处理器
OcspClientHandler ocspHandler = new OcspClientHandler(
    (ReferenceCountedOpenSslEngine) engine
) {
    @Override
    protected boolean verify(ChannelHandlerContext ctx,
                            ReferenceCountedOpenSslEngine engine) throws Exception {
        byte[] ocspResponse = engine.getOcspResponse();
        if (ocspResponse == null || ocspResponse.length == 0) {
            // 服务器未提供 OCSP 响应
            return true; // 根据需求决定是否接受
        }

        // 自定义验证逻辑
        return validateOcspResponse(ocspResponse);
    }
};

Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            p.addLast(sslContext.newHandler(ch.alloc(), "example.com", 443));
            p.addLast(ocspHandler);
            p.addLast(new MyBusinessHandler());
        }
    });
```

---

## 对外接口

### OcspClientHandler

```java
@UnstableApi
public abstract class OcspClientHandler extends ChannelInboundHandlerAdapter {
    protected OcspClientHandler(ReferenceCountedOpenSslEngine engine);

    // 子类实现验证逻辑
    protected abstract boolean verify(ChannelHandlerContext ctx,
                                     ReferenceCountedOpenSslEngine engine) throws Exception;

    // 处理 SSL 握手完成事件
    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, Object evt) throws Exception;
}
```

### OcspServerCertificateValidator

```java
public class OcspServerCertificateValidator {
    public OcspServerCertificateValidator();
    public boolean validate(Channel channel, X509Certificate[] chain) throws Exception;
}
```

### OcspResponse

```java
public class OcspResponse {
    public OcspResponse(byte[] responseBytes);
    public byte[] responseBytes();
    public OcspResponseStatus status();
    public Map<String, String> headers();
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-handler-ssl-ocsp</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 模块依赖

```
netty-handler-ssl-ocsp
├── netty-common
├── netty-buffer
├── netty-transport
└── netty-handler (SSL/TLS 支持)
```

### 前置条件
- 必须使用 `ReferenceCountedOpenSslContext` 和 `ReferenceCountedOpenSslEngine`
- 需要调用 `enableOcsp()` 启用 OCSP stapling 支持

---

## 数据模型

### OCSP 验证流程

```
客户端                  服务器                OCSP 响应者
  |                      |                      |
  |--Client Hello------->|                      |
  |                      |--Certificate Status---->|
  |                      |<-----OCSP Response-------|
  |<--Server Hello-------|                      |
  |     (含 OCSP 响应)    |                      |
  |                      |                      |
  |  验证 OCSP 响应      |                      |
  |                      |                      |
```

### OCSP 响应结构

```
OCSPResponse
├── Response Status
├── Response Bytes (DER 编码)
└── Headers (HTTP 头)
```

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/ssl/ocsp/`

### 关键测试类
- `OcspClientHandlerTest` - OCSP 客户端测试
- `OcspServerCertificateValidatorTest` - 证书验证测试

### 覆盖率
- 单元测试：✅ 完整
- 集成测试：需要真实的 OCSP 响应者环境

---

## 常见问题 (FAQ)

### Q1: OCSP 和 CRL 有什么区别？
| 特性 | OCSP | CRL |
|------|------|-----|
| 响应时间 | 实时 | 定期更新 |
| 数据大小 | 小（单个证书） | 大（证书列表） |
| 隐私 | 服务器可见请求历史 | 无隐私问题 |
| 协议 | HTTP | 文件下载 |

### Q2: 如何处理 OCSP 验证失败？
```java
@Override
protected boolean verify(ChannelHandlerContext ctx,
                        ReferenceCountedOpenSslEngine engine) throws Exception {
    try {
        byte[] ocspResponse = engine.getOcspResponse();
        if (ocspResponse == null || ocspResponse.length == 0) {
            // 根据安全策略决定是否接受
            return true;
        }

        OcspResponse response = new OcspResponse(ocspResponse);
        if (response.status() != OcspResponseStatus.SUCCESSFUL) {
            throw new SSLHandshakeException("OCSP 验证失败: " + response.status());
        }

        // 自定义验证逻辑
        return validateResponse(response);
    } catch (Exception e) {
        // 记录日志并决定是否继续连接
        logger.error("OCSP 验证异常", e);
        return false; // 拒绝连接
    }
}
```

### Q3: OCSP stapling 是什么？
OCSP stapling 允许服务器在 TLS 握手时主动提供 OCSP 响应，客户端无需额外向 OCSP 响应者查询，减少延迟并保护隐私。

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/ssl/ocsp/
├── OcspClientHandler.java
├── OcspServerCertificateValidator.java
├── OcspHttpHandler.java
├── OcspClient.java
├── OcspResponse.java
├── OcspValidationEvent.java
├── IoTransport.java
└── package-info.java
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
