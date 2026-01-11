[根目录](../CLAUDE.md) > **transport-native-unix-common**

---

# transport-native-unix-common 模块

## 模块职责

Unix 原生传输通用代码库，为 Linux epoll、macOS/BSD kqueue、Linux io_uring 等原生传输提供共享的 Unix 特定功能。包括 Unix 域套接字、文件描述符操作、JNI 基础设施等。

## 入口与启动

### 核心类

```
io.netty.channel.unix
├── Unix                      # Unix 原生传输静态类
├── UnixChannel               # Unix 通道接口
├── FileDescriptor            # 文件描述符包装类
├── Socket                    # Socket 操作类
├── Errors                    # Unix 错误码映射
├── PeerCredentials           # 对等凭据
└── 域套接字相关
    ├── DomainSocketChannel           # Unix 域套接字通道
    ├── ServerDomainSocketChannel     # 服务端域套接字
    ├── DomainDatagramChannel         # Unix 域数据报通道
    ├── DomainSocketAddress           # Unix 域地址
    └── DomainSocketChannelConfig     # 域套接字配置
```

### 使用条件

Unix 原生传输仅在支持的操作系统上可用：

```java
// 检查 Unix 传输是否可用
if (FileDescriptor.available()) {
    // 使用 Unix 域套接字
    EventLoopGroup group = new EpollEventLoopGroup(); // Linux
    // 或
    EventLoopGroup group = new KqueueEventLoopGroup(); // macOS/BSD
}
```

## 对外接口

### UnixChannel 接口

```
UnixChannel (接口)
├── fd()                     # 获取文件描述符
└── extends Channel

DomainSocketChannel (接口)
├── remoteAddress()          # DomainSocketAddress
├── localAddress()           # DomainSocketAddress
├── config()                 # DomainSocketChannelConfig
└── extends UnixChannel, DuplexChannel
```

### DomainSocketAddress

```java
// 创建 Unix 域套接字地址
DomainSocketAddress address = new DomainSocketAddress("/tmp/mysocket.sock");

// 路径
String path = address.path(); // "/tmp/mysocket.sock"
```

### ChannelOptions

```
UnixChannelOption
├── SO_DOMAIN                # 域套接字路径
├── SO_PEERCRED              # 对等凭据
├── SO_RCVBUF                # 接收缓冲区大小
├── SO_SNDBUF                # 发送缓冲区大小
├── SO_REUSEADDR             # 地址重用
├── SO_REUSEPORT             # 端口重用
└── ...
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-unix-common</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
    <classifier>linux-x86_64</classifier> <!-- 或其他平台 -->
</dependency>
```

### 内部依赖

- `netty-common`
- `netty-buffer`
- `netty-transport`

### JVM 参数

```bash
# 指定原生库路径
-Djava.library.path=/path/to/native/libs

# 启用 Unix 域套接字（自动检测）
-Dio.netty.transport.noNative=false
```

## 数据模型

### Unix 域套接字地址

```java
// 文件系统路径
/tmp/mysocket.sock
/var/run/service.sock
abstract@socket_name  # Linux 抽象命名空间（不以 / 开头）
```

### 域套接字类型

```
SOCK_STREAM      # 面向连接的流套接字（类似 TCP）
SOCK_DGRAM       # 无连接的数据报套接字（类似 UDP）

DomainSocketChannel       # SOCK_STREAM
ServerDomainSocketChannel # SOCK_STREAM 服务端
DomainDatagramChannel    # SOCK_DGRAM
```

### 文件描述符操作

```
FileDescriptor
├── fd                       # 原始文件描述符 (int)
├── close()                  # 关闭文件描述符
├── markClosed()             # 标记为已关闭
└── isOpen()                 # 检查是否打开
```

## 测试与质量

### 测试文件

- `NativeInetAddressTest.java` - 原生 InetAddress 测试
- `UnixChannelUtilTest.java` - Unix 通道工具测试

### 关键测试场景

1. Unix 域套接字连接
2. 文件描述符管理
3. 对等凭据获取
4. 原生库加载
5. 跨平台兼容性

## 常见问题 (FAQ)

### Q: 如何使用 Unix 域套接字创建服务端？

