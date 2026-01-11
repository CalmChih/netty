# bom - Bill of Materials 依赖管理

[根目录](../CLAUDE.md) > **bom**

> 本文档由 AI 自动生成，最后更新：2026-01-11 22:15

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 22:15 | 初始化模块文档 |

---

## 模块职责

`bom` (Bill of Materials) 模块提供了 **Netty 依赖版本统一管理**。它是一个 POM 文件，用于在 Maven/Gradle 项目中统一管理所有 Netty 模块的版本，避免版本冲突。

**核心功能**：
- 集中管理所有 Netty 模块的版本
- 确保依赖版本一致性
- 简化依赖声明（无需指定 version）

**适用场景**：
- 企业级应用开发
- 微服务架构
- 需要精确控制依赖的项目

---

## 入口与启动

### Maven 使用

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>${netty.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 然后在 dependencies 中无需指定 version -->
<dependencies>
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-buffer</artifactId>
    </dependency>
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-codec-http</artifactId>
    </dependency>
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-transport</artifactId>
    </dependency>
</dependencies>
```

### Gradle 使用

```groovy
// Gradle 5.x+
dependencies {
    implementation platform('io.netty:netty-bom:4.2.10.Final')

    // 无需指定版本
    implementation 'io.netty:netty-buffer'
    implementation 'io.netty:netty-codec-http'
    implementation 'io.netty:netty-transport'
}
```

---

## 管理的模块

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
netty-dev-tools
netty-handler
netty-handler-proxy
netty-handler-ssl-ocsp
netty-resolver
netty-resolver-dns
netty-transport
netty-transport-rxtx
netty-transport-sctp
netty-transport-udt
netty-all
netty-pkitesting
```

### 类模块

```
netty-transport-classes-epoll
netty-transport-classes-kqueue
netty-resolver-dns-classes-macos
netty-transport-classes-io_uring
netty-codec-classes-quic
```

### 原生库模块

```
netty-transport-native-unix-common
netty-transport-native-epoll (所有平台)
netty-transport-native-io_uring (所有平台)
netty-transport-native-kqueue (所有平台)
netty-resolver-dns-native-macos (所有平台)
netty-codec-native-quic (所有平台)
```

### 第三方依赖

```
netty-tcnative-classes
netty-tcnative (所有平台和变体)
netty-tcnative-boringssl-static (所有平台)
```

---

## 最佳实践

### 1. 企业项目模板

```xml
<properties>
    <netty.version>4.2.10.Final</netty.version>
</properties>

<dependencyManagement>
    <dependencies>
        <!-- Netty BOM -->
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>${netty.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>

        <!-- 其他 BOM -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>${spring-boot.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- Netty 依赖（无需版本） -->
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

    <!-- 原生传输（可选） -->
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-transport-native-epoll</artifactId>
        <classifier>linux-x86_64</classifier>
    </dependency>
</dependencies>
```

### 2. 微服务架构

```xml
<!-- 父 POM -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>${netty.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 子模块只需声明需要的 Netty 模块 -->
<dependencies>
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-codec-http2</artifactId>
    </dependency>
</dependencies>
```

### 3. 多模块项目

```xml
<!-- 父 POM 定义 BOM -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>4.2.10.Final</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 所有子模块继承，无需重复声明版本 -->
```

---

## 版本管理策略

### 版本覆盖

BOM 中的版本可以覆盖其他 BOM 的版本：

```xml
<dependencyManagement>
    <dependencies>
        <!-- 先导入 Spring Boot BOM -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>

        <!-- 后导入 Netty BOM，会覆盖 Spring Boot 中的 Netty 版本 -->
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>4.2.10.Final</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 版本升级

只需要修改 BOM 版本，所有 Netty 依赖自动升级：

```xml
<properties>
    <!-- 从 4.1.x 升级到 4.2.x -->
    <netty.version>4.2.10.Final</netty.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>${netty.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## 常见问题 (FAQ)

### Q1: 为什么使用 BOM 而不是直接声明版本？

**答**：
- **一致性**：确保所有 Netty 模块版本一致
- **简化**：无需在每个依赖中重复声明版本
- **维护**：只需在一个地方更新版本
- **安全**：避免版本不兼容问题

### Q2: BOM 与 parent POM 有什么区别？

**答**：
- **BOM**：只管理版本，不影响继承关系
- **parent POM**：提供完整的配置、插件管理、依赖管理等

可以同时使用：

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
</parent>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>4.2.10.Final</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### Q3: 如何查看 BOM 管理的版本？

**答**：
```bash
# 查看生成的 BOM 文件
mvn help:effective-pom

# 或直接查看 pom.xml
cat ~/.m2/repository/io/netty/netty-bom/4.2.10.Final/netty-bom-4.2.10.Final.pom
```

### Q4: BOM 会引入传递依赖吗？

**答**：**不会**。BOM 只是版本管理工具，不会引入任何实际的依赖。你仍然需要在 `<dependencies>` 中显式声明需要的模块。

### Q5: 可以混合使用 BOM 和手动版本吗？

**答**：可以，但不推荐：
```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-buffer</artifactId>
    <!-- 使用 BOM 版本 -->
</dependency>

<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-http</artifactId>
    <version>4.1.100.Final</version>
    <!-- 覆盖 BOM 版本（不推荐） -->
</dependency>
```

---

## 相关文件清单

```
bom/
└── pom.xml                                   # Maven BOM 配置
```

---

## 参考资源

- **Maven BOM 指南**：https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html
- **Netty BOM**：https://central.sonatype.com/artifact/io.netty/netty-bom
- **版本兼容性**：https://netty.io/wiki/versions.html
