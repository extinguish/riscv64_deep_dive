# RISC-V RDSM Deep Dive

# Chapter 01 — Why RDSM?

## RDSM 的诞生背景、设计动机与核心设计哲学

---

| 项目 | 内容 |
|---|---|
| 所属部分 | PART I — RDSM Architecture & Design Philosophy |
| 本章主题 | Why RDSM? |
| 核心目标 | 理解 RDSM 存在的必然性、架构定位及设计原则 |
| 前置知识 | RISC-V Privileged Architecture、PMP、SMMPT、OpenSBI |
| 源码研究 | OpenSBI Domain Framework、Hart Protection、SBI HSM |
| 实践项目 | Mini-RDSM：从无隔离系统演进到多 Domain 安全系统 |
| 学习难度 | ★★★★☆ |
| 重要程度 | ★★★★★ |

本章不准备重新讲解 SMMPT 的寄存器定义和 MPT Entry Format，而是希望站在更高一层的视角，研究一个系统安全架构问题：

**当硬件已经提供了 Privilege Level、MMU、PMP、SMMPT 等机制之后，为什么我们仍然需要一个 RDSM？**

这个问题看似简单，但它实际上涉及操作系统设计、安全架构设计、硬件与软件职责划分，以及可信系统的构建方法。

后续所有 RDSM 软件设计，都可以从本章建立的设计思想中推导出来。

本文严格按照既定大纲的 1.1～1.8 展开。源码部分以本次查阅的 OpenSBI `master` 源码及 2026 年 11 月 2 日发布的 Smsd RFC v7 为参考。社区代码、开发版规范和教学参考实现将明确区分，不将 RFC 中尚未确认合入的功能当作成熟的上游实现。

---

# 1.1 传统 RISC-V 安全架构的局限性

## 1.1.1 从 RISC-V Privilege Model 开始

传统 RISC-V Privileged Architecture 定义了三个主要的特权级：

```text
              Higher Privilege
                     ▲
                     │
          ┌────────────────────┐
          │       M-mode       │
          │                    │
          │ Firmware / OpenSBI │
          └─────────┬──────────┘
                    │
          ┌─────────▼──────────┐
          │       S-mode       │
          │                    │
          │   Linux / RTOS     │
          └─────────┬──────────┘
                    │
          ┌─────────▼──────────┐
          │       U-mode       │
          │                    │
          │    Applications    │
          └────────────────────┘
                     │
                     ▼
               Lower Privilege
```

这个模型主要解决的是：

**不同特权级的软件，可以执行哪些操作，以及可以控制哪些硬件资源。**

例如：

| 操作 | M-mode | S-mode | U-mode |
|---|---|---|---|
| 配置 `mtvec` | Yes | No | No |
| 配置 `pmpcfg` | Yes | No | No |
| 配置 `mmpt` | Yes | No | No |
| 配置 `satp` | Yes | 通常允许 | No |
| 管理 S-mode Page Table | Yes | Yes | No |
| 执行普通计算指令 | Yes | Yes | Yes |
| 管理整个系统的安全域 | 由可信软件实现 | 通常不允许 | No |

Privilege Model 的核心设计思想是：

> 将系统中的控制权按照特权等级进行分层，高特权级软件负责建立和约束低特权级软件的执行环境。

这就是传统 OS Kernel 能够管理 Application 的基础。

但是，Privilege Model 有一个非常重要的局限性：

**它只表达了纵向的特权关系，并没有天然表达横向的安全信任关系。**

---

## 1.1.2 当系统中只有一个 S-mode OS 时

考虑最传统的 RISC-V Linux 系统。

```text
+----------------------------------+
| M-mode                           |
|                                  |
|            OpenSBI               |
+----------------------------------+
| S-mode                           |
|                                  |
|             Linux                |
+----------------------------------+
| U-mode                           |
|                                  |
|   App A     App B      App C     |
+----------------------------------+
```

Linux 通过 MMU 建立不同进程之间的隔离。

```text
Process A
    |
    +--> Page Table A
              |
              +--> Physical Page A

Process B
    |
    +--> Page Table B
              |
              +--> Physical Page B
```

只要 Linux Kernel 是可信的，这种模型通常可以满足传统操作系统的安全要求。

```text
Application A does not trust Application B

Application B does not trust Application A

Both applications trust Linux Kernel
```

因此，Linux Kernel 是两个 Application 的共同 TCB。

这里隐含了一个重要的安全前提：

```text
Linux Kernel is trusted.
```

如果 Linux Kernel 被攻破，那么它可以修改 Page Table、读取其他进程的物理页面、改变进程的访问权限。

MMU 无法阻止具有合法页表管理权限的 Linux Kernel 执行这些操作。

因为 MMU 本身正是由 Linux Kernel 管理的。

---

## 1.1.3 当系统中出现两个 S-mode OS 时

现在考虑 RISC-V TEE 系统。

```text
                     M-mode
              +----------------+
              |    OpenSBI     |
              +-------+--------+
                      |
          +-----------+-----------+
          |                       |
          ▼                       ▼

    S-mode Linux             S-mode OP-TEE
    +-----------+            +-----------+
    | Linux OS  |            | OP-TEE OS |
    +-----------+            +-----------+
    | CA / Apps |            |    TA     |
    +-----------+            +-----------+
```

这两个 OS 都运行在 S-mode。

但是它们的安全需求完全不同。

| Linux | OP-TEE |
|---|---|
| General-purpose OS | Trusted Execution Environment |
| 执行复杂的外部应用 | 执行敏感安全服务 |
| 较大的攻击面 | 相对较小的攻击面 |
| 可以被视为潜在不可信 | 需要保护 TA 和安全资源 |
| 管理 Normal World 内存 | 管理 Trusted World 内存 |

假设 OP-TEE 存储了密钥、认证信息以及 TA 的敏感数据。

那么我们希望：

```text
Linux cannot access OP-TEE private memory.

Even if Linux Kernel is fully compromised.
```

请注意第二句话。

安全目标不是防止普通 Linux Application 访问 OP-TEE，而是防止整个 Linux Kernel 访问 OP-TEE。

这就意味着不能再依赖 Linux 自身所管理的 MMU 来保护 OP-TEE。

---

## 1.1.4 为什么 MMU 无法解决这个问题？

假设系统的物理内存布局如下：

```text
Physical Address Space

0x80000000  +-----------------------+
            | OpenSBI / RDSM        |
0x80200000  +-----------------------+
            |                       |
            | Linux Private Memory  |
            |                       |
0x90000000  +-----------------------+
            | OP-TEE Private Memory |
0x94000000  +-----------------------+
            | Shared Memory         |
0x95000000  +-----------------------+
```

Linux 正常情况下不会将 OP-TEE 的物理内存映射到自己的虚拟地址空间。

但是，一个已经被攻破的 Linux Kernel 拥有修改自身 Page Table 的权限。

从原理上，它可以构造这样的映射：

```c
/* Conceptual code: not a real Linux API */

map_page(linux_page_table,
         virtual_address,
         0x90000000,
         PAGE_READ | PAGE_WRITE);
```

随后访问对应的虚拟地址。

```text
Linux Virtual Address
          |
          ▼
Linux-controlled Page Table
          |
          ▼
Physical Address 0x90000000
          |
          ▼
OP-TEE Private Memory
```

如果系统没有额外的物理地址保护机制，那么仅凭 MMU 无法阻止这种访问。

因为：

```text
MMU translates the address.

MMU enforces page-table permissions.

But the attacker controls the page table.
```

这就是安全系统设计中的一个基本原则：

> **不能依赖一个潜在不可信的组件来保护另一个组件不受它自身的攻击。**

因此，OP-TEE 的安全边界必须建立在 Linux 无权修改的保护机制之上。

例如：

- 由 M-mode 管理的 PMP / Smepmp；
- 由 RDSM 管理的 MPT；
- SoC Interconnect Access Control；
- I/O Isolation Mechanism。

---

## 1.1.5 从纵向隔离到横向隔离

传统 RISC-V Privilege Model 可以表示为：

```text
M-mode
   |
   ▼
S-mode
   |
   ▼
U-mode
```

而多安全域架构需要表达：

```text
                  Root Security Layer
                           |
             +-------------+-------------+
             |             |             |
             ▼             ▼             ▼

          Domain A      Domain B      Domain C
          +------+      +------+      +------+
          |  S   |      |  S   |      |  S   |
          +------+      +------+      +------+
          |  U   |      |  U   |      |  U   |
          +------+      +------+      +------+
```

每个 Domain 内部仍然具有自己的 Privilege Hierarchy，但是不同 Domain 之间具有独立的 Trust Boundary。

例如：

```text
Domain A: Linux

Domain B: OP-TEE

Domain C: Confidential Computing Environment
```

Linux 可以管理自己的 Application。

OP-TEE 可以管理自己的 TA。

但是 Linux 不能因为它运行在 S-mode，就自动获得 OP-TEE 的资源访问权限。

RISC-V SDAP 规范引入 Supervisor Domain，正是为了将安全边界从单纯的特权级分层扩展到多个相互隔离的资源集合。[RISC-V](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html)

---

# 1.2 Privilege Isolation vs Security Domain Isolation

## 1.2.1 两个相互独立的维度

在深入研究 RDSM 之前，必须彻底区分下面两个概念。

| 维度 | Privilege Level | Security Domain |
|---|---|---|
| 核心问题 | 可以执行什么特权操作？ | 可以访问哪些资源？ |
| 典型标识 | M / S / U | Software Domain ID / SDID |
| 隔离方向 | 纵向 | 横向 |
| 主要机制 | CSR 权限、Trap、MMU | PMP、MPT、I/O Protection |
| 软件管理者 | OS、Hypervisor、Firmware | RDSM 等可信管理软件 |
| 典型切换 | S-mode → U-mode | Linux Domain → OP-TEE Domain |

对于一个 Hart，可以从概念上使用以下二元组来描述其执行环境：

```c
struct execution_identity {
    unsigned int privilege_mode;
    unsigned int software_domain_id;
};
```

这不是 RISC-V 规范规定的数据结构，而是我们用于理解执行身份的抽象。

例如：

```text
(S-mode, Linux Domain)

(U-mode, Linux Domain)

(S-mode, OP-TEE Domain)

(U-mode, OP-TEE Domain)
```

虽然 Linux Kernel 和 OP-TEE Kernel 具有相同的 Privilege Level，但它们拥有不同的 Security Authority。

---

## 1.2.2 一个二维安全模型

```text
                        Security Domain
                ───────────────────────────────►

                 Linux       OP-TEE       TSM
                  SD-A        SD-B        SD-C

              +----------+----------+----------+
              |         RDSM / M-mode          |
              +----------+----------+----------+
      S-mode  |  Linux   |  OP-TEE  |   TSM    |
              |  Kernel  |   Core   |          |
Privilege     +----------+----------+----------+
Level         | Linux    | Trusted  | Domain   |
      U-mode  | Apps     | Apps     | Workloads|
              +----------+----------+----------+
```

这里的 RDSM 位于各 Supervisor Domain 之外的可信管理层。

对于安全系统而言，一个 Memory Access 是否被允许，不能只看 Privilege Level，还必须结合当前 Domain 及其资源权限。

可以抽象成：

```c
bool access_allowed(struct execution_identity identity,
                    uintptr_t address,
                    unsigned int access_type);
```

其中的判断条件至少包括：

```text
Effective Privilege

Current Security Domain

Physical Address

Access Type

Active Protection Policy
```

这也是为什么不能将 `satp`、`mmpt`、ASID、SDID 混为一谈。

---

## 1.2.3 satp 和 mmpt 的本质区别

| 比较项 | `satp` | `mmpt` |
|---|---|---|
| 全称 | Supervisor Address Translation and Protection | Machine-mode Memory Protection Table Configuration |
| 主要作用 | 虚拟地址转换与页表保护 | 物理地址访问保护 |
| 管理级别 | Supervisor / Machine | Machine |
| 输入 | Virtual Address | Physical Address |
| 主要标识 | ASID | SDID |
| Root Pointer | Page Table Root | MPT Root |
| 管理者 | OS / 相关特权软件 | RDSM |
| 是否进行地址转换 | Yes | No |

从逻辑上看：

