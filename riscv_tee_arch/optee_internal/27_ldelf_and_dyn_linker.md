# **Chapter 27 —&#x20;**`ldelf`**：OP-TEE User TA 的 ELF Loader、Dynamic Linker 与运行时装载架构**

OP-TEE OS Internals · PART V — Trusted Application Runtime

源码基线：OP-TEE 4.11.0 · 难度：Advanced / Staff Engineer

## **一、本章目标：从 ELF 文件到真正运行的 Trusted Application**

本章研究 OP-TEE 内部一个非常重要、却容易被低估的组件：`ldelf`。

如果只从功能上理解它，可以用一句话概括：

> `ldelf` 负责将经过可信加载流程取得的 ELF 程序及其依赖库装入 User TA 地址空间，处理重定位和动态符号，建立能够执行的用户态程序映像。

但是，真正值得深入的不是它会解析 ELF，而是它背后的 OS 设计。

为什么 OP-TEE 要单独实现一个 Loader？为什么不让 Kernel 直接完成所有 ELF 加载工作？为什么 Loader 本身在用户态执行，却能够要求 Kernel 修改 TA 页表？如何保证恶意 ELF 无法利用 Loader 越权？Loader 的运行时状态为什么还需要保留？

这些问题能够把 `ldelf`、TA Manager、Memory Management、Syscall、Crypto、Secure Storage 和 Architecture Backend 串联起来。

### **本章需要掌握的八项能力**

1. 理解 `ldelf` 在整个 OP-TEE 架构中的定位与设计动机。
2. 理解 Core 如何建立 `ldelf` 的执行环境，并进入 Loader。
3. 理解 ELF 的 `PT_LOAD`、`PT_DYNAMIC`、`PT_TLS` 等内容与加载过程的关系。
4. 从源码理解 TA Segment Mapping、BSS、Stack、ASLR 和最终内存权限。
5. 掌握 PIE、Load Bias、GOT、Relocation、Symbol Resolution 和动态库依赖处理。
6. 理解 `ldelf` 专用 Syscall、Core VM、TA Binary Store 之间的职责划分。
7. 分析 Loader 的失败清理、恶意输入、安全边界和运行时动态加载。
8. 面对修改 Loader 的需求，能够评估 ABI、安全、内存、性能和跨架构影响。

本章以 4.11.0 源码为基线。涉及架构或编译配置差异时，会区分通用机制、具体实现和需要在目标平台核验的条件，而不会把 Arm 的实现直接等同于 RISC-V。

## **27.1 首先理解：为什么 OP-TEE 需要&#x20;**`ldelf`**？**

### **27.1.1 把 TA 当成真正的用户态进程来思考**

考虑一个最简单的 User TA：

```
TEE_Result TA_CreateEntryPoint(void)
{
    return TEE_SUCCESS;
}

TEE_Result TA_OpenSessionEntryPoint(
    uint32_t param_types,
    TEE_Param params[4],
    void **session_ctx)
{
    return TEE_SUCCESS;
}
```

在源代码层面，它只是 C 函数。

但是从 OS 的角度看，这些函数并不能直接运行。

首先需要建立执行这些函数所依赖的完整环境：

- 代码被映射到可执行虚拟地址。
- `.rodata`、`.data` 和 `.bss` 正确布局。
- Global Variables 的地址经过必要的重定位。
- 依赖的共享库已经加载并完成符号解析。
- User Stack、Heap、TLS 等运行时资源按需建立。
- Kernel 能够区分 TA 地址与 Kernel 地址。
- 用户态入口 PC、SP 和 ABI 状态正确。
- TA 不能修改其他 TA、Kernel 或不属于自己的内存。

这些工作并不属于 TA 的业务逻辑，而是 OS 的程序加载与运行时支持机制。

在 Linux 中，这些职责分布在 Kernel ELF Loader、Dynamic Linker（如 `ld-linux`）和用户态 C Runtime 之间。

在 OP-TEE 中，对应的职责则分布在 **Core、**`ldelf`**、**`libutee`**&#x20;和 TA Runtime** 之间。

### **27.1.2 为什么不把 ELF Loader 全部放在 OP-TEE Kernel？**

可以设计两种架构。

方案 A：Kernel 内置完整 Loader

**Kernel**

ELF Parser · Dynamic Linker · VM · TA Manager

User TA

ELF 解析和复杂重定位代码都在高权限内核中执行。

方案 B：OP-TEE 的分层 Loader

Core VM / Trusted Store

**User-mode&#x20;**`ldelf`

ELF Parsing · Relocation · Linking

User TA

复杂加载逻辑运行在受限用户态，内核通过受控接口提供映射能力。

第二种设计最重要的优势是 **Privilege Separation（权限分离）**。

ELF 是一个相当复杂的二进制格式。即使只支持受限子集，也涉及整数运算、边界检查、偏移计算、符号表、动态依赖和重定位。

将这些复杂处理尽量放在用户态，可以减少直接运行于高权限内核中的解析逻辑。

但必须注意：

**用户态 Loader 并不意味着 Kernel 可以完全信任它。**

Core 仍然负责真正的内存资源管理、权限控制、可信镜像获取和执行上下文管理。`ldelf` 只能通过受到限制的内核接口请求这些操作。

这正是本章反复强调的第一项安全不变量：

\\[ \boxed{\text{Loader 的请求权限不能超过目标安全上下文被授权的能力}} \\]

### **27.1.3&#x20;**`ldelf`**&#x20;不是普通 TA，也不是 Linux 动态链接器**

`ldelf` 与 User TA 一样使用受限用户态执行环境，但它承担系统内部 Loader 职责，使用专门的 Kernel 接口。

它和普通 TA 的关键区别如下：

| 维度          | `ldelf`                    | 普通 User TA                         |
| ----------- | -------------------------- | ---------------------------------- |
| 主要职责        | 装载、重定位、动态链接、诊断             | 提供安全业务服务                           |
| 代码来源        | 随 OP-TEE Core 构建的内部 Loader | 可信 TA Store 中的 TA 镜像               |
| 执行权限        | 受限用户态                      | 受限用户态                              |
| 主要接口        | Loader 专用 Syscall          | GP TEE Internal Core API           |
| 地址空间关系      | 在目标用户态上下文中工作               | 在已建立的用户态上下文中运行                     |
| 生命周期        | 初次加载后仍可用于运行时链接及诊断          | 根据 TA Flags、Session、Context 生命周期管理 |
| 是否拥有任意页表修改权 | 否                          | 否                                  |

上游文档明确指出：TA 初次装载完成后，`ldelf` 仍然保留，以支持 `dlopen()` 等操作，也用于 TA 异常后的内存映射与调用栈诊断。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这会带来一个非常重要的结论：

`ldelf`**&#x20;不只是 Boot-time Loader，而是 TA Runtime Architecture 的一部分。**

## **27.2 从 OpenSession 开始：**`ldelf`**&#x20;的完整执行位置**

先把一次 TA 加载放到整个 OP-TEE 运行链中。

正常情况下，客户端并不会直接调用 `ldelf`，它请求的是一个 TA Session。

User TA 首次加载与执行路径

1\. Normal World

TEEC_OpenSession()

2\. OP-TEE Core

Session Manager / TA Context 创建

3\. Kernel Loader

ldelf_load_ldelf()

4\. User-mode Loader

ldelf() → ta_elf_load_main()

5\. Trusted Storage

获取并验证 TA Binary

6\. ELF Loader

PT_LOAD → VM Mapping → Dependencies

7\. Dynamic Linker

Relocations → Final Permissions

8\. Kernel Handoff

返回 TA Entry、Stack、Load Address

9\. TA Runtime

User TA Startup → TA_CreateEntryPoint()

简化的逻辑调用链。Trusted Storage 访问实际上由 ldelf 发起、Kernel 处理，并可能涉及 REE RPC；TA 初始化函数与 OpenSession Entry Point 并非同一阶段。

### **27.2.1&#x20;**`ldelf`**&#x20;的两个主要执行环境**

这里最容易产生误解的是：

**Kernel 调用&#x20;**`ldelf`**，不是普通的 C Function Call。**

它首先准备一个可以运行 `ldelf` 的用户态执行环境，然后进入该环境。

从源码看，可以分成两部分。

**第一部分：Kernel 装载&#x20;**`ldelf`**&#x20;自身。**

源码：

[core/kernel/ldelf_loader.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/ldelf_loader.c?utm_source=chatgpt.com)

核心函数：

```
ldelf_load_ldelf(struct user_mode_ctx *uctx)
```

该函数负责建立 Loader 所需的基本映射，包括代码、数据、栈以及用于受控内存访问的 Bounce Buffer，并设置执行入口。

它不是在解析目标 TA 的 ELF，而是在准备 **Loader 自己运行所需的基础设施**。

**第二部分：进入&#x20;**`ldelf`**，由它负责解析目标 TA。**

核心函数：

```
ldelf_init_with_ldelf(struct ts_session *sess,
                      struct user_mode_ctx *uctx)
```

这里会临时安装 Loader 专用的 Syscall Handler：

```
sess->handle_scall = scall_handle_ldelf;
```

随后使用 `thread_enter_user_mode()` 进入 `ldelf`。

执行完成后，Kernel 恢复原来的 Syscall Handler，并处理返回的初始化结果。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这就引出了一个重要的架构问题：

为什么要切换 Syscall Handler？

因为 **Loader 所能请求的内核服务，与普通 TA 所能请求的服务，并不是同一套接口**。

