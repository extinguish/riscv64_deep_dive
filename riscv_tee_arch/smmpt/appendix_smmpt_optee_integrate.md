# **RISC-V SMMPT Architecture 深度解析：从 Supervisor Domain 隔离到 OP-TEE 集成**

专题讲义 · RISC-V Security Architecture · Staff Engineer Level

## **一、首先明确：SMMPT 到底是什么？**

先给出一个核心结论：

**SMMPT 是 RISC-V Supervisor Domain 隔离架构中的物理内存访问保护机制。它通过 M-mode 管理的 Memory Protection Table（MPT），允许不同的 Supervisor Domain 使用独立的物理内存访问权限，从而在同一套 RISC-V Hart 上隔离 Linux、OP-TEE 等不同的 S-mode 软件环境。**

它不负责地址转换，而是对地址转换之后的物理地址实施安全权限检查。

从工程上看，SMMPT 的意义远不止增加一套内存保护表。它提供了一种基础能力：

**让传统上具有很大权限的 S-mode，也能够被划分为多个彼此不信任、受到 M-mode 约束的执行环境。**

对于 OP-TEE，这是一个非常重要的架构变化。

### **1.1 首先澄清规范名称**

在最新的 RISC-V Supervisor Domains Access Protection（SDAP）规范草案中：

- **SDAP**：Supervisor Domains Access Protection，是整个 Supervisor Domain 访问隔离架构。
- **Smsd**：Supervisor Domains 扩展，定义相关配置 CSR、MPT 和内存保护同步机制。
- **Smmpt34 / Smmpt43 / Smmpt52 / Smmpt64**：MPT 的不同地址空间保护模式。
- **MPT**：Memory Protection Table，实际存储物理地址访问权限的表。
- **RDSM**：Root Domain Security Manager，管理 Domain 及其隔离策略的 M-mode 可信软件。

因此，常说的 SMMPT，可以理解为 Supervisor Domain 架构中的 M-mode Memory Protection Table 技术。最新草案将其纳入 `Smsd` 扩展，而不是将 SMMPT 简单视为一个独立的、已经正式批准的 ISA 扩展。

截至 2026 年 11 月，我查到的公开工作组资料显示，相关规范已经推进到 v0.9.0 和最终架构审查阶段，但不能据此认定它已正式 ratified。实际开发需要锁定规范版本与 SoC RTL 实现版本。

