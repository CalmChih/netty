[根目录](../CLAUDE.md) > **codec-protobuf**

---

# codec-protobuf 模块

## 模块职责

Google Protocol Buffers (Protobuf) 编解码器，用于高效的二进制序列化协议。支持 Protobuf 2.5.0+ 版本。

## 入口与启动

### 核心类

- **`ProtobufDecoder`** - 解码器，将 ByteBuf 解码为 Protobuf 消息
- **`ProtobufEncoder`** - 编码器，将 Protobuf 消息编码为 ByteBuf
- **`ProtobufVarint32FrameDecoder`** - Varint32 帧解码器
- **`ProtobufVarint32LengthFieldPrepender`** - Varint32 长度前缀编码器

### Pipeline 配置（标准方式）

```java
ChannelPipeline pipeline = ch.pipeline();

// 方式 1：使用 ProtobufVarint32FrameDecoder（Protobuf 专用）
pipeline.addLast("frameDecoder", new ProtobufVarint32FrameDecoder());
pipeline.addLast("protobufDecoder", new ProtobufDecoder(MyMessage.getDefaultInstance()));

pipeline.addLast("frameEncoder", new ProtobufVarint32LengthFieldPrepender());
pipeline.addLast("protobufEncoder", new ProtobufEncoder());

// 方式 2：使用通用 LengthFieldBasedFrameDecoder
pipeline.addLast("frameDecoder",
    new LengthFieldBasedFrameDecoder(1048576, 0, 4, 0, 4));
pipeline.addLast("protobufDecoder",
    new ProtobufDecoder(MyMessage.getDefaultInstance()));

pipeline.addLast("frameEncoder", new LengthFieldPrepender(4));
pipeline.addLast("protobufEncoder", new ProtobufEncoder());
```

## 对外接口

### 编解码器

```
ProtobufDecoder
├── ProtobufDecoder(MessageLite prototype)  # 基本构造
├── ProtobufDecoder(MessageLite, ExtensionRegistry)
└── ProtobufDecoder(MessageLite, ExtensionRegistryLite)

ProtobufEncoder
└── @Sharable（可共享）
```

### 帧处理器

```
ProtobufVarint32FrameDecoder
└── 解析 Varint32 长度前缀，提取完整消息帧

ProtobufVarint32LengthFieldPrepender
└── 添加 Varint32 长度前缀到消息前
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-protobuf</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>

<!-- Protocol Buffers -->
<dependency>
    <groupId>com.google.protobuf</groupId>
    <artifactId>protobuf-java</artifactId>
    <version>3.x.x</version>
</dependency>
```

### 内部依赖

- `netty-common`
- `netty-buffer`
- `netty-transport`
- `netty-codec`

### Protobuf 版本兼容性

| Protobuf 版本 | 支持状态 |
|---------------|----------|
| < 2.5.0       | 不支持   |
| 2.5.0 - 2.x   | 支持     |
| 3.x           | 支持     |

## 数据模型

### Varint32 编码

Protobuf 使用 Varint 编码来压缩整数：

```
Varint32 编码规则：
- 每个字节使用最高位作为"继续"标志
- 低 7 位存储实际数据
- 小整数使用更少的字节

示例：
  300 (0x12C) = 1010 1100 0000 0010 (binary)
  Varint:      1110 1100 0000 0010
               ^^^^                     <- 继续位
```

### 消息格式

```
+------------------+------------------+
| Length (Varint32)| Protobuf Message  |
+------------------+------------------+

Protobuf Message 内部格式：
+--------+--------+------+--------+
| Tag    | Type   | Length| Value  |
+--------+--------+------+--------+
```

### 编解码流程

```
发送端：
MyMessage -> ProtobufEncoder -> ByteBuf -> ProtobufVarint32LengthFieldPrepender -> ByteBuf with length

接收端：
ByteBuf with length -> ProtobufVarint32FrameDecoder -> ByteBuf -> ProtobufDecoder -> MyMessage
```

## 测试与质量

### 测试文件

该模块的测试通常在集成测试或示例代码中验证。

### 关键测试场景

1. 基本 Protobuf 消息编解码
2. Varint32 长度前缀正确性
3. Extension Registry 支持
4. 大消息处理
5. 性能测试

## 常见问题 (FAQ)

### Q: 如何定义和使用 Protobuf 消息？

**1. 定义 .proto 文件：**

```protobuf
// user.proto
syntax = "proto3";

message User {
    int32 id = 1;
    string name = 2;
    string email = 3;
}

message UserList {
    repeated User users = 1;
}
```

**2. 编译生成 Java 类：**

```bash
protoc --java_out=. user.proto
# 生成: User.java, UserList.java
```

**3. 在 Netty 中使用：**

