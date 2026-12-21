# RISC-V RDSM Deep Dive
## 从安全架构设计到 OpenSBI + SMMPT + OP-TEE 工程实现

在已经掌握 SMMPT 基本原理的基础上，我认为非常有必要将 **RDSM（Root Domain Security Manager）** 作为一个独立的技术体系来学习。

SMMPT 的学习更多是站在 Hardware Architecture 的角度，理解硬件如何提供内存访问控制能力；而 RDSM 的学习则需要站在 **System Security Architecture 和 System Software Architecture** 的角度，理解如何利用这些硬件能力，构建一个真正安全、可靠、可扩展的多 Domain 系统。

两者的关注点实际上有很大的区别。

| 维度 | SMMPT | RDSM |
|---|---|---|
| 本质 | `Hardware Protection Mechanism` | `Trusted System Software` |
| 核心问题 | 如何限制访问 | 谁可以访问、何时允许访问 |
| 关注对象 | Physical Address、MPT Entry | Domain、Hart、Memory、Device、Interrupt |
| 执行主体 | 硬件访问检查机制 | M-mode Trusted Firmware |
| 内存管理 | MPT Walk、Permission Check | Ownership、Allocation、Delegation、Revocation |
| 上下文管理 | 提供硬件支持 | 保存、恢复和切换 Domain Context |
| 多核管理 | 提供 Hart-local 硬件机制 | 实现跨 Hart 安全状态同步 |
| 安全策略 | 执行策略 | 制定、维护和落实策略 |
| 生命周期 | 不负责完整资源生命周期 | 管理 Domain 和资源生命周期 |
| 安全验证 | 硬件机制正确性 | 系统级安全不变量 |

可以将两者的关系概括为：

> **SMMPT 提供安全隔离的硬件机制，而 RDSM 负责构建、管理和维护安全隔离体系。**

即使 SMMPT 的硬件实现完全符合规范，如果 RDSM 的资源管理、Domain Switch 或跨 Hart 同步存在漏洞，整个系统仍然可能是不安全的。

结合你目前正在进行的 RISC-V Server SoC、OpenSBI、SMMPT 与 OP-TEE 集成工作，我建议这套课程不再局限于规范解读，而是最终以**具备独立设计和实现一个 RDSM 的能力**为目标。

---

# 一、首先明确 RDSM 在整个系统中的定位

## 1.1 RDSM 的系统架构

后续课程将始终围绕下面这个参考架构展开。

```text
                  RISC-V Platform
                         │
          ┌──────────────┴──────────────┐
          │                             │
      RSS / HSM                    Application Harts
    Root of Trust                        │
          │                              │
          │       ┌──────────────────────┴──────────────────────┐
          │       │                  M-mode                     │
          │       │                                             │
          ├───────┤              OpenSBI + RDSM                 │
          │       │                                             │
          │       │  ┌──────────────┐  ┌─────────────────────┐  │
          │       │  │ Domain Mgr   │  │ Context Switch Mgr  │  │
          │       │  ├──────────────┤  ├─────────────────────┤  │
          │       │  │ Memory Mgr   │  │ Hart Manager        │  │
          │       │  ├──────────────┤  ├─────────────────────┤  │
          │       │  │ MPT Manager  │  │ Interrupt Manager   │  │
          │       │  ├──────────────┤  ├─────────────────────┤  │
          │       │  │ SBI Service  │  │ Device / DMA Mgr    │  │
          │       │  └──────────────┘  └─────────────────────┘  │
          │       └──────────────────────┬──────────────────────┘
          │                              │
          │             Hardware Isolation Mechanisms
          │                              │
          │       ┌────────────┬─────────┼──────────┬───────────┐
          │       │            │         │          │           │
          │      PMP         SMMPT     SDID      IO-MPT      AIA
          │       │            │         │          │           │
          │       └────────────┴─────────┼──────────┴───────────┘
          │                              │
          │       ┌──────────────────────┴──────────────────────┐
          │       │                                             │
          │       ▼                      ▼                      ▼
          │
          │   Supervisor             Supervisor             Supervisor
          │    Domain A               Domain B               Domain C
          │
          │   ┌───────────┐         ┌───────────┐         ┌───────────┐
          │   │ Linux     │         │ OP-TEE    │         │ TSM       │
          │   │ S/HS-mode │         │ S-mode    │         │ HS-mode   │
          │   ├───────────┤         ├───────────┤         ├───────────┤
          │   │ CA / Apps │         │ TA        │         │ TVMs      │
          │   └───────────┘         └───────────┘         └───────────┘
          │
```

需要特别说明，上图是本课程采用的一种参考软件架构，并不是 RISC-V 规范强制要求的唯一实现方式。`RDSM` 可以集成在 `OpenSBI` 中，也可以采用其他可信 M-mode Firmware 的实现形式。OP-TEE 和用于 Confidential VM 的 TSM 也不一定需要同时存在。

## 1.2 RDSM 的本质

我建议从六个不同的视角来理解 RDSM。

| 视角 | RDSM 承担的角色 |
|---|---|
| Security Monitor | 维护系统安全边界 |
| Domain Manager | 管理 Supervisor Domain |
| Resource Manager | 管理物理内存、Hart、Device 等资源归属 |
| Context Manager | 管理不同 Domain 的执行上下文 |
| Policy Manager | 实施系统级访问控制策略 |
| Hardware Abstraction Layer | 管理 SMMPT、PMP、IO-MPT 等硬件机制 |

从软件设计角度来看，它具有一些类似 Microkernel、Separation Kernel 和 Hypervisor 的设计思想，但并不意味着它必须实现一个完整的操作系统。

尤其值得深入研究的是下面这个问题：

**当两个操作系统运行在相同的 S-mode 时，RDSM 如何在不信任其中任何一个操作系统的情况下，保证它们之间的隔离？**

这将是整个课程最核心的主线。

---

# 二、关于规范版本和社区实现的重要说明

在正式制定课程之前，我重新核对了 RISC-V 社区的规范和相关实现。

截至 **2026 年 12 月 14 日**，有几个值得关注的变化。

| 项目 | 当前可查证的情况 |
|---|---|
| SmMTT | 相关规范工作以 `Supervisor Domains Access Protection（SDAP）`为核心 |
| Smsdid / Smmpt | 新版规范将相关功能组织到 `Smsd` 扩展中 |
| `mmpt` | 包含 MPT MODE、SDID 和 Root PPN 等信息 |
| OpenSBI `Domain Context` | 已有社区实现，可作为 RDSM 的基础研究对象 |
| OpenSBI Smsd | 2026 年 11 月 2 日已有 RFC v7 |
| QEMU Smsd | 2026 年 12 月 12 日发布了实验性支持的 Patch v9 |
| `SDAP Ratification` | 工作组目前预计于 2027 年 3 月完成 Board Ratification，仍属于预计时间 |

新版规范中，SDID 是 **Hart-local Identifier**，不能简单地理解为整个 SoC 全局唯一的 Domain ID。这一点对 RDSM 的软件数据结构、SDID 分配策略及多核同步设计非常重要。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

因此，本课程将明确区分四类内容：

- **Specification**：规范明确规定的硬件行为。
- **Software Design**：RDSM 需要自行设计的软件机制。
- **Community Implementation**：OpenSBI、QEMU、OP-TEE 中已有或正在开发的实现。
- **Platform Implementation**：具体 SoC 根据硬件能力所做的扩展。

不会将我们自己设计的 RDSM API、状态机或者资源管理机制误认为规范强制要求的内容。

---

# 三、课程总体规划

我建议将整个课程分为 **8 个 PART，共 32 个 Chapter**，同时设计 8 个阶段性 Lab 和一个最终综合工程。

课程名称可以定义为：

## *The Design and Implementation of RISC-V Root Domain Security Manager*

