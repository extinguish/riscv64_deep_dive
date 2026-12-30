我觉得我们现在确实应该换一个角度来理解 CoVE 了。

之前我们已经分别深入讨论过 Smmpt、RDSM、Supervisor Domain、MPT、OpenSBI、RISC-V H Extension、Memory Parcel 等技术，但是这些组件单独拿出来理解，和真正理解如何构建一套完整的 CoVE 系统，还是有一定距离的。

尤其是从系统软件工程师的角度，我们最终需要回答一个非常实际的问题。

**假设现在公司已经完成了一颗 RISC-V 服务器芯片的 RTL 设计，领导要求我们负责实现这颗芯片的 Confidential Computing 解决方案，支持在 Linux KVM 上运行 Confidential VM，那么我们究竟需要开发哪些软件，修改哪些已有工程，又需要硬件提供哪些能力？**

这一次，我们就把自己放在这个项目的 System Architect 的位置上，先进行一次完整的工程拆分。

---

# 一、首先确定我们要实现哪一种 CoVE

这里有一个非常容易引起混淆的地方。

CoVE（Confidential VM Extension）主要定义机密虚拟机的安全模型、参考架构和软件接口，允许底层采用不同的实现方式。

目前讨论的架构主要有三种 Deployment Model。[GitHub](https://github.com/riscv-non-isa/riscv-ap-tee?utm_source=chatgpt.com)

| 对比项 | Deployment Model 1 | Deployment Model 2 | Deployment Model 3 |
|---|---|---|---|
| TSM 运行位置 | HS-mode | HS-mode | M-mode |
| Host Linux 运行位置 | HS-mode | VS-mode | HS-mode |
| RDSM | M-mode | 由其他隔离架构承接相关职责 | M-mode，与 TSM 共处 |
| Host 运行原生 Hypervisor | 支持 | 需要嵌套虚拟化等机制 | 支持 |
| 典型隔离机制 | Smmpt + H Extension | G-stage 等机制 | PMP 等机制 |
| 参考实现 | XuanTie CoVE DP-1 | Salus | IBM ACE-RISCV |
| 典型定位 | 通用服务器、云计算 | 分层 Hypervisor | 高可信、形式化验证场景 |

结合你目前的工作背景：

- RISC-V Server SoC
- 16 个 Hart
- OpenSBI
- Smmpt
- RSS / eHSM
- Linux
- OP-TEE
- UEFI
- Confidential Computing

**我建议我们后续整个 CoVE 系列都以 Deployment Model 1（简称 DP-1）为主要研究对象。**

这也是最适合把我们之前学习过的 Smmpt、RDSM 和 RISC-V 虚拟化体系串联起来的架构。

另外，后续讨论需要注意规范版本。当前公开的 CoVE 正式 Release 页面列出的最新版本为 v0.7，规范主分支仍有演进，我们会区分规范版本、参考实现和实际工程设计。[GitHub](https://github.com/riscv-non-isa/riscv-ap-tee/releases?utm_source=chatgpt.com)

---

# 二、完整的 CoVE 系统架构

我们先看一下最终希望实现的系统。

![](img/cove_impl_overview.png)

这里有五个非常重要的角色。

| 组件 | 核心职责 |
|---|---|
| Hardware | 提供不可绕过的硬件隔离能力 |
| RDSM | 管理不同 Supervisor Domain 之间的隔离 |
| TSM | 管理 Confidential VM 的创建、隔离和运行 |
| Linux KVM | 管理系统资源和虚拟机调度 |
| Guest Linux | 在机密虚拟化环境中运行并使用相关安全服务 |

另外还有一个独立的信任根体系，负责建立整个系统的可信性。

这里最值得注意的是：

**Linux KVM 和 TSM 都运行在 HS-mode，二者拥有相同的 CPU 特权等级，却处于不同的安全域。**

这正是我们之前花费大量篇幅讨论 Smmpt 和 RDSM 的重要原因。

---

# 三、完整支持 CoVE 究竟需要开发哪些组件

如果让我负责这个项目，我会将整个项目拆分成 **12 个主要子系统**。

这里按照工程职责进行划分，并不意味着一定要建立 12 个独立的 Git 仓库。

## 3.1 总体组件清单

| 编号 | 子系统 | 主要开发内容 | 优先级 |
|---|---|---|---|
| 01 | Hardware Architecture | H Extension、Smmpt、物理内存隔离 | P0 |
| 02 | Trusted Boot | RSS、Secure Boot、Measured Boot、TSM 加载 | P0 |
| 03 | RDSM | Supervisor Domain 管理与切换 | P0 |
| 04 | TSM | Confidential VM 安全管理器 | P0 |
| 05 | CoVE SBI ABI | COVH、COVG、COVI、SUPD 等接口 | P0 |
| 06 | Confidential Memory Management | 页面转换、所有权、映射、回收 | P0 |
| 07 | Linux KVM Host | Confidential VM 的内核支持 | P0 |
| 08 | Userspace VMM | QEMU、kvmtool 等管理工具 | P0 |
| 09 | Confidential Guest | Guest Linux、共享内存、VirtIO 适配 | P0 |
| 10 | Interrupt & SMP | AIA、IMSIC、IPI、多核同步 | P1 |
| 11 | Attestation | 度量、证明、证书和远程验证 | P1 |
| 12 | Confidential I/O | IOMMU、IO-MPT、CoVE-IO、可信设备 | P2 |

这里的优先级按照原型开发顺序划分：

- **P0** —— 跑通第一台具有基本隔离能力的 Linux TVM。
- **P1** —— 实现可验证的、多核机密计算基础系统。
- **P2** —— 支持高级可信设备直通等扩展能力。

其中，基本中断处理、启动度量和 DMA 隔离必须从第一阶段就考虑，不能因为对应的完整子系统安排在后面，就在前期留下安全缺口。

下面我们逐个来看这些组件究竟需要做什么。

---

# 四、Component 01 — Hardware Architecture

这是整个 CoVE 的硬件基础，也是软件团队需要尽早与 CPU、SoC 架构团队对齐的部分。

## 4.1 硬件能力清单

| 硬件模块 | 需要提供的能力 | 用途 |
|---|---|---|
| RISC-V H Extension | HS/VS/VU、虚拟化 CSR | 运行虚拟机 |
| G-stage Translation | Sv39x4、Sv48x4 等 | GPA 到 SPA 的转换与保护 |
| Smmpt | Memory Protection Table | Supervisor Domain 物理内存隔离 |
| PMP / Smepmp | 物理地址权限控制 | 保护 M-mode 固件等资源 |
| AIA | 高级中断架构 | 中断管理与虚拟化 |
| IMSIC | Interrupt File | 虚拟中断投递 |
| IOMMU | DMA 地址转换与访问控制 | 防止设备绕过 CPU 隔离 |
| IO-MPT 或等效机制 | 设备侧域访问控制 | DMA 域隔离 |
| Memory Encryption | 内存加密，可选的完整性保护 | 应对特定物理攻击威胁 |
| Debug / Trace Control | 调试权限隔离 | 避免调试接口泄露机密状态 |
| Hardware RoT | 安全启动、密钥及度量支持 | 建立可信根 |

并非所有 CoVE 实现都强制要求表中每一种具体硬件扩展。这里列的是面向 DP-1 服务器方案需要评估的能力集合。[riscv.org](https://riscv.org/wp-content/uploads/2025/10/RISC-V-Implementing-Application-Processor-TEEs-REV-1.pdf?utm_source=chatgpt.com#page=5)

## 4.2 特别注意两套内存隔离机制

这一点非常重要。

![](img/cove_addr_translation.png)

这里是逻辑上的访问检查关系，硬件内部可以并行或缓存相关检查结果。

| 隔离机制 | 管理者 | 解决的问题 |
|---|---|---|
| VS-stage | Guest Linux | Guest 进程之间的地址空间隔离 |
| G-stage | TSM | 不同 TVM 之间的内存隔离 |
| MPT | RDSM | Host Domain 与 Confidential Domain 之间的隔离 |

因此：

- 只有 H Extension，无法阻止恶意 Host 直接访问 TVM 的物理内存。
- 只有 Smmpt，无法自动完成同一个 Confidential Domain 内部多个 TVM 的隔离。
- 二者配合，再加上可信软件管理，才能形成我们希望实现的保护体系。

这也是 TSM 和 RDSM 需要同时存在的重要原因。

---

# 五、Component 02 — Trusted Boot

结合你们公司的架构，这部分应该和 RSS 团队密切相关。

一个可能的启动设计如下。

![](img/cove_trusted_boot.png)

这是一种建议的静态初始化方案，具体启动次序允许根据平台设计调整。

需要完成的工作包括：

- OpenSBI 镜像认证与度量。
- RDSM 镜像及配置保护。
- TSM 镜像认证、加载、度量。
- MPT 初始配置。
- Confidential Domain 内存预留。
- 每个 Hart 的安全初始化。
- 平台证明密钥管理。
- 启动度量结果的可信保存。
- Debug、Trace 等安全策略初始化。

这里有一个很重要的工程决策。

**TSM 到底由谁加载？**

可以设计成：

1. RSS 在启动阶段加载 TSM。
2. OpenSBI 在启动阶段加载 TSM。
3. Host 在运行阶段提供 TSM 镜像，由可信固件完成认证和安全安装。

三种方式对应不同的固件更新策略、信任链和生命周期管理。

对于我们第一版原型，我建议采用静态加载方式。

---

# 六、Component 03 — RDSM

这一部分你已经比较熟悉了。

RDSM 是 Root Domain Security Manager，在我们选择的架构中运行于 M-mode，可以基于 OpenSBI 扩展实现。

## 6.1 RDSM 内部需要实现的模块

| 模块 | 主要功能 |
|---|---|
| Domain Manager | 创建、初始化和管理 Supervisor Domain |
| Hart Context Manager | 保存每个 Hart 的 Domain 上下文 |
| Domain Switch | Host 与 Confidential Domain 之间切换 |
| MPT Manager | 创建、更新、查询 MPT |
| Memory Ownership | 管理物理页面的域归属 |
| SBI Dispatcher | 接收和转发相关 SBI 请求 |
| Trap Handler | 管理跨域异常与中断 |
| TLB Synchronization | 跨 Hart 权限更新和失效同步 |
| Device Isolation | 管理设备资源的域归属及访问权限 |
| Security Policy | 检查资源转换与 Domain 操作是否合法 |

假设我们自己基于 OpenSBI 开发，可以考虑这样的工程结构。

```text
opensbi/
└── lib/sbi/
    ├── sbi_domain.c
    ├── sbi_domain_context.c
    ├── sbi_trap.c
    ├── sbi_ecall.c
    │
    └── rdsm/
        ├── rdsm_init.c
        ├── rdsm_domain.c
        ├── rdsm_context.c
        ├── rdsm_switch.S
        ├── rdsm_mpt.c
        ├── rdsm_memory.c
        ├── rdsm_ecall.c
        ├── rdsm_trap.c
        ├── rdsm_irq.c
        └── rdsm_fence.c
```

其中 `rdsm/` 是建议新增的工程结构，并非 OpenSBI 主线已经存在的完整实现。

## 6.2 RDSM 需要解决的核心问题

假设当前 Hart 3 正在运行 Host Linux。

现在 KVM 希望运行一个 TVM。

RDSM 需要完成：

![](img/cove_rdsm_impl.png)

这部分与 Arm TF-A 中的 World Switch 有一定相似性，但是要考虑更多虚拟化状态和动态资源管理问题。

需要强调，RDSM 主要管理的是 **Supervisor Domain**。

那么具体某个 TVM 的 vCPU 怎么创建？G-stage Page Table 怎么建立？Guest Exception 怎么处理？

这些职责主要由下一个组件承担。

---

# 七、Component 04 — TSM

**我认为这是我们后续最应该投入精力研究的组件，也是之前讨论相对不足的部分。**

TSM，全称 TEE Security Manager。

如果已经熟悉 Arm CCA，可以暂时把它类比为 RMM（Realm Management Monitor）。

| Arm CCA | RISC-V CoVE DP-1 |
|---|---|
| TF-A EL3 Monitor | RDSM |
| RMM | TSM |
| Realm | TVM |
| REC | TVM vCPU Context |
| RTT | TVM G-stage Page Table |
| GPT / GPC | MPT 及相关访问检查 |
| RMI | COVH |
| RSI | COVG |

这些是功能上的近似对应关系。

## 7.1 TSM 自身就是一个小型可信 Hypervisor

它需要具备相当完整的虚拟化管理能力。

![](img/cove_tsm_impl.png)

## 7.2 TSM 需要实现的内部组件

| 编号 | 模块 | 主要职责 |
|---|---|---|
| 01 | Bootstrap | TSM 自身启动、栈、BSS、页表初始化 |
| 02 | Per-Hart Management | Hart 私有数据及运行状态 |
| 03 | TVM Manager | TVM 创建、初始化、销毁 |
| 04 | vCPU Manager | 虚拟 CPU 创建与运行 |
| 05 | Physical Page Manager | Confidential Page 管理 |
| 06 | G-stage Page Table | TVM 二阶段页表管理 |
| 07 | Address Space Manager | Guest GPA 空间管理 |
| 08 | World Switch | TSM 与 TVM 上下文切换 |
| 09 | Trap Handler | TVM Exception、Interrupt、ECALL |
| 10 | SBI Handler | COVH、COVG 等接口处理 |
| 11 | Shared Memory Manager | TVM 与 Host 共享内存 |
| 12 | MMIO Emulation Support | 安全地向 Host 转交设备模拟请求 |
| 13 | Virtual Interrupt | 虚拟中断及 IMSIC 管理 |
| 14 | Measurement | TVM 创建过程中的度量 |
| 15 | Attestation | 生成 TVM 证明证据 |
| 16 | Synchronization | 多核锁、引用计数和 TLB 同步 |
| 17 | Teardown | 页表销毁、内存清理、资源回收 |

如果用 C 语言自己设计一个原型，可以考虑如下目录结构。

```text
tsm/
├── arch/riscv/
│   ├── entry.S
│   ├── trap_entry.S
│   ├── vcpu_switch.S
│   ├── csr.c
│   ├── mmu.c
│   └── fence.c
│
├── core/
│   ├── init.c
│   ├── hart.c
│   ├── tvm.c
│   ├── vcpu.c
│   ├── trap.c
│   └── exception.c
│
├── mm/
│   ├── page.c
│   ├── page_tracker.c
│   ├── gstage.c
│   ├── region.c
│   └── shared_memory.c
│
├── sbi/
│   ├── covh.c
│   ├── covg.c
│   ├── covi.c
│   └── rdsm.c
│
├── irq/
│   ├── aia.c
│   └── imsic.c
│
└── security/
    ├── measurement.c
    └── attestation.c
```

你可以发现，TSM 已经具备了一个小型 OS 的很多特征。

不过它一般不需要实现通用文件系统、网络协议栈、复杂的进程调度器等功能。

Host Linux 仍然承担大量资源管理和调度工作。

---

# 八、Component 05 — CoVE SBI ABI

有了 RDSM 和 TSM，接下来就需要解决它们与 Linux 之间如何交互的问题。

这部分是整个 CoVE 软件栈的接口核心。

当前 CoVE 规范主分支定义了以下几类 SBI 扩展。[GitHub](https://github.com/riscv-non-isa/riscv-ap-tee/blob/main/src/sbi_cove.adoc?utm_source=chatgpt.com)

| SBI Extension | 全称 | 主要用途 |
|---|---|---|
| SUPD | Supervisor Domains Enumeration | 枚举 Supervisor Domain |
| COVH | CoVE Host Extension | Host 管理 TVM |
| COVG | CoVE Guest Extension | TVM 调用可信服务 |
| COVI | CoVE Interrupt Extension | 管理机密虚拟机中断 |
| NACL | Nested Acceleration | 复用其共享内存机制交换受控退出状态 |

NACL 是已有的 SBI 扩展，CoVE 利用其共享内存布局。

## 8.1 COVH

这是 Host Linux KVM 最主要使用的接口。

例如：

```c
sbi_covh_get_tsm_info();

sbi_covh_convert_pages();

sbi_covh_global_fence();

sbi_covh_local_fence();

sbi_covh_create_tvm();

sbi_covh_add_tvm_page_table_pages();

sbi_covh_add_tvm_memory_region();

sbi_covh_add_tvm_measured_pages();

sbi_covh_create_tvm_vcpu();

sbi_covh_finalize_tvm();

sbi_covh_run_tvm_vcpu();

sbi_covh_destroy_tvm();

sbi_covh_reclaim_pages();
```

以上省略了具体参数。

仅仅从这些函数名称，我们就已经基本能够推断出一台 TVM 的完整生命周期。

## 8.2 COVG

Guest Linux 需要主动使用的接口。

例如：

```c
sbi_covg_share_memory_region();

sbi_covg_unshare_memory_region();

sbi_covg_add_mmio_region();

sbi_covg_get_attcaps();

sbi_covg_get_evidence();
```

用于处理共享内存、MMIO 和证明等操作。

## 8.3 COVI

主要解决以下问题：

- TVM 如何使用 IMSIC Guest Interrupt File。
- 如何建立安全的中断投递关系。
- TVM vCPU 迁移时如何迁移中断状态。
- 如何避免 Host 非法操作受保护的中断资源。

这里还有一个容易忽略的问题。

**CoVE 定义了 Host 和 Guest 可见的 ABI，但 RDSM 与 TSM 之间具体如何通信、如何执行内部 Domain Switch，仍然存在大量平台实现工作。**

所以即使已经阅读完 CoVE SBI 规范，也无法直接得到一个完整的 RDSM 和 TSM 实现。

---

# 九、Component 06 — Confidential Memory Management

这一部分虽然逻辑上属于 RDSM 和 TSM，但是我会把它作为独立子系统来设计。

因为它很可能是整个 CoVE 项目中最复杂、最容易出现安全问题的部分之一。

## 9.1 需要实现的内存管理功能

| 功能 | 主要责任方 |
|---|---|
| 普通物理页分配 | Host Linux |
| 普通页转换为 Confidential Page | RDSM + TSM |
| MPT 权限更新 | RDSM |
| 域级权限失效同步 | RDSM 与相关 Hart |
| Confidential Page 所有权跟踪 | TSM 与 RDSM 协同 |
| TVM GPA Region 管理 | TSM |
| G-stage Page Table 建立 | TSM |
| TVM 私有页面映射 | TSM |
| TVM Shared Page 映射 | TSM + KVM |
| Demand Paging | TSM + KVM |
| G-stage TLB 同步 | TSM |
| 页面清理与归还 | TSM + RDSM |

## 9.2 一张物理页的完整生命周期

![](img/physical_page_lifecycle.png)

后续加入 Shared Memory 后，状态机会更加复杂。

这里还有一个关键认识。

**一张页面属于 Confidential Domain，并不代表它已经属于某个 TVM。**

假设：

```text
Physical Page = 0x88000000
```

我们至少需要知道：

| 属性 | 示例 |
|---|---|
| 所属 Supervisor Domain | Confidential Domain |
| 所属 TVM | TVM 3 |
| 页面类型 | Guest Data |
| Guest Physical Address | 0x80400000 |
| 是否允许共享 | No |
| 是否正在转换 | No |
| 是否存在有效映射 | Yes |
| 是否存在未完成的失效操作 | No |

MPT 本身无法完整表达上述所有软件状态。

因此 TSM 还需要维护自己的 Page Tracker、Ownership Metadata 和状态机。

这也和我们之前讨论过的 Memory Parcel 有关联。不过 CoVE 的页面管理并不天然要求使用某一种特定的 Memory Parcel 协议。

---

# 十、Component 07 — Linux KVM Host

现在我们终于进入 Linux Kernel 了。

传统 KVM 已经实现了大量虚拟化功能，那么支持 CoVE 需要增加什么？

## 10.1 普通 VM 与 Confidential VM 的区别

| 功能 | 普通 KVM VM | CoVE TVM |
|---|---|---|
| VM 创建 | KVM | KVM 请求 TSM 创建 |
| vCPU 状态管理 | KVM | TSM |
| G-stage 页表管理 | KVM | TSM |
| Guest Memory 分配 | Linux | Linux 提供资源，可信组件转换和管理 |
| Guest 私有内存访问 | Host 可以访问 | Host 禁止直接访问 |
| Guest Entry | KVM 直接进入 | 通过 TSM 进入 |
| Guest Exit | KVM 直接处理 | TSM 优先处理并过滤 |
| vCPU 调度 | Linux Scheduler | Linux Scheduler |
| 设备模拟 | QEMU / KVM | QEMU / KVM 处理允许公开的请求 |

**CoVE 最重要的架构变化之一，就是把原来 KVM 中涉及 Guest 机密性的部分职责转移给 TSM。**

## 10.2 Linux 需要修改的主要位置

后续我们需要重点研究这些源码目录。

```text
linux/
├── arch/riscv/
│   ├── kvm/
│   │   ├── vm.c
│   │   ├── vcpu.c
│   │   ├── vcpu_switch.S
│   │   ├── vcpu_exit.c
│   │   ├── mmu.c
│   │   ├── aia.c
│   │   └── ...
│   │
│   ├── kernel/
│   │   └── sbi.c
│   │
│   └── include/asm/
│       ├── sbi.h
│       └── kvm_host.h
│
├── virt/kvm/
│   ├── kvm_main.c
│   └── guest_memfd.c
│
└── include/uapi/linux/
    └── kvm.h
```

具体文件和接口取决于采用的内核版本及 CoVE 补丁集。

主要工作涉及：

- CoVE Capability Probe。
- Confidential VM 类型支持。
- Confidential Memory Backend。
- COVH SBI Wrapper。
- TVM 创建和销毁。
- vCPU Run Loop。
- TVM Exit Handling。
- Private / Shared Memory 管理。
- KVM Userspace ABI。
- 异常退出及资源回滚。

例如，概念上的代码变化可能是：

```c
int kvm_arch_vcpu_run(struct kvm_vcpu *vcpu)
{
    if (is_confidential_vm(vcpu->kvm))
        return kvm_riscv_cove_vcpu_run(vcpu);

    return kvm_riscv_normal_vcpu_run(vcpu);
}
```

普通 VM 的运行路径：

```c
/* Conceptual implementation */

restore_guest_context();

write_csr(hgatp, guest_hgatp);

enter_guest();
```

Confidential VM 的运行路径：

```c
/* Conceptual implementation */

ret = sbi_covh_run_tvm_vcpu(tvm_id, vcpu_id);

handle_tvm_exit(ret);
```

这些是用于说明职责变化的伪代码。

真正恢复 Guest 的寄存器、设置 `hgatp`、执行 `sret` 的工作，就交给了 TSM。

---

# 十一、Component 08 — Userspace VMM

这部分通常涉及：

- QEMU
- kvmtool
- libvirt
- 云平台虚拟机管理组件

刚开始实现原型时，我更建议使用 **kvmtool**，因为它比完整的 QEMU VMM 更容易进行源码跟踪。

Userspace VMM 需要具备以下能力：

| 功能 | 说明 |
|---|---|
| Confidential VM 创建 | 请求 KVM 创建特定类型的 VM |
| Guest Memory 配置 | 配置私有内存与共享内存 |
| Guest Image Loading | 提供 Kernel、DTB、Initrd 等初始镜像 |
| vCPU 创建 | 创建相应的 KVM vCPU |
| TVM Finalization | 完成 TVM 初始化 |
| Device Emulation | 模拟允许的非可信设备 |
| VM Exit Handling | 处理 KVM 返回的用户态退出 |
| Lifecycle Management | 启动、停止、销毁 |

最终我们希望用户能够通过类似这样的命令启动 TVM：

```bash
./lkvm-static run \
    -c1 \
    -m 256 \
    --cove-vm \
    -k ./Image \
    -p "earlycon=sbi root=/dev/root swiotlb=2048"
```

这实际上已经是玄铁公开 DP-1 原型采用的启动方式之一。[XUANTIE-RV/cove-dp1-poc · GitHub](https://github.com/XUANTIE-RV/cove-dp1-poc?utm_source=chatgpt.com)

---

# 十二、Component 09 — Confidential Guest Linux

接下来考虑 Guest OS。

为什么 Guest Linux 也需要修改？

因为传统虚拟机的软件栈普遍假设 Host 能够访问 Guest Physical Memory，而机密虚拟机打破了这个假设。

最典型的例子就是 VirtIO。

## 12.1 普通 VM 的 VirtIO

![](img/normal_vm_virtio.png)

Guest 分配一块 Buffer，Host 中的设备模拟程序可以直接访问。

## 12.2 Confidential VM 的 VirtIO

![](img/cove_vm_virtio.png)

Host 只能访问经过授权的共享内存。

因此 Guest 侧通常需要适配：

- CoVE 环境探测。
- COVG SBI 调用。
- Private / Shared Memory 转换。
- SWIOTLB。
- VirtIO DMA API。
- MMIO Region 注册。
- 不可信设备输入检查。
- Attestation Driver。
- 机密计算环境下的启动和设备策略。

这和你之前研究的 OP-TEE Shared Memory 已经有很直接的联系。

不过 TVM 中涉及整个 Guest Linux 的内存管理和设备驱动体系，复杂度会高很多。

---

# 十三、Component 10 — Interrupt & SMP

对于你们这种 16 Hart 的服务器平台，这部分将会非常重要。

需要解决的问题包括：

| 问题 | 涉及组件 |
|---|---|
| Host 中断到达正在运行 TVM 的 Hart | RDSM、TSM |
| TVM Timer Interrupt | TSM、KVM、Sstc 等机制 |
| TVM Virtual External Interrupt | AIA、IMSIC、COVI |
| TVM vCPU 跨 Hart 迁移 | TSM、KVM |
| TVM 内部 IPI | TSM、虚拟 SBI |
| 多 Hart 同时运行同一 TVM | TSM |
| MPT 权限变更 | RDSM |
| G-stage Mapping 变更 | TSM |
| Remote TLB Shootdown | RDSM、TSM、Hart 协调机制 |

例如，假设：

| Hart | 当前运行状态 |
|---|---|
| Hart 0 | Host Linux |
| Hart 1 | TVM 1 / vCPU 0 |
| Hart 2 | TVM 1 / vCPU 1 |
| Hart 3 | TVM 2 / vCPU 0 |
| Hart 4 | TSM |
| Hart 5 | RDSM |
| Hart 6～15 | Host Linux |

此时 Host 希望回收一张属于 TVM 1 的物理页面。

那么我们需要考虑：

1. Hart 1 和 Hart 2 是否还在访问此页面？
2. 是否存在缓存的 G-stage Translation？
3. 是否存在缓存的 MPT 权限？
4. 是否存在设备仍持有 DMA Mapping？
5. 是否存在另一个正在执行的页面转换操作？
6. 哪个组件负责阻止新的访问？
7. 哪个组件负责确认所有失效操作已经完成？
8. 什么时候才允许 Host 重新访问？

这些问题将直接决定 CoVE 的安全性和可扩展性。

---

# 十四、Component 11 — Attestation

即使已经实现了前面所有组件，能够保证 Host 无法读取 TVM 内存，也还需要解决一个问题。

**远程用户如何确认自己的程序真的运行在可信的机密虚拟机里面？**

这就需要 Attestation。

![](img/cove_attestation.png)

实际协议可以采用不同的证据生成、证明密钥和验证架构。

需要实现的组件包括：

- Hardware Root of Trust。
- Platform Measurement。
- TSM Measurement。
- TVM Initial Measurement。
- Runtime Measurement。
- Attestation Key Management。
- Evidence Generation。
- Certificate Chain。
- Remote Verifier。
- Reference Values 和验证策略。

CoVE 的证明规范明确区分了 TVM 初始度量与运行时度量，TVM 完成 Finalization 后，其初始度量不应继续扩展。[GitHub](https://github.com/riscv-non-isa/riscv-ap-tee/blob/main/src/attestation.adoc?utm_source=chatgpt.com)

这部分与你目前接触的 RSS、HSM 有非常大的结合空间。

---

# 十五、Component 12 — Confidential I/O

这是面向服务器场景非常重要的高级能力。

假设在 TVM 中运行 AI 推理业务，希望直接使用：

- GPU
- NPU
- SmartNIC
- NVMe
- PCIe Accelerator

传统设备直通需要重新考虑安全性。

因此需要进一步研究 CoVE-IO。

涉及的技术包括：

| 技术 | 用途 |
|---|---|
| RISC-V IOMMU | DMA 地址转换与安全隔离 |
| IO-MPT | 设备访问的域级保护 |
| PCIe IDE | PCIe 链路数据保护 |
| SPDM | 设备身份认证与安全会话 |
| TDISP | 设备接口安全分配与管理 |
| Device Attestation | 验证设备可信性 |
| Secure Device Assignment | 将设备安全地分配给 TVM |
| Secure MSI | 安全中断投递 |

CoVE-IO 有独立的规范工作，基于 CoVE Host 和 Guest 接口进一步扩展可信设备支持。[GitHub](https://github.com/riscv-non-isa/riscv-ap-tee-io/blob/main/src/07-theory_operations.adoc?utm_source=chatgpt.com)

在第一版原型中，我们完全可以先使用 VirtIO 和共享内存，暂时只允许受控的非可信设备访问。

---

# 十六、将上述所有组件串联起来

现在假设我们已经实现了所有的基础组件。

用户在 Host Linux 中执行：

```bash
lkvm run --cove-vm -k Image -m 256 -c 1
```

系统中究竟会发生什么？

下面以分步创建 TVM 的方式为例。

![](img/tvm_create_procedure.png)

这是简化的职责交互图，省略了部分返回路径、同步调用和内部通信细节。

现在我们就可以把整个 CoVE 的实现浓缩成四条核心路径。

| 核心路径 | 主要组件 |
|---|---|
| Boot Path | RSS → OpenSBI → RDSM → TSM → Linux |
| Creation Path | VMM → KVM → RDSM → TSM |
| Execution Path | KVM → RDSM → TSM → TVM |
| Attestation Path | TVM → TSM → RoT → Verifier |

后续只要把这四条路径真正从源码层面走通，对 CoVE 的认识就会发生很大的变化。

---

# 十七、OP-TEE 在这个系统中处于什么位置？

这一点我想单独拿出来说，因为与你现在的工作直接相关。

**完整实现 CoVE DP-1 并不要求必须存在 OP-TEE。**

但是，如果你们的 SoC 同时支持 OP-TEE 和 CoVE，那么可以考虑下面这样的系统架构。

![](img/cove_with_optee.png)

这里的 Domain 编号是示意。

| 对比项 | OP-TEE | TSM |
|---|---|---|
| 主要管理对象 | Trusted Application | Confidential VM |
| 主要执行环境 | S-mode | HS-mode |
| 用户负载 | TA | 完整 Guest OS |
| 内存管理 | TA 虚拟地址空间 | TVM Guest Physical Address Space |
| 页表管理 | S-stage | G-stage 等 |
| 主要接口 | GP TEE Client API | CoVE SBI ABI |
| 典型服务 | 密钥、安全存储、可信应用 | 机密虚拟化 |
| 与 RDSM 的关系 | 受保护的 Supervisor Domain | 受保护的 Supervisor Domain |

对于你们的平台，下面这些基础能力具有较大的复用价值：

- OpenSBI Domain Context Switch。
- Smmpt Manager。
- Physical Memory Ownership。
- Cross-domain Communication。
- 跨域中断管理。
- RSS 信任根。
- Secure Boot。
- 部分共享内存管理机制。
- 多 Hart 同步机制。

因此，你现在进行的 OP-TEE + Smmpt 集成工作，实际上可以为后续 CoVE 的实现积累相当多的基础设施。

尤其是 RDSM。

---

# 十八、目前有哪些实际的开源项目可以参考？

这次查阅资料时，我发现了一个特别适合我们后续研究的项目。

## 18.1 玄铁 CoVE DP-1 PoC ⭐⭐⭐⭐⭐

GitHub：

**[XUANTIE-RV/cove-dp1-poc](https://github.com/XUANTIE-RV/cove-dp1-poc)**

这个项目与我们前面讨论的目标架构非常接近。

| 组件 | 实现 |
|---|---|
| Hardware Simulation | XuanTie QEMU |
| Architecture | RV64GC |
| CoVE | v0.7 |
| Smmpt | v0.3.3 |
| RDSM | OpenSBI M-mode Extension |
| TSM | Rust，HS-mode |
| Host Linux | Linux 6.6.36 + CoVE Patches |
| Guest Linux | Linux 6.6.36 + CoVE Patches |
| VMM | kvmtool |
| TVM 数量 | 1 |
| 每台 TVM 的 vCPU 数量 | 1 |
| Interrupt | IMSIC |
| Network | VirtIO-net |

目前仓库主要公开了以下源码：

```text
cove-dp1-poc/
├── build.sh
├── xvm2/          # Rust TSM
├── kvmtool/       # Userspace VMM
├── LICENSES/
└── README.md
```

OpenSBI、Linux Kernel、RootFS 和特定版本的 QEMU 通过单独的运行包提供。项目自身也明确说明了其 PoC 定位和单 TVM、单 vCPU 限制。[XUANTIE-RV/cove-dp1-poc · GitHub](https://github.com/XUANTIE-RV/cove-dp1-poc?utm_source=chatgpt.com)

**这个项目非常值得我们后续专门花几个章节进行源码分析。**

尤其是 `xvm2/` 目录，因为这就是我们最想深入研究的 HS-mode TSM。

不过，我本次核对的是公开仓库及其说明，还没有实际编译运行该项目，也没有验证其完整的安全属性。

## 18.2 其他值得参考的项目

| 项目 | 主要研究价值 | 推荐程度 |
|---|---|---|
| [RISC-V AP-TEE](https://github.com/riscv-non-isa/riscv-ap-tee) | CoVE 架构及 ABI 规范 | ★★★★★ |
| [RISC-V Smmtt](https://github.com/riscv/riscv-smmtt) | Smmpt、Supervisor Domain 硬件架构 | ★★★★★ |
| [XuanTie CoVE DP-1](https://github.com/XUANTIE-RV/cove-dp1-poc) | DP-1 实际工程实现 | ★★★★★ |
| [Salus](https://github.com/rivosinc/salus) | Rust TSM、Page Tracker、虚拟化管理 | ★★★★★ |
| [Rivos CoVE](https://github.com/rivosinc/cove) | Linux KVM、Guest、系统集成 | ★★★★ |
| [IBM ACE-RISCV](https://github.com/IBM/ACE-RISCV) | M-mode TSM、形式化验证 | ★★★★ |
| [OpenSBI](https://github.com/riscv-software-src/opensbi) | M-mode、Domain、SBI 实现基础 | ★★★★★ |
| [RISC-V AP-TEE-IO](https://github.com/riscv-non-isa/riscv-ap-tee-io) | Confidential I/O | ★★★★ |

不同项目采用的 Deployment Model 和规范版本存在差异，后续使用时需要明确区分，不能直接混用代码和接口。

---

# 十九、如果我们自己从零开始实现一个 CoVE 原型

我不会一开始就尝试启动完整的 Linux Confidential VM。

我会将项目拆分成七个里程碑。

## Milestone 1 — Supervisor Domain Isolation

目标：

- OpenSBI 启动。
- 创建两个 Supervisor Domain。
- 配置 MPT。
- 两个 Domain 分别运行 Bare-metal 程序。
- 验证跨域访问被硬件拒绝。

## Milestone 2 — RDSM + Minimal TSM

目标：

![](img/mini_tsm.png)

实现最小的 Domain Switch 和 SBI 请求转发。

## Milestone 3 — First Bare-metal TVM

目标：

- 创建一个 TVM。
- 创建一个 vCPU。
- 建立 G-stage Page Table。
- 设置 `hgatp`。
- 设置虚拟化相关 CSR。
- 执行 `sret` 进入 VS-mode。
- TVM 打印 Hello World。
- TVM 执行 ECALL 返回 TSM。

这是整个虚拟化执行路径最重要的里程碑。

## Milestone 4 — Confidential Memory Lifecycle

目标：

- Convert Pages。
- Global / Local Fence。
- Assign Pages。
- Map / Unmap。
- Ownership Tracking。
- Destroy TVM。
- Reclaim Pages。

验证 Host 无法访问已经转换的私有页面，以及页面归还后不会泄露之前的数据。

## Milestone 5 — Linux KVM Integration

目标：

- Linux Host 启动。
- CoVE Capability Probe。
- KVM 创建 TVM。
- kvmtool 启动 TVM。
- 支持基本 TVM Exit Handling。

## Milestone 6 — Confidential Linux Guest

目标：

- Guest Linux Kernel 启动。
- Guest DTB。
- Timer。
- SBI。
- VirtIO。
- Shared Memory。
- RootFS。
- Shell。

## Milestone 7 — Production-oriented Features

目标：

- SMP。
- Multi-TVM。
- AIA / IMSIC。
- Attestation。
- DMA Isolation 完整验证。
- Confidential I/O。
- 异常恢复。
- 安全审计。
- 性能优化。

---

# 二十、建议后续的系统学习路线

结合你之前已经学习过的内容，我认为没有必要再从 M-mode、S-mode、PMP 的基础知识开始。

我们可以直接以**实现一个完整的 CoVE DP-1 系统**为目标，组织一套源码级的学习课程。

| Part | Chapter | 主题 |
|---|---|---|
| I | 01 | CoVE 完整工程架构与软件组件依赖关系 |
| I | 02 | XuanTie CoVE DP-1 PoC 工程结构、编译与启动 |
| I | 03 | 从 BootROM 到 Host Linux 的完整启动链 |
| II | 04 | OpenSBI 如何实现 RDSM |
| II | 05 | RDSM 与 TSM 的初始化及内部通信接口 |
| II | 06 | Host 与 TSM 的 Per-Hart Context Switch |
| III | 07 | TSM 整体源码架构与运行环境 |
| III | 08 | TVM 核心数据结构与状态机 |
| III | 09 | vCPU 数据结构、CSR 与上下文管理 |
| III | 10 | G-stage Page Table 的完整实现 |
| III | 11 | Confidential Page Tracker 与 Ownership |
| III | 12 | TVM Entry / Exit 汇编级实现 |
| IV | 13 | COVH SBI 完整调用链 |
| IV | 14 | 从 Create TVM 到 Finalize TVM |
| IV | 15 | 从 Run TVM vCPU 到 Guest 第一条指令 |
| IV | 16 | Guest Trap、ECALL、MMIO 与异常处理 |
| V | 17 | Linux KVM CoVE Host 实现 |
| V | 18 | kvmtool / QEMU Userspace ABI |
| V | 19 | Confidential Guest Linux 实现 |
| V | 20 | Shared Memory、SWIOTLB 与 VirtIO |
| VI | 21 | SMP、IPI、MPT 与 G-stage TLB 同步 |
| VI | 22 | AIA、IMSIC 与 COVI |
| VI | 23 | TVM 销毁与内存安全回收 |
| VII | 24 | RSS、Measured Boot 与 TVM Measurement |
| VII | 25 | Remote Attestation 完整实现 |
| VII | 26 | IOMMU、IO-MPT 与 CoVE-IO |
| VIII | 27 | OP-TEE 与 CoVE 共存架构 |
| VIII | 28 | 安全不变量、并发验证与性能分析 |

---

# 二十一、最后，我认为你现阶段最需要建立的认识

如果把我们过去讨论过的所有技术放在一起，可以总结成下面这个表格。

| 技术 | 它究竟解决什么问题 |
|---|---|
| H Extension | 如何运行一台虚拟机 |
| G-stage | 如何隔离虚拟机的地址空间 |
| Smmpt | 如何隔离同特权级的不同安全域 |
| RDSM | 如何管理和切换安全域 |
| TSM | 如何安全地管理一台机密虚拟机 |
| CoVE ABI | 如何让不可信 Host 管理机密虚拟机 |
| KVM | 如何分配资源、调度和管理虚拟机 |
| COVG | 如何让 Guest 主动使用机密计算服务 |
| Attestation | 如何向第三方证明虚拟机的可信状态 |
| CoVE-IO | 如何将机密计算的信任边界延伸到设备 |

其中有一个问题，我认为最能概括整个 CoVE 的设计思想：

> **我们如何允许一个不可信的 Linux Hypervisor 全权负责物理资源分配、CPU 调度、虚拟机创建和设备管理，同时又保证它无法读取和任意修改自己所管理的虚拟机的私有数据与执行状态？**

CoVE 的所有组件几乎都围绕这个问题展开。

结合你的技术背景，我认为我们下一步最值得深入的就是 **TSM 的实际实现**。

尤其是沿着下面这条路径：

![](img/tsm_impl_procedure.png)

我们完全可以结合玄铁的 `xvm2/` 和 Salus 的真实源码，逐个研究其中的数据结构、内存分配、页面管理、锁、状态机、CSR 和底层汇编。

**当我们能够从 `create_tvm()` 一直追踪到 Guest Linux 执行第一条指令，再从第一次 Guest Trap 返回 Host Linux 时，CoVE 在实现层面就基本串起来了。**
