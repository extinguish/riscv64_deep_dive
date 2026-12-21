# RISC-V RDSM Deep Dive

# Chapter 11 — Dynamic Memory Assignment & Delegation

## 动态物理内存分配和跨 Domain 转移

---

| 项目 | 内容 |
|---|---|
| 所属部分 | PART III — Physical Memory & MPT Management |
| 本章主题 | Dynamic Memory Assignment & Delegation |
| 核心目标 | 设计可撤销、可验证、失败后仍维持隔离的物理内存生命周期 |
| 前置知识 | Chapter 09 的 Ownership Database、Chapter 10 的 MPT Map / Protect / Unmap、Hart-local SDID |
| 源码研究 | OpenSBI Domain Context、Smsd RFC v7 的 MPT 操作、OP-TEE Core 的 SHM 模型 |
| 实践项目 | Lab-03 的 Mini-RDSM 物理页捐赠、借用、共享与回收 |
| 学习难度 | ★★★★★ |
| 重要程度 | ★★★★★ |

假设 Linux Domain 目前拥有物理页 `P`，OP-TEE Domain 希望将它加入自己的 Private Memory Pool。RDSM 收到请求后，需要回答三个问题。

1. 谁授权这次转移？
2. RDSM 在哪一刻能确认 Linux 的 CPU、设备及固件服务均已失去旧访问能力？
3. OP-TEE 第一次使用 `P` 时，RDSM 如何证明页内容和访问权限已经达到交付条件？

```text
Linux private P
     │
     ▼
授权并预留 P，关闭新增授权入口
     │
     ▼
撤销旧 CPU / DMA / 固件访问，取得完成证明
     │
     ▼
清零并同步结果
     │
     ▼
提交 Owner = OP-TEE，保持目标访问入口关闭
     │
     ▼
安装并同步目标权限，原子发布交付结果
     │
     ▼
OP-TEE private P
```

