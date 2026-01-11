[根目录](../CLAUDE.md) > **codec-stomp**

---

# codec-stomp 模块

## 模块职责

STOMP (Simple Text-Oriented Messaging Protocol) 协议编解码器，用于实现消息队列客户端和服务端（如 ActiveMQ、RabbitMQ）。

## 入口与启动

### 核心编解码器

- **`StompSubframeDecoder`** - 解码器，将 STOMP 帧解析为子帧
- **`StompSubframeEncoder`** - 编码器，将子帧编码为 STOMP 帧格式
- **`StompSubframeAggregator`** - 聚合器，将分帧内容聚合为完整消息

### Pipeline 配置

```java
ChannelPipeline pipeline = ch.pipeline();
pipeline.addLast("stompDecoder", new StompSubframeDecoder());
pipeline.addLast("stompAggregator", new StompSubframeAggregator(1024 * 1024));
pipeline.addLast("stompEncoder", new StompSubframeEncoder());
pipeline.addLast("stompHandler", new StompHandler());
```

## 对外接口

### STOMP 命令

```
StompCommand
├── CONNECT          # 客户端请求连接
├── CONNECTED        # 服务端确认连接
├── SEND             # 发送消息
├── SUBSCRIBE        # 订阅目的地
├── UNSUBSCRIBE      # 取消订阅
├── ACK              # 确认消息消费
├── NACK             # 拒绝消息
├── BEGIN            # 开始事务
├── COMMIT           # 提交事务
├── ABORT            # 中止事务
├── DISCONNECT       # 断开连接
├── MESSAGE          # 服务端推送消息
├── RECEIPT          # 收据确认
└── ERROR            # 错误消息
```

### 消息结构

```
StompSubframe (接口)
├── StompHeadersSubframe      # 头部子帧
│   ├── command()             # STOMP 命令
│   └── headers()             # 头部键值对
│       ├── StompHeaders 常量
│       │   ├── HOST
│       │   ├── LOGIN
│       │   ├── PASSCODE
│       │   ├── ACCEPT_VERSION
│       │   ├── DESTINATION
│       │   ├── ID
│       │   ├── SUBSCRIPTION
│       │   ├── MESSAGE_ID
│       │   ├── RECEIPT_ID
│       │   ├── CONTENT_TYPE
│       │   ├── CONTENT_LENGTH
│       │   └── ...
│       └── get(key) / getAll(key)
└── StompContentSubframe      # 内容子帧
    ├── content()             # ByteBuf 内容
    └── LastStompContentSubframe # 最后内容子帧
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-stomp</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>
```

### 内部依赖

- `netty-common`
- `netty-buffer`
- `netty-transport`
- `netty-codec`

### 解码器配置

```java
// 默认配置
new StompSubframeDecoder();

// 自定义配置
new StompSubframeDecoder(
    maxLineLength,  // 最大行长度（默认 1024）
    maxChunkSize,   // 最大块大小（默认 8132）
    validateHeaders // 是否验证头部（默认 false）
);
```

### 内存消耗控制

解码器通过两个参数控制内存消耗：

1. **`maxLineLength`** - 限制命令行和头部行的最大长度
2. **`maxChunkSize`** - 限制内容块的最大大小，内容会被分块处理

## 数据模型

### STOMP 帧格式

```
COMMAND
header1:value1
header2:value2

Body^@

示例（CONNECT）：
CONNECT
accept-version:1.2
host:localhost

^@
```

### 消息类型层次

```
StompSubframe (接口)
    ├── StompHeadersSubframe (接口)
    │   └── DefaultStompHeadersSubframe
    └── StompContentSubframe (接口)
        ├── DefaultStompContentSubframe
        └── LastStompContentSubframe
            └── DefaultLastStompContentSubframe

StompFrame (完整帧接口，继承头部和最后内容)
    └── DefaultStompFrame
```

### 消息聚合流程

```
StompSubframeDecoder 输出：
    ├── StompHeadersSubframe
    ├── StompContentSubframe (0-N 个)
    └── LastStompContentSubframe

StompSubframeAggregator 聚合后：
    └── StompFrame (完整帧)
```

