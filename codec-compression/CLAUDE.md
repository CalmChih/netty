# codec-compression - 压缩编解码器

[根目录](../CLAUDE.md) > **codec-compression**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

`codec-compression` 模块提供多种压缩算法的编解码支持，包括：
- **Zlib/Gzip/Deflate**：标准压缩算法（JDK 或 JZlib）
- **LZ4**：高速压缩算法
- **Snappy**：Google 开发的快速压缩算法
- **LZF**：轻量级快速压缩算法
- **Bzip2**：高压缩比算法
- **Zstd**：Facebook Zstandard 压缩算法
- **Brotli**：Google 开发的现代压缩算法
- **FastLZ**：超快速压缩算法

**核心目标**：为 Netty 提供丰富的压缩算法支持，适用于不同的性能和压缩比需求。

---

## 入口与启动

### 主要入口类

| 类名 | 说明 | 算法 |
|------|------|------|
| `ZlibEncoder` / `ZlibDecoder` | Zlib 压缩 | Zlib |
| `JdkZlibEncoder` / `JdkZlibDecoder` | JDK Zlib 实现 | Zlib |
| `JZlibEncoder` / `JZlibDecoder` | JZlib 实现 | Zlib |
| `Lz4FrameEncoder` / `Lz4FrameDecoder` | LZ4 帧压缩 | LZ4 |
| `SnappyFrameEncoder` / `SnappyFrameDecoder` | Snappy 帧压缩 | Snappy |
| `LzfEncoder` / `LzfDecoder` | LZF 压缩 | LZF |
| `Bzip2Encoder` / `Bzip2Decoder` | Bzip2 压缩 | Bzip2 |
| `ZstdEncoder` / `ZstdDecoder` | Zstd 压缩 | Zstd |
| `BrotliEncoder` / `BrotliDecoder` | Brotli 压缩 | Brotli |
| `FastLzFrameEncoder` / `FastLzFrameDecoder` | FastLZ 压缩 | FastLZ |

### 使用示例

#### Zlib 压缩

```java
ChannelPipeline p = ch.pipeline();
p.addLast("gzipEncoder", new ZlibEncoder(ZlibWrapper.GZIP));
p.addLast("gzipDecoder", new ZlibDecoder(ZlibWrapper.GZIP));
p.addLast("myHandler", new MyBusinessHandler());
```

#### LZ4 压缩

```java
ChannelPipeline p = ch.pipeline();
p.addLast("lz4Encoder", new Lz4FrameEncoder());
p.addLast("lz4Decoder", new Lz4FrameDecoder());
p.addLast("myHandler", new MyBusinessHandler());
```

---

## 对外接口

### Zlib 编解码器

```java
// Zlib 编码器
public class ZlibEncoder extends MessageToMessageEncoder<ByteBuf> {
    public ZlibEncoder(ZlibWrapper wrapper);
    public ZlibEncoder(ZlibWrapper wrapper, int compressionLevel);
    public ZlibEncoder(ZlibWrapper wrapper, int compressionLevel, int windowBits, int memLevel);
}

// Zlib 解码器
public class ZlibDecoder extends ByteToMessageDecoder {
    public ZlibDecoder(ZlibWrapper wrapper);
    public ZlibDecoder(ZlibWrapper wrapper, int maxAllocation);
}
```

### ZlibWrapper 类型

| 类型 | 说明 |
|------|------|
| `NONE` | 不包装 |
| `ZLIB` | Zlib 格式 |
| `GZIP` | Gzip 格式 |
| `ZLIB_OR_NONE` | 自动检测 |

### 压缩选项

| 算法 | 选项类 | 说明 |
|------|--------|------|
| Zlib | `ZlibWrapper`, `DeflateOptions`, `GzipOptions` | 压缩级别、窗口大小 |
| Snappy | `SnappyOptions` | 校验和验证 |
| Brotli | `BrotliOptions`, `BrotliMode` | 压缩级别、模式 |
| Zstd | `ZstdOptions` | 压缩级别 |
| LZ4 | 内置参数 | 校验和验证 |

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-codec-compression</artifactId>
    <version>${netty.version}</version>
