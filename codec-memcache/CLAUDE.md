[根目录](../CLAUDE.md) > **codec-memcache**

---

# codec-memcache 模块

## 模块职责

Memcache 协议编解码器，支持 Memcached 二进制协议（Binary Protocol）。提供完整的 Memcache 客户端/服务端编解码能力。

## 入口与启动

### 核心编解码器

- **`BinaryMemcacheClientCodec`** - 客户端编解码器
  - 组合了 `BinaryMemcacheResponseDecoder` 和 `BinaryMemcacheRequestEncoder`
  - 支持请求-响应计数和缺失响应检测

- **`BinaryMemcacheServerCodec`** - 服务端编解码器
  - 组合了 `BinaryMemcacheRequestDecoder` 和 `BinaryMemcacheResponseEncoder`

### 独立编解码器

- `BinaryMemcacheRequestDecoder` / `BinaryMemcacheRequestEncoder` - 请求编解码
- `BinaryMemcacheResponseDecoder` / `BinaryMemcacheResponseEncoder` - 响应编解码

## 对外接口

### 核心消息类型

```
io.netty.handler.codec.memcache
├── MemcacheMessage              # Memcache 消息基接口
├── MemcacheContent              # 内容片段
├── LastMemcacheContent          # 最后一个内容片段
└── FullMemcacheMessage          # 完整消息（包含头部+内容）

io.netty.handler.codec.memcache.binary
├── BinaryMemcacheMessage        # 二进制协议消息接口
│   ├── magic() / setMagic()     # 魔数字节
│   ├── opcode() / setOpcode()   # 操作码
│   ├── keyLength()              # 键长度
│   ├── extrasLength()           # 额外数据长度
│   ├── totalBodyLength()        # 消息体总长度
│   ├── opaque() / setOpaque()   # 不透明值
│   ├── cas() / setCas()         # CAS 标识符
│   ├── key() / setKey()         # 键（ByteBuf）
│   └── extras() / setExtras()   # 额外数据（ByteBuf）
├── BinaryMemcacheRequest        # 请求消息接口
└── BinaryMemcacheResponse       # 响应消息接口
```

### 操作码（Opcodes）

`BinaryMemcacheOpcodes` 定义了所有 Memcache 操作码：

- `GET`、`SET`、`DELETE`、`INCREMENT`、`DECREMENT`、`QUIT` 等
- `GETQ`、`SETQ` 等静默操作（无响应）

### 响应状态码

`BinaryMemcacheResponseStatus` 定义响应状态：

- `SUCCESS` - 成功
- `KEY_NOT_FOUND` - 键不存在
- `KEY_EXISTS` - 键已存在（用于 ADD）
- `VALUE_TOO_LARGE` - 值过大
- `INVALID_ARGUMENTS` - 无效参数
- 等

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-memcache</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>
```

### 内部依赖

- `netty-common`
- `netty-buffer`
- `netty-transport`
- `netty-codec-base`

### 典型 Pipeline 配置

```java
// 客户端
ChannelPipeline pipeline = ch.pipeline();
pipeline.addLast(new BinaryMemcacheClientCodec());
pipeline.addLast(new BinaryMemcacheObjectAggregator(65536));
pipeline.addLast(new MemcacheClientHandler());

// 服务端
ChannelPipeline pipeline = ch.pipeline();
pipeline.addLast(new BinaryMemcacheServerCodec());
pipeline.addLast(new BinaryMemcacheObjectAggregator(65536));
pipeline.addLast(new MemcacheServerHandler());
```

## 数据模型

### 消息结构

二进制协议消息格式：

```
+--------------+---------------+---------------+---------------+
| Magic (1B)   | Opcode (1B)   | Key Length (2B) | Extras (1B) |
+--------------+---------------+---------------+---------------+
| Data Type (1B)| Reserved (2B)  | Total Body (4B)               |
+--------------+---------------+---------------+---------------+
| Opaque (4B)  | CAS (8B)      | Extras (N)    | Key (M)       |
+--------------+---------------+---------------+---------------+
| Value (P)    |                                       |
+--------------+---------------------------------------+
```

### 消息类型层次

```
MemcacheMessage (接口)
    ├── BinaryMemcacheMessage (接口)
    │   ├── BinaryMemcacheRequest
    │   │   ├── DefaultBinaryMemcacheRequest
    │   │   └── FullBinaryMemcacheRequest
    │   └── BinaryMemcacheResponse
    │       ├── DefaultBinaryMemcacheResponse
    │       └── FullBinaryMemcacheResponse
    ├── MemcacheContent
    │   ├── DefaultMemcacheContent
    │   └── DefaultLastMemcacheContent
    └── FullMemcacheMessage (组合接口)