## 测试与质量

### 测试文件

- `StompSubframeDecoderTest.java` - 解码器测试
- `StompSubframeEncoderTest.java` - 编码器测试
- `StompSubframeAggregatorTest.java` - 聚合器测试
- `StompHeadersTest.java` - 头部测试
- `StompCommandDecodeTest.java` - 命令解析测试
- `DefaultStompFrameTest.java` - 帧测试

### 关键测试场景

1. 基本 STOMP 命令解析（CONNECT、SEND、SUBSCRIBE 等）
2. 头部解析（包括转义序列）
3. 分块内容处理
4. 大消息聚合
5. 错误处理（超长行、无效命令等）

## 常见问题 (FAQ)

### Q: 如何实现一个基本的 STOMP 客户端？

```java
public class StompClient {
    public static void main(String[] args) {
        Bootstrap b = new Bootstrap();
        b.group(new NioEventLoopGroup())
         .channel(NioSocketChannel.class)
         .handler(new ChannelInitializer<SocketChannel>() {
             @Override
             protected void initChannel(SocketChannel ch) {
                 ch.pipeline()
                   .addLast(new StompSubframeDecoder())
                   .addLast(new StompSubframeAggregator(1048576))
                   .addLast(new StompSubframeEncoder())
                   .addLast(new StompClientHandler());
             }
         });
    }
}

public class StompClientHandler extends SimpleChannelInboundHandler<StompFrame> {
    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        // 发送 CONNECT 帧
        StompHeaders connectHeaders = new DefaultStompHeaders();
        connectHeaders.set(StompHeaders.HOST, "localhost");
        connectHeaders.set(StompHeaders.ACCEPT_VERSION, "1.2");
        ctx.writeAndFlush(new DefaultStompFrame(StompCommand.CONNECT, connectHeaders));
    }

    @Override
    protected void channelRead0(ChannelHandlerContext ctx, StompFrame frame) {
        if (frame.command() == StompCommand.CONNECTED) {
            System.out.println("Connected to STOMP server");
            // 订阅目的地
            StompHeaders subscribeHeaders = new DefaultStompHeaders();
            subscribeHeaders.set(StompHeaders.DESTINATION, "/queue/test");
            subscribeHeaders.set(StompHeaders.ID, "sub-1");
            ctx.writeAndFlush(new DefaultStompFrame(StompCommand.SUBSCRIBE, subscribeHeaders));
        } else if (frame.command() == StompCommand.MESSAGE) {
            System.out.println("Received: " + frame.content().toString(CharsetUtil.UTF_8));
        }
    }
}
```

### Q: 如何发送消息到目的地？

```java
StompHeaders headers = new DefaultStompHeaders();
headers.set(StompHeaders.DESTINATION, "/queue/test");
headers.set(StompHeaders.CONTENT_TYPE, "text/plain");

DefaultStompFrame frame = new DefaultStompFrame(StompCommand.SEND, headers);
frame.content().writeCharSequence("Hello, STOMP!", CharsetUtil.UTF_8);
channel.writeAndFlush(frame);
```

### Q: 如何处理消息确认（ACK/NACK）？

```java
// 订阅时设置 ack 模式
StompHeaders headers = new DefaultStompHeaders();
headers.set(StompHeaders.DESTINATION, "/queue/test");
headers.set(StompHeaders.ID, "sub-1");
headers.set(StompHeaders.ACK, "client"); // 或 "client-individual"

// 收到消息后发送 ACK
StompHeaders ackHeaders = new DefaultStompHeaders();
ackHeaders.set(StompHeaders.SUBSCRIPTION, "sub-1");
ackHeaders.set(StompHeaders.MESSAGE_ID, messageId);
DefaultStompFrame ack = new DefaultStompFrame(StompCommand.ACK, ackHeaders);
channel.writeAndFlush(ack);
```

### Q: 如何处理事务？

