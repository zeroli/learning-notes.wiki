## Valgrind通过Preload机制拦截malloc函数的完整流程

### 一、构建阶段：生成预加载库

#### 1. **编译vg_replace_malloc.c为静态库**

在Makefile.am中：

```makefile
# libreplacemalloc_toolpreload-<platform>.a
pkglib_LIBRARIES += libreplacemalloc_toolpreload-@VGCONF_ARCH_PRI@-@VGCONF_OS@.a

libreplacemalloc_toolpreload_@VGCONF_ARCH_PRI@_@VGCONF_OS@_a_SOURCES = \
    m_replacemalloc/vg_replace_malloc.c
```

这会生成：`libreplacemalloc_toolpreload-amd64-linux.a`

#### 2. **链接到工具的preload共享库**

在Makefile.am中：

```makefile
# vgpreload_memcheck-<platform>.so
noinst_PROGRAMS += vgpreload_memcheck-@VGCONF_ARCH_PRI@-@VGCONF_OS@.so

vgpreload_memcheck_..._so_SOURCES = mc_replace_strmem.c
vgpreload_memcheck_..._so_DEPENDENCIES = \
    $(LIBREPLACEMALLOC_@VGCONF_PLATFORM_PRI_CAPS@)
vgpreload_memcheck_..._so_LDFLAGS = \
    $(PRELOAD_LDFLAGS_...) \
    $(LIBREPLACEMALLOC_LDFLAGS_...)
```

最终生成：`vgpreload_memcheck-amd64-linux.so`（包含malloc替换函数）

### 二、启动阶段：设置LD_PRELOAD环境变量

在initimg-linux.c的`setup_client_env()`函数中：

```c
static HChar** setup_client_env ( HChar** origenv, const HChar* toolname)
{
   const HChar* preload_core    = "vgpreload_core";
   const HChar* ld_preload      = "LD_PRELOAD=";
   
   // 构建预加载库路径
   HChar* preload_tool_path = ...;
   VG_(snprintf)(preload_tool_path, ...,
                 "%s/vgpreload_%s-%s.so", 
                 VG_(libdir), toolname, VG_PLATFORM);
   
   // 生成完整的LD_PRELOAD字符串
   // 例如：LD_PRELOAD=/usr/lib/valgrind/vgpreload_core-amd64-linux.so:
   //                   /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so
   VG_(snprintf)(preload_string, ..., 
                 "%s/%s-%s.so:%s", 
                 VG_(libdir), preload_core, VG_PLATFORM, preload_tool_path);
   
   // 修改或添加LD_PRELOAD环境变量
   if (原环境中有LD_PRELOAD) {
      // 将预加载库插入到现有LD_PRELOAD之前
      VG_(snprintf)(cp, len, "%s%s:%s",
                    ld_preload, preload_string, 原LD_PRELOAD值);
   } else {
      // 新建LD_PRELOAD环境变量
      VG_(snprintf)(cp, len, "%s%s", ld_preload, preload_string);
   }
   
   return 修改后的环境变量数组;
}
```

**结果：**客户端程序启动时会看到：
```bash
LD_PRELOAD=/usr/lib/valgrind/vgpreload_core-amd64-linux.so:\
           /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so
```

### 三、加载阶段：动态链接器处理

#### 1. **LD_PRELOAD的工作原理**

当客户端程序启动时，Linux动态链接器（ld-linux.so）按以下顺序加载共享库：

```
1. LD_PRELOAD中指定的库（优先级最高）
   ├── vgpreload_core-amd64-linux.so
   └── vgpreload_memcheck-amd64-linux.so
2. 程序依赖的库（如libc.so）
3. 程序本身
```

#### 2. **符号解析顺序**

当程序调用`malloc()`时，动态链接器按加载顺序搜索符号：

```
符号搜索路径：
1. vgpreload_memcheck-amd64-linux.so  ← 找到！
   └── _vgr10010ZU_libcZdsoZa_malloc
2. libc.so（不会到达这里）
   └── malloc
```

### 四、符号重定向机制

#### 1. **特殊符号命名**

在vg_replace_malloc.c中：

```c
// 宏展开示例：
ALLOC_or_NULL(VG_Z_LIBC_SONAME, malloc, malloc)

// 展开后生成：
void* _vgr10010ZU_libcZdsoZa_malloc (SizeT n)
{
    void* v;
    DO_INIT;
    v = (void*)VALGRIND_NON_SIMD_CALL1( info.tl_malloc, n );
    return v;
}
```

**符号名称解析：**
- `_vgr` = Valgrind Replacement（替换函数标识）
- `10010` = 行为等价类标签
- `ZU` = Z编码的soname + 未编码的函数名
- `libcZdsoZa` = "libc.so*"的Z编码（`.`→`Zd`, `*`→`Za`）
- `malloc` = 原函数名

#### 2. **m_redir.c的重定向引擎**

在m_redir.c中，`VG_(redir_notify_new_DebugInfo)`函数：