普通 TA 不应仅凭构造相同的 Syscall Number，就获得打开 TA Binary、建立任意映射或修改装载权限的能力。

因此，这种分离不仅是代码组织问题，也是权限控制机制的一部分。

### **27.2.2&#x20;**`ldelf_load_ldelf()`**&#x20;源码分析**

把它抽象成下面这段伪代码：

```
// Teaching pseudocode: not a verbatim OP-TEE implementation.

load_ldelf(uctx)
{
    allocate_kernel_bounce_buffer(uctx);

    map_loader_stack(uctx);

    code = map_loader_code_pages(uctx);
    data = map_loader_data_pages(uctx);

    copy_embedded_loader_image(code, data);

    set_code_permissions(code, READ | EXECUTE);

    uctx->entry = code + loader_entry_offset;
}
```

其中有三个关键细节。

**第一，**`ldelf`**&#x20;来自 OP-TEE 构建产物。**

Kernel 已经具有其代码和数据的打包映像。这与从 Linux Filesystem 中获取一个 User TA 的信任路径不同。

**第二，**`ldelf`**&#x20;的代码与数据权限不同。**

在实际实现中，代码页先以 Kernel 可以初始化的方式映射，拷贝完成之后再通过 `vm_set_prot()` 设置为用户态可执行。数据页则需要读写权限。

这避免了将 Loader 的代码长期保持为用户态可写、可执行。

**第三，Loader 需要独立的栈。**

Loader 正在为 TA 建立环境，而此时 TA 自己的 Stack 可能尚不存在。

因此不能要求 `ldelf` 使用目标 TA 的最终运行栈。

上游 4.11.0 的 `ldelf_load_ldelf()` 正是依次处理 Bounce Buffer、Loader Stack、Code、Data 和 Code Protection。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **27.2.3&#x20;**`ldelf_init_with_ldelf()`**&#x20;中的 Context Transition**

下一步，我们深入最重要的入口转换：

```
Kernel Mode
    |
    | prepare ldelf_arg
    | install ldelf syscall dispatcher
    |
    v
thread_enter_user_mode()
    |
    | User PC = ldelf entry
    | User SP = ldelf stack
    | User address space = target context
    |
    v
ldelf()
    |
    | read ELF
    | map segments
    | relocate
    | finalize
    |
    v
sys_return_cleanup()
    |
    v
Kernel Mode
    |
    | restore syscall dispatcher
    | validate returned metadata
    |
    v
TA Execution Preparation Complete
```

注意：这里通常仍然是同一个承担此次请求的 OP-TEE Trusted Thread 在执行，并不是内核创建了一个 Linux 风格的新调度线程。

真正发生的是 **Kernel → User-mode Loader → Kernel** 的特权与执行上下文转换。

### **27.2.4 Loader 的返回结果不可以无条件信任**

`ldelf` 完成加载之后，会通过 `struct ldelf_arg` 向 Kernel 返回重要信息，例如：

- TA 是 32-bit 还是 64-bit。
- TA 的 Entry Address。
- Load Address。
- User Stack Pointer。
- TA Flags。
- Loader 的调试和 Dynamic Linking Entry。

特别值得注意的是，`ldelf_init_with_ldelf()` 在收到返回结果之后还会检查 TA Flags。

源码甚至明确说明：虽然这些 Flags 已由用户态 ELF Loader 检查，但由于 Loader 运行于用户态，Kernel 不能完全信任它。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这非常具有研究价值。

因为它说明 OP-TEE 不是简单地把 Loader 当成一个完全可信的 Kernel Extension，而是仍然在关键接口处建立验证。

不过，这不代表所有返回结果都可以独立重新验证。分析安全性时必须逐字段检查：哪些数据被 Kernel 验证，哪些受到 VM 机制约束，哪些由其他前提保证。

## **27.3 深入&#x20;**`ldelf/main.c`**：从一段真实源码理解 Loader 的工作流程**

源码入口：

[ldelf/main.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/ldelf/main.c?utm_source=chatgpt.com)

核心函数是：

```
void ldelf(struct ldelf_arg *arg);
```

我们把 4.11.0 的实际执行顺序整理成下面的教学伪代码。

```
void ldelf(struct ldelf_arg *arg)
{
    initialize_loader_runtime();
    initialize_loader_heap();

    ta_elf_load_main(...);

    for_each_discovered_elf_dependency(...)
        ta_elf_load_dependency(...);

    for_each_loaded_elf(...)
        ta_elf_relocate(...);

    for_each_loaded_elf(...)
        ta_elf_finalize_mappings(...);

    ta_elf_finalize_load_main(...);

    prepare_diagnostics_and_dynamic_linking_entries();

    return_to_kernel();
}
```

这里非常值得注意的是它的几个阶段。

### **阶段一：Loader 自己的 Runtime 初始化**

进入 `ldelf()` 后，首先需要初始化自身运行环境，包括供 Loader 使用的内存池等资源。

在 4.11.0 中，可以看到 `sys_map_zi()` 和 `malloc_add_pool()` 配合建立用户态 Loader Heap。

这一步与真正加载 TA 的 `.bss` 或 Heap 不同。

**Loader 先要让自己能够动态分配内存，才有能力解析复杂的 ELF 元数据。**

### **阶段二：加载 Main TA ELF**

通过：

```
ta_elf_load_main(...)
```

取得主 ELF 并执行必要的格式解析、映射与依赖发现。

它不仅需要知道主程序有哪些可加载 Segment，还需要发现这个主程序是否依赖其他 ELF 对象。

### **阶段三：加载所有依赖库**

随后通过：

```
ta_elf_load_dependency(...)
```

处理已发现的依赖。

这里不是简单地假设依赖列表只有一层。

假设：

```
TA-A
 ├── Library-B
 │    └── Library-D
 └── Library-C
      └── Library-D
```

Loader 必须解决两个问题：

- **Transitive Dependencies：** B 依赖 D，必须继续发现 D。
- **Duplicate Dependencies：** B 和 C 都依赖 D，不能错误地创建互不一致的重复实例。

因此，Loader 需要管理一个 ELF Object 集合，而不是简单地依次复制若干文件。

### **阶段四：执行所有 ELF 的 Relocation**

关键函数：

```
ta_elf_relocate(elf);
```

顺序上，先完成所需 ELF 对象的装载，再对每个对象执行重定位。

这样能够在处理跨 ELF 符号时访问依赖对象的信息。

这也与普通的“先把一个 ELF 复制进去就直接执行”有本质区别。

### **阶段五：Finalize Mappings**

```
ta_elf_finalize_mappings(elf);
```

装载和重定位阶段可能需要对某些内存区域进行初始化或修改。

但是，进入正常运行阶段之前，需要将内存权限收敛到最终状态。

例如：

- 代码段应该具备所需的执行权限，而非写权限。
- 只读数据不应保留不必要的写权限。
- Writable Data 仍然需要允许正常写入。
- 重定位完成后，不应再让普通运行时随意改写受保护元数据。

其中的精确权限转换取决于 ELF 布局及具体实现，不能简单假设每个 Segment 都经历相同转换。

### **阶段六：返回 Main TA 运行信息**

通过：

```
ta_elf_finalize_load_main(...)
```

得到最终入口地址、加载基址等信息。

这些信息之后用于 Kernel 进入 TA 的正常用户态执行路径。

上面整个阶段顺序可以直接在 4.11.0 的 `ldelf()` 中看到。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **这里最重要的设计思想**

把这个 Loader 看作一个状态机：

Loader Runtime Ready

Main ELF Parsed

Dependencies Resolved

ELF Objects Mapped

Relocations Applied

Final Protection Established

Ready for TA Execution

为什么我们要从状态机的角度理解？

因为在任何一个阶段发生错误，都可能产生不完整的内存状态。

例如：

- 主 TA 映射成功，但 Library 加载失败。
- Library 已加载，但 Symbol Resolution 失败。
- Relocation 修改了一部分数据，但后续 Relocation 失败。
- 一部分 Segment 已改成最终权限，而另一部分尚未完成。

这意味着 Loader 的异常清理不能只针对“打开的文件句柄”，还必须考虑 **用户态上下文已经建立的所有映射和资源**。

这会在 27.9 中深入讨论。

## **27.4 ELF Loading 的本质：从文件布局转换成虚拟内存布局**

在这一节，我们要彻底区分两个概念：

**ELF File Layout** 与 **Runtime Virtual Memory Layout**。

### **27.4.1 ELF Header、Program Header 和 Section Header**

一个典型的 ELF 文件可抽象为：

```
ELF File
 |
 +-- ELF Header
 |     e_ident
 |     e_type
 |     e_machine
 |     e_entry
 |     e_phoff
 |     e_shoff
 |
 +-- Program Header Table
 |     PT_LOAD
 |     PT_LOAD
 |     PT_DYNAMIC
 |     PT_TLS (if present)
 |
 +-- Segments / Section Data
 |     .text
 |     .rodata
 |     .data
 |     .dynamic
 |     .dynsym
 |     .rela.dyn
 |
 +-- Other ELF Metadata
```

其中：

- ELF Header 描述二进制的基本格式。
- Program Header 描述如何将程序内容装载进虚拟地址空间。
- Section Header 描述链接、符号和其他 Section 信息。

在 Linux/ELF 学习中经常会提到：“Runtime Loader 主要依赖 Program Header，而不是 Section Header。”

