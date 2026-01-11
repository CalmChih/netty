[根目录](../CLAUDE.md) > **codec-xml**

---

# codec-xml 模块

## 模块职责

XML 流式编解码器，基于 Aalto XML 解析器实现异步非阻塞的 XML 解析，将 XML 数据流解析为结构化的 XML 事件。

## 入口与启动

### 核心类

- **`XmlDecoder`** - 异步 XML 解码器
  - 基于 Aalto XML 解析器
  - 将 XML 流解析为 XML 事件对象

- **`XmlFrameDecoder`** - XML 帧解码器
  - 从字节流中提取完整的 XML 文档

### Pipeline 配置

```java
ChannelPipeline pipeline = ch.pipeline();
// 使用 XML 帧解码器提取完整 XML 文档
pipeline.addLast("xmlFrameDecoder", new XmlFrameDecoder());
// 使用 XML 解码器解析 XML 事件
pipeline.addLast("xmlDecoder", new XmlDecoder());
pipeline.addLast("xmlHandler", new XmlEventHandler());
```

## 对外接口

### XML 事件类型

```
XmlDecoder 生成的事件类型：

XmlDocumentStart          # 文档开始
├── encoding()            # 编码
├── version()             # 版本
├── standalone()          # 是否独立
└── characterEncodingScheme() # 字符编码方案

XmlElementStart           # 元素开始
├── name()                # 元素名
├── namespace()           # 命名空间 URI
├── prefix()              # 前缀
├── attributes()          # 属性列表
└── namespaces()          # 命名空间列表

XmlElementEnd             # 元素结束
├── name()                # 元素名
├── namespace()           # 命名空间 URI
├── prefix()              # 前缀
└── namespaces()          # 命名空间列表

XmlCharacters             # 文本内容
├── data()                # 文本数据

XmlAttribute              # 属性
├── type()                # 属性类型
├── name()                # 属性名
├── prefix()              # 前缀
├── namespace()           # 命名空间 URI
└── value()               # 属性值

XmlNamespace              # 命名空间声明
├── prefix()              # 前缀
└── namespaceUri()        # 命名空间 URI

XmlCdata                  # CDATA 区块
XmlComment                # 注释
XmlSpace                  # 空白字符
XmlProcessingInstruction  # 处理指令
XmlEntityReference        # 实体引用
XmlDTD                    # DTD 声明
XmlDocumentEnd            # 文档结束
```

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-xml</artifactId>
    <version>4.2.10.Final-SNAPSHOT</version>
</dependency>

<!-- Aalto XML 解析器（自动传递） -->
<dependency>
    <groupId>com.fasterxml</groupId>
    <artifactId>aalto-xml</artifactId>
    <version>1.2.2</version>
</dependency>
```

### 内部依赖

- `netty-buffer`
- `netty-transport`
- `netty-codec`
- Aalto XML (`com.fasterxml:aalto-xml`)

## 数据模型

### XML 解析流程

```
ByteBuf (XML 字节流)
    ↓
XmlFrameDecoder (提取完整文档)
    ↓
XmlDecoder (Aalto 异步解析)
    ↓
XML 事件对象序列
    ├── XmlDocumentStart
    ├── XmlElementStart
    ├── XmlCharacters
    ├── XmlElementEnd
    └── XmlDocumentEnd
