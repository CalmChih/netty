# Transport-Native-Epoll 模块 - Linux Epoll 原生传输

[根目录](../CLAUDE.md) > **transport-native-epoll**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供基于 Linux epoll 的原生传输实现，包括：
- **高性能 I/O**：使用 Linux epoll 系统调用
- **零拷贝**：支持 sendfile、splice 系统调用
- **边缘触发**：EPOLLET (Edge-Triggered) 模式
- **原生 Socket 选项**：TCP_CORK、TCP_FASTOPEN 等
- **Unix Domain Socket**：支持 Unix 域套接字
- **JNI 实现**：部分关键路径使用 C 代码优化

---

## 入口与启动

### 使用 Epoll 传输

```java
// 创建 Epoll EventLoopGroup
EventLoopGroup group = new EpollEventLoopGroup();
EventLoopGroup bossGroup = new EpollEventLoopGroup(1);

// 服务器
ServerBootstrap b = new ServerBootstrap();
b.group(bossGroup, group)
 .channel(EpollServerSocketChannel.class)  // 使用 Epoll 服务端通道
 .childHandler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         // 配置处理器
         ch.pipeline().addLast(new MyHandler());
     }
 });

// 客户端
Bootstrap b = new Bootstrap();
b.group(group)
 .channel(EpollSocketChannel.class)  // 使用 Epoll 客户端通道
 .handler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         ch.pipeline().addLast(new MyHandler());
     }
 });
```

### 使用 Epoll 特定选项

```java
ServerBootstrap b = new ServerBootstrap();
b.option(EpollChannelOption.SO_REUSEPORT, true)       // SO_REUSEPORT
 .option(EpollChannelOption.TCP_FASTOPEN, 100)        // TCP Fast Open
 .option(EpollChannelOption.TCP_CORK, true)           // TCP_CORK
 .option(EpollChannelOption.TCP_DEFER_ACCEPT, true)   // TCP_DEFER_ACCEPT
 .option(EpollChannelOption.IP_TRANSPARENT, true)     // IP_TRANSPARENT
 .option(EpollChannelOption.IP_RECVORIGDSTADDR, true); // IP_RECVORIGDSTADDR
```

### Unix Domain Socket

```java
EventLoopGroup group = new EpollEventLoopGroup();
ServerBootstrap b = new ServerBootstrap();
b.group(group)
 .channel(EpollServerDomainSocketChannel.class)  // Unix Domain Socket
 .handler(new ChannelInitializer<DomainSocketChannel>() {
     @Override
     protected void initChannel(DomainSocketChannel ch) {
         ch.pipeline().addLast(new MyHandler());
     }
 });

// 绑定到 Unix Domain Socket 文件
b.bind(new DomainSocketAddress("/tmp/mysocket.sock"));
```

---

## 对外接口

### Epoll Channel 类型

```java
// TCP Socket
EpollServerSocketChannel  // 服务端 TCP Socket
EpollSocketChannel        // 客户端 TCP Socket
EpollDatagramChannel      // UDP Socket

// Unix Domain Socket
EpollServerDomainSocketChannel  // 服务端 Unix Domain Socket
EpollDomainSocketChannel        // 客户端 Unix Domain Socket
```

### EpollChannelOption

```java
// TCP 选项
EpollChannelOption.TCP_CORK              // TCP_CORK (聚集小包)
EpollChannelOption.TCP_FASTOPEN          // TCP_FASTOPEN (快速打开)
EpollChannelOption.TCP_FASTOPEN_CONNECT  // 客户端 TCP_FASTOPEN
EpollChannelOption.TCP_DEFER_ACCEPT      // TCP_DEFER_ACCEPT
EpollChannelOption.TCP_KEEPCNT           // TCP_KEEPCNT
EpollChannelOption.TCP_KEEPIDLE          // TCP_KEEPIDLE
EpollChannelOption.TCP_KEEPINTVL         // TCP_KEEPINTVL
EpollChannelOption.TCP_MD5SIG            // TCP_MD5SIG
EpollChannelOption.TCP_NOPUSH            // TCP_NOPUSH
EpollChannelOption.TCP_QUICKACK          // TCP_QUICKACK

// IP 选项
EpollChannelOption.IP_TRANSPARENT        // IP_TRANSPARENT
EpollChannelOption.IP_RECVORIGDSTADDR    // IP_RECVORIGDSTADDR
EpollChannelOption.IP_FREEBIND           // IP_FREEBIND
EpollChannelOption.IP_MTU_DISCOVER       // IP_MTU_DISCOVER

// Socket 选项
EpollChannelOption.SO_REUSEPORT          // SO_REUSEPORT (端口复用)
EpollChannelOption.SO_BUSY_POLL          // SO_BUSY_POLL
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-epoll</artifactId>
    <version>${project.version}</version>
    <classifier>linux-x86_64</classifier>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具
- `netty-buffer` - 字节缓冲区
- `netty-transport` - 传输层抽象
- `netty-transport-native-unix-common` - Unix 通用代码

### 系统要求

- **操作系统**：Linux 2.6.27+（支持 epoll）
- **内核特性**：
  - `epoll` (Linux 2.6)
  - `sendfile` (Linux 2.2)
  - `splice` (Linux 2.6.17)
  - `TCP_FASTOPEN` (Linux 3.7，可选)

### 编译选项

```bash
# 编译前需要安装依赖
sudo apt-get install build-essential libaio-dev

