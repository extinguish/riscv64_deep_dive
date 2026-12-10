# **Chapter 24 — OP-TEE Pager & Demand Paging Internals**

OP-TEE OS Internals · PART IV — Memory Management & Memory Isolation

**本章主题：Pager、Page Fault、Page Reclaim、Backing Store、Page Integrity、Page Table Cache、SMP/TLB Synchronization**

**研究基线：** OP-TEE OS v4.11.0；以 Arm Pager 实现为主要源码案例，同时讨论迁移到 RISC-V 时需要满足的架构契约。

## **本章的核心目标**

在 Chapter 20–23 中，我们已经建立了对 `core_mmu`、TA Virtual Memory、MOBJ、Kernel Heap 等模块的认识。

但是，这些模块主要回答：

- 一个 VA 如何映射到 PA？
- 一个内存对象由谁创建、拥有和释放？
- 如何管理 Kernel/TA Address Space？
- 如何为不同安全域建立访问权限？

Chapter 24 要研究一个更深入的问题：

**当某个 VA 对应的物理页当前根本不存在于实际映射中时，OP-TEE 如何在发生异常后恢复正确的内容、建立映射，并让原来的指令继续执行？**

以及：

**当安全物理内存有限、必须回收正在使用的页面时，OP-TEE 如何保证数据正确、隔离安全、并发一致性及系统可继续运行？**

这两个问题是 Pager 的本质。

本章按照以下主线展开：

1. Pager 的设计动机与整体架构。
2. OP-TEE 内存分区、Backing Store 和 Boot 初始化。
3. `tee_pager_area`、`fobj`、`tee_pager_pmem` 三大核心抽象。
4. Page Fault 到 Fault Recovery 的源码级路径。
5. Physical Page Cache、Hidden Page、Eviction、Reclaim。
6. Page Integrity、Read/Write Pages 和 User TA Paging。
7. Page Table Cache、TLB 与 SMP 同步。
8. 性能、实时性、异常恢复与调试。
9. 修改 Pager 时必须遵守的安全不变量。
10. Staff Engineer 级场景题与参考分析。

# **24.1 为什么 OP-TEE 需要 Pager？**

## **24.1.1 先区分 Virtual Memory 与 Demand Paging**

一个操作系统支持 MMU，并不意味着它一定支持 Demand Paging。

例如：

假设 OP-TEE Core 有以下虚拟地址空间：

```
Virtual Address Space
──────────────────────────────────
0x1000_0000   Kernel .text
0x1008_0000   Kernel .rodata
0x1010_0000   Kernel .data
0x1014_0000   Kernel .bss
0x1018_0000   Kernel Heap
0x1020_0000   Kernel Stack
──────────────────────────────────
```

如果系统在 Boot 时为所有这些 VA 都建立了完整的物理映射，那么即使存在 MMU，也不需要通过缺页异常按需加载代码或数据。

但如果部分 `.text` 并没有实际驻留在安全物理内存中，而是需要运行到对应代码时才加载呢？

例如：

Demand Paging 的基本思想

Virtual Pages

Page A → Frame 0

Page B → Not present

Page C → Frame 1

Page D → Not present

Page E → Frame 2

Page F → Not present

Physical Frames

Frame 0: A

Frame 1: C

Frame 2: E

B/D/F 仅有后备内容或分配语义，尚未驻留

示意图：6 个 Virtual Pages 可以只使用 3 个物理 Frame。实际页面是否能被回收取决于锁定状态、访问情况、后备存储能力和并发约束。

现在 CPU 执行到 Page B：

```
bl  function_in_page_B
```

由于 Page B 的映射不存在，CPU 产生 Instruction Fetch / Translation Fault。

如果系统具有正确的 Pager，就可以：

```
Instruction Fetch
       |
       v
Translation Fault
       |
       v
Exception Handler
       |
       v
Identify Pageable Area
       |
       v
Obtain a Physical Page
       |
       v
Restore and Verify Content
       |
       v
Install Page Table Entry
       |
       v
Return from Exception
       |
       v
Retry Original Instruction
```

注意最后一步。

**Pager 正常修复的是执行环境，而不是替应用程序手工重新执行一次函数调用。**

异常处理程序恢复原有的执行上下文，CPU 返回发生 Fault 的指令位置，重新进行取指或数据访问。

这个机制就是 Demand Paging。

## **24.1.2 OP-TEE 与 Linux 为什么都使用 Pager，却有不同目的？**

Linux 使用 Demand Paging 的主要目的包括：

- 虚拟地址空间抽象。
- 按需加载 ELF、共享库及 File-backed Memory。
- Lazy Allocation。
- Copy-on-Write。
- Physical Memory Reclaim。
- Swap 与 Page Cache。

OP-TEE 的传统 Core Pager 则有一个非常明确的历史动机：

**让相对较大的 OP-TEE Secure Kernel 能够在有限的高安全等级 SRAM 中运行，而不需要让全部 Kernel Code 始终驻留 SRAM。**

OP-TEE 官方文档明确描述了这种架构：将受保护 SRAM 用作运行时物理页池，将受保护或某些情况下不安全的 DRAM 用作 Backing Store；Pageable Code 使用按页完整性校验。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



举一个假设性的 SoC：

Secure SRAM 与 Backing DRAM

Secure SRAM

256 KiB

Unpaged 128 KiB

Page Pool 64 KiB

Other 64 KiB

Page Load / Eviction

Backing DRAM

Larger Pageable Code Store + Per-page Integrity Metadata

尺寸仅用于说明容量关系，不是 OP-TEE 的默认内存布局或硬件规格。

假设 OP-TEE Core 需要 700 KiB 的虚拟代码与只读数据，但 SRAM 只有 256 KiB。

只要能保证同时驻留的 Unpaged 部分、Pinned Pages、Pager Working Set 等全部放得下，虚拟映像就可以大于可用 SRAM。

不过，这引出了三个新的难题：

**第一个是安全问题：** 如果 Backing Store 在 Non-Secure DRAM，Linux 能否修改待加载的代码？

**第二个是执行问题：** Pager 自身发生 Page Fault 时怎么办？

**第三个是并发问题：** CPU0 正在执行某个 Physical Page，而 CPU1 准备将它回收给另一段代码，怎么办？

这三个问题基本决定了 OP-TEE Pager 的架构设计。

## **24.1.3 本章首先要建立的几个关键结论**

- **Pageable 不等于 Untrusted。** 页面可以存放在不可信内存中，但加载后必须符合可信内容与访问权限的约束。
- **Not Present 不等于非法访问。** 一个地址没有有效 PTE，可能是合法 Demand Paging，也可能是越界访问，不能混淆。
- **Physical Page Reclaim 不等于释放 Virtual Address。** VA 仍属于原有的 Kernel 或 TA Region，只是暂时没有对应的 Resident Frame。
- **Pager 不是单纯的内存复制程序。** 它管理物理页归属、后备对象、访问权限、Page Tables、跨核可见性和数据安全。
- **Pager 的正确性不仅取决于 Load Path。** Eviction、异常处理、缓存同步和失败回滚同样重要。

# **24.2 OP-TEE Pager 的整体设计**

## **24.2.1 四个重要概念**

理解 Pager 时，首先不要陷入 Page Table Entry 的细节。

应该先把下面四个概念彻底分开。

| 概念                | 解决的问题                    | 典型抽象              |
| ----------------- | ------------------------ | ----------------- |
| Virtual Region    | 哪段 VA 可以进行 Paging，具有什么权限 | `vm_paged_region` |
| Backing Object    | 对应页面的内容从哪里获得、如何保存        | `fobj`            |
| Resident Frame    | 当前哪个物理页保存了这个内容           | `tee_pager_pmem`  |
| Translation Table | CPU 当前如何通过 VA 访问物理页      | `pgt`、PTE         |

这四者之间不是简单的一一对应关系。

一个 `fobj` 可以被多个 Virtual Region 引用；同一个 Backing Object 中的同一页内容可以由同一个 Physical Frame 支持多个映射。反过来，一个 Virtual Region 内也不要求所有页面同时驻留。

用一个例子说明。

假设：

```
Virtual Region A:
    VA 0x1000_0000 ... 0x1000_3FFF
    Backing Object = FOBJ_X
    Page Offset = 0

Virtual Region B:
    VA 0x2000_0000 ... 0x2000_3FFF
    Backing Object = FOBJ_X
    Page Offset = 0
```

那么：

```
Region A / VA 0x1000_1000
            |
            v
       FOBJ_X, page 1
            ^
            |
Region B / VA 0x2000_1000
```

当 Page 1 被加载到物理 Frame P 时，A 和 B 可以映射同一个 Frame P，而不是强制复制两份内容。

因此，要区分：

**VA Identity：** 用哪个虚拟地址访问。

**Content Identity：** 是哪个 `fobj` 的第几个 Page。

**Physical Residency：** 目前由哪个物理 Frame 保存这个内容。

这是读懂 Pager 的第一个关键抽象。

## **24.2.2 页状态的生命周期**

为了理解，可以建立这样一个概念性的状态机：

Physical Page Lifecycle

Free Frame

尚未绑定有效 fobj 内容

Assigned → Loaded → Visible

绑定 (fobj, page_idx)，恢复内容，安装 PTE

Hidden

撤销映射，内容仍驻留，可快速恢复

Locked

固定驻留，暂不参加普通页面替换

Eviction / Reuse

撤销旧映射，必要时写回，重新分配 Frame

教学状态图：Hidden、Dirty、Locked 分别描述不同的属性和驻留策略，并非实际源码中的单一互斥状态枚举。

这里尤其要注意两个概念：

**Hidden Page：** 内容仍在物理内存中，但正常 VA 的映射被撤销。下一次访问产生 Fault 时，有机会直接恢复 Mapping，而无需读取 Backing Store。

**Evicted Page：** 原来的物理 Frame 已经被回收用于其他内容。再次访问必须重新从 Backing Object 加载、恢复或初始化。

它们并不是同一种状态。

在 OP-TEE v4.11.0 的 Arm Pager 实现中，物理页队列、Hidden Flag、Dirty Flag 和专门的 Locked Page 队列共同实现这些行为。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **24.2.3 为什么 Pager 不应该直接把物理页暴露给其他模块？**

假设 TA Manager 直接保存一个 Physical Address：

```
struct ta_context {
    paddr_t code_page_pa;
};
```

然后认定：

```
TA Code Page 1 永远在 PA = 0x8000_0000
```

这对 Pager 来说是不成立的。

因为这个 Physical Frame 随时可能被回收，下一次 Page Fault 也可能使用完全不同的物理页。

因此，调用者应该依赖：

- Virtual Address。
- Memory Object。
- 生命周期受控的内存引用。
- 正确的访问权限与驻留约束。

而不是依赖某个可被置换的 Physical Frame 永远有效。

特别是 DMA 场景：设备无法像 CPU 一样自动调用 OP-TEE 的 Page Fault Handler。

所以：

**可被换出的 Pageable Buffer 不能不加额外约束地直接用于长期 DMA。**

