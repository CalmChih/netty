# Resolver 模块 - DNS/主机名解析

[根目录](../CLAUDE.md) > **resolver**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供 DNS 和主机名解析功能，包括：
- **DNS 解析**：支持 A、AAAA、CNAME、MX、NS、SRV 等记录
- **缓存**：DNS 查询结果缓存
- **超时控制**：可配置的查询超时
- **搜索域**：支持搜索域配置
- **原生传输集成**：与 epoll/kqueue 等原生传输集成

---

## 入口与启动

### 基本使用

```java
// 创建解析器
EventLoopGroup group = new NioEventLoopGroup();
AddressResolverGroup<InetSocketAddress> resolverGroup = new DnsAddressResolverGroup(
    new DnsNameResolverBuilder(group.next())
        .channelType(NioDatagramChannel.class)
        .build()
);

// 在 Bootstrap 中使用
Bootstrap b = new Bootstrap();
b.group(group)
 .channel(NioSocketChannel.class)
 .resolver(resolverGroup)
 .handler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         // 配置处理器
     }
 });

// 解析域名
Future<InetSocketAddress> future = resolver.resolver("example.com").sync();
InetSocketAddress address = future.getNow();
```

### 高级配置

```java
DnsNameResolverBuilder builder = new DnsNameResolverBuilder(eventLoop)
    // DNS 服务器
    .nameServerProviders(new DnsServerAddressStreamProviders()
        .sequential("8.8.8.8", "8.8.4.4"))
    // 缓存
    .resolveCache(Cache.newLRUCache(1024, 60, TimeUnit.SECONDS))
    // 超时
    .queryTimeout(5, TimeUnit.SECONDS)
    // 递归查询
    .recursionDesired(true)
    // 搜索域
    .searchDomains(Arrays.asList("netty.io", "example.com"))
    // NDots 选项
    .ndots(1);

DnsNameResolver resolver = builder.build();
```

---

## 对外接口

### AddressResolver

```java
interface AddressResolver<T extends SocketAddress> {
    // 解析地址
    Future<T> resolve(String inetHost);
    Future<T> resolve(String inetHost, Promise<T> promise);
    Future<T> resolve(T unresolvedAddress);
    Future<T> resolve(T unresolvedAddress, Promise<T> promise);

    // 批量解析
    Future<List<T>> resolveAll(String inetHost);
    Future<List<T>> resolveAll(String inetHost, Promise<List<T>> promise);
    Future<List<T>> resolveAll(T unresolvedAddress);
    Future<List<T>> resolveAll(T unresolvedAddress, Promise<List<T>> promise);

    // 状态查询
    boolean isSupported(InetSocketAddress address);
    boolean isResolved(InetSocketAddress address);
    void close();
}
```

### DnsNameResolver

```java
class DnsNameResolver {
    // 查询 DNS 记录
    Future<List<DnsRecord>> query(String name);
    Future<List<DnsRecord>> query(String name, DnsRecordType... types);

    // 解析 A 记录
    Future<List<InetAddress>> resolve(String name);

    // 解析所有 A 记录
    Future<List<InetAddress>> resolveAll(String name);

    // 反向解析
    Future<String> reverseLookup(InetAddress address);

    // 关闭解析器
    Future<?> close();
}
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-resolver</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具
- `netty-buffer` - 字节缓冲区

### 系统属性

- `-Dio.netty.resolver.refresh` - DNS 缓存刷新间隔
- `-Dio.netty.resolver.maxQueriesPerResolve` - 每次解析最大查询数
- `-Dio.netty.resolver.searchDomains` - 搜索域列表

---

## 数据模型

### DNS 查询流程

```
DnsNameResolver
    ↓
查询缓存
    ↓ (未命中)
构造 DNS 查询报文
    ↓
发送到 DNS 服务器
    ↓
接收 DNS 响应报文
    ↓
解析 DNS 记录
    ↓
更新缓存
    ↓
返回结果
```

### DNS 记录类型

```
A 记录:     IPv4 地址
AAAA 记录:  IPv6 地址
CNAME 记录: 别名
MX 记录:    邮件服务器
NS 记录:    域名服务器
PTR 记录:   反向解析
SRV 记录:   服务定位
TXT 记录:   文本信息
```

---

## 测试与质量

### 测试目录

```
src/test/java/io/netty/resolver/
├── DnsNameResolverTest.java        # DNS 解析器测试
├── DnsQueryLifecycleTest.java      # DNS 查询生命周期测试
└── ...
```

---

## 常见问题 (FAQ)

### Q1: 如何自定义 DNS 服务器？

A:
```java
DnsNameResolverBuilder builder = new DnsNameResolverBuilder(eventLoop)
    .nameServerProviders(new DnsServerAddressStreamProviders()
        .sequential("1.1.1.1", "1.0.0.1"));  // Cloudflare DNS
```

### Q2: 如何实现 DNS 负载均衡？

A:
```java
Future<List<InetSocketAddress>> future = resolver.resolveAll("example.com");
future.addListener((FutureListener<List<InetSocketAddress>>) f -> {
    List<InetSocketAddress> addresses = f.getNow();
    InetSocketAddress chosen = addresses.get(random.nextInt(addresses.size()));
    // 使用选中的地址
});
```

---

## 相关文件清单

```
src/main/java/io/netty/resolver/
├── AddressResolver.java             # 地址解析器接口
├── AddressResolverGroup.java        # 解析器组
├── DefaultAddressResolverGroup.java # 默认解析器组
├── InetSocketAddressResolver.java   # InetSocketAddress 解析器
└── ...
```

---

## 下一步建议

- 查看 `DnsNameResolver` 实现
- 了解 `codec-dns` 模块的 DNS 协议编解码
- 运行 `DnsNameResolverTest` 测试
