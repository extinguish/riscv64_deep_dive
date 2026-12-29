这个问题非常值得深入讨论。因为如果我们不能回答 **Memory Parcel 究竟解决了什么传统 Shared Memory 无法很好解决的问题**，那么前面讨论的那么多适配工作，就很容易变成单纯为了实现规范而实现规范。

尤其是你之前已经有过 Arm TrustZone 和 OP-TEE 的移植经验，站在传统嵌入式系统的角度，你的判断确实成立。

对于一个只有 Linux 和 OP-TEE 的系统，大部分普通 TEE 应用完全可以通过静态 Shared Memory 实现。即使需要动态共享，在物理内存分布比较简单的情况下，通过动态配置 PMP 也可以实现。

而且我重新核对了 RPMI TEE Service Group 的规范工作稿，发现一个非常重要的事实。

**RPMI 本身甚至没有强制要求实现 Memory Parcel。**

根据 [RPMI TEE Service Group 工作稿第 192–196 行](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L192-L196)，只有以下三个服务属于强制支持范围。

- `TEE_ENABLE_NOTIFICATION`
- `TEE_PROBE_FEATURES`
- `TEE_CALL`

包括 Memory Parcel 在内的其余服务都是可选的。当然，目前我们讨论的 OP-TEE RPMI 实验后端已经选择使用 Memory Parcel 作为共享内存 ABI，因此直接使用该后端时存在额外依赖。

这就引出了几个更本质的问题。

- 既然 Shared Memory 已经可以工作，为什么还要设计 Memory Parcel？
- 既然 PMP 可以动态修改权限，为什么还要设计 SMMPT？
- Memory Parcel 和 SMMPT 是否必须同时存在？
- CoVE 是否必须依赖 Memory Parcel？
- 哪些真实的产品场景值得为 Memory Parcel 付出这些复杂度？

我们从系统架构演进的角度逐步分析。

---

# 一、首先将四个非常容易混淆的概念分开

我认为我们之前的讨论存在一个容易造成误解的地方，就是经常将 Memory Parcel 和 SMMPT 放在一起讨论，以至于它们看起来像一套必须共同实现的机制。

实际上，它们属于不同的设计层次。

| 机制 | 解决的问题 | 所属层次 |
|---|---|---|
| Static Shared Memory | 从哪里获得双方可以访问的内存 | 内存分配与布局 |
| Dynamic Shared Memory | 如何动态使用普通系统内存进行共享 | 内存分配与映射 |
| PMP | 如何通过物理地址区间限制 CPU 访问权限 | 硬件访问控制 |
| SMMPT | 如何进行可扩展的、页粒度的物理访问控制 | 硬件访问控制 |
| Memory Parcel | 如何描述、协商、授权、跟踪、撤销跨安全主体的内存使用关系 | 跨域资源管理协议 |

可以将它们放到下面这个架构中。

![](img/shared_mem_arch.png)

上图表示平台可以选择的设计层次，具体协议仍然有各自的内存使用约束。例如 RPMI Parcel 明确排除了已经预共享的内存。

因此，以下几种组合在架构上都是可以成立的。

| 方案 | 可行性 |
|---|---|
| Static SHM + PMP | 可以 |
| Dynamic SHM + PMP | 可以，有规模限制 |
| Dynamic SHM + SMMPT + 自定义 SBI | 可以 |
| Memory Parcel + PMP | 可以 |
| Memory Parcel + SMMPT | 可以 |
| Memory Parcel + Hypervisor G-stage | 可以 |
| SMMPT + 无 Memory Parcel | 可以 |
| CoVE + 无 RPMI Memory Parcel | 可以 |

**Memory Parcel 是跨域内存授权协议，PMP 和 SMMPT 是可以用来落实授权结果的硬件机制。**

理解这一点之后，我们再来看为什么会产生 Memory Parcel。

---

# 二、第一代架构：Static Shared Memory 已经可以解决什么问题

## 2.1 回到传统 Arm TrustZone 架构

假设我们设计一个传统的嵌入式 SoC。

```text
DRAM Base = 0x80000000
DRAM Size = 1 GiB
```

内存划分如下。

| Memory Region | 地址范围 | 大小 | Linux | OP-TEE |
|---|---|---:|---|---|
| Linux RAM | `0x80000000–0xBDFFFFFF` | 992 MiB | RW | 平台策略 |
| Shared Memory | `0xBE000000–0xBEFFFFFF` | 16 MiB | RW | RW |
| Secure Memory | `0xBF000000–0xBFFFFFFF` | 16 MiB | NONE | RW |

OP-TEE 编译时配置：

```makefile
CFG_CORE_RESERVED_SHM=y
CFG_CORE_DYN_SHM=n

CFG_SHMEM_START=0xBE000000
CFG_SHMEM_SIZE=0x01000000
```

Linux 通过传统的：

```c
OPTEE_SMC_GET_SHM_CONFIG
```

获得共享内存的起始地址、长度和缓存属性。

后续由 Linux OP-TEE Driver 管理这个区域的分配。

