# Buffer 模块 - 字节缓冲区

[根目录](../CLAUDE.md) > **buffer**

---

## 变更记录 (Changelog)

| 日期 | 变更内容 |
|------|---------|
| 2026-01-11 | 初始化模块文档 |

---

## 模块职责

提供高效的字节缓冲区抽象 (`ByteBuf`)，支持：
- **零拷贝操作**：组合缓冲区、切片、包装
- **池化管理**：基于 `Arena` 的内存池分配器
- **堆外内存**：DirectByteBuffer，减少 GC 压力
- **引用计数**：安全的内存释放机制
- **自适应分配**：根据使用模式自动调整分配策略

---

## 入口与启动

**核心接口**：
- `ByteBuf` - 字节缓冲区抽象
- `ByteBufAllocator` - 缓冲区分配器接口

**主要实现类**：
- `PooledByteBufAllocator` - 池化分配器（默认，推荐）
- `UnpooledByteBufAllocator` - 非池化分配器
- `AdaptiveByteBufAllocator` - 自适应分配器（4.2 新增）
- `AdaptivePoolingAllocator` - 自适应池化分配器（4.2 新增）

**工具类**：
- `Unpooled` - 提供静态方法创建缓冲区
- `ByteBufUtil` - 缓冲区操作工具

---

## 对外接口

### ByteBuf 核心接口

```java
// 读写操作
ByteBuf getBytes(int index, byte[] dst)
ByteBuf setBytes(int index, byte[] src)
byte readByte()
ByteBuf writeByte(int value)

// 引用计数
ReferenceCounted retain()
ReferenceCounted release()
int refCnt()

// 视图操作
ByteBuf slice()
ByteBuf duplicate()
ByteBuf asReadOnly()
CompositeByteBuf compositeBuffer()
```

### ByteBufAllocator 接口

```java
// 分配缓冲区
ByteBuf buffer()
ByteBuf heapBuffer()
ByteBuf directBuffer()
ByteBuf ioBuffer()

// 分配指定大小
ByteBuffer buffer(int initialCapacity)
ByteBuffer directBuffer(int initialCapacity)
```

---

## 关键依赖与配置

### Maven 依赖

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-buffer</artifactId>
    <version>${project.version}</version>
</dependency>
```

### 依赖模块

- `netty-common` - 通用工具（引用计数、并发工具）
- `netty-jfr-stub` (provided) - JFR 事件支持（可选）
- `netty-varhandle-stub` (provided) - VarHandle 支持（可选）

### 系统属性

- `-Dio.netty.allocator.type=pooled|unpooled` - 分配器类型
- `-Dio.netty.leakDetection.level=simple|advanced|paranoid|disabled` - 泄漏检测级别
- `-Dio.netty.leakDetection.maxRecords` - 泄漏检测最大记录数
- `-Dio.netty.allocator.numDirectArenas` - Direct Arena 数量
- `-Dio.netty.allocator.numHeapArenas` - Heap Arena 数量
- `-Dio.netty.allocator.pageSize` - 页大小（默认 8192）
- `-Dio.netty.allocator.maxOrder` - Arena 最大分配层级（默认 11）
- `-Dio.netty.allocator.smallCacheSize` - 小缓存大小
- `-Dio.netty.allocator.normalCacheSize` - 普通缓存大小

---

## 数据模型

### ByteBuf 组成

```
+-------------------+------------------+------------------+
| discardable bytes |  readable bytes  |  writable bytes  |
|                   |     (content)    |                  |
+-------------------+------------------+------------------+
|                   |                  |                  |
0      <= readerIndex <=    writerIndex    <=    capacity
```

- `readerIndex` - 读指针
- `writerIndex` - 写指针
- `capacity` - 容量
- `maxCapacity` - 最大容量

### PoolArena 内存组织

```
PoolArena
├── PoolSubpage[] (小内存分配，< pageSize)
│   └── elementSize: 16, 32, 64, ..., page_size/2
├── PoolChunkList[] (大内存分配，>= pageSize)
│   ├── q0: 100% usage
│   ├── q1: 75-100% usage
│   ├── q2: 50-75% usage
│   ├── q3: 25-50% usage
│   ├── q4: 1-25% usage
│   ├── q5: 0-1% usage
│   └── q6: empty
└── PoolThreadCache (线程本地缓存)
    ├── tinySubPageDirectCaches
    ├── smallSubPageDirectCaches
    ├── normalDirectCaches
    └── normalHeapCaches
