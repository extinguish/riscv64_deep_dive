# TEE and CoVE

**Confidential Computing 并不是和 TEE 完全独立的另一条技术路线。更准确地说，它把 TEE 的“可信执行环境”思想，从一个设备内的 Secure World/TA，扩展到了云计算中的 VM、容器、Guest OS 甚至整个工作负载。**

所以很多 Confidential Computing 岗位要求 TEE 经验，本质原因是：

> **TEE 解决的是“如何建立一个不信任普通 OS 的隔离执行环境”；Confidential Computing 解决的是“如何把这种隔离扩展到云端，并进一步不信任 Hypervisor / Cloud Provider”。**

Arm CCA/RMM 看起来和 TrustZone TEE 是“并行 world”，但它们背后的安全问题高度重合。

---

## 1. 先建立一个最重要的认知模型

可以把传统 TEE 和 Confidential Computing 放到一条演进线上看：

```text
传统系统
------------------------------------------------

Application
    |
Linux
    |
Hypervisor
    |
Hardware

默认信任：
OS / Hypervisor / Hardware
```

TEE 开始缩小信任范围：

```text
              Normal World
            Application
                 |
               Linux
                 |
       ---------------------
                 |
              Hardware
                 |
        Secure World / TEE
                 |
              Trusted App
```

TEE 的核心思想：

```text
即使 Linux 被攻破
        ↓
TA 的 memory / key / code
仍然应该受到保护
```

而 Confidential Computing 再往前走：

```text
Cloud App
   |
Guest Linux
   |
Realm VM
==========================
RMM
==========================
Hypervisor   <- 不信任
Host Linux   <- 不信任
Cloud Admin  <- 不信任
==========================
Hardware
```

核心目标变成：

```text
即使：

Cloud Hypervisor 被攻破
Host OS 被攻破
Cloud Administrator 恶意

也不能读取 Realm VM 的：

memory
keys
runtime state
```

所以你可以简单记：

```text
TEE
    protect application from OS

Confidential Computing
    protect workload from infrastructure
```

这两者其实是同一种 security philosophy。

---

# 2. 为什么你感觉 Arm RMM 和 TEE 是“并行”的？

因为从 Arm CCA architecture 看，确实出现了新的 security state。

传统 Arm TrustZone：

```text
                 CPU
                  |
        +---------+---------+
        |                   |
 Non-secure World      Secure World
        |                   |
 Linux / Android        OP-TEE
        |                   |
 Applications             TA
```

而 Arm CCA/RME：

```text
                         CPU
                          |
      +-----------+-------+--------+---------+
      |           |                |         |
 Non-secure     Secure           Realm      Root
      |           |                |         |
 Linux       OP-TEE etc.       Realm VM     EL3
 Hypervisor                    + RMM
```

所以你的理解：

> RMM/Realm 和传统 TEE Secure World 是并行架构

从 **Arm security state** 的角度基本是对的。

但是：

> **“架构并行”不等于“技术完全无关”。**

实际上 CCA 大量继承了 TEE 的设计思想。

---

# 3. 两者真正共通的东西是什么？

这才是为什么招聘 JD 会写：

```text
Experience with:
TEE / TrustZone / OP-TEE / Confidential Computing
```

最核心有大约六类知识直接复用。

---

## 第一类：Threat Model

TEE 工程师首先考虑：

```text
Linux 被攻破怎么办？
```

例如你之前研究 OP-TEE 时讨论过：

```text
Linux kernel compromised

攻击者能够：
    forge CA
    access normal memory
    invoke TA arbitrarily

但是不能：

    read secure memory
    modify TA code
    extract secure key
```

Confidential Computing 只是把攻击者提升了一层：

```text
Hypervisor compromised

攻击者能够：

VM scheduling
stage-2 mapping
interrupt injection
VM lifecycle control

但是不能：

read Realm memory
modify Realm protected memory
extract Realm secret
```

所以一个懂 TEE 的工程师已经习惯这种思考方式：

```text
Who is trusted?
Who is untrusted?

What can attacker control?

What must remain confidential?
What must remain integrity protected?
```

这是 Confidential Computing 最核心的能力。

---

# 4. 第二个高度重合：Memory Isolation

TEE：

```text
Normal World memory
        |
        X
        |
Secure World memory
```

以前通常涉及：

```text
TZASC
TZPC
MMU
Secure / Non-secure attribute
NS bit
stage-1 translation
```

CCA Realm：

```text
Host / Hypervisor memory
        |
        X
        |
Realm memory
```

底层机制换成：

```text
RME
Granule Protection Check
GPT
Realm Stage-2 translation
RMM
```

但是你分析问题的方法几乎完全一样：

```text
Physical memory 是谁拥有？

CPU access 时在哪里检查？

DMA 能不能访问？

ownership 如何转换？

mapping 由谁创建？

untrusted software 能不能重新 map？
```

---

# 5. 第三个高度重合：Secure Monitor / Privilege Boundary

OP-TEE/TrustZone 经常是：

```text
Linux
 |
SMC
 v
EL3 / Secure Monitor
 |
Secure World
 |
OP-TEE
```

你会关心：

```text
SMC calling convention
world switch
SCR_EL3
context save/restore
NS bit
EL3 exception handling
```

Arm CCA：

```text
Normal World Hypervisor
        |
        | RMI request
        v
       RMM
        |
      Realm
```

以及 Realm 内部：

```text
Realm
  |
  | RSI
  v
RMM
```

虽然接口不同：

```text
TEE:

SMC / FF-A
GlobalPlatform API

CCA:

RMI
RSI
```

但是本质依然是：

```text
cross-security-domain call
```

所以懂：

```text
SMC
EL3
world switch
exception level
security state
```

的人进入 RMM 会非常快。

---

# 6. 第四个高度重合：Attestation

这甚至可以说是：

> **TEE → Confidential Computing 最直接的知识迁移。**

TEE 经常需要：

```text
Device
   |
   | measurement
   v
TEE
   |
   | signature
   v
Remote Server
```

服务器验证：

```text
你是不是合法设备？

TA 是不是正确版本？

Secure Boot 是否正常？
```

这就是：

```text
Remote Attestation
```

Confidential Computing 的核心业务流程同样是：

```text
Cloud workload boot
       |
       v
Measure Realm
       |
       v
Generate Attestation Token
       |
       v
Remote Verifier
       |
       v
verify measurement
       |
       v
release secret
```

经典流程：

```text
Realm VM
   |
   | "证明你是谁"
   v
Attestation Token
   |
   v
Remote Server
   |
verify
   |
   +---- trusted ----> provision key
```

很多 Confidential Computing 项目，真正复杂的并不是：

```text
"如何启动一个 confidential VM"
```

而是：

```text
attestation
certificate chain
measurement
key provisioning
secret injection
```

这些其实都是 TEE 老问题。

---

# 7. 第五个高度重合：Secure Boot / Chain of Trust

你之前研究 Secure Boot 时已经很熟悉：

```text
ROM
 |
verify
 v
BL1
 |
verify
 v
BL2
 |
verify
 v
TF-A
 |
verify
 v
TEE
```

Confidential Computing 依赖的其实也是：

```text
Hardware Root of Trust
        |
       boot
        v
Firmware
        |
       RMM
        |
     Realm
```

因为：

```text
如果 RMM 自己都不能信任
```

那后面的：

```text
Realm isolation
Attestation
Measurement
```

全部没有意义。

所以 Confidential Computing 工程师通常必须懂：

```text
Root of Trust
Secure Boot
Measured Boot
Attestation
Key hierarchy
Firmware trust chain
```

而这正是典型的 TEE engineer skill set。

---

# 8. 第六个高度重合：TCB 思维

TEE 经常问：

```text
TCB 到底包括什么？
```

例如：

```text
ROM
TF-A
OP-TEE
TA
hardware
```

Linux 不一定属于 TCB。

Confidential Computing 更加强调：

```text
Minimize TCB
```

比如：

```text
Traditional VM:

Guest
Hypervisor
Host Linux
Cloud software
Hardware

全部需要信任
```

Confidential VM：

```text
Trusted:

CPU
Firmware
RMM
Realm guest

Untrusted:

Host Linux
KVM
Cloud admin
```

这跟 TEE 的设计思想完全一致：

> **尽可能把复杂的软件移出 TCB。**

---

# 9. 所以 TEE 和 Confidential Computing 最大区别在哪里？

可以用这一张图理解：

```text
                Isolation granularity

TEE
 |
 |        TA
 |       +----+
 |       | app|
 |       +----+
 |       OP-TEE
 |
 +---------------------------------->

Confidential Computing
 |
 |             Entire VM
 |        +----------------+
 |        | Guest Linux    |
 |        | Applications   |
 |        | Runtime        |
 |        +----------------+
 |
 +---------------------------------->
```

传统 TEE 通常保护：

```text
small trusted workload
```

例如：

```text
payment
DRM
key management
biometric
crypto
```

Confidential Computing 通常保护：

```text
large general-purpose workload
```

例如：

```text
Linux VM
database
AI model
ML training
financial computation
```

所以可以理解为：

```text
TEE:
Trusted Application

CC:
Trusted Machine
```

当然不是严格定义，但作为 mental model 非常有用。

---

# 10. Arm RMM 在这里是什么角色？

如果你熟悉 OP-TEE，可以这样类比。

传统 TEE：

```text
           Normal World
              Linux
                |
               SMC
                |
            EL3 Monitor
                |
             OP-TEE
                |
               TA
```

CCA：

```text
        Normal World
        Linux / KVM
             |
             | RMI
             v
        +---------+
        |   RMM   |     Realm EL2
        +---------+
             |
             v
        +---------+
        | Realm VM|
        +---------+
```

RMM 的一个核心职责就是：

```text
Realm lifecycle
memory ownership
Realm stage-2 translation
Realm execution state
measurement
attestation support
```

你甚至可以把它粗略理解为：

```text
OP-TEE
    管理 Secure World 的 trusted workload

RMM
    管理 Realm world 的 confidential workload
```

但注意这里仅仅是帮助建立认知模型，**RMM 并不是另一个 OP-TEE**。

RMM 更接近：

```text
security monitor
+
minimal hypervisor-like manager
```

而不是：

```text
TEE OS
```

---

# 11. 为什么招聘时尤其喜欢 OP-TEE / TrustZone 背景？

因为如果一个人真正做过 OP-TEE/TrustZone，通常已经掌握一大半底层 prerequisite：

```text
Arm Exception Level
        ↓
TrustZone Security State
        ↓
SMC / Secure Monitor
        ↓
TF-A
        ↓
memory isolation
        ↓
secure boot
        ↓
attestation
        ↓
key management
        ↓
TCB / threat model
```

转到 CCA：

```text
Arm RME
    ↓
Root / Realm state
    ↓
RMM
    ↓
GPT
    ↓
Realm Stage-2 translation
    ↓
RMI / RSI
    ↓
CCA Attestation
```

所以实际上是：

```text
                 TEE experience
                       |
         +-------------+-------------+
         |             |             |
        TF-A      TrustZone       Attestation
         |             |             |
         +-------------+-------------+
                       |
                       v
                 Arm CCA / RMM
```

而不是：

```text
TEE -------- unrelated -------- CC
```

---

# 12. 对你来说，这一点其实很重要

