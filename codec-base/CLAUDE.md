[根目录](../CLAUDE.md) > **codec-base**

---

# codec-base 模块

## 模块职责

编解码基础抽象层，提供 Netty 所有编解码器的核心抽象和通用实现。包括字节流到消息的转换、消息到字节的转换、帧分割、聚合等基础功能。

## 入口与启动

### 核心抽象类

```
ByteToMessageDecoder (字节流 -> 消息)
├── decode(ChannelHandlerContext, ByteBuf, List<Object>)
├── MERGE_CUMULATOR    # 合并累积器
├── COMPOSITE_CUMULATOR # 组合累积器
└── 子类实现
    ├── ReplayingDecoder
    ├── LengthFieldBasedFrameDecoder
    ├── LineBasedFrameDecoder
    ├── DelimiterBasedFrameDecoder
    ├── FixedLengthFrameDecoder
    └── ...

MessageToMessageDecoder (消息 -> 消息)
├── decode(ChannelHandlerContext, Object, List<Object>)
└── 子类实现（协议特定解码器）

MessageToByteEncoder (消息 -> 字节流)
├── encode(ChannelHandlerContext, Object, ByteBuf)
└── 子类实现（协议特定编码器）

MessageToMessageEncoder (消息 -> 消息)
├── encode(ChannelHandlerContext, Object, List<Object>)
└── 子类实现（协议特定编码器）

ByteToMessageCodec (双向编解码)
MessageToMessageCodec (双向编解码)
```

## 对外接口

### 核心编解码器接口

```
ByteToMessageDecoder
├── 抽象方法
│   └── decode(ctx, in, out)  # 解码逻辑
├── 配置方法
│   ├── setCumulator()        # 设置累积器
│   ├── setSingleDecode()     # 设置单次解码
│   └── setDiscardAfterReads()# 设置丢弃阈值
└── 内部状态
    ├── cumulation            # 累积缓冲区
    └── numReads              # 读取次数

MessageToByteEncoder
├── 抽象方法
│   └── encode(ctx, msg, out) # 编码逻辑
└── preferDirect()           # 是否优先使用 Direct Buffer
```

### 框架解码器

```
DelimiterBasedFrameDecoder
├── 基于分隔符的帧分割
├── 支持多个分隔符
└── 支持最大帧长度限制

LengthFieldBasedFrameDecoder
├── 基于长度字段的帧分割
├── 可配置长度字段偏移和长度
└── 支持长度调整

FixedLengthFrameDecoder
├── 固定长度帧分割
└── 简单高效

LineBasedFrameDecoder
├── 基于换行符的帧分割
├── 支持 \n 和 \r\n
└── 支持最大行长度限制

ReplayingDecoder
├── 状态机式解码
├── 自动处理缓冲不足
└── checkpoint() 机制
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-base</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>
```

### 内部依赖

- `netty-common`
- `netty-buffer`
- `netty-transport`

### 累积器配置

```java
// 合并累积器（默认）：内存复制，适合大多数场景
decoder.setCumulator(ByteToMessageDecoder.MERGE_CUMULATOR);

// 组合累积器：零拷贝，适合多帧场景
decoder.setCumulator(ByteToMessageDecoder.COMPOSITE_CUMULATOR);
```

### 单次解码模式

```java
// 每次只调用一次 decode()，减少 CPU 时间片占用
decoder.setSingleDecode(true);
```

## 数据模型

### 编解码流程

```
网络字节流
    ↓
ByteToMessageDecoder
    ├── 累积缓冲 (cumulation)
    ├── 帧检测/分割
    └── 解码
    ↓
消息对象列表 (List<Object>)
    ↓
MessageToMessageDecoder (可选)
    ↓
下游处理器
```

### 编码流程

```
消息对象
    ↓
MessageToByteEncoder / MessageToMessageEncoder
    ├── 编码
    └── 生成 ByteBuf 或消息
    ↓
网络字节流
```

### Headers 抽象

```
Headers<T> (接口)
├── get(K) / getAll(K)
├── set(K, V) / set(K, V...)
├── add(K, V) / add(K, V...)
├── remove(K) / removeAll(K)
├── contains(K) / contains(K, V)
├── size() / isEmpty()
├── iterator()
└── names()

实现类：
├── DefaultHeaders
├── EmptyHeaders
└── DefaultHeadersImpl
```

