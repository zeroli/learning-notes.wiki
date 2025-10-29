# Arrow Compute Engine 深度分析

一、整体架构

Compute Engine采用三层架构设计:

- Function层 - 函数抽象(5种类型)
  - ScalarFunction: 逐元素操作
  - VectorFunction: 数组级操作
  - ScalarAggregateFunction: 标量聚合
  - HashAggregateFunction: 分组聚合
  - MetaFunction: 元函数调度
- Kernel层 - 类型特化实现
  - 每个函数包含多个kernel(不同类型组合)
  - 支持SIMD特化(AVX512/AVX2/SSE4.2)
  - 运行时根据CPU能力动态选择
- Operator层 - 纯计算逻辑
  - 无状态的计算操作符
  - 通过模板实例化生成所有类型版本

二、核心技术亮点

1. 模板元编程的代码生成

单一操作符定义自动生成所有类型的kernel:
```c++
struct Add {
  template <typename T>
  static T Call(T lhs, T rhs) { return lhs + rhs; }
};

// 自动生成 int8, int16, int32, int64, float, double 等所有版本
GenerateNumeric<ScalarBinary<Add>>(type)
```
关键文件: codegen_internal.h

2. 类型分发系统
两种分发策略:
- DispatchExact: 精确匹配
- DispatchBest: 隐式转换 + 类型提升

支持复杂的类型匹配器:
- SameTypeId - 类型ID匹配
- Integer() - 任意整数类型
- BinaryLike() - 二进制/字符串类型
实现文件: function.h

3. 表达式系统
不可变表达式树,支持:
- 绑定(Binding): 类型推导 + kernel选择
- 规范化(Canonicalize): 表达式标准化
- 常量折叠(FoldConstants): 编译期求值
- 简化(Simplify): 基于谓词的优化
用途: 过滤下推、计算列、查询优化 核心文件: expression.h, expression.cc

4. SIMD优化策略
多层次优化:
- 同一函数有多个SIMD版本
- 运行时CPU检测选择最优版本
示例: aggregate_basic.cc, aggregate_basic_avx2.cc, aggregate_basic_avx512.cc

5. 内联数组迭代
```c++
VisitArraySpanInline<Type>(array, 
  [&](value) { /* 编译器可自动向量化 */ },
  [&]() { /* null处理 */ }
);
```
优势: Lambda内联 + 编译器自动向量化 实现: codegen_internal.h

三、关键实现文件

- Scalar函数 (97个文件)
  - 算术运算: scalar_arithmetic.cc
  - 字符串操作: scalar_string_utf8.cc
  - 时间操作: scalar_temporal_unary.cc
  - 类型转换: scalar_cast_numeric.cc
- Vector函数
  - 排序: vector_sort.cc
  - 过滤/选择: vector_selection.cc
  - 哈希: vector_hash.cc
- Aggregate函数
  - 基础聚合: aggregate_basic.cc
  - 方差/标准差: aggregate_var_std.cc
  - 分组聚合: hash_aggregate.cc

四、执行模型

Kernel执行流程
```
CallFunction(name, args)
  ↓
GetFunction(name) → Function
  ↓
DispatchBest(types) → 选择最佳Kernel
  ↓
kernel.init() → 创建KernelState
  ↓
KernelExecutor::Execute()
  ├─ ExecSpanIterator (批量处理)
  ├─ 空值传播 (PropagateNulls)
  └─ 内存预分配
  ↓
返回结果Datum
```

关键组件:
- ExecContext: 执行上下文(内存池、线程池、函数注册表)
- ExecBatch: 批量数据 + 可选的选择向量
- KernelState: kernel状态(跨批次复用)
实现: exec.h

五、设计模式

- 策略模式: Function(上下文) + Kernel(策略)
- 模板方法: ScalarAggregator的consume/merge/finalize
- 访问者模式: VisitArraySpanInline类型访问
- 注册表模式: FunctionRegistry全局发现
- 装饰器模式: Applicator包装Operator

六、性能特性

- ✅ 零成本抽象: 模板编译期解析
- ✅ SIMD向量化: 运行时选择最优指令集
- ✅ 缓存友好: 列式布局顺序访问
- ✅ 最小虚调用: switch分发替代虚函数
- ✅ 智能预分配: 固定宽度类型一次分配

七、目录结构总览
```
cpp/src/arrow/compute/
├── api.h                      # 主入口
├── function.h/kernel.h        # 核心抽象
├── expression.h               # 表达式系统
├── registry.h                 # 函数注册
├── exec.h                     # 执行模型
└── kernels/                   # 97个实现文件
    ├── scalar_*.cc            # 标量函数
    ├── vector_*.cc            # 向量函数
    ├── aggregate_*.cc         # 聚合函数
    └── codegen_internal.h     # 代码生成模板
```







































































































