[根目录](../CLAUDE.md) > **codec-haproxy**

---

# codec-haproxy 模块

## 模块职责

HAProxy 代理协议（Proxy Protocol）编解码器。用于在代理服务器（如 HAProxy、Nginx）和后端服务器之间传递客户端真实连接信息。

## 入口与启动

### 核心类

- **`HAProxyMessageDecoder`** - 解码器，解析 Proxy Protocol 头部
- **`HAProxyMessageEncoder`** - 编码器，生成 Proxy Protocol 头部
- **`HAProxyMessage`** - 消息容器，存储解析出的代理信息

### Pipeline 配置

```java
// 服务端接收 Proxy Protocol
ChannelPipeline pipeline = ch.pipeline();
pipeline.addLast("haproxyDecoder", new HAProxyMessageDecoder());
pipeline.addLast("haproxyHandler", new HAProxyMessageHandler());
```

## 对外接口

### 消息结构

```
HAProxyMessage
├── protocolVersion()     # V1 (文本) 或 V2 (二进制)
├── command()             # LOCAL 或 PROXY
├── proxiedProtocol()     # 协议类型和地址族
│   ├── TCP4 / TCP6       # IPv4/IPv6 over TCP
│   ├── UDP4 / UDP6       # IPv4/IPv6 over UDP
│   ├── UNIX              # Unix 域套接字
│   └── UNSPEC            # 未指定
├── sourceAddress()       # 源地址
├── sourcePort()          # 源端口
├── destinationAddress()  # 目标地址
├── destinationPort()     # 目标端口
└── tlvs()                # TLV (Type-Length-Value) 扩展列表
```

### 协议版本

- **V1 (文本格式)** - 人类可读的 ASCII 文本
  ```
  PROXY TCP4 255.255.255.255 255.255.255.255 65535 65535\r\n
  ```

- **V2 (二进制格式)** - 紧凑的二进制格式，支持 TLV 扩展

### TLV 扩展类型

```
HAProxyTLV.Type
├── PP2_TYPE_SSL           # SSL/TLS 信息
├── PP2_TYPE_ALPN          # ALPN 协议
├── PP2_TYPE_AUTHORITY     # HTTP Authority
├── PP2_TYPE_SSL_VERSION   # SSL 版本
├── PP2_TYPE_SSL_CN        # SSL 通用名称
├── PP2_TYPE_NETNS         # 网络命名空间
└── OTHER                  # 其他类型
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-haproxy</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>
```

### 内部依赖

- `netty-buffer`
- `netty-transport`
- `netty-codec-base`

### 配置选项

```java
// V1 解码器（默认）
new HAProxyMessageDecoder();

// V2 解码器，限制 TLV 大小
new HAProxyMessageDecoder(maxTlvSize);

// 配置失败策略
new HAProxyMessageDecoder(maxTlvSize, failFast);
```

参数说明：
- `maxTlvSize` - V2 协议中 TLV 数据的最大字节数
- `failFast` - 是否在超出长度限制时立即抛出异常

## 数据模型

### V1 文本格式

```
PROXY <proto> <src> <dst> <sport> <dport>\r\n

示例：
PROXY TCP4 192.168.1.1 192.168.1.2 56324 443\r\n
PROXY UNKNOWN\r\n
```

### V2 二进制格式

```
+-------+-----------+-----------+--------+
| Magic | Version   | Command   | Family |
+-------+-----------+-----------+--------+
| Address Length                            |
+-------+-------+-------+-------+----------+
| Source Address                          |
+-------+-------+-------+-------+----------+
| Destination Address                     |
+-------+-------+-------+-------+----------+
| Source Port | Dest Port | TLVs...        |
+-------+-------+-------+-------+----------+
```

### HAProxy SSL TLV 结构

