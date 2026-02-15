# libjit 0.1.2 — 设计与实现详解

## 一、项目概述

**libjit** 是一个通用的即时编译 (JIT, Just-In-Time Compilation) 库，由 Southern Storm Software 的 Rhys Weatherley 开发，以 LGPL 许可证发布。它的核心设计理念是**与任何特定的虚拟机字节码格式或语言无关**，为自由软件项目提供一个通用的 JIT 编译基础设施，避免各项目从零开始编写 JIT。

### 关键设计目标

1. **语言/VM 无关性**：不绑定任何特定字节码格式，提供通用中间表示 (IR)
2. **跨平台可移植性**：支持 x86、x86-64，无原生代码生成器时自动回退到**解释器**
3. **线程安全**：通过显式锁机制支持多线程环境
4. **按需编译**：支持函数首次调用时才触发编译 (on-demand compilation)

---

## 二、整体架构

项目结构和编译流水线可以用以下层次描述：

```
┌─────────────────────────────────────────────────────────────────┐
│                       前端 (用户程序/dpas)                       │
│    使用 jit_function_create / jit_insn_* API 构建函数           │
├─────────────────────────────────────────────────────────────────┤
│                      中间表示层 (IR)                             │
│   Context → Function → Builder → Block → Instruction → Value   │
├─────────────────────────────────────────────────────────────────┤
│                      编译优化层                                  │
│   活跃性分析 · CFG构建 · 寄存器分配 · 窥孔优化                    │
├─────────────────────────────────────────────────────────────────┤
│                      后端代码生成                                │
│   jit-rules-x86.c │ jit-rules-x86-64.c │ jit-rules-interp.c   │
├─────────────────────────────────────────────────────────────────┤
│                      运行时支持                                  │
│   代码缓存 · 函数应用 · 闭包 · 异常处理 · 调试器 · ELF读写       │
└─────────────────────────────────────────────────────────────────┘
```

### 目录组织

| 目录 | 作用 |
|------|------|
| jit | 公开头文件，定义 API 接口 |
| jit | **核心实现**，IR、编译器、后端、运行时全在此 |
| jitdynamic | 动态库加载、C++ name mangling |
| jitplus | C++ 封装层 |
| dpas | 示例前端：Dynamic Pascal 语言 |
| tutorial | 教程代码 |
| tests | Pascal 测试用例 |
| tools | 代码生成辅助工具 |
| doc | Texinfo 文档 |

---

## 三、核心数据结构

### 3.1 Context (`jit_context_t`)

定义在 jit-internal.h，是整个 JIT 系统的顶层容器：

```c
struct _jit_context {
    jit_mutex_t     builder_lock;      // 构建过程的互斥锁
    jit_mutex_t     cache_lock;        // 代码缓存的互斥锁
    jit_function_t  functions;         // 函数链表头
    jit_function_t  last_function;     // 函数链表尾
    jit_meta_t      meta;              // 元数据
    struct jit_cache *cache;           // 代码缓存 (可执行内存)
    jit_readelf_t   elf_binaries;      // 已加载的 ELF 二进制
    jit_regsym_t    *registered_symbols; // 注册的外部符号
    jit_on_demand_driver_func on_demand_driver; // 按需编译驱动
};
```

- 每个 context 独立管理自己的函数集合、代码缓存和锁
- 通过 `builder_lock` 保证同一时刻只有一个线程在构建函数
- 通过 `cache_lock` 保护可执行内存的分配

### 3.2 Function (`jit_function_t`)

定义在 jit-internal.h：

```c
struct _jit_function {
    jit_context_t   context;          // 所属 context
    jit_function_t  next, prev;       // 双链表
    jit_function_t  nested_parent;    // 嵌套父函数
    jit_type_t      signature;        // 函数签名 (参数和返回类型)
    jit_builder_t   builder;          // 构建器 (编译后释放)
    int             is_recompilable;  // 是否可重编译
    int volatile    is_compiled;      // 是否已编译
    void * volatile entry_point;      // 编译后的入口地址
    jit_on_demand_func on_demand;     // 按需编译回调
    unsigned char   *redirector;      // 按需编译重定向器
    unsigned char   *indirector;      // 间接跳转器 (支持重编译)
};
```