这句话作为一般原则没错，但对于研究具体实现，不能进一步推断 OP-TEE `ldelf` 完全不使用 Section Header。

实际上，上游 `ldelf/ta_elf.c` 中还会利用 Section Header 查找动态符号表和 GNU Hash 等信息。因此，**某个 ELF 元数据是否可以被删除，必须以该版本 Loader 的实现为准**。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **27.4.2&#x20;**`PT_LOAD`**&#x20;才是可加载映像的基础**

一个 `PT_LOAD` Segment 的核心字段：

| ELF 字段     | 作用                   |
| ---------- | -------------------- |
| `p_offset` | Segment 在 ELF 文件中的偏移 |
| `p_vaddr`  | Segment 预期的虚拟地址      |
| `p_filesz` | 需要从文件提供的字节数          |
| `p_memsz`  | Runtime 中需要占用的内存大小   |
| `p_flags`  | 读、写、执行权限             |
| `p_align`  | 地址与文件偏移的对齐约束         |

最重要的约束之一是：

\\[ p\\\_filesz \le p\\\_memsz \\]

为什么？

因为 Runtime 可以拥有比文件更多的内存，例如 `.bss`。

但是，如果文件提供的数据尺寸大于 Runtime Memory Size，就可能造成写入越界。

### **27.4.3 用真实数字理解&#x20;**`filesz`**&#x20;和&#x20;**`memsz`

假设有一个 Segment：

```
p_offset = 0x3000
p_vaddr  = 0x5000
p_filesz = 0x1800
p_memsz  = 0x2800
p_flags  = RW-
```

加载后，假定它的实际 Runtime VA 从 `0x70005000` 开始。

则：

Segment Runtime Layout（示意）

File-backed initialized data

0x1800

0x70005000 – 0x700067FF

Zero-initialized memory

0x1000

0x70006800 – 0x700077FF

示例只说明 ELF 有效字节区间。实际 VM 映射还需要按页对齐，并处理与相邻 Segment 的关系。

对应的逻辑为：

```
// Simplified ELF load semantics

copy(file + p_offset,
     runtime_va,
     p_filesz);

memset(runtime_va + p_filesz,
       0,
       p_memsz - p_filesz);
```

这是语义上的伪代码；实际 OP-TEE 可以使用映射、复制和零初始化内存的不同组合，并非每个 Segment 都执行两次直接内存操作。

### **27.4.4 为什么&#x20;**`p_vaddr`**&#x20;不能简单作为最终地址？**

因为 ELF 可能被编译为 `ET_DYN`，即位置无关的可装载映像。

最终地址通常要考虑 Load Bias：

\\[ VA\_{\text{runtime}} = B + p\\\_vaddr \\]

这里的 \\(B\\) 就是 Loader 选定的基址偏移。

在 OP-TEE 的 ELF 实现中，对应的概念是 `elf->load_addr`。

例如：

```
ELF p_vaddr      = 0x00005000
elf->load_addr   = 0x70000000

Final Runtime VA = 0x70005000
```

这里要特别理解：

`p_vaddr` 不是物理地址。

`elf->load_addr` 也不是 Secure DRAM 的物理 Base。

它们都参与构造程序的用户态虚拟地址布局。

真正的物理页分配、Memory Object 和 Page Table 建立由 Core Memory Subsystem 管理。

## **27.5&#x20;**`ta_elf.c`**：从 ELF Metadata 到 Segment Mapping**

主要源码：

[ldelf/ta_elf.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/ldelf/ta_elf.c?utm_source=chatgpt.com)

这是本章最需要精读的源码文件。

### **27.5.1 首先解析和验证 ELF Header**

4.11.0 的 `init_elf()` 会通过 `sys_open_ta_bin()` 获取镜像句柄，映射初始内容，然后验证 ELF Header 并处理 Program Header Table。

这其中的检查不仅是 Magic Number。

还必须验证：

- ELF Class 是否正确。
- Endianness 是否支持。
- ELF Type 是否符合 Loader 预期。
- Machine Architecture 是否匹配。
- Header Size 和 Entry Size 是否一致。
- Program Header Table 范围是否溢出。
- Header 指向的内存是否属于有效映射。
- Segment Size、Offset、Alignment 是否合法。

尤其对 RISC-V 来说，4.11.0 的 RV64 ELF 检查路径要求 `ELFCLASS64`、Little Endian、`ET_DYN` 和 `EM_RISCV` 等条件。

这说明：**即使某个 ELF 从规范上看是合法的 RISC-V ELF，也不一定属于 OP-TEE Loader 支持的 ELF 子集。**&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **27.5.2 为什么 ELF 必须进行严格的整数溢出检查？**

例如：

```
// Vulnerable pattern — teaching example

size_t table_size = e_phnum * e_phentsize;
size_t table_end  = e_phoff + table_size;
```

如果乘法或加法发生整数溢出，`table_end` 可能变得很小。

随后一个看似正确的边界检查就可能被绕过。

因此，安全的代码需要在计算时明确检查溢出。

4.11.0 的 `init_elf()` 使用类似 `MUL_OVERFLOW()` 和 `ADD_OVERFLOW()` 的机制检查 Program Header 范围。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



但更深层的问题是：仅检查 `table_end` 是否小于 ELF File Size，还不足以证明整个加载过程安全。

因为 Loader 还需要考虑：

- 虚拟地址和长度相加是否溢出。
- 多个 Segment 是否非法重叠。
- `PT_DYNAMIC` 是否确实处于已加载区域。
- Symbol Table 是否引用非法位置。
- Relocation Target 是否位于允许修改的映射中。

### **27.5.3 解析 Program Header**

之后 Loader 遍历 Program Header，分别处理：

- `PT_LOAD`：创建或记录可加载 Segment。
- `PT_DYNAMIC`：获取动态链接元数据。
- `PT_TLS`：记录线程局部存储相关信息。
- Architecture-specific Metadata：例如 Arm Exception Unwind 信息。
- 安全扩展元数据：例如特定配置下的 GNU Property。

实际实现还需要检查这些记录与已加载 Segment 的合法关系。

值得特别留意的是，4.11.0 的代码对某些 Metadata 引用范围明确检查其是否被一个有效的 `PT_LOAD` Segment 覆盖，而不是只看地址是否处于 ELF 最小地址和最大地址之间。

原因是两个 `PT_LOAD` 之间可能存在未映射空洞。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **27.5.4 Segment Mapping 并不只是&#x20;**`memcpy()`

一个可加载 Segment 最终需要完成：

```
ELF Metadata
    |
    v
Validate Segment
    |
    v
Determine Runtime VA
    |
    v
Request Kernel Mapping
    |
    +-- File-backed Mapping
    |
    +-- Zero-initialized Mapping
    |
    v
Populate Segment Contents
    |
    v
Apply Relocations
    |
    v
Establish Final Permissions
```

在 `ta_elf.c` 中，Loader 会根据 Segment 属性选择相应机制：

- 使用 `sys_map_ta_bin()` 映射镜像内容。
- 使用 `sys_map_zi()` 创建 Zero-initialized Memory。
- 使用 `sys_copy_from_ta_bin()` 填充需要复制的内容。
- 根据情况进行 Remap 与页对齐修正。

具体选择还涉及 Writable Segment、只读可共享 Segment、重叠页和 Legacy ELF 布局。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



为什么要设计这么复杂？

因为 `ldelf` 不只是要让程序能运行，还希望在保持安全性的情况下尽可能减少内存浪费，并支持受控的只读页共享。

例如两个 TA 使用相同的只读 Library Code 时，理论上可以复用底层只读文件对象；但 Writable Data 则不能随意跨 TA 共享。

这里要区分三个概念：

- **Binary File Cache：** 缓存镜像文件内容。
- **Physical Page Sharing：** 多个映射引用相同物理内容。
- **TA State Sharing：** 多个 TA 共享可变运行时状态。

前两个可以在合适约束下优化；第三个则必须遵守 TA 隔离模型，不能作为理所当然的优化。

## **27.6 深入 Loader Syscall：为什么它能够请求 Mapping，却不能直接修改 Page Table？**

这部分是最值得从 Kernel Architecture 角度理解的内容。

`ldelf` 运行在用户态，它无法直接修改 Core Page Table。

但为了加载 TA，它又必须完成以下工作：

- 创建新的 VA Region。
- 请求映射 TA Binary。
- 创建零初始化内存。
- 调整 Mapping Permission。
- 取消映射。
- 获得用于 ASLR 的随机数。

这就形成了一套专门的 Loader Syscall ABI。

### **27.6.1 User-side Wrapper**

源码：

[ldelf/sys.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/ldelf/sys.c?utm_source=chatgpt.com)

代表性接口：

```
sys_open_ta_bin(...)
sys_map_ta_bin(...)
sys_copy_from_ta_bin(...)
sys_map_zi(...)
sys_set_prot(...)
sys_remap(...)
sys_unmap(...)
sys_gen_random_num(...)
```

这些接口把 Loader 对系统资源的需求交给 Kernel。

### **27.6.2 Kernel-side 实现**

源码：

[core/kernel/ldelf_syscalls.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/ldelf_syscalls.c?utm_source=chatgpt.com)

对应的实现包括：

```
ldelf_syscall_open_bin(...)
ldelf_syscall_map_bin(...)
ldelf_syscall_map_zi(...)
ldelf_syscall_copy_from_bin(...)
```

其实现最终会使用 `vm_map()`、`vm_map_pad()`、`vm_set_prot()`、Memory Object、File Object 等内核基础设施。

