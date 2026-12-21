# RISC-V SMMPT 架构深度教程

PART II · Chapter 04–06 · 核心硬件机制

本部分将深入 RISC-V Supervisor Domain 的硬件隔离机制，重点研究 `mmpt`、MPT、MPTE、Table Walk 和 Memory Access Permission Check。

我们将以一个贯穿三个章节的案例展开：

在同一个 RV64 SoC 中，Linux 和 OP-TEE 都运行在 S-mode，但 Linux 无法访问 OP-TEE 的私有物理内存。

通过这个案例，逐步弄清楚硬件究竟是如何识别 Domain、找到权限表、执行权限检查，以及产生异常的。

## 规范基线与源码版本

本篇沿用 Chapter 01–03 的 **SDAP Frozen 快照 `v0.9-bd7d394`（2026-12-11）**。代码中的能力探测、CSR 字段、MPTE 格式和 trap 现象按此基线说明。 [Frozen 文档](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/index.html) · [固定规范提交](https://github.com/riscv/riscv-smmtt/commit/bd7d394)

三章共用一套样例。Linux 的 MPT 根表在 `0x80010000`，OP-TEE 的在 `0x80020000`，均位于 Part I 的 RDSM 私有区域。访问沿用一个合成的 VA `0x40003128`，目标是 OP-TEE 私有区的 SPA `0xC0023128`。固件示例使用 RV64，MPT 采用 Smmpt43。 [Part I 内存布局](1_basic_arch_and_design.md)

开源代码阅读包含 OpenSBI 和 OP-TEE 的现有启动、CSR 与异常路径，以及 OpenSBI Smsd RFC v7、QEMU Smsd 实验 v9 的建表、模拟器查表和测试。两组补丁对应的基线可能有版本差异，使用时同时记录固件、QEMU 和规范版本。文中的 `lab_*` 函数和 C 模型可以按文末步骤独立构建。 [OpenSBI Smsd RFC v7](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/) · [QEMU Smsd v9](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

# Chapter 04 — `mmpt` CSR 与 Supervisor Domain 上下文

核心主题：一个 Hart 如何知道自己当前属于哪个安全域？

## 4.1 本章学习目标

完成本章之后，应当能够：

1. 准确解释 `mmpt.MODE`、`mmpt.SDID`、`mmpt.PPN` 的作用。
2. 理解 `mmpt` 与 `satp` 在硬件设计上的本质区别。
3. 读懂 RV32/RV64 的 `mmpt` CSR 编码。
4. 理解 `SDID` 为什么是 Hart-local Identifier，而不是全局唯一 Domain ID。
5. 使用 RISC-V 汇编构造和修改 `mmpt`。
6. 理解为什么写入 `mmpt` 不等于完成安全的 Domain Switching。

## 4.2 从一个最基本的问题开始

假设我们现在有一颗 RV64 SoC，运行以下两个操作系统：

```bash
                RISC-V SoC
                     |
                CPU Hart 0
                     |
         +-----------+-----------+
         |                       |
      Linux                   OP-TEE
      S-mode                  S-mode
         |                       |
     Domain A                Domain B
         |                       |
     Linux DDR               Secure DDR
```

假设 Linux 和 OP-TEE 轮流在 Hart 0 上以 S-mode 运行。

这意味着，单纯依靠 RISC-V 的 Privilege Mode，硬件无法将它们区分为不同的安全等级。

那么问题来了：

当 Hart 0 执行一条 Load 指令时，硬件如何判断当前访问者是 Linux 还是 OP-TEE？

不能只依赖 `satp`。

因为 `satp` 主要决定当前虚拟地址转换的方式和根页表；Linux 作为自己的页表管理者，可以重新创建映射。

例如：

```bash
Linux Virtual Address
        |
        v
Linux Page Table
        |
        v
0xC0023000  <- OP-TEE 私有数据页
```

Linux 可以在自己控制的页表中填入指向 Secure DDR 的 PTE。这只完成了翻译配置，硬件还要检查得到的 SPA 是否获准访问。

即使这种映射最终会被 PMP 拒绝，问题仍然存在：

如何在多个动态 Domain 之间，以更细的物理内存粒度、高效管理各自的访问权限？

SMMPT 的答案是：

为当前 Hart 配置一个独立于 `satp` 的、由 M-mode 管理的内存保护上下文。

这个上下文的核心就是 `mmpt` CSR。

## 4.3 `mmpt` 的设计理念

`mmpt` 可以理解为当前 Hart 的 Supervisor Domain Memory Protection Context Selector。

在 RV64 中，它至少承担三个职责：

```bash
                     mmpt CSR
                         |
          +--------------+--------------+
          |              |              |
         MODE           SDID           PPN
          |              |              |
     MPT 地址模式    当前本地域标识    Root MPT 地址
          |              |              |
          |         缓存、fence         |
          |                             |
          +-------------+---------------+
                        v
              按 SPA 查询 MPT 权限
                        v
                  MPT 检查结果
```

其中：

- `MODE` 回答：采用什么形式的物理内存保护表？
- `SDID` 回答：当前 Hart 运行的是哪个本地 Supervisor Domain 上下文？
- `PPN` 回答：当前 Domain 使用的 MPT 根表在哪里？

这三个字段有联系，但不是相同的概念。

例如，`Linux Domain` 与 `OP-TEE Domain` 可能都使用 `Smmpt43`，但是它们具有不同的 `SDID` 和 `MPT Root`。

两个 Domain 的示意配置

| 字段      | Linux        | OP-TEE       |
| ------- | ------------ | ------------ |
| `MODE`  | `Smmpt43`    | `Smmpt43`    |
| `SDID`  | `1`          | `2`          |
| `PPN`   | `0x80010`    | `0x80020`    |
| Root PA | `0x80010000` | `0x80020000` |

> 假设两个 MPT Root 均位于可信 M-mode Firmware 管理的内存中。数字用于后文教学计算。

当 Hart 从 Linux 切换到 OP-TEE 时，`RDSM` 需要将当前硬件保护上下文切换为 `OP-TEE` 的配置。

一次 MPT 查表从 `MODE` 与 `PPN` 选出的表开始，按 SPA 索引取权限。表和叶项里无需记录 SDID。即使硬件只实现标签 0，固件也能切换两张根表，只是要处理标签复用时的缓存同步。 [Smsd 的 mmpt 定义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [MPT 查询规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

## 4.4 RV64 `mmpt` CSR 的完整位域

规范定义：

- CSR 名称：`mmpt`
- CSR 编号：`0x382`
- 特权等级：M-mode
- 宽度：`MXLEN`，即 M-mode 的 XLEN。RV64 布局按 `MXLEN=64` 选择。

对于 RV64：
RV64 `mmpt` 位域布局
![](img/ssmpt_bit_filed.png)

| Bits  | 字段       | 说明             |
| ----- | -------- | -------------- |
| 63:60 | MODE     | 选择 MPT Mode    |
| 59:58 | Reserved | 当前规范要求写零       |
| 57:52 | SDID     | 6-bit 最大编码空间   |
| 51:44 | Reserved | 当前规范要求写零       |
| 43:0  | PPN      | Root MPT 的物理页号 |

注意，`SDID` 字段虽然在编码上有 `6 bit`，但硬件不必实现全部位。

规范将实际实现位数称为 `SDIDLEN`，最大为 6，最小甚至可以是 0。

按位域分别判断写入结果。`MODE` 和 `PPN` 按规范标出的 WARL（Write Any Values, Reads Legal Values）规则读回。`SDID` 实现低位优先，未实现的高位读零。图中的保留位属于 NZR，固件应写零。调试时分开比较各字段，避免把 SDID 高位被裁掉误判为 `MODE` 不可用。 [Smsd 的寄存器位域和 SDIDLEN](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

RV32 布局也需要掌握：

| Bits  | RV32 字段  |
| ----- | -------- |
| 31:30 | MODE     |
| 29:28 | Reserved |
| 27:22 | SDID     |
| 21:0  | PPN      |

可以看到，RV32 和 RV64 的字段位置不同，因此 Firmware 不能使用同一组位移常量直接处理所有架构。

例如在实现至少 1 位 SDID 的 RV32 Hart 上，将 `Smmpt34`、SDID 1、根表 PA `0x80010000` 编码为 `(1u << 30) | (1u << 22) | 0x80010u = 0x40480010`。根页号仍以 4 KiB 为单位，只是 RV32 将它放在低 22 位。 [Smsd 的 RV32 位域](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

## 4.5 `MODE`：选择不同的内存保护模式

RV64 下的 `MODE` 编码：

| MODE | 名称      | 物理地址宽度       | MPT 层数 |
| ---- | ------- | ------------ | ------ |
| 0    | Bare    | 不启用 MPT 分页保护 | —      |
| 1    | Smmpt43 | 43 bit       | 3      |
| 2    | Smmpt52 | 52 bit       | 4      |
| 3    | Smmpt64 | 64 bit       | 5      |

对于 RV32，`MODE=1` 对应 `Smmpt34`，使用两级保护表。

这个表列出规范定义的 MPT 模式。RV64 的 `4–13` 保留，`14–15` 用于自定义模式。RV32 的 `2` 保留，`3` 用于自定义模式。具体实现可以只支持部分模式，写入不支持的模式时应以 WARL 读回为准。 [Smsd 的 MODE 编码](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

这里最容易犯的错误，就是把 `Smmpt43` 误认为 `Sv39` 的另一种名称。

实际上：

- `Sv39` 的 39 bit 描述的是 Virtual Address Space。
- `Smmpt43` 的 43 bit 描述的是 `Supervisor Physical Address Space`。
- `Sv39` 的叶节点用于完成地址转换及权限检查。
- `Smmpt43` 的叶节点只提供物理地址的访问类型权限，不生成新的物理地址。

假设一个系统使用：

```bash
satp.MODE = Sv39
mmpt.MODE = Smmpt43
```

这完全合理。

同一个系统也可能使用 `Sv48` 加 `Smmpt52`。

两个模式不需要名称或地址位数一致，但必须满足平台实际地址能力和资源访问需求。

`mmpt.MODE=Bare` 时软件必须写 `PPN=0`，此时跳过 MPT 页级检查，适用的 PMP/Smepmp 仍然生效。

进入 Bare 时仍可保留已实现的 SDID。若同一 SDID 的 `MODE` 改变，例如从 Smmpt43 临时切进 Bare 再恢复，两次变化都需要覆盖该 SDID 全部地址的 `MFENCE.PA`。 [Smsd 的 Bare 与 MODE 变更规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

在启用 `Smsd` 的架构中，MPT 和 e(PMP) 共同构成内存访问保护机制。

## 4.6 `PPN`：它究竟保存什么地址？

假设 MPT Root 的物理地址为：

```
Root MPT PA = 0x80010000
```

假设使用 4 KiB Page Size，那么：
```bash
PPN = 0x80010000 / 0x1000 = 0x80010
```

因此写入 `mmpt.PPN` 的是：

```
0x80010
```

而不是：

```
0x80010000
```

硬件读取 Root MPT 时，重新计算：

```bash
RootPA = mmpt.PPN << 12
```

这与 `satp.PPN` 的基本寻址思想相似，但指向的是不同的数据结构。

| RV64 模式 | 根表条目 | 根表尺寸与对齐 | PPN 如何换算 |
| --- | --- | --- | --- |
| Smmpt43 / Smmpt52 | 512 × 8 B | 4 KiB | `root_pa >> 12` |
| Smmpt64 | 4096 × 8 B | 32 KiB | 仍是 `root_pa >> 12`，`mmpt.PPN[2:0]` 读零 |

Smmpt64 的顶层 SPA 索引宽 12 位，下级表仍是 512 项。比较时把它和 Sv39/Sv48 的虚拟页表分开计算。两种表都可能碰到 4 KiB 页，但 `mmpt` 选择的是物理权限表，`satp` 选择的是 VA 翻译表。 [Smsd 和 MPT 规范](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

Smmpt34 的根表有 `512 × 4 B = 2 KiB` 的有效表项，规范仍要求把根表放在 4 KiB 边界。Smmpt64 则保留 4 KiB 的 PPN 单位，并通过低三位读零体现 32 KiB 对齐。例如将 `0x80011000` 当作 Smmpt64 根表得到 `PPN=0x80011`，硬件读回的根地址可能变为 `0x80010000`。固件应在分配和编码时检查对齐，避免查到另一张表。 [MPT 表尺寸](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html) · [Smsd 根表对齐规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

## 4.7 `SDID`：为什么它不是全局 Domain ID？

这是本章最重要的设计细节之一。

假设系统有两个 Hart：

```bash
Hart 0                       Hart 1
  |                             |
SDID = 1                    SDID = 1
  |                             |
Linux Domain                OP-TEE Domain
```

是否违反规范？

不一定。

因为规范中 `mmpt.SDID` 是 `Hart-local Identifier`。

它标识的是该 Hart 本地可以缓存和区分的 `Supervisor Domain` 上下文，而不是 SoC 范围内的全局 Domain 身份。

这和 `ASID`、`VMID` 有相似的设计思想。

例如，Hart 内部可能存在：

```bash
Translation / Permission Cache

Key:
    SDID
    ASID / VMID
    Address

Value:
    Cached Translation / Permission
```

这里仅是用于解释缓存隔离的概念模型，不要求实际硬件采用这个完全相同的 `Cache Tag` 结构。

一个更重要的结果是：不能直接使用 Hart-local SDID 作为整个 SoC I/O 请求的全局安全标识。

DMA 等全局事务需要 I/O Domain Classification 和相应的隔离机制。

规范还明确提出，SDID 与 ASID/VMID 一起影响相关内存管理 Fence 指令的有效作用域。

例如两个域都用 ASID 7，分别装入 SDID 1 和 2 时，规范把有效标识视为 `(1, 7)` 和 `(2, 7)`。要在 SDID 2 下按 ASID 同步翻译，先装入目标 SDID，再用寄存器提供 ASID 7。若另一个 Hart 也缓存过该域的状态，它需要按自己的本地 SDID 处理同步。 [Smsd 对翻译 fence 的扩展](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

### SDID 复用为什么危险？

考虑：

```bash
T0:
  Domain A
  SDID = 3
  MPT  = Root_A

T1:
  Domain A Destroyed

T2:
  Domain B Created
  SDID = 3
  MPT  = Root_B
```

如果旧的权限缓存仍然保存着 SDID=3 对应的 Domain A 权限，新的 Domain B 可能观察到不属于自己的旧权限状态。

所以，SDID 复用不仅涉及软件数据结构回收，还涉及`硬件缓存同步`。

这也是为什么规范明确规定，修改 `MPT 结构`或`复用 SDID` 时，可能需要执行 `MFENCE.PA`。

对本例可用 `MFENCE.PA x0, t0` 清理本 Hart 上标签 3 的全部 MPT 地址，其中 `t0=3`。若 `t0` 保存 0，则表示标签 0。把指令操作数改成 `x0` 才表示所有 SDID。复用还涉及旧的地址翻译，需另行覆盖目标上下文的 `SFENCE.VMA`，有 H 扩展时再审查 VS/G-stage。 [Smsd fence 操作数](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

## 4.8 `msdcfg`：为什么还需要另一个 `CSR`？

仅使用 `mmpt` 能够标识当前 Domain 以及它的 MPT。

但 Domain 并不只有内存资源，还可能需要：

- 中断资源分配。
- QoS ID。
- 资源监控与带宽控制。

因此规范引入：

```bash
msdcfg CSR = 0x74E
```

目前公开定义的主要字段包括：

| 字段   | 作用                                 |
| ---- | ---------------------------------- |
| SIDN | 选择当前 Hart 的 Supervisor Interrupt Domain |
| SRL  | 与 `SSRM` 一起限制 `srmcfg.RCID` 的取值 |
| SML  | 与 `SSMM` 一起限制 `srmcfg.MCID` 的取值 |
| SSRM | RCID 模式，影响允许的 ID 范围及请求携带的有效 RCID |
| SSMM | MCID 模式，影响允许的 ID 范围及请求携带的有效 MCID |

这些字段分别由 `Smsdia`、`Smsdqosid` 等扩展定义。

关键认识：

`mmpt` 主要承载内存保护和本地域标识；`msdcfg` 承载相关可选 Domain 扩展的配置。

实现 Smsd 时必须提供两个 CSR。没有实现可选域扩展的 Hart 将 `msdcfg` 实现为只读零。即使实现了 Smsdia，单中断域上的 `SIDN` 也可能只读为 0。因此能力探测要分别记录扩展声明、CSR 是否可读及各字段能力。 [Smsd 的 msdcfg 定义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [Smsdia 的 SIDN](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsdia.html) · [Smsdqosid 的 ID 配置](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsdqos.html)

## 4.9 C 和汇编实战：编码、读回、探测

本篇整套代码以 RV64 为例。先用可在宿主机测试的 C 编码器构造 CSR 值，再用 M-mode 汇编写入并核对读回。Linux 和 OP-TEE 的根表都来自 Chapter 01 的 RDSM 私有区。两个 Hart-local SDID 是示例分配，硬件要至少实现 2 位才能同时用 1 和 2。

### 4.9.1 C 编码器先检查参数，再拼位域

```c
/* file: mmpt_format.h */
#ifndef MMPT_FORMAT_H
#define MMPT_FORMAT_H

#include <stdbool.h>
#include <stdint.h>

enum mmpt_mode {
    MMPT_BARE = 0,
    MMPT_SMMPT43 = 1,
    MMPT_SMMPT52 = 2,
    MMPT_SMMPT64 = 3,
};

#define MMPT_SDID_SHIFT 52u
#define MMPT_SDID_FIELD (UINT64_C(0x3f) << MMPT_SDID_SHIFT)
#define MMPT_PPN_MASK   ((UINT64_C(1) << 44) - 1)

static inline bool mmpt_pack(unsigned mode, unsigned sdid, unsigned sdidlen,
                             uint64_t root_pa, uint64_t *value)
{
    if (!value || mode > MMPT_SMMPT64 || sdidlen > 6 ||
        sdid >= (1u << sdidlen))
        return false;

    uint64_t align = mode == MMPT_SMMPT64 ? 32768 : 4096;
    uint64_t ppn = root_pa >> 12;

    if ((root_pa & (align - 1)) || ppn > MMPT_PPN_MASK)
        return false;
    if (mode == MMPT_BARE && ppn != 0)
        return false;

    *value = ((uint64_t)mode << 60) |
             ((uint64_t)sdid << MMPT_SDID_SHIFT) | ppn;
    return true;
}

#endif
```

`sdidlen=0` 时条件变成 `sdid < 1`，因此允许使用标签 0。`root_pa >> 12` 后仍检查 44 位 PPN 的容量，避免掩码静默截断导致固件选择另一张表。PPN 的编码上限和 Smmpt43 查询所接受的 SPA 位数是两项独立检查。平台分配器还要确认这些物理地址确实可用。换成 RV32 时应重新定义其位域与模式表。

| 域 | 根表 PA | PPN | SDID | 传给 `csrw` 的数值 |
| --- | --- | --- | --- | --- |
| Linux | `0x80010000` | `0x80010` | 1 | `0x1010000000080010` |
| OP-TEE | `0x80020000` | `0x80020` | 2 | `0x1020000000080020` |

以上是格式正确的期望值。实现可能不支持该模式、全部 SDID 位宽或期望的 PPN。对于不支持的 `MODE`，`mmpt` 按 WARL 规则产生合法的读回值，所以软件必须检查读回。 [Smsd 的 mmpt 定义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

### 4.9.2 M-mode 汇编和 C 探测

下面使用 RV64 ABI。参数经 `a0` 传入，`csrr` 把 WARL 读回值放进 `a0` 返回。数值 `0x382` 可由普通 CSR 汇编器接受，因此便于先编译和反汇编。执行之前必须通过可信平台能力描述或有 trap 保护的探测确认 Smsd 可用。

```asm
# file: mmpt_rv64.S
    .text
    .balign 4
    .globl lab_mmpt_read
    .type lab_mmpt_read, @function
lab_mmpt_read:
    csrr a0, 0x382
    ret
    .size lab_mmpt_read, . - lab_mmpt_read

    .globl lab_mmpt_write_sync
    .type lab_mmpt_write_sync, @function
lab_mmpt_write_sync:
    # MFENCE.PA x0, x0: order and invalidate the local MPT cache.
    .insn r 0x73, 0, 0x19, x0, x0, x0
    csrw 0x382, a0
    csrr a0, 0x382
    .insn r 0x73, 0, 0x19, x0, x0, x0
    ret
    .size lab_mmpt_write_sync, . - lab_mmpt_write_sync
```

两个全范围 MPT fence 是单 Hart 教学探测采用的保守做法，覆盖同一标签下临时改变 MODE 或根表的前后边界。`x0,x0` 的全部范围仍限于执行指令的 Hart。该序列还需要独立的翻译缓存管理，且跨 Hart 发布表页需先保证写入可见性。指令编码与参数以目标版本为准。 [Smsd 的 fence 语义](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [RISC-V Opcodes 编码讨论](https://github.com/riscv/riscv-opcodes/pull/389)

```c
/* file: mmpt_probe.c */
#include "mmpt_format.h"

extern uint64_t lab_mmpt_read(void);
extern uint64_t lab_mmpt_write_sync(uint64_t value);

enum probe_result {
    PROBE_OK, PROBE_BAD_INPUT, PROBE_UNSUPPORTED, PROBE_RESTORE_FAILED,
};

/*
 * Run on one confirmed Smsd hart in an isolated M-mode setup.
 * root_pa names a correctly sized, aligned and initialized scratch root.
 * Keep this hart at effective M privilege throughout the probe.
 */
enum probe_result lab_probe_mmpt(unsigned mode, uint64_t root_pa,
                                 unsigned *sdidlen)
{
    uint64_t trial;

    if (!sdidlen || mode == MMPT_BARE ||
        !mmpt_pack(mode, 0, 0, root_pa, &trial))
        return PROBE_BAD_INPUT;

    uint64_t initial = lab_mmpt_read();
    uint64_t readback = lab_mmpt_write_sync(trial);
    unsigned mask = 0;
    bool accepted = readback == trial;

    if (accepted) {
        readback = lab_mmpt_write_sync(trial | MMPT_SDID_FIELD);
        accepted = (readback & ~MMPT_SDID_FIELD) == trial;
        mask = (readback & MMPT_SDID_FIELD) >> MMPT_SDID_SHIFT;
        /* An implemented SDID mask is contiguous from bit 0. */
        accepted = accepted && (mask & (mask + 1u)) == 0;
    }

    if (lab_mmpt_write_sync(initial) != initial)
        return PROBE_RESTORE_FAILED;
    if (!accepted)
        return PROBE_UNSUPPORTED;

    *sdidlen = 0;
    while (mask != 0) {
        ++*sdidlen;
        mask >>= 1;
    }
    return PROBE_OK;
}
```

1. 先写入指定模式、真实对齐根表和标签 0。完整匹配后，才用相同的模式与根表探测 SDID。
2. 读回 SDID 字段的低位连续掩码。例如 `0b000111` 表示 3 位，全零表示 0 位。
3. 结束时恢复原配置。返回 `PROBE_RESTORE_FAILED` 时调用方应留在可信 M-mode 处理恢复，无法继续用原域上下文交接。

`PROBE_UNSUPPORTED` 表示本次请求与读回不匹配，原因可以是 `MODE` 不可用，也可以是 PPN 被调整或 SDID 探测返回了不符合预期的位。若要在日志里区分，先检查 `readback >> 60`，再检查 `readback & MMPT_PPN_MASK`，最后看 SDID 字段。输出参数 `sdidlen` 只在原配置确认恢复之后更新。调用者应在每个参与域运行的 Hart 上核对能力和表配置。

### 4.9.3 对照 OpenSBI 的 CSR 访问探测

OpenSBI 的 `hart_detect_features()` 用 `csr_read_allowed()` 探测部分可选 CSR。宏先清零 `trap.cause`，用 `csrrw` 临时改写 `mtvec`，再用 `csrr` 尝试读目标 CSR。若触发异常，`__sbi_expected_trap` 记录原因，并让执行返回到恢复原 `mtvec` 的指令。因每次调用都重置 cause，两个 CSR 探测可以复用同一个 `trap` 对象。目标 CSR 编号作为汇编立即数传入，所以调用处使用常数。 [OpenSBI CSR 探测宏](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/include/sbi/sbi_csr_detect.h#L17-L34) · [OpenSBI 预期异常入口](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_expected_trap.S) · [OpenSBI Hart 能力探测](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_hart.c#L511)

下面的接入示例直接使用 OpenSBI 的头文件。调用点位于已选择 expected-trap 入口的 M-mode 初始化阶段，并确保探测时屏蔽普通机器中断。两个 CSR 都读成功后才发布结果。

```c
/* file: opensbi_smsd_preflight.c */
#include <sbi/sbi_csr_detect.h>

bool lab_opensbi_probe_smsd_csrs(unsigned long *mmpt, unsigned long *msdcfg)
{
    struct sbi_trap_info trap = { 0 };

    unsigned long mmpt_value = csr_read_allowed(0x382, &trap);
    if (trap.cause)
        return false;

    unsigned long msdcfg_value = csr_read_allowed(0x74e, &trap);
    if (trap.cause)
        return false;

    *mmpt = mmpt_value;
    *msdcfg = msdcfg_value;
    return true;
}
```

两次读取都成功只能说明在当前 Hart 上可以读这两个 CSR，即使 `msdcfg_value=0` 也应保留该结果。执行 fence 前仍需确认可信平台声明及扩展版本，然后用 §4.9.2 核对目标 `MODE` 和根表能否写入。验证已安装的 MPT 确实保护目标访问还需要 Chapter 06 的低权限访存对照。

OpenSBI Smsd RFC v7 第 5/6 篇中，可以把三步对应到实际代码。`sbi_mpt_init()` 先查 `SBI_HART_EXT_SMSD`。`init_mpt_mode()` 在 RV64 上依次调用 `probe_mode()` 尝试 Smmpt64、Smmpt52、Smmpt43，只比较读回的 MODE。`probe_sdidlen()` 用选定模式和全 1 的 SDID 字段写入，取回标签位数，最后恢复原 CSR。RFC 在启动阶段作模式枚举时使用 PPN 0。§4.9.2 使用固件准备的根表，并额外比较 PPN、验证掩码和恢复读回，因此回答的是这组具体配置能否保留。 [OpenSBI Smsd RFC v7，第 5/6 篇](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

### 4.9.4 在宿主机验证读回和恢复分支

以下示例用可控的写入和读回序列驱动 §4.9.2 的 C 探测函数。每次写 CSR 的预期值都列在表中，可以检查编出的试探值、恢复写入次数和错误码。`saved_mmpt` 采用另一张根表，以便检查探测完成后确实写回了原来的 PPN。

```c
/* file: mmpt_probe_host.c */
#include <assert.h>
#include <limits.h>
#include <stdio.h>
#include "mmpt_probe.c"

static const uint64_t saved_mmpt = UINT64_C(0x1000000000080020);
static const uint64_t trial_mmpt = UINT64_C(0x1000000000080010);
static const uint64_t root_pa = UINT64_C(0x80010000);
static const uint64_t sdid_mask_3 = UINT64_C(7) << MMPT_SDID_SHIFT;

struct csr_step {
    uint64_t written;
    uint64_t readback;
};

static struct csr_step steps[3];
static unsigned step_count;
static unsigned step_index;

uint64_t lab_mmpt_read(void)
{
    return saved_mmpt;
}

uint64_t lab_mmpt_write_sync(uint64_t value)
{
    assert(step_index < step_count);
    assert(value == steps[step_index].written);
    return steps[step_index++].readback;
}

static void check_probe(uint64_t first_readback, uint64_t sdid_readback,
                        uint64_t restored, enum probe_result expected,
                        unsigned expected_sdidlen)
{
    unsigned sdidlen = UINT_MAX;

    step_count = 0;
    step_index = 0;
    steps[step_count++] = (struct csr_step){trial_mmpt, first_readback};
    if (first_readback == trial_mmpt)
        steps[step_count++] = (struct csr_step){
            trial_mmpt | MMPT_SDID_FIELD, sdid_readback
        };
    steps[step_count++] = (struct csr_step){saved_mmpt, restored};

    assert(lab_probe_mmpt(MMPT_SMMPT43, root_pa, &sdidlen) == expected);
    assert(step_index == step_count);
    assert(sdidlen == expected_sdidlen);
}

int main(void)
{
    check_probe(trial_mmpt, trial_mmpt | sdid_mask_3, saved_mmpt, PROBE_OK, 3);
    check_probe(trial_mmpt, trial_mmpt, saved_mmpt, PROBE_OK, 0);
    check_probe(0, 0, saved_mmpt, PROBE_UNSUPPORTED, UINT_MAX);
    check_probe(trial_mmpt ^ 1, 0, saved_mmpt, PROBE_UNSUPPORTED, UINT_MAX);
    check_probe(trial_mmpt, trial_mmpt | (UINT64_C(5) << MMPT_SDID_SHIFT),
                saved_mmpt, PROBE_UNSUPPORTED, UINT_MAX);
    check_probe(trial_mmpt, trial_mmpt | sdid_mask_3,
                0, PROBE_RESTORE_FAILED, UINT_MAX);

    unsigned sdidlen = UINT_MAX;
    step_count = 0;
    step_index = 0;
    assert(lab_probe_mmpt(MMPT_SMMPT64, root_pa + 0x1000, &sdidlen) ==
           PROBE_BAD_INPUT);
    assert(step_index == 0 && sdidlen == UINT_MAX);
    puts("mmpt probe checks passed");
    return 0;
}
```

用文末综合实验的脚本提取代码，然后执行以下两行。预期输出为 `mmpt probe checks passed`。

```sh
cc -std=c11 -Wall -Wextra -Werror "$lab_dir/mmpt_probe_host.c" -o "$lab_dir/mmpt_probe_host"
"$lab_dir/mmpt_probe_host"
```

固件侧读回可以对照 QEMU Smsd v9 的 `target/riscv/csr.c::write_mmpt()` 与 `tests/tcg/riscv64/test-smsd-csr.S`。测试循环逐个写入 MODE 编码，分开断言读回的 MODE、SDID、PPN。例如试探 `PPN=0x80407` 时，QEMU 对 Smmpt64 期待读回 `0x80400`，对 Bare 期待读回 0。该模型对不支持的 MODE 选择 Bare，SDAP 允许具体实现按 WARL 规则产生合法读回。补丁还分别注册了 `SDIDLEN=0/3/6` 的测试和关闭 Smsd 时的非法指令测试，可以用来区分 CSR 不可访问与字段读回发生变化。 [QEMU Smsd v9，第 1、6、9 篇](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

## 4.10 一次 Domain Switching 究竟需要做什么？

在 OpenSBI `bc4da35`，从 `sbi_domain_context_enter()` 跟到 `switch_to_next_domain_context()`，可看到代码交换 S-mode CSR 和 trap frame，然后分别调用 `sbi_hart_protection_unconfigure()`、`sbi_hart_protection_configure()`。首次交接则沿 `sbi_hsm_hart_start_finish()` → `sbi_hart_switch_mode()` 读。在进入非虚拟 S-mode 的分支，helper 会将 `satp` 写零，再用 `mret` 进入下一阶段。若下一阶段是 OP-TEE，它从 Bare 翻译环境开始，稍后由 `enable_mmu` 安装自己的页表。 [OpenSBI 域切换](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_domain_context.c#L108-L193) · [OpenSBI Hart 交接](https://github.com/riscv-software-src/opensbi/blob/bc4da35fa79d31351a9ebf9c969c120733461cb4/lib/sbi/sbi_hart.c#L829-L855)

| 需要定位的操作 | 加入 Smsd 时关注什么 |
| --- | --- |
| 保存源域执行现场和已分配 Hart 信息 | 保存 GPR、trap frame、S-mode CSR，必要时保存 FP/Vector、H/VS、计时器和中断状态 |
| 安装目标域内存保护 | 目标 MPT 必须已经建好并对当前 Hart 可见。检查实际 `mmpt` 与目标匹配，应用目标 PMP/Smepmp 策略 |
| 恢复 `satp` 和更新翻译上下文 | 标签或地址空间被复用时，在正确 SDID 下补做适用的 `SFENCE.VMA`。若启用 H，另审查 `HFENCE` 的范围 |
| 第一次或恢复后的 `mret` | 入口、栈、异常向量、页表以及 M-mode 返回状态都对应目标域。核对已有 helper 是否会重新写 `satp` 等 CSR |

OpenSBI Smsd RFC v7 给出了更直接的阅读路径。先在 `lib/sbi/sbi_mpt.c` 找 `sbi_mpt_hart_activate_for_domain()`，看它如何从 `sbi_domain` 取 MPT 私有状态。继续看 `sbi_mpt_hart_activate()`，它把根表 PA 右移成 PPN，通过所选模式的 `encode_mmpt()` 编码，再写 CSR、执行 fence、记录 Hart 上的软件状态。v7 仍是评审补丁。移植时要用本篇 Frozen 语义复核读回检查、SDID 复用与翻译同步的范围。 [OpenSBI Smsd RFC v7，第 5/6 补丁](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

实际的切换例程要让低权限上下文只在提交后可见。若 `mmpt` 读回不符，仍由 M-mode 处理，恢复源域的保护和执行现场后才允许回到源域。S-mode OP-TEE 自己安装 VA 翻译。其 `enable_mmu` 读取当前 Hart 的 `boot_mmu_config.satp[]` 后执行以下指令。 [OP-TEE RISC-V 启动汇编](https://github.com/OP-TEE/optee_os/blob/bffdda07ee61910cc63f45c45838fb2b59288c71/core/arch/riscv/kernel/entry.S#L495-L515)

```asm
    LDR     a2, 0(a1)
    csrw    CSR_SATP, a2
    sfence.vma zero, zero
```

`enable_mmu` 本身位于 `.identity_map`，从物理寻址切到新页表后，紧随 `csrw` 的指令仍能在同一地址取到。启用 ASLR 时，后面的代码再用偏移更新 `gp/tp/sp/ra`。在这之前，RDSM 已经为目标域安装 MPT，允许早期代码所在页取指，并允许页表的隐式读取和临时栈的读写。若第一次取指失败，逐项核对 `satp` 选中的页表、页表页的 MPT 权限和最终指令页的执行权限。

### 4.10.1 实验记录

在 §综合实验 中将汇编与 C 编译成 RV64 对象文件，并在反汇编中定位 CSR `0x382`、两条 `0x32000073` 与函数返回。目标支持 Smsd 时，再用同一接口记录 `saved / request / readback / restored`，比较 4 KiB 对齐的 Smmpt43 根表、32 KiB 对齐的 Smmpt64 根表和 SDIDLEN 为 0 的实现。读回能力需要在实际目标执行，汇编对象只用于核对编码。

## 4.11 `mmpt` 不代表什么？

最后明确几个常见误区。

| 错误理解                        | 正确认识               |
| --------------------------- | ------------------ |
| `mmpt` 代替 `satp`            | 两者职责不同             |
| 修改 `mmpt` 就完成 Domain Switch | 仍需完整 CPU/平台上下文管理   |
| SDID 全 SoC 唯一               | SDID 是 Hart-local  |
| SDID 越大，权限越高                | SDID 不代表特权等级       |
| `MODE=Bare` 关闭所有内存保护        | PMP 等其他保护仍存在       |
| `csrw mmpt` 自动同步 MPT        | 没有这一保证             |
| M-mode 访问也一定经过 MPT          | MPT 根据有效特权模式判断是否生效 |

硬件按有效特权决定 `mmpt` 是否活跃。举例来说，M-mode 以 `MPRV=1, MPP=S` 执行数据 load/store 时，数据访问采用 S-mode 的有效特权，若当前 `mmpt.MODE` 为分页保护模式，就要经过该域的 MPT。MPRV 只改变数据访问使用的权限，固件取指仍以 M-mode 执行。探测临时 `mmpt` 期间应清除 MPRV，并避免回调使用低权限访问，直到恢复可信上下文。 [Smsd 活跃条件](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [RISC-V MPRV 语义](https://docs.riscv.org/reference/isa/priv/machine.html)

## Chapter 04 — Staff Engineer 自测题

以下 10 题不仅考察定义，还要求能够解释设计取舍和安全后果。

1. SDID 一致性： 在 16-Hart SoC 中，Hart 0 的 SDID=1 属于 Linux，Hart 1 的 SDID=1 属于 OP-TEE，这种设计是否允许？如果允许，为什么 I/O 事务不能直接使用这个 SDID？

2. MPT 安全绕过： 如果 Linux 能够修改自己正在使用的 MPT Root，它能否通过修改 MPTE 访问 OP-TEE Private DDR？从 M-mode、PMP、MPT Table Storage 角度设计防护。

3. Domain Switch 设计： Linux → OP-TEE 切换过程中，只更新 `mmpt`、`satp` 然后执行 `mret`，是否足够？列出至少六类必须审查的状态。

4. SDID 复用： 一个 Domain 被销毁，SDID=3 随后分配给新 Domain。设计一个安全的回收和复用协议。

5. WARL 行为： 软件写入 MODE=3、SDID=63，但读回值与预期不同。应当如何定位硬件支持能力和 Firmware 配置错误？

6. 上下文一致性： 如果先恢复 OP-TEE 的 `satp`，却暂时保留 Linux 的 `mmpt`，是否可能出现安全问题？讨论中断、异常及乱序执行窗口。

7. Smmpt43 与 Sv39： 为什么不能因为两者分别为 43-bit 和 39-bit 就认为系统配置不兼容？从输入地址空间和功能角度解释。

8. MPRV： M-mode Firmware 设置 `mstatus.MPRV=1`，并使数据访问有效特权为 S-mode，这时访问是否应经过 MPT？说明判断依据。

9. Bare 模式： 如果一个 Domain 使用 `MODE=Bare`，是否还能对它宣称具备与其他 S-mode Domain 的强隔离？需要审查哪些补充保护机制？

10. 架构设计： 将 `mmpt` 扩展为同时存储所有 Domain 的完整访问权限是否更简单？为什么当前设计选择 CSR + Memory-resident MPT 的组合？

本章掌握标准： 不依赖规范，能够独立解释 `mmpt` 的完整位域、其与 `satp` 的边界，以及 M-mode 如何选择一个可信 Supervisor Domain 内存保护上下文。

# Chapter 05 — MPT 数据结构与`多级 Memory Protection Table`

核心主题：一个物理地址如何找到属于自己的 X/W/R 权限？

Chapter 04 解决了一个问题：

> 当前 Hart 如何找到某个 Domain 的 Memory Protection Context？

答案是 `mmpt`。

本章则要回答更深入的问题：

`mmpt.PPN` 指向的那一块物理内存，究竟存储了什么？硬件又如何根据物理地址从中找到访问权限？

## 5.1 本章学习目标

本章结束后，应该能够：

1. 理解 MPT `Radix Tree` 的整体组织。
2. 正确区分 Non-leaf MPTE 与 Leaf MPTE。
3. 掌握 Smmpt43 地址拆分与三级查表。
4. 准确理解 16 个 XWR Permission Tuple。
5. 手工编码、解码 MPTE。
6. 计算不同层级的内存覆盖范围。
7. 了解 NAPOT MPTE 的意义。
8. 独立实现一个简化的 MPT Builder 和 Software Walker。

## 5.2 为什么 MPT 使用类似 MMU 的 Radix Tree？

先回顾 PMP。

PMP 的基本设计是：

```bash
pmpcfg[]
pmpaddr[]
     |
     v
Physical Address Matching
     |
     v
Permission Check
```

每个 PMP Entry 能够描述一定物理地址范围。

如果我们想保护一段连续的 Secure DDR，那么 PMP 很合适。

但是考虑一个更复杂的情况：

Linux 正在不断分配和回收 4 KiB Page，其中部分页面需要动态交给 OP-TEE、受保护服务或独立 Domain。

物理页面可能非常分散：

```bash
Physical DDR

# 单独的碎片化示例
0xA4000000  Linux
0xA4001000  Linux
0xA4002000  OP-TEE
0xA4003000  Linux
0xA4004000  OP-TEE
0xA4005000  Shared
0xA4006000  Linux
...
```

如果所有变化都依赖有限的 PMP Entry，管理会越来越困难。

MPT 采用的思路是：

把物理地址访问权限保存到普通内存中的多级 Radix Tree，由硬件根据物理地址进行查表。

这样能够做到：

- 保护表数量可以根据实际映射需求动态增长。
- 可以实现 4 KiB 粒度的访问控制。
- 相邻的相同权限可以利用更高层级的叶节点表示。
- 允许硬件缓存查表结果。
- 由可信 M-mode Firmware 控制权限表，而不是交给不可信的 S-mode OS。

这就是为什么 MPT 在数据结构上与 MMU Page Table 相似，但最终目的不同。

## 5.3 Smmpt43 的三级表结构

我们首先研究 RV64 Smmpt43。

它是最适合用来掌握核心机制的模式，因为只有三级表，并且每级 512 个 MPTE。

![Smmpt43 Radix Tree](img/smmpt_radix_tree.png)

> 展示最深三级查找路径。实际硬件允许在 Level 2 或 Level 1 提前遇到 Leaf MPTE。

与 Sv39 Page Table 相似：

- Root MPT 有 512 个 Entry。
- 每个 Entry 为 64 bit，即 8 Byte。
- 每个 MPT Table 为 4 KiB。
- Root MPT 必须按 4 KiB 对齐。

但是，最大的区别即将出现。

## 5.4 Smmpt43 的物理地址拆分

Smmpt43 使用 43-bit Supervisor Physical Address：

![43-bit Supervisor Physical Address](img/smmpt_phy_addr_split.png)

理解这里的 `Range Offset` 非常重要。

传统 Sv39 的地址拆分通常是：

```bash
VPN[2] | VPN[1] | VPN[0] | Page Offset
  9        9        9          12
```

而 Smmpt43 是：

```bash
pn[2] | pn[1] | pn[0] | Range Offset
  9       9       9           16
```

为什么最下面保留 16 bit，而不是 12 bit？

因为：
```bash
2^16 =65536 = 64KB
```

一个最底层 Leaf MPTE 能够描述 64 KiB 物理地址范围。

但是，请注意：

64 KiB 不是最小的权限保护粒度。

一个 Leaf MPTE 内部包含 16 组独立的 XWR 权限：
```bash
16 * 4KB = 64KB
```

因此：

- 一个 MPTE 占用 8 Byte。
- 一个底层 Leaf MPTE 覆盖 64 KiB。
- 这 64 KiB 内部仍然可以独立设置 16 个 4 KiB Page 的权限。

这就是 SMMPT 在内存占用和保护粒度之间做出的关键设计取舍。

## 5.5 MPTE 有哪些类型？

一个 MPTE 可以属于以下类型：

```bash
MPTE
 |
 +-- Invalid (V=0)
 |
 +-- Valid
      |
      +-- Non-leaf (L=0)
      |     |
      |     +-- Next-level MPT PPN
      |
      +-- Leaf (L=1)
            |
            +-- Non-NAPOT (N=0)
            |      |
            |      +-- XWR[0..15]
            |
            +-- NAPOT (N=1)
                   |
                   +-- XWR + G
```

### Non-leaf MPTE

Smmpt43 Non-leaf 编码：

| Bits  | 字段                 |
| ----- | ------------------ |
| 0     | V                  |
| 1     | L=0                |
| 9:2   | Reserved           |
| 53:10 | Next-level MPT PPN |
| 63:54 | Reserved           |

与普通 Page Table Non-leaf Entry 类似，它告诉硬件下一层 MPT 在哪里。

假设：

```
Next-level MPT PA = 0x80021000
```

则：

```
PPN = 0x80021
```

编码为：

```text
MPTE = (PPN << 10) | 1
```

结果：

```
MPTE = 0x0000000020008401
```

其中：

```
V = 1
L = 0
PPN = 0x80021
```

注意这里是 `PPN << 10`，不是 `PPN << 12`。

因为：

- `<< 12` 是从 PPN 计算 4 KiB 物理地址。
- `<< 10` 是将 PPN 放入 MPTE 的 bit[53:10]。

它们属于两个不同的数据表示过程。

### Non-NAPOT Leaf MPTE

Leaf MPTE 的结构不同：

| Bits  | 字段             |
| ----- | -------------- |
| 0     | V              |
| 1     | L=1            |
| 2     | N=0            |
| 7:3   | Reserved       |
| 55:8  | XWR[0]～XWR[15] |
| 63:56 | Reserved       |

每组 XWR 占 3 bit，按 `X:W:R` 组织。

例如：

| XWR   | 权限                     |
| ----- | ---------------------- |
| `000` | 无访问                    |
| `001` | Read                   |
| `011` | Read + Write           |
| `100` | Execute                |
| `101` | Read + Execute         |
| `111` | Read + Write + Execute |

其中 `010`、`110` 是保留编码，不能当作合法的 Write-only 权限使用。

硬件不需要 Leaf MPTE 保存目标物理地址的 PPN，因为它不是地址转换表。物理地址本身并不会由 Leaf MPTE 重新映射。

这也是 MPT 与 MMU 的本质区别之一。

## 5.6 为什么一个 MPTE 需要包含 16 组权限？

假设物理内存：

```bash
0xC0000000 – 0xC0000FFF  RW
0xC0001000 – 0xC0001FFF  RW
0xC0002000 – 0xC0002FFF  NO ACCESS
0xC0003000 – 0xC0003FFF  RX
...
0xC000F000 – 0xC000FFFF  RW
```

每 4 KiB 页面需要独立权限。

传统的逐页 PTE 设计需要 16 个表项。

SMMPT 可以使用一个 MPTE 表达它们：

```bash
              One 64-bit MPTE
+--------------------------------------+
| V | L | N | Reserved                 |
+--------------------------------------+
| XWR[0] | XWR[1] | ... | XWR[15]      |
+--------------------------------------+

XWR[0]  -> Page 0
XWR[1]  -> Page 1
...
XWR[15] -> Page 15
```

总计：

```
16 * 3 = 48bits
```

48 bit 就能够描述 16 页的 X/W/R 权限。

再加上 Entry 控制位和保留位，刚好装入 64 bit。

这意味着它不需要牺牲 4 KiB 保护粒度，就可以显著压缩权限表规模。

## 5.7 完整手工案例：查询 `0xC0023128`

选 OP-TEE 的 `mmpt=0x1020000000080020`。`PPN=0x80020` 左移 12 位得到根表 PA `0x80020000`。用下面的 RV64 表达式算 SPA 索引。

```c
uint64_t pa = UINT64_C(0xC0023128);
unsigned pn2 = (pa >> 34) & 0x1ffu; /* 0x000 */
unsigned pn1 = (pa >> 25) & 0x1ffu; /* 0x060 */
unsigned pn0 = (pa >> 16) & 0x1ffu; /* 0x002 */
unsigned offset = pa & 0xffffu;     /* 0x3128 */
unsigned pi = offset >> 12;         /* 3 */
```

查表公式为 `mpte_pa = table_pa + index * 8`。分支条目先解出 `mpte[53:10]` 的子表 PPN，再左移 12 位。

| 级别 | 当前表 PA | 索引 | MPTE PA | 读回 MPTE | 下一步 |
| --- | --- | --- | --- | --- | --- |
| L2 | `0x80020000` | `0x000` | `0x80020000` | `0x20008401` | PPN `0x80021` → L1 表 `0x80021000` |
| L1 | `0x80021000` | `0x060` | `0x80021300` | `0x20008801` | PPN `0x80022` → L0 表 `0x80022000` |
| L0 | `0x80022000` | `0x002` | `0x80022010` | `0x60003` | 普通叶，`pi=3` |

在 L0，`0x60003` 的低位给出 `V=1,L=1,N=0`。组 3 的位移为 `8 + 3 * 3 = 17`，`(0x60003 >> 17) & 7` 得到 `011`，允许读写。相邻地址 `0xC0024128` 仍会查同一 MPTE，但改用组 4，当前值为 `000`。硬件采用最终选中组的 XWR，邻组若出现保留的 XWR 编码，也只影响选中它的访问。§6.9 的代码会打印这些表项地址并验证两种情况。 [MPT 规范查询规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

## 5.8 更高层级的 Leaf：为什么可以提前结束查询？

前面使用三级查表，但规范允许任意层级出现 Leaf。

这与 Sv39 的 Superpage 思想类似，但其覆盖方式需要单独理解。

| Leaf 所在层级 | 一个 XWR Tuple 覆盖 | 一个普通 Leaf MPTE 覆盖 |
| --------- | --------------- | ----------------- |
| Level 0   | 4 KiB           | 64 KiB            |
| Level 1   | 2 MiB           | 32 MiB            |
| Level 2   | 1 GiB           | 16 GiB            |

为什么 Level 1 的一组 XWR 能覆盖 2 MiB？

因为：

```
Level 1 Entry
    |
    +-- XWR[0]  -> first  2 MiB
    +-- XWR[1]  -> second 2 MiB
    ...
    +-- XWR[15] -> last   2 MiB
```

16 组权限总计：
```bash
16 * 2 MiB = 32 MiB
```

对于 Level 2，同理：
```bash
16 * 1 GiB = 16 GiB
```

在实际 Firmware 中，如果一整段连续内存使用相同权限，就没有必要总是构建 Level 0 表。

例如某个 Domain 有一段起点按 1 GiB 对齐的连续 RW 区间，可以在 Level 2 的一个普通叶中设置对应的 XWR 组。

这样不仅节省 MPT 内存，还减少查表层数。

不过，更大粒度的 Leaf 也限制了后续修改权限时的灵活性。只要其中一个 4 KiB 页面需要特殊权限，可能就需要拆分为下一级表。

## 5.9 NAPOT MPTE 究竟解决什么问题？

现在假设我们有连续的 2 MiB 物理内存，全部是 Read + Write。

即使使用一个高层 Leaf 可以表示大范围权限，某些情况下，为了保持较细粒度管理，Firmware 仍然需要使用底层表。

如果连续许多底层 MPTE 都具有相同的权限，硬件是否可以把这些权限缓存为一个更大的区域？

SMMPT 的 NAPOT MPTE 就是面向这个优化设计的。

NAPOT = Naturally Aligned Power-of-Two。

在 RV64 Smmpt43 中，NAPOT Leaf 主要包含：

```
V = 1
L = 1
N = 1
XWR = one common permission
G = range encoding
```

与普通 Leaf 的区别：

- 普通 Leaf 有 16 组 XWR。
- NAPOT Leaf 只有一组公共 XWR。
- NAPOT 使用 G 来描述一组连续 MPTE 构成的范围。

对于当前 Smmpt43 规范，定义的 G 值为 4，对应 `2 ^ (G + 1) = 32` 个连续 MPTE 构成的 NAPOT 范围。

按 L0 和 L1 分别算，32 个 L0 MPTE × 64 KiB = 2 MiB，32 个 L1 MPTE × 32 MiB = 1 GiB。每项都需要适当对齐，并写入组内一致的编码。普通 L1 叶也可用一个 tuple 表示 2 MiB。选择 L0 NAPOT 时仍需要 32 个 L0 MPTE，收益主要来自硬件可能合并的权限缓存。RV64 NAPOT 叶使用 `XWR[10:8]`、`G[15:12]`，位 11 和其他保留位按格式写零。例如 RW 组的每个 MPTE 写 `(4 << 12) | (3 << 8) | 7 = 0x4307`。 [MPT 规范 NAPOT 格式](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

需要特别注意，NAPOT 并不是简单地只将其中一个 MPTE 设置成 N=1 就能完成映射。连续 MPTE 组必须满足规范的编码与一致性要求。

## 5.10 MPT 的内存开销究竟有多大？

我们做一个工程上的估算。

假设需要覆盖 16 GiB 物理内存，并且希望每个 4 KiB Page 都能独立设置权限。

一个底层 Leaf MPTE 管理 64 KiB。

因此 Leaf MPTE 数量为：

```bash
16 GiB / 64 KiB = 262144
```

每个 MPTE 占 8 Byte：
```bash
262144 * 8 B = 2 MiB
```

如果是一个完整、连续、对齐的 16 GiB Smmpt43 地址范围，采用最深三级表，还需要：

- 512 个 Level 0 Table，共 2 MiB。
- 1 个 Level 1 Table，4 KiB。
- 1 个 Root Table，4 KiB。

因此总计：
```bash
2 MiB + 8 KiB
```

这说明 SMMPT 可以使用相对少的内存来实现细粒度物理内存保护。

实际开销还会受到稀疏映射、跨 Root Entry、Memory Allocator 粒度以及是否使用高层 Leaf 的影响。

另一方面，内存开销低不代表访问延迟低。最深的三级 MPT Walk 仍然可能带来额外的内存读取，因此硬件实现通常需要考虑权限缓存和 Page Walk Cache。

这些性能机制会在 Chapter 08/09 中进一步展开。

## 5.11 C 实战：为两个域构造静态 MPT

下面的构建器用宿主机数组模拟一小块固件表内存。每个 `page[i]` 有 512 个条目，在模拟物理地址上占一张 4 KiB 表。把页表当作数组操作之前，先确认它来自该域自己的表页池。Linux 和 OP-TEE 分别拥有一个池，表页地址只用于课堂计算。§6.9 的 walker 会通过读取回调使用同一套布局。

```c
/* file: mpt43_build.h */
#ifndef MPT43_BUILD_H
#define MPT43_BUILD_H

#include "mmpt_format.h"
#include <stddef.h>
#include <string.h>

#define MPT_PAGE_SIZE 4096
#define MPT_ENTRIES   512
#define MPT_POOL_SIZE  4

#define MPTE_V UINT64_C(1)
#define MPTE_L UINT64_C(2)
#define MPTE_N UINT64_C(4)

#define MPTE_NONLEAF_MASK (MPTE_V | (MMPT_PPN_MASK << 10))
#define MPTE_LEAF_MASK    (MPTE_V | MPTE_L | (UINT64_C(0xffffffffffff) << 8))
#define MPTE_NAPOT_MASK   (MPTE_V | MPTE_L | MPTE_N | (UINT64_C(7) << 8) | \
                           (UINT64_C(15) << 12))

enum mpt_perm { MPT_R = 1, MPT_W = 2, MPT_X = 4 };

struct mpt_image {
    uint64_t base;
    unsigned used; /* page[0] is the root */
    _Alignas(MPT_PAGE_SIZE) uint64_t page[MPT_POOL_SIZE][MPT_ENTRIES];
};

_Static_assert(sizeof(((struct mpt_image *)0)->page[0]) == MPT_PAGE_SIZE,
               "one table occupies one page");

static inline unsigned mpt43_pn(uint64_t spa, unsigned level)
{
    return (spa >> (16 + 9 * level)) & 0x1ffu;
}

static inline unsigned mpt43_pi(uint64_t spa, unsigned level)
{
    return (spa >> (12 + 9 * level)) & 0xfu;
}

static inline bool mpt_xwr_valid(unsigned xwr)
{
    return xwr <= 7 && (!(xwr & MPT_W) || (xwr & MPT_R));
}

static inline uint64_t mpt_branch(uint64_t child_pa)
{
    return MPTE_V | ((child_pa >> 12) << 10);
}

static inline uint64_t mpt_child_pa(uint64_t branch)
{
    return ((branch >> 10) & MMPT_PPN_MASK) << 12;
}

static inline bool mpt_image_init(struct mpt_image *image, uint64_t base)
{
    if (base % MPT_PAGE_SIZE ||
        base > (UINT64_C(1) << 56) - MPT_POOL_SIZE * MPT_PAGE_SIZE)
        return false;

    image->base = base;
    image->used = 1;
    memset(image->page[0], 0, sizeof(image->page[0]));
    return true;
}

static inline uint64_t *mpt_table(struct mpt_image *image, uint64_t pa)
{
    if (pa < image->base || pa % MPT_PAGE_SIZE)
        return NULL;
    uint64_t index = (pa - image->base) / MPT_PAGE_SIZE;
    return index < image->used ? image->page[index] : NULL;
}

static inline bool mpt43_set_4k(struct mpt_image *image, uint64_t spa,
                                unsigned xwr)
{
    if ((spa >> 43) || spa % MPT_PAGE_SIZE || !mpt_xwr_valid(xwr))
        return false;

    uint64_t table_pa = image->base;
    for (unsigned level = 2; level > 0; --level) {
        uint64_t *table = mpt_table(image, table_pa);
        if (!table)
            return false;
        uint64_t *entry = &table[mpt43_pn(spa, level)];
        if (!(*entry & MPTE_V)) {
            if (image->used == MPT_POOL_SIZE)
                return false;
            unsigned child = image->used++;
            memset(image->page[child], 0, sizeof(image->page[child]));
            *entry = mpt_branch(image->base + child * MPT_PAGE_SIZE);
        }
        if (*entry & ~MPTE_NONLEAF_MASK)
            return false; /* course builder only expands empty branches */
        table_pa = mpt_child_pa(*entry);
    }

    uint64_t *table = mpt_table(image, table_pa);
    if (!table)
        return false;
    uint64_t *entry = &table[mpt43_pn(spa, 0)];
    uint64_t leaf = (*entry & MPTE_V) ? *entry : MPTE_V | MPTE_L;
    if (!(leaf & MPTE_L) || (leaf & ~MPTE_LEAF_MASK))
        return false;

    unsigned shift = 8 + 3 * mpt43_pi(spa, 0);
    leaf &= ~(UINT64_C(7) << shift);
    *entry = leaf | ((uint64_t)xwr << shift);
    return true;
}

#endif
```

读代码时依次跟踪三件事。

1. `mpt43_pn()` 选择每张表中的 MPTE。`mpt43_pi()` 选择叶中哪组 XWR。两者都从同一个 SPA 取位，但参与不同层次的寻址。
2. 空分支先取一个全零子表，再写父条目。`mpt_branch()` 使用子表的**模拟物理地址**，宿主机数组指针只供 C 访问。这一区分能避免移植时将固件虚拟地址或指针直接写进 PPN。
3. 对页 `0xC0023000`，`pi=3`，写入权限组 3 时移动 `8 + 3 × 3 = 17` 位。传 `xwr=3` 得到 `0x60003`，传 `xwr=0` 得到有效但拒绝访问的 `0x3`。同一个叶条目的其他组保留原样。输入两个相邻页就可以检验是否误清了相邻权限。

这段代码用来构建**尚未发布**的静态表。失败时由调用者丢弃该镜像，前面已经分配的分支不会进入活动 `mmpt`。固件实际使用时，把池换成受保护的表页分配器，确保写入适合 `mstatus.MBE` 的表项字节序。运行时改表另需自然对齐的完整宽度访问、并发与发布协议，以及适用的本地和远端同步。

### 5.11.1 对照 OpenSBI RFC 如何做完整的区域构建

从 Smsd RFC v7 的 `mpt_state_finalize()` 开始。它先分配根表，再把 `sbi_domain` 的区域权限转换为 MPT XWR。接下来进入 `smmpt43_map_range()`，逐个跟踪 `rv64_best_level()`、`rv64_walk_alloc()` 和 `rv64_split_leaf()`。该补丁为根域建立默认映射，再覆盖域区域和固件拒绝窗口。本篇静态示例以空表起步，仅填授予的页或显式拒绝项。移植评审要核对目标域的缺省权限以及重叠区域优先级，不能直接套用 RFC 默认策略。 [OpenSBI Smsd RFC v7 区域构建](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

例如，若要将某个 Level 1 普通叶拆成 Level 0 表，先为每个子 MPTE 从原父叶选出权限。Level 1 的 XWR 组覆盖 2 MiB，每个 Level 0 MPTE 覆盖 64 KiB，因此一个父权限组对应 `2 MiB / 64 KiB = 32` 个子 MPTE。子项 `child_index >> 5` 选父权限组，子项自己的 16 个 4 KiB 组先继承同一权限。等整个子表建好后，才将父叶替换成分支并按发布协议同步。在下一章的宿主机练习中可把 Level 1 临时设成叶，比较地址不变时步数和 `pi` 如何变化。 [MPT 叶查询规则](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

## 5.12 必须理解的三个底层细节

### 第一：MPT Table Walk 自己也需要访问内存

MPT 位于物理内存中。

硬件读取 MPTE 时，必然需要进行隐式访存。

规范明确规定，MPT Walk 对 MPTE 的访问需要经过 PMA 和 PMP/Smepmp 检查，并按隐式 M-mode 访问处理；Endian 由 `mstatus.MBE` 控制。

因此，如果 MPT Root 正确，但 M-mode 无权读取其所在的 RAM，也会产生 Access Fault。

这和某个 Domain 的 XWR 权限不足不是同一种根因。

### 第二：`V=0` 与修改权限的同步规则不同

当 MPTE 的 `V=0` 时，其他字段是 Don't-care。

对于已经对某 Hart 可见的 `V:0→1` 写入，规范给出有界的最终可见性保证。若省略同步，紧接着的访问仍可能暂时 fault。需要同步完成后立即交接的固件应显式建立所需的可见性。

但这不表示任意修改 MPTE 都不需要 Fence。

例如：

```bash
RW -> No Access
Valid -> Invalid
Next-level Table Replacement
```

这些变化需要严肃考虑旧权限缓存的失效问题。

### 第三：MPT 不提供地址转换

一个 Page Table Entry 通常可以描述：

```
Virtual Page -> Physical Page
```

但是 MPT Leaf 描述的是：

```
Physical Page -> Access Permissions
```

所以不应该在 Leaf MPTE 中寻找类似普通 MMU PTE 的目标物理页号。

这也是阅读实际 MPT Manager 代码时，最需要避免的概念混淆。

## Chapter 05 — Staff Engineer 自测题

1. 地址拆分： 对物理地址 `0xC0023128`，独立计算 Smmpt43 三级 Index、Leaf Slot 和 MPTE 物理地址。解释为何 Range Offset 是 16 bit。
2. 权限压缩： 为什么 Smmpt43 采用 16 组 3-bit XWR，而不是传统的每个 MPTE 对应一个 4 KiB Page？从 Table Memory、Page Walk 和更新灵活性三个角度分析。
3. MPTE 解码： 一个 Level 0 MPTE 的值为 `0x60003`。请完整解码 V、L、N 和 16 个 XWR Tuple，并说明 `PA[15:12]=4` 时会发生什么。
4. Leaf Split： 一段 1 GiB Read-only Memory 当前由 Level 2 Leaf 表示。现在希望其中一个 4 KiB Page 变成 Read-write。设计完整的 MPT 拆分方案与安全更新流程。
5. 错误编码： 一个有效 Leaf MPTE 出现 `XWR=010`。硬件应如何处理？为什么规范不允许把它解释为 Write-only？
6. MPT 内存保护： 如果 Linux 通过自己的 MMU 映射了 MPT Table 所在的物理内存，并具有写权限，系统会有哪些风险？提出硬件和软件双重防护。
7. NAPOT： NAPOT MPTE 为什么有利于降低 Permission Cache 的压力？它和 High-level Leaf 的优势有什么不同？
8. 内存开销： 32 GiB DDR 中只有 128 MiB 需要按 4 KiB 粒度设置细分权限。应该如何利用高层 Leaf 与底层表降低内存开销？
9. Atomic Update： 对一个 RV64 Leaf MPTE 进行原子 64-bit 更新，是否自动保证其他 Hart 立刻看到新权限？为什么？
10. 设计审核： 一个 MPT Manager 允许多个线程同时修改同一 MPTE 的不同 XWR Tuple。设计一个避免 Lost Update、权限竞态和缓存不一致的方案。

本章掌握标准： 给定任意 Smmpt43 物理地址、MPT Root 和 MPTE 数据，能够手动完成 Table Walk、解码权限，并解释如何使用 C 代码构造对应的保护表。

# Chapter 06 — 一次内存访问如何经过 SMMPT 硬件检查？

核心主题：从 RV64 Load 指令一直追踪到 Memory Permission Check 和 Trap Handler。

前面两章已经分别解决了：

- Chapter 04：硬件如何选择当前 Domain 的 MPT。
- Chapter 05：硬件如何通过 MPT 找到物理页面的 X/W/R 权限。

现在我们要把它们串起来。

这一章是整个 Part II 最值得反复研究的部分，因为它会直接关系到后续 OpenSBI、OP-TEE 的实际适配与 Debug。

## 6.1 本章学习目标

完成本章，应当能够：

1. 从 RISC-V `ld` 指令开始，解释完整的内存访问路径。
2. 区分 Virtual Address、Physical Address 和 MPT Protection Lookup。
3. 理解 MMU、MPT、PMP/PMA 的协作。
4. 理解不同 Domain 为什么能对相同物理地址拥有不同权限。
5. 准确区分 Page Fault 和 Access Fault。
6. 从 M-mode trap 的 `mcause`、`mtval`、`mepc` 和故障时的域上下文定位问题。
7. 理解 MPT Cache 的作用及其安全风险。
8. 根据真实固件问题设计完整的 Debug 流程。

## 6.2 实际场景：同一条 load，两个域的权限结果

沿用 Part I 的物理内存分区。RDSM 私有区是 `[0x80000000, 0x80200000)`，OP-TEE 私有区是 `[0xC0000000, 0xC8000000)`，两域共享区是 `[0xC8000000, 0xC9000000)`。这里只在测试镜像中为 `0xC0023000` 准备占位数据。在每个受控 S-mode 测试上下文中，可用自己的 Sv39 页表把 VA 页 `0x40003000` 指向该 SPA 页。

```c
#include <stdint.h>

uint64_t read_test_word(void)
{
    const volatile uint64_t *word = (const volatile uint64_t *)0x40003128UL;
    return *word;
}
```

`volatile` 表达这里需要实际读取测试地址。观察指令和 trap 时使用 §6.11 的固定汇编探针，把 PC 对应到唯一一条 `ld`。

## 6.3 Step 1：CPU 执行 `ld` 指令

上述 C 代码可能产生类似汇编：

```bash
li    t0, 0x40003128
ld    t1, 0(t0)
```

逐条分析。

第一条：

```
li t0, 0x40003128
```

是一个伪指令，用于将目标地址加载到通用寄存器 `t0`。

第二条：

```
ld t1, 0(t0)
```

是一条 64-bit Load：

```
Effective VA = t0 + 0
             = 0x40003128
```

这条指令试图从该虚拟地址读取 8 Byte。

当前执行模式为：

```
Privilege = S-mode
Domain    = Linux
```

它不是 M-mode，因此当前 `mmpt` 保护上下文生效。

## 6.4 Step 2：MMU 完成虚拟地址转换

假设：

```
satp.MODE = Sv39
```

并且 Linux 的 Page Table 已经建立：

```
VA Page: 0x40003000
         |
         v
PA Page: 0xC0023000
```

Page Offset：

```
0x128
```

于是得到：

```
Final PA = 0xC0023128
```

MMU 的主要任务是：

1. 解析虚拟地址。
2. 查找对应 PTE。
3. 验证当前访问是否满足页表权限。
4. 计算访问使用的物理地址。

假设 PTE 有效并允许读取。

那么：

```
Sv39 Translation: PASS
```

但整个访存还没有获得最终许可。

### 为什么 Linux 不能靠修改页表绕过 SMMPT？

因为 Linux 控制的是：

```
VA -> PA
```

而它无法因此改变由可信 M-mode Firmware 配置的：

```
PA -> Domain-specific XWR Permission
```

即使 Linux 将一个 Secure DDR PA 映射进自己的 VA 空间，最终还需要通过 SMMPT 对该 PA 的访问类型检查。

这就是物理内存隔离机制最重要的意义。

## 6.5 Step 3：SMMPT 根据当前 Domain 查找权限

当前 Hart：

```
mmpt.MODE = Smmpt43

mmpt.SDID = 1

mmpt.PPN  = 0x80010
```

所以：

```
MPT Root PA = 0x80010000
```

根据 Chapter 05 的地址计算，查找：

```
PA = 0xC0023128

Root Index = 0
Level 1    = 96
Level 0    = 2
Leaf Slot  = 3
```

假设 Linux Domain 对这块 OP-TEE Private DDR 的权限配置为：

```
XWR[3] = 000
```

对应的非 NAPOT Leaf：

```
MPTE = 0x3
```

它的含义是：

```
V = 1
L = 1
N = 0

XWR[0..15] = 000
```

这里需要注意，`V=1` 并不意味着允许内存访问。

它只表示这个 MPTE 是有效表项。

最终是否允许读取，仍然由选中的 XWR 决定。

于是硬件得到：

```
Requested Operation: READ

Required Permission: R=1

MPT Permission:       R=0

Result:               DENY
```

Linux 的此次 Load 必须被拒绝。

## 6.6 Step 4：如果是 OP-TEE Domain，又会发生什么？

现在假设同一个 Hart 切换到了 OP-TEE Domain。

RDSM 配置：

```
mmpt.MODE = Smmpt43

mmpt.SDID = 2

mmpt.PPN  = 0x80020
```

也就是：

```
MPT Root PA = 0x80020000
```

注意，它与 Linux 使用的是不同的 Root MPT。

即使最终访问完全相同的物理地址：

```
PA = 0xC0023128
```

硬件仍然会查找 OP-TEE Domain 的 MPT。

假设该位置的 Leaf：

```
MPTE = 0x60003
```

即：

```
XWR[3] = 011
```

代表 Read + Write。

于是得到：

```
Requested Operation: READ

MPT Permission:       RW

Result:               ALLOW
```

这时 MPT 允许该访问。

当然，OP-TEE 自身仍然需要完成虚拟地址映射，并满足 PMP/PMA 等其他必要条件。

### 同一 SPA 的两个查询结果

| 参数 | Linux | OP-TEE |
| --- | --- | --- |
| 根表 PA | `0x80010000` | `0x80020000` |
| 目标 SPA | `0xC0023128` | `0xC0023128` |
| L0 MPTE 地址 | `0x80012010` | `0x80022010` |
| MPTE 和所选 XWR | `0x3`，`000` | `0x60003`，`011` |
| MPT 对 load 的判定 | 拒绝 | 允许 |

## 6.7 CPU 完整的 Memory Access Path

```text
ld → VA 0x40003128
      ├─ Sv39 查 PTE 时产生隐式物理读，必要时还有 A/D 写回
      │   └─ 该笔物理访问接受适用的 MPT、PMP、PMA 检查
      └─ 成功翻译后，数据访问使用 SPA 0xC0023128
          └─ 这笔物理访问也接受适用的 MPT、PMP、PMA 检查
```

每次执行 MPT 查询时，读取 MPTE 还会产生隐式 M-mode 访问。两种 walker 的区别在 §5.12 和 §6.13 中展开。图示表达访问之间的依赖，实际处理器可以并行或缓存部分检查。

## 6.8 MPT Permission Lookup 的规范算法

前面通过具体例子理解了查表过程，接下来再把它整理成一个算法。

对于 Smmpt43：

```
Input:
    Physical Address
    Access Type
    mmpt.MODE
    mmpt.PPN

Output:
    Allow or Access Fault
```

核心流程如下：

```bash
1. Check current effective privilege

2. Get Root MPT from mmpt.PPN

3. Extract physical address indexes

4. Read current-level MPTE

5. Validate MPTE:
       V
       Reserved Bits
       L / N combination

6. If non-leaf:
       Get next MPT PPN
       Continue walk

7. If leaf:
       Select XWR tuple

8. Check requested access type

9. Return Allow or Access Fault
```

其中有几个很重要的硬件细节。

### A. Non-leaf 不能无限向下查找

如果当前 MPTE：

```
V = 1
L = 0
```

硬件就需要进一步查询下一层。

但是如果已经到了 Level 0，还遇到 Non-leaf：

```
Level 0
   |
   v
Non-leaf MPTE
```

此时没有更低层的 MPT。

规范要求产生 Access Fault。

### B. Invalid MPTE 不能被随意解释

如果：

```
V = 0
```

就应当认为该 Entry 无效。

不能继续尝试解析它的 PPN 或 XWR。

如果有效 MPTE 含有不合法的 Reserved Bit 或编码，也需要产生相应的 Access Fault。

### C. 查表本身的物理访问也可能失败

例如：

```
MPT Root PA = 0x80010000
```

但该地址对隐式 M-mode Walk 不可访问。

此时即使最终 Leaf 权限正确，硬件也无法完成查表。

规范将 MPT 查表中的 PMP/PMA 违规同样定义为对原始访问类型的 Access Fault。

## 6.9 C 实战：带诊断的 Smmpt43 walker

硬件 walker 位于处理器或模拟器里。下面的 C 查询器输入已经解析好的 SPA 和所需权限，读回调对应一次 64-bit MPTE 读取并可返回失败。模型只查所给地址的权限，查询者负责选择根表、拆分跨页访问和提供正确的访问类型。它可以用来核对固件产生的表和实验 trace，不包含 TLB、并发、真实 PMP/PMA 或异常路由。

```c
/* file: mpt43_walk.c */
#include "mpt43_build.h"
#include <assert.h>
#include <inttypes.h>
#include <stdio.h>

enum walk_rc {
    WALK_OK, WALK_DENIED, WALK_BAD_INPUT, WALK_READ_FAILED, WALK_BAD_MPTE,
};

struct walk_step {
    unsigned level;
    uint64_t entry_pa;
    uint64_t raw;
    bool read_ok;
};

struct walk_trace {
    struct walk_step step[3];
    unsigned count;
    int tuple; /* -1 = no ordinary leaf tuple, including NAPOT */
    unsigned xwr;
};

typedef bool (*read_mpte_fn)(void *cookie, uint64_t pa, uint64_t *raw);

static enum walk_rc mpt43_walk(uint64_t root_pa, uint64_t spa, unsigned need,
                               read_mpte_fn read_mpte, void *cookie,
                               struct walk_trace *trace)
{
    *trace = (struct walk_trace){ .tuple = -1 };
    if ((spa >> 43) || (root_pa >> 56) || root_pa % MPT_PAGE_SIZE ||
        need == 0 || (need & ~7u))
        return WALK_BAD_INPUT;

    uint64_t table_pa = root_pa;
    for (int level = 2; level >= 0; --level) {
        struct walk_step *step = &trace->step[trace->count++];
        step->level = level;
        step->entry_pa = table_pa + 8u * mpt43_pn(spa, level);
        step->read_ok = read_mpte(cookie, step->entry_pa, &step->raw);
        if (!step->read_ok)
            return WALK_READ_FAILED;

        uint64_t raw = step->raw;
        if (!(raw & MPTE_V))
            return WALK_BAD_MPTE; /* Remaining fields are ignored for V=0. */

        if (!(raw & MPTE_L)) {
            if (level == 0 || (raw & ~MPTE_NONLEAF_MASK))
                return WALK_BAD_MPTE;
            table_pa = mpt_child_pa(raw);
            continue;
        }

        if (raw & MPTE_N) {
            unsigned g = (raw >> 12) & 0xfu;
            if ((raw & ~MPTE_NAPOT_MASK) || g != 4)
                return WALK_BAD_MPTE;
            trace->xwr = (raw >> 8) & 7u;
        } else {
            if (raw & ~MPTE_LEAF_MASK)
                return WALK_BAD_MPTE;
            trace->tuple = mpt43_pi(spa, level);
            trace->xwr = (raw >> (8 + 3 * trace->tuple)) & 7u;
        }
        if (!mpt_xwr_valid(trace->xwr))
            return WALK_BAD_MPTE;

        return (trace->xwr & need) == need ? WALK_OK : WALK_DENIED;
    }
    return WALK_BAD_MPTE;
}

struct reader {
    const struct mpt_image *image;
    bool fail_read;
    uint64_t fail_at;
};

static bool read_fixture(void *cookie, uint64_t entry_pa, uint64_t *raw)
{
    const struct reader *reader = cookie;
    const struct mpt_image *image = reader->image;
    if (entry_pa < image->base || entry_pa % 8 ||
        (reader->fail_read && entry_pa == reader->fail_at))
        return false;

    uint64_t offset = entry_pa - image->base;
    uint64_t page = offset / MPT_PAGE_SIZE;
    if (page >= image->used)
        return false;
    *raw = image->page[page][(offset % MPT_PAGE_SIZE) / 8];
    return true;
}

static void check(const char *label, struct reader *reader, uint64_t spa,
                  unsigned need, enum walk_rc expected, unsigned depth,
                  int tuple)
{
    static const char *const names[] = {
        "allow", "deny", "bad input", "MPTE read failed", "invalid MPTE",
    };
    struct walk_trace trace;
    enum walk_rc actual = mpt43_walk(reader->image->base, spa, need,
                                     read_fixture, reader, &trace);
    printf("%s: %s, depth=%u, tuple=%d, xwr=%u\n",
           label, names[actual], trace.count, trace.tuple, trace.xwr);
    for (unsigned i = 0; i < trace.count; ++i) {
        const struct walk_step *step = &trace.step[i];
        printf("  L%u MPTE_PA=%#" PRIx64 " raw=%#" PRIx64 " read=%s\n",
               step->level, step->entry_pa, step->raw,
               step->read_ok ? "ok" : "failed");
    }
    assert(actual == expected && trace.count == depth && trace.tuple == tuple);
}

int main(void)
{
    static struct mpt_image normal, tee;
    const uint64_t spa = UINT64_C(0xc0023128);
    const uint64_t data_page = spa & ~UINT64_C(0xfff);
    struct reader linux_reader = { .image = &normal };
    struct reader tee_reader = { .image = &tee };
    uint64_t csr;

    assert(mmpt_pack(MMPT_SMMPT43, 1, 2, 0x80010000, &csr));
    assert(csr == UINT64_C(0x1010000000080010));
    assert(mmpt_pack(MMPT_SMMPT43, 2, 2, 0x80020000, &csr));
    assert(csr == UINT64_C(0x1020000000080020));
    assert(mmpt_pack(MMPT_SMMPT43, 0, 0, 0x80010000, &csr));
    assert(!mmpt_pack(MMPT_SMMPT43, 1, 0, 0x80010000, &csr));
    assert(!mmpt_pack(MMPT_SMMPT64, 0, 0, 0x80011000, &csr));
    assert(!mmpt_pack(MMPT_BARE, 0, 0, 0x80010000, &csr));
    assert(!mmpt_pack(4, 0, 0, 0, &csr));
    assert(!mmpt_pack(MMPT_SMMPT43, 0, 0, UINT64_C(1) << 56, &csr));

    assert(mpt_image_init(&normal, 0x80010000));
    assert(mpt_image_init(&tee, 0x80020000));
    assert(mpt43_set_4k(&normal, data_page, 0));
    assert(mpt43_set_4k(&tee, data_page, MPT_R | MPT_W));
    assert(!mpt43_set_4k(&tee, data_page, MPT_W));
    assert(!mpt43_set_4k(&tee, spa, MPT_R));
    assert(normal.page[2][2] == 3 && tee.page[2][2] == 0x60003);

    check("Linux data load", &linux_reader, spa, MPT_R, WALK_DENIED, 3, 3);
    check("TEE data load", &tee_reader, spa, MPT_R, WALK_OK, 3, 3);
    check("TEE neighbor", &tee_reader, spa + 4096, MPT_R, WALK_DENIED, 3, 4);
    check("SPA out of range", &tee_reader, UINT64_C(1) << 43,
          MPT_R, WALK_BAD_INPUT, 0, -1);

    /* A bad tuple only affects an access that selects it. */
    tee.page[2][2] |= UINT64_C(2) << (8 + 3 * 4);
    check("unused reserved tuple", &tee_reader, spa, MPT_R, WALK_OK, 3, 3);
    check("selected reserved tuple", &tee_reader, spa + 4096,
          MPT_R, WALK_BAD_MPTE, 3, 4);
    assert(mpt43_set_4k(&tee, data_page + 4096, MPT_X));
    check("execute-only load", &tee_reader, spa + 4096,
          MPT_R, WALK_DENIED, 3, 4);
    check("execute-only fetch", &tee_reader, spa + 4096,
          MPT_X, WALK_OK, 3, 4);

    tee_reader.fail_read = true;
    tee_reader.fail_at = 0x80021300;
    check("L1 physical read failure", &tee_reader, spa,
          MPT_R, WALK_READ_FAILED, 2, -1);
    tee_reader.fail_read = false;

    tee.page[2][2] = mpt_branch(0x80023000);
    check("branch at L0", &tee_reader, spa, MPT_R, WALK_BAD_MPTE, 3, -1);
    tee.page[2][2] = UINT64_C(1) << 63; /* V=0: ignore remaining fields. */
    check("invalid L0", &tee_reader, spa, MPT_R, WALK_BAD_MPTE, 3, -1);

    /* Change the offline image to exercise the NAPOT decoder. */
    for (unsigned i = 0; i < 32; ++i)
        tee.page[2][i] = UINT64_C(0x4307); /* V/L/N=1, G=4, XWR=011 */
    check("NAPOT load", &tee_reader, spa, MPT_R, WALK_OK, 3, -1);
    for (unsigned i = 0; i < 32; ++i)
        tee.page[2][i] = UINT64_C(0x5307); /* G=5 is reserved. */
    check("reserved NAPOT G", &tee_reader, spa, MPT_R, WALK_BAD_MPTE, 3, -1);

    tee.page[1][0x60] = MPTE_V | MPTE_L | (UINT64_C(1) << 8);
    check("early L1 leaf", &tee_reader, spa, MPT_R, WALK_OK, 2, 0);
    check("next L1 tuple", &tee_reader, spa + 0x200000,
          MPT_R, WALK_DENIED, 2, 1);
    puts("Smmpt43 software checks passed");
    return 0;
}
```

`WALK_READ_FAILED` 表示读取 MPTE 失败，和成功取到 MPTE 但它无效或拒绝访问有区别。硬件通常将这些查表失败报告为**原始指令对应的 access fault**，因此这些软件诊断类别比异常号细。NAPOT 路径只解码本次取得的 MPTE，建表方仍负责整个 NAPOT 组的一致性。最后两组测试说明，一个普通叶的选组公式可以统一写作 `(spa >> (12 + 9 * level)) & 0xf`，即便查到 Level 1 就终止也是如此。 [MPT 规范查询步骤](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html)

### 6.9.1 对照 QEMU 的开源 walker

QEMU 实验补丁 v9 的 `target/riscv/riscv_smmpt.c` 里，从 `smmpt_check_access()` 跟到 `smmpt_lookup()`。先读 mode、取根 PPN，再读 `mpt_get_pn()`、`mpt_get_pi()` 和 `mpt_check_xwr()`。读取 MPTE 时，它以 `PRV_M` 检查 PMP，并根据模拟的 `mstatus.MBE` 选择字节序。与课堂的 `read_fixture()` 对照，这些正是该回调抽象掉的访问条件。 [QEMU Smsd v9，walker 与 MMU 补丁](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

切到补丁第 3/9 的 `target/riscv/tcg/cpu_helper.c`，查同一个入口在三处如何使用。最终数据或取指访问从 `riscv_cpu_tlb_fill()` 经过 `get_physical_address_mpt()`；页表读取传入 `pte_addr, MMU_DATA_LOAD, PRV_S`；硬件 A/D 写回对同一个 `pte_addr` 改用 `MMU_DATA_STORE`。然后跟踪 `TRANSLATE_MPT_FAIL` 如何进入 `is_physical_access_fault()`，理解为什么隐式读失败会以外层指令的访问类型报告，而不会变成普通的缺页。 [QEMU Smsd v9，MMU 接入](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

该补丁声明基于规范提交 `425006ea`，本篇使用之后的 `bd7d394`。代码阅读时以本篇基线核对边界，例如相邻组含保留 XWR 时，看 walker 验证的是当前选中组还是整个条目。

## 6.10 Page Fault 和 Access Fault 如何区分？

这是实际 Debug 时的重点。

假设 CPU 执行：

```bash
ld t1, 0(t0)
```

可能出现的异常：

| 问题                         | 可能异常                     | Cause |
| -------------------------- | ------------------------ | ----- |
| Sv39 PTE 权限不满足             | Load Page Fault          | 13    |
| SMMPT Read 权限不满足           | Load Access Fault        | 5     |
| PMP/PMA 拒绝 Load            | Load Access Fault        | 5     |
| MPT Walk 无法读取表项            | Load Access Fault        | 5     |
| Store 被 MPT 拒绝             | Store/AMO Access Fault   | 7     |
| Instruction Fetch 被 MPT 拒绝 | Instruction Access Fault | 1     |

这里的 Cause 值来自 RISC-V Privileged Architecture 的标准同步异常编码。

需要注意：同一个 Access Fault Cause 可能来自不同层面的物理访问保护。因此不能仅凭 `scause=5` 就断言根因一定是 SMMPT。

还要考虑一个重要情况：如果页表检查、MPT 检查或其他硬件条件存在多个故障，实际异常选择需要遵守适用的 RISC-V 架构规则，不能仅凭前面的逻辑流程图推断固定的流水线先后关系。

## 6.11 汇编实战：记录一条访问的 M-mode trap

SDAP 要求 Hart 的 MPT 访问违规报告到 M-mode 的 RDSM。调试这类违规时从 M-mode 的首次陷入点采集 `mcause/mepc/mtval`。普通页错误或其他访问故障可能依照委托策略进入 S-mode，此时再读 `scause/sepc/stval`。如果 Linux 看到 `scause=5`，先确认是直接收到，还是固件按平台策略重定向或报告，异常号 5 本身只表示 load access fault。 [SDAP 违规报告](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html) · [RISC-V 特权异常与委托](https://docs.riscv.org/reference/isa/priv/machine.html)

以下两个函数分别提供固定的 S-mode 测试指令与可信 M-mode 快照。使用保留给测试的占位页。S-mode 参数 `a0` 是 VA，M-mode `lab_capture_mtrap` 的参数 `a0` 是固件已验证的私有记录缓冲区。后者由支持 Smsd 的 Hart 上的既有 trap 入口在保存 GPR 后调用，在改动 CSR 或出现嵌套 trap 前执行。`t0` 是 RV64 ABI 的 caller-saved 寄存器。

```asm
# file: mpt_trap_rv64.S
    .text
    .balign 4
    .globl lab_s_load64
    .type lab_s_load64, @function
lab_s_load64:
    .option push
    .option norvc
    ld a0, 0(a0)
    .option pop
    ret
    .size lab_s_load64, . - lab_s_load64

    .balign 4
    .globl lab_capture_mtrap
    .type lab_capture_mtrap, @function
lab_capture_mtrap:
    csrr t0, mcause
    sd   t0, 0(a0)
    csrr t0, mepc
    sd   t0, 8(a0)
    csrr t0, mtval
    sd   t0, 16(a0)
    csrr t0, mstatus
    sd   t0, 24(a0)
    csrr t0, 0x382
    sd   t0, 32(a0)
    csrr t0, satp
    sd   t0, 40(a0)
    csrr t0, mhartid
    sd   t0, 48(a0)
    ret
    .size lab_capture_mtrap, . - lab_capture_mtrap
```

```c
/* file: mpt_trap_layout.h */
#ifndef MPT_TRAP_LAYOUT_H
#define MPT_TRAP_LAYOUT_H

#include <stddef.h>
#include <stdint.h>

struct mpt_trap_record {
    uint64_t cause;
    uint64_t epc;
    uint64_t tval;
    uint64_t status;
    uint64_t mmpt;
    uint64_t satp;
    uint64_t hartid;
};

_Static_assert(offsetof(struct mpt_trap_record, mmpt) == 32, "assembly ABI");
_Static_assert(offsetof(struct mpt_trap_record, hartid) == 48, "assembly ABI");
_Static_assert(sizeof(struct mpt_trap_record) == 56, "assembly ABI");

uint64_t lab_s_load64(uint64_t va);
void lab_capture_mtrap(struct mpt_trap_record *out);

#endif
```

`mepc` 应指向 `lab_s_load64` 的 `ld`。在常见的分页场景，访存地址类 `mtval` 若为非零，记录的是故障 VA 或相关访存部分的 VA。查 MPT 需要独立取得对应 SPA 或页表页物理地址。实际固件优先使用早期 trap frame 的 `mepc`、`mstatus`、cause 和 tval，在切域前采集 `mmpt`、`satp`。该汇编用来说明字段采样顺序和记录布局，异常处理、探针恢复及用户日志过滤由既有 RDSM 路径负责。若做受控恢复，应匹配测试指令地址、域和预期 cause 后跳到明确的恢复标签，避免对普通异常一律加 4。

### 6.11.1 对照 OpenSBI 与 OP-TEE 的异常入口

| 工程 | 入口与源码 | 阅读重点 |
| --- | --- | --- |
| OpenSBI | `firmware/fw_base.S` 的 trap 入口，`lib/sbi/sbi_trap.c` 的 `sbi_trap_handler()` | 查找 `struct sbi_trap_context`、`CAUSE_LOAD_ACCESS` 和 `sbi_trap_redirect()`。在默认转发或固件模拟前，平台的 RDSM 需要保留现场并按策略处理确认的 MPT 违规 |
| OP-TEE | `core/arch/riscv/kernel/thread_rv.S` → `core/arch/riscv/kernel/abort.c` 的 `abort_handler()` | 跟踪 OP-TEE 收到的 S-mode/TA 异常及其保存的地址。硬件先报告给 M-mode 的 MPT 违规应从固件日志取得 |
| QEMU v9 | `tests/tcg/riscv64/test-smsd-mmu.S` 和 `smmpt-common.S` | 分别定位改 PTE、改页表页权限及改数据页权限的测试，观察每组只改变哪一层 |

[OpenSBI trap 入口](https://github.com/riscv-software-src/opensbi/blob/master/firmware/fw_base.S) · [OpenSBI trap 分发](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_trap.c) · [OP-TEE RISC-V trap 汇编](https://github.com/OP-TEE/optee_os/blob/master/core/arch/riscv/kernel/thread_rv.S) · [QEMU v9 MMU 测试补丁](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

### 6.11.2 在支持 Smsd 的目标上做单变量验收

准备 Sv39 的 4 KiB 映射，把 VA 页 `0x40003000` 指向占位数据页 `0xC0023000`。对位于同一页的 `ld` 地址 `0x40003128`，Sv39 索引 `VPN[2:0]` 为 `1,0,3`。举例使用 S-mode 只读叶 PTE `0x30008C43`，即 `(0xC0023 << 10) | V | R | A`，并让代码、栈、三级页表本身可访问。测试之间采用适用的 fence，并保留正例以确认探针、映射及 trap 设施能工作。

| 测试 | 只改动的条件 | 预期 |
| --- | --- | --- |
| 正例 | 全部放行 | `ld` 返回写入的占位数据 |
| 虚拟页故障 | 清除叶 PTE 的 V | Load page fault，cause 13，接收侧按委托策略 |
| 目标页被拒绝 | 目标 SPA 的 MPT XWR 置零，PTE、PMP 继续放行 | M-mode load access fault，cause 5 |
| 隐式读取被拒绝 | 恢复目标页授权，撤销一张有效的地址转换页表的 MPT R | M-mode load access fault，cause 5。失败对象是 walker 读的页表页 |
| PMP 对照 | 恢复 MPT，PMP 拒绝同一个目标 PA | 同样可见 load access fault 5，归因靠受控配置和 trace |

每次采查表前先确认实际执行的 Hart 及活动域。需要测 A/D 写回时，额外确认平台实现硬件 A/D 更新，再对照“页表可读但不可写”与“页表 RW”两组。若实现配置为 A/D 缺位触发 page fault，应以该路径的异常行为为准。 [RISC-V 页表 A/D 行为](https://docs.riscv.org/reference/isa/priv/supervisor.html)

## 6.12 真实项目中如何定位一次 SMMPT Access Fault？

我推荐采用下面的分层排查方法。

推荐的故障定位顺序

1. 确认故障指令及有效特权模式

   获取 EPC、Cause、原始访问类型、Hart ID，以及 `MPRV` 等状态。
2. 验证虚拟地址转换

   检查 `satp`、Page Table、PTE 权限及最终 PA，不能把 VA 直接当 PA 查 MPT。
3. 获取故障时的 Domain Context

   确认当时的 `mmpt.MODE`、`SDID`、`PPN`，而不是读取切换后的配置。
4. 手动执行 MPT Walk

   用 PA 计算 Index，依次读取 Level 2、Level 1、Level 0 MPTE，找到 Leaf 和 XWR。
5. 检查 MPT Walk 本身是否受阻

   检查 Root/中间表地址、PMP、PMA 和相关内存是否可读。
6. 排除权限缓存不一致

   确认最近是否修改 MPTE、重新使用 SDID、改变 MPT Root，以及是否进行了正确同步。
7. 形成可复现结论

   用相同 PA、不同 Domain 或不同 XWR 配置构建最小测试，验证是隔离策略还是实现错误。

值得注意的是，普通 Linux S-mode 不能直接读取 M-mode 的 `mmpt` CSR。

因此，一个真实的 SMMPT 平台应当设计安全的诊断接口，例如由可信 M-mode Firmware 在异常现场记录相关 CSR，并在符合安全策略的条件下输出经过过滤的诊断信息。

否则，在 Linux 中看到 `Load Access Fault`，却无法获得故障发生时的 MPT Context，Debug 会非常困难。

## 6.13 Implicit Memory Access 为什么也会涉及 MPT？

这个问题在 Firmware 和 Hypervisor 领域尤其重要。

我们日常讨论内存访问时，常常只想到：

```bash
ld
sd
lw
sw
```

但 CPU 还会为了完成其他操作而执行隐式内存访问。

例如：

- 地址转换所需的页表读取。
- 某些页表状态更新。
- VS-stage / G-stage Page Table Walk。
- MPT 自身的隐式查表。

规范规定，MPT 对有效特权低于 M-mode 的显式和隐式内存访问提供访问类型权限检查。

特别是 VS-stage / G-stage 的页表访问，MPT 按对应隐式 Load/Store 的权限进行检查，但异常类型仍然归属于触发该过程的原始 Instruction Fetch、Load 或 Store/AMO。

### 举例：G-stage Page Table Walk 失败

假设 Host Hypervisor 发起一次 Guest 内存访问。

CPU 需要读取 G-stage Page Table。

但对应的物理内存页面被 MPT 配置为不可读取。

那么可能出现：

```
Guest Memory Access
       |
       v
G-stage Page Table Walk
       |
       v
Implicit Memory Load
       |
       v
MPT Permission Check
       |
       v
DENY
```

这个故障并不是普通 Guest Page Table 中缺少映射那么简单。

它可能来自当前 Supervisor Domain 对 Page Table Memory 的访问权限不足。

这说明：

MPT 不仅要保护业务 Data Memory，还必须正确覆盖执行环境依赖的数据结构。

因此，在设计 Domain Memory Layout 时，需要考虑：

```
Kernel Code
Kernel Data
Page Tables
Stacks
Shared Memory
MMIO
```

而不能只配置代码段和普通数据段。

## 6.14 `MXR` 能不能绕过 MPT？

假设有一个页面：

```
MMU PTE:
    X = 1
    R = 0
```

在 RISC-V 中，`MXR` 机制允许特定情况下将可执行页面作为可读页面处理。

那么，如果 MPT 也配置：

```
XWR = 100
```

即 Execute-only。

Linux 能否通过启用 MXR 来读取这个物理页面？

不能。

MPT 权限的解释不受 MXR 影响，规范也明确排除了通过 HLVX 改变或覆盖 MPT 权限解释的可能性。

可以这样理解：

```
MMU:
    MXR may relax its own read check

MPT:
    Read permission is still required
```

因此：

```
PTE permits read via MXR
          |
          v
MPT R = 0
          |
          v
Access Fault
```

这是非常重要的安全设计原则：

更低信任等级的软件不能利用自己的虚拟内存配置去扩大物理内存保护权限。

## 6.15 MPT Cache 在真实硬件中可能如何实现？

如果每次 Load 都必须先访问三级 MPT，然后再完成真正的 DDR 访问，性能显然无法接受。

因此实际微架构可以采用缓存机制。

概念上可能存在：

```
                  CPU Core
                     |
             Virtual Memory
                     |
              TLB / PTW Cache
                     |
           Physical Address
                     |
           MPT Permission Cache
                     |
                L1 / L2 Cache
                     |
                  Memory
```

注意，这只是概念模型。

规范要求的是观察到正确的权限行为，并没有强制规定必须采用一个单独、物理存在的 MPT Cache。

某些实现可能会将权限结果与地址转换缓存关联，某些则可能使用独立的 Permission Cache。

但无论如何实现，都存在一个关键问题：

如果 MPT Memory 已经发生变化，旧的权限缓存如何失效？

例如：

```
Time T0:
    MPT Permission = RW

Time T1:
    RDSM changes MPT to NO ACCESS

Time T2:
    CPU has stale RW permission cache
```

如果没有正确完成缓存同步，CPU 可能继续使用过期的 RW 权限。

这会直接破坏 Domain Isolation。

因此不能认为：

```
*mpte = new_permission;
```

就代表安全策略已经完成全系统生效。

### 为什么只执行 `SFENCE.VMA` 不够？

`SFENCE.VMA` 主要用于处理 S-stage Virtual Memory Translation 相关的状态。

MPT 有自己的物理内存保护表与权限缓存同步要求。

规范为此定义了 `MFENCE.PA`、`MINVAL.PA`，并扩展了相关内存管理 Fence 的 Domain 语义。

例如，在 M-mode 中：

```
mfence.pa x0, x0
```

表示对所有 Supervisor Domain 地址空间执行全局范围的 MPT 同步。

而通过非零的物理地址或 SDID 操作数，可以指定更细的作用范围；具体实现允许保守地采用更大范围的同步。

这里的指令名称与语义来自规范，真实编译和运行需要工具链及处理器支持相应扩展。

另外，`MFENCE.PA` 的保证是针对执行它的 Hart；多 Hart 系统仍然需要处理远端 Hart 的同步和并发运行窗口。

这个问题将在 Chapter 08 中作为独立的高级专题展开。

## 6.16 从安全角度理解 SMMPT 的根本价值

现在回到最初的例子：

Linux 尝试读取 OP-TEE 的私有物理内存。

如果只使用 Linux Page Table：

```
Linux Kernel
    |
    +-- Controls Page Table
    |
    +-- Maps Secure PA
    |
    +-- Potentially accesses Secure Memory
```

如果引入由 M-mode 可信管理的 SMMPT：

```
Linux Kernel
    |
    +-- Controls its own Page Table
    |
    +-- Maps Secure PA
    |
    v
SMMPT Hardware Check
    |
    +-- Select Linux Domain MPT
    |
    +-- Check Secure PA
    |
    +-- XWR = 000
    |
    v
Access Fault
```

这相当于在传统 S-mode 软件自主管理的虚拟地址空间之外，建立了一道由更高信任等级控制的物理访问边界。

但是，要把它变成完整的 TEE 隔离架构，还必须满足以下条件：

- M-mode Security Manager 自身可信。
- Linux 不能修改 MPT。
- Domain Switching 正确管理全部敏感状态。
- MPT 更新具备正确的缓存同步。
- DMA 不能绕过保护。
- 设备和中断资源不能破坏 Domain 隔离。

也就是说，SMMPT 提供了重要的硬件隔离原语，但它本身并不等价于一套完整的 Secure World 实现。

## Chapter 06 — Staff Engineer 自测题

这一章的测试会更加接近真实芯片 Bring-up 和 Firmware Debug。

1. 完整访存分析： Linux 使用 Sv39，将 VA `0x40003128` 映射到 PA `0xC0023128`，对应 PTE 具有 Read 权限，但 MPT 配置为 `XWR=000`。请从 `ld` 指令开始完整解释权限检查与异常处理过程。
2. 异常根因区分： RDSM 捕获 `mcause=5`。请设计一套调试流程，分别定位 MPT Permission Fault、PMP Fault、PMA Fault 和 MPT Walk 失败。
3. Domain 隔离验证： 相同 PA 在 Linux Domain 中不可读、在 OP-TEE Domain 中可读。请设计最小化测试证明这一点，并说明如何确认测试没有被虚拟地址映射问题干扰。
4. 隐式访存： 如果一个 Domain 的 MPT 拒绝访问它自身的 Page Table Memory，会发生什么？请讨论 S-stage 和虚拟化地址转换相关的场景。
5. MXR 安全性： Linux 将 `MXR=1`，并映射了一个 Execute-only 页面，但 MPT 同样配置为 Execute-only。Linux 是否可以读取该页面？说明 MMU 和 MPT 的权限检查如何共同决定结果。
6. MPT Cache： RDSM 把某个页面权限从 RW 修改为 No Access，但没有执行任何 MPT 同步操作。请描述可能出现的安全漏洞及修复方案。
7. 多 Hart： Hart 0 修改了一个 MPT Entry，Hart 1 仍然运行在对应 Domain 并访问该内存。如何保证最终权限不会被旧缓存绕过？讨论 IPI、同步、执行窗口和远端 Hart 状态。
8. MPRV： 某段 M-mode Firmware 设置 `MPRV=1`，让 Load 使用 S-mode 有效权限。如果这次 Load 被 MPT 拒绝，异常应该如何被处理？应检查哪些 CSR？
9. DMA 绕过： CPU 访问 OP-TEE Private DDR 被 MPT 拒绝，但一个归 Linux 控制的 DMA Engine 可以读到相同地址。为什么 CPU MPT 无法自动解决这一问题？系统架构必须补充什么？
10. 完整安全审计： 某 SoC 已实现 Linux/OP-TEE 双 Supervisor Domain，并声称通过 SMMPT 实现安全隔离。请设计一份架构审查清单，覆盖 MPT 保护、Domain Switching、异常、缓存、多 Hart、DMA 和 Device Access。

本章掌握标准： 面对一次 SMMPT 相关的访存失败，能够从原始 RISC-V 指令、地址转换、MPT Root、MPTE、权限判断一直定位到 Trap Handler，并提出可验证的修复方案。

# Part II 前三个章节的知识整合

到这里，Chapter 04–06 已经形成完整的硬件访问权限判断链路。

| Chapter | 核心问题           | 必须掌握的能力                         |
| ------- | -------------- | ------------------------------- |
| 04      | 当前属于哪个 Domain？ | 配置与解读 `mmpt` / `msdcfg`，理解 SDID |
| 05      | 权限记录在哪里？       | 构建、解码、遍历 MPT / MPTE             |
| 06      | 一次访问如何被允许或拒绝？  | 分析 VA→PA→MPT→Fault 的完整路径        |

接下来建议使用下面的交互式练习，把三个章节串联起来。

## 综合实验：编译并执行前三章的代码

从仓库根目录运行。脚本按代码块首行的文件名提取示例。宿主机可以执行 C 编码器、建表器和带 trace 的 walker。RISC-V 工具链用于验证两段汇编、记录布局和固件侧探测函数的编译结果。若设置了 `OPENSBI_SRC`，脚本也会用该源码树的头文件编译 OpenSBI 接入示例。

```sh
lab_dir=$(mktemp -d)
python3 - "$lab_dir" <<'PYTHON'
from pathlib import Path
import re
import sys

lesson = Path("riscv_tee_arch/smmpt/2_smmpt_core_hardware_mechnism.md")
for block in re.findall(r"```(?:c|asm)\n(.*?)\n```", lesson.read_text(), re.S):
    name = re.match(r"(?:/\*|#) file: ([\w.]+)", block)
    if name:
        (Path(sys.argv[1]) / name[1]).write_text(block + "\n")
PYTHON

cc -std=c11 -Wall -Wextra -Werror -O2 "$lab_dir/mpt43_walk.c" -o "$lab_dir/mpt43_walk"
"$lab_dir/mpt43_walk"

riscv64-unknown-elf-gcc -march=rv64imac_zicsr -mabi=lp64 -O2 -ffreestanding \
    -Wall -Wextra -Werror -c "$lab_dir/mmpt_probe.c" -o "$lab_dir/mmpt_probe.o"
riscv64-unknown-elf-gcc -march=rv64imac_zicsr -mabi=lp64 -c \
    "$lab_dir/mmpt_rv64.S" -o "$lab_dir/mmpt_rv64.o"
riscv64-unknown-elf-gcc -march=rv64imac_zicsr -mabi=lp64 -c \
    "$lab_dir/mpt_trap_rv64.S" -o "$lab_dir/mpt_trap_rv64.o"
riscv64-unknown-elf-gcc -march=rv64imac_zicsr -mabi=lp64 -std=c11 -ffreestanding \
    -Wall -Wextra -Werror -x c -c "$lab_dir/mpt_trap_layout.h" -o "$lab_dir/mpt_trap_layout.o"
if [ -n "${OPENSBI_SRC:-}" ]; then
    riscv64-unknown-elf-gcc -march=rv64imac_zicsr -mabi=lp64 -std=gnu11 -O2 \
        -ffreestanding -Wall -Wextra -Werror -I"$OPENSBI_SRC/include" \
        -c "$lab_dir/opensbi_smsd_preflight.c" -o "$lab_dir/opensbi_smsd_preflight.o"
fi
riscv64-unknown-elf-objdump -dr "$lab_dir/mmpt_rv64.o" "$lab_dir/mpt_trap_rv64.o"
```

首先核对 `Linux data load: deny`、`TEE data load: allow`、`TEE neighbor: deny` 和最后的 `Smmpt43 software checks passed`。然后在反汇编中找到 `0x382`、`0x32000073` 和探针的 `ld`。有些 binutils 会把尚未识别的 fence 显示为原始指令字，所以也要看十六进制输出。

若要复现 QEMU 的硬件模型路径，先核对实际二进制的版本和补丁。QEMU v9 实验系列使用 `-cpu rv64,x-smsd=true`，其中 `smsd-sdidlen=0` 可用于单标签对照，完整补丁还有 G-stage 权限异常传播的前置系列。可以从其 TCG 的 `test-smsd-csr.S`、`test-smmpt.S`、`test-smsd-mmu.S` 入手。在未加入 Smsd 的 QEMU 上，可以用仓库 [Lab 06](../../labs/lab06-sv39-page-tables-tlb/README.md) 和 [Lab 07](../../labs/lab07-pmp-isolation-access-fault/README.md) 先验证 Sv39 和 PMP 基线。 [QEMU Smsd v9 补丁与依赖](https://lore-kernel.gnuweeb.org/qemu-devel/c8c30db95743518056af570e386d92f644b2f050.1797007500.git.zhiwei_liu%40linux.alibaba.com/T/)

## 接下来最值得深入的内容

Chapter 07 将把 MMU、PMP、MPT、PMA 以及虚拟化场景下的 G-stage 组合起来，研究它们的权限边界、异常来源和相互作用。

Chapter 08 则会进入真正影响安全正确性的高级主题：

MPT 更新、`MFENCE.PA`、`MINVAL.PA`、多 Hart Shootdown，以及 Domain Switching 中的权限缓存一致性。

前面三个章节让我们理解了“一个访问为什么被允许或拒绝”。后面两个章节会进一步回答：

当系统正在修改访问权限、切换 Domain，并且多个 Hart 同时运行时，怎样保证不存在任何可以绕过隔离策略的时间窗口？

这才是将 SMMPT 真正集成到 OP-TEE 时，需要重点掌握的工程问题。