这就是 OP-TEE 官方文档中定义的 Contiguous Shared Memory。[OP-TEE documentation documentation](https://optee.readthedocs.io/en/latest/architecture/core.html?utm_source=chatgpt.com)

---

## 2.2 一个实际应用场景：设备身份认证

假设 Linux 需要调用 OP-TEE 中的 Device Authentication TA。

设备私钥始终保留在 OP-TEE 内部。

Linux 提供一个 Challenge，OP-TEE 使用设备私钥进行签名并返回结果。

![](img/user_auth.png)

整个过程可能只需要几百字节的共享内存。

这里需要 Memory Parcel 吗？

**没有必要。**

需要动态修改 PMP 吗？

**同样没有必要。**

在系统启动阶段完成 Shared Memory 区域的权限配置，后续只需要管理这个区域中的 Buffer。

甚至对于某些小型请求，如果通信 ABI 支持直接携带数据，连额外的业务共享内存都可以省掉。

---

## 2.3 Static SHM 可以覆盖的真实业务

| 业务场景 | 典型数据规模 | Static SHM 是否适合 |
|---|---:|---|
| 设备身份认证 | 数十至数百字节 | 非常适合 |
| 密钥生成 | 数百字节 | 非常适合 |
| 密钥管理 | 数百字节至数 KiB | 非常适合 |
| Secure Storage | 数 KiB | 适合 |
| RPMB 操作 | 数百字节至数 KiB | 适合 |
| Secure Boot 状态查询 | 数十字节 | 非常适合 |
| UEFI Variable Service | 数 KiB 至更大 | 通常适合 |
| 小型 TA 加载 | 数十至数百 KiB | 通常适合 |
| Secure Monitor Service | 数十至数百字节 | 非常适合 |
| 设备状态证明 | 数 KiB | 通常适合 |

对于你们 SoC 上的许多基础安全服务，Static SHM 确实可能已经足够。

如果产品需求始终停留在这些场景，我不会建议仅仅为了追求架构完整性，就立即引入完整的 Memory Parcel、动态 MPT 事务和复杂的跨 hart 撤权机制。

---

# 三、第二代架构：为什么出现 Dynamic Shared Memory

## 3.1 Static SHM 的第一个问题是容量规划

假设我们预留了 16 MiB Shared Memory。

正常情况下，实际使用量可能只有 128 KiB。

其余绝大部分物理内存长期保留。

但如果某个业务突然需要 32 MiB 的连续逻辑 Buffer，那么又会出现容量不足。

```text
Reserved SHM Size = 16 MiB

Normal Usage      = 128 KiB

Peak Usage        = 32 MiB
```

我们可以扩大共享内存。

但这会占用更多固定物理资源，并且仍然需要对业务峰值做静态预测。

对于多租户服务器平台，这个问题更加明显。

---

## 3.2 第二个问题是额外的数据复制

假设 Linux Application 已经有一个 8 MiB 的 Buffer，希望交给 OP-TEE 处理。

传统静态共享内存可能经历下面的过程。

![](img/linux_mem_share.png)

如果输入和输出大小相同，仅仅在原 Buffer 与静态共享池之间，就可能发生 16 MiB 的逻辑复制。

Dynamic SHM 可以在符合条件时直接注册原有内存。

```c
TEEC_SharedMemory shm = {
    .buffer = existing_buffer,
    .size = buffer_size,
    .flags = TEEC_MEM_INPUT | TEEC_MEM_OUTPUT,
};

TEEC_RegisterSharedMemory(&ctx, &shm);
```

Linux 将原有物理页面注册给 OP-TEE，OP-TEE 再建立必要的映射。

这样可以避免部分额外复制。OP-TEE 官方文档也将减少内存复制作为采用 Noncontiguous Shared Memory 的重要原因。[OP-TEE documentation documentation](https://optee.readthedocs.io/en/latest/architecture/core.html?utm_source=chatgpt.com)

但是这里有一个非常重要的区别。

**传统 OP-TEE Dynamic SHM 已经可以独立解决动态内存注册和部分零拷贝需求。**

所以，零拷贝本身仍然不足以解释 Memory Parcel 存在的必要性。

---

# 四、第三代架构：为什么动态配置 PMP 仍然可能不够

这一部分主要解释 SMMPT 存在的意义。

## 4.1 动态 PMP 完全可以支持简单的共享场景

假设 Linux 准备共享一段物理连续的内存。

```text
PA   = 0x90000000
Size = 16 MiB
```

这段区域满足 NAPOT 对齐要求。

我们可以设计自定义 SBI 接口。

```c
sbi_tee_share_memory(
    0x90000000,
    0x01000000,
    ACCESS_RW
);
```

M-mode 完成：

1. 校验物理地址。
2. 校验区域所有权。
3. 配置 OP-TEE Domain 对应的 PMP。
4. 执行必要的同步。
5. 返回成功。

OP-TEE 使用完成之后：

```c
sbi_tee_unshare_memory(
    0x90000000,
    0x01000000
);
```

M-mode 恢复原来的 PMP 权限。

这种方案完全可行。

---

## 4.2 当物理内存变得碎片化

假设一个 Linux Application 分配了 8 MiB 内存。

```c
void *buf = malloc(8 * 1024 * 1024);
```

从 Application 角度看：

```text
VA Size = 8 MiB
```

但是物理页面可能是：

```text
Page 0    → 0x85001000
Page 1    → 0x94003000
Page 2    → 0x8801A000
Page 3    → 0x87002000
...
Page 2047 → 0xA0100000
```

总共有：

\[
\frac{8\ MiB}{4\ KiB}=2048\ Pages
\]

假设极端情况下全部页面都不连续，并且不能额外授权中间页面。

那么 PMP 需要描述大量独立的物理区间。

而 RISC-V Privileged Architecture 规定的 PMP 最多支持 64 个 Entry，实现可以提供 0、16 或 64 个。PMP 权限变化在具有虚拟内存支持的平台上还需要满足相应的同步要求。[docs.riscv.org](https://docs.riscv.org/reference/isa/v20260120/priv/machine.html?utm_source=chatgpt.com)

即使假设 64 个 Entry 全部用于共享内存：

```text
Required PMP Entries  = 2048
Available PMP Entries = 64
```

仍然无法精确表示全部页面。

更何况 PMP 还需要保护：

- OpenSBI Firmware。
- OP-TEE Private RAM。
- MMIO。
- 安全设备。
- 平台保留内存。
- 其他 Supervisor Domain。

如果使用一个大范围 PMP Entry 将中间的 Linux 私有页面一起开放，就会扩大授权范围。

因此，SMMPT 规范的 Introduction 本身就明确指出了 PMP Entry 数量限制及动态重编程复杂度的问题，并以此作为 Supervisor Domain Access Protection 的设计动机之一。[riscv.github.io](https://riscv.github.io/riscv-smmtt/supervisor-domains/dev/intro.html?utm_source=chatgpt.com)

---

## 4.3 SMMPT 解决的是硬件保护规模问题

| 对比项 | PMP | SMMPT |
|---|---|---|
| 基本描述方式 | 物理地址区间 | 基于物理地址索引的保护表 |
| 硬件状态 | PMP CSR | 内存中的 MPT 和 `mmpt` |
| 大连续区域 | 非常适合 | 支持 |
| 大量离散物理页 | 受 Entry 数量限制 | 更适合 |
| 权限表达能力 | 受可用区间数量限制 | 可以按页细分 |
| Domain Switch | 可能需要重编程多组 CSR | 可以切换保护上下文 |
| 大规模动态共享 | 较复杂 | 更具有扩展性 |
| 是否管理内存所有权 | 不直接管理 | 不直接管理 |
| 是否管理借用生命周期 | 不管理 | 不管理 |

到这里，我们解决了一个问题。

**为什么需要 SMMPT？**

因为 PMP 在大规模、细粒度、动态内存保护中存在明显的表达能力和管理成本限制。

但是，我们仍然没有回答为什么需要 Memory Parcel。

---

# 五、真正的核心：为什么即使有了 SMMPT，仍然需要 Memory Parcel

假设我们已经有了一个非常理想的 SMMPT 实现。

M-mode 提供了两个简单接口。

```c
int grant_memory(
    domain_id_t domain,
    uint64_t pa,
    uint64_t size,
    uint8_t xwr
);
```

```c
int revoke_memory(
    domain_id_t domain,
    uint64_t pa,
    uint64_t size
);
```

理论上，这两个接口已经可以动态控制任意物理页的访问权限。

那么我们是否就可以结束工作？

下面通过几个实际问题逐渐推导。

---

## 5.1 问题一：谁有资格授予这块内存

Linux 请求：

```c
grant_memory(
    OPTEE_DOMAIN,
    0x90000000,
    4096,
    RW
);
```

M-mode 首先需要判断：

> `0x90000000` 这块内存究竟属于谁？

可能属于：

- Linux。
- OP-TEE。
- OpenSBI。
- 另一个 VM。
- CoVE TVM。
- 已经出借给其他 Endpoint 的内存。
- 设备专用内存。

仅仅检查地址是否落在 DRAM 范围内显然不够。

因此我们需要引入：

```c
struct memory_ownership {
    uint64_t pa;
    uint32_t owner;
};
```

现在系统中有了所有权记录。

---

## 5.2 问题二：内存应该授予谁

假设系统中存在：

```text
Linux
OP-TEE
Secure Video Service
Secure AI Accelerator
Secure Storage Service
```

Linux 希望将某块内存授予 Secure Video Service。

如果接口只有：

```c
grant_memory(OPTEE_DOMAIN, pa, size, RW);
```

那么它只能表达一个硬件 Domain 层面的授权。

但是实际业务可能要求：

```text
Creator       = Linux
Receiver      = Secure Video Endpoint
Access        = Read Only
```

所以我们需要引入：

```c
struct memory_grant {
    uint32_t creator_id;
    uint32_t receiver_id;

    uint32_t access;

    uint64_t pa;
    uint64_t size;
};
```

需要注意，如果多个 Endpoint 位于同一个 Supervisor Domain，SMMPT 本身不能进一步区分它们。这个时候仍然需要代理、TEE OS、Hypervisor 或独立硬件隔离机制来落实 Endpoint 级别的策略。

---

## 5.3 问题三：一次共享涉及多个物理区域怎么办

现在 Linux 要共享一个非连续 Buffer。

```c
struct memory_grant {
    uint32_t creator_id;
    uint32_t receiver_id;
    uint32_t access;

    struct memory_region *regions;
    uint32_t region_count;
};
```

假设有 2048 个页面。

显然不能要求每次业务调用都把整个物理页面列表重新发送一次。

我们需要为这一次授权分配一个 ID。

```c
struct memory_grant {
    uint32_t grant_id;

    uint32_t creator_id;
    uint32_t receiver_id;

    uint32_t access;

    struct memory_region *regions;
    uint32_t region_count;
};
```

然后后续业务只需要：

```c
invoke_service(grant_id, offset, size);
```

此时，Memory Grant 已经具有一个独立的软件对象身份。

---

## 5.4 问题四：接收方是否已经准备好

Linux 创建了共享内存。

但是 OP-TEE 当前可能：

- 尚未加载对应 TA。
- 没有可用 Trusted Thread。
- 正在进行初始化。
- 不支持请求的访问类型。
- 不接受该发送者。
- 无法为此请求分配足够的内存管理资源。

如果 Linux 创建授权时，固件直接将全部物理权限开放给 OP-TEE，那么授权窗口从创建时就已经开始。

另外，接收者还没有机会向可信框架确认自己接受的内存属性。

因此需要引入两个操作。

```c
grant_id = create_grant(...);
```

```c
accept_grant(grant_id, expected_access);
```

以及状态：

```c
enum grant_state {
    CREATED,
    ACCEPTED,
};
```

这样可以支持按需接受，也可以避免为最终没有被使用的对象建立接收方硬件授权。

---

## 5.5 问题五：谁决定什么时候结束共享

这个问题开始涉及真正的生命周期管理。

假设 Linux 将一个 Buffer 传递给 TA。

TA 执行过程中发生 RPC。

```text
Linux
    ↓
OP-TEE
    ↓
TA
    ↓
RPC
    ↓
Linux
```

CPU 已经重新回到了 Linux。

此时 Linux 能否直接回收刚才传递的页面？

显然不能。

因为：

```text
Trusted Thread 仍然存在
TA Context 仍然存在
MOBJ 引用仍然存在
RPC 后还要恢复执行
```

所以接收方必须能够明确表示：

```c
release_grant(grant_id);
```

表示自己已经结束了本轮使用。

然后创建者再执行：

```c
reclaim_grant(grant_id);
```

结束授权记录并恢复原始内存关系。

---

## 5.6 问题六：共享和独占借用是否具有相同的安全语义

假设有两种业务需求。

### 需求 A

Linux 与 OP-TEE 同时访问 Buffer。

```text
Linux   = RW
OP-TEE  = RW
```

### 需求 B

Linux 提交数据之后，在 OP-TEE 处理完成前，Linux 不能再修改这块物理内存。

```text
Linux   = NONE
OP-TEE  = RW
```

### 需求 C

Linux 永久将一块内存交给安全环境。

```text
Original Owner = Linux
New Owner      = OP-TEE
```

这三种操作分别对应：

```c
enum memory_operation {
    SHARE,
    LEND,
    DONATE,
};
```

现在我们重新整理一下刚才设计出来的数据结构。

```c
struct memory_grant {
    uint32_t id;
    uint32_t nonce;

    uint32_t creator_id;
    uint32_t receiver_id;

    enum memory_operation operation;
    enum grant_state state;

    uint32_t creator_access;
    uint32_t receiver_access;

    struct memory_region *regions;
    uint32_t region_count;
};
```

再看看我们设计出来的接口。

```c
create_grant();

append_memory();

accept_grant();

accept_memory();

release_grant();

reclaim_grant();
```

到这里，你会发现：

**我们从最简单的两个 PMP/SMMPT 配置接口开始，逐渐补充真实业务所需要的语义，最终自行设计出了一套非常接近 Memory Parcel 的机制。**

这就是 Memory Parcel 产生的根本原因。

它将不同平台都会遇到的跨域内存授权、身份、所有权、状态管理和异常处理问题，抽象为一套可以互操作的软件协议。

---

# 六、Memory Parcel 最本质的价值是什么

我想通过一个例子进一步说明。

假设我们观察到某个物理页面的硬件状态是：

```text
PA = 0x90000000

Linux MPT  = RW
OP-TEE MPT = RW
```

请问，下面哪一种情况正在发生？

| 场景 | Linux 权限 | OP-TEE 权限 |
|---|---|---|
| 系统启动时预共享 | RW | RW |
| Linux 刚刚共享给 OP-TEE | RW | RW |
| OP-TEE 正在处理 TA 参数 | RW | RW |
| OP-TEE 正处于 RPC 挂起 | RW | RW |
| TA 已经执行结束，MOBJ 被缓存 | RW | RW |
| RELEASE 请求尚未完成 | RW | RW |
| 旧授权没有正确撤销 | RW | RW |

这七种情况的硬件权限完全相同。

但是它们对应的下一步允许执行的操作完全不同。

仅仅读取 PMP 或 MPTE，无法判断：

- 谁是创建者？
- 谁是合法接收者？
- 授权属于哪一次业务事务？
- 接收者是否已经接受？
- 创建者是否仍然保留访问权限？
- 当前能否回收？
- 回收后应恢复成什么权限？
- 是否存在尚未结束的操作？

可以用一个非常简单的公式描述二者的区别。

硬件访问控制解决：

```
Permission(Domain, PA, AccessType) -> Allow/Deny
```

Memory Parcel 管理：

```
Transaction = { Identity, Owner, Receivers, Memory, Rights, Operation, State, Lifetime }
```

然后由可信框架根据 Transaction 的状态变化更新硬件 Permission。

---

# 七、实际案例一：OP-TEE 从 Linux 加载一个大型 TA

下面我们看一个真实存在于 OP-TEE 源码中的应用场景。

## 7.1 场景背景

假设你们的服务器平台提供了一个 Secure Management TA。

```text
secure_management.ta

Size = 3 MiB
```

TA 存储在 Linux 文件系统中。

```text
/lib/optee_armtz/<uuid>.ta
```

这里使用的是常见的 OP-TEE REE FS 部署路径，实际 RISC-V 产品可以采用不同目录。

Linux Application 第一次执行：

```c
TEEC_OpenSession(...);
```

OP-TEE 发现对应的 TA 尚未加载，需要通过 `tee-supplicant` 获取 TA 文件。

---

## 7.2 当前 OP-TEE 的真实源码

在：

[core/kernel/ree_fs_ta.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/kernel/ree_fs_ta.c#L220-L263)

存在：

```c
static TEE_Result rpc_load(...)
```

它主要完成以下工作。

```c
/* 第一次 RPC，查询 TA 大小 */
thread_rpc_cmd(OPTEE_RPC_CMD_LOAD_TA,
               2, params);

/* 分配 RPC Payload */
mobj = thread_rpc_alloc_payload(ta_size);

/* 获得对应的 VA */
ta = mobj_get_va(mobj, 0, ta_size);

/* 第二次 RPC，读取 TA 内容 */
thread_rpc_cmd(OPTEE_RPC_CMD_LOAD_TA,
               2, params);
```

Linux 用户侧的：

[tee-supplicant/src/tee_supplicant.c](https://github.com/OP-TEE/optee_client/blob/master/tee-supplicant/src/tee_supplicant.c#L292-L325)

则通过 `load_ta()` 和 `TEECI_LoadSecureModule()` 查询文件大小并加载 TA 内容。

---

## 7.3 方案 A：Static Shared Memory

假设系统预留了 4 MiB SHM。

```text
Total SHM      = 4 MiB
TA Payload     = 3 MiB
Other Usage    = 512 KiB
```

那么基本可以工作。

如果此时另一个 Trusted Thread 又需要加载 2 MiB 的 TA，就会遇到容量不足的问题。

可以通过：

- 扩大预留区域。
- 限制并发。
- 改造成分段加载。
- 等待其他请求释放资源。

解决这个问题。

这些方案都具有工程可行性。

---

## 7.4 方案 B：Dynamic SHM + 动态 PMP

假设 Linux 为 TA Payload 分配了 3 MiB 内存。

对应：

\[
3\ MiB / 4\ KiB = 768\ Pages
\]

如果物理页面连续，并且 PMP 有足够的可用 Entry，可以直接配置 PMP。

但是如果最终形成了 150 个独立物理区间，就可能无法使用 PMP 精确描述这些授权范围。

这个问题属于 PMP 的硬件表达能力限制。

---

## 7.5 方案 C：Dynamic SHM + Memory Parcel + SMMPT

现在看采用 RPMI Parcel 时的完整路径。

![](img/tee_supplicant_procedure.png)

在当前 RPMI 实验实现中，下面这条路径已经相当具体。

### OP-TEE 侧

[optee_rpmi_thread.c](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_thread.c#L295-L347)

```c
thread_rpc_alloc_payload()
    -> alloc_payload_with_shm_type()
    -> thread_rpc_cmd(SHM_ALLOC)
    -> mobj_rpmi_get_by_cookie()
    -> rpmi_shm_view_alloc()
    -> mobj_inc_map()
```

### Linux 侧

[rpmi_abi.c](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/optee/rpmi_abi.c#L359-L403)

```c
optee_rpmi_handle_rpc_shm_alloc()
    -> optee_rpc_cmd_alloc_suppl()
    -> optee_rpmi_shm_register()
    -> memory_share()
```

完成处理之后：

```c
thread_rpc_free_payload()
    -> mobj_dec_map()
    -> mobj_put()
    -> rpmi_shm_unregister()
    -> SHM_FREE
```

这就是一个真实的 **不依赖 CoVE，也可以使用 Memory Parcel 的 OP-TEE 场景**。

需要再次说明，公开的单 hart QEMU 实验环境使用预共享 RAM，目前能够验证软件协议和对象生命周期，上图中的真实动态 MPT 授权与撤权仍是目标集成方案。

---

## 7.6 这个案例中 Memory Parcel 带来了什么额外价值

单纯为了加载 3 MiB TA，传统 Dynamic SHM 也可以实现。

Memory Parcel 带来的额外价值主要包括：

1. Linux 与 OP-TEE 可以通过稳定的对象标识引用内存。
2. 固件掌握完整的物理页面授权记录。
3. OP-TEE 可以在真正需要时接受该对象。
4. 同一个 Parcel 可以被多个相关操作引用。
5. 可以明确区分接收方释放和创建方回收。
6. 下层可以从 PMP 演进到 SMMPT，业务 ABI 仍然保持相对稳定。
7. 后续可以扩展到更严格的权限和所有权操作。

不过，这个案例还没有体现 Memory Parcel 最有价值的能力，因为普通 SHARE 仍然允许 Linux 修改内存。

下面这个案例更能体现其安全语义。

---

# 八、实际案例二：OP-TEE 校验并安装一个大型固件镜像

这个场景与你们目前涉及的 RSS、安全启动、UEFI、设备固件管理方向更加接近。

假设服务器芯片中存在一个需要安全升级的设备。

```text
Device Firmware Image = 64 MiB
```

升级流程如下。

1. Linux 从网络获取固件镜像。
2. 将镜像交给 OP-TEE。
3. OP-TEE 验证固件签名、版本和完整性。
4. OP-TEE 将验证通过的固件提交给可信安装服务。
5. 完成设备固件升级。

这是一个假设的产品架构案例，用于分析内存保护需求。

## 8.1 使用普通 SHARE 会遇到什么问题

```mermaid
sequenceDiagram
    participant L as Linux
    participant S as Shared Memory
    participant T as OP-TEE
    participant D as Firmware Installer

    L->>S: 写入固件镜像 A
    T->>S: 读取镜像 A
    T->>T: 完成签名及完整性验证
    L->>S: 共享内容发生变化
    T->>S: 再次读取待安装内容
    T->>D: 提交安装数据
```

这里存在典型的 TOCTOU 问题。

```text
Time Of Check
Time Of Use
```

OP-TEE 校验时读取的内容，与设备安装时实际消费的内容，可能已经发生变化。

这种情况下，即使使用：

```text
Memory Parcel SHARE
```

也不能自动解决问题。

因为 SHARE 允许 Linux 保留写权限。

```text
Linux  = RW
TEE    = RW
```

---

## 8.2 传统解决方案

一个简单可靠的方案是将全部镜像复制到安全内存。

```c
secure_buffer = secure_malloc(image_size);

memcpy(secure_buffer,
       shared_buffer,
       image_size);

verify_image(secure_buffer);

install_image(secure_buffer);
```

验证和使用均针对同一个可信副本。

但如果镜像是 64 MiB，而 OP-TEE 的整个 Secure RAM 只有 32 MiB，这种实现就无法直接使用。

当然也可以设计经过认证的分块校验、受保护的流式安装等方案，这些方案在很多嵌入式产品中同样合理。

---

## 8.3 使用 Memory Parcel LEND

现在允许 Linux 将固件所在的物理页面独占地借给 OP-TEE。

```mermaid
sequenceDiagram
    participant L as Linux
    participant R as RDSM
    participant T as OP-TEE
    participant D as Trusted Installer

    L->>L: 准备固件镜像
    L->>R: CREATE LEND
    R->>R: 撤销 Linux 访问权限
    R->>R: 完成必要同步
    R-->>L: Parcel ID

    L->>T: 固件升级请求
    T->>R: ACCEPT
    R->>R: 授予 TEE 读取权限
    R-->>T: SUCCESS

    T->>T: 验证固件
    T->>D: 使用已验证的固件内容
    D-->>T: 安装完成

    T->>R: RELEASE
    R->>R: 撤销 TEE 权限

    L->>R: RECLAIM
    R->>R: 恢复 Linux 权限
    R-->>L: SUCCESS
```

整个过程的权限变化如下。

| 阶段 | Linux | OP-TEE |
|---|---|---|
| Linux 准备镜像 | RW | NONE |
| LEND 创建完成 | NONE | NONE |
| OP-TEE 接受 | NONE | R |
| 固件验证 | NONE | R |
| 固件安装 | NONE | R |
| RELEASE 完成 | NONE | NONE |
| RECLAIM 完成 | RW | NONE |

在这个设计中，固件镜像可以继续保留在原来的物理页面上。

同时，Linux 在验证与使用期间无法通过 CPU 修改这些页面。

这里还必须满足几个额外条件。

- Linux 控制的 DMA Master 也不能继续修改这些页面。
- IOMMU 或总线级访问控制必须配套。
- 所有旧访问和相关缓存同步必须完成。
- 可信安装组件必须使用同一份受保护的数据。
- 固件签名、版本和防回滚检查仍然必须执行。

这时候就体现出了 LEND 的真正价值。

**一块内存可以在不改变物理位置的情况下，暂时改变其安全归属和访问关系。**

这个能力对于大型模型、固件、受保护视频以及安全设备数据处理都有实际意义。

---

## 8.4 但是动态 PMP 能不能实现同样的 LEND？

当然可以。

只要：

- 物理区域能由 PMP 完整表达。
- 所有相关 hart 同步配置。
- 设备侧访问也得到控制。
- 固件维护所有权和状态。
- 异常退出能够恢复。
- 创建者无法提前回收。

你完全可以通过自定义 SBI 实现相同能力。

但是当你把这些功能全部补齐之后，你实际上已经自行实现了一套跨域借用协议。

Memory Parcel 的价值就在于统一这套协议，减少每个 OS、每个硬件厂商分别设计私有 ABI 的必要性。

---

# 九、实际案例三：多 REE、多 TEE 和安全加速器

这个场景更接近 RPMI TEE Service Group 的长远设计目标。

RPMI 工作稿明确考虑了：

- 单 REE 与单 TEE。
- 多 REE 与单 TEE。
- 多 REE 与多个 TEE。
- Hypervisor 参与。
- Proxied Endpoint。
- 加速器的特殊安全运行模式。

可以直接参考 [RPMI TEE Service Group 的设计目标](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L12-L61) 和 [Endpoints and Proxies](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L198-L221)。

需要注意，该工作稿的多个逻辑 Endpoint 可以分布在 REE/TEE 两个隔离域内，不能将其直接等同于任意数量的独立硬件 Supervisor Domain。

## 9.1 假设一个服务器平台存在多个虚拟机

```mermaid
flowchart TD

    subgraph REE["REE Isolation Domain"]
        VM1["Linux VM A"]
        VM2["Linux VM B"]
        VM3["Linux VM C"]
        HV["Hypervisor"]
        VM1 --> HV
        VM2 --> HV
        VM3 --> HV
    end

    FW["Trusted Framework / RDSM"]

    subgraph TEE["TEE Isolation Domain"]
        OS["OP-TEE"]
        K["Key Management"]
        AI["Secure AI Service"]
        V["Secure Video Service"]
        OS --> K
        OS --> AI
        OS --> V
    end

    HV --> FW
    FW --> OS
```

假设：

```text
VM A → 请求密钥服务
VM B → 请求安全 AI 推理
VM C → 请求受保护视频处理
```

这几个业务同时存在。

如果所有业务都直接共享一个没有进一步隔离的静态 SHM Pool，就需要额外解决：

- 不同 VM 的内存隔离。
- 不同客户端之间的 Buffer 身份区分。
- 不同服务的授权范围。
- VM 退出后的资源回收。
- VM 重启后的旧授权识别。
- 多个并发服务之间的冲突。
- Guest Physical Address 到实际物理页的转换。

静态预留仍然可以实现一部分功能，例如为每个 VM 建立独立固定共享窗口，但弹性和资源利用率会受到限制。

---

## 9.2 使用 Memory Parcel 管理不同业务

| Parcel | Creator | Receiver | Operation | Size |
|---|---|---|---|---:|
| P100 | VM A | Key Service | SHARE | 4 KiB |
| P101 | VM B | Secure AI | LEND | 128 MiB |
| P102 | VM C | Video Service | LEND | 32 MiB |
| P103 | VM A | Storage Service | SHARE | 64 KiB |

这里的数字是架构示例，实际实现受固件能力和 Parcel 大小限制。

假设 VM B 被销毁。

可信框架可以根据身份和 Parcel 记录查找与 VM B 关联的授权，执行相应的资源清理。

如果只有硬件层面的 PMP 或 MPTE，固件很难仅凭权限状态推导出哪些授权属于已经消失的 VM B。

这时候 Memory Parcel 所提供的对象身份和生命周期就非常有价值。

---

# 十、Memory Parcel 是不是专门为 CoVE 设计的

这个问题需要非常明确地区分。

**CoVE 确实存在与 Memory Parcel 相似的内存授权需求，但 CoVE 有自己独立的内存管理 ABI。**

当前 CoVE 规范中的 TVM 与 Host 内存共享流程，不要求通过 RPMI Memory Parcel 完成。

它们解决的是相近的问题，参与主体和协议边界存在区别。

---

## 10.1 回顾 CoVE 的基本架构

```mermaid
flowchart TB

    subgraph HOST["Hosting Supervisor Domain"]
        HOSTOS["Linux Host"]
        KVM["KVM / VMM"]
        HOSTOS --> KVM
    end

    subgraph CONF["Confidential Supervisor Domain"]
        TSM["TEE Security Manager"]
        TVM1["TVM A"]
        TVM2["TVM B"]
        TSM --> TVM1
        TSM --> TVM2
    end

    RDSM["M-mode RDSM"]

    MPT["Supervisor Domain Memory Protection"]

    KVM -->|"COVH"| TSM
    TVM1 -->|"COVG"| TSM
    TVM2 -->|"COVG"| TSM

    TSM --> RDSM
    RDSM --> MPT
```

在一种典型的 CoVE 部署架构中：

- RDSM 负责 Supervisor Domain 之间的隔离。
- TSM 负责管理 TVM。
- TSM 管理的 G-stage Page Table 负责 TVM 地址空间及 TVM 间的隔离。
- Host OS 和 VMM 位于 TVM 的不可信边界之外。

CoVE 也允许其他部署方式，具体的 TSM 与 RDSM 分层取决于平台实现。[riscv.org](https://riscv.org/wp-content/uploads/2025/10/RISC-V-Implementing-Application-Processor-TEEs-REV-1.pdf?utm_source=chatgpt.com#page=15)

---

## 10.2 CoVE 最典型的共享内存应用：VirtIO

假设 TVM 内运行一个普通的 Linux Guest。

Guest 需要通过 VirtIO Block Device 读取磁盘数据。

```text
TVM Linux
    ↓
virtio-blk
    ↓
Virtual Machine Monitor
    ↓
Host Storage Backend
```

但是 TVM 的内存默认受到保护。

```text
TVM Private Memory

TVM  = RW
Host = NONE
```

Host 中的 VirtIO Backend 无法直接访问 TVM 的私有 Buffer。

那么 Host 如何帮助 TVM 完成磁盘读写？

必须建立某种双方都可以访问的内存。

CoVE 的参考软件方案中，使用 SWIOTLB Bounce Buffer 支持这样的半虚拟化 I/O，并通过 COVG 定义的接口进行内存共享。[GitHub](https://github.com/rivosinc/cove/blob/main/README.md?plain=1\&utm_source=chatgpt.com)

---

## 10.3 CoVE 中的实际共享流程

```mermaid
sequenceDiagram
    participant G as TVM Linux
    participant T as TSM
    participant H as Host VMM
    participant V as VirtIO Backend

    G->>T: COVG SHARE MEMORY REGION
    T->>T: 校验 GPA 范围
    T->>H: 请求转换共享区域

    H->>T: 必要时移除原私有映射
    H->>T: COVH ADD TVM SHARED PAGES
    T->>T: 建立受控 G-stage 映射

    T-->>G: 共享区域可用

    G->>V: 使用共享 Bounce Buffer
    V-->>G: I/O 完成

    G->>T: COVG UNSHARE MEMORY REGION
    T->>H: 请求移除共享映射
    T->>T: 恢复机密地址空间属性
```

实际的 CoVE 规范中存在以下接口。

### Guest 侧

```c
sbi_covg_share_memory_region(
    unsigned long tvm_gpa_addr,
    unsigned long region_len
);
```

```c
sbi_covg_unshare_memory_region(
    unsigned long tvm_gpa_addr,
    unsigned long region_len
);
```

### Host 侧

```c
sbi_covh_add_tvm_shared_pages(
    unsigned long tvm_guest_id,
    unsigned long base_page_address,
    unsigned long tsm_page_type,
    unsigned long num_pages,
    unsigned long tvm_base_page_address
);
```

对于已经存在 Confidential Pages 映射的 GPA 区域，还涉及：

```c
sbi_covh_tvm_invalidate_pages();

sbi_covh_tvm_fence();

sbi_covh_tvm_remove_pages();
```

参考 [CoVE SBI Interface Specification](https://github.com/riscv-non-isa/riscv-ap-tee/blob/main/src/sbi_cove.adoc#L437-L461)。[GitHub](https://github.com/riscv-non-isa/riscv-ap-tee/blob/main/src/sbi_cove.adoc?utm_source=chatgpt.com)

这里有一个非常重要的细节。

CoVE 的共享操作可以改变一段 GPA 的机密属性，并移除原来的 Confidential Page，再映射新的 Non-confidential Page。

所以不能简单将其理解成：

```c
mpte_set_permission(original_spa, HOST_RW);
```

GPA 对应的实际物理页面可能发生变化。

这与 RPMI Memory Parcel 对特定物理内存资源的授权模型存在区别。

---

## 10.4 CoVE 与 Memory Parcel 的关系对照

| 维度 | RPMI Memory Parcel | CoVE |
|---|---|---|
| 主要服务对象 | REE / TEE Endpoint | TVM / Host / TSM |
| 主要使用场景 | TEE 服务调用及内存授权 | 机密虚拟机管理 |
| 创建或申请方 | Endpoint | Guest 或 Host，取决于操作 |
| 核心标识 | Parcel ID、Endpoint ID、Nonce | TVM ID、GPA、物理页 |
| 可信管理者 | RPMI TEE Framework | TSM、TSM Driver 等 |
| 内存共享 | SHARE | Shared Memory Region |
| 独占使用 | LEND | Confidential Memory 管理等机制 |
| 所有权变化 | DONATE | 页面转换、分配和回收 |
| 地址转换 | 依赖平台拓扑 | G-stage 是关键组成部分 |
| 硬件保护 | PMP、SMMPT 等 | SMMPT、PMP、G-stage 等 |
| 是否必须依赖 OP-TEE | 否 | 否 |
| 是否必须依赖 RPMI Parcel | 自身定义 | 否 |

从架构思想来看，二者都认识到了同一个问题。

**当两个软件主体不再互相信任时，物理内存的使用关系必须由一个更高可信度的组件进行仲裁。**

---

# 十一、CoVE 和 OP-TEE 同时存在时，Memory Parcel 会不会更加有价值

会，而且这可能是你们服务器平台未来值得研究的一个方向。

假设你们的产品将来需要支持以下业务。

```text
CoVE TVM
    ↓
访问平台提供的设备身份认证服务
    ↓
OP-TEE Key Management TA
    ↓
RSS / HSM
```

物理架构可能如下。

```mermaid
flowchart TB

    TVM["CoVE TVM"]
    HOST["Untrusted Host Linux"]
    TSM["TSM"]
    TEE["OP-TEE"]
    TA["Key Management TA"]
    RSS["RSS / HSM"]
    RDSM["M-mode RDSM"]

    TVM -->|"受控请求"| TSM
    HOST -->|"资源管理"| TSM
    TSM -->|"可信服务接口"| RDSM
    RDSM --> TEE
    TEE --> TA
    TA --> RSS
```

假设 TVM 中存在一份重要的业务数据，需要交给 OP-TEE 的安全服务处理。

如果使用普通 CoVE Shared Memory：

```text
TVM    = RW
Host   = RW
```

那么 Host 也有机会看到共享区域中的明文。

这可能不符合业务的机密性要求。

我们希望实现：

| 主体 | 对目标 Buffer 的权限 |
|---|---|
| TVM A | RW 或按协议暂时放弃 |
| Host Linux | NONE |
| TVM B | NONE |
| OP-TEE | 在授权期间 R/RW |
| 其他设备 | NONE |

这个场景就需要更加复杂的跨安全主体授权机制。

可以考虑：

1. TVM 向 TSM 请求使用可信平台服务。
2. TSM 验证 TVM 的身份和页面归属。
3. 可信组件建立限定接收者的授权记录。
4. RDSM 配置必要的硬件权限。
5. OP-TEE 接受授权并处理数据。
6. 完成后撤销访问权限。
7. 恢复 TVM 的内存关系。

这种授权对象完全可以借鉴 Memory Parcel 的设计。

但这里必须强调，**这是一个可能的扩展架构，不是当前 CoVE 与 RPMI TEE 规范已经定义好的标准直通流程。**

尤其当涉及 Host、Confidential Domain 和独立 OP-TEE Domain 三个硬件隔离域时，还需要额外设计可信身份、TSM 代理、跨域授权以及硬件隔离策略。

另外，OP-TEE 和相关服务能否接触 TVM 明文，也必须纳入 TVM 的信任策略和证明范围。仅仅获得硬件授权不会自动使该服务成为可信组件。

---

# 十二、其实 Arm 社区已经经历过类似的演进

站在你熟悉的 Arm 架构角度，这个问题可能更容易理解。

## 12.1 传统 TrustZone 模型

传统 OP-TEE 共享内存通常使用：

```c
OPTEE_SMC_GET_SHM_CONFIG
```

或者：

```c
OPTEE_MSG_CMD_REGISTER_SHM
OPTEE_MSG_CMD_UNREGISTER_SHM
```

在这种架构下，Linux 与 OP-TEE 具有相对固定的通信关系。

---

## 12.2 Arm FF-A 引入后的模型

随着 Secure Partition、SPMC、多个 VM 和更加复杂的安全服务出现，Arm FF-A 引入了完整的 Memory Transaction 机制。

```c
FFA_MEM_SHARE
FFA_MEM_LEND
FFA_MEM_DONATE

FFA_MEM_RETRIEVE_REQ

FFA_MEM_RELINQUISH
FFA_MEM_RECLAIM
```

OP-TEE 官方文档已经描述了 FF-A 共享内存注册、首次使用时 Retrieve、注销时 Relinquish 和 Reclaim 的实际流程。[OP-TEE documentation documentation](https://optee.readthedocs.io/en/latest/architecture/core.html?utm_source=chatgpt.com)

比较一下 RPMI。

| Arm FF-A | RISC-V RPMI TEE |
|---|---|
| `FFA_MEM_SHARE` | CREATE，SHARE 语义 |
| `FFA_MEM_LEND` | CREATE，LEND 语义 |
| `FFA_MEM_DONATE` | CREATE，DONATE 语义 |
| `FFA_MEM_FRAG_TX` 等分段机制 | APPEND 等分段操作 |
| `FFA_MEM_RETRIEVE_REQ` | ACCEPT |
| 后续分段 Retrieve | ACCEPT_MEMORY |
| `FFA_MEM_RELINQUISH` | RELEASE |
| `FFA_MEM_RECLAIM` | RECLAIM |
| Memory Handle | Parcel ID 等身份信息 |
| Endpoint ID | Endpoint ID |
| SPMC 等可信管理组件 | RPMI TEE Framework |

这些操作在概念上高度相似，具体 ABI、状态约束和权限细节不能直接互换。

所以如果从架构定位来看：

**RISC-V RPMI Memory Parcel 最值得对照学习的对象是 Arm FF-A Memory Transaction。**

而我们之前学习的 Arm CCA Realm Memory Management，则更适合用于对照 CoVE TVM Memory Management。

| Arm 架构 | RISC-V 对应研究方向 |
|---|---|
| TrustZone 固定安全内存划分 | PMP / 静态 Supervisor Domain |
| OP-TEE Legacy Shared Memory | 传统 OP-TEE SHM |
| FF-A Memory Transaction | RPMI Memory Parcel |
| FF-A SPMC | RPMI Framework 的部分职责 |
| GPT / GPC | SMMPT 的部分保护职责 |
| RMM | TSM |
| Realm | TVM |
| RMI / RSI | COVH / COVG |

这是功能层面的类比，各架构并非严格一一对应。

---

# 十三、什么时候应该使用 Memory Parcel

我们现在可以给出一个比较明确的工程选型标准。

| 产品需求 | Static SHM | Dynamic PMP | Memory Parcel + SMMPT |
|---|---|---|---|
| 单 Linux + 单 OP-TEE | 很合适 | 可选 | 可选 |
| 小型密钥管理服务 | 很合适 | 通常无需 | 通常无需 |
| 固定大小 RPC | 很合适 | 通常无需 | 可选 |
| 大型连续 Buffer | 可以 | 合适 | 可以 |
| 大量离散物理页面 | 需要复制等处理 | 较困难 | 合适 |
| 动态零拷贝 | 有局限 | 取决于物理布局 | 合适 |
| 单次调用独占借用 | 需要额外设计 | 可以实现 | 原生具备 LEND 语义 |
| 内存所有权转移 | 需要额外设计 | 可以实现 | 原生具备 DONATE 语义 |
| 多 VM 使用 TEE | 需要额外隔离设计 | 管理复杂 | 更适合统一授权管理 |
| 多 Endpoint 生命周期 | 需要自定义协议 | 需要自定义协议 | 已有协议支持 |
| 跨厂商 ABI 互操作 | 有局限 | 依赖接口标准化 | 更适合 |
| 与现有 OP-TEE RPMI 实验后端兼容 | 需要额外改造 | 可作为其保护后端 | 符合现有设计方向 |
| CoVE TVM 普通 VirtIO | 使用 CoVE 自身机制 | 可作为底层保护 | RPMI Parcel 非必需 |

---

# 十四、结合你们当前公司的项目，我会如何做技术决策

考虑到你们现在的环境：

- RISC-V Server SoC。
- 16 个 hart。
- 独立 RSS/HSM。
- OpenSBI。
- OP-TEE 移植。
- SMMPT 硬件适配。
- 后续可能支持 CoVE。
- 当前仍然处于预硅验证阶段。

我会把项目需求拆成三个相对独立的目标。

## 目标 A：证明 OP-TEE 可以在该芯片上正常运行

这个阶段完全可以使用预先划分的 Shared Memory，或者现有实验后端的预共享测试模式。

重点验证：

- Linux 与 OP-TEE 通信。
- Domain Switch。
- Trusted Thread。
- TA 加载。
- RPC。
- Secure Storage。
- RPMB。
- 多 hart 调用。
- xtest。

这个阶段没有必要让完整的动态物理授权成为所有 OP-TEE 功能验证的前置条件。

## 目标 B：证明 SMMPT 硬件功能正确

这个阶段甚至可以暂时脱离 OP-TEE。

编写最简单的两个 S-mode Payload：

```text
Supervisor Domain A
Supervisor Domain B
```

由 M-mode RDSM 动态控制：

```text
Page P0

A = RW   B = NONE
A = RW   B = RW
A = NONE B = RW
A = NONE B = NONE
```

独立验证：

- `mmpt`。
- SDID。
- MPTE Walk。
- XWR 更新。
- `MFENCE.PA`。
- Access Fault。
- 多 hart 同步。
- Domain Switch 后权限保持及撤销。

这一阶段同样不需要完整 Memory Parcel。

## 目标 C：证明跨 Domain 动态授权的软件栈完整

前两个目标稳定之后，再引入：

```text
Linux
    → Memory Parcel CREATE
    → OpenSBI / RDSM
    → SMMPT Grant
    → OP-TEE ACCEPT
    → TA Execution
    → RELEASE
    → SMMPT Revoke
    → RECLAIM
```

这个阶段才真正进入之前讨论的完整适配项目。

如果你们已经确定需要与社区 OP-TEE RPMI Backend 对齐，那么 Memory Parcel 的优先级应当提前，因为现有后端已经通过 Parcel ID 和 nonce 描述共享内存，连普通 Command Buffer 和 RPC Buffer 都建立在这套 ABI 上。[lwn.net](https://lwn.net/Articles/1098653/?utm_source=chatgpt.com)

如果目前的目标主要是尽快完成流片后的 Linux + OP-TEE 功能验证，则可以保留较简单的共享内存基线，与 SMMPT 动态授权开发并行推进。

---

# 十五、最后总结一下架构设计的本质

我们可以把整个技术演进归纳为五个问题。

| 技术 | 它所回答的问题 |
|---|---|
| Static Shared Memory | 双方在哪里交换数据？ |
| Dynamic Shared Memory | 能否直接使用运行时分配的内存？ |
| PMP | 当前 CPU 是否有权访问这段物理地址？ |
| SMMPT | 如何大规模、细粒度地控制物理页面访问权限？ |
| Memory Parcel | 谁将哪些内存，以什么权限，在什么生命周期内，授权给了谁？ |

我认为最值得你记住的是下面这句话。

> **传统 Shared Memory 主要解决跨安全环境的数据交换问题，Memory Parcel 进一步解决跨信任边界的内存资源授权与生命周期管理问题。**

当系统只有两个固定的参与者，权限关系从启动到关机都没有变化时，Memory Parcel 的额外价值确实有限。

当系统开始出现多个安全主体、动态页面授权、独占借用、内存所有权转移、安全设备以及独立生命周期时，我们就需要一套能够准确描述这些关系的协议。

至于 CoVE，它与 Memory Parcel 具有相似的设计动机，但拥有独立的标准接口。两者可以共享底层的 RDSM 和 SMMPT 管理能力，没有必要为了支持其中一个而强制引入另一个。
