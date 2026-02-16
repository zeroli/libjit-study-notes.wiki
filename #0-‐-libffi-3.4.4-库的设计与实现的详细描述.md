以下是对 **libffi 3.4.4** 库的设计与实现的详细描述：

---

## 一、项目概述

libffi（Foreign Function Interface）是一个可移植的底层库，它提供了在**运行时**调用任意函数的能力。它解决了一个核心问题：当程序在编译时不知道被调用函数的签名（参数类型、个数、返回值类型）时，如何按照目标平台的 **调用约定（Calling Convention）** 正确地设置栈帧、寄存器并执行函数调用。

典型的使用者包括：解释器（Python/CPython 的 `ctypes`）、JIT 编译器、语言间互操作桥接等。

---

## 二、整体架构

```
┌─────────────────────────────────────────────────┐
│              用户 API (ffi.h)                    │
│  ffi_prep_cif / ffi_call / ffi_closure_alloc    │
├─────────────────────────────────────────────────┤
│         平台无关核心层 (src/)                     │
│  prep_cif.c  types.c  closures.c  raw_api.c     │
│  tramp.c     debug.c  java_raw_api.c            │
├─────────────────────────────────────────────────┤
│      平台相关实现层 (src/<arch>/)                 │
│  ffi.c (C 层) + sysv.S / win64.S (汇编层)       │
│  ffitarget.h  internal.h                        │
├─────────────────────────────────────────────────┤
│  x86 │ x86_64 │ ARM │ AArch64 │ MIPS │ PPC │ …  │
└─────────────────────────────────────────────────┘
```

项目分为三层：

1. **公共 API 层**：头文件 ffi.h.in 定义了所有用户可见的类型和函数。
2. **平台无关核心层**：src 下的 `.c` 文件实现了与架构无关的逻辑（类型系统、CIF 准备、内存分配）。
3. **平台相关层**：x86、aarch64 等 30+ 个架构目录，每个包含 C 代码和手写汇编，实现特定 ABI 的调用/回调机制。

---

## 三、核心数据结构

### 3.1 `ffi_type` — 类型描述符

定义于 ffi.h.in：

```c
typedef struct _ffi_type {
  size_t size;                  // 类型大小（字节）
  unsigned short alignment;     // 对齐要求
  unsigned short type;          // 类型代码 (FFI_TYPE_INT, FFI_TYPE_STRUCT 等)
  struct _ffi_type **elements;  // 结构体成员数组（仅 STRUCT/COMPLEX 使用）
} ffi_type;
```

- **基本类型**以全局常量提供（`ffi_type_sint32`, `ffi_type_double` 等），在 types.c 中通过宏 `FFI_TYPEDEF` 批量定义，利用 `offsetof` 自动计算平台对齐。
- **结构体类型**由用户构建，`elements` 字段指向以 `NULL` 结尾的成员类型数组。
- 共定义了 16 种类型代码（`FFI_TYPE_VOID` = 0 到 `FFI_TYPE_COMPLEX` = 15）。

### 3.2 `ffi_cif` — 调用接口描述符（Call Interface Format）

```c
typedef struct {
  ffi_abi abi;              // 调用约定 (SYSV, STDCALL, WIN64…)
  unsigned nargs;           // 参数个数
  ffi_type **arg_types;     // 参数类型数组
  ffi_type *rtype;          // 返回值类型
  unsigned bytes;           // 栈空间需求（字节）
  unsigned flags;           // 返回值处理标志（平台相关）
} ffi_cif;
```

CIF 是 libffi 的核心抽象——它将「函数签名」编码为一个可在运行时使用的描述对象。

### 3.3 `ffi_closure` — 闭包（回调蹦床）

```c
typedef struct {
  union {
    char tramp[FFI_TRAMPOLINE_SIZE];  // 机器码蹦床
    void *ftramp;                      // 静态蹦床指针
  };
  ffi_cif   *cif;                     // 关联的 CIF
  void     (*fun)(ffi_cif*,void*,void**,void*);  // 用户回调函数
  void      *user_data;               // 用户数据
} ffi_closure;
```

---

## 四、核心工作流程

### 4.1 前向调用 (ffi_call)