**重要设计**：
- **Redirector**：一段小的机器码存根，函数未编译时入口指向它，它会调用 `on_demand_driver` 触发编译
- **Indirector**：通过间接跳转 `jmp *entry_point` 实现重编译支持——重编译只需更新 `entry_point` 指针

### 3.3 Builder (`jit_builder_t`)

定义在 jit-internal.h，是函数**构建阶段**的临时数据，编译完成后可丢弃：

```c
struct _jit_builder {
    jit_block_t  first_block, last_block;  // 基本块链表
    jit_block_t  entry;                     // 入口块
    jit_block_t  current_block;             // 当前正在构建的块
    jit_label_t  next_label;                // 下一个标签编号
    jit_block_t  *label_blocks;             // 标签→块映射表
    
    // 异常处理
    jit_value_t  setjmp_value, thrown_exception, thrown_pc;
    
    // 指令数组
    jit_insn_t   *insns;
    int          num_insns, max_insns;
    
    // 内存池
    jit_memory_pool value_pool, insn_pool, meta_pool;
    
    // 参数值
    jit_value_t  *param_values;
    jit_nint     frame_size;       // 栈帧大小 (由后端填充)
};
```

### 3.4 Basic Block (`jit_block_t`)

定义在 jit-internal.h：

```c
struct _jit_block {
    jit_function_t func;
    jit_label_t    label;
    int            first_insn, last_insn;  // 在指令数组中的范围
    jit_block_t    next, prev;             // 双链表
    int            entered_via_top : 1;    // 是否从上方顺序进入
    int            entered_via_branch : 1; // 是否从分支进入
    int            ends_in_dead : 1;       // 是否以死代码结尾
    void           *address;               // 编译后的地址
    void           *fixup_list;            // 需要回填的跳转
};
```

基本块通过 `first_insn` / `last_insn` 索引到 builder 的全局指令数组中。

### 3.5 Instruction (`jit_insn_t`)

定义在 jit-internal.h，采用经典的**三地址码**格式：

```c
struct _jit_insn {
    short       opcode;     // 操作码 (JIT_OP_*)
    short       flags;      // 标志位 (活跃性、标签等)
    jit_value_t dest;       // 目标操作数
    jit_value_t value1;     // 源操作数 1
    jit_value_t value2;     // 源操作数 2
};
```

`flags` 中编码了丰富的信息：
- **活跃性标志** (`DEST_LIVE`, `VALUE1_NEXT_USE` 等)：供寄存器分配器使用
- **类型标志** (`DEST_IS_LABEL`, `DEST_IS_FUNCTION`, `DEST_IS_NATIVE`)：指示操作数的特殊语义

### 3.6 Value (`jit_value_t`)

定义在 jit-internal.h，是 libjit 的**统一存储抽象**：

```c
struct _jit_value {
    jit_block_t block;           // 所在基本块
    jit_type_t  type;            // 类型
    // 值的性质
    int is_temporary : 1;        // 临时值
    int is_local : 1;            // 局部变量
    int is_constant : 1;         // 常量
    int is_parameter : 1;        // 函数参数
    // 分配状态
    int in_register : 1;         // 在寄存器中
    int in_frame : 1;            // 在栈帧中
    int in_global_register : 1;  // 在全局寄存器中
    int live : 1;                // 当前活跃
    short reg;                   // 分配的寄存器
    jit_nint frame_offset;       // 栈帧偏移
    jit_nuint usage_count;       // 使用计数 (全局分配参考)
};
```

临时值、局部变量、常量、参数都通过同一个 `jit_value_t` 类型表示，JIT 编译器自动决定将它们放在寄存器还是栈帧中。

### 3.7 Type System (`jit_type_t`)

定义在 jit-internal.h：

```c
struct _jit_type {
    unsigned int ref_count;       // 引用计数
    int          kind : 19;       // 类型种类
    int          abi : 8;         // 调用约定 (ABI)
    jit_nuint    size;            // 大小
    jit_nuint    alignment;       // 对齐
    jit_type_t   sub_type;        // 子类型 (指针的目标类型)
    unsigned int num_components;  // 字段数 (结构体/联合体)
    struct jit_component components[1]; // 柔性数组
};
```

支持原始类型 (`void`, `sbyte`, `int`, `long`, `float32`, `float64`, `nfloat`)、指针、结构体、联合体和函数签名。

---

## 四、编译流水线

### 4.1 IR 构建阶段

用户通过 C API 构建函数体：