```

## 测试与质量

### 测试文件

- `BinaryMemcacheDecoderTest.java` - 解码器测试
- `BinaryMemcacheEncoderTest.java` - 编码器测试
- `BinaryMemcacheMessageTest.java` - 消息测试
- `BinaryMemcacheObjectAggregatorTest.java` - 聚合器测试

### 关键测试场景

1. 消息编解码的正确性
2. 分块消息的聚合
3. CAS 操作的正确性
4. 错误响应的处理

## 常见问题 (FAQ)

### Q: 如何实现一个简单的 Memcache GET 请求？

```java
BinaryMemcacheRequest request = new DefaultBinaryMemcacheRequest();
request.setOpcode(BinaryMemcacheOpcodes.GET);
request.setKey(Unpooled.wrappedBuffer("myKey".getBytes()));
channel.writeAndFlush(request);
```

### Q: 如何处理分块响应？

使用 `BinaryMemcacheObjectAggregator` 将分块内容聚合成完整消息：

```java
pipeline.addLast(new BinaryMemcacheObjectAggregator(maxContentLength));
```

### Q: ClientCodec 和 ServerCodec 有什么区别？

- `ClientCodec` 包含请求编码器和响应解码器
- `ServerCodec` 包含请求解码器和响应编码器
- 都支持可配置的块大小和缺失响应检测

### Q: 如何使用 CAS（Compare-And-Swap）？

```java
BinaryMemcacheRequest request = new DefaultBinaryMemcacheRequest();
request.setOpcode(BinaryMemcacheOpcodes.SET);
request.setKey(Unpooled.wrappedBuffer("key".getBytes()));
request.setCas(previousCasValue); // 从之前的 GET 响应中获取
// ... 设置其他字段
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/memcache/
├── AbstractMemcacheObject.java           # 抽象消息对象
├── AbstractMemcacheObjectAggregator.java # 抽象聚合器
├── AbstractMemcacheObjectDecoder.java    # 抽象解码器
├── AbstractMemcacheObjectEncoder.java    # 抽象编码器
├── DefaultLastMemcacheContent.java       # 默认最后内容
├── DefaultMemcacheContent.java           # 默认内容
├── FullMemcacheMessage.java              # 完整消息接口
├── LastMemcacheContent.java              # 最后内容接口
├── MemcacheContent.java                  # 内容接口
├── MemcacheMessage.java                  # 消息接口
└── MemcacheObject.java                   # 对象接口

io/netty/handler/codec/memcache/binary/
├── AbstractBinaryMemcacheDecoder.java    # 抽象二进制解码器
├── AbstractBinaryMemcacheEncoder.java    # 抽象二进制编码器
├── AbstractBinaryMemcacheMessage.java    # 抽象二进制消息
├── BinaryMemcacheClientCodec.java        # 客户端编解码器
├── BinaryMemcacheMessage.java            # 二进制消息接口
├── BinaryMemcacheObjectAggregator.java   # 对象聚合器
├── BinaryMemcacheOpcodes.java            # 操作码定义
├── BinaryMemcacheRequest.java            # 请求接口
├── BinaryMemcacheRequestDecoder.java     # 请求解码器
├── BinaryMemcacheRequestEncoder.java     # 请求编码器
├── BinaryMemcacheResponse.java           # 响应接口
├── BinaryMemcacheResponseDecoder.java    # 响应解码器
├── BinaryMemcacheResponseEncoder.java    # 响应编码器
├── BinaryMemcacheResponseStatus.java     # 响应状态码
├── BinaryMemcacheServerCodec.java        # 服务端编解码器
├── DefaultBinaryMemcacheRequest.java     # 默认请求实现
├── DefaultBinaryMemcacheResponse.java    # 默认响应实现
├── DefaultFullBinaryMemcacheRequest.java # 默认完整请求
├── DefaultFullBinaryMemcacheResponse.java# 默认完整响应
├── FullBinaryMemcacheRequest.java        # 完整请求接口
└── FullBinaryMemcacheResponse.java       # 完整响应接口
```

### 测试文件（src/test/java）

```
io/netty/handler/codec/memcache/binary/
├── BinaryMemcacheDecoderTest.java
├── BinaryMemcacheEncoderTest.java
├── BinaryMemcacheMessageTest.java
├── BinaryMemcacheObjectAggregatorTest.java
├── DefaultFullBinaryMemcacheRequestTest.java
├── DefaultFullBinaryMemcacheResponseTest.java
├── FullMemcacheMessageRequestTest.java
└── FullMemcacheMessageResponseTest.java
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第四次增量更新 |
