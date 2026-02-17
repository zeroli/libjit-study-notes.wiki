## libjit 解释器（Interpreter）工作原理详解

libjit 的解释器是一个 **fallback 后端**，用于在没有原生 CPU 代码生成支持的平台上执行 JIT 编译的函数。当编译宏 `JIT_BACKEND_INTERP` 被定义时启用。核心代码在 jit-interp.c、jit-interp.h 和 jit-rules-interp.c 中。

---

### 1. 整体架构：虚拟机（VM）模型

libjit 解释器本质上是一个 **基于寄存器+栈的字节码虚拟机**。它不生成原生机器码，而是将 libjit 的 IR（中间表示）编译成一种 **自定义的操作码（opcode）流**，然后通过解释器循环逐条执行。

架构层次：

```
用户构建 IR (jit_insn_*) 
    → 编译期: IR 编译为 opcode 流 (_jit_gen_insn)
        → 运行期: 解释器执行 opcode 流 (_jit_run_function)
```

---

### 2. 编译阶段：IR → Opcode 流

#### 2.1 Opcode 流格式

Opcode 流以 `void*` 数组形式存储，每个指令由一个 **opcode 字（word）** 加零到多个 **参数字** 组成。例如：

| 指令 | 格式 |
|------|------|
| `JIT_OP_NOP` | `[opcode]` (1 word) |
| `JIT_OP_BR` | `[opcode][relative_offset]` (2 words) |
| `JIT_OP_CALL` | `[opcode][function_ptr]` (2 words) |
| `JIT_OP_CALL_EXTERNAL` | `[opcode][signature][func_ptr][num_fixed_args]` (4 words) |

#### 2.2 代码生成核心：`_jit_gen_insn()`

jit-rules-interp.c 中的 `_jit_gen_insn()` 函数（jit-rules-interp.c起）负责将每条 IR 指令编译为 opcode 流。流程为：

1. **加载操作数**：通过 `load_value()` 将操作数从局部变量帧/参数帧加载到虚拟寄存器 r0/r1/r2
2. **写入 opcode**：通过 `jit_cache_opcode()` 将操作码写入缓存
3. **存回结果**：通过 `store_value()` 将结果从虚拟寄存器写回栈帧

```c
// 典型的代码生成模式（default 分支）
if(insn->value1) load_value(gen, insn->value1, 1);  // → r1
if(insn->value2) load_value(gen, insn->value2, 2);  // → r2
jit_cache_opcode(&(gen->posn), insn->opcode);        // 写opcode
store_value(gen, insn->dest);                         // r0 → 目标
```

#### 2.3 `load_value()` 的工作

`load_value()` 根据值的类型产生不同的加载 opcode：

- **常量**：产生 `JIT_OP_LDC_0_INT` 等指令，后跟内联常量值
- **局部变量**（`frame_offset >= 0`）：产生 `JIT_OP_LDL_x_TYPE` 指令
- **函数参数**（`frame_offset < 0`）：产生 `JIT_OP_LDA_x_TYPE` 指令

其中 `x` = 0/1/2 表示目标虚拟寄存器编号。

#### 2.4 函数 Prolog

jit-rules-interp.c 在 opcode 流开头写入一个 `jit_function_interp` 结构体：

```c
struct jit_function_interp {
    jit_function_t func;       // 关联的函数
    unsigned int args_size;    // 参数区大小（字节）
    unsigned int frame_size;   // 栈帧大小（字节）
    unsigned int working_area; // 工作栈区大小（item 数）
};
```

实际的 opcode 紧跟在这个头部之后。

---

### 3. 运行时执行：解释器主循环

#### 3.1 入口：`jit_function_apply()`

从 jit-interp.c 起的 `jit_function_apply_vararg()` 是外部调用入口：

1. 设置 `setjmp` 异常捕获点
2. 触发 on-demand 编译（如果函数未编译）
3. 将用户提供的 `void** args` 参数转换为 `jit_item*` 格式的参数缓冲区
4. 调用 `_jit_run_function()` 执行解释
5. 将结果从 `jit_item` 返回区拷贝回用户的 `return_area`

