# RISC-V SMMPT 深度技术课程

Part I · 架构基础与设计哲学 · Chapter 01–03

这一部分我们暂时不急于深入 MPTE 的 Bit Definition，也不急于编写 `mmpt` CSR 的初始化代码。

首先要解决的是一个更重要的问题：

为什么 RISC-V 在已经具备 Privilege Mode、MMU、PMP 和 Hypervisor 的情况下，仍然需要一套 Supervisor Domain Access Protection 架构？

理解了这个问题，后面的 MPT、SDID、RDSM、Domain Switching 就不再是彼此孤立的技术概念，而是为解决同一个安全架构问题所设计的不同机制。

## 学习目标

完成 Part I 后，应当具备以下能力：

1. 能从安全威胁模型出发，解释 PMP 为什么难以支撑大规模、动态的 Supervisor Domain 隔离。
2. 能清晰区分 `Privilege Isolation`、`Address Space Isolation` 和 `Security Domain Isolation`。
3. 能分析 `satp`、`hgatp`、PMP、SPMP、MPT、IOMMU 的职责边界。
4. 能解释 SMMPT 在整个 CPU Memory Access Pipeline 中的作用。
5. 能理解 Supervisor Domain、RDSM、SDSM 和 SDID 的架构关系。
6. 能初步设计一个 Linux + OP-TEE 双 Domain 的 RISC-V SoC 安全模型。
7. 面对具体的安全漏洞或访问异常，能够判断问题应从哪个架构层次开始排查。