必须明确固定驻留、独立 DMA Buffer、映射转换或其他可证明正确的机制。

# **24.3 OP-TEE 的 Memory Partitioning 与 Boot-time Pager Initialization**

## **24.3.1 为什么必须有 Unpaged Code？**

这是整个 Pager 设计中最重要的约束之一。

假设：

```
CPU
 |
 | Instruction Fetch
 v
Page Fault
 |
 v
Pager Handler
 |
 | 调用 calculate_hash()
 v
calculate_hash() 所在页面也被换出
 |
 v
第二次 Page Fault
 |
 v
再次进入 Pager Handler
```

这可能形成无限递归，也可能在第二次进入 Pager 时遇到已经持有的 Spinlock。

如果 Pager 使用了一个在 Fault Path 中不能重新获得的资源，例如：

- 可分页的 Handler Code。
- 可分页的 Pager Metadata。
- 可分页的 Hash/Crypto 关键代码。
- 尚未保证驻留的异常栈。
- 在持有 Pager Lock 时可能发生 Fault 的内存。

那么就可能产生无法恢复的递归 Fault 或死锁。

因此，必须保证：

> 恢复一个缺失页面所必需的代码、数据、栈以及底层执行环境，在整个恢复过程中始终可访问。

这可以称为 **Pager Non-faulting Dependency Invariant**。

其本质不只是“Pager 函数自身要放在 Unpaged Section”。

而是：

**Pager 的整个同步依赖闭包都不能依赖尚未保证驻留的页面。**

比如 `fobj_load_page()` 本身虽然不被换出，但内部调用的 SHA-256 软件实现如果是 Pageable Code，同样会有问题。

## **24.3.2 OP-TEE 的几个主要内存区域**

上游设计文档将 Core Memory 分为以下类型：

| Region       | 典型内容                         | Pager 约束        |
| ------------ | ---------------------------- | --------------- |
| Unpaged      | Pager、关键异常处理、必要 Runtime Data | 常驻              |
| Init / Paged | Boot 初期使用的初始化代码和只读数据         | 初期驻留，之后可回收      |
| Pageable     | 普通 Core Text、Read-only Data  | 可以按需加载和回收       |
| Demand Alloc | 线程栈等按需分配的空间                  | 使用时申请并固定，适当阶段释放 |

文档还列出了 `text`、`rodata`、`heap1`、`nozi`、`text_init`、`text_pageable` 等 Section 分类。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



注意：

`Init/Paged` 的意义不是传统 Linux 式的“初始化结束后把代码永久丢弃”。

OP-TEE 可以把初始化所使用的物理页面移交给 Pager，供之后的运行时页面置换使用。

这是有限 Secure SRAM 下非常重要的一种复用策略。

## **24.3.3 Boot 阶段怎么初始化 Pager？**

以 v4.11.0 的 Arm Boot 路径为例，重点函数位于：

`core/arch/arm/kernel/boot.c`

```
static void init_pager_runtime(unsigned long pageable_part);
```

该函数的实际流程包括：

1. 根据 Linker Symbols 计算 Pageable Image 的范围。
2. 确定对应的 Hashes Metadata。
3. 调用 `tee_pager_early_init()`。
4. 将 Page Hashes 复制到运行时可用的内存中。
5. 为 Pageable Backing Store 分配空间。
6. 将 Init 与 Pageable 内容整理到 Backing Store。
7. 撤销 Init Relocation 对 Backing Image 的修改，以保持原始内容与 Hash 对应。
8. 建立 Page Frame 的 Alias Mapping。
9. 创建 Read-Only Backing Object。
10. 调用 `tee_pager_add_core_region()` 注册 Pageable Region。
11. 调用 `tee_pager_add_pages()` 将可用物理 Frame 交给 Pager。

这个流程可以直接在 v4.11.0 的 `init_pager_runtime()` 中对应到源码。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



### **两个必须理解的注册动作**

**动作 A：注册 Virtual Region**

```
tee_pager_add_core_region(
    base,
    PAGED_REGION_TYPE_RO,
    fobj
);
```

它表达的是：

> 这段 VA 由 Pager 管理，属于一个指定的 Backing Object，并具有规定的映射类型。

**动作 B：提供 Physical Frames**

```
tee_pager_add_pages(vaddr, npages, unmap);
```

它表达的是：

> 将这些已经有物理映射的页面对应的 Frame 纳入 Pager 的物理页管理体系。

这里的 `vaddr` 是用于查找现有物理映射的虚拟地址，并不是单纯传入一个物理地址数组。

`unmap` 参数用于决定接管时是否立即撤销原来的映射。

例如：

- Init Page 当前包含有效初始化代码，必须暂时保持有效映射。
- 已经不需要通过原始 VA 访问的 Page Frame，可以解除原映射，进入可复用状态。

两者共同完成从静态 Boot Memory Layout 到动态 Pager Memory Layout 的转换。

## **24.3.4 为什么不能简单把&#x20;**`.init`**&#x20;内存直接覆盖掉？**

因为在 Pager 启用的时刻，还可能存在：

- 尚未完成的初始化过程。
- 当前执行流正在使用的 Init Code。
- 位于 Init Region 的函数返回地址。
- 其他 CPU 可能观察到的映射。
- 与 Hashes 和 Backing Store 有关的初始化状态。

所以 Init Memory 的回收必须是一个明确的生命周期转换。

不仅要问“初始化完成了没有”，还要问：

**有没有任何执行上下文仍然可能再次访问这部分内容？**

这与普通操作系统释放 `.init.text` 的考虑有相似之处，但 OP-TEE 还必须处理 Pager 的物理页管理和可信内容恢复。

# **24.4 核心数据结构：Region、FOBJ、PMEM**

这一节是整个 Chapter 的源码基础。

先提醒一个容易踩到的版本差异：OP-TEE 4.11.0 的官方 Pager 文档仍然使用 `struct tee_pager_area` 介绍设计，但当前 Arm 实现主要围绕 `struct vm_paged_region` 展开。

因此后续应以 **4.11.0 源码中的实际类型及接口** 为准，而不是照搬文档中的旧结构体名称。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation+1



## **24.4.1&#x20;**`struct vm_paged_region`**：定义 VA 的 Paging 规则**

源码范围：

- `core/mm/` 的 VM/Paged Region 定义。
- `core/arch/arm/mm/tee_pager.c` 的 Region 注册和查找逻辑。

概念上，可以把 Region 理解为：

```
/* 教学示意，并非完整源码定义 */
struct conceptual_paged_region {
    vaddr_t base;
    size_t size;

    struct fobj *fobj;
    size_t fobj_pgoffs;

    enum vm_paged_region_type type;
    uint32_t flags;

    struct pgt **pgt_array;
};
```

最重要的是这些字段之间的映射：

\\[ \text{PageIndex} = \frac{\text{FaultVA}-\text{RegionBase}}{\text{PageSize}} + \text{FobjPageOffset} \\]

例如：

```
Region Base = 0x4000_0000
Page Size   = 4 KiB
fobj_pgoffs = 10

Fault VA    = 0x4000_3008
```

那么：

```
Region 内的 Page Index = 3
FOBJ Page Index         = 10 + 3 = 13
```

因此，需要加载的是：

```
FOBJ -> Page[13]
```

而不是简单地使用 VA 的低位当作 Backing Store Offset。

这个映射关系在多个 VA Region 共享同一个 Backing Object 的情况下尤其重要。

## **24.4.2&#x20;**`struct fobj`**：内容的权威来源**

v4.11.0 中，`core/include/mm/fobj.h` 的核心抽象为：

```
struct fobj {
    const struct fobj_ops *ops;
    unsigned int num_pages;
    struct refcount refc;
#ifdef CFG_WITH_PAGER
    struct vm_paged_region_head regions;
#endif
};
```

其操作接口支持：

```
struct fobj_ops {
    void (*free)(struct fobj *fobj);

    /* 以下为 Pager 相关操作，已省略条件编译 */
    TEE_Result (*load_page)(
        struct fobj *fobj,
        unsigned int page_idx,
        void *va);

    TEE_Result (*save_page)(
        struct fobj *fobj,
        unsigned int page_idx,
        const void *va);

    /* 还可包含 IV、PA 相关操作 */
};
```

以上是根据 4.11.0 头文件摘取的核心字段，省略了其他条件编译细节。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



理解 `fobj` 时需要注意：

**它不是传统意义上与 Linux VFS inode 一一对应的文件对象。**

它是一个抽象的 Page Content Provider。

它可以表示：

- 只读、带 Hash 校验的 Pageable Image。
- 可读写、需要加密认证的 Page Store。
- 按需零初始化的 Memory Object。
- 其他由不同 `fobj_ops` 支持的页面来源。

所以 Pager 本身不需要知道某个页面的数据究竟来自哪种 Store。

Pager 只需要在合适的生命周期点调用：

```
fobj_load_page(...)
```

或者：

```
fobj_save_page(...)
```

具体的数据恢复与保存策略由 Backing Object 实现。

这是典型的 **Interface / Implementation Separation**。

### **为什么&#x20;**`fobj`**&#x20;需要 Reference Count？**

因为多个 Region 可能引用同一个 `fobj`。

如果 Region A 被销毁后直接释放 FOBJ，而 Region B 仍在使用它，那么后续 Page Fault 就可能访问已经释放的元数据。

因此必须建立所有权约束：

\\[ \text{FOBJ Lifetime} \supseteq \text{Lifetime of Every Referencing Region} \\]

这里还隐藏着一个重要细节：

OP-TEE 的 PMEM 对象指向 FOBJ，并不代表每个 PMEM 都额外持有一次独立的 Reference。

Pager 的设计依赖 Region 对 FOBJ 的引用和受控的对象失效流程来确保其生命周期正确。

因此，改变 FOBJ 引用管理时，不能简单地认为“所有指针都应该加一次引用”，而必须检查整个 Ownership Model。

## **24.4.3&#x20;**`struct tee_pager_pmem`**：描述 Resident Physical Frame**

这是源码中的实际结构体：

```
struct tee_pager_pmem {
    unsigned int flags;
    unsigned int fobj_pgidx;
    struct fobj *fobj;
    void *va_alias;
    TAILQ_ENTRY(tee_pager_pmem) link;
};
```

位于：

`core/arch/arm/mm/tee_pager.c`&#x20;

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



各字段的意义：

| Field        | 作用                                      |
| ------------ | --------------------------------------- |
| `flags`      | Dirty、Hidden 等状态                        |
| `fobj_pgidx` | 当前 Frame 保存 FOBJ 中的第几个 Page             |
| `fobj`       | 对应哪个 Backing Object                     |
| `va_alias`   | Pager 内部访问该 Physical Frame 的稳定 Alias VA |
| `link`       | 物理页队列管理                                 |

一个重要的不变量是：

**物理 Frame 的内容身份由&#x20;**`(fobj, fobj_pgidx)`**&#x20;描述，而不是由某个用户 VA 唯一决定。**

因为多个 Virtual Region 可能映射同一页内容。

## **24.4.4&#x20;**`va_alias`**&#x20;为什么如此重要？**

