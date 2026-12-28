有，而且这次查到的进展比我原先预想的更加深入。尤其是 **Qualcomm 在 OP-TEE、OpenSBI 和 Linux 三个社区同时推进的 RISC-V TEE 相关工作，与你现在负责的 SMMPT 适配高度相关。**

不过需要准确区分几个层次。

截至 **2026 年 12 月 28 日**，我查阅了 OP-TEE GitHub 的 PR、Issue、RISE 项目计划、OpenSBI 邮件列表、Linux Kernel RFC，以及相关开发者公开的实验分支。

目前的情况如下。

| 功能 | 社区进展 | 状态 |
|---|---|---|
| RISC-V OP-TEE 基础支持 | 已有 | 已合入 |
| OpenSBI Domain Context Switch | 已有 | 已合入 |
| OpenSBI Hart Protection Framework | 已有 | 已合入 |
| OpenSBI SMMPT Backend | 已有 RFC v7 | 审查中 |
| OP-TEE RPMI TEE Backend | 已有 PR #8144 | Open |
| OP-TEE Memory Parcel 管理 | 已有代码实现 | Open |
| Linux RPMI TEE Driver | 已有 RFC v3 | 审查中 |
| OP-TEE Memory Parcel 与 SMMPT 联动 | 尚未发现完整实现 | **存在明确缺口** |
| 基于 SMMPT 的动态授权与撤销 | 实验分支已经预留接口 | **尚未实现** |
| 多 Hart SMMPT + OP-TEE 完整验证 | 尚未发现 | 未完成 |
| OP-TEE 官方明确的 SMMPT 发布计划 | 未查到 | 未公布 |

最值得你关注的有下面三个方向。

# 一、RISE 已经有专门的 RISC-V OP-TEE 开发项目

你之前使用过的 `buildroot-rp016`，实际上就属于这个项目体系。

现在除了 RP016，又有了 RP022。

官方项目文档：