这说明 `ldelf` 与普通的 ELF Loader 有一个非常重要的区别：

**它负责决定映射布局，但真正的内存权限由 Core 执行和约束。**

### **27.6.3 研究&#x20;**`ldelf_syscall_map_bin()`

这个函数特别适合进行 Staff 级别源码分析。

它不仅完成映射，还会：

1. 获取当前 Session 对应的 User Mode Context。
2. 根据 Session 的 Handle Database 查找 Binary Handle。
3. 验证 Mapping Flags。
4. 拒绝不支持的组合，例如同时要求 Writable 和 Executable。
5. 检查文件 Offset 和 Mapping Size。
6. 查找可复用的 File Slice。
7. 获取或创建 Memory Object。
8. 调用 VM Framework 完成实际映射。
9. 在需要时填充 Binary 内容。
10. 建立最终所需的访问权限。
11. 出错时释放映射、锁以及其他临时资源。

在上游 4.11.0 中，明确存在 Writable + Executable 的 Flag 拒绝逻辑，且只读 File Slice 可经过 `mobj_with_fobj_alloc()` 和 `vm_map_pad()` 进入目标上下文。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **27.6.4 一个很有价值的死锁细节**

在 `ldelf_syscall_map_bin()` 中，有一段值得专门研究的逻辑。

当尝试获取 File Lock 失败时，代码在真正阻塞等待该锁之前，会暂时切换 VM Context，使相关 Page Table 可以参与回收，然后在获取锁之后恢复原来的 Context。

这是为了避免这样一种情况：

```
Thread A:
    holds File Lock
    |
    needs additional Page Table Memory
    |
    waits for reclaim

Thread B:
    holds potentially reclaimable Page Tables
    |
    waits for File Lock
```

如果 Page Table Reclaim 需要回收 Thread B 正在占用的资源，而 B 又在等待 A 持有的锁，就可能形成循环等待。

所以源码中不只是：

```
lock(file)
map(memory)
unlock(file)
```

而是需要把 File Lock 与 VM Resource Reclaim 的依赖关系考虑进去。

这是典型的跨模块死锁风险：**一个看似局限于 ELF Loading 的修改，实际上可能影响 Memory Manager 的 Reclaim 行为。**&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



以后如果优化 Loader 的锁范围、缓存策略或映射过程，必须重新分析这一点。

## **27.7 Dynamic Linking：Relocation、GOT、PLT 与 Symbol Resolution**

这是 ELF Loader 中最核心的技术部分。

首先建立一个基本认识：

**将 ELF 的各个 Segment 映射到正确地址，并不代表程序已经能够正确执行。**

因为编译和链接时，程序不一定知道最终被加载到哪个虚拟地址，也可能不知道某个外部函数最终位于哪个 Library。

这正是 Relocation 和 Dynamic Linking 要解决的问题。

### **27.7.1 为什么需要 Relocation？**

考虑：

```
static int value = 100;

static int *value_ptr = &value;

int get_value(void)
{
    return *value_ptr;
}
```

如果 ELF 在构建时假定 `value` 位于某个地址，但运行时被加载到其他地址，那么 `value_ptr` 需要指向新的 Runtime Address。

位置无关代码可以使用 PC-relative Addressing、GOT 等机制减少重定位需求，但这并不意味着所有数据和动态符号引用都无需重定位。

我们可以把常见的 Runtime Relocation 抽象成：

\\[ \begin{aligned} B &= \text{Load Bias}\\\ S &= \text{Resolved Symbol Address}\\\ A &= \text{Relocation Addend}\\\ P &= \text{Relocation Target Location} \end{aligned} \\]

对于典型的 Relative Relocation：

\\[ \boxed{\*P=B+A} \\]

对于某些需要符号解析的 Absolute Relocation：

\\[ \boxed{\*P=S+A} \\]

具体公式必须以对应架构 ABI 的 Relocation Type 为准。

### **27.7.2 用数字理解 Relative Relocation**

假定一个 RV64 ELF 有以下信息：

```
ELF Load Bias     = 0x70000000
Relocation Offset = 0x00005000
Relocation Addend = 0x00001200
Type              = R_RISCV_RELATIVE
```

Loader 需要在以下位置写入：

\\[ P=0x70000000+0x5000=0x70005000 \\]

写入的数值为：

\\[ B+A=0x70000000+0x1200=0x70001200 \\]

因此：

```
Memory[0x70005000] = 0x70001200
```

这就是一个典型的相对重定位。

它与使用 GDB 调试时看到的实际地址变化直接相关。

特别提醒：这里的 `R_RISCV_RELATIVE` 是 RISC-V ELF psABI 中的重定位类型。该示例说明它的语义，并不意味着 OP-TEE `ldelf` 支持所有 RISC-V Relocation Types。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **27.7.3 REL 与 RELA 有什么区别？**

这是理解不同架构动态链接机制的基本知识。

| 项目        | REL                 | RELA                   |
| --------- | ------------------- | ---------------------- |
| Addend 来源 | 通常来自需要被修改的位置        | 显式存储在 Relocation Entry |
| ELF 类型    | `Elf*_Rel`          | `Elf*_Rela`            |
| 常见元数据     | `r_offset`、`r_info` | 另有 `r_addend`          |
| Loader 处理 | 需要读取原位置的隐式 Addend   | 可以直接读取显式 Addend        |

对于一个使用 RELA 的 Relocation：

```
// Conceptual pseudocode

P = load_bias + rela.r_offset;
A = rela.r_addend;

if (type == RELATIVE)
    write_word(P, load_bias + A);
```

真实实现还必须检查：

- `P` 是否是允许访问的有效地址。
- 写入宽度是否超出 Segment。
- `r_offset + load_bias` 是否溢出。
- 当前 Relocation Type 是否受支持。
- 重定位结果是否可表示。
- 是否试图改写非法的内存区域。

这些检查比简单地计算地址更重要。

### **27.7.4 GOT 和 PLT 分别解决什么问题？**

假设 TA 使用一个共享库提供的函数：

```
extern int crypto_service(int);

int process(int x)
{
    return crypto_service(x);
}
```

如果调用目标位于另一个 ELF Object 中，调用方可能无法在构建时确定目标函数的 Runtime Address。

常见的 ELF 动态链接机制会通过 GOT、PLT 和相关 Relocation 来解决。

Dynamic Symbol Binding — 概念模型

**TA-A: process()**

**PLT / GOT**

Indirect Reference / Resolved Address

**Library-B: crypto_service()**

通用 ELF 链接示意。实际 OP-TEE 的动态绑定和重定位方式取决于支持的 ABI 与 Relocation Types；不能直接假设具有完整 glibc 风格的 Lazy Binding。

它们的区别：

- **GOT（Global Offset Table）**：保存可用于间接访问的地址或数据。
- **PLT（Procedure Linkage Table）**：在支持该机制的 ABI 中提供外部函数调用的跳转入口。
- **Relocation**：负责根据实际装载布局与符号解析结果修正相关位置。

需要注意，编译器和链接器可能直接使用 GOT 或其他 PC-relative 机制，不一定所有外部函数调用都经过传统 PLT 路径。

### **27.7.5 Symbol Resolution 为什么不仅是查找一个字符串？**

假定存在三个 ELF Object：

```
TA-A
 |
 +-- Library-B
 |     exports crypto_service()
 |
 +-- Library-C
       exports crypto_service()
```

现在 TA-A 引用了 `crypto_service()`。

Loader 必须知道：

- 按什么顺序搜索各个 ELF Object？
- 哪个 Symbol 有资格被导出？
- `STB_GLOBAL` 和 `STB_WEAK` 如何处理？
- `STV_HIDDEN` 是否影响可见性？
- 符号类型和架构 ABI 是否匹配？
- 如果一个 Library 已加载，是否应当复用？
- 重复或循环依赖如何处理？
- 符号找不到时是加载失败，还是允许特定的 Weak Symbol 行为？

所以动态链接器需要处理的是 **Symbol Namespace 和 Resolution Policy**，不是仅仅调用 `strcmp()`。

对于 OP-TEE，研究时需要重点关注 `ta_elf.c` 中的 Dynamic Symbol Table、String Table、Hash Table 和 Object Queue。

### **27.7.6 共享库是否会破坏 TA 隔离？**

这是很有价值的问题。

假设两个 User TA 都依赖同一个共享库：

```
TA-A -----\
           +---- libcrypto_example
TA-B -----/
```

从内存优化角度看，可以考虑共享：

- Library Code。
- Read-only Data。
- 经过验证且内容一致的只读镜像页。

但是不能仅仅因为两个 TA 使用相同的 Library，就自动共享该 Library 的 Writable Global State。

否则：

```
// Library global variable
static uint8_t secret_buffer[256];
```

如果 TA-A 和 TA-B 的 `secret_buffer` 指向同一块可写物理内存，就会破坏 TA 间隔离。

因此必须区分：

\\[ \text{Shareable Code} \ne \text{Shareable Mutable State} \\]

它也解释了为什么 Core 的 Binary Mapping 对可共享只读内容和 Writable 内容采用不同的策略。

## **27.8 ASLR：为什么 Loader 不应该让 TA 总是加载到固定地址？**

OP-TEE 4.11.0 的 TA ASLR 功能由 `ldelf/ta_elf.c` 中的通用 Loader 实现。

配置主要包括：