| PART | 主题 | Chapter | 核心目标 | 重要程度 |
|---|---|---|---|---|
| I | RDSM Architecture & Design Philosophy | 01–04 | 建立完整的安全架构认知 | ★★★★★ |
| II | RDSM Core Software Architecture | 05–08 | 掌握核心软件框架与启动过程 | ★★★★★ |
| III | Physical Memory & MPT Management | 09–12 | 掌握物理内存所有权与安全管理 | ★★★★★ |
| IV | Domain Context Switch | 13–16 | 掌握跨 Domain 执行机制 | ★★★★★ |
| V | Multi-Hart & Synchronization | 17–20 | 掌握多核安全状态一致性 | ★★★★★ |
| VI | System-Level Resource Isolation | 21–24 | 从 CPU 隔离扩展到整个 SoC | ★★★★☆ |
| VII | OpenSBI / OP-TEE / CoVE Integration | 25–28 | 将理论转化为真实软件实现 | ★★★★★ |
| VIII | Verification & Engineering | 29–32 | 构建可验证、可维护的 RDSM | ★★★★★ |

课程的组织方式不是简单地按照 Spec 的章节进行讲解，而是按照一个安全系统软件从设计到落地的完整过程展开。

```text
Why do we need RDSM?
         │
         ▼
What security guarantees must RDSM provide?
         │
         ▼
How should RDSM organize its software state?
         │
         ▼
How should RDSM manage physical resources?
         │
         ▼
How should RDSM switch execution domains?
         │
         ▼
How should RDSM maintain multi-hart consistency?
         │
         ▼
How should RDSM integrate with the entire SoC?
         │
         ▼
How can we prove that RDSM is secure?
```

---

# PART I — RDSM Architecture & Design Philosophy

## RDSM 的设计哲学与安全架构

这一部分不急于分析代码，而是首先解决 RDSM 为什么存在、应该做什么、不应该做什么的问题。

---

## Chapter 01 — Why RDSM?

### RDSM 的诞生背景与设计动机

### 1.1 传统 RISC-V 安全架构的局限性

理解 M/S/U Privilege Model 为什么不足以直接表达多个相互隔离的 S-mode OS。

### 1.2 Privilege Isolation vs Security Domain Isolation

深入理解两个相互独立的维度：

```text
Privilege Level
    M / S / U

Security Domain
    Domain A / Domain B / Domain C
```

为什么相同 Privilege Level 不代表相同 Security Authority。

### 1.3 为什么不能完全依赖 PMP

分析 PMP 在 Region 数量、动态内存管理、Page Granularity、多 Domain 场景下的工程局限。

### 1.4 为什么有了 SMMPT 仍然需要 RDSM

理解硬件访问控制与软件安全策略之间的关系。

### 1.5 RDSM 的核心设计原则

重点研究 Mechanism vs Policy、Least Privilege、Complete Mediation、Fail-safe Defaults、Small TCB 等思想。

### 1.6 RDSM 与传统 Security Monitor 的演进关系

从 TrustZone Monitor、Hypervisor、Separation Kernel、Microkernel 等架构中提炼设计思想。

### 1.7 RDSM 的职责与非职责

为什么 RDSM 不应逐渐演化成一个复杂的 General-purpose OS。

### 1.8 实践

设计一个没有 RDSM 的双 S-mode OS 系统，分析其无法解决的安全问题，再逐步引入 RDSM。

---

## Chapter 02 — Supervisor Domain Security Model

### Supervisor Domain 的完整安全模型

**核心问题：一个 Domain 究竟是什么？**

| Section | 内容 |
|---|---|
| 2.1 | Supervisor Domain 的抽象定义 |
| 2.2 | Domain Identity 与 Execution Identity |
| 2.3 | Global Software Domain ID 与 Hardware SDID |
| 2.4 | Root Domain、普通 Domain、Trusted Domain |
| 2.5 | Domain 与 OS、VM、Process、Hart 的关系 |
| 2.6 | Static Domain 与 Dynamic Domain |
| 2.7 | Domain Trust Relationship |
| 2.8 | Private Resource 与 Shared Resource |
| 2.9 | Domain Lifecycle |
| 2.10 | Domain 安全模型设计实践 |

重点区分 OpenSBI 中的 root domain、M-mode RDSM 的信任角色以及硬件中的 SDID，避免将它们混为一谈。

---

## Chapter 03 — Threat Model & Trusted Computing Base

### RDSM 的威胁模型与信任边界

| Section | 内容 |
|---|---|
| 3.1 | Threat Model 的设计方法 |
| 3.2 | Malicious Linux Kernel |
| 3.3 | Compromised OP-TEE OS |
| 3.4 | 恶意 Domain 发起的 SBI Request |
| 3.5 | Unauthorized Physical Memory Access |
| 3.6 | DMA 与恶意设备 |
| 3.7 | Interrupt Injection 与跨域干扰 |
| 3.8 | Stale TLB / MPT Cache 引起的隔离失效 |
| 3.9 | TCB 的定义、范围与最小化 |
| 3.10 | Confidentiality、Integrity、Availability |
| 3.11 | Side-channel 与物理攻击的能力边界 |
| 3.12 | 构建完整的 RDSM Threat Model |

本章的重点是学会明确区分：哪些问题必须由 RDSM 解决，哪些问题`必须依赖硬件`，哪些问题超出了当前系统的安全承诺。

---

## Chapter 04 — RDSM vs Other Security Architectures

### RDSM 与其他安全架构的深度对比

| Section | 内容 |
|---|---|
| 4.1 | RDSM vs Arm TrustZone Secure Monitor |
| 4.2 | RDSM vs TF-A BL31 |
| 4.3 | RDSM vs Arm RME Root Monitor |
| 4.4 | RDSM vs Arm RMM |
| 4.5 | RDSM vs Hypervisor |
| 4.6 | RDSM vs `CoVE TSM` |
| 4.7 | RDSM vs RSS / Hardware Root of Trust |
| 4.8 | RDSM vs OpenSBI |
| 4.9 | RDSM vs OP-TEE Core |
| 4.10 | 不同安全架构的职责划分与设计取舍 |

这里尤其需要澄清：

**RDSM 与 TSM 不是同一个组件，RDSM 与 RSS 也不是同一个组件。**

它们可以构成分层的安全体系，但具有不同的信任边界与资源管理职责。

### PART I 实践：Lab-01

**Design a Multi-Domain Security Architecture**

设计一个具有 Linux、OP-TEE、16 个 Hart 和独立 RSS 的 SoC 安全架构。

最终输出 Architecture Diagram、Threat Model、Trust Boundary、TCB Analysis、Resource Ownership Model 和 Security Requirements。

---

# PART II — RDSM Core Software Architecture

## RDSM 核心软件架构与启动流程

这一部分开始从 System Software Developer 的视角设计 RDSM。

---

## Chapter 05 — RDSM Software Architecture

### RDSM 的模块划分与设计思想

| Section | 内容 |
|---|---|
| 5.1 | RDSM 的软件分层架构 |
| 5.2 | Domain Manager |
| 5.3 | Memory Ownership Manager |
| 5.4 | MPT Manager |
| 5.5 | Hart Manager |
| 5.6 | Domain Context Manager |
| 5.7 | Interrupt & Device Manager |
| 5.8 | SBI Service Dispatcher |
| 5.9 | Platform Abstraction Layer |
| 5.10 | Global State vs Per-Hart State |
| 5.11 | Locking Architecture |
| 5.12 | 如何控制 RDSM 的代码复杂度和 TCB 大小 |

本章将设计一个参考的软件目录结构：

```text
rdsm/
├── core/
│   ├── domain.c
│   ├── context.c
│   ├── hart.c
│   └── lifecycle.c
├── memory/
│   ├── ownership.c
│   ├── allocator.c
│   ├── mpt.c
│   └── reclaim.c
├── arch/
│   └── riscv/
│       ├── csr.c
│       ├── switch.S
│       ├── trap.S
│       └── fence.c
├── drivers/
│   ├── interrupt.c
│   └── io_mpt.c
├── services/
│   ├── domain_service.c
│   └── memory_service.c
├── platform/
└── tests/
```