设想 CPU0 和 CPU1 同时访问同一个刚发生 Fault 的页面。

错误的实现方式：

```
CPU0:
    Install PTE: VA → PA
    Copy Backing Data to PA
    Verify Hash

CPU1:
    看到 PTE 已有效
    立即读取 VA
```

CPU1 可能在内容还未复制完成时就访问了这个页面。

如果它是 Executable Page，甚至可能执行尚未完成完整性验证的指令。

因此，正确的顺序应该是：

```
CPU0:
    Acquire Pager Lock
       |
       v
    Choose Physical Frame
       |
       v
    Use Pager Alias VA
       |
       v
    Load and Verify Content
       |
       v
    Perform Required Cache Maintenance
       |
       v
    Publish Final PTE
       |
       v
    Release Pager Lock
```

这里要区分两个不同的 VA：

```
Final Execution VA
        |
        | 尚未映射或尚未允许访问
        v
      [PA]

Pager Alias VA
        |
        | Pager 内部访问
        v
      [PA]
```

在页面完全准备好之前，不暴露其最终可访问映射。

这就是为什么 `va_alias` 并不是普通的地址转换辅助变量，而是保证 **Page Publication Atomicity** 的关键机制。

4.11.0 的 `tee_pager_handle_fault()` 源码注释也专门强调：页面必须先通过 Alias 填充，准备好后才能允许其他 CPU 通过目标映射访问。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



# **24.5 一次真实 Page Fault 如何被处理？**

这是整个 Chapter 最值得深入源码的部分。

以 OP-TEE 4.11.0 Arm 实现为例，重点阅读：

```
core/arch/arm/kernel/abort.c
core/arch/arm/mm/tee_pager.c
core/mm/fobj.c
core/mm/pgt_cache.c
```

## **24.5.1 从 CPU Exception 开始**

假设某个 Kernel Function 正在执行：

```
void function_A(void)
{
    function_B();
}
```

`function_A()` 位于 Unpaged Region，而 `function_B()` 位于 Pageable Region。

CPU 执行跳转时发现目标代码 VA 没有有效映射。

Arm CPU 产生 Instruction Abort，进入 OP-TEE 的异常处理代码。

概念路径如下：

```
CPU Instruction Abort
        |
        v
Architecture Exception Vector
        |
        v
abort_handler()
        |
        v
Classify Fault
        |
        v
tee_pager_handle_fault()
        |
        v
Restore Page
        |
        v
Return from Exception
        |
        v
Retry Instruction Fetch
```

真实的 Arm `abort_handler()` 会先判断异常类型、上下文和可恢复性，再决定是否调用 Pager。

例如，不能把所有 Translation Fault 都交给 Pager 修复。

对于不属于 Pageable Region 的非法访问：

- 如果来自 User TA，通常需要终止当前 TA 执行。
- 如果是不可恢复的 Kernel Fault，则可能导致 Core Panic。
- 如果发生在不适合处理 Paging 的上下文，例如没有合法的 Trusted Thread Context，则不能随意进入普通 Pager Recovery。

这是我们阅读 Abort Handler 时首先要检查的分支。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## **24.5.2&#x20;**`tee_pager_handle_fault()`**&#x20;是核心入口**

v4.11.0：

```
bool tee_pager_handle_fault(struct abort_info *ai);
```

该函数的核心流程，可以概括为：

```
/* 基于 4.11.0 实现简化的教学伪代码 */

bool conceptual_handle_fault(struct abort_info *ai)
{
    lock_pager();

    region = find_paged_region(ai->va);

    if (!region || !region_has_page_table(region))
        goto not_handled;

    if (restore_hidden_mapping(region, ai->va))
        goto handled;

    if (resolve_permission_or_race(region, ai))
        goto handled_or_invalid;

    obtain_and_deploy_page(region, ai);

handled:
    hide_candidate_pages();
    unlock_pager();
    return true;

not_handled:
    unlock_pager();
    return false;
}
```

这个简化版本对应源码中的几个重要步骤：

```
tee_pager_handle_fault()
  |
  +-- pager_lock()
  |
  +-- find_uta_region()
  |      or find_region()
  |
  +-- tee_pager_unhide_page()
  |
  +-- pager_update_permissions()
  |
  +-- pager_get_page()
  |
  +-- tee_pager_hide_pages()
  |
  +-- pager_unlock()
```

顺序和分支可以在 v4.11.0 的 `tee_pager.c` 中直接核对。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这里有四个关键细节。

### **细节 A：先获取 Pager Lock**

为什么？

因为物理 Frame、FOBJ Mapping 和 PTE 之间的关系是全局共享状态。

假设 CPU0 和 CPU1 同时产生同一页面的 Fault：

```
CPU0                         CPU1
  |                            |
  +-- Fault VA = X             +-- Fault VA = X
  |                            |
  +-- Acquire Lock             +-- Wait Lock
  |
  +-- Restore Page X
  +-- Install PTE
  +-- Release Lock
                               |
                               +-- Acquire Lock
                               +-- Recheck Mapping
                               +-- Page Already Present
```

CPU1 不应该再次无条件加载 Page X。

所以，在拿到锁之后必须重新检查状态。

这是 **Fault Handling 的并发幂等性**。

### **细节 B：先检查 Hidden Page**

这可能是一个非常便宜的 Fault。

因为页面本来就在物理内存中，只是映射被撤销。

```
Page Fault
    |
    v
Find Existing PMEM
    |
    v
Restore PTE
    |
    v
No Backing Store Load
```

与重新计算 SHA-256 或执行 AES-GCM 解密相比，这条路径通常成本更低。

### **细节 C：Fault 可能只是权限升级**

例如：

一个 RW Page 第一次加载后以 Read-Only 权限映射。

当 User TA 第一次写这个页面时：

```
buffer[0] = 0x55;
```

CPU 产生 Write Permission Fault。

但是页面已经存在。

此时 Pager 可能只需要：

1. 判断 Region 是否真的允许写。
2. 找到对应 PMEM。
3. 将 PMEM 标记为 Dirty。
4. 修改 PTE 的写权限。
5. 执行必要的 TLB 同步。
6. 返回原始指令。

不需要从 Backing Store 再加载一遍数据。

这是 `pager_update_permissions()` 和 `make_dirty_page()` 所处理的重要情形。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **细节 D：有些 Fault 是另一个 CPU 已经修复的**

CPU0 和 CPU1 可能几乎同时命中同一缺失页面。

当 CPU1 真正拿到 Pager Lock 时，CPU0 可能已经完成了 PTE 更新。

所以 `pager_update_permissions()` 不仅用于处理 Dirty Page，还用于识别已被其他 CPU 处理的情况。

**一个 Page Fault 的发生，并不代表在 Pager 获得锁时该页面仍然缺失。**

这是 SMP Fault Recovery 中特别重要的时间关系。

# **24.6&#x20;**`pager_get_page()`**：从 Page Pool 获取并恢复物理页**

如果页面不是 Hidden Page，也不能通过权限更新解决，就必须真正获得一个 Physical Frame。

v4.11.0 的主要函数为：

```
static void pager_get_page(
    struct vm_paged_region *reg,
    struct abort_info *ai,
    bool clean_user_cache);
```

## **24.6.1 Physical Frame 从哪里来？**

OP-TEE Pager 维护一个用于页面替换的物理页队列。

代码中：

```
static struct tee_pager_pmem_head
    tee_pager_pmem_head;

static struct tee_pager_pmem_head
    tee_pager_lock_pmem_head;
```

第一个队列保存可参与普通替换的 PMEM，第二个队列用于按需分配后固定驻留的页面。

普通 PMEM 队列的大体策略是使用队列头部作为较旧的候选页面，将近期使用的页面适当地移动到后部。

这与 LRU 的思想相近，但**不能直接将其称为严格的硬件访问时间 LRU**，因为队列维护的是 Pager 所观察到的活动，而不是 CPU 对每一条已映射页面的读写都实时更新。

## **24.6.2 一个具体的页面替换例子**

假设物理池只有三个 Frame：

| Frame | 当前内容          | 状态             |
| ----- | ------------- | -------------- |
| P0    | FOBJ_A Page 0 | Clean / Hidden |
| P1    | FOBJ_B Page 2 | Dirty          |
| P2    | FOBJ_C Page 5 | Clean          |

现在需要加载：

```
FOBJ_D Page 7
```

如果选择 P0 作为候选：

```
P0 原来的内容：
    FOBJ_A Page 0

撤销旧映射
    |
    v
根据 Page Type 判断是否需要写回
    |
    v
清除旧 PMEM Ownership
    |
    v
绑定 FOBJ_D Page 7
    |
    v
加载并校验新内容
    |
    v
安装最终 Mapping
```

如果选择的是 Dirty Page，那么还需要正确地执行 Save。

因此，Page Replacement 并不是：

```
memcpy(frame, new_page, PAGE_SIZE);
```

这么简单。

它必须先完成旧内容的生命周期结束，再建立新内容的有效身份。

## **24.6.3&#x20;**`pager_get_page()`**&#x20;中最关键的源码逻辑**

v4.11.0 的代码大致按如下顺序处理：

```
/* 教学性摘录，省略错误处理及其他分支 */

pmem = TAILQ_FIRST(&tee_pager_pmem_head);

if (pmem->fobj) {
    pmem_unmap(pmem, NULL);

    if (pmem_is_dirty(pmem)) {
        fobj_save_page(
            pmem->fobj,
            pmem->fobj_pgidx,
            pmem->va_alias);
    }
}

pmem_clear(pmem);

pmem_assign_fobj_page(pmem, reg, page_va);

/* ... */

pager_deploy_page(
    pmem,
    reg,
    page_va,
    clean_user_cache,
    writable);
```

实际源码还包含 IV/Tag Page 的准备、Spare PMEM、引用关系及失败处理等逻辑，不能把上面的简化代码当作可直接替换的实现。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



我建议特别关注以下三个函数：

| 函数                        | 核心责任                          |
| ------------------------- | ----------------------------- |
| `pmem_unmap()`            | 撤销旧内容所对应的全部相关虚拟映射             |
| `pmem_assign_fobj_page()` | 为 Frame 建立新的 Content Identity |
| `pager_deploy_page()`     | 恢复内容、应用权限并发布新的 PTE            |

### **为什么需要撤销所有旧映射？**

因为同一个 Frame 可能被多个 Region 使用。

例如：

```
VA_A ───┐
        ├── PA_P
VA_B ───┘
```

如果准备将 PA_P 分配给另一个 FOBJ，却只撤销 VA_A：

```
VA_A → Invalid
VA_B → PA_P     <-- 仍然有效
```

然后将 PA_P 覆盖为新数据。

VA_B 就可能读到完全不属于自己的内容。

这已经不是普通的 Memory Corruption，而是潜在的 **跨对象数据泄露或权限边界突破**。

因此，回收一个 PMEM 必须考虑它在多个 Region 和多个 Page Table 中的全部可见映射。

源码中的 `pmem_unmap()` 会遍历与 FOBJ 关联的 Region，并对对应的 Page Table Entry 执行撤销与 TLB Invalidation。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