全文用 Linux 和 OP-TEE 作为两个相互隔离的 Supervisor Domain，以一套 Mini-RDSM 参考协议说明上述过程。`Donate`、`Delegate`、`Lend`、`Share` 和 `Reclaim` 的接口语义由本文定义。SDAP/Smsd 提供 Domain 访问检查及同步原语，IOMMU 和 SoC 的 DMA 完成语义按实际平台验证。OpenSBI RFC v7 用于阅读 MPT 后端的实现切面。 [SDAP Introduction](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html) · [Smsd 开发版规范](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) · [OpenSBI Smsd RFC v7](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

## 本章参考系统

| 对象 | 约定 |
|---|---|
| `D_L`、`D_T`、`D_M` | Linux、OP-TEE、独立管理 Domain 的软件身份，身份包含世代号 |
| `H0`、`H1`、`H2` | `H0` 协调转移，`H1` 可运行 Linux，`H2` 可运行 OP-TEE |
| `P` | `[0x8800_0000, 0x8800_1000)`，教学平台中的普通 4 KiB RAM |
| `Q` | `P` 的相邻页，属于 Linux，用于验证调整 MPT 后附近权限一致 |
| `Dev_L` | 可选的 Linux DMA 主体，由可信平台层控制访问路径、隔离和排空 |
| `RDSM` | 可信 M-mode 固件，独占修改 Owner、Grant、MPT 及受保护的事务记录 |

本文中 `PA` 表示 RDSM 用于管理的物理资源地址。第一版教学平台为普通 DRAM 使用统一的物理地址视图。设备 IOVA 由 I/O 后端转换，平台若提供多个能到达同一存储单元的物理路径，需要在登记时归一化或将这些区域排除出转移池。可信固件在实施授权、清零和调试读写时，也按同一资源对象获取受限引用。

安全分析假设 RDSM 与隔离硬件可信，Linux 和 OP-TEE 可以独立犯错。它保护交付之后的数据机密性和完整性。各 Domain 已经复制的数据、微架构侧信道和物理攻击属于独立的安全问题。

| 术语 | 本章使用方式 |
|---|---|
| `Owner` | 对物理资源承担管理权和生命周期责任的软件身份 |
| `Grant` | RDSM 记录的、给指定访问主体的范围与权限 |
| `Effective Access` | 某条实际 CPU、DMA 或固件服务路径当前可用的访问能力 |
| `Authority` | 有资格提出、接受、撤销或回收授权的主体和规则 |
| `Generation` | 区分 Domain、物理内存对象或上下文不同生命周期的标识，按对象分别维护 |
| `Epoch` | 某保护上下文的一次发布和同步版本，可绑定远端完成证明 |

---

# 11.1 Static Assignment vs Dynamic Assignment

## 11.1.1 静态分配的起点

最早的双 Domain 平台可以在启动时划分 DRAM。

```text
Physical DRAM
┌──────────────────────┬──────────────────────┬──────────────────┐
│ Linux Private        │ OP-TEE Private       │ RDSM Reserved    │
│ Linux allocator      │ Secure allocator     │ Firmware / MPT   │
└──────────────────────┴──────────────────────┴──────────────────┘
```

可信启动固件解析资源布局，检查重叠并建立初始 Owner，安装各 Domain 的保护配置，然后才启动相应的 Supervisor。Linux 可以在自己的私有区做动态页分配，OP-TEE 可以在自己的私有区建立 TA 映射。只要这些操作都局限在原来的资源边界内，RDSM 中的 Ownership 可以保持静态。

一个例子是 OP-TEE 在自己的池中为 TA 分配栈。这个动作改变 OP-TEE 内部的页使用情况和 VA 映射，RDSM 仍然看到 `Owner = D_T`。如果 OP-TEE 要求从 Linux 私有池增加容量，RDSM 才需要处理新的跨域分配事务。

## 11.1.2 动态分配带来的自由度和责任

| 维度 | Static Assignment | Dynamic Assignment |
|---|---|---|
| 决策时机 | 启动时根据可信布局 | 运行时根据策略和资源状态 |
| 容量 | 各 Domain 按峰值或配额预留 | 可从可信池分配，也可跨 Domain 转移 |
| 最小管理单位 | 适合连续区间，按平台约束选择 | 受保护机制最小粒度、页元数据及后端能力约束 |
| 一致性 | 重点验证初始安装和启动门槛 | 还要验证权限变更、并发、回收和失败恢复 |
| 内存开销 | 区间描述和静态保护表 | 页元数据、Grant、事务记录、动态 MPT 表 |
| 时延 | 大部分保护配置发生在启动时 | 分配关键路径包含阻断、同步、清零和发布 |
| 可用性约束 | 固定切分可能造成域内内存紧张 | 系统需限制未完成转移和隔离页的占用 |

动态分配有两个主要入口。

```text
RDSM-owned clean pool -> assign to OP-TEE
Linux-owned private P -> donate to OP-TEE
```

可信池的 `FreeClean` 状态已经携带旧访问终止和内容处理的证明。跨域转移需要在当前事务中建立这些证明。两条路径都需要目标 Domain 存活、配额足够和目标保护配置就绪。

## 11.1.3 把动态分配限制在明确的资源池

本章选取一段 DRAM 作为 `transfer_pool`。每个可转移页都预先登记，记录它所属的 NUMA 节点、内存类型和全部访问路径。使用连续地址范围只是接口形状，RDSM 仍逐页或按覆盖区间验证资格。

| 资源 | 第一版设计 |
|---|---|
| 已登记、普通、可清零的 DRAM | 支持 |
| RDSM Image、Stack、Heap、Ownership Database、MPT Page | 保留资源，拒绝转移 |
| 普通域的启动关键页、正在使用的可信控制页 | 有可信 Pin 时拒绝，直到引用释放 |
| MMIO、设备队列和固件保留区 | 由相应设备或平台管理协议处理 |
| DMA 可见的 RAM | 仅纳入平台可以完整证明阻断、撤销和排空的范围 |
| 含物理别名、硬件坏页或属性不一致的 RAM | 仅在平台能给出统一资源身份及处理方案时接纳 |

一个 128 GiB 平台按 4 KiB 粒度有 33,554,432 页。即使每页只用 32 B 元数据，常驻表也要 1 GiB。若首期只有 256 MiB 需要动态转移，等大的记录约为 2 MiB。受控池可以显著降低内存与验证成本。后续扩展可使用区间压缩与稀疏索引，但冲突检测仍要覆盖物理资源的重叠范围。

## 11.1.4 OS 准备与 RDSM 授权的边界

Linux 的配合可以包含从 Buddy Allocator 移出页、解除用户映射、注销设备 buffer 和迁移页内容。合作的 Linux 借此避免正常工作负载发现页突然不可用。

RDSM 的安全决策依赖自己的 Owner、授权和资源状态。Linux 的准备完成通知不能作为 CPU 或 DMA 撤销的完成证明。相反，当平台无法提供受信任的 DMA 证据时，即使 Linux 返回成功，RDSM 也只能把相关页留在原域或隔离状态。

---

# 11.2 Memory Donation

## 11.2.1 Donation 的生命周期语义

Donation 将资源的管理权永久交给接收域，直到新 Owner 另行发起合法的资源变更。

| 时刻 | Owner | Linux 权限 | OP-TEE 权限 | 可发起下一次转移者 |
|---|---|---|---|---|
| 转移前 | `D_L` | `RW` | 无 | Linux，受平台策略约束 |
| 撤销并同步后 | `D_L`，事务占用 | 无 | 无 | 原事务协调器 |
| Owner 已提交 | `D_T`，待交付 | 无 | 尚未对外可达 | 原事务协调器 |
| 交付完成 | `D_T` | 无 | `RW` | OP-TEE，受平台策略约束 |

Linux 无权凭旧 Donation Handle 自动取回 `P`。OP-TEE 可以在策略允许时把 `P` 返还可信池，或者授权一次新的 Donation 给 Linux。两者都要使用当前 Ownership 和一套新的交付证据。

## 11.2.2 Offer、Accept 与调用者身份

本章用两阶段授权表示接收方同意。也可以由可信管理策略为指定接收池预先授权容量，这时接收配额和生命周期检查仍参与提交。

```text
Linux                    RDSM                           OP-TEE
  │                        │                               │
  ├─ offer(P, D_T, RW) ────►│                               │
  │◄── offer_handle ───────┤                               │
  │                        │◄── accept(offer_handle) ──────┤
  │                        ├── validate and reserve ───┐   │
  │                        │◄─ execute transaction ────┘   │
  │                        ├── delivered(P, generation) ─►│
```

`offer()` 成功只表示注册了有时限的意向。RDSM 在处理 `accept()` 时重新验证 Owner、源和目标身份、页世代、授权上限、接收配额及页是否空闲。过期或取消的 Offer 不再能进入 `Reserved`。一旦事务进入保护修改阶段，取消请求须通过 11.11 的恢复规则处理。

调用者由可信 Trap 上下文中的当前软件 Domain 确定。请求中的 `target_domain` 表示目的地。一次 Offer 应绑定源和目标软件 Domain 及其世代、资源范围及世代、权限上限、操作类型和过期时间。应用侧传来的索引由服务端解析，不能作为 Owner 的证明。

## 11.2.3 为什么接收方需要清零页

OP-TEE 私有池需要整页初始化和明确的内容来源。清零同时保护旧 Owner 的残留内容，并为接收方提供确定的初始状态。若业务需要保留内容，例如加载来自 Linux 的配置，可通过 Chapter 12 的共享缓冲区传输，由 OP-TEE 校验后复制到私有页。

Donation 的输入是物理资源能力。用 Donation 作为消息传输机制会把“哪些字节可以公开、以何种格式校验、谁还能修改数据”等额外语义混入资源事务。

## 11.2.4 从 Linux 到 OP-TEE 的完整责任交接

```text
Linux allocator relinquishes intended use
                  │
                  ▼
RDSM revokes and synchronizes old access
                  │
                  ▼
RDSM sanitizes and changes Owner
                  │
                  ▼
RDSM publishes usable private memory
                  │
                  ▼
OP-TEE imports range into its allocator
```

OP-TEE 在收到完成回执后才登记私有页并建立自己的 VA 映射。回执丢失时，OP-TEE 可以查询同一事务的最终结果。事务标识与接收 Owner 的资源世代共同约束重试，避免重复导入同一个页。

---

# 11.3 Memory Delegation

## 11.3.1 委派改变谁可以管理资源

本章把 `Delegation` 定义为管理权限委派。Owner 保留最终生命周期控制，受托方在明确范围内行使某些管理权。受托方是否拥有数据读写权限，由单独的 Grant 决定。

```text
Owner: Linux
  │
  └─ delegate to Manager D_M
        ├─ Scope: pages in pool A
        ├─ Allowed operations: create/revoke read-only share
        ├─ Allowed recipients: explicitly permitted domains
        ├─ Max permission: R
        └─ Expiry and revocation rule
```

例如 Linux 把一组只读资源的发布职责委派给可信管理 Domain `D_M`。`D_M` 可以为 OP-TEE 创建经批准的 `R` Grant。`D_M` 需要单独的 Grant 才能读该内存，也无权将它升级为 `RW`、捐出资源或将委派继续传给其他 Domain，除非根策略明确授予这些能力。

## 11.3.2 三层权力的关系

| 层次 | 代表字段 | 允许的决策 |
|---|---|---|
| Ownership | `owner_ref` | 决定生命周期内的资源管理权，受平台策略限制 |
| Delegation | `authority_record` | 在指定范围、操作和接收白名单内代理决定 |
| Permission | `grant_record` | 对特定 CPU、DMA 或固件服务开放 `R/W/X` |

一个最小的委派记录可采用下面的结构。

```text
Delegation {
    handle, generation
    owner_ref, delegate_ref
    resource_set, resource_generation
    allowed_operations, allowed_recipients
    permission_ceiling, expiry
    parent_handle (optional)
    state: ACTIVE | REVOKING | EXPIRED
}
```

建议从一层委派开始。启用子委派时，所有子记录的范围、操作和期限都必须由祖先链约束，并在每次使用时检查资源世代与祖先有效性。一个事务使用委派权限时，需要持有该代记录的引用，并在真正发布前完成生命周期仲裁。

## 11.3.3 撤销委派时处理既有 Grant

撤销策略需要同时说明两件事。

1. 何时停止派生新 Grant。
2. 已派生 Grant 是否随委派终止，对应的完成条件是什么。

本章采用级联撤销。RDSM 首先关闭授权入口，将委派标为 `REVOKING`。然后收集归属这条委派的 Grant，运行统一撤销协议。等所有派生 Grant 完成同步后，再返回撤销成功。委派到期也走同样路径。时钟到达期限可阻止新请求，已经安装的权限由后端实际撤除。

允许已有 Grant 独立存续的系统需要把它们显式提升为受根策略授权的 Grant，并明确新的回收责任。两种策略对应不同的 API 后置条件。

## 11.3.4 审查规范名词时先看对象的生命周期

不同架构文档可能用 `delegation` 表示页面进入另一个安全状态。阅读源码或 ABI 时，应记录该操作更新的资源状态、管理者、访问主体和回收条件，再映射到本章的术语。这样才能在接口评审时识别跨层翻译的歧义。

---

# 11.4 Memory Lending

## 11.4.1 独占借用

`Lend` 的语义是 Owner 保留管理权，把一段时间内的访问权交给 Borrower。独占借用期间，Owner 所属的 CPU、设备和受托服务也受借用权限约束。

```text
PRIVATE(D_L)
    │
    │ revoke D_L access, synchronize, prepare contents
    ▼
LENT(owner=D_L, borrower=D_T, grant=RW)
    │
    │ revoke D_T access, synchronize, sanitize for D_L
    ▼
PRIVATE(D_L)
```

| 字段 | 借用前 | 借用期间 |
|---|---|---|
| Owner | Linux | Linux |
| 访问主体 | Linux | OP-TEE |
| 借用期限 | 无 | 保护记录中的 Lease Policy |
| OP-TEE 再转移权限 | 无 | 默认无 |
| 回收发起权 | 无借用关系 | Linux 或可信管理服务，按协议执行 |

如果业务要求 Linux 同时保有读权限，应用 11.5 的 Sharing 模型表达两边同时访问。

## 11.4.2 从借用到期到访问终止

Lease 到期时，启动 `RECLAIM` 可以阻止新接收或续约请求。借用者真正失去访问权依赖保护表更新、同步与在途访问排空。

```text
lease expires -> reclaim requested -> access revoked -> lease closed
```

如果产品要求“从某个绝对时间起 Borrower 一定无法访问”，需要硬件定时权限机制，或能证明撤销延迟上界且提前执行的调度方案。仅由 RDSM 接收一个普通定时事件，能够承诺的是进入回收流程。

## 11.4.3 借出和归还时分别定义内容策略

一个借出的空白 Scratch Buffer 可以双向清零。若借用者需要把计算结果写回原 Owner，则需把返回结果视作经过明确许可的跨域输出，约定字节范围、格式、完成顺序和剩余字节的清理责任。第一版 Mini-RDSM 选整页双向清零，业务消息使用共享缓冲区。

对于同一个 `P`，旧 Borrower 的 Grant 一经回收就关闭。重借时生成新 Grant 世代。回执与 Return 请求只对匹配世代的 Lease 有效。

## 11.4.4 Borrower 销毁的含义

Borrower 退出是触发回收的事件。Domain Manager 必须先保证这个软件身份已经无法重新进入旧执行上下文，再由 RDSM 处理其 CPU、DMA 和服务引用。页面归还条件与正常回收相同。未完成的 Borrower 引用延长所属设备上下文、保护表或事务日志的生命周期。

---

# 11.5 Memory Sharing

## 11.5.1 同时访问与非对称权限

Sharing 允许多个 Domain 同时访问同一物理资源。通常由一个 Owner 管理生命周期，每个参与者持有独立 Grant。

| 主体 | 角色 | 权限 | 说明 |
|---|---|---|---|
| Linux CPU | Owner | `RW` | 写入消息请求 |
| OP-TEE CPU | Reader | `R` | 读取请求并校验格式和内容 |
| `Dev_L` | DMA 主体 | 无 | 本案例不开放设备路径 |
| `D_M` | 委派管理方 | 无 | 只处理可选的 Grant 管理 |

```text
Linux VA x ── Linux Page Table ──┐
                                  ├── PA P
OP-TEE VA y ─ OP-TEE Page Table ──┘

CPU protection: Linux RW; OP-TEE R
```

`R` 限制的是 OP-TEE 对页的访问类型。Linux 仍然可以修改内容。消费者应按共享数据协议读取和验证，敏感工作数据进入私有内存。具体的数据竞争、缓存一致性、消息格式和 RPC 规则由 Chapter 12 展开。

## 11.5.2 Share / Unshare 的事务范围

`share(P, D_T, R)` 安装一个接收方 Grant，Owner 不变。授权时仍要确认资源资格、世代、范围、读写上限和其他参与者。允许读者开放同一页中的数据，通常需要逐页确认内容可以完整公开。第一版以全页为 Grant 范围，使用专门的 Sharing Pool。

`unshare(P, grant_id)` 将指定 Grant 收回。若 `D_T` 另有合法且覆盖 `P` 的 Grant，最终硬件权限是剩余授权的合成结果。第一版把相同访问主体、同一页上的重叠独立 Grant 拒绝掉，避免后端需要在线计算重叠权限。允许重叠时应分别验证读、写、执行权限的贡献，以及撤销后实际剩余的权限。

```text
Before: Owner RW | Reader R | Auditor R
Remove Reader's grant
After:  Owner RW | Reader - | Auditor R
```

Unshare 不清除仍由 Owner 使用的页内容。把此页重新标成私有前，需要检查所有外部 Grant 已关闭，并根据新一轮用途决定是否清零。若旧消费者合法复制过共享数据，回收终止的是未来访问原页的能力。

## 11.5.3 OP-TEE SHM 与 RDSM Grant 的接口边界

OP-TEE 文档描述了预留共享缓冲区和非连续动态共享内存。后者涉及普通侧注册物理页列表以及 OP-TEE 侧验证该地址属于可接收区域。该注册支撑的是 OP-TEE 通信 ABI。本章参考系统要让另一 Domain 实际访问页，RDSM 还需根据自己的政策允许相应 PA 范围。SHM 注册、OP-TEE 管理的缓冲区引用与 RDSM 的物理权限生命周期必须协调。 [OP-TEE Core — Shared Memory](https://optee.readthedocs.io/en/latest/architecture/core.html#shared-memory)

如果一段 SHM 在启动时已配置为两边可见，每次 RPC 通常只需要处理缓冲区的注册与引用。按需共享普通页时，先完成 RDSM Share，再交付注册消息。收回时先停止新的缓冲区引用，等待受控的 ABI 引用释放，再收紧硬件访问权限，并在保护同步完成后允许重用。

## 11.5.4 选择 Donation、Delegation、Lending 或 Sharing

| 所需语义 | 合适操作 | 交付后需长期记录的状态 |
|---|---|---|
| OP-TEE 扩大私有池 | Donation | 新 Owner、资源世代、私有 Grant |
| 管理域代理发布授权 | Delegation | 委派范围、操作和派生 Grant |
| OP-TEE 临时独占 Scratch Buffer | Lending | 原 Owner、Borrower、Lease 和归还条件 |
| Linux 和 OP-TEE 交换 RPC 请求 | Sharing | Owner、各参与 Grant 和消息生命周期 |
| 终止一个共享者的访问 | Unshare | 剩余 Grant、撤销完成证明 |
| 将页返回池以便安全复用 | Reclamation | 回收状态、清理结果、资源世代 |

---

# 11.6 Memory Reclamation

## 11.6.1 回收的目的地决定成功条件

`Reclaim` 从有效或过期的使用关系中收回页，有时恢复给原 Owner，有时进入 RDSM 的可分配池。

| 流程 | 触发者 | 撤销对象 | 成功后的用途 |
|---|---|---|---|
| `LENT → PRIVATE` | 原 Owner 或可信回收服务 | Borrower 及其受控访问路径 | 原 Owner 再次独占使用 |
| `SHARED → PRIVATE` | Owner 或有权管理 Grant 的主体 | 需要撤销的所有外部 Grant | Owner 独占使用，原有有效授权按策略处理 |
| `PRIVATE → FREE_CLEAN` | 当前 Owner 释放，或平台授权的 Domain 销毁 | 旧 Owner、委派、设备、可信服务 | RDSM 可分配池 |
| `QUARANTINED → FREE_CLEAN` | 可信恢复工作器，按所有权策略授权 | 事务记录中旧、新两侧潜在权限 | 经完整重验后进入可分配池 |

同一个 API 可以支持不同目的地，但语义须显式。例如回收独占借用后返回 Linux，与从 OP-TEE 销毁后的私有区返还空闲池，二者的授权人、清零方向和发布对象均不同。

## 11.6.2 Pin、服务引用和页表生命周期

一个页可以在正常世界已注销用户映射，同时仍有平台记录的 DMA Pin 或正在进行的可信固件复制。管理逻辑至少区分下列引用。

| 引用 | 生命周期来源 | 回收时的条件 |
|---|---|---|
| OS 内部引用 | 页缓存、用户映射、驱动 buffer | 由合作 OS 提前移除，用于正常运行和可用性 |
| RDSM 资源引用 | 页所有权转换、固件 Copy、授权管理 | 关闭新增引用，等待现有引用退出 |
| Device Binding | IOMMU 映射、设备队列、设备上下文 | 撤销、清缓存、同步并验证排空 |
| Hart Context 引用 | MPT Root、缓存身份、待恢复的执行上下文 | 取得当前世代的停执行/同步证据，或配套返回门槛 |
| MPT Node 引用 | 硬件查表、软件 Walker 及需要恢复的旧版本 | 退役和同步后再释放表页 |

资源页与保护表页采用独立生命周期。某次撤销中替换了一个非叶 MPTE 后，旧表页要等所有曾引用它的查表路径越过回收点。RDSM 也应阻止自身 Debug Walker 在退役后无引用访问旧表。

## 11.6.3 FreeClean 状态的契约

```text
FREE_CLEAN(P) implies
    P is tracked by the allocator
    P has exactly one pool owner
    no ordinary Domain or device has a usable grant for P
    all former users of P have completed required revocation
    P passed its current zeroization and visibility contract
    no external pin, transaction or stale handle can reactivate P
```

如果页仍在清理队列，使用 `Reclaiming`。如果权限状态缺乏证据，使用 `Quarantined`。Allocator 只从 `FreeClean` 链表（或空闲索引）取页。`Quarantined` 可以记录待验证和可恢复的附属信息，但不参与空闲分配。

## 11.6.4 整批回收与局部回收

本章的范围操作返回整段结果。对四页请求中的第三页发生后端错误时，整段仍归同一事务管理。若系统需要逐页进度，可在 ABI 中提供每个子范围、独立世代、授权与完成状态，并让调用者显式选择允许部分完成的模式。

批量设计可以摊薄 IPI 和 I/O 队列开销。范围越大，Pin、异步撤销与异常清理的复杂度越高。每次请求的页数、被预留页总量和资源预筹内存应受每域预算及全局预算共同约束。

---

# 11.7 Memory Zeroization

## 11.7.1 清零在事务中有两个前置条件

RDSM 可以将清零的责任封装成三个有先后关系的事件。

```text
OldAccessTerminated(P, revoke_epoch)
        │
        ▼
ZeroAndPublish(P, content_epoch)
        │
        ▼
NewAccessUsable(P, target_epoch)
```

第一个条件确保之前的读写和服务引用已按平台契约结束。过早写零会破坏旧资源内容，旧写入也可能晚于清零提交。最后一个条件确保接收方在开始访问时能够看到本次清零结果。RDSM 需要对全部交付字节做处理，包含上层尚未计划使用的页尾、空白区和同一保护粒度中的其他字节。

## 11.7.2 清零、缓存维护和可见性

| 环境 | 本章要求的证明 |
|---|---|
| Cache-coherent CPU DRAM | 使用一致的普通可缓存属性，建立零写入与接收者首次访问之间的发布顺序 |
| Non-coherent DMA | 按 SoC 的缓存与 DMA 合约处理旧脏行、新零值及任何残留副本 |
| 允许同一 DRAM 的不同物理或属性别名 | 统一访问视图并维护所有相关别名，或拒绝此页进入转移池 |
| 独立的加密、完整性或标记元数据 | 平台后端按定义完成密钥域、完整性和标签状态的初始化 |
| ECC / Memory Poison | 把无法得到有效写入证明的页隔离，按平台内存失效协议处理 |

清零路径通常用可信固件原生的访问能力处理已固定的 PA。具体实现可以采用已验证的内存清除例程，或者在平台确认 Zicboz 可用、块大小与范围匹配时选用相应后端。需要确保编译产物保留实际写入，并严格校验首尾地址和内存属性。 [RISC-V Cache Management Operations](https://docs.riscv.org/reference/isa/unpriv/cmo.html)

清理指令缓存是可执行映射的附加要求。本章 Donation 默认交付数据页 `RW`，并把 `X` 留给独立、可审查的授予流程。CPU 访问权限同步、普通数据可见性和指令投递同步分别遵循各自机制的契约。

## 11.7.3 清零后端的契约

```text
zero_range(txn)
    requires: exclusive trusted access held for whole range
    requires: previous CPU, DMA and service access terminated
    ensures on success: all delivered bytes zero and visible as required
    ensures on failure: record affected range, keep it reserved for recovery
```

若清零中途失败，应假设原内容已经变化，并把整段标记为不能恢复原数据语义。记录清零已开始的里程碑应早于第一次写入。记录清零完成的里程碑应晚于必要的可见性同步。重试时，整页重新清零可把恢复逻辑保持简单。

## 11.7.4 Zeroization 的验证信号

实验从可信端为 `P` 和邻页 `Q` 写入不同的测试模式，随后执行正常 Donation。OP-TEE 的第一次读取应验证 `P` 全页为零。可信测试端同时检查 `Q` 的原数据以及各方对 `Q` 的既有授权。测试日志可以记录页编号、覆盖字节数、校验是否通过和阶段耗时。固件的错误路径记录诊断状态，不导出旧页内容。

---

# 11.8 Access Revocation Protocol

## 11.8.1 先定义撤销的后置条件

```text
revoke(old_grants, P) == SUCCESS
    => no subject can use an old_grant for a new access to P
    => prior accesses authorized by old_grants reached a safe completion point
    => returning or reactivated subjects must observe a current protection epoch
```

如果操作是 `RW → R`，撤销对象是 `W`，`R` 按政策保留。若操作是 Donation，则关闭源域及派生主体对该页的全部权限。RDSM 要找全访问主体，实施阻断并验证完成。

```text
                 Access paths to P
                          │
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼
     CPU S/U access   Device DMA       Trusted services
     MMU + MPT        IOMMU / IO       Copy / map / debug
          │               │                │
          ▼               ▼                ▼
     stop, publish,   block, revoke,   close new references,
     sync, confirm    invalidate,      wait for old references
                      drain
```

“阻断新增访问”有两个阶段。登记 `Reserved` 时禁止服务创建新的 Grant、Pin 和设备绑定。已有的实际访问主体需要停在可信门槛，或者通过独立的受信任硬件路径阻断，再由后端更新访问检查状态。

## 11.8.2 CPU 路径的基本协议

本章选择易于审查的保守实现。`H0` 关闭源 Domain 的进入门槛，并使用 M-mode 的受信任协调机制让正在执行源 Domain 的 Hart 离开其执行上下文。目标侧在安装新权限前也受进入门槛控制。

| 阶段 | 协调 Hart 的动作 | 远端 Hart 的动作及可检查结果 |
|---|---|---|
| Close | 在 Domain 进入协议中冻结相关成员变更和新增进入，分配事务纪元 | 要么留在固件内，要么完成一次已登记的旧域退出 |
| Quiesce | 等待活跃 Hart 的退出通知，明确无需远端通知的停机 Hart 的返回门槛 | 结束旧执行上下文，按平台契约完成旧显式访问并报告阶段 |
| Publish | 写入完整 MPTE，发布表更新及需要同步的保护上下文标识 | 通过获得序号确认已能观察此次表更新 |
| Synchronize | 对本地相关上下文执行同步，并通知仍需立即同步的远端 | 执行覆盖此次变更范围的本地 MPT 同步并回送证明 |
| Resume | 确认全部证据，允许运行已看到新保护纪元的上下文 | 在返回 S/U 前校验并满足当前保护纪元，按新权限运行 |

`Quiesce` 跟踪旧访问结束点，`Synchronize` 跟踪 MPT 查表更新，两项可以由同一个后端操作提供证明，但语义独立。对于采用普通一致性 DRAM 的实现，可利用受信任的显式访问完成和 release/acquire 发布链。根据 PMA、互连和设备属性，平台可能还需要额外的完成设施。固件进入 Trap 自身也不定义一般物理访问排空契约。

## 11.8.3 `MFENCE.PA` 的覆盖范围和局部性

依据本章引用的 Smsd 开发版，`MFENCE.PA` 在执行它的 Hart 上约束对 MPT 的隐式访问并失效相应缓存。它用于处理此前已对该 Hart 可见的表存储。需要另有发布协议使远端 Hart 观察到新的 MPTE。 [Smsd — Machine Memory Protection Fence Instruction](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

| 操作数选择 | 覆盖范围 | 适用例 |
|---|---|---|
| `rs1=x0, rs2=x0` | 本 Hart 所有 Domain、所有级 MPT | 第一版保守后端，或需覆盖多个缓存上下文 |
| `rs1=x0, rs2=SDID 寄存器` | 本 Hart 指定 SDID 的所有级 MPT | 使用 Hart-local 映射时的按 Domain 同步 |
| `rs1=地址寄存器, rs2=x0` | 本 Hart 所有 Domain 中匹配物理地址的叶项 | 后端已证明变更仅需叶范围同步 |
| `rs1=地址寄存器, rs2=SDID 寄存器` | 本 Hart 指定 SDID 中匹配物理地址的叶项 | 已验证的单一叶范围优化 |

指定地址时，引用版本将其编码为 `PA >> 2`。通配由寄存器编号 `x0` 决定。查阅旧 RFC 时应逐项比对当时采用的指令编码和操作数约定。修改非叶项、切换 Root 或改变 MODE 时，后端应按精确规范选择覆盖所有相关级的同步。写 `mmpt` 不附带此同步。 [Smsd — `mmpt` 与 `MFENCE.PA`](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

修改 MPT 时按 MPTE 变化范围执行保护同步。若同一事务也修改第一阶段或第二阶段页表，还需执行 `SFENCE.VMA` 或相应的虚拟化 Fence，按架构规范处理这些操作的依赖关系。 [Smsd — Extension to Behavior of Memory-Management Fences](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

## 11.8.4 大范围拆分和本地 SDID

若 `P` 原先由一个覆盖更大范围的 MPT Leaf 授权，需要拆分后才能只撤销 `P`。应先准备子表、维持 `Q` 的既有权限，再由后端按规范切换保护结构并同步受影响的范围。父项和原 Leaf 的影响范围都进入变更计划，不能根据请求长度直接推导 Fence 范围。以受信任的方式固定表页引用，直到旧结构完成退役。

软件可记录 `domain_handle + domain_generation`，在每个 Hart 上解析 `mmpt` 相关的本地上下文。跨 Hart 消息使用软件身份，不把 `H0` 的 SDID 当成 `H1` 的值。第一版允许每个参与 Hart 对本地全部 SDID 统一同步，单 Domain 同步可在后续根据测量引入。 [Smsd — Supervisor Domains](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html)

## 11.8.5 Hart 热插拔与重新进入

只对快照中的 “online Hart” 广播 IPI 会遗漏并发改变的参与者。RDSM 应在同一个进入协议中维护以下事实。

```text
H1 executing old domain       -> park and acknowledge
H2 inactive but may re-enter  -> gate entry until it synchronizes
H3 powered down               -> boot / resume path checks current epoch
H4 moves to another domain    -> old context still subject to entry gate
```

对于停止或断电的 Hart，先证明它没有运行旧上下文和未完成的相关数据访问。若平台不能证明复位已消除本地缓存状态，返回路径按当前 Epoch 执行所需同步后，再进入该 Domain。只给软件结构设置 `offline` 位不能完成平台证据。

`Ack` 绑定事务 ID、保护 Epoch、操作阶段、Hart/设备身份和生命周期世代。协调方使用发布和获取同步读取回执。重复回执可以幂等处理，跨事务的旧回执不得改变当前阶段结果。

## 11.8.6 DMA 路径和 IOMMU 排空

CPU 保护完成后，仍要回答 `Dev_L` 是否能访问 `P`。RDSM 的 I/O 后端需要知道 Device ID、地址空间标识、IOVA 到 PA 的覆盖、设备侧地址翻译缓存及互连上的访问路径。若设备可以绕过必要检查直达 `P`，该页的转移需要额外隔离设施。

```text
1. Block new DMA submissions or close the trusted ingress path.
2. Revoke I/O mappings and permissions for the affected identities.
3. Invalidate each affected IOMMU and device-side translation cache.
4. Wait for completions and drain previously issued device traffic.
5. Report epoch-bound evidence for the exact range and paths.
```

RISC-V IOMMU 架构中，`IOTINVAL` 面向页表翻译缓存。若变更的是设备或进程目录，则还应检查适用的目录缓存同步。设备启用 ATS 时，需要追踪设备侧失效及完成状态。`IOFENCE.C` 的 `PR/PW` 可要求已由 IOMMU 处理的请求到达相应全局排序点。尚未抵达该 IOMMU 的流量、设备自身缓存、既有旁路及路径上的 posted write，需要平台或协议定义的阻断、排空和错误处理。命令提交和设备报告超时均不足以证明撤销完成。 [RISC-V IOMMU — Software Guidelines](https://docs.riscv.org/reference/iommu/v20250620/iommu_sw_guidelines.html) · [RISC-V IOMMU — In-memory Queue Interface](https://docs.riscv.org/reference/iommu/v20250620/iommu_in_memory_queues.html)

第一阶段 Lab 使用明确无 DMA 可达路径的池，`DmaDone` 由静态资源属性证明。第二阶段为池配置受控设备后，替换为实际 I/O 后端的完成证明。两种模式应在日志中可区分。测试模型中的设备回执只验证状态机顺序。

## 11.8.7 固件服务也要撤销旧访问

假设平台有一个在 M-mode 拷贝数据的 SBI 服务。服务入口根据 Trap 中的 Domain 身份、页元数据和当前 Grant 获取访问引用。事务预留页时阻止新增引用，并等待已有引用终止。固件调试、装载器和异常恢复路径如果能读写此池，也使用相同的引用机制。

通过每次查询 Owner 来批准一次长时间异步拷贝是不够的。授权检查和访问引用应在同一并发协议中取得，引用覆盖整个实际访问区间，事务关闭入口后应能确认引用最终归零。

---

# 11.9 Ownership Transfer Transaction

## 11.9.1 描述页状态与事务状态

Chapter 09 给出了 Ownership Database 的设计空间。本章任选一种可实现的布局。对外稳定状态包含 `Private`、`Shared`、`Lent` 和 `FreeClean`。转换开始时，所有参与页被一个事务 ID 占用。每页记录的 `owner_ref` 在提交前仍是源域，在提交后是目标域，且 `pending_txn` 阻止非事务代码把它当成稳定授权。

```text
PageRecord
    pa / resource_id
    resource_generation
    owner_ref { domain_id, domain_generation }
    state { private, shared, lent, free_clean, busy, quarantined }
    grant_set, pin_count
    pending_txn

TransferRecord
    txn_id, request_key, operation
    source_ref, target_ref
    range, input_resource_generations
    old_stable_state, intended_grants, target_budget
    source_epoch, target_epoch
    stage, evidence, failure_reason
```

`evidence` 中至少有相关 Hart/设备集合、各阶段回执、受信任服务的引用结束证明、清零完成记录，以及是否曾发布目标访问。页元数据、保护表和事务记录均由 RDSM 保持在受保护内存中。

## 11.9.2 请求校验要覆盖整个物理范围

| 校验 | 依据 |
|---|---|
| 调用者与操作 | 当前软件 Domain、合法代理能力、接收方同意 |
| 地址和大小 | `size > 0`，页对齐，`size <= limit - pa`，先确认 `pa < limit` |
| 物理资格 | 整段均命中已登记的普通 RAM 和同一策略，检查孔洞及限制区 |
| 原状态 | 逐页匹配 Owner、页世代、稳定状态及 Pin 规则 |
| 已有授权 | 本章 Donation 只接收无外部 CPU Share 且未借出的 Private 页，设备及固件引用按受信任撤销协议处理 |
| 目标约束 | Domain 存活且仍可接收，目标配额、权限与内存属性允许 |
| 安装能力 | MPT/I/O 后端支持所需粒度，表节点、回执对象和恢复资源已预留 |

保护池以能表达 `limit` 的区间类型表示 `[base, limit)`。当硬件允许使用全宽物理地址而软件类型无法容纳 `max + 1`，可用受检的 `pa + size - 1` 与包含式上界，或使用更宽的中间类型。RDSM 在确认范围后才计算终点，不能靠可能回绕的加法比较判断是否越界。

来源页和目标域通过受保护的引用固定。SBI 用户缓冲区在读取后转换为 RDSM 自己持有的一份参数快照。若校验期间释放锁或做了可阻塞分配，正式登记事务之前在当前版本上重验。

## 11.9.3 阶段转换与可见权限

```text
PRIVATE(Linux)
        │ validate & reserve entire range
        ▼
RESERVED
        │ close gates and revoke
        ▼
REVOKING  ─────── failure ────────► QUARANTINED
        │ complete old CPU / DMA / service access
        ▼
REVOKED
        │ clear P and publish its contents
        ▼
SANITIZED
        │ commit Owner = OP-TEE while access stays gated
        ▼
COMMITTED_PENDING  ── failure ────► QUARANTINED
        │ install and synchronize target access
        ▼
TARGET_READY
        │ publish stable metadata and open target access gate
        ▼
PRIVATE(OP-TEE)
```

| 阶段 | 内部 Owner | 旧侧有效访问 | 目标侧有效访问 | 允许的对外结果 |
|---|---|---|---|---|
| `Reserved` | Linux | 旧授权仍可能有效 | 无 | `IN_PROGRESS` |
| `Revoking` | Linux | 受控终止中 | 无 | `IN_PROGRESS` |
| `Revoked` | Linux | 无 | 无 | `IN_PROGRESS` |
| `Sanitized` | Linux | 无 | 无 | `IN_PROGRESS` |
| `CommittedPending` | OP-TEE | 无 | 门槛关闭 | `IN_PROGRESS` |
| `TargetReady` | OP-TEE | 无 | 门槛关闭 | `IN_PROGRESS` |
| `Delivered` | OP-TEE | 无 | OP-TEE CPU 按 `RW` 可用 | `SUCCESS` |
| `Quarantined` | 按提交点保留 | 撤销未完成时可能仍有旧访问 | 新侧不得开放 | `NEEDS_RECOVERY` |

基线有两个时点。**内部提交点**修改 Owner 并进入 `CommittedPending`。**公开线性化点**在目标保护就绪后，受锁保护地发布整段摘要、资源世代和 `Delivered` 状态，同时使目标进入协议能够放行。Owner 查询、资源分配和并发管理接口在事务期间返回 `IN_PROGRESS`，从而避免把内部径直写入的 Owner 当成已交付资源。

旧访问在转移过程中已经停止，调用者可以观察到这段暂停。对外 API 在 `IN_PROGRESS` 期间明确定义暂停语义，`Delivered` 的原子性指完整交付和不可见的部分目标授权。源 OS 的直接访问可以更早被拦住。

## 11.9.4 目标侧原子发布怎样成立

本章第一版只在交付时向目标 CPU 授权。关闭 OP-TEE 的执行入口，并让已有的活跃 Hart 停在可信位置，才开始更新活动保护表。采用预备 Root 的后端也要确保只有满足完成条件的上下文能选中新 Root。受信任的固件访问入口同样服从资源 `Busy` 状态。

在所有目标页都已安装和同步后，RDSM 在进入协议的锁内发布 `Delivered`。已停的 Hart 通过门槛时读取当前状态和 Epoch。离线 Hart 在实际进入前同步。事务执行器记录旧侧撤销证据后，可以更早恢复源域对无关页的运行，前提是源域入口仍强制应用撤销后的保护状态，并拒绝任何重新获得 `P` 的授权。

若扩展为交付时同时授予目标设备访问，需要一个同样受 RDSM 控制的设备入口或可组合的硬件门槛。平台如果无法将 CPU 与设备的开放绑定到同一个交付契约，可以在 `Delivered` 后按独立服务流程添加目标 DMA Grant。

## 11.9.5 参考调度器伪代码

```text
function advance_donation(txn):
    require single worker owns txn
    require the entire range is reserved by txn

    close_source_admission(txn)
    mark_revocation_started(txn)
    revoke_and_complete_old_access(txn)       # or quarantine
    mark_revoked(txn)

    mark_zeroization_started(txn)
    zero_and_publish_contents(txn)            # or quarantine
    mark_sanitized(txn)

    close_and_quiesce_target_admission(txn)    # or quarantine
    commit_owner_as_pending(txn)               # with metadata lock
    install_target_cpu_permissions(txn)        # or quarantine
    synchronize_target_cpu_permissions(txn)    # or quarantine

    with metadata and admission synchronization:
        verify current evidence, record references and target state
        publish the entire range as delivered
        allow target entry through the current epoch checks
```

各动作完成后都要更新对应的里程碑，并按 11.11 恢复未知或部分修改。使用可重试的后端时，动作以相同事务、同一资源范围和当前阶段为键。恢复工作器从有证据的最近状态继续。目标上下文安装之后到交付之前，任何写保护表的可信路径都须受同一门槛或执行器约束。

## 11.9.6 最小 API 契约

| 调用 | 正常结果 | 可重试含义 |
|---|---|---|
| `offer_donation(range, target, request_id)` | 返回绑定调用域的 Offer Handle | 相同请求 ID 和相同参数返回相同 Offer 结果 |
| `accept_donation(handle, request_id)` | 登记事务或返回其完成结果 | API 超时后，以相同参数查询或重试 |
| `query_transfer(txn_handle)` | 返回授权调用者可见的稳定结果 | 对可见阶段进行幂等查询 |
| `cancel_offer(handle)` | 在受理前终止旧意向 | 已受理时返回事务状态，按恢复规则处理 |

请求标识在调用者身份和世代内去重。同一标识携带不同参数时明确拒绝。事务结果缓存必须与资源发布同序。API 一旦允许 OP-TEE 使用新页，查询就应能返回交付信息，直到双方按协议确认或结果安全过期。


## 11.9.7 单页交付记录示例

以下是参考系统中的教学记录。资源世代、Domain 世代和保护 Epoch 来自各自的记录，对同一个值使用不同字段会导致完成条件误判。

| 事件 | 记录中的关键字段 | 当时可以承诺的结果 |
|---|---|---|
| Linux 发起 Offer，OP-TEE 接受 | `txn=42, pa=0x88000000, page_gen=17, source=Linux#3, target=OP-TEE#6` | 固定范围和身份，`P` 进入 `Reserved` |
| 源 CPU 退出并处理 MPT 更新 | `source_epoch=31, H1=sync_done, H0=local_sync_done` | 已确认当前 CPU 集合，仍等待 I/O 和服务完成 |
| 设备与固件服务结束 | `Dev_L=drained@31, active_service_refs=0` | `P` 的旧授权路径已终止，可以开始清零 |
| 整页清零并同步结果 | `zero_complete=true, sanitized_size=4096` | `P` 可进入 Owner 提交，目标尚不可访问 |
| 内部提交 | `owner=OP-TEE#6, stage=CommittedPending` | 管理记录受该事务占用，目标入口保持关闭 |
| 目标 CPU 安装并同步 | `target_epoch=12, H2=sync_done` | 受门槛保护的所有目标页面可一起发布 |
| 对外发布 | `page_gen=18, stage=Delivered, grant=OP-TEE:RW` | 目标可导入该资源，重试返回事务 `42` 的结果 |

如果 `Dev_L` 的完成消息仍是旧 Epoch `30`，第 3 步仍未完成。RDSM 可继续等待或按失败策略隔离 `P`，而第 4 至 7 步的前置条件保持未满足。

---

# 11.10 Concurrent Memory Assignment

## 11.10.1 冲突单位是可变更的物理资源集合

两个范围按半开区间比较，前提是上界已经过校验。

```text
A = [0x88000000, 0x88003000)
B = [0x88002000, 0x88004000)
C = [0x88003000, 0x88004000)

A ∩ B = [0x88002000, 0x88003000)
A ∩ C = ∅
```

同时对 `A` 和 `B` 发起 Donation 时，仅一个事务能占有交集中的页。若事务对外承诺整段受理，另一个返回 `BUSY`，并且不能留下对其余页的部分预留。`A` 与 `C` 可以各拥有自己的页，但它们可能仍共享 Domain 进入门槛、同一个 MPTE 或同一底层分配器，需要在对应后端上继续仲裁。

| 并发组合 | 仲裁对象 | 允许的结果 |
|---|---|---|
| `Donate(P, B)` 与 `Donate(P, C)` | 资源预留与页世代 | 一个成功预留，另一个看见 Busy 或新的世代 |
| `Share(P)` 与 `Donate(P)` | `pending_txn`、已有 Share Grant | Share 先发布时，按私有页规则拒绝 Donation。Donation 先预留时，Share 等待或失败 |
| `Reclaim(P)` 与查阅/Pin | 资源引用 | 新 Pin 或回收预留只能先发生一个，之后按当时的资源状态处理 |
| 更新 `P` 与同一 MPTE 中的 `Q` | 后端表锁或区间更新计划 | 保证两边权限更新均可见，任何一边不能覆盖另一边的变更 |
| 目标销毁与接收 | Domain 生命周期引用与进入协议 | 销毁等待正在提交的事务或在发布前否决目标 |

## 11.10.2 先提供一个可证明的锁设计

第一版采用单个 `rdsm_state_lock` 保护页元数据、事务槽、Domain 生命周期和进入门槛的逻辑更新。MPT 后端自行序列化结构更新。保守版额外限制每个相关 Domain 同时参与一项保护变更，从而避免同一 Domain 的两个等待者互相覆盖关闭门槛的状态。

```text
Under rdsm_state_lock:
    validate current descriptors / generations
    reserve whole range, pin domains, reserve admission tokens
    publish transaction ID and relevant epochs

Outside rdsm_state_lock:
    allocate or construct private table changes as planned
    send IPIs, wait for remote synchronization and DMA completion
    sanitize and install protections using backend serialization

Under rdsm_state_lock:
    re-check txn identity, evidence and destination lifecycle
    publish terminal result or mark for recovery
```

预筹资源可以在正式登记事务前完成，登记时重验，失败则退掉预筹资源。事务持有的逻辑预留横跨等待阶段，状态锁只保护短的共享内存修改。远端回执路径需要的锁必须在协调者等待之前释放。处理 IPI 的代码不等待当前事务完成，从而打断常见的循环依赖。

## 11.10.3 进入门槛与成员集合使用同一协议

域切换、Hart Start、异常返回和 Hotplug 的路径都必须参与进入协议。下面给出关门与登记的一种互斥关系。

```text
try_enter(domain, hart):
    lock domain admission state
    if admission is closed: park
    register entry or active membership against current epoch
    unlock
    synchronize local protection if needed
    recheck membership and current epoch before lower-mode return
```

实际实现要保证最后一次检查到进入低特权级之间的窗口被“登记中的进入者”覆盖。关闭门槛的一方先记录所有活动或正在进入的 Hart，再等待它们到达可信确认点。仅在读取 `gate_open` 后释放锁、而未登记身份，会留下关门方没有纳入处理的 Hart。

## 11.10.4 世代号抑制 ABA 和旧完成消息

```text
P: Linux owner, generation 17
P: donated to OP-TEE, generation 18
P: separately returned to Linux, generation 19
```

如果旧 Offer 只看 `Owner == Linux`，第 3 步看起来与第 1 步一样。把 Offer 绑定到 `generation 17`，事务验证就会拒绝它。Per-Hart Ack、设备上下文引用和 Domain Handle 各有自身的世代，也都需要在匹配时校验。

更新资源关系时按策略增加页世代或独立的 Grant 世代。重复的消息只影响同一身份和同一阶段。世代使用足够宽的计数，接近回绕时通过停止分配、等待旧引用收敛或重新建立身份来保持唯一性。

## 11.10.5 进入细粒度锁前先测出瓶颈

| 瓶颈 | 可考虑的改动 | 正确性代价 |
|---|---|---|
| 独立页预留争用 | Per-pool 元数据锁或 Range Lock，规定全局加锁顺序 | 多页事务仍须整段保留，处理范围跨池与重叠 |
| MPT 结构写入串行 | Per-domain MPT 锁，预建子树并成批发布 | 必须处理同一节点的合并、拆分和读者退役 |
| 每页触发 IPI | 在同一保护 Epoch 中批处理修改 | 为每一页证明它确实包含在该 Epoch 的 Fence 范围内 |
| CPU 停顿扩大 | 缩小参与者集合，使用进入 Epoch 推迟不活跃 Hart 同步 | 需要精确跟踪可能缓存旧上下文的进入路径 |
| DMA 排空时间 | 按设备通道或内存池分配保护域 | 仍需证明其它设备或共享队列无法发起旧访问 |

测量建议记录锁等待、源端停止、CPU 同步、DMA 排空、清零和目标安装的独立耗时。优化后重复同样的不变量检查。若只测总时延，容易把调度等待和真正的硬件撤销开销混为一项。

---

# 11.11 Transfer Failure Recovery

## 11.11.1 先问已经对外发生了什么

| 失败点 | 此时掌握的状态 | 本章默认处理 |
|---|---|---|
| 校验或预筹失败 | 资源未预留，保护与内容无变化 | 返回具体错误 |
| 预留后、任何后端变化前 | 整段被当前事务占用 | 释放预留和引用，恢复可用原状态 |
| 开始收紧保护后，部分修改或回执未知 | 旧侧可能有活动权限，目标门槛仍关闭 | 隔离整段，继续撤销或触发可信停执行流程 |
| 撤销完成，清零中途失败 | 旧权限终止，内容可能被部分修改 | 隔离并重验物理页状态，可重做整段清理 |
| 清零完成，Owner 提交前失败 | `Owner` 仍为 Linux，原内容已改变 | 保持预留，由恢复策略完成授权的目标交付或另行处置 |
| `CommittedPending` 后目标 MPT 安装失败 | 内部 Owner 是 OP-TEE，新许可可能已部分写入 | 保持目标入域门槛关闭，继续安装或完整撤销待交付目标权限 |
| 交付后结果传输失败 | 权限已经可用，OP-TEE 可能已开始使用 | 查询已有结果，必要时另行发起回收 |

对可能产生部分副作用的步骤，用“已开始”与“已完成”的保护记录区分。它们使恢复方可以在丢失完成消息时选择安全的重复动作。只有证据表明既有权限、数据及引用都未产生外部变化，才允许简单取消。

## 11.11.2 Quarantine 的安全语义

```text
Quarantined
    range still reserved
    no new grant or allocator use allowed
    target admission remains blocked if grant may be installed
    last confirmed milestone and outstanding work are preserved
```

如果源端撤销缺少某个 CPU 或 DMA 回执，隔离标志只说明 RDSM 停止新的资源使用。旧主体可能仍能以旧权限接触这页。此时禁止清零、改授和进入 `FreeClean`，一直等到取得可靠的终止或可信隔离证据。如果源域入口仍冻结但某设备无法停止，还需要确保它碰不到其他已交付的资源。必要时由平台执行设备隔离或更高层的停机恢复。

可以记录两个诊断类别。

| 诊断 | 条件 | 可执行工作 |
|---|---|---|
| 待确认撤销 | 存在旧侧访问未排空或其状态未知 | 继续阻断、同步和排空，期间保持页内容归属约束 |
| 已撤销，待清理或目标修复 | 已证明旧侧访问终止 | 修复必要的表和门槛，完成清零或目标交付 |

## 11.11.3 从已提交待交付状态恢复

下面的进度记录表明 Owner 已提交，目标侧仍在等待完整交付。

```text
Linux CPU / DMA / service access terminated.
The entire range was zeroed and published.
Owner was recorded as OP-TEE.
One or more target MPT operations reported failure.
Target admission still closed.
```

恢复有两个主要方向。

1. 保持同一事务继续交付。核对目标 Domain 世代与接收资格，使用预留后端资源重做安装，同步目标 Hart，再发布 `Delivered`。
2. 按策略结束本次交付。撤销可能已经写入的所有目标权限，获得新的同步证据。有潜在目标访问或清理证明已过期时，重新清零。依据 OP-TEE 生命周期和平台授权，将页转入 RDSM 管理池。

两个方向都要保护已有的软件 Owner 和事务世代。直接把 `Owner` 改回 Linux 并恢复一个旧权限集合，会绕过当前生命周期授权和内容语义。清零后的返还可以作为明确的新操作设计，使用干净页和新的 Grant。

## 11.11.4 处理时间限制和固件复位

撤销超时产生的是诊断和恢复事件。恢复工作器可以重新发送通知、核对远端世代、请求平台启动可信重置或将设备物理隔离。只有平台证明重置已同时处理相关缓存、队列和迟到写入，才可把它计入新的完成证明。

本章基线的 `TransferRecord` 存储在 RDSM 保护的内存中，用于运行时的故障恢复。若平台在 Warm Reset 后保留 DRAM 或设备仍能发起访问，启动链需要重建全平台隔离并核验或初始化转移池。只有在能读取受完整性保护的持久记录并证明硬件状态时，才考虑继续旧事务。第一版在可信启动能够隔离所有访问后全池重建及清理，随后再开放任何 Domain。

隔离页需要配额和统计。每个 Domain 的未决事务数、预留字节数与全局隔离占用应受限制。日志区分等待参与者、失败阶段、重试次序和最终去向，避免用无限重试长期持有共享控制锁。

## 11.11.5 恢复判断表

| 判断 | 能否继续交付 | 能否进入 `FreeClean` |
|---|---|---|
| 旧侧回执仍缺失 | 否 | 否 |
| 旧侧结束，局部清零失败 | 修复并整段清零后再判定 | 修复并整段清零，且全部 Grant 已撤销后再判定 |
| 旧侧结束，目标表处于部分安装但目标已冻结 | 重做安装并同步后可评估 | 先确认所有目标许可撤销并维持清理证明 |
| 新 Owner 和目标访问已交付 | 已经交付 | 需新的回收或释放事务 |
| 目标 Domain 死亡 | 本次目标不可交付 | 确认待交付 Grant 和 Device Context 退役后按授权回收 |

---

# 11.12 Security Invariant Analysis

## 11.12.1 先指定要观察的系统状态

```text
S = {
    PageRecords, DomainRecords, Grants, Delegations,
    ActiveTransactions, CPUContexts, DeviceContexts,
    AccessEpochs, AdmissionGates, ServiceReferences,
    ContentEpochs, AllocatorIndex
}
```

单看 RDSM 的 PageRecord 只能判断软件意图。安全证明还需要描述有效访问主体、是否存在在途请求、目标门槛和内容来源。两个系统可以有完全相同的 `Owner == OP-TEE`，却处于不同的访问和交付状态。

定义 `Channel(P)` 为能影响该物理资源的路径集合。渠道的状态可以是 `active`、`quiescing` 或 `terminated`，还记录应用的权限版本。永久不可达的路径，需要由平台的资源登记给出依据。

## 11.12.2 不变量和证明义务

| 不变量 | 断言 | 更新时必须提供的证据 |
|---|---|---|
| I1 — Unique Ownership | 每个可管理页恰有一个权威 Owner，`FreeClean` 归可信池 | 整段预留下修改 Owner，版本一致，无另一个写者 |
| I2 — Effective Access | 任何实际访问必须归属于已批准的 Grant，撤销中的旧访问只在明确的退出阶段允许 | 依据保护状态和入口控制，限制从允许到终止的过程 |
| I3 — Exclusive Handoff | 目标私有权限第一次可用时，所有旧侧渠道都已终止 | 源 CPU、DMA、受信任服务的完整撤销证据 |
| I4 — Sanitized Handoff | 私有页目标首次可用前完成了当代范围的清理和可见性保证 | 可信写入必须晚于最后一个旧访问终点，早于目标开放 |
| I5 — Exclusive Transaction | 同一物理页同时只受一个写事务管理 | 受锁保护的整段预留，旧世代检查，以及跨范围冲突检测 |
| I6 — Stable Result | 完成信息与已发布资源权限相符，重复请求结果一致 | 单一交付点、事务结果记录、不可变请求参数 |
| I7 — Protected Metadata | 保护表、日志和资源元数据受固件保护 | 管理区隔离 Domain 和 DMA 访问，退役资源继续受跟踪 |
| I8 — Safe Pool Reuse | `FreeClean` 页没有受控外 Grant 或在途访问，具备清理证据 | 复用入口只消耗可信空闲索引，清理和释放均进入审计 |
| I9 — Epoch Coverage | 每个重新进入的主体都满足已发布的保护 Epoch | 入域、启动、热插拔和设备恢复路径统一检查 |

撤销期间的“仍能按旧授权完成访问”是一段受约束的过渡状态。对 `Revoked`、`Sanitized`、`CommittedPending` 和 `Delivered` 等阶段，I3 要求旧侧终止证据已经建立。未满足该条件的隔离状态不得被伪装成 `Revoked`。

## 11.12.3 用状态转换做逐步证明

**初始状态。** `P` 在 `Private(D_L)`，只存在策略允许的 Linux 访问。`Q` 有独立的页记录。两者从未有 RDSM 管理区的别名。

**预留。** `Reserved` 阶段只改变控制平面，独占登记当前事务，关闭新增引用。旧访问以原授权继续，目标访问尚未开户，因此保持 I1、I2 和 I5。

**撤销。** RDSM 逐路收紧权限，等待全部覆盖证据后进入 `Revoked`。若任何一步失败，就留在不可发布的隔离状态。不同路径可以按任意次序完成，协调者检查的是完整集合。

**清零。** `Revoked` 状态保证不存在继续使用旧授权的写入者，RDSM 执行整段写零和必要的发布同步。完成后标记内容世代，供目标授予前检查。

**提交及交付。** 修改 Owner 时新权限门槛仍关闭。最后在同一个发布协议下更新整段状态，允许目标入口使用当前代数。旧主体重新进入只能使用已收紧的保护版本，因此 I3、I4、I6 和 I9 得以维持。

**失败。** 任何缺少证据的步骤不得进入其完成状态。若已发布，则完成结果可查询，回收只能在一项新的合法事务里发生。

## 11.12.4 用短轨迹审查设计遗漏

这些抽象轨迹用于检验协议不变量，分别对应教学模型里可以拒绝的非法阶段转换。

| 轨迹 | 应拒绝的事件 | 对应不变量 |
|---|---|---|
| `Reserved → Sanitized` | 撤销证据不全即清零 | I3、I4 |
| `Revoking(CPU done, DMA pending) → Delivered` | 少一个访问通道的确认 | I3 |
| `Sanitized → Target usable → Ownership ready` | 在 Owner 和其他目标条件就绪前开放 | I1、I2、I6 |
| `Quarantined(unknown old access) → FreeClean` | 误把隔离页当作可安全回收页 | I8 |
| `Ack(epoch 8) → Confirm(epoch 9)` | 用旧完成消息满足新保护版本 | I9 |
| `Delivered → Roll back after response loss` | 已交付资源经超时变回旧授权 | I3、I6 |

## 11.12.5 安全性与进展性分别证明

安全性要求永远维持禁止的状态，例如旧写权限与目标私有权限同时可用。进展性要求在参与者配合、硬件可用和资源足够时，事务最终交付或回到明确的可恢复状态。

若设备失联，等待证明可能没有上界。RDSM 可以终止同步调用，返回可诊断的 `NEEDS_RECOVERY`，并让可信恢复服务继续拥有事务。这使控制接口有响应界限，同时保留对物理资源的安全约束。测试报告要分别记录“保持安全”和“在给定时限内完成”。

---

# 11.13 实践 — Mini-RDSM 物理内存转移

本章实践是 [Lab-03](0_rdsm_overview.md) 的转移子任务。参考 Chapter 01 的顺序，从可运行的 Software Policy Model 开始，逐步追踪社区后端，再用平台测试区分权限错误、内容错误和同步错误。

## 11.13.1 实验目标和交付物

| 实验结果 | 验收信号 |
|---|---|
| 内存布局和策略 | 物理页、Owner、可访问主体、受保护区、DMA 可达性均有定义 |
| Transfer State Machine | 对同一事务记录所有阶段，并定义明确的成功及隔离状态 |
| 可运行软件模型 | 正常转移、范围重叠、回执检查、短写安装、回执重放和失败隔离均有断言 |
| 源码阅读笔记 | 说明 OpenSBI 的 Region/MPT 更新、Fence 和 Domain Context 的实际职责 |
| 平台验收日志 | 至少覆盖旧域拒绝、目标域全页清零、邻页不变、并发转移和保留区保护 |

## 11.13.2 Step 01 — 定义资源布局和访问矩阵

在模型中 `page[0]` 对应 `P`，`page[1]`、`page[2]` 对应相邻普通页，`page[3]` 模拟 RDSM 的保留页。它们是模型索引。实际测试板的 RDSM 保留区使用真实固件布局。

| 阶段 | Linux `P` | OP-TEE `P` | Linux `Q` | OP-TEE `Q` | 两个域对 RDSM 保留区 |
|---|---|---|---|---|---|
| 转移前 | `RW` | 无 | `RW` | 无 | 无 |
| 撤销完成后 | 无 | 无 | `RW` | 无 | 无 |
| 目标表已安装、门槛关闭 | 无 | 无 | `RW` | 无 | 无 |
| 交付后 | 无 | `RW` | `RW` | 无 | 无 |

单页测试明确 `Q` 不在事务范围内。多页事务测试再把 `Q` 放进事务范围，以检查整段发布。CPU-only 平台与 DMA 可达平台使用同样的权限矩阵，并分别附上 DMA 不可达或撤销完成的证明来源。

## 11.13.3 Step 02 — 写出模型的原语和边界

以下 Python 模型把 Hart、DMA 和固件服务的完成抽象成来自可信后端的事件。它使用确定性的事件交错测试事务契约。真实服务还要校验调用者、保护表安装、缓存及硬件水位，模型不模拟这些底层机制。

- `reserve()` 表示授权已验证之后，对模型页记录做完整预留。
- `acknowledge()` 表示一个已知访问渠道提交该事务保护代数的撤销证明。
- `prepare_target()` 记录在目标门槛关闭期间已经完成的目标页安装工作。
- `publish()` 对应整个事务的公开线性化点。
- `quarantine()` 保留事务预留。基线模型演示如何从目标安装错误恢复同一事务。

## 11.13.4 Step 03 — 可运行的软件模型

将下面代码块保存为 `rdsm_ch11_model.py`，用 Python 3.10 或更高版本运行 `python3 rdsm_ch11_model.py`。脚本仅使用标准库。

<!-- rdsm-ch11-model-start -->
```python
from dataclasses import dataclass, field
from enum import Enum, auto
from itertools import permutations

PAGE_SIZE = 4096
SOURCE_PATHS = frozenset(("hart-0", "hart-1", "dma-0", "service-0"))


class Refused(Exception):
    """An operation did not satisfy a protocol precondition."""


class Phase(Enum):
    RESERVED = auto()
    REVOKING = auto()
    REVOKED = auto()
    SANITIZED = auto()
    COMMITTED_PENDING = auto()
    TARGET_READY = auto()
    DELIVERED = auto()
    QUARANTINED = auto()


@dataclass
class Page:
    owner: str = "Linux"
    generation: int = 1
    pending: int | None = None
    content: bytes = b"L" * PAGE_SIZE


@dataclass
class Transfer:
    first: int
    count: int
    generations: tuple[int, ...]
    epoch: int
    phase: Phase = Phase.RESERVED
    acks: set[str] = field(default_factory=set)
    installed: int = 0
    checkpoint: Phase | None = None


class DonationModel:
    def __init__(self):
        self.pages = [Page() for _ in range(3)] + [Page(owner="RDSM")]
        self.transfers: dict[int, Transfer] = {}
        self.epoch = 0

    def range_pages(self, transfer):
        return self.pages[transfer.first:transfer.first + transfer.count]

    def reserve(self, txn_id, first, count, generations):
        if first < 0 or count <= 0 or count > len(self.pages) - first:
            raise Refused("invalid range")
        existing = self.transfers.get(txn_id)
        request = (first, count, generations)
        if existing is not None:
            if request != (existing.first, existing.count, existing.generations):
                raise Refused("request ID bound to other arguments")
            return existing
        pages = self.pages[first:first + count]
        if any(page.pending is not None for page in pages):
            raise Refused("range busy")
        if any(page.owner != "Linux" for page in pages):
            raise Refused("source does not own the range")
        if tuple(page.generation for page in pages) != generations:
            raise Refused("stale generation")

        self.epoch += 1
        transfer = Transfer(first, count, generations, self.epoch)
        for page in pages:
            page.pending = txn_id
        self.transfers[txn_id] = transfer
        return transfer

    def expect(self, txn_id, phase):
        transfer = self.transfers[txn_id]
        if transfer.phase is not phase:
            raise Refused(f"expected {phase.name}, saw {transfer.phase.name}")
        if any(page.pending != txn_id for page in self.range_pages(transfer)):
            raise Refused("reservation lost")
        return transfer

    def start_revocation(self, txn_id):
        self.expect(txn_id, Phase.RESERVED).phase = Phase.REVOKING

    def acknowledge(self, txn_id, epoch, source):
        transfer = self.expect(txn_id, Phase.REVOKING)
        if epoch != transfer.epoch or source not in SOURCE_PATHS:
            raise Refused("wrong epoch or source")
        transfer.acks.add(source)

    def finish_revocation(self, txn_id):
        transfer = self.expect(txn_id, Phase.REVOKING)
        if transfer.acks != SOURCE_PATHS:
            raise Refused("revocation evidence incomplete")
        transfer.phase = Phase.REVOKED

    def sanitize(self, txn_id):
        transfer = self.expect(txn_id, Phase.REVOKED)
        for page in self.range_pages(transfer):
            page.content = bytes(PAGE_SIZE)
        transfer.phase = Phase.SANITIZED

    def commit_owner(self, txn_id):
        transfer = self.expect(txn_id, Phase.SANITIZED)
        for page in self.range_pages(transfer):
            page.owner = "OP-TEE"
        transfer.phase = Phase.COMMITTED_PENDING

    def prepare_target(self, txn_id, synchronized_prefix):
        transfer = self.expect(txn_id, Phase.COMMITTED_PENDING)
        if not transfer.installed <= synchronized_prefix <= transfer.count:
            raise Refused("invalid target installation progress")
        transfer.installed = synchronized_prefix
        if transfer.installed == transfer.count:
            transfer.phase = Phase.TARGET_READY

    def publish(self, txn_id):
        transfer = self.expect(txn_id, Phase.TARGET_READY)
        for page in self.range_pages(transfer):
            page.generation += 1
            page.pending = None
        transfer.phase = Phase.DELIVERED

    def quarantine(self, txn_id):
        transfer = self.transfers[txn_id]
        if transfer.phase in (Phase.DELIVERED, Phase.QUARANTINED):
            raise Refused("cannot quarantine from this phase")
        transfer.checkpoint = transfer.phase
        transfer.phase = Phase.QUARANTINED

    def retry_target(self, txn_id):
        transfer = self.expect(txn_id, Phase.QUARANTINED)
        if transfer.checkpoint is not Phase.COMMITTED_PENDING:
            raise Refused("requires a different recovery procedure")
        # The target gate is still closed. Replay the entire installation.
        transfer.installed = 0
        transfer.phase = Phase.COMMITTED_PENDING

    def may_access(self, subject, page_index):
        page = self.pages[page_index]
        if subject not in ("Linux", "OP-TEE"):
            return False
        if page.pending is None:
            return page.owner == subject
        transfer = self.transfers[page.pending]
        old_cpu_paths = {"hart-0", "hart-1"}
        return subject == "Linux" and not old_cpu_paths <= transfer.acks


def expect_refused(action, *args):
    try:
        action(*args)
    except Refused:
        return
    raise AssertionError(f"unexpected success: {action.__name__}{args}")


def check_donation(ordered_paths):
    model = DonationModel()
    transfer = model.reserve(100, 0, 1, (1,))
    assert model.may_access("Linux", 0)
    assert not model.may_access("OP-TEE", 0)
    model.start_revocation(100)
    for source in ordered_paths:
        expect_refused(model.finish_revocation, 100)
        expect_refused(model.sanitize, 100)
        model.acknowledge(100, transfer.epoch, source)
        model.acknowledge(100, transfer.epoch, source)
        assert not model.may_access("OP-TEE", 0)
    model.finish_revocation(100)
    assert not model.may_access("Linux", 0)
    model.sanitize(100)
    model.commit_owner(100)
    assert model.pages[0].owner == "OP-TEE"
    assert not model.may_access("OP-TEE", 0)
    expect_refused(model.publish, 100)
    model.prepare_target(100, 1)
    assert not model.may_access("OP-TEE", 0)
    model.publish(100)
    assert model.may_access("OP-TEE", 0)
    assert not model.may_access("Linux", 0)
    assert model.pages[0].content == bytes(PAGE_SIZE)
    assert model.pages[0].generation == 2
    assert model.reserve(100, 0, 1, (1,)) is transfer
    assert transfer.phase is Phase.DELIVERED
    expect_refused(model.quarantine, 100)
    assert model.may_access("Linux", 1)
    assert model.pages[1].content == b"L" * PAGE_SIZE


def check_overlapping_range_and_pending_target():
    model = DonationModel()
    transfer = model.reserve(200, 0, 2, (1, 1))
    expect_refused(model.reserve, 201, 1, 2, (1, 1))
    assert model.pages[2].pending is None
    expect_refused(model.reserve, 200, 0, 1, (1,))
    expect_refused(model.reserve, 202, 2, 2, (1, 1))
    assert model.pages[2].pending is None
    assert not model.may_access("Linux", 3)
    assert not model.may_access("OP-TEE", 3)
    expect_refused(model.reserve, 203, 2, 1, (0,))
    model.start_revocation(200)
    expect_refused(model.acknowledge, 200, transfer.epoch - 1, "hart-0")
    expect_refused(model.acknowledge, 200, transfer.epoch, "unknown-hart")
    assert not transfer.acks
    for source in SOURCE_PATHS:
        model.acknowledge(200, transfer.epoch, source)
    model.finish_revocation(200)
    model.sanitize(200)
    model.commit_owner(200)
    model.prepare_target(200, 1)
    expect_refused(model.publish, 200)
    model.quarantine(200)
    expect_refused(model.reserve, 204, 0, 1, (1,))
    assert all(not model.may_access("OP-TEE", index) for index in (0, 1))
    assert all(page.owner == "OP-TEE" for page in model.pages[:2])
    model.retry_target(200)
    model.prepare_target(200, 2)
    model.publish(200)
    assert all(model.may_access("OP-TEE", index) for index in (0, 1))


def check_missing_dma_evidence():
    model = DonationModel()
    transfer = model.reserve(300, 0, 1, (1,))
    model.start_revocation(300)
    for source in SOURCE_PATHS - {"dma-0"}:
        model.acknowledge(300, transfer.epoch, source)
    expect_refused(model.finish_revocation, 300)
    model.quarantine(300)
    expect_refused(model.sanitize, 300)
    expect_refused(model.retry_target, 300)
    assert model.pages[0].owner == "Linux"
    assert model.pages[0].pending == 300
    assert model.pages[0].content == b"L" * PAGE_SIZE
    assert not model.may_access("OP-TEE", 0)


def main():
    order_count = 0
    for ordered_paths in permutations(sorted(SOURCE_PATHS)):
        check_donation(ordered_paths)
        order_count += 1
    check_overlapping_range_and_pending_target()
    check_missing_dma_evidence()
    print(f"PASS: {order_count} acknowledgement orders and 2 recovery scenarios")


if __name__ == "__main__":
    main()
```
<!-- rdsm-ch11-model-end -->

正常运行会报告下面的结果。

```text
PASS: 24 acknowledgement orders and 2 recovery scenarios
```

模型把目标安装和同步完成合成 `synchronized_prefix`。固件实现要用可信后端提供的表更新记录和 Hart 状态计算它。`may_access()` 观察两个 CPU 主体，DMA 的终止由独立 Ack 表示。`Phase.QUARANTINED` 持有范围，`retry_target()` 只能恢复已提交、待安装的同一事务。

## 11.13.5 Step 04 — 阅读并对照 OpenSBI 真实源码

在本地将待阅读的 OpenSBI 版本固定为具体 Commit，或直接阅读本文引用的 RFC v7 邮件。每条观察都标注来自哪个版本。OpenSBI Domain Support 对 Memory Region 和 Hart 集合给出基本的软件表示。Domain Context 代码展示了 Hart 关联与 Protection Backend 如何接在上下文切换中。 [OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md) · [OpenSBI `sbi_domain_context.c`](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain_context.c)

| 路径或函数 | 阅读目标 | 关联到本章的设计 |
|---|---|---|
| `docs/domain_support.md`、`include/sbi/sbi_domain.h` | Region、Domain、Possible / Assigned Hart 的表示 | 判断对象身份、范围和进入权限由哪里维护 |
| `lib/sbi/sbi_domain_context.c` 的 `switch_to_next_domain_context()` | Hart 关联更新、CSR 恢复和后端重配的位置 | 找到需要接入保护 Epoch 检查的边界 |
| RFC v7 `lib/sbi/sbi_hart_mpt.c` 的 `mpt_state_finalize()` | 由已登记的 Domain Region 构造 MPT Root 和初始权限 | 对照 11.1 的 Static Assignment |
| RFC v7 的 `sbi_mpt_domain_remove_region()` 与 `sbi_mpt_fence_sdid()` | `map_range(..., SBI_MPT_PERM_NONE)`、表锁和本地 Fence | 将表更新结果接入本章的源侧全渠道撤销协议 |
| RFC v7 的 `sbi_mpt_share_region()` 和 `sbi_mpt_unshare_region()` | 目标表权限与软件 Region 标记的更新 | 对照 11.5 的单独 Grant 与彼此独立的访问权限 |

一个可核对的读码结论是，所引 RFC v7 的 `sbi_mpt_domain_remove_region()` 在后端更新成功后调用 `sbi_mpt_fence_sdid()`，后者封装执行当前 Hart 的 `MFENCE.PA`。课程中的 Donation 还要求调度门槛、远端确认、I/O 及固件服务的终止证据，以及 Owner 和内容安全的事务记录。读取成功返回值时，先确认它对应本文哪个完成阶段。 [OpenSBI Smsd RFC v7，邮件 5/6 — MPT Core](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/)

可用下面的源码工作表记录每个函数的保证范围。

```text
Repository / revision
Function / call site
Lock or admission token
Protection scope (local hart / remote hart / device)
Permission update visible point
Return-value postcondition
```

## 11.13.6 Step 05 — 为 QEMU 或板级验证准备切面

复用 Chapter 01 的双域测试平台，固定 Spec Revision、OpenSBI Commit、模拟器补丁和启动参数。先验证保护能力可用，并检查实际使用的 MPT 模式、Root、Hart 配置和同一 PA 的两个 Domain 视图。对于未提供目标 Smsd 行为的环境，可以跑软件模型，或使用能表达测试范围的可信静态保护后端来验证上层事务顺序。MPT 特有的 Fence、表拆分和缓存行为需要用相应实现验证。

可信测试版本需要按采集位置记录阶段证据。

| 信号 | 采集位置 |
|---|---|
| `txn_id`, `range`, `resource_generation`, `stage` | Memory Manager |
| `required_cpu_epoch`, `hart_seen_epoch`, `hart_state` | Hart 协调器和入域路径 |
| `dma_close`, `iommu_done`, `drain_done` 或 `no_dma_path` | I/O 后端 |
| `old_service_refs`, `zero_complete` | 固件服务和清零后端 |
| `owner_pending`, `target_installed`, `delivered` | 提交与发布路径 |
| `trap cause`, 测试用 PA、当前域 | 受信任的测试端 |

使用 GDB 在 M-mode 跟踪事务结构和 `mmpt` 时，先确认调试器视图是当前 Hart 的视图。暂停多核可能影响排序与时延，所以性能数据和普通 SMP 行为尽量使用固件日志采集。真正的权限验收应由对应 S/U 测试域在正常执行上下文下访问预先声明的测试内存，并根据平台 Fault 路径核对异常。

## 11.13.7 Step 06 — 合法路径、隔离与故障注入

| ID | 实验 | 预期结果 |
|---|---|---|
| T01 | Linux 拥有、初始化测试页，OP-TEE 接受 Donation | 交付成功后 OP-TEE 首读全零，以 `RW` 使用该页 |
| T02 | 交付前在 OP-TEE 测试上下文检查 `P`，交付后在 Linux 检查 `P` | 对应阶段执行门槛关闭或因保护生效拒绝访问 |
| T03 | `P` 转移，MPT 后端需要拆分覆盖它的范围 | `Q` 权限及内容一致，相邻页保持原有隔离 |
| T04 | 保留区、非法范围、错世代及当前非 Owner 发起 Offer | 拒绝，受保护区域和元数据一致 |
| T05 | 重放同一请求，复用同一标识传不同参数 | 同参查询原事务，异参拒绝 |
| T06 | 两个控制线程提交重叠范围 | 至多一个事务预留公共页，失败侧不持有部分范围 |
| T07 | 注入缺失 CPU 或模拟 DMA Ack | 不能进入清零或交付，整个范围保持占用 |
| T08 | 注入清零错误 | 保持隔离，没有成功回执或分配给新主体 |
| T09 | 目标域 MPT 只完成部分安装 | 等待恢复，目标不能访问部分范围，修复后整段交付 |
| T10 | 交付完成后丢弃一次通知，发起状态查询 | 查询返回原结果，Owner 和世代不重复推进 |
| T11 | Linux Hart 停机再上线，参考测试入口经过保护 Epoch 检查 | 重新进入使用当前保护版本，`P` 权限与交付后矩阵一致 |
| T12 | 独占借用后执行正常回收 | OP-TEE 访问终止，Linux 重新得到按策略清理的页 |
| T13 | Sharing Grant 从 `RW` 降为 `R`，随后 Unshare | 只读生效后写访问拒绝，Unshare 完成后读写均拒绝 |
| T14 | 在支持可信 DMA 隔离的目标板将一个设备绑定到测试页后回收 | 后端记录失效和排空证据，新的 Owner 首次使用满足清理契约 |

T07–T10 的故障注入放在 Mini-RDSM 的后端适配层，用模拟错误返回、明确的阶段暂停或可控的完成回执表达失败。T12–T14 是该章向完整 Lab-03 的扩展检查，需相应的 Lending、Sharing 或设备后端。保留每次运行的工具链、配置、保护模式和回执条件，便于定位平台差异。

## 11.13.8 Step 07 — 把结果归入 Lab-03

各小组最终提交一份可复核的记录。

```text
1. Resource and access matrix before and after the operation
2. State transition trace for one successful transfer
3. One conflict result and one quarantined result
4. Source-reading notes for CPU-side protection
5. Evidence level: software model, CPU backend, or integrated SoC
6. Performance breakdown for the tested backend
```

完整的 PART III Lab 还要验收 Chapter 09 的 Page Metadata、Chapter 10 的 MPT Table Management，以及 Chapter 12 的 Shared Memory 生命周期。当前章节模型主要验证 Donation 的状态机。表中的 Lending、Sharing 和整机 DMA 验收由各自后端实现后执行。

---

# 11.14 Chapter Summary

## 11.14.1 操作语义

| 操作 | Ownership | Access | 完成条件 |
|---|---|---|---|
| Assign | 可信池把页交给目标 | 目标取得初始 Grant | 池页清理证明有效，目标保护已生效 |
| Donate | 原 Owner 移交给新 Owner | 旧权限结束，新 Owner 取得私有权限 | 全渠道撤销、清理、内部提交、交付 |
| Delegate | Owner 保留 | 指定管理权，数据访问由 Grant 决定 | 受托能力已建立，派生授权受上限约束 |
| Lend | Owner 保留 | Borrower 临时独占 | 原 Owner 访问结束，借用权限按契约开放 |
| Share | Owner 保留 | 多方按独立 Grant 同时访问 | 目标授权安装、同步并对外公布 |
| Reclaim | 按目的地恢复 Owner 或交回池 | 需要撤销的旧 Grant 全部终止 | 目标权限和页内容满足复用条件 |

## 11.14.2 从硬件机制到事务完成

```text
Map / Protect / Unmap   -> Expected permissions in a protection table
Local fence             -> Local protection view synchronized
Remote acknowledgement  -> A required participant covered by an epoch
Drain                   -> Earlier activity completed at a safe point
Zeroization             -> New content state prepared and visible
Commit                  -> Authority recorded for the next owner
Deliver                 -> New access usable under the public contract
```

Linux 退出、MPT 变化、IOMMU 完成及 OP-TEE 导入通过事务相连接。逐项记录这些事件，RDSM 才能判断一个部分完成的范围应该继续交付、等待外部参与者，还是进入隔离状态。

## 11.14.3 接口审查的三条主线

1. **授权**覆盖软件身份、世代、物理资源和操作能力。参与者在同一预留协议中认可该范围。
2. **同步**覆盖硬件缓存、在途数据访问和固件引用。完成证据绑定保护纪元和参与者世代。
3. **交付**覆盖目标权限、内容可见性和事务返回。恢复依据可靠的阶段记录维持相同约束。

---

# 11.15 Staff Engineer Level — Review & Design Questions

下面 15 道设计题可以用本章内存图、权限矩阵、硬件规范和验证日志来作答。涉及源码的题目应注明版本与函数，涉及平台的题目应说明完成证明的来源。

## Question 01 — Static or Dynamic Assignment?

**难度 ★★★★☆**

某 SoC 配有 128 GiB RAM，OP-TEE 每次启动至少需 256 MiB，服务高峰可能需要 1 GiB。系统有 16 个 Hart 和一个可由 Linux 控制的 DMA 设备。请设计一份静态布局和一份带动态池的布局，说明容量、常驻元数据、转移时延和 DMA 前提。列出你会优先验证的三个可量化指标。

**考察重点** Resource Model、硬件能力及工程取舍。

## Question 02 — Track Authority for One Page

**难度 ★★★★☆**

`P` 由 Linux 拥有。一个资源管理 Domain 有权为特定目标授予只读访问，OP-TEE 正在共享 `P`。画出 Owner、Delegation 和 Grant。分别给出管理域销毁、OP-TEE 销毁和 Linux 申请 Donation 时的状态变化及撤销对象。

**考察重点** Management Authority 和使用权限的独立生命周期。

## Question 03 — Design a Bounded Lease

**难度 ★★★★★**

OP-TEE 借用 16 页用于一次计算，最长运行时间为 5 ms。设计续租与回收协议，说明 Lease 到期、缓存同步和失败上报的关系。分别定义“到期开始回收”和“到期前完成撤销”两个合同所需的硬件或调度条件。

**考察重点** Lease 时间语义、最坏完成延迟及可用性约束。

## Question 04 — Owners or Writers?

**难度 ★★★★☆**

两个普通 Domain 共同处理队列，需要一方写入描述符，另一方只读查询。请定义单个 Owner、两个 Grant、设备访问政策和共享数据校验方式。说明如何撤销一个 Reader，同时让已批准的 Writer 维持原授权。

**考察重点** 非对称 Sharing、权限合成与消息边界。

## Question 05 — Complete Zeroization

**难度 ★★★★★**

一个 4 KiB 页由 64 B Cache Line 组成，旧 Domain 曾由非一致性设备写入其中一部分。描述如何建立可信的旧访问终止、全页清理、缓存处理和交付顺序。假设第 40 个 Cache Line 写入时发生内存错误，说明事务和资源池索引应进入的状态。

**考察重点** 清零覆盖、可见性，以及故障后的可复用条件。

## Question 06 — Scope an MPT Fence

**难度 ★★★★★**

一次 4 KiB 权限降低涉及替换一个 MPT 非叶项。相关 Domain 可在四个 Hart 上运行，各自的 SDID 可能不同。画出后端修改范围、应同步的 Hart 状态与 Fence 作用范围。指出更改仅限现有 Leaf 权限时，哪些同步成本有进一步压缩空间。

**考察重点** 结构变更范围、Hart-local 标识和源表发布顺序。

## Question 07 — IOMMU Evidence

**难度 ★★★★★**

平台使用地址翻译缓存，设备启用了 ATS。为一次 Donation 写出 DMA 终止证据结构，说明哪几项由 IOMMU 命令完成提供，哪几项需要设备和互连的契约。描述超时后对 CPU、设备和页元数据的处置。

**考察重点** 设备可达性、翻译失效、在途流量和完成证明。

## Question 08 — Find the Linearization Point

**难度 ★★★★★**

软件 Owner 已改为 OP-TEE，一个调试接口可以看到内部 PageRecord，OP-TEE 的 Hart 仍停在 M-mode。定义管理调试视图、普通 Owner 查询、目标物理访问和成功回执分别能看到什么。说明怎样把公开的查询结果和目标放行绑定到整段交付。

**考察重点** 内部提交、对外发布及可观察状态。

## Question 09 — Resolve Overlapping Ranges

**难度 ★★★★★**

事务 `A` 请求页 `[0, 8)`，`B` 请求 `[4, 12)`，`C` 请求 `[12, 16)`。设计一种整段预留协议，说明哪些请求可以共存，以及它们共用同一 Domain 页表节点时后端如何避免更新丢失。比较一个全局锁与区间锁的证明成本。

**考察重点** 多资源原子预留、物理重叠、结构更新并发。

## Question 10 — Version the Handle and the ACK

**难度 ★★★★★**

一页从 Linux 交给 OP-TEE，后来经一个新事务回到 Linux。定义足够区分页世代、Domain 世代和保护 Epoch 的消息。分别给出旧 Offer、已交付请求重试、同一 Ack 重复到达时的预期结果。

**考察重点** ABA、幂等和重复消息语义。

## Question 11 — Review the OpenSBI MPT Path

**难度 ★★★★★**

阅读本文引用的 OpenSBI Smsd RFC v7 中 `sbi_mpt_domain_remove_region()`、`sbi_mpt_fence_sdid()` 和 `mpt_state_finalize()`。记录表变化、保护锁的范围、Fence 执行主体与成功返回时的证据。画出 RDSM 的 Transfer Coordinator 如何使用这些层次的结果。

**考察重点** 基于实际代码的后端契约和证明范围。

## Question 12 — Recovery After Ownership Commit

**难度 ★★★★★**

一次 32 页 Donation 已完成清零和内部提交。目标 MPT 安装 16 页后返回资源不足，目标执行保持关闭。设计可继续交付的恢复步骤，以及目标 Domain 同时开始销毁时的可信回收方案。说明如何避免记录、页表和分配器中的所有权歧义。

**考察重点** 部分修改、不可恢复内容及提交后恢复。

## Question 13 — Hotplug Meets Revocation

**难度 ★★★★★**

一个曾运行 Linux 的 Hart 已停止，另一个正处于入域准备阶段。RDSM 如何说明两者都不能在交付后继续使用旧权限？定义关闭门槛、成员登记、旧访问终止和启动返回检查的同步关系。

**考察重点** 执行主体集合、热插拔和入域 Epoch 检查。

## Question 14 — What Survives a Warm Reset?

**难度 ★★★★★**

平台的 Warm Reset 保留 DRAM，外设的复位域独立。设 RDSM 在 `CommittedPending` 中复位，请定义启动固件何时可恢复事务，何时必须重新隔离、清理和初始化转移池。列出平台必须提供的证据，说明失败时的资源状态。

**考察重点** 持久化可信根、设备状态和隔离重建。

## Question 15 — Specify and Verify a Transfer Service

**难度 ★★★★★★**

为 Linux、OP-TEE、16 Hart、IOMMU 和独立设备管理域设计一个跨域转移服务。要求先给出处理至多 64 页的协议，再扩展到相互不重叠的并发批次。提交以下设计物。

| 设计物 | 要求 |
|---|---|
| Resource Model | 明确 RAM 资格、别名管理、保留区和软件标识 |
| Authorization | 定义 Offer、Accept、Grant、委派链和调用者鉴别 |
| Progress / Failure | 定义 Sync、超时、隔离、恢复和重复请求 |
| Security Invariants | 写出私有访问、内容、分配池和保护状态的约束 |
| Hardware Mapping | 列出 CPU 与 I/O 后端的证据、缓存和在途访问处理 |
| Verification Plan | 为每项不变量安排一个模型断言和一个目标平台验收项 |

**考察重点** 从架构推导工程契约与验证计划。

---

# 11.16 本章掌握程度自检

| Self-assessment | 掌握情况 |
|---|---|
| 能说明从可信空闲池 Assign 和从 Linux Private Pool Donation 的条件差异 | □ |
| 能用 Owner、管理权、访问许可和期限描述五类跨域操作 | □ |
| 能判断什么时候允许一个共享页回到 `Private` 或 `FreeClean` | □ |
| 能定义跨域清零的开启条件、覆盖范围及可见性保证 | □ |
| 能追踪 CPU、DMA 和固件服务各自的撤销证明 | □ |
| 能根据 MPTE 变化类型选择合适的 MPT 同步范围 | □ |
| 能解释为什么同一 Domain 的 SDID 需要按 Hart 解析 | □ |
| 能为 Domain Switch、Hart Start 和 Warm Resume 设计共同的进入规则 | □ |
| 能区分 `Reserved`、`Revoked`、`CommittedPending`、`Delivered` 与 `Quarantined` | □ |
| 能处理重叠请求、旧世代、结果丢失和重复回执 | □ |
| 能解释目标 MPT 部分安装失败时哪些动作可安全重复 | □ |
| 能用安全不变量审查一个跨域提交点，并给出验证用例 | □ |
| 能区分开发版规范、OpenSBI RFC、Mini-RDSM 教学协议和板级行为 | □ |

---

# 11.17 参考资料与源码阅读索引

| Reference | 本章研究重点 |
|---|---|
| [RISC-V SDAP Introduction](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html) | RDSM、Supervisor Domain 和平台访问路径 |
| [RISC-V Smsd — Supervisor Domains](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smsd.html) | `mmpt`、Hart-local SDID、`MFENCE.PA` 和其它地址转换 Fence |
| [RISC-V Machine-mode Memory Protection Table](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/smmpt.html) | MPTE、权限查找、Leaf / Non-leaf 组成与同步规则 |
| [RISC-V IOMMU — Software Guidelines](https://docs.riscv.org/reference/iommu/v20250620/iommu_sw_guidelines.html) | 软件维护翻译缓存与旧 I/O 请求的完成要求 |
| [RISC-V IOMMU — In-memory Queue Interface](https://docs.riscv.org/reference/iommu/v20250620/iommu_in_memory_queues.html) | `IOTINVAL`、`IOFENCE.C`、`ATS.INVAL` |
| [OpenSBI Domain Support](https://github.com/riscv-software-src/opensbi/blob/master/docs/domain_support.md) | Domain、Memory Region 和 Hart 表示 |
| [OpenSBI `sbi_domain_context.c`](https://github.com/riscv-software-src/opensbi/blob/master/lib/sbi/sbi_domain_context.c) | Hart 进入和上下文切换中的 Protection Backend 接点 |
| [OpenSBI Smsd RFC v7，邮件 5/6 — MPT Core](https://lore-kernel.gnuweeb.org/opensbi/20261102043400.287938-3-rahul.pathak%40oss.qualcomm.com/T/) | 初始化、MPT Map / Protect / Share、Fence 例程 |
| [OP-TEE Core — Shared Memory](https://optee.readthedocs.io/en/latest/architecture/core.html#shared-memory) | 预留与动态 SHM、页注册及普通世界 Buffer 生命周期 |
| [Chapter 01 — Why RDSM?](1_why_rdsm.md) | Ownership 与 Permission、硬件机制与软件策略、Fail-safe Defaults |
| [RDSM 课程大纲](0_rdsm_overview.md) | PART III、Chapter 09–12 与 Lab-03 |

**版本与实验说明** SDAP 链接指向开发版。本章按所列 OpenSBI RFC v7 阅读 MPT 代码，Domain Support 和 Domain Context 源码链接指向上游 `master`。IOMMU 条目使用所列规范版本。文中的 API、阶段和后端合同用于教学系统。附带的 Python 模型已经运行。QEMU 多 Domain、OP-TEE 实机导入和真实 DMA 排空尚未在平台上执行。

---

# Next Chapter

## Chapter 12 — Shared Memory & Cross-Domain Communication

本章用同一个物理资源生命周期说明独占与共享授予如何建立、同步和回收。下一章将把 Sharing 的权限关系用于实际消息路径，研究静态与动态共享池、读写非对称、缓存一致性、共享缓冲区的引用计数，以及 OP-TEE SHM 与 RDSM MPT 的协作。

进入下一章时，可以带着 `P` 的读写矩阵继续思考。Linux 仍有 `RW`、OP-TEE 只有 `R` 时，OP-TEE 要如何把缓冲区内容转换成经验证、在后续处理中不会变化的输入？
