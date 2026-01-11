# codec-redis - Redis 协议编解码器

[根目录](../CLAUDE.md) > **codec-redis**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`codec-redis` 模块提供 Redis 协议（RESP - REdis Serialization Protocol）的编解码支持，包括：
- RESP 协议编解码
- Redis 消息类型支持（简单字符串、错误、整数、批量字符串、数组）
- 流式编解码支持（适用于大消息）
- 内联命令支持
- 消息池优化（减少对象分配）

**核心目标**：为 Netty 提供完整的 Redis 协议支持，用于实现 Redis 客户端和服务端。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 |
|------|------|
| `RedisMessage` | Redis 消息基接口 |
| `RedisDecoder` | RESP 协议解码器 |
| `RedisEncoder` | RESP 协议编码器 |
| `RedisArrayAggregator` | Redis 数组聚合器 |
| `RedisBulkStringAggregator` | Redis 批量字符串聚合器 |

### 使用示例

```java
// Redis 客户端配置
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            p.addLast(new RedisEncoder());
            p.addLast(new RedisBulkStringAggregator());
            p.addLast(new RedisArrayAggregator());
            p.addLast(new RedisDecoder());
            p.addLast(new RedisClientHandler());
        }
    });
```

---

## 对外接口

### 核心接口

#### RedisMessage
```java
public interface RedisMessage {
    // 所有 Redis 消息的基接口
}
```

### 消息类型

| 类型 | 说明 | RESP 类型 |
|------|------|-----------|
| `SimpleStringRedisMessage` | 简单字符串 | `+OK\r\n` |
| `ErrorRedisMessage` | 错误消息 | `-ERR msg\r\n` |
| `IntegerRedisMessage` | 整数 | `:1000\r\n` |
| `BulkStringRedisMessage` | 批量字符串 | `$6\r\nfoobar\r\n` |
| `ArrayHeaderRedisMessage` | 数组头 | `*2\r\n` |
| `ArrayRedisMessage` | 完整数组 | `*2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n` |
| `InlineCommandRedisMessage` | 内联命令 | `GET key` |

### 工具类

| 类名 | 说明 |
|------|------|
| `FixedRedisMessagePool` | 固定消息池（缓存常用消息） |
| `RedisMessageType` | RESP 消息类型枚举 |
| `RedisCodecUtil` | 编解码工具类 |

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-redis</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 模块依赖

```
netty-codec-redis
├── netty-common
├── netty-buffer
├── netty-transport
└── netty-codec-base
```

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `maxInlineMessageLength` | 1024 | 最大内联消息长度 |
| `decodeInlineCommands` | false | 是否解码内联命令 |

---

## 数据模型

### RESP 协议格式

```
简单字符串: +OK\r\n
错误:       -Error message\r\n
整数:       :1000\r\n
批量字符串: $6\r\nfoobar\r\n
数组:       *2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n
NULL:       $-1\r\n
空数组:     *0\r\n
```

### 解码状态机

```
DECODE_TYPE → DECODE_INLINE → 复位
      ↓
DECODE_LENGTH → DECODE_BULK_STRING_EOL → 复位
      ↓
DECODE_BULK_STRING_CONTENT → 复位
```

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/codec/redis/`

### 关键测试类
- `RedisDecoderTest` - RESP 解码测试
- `RedisEncoderTest` - RESP 编码测试
- `RedisArrayAggregatorTest` - 数组聚合测试

### 覆盖率
- 单元测试：✅ 完整
- 协议兼容性：符合 RESP2/RESP3 规范

---

## 常见问题 (FAQ)

### Q1: 何时使用 RedisArrayAggregator？
当需要将分片的数组消息聚合为完整的 `ArrayRedisMessage` 时使用。处理大型数组时可以不使用聚合器，直接处理 `ArrayHeaderRedisMessage` 和后续消息。

### Q2: 什么是内联命令？
Redis 支持简单的文本命令（如 `GET key`），不以 RESP 格式发送。设置 `decodeInlineCommands=true` 可解析这类命令。

### Q3: 如何处理大消息？
使用 `RedisBulkStringAggregator` 和 `RedisArrayAggregator` 进行流式处理，避免一次性加载整个消息到内存。

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/codec/redis/
├── RedisMessage.java
├── RedisDecoder.java
├── RedisEncoder.java
├── RedisArrayAggregator.java
├── RedisBulkStringAggregator.java
├── RedisMessageType.java
├── RedisMessagePool.java
├── FixedRedisMessagePool.java
├── RedisCodecUtil.java
├── RedisConstants.java
├── SimpleStringRedisMessage.java
├── ErrorRedisMessage.java
├── IntegerRedisMessage.java
├── FullBulkStringRedisMessage.java
├── BulkStringHeaderRedisMessage.java
├── BulkStringRedisContent.java
├── ArrayHeaderRedisMessage.java
├── ArrayRedisMessage.java
├── InlineCommandRedisMessage.java
└── Default*RedisMessage.java (各种实现类)
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