# **24.7&#x20;**`pager_deploy_page()`**：最重要的安全临界区**

下面这段源码非常值得反复阅读：

`core/arch/arm/mm/tee_pager.c`

```
static void pager_deploy_page(
    struct tee_pager_pmem *pmem,
    struct vm_paged_region *reg,
    vaddr_t page_va,
    bool clean_user_cache,
    bool writable);
```

这里最重要的不是语法，而是操作顺序。

## **24.7.1 第一阶段：恢复内容**

源码使用 `pmem->va_alias`：

```
if (fobj_load_page(
        pmem->fobj,
        pmem->fobj_pgidx,
        va_alias)) {
    panic();
}
```

此时通过 Alias VA 操作物理页。

真正执行代码或让 User TA 访问的目标 VA 尚未被正式发布为可用。

对于 RO Backing Object，`load_page` 还会执行完整性校验。

如果校验失败，不能让这个页面继续执行。

这是页面内容的 **Authenticity/Integrity Before Visibility** 约束。

## **24.7.2 第二阶段：应用 Memory Permission**

不同 Region Type 有不同语义：

| Region Type              | 目标行为                |
| ------------------------ | ------------------- |
| `PAGED_REGION_TYPE_RO`   | 只读，可按 Region 权限允许执行 |
| `PAGED_REGION_TYPE_RW`   | 可按需写入，并追踪 Dirty 状态  |
| `PAGED_REGION_TYPE_LOCK` | 装载后固定驻留，直到明确释放      |

对于 RO Page，加载完成后还需要撤销 Pager Alias Mapping 的写权限，避免通过这个 Alias 绕开普通 RO Mapping 的写保护。

对于 RW Page，则必须正确维护 Dirty Flag。

对于 Locked Page，还需要将 PMEM 放入固定驻留队列。

这些行为均可从源码的 `pager_deploy_page()` 类型分支中找到。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **24.7.3 第三阶段：Executable Page 的 Cache Maintenance**

这是 Arm/RISC-V 移植中很容易出错的部分。

假设 CPU 通过数据访问路径将一段新指令写入物理 Frame。

但 Instruction Cache 仍然保存该物理地址以前的指令内容。

那么：

```
Physical Frame:
    New Verified Code

Instruction Cache:
    Old Stale Instructions
```

即使 Page Table 已经正确更新，CPU 也未必立即获取到正确指令。

所以，建立 Executable Mapping 时必须考虑：

- Data Cache 中新写入内容的可见性。
- Instruction Cache 中可能存在的陈旧指令。
- Page Table 更新与 TLB 失效。
- 不同 CPU 之间的同步。

v4.11.0 Arm `pager_deploy_page()` 使用一段非常值得研究的两阶段映射：

```
Restore Code through Alias
        |
        v
Install Temporary Non-executable Mapping
        |
        v
Data Cache Maintenance
        |
        v
Instruction Cache Invalidation
        |
        v
Install Final Executable Mapping
```

源码对应：

```
tblidx_set_entry(... temporary attributes ...);
tblidx_tlbi_entry(...);

dcache_clean_range_pou(...);
icache_inv_range(...);  /* 或 user range 版本 */

tblidx_set_entry(... final attributes ...);
tblidx_tlbi_entry(...);
```

其中还包括针对 User TA 的 I-Cache 处理分支。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



为什么先建立 Non-executable Mapping？

因为执行指令与修改指令内容之间不能存在一个未受控制的窗口。

我们想要的顺序是：

\\[ \text{Verified Content} \rightarrow \text{Cache Visibility} \rightarrow \text{Executable Permission} \\]

而不是先让 CPU 执行，再尝试修复 Cache。

### **与 RISC-V 的关系**

在 RISC-V 平台上，可以把同一个问题转换为：

- `sfence.vma` 解决什么？
- `fence.i` 解决什么？
- 两者能否互相替代？
- 如果另一个 Hart 可能运行新装载的代码，是否只在当前 Hart 执行 `fence.i` 就足够？
- 在 Supervisor Domain 与其他安全执行域之间，是否还有额外的地址翻译与隔离状态需要同步？

基本原则是：

**Translation Synchronization 和 Instruction Synchronization 是两件不同的事。**

`SFENCE.VMA` 处理地址转换相关同步；`FENCE.I` 处理当前 Hart 指令获取与先前数据写入之间的可见性。跨 Hart 的 I-Cache 同步还需要符合平台支持的远程同步机制及其规定。

不能简单把 Arm 的 `TLBI + ICache Invalidate` 替换成一个 `sfence.vma`，然后认为整个 Pager 移植已经完成。

# **24.8 Hidden Pages：为什么 OP-TEE 主动制造 Page Fault？**

这里有一个设计思想特别有意思。

通常我们认为，Page Fault 是一种应该尽量避免的异常。

但 OP-TEE Pager 会有意识地把一些仍然驻留的页面设为不可访问，从而让下一次访问再次进入 Pager。

在 v4.11.0 中：

```
#define TEE_PAGER_NHIDE (tee_pager_npages / 3)
```

`tee_pager_hide_pages()` 遍历一定数量的普通物理页候选，并在满足条件时：

```
pmem->flags |= PMEM_FLAG_HIDDEN;
pmem_unmap(pmem, NULL);
```

注意这里没有立即抹除 Frame 的内容，也没有必然执行 `save_page()`。

因此：

```
Before Hide

VA_A → PA_P
PA_P contains FOBJ_X Page 3
```

Hide 之后：

```
VA_A → Invalid
PA_P still contains FOBJ_X Page 3
```

再次访问 VA_A：

```
Translation Fault
       |
       v
tee_pager_unhide_page()
       |
       v
Restore Mapping
       |
       v
Execution Resumes
```

由于 PMEM 中仍有正确内容，这种情况下不需要完整的 Backing Store Load。

相关逻辑直接位于 `tee_pager_hide_pages()` 和 `tee_pager_unhide_page()`。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **24.8.1 为什么使用 Hidden Pages？**

它的一个主要作用是给 Pager 提供对页面近期访问情况的间接观察能力。

如果一个 Page 一直不被访问，那么它被 Hide 之后也不会产生新的访问事件。

相反，活跃页面被 Hide 后，会较快触发 Fault 并重新变为可访问。

Pager 因而能够区分近期重新被访问的页面与相对不活跃的页面，并调整替换候选的相对顺序。

这是类似 Reference Sampling 的思想。

它不需要在每次普通 Memory Access 时执行软件回调。

## **24.8.2 Hidden Page 的成本**

Hidden Page 并不是零成本。

可能付出：

- 额外的 Translation Fault。
- Exception Entry/Exit。
- Pager Lock Contention。
- PTE Update 和 TLB Invalidation。
- 多核间同步。
- 因频繁重新访问造成的性能波动。

因此，它体现了一种经典权衡：

> 通过人为制造少量 Fault，换取对 Working Set 活跃程度的观察，从而减少更昂贵的真实 Page Reload。

但是这是否划算，取决于：

- Working Set 大小。
- Physical Page Pool 大小。
- Fault 的成本。
- Backing Store 的访问成本。
- CPU 数量和竞争程度。

不能只凭算法设计推断性能一定提升。

在 Staff Engineer 级的分析中，我们应该通过数据来评价这种策略。

# **24.9 Read-Only Page 与 Read/Write Page 的安全机制**

这是整章的另一个核心。

两种页面必须采用不同的 Backing Store 语义。

## **24.9.1 RO Page：Integrity Verification**

对于只读的 Kernel Pageable Code：

```
Trusted Metadata:
    Hash(Page 0)
    Hash(Page 1)
    Hash(Page 2)
       ...

Backing Store:
    Page 0
    Page 1
    Page 2
       ...
```

Page Fault 时：

```
Read Backing Page
       |
       v
Copy to Secure Frame
       |
       v
SHA-256
       |
       v
Compare against Trusted Hash
       |
       +-- Match → Publish Mapping
       |
       +-- Fail  → Do Not Execute
```

`core/mm/fobj.c` 中实际包含：

```
static TEE_Result rop_load_page_helper(
    struct fobj_rop *rop,
    unsigned int page_idx,
    void *va)
{
    const uint8_t *hash =
        rop->hashes + page_idx * TEE_SHA256_HASH_SIZE;

    const uint8_t *src =
        rop->store + page_idx * SMALL_PAGE_SIZE;

    /* 省略断言 */
    memcpy(va, src, SMALL_PAGE_SIZE);

    return hash_sha256_check(
        hash, va, SMALL_PAGE_SIZE);
}
```

这是 4.11.0 中可以直接找到的实现。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **这里真正的安全前提是什么？**

不是“使用 SHA-256 就一定安全”。

而是：

**用于验证的 Hash Metadata 必须来自可信、经过认证的映像。**

如果攻击者能够同时任意修改：

```
Page Content
Page Hash
```

那么攻击者完全可以替换代码并重新计算 Hash。

所以必须沿着信任链分析：

```
Authenticated Boot Image
        |
        v
Trusted Pageable Hash Metadata
        |
        v
Untrusted / Less Trusted Backing Store
        |
        v
Per-page Integrity Check
        |
        v
Executable Page
```

也就是说：

**Pager 的页面完整性不是 Secure Boot 的替代品，而是可信启动结果向运行时按需装载过程的延伸。**

另外，RO Page 本身通常不需要保密。

因为相同的 OP-TEE Binary 可能本来就不是加密格式。

但“无需保密”不等于“无需保证内容真实”。

## **24.9.2 RW Page：Confidentiality + Integrity**

RW Page 的问题更复杂。

假设 TA 的 Heap Page 当前包含：

```
Session Key
Application State
Intermediate Crypto Result
```

当它被换出到可被 Normal World 观察的 Backing Store 时，简单复制明文显然有安全风险。

即使使用 SHA-256 保护完整性，也不能保证 Confidentiality。

所以 RW Paging 需要具备：

- Encryption。
- Authentication。
- Freshness / IV or Nonce Management。
- 正确的写回和恢复顺序。

OP-TEE 4.11.0 的 `fobj.c` 中，RW Page 使用内部 AES-GCM 机制：

```
rwp_save_page(...)
    -> internal_aes_gcm_enc(...)

rwp_load_page(...)
    -> internal_aes_gcm_dec(...)
```

而首次尚未保存过的页面可以按零初始化语义恢复。

源码中还维护了每页对应的 IV/Counter 与 Authentication Tag。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **RW Page 的典型生命周期**

```
First Page Fault
       |
       v
Zero Initialize Page
       |
       v
TA Reads / Writes
       |
       v
Mark Dirty
       |
       v
Eviction
       |
       v
AES-GCM Encrypt + Authenticate
       |
       v
Store Ciphertext and Metadata
       |
       v
Later Page Fault
       |
       v
AES-GCM Verify + Decrypt
       |
       v
Restore Mapping
```

这是与 RO Paging 最大的区别。

## **24.9.3 为什么 RW Page 需要不断变化的 IV？**

假设同一个 Page 被写回两次：

