我重新梳理了一遍这个问题，并且结合了目前 OP-TEE OS 的 RISC-V 上游源码、OpenSBI 上游源码，以及 RISC-V Supervisor Domains Access Protection 最新的 Frozen 版本规范。

我认为之前我们讨论得不够精确的一个重要原因，是一直站在 **SMMPT 的架构设计者视角** 来讨论 OP-TEE 的适配。这样很容易得出一些正确但对实际开发帮助有限的结论，例如需要适配内存管理、Domain Switch、共享内存、中断管理等。

这一次我们换一个角度。

**假设现在由你负责整个 RISC-V Server SoC 上 OP-TEE 对 SMMPT 的支持，你需要制定一份可以直接拆分为开发任务、代码 Patch 和验证用例的技术设计方案。**

那么，我们需要回答下面这些问题。

- OP-TEE 现有的哪些功能会受到 SMMPT 的影响？
- 哪些源文件、哪些函数、哪些数据结构需要修改？
- 哪些现有的软件假设在 SMMPT 下已经不再成立？
- 哪些功能应该由 OpenSBI/RDSM 实现？
- OP-TEE 与 RDSM 之间需要增加什么接口？
- 哪些功能可以完全复用现有实现？
- 如何判断 SMMPT 已经被完整、正确地支持？

下面我们按照这个标准来讨论。

# 一、首先明确我们的技术基线

本文采用以下源码和规范版本，避免因为不同版本的实现差异导致讨论失去依据。

| 组件 | 分析基线 |
|---|---|
| RISC-V Supervisor Domains | v0.9-69b7da3，2026-12-14，Frozen |
| OP-TEE OS | [b124438b5205](https://github.com/OP-TEE/optee_os/tree/b124438b52056f3e7af5dcf3e5e835e20d07765b) |
| OpenSBI | [a5b651fa4a10](https://github.com/riscv-software-src/opensbi/tree/a5b651fa4a100a3c4504668d69a671d447b41e80) |
| CPU | RV64，16 Harts |
| OP-TEE Core | S-mode |
| User TA / ldelf | U-mode |
| Linux | S-mode 或 HS-mode |
| RDSM | M-mode，由 OpenSBI 或独立安全固件实现 |
| RSS | 独立安全核，负责平台信任根相关功能 |
| 地址转换 | Sv39/Sv48 |
| 内存保护 | Smmpt43/Smmpt52，依据实际 PA 位宽确定 |

规范版本还有一个需要注意的变化。最新 Frozen 版本已经把 `Smsd` 作为 Supervisor Domains 的基础扩展，将 Smmpt34、Smmpt43、Smmpt52、Smmpt64 作为 MPT 的不同工作模式。下文仍沿用我们之前讨论时使用的 SMMPT 这个名称。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/index.html?utm_source=chatgpt.com)

由于我目前没有你们公司内部的 OP-TEE、OpenSBI 和 RTL 实现，以下内容会明确区分：

- **已有实现**，可以在上述上游源码中找到。
- **必须适配**，为了满足本文定义的隔离模型必须具备。
- **建议设计**，我建议在你们平台上增加的实现。
- **可选增强**，取决于你们芯片的产品需求。

---

# 二、完整适配 SMMPT 到底意味着什么

## 2.1 我们期望实现的系统架构

结合你目前工作的 RISC-V 服务器芯片，我建议首先采用两个 Supervisor Domain 的设计。

![](img/smmpt_optee_overview.png)

在这个模型中，一个非常重要的设计决定是：

**所有 OP-TEE Core、ldelf 和 User TA 处于同一个 Supervisor Domain 内部。**

因此我们实际上存在两个不同层次的隔离。

| 隔离层次 | 保护对象 | 实现机制 | 管理者 |
|---|---|---|---|
| Supervisor Domain 隔离 | Linux 与 OP-TEE | MPT | RDSM |
| Kernel/User 隔离 | OP-TEE Core 与 TA | Sv39/Sv48 PTE | OP-TEE |
| User/User 隔离 | TA1 与 TA2 | User Page Table、ASID | OP-TEE |
| 固件隔离 | RDSM 与 Supervisor Domains | MPT、PMP/Smepmp 等 | M-mode |
| Device DMA 隔离 | Device 与不同 Domain RAM | IOMMU、IOPMP、IO-MPT 或平台防火墙 | 平台可信组件 |

这个决定会极大地影响后面的开发工作量。

如果你希望每个 TA 都有一个独立的 Supervisor Domain，那么整个 OP-TEE 的 Trusted Thread、异常处理、内存管理、系统调用都要重新考虑。本文先讨论更加现实的单 OP-TEE Domain 模型。

---

## 2.2 SMMPT 给 OP-TEE 引入的本质变化

在传统的 OP-TEE 内存管理模型中，我们经常通过以下条件判断一块物理内存是否合法。

```c
core_pbuf_is(CORE_MEM_NON_SEC, pa, size);
```

如果返回 `true`，一般意味着这是一块来源合法的 Non-secure Memory，可以按照现有规则建立共享映射。

但是引入 SMMPT，并且对 Linux Private RAM 实施严格隔离之后，这个判断已经不充分了。

假设存在下面这张表。

| Physical Address | Linux MPT | OP-TEE MPT | 内存用途 |
|---|---|---|---|
| `0x80000000` | --- | --- | RDSM |
| `0x81000000` | --- | --- | MPT Tables |
| `0x82000000` | RWX | --- | Linux Private RAM |
| `0x90000000` | --- | RX | OP-TEE Core Text |
| `0x90200000` | --- | RW | OP-TEE Core Data |
| `0x91000000` | --- | RWX | TA Memory Pool |
| `0x94000000` | RW | RW | Shared Memory |
| `0x95000000` | RW | --- | Linux 尚未共享的内存 |

这些地址仅用于讲解。

现在 Linux 向 OP-TEE 传入：

```c
pa   = 0x95000000;
size = 0x1000;
```

对于 OP-TEE 来说：

```c
core_pbuf_is(CORE_MEM_NON_SEC, pa, size);
```

可能返回：

```c
true
```

随后：

```c
core_mmu_map_pages(...);
```

也可能成功。

因为 OP-TEE 只是修改了自己的 Sv39/Sv48 Page Table。

但是当 OP-TEE 真正执行下面的指令时：

```asm
ld a0, 0(a1)
```

硬件进行最终物理访问检查，发现当前 Supervisor Domain 的 MPT 没有对应的读权限。

于是产生 Access Fault。

这就是整个适配工作的核心矛盾。

![](img/mtp_access_procedure.png)

MPT 负责物理地址的访问权限，不执行地址翻译。它与现有 MMU、PMP 等机制共同决定最终访问是否合法。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html?utm_source=chatgpt.com)

所以我们必须在 OP-TEE 内部建立以下四个概念。

| 属性 | 含义 |
|---|---|
| Memory Classification | 这块内存属于哪种类型 |
| Memory Ownership | 当前由谁拥有和管理 |
| Memory Accessibility | 当前 Domain 是否具有访问权限 |
| Virtual Mapping | 当前地址空间是否建立了映射 |

**传统 OP-TEE 中，这几个概念在很多场景下可以通过静态物理地址布局间接关联。引入动态 MPT 之后，必须明确管理它们之间的关系。**

这也是我们后续代码改造的理论依据。

---

# 三、完整的功能适配清单

如果让我负责这个项目，我会将整个工作划分为以下 18 个模块。

优先级定义如下。

- **P0**：基础隔离及启动必需。
- **P1**：完整支持 OP-TEE 常用运行时功能及严格动态共享所需。
- **P2**：产品功能和进阶能力，依据实际需求决定。

| ID | 功能模块 | 优先级 | OP-TEE 工作量 | 主要责任方 |
|---|---|---|---|---|
| 01 | 平台配置与构建系统 | P0 | 小 | OP-TEE |
| 02 | 物理内存布局 | P0 | 中 | OP-TEE/RDSM |
| 03 | Primary Hart 启动 | P0 | 中 | OP-TEE/RDSM |
| 04 | Secondary Hart 启动 | P0 | 中 | OP-TEE/RDSM |
| 05 | Domain Switch 与调用 ABI | P0 | 中 | RDSM/OP-TEE |
| 06 | Core MMU 与 Page Table | P0 | 中 | OP-TEE |
| 07 | Secure Memory Allocator | P0 | 小～中 | OP-TEE |
| 08 | User TA 与 ldelf | P0 | 小～中 | OP-TEE |
| 09 | Static Shared Memory | P0或替代方案 | 小 | 三方 |
| 10 | Dynamic Shared Memory | P1 | **很大** | 三方 |
| 11 | MOBJ 生命周期与授权管理 | P1 | **很大** | OP-TEE/RDSM |
| 12 | RPC 与 tee-supplicant | P1 | 大 | OP-TEE/Linux |
| 13 | Trusted Thread 与跨 Hart 恢复 | P1 | 大 | OP-TEE/RDSM |
| 14 | TLB/MPT Cache 一致性 | P0/P1 | **很大** | RDSM/OP-TEE |
| 15 | Interrupt、MMIO 与外设 | P0 | 中～大 | 三方 |
| 16 | Exception、Access Fault 与诊断 | P0 | 中 | OP-TEE/RDSM |
| 17 | Protected Memory、DMA 与设备隔离 | 按产品要求 | 大 | 平台/RDSM |
| 18 | Suspend、Resume、Reset 与验证 | P1 | 大 | 三方 |

这里的三方指 Linux、OP-TEE、RDSM。

其中与 SMMPT 强相关，真正值得投入大量开发时间的模块是：

> Dynamic SHM、MOBJ、RPC、Trusted Thread、Domain Switch、跨 Hart 一致性，以及内存授权的撤销与回收。

接下来我们逐个展开。

---

# 四、模块 01：平台配置与构建系统

## 4.1 当前 RISC-V OP-TEE 的实际配置

源码：

- [core/arch/riscv/plat-virt/conf.mk](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/plat-virt/conf.mk)
- [core/arch/riscv/riscv.mk](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/riscv.mk)

当前上游 `plat-virt` 有几个值得注意的配置。

| 配置 | 上游值 | 含义 |
|---|---|---|
| `CFG_RV64_core` | y | RV64 Core |
| `CFG_CORE_LARGE_PHYS_ADDR` | y | 支持较大的物理地址 |
| `CFG_CORE_RESERVED_SHM` | **n，强制** | 禁用静态共享内存 |
| `CFG_CORE_DYN_SHM` | **y，强制** | 启用动态共享内存 |
| `CFG_RISCV_S_MODE` | y | Core 运行于 S-mode |
| `CFG_RISCV_WITH_M_MODE_SM` | y | 通过 M-mode Monitor 通信 |
| `CFG_RISCV_SBI` | y | 启用 SBI |
| `CFG_RISCV_SBI_MPXY` | y | 启用 MPXY |
| `CFG_TEE_CORE_NB_CORE` | 1 | 默认单 Hart |
| `CFG_NUM_THREADS` | 1 | 默认一个 Trusted Thread |
| `CFG_WITH_PAGER` | n，强制 | 禁用 Pager |
| `CFG_PAGED_USER_TA` | n，强制 | 禁用 TA Paging |
| `CFG_CORE_FFA` | n，强制 | 禁用 FF-A |

这里首先可以发现一个对你们适配工作很重要的事实。

**直接使用当前上游 RISC-V `plat-virt` 的默认配置，会立即遇到 Dynamic SHM 的隔离问题。**

假设 RDSM 只给 OP-TEE 分配自己的私有 RAM，Linux 的其他 DDR 一律禁止访问，那么 Linux 从自己内存中动态分配的共享缓冲区就需要额外的授权机制。

甚至可能在第一个 Standard Call 中就会出现 Access Fault。

## 4.2 建议新增的平台配置

以下全部是建议新增的配置名称，上游没有提供这些开关。

```makefile
CFG_RISCV_SMMPT ?= y

CFG_RISCV_RDSM ?= y

CFG_RISCV_RDSM_DYNAMIC_SHM ?= y

CFG_RISCV_RDSM_PROTMEM ?= n

CFG_RISCV_RDSM_DEBUG ?= y

CFG_RISCV_RDSM_STRICT_SHM ?= y
```

建议将它们分开。

因为以下三种运行模式的实现复杂度完全不同。

| 模式 | Linux 能否访问 TEE RAM | OP-TEE 能否访问 Linux RAM | 动态改变 MPT |
|---|---|---|---|
| Mode A：单向隔离 | 否 | 可以访问允许的普通 Linux RAM | 不需要 |
| Mode B：双向静态隔离 | 否 | 只能访问固定共享池 | 不需要 |
| Mode C：双向动态隔离 | 否 | 只能访问被授权的共享页 | 需要 |

这也是你在制定具体开发计划之前，应该与 RDSM、硬件架构团队确认的第一个问题。

**如果你们芯片的产品目标仅仅是保护 OP-TEE 不被 Linux 访问，那么没有必要强制所有 Dynamic SHM 都走动态 MPT 更新。**

但如果目标是完整的双向、最小权限隔离，那么 Mode C 就是本文后续主要讨论的实现。

---

# 五、模块 02：物理内存布局适配

## 5.1 需要关注的源码

