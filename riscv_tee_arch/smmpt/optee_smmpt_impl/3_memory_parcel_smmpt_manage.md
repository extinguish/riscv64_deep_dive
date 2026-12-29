# 深入理解 OP-TEE Memory Parcel 与 SMMPT 的集成设计

这次我们把这个问题当成一个**真正准备在 RISC-V Server SoC 上落地的系统软件项目**来分析，最终目标是能够根据这篇讲解拆分开发任务、修改源码、进行联调，并在 Palladium 或 ZeBu 上验证硬件隔离效果。

我认为这个项目最值得深入研究的地方，是如何在三个独立的软件系统中维护一致的内存访问权限，尤其是在 SMP、RPC、异常退出、内存回收和 Domain Switch 同时存在的情况下。

我也单独整理了一份可以直接用于项目管理的 Markdown 文档，包含 **62 项开发待办、20 个验收用例、源码入口和可运行的 Python 自检代码**。

---

# 第一部分　理论基础与架构设计

## Chapter 1　我们究竟要解决什么问题

### 1.1 从一次普通的 TA 调用开始

假设 Linux 用户空间存在如下代码。

```c
TEEC_SharedMemory shm = {
    .size = 8192,
    .flags = TEEC_MEM_INPUT | TEEC_MEM_OUTPUT,
};

TEEC_AllocateSharedMemory(&ctx, &shm);

TEEC_InvokeCommand(&session, CMD_PROCESS,
                   &operation, &origin);

TEEC_ReleaseSharedMemory(&shm);
```

从 Client Application 的角度来看，整个过程非常简单。

1. 申请一块内存。
2. 将内存传递给 TA。
3. TA 读取并修改内存。
4. Linux 回收内存。

但是从 RISC-V Confidential Computing 和 SMMPT 的角度来看，这个过程涉及至少七个独立问题。

| 问题 | 负责组件 |
|---|---|
| 谁分配物理页面 | Linux Memory Management |
| 谁保证页面在共享期间不会被回收 | Linux TEE Driver |
| 谁描述共享页面和访问权限 | RPMI Memory Parcel |
| 谁判断页面是否允许被共享 | OpenSBI / RDSM |
| 谁真正改变物理页面访问权限 | SMMPT |
| 谁将这些物理页面映射给 TA | OP-TEE MMU / VM |
| 谁保证回收后所有 hart 都无法继续访问 | RDSM / MPT 同步机制 |

以前我们讨论 OP-TEE 内存管理时，主要集中在 `mobj`、`vm_region`、page table 和 TA address space。

引入 SMMPT 后，需要把视角再向下延伸一层，直到物理地址访问权限的最终裁决。

---

### 1.2 引入 SMMPT 后的完整访问路径

假设采用我们之前一直讨论的架构。

- Linux 运行在 S-mode。
- OP-TEE Core 运行在另一个 S-mode Supervisor Domain。
- TA 运行在 OP-TEE Domain 的 U-mode。
- OpenSBI/RDSM 运行在 M-mode。
- RDSM 负责管理 Supervisor Domain 和 MPT。
- SoC 包含 16 个 hart。

![](img/mem_access_procedure.png)

这里有一个非常重要的设计原则。

**OP-TEE Page Table 和 OP-TEE MPT 分别控制不同层面的访问能力。**

| 机制 | 控制内容 | 管理者 |
|---|---|---|
| `satp` | 当前地址空间转换上下文 | S-mode OS |
| PTE | VA 到 PA 的转换及访问权限 | Linux / OP-TEE |
| `mmpt` | 当前 Supervisor Domain 的物理内存保护上下文 | M-mode |
| MPTE | Supervisor Domain 对物理页的访问权限 | RDSM |
| PMP | 物理地址范围的访问限制 | M-mode |
| PMA | 物理地址本身的访问属性 | 硬件平台 |

Smmpt 提供物理地址权限检查，Smsd 提供 Supervisor Domain 相关的架构支持，包括 `mmpt`、SDID 和内存保护同步机制。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html?utm_source=chatgpt.com)

对于这里讨论的、未启用虚拟化的普通 S/U-mode 数据访问，可以将最终权限判断抽象为：

```text
AccessAllowed =
    PageTablePermission
    AND MPTPermission
    AND PMPPermission
    AND PMAPermission
```

这是一个逻辑模型，用于理解权限约束，不代表处理器内部一定按照这个顺序流水执行。

假设 OP-TEE 建立了一个完全合法的 PTE。

```text
VA  = 0x40000000
PA  = 0x85005000

PTE.R = 1
PTE.W = 1
PTE.X = 0
PTE.V = 1
```

但当前 OP-TEE Domain 对应的 MPTE 为：

```text
XWR = 000
```

那么即使 OP-TEE Core 自己修改页表，也不能通过这个映射访问对应的物理页。

这就是引入 SMMPT 后，我们可以进一步建立的安全边界。

---

## Chapter 2　Memory Parcel 的本质

### 2.1 Memory Parcel 到底描述了什么

RPMI TEE Services 工作稿中，Memory Parcel 用来描述多个 Endpoint 之间的内存所有权及访问权限变化。

其规范本身定义消息、参数和操作语义，具体的硬件保护机制由平台实现。

参考 [RPMI TEE Memory Parcels 设计定义](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L228-L353)。

从实现角度，我们可以将一个 Parcel 抽象为下面的结构。

以下是为了讲解而设计的结构，并非社区源码原样。

```c
struct memory_parcel {
    uint32_t parcel_id;
    uint32_t nonce;

    uint32_t creator_id;
    uint32_t receiver_id;

    uint32_t creator_access;
    uint32_t receiver_access;

    enum parcel_operation operation;
    enum parcel_state state;

    struct memory_block *blocks;

    uint32_t block_count;
    uint32_t page_count;
};
```

物理页面由多个 Block 描述。

```c
struct memory_block {
    uint64_t base_pa;
    uint32_t page_count;
};
```

例如：

```text
Parcel ID       = 0x1001
Nonce           = 0x38

Creator         = Linux
Receiver        = OP-TEE

Operation       = SHARE

Creator Access  = RW
Receiver Access = RW

Block 0         = 0x85005000, 2 pages
Block 1         = 0x86201000, 1 page
```

这里有一个容易被忽视的细节。

**Memory Parcel 描述的是一次有生命周期的物理内存授权操作。**

它既包含空间信息，也包含时间信息。

- 空间信息决定涉及哪些物理页面。
- 权限信息决定各个 Domain 可以执行哪些操作。
- 状态信息决定这些权限在什么时刻生效、失效。
- 身份信息决定谁有权创建、接受、释放和回收。

SMMPT 的集成工作，就是把这些抽象语义转换成真实的硬件访问权限。

---

### 2.2 SHARE、LEND、DONATE 的区别

这三种操作会直接决定 SMMPT 的更新时机。

#### SHARE

Linux 与 OP-TEE 同时拥有访问能力。

| 阶段 | Linux MPT | OP-TEE MPT |
|---|---|---|
| 初始 | RW | NONE |
| CREATE 完成 | RW | NONE |
| ACCEPT 完成 | RW | RW |
| RELEASE 完成 | RW | NONE |
| RECLAIM 完成 | RW | NONE |

适用于普通 OP-TEE Shared Memory、TA 参数和 RPC Buffer。

#### LEND

Linux 暂时放弃对内存的访问能力。

| 阶段 | Linux MPT | OP-TEE MPT |
|---|---|---|
| 初始 | RW | NONE |
| CREATE 完成 | NONE | NONE |
| ACCEPT 完成 | NONE | RW |
| RELEASE 完成 | NONE | NONE |
| RECLAIM 完成 | RW | NONE |

这里特别值得注意，Linux 在 RELEASE 完成后仍然可能没有访问权限。

恢复 Linux 原始权限属于 RECLAIM 阶段的工作。

#### DONATE

发生内存所有权转移。

| 阶段 | Linux MPT | OP-TEE MPT |
|---|---|---|
| 初始 | RW | NONE |
| CREATE 完成 | NONE | NONE |
| ACCEPT 完成 | NONE | RW |
| ACCEPT 之后 | 原所有者失去所有权 | 新所有者获得所有权 |

DONATE 成功接受后，原 Parcel 被销毁，原创建者不能再通过 RECLAIM 取回内存。

这些区别直接来自 [RPMI Memory Parcel 服务工作稿](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L1698-L2707)。

### 我的工程建议

对于你们当前的 OP-TEE 移植项目，第一阶段建议固定以下支持范围。

| 特性 | 第一阶段 |
|---|---|
| SHARE RW/RW | 支持 |
| 非连续物理页 | 支持 |
| 多段 CREATE/APPEND | 支持 |
| 多段 ACCEPT | 支持 |
| 动态撤权 | 支持 |
| 多 hart 同步 | 支持 |
| RPC 生命周期 | 支持 |
| LEND | 第二阶段 |
| DONATE | 第三阶段 |
| DMA 设备授权 | 独立阶段 |
| 多接收方 | 独立阶段 |
| G-stage 相关支持 | 独立阶段 |

这个划分是我针对你们平台提出的实施建议，不代表 RPMI 规范只要求这些功能。

---

# 第二部分　Memory Parcel 与 SMMPT 的联合状态机

## Chapter 3　实际上存在四套生命周期

这一章是整个适配工作的理论核心。

假设我们只考虑 Linux 与 OP-TEE 之间的 SHARE 操作。

系统中实际上同时存在四套独立状态。

### 3.1 Linux 页面生命周期

![](img/linux_mem_page_lifecycle.png)

Linux 侧需要确保共享物理页不会在授权仍然有效时被分配给其他用途。

---

### 3.2 OpenSBI Memory Parcel 生命周期

![](img/opensbi_mem_page_lifecycle.png)

这里有一个需要特别记住的地方。

RELEASE 完成之后，Parcel 可以重新回到 `CREATED` 状态。

因此下面的流程是合理的。

```text
CREATE
ACCEPT
RELEASE
ACCEPT
RELEASE
RECLAIM
```

RELEASE 结束一轮接收方授权，RECLAIM 才最终终止整个 Parcel 的生命周期。

---

### 3.3 OP-TEE MOBJ 生命周期

在目前公开的 OP-TEE RPMI 实验代码中，可以找到类似下面的状态。

```c
RPMI_SHM_ACCEPTING
RPMI_SHM_ACTIVE
RPMI_SHM_INACTIVE
RPMI_SHM_RELEASING
```

源码位于 [optee_rpmi_shm.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_shm.c)。

![](img/optee_mobj_lifecycle.png)

实际上还有 `mapcount`、`activation_pins` 等额外的并发控制变量。