```
CFG_TA_ASLR=y
CFG_TA_ASLR_MIN_OFFSET_PAGES=...
CFG_TA_ASLR_MAX_OFFSET_PAGES=...
```

配置范围取决于平台和构建配置。

### **27.8.1&#x20;**`get_pad_begin()`**&#x20;的设计**

Loader 会调用：

```
get_pad_begin()
```

取得随机化的起始 Padding，然后在首次确定 ELF Load Address 时使用该 Padding。

一旦 `elf->load_addr` 被选定，后续 Segment、Relocation 和 Entry Point 必须使用同一个 Load Bias。

例如：

同一个 ELF 在不同装载实例中的布局

Instance A

Base: 0x70000000

.text

.rodata

.data

.bss

Instance B

Base: 0x74000000

.text

.rodata

.data

.bss

基址仅用于演示随机化原理；实际装载地址由 OP-TEE 的 VM 和 ASLR 策略选择。

### **27.8.2 ASLR 不等于内存隔离**

这两者解决的问题完全不同。

**Memory Isolation：** 即使攻击者知道某个地址，也不应该获得越权访问能力。

**ASLR：** 通过降低地址布局可预测性，提高利用特定内存漏洞的难度。

因此：

\\[ \text{ASLR} \not\Rightarrow \text{Memory Isolation} \\]

ASLR 不能代替 User/Kernel Permission、Page Table Validation 或 MOBJ Ownership。

### **27.8.3 4.11.0 中一个特别值得讨论的取舍**

当前实现中，如果带有 ASLR Padding 的映射因为 `TEE_ERROR_OUT_OF_MEMORY` 失败，Loader 可以尝试在不使用该 Padding 的情况下重新装载。

这意味着：

**可用性优先于保持当前 ELF 对象的随机化。**

这个行为在官方 4.11.0 ASLR 文档中有明确说明。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



从 Staff Engineer 的角度，值得进一步思考：

- 如果系统需要更严格的安全等级，是否应该允许禁用这种降级？
- 如果 ASLR 失败发生频率很高，是否暴露了地址空间碎片化问题？
- 攻击者能否通过反复触发内存压力，提高获得可预测布局的概率？
- 应该监控 ASLR Fallback Rate，还是仅记录普通的 OOM？
- 如果修改策略为 Fail Closed，会对启动可靠性造成多大影响？

这类问题比背诵 `get_pad_begin()` 的参数有价值得多。

## **27.9 动态库加载、**`dlopen()`**&#x20;与&#x20;**`ldelf`**&#x20;的运行时生命期**

很多人第一次研究 `ldelf` 时，会认为 TA 加载完成后，Loader 就完全退出且不再发挥作用。

实际上不是这样。

在 `ldelf/main.c` 中，除了初始化主 ELF 之外，还存在：

```
dl_entry(...)
```

其分发逻辑涉及：

```
dlopen_entry(...)
dlsym_entry(...)
```

加载结束时，`ldelf` 会把相应的入口地址返回 Core。

这使得已运行的 User TA 仍然可以在支持的 API 与配置下请求动态链接服务。

### **27.9.1 为什么动态加载比首次加载更复杂？**

初始加载时，TA 还没有进入正常业务执行。

此时 Loader 可以建立全部必要映射，然后统一完成重定位。

但是在 Runtime `dlopen()` 场景中：

```
TA is running
    |
    v
Request dlopen()
    |
    v
Enter ldelf
    |
    v
Load additional ELF
    |
    v
Map / Relocate / Resolve
    |
    v
Return library handle
    |
    v
Resume TA
```

此时 TA 可能已经拥有：

- 已建立的 Session。
- Heap Allocations。
- Persistent State。
- 已加载的其他 Library。
- 指向现有代码和数据的 Function Pointer。
- 可能存在的嵌套调用。

所以动态加载必须考虑现有运行状态的正确性。

### **27.9.2 如果&#x20;**`dlopen()`**&#x20;加载失败，应如何处理？**

假设 Library-C 依赖 Library-D，而 D 的加载失败。

此时可能已经完成：

```
Library-C:
  ELF validated
  code mapped
  data mapped
  symbols partially processed

Library-D:
  open failed
```

正确处理不能只是返回 `NULL`。

还需要考虑：

- Library-C 的部分映射是否应保留。
- 哪些 Binary Handle 需要关闭。
- 新增对象是否进入了全局 ELF Object List。
- 已存在 Library 的 Reference 是否发生变化。
- 是否有部分 Relocation 已经修改 Memory。
- Loader 内部是否残留指向已释放对象的指针。
- 能否安全地重新尝试同一次加载请求。

这里不能直接假定 OP-TEE 支持所有 POSIX `dlclose()` 语义。应该依据 `libdl` 与当前 `ldelf` 实现核实支持的操作和对象生命周期。

### **27.9.3 Runtime Loader 的一个本质限制**

动态加载不是一项纯粹的内存功能。

它同时修改：

\\[ \text{Address Space} + \text{Executable Code Set} + \text{Symbol Namespace} \\]

因此它影响的是整个 TA 的运行环境。

例如，已运行的 TA 可能持有某个 Library Function 的指针。如果允许错误地 Unload 这个 Library，随后继续调用这个 Function Pointer，就可能造成 Code Use-After-Free。

所以 Library 生命周期的设计必须与 Symbol Reference、执行栈和资源管理相协调。

这也是为什么动态链接器比表面上的 ELF Parser 更复杂。

## **27.10 Security Review：如何把 ELF Loader 当作一个攻击面来研究？**

即使 TA Binary 经过签名验证，也不意味着 ELF Parser 可以放松检查。

签名证明的是内容与被信任的签名授权之间存在有效关系，而不是证明二进制格式绝对安全。

例如，一个经合法密钥签名的 TA，也可能由存在 Bug 的构建工具生成异常 ELF；此外，密钥管理失误、错误授权的签名者或其他供应链问题，都可能使恶意内容进入受信任加载流程。

### **27.10.1 需要重点保护的安全边界**

| 安全边界                         | 主要风险                |
| ---------------------------- | ------------------- |
| TA Store → Core              | 非法镜像、身份不一致、版本降级     |
| Core → `ldelf`               | 错误的可信镜像内容交付         |
| ELF Parser → VM              | 地址计算溢出、越界映射         |
| ELF Metadata → Relocation    | 越界写入、错误符号地址         |
| `ldelf` → Kernel Syscall     | 未授权映射、权限提升          |
| `ldelf` → TA Runtime         | 错误 PC/SP、非法执行权限     |
| Dynamic Linker → Existing TA | Library 状态污染、失败清理错误 |

### **27.10.2 实际源码中的一个重要防御：验证 Segment 覆盖关系**

假设 ELF 有以下布局：

```
PT_LOAD #1:
    0x0000 - 0x3000

Unmapped Gap:
    0x3000 - 0x5000

PT_LOAD #2:
    0x5000 - 0x8000
```

现在一个恶意 `PT_DYNAMIC`：

```
p_vaddr = 0x4000
p_memsz = 0x100
```

如果 Loader 只检查：

```
// Incorrect security check

if (addr >= elf_start && addr + size <= elf_end)
    accept();
```

就会错误地接受这个地址。

因为 `0x4000` 虽然处于整体 ELF 的最小/最大地址范围内，却位于未映射空洞。

4.11.0 的实现已经包含 `range_is_in_segment()` 和相关检查，用于确保敏感的 Metadata 范围实际被 `PT_LOAD` 覆盖。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这个例子说明，安全的范围验证至少需要明确：

1. 地址运算不会溢出。
2. Range 落在某个真实存在的 Mapping 中。
3. Mapping 的权限满足操作要求。
4. Metadata 类型与所属 Segment 的关系合理。
5. 后续访问过程中，该 Mapping 不会被错误地改变或释放。

### **27.10.3 如何设计 Loader 的 Fuzzing？**

我建议把 Fuzzing 分为两个层次。

**Layer A：ELF Parser Fuzzing**

重点测试纯解析逻辑：

- ELF Header 变异。
- Program Header Count/Offset。
- Segment Overlap。
- `p_filesz > p_memsz`。
- 非法 Alignment。
- Dynamic String Table。
- Symbol Table Index。
- Relocation Offset。
- 异常循环依赖。

**Layer B：Loader/Kernel Integration Fuzzing**

重点测试跨边界状态：

- 失败时是否存在部分 Mapping。
- 是否遗留 Binary Handle。
- VM Region 是否发生重叠。
- 是否创建非法 RWX Mapping。
- 是否出现 Memory Reference Leak。
- 多个 TA 并发加载是否导致死锁。
- 加载失败后是否能够再次成功加载。

第一层的重点是 Parser Robustness，第二层的重点是 **System State Consistency**。

两者不能互相代替。

## **27.11 Loader Failure、Panic 与资源清理**

### **27.11.1 为什么失败清理比成功路径更难？**

考虑这样一次加载：

```
Stage 1: ldelf mapped              OK
Stage 2: main ELF opened           OK
Stage 3: main ELF mapped           OK
Stage 4: Library-B loaded          OK
Stage 5: Library-C mapped          OK
Stage 6: Relocation of C          FAILED
```

此时系统可能存在多个层次的资源：

| 资源                      | 可能的所有者                           |
| ----------------------- | -------------------------------- |
| TA Context              | Core TA Manager                  |
| VM Regions              | User Mode Context / VM           |
| Memory Objects          | Core Memory Subsystem            |
| Binary Handles          | Loader Session 的 Handle Database |
| Loader Heap Allocations | `ldelf` Runtime                  |
| ELF Object Metadata     | `ldelf`                          |
| File Cache References   | Core File/Fobj Infrastructure    |

