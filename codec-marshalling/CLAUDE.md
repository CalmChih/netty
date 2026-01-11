[根目录](../CLAUDE.md) > **codec-marshalling**

---

# codec-marshalling 模块

## 模块职责

JBoss Marshalling 编解码器，用于 Java 对象的高性能序列化。相比原生 Java 序列化，JBoss Marshalling 提供更好的性能和可配置性。

## 入口与启动

### 核心类

- **`MarshallingDecoder`** - 解码器，将字节流反序列化为 Java 对象
- **`MarshallingEncoder`** - 编码器，将 Java 对象序列化为字节流
- **`CompatibleMarshallingDecoder`** - 兼容模式解码器
- **`CompatibleMarshallingEncoder`** - 兼容模式编码器

### Pipeline 配置

```java
// 创建 Marshalling 提供者
MarshallerProvider marshallerProvider = new DefaultMarshallerProvider(
    config, Marshalling.Codec.FST_SERIALIZATION);

UnmarshallerProvider unmarshallerProvider = new DefaultUnmarshallerProvider(
    config, Marshalling.Codec.FST_SERIALIZATION);

// 配置 Pipeline
ChannelPipeline pipeline = ch.pipeline();
pipeline.addLast("marshallingDecoder", new MarshallingDecoder(unmarshallerProvider));
pipeline.addLast("marshallingEncoder", new MarshallingEncoder(marshallerProvider));
pipeline.addLast("handler", new MyObjectHandler());
```

## 对外接口

### 编解码器

```
MarshallingDecoder
├── 构造函数
│   ├── MarshallingDecoder(UnmarshallerProvider)
│   └── MarshallingDecoder(UnmarshallerProvider, int maxObjectSize)
└── 继承自 LengthFieldBasedFrameDecoder

MarshallingEncoder
├── @Sharable（可共享）
├── 构造函数
│   └── MarshallingEncoder(MarshallerProvider)
└── 继承自 MessageToByteEncoder<Object>
```

### 提供者接口

```
UnmarshallerProvider
├── getUnmarshaller(ChannelHandlerContext) -> Unmarshaller
└── 实现类
    ├── DefaultUnmarshallerProvider
    ├── ThreadLocalUnmarshallerProvider
    └── ContextBoundUnmarshallerProvider

MarshallerProvider
├── getMarshaller(ChannelHandlerContext) -> Marshaller
└── 实现类
    ├── DefaultMarshallerProvider
    └── ThreadLocalMarshallerProvider
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-marshalling</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>

<!-- JBoss Marshalling -->
<dependency>
    <groupId>org.jboss.marshalling</groupId>
    <artifactId>jboss-marshalling</artifactId>
    <version>2.0.10.Final</version>
</dependency>

<!-- 可选：River 序列化（更快的 FST 实现） -->
<dependency>
    <groupId>org.jboss.marshalling</groupId>
    <artifactId>jboss-marshalling-river</artifactId>
    <version>2.0.10.Final</version>
</dependency>
```

### 内部依赖

- `netty-buffer`
- `netty-transport`
- `netty-codec`
- JBoss Marshalling

### 序列化配置

```java
// 创建 Marshalling 配置
MarshallingConfiguration config = new MarshallingConfiguration();
config.setVersion(3); // 设置版本
config.setClassResolver(new ClassResolver() {
    @Override
    public Class<?> resolve(String className) throws ClassNotFoundException {
        // 自定义类解析逻辑
        return Class.forName(className);
    }
});

// 选择序列化实现
config.setFactory(Marshalling.getProvidedMarshallerFactory("river"));
// 或
config.setFactory(Marshalling.getProvidedMarshallerFactory("serial"));
```

## 数据模型

### 消息格式

```
+------------------+------------------+
| Length (4 bytes) | Serialized Object|
+------------------+------------------+

- Length: 对象序列化后的字节长度（int，大端序）
- Serialized Object: JBoss Marshalling 格式的对象数据
```

