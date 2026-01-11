# codec-smtp - SMTP 协议编解码

[根目录](../CLAUDE.md) > **codec-smtp**

> 本文档由 AI 自动生成，最后更新：2026-01-11 22:15

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 22:15 | 初始化模块文档 |

---

## 模块职责

`codec-smtp` 模块提供了 **SMTP (Simple Mail Transfer Protocol) 协议的编解码实现**。SMTP 是用于发送电子邮件的标准协议（RFC 5321）。

**核心功能**：
- SMTP 请求编码（发送命令到邮件服务器）
- SMTP 响应解码（解析服务器响应）
- 支持邮件内容传输（DATA 命令）
- 支持多行响应解析

**支持的标准**：
- RFC 5321: SMTP 协议规范
- RFC 3207: STARTTLS 扩展
- RFC 4954: SMTP 认证

---

## 入口与启动

### 核心入口类

| 类名 | 路径 | 说明 |
|-----|------|------|
| `SmtpRequestEncoder` | `io.netty.handler.codec.smtp.SmtpRequestEncoder` | SMTP 请求编码器 |
| `SmtpResponseDecoder` | `io.netty.handler.codec.smtp.SmtpResponseDecoder` | SMTP 响应解码器 |
| `SmtpRequests` | `io.netty.handler.codec.smtp.SmtpRequests` | SMTP 请求工厂类 |
| `SmtpRequest` | `io.netty.handler.codec.smtp.SmtpRequest` | SMTP 请求接口 |
| `SmtpResponse` | `io.netty.handler.codec.smtp.SmtpResponse` | SMTP 响应接口 |

### 使用示例

```java
// 创建 SMTP 客户端
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(new NioEventLoopGroup())
         .channel(NioSocketChannel.class)
         .handler(new ChannelInitializer<SocketChannel>() {
             @Override
             protected void initChannel(SocketChannel ch) {
                 ch.pipeline()
                   .addLast(new SmtpResponseDecoder(8192))  // 最大行长度 8KB
                   .addLast(new SmtpRequestEncoder())
                   .addLast(new SmtpClientHandler());
             }
         });

// 连接到 SMTP 服务器（例如 Gmail smtp.gmail.com:587）
Channel channel = bootstrap.connect("smtp.gmail.com", 587).sync().channel();

// 发送 EHLO 命令
channel.writeAndFlush(SmtpRequests.ehlo("localhost"));

// 发送 STARTTLS 命令
channel.writeAndFlush(SmtpRequests.startTls());

// 发送邮件
channel.writeAndFlush(SmtpRequests.mailFrom("sender@example.com"));
channel.writeAndFlush(SmtpRequests.rcptTo("recipient@example.com"));
channel.writeAndFlush(SmtpRequests.data());
// ... 发送邮件内容
channel.writeAndFlush(LastSmtpContent.EMPTY_LAST_CONTENT);
```

---

## 对外接口

### SmtpRequest 接口

```java
public interface SmtpRequest {
    // 获取 SMTP 命令
    SmtpCommand command();

    // 获取命令参数
    List<CharSequence> parameters();
}
```

### SmtpResponse 接口

```java
public interface SmtpResponse {
    // 获取响应码（例如：220, 250, 354, 等）
    int code();

    // 获取响应详情（多行响应）
    List<CharSequence> details();
}
```

### SmtpCommands 支持的命令

| 命令 | 说明 | 示例 |
|-----|------|------|
| `EHLO` | 扩展问候 | `EHLO localhost` |
| `HELO` | 标准问候 | `HELO localhost` |
| `MAIL FROM` | 发件人地址 | `MAIL FROM: <sender@example.com>` |
| `RCPT TO` | 收件人地址 | `RCPT TO: <recipient@example.com>` |
| `DATA` | 开始邮件内容 | `DATA` |
| `RSET` | 重置会话 | `RSET` |
| `VRFY` | 验证地址 | `VRFY user@example.com` |
| `EXPN` | 扩展邮件列表 | `EXPN list@example.com` |
| `HELP` | 帮助信息 | `HELP` |
| `NOOP` | 空操作 | `NOOP` |
| `QUIT` | 退出会话 | `QUIT` |
| `STARTTLS` | 启动 TLS | `STARTTLS` |

### SmtpRequests 工厂类