这些资源并不一定由同一个模块负责释放。

所以异常清理必须按照对象的所有权和引用关系设计。

### **27.11.2 源码中的重要设计**

在 `ldelf_load_ldelf()` 附近，上游源码明确说明：某些错误路径可能残留少量映射，但后续整个 TA Context 的销毁会负责清理。

这体现了一种常见的 Kernel Resource Management 思路：

**如果整个对象正在创建且创建失败，可以由其上级生命周期管理者执行整体回滚。**

但它有前提：

- 失败对象尚未对外发布为完整可用状态。
- 没有其他组件长期引用那些尚未清理的资源。
- Context Teardown 能够安全释放全部映射。
- 失败路径已经正确释放临时锁和其他不能等到 Context 销毁的资源。

尤其不能把这种策略直接照搬到 Runtime `dlopen()`。

因为在 `dlopen()` 失败时，目标 TA 可能仍需继续运行，不能直接销毁整个 TA Context。

### **27.11.3 Panic 不一定意味着 OP-TEE Kernel Panic**

如果 Loader 触发用户态 Panic，Kernel 可以识别并处理其结果。

`ldelf_init_with_ldelf()` 在 `thread_enter_user_mode()` 返回后，会检查 `panicked` 和错误状态，并进行 Session Cleanup。

这与直接发生 Secure Kernel Panic 在系统影响范围上不同。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



所以 Debug 时首先需要判断：

- Panic 发生在 OP-TEE Core？
- 发生在 `ldelf`？
- 发生在已经启动的 User TA？
- 是同步异常还是显式调用 Panic？
- 当前 TA Context 是否已经进入正常执行阶段？

这些问题决定了应该分析哪一层的 Stack Trace 和对象清理路径。

## **27.12 RISC-V Porting：将&#x20;**`ldelf`**&#x20;适配到新的 RV64 平台，需要检查什么？**

从你的 RISC-V OP-TEE 研发方向来看，这一节特别有价值。

假设我们已经可以进入 RISC-V Secure Domain，并且 OP-TEE Core 初始化成功。

下一步准备支持 User TA。

是否只需要让 `ldelf` 可以编译为 RV64 就够了？

显然不够。

因为 `ldelf` 的正确运行依赖多个层次。

### **27.12.1 ABI Compatibility**

首先检查：

- RV64 LP64 ABI。
- ELF Class 和 Machine。
- Endianness。
- Stack Alignment。
- Function Calling Convention。
- Register Preservation。
- `gp` / `tp` 寄存器的使用。
- User Entry/Return ABI。
- 支持的 Relocation Types。

尤其注意，`ldelf` 自身与 User TA 的架构宽度约束必须满足具体平台实现。

在上游 4.11.0 中，RISC-V 的 RV64 Loader 具有自己的 ELF Header 检查路径，不能直接使用 Arm 的解析条件。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **27.12.2 Trap/Syscall Path**

Loader 需要使用专有 Syscall。

在 RISC-V 上，典型的用户态 Syscall/Trap 会涉及：

```
ecall
```

以及对应的 Trap CSR、GPR 保存、异常来源判断和返回用户态操作。

但不能仅因为 RISC-V 使用 `ecall`，就认为所有 OP-TEE 用户态调用都自动可用。

需要确保：

- User Trap 正确进入受保护的 OP-TEE Kernel。
- 当前 Session 和 Context 正确。
- Syscall Number 被正确解析。
- Loader 的 Syscall Dispatcher 被正确选择。
- User Pointer 的访问检查正确。
- 从 Kernel 返回用户态时保存和恢复了所有必需状态。

### **27.12.3 MMU / Virtual Memory**

检查以下能力：

- User VA Mapping。
- Kernel/User Permission。
- X/R/W Permission。
- Page Table Allocation。
- TLB Synchronization。
- Address Space Switch。
- Memory Unmap。
- 用户态地址的安全复制。
- Code Mapping 后的 I-cache 同步。

一个特别容易遗漏的点是：

**写入代码或处理可执行映射之后，需要确保架构规定的指令侧可见性。**

RISC-V 的指令缓存同步机制与 Arm 不同，必须由对应 Architecture Backend 提供满足规范的实现。

不能只保证 Data Cache 中已经有正确的代码内容。

### **27.12.4 Relocation Correctness**

建议首先构建一个非常小的 RV64 User TA：

```
static int global_data = 10;
static int *global_ptr = &global_data;

int get_value(void)
{
    return *global_ptr;
}
```

然后观察：

- ELF 的 `ET_DYN`。
- `readelf -l` 中的 `PT_LOAD`。
- `readelf -r` 中的 Relocation。
- `readelf -d` 中的 Dynamic Metadata。
- 实际 Load Bias。
- Relocation Target 最终值。
- `global_ptr` 最终是否指向正确地址。

这个实验非常适合用来验证 Loader、MMU、Toolchain ABI 和 RISC-V 执行状态是否一致。

### **27.12.5 平台安全机制不能被遗漏**

即使用户态 Page Table 设置正确，仍要确保：

- TA 内存属于正确的安全域。
- Normal World 无法通过其他通路访问它。
- DMA 设备不能绕过该隔离。
- 被释放并重新分配的物理页不会带有敏感残留。
- 不同 TA 的 Memory Ownership 被正确执行。

这是 CPU MMU 与系统级保护机制需要联合保证的内容。

# **27.13 Hands-on Lab：用一套实验真正掌握&#x20;**`ldelf`

建议按以下顺序完成。

## **Lab 1 — ELF 静态分析**

准备一个简单的 User TA 构建产物（优先使用未封装签名的 ELF）。

使用：

```
readelf -h your_ta.elf
readelf -l your_ta.elf
readelf -S your_ta.elf
readelf -d your_ta.elf
readelf -r your_ta.elf
readelf -sW your_ta.elf
```

重点回答：

- 为什么 ELF Type 是 `DYN`？
- Entry Point 是多少？
- 各个 `PT_LOAD` 的 Offset、VAddr、FileSz、MemSz 是多少？
- 是否存在 `PT_DYNAMIC`？
- 是否依赖其他共享库？
- 有哪些 Runtime Relocations？

验收：能够手动推导该 TA 在假定 Load Bias 下的主要虚拟地址布局。

## **Lab 2 — 跟踪&#x20;**`ldelf`**&#x20;完整加载过程**

建议在支持的 QEMU 配置中开启 Loader 日志或使用 GDB。

优先关注：

```
ldelf_load_ldelf()
ldelf_init_with_ldelf()

ldelf()
ta_elf_load_main()
ta_elf_load_dependency()
ta_elf_relocate()
ta_elf_finalize_mappings()
ta_elf_finalize_load_main()
```

实验目标：

记录每个阶段的输入、输出、当前执行权限以及已经建立的内存对象。

验收：能够解释 TA Entry、Stack 和 Load Address 是怎样产生的。

## **Lab 3 — 真实观察一次 Relocation**

选择一个 `RELATIVE` Relocation。

记录：

```
Load Bias:
Relocation Offset:
Relocation Type:
Addend:
Target VA:
Value Before:
Value After:
```

然后独立计算预期值。

验收：实际内存值与手工计算一致。

## **Lab 4 — ASLR 与地址随机化**

用同一个 TA 多次创建新的装载实例，观察映射基址。

分别测试：

```
CFG_TA_ASLR=y
```

和关闭 TA ASLR 的实验配置。

注意：只有在确实触发新的 TA 装载实例时，比较才有意义。反复打开同一个仍在缓存或保持存活的 TA Session，不一定重新随机化。

验收：能够解释每次新装载实例中的 Load Bias、Entry Point 和 Relocation 一致性。

## **Lab 5 — ELF Negative Tests**

创建测试用 ELF 变异样本，例如：

- 非法 `e_phoff`。
- `p_filesz > p_memsz`。
- 地址或尺寸整数溢出。
- 错误的 Segment Alignment。
- 不受支持的 Relocation Type。
- 指向未映射空洞的 Dynamic Metadata。

这些实验建议通过可信的本地测试工具或专用测试存储 Backend 注入，避免把修改后的 `.ta` 签名验证失败误认为 ELF Parser 正确拒绝了非法格式。

验收：区分 **TA Authentication Failure** 与 **ELF Validation Failure**，并验证失败后不会留下不可恢复的 TA Context。

## **Lab 6 — Fault Injection & Resource Lifetime**

在实验分支中为指定加载阶段增加可控的失败注入：

```
ELF Open
    |
ELF Header Mapping
    |
Segment Mapping
    |
Dependency Loading
    |
Relocation
    |
Permission Finalization
```

在每个阶段分别注入 OOM 或其他可恢复错误。

验收：

- 不发生 Kernel Panic。
- 不出现资源泄漏。
- 不出现不可释放的 VM Region。
- 不留下永久持有的锁。
- 同一个 TA 在故障解除后可以重新正常加载。
- 不影响其他 TA 的加载。

最后这一项尤其重要。它可以发现错误清理跨 Context 污染或全局缓存损坏问题。

# **27.14 Chapter 27 的 Change Impact Matrix**

从 Maintainer 的角度，我们给本章建立一张正式的修改影响表。