```
用户代码
  │
  ▼
ffi_prep_cif()          ← 准备 CIF (一次性)
  │  ├─ 验证 ABI 合法性
  │  ├─ initialize_aggregate() 递归计算结构体 size/alignment
  │  ├─ 计算栈空间需求 (bytes)
  │  └─ ffi_prep_cif_machdep()  ← 平台相关处理：设置 flags
  ▼
ffi_call(cif, fn, rvalue, avalue)  ← 实际调用
  │  ├─ ffi_call_int()          ← C 层：构建 call_frame
  │  │   ├─ alloca() 分配栈空间
  │  │   ├─ 按 ABI 规则填充参数（寄存器 vs 栈，方向，对齐）
  │  │   └─ 处理结构体返回值指针
  │  └─ ffi_call_i386() / ffi_call_SYSV()  ← 汇编层
  │       ├─ 设置真实栈帧
  │       ├─ 加载寄存器参数
  │       ├─ CALL 目标函数
  │       └─ 按 flags 提取返回值
  ▼
返回结果到 rvalue
```

以 x86 为例（ffi.c），`ffi_call_int()` 的关键设计：

1. **多 ABI 支持**：通过 `abi_params` 表（第 248 行）参数化不同调用约定（SYSV、STDCALL、FASTCALL、PASCAL、THISCALL、REGISTER），控制参数增长方向（`dir`）、寄存器分配（`nregs/regs[]`）和静态链寄存器。
2. **参数布局**：根据 `dir` 值，参数从低地址向高地址（正序）或从高地址向低地址（逆序，如 PASCAL）排列。
3. **小类型提升**：`extend_basic_type()` 对 sint8/uint16 等做符号/零扩展，符合 C 的默认参数提升规则。

### 4.2 反向调用 / 闭包 (Closure)

闭包允许将一个 C 函数指针「伪造」出来——调用者以为在调用普通 C 函数，实际上执行的是用户提供的回调。

```
外部代码调用 closure 指针
  │
  ▼
蹦床代码 (trampoline)        ← 可执行的机器码片段
  │  ├─ 从蹦床中提取 closure 指针
  │  └─ 跳转到 ffi_closure_SYSV() 等平台汇编入口
  ▼
汇编入口
  │  ├─ 保存所有参数寄存器到栈帧
  │  ├─ 构建 avalue[] 指针数组
  │  └─ 调用 ffi_closure_inner()
  ▼
ffi_closure_inner()
  │  └─ 调用 closure->fun(cif, rvalue, avalue, user_data)
  ▼
用户回调函数执行
  │
  ▼
汇编入口返回
  │  └─ 按 ABI 将 rvalue 放入正确的寄存器/栈位置
  ▼
返回给外部调用者
```

#### 内存管理

闭包需要**同时可写和可执行**的内存，这在现代 OS 安全策略（W^X, DEP, SELinux, PaX）下是个难题。closures.c 实现了多种策略：

| 平台 | 策略 |
|-------|------|
| macOS (Mach) | `vm_remap()` 将代码页模板映射到新页面，config 页可写、trampoline 页可执行 |
| NetBSD | `PROT_MPROTECT` + `mremap(MAP_REMAPDUP)` 双映射 |
| Linux | 尝试 `mmap(PROT_EXEC|PROT_WRITE)`；若被 SELinux/PaX 阻止，回退到 `tmpfile + mmap` 双映射 |
| Windows | `VirtualAlloc(PAGE_EXECUTE_READWRITE)` |
| 静态蹦床 | tramp.c 使用预编译的蹦床代码表，避免运行时生成可执行代码 |

### 4.3 静态蹦床机制 (Static Trampolines)

tramp.c 实现了一种更安全的闭包方案：

- 在 `.text` 段预先编译好一张**蹦床代码表**（数百个固定模式的蹦床指令序列）。
- 运行时将代码表通过 `mmap` 映射为可执行页，参数表映射为可写页。
- 每个蹦床通过固定偏移读取参数表中的 `data`（closure 指针）和 `code`（处理函数），无需运行时生成机器码。

---

## 五、平台抽象层设计

每个架构目录（如 x86、`src/aarch64/`）必须提供：

| 文件 | 作用 |
|------|------|
| `ffitarget.h` | 定义 `ffi_abi` 枚举、`ffi_arg`/`ffi_sarg` 类型、`FFI_TRAMPOLINE_SIZE`、`FFI_CLOSURES` 等宏 |
| ffi.c | 实现 `ffi_prep_cif_machdep()`、`ffi_call()` 的 C 层、`ffi_prep_closure_loc()` |
| `sysv.S` / `unix.S` | 实现汇编层的 `ffi_call_SYSV()`、`ffi_closure_SYSV()` 等 |
| internal.h | 内部常量（返回值类型标志、寄存器编号等） |

以 **x86** 为例：

- ffitarget.h 定义了 7 种 ABI：`FFI_SYSV`, `FFI_STDCALL`, `FFI_THISCALL`, `FFI_FASTCALL`, `FFI_MS_CDECL`, `FFI_PASCAL`, `FFI_REGISTER`。
- internal.h 定义了 14 种返回值类型标志（`X86_RET_FLOAT`, `X86_RET_INT64`, `X86_RET_STRUCTPOP` 等）。
- `ffi_prep_cif_machdep()` 根据返回类型设置 `cif->flags`，并根据 ABI 计算栈空间。