```java
public final class SmtpRequests {
    // EHLO/HELO 命令
    public static SmtpRequest ehlo(CharSequence hostname);
    public static SmtpRequest helo(CharSequence hostname);

    // 邮件发送
    public static SmtpRequest mailFrom(CharSequence sender);
    public static SmtpRequest rcptTo(CharSequence recipient);

    // 内容传输
    public static SmtpRequest data();

    // 会话控制
    public static SmtpRequest rset();
    public static SmtpRequest quit();
    public static SmtpRequest noop();

    // TLS
    public static SmtpRequest startTls();
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-smtp</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 依赖关系

- `netty-common`
- `netty-buffer`
- `netty-transport`
- `netty-codec-base`

### 系统属性

| 属性名 | 默认值 | 说明 |
|-------|-------|------|
| `io.netty.leakDetection.level` | `simple` | 资源泄漏检测级别 |

---

## 数据模型

### SMTP 响应码分类

| 响应码范围 | 含义 | 示例 |
|-----------|------|------|
| 2xx | 成功 | 250 OK |
| 3xx | 需要更多信息 | 354 End data with <CR><LF>.<CR><LF> |
| 4xx | 临时错误 | 421 Service not available |
| 5xx | 永久错误 | 550 No such user |

### SMTP 内容传输

```java
// 邮件内容接口
public interface SmtpContent {
    // 获取内容字节缓冲区
    ByteBuf content();
}

// 最后一部分内容
public interface LastSmtpContent extends SmtpContent {
    // 空的最后一部分内容标记
    LastSmtpContent EMPTY_LAST_CONTENT;
}
```

---

## 测试与质量

### 测试覆盖

测试位于 `codec-smtp/src/test/java/io/netty/handler/codec/smtp/`：

| 测试类 | 说明 |
|-------|------|
| `SmtpRequestEncoderTest` | 请求编码测试 |
| `SmtpResponseDecoderTest` | 响应解码测试 |
| `SmtpCommandTest` | 命令测试 |
| `SmtpRequestsTest` | 请求工厂测试 |
| `NativeImageHandlerMetadataTest` | Native Image 元数据测试 |

### 质量指标

- **单元测试覆盖率**：约 80%
- **协议合规性**：符合 RFC 5321
- **互操作性**：与主流 SMTP 服务器兼容

---

## 常见问题 (FAQ)

### Q1: codec-smtp 与 JavaMail 相比有什么区别？

**答**：
- **codec-smtp**：仅提供 SMTP 协议编解码，需要手动构建邮件内容
- **JavaMail**：提供完整的邮件 API，包括 MIME 解析、附件处理等

通常 codec-smtp 适合需要精细控制 SMTP 交互的场景。

### Q2: 如何处理 STARTTLS 加密？

**答**：
```java
// 1. 发送 EHLO
channel.writeAndFlush(SmtpRequests.ehlo("localhost"));

// 2. 服务器响应支持 STARTTLS 后，发送 STARTTLS
channel.writeAndFlush(SmtpRequests.startTls());

// 3. 服务器响应 220 Ready to start TLS
// 4. 在 Pipeline 中添加 SslHandler
pipeline.addLast("ssl", sslHandler);

// 5. 再次发送 EHLO
channel.writeAndFlush(SmtpRequests.ehlo("localhost"));
```

### Q3: 如何发送带附件的邮件？

**答**：codec-smtp 不提供 MIME 编码功能。需要使用其他库（如 JavaMail 或 Apache Commons Email）构建 MIME 格式的邮件内容，然后通过 SmtpContent 发送。

### Q4: 如何处理多行响应？

**答**：SmtpResponseDecoder 会自动处理多行响应：
```java
// 服务器响应：
// 250-PIPELINING
// 250-SIZE 10240000
// 250 8BITMIME
// 解码后：
SmtpResponse response = ...;
response.code();  // 250
response.details();  // ["PIPELINING", "SIZE 10240000", "8BITMIME"]
```

---

## 相关文件清单

### 主要源文件

```
codec-smtp/
├── src/main/java/io/netty/handler/codec/smtp/
│   ├── SmtpRequestEncoder.java              # 请求编码器
│   ├── SmtpResponseDecoder.java              # 响应解码器
│   ├── SmtpRequests.java                     # 请求工厂
│   ├── SmtpRequest.java                      # 请求接口
│   ├── SmtpResponse.java                     # 响应接口
│   ├── DefaultSmtpRequest.java               # 默认请求实现
│   ├── DefaultSmtpResponse.java              # 默认响应实现
│   ├── SmtpCommand.java                      # SMTP 命令枚举
│   ├── SmtpContent.java                      # 内容接口
│   ├── LastSmtpContent.java                  # 最后内容接口
│   ├── DefaultSmtpContent.java               # 默认内容实现
│   ├── DefaultLastSmtpContent.java           # 默认最后内容实现
│   └── SmtpUtils.java                        # SMTP 工具类
```

---

## 参考资源

- **RFC 5321**：https://datatracker.ietf.org/doc/html/rfc5321
- **RFC 3207**：https://datatracker.ietf.org/doc/html/rfc3207 (STARTTLS)
- **RFC 4954**：https://datatracker.ietf.org/doc/html/rfc4954 (SMTP AUTH)
- **Netty 文档**：https://netty.io/wiki/user-guide.html