这是后续教学使用的 Mini-RDSM 软件结构，并非当前 OpenSBI 的真实目录结构。

---

## Chapter 06 — Domain Representation & Lifecycle

### Domain 的软件数据结构与生命周期

| Section | 内容 |
|---|---|
| 6.1 | Domain Descriptor 设计 |
| 6.2 | Domain ID 的分配与管理 |
| 6.3 | Hardware SDID Mapping |
| 6.4 | Domain Resource List |
| 6.5 | Domain Hart Mask |
| 6.6 | Domain MPT Root |
| 6.7 | Per-Domain / Per-Hart Context |
| 6.8 | Domain State Machine |
| 6.9 | Domain Create / Initialize |
| 6.10 | Domain Activate / Suspend |
| 6.11 | Domain Destroy |
| 6.12 | Reference Counting 与资源回收 |

设计一种可选的软件状态机：

```text
            FREE
              │
              ▼
          CREATED
              │
              ▼
        INITIALIZED
              │
              ▼
           READY ◄──────────┐
              │             │
              ▼             │
          RUNNABLE          │
              │             │
              ▼             │
          QUIESCING         │
              │             │
              ▼             │
          SUSPENDED ────────┘
              │
              ▼
          DESTROYING
              │
              ▼
             DEAD
```

深入分析：Domain Descriptor 被销毁之前，如何保证没有 Hart、DMA 或其他执行路径仍然引用它？

---

## Chapter 07 — RDSM Boot & Initialization

### RDSM 如何从上电状态建立完整安全环境

| Section | 内容 |
|---|---|
| 7.1 | RISC-V SoC Boot Architecture |
| 7.2 | ROM → RSS → OpenSBI → Supervisor Domain |
| 7.3 | RDSM Image Authentication |
| 7.4 | Cold Boot 与 Warm Boot |
| 7.5 | Boot Hart Election |
| 7.6 | Hardware Capability Discovery |
| 7.7 | PMP / SMMPT Capability Detection |
| 7.8 | RDSM Private Memory Reservation |
| 7.9 | Domain Configuration Parsing |
| 7.10 | Initial MPT Construction |
| 7.11 | Secondary Hart Initialization |
| 7.12 | 建立初始安全边界并进入 S-mode |

重点研究 Boot-time Security Window：在内存隔离机制完全建立之前，如何确保不可信软件不会提前获得执行权。

---

## Chapter 08 — RDSM Control Plane & SBI Interface

### Supervisor Domain 如何与 RDSM 交互

| Section | 内容 |
|---|---|
| 8.1 | Control Plane vs Data Plane |
| 8.2 | SBI ECALL 调用模型 |
| 8.3 | SBI Extension / Function ID |
| 8.4 | Caller Domain Identification |
| 8.5 | Domain Management API 设计 |
| 8.6 | Memory Management API 设计 |
| 8.7 | Domain Context Switch API |
| 8.8 | SBI Parameter Validation |
| 8.9 | Pointer Validation 与 Copy-in / Copy-out |
| 8.10 | Authorization、TOCTOU 与 Integer Overflow |
| 8.11 | Error Handling 与 Transaction Rollback |
| 8.12 | SBI ABI Compatibility |

需要特别注意，RDSM 是架构角色，不代表 SDAP 自动定义了一套完整、通用的 Domain Management SBI ABI。因此，本章会区分已有 SBI 接口与教学项目自行设计的接口。

### PART II 实践：Lab-02

**Build a Minimal RDSM Framework**

基于 OpenSBI 或独立 RV64 M-mode Firmware，实现两个静态 Domain 的创建、注册、资源描述、Caller Identity 检查和基本 SBI 服务。

阶段性目标是让 RDSM 能够管理多个 Domain 的软件状态，即使此时还没有完成全部硬件隔离。

---

# PART III — Physical Memory & MPT Management

## 物理内存管理与 MPT 子系统

这是整个课程中最重要的部分之一。

前面的 SMMPT 课程已经研究过 MPT 的硬件行为，这里将重点研究 RDSM 应该如何正确地管理 MPT，以及如何利用 MPT 实现安全的物理内存生命周期。

---

## Chapter 09 — Physical Memory Ownership Model

### 物理内存所有权管理

| Section | 内容 |
|---|---|
| 9.1 | Ownership vs Permission |
| 9.2 | RDSM 为什么需要软件 Ownership Database |
| 9.3 | Physical Page Metadata |
| 9.4 | Domain-private Memory |
| 9.5 | Shared Memory |
| 9.6 | RDSM-reserved Memory |
| 9.7 | Free Memory 与 Unassigned Memory |
| 9.8 | Owner、Borrower、Access Rights |
| 9.9 | Memory Ownership State Machine |
| 9.10 | Page Metadata 的空间开销 |
| 9.11 | 大容量 Server Memory 下的扩展性 |
| 9.12 | Ownership Database 与 MPT 一致性 |

一个重要的设计思想：

```text
Software Ownership Database
              │
              │ Security Policy
              ▼
          MPT Manager
              │
              │ Hardware Configuration
              ▼
          Hardware MPT
              │
              │ Permission Enforcement
              ▼
         Memory Access
```

MPT 是访问权限的硬件表达，而 Ownership Database 可以作为 RDSM 管理资源归属和生命周期的软件依据。

两者不能简单等同。

---

## Chapter 10 — RDSM MPT Management Subsystem

### 如何设计和实现完整的 MPT Manager

| Section | 内容 |
|---|---|
| 10.1 | MPT Manager 的软件抽象 |
| 10.2 | Smmpt43 / Smmpt52 / Smmpt64 |
| 10.3 | MPT Page Allocator |
| 10.4 | MPT Root Allocation |
| 10.5 | Software MPT Walk |
| 10.6 | Map / Unmap / Protect |
| 10.7 | Permission Lookup |
| 10.8 | Entry Split 与 Merge |
| 10.9 | MPT Memory Protection |
| 10.10 | MPT Update Failure 与回滚 |
| 10.11 | MPT Table Dump 与 Debug |
| 10.12 | Linux Page Table、OP-TEE xlat Table 与 MPT Manager 对比 |

后续将结合 OpenSBI 社区 MPT 实现，分析如何将 mode-specific table walker 与 mode-independent resource management 分离。

---

## Chapter 11 — Dynamic Memory Assignment & Delegation

### 动态物理内存分配和跨 Domain 转移

| Section | 内容 |
|---|---|
| 11.1 | Static Assignment vs Dynamic Assignment |
| 11.2 | Memory Donation |
| 11.3 | Memory Delegation |
| 11.4 | Memory Lending |
| 11.5 | Memory Sharing |
| 11.6 | Memory Reclamation |
| 11.7 | Memory Zeroization |
| 11.8 | Access Revocation Protocol |
| 11.9 | Ownership Transfer Transaction |
| 11.10 | Concurrent Memory Assignment |
| 11.11 | Transfer Failure Recovery |
| 11.12 | Security Invariant Analysis |

研究一个页面从 Linux Domain 转移到 OP-TEE Domain 的过程。

```text
Page owned by Linux
          │
          ▼
Validate transfer request
          │
          ▼
Block new access from Linux
          │
          ▼
Revoke existing CPU / DMA access
          │
          ▼
Complete required synchronization
          │
          ▼
Sanitize memory if required
          │
          ▼
Commit ownership transfer
          │
          ▼
Grant access to OP-TEE
          │
          ▼
Page owned by OP-TEE
```

这是一种安全设计参考流程，具体执行顺序还需要结合硬件规范、并发模型和事务提交机制来确定。

---

## Chapter 12 — Shared Memory & Cross-Domain Communication

### 跨安全域共享内存与 IPC

| Section | 内容 |
|---|---|
| 12.1 | 为什么隔离系统仍然需要 Shared Memory |
| 12.2 | Static Shared Memory |
| 12.3 | Dynamic Shared Memory |
| 12.4 | Read-only / Read-write Sharing |
| 12.5 | Asymmetric Permission |
| 12.6 | Shared Memory Ownership |
| 12.7 | Shared Memory Reference Counting |
| 12.8 | Cache Coherency |
| 12.9 | Shared Memory Revocation |
| 12.10 | Message Buffer Security |
| 12.11 | TOCTOU 与恶意 Buffer 修改 |
| 12.12 | OP-TEE SHM 与 RDSM MPT 管理的关系 |

