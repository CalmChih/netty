# codec-dns - DNS 协议编解码器

[根目录](../CLAUDE.md) > **codec-dns**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`codec-dns` 模块提供 DNS（Domain Name System）协议的编解码支持，包括：
- DNS 查询和响应消息的编解码
- DNS 记录的解析和序列化
- 支持 UDP（Datagram）和 TCP 传输
- DNS 记录类型（A、AAAA、CNAME、MX、NS、PTR、SOA、TXT 等）
- DNS 操作码和响应码处理
- EDNS0 扩展支持（ECS 记录）

**核心目标**：为 Netty 提供完整的 DNS 协议支持，用于实现 DNS 客户端和服务端。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 |
|------|------|
| `DnsQuery` | DNS 查询消息接口 |
| `DnsResponse` | DNS 响应消息接口 |
| `DatagramDnsQueryDecoder` | UDP DNS 查询解码器 |
| `DatagramDnsQueryEncoder` | UDP DNS 查询编码器 |
| `DatagramDnsResponseDecoder` | UDP DNS 响应解码器 |
| `DatagramDnsResponseEncoder` | UDP DNS 响应编码器 |
| `TcpDnsQueryDecoder` | TCP DNS 查询解码器 |
| `TcpDnsQueryEncoder` | TCP DNS 查询编码器 |

### 使用示例

```java
// DNS 客户端配置
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(NioDatagramChannel.class)
    .handler(new ChannelInitializer<DatagramChannel>() {
        @Override
        protected void initChannel(DatagramChannel ch) {
            ChannelPipeline p = ch.pipeline();
            p.addLast(new DatagramDnsQueryEncoder());
            p.addLast(new DatagramDnsResponseDecoder());
            p.addLast(new DnsClientHandler());
        }
    });
```

---

## 对外接口

### 核心接口

#### DnsQuery
```java
public interface DnsQuery extends DnsMessage {
    DnsQuery setId(int id);
    DnsQuery setOpCode(DnsOpCode opCode);
    DnsQuery setRecursionDesired(boolean recursionDesired);
    DnsQuery addRecord(DnsSection section, DnsRecord record);
}
```

#### DnsResponse
```java
public interface DnsResponse extends DnsMessage {
    boolean isAuthoritativeAnswer();
    boolean isTruncated();
    boolean isRecursionAvailable();
    DnsResponseCode code();
    DnsResponse setCode(DnsResponseCode code);
}
```

### 消息类型

| 类型 | 说明 |
|------|------|
| `DnsOpCode` | DNS 操作码（QUERY、IQUERY、STATUS 等） |
| `DnsResponseCode` | DNS 响应码（NOERROR、NXDOMAIN、SERVFAIL 等） |
| `DnsSection` | DNS 消息区域（QUESTION、ANSWER、AUTHORITY、ADDITIONAL） |
| `DnsRecordType` | DNS 记录类型（A、AAAA、CNAME、MX、NS、PTR、SOA、TXT 等） |

### 记录类型

| 记录类 | 说明 |
|--------|------|
| `DefaultDnsQuestion` | DNS 查询问题记录 |
| `DefaultDnsPtrRecord` | PTR 记录（反向解析） |
| `DefaultDnsRawRecord` | 原始 DNS 记录 |
| `DnsOptEcsRecord` | EDNS0 客户端子网记录 |
| `DnsOptPseudoRecord` | EDNS0 伪记录 |

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-dns</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 模块依赖

```
netty-codec-dns
├── netty-common
├── netty-buffer
├── netty-transport
└── netty-codec-base
```

---

## 数据模型

### DNS 消息结构

```
DnsMessage (AbstractDnsMessage)
├── Header (ID, Flags, Counts)
├── Question Section (DnsQuestion[])
├── Answer Section (DnsRecord[])
├── Authority Section (DnsRecord[])
└── Additional Section (DnsRecord[])
```

### 记录解码流程

```
ByteBuf → DnsRecordDecoder → DnsRecord
   ↓
DefaultDnsRecordDecoder.decodeRecord()
   ↓
根据 DnsRecordType 创建对应记录实例
```

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/codec/dns/`

### 关键测试类
- `DnsQueryTest` - DNS 查询编解码测试
- `DnsResponseTest` - DNS 响应编解码测试
- `DnsRecordTest` - DNS 记录编解码测试

### 覆盖率
- 单元测试：✅ 完整
- 集成测试：通过 ApacheDS 协议测试

---

## 常见问题 (FAQ)

### Q1: UDP 和 TCP DNS 查询有什么区别？
- **UDP**：默认方式，限制 512 字节，适合普通查询
- **TCP**：用于大于 512 字节的响应，支持完整的 DNS 记录传输

### Q2: 如何处理 DNS 响应截断（TC 标志）？
```java
if (response.isTruncated()) {
    // 重新使用 TCP 查询
    tcpDnsQuery(question);
}
```

### Q3: EDNS0 ECS 记录用于什么？
用于 DNS 服务器基于客户端地理位置返回最优响应，常见于 CDN 场景。

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/codec/dns/
├── DnsQuery.java
├── DnsResponse.java
├── DnsMessage.java
├── DnsOpCode.java
├── DnsResponseCode.java
├── DnsSection.java
├── DnsRecordType.java
├── DatagramDnsQuery.java
├── DatagramDnsQueryDecoder.java
├── DatagramDnsQueryEncoder.java
├── DatagramDnsResponse.java
├── DatagramDnsResponseDecoder.java
├── DatagramDnsResponseEncoder.java
├── TcpDnsQueryDecoder.java
├── TcpDnsQueryEncoder.java
├── TcpDnsResponseDecoder.java
├── TcpDnsResponseEncoder.java
├── DefaultDnsQuery.java
├── DefaultDnsQuestion.java
├── DefaultDnsRecordDecoder.java
├── DefaultDnsRecordEncoder.java
├── DefaultDnsPtrRecord.java
├── DefaultDnsRawRecord.java
├── DefaultDnsOptEcsRecord.java
└── DnsCodecUtil.java
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