[image](https://www.google.com/s2/favicons?domain=https://riscv.atlassian.net\&sz=32)

RISC-V Tech Hub+2



### **1.2 先用一张架构图理解它的位置**

概念架构图。MPT 检查与 MMU/PMP 等硬件机制组合执行；图中的串联仅用于表达逻辑关系，不代表固定的微架构流水线顺序。

设想某个 SoC 同时存在：

- Linux Domain：允许访问 Linux 的内核、用户空间及普通设备。
- OP-TEE Domain：允许访问 OP-TEE Core、Secure TA 和安全存储相关区域。
- Shared Memory：允许 Linux 和 OP-TEE 按约定共享部分内存。

虽然 Linux 和 OP-TEE 都可能运行在 S-mode，但 Linux 即使能够修改自己的 `satp`、构造任意页表，也不能因此获得 OP-TEE Private Memory 的访问权限。

因为最后还有一层 MPT 物理权限检查，而 Linux 无权修改 M-mode 管理的 MPT。

这就是 SMMPT 最重要的设计价值。

## **二、为什么 RISC-V 需要 SMMPT？**

先从传统 PMP 的局限性开始。

### **2.1 PMP 已经能够保护物理内存，为什么还不够？**

你熟悉的 PMP（Physical Memory Protection）具备以下能力：

- M-mode 配置 `pmpcfgN`、`pmpaddrN`。
- 对物理地址实施 R/W/X 权限检查。
- 根据 TOR、NA4、NAPOT 等方式匹配地址范围。
- 约束低特权级对物理内存的访问。

例如，M-mode 可以设置：

| 物理内存范围                    | Linux S-mode 权限 |
| ------------------------- | --------------- |
| `0x8000_0000–0x8FFF_FFFF` | RWX             |
| `0x9000_0000–0x90FF_FFFF` | No Access       |
| `0x9100_0000–0x91FF_FFFF` | RW              |

PMP 的问题不是无法实现安全隔离，而是扩展性。

假设两个 Domain 之间需要动态交换 4 KiB 内存页，并且存在数千个不连续的内存区域。

传统 PMP 面临三个困难：

1. **Entry 数量有限**：通常难以用少量 PMP Entry 描述大量零散页面。
2. **动态配置成本高**：Domain 切换和内存重分配可能涉及大量 PMP CSR 重编程。
3. **粒度与扩展性矛盾**：当系统存在多个彼此隔离的 Supervisor Domain 时，依靠固定数量的区域描述符会越来越困难。

而 MPT 采用内存驻留的多级表结构，能以较细的粒度管理大量物理区域，并允许不同 Domain 使用不同的 MPT Root。

因此：

**PMP 更适合少量、相对静态的物理区域保护；SMMPT 则面向可扩展、可动态配置的多 Domain 物理内存隔离。**

两者不是简单替代关系，而是可以协同工作。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **2.2 与 Arm TrustZone 的关系**

从你熟悉的 Arm TrustZone 角度看，SMMPT 所解决的问题有相似之处，但机制非常不同。

| 比较维度          | Arm TrustZone                  | RISC-V SMMPT / Supervisor Domain |
| ------------- | ------------------------------ | -------------------------------- |
| 隔离基础          | Secure / Non-secure 安全状态及系统级保护 | M-mode 管理的 Domain 与物理内存权限表       |
| OP-TEE 典型运行位置 | Secure EL1                     | 独立 Supervisor Domain 的 S-mode    |
| Linux 典型运行位置  | Non-secure EL1                 | 另一个 Supervisor Domain 的 S-mode   |
| 内存保护执行        | TZC/TZASC、互连、防火墙等              | MPT Checker，配合 PMP、系统级保护         |
| Domain 切换     | EL3 Monitor 参与安全世界切换           | M-mode RDSM 执行 Domain 切换         |
| 访问判断          | 安全状态、地址与访问权限等                  | 当前 Domain 的 MPT 权限及其他检查          |

有一点非常重要：

**SMMPT 本身并不等同于完整的 Arm TrustZone。**

它主要实现处理器发起访问的物理内存隔离。要建立完整的 TEE，还需要考虑 DMA、Interrupt、Domain Context、Secure Boot、设备归属和系统级访问控制。

换句话说，SMMPT 是构建 RISC-V TEE 的重要硬件基础，但不是完整的 TEE 软件框架。

## **三、SMMPT 的核心架构：Domain、mmpt CSR 与 MPT**

我们现在进入规范的关键技术部分。

### **3.1 一个 Supervisor Domain 包含什么？**

Supervisor Domain 不只是一个内存区域，也不是单纯的一个 SDID。

完整的 Supervisor Domain 可以抽象为：

\\[ Domain = \\{ExecutionContext,\ Memory,\ Devices,\ Interrupts,\ Policy\\} \\]

其中：

| 组成部分              | 主要内容                           | 管理者             |
| ----------------- | ------------------------------ | --------------- |
| Execution Context | GPR、S-mode CSR、执行状态            | RDSM            |
| Memory            | Private / Shared Memory、MPT 权限 | RDSM            |
| Devices           | MMIO、DMA、设备归属                  | RDSM + I/O 保护硬件 |
| Interrupts        | IMSIC/APLIC 资源、路由及委托           | RDSM            |
| Policy            | 创建、销毁、共享、所有权转移                 | 可信安全管理软件        |

需要特别理解的是：

一个 Domain 可以在不同时间运行于不同 Hart；一个 Hart 也可以在不同时间运行不同 Domain。

因此，Supervisor Domain 并不是一种新的 CPU Privilege Mode。

它是在现有 RISC-V Privilege Architecture 上，进一步建立的安全隔离维度。

### **3.2 MPT 配置寄存器：**`mmpt`

当前草案定义：

```
CSR: mmpt
CSR Number: 0x382
Privilege: M-mode
Width: MXLEN
```

RV64 下的 `mmpt` 布局如下：

mmpt · RV64 · 64 bits

三个最关键的字段：

**MODE：** 指定使用哪一种 MPT 保护模式。

**SDID：** Supervisor Domain Identifier，用于识别 Hart 上当前的 Supervisor Domain，特别是对 Hart-local 缓存状态进行区分。

**PPN：** MPT Root Table 所在的物理页号。

这里容易产生两个误解。

第一，`SDID` 不是在所有设备和 Hart 上都可以直接通用的全局 Domain ID。规范明确规定它是 Hart-local identifier，不能直接拿来标记全局可见的下游事务。

第二，`SDID` 不等于全部的保护策略。**决定某个物理地址能否访问的，是当前&#x20;**`mmpt`**&#x20;指向的 MPT 及其权限内容。**

此外，`SDIDLEN` 是实现定义的，甚至允许为零；软件必须检测实际实现能力，不能假定硬件一定提供 64 个可同时区分的 Domain ID。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **3.3 四种 MPT 模式**

| MPT 模式  | 支持架构 | 物理地址宽度 | MPT 层数 |
| ------- | ---- | ------ | ------ |
| Smmpt34 | RV32 | 34 bit | 2      |
| Smmpt43 | RV64 | 43 bit | 3      |
| Smmpt52 | RV64 | 52 bit | 4      |
| Smmpt64 | RV64 | 64 bit | 5      |

RV64 的 `MODE` 编码是：

```
MODE = 0 : Bare
MODE = 1 : Smmpt43
MODE = 2 : Smmpt52
MODE = 3 : Smmpt64
```

`Bare` 意味着不启用基于 MPT 的页面级访问保护，并不意味着 PMP 和其他保护全部失效。

所有模式也不要求 CPU 全部实现。例如 SoC 可以只实现 Smmpt43。软件必须考虑 `mmpt.MODE` 的 WARL 行为，写入不支持的模式后，应读取确认实际配置。

对于服务器 SoC，选择模式时首先应关注整个系统的 Supervisor Physical Address 范围，而不是根据 DRAM 容量简单选择。MMIO、PCIe 地址窗口、保留物理区域同样必须纳入考虑。

### **3.4 MPT 的基本结构：Radix Tree**

这里以 Smmpt43 为例。

它与 Sv39 的多级页表非常相似，但最重要的区别是：

**Sv39 Page Table 负责 VA → PA；Smmpt43 MPT 负责 PA → Access Permission。**

Smmpt43 · Physical Address 分解

每级表通常为 4 KiB，包含 512 个 64-bit MPTE。最后一级 Leaf MPTE 进一步指定一个 64 KiB 区域内各 4 KiB 页的权限。

这里有一个与 Sv39 不太一样、值得专门理解的设计。

Smmpt43 虽然将低 16 位作为 Range Offset，但**最小保护粒度仍然是 4 KiB，而不是 64 KiB**。

因为：

- 每个非 NAPOT Leaf MPTE 保存 16 组 `XWR` 权限。
- 每一组对应一个 4 KiB 页面。
- 16 × 4 KiB = 64 KiB。

设计者没有为每个 4 KiB 页面单独存储一条完整的 64-bit MPTE，而是把 16 个页面的权限压缩在一个 64-bit MPTE 中。

这是 MPT 与一般地址转换页表相比，非常有代表性的优化。

### **3.5 MPTE 的实际格式**

Smmpt43 的 Non-leaf MPTE 大致包含：

```
V = 1
L = 0
PPN = Next-level MPT Table
Reserved = 0
```

Leaf MPTE 的布局是：

```
Bit [0]       V
Bit [1]       L
Bit [2]       N
Bit [7:3]     Reserved
Bit [55:8]    XWR[0] ... XWR[15]
Bit [63:56]   Reserved
```

其中：

- `V`：Entry 是否有效。
- `L`：是否为叶子 Entry。
- `N`：是否使用 NAPOT 格式。
- `XWR[i]`：第 i 个 4 KiB 页面对应的 Execute、Write、Read 权限。

XWR 权限编码：

| XWR   | 访问权限                   |
| ----- | ---------------------- |
| `000` | No Access              |
| `001` | Read                   |
| `010` | Reserved               |
| `011` | Read + Write           |
| `100` | Execute                |
| `101` | Read + Execute         |
| `110` | Reserved               |
| `111` | Read + Write + Execute |

注意：MPT 的 `W=1、R=0` 编码保留，不应随意使用。

而且 `MXR` 等虚拟内存机制不能绕过 MPT 自身的权限解释。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **3.6 一个真正的地址访问实例**

假设：

```
Current Domain = OP-TEE

mmpt.MODE = Smmpt43
mmpt.PPN  = Root MPT PPN

Requested PA = 0x9000_5000
Access Type  = Store
```

那么 MPT Lookup 分解如下：

```
uint64_t pa = 0x90005000;

uint64_t pn2 = (pa >> 34) & 0x1ff;
uint64_t pn1 = (pa >> 25) & 0x1ff;
uint64_t pn0 = (pa >> 16) & 0x1ff;

uint64_t slot = (pa >> 12) & 0xf;
```

得到：

```
pn2  = 0
pn1  = 0x48
pn0  = 0
slot = 5
```

硬件的概念性操作可以表示为：

```
root = mmpt.PPN << 12;

mpte2 = read_mpte(root + pn2 * 8);
mpte1 = read_mpte((mpte2.PPN << 12) + pn1 * 8);
mpte0 = read_mpte((mpte1.PPN << 12) + pn0 * 8);

perm = mpte0.XWR[slot];

if (!(perm & MPT_WRITE))
    raise_access_fault();
```

以上是为了教学而简化的伪代码，假设所有非叶子 Entry 均有效，且最后一级是普通 Leaf。真实硬件还必须处理 Reserved Bits、NAPOT、上层 Leaf、PMA/PMP 等检查。

假设最终：

```
XWR[5] = 011
```

说明对应页面可读、可写，不可执行。

那么这次 Store 被允许。

反之，如果 Linux Domain 的 MPT 中，这个物理地址对应：

```
XWR[5] = 000
```

即使 Linux 用 Sv39 将该物理地址映射到了自己的 Virtual Address Space，最终仍然会发生访问异常。

这就实现了真正的跨 Supervisor Domain 物理隔离。

### **3.7 大页与 NAPOT 的作用**

MPT 还支持更大范围的 Leaf Protection。

以 RV64 为例：

| MPT 模式  | 可表示的常规保护页面尺寸      |
| ------- | ----------------- |
| Smmpt43 | 4 KiB、2 MiB、1 GiB |
| Smmpt52 | 上述尺寸 + 512 GiB    |
| Smmpt64 | 上述尺寸 + 256 TiB    |

其中 `N=1` 的 NAPOT Leaf 用来表达多个连续 Entry 组成的更大范围，并帮助硬件缓存访问权限。

这对服务器平台很重要。因为服务器可能有大量连续的 DRAM，而不应该为了记录相同的权限，始终展开为大量 4 KiB 粒度的 Entry。

不过，不能把 NAPOT 简单理解为“一个 Entry 可以任意指定一段自然对齐的内存”。合法的 `G` 编码和连续 Entry 一致性都受到具体模式约束。

## **四、SMMPT 与 MMU、PMP 之间到底是什么关系？**

这是理解整个技术方案的核心。

### **4.1 三套机制分别负责什么？**

| 机制             | 基本功能                | 控制权限            |
| -------------- | ------------------- | --------------- |
| MMU / `satp`   | VA → PA、进程隔离        | 当前 Domain 内的 OS |
| PMP / Smepmp   | 物理范围权限检查            | M-mode          |
| SMMPT / `mmpt` | 按 Domain 进行物理页面访问检查 | M-mode RDSM     |

对于一次来自 S-mode 的内存访问，可以抽象为：

\\[ Allowed = MMU\_{allow} \land PMP\_{allow} \land MPT\_{allow} \land PMA\_{allow} \\]

只要其中任何一个机制拒绝访问，最终就不能成功访问目标物理内存。

需要强调两个细节。

首先，MPT 对 CPU 访问使用的是最终物理地址，而不是 Linux 的虚拟地址。

其次，规范并不要求硬件必须严格按照“MMU 完成后才启动 MPT”的串行流水线实现。微架构可能并行检查、缓存结果或优化 Page Walk。上述公式表达的是逻辑上的权限组合关系。

### **4.2 M-mode 为什么特殊？**

`mmpt` 的访问权限检查主要作用于 **effective privilege mode 低于 M-mode** 的访问。

因此，RDSM 在 M-mode 运行时可以管理相关 MPT，并且在通常的安全模型下能够访问各个 Domain 的物理内存。

但这不是说 M-mode 完全不受任何保护。PMP、Smepmp、MPRV，以及 SoC 级防火墙仍然可能对相应的访问施加限制。

其中值得记住的是：

当 M-mode 使用 `mstatus.MPRV` 让数据访问按照 S/U effective privilege 进行时，不能简单假定访问仍按普通 M-mode 的 MPT 豁免规则处理。

这也是为什么安全监控器必须十分谨慎地管理 `mstatus` 和其他上下文状态。

### **4.3 MPT 访问异常由谁处理？**

规范草案的重要设计是：

**MPT 权限违规由 M-mode 的 RDSM 处理，而不是让发生违规的 S-mode Domain 自行决定是否忽略。**

MPT Lookup 失败会产生与原始操作对应的 Access Fault。例如：

| 原始访问              | 异常类型                     |
| ----------------- | ------------------------ |
| Instruction Fetch | Instruction Access Fault |
| Load              | Load Access Fault        |
| Store / AMO       | Store/AMO Access Fault   |

RDSM 负责处理这些故障，并决定终止 Domain、报告错误、注入适当的虚拟异常或执行平台定义的恢复流程。

需要注意，单靠 `mcause` 的 Access Fault 编码未必能区分 PMP、PMA、MPT 等所有故障来源。驱动和调试方案必须核实 RTL 是否提供额外的 Fault Syndrome、状态寄存器或日志。

## **五、MPT 更新与缓存同步：**`MFENCE.PA`**&#x20;/&#x20;**`MINVAL.PA`

这是实际工程实现中极其重要、也容易出现安全漏洞的部分。

### **5.1 为什么修改 MPTE 之后还需要 Fence？**

你已经熟悉 RISC-V 的：

```
sfence.vma
hfence.gvma
hfence.vvma
```

这些指令主要负责虚拟地址翻译相关的同步。

但 SMMPT 引入了另外一种缓存状态：

**Memory Protection Table Cache。**

处理器为了避免每一次 Load/Store 都遍历 MPT，可能把 MPT Lookup 结果缓存在类似 TLB 的结构中。

假设：

```
Time T0:
  Linux MPT[PA] = RW

Time T1:
  RDSM changes Linux MPT[PA] = No Access

Time T2:
  Linux accesses PA again
```

如果没有正确的缓存同步，T2 时处理器可能仍然使用旧的 RW 权限。

对于普通 MMU，这会导致地址翻译错误。

但对于 TEE，问题更加严重：

**一个已经撤销的物理地址访问权限，可能在缓存里继续生效，从而造成跨 Domain 信息泄露。**

### **5.2&#x20;**`MFENCE.PA`

规范定义 `MFENCE.PA` 来同步 MPT 的修改。

它只能在 M-mode 执行，包含两个操作数：

- `rs1`：指定物理地址。
- `rs2`：指定 SDID。

不同组合可以控制同步范围：

| rs1  | rs2  | 同步范围             |
| ---- | ---- | ---------------- |
| x0   | x0   | 所有 Domain、所有地址   |
| x0   | 非 x0 | 指定 SDID 的全部地址    |
| 非 x0 | x0   | 指定物理地址，所有 Domain |
| 非 x0 | 非 x0 | 指定地址、指定 SDID     |

示意：

```
# 所有 MPT 地址空间的同步
mfence.pa x0, x0

# 对指定物理地址和 SDID 执行同步
# a0 = PA, a1 = SDID
mfence.pa a0, a1
```

这里使用的是规范中的汇编助记符；实际工具链能否识别，需要确认对应扩展支持情况。

`MFENCE.PA` 不仅仅是普通的内存写屏障。它还保证当前 Hart 上，之前已经可见的 MPT Stores 与后续隐式 MPT 读取之间的顺序关系。

### **5.3&#x20;**`MINVAL.PA`

为了优化批量失效操作，还定义了 `MINVAL.PA`。

其设计思路类似 `SINVAL.VMA`。

典型序列是：

```
sfence.w.inval

minval.pa a0, a1

sfence.inval.ir
```

三个阶段分别完成：

1. 将先前的写入与后续失效指令建立必要的顺序关系。
2. 对指定地址和 SDID 的缓存状态进行失效操作。
3. 确保失效操作与后续隐式 MPT 读取正确排序。

这允许软件将多个失效操作批量执行，减少同步成本。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **5.4 一个必须理解的细节：Local Fence 不等于 Global Shootdown**

假设 SoC 有 16 个 Hart。

```
Hart 0: Linux Domain
Hart 1: Linux Domain
Hart 2: OP-TEE Domain
Hart 3: OP-TEE Domain
...
```

如果 Hart 0 所运行的 M-mode RDSM 修改了 Linux 的某个 MPTE：

```
PA = 0x9000_0000
Permission: RW → No Access
```

仅仅在 Hart 0 执行一次 `MFENCE.PA`，不能直接假定其他 15 个 Hart 上缓存的旧权限都失效了。

必须根据哪些 Hart 可能缓存该 Domain 的权限，进行对应的跨 Hart 同步。

这通常意味着：

```
RDSM 更新 MPT
       |
       v
识别受影响的 Hart
       |
       v
通过 IPI / 可信调度机制
请求目标 Hart 执行 MPT Fence
       |
       v
等待所有必要的同步完成
       |
       v
完成访问权限撤销
```

如果存在 DMA，还需要同步相应的 I/O MPT Checker 缓存。

**因此，SMMPT 的完整实现不是一个简单的&#x20;**`mmpt`**&#x20;CSR Driver，而是一套包括权限管理、缓存同步和安全资源生命周期的系统。**

对 Invalid → Valid 的特殊可见性保证，规范允许某些情况下省略显式失效；但对权限撤销、Valid → Invalid、修改已有效的 MPTE，不能套用这一优化。

特别是在安全内存重新分配的场景下，建议第一版实现优先采用保守的完整同步策略，性能优化放在隔离正确性验证之后。

## **六、SMMPT 如何实现两个 S-mode Domain 的切换？**

这是后续 OP-TEE 集成最关键的架构问题。

### **6.1 Domain Switch 不等于 Privilege Switch**

在传统 RISC-V 中：

```
Linux S-mode
    |
    | ECALL
    v
OpenSBI M-mode
    |
    | MRET
    v
Linux S-mode
```

而在多 Domain 场景：

```
Linux S-mode (Domain A)
    |
    | ECALL
    v
RDSM M-mode
    |
    | Save Domain A
    | Restore Domain B
    | Switch MPT context
    v
OP-TEE S-mode (Domain B)
```

这里发生了两件事情：

1. Privilege 从 S → M → S。
2. Security Domain 从 A → B。

两者是相互关联、但本质不同的两个操作。

### **6.2 仅仅写入&#x20;**`mmpt`**&#x20;能完成 Domain Switch 吗？**

不能。

写入 `mmpt` 可以改变活动 MPT 的配置，但完整 Domain Switch 还涉及：

| 上下文                  | 为什么需要管理                  |
| -------------------- | ------------------------ |
| GPR / PC             | 保证 Linux 与 OP-TEE 执行状态独立 |
| `sstatus`            | 保证特权状态不交叉污染              |
| `satp`               | 两个 Domain 的虚拟地址空间可能不同    |
| `stvec` / `sscratch` | 各自独立处理 Trap              |
| `sie` / `sip` 等      | 中断状态与委托需要正确管理            |
| `mmpt`               | 切换当前物理内存访问保护策略           |
| MPT Cache            | 防止使用旧 Domain 权限          |
| FPU / Vector         | 防止寄存器数据泄漏                |
| 设备及中断上下文             | 保证跨 Domain 资源隔离          |

另外，Domain ID 与 ASID、VMID 之间也存在关联。

规范明确扩展了相关 Fence 指令的语义：在 Supervisor Domain 场景中，有效的地址空间标识可理解为包含 SDID 与 ASID/VMID。

这意味着不能简单用“Linux 和 OP-TEE 的 ASID 不同”来替代 Domain 隔离，也不能忽视 SDID 复用时的缓存失效。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **6.3 一个概念性 Domain Switch 实现**

下面不是 OpenSBI 当前的实际函数，而是用于解释职责划分的设计伪代码。

```
struct domain {
    unsigned long id;
    unsigned long mpt_root_pa;
    unsigned long s_mode_entry;
    struct domain_cpu_ctx *cpu_ctx;
};

void rdsm_switch_domain(struct domain *from,
                        struct domain *to)
{
    /*
     * Preconditions:
     *  - running in M-mode
     *  - interrupts controlled
     *  - all shared state is synchronized
     */

    save_supervisor_context(from->cpu_ctx);

    /*
     * Context transition:
     * MPT cache management is required when
     * MPT content or SDID reuse makes it necessary.
     */
    synchronize_mpt_if_needed(from, to);

    write_mmpt(make_mmpt(to->mpt_root_pa,
                         to->id));

    restore_supervisor_context(to->cpu_ctx);

    /*
     * Restore the target execution state,
     * then return to S-mode.
     */
    return_to_supervisor();
}
```

这段代码只是控制流程抽象，不包含真正的安全上下文保存、CSR 切换顺序、Trap 安全处理以及并发协议。

特别需要注意，**修改&#x20;**`mmpt`**&#x20;本身并不会自动完成所需的内存排序操作**，必须根据实际的 MPT 修改和 SDID 使用方式安排 Fence。

## **七、SMMPT 还需要哪些配套硬件？**

如果只关注 Hart 对 DRAM 的访问，就容易忽略真实 SoC 中的其他访问路径。

### **7.1 IO-MPT：解决 DMA 绕过 CPU 检查的问题**

假设：

```
Linux CPU:
  Cannot access OP-TEE Private Memory
```

但 Linux 控制一块支持 DMA 的设备。

如果这块设备可以绕过 MPT，直接发起物理地址访问，那么 Linux 仍然可能利用 DMA 读取 OP-TEE 内存。

所以必须区分：

```
CPU initiated access:
    MMU + PMP + MPT

Device initiated access:
    IOMMU + IO-MPT / IOPMP / System Firewall
```

最新草案的 IO-MPT Checker 包括两个核心功能：

- SDCL（Supervisor Domain Classifier）：根据设备请求上下文确定所属 Supervisor Domain。
- MPT Check：对设备或 IOMMU 发起的物理访问应用对应 Domain 的 MPT 权限。

需要注意，设备能够在没有 Hart 正在运行其所属 Domain 时继续 DMA，所以不能简单复用某个 Hart 当前活动的 `mmpt` 寄存器作为设备访问控制依据。

对于你的服务器 SoC 项目，需要向 RTL 团队明确确认：DMA 是否通过 IO-MPT、IOPMP 或其他等价机制受到约束，以及所有 Master 是否都处于保护覆盖范围内。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **7.2 Interrupt Isolation**

多 Domain 系统中，中断同样存在隔离问题。

例如：

```
Device A → Linux Domain
Device B → OP-TEE Domain
```

不能简单让 Linux 通过重新配置中断控制器，把 Device B 的中断导向 Linux。

`Smsdia` 提供了 Supervisor Domain Interrupt Assignment 能力，涉及：

- IMSIC 中的 Supervisor Interrupt Domain。
- APLIC 中断域分配。
- 与 Domain 对应的中断资源选择。
- 由 RDSM 管理的中断路由和委托。

需要区分两个概念：

**SDID 是当前 Hart 上的 Supervisor Domain Identifier；SIDN 是 Supervisor Interrupt Domain Number。**

二者不能直接视为同一个编号。

如果 SoC 尚未实现相应的多 Domain AIA 能力，那么第一阶段可以由 RDSM 在 M-mode 中集中处理并转发相关中断，但必须设计正确的隔离和上下文恢复逻辑。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



# **第二部分：如何把 SMMPT 集成到 OP-TEE？**

前面是规范与硬件原理。现在进入工业实现层面。

## **八、首先确定最重要的架构决策：SMMPT Driver 应该放在哪里？**

这里我的建议很明确：

**不要把 SMMPT 的底层权限配置 Driver 直接设计成运行在 S-mode OP-TEE Core 中的普通驱动。应该将 MPT 权限管理和 Domain 切换的可信控制逻辑放在 M-mode RDSM，OP-TEE 则通过受控接口提出资源管理请求。**

原因非常直接。

`mmpt` 是 M-mode CSR。

OP-TEE 如果作为独立 Supervisor Domain 运行在 S-mode，本身不应该拥有随意修改 Domain 隔离规则的能力。

如果允许 OP-TEE 随意修改全系统 MPT，那么多个 Domain 的隔离边界就会失去意义。

### **8.1 推荐的完整系统架构**

建议的职责划分。RSS 为独立可信硬件模块；主核上的 M-mode RDSM 管理 Supervisor Domain；Linux 和 OP-TEE 运行在相互隔离的 S-mode Domain。

这里特别需要强调 RSS 与 RDSM 的区别：

RSS 负责 Root of Trust、固件认证、密钥等基础信任服务；RDSM 负责在主核上运行时的 Domain 调度与访问隔离。

两者可以合作，但并不是同一个概念。

### **8.2 软件职责划分**

| 软件组件                     | 主要职责                                 |
| ------------------------ | ------------------------------------ |
| RSS Firmware             | 可信启动、密钥、根信任策略                        |
| OpenSBI / RDSM           | Domain 创建、MPT 配置、Context Switch、权限撤销 |
| OP-TEE Core              | Trusted OS、TA 管理、Secure Services     |
| Linux OP-TEE Driver      | TEE 调用、共享内存管理与 RPC                   |
| Platform Security Driver | IO-MPT、Device Assignment、系统级安全保护     |

OP-TEE 自己的 `core_mmu` 应继续管理 OP-TEE Domain 内的虚拟地址映射。

MPT 主要负责将 OP-TEE 整个 Domain 与 Linux 等其他 Domain 隔离。

不要将两者的职责混合。

## **九、OP-TEE 启动阶段如何建立 SMMPT 隔离？**

假设系统具有：

```
RSS
  |
  v
Verified M-mode Firmware
  |
  v
RDSM initialization
  |
  +---- Create Linux Domain
  |
  +---- Create OP-TEE Domain
  |
  v
Initialize OP-TEE
  |
  v
UEFI / Linux Boot
```

这只是参考启动流程，不意味着每个 SoC 都必须按这个固定顺序实现。

其中 MPT 初始化最好在任何不可信 S-mode 软件获得执行权限之前完成。

### **9.1 第一步：定义 Physical Memory Ownership**

例如，假设物理内存布局为：

| PA 范围（示例）                 | Owner       | Linux MPT | OP-TEE MPT |
| ------------------------- | ----------- | --------- | ---------- |
| `0x8000_0000–0x8FFF_FFFF` | Linux       | RWX       | No Access  |
| `0x9000_0000–0x90FF_FFFF` | OP-TEE      | No Access | RWX        |
| `0x9100_0000–0x910F_FFFF` | Shared      | RW        | RW         |
| `0x9200_0000–0x9200_FFFF` | Secure MMIO | No Access | RW         |
| MPT 自身所在内存                | RDSM        | No Access | No Access  |

注意，这只是为了说明权限模型的简化例子。实际部署中不宜将整个 OP-TEE 区域统一配置为 RWX，而应按代码、只读数据、可写数据、堆栈等分别配置最小必要权限。

### **9.2 第二步：M-mode 构建 MPT**

RDSM 分别创建：

```
Linux MPT Root
OP-TEE MPT Root
```

例如：

```
/* Design pseudocode */

linux_domain.mpt_root =
    mpt_create();

optee_domain.mpt_root =
    mpt_create();

mpt_map(linux_domain.mpt_root,
        LINUX_MEM_PA,
        LINUX_MEM_SIZE,
        MPT_RWX);

mpt_map(optee_domain.mpt_root,
        OPTEE_MEM_PA,
        OPTEE_MEM_SIZE,
        MPT_RWX);

mpt_map(linux_domain.mpt_root,
        SHM_PA, SHM_SIZE, MPT_RW);

mpt_map(optee_domain.mpt_root,
        SHM_PA, SHM_SIZE, MPT_RW);
```

注意这段代码中的 `mpt_create()`、`mpt_map()` 是建议的抽象接口，并非现有 OpenSBI 的已核实公开 API。

正式代码必须实现：

- 表项编码、保留位检查与地址对齐。
- Non-leaf / Leaf 的创建和拆分。
- 物理地址范围校验及溢出检查。
- 同步与锁保护。
- MPT Root 的权限保护。
- 错误时 Fail-closed。

### **9.3 第三步：配置 Domain 并启动 OP-TEE**

在进入 OP-TEE S-mode 之前，RDSM 必须保证：

```
Current Hart
    |
    +-- Supervisor Context = OP-TEE
    |
    +-- mmpt = OP-TEE MPT Root / SDID
    |
    +-- satp = valid OP-TEE translation state
    |
    +-- Interrupt Context = OP-TEE policy
    |
    +-- Enter OP-TEE S-mode
```

这样 OP-TEE 从第一条需要隔离保护的 S-mode 指令开始，就受到正确的 MPT 策略约束。

在一个典型设计中，OP-TEE 不需要在启动时直接执行 `csrw mmpt`。

它所需要的是：M-mode 在进入其 Domain 前已经建立正确的安全运行环境。

## **十、Linux 如何调用另一个 Supervisor Domain 中的 OP-TEE？**

这是另一条主线：Communication。

内存隔离不等于 Domain 间通信。

### **10.1 传统 Arm OP-TEE 调用路径**

```
Linux CA
   |
   v
Linux OP-TEE Driver
   |
   | SMC
   v
Secure Monitor
   |
   v
OP-TEE Core
   |
   v
Trusted Application
```

### **10.2 RISC-V Supervisor Domain 下的方案**

一种正在推进的标准化实现路径是：

```
Linux CA
   |
   v
Linux OP-TEE Driver
   |
   v
SBI MPXY / RPMI TEE_CALL
   |
   | ECALL
   v
M-mode OpenSBI / RDSM
   |
   | Domain Switch
   | Linux → OP-TEE
   v
OP-TEE Core
   |
   v
Trusted Application
```

这里有一项值得关注的社区进展。

2026 年 9 月，NXP 开发者提交了 Linux RFC Patch Series：**RISC-V support over the RPMI TEE service group**。

该方案计划通过 SBI MPXY 承载 RPMI TEE Service Group，将既有 OP-TEE SMC ABI 的寄存器参数传递到 M-mode Firmware，再由 Firmware 执行 Domain Switch。

它尽可能重用 OP-TEE 现有 Message Protocol、RPC 和 Shared Memory 机制。

但截至这份 RFC 的公开状态，RPMI v2.0 TEE Service Group 仍在发展，OpenSBI Framework 与 OP-TEE OS 返回路径的部分工作也在独立推进，因此不能将其描述为所有 RISC-V SoC 已经可以直接使用的成熟标准实现。

[image](https://www.google.com/s2/favicons?domain=https://lists.openwall.net\&sz=32)

lists.openwall.net



这对于你的项目非常重要，因为它决定后续应尽量对齐哪一种通信 ABI，而不是自己设计一套难以维护的私有 ECALL。

### **10.3 OP-TEE 侧真正需要做什么？**

对于已经具备基础 RISC-V Port 的 OP-TEE，主要需要解决：

1. RDSM 进入 OP-TEE 时的参数与 ABI。
2. OP-TEE 返回 RDSM 的执行路径。
3. RPC 过程中如何退出并重新进入 Domain。
4. Foreign Interrupt 发生时怎样保存和恢复安全上下文。
5. 多 Hart 同时调用 OP-TEE 的并发控制。
6. Shared Memory 的有效性、安全性及生命周期。

我特别建议关注 OP-TEE 源码中的：

- `core/arch/riscv/kernel/entry.S`
- `core/arch/riscv/kernel/thread_rv.S`
- `core/arch/riscv/` 下的启动、MMU 和平台适配代码

当前公开的 RISC-V `entry.S` 中已经存在 `CFG_RISCV_S_MODE`、`CFG_RISCV_SBI` 等相关代码路径，包含 `sbi_init`、`core_init_mmu_map` 和 `enable_mmu` 等关键步骤。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



因此，SMMPT 集成的正确方向不是重写 OP-TEE 的内部 MMU，而是让 S-mode OP-TEE 正确运行在 RDSM 建立的 Domain 环境中。

## **十一、动态 Shared Memory：OP-TEE 集成中最值得深入的难点**

这里可以设计一个真正的工业场景。

Linux 希望向 OP-TEE 提交一个 4 KiB Buffer，用于完成某项安全操作。

### **11.1 第一种方案：固定共享区域**

最简单的方式：

```
Linux Private Memory
       |
       v
Fixed Shared Memory
       |
       v
OP-TEE
```

RDSM 在启动时提前将固定区域配置为：

```
Linux MPT: RW
OP-TEE MPT: RW
```

这种设计适合第一阶段 Bring-up。

它对运行时 MPT 修改要求低，也便于验证 Linux/OP-TEE 的基本 RPC 流程。

缺点是固定共享区可能浪费内存，也不适合各种复杂的动态缓冲区场景。

### **11.2 第二种方案：动态共享**

在动态方案中：

```
Linux allocated Page
        |
        v
Request Shared Memory
        |
        v
RDSM validates request
        |
        v
MPT update
        |
        v
OP-TEE accesses shared page
        |
        v
Revoke Shared Memory
```

这里最重要的不是简单地把某个 MPTE 改为 RW。

而是必须建立可信的资源管理状态机。

例如：

```
PRIVATE
   |
   | Validated Share Request
   v
SHARING_IN_PROGRESS
   |
   | Complete MPT / IOMPT synchronization
   v
SHARED
   |
   | Unshare Request
   v
REVOKING
   |
   | Block new access
   | Drain existing users
   | Revoke access
   | Complete cache invalidations
   v
PRIVATE
```

尤其是撤销过程，必须明确什么时候可以安全地释放或者重用共享页面。

如果 OP-TEE 仍然能够访问一块已经被 Linux 重新分配给其他任务的页面，就可能出现跨安全边界的 Use-after-free。

反过来，如果 OP-TEE 把敏感数据写入共享页面后没有清除，也可能发生信息泄露。

因此需要同步考虑：

- 页面所有权与授权是否分离。
- 共享请求是否可信、是否来自合法 Domain。
- 页表及 MPT 的权限是否一致。
- CPU MPT Cache 与 I/O MPT Cache 是否都已同步。
- DMA 是否已经停止或排空。
- 页面是否被其他执行上下文引用。
- 回收时是否需要清零。
- 共享 Buffer 能否包含指针、长度等不可信参数。

### **11.3 为什么 Shared Memory 不是 Secure Memory？**

一个经常出现的设计错误是：

认为只要 Shared Memory 可以被 OP-TEE 访问，它就属于可信内存。

实际上：

**Linux 与 OP-TEE 共同可写的共享区域，在 OP-TEE 安全模型中仍然应按不可信输入处理。**

MPT 只保证允许哪些 Domain 进行访问，不保证 Linux 不会在 OP-TEE 校验数据之后再修改数据。

因此，OP-TEE 对共享内存仍然需要严格的长度检查、参数复制、TOCTOU 防护以及 Cache Coherency 处理。

## **十二、多 Hart 和 SMP 对 SMMPT 集成的影响**

假设你的 SoC 有 16 个 Hart。

Linux 与 OP-TEE 可以在不同时间使用这些 Hart，甚至在不同 Hart 上同时运行。

此时至少有三个设计问题。

### **12.1 MPT 是 Per-Hart 还是 Per-Domain？**

需要区分：

- `mmpt`：是 Hart-local 的 CSR 状态。
- MPT Root：是物理内存中的数据结构。
- Supervisor Domain：是逻辑上的安全执行实体。

多个 Hart 可以在运行同一个 Domain 时指向同一份 MPT Root。

因此通常不需要为每个 Hart 单独复制一整套 MPT。

但每个 Hart 必须具有正确的活动 Domain 配置。

### **12.2 如何同步修改共享的 MPT？**

假设 Hart 0 修改某个 OP-TEE MPT Entry，而 Hart 2 和 Hart 3 正在运行 OP-TEE。

那么：

- MPTE 更新必须满足原子性和内存排序要求。
- 其他 Hart 不能继续使用已撤销的旧权限。
- RDSM 必须协调必要的 Fence。
- 动态共享状态不能在同步完成前对其他 Domain 错误地可见。

这本质上类似 Linux TLB Shootdown，但安全要求更严格，因为失效操作关系到 Domain 间硬件隔离。

### **12.3 OP-TEE 的 Per-CPU Context 与 Domain Context 是两个层次**

在 OP-TEE 内部，你会看到：

```
thread_core_local
thread_ctx
TA Context
```

这些对象用于 OP-TEE 自己的线程、CPU 和 TA 管理。

而 RDSM 还需要：

```
Hart-local Active Domain
Domain CPU Context
Domain MPT Root
Domain Interrupt State
```

两者不是同一个上下文。

尤其不能将某个 TA Context Switch 直接理解为一次 SMMPT Domain Switch。

通常情况下，所有 TA 仍运行在 OP-TEE 所属的 Supervisor Domain 内，由 OP-TEE 自己的 MMU 和内核机制隔离。

如果希望不同 TA 之间也获得独立 MPT Domain，需要重新设计更复杂的 Domain 分配与调度机制，而不是当前最小 OP-TEE 集成必须实现的内容。

## **十三、我建议的 OP-TEE + SMMPT 集成实施路线**

结合实际芯片项目，建议按照以下优先级推进。

**Phase 1 — 确认 RTL / Spec Contract**

确认实现的 Smsd 草案版本、MPT MODE、CSR、MPTE 格式、Fault、Fence、IO-MPT 覆盖范围及多 Hart 行为。先验证硬件符合哪一版规范。

**Phase 2 — M-mode 最小 MPT Driver**

实现 MPT Root 创建、Leaf 权限编码、PA Lookup 测试与 `mmpt` 配置。先用两个独立的 S-mode 测试 Payload 证明隔离有效。

**Phase 3 — RDSM Domain Switch**

实现完整的 S-mode 上下文保存与恢复、MPT 切换、Trap、Interrupt 和 SMP 支持。验证反复切换时不会交叉污染。

**Phase 4 — OP-TEE Bring-up**

启动独立 OP-TEE Domain，跑通 Core Init、MMU、Thread、TA 加载以及最基础的 Linux TEE 调用。

**Phase 5 — Shared Memory / DMA / Interrupt**

先完成固定共享内存，再实现安全的动态共享与回收。引入 IO-MPT 或等价防护、设备归属和中断隔离。

**Phase 6 — 系统安全验证与性能优化**

验证 MPT Fault、非法访问、Domain Switch、16-Hart 并发、权限撤销、Cache Synchronization、DMA Attack 和 OP-TEE `xtest`。

如果项目尚处于 Pre-silicon 仿真阶段，Phase 1–3 最适合先在支持该扩展的指令级模型、RTL 仿真或仿真加速环境中验证。

特别需要避免一个问题：标准 QEMU 如果没有实现目标版本的 SMMPT，不能把使用模拟内存权限检查的结果当作真实硬件隔离已经验证成功。

### **推荐的最小验证矩阵**

| 测试                                | 期望               |
| --------------------------------- | ---------------- |
| Linux 读取自身内存                      | Pass             |
| Linux 读取 OP-TEE Private Memory    | MPT Fault        |
| OP-TEE 读取自身内存                     | Pass             |
| OP-TEE 访问未授权 Linux Private Memory | MPT Fault        |
| Linux / OP-TEE 访问 Shared Memory   | 按配置 Pass         |
| 修改 MPT 后立即撤销访问                    | 旧权限不得继续生效        |
| 两个 Hart 并发运行不同 Domain             | 权限隔离正确           |
| DMA 读取 OP-TEE Private Memory      | 被系统级访问控制拒绝       |
| OP-TEE 调用、RPC、返回 Linux            | Context 恢复正确     |
| Hart Suspend / Resume 后           | Domain 与保护状态正确恢复 |

## **十四、Staff Engineer 视角：最应该警惕的五类架构风险**

**第一，启动阶段的保护窗口。**

如果 Linux 开始执行时 MPT 尚未配置，或者处于未受预期约束的 `Bare` 状态，就可能出现早期的权限暴露。

**第二，MPT 更新和全系统同步不一致。**

尤其是撤销权限后，某个 Hart 或 DMA Master 仍然持有旧访问权限。这比普通软件功能 Bug 更危险。

**第三，只保护 CPU，不保护 DMA。**

如果 DMA 可以绕过 CPU MPT，那么整个隔离模型不能覆盖相关攻击面。需要根据 SoC 互连结构逐个验证 Master。

**第四，Context Switch 不完整。**

即使 MPT 切换正确，如果某些 CSR、FPU/Vector 状态或中断路由没有正确隔离，也可能造成跨 Domain 信息泄漏。

**第五，把 MPT 当成完整的 Confidential Computing 解决方案。**

SMMPT 的核心是访问控制隔离。它本身不保证内存加密、内存完整性、抗物理攻击、Attestation 或 Side-channel 安全。这些能力需要额外的硬件和可信软件配合。

## **十五、建议阅读的规范与源代码**

这几份资料最值得作为后续设计的依据。

| 资料                                                                                                         | 建议重点                             |
| ---------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [RISC-V Supervisor Domains Access Protection](https://github.com/riscv/riscv-smmtt?utm_source=chatgpt.com) | 整体 SDAP/Smsd 架构与规范状态             |
| [Smsd CSR 与 Fence](https://github.com/riscv/riscv-smmtt/blob/main/chapter3.adoc?utm_source=chatgpt.com)    | `mmpt`、`msdcfg`、`MFENCE.PA`      |
| [MPT 格式与 Lookup](https://github.com/riscv/riscv-smmtt/blob/main/chapter4.adoc?utm_source=chatgpt.com)      | MPTE、Radix Tree、NAPOT、Fault      |
| [IO-MPT Checker](https://github.com/riscv/riscv-smmtt/blob/main/chapter6.adoc?utm_source=chatgpt.com)      | DMA 和 IOMMU 权限隔离                 |
| [OP-TEE OS](https://github.com/OP-TEE/optee_os?utm_source=chatgpt.com)                                     | RISC-V Entry、Thread、MMU 和 SBI 适配 |
| [OpenSBI](https://github.com/riscv-software-src/opensbi?utm_source=chatgpt.com)                            | M-mode Firmware、Trap、Domain 管理扩展 |

## **十六、最终结论：下一步应该怎么深入？**

从系统架构角度，可以把整个技术栈归纳为三层：

**OP-TEE OS**

Trusted OS / TA / Secure Service / Shared Memory

**RDSM / OpenSBI**

Domain Lifecycle / Context Switch / MPT Management

**SMMPT Hardware**

Physical Memory Access Enforcement / Fence / Fault

对于实际集成工作，我建议下一轮不要立即深入 OP-TEE 的 TA、RPC 或 Thread，而是先从最底层的 MPT Driver 入手。

**最值得优先展开的下一专题是：**

**RISC-V SMMPT43 硬件架构与 M-mode Driver 实现。**

沿着下面的执行路径深入：

```
Reset / Boot
    |
    v
M-mode Initialization
    |
    v
Allocate MPT Root
    |
    v
Construct MPTE Hierarchy
    |
    v
Configure mmpt CSR
    |
    v
Execute MPT Fence
    |
    v
MRET to S-mode
    |
    v
S-mode Load / Store / Fetch
    |
    v
MMU + MPT Permission Check
    |
    +---- Allow
    |
    +---- Deny → M-mode Access Fault
```

把每一步对应到 **CSR Bitfield、MPTE 编码、RISC-V 汇编、C Driver、Trap Handler 和 SMP 同步机制**，再设计 Linux 与 OP-TEE 两个 Domain 的切换过程。

这样就能把 SMMPT 从架构概念真正推进到可以指导 RTL 联调、Firmware Bring-up 和 OP-TEE Porting 的实现层面。