```
Version 1: Plaintext P1
Version 2: Plaintext P2
```

如果使用相同 Key、相同 IV 重复加密，AES-GCM 的安全性质可能遭到破坏。

因此 OP-TEE 对 RW Page 维护单调推进的页面 IV/Counter 状态，并使用它构造新的 AES-GCM Nonce。

源码中的：

```
state->iv++;
```

就是非常值得注意的一处实现细节。

不过，更重要的是思考：

**IV/Counter 本身必须被正确管理，不能由攻击者随意回退或替换。**

否则即使密文经过认证，也可能无法保证所恢复的是最新状态。

## **24.9.4 Pager 的 Replay Protection 与 Secure Storage 的 Rollback Protection 是一回事吗？**

不是。

这里必须严格区分：

**运行时 RW Page 的 Freshness：** 确保当前 Boot/Runtime Session 内，恢复的页面对应正确的最新 Paging 状态。

**Persistent Secure Storage Anti-Rollback：** 确保设备重启、文件持久化、历史版本重放之后，系统不会接受不应该接受的旧状态。

两者的信任根、生命周期和持久化要求不同。

Pager 的 AES-GCM Key 是运行时随机生成并初始化的，相关状态用于当前运行期间的页面保护；不能把它等同于 RPMB 的可靠单调计数器。

所以：

**OP-TEE Pager 是运行时内存管理与保护机制，不是持久化 Secure Storage System。**

# **24.10 一个隐藏的复杂问题：Pager 自己的 IV/Tag 也可能需要 Paging**

这是我认为非常值得 Staff Engineer 深究的一个问题。

考虑 4 GiB 可分页数据，每页 4 KiB：

\\[ N=\frac{4\text{ GiB}}{4\text{ KiB}}=1,048,576 \\]

如果每页都要保存：

- IV/Counter。
- Authentication Tag。
- Metadata Alignment。

这些元数据也会占用相当多的安全内存。

如果全部放在不可分页 SRAM 中，就会削弱 Pager 减少常驻内存需求的意义。

所以 OP-TEE 支持通过 `CFG_CORE_PAGE_TAG_AND_IV` 相关机制，对 RW Page 的 Tag/IV Metadata 采用进一步的内存管理优化。4.11.0 的源码中包括：

```
pager_iv_region
pager_spare_pmem
make_iv_available()
tee_pager_init_iv_region()
```

以及相应的 `fobj_rwp_paged_iv` 实现。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



这引出了经典的递归依赖问题。

```
需要换出 Data Page A
        |
        v
需要写入 AES-GCM Tag/IV
        |
        v
Tag/IV 所在 Metadata Page 不在内存
        |
        v
需要为 Metadata Page 分配 Frame
        |
        v
但所有 Frame 都已被占用
```

如果没有特别设计，Pager 就可能因为管理自己的 Metadata 而陷入资源依赖循环。

OP-TEE 在相关路径中使用了 Spare PMEM 等机制，处理 IV Metadata Page 可能引起的附加页面分配需求。

这里的抽象问题其实比某个函数更重要：

> 一个管理稀缺资源的系统，如果为了释放资源又必须额外消耗同一种资源，如何保证系统始终能够向前推进？

这是 Memory Allocator、Database Buffer Pool、Filesystem Journal、Network Packet Pool 中都可能出现的共性问题。

设计时需要考虑：

- 必须预留多少 Emergency Resource？
- 是否可以避免递归资源申请？
- 有没有严格的资源获取顺序？
- 当前资源释放能否让后续操作继续进行？
- 发生异常时是否仍然能够维持最小恢复能力？

这也是为什么 Pager 不能简单地设计为一个普通的可阻塞、可递归申请内存的服务。

# **24.11 User TA Paging：与 Core Pager 有什么本质区别？**

传统 Core Paging 主要处理 Kernel 的只读 Pageable Code 和 RoData。

而 User TA Paging 要面对：

- 可写数据。
- 不同 TA 的独立地址空间。
- 动态加载与销毁。
- TA 代码重定位。
- 不同 Session 并发执行。
- TA Context 切换。
- RW Page 的加密写回。
- 动态 Page Table Allocation。

因此其复杂度明显更高。

## **24.11.1&#x20;**`CFG_PAGED_USER_TA`

OP-TEE 支持通过：

```
CFG_PAGED_USER_TA=y
```

启用可选的 User TA Paging 机制。

需要注意，它不是所有平台、所有构建组合都默认支持的功能；应以目标分支的配置约束和实际编译结果为准。

在 v4.11.0 的头文件中，重要接口包括：

```
tee_pager_add_um_region(...);

tee_pager_set_um_region_attr(...);

tee_pager_rem_um_region(...);

tee_pager_rem_um_regions(...);
```

这里再次强调版本差异：旧文档中的 `tee_pager_add_uta_area()`、`tee_pager_set_uta_area_attr()`，不能不经确认就当成 v4.11.0 的接口名称。

4.11.0 的对应接口已经是 `*_um_region` 命名。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **24.11.2 TA Loader 与 Pager 的协作**

假设 `ldelf` 正在加载一个 User TA：

```
TA ELF
   |
   v
Allocate TA Virtual Regions
   |
   v
Prepare FOBJ / Page Backing
   |
   v
Create Initial Mapping
   |
   v
Load Segments / Apply Relocations
   |
   v
Finalize Page Permissions
   |
   v
TA Starts Execution
```

其中最重要的问题：

**Loader 的写入权限和 TA Runtime 的执行权限不能混为一谈。**

例如一个 `.text` Segment：

加载阶段：

```
Needs Writing?
    Yes, because relocation/population may be needed
```

运行阶段：

```
Needs Execution?
    Yes

Needs Writing?
    No
```

所以需要进行权限转换。

在 User TA Paging 模型中，先通过适合加载的权限创建 Region，再通过 `tee_pager_set_um_region_attr()` 完成较严格的运行时权限设置。

这与 W^X（Write XOR Execute）安全原则密切相关。

真正需要审查的是：

- 加载阶段允许哪些临时权限？
- 哪个阶段撤销写入权限？
- 是否存在同时可写且可执行的不必要窗口？
- 改变权限后 TLB 与 I-Cache 是否正确同步？
- 如果 Loader 在中途失败，之前的 Mapping 如何清理？

## **24.11.3 User TA Page Table 为什么需要动态管理？**

Kernel Core 的某些地址空间与 Page Table 可以在启动时建立。

但 User TA 的情况不同。

假设：

```
TA-A:
    32 MiB VA Space

TA-B:
    16 MiB VA Space

TA-C:
    64 MiB VA Space
```

如果每个 TA 的全部 Page Tables 永远常驻，那么即使 TA 暂时不执行，也可能消耗大量安全内存。

OP-TEE 使用 Page Table Cache 管理 TA 所需的 Translation Tables，并根据实际执行和映射需求分配、释放或缓存。

4.11.0 的 `core/mm/pgt_cache.c` 也强调：可用 Page Table 的数量受到限制，多个 Thread 共享相关资源；资源不足时需要释放部分已持有的 Page Table，再等待重新分配，以改善执行机会与进展性。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这里需要区分两个层次：

```
Physical Data Page
    |
    | 保存 TA Code / Data
    v
Pager PMEM

Page Table Page
    |
    | 保存 PTE
    v
PGT Cache / Pager-allocated Locked Memory
```

两者都是物理内存消费者，却管理完全不同的东西。

**Data Page Reclaim 和 Page Table Reclaim 不是同一个生命周期。**

## **24.11.4 Page Table 回收之后，Pager 如何保持正确？**

假设 TA-A 的某些 Data Pages 仍在物理池中。

但是 TA-A 暂时不再运行，其 Page Table 被收回。

此时：

```
TA-A FOBJ
    |
    +-- Page 0 → Physical Frame P0
    +-- Page 1 → Physical Frame P1

TA-A Page Table:
    Freed / Reassigned
```

如果 Pager 仍保存指向已被释放或复用 Page Table 的引用，那么下一次更新 Mapping 时，就可能误操作其他 TA 的 Page Table。

因此回收 Page Table 时，需要先通知 Pager：

```
tee_pager_pgt_save_and_release_entries(...)
```

使 Pager 清理对应的映射关系，再释放相应的 Page Table 资源。

同时，Region 移除时必须处理缓存的 Page Table Entry，避免旧地址映射在以后被意外复用。

这部分正是 `pgt_cache`、`vm` 和 `tee_pager` 三个子系统最容易产生隐藏耦合的地方。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



# **24.12 SMP、TLB、Cache 与 Pager 的一致性问题**

在单核系统中，Pager 的主要挑战是生命周期与内容恢复。

进入 SMP 之后，挑战变成：

**多个 CPU 可能同时观察、执行、修改或回收同一个 Physical Page。**

## **24.12.1 为什么 Pager Lock 不足以保证正确性？**

假设：

```
CPU0:
    Acquire Pager Lock
    Remove PTE_A
    Reuse Frame P for Page B
    Release Pager Lock
```

看起来操作都在 Spinlock 保护下。

但 CPU1 可能并没有获得 Pager Lock。

它只是正常执行：

```
value = *(volatile uint32_t *)VA_A;
```

如果 CPU1 的 TLB 仍然保留：

```
VA_A → PA_P
```

那么 CPU1 可能直接通过陈旧 TLB 访问 Frame P。

这时，即使 CPU0 修改了内存中的 PTE，仍无法单纯依靠 Spinlock 阻止 CPU1 使用旧转换。

因此需要两个独立的同步机制：

1. **Software State Synchronization：** Pager Lock 保证 Metadata、Physical Frame Ownership、PTE 修改序列等软件状态一致。
2. **Hardware Translation Synchronization：** TLB Invalidation、必要的 Barrier、CPU 间同步，保证硬件不会继续使用已撤销的旧映射。

简而言之：

> Spinlock 保护内核数据结构；TLB Synchronization 保护 CPU 对地址转换状态的观察。

两者不能互相替代。

## **24.12.2 一个错误的页面替换顺序**

考虑下面的操作：

```
CPU0                          CPU1

PTE_A = Invalid
                               |
                               | TLB still contains A → P
                               |
Copy Page B into P
                               |
                               | Read VA_A
                               | Get Page B data
```

这就造成了严重的隔离错误。

正确的架构约束应是：

**在 Frame P 被重新分配并写入其他安全对象的数据之前，必须确保所有可能通过旧映射访问 P 的 CPU 都不再能使用该映射。**

这一约束可能需要：

- PTE Invalidation。
- Hardware Memory Ordering。
- TLB Shootdown 或适用的 Broadcast TLBI。
- 等待必要的同步完成。
- 再重用 Physical Frame。

实际如何实现，必须根据 CPU Architecture、TLB Shareability Domain、ASID 规则和平台配置来确定。

在 OP-TEE 4.11.0 Arm Pager 中，`pmem_unmap()` 通过 `tblidx_tlbi_entry()` 完成相关 TLB 维护；对于 User TA Mapping，该辅助函数还会根据 Context 选择相应 ASID 范围。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **24.12.3 ASID 对 Pager 为什么很重要？**