```

### 事件处理示例

```java
public class XmlEventHandler extends SimpleChannelInboundHandler<Object> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, Object msg) {
        if (msg instanceof XmlDocumentStart) {
            XmlDocumentStart start = (XmlDocumentStart) msg;
            System.out.println("XML version: " + start.version());
        } else if (msg instanceof XmlElementStart) {
            XmlElementStart element = (XmlElementStart) msg;
            System.out.println("Element: " + element.name());
            for (XmlAttribute attr : element.attributes()) {
                System.out.println("  " + attr.name() + "=" + attr.value());
            }
        } else if (msg instanceof XmlElementEnd) {
            XmlElementEnd element = (XmlElementEnd) msg;
            System.out.println("End element: " + element.name());
        }
    }
}
```

## 测试与质量

### 测试文件

- `XmlDecoderTest.java` - XML 解码器测试
- `XmlFrameDecoderTest.java` - XML 帧解码器测试

### 关键测试场景

1. 基本 XML 文档解析
2. 嵌套元素处理
3. 属性解析
4. 命名空间处理
5. CDATA 区块处理
6. 处理指令和注释
7. 不完整 XML 流处理

## 常见问题 (FAQ)

### Q: XmlFrameDecoder 和 XmlDecoder 有什么区别？

- **`XmlFrameDecoder`** - 从字节流中提取完整的 XML 文档边界
- **`XmlDecoder`** - 解析 XML 文档内容，生成 XML 事件序列

通常两者配合使用：

```java
pipeline.addLast("xmlFrameDecoder", new XmlFrameDecoder());
pipeline.addLast("xmlDecoder", new XmlDecoder());
```

### Q: 如何处理大型 XML 文档？

XmlDecoder 采用流式解析，不会将整个文档加载到内存：

```java
// 逐元素处理，避免内存问题
@Override
protected void channelRead0(ChannelHandlerContext ctx, Object msg) {
    if (msg instanceof XmlElementStart) {
        // 处理元素开始
    } else if (msg instanceof XmlCharacters) {
        // 处理文本内容（分块到达）
    }
    // 不要累积整个文档
}
```

### Q: 如何获取元素的完整内容？

累加 `XmlCharacters` 事件直到遇到 `XmlElementEnd`：

```java
private StringBuilder currentContent = new StringBuilder();

@Override
protected void channelRead0(ChannelHandlerContext ctx, Object msg) {
    if (msg instanceof XmlElementStart) {
        currentContent.setLength(0);
    } else if (msg instanceof XmlCharacters) {
        currentContent.append(((XmlCharacters) msg).data());
    } else if (msg instanceof XmlElementEnd) {
        String fullContent = currentContent.toString();
        // 处理完整内容...
    }
}
```

### Q: 如何处理命名空间？

```java
if (msg instanceof XmlElementStart) {
    XmlElementStart element = (XmlElementStart) msg;
    String namespace = element.namespace();
    String prefix = element.prefix();

    // 获取命名空间声明
    for (XmlNamespace ns : element.namespaces()) {
        System.out.println(ns.prefix() + " -> " + ns.namespaceUri());
    }
}
```

### Q: 解析器是否支持 DTD 验证？

Aalto XML 解析器支持解析 DTD 声明（`XmlDTD` 事件），但不执行验证。如需验证，请在应用层处理。

### Q: 如何处理解析错误？

```java
pipeline.addLast("xmlDecoder", new XmlDecoder());
// 错误会作为异常传播
@Override
public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
    if (cause instanceof XMLStreamException) {
        // XML 解析错误
    }
}
```

## 相关文件清单

### 源文件（src/main/java）

```
io/netty/handler/codec/xml/
├── XmlAttribute.java               # 属性
├── XmlCdata.java                   # CDATA 区块
├── XmlCharacters.java              # 文本内容
├── XmlComment.java                 # 注释
├── XmlContent.java                 # 内容接口
├── XmlDecoder.java                 # XML 解码器
├── XmlDTD.java                     # DTD 声明
├── XmlDocumentEnd.java             # 文档结束
├── XmlDocumentStart.java           # 文档开始
├── XmlElement.java                 # 元素接口
├── XmlElementEnd.java              # 元素结束
├── XmlElementStart.java            # 元素开始
├── XmlEntityReference.java         # 实体引用
├── XmlFrameDecoder.java            # 帧解码器
├── XmlNamespace.java               # 命名空间
├── XmlProcessingInstruction.java   # 处理指令
├── XmlSpace.java                   # 空白字符
└── package-info.java
```

### 测试文件（src/test/java）

```
io/netty/handler/codec/xml/
├── NativeImageHandlerMetadataTest.java
├── XmlDecoderTest.java             # 解码器测试
└── XmlFrameDecoderTest.java        # 帧解码器测试
```

---

**变更记录 (Changelog)**

| 日期 | 变更内容 |
|------|----------|
| 2026-01-11 | 初始创建，第四次增量更新 |