结合你已经掌握的技术：

```text
OP-TEE
TF-A
TrustZone
Secure Boot
RPMB
SE
Arm EL
SMC
Linux security
```

如果以后考虑：

```text
Confidential Computing
Arm CCA
RMM
CVM
```

其实不是换赛道。

更接近：

```text
TEE / Platform Security
        ↓
Confidential Computing
```

属于纵向扩展。

你真正需要补的主要是：

```text
Virtualization
    |
    +-- EL2
    +-- Stage-2 translation
    +-- KVM

Arm CCA
    |
    +-- RME
    +-- Realm
    +-- Root world
    +-- GPT
    +-- RMM
    +-- RMI / RSI

Cloud Confidential Computing
    |
    +-- confidential VM
    +-- remote attestation
    +-- key provisioning
```

而：

```text
Secure Boot
TrustZone
TF-A
TEE
Attestation
TCB
Threat Model
```

这些并不需要重新学一遍。

---

如果只记住一句话，我建议记这个：

> **TEE 是 Confidential Computing 的安全思想基础之一；Confidential Computing 把“OS 不可信”的 TEE 模型进一步扩展成“Hypervisor / Cloud Infrastructure 也不可信”。Arm CCA/RMM 是这个思想在 Arm 虚拟化场景下的一种体系化实现。**

如果我们继续系统学习 Confidential Computing，我建议下一步不要马上钻 RMM 源码，而是先把 **“TEE → Confidential Computing → Arm CCA”三层架构关系**建立起来，然后再进入 RME/GPT/RMM/RMI/RSI。这样之后看 RMM 源码会容易很多。

----------------

# TEE → Confidential Computing → Arm CCA 的关系

先给最核心的结论：

> **TEE → Confidential Computing → Arm CCA，真正的演进主线不是“安全功能越来越多”，而是“不断把原本默认可信的高权限软件移出 TCB”。**

可以把它压缩成三句话：

```text
传统 TEE：
    OS 可以不可信。

Confidential Computing：
    OS / Hypervisor / Cloud Operator 都可以不可信。

Arm CCA：
    用 Arm RME + Realm + RMM + Attestation，
    在 Arm 平台上具体实现这种“不信任基础设施”的计算模型。
```

而 Arm CCA 最值得理解的一句话，其实来自 RMM 架构本身：

> **把“管理资源的权力”和“访问资源内容的权力”分离。**

这句话几乎就是 CCA 的架构灵魂。Arm 的 RMM 规范明确指出，传统高权限软件同时拥有资源管理权和访问权，而 Realm 打破了这种绑定：Hypervisor 可以管理 Realm 使用的 CPU、内存等资源，却不因此获得读取 Realm 内容的权力。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp7_rmm-arch_external.pdf?utm_source=chatgpt.com)

---

# 一、先纠正一个容易产生的认知误区

严格来说：

```text
TEE
   ↓
Confidential Computing
   ↓
Arm CCA
```

**并不是三个“技术代际”。**

更准确的层次关系是：

```text
┌──────────────────────────────────────┐
│ Confidential Computing              │
│                                     │
│ 一种 security / computing model     │
│                                     │
│ “如何在不信任基础设施的情况下计算？”   │
└─────────────────┬────────────────────┘
                  │ requires
                  ▼
┌──────────────────────────────────────┐
│ Hardware-backed Attested TEE        │
│                                     │
│ 一种安全执行环境抽象                  │
└─────────────────┬────────────────────┘
                  │ one implementation
                  ▼
┌──────────────────────────────────────┐
│ Arm CCA                             │
│                                     │
│ RME + Realm + RMM + Attestation ... │
└──────────────────────────────────────┘
```

CCC 目前把 Confidential Computing 定义为：