假设：

```
TA-A:
    VA 0x4000_0000 -> PA_A

TA-B:
    VA 0x4000_0000 -> PA_B
```

两个 TA 使用相同 Virtual Address，但属于不同 Address Space。

如果错误地只依据 VA 执行某些缓存维护或复用 ASID，就可能造成：

- TLB Entry 错误关联。
- 跨 TA 地址转换污染。
- 旧 Mapping 被重新访问。
- Page Reclaim 时漏掉必要的同步。

因此 Pager 在更新 User TA Page Table 时，必须知道该 Page Table 属于哪个 Context/ASID。

特别是 ASID Reuse 时，还需要保证旧的地址转换不被错误地带入新 Context。

这也是为什么 `struct pgt` 及其 Context 关联，不只是一个用于查找 PTE 的便利字段。

它承载了地址空间身份。

## **24.12.4 CPU 执行指令与 Page Eviction 能同时发生吗？**

这是一个很容易产生误解的问题。

假设 CPU1 正在运行某个已经映射的 Kernel Code Page。

CPU0 能否立即将这个 Page 回收？

在架构上，不能仅靠软件看到“这个 Frame 现在可以被选择”为依据。

必须保证：

- CPU1 不会继续使用已经撤销的旧映射。
- CPU1 在必要时能安全地重新 Fault 并恢复页面。
- 当前正在执行的异常入口与关键代码不会依赖该被回收页面。
- Cache/TLB 同步满足架构规范。
- 不会在缺页恢复过程中发生不可处理的嵌套异常。

这也是为什么 Unpaged Code 的划分非常关键。

**Pager 需要保证自身和必要的异常处理路径始终可执行，而不是保证所有普通 Kernel Code 永远都不被回收。**

# **24.13 Pager 的失败处理、性能与实时性**

## **24.13.1 缺页失败不一定只有一种结果**

假设发生 Page Fault，可能出现：

| 失败类型                  | 本质问题               | 处理方向              |
| --------------------- | ------------------ | ----------------- |
| VA 不属于有效 Region       | 非法访问               | 拒绝修复，走异常终止路径      |
| Region 存在但权限不足        | 访问控制失败             | 拒绝权限升级            |
| Backing Page Hash 不匹配 | 内容完整性失败            | 禁止发布可信映射          |
| RW Page AEAD Tag 失败   | 数据真实性/完整性失败        | 禁止恢复污染数据          |
| 无可用 PMEM              | 资源耗尽               | 受控失败或 Panic，取决于路径 |
| Pager 再次递归 Fault      | Non-faulting 约束被破坏 | 通常是严重内核错误         |
| PGT Cache 不足          | Page Table 资源竞争    | 释放、等待或按实现策略处理     |
| 错误 TLB/Cache 同步       | 执行与映射不一致           | 可能导致安全漏洞或难复现的故障   |

4.11.0 的 Pager 对某些无法恢复的内部错误采用 Panic。例如没有可用 PMEM，或者页面内容恢复失败。

这里不应泛化为“所有 Pager Error 都只会终止当前 TA”。

因为用户态访问错误、内核内部一致性错误、存储完整性失败的安全后果并不相同。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



## **24.13.2 一个简单的性能模型**

一次 Page Fault 的开销可以分解为：

\\[ T\_{fault} = T\_{exception} +T\_{lock} +T\_{victim} +T\_{writeback} +T\_{load} +T\_{verify} +T\_{cache} +T\_{tlb} +T\_{return} \\]

其中各项并不是每次都会出现。

例如：

**Hidden Hit：**

主要需要 Exception、Lock、PTE Restore 和同步。

**RO Miss：**

需要寻找/回收 Frame，读取页面，执行 Hash Verify，建立 Mapping。

**Dirty RW Miss：**

可能同时需要旧 Page 的 AES-GCM Writeback、新 Page 的认证解密，以及 Tag/IV 元数据管理。

因此，同样是一次 Page Fault，其 Worst-case Latency 可能差别很大。

## **24.13.3 为什么 Pager 可能造成性能抖动？**

假设一个安全服务：

```
TA Invoke
   |
   +-- Crypto Algorithm A
   |
   +-- Storage Service
   |
   +-- Certificate Parser
   |
   +-- Crypto Algorithm B
```

如果每个模块使用不同的 Pageable Code Page，且 Physical Pool 很小：

```
A Pages loaded
   |
   v
Storage Pages loaded, A evicted
   |
   v
Parser Pages loaded, Storage evicted
   |
   v
B Pages loaded, Parser evicted
```

下一次调用又需要重新加载前面的代码。

这就是 Working Set 大于 Resident Page Pool 时可能发生的频繁置换现象。

在内存管理理论中，可以将其理解为 Thrashing。

因此，即使平均 Fault Latency 看起来不高，也必须检查：

- Fault Rate。
- 真正的 Page Reload 次数。
- Dirty Writeback 次数。
- Hidden Page Hit。
- Pager Lock Contention。
- 尾延迟，例如 P99、P99.9。

特别是某些具有较严格响应要求的 Trusted Service，不能只根据平均延迟判断 Paging 策略是否适合。

## **24.13.4 OP-TEE 提供哪些 Pager Statistics？**

v4.11.0 Arm Pager 的统计代码中可以看到：

```
tee_pager_get_stats(...);
```

在 `CFG_WITH_STATS` 配置下，还维护：

```
ro_hits
rw_hits
hidden_hits
zi_released
npages
npages_all
```

其中部分 Counter 在获取统计值后会被重置，因此在设计性能实验时，需要先理解每项数据的语义，不能把它们直接当成永不清零的累计总数。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **推荐的性能实验**

选择同一组确定性的 TA 操作，构造不同的 Working Set：

| 场景 | 工作集               | 重点观察                     |
| -- | ----------------- | ------------------------ |
| A  | 远小于 Page Pool     | Warm-up 后 Fault 是否下降     |
| B  | 接近 Page Pool      | Hidden Hit、替换开销          |
| C  | 明显超过 Page Pool    | Page Reload、Latency Tail |
| D  | 并发执行多个 TA         | Pager Lock Contention    |
| E  | 大量 RW Dirty Pages | AES-GCM Writeback Cost   |

最有价值的不是绝对性能数值，而是能否解释不同场景下每一类 Fault 和开销为什么发生变化。

# **24.14 从 Arm Pager 迁移到 RISC-V，需要做什么？**

这里需要特别说明一个事实。

**在 OP-TEE 4.11.0 上游源码中，本章分析的完整 Pager 路径属于 Arm 实现，不能认为 RISC-V Backend 已具备同等能力。**

我检查了 RISC-V 4.11.0 的 `core/arch/riscv/kernel/abort.c`：其中虽然能够将 Translation Fault 等识别为 Page Fault，但对应的 `abort_handler()` 仍将这类用户态 Fault 走向 TA Panic，将不可恢复的内核 Page Fault 走向 Core Panic，而没有调用 Arm 风格的 `tee_pager_handle_fault()`。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



因此，如果以后要为 RISC-V 实现真正的 Pager，不能只移植一个 `tee_pager.c`，还必须建立完整的体系结构契约。

## **24.14.1 RISC-V Page Fault 分类**

需要明确区分：

- Instruction Page Fault。
- Load Page Fault。
- Store/AMO Page Fault。
- Page Table Permission Fault。
- Access Fault。
- PMP/系统级保护导致的访问失败。
- A/D Bit 的处理。
- 错误的 Address Space Context。

例如一次 RISC-V Page Fault：

```
scause = Instruction Page Fault
sepc   = Faulting Instruction PC
stval  = Faulting VA
```

Pager 不应该仅根据 `stval` 位于某个范围内就盲目补页。

它还要判断：

```
Is this a valid pageable region?
Does the fault context permit recovery?
Is the access type allowed?
Is the page already resident?
Is the backing object alive?
Can recovery occur without recursive fault?
```

只有这些条件成立，才能尝试修复。

## **24.14.2 RISC-V Address Translation Synchronization**

对于 Sv39/Sv48，必须正确处理：

- Leaf PTE 的有效性与权限。
- PTE Update 的 Ordering。
- `SFENCE.VMA` 的使用范围。
- ASID-specific Synchronization。
- Remote Hart TLB Shootdown。
- Instruction Cache Synchronization。
- Page Table Page 的生命周期。

同时，要考虑 RISC-V 上层 Firmware 与 Secure Domain 设计是否增加了额外的翻译、权限或状态同步要求。

对于你后续涉及的 SMMPT/Domain Switch，尤其要避免一个常见错误：

**CPU MMU 映射更新完成，不代表系统级内存权限和所有设备访问权限也已经完成同步。**

但也不能反过来把 SMMPT 更新直接当成 Pager 每次 Page Fault 的必经步骤。是否需要更新系统级保护，取决于 Domain/Memory Ownership 架构，而不是单纯因为某个 VA 恢复了 PTE。

## **24.14.3 一个合理的 RISC-V Pager 设计分层**

```
Architecture-Neutral Pager Concepts
    |
    +-- Region / FOBJ
    +-- Physical Page Ownership
    +-- Page Replacement Policy
    +-- Backing Store Operations
    +-- Integrity / AEAD
    +-- Memory Lifetime
    |
    v
RISC-V Architecture Backend
    |
    +-- Trap / Fault Decode
    +-- PTE Update
    +-- satp / ASID Context
    +-- SFENCE.VMA
    +-- Cross-Hart Shootdown
    +-- FENCE.I / Remote I-Cache Sync
    +-- Cache / Memory Ordering
    |
    v
Platform Security Backend
    |
    +-- Physical Secure Memory
    +-- Domain / PMP / System Firewall
    +-- Optional SMMPT / IOMMU
    +-- Protected Backing Store
```

这是我建议研究 RISC-V Pager 时采用的架构分层，并非声称上游已经存在这样一套完整的可复用实现。

这样可以避免把某个 SoC 的安全硬件策略和 Pager 的通用内存管理策略过度耦合。

# **24.15 Pager 修改影响分析：Maintainer 必须检查什么？**

假设你接到一个任务：

> 优化 OP-TEE Pager 的 Physical Page Replacement Policy，减少频繁 Page Fault 造成的性能下降。

一个初级工程师可能会直接修改：

```
TAILQ_FIRST(&tee_pager_pmem_head);
```

附近的 Victim Selection 代码。

但 Staff Engineer 应该先建立一张影响矩阵。

| 影响维度            | 要检查的内容                | 潜在风险                      |
| --------------- | --------------------- | ------------------------- |
| PMEM Ownership  | Frame 是否仍属于某个 FOBJ    | 跨对象数据污染                   |
| Hidden Page     | 新策略是否仍正确维护访问采样        | 性能下降、状态错误                 |
| Dirty Page      | Eviction 前是否完整保存数据    | 数据丢失                      |
| FOBJ Lifetime   | Region 销毁与缓存 PMEM 的关系 | Use-After-Free            |
| Alias Mapping   | 加载时是否提前暴露内容           | 执行未认证代码                   |
| Page Table      | 是否撤销所有旧映射             | Stale Mapping             |
| TLB             | 是否正确进行跨 CPU 同步        | 跨域访问或数据泄露                 |
| Locked Page     | 是否错误地回收 Pinned Frame  | Pager Deadlock            |
| IV/Tag Metadata | 是否保留足够的恢复资源           | 递归缺页或无法写回                 |
| Performance     | Fault Rate 和尾延迟是否下降   | Thrashing、Lock Contention |

