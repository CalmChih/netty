# codec-socks - SOCKS 协议编解码器

[根目录](../CLAUDE.md) > **codec-socks**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`codec-socks` 模块提供 SOCKS 代理协议的编解码支持，包括：
- **SOCKS v4** 协议支持（RFC 1928）
- **SOCKS v4a** 协议支持（支持域名解析）
- **SOCKS v5** 协议支持（RFC 1928）
- SOCKS v5 认证方式：
  - 无认证（`NO_AUTH`）
  - 用户名/密码认证（`PASSWORD`）
  - 私有认证（`PRIVATE`，0x80-0xFE）
- 请求和响应消息编解码

**核心目标**：为 Netty 提供完整的 SOCKS 协议支持，用于实现 SOCKS 代理客户端和服务端。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 |
|------|------|
| `Socks4ClientEncoder` | SOCKS4 客户端编码器 |
| `Socks4ClientDecoder` | SOCKS4 客户端解码器 |
| `Socks4ServerEncoder` | SOCKS4 服务端编码器 |
| `Socks4ServerDecoder` | SOCKS4 服务端解码器 |
| `Socks5ClientEncoder` | SOCKS5 客户端编码器 |
| `Socks5InitialResponseDecoder` | SOCKS5 初始响应解码器 |
| `Socks5PasswordAuthResponseDecoder` | SOCKS5 密码认证响应解码器 |
| `Socks5CommandResponseDecoder` | SOCKS5 命令响应解码器 |

### 使用示例

#### SOCKS4 客户端

```java
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            p.addLast(new Socks4ClientEncoder());
            p.addLast(new Socks4ClientDecoder());
            p.addLast(new Socks4ClientHandler());
        }
    });
```

#### SOCKS5 客户端（使用 handler-proxy 模块）

```java
// 推荐使用 handler-proxy 模块的 Socks5ProxyHandler
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            p.addLast(new Socks5ProxyHandler(
                new InetSocketAddress("socks5.example.com", 1080),
                "username", "password"
            ));
            p.addLast(new MyBusinessHandler());
        }
    });
```

---

## 对外接口

### SOCKS4 消息类型

| 类型 | 说明 |
|------|------|
| `Socks4CommandRequest` | SOCKS4 命令请求（CONNECT/BIND） |
| `Socks4CommandResponse` | SOCKS4 命令响应 |
| `Socks4CommandType` | 命令类型枚举 |
| `Socks4CommandStatus` | 响应状态枚举 |

### SOCKS5 消息类型

| 类型 | 说明 |
|------|------|
| `Socks5InitialRequest` | SOCKS5 初始请求（选择认证方法） |
| `Socks5InitialResponse` | SOCKS5 初始响应 |
| `Socks5PasswordAuthRequest` | 密码认证请求 |
| `Socks5PasswordAuthResponse` | 密码认证响应 |
| `Socks5CommandRequest` | SOCKS5 命令请求 |
| `Socks5CommandResponse` | SOCKS5 命令响应 |
| `Socks5PrivateAuthRequest` | 私有认证请求 |
| `Socks5PrivateAuthResponse` | 私有认证响应 |

### 核心接口

#### Socks5CommandRequest

```java
public interface Socks5CommandRequest extends Socks5Message {
    Socks5CommandType type();         // CONNECT、BIND、UDP ASSOCIATE
    Socks5AddressType dstAddrType();  // IPv4、IPv6、DOMAIN
    String dstAddr();                 // 目标地址
    int dstPort();                    // 目标端口
}
```

#### Socks5CommandResponse

```java
public interface Socks5CommandResponse extends Socks5Message {
    Socks5CommandStatus status();     // SUCCESS、FAILURE等
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-socks</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 模块依赖

```
netty-codec-socks
├── netty-common
├── netty-buffer
├── netty-transport
└── netty-codec-base
```

---

## 数据模型

### SOCKS4 握手流程

```
客户端                SOCKS4 代理            目标服务器
  |                      |                      |
  |--CONNECT Request---->|                      |
  | (VN=1, CD=1,         |                      |
  |  DSTPORT, DSTIP,     |                      |
  |  USERID)             |                      |
  |                      |--Connect to target-->|
  |                      |<----Connected---------|
  |<--Response (90=success)----------------------|
  |                      |                      |
  |--Application Data-------------------------->|
  |<-------------------------------------------|
```

### SOCKS5 握手流程

```
客户端                SOCKS5 代理            目标服务器
  |                      |                      |
  |--Initial Request--->|                      |
  | (auth methods)       |                      |
  |<--Chosen Method------|                      |
  |                      |                      |
  |--Auth Request------->|                      |
  | (if PASSWORD auth)   |                      |
  |<--Auth Success-------|                      |
  |                      |                      |
  |--CONNECT Request---->|                      |
  |                      |--Connect to target-->|
  |                      |<----Connected---------|
  |<--Response (0x00=success)------------------|
  |                      |                      |
  |--Application Data-------------------------->|
  |<-------------------------------------------|