| 源文件 | 主要作用 |
|---|---|
| `core/arch/riscv/plat-xxx/conf.mk` | 平台内存配置 |
| `core/arch/riscv/plat-xxx/platform_config.h` | 平台物理地址定义 |
| `core/arch/riscv/plat-xxx/main.c` | RAM/MMIO 注册 |
| `core/arch/riscv/include/mm/generic_ram_layout.h` | Secure RAM 布局计算 |
| `core/arch/riscv/kernel/kern.ld.S` | ELF Section 与运行布局 |
| `core/mm/core_mmu.c` | 内存类型、映射、物理内存初始化 |
| `core/mm/phys_mem.c` | 物理内存池管理 |
| `core/kernel/boot.c` | Non-secure Memory Discovery |

## 5.2 OP-TEE 的内存区域不能简单地整体描述成 Secure RAM

建议在平台设计中至少明确以下区域。

| Region | Linux MPT | OP-TEE MPT | 说明 |
|---|---|---|---|
| RDSM Code | --- | --- | M-mode 私有 |
| RDSM Data | --- | --- | M-mode 私有 |
| MPT Tables | --- | --- | 仅 RDSM 管理 |
| OP-TEE Boot Code | --- | RX | 包含早期入口 |
| OP-TEE Core Text | --- | RX | 内核代码 |
| OP-TEE RO Data | --- | R | 只读数据 |
| OP-TEE RW Data/BSS | --- | RW | 全局变量 |
| OP-TEE Heap | --- | RW | 动态对象 |
| OP-TEE Kernel Stack | --- | RW | 包括异常栈 |
| OP-TEE Page Tables | --- | RW | Sv39/Sv48 页表 |
| TA RAM | --- | 依据策略 | TA 代码、数据 |
| Static SHM | RW | RW | 不允许执行 |
| Dynamic SHM | RW | 动态授权 | 不允许执行 |
| Linux Private RAM | RWX | --- | 严格隔离模型 |
| OP-TEE Device MMIO | --- | RW | 指定设备 |
| Shared Device MMIO | 依据策略 | 依据策略 | 需要单独控制 |

这里有几个非常容易遗漏的问题。

### 问题一：Page Table 自己也需要 MPT 权限

假设：

```text
OP-TEE Core Text PA   = 0x90000000
OP-TEE Root PGT PA    = 0x90300000
OP-TEE Level-1 PGT PA = 0x90301000
OP-TEE Level-0 PGT PA = 0x90302000
```

你已经正确配置：

```text
MPT[0x90000000] = RX
```

但是遗漏：

```text
MPT[0x90300000] = ---
```

那么 Hart 在开启 MMU 之后，甚至无法完成访问 OP-TEE Text 所需的 Page Table Walk。

![](img/hart_smmpt.png)

尤其是当硬件需要自动更新 PTE 的 A/D bits 时，还需要考虑隐式写访问。

MPT 覆盖有效权限低于 M-mode 的显式和隐式物理访问，MPT 拒绝页表遍历所需访问时，异常按照原始访问类型报告。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html?utm_source=chatgpt.com)

因此你需要明确区分：

| 数据结构 | 所有者 |
|---|---|
| OP-TEE Sv39/Sv48 Page Table | OP-TEE |
| OP-TEE Domain MPT | RDSM |
| Linux Sv39/Sv48 Page Table | Linux |
| Linux Domain MPT | RDSM |

OP-TEE 必须能读写自己的普通页表，但通常不能读写自己的 MPT。

### 问题二：启动期间的权限与运行期间权限可能不同

OP-TEE 早期启动阶段可能涉及：

- ELF Relocation
- BSS 清零
- 初始栈建立
- Page Table 初始化
- Boot Memory Allocator
- ASLR
- DTB 更新
- Secondary Hart 启动信息写入

因此不能直接根据最终 ELF Section 权限生成唯一一份永久不变的 MPT，而没有验证启动阶段的实际访问。

建议至少设计两个阶段。

| 阶段 | 目标 |
|---|---|
| Boot Policy | 满足可信启动、重定位、页表创建等必要访问 |
| Runtime Policy | 收紧 Boot 期间临时权限，释放或保护临时内存 |

如果所有重定位都可以在最终权限允许的范围内完成，也可以复用同一份策略。

### 问题三：MPT 权限粒度与内存布局

对于 Smmpt43，RV64 的一个最低层普通 Leaf MPTE 可以保存 16 个 4 KiB 页的独立访问权限。

也就是说，一个 64-bit MPTE 所描述的范围可以覆盖 64 KiB，而每个 4 KiB 页仍然能够拥有不同权限。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html?utm_source=chatgpt.com)

例如：

```text
PA = 0x94005000
```

对于最低层非 NAPOT 的 Smmpt43 映射，可以通过：

```c
unsigned int slot = (pa >> 12) & 0xf;
```

得到：

```c
slot = 5;
```

如果 RDSM 要动态修改这个物理页的权限，它实际上可能需要对包含多个权限字段的 MPTE 执行一次受保护的 Read-Modify-Write。

这意味着在 16 Hart 系统中，即使两个 Hart 修改不同的物理页，也可能同时修改同一个 MPTE。

这是 RDSM 必须处理的并发问题，OP-TEE 则需要确保自己的授权接口支持批量操作以及正确的失败回滚。

---

# 六、模块 03：Primary Hart 启动适配

## 6.1 当前 OP-TEE 的真实启动路径

源码：

[core/arch/riscv/kernel/entry.S](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/entry.S)

[core/arch/riscv/kernel/boot.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/boot.c)

当前 RISC-V OP-TEE 的主启动路径可以概括为：

![](img/smmpt_boot_procedure.png)

其中 `enable_mmu` 的核心汇编是：

```asm
csrw    CSR_SATP, a2
sfence.vma zero, zero
```

这里完全没有操作 `mmpt`。

这是合理的，因为当前 OP-TEE Core 运行在 S-mode。

## 6.2 应该在哪里配置 MMPT

建议由 RDSM 在第一次进入 OP-TEE 之前完成。

下面是架构级伪代码。

```c
static void rdsm_enter_optee(struct hart_context *hart)
{
    struct domain *dom = optee_domain;

    rdsm_select_domain(hart, dom);

    rdsm_configure_memory_protection(hart, dom);

    rdsm_sync_domain_state(hart, dom);

    rdsm_prepare_supervisor_context(hart, dom);

    rdsm_enter_supervisor(hart);
}
```

对应的概念性汇编：

```asm
# M-mode

csrw    mmpt, t0

# 初始实现采用保守的全量同步
mfence.pa x0, x0

csrw    satp, zero
sfence.vma x0, x0

csrw    mepc, t1

# 设置 mstatus.MPP = S
# 准备 a0 / a1 等启动参数

mret
```

这里采用全量同步是为了便于首次 bring-up，后续可以根据 SDID 分配和缓存状态再优化。

注意，仅仅写入 `mmpt` 不会隐式完成 MPT Cache 和地址翻译缓存的失效，也不会自动提供相关更新所需的排序保证。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

## 6.3 OP-TEE 这一侧需要增加什么

建议新增：

```text
core/arch/riscv/kernel/rdsm.c
core/arch/riscv/include/kernel/rdsm.h
```

负责封装平台提供的 RDSM 接口。

例如：

```c
struct rdsm_caps {
    uint32_t version;
    uint32_t features;

    uint32_t page_shift;
    uint32_t max_batch_pages;

    uint64_t domain_handle;
};
```

增加：

```c
TEE_Result rdsm_init(void);

TEE_Result rdsm_get_caps(struct rdsm_caps *caps);

TEE_Result rdsm_validate_mem_layout(void);

TEE_Result rdsm_boot_complete(void);
```

然后在适当的启动阶段调用：

```c
void boot_init_primary_early(void)
{
    init_primary();

    if (IS_ENABLED(CFG_RISCV_RDSM)) {
        if (rdsm_init())
            panic("RDSM initialization failed");

        if (rdsm_validate_mem_layout())
            panic("Invalid domain memory policy");
    }
}
```

以上为建议的修改示例。实际初始化位置取决于这些接口是否依赖 Heap、Device Tree 和共享通信缓冲区。

这里需要检查：

- RDSM ABI Version。
- 当前 Domain 是否为受信任的 OP-TEE Domain。
- 当前平台的保护能力。
- 动态共享内存是否可用。
- RDSM 支持的授权粒度。
- 可信内存布局是否与 OP-TEE 构建配置一致。
- 是否支持跨 Hart 权限撤销。
- 保护能力缺失时是否应当停止启动。

**OP-TEE 不需要自己探测和直接写入 `mmpt` CSR。**

对于 S-mode OP-TEE，应当通过 RDSM 提供的受控接口获得必要信息。

---

# 七、模块 04：Secondary Hart 与 SMP 启动

这部分对你们的 16 Hart 平台非常重要。

## 7.1 当前上游路径

在 `boot.c` 中已经存在：

```c
boot_start_secondary_cores()
```

其中通过：

```c
sbi_hsm_hart_start(...)
```

请求 M-mode 启动 Secondary Hart。

Secondary Hart 随后经过：

![](img/secondary_hart_boot_procedure.png)

其中步骤 D 是需要在 SMMPT 环境中明确保证的部分。

## 7.2 为什么 Primary Hart 配置成功之后还不够

因为 `mmpt` 是 Hart-local CSR。

例如：

| Hart | 当前 Domain | mmpt.SDID | mmpt.PPN |
|---|---|---|---|
| Hart 0 | OP-TEE | 1 | MPT_TEE |
| Hart 1 | Linux | 0 | MPT_LINUX |
| Hart 2 | OP-TEE | 1 | MPT_TEE |
| Hart 3 | Linux | 0 | MPT_LINUX |

更严格地说，`SDID` 本身也是 Hart-local 的标识，不要求不同 Hart 上相同的软件 Domain 具有相同的数值。

例如下列设计也是合法的。

| Hart | Linux SDID | OP-TEE SDID |
|---|---:|---:|
| 0 | 0 | 1 |
| 1 | 2 | 3 |
| 2 | 0 | 1 |
| 3 | 1 | 2 |

规范甚至允许实现的 SDID 位数为零。此时 RDSM 需要通过适当的状态同步和失效处理保证不同 Domain 之间的隔离。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

因此，OP-TEE 不能简单写成：

```c
#define OPTEE_SDID 1
```

更合理的设计是，OP-TEE 使用一个稳定的逻辑 Domain Handle，具体的 Hart-local SDID 由 RDSM 分配和管理。

## 7.3 具体适配任务

| 任务 | 修改位置 | 验收标准 |
|---|---|---|
| 识别可运行 OP-TEE 的 Hart | `boot_primary_init_core_ids()` | Hart ID 与逻辑 CPU Index 正确对应 |
| Secondary Hart 初始化 | `boot_init_secondary()` | 每个 Hart 都具备正确的保护环境 |
| HSM 启动协议 | `boot_start_secondary_cores()` | 符合 RDSM 的 Hart 所有权策略 |
| Hart-local 状态 | `thread_init_per_cpu()` | 不继承其他 Domain 的软件状态 |
| MPXY Buffer | `sbi_mpxy_init()` | 每 Hart 的共享区域归属正确 |
| Warmboot | OpenSBI/RDSM | 每次重新进入都恢复正确的保护环境 |

这里还需要注意一个架构问题。

如果你们实际采用 Linux 和 OP-TEE 时分复用同一批 Hart，而这些 Hart 已经在 Linux 中处于 Started 状态，就不能机械地再次通过普通 `HART_START` 把这些 Hart 当成停止状态的处理器启动。

你们需要明确：

- OP-TEE 的 Secondary Context 是启动阶段一次性建立。
- 还是第一次进入该 Hart 的 OP-TEE Domain 时延迟建立。
- 还是由平台 Monitor 提供独立的 Domain Context 初始化协议。

这属于 RDSM 与 OP-TEE Boot ABI 必须共同解决的内容。

---

# 八、模块 05：Domain Switch 与调用 ABI

这是整个适配中架构最核心的部分之一。

## 8.1 当前 OP-TEE 已经具备了部分基础设施

相关源码：

- [thread_optee_abi_rv.S](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_optee_abi_rv.S)
- [thread_optee_abi.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_optee_abi.c)
- [thread_arch.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_arch.c)
- [optee_abi.h](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/include/tee/optee_abi.h)

当前 OP-TEE 在启用 `CFG_RISCV_WITH_M_MODE_SM` 时，已经提供：

```asm
FUNC thread_return_to_udomain , :
    li      a7, SBI_EXT_TEE
    li      a6, 0
    ecall
```

其中 OP-TEE 当前源码定义：

```c
#define SBI_EXT_TEE 0x544545
```

另外，在初始化完成之后，OP-TEE 会向 Monitor 返回 `thread_vector_table`。

所以 OP-TEE 已经提供了 Monitor 所需要的部分入口和返回机制。

但是，这些机制的存在不能证明你们当前使用的 OpenSBI 已经实现与其匹配的 TEE Dispatcher，更不能证明已经实现 SMMPT。

## 8.2 现有 OpenSBI 最值得关注的修改点

我查看了当前 OpenSBI 的：

- [lib/sbi/sbi_domain_context.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_domain_context.c)
- [lib/sbi/sbi_hart_protection.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_hart_protection.c)
- [lib/sbi/sbi_hart_pmp.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_hart_pmp.c)

当前 `switch_to_next_domain_context()` 中已经存在以下操作。

```c
ctx->sstatus = csr_swap(CSR_SSTATUS, dom_ctx->sstatus);
ctx->sie = csr_swap(CSR_SIE, dom_ctx->sie);
```

它还会切换：

- `stvec`
- `sscratch`
- `sepc`
- `scause`
- `stval`
- `sip`
- `satp`
- H 扩展相关状态
- FPU、Vector 等状态

然后通过下面这个函数重新配置保护机制：