这说明一个简单的 Page Replacement 优化，实际可能影响：

```
Pager
  |
  +-- FOBJ
  +-- User TA VM
  +-- Page Table Cache
  +-- Crypto / AES-GCM
  +-- Physical Memory Allocator
  +-- Architecture Cache/TLB
  +-- Thread / Exception
```

## **我建议记录的十个 Pager Invariants**

这部分适合直接放入你的 OP-TEE Kernel 知识库。

| ID     | 安全或正确性不变量                                 |
| ------ | ----------------------------------------- |
| INV-01 | Pager Recovery 所需的代码、栈和关键数据在执行期间必须始终可访问   |
| INV-02 | Frame 的内容身份必须与其 FOBJ/Page Index 一致        |
| INV-03 | 新页面在内容准备好并通过认证之前，不允许通过最终权限被访问或执行          |
| INV-04 | Frame Reuse 前必须撤销所有旧映射并完成必要的硬件同步          |
| INV-05 | Dirty RW Page 不能在尚未正确保存时被静默覆盖             |
| INV-06 | Page Content 和其完整性/认证元数据必须处于一致状态          |
| INV-07 | Pinned Page 在仍有合法使用者时不得进入普通 Victim Pool   |
| INV-08 | FOBJ、Region、PGT 和 PMEM 的生命周期关系必须始终有效      |
| INV-09 | Pager 必须保持前进性，不能因锁、栈或元数据造成不可恢复的递归资源依赖     |
| INV-10 | Page Fault Recovery 不得赋予原 Region 未授权的访问权限 |

可以看出，Pager 的安全性并不取决于某一种算法是否足够强。

它依赖多个子系统同时维持一组一致的不变量。

# **24.16 实验与源码研究路线**

建议把本章实验分成三个等级。

## **Lab 1 — 建立 Pager 的源码调用图**

**目标：** 不借助简化教程，能够沿真实源码解释一次 Page Fault。

源码路径：

```
optee_os/
├── core/arch/arm/kernel/abort.c
├── core/arch/arm/mm/tee_pager.c
├── core/mm/fobj.c
├── core/mm/pgt_cache.c
├── core/include/mm/fobj.h
└── core/include/mm/tee_pager.h
```

建议按照这个顺序阅读：

```
abort_handler()
    |
    v
tee_pager_handle_fault()
    |
    +-- tee_pager_unhide_page()
    |
    +-- pager_update_permissions()
    |
    +-- pager_get_page()
            |
            +-- pmem_unmap()
            |
            +-- fobj_save_page()
            |
            +-- pmem_assign_fobj_page()
            |
            +-- pager_deploy_page()
                    |
                    +-- fobj_load_page()
                    |
                    +-- Cache Maintenance
                    |
                    +-- PTE Update
                    |
                    +-- TLB Synchronization
```

实验验收：

能够画出三条不同的 Fault Path：

1. Hidden Page Fault。
2. RO Page Miss，需要完整性验证。
3. RW Page Write Permission Fault。

不要把它们混为同一条执行流程。

## **Lab 2 — QEMU + GDB 动态跟踪**

**目标：** 用实际运行状态验证对源码的理解。

在支持 Pager 的 Arm 平台配置上启用 `CFG_WITH_PAGER=y`，并根据构建配置启用 Debug Symbols、Trace 和可用的统计选项。

在 GDB 中可以尝试设置：

```
break tee_pager_handle_fault
break pager_get_page
break pager_deploy_page
break tee_pager_unhide_page
break pmem_unmap
break fobj_save_page
break fobj_load_page
```

注意部分符号是 `static` 函数；调试优化等级和符号可见性会影响断点设置。

建议观察：

- `ai->va` 和 Fault PC。
- Fault 是否来自 User Mode。
- 当前 Region Base/Size。
- `pmem->fobj` 和 `fobj_pgidx`。
- `pmem->flags`。
- `pmem->va_alias`。
- 目标 PTE 修改前后的状态。
- 当前物理页队列头尾。
- Pager Stats 变化。

要实现这一实验，不能仅靠普通 Linux 用户态的 `gdbserver`，因为目标是 Secure Kernel。应使用支持安全侧 CPU 调试的 QEMU/GDB 通道，并确认编译配置确实包含 Pager。

## **Lab 3 — 设计一个 Page Reclaim Fault Injection Test**

**目标：** 验证异常路径，而不是只证明正常运行成功。

选择一个可控的实验性 Pageable Region，在测试环境中分别模拟：

| Case | 注入行为                  | 预期                        |
| ---- | --------------------- | ------------------------- |
| 1    | RO Page 内容被修改         | Hash Verification Failure |
| 2    | RW Page Ciphertext 损坏 | AEAD Verification Failure |
| 3    | 多核同时请求同一 Page         | 不产生重复的错误 Residency        |
| 4    | Dirty Page 被选为 Victim | 正确 Save，再释放               |
| 5    | FOBJ Region 被销毁       | 不再保留可被误用的旧映射              |
| 6    | Page Table 被回收并复用     | 旧 TA Mapping 不可泄漏         |
| 7    | 工作集大于 Page Pool       | 能观测置换、无异常状态污染             |
| 8    | Pager 所需资源不足          | 受控错误，不执行未经验证的内容           |

这些测试应在可重启的 QEMU 或专用测试环境中进行，尤其是破坏 Backing Store 和构造内核 Panic 的场景。

# **24.17 Staff Engineer 级面试与架构思考题**

本章安排 **12 道综合题**。

这些题不是为了考察函数名或寄存器位的记忆，而是检验你是否真正理解 Pager 背后的资源管理、并发、安全与系统设计思想。

每道题给出场景、需要回答的问题，以及参考分析方向。

## **Question 1 — 为什么不能简单把整个 OP-TEE Kernel 都变成 Pageable？**

**场景：**

一位工程师认为，既然 Pager 可以按需加载代码，那么应该尽可能将 Kernel Code、Data、Stack 全部设为 Pageable，以进一步节省安全 SRAM。

你作为架构负责人，是否同意？

**参考分析：**

不能直接同意。

首先，需要区分普通 Kernel Code 与 Pager Recovery Critical Path。

Pager 自身、Exception Entry、必要的 Locking、Crypto Verification、部分栈和 MMU 操作必须保证可用。

其次，是否可分页还取决于执行上下文。

例如一个函数如果能够在：

```
Interrupt Context
Pager Lock Held
Early Boot
Fatal Exception Recovery
```

中执行，那么它的可分页性必须经过更严格的审查。

再次，资源节省不是无成本的，越大的 Pageable Working Set 可能意味着更频繁的 Fault 和更高的尾延迟。

**高水平答案应该能建立一个 Non-faulting Dependency Graph，而不是简单回答“Pager 不能分页自己”。**

## **Question 2 — 两个 CPU 同时 Fault，同一页面会加载两次吗？**

**场景：**

CPU0 和 CPU1 几乎同时访问一个尚未映射的 RO Page。

假设 CPU0 先获得 Pager Lock，完成 Load 和 Mapping，然后释放锁。

CPU1 之后进入 Pager。

请设计完整的并发处理协议。

**参考分析：**

需要考虑三个阶段：

**进入 Lock 之前：** 两个 CPU 都可能已经产生 Fault。

**获得 Lock 之后：** 必须重新检查 Region、PTE、PMEM 和访问权限，不能沿用产生 Fault 时的旧判断。

**恢复之后：** 必须保证映射更新的硬件可见性。

正确实现可以避免无意义的重复加载。

但还要考虑 CPU1 发生的到底是 Translation Fault、Permission Fault，还是由于其他 CPU 更新 PTE 后出现的时序差异。

**加分点：** 解释为什么 Spinlock 和 TLB Synchronization 分别解决不同的问题。

## **Question 3 — Pager 正在回收一个 CPU 正在执行的代码页**

**场景：**

CPU0 选择 Frame P 作为 Victim。

CPU1 当前正在执行使用 Frame P 的代码。

CPU0 准备把 Page B 的内容加载到 Frame P。

如何保证 CPU1 不会执行错误指令？

**参考分析：**

首先，不是通过简单检查 CPU1 的 PC 是否在某个 VA Range 内来解决问题。

关键是正确的 Mapping Revocation 与执行同步机制。

必须证明：

- 旧映射已经撤销。
- 旧 TLB Translation 不再可用。
- 相关同步满足目标 ISA 的执行模型。
- 必要的 Unpaged Exception Path 可以安全处理后续 Fault。
- Frame 可以在正确的同步点后复用。

还要考虑已经取入 Pipeline 或 Instruction Cache 的指令，以及目标架构对失效、同步和执行的保证。

**加分点：** 能区分软件上看起来“已经解除映射”和硬件上“已经不能继续利用旧映射”。

## **Question 4 — 为什么 Dirty Page 第一次写入需要 Permission Fault？**

**场景：**

TA 的 RW Page 已经正确恢复到 Physical Frame。

Pager 却没有立即赋予 Write Permission，而是先用 Read-Only Mapping。

这不是增加一次没有必要的 Fault 吗？

**参考分析：**

这是 Dirty Tracking 的一种实现方式。

Page 最初可以被视为 Clean。

第一次写入产生 Permission Fault 后：

```
Verify Write Allowed
    |
    v
Mark PMEM Dirty
    |
    v
Grant Write Permission
```

这样只有确实被修改的 Page 才需要在回收时执行 Save。

但是，这种优化也有成本。

如果某个 Page 每次加载后几乎必然被写入，那么先映射成只读可能带来额外 Fault。

进一步还要考虑：

- 多个 Region 对同一 Frame 的共享。
- Dirty State 是 Frame-level 还是 Mapping-level。
- 修改权限时的 TLB 同步。
- 是否能利用架构的 Dirty Bit 机制替代软件 Permission Fault。

**加分点：** 给出什么时候软件 Dirty Tracking 比硬件 Dirty Bit 更适合，以及如何验证架构和软件状态的一致性。

## **Question 5 — 如果攻击者可以修改 Backing Store 和 Hashes，SHA-256 是否还有效？**

**场景：**

某个安全设计把 Pageable Code 和所有 Page Hash 都放到了 Normal World 可写的 DDR 中。

Page Fault 时，OP-TEE 对每页进行 SHA-256 校验。

这样的设计是否安全？

**参考分析：**

仅有 SHA-256 并不安全。

如果攻击者控制：

```
Page Content
Page Hash
```

那么他可以同时替换二者。

Hash 只能证明内容与提供的 Hash 一致，不能自动证明 Hash 本身来自可信发布者。

真正需要的是 Authenticated Boot/Load Chain 对 Hash Metadata 的可信绑定。

此外还要考虑：