```text
                CPU Memory Access
                        |
                        ▼
                Virtual Address
                        |
                        ▼
              +-------------------+
              | MMU Translation   |
              | satp / Page Table |
              +---------+---------+
                        |
                        ▼
                Physical Address
                        |
              +---------+---------+
              |                   |
              ▼                   ▼
       PMP Permission       MPT Permission
              |                   |
              +---------+---------+
                        |
                        ▼
                Access Decision
```

这是一张功能关系图，并不表示硬件内部必须按照这个流水线顺序执行。实际处理器可能进行并行检查或缓存组合权限。

另外，Page Table Walk 本身产生的物理访问也必须满足适用的物理保护规则。

当前 Smsd 规范中，`mmpt` 包含 MPT 配置模式、根表 PPN 和 Hart-local SDID；写入 `mmpt` 本身并不会自动完成所有缓存失效和同步。[RISC-V](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

---

## 1.2.4 ASID 与 SDID 的区别

这是学习 RDSM 时非常容易混淆的两个概念。

```text
ASID = Address Space Identifier

SDID = Supervisor Domain Identifier
```

假设 Linux Domain 中有三个 Process：

```text
Linux Domain
    |
    +-- Process A: ASID 1
    |
    +-- Process B: ASID 2
    |
    +-- Process C: ASID 3
```

OP-TEE Domain 中有两个 TA：

```text
OP-TEE Domain
    |
    +-- TA A: ASID 1
    |
    +-- TA B: ASID 2
```

两个 Domain 完全可以独立使用相同的 ASID 数值。

因此，不能通过 ASID 来判断当前访问属于 Linux 还是 OP-TEE。

| Identifier | 管理层次 | 主要用途 |
|---|---|---|
| PID | OS | 标识 Process |
| ASID | OS / MMU | 区分虚拟地址空间 |
| VMID | Hypervisor | 区分 Guest 地址转换上下文 |
| Software Domain ID | RDSM | 标识逻辑 Supervisor Domain |
| Hardware SDID | RDSM / Hart | 区分相关的 Hart-local Domain 状态 |

特别需要注意：当前 Smsd 规范定义的 SDID 是 Hart-local Identifier，不是整个 SoC 的全局安全域编号。

例如，下面的分配方式在软件设计上可以成立：

```text
                   Hart 0       Hart 1

Linux Domain       SDID 1       SDID 3

OP-TEE Domain      SDID 2       SDID 1
```

因此，RDSM 通常不能只维护一个简单的全局 SDID，而应考虑逻辑 Domain Identity 与 Hardware Identity 之间的映射关系。

后续 Chapter 02 和 Chapter 17 会专门深入研究这个问题。

---

## 1.2.5 结合 OpenSBI 实际源码：Domain 的软件表达

OpenSBI 很早就引入了 Domain Framework。

重点源码：

```text
opensbi/
├── include/sbi/
│   └── sbi_domain.h
├── lib/sbi/
│   └── sbi_domain.c
└── docs/
    └── domain_support.md
```

OpenSBI 并没有将 Domain 简单地定义为一个整数，而是通过软件对象描述它所拥有的资源、允许使用的 Hart 以及启动配置。

为了突出设计思想，可以将真实 `struct sbi_domain` 的部分成员抽象如下：

```c
/* Reduced representation of OpenSBI domain fields */

struct domain_view {
    char name[64];

    struct sbi_hartmask *possible_harts;

    struct sbi_domain_memregion *regions;

    unsigned long boot_hartid;

    unsigned long next_addr;
    unsigned long next_mode;
    unsigned long next_arg1;

    bool system_reset_allowed;
    bool system_suspend_allowed;
};
```

这里使用的是教学简化结构，而非完整的 OpenSBI 原始结构定义。

从中可以看出，一个 Domain 不仅包含 Memory Region，也涉及 Hart、Boot Entry 和平台级操作权限。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/docs/domain_support.md)

### 为什么需要 `possible_harts`？

假设一个 16-Hart Server SoC：

```text
Linux Domain:

    Hart 0 ~ Hart 15

OP-TEE Domain:

    Hart 0 ~ Hart 7
```

那么即使某个 Hart 当前运行在 Linux Domain，也不意味着它一定可以进入 OP-TEE Domain。

RDSM 还必须验证目标 Domain 是否允许当前 Hart 执行。

真实的 OpenSBI Domain Context Framework 中，`sbi_domain_context_enter()` 就包含这类检查。

```text
sbi_domain_context_enter(target_domain)
                 |
                 ▼
        Validate target domain
                 |
                 ▼
        Is target != current?
                 |
                 ▼
        Is current hart allowed?
                 |
                 ▼
        Locate target hart context
                 |
                 ▼
        Record previous context
                 |
                 ▼
    switch_to_next_domain_context()
```

这个流程对应当前 OpenSBI 中的实际函数，而非虚构的 RDSM API。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_domain_context.c)

其设计意义在于：

**Domain Switch 不只是上下文保存和恢复，它首先是一次安全授权行为。**

---

# 1.3 为什么不能完全依赖 PMP？

## 1.3.1 PMP 本身就是一种 Domain Isolation Mechanism

首先需要纠正一个容易产生的误解。

```text
PMP cannot implement Supervisor Domain isolation.
```

这句话是不正确的。

实际上，PMP 完全可以用于实现多个 S-mode Domain 之间的物理内存隔离。

在 SMMPT 出现之前，PMP 就是许多 RISC-V TEE 和 Security Monitor 实现的基础。

例如：

```text
Hart 0: Linux Domain

PMP Configuration:
    Linux RAM     : RWX
    OP-TEE RAM    : No Access
    Shared Memory : RW
```

```text
Hart 1: OP-TEE Domain

PMP Configuration:
    Linux RAM     : No Access
    OP-TEE RAM    : RWX
    Shared Memory : RW
```

甚至同一个 Hart，也可以通过 M-mode Firmware 动态切换 PMP 配置来实现 Linux 与 OP-TEE 之间的切换。

RDSM 也不以 SMMPT 为存在前提。SDAP 的架构定义允许可信 M-mode 软件利用 Smepmp 或其他等效保护机制建立 Supervisor Domain。[RISC-V](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html?utm_source=chatgpt.com)

真正的问题是：

**PMP 在复杂、动态、大容量、多 Domain 的系统中，是否具有足够好的 Scalability？**

---

## 1.3.2 PMP 与 SMMPT 的硬件设计思想

PMP 采用的是一种 Region-based Protection Model。

```text
PMP Entry 0:
    Region A
    Permission RWX

PMP Entry 1:
    Region B
    Permission RW

PMP Entry 2:
    Region C
    Permission None
```

而 SMMPT 更接近 Page-based Physical Protection Model。

```text
MPT Root
   |
   +-- Intermediate Table
           |
           +-- Leaf Entries
                 |
                 +-- Physical Page A: RW
                 +-- Physical Page B: No Access
                 +-- Physical Page C: R
                 +-- Physical Page D: RWX
```

| 特性 | PMP | SMMPT |
|---|---|---|
| 主要设计模型 | Region-based | Table-based |
| 配置存储 | CSR | Memory-resident Table |
| 权限规模 | 受硬件 Entry 数量限制 | 主要受表结构和内存资源限制 |
| 连续内存区域 | 非常适合 | 适合 |
| 大量离散页面 | 扩展性较弱 | 更适合 |
| 动态内存分配 | 可以实现 | 更适合复杂动态分配 |
| 权限查找 | Region Matching | MPT Lookup |
| 额外表内存开销 | 小 | 存在 |
| 缓存同步复杂度 | 存在 | 存在，且需要管理 MPT 状态 |

PMP 的优势是简单、紧凑、可预测。

SMMPT 的优势是可以表达更复杂、更细粒度的物理内存访问策略。

它们并不是简单的替代关系。

---

## 1.3.3 PMP Entry 数量的局限性

假设一个 Server SoC 具有：

```text
Physical Memory: 256 GiB

Base Page Size: 4 KiB
```

那么系统中理论上存在：

```text
256 GiB / 4 KiB

= 67,108,864 Physical Pages
```

再假设平台实现了 64 个 PMP Entry。

如果安全需求是：

```text
保护几个连续的大内存区域
```

那么 PMP 可能完全足够。

但是，如果系统需要在 Linux 和 OP-TEE 之间动态分配大量离散页面：

```text
Page 0000 : Linux
Page 0001 : OP-TEE
Page 0002 : Linux
Page 0003 : Shared
Page 0004 : Linux
Page 0005 : OP-TEE
...
```

PMP 的 Region 表达能力就会受到限制。

这里并不是说每个页面必然需要一个 PMP Entry。连续区域可以合并，也可以利用 TOR、NAPOT 和优先级表达复杂区域。

但在高度碎片化的最坏情况下，有限的 Region Entry 很难表达任意页面权限分布。

```text
PMP scalability depends heavily on memory layout.

MPT scalability is much less dependent on
physical memory fragmentation.
```

这与现代操作系统从 Segmentation 转向 Paging 所体现的部分设计思想类似。

---

## 1.3.4 一个更接近实际工程的例子

假设 OP-TEE 初始拥有 64 MiB Private Memory。

```text
OP-TEE Private Region

0x90000000 ──────────────────────┐
                                 │
               64 MiB            │
                                 │
0x94000000 ──────────────────────┘
```

对于满足对齐条件的内存区域，可以通过较少的 PMP Entry 完成保护。

但是，随着运行时负载增加，OP-TEE 需要从 Linux 动态获得额外的物理页面：

```text
0x81003000
0x82507000
0x84214000
0x86789000
0x88923000
...
```

这些页面可能来自 Linux Buddy Allocator 的不同位置。

此时 RDSM 面临两个问题。

第一，如何用有限数量的 PMP Entry 表达这些页面的访问权限？

第二，如果页面频繁分配和回收，如何控制跨 Hart 重新配置 PMP 的成本？

这就是 Page-based Physical Protection 更适合复杂动态安全系统的重要原因。

---

## 1.3.5 结合 OpenSBI 实际 PMP 实现

当前 OpenSBI 将 Hart Protection 从 Domain Context Management 中进行了一定程度的解耦。

相关源码：

```text
lib/sbi/
├── sbi_domain_context.c
├── sbi_hart_protection.c
└── sbi_hart_pmp.c
```

其中存在两类传统 PMP 后端：

```text
PMP Backend
    |
    +-- sbi_hart_oldpmp_configure()

Smepmp Backend
    |
    +-- sbi_hart_smepmp_configure()
```

以传统 PMP 为例，其实际代码流程可以概括为：

```text
sbi_hart_oldpmp_configure(scratch, dom)
                   |
                   ▼
          Get PMP capability
          - Entry count
          - Granularity
          - Address bits
                   |
                   ▼
       Iterate domain memory regions
                   |
          +--------+--------+
          |                 |
          ▼                 ▼
    Entry available?   No available entry
          |                 |
         Yes                ▼
          |              Error
          ▼
    Convert region flags
    into PMP permissions
          |
          ▼
    sbi_hart_pmp_set()
          |
          ▼
    Disable remaining entries
          |
          ▼
    sbi_hart_pmp_fence()
```

继续向下追踪：

```text
sbi_hart_pmp_set()
        |
        ▼
sbi_pmp_encode()
        |
        ▼
hart_pmp_write()
        |
        +--> Write pmpaddr CSR
        |
        +--> Update pmpcfg CSR
```

完成配置后，`sbi_hart_pmp_fence()` 根据处理器支持情况执行相应的虚拟地址转换同步，包括 SFENCE 和适用的 HFENCE。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_hart_pmp.c)

### 从代码中可以学到什么？

OpenSBI 必须把软件描述的 Domain Memory Region 转换为有限的硬件 PMP 配置。

```text
Software Domain Policy
          |
          ▼
PMP Encoding
          |
          ▼
Hardware CSR State
```

如果 Region 数量超过硬件能力，就无法完成全部表达。

这不是 C 代码实现得不够优秀，而是硬件机制本身的表达能力限制。

对于 Staff Engineer 而言，需要区分：

```text
Implementation Limitation

vs.

Architecture Limitation
```

前者可能通过优化代码解决，后者则通常需要调整资源布局、修改系统需求或者引入新的硬件能力。

---

## 1.3.6 PMP 不会因为 SMMPT 出现而失去价值

在一个具备 SMMPT 的 SoC 中，PMP 或 Smepmp 仍然可以承担重要职责。