重点分析：共享内存即使能够被正确映射，也不代表其中的数据是可信的。

### PART III 实践：Lab-03

**Implement an RDSM Physical Memory Manager**

实现 Physical Page Metadata、MPT Table Management、Memory Assignment、Memory Revocation、Shared Memory 和 Page Zeroization。

测试至少覆盖合法访问、非法跨域访问、权限降低、资源回收、重复转移、并发转移和 RDSM 自身内存保护。

---

# PART IV — Domain Context Switch

## Domain 上下文切换与执行管理

**这是 RDSM Runtime 中最值得深入到 Assembly Level 的部分。**

结合你之前 OP-TEE、TF-A Secure Monitor 和 AArch64 Context Switch 的经验，这部分会重点对比 Arm 与 RISC-V 在实现思想上的差异。

---

## Chapter 13 — Domain Execution Context

### 一个 Domain 的完整执行状态是什么？

| Section | 内容 |
|---|---|
| 13.1 | Execution Context 的抽象 |
| 13.2 | General Purpose Register Context |
| 13.3 | `mepc` / `mstatus` 与 Trap Return State |
| 13.4 | `sepc` / `sstatus` / `stvec` |
| 13.5 | `satp` / ASID |
| 13.6 | `mmpt` / SDID / `msdcfg` |
| 13.7 | Interrupt Context |
| 13.8 | Timer Context |
| 13.9 | FPU Context |
| 13.10 | Vector Context |
| 13.11 | Hypervisor Context |
| 13.12 | Context Leakage 与 Register Sanitization |

深入分析哪些 CSR 属于 Hart-global State，哪些状态需要按 Domain 保存，哪些由硬件进行区分，哪些必须由软件主动清理。

---

## Chapter 14 — RDSM Trap Entry & Assembly Implementation

### RDSM 的 Trap Entry 与底层汇编实现

| Section | 内容 |
|---|---|
| 14.1 | S-mode ECALL 到 M-mode 的硬件行为 |
| 14.2 | `mtvec` Trap Entry |
| 14.3 | `mscratch` 与 Per-Hart Scratch |
| 14.4 | Stack Switch |
| 14.5 | GPR Save |
| 14.6 | Trap Frame Layout |
| 14.7 | Assembly 与 C Function ABI |
| 14.8 | Trap Cause Dispatch |
| 14.9 | Nested Trap |
| 14.10 | Trap During Domain Switch |
| 14.11 | Context Restore |
| 14.12 | `mret` 返回目标 Domain |

本章将从实际 OpenSBI Trap Entry 汇编开始，结合 GDB 逐条指令进行分析。

不仅要知道保存了哪些寄存器，还需要理解为什么某个寄存器必须在某个时刻保存。

---

## Chapter 15 — Domain Context Switch Internals

### RDSM Domain Switch 的完整实现

| Section | 内容 |
|---|---|
| 15.1 | Process Switch vs Domain Switch |
| 15.2 | Domain Switch Trigger |
| 15.3 | Synchronous Domain Switch |
| 15.4 | Asynchronous Domain Switch |
| 15.5 | Save Current Domain |
| 15.6 | Validate Target Domain |
| 15.7 | Switch PMP / MPT / SDID |
| 15.8 | Switch Virtual Memory Context |
| 15.9 | Switch Interrupt State |
| 15.10 | Restore Target Domain |
| 15.11 | First Entry vs Resume |
| 15.12 | Context Switch Atomicity |
| 15.13 | Domain Switch Failure Handling |

参考执行模型：

```text
Linux Domain
    S-mode
       │
       │ ECALL
       ▼
+-------------------------+
| RDSM Trap Entry         |
+-------------------------+
       │
       ▼
+-------------------------+
| Save Linux Context      |
+-------------------------+
       │
       ▼
+-------------------------+
| Validate Target Domain  |
+-------------------------+
       │
       ▼
+-------------------------+
| Switch Protection State |
| PMP / MPT / SDID        |
+-------------------------+
       │
       ▼
+-------------------------+
| Restore OP-TEE Context  |
+-------------------------+
       │
       │ MRET
       ▼
OP-TEE Domain
    S-mode
```

重点研究 Domain Switch 过程中软件状态与硬件状态短暂不一致所产生的风险。

---

## Chapter 16 — Domain Call, Return & Scheduling Model

### Domain 调用关系与执行调度

| Section | 内容 |
|---|---|
| 16.1 | Domain Scheduling 的含义 |
| 16.2 | Dedicated Hart vs Shared Hart |
| 16.3 | Caller Domain / Callee Domain |
| 16.4 | Domain Call Stack |
| 16.5 | Nested Domain Call |
| 16.6 | Domain Return |
| 16.7 | Domain Suspension |
| 16.8 | Domain Preemption |
| 16.9 | Interrupt-driven Domain Switch |
| 16.10 | Reentrancy |
| 16.11 | Deadlock 与 Priority Inversion |
| 16.12 | OP-TEE Trusted Thread 与 Domain Context 的区别 |

RDSM 可以管理跨域执行，但不意味着它必须像 Linux Scheduler 一样负责所有 Task 的调度。

本章将深入研究不同调度模型下 RDSM 应该承担的最小职责。

### PART IV 实践：Lab-04

**Implement a Complete Domain Context Switch**

在同一个 Hart 上实现两个 S-mode Payload 之间的双向切换。

要求能够分别保存和恢复寄存器、Stack、`satp`、MPT Root、SDID 和 Interrupt State，并通过 QEMU GDB 验证切换前后的状态。

---

# PART V — Multi-Hart & Synchronization

## 多核 RDSM 与安全状态一致性

如果说单 Hart RDSM 主要考察 Architecture Programming，那么多 Hart RDSM 则更多考察系统软件设计、并发控制和安全协议设计能力。

对于 Server SoC，这一部分尤其重要。

---

## Chapter 17 — Multi-Hart RDSM Architecture

### RDSM 在多 Hart 系统中的运行模型

| Section | 内容 |
|---|---|
| 17.1 | 一个 SoC 中究竟有多少个 RDSM 实例 |
| 17.2 | Shared Firmware Image vs Per-Hart Execution |
| 17.3 | Global RDSM State |
| 17.4 | Per-Hart RDSM Context |
| 17.5 | Per-Domain State |
| 17.6 | Per-Domain Per-Hart State |
| 17.7 | Hart-local SDID Allocation |
| 17.8 | Shared MPT Root vs Separate MPT Instance |
| 17.9 | RDSM Locking Model |
| 17.10 | Cross-Hart Coordination |
| 17.11 | 16-Hart Server SoC Architecture |
| 17.12 | 扩展到 64 / 128 / 256 Harts |

本章将专门解决你之前关于多 Hart OpenSBI 实例化的问题，并延伸到 RDSM 的并发执行模型。

```text
              Shared RDSM Software State
          ┌────────────────────────────────┐
          │ Domain Table                   │
          │ Memory Ownership Database      │
          │ MPT Metadata                   │
          │ Global Resource State          │
          └────────────────────────────────┘
                   ▲       ▲        ▲
                   │       │        │
          ┌────────┘       │        └────────┐
          │                │                 │
      Hart 0            Hart 1            Hart 15
      M-mode            M-mode            M-mode
          │                │                 │
     RDSM Exec         RDSM Exec         RDSM Exec
          │                │                 │
      Local CSR         Local CSR         Local CSR
      Local Stack       Local Stack       Local Stack
      Local SDID        Local SDID        Local SDID
```

---

## Chapter 18 — MPT Synchronization & Fence Architecture

### MPT 更新与多核同步