```c
jit_context_t ctx = jit_context_create();
jit_context_build_start(ctx);

jit_type_t params[] = {jit_type_int, jit_type_int};
jit_type_t sig = jit_type_create_signature(jit_abi_cdecl, jit_type_int, params, 2, 1);
jit_function_t func = jit_function_create(ctx, sig);

jit_value_t x = jit_value_get_param(func, 0);
jit_value_t y = jit_value_get_param(func, 1);
jit_value_t sum = jit_insn_add(func, x, y);
jit_insn_return(func, sum);

jit_function_compile(func);
jit_context_build_end(ctx);
```

jit-insn.c (8166 行) 是最大的文件，实现了所有 IR 构建函数：
- 算术运算 (`jit_insn_add`, `jit_insn_mul`, ...)
- 比较与分支 (`jit_insn_branch_if`, `jit_insn_label`, ...)
- 内存操作 (`jit_insn_load`, `jit_insn_store`, ...)
- 函数调用 (`jit_insn_call`, `jit_insn_call_native`, ...)
- 异常处理 (`jit_insn_try_start`, `jit_insn_throw`, ...)
- 类型转换、地址运算等

**类型自动提升**：每个操作通过 `jit_opcode_descr` 表为不同类型 (int/uint/long/float32/float64/nfloat) 选择正确的操作码，并在必要时插入类型转换指令。

### 4.2 编译阶段

调用 `jit_function_compile()` 时，经过以下步骤：

#### (a) CFG 构建 — jit-cfg.c

从基本块链表构建控制流图 (CFG)，包含：
- `_jit_node_t` 节点 (包装基本块)
- `_jit_edge_t` 边 (前驱/后继关系)
- 特殊的 `entry` 和 `exit` 节点
- 使用位集 (`jit_bitset`) 跟踪 `live_in`, `live_out`, `live_use`, `live_def`

#### (b) 活跃性分析 — jit-live.c

在每个基本块内**从后向前**扫描指令，为每个 value 计算：
- `live` 标志：后续是否还会被使用
- `next_use` 标志：紧接着的下一条指令是否使用

这些信息存储在指令的 `flags` 位中，供寄存器分配器使用。同时支持**正向传播**和**反向传播**优化。

#### (c) 寄存器分配 — jit-reg-alloc.c

3878 行，是编译器中最复杂的部分之一。采用**基于基本块的贪心寄存器分配**策略：

- **代价模型**：为每个可选寄存器计算代价分数：
  - `COST_COPY = 4`（需要复制）
  - `COST_SPILL_DIRTY = 16`（溢出脏值到内存）
  - `COST_THRASH = 100`（寄存器频繁换入换出）
  - `COST_TOO_MUCH = 1000000`（不可用）
- **全局寄存器候选**：使用频率超过 `JIT_MIN_USED (3)` 次的值可能被分配到全局寄存器
- 支持**寄存器对** (long pair) 和**寄存器栈** (x87 FPU)

#### (d) 后端代码生成

根据目标架构选择不同后端：

| 后端 | 文件 | 说明 |
|------|------|------|
| x86 | jit-rules-x86.c, jit-gen-x86.h | 32 位 x86 原生代码 |
| x86-64 | jit-rules-x86-64.c, jit-gen-x86-64.h | 64 位 x86-64 原生代码 |
| 解释器 | jit-rules-interp.c | 回退解释器 |

`.ins` 文件 (jit-rules-x86.ins, jit-rules-x86-64.ins) 定义指令选择规则，将 IR 操作码映射到具体的机器指令模式。

`jit-gen-x86.h` 中定义了大量的 x86 指令编码宏，例如 `x86_mov_reg_reg()`, `x86_alu_reg_imm()` 等，用于直接生成机器码字节。

### 4.3 代码缓存 — jit-cache.c

管理**可执行内存**的分配和组织：

```c
struct jit_cache {
    struct jit_cache_page *pages;     // 页面列表
    unsigned long pageSize;           // 默认页大小 (64KB)
    jit_cache_method_t method_tree;   // 红黑树 (PC→方法映射)
    // ...
};
```

- 以 64KB 为单位分配可执行页面 (`mmap` + `PROT_EXEC`)
- 使用**红黑树**组织已编译方法，支持从 PC 地址快速查找对应的方法信息
- 支持最大 `64KB × 1024 = 64MB` 的单个方法
- 存储调试信息以支持 PC→源码行映射