**在 hardware-based、attested TEE 中执行计算，从而保护 data in use。** [confidentialcomputing.io](https://confidentialcomputing.io/2024/04/23/decoding-trust-in-confidential-computing-foundations-and-open-source-perspectives/?utm_source=chatgpt.com)

所以：

> **Realm 本身也是一种 TEE。**

只是它和你熟悉的：

```text
TrustZone + OP-TEE + TA
```

这种传统 TEE 形态很不一样。

这也是为什么你之前说：

> “RMM 和 TEE 是并行架构。”

这个说法需要稍微修改：

```text
如果这里的 TEE = OP-TEE / TrustZone Secure World

那么：
    Realm 和 Secure World 确实是并行的。

如果这里的 TEE = Trusted Execution Environment 这个抽象概念

那么：
    Realm 本身就是一种 TEE。
```

这是学习 Confidential Computing 时第一个必须厘清的概念。

---

# 二、第一层：TEE 的本质到底是什么？

先不要考虑 OP-TEE，也不要考虑 TrustZone。

TEE 最本质的需求其实只有一个：

> **我希望在一个不完全可信的系统里面，建立一个更小的可信执行环境。**

GlobalPlatform 对 TEE 的定义也是：TEE 与其他执行环境并行运行，但与其隔离，并保护其中资产免受定义好的软件乃至部分硬件攻击。[GlobalPlatform](https://globalplatform.org/wp-content/uploads/2022/05/GPD_SPE_009-GPD_TEE_SystemArchitecture_v1.3_PublicRelease_signed.pdf?utm_source=chatgpt.com)

也就是说：

```text
整个系统
─────────────────────────────────────────

     Untrusted / less trusted
┌───────────────────────────────┐
│                               │
│      OS / Applications        │
│                               │
│      ┌─────────────────┐      │
│      │      TEE        │      │
│      │                 │      │
│      │ sensitive code  │      │
│      │ keys            │      │
│      │ sensitive data  │      │
│      └─────────────────┘      │
│                               │
└───────────────────────────────┘
             Hardware
```

这里真正发生了一件非常重要的事情：

## 信任不再等同于 privilege

传统操作系统的逻辑基本上是：

```text
privilege 越高
        ↓
权限越大
        ↓
能够看到更多东西
```

例如：

```text
User App
   ↓
Kernel
   ↓
Hypervisor
   ↓
Firmware
```

通常意味着：

```text
Kernel 可以访问 User
Hypervisor 可以访问 Guest
Firmware 可以控制 OS
```

所以传统计算机体系有一个隐含假设：

> **高 privilege = 高 trust。**

TEE 开始打破这个假设。

例如 TrustZone：

```text
Normal World

CA
 ↓
Linux kernel        ← 即使这里 compromised
 ↓
──────── security boundary ────────
 ↓
Secure World

OP-TEE
 ↓
TA
```

目标是：

```text
Linux root 权限
≠
有权读取 TA 的 key
```

这已经是一个非常深刻的变化。

---

# 三、TrustZone TEE 的设计思想

你熟悉的 OP-TEE，可以看成 TEE 思想的一种经典实现。

```text
              Arm CPU

    Non-secure             Secure

 EL0    CA                  TA
         │                   │
 EL1    Linux             OP-TEE
         │                   │
         └──── SMC ──────────┘
                 │
                EL3
          Secure Monitor
```

硬件建立：

```text
Secure
Non-secure
```

两个 security domains。

然后利用：

```text
CPU security state
memory security attributes
TZASC / TZPC
MMU
Secure Monitor
Secure Boot
```

建立隔离。

Arm TrustZone 的传统安全模型中，Non-secure 无法读取 Secure 资源，而 Secure World 历史上拥有更大的访问能力。[Arm开发者](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/a-technical-report-on-tee-and-arm-trustzone?utm_source=chatgpt.com)

因此我们得到：

```text
Linux compromised

     │
     ├── 可以控制 CA
     ├── 可以控制 Linux
     ├── 可以控制 NS page tables
     │
     └── X 无法直接读取 Secure memory
```

这就是 TEE 最早非常典型的用途：

```text
Payment TA
DRM
Biometric
Key Management
Credential
Crypto service
```

---

# 四、但是传统 TEE 有一个天然假设

这个地方开始进入 Confidential Computing 的真正来源。

传统手机里的 TrustZone 系统一般是：

```text
Device Owner
     +
Platform Vendor
     +
TEE Vendor

大体处于同一个设备信任体系
```

例如：

```text
Qualcomm / MediaTek
       ↓
Secure Boot
       ↓
TF-A / firmware
       ↓
OP-TEE / proprietary TEE
       ↓
Payment TA
```

你的问题通常是：

> Linux/Android 被攻破以后，Payment TA 还能不能安全？

所以 threat model 是：

```text
攻击者
  ↓
Android/Linux

──────── trust boundary ────────

TEE
```

这里并没有强烈地考虑这样一个问题：

> **如果“机器的拥有者和管理员”本身就是我的攻击者怎么办？**

而云计算把这个问题彻底放大了。

---

# 五、第二层：为什么会出现 Confidential Computing？

想象你现在有一家金融公司：

```text
你的：
    code
    model
    database
    customer data

但是运行在：

    AWS / Azure / GCP / 某 CSP
```

于是出现了两个不同角色：

```text
Workload Owner

    我拥有数据和计算

            VS

Infrastructure Owner

    你拥有机器、Hypervisor、Host OS
```

这和手机完全不一样。

---

# 六、云计算暴露出了传统 privilege model 的根本问题

普通 VM：

```text
             Guest VM
        ┌────────────────┐
        │ Application    │
        │ Guest Linux    │
        └────────────────┘
                │
                │ Stage-2
                ▼
        ┌────────────────┐
        │ Hypervisor     │  EL2
        └────────────────┘
                │
                ▼
             Hardware
```

Hypervisor 的工作是什么？

当然是：

```text
allocate memory
create VM
destroy VM
schedule vCPU
map IPA → PA
inject interrupt
manage devices
```

问题就在这里。

Hypervisor 为了管理 Guest：

```text
Hypervisor
    |
    +---- manages memory
    |
    +---- therefore can access memory
```

传统架构隐含着：

```text
management authority
        =
access authority
```

这在自己的电脑上通常没有问题。

但是在 Cloud 中：

```text
Hypervisor belongs to CSP

Workload belongs to Customer
```

问题立刻变成：

```text
Customer：

“你可以帮我分配 64 GB RAM。”

但是：

“为什么你分配了 RAM，
 就必须能够读取我的 RAM？”
```

这就是 Confidential Computing 最本质的问题。

---

# 七、Confidential Computing 真正想打破什么？

不是“再增加一种加密”。

它真正想打破：

```text
privilege
    =
trust
    =
access
```

传统架构：

```text
Hypervisor privilege > Guest

因此：

Hypervisor controls Guest
Hypervisor accesses Guest
```

Confidential Computing：

```text
Hypervisor privilege > Guest
           │
           └── resource management

但：

Hypervisor
      X
      │
      ▼
Guest confidential data
```

于是出现一个非常重要的新关系：

```text
Management without Access
```

Arm 自己在 RMM specification 中把这个问题说得非常直接：传统架构中，高 privilege 软件管理低 privilege 软件资源，并因此拥有访问权；Realm 的核心就是把这两种权力拆开。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp7_rmm-arch_external.pdf?utm_source=chatgpt.com)

**这比“memory encryption”更接近 Confidential Computing 的本质。**

---

# 八、所以 Confidential Computing 的信任模型发生了什么变化？

传统 VM：

```text
               Application
                    │
                  Guest
                    │
              Hypervisor
                    │
                Host OS
                    │
                 Firmware
                    │
                Hardware

TCB ≈ 很大一片基础设施
```

也就是说，Customer 实际是在说：

```text
我相信：

Cloud Admin
Host OS
Hypervisor
Firmware
Hardware

都不会偷我的数据。
```

Confidential Computing 希望变成：

```text
                Workload
                   │
             Confidential TEE
                   │
          ───── trust boundary ─────
                   │
               Hypervisor
               Host Linux
               Cloud Admin

                untrusted
```

于是：

```text
Cloud Admin root
        ≠
read workload memory

Hypervisor EL2
        ≠
read workload memory
```

这就是安全模型真正的变化。

CCC 也明确把“不信任 host”作为 Confidential Computing 的基本假设之一。[Confidential Computing Consortium](https://confidentialcomputing.io/2023/06/14/confidential-computing-logging-and-debugging/?utm_source=chatgpt.com)

---

# 九、但马上出现第二个问题：你凭什么相信这个 TEE？

这是 Confidential Computing 相比普通 TEE 非常重要的一步。

手机就在你手里。

Cloud Server 却可能在：

```text
Singapore
Tokyo
Virginia
Frankfurt
```

你甚至不知道自己运行在哪台机器上。

于是仅仅告诉用户：

```text
“相信我，这是一台 Confidential VM。”
```

完全不够。

所以 Confidential Computing 必须把：

```text
Isolation
```

进一步变成：

```text
Verifiable Isolation
```

也就是：

# Attestation

典型流程：

```text
Customer
   │
   │ “证明你的环境”
   ▼

Confidential VM / TEE
   │
   │ hardware-backed evidence
   │
   ▼
Attestation Token
   │
   ▼
Verifier
   │
   │ verify:
   │
   │ platform identity
   │ firmware measurement
   │ workload measurement
   │ configuration
   ▼

Trusted?
   │
 YES
   │
   ▼
release secret / key / workload
```

因此：

> **TEE 解决“隔离”。**
>
> **Attestation 解决“远程证明这个隔离环境确实是我期望的那个环境”。**

CCC 后来甚至把 attestation 显式加入 Confidential Computing 定义，就是因为没有 attestation，远程 workload owner 很难自己验证环境是否真的满足安全要求。[Confidential Computing Consortium](https://confidentialcomputing.io/2023/04/06/why-is-attestation-required-for-confidential-computing/?utm_source=chatgpt.com)

---

# 十、于是 Confidential Computing 可以浓缩成三个核心问题

虽然实现非常复杂，但架构层面可以一直问三个问题：

```text
1. Isolation

谁不能访问我的 workload？


2. TCB

我还必须相信谁？


3. Attestation

远程用户怎么确认前两条真的成立？
```

这三个问题以后你研究：

```text
Intel TDX
AMD SEV-SNP
Arm CCA
Intel SGX
```

都可以反复使用。

---

# 十一、现在进入第三层：Arm CCA 到底解决了什么？

到这里再看 CCA 就非常自然了。

Arm 面临的问题是：

```text
传统 Arm virtualization

Guest EL1
    │
    ▼
Hypervisor EL2

Hypervisor:
    manages guest
    +
    can access guest
```

Arm 需要做到：

```text
Hypervisor：
    仍然负责 scheduling
    仍然负责 VM lifecycle
    仍然负责 resource allocation

BUT

    X 不能访问 VM confidential state
```

于是出现：

# Arm CCA

而它底下最关键的硬件扩展是：

# RME — Realm Management Extension

Arm 官方把 RME 定义为 Arm CCA 的硬件架构基础；CCA 在此之上提供 Realm 以及相应的软件安全架构。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp7_rmm-arch_external.pdf?utm_source=chatgpt.com)

---

# 十二、RME 最重要的变化：从两个 security states 变成四个

以前 TrustZone：

```text
        Secure
          +
     Non-secure
```

RME 引入后：

```text
                  Arm RME

      ┌────────────┬────────────┐
      │            │            │
 Non-secure      Secure       Realm
      │            │            │
 Linux          OP-TEE       Realm VM
 KVM             TAs
      │            │            │
      └────────────┴────────────┘
                   │
                  Root
                   │
                EL3 / RoT
```

完整的软件视图大致是：

```text
EL0     App                TA            Realm App
         │                  │                │

EL1    Linux              TOS           Realm OS
         │                  │                │

EL2  Hypervisor           SPM              RMM
         │                                   │

      Non-secure        Secure            Realm

──────────────────────────────────────────────

EL3                 Monitor
                      │
                     Root
```

Arm RMM 规范中的系统架构就是这个基本模型：Non-secure EL2 是 Hypervisor，Secure side 可以有 SPM/TOS/TA，而 Realm EL2 是 RMM；EL3 Monitor 位于 Root security state。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp8_rmm-arch_external.pdf?utm_source=chatgpt.com)

---

# 十三、这里一个非常重要的变化：Realm 不属于 Secure World

这是 CCA 和 TrustZone 思维最大的区别之一。

不要理解成：

```text
Secure World
     |
     +---- OP-TEE
     |
     +---- Realm
```

而是：

```text
           Secure

             ≠

           Realm
```

它们是独立 security states。

而且一个极其重要的设计原则是：

> **TrustZone Secure World 也不能随便读取 Realm。**

Arm 对 Realm 的描述明确指出，Realm 的代码、数据和寄存器状态不能被 Normal-world supervisor、TrustZone、其他 Realm，以及 Realm 不信任的设备访问。[Arm开发者](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/unlocking-the-power-of-data-with-arm-cca?utm_source=chatgpt.com)

这其实非常重要。

---

# 十四、为什么不能让 Secure World 直接管理 Realm？

假设 CCA 做成：

```text
Normal World
     X
     |
Realm
     |
Secure World
```

即：

```text
Linux/KVM 不能读取 Realm

但是：

OP-TEE / Secure World
可以读取所有 Realm
```

那意味着：

```text
整个 Secure World
        ↓
进入 Confidential VM 的 TCB
```

于是：

```text
OP-TEE
所有 TA
Secure drivers
SPM
Secure services
```

任何一个漏洞都可能威胁 Confidential VM。

TCB 又膨胀了。

所以 CCA 做的是：

```text
       Secure       Realm
          \           /
           X─────────X

              │
             Root
              │
         minimum RoT
```

换句话说：

> **CCA 并不是简单地让 Secure World 权力更大，而是进一步“去特权化”。**

这和 Confidential Computing 的整体思想完全一致：

```text
TCB 越小越好。
```

---

# 十五、但这样一来出现一个问题：Hypervisor 不能碰 Realm memory，谁管理 Realm？

这就是：

# RMM

存在的根本原因。

普通 VM：

```text
Hypervisor
     │
     ├── create stage-2 table
     ├── modify stage-2 table
     ├── save VM context
     └── manage VM memory
```

但是如果让 untrusted Hypervisor 直接控制 Realm 的这些东西：

```text
Host modifies Realm stage-2
        ↓
map Realm memory
        ↓
security broken
```

所以 CCA 引入：

```text
Realm EL2

+--------------------+
|        RMM         |
+--------------------+
```

RMM 维护安全不变量。

---

# 十六、于是出现非常漂亮的职责拆分

普通 KVM：

```text
KVM

Policy
+
Mechanism
+
Access
```

CCA：

```text
       Host / KVM
            │
            │
     Resource Policy
            │
            │ RMI
            ▼
       +---------+
       |   RMM   |
       +---------+
            │
      Security Mechanism
            │
            ▼
        Realm VM
```

Hypervisor 仍然决定：

```text
什么时候创建 VM
给多少 CPU
给多少 RAM
什么时候 schedule
什么时候 destroy
```

但是：

```text
Realm memory 如何安全映射
Realm context 如何保护
Realm stage-2 是否违反安全规则
Realm measurement 如何维护
```

交给 RMM。

Arm 的 RTT 设计特别能说明这一点：Realm 使用的 stage-2 translation table 不能由 Host 直接访问；Host 只能通过 RMM commands 请求修改，而 RMM 对这些修改施加安全约束。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp8_rmm-arch_external.pdf?utm_source=chatgpt.com)

这就是：

```text
Host:

“I request this mapping.”

而不是：

“I directly write this mapping.”
```

---

# 十七、这和你熟悉的 OP-TEE 非常像，但又有本质区别

OP-TEE：

```text
Linux
  │
  │ SMC
  ▼
OP-TEE
  │
  ▼
 TA
```

Linux 请求：

```text
invoke this TA
open session
shared memory
```

但 Linux 不能直接控制 TA 内部安全状态。

CCA：

```text
KVM
 │
 │ RMI
 ▼
RMM
 │
 ▼
Realm
```

KVM 请求：

```text
create Realm
delegate memory
map page
create REC/vCPU
run Realm
```

但是不能直接控制 Realm 的受保护状态。

所以：

```text
OP-TEE experience
        ↓
非常容易理解
        ↓
RMM trust boundary
```

但两者的 workload model 不一样。

---

# 十八、另一个核心机制：GPT/GPC

这一部分是理解 RME 的核心。

传统 Hypervisor 最大的问题是：

```text
Stage-2 page table

完全由 Hypervisor 控制
```

如果只依赖 Stage-2：

```text
Hypervisor compromised
        ↓
修改 page table
        ↓
Realm memory exposed
```

所以：

> **Realm 的最终安全边界不能建立在 Hypervisor 控制的 page table 上。**

RME 因此额外引入：

```text
GPT
Granule Protection Table

+

GPC
Granule Protection Check
```

可以先建立这样一个模型：

```text
Physical DRAM

0x10000000 ───── Non-secure
0x10001000 ───── Non-secure
0x10002000 ───── Realm
0x10003000 ───── Realm
0x10004000 ───── Secure
...
```

GPT 记录：

```text
这个 physical granule
属于哪个 security state？
```

CPU 的内存访问除了正常 Stage-1 / Stage-2 translation 和 permission checks 外，还要经过 RME 的 Granule Protection Check；因此即使 Hypervisor 恶意构造 mapping，也不能借此读取被标为 Realm 的 memory。[Arm开发者](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/unlocking-the-power-of-data-with-arm-cca?utm_source=chatgpt.com)

于是：

```text
Host EL2

恶意 Stage-2 mapping：

Host VA
   ↓
Realm PA

看起来 translation 合法
        │
        ▼
       GPC
        │
        X

GPT says:

PA = Realm

requester = Non-secure

DENY
```

这就是硬件 trust boundary。

---

# 十九、现在你应该能看到 CCA 一个极漂亮的架构思想

以前：

```text
Hypervisor controls Stage-2
        ↓
Hypervisor therefore controls security
```

CCA：

```text
Hypervisor controls resource policy

BUT

Hardware + RMM enforce security policy
```

也就是说：

```text
Resource management plane
            │
            │ separated
            ▼
Security enforcement plane
```

这是理解 CCA 最重要的 mental model 之一。

---

# 二十、RMI 和 RSI 也因此很好理解

从信任边界看，不要先背接口名字。

```text
         Normal World
          Host / KVM
              │
              │ RMI
              ▼
        +-----------+
        |    RMM    |
        +-----------+
              ▲
              │ RSI
              │
          Realm VM
```

所以：

```text
RMI
Realm Management Interface

Host → RMM
```

