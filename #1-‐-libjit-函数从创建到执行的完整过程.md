下面以 t1.c 中的 `mul_add(x, y, z) = x * y + z` 为例，详细描述一个函数从创建到执行的完整过程。

---

## 第一阶段：环境准备

### 1. 创建 Context — `jit_context_create()`

**源码位置**: jit-context.c

```c
context = jit_context_create();
```

- 调用 `jit_init()` 确保 JIT 全局初始化
- 分配 `struct _jit_context` 结构体（jit-internal.h 中定义）
- 初始化两把互斥锁：`builder_lock`（构建锁）和 `cache_lock`（代码缓存锁）
- 设置默认的 on-demand 编译驱动为 `_jit_function_compile_on_demand`

### 2. 锁定构建环境 — `jit_context_build_start()`

**源码位置**: jit-context.c

```c
jit_context_build_start(context);
```

获取 `builder_lock` 互斥锁，确保在多线程环境中同一时刻只有一个线程在构建函数。

### 3. 创建函数签名 — `jit_type_create_signature()`

```c
params[0] = jit_type_int;
params[1] = jit_type_int;
params[2] = jit_type_int;
signature = jit_type_create_signature(jit_abi_cdecl, jit_type_int, params, 3, 1);
```

描述函数的 ABI（调用约定）、返回类型、参数类型和参数数量。这个签名会被后续的参数处理和代码生成使用。

---

## 第二阶段：创建函数对象

### 4. `jit_function_create(context, signature)`

**源码位置**: jit-function.c

这是函数对象诞生的地方，具体步骤：

| 步骤 | 操作 | 说明 |
|------|------|------|
| 4a | `jit_cnew(struct _jit_function)` | 分配并清零 `_jit_function` 结构体 |
| 4b | `jit_type_copy(signature)` | 复制签名，函数拥有自己的签名副本 |
| 4c | 分配 `redirector` | (native 后端) 在代码缓存中分配跳转桩，大小为 `jit_redirector_size` |
| 4d | 分配 `indirector` | (native 后端) 分配间接跳转桩，用于支持重编译 |
| 4e | `_jit_create_redirector()` | 将 redirector 指向 `on_demand_driver`，这样函数在首次调用时会触发按需编译 |
| 4f | 挂入链表 | 将 `func` 加入 `context->functions` 双向链表末尾 |

此时 `_jit_function` 的关键结构（jit-internal.h）：

```
_jit_function {
    context          → 所属上下文
    signature        → 函数签名 (int)(int,int,int)
    builder          → NULL (还未开始构建)
    entry_point      → 指向 redirector（按需编译入口）
    redirector       → on_demand_driver 跳转桩
    indirector       → entry_point 间接跳转桩
    is_compiled      → 0
    on_demand        → NULL
}
```

---

## 第三阶段：初始化 Builder（首次添加指令时自动触发）

### 5. `_jit_function_ensure_builder(func)`

**源码位置**: jit-function.c

当用户第一次调用 `jit_value_get_param()` 或 `jit_insn_*()` 时，内部会自动调用此函数来确保 Builder 存在：

**5a. 分配 `_jit_builder` 结构体**（jit-internal.h）

这个结构包含了构建过程中的所有临时状态：

```
_jit_builder {
    first_block / last_block   → 基本块链表
    entry / current_block      → 入口块 / 当前块
    value_pool / insn_pool / meta_pool  → 内存池
    insns[]                    → 指令数组（平坦列表）
    param_values[]             → 参数值数组
    label_blocks[]             → 标签→块映射
    frame_size                 → 栈帧大小
}
```

**5b. 初始化三个内存池**
- `value_pool` — 存放 `_jit_value` 结构体
- `insn_pool` — 存放 `_jit_insn` 结构体
- `meta_pool` — 存放元数据

**5c. 创建入口块** — `_jit_block_init(func)`

创建第一个 `_jit_block`，这是函数的入口基本块（jit-internal.h）。

**5d. 创建入参指令** — `_jit_create_entry_insns(func)`

根据签名中的参数，生成 `JIT_OP_INCOMING_REG` 或 `JIT_OP_INCOMING_FRAME_POSN` 指令，描述每个参数从哪里来（寄存器或栈帧位置）。

**5e. 标记初始化点**

```c
func->builder->init_block = func->builder->current_block;
func->builder->init_insn  = func->builder->current_block->last_insn + 1;
```

---

## 第四阶段：构建函数体（IR 指令）

### 6. 用户添加指令

这是用户直接操作的核心部分。每个 `jit_insn_*` 调用都会生成一条 IR 指令（`struct _jit_insn`，jit-internal.h）：

```c
struct _jit_insn {
    short       opcode;    // 操作码 (JIT_OP_ADD, JIT_OP_MUL, ...)
    short       flags;     // 标志位
    jit_value_t dest;      // 目标值
    jit_value_t value1;    // 操作数1
    jit_value_t value2;    // 操作数2
};
```

以 `mul_add` 为例：

```c
// 6a. 获取参数值
x = jit_value_get_param(function, 0);  // → _jit_value { is_parameter=1, index=0 }
y = jit_value_get_param(function, 1);  // → _jit_value { is_parameter=1, index=1 }
z = jit_value_get_param(function, 2);  // → _jit_value { is_parameter=1, index=2 }

// 6b. 创建乘法指令
temp1 = jit_insn_mul(function, x, y);
// → _jit_insn { opcode=JIT_OP_IMUL, dest=temp1, value1=x, value2=y }

// 6c. 创建加法指令
temp2 = jit_insn_add(function, temp1, z);
// → _jit_insn { opcode=JIT_OP_IADD, dest=temp2, value1=temp1, value2=z }

// 6d. 创建返回指令
jit_insn_return(function, temp2);
// → _jit_insn { opcode=JIT_OP_RETURN_INT, value1=temp2 }
```