### 序列化类型

JBoss Marshalling 支持多种序列化实现：

| 实现 | 说明 | 性能 |
|------|------|------|
| **Serial** | 兼容 Java 原生序列化 | 基准 |
| **River** | FST 序列化，高性能 | 更快 |

### 提供者选择

| 提供者 | 用途 | 线程安全 |
|--------|------|----------|
| `DefaultUnmarshallerProvider` | 每次创建新实例 | 安全 |
| `ThreadLocalUnmarshallerProvider` | 线程本地缓存 | 安全，更高效 |
| `ContextBoundUnmarshallerProvider` | 上下文绑定 | 安全 |

## 测试与质量

### 测试文件

该模块通常与其他模块一起进行集成测试。

### 关键测试场景

1. 基本 Java 对象序列化/反序列化
2. 自定义类解析器
3. 不同 Marshalling 配置
4. 大对象处理
5. 线程安全性

## 常见问题 (FAQ)

### Q: Marshalling 与 Java 原生序列化相比有什么优势？

| 特性 | Java 序列化 | JBoss Marshalling |
|------|-------------|-------------------|
| 性能 | 较慢 | 更快 |
| 可配置性 | 低 | 高 |
| 版本兼容 | 差 | 更好 |
| 类解析 | 默认加载器 | 可自定义 |
| 流式处理 | 支持 | 更好支持 |

### Q: 如何创建基本的对象编解码？

**1. 配置 Marshalling：**

```java
public class MarshallingFactory {
    public static MarshallerProvider createMarshallerProvider() {
        MarshallingConfiguration config = new MarshallingConfiguration();
        config.setVersion(3);
        config.setFactory(Marshalling.getProvidedMarshallerFactory("river"));

        return new DefaultMarshallerProvider(config, Marshalling.Codec.FST_SERIALIZATION);
    }

    public static UnmarshallerProvider createUnmarshallerProvider() {
        MarshallingConfiguration config = new MarshallingConfiguration();
        config.setVersion(3);
        config.setFactory(Marshalling.getProvidedMarshallerFactory("river"));

        return new DefaultUnmarshallerProvider(config, Marshalling.Codec.FST_SERIALIZATION);
    }
}
```

**2. 配置 Pipeline：**

```java
ChannelInitializer<SocketChannel> initializer = new ChannelInitializer<SocketChannel>() {
    @Override
    protected void initChannel(SocketChannel ch) {
        ChannelPipeline pipeline = ch.pipeline();
        pipeline.addLast("marshallingDecoder",
            new MarshallingDecoder(MarshallingFactory.createUnmarshallerProvider()));
        pipeline.addLast("marshallingEncoder",
            new MarshallingEncoder(MarshallingFactory.createMarshallerProvider()));
        pipeline.addLast("handler", new ObjectHandler());
    }
};
```

**3. 处理对象：**

```java
public class ObjectHandler extends SimpleChannelInboundHandler<Object> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, Object msg) {
        if (msg instanceof MyData) {
            MyData data = (MyData) msg;
            System.out.println("Received: " + data);

            // 回复对象
            MyData response = new MyData("Response");
            ctx.writeAndFlush(response);
        }
    }
}
```

### Q: 如何限制对象大小以防止内存耗尽？

```java
// 限制最大对象大小为 10MB
int maxObjectSize = 10 * 1024 * 1024;
MarshallingDecoder decoder = new MarshallingDecoder(
    unmarshallerProvider, maxObjectSize);
```

如果对象超过限制，会抛出 `TooLongFrameException`。

### Q: ThreadLocal 提供者有什么优势？

`ThreadLocalUnmarshallerProvider` 和 `ThreadLocalMarshallerProvider` 使用线程本地缓存：

```java
// 使用 ThreadLocal 提供者以获得更好的性能
UnmarshallerProvider unmarshallerProvider =
    new ThreadLocalUnmarshallerProvider(config, Marshalling.Codec.FST_SERIALIZATION);

MarshallerProvider marshallerProvider =
    new ThreadLocalMarshallerProvider(config, Marshalling.Codec.FST_SERIALIZATION);
```