例如：

```text
PMP / Smepmp:

    Protect RDSM firmware
    Protect critical platform control regions
    Establish coarse-grained boundaries

MPT:

    Manage large domain memory spaces
    Manage dynamic physical pages
    Implement fine-grained sharing
```

逻辑上，有效访问权限可以理解为多个保护机制允许权限的交集。

```text
Effective Access Permission

    = Translation Permission
    ∩ PMP Permission
    ∩ Applicable MPT Permission
    ∩ Other Applicable Protection
```

因此，MPT 允许访问，并不意味着 PMP 可以被忽略。

当前 SDAP 规范也明确保留了这些保护机制之间的协同关系。[RISC-V](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/summary.html?utm_source=chatgpt.com)

合理的 RDSM 软件设计，应当能够组合使用不同硬件保护机制，而不是将全部安全职责绑定在某一个寄存器或某一种 Table Format 上。

---

# 1.4 为什么有了 SMMPT 仍然需要 RDSM？

**这是整个 Chapter 01 最重要的一节。**

如果真正理解了这一节，就能够理解 RDSM 为什么不是简单的 MPT Driver。

---

## 1.4.1 Mechanism vs Policy

在系统软件设计中，有两个非常重要的概念。

```text
Mechanism

    How can an operation be performed?

Policy

    Should this operation be performed?
```

Mechanism 解决能力问题。

Policy 解决决策问题。

例如，MMU 能够将 VA 映射到 PA。

但 MMU 并不知道：

```text
Which process should own this page?

Should this page be shared?

Should this mapping be executable?

When should the page be reclaimed?
```

这些都是 OS 的 Policy。

类似地，SMMPT 能够表达：

```text
Physical Page A:

    Domain A: Read / Write

    Domain B: No Access
```

但是 SMMPT 并不知道：

```text
Why does Domain A own this page?

Can Domain A donate it to Domain B?

Is Domain B authorized to receive it?

Has Domain A finished using it?

Can a DMA device still access it?

Must the page be cleared before reassignment?
```

这些问题需要可信软件进行决策。

这个可信软件就是 RDSM。

---

## 1.4.2 SMMPT 并不自动建立安全策略

考虑如下系统：

```text
Linux Domain
OP-TEE Domain
RDSM
SMMPT Hardware
```

假设某个物理页面：

```text
PA = 0x90001000
```

在两个 Domain 对应的 MPT 中分别配置为：

```text
Linux MPT:

    PA 0x90001000 -> RW

OP-TEE MPT:

    PA 0x90001000 -> RW
```

如果硬件严格按照 MPT 执行，那么 Linux 和 OP-TEE 都可以访问该页面。

硬件行为完全正确。

但是，如果该页面原本应该是 OP-TEE Private Memory，那么系统已经产生了严重的安全漏洞。

```text
Hardware implementation: Correct

MPT permission enforcement: Correct

System security policy: Incorrect
```

这说明：

**硬件机制正确，并不等价于系统安全。**

SMMPT 无法判断 RDSM 写入的权限是否符合整个系统的安全目标。

---

## 1.4.3 Access Permission 与 Resource Ownership 是两个概念

这是后续 RDSM Memory Manager 设计的基础。

假设页面 P：

```text
Page P:
    Owner = OP-TEE
```

它的访问权限可能是：

| Domain | Permission |
|---|---|
| OP-TEE | RW |
| Linux | R |
| Other Domain | None |

因此：

```text
Ownership != Permission
```

一个 Domain 可以拥有某个资源，同时允许另一个 Domain 以受限权限访问该资源。

MPT 可以表达上述 Permission。

但 MPT 本身不会自动表达完整的 Ownership Lifecycle。

例如：

```text
Who owns the page?

Who is borrowing the page?

Who can revoke access?

Who is responsible for sanitization?

Who can transfer ownership?
```

一种可选的 RDSM 软件设计如下：

```c
/* Mini-RDSM reference design */

struct page_metadata {
    unsigned int owner_id;
    unsigned int state;
    unsigned int share_count;
    unsigned int generation;
};
```

配合：

```c
struct domain_permission {
    unsigned int domain_id;
    unsigned int access_flags;
};
```

两类数据结构分别表达不同层次的状态。

```text
Ownership Database
         |
         | Policy
         ▼
Permission Model
         |
         | Hardware-specific encoding
         ▼
MPT
         |
         | Enforcement
         ▼
CPU / Device Access
```

需要强调：独立的 Ownership Database 是一种软件设计选择，并不是规范要求 RDSM 必须使用上述结构。对于静态 Domain，也可以采用更简单的 Region-based Ownership Model。

---

## 1.4.4 一个 Memory Ownership Transfer 案例

假设需要将一个 4 KiB 页面从 Linux Domain 转移给 OP-TEE Domain。

初始状态：

```text
Page P

Owner: Linux

Linux MPT  : RW
OP-TEE MPT : None
```

目标状态：

```text
Page P

Owner: OP-TEE

Linux MPT  : None
OP-TEE MPT : RW
```

如果仅站在 SMMPT Driver 的角度，可能会写出如下代码：

```c
/* Deliberately incomplete teaching example */

int transfer_page(uintptr_t pa)
{
    mpt_unmap(linux_domain, pa);

    mpt_map(optee_domain, pa, PERM_RW);

    return 0;
}
```

这段代码看起来非常简单。

但作为安全系统设计，它远远不够。

### 问题一：谁有权发起 Transfer？

假设某个 Domain 请求将另一个 Domain 的页面转移给自己。

RDSM 是否会执行？

需要验证 Caller Identity 与 Ownership。

### 问题二：页面是否仍然被其他 Hart 使用？

```text
Hart 0:
    Execute transfer_page()

Hart 1:
    Still running Linux

Hart 2:
    Still running Linux
```

即使 Hart 0 已经修改了 MPT，其他 Hart 也可能仍然具有缓存的旧权限。

### 问题三：DMA 是否还在进行？

Linux 的某个设备可能已经发起了 DMA Transaction。

如果仅撤销 CPU 的访问权限，设备仍可能访问该页面。

### 问题四：是否需要清除页面内容？

原 Domain 的数据可能不应暴露给新 Domain。

因此需要根据转移策略决定是否执行 Memory Sanitization。

### 问题五：如果中间操作失败怎么办？

例如：

```text
Linux access revoked successfully.

OP-TEE permission installation failed.
```

此时页面属于谁？

是恢复给 Linux，还是保持隔离，还是进入待恢复状态？

这些都是 RDSM 要解决的软件设计问题。

---

## 1.4.5 从两个 MPT 操作演进为一个安全事务

一个更完整的抽象流程应该是：

```text
                 Transfer Request
                        |
                        ▼
               Authenticate Caller
                        |
                        ▼
               Validate Ownership
                        |
                        ▼
               Reserve Page State
                        |
                        ▼
               Block New References
                        |
                        ▼
               Revoke CPU Permissions
                        |
                        ▼
               Revoke DMA Permissions
                        |
                        ▼
               Synchronize All Users
                        |
                        ▼
                 Sanitize Page
                   If Required
                        |
                        ▼
               Commit New Ownership
                        |
                        ▼
               Grant New Permissions
                        |
                        ▼
                  Return Success
```

对应的教学参考代码：

```c
/*
 * Mini-RDSM conceptual design.
 *
 * Illustrates the responsibilities of an ownership
 * transfer transaction, not an upstream OpenSBI API.
 */

int rdsm_transfer_page(struct domain *caller,
                       struct domain *target,
                       uintptr_t pa)
{
    struct transfer_txn txn;
    int ret;

    ret = validate_transfer(caller, target, pa);
    if (ret)
        return ret;

    ret = reserve_transfer(&txn, caller, target, pa);
    if (ret)
        return ret;

    ret = revoke_old_permissions(&txn);
    if (ret)
        goto recover;

    ret = synchronize_old_access(&txn);
    if (ret)
        goto recover;

    ret = sanitize_if_required(&txn);
    if (ret)
        goto recover;

    ret = commit_new_ownership(&txn);
    if (ret)
        goto recover;

    ret = activate_new_permissions(&txn);
    if (ret)
        goto recover;

    return finish_transfer(&txn);

recover:
    return recover_or_quarantine(&txn, ret);
}
```

这段代码主要用于体现架构思想，尚未定义完整的锁协议、提交点、硬件同步和错误恢复语义。

尤其是 `recover_or_quarantine()` 不能被简单理解为无条件 Rollback。

一旦页面已经被清除，或者权限变更已经对外生效，恢复旧状态可能不再具有原来的语义。

后续 Chapter 11 和 Chapter 19 将正式研究事务状态机、Linearization Point 和失败恢复。

---

## 1.4.6 为什么 Fence 也是 RDSM 的一部分？

考虑两个 Hart：

```text
                Shared MPT
              +------------+
              | Page P: RW |
              +------------+
                ▲        ▲
                |        |
             Hart 0    Hart 1
```

Hart 0 在 M-mode 修改 MPT：

```text
Page P: RW -> No Access
```

但是 Hart 1 可能仍然缓存旧的访问权限。

```text
Shared MPT:

    Page P: No Access

Hart 1 cached permission:

    Page P: RW
```

如果 RDSM 在这个时候报告：

```text
Memory revocation completed successfully.
```

那么其 API 的安全语义可能就是错误的。

当前 Smsd 规范中的 `MFENCE.PA` 提供本地 Hart 的 MPT 同步机制；跨 Hart 的协调不能仅依赖某个 Hart 执行一次 Fence。[RISC-V](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

因此：

```text
MPT Entry Updated

    !=

All Old Access Permissions Revoked
```

真正的安全撤销完成，可能还需要：

```text
Publish permission change
            |
            ▼
Notify relevant Harts
            |
            ▼
Remote synchronization
            |
            ▼
Wait for acknowledgement
            |
            ▼
Confirm revocation completed
```

还需要处理已经发出的访问、离线 Hart、并发 Domain Switch 和 DMA 等问题。

这也说明 RDSM 不仅是一个资源配置模块，还是一个负责协调多个执行主体安全状态的 **Concurrent System Software**。

---

## 1.4.7 RDSM 的三层核心模型

可以将 RDSM 抽象为三个层次。

```text
+----------------------------------------+
| Layer 1: Security Policy               |
|                                        |
| Ownership                              |
| Authorization                          |
| Sharing Rules                          |
| Lifecycle                              |
+-------------------+--------------------+
                    |
                    ▼
+----------------------------------------+
| Layer 2: Security Mechanism Management |
|                                        |
| Domain Context                         |
| MPT Management                         |
| PMP Management                         |
| Hart Synchronization                   |
| Device Assignment                      |
+-------------------+--------------------+
                    |
                    ▼
+----------------------------------------+
| Layer 3: Hardware Enforcement          |
|                                        |
| PMP / Smepmp                           |
| SMMPT / Smsd                           |
| AIA / Smsdia                           |
| IOMMU / IO-MPT                         |
+----------------------------------------+
```

RDSM 的主要软件职责位于 Layer 1 和 Layer 2。

硬件主要负责 Layer 3。

其中 Security Policy 与具体 Hardware Backend 应当具有适当的解耦。

---

## 1.4.8 OpenSBI 源码中的 Hardware Abstraction 思想

重点文件：

```text
lib/sbi/sbi_hart_protection.c
```

当前源码存在如下函数：

```c
sbi_hart_protection_reconfigure()
```

它在 Domain Context Switch 时负责协调 Protection Backend。

真实代码的控制流可以概括如下：

```text
sbi_hart_protection_reconfigure()
                    |
                    ▼
        Iterate registered backends
                    |
                    ▼
        Select applicable protection
                    |
          +---------+----------+
          |                    |
          ▼                    ▼
    Memory protection     Identity protection
          |                    |
          +---------+----------+
                    |
                    ▼
        Unconfigure current domain
                    |
                    ▼
        Configure target domain
                    |
                    ▼
              Return result
```

当前框架会依据保护类型和后端选择规则执行配置操作，而不是简单地无条件执行所有注册的 Memory Protection Backend。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_hart_protection.c)

这个设计具有重要意义。

Domain Context Manager 不应该直接包含所有具体保护机制的实现细节。

例如，不理想的架构是：