</dependency>
```

### 可选外部依赖

| 依赖 | 用途 | 是否必需 |
|------|------|---------|
| `com.jcraft:jzlib` | JZlib 实现 | 可选 |
| `com.ning:compress-lzf` | LZF 压缩 | 可选 |
| `org.lz4:lz4-java` | LZ4 压缩 | 可选 |
| `com.github.jponge:lzma-java` | LZMA 压缩 | 可选 |
| `com.github.luben:zstd-jni` | Zstd 压缩 | 可选 |
| `com.aayushatharva.brotli4j:brotli4j` | Brotli 压缩 | 可选 |

### 模块依赖

```
netty-codec-compression
├── netty-common
├── netty-buffer
├── netty-transport
└── netty-codec-base
```

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `maxAllocation` | 0（无限制） | 解码缓冲区最大大小 |

---

## 数据模型

### LZ4 帧格式

```
+--------+--------+----------+----------+----------+--------+
| Magic  | Token  | Compressed| Decompressed| Checksum |  Data  |
| (8B)   | (1B)   | Length    | Length      | (4B)     |        |
+--------+--------+----------+----------+----------+--------+
```

### Snappy 帧格式

```
+--------+----------+----------+--------+
| Chunk  | Length   | Checksum |  Data  |
| Type   | (3B)     | (4B)     |        |
+--------+----------+----------+--------+
```

---

## 测试与质量

### 测试路径
`src/test/java/io/netty/handler/codec/compression/`

### 关键测试类
- `ZlibEncoderTest` / `ZlibDecoderTest` - Zlib 测试
- `Lz4FrameEncoderTest` / `Lz4FrameDecoderTest` - LZ4 测试
- `SnappyFrameEncoderTest` / `SnappyFrameDecoderTest` - Snappy 测试
- `Bzip2EncoderTest` / `Bzip2DecoderTest` - Bzip2 测试
- `ZstdEncoderTest` / `ZstdDecoderTest` - Zstd 测试

### 覆盖率
- 单元测试：✅ 完整
- 第三方库验证：通过 Apache Commons Compress 验证

---

## 常见问题 (FAQ)

### Q1: 如何选择压缩算法？

| 算法 | 压缩比 | 速度 | 适用场景 |
|------|--------|------|---------|
| LZ4 | 低 | 极快 | 实时通信、游戏 |
| Snappy | 低 | 极快 | 实时通信、日志 |
| Zlib | 中 | 快 | HTTP 传输 |
| Bzip2 | 高 | 慢 | 存储优化 |
| Zstd | 高 | 快 | 通用场景 |
| Brotli | 极高 | 慢 | Web 静态资源 |

### Q2: Zlib 有几种实现？
- **JdkZlibEncoder/JdkZlibDecoder**：使用 JDK 内置 `java.util.zip`
- **JZlibEncoder/JZlibDecoder**：使用 JZlib 库（更完整的功能）

### Q3: 如何设置压缩级别？
```java
// Zlib 压缩级别：0-9（0=无压缩，9=最大压缩）
new ZlibEncoder(ZlibWrapper.GZIP, 9);

// Zstd 压缩级别：1-22
new ZstdEncoder(15);

// Brotli 压缩级别：0-11
new BrotliEncoder(BrotliOptions.DEFAULT.setCompressionLevel(5));
```

---

## 相关文件清单

### 核心源文件
```
src/main/java/io/netty/handler/codec/compression/
├── ZlibEncoder.java
├── ZlibDecoder.java
├── JdkZlibEncoder.java
├── JdkZlibDecoder.java
├── JZlibEncoder.java
├── JZlibDecoder.java
├── ZlibCodecFactory.java
├── ZlibWrapper.java
├── ZlibUtil.java
├── Lz4FrameEncoder.java
├── Lz4FrameDecoder.java
├── Lz4Constants.java
├── Lz4XXHash32.java
├── SnappyFrameEncoder.java
├── SnappyFrameDecoder.java
├── SnappyFramedEncoder.java
├── SnappyFramedDecoder.java
├── Snappy.java
├── SnappyOptions.java
├── LzfEncoder.java
├── LzfDecoder.java
├── Bzip2Encoder.java
├── Bzip2Decoder.java
├── Bzip2Constants.java
├── Bzip2BlockCompressor.java
├── Bzip2BlockDecompressor.java
├── ZstdEncoder.java
├── ZstdDecoder.java
├── ZstdConstants.java
├── ZstdOptions.java
├── BrotliEncoder.java
├── BrotliDecoder.java
├── BrotliOptions.java
├── BrotliMode.java
├── FastLzFrameEncoder.java
├── FastLzFrameDecoder.java
├── FastLz.java
├── CompressionException.java
├── DecompressionException.java
├── CompressionUtil.java
├── EncoderUtil.java
├── Crc32.java
├── Crc32c.java
└── ByteBufChecksum.java
```

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |
