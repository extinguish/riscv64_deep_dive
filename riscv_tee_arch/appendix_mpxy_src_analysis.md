# OpenSBI MPXY 源码深度解析
## 从 RV64 Trap Assembly、Per-Hart Context、Shared Memory、PMP 到 RPMI Mailbox Driver 和 Inter-Domain Bridge

这一次我们不再停留在 MPXY 的规范层面，而是把 **OpenSBI MPXY 当成一个完整的 Firmware Subsystem** 来研究。

我认为，要真正看懂 OpenSBI 的 MPXY 实现，不能直接从 `sbi_mpxy.c` 开始阅读。因为这个文件大量依赖 OpenSBI 的其他基础设施：

- Hart Runtime、`mscratch`、Machine Stack 和 Trap Context。
- Domain State Framework 和 Domain Context Switch。
- PMP/Smepmp Hart Protection Framework。
- FDT Driver Framework 和 Mailbox Framework。
- RPMI Shared Memory Queue、Atomic Operation 和 Memory Barrier。

如果这些基础设施之间的关联没有建立起来，那么即使理解了 `sbi_mpxy_send_message()` 中的每一行代码，也很难理解整个系统实际上是如何运行的。

本篇教程将采用**自底向上（Bottom-up）**的方式，最终再把所有模块串联成一条完整的执行路径。

---

# 0. 源码版本与学习大纲

## 0.1 本次分析的 OpenSBI 版本

为了避免 OpenSBI `master` 分支持续变化，造成源码与讲解不一致，我实际查询了 GitHub 上的 OpenSBI master HEAD，并以以下 Commit 为分析基线：

| 项目 | 信息 |
|---|---|
| Repository | `riscv-software-src/opensbi` |
| Branch | `master` |
| Commit | `426a7e2c9ae28c8a53e414888ba83b35d676bc8a` |
| Commit 时间 | 2026-12-16 15:47:28 UTC |
| 分析日期 | 2026-12-17 |
| 主要架构 | RV64 |
| Platform | Generic Platform |
| Transport | RPMI Shared Memory Mailbox |