后面我们会逐个分析。

---

### 3.4 SMMPT 硬件权限生命周期

为了便于实现和错误恢复，我建议在固件内部额外维护下面的保护状态。

这些状态属于本文提出的设计。

```c
enum parcel_protection_state {
    PROT_NONE,

    PROT_GRANTING,
    PROT_GRANTED,

    PROT_REVOKING,
    PROT_REVOKED,

    PROT_QUARANTINED,
};
```

![](img/smmpt_hardware_page_lifecycle.png)

`PROT_QUARANTINED` 非常重要。

它表示固件目前无法证明页面的真实硬件访问状态，因此必须继续保留页面和恢复信息。

---

## Chapter 4　将四套状态组合在一起

下面这张表是我认为整个项目最值得打印出来、放在开发环境旁边的一张表。

采用当前实验分支的缓存复用策略，以普通 SHARE RW/RW 为例。

| 操作阶段 | Linux | OpenSBI Parcel | OP-TEE MOBJ | Linux MPT | TEE MPT | 可以回收页面 |
|---|---|---|---|---|---|---|
| 分配内存 | Allocated | 无 | 无 | RW | NONE | 满足本地释放条件时 |
| 固定页面 | Pinned | 无 | 无 | RW | NONE | 否 |
| CREATE | Pinned | CREATING | 无 | RW | NONE | 否 |
| APPEND FINALIZE | Registered | CREATED | 无 | RW | NONE | 否 |
| 首次 ACCEPT | Registered | ACCEPTING | ACCEPTING | RW | NONE | 否 |
| 最终 ACCEPT | Registered | ACCEPTED | ACCEPTING | RW | RW | 否 |
| MOBJ 创建完成 | InUse | ACCEPTED | ACTIVE | RW | RW | 否 |
| TA 执行 | InUse | ACCEPTED | ACTIVE | RW | RW | 否 |
| RPC 挂起 | InUse | ACCEPTED | ACTIVE | RW | RW | 否 |
| 最后一次 put | Registered | ACCEPTED | INACTIVE | RW | RW | 否 |
| 再次调用 | InUse | ACCEPTED | ACTIVE | RW | RW | 否 |
| 注销开始 | Unregistering | ACCEPTED | RELEASING | RW | RW | 否 |
| RELEASE 成功 | Unregistering | CREATED | 无 | RW | NONE | 否 |
| RECLAIM 成功 | Reclaimed | 无 | 无 | RW | NONE | 本地引用排空后可以 |
| 撤权结果未知 | Quarantined | 保留记录 | 禁止复用 | RW | 未知 | 否 |

这里面最关键的是四个容易产生误解的地方。

### 第一，CREATE 成功不代表 OP-TEE 已经有访问权限

CREATE 表示创建者提交了内存授权申请。

此时 OP-TEE 甚至可能不知道这个 Parcel 的存在。

### 第二，MOBJ 的 refcount 为 0 不代表 SMMPT 已经撤权

这点尤其重要，当前 OP-TEE RPMI 实验实现中存在对象缓存。

```text
MOBJ refcount = 0
MOBJ state    = INACTIVE

Parcel state  = ACCEPTED
MPT XWR       = RW
```

这是完全可能出现的合法状态。

### 第三，OP-TEE 完成 unmap 不代表物理权限已经撤销

```text
OP-TEE PTE.V = 0
TEE MPTE.XWR = RW
```

这时，原来的 VA 已经不能使用，但整个 OP-TEE Domain 仍然具备对相应物理页的访问能力。

### 第四，MPTE 已经写成 NONE 不代表所有 hart 都已经失去访问能力

```text
Memory MPTE.XWR     = NONE

Hart 0 MPT cache    = NONE
Hart 1 MPT cache    = RW
Hart 2 MPT cache    = RW
```

在完成必要的 MPT 同步之前，内存中的表项与处理器实际使用的权限可能不同。

这也是后面多核适配最困难的地方之一。

---

# 第三部分　实际案例，从一个 Buffer 推导到 MPTE

## Chapter 5　完整计算一次 Memory Parcel 授权

为了避免后续讲解过于抽象，我们始终使用同一组测试数据。

### 5.1 Linux 物理页面分布

假设 CA 注册了一个 8192 字节的 Buffer，在第一个物理页内存在偏移。

```c
offset = 0xF80;
size   = 0x2000;
```

物理页如下。

| 页 | SPA | 有效数据长度 |
|---|---|---:|
| P0 | `0x85005000` | 128 B |
| P1 | `0x85006000` | 4096 B |
| P2 | `0x86201000` | 3968 B |

计算如下。

```c
page_count = DIV_ROUND_UP(0xF80 + 0x2000, 4096);
```

最终得到三个物理页。

P0 和 P1 物理连续，P2 不连续。

因此可以组织成两个 Memory Block。

```c
blocks[0].base_pa = 0x85005000;
blocks[0].pages   = 2;

blocks[1].base_pa = 0x86201000;
blocks[1].pages   = 1;
```

### 5.2 RPMI Memory Block 编码

RPMI 使用两个 32-bit 字段描述一个 Memory Block。

- `BLOCK_LOW`
- `BLOCK_HIGH`

由于物理页按照 4 KiB 对齐，低 12 bit 可以用于编码页数减一。

```c
block_low = (uint32_t)base_pa |
            (page_count - 1);

block_high = base_pa >> 32;
```

因此：

| Block | BLOCK_LOW | BLOCK_HIGH |
|---|---|---|
| Block 0 | `0x85005001` | `0x00000000` |
| Block 1 | `0x86201000` | `0x00000000` |

OpenSBI 收到后进行解码。

```c
uint64_t base_pa;
uint32_t pages;

base_pa = ((uint64_t)high << 32) |
          (low & ~0xfffU);

pages = (low & 0xfffU) + 1;
```

一个 Block 最大可以描述 4096 个 4 KiB 页，也就是 16 MiB。

参考 [RPMI Memory Block 格式](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L345-L408)。

---

### 5.3 将 RPMI 权限转换成 SMMPT 权限

RPMI 的访问权限定义如下。

| Bit | 含义 |
|---|---|
| 31 | EXECUTE |
| 30 | WRITE |
| 29 | READ |

因此：

```c
RPMI_ACCESS_RW = 0x60000000;
```

SMMPT 的 XWR 权限则使用三个 bit。

| XWR | 含义 |
|---|---|
| `000` | 无访问权限 |
| `001` | Read |
| `011` | Read + Write |
| `101` | Read + Execute |
| `111` | Read + Write + Execute |

第一阶段可以采用严格白名单转换。

```c
static int rpmi_access_to_xwr(uint32_t access,
                              uint8_t *xwr)
{
    switch (access) {
    case RPMI_TEE_ACCESS_READ:
        *xwr = 0x1;
        return 0;

    case RPMI_TEE_ACCESS_READ |
         RPMI_TEE_ACCESS_WRITE:
        *xwr = 0x3;
        return 0;

    default:
        return SBI_ENOTSUPP;
    }
}
```

对于当前只支持 RW/RW 的项目，还需要在上层拒绝单独的 Read 请求，直到只读路径完成全链路适配。

这里不建议直接使用：

```c
xwr = access >> 29;
```

尽管合法权限的位序可以对应，直接移位会遗漏对保留位、非法组合、可执行权限及创建者实际权限的检查。

---

## Chapter 6　真正修改 SMMPT 表项

下面以 RV64 的 Smmpt43、最低级普通非 NAPOT 叶表项为例。

### 6.1 一个 MPTE 管理多少个物理页面

普通 Smmpt43 叶表项为 64 bit。

一个叶表项包含 16 组 XWR。

| 位域 | 内容 |
|---|---|
| bit 0 | V |
| bit 1 | L |
| bit 2 | N |
| bits 7:3 | Reserved |
| bits 10:8 | XWR[0] |
| bits 13:11 | XWR[1] |
| bits 16:14 | XWR[2] |
| ... | ... |
| bits 55:53 | XWR[15] |
| bits 63:56 | Reserved |

参考 [Smmpt43 MPTE 精确位域定义](https://github.com/riscv/riscv-smmtt/blob/69b7da33e40652472ceed79f6bcd22ea59c4a6f8/modules/ROOT/pages/smmpt.adoc#L332-L357)。

在最低级叶表项上，一个 XWR 对应一个 4 KiB 页面。

因此：

```text
1 MPTE = 16 × 4 KiB = 64 KiB
```

一个 4 KiB 的最低级表包含 512 个 MPTE，可以管理 32 MiB 物理地址范围。

### 6.2 通过 PA 定位 MPTE 和 XWR

Smmpt43 的普通三级结构可以按照下面的方式理解。

```c
index2 = (pa >> 34) & 0x1ff;
index1 = (pa >> 25) & 0x1ff;
index0 = (pa >> 16) & 0x1ff;

slot   = (pa >> 12) & 0xf;
offset = pa & 0xfff;
```

对某个最低级普通叶 MPTE：

```c
shift = 8 + slot * 3;
```

将我们的三个物理页面代入。

| 页 | PA | Slot | Shift |
|---|---|---:|---:|
| P0 | `0x85005000` | 5 | 23 |
| P1 | `0x85006000` | 6 | 26 |
| P2 | `0x86201000` | 1 | 11 |

P0 与 P1 位于同一个 MPTE 中。

P2 位于另外一个 MPTE 中。

```mermaid
flowchart TB
    P["Memory Parcel 0x1001"]
    P --> B0["Block 0 · 2 pages"]
    P --> B1["Block 1 · 1 page"]

    B0 --> P0["P0 · 0x85005000"]
    B0 --> P1["P1 · 0x85006000"]
    B1 --> P2["P2 · 0x86201000"]

    P0 --> M0["MPTE A"]
    P1 --> M0
    P2 --> M1["MPTE B"]

    M0 --> X0["XWR 5 = RW"]
    M0 --> X1["XWR 6 = RW"]
    M1 --> X2["XWR 1 = RW"]
```

### 6.3 计算授权后的实际 MPTE

假设初始化时 OP-TEE Domain 的两个 MPTE 都已经建立，并且所有 XWR 都为零。

```text
V = 1
L = 1
N = 0

Initial MPTE = 0x0000000000000003
```

P0 和 P1 授予 RW：

```c
mpte_a = 0x3ULL |
         (0x3ULL << 23) |
         (0x3ULL << 26);
```

得到：

```text
MPTE A = 0x000000000D800003
```

P2 授予 RW：

```c
mpte_b = 0x3ULL |
         (0x3ULL << 11);
```

得到：

```text
MPTE B = 0x0000000000001803
```

这两个值可以直接用作第一阶段仿真调试的测试向量，前提是表项其余权限字段均为零，且平台使用上述叶表项格式。

### 6.4 一个基本的权限修改函数

以下是用于说明位域修改的参考代码。

```c
static uint64_t mpte_replace_xwr(uint64_t old,
                                 uint64_t pa,
                                 uint8_t xwr)
{
    unsigned int slot;
    unsigned int shift;
    uint64_t mask;

    slot = (pa >> 12) & 0xf;
    shift = 8 + slot * 3;

    mask = 0x7ULL << shift;

    return (old & ~mask) |
           ((uint64_t)(xwr & 0x7) << shift);
}
```

实际使用时必须额外完成：

- 验证 MPTE 为合法普通最低级叶表项。
- 验证 PA 属于当前 MPTE 覆盖的地址范围。
- 验证物理地址对齐。
- 验证 XWR 编码。
- 获取必要的写保护锁。
- 使用对齐、整宽的表项访问。
- 完成硬件同步。
- 处理并发更新和回滚。

---

### 6.5 一个非常容易被忽略的并发问题

假设两个 Parcel 使用不同的物理页面。

```text
Parcel A → P0
Parcel B → P1
```

这两个物理页归属于同一个 MPTE。

两个 hart 同时更新它。

| 时刻 | Hart 0 | Hart 1 |
|---|---|---|
| T0 | 读取 MPTE = 0x3 | |
| T1 | | 读取 MPTE = 0x3 |
| T2 | 设置 XWR[5] | |
| T3 | | 设置 XWR[6] |
| T4 | 写回 MPTE | |
| T5 | | 写回 MPTE |

最终 Hart 1 写回的表项会覆盖 Hart 0 的修改。

这里产生一个直接的工程要求。

**Parcel 级别的锁无法完整保护 MPTE 级别的并发更新。**

即使每个 Parcel 都存在自己的 `busy` 标志，两个 Parcel 还是可能同时修改同一个 64-bit MPTE。

第一阶段我建议直接使用 Domain 级别的 MPT 更新串行化机制。

后续性能优化再考虑表页锁、MPTE 粒度锁、原子更新以及事务合并。

---

### 6.6 另一个非常重要的问题，授权范围大于逻辑 Buffer

回到前面的例子。

```text
Logical Buffer Size = 8192 bytes

Physical Pages      = 3

MPT Granted Size    = 12288 bytes
```

多出来了 4096 字节。

| 页 | Buffer 使用 | 额外暴露 |
|---|---:|---:|
| P0 | 128 B | 3968 B |
| P1 | 4096 B | 0 B |
| P2 | 3968 B | 128 B |

MPT 的最低保护粒度为页。

如果 Linux 用户注册的是一块普通堆内存，首尾页中可能还存在其他对象。

即使 OP-TEE 严格检查 `offset` 和 `size`，从 Domain 级硬件权限来看，这三个页面整体已经授权。

因此必须明确区分两类要求。

- 如果信任 OP-TEE Core 对额外字节进行软件访问控制，可以依靠经过验证的 MOBJ 和参数范围。
- 如果需要通过硬件保证额外字节也不可见，就需要使用独占页面、专用内存池或 Bounce Buffer。

对于你们的第一版 SMMPT 验证，我建议优先使用独占的共享候选页池。这样能将硬件授权问题和 Linux 任意用户页面的复杂生命周期分开验证。

---

# 第四部分　分析现有社区代码究竟实现到了哪里

## Chapter 7　现有软件基线

这次我具体对照了以下几个公开实现和规范快照。

| 组件 | 本次分析基线 |
|---|---|
| OP-TEE OS | [RPMI 实验代码，46b9e1ec](https://github.com/qc-azarrabi/optee_os/tree/46b9e1ecf9a2cd211c1c8aece7954625db9662e0) |
| Linux | [RPMI 实验代码，6bd53111](https://github.com/qc-azarrabi/linux/tree/6bd5311149113286017e5152d420811ad3aed39f) |
| OpenSBI | [RPMI TEE 实验代码，0a5f1527](https://github.com/qc-azarrabi/opensbi/tree/0a5f15274d2a477d0577cd880b6a7565c3ebb981) |
| OP-TEE Build | [RISC-V RPMI QEMU 实验环境](https://github.com/qc-azarrabi/build/blob/f41394f0995e1988a5bde6f486a618a3cb6aad00/qemu_riscv64_rpmi.md) |
| RPMI | [TEE Services 工作稿](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc) |
| SMMPT | [SDAP 规范快照](https://github.com/riscv/riscv-smmtt/tree/69b7da33e40652472ceed79f6bcd22ea59c4a6f8) |
| OpenSBI MPT | [Smsd RFC v7](https://lore.kernel.org/opensbi/20261102043400.287938-1-rahul.pathak@oss.qualcomm.com/) |

目前可以确认，Linux RPMI Backend 和 OpenSBI Smsd 方向都已经存在公开的 RFC 工作。OpenSBI 的 RFC v7 已经包含相当具体的 MPT 管理代码。[lists-ec2.trustedfirmware.org](https://lists-ec2.trustedfirmware.org/archives/list/op-tee@lists.trustedfirmware.org/thread/YQIPFG65UB6ZHZAGZPUHYXST4GO44JIQ/?utm_source=chatgpt.com)

但是要注意，这些实现来自不同的开发分支和补丁系列，不能直接假定它们已经集成为一套完成动态硬件授权的系统。

### 7.1 当前最关键的缺口在哪里

请重点看 OpenSBI 的这个文件。

[lib/utils/mpxy/rpmi_tee_memory.c](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/rpmi_tee_memory.c#L108-L192)

在该文件中，已经明确预留了六个内存保护函数。

```c
parcel_protect_check()
parcel_protect_create()
parcel_protect_accept()
parcel_protect_release()
parcel_protect_reclaim()
parcel_protect_disconnect()
```

其中当前实验后端使用：

```c
CONFIG_FDT_MPXY_RPMI_TEE_TEST_SHARED_RAM
```

`parcel_protect_check()` 检查创建者和接收者是否已经具有对应物理区域的 RW 权限。

其余五个函数目前的核心行为都是：

```c
return 0;
```

并且在没有开启测试后端时，该版本直接触发编译错误。

所以目前实验环境的实际情况是：

```mermaid
flowchart TB
    A["Linux 创建 Memory Parcel"]
    B["OpenSBI 检查双方已有 RW"]
    C["OP-TEE 接受 Memory Parcel"]
    D["OP-TEE 映射并访问"]
    E["OP-TEE RELEASE"]
    F["Linux RECLAIM"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    B -.-> G["物理权限预先配置"]
    C -.-> H["没有动态增加权限"]
    E -.-> I["没有动态撤销权限"]
```

这已经可以验证相当多的功能，包括：

- RPMI 通信。
- Memory Parcel 描述。
- 分段传输。
- OP-TEE MOBJ 创建。
- 非连续内存映射。
- TA 调用。
- RPC。
- 共享内存注销。

但无法据此证明 SMMPT 动态隔离已经生效。

**这六个保护函数，就是我们将 Parcel 生命周期与 SMMPT 权限生命周期连接起来的第一组核心入口。**

---

## Chapter 8　OpenSBI Smsd RFC 可以复用哪些能力

在另一套 OpenSBI RFC v7 补丁中，已经存在如下接口。

```c
sbi_mpt_hart_activate()

sbi_mpt_hart_activate_for_domain()

sbi_mpt_share_region()

sbi_mpt_unshare_region()

sbi_mpt_query_access()
```

主要涉及：

```text
include/sbi/sbi_hart_mpt.h
lib/sbi/sbi_hart_mpt.c
lib/sbi/sbi_mpt.c
```

尤其值得研究的是：

```c
int sbi_mpt_share_region(
    u32 src_sdid,
    u32 dst_sdid,
    unsigned long pa,
    unsigned long size,
    u8 dst_xwr);
```

以及：

```c
int sbi_mpt_unshare_region(
    u32 sdid,
    unsigned long pa,
    unsigned long size);
```

对应的底层实现还包含普通叶拆分、NAPOT 降级、页表分配及范围更新等操作。[lore-kernel.gnuweeb.org](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-6-rahul.pathak@oss.qualcomm.com/?utm_source=chatgpt.com)

这给我们提供了非常有价值的参考。

但从 Memory Parcel 的要求来看，还存在以下差距。

| 能力 | RFC v7 已提供的基础 | 集成仍需完成 |
|---|---|---|
| MPT 初始化 | Domain 初始化与建表 | 适配目标平台地址布局 |
| Domain 激活 | `mmpt` 上下文激活 | 与 RPMI Domain Switch 联调 |
| 单段授权 | `share_region()` | 多 Block 整体提交 |
| 单段撤权 | `unshare_region()` | 多 Block 整体撤销 |
| 权限查询 | `query_access()` | 软件所有权与硬件权限联合校验 |
| MPT 同步 | 本地 MPT Fence | 16 hart 同步与确认 |
| 表项拆分 | 动态分配和拆分 | 事务预分配与失败回滚 |
| Region 管理 | 固定区域记录 | 大量动态、碎片化 Parcel |
| 错误恢复 | 单次 API 返回值 | 断连、超时、结果未知时的恢复 |

特别需要避免下面这种看似简单的直接集成。

```c
for_each_block(parcel, block) {
    ret = sbi_mpt_share_region(
        src_sdid,
        dst_sdid,
        block->pa,
        block->size,
        XWR_RW);

    if (ret)
        return ret;
}
```

假设：

```text
Block 0 → SUCCESS
Block 1 → SUCCESS
Block 2 → OUT_OF_MEMORY
```

这时候整个 ACCEPT 返回失败，但是前两个 Block 可能已经被授权。

即使后续尝试回滚，也必须考虑其他 hart 在此期间是否已经能够访问前两个 Block。

我们需要在这些单段操作之上增加完整的 Parcel 事务管理。

---

# 第五部分　OpenSBI/RDSM 的具体开发工作

## Chapter 9　TODO-01：建立真正的物理内存保护基线

### 9.1 修改平台内存布局

实验工程中需要重点关注：

[firmware.dts](https://github.com/qc-azarrabi/build/blob/f41394f0995e1988a5bde6f486a618a3cb6aad00/br-ext/board/qemu/riscv64-rpmi/firmware.dts#L61-L85)

当前测试配置让 OP-TEE Domain 预先具有普通 RAM 的读写权限。

如果保留这种配置，即使后续实现了动态 MPTE 修改，也很难证明初始状态正确。

建议第一阶段将内存划分为以下区域。

| 物理区域 | Linux | OP-TEE | 动态授权 |
|---|---|---|---|
| OpenSBI Firmware | NONE | NONE | 禁止 |
| RDSM 数据 | NONE | NONE | 禁止 |
| MPT Tables | NONE | NONE | 禁止 |
| OP-TEE Core RAM | NONE | RW/RX | 禁止 |
| TA RAM | NONE | RW，按页表细分 | 禁止 |
| Linux Private RAM | RW/RX | NONE | 默认禁止 |
| Dynamic SHM Candidate Pool | RW | NONE | 允许 |
| MPXY Control Buffer | 按通道配置 | 按通道配置 | 静态控制通道 |
| UART MMIO | 平台策略 | 平台策略 | 禁止 |

这里需要将两个概念严格分离。

```text
Shareable Memory
```

代表允许将来进行动态授权的内存。

```text
Currently Accessible Memory
```

代表当前已经具备访问权限的内存。

一个区域完全可以属于前者，同时不属于后者。

### 开发清单

- [ ] 确定 SMMPT 硬件支持的 MODE。
- [ ] 在所有 hart 验证 SDID 位数。
- [ ] 确认 `mmpt` CSR 的实际 WARL 行为。
- [ ] 完成 Linux Domain 初始 MPT 创建。
- [ ] 完成 OP-TEE Domain 初始 MPT 创建。
- [ ] 为 MPT 表页预留 M-mode 私有内存。
- [ ] 从 OP-TEE 静态授权中移除动态候选池。
- [ ] 保留 RPMI/MPXY 必须使用的控制通道。
- [ ] 排除所有固件、MPT 表、TEE 私有 RAM 和 MMIO。
- [ ] 确认 PMP 不会阻止后续合法动态授权。
- [ ] 删除测试后端依赖，新增真实保护后端配置。
- [ ] 在硬件不支持时禁止自动退回预共享模式。

### 验收标准

在尚未创建任何 Parcel 时：

```text
Linux read P0      → SUCCESS
Linux write P0     → SUCCESS

OP-TEE read P0     → ACCESS FAULT
OP-TEE write P0    → ACCESS FAULT
```

验证时需要在专用测试环境保持有效的 OP-TEE S-stage PTE，避免把普通 Page Fault 当成 MPT 拦截。

---

## Chapter 10　TODO-02：建立 Parcel 与物理页面的所有权记录

### 10.1 为什么仅有 MPTE 还不够

MPTE 描述的是访问权限。

例如：

```text
Linux  XWR = RW
OP-TEE XWR = RW
```

单纯从这两个值，无法确定：

- 哪个 Endpoint 创建了 Parcel。
- 哪个 Parcel 拥有这个页面的授权记录。
- 页面是不是通过其他方式预共享。
- 当前操作属于 SHARE 还是 LEND。
- 页面在授权之前具有什么权限。
- 哪个请求可以撤销本次授权。

所以 RDSM 还需要受保护的软件元数据。

建议扩展现有 `struct tee_parcel`，或者通过独立对象关联保护记录。

```c
struct parcel_page_record {
    uint64_t pa;

    uint8_t creator_original_xwr;
    uint8_t creator_current_xwr;

    uint8_t receiver_original_xwr;
    uint8_t receiver_current_xwr;
};

struct parcel_protection {
    struct sbi_domain *creator;
    struct sbi_domain *receiver;

    struct parcel_page_record *pages;

    uint32_t page_count;

    uint64_t generation;
    uint64_t transaction_id;

    enum parcel_protection_state state;

    struct sbi_hartmask target_harts;
    struct sbi_hartmask ack_harts;
};
```

这个结构只是参考设计。实际量产实现可以按照连续区间压缩，避免每页产生过多元数据。

### 10.2 必须建立的安全不变量

#### Invariant 1

同一个物理页面不能同时属于两个独立的有效 Parcel。

RPMI 工作稿明确限制 Parcel 内部以及 Parcel 之间的物理内存重叠。

#### Invariant 2

创建者必须具备合法且可授予的原始访问权限。

#### Invariant 3

目标接收者只能获得请求范围内的权限。

#### Invariant 4

所有物理区间都必须经过可信固件校验。

#### Invariant 5

页面保留记录必须覆盖整个 Parcel 生命周期，包括 RELEASE 完成之后到 RECLAIM 之前的阶段。

#### Invariant 6

发生任何无法确认的硬件更新结果时，禁止普通回收流程继续释放页面。

### 开发清单

- [ ] 建立 Parcel ID 到保护记录的关联。
- [ ] 建立物理区间到 Parcel 的反向查询。
- [ ] 保存创建者原始 XWR。
- [ ] 保存接收者原始 XWR。
- [ ] 检查同一请求内部的区间重叠。
- [ ] 检查多次 APPEND 之间的区间重叠。
- [ ] 检查不同 Parcel 之间的区间重叠。
- [ ] 检查地址加长度溢出。
- [ ] 检查零长度、非法页数和超出物理地址宽度的输入。
- [ ] 验证真实 Endpoint 与 Domain 的绑定关系。
- [ ] 为断连及 ID 重用建立内部代次管理。
- [ ] 保留结果未知事务的恢复信息。

---

## Chapter 11　TODO-03：实现六个 Memory Protection Backend 函数

这部分可以作为 OpenSBI 适配任务的核心设计说明。

### 11.1 `parcel_protect_check()`

当前实验代码主要检查：

```text
Creator 具备 RW
Receiver 已经具备 RW
```

引入真实动态保护后，首版策略应该检查：

```text
Creator 拥有合法 RW
Receiver 尚未获得任何权限
Region 属于可共享候选区域
Region 未被其他 Parcel 占用
```

参考设计：

```c
static int parcel_protect_check(struct tee_parcel *p)
{
    struct sbi_domain *src;
    struct sbi_domain *dst;
    struct tee_block *block;

    src = rpmi_tee_endpoint_domain(p->creator);
    dst = rpmi_tee_endpoint_domain(p->receiver);

    if (!src || !dst || src == dst)
        return SBI_EINVAL;

    for_each_parcel_block(p, block) {
        if (!valid_physical_range(block))
            return SBI_EINVAL;

        if (!is_shareable_memory(block))
            return SBI_EDENIED;

        if (!creator_owns_region(src, block))
            return SBI_EDENIED;

        if (receiver_has_access(dst, block))
            return SBI_EDENIED;

        if (reserved_by_other_parcel(p, block))
            return SBI_EDENIED;
    }

    return 0;
}
```

其中辅助函数均为建议新增的实现。

**验收重点：执行 CHECK 不允许改变任何硬件权限。**

---

### 11.2 `parcel_protect_create()`

调用时机是完成 CREATE 或最后一次 APPEND FINALIZE。

第一阶段 SHARE 模式下：

```text
Linux RW → RW
TEE NONE → NONE
```

因此可以不修改 MPTE，但仍需要完成软件安全记录。

- 固化物理页面列表。
- 保存原始权限。
- 确认所有权。
- 完成区间保留。
- 冻结最终 Parcel 描述。
- 为后续 ACCEPT 建立保护上下文。

后续支持 LEND 时，需要在这里撤销创建者访问权限并完成同步。

---

### 11.3 `parcel_protect_accept()`

这是授予物理访问权限的核心入口。

当前代码的两个调用位置分别位于：

- `parcel_accept()`。
- `parcel_accept_memory()`。

参考 [OpenSBI ACCEPT 处理实现](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/rpmi_tee_memory.c#L589-L740)。

这里必须支持分段接受。

假设一个 Parcel 包含三个 Block，当前 RPMI Message Buffer 每次只能返回一个 Block。

| 请求 | RETURNED | REMAINING | OP-TEE MPT |
|---|---:|---:|---|
| ACCEPT | 1 | 2 | NONE |
| ACCEPT_MEMORY | 1 | 1 | NONE |
| ACCEPT_MEMORY | 1 | 0 | 全部 RW |

重要的是，OP-TEE 可以先得到一部分物理地址描述，但直到完整接受成功之前，不能获得相应的物理访问权限。

这也是 [RPMI ACCEPT 服务定义](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L2069-L2083) 明确要求的语义。

建议实现流程：

```mermaid
flowchart TD
    A["最终 ACCEPT 请求"]
    B{"完整验证通过"}
    C["预分配 MPT 及事务资源"]
    D["阻止目标域并发进入"]
    E["等待访问者进入可信上下文"]
    F["提交所有 MPTE 更新"]
    G["发布更新并同步目标 hart"]
    H{"全部确认"}
    I["提交 ACCEPTED 状态"]
    J["恢复目标域运行"]
    K["返回成功"]
    R["恢复旧表项并重新同步"]
    Q["隔离页面并记录错误"]

    A --> B
    B -->|否| Q
    B -->|是| C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|是| I
    I --> J
    J --> K
    H -->|否| R
    R -->|无法确认| Q
```

上图中的错误分支采取保守处理。对于能够确定尚未修改硬件的普通输入错误，可以直接拒绝并释放本次临时资源。

---

### 11.4 `parcel_protect_release()`

这是我认为整个项目安全性最重要的函数之一。

其目标是撤销接收者的访问能力。

一个完整的撤权流程至少需要完成：

1. 阻止新的授权和引用进入。
2. 确认正常的软件使用者已经退出。
3. 阻止其他目标 hart 在更新期间继续使用原权限。
4. 完成平台要求的在途访问排空。
5. 修改接收者的 MPTE。
6. 发布所有 MPTE 修改。
7. 执行本地和远端 MPT 同步。
8. 收集所有必要的确认。
9. 更新 Parcel 软件状态。
10. 返回成功。

首版 SHARE 的结果：

```text
Linux MPT  RW → RW
TEE MPT    RW → NONE
```

RELEASE 还必须区分两种情况。

| 原状态 | 操作 |
|---|---|
| ACCEPTING | 取消尚未完成的接受，不需要撤掉尚未授予的权限 |
| ACCEPTED | 撤销此前已经实际授予的硬件权限 |

---

### 11.5 `parcel_protect_reclaim()`

RECLAIM 表示创建者要求结束整个 Parcel 生命周期。

成功之前需要确认：

```c
receiver_has_no_claim()
receiver_permissions_revoked()
no_pending_mpt_transaction()
creator_permissions_restored()
no_unresolved_disconnect()
```

随后才能：

```c
release_region_reservation();
remove_parcel_registry();
free_protection_metadata();
release_parcel_id();
```

这里还发现了一个值得你们在实现时特别关注的版本差异。

RPMI 工作稿允许创建者在接收者处于分段 ACCEPT 过程中执行 RECLAIM，终止尚未完成的接受。

而当前分析的 OpenSBI 实验分支对 `ACCEPTING` 和 `ACCEPTED` 都直接返回拒绝。

可以对照：

- [RPMI RECLAIM 规范](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L2592-L2618)
- [OpenSBI parcel_reclaim()](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/rpmi_tee_memory.c#L791-L843)

建议首先冻结你们项目采用的 RPMI 规范版本，并针对这个差异单独建立测试用例。

---

### 11.6 `parcel_protect_disconnect()`

这是非常容易被低估的功能。

假设 OP-TEE 因为某种异常发生 Panic。

```text
Parcel A → ACCEPTED
Parcel B → ACCEPTED
Parcel C → ACCEPTING
```

此时 Linux 可能仍在等待 RPC 返回。

如果 OpenSBI 仅仅将 OP-TEE Endpoint 标记为 disconnected，而没有撤销 MPT 权限，那么旧权限可能继续存在。

需要实现的完整逻辑包括：

- [ ] 阻止失效 Endpoint 发起新请求。
- [ ] 阻止正在运行的授权事务迟到提交。
- [ ] 找出该 Endpoint 所有已接受 Parcel。
- [ ] 撤销已经生效的硬件权限。
- [ ] 取消尚未生效的 ACCEPT。
- [ ] 完成跨 hart 同步。
- [ ] 处理 Endpoint 重启产生的身份代次变化。
- [ ] 清理创建者消失及双方重启的情况。
- [ ] 无法确认撤权时保留隔离记录。

当前 [OpenSBI disconnect 代码](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/rpmi_tee_memory.c#L1019-L1048) 已经预留了保护后端入口，但动态保护仍然需要具体实现。

---

# 第六部分　实现真正可靠的 MPT 更新事务

## Chapter 12　TODO-04：将多个 MPTE 修改组织成一个事务

### 12.1 为什么必须引入事务

继续使用之前的例子。

```text
Parcel
 ├─ Block 0
 │   ├─ P0
 │   └─ P1
 └─ Block 1
     └─ P2
```

最终需要修改：

```text
MPTE A
MPTE B
```

一次 64-bit 原子写可以解决单个 MPTE 的撕裂问题。

但无法让两个不同地址的 MPTE 自动成为一个原子事务。

因此我们需要在软件中建立事务提交机制。

### 12.2 建议的数据结构

```c
struct mpt_change {
    uint64_t *entry;

    uint64_t mask;

    uint64_t old_bits;
    uint64_t new_bits;

    bool applied;
};

struct mpt_transaction {
    uint64_t transaction_id;

    struct sbi_domain *domain;

    struct mpt_change *changes;

    unsigned int change_count;

    struct sbi_hartmask target_harts;
    struct sbi_hartmask ack_harts;

    enum transaction_state state;
};
```

### 12.3 为什么要保存 mask

假设 MPTE A 同时包含两个独立 Parcel 的页面。

```text
XWR[5] → Parcel A
XWR[6] → Parcel B
```

如果 Parcel A 失败，直接执行：

```c
*entry = old_entry;
```

可能覆盖后来 Parcel B 完成的合法更新。

安全的字段级恢复方式应该是：

```c
restored = (current & ~mask) |
           (old_bits & mask);
```

同时还需要通过锁和事务所有权保证对应字段没有被其他请求非法接管。

### 12.4 建议提交框架

下面是核心伪代码，函数名属于建议新增接口。

```c
int parcel_grant_transaction(struct tee_parcel *p)
{
    struct mpt_transaction tx;
    int rc;

    rc = mpt_tx_prepare(&tx, p);
    if (rc)
        return rc;

    rc = domain_begin_update(tx.domain);
    if (rc)
        goto abort_prepare;

    rc = domain_quiesce_harts(&tx);
    if (rc)
        goto recover;

    rc = mpt_tx_apply(&tx);
    if (rc)
        goto recover;

    rc = mpt_tx_publish_and_sync(&tx);
    if (rc)
        goto recover;

    rc = parcel_commit_granted(p, &tx);
    if (rc)
        goto recover;

    domain_end_update(tx.domain);
    mpt_tx_finish(&tx);

    return 0;

recover:
    rc = mpt_tx_recover_or_quarantine(&tx, p);
    return rc;

abort_prepare:
    mpt_tx_discard(&tx);
    return rc;
}
```

`recover` 路径必须接管事务资源和 Domain 运行控制权。

如果无法证明回滚成功，不能无条件执行 `domain_end_update()`。

### 12.5 我建议第一阶段预建最低级 MPT

对于专用共享候选池，可以在系统初始化时就完成最低级 MPT 的分配。

例如：

```text
Dynamic SHM Pool = 256 MiB

每个最低级表覆盖 = 32 MiB

最低级表数量    = 8
```

假设候选区域满足 32 MiB 边界对齐，则每个 Domain 的最低级表空间为：

```text
8 × 4 KiB = 32 KiB
```

还需要另外考虑上级表和表池管理开销。

这样在运行时 ACCEPT 和 RELEASE 过程中，可以暂时避免：

- 动态分配 MPT 表页。
- 大叶拆分。
- NAPOT 降级。
- 非叶表项更新。
- 动态建表失败。
- 复杂的表结构回滚。

第一版只需要更新已经存在的最低级 MPTE 中的 XWR。

这对于 Palladium 或 ZeBu 上的原型验证非常有价值，能够显著减少问题定位的维度。

---

# 第七部分　OP-TEE 内部究竟需要修改什么

## Chapter 13　TODO-05：理解 OP-TEE 的 MOBJ 与 Parcel 绑定

这部分回到你最关心的 OP-TEE OS 本身。

### 13.1 真正的调用链

在现有 RPMI 实验实现中，普通调用参数的处理路径大致如下。

```mermaid
flowchart TD
    A["yielding_call_with_arg"]
    B["mobj_rpmi_get_by_cookie"]
    C["rpmi_shm_get"]
    D{"已有缓存对象"}
    E["get_entry"]
    F["rpmi_parcel_accept"]
    G["rpmi_tee_memory_accept"]
    H["OpenSBI parcel_accept"]
    I["parcel_protect_accept"]
    J["MPT 授权与同步"]
    K["验证并保存物理页列表"]
    L["返回 MOBJ"]
    M["mobj_inc_map"]
    N["访问 OP-TEE Message"]

    A --> B --> C --> D
    D -->|是| E
    D -->|否| F
    F --> G --> H --> I --> J --> K
    K --> E --> L --> M --> N
```

这里 `MPT 授权与同步` 是我们需要新增的保护后端。

对应源码：

- [optee_rpmi_thread.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_thread.c#L58-L116)
- [optee_rpmi_shm.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_shm.c#L448-L595)
- [rpmi_tee.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/rpmi_tee.c#L277-L438)

---

### 13.2 `mobj_rpmi_get_by_cookie()`

该函数根据 global_id 查找对应的 Memory Parcel。

当前代码还从 Trusted Thread 的线程数据中获取调用者身份：

```c
thread_get_tsd()->rpmi_caller_id
```

实际对象索引相当于：

```text
(creator_id, global_id)
```

在当前 Linux RPMI 实验实现中，global_id 由 nonce 和 Parcel ID 组成。

```c
global_id = ((uint64_t)nonce << 32) |
            parcel_id;
```

这里的 nonce 是对象身份校验的一部分，不能将它理解为秘密凭据。

真正的授权仍需依赖经过认证的 Endpoint 身份和固件中的授权记录。

### TODO

- [ ] 验证 `creator_id` 来源可信。
- [ ] 验证 global_id 中的 nonce。
- [ ] 验证 Parcel ID。
- [ ] 禁止跨 Endpoint 复用 MOBJ。
- [ ] 处理 Endpoint 断连重建。
- [ ] 处理旧 global_id 延迟到达。
- [ ] 处理多个 Trusted Thread 同时首次接受同一 Parcel。

---

### 13.3 `rpmi_parcel_accept()`

当前代码完成的主要工作包括：

```c
rpmi_tee_memory_accept()
```

随后对每个物理页执行类似检查：

```c
core_pbuf_is(CORE_MEM_NON_SEC,
             pages[n],
             SMALL_PAGE_SIZE)
```

之后：

```c
parcel->pages = calloc(...);

memcpy(parcel->pages, pages, ...);

parcel->mobj.ops = &parcel_ops;
parcel->mobj.size = ...;
parcel->mobj.phys_granule = ...;
```

最后发布 MOBJ 并获取第一次引用。

这里需要特别理解一个状态窗口。

```text
OpenSBI ACCEPT 已经成功
SMMPT 已经授予 RW

但是 OP-TEE 还没有完成 MOBJ 初始化
```

如果此时：

```c
parcel->pages = calloc(...);
```

失败了怎么办？

那就发生了：

```text
硬件权限已经生效
软件对象创建失败
```

因此必须执行补偿操作。

```text
ACCEPT SUCCESS
    → MOBJ allocation failed
    → RELEASE
    → 确认硬件撤权
    → 清理本地记录
```

当前实现已经存在 `needs_release` 这样的设计，说明开发者已经考虑到了接受后失败的情况。

真正集成 SMMPT 时，还需要继续完善补偿 RELEASE 自身失败之后的处理。

---

## Chapter 14　TODO-06：区分四种引用与权限

在 OP-TEE 内部，至少需要区分以下四个状态。

| 变量或状态 | 含义 |
|---|---|
| `mobj.refc` | 当前还有多少对象使用者 |
| `mapcount` | 当前 Core VA 映射的借用计数 |
| `activation_pins` | 对象激活及最后引用回调期间的并发保护 |
| Firmware ACCEPTED | 接收方仍持有物理访问授权 |

它们之间没有简单的一一对应关系。

### 14.1 `mobj_inc_map()` 与 `mobj_dec_map()`

它们管理 OP-TEE Core 对象映射。

```c
mobj_inc_map(mobj);

va = mobj_get_va(mobj, offset, size);

process_buffer(va);

mobj_dec_map(mobj);
```

当 `mapcount` 变为零时，可以解除当前 Core VA 的映射。

但不能在这里直接无条件调用：

```c
rpmi_tee_memory_release();
```

因为可能还有 User TA、其他内核路径或 RPC 子对象正在使用相同的父对象。

### 14.2 `mobj_put()`

当最后一个 MOBJ 使用者退出时，会进入当前 Parcel 对象的 `.free` 回调。

当前代码中：

```c
.free = parcel_inactivate
```

参考 [parcel_inactivate() 实际实现](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_shm.c#L123-L140)。

对象进入：

```text
RPMI_SHM_INACTIVE
```

后续相同的 `(creator_id, global_id)` 再次被使用时，可以直接从缓存重新激活对象。

这实际上引出了两种可以选择的产品策略。

| 对比项 | 注册期授权 | 调用期授权 |
|---|---|---|
| 首次调用 | ACCEPT | ACCEPT |
| 调用结束 | 缓存 ACCEPTED | RELEASE |
| 再次调用 | 复用 | 重新 ACCEPT |
| MPTE 更新频率 | 较低 | 较高 |
| 跨 hart 同步代价 | 较低 | 较高 |
| 物理授权持续时间 | 整个注册期 | 实际使用期 |
| 与当前实验分支兼容性 | 高 | 需要额外改造 |

我建议你们第一阶段保留注册期授权策略。

这样可以先证明软硬件生命周期一致，随后再根据产品的最小权限要求和性能数据决定是否缩短授权窗口。

---

## Chapter 15　TODO-07：修正 RELEASE 失败处理

这是本次源码分析中，我认为最值得优先修改的 OP-TEE 部分。

目前代码中的 `release_entry()` 是一个 `void` 函数。

其行为可以概括为：

```c
static void release_entry(...)
{
    if (needs_release) {
        res = rpmi_tee_memory_release(...);

        if (res)
            EMSG(...);
    }

    remove_entry_from_list();

    free(parcel->pages);
    free(parcel);
}
```

可以查看 [release_entry() 原始实现](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_shm.c#L377-L401)。

同时 `rpmi_shm_unregister()` 在执行该函数之后返回成功。

这在当前预共享测试模型下，可以继续完成很多软件功能验证。

但动态硬件授权引入后，存在下面的情况。

```text
RELEASE 请求发送
    ↓
MPT 撤权失败或结果未知
    ↓
OP-TEE 打印错误
    ↓
删除本地 Parcel 对象
    ↓
UNREGISTER 返回成功
```

此时 OP-TEE 丢失了最后的本地恢复记录。

虽然固件还应通过 RECLAIM 校验阻止错误回收，但 OP-TEE 本身也需要正确地传递失败状态。

### 建议修改

将函数修改为可返回结果。

```c
static TEE_Result release_entry(...)
{
    TEE_Result res;

    res = rpmi_tee_memory_release(...);

    if (res != TEE_SUCCESS) {
        parcel_mark_release_pending(parcel);
        return res;
    }

    parcel_remove_from_registry(parcel);

    free(parcel->pages);
    free(parcel);

    return TEE_SUCCESS;
}
```

实际实现还应区分明确失败和通信结果未知，保存对应的恢复状态。

建议新增本地状态：

```c
RPMI_SHM_RELEASE_PENDING
RPMI_SHM_RECOVERY_REQUIRED
```

以上都是建议新增的内部状态。

### TODO

- [ ] 修改 `release_entry()` 的返回类型。
- [ ] 将 RELEASE 结果向 `rpmi_shm_unregister()` 传递。
- [ ] 释放过程中禁止新 MOBJ 借用。
- [ ] 保留失败后的 Parcel 身份信息。
- [ ] 对结果未知的 RELEASE 建立恢复流程。
- [ ] 正确处理并发 unregister。
- [ ] 正确处理 `activation_pins` 尚未释放。
- [ ] 避免在自旋锁内部调用耗时的 RPMI 同步操作。
- [ ] 恢复完成之前禁止再次发布对象。
- [ ] 处理已经 ACCEPT 但 MOBJ 初始化失败的补偿 RELEASE。

---

## Chapter 16　TODO-08：将 TA VM 映射纳入生命周期

你之前已经深入研究过：

```c
sys_map_zi()
sys_map_ta_bin()
fobj_ta_mem_alloc()
mobj_with_fobj_alloc()
vm_map()
```

现在可以把这些知识与 RPMI Parcel 连接起来。

### 16.1 TA 私有内存与共享内存的区别

| 项目 | TA Private Memory | RPMI Shared Memory |
|---|---|---|
| 物理页来源 | OP-TEE 内存分配器 | Linux |
| MOBJ 类型 | TA memory / fobj 相关对象 | RPMI Parcel MOBJ |
| Domain 权限 | 通常预先属于 TEE | 动态接受获得 |
| TA VA | OP-TEE VM 管理 | OP-TEE VM 管理 |
| 释放后 | 返回 TEE 内存池 | 结束授权后由 Linux 回收 |
| MPT 变化 | 普通 TA 分配通常不需要 | ACCEPT / RELEASE 时改变 |

因此你们第一阶段不需要在所有 `fobj_ta_mem_alloc()`、`vm_map()` 或普通页表更新操作中增加 SMMPT 调用。

真正需要重点关注的是跨 Domain 内存授权边界。

### 16.2 普通 TA 参数的调用链

在当前 RPMI 实验分支中：

[core/tee/entry_std.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/tee/entry_std.c#L102-L133)

包含：

```c
set_pmem_param()
```

其核心工作是：

```c
mobj_rpmi_get_by_cookie(key, &mem->mobj);
```

随后执行：

```c
if (mem->offs > mem->mobj->size ||
    mem->size > mem->mobj->size - mem->offs)
    return TEE_ERROR_SECURITY;
```

接下来才进入 TA 参数映射路径。

![](img/ta_invocation_procedure.png)

对应源码可进一步阅读 [core/mm/vm.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/mm/vm.c#L911-L1088)。

### 16.3 需要逐项检查的映射关系

- [ ] TA 参数映射是否持有父 MOBJ 引用。
- [ ] `vm_clean_param()` 是否覆盖所有正常退出路径。
- [ ] TA Panic 时是否清理共享参数映射。
- [ ] Session 被关闭时是否释放相关对象。
- [ ] PTA 临时映射是否正确执行 `mobj_dec_map()`。
- [ ] 子视图是否保持父对象有效。
- [ ] 多个参数引用同一个 Parcel 时是否正确累计引用。
- [ ] 同一个 Parcel 的不同 offset 是否正确校验。
- [ ] Core VA 和 User VA 的 TLB 失效是否正确。
- [ ] 确保 RELEASE 前没有合法软件使用者仍依赖该页面。

---

# 第八部分　RPC 是整个生命周期中最复杂的场景之一

## Chapter 17　TODO-09：处理 Trusted Thread 挂起和恢复

假设 TA 正在执行一个需要访问文件系统的操作。

```c
TEE_OpenPersistentObject(...);
```

OP-TEE 可能需要向 Linux 发起 RPC。

此时整个执行流程类似下面这样。

![](img/rpc_procedure.png)

当 CPU 已经切回 Linux 时：

```text
Current Domain = Linux
Trusted Thread = SUSPENDED
MOBJ refcount  > 0
Parcel         = ACCEPTED
TEE MPT        = RW
```

这是一个合法状态。

所以一定要避免将下面两个事件错误地绑定在一起。

```text
Domain Switch
Memory Parcel RELEASE
```

Domain Switch 负责切换当前执行上下文。

Parcel RELEASE 负责结束一笔内存授权。

二者具有完全不同的生命周期。

---

### 17.1 当前 OP-TEE RPMI 中有三类内存需要跟踪

| 内存 | 用途 | 生命周期 |
|---|---|---|
| Command Argument | `optee_msg_arg` | 整个调用 |
| RPC Argument | RPC 控制参数 | 整个调用及 RPC |
| RPC Payload | 文件、存储、TA 加载等数据 | 特定 RPC 操作 |

在当前代码中，Command Argument 与 RPC Argument 可以位于同一个 Parcel 的不同区域。

`yielding_call_with_arg()` 已经检查了：

- 参数范围。
- 地址对齐。
- 参数大小。
- Command 和 RPC 区域是否重叠。

同时 RPC Payload 可能拥有独立的 Parcel。

尤其需要检查：

[optee_rpmi_thread.c 中的 release_payload()](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_thread.c#L264-L293)。

正确顺序应当是：

```text
mobj_dec_map()
    ↓
mobj_put()
    ↓
rpmi_shm_unregister()
    ↓
RELEASE 成功
    ↓
OPTEE_RPC_CMD_SHM_FREE
    ↓
Linux RECLAIM
    ↓
Linux Free Pages
```

这里 `release_payload()` 已经检查注销返回值，但前面提到的 `release_entry()` 错误传播问题会影响该检查的可靠性。

### TODO

- [ ] RPC 挂起期间保持 Command MOBJ。
- [ ] 保持 RPC Argument 映射及引用。
- [ ] 保持仍在使用的 Payload MOBJ。
- [ ] 对 suspended thread 的注销操作返回 BUSY 或延迟处理。
- [ ] 检查 RPC 恢复时的调用者身份。
- [ ] 检查跨 hart Resume。
- [ ] 检查 tee-supplicant 异常退出。
- [ ] 检查 RPC 超时和 TA Panic。
- [ ] RELEASE 失败时禁止提前通知 Linux 释放 Payload。
- [ ] 对 RPC 清理失败保留独立恢复记录。

---

# 第九部分　Linux 侧同样必须适配

## Chapter 18　TODO-10：保证页面不会被提前回收

这部分非常重要。

如果你们仅仅修改 OP-TEE 和 OpenSBI，仍然可能留下严重的资源生命周期问题。

### 18.1 Linux 注册共享内存的路径

当前 RPMI 实验代码主要涉及：

- [drivers/tee/optee/rpmi_abi.c](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/optee/rpmi_abi.c#L67-L198)
- [drivers/firmware/riscv_rpmi_tee/driver.c](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/firmware/riscv_rpmi_tee/driver.c#L546-L860)
- [drivers/tee/tee_shm.c](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/tee_shm.c)

主要调用关系是：

```text
optee_rpmi_shm_register()
    → 构建 SG Table
    → 分配 nonce
    → memory_share()
    → rpmi_tee_parcel_create()
    → rpmi_tee_parcel_append()
    → 保存 global_id
```

注销流程：

```text
optee_rpmi_shm_unregister()
    → 通知 OP-TEE 注销
    → memory_reclaim()
    → 回收 nonce
```

### 18.2 现有实现中的一个重要问题

在当前分析的 Linux 实验分支中，`tee_shm_release()` 对动态注册页面大致执行：

```c
rc = ops->shm_unregister(...);

if (rc)
    dev_err(...);

release_registered_pages(shm);
```

参考 [tee_shm_release()](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/tee_shm.c#L36-L70)。

而另一个动态分配路径：

[tee_dyn_shm_free_helper()](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/tee_shm.c#L391-L402)

调用注销后会继续进入 `free_pages_exact()`。

这意味着仅仅让 RPMI Backend 返回错误，还不能保证物理页继续保留。

可能发生下面的情况。

![](img/dyn_shm_free.png)

因此 Linux 侧必须增加真正的页面持有和错误恢复机制。

---

### 18.3 建议建立独立于 `tee_shm` 的页面持有对象

```c
struct rpmi_memory_lease {
    struct page **pages;

    unsigned long nr_pages;

    u64 global_id;
    u32 parcel_id;
    u32 nonce;

    enum lease_state state;

    struct kref refcount;

    struct work_struct recovery_work;
};
```

建议状态：

```c
enum lease_state {
    LEASE_PREPARED,
    LEASE_CREATING,
    LEASE_REGISTERED,
    LEASE_UNREGISTERING,
    LEASE_RECLAIM_PENDING,
    LEASE_RECLAIMED,
    LEASE_QUARANTINED,
};
```

重要的是，这个资源对象需要在发送 CREATE 请求之前建立。

因为 CREATE 也可能出现：

```text
OpenSBI 已经创建成功
Linux 没有收到响应
Linux 甚至还不知道 Parcel ID
```

如果只在 CREATE 成功返回后才准备恢复记录，就处理不了这个窗口。

### 18.4 页面真正允许释放的条件

```c
bool can_release_pages(struct rpmi_memory_lease *lease)
{
    return lease->state == LEASE_RECLAIMED &&
           no_local_users(lease) &&
           no_pending_operations(lease);
}
```

同时要区分：

- 用户页面的 pin/unpin 责任。
- 内核专用分配页的所有权。
- pool 分配资源。
- SG 表和元数据。
- 进程结束后仍需保留的资源。

### TODO

- [ ] 在 CREATE 前建立持久的页面持有记录。
- [ ] 创建失败时判断固件是否可能已经接受请求。
- [ ] APPEND 失败时正确中止 Parcel。
- [ ] RECLAIM 成功前禁止释放物理页。
- [ ] 修改 `tee_shm_release()` 相关资源释放逻辑。
- [ ] 修改 `tee_dyn_shm_free_helper()` 相关资源释放逻辑。
- [ ] 检查注册失败后的自动 unpin 路径。
- [ ] 保留注销失败后的 nonce 和 Parcel 身份。
- [ ] 保留必要的 Device 和 Context 引用。
- [ ] 覆盖 supplicant 的特殊注销路径。
- [ ] 防止后台恢复线程与正常关闭路径重复释放。
- [ ] 验证 unbind、进程退出和异常关闭。

还有一点需要强调，Linux 对物理页进行 pin，只保证页面驻留及相关生命周期约束。它不能禁止 Linux 进程继续修改共享数据。

对于安全敏感输入，OP-TEE 依然需要在可信私有内存中保存稳定副本，避免共享内存内容变化影响安全判断。

---

# 第十部分　16 Hart 场景下的 SMMPT 同步

## Chapter 19　TODO-11：实现跨 hart 的权限撤销

这一章与你之前深入研究的 RDSM、Domain Switch、TLB Shootdown 关系最密切。

### 19.1 `MFENCE.PA` 到底解决什么问题

根据 Smsd 规范，`MFENCE.PA` 用于同步 MPT 更新及相关的硬件缓存。

其执行权限位于 M-mode。

| 指令形式 | 含义 |
|---|---|
| `MFENCE.PA x0, x0` | 当前 hart 的全部 MPT 地址空间 |
| `MFENCE.PA x0, rs2` | 当前 hart 指定 SDID |
| `MFENCE.PA rs1, x0` | 当前 hart 指定物理地址对应的叶项 |
| `MFENCE.PA rs1, rs2` | 当前 hart 指定 SDID 和物理地址对应的叶项 |

注意，指定地址时，`rs1` 中使用的是 `PA >> 2`。

而且定向物理地址形式只覆盖相应叶项的同步语义。

最关键的一点是，`MFENCE.PA` 只对本地 hart 的 MPT 隐式访问提供相应的排序和失效保证。它也不自动完成所有显式访存之间的全局排序。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

所以：

```asm
sd          a1, 0(a0)
mfence.pa   x0, x0
```

在单个 hart 上可以成为 MPT 更新流程的一部分。

对于 16 hart 的系统，仍然必须实现远程同步。

---

### 19.2 真实的多核问题

假设 Hart 7 曾经运行过 OP-TEE，并访问了页面 P0。

```text
Hart 7:

mmpt.SDID = TEE
P0.XWR    = RW
```

随后 Hart 7 切换回 Linux。

```text
Hart 7:

mmpt.SDID = Linux
```

但是处理器实现允许保留之前与 TEE SDID 关联的 MPT 缓存信息。

接下来 Hart 0 负责注销共享内存。

```text
Hart 0:

Update P0.XWR = NONE
MFENCE.PA
```

如果 Hart 7 没有执行对应的同步操作，在重新进入 OP-TEE Domain 时，就不能依靠 Hart 0 的本地 Fence 来证明它已经完成撤权。

这会产生一个非常重要的设计结论。

**不能单纯使用当前正在运行 OP-TEE 的 hart 集合，作为全部的 MPT 撤权同步目标。**

还需要考虑历史运行过该 Domain、仍可能保存相关缓存的 hart，或者建立可靠的重新入域同步机制。

---

### 19.3 为什么 `assigned_harts` 可能不够

看 OpenSBI 的：

[switch_to_next_domain_context()](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/sbi/sbi_domain_context.c#L108-L193)

Domain Switch 会更新 hart 对应的 Domain 归属。

逻辑上包括：

```c
clear_hart(current_domain, hart);

update_hart_domain(hart, target_domain);

set_hart(target_domain, hart);
```

它能够描述当前 hart 属于哪个 Domain。

但是我们还需要知道：

```text
哪些 hart 曾经使用过当前 MPT 的旧权限？

哪些 hart 正在进入该 Domain？

哪些 hart 已经离开，但可能保留缓存？

哪些 hart 处于 suspend 或 offline？
```

因此我建议在第一阶段采用保守策略。

对于 16 个在线、都可能运行目标 Domain 的 hart：

```c
target_harts = 0xFFFF;
```

如果收到：

```c
ack_harts = 0xFF7F;
```

那么仍然缺少 Hart 7 的确认。

```c
missing = target_harts & ~ack_harts;
```

结果为：

```text
missing = 0x0080
```

此时禁止 RECLAIM 成功返回。

---

### 19.4 推荐的跨 hart 撤权协议

我建议使用两个阶段的同步流程。

#### Phase A：停止旧权限的继续使用

![](img/cross_hart_phase_a.png)

在这一阶段，需要按照平台要求确保旧访问已停止，并处理有序性及在途访存问题。

#### Phase B：更新和同步 MPT

![](img/cross_hart_phase_b.png)

真实实现中，还需要保证远端 hart 在执行 `MFENCE.PA` 前已经能够看到发布后的 MPTE，ACK 的发布和接收也需要满足平台的内存及 I/O 排序要求。

这个顺序不能仅依靠 C 语言的 `volatile`。

---

### 19.5 推荐的同步上下文

```c
struct mpt_sync_request {
    uint64_t transaction_id;

    uint64_t generation;

    uint32_t domain_id;

    struct sbi_hartmask targets;
    struct sbi_hartmask ready;
    struct sbi_hartmask completed;

    enum mpt_sync_phase phase;
};
```

每个 hart 可以维护：

```c
struct hart_mpt_context {
    uint32_t current_domain;

    uint64_t applied_generation;

    bool update_pending;
};
```

例如：

```text
TEE MPT Generation = 105

Hart 0  Applied = 105
Hart 1  Applied = 105
Hart 7  Applied = 104
Hart 15 Applied = 105
```

Hart 7 重新进入 OP-TEE 前必须先完成对应同步。

对于允许延迟同步的优化版本，必须证明 Hart 7 在完成同步之前绝不可能重新使用旧授权，且旧访问已经安全停止。

第一版建议先完成全量同步，再考虑这种优化。

---

### 19.6 与 `SFENCE.VMA` 的关系

这两个 Fence 经常会被混淆。

| 指令 | 解决的问题 |
|---|---|
| `SFENCE.VMA` | S-stage 页表转换同步 |
| `HFENCE.GVMA` | G-stage 地址转换同步 |
| `HFENCE.VVMA` | VS-stage 地址转换同步 |
| `MFENCE.PA` | MPT 物理访问权限同步 |
| `FENCE` | 显式访存及相应 I/O 排序 |
| `FENCE.I` | 指令获取相关同步 |

假设 OP-TEE 正在释放一个动态共享内存。

完整路径可能同时需要：

```text
OP-TEE:

    删除 Core PTE
    删除 TA PTE
    SFENCE.VMA
    必要的远端 TLB 同步

OpenSBI:

    修改 MPTE
    发布 MPT 更新
    MFENCE.PA
    必要的远端 MPT 同步
```

特别是引入 Smsd 以后，ASID、VMID 对应的有效转换上下文也受到 SDID 的影响。

如果 hart 当前运行 Linux Domain，直接执行属于当前 Domain 的 `SFENCE.VMA`，不能自然推导出 OP-TEE Domain 的旧地址转换已经全部失效。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

### TODO

- [ ] 实现 Domain 更新入口互斥。
- [ ] 实现所有潜在目标 hart 的枚举。
- [ ] 实现 M-mode 远程同步请求。
- [ ] 实现目标 hart 暂停和确认。
- [ ] 实现 MPTE 更新发布。
- [ ] 实现本地 `MFENCE.PA`。
- [ ] 实现远端 `MFENCE.PA`。
- [ ] 实现带事务代次的 ACK。
- [ ] 处理发起者自身的同步。
- [ ] 处理正在 Domain Switch 的 hart。
- [ ] 处理重新进入 OP-TEE 的 hart。
- [ ] 处理 Hart Suspend、Resume、Warmboot。
- [ ] 处理 SDID 重用。
- [ ] 处理同步超时。
- [ ] 禁止同步失败后直接释放页面。

---

# 第十一部分　错误处理与事务恢复

## Chapter 20　TODO-12：处理最容易导致安全问题的失败路径

### 20.1 我建议统一定义四种硬件操作结果

```c
enum protection_result {
    PROTECTION_NOT_CHANGED,

    PROTECTION_COMMITTED,

    PROTECTION_ROLLED_BACK,

    PROTECTION_UNKNOWN,
};
```

普通的：

```c
return -EIO;
```

并不能完整描述下面几种完全不同的情况。

| 情况 | 物理权限 | 能否立即释放资源 |
|---|---|---|
| 输入校验失败 | 未改变 | 可以释放本次临时资源 |
| 更新前资源不足 | 未改变 | 可以 |
| 部分更新后成功回滚 | 已恢复并同步 | 根据原状态决定 |
| 更新成功但响应丢失 | 可能已生效 | 否 |
| 撤权后远端超时 | 无法确认 | 否 |
| Endpoint 异常断连 | 无法确认 | 否 |

### 20.2 重点验证的错误场景

| 场景 | 必须执行的处理 |
|---|---|
| CREATE 成功但 Linux 收不到响应 | 保页、对账或可信恢复 |
| APPEND 失败 | 取消未完成的创建或保留可恢复记录 |
| ACCEPT 返回第一段后中断 | 不授予任何目标页面 |
| 最终 ACCEPT 后 OP-TEE 内存不足 | 补偿 RELEASE |
| RELEASE 成功但响应丢失 | 保留状态并核实，避免错误重用 |
| RECLAIM 成功但响应丢失 | 确认同一事务结果后再回收页面 |
| Hart 7 未确认撤权 | 禁止回收 |
| OP-TEE Panic | Endpoint retirement 与 MPT 清理 |
| Linux 进程退出 | 内核继续持有待回收页面 |
| 固件重启 | 在可信初始化完成前冻结相关资源 |

这里还要注意，项目不能默认 RPMI 已经提供了完整的事务查询、重复操作去重和持久化恢复接口。

如果现有版本缺少这些能力，需要通过平台内部记录、协商扩展或者可信复位流程解决。

---

# 第十二部分　最终验证方案

## Chapter 21　TODO-13：如何在 Palladium / ZeBu 上证明工作完成

你们最终需要验证的目标可以归纳为以下几个阶段。

### Test 01：授权前访问失败

初始化：

```text
Linux MPT  = RW
TEE MPT    = NONE
TEE PTE    = RW
```

由 OP-TEE 测试路径在 S-mode 对预留的无敏感测试页执行读写。

预期：

```text
Load access fault  = 5
Store access fault = 7
```

需要同时保存实际 trap 上下文、PMP、PMA、`satp`、`mmpt` 和 MPTE 信息。

单独出现 Access Fault 仍然不足以证明是 SMMPT 拒绝的访问，需要保持其他条件一致进行对照验证。

---

### Test 02：CREATE 后仍然访问失败

```text
Parcel State = CREATED
TEE MPT      = NONE
```

预期读写仍然失败。

### Test 03：分段 ACCEPT 尚未完成

```text
RETURNED  = 1
REMAINING = 1
```

此时：

```text
P0 → NONE
P1 → NONE
P2 → NONE
```

即使 P0 和 P1 的地址已经返回，也不能提前访问。

### Test 04：最终 ACCEPT 完成

```text
RETURNED  = 1
REMAINING = 0
```

检查：

```text
MPTE A = 0x000000000D800003
MPTE B = 0x0000000000001803
```

预期：

```text
P0 Read  → SUCCESS
P1 Read  → SUCCESS
P2 Read  → SUCCESS

P0 Write → SUCCESS
P1 Write → SUCCESS
P2 Write → SUCCESS
```

以及对未授权邻页的访问仍然失败。

### Test 05：RELEASE 后访问失败

```text
MPTE A = 0x0000000000000003
MPTE B = 0x0000000000000003
```

假设其他权限字段没有改变。

确认所有目标 hart 都已完成同步。

### Test 06：RECLAIM 后页面重新分配

Linux 将原页面重新用于另外一个普通测试对象。

然后通过受控探针验证 OP-TEE Domain 无法再读写这些页面。

新对象的数据保持完整。

### Test 07：跨 hart 旧权限缓存

这个测试我认为非常有必要在你们的 16 hart 环境上执行。

```text
Step 1   Hart 7 运行 OP-TEE

Step 2   Hart 7 访问 P0，多次读写

Step 3   Hart 7 切换到 Linux

Step 4   Hart 0 执行 RELEASE

Step 5   Hart 0 完成 RECLAIM

Step 6   Linux 重新使用 P0

Step 7   Hart 7 再次进入 OP-TEE

Step 8   Hart 7 的测试映射访问 P0
```

最终必须拒绝访问。

这个用例可以同时覆盖：

- Domain Context Switch。
- MPT Cache。
- SDID。
- 跨 hart 同步。
- 页面重新分配。
- 历史授权失效。

---

## Chapter 22　建议增加的调试日志

对于预硅环境，日志设计非常重要，因为单步调试和仿真重跑成本都比较高。

建议定义统一的 MPT 生命周期日志。

下面是期望输出示例，并非实际运行结果。

```text
[PARCEL] CREATE
    id          = 0x1001
    nonce       = 0x38
    creator     = Linux
    receiver    = OPTEE
    page_count  = 3
    block_count = 2

[MPT] GRANT_BEGIN
    tx          = 105
    domain      = OPTEE
    page_count  = 3

[MPT] UPDATE
    pa          = 0x85005000
    old_xwr     = 0
    new_xwr     = 3

[MPT] UPDATE
    pa          = 0x85006000
    old_xwr     = 0
    new_xwr     = 3

[MPT] UPDATE
    pa          = 0x86201000
    old_xwr     = 0
    new_xwr     = 3

[MPT] SYNC
    target_mask = 0xffff
    ack_mask    = 0xffff

[PARCEL] ACCEPTED
    id          = 0x1001
    generation  = 105
```

撤权时：

```text
[MPT] REVOKE_BEGIN
    tx          = 106
    domain      = OPTEE

[MPT] SYNC
    target_mask = 0xffff
    ack_mask    = 0xff7f
    missing     = 0x0080

[MPT] REVOKE_TIMEOUT
    hart        = 7

[PARCEL] QUARANTINED

[LINUX] PAGE_RELEASE_BLOCKED
```

这种日志能够帮助你们判断失败究竟发生在哪一层。

正式产品中应限制物理地址、可复用身份标识以及敏感信息的输出。

---

# 第十三部分　项目实际开发任务划分

如果由我负责这个项目的技术设计，我会将整个工程拆成下面八个 Milestone。

| Milestone | 主要工作 | 涉及组件 | 完成标志 |
|---|---|---|---|
| M1 | 跑通现有 RPMI 实验基线 | Linux、OpenSBI、OP-TEE | 基本 TA 和 RPC 正常 |
| M2 | 建立静态 SMMPT 隔离 | OpenSBI、平台 | TEE 无法访问候选池 |
| M3 | 单页动态授权与撤权 | OpenSBI MPT | 单页 NONE→RW→NONE |
| M4 | 非连续 Parcel 事务 | OpenSBI RPMI | 多 Block 整体授权及回滚 |
| M5 | OP-TEE 生命周期完善 | OP-TEE | MOBJ、TA、RPC 正确注销 |
| M6 | Linux 安全回收 | Linux TEE Driver | 撤权失败绝不提前释放页面 |
| M7 | SMP 与 Domain Switch | OpenSBI/RDSM | 16 hart 旧权限全部失效 |
| M8 | 故障恢复与性能验证 | 全系统 | 故障注入、压力测试通过 |

## 具体源码修改优先级

| 优先级 | 文件 | 主要工作 |
|---|---|---|
| P0 | `lib/utils/mpxy/rpmi_tee_memory.c` | 六个保护函数和状态机 |
| P0 | `lib/sbi/sbi_hart_mpt.c` | Domain 权限管理 |
| P0 | `lib/sbi/sbi_mpt.c` | MPTE 更新、查询、预分配 |
| P0 | `lib/sbi/sbi_domain_context.c` | Domain 重入及权限同步 |
| P0 | `core/arch/riscv/kernel/optee_rpmi_shm.c` | MOBJ 生命周期、撤权失败恢复 |
| P0 | `core/arch/riscv/kernel/rpmi_tee.c` | ACCEPT、RELEASE 传输结果处理 |
| P0 | `drivers/tee/optee/rpmi_abi.c` | 注册、注销和恢复 |
| P0 | `drivers/tee/tee_shm.c` | 防止页面提前释放 |
| P1 | `core/arch/riscv/kernel/optee_rpmi_thread.c` | RPC 和 Trusted Thread |
| P1 | `core/tee/entry_std.c` | PMEM 参数验证 |
| P1 | `core/mm/vm.c` | TA 映射和清理验证 |
| P1 | `drivers/firmware/riscv_rpmi_tee/driver.c` | 分段事务和错误传播 |
| P1 | `firmware.dts` | 初始物理权限 |
| P1 | `optee.dts` | 合法候选内存描述 |
| P2 | 平台 IOMMU / DMA 驱动 | 设备访问权限与同步 |

其中 `sbi_hart_mpt.c` 和 `sbi_mpt.c` 对应独立的 RFC v7 工作，需要先核对你们现有 OpenSBI 分支是否已经包含等价实现。

---

# 最后，我对你们这个项目的判断

经过这次实际源码对照，我认为你们可以将项目的核心技术目标定义成三个层次。

## 第一层，Functional Correctness

Linux 能够创建 Parcel，OP-TEE 能够接受 Parcel，TA 能够完成一次正确的共享内存读写。

这部分已有相当多的公开实现可以参考。

## 第二层，Hardware Enforcement

只有成功接受的 Parcel 才能够使 OP-TEE 获得物理访问权限。完成 RELEASE 后，即使 OP-TEE 重新建立 PTE，也不能再访问这些物理页面。

这部分是 SMMPT 动态保护后端的核心工作。

## 第三层，Lifecycle Correctness

无论发生并发调用、RPC 挂起、跨 hart 恢复、内存不足、Endpoint 断连还是同步超时，都不允许发生以下情况。

> 一个物理页面已经被 Linux 回收并重新分配，但旧的 OP-TEE Domain 仍然能够访问它。

第三层是我认为整个设计最困难、也最具有工程价值的部分。

结合你目前负责的 RISC-V OP-TEE 移植任务，我建议优先从 **OpenSBI 的 `parcel_protect_accept()` 和 `parcel_protect_release()` 两个函数入手，完成单 hart、单页面、固定最低级 MPTE 的真实动态授权闭环**。

随后再逐步加入非连续页面、事务回滚、OP-TEE 对象缓存、Linux 回收保护和 16 hart 同步。这样每个阶段都有清晰且可独立证明的验收条件。

本次附带的文档已完成离线 Python 自检，验证了页块编码、MPTE 位域计算、分段取消、引用忙、ACK 缺失和禁止提前回收等逻辑。上述开发清单仍属于工程设计方案，尚未在你们的 OpenSBI 分支、Palladium、ZeBu 或真实 SMMPT RTL 上编译和实测。