```c
/* Tightly coupled conceptual design */

void domain_switch(struct domain *target)
{
    write_pmp_registers(target);

    write_mmpt_register(target);

    configure_interrupt_registers(target);

    configure_platform_security(target);

    /* More platform-specific operations... */
}
```

更好的方向是建立适当的 Protection Abstraction：

```c
/* Mini-RDSM interface proposal */

struct protection_ops {
    int (*prepare)(struct domain *dom);

    int (*activate)(struct domain *dom);

    int (*deactivate)(struct domain *dom);

    int (*synchronize)(struct domain *dom);
};
```

然后由 Domain Manager 根据平台能力和安全策略使用对应后端。

但必须注意，抽象层不能掩盖硬件之间真实的依赖关系。

例如，同时需要 PMP 和 MPT 才能完成某个安全策略时，框架必须确保两种机制都正确生效，而不能机械地二选一。

---

## 1.4.9 OpenSBI Smsd RFC 的演进方向

在 2026 年 11 月 2 日发布的 OpenSBI Smsd RFC v7 中，可以看到 MPT 管理开始进入已有的 OpenSBI 软件架构。

该 RFC 包括：

| Patch | 主要内容 |
|---|---|
| 1/6 | Domain State Finalization Callback |
| 2/6 | Hart Protection Memory Class |
| 3/6 | Device Tree Extension Detection |
| 4/6 | Smsd Hart Extension |
| 5/6 | MPT Core 与 Table Walker |
| 6/6 | Cold Boot Initialization |

其中 MPT 初始化的设计方向可以概括为：

```text
Existing OpenSBI Domain Description
                 |
                 ▼
          sbi_mpt_init()
                 |
                 ▼
       Discover Smsd capability
                 |
                 ▼
        Prepare domain MPT state
                 |
                 ▼
      Convert domain memory regions
          into MPT permissions
                 |
                 ▼
         Hardware activation
```

这个 RFC 正好说明 RDSM 的实现不需要放弃已有的 OpenSBI Domain Framework，而可以在现有的软件资源模型基础上扩展硬件保护能力。[Lore Kernel](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-2-rahul.pathak%40oss.qualcomm.com/T/?utm_source=chatgpt.com)

但我们不能因此认为，一个具有 MPT 初始化功能的 OpenSBI 就已经具备完整的 Dynamic RDSM。

Ownership Transfer、DMA Revocation、Attestation、完整的 SMP 生命周期管理等仍需要分别审查和实现。

---

# 1.5 RDSM 的核心设计原则

RDSM 属于 Security-critical System Software。

因此，其设计原则与普通 Device Driver 有明显的区别。

| Principle | 核心要求 |
|---|---|
| Mechanism vs Policy | 分离安全决策与硬件执行 |
| Least Privilege | 仅授权完成任务所需的资源 |
| Complete Mediation | 所有相关安全访问路径都受到控制 |
| Fail-safe Defaults | 未明确授权的操作默认拒绝 |
| Small TCB | 控制可信代码和依赖范围 |
| Isolation by Construction | 从架构上建立隔离 |
| Explicit State Transition | 安全状态转换必须具有明确语义 |
| Defence in Depth | 避免单一保护机制成为唯一防线 |

---

## 1.5.1 Principle 01 — Mechanism vs Policy

不要让 MPT Driver 决定 Domain 应该拥有什么资源。

错误的设计：

```c
int mpt_map(struct domain *dom,
            uintptr_t pa,
            unsigned int perm)
{
    /*
     * Directly grant permission without
     * checking resource ownership.
     */

    return update_mpt(dom, pa, perm);
}
```

更合理的软件分层：

```text
Domain Service
       |
       ▼
Authorization
       |
       ▼
Ownership Manager
       |
       ▼
MPT Manager
       |
       ▼
Hardware
```

MPT Manager 负责按照可信上层的决定正确编码权限。

Domain Service 和 Ownership Manager 负责判断这项操作是否被允许。

这样才能避免硬件驱动逐渐演变成一个难以审查的安全策略集合。

---

## 1.5.2 Principle 02 — Least Privilege

最小权限原则要求，每个组件只获得完成其功能所必需的权限。

对于一个 Linux + OP-TEE 系统，可以构造下面的访问矩阵。

| Resource | Linux Domain | OP-TEE Domain |
|---|---|---|
| Linux Private Memory | RWX | None |
| OP-TEE Private Memory | None | RWX |
| Shared Memory | RW | RW |
| Linux UART | RW | None |
| Secure Crypto Device | None | RW |
| RDSM Private Memory | None | None |
| MPT Tables | None | None |
| Platform Security Registers | None | None |

其中 RAM 的 RWX 是区域级示意，实际系统还应通过页表等机制进一步细化代码与数据权限。

特别需要注意：

**OP-TEE 是 Trusted OS，并不意味着 OP-TEE 应当获得整个 SoC 的访问权限。**

OP-TEE 的可信性是针对特定安全功能而言的。

从 RDSM 的视角来看，OP-TEE 仍然是一个受到资源边界约束的 Supervisor Domain。

如果 OP-TEE 被攻破，RDSM 应尽可能将影响限制在 OP-TEE 已被授权的资源范围内。

---

## 1.5.3 Principle 03 — Complete Mediation

Complete Mediation 要求安全相关的访问不能通过其他路径绕过控制。

假设 Linux 无法通过 CPU 直接访问 OP-TEE Memory。

```text
Linux CPU
    |
    ▼
MPT Check
    |
    X
OP-TEE Memory
```

这还不足以证明 OP-TEE Memory 是安全的。

还必须考虑：

```text
Linux-controlled Device
          |
          ▼
         DMA
          |
          ▼
    OP-TEE Memory
```

以及：

```text
Linux SBI Request
          |
          ▼
RDSM M-mode Service
          |
          ▼
    OP-TEE Memory
```

后一种情况属于非常典型的 Confused Deputy Problem。

Linux 本身没有访问某个资源的权限，但是它可能试图诱导一个权限更高的可信组件代替它完成访问。

所以，RDSM 不仅要配置 Hardware Protection，还必须保护自身提供的所有控制接口。

---

## 1.5.4 真实源码案例：OpenSBI 如何验证 SBI HSM 请求

这个案例非常值得深入，因为它展示了 RDSM 设计思想实际上早已存在于 OpenSBI 的部分基础功能中。

考虑 Linux 请求启动一个 Hart。

```text
Linux Kernel
      |
      | SBI_EXT_HSM_HART_START
      ▼
OpenSBI
      |
      ▼
Start Target Hart
```

如果 OpenSBI 无条件允许请求，就可能出现：

```text
Linux Domain:

    Request to start a Hart
    belonging to OP-TEE Domain.
```

因此，OpenSBI 必须进行 Domain-aware Authorization。

涉及的真实源码：

```text
lib/sbi/sbi_ecall_hsm.c
lib/sbi/sbi_hsm.c
lib/sbi/sbi_domain.c
```

### Step 1：获取 Caller Domain

在 `sbi_ecall_hsm_handler()` 中，OpenSBI 调用：

```c
sbi_domain_thishart_ptr()
```

来获得当前 Hart 所关联的 Domain，然后将该 Domain 对象传递给 `sbi_hsm_hart_start()`。

这个 Domain 并不是由 S-mode 调用者通过 SBI 参数自由指定的。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_ecall_hsm.c)

这体现了一条安全设计原则：

```text
Caller identity must come from trusted execution state,
not from untrusted request parameters.
```

### Step 2：验证目标 Hart

`sbi_hsm_hart_start()` 使用：

```c
sbi_domain_is_assigned_hart()
```

检查目标 Hart 是否属于相应 Domain 的已分配 Hart 集合。

### Step 3：验证目标启动地址

进一步使用：

```c
sbi_domain_check_addr()
```

检查目标启动地址是否具有对应 Domain 的执行权限。

### Step 4：完成 Hart State Transition

只有在授权和状态检查满足要求之后，才接受启动请求并准备目标 Hart 的启动上下文。

当前查阅的 `sbi_hsm_hart_start()` 还使用 `domain_hart_assign_lock`，协调 Hart 归属验证与启动请求的接受过程，防止并发 Hart Reassignment 插入检查与状态转换之间。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_hsm.c)

完整代码流程如下：

```text
S-mode SBI ECALL
        |
        ▼
sbi_ecall_hsm_handler()
        |
        +--> Determine caller mode
        |
        +--> sbi_domain_thishart_ptr()
        |
        ▼
sbi_hsm_hart_start()
        |
        +--> Validate target hart
        |
        +--> Acquire assignment lock
        |
        +--> sbi_domain_is_assigned_hart()
        |           |
        |         Denied ───────► Return error
        |
        +--> sbi_domain_check_addr()
        |           |
        |         Denied ───────► Return error
        |
        +--> Validate HSM state
        |
        +--> Prepare boot context
        |
        ▼
Accept and initiate hart start
```

### Step 5：深入 `sbi_domain_check_addr()`

其核心思想是遍历软件 Domain Memory Region，找到匹配地址的区域，再检查访问类型和目标特权级对应的权限。

```text
sbi_domain_check_addr()
          |
          ▼
    Decode access type
          |
          ▼
    Iterate memory regions
          |
          ▼
    Find matching region
          |
          ▼
    Select M or S/U permissions
          |
          ▼
    Validate MMIO attributes
          |
          ▼
    Check requested permissions
          |
          ▼
       Allow / Deny
```

该函数是软件层面的 Domain Policy Check，并不是直接读取硬件 PMP 或执行 MPT Walk。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_domain.c)

这个区别非常重要。

```text
Software Authorization Check
               +
Hardware Enforcement
```

两者共同构成完整的安全控制。

如果软件策略和硬件配置不一致，就可能出现功能故障或安全漏洞。

### 本案例的核心结论

OpenSBI 不只是帮助 Linux 执行 M-mode Operation。

它还必须判断 Linux 是否有权请求该操作。

这正是 RDSM Control Plane 的基本设计思想。

---

## 1.5.5 Principle 04 — Fail-safe Defaults

安全系统应当遵循：

```text
Default Deny
```

而不是：

```text
Default Allow
```

例如，设计一个 RDSM Resource Lookup：

```c
/* Unsafe default */

bool rdsm_can_access(struct domain *dom,
                     uintptr_t pa)
{
    struct resource *res = lookup_resource(pa);

    if (!res)
        return true;

    return check_permission(dom, res);
}
```

这里存在一个危险的设计。

如果 Resource Metadata 缺失，就默认允许访问。

那么所有未被正确登记的资源，都可能成为安全边界的漏洞。

更合理的设计是：

```c
/* Mini-RDSM reference design */

bool rdsm_can_access(struct domain *dom,
                     uintptr_t pa)
{
    struct resource *res = lookup_resource(pa);

    if (!res)
        return false;

    return check_permission(dom, res);
}
```

这种设计可能使配置错误更容易表现为系统启动失败或 Access Fault。

但从安全性上讲，这是可以接受的失败方向。

```text
Functional failure is preferable to
silent security failure.
```

当然，RDSM 自身用于启动和恢复的资源权限需要单独建立，否则 Default Deny 也可能导致可信管理层无法运行。

---

## 1.5.6 Principle 05 — Small TCB

TCB 是 Trusted Computing Base。

对某项安全属性而言，TCB 包括所有必须正确工作，才能维持该属性的软硬件组件。

假设系统包含：

```text
Linux Kernel

OP-TEE OS

OpenSBI / RDSM

Hardware Root of Trust

CPU / Interconnect / Memory Protection
```

对于 OP-TEE TA 的机密数据保护而言，我们希望不需要信任整个 Linux Kernel。

```text
Traditional model:

    TCB = Linux + Firmware + Hardware
```

```text
Isolated TEE model:

    TCB = OP-TEE + RDSM + Relevant Hardware
```

但实际 TCB 还需要根据具体威胁模型、共享服务、启动链以及平台配置确定。

### 为什么 RDSM 应当尽可能小？

假设 RDSM 逐渐引入：

```text
Filesystem

Network Stack

Complex Device Drivers

General-purpose Scheduler

Dynamic Application Loader

Large Protocol Parsers
```

那么它会开始具有与 General-purpose OS 类似的复杂度。

一旦 RDSM 被攻破，多个 Domain 的隔离边界都可能受到影响。

因此 RDSM 的设计目标应该是：