```c
sbi_hart_protection_reconfigure(
    scratch, current_dom, target_dom);
```

**我认为这个函数及其背后的 Hart Protection Framework，是你们集成 SMMPT 最值得优先研究的 OpenSBI 源码位置。**

当前可以看到 OpenSBI 将 Memory Protection 实现抽象为了可注册的后端，并根据优先级选择 Memory Protection Provider。

建议新增类似：

```text
lib/sbi/sbi_hart_smmpt.c
include/sbi/sbi_hart_smmpt.h
```

提供一个新的 Hart Protection Backend。

```c
static struct sbi_hart_protection smmpt_protection = {
    .name = "SMMPT",
    .type = SBI_HART_PROTECTION_TYPE_MEMORY,

    .configure = smmpt_configure,
    .unconfigure = smmpt_unconfigure,
};
```

以上是设计示例，需要根据实际 OpenSBI 结构体补齐其他字段。

还要特别注意，目前框架会优先选用一个 Memory Protection Provider。如果平台还依赖 PMP/Smepmp 进行独立的 M-mode 固件保护，就必须在新后端或者平台初始化中保留这些保护措施，不能假设原来的 PMP Backend 会自动同时执行。

## 8.3 完整的调用过程

![](img/invocation_procedure.png)

这里能够看出：

| 切换场景 | 是否改变 MPT |
|---|---|
| Linux → OP-TEE | 是，选择目标 Domain 保护上下文 |
| OP-TEE → Linux | 是 |
| OP-TEE Core → TA | 通常否 |
| TA → OP-TEE Core | 通常否 |
| TA1 → TA2 | 通常否 |
| ldelf → TA | 通常否 |
| OP-TEE → Linux RPC | 是 |
| Linux RPC → OP-TEE | 是 |

实际上，在单 OP-TEE Domain 的设计下，OP-TEE 内部绝大部分 Context Switch 都无须触碰 MPT。

---

# 九、模块 06：Core MMU 需要做哪些适配

这是你之前一直关注的问题。

特别是：

> OP-TEE 修改自己的 Sv39 Page Table 时，是不是也应该同步修改 MPT？

我的结论是：

**绝大多数情况下不需要。是否修改 MPT，应当由物理内存的跨 Domain 授权变化决定。**

## 9.1 当前上游的核心实现

重点源码：

[core/arch/riscv/mm/core_mmu_arch.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/mm/core_mmu_arch.c)

[core/mm/core_mmu.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/core_mmu.c)

需要重点阅读以下函数。

| 函数 | 当前职责 | SMMPT 适配建议 |
|---|---|---|
| `core_init_mmu_map()` | 初始化内存映射 | 检查静态布局与 Domain Policy |
| `core_mmu_init_phys_mem()` | 初始化物理内存池 | 确保内存池归属正确 |
| `core_mmu_map_pages()` | 建立离散物理页映射 | 增加授权前置约束 |
| `core_mmu_unmap_pages()` | 删除映射 | 保证 TLB 同步及撤权顺序 |
| `core_mmu_add_mapping()` | 动态映射物理区域 | 检查 MMIO 和临时映射权限 |
| `core_mmu_create_user_map()` | 创建 TA 页表上下文 | 原则上复用 |
| `core_mmu_set_user_map()` | 切换 TA 地址空间 | 原则上复用 |
| `core_pbuf_is()` | 判断物理内存类型 | 保留分类语义 |
| `tlbi_remote()` | 跨 Hart TLB 同步 | 审核 Domain Switch 下的目标集合 |

## 9.2 不建议直接修改 core_pbuf_is() 的语义

当前 `core_pbuf_is()` 对 `CORE_MEM_NON_SEC` 的判断，主要来源于：

```c
pbuf_is_inside(nsec_shared, pbuf, len)
```

以及：

```c
pbuf_is_nsec_ddr(pbuf, len)
```

它回答的是：

> 这块物理内存是否属于 OP-TEE 已知的 Non-secure Memory？

如果将它直接修改成：

```c
return rdsm_check_access(pa, size);
```

就会引入很多问题。

例如：

- 一块 Linux 内存尚未共享，但允许申请共享。
- 一块内存历史上属于 Linux，目前已经被借给 OP-TEE。
- 一块内存是合法 Non-secure RAM，但当前没有访问权限。
- 一块内存拥有 OP-TEE 访问权限，但不能提供给普通 User TA。

所以建议新增单独的抽象。

```c
enum rdsm_mem_access {
    RDSM_MEM_READ  = BIT(0),
    RDSM_MEM_WRITE = BIT(1),
    RDSM_MEM_EXEC  = BIT(2),
};

bool rdsm_mem_is_authorized(paddr_t pa,
                            size_t size,
                            unsigned int access);
```

同时保留：

```c
core_pbuf_is(...)
```

分别处理分类与授权问题。

不过，这个查询接口只适合作为静态布局检查、调试或者已有授权状态的辅助检查。

对于动态共享，单纯执行：

```c
check_access();

map_pages();
```

存在检查完成之后授权发生变化的竞态。

因此还必须存在能够维持授权有效期的 Grant 对象。

后面我们会深入讨论。

---

# 十、模块 07、08：Secure Memory Allocator、ldelf 与 User TA

这部分我们沿着之前已经讨论过的 `fobj → mobj → vm_region → Page Table` 路径继续分析。

## 10.1 以 ldelf 分配 ZI Memory 为例

当前源码：

- [core/kernel/ldelf_syscalls.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/kernel/ldelf_syscalls.c)
- [core/mm/fobj.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/fobj.c)
- [core/mm/phys_mem.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/phys_mem.c)
- [core/mm/vm.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/vm.c)

当前 RISC-V 禁用了 User TA Paging。

因此在当前配置下，主要分配链是：

![](img/smmpt_ldelf.png)

假设 TA 启动时请求分配 16 KiB。

物理内存分配结果为：

```text
0x91000000
0x91001000
0x91002000
0x91003000
```

这些页在 OP-TEE 启动之前就已经属于 OP-TEE Domain。

```text
Linux MPT   = ---
OP-TEE MPT  = RW
```

随后 OP-TEE 创建相应的 User VA Mapping：

```text
TA VA 0x40000000 → PA 0x91000000
TA VA 0x40001000 → PA 0x91001000
TA VA 0x40002000 → PA 0x91002000
TA VA 0x40003000 → PA 0x91003000
```

整个过程中：

- 需要分配物理内存。
- 需要创建 fobj。
- 需要创建 mobj。
- 需要创建 vm_region。
- 需要创建 PTE。
- 需要执行必要的地址转换同步。
- **不需要修改 MPT。**

因为物理页的 Domain 归属从来没有变化。

## 10.2 TA 退出时是否需要撤销 MPT

同样不需要。

假设：

```text
TA1 释放 PA 0x91000000
```

随后：

```text
TA2 申请到了 PA 0x91000000
```

物理页的 Owner 仍然是 OP-TEE Domain。

OP-TEE 需要保证：

- TA1 的旧映射已经撤销。
- TA1 对该页的引用已经释放。
- 必要的 TLB 失效已经完成。
- 内存内容按照安全要求清零。
- TA2 无法读取 TA1 的历史数据。

MPT 不负责区分 TA1 与 TA2。

## 10.3 但是 TA Code 的执行权限必须单独考虑

这是 Secure Memory Allocator 适配时很容易忽略的一个问题。

假设你将整个 TA RAM 的 OP-TEE MPT 权限统一设置为：

```text
RW-
```

那么 TA Loader 可以写入代码。

OP-TEE 也能够将 User PTE 修改为：

```text
R-X
```

但是执行 TA 时：

```text
PTE = R-X
MPT = RW-
```

最终仍然没有执行权限。

结果就是：

```text
Instruction Access Fault
```

因此有两种实现策略。

### 策略 A：MPT 提供上限权限，OP-TEE PTE 实现细粒度 W^X

```text
TA RAM MPT        = RWX

TA .text PTE      = R-X
TA .rodata PTE    = R--
TA .data PTE      = RW-
TA .stack PTE     = RW-
```

优点：

- 复用当前 ldelf、fobj、mobj、vm 机制。
- 无须在 TA Loader 每次修改映射时调用 RDSM。
- 性能开销小。

局限：

- Domain 层没有独立执行 W^X。
- 需要信任 OP-TEE Core 正确控制 TA 的页表权限。

### 策略 B：MPT 同样执行物理页级 W^X

```text
Loading 阶段      MPT = RW-
Executing 阶段    MPT = R-X
Reclaim 阶段      MPT = RW-
```

这需要额外适配：

- `ldelf_syscall_map_bin()`
- `ldelf_syscall_set_prot()`
- `vm_set_prot()`
- Code Page Sharing
- Physical Page Alias
- fobj 生命周期
- 远程 `FENCE.I`
- RDSM Permission Transition

因为 MPT 以 PA 为粒度，同一物理代码页如果同时存在多个 VA Alias，它们的 MPT 权限会一起受到影响。

**如果我是你们这个项目的负责人，第一阶段会选择策略 A。**

先完整保障 Linux 与 OP-TEE 之间的 Domain 隔离，再将 MPT W^X 作为后续安全增强单独设计。

---

# 十一、模块 09：Static Shared Memory

这是我最建议你们在 Palladium 或 ZeBu 上首先打通的方案。

## 11.1 内存布局

假设定义：

```makefile
CFG_TDDRAM_START = 0x90000000
CFG_TDDRAM_SIZE  = 0x04000000

CFG_SHMEM_START  = 0x94000000
CFG_SHMEM_SIZE   = 0x01000000
```

其中：

| 区域 | 大小 | Linux MPT | OP-TEE MPT |
|---|---:|---|---|
| TDDRAM | 64 MiB | --- | 依据用途 |
| SHMEM | 16 MiB | RW | RW |

建议在自己的 `plat-xxx/conf.mk` 中设置：

```makefile
$(call force,CFG_CORE_RESERVED_SHM,y)
$(call force,CFG_CORE_DYN_SHM,n)
```

如果是从 `plat-virt` 复制出来的平台，需要修改原来的强制配置。

还需要同步修改 Linux 驱动、设备树和 RDSM 的物理内存策略。

## 11.2 对应的上游代码路径

![](img/smmpt_impl.png)

其中相关函数已经存在。

- `teecore_init_pub_ram()`
- `default_mobj_init()`
- `tee_entry_get_shm_config()`
- `set_tmem_param()`
- `mobj_shm_alloc()`

Static SHM 的优势在于：

**所有跨 Domain 的物理访问权限都可以在启动前确定。**

运行过程中不需要修改 MPT。

因此你可以十分有效地分离问题。

| 验证结果 | 初步判断 |
|---|---|
| OP-TEE 无法启动 | Boot、MPT、Page Table、MMIO 问题 |
| OP-TEE 启动成功，Fast Call 失败 | Dispatcher/ABI 问题 |
| Fast Call 成功，Standard Call 失败 | SHM、参数映射问题 |
| PTA 成功，User TA 失败 | TA Loader、User Page Table、执行权限问题 |
| User TA 成功，RPC 失败 | RPC ABI、共享内存生命周期问题 |

对于硬件仿真资源昂贵、单次启动耗时较长的项目，这样的阶段划分非常有价值。

---

# 十二、模块 10：Dynamic Shared Memory

**这是整个 SMMPT 适配中，我认为最需要深入研究的模块。**

如果你只希望这篇文章解决一个以前没有讲清楚的问题，我希望就是下面这一部分。

## 12.1 OP-TEE Dynamic SHM 的完整调用路径