源码基线：[OpenSBI master Commit 426a7e2c9a](https://github.com/riscv-software-src/opensbi/commit/426a7e2c9ae28c8a53e414888ba83b35d676bc8a)

你可以在本地切换到相同版本：

```bash
git clone https://github.com/riscv-software-src/opensbi.git

cd opensbi

git checkout 426a7e2c9ae28c8a53e414888ba83b35d676bc8a
```

需要特别说明：与我们上一次讨论 MPXY 时相比，当前 master 已经包含了一个非常值得关注的新组件：

```text
lib/utils/mpxy/fdt_mpxy_rpmi_bridge.c
lib/utils/mpxy/fdt_mpxy_rpmi_bridge_mm.c
docs/domain_bridge.md
```

也就是说，现在 OpenSBI 不仅具备：

```text
Supervisor --> OpenSBI --> External Management Processor
```

还已经具备了基于 MPXY 的 Inter-Domain Bridge 基础实现：

```text
Supervisor Domain A
        |
        v
OpenSBI MPXY Bridge
        |
        v
Supervisor Domain B
```

后面会专门深入分析这一部分。对于你的 OP-TEE、SMMPT、RSS 和 Secure Domain 集成工作，这部分尤其值得关注。

本篇基于实际源码进行静态分析，尚未在 QEMU 或真实 SoC 上执行这些调用链。涉及具体编译器生成指令的地方，会区分真实汇编源码与等价的示意汇编。

## 0.2 完整学习大纲

| Chapter | 主题 | 核心内容 |
|---|---|---|
| 01 | Architecture Overview | MPXY 所依赖的全部子系统 |
| 02 | Hart Runtime | Hart ID、Hart Index、Scratch、Machine Stack |
| 03 | Trap Assembly | ECALL、CSR、Trap Context、MRET |
| 04 | Domain Infrastructure | Hart 与 Domain 之间的绑定 |
| 05 | MPXY Runtime State | Per-Domain、Per-Hart、State Framework |
| 06 | Shared Memory | 分配、注册、查询、访问及生命周期 |
| 07 | PMP / Smepmp | Shared Memory 临时授权及 CSR 操作 |
| 08 | Mailbox Hardware Driver | Shared Memory Queue、Doorbell、MMIO |
| 09 | SMP & Memory Ordering | Ticket Lock、AMO、LR/SC、Fence |
| 10 | Mailbox Framework | Controller、Channel、Transfer |
| 11 | RPMI Protocol Driver | Header、Token、Service Group |
| 12 | FDT & Initialization | Driver Registration、Domain Notifier |
| 13 | MPXY Core Framework | Channel Registry、Attributes、Send |
| 14 | Complete Execution Flow | 从 S-mode ECALL 到远端响应 |
| 15 | Inter-Domain Bridge | MPXY 与 Domain Context Switch |
| 16 | OP-TEE Integration | Client 与 Service Endpoint |
| 17 | Debug & Verification | GDB、Objdump、SMP、故障定位 |
| 18 | Architecture Review | 安全性、性能、实现限制 |
| 19 | Staff Engineer Exercises | 深度思考及架构设计题 |

---

# Chapter 01 — 首先建立 OpenSBI MPXY 的完整架构视图

## 1.1 MPXY 不仅仅是一个 SBI Extension Handler

如果把 OpenSBI 当成一个小型 Firmware Kernel，那么 MPXY 实际上是建立在这个 Firmware Kernel 之上的一个消息通信子系统。

```text
                        S-mode / HS-mode
┌───────────────────────────────────────────────────────────┐
│ Linux / UEFI / OP-TEE                                     │
│                                                           │
│ Business Driver                                           │
│        ↓                                                  │
│ RPMI Client                                               │
│        ↓                                                  │
│ SBI MPXY Client                                           │
└────────┬──────────────────────────────────────────────────┘
         │
         │ ECALL + MPXY Shared Memory
         │
═════════╪════════════════ Privilege Boundary ═══════════════
         │
┌────────▼──────────────────────────────────────────────────┐
│                      OpenSBI M-mode                       │
│                                                           │
│ firmware/fw_base.S                                        │
│     Trap Entry / Context Save / MRET                      │
│        ↓                                                  │
│ lib/sbi/sbi_trap.c                                        │
│        ↓                                                  │
│ lib/sbi/sbi_ecall.c                                       │
│        ↓                                                  │
│ lib/sbi/sbi_ecall_mpxy.c                                  │
│        ↓                                                  │
│ lib/sbi/sbi_mpxy.c                                        │
│                                                           │
│     ├── Domain Framework                                 │
│     ├── Hart Runtime                                      │
│     ├── Shared Memory Management                         │
│     ├── PMP / Smepmp                                      │
│     └── MPXY Channel Registry                            │
│                ↓                                          │
│ lib/utils/mpxy/fdt_mpxy_rpmi.c                            │
│                ↓                                          │
│       ┌────────┴─────────────┐                            │
│       ↓                      ↓                            │
│ RPMI Mailbox Backend     Inter-Domain Bridge             │
│       ↓                      ↓                            │
│ Shared Memory Queue      Domain Context Switch           │
│ Doorbell MMIO            CSR / PMP / Trap Context        │
└───────┬──────────────────────┬────────────────────────────┘
        │                      │
        ▼                      ▼
 Platform Controller       Secure S-mode Domain
 RSS / PuC / MCU           Standalone MM / TEE
```

这个架构图包含两条不同的底层执行路径。

| 路径 | 最终执行位置 | 主要机制 |
|---|---|---|
| External RPMI Transport | 另一个物理处理器 | Shared Memory Queue + Doorbell |
| Inter-Domain Bridge | 同一个 Application Hart 上的另一个 Domain | Trap Context + CSR + PMP Switch |

两条路径复用了相同的 MPXY SBI ABI，但底层机制完全不同。

后续阅读源码的时候，一定要首先判断：**当前看到的代码属于哪一条 Backend Path？**

---

# Chapter 02 — Hart Runtime：MPXY 如何知道自己运行在哪个 Hart 上？

这是理解 MPXY 的第一个关键问题。

假设有 16 个 Hart：

```text
Hart 0
Hart 1
Hart 2
...
Hart 15
```

当 Hart 7 执行 MPXY ECALL 时，OpenSBI 怎么知道调用者是 Hart 7？

难道 Linux 必须把 Hart ID 作为 SBI 参数传给 OpenSBI 吗？

不需要。

OpenSBI 通过 RISC-V 硬件 CSR 和自己的 Per-Hart Runtime Data 建立了这层关联。

## 2.1 从 `mhartid` 开始

RISC-V 定义了：

```asm
csrr a0, mhartid
```

读取当前 Hart 的硬件 ID。

例如：

```text
Hart 0  --> mhartid = 0
Hart 1  --> mhartid = 1
Hart 2  --> mhartid = 2
```

但是规范并不保证 Hart ID 连续。

真实 SoC 完全可能是：

```text
mhartid = 0
mhartid = 4
mhartid = 8
mhartid = 12
```

如果 OpenSBI 直接使用 Hart ID 作为所有数组的下标，可能造成大量内存浪费，甚至数组越界。

因此 OpenSBI 引入了：

**Hart Index**

| Hardware Hart ID | OpenSBI Hart Index |
|---:|---:|
| 0 | 0 |
| 4 | 1 |
| 8 | 2 |
| 12 | 3 |

这就是为什么在 MPXY 代码中，你会大量看到：

```c
current_hartindex()
```

而不是直接使用：

```c
current_hartid()
```

前者更适合用于索引 Per-Hart Software Context。

## 2.2 OpenSBI 为每一个 Hart 建立 `sbi_scratch`

关键源码：

[firmware/fw_base.S：Hart Warm Boot 初始化，第 422–493 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/firmware/fw_base.S#L422-L493)

每一个 Hart 都拥有自己的一份 OpenSBI Scratch Space 和 Machine Stack。

可以抽象成：

```text
OpenSBI Firmware Memory

Low Address
    |
    +---------------------------+
    | OpenSBI .text             |
    +---------------------------+
    | OpenSBI .data / .bss      |
    +---------------------------+
    | Hart N Stack              |
    |                           |
    | Hart N Scratch            |
    +---------------------------+
    | ...                       |
    +---------------------------+
    | Hart 1 Stack              |
    |                           |
    | Hart 1 Scratch            |
    +---------------------------+
    | Hart 0 Stack              |
    |                           |
    | Hart 0 Scratch            |
    +---------------------------+
High Address
```

OpenSBI 在 `_start_warm` 中执行如下真实逻辑。

首先读取硬件 Hart ID：

```asm
csrr s6, CSR_MHARTID
```

然后通过 Platform 中的 `hart_index2id` 映射表找到对应 Hart Index。

计算 Scratch Address 的关键汇编是：

```asm
lla  tp, _fw_end

mul  a5, s7, s8
add  tp, tp, a5

mul  a5, s8, s6
sub  tp, tp, a5

li   a5, SBI_SCRATCH_SIZE
sub  tp, tp, a5
```

其中：

```text
s6 = Hart Index
s7 = Hart Count
s8 = Hart Stack Size
```

因此上述汇编对应的数学公式是：

```c
scratch =
    fw_end
    + hart_count * hart_stack_size
    - hart_index * hart_stack_size
    - SBI_SCRATCH_SIZE;
```

例如：

```text
fw_end          = 0x80040000
hart_count      = 16
hart_stack_size = 0x4000
scratch_size    = 0x1000
```

这里的地址和大小均为教学假设，不代表当前 OpenSBI 的固定配置。

对于 Hart Index 0：

```text
Scratch = 0x8007F000
```

对于 Hart Index 1：

```text
Scratch = 0x8007B000
```

对于 Hart Index 2：

```text
Scratch = 0x80077000
```

每一个 Hart 拥有独立的 Scratch 地址。

## 2.3 `mscratch` 是整个 Per-Hart Runtime 的入口

完成 Scratch 地址计算后：

```asm
csrw CSR_MSCRATCH, tp
```

随后：

```asm
add sp, tp, zero
```

于是：

```text
Hart 0:

mscratch --> Scratch[0]
sp       --> Machine Stack[0]

Hart 1:

mscratch --> Scratch[1]
sp       --> Machine Stack[1]
```

由于 CSR 是每个 Hart 独立拥有的硬件状态，因此不需要使用全局变量记录当前 Hart 的 Scratch Pointer。

在 OpenSBI 的 `include/sbi/sbi_scratch.h` 中：

```c
#define sbi_scratch_thishart_ptr() \
    ((struct sbi_scratch *)csr_read_relaxed(CSR_MSCRATCH))
```

也就是说，任何 M-mode C 函数只要执行：

```c
struct sbi_scratch *scratch =
    sbi_scratch_thishart_ptr();
```

底层本质上就是读取：

```asm
csrr ..., mscratch
```

再将其解释为 `struct sbi_scratch *`。

对应的 Hart Index 获取逻辑：

```c
#define current_hartindex() \
    sbi_scratch_hartindex(sbi_scratch_thishart_ptr())
```

进一步展开：

```c
current_hartindex()
    =
    ((struct sbi_scratch *)read_csr(mscratch))->hartindex;
```

这就是 **MPXY 和实际物理 Hart 建立关联的第一条路径**。

```text
Hardware Hart
      |
      v
mscratch CSR
      |
      v
struct sbi_scratch
      |
      v
hartindex
      |
      v
Per-Hart MPXY State
```

MPXY 不需要额外建立 Hart ID 管理机制，而是直接复用 OpenSBI 已有的 Hart Runtime Infrastructure。

源码：[include/sbi/sbi_scratch.h](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/include/sbi/sbi_scratch.h#L124-L180)

---

# Chapter 03 — 从 RV64 Assembly 深入理解 MPXY ECALL

现在假设 S-mode 中的 OP-TEE 正在调用：

```c
sbi_ecall(
    SBI_EXT_MPXY,
    SBI_EXT_MPXY_SEND_MSG_WITH_RESP,
    channel_id,
    message_id,
    message_len);
```

我们需要理解 CPU 到底发生了什么。

## 3.1 ECALL 前的寄存器布局

以发送 RPMI CLOCK GET_RATE 为例。

假设：

```text
MPXY Channel ID = 0x10
RPMI Service ID = 0x08
Request Length  = 4
```

对应的示意汇编：

```asm
li a0, 0x10
li a1, 0x08
li a2, 4

li a3, 0
li a4, 0
li a5, 0

li a6, 5
li a7, 0x4d505859

ecall
```

此时：

```text
a0 = channel_id
a1 = message_id
a2 = message_data_len
a6 = MPXY Function ID
a7 = MPXY Extension ID
```

需要注意，Request Payload 已经提前写入 MPXY Shared Memory。

**ECALL 本身不会携带整个消息，也不会自动复制共享内存。**

## 3.2 ECALL 发生时，硬件自动保存了什么？

当 Hart 处于 S-mode 时执行 `ecall`，且该异常由 M-mode 处理，硬件会更新相应 CSR。

| CSR | 变化 |
|---|---|
| `mepc` | 指向执行 ECALL 的指令地址 |
| `mcause` | Exception Code = 9 |
| `mstatus.MPP` | 保存此前特权模式 S-mode |
| `mstatus.MPIE` | 保存此前 MIE 状态 |
| `mstatus.MIE` | 清零 |
| `pc` | 跳转到 `mtvec` 指定入口 |

但需要特别注意：

**RISC-V 硬件不会自动保存全部 GPR，也不会自动切换 Stack。**

例如：

```text
sp 仍然是 S-mode Stack Pointer
tp 仍然是 S-mode Thread Pointer
a0~a7 仍然保存 SBI 参数
```

这就是为什么 OpenSBI 必须拥有专门的 Trap Entry Assembly。

## 3.3 `mtvec` 是什么时候设置的？

在前面分析的 `_start_warm` 中，OpenSBI 会根据是否支持 H Extension，选择相应 Trap Handler。

核心逻辑是：

```asm
lla  a4, _trap_handler

/* Check H extension */

...

lla  a4, _trap_handler_hyp

...

csrw CSR_MTVEC, a4
```

因此，RV64 非 H Extension 路径可以从：

```asm
_trap_handler:
```

开始研究。

支持 H Extension 时则会进入 `_trap_handler_hyp`，额外保存 Hypervisor 相关 Trap Information。

这里先以普通 S-mode ECALL 路径为主。

## 3.4 Trap Entry 的第一条关键指令

位于 `firmware/fw_base.S`：

```asm
csrrw tp, CSR_MSCRATCH, tp
```

这是一条非常值得深入研究的指令。

假设进入 Trap 之前：

```text
tp       = 0xffffffc012345000   // S-mode Thread Pointer
mscratch = 0x8007f000           // M-mode Scratch Pointer
```

执行：

```asm
csrrw tp, mscratch, tp
```

之后：

```text
tp       = 0x8007f000
mscratch = 0xffffffc012345000
```

为什么要交换，而不是简单读取 `mscratch`？

因为 OpenSBI 必须保存 S-mode 的原始 `tp`，同时又需要一个寄存器获得 M-mode Scratch 地址。

通过一次 CSR Swap：

```text
S-mode tp      --> 暂存到 mscratch
M-mode scratch --> 暂存到 tp
```

不需要额外占用普通寄存器。

这和 Arm Exception Entry 的设计差异很明显。RISC-V 提供了更基础的 CSR 机制，具体 Context Save Strategy 很大程度上交给 Firmware 自己实现。

## 3.5 为什么要保存 `t0` 到 Scratch？

下一条关键指令：

```asm
REG_S t0, SBI_SCRATCH_TMP0_OFFSET(tp)
```

在 RV64 中，`REG_S` 对应 64-bit Store，即 `sd`。

因此语义相当于：

```asm
sd t0, scratch_tmp0_offset(tp)
```

原因是 OpenSBI 接下来需要使用 `t0` 作为临时寄存器来计算 Exception Stack。

但原来的 `t0` 属于 S-mode Context，必须先保存。

此时：

```text
M-mode Scratch
    |
    +-- tmp0 = original S-mode t0
```

## 3.6 一个精妙的无条件分支 Stack 选择算法

源码中的 `TRAP_SAVE_AND_SETUP_SP_T0` 包含：

```asm
csrr t0, CSR_MSTATUS

srl  t0, t0, MSTATUS_MPP_SHIFT
and  t0, t0, PRV_M

slti t0, t0, PRV_M
add  t0, t0, -1

xor  sp, sp, tp
and  t0, t0, sp
xor  sp, sp, tp
xor  t0, tp, t0
```

第一次看到这段汇编，通常比较难理解。

实际上，它在实现：

```c
if (previous_mode == M_MODE)
    exception_stack = old_sp;
else
    exception_stack = scratch;
```

但没有使用条件跳转。

### 情况 A：从 S-mode 进入 M-mode

```text
MPP = 1
PRV_M = 3
```

执行：

```asm
slti t0, t0, 3
```

结果：

```text
t0 = 1
```

再执行：

```asm
add t0, t0, -1
```

得到：

```text
t0 = 0
```

接下来的 XOR 和 AND 操作相当于：

```c
exception_stack = tp ^ (0 & (sp ^ tp));
```

最终：

```text
exception_stack = tp = M-mode Scratch
```

成功从 S-mode Stack 切换到 M-mode Stack。

### 情况 B：已经处于 M-mode，又发生异常

此时：

```text
MPP = 3
```

因此：

```text
slti result = 0
t0 = -1
```

在 RV64 中：

```text
t0 = 0xffffffffffffffff
```

于是：

```c
exception_stack =
    tp ^ (0xffffffffffffffff & (sp ^ tp));
```

由于：

```text
X ^ X = 0
```

最终：

```text
exception_stack = sp
```

也就是继续使用当前 M-mode Stack。

这是为了支持 M-mode 内部的 Nested Trap，避免重新从 Stack Top 开始而覆盖已有 Trap Context。

**这段代码体现了一个非常典型的底层汇编设计思想：利用全零和全一掩码实现条件选择。**

## 3.7 创建 `struct sbi_trap_context`

接下来：

```asm
REG_S sp, (SBI_TRAP_REGS_OFFSET(sp) -
           SBI_TRAP_CONTEXT_SIZE)(t0)

add sp, t0, -(SBI_TRAP_CONTEXT_SIZE)
```

其逻辑是：

```text
1. 保存原始 S-mode SP
2. 在 M-mode Stack 上分配 Trap Context
3. 将当前 SP 指向这个 Trap Context
```

概念上的 Stack Layout：

```text
Higher Address
┌─────────────────────────────────┐
│ struct sbi_scratch              │
├─────────────────────────────────┤ ← Original M-mode Stack Top
│                                 │
│ Saved General Registers         │
│                                 │
│ ra                              │
│ sp                              │
│ gp                              │
│ tp                              │
│ t0 ... t6                       │
│ a0 ... a7                       │
│ s0 ... s11                      │
│                                 │
│ mepc                            │
│ mstatus                         │
│ Trap Information                │
│ Previous Trap Context Pointer  │
├─────────────────────────────────┤ ← Current M-mode SP
│ C Function Stack Frames         │
│                                 │
└─────────────────────────────────┘
Lower Address
```

随后恢复原始 `t0` 的值，并保存到 Trap Context。

最后再次交换：

```asm
csrrw tp, CSR_MSCRATCH, tp
```

将：

```text
tp       --> 恢复原始调用者 TP
mscratch --> 恢复 M-mode Scratch Pointer
```

至此，后续 C 代码再次能够通过 `mscratch` 得到当前 Hart 的 Scratch。

注意这个细节：在当前实现中，不应该简单认为 OpenSBI 整个 C 执行期间 `tp` 都指向 Scratch。稳定的查询入口是 `mscratch`。

## 3.8 保存 SBI 参数

`TRAP_SAVE_GENERAL_REGS_EXCEPT_SP_T0` 会保存其他 GPR。

例如：

```asm
REG_S a0, SBI_TRAP_REGS_OFFSET(a0)(sp)
REG_S a1, SBI_TRAP_REGS_OFFSET(a1)(sp)
REG_S a2, SBI_TRAP_REGS_OFFSET(a2)(sp)

...

REG_S a6, SBI_TRAP_REGS_OFFSET(a6)(sp)
REG_S a7, SBI_TRAP_REGS_OFFSET(a7)(sp)
```

保存完成后，SBI 参数不再只存在于 CPU Register File 中，也已经存在于：

```c
struct sbi_trap_regs
```

对应的字段里。

这是为什么后续 OpenSBI C 代码会看到：

```c
regs->a7
regs->a6
regs->a0
```

而不需要每次都直接执行汇编读取寄存器。

## 3.9 进入 C Handler

真实汇编中的 `TRAP_CALL_C_ROUTINE`：

```asm
add a0, sp, zero

call sbi_trap_handler
```

按照 RISC-V C Calling Convention：

```text
a0 = 第一个函数参数
```

所以：

```c
sbi_trap_handler(
    (struct sbi_trap_context *)sp);
```

这里的 `call` 是汇编伪指令，最终可能被编码为 `jal`，也可能是 `auipc + jalr`，具体取决于链接布局和 relaxation。

从这一刻开始，控制流正式进入 OpenSBI C Runtime。

完整汇编源码：[firmware/fw_base.S：Trap Save / Restore，第 574–896 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/firmware/fw_base.S#L574-L896)

## 3.10 C Handler 如何进入 MPXY？

```text
sbi_trap_handler()
        |
        | mcause == CAUSE_SUPERVISOR_ECALL
        v
sbi_ecall_handler()
        |
        | regs->a7 == SBI_EXT_MPXY
        v
sbi_ecall_mpxy_handler()
        |
        | regs->a6 == SEND_MSG_WITH_RESP
        v
sbi_mpxy_send_message()
```

在 `sbi_ecall_handler()` 中，Extension ID 与 Function ID 来自保存好的 Trap Registers：

```c
unsigned long extension_id = regs->a7;
unsigned long func_id = regs->a6;
```

随后查找已注册的 Extension：

```c
ext = sbi_ecall_find_extension(extension_id);
```

再执行：

```c
ret = ext->handle(extension_id, func_id, regs, &out);
```

因此，MPXY 并不存在某种特殊的硬件 Trap 类型。

它和 SBI HSM、RFENCE、TIME 等 Extension 共用同一套 Trap Entry 和 ECALL Dispatcher。

## 3.11 为什么 OpenSBI 修改的是 `regs->a0`？

ECALL Handler 正常完成时：

```c
regs->mepc += 4;
regs->a0 = ret;
regs->a1 = out.value;
```

这里修改的不是当前 C 函数正在使用的普通 CPU 参数寄存器，而是之前保存在 M-mode Stack 上的 Trap Context。

等到 Trap Return 阶段：

```asm
REG_L a1, SBI_TRAP_REGS_OFFSET(a1)(a0)

...

REG_L a0, SBI_TRAP_REGS_OFFSET(a0)(a0)

mret
```

修改后的 SBI 返回值才真正被恢复进 CPU Register File。

为什么 `mepc += 4`？

因为 `ecall` 指令长度为 4 字节，即使处理器支持 C Extension，也不存在 16-bit Compressed ECALL。

不增加 `mepc`，返回 S-mode 后就会重复执行同一个 ECALL。

源码：[lib/sbi/sbi_ecall.c，第 122–168 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_ecall.c#L122-L168)

## 3.12 最后的 `mret`

最终：

```asm
mret
```

硬件根据恢复后的：

```text
mepc
mstatus.MPP
mstatus.MPIE
```

恢复执行位置、特权模式和中断状态。

完整过程：

```text
S-mode ECALL
    ↓
Hardware Trap
    ↓
M-mode Trap Entry Assembly
    ↓
Save Supervisor Context
    ↓
OpenSBI C Handler
    ↓
MPXY Request Processing
    ↓
Modify Saved Trap Context
    ↓
Restore Registers
    ↓
MRET
    ↓
S-mode Continue
```

至此，MPXY 与 RISC-V 最底层 Trap Mechanism 的关系已经建立起来了。

---

# Chapter 04 — OpenSBI Domain 如何与 Hart 关联？

之前我们已经知道：

```c
current_hartindex()
```

可以确定当前物理 Hart 的软件 Index。

但 MPXY 不仅需要知道是哪个 Hart，还需要知道：

**当前 Hart 正在代表哪个 Domain 执行 SBI Call？**

## 4.1 Hart 与 Domain 是两个不同维度

假设：

```text
Hart 0
Hart 1
Hart 2
Hart 3
```

同时存在两个 Domain：

```text
Linux Domain
OP-TEE Domain
```

可能有：

```text
Hart 0 当前运行 Linux
Hart 1 当前运行 Linux
Hart 2 当前运行 OP-TEE
Hart 3 当前运行 Linux
```

也可能经过 Context Switch 后变成：

```text
Hart 0 当前运行 OP-TEE
Hart 1 当前运行 Linux
Hart 2 当前运行 OP-TEE
Hart 3 当前运行 Linux
```

因此：

```text
Hart Identity != Domain Identity
```

同一个 Hart 可以在不同时间运行不同 Domain。

这也是传统 Per-Hart MPXY State 不够用的根本原因。

## 4.2 `possible_harts` 与 `assigned_harts`

在 OpenSBI Domain 中，需要特别区分：

| 字段 | 含义 |
|---|---|
| `possible_harts` | 该 Domain 被允许在哪些 Hart 上运行 |
| `assigned_harts` | 当前分配给该 Domain 的 Hart |
| `boot_hartid` | 该 Domain 的启动 Hart |
| `next_addr` | 首次执行入口 |
| `next_mode` | 首次执行的特权模式 |
| `regions` | Domain 的物理内存访问策略 |
| `state_priv` | 各子系统的 Domain-specific State |

例如：

```text
Linux Domain:

possible_harts = {0, 1, 2, 3}
assigned_harts = {0, 1, 3}

OP-TEE Domain:

possible_harts = {0, 1, 2, 3}
assigned_harts = {2}
```

当 Hart 0 从 Linux 切换到 OP-TEE 后：

```text
Linux assigned_harts = {1, 3}

OP-TEE assigned_harts = {0, 2}
```

`possible_harts` 不需要变化。

## 4.3 Domain Pointer 存放在哪里？

OpenSBI 在初始化 Domain Framework 时，通过：

```c
domain_hart_ptr_offset =
    sbi_scratch_alloc_type_offset(void *);
```

从 Scratch 的扩展区域中分配一个用于保存 Domain Pointer 的 Offset。

关键是：

**分配的是一个所有 Hart Scratch 通用的字段偏移，而不是所有 Hart 共用的单个 Domain Pointer。**

```text
Scratch[0]
    |
    +-- offset X --> Linux Domain *

Scratch[1]
    |
    +-- offset X --> Linux Domain *

Scratch[2]
    |
    +-- offset X --> OP-TEE Domain *
```

因此同一个 Offset，可以在不同 Hart Scratch 中保存不同的 Domain Pointer。

## 4.4 获取当前 Domain 的源码调用链

`include/sbi/sbi_domain.h`：

```c
#define sbi_domain_thishart_ptr() \
    sbi_hartindex_to_domain(current_hartindex())
```

而 `sbi_hartindex_to_domain()` 的核心逻辑是：

```text
hartindex
    ↓
sbi_hartindex_to_scratch()
    ↓
Read scratch + domain_hart_ptr_offset
    ↓
struct sbi_domain *
```

相关读取操作受到 `domain_hart_assign_lock` 保护。

因此，在 MPXY 中看到：

```c
struct sbi_domain *dom =
    sbi_domain_thishart_ptr();
```

其背后实际对应：

```text
mscratch CSR
    ↓
sbi_scratch.hartindex
    ↓
Hart Scratch Table
    ↓
Domain Pointer at Scratch Offset
    ↓
Current Domain
```

源码：[lib/sbi/sbi_domain.c：Hart-to-Domain Mapping](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_domain.c#L110-L152)

## 4.5 为什么不能由 S-mode 直接传 Domain ID？

如果 MPXY ABI 定义为：

```c
mpxy_send(
    domain_id,
    hart_id,
    channel_id,
    message);
```

恶意 S-mode 软件就可能伪造 `domain_id` 或 `hart_id`。

因此，真正可信的身份应当由 OpenSBI 根据：

- 当前物理 Hart；
- M-mode 私有 Scratch；
- OpenSBI 维护的 Domain Assignment；

进行判断。

调用方传入的是希望访问的 Channel ID，而不是它自己声称属于哪个 Domain。

这是一种重要的安全架构设计：

**Identity must be derived from trusted execution context, not from untrusted request parameters.**

---

# Chapter 05 — MPXY 的 Per-Domain + Per-Hart Runtime State

这一章是理解 `sbi_mpxy.c` 最重要的基础。

## 5.1 MPXY 最关键的两个结构体

在当前 master 的 `lib/sbi/sbi_mpxy.c` 中：

```c
struct mpxy_shmem {
    unsigned long shmem_addr_lo;
    unsigned long shmem_addr_hi;
};

struct mpxy_state {
    bool msi_avail;
    bool sse_avail;

    struct mpxy_shmem shmem;
};
```

其中：

```text
mpxy_shmem
    |
    +-- Shared Memory Physical Address

mpxy_state
    |
    +-- Notification Capability
    +-- Shared Memory Registration State
```

一个容易忽略的事实：

**`struct mpxy_state` 并不包含真正的消息数据 Buffer。**

它仅保存 Buffer 的注册信息。

真正的 Shared Memory 是由 Supervisor Software 提供的。

## 5.2 MPXY State 不是简单的全局 Hart Array

如果你设计一个最简单的 MPXY 实现，可能会写：

```c
struct mpxy_state mpxy_state[16];
```

然后：

```c
return &mpxy_state[current_hartindex()];
```

但考虑下面的情况。

Linux 在 Hart 0 上注册：

```text
MPXY Shmem = 0x80400000
```

随后 Hart 0 切换到 OP-TEE。

OP-TEE 又注册：

```text
MPXY Shmem = 0x90400000
```

如果只保存一个 `mpxy_state[0]`，那么 Linux 的 Shared Memory 注册信息就被覆盖了。

当 Hart 0 再次返回 Linux 时，MPXY 可能错误使用 OP-TEE 的 Buffer。

这显然不合理，甚至会破坏安全隔离。

因此当前 OpenSBI 使用的模型是：

```text
MPXY State = State[Domain][Hart Index]
```

概念结构：

```text
Linux Domain
    |
    +-- Hart 0 MPXY State --> Linux Shmem 0
    +-- Hart 1 MPXY State --> Linux Shmem 1
    +-- Hart 2 MPXY State --> Linux Shmem 2
    +-- Hart 3 MPXY State --> Linux Shmem 3

OP-TEE Domain
    |
    +-- Hart 0 MPXY State --> TEE Shmem 0
    +-- Hart 1 MPXY State --> TEE Shmem 1
    +-- Hart 2 MPXY State --> TEE Shmem 2
    +-- Hart 3 MPXY State --> TEE Shmem 3
```

这是当前 MPXY 实现最重要的架构变化之一。

## 5.3 OpenSBI 为什么引入 Domain State Framework？

如果每个子系统都直接往 `struct sbi_domain` 中增加成员：

```c
struct sbi_domain {
    ...

    void *mpxy_data;
    void *sse_data;
    void *pmu_data;
    void *context_data;

    ...
};
```

那么每增加一个子系统，都需要修改 Domain Core。

这会带来很强的模块耦合。

因此 OpenSBI 提供了一套通用 Domain State Framework：

```text
lib/sbi/sbi_domain_state.c
```

主要接口：

```c
sbi_domain_register_state()

sbi_domain_state_ptr()

sbi_domain_setup_state()

sbi_domain_cleanup_state()

sbi_domain_unregister_state()
```

你可以把它类比为 Linux Kernel 中各种独立子系统的 Private Context 管理机制。

Domain Core 不需要理解 MPXY State 的具体内容，只负责为 MPXY 提供一个独立的状态槽位。

## 5.4 MPXY 如何注册自己的 Domain State？

源码：

```c
static struct sbi_domain_state dmstate = {
    .state_setup = domain_mpxy_state_setup,
    .state_cleanup = domain_mpxy_state_cleanup,
};
```

注意这里的 `dmstate` 是 **State Descriptor**，不是某个 Domain 的真实 MPXY State。

在 `sbi_mpxy_init()` 中：

```c
dmstate.state_size =
    sizeof(struct mpxy_state *) * sbi_hart_count();

ret = sbi_domain_register_state(&dmstate);
```

假设系统有 16 个 Hart，RV64 中 Pointer 为 8 字节：

```text
state_size = 16 × 8 = 128 bytes
```

这 128 字节是什么？

它不是 16 个完整 `struct mpxy_state`，而是：

```c
struct mpxy_state *table[16];
```

也就是说每个 Domain 首先分配一张 Hart-to-MPXY-State Pointer Table。

## 5.5 `sbi_domain_register_state()` 内部发生什么？

实际代码位于：

[lib/sbi/sbi_domain_state.c，第 98–127 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_domain_state.c#L98-L127)

逻辑可以归纳为：

```text
sbi_domain_register_state(&dmstate)
    |
    +-- Find available state index in bitmap
    |
    +-- Assign dmstate.state_idx
    |
    +-- Add descriptor to global state_list
    |
    +-- For each existing Domain:
            |
            +-- domain_setup_state_one()
                    |
                    +-- Allocate pointer table
                    +-- Call state_setup()
                    +-- Save pointer in Domain
```

例如：

```text
dmstate.state_idx = 3
```

则每个 Domain 内部：

```text
domain->state_priv.idx_to_state_ptr[3]
```

指向自己的 MPXY Pointer Table。

当新的 Domain 注册时，Domain Framework 会遍历已经注册的 State Descriptor，为新 Domain 建立对应的状态。

因此，不论：

```text
先创建 Domain，后注册 MPXY State
```

还是：

```text
先注册 MPXY State，后创建 Domain
```

都可以由通用框架处理。

## 5.6 `domain_mpxy_state_setup()`

该函数会遍历当前 Domain 的：

```c
dom->possible_harts
```

对每个允许使用的 Hart 分配一个：

```c
struct mpxy_state
```

简化后的逻辑：

```c
for_each_possible_hart(domain, i) {
    ms = sbi_zalloc(sizeof(*ms));

    ms->msi_avail = ...;
    ms->sse_avail = false;

    sbi_mpxy_shmem_disable(ms);

    table[i] = ms;
}
```

注意当前 master 中，SSE 通知可用性仍然被初始化为 `false`，源码中也保留了相关 TODO。

这意味着不能因为 SBI MPXY 规范支持 SSE Notification，就认为当前 OpenSBI MPXY Backend 已经完整实现 SSE 通知。

## 5.7 完整的内存结构

```text
                MPXY State Descriptor
                   dmstate
                      |
                      | state_idx = 3
                      |
      ┌───────────────┴────────────────┐
      │                                │
      ▼                                ▼

Linux Domain                    OP-TEE Domain
state_priv                      state_priv
    |                               |
idx_to_state_ptr[3]             idx_to_state_ptr[3]
    |                               |
    v                               v
+------------+                  +------------+
| table[0] --|----> State L0    | table[0] --|----> State T0
| table[1] --|----> State L1    | table[1] --|----> State T1
| table[2] --|----> State L2    | table[2] --|----> State T2
| table[3] --|----> State L3    | table[3] --|----> State T3
+------------+                  +------------+
```

每个 State 中才包含：

```text
shmem_addr_lo
shmem_addr_hi
msi_avail
sse_avail
```

## 5.8 MPXY 如何一次找到正确的 State？

源码中的关键宏：

```c
#define sbi_domain_mpxy_state_thishart_ptr() \
    sbi_domain_get_mpxy_state(               \
        sbi_domain_thishart_ptr(),           \
        current_hartindex())
```

再展开：

```c
sbi_domain_get_mpxy_state(domain, hartindex)
```

内部：

```c
table = sbi_domain_state_ptr(domain, &dmstate);

return table[hartindex];
```

因此一次 MPXY ECALL 的状态查询路径为：

```text
mscratch
    |
    v
current_hartindex()
    |
    +-----------------------+
    |                       |
    v                       v
Current Domain          Hart Index
    |                       |
    v                       |
Domain State Table          |
    |                       |
    +-----------+-----------+
                |
                v
         table[hartindex]
                |
                v
         struct mpxy_state
                |
                v
         MPXY Shared Memory PA
```

至此，我们终于可以解释：

**MPXY 到底是如何和具体 Hart 打交道的。**

它不是通过某个 MPXY Hardware Controller 查询 Hart ID，而是复用 OpenSBI 的 `mscratch`、Hart Index、Domain Assignment 和 Domain State Framework。

源码：[lib/sbi/sbi_mpxy.c：MPXY State，初始化与查询](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_mpxy.c#L244-L356)

---

# Chapter 06 — MPXY Shared Memory 的完整生命周期

## 6.1 首先区分四种内存

这一点对后面的 RPMI Driver 分析至关重要。

| Memory | 所有者或管理者 | 用途 |
|---|---|---|
| OpenSBI Scratch | OpenSBI | Per-Hart Runtime Metadata |
| OpenSBI Machine Stack | OpenSBI | Trap Context 与 C Stack |
| MPXY Shared Memory | Supervisor 分配，OpenSBI 注册访问 | SBI Request/Response |
| RPMI Transport Shared Memory | Platform Transport | AP 与管理核的消息队列 |

在 MM 场景中还可能存在第五种：

```text
MM Communication Shared Memory
```

不能把这些内存区域混为一谈。

## 6.2 OpenSBI 是否负责分配 MPXY Buffer？

不负责分配 Supervisor 使用的实际 MPXY Buffer。

OpenSBI 只负责：

```text
1. 计算需要的 Buffer Size
2. 验证 Supervisor 提供的 Physical Address
3. 保存注册信息
4. 在处理请求时访问该 Buffer
```

真正的 Buffer 由 Linux、UEFI 或 OP-TEE 分配。

## 6.3 `mpxy_shmem_size` 是如何决定的？

在 `sbi_mpxy.c` 中：

```c
static unsigned long mpxy_shmem_size = PAGE_SIZE;
```

初始大小是 4 KiB。

当 MPXY Backend 注册 Channel 时：

```c
if (mpxy_shmem_size < channel->attrs.msg_data_maxlen) {
    mpxy_shmem_size =
        ROUNDUP(channel->attrs.msg_data_maxlen, PAGE_SIZE);
}
```

例如：

| Channel | Maximum Message Data Length |
|---|---:|
| CLOCK | 56 bytes |
| DEVICE_POWER | 56 bytes |
| MM | 248 bytes |
| Vendor Service | 6000 bytes |

最终：

```text
mpxy_shmem_size = 8192 bytes
```

因为：

```text
ROUNDUP(6000, 4096) = 8192
```

注意，这个变量是全局的。

当前实现并没有为每个 Channel 分配不同大小的 MPXY Buffer，也没有为每个 Domain 维护独立的最大 Buffer Size。

其基本思路是：

```text
One buffer size requirement
    ≥ Maximum message size of registered channels
```

这也是为什么 Supervisor 应该在 Channel Registration 已经稳定之后查询并分配 Shared Memory。

如果未来引入运行时动态注册更大的 Channel，还必须处理已经注册的旧 Buffer Size 问题，不能仅更新这个全局变量。

## 6.4 `GET_SHMEM_SIZE`

Supervisor 调用：

```asm
li a6, 0
li a7, 0x4d505859
ecall
```

进入：

```c
sbi_mpxy_get_shmem_size()
```

其核心实现几乎就是：

```c
return mpxy_shmem_size;
```

但是通过前面的 Channel Registration 分析，现在我们已经知道这个值并不是随意设置的。

## 6.5 `SET_SHMEM`

假设 Supervisor 分配：

```text
Virtual Address  = 0xffffffc080400000
Physical Address = 0x80400000
Size             = 4096
```

然后调用：

```asm
li a0, 0x80400000
li a1, 0
li a2, 0

li a6, 1
li a7, 0x4d505859

ecall
```

对应：

```text
shmem_phys_lo = 0x80400000
shmem_phys_hi = 0
flags         = OVERWRITE
```

在 RV64 中，完整的物理地址通过 `a0` 传递，`a1` 为零。

SBI MPXY 规范定义了 Shared Memory 的设置及覆盖模式。[RISC-V Docs](https://docs.riscv.org/reference/sbi/ext-mpxy.html)

## 6.6 `sbi_mpxy_set_shmem()` 的真实检查顺序

可以将源码流程表示为：

```text
sbi_mpxy_set_shmem()
    |
    +-- Get current Domain/Hart MPXY State
    |
    +-- Both address parts all ones?
    |       |
    |       +-- Yes: Disable SHMEM
    |
    +-- Validate flags
    |
    +-- Validate 4 KiB alignment
    |
    +-- Validate physical address high part
    |
    +-- Validate current Domain R/W access
    |
    +-- OVERWRITE_RETURN?
    |       |
    |       +-- Temporarily permit access
    |       +-- Write old address into new buffer
    |       +-- Remove temporary permission
    |
    +-- Save new Physical Address
```

最重要的权限检查：

```c
sbi_domain_check_addr_range(
    sbi_domain_thishart_ptr(),
    physical_address,
    mpxy_shmem_size,
    PRV_S,
    SBI_DOMAIN_READ | SBI_DOMAIN_WRITE);
```

这一步要求当前 Domain 对整片 Shared Memory 拥有 Supervisor Read/Write 权限。

## 6.7 为什么不是只检查起始地址？

假设：

```text
Allowed Region:
0x80400000 ~ 0x80400FFF

Forbidden Region:
0x80401000 ~ 0x80401FFF
```

如果调用者注册：

```text
Base = 0x80400000
Size = 8192
```

仅检查 Base Address 会认为合法。

但整个 Shared Memory 覆盖：

```text
0x80400000 ~ 0x80401FFF
```

其中后半部分属于禁止访问的区域。

因此必须检查整个 Address Range。

当前 `sbi_domain_check_addr_range()` 还会检查地址加法是否溢出，并考虑嵌套 Memory Region。

这对于由较大 DRAM Region 中嵌套保护区构成的 Domain Memory Map 尤其重要。

## 6.8 `OVERWRITE_RETURN` 的真正意义

假设 Linux 已经在 Hart 0 注册：

```text
Linux MPXY Buffer = 0x80400000
```

随后某个运行在同一 Domain 内的 Runtime Firmware 临时需要使用 MPXY：

```text
Runtime Firmware Buffer = 0x80500000
```

可以通过：

```text
SET_SHMEM(new_pa, OVERWRITE_RETURN)
```

暂时替换原来的 Buffer。

OpenSBI 会把原来的地址写入新的 Shared Memory 起始位置。

在 RV64 中：

```text
New Shmem + 0x00 = Old Address Low Part
New Shmem + 0x08 = Old Address High Part
```

调用者保存旧地址后，可以使用自己的 Buffer，完成后再恢复 Linux 原来的 Shared Memory 注册状态。

这里的意义是解决 **同一 Hart、同一 Domain 内，不同软件组件对 MPXY Buffer 的临时复用**。

它与 Per-Domain MPXY State 是不同层次的问题。

## 6.9 禁用 Shared Memory

当前实现使用：

```text
shmem_phys_lo = ULONG_MAX
shmem_phys_hi = ULONG_MAX
```

表示禁用。

在 RV64 中：

```text
0xffffffffffffffff
```

OpenSBI 会将当前 MPXY State 的两个地址字段设置成无效值。

但不会自动释放 Supervisor 的内存。

内存释放仍然由 Supervisor 负责。

一个正确的生命周期应当是：

```text
Allocate Buffer
    ↓
Register Buffer
    ↓
Use Buffer
    ↓
Disable Registration
    ↓
Free Buffer
```

如果顺序反过来，先 Free 再 Disable，就可能在注册信息仍然有效时留下一个已经被重新分配的物理内存地址。

源码：[lib/sbi/sbi_mpxy.c：SET_SHMEM，第 359–418 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_mpxy.c#L359-L418)

---

# Chapter 07 — MPXY Shared Memory 与 PMP / Smepmp

这一章尤其重要，因为这里真正将 RISC-V Hart Protection 和 MPXY 联系起来了。

## 7.1 为什么 OpenSBI 访问 Shared Memory 前还需要 Map？

在 `sbi_mpxy_send_message()` 中，会看到：

```c
sbi_hart_protection_temp_map_range(
    (unsigned long)shmem_base,
    mpxy_shmem_size);
```

处理完成后又调用：

```c
sbi_hart_protection_temp_unmap_range(
    (unsigned long)shmem_base,
    mpxy_shmem_size);
```

很多人第一次看会认为这类似 Linux：

```c
ioremap()
iounmap()
```

或者 OP-TEE：

```c
core_mmu_add_mapping()
```

但这里不是在建立 Sv39/Sv48 Page Table。

**这里的 Map 是临时修改 Hart 的物理内存访问保护权限。**

## 7.2 为什么 M-mode 还可能没有访问权限？

传统 PMP 下，M-mode 对很多非锁定区域具有较高访问权限。

但 Smepmp 引入更严格的 M-mode 内存访问约束。

例如：

```text
OpenSBI Memory:
    M-mode R/W/X
    S-mode Denied

Linux Memory:
    S-mode R/W/X
    M-mode normally denied

OP-TEE Memory:
    TEE Domain allowed
    REE Domain denied
```

在启用了适当 Smepmp 策略后，即使 OpenSBI 处于 M-mode，也不能简单解引用任意 S-mode Physical Address。

这样能够减少 M-mode Firmware 对非可信内存的非必要访问。

于是需要：

```text
Temporary Shared Memory Access Permission
```

## 7.3 Hart Protection Framework

当前 OpenSBI 并不是由 MPXY 直接调用某个 PMP 实现，而是通过通用的：

```text
lib/sbi/sbi_hart_protection.c
```

这个框架选择适当的 Memory Protection Backend。

概念关系：

```text
MPXY
  |
  v
sbi_hart_protection_temp_map_range()
  |
  v
Selected Memory Protection Backend
  |
  +-- Classic PMP
  |
  +-- Smepmp
  |
  +-- Other registered implementation
```

对于传统 PMP Backend，当前代码没有注册对应的临时 Map Callback，因此该通用函数可以直接返回成功。

对于 Smepmp Backend，则会实际进入：

```c
sbi_hart_smepmp_temp_map_range()
```

这就意味着：

**同一个 MPXY API，在不同 RISC-V 硬件保护能力下，可能具有完全不同的底层访问行为。**

## 7.4 Smepmp Reserved PMP Entry

当前实现：

```c
#define SBI_SMEPMP_RESV_ENTRY 0
```

PMP Entry 0 被预留用于临时访问映射。

为什么使用 Entry 0？

因为传统 PMP 的匹配优先级是由较低编号的匹配 Entry 优先。

通过预留第一个 Entry，可以在需要的时候为特定 Shared Memory Region 建立临时授权。

正常情况下：

```text
PMP Entry 0 = OFF
```

处理 MPXY Message 时：

```text
PMP Entry 0 = Temporary Shared Memory Region
```

完成处理：

```text
PMP Entry 0 = OFF
```

## 7.5 为什么实际设置的是 `PMP_W | PMP_X`？

源码中：

```c
unsigned int pmp_flags = PMP_W | PMP_X;
```

如果按照传统 PMP 的权限位理解，这似乎表示 Write + Execute。

但在这里，这是 Smepmp MML 模式下的特殊权限编码。

该组合在当前使用场景下表示 M-mode 和 S/U-mode 的共享读写区域，而不是简单的 W+X 权限。

所以：

**不能脱离 `mseccfg.MML` 等 Smepmp 配置，仅根据 PMP R/W/X Bit 的名称推导最终访问语义。**

这也是研究 Smepmp 时常见的误区。

## 7.6 临时 Map 如何计算 NAPOT Region？

假设：

```text
MPXY Shmem Base = 0x80400000
MPXY Shmem Size = 4096
```

因为：

```text
4096 = 2^12
```

因此：

```text
order = 12
```

当前代码会考虑：

```text
Hardware PMP Granularity
Requested Memory Size
Base Address Alignment
```

找到能够完整覆盖请求范围的 2 的幂次大小的对齐区域。

对于这个简单例子：

```text
base  = 0x80400000
order = 12
```

NAPOT 编码为：

```c
pmpaddr =
    (base >> 2) | ((size >> 3) - 1);
```

代入：

```text
base >> 2          = 0x20100000
(size >> 3) - 1    = 0x1ff

pmpaddr0           = 0x201001ff
```

随后进入：

```text
sbi_hart_pmp_set()
    |
    v
sbi_pmp_encode()
    |
    v
hart_pmp_write()
```

在 `hart_pmp_write()` 中最终执行 CSR 写入。

等价的示意汇编是：

```asm
li   t0, 0x201001ff

csrw pmpaddr0, t0

csrr t1, pmpcfg0

/* Replace PMP Entry 0 configuration bits */

...

csrw pmpcfg0, t1
```

RV64 的 `pmpcfg0` 包含多个 PMP Entry 的 Configuration Byte，因此不能直接覆盖整个 CSR。

OpenSBI 会读取原来的值，再通过 Mask 修改对应 Entry 的 8-bit Configuration Field。

源码：[lib/sbi/sbi_hart_pmp.c：PMP CSR 操作与临时授权](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_hart_pmp.c)

## 7.7 一个非常重要的边界问题：PMP 对齐扩展

假设 Shared Memory 为：

```text
Base = 0x80401000
Size = 8192
```

这个地址满足 4 KiB 对齐要求。

但是它不满足 8 KiB NAPOT 对齐。

其实际范围为：

```text
0x80401000 ~ 0x80402FFF
```

为了用一个 NAPOT Entry 覆盖这段范围，可能需要扩大到：

```text
0x80400000 ~ 0x80403FFF
```

即 16 KiB 区域。

于是产生了一个问题：

```text
Supervisor 请求 8 KiB
OpenSBI 实际临时授权 16 KiB
```

额外覆盖的内存是否属于当前 Domain？

当前 master 已经在 `sbi_hart_smepmp_temp_map_range()` 中对扩大后的整个 Region 再执行：

```c
sbi_domain_check_addr_range(...)
```

这一步非常关键。

如果没有该检查，向下对齐后的区域可能覆盖：

- Firmware Private Memory。
- 其他 Domain 的内存。
- 不允许读写的 Memory Region。

甚至可能因为 PMP Entry 0 的优先级，而使 Firmware 自己的代码失去正常执行权限。

这体现了一个非常重要的 Security Engineering 原则：

**验证用户请求的范围还不够，必须验证硬件最终实际实施的授权范围。**

## 7.8 `temp_unmap_range()` 做了什么？

在 Smepmp 实现中：

```text
sbi_hart_smepmp_temp_unmap_range()
    |
    +-- Platform PMP Disable Hook
    |
    +-- sbi_hart_pmp_disable(0)
```

最后通过修改 PMP Configuration，将 Entry 0 设置为 OFF。

所以普通 MPXY 请求的整个授权生命周期是：

```text
M-mode normally cannot access Supervisor SHMEM
                    |
                    v
             Validate address
                    |
                    v
             Program PMP Entry 0
                    |
                    v
             Read Request
                    |
                    v
             Write Response
                    |
                    v
             Disable PMP Entry 0
```

## 7.9 这里还有一个 SMP 细节

PMP CSR 是 Per-Hart 的。

因此：

```text
Hart 0: PMP Entry 0 = Linux MPXY Shmem 0

Hart 1: PMP Entry 0 = Linux MPXY Shmem 1
```

两个 Hart 可以同时拥有不同的临时映射。

这与 MPXY 的 Per-Domain、Per-Hart Shared Memory 设计天然匹配。

但是，同一个 Hart 如果在临时映射尚未释放时，又需要进入另一个需要使用 Reserved Entry 0 的操作，就可能遇到：

```text
SBI_ENOSPC
```

因为该 Reserved Entry 已被占用。

这在设计 Nested Trap、Reentrant MPXY Callback 或 Inter-Domain Bridge 时，必须认真考虑。

---

# Chapter 08 — RPMI 最底层 Driver：Shared Memory Queue

现在暂时跳过 MPXY Core，直接研究它的物理通信 Backend。

这是理解整个系统的另一个重点。

真正的底层驱动位于：

```text
lib/utils/mailbox/fdt_mailbox_rpmi_shmem.c
```

源码约 845 行。

[OpenSBI RPMI Shared Memory Mailbox Driver](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/utils/mailbox/fdt_mailbox_rpmi_shmem.c)

## 8.1 这个 Driver 到底驱动什么硬件？

假设一个 SoC：

```text
Application Processor                  Platform Controller
┌─────────────────────┐               ┌───────────────────┐
│ RISC-V Hart 0..15   │               │ Independent MCU   │
│                     │               │                   │
│ OpenSBI M-mode      │               │ RPMI Server       │
└──────────┬──────────┘               └─────────┬─────────┘
           │                                     │
           │             System Bus              │
           ▼                                     ▼
    ┌─────────────────────────────────────────────────┐
    │ Shared SRAM / Shared Memory                     │
    │                                                 │
    │ Request Queue                                   │
    │ Response Queue                                  │
    └─────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────┐
    │ Doorbell MMIO Register                          │
    └─────────────────────────────────────────────────┘
```

Application Harts 与 Controller 能够访问一片共同的物理内存。

消息不是通过某个 CPU 寄存器直接发送过去，而是：

```text
Write Message into Shared Memory
    ↓
Update Queue Tail
    ↓
Ring Doorbell
    ↓
Remote Controller Reads Queue
```

这是一种经典的 Shared Memory IPC。

## 8.2 RPMI 定义的四种 Queue

当前 Driver 定义：

```c
enum rpmi_queue_idx {
    RPMI_QUEUE_IDX_A2P_REQ = 0,
    RPMI_QUEUE_IDX_P2A_ACK = 1,
    RPMI_QUEUE_IDX_P2A_REQ = 2,
    RPMI_QUEUE_IDX_A2P_ACK = 3,
};
```

其中：

```text
A = Application Processor
P = Platform Microcontroller
```

对应关系：

| Queue | Producer | Consumer | 用途 |
|---|---|---|---|
| A2P_REQ | AP | PuC | AP 发出的请求 |
| P2A_ACK | PuC | AP | PuC 返回的响应 |
| P2A_REQ | PuC | AP | PuC 发出的请求 |
| A2P_ACK | AP | PuC | AP 返回的响应 |

普通 MPXY 同步请求主要使用：

```text
A2P_REQ
P2A_ACK
```

不能把 `P2A_ACK` 简单理解为 AP 内部的中断队列。它是 RPMI Transport 层用于传递响应消息的共享内存队列。

## 8.3 Queue Memory Layout

每个 Queue 由多个固定大小的 Slot 组成。

在 `rpmi_msgprot.h` 中：

```c
#define RPMI_QUEUE_HEAD_SLOT     0
#define RPMI_QUEUE_TAIL_SLOT     1
#define RPMI_QUEUE_HEADER_SLOTS  2
```

假设：

```text
Queue Base = 0x88000000
Queue Size = 4096 bytes
Slot Size  = 64 bytes
```

那么：

```text
0x88000000  Slot 0: Head
0x88000040  Slot 1: Tail
0x88000080  Slot 2: Message Slot 0
0x880000C0  Slot 3: Message Slot 1
...
```

总 Slot 数：

```text
4096 / 64 = 64
```

扣除两个 Header Slot：

```text
num_slots = 62
```

因为环形队列通常预留一个空 Slot 来区分 Full 和 Empty：

```text
Usable Message Slots = 61
```

## 8.4 `smq_queue_ctx`

每个 Shared Memory Queue 在 OpenSBI 中由一个软件对象表示：

```c
struct smq_queue_ctx {
    u32 queue_id;
    u32 num_slots;

    spinlock_t queue_lock;

    enum rpmi_queue_type queue_type;

    volatile le32_t *headptr;
    volatile le32_t *tailptr;
    volatile uint8_t *buffer;

    char name[RPMI_NAME_CHARS_MAX];
};
```

最关键的是这三个指针：

```text
headptr
tailptr
buffer
```

对于刚才的假设地址：

```text
headptr = 0x88000000
tailptr = 0x88000040
buffer  = 0x88000080
```

如果：

```text
Head = 3
Tail = 5
```

说明 Message Slot 3 和 Slot 4 中有待消费的消息。

其物理地址分别是：

```text
Slot 3:
0x88000080 + 3 × 64
= 0x88000140

Slot 4:
0x88000080 + 4 × 64
= 0x88000180
```

## 8.5 Queue Full 和 Queue Empty

Driver 使用传统的 Ring Buffer 算法。

Empty：

```c
head == tail
```

Full：

```c
(tail + 1) % num_slots == head
```

为什么 Full 不能用：

```c
head == tail
```

因为这样就无法区分 Empty。

因此至少保留一个未使用的 Slot。

当前 master 在初始化期间也增加了对过小 Queue 的检查，保证扣除 Head/Tail Header Slot 后还有足够的消息空间。

## 8.6 RPMI Message Header

每一个真实 RPMI Message 都有一个 8 字节 Header。

```c
struct rpmi_message_header {
    le16_t servicegroup_id;
    uint8_t service_id;
    uint8_t flags;
    le16_t datalen;
    le16_t token;
} __packed;
```

Memory Layout：

```text
Byte Offset
  0          1          2          3
┌─────────────────────┬──────────┬──────────┐
│ Service Group ID    │Service ID│ Flags    │
├─────────────────────┼─────────────────────┤
│ Data Length         │ Token               │
├─────────────────────┴─────────────────────┤
│                                           │
│ Payload                                   │
│                                           │
└───────────────────────────────────────────┘
```

例如 RPMI CLOCK GET_RATE：

```text
Service Group ID = 0x0008
Service ID       = 0x08
Flags            = NORMAL_REQUEST = 0
Data Length      = 4
Token            = 0x0025
```

请求：

```text
Clock ID = 3
```

因此对应的 Little-endian 数据为：

```text
Offset 00: 08 00
Offset 02: 08
Offset 03: 00
Offset 04: 04 00
Offset 06: 25 00

Offset 08: 03 00 00 00
```

拼接起来：

```text
08 00 08 00 04 00 25 00 03 00 00 00
```

而在 MPXY Shared Memory 中，最初只有：

```text
03 00 00 00
```

没有 RPMI Header。

**RPMI Header 是 OpenSBI Transport Driver 根据 Channel、Service ID、Message Type 和 Token 自动构建的。**

这也是 RPMI-over-MPXY 规范明确区分协议 Payload 与代理接口的地方。[RISC-V Docs](https://docs.riscv.org/reference/rpmi/rpmi-mpxy.html)

## 8.7 `__smq_tx()`：真正向硬件发送请求

这是整个物理传输路径最重要的函数之一。

```text
__smq_tx()
    |
    +-- Validate transfer
    |
    +-- Check queue full
    |
    +-- Read tail index
    |
    +-- Build RPMI header
    |
    +-- Calculate slot address
    |
    +-- Copy header
    |
    +-- Copy payload
    |
    +-- Memory Barrier
    |
    +-- Advance tail
    |
    +-- Write Doorbell MMIO
```

下面逐层分析。

### 8.7.1 构建 Header

根据实际源码：

```c
header.servicegroup_id =
    cpu_to_le16(service_group_id);

header.service_id =
    args->service_id;

header.flags =
    args->type;

header.datalen =
    cpu_to_le16((u16)xfer->tx_len);

header.token =
    cpu_to_le16((u16)xfer->seq);
```

这里的 `xfer->seq` 是 Mailbox Framework 管理的事务 Sequence，转换为 RPMI Header 中的 16-bit Token。

### 8.7.2 计算 Slot Address

核心操作：

```c
dst = queue->buffer + tail_index * slot_size;
```

假设：

```text
buffer = 0x88000080
tail   = 5
slot_size = 64
```

则：

```text
dst = 0x880001C0
```

等价的教学汇编可以写成：

```asm
/* a0 = Queue Buffer Base */
/* a1 = Tail Index */
/* a2 = Slot Size */

mul t0, a1, a2
add t1, a0, t0
```

如果编译器能够确定 Slot Size 恒为 64，则乘法也可能被优化为：

```asm
slli t0, a1, 6
add  t1, a0, t0
```

不过当前 Driver 的 Slot Size 来自设备树，不能假设实际编译结果一定使用 `slli`。

### 8.7.3 写入 Header 与 Payload

```text
Slot Address
    |
    +-- 8-byte RPMI Header
    |
    +-- Payload
```

当前 Driver 使用 `sbi_memcpy()`，并根据 `tx_endian_words` 处理需要进行字节序转换的字段。

这里的 `tx_endian_words` 很有价值。

它允许部分 OpenSBI 内部 RPMI Client 使用 CPU Native-endian 的 `u32` 结构，再由底层 Driver 转换为 Little-endian。

而 MPXY Client 提供的协议 Payload 本身应当已经按照规范完成编码，因此通用 MPXY 转发路径不需要再次对整个消息进行任意字节序转换。

### 8.7.4 发布 Queue Tail

完成消息写入后：

```c
smp_wmb();
```

然后更新：

```c
*qctx->tailptr = next_tail;
```

最后：

```c
writel(a2p_doorbell_value, &mb_regs->db_reg);
```

这三步构成了 Shared Memory Queue 正确性的核心：

```text
Write message
    ↓
Publish barrier
    ↓
Publish tail
    ↓
Notify remote processor
```

后面 Chapter 09 会深入到实际 Fence 指令。

## 8.8 `__smq_rx()`：如何找到属于当前 Hart 的响应？

假设：

```text
Hart 0 发出请求，Token = 100
Hart 1 发出请求，Token = 101
Hart 2 发出请求，Token = 102
```

远端 Controller 不一定按照请求顺序完成。

可能响应顺序为：

```text
102
100
101
```

因此接收 Driver 不能简单拿到 ACK Queue 的第一个消息就认为是自己的响应。

当前 `__smq_rx()` 会在队列的：

```text
head ... tail
```

之间查找匹配的 Token。

如果找到的响应不在 Head 位置，当前实现会将匹配的 Slot 与 Head Slot 交换。

例如：

```text
Before:

Head
  |
  v
[Token 102] [Token 100] [Token 101]

Hart 0 needs Token 100
```

交换后：

```text
[Token 100] [Token 102] [Token 101]
```

消费 Head：

```text
             Head
               |
               v
[Consumed] [Token 102] [Token 101]
```

因此其他尚未消费的响应仍然留在 Queue 中。

这里正体现了 Token 的作用：

**Token 代表消息事务，而不是 Hart ID。**

同一个 Hart 可以先后产生不同 Token，不同 Hart 也通过同一 Controller 的事务序列分配机制获得 Token。

## 8.9 `smq_tx()` 与 `smq_rx()` 为什么还有一层封装？

底层 `__smq_tx()` 和 `__smq_rx()` 仅处理一次 Queue 操作。

而 `smq_tx()` 和 `smq_rx()` 负责：

```text
Acquire Queue Lock
    ↓
Try TX/RX
    ↓
Release Queue Lock
    ↓
Success?
    |
    +-- Yes: Return
    |
    +-- No: Delay 1 ms
             Retry
```

例如：

```c
do {
    spin_lock(&qctx->queue_lock);

    ret = __smq_rx(...);

    spin_unlock(&qctx->queue_lock);

    if (!ret)
        return 0;

    sbi_timer_mdelay(1);

    rxretry++;
} while (rxretry < xfer->rx_timeout);
```

这表明当前这个 RPMI Shared Memory Driver 的同步响应路径，采用的是 **Polling + Timeout**。

不能因为系统支持 Mailbox Doorbell 或 MSI，就假设这条同步消息路径一定通过接收中断完成。

源码：[RPMI SHMEM Driver：TX/RX Queue，第 157–385 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/utils/mailbox/fdt_mailbox_rpmi_shmem.c#L157-L385)

---

# Chapter 09 — 深入 Atomic、Spinlock 和 RISC-V Memory Barrier

这一章把 MPXY/RPMI Driver 与 RV64 最底层 Memory Model 串联起来。

## 9.1 Per-Hart MPXY Buffer 不等于 Per-Hart RPMI Queue

假设：

```text
Hart 0 --> MPXY Buffer 0
Hart 1 --> MPXY Buffer 1
Hart 2 --> MPXY Buffer 2
```

但是：

```text
Hart 0 ----+
           |
Hart 1 ----+--> Shared A2P Request Queue
           |
Hart 2 ----+
```

虽然每个 Hart 的 MPXY Buffer 不同，但它们可能最终使用同一个物理 RPMI Request Queue。

因此：

```text
MPXY Buffer: Per-Hart
Transport Queue: Potentially Shared
```

Transport Queue 的 Tail 必须同步。

否则：

```text
Hart 0 reads tail = 5
Hart 1 reads tail = 5

Hart 0 writes slot 5
Hart 1 writes slot 5
```

结果导致消息覆盖。

## 9.2 OpenSBI 使用 Ticket Spinlock

当前源码：

```text
lib/sbi/riscv_locks.c
```

其 `spin_lock()` 使用 Ticket Lock 算法。

概念上：

```c
struct ticket_lock {
    uint16_t owner;
    uint16_t next;
};
```

当 Hart 想获得 Lock 时，原子增加 `next`，拿到一个 Ticket。

```text
Hart 0 obtains Ticket 5
Hart 1 obtains Ticket 6
Hart 2 obtains Ticket 7
```

当前：

```text
owner = 5
```

只有 Ticket 5 的 Hart 可以进入 Critical Section。

Hart 0 Unlock 后：

```text
owner = 6
```

Hart 1 获得 Lock。

## 9.3 最底层 AMO 指令

在支持 A/Zaamo 的构建路径中，当前 `spin_lock()` 包含：

```asm
amoadd.w.aqrl
```

它原子地执行：

```text
old = *lock
*lock = old + increment
```

因为 Ticket Lock 中需要同时保存 `owner` 和 `next`，所以通过增加相应高位字段获取新的 Ticket。

对于只采用 Zalrsc 的构建路径，源码也提供：

```asm
lr.w
sc.w
```

形式的原子更新循环。

因此 Queue Lock 并不是普通 C 变量：

```c
while (lock);
lock = 1;
```

而是通过硬件 Atomic Instruction 实现真正的 SMP Mutual Exclusion。

## 9.4 `aq` 与 `rl` 的意义

```asm
amoadd.w.aqrl
```

其中：

```text
aq = Acquire
rl = Release
```

主要作用是约束当前原子操作与前后内存访问之间的顺序。

简单理解：

```text
Acquire:
    后续相关内存操作不能越过 Acquire

Release:
    之前相关内存操作不能越过 Release
```

这对于 Queue Metadata 和 Slot 数据的一致性非常重要。

## 9.5 `smp_wmb()` 的真实汇编

在：

```text
include/sbi/riscv_barrier.h
```

定义：

```c
#define smp_wmb() RISCV_FENCE(w, w)
```

最终执行：

```asm
fence w, w
```

假设没有这条 Fence：

```text
Store Header
Store Payload
Store Tail
```

在弱内存序架构下，远端观察到的顺序可能与程序顺序不同。

例如：

```text
Remote observes new Tail
Remote sees old Payload
```

那么远端认为 Slot 已经有效，但实际上消息尚未完整发布。

因此 Producer 需要：

```asm
/* Store Header and Payload */

fence w, w

/* Store Tail */
```

这条 Fence 约束的是：

```text
Data Store must be ordered before Tail Store
```

## 9.6 Doorbell 的底层汇编

Driver 使用：

```c
writel(value, addr);
```

在 OpenSBI 的：

```text
include/sbi/riscv_io.h
```

最终由：

```asm
fence w,o

sw value, 0(addr)
```

实现关键的访问顺序。

这里：

```text
w = Memory Write
o = Device Output
```

所以：

```asm
fence w,o
```

用于确保之前的 Memory Write 在后续 MMIO Output 之前得到适当排序。

于是完整的 TX 发布顺序可以表示为：

```asm
/* 1. Write shared memory message */

sd ...
sw ...

/* 2. Ensure payload writes precede tail publication */

fence w,w

/* 3. Update queue tail */

sw ...

/* 4. Order memory writes before device output */

fence w,o

/* 5. Ring doorbell register */

sw ...
```

具体寄存器分配以及 Copy Loop 指令由编译器决定，但 Fence 和 MMIO Store 的底层实现可以在源码中直接确认。

## 9.7 Fence 是否等于 Cache Clean？

不是。

这是 RISC-V 与 Arm Cache Maintenance 中都很重要的概念。

| 操作 | 解决的问题 |
|---|---|
| Spinlock | 多执行者互斥 |
| Atomic | 不可分割的状态更新 |
| Fence | 内存访问排序 |
| Cache Clean | 将 Dirty Cache Line 写回 |
| Cache Invalidate | 防止继续使用旧 Cache Line |
| Coherency | 不同 Agent 的数据可见性 |

如果 Application Hart 与 RSS/HSM 是 Cache Non-coherent 的：

```text
Hart Cache contains updated message

RSS sees old DDR content
```

即便 Hart 执行：

```asm
fence w,w
fence w,o
```

也不能自动保证 Dirty Cache Line 已经被写回给 RSS 可见的位置。

因此在真实 SoC 上，需要进一步确认：

- RPMI Transport Shared Memory 是否为 Hardware Coherent Memory。
- 是否使用 Non-cacheable Mapping。
- 是否需要 Zicbom 的 `cbo.clean` / `cbo.inval`。
- RSS/HSM 是否具有自己的 Cache。
- Doorbell 与 Shared Memory 的 System Ordering 由哪个模块保证。

当前这个通用 RPMI SHMEM Driver 不能替所有厂商解决 Non-coherent Transport 的物理一致性问题。

这部分必须结合 SoC 的 Interconnect、PMA、Memory Attribute 和具体驱动设计。

源码：[RISC-V Lock Implementation](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/riscv_locks.c) · [RISC-V Memory Barrier](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/include/sbi/riscv_barrier.h) · [RISC-V MMIO Accessors](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/include/sbi/riscv_io.h)

---

# Chapter 10 — OpenSBI Mailbox Framework

理解底层 Queue Driver 后，再向上看 Mailbox Framework 就容易很多了。

## 10.1 为什么需要 Mailbox Framework？

假设 OpenSBI 未来支持多种 Transport：

```text
Shared Memory + Doorbell

Hardware FIFO

Vendor IPC Controller

其他 Transport
```

如果 MPXY RPMI Driver 直接调用：

```c
rpmi_shmem_mbox_xfer()
```

那么上层和具体物理 Transport 就绑定死了。

因此 OpenSBI 定义了通用 Mailbox 抽象：

```text
mbox_controller
mbox_chan
mbox_xfer
```

## 10.2 三个核心对象

### `struct mbox_controller`

表示一个 Mailbox Transport Controller。

其核心字段包括：

```text
controller.id
controller.max_xfer_len
controller.chan_list
controller.xfer_next_seq

controller.request_chan()
controller.free_chan()
controller.xfer()
controller.get_attribute()
```

这里主要是 Controller 范围内共享的信息。

### `struct mbox_chan`

表示 Controller 暴露的一个逻辑 Channel。

对于 RPMI Driver，Channel 通常绑定一个 RPMI Service Group。

例如：

```text
RPMI BASE Channel

RPMI CLOCK Channel

RPMI MANAGEMENT_MODE Channel
```

### `struct mbox_xfer`

表示一次 Transfer。

包含：

```text
TX Buffer
TX Length
TX Timeout

RX Buffer
RX Length
RX Timeout

Sequence
Protocol-specific Arguments
```

因此：

```text
Controller = Communication resource

Channel = Logical communication endpoint

Transfer = One communication transaction
```

## 10.3 Mailbox Controller 如何关联实际 Driver？

RPMI SHMEM Driver 初始化时，会设置：

```c
mctl->controller.request_chan =
    rpmi_shmem_mbox_request_chan;

mctl->controller.free_chan =
    rpmi_shmem_mbox_free_chan;

mctl->controller.xfer =
    rpmi_shmem_mbox_xfer;

mctl->controller.get_attribute =
    rpmi_shmem_mbox_get_attribute;
```

然后：

```c
mbox_controller_add(&mctl->controller);
```

这是一种典型的 C 语言对象式设计。

```text
Generic Mailbox Framework
       |
       v
mbox_controller
       |
       +-- Function Pointers
                |
                v
          Concrete Driver
```

如果你熟悉 OP-TEE 的 Crypto Driver Framework、Linux Device Driver 或 NuttX Driver Operations，这个设计模式并不陌生。

## 10.4 `container_of()` 如何找到完整 Driver Context？

`struct rpmi_shmem_mbox_controller` 内部嵌入了：

```c
struct mbox_controller controller;
```

因此整体对象可以表示为：

```text
struct rpmi_shmem_mbox_controller
    |
    +-- slot_size
    +-- queue_count
    +-- queue_ctx_tbl[]
    +-- mb_regs
    |
    +-- struct mbox_controller controller
    |
    +-- RPMI version
    +-- BASE Channel
```

当 Framework 只传入：

```c
struct mbox_controller *controller
```

Driver 可以通过：

```c
container_of(controller,
             struct rpmi_shmem_mbox_controller,
             controller)
```

恢复完整的私有对象地址。

其本质：

```c
object_address =
    member_address - offsetof(object_type, member);
```

这也是为什么从 MPXY Core 开始阅读时，会不断遇到 `container_of()`。

OpenSBI 使用结构体嵌入和函数指针实现多层 Driver Abstraction，而不是 C++ 的 Class Inheritance。

## 10.5 `mbox_chan_xfer()` 的核心逻辑

实际代码：

```text
lib/utils/mailbox/mailbox.c
```

该函数主要完成：

```text
Validate channel

Validate controller

Validate transfer size

Allocate sequence number

Call controller->xfer()
```

Sequence 分配采用：

```c
atomic_add_return(&chan->mbox->xfer_next_seq, 1)
```

注意 Sequence Counter 属于 Controller。

这意味着同一个 Controller 下，不同 Channel、不同 Hart 的 Transfer 可以使用同一个原子递增的事务编号来源。

但 RPMI Header 的 Token 只有 16-bit，因此最终存在回绕问题。

在系统设计时，仍需要考虑：

```text
Token Wraparound
Outstanding Requests
Late Responses
Timeout Recovery
```

不能把无限增长的 Software Sequence 直接等同于无限不重复的 Wire Token。

## 10.6 Controller xfer 如何选择 Queue？

`rpmi_shmem_mbox_xfer()` 会根据：

```c
args->type
args->flags
```

决定使用哪个 Queue。

| Message Type | TX Queue | RX Queue |
|---|---|---|
| Normal Request，等待 ACK | A2P_REQ | P2A_ACK |
| Posted Request | A2P_REQ | 无 |
| Receive Remote Request | 无 | P2A_REQ |
| Send ACK | A2P_ACK | 无 |

普通 MPXY FID 5：

```text
rpmi_shmem_mbox_xfer()
    |
    +-- smq_tx(A2P_REQ)
    |
    +-- smq_rx(P2A_ACK)
```

普通 MPXY FID 6：

```text
rpmi_shmem_mbox_xfer()
    |
    +-- smq_tx(A2P_REQ)
```

不等待远端业务 ACK。

源码：[OpenSBI Generic Mailbox Framework](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/utils/mailbox/mailbox.c)

---

# Chapter 11 — RPMI MPXY Protocol Driver

现在向上进入：

```text
lib/utils/mpxy/fdt_mpxy_rpmi.c
```

它是连接 Generic MPXY Framework 与 RPMI Mailbox Framework 的桥梁。

## 11.1 `struct mpxy_rpmi`

其核心对象包含：

```c
struct mpxy_rpmi {
    struct mbox_chan *chan;

    const struct mpxy_rpmi_data *data;

    struct mpxy_rpmi_channel_attrs msgprot_attrs;

    struct sbi_mpxy_channel channel;

    void *group_context;
};
```

这个结构同时关联两个 Framework：

```text
MPXY Framework
       |
       v
struct sbi_mpxy_channel
       |
       | embedded in
       v
struct mpxy_rpmi
       |
       +-- RPMI Service Group Data
       +-- Group-specific Context
       +-- struct mbox_chan *
                  |
                  v
            Mailbox Framework
```

这就是整个 MPXY/RPMI 软件对象模型中最关键的一个连接点。

## 11.2 三种 Channel 不要混淆

| 对象 | 所属层 | 主要作用 |
|---|---|---|
| `sbi_mpxy_channel` | SBI MPXY | Supervisor 可见的逻辑服务 |
| `mpxy_rpmi` | RPMI Proxy | 将 MPXY Message 转换为 RPMI Transfer |
| `mbox_chan` | Mailbox | 绑定具体 Transport 和 Service Group |

例如：

```text
MPXY Channel ID = 0x10

RPMI Service Group = CLOCK = 0x0008

Mailbox Channel Argument = 0x0008
```

这个例子中，后两者恰好使用相同的 Service Group ID，但 MPXY Channel ID 是独立的。

## 11.3 `struct mpxy_rpmi_data`

它是一个 Service Group Driver 的静态描述。

主要包含：

```text
servicegrp_id
num_services
service_data

setup_group()
cleanup_group()

get_attribute_group()
xfer_group()
```

例如 RPMI CLOCK Driver：

```c
static const struct mpxy_rpmi_data clock_data = {
    .servicegrp_id = RPMI_SRVGRP_CLOCK,
    .num_services = RPMI_CLOCK_SRV_MAX_COUNT,
    .service_data = clock_services,
};
```

注意 CLOCK Driver 没有定义复杂的 `xfer_group()`。

这意味着多数 CLOCK 请求可以直接进入标准 Mailbox Transfer。

## 11.4 为什么还有 Service Table？

例如 `GET_RATE`：

```text
Request Size  = 4 bytes
Response Size = 12 bytes
```

对应真实 RPMI 结构：

```c
struct rpmi_clock_get_rate_req {
    u32 clock_id;
};

struct rpmi_clock_get_rate_resp {
    s32 status;
    u32 clock_rate_low;
    u32 clock_rate_high;
};
```

CLOCK Driver 会在 Service Table 中描述这些大小约束。

因此 Generic MPXY RPMI Driver 不需要硬编码：

```c
if (group == CLOCK && service == GET_RATE)
    ...
```

它可以统一根据 Service Descriptor 验证：

```c
if (tx_len < srv->min_tx_len ||
    tx_len > srv->max_tx_len)
    return error;
```

这种设计具有非常好的扩展性。

新增一个 Service Group，主要增加：

```text
Service Table
Protocol-specific Attribute
Optional Service-specific Hooks
FDT Match Entry
```

不需要修改 SBI MPXY ECALL Dispatcher。

## 11.5 `__mpxy_send_message()`

这是 Protocol Adapter 的核心函数。

完整流程：

```text
__mpxy_send_message()
    |
    +-- container_of(channel)
    |
    +-- Find RPMI service by message_id
    |
    +-- Validate request length
    |
    +-- Calculate receive size
    |
    +-- Initialize rpmi_message_args
    |
    +-- Initialize mbox_xfer
    |
    +-- Group-specific xfer callback?
    |       |
    |       +-- Yes --> data->xfer_group()
    |       |
    |       +-- No  --> mbox_chan_xfer()
    |
    +-- Return actual response length
```

关键关系：

```c
args.service_id = srv->id;
```

而 Service Group 来自绑定的 RPMI Channel。

这再次解释了为什么 S-mode 不需要在每次 MPXY ECALL 中都传递 RPMI Service Group ID。

Service Group 已经包含在 Channel 的配置里。

## 11.6 RPMI Service Driver 不一定需要物理 Mailbox

这是最新 master 中非常重要的设计。

在 `__mpxy_rpmi_init()` 中：

```c
if (!chan &&
    (!data->get_attribute_group || !data->xfer_group))
    return SBI_EINVAL;
```

这个检查意味着：

如果不存在实际 Mailbox Channel，那么 Backend 必须提供：

```text
get_attribute_group()
xfer_group()
```

用来替代 Mailbox 实现。

因此：

```text
RPMI-over-MPXY
```

并不必然意味着：

```text
RPMI-over-Physical-Mailbox
```

完全可以是：

```text
RPMI-over-MPXY
       |
       v
OpenSBI Software Backend
       |
       v
Inter-Domain Context Switch
```

最新的 Domain Bridge 就是基于这个设计扩展出来的。

源码：[fdt_mpxy_rpmi.c：RPMI Channel 与 Transfer Adapter](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/utils/mpxy/fdt_mpxy_rpmi.c)

---

# Chapter 12 — 从 Device Tree 到 Driver 初始化

现在研究整个 MPXY Driver 是如何被创建出来的。

## 12.1 为什么看不到传统意义上的 Driver Probe 入口？

OpenSBI 使用自己的 FDT Driver Framework。

例如：

```c
const struct fdt_driver fdt_mpxy_rpmi_clock = {
    .match_table = clock_match,
    .init = fdt_mpxy_rpmi_init,
};
```

其中 Match Table：

```c
{
    .compatible = "riscv,rpmi-mpxy-clock",
    .data = &clock_data,
}
```

当 Platform Device Tree 中出现匹配的 `compatible`，就能够调用对应 Driver 的 Init Callback。

## 12.2 一个示意 Device Tree

下面的 DTS 仅用于说明对象绑定关系，地址、节点布局及 Queue 数量需根据具体 SoC 的正式 DTS 和 Binding 调整。

```dts
rpmi_mbox: mailbox@88000000 {
    compatible = "riscv,rpmi-shmem-mbox";

    #mbox-cells = <1>;

    riscv,slot-size = <64>;

    reg = <
        0x0 0x88000000 0x0 0x1000
        0x0 0x88001000 0x0 0x1000
        0x0 0x89000000 0x0 0x1000
    >;

    reg-names =
        "a2p-req",
        "p2a-ack",
        "a2p-doorbell";
};

clock-proxy {
    compatible = "riscv,rpmi-mpxy-clock";

    mboxes = <&rpmi_mbox 0x0008>;

    riscv,sbi-mpxy-channel-id = <0x10>;

    riscv,domain = <&linux_domain>;
};
```

这里有三个不同的标识：

```text
&rpmi_mbox
```

表示 Device Tree 中的 Mailbox Controller。

```text
0x0008
```

表示 Mailbox Channel 对应的 RPMI CLOCK Service Group。

```text
0x10
```

表示 Supervisor 所见的 MPXY Channel ID。

`riscv,domain` 则决定 MPXY Channel 的 Owner Domain。

## 12.3 完整 Cold Boot 初始化流程

在当前 OpenSBI：

```text
lib/sbi/sbi_init.c
```

可以看到关键初始化顺序：

```text
init_coldboot()
    |
    +-- Domain Framework Init
    |
    +-- Hart / IRQ / Timer Infrastructure
    |
    +-- SBI MPXY Init
    |      |
    |      +-- Register MPXY Domain State
    |      |
    |      +-- Platform MPXY Init
    |
    +-- Domain Finalize
    |
    +-- Platform Final Init
    |
    +-- SSE Init
    |
    +-- ECALL Extension Init
    |
    +-- Domain Startup
    |
    +-- Hart Protection Configure
```

这是当前版本的实际关键顺序，省略了与 MPXY 无直接关系的其他初始化步骤。

MPXY 的初始化发生在 Domain Finalize 之前。

这产生了一个非常有意思的问题：

**如果 MPXY Driver Probe 时，目标 Domain 尚未创建，该如何绑定 `owner_domain`？**

## 12.4 `generic_mpxy_init()`

Generic Platform 实现：

```c
generic_mpxy_init()
```

调用：

```c
fdt_mpxy_init(fdt);
```

然后：

```c
fdt_driver_init_all(fdt, fdt_mpxy_drivers);
```

这里的 `fdt_mpxy_drivers[]` 是编译期间生成的 Driver Table。

相关文件：

```text
lib/utils/mpxy/Kconfig
lib/utils/mpxy/objects.mk
lib/utils/mpxy/fdt_mpxy_drivers.carray
```

所以一个 MPXY Driver 能够被 Probe，需要同时满足：

```text
Kconfig enabled
       +
Object included
       +
Driver table registered
       +
FDT compatible matched
```

缺少任何一个条件都可能导致相应 Channel 不存在。

## 12.5 Mailbox Controller 的 Lazy Initialization

当 RPMI MPXY Driver 处理：

```text
mboxes = <&rpmi_mbox 0x0008>;
```

会调用：

```c
fdt_mailbox_request_chan(...)
```

内部先解析：

```text
mboxes
#mbox-cells
```

获得目标 Mailbox Controller 的 FDT Node Offset 和 Channel Arguments。

然后查找 Controller：

```text
mbox_controller_find(nodeoff)
```

如果 Controller 尚未注册，则执行：

```c
fdt_driver_init_by_offset(
    fdt,
    nodeoff,
    fdt_mailbox_drivers);
```

也就是说，Mailbox Controller 可以在 Client 第一次申请 Channel 时被初始化。

完整调用链：

```text
fdt_mpxy_rpmi_init()
    |
    v
fdt_mailbox_request_chan()
    |
    v
fdt_mbox_controller_find()
    |
    +-- Controller already exists?
    |
    +-- No:
          |
          v
       fdt_driver_init_by_offset()
          |
          v
       rpmi_shmem_mbox_init()
```

这种设计可以减少对全局固定初始化顺序的依赖。

## 12.6 RPMI Mailbox Driver 初始化

`rpmi_shmem_mbox_init()` 的主要步骤：

```text
Allocate Driver Context
    ↓
Parse FDT Transport
    ↓
Set up Queue Pointers
    ↓
Set up Doorbell Address
    ↓
Register Mailbox Controller
    ↓
Request RPMI BASE Channel
    ↓
Query RPMI Version
    ↓
Query Implementation ID
    ↓
Query Implementation Version
    ↓
Query BASE Attributes
    ↓
Verify M-mode RPMI Context
```

注意最后一步。

当前 OpenSBI RPMI SHMEM Driver 明确要求使用适合 M-mode 的 RPMI Transport Context。

这与 MPXY 的原始设计动机相匹配：

```text
M-mode owns RPMI transport

S-mode accesses selected services through MPXY
```

## 12.7 Mailbox 申请 CLOCK Channel 时会发生什么？

`rpmi_shmem_mbox_request_chan()` 会通过 RPMI BASE Service：

```text
PROBE_SERVICE_GROUP
```

确认远端 Controller 是否支持 CLOCK Group。

如果：

```text
远端不支持 CLOCK Group
```

那么即使 Device Tree 中配置了：

```dts
compatible = "riscv,rpmi-mpxy-clock";
```

也不应该认为 CLOCK MPXY Channel 已经可以使用。

因为 FDT 描述的是平台期望的连接关系，Remote Service Probe 才能确认实际服务是否存在。

## 12.8 Domain 尚未创建时怎么办？

当前 master 采用 Domain Notifier 机制。

如果：

```c
dom = sbi_domain_find_by_name(dom_name);
```

找不到目标 Domain：

```text
__mpxy_rpmi_defer_init()
```

会记录：

```text
RPMI Driver Data
Mailbox Channel
MPXY Channel ID
Target Domain Name
```

并注册：

```c
sbi_domain_register_notifier(...)
```

等待：

```text
SBI_DOMAIN_NOTIFY_EVENT_REGISTER
```

当对应 Domain 完成注册时，Notifier Callback 再执行：

```c
__mpxy_rpmi_init(...)
```

最终完成 Channel Registration。

```text
MPXY Driver Probe
       |
       v
Find Owner Domain
       |
       +-- Exists
       |      |
       |      v
       |   Register Channel
       |
       +-- Not exists
              |
              v
          Save Deferred Context
              |
              v
          Register Domain Notifier
              |
              v
          Domain Created
              |
              v
          Register Channel
```

这是解决复杂 Firmware 初始化依赖的一个非常实用的设计模式。

## 12.9 最新 master 的一个重要变化：MPXY Extension 无条件注册

这一点需要更新我们上一次讨论中的结论。

之前版本中：

```c
if (!sbi_mpxy_channel_available())
    return 0;
```

可能用于决定是否注册 MPXY Extension。

但是本次固定的 master 中，`sbi_ecall_mpxy_register_extensions()` 已经改成：

```c
return sbi_ecall_register_extension(&ecall_mpxy);
```

也就是在该 Extension 被编译纳入的前提下，无条件注册。

因此：

```text
SBI Base Probe MPXY = 1
```

只能说明：

```text
MPXY Extension Handler exists
```

不代表：

```text
当前 Domain 一定拥有可使用的 MPXY Channel
```

Supervisor 还必须执行：

```text
GET_SHMEM_SIZE
SET_SHMEM
GET_CHANNEL_IDS
```

判断当前是否真正存在可用 Channel。

这是阅读最新 master 时非常容易与历史版本混淆的一点。

源码：[最新 MPXY ECALL Registration](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_ecall_mpxy.c) · [OpenSBI Cold Boot Initialization](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_init.c#L360-L462)

---

# Chapter 13 — 最终回到 `sbi_mpxy.c`

现在具备了前面所有知识，再看 MPXY Core Framework，就会发现它实际上相当清晰。

## 13.1 MPXY Channel Registry

当前实现使用：

```c
static SBI_LIST_HEAD(mpxy_channel_list);
```

也就是说，OpenSBI 内部维护一个全局 Channel Linked List。

每个 Channel 包含：

```text
channel_id
owner_domain
attrs
callbacks
```

例如：

```text
Global MPXY Channel List

Channel 0x10
    Owner = Linux Domain
    Protocol = RPMI
    Group = CLOCK

Channel 0x11
    Owner = Linux Domain
    Protocol = RPMI
    Group = DEVICE_POWER

Channel 0x20
    Owner = OP-TEE Domain
    Protocol = RPMI
    Group = MANAGEMENT_MODE
```

注意当前版本注册时使用：

```c
sbi_mpxy_find_channel_any(channel->channel_id)
```

检查重复 ID。

因此：

**当前 OpenSBI 要求已注册 MPXY Channel ID 在全局 Registry 中唯一，而不仅仅是在单个 Domain 内唯一。**

即使两个 Channel 属于不同 Domain，也不能直接复用同一个 Channel ID。

## 13.2 Channel Visibility

最核心的权限判断只有：

```c
return channel->owner_domain == dom;
```

但是这行代码背后依赖前面分析的整个 Domain Identity Infrastructure。

例如：

```text
Current Hart = 0
Current Domain = Linux
```

请求：

```text
Channel ID = 0x20
```

查找结果：

```text
ID matches

Owner = OP-TEE

Current Domain = Linux

Visibility = false
```

最终返回：

```text
SBI_ERR_NOT_SUPPORTED
```

它不会因为 Channel ID 在全局 List 中存在，就允许访问。

## 13.3 Channel Capability 是如何生成的？

注册 Channel 时：

```c
mpxy_std_attrs_init(channel);
```

根据 Callback 是否存在，生成 Capability Bits。

例如：

```text
send_message_with_response != NULL
    --> SEND_WITH_RESPONSE Capability

send_message_without_response != NULL
    --> SEND_WITHOUT_RESPONSE Capability

get_notification_events != NULL
    --> Notification Capability
```

如果具备 Notification Callback，才继续判断 MSI/SSE 等通知能力。

因此 Capability 很大程度上反映了 Backend Driver 实际注册的 Operations。

## 13.4 `GET_CHANNEL_IDS`

返回数据存放在 MPXY Shared Memory：

```text
Offset 0x00: remaining
Offset 0x04: returned
Offset 0x08: channel_id[0]
Offset 0x0C: channel_id[1]
...
```

假设当前 Linux Domain 只拥有：

```text
0x10
0x11
```

则：

```text
remaining = 0
returned  = 2
channels  = [0x10, 0x11]
```

即使 OP-TEE 的 `0x20` 存在于全局 Channel List，也不会出现在 Linux 的枚举结果中。

`start_index` 是当前 Domain 可见 Channel 集合中的索引，并不是 Channel ID。

## 13.5 `READ_ATTRIBUTES`

Attribute 分成两类：

```text
Standard MPXY Attributes
```

和：

```text
Message Protocol-specific Attributes
```

当前实现通过 Attribute ID 的最高位区分：

```text
Bit 31 = 0 --> Standard Attribute
Bit 31 = 1 --> Protocol Attribute
```

对于标准 Attribute，MPXY Core 自己从：

```c
channel->attrs
```

中读取。

对于 RPMI Attribute，则通过：

```c
channel->read_attributes()
```

进入 Protocol Driver。

例如：

```text
Attribute 0x00000000
    --> Protocol ID

Attribute 0x80000000
    --> RPMI Service Group ID
```

这解释了为什么 `struct sbi_mpxy_channel_attrs` 中会有一组 `_Static_assert`，用于保证结构体字段 Offset 与规范定义的 Attribute ID 对应。

这样就可以将连续的 Attribute 字段按 Word 读取并转换成 Little-endian。

## 13.6 `sbi_mpxy_send_message()`：逐步精确理解

终于来到主函数。

当前 master 位于：

[lib/sbi/sbi_mpxy.c，第 724–785 行](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_mpxy.c#L724-L785)

### Step 1：获取 Runtime Identity

```c
struct mpxy_state *ms =
    sbi_domain_mpxy_state_thishart_ptr();

struct sbi_domain *dom =
    sbi_domain_thishart_ptr();
```

现在我们已经知道这两行代码意味着：

```text
Hardware Hart
    ↓
mscratch
    ↓
Hart Index
    ↓
Current Domain
    ↓
Domain-specific Hart State
```

### Step 2：检查 Shared Memory

```c
if (!mpxy_shmem_enabled(ms))
    return SBI_ERR_NO_SHMEM;
```

说明这个调用必须使用当前 Domain、当前 Hart 已注册的 Buffer。

### Step 3：查找 Channel

```c
channel = mpxy_find_channel(channel_id, dom);
```

检查 Channel ID 和 Owner Domain。

### Step 4：检查发送模式

```c
if (resp_data_len &&
    !channel->send_message_with_response)
    return SBI_ERR_NOT_SUPPORTED;
```

如果没有 Response Length Pointer，则检查不等待响应的 Callback。

因此发送模式不是通过单独的 Channel 类型实现，而是根据 FID 分发时传入的参数和已注册 Callback 决定。

### Step 5：检查 Message Length

必须同时满足：

```text
message_len <= mpxy_shmem_size

message_len <= channel->attrs.msg_data_maxlen
```

例如：

```text
MPXY Shmem Size = 4096

RPMI Slot Size = 64
RPMI Header Size = 8

Channel Max Payload = 56
```

虽然 MPXY Buffer 有 4096 字节，但如果发送 100 字节，依然需要拒绝。

因为物理 Transport Slot 只能容纳 56 字节 Payload。

### Step 6：建立临时授权

```c
shmem_base = hart_shmem_base(ms);
```

然后：

```c
sbi_hart_protection_temp_map_range(...)
```

在 Smepmp 平台上可能实际修改 PMP Entry 0。

### Step 7：调用 Backend Callback

同步响应路径中：

```text
Request Buffer  = shmem_base

Response Buffer = shmem_base
```

也就是说：

**MPXY 使用同一个共享缓冲区原地复用 Request 和 Response。**

在 Callback 执行过程中：

```text
Before:

MPXY Shmem
+----------------------+
| Request              |
+----------------------+

After:

MPXY Shmem
+----------------------+
| Response             |
+----------------------+
```

因此 Backend 必须确保 Request 数据已经完成消费后，才能覆盖这片内存。

标准 RPMI Mailbox 路径通过先复制 Request 到 Transport Queue，再从 ACK Queue 复制 Response，天然符合这一模型。

### Step 8：释放临时授权

```c
sbi_hart_protection_temp_unmap_range(...)
```

### Step 9：处理错误与返回长度

当前实现对 Backend 返回错误进行归一化：

```text
Timeout --> SBI_ERR_TIMEOUT

IO Error --> SBI_ERR_IO

Other backend errors --> SBI_ERR_FAILED
```

因此需要注意：

如果 Channel 不存在，MPXY Core 可以直接返回 `NOT_SUPPORTED`。

但是如果 Channel 存在，而 RPMI Backend 不支持某个 Service ID，其内部错误最终可能被 MPXY Core 映射为 `FAILED`。

这两个问题在调试时必须区分。

最后，还会检查实际响应长度是否超过 Shared Memory 和 Channel 最大长度。

整个函数到这里结束。

---

# Chapter 14 — 完整端到端实验：一次 RPMI CLOCK GET_RATE

现在我们选择一个真实定义的 RPMI Service，把所有层串起来。

## 14.1 实验条件

假设：

| 参数 | 数值 |
|---|---|
| Hardware Hart ID | 8 |
| Hart Index | 2 |
| Current Domain | Linux |
| MPXY Channel ID | `0x10` |
| RPMI Service Group | CLOCK，`0x0008` |
| RPMI Service ID | GET_RATE，`0x08` |
| Clock ID | 3 |
| MPXY Shared Memory | `0x80400000` |
| RPMI Request Queue | `0x88000000` |
| RPMI ACK Queue | `0x88001000` |
| RPMI Slot Size | 64 bytes |
| Doorbell | `0x89000000` |

地址与 Channel 编号均为教学假设。

## 14.2 S-mode 准备 Request

```c
uint32_t clock_id = 3;

memcpy(mpxy_shmem, &clock_id, sizeof(clock_id));
```

假设 RV64 Little-endian：

```text
PA 0x80400000:

03 00 00 00
```

然后：

```asm
li a0, 0x10
li a1, 0x08
li a2, 4

li a6, 5
li a7, 0x4d505859

ecall
```

## 14.3 进入 M-mode

```text
mcause = 9

mepc = ECALL Instruction Address

mstatus.MPP = S

pc = mtvec
```

OpenSBI：

```text
_trap_handler
    ↓
Save Trap Context
    ↓
sbi_trap_handler()
    ↓
sbi_ecall_handler()
    ↓
sbi_ecall_mpxy_handler()
```

## 14.4 获取 MPXY State

```text
mscratch
    |
    v
Hart Scratch
    |
    +-- hartindex = 2
    |
    +-- current domain = Linux
```

最终查到：

```text
Linux Domain
   |
   +-- MPXY State[2]
          |
          +-- shmem = 0x80400000
```

## 14.5 查找 Channel

```text
Channel 0x10
    |
    +-- Owner Domain = Linux
    +-- Protocol = RPMI
    +-- Service Group = CLOCK
```

权限检查通过。

## 14.6 Backend 构造 Transfer

进入：

```text
mpxy_send_message_withresp()
    ↓
__mpxy_send_message()
```

检查：

```text
Service = GET_RATE

Request length = 4

Response max length = 12
```

构造：

```text
rpmi_message_args
    |
    +-- type = NORMAL_REQUEST
    +-- service_id = 0x08

mbox_xfer
    |
    +-- tx = 0x80400000
    +-- tx_len = 4
    +-- rx = 0x80400000
    +-- rx_len = 12
```

## 14.7 Mailbox 分配 Sequence

进入：

```c
mbox_chan_xfer()
```

假设分配：

```text
xfer->seq = 0x25
```

随后：

```text
controller->xfer()
    ↓
rpmi_shmem_mbox_xfer()
    ↓
smq_tx()
    ↓
__smq_tx()
```

## 14.8 写入物理 Request Queue

假设：

```text
Tail = 5
```

则 Slot Address：

```text
0x88000080 + 5 × 64
= 0x880001C0
```

实际写入：

```text
08 00 08 00 04 00 25 00
03 00 00 00
```

执行：

```asm
fence w,w
```

更新 Tail：

```text
Tail = 6
```

执行：

```asm
fence w,o
```

写 Doorbell：

```text
MMIO[0x89000000] = 1
```

这就是这次 MPXY ECALL 最终产生的实际硬件行为。

## 14.9 远端 Controller 执行 CLOCK GET_RATE

假设返回：

```text
STATUS = 0
RATE = 500000000 Hz
```

换算为：

```text
500000000 = 0x1DCD6500
```

RPMI Response Payload：

```text
00 00 00 00

00 65 CD 1D

00 00 00 00
```

响应 Message Header 中：

```text
Service Group = CLOCK
Service ID = GET_RATE
Message Type = ACK
Token = 0x25
Data Length = 12
```

写入 P2A_ACK Queue。

## 14.10 OpenSBI 接收

```text
smq_rx()
    |
    v
__smq_rx()
    |
    +-- Find Token 0x25
    +-- Copy response payload
    +-- Advance ACK Queue Head
```

Response 被复制到：

```text
0x80400000
```

因此原始 Request 被覆盖。

最终：

```text
MPXY Shmem:

00 00 00 00 00 65 CD 1D 00 00 00 00
```

## 14.11 返回 S-mode

```text
args.rx_data_len = 12
```

一路返回：

```text
Mailbox Framework
    ↓
RPMI Protocol Adapter
    ↓
MPXY Core
    ↓
SBI ECALL Handler
```

Trap Context 被设置为：

```text
a0 = 0
a1 = 12
mepc = original_mepc + 4
```

最终：

```asm
mret
```

S-mode 解析响应：

```c
status = response[0];

rate = ((uint64_t)response[2] << 32) |
       response[1];
```

得到：

```text
SBI Result    = SUCCESS
Response Size = 12 bytes

RPMI Status   = SUCCESS
Clock Rate    = 500000000 Hz
```

## 14.12 完整时序图

```text
S-mode         OpenSBI       MPXY/RPMI      Mailbox        PuC
  |               |               |             |           |
  | Write Shmem   |               |             |           |
  |               |               |             |           |
  |--- ECALL ---->|               |             |           |
  |               | Save Context  |             |           |
  |               |-------------->|             |           |
  |               |               | Find Domain |           |
  |               |               | Find Channel|           |
  |               |               | Map SHMEM   |           |
  |               |               |------------>|           |
  |               |               |             | TX Queue  |
  |               |               |             | Fence     |
  |               |               |             | Doorbell  |
  |               |               |             |---------->|
  |               |               |             |           |
  |               |               |             |  Poll ACK |
  |               |               |             |           |
  |               |               |             |<----------|
  |               |               |             | Match Token
  |               |               |<------------|           |
  |               |               | Unmap SHMEM |           |
  |               |<--------------|             |           |
  |               | Restore Context            |           |
  |<--- MRET -----|               |             |           |
  |               |               |             |           |
  | Read Response |               |             |           |
```

这是普通 External RPMI Transport 的完整主路径。

---

# Chapter 15 — 最新 master 的 Inter-Domain MPXY Bridge

这是本篇最值得联系 OP-TEE 和 Secure Domain 的部分。

## 15.1 为什么需要 MPXY Bridge？

传统 RPMI MPXY：

```text
Linux
    ↓
OpenSBI
    ↓
Mailbox
    ↓
External MCU
```

但有些安全服务并不运行在独立 MCU 上，而是运行在同一个 Application Processor 的受保护 S-mode Domain 中。

例如：

```text
Linux REE Domain

Standalone MM Trusted Domain
```

两者共享同一组物理 Hart，但在不同时间运行。

于是需要：

```text
Linux
    ↓
OpenSBI MPXY
    ↓
Switch Domain
    ↓
Trusted Firmware
```

在本次分析的 master 中，已经存在真实的 Inter-Domain Bridge Driver。

相关源码：

```text
lib/utils/mpxy/fdt_mpxy_rpmi_bridge.c

lib/utils/mpxy/fdt_mpxy_rpmi_bridge_mm.c

lib/sbi/sbi_domain_context.c

docs/domain_bridge.md
```

## 15.2 Bridge 的两端使用不同 Channel

```text
Source Domain                     Destination Domain

Linux                             Trusted MM
  |                                   |
  | Source Channel                    | Destination Channel
  | ID = 0x1                          | ID = 0x2
  |                                   |
  +----------- OpenSBI Bridge --------+
```

例如 Source Channel 使用：

```text
RPMI MANAGEMENT_MODE
```

Destination Channel 使用：

```text
RPMI REQUEST_FORWARD
```

当前 OpenSBI Header 中：

```text
MANAGEMENT_MODE = 0x000B

REQUEST_FORWARD = 0x000D
```

这里 Destination 并不是直接使用 Source 的 Channel ID。

两端分别拥有自己的 Channel、Domain Owner 和 MPXY Shared Memory。

## 15.3 Device Tree 描述

当前 OpenSBI 的 `docs/domain_bridge.md` 给出了 Bridge Binding。

针对 MM Source 的简化形式：

```dts
bridge0: untrusted-to-trusted-bridge {
    compatible = "opensbi,rpmi-mpxy-reqfwd-bridge";

    riscv,domain = <&trusted_domain>;

    opensbi,destination-channel-id = <0x2>;

    source0 {
        compatible = "opensbi,rpmi-mpxy-reqfwd-mm";

        riscv,domain = <&linux_domain>;

        opensbi,source-channel-id = <0x1>;
    };
};
```

该 Bridge 的设计允许：

```text
Multiple Source Domains
        |
        v
One Destination Domain
```

当前文档要求 Source 与 Destination Domain 具有相同的 `possible_harts` 集合。

这也是为什么它属于 Same-Hart Domain Switching 类型的设计，而不是默认把消息发送到另一个专用 Hart。

源码：[OpenSBI Domain Bridge 官方文档](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/docs/domain_bridge.md)

## 15.4 Bridge 内部对象

主要结构：

```text
struct mpxy_bridge
    |
    +-- Destination Endpoint
    |
    +-- Source Endpoint Array
    |
    +-- Source Count
    |
    +-- Per-Hart Slot Store
```

其中：

```text
struct mpxy_bridge_hart_slot
    |
    +-- active_source
    |
    +-- source contexts
    |
    +-- destination response context
```

这个 Per-Hart Bridge Slot 是另一个独立的软件状态。

不要与前面介绍的：

```text
struct mpxy_state
```

混淆。

| State | 管理内容 |
|---|---|
| `mpxy_state` | 当前 Domain/Hart 的 MPXY Shared Memory 注册信息 |
| `hart_context` | 当前 Domain/Hart 的执行 Context |
| `mpxy_bridge_hart_slot` | 当前 Hart 上的 Bridge 事务 |

## 15.5 Source 发送请求

Source 执行：

```text
MPXY SEND_MSG_WITH_RESP
```

依然经过 Generic MPXY Core。

但 Backend 不是：

```c
mbox_chan_xfer()
```

而是：

```c
bridge_rpmi_xfer_group()
```

进一步进入：

```c
bridge_send_message_with_response()
```

它主要保存：

```text
Source Message Buffer

Source Message Length

Source Response Buffer

Source Response Buffer Size

RPMI Header

Transaction State
```

随后根据当前 Hart 找到相应 Bridge Slot。

源码：

```c
u32 hartindex = current_hartindex();

*slot = &br->store.slots[hartindex];
```

这再次说明 Bridge 是按当前物理 Hart 跟踪通信状态的。

## 15.6 Domain Switch 的真正入口

Bridge 中的关键函数：

```c
bridge_switch_domain()
```

逻辑非常简洁：

```c
if (channel == destination_channel)
    sbi_domain_context_exit();
else
    sbi_domain_context_enter(destination_domain);
```

这两行代码背后却是整个 RISC-V Secure Domain Context Switching。

---

## 15.7 `sbi_domain_context_enter()`

源码：

```text
lib/sbi/sbi_domain_context.c
```

首先检查：

```text
Target Domain exists?

Target Domain != Current Domain?

Current Hart belongs to target possible_harts?
```

然后取得：

```text
Current Hart Context

Target Hart Context
```

如果尚未初始化相应 Context，则为当前 Hart 创建允许使用的 Domain Context。

随后：

```c
dom_ctx->prev_ctx = ctx;
```

记录调用来源。

最后进入：

```c
switch_to_next_domain_context(ctx, dom_ctx);
```

## 15.8 Domain Switch 到底保存哪些 Context？

当前 `struct hart_context` 包含：

```text
Trap Context

sstatus
sie
stvec
sscratch
sepc
scause
stval
sip
satp
scounteren
senvcfg

Additional Supervisor State

Hypervisor Context

Floating Point Context

Vector Context

Domain Pointer

Previous Context

Initialization State
```

这说明当前 OpenSBI Domain Context 并不只是简单保存：

```text
a0 ... a7
```

它需要保存更完整的 Supervisor Execution Environment。

## 15.9 Step 1：修改 Hart-to-Domain Assignment

```c
sbi_update_hartindex_to_domain(
    hartindex,
    target_dom);
```

这一步会更新：

```text
Scratch 中的 Current Domain Pointer

Current Domain assigned_harts

Target Domain assigned_harts
```

例如：

```text
Before:

Hart 0 --> Linux

After:

Hart 0 --> Trusted Domain
```

一旦 Assignment 修改，后续：

```c
sbi_domain_thishart_ptr()
```

就会返回 Trusted Domain。

## 15.10 Step 2：切换 Supervisor CSR

源码使用大量：

```c
ctx->satp =
    csr_swap(CSR_SATP, dom_ctx->satp);
```

以及：

```c
ctx->stvec =
    csr_swap(CSR_STVEC, dom_ctx->stvec);
```

`csr_swap()` 底层本质上就是 CSR Read-and-Write。

例如：

```asm
csrrw t0, satp, t1
```

其中：

```text
t1 = Target Domain SATP
t0 = Previous Domain SATP
```

所以一次指令同时完成：

```text
Save old SATP

Restore new SATP
```

Domain Switching 需要处理一系列 Supervisor CSR：

```text
sstatus
sie
stvec
sscratch
sepc
scause
stval
sip
satp
```

如果硬件支持 H Extension，当前 master 还保存恢复相应 Hypervisor 和 VS-mode Context。

对于 F/D/V Extension，则通过相关保存恢复函数处理 FP 和 Vector Context。

这部分已经远远超出普通 MPXY Message Passing 的范围。

## 15.11 Step 3：替换 Trap Context

这一点特别重要。

当前代码：

```c
trap_ctx = sbi_trap_get_context(scratch);

sbi_memcpy(&ctx->trap_ctx,
           trap_ctx,
           sizeof(*trap_ctx));

sbi_memcpy(trap_ctx,
           &dom_ctx->trap_ctx,
           sizeof(*trap_ctx));
```

含义：

```text
Save Current Domain's Trap Frame

Replace active Trap Frame with Target Domain's Trap Frame
```

概念上：

```text
Before:

Current M-mode Stack
+-------------------------+
| Linux GPRs              |
| Linux mepc              |
| Linux mstatus           |
+-------------------------+
```

替换后：

```text
Current M-mode Stack
+-------------------------+
| Trusted Domain GPRs     |
| Trusted Domain mepc     |
| Trusted Domain mstatus  |
+-------------------------+
```

因此最后执行相同的：

```asm
mret
```

却可能进入完全不同的 S-mode Domain。

关键思想：

**Domain Context Switch 通过修改将要被 Trap Return 恢复的上下文，改变返回目的地。**

它不是普通的 C 函数调用，也不是从 M-mode 使用 `jal` 调用 OP-TEE。

## 15.12 Step 4：切换物理保护状态

源码调用：

```c
sbi_hart_protection_reconfigure(
    scratch,
    current_dom,
    target_dom);
```

根据当前硬件支持的 Protection Backend：

```text
Unconfigure previous Domain protection

Configure target Domain protection
```

对于 PMP/Smepmp：

```text
Linux Memory Permissions
        ↓
Trusted Domain Memory Permissions
```

PMP 配置过程中还会进行相应地址转换缓存同步。

例如：

```asm
sfence.vma
```

对于支持 H Extension 的相应配置，当前 PMP Fence 函数还会调用 G-stage 相关 Fence。

这是因为只替换 `satp` 或 PMP CSR，而不处理可能缓存的地址转换与访问权限信息，可能留下旧 Domain 的 Translation State。

源码：[OpenSBI Domain Context Switch 实现](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/sbi/sbi_domain_context.c)

## 15.13 为什么 MPXY State 不需要显式 Context Copy？

考虑：

```text
Linux Domain State[Hart 0]
    Shmem = 0x80400000

Trusted Domain State[Hart 0]
    Shmem = 0x90400000
```

Domain Switch 时，OpenSBI 不需要将：

```text
0x80400000
```

保存到另一个临时 MPXY Variable，再加载：

```text
0x90400000
```

因为 MPXY State Lookup 本来就是：

```c
State[current_domain][current_hartindex]
```

只要 Current Domain Pointer 更新了，就会自然查询到新的 MPXY State。

这就是前面 Per-Domain State Framework 的价值。

**通过改变对象查询所依赖的 Domain Identity，就能自动切换整个 MPXY State Namespace。**

---

# Chapter 16 — Bridge Request Forwarding 与 OP-TEE 集成

## 16.1 Destination 如何接收请求？

Bridge Destination 使用 REQUEST_FORWARD Service Group。

当前源码定义：

```text
REQFWD_RETRIEVE_CURRENT_MESSAGE = 0x02

REQFWD_COMPLETE_CURRENT_MESSAGE = 0x03
```

整体机制可以理解为 Destination 服务循环：

```c
for (;;) {
    request = retrieve_current_message();

    response = handle_request(request);

    complete_current_message(response);
}
```

这是示意代码，不是直接来自 OP-TEE 的现成服务循环。

## 16.2 Bridge 事务状态机

Source Context 中存在：

```text
occupied

retrieved

completed
```

其正常逻辑状态可以表示为：

```text
FREE
  |
  | Source submits request
  v
OCCUPIED
  |
  | Destination retrieves request
  v
RETRIEVED
  |
  | Destination completes request
  v
COMPLETED
  |
  | Response returned / slot released
  v
FREE
```

因此 Bridge 除了 Domain Context Switching，还需要管理：

```text
Request Ownership

Request Lifetime

Response Ownership

Pending Source

Completed Source
```

普通 RPMI Mailbox 通过 Queue 和 Token 管理事务；Bridge 则通过软件 Context 和 Per-Hart Slot 管理。

## 16.3 RPMI MM Source Driver

`fdt_mpxy_rpmi_bridge_mm.c` 定义了：

```c
static const struct mpxy_bridge_source_ops mm_ops = {
    .xfer = mpxy_rpmi_mm_xfer,
    .complete = mpxy_rpmi_mm_complete,
};
```

其中：

```text
xfer()
```

负责将 Source 的 MM RPMI Request 转换为 Destination 的 Request Forwarding Response。

而：

```text
complete()
```

负责将 Destination 的完成消息转换回 Source 需要的 RPMI Response。

因此 Bridge 不只是简单执行 Domain Switch，还要负责两端消息格式的适配。

## 16.4 外部 MM Driver 与内部 Bridge MM Driver 的区别

| 对比项 | `fdt_mpxy_rpmi_mm.c` | `fdt_mpxy_rpmi_bridge_mm.c` |
|---|---|---|
| 服务端 | 外部 RPMI Endpoint | 另一个 OpenSBI Domain |
| Transport | Mailbox Transfer | Software Request Forwarding |
| 数据交换 | RPMI Transport Queue | Bridge Runtime Context |
| Domain Switch | 通常不需要 | 需要 |
| 关键函数 | `mbox_chan_xfer()` | `sbi_domain_context_enter/exit()` |
| 主要硬件动作 | Memory Store + Doorbell | CSR + PMP + MRET |

这是非常值得结合具体产品架构选择的两个方向。

## 16.5 对 RISC-V OP-TEE 集成意味着什么？

以一个 REE 和 TEE 共用 Application Harts 的 SoC 为例：

```text
                 Application Hart
┌─────────────────────────────────────────┐
│                                         │
│    Linux S-mode       OP-TEE S-mode     │
│         |                  |            │
│         +--------+---------+            │
│                  |                      │
│             OpenSBI M-mode              │
│             MPXY Bridge                 │
│             Domain Framework            │
│             PMP / SMMPT integration     │
└─────────────────────────────────────────┘
```

MPXY Bridge 可以提供消息转发和 Domain Context Switch 的基础能力。

但完整 OP-TEE 集成仍需要额外考虑：

| 模块 | 需要实现或确认的能力 |
|---|---|
| REE Client | Linux OP-TEE Driver 对接消息协议 |
| TEE Protocol | Session、Invoke、RPC 等业务 ABI |
| Memory Sharing | 页所有权、共享、撤销、生命周期 |
| Secure Domain | OP-TEE 私有内存隔离 |
| Thread Scheduling | Trusted Thread 进入、挂起、恢复 |
| Interrupt | Foreign Interrupt 与安全中断处理 |
| Protection | PMP 或平台专有 SMMPT 管理 |
| Service Endpoint | 接收和处理 Forwarded Request |

**当前 master 中已有 MM Bridge，并不意味着完整 RPMI TEE / OP-TEE Backend 已经全部实现。**

特别是当前核对的 MPXY Bridge Kconfig 中，具体 Source Driver 主要是 MM Driver；不能仅根据 Domain Bridge 文档中的可扩展架构，就断言已有完整 TEE Source Driver。

## 16.6 Bridge 的实现还有哪些值得深入审查的地方？

这是最新 master 中需要保持工程判断力的一部分。

我在静态阅读时，发现下面几处尤其值得进一步验证：

第一，`sbi_ecall_handler()` 在 Extension Handler 返回后，会更新当前 Trap Context 的 `mepc`、`a0`、`a1`，但 Domain Switch 可能已经替换了当前 Trap Context。

因此需要明确 Bridge 中挂起和恢复的 ECALL 返回值，究竟属于 Source 还是 Destination，验证不会出现写错 Context 的情况。

第二，Bridge 中保存了 Source 和 Destination MPXY Buffer Pointer。必须验证在启用 Smepmp 后，跨 Domain 访问这些 Buffer 时的实际 PMP 临时授权和释放顺序。

第三，MM Bridge 的响应提取与复制代码需要进一步审查 Header Length、Payload Length、Destination Capacity 之间的边界约束，尤其是非可信 Source 数据经过可信 Firmware 解析时的情况。

第四，Bridge 使用 Per-Hart Slot，但仍存在跨 Hart 共享的 Token 等状态。需要验证 SMP 并发下的同步语义。

这些是本次静态分析识别出的验证重点，不是已经通过复现实验证实的运行时故障结论。

源码：[MPXY Inter-Domain Bridge Driver](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/utils/mpxy/fdt_mpxy_rpmi_bridge.c) · [MPXY Bridge MM Driver](https://github.com/riscv-software-src/opensbi/blob/426a7e2c9ae28c8a53e414888ba83b35d676bc8a/lib/utils/mpxy/fdt_mpxy_rpmi_bridge_mm.c)

---

# Chapter 17 — 实践：如何通过 GDB 和反汇编真正掌握 MPXY

仅阅读源码还是不够的。

建议你在 QEMU 或实际预硅仿真环境中，执行下面这套分层验证实验。

## 17.1 编译 Debug 版本 OpenSBI

例如：

```bash
make \
    PLATFORM=generic \
    CROSS_COMPILE=riscv64-linux-gnu- \
    DEBUG=1 \
    -j$(nproc)
```

固件通常位于：

```text
build/platform/generic/firmware/
```

例如：

```text
fw_dynamic.elf
fw_dynamic.bin
fw_jump.elf
fw_payload.elf
```

实际生成哪些 Firmware Image 取决于 Build Configuration。

还需要确认相应 MPXY/RPMI 配置已经启用：

```bash
grep -E 'MPXY|RPMI|MAILBOX' \
    build/platform/generic/kconfig/.config
```

如果构建目录布局不同，可以使用：

```bash
find build -name '.config'
```

找到对应配置文件。

## 17.2 首先查看符号是否存在

```bash
riscv64-linux-gnu-nm -n \
    build/platform/generic/firmware/fw_dynamic.elf \
    | grep -E 'mpxy|smq_|rpmi|trap_handler'
```

重点查看：

```text
_trap_handler

sbi_trap_handler

sbi_ecall_handler

sbi_mpxy_set_shmem

sbi_mpxy_send_message

mpxy_send_message_withresp

rpmi_shmem_mbox_xfer

__smq_tx

__smq_rx
```

如果静态函数因为内联或优化没有独立符号，需要结合源码和反汇编追踪。

## 17.3 查看实际汇编

```bash
riscv64-linux-gnu-objdump -dS \
    build/platform/generic/firmware/fw_dynamic.elf \
    > opensbi.dis
```

重点搜索：

```bash
grep -n -E \
'csrrw|mscratch|pmpaddr|pmpcfg|amoadd|fence|mret' \
opensbi.dis
```

这样可以把本篇中的汇编解释与真实编译结果逐一对应。

## 17.4 GDB 第一阶段：观察 Hart Runtime

通过 QEMU GDB Stub 或 Lauterbach，观察：

```gdb
info registers
```

重点：

```gdb
p/x $mhartid

p/x $mscratch

p/x $mstatus

p/x $mtvec

p/x $sp

p/x $tp
```

然后：

```gdb
p *(struct sbi_scratch *)$mscratch
```

验证：

```text
Hart ID

Hart Index

Scratch Address

Machine Stack

Current Trap Context
```

注意不同 GDB Stub 对 CSR 寄存器的暴露能力可能不同。

## 17.5 第二阶段：观察 Trap Entry

设置：

```gdb
break _trap_handler
break _trap_handler_hyp
```

触发 S-mode MPXY ECALL 后：

```gdb
display/i $pc
```

使用：

```gdb
si
```

重点单步：

```asm
csrrw tp, mscratch, tp
```

观察：

```text
Before:

tp = Supervisor TP

mscratch = OpenSBI Scratch
```

以及：

```text
After:

tp = OpenSBI Scratch

mscratch = Supervisor TP
```

随后跟踪 Stack Switch 和 GPR Save。

建议你把这一段完整地手动单步一次。

掌握它后，再去研究 OpenSBI Domain Context Switch，难度会显著降低。

## 17.6 第三阶段：观察 SBI Dispatcher

```gdb
break sbi_ecall_handler

break sbi_ecall_mpxy_handler
```

进入函数后：

```gdb
p/x regs->a7
p/x regs->a6
p/x regs->a0
p/x regs->a1
p/x regs->a2
```

验证：

```text
EID

FID

Channel ID

Message ID

Message Length
```

## 17.7 第四阶段：观察 Domain 和 Shared Memory

```gdb
break sbi_mpxy_send_message
```

观察局部变量：

```gdb
p dom->name

p *ms

p/x ms->shmem.shmem_addr_lo

p/x ms->shmem.shmem_addr_hi
```

然后查看物理 Shared Memory。

例如：

```gdb
x/32bx 0x80400000
```

这里需要根据 GDB Stub 的地址访问语义确认读取的是预期物理内存，不能直接把所有 Debugger Memory Access 都当作 M-mode Physical Access。

## 17.8 第五阶段：观察 PMP

```gdb
break sbi_hart_smepmp_temp_map_range

break sbi_hart_smepmp_temp_unmap_range
```

在前后比较：

```gdb
p/x $pmpaddr0
p/x $pmpcfg0
p/x $mseccfg
```

预期：

```text
Before MAP:
    PMP Entry 0 disabled

After MAP:
    PMP Entry 0 covers MPXY Shmem

After UNMAP:
    PMP Entry 0 disabled again
```

如果运行的是传统 PMP Backend，那么没有进入 Smepmp Callback 是正常的。

## 17.9 第六阶段：观察物理 Queue

```gdb
break __smq_tx

break __smq_rx
```

观察：

```gdb
p qctx->queue_id

p qctx->num_slots

p *qctx->headptr

p *qctx->tailptr

p xfer->seq

p *args
```

重点验证：

```text
1. Tail 是否正确递增。

2. RPMI Header 是否符合 Little-endian 格式。

3. Token 是否正确。

4. Request Payload 是否正确。

5. ACK Queue 中是否存在匹配 Token。

6. Head 是否在响应消费后更新。
```

对于真实 SoC，可以通过 Trace32 或仿真器观察 Doorbell MMIO Write。

## 17.10 第七阶段：验证 Inter-Domain Bridge

设置：

```gdb
break bridge_send_message_with_response

break bridge_switch_domain

break sbi_domain_context_enter

break switch_to_next_domain_context

break sbi_domain_context_exit
```

重点观察切换前后的：

```text
Current Domain

Hart Index

SATP

STVEC

SSCRATCH

PMP Configuration

Saved Trap Context

MPXY Shared Memory Address
```

对于你来说，最有价值的实验是：

```text
Same Hart
    |
    +-- Linux Domain
    |
    +-- Secure Domain
```

确认：

```text
mhartid 不变

mscratch 指向的物理 Scratch 不变

Current Domain Pointer 变化

satp 变化

PMP Policy 变化

MPXY State Pointer 变化

MRET Target 变化
```

当你实际观察到这些变化时，MPXY、OpenSBI Domain 和 RISC-V Privilege Architecture 之间的关系就真正建立起来了。

### 实验环境限制

普通 QEMU `virt` 机器不一定具备与上述 OpenSBI Driver 匹配的 RPMI Shared Memory Server 和 Doorbell Backend。

因此：

- Trap、ECALL、Domain State 可以使用相应的软件环境独立验证。
- 完整 RPMI Queue 端到端实验需要存在可响应 RPMI BASE 及目标 Service 的 Server。
- Bridge 实验需要配置有效的多个 Domain，并部署对应 Destination 服务程序。

仅启动普通 OpenSBI + Linux，并不能保证上述所有断点都会自然命中。

---

# Chapter 18 — 从 Staff Engineer 角度审视 MPXY 实现

现在不再只是理解代码，而是开始审查它的工程设计。

## 18.1 MPXY 不是完全 Zero-copy

正常 RPMI Mailbox 请求可能经历：

```text
Supervisor Request Buffer
        |
        | memcpy
        v
MPXY Shmem
        |
        | memcpy
        v
RPMI Transport Queue
        |
        v
Remote Server
```

响应方向：

```text
Remote ACK Queue
        |
        | memcpy
        v
MPXY Shmem
        |
        | memcpy
        v
Supervisor Response Buffer
```

因此 MPXY 更主要的设计目标是：

```text
Protocol Abstraction
Privilege Mediation
Transport Reuse
Service Isolation
```

而不是绝对最小化数据复制次数。

对于大数据业务，通常更适合采用：

```text
Control Message + Separately Shared Data Buffer
```

这正是 MM COMMUNICATE、Memory Parcel 等机制存在的原因之一。

## 18.2 MPXY 最大性能瓶颈可能在哪里？

可以将总时延分解为：

```text
Ttotal =
    Tecall
  + Tcontext_save
  + Tdomain_lookup
  + Tchannel_lookup
  + Tprotection_map
  + Tprotocol_dispatch
  + Tqueue_lock
  + Tmessage_copy
  + Tdoorbell
  + Tremote_service
  + Trx_polling
  + Tprotection_unmap
  + Tcontext_restore
```

其中：

```text
ECALL 本身
```

不一定是最大的成本。

当前 SHMEM Backend 采用 1 ms 间隔的 Retry Polling。

对于高频、低时延的系统服务，这种等待策略可能远比 Trap Entry Assembly 本身更值得优化。

## 18.3 Timeout 是否意味着服务没有执行？

不意味着。

例如：

```text
OpenSBI successfully sends request
    ↓
Remote Server starts executing
    ↓
OpenSBI RX Timeout
    ↓
Return SBI_ERR_TIMEOUT
    ↓
Remote Server completes operation
```

如果这是一个读取 Clock Rate 的请求，重试通常问题较小。

但是如果是：

```text
Power State Change

Secure Variable Update

Firmware Update

Resource Allocation
```

超时后盲目重试可能导致重复执行。

所以真正的产品级协议设计需要考虑：

```text
Idempotency

Transaction Recovery

Sequence Tracking

Late ACK Cleanup

Service-specific Retry Policy
```

当前 `smq_rx()` 的源码注释也明确提到：调用已因超时返回后，迟到响应无法再通过原来的同步调用路径交付。

## 18.4 Token 回绕是否可能出现错误匹配？

RPMI Token 为 16-bit。

```text
Maximum token namespace = 65536
```

如果长期运行、高频请求，同时存在迟到 ACK，就必须考虑旧响应与新事务的 Token 冲突。

当前 SHMEM RX 匹配路径主要依赖 Token；在特定无接收 Token 模式下还可依据 Message ID 匹配。

因此在正式集成中需要验证：

```text
Token lifetime

Maximum concurrent outstanding requests

Timeout queue cleanup

ACK header validation
```

这是 Transport Robustness，而不仅仅是 MPXY API 正确性问题。

## 18.5 MPXY Channel Owner 是否足以实现最小权限？

不一定。

假设两个服务都属于 CLOCK Service Group：

```text
Read Clock Rate

Set Security Subsystem Clock
```

即使 Linux 被授权访问 CLOCK Channel，也未必应该拥有控制所有 Clock ID 的权限。

因此：

```text
Channel-level authorization
```

和：

```text
Service-level authorization
```

以及：

```text
Resource-level authorization
```

是不同层级。

OpenSBI 当前的 SYSTEM_MSI Proxy Driver 就提供了一个值得参考的实例。

它会维护：

```text
sys_msi_denied_bmap
```

拒绝访问某些受保护 MSI，并在设置 MSI Target 时验证对应 MMIO 地址是否属于当前 Domain 允许访问的范围。

这说明成熟的 RPMI Proxy 不一定只是盲目转发消息，还应该根据服务特性实施资源过滤。

## 18.6 当前源码中值得重点验证的实现细节

在固定 master 上，下面这些点值得结合源码审查、Spec 和测试结果进一步确认：

| 审查点 | 当前源码观察 | 工程风险 |
|---|---|---|
| Shared Memory Size | 全局大小随 Channel Registration 增长 | 运行时新增大 Channel 时旧 Buffer 的一致性 |
| Timeout Unit | SBI Attribute 使用微秒语义，而当前 RPMI 路径存在以毫秒使用的超时常量 | 需要核对转换关系 |
| ACK Length | RX 代码记录 Header 的数据长度，同时根据预期 Buffer Size 执行复制 | 需要加强实际消息长度与有效复制长度校验 |
| Token Matching | 使用 16-bit Token | 超时响应和回绕管理 |
| Bridge Context | 依赖 Per-Hart Slot 与 Trap Context Switch | Context Lifetime 和返回值归属 |
| Temporary PMP | 使用 Reserved Entry | Nested/Reentrant Access |
| Cache Coherency | 通用 Driver 主要提供 Fence 和共享队列操作 | Non-coherent RSS 集成需要额外处理 |

这些是从源码阅读得到的工程审查项，不应未经运行验证就直接认定全部为已确认 Bug。

---

# Chapter 19 — Staff Engineer 级别深度思考题

下面这些问题不是为了考察能否记住 API，而是考察是否能够理解整个系统的设计、约束以及潜在的缺陷。

## 19.1 Hart 与 Trap Architecture

**Q1：为什么 OpenSBI Trap Entry 使用 `csrrw tp, mscratch, tp`，而不是直接使用 `csrr tp, mscratch`？**

需要解释寄存器保存、临时寄存器不足、Supervisor Context 保护，以及随后为何需要交换回来。

**Q2：如果发生 M-mode Nested Trap，为什么不能重新使用 `mscratch` 作为 Stack Top？**

分析 Trap Context 覆盖、Exception Stack 以及 `TRAP_SAVE_AND_SETUP_SP_T0` 的无分支算法。

**Q3：为什么 MPXY 不需要让 Supervisor 传入 Hart ID 和 Domain ID？**

讨论 Trusted Identity Derivation 与 ABI 安全性。

## 19.2 Domain 与 Shared Memory

**Q4：如果把当前 MPXY State 从 Per-Domain + Per-Hart 改为纯 Per-Hart，会在哪些场景下发生错误？**

构造 Linux 与 OP-TEE 共用同一个 Hart 的切换场景，分析 Shared Memory 注册覆盖、Response 泄露及拒绝服务风险。

**Q5：同一个 Domain 的两个 Hart 能否注册相同的 MPXY Physical Buffer？**

从规范契约、当前 OpenSBI 地址检查、SMP 数据竞争及安全策略多个角度分析。

**Q6：为什么 `SET_SHMEM()` 中验证完整 Address Range 仍不足以保证 Smepmp 临时映射安全？**

重点考虑 NAPOT Alignment 导致的实际授权范围扩大。

**Q7：如果某个 Domain 的 MPXY Shared Memory 在注册之后被重新分配给其他 Domain，OpenSBI 应该如何处理？**

设计一个能够保证 Memory Ownership 与 Shared Memory Registration 一致性的生命周期机制。

## 19.3 Mailbox 与 Memory Model

**Q8：如果删除 `__smq_tx()` 中发布 Tail 前的 `smp_wmb()`，为什么即使有 Spinlock 也可能出现远端消息错误？**

需要区分 AP Hart 之间的互斥与 AP/PuC 之间的内存可见性。

**Q9：如果 RSS 与 Application Hart 不具备硬件 Cache Coherency，仅使用 `fence w,w` 和 `fence w,o` 是否足够？**

设计 Cache Maintenance、内存属性和 Doorbell Ordering 方案。

**Q10：为什么 RPMI Token 不应该简单等于 Hart ID？**

考虑同一 Hart 的多个事务、超时、迟到响应以及 Token 生命周期。

**Q11：如果 16 个 Hart 同时发送 RPMI 请求，为什么不能简单地删除 Queue Lock，改用原子更新 Tail？**

进一步分析 Slot Reservation 与 Slot Publication 的区别。

这实际上是一个典型的 MPSC Ring Buffer 设计问题。

## 19.4 Domain Bridge 与 Secure Execution

**Q12：为什么 Domain Switch 后，MPXY 不需要额外保存和恢复 Shared Memory Address？**

从 Domain State Framework 和 Current Domain Pointer 推导完整过程。

**Q13：当 MPXY Bridge 在 ECALL Handler 内部切换 Domain 时，如何保证 `mepc += 4` 作用在正确的 Trap Context 上？**

设计一种明确的 Source/Destination ECALL Completion Model，并分析 `skip_regs_update` 一类机制的使用边界。

**Q14：如果 Source Domain 与 Destination Domain 不拥有相同的 possible_harts，应该如何重新设计 Bridge？**

考虑：

```text
Cross-Hart Dispatch

IPI

Dedicated Secure Worker Hart

Request Queue

Asynchronous Completion

Scheduler
```

**Q15：在基于 SMMPT 的安全系统中，应该直接在 MPXY Driver 中修改 SMMPT，还是把 SMMPT 集成进 Hart Protection Framework？**

需要重点讨论 Separation of Concerns，以及 Domain Context Switch 与 Memory Ownership Management 的职责边界。

**Q16：如果需要让 OP-TEE 中的 TA 调用 RPMI Secure Service，应该直接暴露 SBI MPXY 给 U-mode TA 吗？**

分析 GP TEE API、Syscall、PTA、OP-TEE Driver、S-mode Privilege、Channel Authorization 和 TA 级别的最小权限。

---

# 最终总结：把整个 MPXY 框架还原成五个软件对象和三条执行路径

到这里，我们可以不再把 MPXY 看成一个抽象的 SBI 功能，而是一个具有清晰对象模型的 Firmware Communication Subsystem。

## 一、五个最重要的软件对象

| 对象 | 回答的问题 |
|---|---|
| `sbi_scratch` | 当前正在运行的物理 Hart 是谁？ |
| `sbi_domain` | 当前 Hart 代表哪个执行 Domain？ |
| `mpxy_state` | 当前 Domain/Hart 使用哪一片 MPXY Shared Memory？ |
| `sbi_mpxy_channel` | 当前 Domain 可以访问哪个消息服务？ |
| `mbox_chan` / Bridge Slot | 具体消息应当如何到达服务端？ |

## 二、三条必须掌握的路径

### 路径一：Runtime Context Lookup

```text
mhartid
    ↓
Hart Index
    ↓
mscratch
    ↓
sbi_scratch
    ↓
Current Domain
    ↓
Domain State
    ↓
MPXY State[Hart Index]
    ↓
MPXY Shared Memory
```

### 路径二：External RPMI Message

```text
ECALL
    ↓
Trap Assembly
    ↓
SBI Dispatcher
    ↓
MPXY Core
    ↓
Domain Check
    ↓
Temporary PMP Access
    ↓
MPXY Channel
    ↓
RPMI Protocol Driver
    ↓
Mailbox Framework
    ↓
RPMI SHMEM Driver
    ↓
Spinlock / AMO
    ↓
Shared Memory Queue
    ↓
fence w,w
    ↓
fence w,o
    ↓
Doorbell MMIO
```

### 路径三：Inter-Domain Message

```text
ECALL
    ↓
MPXY Core
    ↓
RPMI Bridge Backend
    ↓
Per-Hart Bridge Slot
    ↓
Save Source Context
    ↓
Update Hart Domain
    ↓
Switch Supervisor CSR
    ↓
Switch Trap Context
    ↓
Reconfigure PMP
    ↓
MRET to Destination Domain
```

## 三、最值得反复阅读的核心源码

如果暂时不想阅读整个 OpenSBI Repository，可以先集中在下面这 12 个文件。

| 阅读顺序 | 文件 | 重点 |
|---:|---|---|
| 1 | `firmware/fw_base.S` | Hart Scratch 与 Trap Assembly |
| 2 | `include/sbi/sbi_scratch.h` | Per-Hart Runtime |
| 3 | `lib/sbi/sbi_domain.c` | Hart-to-Domain Mapping |
| 4 | `lib/sbi/sbi_domain_state.c` | Per-Domain State Framework |
| 5 | `lib/sbi/sbi_hart_pmp.c` | PMP/Smepmp 临时授权 |
| 6 | `lib/utils/mailbox/fdt_mailbox_rpmi_shmem.c` | 真实底层 Transport |
| 7 | `lib/sbi/riscv_locks.c` | Atomic 与 Queue Lock |
| 8 | `lib/utils/mailbox/mailbox.c` | Mailbox Controller/Transfer |
| 9 | `lib/utils/mpxy/fdt_mpxy_rpmi.c` | RPMI Protocol Adapter |
| 10 | `lib/sbi/sbi_mpxy.c` | MPXY Core Framework |
| 11 | `lib/utils/mpxy/fdt_mpxy_rpmi_bridge.c` | Inter-Domain Communication |
| 12 | `lib/sbi/sbi_domain_context.c` | Secure Domain Context Switch |

对于你目前的 RISC-V 安全架构和 OP-TEE 研究方向，我尤其建议把最后两个文件与 `sbi_hart_pmp.c` 放在一起阅读。

因为普通的 MPXY Mailbox 通信，本质上已经是比较成熟的 Shared Memory IPC 设计；而 **MPXY Inter-Domain Bridge + Domain Context Switch + SMMPT/Memory Isolation**，才是能够进一步连接 RISC-V TEE 架构设计、OP-TEE Porting 和机密计算基础设施的关键技术路径。