```text
Minimum necessary authority

Minimum necessary functionality

Clearly reviewable state transitions
```

Small TCB 也不仅仅意味着减少 Lines of Code。

一个只有 100 行代码、但能够接受未经验证的任意物理地址访问请求的组件，显然不是一个好的安全组件。

真正需要最小化的是：

```text
Trusted functionality

Attack surface

Privileged dependencies

State complexity

Unverifiable behavior
```

---

## 1.5.7 Principle 06 — Isolation by Construction

一个高质量的安全架构不应主要依赖开发者记住各种限制。

例如：

```text
Linux developers must remember never to
access OP-TEE memory.
```

这不是强安全隔离。

而下面的设计：

```text
Linux cannot access OP-TEE memory
even if its developers make mistakes.
```

才更接近 Isolation by Construction。

```text
Untrusted software performs an access
                |
                ▼
       Hardware permission check
                |
                ▼
              Denied
```

同样，RDSM 软件自身也应尽量通过接口设计、状态机和模块边界减少错误使用。

例如，MPT Manager 不应向任意 SBI Handler 暴露无条件修改物理权限的接口。

---

## 1.5.8 Principle 07 — Explicit State Transition

对于普通软件，某些短暂的状态不一致可能只是功能问题。

对于 RDSM，状态不一致可能意味着跨安全域的数据泄漏。

考虑 Domain Switch：

```text
Software current domain = OP-TEE

Active MPT = Linux MPT

satp = OP-TEE Page Table
```

这是一个危险的中间状态。

但它是否一定构成安全漏洞，需要进一步判断：

```text
Is lower-privilege code executing?

Can a nested trap observe this state?

Can an M-mode service perform accesses
using the wrong execution identity?

Can another hart make decisions
based on this inconsistent state?
```

因此，Domain Switch 不一定要求所有 CSR 在同一条指令中原子更新。

真正要求的是：

**不完整的安全状态转换不能被不可信执行路径或错误的授权决策所利用。**

这是一种更准确的 Context Switch Atomicity 定义。

---

# 1.6 RDSM 与传统 Security Monitor 的演进关系

RDSM 并不是一个完全脱离已有计算机体系结构的新概念。

它继承了许多成熟系统中的设计思想。

---

## 1.6.1 RDSM vs Arm TrustZone Secure Monitor

在传统 Arm TrustZone 系统中：

```text
                  EL3
          +----------------+
          | TF-A BL31      |
          | Secure Monitor |
          +-------+--------+
                  |
        +---------+---------+
        |                   |
        ▼                   ▼

     Normal World        Secure World
     +----------+        +----------+
     | NS-EL1   |        | S-EL1    |
     | Linux    |        | OP-TEE   |
     +----------+        +----------+
     | NS-EL0   |        | S-EL0    |
     | CA       |        | TA       |
     +----------+        +----------+
```

Secure Monitor 负责在不同 Security State 之间进行切换和管理。

在 RISC-V Supervisor Domain 模型中：

```text
                  M-mode
          +----------------+
          | OpenSBI / RDSM |
          +-------+--------+
                  |
        +---------+---------+
        |                   |
        ▼                   ▼

     Linux Domain        OP-TEE Domain
     +----------+        +----------+
     | S-mode   |        | S-mode   |
     | Linux    |        | OP-TEE   |
     +----------+        +----------+
     | U-mode   |        | U-mode   |
     | CA       |        | TA       |
     +----------+        +----------+
```

两者存在相似的设计思想。

| Arm TrustZone | RISC-V Supervisor Domain |
|---|---|
| EL3 Secure Monitor | M-mode RDSM |
| Security State | Supervisor Domain |
| SMC | SBI ECALL 等调用接口 |
| Secure / Non-secure Context | Domain Execution Context |
| SCR_EL3 等安全控制状态 | PMP / MPT / 相关 Domain 配置 |
| ERET | MRET |
| TZASC 等平台保护机制 | PMP、MPT、I/O Protection 等 |

但它们不是完全一一对应的。

例如，`mmpt.SDID` 并不是 RISC-V 版本的 `SCR_EL3.NS`。

`SCR_EL3.NS` 涉及 Arm Security State；SDID 则属于 RISC-V Supervisor Domain 相关的身份机制，具有不同的硬件语义和作用范围。

---

## 1.6.2 结合 OP-TEE 移植经验理解 RDSM

在你以前研究的 Armv7-A OP-TEE 移植中，Secure Monitor 切换通常涉及：

```text
SMC Entry
    |
    ▼
Save Normal World Context
    |
    ▼
Configure Security State
    |
    ▼
Restore Secure World Context
    |
    ▼
Return to Secure OS
```

而在 RISC-V 上，思路可以演进为：

```text
SBI ECALL
    |
    ▼
Enter M-mode
    |
    ▼
Identify Current Domain
    |
    ▼
Authorize Target Domain
    |
    ▼
Save Current Domain Context
    |
    ▼
Activate Target Protection
    |
    ▼
Restore Target Domain Context
    |
    ▼
MRET
```

本质上，两者都需要建立一个可信的跨安全边界执行机制。

区别在于，RISC-V 的 Supervisor Domain 模型可以表达不止两个逻辑安全域，并需要结合平台提供的物理资源隔离机制。

---

## 1.6.3 OpenSBI Domain Switch 的真实代码流程

现在直接进入 OpenSBI 代码。

重点文件：

```text
lib/sbi/sbi_domain_context.c
```

重点函数：

```c
sbi_domain_context_enter()

switch_to_next_domain_context()

sbi_domain_context_exit()
```

当前查阅版本的 `switch_to_next_domain_context()` 控制流如下。

```text
switch_to_next_domain_context()
                |
                ▼
        Identify current_dom
        Identify target_dom
                |
                ▼
 sbi_update_hartindex_to_domain()
                |
                ▼
    Swap supervisor CSR context
                |
                +--> sstatus
                +--> sie
                +--> stvec
                +--> sscratch
                +--> sepc
                +--> scause
                +--> stval
                +--> sip
                +--> satp
                |
                ▼
    Switch FP / Vector context
          when supported
                |
                ▼
    Save current trap context
    Restore target trap context
                |
                ▼
sbi_hart_protection_reconfigure()
                |
                ▼
       First entry or resume?
             /       \
            /         \
      First entry     Resume
           |             |
           ▼             ▼
 sbi_hart_switch_mode()  Return through
 or applicable stop path trap handling
```