## 测试与质量

### 测试文件

- `ByteToMessageDecoderTest.java` - 字节到消息解码器测试
- `MessageToMessageDecoderTest.java` - 消息到消息解码器测试
- `MessageToMessageEncoderTest.java` - 消息到消息编码器测试
- `ReplayingDecoderTest.java` - 重放解码器测试
- `LengthFieldBasedFrameDecoderTest.java` - 长度字段帧解码器测试
- `DelimiterBasedFrameDecoderTest.java` - 分隔符帧解码器测试
- `LineBasedFrameDecoderTest.java` - 行帧解码器测试
- `DefaultHeadersTest.java` - Headers 测试

### 关键测试场景

1. 累积缓冲区管理
2. 帧边界正确性
3. 零拷贝操作
4. 内存泄漏检测
5. 异常处理

## 常见问题 (FAQ)

### Q: 如何实现自定义的字节到消息解码器？

```java
public class MyCustomDecoder extends ByteToMessageDecoder {
    private static final int HEADER_SIZE = 4;
    private static final int MAGIC = 0xCAFEBABE;

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
        // 检查是否有足够的字节
        if (in.readableBytes() < HEADER_SIZE) {
            return; // 等待更多数据
        }

        // 标记当前读位置（以便回滚）
        in.markReaderIndex();

        // 检查魔数
        int magic = in.readInt();
        if (magic != MAGIC) {
            in.resetReaderIndex();
            throw new CorruptedFrameException("Invalid magic number: " + magic);
        }

        // 检查是否有完整消息
        int length = in.readInt();
        if (in.readableBytes() < length) {
            in.resetReaderIndex();
            return; // 等待更多数据
        }

        // 读取消息体
        ByteBuf frame = in.readRetainedSlice(length);
        out.add(frame);
    }
}
```

### Q: MERGE_CUMULATOR 和 COMPOSITE_CUMULATOR 有什么区别？

| 特性 | MERGE_CUMULATOR | COMPOSITE_CUMULATOR |
|------|-----------------|---------------------|
| 内存复制 | 是（需要时） | 否 |
| 零拷贝 | 否 | 是 |
| 适用场景 | 单帧或少帧 | 多帧累积 |
| 性能 | 基准 | 多帧时更优 |

```java
// 默认使用 MERGE_CUMULATOR
// 适合大多数场景，内存连续

// 使用 COMPOSITE_CUMULATOR 适合高吞吐场景
decoder.setCumulator(ByteToMessageDecoder.COMPOSITE_CUMULATOR);
// 零拷贝，减少内存复制
```

### Q: 如何使用 ReplayingDecoder？

```java
public class MyReplayingDecoder extends ReplayingDecoder<MyReplayingDecoder.State> {
    enum State {
        READ_LENGTH,
        READ_CONTENT
    }

    private int length;

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
        switch (state()) {
            case READ_LENGTH:
                // ReplayingDecoder 自动处理缓冲不足
                length = in.readInt();
                checkpoint(State.READ_CONTENT);
                // Fall through

            case READ_CONTENT:
                ByteBuf content = in.readBytes(length);
                out.add(content);
                checkpoint(State.READ_LENGTH);
                break;
        }
    }
}
```

### Q: 如何实现帧解码器？

```java
// 基于分隔符（如 \n）
pipeline.addLast("framer", new DelimiterBasedFrameDecoder(
    8192,           // 最大帧长度
    Delimiters.lineDelimiter() // \n 或 \r\n
));

// 基于长度字段
pipeline.addLast("framer", new LengthFieldBasedFrameDecoder(
    64 * 1024,      // 最大帧长度
    0,              // 长度字段偏移
    4,              // 长度字段长度
    0,              // 长度调整值
    4               // 剥除的字节数
));

// 固定长度
pipeline.addLast("framer", new FixedLengthFrameDecoder(1024));

// 基于行
pipeline.addLast("framer", new LineBasedFrameDecoder(8192));
```

### Q: 如何处理粘包/半包？

**粘包**：多个消息合并成一个字节流

**半包**：一个消息被拆分成多个字节流

