# example - 示例代码

[根目录](../CLAUDE.md) > **example**

> 本文档由 AI 自动生成，最后更新：2026-01-11 22:15

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 22:15 | 初始化模块文档 |

---

## 模块职责

`example` 模块提供了 **Netty 的完整示例代码**，涵盖各种使用场景和协议。这些示例是学习 Netty 的最佳起点。

**核心功能**：
- 演示 Netty 基本用法
- 展示各种协议的实现
- 提供最佳实践参考
- 帮助理解 Netty API

**包含的示例类别**：
- 基础网络示例（Echo、Discard、Factorial）
- HTTP 示例（静态文件、WebSocket、HTTP/2）
- 协议示例（DNS、Memcache、MQTT、Redis、STOMP）
- 代理示例（HTTP/SOCKS 代理）
- 高级特性示例（流量控制、SSL/TLS）

---

## 示例列表

### 基础示例

| 示例 | 路径 | 说明 |
|-----|------|------|
| Echo | `echo/` | 回显服务器，最简单的 Netty 示例 |
| Discard | `discard/` | 丢弃所有接收到的数据 |
| Factorial | `factorial/` | 阶乘计算，演示有状态协议 |
| LocalEcho | `localecho/` | 本地传输回显 |
| File | `file/` | 零拷贝文件传输 |

### HTTP 示例

| 示例 | 路径 | 说明 |
|-----|------|------|
| HelloWorld | `http/helloworld/` | 最简单的 HTTP 服务器 |
| Snoop | `http/snoop/` | HTTP 请求/响应监视 |
| Upload | `http/upload/` | 文件上传 |
| StaticFile | `http/file/` | 静态文件服务 |
| CORS | `http/cors/` | 跨域资源共享 |
| WebSocket | `http/websocketx/` | WebSocket 服务器/客户端 |
| HTTP/2 | `http2/` | HTTP/2 示例 |
| Tiles | `http2/tiles/` | HTTP/2 服务端推送 |

### 协议示例

| 示例 | 路径 | 说明 |
|-----|------|------|
| DNS | `dns/` | DNS 客户端 |
| Memcache | `memcache/` | Memcache 客户端 |
| MQTT | `mqtt/` | MQTT 客户端/代理 |
| Redis | `redis/` | Redis 客户端 |
| STOMP | `stomp/` | STOMP 客户端 |
| HAProxy | `haproxy/` | HAProxy 协议 |

### 代理示例

| 示例 | 路径 | 说明 |
|-----|------|------|
| HTTP Proxy | `http/` | HTTP 代理服务器 |
| SOCKS Proxy | `socksx/` | SOCKS 代理 |

---

## 快速开始

### 运行 Echo 示例

```bash
# 1. 克隆仓库
git clone https://github.com/netty/netty.git
cd netty/example

# 2. 编译
mvn clean package

# 3. 运行服务器
java -cp target/netty-example-4.2.10.Final.jar \
     io.netty.example.echo.EchoServer

# 4. 运行客户端（新终端）
java -cp target/netty-example-4.2.10.Final.jar \
     io.netty.example.echo.EchoClient
```

### 运行 HTTP 服务器

```bash
# 启动 HTTP HelloWorld 服务器
java -cp target/netty-example-4.2.10.Final.jar \
     io.netty.example.http.helloworld.HttpHelloWorldServer

# 访问 http://localhost:8080/
```

### 运行 WebSocket 服务器

```bash
# 启动 WebSocket 服务器
java -cp target/netty-example-4.2.10.Final.jar \
     io.netty.example.http.websocketx.server.WebSocketServer

# 访问 http://localhost:8080/
```

---

## 代码结构

### 典型示例结构

```
example/src/main/java/io/netty/example/
├── discard/
│   ├── DiscardServer.java           # 服务器主类
│   ├── DiscardServerHandler.java    # 服务器处理器
│   ├── DiscardClient.java           # 客户端主类
│   └── DiscardClientHandler.java    # 客户端处理器
├── echo/
│   ├── EchoServer.java
│   ├── EchoServerHandler.java
│   ├── EchoClient.java
│   └── EchoClientHandler.java
├── http/
│   ├── helloworld/
│   │   ├── HttpHelloWorldServer.java
│   │   ├── HttpHelloWorldServerHandler.java
│   │   └── HttpHelloWorldServerInitializer.java
│   ├── websocketx/
│   │   ├── server/
│   │   └── client/
│   └── snoop/
│       ├── HttpSnoopServer.java
│       └── HttpSnoopClient.java
├── http2/
│   ├── helloworld/
│   └── tiles/
├── factorial/
│   ├── FactorialServer.java
│   ├── FactorialServerHandler.java
│   ├── FactorialClient.java
│   └── FactorialClientHandler.java
└── ...
```

---

## 学习路径

### 1. 入门级（基础概念）

1. **Discard** - 最简单的服务器
   - 学习：ChannelPipeline、ChannelHandler
   - 代码：`DiscardServerHandler.java`

2. **Echo** - 回显服务器
   - 学习：读取和写入数据
   - 代码：`EchoServerHandler.java`