```

### SOCKS5 认证方法

| 值 | 方法 | 说明 |
|----|------|------|
| 0x00 | NO_AUTH | 无认证 |
| 0x02 | PASSWORD | 用户名/密码认证 |
| 0x80-0xFE | PRIVATE | 私有认证方法 |
| 0xFF | NO_ACCEPTABLE | 无可接受的认证方法 |

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/codec/socks/`
`src/test/java/io/netty/handler/codec/socksx/`

### 关键测试类
- `Socks4ClientEncoderTest` - SOCKS4 客户端编码测试
- `Socks5ClientEncoderTest` - SOCKS5 客户端编码测试
- `Socks5PasswordAuthTest` - 密码认证测试

### 覆盖率
- 单元测试：✅ 完整
- 协议兼容性：符合 RFC 1928 规范

---

## 常见问题 (FAQ)

### Q1: SOCKS4 和 SOCKS5 有什么区别？

| 特性 | SOCKS4 | SOCKS5 |
|------|--------|--------|
| 命令 | CONNECT、BIND | CONNECT、BIND、UDP ASSOCIATE |
| 认证 | 无 | 多种认证方式 |
| 地址类型 | IPv4 | IPv4、IPv6、域名 |
| 域名解析 | 客户端 | 代理服务器 |
| RFC | 不完全标准 | RFC 1928 |

### Q2: 如何实现 SOCKS5 用户名/密码认证？
```java
// 使用 Socks5ProxyHandler（handler-proxy 模块）
new Socks5ProxyHandler(
    proxyAddress,
    "username",
    "password"
);
```

### Q3: 什么是 SOCKS4a？
SOCKS4a 扩展了 SOCKS4，支持域名解析。客户端发送域名而非 IP 地址，代理服务器负责解析。

### Q4: 如何实现私有认证方法？
```java
// 使用自定义私有认证方法（0x80-0xFE）
byte[] customToken = generateToken();
new Socks5ProxyHandler(
    proxyAddress,
    (byte) 0x80,  // 私有认证方法 ID
    customToken,
    null  // 使用默认编码器
);
```

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/codec/socks/
├── SocksMessage.java
├── SocksMessageType.java
├── SocksProtocolVersion.java
├── SocksAddressType.java
├── SocksCmdType.java
├── SocksCmdStatus.java
├── SocksAuthScheme.java
├── SocksRequest.java
├── SocksResponse.java
├── SocksInitRequest.java
├── SocksInitResponse.java
├── SocksAuthRequest.java
├── SocksAuthResponse.java
├── SocksCmdRequest.java
├── SocksCmdResponse.java
├── SocksMessageEncoder.java
├── SocksInitRequestDecoder.java
├── SocksInitResponseDecoder.java
├── SocksAuthRequestDecoder.java
├── SocksAuthResponseDecoder.java
├── SocksCmdRequestDecoder.java
├── SocksCmdResponseDecoder.java
└── SocksCommonUtils.java

src/main/java/io/netty/handler/codec/socksx/
├── SocksMessage.java
├── SocksPortUnificationServerHandler.java
├── SocksVersion.java
└── v4/
    ├── Socks4Message.java
    ├── Socks4CommandType.java
    ├── Socks4CommandStatus.java
    ├── Socks4CommandRequest.java
    ├── Socks4CommandResponse.java
    ├── DefaultSocks4CommandRequest.java
    ├── DefaultSocks4CommandResponse.java
    ├── Socks4ClientEncoder.java
    ├── Socks4ClientDecoder.java
    ├── Socks4ServerEncoder.java
    └── Socks4ServerDecoder.java

src/main/java/io/netty/handler/codec/socksx/v5/
    ├── Socks5Message.java
    ├── Socks5AuthMethod.java
    ├── Socks5AddressType.java
    ├── Socks5CommandType.java
    ├── Socks5CommandStatus.java
    ├── Socks5InitialRequest.java
    ├── Socks5InitialResponse.java
    ├── Socks5PasswordAuthRequest.java
    ├── Socks5PasswordAuthResponse.java
    ├── Socks5PasswordAuthStatus.java
    ├── Socks5PrivateAuthRequest.java
    ├── Socks5PrivateAuthResponse.java
    ├── Socks5PrivateAuthStatus.java
    ├── Socks5CommandRequest.java
    ├── Socks5CommandResponse.java
    ├── DefaultSocks5InitialRequest.java
    ├── DefaultSocks5InitialResponse.java
    ├── DefaultSocks5PasswordAuthRequest.java
    ├── DefaultSocks5PasswordAuthResponse.java
    ├── DefaultSocks5PrivateAuthRequest.java
    ├── DefaultSocks5PrivateAuthResponse.java
    ├── DefaultSocks5CommandRequest.java
    ├── DefaultSocks5CommandResponse.java
    ├── Socks5ClientEncoder.java
    ├── Socks5InitialResponseDecoder.java
    ├── Socks5PasswordAuthRequestDecoder.java
    ├── Socks5PasswordAuthResponseDecoder.java
    ├── Socks5CommandRequestDecoder.java
    ├── Socks5CommandResponseDecoder.java
    ├── Socks5AddressEncoder.java
    ├── Socks5AddressDecoder.java
    └── package-info.java
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