| Section | 内容 |
|---|---|
| 18.1 | MPT Entry 与 Hardware Cached State |
| 18.2 | 为什么修改 MPT 不代表权限立即生效 |
| 18.3 | `MFENCE.PA` |
| 18.4 | Fine-grained Invalidation |
| 18.5 | Local Fence vs Remote Synchronization |
| 18.6 | `SFENCE.VMA` / `HFENCE` 与 MPT Fence 的区别 |
| 18.7 | IPI-based Shootdown |
| 18.8 | Memory Ordering |
| 18.9 | Remote Hart Acknowledgement |
| 18.10 | SDID Reuse |
| 18.11 | Lazy Invalidation vs Eager Invalidation |
| 18.12 | Security-critical Permission Revocation |

这是整个课程的核心章节之一。

当前 Smsd 规范明确指出，写入 `mmpt` 本身不等于完成 MPT Cache Invalidation，而 `MFENCE.PA` 的相关顺序保证具有 Hart-local 属性。因此，跨 Hart 的安全状态同步仍然需要软件设计完整的协调协议。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

---

## Chapter 19 — SMP Security & Concurrent Resource Management

### RDSM 并发资源管理与安全不变量

| Section | 内容 |
|---|---|
| 19.1 | Global Lock vs Per-Domain Lock |
| 19.2 | Per-Page Lock 与 Region Lock |
| 19.3 | Lock Ordering |
| 19.4 | MPT Update Race |
| 19.5 | Domain Switch vs Memory Revocation |
| 19.6 | Concurrent Domain Destruction |
| 19.7 | Use-after-free |
| 19.8 | TOCTOU |
| 19.9 | Generation Counter 与 ABA Problem |
| 19.10 | Atomic Operation 与 Memory Barrier |
| 19.11 | Quiescent State 与 Deferred Reclamation |
| 19.12 | Transactional Resource Management |

本章将采用类似 Linux Kernel 并发子系统的分析方法，研究 RDSM 如何在多个 Hart 并发执行时维护安全属性。

---

## Chapter 20 — Hart Lifecycle & Power Management

### Hart 生命周期与电源管理中的安全问题

| Section | 内容 |
|---|---|
| 20.1 | SBI Hart State Management |
| 20.2 | Hart Start |
| 20.3 | Hart Stop |
| 20.4 | Hart Suspend / Resume |
| 20.5 | Hart Reset |
| 20.6 | Hart Hotplug |
| 20.7 | Hart Domain Assignment |
| 20.8 | Hart Migration |
| 20.9 | Offline Hart 与 MPT Invalidation |
| 20.10 | Warm Boot Security State Restoration |
| 20.11 | RPMI HSM 与独立管理核 |
| 20.12 | Hart Lifecycle Security Invariants |

重点研究 Hart 下电、复位或者重新上线以后，如何保证旧 Domain 的安全状态不会残留或者错误恢复。

### PART V 实践：Lab-05

**Implement an SMP-capable RDSM**

将之前的单 Hart RDSM 扩展至 4 Hart，再扩展到 16 Hart。

```text
Hart 0: Linux Domain
Hart 1: Linux Domain
Hart 2: OP-TEE Domain
Hart 3: OP-TEE Domain
```

测试动态 Domain Switch、Remote MPT Invalidation、Concurrent Resource Transfer、Hart Hotplug、SDID Reuse 和跨 Hart Memory Revocation。

最终需要证明一个关键属性：当内存撤销操作成功返回后，旧 Domain 的任何相关 Hart 都不能继续使用过期权限访问该内存。

---

# PART VI — System-Level Resource Isolation

## 从 CPU 安全隔离扩展到整个 SoC

SMMPT 不应该被理解为整个 SoC 安全隔离体系的全部。

即使所有 CPU 的内存访问都受到了正确限制，如果 DMA、Interrupt、Debug 或其他 Bus Master 可以绕过安全控制，系统仍然是不安全的。

---

## Chapter 21 — Interrupt Isolation & RDSM

### 中断资源的安全管理

| Section | 内容 |
|---|---|
| 21.1 | Interrupt Ownership |
| 21.2 | PLIC / APLIC / IMSIC |
| 21.3 | AIA 与 Supervisor Domain |
| 21.4 | Smsdia |
| 21.5 | Interrupt File Assignment |
| 21.6 | Interrupt Routing |
| 21.7 | Interrupt Delegation |
| 21.8 | Domain Switch 与 Pending Interrupt |
| 21.9 | Trusted Interrupt |
| 21.10 | Interrupt-driven Domain Entry |
| 21.11 | Interrupt Revocation |
| 21.12 | OP-TEE Interrupt Handling Integration |

---

## Chapter 22 — Device Assignment, DMA & IO-MPT

### 外设和 DMA 的安全隔离

| Section | 内容 |
|---|---|
| 22.1 | 为什么 CPU Memory Isolation 不足以保证系统安全 |
| 22.2 | Device Ownership |
| 22.3 | MMIO Assignment |
| 22.4 | DMA Protection |
| 22.5 | IOPMP |
| 22.6 | IO-MPT |
| 22.7 | IOMMU 与 IO-MPT 的关系 |
| 22.8 | Device Assignment Protocol |
| 22.9 | Device Detachment |
| 22.10 | DMA Drain / Device Reset |
| 22.11 | IOTLB Invalidation |
| 22.12 | Secure Device Lifecycle |

深入研究 RDSM 如何协调 CPU 与 DMA 的访问权限，使其遵守统一的资源归属策略。

---

## Chapter 23 — Cache, QoS, PMU & Debug Security

### 容易被忽略的系统级安全资源

| Section | 内容 |
|---|---|
| 23.1 | Cache Coherency vs Security Isolation |
| 23.2 | Microarchitectural State |
| 23.3 | Cache Side-channel |
| 23.4 | Cache Maintenance |
| 23.5 | Shared Resource Contention |
| 23.6 | QoS Resource Assignment |
| 23.7 | CBQRI |
| 23.8 | PMU Information Leakage |
| 23.9 | Debug & Trace Isolation |
| 23.10 | Sdsec 与新版规范中的安全控制 |
| 23.11 | Speculative Execution |
| 23.12 | RDSM 可以提供及无法提供的安全保证 |

当前 SDAP 规范已经将内存保护、I/O 保护、中断分配及 QoS 等方面纳入整体架构，但这些机制的存在并不意味着所有微架构侧信道都会自动消失。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/summary.html)

---

## Chapter 24 — RDSM, RSS & Platform Root of Trust

### RDSM 与独立安全管理核之间的关系

| Section | 内容 |
|---|---|
| 24.1 | Hardware Root of Trust |
| 24.2 | Secure Boot Chain |
| 24.3 | RSS / Hardware Security Module |
| 24.4 | RDSM Authentication |
| 24.5 | Measurement 与 Attestation |
| 24.6 | Secure Firmware Update |
| 24.7 | Rollback Protection |
| 24.8 | RSS 与 Application Hart 的通信 |
| 24.9 | Mailbox / RPMI / MPXY |
| 24.10 | Key Management |
| 24.11 | RDSM 与 UEFI 的职责边界 |
| 24.12 | Platform Security Lifecycle |

这一章将结合具有独立 RSS 核的 RISC-V Server SoC 进行分析。

### PART VI 实践：Lab-06

**Design a System-wide Isolation Policy**

设计包含 CPU、DDR、UART、PCIe、DMA、IMSIC、APLIC、IOMMU、RSS 的系统级资源隔离方案。

输出一张完整的 Resource Ownership Matrix，并针对每种资源定义分配、使用、撤销、同步和复位机制。对于 QEMU 尚不支持的硬件功能，可以先通过软件模型验证设计，再进入硬件仿真环境。

---

# PART VII — OpenSBI / OP-TEE / CoVE Integration

## 真实开源项目的源码级研究

这一部分是前面所有理论知识的工程落地，也是与你目前工作最直接相关的部分。

---

## Chapter 25 — OpenSBI Domain Framework Deep Dive

### OpenSBI Domain Framework 源码级分析