根据 OP-TEE 的共享内存设计，Non-secure World 可以把非连续的物理页组织成 4 KiB Page List，通过 `OPTEE_MSG_CMD_REGISTER_SHM` 注册到 OP-TEE。[OP-TEE documentation documentation](https://optee.readthedocs.io/en/latest/architecture/core.html?utm_source=chatgpt.com)

相关源码：

- [core/arch/riscv/kernel/thread_optee_abi.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_optee_abi.c)
- [core/tee/entry_std.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/tee/entry_std.c)
- [core/kernel/msg_param.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/kernel/msg_param.c)
- [core/mm/mobj_dyn_shm.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/mobj_dyn_shm.c)

完整调用关系：

```mermaid
flowchart TD
    A["Linux REGISTER_SHM"]
    B["thread_handle_std_abi"]
    C["thread_alloc_and_run"]
    D["__thread_std_abi_entry"]
    E["std_abi_entry"]
    F["std_entry_with_parg"]
    G["mobj_mapped_shm_alloc<br/>映射参数页"]
    H["get_msg_arg"]
    I["tee_entry_std"]
    J["register_shm"]
    K["msg_param_mobj_from_noncontig"]
    L["msg_param_extract_pages"]
    M["mobj_mapped_shm_alloc<br/>映射页列表"]
    N["mobj_reg_shm_alloc<br/>创建数据页对象"]
    O["mobj_reg_shm_unguard"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K
    K --> L --> M
    L --> N --> O
```

这里至少存在三种不同的物理内存。

| 类型 | 内容 | 使用阶段 |
|---|---|---|
| Argument Page | `struct optee_msg_arg` | 调用入口 |
| Page List Page | 非连续物理地址数组 | 注册阶段 |
| Payload Pages | 实际共享数据 | Invoke、RPC 等阶段 |

这三种页面可能来自完全不同的物理地址。

它们都要被 SMMPT 正确处理。

---

## 12.2 第一个需要适配的位置：Argument Page

在 `thread_optee_abi.c` 中：

```c
std_entry_with_parg()
```

是重要的调用入口。

它大致执行以下逻辑：

```c
if (is_static_shared_memory(parg)) {
    arg = translate_static_shm(parg);
} else {
    mobj = map_dynamic_argument_page(parg);
    arg = get_argument_from_mobj(mobj);
}

return handle_standard_call(arg);
```

当前动态参数页通过：

```c
mobj_mapped_shm_alloc(&parg, 1, 0, 0);
```

进行映射。

随后 `get_msg_arg()` 会第一次真正读取：

```c
*num_params = READ_ONCE((*arg)->num_params);
```

这个时间点非常关键。

假设 Linux 分配了一个 PA：

```text
Argument Page = 0x85000000
```

其权限为：

```text
Linux MPT    = RW
OP-TEE MPT   = ---
```

那么 OP-TEE 甚至还不知道 Linux 发来的命令是不是 `REGISTER_SHM`，就已经因为读取 `num_params` 而触发 Access Fault。

所以：

**只在 `register_shm()` 当中添加 MPT 授权逻辑一定不够。**

因为第一次访问发生在 `register_shm()` 之前。

### 建议实现

为 Argument Page 设计以下三种方案之一。

| 方案 | 实现方式 | 建议程度 |
|---|---|---|
| 固定共享参数池 | Argument Page 永远来自预共享区域 | 最推荐的初期实现 |
| Linux 预授权 | Linux 进入 OP-TEE 前通过 RDSM 授权 | 推荐 |
| Monitor 辅助授权 | RDSM 在处理 TEE Entry 时验证并授权参数页 | 可采用 |

在严格隔离模型中，不能允许 OP-TEE 仅凭 Linux 传入的任意 PA 就单方面扩大自己的访问范围。

RDSM 必须对授权来源、目标 Domain、页面归属和权限进行验证。

---

## 12.3 第二个需要适配的位置：Page List Page

在：

```c
msg_param_extract_pages()
```

中，OP-TEE 会读取 Linux 提供的非连续物理页数组。

它在逻辑上具有下面的结构。

```c
struct page_list {
    uint64_t pages[511];
    uint64_t next;
};
```

计算过程：

```text
4096 / 8 = 512
```

最后一个 64-bit 字段存放下一张 Page List 的地址，因此每个 Page List Page 可以保存 511 个数据页地址。

例如 Linux 注册 4 MiB 内存。

```text
4 MiB / 4 KiB = 1024 Pages
```

需要：

```text
ceil(1024 / 511) = 3 个 Page List Pages
```

结构如下。

```mermaid
flowchart TD
    ARG["Argument Page"]
    P0["Page List 0<br/>511 entries"]
    P1["Page List 1<br/>511 entries"]
    P2["Page List 2<br/>2 entries"]
    D0["Payload 0~510"]
    D1["Payload 511~1021"]
    D2["Payload 1022~1023"]

    ARG --> P0
    P0 --> P1
    P1 --> P2
    P0 --> D0
    P1 --> D1
    P2 --> D2
```

如果 MPT 仅仅授权了 Payload Pages：

```text
Argument Page   RW
Page List       ---
Payload Pages   RW
```

那么注册依然会失败。

因为 OP-TEE 在访问第一个数据页之前，必须先读 Page List。

当前 `msg_param_extract_pages()` 会调用：

```c
mobj_mapped_shm_alloc(&buffer, 1, 0, 0);
```

当跨越 Page List Page 边界时，还会重新创建临时映射。

因此需要确保每个 Page List Page：

1. 在第一次读取之前获得授权。
2. 在访问下一张 Page List 时重新验证其地址。
3. 保证读取期间授权有效。
4. 将读取的页地址保存在 OP-TEE Private RAM。
5. 后续针对保存的副本进行验证和授权关联。
6. 不再需要 Page List 时，释放相应临时授权引用。

还需要考虑正常世界可以并发修改共享描述符。

授权验证和最终使用应当绑定到同一份已经捕获的页面列表，避免校验一份数据、实际映射另一份数据。

---

## 12.4 第三个需要适配的位置：Payload Pages

当前 `register_shm()` 调用：

```c
msg_param_mobj_from_noncontig(...)
```

最终会进入：

```c
mobj_reg_shm_alloc()
```

源码位于：

[core/mm/mobj_dyn_shm.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/mobj_dyn_shm.c)

当前主要检查内容包括：

- `num_pages` 合法性。
- 页地址对齐。
- 总长度是否溢出。
- 页面是否属于 Non-secure Memory。
- 页面是否与 Protected Memory 冲突。
- 注册并发布 mobj。

其中有一个关键检查：

```c
core_pbuf_is(CORE_MEM_NON_SEC,
             mobj_reg_shm->pages[i],
             SMALL_PAGE_SIZE)
```

这正是前面提到的 Memory Classification。

严格动态隔离下，还应当增加 Memory Authorization。

建议的伪代码：

```c
static TEE_Result validate_shm_pages(
        struct rdsm_grant *grant,
        const paddr_t *pages,
        size_t num_pages,
        uint32_t access)
{
    size_t n = 0;

    for (n = 0; n < num_pages; n++) {
        if (!IS_ALIGNED(pages[n], SMALL_PAGE_SIZE))
            return TEE_ERROR_BAD_PARAMETERS;

        if (!core_pbuf_is(CORE_MEM_NON_SEC,
                          pages[n],
                          SMALL_PAGE_SIZE))
            return TEE_ERROR_SECURITY;
    }

    return rdsm_grant_validate_pages(grant, pages,
                                     num_pages, access);
}
```

注意这里的 `rdsm_grant_validate_pages()` 是建议新增的接口。

它应当验证：

- Grant 是否由合法 Owner 创建。
- 接收方是否为当前 OP-TEE Domain。
- Grant 是否仍然有效。
- Grant 对应的 PA 集合是否与 mobj 完全匹配。
- 实际申请权限是否超出授权范围。
- 页面是否与其他不兼容的授权冲突。
- 是否具有正确的 Generation。
- 授权是否能够维持到最后一次访问完成。

到这个层次，才算真正开始修改 Dynamic SHM。

---

# 十三、模块 11：MOBJ 必须如何改造

我认为这部分才是 OP-TEE 内部最重要的软件设计问题。

## 13.1 当前 mobj_reg_shm 的数据结构

当前上游的 `struct mobj_reg_shm` 中包含：

| 字段 | 用途 |
|---|---|
| `mobj` | 通用 Memory Object |
| `next` | 注册链表 |
| `cookie` | Normal World 提供的对象标识 |
| `mm` | Core Virtual Mapping |
| `page_offset` | 第一页内部偏移 |
| `mapcount` | Core 映射引用计数 |
| `guarded` | 是否允许通过 Cookie 主动释放 |
| `releasing` | 是否进入释放阶段 |
| `release_frees` | 最后引用是否已经释放 |
| `pages[]` | 实际 PA 数组 |

引入 SMMPT 后，建议增加一个新的 Grant 对象。

```c
struct rdsm_grant {
    uint64_t handle;
    uint64_t generation;

    uint64_t owner_domain;
    uint64_t receiver_domain;

    uint32_t permissions;
    uint32_t flags;

    size_t num_pages;

    struct refcount refc;

    enum rdsm_grant_state state;
};
```

然后在 `mobj_reg_shm` 中增加：

```c
#ifdef CFG_RISCV_RDSM_DYNAMIC_SHM
    struct rdsm_grant *grant;
#endif
```

更适合 upstream 的做法，是进一步抽象为与具体架构无关的 Memory Access Grant，并由 RISC-V 平台实现其后端，避免在通用 `mobj` 中引入过多架构条件编译。

## 13.2 为什么不能直接复用 cookie

因为 Cookie 是软件对象的标识。

Grant Handle 是 RDSM 管理的跨 Domain 授权标识。

两者具有不同的信任属性。

| 属性 | SHM Cookie | RDSM Grant |
|---|---|---|
| 创建者 | 通常为 Normal World | RDSM |
| 主要用途 | 查找 OP-TEE Memory Object | 表示物理访问授权 |
| 是否天然可信 | 否 | 由 RDSM 验证 |
| 是否表示权限 | 否 | 是 |
| 是否表示 Owner | 否 | 应当绑定 |
| 是否需要防止失效后复用 | 需要 | 需要 |
| 是否直接对应 MPT 状态 | 否 | 应当关联 |

不能因为：

```c
mobj_reg_shm_get_by_cookie(cookie)
```

成功，就认为相应 MPT 授权仍然有效。

建议的关系是：

```mermaid
flowchart LR
    A["Linux SHM Cookie"]
    B["mobj_reg_shm"]
    C["RDSM Grant"]
    D["授权页面记录"]
    E["MPT Permissions"]

    A --> B --> C --> D --> E
```

其中 `mobj_reg_shm` 保存对 Grant 的有效引用。

## 13.3 必须区分四种生命周期

这是整个设计最关键的地方之一。

| 生命周期 | 对应对象 | 结束条件 |
|---|---|---|
| Shared Memory Registration | Cookie 注册关系 | UNREGISTER_SHM |
| Memory Object | `mobj.refc` | 最后一个对象引用释放 |
| Core Virtual Mapping | `mapcount` | 最后一个 Core Mapping 解除 |
| Domain Authorization | RDSM Grant | 全部合法访问结束并完成撤权同步 |

它们不一定同时结束。

例如：

```text
REGISTER_SHM
    mobj.refc = 1
    mapcount = 0
    grant = ACTIVE
```

执行一次 Invoke 时：

```text
INVOKE_COMMAND
    mobj.refc = 2
    mapcount = 0 或更多
    grant = ACTIVE
```

Invoke 完成：

```text
INVOKE_COMMAND RETURN
    mobj.refc = 1
    mapcount = 0
    grant = ACTIVE
```

随后下一次 Invoke：

```text
INVOKE_COMMAND
    mobj.refc = 2
    grant = ACTIVE
```

最终：

```text
UNREGISTER_SHM
    阻止新引用
    等待已有引用退出
    解除剩余映射
    释放 Grant 引用
    完成必要的 MPT 撤权
```

这里的引用计数仅为说明生命周期的简化示例。

## 13.4 为什么不能在 mobj_reg_shm_dec_map() 中直接撤销 MPT

当前上游：

```c
mobj_reg_shm_inc_map()
```

在必要时执行：

```c
core_mmu_map_pages(...)
```

而：

```c
mobj_reg_shm_dec_map()
```

负责释放 Core VA Mapping。

但是 User TA 的共享内存映射还可能通过另一条路径建立。

```mermaid
flowchart TD
    A["mobj_reg_shm"]
    B["Core Mapping"]
    C["User TA Mapping"]
    D["mobj_reg_shm_inc_map"]
    E["core_mmu_map_pages"]
    F["vm_map_param"]
    G["vm_map"]
    H["User Page Table"]
    I["Physical Pages"]

    A --> B --> D --> E --> I
    A --> C --> F --> G --> H --> I
```

当：

```text
mapcount = 0
```

时，只能说明当前没有相应的 Core 映射引用，不能由此推导：

```text
不存在 User TA Mapping
不存在其他 mobj
不存在正在执行的 RPC
不存在其他 Hart 的访问
```

因此：

**MPT Grant 的生命周期应该覆盖所有可能使用这组物理页的对象和映射。**

它不能直接等同于 `mapcount`。

---

# 十四、动态共享内存应该如何撤销

## 14.1 当前上游的释放路径

```mermaid
flowchart TD
    A["OPTEE_MSG_CMD_UNREGISTER_SHM"]
    B["unregister_shm"]
    C["mobj_reg_shm_release_by_cookie"]
    D["releasing = true"]
    E["mobj_put"]
    F{"最后一个引用已释放？"}
    G["等待 shm_cv"]
    H["mobj_reg_shm_free"]
    I["reg_shm_free_helper"]
    J["reg_shm_unmap_helper"]
    K["core_mmu_unmap_pages"]
    L["free"]

    A --> B --> C --> D --> E --> F
    F -->|否| G --> H
    F -->|是| H
    H --> I
    I -->|仍有映射| J --> K --> L
    I -->|无映射| L
```

目前 OP-TEE 已经存在一个相当完整的对象释放同步机制。

因此我们可以复用现有的：

- `releasing`
- `release_frees`
- `shm_mu`
- `shm_cv`
- `mobj.refc`

并在其基础上扩展 Grant 生命周期。

## 14.2 建议增加的状态机

```mermaid
stateDiagram-v2
    [*] --> Private
    Private --> GrantPending
    GrantPending --> Active: RDSM授权成功
    GrantPending --> Private: 授权失败
    Active --> Closing: 请求注销
    Closing --> Drained: 引用和映射退出
    Drained --> Revoking: 开始撤权
    Revoking --> Revoked: Hart和设备同步完成
    Revoked --> Private: Owner恢复独占
    Revoking --> Quarantined: 同步失败
    Quarantined --> Revoking: 可信恢复
```

注意，普通 Shared Memory 最初的 Owner 通常仍然是 Linux。

所以这里的 `Private` 表示 Linux 独占，`Active` 表示 Linux 和 OP-TEE 共享。

## 14.3 一个正确的注销顺序

建议设计成：

1. 标记对象 `releasing`。
2. 禁止新的 Cookie Lookup 获得引用。
3. 等待所有正在执行的 Invoke 和 RPC 完成。
4. 移除受影响的 User Mapping。
5. 移除 Core Mapping。
6. 完成必要的本地和远程 TLB 失效。
7. 释放对应的 RDSM Grant 引用。
8. 当最后一个有效授权引用退出时，由 RDSM 更新 MPT。
9. 完成相关 Hart 的 MPT Cache 失效。
10. 如涉及 DMA，完成设备访问撤销和相关同步。
11. RDSM 确认撤权完成。
12. 释放剩余元数据，允许 Owner 安全复用物理页。

### 为什么需要 Quarantined 状态

假设我们有 16 个 Hart。

RDSM 已经修改了内存中的 MPT，但是 Hart 7 没有完成相应同步。

现在允许 Linux 把物理页重新分配给另一个用途，就可能造成旧访问权限在某个 Hart 上继续有效。

因此出现超时或者同步失败时，正确的策略是保持页面不可重新分配，等待受控恢复。

不能因为软件执行到：

```c
free(mobj);
```

就宣布撤权已经完成。

## 14.4 对现有锁设计的影响

上游 `reg_shm_free_helper()` 的某些执行路径持有：

```c
reg_shm_slist_lock
```

并且还可能操作：

```c
reg_shm_map_lock
```

因此不应该直接在原有 Spinlock 临界区随意插入一个可能等待跨 Hart 同步、可能发生阻塞或者需要 RPC 的 RDSM 请求。

建议采用两阶段释放。

```c
/* Phase 1: prevent new users */
lock_registration_list();

mark_releasing(obj);
detach_from_lookup(obj);

unlock_registration_list();

/* Phase 2: drain and revoke */
wait_for_existing_users(obj);

remove_all_mappings(obj);

res = rdsm_grant_release(obj->grant);

if (res)
    quarantine_object(obj);
else
    destroy_object(obj);
```

这是伪代码。真实实现还需要保留对象自身的有效引用，并协调现有的 `shm_mu` 和 Condition Variable。

这也是我认为 MOBJ 的改造工作量会比较大的原因之一。

---

# 十五、一个完整的 Dynamic SHM 实例

我们把前面所有内容串联起来。

假设 Linux CA 执行：

```c
TEEC_SharedMemory shm = {
    .buffer = buf,
    .size = 8192,
    .flags = TEEC_MEM_INPUT | TEEC_MEM_OUTPUT,
};

TEEC_RegisterSharedMemory(&ctx, &shm);
```

假设 Linux 驱动最终采用直接注册，并且用户缓冲区并没有 4 KiB 对齐。

```text
Buffer Offset = 0xF80
Buffer Size   = 0x2000
```

实际需要的页面数量：

\[
N=\left\lceil\frac{0xF80+0x2000}{0x1000}\right\rceil=3
\]

Linux 最终获得以下页面。

| Page | PA | 实际有效区域 |
|---|---|---|
| Page 0 | `0x85005000` | 最后 128 Bytes |
| Page 1 | `0x86012000` | 整页 4096 Bytes |
| Page 2 | `0x89023000` | 前 3968 Bytes |

另外还有：

```text
Argument Page  = 0x84000000
Page List Page = 0x84001000
```

为了简化，假设 Argument Page 和 Page List Page 来自固定共享控制池。

## 15.1 初始状态

| PA | Linux MPT | OP-TEE MPT |
|---|---|---|
| `0x84000000` | RW | RW |
| `0x84001000` | RW | RW |
| `0x85005000` | RW | --- |
| `0x86012000` | RW | --- |
| `0x89023000` | RW | --- |

## 15.2 Linux 请求授权

Linux 将页面集合提交给 RDSM。

建议接口逻辑：

```c
grant = rdsm_share_pages(
    OPTEE_DOMAIN,
    pages,
    3,
    RDSM_MEM_READ | RDSM_MEM_WRITE);
```

RDSM 验证并更新 OP-TEE MPT。

| PA | Linux MPT | OP-TEE MPT |
|---|---|---|
| `0x85005000` | RW | RW |
| `0x86012000` | RW | RW |
| `0x89023000` | RW | RW |

返回：

```text
Grant Handle = 0x1234
Generation   = 8
```

## 15.3 OP-TEE 注册 Shared Memory

OP-TEE 获得：

```text
Cookie       = Linux 提供的对象标识
Grant        = 0x1234
Generation   = 8
Page Offset  = 0xF80
Size         = 8192
```

然后创建：

```c
struct mobj_reg_shm;
```

并在完成授权验证后发布该对象。

## 15.4 TA 使用共享内存

调用路径：

```text
entry_invoke_command()
    → copy_in_params()
    → set_rmem_param()
    → mobj_reg_shm_get_by_cookie()
    → vm_map_param()
    → vm_map()
```

TA 虚拟地址可能为：

| TA VA | PA |
|---|---|
| `0x40000000` | `0x85005000` |
| `0x40001000` | `0x86012000` |
| `0x40002000` | `0x89023000` |

传给 TA 的实际 Buffer 地址为：

```text
0x40000F80
```

TA 看到的有效大小为：

```text
8192 Bytes
```

## 15.5 这里存在一个更深层的隔离问题

虽然 CA 只注册 8192 Bytes，但是 MPT 授权的物理内存总量为：

```text
3 × 4096 = 12288 Bytes
```

多出来的范围包括：

```text
Page 0 前 3968 Bytes
Page 2 后 128 Bytes
```

共计 4096 Bytes。

这说明：

**4 KiB 粒度的 MPT 无法实现任意字节范围的独立授权。**

即使 OP-TEE 软件准确记录了 `offset` 和 `size`，硬件权限仍然是按页生效的。

如果你们要求保证共享缓冲区之外的数据不可被另一个 Domain 访问，那么 Linux 端还需要实现：

- 整页独占的共享缓冲区。
- 页首和页尾采用 Bounce Buffer。
- 对不足一页的部分执行 Copy-in/Copy-out。
- 避免多个不同安全归属的数据共用同一物理页。

这个问题是 Dynamic SHM 在严格双向隔离下必须考虑的，单纯修改 OP-TEE 无法完整解决。

---

# 十六、模块 12：RPC 与 tee-supplicant

这是第二个极其容易被低估的模块。

很多人会认为，只要 Linux 成功注册了 Shared Memory，OP-TEE 就可以正常使用 RPC。

实际上，RPC 具有自己独立的内存分配路径。

## 16.1 当前源码中的 RPC 入口

主要位于：

[core/arch/riscv/kernel/thread_optee_abi.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_optee_abi.c)

| 函数 | 职责 |
|---|---|
| `thread_rpc_alloc_arg()` | 分配 RPC Argument |
| `rpc_shm_mobj_alloc()` | 创建 RPC 共享内存对象 |
| `get_rpc_arg()` | 获取 RPC 消息缓冲区 |
| `thread_rpc_cmd()` | 发起 RPC |
| `get_rpc_alloc_res()` | 解析 Normal World 返回的新共享内存 |
| `thread_rpc_alloc_payload()` | 分配 Payload |
| `thread_rpc_alloc_kernel_payload()` | 分配 Kernel Payload |
| `thread_rpc_free()` | 释放 RPC 共享内存 |
| `clear_prealloc_rpc_cache()` | 清理预分配 RPC 缓存 |

这里所有可能新获得 Linux PA 的地方都需要重新检查。

## 16.2 以动态加载一个 REE-FS TA 为例

```mermaid
sequenceDiagram
    participant C as Linux CA
    participant O as OP-TEE Core
    participant R as RDSM
    participant S as tee-supplicant

    C->>O: OpenSession
    O->>O: 查找 TA
    O->>R: RPC Request
    R->>S: 切换至 Linux
    S->>S: 分配共享缓冲区
    S->>R: 请求授权共享页
    R->>R: 验证并更新 MPT
    S->>S: 读取 TA 文件
    S->>R: RPC Return
    R->>O: 恢复 OP-TEE
    O->>O: 验证 Grant 和 Payload
    O->>O: 验证 TA 并加载到私有内存
    O->>R: 结束共享授权
    O->>C: OpenSession 完成
```

这个过程至少涉及：

- 最初的 Linux 调用 Argument Page。
- RPC Argument。
- RPC Payload。
- TA 文件缓冲区。
- OP-TEE Private RAM 中的加载结果。
- ldelf 所使用的用户态内存。

不能假定初始调用的共享授权会自动覆盖后续 RPC 新分配的页面。

## 16.3 特别注意 RPC Cache

当前 OP-TEE 支持：

```text
CFG_PREALLOC_RPC_CACHE
```

使用完成之后，某些 RPC Argument 可以被缓存在线程上下文当中，后续再次使用。

因此需要明确：

```c
thr->rpc_mobj
```

所关联的 Grant 生命周期。

如果：

```text
RPC 返回
    ↓
撤销 MPT
    ↓
thr->rpc_mobj 仍然缓存
```

那么下一次使用这个对象时就可能出现 Access Fault。

初期建议：

```makefile
CFG_PREALLOC_RPC_CACHE = n
```

待普通 RPC 的 Grant 生命周期验证完成之后，再启用并验证缓存路径。

## 16.4 必须覆盖所有 ABI 入口

当前 RISC-V `std_abi_entry()` 支持：

| ABI | 需要验证的内容 |
|---|---|
| `OPTEE_ABI_CALL_WITH_ARG` | 参数页授权 |
| `OPTEE_ABI_CALL_WITH_RPC_ARG` | 参数页与附加 RPC Argument 的完整范围 |
| `OPTEE_ABI_CALL_WITH_REGD_ARG` | 已注册对象、Cookie、Offset、Grant |
| `OPTEE_ABI_CALL_RETURN_FROM_RPC` | 恢复线程以及 RPC 返回缓冲区权限 |

只修改其中一个入口无法覆盖完整的 OP-TEE 调用链。

另外还有：

```c
set_tmem_param()
```

在接收到 `OPTEE_MSG_ATTR_NONCONTIG` 参数时，也会直接创建临时内存对象。

这一条路径不会总是经过显式的 `REGISTER_SHM`，同样需要授权支持。

这也是建议将 Grant 管理放在公共 SHM 对象层的重要原因。

---

# 十七、模块 13：Trusted Thread、RPC Suspend 与跨 Hart 恢复

这部分与你们的 16 Hart 设计关系极大。

## 17.1 OP-TEE 的 Trusted Thread 可以跨 Hart 恢复

当前上游：

[core/arch/riscv/kernel/thread_arch.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_arch.c)

存在两个关键函数：

```c
thread_state_suspend()
```

和：

```c
thread_resume_from_rpc()
```

在 Suspend 时，如果存在活动的 User Mapping，OP-TEE 会保存其上下文，然后清除当前 Hart 的 User Mapping。

其主要逻辑是：

```c
core_mmu_get_user_map(&threads[ct].user_map);
core_mmu_set_user_map(NULL);
```

Resume 时又会恢复：

```c
core_mmu_set_user_map(&threads[n].user_map);
```

而且当前实现明确考虑线程可能在其他 Hart 上恢复。

## 17.2 一个非常典型的运行场景

```mermaid
sequenceDiagram
    participant H0 as Hart 0
    participant R as RDSM
    participant L as Linux
    participant H7 as Hart 7

    H0->>H0: Trusted Thread 3 执行 TA
    H0->>H0: 使用共享页 P
    H0->>H0: thread_state_suspend
    H0->>R: RPC Exit
    R->>L: Linux Domain
    L->>L: 完成 RPC
    L->>R: 在 Hart 7 请求恢复
    R->>R: 切换 Hart 7 到 OP-TEE Domain
    R->>H7: 恢复调用
    H7->>H7: thread_resume_from_rpc
    H7->>H7: 恢复 User Mapping
    H7->>H7: 再次访问共享页 P
```

假设共享页 P 的权限只在 Hart 0 的保护上下文中生效，那么 Hart 7 恢复时就会失败。

因此设计上必须保证：

- Grant 与逻辑 Domain、Memory Object 关联。
- Grant 不依赖某个固定 Hart。
- 每个可能运行 OP-TEE 的 Hart 能够获得正确的授权状态。
- RDSM 在 Hart 进入 Domain 时检查必要的缓存同步状态。
- Trusted Thread 暂停期间仍然持有需要的 Grant 引用。
- Linux 不能在仍有有效使用者时无条件回收共享页。

## 17.3 需要区分三个 Context

| Context | 管理者 | 典型内容 |
|---|---|---|
| Hart Domain Context | RDSM | `mmpt`、SDID、Supervisor CSR、保护状态 |
| Trusted Thread Context | OP-TEE | GPR、SP、PC、RPC 状态、User Map |
| TA Context | OP-TEE | VM Region、ASID、Session、MOBJ |

不要把 `mmpt` 保存在普通的 OP-TEE `thread_ctx` 中，然后尝试在 Trusted Thread Resume 时恢复。

原因很直接：

- `mmpt` 属于 M-mode CSR。
- Trusted Thread 与 Hart 不具备固定绑定关系。
- 一个 OP-TEE Domain 可以同时执行多个 Trusted Thread。
- 物理访问授权通常属于 Domain。

必要时 OP-TEE 可以保存某个 Grant Handle 或其引用，供线程恢复时验证其内存授权仍然有效。

---

# 十八、模块 14：TLB 与 MPT Cache 一致性

这是我认为整个项目中最容易出现隐蔽性错误的部分。

尤其是多 Hart、频繁 Domain Switch、动态内存回收同时发生的时候。

## 18.1 首先区分四类同步操作

| 操作 | 管理数据 | 主要执行者 |
|---|---|---|
| `SFENCE.VMA` | S-stage Page Table 与翻译缓存 | OP-TEE/Linux |
| `HFENCE.GVMA` | G-stage Translation | Hypervisor/可信虚拟化组件 |
| `MFENCE.PA` | MPT 与 MPT Cache | RDSM |
| `FENCE.I` | 指令获取一致性 | OP-TEE/相关固件 |

另外还包括普通 Memory Fence、必要的 D-cache Maintenance 和 Device IOTLB Invalidation。

最新规范明确规定 `MFENCE.PA` 是 M-mode 指令，并且只同步本地 Hart 对 MPT 的隐式引用。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

## 18.2 当前 OP-TEE 上游已经支持 Remote TLB Invalidation

这是这次查看源码时发现的一个很值得关注的地方。

当前 RISC-V OP-TEE 的：

```text
core/arch/riscv/mm/core_mmu_arch.c
```

已经实现了：

```c
tlbi_remote()
```

并调用：

```c
sbi_remote_sfence_vma(...)
```

或者：

```c
sbi_remote_sfence_vma_asid(...)
```

`tlbi_all()` 当前同时包含：

```c
tlbi_all_local();
tlbi_remote(0, 0, 0, false);
```

所以你们不需要从零开发普通的跨 Hart TLB Shootdown。

需要重点审核的是，**当前 Remote Fence 的目标 Hart 集合在动态 Domain Switch 下是否完整。**

标准 SBI RFENCE 提供远程 `SFENCE.VMA`、`FENCE.I` 等操作，它们与 MPT 失效具有不同的架构语义。[docs.riscv.org](https://docs.riscv.org/reference/sbi/ext-rfence.html?utm_source=chatgpt.com)

## 18.3 一个非常值得你们检查的上游实现细节

当前 OP-TEE 的 `tlbi_remote()` 使用：

```c
SBI_HART_MASK_BASE_ALL
```

表示所有当前调用者可用的 Hart。

OpenSBI 内部：

```text
sbi_tlb_request()
    → sbi_ipi_send_many()
    → sbi_hsm_hart_interruptible_mask()
    → sbi_domain_get_assigned_hartmask()
```

可以查看：

- [sbi_tlb.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_tlb.c)
- [sbi_ipi.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_ipi.c)
- [sbi_hsm.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_hsm.c)

问题在于，当前属于某个 Domain 的 Hart，与历史上运行过这个 Domain 的 Hart，可能是两个不同的集合。

例如：

| Hart | 当前运行环境 | 是否曾运行 OP-TEE |
|---|---|---|
| 0 | OP-TEE | 是 |
| 1 | Linux | 是 |
| 2 | Linux | 是 |
| 3 | OP-TEE | 是 |
| 4 | Linux | 否 |

如果 Hart 0 执行一次撤销映射操作，而当前 Remote Fence 只覆盖 Hart 3，那么 Hart 1 和 Hart 2 是否仍然持有 OP-TEE 历史翻译？

答案取决于你们的 Domain Switch 是否已经清除了相关状态，以及硬件 SDID Tag 的实现方式。

我会把这个问题列为**必须验证的跨组件一致性条件**。仅凭当前源码调用关系，还不能认定你们的平台一定存在错误。

## 18.4 为什么 SFENCE.VMA 不能替代 MFENCE.PA

假设：

```text
VA A → PA P
```

当前：

```text
OP-TEE PTE[P] = RW
OP-TEE MPT[P] = RW
```

RDSM 要禁止 OP-TEE 访问 P。

如果只是执行：

```asm
sfence.vma x0, x0
```

即使 S-stage TLB 全部清空，MPT Cache 仍可能保留旧权限。

反过来，如果只是修改 MPT 并执行：

```asm
mfence.pa x0, x0
```

也不能把它当成普通 PTE 修改所要求的地址翻译同步操作。

尤其在 `Smsd` 下，地址翻译相关的 ASID 和 VMID 作用域会受到当前 SDID 的影响。

因此，即使远端 Hart 收到了普通 RFENCE 请求，也要确认执行该 Fence 时对应的 Domain 上下文是否正确。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

## 18.5 建议采用两种实现阶段

### 第一阶段：保守同步

每次需要切换并复用相关上下文时，采用足够保守的缓存失效方案。

对于 MPT 撤权，RDSM 明确覆盖所有可能保有对应权限缓存的 Hart。

```mermaid
sequenceDiagram
    participant O as OP-TEE
    participant R as RDSM
    participant H1 as Hart 1
    participant H2 as Hart 2
    participant H15 as Hart 15

    O->>O: 停止新访问并解除映射
    O->>R: Release Grant
    R->>R: 更新 MPT
    R->>R: 发布更新并执行本地同步
    par 远程同步
        R->>H1: MPT Invalidate Request
        H1->>H1: MFENCE.PA
        H1-->>R: ACK
    and
        R->>H2: MPT Invalidate Request
        H2->>H2: MFENCE.PA
        H2-->>R: ACK
    and
        R->>H15: MPT Invalidate Request
        H15->>H15: MFENCE.PA
        H15-->>R: ACK
    end
    R->>R: 确认旧访问已安全结束
    R-->>O: Revoke Complete
```

这里的 ACK 必须具有正确的内存排序与访问完成语义，还要处理正在进入 Domain、正在休眠和正在退出的 Hart。

### 第二阶段：Generation-based Synchronization

为了避免每次都给 16 个 Hart 发送 IPI，可以在 RDSM 中增加：

```c
struct domain_mpt_state {
    uint64_t generation;

    struct hart_mask active_harts;
    struct hart_mask resident_harts;
};
```

以及：

```c
struct hart_domain_state {
    uint64_t observed_generation;
};
```

当某个 Hart 重新进入 OP-TEE Domain 时：

```c
if (hart->observed_generation !=
    domain->generation) {

    rdsm_local_mpt_sync(domain);

    hart->observed_generation =
        domain->generation;
}
```

这样可以允许已经离开目标 Domain 的 Hart 延迟执行某些同步操作。

但必须保证：

- Hart 重新进入 Domain 前一定检查 Generation。
- 活动 Hart 的访问已经被阻止或同步。
- 处理 Domain Entry 与 Revoke 并发。
- 离线 Hart 在 Warmboot 时重新建立正确状态。
- 已确认旧权限不能再次被使用后，才允许页面重新分配。

这部分实现应位于 RDSM。

## 18.6 MFENCE.PA 的一个容易出错的细节

对于指定地址的 `MFENCE.PA`，寄存器中传入的是：

```c
pa >> 2
```

而不是：

```c
pa
```

也不是：

```c
pa >> 12
```

根据当前规范：

| 指令操作数 | 含义 |
|---|---|
| `x0, x0` | 所有 Domain、所有 MPT 层级 |
| `x0, rs2` | 指定 SDID、所有层级 |
| `rs1, x0` | 指定物理地址相关 Leaf、所有 SDID |
| `rs1, rs2` | 指定物理地址相关 Leaf、指定 SDID |

修改非 Leaf MPTE 时，不能简单地把只针对 Leaf 的地址失效操作用于所有情况。

此外，对于某些从无权限变为有权限的更新，Frozen 规范允许硬件在有限时间内自动观察到更新，但这不适用于一般的权限撤销。原型验证阶段建议仍然使用显式同步，便于获得确定的行为。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html?utm_source=chatgpt.com)

---

# 十九、模块 15：Interrupt、MMIO、MPXY 与 RSS

## 19.1 所有 MMIO 都要重新建立权限矩阵

当前上游：

[core/arch/riscv/plat-virt/main.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/plat-virt/main.c)

已经包含 UART、APLIC、IMSIC 等设备的映射注册。

例如：

```c
register_phys_mem_pgdir(...)
```

但是这些宏仅仅声明 OP-TEE 的内存映射需求。

它们不会自动配置 RDSM 的 MPT。

你们需要逐个审核：

| Device | 需要确认的内容 |
|---|---|
| UART | 是否允许 OP-TEE 直接访问 |
| PLIC | Context、Enable、Claim/Complete |
| APLIC | 哪些 Interrupt Domain 可配置 |
| IMSIC | 哪些 Interrupt File 页面可访问 |
| Timer | 通过 SBI 还是直接访问 |
| TRNG | OP-TEE 是否独占 |
| Crypto Engine | MMIO、DMA、Interrupt 权限 |
| Mailbox | RSS 通信控制寄存器 |
| Shared SRAM | RSS/OP-TEE 的数据交换 |
| IOMMU | 是否允许 OP-TEE 修改设备地址空间 |
| Reset Controller | 是否必须经过 RDSM/RSS |

尤其需要注意：

```c
register_phys_mem_pgdir(...)
```

可能建立比设备实际寄存器范围更大的虚拟映射。

RDSM 不应该机械地根据 OP-TEE 的 PGDIR 映射大小给整片物理区域授权。

如果设备只有 64 KiB，周围存在其他外设，就应当按实际需要的物理页设置权限。

## 19.2 Foreign Interrupt 也会发生 Domain Switch

当前：

[core/arch/riscv/kernel/thread_rv.S](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_rv.S)

存在：

```c
thread_foreign_interrupt_handler()
```

其处理过程包含：

```text
thread_state_suspend()
    → OPTEE_ABI_RETURN_RPC_FOREIGN_INTR
    → thread_return_to_udomain()
```

因此当 OP-TEE 正在使用共享内存，被一个 Linux 负责处理的中断打断时，也必须确保：

- 原有 Grant 继续有效。
- 当前 Trusted Thread 的 User Mapping 被正确保存。
- RDSM 恢复 Linux 的 Domain Context。
- 中断处理完成之后，正确恢复 OP-TEE 的保护状态。
- 可以在其他合法 Hart 上继续执行。

MPT 负责内存访问控制，Interrupt Assignment 还需要结合平台中断控制器、M-mode 委托策略，必要时结合 `Smsdia` 等扩展共同完成。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsdia.html?utm_source=chatgpt.com)