```

### 内存分配策略

| 分配器 | 特点 | 适用场景 |
|-------|------|---------|
| `PooledByteBufAllocator` | 池化，减少内存分配开销 | 高并发、频繁分配释放 |
| `UnpooledByteBufAllocator` | 每次分配新内存 | 低并发、短期使用 |
| `AdaptiveByteBufAllocator` | 自适应选择堆/堆外 | 需要灵活内存策略 |
| `AdaptivePoolingAllocator` | 自适应池化 + 线程缓存 | 4.2 新增，性能优化 |

---

## 测试与质量

### 测试目录结构

```
src/test/java/io/netty/buffer/
├── AbstractByteBufTest.java           - ByteBuf 抽象测试基类
├── AbstractPooledByteBufTest.java     - 池化 ByteBuf 测试基类
├── PooledByteBufAllocatorTest.java    - 池化分配器测试
├── UnpooledByteBufAllocatorTest.java  - 非池化分配器测试
├── AdaptiveByteBufAllocatorTest.java  - 自适应分配器测试
├── ByteBufUtilTest.java               - 工具类测试
├── PoolArenaTest.java                 - PoolArena 测试
├── search/                            - 字符串搜索算法测试
│   ├── SearchProcessorTest.java
│   ├── BitapSearchProcessorFactoryTest.java
│   └── MultiSearchProcessorTest.java
└── ... (更多测试文件)
```

### 测试类别

- **字节序测试**：`BigEndian*Test.java`, `LittleEndian*Test.java`
- **内存类型测试**：`HeapByteBufTest`, `DirectByteBufTest`
- **特殊类型测试**：`CompositeByteBufTest`, `SlicedByteBufTest`
- **泄漏检测测试**：`ResourceLeakDetectorTest`

### 质量指标

- **测试覆盖率**：> 90%（估算）
- **性能基准**：`ByteBufAllocatorBenchmark`（在 microbench 模块）

---

## 常见问题 (FAQ)

### Q1: ByteBuf 与 ByteBuffer 的区别？

A: `ByteBuf` 相比 NIO 的 `ByteBuffer`：
- 提供了独立的读写指针（`readerIndex`/`writerIndex`）
- 支持引用计数和池化
- 支持组合缓冲区（零拷贝）
- 更丰富的 API（如 `getBytes`、`readBytes`）

### Q2: 什么时候使用池化 vs 非池化？

A:
- **池化（推荐）**：高并发、频繁分配释放、长期运行的服务
- **非池化**：短期使用、测试环境、低并发场景

### Q3: 如何避免内存泄漏？

A:
- 确保 `release()` 调用与 `retain()` 配对
- 使用 `-Dio.netty.leakDetection.level=paranoid` 在开发时检测
- 使用 `SimpleLeakAwareByteBuf` 包装以追踪泄漏

### Q4: Direct vs Heap ByteBuf 如何选择？

A:
- **Direct**：减少 JVM 堆内存占用、避免 GC 拷贝（适合 I/O 操作）
- **Heap**：创建/释放更快、支持数组访问（适合纯内存操作）

### Q5: 如何监控分配器性能？

A:
- 使用 `ByteBufAllocatorMetric` 获取统计信息
- JMX 集成（通过 `PooledByteBufAllocatorMetric`）
- 启用 JFR 事件（需要 `netty-jfr-stub`）

---

## 相关文件清单

### 核心类

```
src/main/java/io/netty/buffer/
├── ByteBuf.java                      # 缓冲区抽象接口
├── ByteBufAllocator.java             # 分配器接口
├── ByteBufUtil.java                  # 工具类
├── AbstractByteBuf.java              # ByteBuf 抽象基类
├── AbstractReferenceCountedByteBuf.java # 引用计数基类
├── PooledByteBufAllocator.java       # 池化分配器
├── UnpooledByteBufAllocator.java     # 非池化分配器
├── AdaptiveByteBufAllocator.java     # 自适应分配器
├── PoolArena.java                    # 内存池 Arena
├── PoolChunk.java                    # 内存块 Chunk
├── PoolSubpage.java                  # 内存页 Subpage
├── PoolThreadCache.java              # 线程本地缓存
├── CompositeByteBuf.java             # 组合缓冲区
├── DuplicatedByteBuf.java            # 复制缓冲区
├── SlicedByteBuf.java                # 切片缓冲区
└── search/                           # 字符串搜索算法
    ├── SearchProcessorFactory.java
    ├── AhoCorasicSearchProcessorFactory.java
    └── KmpSearchProcessorFactory.java
```

### 配置文件

```
pom.xml                              # Maven 构建配置
```

---

## 下一步建议

- 查看 `PooledByteBufAllocator` 源码了解池化实现细节
- 阅读 `PoolArena` 了解内存分配算法
- 查看 `ByteBufUtil` 了解常用工具方法
- 运行 `ByteBufAllocatorTest` 了解分配器行为