#### 3.2 核心执行函数：`_jit_run_function()`

jit-interp.c 是解释器的心脏，关键局部变量：

```c
void _jit_run_function(jit_function_interp_t func, jit_item *args, jit_item *return_area)
{
    jit_item *frame_base;  // 帧基址（alloca 分配）
    jit_item *frame;       // 帧指针（局部变量起始）
    jit_item *stacktop;    // 栈顶指针（工作栈）
    jit_item r0, r1, r2;   // 三个虚拟寄存器
    void **pc;             // 程序计数器
    ...
}
```

#### 3.3 栈帧布局

```
alloca 分配的内存块:
┌──────────────────────┐ ← frame_base
│   Working Area       │  (临时计算栈，向下增长)
│   (stacktop 初始位置)  │
├──────────────────────┤ ← frame = stacktop（初始时相等）
│   Local Variables    │  (局部变量帧)
│   (frame_size 大小)   │
└──────────────────────┘

args 参数缓冲区 (由调用者传入):
┌──────────────────────┐ ← args
│   参数值...            │
└──────────────────────┘
```

- `stacktop` 向**低地址**增长（`stacktop--` 压栈）
- 局部变量通过 `frame[offset]` 访问（正偏移）
- 参数通过 `args[offset]` 访问（编码时为负偏移，运行时取反）

#### 3.4 三种指令分发策略

libjit 支持三种 opcode 分发方式，通过 mklabel.sh 生成的 `jit-interp-labels.h` 定义宏：

**方式一：Threaded Token (非 PIC，GCC computed goto)**
```c
#define VMSWITCH(pc)   { goto *main_label_table[VMFETCH((pc))];
#define VMCASE(val)    val##_label
#define VMBREAK        goto *main_label_table[VMFETCH((pc))]
```
每个 opcode 对应一个 C 标签（如 `JIT_OP_IADD_label`），通过 `&&label` 取地址放入跳转表。执行完一条指令后，直接 `goto` 到下一条指令对应的标签——这是 **最快** 的分发方式。

**方式二：Threaded Token (PIC，位置无关代码)**
```c
#define VMSWITCH(pc)   { goto *(&&JIT_OP_NOP_label + main_label_table[VMFETCH((pc))]);
```
跳转表存储的是相对于 `JIT_OP_NOP_label` 的偏移量，兼容 PIC 代码。

**方式三：Switch-based（回退方案）**
```c
#define VMSWITCH(pc)   for(;;) { switch(VMFETCH((pc)))
#define VMCASE(val)    case (val)
#define VMBREAK        break
```
标准的 `switch-case` 循环，最慢但最便携。

选择逻辑（jit-interp.c）：
```c
#ifdef HAVE_COMPUTED_GOTO
    #if defined(PIC) && defined(HAVE_PIC_COMPUTED_GOTO)
        JIT_INTERP_TOKEN_PIC    // PIC + computed goto
    #elif defined(PIC)
        JIT_INTERP_SWITCH       // PIC 但不支持 PIC computed goto → fallback
    #else
        JIT_INTERP_TOKEN        // 非 PIC + computed goto（最优）
    #endif
#else
    JIT_INTERP_SWITCH           // 无 computed goto → switch
#endif
```

#### 3.5 指令执行示例

**算术指令**（如 `JIT_OP_IADD`）：
```c
VMCASE(JIT_OP_IADD):
{
    VM_R0_INT = VM_R1_INT + VM_R2_INT;  // r0 = r1 + r2
    VM_MODIFY_PC(1);                      // pc += 1
}
VMBREAK;
```
操作数已经由 `load_value()` 在编译期安排加载到 r1、r2，结果放 r0。

**条件分支**（如 `JIT_OP_BR_IEQ`）：
```c
VMCASE(JIT_OP_BR_IEQ):
{
    if(VM_R1_INT == VM_R2_INT)
        pc = VM_BR_TARGET;     // pc = pc + offset（跳转）
    else
        VM_MODIFY_PC(2);       // 跳过 opcode + offset 两个字
}
VMBREAK;
```