```
HAProxySSLTLV
├── client()           # 客户端 SSL 连接标志
├── verify()           # 验证结果
├── encapsulatedTLVs() # 嵌套的 TLV 列表
│   ├── ALPN 协议
│   ├── SSL 版本
│   ├── SSL CN
│   └── ...
└── rawContent()       # 原始内容
```

## 测试与质量

### 测试文件

- `HAProxyMessageDecoderTest.java` - 解码器测试
- `HaProxyMessageEncoderTest.java` - 编码器测试
- `HAProxyIntegrationTest.java` - 集成测试
- `HAProxySSLTLVTest.java` - SSL TLV 测试

### 关键测试场景

1. V1 文本格式解析
2. V2 二进制格式解析
3. IPv4/IPv6 地址解析
4. Unix 域套接字地址解析
5. TLV 扩展解析
6. SSL TLV 嵌套解析
7. 错误处理（超长头部、无效地址等）

## 常见问题 (FAQ)

### Q: 如何从 HAProxyMessage 中获取客户端真实 IP？

```java
public class HAProxyHandler extends SimpleChannelInboundHandler<HAProxyMessage> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, HAProxyMessage msg) {
        String clientIp = msg.sourceAddress();
        int clientPort = msg.sourcePort();
        System.out.println("Client: " + clientIp + ":" + clientPort);

        // 解码完成后移除解码器
        ctx.pipeline().remove(this);
    }
}
```

### Q: 如何处理 UNKNOWN 协议？

```java
if (msg.proxiedProtocol() == HAProxyProxiedProtocol.UNKNOWN) {
    // 无法获取真实地址，使用连接地址
    InetSocketAddress remoteAddr = (InetSocketAddress) ctx.channel().remoteAddress();
}
```

### Q: 如何启用 SSL TLV 解析？

V2 协议自动解析 SSL TLV：

```java
if (msg.command() == HAProxyCommand.PROXY) {
    for (HAProxyTLV tlv : msg.tlvs()) {
        if (tlv.type() == HAProxyTLV.Type.PP2_TYPE_SSL) {
            HAProxySSLTLV sslTlv = (HAProxySSLTLV) tlv;
            boolean clientConnected = sslTlv.client() != 0;
            // 处理 SSL 信息...
        }
    }
}
```

### Q: V1 和 V2 有什么区别？

| 特性 | V1 (文本) | V2 (二进制) |
|------|-----------|-------------|
| 可读性 | 人类可读 | 不可读 |
| 效率 | 较低 | 较高 |
| 扩展性 | 不支持 | 支持 TLV |
| 地址族 | IPv4/IPv6 | IPv4/IPv6/Unix |
| SSL 信息 | 不支持 | 支持 |

### Q: 如何限制 V2 TLV 的大小以防止内存溢出？

```java
// 限制 TLV 最大 1KB
new HAProxyMessageDecoder(1024);

// 禁用 TLV（最佳性能）
new HAProxyMessageDecoder(0);
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/haproxy/
├── HAProxyCommand.java              # 命令枚举 (LOCAL/PROXY)
├── HAProxyConstants.java            # 协议常量
├── HAProxyMessage.java              # 消息容器
├── HAProxyMessageDecoder.java       # 解码器
├── HAProxyMessageEncoder.java       # 编码器
├── HAProxyProtocolException.java    # 协议异常
├── HAProxyProtocolVersion.java      # 版本枚举 (V1/V2)
├── HAProxyProxiedProtocol.java      # 代理协议枚举
├── HAProxySSLTLV.java               # SSL TLV 扩展
├── HAProxyTLV.java                  # 通用 TLV
└── package-info.java
```

### 测试文件（src/test/java）

```
io/netty/handler/codec/haproxy/
├── HAProxyIntegrationTest.java      # 集成测试
├── HAProxyMessageDecoderTest.java   # 解码器单元测试
├── HaProxyMessageEncoderTest.java   # 编码器单元测试
├── HAProxySSLTLVTest.java           # SSL TLV 测试
└── NativeImageHandlerMetadataTest.java
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第四次增量更新 |