优势：
- 减少 Unmarshaller/Marshaller 实例创建开销
- 提高编解码性能
- 线程安全

### Q: CompatibleMarshallingEncoder 与 MarshallingEncoder 有什么区别？

- **`MarshallingEncoder`** - 标准 JBoss Marshalling 编码
- **`CompatibleMarshallingEncoder`** - 兼容模式，与其他序列化框架互操作

除非需要与其他框架互操作，否则推荐使用标准版本。

### Q: 如何自定义类解析器？

```java
MarshallingConfiguration config = new MarshallingConfiguration();

// 使用内置类解析器
config.setClassResolver(
    ClassResolvers.cacheResolver(null)); // 无类加载器
config.setClassResolver(
    ClassResolvers.weakCachingResolver(null)); // 弱引用缓存
config.setClassResolver(
    ClassResolvers.softCachingResolver(null)); // 软引用缓存

// 或自定义
config.setClassResolver(new ClassResolver() {
    private final Map<String, Class<?>> cache = new ConcurrentHashMap<>();

    @Override
    public Class<?> resolve(String className) throws ClassNotFoundException {
        return cache.computeIfAbsent(className, name -> {
            try {
                return Class.forName(name, false, getClass().getClassLoader());
            } catch (ClassNotFoundException e) {
                // 尝试其他类加载器
                return alternativeClassLoader.loadClass(name);
            }
        });
    }
});
```

### Q: Marshalling 可以处理哪些类型的对象？

JBoss Marshalling 可以处理：

- **基本类型**及其包装类
- **String**
- **数组**（基本类型和对象数组）
- **Collection**（List、Set、Map 等）
- **自定义对象**（实现 Serializable）
- **Externalizable** 对象
- **枚举**

### Q: 如何处理序列化版本问题？

```java
MarshallingConfiguration config = new MarshallingConfiguration();
config.setVersion(3); // 使用特定版本

// 旧版本和新版本可以兼容
// 版本号必须匹配
```

版本控制策略：
1. 固定版本号：生产环境使用固定版本
2. 开发环境：可以使用最新版本
3. 向后兼容：新版本可以读取旧版本数据

### Q: 与 netty-codec-serialization 模块有什么区别？

| 模块 | 序列化实现 | 性能 | 功能 |
|------|------------|------|------|
| `codec-serialization` | Java 原生 | 基准 | 基础 |
| `codec-marshalling` | JBoss | 更快 | 高级功能 |

推荐：
- **简单应用** -> `codec-serialization`
- **高性能需求** -> `codec-marshalling`

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/marshalling/
├── ChannelBufferByteInput.java           # ByteBuf -> ByteInput 适配器
├── ChannelBufferByteOutput.java          # ByteBuf -> ByteOutput 适配器
├── CompatibleMarshallingDecoder.java     # 兼容模式解码器
├── CompatibleMarshallingEncoder.java     # 兼容模式编码器
├── ContextBoundUnmarshallerProvider.java # 上下文绑定 Unmarshaller 提供者
├── DefaultMarshallerProvider.java        # 默认 Marshaller 提供者
├── DefaultUnmarshallerProvider.java      # 默认 Unmarshaller 提供者
├── LimitingByteInput.java                # 限制输入大小的 ByteInput
├── MarshallerProvider.java               # Marshaller 提供者接口
├── MarshallingDecoder.java               # Marshalling 解码器
├── MarshallingEncoder.java               # Marshalling 编码器
├── ThreadLocalMarshallerProvider.java    # 线程本地 Marshaller 提供者
├── ThreadLocalUnmarshallerProvider.java  # 线程本地 Unmarshaller 提供者
├── UnmarshallerProvider.java             # Unmarshaller 提供者接口
└── package-info.java
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第四次增量更新 |
