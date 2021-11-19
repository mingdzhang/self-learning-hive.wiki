Welcome to the self-learning-hive wiki!

Hive version: 2.3.9

> 存储格式 Parquet

Parquet是一个支持嵌套数据的列式存储格式.

编码语言: Java 41.4%, Thrift 35.3%, Python 14.9%

名词:

* Block(HDFS Block): 指HDFS上的块概念
* File: 必需包含元数据的HDFS文件
* Row group: 行组, 将数据逻辑水平分区为行, 行组由数据集中每一列的列块组成.
* Column chunk: 列块, 特定列的数据块。位于特定的行组中, 保证在文件中是连续的.
* Page: 页, 列块被分成页. 页在概念上是一个不可分割的单元, 一个列块中有多种页类型.

文件格式:

```
4-byte magic number "PAR1"
<Column 1 Chunk 1 + Column Metadata>
<Column 2 Chunk 1 + Column Metadata>
...
<Column N Chunk 1 + Column Metadata>
<Column 1 Chunk 2 + Column Metadata>
<Column 2 Chunk 2 + Column Metadata>
...
<Column N Chunk 2 + Column Metadata>
...
<Column 1 Chunk M + Column Metadata>
<Column 2 Chunk M + Column Metadata>
...
<Column N Chunk M + Column Metadata>
File Metadata
4-byte length in bytes of file metadata (little endian)
4-byte magic number "PAR1"
```
上述例子中, 有N列 M行组, 文件元数据包含了所有列元数据开始位置的位置.

Readers首先读取文件元数据以找到他们所需的所有列块, 然后顺序读取列块.

![](https://camo.githubusercontent.com/e034316c88a806342315126d6b22f90cd88cdf810cb44c7725f63725e9037f96/68747470733a2f2f7261772e6769746875622e636f6d2f6170616368652f706172717565742d666f726d61742f6d61737465722f646f632f696d616765732f46696c654c61796f75742e676966)

元数据:

元数据有三种类型: file metadata, column(chunk) metadata, page header metadata

![](https://raw.githubusercontent.com/apache/parquet-format/master/doc/images/FileFormat.gif)

***

> 存储格式 ORC

ORC是一个自描述类型感知的列式存储文件格式.

针对大型流式读取进行了优化, 集成了对快速查找所需行的支持. 

因为ORC文件是类型感知的, 所以编码器会为该类型选择合适的编码, 并在写入文件时构建内部索引.

编码语言: Java 13.1%, C++ 8.0%

名词:

* Postscript: 提供了解释文件其余部分的必要信息, 包括文件的页脚和元数据部分的长度, 文件的版本以及使用的常规压缩类型.
* File Footer: 包含文件正文的布局, 类型架构信息, 行数以及每列的统计信息.
* Stripe: 条带数据块

一个ORC文件会被分成多个Stripe, 而且文件的元数据有每个字段的统计信息(max/min/sum/hasNull...), 为查询优化做好了基础准备

![](https://upload-images.jianshu.io/upload_images/2982570-cd693b955ba23b77.png?imageMogr2/auto-orient/strip|imageView2/2/w/601/format/webp)

***

> 存储格式 Parquet / ORC / AVRO 区别及对比

1.存储方式

列式存储: Parquet, ORC

行式存储: AVRO

2.存储方式

Parquet: Schema存储在Footer

ORC: Schema存储在Footer

AVRO: Schema和数据保存在一起

3.压缩比

Parquet: 高度压缩比并包含索引

ORC: 高度压缩比并包含索引

4.优缺点

Parquet: 支持大数据组建范围更广

ORC: No-hive大数据组件不支持, 但是查询性能优于Parquet

AVRO: 支持Schema变更

5.选型

1. 读取少数列选择ORC或者Parquet
2. 读取列较多选择AVRO更优
3. Schema变更频繁选择AVRO
4. 实际现在Parquet和ORC在一定程度上支持Schema变更, 比如在后面加列
5. ORC查询性能优于Parquet, 但Parquet支持的范围更广