---

## 五、运行时支持

### 5.1 函数应用 (Function Apply) — jit-apply.c

解决"只有函数指针和动态参数描述，如何调用"的问题：
- `jit_apply()` — 通过类型签名动态构造调用帧
- `jit_closure_create()` — 将动态函数包装为标准 C 函数指针
- 平台相关的规则定义在 jit-apply-x86.h 和 jit-apply-x86-64.h

### 5.2 异常处理 — jit-except.c

- 基于 `setjmp`/`longjmp` 实现跨函数异常传播
- 每个线程维护独立的异常状态 (`last_exception`)
- 可选使用 OS 信号 (`--enable-signals`)，将 SIGSEGV/SIGFPE 等转换为 JIT 异常
- 支持回溯 (backtrace) 栈跟踪

### 5.3 解释器回退 — jit-interp.c

5227 行的完整字节码解释器，作为无原生后端时的回退方案：
- 支持三种分派方式：
  - **Token threading**（使用 GCC computed goto `&&label`）
  - **PIC-safe token threading**（位置无关代码）
  - **Switch dispatch**（标准 C 兼容）
- 使用 3 个虚拟寄存器 (`r0`, `r1`, `r2`) + 栈式操作

### 5.4 线程支持 — jit-thread.c

- 抽象互斥锁 (`jit_mutex_t`)，支持 pthreads 和 Win32 线程
- 线程本地存储 (TLS)，用于存储每线程的异常和回溯信息
- `jit_thread_control` 结构存储线程上下文

### 5.5 ELF 读写 — jit-elf-read.c, jit-elf-write.c

支持将编译后的代码序列化到 ELF 格式和从 ELF 加载，实现预编译缓存。

---

## 六、辅助子系统

### 6.1 内存池 — jit-pool.c

定义在 jit-internal.h，用于高效分配固定大小的小对象：

```c
typedef struct {
    unsigned int     elem_size;
    unsigned int     elems_per_block;
    jit_pool_block_t blocks;
    void            *free_list;    // 空闲链表
} jit_memory_pool;
```

Value、Instruction、Meta 都从专用内存池分配，大幅减少 `malloc` 调用开销。

### 6.2 类型系统 — jit-type.c

引用计数管理，支持：
- 原始类型（预定义常量，如 `jit_type_int`）
- 结构体/联合体（柔性数组存储字段信息）
- 函数签名（包含 ABI 信息：cdecl / stdcall / fastcall）
- Tagged 类型（关联自定义数据）

### 6.3 调试支持 — jit-dump.c, jit-debugger.c

- `jit_dump_function()` 可以打印函数的完整 IR
- 断点钩子 (`jit_debugger_hook_func`) 支持单步调试
- PC→源码行号映射

---

## 七、前端示例：Dynamic Pascal (dpas)

dpas 目录实现了一个完整的 Pascal 子集编译器，展示了如何使用 libjit API：

| 文件 | 功能 |
|------|------|
| dpas-parser.y | Bison 语法定义 |
| dpas-scanner.l | Flex 词法扫描器 |
| dpas-semantics.h | 语义动作 (生成 libjit IR) |
| dpas-types.c | Pascal 类型到 jit_type_t 映射 |
| dpas-scope.c | 作用域和符号表管理 |
| dpas-function.c | 函数编译 |

---

## 八、C++ 封装层 (jitplus)

jitplus 提供面向对象的 C++ 封装：

- `jit_context` → `jit_plus_context`
- `jit_function` → `jit_plus_function`（支持虚函数重写 `build()`）
- `jit_value` → `jit_plus_value`（运算符重载）

---

## 九、关键设计特点总结

1. **三层抽象**：高级 API (jit_insn_*) → 平台无关 IR (三地址码) → 平台特定代码生成
2. **延迟编译 (On-Demand)**：通过 redirector 存根，函数在首次调用时才编译
3. **可重编译**：通过 indirector 间接跳转，可以无缝替换函数的编译代码
4. **优雅降级**：无原生代码生成器时自动使用解释器
5. **内存高效**：编译完成后 builder 可完全释放，运行时只保留入口点
6. **类型驱动的操作选择**：同一个 `jit_insn_add()` 根据操作数类型自动选择 int/long/float 版本的操作码和内建函数