**本篇规范基线**为 RISC-V Supervisor Domains Access Protection 的 Frozen 快照 `v0.9-bd7d394`（2026-12-11）。`Smsd` 是 ISA 扩展名，包含 `mmpt`、`msdcfg` 和 MPT 机制。`Smmpt` 沿用作本课程对机器级内存保护表机制的简称，也是 `Smmpt43` 等模式的名称前缀。移植时把规范提交、硬件或模拟器版本、固件分支一起记录，尤其要匹配 CSR 和 fence 语义。文中的双域内存布局和跨域调用流程是教学平台设计。 [官方 Frozen 文档](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/index.html) · [固定规范提交](https://github.com/riscv/riscv-smmtt/commit/bd7d394)

# Chapter 01 — 为什么 RISC-V 需要 SMMPT？

核心问题：PMP 已经可以保护物理内存，为什么还需要基于 Table 的隔离机制？

## 1.1 从一个真实的安全需求开始

假设我们正在设计一颗 `RISC-V Server SoC`，硬件配置如下：

| 组件         | 配置                                |
| ---------- | --------------------------------- |
| CPU        | 16 × RV64 Hart                    |
| DDR        | 16 GiB                            |
| Firmware   | OpenSBI / M-mode Security Manager |
| Normal OS  | Linux                             |
| Trusted OS | OP-TEE                            |
| 目标         | Linux 与 OP-TEE 物理内存隔离             |
| 后续需求       | Confidential Computing            |

现在有一个安全需求：

> Linux Kernel 即使被攻击者完全控制，也不能读取或修改 OP-TEE 的私有内存，包括 Trusted Application 的代码、数据、Heap 和 Stack。

注意，这里的攻击者不是普通的 Linux User Process，而是已经获得了 Linux Kernel 的最高控制权。

在这个威胁模型中，Linux 可以控制自己的页表、`satp`、S-mode 执行和分配给它的设备。可信方包括启动链、RDSM、负责强制访问控制的硬件，以及处理秘密的 OP-TEE 代码。前三章验证的属性是对 TEE 私有内存的**机密性与完整性**，以及跨域请求的授权。共享区由双方访问，按不可信输入处理。可用性、侧信道和物理攻击需要各自的威胁模型。

这意味着，我们不能再依靠 Linux 自己实现的权限管理保护 OP-TEE。

一个被攻击者控制的组件，不能作为阻止该攻击者访问资源的唯一安全执行者。

这是我们设计安全架构时最重要的原则之一。

### 1.1.1 先尝试利用 MMU 保护 OP-TEE

前三章共用以下示例物理地址。区间采用左闭右开，地址只是课堂配置，实际移植以 SoC 内存图和镜像链接地址为准。

| 区间 `[base, end)` | 用途 | 大小 |
| --- | --- | --- |
| `[0x8000_0000, 0x8020_0000)` | RDSM 固件、私有状态、MPT 表页 | 2 MiB |
| `[0x8020_0000, 0xC000_0000)` | Linux 私有 RAM | 1022 MiB |
| `[0xC000_0000, 0xC800_0000)` | OP-TEE 私有 RAM | 128 MiB |
| `[0xC800_0000, 0xC900_0000)` | Linux / OP-TEE 固定共享区 | 16 MiB |

其余 DDR 默认保留，设备 MMIO 单独授权。用 `0xC000_1000` 作为 TEE 私有测试数据页，用 `0xC800_1000` 作为共享测试数据页。

第一种设计方案是：

在 Linux 中将 `0xC000_0000 ~ 0xC7FF_FFFF` 标记为 Reserved Memory，不允许 Kernel Memory Allocator 使用。

这样是不是就保护了 OP-TEE？

答案是否定的。

Reserved Memory 只是告诉 Linux：“这块内存不要当成普通内存使用。”

但是 Linux Kernel 自己有权修改页表。

例如，攻击者可以尝试构造下面的映射：

```bash
Linux Virtual Address
    0xFFFF_FFC0_1000_0000
           |
           | Malicious PTE
           v
Physical Address
    0xC000_1000
           |
           v
OP-TEE Private Data
```

如果没有独立的物理访问保护机制阻止 Linux 访问这块 PA，恶意 Linux 就可以通过自己建立的映射读取目标内存。

因此，我们得到第一个结论：

MMU 能够让 Linux 隔离其管理的进程，但不能单独保证 Linux 本身与另一个同权限级别的安全 OS 互相隔离。

原因不是 MMU 的实现不够完善，而是 MMU 的页表控制权本来就交给了操作系统。

### 1.1.2 为什么提高 OP-TEE 的权限级别不是唯一答案？

可以提出另一种方案：

让 OP-TEE 运行在 M-mode，而 Linux 运行在 S-mode。

这样可以利用 RISC-V 已有的权限层级：

```
M-mode
  └── OP-TEE / Security Monitor

S-mode
  └── Linux

U-mode
  └── Linux Applications
```

这在某些系统中确实可行，传统 RISC-V TEE 也可以采用 M-mode Security Monitor 管理安全执行环境的设计。

但它带来了另一个问题：M-mode 原本承担底层 Firmware、Trap、Hart 管理、硬件安全策略等职责。

如果把规模较大的 Trusted OS 全部放到 M-mode，就可能扩大具有最高硬件权限的软件代码规模。

我们更希望达到：

```
M-mode
   Small Trusted Security Manager

S-mode Domain A
   Linux

S-mode Domain B
   OP-TEE
```

这样：

- M-mode 保留最核心的硬件控制权。
- Linux 仍然是 S-mode OS。
- OP-TEE 也可以作为独立的 S-mode OS。
- 两者之间通过硬件机制实施物理内存隔离。
- 不需要让全部 Trusted OS 代码都获得 M-mode 权限。

注意，这不意味着所有 RISC-V OP-TEE 实现都必须采用双 S-mode Domain。它是本课程要研究的一种目标架构，而不是 OP-TEE 的唯一部署方式。

## 1.2 RISC-V Privilege Model 的设计目标与局限

RISC-V 传统权限体系可以概括为：

![](img/smmpt_riscv_privelage_arch.png)

这种体系本质上是按照软件功能与控制权限分层：

- Machine Firmware 管理 Supervisor。
- Supervisor 管理 User Process。
- User Process 不能直接控制 Supervisor 的关键资源。

但请思考：

如果系统中存在两个 S-mode OS，Linux 和 OP-TEE，谁来控制谁？

按照传统 Privilege Model，它们拥有相同的基本架构权限。

这就暴露了一个基础问题：

Privilege Level 描述软件具备什么级别的控制能力，却不直接描述软件属于哪个独立的信任边界。

### 1.2.1 Privilege 与 Trust 是两个不同维度

举一个更容易理解的例子。

一台服务器有三个管理员：

- 管理员 A 负责公司 A 的系统。
- 管理员 B 负责公司 B 的系统。
- 管理员 C 负责底层平台。

管理员 A 和管理员 B 都具有各自系统内的最高管理权限，但不能因此允许 A 访问 B 的敏感数据。

对于硬件架构也是一样：

```bash
Privilege Level:
    S-mode == S-mode

Security Domain:
    Domain A != Domain B
```

因此，我们需要把权限模型扩展为两个维度：

```bash
SecurityContext=(PrivilegeLevel, Domain)
```

这只是帮助理解的抽象模型，真实硬件还包括地址转换状态、设备上下文和其他安全属性。

例如：

```bash
(S-mode, Domain A)  → Linux
(S-mode, Domain B)  → OP-TEE
(M-mode, Root)      → RDSM
```

这样就不必依靠更高的 Privilege Level 来区分每个 OS 的安全归属。

这正是 Supervisor Domain 架构希望建立的能力。

## 1.3 使用 PMP 是否可以解决？

答案是：可以解决一部分问题，并且对静态隔离来说往往已经足够。

这是我们理解 SMMPT 动机时非常重要的一点。

不能简单地认为 PMP 是旧机制，所以一定不能实现 TEE。

### 1.3.1 PMP 的本质

PMP（Physical Memory Protection）由 M-mode 控制，能够对低权限软件发起的物理地址访问实施 R/W/X 检查。

每个 PMP Entry 通常包含：

```bash
PMP Entry
    |
    +-- Address Matching
    |      TOR / NA4 / NAPOT
    |
    +-- Permissions
    |      R / W / X
    |
    +-- Lock
           L
```

其作用可以理解为：

```bash
Memory Access
    |
    v
Physical Address
    |
    v
PMP Address Matching
    |
    v
Permission Check
    |
    +-- ALLOW
    |
    +-- DENY
```

注意，PMP 由每个 Hart 的配置状态决定。同一个物理地址，在两个 Hart 上可以因为 PMP 配置不同而得到不同的访问结果。

### 1.3.2 使用 PMP 构建 Linux / OP-TEE 隔离

假设系统将两个 OS 固定在不同 Hart 上运行。

```bash
Hart 0 - Hart 11
    |
    +-- Linux
    +-- PMP Policy A

Hart 12 - Hart 15
    |
    +-- OP-TEE
    +-- PMP Policy B
```

可以为 Linux 配置：

```bash
Linux Memory       RWX
OP-TEE Private     ---
Shared Memory      RW-
Firmware Memory    ---
```

为 OP-TEE 配置：

```bash
Linux Memory       --- / selected access
OP-TEE Private     RWX
Shared Memory      RW-
Firmware Memory    ---
```

这里假设物理内存分区固定、PMP Entry 足够，并且所有未授权区域也经过正确的保护策略处理。

结果就是：

Linux 即使使用自己的页表将 OP-TEE Private Memory 映射成可读，也会被 PMP 拒绝。

所以，PMP 确实可以构建不同 S-mode 软件之间的硬件隔离。

这不是理论上的可能性。OpenSBI 的 `Domain Framework` 就包含使用 PMP 等机制实施系统分区隔离的设计。

OpenSBI Domain Framework 的设计可以沿三步理解。首先用一份软件策略描述域可用的 Hart、物理区域权限和下一阶段入口。随后为当前 Hart 选择活动域。最后在启动或切换时，把活动域策略配置到 PMP 等硬件后端。软件还可用同一份策略检查 SBI 请求，例如验证 HSM 启动地址。§3.9 会沿源码走完这三步。 [OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md)

## 1.4 PMP 的第一个局限：Region 数量与内存碎片

OP-TEE 团队说“动态内存”时，先问分配的是哪一层的资源。

| 场景 | 物理页最初来自哪里 | 跨域权限如何变化 |
| --- | --- | --- |
| 加载 TA 或为 TA 分配栈、堆 | OP-TEE 已有的私有内存池 | 私有池的域权限保持原样，变化发生在 OP-TEE 分配器和域内页表 |
| OP-TEE Dynamic Shared Memory | 由普通世界分配和注册的非安全页，可以不连续 | 页面仍是非安全共享数据。若平台只给 TEE 一块固定共享区，动态注册还需要兼容的固定池或可信授权机制 |
| 教学平台扩大 TEE 私有池，或机密 VM 按需接收 4 KiB 页 | 原先由 Host 使用的物理页 | 先撤销旧域和设备的访问，再按生命周期清理并授予新域 |

第三种场景展示了碎片化的来源。第一阶段把 TEE 私有池固定下来，就可以先交付静态双域。第二种场景也直接影响移植。本机复核的 OP-TEE `plat-virt/conf.mk` 强制启用 `CFG_CORE_DYN_SHM` 并关闭 `CFG_CORE_RESERVED_SHM`，所以表中的固定共享区需要适配选定平台的传输和共享缓冲区来源。应从 OP-TEE 实际注册的页反推 MPT 授权范围。 [OP-TEE RISC-V virt 配置](https://github.com/OP-TEE/optee_os/blob/master/core/arch/riscv/plat-virt/conf.mk)

### 1.4.1 PMP 为什么开始变得困难？

PMP 的基本描述单位是物理地址区域（Region）。

一段满足自然对齐和大小要求的连续区间可以用一个 NAPOT 条目表示。TOR 用前一个 `pmpaddr` 作为下界，即便前一条为 OFF。常规 PMP 中编号最小、命中访问任一字节的活动条目必须覆盖整次访问，否则访问失败。在实现了 PMP 条目的 Hart 上，S/U 有效权限的访问没有匹配条目时会被拒绝。估算条目之前，先读目标 Hart 的实际条目数、粒度和锁定配置。 [RISC-V 特权规范 PMP](https://docs.riscv.org/reference/isa/priv/machine.html#physical-memory-protection)

在 16 个可用条目的教学配置中，取一段对齐的 256 KiB 物理区，交替分配 4 KiB 给 TEE 和 Linux。按“逐个拒绝 TEE 碎片，再用一条低优先级规则放行这段”的直接策略，Linux 侧需要 32 条拒绝规则和 1 条放行规则，固件区和 MMIO 还需要另算。评估的是明确的编码方案与布局，工程上也可以通过合并区间、分池或改变优先级布局降低开销。

### 1.4.2 为什么不直接增加 PMP Entry 数量？

我们可以设想增加到 `256`、`1024`，甚至更多。

但需要注意，PMP 是配置在 Hart 上的硬件保护机制。

随着 Entry 数量增加：

- CSR 配置状态增多。
- 硬件地址匹配成本可能增加。
- Context Switch 时需要处理更多配置状态。
- 不同 Hart 的保护策略同步更复杂。
- 硬件设计面积、功耗和时序实现存在取舍。

这些开销并非每一项都会严格线性增长，具体取决于硬件实现，但“无限增加 PMP Entry”并不是经济有效的通用方案。

### 1.4.3 为什么 Server SoC 特别容易遇到这个问题？

因为 Server OS 对 Memory 的使用具有强烈的动态性。

例如：

- Linux 动态分配和回收 4KiB 页面。
- 多个机密工作负载从 Host 分配器获得不连续的物理页。
- `Confidential VM` 需要动态分配机密内存。
- 内存在不同 Domain 之间授权、撤销和重新分配。
- 多个独立安全域同时运行。
- 大量内存区域可能既不连续，也不具备一致的权限。

如果系统有 16GiB DDR，以 4KiB 页面计算：

```bash
N(pages) = (16 * 2^30) / 4096 = 4_194_304
```

这不代表 MPT 必须保存四百多万个独立表项，也不代表 PMP 一定需要同样多的 Entry。

它只是说明：系统的内存管理粒度可能达到数百万个页面，而传统 PMP 的资源描述模型主要面向有限个物理区域。

当需要动态地追踪大量页面的所有权时，Region-based PMP 不再是最自然的数据结构。

## 1.5 PMP 的第二个局限：动态重编程

现在再提出一个更复杂的问题。

假设我们允许 Linux 将一个物理页面转交给 OP-TEE。

初始：

```bash
Physical Page P

Owner: Linux

Linux: RW
TEE:   No Access
```

转移之后：

```bash
Physical Page P

Owner: OP-TEE

Linux: No Access
TEE:   RW
```

如果使用 PMP，这意味着相关 Hart 的 PMP 配置可能需要修改。假设旧策略有一条低优先级的大范围允许规则，更新时若先把高优先级拒绝条目置 OFF，旧域可能暂时落到允许规则。原型可以要求相关 Hart 先停留在可信 M-mode 的更新点，写完整组配置，执行平台及 ISA 要求的同步，再恢复 S-mode。涉及分页时，PMP 改动后按特权规范做全地址 `SFENCE.VMA`，有 H 扩展时还要核对相应的 `HFENCE` 要求。 [PMP and Paging](https://docs.riscv.org/reference/isa/priv/machine.html#physical-memory-protection-and-paging)

### 1.5.1 为什么不能简单地修改两个 Entry？

假设系统有 16 个 Hart：

```bash
Hart 0    Linux
Hart 1    Linux
Hart 2    Linux
...
Hart 11   Linux
Hart 12   OP-TEE
...
Hart 15   OP-TEE
```

当 Page P 从 Linux 转移给 OP-TEE 时，必须保证：

任何 Linux Hart 在转移完成后，都无法继续访问 Page P。

因此，至少需要考虑：

1. 禁止 Linux 发起新的相关访问。
2. 处理正在执行或尚未完成的访问。
3. 在所有相关 Hart 上撤销旧权限。
4. 确保权限更新已经成为硬件实际使用的状态。
5. 处理数据清理、`缓存`及其他平台相关要求。
6. 为 OP-TEE 建立新的访问权限。
7. 向软件报告内存转移完成。

对于 PMP，这通常涉及多个 Hart 的本地硬件配置更新。

如果频繁执行这样的操作，成本就会不断积累。

还要特别注意，`PMP Lock` 机制及 `Smepmp` 的扩展策略可能限制某些配置的运行时修改。因此动态系统必须在 Boot 阶段正确设计可变与不可变的保护边界。

### 1.5.2 PMP 的局限其实是数据结构与管理方式的问题

到这里，可以重新总结 PMP 的特点：

| 方面                   | PMP        |
| -------------------- | ---------- |
| 权限管理粒度               | 物理区域       |
| 配置存储位置               | Hart 本地寄存器 |
| 动态更新                 | 需要修改相关硬件配置 |
| 内存碎片管理               | 不够灵活       |
| 静态安全分区               | 非常合适       |
| 大规模动态 Page Ownership | 扩展性受限      |

到这里，SMMPT 的设计动机已经逐渐清晰。

RISC-V 需要的是一种：

- 能够描述大量非连续物理页面；
- 可以通过内存中的数据结构动态维护；
- 不必为每个页面提供独立 `PMP CSR`；
- 能够随着 Domain 运行状态选择不同权限映射；
- 可以由 M-mode 统一管理的物理访问控制机制。

下一步自然会想到：既然操作系统利用 Page Table 管理大量虚拟内存页面，是否也能采用类似的数据结构来管理物理内存权限？

这就是 MPT 的设计出发点。

## 1.6 SMMPT 的设计思想：把访问权限组织成 `Memory Protection Table`

理解 SMMPT 最简单的方法，是从它和 MMU 的相似性入手，再找出它们本质上的不同。

### 1.6.1 MMU 是怎么解决大量页面管理问题的？

以 Sv39 为例：

```bash
Virtual Address
      |
      v
   satp.PPN
      |
      v
  Root Page Table
      |
      v
  Intermediate Table
      |
      v
   Leaf PTE
      |
      v
Physical Address + Permissions
```

多级 Page Table 的好处在于：

- 数据结构保存在内存中。
- 可以描述大量虚拟页面。
- 不需要为每个页面创建一个独立 CSR。
- 可以按需分配页表。
- 可以通过 TLB 缓存转换结果。

但 MMU 解决的是：

```bash
VirtualAddress -> PhysicalAddress
```

并同时实施虚拟地址空间中的访问权限。

### 1.6.2 如果只想检查物理内存权限呢？

SMMPT 的思路可以概括为：

```bash
Physical Address
      |
      v
Current Supervisor Domain
      |
      v
Memory Protection Table
      |
      v
Find MPTE
      |
      v
Check R / W / X
      |
      +-- Allow
      |
      +-- Deny
```

核心区别是：

MPT 不将一个物理地址转换成另一个地址，而是回答当前 Domain 是否有权访问这个物理地址。

例如，同一个物理地址：

```bash
PA = 0xC000_1000
```

对于 Linux Domain：

```bash
MPT_Linux[PA] = No Access
```

对于 OP-TEE Domain：

```bash
MPT_TEE[PA] = Read + Write
```

这样即使 Linux 能通过自己的页表得到 `PA=0xC000_1000`，它仍然不能完成对这块内存的访问。

`MPT` 从物理地址出发进行权限查询，不依赖 Linux 对自身页表的诚实配置。

这正是将访问控制放在 OS 控制边界之外的意义。公开规范也明确指出，**MPT 不执行地址转换**，而是根据物理地址提供访问权限。

同样的 256 KiB 交错窗口，在 `Smmpt43` 最底层用四个普通叶 MPTE 表达。每个 MPTE 覆盖 64 KiB，其中 16 个权限组各管 4 KiB。若窗口位于同一个 32 MiB 对齐区间，且这棵表原本为空，单个域需要 root、中间层和最低层各一张 4 KiB 表。这里的 4 个有效条目和 12 KiB 表页分配是两项不同成本。大片同权地址可选用更高层的叶条目。 [Smmpt43 表格式](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

### 1.6.3 MPT 与 Page Table 相似，但控制权完全不同

| 属性    | MMU Page Table             | MPT                         |
| ----- | -------------------------- | --------------------------- |
| 输入    | 虚拟地址或 Guest PA             | Supervisor Physical Address |
| 目的    | 地址转换与访问权限                  | Domain 级物理权限检查              |
| `根表寄存器` | `satp` / `vsatp` / `hgatp` | `mmpt`                      |
| 典型管理者 | OS / Hypervisor            | M-mode `RDSM`                 |
| 查询结果  | 目标地址及权限                    | R/W/X 权限                    |
| 缓存    | `TLB`                        | `MPT 相关权限缓存`                  |
| 安全边界  | OS/VM 内部                   | Supervisor Domain 之间        |

这里最重要的不是数据结构，而是控制权。

Linux 可以修改自己的 Page Table，却不能修改受 `RDSM` 保护的 `MPT`。

因此，Linux 的管理权限只在它被允许访问的物理资源范围内有效。

## 1.7 SMMPT 引入之后，整个 TEE 架构发生了什么变化？

传统设计往往依靠 Privilege Level 建立隔离：

```bash
          Higher Privilege
                 |
                 v
      Security Monitor / TEE
                 |
                 v
             Normal OS
```

在 Supervisor Domain 模型中，可以把多个 OS 组织在同一个基本权限层级：

```bash
                  M-mode
                  RDSM
                    |
          +---------+---------+
          |                   |
          v                   v
    Domain A              Domain B
    Linux                 OP-TEE
    S-mode                S-mode
          |                   |
          v                   v
      MPT_A                  MPT_B
          |                   |
          +---------+---------+
                    |
                    v
             Physical Memory
```

这是概念化的安全架构，而非要求每个产品都采用完全相同的软件分层。

### 1.7.1 最根本的改变：从 Privilege-based Trust 转向 `Domain-based Trust`

以前我们可能会认为：

S-mode 软件具有比 U-mode 更高的权限，所以它天然可信。

但在 Confidential Computing 场景下，Host Kernel/Hypervisor 完全可能属于不可信侧。

因此，安全性不能只依赖 Privilege Level。

安全模型需要表达：

- Host 对自己的资源具有管理权限。
- Trusted Domain 对自己的敏感资源具有控制权。
- Host 即使拥有 S/HS-mode 权限，也不能越过 Domain 边界。
- `RDSM` 在最小可信底座内维护跨 Domain 的隔离策略。

### 1.7.2 缩小 TCB

TCB（Trusted Computing Base）指保证某一安全属性成立所必须信任的硬件、软件和配置集合。

如果要求整个 Linux Kernel 都可信，TCB 会非常大。

如果 Linux 与 OP-TEE 由底层硬件隔离：

```bash
Common TCB
    |
    +-- Hardware Isolation
    +-- RDSM
    +-- Security Root of Trust
    +-- Relevant Platform Firmware
```

则 Linux 不再必须成为 OP-TEE 私有内存保密性的可信组成部分。

但要注意，OP-TEE 自己的代码仍然属于其服务的 TCB。RDSM、芯片实现以及负责授权的固件也必须可信。

将 OP-TEE 放在独立 Domain 中，并不意味着 OP-TEE 不需要进行内部漏洞防护。

### 1.7.3 SMMPT 不能独立提供完整的机密计算

这一点很重要。

SMMPT 可以帮助实现物理内存访问控制，但不会自动提供：

- Boot Image Authentication。
- `Remote Attestation`。
- Memory Encryption。
- DMA 隔离。
- `Secure Interrupt Routing`。
- Secure Debug。
- Side-channel Resistance。

这些能力需要其他架构扩展、硬件模块及可信软件共同完成。

因此：

```bash
SMMPT != {完整的 Confidential Computing}
```

SMMPT 是其安全隔离基础之一，而不是整个 Confidential Computing 系统。

## 1.8 用一个真实工程场景比较 PMP 与 MPT

现在回到最初的 16-Hart SoC。

假设存在两类产品需求。

场景 A：固定分区的嵌入式安全系统

- 4 个 Hart。
- Linux 和 Trusted OS 使用固定物理内存。
- 基本没有动态跨域内存转移。
- Device 分区固定。
- PMP Entry 足够。

对于这种系统，PMP 可能更加直接，内存开销也更容易控制。

场景 B：RISC-V Server Confidential Computing

- 16 个 Hart。
- Linux Host 与多个 Trusted Domain。
- 不同 Domain 随时可能获得或释放物理内存。
- 分配粒度可能是 4KiB。
- 同一 Hart 需要运行不同 Domain 的软件。
- 内存频繁共享与撤销。

这样的系统更适合采用可扩展的、由 M-mode 管理的 MPT 结构。

但 MPT 自身也带来代价：内存中的表结构需要额外存储空间，硬件需要执行 MPT Walk，并处理`缓存一致性`与`权限更新同步`问题。

所以，`SMMPT` 并不是消除所有复杂性，而是把有限 Region 的配置问题，转化为可扩展的`表管理`与`缓存同步`问题。

### 1.8.1 实战一：画出 PMP 基线，再验证条目优先级

先为 Linux 写出课程内存图对应的 PMP 草案，按照优先级从高到低排列。对数据 load，预期结果如下。实际移植中可按代码和数据所在的区间细化 RWX。设备、中断和剩余 DDR 需要自己的授权策略。

| 编号 | NAPOT 范围 | 权限 | 对照地址与结果 |
| --- | --- | --- | --- |
| 0 | `[0x8000_0000, 0x8020_0000)` | 无 | `0x8001_0000` 被拒绝，即使条目 1 也覆盖它 |
| 1 | `[0x8000_0000, 0xC000_0000)` | RWX | `0x8020_0000` 允许 |
| 2 | `[0xC800_0000, 0xC900_0000)` | RW | `0xC800_1000` 允许 |
| 未匹配 | TEE 私有区 | 默认拒绝 | `0xC000_1000` 被拒绝 |

假设 PMP 粒度支持这些区间，用 `pmpaddr = (base >> 2) | ((size >> 3) - 1)` 编码条目 0、1、2，分别得到 `0x2003_FFFF`、`0x27FF_FFFF`、`0x321F_FFFF`。在 OP-TEE 的静态 PMP 策略里，先列出 TEE 私有区和共享区，验证 Linux 私有页走默认拒绝。 [RISC-V NAPOT 编码](https://docs.riscv.org/reference/isa/priv/machine.html#physical-memory-protection)

从仓库根目录跑实验，先验证环境，再沿 Lab 07 说明完成练习。

```sh
(cd labs/lab07-pmp-isolation-access-fault && ./build.sh smoke)
```

Smoke 使用开放式 PMP baseline 和 MPRV load。完成 Lab 07 的练习后，用 `./build.sh test` 验证高优先级 deny、只读、读写和关闭窗口四种状态。读回 PMP CSR，并记录预期拒绝的 `mcause=5/7` 和 `mtval`。本实验的探针在 M-mode 用 `MPRV=1, MPP=S` 发起数据访问。把低优先级测试规则保留在实验环境，课程中 Linux 的默认拒绝策略仍按上面的权限表设计。 [Lab 07 操作和预期](../../labs/lab07-pmp-isolation-access-fault/README.md)

本章交付一张带地址、粒度、访问方向和条目预算的图。下一章用同一个 TEE 私有 PA 对照页表故障、PMP 故障和 MPT 故障。

### Chapter 01 总结

这一章需要真正记住四个判断：

1. MMU 隔离的是由对应 OS/Hypervisor 管理的地址空间，不天然隔离两个互不信任的 S-mode OS。
2. PMP 能实现 Supervisor Domain 之间的物理隔离，但在大量碎片化页面和动态重配置场景下扩展性有限。
3. MPT 使用物理地址进行权限查询，由 `RDSM` 维护，普通 Supervisor 软件不能自行改变其安全边界。
4. SMMPT 是内存访问控制机制，不等于完整 TEE，也不等于 Confidential Computing。

## Chapter 01 — Staff Engineer 级测试题

建议先独立完成这些题目，再查看参考要点。

10 道场景题 · 每题 10 分

查看参考要点

Q1. 你正在设计一个双 S-mode OS 系统。Linux 使用 Sv48，并且所有 OP-TEE Private Memory 都没有出现在 Linux Page Table 中。评审认为这已经足够安全，你如何证明或反驳？
需要区分页表配置与页表修改权。被攻陷的 Linux 可以建立新的映射；应通过独立的 PMP/MPT 访问控制拒绝目标 PA，不能仅依赖 unmapped 或 reserved-memory。


Q2. 一个 8-Hart SoC 只有 16 个 PMP Entry，TEE 占用连续 64MiB，设备和 MMIO 都是固定分区。是否必须引入 SMMPT？
不必。先评估 PMP Region 编码、优先级、资源数量与安全策略。若静态布局能被正确表达，PMP 可能更简单。需要同时审查 DMA 与设备隔离。


Q3. 为什么动态分配的 4KiB TEE 页面会给 PMP 带来压力？如果这些页面恰好连续，结论是否变化？
碎片化导致大量 Region。连续且权限一致的页面可以合并为较大 Region；问题与页面数量、地址连续性和权限分布均有关。


Q4. RDSM 修改一个 PMP Entry，随后向 Linux 返回成功。另一 Hart 仍使用旧配置继续访问被撤销的内存。问题的本质是什么？
PMP 是 Hart 本地状态，修改一个 Hart 不等于修改所有 Hart。需要跨 Hart 的权限撤销协议、完成确认、并发访问约束和适当的执行同步。


Q5. 某工程师提出把 OP-TEE 全部放到 M-mode，认为这样无需设计 Supervisor Domain。请从 TCB、权限、安全性和维护成本进行评价。
属于可行的替代架构，但会扩大 M-mode 高权限代码范围；评估代码量、故障隔离、服务接口、硬件约束及与现有 Firmware 的兼容性。


Q6. 为什么我们可以让 Linux 修改 satp，却不能让它修改保护自身的 MPT？
satp 代表 OS 内部地址空间控制权；MPT 代表跨 Domain 安全边界。如果不可信 OS 可任意修改其跨域权限，就能直接撤销隔离。


Q7. 一个系统采用 MPT 保护 TEE Private DDR，但没有 IOMMU 或 I/O MPT。Linux 控制一个 DMA Engine。能否宣称隔离完整？
不能。CPU MPT 不能自动覆盖所有设备访问路径。必须审查 DMA 是否经过受保护的 I/O 检查机制，且设备自身不能绕过保护。


Q8. 有人认为 MPT 与 MMU 都是 Radix Tree，因此可以删除 Linux MMU，只使用 MPT。哪里错误？
MPT 不提供 VA→PA 转换，也不能替代进程虚拟地址空间、Demand Paging、用户态权限隔离等 OS MMU 职责。


Q9. 在一颗成本敏感的 SoC 上，你如何决定使用 PMP 还是 SMMPT？给出评估维度。
考察 Region 数量、动态分配频率、Hart 数量、上下文切换开销、表内存开销、性能与安全目标、实现复杂度、验证成本及硬件可用性。


Q10. 假设 Linux 与 OP-TEE 已经通过 MPT 实现隔离，如何判断 TCB 是否真正减小？
识别能修改 MPT、Domain 状态、Boot Chain、设备路由和密钥的组件；比较信任依赖是否从整个 Linux 缩减为 RDSM、硬件 RoT、相关 Firmware 和 TEE 自身。

掌握标准： 如果能够独立解释其中 8 道以上，并且能讲清楚威胁模型、硬件边界和设计取舍，就说明已经具备进入 Chapter 02 的基础。

# Chapter 02 — RISC-V 内存保护体系的全貌

核心问题：MMU、PMP、SPMP、MPT 和 `IOMMU` 到底分别保护什么？它们如何组成完整的安全系统？

第一章我们通过安全需求推导出了 SMMPT。

但实际 SoC 中还有许多看起来相似的内存保护组件：

```bash
PMP
Smepmp
SPMP
MMU / satp
H-extension / hgatp
SMMPT
IOMMU
IOPMP
I/O MPT Checker
```

如果只是逐个学习这些组件的寄存器定义，很容易越学越混乱。

我建议从一个更根本的角度理解：

每一种保护机制，都在某个特定信任边界上，由特定的软件控制者，对特定类型的访问实施限制。

只需要回答四个问题，就能把这些组件串起来：

- 谁在访问资源？
- 访问的是虚拟地址还是物理地址？
- 谁拥有配置权限的控制权？
- 想保护的对象不受谁的攻击？

## 2.1 三种不同的隔离问题

首先将系统隔离分成三个层次。

### 2.1.1 Process Isolation

目标：防止普通应用程序互相访问内存。

```bash
Linux Kernel
    |
    +-- Process A
    |      VA Space A
    |
    +-- Process B
           VA Space B
```

Linux 通过 `satp` 和 Page Table 维护不同进程的虚拟地址空间。

Process A 不能直接访问 Process B 的 Private Memory。

但是，如果 Linux Kernel 被攻击者控制，就不能继续依靠这套隔离阻止 Linux 读取进程内存。

因为 Linux 本来就是这些 Page Table 的管理者。

### 2.1.2 VM Isolation

目标：防止一个 Guest OS 访问另一个 Guest OS 的内存。

```bash
Hypervisor
    |
    +-- Guest VM A
    |
    +-- Guest VM B
```

RISC-V H-extension 提供 VS-stage 与 G-stage 地址转换。

其中 G-stage 由 Hypervisor 控制，可以限制 Guest Physical Address 到 Supervisor Physical Address 的映射。

因此，一个普通 Guest 无法随意访问其他 Guest 的资源。

但如果 Hypervisor 本身被攻击者控制，它也能够修改自己管理的 G-stage Page Table。

所以，传统 H-extension 并不天然实现“抵御恶意 Host Hypervisor”的 Confidential Computing。

### 2.1.3 Supervisor Domain Isolation

目标：让多个 OS/Hypervisor 相互独立，即使它们都拥有较高的 Supervisor 权限。

```bash
M-mode RDSM
    |
    +-- Supervisor Domain A
    |      Linux / Host
    |
    +-- Supervisor Domain B
           Trusted OS / Secure VM
```

这个隔离边界不依赖 Domain A 的 OS 是否诚实。

它由更高可信级别的 RDSM 和硬件控制。

所以可以将三个问题概括为：

| 隔离目标              | 典型机制                  | 安全策略控制者     |
| ----------------- | --------------------- | ----------- |
| Process ↔ Process | MMU / SPMP            | OS          |
| Guest ↔ Guest     | H-extension / G-stage | Hypervisor  |
| Domain ↔ Domain   | PMP/Smepmp / `MPT`      | M-mode `RDSM` |

要特别强调：SPMP 并非 MMU 的必然替代物，H-extension 也没有自动解决 Host 对自身所管理 VM 的威胁。各种机制需要按照具体平台的能力和安全需求组合。

## 2.2 MMU：虚拟地址转换与 OS 内部隔离

我们先从最熟悉的 MMU 开始。

### 2.2.1 `satp` 的职责

在通常的 RV64 S-mode 环境中，`satp` 保存当前地址转换模式、ASID 和页表根地址。

可以将其抽象为：

```bash
satp
 |
 +-- MODE : Sv39 / Sv48 / ...
 +-- ASID : Address Space Identifier
 +-- PPN  : Root Page Table PPN
```

当 Linux 执行一条 Load 指令：

```bash
ld a0, 0(a1)
```

假设：

```bash
a1 = 0xFFFF_FFC0_1000_0000
```

MMU 使用当前地址转换上下文将虚拟地址转换为物理地址。

```bash
VA = 0xFFFF_FFC0_1000_0000
          |
          v
      Sv39/Sv48
          |
          v
    Linux Page Table
          |
          v
PA = 0xC000_1000
```

地址转换检查 PTE 权限，最终物理访问还要经过适用的物理保护。比如 `satp.MODE=Bare` 关闭 S-stage 分页后，`mmpt` 仍可以处于 `Smmpt43`。两个 CSR 的 `Bare` 分别控制翻译和 MPT 保护。

关键在于：`satp` 指向的 Page Table 由当前 S-mode OS 管理。

所以 Linux Kernel 拥有自己地址空间的映射控制能力，但这种控制权不应延伸成“拥有全部物理内存的访问权限”。

### 2.2.2 为什么 MMU 的 Page Permission 不能替代 MPT？

假设 Linux 想访问 OP-TEE 的 Private Page。

Linux 可以自行构造：

```bash
PTE:
    V = 1
    R = 1
    W = 1
    X = 0
    PPN = TEE_PRIVATE_PPN
```

从 Page Table 的角度，这个映射可能完全合法。

但是物理内存安全策略应当由 RDSM 决定。

因此，真正的系统保护逻辑应当类似于：

```bash
MMU:
   Is the VA mapping valid?
   Is this access allowed by the PTE?
                 |
                 v
MPT:
   Is this PA accessible to
   the currently active domain?
                 |
                 v
         Final Access Decision
```

两种检查不是互相替代，而是相互补充。

## 2.3 H-extension：为什么它仍不能替代 Supervisor Domain？

考虑一台运行 KVM 的 RISC-V Server。

```bash
HS-mode
    Linux / KVM
         |
         +-- Guest VM A
         |
         +-- Guest VM B
```

一次 Guest Load 可能涉及两级地址转换：

![](img/cove_address_convert.png)

这里存在两个不同的安全问题。

第一个问题：Guest A 能否读取 Guest B 的内存？

正常情况下，KVM 可以通过 G-stage 配置阻止这种访问。

第二个问题：KVM 自己能否读取 Guest A 的内存？

如果 Guest A 的保密性完全依赖 KVM 管理的 G-stage，那么被攻陷的 KVM 就可以通过修改映射破坏保密性。

这就是传统虚拟化和 Confidential Computing 的核心差别：

| 特征                               | 传统虚拟化           | Confidential Computing |
| -------------------------------- | --------------- | ---------------------- |
| Guest 不信任其他 Guest                | 支持              | 支持                     |
| Guest 信任 Host Hypervisor 的隔离控制   | 通常需要            | 尽量不需要                  |
| Host 能否直接读取 Guest Private Memory | 通常可以            | 应由独立机制阻止               |
| 内存隔离控制者                          | Host Hypervisor | 更底层的可信组件与硬件            |
| 是否需要 Attestation                 | 不一定             | 典型场景需要                 |

因此，H-extension 主要解决虚拟化控制问题，而 Supervisor Domain 可以为机密工作负载增加一个独立于 Host Hypervisor 的物理资源保护边界。

这两套机制可以同时存在。

## 2.4 PMP、Smepmp、SPMP 和 SMMPT 的区别

这一节是整个 Chapter 02 的核心。

### 2.4.1 PMP：由 M-mode 掌握的 Region 级保护

PMP 使用 Hart 上的寄存器指定物理区域权限。

```bash
M-mode
   |
   +-- pmpcfgN
   +-- pmpaddrN
          |
          v
      Region R/W/X
```

特点：

- 保护对象是物理地址区域。
- 权限设置由 M-mode 控制。
- 对低权限访问进行检查。
- 可利用不同 Hart 的 PMP 配置实现资源分区。
- 很适合静态或变化较少的系统分区。

PMP 对 M-mode 自身的检查有特殊规则，不能简单认为所有 PMP Entry 都同样限制 M-mode。

### 2.4.2 Smepmp：增强 PMP 的 M-mode 安全策略

Smepmp（Enhanced PMP）主要改善 PMP 在 Machine-mode 安全控制方面的能力。

例如它引入与 M-mode Lockdown、默认拒绝和受控共享相关的机制。

这对于安全启动、Firmware 自保护，以及不希望普通 M-mode 代码拥有无限制访问能力的系统很有价值。

但 Smepmp 仍然主要基于 PMP Region 的描述模型。

因此：

```bash
Smepmp != SMMPT
```

Smepmp 主要增强 PMP 的安全语义，而 SMMPT 提供更适合动态页面权限管理的 MPT。

两者可以组合使用，并不是非此即彼。

### 2.4.3 SPMP：由 S-mode 使用的物理保护机制

SPMP（S-level Physical Memory Protection）容易与 PMP、SMMPT 混淆。

SPMP v1.0 已获批准。相关扩展包括 `Sspmp`、`Sspmpen`、`Smpmpdeleg`，服务于 Supervisor 层管理的物理区域保护。 [RISC-V SPMP v1.0 发布](https://github.com/riscv/riscv-spmp/releases)

理解 SPMP 的关键是看谁拥有配置权限。

例如，某个 Trusted OS 可以使用适当的 SPMP 机制在其内部进一步限制应用对物理资源的访问。

但是，如果要阻止一个完全不可信的 Linux Kernel 访问另一个 Domain，那么不能仅仅依靠 Linux 自己有权任意修改的 SPMP 配置。

这一点与 MMU 的信任问题类似。

SPMP 可以作为某个 Domain 内部的保护层；跨 Domain 隔离仍应由不受目标不可信 OS 控制的机制维护。

### 2.4.4 SMMPT：由 M-mode 管理的 Domain 级页面保护

SMMPT 使用 MPT 来定义 Supervisor Domain 对物理地址的访问权限。

在 `Smsd` 架构中，两个重要的 M-mode CSR 是：

```bash
mmpt
   |
   +-- MODE
   +-- SDID
   +-- PPN

msdcfg
   |
   +-- Supervisor-domain-related
       extension configuration
```

其中：

- `MODE` 选择 MPT 保护模式。
- `PPN` 指向 `MPT Root`。
- `SDID` 标识当前 Hart 上的 Supervisor Domain 上下文，尤其用于区分相关缓存状态。

`Smmpt43`、`Smmpt52` 和 `Smmpt64` 是针对不同物理地址宽度的 MPT 模式。

需要特别指出：`mmpt.MODE=Bare` 时，不执行额外的 MPT 页面保护，物理访问仍然受到其他适用的保护机制约束。不能把 `Bare` 当作完成 Domain 隔离的配置。

规范也明确规定，`Smsd` 的 `mmpt` 和 `msdcfg` 是 M-mode CSR，并且写入 `mmpt` 本身不自动完成所有 MPT/地址转换相关缓存同步。

### 2.4.5 最终对照

| 机制           | 控制者                   | 主要输入                | 核心目的                    |
| ------------ | --------------------- | ------------------- | ----------------------- |
| `satp` / MMU | S-mode OS             | VA                  | 进程地址转换与保护               |
| `vsatp`      | VS-mode Guest OS      | GVA                 | Guest 内部地址转换            |
| `hgatp`      | HS-mode Hypervisor    | GPA                 | Guest 到 Host 物理地址转换     |
| PMP          | M-mode                | PA                  | 物理 Region 权限            |
| Smepmp       | M-mode                | PA                  | 加强 PMP 安全策略             |
| SPMP         | S-mode，及受控的更高权限配置者    | PA                  | S-mode 管理的物理资源保护        |
| SMMPT        | M-mode RDSM           | SPA                 | Supervisor Domain 级物理权限 |
| IOMMU        | 平台/相关 OS 或 Hypervisor | IOVA / DMA 地址       | DMA 地址转换与访问控制           |
| I/O MPT      | RDSM 控制的 I/O 安全机制     | Device Context + PA | 对设备访问实施 Domain 级保护      |

这里的“控制者”表示典型软件管理角色；实际可写寄存器的权限仍需遵守各自架构扩展的精确定义。

## 2.5 一次 CPU Load 可能经过哪些保护层？

设 Linux 在 S-mode 执行 `ld a0, 0(a1)`。它的合法 Sv39 PTE 把 `a1` 中的 VA 映射到 TEE 数据页 `0xC000_1000`。这条指令有两类物理访问，**每一次都要分别核对适用的检查**。表中的 PMA（Physical Memory Attributes）描述物理区域支持的访问属性，例如访问宽度、是否可执行和是否支持原子操作。

| 访问 | 地址从哪里来 | 需要的权限 |
| --- | --- | --- |
| 地址转换过程读页表 | 从 `satp.PPN` 开始，沿 PTE 中的 PPN 到下一层 | 页表所在物理页允许读，若硬件要更新 A/D 位，还要允许对应的隐式写 |
| 最后读取数据页 | 叶 PTE 解出 `0xC000_1000` | 叶 PTE 允许该次 load，PMA 支持该访问，适用的 PMP/Smepmp 和当前域 MPT 都允许读 |

这里描述架构检查的依赖关系。硬件可以缓存或重叠执行检查。若启用了 H 扩展，VS-stage 页表本身位于 Guest Physical Address 空间，因此访问 VS-stage PTE 也可能先经过 G-stage 转换。最终 MPT 输入仍是 Supervisor Physical Address。
[特权规范地址转换](https://docs.riscv.org/reference/isa/priv/supervisor.html) · [Hypervisor 扩展](https://docs.riscv.org/reference/isa/priv/hypervisor.html) · [MPT 查表规范](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

### 2.5.1 MMU Walker 与 MPT Walker 的权限来源

- **MMU Walker 读 PTE**。低于 M 的地址转换访问使用相应的物理保护。给 OP-TEE 镜像和栈授权后，还要确保它首批页表页可读，并按所用 A/D 机制给需要硬件更新的页表页授予写权限。原始指令若是取指，读 PTE 仍按隐式读检查，故障按原始取指类型报告。
- **MPT Walker 读 MPTE**。这类访问按隐式 M-mode 访问接受适用的 PMP/Smepmp 和 PMA 检查，无需把 MPT 表页映射给 S-mode 或授予域读取权限。若 Smepmp 策略使 M-mode 无法读对应的表页，首次查表也会失败。
- **M-mode 固件代读数据**。`MPRV=1, MPP=S` 会让 M-mode 的显式 load/store 使用 S 的有效权限，因此仍适用当前域的 MPT。实际在 M-mode 取指时不受 MPRV 影响。诊断时要同时看执行模式和有效访问权限。

例如，S-mode 可以利用 `MXR` 让 MMU 接受对可执行 PTE 的读访问。若对应 MPTE 只有 X，MPT 按其自身的 XWR 规则拒绝这次读取。

[MPT 查表规范](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html) · [Smsd 的 mmpt 生效规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [特权规范 MPRV/PMP](https://docs.riscv.org/reference/isa/priv/machine.html)

### 2.5.2 从异常类型定位故障

以同一条 load 为例，一次只改变一个条件。默认其余权限全部放行，并保证每个故障测试前完成所需的同步。

| 唯一故障条件 | 可观察结果 | 先检查什么 |
| --- | --- | --- |
| 叶 PTE 无效或映射不满足读取条件 | Load page fault，异常号 `13` | VA、当前 `satp`、PTE 与 S-mode 访问条件 |
| 当前域 MPT 拒绝读取目标数据 PA | Load access fault，异常号 `5`，MPT 违规上报 M-mode RDSM | 当前域的 `mmpt.MODE/SDID/PPN`，目标 SPA 对应的 MPTE |
| 当前域 MPT 拒绝读取地址转换用的页表页 | 仍是原始 load 的 access fault，异常号 `5` | 各级页表页 PA 与 MPT 权限，尤其是新建或刚回收的表页 |
| PMP 拒绝目标 PA，或适用的 PMA/总线访问失败 | 也可能表现为 load access fault | PMP 匹配项、访问宽度、PMA 和平台错误日志 |
| MPT Walker 读取 MPTE 时遇到适用的 PMP/Smepmp/PMA 拒绝 | 原始 load 的 access fault | MPT 表页 PA、根和子表指针、M-mode 访问策略 |

调试时先在实际接收异常的一侧记录 `mcause/mepc/mtval` 或 `scause/sepc/stval`，保留原始指令和域切换前后的 CSR。非零的 `mtval` 或 `stval` 通常按原始访存 VA 解读，依异常和平台实现而定。用受控页表快照或模拟器 trace 追出各级页表 PA 和最终 SPA，再查 PMP 和 MPT。异常号 `5` 只给出访问类型。隔离单一故障源所得到的对照结果才适合归因。
[SDAP 违规上报](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html) · [MPT 查表故障](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html) · [特权规范 Trap Value](https://docs.riscv.org/reference/isa/priv/machine.html)

## 2.6 为什么 CPU 隔离成功后，DMA 仍可能绕过安全边界？

这是 SoC Firmware/OS 工程师必须掌握的部分。

### 2.6.1 CPU 与 DMA Engine 是不同的 Bus Master

CPU 的访问路径可能是：

```bash
CPU
 |
 +-- MMU
 |
 +-- MPT Checker
 |
 +-- Interconnect
 |
 +-- DDR
```

而 DMA Engine 可能采用：

```bash
DMA Engine
 |
 +-- Interconnect
 |
 +-- DDR
```

如果硬件没有在 DMA 路径上部署有效的访问控制，DMA 不会因为 CPU 的 MPT 配置而自动受到相同限制。

课程平台若给 Linux 一个可发起 DMA 的设备，就要独立验证该设备访问 TEE 私有测试页 `0xC000_1000` 会被 I/O 策略拒绝。CPU load 返回的 access fault 只描述 Hart 的请求。设备侧要查看 requester、IOMMU 或 I/O MPT fault 记录，并确认测试目标页或目标缓冲区没有被非法修改。

### 2.6.2 IOMMU 的作用

IOMMU 可以执行设备侧地址转换与权限检查。

例如：

```bash
Device DMA Request
        |
        v
   Device Context
        |
        v
       IOMMU
        |
        v
    Physical PA
        |
        v
       Memory
```

这可以帮助隔离不同设备、不同 VM 或不同 DMA 地址空间。

但有一个安全架构问题：

谁管理 IOMMU 的配置？

如果 Linux Host 本身不可信，并且能够任意修改保护 Trusted Domain 的 IOMMU 规则，那么 IOMMU 的存在仍不足以建立 Host 之外的信任边界。

### 2.6.3 I/O MPT 的作用

I/O MPT 机制将 Supervisor Domain 级物理访问保护扩展到设备路径。

概念上：

```bash
Device
   |
   v
Device / IOMMU Context
   |
   v
IOMMU Translation (if needed)
   |
   v
Physical Address
   |
   v
I/O MPT Checker
   |
   v
Domain Permission Check
   |
   +-- Allow
   |
   +-- Deny
```

具体检查位置以及与 IOMMU、IOPMP 的组合由平台架构决定，不能假定所有 SoC 都采用完全相同的硬件拓扑。

RISC-V Supervisor Domain Access Protection 将 I/O MPT 作为独立的非 ISA 机制，目的就是约束来自 IOMMU 和设备的物理内存访问。

因此，完整的 TEE 资源隔离必须同时回答两个问题：

1. CPU 能否越权访问？
2. Device 能否越权访问？

只验证第一个是不够的。

## 2.7 用一张 Access Matrix 理解最终权限

现在为 Linux 和 OP-TEE 建立一个简单的物理访问策略。

| Memory Region       | Linux Domain | OP-TEE Domain |
| ------------------- | ------------ | ------------- |
| Linux Private RAM   | RWX          | 无权限           |
| OP-TEE Private RAM  | 无权限          | RWX           |
| Shared Memory       | RW           | RW            |
| RDSM Private Memory | 无权限          | 无权限           |
| Secure Device MMIO  | 无权限          | RW            |
| Normal UART MMIO    | RW           | 无权限           |

表格只是一个示例 Policy，实际 OP-TEE 可能需要读取某些 Linux-owned Buffer，某些设备也可能需要被多个 Domain 共享。

### 情景 A：Linux 访问自己的内存

```bash
Linux VA -> Linux PA

PTE  : Allow
MPT_A: Allow
PMP  : Allow

Result: Access Success
```

### 情景 B：Linux 访问 TEE Private Memory

```bash
Linux VA -> TEE Private PA

PTE  : Allow
MPT_A: Deny
PMP  : Allow

Result: Access Fault
```

这证明了 Linux 即使能够自由修改自己的 PTE，也无法绕过 MPT。

### 情景 C：OP-TEE 访问 Shared Memory

```bash
TEE VA -> Shared PA

PTE  : Allow
MPT_B: Allow
PMP  : Allow

Result: Access Success
```

### 情景 D：Linux 使用 DMA 访问 TEE Private Memory

```bash
DMA -> TEE Private PA

CPU MPT: Not on this access path
I/O Security Check: Required

Result: Must be denied by I/O policy
```

如果没有 I/O 端隔离，便存在严重安全风险。

### 情景 E：M-mode `RDSM` 访问 TEE 内存

通常 RDSM 需要有能力配置和管理各个 Supervisor Domain。

在规范模型中，M-mode 的有效访问**不会**受到 `mmpt` 的普通 MPT 查询约束，但仍可能受到 PMP/Smepmp 及其他平台安全机制限制。

所以不要把下面两句话混淆：

- MPT 禁止 Linux 访问 TEE 内存。
- MPT 也禁止所有 M-mode 代码访问 TEE 内存。

第一句可以通过正确配置实现；第二句并不是 `Smsd` 的一般语义。

RDSM 是跨 Domain 隔离的可信管理者，这也意味着 RDSM 的漏洞具有极高的安全影响。

## 2.8 与 Arm TrustZone、Arm CCA、AMD SEV-SNP 的比较

理解 RISC-V SMMPT 时，对比其他架构很有价值，但必须比较的是同一层次的安全机制。

### 2.8.1 SMMPT 与 Arm TrustZone

经典 Arm TrustZone 主要围绕 Secure / Non-secure Security State 组织硬件隔离。

例如：

```bash
Non-secure World
    Linux

Secure World
    OP-TEE
```

在 Armv8-A 的典型部署中，OP-TEE 可以运行在 Secure EL1，Linux 运行在 Non-secure EL1。

两者虽然都有 EL1，但硬件 Security State 不同。

这和 Supervisor Domain 的目标有相似之处：同一种 OS 权限级别不意味着同一个安全信任域。

区别在于，传统 TrustZone 主要围绕 Secure/Non-secure 状态建立隔离；SMMPT 所支持的 Supervisor Domain 模型面向更加灵活的多 Domain 分区和动态物理页面授权。

### 2.8.2 SMMPT 与 Arm CCA GPT/GPC

Arm CCA 中的 GPT/GPC 是更值得比较的机制。

二者都涉及独立于普通 Host Page Table 的物理资源访问控制。

| 组件 | 执行位置 | 管理的资源或职责 |
| --- | --- | --- |
| RISC-V RDSM | M-mode 固件 | 建立多个 Supervisor Domain 的跨域边界，配置活动 Hart 的保护上下文、MPT 及平台授权 |
| Arm CCA Root 固件，例如 TF-A BL31 | Root EL3 | 初始化 GPT，通过 EL3 服务处理物理地址空间归属的转换，参与 Realm 进入时的世界切换 |
| Arm Realm Management Monitor（RMM） | Realm EL2 | 处理 Host 发起的 RMI 和 Realm 发起的 RSI，维护 Realm 生命周期、执行上下文与 Realm stage-2 映射 |

GPT/GPC 检查物理粒度与 Physical Address Space（PAS）的关系，例如该 granule 能否通过 Realm PAS 访问。RMM 在 Realm 世界内部维护每个 Realm 的运行和翻译状态，并通过 Root 固件服务协调需要改变 PAS 归属的操作。若用“谁持有跨安全状态的物理保护配置权”来比较，RDSM 的这部分职责更接近 Root 固件。若用“谁创建、运行和管理受保护的 VM”来比较，RMM 的职责更接近机密计算部署中的 TSM。这两种对应关系描述职责，具体调用、权限与生命周期由各自规范定义。 [TF-A RME 架构](https://trustedfirmware-a.readthedocs.io/en/v2.6/components/realm-management-extension.html) · [TF-A GPT 设计](https://trustedfirmware-a.readthedocs.io/en/latest/components/granule-protection-tables-design.html) · [Arm RMM 规范](https://developer.arm.com/documentation/den0137/latest/)

### 2.8.3 SMMPT 与 AMD SEV-SNP RMP

AMD SEV-SNP 的 RMP 也涉及物理页面的安全所有权和访问验证。

但它与 SNP 的内存加密、完整性及 Guest 安全模型共同工作。

SMMPT 的基础职责是访问控制；它不自带 SEV-SNP 那样的完整加密与机密 VM 保护机制。

因此，正确的比较应该是：

- MPT 与 RMP 都涉及物理页面的安全授权。
- 各自架构中的身份、权限、所有权语义并不相同。
- 不能仅凭 MPT 就宣称已经具备 SEV-SNP 的全部安全属性。

## 2.9 实战二：为同一个 PA 建立故障对照

先在仓库根目录运行三个基线实验。

```sh
(cd labs/lab06-sv39-page-tables-tlb && ./build.sh smoke)
(cd labs/lab07-pmp-isolation-access-fault && ./build.sh smoke)
(cd labs/lab14-hypervisor-guest-stage && ./build.sh smoke)
```

| 实验 | Smoke 的观测 | 完成练习后的对照 |
| --- | --- | --- |
| Lab 06 | Sv39 下 S-mode alias load 成功 | 用 `./build.sh test` 对照未映射 load 和只读页 store，记录 `scause/stval` |
| Lab 07 | PMP baseline 和 MPRV load 成功 | 用 `./build.sh test` 对照 PMP 拒绝的 `mcause=5/7` 与放行状态 |
| Lab 14 | M→HS 交接和 Sv39x4 根表对齐 | 用 `./build.sh test` 对照 G-stage 授权与 guest-page fault，串起 GVA、GPA、SPA |

这些实验在当前 checkout 中给出了基础设施与学员练习的边界。运行 test 前按各实验说明完成 TODO。需要记录 MPT 结果时，换成已确认支持本篇 Smsd 语义的模拟器、RTL 或硬件。对同一条 S-mode load 依次测 `PTE 拒绝、PMP 拒绝、MPT 拒绝、三者均放行`。其中验证 MPT 拒绝时固定 PTE 与 PMP 为允许，另做一组故意不授权页表页的对照。每条记录包含 `VA、已知的各级页表 PA 和最终 SPA、访问类型、接收 trap 的模式、cause、CSR 读回`。 [Lab 06](../../labs/lab06-sv39-page-tables-tlb/README.md) · [Lab 07](../../labs/lab07-pmp-isolation-access-fault/README.md) · [Lab 14](../../labs/lab14-hypervisor-guest-stage/README.md)

### Chapter 02 总结

现在可以用一句话把所有机制串起来：

MMU 负责地址转换和由 OS/Hypervisor 管理的隔离；PMP/Smepmp 负责 M-mode 控制的物理区域保护；SPMP 提供 S-mode 管理的物理保护；MPT 提供 RDSM 控制的 Supervisor Domain 级物理权限；IOMMU 与 I/O MPT 则进一步保护设备访问路径。

## Chapter 02 — Staff Engineer 级测试题

10 道场景题 · 每题 10 分

Q1. 恶意 Linux 将一个 OP-TEE Private PA 映射为 RW，并且 R/W PTE 完全合法。请分析完整访问路径，说明哪些机制能够阻止访问。
检查 S-stage/G-stage（若适用）、PMP/Smepmp、MPT 等。PTE 合法不意味着 MPT 授权；MPT 拒绝时产生相应 Access Fault 并进入 RDSM。


Q2. KVM 已使用 hgatp 将所有 VM 的 GPA 映射到独立 PA，为什么仍可能需要 Supervisor Domain？
G-stage 由 Host Hypervisor 控制。如果威胁模型不信任 Host，就需要不受 Host 控制的独立物理隔离机制。


Q3. 一个团队希望用 SPMP 代替 SMMPT 来隔离恶意 Linux 和 OP-TEE。你会首先审查哪个问题？
审查 SPMP 配置权和可修改范围。若不可信 Linux 能重新配置该隔离边界，就不满足威胁模型。还需考虑保护粒度及可扩展性。


Q4. Linux 报告 Load Access Fault，但对应虚拟地址的 PTE 正常。如何设计 Debug 顺序？
首先取得完整 Trap Context，确认异常由哪个模式处理；再检查最终 PA、PMP、MPT、PMA、总线，以及访问隐式页表内存的情况。不能把所有 Access Fault 都归因于 MPT。


Q5. 一个硬件架构师声称 CPU 内已经有 MPT Checker，因此 IOMMU 无须考虑 TEE 隔离。请指出问题。
设备是独立 Bus Master。检查 DMA 是否经过 IOMMU、I/O MPT 或等效保护；验证所有设备访问路径、旁路模式、调试 DMA 以及配置权限。


Q6. 如果 DMA 已经过 IOMMU，但 IOMMU Page Table 由恶意 Host 维护，是否足以保护 Confidential VM？
不一定。需要验证是否存在 Host 之外的最终物理访问控制，以及 Host 是否能够修改这层控制。


Q7. 为什么 MMU Page Walk 和 MPT Walk 都属于隐式内存访问，但不能将两者视为同一种访问？
其发起条件、有效权限模式、控制结构和保护规则不同。MPT Walker 的 MPTE 读取使用 Machine 级检查；普通地址转换的页表访问需满足相应的地址转换和物理保护规则。


Q8. 某平台配置 mmpt.MODE=Bare，同时宣称启用了 Smsd，因此 Linux 与 TEE 已被 MPT 隔离。如何评价？
Bare 不执行额外的 MPT 页面保护。应核实是否使用 PMP/Smepmp 等其他真正生效的隔离机制，不能把扩展存在等同于权限策略有效。


Q9. M-mode RDSM 被攻击者控制时，MPT 能否继续保证所有 TEE Domain 安全？
通常不能。RDSM 能配置跨域权限，是共同 TCB 的关键部分。需要更深层的 RoT、Firmware Integrity、安全调试限制及可能的 M-mode 内部隔离。


Q10. 比较 Arm CCA GPT/GPC、AMD SEV-SNP RMP 与 SMMPT。为什么不能简单地认为三者是同一机制的不同名称？
它们的身份模型、权限语义、状态转移、可信管理组件，以及与加密、Attestation 的组合关系不同。只能比较其物理资源保护的设计思想，不能推定完整功能等价。

掌握标准： 不仅能说出每种机制的名字，还能从一条 CPU Load 或 DMA Transaction 出发，逐层指出由谁配置、保护谁、可能产生什么异常，以及哪一层被攻陷后会使保护失效。

# Chapter 03 — Supervisor Domain：SMMPT 最重要的抽象

Linux 和 OP-TEE 可以在同一个 Hart 上交替以 S-mode 运行。每次返回 S-mode 前，固件都要让活动域对象、地址翻译、物理权限和返回现场对应同一个域。本章从资源归属出发，沿 OpenSBI 的切域代码追到 OP-TEE 的请求和返回路径，再用汇编和 C 分别验证寄存器配置和共享窗口的边界条件。

## 3.1 到底什么是 Supervisor Domain？

`Supervisor Domain` 是由 M-mode 的 RDSM 建立、具有独立物理资源访问边界的 Supervisor 执行环境。域内可以运行 OS 或 Hypervisor 及其工作负载。RDSM 按平台能力把资源策略落实到 CPU、设备和中断各自的访问路径。 [SDAP 的域与信任模型](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html)

```text
Supervisor Domain
    |
    +-- Execution Context
    |     +-- Per-hart Domain Context
    |     +-- Supervisor CSR State
    |     +-- Trap / Interrupt State
    |
    +-- Memory Resources
    |     +-- Private Memory
    |     +-- Shared Memory
    |     +-- Page Tables
    |
    +-- Devices
    |     +-- MMIO
    |     +-- DMA Permissions
    |
    +-- Interrupt Resources
    |     +-- Interrupt Routing
    |     +-- Interrupt Context
    |
    +-- Supervisor Software
          +-- OS / Hypervisor
          +-- Applications
```

资源授权跟随域的生命周期。Hart 上的活动域随调度变化，设备仍可在域没有运行时发起 DMA，因此设备归属需要独立维护。

### 3.1.1 Domain 不等于 Hart

假设系统有 16 个 Hart。

我们可以这样分配：

```bash
Domain A: Linux
    Hart 0–11

Domain B: OP-TEE
    Hart 12–15
```

这种情况下，Domain 与 Hart 之间存在固定关联。

但是我们也可以让同一个 Hart 在不同时间运行不同 Domain。

```bash
Time ──────────────────────────────────>

Hart 0:

 Linux       OP-TEE       Linux       OP-TEE
   |            |           |            |
 Domain A    Domain B    Domain A     Domain B
```

一个域可在多个 Hart 上运行。每个 Hart 在同一时刻装有一份活动的 Supervisor Domain 保护上下文，切换时由 RDSM 装入下一份上下文。

### 3.1.2 Domain 不等于 Virtual Machine

一个 VM 可以被部署在某个 Supervisor Domain 中。

但 Domain 本身不是 VM。

两者的区别：

| 维度                          | Virtual Machine | Supervisor Domain |
| --------------------------- | --------------- | ----------------- |
| 核心目的                        | 提供虚拟化执行环境       | 建立独立信任边界          |
| 管理者                         | Hypervisor      | RDSM              |
| 典型资源隔离                      | Guest 地址空间和虚拟资源 | 物理内存、设备等资源        |
| 是否依赖 H-extension            | 典型 RISC-V VM 需要 | 不必然需要             |
| 是否能运行 OS                    | 可以              | 可以                |
| 是否适合 Confidential Computing | 需要额外安全机制        | 可作为其基础安全边界        |

例如，在一个运行 KVM 的 Linux 域中，多个 VM 可共用宿主的 `mmpt` 上下文，各自通过 `hgatp` 所选的 G-stage 页表约束 GPA。来宾最终访问的 SPA 仍受该 Hart 活动域的 MPT 约束。

### 3.1.3 Domain 不等于 Privilege Mode

这是最重要的区分。

```bash
             Same Privilege Level
                    S-mode
                      |
           +----------+----------+
           |                     |
           v                     v
       Domain A              Domain B
        Linux                 OP-TEE
           |                     |
           v                     v
     Resource Set A        Resource Set B
```

两个 Domain 都可以运行 S-mode 代码。

但是它们彼此不能自由访问对方的私有物理资源。

也就是说：

Privilege Level 决定软件能够执行哪类特权操作；Domain 决定该软件能够访问哪些属于其信任边界的资源。

两者共同决定系统的安全行为。

## 3.2 RDSM：整个 Supervisor Domain 架构的安全管理者

RDSM（Root Domain Security Manager）包含承担跨域管理职责的 M-mode 固件。它配置物理保护，管理域生命周期，并处理交由它的隔离违规。域间隔离的公共 TCB 还包括实际执行这些策略的 Hart、SoC 和硬件信任根。 [SDAP 的 RDSM 与 TCB 定义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html)

### 3.2.1 为什么必须由 RDSM 来管理 Domain？

假设 Linux 可以自行创建 Domain，并且能够配置任何 Domain 的 MPT。

那么当 Linux 被攻陷时，攻击者只需修改：

```bash
MPT_Linux[TEE_Private_PA] = RW
```

就可以解除 TEE 的保护。

因此，跨 Domain 访问策略不能完全由不可信 Domain 自己管理。

正确的管理关系应该是：

```bash
                M-mode
                 RDSM
                  |
        +---------+---------+
        |                   |
        v                   v
    Linux Domain        OP-TEE Domain
        |                   |
        v                   v
    Linux SDSM           TEE SDSM
```

RDSM 管理 Domain 之间的信任边界。

每个 Domain 内部的 OS 或 Supervisor Software 管理自己的工作负载。

### 3.2.2 RDSM 的典型职责

我建议把 RDSM 的职责分成五类。

第一类：Domain Lifecycle Management

包括：

```bash
Create Domain
    |
Configure Resources
    |
Start Domain
    |
Run / Suspend / Resume
    |
Destroy Domain
```

第二类：Memory Protection Management

包括：

- 创建 MPT。
- 初始化 `MPT Root`。
- 配置 `mmpt`。
- 更新 `Memory Permission`。
- 管理 `Private / Shared Memory`。
- 执行必要的缓存同步。
- 防止 Domain 访问 MPT 本身。

第三类：Execution Context Management

包括：

- 保存当前 Domain 的执行状态。
- 恢复目标 Domain 的执行状态。
- 切换必要的 CSR。
- 配合调度器将目标 Domain 放到某个 Hart 上执行。
- 处理 Trap 和跨 Domain 请求。

第四类：Resource Ownership

包括：

- 管理物理内存所有权。
- 管理设备分配与回收。
- 协调 IOMMU / I/O MPT。
- 配合中断隔离机制管理中断资源。

第五类：Security Policy Enforcement

包括：

- 拒绝非法访问请求。
- 验证资源转移是否合法。
- 维护 Domain 的 `Trust Boundary`。
- 处理安全违规。
- 必要时终止或隔离异常 Domain。

这些是 RDSM 在一个完整系统中可能承担的职责，并不意味着 `Smsd` 扩展已经为每一项规定了统一的 SBI API。

具体接口属于 RDSM 软件设计、平台 ABI 和相关扩展的范畴。

## 3.3 SDSM：每个 Domain 内部的管理者

SDSM 全称：

`Supervisor Domain Security Manager`

与 RDSM 不同，SDSM 是运行在 Supervisor Domain 内部、负责管理该 Domain 中工作负载的软件。

例如：

```bash
Domain A
    |
    +-- Linux Kernel  ← SDSM role
    |
    +-- Process A
    +-- Process B
    +-- Process C
```

Linux 负责：

- Process Scheduling。
- Virtual Memory。
- System Calls。
- Driver Management。
- Process Isolation。

这些都属于 Domain A 内部的管理。

对于 OP-TEE：

```bash
Domain B
    |
    +-- OP-TEE Core  ← SDSM role
    |
    +-- Trusted App A
    +-- Trusted App B
```

OP-TEE Core 负责：

- Trusted Thread Management。
- Trusted Application Loading。
- TA Virtual Memory。
- TA Session Management。
- Secure Services。

它可以维护本 Domain 内的地址空间和访问权限。

在本课程的权限模型中，OP-TEE 的 S-mode 权限限于已获授权的资源。它自己的 MPT 和其他域的 MPT 都由 RDSM 维护。

### 3.3.1 RDSM 与 SDSM 的本质区别

| 维度         | RDSM                    | SDSM                        |
| ---------- | ----------------------- | --------------------------- |
| 所在层级       | M-mode                  | Domain 内的 Supervisor 环境     |
| 管理对象       | Domain 之间               | Domain 内部                   |
| 典型资源权限     | 跨 Domain 权限管理           | 本 Domain 授权资源               |
| 内存保护管理     | MPT / 物理边界              | MMU / 内部保护                  |
| 信任范围 | 属于域间隔离的公共 TCB | 属于所管理工作负载的 TCB。示例中的 Linux 内核在 OP-TEE 私有资源的信任边界之外 |
| 典型实现角色     | M-mode Security Manager | Linux / OP-TEE / Hypervisor |

### 3.3.2 一个特别容易忽略的安全原则

Domain 内部拥有更高的 Privilege Level，不意味着它在其他 Domain 面前也拥有更高的信任等级。

例如，Linux Kernel 在自己的 Domain 中管理所有普通 Linux Processes。

但它不能因为自己是 S-mode Kernel，就认为可以访问 OP-TEE 的物理内存。

同样，OP-TEE 也不一定自动拥有访问 Linux 所有内存和设备的权限。

跨域访问必须服从 RDSM 配置的安全策略。

## 3.4 SDID：硬件如何知道当前 Hart 属于哪个 Domain？

RDSM 为每个 Hart 装入活动域的 `mmpt`。以 `Smmpt43` 为例，`MODE` 选查表格式，`PPN` 选根表，`SDID` 提供本 Hart 的域标识。比如根表 PA 为 `0x8001_0000`，写入的 PPN 就是 `0x80010`。域的全局软件对象里可以保存根表 PA 和权限策略，同一个域的硬件 SDID 可以因 Hart 而异。 [Smsd 规范](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

| 管理对象 | 标识或状态 | 本课程示例 |
| --- | --- | --- |
| RDSM 中的系统级域对象 | 固件句柄或对象索引 | 一个 Linux 对象、一个 OP-TEE 对象 |
| 某 Hart 的 MPT 上下文 | `mmpt.MODE/SDID/PPN` | Hart 0 的 SDID 1 关联 Linux，Hart 12 的 SDID 1 可以关联 OP-TEE |
| 域内虚拟地址空间 | `satp.ASID`，有 H 扩展时还有 `vsatp.ASID` 和 `hgatp.VMID` | Linux 与 OP-TEE 的 ASID 数值可以重复。Smsd 将 SDID 纳入有效 ASID 和 VMID |
| 设备的访问归属 | I/O 侧设备上下文和可信域分类配置 | PCIe/IOMMU requester 的归属由 I/O 策略建立，不能把 Hart-local SDID 用作全局可见事务的标签 |

### 3.4.1 为什么复用 SDID 要做同步？

想象 Hart 0 曾用 SDID 3 运行 Linux，硬件缓存了 Linux 对物理页 P 的 RW 权限。随后固件让 SDID 3 指向 TEE 的根表。即便 TEE 的 MPTE 已将 P 配为不可访问，换根本身也不保证旧缓存项失效。翻译缓存也要考虑，因为复用同一个 SDID 后，两个域可能恰好使用相同 ASID 或 VMID。 [Smsd 的 MPT fence 和翻译 fence](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

- `SDIDMAX=6` 是上限，`SDIDLEN` 可以小到 0。探测时在隔离的 M-mode 初始化阶段写 SDID 字段全 1 后读回，再按计划装入正式配置。即便 SDID 只能为 0，仍能切换 MPT 根，只是每次复用硬件标签时要同步受影响的缓存。
- 对课程的 RV64 无 H 原型，复用标签时用 `MFENCE.PA x0, x0` 同步本 Hart 的 MPT 缓存，然后在目标域配置下用 `SFENCE.VMA x0, x0` 同步地址翻译。单独更新 MPT 时，按 MPT 变更的范围同步；如果同时修改了页表，还要同步相应的地址翻译。同一 SDID 改变 `MODE` 时，规范要求覆盖该 SDID 的全地址 MPT fence，包括进出 `Bare`。有 H 时需进一步处理 VS/G-stage 翻译状态。
- 远端 Hart 必须先看到新表项，再执行本地 fence 并回报完成。曾运行过目标域、还可能保有该域旧缓存的 Hart，也要纳入同步，或保证它下次进入该域前完成同步。只等当前运行该域的 Hart，可能遗漏已离开该域的缓存。

`msdcfg` 承载可选的域相关扩展配置，例如 `Smsdia` 的 `SIDN`。没有适用的可选扩展时它可以读零；通过 `mmpt` 的模式和实现能力确认内存保护。 [Smsd 的寄存器和 fence 语义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

## 3.5 Supervisor Domain 的内存资源管理

现在假设两个 Domain：

```bash
Domain A: Linux
Domain B: OP-TEE
```

它们共享同一套物理 DDR。

我们可以设计这样的安全策略：

| Memory        | Linux | OP-TEE |
| ------------- | ----- | ------ |
| Linux Private | 代码 RX，数据 RW | 无权限 |
| TEE Private   | 无权限 | 代码 RX，数据 RW |
| Shared Buffer | RW    | RW     |
| RDSM Memory   | 无权限   | 无权限    |

这张表表达按用途划分的 CPU 物理访问权限。代码 RX 和数据 RW 是课程采用的最小授权示例，固件交接前要逐页核对写入、重定位和启动现场。MPT 记录各域的访问许可，页的归属、共享授权和在途引用由 RDSM 的可信元数据维护。

### 3.5.1 Memory Ownership 与 Memory Permission 不完全相同

假设某页面属于 OP-TEE：

```bash
Page P:
    Owner = TEE
```

那么 Linux 不应访问它。

但若 OP-TEE 希望将该页面临时共享给 Linux：

```bash
Page P:
    Owner = TEE

Permissions:
    Linux = R
    TEE   = RW
```

所有权仍可以由 OP-TEE 保持，而 Linux 仅获得受限的访问权限。

这说明：

```bash
Ownership != Permission
```

Ownership 是安全管理软件维护的资源归属与生命周期语义。

Permission 是硬件当前允许何种访问的策略。

RDSM 必须协调两者，使系统不发生不合法的资源授权。

### 3.5.2 Memory Transfer 的完成条件

初始状态为 Linux 对页 P 有 RW，OP-TEE 拒绝访问。RDSM 在生命周期记录中把 P 标为正在转移，随后通过可信 CPU 与 I/O 控制阻止旧访问继续，撤销旧域权限并处理表项同步、相关 Hart 确认及设备在途事务。旧侧完全失去访问后，按平台策略清除残留数据，再安装新权限并确认新域可以使用，最后发布新的归属和成功结果。

```text
Linux 私有 → 转移中 → 旧 CPU 和设备授权全部失效 → 清理 → TEE 私有
                 └─ 超时或失败 → 隔离本页并保留错误，等待可信恢复
```

共享页同样需要生命周期管理。Linux 注册一页用于请求传输时，它仍可以读写共享内容。撤销期间若远端确认超时，就保留隔离状态，不能公开宣布“页面已经移交”。Chapter 10 会继续展开并发、别名、缓存和设备队列的细节。

## 3.6 Supervisor Domain 是否包含 Device 和 Interrupt？

答案是：完整的 Supervisor Domain 资源隔离模型不能只考虑 DDR。

例如，一个 Secure Crypto Engine 被分配给 OP-TEE。

那么至少需要保护：

```bash
Crypto Engine
    |
    +-- MMIO Register
    |
    +-- DMA Access
    |
    +-- Interrupt
    |
    +-- Internal State
```

如果只保护 MMIO Register，但 Linux 仍能够接收到或操控该设备的中断，就可能影响安全服务运行。

如果只保护 MMIO 和 Interrupt，但允许另一个设备读取 Crypto Engine 使用的 Private Memory，也可能泄露敏感信息。

因此，需要系统性考虑：

Memory Isolation -> 通过 PMP/MPT 等机制实现。

Device Isolation -> 通过设备分配、MMIO 权限、IOMMU、I/O MPT 等机制实现。

Interrupt Isolation -> 通过平台中断控制器和相关 Supervisor Domain Interrupt 扩展实现。

Execution State Isolation -> 由 RDSM Context Switching、CSR 管理和其他架构机制共同实现。

对于具有 AIA 的系统，还需要进一步分析 IMSIC、APLIC 与 Supervisor Interrupt Domain 之间的关系。

不过这些都不能简单地归类为 SMMPT 本身的功能。SMMPT 主要解决其中的物理内存权限部分。

### 3.6.1 MPT 已经能划域，PMP 还用在哪里？

MPT 和 PMP 在各自适用的路径上独立检查。课程平台可以让两域的静态 PMP 都覆盖一段公共 DDR 上限，再由各自 MPT 对同一段 DDR 划分域权限。PMP 可以继续提供固件区、MPT 表页及固定敏感 MMIO 的粗粒度限制，并按启动策略在 MPT 尚未生效的阶段保护低权限执行环境。需要限制某些 M-mode 访问时，审查实际的 PMP 锁定或 Smepmp 策略，因为普通 MPT 的有效权限范围低于 M。 [SDAP 内存保护组合规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html) · [PMP 与有效权限](https://docs.riscv.org/reference/isa/priv/machine.html#physical-memory-protection)

用课程里的两个地址验算。Linux 访问 `0xC000_1000` 时，公共 PMP 窗口允许，Linux MPT 拒绝。OP-TEE 访问 `0xC800_1000` 时，TEE MPT 允许 RW，若 PMP 对应窗口被错误配置为拒绝，访问仍失败。这也解释了硬件 bring-up 的两个对照条件。要证明 MPT 生效，先让目标访问通过 PMP。要保护 MPT 表页，确认 PMP/Smepmp 允许隐式 M-mode walker 读取，同时拒绝来自 S/U 的写入。设备访问仍要在对应的 I/O 路径上检查。 [MPT walker 权限](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

## 3.7 多 Hart 系统中的 Domain 如何管理？

现在回到 16-Hart SoC。

假设：

```bash
Hart 0–11:
    Linux Domain

Hart 12–15:
    OP-TEE Domain
```

首先明确：

所有 Hart 都具有自己的 CPU 执行状态和相应的 M-mode 架构上下文。

如果实现了 `Smsd`，每个 Hart 也拥有自己的相关 CSR 状态。

例如：

```bash
Hart 0:
    mmpt = Linux Context

Hart 1:
    mmpt = Linux Context

Hart 12:
    mmpt = TEE Context

Hart 13:
    mmpt = TEE Context
```

### 3.7.1 为什么多个 Hart 不需要共享同一个 `mmpt` 寄存器？

因为 `mmpt` 是 Hart 的架构寄存器状态。

不同 Hart 可以同时运行不同 Supervisor Domain。

因此各个 Hart 的 MPT Root 和 SDID 可能不同。

这就意味着：

Supervisor Domain 是系统级资源隔离概念，但活动 Domain 的硬件保护上下文是由各 Hart 自己维护的。

### 3.7.2 多个 Hart 可以共用同一套 MPT 吗？

可以。

假设 Hart 12、13、14、15 都运行 OP-TEE。

它们可以将 `mmpt.PPN` 指向同一个 OP-TEE MPT Root：

```bash
                TEE MPT Root
                      |
         +------------+------------+
         |            |            |
         v            v            v
     Hart 12      Hart 13      Hart 14
```

这样，MPT 数据结构可以共用。

但各个 Hart 仍可能拥有自己的 MPT 相关缓存状态。

所以当 RDSM 修改 MPT 时，需要考虑哪些 Hart 已经缓存旧结果，以及如何让新保护策略在相关 Hart 上生效。

这和 `MMU TLB Shootdown` 的设计思想具有相似性。

### 3.7.3 RDSM 是否负责 CPU Load Balancing？

不应直接这样理解。

Linux 调度自己的任务。OP-TEE Core 分配、挂起和恢复处理调用的 trusted thread。课程平台由 Linux 的同步服务请求触发同 Hart 切域，RDSM 根据平台策略批准切换并保持域的上下文一致性。其他平台也可以由可信调度组件决定何时运行哪个域。

## 3.8 从 Linux Domain 切换到 OP-TEE Domain

我们先建立一个架构级调用模型。

假设 Linux CA 希望调用 OP-TEE TA。

在一个专门设计的 RISC-V 双 Domain TEE 系统中，可以采用：

```
Linux CA
    |
    v
Linux OP-TEE Driver
    |
    v
Linux S-mode
    |
    | ecall / platform-specific ABI
    v
M-mode RDSM
    |
    | Save Domain A Context
    | Validate Request
    | Select TEE Domain
    | Restore Domain B Context
    | Update Domain Protection
    v
OP-TEE S-mode
    |
    v
Trusted Application
```

这里的跨域 ABI、调度策略和具体 Entry Sequence 是平台软件架构的一部分，并不是所有现有 RISC-V OP-TEE 实现都已使用同一条调用链。

### 3.8.1 Context Switch 需要管理哪些状态？

| 状态 | 首次进入或切换要验证的内容 | 串域时可能看到的现象 |
| --- | --- | --- |
| Trap frame 和返回状态 | GPR、PC、栈、返回模式和调用返回值来自相应上下文。区分首次入口与恢复已暂停的调用 | 从旧域的 PC 或栈恢复，返回值进入错误调用 |
| S-mode CSR | `satp`、`sstatus`、`stvec`、`sscratch`、`sepc`、中断相关状态及其他启用的 CSR | 首次取指失败、旧异常向量被使用 |
| 域保护 | 目标 `mmpt`、适用的 `msdcfg`、PMP/Smepmp 策略，以及翻译和 MPT 缓存同步 | 私有页访问失败或旧权限仍有效 |
| 可选上下文 | 已启用的 FP/Vector、H/VS 状态、计时器和中断控制、调试和其他共享硬件状态 | 域间数据残留或 IRQ 投递给错误的域 |

`satp` 管理当前 OS 的 VA 翻译，`mmpt` 管理当前域对 SPA 的权限。例如 MPT 切成 TEE 后若 `satp` 仍指向 Linux 的页表，第一次取指就可能在读取 Linux 页表时触发 access fault。只恢复 `satp` 而沿用 Linux 的 `mmpt`，也可能在 TEE 第一次页表访问时失败。因此调试新域的第一条指令时，应把入口、栈、页表页和数据页逐一列账。

中断状态要追到实际产生 pending 位的硬件。即使保存和恢复了 `sie/sip`，外部中断和计时器状态仍可能由控制器或平台设备维护。检查 AIA 平台时，应另外核对 IMSIC/APLIC 的投递目标，以及实现 `Smsdia` 时的 `msdcfg.SIDN`。 [Supervisor CSR](https://docs.riscv.org/reference/isa/priv/supervisor.html) · [Smsd 域配置](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

### 3.8.2 在 M-mode 内完成一次切换

1. 捕获来自活动源域的请求，根据当前 Hart 上的固件域对象鉴权。检查目标和入口，保存源域完整的可见上下文。
2. 在可信 M-mode 的切换区间准备目标 trap frame、S-mode CSR、硬件保护和中断上下文。跳回目标域前，禁止 handler、并发启动路径等使用半切换的低权限上下文。若固件会用 MPRV 代读来宾数据，这条路径也要遵守该约束。
3. 完成表写入可见性和需要的本地/远端同步，将 Hart 的活动域、实际硬件保护配置及返回上下文作为同一次提交处理。步骤失败时，保持在 M-mode，只有完整恢复源域后才可返回源域。
4. 设置目标 `mepc` 与 `mstatus.MPP` 后执行 `mret`。这个指令按 Machine Trap Return 规则恢复控制流。OP-TEE 完成任务后，通过平台定义的返回路径进入 RDSM，再恢复原调用方；普通 SBI 服务也要能识别服务调用来自哪个域。

在最小的单向试验中，先只恢复一份预置的 OP-TEE 启动上下文。确认首次进入能运行后，再加入已初始化上下文恢复、IRQ 和 RPC 往返。 [RISC-V xRET 语义](https://docs.riscv.org/reference/isa/priv/machine.html) · [OpenSBI Domain Context 实现](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain_context.c)

### 3.8.3 RV64 汇编实战：复用一个 SDID 时装入目标上下文

设示例 Hart 的 `SDIDLEN=0`。Linux 和 OP-TEE 分别使用根表 `0x8001_0000` 和 `0x8002_0000`，于是 `mmpt` 的期望值分别为 `0x1000_0000_0008_0010` 和 `0x1000_0000_0008_0020`。两域也可恰好都用 ASID 0。即便 MODE、SDID 和 ASID 数值都相同，切换后也要使用新域的 PTE 翻译与 MPTE 权限。 [Chapter 04 的 mmpt 编码](2_smmpt_core_hardware_mechnism.md)

以下函数是 **RV64、无 H 的 M-mode 教学片段**。调用方已经探测到 Smsd、Smmpt43 和目标 `satp` 模式，保存了源域状态，保证目标表写入对当前 Hart 可见，并进入禁止并发使用低权限上下文的区间。执行时清除 `MPRV`，使固件数据访问使用有效 M 权限。

```asm
# file: stage_domain_rv64.S
# int stage_domain_rv64(uint64_t target_mmpt, uint64_t target_satp);
    .text
    .balign 4
    .globl stage_domain_rv64
    .type stage_domain_rv64, @function
stage_domain_rv64:
    # Conservative local MPT synchronization around the context change.
    .insn r 0x73, 0, 0x19, x0, x0, x0   # mfence.pa x0, x0
    csrw 0x382, a0                       # mmpt
    csrr t0, 0x382
    .insn r 0x73, 0, 0x19, x0, x0, x0   # mfence.pa x0, x0
    bne  t0, a0, .Lreject

    csrw satp, a1
    csrr t0, satp
    sfence.vma x0, x0                    # local VA translation synchronization
    bne  t0, a1, .Lreject
    li   a0, 0
    ret
.Lreject:
    li   a0, -1
    ret
    .size stage_domain_rv64, . - stage_domain_rv64
```

`MFENCE.PA` 覆盖当前 Hart 的 MPT 查询与权限缓存。`SFENCE.VMA` 在装入目标 `mmpt` 和 `satp` 后执行。这组操作数覆盖适用范围内的所有 VA 和 ASID，包括全局映射。两个 CSR 都读回比对，任一失败时寄存器可能已经部分更改。调用方必须在 M-mode 完成源域恢复和同步，或者将 Hart 保持在可信故障路径。成功时也只完成了这两个 CSR 的准备，返回 S-mode 前还要处理 §3.8.1 的其余上下文。 [Smsd fence 规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [SFENCE.VMA 与 satp](https://docs.riscv.org/reference/isa/priv/supervisor.html)

用 `riscv64-linux-gnu-gcc -c -march=rv64imac_zicsr -mabi=lp64 stage_domain_rv64.S` 汇编，再用 `riscv64-linux-gnu-objdump -d stage_domain_rv64.o` 查看 CSR 指令以及两处地址权限 fence 的机器码 `0x32000073`。

在实现 Smsd 的目标上，将翻译和权限做两组独立对照。先让两域把同一 VA 映射到共享窗口内两个内容不同的页，双方 MPT 都允许读，两边应读到各自的值。再让两域把同一 VA 映射到同一个测试 SPA，只在 Linux 的 MPT 放行该页。Linux 先读以填充可能的缓存，切入 OP-TEE 后应在 M-mode 捕获该 load 的 access fault。确保两域页表页和最终 SPA 均通过适用的 PMP 检查。QEMU v9 的 `write_mmpt()` 在根表、标签或模式变化时主动执行 `tlb_flush()`，这个模型可能掩盖固件漏掉 fence 的问题。 [SDAP 违规报告](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html) · [QEMU Smsd v9 的 CSR 补丁](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

## 3.9 OpenSBI Domain 与 Supervisor Domain 有什么关系？

OpenSBI 的 `struct sbi_domain` 可以承载软件域策略，包括 `regions`、`possible_harts`、当前的 `assigned_harts` 和下一阶段入口。硬件里的活动域由 RDSM 配置。软件域对象可以复用为 RDSM 的组织单元；与 MPT 根、SDID 分配、权限缓存同步、启动和设备策略关联后，才具备课中这套强制隔离行为。建议把 OpenSBI 的 `root` 理解为默认软件域对象，它也可以交接给 S-mode payload。承担跨域管理职责的 M-mode 固件才是规范意义上的 RDSM。 [OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md) · [SDAP 的 RDSM 定义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html)

### 3.9.1 先沿现有源码追一遍

文件和函数以源码检索结果为准。下表读取过本地 OpenSBI `bc4da35` 和 OP-TEE `bffdda07e`，不同 OpenSBI 版本的保护后端注册与重配置入口会有变化。

| 路径 | 从哪里读 | 要回答的问题 |
| --- | --- | --- |
| OpenSBI 平台配置进入域策略 | `lib/utils/fdt/fdt_domain.c` 中的 `fdt_domains_populate()`，以及 `lib/sbi/sbi_domain.c` 中的 `sbi_domain_register()` | 域配置从哪份可信 FDT 来，Hart 是可分配还是已分配？ |
| OpenSBI 初次启动和恢复 | `lib/sbi/sbi_init.c`、`sbi_hsm.c` 和 `sbi_hart.c` | 冷启动、次级 Hart、resume 各自在哪里设置保护？`sbi_hart_switch_mode()` 前必须满足哪些安全条件？ |
| OpenSBI 运行时切域和硬件后端 | `lib/sbi/sbi_domain_context.c`、`sbi_hart_protection.c`、`sbi_hart_pmp.c`、`firmware/fw_base.S` | 哪一步改变软件属域，哪一步装入硬件权限，最终从哪一份 trap frame 恢复？ |
| OpenSBI 代表来宾访问内存的 SBI 服务 | `sbi_domain_check_addr_range()` 的调用者，例如 `lib/sbi/sbi_mpxy.c` | 软件授权来自哪里？它与 MPT 生效的权限是否一致？ |
| OP-TEE 启动和 MMU | `core/arch/riscv/kernel/entry.S`、`boot.c`、`core/arch/riscv/mm/core_mmu_arch.c` | 代码、临时栈、FDT、早期页表何时被读取？它们的 PA 落在哪个授权区？ |
| OP-TEE 调用入口与共享内存 | `core/arch/riscv/kernel/thread_optee_abi_rv.S`、`thread_optee_abi.c`、目标平台 `conf.mk` | 平台将请求交给哪个入口？启用了什么共享内存模式？由谁校验缓冲区和生命周期？ |

在各自源码树内运行，先写出从配置到硬件的调用链，再找移植点。

```sh
# OpenSBI 根目录
git rev-parse --short HEAD
rg -n 'fdt_domains_populate|sbi_domain_register|sbi_domain_context_(enter|exit)|sbi_hart_protection_(unconfigure|configure)|sbi_hart_switch_mode|sbi_domain_check_addr_range' lib

# OP-TEE 根目录
git rev-parse --short HEAD
rg -n 'boot_init_primary|core_mmu_pgt_to_satp|CFG_CORE_(DYN|RESERVED)_SHM' core/arch/riscv
rg -n 'thread_(std_abi_entry|handle_std_abi|return_to_udomain)|SBI_EXT_TEE|sbi_mpxy' core/arch/riscv/kernel/thread_optee_abi* core/arch/riscv/kernel/sbi_mpxy*
```

[OpenSBI 域实现](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain.c) · [OpenSBI 域上下文](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain_context.c) · [OP-TEE RISC-V 源码](https://github.com/OP-TEE/optee_os/tree/master/core/arch/riscv)

在 OpenSBI `bc4da35` 中，`hart_context_init()` 只对 `possible_harts` 包含本 Hart 的域分配上下文。`sbi_domain_context_enter()` 将源上下文存入 `dom_ctx->prev_ctx`，跨域服务的调用者授权由上层负责。`sbi_domain_context_exit()` 优先使用 `prev_ctx`，在没有调用者时还有初始化其他域或回落到 `root` 的路径。

```c
/* switch_to_next_domain_context() 中的关键行，省略其他状态 */
sbi_update_hartindex_to_domain(hartindex, target_dom);
/* ... */
ctx->satp = csr_swap(CSR_SATP, dom_ctx->satp);
/* ... */
sbi_memcpy(&ctx->trap_ctx, trap_ctx, sizeof(*trap_ctx));
sbi_memcpy(trap_ctx, &dom_ctx->trap_ctx, sizeof(*trap_ctx));
/* ... */
sbi_hart_protection_unconfigure(scratch);
sbi_hart_protection_configure(scratch);
```

`csr_swap()` 写入目标域的 `satp`，同时把旧值保存到源域对象。两次 `sbi_memcpy()` 相当于换掉 M-mode 栈上即将恢复的 GPR、`mepc` 和 `mstatus`。目标上下文已经初始化时，C 函数返回到 trap 分发层，随后由 `fw_base.S` 恢复现场并执行 `mret`。目标首次进入时，只有它的 boot Hart 走 `sbi_hart_switch_mode()`，其余 Hart 走停止路径。 [OpenSBI 域上下文](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_domain_context.c#L108-L193) · [OpenSBI trap 汇编](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/firmware/fw_base.S#L656)

移植时尤其要留意两个顺序。这里软件属域先更新，硬件后端随后才能从当前 Hart 找到目标策略。与此同时，运行时切换处没有检查 `sbi_hart_protection_configure()` 的返回值，而冷启动、次级 Hart 上线和 resume 路径会检查。若新增的 MPT 配置可能因 WARL 读回或缺少有效根表而失败，切域路径就要处理错误，并避免用目标 trap frame 返回到仍配有错误权限的低权限环境。也要检查 SBI 分发层何时推进 `mepc` 和填写 `a0/a1`，因为处理器返回时使用的 trap frame 可能已经被切换函数替换。 [OpenSBI 启动和恢复](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_init.c#L421) · [OpenSBI SBI 分发](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_ecall.c#L120)

### 3.9.2 RDSM 放在哪里？

可以让 OpenSBI 同时承载 RDSM 中管理跨域授权的部分，也可以由独立 M-mode 安全管理模块负责策略，OpenSBI 继续提供 SBI 服务。平台定制的 M-mode runtime 则需要自行实现更多启动、Hart 和 trap 设施。课程原型选择在 OpenSBI 的既有保护路径中接入：复用域配置、Hart 归属和上下文框架，新增可信 MPT 构建、生命周期和 MPT 同步路径。选择独立模块时，要具体说明能写 MPT、改启动入口或改变设备授权的代码和硬件如何被约束。简单的文件或模块拆分只定义了代码的职责边界。

本地 OpenSBI `bc4da35` 的 `sbi_hart_protection_configure()` 通过 `sbi_hart_protection_best()` 选择评分最高的一个后端。若在这个版本上注册评分更高的 MPT 后端，原先由 PMP 后端承担的操作需要显式保留，包括临时映射和撤销配置。 [OpenSBI Hart 保护实现](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_hart_protection.c#L13-L91)

OpenSBI Smsd RFC v7 的第 2/6 篇让 PMP 与 MPT 分属不同的保护类，可以同时参与配置。第 3/6 篇在 `mpt_state_finalize()` 为软件域分配根表，再按 `sbi_domain_memregion` 生成 XWR 权限。运行时调用链是 `mpt_hart_configure()` → `sbi_mpt_hart_activate_for_domain()` → `sbi_mpt_hart_activate()`。最后一个函数从 `root_pa` 算 PPN，写 `mmpt`，执行按 SDID 的本地 MPT fence，并记录当前 Hart 的标签。 [OpenSBI Smsd RFC v7，第 2–3 篇](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

RFC 在 `mpt_state_setup()` 用一个固件位图为域分配标签，容量是 `1 << SDIDLEN`。在 `SDIDLEN=0` 平台上，这种分配策略只有一个槽，第二个域会申请失败。§3.8.3 展示的是同一 Hart 复用标签 0 的教学路径，需要另行实现标签复用和同步。RFC 的 `sbi_mpt_hart_activate_for_domain()` 还会对没有有效 MPT 状态的域返回成功，写 `mmpt` 后也没有逐次比对读回。要求 MPT 强制隔离的平台应将这些条件纳入返回低权限态前的检查。 [OpenSBI Smsd RFC v7，域状态与激活](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

OP-TEE 侧仍负责自己的 MMU、TA、线程和消息处理。需要对接的是实际入口/返回传输、共享区、启动参数和中断约定。审查特权 SBI 服务时，把调用者范围检查和固件实际可访问的范围一起看，尤其是可能在有效 M 权限下处理请求方 PA 的服务。

### 3.9.3 对照 OP-TEE 的两条返回路径

在 OP-TEE `bffdda07e` 的 `thread_optee_abi_rv.S` 中，`thread_std_abi_entry` 将调用结果放入 `a1`，把 `TEEABI_OPTEED_RETURN_CALL_DONE` 放入 `a0`，再调用 `thread_return_to_udomain`。启用 `CFG_RISCV_WITH_M_MODE_SM` 时，返回入口设置 `a7=SBI_EXT_TEE`、`a6=0` 并执行 `ecall`。这条路径要求 M-mode 实现配套的 SBI 扩展分发和原调用方恢复。 [OP-TEE 的 SBI TEE 返回入口](https://github.com/OP-TEE/optee_os/blob/bffdda07ee61910cc63f45c45838fb2b59288c71/core/arch/riscv/kernel/thread_optee_abi_rv.S#L26-L72)

RISE 集成分支的 OP-TEE `814978e` 在同一个 `CFG_RISCV_WITH_M_MODE_SM` 条件分支里跳转到 `thread_return_to_udomain_by_sbi_mpxy`。配套的 OpenSBI `cdd401f` 通过 MM 和 ReqFwd 两个 channel 协调请求和返回。 [RISE OP-TEE 返回入口](https://gitlab.com/riseproject/riscv-optee/optee_os/-/blob/814978eb15b92c3b97255a8c000f44cd84aac008/core/arch/riscv/kernel/thread_optee_abi_rv.S#L30)

```text
Linux 发出 RPMI_MM_SRV_COMMUNICATE
  OpenSBI: mpxy_mm_send_message_withresp()
    mpxy_reqfwd_forward_message()          // 转发请求，保留调用方的响应缓冲区
    mm_domain_enter()
      sbi_domain_context_enter(mm->mm_domain)
  OP-TEE: thread_return_to_udomain_by_sbi_mpxy()
    thread_sbi_mpxy_reqfwd_retrieve_message()
    thread_handle_request()               // 分发 fast 或 yielding 调用
    thread_sbi_mpxy_reqfwd_complete_message()
  OpenSBI: COMPLETE 回调写回原调用方的响应
  OP-TEE: 再次发出 RETRIEVE
  OpenSBI: 无请求时登记等待状态，sbi_domain_context_exit()
  Linux 恢复执行
```

首次启动 OP-TEE 时，没有待完成的请求，代码直接进入取消息循环。常规往返中，`COMPLETE` 将响应写回调用方的 MPXY 缓冲区，随后无请求的 `RETRIEVE` 才切回调用方。目标域来自 MM channel 配置的 `opensbi-domain-instance`，缓冲区则来自各自的 MPXY 状态。可在 `mm_domain_enter()`、`sbi_domain_context_exit()` 和 OP-TEE 的 `thread_handle_request()` 下断点，观察谁拥有当前 trap frame，以及返回发生在哪次 SBI 调用。该分支的 `switch_to_next_domain_context()` 直接配置 PMP，观察到消息往返只验证传输和软件切域，MPT 的生效需用 §3.10.5 的独立对照确认。 [RISE OpenSBI MM channel](https://gitlab.com/riseproject/riscv-optee/opensbi/-/blob/cdd401f1517b4599b7d08ce13cd83859acc4cbb2/lib/utils/mpxy/fdt_mpxy_mm.c) · [RISE ReqFwd 回调](https://gitlab.com/riseproject/riscv-optee/opensbi/-/blob/cdd401f1517b4599b7d08ce13cd83859acc4cbb2/lib/utils/mpxy/fdt_mpxy_reqfwd.c) · [RISE OP-TEE 消息循环](https://gitlab.com/riseproject/riscv-optee/optee_os/-/blob/814978eb15b92c3b97255a8c000f44cd84aac008/core/arch/riscv/kernel/sbi_mpxy.c#L244)

## 3.10 最终实战：设计 Linux + OP-TEE 双 Domain 安全架构

现在将前三章的知识汇总成一套设计。

### 3.10.1 系统配置

假设：

```bash
Hardware:
    16 × RV64 Harts
    16 GiB DDR
    SMMPT
    IOMMU / IO Protection
    AIA
    Secure Root of Trust

Firmware:
    M-mode RDSM
    OpenSBI Services

Supervisor:
    Linux Domain
    OP-TEE Domain
```

### 3.10.2 初步软件架构

```
                  Hardware Root of Trust
                           |
                           v
                      M-mode RDSM
                           |
             +-------------+-------------+
             |                           |
             v                           v
        Domain A                     Domain B
        Linux                        OP-TEE
             |                           |
        Linux MMU                   OP-TEE MMU
             |                           |
        MPT_Linux                    MPT_TEE
             |                           |
             +-------------+-------------+
                           |
                           v
                     Physical DDR
```

### 3.10.3 Boot 阶段：先静态放行，后加入同 Hart 切换

1. 在可信启动路径确认每个参与 Hart 的 Smsd 能力、支持的 `MODE`、SDID 位数和 PMP/Smepmp 策略。课程以 RV64、静态两个域、无 H、`Smmpt43` 为起点，配置是否可用须按目标实现检测并作 WARL 读回。若产品要求 MPT 强制隔离，能力或配置不满足时阻止低权限交接。
2. 用 §1.1 的内存图写出授权清单。把 OP-TEE 首次需要的入口代码、栈、页表及 FDT/启动参数逐项换算为 PA，分别检查最低需要的读、写或执行权限。固件的 MPT 表内存来自 RDSM 私有区，给 walker 保留适用的 M-mode 访问权限。其余 DDR 和所有未定义 MMIO 按默认拒绝处理。
3. 先生成两个静态 MPT，验证各自运行所需的 CPU 权限；若产品允许 DMA，再由可信配置启用独立的设备访问策略。让 Linux 与 OP-TEE 先在不同 Hart 上成功启动，并验证双方私有测试页和固定共享页。冷启动、次级 Hart 上线、resume 都经过相同的保护生效检查。
4. 最后在同一 Hart 上接入一次 Linux 请求 → OP-TEE 返回的调用，先使用固定共享缓冲区，再逐步增加 RPC、中断、并发和动态共享页。每加入一种路径，就补一组成功、拒绝和恢复用例。

### 3.10.4 Runtime 阶段：校验共享窗口和消息格式

课程 ABI 让 Linux 提交固定缓冲区内的偏移和长度。RDSM 从当前 Hart 的软件域对象识别调用方，域身份由固件传给校验函数。示例把 §1.1 共享区里的 `[0xC800_1000, 0xC800_2000)` 选作一个消息窗口。先验证 `offset < size`，再做 `len <= size - offset`，这样即使输入接近 `UINT64_MAX` 也不会在范围判断时发生加法回绕。

```c
/* file: domain_shared_window.c */
#include <assert.h>
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

#define WINDOW_BASE UINT64_C(0xc8001000)
#define WINDOW_SIZE UINT64_C(0x1000)

enum domain_id { DOMAIN_LINUX, DOMAIN_OPTEE };

static bool resolve_call_buffer(enum domain_id active_domain, uint64_t offset,
                                uint64_t len, uint64_t *pa)
{
    if (active_domain != DOMAIN_LINUX)
        return false;
    if (offset >= WINDOW_SIZE || len == 0 || len > WINDOW_SIZE - offset)
        return false;

    *pa = WINDOW_BASE + offset;
    return true;
}

int main(void)
{
    uint64_t pa = 0;

    assert(resolve_call_buffer(DOMAIN_LINUX, 0, WINDOW_SIZE, &pa));
    assert(pa == 0xc8001000);
    assert(resolve_call_buffer(DOMAIN_LINUX, 0xfff, 1, &pa));
    assert(pa == 0xc8001fff);
    assert(!resolve_call_buffer(DOMAIN_LINUX, 0xfff, 2, &pa));
    assert(!resolve_call_buffer(DOMAIN_LINUX, WINDOW_SIZE, 1, &pa));
    assert(!resolve_call_buffer(DOMAIN_LINUX, 0, 0, &pa));
    assert(!resolve_call_buffer(DOMAIN_LINUX, 1, UINT64_MAX, &pa));
    assert(!resolve_call_buffer(DOMAIN_LINUX, UINT64_MAX, 1, &pa));
    assert(!resolve_call_buffer(DOMAIN_OPTEE, 0, 1, &pa));
    assert(pa == 0xc8001fff);

    puts("shared-window checks passed");
    return 0;
}
```

用 `cc -std=c11 -Wall -Wextra -Werror domain_shared_window.c -o domain_shared_window` 编译后执行 `./domain_shared_window`。最后一个字节可以使用，长度增加到两个字节就会越过窗口。真实固件调用点可以对照 `sbi_mpxy_set_shmem()`。它先检查地址和标志，再通过 `sbi_domain_check_addr_range(sbi_domain_thishart_ptr(), ...)` 确认当前域对整个 MPXY 缓冲区有 S-mode 的读写许可，然后记录共享状态。在加入动态 MPT 后，软件域策略和缓冲区的有效授权需在注册、使用和撤销时保持一致。 [OpenSBI MPXY 共享内存注册](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_mpxy.c#L334-L389)

OP-TEE 的 `std_entry_with_parg()` 先检查消息头的物理范围和对齐，再读取参数个数以计算完整消息大小。 [OP-TEE RISC-V 的共享消息入口](https://github.com/OP-TEE/optee_os/blob/bffdda07ee61910cc63f45c45838fb2b59288c71/core/arch/riscv/kernel/thread_optee_abi.c#L182-L286)

```c
num_params = READ_ONCE(arg->num_params);
if (num_params > OPTEE_MSG_MAX_NUM_PARAMS)
    return OPTEE_ABI_RETURN_EBADADDR;

sz = OPTEE_MSG_GET_ARG_SIZE(num_params);
```

如带 RPC 参数，代码会把尾部也计入 `sz`，再用 `core_pbuf_is()` 检查整个范围。传给 `call_entry_std()` 的是局部变量 `num_params`，避免再次读取共享区里的参数个数。注册共享内存入口 `std_entry_with_regd_arg()` 通过 cookie 获取对象，用偏移获取消息，最后释放映射和引用。

课程 ABI 需要约定缓存属性、读写方向及缓冲区何时归还。用于决定控制流或权限的共享字段应先复制到可信私有内存，再对副本校验和使用。单次读取参数数只能固定该字段的值，其他共享字段仍可被 Linux 并发改写。动态共享还要处理在途引用和撤销时点，确认旧调用清理完成后再归还缓冲区。

### 3.10.5 验证 OpenSBI 与 OP-TEE 的集成顺序

在现有环境先执行 §3.9.1 的源码检索，画出一条实际的 cold/warm boot 路径。然后准备以下验收记录。Smmpt 硬件行为需在具备相应实现的模拟器、RTL 或 SoC 上采集。

| 阶段 | 正例 | 拒绝或恢复对照 | 通过证据 |
| --- | --- | --- | --- |
| 固定 Hart、静态域 | 双方分别读取本域数据，共享页可以往返 | Linux 对 TEE 私有页与 RDSM 表页的访问均失败 | 记录 Hart、域、地址、`mmpt` 读回和实际接收 trap 的模式 |
| 同一 Hart 往返 | Linux → OP-TEE → Linux 后各自能继续读本域私有页 | 越界共享参数被拒绝，调用方可继续执行 | 记录每次入口/返回的 PC、活动域、`satp` 和 `mmpt`，检查两份上下文一致 |
| 同一硬件标签复用 | 两域复用同一 SDID 和 ASID 时，相同 VA 分别得到各自的翻译结果 | 两域翻译到同一测试 PA 时，目标域仍按自身 MPT 拒绝访问 | 记录 `satp/mmpt`、本地 fence、读到的数据与 M-mode trap |
| 多 Hart 撤销和 I/O | 所有相关 Hart 确认旧权限失效后授予新用途 | 延迟一条确认时不得宣布成功；设备访问另查 I/O fault | 每个 Hart 的确认、设备侧排空结果和最终授权时间的顺序可核对 |

日志只记录测试地址和状态，使用无秘密的占位数据。下一阶段对任意一次失败，要能从记录区分入口/页表配置、PMP、MPT、切换时序和 I/O 策略。

### Chapter 03 总结

本章需要牢牢记住的几个核心观点：

- Supervisor Domain 是独立的安全信任边界，不等于 Privilege Mode、Hart 或 VM。
- RDSM 管理 Domain 之间的隔离，SDSM 管理 Domain 内部的软件与工作负载。
- `mmpt` 提供当前 Hart 的 MPT 保护上下文；SDID 是 Hart-local 标识，而不是全局唯一的 Domain ID。
- 跨 Domain 的资源转移、上下文切换和共享访问，都需要可信管理者协调。
- 完整的 Domain 隔离还必须覆盖设备、DMA、中断和执行状态，不能只有 Memory Protection。

## Chapter 03 — Staff Engineer 级测试题

10 道场景题 · 每题 10 分

Q1. 一个 16-Hart SoC 计划让 Hart 0–7 运行 Linux，Hart 8–15 运行 OP-TEE。请设计两种 Domain Scheduling 方案，并说明各自的安全与性能取舍。

比较静态 Hart 绑定和动态时间复用。考虑 Domain 切换成本、CPU 利用率、缓存状态、专用核资源、调度延迟及跨 Hart 权限同步。

Q2. 某工程师认为每个 Supervisor Domain 应该拥有一个固定的物理 Hart，因此不需要 Domain Context Switch。这个判断有哪些局限？

静态绑定是可行方案，但并非架构要求。同一个 Hart 可在不同时刻运行不同 Domain，适合弹性资源分配或同步安全服务调用。

Q3. Hart 0 的 SDID=1 对应 Linux，Hart 1 的 SDID=1 对应 TEE。硬件是否一定配置错误？
不一定。SDID 是 Hart-local。必须结合对应 Hart 的 MPT Root 和软件 Domain 映射判断，不能假定数值全局唯一。


Q4. 假设某 Hart 从 Domain A 切换到 B，只更新了 mmpt.PPN，没有恢复相应的 Supervisor CSR。可能出现哪些问题？
可能继续使用 A 的 satp、stvec、sscratch 等状态，导致错误映射、异常处理错乱或敏感执行状态泄露。应完整定义 Domain 上下文及恢复顺序。


Q5. RDSM 把一块 Linux 页面重新授权给 TEE，但另一 Hart 仍然缓存旧 MPT 权限。你会如何设计安全完成条件？
撤销旧访问、控制并发、同步 MPT、处理相关 Hart 缓存和在途操作、确认设备访问状态，并在旧权限真正失效后授予新用途。


Q6. 有人提出让 Linux 直接修改 MPT，以减少 ecall 的性能开销。如何在保留性能优势的同时保证安全边界？
不能给予不可信 Linux 无约束的 MPT 修改权。可考虑可信管理接口、批量授权、异步请求或策略受限的委托机制，并严格验证其不能扩大权限。


Q7. OP-TEE 想通过 RDSM 获得一个新的 Secure DMA Device。除了 MPT，需要检查哪些资源？
设备 MMIO、IOMMU/I/O MPT、DMA 描述符及在途操作、中断路由、设备内部残留状态、复位/清理、设备配置权限和生命周期。


Q8. 比较 RDSM 与 OpenSBI sbi_domain Framework。什么情况下可以复用现有代码，什么情况下需要设计新的安全管理组件？
可复用软件域、Hart 和内存区域抽象，并沿既有上下文恢复路径返回低权限态。强制 MPT 的平台还需要实现根表管理、SDID 生命周期、缓存同步和共享授权，并在硬件保护配置失败时留在可信故障路径。


Q9. 如果要求 Linux 与 OP-TEE 可以共享 4KiB Buffer，但不允许 Linux 写入，请设计 Ownership 与 Permission 模型。
明确 Owner、请求者、当前访问授权和生命周期。可让 TEE 保持 Ownership，Linux 仅获只读授权；并验证 MMU、MPT、I/O 路径及撤销机制。


Q10. 请为 Linux + OP-TEE + RDSM 设计最小 TCB 与 Threat Model。列出至少三个关键安全不变量。
例如 Linux 无法访问 TEE Private PA；只有授权管理者能改变 MPT；共享内存撤销完成后旧 Domain 无权访问；DMA 不得绕过隔离；跨域切换不泄露寄存器状态。明确外部 Debug、RoT 和固件依赖。


掌握标准： 能够独立画出 RDSM、Linux Domain、OP-TEE Domain、MPT、Hart 和 I/O 隔离之间的关系，并能够说明一次 Domain Switch 以及一次 Memory Ownership Transfer 需要满足的安全条件。

# Part I 学习总结与综合考核

经过三个 Chapter，我们已经从最初的问题：

“为什么 RISC-V 有 PMP，还需要 SMMPT？”

逐步建立了一套完整的 Supervisor Domain 安全架构模型。

![](img/ssmpt_part_i_arch.png)

## 最终综合测试：你是否真正理解了 Part I？

建议用下面三个问题检查是否已经形成完整的架构思维。

综合题 A：威胁模型

假设 Linux 已被 Rootkit 完全控制。攻击者既能够修改 `satp`，也能够控制一个 DMA Engine。

请从 CPU Memory Access、DMA Transaction、RDSM、MPT 和 I/O Protection 五个角度解释，为什么它仍然不能读取 OP-TEE 的 Private Key。

综合题 B：Domain Switching

假设一个 Hart 先运行 Linux Domain，随后进入 OP-TEE Domain，再返回 Linux。

请画出三次执行阶段的 `Privilege Mode`、`satp`、`mmpt`、SDID、MPT Root 和必要 Context State 的变化，并说明哪些状态必须由可信组件控制。

综合题 C：架构设计

你正在负责一颗 16-Hart RISC-V Server SoC 的安全架构设计。

需要同时运行 Linux、OP-TEE 和未来的 Confidential VM。请给出 Supervisor Domain 划分方案，讨论 RDSM 与 OpenSBI 的职责边界、Domain 之间的共享内存、设备分配和多 Hart 管理。

这三个问题如果能够完整回答，说明已经不只是记住 SMMPT 的概念，而是能够从威胁模型推导出实际安全系统的关键架构。

## 下一阶段：Part II — SMMPT 核心硬件机制

现在可以进入真正的硬件细节了。

[Part II](2_smmpt_core_hardware_mechnism.md) 将从 Chapter 04 开始，深入 `mmpt` CSR、`msdcfg`、SDID、MPT 表格式、MPTE 编码、MPT Walk、权限检查、故障处理以及 `MFENCE.PA` / `MINVAL.PA`。

其中我最建议优先完成的实战是：

给定一个 RV64 物理地址、一套 MPT Root 和具体 MPTE 内容，亲自计算 CPU 怎样一步一步查表，最终决定 Linux 或 OP-TEE 是否有权读取该物理地址。

这是从架构理解过渡到真正具备 SMMPT Firmware 实现能力的关键一步。

主要参考：[SDAP Frozen 规范提交](https://github.com/riscv/riscv-smmtt/commit/bd7d394)、[OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md)、[OP-TEE RISC-V 源码](https://github.com/OP-TEE/optee_os/tree/master/core/arch/riscv)。本讲义中的架构示例与参考接口用于教学，未将其视为现有上游软件已经完成的标准实现。