## 19.3 你们 RSS 场景中还要关注 SBI MPXY

你之前专门研究过 MPXY 和 RPMI，这部分在 SMMPT 集成中要重新检查。

当前上游 OP-TEE：

[core/arch/riscv/kernel/sbi_mpxy.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/sbi_mpxy.c)

已经存在：

```c
sbi_mpxy_set_shmem()
```

它通过内存分配获得通信区域，转换为物理地址，然后向 M-mode 注册。

当前 OpenSBI：

[lib/sbi/sbi_mpxy.c](https://github.com/riscv-software-src/opensbi/blob/a5b651fa4a100a3c4504668d69a671d447b41e80/lib/sbi/sbi_mpxy.c)

已经存在 per-domain、per-hart 的 MPXY 状态管理。

这里必须区分几类共享内存。

| Shared Memory | 通信双方 |
|---|---|
| OP-TEE SHM | Linux ↔ OP-TEE |
| SBI MPXY SHMEM | OP-TEE ↔ M-mode |
| RPMI Transport SHMEM | M-mode ↔ RSS/PuC |
| Device DMA Buffer | OP-TEE ↔ Device |

它们不能统一当作：

```c
MEM_AREA_NSEC_SHM
```

处理。

例如，OP-TEE 提供给 M-mode MPXY 的缓冲区完全可以位于 OP-TEE Private RAM，只要 M-mode 的实现可以合法访问它。

如果 RSS 需要直接 DMA 访问同一片内存，还需要独立检查 RSS 的总线访问控制、地址转换和缓存一致性。

没有必要为了 MPXY 而把 OP-TEE Private RAM 同时开放给 Linux。

---

# 二十、模块 16：Access Fault 与异常处理

## 20.1 必须区分 Page Fault 和 Access Fault

这是后续在 Palladium/ZeBu 上 Debug 时最有价值的一张表。

| Cause | 异常名称 | 常见原因 |
|---:|---|---|
| 1 | Instruction Access Fault | MPT、PMP、PMA、物理访问错误 |
| 5 | Load Access Fault | MPT Read 拒绝等 |
| 7 | Store/AMO Access Fault | MPT Write 拒绝等 |
| 12 | Instruction Page Fault | PTE 或地址转换异常 |
| 13 | Load Page Fault | PTE 无效、读权限等 |
| 15 | Store/AMO Page Fault | PTE 写权限、A/D 等 |

SMMPT 拒绝物理访问会产生对应原始访问类型的 Access Fault。当前 Supervisor Domains 规范的设计中，MPT Violation 由 M-mode RDSM 接收和处理。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html?utm_source=chatgpt.com)