| Section | 内容 |
|---|---|
| 25.1 | OpenSBI 整体架构 |
| 25.2 | `struct sbi_domain` |
| 25.3 | `struct sbi_domain_memregion` |
| 25.4 | Root Domain Initialization |
| 25.5 | Domain Registration |
| 25.6 | Domain Finalization |
| 25.7 | FDT Domain Configuration |
| 25.8 | Hart-to-Domain Mapping |
| 25.9 | Domain Memory Permission |
| 25.10 | Hart Protection Framework |
| 25.11 | Domain Context Management |
| 25.12 | OpenSBI Domain Framework 演进为 RDSM 的设计空间 |

重点源码：

```text
opensbi/
├── include/sbi/
│   ├── sbi_domain.h
│   ├── sbi_domain_context.h
│   └── sbi_scratch.h
├── lib/sbi/
│   ├── sbi_domain.c
│   ├── sbi_domain_context.c
│   ├── sbi_hart.c
│   ├── sbi_hsm.c
│   ├── sbi_init.c
│   └── sbi_trap.c
└── docs/
    └── domain_support.md
```

OpenSBI 已经具备动态 Domain Context Management 的基础，通过 `sbi_domain_context_enter()` 和 `sbi_domain_context_exit()` 管理同一 Hart 上的跨域执行，因此不需要从零开始实现所有基础设施。[RISC-V International](https://riscv.org/blog/towards-generic-risc-v-tee-ecosystem-with-penglai-and-op-tee/)

---

## Chapter 26 — OpenSBI SMMPT / Smsd Implementation

### OpenSBI MPT 子系统源码级研究

| Section | 内容 |
|---|---|
| 26.1 | OpenSBI SMMPT Patch Evolution |
| 26.2 | Hardware Feature Discovery |
| 26.3 | MPT Memory Reservation |
| 26.4 | MPT Manager Initialization |
| 26.5 | Per-Domain State Management |
| 26.6 | MPT Construction from Domain Memory Regions |
| 26.7 | SDID Allocation |
| 26.8 | MPT Map / Unmap |
| 26.9 | MPT Activation / Deactivation |
| 26.10 | Context Switch Integration |
| 26.11 | MPT Synchronization |
| 26.12 | 社区实现的能力边界与后续设计 |

在目前可查证的 OpenSBI RFC v7 中，已经出现了以下重要文件：

```text
include/sbi/sbi_hart_mpt.h

lib/sbi/sbi_hart_mpt.c

lib/sbi/sbi_mpt.c
```

该 RFC 还涉及 Domain State Finalization、Hart Protection Abstraction 和 Cold Boot Initialization。

这些代码值得作为后续 RDSM 实现的重点研究对象。不过，它们属于正在审查的社区方案，不能直接等同于一个已经完善的 Production-ready RDSM。[lore-kernel.gnuweeb.org](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak@oss.qualcomm.com/T/)

---

## Chapter 27 — RDSM + OP-TEE Integration

### 将 OP-TEE 作为独立 Supervisor Domain 运行

**这是整套课程中工程价值最高的章节之一。**

| Section | 内容 |
|---|---|
| 27.1 | RISC-V OP-TEE Architecture Review |
| 27.2 | Linux Domain 与 OP-TEE Domain |
| 27.3 | OP-TEE Private Physical Memory |
| 27.4 | OP-TEE Boot Context |
| 27.5 | Linux TEE Driver 到 SBI Transport |
| 27.6 | RDSM Domain Entry |
| 27.7 | OP-TEE Entry 与 Trusted Thread |
| 27.8 | TA Virtual Memory Management |
| 27.9 | Static / Dynamic Shared Memory |
| 27.10 | OP-TEE RPC 与 Domain Return |
| 27.11 | Non-secure Interrupt Handling |
| 27.12 | OP-TEE SMP 与 RDSM |
| 27.13 | Dynamic Secure Memory |
| 27.14 | OP-TEE xtest 与系统级隔离验证 |
| 27.15 | 从 PMP-based TEE 迁移至 SMMPT-based TEE |

我们将沿着选定 SBI Transport 实现的完整调用路径研究：

```text
Linux Application
       │
       ▼
libteec
       │
       ▼
Linux OP-TEE Driver
       │
       ▼
SBI Transport
       │
       ▼
OpenSBI / RDSM
       │
       ├── Validate Caller
       ├── Save Linux Context
       ├── Activate OP-TEE Protection State
       └── Restore OP-TEE Context
       │
       ▼
OP-TEE Core
       │
       ▼
Trusted Thread
       │
       ▼
User TA
```

除了正向的 CA → TA 调用，还将深入分析 RPC、Interrupt、Suspend、Resume 和异常返回路径。

---

## Chapter 28 — RDSM + CoVE Integration

### RDSM 在 RISC-V Confidential Computing 中的角色

| Section | 内容 |
|---|---|
| 28.1 | Confidential Computing Architecture |
| 28.2 | CoVE Threat Model |
| 28.3 | RDSM 与 TSM 职责划分 |
| 28.4 | Hosting Supervisor Domain |
| 28.5 | Confidential Supervisor Domain |
| 28.6 | TVM Lifecycle |
| 28.7 | Physical Memory Delegation |
| 28.8 | MPT 与 G-stage Page Table |
| 28.9 | 两级安全资源管理 |
| 28.10 | Confidential Device Assignment |
| 28.11 | Attestation |
| 28.12 | TVM Destruction 与 Memory Reclamation |
| 28.13 | RDSM + TSM + OP-TEE 共存架构 |

重点理解三个不同层次的管理机制。

```text
RDSM
  │
  ├── Platform Resource Isolation
  ├── Physical Memory Ownership
  └── Supervisor Domain Management
            │
            ▼
           TSM
            │
            ├── TVM Management
            ├── G-stage Translation
            └── Confidential Guest Isolation
                      │
                      ▼
                     TVM
                      │
                      └── Guest OS Virtual Memory
```

这里将尤其关注 RDSM 与 TSM 之间的授权边界，避免因为两层安全管理器职责重叠而导致状态不一致。

### PART VII 实践：Lab-07

**Run Linux + OP-TEE on an SMMPT-based RDSM**

构建一套具备可重复性的软件环境：

```text
QEMU RV64
   │
   ▼
OpenSBI + Smsd / MPT
   │
   ├── Linux Domain
   │     └── Buildroot + CA
   │
   └── OP-TEE Domain
         └── Trusted Application
```

分阶段完成 Linux Boot、OP-TEE Boot、Domain Switch、CA/TA Communication、Shared Memory、SMP 和 Negative Security Test。

由于目前社区 OpenSBI 与 QEMU 的 Smsd 实现仍处于开发阶段，这个 Lab 需要先验证 Spec Revision、Patch Dependencies 和 Commit Compatibility，不能假定任意两个最新分支直接组合就可以成功运行。

---

# PART VIII — Verification, Debugging & Engineering

## RDSM 的安全验证、调试与工程化

能够实现功能和能够证明系统是安全的，是两个不同层次的能力。

最后一部分重点研究如何从工程角度建立对 RDSM 正确性的信心。

---

## Chapter 29 — RDSM Security Invariants

### 从安全不变量出发设计和审查 RDSM

| Section | 内容 |
|---|---|
| 29.1 | 什么是 Security Invariant |
| 29.2 | Memory Ownership Invariant |
| 29.3 | MPT Consistency Invariant |
| 29.4 | Domain Context Invariant |
| 29.5 | Hart Assignment Invariant |
| 29.6 | Shared Memory Invariant |
| 29.7 | Revocation Completion Invariant |
| 29.8 | Resource Lifecycle Invariant |
| 29.9 | Runtime Assertion |
| 29.10 | State Machine Verification |
| 29.11 | TLA+ / Formal Modeling |
| 29.12 | Security-oriented Code Review |

例如，应该能够将安全要求表达为类似下面的形式。

```text
Invariant 1:

A private physical page must not be accessible
by an unauthorized supervisor domain.
```

```text
Invariant 2:

A successful ownership transfer must not leave
the previous owner with usable stale permissions.
```

本章将从不变量推导出实现所需的锁、Fence、状态转换和错误恢复机制，而不是先随意编写代码，再尝试解释代码为什么安全。

---

## Chapter 30 — RDSM Debugging & Observability

### RDSM 的系统化调试方法

| Section | 内容 |
|---|---|
| 30.1 | QEMU GDB Stub |
| 30.2 | Multi-Hart GDB Debugging |
| 30.3 | M/S/U-mode Context Tracking |
| 30.4 | CSR Dump |
| 30.5 | MPT Table Dump |
| 30.6 | Ownership Database Dump |
| 30.7 | Domain State Dump |
| 30.8 | Cross-Hart Trace |
| 30.9 | Trap / Exception Root Cause Analysis |
| 30.10 | PMP Fault vs MPT Fault vs Page Fault |
| 30.11 | Palladium / ZeBu Pre-silicon Debug |
| 30.12 | TRACE32 / JTAG |
| 30.13 | Security-sensitive Logging |

将建立一套系统化的 Fault Analysis 方法：

```text
Memory Access Fault
          │
          ▼
Identify Hart / Domain
          │
          ▼
Inspect Trap Cause
          │
          ▼
Inspect Effective Privilege
          │
          ▼
Inspect VA / GPA / PA
          │
          ▼
Inspect Translation State
          │
          ▼
Inspect PMP / MPT State
          │
          ▼
Inspect Ownership Metadata
          │
          ▼
Inspect Synchronization State
          │
          ▼
Identify Root Cause
```

---

## Chapter 31 — RDSM Security Testing & Performance

### 安全测试体系和性能优化

| Section | 内容 |
|---|---|
| 31.1 | Unit Test |
| 31.2 | Integration Test |
| 31.3 | Negative Security Test |
| 31.4 | Fault Injection |
| 31.5 | SBI Interface Fuzzing |
| 31.6 | MPT Boundary Test |
| 31.7 | SMP Stress Test |
| 31.8 | Domain Lifecycle Stress Test |
| 31.9 | Context Switch Latency |
| 31.10 | MPT Update Overhead |
| 31.11 | Remote Shootdown Scalability |
| 31.12 | Lock Contention |
| 31.13 | Security vs Performance Trade-off |
| 31.14 | Regression Test Framework |

性能分析过程中有一条非常重要的原则：

**不能通过弱化 Security Invariant 来换取性能提升。**

例如，减少不必要的 Fence 是合理优化，但在权限撤销尚未完成时就向调用方报告成功，则可能改变接口的安全语义。

---

## Chapter 32 — Design and Implement a Complete RDSM

### 综合工程：从需求到完整 RDSM 实现

| Section | 内容 |
|---|---|
| 32.1 | System Requirements |
| 32.2 | Threat Model |
| 32.3 | High-level Architecture |
| 32.4 | Detailed Software Design |
| 32.5 | Domain Manager Implementation |
| 32.6 | Memory Ownership Implementation |
| 32.7 | MPT Manager Implementation |
| 32.8 | Context Switch Implementation |
| 32.9 | Multi-Hart Synchronization |
| 32.10 | Interrupt / Device Integration |
| 32.11 | OpenSBI Integration |
| 32.12 | OP-TEE Integration |
| 32.13 | Security Verification |
| 32.14 | Performance Evaluation |
| 32.15 | Upstream-oriented Patch Design |
| 32.16 | Architecture Review & Production Readiness |

最终不只是完成一个可以运行的 Demo，而是形成一套能够被审查、验证、维护和继续演进的软件设计。

### PART VIII 实践：Lab-08

**RDSM Security Validation Suite**

建立完整的 RDSM 测试框架。

| 测试场景 | 预期结果 |
|---|---|
| Linux 访问 OP-TEE Private Memory | Denied |
| OP-TEE 访问 RDSM Private Memory | Denied |
| 合法 Shared Memory Access | Allowed |
| Read-only Shared Memory Write | Denied |
| Revoked Page Access | Denied |
| Stale MPT Permission | 不得在撤销完成后继续生效 |
| SDID Reuse | 不得泄漏旧 Domain 权限 |
| Concurrent Ownership Transfer | 不得破坏 Ownership Invariant |
| Unauthorized SBI Request | Rejected |
| Unauthorized DMA Access | Denied |
| Hart Warm Boot | 正确恢复安全状态 |
| Domain Destruction | 资源安全回收 |
| Context Switch Failure | Fail-safe Recovery |

---

# 四、贯穿整个课程的实践工程

## Project: Mini-RDSM

我建议不要让这 32 个 Chapter 成为彼此独立的理论知识，而是从第一部分开始就逐渐构建一个 Mini-RDSM。

整个工程分为九个演进阶段。

| Version | 实现目标 | 技术重点 |
|---|---|---|
| v0.1 | 最小 M-mode Security Monitor | Trap、CSR、SBI |
| v0.2 | 两个静态 Supervisor Domain | Domain Descriptor |
| v0.3 | MPT-based Memory Isolation | SMMPT、Permission |
| v0.4 | 完整 Domain Context Switch | Assembly、CSR Context |
| v0.5 | Dynamic Memory Ownership | Assign、Revoke、Share |
| v0.6 | SMP-capable RDSM | IPI、Fence、Synchronization |
| v0.7 | System Resource Isolation | Interrupt、DMA、Device |
| v0.8 | Linux + OP-TEE Integration | End-to-end TEE |
| v1.0 | Validated Mini-RDSM | Security Test、Performance |

## 实践环境

建议采用三个层次的实验环境。

| 环境 | 主要用途 |
|---|---|
| WSL2 Ubuntu | 日常代码开发、编译、Unit Test |
| QEMU RV64 | Architecture 验证、GDB、Domain Switch、MPT |
| Palladium / ZeBu | 实际 SoC RTL、IO、Interrupt、平台集成验证 |

涉及的主要软件组件为：

```text
workspace/
├── opensbi/
├── qemu/
├── linux/
├── optee_os/
├── optee_client/
├── optee_test/
├── buildroot/
├── mini-rdsm/
├── rdsm-tests/
├── scripts/
└── docs/
```

实践工程初期优先依赖 QEMU 和开源工具链，避免在开发早期就被复杂的 SoC 仿真环境、编译依赖和硬件平台问题所限制。

---

# 五、课程的知识依赖关系

这套课程的 8 个 PART 并不是完全独立的，它们具有明确的知识依赖。

```text
PART I
Security Architecture & Threat Model
                 │
                 ▼
PART II
RDSM Core Software Architecture
                 │
         ┌───────┴────────┐
         ▼                ▼
PART III              PART IV
Memory Management     Context Switch
         │                │
         └───────┬────────┘
                 ▼
PART V
SMP & Synchronization
                 │
                 ▼
PART VI
System-level Resource Isolation
                 │
                 ▼
PART VII
OpenSBI + OP-TEE + CoVE
                 │
                 ▼
PART VIII
Security Verification & Engineering
```

特别是 PART III、PART IV 和 PART V，实际上构成 RDSM 的三个核心支柱。

| 核心支柱 | 要解决的问题 |
|---|---|
| Resource Ownership | 谁拥有资源？ |
| Execution Context | 当前是谁在使用资源？ |
| State Synchronization | 整个系统是否对这些状态具有一致的认知？ |

从软件架构的角度，如果真正掌握了这三个部分，就已经掌握了 RDSM 最核心的设计思想。

---

# 六、结合你的实际工作的学习优先级

考虑到你已经有 Arm TrustZone、TF-A、OP-TEE 移植经验，同时已经完成了 SMMPT 的系统学习，不需要再花大量时间重复基础的 Privileged Architecture 知识。

以下章节建议投入更多的精力。

| 优先级 | Chapter | 主题 |
|---|---|---|
| S | Chapter 09 | Physical Memory Ownership |
| S | Chapter 10 | MPT Management Subsystem |
| S | Chapter 11 | Dynamic Memory Delegation |
| S | Chapter 13 | Domain Execution Context |
| S | Chapter 15 | Domain Context Switch |
| S | Chapter 17 | Multi-Hart RDSM Architecture |
| S | Chapter 18 | MPT Synchronization & Fence |
| S | Chapter 19 | Concurrent Resource Management |
| S | Chapter 25 | OpenSBI Domain Framework |
| S | Chapter 26 | OpenSBI SMMPT Implementation |
| S | Chapter 27 | RDSM + OP-TEE |
| S | Chapter 29 | Security Invariants |
| A | Chapter 07 | Boot & Initialization |
| A | Chapter 20 | Hart Lifecycle |
| A | Chapter 22 | DMA & IO-MPT |
| A | Chapter 24 | RDSM + RSS |
| A | Chapter 28 | RDSM + CoVE |

这些章节不仅可以直接帮助你完成目前的 SMMPT 与 OP-TEE 集成工作，也能够进一步培养 Staff Engineer 层面的系统安全架构设计能力。

---

# 七、建议的学习周期

考虑到你已经具备相关技术基础，可以将整个课程安排为 **12 周，约 150～200 小时**。

| 阶段 | 学习内容 | 时间 |
|---|---|---|
| Week 01 | PART I：安全架构与设计思想 | 10～12 小时 |
| Week 02 | PART II：软件框架与启动 | 12～15 小时 |
| Week 03–04 | PART III：内存与 MPT 管理 | 25～35 小时 |
| Week 05–06 | PART IV：Domain Context Switch | 25～30 小时 |
| Week 07–08 | PART V：SMP 与同步 | 25～35 小时 |
| Week 09 | PART VI：系统级资源隔离 | 12～18 小时 |
| Week 10–11 | PART VII：社区源码与集成 | 25～35 小时 |
| Week 12 | PART VIII：验证与工程总结 | 15～20 小时 |

建议理论、源码、实践的时间分配为：

| 学习方式 | 时间占比 |
|---|---:|
| Architecture Theory | 25% |
| Source Code Analysis | 30% |
| Hands-on Implementation | 30% |
| Debugging & Verification | 15% |

上述时间是基于你现有技术基础制定的学习投入估算，并不是完成真实 SoC 集成的项目工期。如果需要自行移植尚未成熟的社区 Patch，实践周期可能明显增加。

---

# 八、每个 Chapter 的讲解方式

后续所有章节统一采用以下教学结构，保证课程具有连续性，而不是一系列零散的技术文章。

| 内容 | 目的 |
|---|---|
| 1. Motivation | 为什么需要这个机制 |
| 2. Problem Definition | 要解决什么本质问题 |
| 3. Design Philosophy | 设计理念与架构取舍 |
| 4. Architecture | 整体架构与组件关系 |
| 5. Specification | 对应的硬件规范与约束 |
| 6. Data Structure | 核心软件数据结构 |
| 7. Execution Flow | 完整运行时调用流程 |
| 8. Source Code | 真实社区代码或明确标注的参考实现 |
| 9. Security Analysis | 安全边界、并发问题与失效场景 |
| 10. Hands-on Lab | 可动手验证的实验 |
| 11. Chapter Summary | 提炼核心设计思想 |
| 12. Staff Engineer Questions | 考察理解、分析和设计能力 |

每个 Chapter 结束时提供 **10～15 道 Staff Engineer 级别的测试题**。

题目不会局限于死记硬背 CSR Bit Field、API Name 或 MPT Entry Format，而是更多采用架构设计题、源码分析题、并发问题分析题、故障定位题、安全不变量推导题和性能取舍题。

例如：

> 在一个 16-Hart 系统中，Linux Domain 正在多个 Hart 上运行。RDSM 需要将某个 4KB Physical Page 从 Linux Domain 转移给 OP-TEE Domain。在转移过程中，其他 Hart 可能正在进行 MPT Walk，也可能仍然缓存着旧的访问权限。
>
> 请设计一个完整的 Memory Ownership Transfer Protocol，说明其状态转换、锁机制、Fence、IPI、Acknowledgement、Linearization Point、错误处理，以及操作成功返回时必须成立的 Security Invariants。

这类题目比单纯询问 `MFENCE.PA` 的指令格式更有价值。

---

# 九、核心参考资料

后续课程将以规范和真实开源代码为主要依据。

| 参考资料 | 研究重点 |
|---|---|
| [RISC-V Supervisor Domains Specification](https://github.com/riscv/riscv-smmtt/blob/main/modules/ROOT/pages/intro.adoc?utm_source=chatgpt.com) | SDAP 整体安全架构 |
| [Smsd: Supervisor Domains](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) | CSR、SDID、MPT、Fence |
| [RISC-V Security Model](https://github.com/riscv/riscv-security-model/blob/main/specification/src/chapter3.adoc?utm_source=chatgpt.com) | Threat Model、Security Requirements |
| [OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md?utm_source=chatgpt.com) | 软件 Domain 管理机制 |
| [OpenSBI Domain Context Source Code](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain_context.c?utm_source=chatgpt.com) | Context Switch |
| [OpenSBI Smsd RFC v7](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak@oss.qualcomm.com/T/) | 社区 MPT 实现 |
| [QEMU Smsd Patch v9](https://lore-kernel.gnuweeb.org/qemu-devel/b6fc08c1dc93b0b4f50b68615518347888d99371.1797007500.git.zhiwei_liu@linux.alibaba.com/T/) | 硬件行为模型与测试 |
| [RISC-V OP-TEE Architecture](https://riscv.org/blog/towards-generic-risc-v-tee-ecosystem-with-penglai-and-op-tee/) | Dynamic Secure Domain |
| [OP-TEE OS Source Code](https://github.com/OP-TEE/optee_os?utm_source=chatgpt.com) | TEE 集成 |

正式进入源码级章节时，应固定各个项目的 Commit 和对应 Spec Revision，避免不同版本之间的接口、CSR 定义和 Fence 语义发生混淆。

---

# 十、完成课程后应该达到什么水平？

我希望这套课程最终能够使你完成以下五个层次的能力提升。

## Level 1 — Understand RDSM

能够解释 RDSM 为什么存在，理解其与 SMMPT、OpenSBI、OP-TEE、TSM、RSS 的关系。

## Level 2 — Analyze RDSM

能够阅读 OpenSBI 及相关社区实现，独立分析 Domain Initialization、MPT Management、Trap Entry 和 Context Switch 的完整调用链。

## Level 3 — Implement RDSM

能够独立实现最小 RDSM，完成 Domain Management、MPT Management、Memory Sharing 和 Context Switch。

## Level 4 — Design Production-oriented RDSM

能够为多 Hart Server SoC 设计可扩展的安全资源管理架构，处理 SMP、DMA、Interrupt、Power Management、Dynamic Memory 和异常恢复。

## Level 5 — Reason About RDSM Security

能够站在 Security Architect 和 Staff Engineer 的角度，分析一个 RDSM 实现是否真正满足其安全目标，并通过不变量、状态机、并发协议和测试结果建立正确性依据。

---

# 十一、整套课程最核心的思想

如果要用五个问题来概括整个 RDSM 技术体系，我认为就是：

```text
1. Who owns the resource?
   谁拥有资源？

2. Who is executing?
   当前正在执行的是谁？

3. Who is allowed to access the resource?
   谁被授权访问资源？

4. When does a security state transition become effective?
   安全状态转换何时真正生效？

5. How do we prove that the isolation is correct?
   如何证明隔离机制是正确的？
```

这五个问题将贯穿全部 32 个 Chapter。

尤其是第四个问题，它会将 SMMPT、MPT Cache、SDID、Memory Ordering、IPI、SMP、Atomic Operation 和 Domain Lifecycle 串联起来，也是从普通 Firmware Engineer 走向 System Security Architect 所必须掌握的思考方式。

**最终，我们学习的并不仅仅是 RDSM，而是如何利用 RISC-V 提供的硬件安全机制，设计一个具有明确安全边界、完整资源生命周期、可靠并发模型和可验证安全属性的可信系统软件。**