```java
// Linux (epoll)
EventLoopGroup group = new EpollEventLoopGroup();
ServerDomainSocketChannel channel = new EpollServerDomainSocketChannel();

ServerBootstrap b = new ServerBootstrap();
b.group(group)
 .channel(EpollServerDomainSocketChannel.class)
 .handler(new ChannelInitializer<ServerDomainSocketChannel>() {
     @Override
     protected void initChannel(ServerDomainSocketChannel ch) {
         ch.pipeline().addLast(new UnixDomainSocketHandler());
     }
 });

// 绑定到 Unix 域套接字路径
b.bind(new DomainSocketAddress("/tmp/myserver.sock")).sync();
```

### Q: 如何创建 Unix 域套接字客户端？

```java
EventLoopGroup group = new EpollEventLoopGroup();

Bootstrap b = new Bootstrap();
b.group(group)
 .channel(EpollDomainSocketChannel.class)
 .handler(new ChannelInitializer<DomainSocketChannel>() {
     @Override
     protected void initChannel(DomainSocketChannel ch) {
         ch.pipeline().addLast(new ClientHandler());
     }
 });

// 连接到 Unix 域套接字
b.connect(new DomainSocketAddress("/tmp/myserver.sock")).sync();
```

### Q: 如何使用抽象命名空间（Linux）？

```java
// Linux 抽象命名空间（不以 / 开头）
// 不创建文件系统文件，进程间自动清理

String abstractName = "abstract@mysocket"; // 或直接 "mysocket"
b.bind(new DomainSocketAddress(abstractName)).sync();
```

### Q: 如何获取对等凭据（Peer Credentials）？

```java
@Sharable
public class CredentialHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        if (ctx.channel() instanceof UnixChannel) {
            UnixChannel unixChannel = (UnixChannel) ctx.channel();

            // 获取对等凭据
            PeerCredentials creds = PeerCredentials.get(unixChannel.fd().intValue());

            System.out.println("Peer PID: " + creds.pid());
            System.out.println("Peer UID: " + creds.uid());
            System.out.println("Peer GID: " + creds.gid());
        }
        ctx.fireChannelActive();
    }
}
```

### Q: Unix 域套接字相比 TCP 有什么优势？

| 特性 | Unix 域套接字 | TCP |
|------|--------------|-----|
| 性能 | 更高（无网络栈开销） | 较低 |
| 延迟 | 极低 | 较高 |
| 安全性 | 文件系统权限 | 端口暴露 |
| 跨机器 | 否 | 是 |
| 传递文件描述符 | 支持 | 不支持 |

使用场景：
- **本地进程通信**
- **容器内服务通信**
- **需要传递文件描述符**
- **需要高性能 IPC**

### Q: 如何通过 Unix 域套接字传递文件描述符？

```java
// 发送文件描述符
FileDescriptor fdToSend = ...; // 要发送的文件描述符

ByteBuf buf = ctx.alloc().buffer();
// ... 写入辅助数据

// 使用 JNI 方法发送文件描述符（需要原生代码支持）
// 通常由更高级的抽象处理
```

### Q: 如何处理权限问题？

```bash
# Unix 域套接字文件权限
# 服务端创建套接字文件，客户端需要读取权限

# 设置套接字目录权限
mkdir -p /tmp/mysockets
chmod 777 /tmp/mysockets

# 或使用抽象命名空间（无权限问题）
```

### Q: 如何在不同原生传输间切换？

```java
EventLoopGroup group;
Class<? extends Channel> channelClass;

if (Epoll.isAvailable()) {
    group = new EpollEventLoopGroup();
    channelClass = EpollDomainSocketChannel.class;
} else if (KQueue.isAvailable()) {
    group = new KqueueEventLoopGroup();
    channelClass = KqueueDomainSocketChannel.class;
} else {
    throw new UnsupportedOperationException("Unix socket not available");
}

ServerBootstrap b = new ServerBootstrap();
b.group(group)
 .channel(channelClass)
 // ...
```

### Q: 如何配置域套接字选项？

```java
ServerBootstrap b = new ServerBootstrap();
b.group(group)
 .channel(EpollServerDomainSocketChannel.class)
 .option(ChannelOption.SO_RCVBUF, 1024 * 32)
 .option(ChannelOption.SO_SNDBUF, 1024 * 32)
 .option(UnixChannelOption.SO_REUSEADDR, true)
 .option(UnixChannelOption.SO_REUSEPORT, true);
```

### Q: 域数据报套接字如何使用？

