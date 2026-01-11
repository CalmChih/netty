# all - 全功能打包模块

[根目录](../CLAUDE.md) > **all**

> 本文档由 AI 自动生成，最后更新：2026-01-11 22:15

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 22:15 | 初始化模块文档 |

---

## 模块职责

`all` 模块提供了 **Netty 所有功能的单一 JAR 包**。它将所有 Netty 模块打包到一个 JAR 文件中，方便快速部署和简单使用。

**核心功能**：
- 聚合所有 Netty 模块（codec、transport、handler 等）
- 包含所有平台的原生库（通过 profile 控制）
- 提供最小化依赖的部署方式

**适用场景**：
- 快速原型开发
- 不需要精细控制依赖大小的应用
- 类路径受限的环境

**不适用场景**：
- 需要精确控制依赖大小的生产环境
- 只使用部分 Netty 功能的应用
- 需要最小化 JAR 大小的场景

---

## 包含的模块

### 核心模块

```
netty-buffer
netty-codec
netty-codec-base
netty-codec-dns
netty-codec-haproxy
netty-codec-compression
netty-codec-http
netty-codec-http2
netty-codec-http3
netty-codec-memcache
netty-codec-mqtt
netty-codec-redis
netty-codec-smtp
netty-codec-socks
netty-codec-stomp
netty-codec-xml
netty-codec-protobuf
netty-codec-marshalling
netty-common
netty-handler
netty-handler-proxy
netty-handler-ssl-ocsp
netty-resolver
netty-resolver-dns
netty-transport
netty-transport-rxtx
netty-transport-sctp
netty-transport-udt
```

### 类模块（无原生代码）

```
netty-transport-classes-epoll
netty-transport-classes-kqueue
netty-transport-classes-io_uring
netty-resolver-dns-classes-macos
netty-codec-classes-quic
```

### 原生库（通过 profile 引入）

```
netty-transport-native-epoll (linux-x86_64, linux-aarch_64, linux-riscv64)
netty-transport-native-io_uring (linux-x86_64, linux-aarch_64, linux-riscv64)
netty-transport-native-kqueue (osx-x86_64, osx-aarch_64)
netty-resolver-dns-native-macos (osx-x86_64, osx-aarch_64)
netty-codec-native-quic (linux-x86_64, linux-aarch_64, osx-x86_64, osx-aarch_64, windows-x86_64)
```

---

## 入口与启动

### 使用方式

只需要添加 `netty-all` 依赖，即可使用所有 Netty 功能：

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>${netty.version}</version>
</dependency>
```

然后可以导入任何 Netty 类：

```java
import io.netty.buffer.ByteBuf;
import io.netty.channel.Channel;
import io.netty.channel.EventLoopGroup;
import io.netty.channel.nio.NioEventLoopGroup;
import io.netty.channel.socket.SocketChannel;
import io.netty.channel.socket.nio.NioServerSocketChannel;
import io.netty.handler.codec.http.HttpRequest;
import io.netty.handler.codec.http.HttpServerCodec;
// ... 任何 Netty 类
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<!-- 基础版本（不包含原生库） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>${netty.version}</version>
</dependency>

<!-- 包含所有平台原生库（需要激活 profile） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>${netty.version}</version>
    <!-- 使用 -Pnative-dependencies 激活 -->
</dependency>
```

### 构建配置

```bash
# 构建包含所有原生库的版本
mvn clean package -Pnative-dependencies

# 构建仅包含当前平台原生库的版本（Linux/macOS）
mvn clean package

# 仅构建基础版本（不包含任何原生库）
mvn clean package -DskipTests
```

### JAR 大小参考

| 版本 | 大小 | 说明 |
|-----|------|------|
| 基础版本 | ~3 MB | 仅包含 Java 类 |
| + Linux 原生库 | ~5 MB | 包含 epoll、io_uring、quiche |
| + macOS 原生库 | ~5 MB | 包含 kqueue、quiche |
| + 所有平台 | ~8 MB | 包含所有平台原生库 |

---

## 与其他模块的对比

### 依赖方式对比

| 依赖方式 | 优点 | 缺点 | 适用场景 |
|---------|------|------|---------|
| `netty-all` | 单一依赖，使用简单 | JAR 较大，包含不需要的功能 | 原型开发、简单应用 |
| 单个模块 | 精确控制依赖，JAR 较小 | 需要管理多个依赖 | 生产环境、微服务 |
| `netty-bom` + 单个模块 | 版本统一，依赖精确 | 依赖管理稍复杂 | 企业应用 |

### 迁移建议

**从 netty-all 迁移到单个模块**：

```xml
<!-- 替换前 -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>4.2.10.Final</version>
</dependency>

<!-- 替换后（以 HTTP 服务器为例） -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>4.2.10.Final</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>

<!-- 然后只添加需要的模块 -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport</artifactId>
</dependency>
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-handler</artifactId>
</dependency>
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-http</artifactId>
</dependency>
```

---

## 常见问题 (FAQ)

### Q1: netty-all 与单独引入模块有什么区别？

**答**：
- **功能上**：完全相同，都是相同的类
- **大小上**：netty-all 包含所有模块的类，JAR 更大
- **依赖管理上**：netty-all 是单一依赖，但不如分开引入精确

### Q2: 生产环境应该使用 netty-all 吗？

**答**：**不推荐**。生产环境应该：
1. 使用 `netty-bom` 统一版本管理
2. 只引入实际使用的模块
3. 这样可以减小部署包大小，减少依赖冲突

### Q3: 如何查看 netty-all 包含哪些模块？

**答**：
```bash
# 解压 JAR 查看
jar -tf netty-all-4.2.10.Final.jar

# 或使用 Maven 查看依赖树
mvn dependency:tree -Dincludes=io.netty
```

### Q4: netty-all 是否包含原生库？

**答**：
- **默认**：不包含原生库（仅包含 Java 类）
- **激活 profile**：通过 `-Pnative-dependencies` 可以包含所有平台的原生库
- **平台特定**：在 Linux/macOS 上构建会自动包含当前平台的原生库

### Q5: 可以同时使用 netty-all 和单个模块吗？

**答**：**不推荐**。这样做会导致：
- 类路径冲突
- JAR 大小浪费
- 版本不一致风险

选择一种依赖方式即可。

---

## 相关文件清单

```
all/
├── pom.xml                                   # Maven 配置
└── .flattened-pom.xml                        # 扁平化后的 POM（生成）
```

---

## 参考资源

- **Netty 下载**：https://netty.io/downloads.html
- **Maven Central**：https://central.sonatype.com/artifact/io.netty/netty-all
- **模块化指南**：https://netty.io/wiki/user-guide.html