**函数调用**（`JIT_OP_CALL`）：
```c
VMCASE(JIT_OP_CALL):
{
    call_func = (jit_function_t)VM_NINT_ARG;  // 从指令流读取目标函数
    VM_MODIFY_PC(2);
    entry = call_func->entry_point;
    _jit_backtrace_push(&call_trace, pc);
    if(!entry)
        entry = (*call_func->context->on_demand_driver)(call_func);  // 按需编译
    _jit_run_function((jit_function_interp_t)entry, stacktop, return_area);  // 递归解释
    _jit_backtrace_pop();
}
```
解释器通过 **递归调用 `_jit_run_function()`** 实现被调函数的执行。参数通过 `stacktop` 传递——调用方先通过 `JIT_OP_PUSH_*` 将参数压入工作栈，被调方通过 `JIT_OP_LDA_*` 从 args 区读取。

**尾调用**（`JIT_OP_CALL_TAIL`）：通过 `VM_PERFORM_TAIL` 宏复用当前帧，跳转到 `restart_tail` 标签重新开始执行，避免栈增长。

**外部调用**（`JIT_OP_CALL_EXTERNAL`）：调用 `apply_from_interpreter()` → `jit_apply()` 桥接到原生函数。

---

### 4. 异常处理

- 函数入口：如果函数包含 `try` 块，通过 `setjmp` 设置捕获点
- `JIT_OP_THROW`：查找当前函数的 catch handler，找到则跳转，否则通过 `jit_exception_throw()` 向上层传播
- `JIT_OP_CALL_FINALLY` / `JIT_OP_LEAVE_FINALLY`：将返回地址压栈/出栈，模拟 finally 块
- `VM_BUILTIN`：溢出/除零等内建异常通过跳转到 `handle_builtin` 标签触发 `jit_exception_builtin()`

---

### 5. 虚拟寄存器系统

解释器定义了 **3 个虚拟寄存器** r0、r1、r2（jit-rules-interp.h），每个都是 `jit_item` 联合体：

```c
typedef union {
    jit_int     int_value;
    jit_uint    uint_value;
    jit_long    long_value;
    jit_float32 float32_value;
    jit_float64 float64_value;
    jit_nfloat  nfloat_value;
    void       *ptr_value;
} jit_item;
```

约定：
- **r0**：目标/结果寄存器
- **r1**：第一操作数
- **r2**：第二操作数

由于 `JIT_ALWAYS_REG_REG=1`，所有运算都必须先加载到寄存器再操作。

---

### 6. 总结流程图

```
jit_function_apply()
  └→ jit_function_apply_vararg()
       ├─ on_demand_driver() → 编译 IR 为 opcode 流
       │    └→ _jit_gen_insn() 逐条翻译
       │         ├─ load_value() → 产生 LDL/LDA/LDC opcode
       │         ├─ jit_cache_opcode() → 写入操作码
       │         └─ store_value() → 产生 STL/STA opcode
       ├─ 准备参数缓冲区 (jit_item*)
       └→ _jit_run_function()
            ├─ alloca 分配栈帧
            ├─ setjmp 设置异常点
            └─ VMSWITCH 循环
                 ├─ VMCASE(JIT_OP_IADD): r0=r1+r2
                 ├─ VMCASE(JIT_OP_BR_IEQ): if(r1==r2) goto target
                 ├─ VMCASE(JIT_OP_CALL): 递归 _jit_run_function()
                 ├─ VMCASE(JIT_OP_RETURN_INT): return_area=r1
                 └─ ...（200+ 种操作码）
```

关键设计特点：
- **自定义字节码**而非标准 IL，opcode 和 libjit IR 一一对应
- **Threaded dispatch**（computed goto）优化分发性能
- **三虚拟寄存器**模型简化了编译器后端实现
- **递归解释**实现函数调用，通过尾调用优化避免栈溢出
- 通过 `jit_apply` 桥接调用外部原生函数