# 编译原生库
mvn clean package -DskipTests

# 指定架构
mvn clean package -Dos.detected.arch=x86_64
```

---

## 数据模型

### Epoll EventLoop 工作原理

```
EpollEventLoop
├── epoll_fd (epoll 文件描述符)
├── eventFd (用于唤醒事件循环)
├── timerFd (用于定时任务)
│
└── 工作流程:
    1. epoll_wait() 等待事件
    2. 处理就绪的文件描述符
    3. 执行任务队列中的任务
    4. 重复步骤 1-3
```

### Epoll 触发模式

```
Level-Triggered (LT, 默认):
    ├─ 只要文件描述符就绪就会触发事件
    ├─ 兼容传统的 select/poll 行为
    └─ 更简单，但可能产生重复事件

Edge-Triggered (ET, EPOLLET):
    ├─ 只在状态变化时触发事件
    ├─ 需要一次性读写所有数据
    └─ 性能更好，但处理更复杂
```

### 零拷贝优化

```
sendfile():
    文件 → Socket
    └─ 数据直接在内核空间传输，无需用户空间拷贝

splice():
    文件/Socket → Pipe → Socket/文件
    └─ 两个文件描述符间的数据移动
```

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/channel/epoll/
├── EpollEventLoopTest.java              # Epoll EventLoop 测试
├── EpollChannelTest.java                # Epoll Channel 测试
├── EpollSocketTest.java                 # Epoll Socket 测试
├── EpollDatagramTest.java               # Epoll Datagram 测试
├── EpollDomainSocketTest.java           # Unix Domain Socket 测试
├── EpollReuseAddrTest.java              # 地址复用测试
├── EpollReusePortTest.java              # 端口复用测试
└── native/                               # JNI 测试
    └── ...
```

### 测试类别

- **功能测试**：Epoll 特定功能验证
- **性能测试**：与 NIO 传输的性能对比
- **边界测试**：各种边界条件下的行为
- **压力测试**：高并发、大量连接

---

## 常见问题 (FAQ)

### Q1: 什么时候使用 Epoll 传输？

A:
- **适用场景**：
  - Linux 生产环境
  - 高并发连接（万级以上）
  - 需要极致性能
  - 需要特定 Linux 特性（如 SO_REUSEPORT）

### Q2: Epoll 与 NIO 传输的性能差异？

A:
- **Epoll 优势**：
  - 更少的系统调用（epoll vs select/poll）
  - 更好的可扩展性（O(1) vs O(n)）
  - 支持边缘触发
  - 零拷贝系统调用

- **性能提升**：
  - 高并发场景：10-30% 吞吐量提升
  - 低延迟场景：延迟降低 20-40%

### Q3: 如何检测 Epoll 是否可用？

A:
```java
if (Epoll.isAvailable()) {
    EventLoopGroup group = new EpollEventLoopGroup();
    // 使用 Epoll 传输
} else {
    EventLoopGroup group = new NioEventLoopGroup();
    // 回退到 NIO 传输
}

// 检查不可用的原因
if (!Epoll.isAvailable()) {
    System.err.println("Epoll unavailable: " + Epoll.unavailabilityCause());
}
```

### Q4: SO_REUSEPORT 的作用？

A:
```java
.option(EpollChannelOption.SO_REUSEPORT, true)
```
- 允许多个 Socket 绑定到同一地址和端口
- 内核在多个 Socket 间负载均衡连接
- 提升多核服务器的连接处理性能

### Q5: 如何处理 Epoll 不可用的环境？

A:
```java
EventLoopGroup group;
Class<? extends ServerChannel> channelClass;

if (Epoll.isAvailable()) {
    group = new EpollEventLoopGroup();
    channelClass = EpollServerSocketChannel.class;
} else {
    group = new NioEventLoopGroup();
    channelClass = NioServerSocketChannel.class;
}

ServerBootstrap b = new ServerBootstrap();
b.group(group)
 .channel(channelClass);
```

---

## 相关文件清单

### 核心 API

```
src/main/java/io/netty/channel/epoll/
├── EpollEventLoopGroup.java             # Epoll EventLoopGroup
├── EpollEventLoop.java                  # Epoll EventLoop
├── EpollServerSocketChannel.java        # Epoll 服务端 Channel
├── EpollSocketChannel.java              # Epoll 客户端 Channel
├── EpollDatagramChannel.java            # Epoll UDP Channel
├── EpollServerDomainSocketChannel.java  # Epoll Unix Domain 服务端
├── EpollDomainSocketChannel.java        # Epoll Unix Domain 客户端
├── EpollChannelOption.java              # Epoll 特定选项
├── EpollChannelConfig.java              # Epoll Channel 配置
├── Native.java                          # JNI 方法
├── Epoll.java                           # Epoll 工具类
└── ...
```

### JNI 实现

```
src/main/c/
├── netty_epoll_native.c                 # Epoll JNI 实现
├── netty_epoll_native.h                 # 头文件
└── ...
```

---

## 下一步建议

- 查看 `EpollEventLoop` 了解 epoll 事件循环实现
- 阅读 `netty_epoll_native.c` 了解 JNI 调用
- 查看 `EpollChannelOption` 了解 Linux 特定选项
- 运行 `EpollChannelTest` 了解 Epoll 行为
- 阅读 Linux epoll(7) 手册页
