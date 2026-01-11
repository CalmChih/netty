# handler-proxy - 代理处理器

[根目录](../CLAUDE.md) > **handler-proxy**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`handler-proxy` 模块提供通过代理服务器建立网络连接的支持，包括：
- HTTP CONNECT 代理支持
- SOCKS v4 代理支持
- SOCKS v5 代理支持（支持无认证、用户名/密码认证、私有认证）
- 代理连接状态管理
- 连接超时控制
- 代理连接事件通知

**核心目标**：让 Netty 应用能够透明地通过 HTTP/SOCKS 代理访问目标服务器。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 |
|------|------|
| `ProxyHandler` | 代理处理器抽象基类 |
| `HttpProxyHandler` | HTTP CONNECT 代理处理器 |
| `Socks4ProxyHandler` | SOCKS v4 代理处理器 |
| `Socks5ProxyHandler` | SOCKS v5 代理处理器 |
| `ProxyConnectionEvent` | 代理连接事件 |

### 使用示例

#### HTTP 代理

```java
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            // 添加 HTTP 代理处理器
            p.addLast(new HttpProxyHandler(
                new InetSocketAddress("proxy.example.com", 8080),
                "username", "password"
            ));
            p.addLast(new MyBusinessHandler());
        }
    });

// 连接到目标服务器（实际会通过代理）
ChannelFuture future = bootstrap.connect("target.example.com", 443);
```

#### SOCKS5 代理

```java
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            // 添加 SOCKS5 代理处理器
            p.addLast(new Socks5ProxyHandler(
                new InetSocketAddress("socks5.example.com", 1080),
                "username", "password"
            ));
            p.addLast(new MyBusinessHandler());
        }
    });

ChannelFuture future = bootstrap.connect("target.example.com", 443);
```

---

## 对外接口

### ProxyHandler

```java
public abstract class ProxyHandler extends ChannelDuplexHandler {
    // 协议名称（http、socks4、socks5）
    public abstract String protocol();

    // 认证方式（none、basic、password、private）
    public abstract String authScheme();

    // 代理服务器地址
    public SocketAddress proxyAddress();

    // 目标服务器地址
    public SocketAddress destinationAddress();

    // 是否已连接到目标
    public boolean isConnected();

    // 连接完成 Future
    public Future<Channel> connectFuture();

    // 连接超时（毫秒）
    public long connectTimeoutMillis();
    public void setConnectTimeoutMillis(long connectTimeoutMillis);
}
```

### ProxyConnectionEvent

```java
public final class ProxyConnectionEvent {
    public String protocol();        // 代理协议
    public String authScheme();      // 认证方式
    public SocketAddress proxyAddress();    // 代理地址
    public SocketAddress destinationAddress(); // 目标地址
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-handler-proxy</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 模块依赖

```
netty-handler-proxy
├── netty-common
├── netty-buffer
├── netty-transport
├── netty-codec-base
├── netty-codec-socks
├── netty-codec-http
└── netty-handler
```

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `connectTimeoutMillis` | 10000 (10秒) | 代理连接超时时间 |

---

## 数据模型

### 代理连接流程

```
客户端                代理服务器              目标服务器
  |                      |                      |
  |--CONNECT----------->|                      |
  |                      |--CONNECT----------->|
  |                      |<-----200 OK---------|
  |<----Connection OK----|                      |
  |                      |                      |
  |--Application Data--->|------Data----------->|
  |<--Application Data---|<-----Data-----------|
```

### SOCKS5 握手流程

```
客户端                SOCKS5 代理
  |                      |
  |--INIT (no auth)----->|
  |<----CHOOSE (no auth)-|
  |                      |
  |--CONNECT REQ-------->|
  |<----CONNECT SUCCESS--|
  |                      |
  |--Application Data--->|
  |<--Application Data---|
```

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/proxy/`

### 关键测试类
- `HttpProxyHandlerTest` - HTTP 代理测试
- `Socks4ProxyHandlerTest` - SOCKS4 代理测试
- `Socks5ProxyHandlerTest` - SOCKS5 代理测试

### 覆盖率
- 单元测试：✅ 完整
- Mock 测试：使用 Mockito 模拟代理服务器

---

## 常见问题 (FAQ)

### Q1: 如何处理代理连接失败？
监听 `connectFuture()` 或处理 `ProxyConnectException`：

```java
ChannelFuture future = bootstrap.connect("target.example.com", 443);
future.addListener((ChannelFutureListener) f -> {
    if (!f.isSuccess()) {
        if (f.cause() instanceof ProxyConnectException) {
            ProxyConnectException e = (ProxyConnectException) f.cause();
            System.err.println("代理连接失败: " + e.getMessage());
        }
    }
});
```

### Q2: 如何监听代理连接成功事件？
监听 `ProxyConnectionEvent`：

```java
pipeline.addLast(new ChannelInboundHandlerAdapter() {
    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, Object evt) {
        if (evt instanceof ProxyConnectionEvent) {
            ProxyConnectionEvent e = (ProxyConnectionEvent) evt;
            System.out.println("已通过 " + e.protocol() + " 代理连接到 " + e.destinationAddress());
        }
    }
});
```

### Q3: SOCKS5 支持哪些认证方式？
- **无认证**：匿名访问
- **用户名/密码认证**：标准 RFC 1929 认证
- **私有认证**：自定义认证方法（0x80-0xFE）

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/proxy/
├── ProxyHandler.java
├── HttpProxyHandler.java
├── Socks4ProxyHandler.java
├── Socks5ProxyHandler.java
├── ProxyConnectException.java
└── ProxyConnectionEvent.java
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