使用帧解码器处理：

```java
// 示例：协议格式 [4字节长度][消息体]
pipeline.addLast("frameDecoder",
    new LengthFieldBasedFrameDecoder(64 * 1024, 0, 4, 0, 4));
pipeline.addLast("businessDecoder", new BusinessDecoder());
```

### Q: 如何实现双向编解码器？

```java
// 方式 1：继承 ByteToMessageCodec
public class MyCodec extends ByteToMessageCodec<MyMessage> {
    @Override
    protected void encode(ChannelHandlerContext ctx, MyMessage msg, ByteBuf out) {
        out.writeInt(msg.getLength());
        out.writeBytes(msg.getContent());
    }

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
        int length = in.readInt();
        ByteBuf content = in.readBytes(length);
        out.add(new MyMessage(content));
    }
}

// 方式 2：继承 MessageToMessageCodec
public class MyMessageCodec extends MessageToMessageCodec<ByteBuf, MyMessage> {
    @Override
    protected void encode(ChannelHandlerContext ctx, MyMessage msg, List<Object> out) {
        ByteBuf buf = ctx.alloc().buffer();
        // 编码逻辑...
        out.add(buf);
    }

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf msg, List<Object> out) {
        // 解码逻辑...
        out.add(decodedMessage);
    }
}
```

### Q: @Sharable 注解在编解码器中的使用？

**编码器**通常可以使用 `@Sharable`：

```java
@Sharable
public class MyEncoder extends MessageToByteEncoder<MyMessage> {
    @Override
    protected void encode(ChannelHandlerContext ctx, MyMessage msg, ByteBuf out) {
        // 编码逻辑
    }
}

// 可以共享
static final MyEncoder ENCODER = new MyEncoder();
pipeline.addLast(ENCODER);
```

**解码器**通常**不能**使用 `@Sharable`（有状态）：

```java
// 错误：ByteToMessageDecoder 有状态，不能共享
@Sharable
public class MyDecoder extends ByteToMessageDecoder {
    // 编译通过，但运行时会有问题
}
```

### Q: 如何使用 Headers？