```java
// 开始事务
StompHeaders beginHeaders = new DefaultStompHeaders();
beginHeaders.set(StompHeaders.TRANSACTION, "tx1");
channel.writeAndFlush(new DefaultStompFrame(StompCommand.BEGIN, beginHeaders));

// 在事务中发送消息
StompHeaders sendHeaders = new DefaultStompHeaders();
sendHeaders.set(StompHeaders.DESTINATION, "/queue/test");
sendHeaders.set(StompHeaders.TRANSACTION, "tx1");
channel.writeAndFlush(new DefaultStompFrame(StompCommand.SEND, sendHeaders));

// 提交事务
StompHeaders commitHeaders = new DefaultStompHeaders();
commitHeaders.set(StompHeaders.TRANSACTION, "tx1");
channel.writeAndFlush(new DefaultStompFrame(StompCommand.COMMIT, commitHeaders));
```

### Q: 头部值中的转义序列如何处理？

解码器会自动处理 STOMP 1.2+ 的转义序列：

| 转义序列 | 实际字符 |
|----------|----------|
| `\r`     | CR (回车) |
| `\n`     | LF (换行) |
| `\c`     | `:` (冒号) |
| `\\`     | `\` (反斜杠) |

```java
// 编码时自动转义
headers.set("key", "value:with\rcolon"); // 实际发送: key:value\rc\rcolon
```

### Q: 为什么需要 StompSubframeAggregator？

`StompSubframeDecoder` 会将消息拆分为：
1. 一个 `StompHeadersSubframe`（头部）
2. 多个 `StompContentSubframe`（内容分块）
3. 一个 `LastStompContentSubframe`（结束标记）

`StompSubframeAggregator` 会将这些子帧聚合成一个完整的 `StompFrame`，简化处理逻辑。

### Q: 如何处理接收到的完整帧？

```java
@ChannelHandler.Sharable
public class MyStompHandler extends SimpleChannelInboundHandler<StompFrame> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, StompFrame frame) {
        StompCommand command = frame.command();
        StompHeaders headers = frame.headers();
        ByteBuf content = frame.content();

        switch (command) {
            case MESSAGE:
                String destination = headers.get(StompHeaders.DESTINATION);
                String body = content.toString(CharsetUtil.UTF_8);
                System.out.println("Message from " + destination + ": " + body);
                break;
            case RECEIPT:
                String receiptId = headers.get(StompHeaders.RECEIPT_ID);
                System.out.println("Receipt: " + receiptId);
                break;
            case ERROR:
                String errorMsg = content.toString(CharsetUtil.UTF_8);
                System.err.println("Error: " + errorMsg);
                break;
        }
    }
}
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/stomp/
├── DefaultLastStompContentSubframe.java   # 默认最后内容子帧
├── DefaultStompContentSubframe.java       # 默认内容子帧
├── DefaultStompFrame.java                 # 默认完整帧
├── DefaultStompHeaders.java               # 默认头部实现
├── DefaultStompHeadersSubframe.java       # 默认头部子帧
├── LastStompContentSubframe.java          # 最后内容子帧接口
├── StompCommand.java                      # STOMP 命令枚举
├── StompConstants.java                    # 协议常量
├── StompContentSubframe.java              # 内容子帧接口
├── StompFrame.java                        # 完整帧接口
├── StompHeaders.java                      # 头部接口
├── StompHeadersSubframe.java              # 头部子帧接口
├── StompSubframe.java                     # 子帧基接口
├── StompSubframeAggregator.java           # 子帧聚合器
├── StompSubframeDecoder.java              # 子帧解码器
├── StompSubframeEncoder.java              # 子帧编码器
└── package-info.java
```

### 测试文件（src/test/java）

```
io/netty/handler/codec/stomp/
├── DefaultStompFrameTest.java             # 帧测试
├── NativeImageHandlerMetadataTest.java
├── StompCommandDecodeTest.java            # 命令解析测试
├── StompHeadersTest.java                  # 头部测试
├── StompSubframeAggregatorTest.java       # 聚合器测试
├── StompSubframeDecoderTest.java          # 解码器测试
├── StompSubframeEncoderTest.java          # 编码器测试
└── StompTestConstants.java                # 测试常量
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第四次增量更新 |