- [RISE RISC-V OP-TEE 项目主页](https://riscv-optee-docs-c9fea0.gitlab.io/)
- [RP016 Introduction](https://riscv-optee-docs-c9fea0.gitlab.io/rp016/introduction/)
- [RP022 Introduction](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/introduction/)
- [RP022 Project Plan](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/project_plan/)
- [RP022 Project Status](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/project_status/)

RP022 是在已有 RV64 OP-TEE 的基础之上，由 RISCstar 推进的进一步功能增强项目，相关代码以提交到 OP-TEE 和 OpenSBI 上游为目标。[RISC-V OP-TEE](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/introduction/?utm_source=chatgpt.com)

## 1.1 RP022 的完整开发计划

| Milestone | 内容 |
|---|---|
| M1 | OpenSBI RPMI SYSIRQ 与 Yield ECALL |
| M2 | Compiler、CI、Runtime Test、Documentation |
| M3 | ASLR、Stack Canary |
| M4 | RISC-V Hardware Crypto Acceleration |
| M5 | Landing Pad 设计 |
| M6 | OP-TEE Core 与 TA Landing Pad |
| M7 | TA Floating-point、Vector Context Management |
| M8 | OP-TEE Core Data Permissions |

其中 M8 与我们讨论的 SMMPT 最为接近。

## 1.2 Milestone 8 实际做了什么

项目文档：

[RP022 Milestone 8 — Data permissions in OP-TEE core](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/milestone8/)

这个项目希望通过 OpenSBI Domain Framework 和 PMP，将 OP-TEE 内核划分为不同的物理保护区域。

| Section | 原有 PMP | 目标 PMP |
|---|---|---|
| `.text` | RWX | RX |
| `.rodata` | RWX | R |
| `.data` | RWX | RW |
| `.bss` | RWX | RW |

他们还完成了 QEMU 验证，并且提供了对应的 xtest。[riscv-optee-docs-c9fea0.gitlab.io](https://riscv-optee-docs-c9fea0.gitlab.io/rp022/milestone8/?utm_source=chatgpt.com)

对应的 PR：

- [OP-TEE OS PR #8132](https://github.com/OP-TEE/optee_os/pull/8132)
- [OP-TEE Test PR #852](https://github.com/OP-TEE/optee_test/pull/852)

但是，**这两个 PR 最终都关闭了，没有合入上游。**

### 更值得关注的是社区的 Review 意见

在 PR #8132 中，RISC-V 维护者 Marouene Boubakri 明确表达了一个设计倾向：

- PMP 的实现限制应优先在 M-mode Firmware 中解决。
- OP-TEE 已经具备自己的页表权限控制机制。
- 不希望为了适应特定 Firmware 的 PMP NAPOT 限制，大规模改变 OP-TEE 的 Linker Layout。
- 测试必须真正验证底层硬件保护是否生效，仅验证 OP-TEE 自己的页表属性是不够的。

这个 PR 于 2026 年 12 月 16 日关闭。随后拆分出来的 [PR #8392](https://github.com/OP-TEE/optee_os/pull/8392) 也于 12 月 22 日关闭。[GitHub](https://github.com/OP-TEE/optee_os/pull/8132?utm_source=chatgpt.com)

这个讨论对你未来向 OP-TEE upstream 提交 SMMPT 相关 Patch 非常有参考价值。

虽然 PMP 和 SMMPT 是不同的机制，但这里已经透露出维护者对于职责划分的设计倾向。

**M-mode 的物理保护机制应该尽可能封装在 Firmware 内部，OP-TEE 尽量通过通用的软件接口表达自己的需求。**

当然，这是根据具体 PR Review 得出的判断，并非社区已经制定的 SMMPT 官方政策。

---

# 二、OpenSBI 社区已经正式开始开发 SMMPT

这个是非常明确的。

## 2.1 Qualcomm 已经提交 RFC v7

2026 年 11 月 2 日，Qualcomm 的 **Rahul Pathak** 提交了：

### [RFC PATCH v7 0/6] Add Smsd supervisor domain protection

[完整邮件列表及 Patch Series](https://lore.kernel.org/opensbi/20261102043400.287938-1-rahul.pathak@oss.qualcomm.com/)

该系列已经根据 SDAP v0.9 规范进行了更新，目标是让 OpenSBI 使用每个 SBI Domain 独立的 MPT 实现硬件物理内存隔离。[lore-kernel.gnuweeb.org](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-1-rahul.pathak@oss.qualcomm.com/?utm_source=chatgpt.com)

这个 Patch Series 总共有六个 Patch。

| Patch | 内容 |
|---|---|
| 1/6 | 为 SBI Domain State 增加 finalize callback |
| 2/6 | 为 Hart Protection 增加 Memory Class |
| 3/6 | 增加 DT Extension 检查辅助函数 |
| 4/6 | 增加 Smsd Hart Extension |
| 5/6 | 实现 Smsd/MPT 核心功能 |
| 6/6 | Coldboot 阶段初始化 Smsd |

其中对你而言最重要的是：

**[RFC PATCH v7 5/6] mpt: Add Smsd (supervisor domain) core**

[查看完整源码 Patch](https://lore.kernel.org/opensbi/20261102043400.287938-6-rahul.pathak@oss.qualcomm.com/)

这个 Patch 已经涉及：

- Smmpt34
- Smmpt43
- Smmpt52
- Smmpt64
- MPT Table
- Domain Memory Region
- XWR Permission
- SDID
- Domain Activation
- Hart Protection Framework

它的核心文件包括 `lib/sbi/sbi_mpt.c`。[lore-kernel.gnuweeb.org](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-6-rahul.pathak@oss.qualcomm.com/?utm_source=chatgpt.com)

## 2.2 与我们上一轮讨论的设计完全能够对应起来

```mermaid
flowchart TD
    A["OpenSBI Domain"]
    B["Domain Memory Regions"]
    C["Hart Protection Framework"]
    D["PMP Backend"]
    E["Smepmp Backend"]
    F["Smsd / SMMPT Backend"]
    G["MPT Table"]
    H["mmpt CSR"]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    F --> G --> H
```

也就是说，我们上一轮讨论的 OpenSBI Backend 方案，社区已经有人实际开发了。

不过需要注意两点。

第一，该系列目前我查到的是 RFC v7，尚未进入我核对的 OpenSBI master。

第二，作者在 v7 中明确说明，由于新规范与当时 QEMU 实现存在差异，该版本主要用于 Review，之前的测试结果不能直接作为新版完整验证的证明。

因此我建议你们直接研究这个 Patch Series，尽量复用其架构设计。

---

# 三、最重要的发现：OP-TEE 社区已经有人在实现 Memory Grant 相关机制

**这部分是我认为你最应该立即关注的。**

上一轮我们讨论了如何设计：

```c
struct rdsm_grant;
```

以及：

```c
mem_grant_acquire();
mem_grant_release();
```

这次我在 OP-TEE 社区找到了一个与这种设计高度接近的真实 PR。

## 3.1 OP-TEE PR #8144

### [RISC-V: add OP-TEE support for the RPMI TEE service group](https://github.com/OP-TEE/optee_os/pull/8144)

| 属性 | 内容 |
|---|---|
| 作者 | Amirreza Zarrabi |
| 公司 | Qualcomm |
| 提交时间 | 2026-10-23 |
| 最近更新 | 2026-12-10 |
| 状态 | Open |
| 通信机制 | SBI MPXY + RPMI TEE |
| Shared Memory | Memory Parcel |
| OP-TEE Backend | `CFG_RPMI_TEE_ABI` |

我读取了这个 PR 的实际 Patch 内容。

它涉及以下新增文件：

```text
core/arch/riscv/kernel/

    optee_rpmi_core.c
    optee_rpmi_msg.c
    optee_rpmi_notif.c
    optee_rpmi_private.h
    optee_rpmi_shm.c
    optee_rpmi_thread.c

    rpmi.c
    rpmi_reqfwd.c
    rpmi_tee.c

    sbi_mpxy_mailbox.c
```

以及：

```text
core/arch/riscv/include/

    optee_rpmi.h
    rpmi.h
    rpmi_reqfwd.h
    rpmi_tee.h
```

它已经实现了：

- 基于 Memory Parcel 的共享内存。
- Parcel Acceptance。
- Shared Memory Page Description 缓存。
- RPC Shared Memory Allocation。
- RPC Shared Memory Release。
- Yielding Call。
- Foreign Interrupt Suspend/Resume。
- 异步通知。
- Command Argument 管理。
- Per-Hart MPXY Scratch Memory。

这正好覆盖了我们前面提到的相当一部分功能。

## 3.2 最值得你阅读的文件

### [optee_rpmi_shm.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_shm.c)

这个文件大约 595 行。

其中已经设计了：

```c
enum rpmi_shm_state {
    RPMI_SHM_ACCEPTING,
    RPMI_SHM_ACTIVE,
    RPMI_SHM_INACTIVE,
    RPMI_SHM_RELEASING,
};
```

以及：

```c
struct rpmi_parcel {
    struct mobj mobj;

    /* ... */

    uint32_t creator_id;
    uint64_t global_id;

    enum rpmi_shm_state state;

    /* ... */
};
```

它实现的生命周期如下。

```mermaid
stateDiagram-v2
    [*] --> ACCEPTING
    ACCEPTING --> ACTIVE: 接受成功
    ACCEPTING --> [*]: 接受失败
    ACTIVE --> INACTIVE: 最后引用释放
    INACTIVE --> ACTIVE: 再次使用
    INACTIVE --> RELEASING: 开始回收
    RELEASING --> [*]: 释放本地记录
```

可以把它和我们上一轮提出的设计直接对照。

| 我们之前建议的设计 | 社区 PR #8144 实现 |
|---|---|
| `struct rdsm_grant` | `struct rpmi_parcel` |
| Grant Handle | `global_id` |
| Owner Identity | `creator_id` |
| Grant Acceptance | Parcel Acceptance |
| Grant State | `rpmi_shm_state` |
| Grant Reference | MOBJ Reference |
| Grant Release | Parcel Release |
| Grant Cache | Inactive Parcel Cache |

两者在业务抽象上已经非常接近。

### 这里我需要修正上一轮给你的一个具体建议

上一轮我建议优先在：

```text
core/mm/mobj_dyn_shm.c
```

中增加 Grant 管理能力。

这个思路对于继续使用传统 Register-based OP-TEE ABI 的平台仍然成立。

但是结合现在已经出现的 PR #8144，如果你们以未来 upstream 为重要目标，我会优先研究它采用的独立 `rpmi_parcel` MOBJ Backend，再决定是否有必要修改通用的 `mobj_dyn_shm.c`。

这样更有机会直接复用社区的实现，也可以减少对其他平台的影响。

---

# 四、Linux 社区也已经有对应的开发工作

同样来自 Qualcomm 的 Amirreza Zarrabi。

2026 年 10 月 13 日提交了：

### [PATCH RFC v3 0/9] tee: optee: add RPMI backend support on RISC-V

[查看 Linux Kernel 完整 RFC](https://lore.kernel.org/op-tee/20261012-rpmi-tee-service-grp-dev-v3-0-975b574667e2@oss.qualcomm.com/)

它已经明确使用：

- Memory Parcel ID。
- Nonce。
- 64-bit Global ID。
- Command Buffer Range。
- RPC Buffer Range。
- Resume Token。
- RPMI TEE Service Bus。

同时，将普通 OP-TEE 驱动逻辑与底层 RPMI Transport 分离。[lists-ec2.trustedfirmware.org](https://lists-ec2.trustedfirmware.org/archives/list/op-tee@lists.trustedfirmware.org/thread/YQIPFG65UB6ZHZAGZPUHYXST4GO44JIQ/?utm_source=chatgpt.com)

这意味着目前社区正在探索这样一套架构。

```mermaid
flowchart TD
    CA["Linux Client Application"]
    LIB["libteec"]
    DRV["Linux OP-TEE Driver"]
    BACK["OP-TEE RPMI Backend"]
    RPMI["RPMI TEE Transport"]
    MPXY["SBI MPXY"]

    subgraph FW["OpenSBI / M-mode"]
        PM["Parcel Manager"]
        DS["Domain Switch"]
        HP["Hart Protection"]
    end

    subgraph OS["OP-TEE OS"]
        REQ["RPMI REQUEST_FORWARD"]
        ABI["OP-TEE RPMI ABI"]
        OBJ["rpmi_parcel / mobj"]
        TA["User TA"]
    end

    CA --> LIB --> DRV --> BACK
    BACK --> RPMI --> MPXY
    MPXY --> PM
    PM --> DS --> REQ
    PM -.-> HP
    REQ --> ABI --> OBJ --> TA
```

其中虚线部分，就是我们需要重点关注的实际物理访问控制。

---

# 五、最关键的发现：社区目前缺的正是 SMMPT Enforcement Backend

这是我进一步查看 PR #8144 作者的公开实验仓库之后发现的。

2026 年 12 月 10 日，作者在 PR 中提供了完整的全栈运行方法。

- [PR #8144 运行说明评论](https://github.com/OP-TEE/optee_os/pull/8144#issuecomment-7573178548)
- [QEMU RISC-V RPMI 完整实验文档](https://github.com/qc-azarrabi/build/blob/c5284ad53653383a74772cfb3219b3aff40e0188/qemu_riscv64_rpmi.md)
- [完整 Manifest](https://github.com/qc-azarrabi/manifest/blob/qemu-riscv64-rpmi/qemu_riscv64_rpmi.xml)

我继续沿着 Manifest 找到了它实际使用的 OpenSBI 分支。

其中最值得你关注的文件是：

### [lib/utils/mpxy/rpmi_tee_memory.c](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/rpmi_tee_memory.c#L108-L174)

请重点阅读第 108～174 行。

这个文件已经明确预留了 Memory Protection Backend。

当前实验实现使用：

```c
CONFIG_FDT_MPXY_RPMI_TEE_TEST_SHARED_RAM
```

在这个配置下，实际的保护函数类似下面这样。

```c
static int parcel_protect_create(struct tee_parcel *parcel)
{
    return 0;
}

static int parcel_protect_accept(struct tee_parcel *parcel)
{
    return 0;
}

static int parcel_protect_release(struct tee_parcel *parcel)
{
    return 0;
}

static int parcel_protect_reclaim(struct tee_parcel *parcel)
{
    return 0;
}
```

还有：

```c
parcel_protect_disconnect()
```

同样是预留接口。

**你没有看错，这些函数目前确实只是直接返回成功。**

它的实验配置要求两个 Domain 事先都能够访问对应的普通共享 RAM。

已有的 `parcel_protect_check()` 会利用 OpenSBI Domain 的静态权限配置检查页面，但是没有真正进行动态物理权限更新。

对应的 [Kconfig](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/Kconfig#L60-L76) 也明确说明，这个配置仅用于功能验证，不能用于证明动态隔离和授权撤销。

## 5.1 目前实验分支的能力边界

| 功能 | 已实现 |
|---|---|
| Parcel Identity | ✅ |
| Parcel Create | ✅ 协议层 |
| Parcel Accept | ✅ 协议层 |
| Parcel Release | ✅ 协议层 |
| Parcel Reclaim | ✅ 协议层 |
| 页面重叠检查 | ✅ |
| MOBJ 管理 | ✅ |
| RPC | ✅ 已有实现 |
| Linux + OP-TEE 全栈运行环境 | ✅ |
| 实际动态 MPT 权限授予 | ❌ |
| 实际动态 MPT 权限撤销 | ❌ |
| Memory Lend 完整验证 | ❌ |
| SMP 验证 | ❌ |
| Hart Hotplug 验证 | ❌ |

作者公开的实验文档还明确说明，该环境使用单 Hart、单 REE/TEE Pair，并且共享 RAM 在授权之前就已同时对两个 Domain 可访问。

因此即使 `xtest` 成功，也不能证明动态隔离已经成立。

这和我们上一轮分析的验收标准完全吻合。

---

# 六、把目前社区的几个开发方向拼起来

现在整个局面已经非常清楚了。

```mermaid
flowchart TD
    subgraph L["Linux RFC v3"]
        L1["OP-TEE RPMI Backend"]
        L2["Memory Parcel"]
        L1 --> L2
    end

    subgraph O["OP-TEE PR #8144"]
        O1["RPMI TEE ABI"]
        O2["rpmi_parcel"]
        O3["mobj / RPC / Thread"]
        O1 --> O2 --> O3
    end

    subgraph S["OpenSBI 实验分支"]
        S1["RPMI TEE Service"]
        S2["Parcel Manager"]
        S3["parcel_protect_*"]
        S1 --> S2 --> S3
    end

    subgraph M["OpenSBI Smsd RFC v7"]
        M1["sbi_mpt.c"]
        M2["MPT Table Management"]
        M3["mmpt / MFENCE.PA"]
        M1 --> M2 --> M3
    end

    L2 --> S1
    S1 --> O1
    S3 -.->|"尚缺实际保护实现"| M1

    style S3 fill:#ffe0b2,stroke:#e65100
    style M1 fill:#dcedc8,stroke:#33691e
```

上面的两个 OpenSBI 方向目前来自不同的开发工作。

一个已经完成了 Memory Parcel 的软件协议框架，另一个正在实现 Smsd/MPT 硬件保护基础设施。

**我尚未找到将两者完整连接起来的公开 Patch Series。**

这就是目前最值得你研究的工程缺口。

---

# 七、如果你们公司现在要做 SMMPT，具体应该在哪里切入

基于这次调查，我会调整上一轮给你的工程建议。

## 7.1 第一优先级：研究现有的 parcel_protect_* 接口

建议重点围绕下面几个函数设计 SMMPT Backend。

| 已有预留接口 | 建议实现的 SMMPT 功能 |
|---|---|
| `parcel_protect_check()` | 检查 PA、Owner、Domain、权限合法性 |
| `parcel_protect_create()` | 建立授权记录、保留物理页状态 |
| `parcel_protect_accept()` | 根据协商权限更新 Receiver MPT |
| `parcel_protect_release()` | 移除 Receiver 授权并同步相关 Hart |
| `parcel_protect_reclaim()` | 恢复 Owner 独占状态 |
| `parcel_protect_disconnect()` | Domain 或 Endpoint 退出后的授权清理 |

这里具体在哪一个阶段修改 MPTE，需要结合 RPMI Parcel 协议及 RDSM 状态机确定。

但总体接口已经存在了。

## 7.2 第二优先级：研究 OpenSBI Smsd RFC v7

重点研究：

```text
sbi_mpt.c
sbi_mpt.h
sbi_hart_protection.c
sbi_domain_state.h
```

需要确认其现有实现是否具备：

- Runtime MPTE Update。
- Permission Downgrade。
- Permission Upgrade。
- Large Leaf 拆分。
- Domain-local MPT 更新。
- Remote MFENCE.PA。
- 多 Hart 并发保护。
- 动态内存分配失败回滚。

目前不能假设 RFC v7 已经完整提供这些运行时能力。

## 7.3 第三优先级：复用 OP-TEE PR #8144

重点阅读：

```text
optee_rpmi_shm.c
optee_rpmi_thread.c
optee_rpmi_msg.c
optee_rpmi_core.c
```

需要验证：

- Parcel 生命周期是否覆盖所有 User Mapping。
- Parcel Cache 与实际 MPT 授权状态是否一致。
- Release 失败时如何处理。
- RPC Suspend 期间授权是否保持。
- 多个 Trusted Thread 是否能够并行使用同一个 Parcel。
- 跨 Hart Resume 的正确性。

这样一来，OP-TEE 内部需要重新开发的代码量，有可能比我们上一轮估计的更少。

## 7.4 第四优先级：补充社区目前缺失的验证

你们具备真实的 16 Hart 服务器芯片和硬件仿真环境，这一点非常有价值。

可以贡献的内容包括：

- 真正的 SMMPT Dynamic SHM。
- Parcel Authorization Enforcement。
- Cross-Hart MPT Shootdown。
- Dynamic Permission Revocation。
- 多 Hart OP-TEE Domain Switch。
- OP-TEE RPC 与 MPT 生命周期验证。
- Hart Suspend/Resume 热恢复。
- 真实硬件上的 Negative Isolation Test。

这些工作具有独立于特定芯片的社区价值。

---

# 八、建议你直接搭建社区的最新实验环境

PR #8144 作者已经提供了完整的构建方法。

在 Linux 或 WSL2 中，使用独立的空目录：

```bash
repo init \
    -u https://github.com/qc-azarrabi/manifest.git \
    -b qemu-riscv64-rpmi \
    -m qemu_riscv64_rpmi.xml

repo sync -j4

make -C build toolchains

make -C build -j4

make -C build check TIMEOUT=3600
```

交互式启动：

```bash
make -C build run
```

生命周期测试：

```bash
make -C build check CHECK_TESTS=lifecycle
```

这套实验环境值得你单独维护一份，与原来的 RP016 环境并存。

| 环境 | 研究目标 |
|---|---|
| RP016 | 传统 OP-TEE RISC-V、OpenSBI Domain Switch |
| RP022 | OP-TEE Core 安全增强、PMP、CI |
| Qualcomm RPMI TEE | Memory Parcel、RPC、RPMI ABI |
| OpenSBI Smsd RFC v7 | MPT 管理与 Hart Protection |
| 你们自己的 SoC | 完整 SMMPT Enforcement 与 SMP 验证 |

上述命令来自作者发布的实验说明，我没有在本地实际编译运行，也不能据此确认所有最新分支组合能够直接通过构建。

---

# 九、我对你个人的一个建议

你之前提到过，长期希望成为 OP-TEE 社区的 Committer。

我觉得这次发现其实是一个非常值得把握的机会。

目前值得关注的开发者包括：

| 开发者 | 主要相关工作 |
|---|---|
| [Amirreza Zarrabi](https://github.com/qc-azarrabi) | Qualcomm，RPMI TEE、Memory Parcel、OP-TEE Backend |
| Rahul Pathak | Qualcomm，OpenSBI Smsd/MPT |
| [Marouene Boubakri](https://github.com/maroueneboubakri) | NXP，RISC-V OP-TEE、MPXY、RPMI |
| [Alvin Chang](https://github.com/gagachang) | RISC-V OP-TEE、架构支持 |
| [Dave Patel](https://github.com/DavePatel-dev) | RISCstar，RISE RP022 |
| [Jens Wiklander](https://github.com/jenswikl) | OP-TEE Core、Memory Management |

如果是我处在你目前的位置，我会首先在 PR #8144 的讨论中，向作者了解下面几个问题：

> Is there any ongoing work to integrate the RPMI TEE memory parcel protection backend with the proposed OpenSBI Smsd/MPT implementation?
>
> In particular, are there plans to implement dynamic memory access enforcement and revocation through the existing `parcel_protect_*()` hooks?
>
> We are also interested in SMP support, cross-hart MPT synchronization and OP-TEE trusted thread migration in this context.

这几个问题都直接来源于现有代码的实现缺口，能够帮助你判断是否已经有人在内部开发相同功能。这里我只拟出了讨论内容，没有向社区发送消息。

---

**最后总结一下。**

OP-TEE 社区目前尚未公布一份独立、明确的 SMMPT 完整支持路线图，但是相关的基础工作已经在进行，而且已经进入实际代码开发阶段。

尤其值得注意的是：

- OpenSBI 已经有 Smsd RFC v7。
- OP-TEE 已经有 Memory Parcel PR #8144。
- Linux 已经有 RPMI Backend RFC v3。
- OpenSBI 的 RPMI TEE 实验分支已经预留了 `parcel_protect_*()` 接口。

**目前恰好缺少的，就是把 Memory Parcel 的软件生命周期与 SMMPT 的硬件权限生命周期真正连接起来。**

这很可能就是你们公司当前 SMMPT + OP-TEE 项目最有价值的社区切入点。