| 修改位置                           | 可能的影响范围                                | 必须验证的内容                              |
| ------------------------------ | -------------------------------------- | ------------------------------------ |
| `ldelf/main.c`                 | Loader 生命周期、依赖加载、动态链接入口                | TA 初次启动、`dlopen`、诊断                  |
| `ldelf/ta_elf.c`               | ELF Parsing、Segment Mapping、Relocation | ELF 兼容性、ASLR、Negative Tests          |
| `ldelf/sys.c`                  | Loader Syscall ABI                     | Loader/Core 参数与调用约定                  |
| `core/kernel/ldelf_loader.c`   | Loader 自身映射、User Entry、结果传递            | Boot、TA Init、Context、Failure Cleanup |
| `core/kernel/ldelf_syscalls.c` | Trusted Store、VM、File Cache、MOBJ       | W^X、锁、错误清理、共享映射                      |
| `core/mm/vm.c`                 | TA Address Space、Mapping Permission    | TA Load、Unmap、ASLR、TLB               |
| `core/kernel/user_ta.c`        | TA 生命周期与执行                             | Session、Panic、Startup                |
| `lib/libdl/`                   | Runtime Dynamic Linking API            | `dlopen`、`dlsym` 和兼容性                |
| `ta/arch/*/`                   | TA ABI、ELF Layout                      | Architecture、Toolchain、Relocation    |

这里有一个非常实用的原则：

**任何针对&#x20;**`ldelf`**&#x20;的新优化，都应首先判断它修改的是 Parsing、Mapping、Linking、Lifetime，还是 Security Policy。**

不同类别的修改，对应不同的回归测试策略。

例如：

- 优化 Symbol Lookup：重点验证 Symbol Resolution、Dependency Graph 和性能。
- 优化 Mapping：重点验证 VM、MOBJ、Page Sharing 和权限。
- 增加 Relocation Type：重点验证 ABI、边界检查和目标架构。
- 优化 ASLR：重点验证地址布局、OOM Fallback 和随机化质量。
- 优化 Runtime Dynamic Loading：重点验证并发、状态一致性和失败清理。

# **27.15 Staff Engineer 级面试题：架构推理与真实工业场景**

本章设计 12 道综合题。

它们不是为了考察你是否记住了某个函数的名字，而是考察能否建立正确模型、识别隐藏约束、提出架构方案，并设计可以证伪自己假设的实验。

每道题都会提供关键考察方向，而不只是标准答案。

## **Question 1 — 为什么 OP-TEE 要把 ELF Loader 放在用户态？**

**场景：**

你正在设计一个全新的 TEE OS。团队里有两种方案：

- 方案 A：在 Kernel 中直接实现所有 ELF Loading 和 Relocation。
- 方案 B：参考 OP-TEE，把复杂的 ELF Loader 放在受限用户态，只允许它通过专用 Syscall 请求 Kernel 资源。

团队希望你从安全性、可靠性、复杂度和性能四个方面做架构决策。

**问题：**

如果用户态 Loader 存在一个可以被利用的 Memory Corruption Bug，那么方案 B 是否一定比方案 A 安全？

进一步，如果 Loader 能通过 Syscall 请求修改 TA Mapping，那么把它放在用户态是否只是表面上的 Privilege Separation？

**参考分析要点：**

- 用户态本身不保证安全，安全收益来自受控的 Kernel ABI。
- 需要分析 Loader 允许请求的操作能力是否足够收敛。
- Core 必须验证 Mapping 权限、范围、句柄和当前执行上下文。
- 需要区分 Kernel Compromise 与 TA Context Compromise。
- 用户态 Loader 被攻破后仍可能影响它正在加载的目标 TA。
- 必须结合受攻击上下文的 TCB、攻击目标与信任假设做比较。

**高水平回答应指出：** 如果专用 Syscall 实际上允许 Loader 操作任意物理内存或任意 TA Context，那么所谓权限分离就会失去关键价值。

## **Question 2 — 设计一个零拷贝 TA ELF Loader**

**场景：**

新平台的 Secure DRAM 非常有限，同时运行几十个 TA。多个 TA 依赖相同的只读共享库。

当前 Loader 引入较大的内存开销。

团队提出优化：

> 把所有 TA ELF 的 Code Segment 直接映射到一个全局共享的 File Cache。多个 TA 共用物理页，不再重复复制代码。

**问题：**

这个优化是否安全？请给出完整设计。

需要讨论：

- Binary Verification。
- File Cache Key。
- Shared MOBJ。
- Read-only Code。
- Relocation。
- Writable Segment。
- TA Unload。
- Page Reclaim。
- Cache Coherency。
- Binary Update。

**参考分析要点：**

- 共享页应保持不可变，并确保内容身份可靠。
- 是否可以直接共享取决于 Relocation 是否需要修改这些页。
- 不能共享各 TA 的 Mutable State。
- 文件验证信息需要绑定到共享内容及其生命周期。
- 需要明确共享对象的 Reference Count 和 Reclaim Policy。
- 更新 TA 镜像不能静默改变已运行 TA 的代码。
- 必须验证 Page Cache 与 TA Context Teardown 的并发安全。

**加分点：** 分析 Text Relocation、Copy-on-Write 和经过认证的内容地址化缓存之间的取舍。

## **Question 3 — 设计支持百万级 Relocation 的 Loader**

**场景：**

一个大型安全应用引入许多共享库，动态重定位数量远大于普通 TA。

当前 Loader 的启动时间明显增加。

有人提议把 Relocation 分成多个任务并行执行。

**问题：**

你是否支持并行 Relocation？

如何判断哪些 Relocation 可以并行？哪些不能？

**参考分析要点：**

- 首先区分 ELF 解析、符号解析和重定位写入三个阶段。
- 分析 Relocation Target 是否互相重叠。
- 分析不同符号解析是否共享可变状态。
- 分析是否存在 IFUNC、TLS 或其他特殊语义，以及当前 Loader 是否支持。
- 评估多核并行引入的锁开销和安全复杂性。
- 正确处理页面权限转换。
- 测量是 CPU-bound、Memory-bound 还是 File/VM-bound。
- 不应假定 Relocation 数量大就一定适合并行。

**高水平回答：** 在引入并行之前，先使用 Profile 数据证明瓶颈，并通过预处理、缓存或更高效的 Relocation 格式比较替代方案。

## **Question 4 — Dynamic Library 中的全局变量导致跨 TA 数据泄漏**

**场景：**

TA-A 和 TA-B 都加载相同的 Library-X。

其中包含：

```
static uint8_t key_cache[64];
```

压力测试中发现，TA-B 偶尔读取到 TA-A 的缓存内容。

**问题：**

从 ELF Loader 和 VM 的角度分析可能原因。

如果两个 TA 使用不同的 Page Table，为什么仍然可能发生数据泄漏？

**参考分析要点：**

- 不同虚拟地址空间并不意味着底层物理页一定不同。
- 错误的 Shared MOBJ 可能造成跨 TA 共享可写物理页。
- File Slice 和 Writable Mapping 的组合需要严格检查。
- Page Reuse 时如果未清零，也可能导致残留泄漏。
- 需要分析是否存在进程外的共享资源或硬件缓存。
- 应用级错误和 Loader Mapping 错误需要分别排查。

**高水平回答：** 给出从 VA、Page Table、MOBJ、Fobj 到 Physical Page 的完整证据链，而不是直接判断“MMU 出错”。

## **Question 5 — ELF Relocation 出现整数溢出，但所有地址检查都通过了**

**场景：**

安全测试中发现，一个 ELF 可以构造出异常的 Relocation Range。

Loader 已经检查：

```
offset < image_size
```

但是仍然产生越界写。

**问题：**

为什么检查单个 Offset 不足以保证安全？

你会如何重新设计 Relocation Validation？

**参考分析要点：**

- `offset + width` 可能溢出。
- Load Bias 与 Offset 相加可能溢出。
- Range 可能落在 Segment Gap 中。
- Target 可能跨越 Mapping Boundary。
- Relocation Type 决定实际写入宽度。
- 地址处于 Mapping 内不等于拥有写入权限。
- 需要区分解析时检查和实际使用时检查。
- 需要考虑被验证 Metadata 后续是否仍然稳定。

**高水平回答：** 使用基于对象区间和权限的验证模型，而不是堆积孤立的整数比较。

## **Question 6 — ASLR 在内存压力下失效**

**场景：**

安全审计发现，某个设备在高负载下，TA 地址布局经常不发生随机变化。

进一步调查发现，Loader 因地址空间资源不足而频繁回退到无 Padding 的映射。

**问题：**

这是否应该被视为安全漏洞？

如果由你决定，应该选择 Fail Closed 还是允许降级继续运行？

**参考分析要点：**

- ASLR 是 Defense in Depth，不是基本隔离机制。
- 降级改变的是 Exploit Difficulty，而不一定是访问权限。
- 是否可接受取决于威胁模型、产品安全等级和可用性要求。
- OOM 是否可被攻击者主动诱导是关键问题。
- 可以设计策略开关、随机化失败计数器和运行时审计。
- 需要评估固定地址是否与其他可利用漏洞形成攻击链。
- 不应只依靠“ASLR 是附加功能”来结束讨论。

**高水平回答：** 提出可观测、可配置、可验证的降级策略，并给出上线决策标准。

## **Question 7 — 如何实现真正的 Transactional&#x20;**`dlopen()`**？**

**场景：**

团队希望实现更加可靠的 Runtime Dynamic Loading。

需求如下：