```java
// 创建 Headers
Headers<String, String> headers = new DefaultHeaders<>(
    CharSequenceValueConverter.INSTANCE
);

// 操作
headers.set("Content-Type", "application/json");
headers.add("Set-Cookie", "session=abc");
headers.add("Set-Cookie", "user=john");

// 查询
String contentType = headers.get("Content-Type");
List<String> cookies = headers.getAll("Set-Cookie");

// 遍历
for (Map.Entry<String, String> entry : headers) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

### Q: 如何处理内存泄漏？

使用 `ReferenceCountUtil` 确保正确释放：

```java
@Override
protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
    ByteBuf frame = in.readRetainedSlice(length);

    try {
        // 处理 frame
        MyMessage msg = processFrame(frame);
        out.add(msg); // frame 的引用转移到 msg
    } catch (Exception e) {
        // 处理失败，释放 frame
        frame.release();
        throw e;
    }
}
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/
├── 字节到消息编解码器
│   ├── ByteToMessageDecoder.java           # 字节->消息抽象
│   ├── ByteToMessageCodec.java             # 双向编解码
│   ├── ReplayingDecoder.java               # 状态机解码器
│   ├── ReplayingDecoderByteBuf.java        # ReplayingDecoder 专用 ByteBuf
│   └── DatagramPacketDecoder.java          # UDP 数据包解码器
├── 消息到字节编解码器
│   ├── MessageToByteEncoder.java           # 消息->字节抽象
│   ├── MessageToMessageEncoder.java        # 消息->消息抽象
│   ├── MessageToMessageDecoder.java        # 消息->消息抽象
│   ├── MessageToMessageCodec.java          # 双向消息编解码
│   └── DatagramPacketEncoder.java          # UDP 数据包编码器
├── 帧解码器
│   ├── LengthFieldBasedFrameDecoder.java   # 基于长度字段
│   ├── LengthFieldPrepender.java           # 长度前缀编码器
│   ├── LineBasedFrameDecoder.java          # 基于行
│   ├── DelimiterBasedFrameDecoder.java     # 基于分隔符
│   ├── FixedLengthFrameDecoder.java        # 固定长度
│   └── Delimiters.java                     # 分隔符常量
├── 消息聚合器
│   ├── MessageAggregator.java              # 消息聚合抽象
│   ├── MessageAggregationException.java    # 聚合异常
│   └── ...
├── Headers
│   ├── Headers.java                        # Headers 接口
│   ├── DefaultHeaders.java                 # 默认实现
│   ├── DefaultHeadersImpl.java             # 内部实现
│   ├── EmptyHeaders.java                   # 空 Headers
│   ├── HeadersUtils.java                   # 工具类
│   ├── ValueConverter.java                 # 值转换器接口
│   ├── CharSequenceValueConverter.java     # CharSequence 转换器
│   ├── UnsupportedValueConverter.java      # 不支持转换器
│   └── AsciiHeadersEncoder.java            # ASCII 编码器
├── 通用编解码器
│   ├── StringEncoder.java                  # 字符串编码器
│   ├── StringDecoder.java                  # 字符串解码器
│   ├── ByteArrayEncoder.java               # 字节数组编码器
│   ├── ByteArrayDecoder.java               # 字节数组解码器
│   ├── base64/
│   │   ├── Base64.java                    # Base64 工具
│   │   ├── Base64Encoder.java             # Base64 编码器
│   │   ├── Base64Decoder.java             # Base64 解码器
│   │   └── Base64Dialect.java             # Base64 方言
│   ├── json/
│   │   └── JsonObjectDecoder.java         # JSON 对象解码器
│   └── serialization/
│       ├── ObjectDecoder.java              # Java 序列化解码器
│       ├── ObjectEncoder.java              # Java 序列化编码器
│       ├── CompactObjectInputStream.java   # 紧凑对象输入流
│       ├── CompactObjectOutputStream.java  # 紧凑对象输出流
│       ├── CompatibleObjectEncoder.java    # 兼容编码器
│       ├── ClassResolver.java              # 类解析器接口
│       ├── ClassResolvers.java             # 类解析器工厂
│       └── ...
├── 异常类
│   ├── CodecException.java                 # 编解码异常基类
│   ├── DecoderException.java               # 解码异常
│   ├── EncoderException.java               # 编码异常
│   ├── CorruptedFrameException.java        # 损坏帧异常
│   ├── TooLongFrameException.java          # 帧过长异常
│   └── PrematureChannelClosureException.java # 通道过早关闭异常
├── 工具类
│   ├── CodecOutputList.java                # 编解码输出列表
│   ├── DateFormatter.java                  # 日期格式化
│   ├── DecoderResult.java                  # 解码结果
│   ├── DecoderResultProvider.java          # 解码结果提供者
│   ├── UnsupportedMessageTypeException.java # 不支持消息类型异常
│   └── ...
└── 协议检测
    ├── ProtocolDetectionResult.java        # 协议检测结果
    ├── ProtocolDetectionState.java         # 协议检测状态
    └── ...
```

### 测试文件（src/test/java）

```
io/netty/handler/codec/
├── ByteToMessageDecoderTest.java
├── MessageToMessageDecoderTest.java
├── MessageToMessageEncoderTest.java
├── ReplayingDecoderTest.java
├── ReplayingDecoderByteBufTest.java
├── LengthFieldBasedFrameDecoderTest.java
├── LengthFieldPrependerTest.java
├── LineBasedFrameDecoderTest.java
├── DelimiterBasedFrameDecoderTest.java
├── FixedLengthFrameDecoderTest.java
├── DefaultHeadersTest.java
├── EmptyHeadersTest.java
├── CharSequenceValueConverterTest.java
├── CodecOutputListTest.java
├── DateFormatterTest.java
├── DatagramPacketDecoderTest.java
├── DatagramPacketEncoderTest.java
├── base64/
│   └── Base64Test.java
├── bytes/
│   ├── ByteArrayDecoderTest.java
│   └── ByteArrayEncoderTest.java
├── json/
│   └── JsonObjectDecoderTest.java
├── serialization/
│   ├── CompactObjectSerializationTest.java
│   ├── CompatibleObjectEncoderTest.java
│   └── ...
└── string/
    ├── LineEncoderTest.java
    └── StringDecoderTest.java
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第五次增量更新 |