```java
// 编码器直接使用
pipeline.addLast("protobufEncoder", new ProtobufEncoder());

// 解码器需要指定消息类型
pipeline.addLast("protobufDecoder", new ProtobufDecoder(User.getDefaultInstance()));

// 处理消息
@Override
protected void channelRead0(ChannelHandlerContext ctx, User user) {
    System.out.println("Received user: " + user.getName());
}
```

### Q: 如何处理多种 Protobuf 消息类型？

**方式 1：使用包装消息**

```protobuf
message WrapperMessage {
    oneof msg {
        User user = 1;
        UserList userList = 2;
        Product product = 3;
    }
}
```

```java
pipeline.addLast("protobufDecoder", new ProtobufDecoder(WrapperMessage.getDefaultInstance()));

@Override
protected void channelRead0(ChannelHandlerContext ctx, WrapperMessage wrapper) {
    switch (wrapper.getMsgCase()) {
        case USER:
            handleUser(wrapper.getUser());
            break;
        case USER_LIST:
            handleUserList(wrapper.getUserList());
            break;
        case PRODUCT:
            handleProduct(wrapper.getProduct());
            break;
    }
}
```

**方式 2：使用自定义消息鉴别器**

```java
@Sharable
public class ProtobufDecoder extends MessageToMessageDecoder<ByteBuf> {
    private final Map<Integer, MessageLite> prototypes;

    public ProtobufDecoder(Map<Integer, MessageLite> prototypes) {
        this.prototypes = prototypes;
    }

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf msg, List<Object> out) {
        // 读取消息类型标识
        int typeId = msg.readInt();
        MessageLite prototype = prototypes.get(typeId);

        // 使用对应的 prototype 解码
        // ...
    }
}
```

### Q: ProtobufVarint32FrameDecoder 和 LengthFieldBasedFrameDecoder 有什么区别？

| 特性 | ProtobufVarint32FrameDecoder | LengthFieldBasedFrameDecoder |
|------|------------------------------|------------------------------|
| 长度编码 | Varint32 (变长) | 固定长度 |
| 效率 | 小消息更高效 | 处理简单 |
| 配置 | 无需配置 | 需要配置偏移量等 |
| 适用场景 | Protobuf 专用 | 通用二进制协议 |

推荐：
- **纯 Protobuf 通信** -> 使用 `ProtobufVarint32FrameDecoder`
- **混合协议** -> 使用 `LengthFieldBasedFrameDecoder`

### Q: 如何使用 Extension Registry？

```java
// 定义扩展
extend Foo {
    optional int32 my_extension = 123;
}

// 创建 Registry
ExtensionRegistry registry = ExtensionRegistry.newInstance();
registry.add(Foo.myExtension);

// 传递给解码器
pipeline.addLast("protobufDecoder", new ProtobufDecoder(Foo.getDefaultInstance(), registry));
```

### Q: ProtobufEncoder 是线程安全的吗？

是的，`ProtobufEncoder` 使用了 `@Sharable` 注解，可以在线程间共享：

```java
// 创建单个实例
static final ProtobufEncoder ENCODER = new ProtobufEncoder();

// 在多个 Pipeline 中共享
pipeline1.addLast(ENCODER);
pipeline2.addLast(ENCODER);
```

### Q: 如何处理大消息？

```java
// 限制最大消息大小为 16MB
pipeline.addLast("frameDecoder",
    new LengthFieldBasedFrameDecoder(16 * 1024 * 1024, 0, 4, 0, 4));

// 或使用 Varint32 版本（不直接支持大小限制，需要自定义）
```

### Q: ProtobufDecoderNano 是什么？

`ProtobufDecoderNano` 是针对 Android Nano Protobuf 运行时的优化版本，适用于资源受限的环境。标准应用应使用 `ProtobufDecoder`。

### Q: 如何实现双向通信？

```java
// 客户端和服务器端都配置相同的 Pipeline
pipeline.addLast("frameDecoder", new ProtobufVarint32FrameDecoder());
pipeline.addLast("protobufDecoder", new ProtobufDecoder(MyMessage.getDefaultInstance()));
pipeline.addLast("frameEncoder", new ProtobufVarint32LengthFieldPrepender());
pipeline.addLast("protobufEncoder", new ProtobufEncoder());

// 消息处理
@Override
protected void channelRead0(ChannelHandlerContext ctx, MyMessage msg) {
    // 处理接收到的消息
    processMessage(msg);

    // 回复消息
    MyMessage response = buildResponse(msg);
    ctx.writeAndFlush(response);
}
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/protobuf/
├── ProtobufDecoder.java                   # Protobuf 解码器
├── ProtobufDecoderNano.java               # Nano 版本解码器
├── ProtobufEncoder.java                   # Protobuf 编码器
├── ProtobufEncoderNano.java               # Nano 版本编码器
├── ProtobufVarint32FrameDecoder.java      # Varint32 帧解码器
├── ProtobufVarint32LengthFieldPrepender.java # Varint32 长度前缀
└── package-info.java
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第四次增量更新 |