- TOCTOU。
- Backing Store 在复制过程中是否可能发生变化。
- 是否仅校验已复制到隔离 Frame 中的数据。
- 验证成功后，最终 Mapping 是否可能被重新污染。

**加分点：** 能给出从 Root of Trust 到 Page Content 的完整安全信任链。

## **Question 6 — 用 AES-GCM 保护 RW Pages 后，能否完全防止 Replay Attack？**

**场景：**

Pager 将 RW Page 通过 AES-GCM 写入 Untrusted DRAM。

攻击者记录了旧 Ciphertext、旧 Tag 和旧 IV。

之后尝试恢复历史版本。

AES-GCM 能否自动阻止它？

**参考分析：**

不能只因为使用 AEAD 就得出能够防 Replay 的结论。

AEAD 验证的是给定 Key/Nonce 及关联输入下的密文真实性与完整性。

如果攻击者可以同时回退所有相关可信 Freshness Metadata，那么旧的、曾经合法的密文可能仍然可以通过认证。

因此需要保护：

- IV/Counter 的正确性。
- Tag Metadata。
- 对应 Page Identity 的绑定。
- 运行时最新状态的可信性。

这里还需要区分 Pager 运行时 Freshness 和持久化 Storage Rollback Protection。

**加分点：** 可以进一步讨论 Nonce Reuse、Metadata Rollback，以及如何通过可信、不可被攻击者同时回滚的状态解决问题。

## **Question 7 — Pager 的 Tag/IV 元数据本身也被分页，如何证明不会死锁？**

**场景：**

一个 Dirty Page 准备 Evict。

但是，为它更新 AES-GCM Tag/IV 的 Metadata Page 也不在内存中。

此时所有普通 Physical Frames 都被占用。

请设计能够保证进展的资源管理方案。

**参考分析：**

需要建立资源依赖图：

```
Evict Data Page
       |
       v
Update Metadata
       |
       v
Need Metadata Frame
       |
       v
Need Free Frame
```

如果没有特殊安排就可能形成循环依赖。

可以通过以下思路解决：

- 预留 Emergency PMEM。
- 强制规定资源获取顺序。
- 避免在持有不可重入锁时触发普通 Fault。
- 保证部分元数据或恢复代码始终驻留。
- 对资源不足提供明确的失败策略。

还要证明最坏情况下的资源数量足够，而不是只在一般测试中没有遇到死锁。

**加分点：** 给出一个简化的资源充足性证明，解释需要预留多少 Frame，以及哪些操作可以嵌套。

## **Question 8 — 如何证明一个新的 Page Replacement Algorithm 更好？**

**场景：**

团队计划将 OP-TEE 当前的队列替换策略修改为更复杂的 CLOCK、CLOCK-Pro 或 Adaptive Replacement Policy。

算法理论上有更高的 Cache Hit Ratio。

是否值得接受？

**参考分析：**

不能仅凭 Cache Hit Ratio 决定。

需要分析：

- Replacement Metadata 的安全内存成本。
- Pager Lock 持有时间。
- 多 CPU Contention。
- Hidden Page Fault 增加的次数。
- Dirty Writeback 数量。
- SHA-256/AES-GCM 成本。
- Cold/Warm Working Set。
- Worst-case Latency。
- 算法的可验证性和安全复杂度。

某些复杂策略可能减少 Backing Store Load，却显著增加 Lock Contention 或 Metadata 维护成本。

还应该考虑对恶意输入的鲁棒性，例如攻击者是否能通过控制访问模式强制制造异常高的 Pager 工作量。

**加分点：** 提出可重复的 Benchmark、Fault Injection 和 Security Regression Plan。

## **Question 9 — Page Table Reclaim 为什么可能造成跨 TA 数据泄露？**

**场景：**

TA-A 退出运行后，其 Page Table 被 Page Table Cache 回收。

随后将同一个 Page Table Page 分配给 TA-B。

工程师只清空了 Page Table Metadata，没有完整处理 Pager 中引用这个 Page Table 的对象。

可能出现什么问题？

**参考分析：**

需要区分：

- Page Table 的生命周期。
- Page Table Page 的物理内存生命周期。
- Pager Region 指向 PGT 的关系。
- PMEM 指向 FOBJ 的关系。
- ASID 与 TLB Entry 的生命周期。

如果 Pager 后续通过旧指针修改已经分配给 TA-B 的 Page Table，可能造成非法映射或权限污染。

所以 Page Table Release 必须与 Pager Mapping Invalidation 配合。

不仅需要清零 Page Table，还需要确保没有有效引用指向已失效的 Page Table，并清理对应硬件地址转换状态。

**加分点：** 能解释 `tee_pager_pgt_save_and_release_entries()`、PGT Cache、ASID 复用之间的设计关系。

## **Question 10 — 假设要为 RISC-V OP-TEE 实现 Pager，你如何设计第一版？**

**场景：**

你的任务是在现有 RISC-V OP-TEE Port 中增加 Core Pager。

管理层要求尽快实现，但你认为不能直接移植 Arm `tee_pager.c`。

请提出分阶段的技术设计与验证路线。

**参考分析：**

我会分五个阶段：

**阶段一：建立最小可恢复 Fault**

选择一个可信的、只读的、预先准备好数据的测试 Region。

证明：

```
Instruction Page Fault
    → Trap
    → Resolve Mapping
    → SFENCE / Instruction Sync
    → Return to Faulting PC
```

**阶段二：实现固定来源的 RO Paging**

加入 Region、FOBJ、PMEM 和可信 Hash Verification。

**阶段三：实现 Page Reclaim**

包括旧映射撤销、跨 Hart 同步、Frame Reuse 与多核测试。

**阶段四：实现 RW Page**

加入 Dirty Tracking、AES-GCM、IV/Tag 状态及资源进展性验证。

**阶段五：实现 User TA Paging**

处理 TA VM、PGT Cache、ASID、Loader、权限变更和完整回归测试。

每个阶段都需要明确安全不变量、性能边界及配置限制。

**加分点：** 解释 RISC-V 的 PTE A/D Bit、`SFENCE.VMA`、`FENCE.I`、跨 Hart 同步以及 SMMPT 应如何划分职责。

## **Question 11 — Page Fault 可以成为一种 Denial-of-Service 攻击吗？**

**场景：**

一个恶意 User TA 或 Normal World Client 能够反复触发合法但代价高昂的 Page Fault。

它无法破坏内存隔离，也无法篡改代码内容。

是否意味着系统不存在安全问题？

**参考分析：**

不是。

Availability 也是安全系统需要考虑的属性。

攻击者可能通过特殊访问模式造成：

- Pager Thrashing。
- Crypto Verification Cost 增长。
- Pager Global Lock 长时间竞争。
- 其他 TA 的 Tail Latency 增大。
- Page Table Cache 资源竞争。
- 物理页池资源压力。

因此要考虑资源配额、隔离策略、限流、优先级与性能上界。

但不能简单在 Pager Lock 内增加可阻塞等待或复杂 Scheduling，否则可能引入新的死锁与进展问题。

**加分点：** 能提出在 TEE 中兼顾 Availability 与小 TCB 的方案，并分析恶意工作负载与正常负载之间的资源隔离。

## **Question 12 — 如何证明一个 Pager Patch 没有引入新的安全漏洞？**

**场景：**

一位工程师提交了一个 Patch，声称它只是优化 `pager_get_page()` 的性能，没有改变功能。

所有 xtest 都通过了，性能也提升了 15%。

你作为 Maintainer，是否直接接受？

**参考分析：**

不能仅依据功能测试和 Benchmark 接受。

首先要明确 Patch 是否改变了：

- Victim Selection。
- PMEM Ownership。
- PTE 修改顺序。
- FOBJ Reference Lifetime。
- Dirty Writeback。
- Alias Mapping。
- Pager Lock 范围。
- TLB/Cache Maintenance。
- IV/Tag 元数据使用。
- Locked Page 资源管理。

然后建立修改前后的状态转换对照，验证关键不变量。

最后设计特定的故障注入与并发测试：

```
Concurrent Fault
Fault during Reclaim
Dirty Page Writeback
Shared FOBJ Mappings
TA Context Destruction
PGT Cache Reuse
Resource Exhaustion
```

还需要证明性能提升不是因为省略了本应执行的安全检查或硬件同步。

**加分点：** 使用明确的 Linearization Point 分析：一次 Page Reclaim 在哪个时刻被认为对其他 CPU 生效？这个时刻之前和之后的访问分别受到什么保证？

# **24.18 本章最终总结**

如果只保留一个核心认识，我希望是：

**OP-TEE Pager 不是“Page Fault 发生后把一页数据复制进来”，而是一个对 Virtual Memory、Physical Frame、Backing Object、Page Tables、内容认证和并发可见性进行统一协调的安全状态管理器。**

它必须同时处理三条独立但互相影响的逻辑：

1\. Content Correctness

FOBJ、Backing Store、Hash、AEAD、Dirty Writeback，保证恢复的是正确内容。

2\. Mapping Correctness

VA、PMEM、PGT、ASID、TLB、Cache，保证内容通过正确的地址、权限和执行状态被访问。

3\. Lifecycle Correctness

Allocation、Pin、Hide、Evict、Release、Reference Count，保证资源在并发和异常情况下不会被错误复用。

这三种 Correctness 只满足其中一种或两种都不够。

例如：

- 内容正确但 PTE 指向错误的 TA，会泄露数据。
- 映射正确但 Page Hash 被攻击者替换，会执行恶意代码。
- 内容与映射都正确，但 Frame 在另一个 CPU 仍访问时就被重用，同样会破坏安全。

因此，真正理解 OP-TEE Pager 的标准是：

**你能够从任意一个 Page Fault、Page Reclaim 或 Page Table Release 场景出发，完整证明内容、映射和生命周期三者在所有相关 CPU 上始终一致。**

### **本章最值得反复阅读的源码**

- [tee_pager.c — Fault、PMEM、Reclaim、TLB](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/arch/arm/mm/tee_pager.c?utm_source=chatgpt.com)
- [fobj.c — RO Hash 与 RW AES-GCM](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/mm/fobj.c?utm_source=chatgpt.com)
- [pgt_cache.c — Translation Table Lifecycle](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/mm/pgt_cache.c?utm_source=chatgpt.com)
- [boot.c — Pager 初始化](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/arch/arm/kernel/boot.c?utm_source=chatgpt.com)
- [RISC-V abort.c — 架构差异](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/arch/riscv/kernel/abort.c?utm_source=chatgpt.com)
- [OP-TEE 官方 Pager Architecture](https://optee.readthedocs.io/en/4.11.0/architecture/core.html?utm_source=chatgpt.com#pager)

我建议这一章的源码实践重点放在 `tee_pager_handle_fault()`、`pager_get_page()`、`pager_deploy_page()`、`pmem_unmap()` 和 `fobj.c` 的 Read/Write Page Operations 上。

它们基本覆盖了 Pager 最关键的执行路径，也最能训练你在修改复杂内核代码时，对资源所有权、跨 CPU 可见性和安全不变量的系统性思考。