因此不能只在 OP-TEE 的 `abort_handler()` 打断点等待。

**发生 MPT Fault 时，OP-TEE 可能根本没有机会执行自己的异常处理函数。**

需要同时具备两侧的诊断能力。

## 20.2 RDSM 侧建议记录

```c
struct rdsm_fault_info {
    unsigned long hartid;

    unsigned long mcause;
    unsigned long mepc;
    unsigned long mtval;
    unsigned long mtval2;

    unsigned long mstatus;
    unsigned long satp;
    unsigned long hgatp;

    unsigned long mmpt;

    uint64_t logical_domain;
    uint64_t grant_generation;
};
```

根据硬件提供的实际信息，额外记录：

- 发生访问的物理地址。
- 对应 MPTE。
- 期望访问类型。
- 当前 XWR。
- 当前 MPT Level。
- 是否属于 Page Table Walk。
- 对应 Grant Handle。
- 最近一次 MPT 更新的 Generation。

并且要注意：

**`mtval` 不一定直接保存发生 MPT 拒绝的最终物理地址。**

在启用虚拟地址转换时，Access Fault 对应的 `mtval` 可以包含 Faulting VA，也可能因为平台实现而为零。是否能精确还原失败 PA 需要结合具体硬件诊断能力。[docs.riscv.org](https://docs.riscv.org/reference/isa/priv/machine.html?utm_source=chatgpt.com)

## 20.3 OP-TEE 侧需要审核的源码

- [core/arch/riscv/kernel/abort.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/abort.c)
- [core/arch/riscv/mm/core_mmu_arch.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/mm/core_mmu_arch.c)

其中目前：

```c
core_mmu_get_fault_type()
```

将：

```text
CAUSE_LOAD_ACCESS
CAUSE_STORE_ACCESS
```

归类为：

```text
CORE_MMU_FAULT_ACCESS_BIT
```

而 `CAUSE_FETCH_ACCESS` 在该函数中没有对应的专用分类，可能进入默认分支。

如果你们的 Monitor 会向 OP-TEE 注入或转交某些访问异常，就需要审核与补充这条路径。

建议增加明确的错误分类，例如：

```c
CORE_MMU_FAULT_PHYSICAL_ACCESS
```

但是不能仅根据 `scause` 或 `mcause` 就判断一定是 SMMPT。

也不能将所有 Access Fault 都当成尚未授权的合法页面并自动申请授权。

需要区分：

| 场景 | 建议动作 |
|---|---|
| 非法 SHM 请求 | 在访问之前返回错误 |
| User TA 非法访问 | 终止或隔离相应 TA |
| OP-TEE Core 访问未授权地址 | 记录诊断并进入受控失败处理 |
| RDSM Policy 与 Boot Layout 不一致 | 阻止继续启动 |
| 尚未完成的同步或合法过渡 | 仅在明确验证状态后处理 |

---

# 二十一、模块 17：Protected Memory 和 Memory Ownership Transfer

这一部分是本次源码分析中另一个非常有价值的发现。

**当前 OP-TEE 上游实际上已经存在一部分可以复用于 SMMPT 动态所有权转换的基础设施。**

## 21.1 CFG_CORE_DYN_PROTMEM

在当前：

[mk/config.mk](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/mk/config.mk)

中已经存在：

```makefile
CFG_CORE_DYN_PROTMEM ?= n
```

它依赖动态 SHM 和 Secure Data Path 等配置。

对应：

```text
OPTEE_MSG_CMD_GET_PROTMEM_CONFIG
OPTEE_MSG_CMD_LEND_PROTMEM
OPTEE_MSG_CMD_RECLAIM_PROTMEM
```

在非 FF-A 路径中，当前调用链如下。

```mermaid
flowchart TD
    A["OPTEE_MSG_CMD_LEND_PROTMEM"]
    B["lend_protmem"]
    C["mobj_protmem_alloc"]
    D["check_reg_shm_list_conflict"]
    E["protect_mem"]
    F["plat_set_protmem_range"]
    G["建议新增 RDSM Backend"]
    H["撤销 Linux 权限"]
    I["授予 OP-TEE 权限"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

当前的：

```c
protect_mem()
```

最终会调用：

```c
plat_set_protmem_range(m->use_case,
                       m->pa,
                       m->mobj.size);
```

恢复时则会使用 `MOBJ_USE_CASE_NS_SHM` 请求将内存恢复为普通 Non-secure 内存。

## 21.2 一个需要特别警惕的实现细节

在上游：

[core/mm/mobj.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/mobj.c)

当启用了 `CFG_INSECURE` 时，存在一个弱定义的：

```c
plat_set_protmem_range()
```

该 Stub 可以打印警告并返回成功。

这意味着即使软件层的 Protected Memory 操作成功，也不能据此认定实际硬件隔离已经建立。

在你们平台上，建议实现真正的：

```c
TEE_Result plat_set_protmem_range(
        enum mobj_use_case use_case,
        paddr_t pa,
        paddr_size_t size)
{
    if (use_case == MOBJ_USE_CASE_NS_SHM)
        return rdsm_restore_memory(pa, size);

    return rdsm_protect_memory(pa, size, use_case);
}
```

这仍然是接口示例。

真实实现需要增加合法对象、Owner、授权来源、状态转换和失败恢复检查。

## 21.3 Protected Memory 与普通 SHM 的区别

| 属性 | Normal SHM | Protected Memory |
|---|---|---|
| Linux 能否访问 | 可以 | 保护期间通常不可以 |
| OP-TEE 能否访问 | 可以 | 可以 |
| 是否需要撤销 Linux 权限 | 不一定 | 通常需要 |
| 是否涉及独占归属转换 | 通常否 | 是 |
| 是否需要清理历史内容 | 按协议 | 跨信任边界时必须明确保证 |
| 是否需要处理 DMA | 涉及设备时需要 | 涉及设备时需要 |

当前 `lend_protmem()` 还限制了允许的 Use Case，例如 Secure Video、Trusted UI 等。

所以如果你们想支持通用：

```text
Linux Memory → OP-TEE Private Memory
```

还需要扩展：

- Use Case 定义。
- Linux Driver ABI。
- 授权协议。
- RDSM State Machine。
- 错误返回路径。
- 所有权恢复逻辑。

不能直接认为打开 `CFG_CORE_DYN_PROTMEM` 就实现了通用动态 Domain Memory Transfer。

## 21.4 Reclaim 路径值得重点检查

当前 OP-TEE 已经提供：

```c
protmem_clear_range()
```

其内部会对受保护内存进行临时映射、清零以及 Cache 维护，然后解除映射。

这是一个非常适合复用的设计。

但是当前 `protmem_free_helper()` 在恢复内存时调用：

```c
restore_mem(mobj_protmem);
```

其返回值在该路径中没有得到完整的错误传播。

当底层只是一个简单的平台实现时，这个问题可能不明显。

如果底层换成可能因为远程 Hart 超时、DMA 撤销失败等原因而失败的 RDSM 操作，就必须重新设计恢复失败后的状态。

至少需要保证：

- 恢复失败时不会直接释放唯一的追踪记录。
- 不会向 Linux 虚假报告 Reclaim 成功。
- 不会允许同一页进入新的不兼容授权。
- 支持隔离、重试或者平台恢复。

这属于具体需要修改的上游代码路径。

## 21.5 Cache Maintenance 的另一个现实问题

当前：

[cache_helpers_rv.S](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/cache_helpers_rv.S)

如果启用了：

```makefile
CFG_RISCV_ISA_ZICBOM=y
```

可以使用对应的 Cache Block Management 指令。

如果没有 Zicbom，当前某些 Cache Maintenance Fallback 只是执行普通：

```asm
fence
```

该回退方式依赖平台具备相应缓存一致性条件。

所以对于你们独立 RSS、非一致性 DMA Device、外部加速器等场景，必须确认：

- CPU 与设备是否处于同一 Coherency Domain。
- `cbo.clean`、`cbo.flush` 等是否可用。
- M-mode 是否允许 S-mode 执行相关 CBO。
- 是否需要平台专用的 Cache Maintenance。
- 是否需要清理 Outer Cache 或 System Level Cache。
- 是否存在尚未完成的 DMA Transaction。

`MFENCE.PA` 本身无法完成这些数据缓存和设备侧的全部工作。

---

# 二十二、OP-TEE 与 RDSM 之间到底需要哪些新增接口

这是适配设计中必须提前确定的 ABI Contract。

SMMPT 规范定义的是硬件机制。

它没有直接规定 OP-TEE 必须使用哪套共享内存业务接口。

因此下面列出的是建议设计的 RDSM Service ABI，不能当作已经标准化的 SBI Extension。

## 22.1 建议接口集合

| 接口 | 调用者 | 功能 | 优先级 |
|---|---|---|---|
| `RDSM_GET_VERSION` | OP-TEE/Linux | ABI 版本 | P0 |
| `RDSM_GET_CAPS` | OP-TEE/Linux | 能力协商 | P0 |
| `RDSM_GET_DOMAIN_INFO` | OP-TEE | 获取自身逻辑 Domain 信息 | P0 |
| `RDSM_BOOT_COMPLETE` | OP-TEE | 启动完成并收紧策略 | 可选 |
| `RDSM_SHARE_CREATE` | Owner | 创建跨 Domain 授权 | P1 |
| `RDSM_SHARE_ACCEPT` | Receiver | 接受并持有授权 | P1 |
| `RDSM_SHARE_RELEASE` | Receiver | 结束使用授权 | P1 |
| `RDSM_SHARE_RECLAIM` | Owner | 回收授权 | P1 |
| `RDSM_SHARE_QUERY` | 授权相关方 | 查询授权状态 | 可选 |
| `RDSM_MEM_LEND` | Owner | 独占借出内存 | P2 |
| `RDSM_MEM_RETURN` | Receiver | 归还独占内存 | P2 |
| `RDSM_GET_FAULT_INFO` | 授权诊断组件 | 获取故障信息 | Debug |
| `RDSM_GET_STATS` | 授权诊断组件 | 性能统计 | Debug |

其中最重要的是以下四个：

```text
CREATE
ACCEPT
RELEASE
RECLAIM
```

## 22.2 为什么需要双边协议

假设 OP-TEE 接收到 Linux 提供的物理地址：

```text
PA = 0x85000000
```

如果 RDSM 允许 OP-TEE 直接执行：

```c
rdsm_map_any_physical_page(pa);
```

那么双向隔离的目标就被削弱了。

更合适的流程是：

```mermaid
sequenceDiagram
    participant L as Linux Owner
    participant R as RDSM
    participant O as OP-TEE Receiver

    L->>R: SHARE_CREATE
    R->>R: 验证 Owner、页面和权限
    R-->>L: Grant Handle
    L->>O: REGISTER_SHM 与授权标识
    O->>R: SHARE_ACCEPT
    R->>R: 建立或确认 MPT 权限
    R-->>O: Grant Active
    O->>O: 创建并使用 mobj
    O->>R: SHARE_RELEASE
    R->>R: 撤销最后的有效权限
    R-->>O: Release Complete
    L->>R: SHARE_RECLAIM
    R-->>L: 页面可安全复用
```

需要特别说明，Grant Handle 如何通过现有 OP-TEE ABI 传递，也需要实际设计。

可采用：

- 扩展 OP-TEE Message ABI。
- 增加协商后的新消息类型。
- RDSM 建立经过认证的注册关系，通过既有对象标识查找。
- 使用固定共享控制区传递 Grant Descriptor。

不要直接覆盖现有 `shm_ref`，除非同时完成 Linux 和 OP-TEE 两侧的兼容性设计。

## 22.3 建议 OP-TEE 内部封装

```c
struct mem_grant;

TEE_Result mem_grant_acquire(
        uint64_t handle,
        const paddr_t *pages,
        size_t num_pages,
        uint32_t access,
        struct mem_grant **grant);

struct mem_grant *mem_grant_get(
        struct mem_grant *grant);

TEE_Result mem_grant_put(
        struct mem_grant *grant);

bool mem_grant_is_active(
        const struct mem_grant *grant);
```

RDSM Backend 再单独实现：

```c
struct mem_grant_ops {
    TEE_Result (*acquire)(...);

    TEE_Result (*release)(...);

    TEE_Result (*query)(...);

    TEE_Result (*lend)(...);

    TEE_Result (*return_mem)(...);
};
```

从后续 OP-TEE upstream 的角度，我更推荐这种抽象。

这样 RISC-V SMMPT、其他平台的动态内存保护机制，将来都可以复用相同的 MOBJ 生命周期设计。

---

# 二十三、最终到底需要修改哪些源文件

如果现在要直接创建开发任务，我建议按照下面这张表执行。

## 23.1 OP-TEE OS

| 源文件 | 具体工作 | 类型 |
|---|---|---|
| `core/arch/riscv/plat-xxx/conf.mk` | 增加 RDSM 配置、SHM 策略、Hart 配置 | 修改 |
| `core/arch/riscv/plat-xxx/platform_config.h` | 规范物理地址布局 | 修改 |
| `core/arch/riscv/plat-xxx/main.c` | MMIO、DDR、设备注册 | 修改 |
| `core/arch/riscv/kernel/rdsm.c` | RDSM ABI 封装 | 新增 |
| `core/arch/riscv/include/kernel/rdsm.h` | 接口、能力、错误码 | 新增 |
| `core/arch/riscv/kernel/sub.mk` | 编译集成 | 修改 |
| `core/arch/riscv/kernel/entry.S` | 核对 Monitor 启动与返回约定 | 审核 |
| `core/arch/riscv/kernel/boot.c` | RDSM 初始化、内存策略、Hart 初始化 | 修改 |
| `core/kernel/boot.c` | Non-secure Memory Discovery 策略 | 审核/修改 |
| `core/arch/riscv/tee/entry_fast.c` | 共享内存能力协商 | 修改 |
| `core/arch/riscv/kernel/thread_optee_abi.c` | Argument、Dynamic SHM、RPC 授权 | 重点修改 |
| `core/arch/riscv/kernel/thread_optee_abi_rv.S` | Domain Return ABI | 审核 |
| `core/arch/riscv/kernel/thread_arch.c` | Suspend/Resume 时的授权保持 | 审核/修改 |
| `core/arch/riscv/kernel/thread_rv.S` | Foreign Interrupt 返回 | 审核 |
| `core/kernel/msg_param.c` | Page List 临时授权 | 重点修改 |
| `core/tee/entry_std.c` | Register、Unregister、TMEM、RMEM | 重点修改 |
| `core/mm/mobj_dyn_shm.c` | Grant 引用与生命周期 | **核心修改** |
| `core/mm/mobj.c` | Protected Memory Backend | 按需修改 |
| `core/include/mm/mobj.h` | Grant 抽象接口 | 修改 |
| `core/mm/mem_grant.c` | 通用授权生命周期 | 建议新增 |
| `core/include/mm/mem_grant.h` | 通用 Grant 定义 | 建议新增 |
| `core/mm/core_mmu.c` | 映射约束、内存分类 | 审核/修改 |
| `core/arch/riscv/mm/core_mmu_arch.c` | Remote Fence、Fault 分类 | 重点审核 |
| `core/mm/vm.c` | User Mapping 与 Grant 生命周期 | 审核 |
| `core/mm/fobj.c` | Secure Pool、执行权限策略 | 审核 |
| `core/mm/phys_mem.c` | 物理内存分配归属 | 审核 |
| `core/kernel/ldelf_syscalls.c` | TA Code 权限上限 | 按需修改 |
| `core/arch/riscv/kernel/abort.c` | 访问异常与诊断 | 修改 |
| `core/arch/riscv/kernel/sbi_mpxy.c` | MPXY 内存授权 | 审核 |
| `core/arch/riscv/kernel/cache_helpers_rv.S` | 平台 Cache 一致性 | 审核/修改 |

这里的“审核”很重要。

完整支持 SMMPT 不意味着上表的每个文件都必须产生 Patch。如果某个模块的原有实现已经满足新的隔离不变量，保留原实现通常更好。

## 23.2 OpenSBI / RDSM

| 文件或组件 | 工作 |
|---|---|
| `sbi_domain_context.c` | Domain Switch 与保护上下文一致性 |
| `sbi_hart_protection.c` | 选择与集成 SMMPT Backend |
| `sbi_hart_smmpt.c` | 建议新增 MPT Backend |
| `sbi_domain.c` | Domain Memory Policy |
| `sbi_hsm.c` | Hart 启停、恢复、Domain 分配 |
| `sbi_ipi.c` | 远程同步目标与通知 |
| `sbi_tlb.c` | 审核 Domain-aware RFENCE |
| `sbi_mpxy.c` | Domain SHMEM 校验 |
| TEE Dispatcher | Linux 与 OP-TEE ABI 转换 |
| MPT Manager | MPTE 创建、更新、拆分、权限 |
| Grant Manager | Share、Lend、Reclaim |
| Fault Manager | MPT Fault 诊断与处理 |
| Device Protection | DMA、IOMMU、IOPMP 等 |

## 23.3 Linux

Linux 同样必须参与严格的动态授权协议。

主要需要关注：

```text
drivers/tee/tee_shm.c
drivers/tee/optee/core.c
drivers/tee/optee/call.c
drivers/tee/optee/rpc.c
drivers/tee/optee/supp.c
```

以及你们平台实际采用的 RISC-V TEE Transport Driver。

开发任务包括：

- Argument Page 来源。
- Page List Page 来源。
- 用户页 Pinning。
- 非对齐用户缓冲区处理。
- RDSM Grant 创建。
- 注册失败回滚。
- RPC Buffer 授权。
- UNREGISTER 与 Reclaim。
- 进程异常退出后的资源回收。
- 设备 DMA 引用回收。

这里不能直接假设 Arm 的 `smc_abi.c` 已经能够提供完整的 RISC-V SBI Monitor 通信支持，需要以你们当前实际 Linux Driver 分支为准。

---

# 二十四、针对你们项目的实际开发顺序

考虑到你们目前是 RISC-V Server SoC、16 Hart、预硅仿真资源有限，而且后面还要做流片后的完整验证，我建议按以下七个阶段推进。

## Phase 1：单 Hart 静态内存隔离

配置：

```makefile
CFG_TEE_CORE_NB_CORE = 1
CFG_NUM_THREADS = 1

CFG_CORE_RESERVED_SHM = y
CFG_CORE_DYN_SHM = n
```

目标：

- MPT 生效。
- Linux 无法访问 OP-TEE Private RAM。
- OP-TEE 能够完成初始化。
- UART 正常。
- MMU 开启正常。
- MPT Fault 能够正确诊断。

这个阶段不引入 Dynamic Grant。

## Phase 2：基本 Domain Switch

目标：

- OP-TEE Entry Done。
- Fast Call。
- Standard Call。
- GET_SHM_CONFIG。
- PTA Invoke。
- 多次往返 Domain Switch。
- Supervisor CSR 恢复正确。

## Phase 3：User TA 与 RPC

目标：

- `tee-supplicant` 正常。
- REE FS TA 加载。
- ldelf 正常。
- TA 可执行权限正确。
- RPC Argument 和 Payload 正常。
- Shared Memory Input/Output 正常。

## Phase 4：16 Hart SMP

目标：

- Secondary Context 初始化。
- 多 Hart 并行调用。
- Trusted Thread Suspend。
- 跨 Hart Resume。
- Foreign Interrupt。
- Remote TLB Invalidation。
- Hart 热启动。

## Phase 5：Dynamic SHM

目标：

- Argument Page Grant。
- Page List Grant。
- Payload Grant。
- MOBJ Grant 生命周期。
- 多页非连续缓冲区。
- 多个注册对象共享相同 PA。
- UNREGISTER 与 Reclaim。
- 授权失败回滚。

## Phase 6：动态权限撤销与一致性

目标：

- MPT Cache Shootdown。
- 跨 Domain 历史 TLB。
- Generation 同步。
- In-flight Access 处理。
- Grant Revocation。
- Hart Offline/Resume。
- 并发 Register/Unregister。

## Phase 7：产品级安全增强

目标：

- Protected Memory。
- DMA Isolation。
- RSS 共享内存。
- Device Ownership。
- Cache Maintenance。
- Suspend/Resume。
- Reset。
- Performance Optimization。

其中 Phase 1～4 可以在没有通用动态授权框架的情况下完成，只要固定共享内存和 Domain Switch ABI 能满足相应场景。

---

# 二十五、完整验收需要哪些测试用例

仅仅运行 `xtest` 全部通过，无法证明 SMMPT 隔离正确。

因为 `xtest` 主要验证 OP-TEE 的功能行为，而你还需要验证硬件隔离以及权限变化。

我建议新增一套平台专用测试。

| ID | 测试内容 | 期望结果 |
|---|---|---|
| 001 | Linux 读取 TEE Core 私有测试页 | Access Fault |
| 002 | Linux 写入 TEE 私有测试页 | Access Fault |
| 003 | Linux 访问 TA RAM | 拒绝 |
| 004 | Linux 访问 MPT Tables | 拒绝 |
| 005 | OP-TEE 访问 MPT Tables | 拒绝 |
| 006 | OP-TEE 访问未授权 Linux 测试页 | 严格模式下拒绝 |
| 007 | OP-TEE 访问自己的 Page Table | 成功 |
| 008 | OP-TEE 执行 TA Code | 成功 |
| 009 | 从 SHM 执行指令 | 拒绝 |
| 010 | Static SHM Invoke | 成功 |
| 011 | Dynamic SHM 单页注册 | 成功 |
| 012 | Dynamic SHM 非连续多页 | 成功 |
| 013 | 512 个 Payload Pages | 正确跨 Page List |
| 014 | 1024 个 Payload Pages | 正确处理三张 Page List |
| 015 | 非页对齐缓冲区 | 范围及隔离正确 |
| 016 | 非法 Page List 地址 | 拒绝，不误授权 |
| 017 | 重复 UNREGISTER | 返回错误 |
| 018 | 已失效 Grant 再次使用 | 拒绝 |
| 019 | 同一 PA 被多个 mobj 使用 | 引用关系正确 |
| 020 | Invoke 期间 UNREGISTER | 不发生提前回收 |
| 021 | RPC Suspend 期间撤权请求 | 正确等待或拒绝 |
| 022 | Hart 0 Suspend，Hart 7 Resume | 正常 |
| 023 | 16 Hart 并发调用 | 无授权泄漏 |
| 024 | MPT Revoke 后重新访问 | 拒绝 |
| 025 | Hart 离开 Domain 后发生撤权 | 重新进入前完成同步 |
| 026 | Hart Offline 后发生撤权 | Warmboot 后旧权限不可用 |
| 027 | Remote Fence 失败 | 页面不能提前复用 |
| 028 | TA Panic | Grant 和 mobj 正确释放 |
| 029 | Linux CA 异常退出 | 无永久资源泄漏 |
| 030 | Protected Memory Reclaim | 数据清理和权限恢复正确 |
| 031 | 非一致性 DMA 场景 | 缓存维护正确 |
| 032 | RSS/MPXY 通信 | 无意外 Linux RAM 暴露 |
| 033 | Domain 重复切换压力测试 | 无 CSR、TLB 或权限串扰 |
| 034 | Suspend/Resume | Domain Policy 正确恢复 |
| 035 | 系统 Reset | 安全策略重新建立 |

负向测试应当在隔离验证环境中使用专门保留的测试页面，并由可信测试 Monitor 记账和恢复，避免影响真实固件数据。

---

# 二十六、最终需要建立的安全不变量

如果将这整个项目浓缩成一份 Design Review Checklist，我认为至少需要以下十条安全不变量。

### Invariant 1

任何 Linux Domain 的 CPU 访问都不能读取或修改未经授权的 OP-TEE Private RAM。

### Invariant 2

任何 Supervisor Domain 都不能自行修改 RDSM 管理的 MPT。

### Invariant 3

任何动态共享的物理页，在 OP-TEE 第一次实际访问之前，都必须具有覆盖该访问的有效授权。

### Invariant 4

任何已经发布、可能被使用的共享 mobj，都必须持有有效的物理访问授权，或者由预建立的静态策略覆盖。

### Invariant 5

物理页面仍被 Trusted Thread、RPC、User Mapping 或其他有效授权使用期间，不允许不受协调地回收。

### Invariant 6

跨 Domain 撤权完成之后，任何可能再次运行相关 Domain 的 Hart 都不能使用过期的权限状态。

### Invariant 7

Trusted Thread 可以跨 Hart 恢复，内存授权的正确性不依赖其最初执行的 Hart。

### Invariant 8

物理内存从一个信任边界转交到另一个信任边界之前，必须完成所需的访问撤销、数据清理及一致性操作。

### Invariant 9

所有 DMA Master 的访问权限必须与相应 Domain 的安全策略一致。

### Invariant 10

任何授权、撤权或同步失败，都不能被当作成功处理并允许存在风险的物理页重新进入分配池。

---

# 二十七、我的最终建议

经过这次对实际源码的分析，我会将你们这个项目的开发工作归纳为三个主要工程。

| 工程 | 核心内容 | 主要负责人 |
|---|---|---|
| Engineering A | SMMPT Hardware Enablement、Domain Context、MPT Manager、Shootdown | OpenSBI/RDSM |
| Engineering B | Shared Memory Grant、MOBJ、RPC、Trusted Thread 生命周期 | OP-TEE |
| Engineering C | Shared Buffer Allocation、Pinning、Grant、Reclaim、Driver ABI | Linux |

如果只关注你个人负责的 OP-TEE 部分，我最建议你优先深入以下六个文件。

| 阅读顺序 | 文件 |
|---|---|
| 1 | [thread_optee_abi.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/kernel/thread_optee_abi.c) |
| 2 | [entry_std.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/tee/entry_std.c) |
| 3 | [msg_param.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/kernel/msg_param.c) |
| 4 | [mobj_dyn_shm.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/mobj_dyn_shm.c) |
| 5 | [vm.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/mm/vm.c) |
| 6 | [core_mmu_arch.c](https://github.com/OP-TEE/optee_os/blob/b124438b52056f3e7af5dcf3e5e835e20d07765b/core/arch/riscv/mm/core_mmu_arch.c) |

尤其是第四个文件 `mobj_dyn_shm.c`。

以前我们研究 OP-TEE 的 Memory Management 时，最自然的关注点是：

```text
fobj → mobj → vm_region → PTE → TLB
```

现在引入 SMMPT，需要补充一条与它并行的物理内存权限管理路径。

```mermaid
flowchart TD
    PA["Physical Memory Page"]

    subgraph VM["OP-TEE 地址空间管理"]
        F["fobj / SHM Pages"]
        M["mobj"]
        V["vm_region"]
        P["Sv39 / Sv48 PTE"]
        T["TLB"]
        F --> M --> V --> P --> T
    end

    subgraph PM["跨 Domain 权限管理"]
        O["Memory Ownership"]
        G["Memory Grant"]
        E["MPT Entry"]
        C["MPT Cache"]
        O --> G --> E --> C
    end

    PA --> F
    PA --> O
    M <-->|"授权引用与生命周期"| G
    T --> A["最终物理访问"]
    C --> A
```

**我认为，真正完整地支持 SMMPT，最核心的软件改造就是让 OP-TEE 的 Memory Object 生命周期与 RDSM 的 Physical Memory Authorization 生命周期建立严格、可验证的关联。**

至于普通的 TA 页表管理、ELF 加载、系统调用、Trusted Thread 调度，大部分都可以在保留原有架构的情况下完成适配。

这也是为什么我建议你下一步重点研究一条非常具体的完整路径：

`TEEC_RegisterSharedMemory()` → Linux Page Pinning → RDSM Grant → `register_shm()` → `msg_param_extract_pages()` → `mobj_reg_shm_alloc()` → `vm_map_param()` → TA Invoke → RPC Suspend/Resume → `mobj_reg_shm_release_by_cookie()` → RDSM Revoke → 物理页回收。

将这条路径做到逐函数、逐数据结构、逐锁、逐引用计数、逐 Hart 状态变化的程度，基本上就能够形成你们平台上 OP-TEE 支持严格动态 SMMPT 隔离的核心实现方案。