```c
void VG_(redir_notify_new_DebugInfo)( const DebugInfo* newdi )
{
   // 当新的共享对象加载时（包括vgpreload_memcheck.so）
   
   // 1. 扫描新对象的所有符号
   for (i = 0; i < nsyms; i++) {
      VG_(DebugInfo_syms_getidx)( newdi, i, &sym_avmas, ...);
      
      // 2. 检查符号是否是重定向规格（以_vgr或_vgw开头）
      ok = VG_(maybe_Z_demangle)( 
              sym_name, &demangled_sopatt,  // 解码出 "libc.so*"
              &demangled_fnpatt,             // 解码出 "malloc"
              &isWrap, &becTag, &becPrio );
      
      if (ok) {
         // 3. 创建重定向规格
         spec = dinfo_zalloc(..., sizeof(Spec));
         spec->from_sopatt = "libc.so*";    // 匹配模式
         spec->from_fnpatt = "malloc";       // 函数模式
         spec->to_addr = sym_avmas.main;    // 替换函数地址
         
         specList = spec;
      }
   }
   
   // 4. 将规格与所有已加载对象的符号进行交叉匹配
   // 当libc.so加载时，它的malloc符号会匹配这个规格
   generate_and_add_actives( specList, newts, di, ts );
}
```

#### 3. **建立Active重定向绑定**

```c
// 数据结构
Specs:  (soname_pattern, fnname_pattern) -> redir_addr
        ("libc.so*", "malloc") -> 0x4001234 (vgpreload中的地址)

Active: orig_addr -> redir_addr
        0x7ffff7a5b000 (libc.so中的malloc) -> 0x4001234
```

### 五、运行时重定向

#### 1. **翻译时查询**

在m_translate.c中：

```c
// 当翻译客户端代码的call指令时
call_target = decode_call_instruction(...);

// 查询是否需要重定向
redirected_addr = VG_(redir_do_lookup)( call_target );

if (redirected_addr != NULL) {
    // 将call的目标改为重定向地址
    emit_call_instruction( redirected_addr );
} else {
    // 保持原始目标
    emit_call_instruction( call_target );
}
```

#### 2. **客户端调用流程**

```
客户端代码：
    ptr = malloc(100);
    
    ↓ (编译后)
    
    call 0x7ffff7a5b000  ← libc.so中的malloc地址
    
    ↓ (Valgrind翻译时)
    
    查询Active表：0x7ffff7a5b000 -> 0x4001234
    
    ↓ (修改翻译)
    
    call 0x4001234  ← vgpreload_memcheck.so中的替换函数
    
    ↓ (执行)
    
    _vgr10010ZU_libcZdsoZa_malloc(100)
      └─> VALGRIND_NON_SIMD_CALL1(info.tl_malloc, 100)
          └─> MC_(malloc)(tid, 100)  [memcheck的实现]
              └─> MC_(new_block)(...)
```

### 六、关键技术要点

#### 1. **为什么不直接名为malloc？**

如果替换函数也叫`malloc`，会导致符号冲突和递归调用问题。使用特殊命名：
- 避免与libc的malloc冲突
- 允许Valgrind的m_redir系统识别和处理
- 编码模式匹配信息到符号名中

#### 2. **LD_PRELOAD vs 符号重定向的配合**

```
LD_PRELOAD:
  - 确保vgpreload库最先被加载
  - 确保符号在全局符号表中优先
  
m_redir系统:
  - 在代码翻译阶段修改call目标
  - 处理间接调用、函数指针等复杂情况
  - 支持模式匹配（如"pthread_*"）
```

#### 3. **双层拦截机制**

```
Level 1: LD_PRELOAD（动态链接器层面）
  └─> 影响PLT/GOT表的填充
  
Level 2: m_redir（代码翻译层面）
  └─> 修改JIT生成的代码
  └─> 处理直接call、间接call、函数指针等所有调用方式
```

### 七、完整时序图

```
Valgrind启动
    ↓
[1] setup_client_env() 
    设置 LD_PRELOAD=/path/vgpreload_memcheck.so
    ↓
[2] execve(客户端程序, ..., 修改后的环境)
    ↓
[3] 动态链接器加载共享库
    - vgpreload_memcheck.so (包含_vgr*符号)
    - libc.so (包含真正的malloc)
    ↓
[4] VG_(redir_notify_new_DebugInfo)(vgpreload_memcheck.so)
    - 扫描符号表
    - 发现_vgr10010ZU_libcZdsoZa_malloc
    - 解码：匹配"libc.so*"中的"malloc"
    - 创建Spec：("libc.so*", "malloc") -> 0x4001234
    ↓
[5] VG_(redir_notify_new_DebugInfo)(libc.so)
    - 扫描符号表
    - 发现malloc @ 0x7ffff7a5b000
    - 匹配Spec
    - 创建Active：0x7ffff7a5b000 -> 0x4001234
    ↓
[6] 客户端代码执行到 call malloc
    ↓
[7] m_translate翻译这条指令
    - 查询：VG_(redir_do_lookup)(0x7ffff7a5b000)
    - 返回：0x4001234
    - 生成：call 0x4001234
    ↓
[8] 执行_vgr10010ZU_libcZdsoZa_malloc
    ↓
[9] VALGRIND_NON_SIMD_CALL1(info.tl_malloc, n)
    ↓
[10] MC_(malloc) -> MC_(new_block)
     - 实际分配内存
     - 创建MC_Chunk元数据
     - 设置影子内存状态
```

### 总结

Valgrind的malloc拦截是**三层机制的完美结合**：

1. **LD_PRELOAD**（环境变量）- 确保替换库优先加载
2. **特殊符号命名**（Z编码）- 编码重定向规则到符号名
3. **m_redir系统**（运行时）- 在代码翻译时重写调用目标

这种设计既充分利用了Linux动态链接的特性，又通过代码翻译实现了更细粒度的控制，确保了所有类型的函数调用（直接调用、间接调用、函数指针）都能被正确拦截。