用途大致是：

```text
我想创建 Realm
我想加入 memory
我想创建 vCPU
我想运行 Realm
```

而：

```text
RSI
Realm Services Interface

Realm → RMM
```

用于 Realm 自己请求 RMM 提供的服务，例如 attestation token 获取；RMM specification 规定 Realm 可通过 RSI attestation calls 获取包含 Realm 与 platform claims 的 CCA token。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp7_rmm-arch_external.pdf?utm_source=chatgpt.com)

所以你可以记成：

```text
RMI = 外面的 manager 请求 RMM

RSI = 里面的 Realm 请求 RMM
```

这比背 API 容易得多。

---

# 二十一、Attestation 把整个 CCA 架构闭环了

现在假设：

```text
Customer
   │
   ▼
AWS / Azure / CSP
   │
   ▼
Realm VM
```

隔离已经有：

```text
RME
GPT
GPC
RMM
```

但是 Customer 怎么知道：

```text
这里真的启用了 RME？

RMM 是不是正确版本？

Realm 启动的是不是我的 image？

Platform firmware 有没有被换？

```

所以：

```text
              Realm
                │
                │ RSI
                ▼
               RMM
                │
                ▼
       CCA Attestation Token
                │
                ▼
              Owner
```

CCA token 可以包含两个非常重要的部分：

```text
Realm Token
    Realm Initial Measurement
    Realm Extensible Measurements

Platform Token
    Platform identity
    lifecycle
    firmware/software measurements
```

这是 RMM architecture 明确定义的 attestation model。[Arm开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.1-alp7_rmm-arch_external.pdf?utm_source=chatgpt.com)

于是 trust chain 完整了：

```text
Hardware RoT
     │
     ▼
Platform Firmware
     │
     ▼
RMM
     │
     ▼
Realm Measurement
     │
     ▼
Attestation Token
     │
     ▼
Remote Verifier
     │
     ▼
Key Provisioning
```

---

# 二十二、所以三层关系真正应该这样理解

我建议以后脑中保存这张图：

```text
                 Security Problem

       “计算时的数据怎么保护？”
                    │
                    ▼
┌──────────────────────────────────────┐
│      Trusted Execution Environment  │
│                TEE                  │
│                                     │
│ 核心原语：                           │
│ isolation                           │
│ protected execution                 │
│ protected state                     │
└──────────────────┬───────────────────┘
                   │
                   │ 当 workload owner
                   │ != machine owner
                   ▼
┌──────────────────────────────────────┐
│       Confidential Computing        │
│                                     │
│ 核心模型：                           │
│ data-in-use protection              │
│ infrastructure can be untrusted     │
│ hardware-backed isolation           │
│ remote attestation                  │
│ minimize TCB                        │
└──────────────────┬───────────────────┘
                   │
                   │ 在 Arm 上实现
                   ▼
┌──────────────────────────────────────┐
│             Arm CCA                 │
│                                     │
│ RME                                 │
│ Realm / Root security state         │
│ GPT / GPC                           │
│ RMM                                 │
│ RMI / RSI                           │
│ CCA Attestation                     │
└──────────────────────────────────────┘
```

所以三者是：

```text
TEE
=
安全执行环境这个“原语”

Confidential Computing
=
如何使用这种原语重构 cloud trust model

Arm CCA
=
Arm 对这个 trust model 的体系结构实现
```

---

# 二十三、如果再深入一层：TEE → CC 真正发生了哪一次思想跃迁？

我认为真正的分水岭并不是：

```text
TA → VM
```

也不是：

```text
TrustZone → RME
```

而是：

```text
          传统 security

       “谁 privilege 高，
        我就必须相信谁。”

               ↓

     Confidential Computing

       “谁负责管理我，
        不代表我必须相信他。”
```

因此才会产生：

```text
Cloud Admin
    可以管理 machine
    但不能看 Realm

Host Linux root
    可以管理 host
    但不能看 Realm

Hypervisor EL2
    可以 schedule Realm
    但不能看 Realm
```

Arm 官方也直接描述了这种 deprivileging：Hypervisor 仍然拥有 Realm 创建、销毁、调度以及资源增删的管理能力，但不能访问 Realm 的代码或内存。[Arm开发者](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/arm-and-confidential-computing?utm_source=chatgpt.com)

所以 CCA 真正改变的不是：

```text
“EL2 不够安全，所以再搞个更高 EL。”
```

而是：

> **重新定义 privilege、resource ownership、access authority 和 trust 之间的关系。**

这才是架构层面的本质。

---

# 二十四、最后再和 TrustZone 做一次本质比较

| 问题 | TrustZone + OP-TEE | Confidential Computing / CCA |
|---|---|---|
| 主要保护对象 | TA / sensitive service | 整个 workload / VM |
| 主要攻击面 | Normal World OS | Host OS + Hypervisor + cloud operator |
| Workload owner | 通常和平台信任体系紧密关联 | 可以完全不同于 infrastructure owner |
| 高 privilege 软件 | Secure World 权限很大 | 尽量不让任何不必要软件拥有 Realm access |
| 主要隔离机制 | Secure / Non-secure | Realm / NS / Secure / Root + RME |
| VM 管理 | 不是核心抽象 | 核心抽象 |
| Attestation | 可以存在 | 是 Confidential Computing 的核心组成 |
| 核心思想 | OS compromise 后保护敏感服务 | infrastructure compromise 后仍保护 workload |
| 最深层思想 | 建立隔离 trust domain | **管理权 ≠ 访问权 ≠ 信任** |

---

## 你目前最应该建立的最终 mental model

以后看到 Confidential Computing，我建议不要首先想到：

```text
memory encryption
```

也不要先想到：

```text
Realm
RMM
GPT
```

而应该先想到这一条推理链：

```text
Cloud workload
       │
       ▼
Infrastructure owner != workload owner
       │
       ▼
不能默认相信 Host / Hypervisor
       │
       ▼
必须把 Hypervisor 移出 workload TCB
       │
       ▼
但是 Hypervisor 仍然必须管理资源
       │
       ▼
因此：
Management ≠ Access
       │
       ▼
需要一个 Hypervisor 无法绕过的
hardware isolation boundary
       │
       ▼
RME + GPT/GPC
       │
       ▼
需要可信组件维护 Realm security invariants
       │
       ▼
RMM
       │
       ▼
远程 owner 还必须验证这一切
       │
       ▼
Attestation
       │
       ▼
              Arm CCA
```

**如果这一条链完全理解了，Arm CCA 的 70% 架构其实已经理解了。** 后面再学 GPT、RMM、RMI、RSI、REC、RTT，都只是回答“Arm 具体是怎么实现上面这几个原则的”。而不是一堆互相独立的新名词。

下一阶段最值得深入的，我建议是 **从“一次 Realm VM 的完整生命周期”入手**：`Host 创建 Realm → delegate memory → RMM 建 RTT → 创建 REC → Realm 运行 → attestation → destroy Realm`。沿着这一条真实路径，可以把 **GPT / GPC / RMM / RTT / RMI / RSI / REC** 一次性串起来。

----------------

# 一次 Realm VM 的完整生命周期 的解析

可以。这里最适合的学习方式确实不是逐个解释 GPT、RMM、RTT、REC，而是**跟踪一台 Realm VM 从“还不存在”到“运行”、再到“销毁”的全过程**。这样你会发现这些组件实际上都是为了维护同一个核心安全不变量：

> **Host 可以决定“我要创建什么、给它多少资源、什么时候运行”，但 Host 不能直接修改或窥探 Realm 的受保护状态。RMM 的任务，就是把 Host 的“管理请求”转换成一系列受严格约束的安全状态转换。**