每条指令被追加到 `builder->insns[]` 平坦数组中，同时更新 `current_block->last_insn`。

此时函数的 IR（中间表示）形如：

```
Block #0 (entry):
  INCOMING_FRAME_POSN  x, 0      // 参数 x 从栈帧偏移 0 取
  INCOMING_FRAME_POSN  y, 1      // 参数 y
  INCOMING_FRAME_POSN  z, 2      // 参数 z
  IMUL                 temp1, x, y
  IADD                 temp2, temp1, z
  RETURN_INT           temp2
```

---

## 第五阶段：编译（代码生成）

### 7. `jit_function_compile(func)`

**源码位置**: [jit-function.c](jit/jit-function.c#L700-L930)

这是将 IR 转换为机器码的核心流程：

#### 7a. 活跃性分析 — `_jit_function_compute_liveness(func)`

计算每个值（value）的"活跃区间"和"下次使用"信息。这决定了寄存器分配的策略：哪些值同时活跃、哪些可以共用同一个寄存器。

#### 7b. 全局寄存器分配 — `_jit_regs_alloc_global(&gen, func)`

分析函数中使用频率最高的值，为它们分配**全局寄存器**（在整个函数生命期内保持不变的寄存器）。

#### 7c. 获取代码缓存

```c
jit_mutex_lock(&(func->context->cache_lock));
cache = _jit_context_get_cache(func->context);
```

锁定代码缓存，申请一块可执行内存区域来存放生成的机器码。

#### 7d. 开始方法输出 — `_jit_cache_start_method()`

在缓存中标记一个新方法的开始位置。

#### 7e. 逐块生成代码（核心循环）

**源码位置**: jit-function.c

```c
block = 0;
while((block = jit_block_next(func, block)) != 0)
{
    // 跳过死代码块
    if(!(block->entered_via_top) && !(block->entered_via_branch))
        continue;

    _jit_gen_start_block(&gen, block);     // 通知后端：新块开始
    _jit_regs_init_for_block(&gen);        // 重置本地寄存器状态
    compile_block(&gen, func, block);      // 编译块中的每条指令
    _jit_regs_spill_all(&gen);             // 将活跃寄存器值写回栈帧
    _jit_gen_end_block(&gen, block);       // 通知后端：块结束
}
```

`compile_block()` 内部（jit-function.c）遍历块中的每条指令，对每条指令调用 `_jit_gen_insn(gen, func, block, insn)`，由**后端**（如 x86、x86-64、解释器）生成对应的机器码。

特殊指令如 `JIT_OP_INCOMING_REG`、`JIT_OP_OUTGOING_REG` 等会被特殊处理（寄存器分配/帧偏移设置）。

#### 7f. 生成 Epilog — `_jit_gen_epilog(&gen, func)`

输出函数的尾部代码（恢复栈帧、返回）。所有 `return` 路径都跳转到此处。

#### 7g. 回填 Prolog — `_jit_gen_prolog(&gen, func, start)`

现在已经知道了栈帧大小和使用了哪些寄存器，回到函数头部填写完整的序言代码（保存寄存器、调整栈指针等）。

#### 7h. CPU 缓存刷新

```c
jit_flush_exec(start, (unsigned int)(end - start));
```

刷新 CPU 指令缓存，确保新写入的机器码可执行。

#### 7i. 清理与记录

```c
_jit_function_free_builder(func);    // 释放整个 builder（内存池、指令数组等）
func->entry_point = start;           // 记录函数入口地址
func->is_compiled = 1;               // 标记为已编译
```

**Builder 被释放后**，`value_pool`、`insn_pool`、`meta_pool`、块列表、指令数组全部销毁——因为它们的使命已经完成，机器码已独立存在于代码缓存中。

---

## 第六阶段：解锁与执行

### 8. `jit_context_build_end(context)`

释放 `builder_lock`，允许其他线程构建函数。

### 9. `jit_function_apply(func, args, &result)` 执行

**源码位置**: jit-function.c

```c
if(func->is_compiled)
    entry = func->entry_point;
else
    entry = (*func->context->on_demand_driver)(func); // 触发按需编译

jit_apply(signature, func->entry_point, args, num_params, return_area);
```

通过 `jit_apply()` 按照 ABI 约定将参数放到正确的位置（寄存器/栈），跳转到 `entry_point` 执行机器码。

---

## C++ 封装的差异（On-Demand 模式）

在 C++ API 中（你当前打开的 jit-plus.h），函数构建采用**按需编译**模式：

```
jit_function 子类
    ↓
override build()     ← 用户在此构建 IR 指令
    ↓
override create_signature()  ← 用户定义签名
```

流程变为：

1. 构造 `jit_function` 时自动调用 `register_on_demand()`，注册 `on_demand_compiler` 回调
2. 首次调用函数时，redirector 跳转到 `_jit_function_compile_on_demand()`
3. `on_demand_compiler()` → 调用虚方法 `build()` → 用户构建 IR → 自动 `jit_function_compile()`
4. 返回编译后的 `entry_point`，此后直接执行

---

## 总结：关键数据结构生命周期

```
jit_context ─────────── 全程存在 ──────────── jit_context_destroy()
    │
    └── jit_function ─── 全程存在 ──────────── 随 context 销毁
            │
            ├── signature ── 全程存在
            ├── entry_point ── compile 后设置
            └── builder ──── create 时创建 ──── compile 后释放
                  ├── blocks[]
                  ├── insns[]
                  ├── value_pool
                  ├── insn_pool
                  └── meta_pool
```

**核心设计思想**：Builder 是临时的构建脚手架，编译完成后即被拆除；函数对象和机器码持久存在于 context 中直到 context 销毁。