以 **AArch64** 为例：

- 需要处理 HFA（Homogeneous Floating-point Aggregate）检测，因为 ARM64 ABI 将 HFA 通过浮点寄存器传递。
- 包含 `ffi_clear_cache()` 在修改代码后刷新指令缓存（`__builtin___clear_cache` / `FlushInstructionCache`）。

---

## 六、类型系统实现

types.c 使用了一个精巧的宏来自动计算每种基本类型的大小和对齐：

```c
#define FFI_TYPEDEF(name, type, id, maybe_const)  \
struct struct_align_##name {                       \
  char c;                                          \
  type x;                                          \
};                                                 \
maybe_const ffi_type ffi_type_##name = {           \
  sizeof(type),                                    \
  offsetof(struct struct_align_##name, x),  /* 对齐 = 结构体中 x 的偏移 */  \
  id, NULL                                         \
}
```

技巧在于：`struct { char c; type x; }` 中 `x` 的偏移量恰好等于 `type` 的对齐要求（编译器会在 `c` 后插入填充以满足 `x` 的对齐）。

结构体类型的 size/alignment 计算在 `initialize_aggregate()` 中递归完成：
- 按成员顺序累加 size，每次对齐到成员的 alignment
- 整体 alignment 取所有成员 alignment 的最大值
- 最终 size 对齐到整体 alignment（尾部填充）

---

## 七、变参函数支持

`ffi_prep_cif_var()` 处理变参函数：

1. 调用 `ffi_prep_cif_core()` 并标记 `isvariadic = 1`
2. 对可变参数进行 **默认参数提升** 检查：`float` 和小于 `int` 的类型不能作为变参传递（必须提升后传入），否则返回 `FFI_BAD_ARGTYPE`
3. 某些平台（定义了 `FFI_TARGET_SPECIFIC_VARIADIC`）会调用 `ffi_prep_cif_machdep_var()` 做特殊处理（如 AArch64 需要区分固定参数和可变参数使用不同寄存器）

---

## 八、Raw API 与 Java Raw API

- **Raw API**（raw_api.c）：将参数打包为 `ffi_raw` 联合体的连续数组，跳过指针间接层，在某些架构（如 x86-32，`FFI_NATIVE_RAW_API = 1`）上可以直接传递原始内存块，性能更高。
- **Java Raw API**（java_raw_api.c）：为 Java 的 GCJ 设计，64 位类型占 2 个 slot，其他占 1 个 slot，模拟 Java 栈帧布局。此 API 已标记为 `deprecated`。

---

## 九、构建系统

- 使用 **Autotools**（`configure.ac` + Makefile.am），configure.host 根据 target triple 选择正确的架构目录。
- ffi.h.in 中的 `@TARGET@`、`@HAVE_LONG_DOUBLE@`、`@FFI_EXEC_TRAMPOLINE_TABLE@` 等占位符在 configure 阶段被替换。
- 同时提供 MSVC 构建支持（msvc_build）和 Xcode 支持（libffi.xcodeproj）。

---

## 十、安全特性

1. **W^X 兼容**：闭包分配使用双映射（writable 和 executable 分离），兼容 SELinux、PaX、macOS Hardened Runtime。
2. **静态蹦床**：避免运行时生成可执行代码，兼容禁止 JIT 的环境。
3. **ENDBR 指令**：在 x86 蹦床中包含 `ENDBR32/ENDBR64` 以兼容 Intel CET（Control-flow Enforcement Technology）。
4. **指针认证**：AArch64 macOS 上使用 `ptrauth` API 对蹦床指针进行签名和验证。

---

## 十一、总结

libffi 的设计精髓在于将**调用约定**这一高度平台相关的概念抽象为两个简洁的操作：

| 操作 | 含义 | 核心函数 |
|------|------|----------|
| **前向调用** | 我有函数指针和参数，帮我按正确 ABI 调用它 | `ffi_prep_cif()` → `ffi_call()` |
| **反向回调** | 帮我生成一个函数指针，别人调用它时执行我的回调 | `ffi_closure_alloc()` → `ffi_prep_closure_loc()` |

所有复杂性（寄存器分配、栈布局、结构体传递规则、返回值处理、内存保护）都被封装在每个架构的 ffi.c + 汇编文件中，对用户完全透明。这使得 libffi 成为了跨语言调用基础设施的事实标准——被 CPython、Ruby、GHC、GCC (libgcj)、LLVM 等众多项目依赖。