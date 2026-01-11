# codec-mqtt - MQTT 协议编解码器

[根目录](../CLAUDE.md) > **codec-mqtt**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`codec-mqtt` 模块提供 MQTT（Message Queuing Telemetry Transport）协议的编解码支持，包括：
- MQTT 3.1、3.1.1 和 5.0 协议支持
- 所有 MQTT 消息类型的编解码
- MQTT 5.0 属性支持
- QoS 级别处理（0、1、2）
- 遗嘱消息（Last Will）支持
- 订阅选项（No Local、Retain As Published、Retain Handling）
- 主题别名支持
- 用户属性支持

**核心目标**：为 Netty 提供完整的 MQTT 协议支持，用于实现 MQTT Broker 和客户端。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 |
|------|------|
| `MqttDecoder` | MQTT 协议解码器（支持 3.1/3.1.1/5.0） |
| `MqttEncoder` | MQTT 协议编码器（支持 3.1/3.1.1/5.0） |
| `MqttMessage` | MQTT 消息基类 |
| `MqttMessageBuilders` | MQTT 消息构建器 |

### 使用示例

```java
// MQTT 客户端配置
Bootstrap bootstrap = new Bootstrap();
bootstrap.group(eventLoopGroup)
    .channel(SocketChannel.class)
    .handler(new ChannelInitializer<SocketChannel>() {
        @Override
        protected void initChannel(SocketChannel ch) {
            ChannelPipeline p = ch.pipeline();
            p.addLast(MqttEncoder.INSTANCE);
            p.addLast(new MqttDecoder());
            p.addLast(new MqttClientHandler());
        }
    });
```

---

## 对外接口

### 核心消息类型

| 消息类型 | 说明 | 方向 |
|---------|------|------|
| `MqttConnectMessage` | 连接请求 | C → S |
| `MqttConnAckMessage` | 连接确认 | S → C |
| `MqttPublishMessage` | 发布消息 | 双向 |
| `MqttPubAckMessage` | 发布确认（QoS 1） | 双向 |
| `MqttPubRecMessage` | 发布接收（QoS 2） | 双向 |
| `MqttPubRelMessage` | 发布释放（QoS 2） | 双向 |
| `MqttPubCompMessage` | 发布完成（QoS 2） | 双向 |
| `MqttSubscribeMessage` | 订阅主题 | C → S |
| `MqttSubAckMessage` | 订阅确认 | S → C |
| `MqttUnsubscribeMessage` | 取消订阅 | C → S |
| `MqttUnsubAckMessage` | 取消订阅确认 | S → C |
| `MqttPingReqMessage` | 心跳请求 | C → S |
| `MqttPingRespMessage` | 心跳响应 | S → C |
| `MqttDisconnectMessage` | 断开连接 | 双向 |
| `MqttAuthMessage` | 认证消息（MQTT 5.0） | 双向 |

### 核心接口

#### MqttMessage
```java
public class MqttMessage {
    MqttFixedHeader fixedHeader();
    Object variableHeader();
    Object payload();
}
```

#### MqttFixedHeader
```java
public class MqttFixedHeader {
    MqttMessageType messageType();
    boolean isDup();
    MqttQoS qosLevel();
    boolean isRetain();
    int remainingLength();
}
```

### QoS 级别

| QoS | 名称 | 说明 |
|-----|------|------|
| 0 | 至多一次 | 消息可能丢失或重复 |
| 1 | 至少一次 | 消息至少送达一次，可能重复 |
| 2 | 恰好一次 | 消息恰好送达一次，不丢失不重复 |

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-mqtt</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 模块依赖

```
netty-codec-mqtt
├── netty-common
├── netty-buffer
├── netty-transport
└── netty-codec-base
```

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `maxBytesInMessage` | 8092 | 单条 MQTT 消息最大字节数 |
| `maxClientIdLength` | 23 | 客户端 ID 最大长度（MQTT 3.1） |

---

## 数据模型

### MQTT 消息结构

```
Fixed Header (固定头)
├── Message Type (4 bits)
├── DUP flag (1 bit)
├── QoS level (2 bits)
├── Retain flag (1 bit)
└── Remaining Length (1-4 bytes)

Variable Header (可变头, 可选)
├── Packet Identifier (QoS > 0)
└── Properties (MQTT 5.0)

Payload (负载, 可选)
```