> 如果一个新 Library 加载失败，已经运行的 TA 必须能够继续执行，且其 Address Space、Symbol Namespace 和原有对象状态不受破坏。

**问题：**

你会如何设计一个具有事务语义的 Loader？

**参考分析要点：**

- 将加载流程分成 Prepare、Validate、Commit 阶段。
- 新对象未完全初始化前，不应向普通 TA 暴露。
- 所有新增 Mapping 必须可追踪。
- 需要记录新增 Library、Handle、Reference 和符号状态。
- Commit 前不应污染已有可见符号空间。
- 失败时回滚当前事务新增的资源。
- 需要考虑 Relocation 对已有对象的修改是否可以回滚。
- 并发调用期间需要定义可见性规则。

**高水平回答：** 区分 Loader Internal Atomicity 与 TA Runtime Atomicity，指出单纯释放新建 VM Region 不足以保证后者。

## **Question 8 — 为什么不允许 Loader 直接写 Page Table？**

**场景：**

一个新的 RISC-V TEE 平台中，Kernel VM Mapping 操作成本较高。

性能工程师建议：

> 把一部分 Page Table Management 逻辑移到 `ldelf`，直接让 Loader 修改属于自己 TA 的 Page Table，减少 Syscall。

**问题：**

你会如何评估这个建议？

如果必须优化，你有哪些替代方案？

**参考分析要点：**

- 页表可能同时承载 User/Kernel 隔离与 TA 隔离。
- Page Table Ownership 不能仅用目标 VA 判断。
- 需要维护 Physical Page Ownership、Mapping Permission、TLB Synchronization。
- Loader 无法独立决定物理页是否属于安全域。
- Loader Compromise 会升级成 Memory Isolation Compromise。
- 可以考虑 Batch Mapping、预分配、减少上下文切换等方案。
- Batch Interface 同样需要严格验证整体操作。

**高水平回答：** 识别 Page Table Modification 是安全敏感的 Authority，而不是普通的性能热点。

## **Question 9 —&#x20;**`ldelf`**&#x20;的 File Lock 和 Page Table Reclaim 发生死锁**

**场景：**

高并发加载 TA 时，系统偶发死锁。

日志显示：

```
CPU0:
  File Lock held
  waiting for page allocation

CPU1:
  waiting for File Lock
  page table resources not reclaimable
```

**问题：**

你会如何建立完整的 Wait-for Graph？

为什么普通 Lockdep 可能不足以定位这类问题？

**参考分析要点：**

- 死锁资源不一定全部表现为显式 Mutex。
- Page Table Reclaim 和 Memory Pressure 构成隐式依赖。
- 需要把 File Lock、VM Context、Memory Pool 和 Reclaim Worker 纳入资源图。
- 分析锁持有期间是否允许阻塞。
- 分析当前 VM Context 是否占有可回收资源。
- 可以通过故障注入和资源限制稳定复现。
- 必须检查错误路径有没有导致未释放锁或 Context。

**高水平回答：** 解释为什么改变 Context 状态可以打破资源依赖环，并证明不会引入新的安全风险。

## **Question 10 — RV64 TA 在初次运行时发生 Instruction Page Fault**

**场景：**

RISC-V OP-TEE Core 正常启动，`ldelf` 也成功返回，TA Entry Address 看起来正确。

但进入 User TA 后，第一条指令触发 Instruction Page Fault。

**问题：**

请给出分层 Debug 方案。

注意：不允许直接猜测“是页表错误”。

**参考分析要点：**

先确认：

- `sepc`、`scause`、`stval` 是否与异常预期一致。
- 当前处于什么 Privilege Mode。
- Entry Address 是否经过正确的 Load Bias。
- Address Space 是否正确激活。
- Page Table Entry 是否具有 User Execute Permission。
- 是否受到上层物理内存保护机制限制。
- 页表变化后的 TLB Synchronization 是否完成。
- 写入指令代码后的 Instruction Cache Synchronization 是否正确。
- ELF Machine、ABI、Relocation 是否匹配。
- PC 指向内容是否确实为合法 RISC-V 指令。

**高水平回答：** 建立能够逐步排除问题的证据链，并区分 Translation Fault、Permission Fault、Memory Domain Violation 和非法指令问题。

## **Question 11 — 一个已经签名通过的 TA，为什么仍然可能攻击 Loader？**

**场景：**

团队认为 OP-TEE 的 TA 已经过签名验证，所以 ELF Parser 不需要特别复杂的安全检查。

有人甚至建议移除部分 Range Validation 来提高性能。

**问题：**

你如何从 Security Architecture 的角度反驳或支持这一建议？

**参考分析要点：**

- Signature Verification 提供 Authenticity/Integrity，不提供 Memory Safety。
- 可信签名者也可能生成错误 ELF。
- Toolchain 和构建系统同样属于供应链风险。
- 签名密钥泄漏会改变威胁假设。
- ELF Parser 不应对 Metadata 做无条件信任。
- Loader 尤其需要保护 Kernel Syscall Interface。
- 可以用 Fuzzing、Formal Preconditions 和 Sanitizer 增强验证。
- 性能优化应首先测量，不能默认边界检查是瓶颈。

**高水平回答：** 清楚区分 Cryptographic Trust、Software Correctness 和 Authorization 三个不同安全属性。

## **Question 12 — 如果由你重构 OP-TEE&#x20;**`ldelf`**，你会如何设计？**

**场景：**

假设你是 OP-TEE 社区的架构 Maintainer。

未来三年可能出现如下需求：

- Arm、RV64 双架构维护。
- 更多 Secure Partition 和 Standalone MM 工作负载。
- 更复杂的 Dynamic Library。
- 更严格的 W^X 和 ASLR Policy。
- 共享只读 Code Cache。
- 更好的 Fault Isolation。
- 更低的 TA Startup Latency。

**问题：**

请提出一个下一代 Loader 架构。

要求：

1. 明确哪些功能保留在 Kernel。
2. 哪些功能交给用户态 Loader。
3. 如何组织 ELF Architecture Backend。
4. 如何定义 Loader Syscall Capability。
5. 如何实现可回滚的 Runtime Dynamic Loading。
6. 如何支持共享只读代码。
7. 如何避免 ABI Compatibility 退化。
8. 如何设计测试与性能评估。

**参考分析要点：**

一份成熟方案至少应该包括：

- 显式的 Loader State Machine。
- 将 ELF Parsing、Relocation、Mapping Planning 和 Kernel Resource Enforcement 分层。
- 在 Kernel 侧保留 Memory Ownership、Security Policy 和 VM Enforcement。
- 将架构差异限制在明确的 ELF ABI/Relocation Backend。
- 用 Transactional Resource Tracking 处理失败路径。
- 采用经过认证且不可变的 Code Sharing。
- 为 Security-Sensitive Metadata 建立统一 Range Validation。
- 明确支持的 ELF Feature Subset。
- 定义兼容性和跨架构验证矩阵。
- 提供性能预算及可证明的优化收益。

**最高水平的回答** 不一定是重新实现一个 Loader，而是能先识别现有代码真正限制系统演进的地方，明确哪些架构改动值得承担兼容性和安全成本。

# **27.16 本章知识验收与总结**

完成本章后，希望你不仅能说出 `ldelf` 是做什么的，还能建立下面这套完整心智模型。

Chapter 27 — 核心认知模型

**Trusted Binary Acquisition**

Source · Identity · Authentication

**ELF Validation & Loading**

Format · Range · Segment · Dependency

**Relocation & Dynamic Linking**

Load Bias · Symbols · GOT · Relocations

**Kernel Memory Enforcement**

VM · MOBJ · Permissions · W^X

**User TA Execution**

Entry · Stack · Runtime · Session

### **最应该保留的五条结论**

**第一，**`ldelf`**&#x20;是 Runtime Subsystem，不只是一个 ELF Parser。**

它负责 ELF 装载和动态链接，并且还参与运行时动态库服务与异常诊断。

**第二，Loader 与 Kernel 的分离是一种安全架构选择。**

Loader 负责解析、规划和链接；Kernel 负责建立实际内存资源、执行访问控制与维护 VM 不变量。

**第三，ELF Loading 是一个涉及大量可变状态的过程。**

仅仅正确复制 Code/Data 不够，还需要验证 Format、依赖、重定位、Memory Permission、Runtime ABI 和失败清理。

**第四，Loader 的修改可能同时影响 Memory、Concurrency、Crypto、Storage 和 TA Runtime。**

尤其涉及 VM Mapping、File Cache、Locking 和 Resource Reclaim 的修改，必须进行跨模块影响分析。

**第五，理解 Loader 的最高层次，是能够证明加载成功时状态正确，加载失败时系统仍然安全。**

对于一个安全内核，失败路径的设计往往和成功路径一样重要。

## **本章源码阅读顺序**

建议按照以下优先级阅读 4.11.0 的实际源码：

![](img/elf_loader_content_src.png)

建议在掌握本章前至少完成 Lab 1、Lab 2、Lab 3、Lab 5，并独立尝试回答 Question 2、7、9、10、12。

这几道题能够较好地区分“知道 ELF Loader 如何工作”和“真正具备安全 OS Loader 架构设计与维护能力”。

**本章最终目标：面对一个 OP-TEE&#x20;**`ldelf`**&#x20;的 Bug 或 Patch，你能够从 ELF Metadata、User-mode Loader、Kernel Syscall、Memory Object、Page Table、Session 和 Resource Cleanup 多个层次建立完整因果链，并判断这个修改是否真正安全。**