这里是根据实际源码整理的调用和状态更新顺序。首次进入未初始化 Domain 时，还要区分当前 Hart 是否为该 Domain 的 Boot Hart。[GitHub](https://raw.githubusercontent.com/riscv-software-src/opensbi/master/lib/sbi/sbi_domain_context.c)

注意，这不是我们前面给出的理想化伪代码顺序，而是当前查阅代码中的实际执行顺序。

### 一个值得 Staff Engineer 深入思考的问题

从上述源码可以看到：

```text
Update software domain association
                 |
                 ▼
Swap CSR and trap context
                 |
                 ▼
Reconfigure protection backend
```

那么如果最后一步 Protection Reconfiguration 失败，会发生什么？

可能需要检查：

```text
Current domain association

Active supervisor CSR state

Trap frame contents

PMP / MPT state

Error propagation path
```

这些状态是否能够保持一致？

错误返回本身是否足以恢复之前的 Domain？

上层调用者是否具有明确的恢复机制？

在本章中，我们不能只凭这一段函数就断言存在安全漏洞，因为还需要结合完整调用链、平台约束及错误路径进行判断。

但这是非常有价值的 Security Code Review 切入点。

**阅读源码不应该只关注正常情况下代码是如何运行的，更应该分析代码在哪些条件下无法完成其安全承诺。**

---

## 1.6.4 RDSM vs Hypervisor

Hypervisor 和 RDSM 都具有资源管理与上下文切换能力。

但是其主要抽象不同。

```text
Hypervisor:

    Virtual Machine Management
```

```text
RDSM:

    Supervisor Domain Security Management
```

| 比较项 | Hypervisor | RDSM |
|---|---|---|
| 核心对象 | VM / vCPU | Supervisor Domain |
| 主要目标 | 虚拟化与 VM 隔离 | 系统级安全域隔离 |
| 地址管理 | G-stage Translation 等 | Physical Access Protection |
| 调度对象 | vCPU | 可选的 Domain Execution Context |
| 资源视角 | Guest-visible virtual resources | Security-domain resources |
| 是否必须依赖 H Extension | 硬件虚拟化通常需要 | 不一定 |
| 典型运行级别 | HS-mode | M-mode |

一个没有 H Extension 的 RV64 系统，依然可以利用 PMP 等机制构建多 Supervisor Domain 的 RDSM。

因此，RDSM 不必实现成 Hypervisor。

---

## 1.6.5 RDSM vs Separation Kernel

Separation Kernel 的设计目标与 RDSM 有较高的相似性。

```text
Partition A
Partition B
Partition C
       |
       ▼
Separation Kernel
       |
       ▼
Hardware Resources
```

其核心思想是通过可信的基础软件保证不同 Partition 之间的隔离，并允许经过明确控制的信息流。

RDSM 可以从 Separation Kernel 中借鉴：

```text
Spatial Isolation

Temporal Isolation

Controlled Information Flow

Static Resource Assignment

Minimal Trusted Services

Formal Security Properties
```

但是 RDSM 是否提供严格的 Temporal Isolation、实时调度保证等能力，取决于具体的平台和实现，并非 RDSM 这一架构角色天然提供的保证。

---

## 1.6.6 RDSM vs Microkernel

Microkernel 的重要设计思想是尽可能将非核心服务移出高权限层。

```text
+-----------------------------------+
| Filesystem | Driver | Network     |
| User-space Services               |
+-----------------------------------+
| Microkernel                       |
| IPC / Scheduling / Memory         |
+-----------------------------------+
| Hardware                          |
+-----------------------------------+
```

RDSM 可以借鉴这一思想，将不需要位于 M-mode 的复杂功能保留在 Supervisor Domain 内部。

例如：

| 功能 | 推荐位置 |
|---|---|
| Linux File System | Linux Domain |
| Secure Storage Service | OP-TEE Domain |
| TA Loading | OP-TEE Domain |
| Network Stack | Linux 或专用 Domain |
| MPT 管理 | RDSM |
| Domain Ownership Validation | RDSM |
| Domain Context Switch | RDSM 或相关可信管理层 |

其目的是避免 M-mode 逐渐承担所有系统功能。

---

## 1.6.7 四类架构思想的综合

| Architecture | RDSM 可以借鉴的思想 |
|---|---|
| TrustZone Secure Monitor | 安全上下文切换 |
| Hypervisor | 资源虚拟化和多执行环境管理 |
| Separation Kernel | 强隔离、受控信息流 |
| Microkernel | 最小可信核心、模块解耦 |
| OS Kernel | 内存生命周期、并发管理 |
| Distributed Systems | 多 Hart 状态同步、事务提交 |

RDSM 并不是简单复制其中某一种架构。

它更像是针对多 Supervisor Domain 安全需求，将这些成熟设计思想组合应用于 RISC-V 平台。

---

# 1.7 RDSM 的职责与非职责

## 1.7.1 RDSM 应该负责什么？

从系统设计角度，可以将 RDSM 的职责分成以下几个方面。

| Module | Responsibility |
|---|---|
| Domain Manager | 建立和维护安全域 |
| Resource Manager | 维护资源归属及授权 |
| Protection Manager | 配置 PMP、MPT 等机制 |
| Context Manager | 管理跨 Domain 执行状态 |
| Hart Manager | 协调 Hart 与 Domain 的关系 |
| Synchronization Manager | 维护跨 Hart 安全状态一致性 |
| SBI Service | 提供受控的管理接口 |
| Platform Security | 协调必要的 DMA、Interrupt、Device 隔离 |
| Lifecycle Manager | 初始化、撤销、销毁和安全回收 |

这些是我们课程所采用的参考职责划分，具体 RDSM 不一定需要实现所有模块。

---

## 1.7.2 RDSM 不应该负责什么？

一个典型的 RDSM 不需要直接实现：

| 功能 | 更适合的管理者 |
|---|---|
| Linux Process Scheduling | Linux Kernel |
| Linux Virtual Memory Allocation | Linux Kernel |
| TA Session Management | OP-TEE Core |
| TA ELF Loading | OP-TEE ldelf |
| GP Internal Core API | OP-TEE |
| Filesystem Management | OS |
| General-purpose Network Stack | OS |
| 普通应用 IPC | OS |
| Guest OS Process Management | Guest OS |
| 大量应用层安全协议 | Dedicated Service Domain |

为什么这些功能不应随意进入 RDSM？

因为它们不需要拥有控制整个系统安全边界的权限。

---

## 1.7.3 RDSM 与 OP-TEE Memory Manager 的职责边界

这部分与你目前的 SMMPT + OP-TEE 集成工作直接相关。

假设 OP-TEE 需要为一个 TA 分配 64 KiB 内存。

```text
TA requests memory
        |
        ▼
OP-TEE Virtual Memory Manager
        |
        ▼
Allocate physical pages
        |
        ▼
Create TA virtual mappings
```

如果这些物理页面已经属于 OP-TEE Domain，那么正常情况下，RDSM 不需要参与每一次 TA Page Allocation。

```text
Physical Memory
       |
       ▼
RDSM assigns region to OP-TEE Domain
       |
       ▼
OP-TEE manages assigned region
       |
       +--> TA A
       |
       +--> TA B
       |
       +--> Kernel Heap
       |
       +--> Trusted Thread Stack
```

两层管理关系如下：

| 管理层 | 核心问题 |
|---|---|
| RDSM | 这些物理页面属于哪个 Domain？ |
| OP-TEE | Domain 内部的页面如何分配和映射？ |

例如：

```text
RDSM:

    PA 0x90000000 ~ 0x93FFFFFF
    assigned to OP-TEE Domain
```

OP-TEE 可以继续使用自身的 Memory Manager：

```text
vm_map()
mobj
fobj
core_mmu
Page Table
```

来管理这块已经被授权的内存。

### 情况 A：OP-TEE 内部映射

```text
TA Memory Request
        |
        ▼
OP-TEE Allocator
        |
        ▼
OP-TEE Page Table Update
        |
        ▼
TA can access memory
```

一般不需要改变 Domain MPT 权限。

### 情况 B：OP-TEE 从 Linux 获得新的物理内存

```text
OP-TEE needs additional memory
              |
              ▼
Cross-domain allocation request
              |
              ▼
RDSM ownership validation
              |
              ▼
Physical memory reassignment
              |
              ▼
MPT permission update
              |
              ▼
OP-TEE receives physical memory
              |
              ▼
OP-TEE VM / Page Table management
```

这时 RDSM 才需要参与跨安全边界的资源管理。

这是进行 SMMPT + OP-TEE 集成时非常重要的一条设计原则：

**不要让每一次 TA Virtual Memory Mapping 都直接演变成一次 RDSM MPT Update。**

除非你的安全设计明确要求比 OP-TEE Domain 更细粒度的物理隔离，否则这样做很可能造成管理层次混乱、过高的 SBI 调用成本以及不必要的跨 Hart 同步。

---

## 1.7.4 RDSM 与 RSS 的职责边界

结合你目前研究的具有独立 RSS 核的 RISC-V Server SoC，可以采用如下参考架构。

```text
+-----------------------------------------+
| RSS / Hardware Root of Trust            |
|                                         |
| Secure Boot                             |
| Firmware Authentication                 |
| Root Key Management                     |
| Platform Lifecycle                      |
+--------------------+--------------------+
                     |
                     ▼
+-----------------------------------------+
| Application Hart M-mode                 |
|                                         |
| OpenSBI / RDSM                          |
|                                         |
| Supervisor Domain Management            |
| Runtime Resource Isolation              |
| MPT / PMP Management                    |
+--------------------+--------------------+
                     |
          +----------+----------+
          |                     |
          ▼                     ▼
     Linux Domain          OP-TEE Domain
```

| 比较项 | RSS | RDSM |
|---|---|---|
| 主要定位 | Platform Root of Trust / Security Subsystem | Supervisor Domain Security Manager |
| 典型执行位置 | 独立管理核 | Application Hart M-mode |
| 典型职责 | 镜像认证、根密钥、安全生命周期 | Runtime Domain Isolation |
| 主要信任阶段 | Boot 与平台安全服务 | Boot 后及 Runtime 安全管理 |
| 是否管理每次 Domain Context Switch | 通常不需要 | 取决于执行模型 |

具体职责仍然取决于 SoC 的实际安全架构。

RSS 可以通过可信启动链帮助建立 RDSM 的可信性，而 RDSM 负责维护运行期间的 Domain 隔离。

可以概括为：

```text
RSS helps establish platform trust.

RDSM maintains runtime domain isolation.
```

---

## 1.7.5 RDSM 不是一个 Scheduler

考虑 16-Hart 系统。

```text
Hart 0  ── Linux Domain

Hart 1  ── Linux Domain

Hart 2  ── OP-TEE Domain

Hart 3  ── Linux Domain

...

Hart 15 ── Linux Domain
```

RDSM 可能负责决定：

```text
Which domain is currently executing on a hart?
```

但 Linux 仍然负责：

```text
Which Linux process should execute?
```

OP-TEE 仍然负责：

```text
Which trusted thread should execute?
```

因此需要区分三个层次。

```text
RDSM Domain Execution Management
                 |
                 ▼
Operating System Scheduling
                 |
                 ▼
Application Execution
```

如果系统采用 Dedicated Hart Model，RDSM 甚至不需要实现复杂的跨 Domain 调度，只需要建立静态 Hart Assignment 和必要的生命周期管理。

如果采用 Shared Hart Model，才需要进一步研究 Domain Call、Domain Return、Preemption 和 Context Switch。

---

## 1.7.6 RDSM 的合理架构定位

综合前面的讨论，我们可以得到下面的 RDSM Reference Architecture。

```text
                     RDSM
+---------------------------------------------------+
|                                                   |
|                 Security Policy                   |
|                                                   |
|   Ownership   Authorization   Lifecycle Rules     |
|                                                   |
+-------------------------+-------------------------+
|                                                   |
|                 Core Managers                     |
|                                                   |
|   Domain Manager       Memory Manager             |
|   Context Manager      Hart Manager               |
|   Device Manager       Synchronization Manager    |
|                                                   |
+-------------------------+-------------------------+
|                                                   |
|               Protection Abstraction              |
|                                                   |
|     PMP       MPT       Interrupt       I/O       |
|                                                   |
+-------------------------+-------------------------+
|                                                   |
|                 Hardware Backend                  |
|                                                   |
+---------------------------------------------------+
```

RDSM 的核心价值并不是拥有大量的功能，而是能够维护一组明确的系统安全不变量。

---

# 1.8 实践：从没有 RDSM 的系统演进到多 Domain 安全系统

## Lab 01-A — Build the Security Architecture

这一节是 Chapter 01 的实践部分，同时也是后续 Mini-RDSM 工程的起点。

当前不急于实现完整的 MPT Walker，而是先建立正确的问题模型。

---

## 1.8.1 实验目标

设计一个包含 Linux 和 OP-TEE 的双 S-mode 系统，并通过逐步引入安全机制解决隔离问题。

参考平台：

| Resource | Configuration |
|---|---|
| Architecture | RV64 |
| Hart Count | 2，后续扩展至 16 |
| Firmware | OpenSBI |
| Domain A | Linux |
| Domain B | OP-TEE |
| Initial Protection | None / PMP |
| Advanced Protection | Smsd / SMMPT |
| Development Environment | WSL2 Ubuntu |
| Architecture Validation | QEMU |
| Debugger | gdb-multiarch |

为降低第一阶段实验复杂度，可以暂时使用两个独立 S-mode Bare-metal Payload 替代完整的 Linux 和 OP-TEE。

这样可以避免 Linux Driver、Buildroot 和 OP-TEE RPC 等复杂依赖干扰核心安全机制的验证。

---

## 1.8.2 Step 01 — 定义物理资源布局

使用以下教学内存布局。

```text
Physical Address Space

0x80000000  +--------------------------+
            | OpenSBI / Mini-RDSM      |
            | 2 MiB                    |
0x80200000  +--------------------------+
            |                          |
            | Domain A Private Memory  |
            |                          |
0x90000000  +--------------------------+
            |                          |
            | Domain B Private Memory  |
            | 64 MiB                   |
0x94000000  +--------------------------+
            | Shared Memory            |
            | 16 MiB                   |
0x95000000  +--------------------------+
```

对应 Resource Ownership Matrix：

| Region | Start PA | End PA（不含） | Owner | Domain A | Domain B |
|---|---|---|---|---|---|
| Firmware | `0x80000000` | `0x80200000` | RDSM | None | None |
| Private A | `0x80200000` | `0x90000000` | A | RWX | None |
| Private B | `0x90000000` | `0x94000000` | B | None | RWX |
| Shared | `0x94000000` | `0x95000000` | RDSM | RW | RW |

这张表应该先于任何 PMP 或 MPT 代码出现。

因为它表达的是系统的 Security Policy。

PMP 和 MPT 只是实现这张表的不同方式。

---

## 1.8.3 Step 02 — 定义 Security Invariants

本实验至少需要满足以下六个安全不变量。

| ID | Security Invariant |
|---|---|
| INV-01 | Domain A 无法读取 Domain B Private Memory |
| INV-02 | Domain A 无法修改 Domain B Private Memory |
| INV-03 | Domain B 无法访问 Domain A Private Memory |
| INV-04 | 两个 Domain 均无法访问 RDSM Private Memory |
| INV-05 | 两个 Domain 可以按照授权访问 Shared Memory |
| INV-06 | Domain 无法自行改变其物理资源授权 |

在后续开发过程中，无论代码架构如何变化，都需要重新验证这些不变量。

---

## 1.8.4 Step 03 — 实现最简单的 Software Policy Model

下面先实现一个不依赖 RISC-V Hardware 的策略模型。

它可以直接在 WSL2 Host 上编译运行。

其作用是验证 RDSM 的 Policy，不代表实现了真正的硬件隔离。

### `policy.c`

```c
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>
#include <assert.h>

#define PERM_NONE   0U
#define PERM_R      (1U << 0)
#define PERM_W      (1U << 1)
#define PERM_X      (1U << 2)

#define PERM_RW     (PERM_R | PERM_W)
#define PERM_RWX    (PERM_R | PERM_W | PERM_X)

enum domain_id {
    DOMAIN_A,
    DOMAIN_B,
    DOMAIN_COUNT
};

struct region {
    uintptr_t start;
    uintptr_t end;

    unsigned int perm[DOMAIN_COUNT];
};

static const struct region regions[] = {
    {
        .start = 0x80000000,
        .end   = 0x80200000,
        .perm  = {
            PERM_NONE,
            PERM_NONE
        }
    },
    {
        .start = 0x80200000,
        .end   = 0x90000000,
        .perm  = {
            PERM_RWX,
            PERM_NONE
        }
    },
    {
        .start = 0x90000000,
        .end   = 0x94000000,
        .perm  = {
            PERM_NONE,
            PERM_RWX
        }
    },
    {
        .start = 0x94000000,
        .end   = 0x95000000,
        .perm  = {
            PERM_RW,
            PERM_RW
        }
    }
};

static bool rdsm_check_access(enum domain_id domain,
                              uintptr_t pa,
                              size_t size,
                              unsigned int access)
{
    size_t i;

    if ((unsigned int)domain >= DOMAIN_COUNT)
        return false;

    if (size == 0 || access == PERM_NONE)
        return false;

    if (access & ~PERM_RWX)
        return false;

    for (i = 0;
         i < sizeof(regions) / sizeof(regions[0]);
         i++) {

        const struct region *r = &regions[i];

        if (pa < r->start || pa >= r->end)
            continue;

        /*
         * Reject accesses crossing this region.
         * Avoid computing pa + size directly.
         */
        if (size > r->end - pa)
            return false;

        return (r->perm[domain] & access) == access;
    }

    /* Default deny */
    return false;
}
```

这里实现了一个非常简化的 RDSM Software Policy Engine。

注意几个关键设计点。

### 第一：Caller Domain Validation

```c
if ((unsigned int)domain >= DOMAIN_COUNT)
    return false;
```

不能使用未经验证的 Domain ID 作为数组下标。

实际 RDSM 还必须从可信执行状态获取 Caller Domain，而不是直接相信 S-mode 传入的这个参数。

### 第二：完整访问范围检查

```c
if (size > r->end - pa)
    return false;
```

不能只检查起始地址。

例如：

```text
Start Address: 0x8FFFFFFC

Access Size: 8 bytes
```

访问的前半部分属于 Domain A，后半部分却跨越进入 Domain B。

这里同时避免了直接计算 `pa + size` 可能产生的整数溢出。

### 第三：Default Deny

```c
return false;
```

如果没有找到对应资源，默认拒绝。

### 第四：Permission Subset Check

```c
(r->perm[domain] & access) == access
```

这意味着请求的所有权限都必须被满足。

---

## 1.8.5 Step 04 — 编写 Negative Security Test

在同一个文件中添加：

```c
int main(void)
{
    /* Access to own memory */

    assert(rdsm_check_access(
        DOMAIN_A,
        0x80201000,
        8,
        PERM_RW));

    assert(rdsm_check_access(
        DOMAIN_B,
        0x90001000,
        8,
        PERM_RW));

    /* Cross-domain access */

    assert(!rdsm_check_access(
        DOMAIN_A,
        0x90001000,
        8,
        PERM_R));

    assert(!rdsm_check_access(
        DOMAIN_B,
        0x80201000,
        8,
        PERM_W));

    /* Firmware protection */

    assert(!rdsm_check_access(
        DOMAIN_A,
        0x80001000,
        8,
        PERM_R));

    assert(!rdsm_check_access(
        DOMAIN_B,
        0x80001000,
        8,
        PERM_W));

    /* Shared memory */

    assert(rdsm_check_access(
        DOMAIN_A,
        0x94001000,
        8,
        PERM_RW));

    assert(rdsm_check_access(
        DOMAIN_B,
        0x94001000,
        8,
        PERM_RW));

    /* Shared memory is not executable */

    assert(!rdsm_check_access(
        DOMAIN_A,
        0x94001000,
        4,
        PERM_X));

    /* Cross-boundary access */

    assert(!rdsm_check_access(
        DOMAIN_A,
        0x8FFFFFFC,
        8,
        PERM_R));

    /* Undefined physical region */

    assert(!rdsm_check_access(
        DOMAIN_A,
        0xFFFFFFFF,
        8,
        PERM_R));

    /* Invalid domain */

    assert(!rdsm_check_access(
        (enum domain_id)DOMAIN_COUNT,
        0x80201000,
        8,
        PERM_R));

    printf("All policy tests passed.\n");

    return 0;
}
```

编译命令：

```bash
gcc -std=c11 \
    -Wall \
    -Wextra \
    -Werror \
    -O2 \
    policy.c \
    -o policy_test
```

运行：

```bash
./policy_test
```

预期输出：

```text
All policy tests passed.
```

这里给出的是可在 Host 上编译的教学实现及预期结果，本章没有实际执行编译测试。

---

## 1.8.6 Step 05 — 分析这个软件模型的局限性

假设 Domain A 是恶意的。

它完全可以不调用：

```c
rdsm_check_access()
```

而是直接进行物理内存访问。

因此：

```text
Software Policy Engine alone
does not provide hardware isolation.
```

必须将策略模型转换为硬件保护状态。

```text
Resource Ownership Matrix
              |
              ▼
      Software Policy Engine
              |
              ▼
      Hardware Policy Compiler
              |
         +----+----+
         |         |
         ▼         ▼
       PMP        MPT
         |         |
         +----+----+
              |
              ▼
     Hardware Access Enforcement
```

这种架构具有一个额外的优势。

软件 Policy Engine 可以作为参考模型，用来与实际 Hardware Backend 的访问结果进行比较。

这有点类似处理器设计中：

```text
Architectural Reference Model

vs.

RTL Implementation
```

如果软件模型预测访问应该被拒绝，但实际硬件却允许访问，那么就需要检查：

```text
Hardware configuration

Permission encoding

Address matching

Domain identity

Fence synchronization

Hardware implementation
```

后续可以将这种方法发展为 Mini-RDSM 的 Differential Testing Framework。

---

## 1.8.7 Step 06 — 阅读和追踪真实 OpenSBI 源码

建议首先获取 OpenSBI 源码。

```bash
git clone https://github.com/riscv-software-src/opensbi.git

cd opensbi

git rev-parse HEAD
```

记录当前 Commit ID。

之后阅读 Domain 数据结构。

```bash
git grep -n 'struct sbi_domain {' -- include/

git grep -n 'struct sbi_domain_memregion' -- include/

git grep -n 'sbi_domain_thishart_ptr'
```

阅读资源授权逻辑。

```bash
git grep -n 'sbi_domain_check_addr'

git grep -n 'sbi_domain_is_assigned_hart'

git grep -n 'sbi_hsm_hart_start'
```

阅读 Domain Context Switch。

```bash
git grep -n 'sbi_domain_context_enter'

git grep -n 'sbi_domain_context_exit'

git grep -n 'switch_to_next_domain_context'
```

阅读 Hardware Protection Backend。

```bash
git grep -n 'sbi_hart_protection_reconfigure'

git grep -n 'sbi_hart_pmp_set'

git grep -n 'sbi_hart_pmp_fence'
```

建议最终自己整理出三张调用流程图。

| Flow | 研究目标 |
|---|---|
| Domain Initialization | 软件资源模型如何建立 |
| SBI HSM Authorization | 如何验证 Domain 的资源操作权限 |
| Domain Context Switch | 软件身份如何关联到硬件保护状态 |

不要急于记住所有函数实现。

本章只需要通过代码建立对 RDSM 软件职责的整体认知。

---

## 1.8.8 Step 07 — 使用 QEMU + GDB 观察保护状态

如果你的 OpenSBI 已经具有可运行的多 Domain QEMU 环境，可以进一步设置断点。

```gdb
target remote localhost:1234

break sbi_domain_context_enter

break switch_to_next_domain_context

break sbi_hart_protection_reconfigure

break sbi_hsm_hart_start

continue
```

在 Domain Switch 前后观察：

```gdb
info threads

info registers

p/x $mstatus

p/x $mepc

p/x $satp

p/x $pmpcfg0

p/x $pmpaddr0

p/x $pmpaddr1
```

如果使用的 QEMU 和 GDB Stub 支持暴露 Smsd CSR，还可以尝试：

```gdb
p/x $mmpt

p/x $msdcfg
```

标准 GDB/QEMU 环境不一定识别这些新 CSR，需要结合具体 QEMU Patch、Target Description 和工具链版本确认。

本阶段最重要的不是看到某个寄存器发生变化，而是理解下面三类状态之间的关系。

```text
Software State

    Current Domain Pointer
    Domain Descriptor
    Hart Assignment

Execution State

    satp
    mepc
    mstatus
    Trap Context

Protection State

    PMP
    MPT
    SDID
    Relevant Cached State
```

这三类状态必须在安全边界处保持正确的对应关系。

---

## 1.8.9 Step 08 — 完成硬件层 Negative Test

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| T01 | Domain A 读取自身内存 | Allowed |
| T02 | Domain A 写入自身内存 | Allowed |
| T03 | Domain A 读取 Domain B 内存 | Access Fault |
| T04 | Domain A 写入 Domain B 内存 | Access Fault |
| T05 | Domain B 读取 Domain A 内存 | Access Fault |
| T06 | Domain A 访问 RDSM 内存 | Access Fault |
| T07 | Domain B 访问 RDSM 内存 | Access Fault |
| T08 | Domain A 访问共享内存 | Allowed |
| T09 | Domain B 访问共享内存 | Allowed |
| T10 | Domain A 执行不可执行的共享内存 | Access Fault |
| T11 | Domain Switch 后访问新 Domain 内存 | Allowed |
| T12 | Domain Switch 后访问旧 Domain Private Memory | Access Fault |
| T13 | Domain A 请求启动仅属于 Domain B 的 Hart | Rejected |
| T14 | Domain A 请求从未授权地址启动 Hart | Rejected |

对于 T11 和 T12，建议在实验日志中同时记录：

```text
Hart ID

Previous Domain

Target Domain

Physical Address

Access Type

Expected Result

Actual Result

Trap Cause

Protection State
```

不要仅通过系统没有 Crash 来判定实验成功。

一个完全没有 Crash、却允许所有 Domain 互相访问内存的系统，是一个功能正常但安全失败的系统。

---

# 1.9 Chapter Summary

## 1.9.1 本章建立的核心知识体系

| 概念 | 核心理解 |
|---|---|
| Privilege Level | 软件可以执行哪些特权操作 |
| Security Domain | 软件可以使用哪些系统资源 |
| PMP | Region-based Physical Protection |
| SMMPT | Table-based Physical Protection |
| RDSM | 建立和维护系统级安全域 |
| Ownership | 资源归属与生命周期管理 |
| Permission | 某个主体被允许进行的访问 |
| Policy | 决定哪些行为应当被允许 |
| Mechanism | 提供执行与强制保护能力 |
| TCB | 安全属性依赖的可信组件集合 |
| Security Invariant | 系统运行过程中必须维持的安全属性 |

---

## 1.9.2 从操作系统设计角度理解 RDSM

可以建立下面这组类比。

| Hardware Mechanism | Trusted Software Manager |
|---|---|
| MMU | OS Virtual Memory Manager |
| Interrupt Controller | OS Interrupt Subsystem |
| Timer | OS Scheduler / Timer Subsystem |
| IOMMU | I/O Memory Management Subsystem |
| SMMPT | RDSM Physical Protection Management |

MMU 不会自动构建一个操作系统。

Interrupt Controller 不会自动实现中断子系统。

同样：

**SMMPT 不会自动构建一个安全的多 Domain 系统。**

硬件提供机制，而可信系统软件负责赋予这些机制正确的系统级语义。

---

## 1.9.3 RDSM 的本质定义

如果不局限于具体寄存器、PMP Entry 或 MPT Table Format，可以将 RDSM 理解为：

> 一个运行于可信管理层、负责建立安全域、管理资源归属、控制跨域执行、协调安全状态转换，并利用硬件机制维护系统安全不变量的软件组件。

用一个公式来总结：

```text
RDSM
    =
    Domain Identity Management
    +
    Resource Ownership Management
    +
    Access Control Policy
    +
    Hardware Protection Management
    +
    Execution Context Management
    +
    Security State Synchronization
```

其中，某些功能可以是静态配置，也可以是复杂的运行时管理，取决于系统需求。

---

# 1.10 Staff Engineer Level — Review & Design Questions

本章最后设计 15 道测试题。

题目不以记忆 CSR 和 API 为主要考察目标，而是要求从安全模型出发进行架构推导、源码审查、反例构造和设计取舍。

建议先独立画图、定义 Security Invariants，再回答问题。

---

## Question 01 — Privilege Is Not Trust

**难度：★★★★☆**

一个 RISC-V SoC 同时运行 Linux、OP-TEE 和一个独立的安全设备管理 OS，三个 OS 都运行在 S-mode。

有人提出：

> 只要三个 OS 使用不同的 `satp` 和 ASID，就可以保证它们之间的安全隔离。

请从 Threat Model、Page Table Ownership、Privilege Authority 和 Physical Address Protection 四个方面分析这个观点。

进一步说明在什么样的信任假设下，这个方案可以满足功能隔离要求，但无法满足强安全隔离要求。

考察重点：Privilege Isolation 与 Security Domain Isolation 的本质区别。

---

## Question 02 — Is RDSM Required Without SMMPT?

**难度：★★★★☆**

一个 RV64 SoC 不支持 SMMPT，但支持 64 个 PMP Entry 和 Smepmp。

平台只需要运行 Linux 与 OP-TEE，两个 Domain 的内存区域在启动时静态分配，运行期间不改变 Ownership。

请设计一个安全架构，并回答是否仍然需要 RDSM、普通 OpenSBI 能否承担 RDSM 的架构角色，以及什么时候才有必要引入 SMMPT。

考察重点：RDSM 的存在条件、机制与架构角色的区别。

---

## Question 03 — Hardware Correctness vs System Security

**难度：★★★★★**

假设硬件 SMMPT 实现经过了完整的形式化验证，并证明所有 Memory Access 都严格符合 MPT Permission。

是否可以据此证明整个 RDSM 系统是安全的？

请至少构造五类反例，分别考虑错误权限配置、Ownership、Stale Permission、DMA 和可信服务接口。

考察重点：Hardware Mechanism Correctness 与 System Security Correctness。

---

## Question 04 — Design a Minimal TCB

**难度：★★★★★**

你需要设计一个运行于 16-Hart Server SoC 上的 RDSM。

当前有以下候选功能：

```text
MPT Manager
SBI Dispatcher
Filesystem
Device Driver
Crypto Service
Network Stack
Domain Manager
Memory Ownership Manager
Attestation Service
TA Loader
Interrupt Management
```

请决定哪些功能需要进入 M-mode，哪些功能应该移到独立 Supervisor Domain。

对于每个组件，说明其所需权限、被攻破后的影响范围，以及移出 M-mode 后可能引入的安全依赖。

考察重点：Small TCB、Least Privilege、Privilege Decomposition。

---

## Question 05 — Ownership vs Permission

**难度：★★★★★**

某个物理页面属于 OP-TEE Domain，但 Linux 可以只读访问，另一个 Device Domain 可以通过 DMA 读取。

请设计这个页面的资源描述结构。

如果 Linux、Device Domain 和 OP-TEE 同时发起不同的资源操作请求，RDSM 应该如何判断谁具有修改权限、撤销权限和销毁资源的权力？

进一步讨论：是否可以只使用 MPT 来推导 Ownership？

考察重点：Resource Ownership Model。

---

## Question 06 — SBI Confused Deputy

**难度：★★★★★**

RDSM 提供如下 SBI Service：

```c
int sbi_copy_data(uintptr_t src_pa,
                  uintptr_t dst_pa,
                  size_t len);
```

Linux 自身没有访问 OP-TEE Private Memory 的权限，但这个 SBI Handler 运行在 M-mode。

请分析该接口可能破坏哪些安全属性，并重新设计它的 Caller Identity Validation、Address Range Validation、Authorization 和并发保护方式。

考察重点：Complete Mediation、Confused Deputy、Trusted Interface Design。

---

## Question 07 — Static vs Dynamic Protection

**难度：★★★★☆**

一个系统有 128 GiB RAM，Linux 和 TEE 的内存分配存在两种方案。

方案 A：启动时为 TEE 保留连续的 256 MiB 内存。

方案 B：TEE 根据运行时需求，从 Linux 动态获得任意离散页面。

请从 PMP Entry 消耗、MPT 内存开销、Domain Switch Latency、Memory Fragmentation、安全验证复杂度和资源利用率等维度比较两种方案。

考察重点：Architecture Trade-off，而不是单纯判断某种硬件机制更先进。

---

## Question 08 — Context Switch Atomicity

**难度：★★★★★**

分析下面的 Domain Switch 流程。

```c
int switch_domain(struct domain *target)
{
    current_domain = target;

    csr_write(CSR_SATP, target->satp);

    configure_mpt(target);

    restore_context(target);

    return 0;
}
```

请分析每两个操作之间可能存在的中间状态。

如果出现 Nested Trap、Protection Configuration Failure 或其他 Hart 读取 Domain 状态，系统应该如何保证安全？

请给出你认为合理的状态转换模型，并定义 Domain Switch 成功的提交条件。

考察重点：Atomicity、Failure Handling、Security Invariant。

---

## Question 09 — Source Code Review: OpenSBI Domain Context

**难度：★★★★★**

阅读：

```text
lib/sbi/sbi_domain_context.c
```

重点分析：

```c
switch_to_next_domain_context()
```

根据你实际使用的 Commit，整理以下操作的真实顺序：

```text
Update hart-domain association

Save old CSR context

Restore new CSR context

Save / restore trap context

Switch FP / Vector context

Configure protection
```

然后判断：如果 Protection Backend 返回错误，此时哪些状态已经被修改？调用者如何处理错误？是否存在明确的恢复机制？

要求用源码和调用链支持结论，不要仅凭函数名称进行推测。

考察重点：Security-oriented Source Code Review。

---

## Question 10 — Multi-Hart Revocation Semantics

**难度：★★★★★**

Linux Domain 同时运行于 16 个 Hart。

RDSM 在 Hart 0 上撤销某个物理页面的访问权限，并执行本地 `MFENCE.PA`。

RDSM 是否可以立即将该页面重新分配给 OP-TEE？

请分析其他 Hart、MPT Cache、In-flight Memory Access、Hart Offline 状态以及 DMA。

最后给出如下接口应该满足的安全后置条件：

```c
int rdsm_revoke_memory(struct domain *dom,
                       uintptr_t pa,
                       size_t size);
```

考察重点：Local Operation 与 System-wide Security Guarantee 的区别。

---

## Question 11 — RDSM vs OP-TEE Memory Manager

**难度：★★★★★**

假设 OP-TEE 中的 `vm_map()` 每次创建 TA Mapping 时，都会通过 SBI 请求 RDSM 更新 MPT。

请评价这种设计。

在什么安全模型下它可能是合理的？在普通 OP-TEE Domain Isolation 模型下，为什么可能属于错误的分层？

进一步考虑如何设计 OP-TEE Physical Memory Pool，使大多数 TA Mapping 不需要进入 M-mode。

考察重点：分层资源管理、职责边界、性能与安全取舍。

---

## Question 12 — Trusted OP-TEE Is Compromised

**难度：★★★★★**

假设 OP-TEE Core 被攻破，但 RDSM 和硬件保持正确。

请分析哪些安全属性应该继续成立，哪些安全属性已经无法继续保证。

特别考虑：

```text
Linux private memory

Other security domains

RDSM private memory

OP-TEE TA secrets

Shared memory

Secure devices
```

请为不同的资产重新定义其 TCB。

考察重点：Asset-specific TCB、Compromise Containment。

---

## Question 13 — Design for 256 Harts

**难度：★★★★★**

当前 Mini-RDSM 采用：

```c
spin_lock(&global_rdsm_lock);
```

保护所有 Domain Context、Memory Ownership 和 MPT 操作。

在 4-Hart 平台上运行良好，但扩展到 256 Hart 后性能显著下降。

请分析哪些操作需要全局序列化，哪些可以使用 Per-Domain Lock，哪些适合 Per-Hart State，以及如何避免锁优化破坏 Ownership Invariant。

要求至少提出两种架构方案并比较其正确性证明难度。

考察重点：Security Scalability、Concurrent Architecture。

---

## Question 14 — Fail-safe Recovery

**难度：★★★★★**

RDSM 正在执行页面转移：

```text
Linux -> OP-TEE
```

执行到以下状态：

```text
Linux permission revoked.

All remote harts acknowledged.

Page content cleared.

New ownership committed.

OP-TEE MPT update failed.
```

此时是否应该直接将页面恢复给 Linux？

请讨论数据语义、资源状态、授权状态以及硬件状态，并设计一个 Recovery 或 Quarantine State。

考察重点：Transactional Security、Rollback Boundary。

---

## Question 15 — Design RDSM From First Principles

**难度：★★★★★★**

你被要求为一个具有 16 Hart、独立 RSS、Linux、OP-TEE、IOMMU、AIA 和 SMMPT 的 Server SoC 从零设计 RDSM。

公司没有现成的 RDSM 架构，也没有强制的软件模块划分。

请首先不要编写代码，而是完成以下设计工作：

| Deliverable | Required Content |
|---|---|
| Threat Model | 攻击者能力及安全目标 |
| Trust Boundary | 可信与不可信组件 |
| TCB Definition | 每项安全属性依赖的组件 |
| Resource Model | CPU、Memory、Device、Interrupt |
| Domain Model | Identity、Lifecycle、Context |
| Authorization Model | Caller 与 Resource Permission |
| State Transition | Assign、Revoke、Switch、Destroy |
| Security Invariants | 各状态下必须成立的安全属性 |
| Hardware Mapping | PMP、MPT、DMA、Interrupt |
| Verification Plan | Negative Test、SMP Test、Fault Injection |

最后回答：

**如果必须删除你设计中的一半 M-mode 功能，你会删除哪些功能，又会如何重新建立剩余组件之间的信任关系？**

考察重点：Staff / Principal Engineer 层面的系统架构能力。

---

# 1.11 本章掌握程度自检

在进入 Chapter 02 之前，建议确认自己已经能够不借助规范，独立解释以下问题。

| Self-assessment | 掌握情况 |
|---|---|
| 能解释为什么 M/S/U 无法天然表达横向安全隔离 | □ |
| 能解释为什么 MMU 无法保护资源免受其管理者攻击 | □ |
| 能解释 PMP 与 SMMPT 的设计取舍 | □ |
| 能区分 Privilege、ASID、SDID、Software Domain ID | □ |
| 能区分 Ownership 和 Permission | □ |
| 能区分 Security Policy 和 Hardware Mechanism | □ |
| 能解释为什么 MPT 更新不等于安全撤销完成 | □ |
| 能分析 OpenSBI SBI HSM 的 Domain-aware Authorization | □ |
| 能追踪 OpenSBI Domain Context Switch 的主要代码路径 | □ |
| 能划分 RDSM、OP-TEE、Linux 和 RSS 的职责 | □ |
| 能设计最小的 Resource Ownership Matrix | □ |
| 能定义基本的 Security Invariants | □ |
| 能从安全角度分析异常路径和并发状态 | □ |

---

# 1.12 参考资料与源码阅读索引

| Reference | 本章研究重点 |
|---|---|
| [RISC-V SDAP Introduction](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html?utm_source=chatgpt.com) | Supervisor Domain 与 RDSM 定义 |
| [RISC-V Smsd Specification](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com) | SDID、mmpt、MFENCE.PA |
| [RISC-V Machine-Level ISA](https://docs.riscv.org/reference/isa/priv/machine.html?utm_source=chatgpt.com) | Privilege、PMP |
| [OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md?utm_source=chatgpt.com) | Domain Resource Model |
| [sbi_domain.h](https://github.com/riscv-software-src/opensbi/blob/master/include/sbi/sbi_domain.h?utm_source=chatgpt.com) | Domain Descriptor |
| [sbi_domain.c](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain.c?utm_source=chatgpt.com) | Domain Policy Check |
| [sbi_domain_context.c](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain_context.c?utm_source=chatgpt.com) | Domain Context Switch |
| [sbi_hart_protection.c](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_hart_protection.c?utm_source=chatgpt.com) | Hardware Protection Abstraction |
| [sbi_hart_pmp.c](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_hart_pmp.c?utm_source=chatgpt.com) | PMP / Smepmp Backend |
| [sbi_ecall_hsm.c](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_ecall_hsm.c?utm_source=chatgpt.com) | SBI Caller Context |
| [sbi_hsm.c](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_hsm.c?utm_source=chatgpt.com) | Hart Authorization |
| [OpenSBI Smsd RFC v7](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/?utm_source=chatgpt.com) | SMMPT 社区实现方向 |

**版本与实验说明：** 本章已经基于可访问的规范和真实 OpenSBI 源码核对主要函数及调用流程，但没有固定到单一 OpenSBI Commit，也没有实际运行 QEMU 多 Domain 实验。教学代码、参考资源布局及 Mini-RDSM 接口均为本课程设计，不能直接视为上游 API 或 Production-ready 实现。进入后续源码级实践时，需要固定 Spec Revision、OpenSBI Commit 和 QEMU Patch Baseline。

---

# Next Chapter

## Chapter 02 — Supervisor Domain Security Model

下一章将正式研究一个贯穿整个 RDSM 架构的核心抽象：**Domain**。

重点不是简单解释 Domain 是什么，而是深入研究：

```text
What exactly constitutes a domain?

How is a domain identified?

What resources belong to a domain?

How does a hart become associated with a domain?

What is the relationship between
software domain identity and hardware SDID?

Can a domain exist without a running hart?

Can a domain own memory without an active MPT?

What does it mean to destroy a domain?
```

Chapter 01 建立的是 RDSM 存在的设计依据；Chapter 02 将把这些设计思想转化为完整的 **Supervisor Domain Security Model**，并为后续 Domain Descriptor、Lifecycle State Machine、MPT Manager 和 Context Switch 的软件实现打下基础。

**本章最值得记住的一句话：RDSM 的价值不在于它能够修改多少硬件寄存器，而在于它能够保证这些寄存器、软件资源状态与系统安全策略始终满足同一组安全不变量。**