### MQTT 5.0 属性

| 属性 ID | 属性名称 | 数据类型 |
|---------|---------|---------|
| 1 | Payload Format Indicator | Byte |
| 2 | Message Expiry Interval | 4-byte |
| 3 | Content Type | UTF-8 String |
| 8 | Response Topic | UTF-8 String |
| 9 | Correlation Data | Binary Data |
| 11 | Subscription Identifier | Variable Byte Integer |
| 17 | Session Expiry Interval | 4-byte |
| 18 | Assigned Client Identifier | UTF-8 String |
| 19 | Server Keep Alive | 2-byte |
| 21 | Authentication Method | UTF-8 String |
| 22 | Authentication Data | Binary Data |
| 23 | Request Problem Information | Byte |
| 24 | Will Delay Interval | 4-byte |
| 25 | Request Response Information | Byte |
| 26 | Response Information | UTF-8 String |
| 28 | Server Reference | UTF-8 String |
| 31 | Reason String | UTF-8 String |
| 33 | Receive Maximum | 2-byte |
| 34 | Topic Alias Maximum | 2-byte |
| 35 | Topic Alias | 2-byte |
| 36 | Maximum QoS | Byte |
| 37 | Retain Available | Byte |
| 38 | User Property | String Pair |
| 39 | Maximum Packet Size | 4-byte |
| 40 | Wildcard Subscription Available | Byte |
| 41 | Subscription Identifier Available | Byte |
| 42 | Shared Subscription Available | Byte |

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/codec/mqtt/`

### 关键测试类
- `MqttDecoderTest` - MQTT 解码测试
- `MqttEncoderTest` - MQTT 编码测试
- `MqttCodecTest` - 集成测试

### 覆盖率
- 单元测试：✅ 完整
- 协议兼容性：支持 MQTT 3.1、3.1.1、5.0

---

## 常见问题 (FAQ)

### Q1: MQTT 3.1、3.1.1 和 5.0 有什么区别？
- **3.1**：初始版本，客户端 ID 限制 23 字节
- **3.1.1**：改进版本，客户端 ID 可达 65535 字节，更严格的错误处理
- **5.0**：重大更新，增加属性、请求/响应模式、主题别名、共享订阅等特性

### Q2: QoS 2 的消息流是怎样的？
```
发布方                    订阅方
  |                         |
  |--PUBLISH (QoS 2)------->|
  |<-----PUBREC-------------|
  |------PUBREL------------>|
  |<-----PUBCOMP------------|
```

### Q3: 如何处理遗嘱消息（Last Will）？
在 CONNECT 消息中设置 `willFlag=true`，并提供 `willTopic` 和 `willMessage`。当客户端异常断开时，Broker 会发送遗嘱消息。

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/codec/mqtt/
├── MqttDecoder.java
├── MqttEncoder.java
├── MqttMessage.java
├── MqttMessageFactory.java
├── MqttMessageBuilders.java
├── MqttFixedHeader.java
├── MqttMessageType.java
├── MqttQoS.java
├── MqttVersion.java
├── MqttConnectMessage.java
├── MqttConnectVariableHeader.java
├── MqttConnectPayload.java
├── MqttConnAckMessage.java
├── MqttConnAckVariableHeader.java
├── MqttConnectReturnCode.java
├── MqttPublishMessage.java
├── MqttPublishVariableHeader.java
├── MqttSubscribeMessage.java
├── MqttSubscribePayload.java
├── MqttTopicSubscription.java
├── MqttSubscriptionOption.java
├── MqttSubAckMessage.java
├── MqttSubAckPayload.java
├── MqttUnsubscribeMessage.java
├── MqttUnsubscribePayload.java
├── MqttUnsubAckMessage.java
├── MqttUnsubAckPayload.java
├── MqttPubAckMessage.java
├── MqttPubRecMessage.java
├── MqttPubRelMessage.java
├── MqttPubCompMessage.java
├── MqttPingReqMessage.java
├── MqttPingRespMessage.java
├── MqttDisconnectMessage.java
├── MqttAuthMessage.java
├── MqttProperties.java
├── MqttCodecUtil.java
└── MqttConstant.java
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