3. **Time** - 时间服务器
   - 学习：构建自定义协议
   - 代码：`time/`

### 2. 中级（协议处理）

4. **Factorial** - 阶乘计算
   - 学习：有状态协议、编解码器
   - 代码：`FactorialServerHandler.java`

5. **HTTP HelloWorld** - HTTP 服务器
   - 学习：HTTP 请求/响应处理
   - 代码：`HttpHelloWorldServerHandler.java`

6. **WebSocket** - WebSocket 服务器
   - 学习：WebSocket 握手和帧处理
   - 代码：`WebSocketServerHandler.java`

### 3. 高级（高级特性）

7. **HTTP/2** - HTTP/2 服务器
   - 学习：HTTP/2 多路复用
   - 代码：`http2/helloworld/`

8. **Proxy** - 代理服务器
   - 学习：流量转发、连接池
   - 代码：`http/snoop/`

9. **File** - 零拷贝文件传输
   - 学习：FileRegion、零拷贝优化
   - 代码：`FileServerHandler.java`

---

## 核心示例详解

### Echo 示例

**服务器**：
```java
public class EchoServer {
    public static void main(String[] args) throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup(1);
        EventLoopGroup workerGroup = new NioEventLoopGroup();

        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)
             .childHandler(new ChannelInitializer<SocketChannel>() {
                 @Override
                 protected void initChannel(SocketChannel ch) {
                     ChannelPipeline p = ch.pipeline();
                     p.addLast(new EchoServerHandler());
                 }
             });

            ChannelFuture f = b.bind(8080).sync();
            f.channel().closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

@ChannelHandler.Sharable
public class EchoServerHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        ctx.write(msg);  // 回显消息
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) {
        ctx.flush();
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        ctx.close();
    }
}
```

### HTTP 服务器

```java
public class HttpHelloWorldServerHandler extends SimpleChannelInboundHandler<HttpObject> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, HttpObject msg) {
        if (msg instanceof HttpRequest) {
            HttpRequest request = (HttpRequest) msg;

            // 构建响应
            FullHttpResponse response = new DefaultFullHttpResponse(
                HTTP_1_1, OK, Unpooled.copiedBuffer("Hello World", CharsetUtil.UTF_8));
            response.headers().set(CONTENT_TYPE, "text/plain; charset=UTF-8");

            ctx.writeAndFlush(response);
        }
    }
}
```

---

## 常见问题 (FAQ)

### Q1: 如何在 IDE 中运行示例？

**答**：
1. 在 IDE 中导入 Netty 项目
2. 找到示例主类（例如 `EchoServer`）
3. 右键运行 `main` 方法

### Q2: 示例是否包含性能优化？

**答**：
- 大多数示例注重**清晰性**而非**性能**
- 生产环境需要根据实际场景优化
- 参考 `microbench` 模块了解性能测试

### Q3: 如何在生产环境使用示例代码？

**答**：
1. 复制示例代码到项目
2. 添加适当的错误处理
3. 添加日志和监控
4. 配置适当的线程池大小
5. 添加安全性配置（SSL/TLS）

### Q4: 示例支持哪些 JDK 版本？

**答**：
- Netty 4.2.x 要求 **JDK 8+**
- 某些特性（如 HTTP/2、QUIC）需要 **JDK 11+**
- 示例代码兼容所有支持的 JDK 版本

### Q5: 示例的构建命令是什么？

**答**：
```bash
# 编译所有示例
cd example
mvn clean package

# 只编译不运行测试
mvn clean package -DskipTests

# 运行特定示例
mvn exec:java -Dexec.mainClass="io.netty.example.echo.EchoServer"
```

---

## 相关文件清单

```
example/
├── src/main/java/io/netty/example/
│   ├── discard/                    # 丢弃示例
│   ├── echo/                       # 回显示例
│   ├── factorial/                  # 阶乘示例
│   ├── file/                       # 文件传输
│   ├── localecho/                  # 本地回显
│   ├── dns/                        # DNS 示例
│   ├── haproxy/                    # HAProxy 示例
│   ├── http/                       # HTTP 示例
│   │   ├── helloworld/
│   │   ├── snoop/
│   │   ├── upload/
│   │   ├── file/
│   │   ├── cors/
│   │   └── websocketx/
│   ├── http2/                      # HTTP/2 示例
│   ├── memcache/                   # Memcache 示例
│   ├── mqtt/                       # MQTT 示例
│   ├── redis/                      # Redis 示例
│   ├── stomp/                      # STOMP 示例
│   ├── proxy/                      # 代理示例
│   ├── ipfilter/                   # IP 过滤
│   ├── securechat/                 # SSL/TLS 聊天
│   └── ...
└── pom.xml
```

---

## 参考资源

- **Netty 官方示例**：https://netty.io/wiki/user-guide.html
- **Netty 示例仓库**：https://github.com/netty/netty/tree/4.2/example
- **Netty Wiki**：https://netty.io/wiki/
- **社区讨论**：https://groups.google.com/g/netty
