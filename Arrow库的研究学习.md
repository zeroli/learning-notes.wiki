# Arrow库的核心架构

## 三大主要项目:
- Arrow - 核心列式内存格式和计算引擎
- Parquet - Parquet 文件格式实现
- Gandiva - 基于 LLVM 的表达式编译器

## 主要功能模块
- 数据处理层:
  - Type System - 丰富的数据类型系统([type.h])
  - Array/Builder - 高效的列式数据结构和构建器
  - Compute Engine - 向量化计算函数库(591个头文件)
  - Acero - 查询执行引擎,支持过滤、投影、聚合、连接等操作
- I/O 和序列化:
  - IPC - Arrow 进程间通信格式
  - CSV/JSON - 文本格式支持
  - Parquet - 完整的 Parquet 格式支持
  - Dataset API - 统一的分区数据集访问接口
- 存储和网络:
  - Filesystem - 抽象文件系统接口,支持本地、S3、GCS、Azure、HDFS
  - Flight - 高性能 RPC 系统
  - Flight SQL - SQL over Flight 协议

## 技术亮点
- 零拷贝设计 - 最小化数据复制
- 内存池抽象 - 可插拔的内存分配器
- Result导向的错误处理 - 使用 Status 和 Result 类
- SIMD优化 - 向量化计算
- 跨平台支持 - Linux/macOS/Windows,多编译器支持

## 代码规模
- 723个源文件 + 591个头文件(仅arrow目录)
- 47个CMakeLists.txt 文件
30个示例程序