下面我会以当前 TF-RMM `main` 的实现为主，同时对照 Arm RMM Architecture。需要先说明一点：**当前 TF-RMM 已经比很多 RMM 1.0/1.1 教程里的 API 更新**，例如现在能看到 `RMI_GRANULE_RANGE_DELEGATE`、`RMI_RTT_DATA_MAP_INIT` 以及 SRO/`RMI_OP_CONTINUE`；旧规范和资料里则更多写 `RMI_GRANULE_DELEGATE`、`RMI_DATA_CREATE`。语义主线没有变化。TF-RMM 本身就是 Arm CCA RMM Architecture 的开源参考实现。[GitHub](https://github.com/TF-RMM/tf-rmm?utm_source=chatgpt.com)

---

# 一、先看完整生命周期，不要急着进入代码

把一台最简单的 Realm VM 抽象成：

```text
Host / KVM
    |
    | ① 准备物理内存
    v
NS physical memory

    |
    | RMI_GRANULE_*_DELEGATE
    v

Realm-owned physical memory
    |
    | ② REALM_CREATE
    v
RD: REALM_NEW
    |
    | ③ RTT_CREATE
    v
Realm Stage-2 page table
    |
    | ④ DATA_MAP_INIT / INIT_RIPAS
    v
Realm initial memory + RIM measurement
    |
    | ⑤ REC_CREATE
    v
Realm vCPU context
    |
    | ⑥ REALM_ACTIVATE
    v
RD: REALM_ACTIVE
    |
    | ⑦ REC_ENTER
    v
Realm EL1 executes
    |
    | RSI_ATTEST_TOKEN_*
    v
Attestation
    |
    | ...
    |
    | REC_DESTROY
    | DATA_UNMAP
    | RTT_DESTROY
    | REALM_TERMINATE
    | REALM_DESTROY
    v

DELEGATED memory
    |
    | UNDELEGATE
    v

NS physical memory
```

如果用实际 TF-RMM 对象对应：

| 生命周期阶段 | 主要对象/API | RMM 内部状态/对象 | 本质 |
|---|---|---|---|
| 内存交付 | `GRANULE_*_DELEGATE` | `DELEGATED` | Host 放弃直接访问权 |
| Realm 创建 | `REALM_CREATE` | `RD` + `REALM_NEW` | 创建 Realm 身份 |
| 地址空间建立 | `RTT_CREATE` | `RTT` | 创建受保护 Stage-2 |
| 初始镜像装载 | `RTT_DATA_MAP_INIT` | `DATA` | 装载、测量、映射 |
| vCPU 创建 | `REC_CREATE` | `REC` | 创建受保护 CPU context |
| 激活 | `REALM_ACTIVATE` | `NEW → ACTIVE` | 初始构造阶段结束 |
| 运行 | `REC_ENTER` | REC running | Host 调度，但 RMM 掌握 context |
| Realm 服务 | RSI | RMM service | Realm → RMM |
| 证明 | Attestation RSI | RIM/REM/token | 对远端证明运行环境 |
| 销毁 | destroy/undelegate | 各对象逆向释放 | 安全归还物理资源 |

真正应该关注的是每一行背后的**ownership state machine**。

---

# 二、先看系统中的四个参与者

在真实 Arm CCA 系统里，并不是：

```text
Host
  |
RMM
  |
Realm
```

这么简单。

真正的结构接近：

```text
                  Normal World

                 Guest manager
                     KVM
                      |
                   NS-EL2
                      |
                  RMI SMC
                      |
======================|=============================
                      v
                 Root / EL3
              TF-A / RMMD
                 /       \
                /         \
       RMM-EL3 interface   RMI forwarding
              /             \
             v               v
      GPT management       RMM @ R-EL2
                              |
                              |
                              | Realm execution
                              v
                         Realm EL1
                         Realm OS
                              |
                              | RSI
                              v
                            RMM
```

这里三条接口一定要分清：

```text
Host     → RMM       : RMI
Realm    → RMM       : RSI
RMM      → EL3/Root  : RMM-EL3 interface
```

TF-A 的 RMMD 负责 Root world 与 RMM 之间的运行时衔接，而 GPT/GPC 也是 Root firmware 建立和管理的重要安全基础。[trustedfirmware-a.readthedocs.io](https://trustedfirmware-a.readthedocs.io/en/lts-v2.14.13/components/realm-management-extension.html?utm_source=chatgpt.com)

这其实已经体现了 CCA 的核心思想：

```text
Host    = policy / resource manager

RMM     = Realm security state manager

EL3     = root authority / hardware security configuration

Hardware = final enforcement
```

---

# 三、第一阶段：Host 先有一块普通内存

假设 KVM 想给 Realm 一页 4 KB 内存：

```text
PA = 0x8800_0000
```

刚开始它是普通 NS 内存：

```text
GPT:

0x88000000
    GPI = NS
```

此时：

```text
Host Linux
    |
    | load/store
    v
0x88000000

合法
```

所以 Host 可以：

```text
memset(page, 0, 4096);
memcpy(page, image, 4096);
```

没有任何 Confidential Computing 属性。

---

# 四、第一道真正的安全边界：Delegate

然后 Host 告诉 RMM：

```text
我要把：

PA = 0x88000000

交给 Realm 世界使用
```

概念上对应：

```text
RMI_GRANULE_DELEGATE
```

当前 TF-RMM 已演进成 range-aware API：

```text
RMI_GRANULE_RANGE_DELEGATE
```

handler 表就在：

[TF-RMM runtime/core/handler.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/core/handler.c?utm_source=chatgpt.com)

你可以在那里直接看到：

```c
HANDLER(GRANULE_RANGE_DELEGATE, ...)
HANDLER(GRANULE_RANGE_UNDELEGATE, ...)
HANDLER(REALM_CREATE, ...)
HANDLER(REC_CREATE, ...)
HANDLER(REC_ENTER, ...)
HANDLER(RTT_CREATE, ...)
```

这张 handler table 非常值得你以后反复看，因为它实际上就是：

> **RMM 对 Host 暴露的 attack surface / management ABI 总目录。**

---

# 五、Delegate 到底做了什么？

这是第一个非常容易混淆的地方。

需要同时理解两个 state machine：

```text
                 硬件安全属性

       GPT / Physical Address Space
       ----------------------------

             NS → Realm


                 软件对象属性

       RMM granule state machine
       ----------------------------

             NS → DELEGATED
```

**这两个不是同一个东西。**

这是学习 RMM 源码必须首先建立的概念。

---

# 六、GPT state 和 RMM Granule State 完全不是一回事

假设：

```text
PA = 0x88000000
```

delegate 前：

```text
GPT:
    GPI = NS

RMM metadata:
    state = NS
```

delegate 后：

```text
GPT:
    GPI = REALM

RMM metadata:
    state = DELEGATED
```

其中 GPT 回答：

> **哪一个 Security State 可以访问这块物理内存？**

而 RMM granule state 回答：

> **这块已经进入 Realm PAS 的内存，现在被 RMM 当作什么对象使用？**

稍后同一页可能继续：

```text
DELEGATED
    |
    +----> RD
    |
    +----> RTT
    |
    +----> REC
    |
    +----> DATA
```

但是这些状态全部可能对应：

```text
GPT GPI = REALM
```

所以：

```text
GPT state
    !=
RMM granule state
```

这一点非常重要。

---

# 七、真正改变硬件访问权限的是 GPT

TF-A 中能看到非常直观的代码。

例如 GPT library：

[TF-A lib/gpt_rme/gpt_rme.c](https://github.com/TrustedFirmware-A/trusted-firmware-a/blob/master/lib/gpt_rme/gpt_rme.c?utm_source=chatgpt.com)

其中有：

```c
gpt_delegate_pas(...)
gpt_undelegate_pas(...)
```

RMM/Root interface 最终会要求 Root firmware 完成类似：

```text
NS PAS
   ↓
Realm PAS
```

的 Granule Protection Information 变化。

TF-A RMMD 中也能看到 RMM 请求 GPT delegate/undelegate 的路径：

[TF-A services/std_svc/rmmd/rmmd_main.c](https://github.com/TrustedFirmware-A/trusted-firmware-a/blob/master/services/std_svc/rmmd/rmmd_main.c?utm_source=chatgpt.com)

旧式 GTSI 路径里非常直观：

```text
RMM_GTSI_DELEGATE
        ↓
gpt_delegate_pas()
```

GPT 更新之后，硬件 GPC 才建立最终边界。GPC 在内存访问时检查发起访问的 security state 与目标 PA 的 GPI；非法访问不会因为 Host 自己修改了 page table 就变合法。[chromium.googlesource.com](https://chromium.googlesource.com/chromiumos/third_party/arm-trusted-firmware/%2B/b109b0066974dfd8b47fae8922ae43da5bee5409/lib/gpt_rme/gpt_rme.c?utm_source=chatgpt.com)

于是：

```text
Host EL2

load [0x88000000]

      |
      v
 address translation
      |
      v
     GPC
      |
      +---- requester = NS
      |
      +---- GPT says REALM
      |
      X
```

所以：

> **真正把 Hypervisor 挡在门外的不是 RMM 的 `if()`，而是硬件 GPC。**

RMM 负责的是正确地管理这个硬件保护机制。

---

# 八、为什么 Delegate 后还要有一个 `DELEGATED` 状态？

因为：

```text
GPI = REALM
```

只说明：

> 这页已经不能再被 Normal World 随便访问。

但是它还没有说明：

```text
它是 Realm Descriptor？

还是 Stage-2 table？

还是 Realm data？

还是 vCPU context？
```

因此 RMM 需要自己的 object state：

```text
                  DELEGATED

                      |
        +-------------+-------------+
        |             |             |
        v             v             v
       RD            RTT           REC
                                      \
                                       \
                                       DATA
```

这其实类似你做 OP-TEE 时：

```text
Secure RAM
```

只是 security ownership；

而：

```text
thread_ctx
page table
TA memory
stack
heap
```

是软件语义。

---

# 九、第二阶段：创建 Realm Descriptor —— RD

现在 Host 准备：

```text
RD granule
root RTT granule(s)
Realm parameters
```

然后发：

```text
RMI_REALM_CREATE
```

当前 TF-RMM 实现在：

[TF-RMM runtime/rmi/realm.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/realm.c?utm_source=chatgpt.com)

入口：

```c
smc_realm_create(...)
```

它第一件非常值得注意的事情是：

```c
tr_find_lock_granule(...,
                     GRANULE_STATE_DELEGATED,
                     &g_rd);
```

也就是说：

```text
Host 不能随便给 RMM 一个地址：

“这个地址拿来当 RD。”
```

RMM 首先要求：

```text
这个 PA 必须已经被安全地 delegate。
```

状态必须合法：

```text
DELEGATED
    ↓
RD
```

而不是：

```text
NS
 ↓
RD          X
```

这就是 reference monitor 的典型做法。

---

# 十、当前 TF-RMM 里为什么又出现 `PARTIAL`？

这涉及当前主线的 SRO：

```text
SRO
= resumable / stateful long-running operation
```

现在 `REALM_CREATE` 并不一定一次调用就全部做完。

你会看到大概：

```text
DELEGATED
    |
    v
PARTIAL
    |
    | donate auxiliary memory
    | initialize object
    | validate
    v
RD
```

`smc_realm_create()` 先 reserve SRO context，然后：

```text
RD granule
DELEGATED
    ↓
PARTIAL
```

再进入 continuation 流程。

这样设计主要是因为现代 RMM 操作越来越复杂：

```text
memory donation
large ranges
device assignment
interruptibility
rollback
live firmware update
```

不适合假设一次 SMC 永远能原子完成。

这属于工程层增强，不改变 CCA 的根本模型。

---

# 十一、`realm_create_continue()` 才是真正构造 RD 的地方

这里是源码中非常值得你重点看的函数。

它做的事情大致可以抽象成：

```text
copy Realm parameters from NS
        ↓
validate parameters
        ↓
allocate VMID
        ↓
allocate MECID
        ↓
claim root RTT
        ↓
initialize RD
        ↓
initialize Stage-2 context
        ↓
initialize measurement
        ↓
REALM_NEW
```

你会看到类似：

```c
set_rd_state(rd, REALM_NEW);
```

然后：

```c
s2tt_ctx->g_rtt = ...;
s2tt_ctx->ipa_bits = ...;
s2tt_ctx->s2_starting_level = ...;
s2tt_ctx->num_root_rtts = ...;
s2tt_ctx->mecid = ...;
s2tt_ctx->vmid = ...;
```

这一段非常重要。

因为 **RD 就相当于整个 Realm 的 security descriptor**。

你可以先粗略类比：

```text
struct mm_struct
+
KVM VM object
+
security metadata
+
measurement state
```

但它不是其中任何一个单独对象。

---

# 十二、RD 里面最值得关注的是三组信息

可以把它看成：

```text
struct RD
{
    Realm lifecycle state

    virtualization state
        VMID
        IPA width
        Stage-2 context
        RTT root

    security state
        MECID
        RPV
        Realm instance ID

    attestation state
        RIM
        REM[]

    object ownership
        REC
        RTT
        device ...
}
```

其中：

```text
REALM_NEW
```

特别重要。

因为它表示：

> Realm 正处于“构造初始可信状态”的阶段。

这时候 Host 仍然可以：

```text
加载 initial image
建立 initial mappings
创建 REC
初始化 RIPAS
```

但是稍后：

```text
REALM_ACTIVE
```

之后，很多这种“构建 initial state”的操作就禁止了。

---

# 十三、这里 RIM 开始出现

在 `realm_create_continue()` 后面，你可以找到：

```c
measurement_init_rim(
    rd->measurement[RIM_MEASUREMENT_SLOT],
    rd->algorithm);
```

也就是说：

```text
Realm 创建开始
      ↓
RIM 初始化
      ↓
以后 image / REC / config 等
不断被测量进去
```

RIM：

```text
Realm Initial Measurement
```

你可以类比：

```text
TPM PCR
```

但语义不完全相同。

它最终回答的是：

> **“这个 Realm 在激活前，到底被构造成了什么？”**

---

# 十四、第三阶段：RTT —— 为什么 Realm 还需要自己的 Stage-2？

这是 CCA 架构里第二个最关键的东西。

普通 KVM：

```text
Guest VA
   |
Stage-1
   v
Guest IPA
   |
Stage-2             ← Hypervisor 控制
   v
Host PA
```

问题：

```text
如果 KVM 不可信，
那么谁能安全管理 Realm 的 Stage-2？
```

答案就是：

> **不能再让 Host 直接拥有 Realm 的 Stage-2 tables。**

于是：

```text
Host
    |
    | “请帮我建一个 mapping”
    |
    v
RMI
    |
    v
RMM
    |
    | modify protected RTT
    v
Realm Stage-2
```

---

# 十五、RTT 的本质

RTT：

```text
Realm Translation Table
```

本质就是：

> **RMM 管理的 Realm Stage-2 translation table。**

源码：

[TF-RMM runtime/rmi/rtt.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/rtt.c?utm_source=chatgpt.com)

Host 请求：

```text
RMI_RTT_CREATE
```

最终：

```c
smc_rtt_create()
    ↓
rtt_create()
```

Host 决定：

```text
这里需要一个下一级 page table
```

但真正：

```text
写 page table
建立 table descriptor
修改 S2TTE
维护 refcount
执行 BBM/TLBI
```

的是 RMM。

这正是我们之前说的：

```text
Policy                         Mechanism

Host                           RMM
 |                              |
决定需要什么 mapping            验证 mapping 是否安全
决定分配哪个 PA                  修改 protected RTT
决定什么时候运行                维护 security invariant
```

---

# 十六、GPT 和 RTT 为什么必须同时存在？

这是一个非常值得深入理解的问题。

很多初学 CCA 的人会问：

> 已经有 RTT/Stage-2 了，为什么还需要 GPT？

因为它们解决的问题完全不同。

假设：

```text
Realm 1 IPA
       ↓
     RTT
       ↓
PA = 0x88000000
```

RTT 回答：

```text
“Realm 内的这个 IPA 映射到哪个 PA？”
```

GPT 回答：

```text
“哪个 Security State 有权访问这个 PA？”
```

所以：

```text
           Realm EL1
               |
               | IPA
               v
             RTT
               |
               | PA
               v
              GPT
               |
               v
              DRAM
```

可以理解成两维权限。

第一维：

```text
Realm address-space ownership
```

第二维：

```text
system-wide security-state ownership
```

如果只有 RTT：

```text
Host 完全可以不用 Realm RTT

而是在自己的 NS page table 里：

NS VA → Realm PA
```

所以只保护 RTT 不够。

GPT/GPC 负责最终说：

```text
NS requester
      +
Realm PA

= DENY
```

Arm 对 CCA 的描述也是这个模型：GPT 标记 physical granule 属于哪个 PAS，而 GPC 在硬件访问路径上强制执行。[Arm 开发者](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/unlocking-the-power-of-data-with-arm-cca?utm_source=chatgpt.com)

---

# 十七、第四阶段：把 Realm 镜像真正放进去

现在我们有：

```text
RD
RTT
```

但 Realm 还是空的。

例如我们希望：

```text
Realm IPA 0x80000000
```

放：

```text
Linux kernel / firmware / payload
```

问题来了：

> Host 有 image，但 Realm memory Host 又不能访问，怎么把 image 塞进去？

这就是 CCA 很漂亮的一段设计。

---

# 十八、旧规范的 `RMI_DATA_CREATE`

很多 Arm RMM 1.0/1.1 资料写：

```text
RMI_DATA_CREATE
```

概念：

```text
NS source page
     |
     | Host can read
     |
     v
    RMM
     |
     | copy
     v
Realm protected DATA page
```

当前 TF-RMM 主线将这类操作重构为：

```text
RMI_RTT_DATA_MAP_INIT
```

源码：

[TF-RMM runtime/rmi/rtt_map.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/rtt_map.c?utm_source=chatgpt.com)

核心函数：

```c
smc_rtt_data_map_init(...)
```

参数抽象一下就是：

```text
RD
Realm DATA PA
Realm IPA
NS source PA
measurement flags
```

---

# 十九、这段源码非常值得逐步分析

其逻辑本质上是：

```text
1. RD 必须存在

2. Realm 必须还是 REALM_NEW

3. Realm IPA 合法

4. DATA PA 必须已经 DELEGATED

5. 找到 Realm RTT leaf

6. RMM 映射 Realm DATA page

7. 从 NS source page copy 内容

8. Extend RIM

9. 写 Realm S2TTE

10. DELEGATED → DATA
```

其中一个非常关键的判断是：

```c
if (get_rd_state_locked(rd) != REALM_NEW)
        return RMI_ERROR_REALM;
```

为什么？

因为：

> **Host 只允许在 Realm 激活之前定义 Realm 的 initial state。**

否则：

```text
Realm 已经启动运行

Host 突然：

“我要偷偷替换你的 kernel page。”

```

那 Confidential Computing 就毫无意义了。

---

# 二十、最精彩的是 copy 的方向

可以抽象为：

```text
       NS world

  source page
  0x90000000
       |
       | ns_buffer_read
       |
       v
============================ trust boundary

       RMM

       |
       | write using Realm access
       v

 Realm DATA page
 0x88000000

============================

       Realm
```

Host 可以控制：

```text
source
```

但不能直接控制：

```text
destination after delegation
```

所以 RMM 实际承担了一个：

> **trusted loader**

角色。

---

# 二十一、而且不是只 copy，还必须 measure

源码里会看到：

```c
measurement_data_granule_measure(...)
```

它更新：

```text
rd->measurement[RIM_MEASUREMENT_SLOT]
```

于是：

```text
RIM(n+1)

    = HASH(
          RIM(n)
          ||
          IPA
          ||
          page content
          ||
          metadata
      )
```

这里只是帮助理解的抽象，不代表规范的精确 hash 编码。

重要的是：

```text
Host 提供 image
      ↓
RMM copy
      ↓
RMM simultaneously measure
      ↓
image state → RIM
```

因此 Host 以后无法声称：

```text
“我加载的是 A”
```

实际上却加载 B，而仍生成 A 的 attestation。

---

# 二十二、这就是 measured launch

你可以把这个阶段理解成：

```text
Secure Boot
```

和：

```text
Measured Boot
```

在 Confidential VM 场景下的某种结合。

不是 RMM 决定：

```text
这个 Linux image 是不是厂商认可的。
```

而是：

```text
RMM 精确记录：

Host 到底给 Realm 构造了什么。
```

然后由远端 verifier 决定：

```text
这个 measurement
是不是我允许的 measurement。
```

这是非常重要的思想差别：

```text
RMM = measurement mechanism

Verifier = trust policy
```

再一次体现：

```text
Mechanism != Policy
```

---

# 二十三、RIPAS 又是什么？

当你继续看 RTT 代码，很快会碰到：

```text
RMI_RTT_INIT_RIPAS
RMI_RTT_SET_RIPAS
```

RIPAS：

```text
Realm IPA State
```

它解决的不是：

```text
IPA → PA
```

而是：

> **Realm 对某个 IPA 范围的语义预期是什么？**

最基本可以先理解成：

```text
EMPTY
RAM
```

因此：

```text
RTT mapping state
```

和：

```text
RIPAS
```

是两个不同维度。

例如：

```text
IPA 0x80000000

RIPAS = RAM

但暂时还没有 backing PA
```

可以表示：

> Realm 认为这里应该是 RAM，但 Host 尚未真正提供 physical backing。

这对：

```text
demand paging
memory balloon
dynamic memory
```

之类的机制非常重要。

---

# 二十四、这体现了 CCA 非常漂亮的“Host 管资源但不决定 Realm 语义”

Host 可以说：

```text
“现在我不给你 physical page。”
```

因为 Host 控制 physical resource availability。

但不能偷偷把：

```text
Realm 认为是 RAM 的区域
```

变成完全不同的语义而不经过受控协议。

所以又是：

```text
Resource availability
        ≠
Realm security state
```

---

# 二十五、第五阶段：创建 REC

现在有：

```text
Realm
RTT
DATA
```

但 CPU 还不知道怎么进入 Realm。

于是需要：

```text
REC
```

全称：

```text
Realm Execution Context
```

最简单理解：

> **REC ≈ Realm vCPU 的 protected architectural context。**

如果你熟悉 KVM：

```text
struct kvm_vcpu
```

会是一个很好的类比。

但区别非常关键：

```text
KVM vCPU context
    Hypervisor 可以直接读写

Realm REC
    Host 不能直接读写
```

---

# 二十六、REC 里面是什么？

大体上：

```text
REC
 |
 +-- GPR state
 |
 +-- PC
 |
 +-- PSTATE
 |
 +-- system register state
 |
 +-- virtual interrupt state
 |
 +-- pending operations
 |
 +-- attestation state
 |
 +-- pointer to RD
 |
 +-- auxiliary state
```

也就是说：

> **如果 Host 可以直接读取 REC，Realm confidentiality 就已经破坏了。**

因为即便 memory protected：

```text
x0-x30
PC
system registers
crypto intermediate values
```

也可能包含秘密。

所以 Confidential Computing 不只保护：

```text
DRAM
```

还必须保护：

```text
architectural CPU state
```

---

# 二十七、REC_CREATE 源码

看：

[TF-RMM runtime/rmi/rec.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/rec.c?utm_source=chatgpt.com)

入口：

```c
smc_rec_create(...)
```

它首先要求：

```text
REC PA state == DELEGATED
```

然后当前实现：

```text
DELEGATED
    ↓
PARTIAL
    ↓
allocate/donate REC AUX pages
    ↓
initialize REC
    ↓
REC
```

Host 会提供：

```text
PC
initial GPR
MPIDR
runnable flag
...
```

这些构成：

```text
initial CPU state
```

而 runnable REC 的初始状态还会进入 Realm measurement。

因此：

```text
initial memory
+
initial vCPU state
+
Realm configuration

        ↓

       RIM
```

这才是真正代表：

```text
“我启动的究竟是什么 Realm。”
```

---

# 二十八、第六阶段：`REALM_ACTIVATE`

当 Host 完成：

```text
RTT
initial DATA
RIPAS
REC
```

之后调用：

```text
RMI_REALM_ACTIVATE
```

当前源码非常简单：

```c
if (get_rd_state_locked(rd) == REALM_NEW) {
        set_rd_state(rd, REALM_ACTIVE);
}
```

就是：

```text
REALM_NEW
    ↓
REALM_ACTIVE
```

看起来只是改一个 enum。

但**安全语义非常重**。

---

# 二十九、Activate 是一个 trust boundary

`NEW` 可以理解成：

```text
Realm construction phase
```

`ACTIVE`：

```text
Realm runtime phase
```

所以：

```text
              REALM_NEW

Host still defines initial state
        |
        | image load
        | initial REC
        | initial RIPAS
        | RIM extension
        |
        v

        REALM_ACTIVATE

==============================

              ACTIVE

Realm initial identity is fixed
```

这和 Secure Boot 中：

```text
measurement → launch
```

很类似。

换句话说：

> **Activate 不是“启动一个 VM”这么简单，而是关闭 trusted launch 的构造窗口。**

---

# 三十、第七阶段：真正运行 Realm —— `REC_ENTER`

这是整个 RMM 最值得你深入源码的函数之一。

源码：

[TF-RMM runtime/rmi/run.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/run.c?utm_source=chatgpt.com)

入口：

```c
smc_rec_enter(rec_addr,
              rec_run_addr,
              res)
```

概念调用：

```text
KVM
 |
 | RMI_REC_ENTER
 v
RMM
 |
 | restore REC
 | configure R-EL2
 | enter Realm
 v
Realm EL1
```

Arm RMM specification 中也把 `RMI_REC_ENTER` 定义为 Host 将一个 REC 交给 RMM 执行 Realm 的核心接口。[Arm 开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.0-rel0-rc1_rmm-arch_external.pdf?utm_source=chatgpt.com)

---

# 三十一、`rec_run` 是非常值得理解的设计

调用：

```text
RMI_REC_ENTER(
    REC,
    REC_RUN
)
```

其中：

```text
REC
```

是 protected state。

而：

```text
REC_RUN
```

是 Host 与 RMM 之间的 communication structure。

这两个千万不要混淆。

可以画成：

```text
                    Realm protected

                      REC
                       |
               registers/context
                       |
=======================|=======================

                        RMM

=======================|=======================

                    REC_RUN
                       |
                 NS shared state
                       |
                      Host
```

Host 不能读 REC。

但是 Host 必须知道：

```text
Realm 为什么退出？
是不是 MMIO？
是不是 IRQ？
要模拟哪个访问？
```

于是 RMM 只通过：

```text
REC_RUN.exit
```

暴露必要信息。

这就是：

> **information mediation**

---

# 三十二、看 `smc_rec_enter()` 的第一段就能体会安全意识

代码首先会：

```text
zero rec_run.exit
```

源码注释直接解释：

> 防止 RMM stack 内容泄漏给 Host。

这就是 Confidential Computing code review 经常关注的问题：

```text
Host 是恶意输入者
+
Host 同时也是恶意观察者
```

所以：

```text
任何返回给 Host 的 byte
```

都必须当成潜在 information leak。

这一点和传统 Linux kernel driver 的 threat model 已经完全不同。

---

# 三十三、REC 运行前要检查什么？

当前代码大概按这种思路：

```text
REC address valid?
      ↓
REC state == REC?
      ↓
refcount == 0?
      ↓
REC runnable?
      ↓
increment REC refcount
      ↓
copy REC_RUN input from NS
      ↓
Realm state == ACTIVE?
      ↓
active_rec_count++
      ↓
validate vGIC / pending state
      ↓
restore execution context
      ↓
rec_run_loop()
```

注意：

```c
ns_buffer_read_addr(...)
```

而不是一直直接引用 Host memory。

原因之一就是：

> **Host memory 本身不可信，而且 Host 可以并发修改。**

所以安全代码常见模式是：

```text
copy
    ↓
validate snapshot
    ↓
operate on local trusted copy
```

这也是你以后 code review RMM 时很值得关注的一类 TOCTOU 问题。

---

# 三十四、真正的运行关系是什么？

运行时：

```text
                 Host / KVM
                    NS-EL2
                      |
                      | RMI_REC_ENTER
                      v
                     EL3
                      |
                      v
                 RMM R-EL2
                      |
                      | restore REC
                      | configure EL2 state
                      |
                      v
                  Realm EL1
                      |
                 Realm Linux
                      |
                   App EL0
```

Realm 运行期间：

```text
Host 不在 execution path
```

直到：

```text
interrupt
MMIO
stage-2 fault
RSI
PSCI
host call
...
```

导致退出。

---

# 三十五、这和 KVM 非常像，又非常不一样

普通 KVM：

```text
KVM
 |
 +-- owns vCPU state
 |
 +-- owns Stage-2
 |
 +-- enters guest
 |
 +-- handles exits
```

CCA：

```text
Host/KVM
 |
 +-- scheduling policy
 |
 +-- resource policy
 |
 +-- device emulation
 |
 +--------+
          |
         RMI
          |
          v
         RMM
          |
          +-- owns protected vCPU context
          |
          +-- owns protected Stage-2
          |
          +-- enters Realm
          |
          +-- sanitizes exit information
```

所以：

> **RMM 不是另一个完整 Hypervisor。**

它拿走的只是：

```text
安全关键的 virtualization mechanism
```

而 Host 仍保留：

```text
复杂且庞大的 virtualization policy
```

这正是 CCA 为了缩小 TCB 所做的核心拆分。Arm 也明确强调 Host 仍负责 Realm 生命周期、调度和资源管理，但不能因此访问 Realm 的代码和数据。[Arm 开发者](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/arm-and-confidential-computing?utm_source=chatgpt.com)

---

# 三十六、举一个 MMIO exit 场景

假设 Realm：

```c
*uart = 'A';
```

访问的是 unprotected MMIO。

执行：

```text
Realm EL1
    |
    | store MMIO
    v
Stage-2 fault / exit
    |
    v
RMM
```

RMM 判断：

```text
这是允许暴露给 Host 的 unprotected access
```

于是生成：

```text
REC_RUN.exit
```

然后：

```text
RMM
  |
  v
Host/KVM
  |
  | emulates MMIO
  v
UART / device model
```

之后：

```text
Host
 |
 | RMI_REC_ENTER
 v
RMM
 |
 v
Realm resumes
```

因此：

```text
Host 仍然可以负责 I/O
```

但：

```text
Host 不需要读取 Realm private RAM
```

这就是 Confidential VM virtualization 的关键。

---

# 三十七、第八阶段：Realm 自己调用 RSI

现在切换视角。

前面都是：

```text
Host → RMM
```

属于：

```text
RMI
```

Realm 运行起来以后，它也需要安全服务。

于是：

```text
Realm
   |
   | RSI
   v
RMM
```

例如：

```text
RSI_VERSION
RSI_MEASUREMENT_READ
RSI_MEASUREMENT_EXTEND
RSI_ATTEST_TOKEN_INIT
RSI_ATTEST_TOKEN_CONTINUE
...
```

这和你熟悉的：

```text
TA
 |
 | syscall
 v
OP-TEE core
```

在 conceptual model 上非常相似。

---

# 三十八、Attestation 正是在这里发生

源码：

[TF-RMM runtime/rsi/realm_attest.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rsi/realm_attest.c?utm_source=chatgpt.com)

Realm 首先：

```text
RSI_ATTEST_TOKEN_INIT(challenge)
```

RMM：

```text
challenge
   ↓
REC attestation state
   ↓
read RD measurements
   ↓
create Realm token
```

当前源码里：

```c
handle_rsi_attest_token_init()
        ↓
realm_attest_token_init()
```

然后会使用：

```text
rd->algorithm
rd->measurement
realm_instance_id
RPV
challenge
```

构造 token。

---

# 三十九、为什么 challenge 非常重要？

假设没有 challenge。

攻击者可以保存昨天的 token：

```text
Token_old
```

今天机器已经 compromise：

```text
Realm_bad
```

但攻击者继续 replay：

```text
Token_old
```

所以 verifier 提供：

```text
nonce / challenge
```

Realm token 要包含它：

```text
Token = Sign(
    measurement
    platform claims
    challenge
    ...
)
```

于是 token 只对这一次验证成立。

---

# 四十、为什么 Attestation 是 `INIT + CONTINUE`？

因为生成 token 可能不是一个非常短的操作。

尤其涉及：

```text
hash
COSE
signature
platform token
EL3 interaction
```

所以设计为：

```text
INIT
 ↓
initialize state
 ↓

CONTINUE
 ↓
possibly partial
 ↓
CONTINUE
 ↓
...
 ↓
complete
```

当前 TF-RMM 更是明显采用 resumable architecture。

`handle_rsi_attest_token_continue()` 会继续 token signing，而且还考虑：

```text
IRQ
firmware image sequence change
token generation state
Realm output buffer validation
```

RMM spec 里的 attestation sequence 本身也是这种可恢复流程。[Arm 开发者](https://developer.arm.com/-/cdn-downloads/permalink/Architectures/Armv9/DEN0137_1.0-rel0-rc1_rmm-arch_external.pdf?utm_source=chatgpt.com)

---

# 四十一、最终 attestation 在证明什么？

这时把之前的生命周期连起来：

```text
REALM_CREATE
      |
      v
initialize RIM
      |
      v
load initial DATA
      |
      +---- measure
      |
      v
create REC
      |
      +---- measure
      |
      v
activate
      |
      v
run Realm
      |
      v
RSI_ATTEST_TOKEN
      |
      v
RIM inserted into token
```

于是 remote verifier 得到的不是一句：

```text
“Trust me, this is a Realm.”
```

而是：

```text
Hardware/Platform evidence
          +
RMM/platform claims
          +
Realm Initial Measurement
          +
Realm extensible measurements
          +
challenge
```

从而决定：

```text
measurement == expected?
platform acceptable?
RMM acceptable?
lifecycle acceptable?

YES
 |
 v
release secret
```

这才真正完成：

```text
Confidential Computing
```

从“本地隔离”到“远程可验证隔离”的闭环。

---

# 四十二、第九阶段：Realm 销毁为什么不能直接 `free()`？

现在 Realm 不用了。

传统软件可能想：

```c
free(realm);
```

但在 Confidential Computing 中绝对不能这么简单。

因为：

```text
DATA
REC
RTT
RD
```

全都是安全对象。

如果释放顺序错误，就可能：

```text
Host 重新获得某个 PA

但旧 Realm 的 mapping / TLB
仍然可以访问它
```

或者：

```text
新的 NS owner
读取到旧 Realm secret
```

这都是严重安全漏洞。

---

# 四十三、当前 TF-RMM 的销毁顺序非常值得看

fake host 示例已经很好地展示了真实顺序：

[TF-RMM fake Host lifecycle example](https://github.com/TF-RMM/tf-rmm/blob/main/plat/host/host_build/src/host_setup.c?utm_source=chatgpt.com)

概念上：

```text
REC_DESTROY
      ↓
DATA_UNMAP
      ↓
DATA UNDELEGATE
      ↓
RTT_DESTROY
      ↓
RTT UNDELEGATE
      ↓
REALM_TERMINATE
      ↓
REALM_DESTROY
      ↓
RD / REC UNDELEGATE
```

注意不是：

```text
REALM_DESTROY
     ↓
everything gone
```

因为对象之间存在引用关系。

---

# 四十四、`REALM_TERMINATE` 为什么单独存在？

当前 `realm.c` 中有：

```c
smc_realm_terminate()
```

它本质是在做：

```text
ACTIVE
   ↓
ZOMBIE
```

但条件非常严格：

```text
active REC count == 0
```

也就是说：

> 不能在还有 CPU 正在 Realm 中执行的时候销毁 Realm。

当前代码甚至把：

```text
Realm lifecycle state
+
active REC count
```

组合进 atomic state，用 CAS 保证：

```text
REC_ENTER

和

REALM_TERMINATE
```

不会产生 race。

这是非常典型的安全状态机设计。

---

# 四十五、`REALM_DESTROY` 继续检查引用

再看：

```c
smc_realm_destroy()
```

你会发现：

```text
RD refcount 必须是 0
```

然后：

```text
Realm state 必须是 ZOMBIE
```

然后检查：

```text
root RTT refcount
VDEV refcount
```

都为 0。

最后才：

```text
release VMID
release MECID
release auxiliary resources
reclaim memory
```

所以：

```text
Destroy
```

不是一个：

```text
free()
```

而是：

> **证明所有可能指向这个 security domain 的引用都已经消失，然后才能撤销 domain。**

---

# 四十六、最后才是 Undelegate

这时：

```text
DATA / RTT / REC / RD

       ↓

DELEGATED
```

然后：

```text
RMI_*_UNDELEGATE
```

最终：

```text
GPT:

REALM
   ↓
NS
```

Host 才重新获得访问权。

所以物理 page 的完整生命周期实际上是：

```text
               Normal World

            GPT = NS
            state = NS

                 |
                 | DELEGATE
                 v

              GPT = REALM
          state = DELEGATED

                 |
       +---------+----------+---------+
       |         |          |         |
       v         v          v         v
      RD        RTT        REC       DATA

       |         |          |         |
       +---------+----------+---------+
                 |
                 v
             DELEGATED
                 |
                 | UNDELEGATE
                 v

             GPT = NS
             state = NS

               Normal World
```

这张图，我建议你把它牢牢记住。

---

# 四十七、现在把三个“状态维度”同时放在一起

这是理解 RMM 源码最本质的一步。

一台 Realm VM 实际上同时维护至少三套重要状态。

```text
① Physical Security State

      GPT / GPI

NS ---------------------- REALM


② RMM Object State

NS
 ↓
DELEGATED
 ↓
RD / RTT / DATA / REC
 ↓
DELEGATED
 ↓
NS


③ Realm Virtual Memory State

Realm IPA
   |
   +-- RTT translation
   |
   +-- RIPAS
   |
   +-- permissions
```

再加上第四个：

```text
④ Realm lifecycle

NEW
 ↓
ACTIVE
 ↓
ZOMBIE
```

以及第五个：

```text
⑤ Measurement state

RIM
REM[0..n]
```

Confidential Computing 的复杂度很大程度上就在于：

> **一次操作必须保证这几套 state machine 永远保持一致。**

---

# 四十八、举一个真实的安全 bug 思考题

假设某个实现错误地允许：

```text
RMM granule state = DATA
```

但是：

```text
GPT GPI = NS
```

那么：

```text
Realm RTT
    |
    v
DATA page
```

看起来完全正常。

但 Host：

```text
NS EL2
  |
  | load PA
  v
DATA
```

也能读。

Confidentiality 完全失效。

反过来，如果：

```text
GPT = REALM
```

但是 RMM 错误地允许同一 PA：

```text
同时成为 Realm A DATA
+
Realm B DATA
```

那么 GPT 也救不了你。

因为：

```text
A 和 B 都处于 Realm security state
```

真正阻止 Realm 之间 aliasing 的是：

```text
RMM ownership tracking
+
RTT invariants
```

所以：

> **GPT 解决 world-level isolation；RMM state machine 解决 Realm object ownership；RTT 解决 per-Realm address-space isolation。**

这三个缺一不可。

---

# 四十九、这就是 RMM 的真正角色：Reference Monitor

如果从安全架构而不是源码文件来看，RMM 本质是：

```text
Untrusted Host
      |
      | request
      v
+--------------------------+
|           RMM            |
|                          |
| validate state           |
| validate ownership       |
| validate transition      |
| update protected state   |
| update measurement       |
| coordinate EL3 / GPT     |
+--------------------------+
      |
      v
Protected Realm
```

Host 永远不是：

```text
write RD
write REC
write RTT
change GPT
```

而是：

```text
REQUEST:

please create RD
please map page
please create REC
please run REC
```

RMM 回答：

```text
Is this transition legal?
```

如果合法：

```text
RMM performs it.
```

这就是：

# Management without Access

在源码层面的真正实现。

---

# 五十、所以 `RMI` 可以怎样理解？

不要简单把 RMI 理解成：

```text
一套 SMC API
```

更准确地说：

> **RMI 是“不可信 Resource Manager 对可信 Realm Monitor 提交安全状态转换请求”的协议。**

所以：

```text
RMI_REALM_CREATE
```

不是：

```text
create_vm()
```

而是：

```text
请求安全状态机：

DELEGATED memory
        ↓
valid Realm descriptor
```

同理：

```text
RMI_RTT_CREATE
```

是：

```text
DELEGATED
   ↓
trusted stage-2 object
```

`REC_CREATE`：

```text
DELEGATED
   ↓
protected CPU context
```

`DATA_MAP_INIT`：

```text
DELEGATED
   ↓
measured Realm data
```

这样再看 `handler.c` 就完全不一样了。

你看到的不再是一堆 API，而是一张：

> **Realm security-state transition table。**

---

# 五十一、把整个过程压缩成一条源码调用链

如果你现在实际 clone TF-RMM，我建议脑中始终保持这条主线：

```text
                 Host/KVM
                    |
                    | SMC_RMI_xxx
                    v
                TF-A RMMD
                    |
                    v
        runtime/core/handler.c
                    |
         +----------+-----------+
         |          |           |
         v          v           v

   realm.c       rtt.c       rec.c
REALM_CREATE   RTT_CREATE  REC_CREATE
ACTIVATE                   DESTROY
DESTROY

         |
         +----------+
                    |
                    v
               rtt_map.c
          RTT_DATA_MAP_INIT
          RTT_DATA_MAP
          RTT_DATA_UNMAP

                    |
                    v
                 run.c
              REC_ENTER
                    |
                    v
              rec_run_loop()
                    |
                    v
                Realm EL1
                    |
                    | RSI
                    v
          runtime/rsi/*.c
                    |
                    v
          realm_attest.c
```

外面还有另一条纵向安全链：

```text
RMM
 |
 | RMM-EL3 interface
 v
TF-A / Root EL3
 |
 | GPT change
 v
GPT / GPC hardware
```

于是软件和硬件完全串起来了。

---

# 五十二、当前源码和旧规范名字的对应关系

你后面查资料时很可能会因此困惑，所以提前整理：

| 老资料/规范常见概念 | 当前 TF-RMM 主线看到的东西 | 含义 |
|---|---|---|
| `RMI_GRANULE_DELEGATE` | `RMI_GRANULE_RANGE_DELEGATE` | NS → Realm ownership |
| `RMI_DATA_CREATE` | `RMI_RTT_DATA_MAP_INIT` | 初始化 Realm DATA + mapping + measurement |
| `RMI_DATA_DESTROY` | 新的 RTT/data unmap flow | 移除 protected DATA |
| 单次 command | SRO + `RMI_OP_CONTINUE` | 支持长操作、中断和恢复 |
| 单页操作 | range/list API 越来越多 | 减少大量 RMI round-trip |

所以看到旧文章时不要觉得架构变了。

变化主要在：

```text
ABI engineering
scalability
resumability
range operation
device assignment
```

安全模型仍然是：

```text
Host requests
     ↓
RMM validates
     ↓
RMM performs protected transition
```

---

# 五十三、如果把它和你熟悉的 OP-TEE 对照，会更加清晰

可以做一个很有意思的对应：

| OP-TEE / TrustZone | Arm CCA / RMM |
|---|---|
| Secure physical memory | Realm PAS |
| TZASC / security attribute | GPT/GPC |
| Secure page tables | RTT |
| OP-TEE core | RMM |
| thread context | REC |
| TA secure memory | Realm DATA |
| SMC Normal→Secure | RMI Host→RMM |
| TEE syscall / secure service | RSI Realm→RMM |
| TA measurement / secure boot | RIM / Realm attestation |
| Normal World requests service | Host requests Realm management |

但最重要的区别仍然是：

```text
OP-TEE
    是一个 Trusted OS

RMM
    不是 Realm OS
```

RMM 并不负责：

```text
filesystem
scheduler policy
network
TA services
application runtime
```

它只负责极小的一组：

```text
security-critical virtualization primitives
```

这就是为什么 RMM 可以比一个完整 Hypervisor 小得多，也因此更适合作为 Confidential Computing TCB。

---

# 五十四、我认为你现在最值得抓住的三个“架构本质”

第一层是：

```text
GPT/GPC
```

解决：

> **Host 即便拥有最高的 NS privilege，也不能访问 Realm physical memory。**

第二层是：

```text
RMM object state + RTT + REC
```

解决：

> **Host 即便负责管理 Realm，也不能直接修改 Realm 的安全关键状态。**

第三层是：

```text
RIM + Attestation
```

解决：

> **远程 workload owner 如何知道前面两层真的按预期运行。**

所以完整闭环是：

```text
              Isolation
                  |
           GPT / GPC / RTT
                  |
                  v
           Protected State
                  |
              RMM / REC
                  |
                  v
             Measurement
                  |
               RIM
                  |
                  v
             Attestation
                  |
                  v
         Remote Verification
```

---

# 五十五、建议你下一步真正读源码时按这个顺序

1. 先看 `runtime/core/handler.c`，建立完整 RMI API 地图。[handler.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/core/handler.c?utm_source=chatgpt.com)
2. 然后看 `runtime/rmi/realm.c` 的 `smc_realm_create()` / `realm_create_continue()` / `smc_realm_activate()`，理解 RD 和 Realm lifecycle。[realm.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/realm.c?utm_source=chatgpt.com)
3. 接着看 `runtime/rmi/rtt.c`，重点不是每个 S2TTE bit，而是 RTT ownership 和 table walk。[rtt.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/rtt.c?utm_source=chatgpt.com)
4. 再看 `runtime/rmi/rtt_map.c::smc_rtt_data_map_init()`，这是把 **memory ownership + Stage-2 + RIM** 三条线真正连接起来的地方。[rtt_map.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/rtt_map.c?utm_source=chatgpt.com)
5. 看 `runtime/rmi/rec.c::smc_rec_create()`，理解 protected vCPU object。[rec.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/rec.c?utm_source=chatgpt.com)
6. 再重点攻 `runtime/rmi/run.c::smc_rec_enter()` → `rec_run_loop()`，这是整个 RMM runtime 的核心。[run.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rmi/run.c?utm_source=chatgpt.com)
7. 然后进入 `runtime/rsi/realm_attest.c`，把 RIM、challenge、token、Realm→RMM 调用串起来。[realm_attest.c](https://github.com/TF-RMM/tf-rmm/blob/main/runtime/rsi/realm_attest.c?utm_source=chatgpt.com)
8. 最后回到 TF-A 的 `gpt_rme.c` 和 RMMD，把 RMM 上面的 Root/EL3/GPT 一层补齐。[TF-A GPT implementation](https://github.com/TrustedFirmware-A/trusted-firmware-a/blob/master/lib/gpt_rme/gpt_rme.c?utm_source=chatgpt.com)

如果沿着这条路径真正读完一遍，你对 CCA 的认知就会从“RMM/GPT/Realm 是几个组件”，转变成：

```text
                    malicious Host

                         |
                         | untrusted requests
                         v

                   RMI state machine

                         |
                         v

              +---------------------+
              |        RMM          |
              |                     |
              | ownership invariant |
              | RTT invariant       |
              | REC invariant       |
              | measurement         |
              +----------+----------+
                         |
                +--------+--------+
                |                 |
                v                 v
            Root EL3           Realm
                |                 |
               GPT               RSI
                |                 |
                v                 v
               GPC           Attestation
```

**这才是 Arm CCA/RMM 的架构本质：RMM 不是替代 Hypervisor，而是在不信任 Hypervisor 的前提下，把那些“绝对不能交给 Hypervisor”的状态和机制抽出来，放进一个小型 Reference Monitor 中，再由硬件 GPT/GPC 为它提供不可绕过的底层 enforcement。**

而下一步如果继续深挖，我最推荐直接拿 **`smc_realm_create()` → `RTT_DATA_MAP_INIT` → `smc_rec_create()` → `smc_rec_enter()`** 这四个函数做一次“逐函数 + 关键结构体 + 锁/refcount + 状态转换 + 攻击者视角”的源码级走读。那一轮基本就会进入真正的 RMM implementation 层了。

------------------