```java
// Unix 域数据报（类似 UDP，但本地）
EventLoopGroup group = new EpollEventLoopGroup();

Bootstrap b = new Bootstrap();
b.group(group)
 .channel(EpollDomainDatagramChannel.class)
 .handler(new DatagramHandler());

// 绑定
DomainDatagramChannel ch = (DomainDatagramChannel) b.bind(
    new DomainSocketAddress("/tmp/client.sock")
).channel();

// 发送数据报
DomainSocketAddress target = new DomainSocketAddress("/tmp/server.sock");
ByteBuf data = Unpooled.copiedBuffer("Hello", CharsetUtil.UTF_8);
ch.writeAndFlush(new DatagramPacket(data, target));
```

### Q: 如何检查 Unix 原生传输是否可用？

```java
// 检查 epoll（Linux）
boolean epollAvailable = Epoll.isAvailable();

// 检查 kqueue（macOS/BSD）
boolean kqueueAvailable = KQueue.isAvailable();

// 检查 io_uring（Linux 5.1+）
boolean ioUringAvailable = IoUring.isAvailable();

// 获取不可用原因
if (!epollAvailable) {
    Throwable cause = Epoll.unavailabilityCause();
    System.err.println("epoll not available: " + cause.getMessage());
}
```

### Q: 如何处理套接字文件已存在？

```java
File socketFile = new File("/tmp/myserver.sock");

// 在绑定前删除旧文件
if (socketFile.exists()) {
    boolean deleted = socketFile.delete();
    if (!deleted) {
        throw new IOException("Failed to delete existing socket file");
    }
}

// 绑定
b.bind(new DomainSocketAddress(socketFile.getAbsolutePath())).sync();
```

### Q: 如何使用 UnixChannelUtil 工具类？

```java
// 检查是否为有效的 Unix 域套接字路径
boolean valid = UnixChannelUtil.isValidSocketPath("/tmp/mysocket.sock");

// 创建目录（如果不存在）
UnixChannelUtil.createSocketFile("/tmp/mysockets/mysocket.sock");

// 获取套接字文件的所有者
String owner = UnixChannelUtil.getSocketFileOwner("/tmp/mysocket.sock");
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/channel/unix/
├── Unix.java                          # Unix 原生传输入口
├── UnixChannel.java                   # Unix 通道接口
├── FileDescriptor.java                # 文件描述符包装类
├── Socket.java                        # Socket 操作类
├── Errors.java                        # 错误码常量
├── ErrorsStaticallyReferencedJniMethods.java
├── Limits.java                        # 系统限制
├── LimitsStaticallyReferencedJniMethods.java
├── NativeInetAddress.java             # 原生 InetAddress
├── PeerCredentials.java               # 对等凭据
├── UnixChannelUtil.java               # Unix 通道工具
├── UnixChannelOption.java             # Unix 通道选项
├── GenericUnixChannelOption.java      # 通用选项
├── IntegerUnixChannelOption.java      # 整数选项
├── RawUnixChannelOption.java          # 原始选项
├── PreferredDirectByteBufAllocator.java # 首选 Direct 分配器
├── Buffer.java                        # 缓冲区操作
├── IovArray.java                      # I/O 向量数组
├── SocketWritableByteChannel.java     # Socket 可写字节通道
├── SegmentedDatagramPacket.java       # 分段数据报
└── 域套接字相关
    ├── DomainSocketChannel.java       # 域套接字通道接口
    ├── DomainSocketChannelConfig.java # 域套接字配置
    ├── DomainDatagramChannel.java     # 域数据报通道
    ├── DomainDatagramChannelConfig.java
    ├── DomainDatagramPacket.java       # 域数据报
    ├── DomainDatagramSocketAddress.java # 域数据报地址
    ├── DomainSocketAddress.java        # 域地址
    ├── DomainSocketReadMode.java       # 读取模式枚举
    └── ServerDomainSocketChannel.java # 服务端域套接字
```

### C 原生代码（src/main/c）

```
netty_unix_common.c
├── JNI 方法实现
├── Socket 操作封装
├── 文件描述符操作
├── 错误码处理
└── 系统调用封装
```

### 测试文件（src/test/java）

```
io/netty/channel/unix/
├── NativeInetAddressTest.java
└── UnixChannelUtilTest.java
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第五次增量更新 |

