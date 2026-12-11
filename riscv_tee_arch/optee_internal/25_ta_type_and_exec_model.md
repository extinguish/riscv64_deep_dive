# **OP-TEE OS Internals — Chapter 25**

## **Trusted Application Types, Execution Models & Privilege Boundaries**

PART V · Trusted Application Runtime & Lifecycle · 源码基线：OP-TEE 4.11.0

本章我们开始进入 OP-TEE OS 的 Trusted Application Runtime。

这一章暂时不深入 ELF Loader、Session Manager 的全部实现细节（它们分别属于 Chapter 27 和 Chapter 29），而是先研究一个更根本的问题：

**为什么 OP-TEE 要同时提供 User TA、Pseudo TA、不同的 TA 加载来源，以及 Secure Partition？它们各自承担什么职责，究竟有什么不同的安全属性？**

理解这个问题，对于今后修改 OP-TEE Core 非常重要。

因为有些功能看起来完全相同，仅仅因为选择了不同的实现方式，就可能具有截然不同的安全风险。

例如，我们希望提供一个读取 SoC 安全设备状态的服务。

同一个需求可以设计为：

- User TA 直接实现业务逻辑。
- PTA 直接访问 Secure MMIO。
- User TA 通过 PTA 访问设备。
- Secure Partition 通过 FF-A 提供独立安全服务。

这些方案不只是代码组织方式不同，而是在 **Privilege、Memory Isolation、TCB、Communication ABI、Lifecycle 和 Fault Containment** 等维度具有不同的设计取舍。

本章要建立的核心认识是：

> Trusted Application 是 OP-TEE 提供的一种安全服务模型，但不同 TA 形态并不具有相同的权限、安全隔离或运行时语义。安全架构设计的关键，不是代码是否运行在 Secure World，而是代码在 Secure World 内部还拥有哪些权限、能够访问什么资源，以及发生故障后能影响哪些其他组件。

## **本章学习目标**

完成本章后，应能独立回答：

1. 为什么 Secure World 内部仍然需要 User/Kernel Privilege Separation？
2. User TA、PTA 和 Secure Partition 有什么本质区别？
3. REE FS TA、Early TA 和 Secure Storage TA 是不同的执行模型，还是不同的加载来源？
4. 为什么 PTA 往往比 User TA 更危险？
5. TA UUID、Signing Key、Client Identity 和 Session 分别解决什么问题？
6. 为什么 `TA_FLAG_SINGLE_INSTANCE`、`TA_FLAG_MULTI_SESSION` 不只是简单的性能选项？
7. 一个安全服务应如何选择部署方式？
8. 将 PTA 改成 User TA 后，是否必然提高系统安全性？

# **25.1 首先建立正确的分类模型**

很多工程师学习 OP-TEE 时，容易把所有带有 TA 名字的组件放在同一个层次。

例如：

```
User TA
Pseudo TA
Early TA
REE FS TA
Secure Storage TA
Secure Partition
```

如果直接把它们当成六种互斥的应用类型，我们就已经误解了 OP-TEE 的架构。

实际上，应该从三个独立维度分类：

- **Execution Model：** 这段代码以什么权限、在什么执行环境中运行？
- **Deployment / Loading Model：** 程序镜像存储在哪里，如何被发现、认证和加载？
- **Service / Communication Model：** 外部如何发现和调用它，如何管理状态？

## **25.1.1 第一维：Execution Model**

Trusted Execution Models

OP-TEE Secure Kernel

Pseudo TA / PTA

Core privilege · Kernel address space · Core APIs

User TA

Unprivileged secure execution

libutee · Syscalls · TA VM

Secure Partition

Isolated SP execution

FF-A · Endpoint · SPMC

逻辑关系图：PTA 属于 Core 的特权代码；User TA 和 SP 都可能以非特权方式运行，但其生命周期、调用协议与隔离契约不同。SP 的具体权限由其运行环境决定。

官方文档明确将传统 OP-TEE TA 分成 User Mode TA 和 Pseudo TA 两类，并指出 PTA 实际上是 Core 对外暴露的服务接口，运行在 OP-TEE Core 的特权级，而 User TA 处于更低的特权级。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



所以首先建立一个简单的原则：

**不要因为 PTA 名字中包含 TA，就认为它和 User TA 具有相同的隔离属性。**

## **25.1.2 第二维：Loading Model**

User TA 可以具有不同的存储与加载来源：

| 类型                | 镜像来源                    | 用户态执行  | 特点                       |
| ----------------- | ----------------------- | ------ | ------------------------ |
| REE FS TA         | Normal World Filesystem | 是      | 独立部署，加载时验证               |
| Early TA          | OP-TEE Core Image 中的数据段 | 是      | 不依赖 REE 文件系统即可获得         |
| Secure Storage TA | OP-TEE 管理的 TA 数据库及受保护文件 | 是      | 支持受管理的安装与加载              |
| PTA               | 静态链接到 OP-TEE Core       | 否      | Core 特权服务                |
| Secure Partition  | SP 镜像及其 Manifest        | 通常独立运行 | FF-A Endpoint、独立 SP 生命周期 |

这里有一个重要的区别：

**Early TA 虽然随 Core Image 一起交付，但它依旧是 User TA，并不会因为嵌入 Core Image 就自动变成 Kernel Code。**

同理，REE FS TA 虽然存储在不可信的 Normal World 文件系统中，只要它通过安全校验，加载后依旧可以作为可信的 User TA 执行。

也就是说：

\\[ \text{Image Location}\neq\text{Runtime Privilege} \\]

上游 4.11.0 文档明确区分 Early TA、REE FS TA 和 Secure Storage TA，并描述它们进入 User TA Loader 后共享的执行准备机制。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



## **25.1.3 第三维：Communication Model**

对于传统 User TA 和 PTA，主要对外接口是 GlobalPlatform TEE Client/Session/Command 模型。

```
Client
   |
   | OpenSession(UUID)
   v
TA Service
   |
   | InvokeCommand(Command ID, Parameters)
   v
Service Implementation
   |
   | CloseSession()
   v
Session Cleanup
```

对于 Secure Partition，主要通信抽象则是 FF-A Endpoint 和消息传递。

```
FF-A Endpoint A
       |
       | Direct / Indirect Message
       v
SPMC
       |
       | Endpoint Routing
       v
Secure Partition B
```

Secure Partition 不天然具有传统 GP TA 那种 OpenSession/InvokeCommand/CloseSession 生命周期。上游 OP-TEE SPMC 文档将 SP 描述为由 SPMC 管理、通过 FF-A 消息通信的 Endpoint。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



这意味着：

- UUID 可能用于发现 GP TA，也可能出现在 SP 的描述信息中，但并非统一的权限证明。
- TA Session 和 FF-A Endpoint Connection 不是同一个抽象。
- GP 参数模型和 FF-A Memory Transaction 也不能直接视为等价。

这一分类模型，将贯穿后续所有讨论。

# **25.2 User TA：为什么 Secure World 内部还需要用户态？**

## **25.2.1 TrustZone 并不等于完整的隔离体系**

我们先考虑一个问题：

如果整个 Secure World 都是可信的，为什么不直接将所有安全服务编译进 OP-TEE Kernel？

这其实是一个典型的 OS Architecture 问题。

从硬件角度看，Arm TrustZone 主要解决的是：

```
Normal World          Secure World
    |                      |
    |    Hardware          |
    |    Isolation         |
    |<-------------------->|
    |                      |
  Linux                 OP-TEE
```

但这种隔离只保证了 Normal World 不能直接访问受保护的 Secure World 资源。

它并不能保证：

- 一个有 Bug 的安全服务不能破坏整个 Secure Kernel。
- 两个属于不同安全主体的安全应用不能互相读取内存。
- 某个 TA 无法直接修改安全设备寄存器。
- 一个被攻破的 TA 不能访问其他 TA 的长期密钥。

因此，OP-TEE 在 Secure World 内部进一步引入 User/Kernel Privilege Separation。

以经典 Arm TrustZone A-profile 配置为例：

```
Normal World
    |
    +-- Linux Kernel
    +-- Linux User Applications


Secure World
    |
    +-- S-EL1 / Secure PL1
    |      OP-TEE Core
    |      PTA
    |
    +-- S-EL0 / Secure PL0
           User TA-A
           User TA-B
           User TA-C
```

其中 Secure EL0 的 TA 无法直接执行内核特权操作，也不能任意访问 Kernel 的地址空间。

注意：上面的 EL 表述适用于相应的 Arm 执行配置；不能直接把 Arm S-EL0/S-EL1 一一套用到当前 RISC-V TEE 实现。RISC-V 上的保护能力必须由实际的 Privilege Mode、Domain 与系统内存保护架构共同保证。

### **两层隔离解决的问题不同**

| 隔离层次                              | 主要保护目标               |
| --------------------------------- | -------------------- |
| Normal World ↔ Secure World       | 防止非安全世界访问受保护资源       |
| User TA ↔ Secure Kernel           | 防止不可信或有漏洞的 TA 获取内核权限 |
| User TA-A ↔ User TA-B             | 隔离不同 TA 的私有状态与内存     |
| Secure Device ↔ Non-Secure Device | 限制 CPU 之外的设备访问权限     |

一个实现必须分别验证这些隔离层次，不能仅凭“运行在 Secure World”断言所有隔离已经成立。

## **25.2.2 User TA 的真实运行环境**

User TA 不拥有独立的完整操作系统。

它依赖 OP-TEE Core 提供受控的运行时环境。

User TA Runtime Stack

User TA Application

TA_CreateEntryPoint · TA_InvokeCommandEntryPoint

libutee · libutils · User Runtime

TEE API · Heap · Objects · Session API

Syscall Boundary

utee\_\* · Privilege Transition

OP-TEE Secure Kernel

TA Manager · VM · Storage · Crypto · PTA · Drivers

例如 User TA 需要进行 AES 加密。

它可以使用：

```
TEE_AllocateOperation(...);
TEE_CipherInit(...);
TEE_CipherUpdate(...);
TEE_CipherDoFinal(...);
```

但是它并不因此拥有直接访问硬件 AES Engine 的权限。

通常执行路径是：

```
User TA
   |
   v
TEE_CipherDoFinal()
   |
   v
libutee
   |
   v
utee syscall
   |
   v
OP-TEE Crypto Service
   |
   v
Crypto Framework
   |
   +-- Software Backend
   |
   +-- Hardware Backend
```

这层设计解决了两个核心问题。

**第一，限制权限。**

应用程序只获得完成加密服务所必需的接口，而不获得硬件寄存器和内核全局状态的访问能力。

**第二，隔离实现。**

Crypto Backend 可以改变，TA 的业务代码通常不需要随之改变。

这就是传统 OS Syscall Abstraction 在 TEE 中的价值。

## **25.2.3 User TA 为什么不是 Linux Process？**

二者有不少相似点：都可能拥有独立地址空间，都以非特权方式执行，都通过系统调用访问内核服务。

但不能因此将 User TA 简单理解为 Linux Process。

| 特性             | Linux Process       | OP-TEE User TA            |
| -------------- | ------------------- | ------------------------- |
| 独立地址空间         | 是                   | 是                         |
| User/Kernel 隔离 | 是                   | 是                         |
| 系统调用           | Linux Syscall       | OP-TEE `utee_*` Syscall   |
| 进程创建           | fork/exec 等         | 通过 TA Manager 加载/实例化      |
| 通用调度           | Linux Scheduler     | 依赖 OP-TEE 调用执行模型          |
| 生命周期           | Process 生命周期        | TA Context + Session 生命周期 |
| IPC            | 多种 Linux IPC        | GP Session 等服务接口          |
| 文件系统           | VFS、FD              | GP Trusted Storage Object |
| 信任策略           | 用户、Capability、LSM 等 | TA 身份、Session、TEE Policy  |

有一个设计细节尤其需要理解。

**Session 与 TA Instance 并不是一回事。**

一个 User TA Instance 可能被多个 Session 引用；也可能每个新的 Session 都创建新的 TA Instance。

这是 TA Flags 决定的，不是 Client 调用方式决定的。

所以，理解 User TA 必须分别追踪：

```
TA Binary
    |
    v
TA Instance / Context
    |
    +-- Session A
    |
    +-- Session B
    |
    +-- Session C
```

后面我们会进一步研究这些关系。

# **25.3 三种 User TA 加载来源的设计思想**

这是 OP-TEE 中很容易被忽略、但对系统架构非常重要的地方。

为什么一个 User TA 要支持多种加载来源？

关键原因是：

**不同的安全服务，对可用时机、部署方式、更新能力以及信任根的要求不同。**

## **25.3.1 REE FS TA：可部署、可更新，但依赖 Normal World**

典型路径：

```
Linux CA
    |
    v
TEEC_OpenSession(UUID)
    |
    v
OP-TEE Core
    |
    v
TA Store Lookup
    |
    v
RPC -> tee-supplicant
    |
    v
Normal World Filesystem
    |
    v
UUID.ta
    |
    v
Shared Memory
    |
    v
OP-TEE TA Verification
    |
    v
ldelf / TA Mapping
    |
    v
User TA
```

REE FS TA 的设计非常巧妙。

**它把代码的存储位置与代码的信任属性分离了。**

Normal World 负责提供 TA Binary，但 OP-TEE Core 负责验证并决定是否接受这个 Binary。

设：

- \\(B\\)：TA Binary。
- \\(S\\)：Binary 对应的 Signature。
- \\(K\\)：OP-TEE 信任的验证公钥。

核心认证逻辑可以抽象为：

\\[ \operatorname{Verify}(K,B,S)=\text{true} \\]

只有通过验证的 Binary，才有资格继续进行安全加载。

当然，实际实现还需要校验 Header、UUID、长度、版本、ELF 格式以及内存映射权限等。

一个非常重要的安全结论是：

**签名验证可以证明 Binary 符合相应的签名授权策略，但并不自动证明该 Binary 是最新版本。**

OP-TEE 文档规定，REE FS TA 可通过 `ta_ver.db` 管理版本；但对应的有效 Rollback Protection 取决于受保护的存储后端，官方明确指出该机制在启用 RPMB FS 的条件下才具备相应的防回滚保证。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



因此：

\\[ \text{Authentication}\neq\text{Freshness} \\]

这是选择 REE FS TA 时必须考虑的架构约束。

### **工业应用举例**

假设一个设备厂商希望升级用于证书管理的 TA。

REE FS TA 很适合这个需求，因为：

- 不需要重新编译 OP-TEE Core。
- 可以独立分发新的 TA Binary。
- Kernel 可以沿用统一的 TA 验证与加载逻辑。

但它带来了额外要求：

- 签名密钥如何管理？
- 如何防止旧版本恢复？
- TA ABI 如何兼容旧数据？
- Normal World 文件系统损坏时如何恢复？
- 多版本 TA 与持续运行的旧 TA Instance 如何协调？

这些都是部署架构需要解决的问题，而不只是 Loader 本身的问题。

## **25.3.2 Early TA：解决启动依赖问题**

Early TA 的设计核心并不是性能，而是 **Boot Dependency**。

假设 OP-TEE 启动时需要某个安全服务，但是这个服务又被实现为 User TA。

如果它只能通过 REE FS 加载，就需要：

```
Linux Boot
    |
    v
TEE Driver Probe
    |
    v
tee-supplicant Start
    |
    v
REE FS Accessible
    |
    v
TA Loading
```

但如果它是一个引导阶段就需要使用的服务，就会形成依赖问题。

为了解决这个问题，OP-TEE 可以将 User TA Binary 嵌入 OP-TEE Core Image。

```
OP-TEE Core Image
    |
    +-- Core Code
    |
    +-- Core Data
    |
    +-- Early TA Binary Data
            |
            v
       TA Store
            |
            v
          ldelf
            |
            v
         User TA
```

注意这里的三个细节：

第一，Early TA Binary 被包含在 Core Image 中，但并不意味着它与 Core Code 使用同一个权限级别。

第二，它不需要依赖 Normal World 提供 TA 文件，因而可以在更早的系统阶段被加载。

第三，**Early TA 可在早期被加载，不代表它自动执行**。仍需区分镜像可用性、TA 加载与 TA 实例初始化。

源码可以从 [core/kernel/early_ta.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/early_ta.c?utm_source=chatgpt.com) 开始，并配合 `mk/config.mk` 中的 `EARLY_TA_PATHS` 配置分析。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **Early TA 的安全性是否一定比 REE FS TA 更高？**

不能简单这样判断。

Early TA 具有更强的交付绑定关系：它随 OP-TEE Core Image 一起构建和交付，其信任链更多依赖 Core Image 的可信启动与完整性保护。

但是：

- 它依然可能包含内存安全漏洞。
- 它依然需要 TA VM 隔离。
- 它依然可能调用不安全的 PTA。
- 它的更新可能需要更新包含它的 Firmware Image。
- 镜像部署方式本身不解决所有运行时攻击。

所以，Early TA 最显著的价值是 **启动可用性和交付绑定性**，而不是获得更高的 CPU 执行权限。

## **25.3.3 Secure Storage TA：独立安装与受管理的存储**

OP-TEE 还支持存放在安全存储管理体系中的 User TA。

其目的之一，是允许 TA 独立安装，并由 TEE 维护安装信息和加密保护。

在 4.11.0 文档描述的机制中，TA Database 记录安装元数据，TA Binary 则作为独立加密且具备完整性保护的文件存储。数据库可以使用 REE FS 或 RPMB 作为底层安全存储后端。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



这里需要注意，**Secure Storage TA 并不意味着 TA Binary 必须直接存放在 RPMB 中**。

它与安全存储服务、TA Database、REE 文件系统和相应的密钥保护机制共同组成加载体系。

### **三种来源的比较**

| 维度        | REE FS TA | Early TA       | Secure Storage TA |
| --------- | --------- | -------------- | ----------------- |
| 独立部署      | 容易        | 较困难            | 支持受管理的安装          |
| 依赖 REE FS | 是         | 加载本身不依赖        | 通常涉及受保护文件服务       |
| 启动早期可用    | 通常否       | 是              | 取决于存储初始化          |
| 完整性信任     | TA 签名验证   | Core Image 可信链 | 受管理的存储完整性机制       |
| 更新        | 可独立更新     | 通常随 Firmware   | 通过安装管理            |
| 运行权限      | User Mode | User Mode      | User Mode         |

**重要结论：** 三种来源最终都可以采用同一种 User TA 执行模型。这是 OP-TEE 将 TA Store 与 Runtime 分离的直接收益。

# **25.4 Pseudo TA：为什么一个 TA 可以拥有 Kernel Privilege？**

接下来研究与 User TA 差异最大的 PTA。

官方文档有一个很重要的定义：PTA 从严格意义上说，并不是运行在独立用户态环境中的 TA，而是 OP-TEE Core 通过类似 TA 的 Client API 向外提供的一种服务接口。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



## **25.4.1 PTA 是一个 Kernel Service Endpoint**

从架构上看：

```
User TA / Linux CA
          |
          | Session API
          v
    TA Manager
          |
          | UUID Lookup
          v
    Pseudo TA
          |
          | Direct C Calls
          v
    OP-TEE Core
          |
          +-- MMU
          +-- Crypto
          +-- Drivers
          +-- Secure Storage
          +-- Platform Services
```

PTA 没有通常意义上的独立 User TA Address Space。

它的实现代码与 OP-TEE Core 一起构建，拥有与 Core 相同的特权级。

这意味着：

- PTA 可以调用 Kernel Internal API。
- PTA 可以在被授权和正确配置的前提下管理安全硬件资源。
- PTA 的错误指针操作可能破坏 Core 内存。
- PTA 的死锁可能影响整个 Secure Kernel 的可用性。
- PTA 的漏洞可能直接扩大到 Kernel 权限。

因此我们可以用下面的关系理解 PTA：

\\[ \text{PTA Compromise Impact}\approx\text{Kernel Compromise Potential} \\]

这不是说每个 PTA 漏洞都会导致完整的内核控制，而是说 PTA 缺少 User TA 那种硬件强制的 Kernel/User 隔离边界。

## **25.4.2 从源码看 PTA 的定义方式**

先看真实的头文件：

[core/include/kernel/pseudo_ta.h](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/include/kernel/pseudo_ta.h?utm_source=chatgpt.com)

其中 `struct pseudo_ta_head` 定义了 PTA 的描述符，包含 UUID、名称、Flags 和一组 Entry Point。

为了便于阅读，将该结构整理成如下简化版本：

```
/* 示意：省略属性和部分细节 */
struct pseudo_ta_head {
    TEE_UUID uuid;
    const char *name;
    uint32_t flags;

    TEE_Result (*create_entry_point)(void);
    void (*destroy_entry_point)(void);

    TEE_Result (*open_session_entry_point)(
        uint32_t param_types,
        TEE_Param params[4],
        void **session_ctx);

    void (*close_session_entry_point)(
        void *session_ctx);

    TEE_Result (*invoke_command_entry_point)(
        void *session_ctx,
        uint32_t cmd,
        uint32_t param_types,
        TEE_Param params[4]);
};
```

其本质是一个 **带有 Session 语义的 Kernel Callback Interface**。

在 `core/pta/stats.c` 中，实际注册方式为：

```
pseudo_ta_register(
    .uuid = STATS_UUID,
    .name = "stats.pta",
    .flags = PTA_DEFAULT_FLAGS,
    .invoke_command_entry_point = invoke_command
);
```

源码中 `pseudo_ta_register()` 将描述符放入专门的静态注册集合，供 Core 后续查找和管理，而不是动态创建一个 User TA Binary。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **这里真正重要的架构抽象是什么？**

PTA 的执行代码本身只是普通内核 C 函数。

但 OP-TEE 通过 `pseudo_ta_head` 把它包装成具有以下属性的服务：

```
UUID
  +
Entry Point
  +
Session
  +
Command ID
  +
TEE_Result
  +
TA Manager
```

因此，调用者可以使用统一的 Session API，而无须知道目标究竟属于 User TA 还是 PTA。

这类似于 OS 设计中的 **Interface Polymorphism**。

不同实现具有共同的服务模型，但其底层执行方式可以不同。

## **25.4.3 从 TA Manager 到 PTA Handler 的真实调用关系**

在 4.11.0 的实现中，公共 TA Manager 会先建立 Session，再根据目标的 Context 类型通过 `ts_ops` 执行相应入口。

例如 PTA Invoke 路径中的核心步骤可以整理为：

```
tee_ta_invoke_command()
    |
    v
ts_ctx->ops->enter_invoke_cmd()
    |
    v
pseudo_ta_enter_invoke_cmd()
    |
    +-- ts_push_current_session()
    |
    +-- copy_in_param()
    |
    +-- PTA invoke_command_entry_point()
    |
    +-- update_out_param()
    |
    +-- unmap_mapped_param()
    |
    +-- ts_pop_current_session()
```

这条路径中的 `pseudo_ta_enter_invoke_cmd()`、参数映射和 Session 栈操作都能在 `core/kernel/pseudo_ta.c` 中对应到实际源码。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



注意两个关键点。

**第一，PTA 并不是绕开了 TA Manager。**

它仍然借用 Session、Command 和 Context 的管理体系。

**第二，PTA 的参数管理非常重要。**

尤其是 Memory Reference，不仅关系到 Buffer 能否正确访问，更关系到：

- 是否属于 Non-Secure Memory。
- 是否有权访问 Secure Data Path Memory。
- 映射是否在整个调用期间有效。
- 在返回或失败时是否被正确解除映射。
- 调用者是否可能并发修改 Buffer。

由于 PTA 直接运行在 Kernel Privilege，这些边界检查尤为关键。

## **25.4.4 PTA 与 User TA 的异常隔离差异**

设想两个服务都有如下错误：

```
memcpy(dst, src, untrusted_size);
```

其中 `untrusted_size` 未经正确验证。

在 User TA 中，越界写可能破坏该 TA 的用户态内存，甚至让攻击者控制 TA。

但是要进一步控制 Kernel，攻击者一般还需要跨越用户态与内核态之间的隔离边界。

在 PTA 中，同样的缺陷可能直接写入 Kernel 可访问的内存空间。

因此：

| 错误                    | User TA 影响      | PTA 影响                |
| --------------------- | --------------- | --------------------- |
| 普通用户态 Buffer Overflow | TA 内存损坏，可能进一步利用 | 可能直接破坏 Core 内存        |
| Use-After-Free        | TA 对象状态损坏       | 可能破坏 Kernel Heap      |
| Invalid Pointer       | 通常触发 TA Fault   | 可能导致 Core Abort 或内存破坏 |
| Deadlock              | 影响相关 TA/Session | 可能影响多个内核服务            |
| Unauthorized MMIO     | 通常受权限阻止         | PTA 若具备映射能力，可能操作设备    |

这些是风险分析，不是所有 Fault 的固定处理结果；具体影响取决于指针地址、映射权限、异常处理和调用上下文。

## **25.4.5 PTA 是否应该只实现硬件 Driver？**

不应该这样理解。

PTA 的适用范围比 Driver 要广，例如：

- 安全系统管理接口。
- 内核统计服务。
- 特权密钥服务接口。
- 平台安全资源控制。
- Trusted Application 需要访问的内核级能力。

但有一个重要原则：

**PTA 应尽可能实现窄接口的特权操作，而不是承载大量可以放在用户态的业务逻辑。**

假设我们需要一个安全证书服务。

不推荐：

```
PTA
  |
  +-- Certificate Parser
  +-- ASN.1 Parser
  +-- Network Protocol Logic
  +-- Key Storage
  +-- Crypto Operations
  +-- Hardware Driver
```

更合理的候选架构：

```
Certificate User TA
       |
       +-- Parsing / Policy
       +-- Certificate Validation
       +-- Session Authorization
       |
       v
    Key PTA
       |
       +-- Privileged Key Access
       +-- Narrow Key Operations
       |
       v
    Hardware Key Engine
```

这样可以尽可能把复杂度高、输入不可信且容易产生内存漏洞的逻辑放在 User TA 中。

PTA 保留真正需要 Kernel Privilege 的最小部分。

这就是 **Least Privilege + TCB Minimization** 的实际应用。

# **25.5 Secure Partition：为什么已经有 User TA，还需要另一套安全应用模型？**

这是本章第二个需要深入理解的架构问题。

User TA 已经可以运行在非特权安全环境，并且拥有内存隔离。

那么为什么 Arm FF-A 体系还需要 Secure Partition（SP）？

原因在于：

**User TA 解决的是 TEE OS 内部的可信应用执行问题；Secure Partition 则进一步面向 Firmware 级别的安全组件隔离、资源分配和组件间通信。**

两者的抽象层次并不完全相同。

## **25.5.1 User TA 的核心抽象**

在传统 GP TEE 模型中：

```
Client
   |
   | OpenSession
   v
OP-TEE
   |
   | Locate / Load TA
   v
User TA
   |
   | InvokeCommand
   v
TA Service
```

OP-TEE Core 同时负责：

- TA 加载。
- TA Context 管理。
- TA Session 管理。
- TA Memory Management。
- TA Syscall。
- TA Error Handling。

应用程序主要围绕 GP TEE API 构建。

## **25.5.2 Secure Partition 的核心抽象**

FF-A 则试图建立一个更通用的 Firmware 安全组件通信模型：

```
Normal World / Other Endpoint
              |
              | FF-A Message
              v
         SPMC / SPMD
              |
              | Endpoint Routing
              v
       Secure Partition
              |
              +-- SP Private Memory
              +-- SP Execution Context
              +-- SP Messaging
              +-- Allocated Resources
```

Secure Partition 关注的是：

- Endpoint Identity。
- Secure Partition Manifest。
- 独立执行上下文。
- FF-A Message Routing。
- SP Memory Ownership。
- Secure-to-Secure Communication。
- Secure-to-Non-Secure Communication。
- SP 生命周期与资源管理。

在 OP-TEE 作为 S-EL1 SPMC 的架构中，SP 通常运行在 S-EL0。SPMC 负责装载、启动、管理和路由消息，SP 通过 FF-A Message 与其他 Endpoint 通信，而不是天然使用 GP Session 模型。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



## **25.5.3 SP 与 User TA 的生命周期不一样**

这是最值得重点掌握的区别。

**User TA 主要采用 On-Demand Activation。**

```
OpenSession
     |
     v
Find / Load TA
     |
     v
Create Context
     |
     v
Execute
     |
     v
CloseSession
     |
     v
Destroy or Keep Context
```

**Secure Partition 更接近 Firmware-managed Service。**

```
Firmware / SPMC Initialization
          |
          v
      Discover SP
          |
          v
       Load SP
          |
          v
       Initialize
          |
          v
      FF-A Runtime
          |
          +-- Receive Message
          +-- Process Request
          +-- Yield / Wait
          +-- Resume
```

上游 OP-TEE SPMC 实现中，SP 可以在 OP-TEE 初始化末期由 `sp_init_all()` 启动，之后通过 FF-A 消息机制参与运行；这不等价于 GP User TA 的“最后一个 Session 关闭就销毁 TA”的语义。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation



### **为什么这种区别很重要？**

考虑 Secure Firmware 中的两个服务：

**服务 A：用户发起的密码计算服务**

通常只有客户端调用时才需要执行。

采用 User TA 很合适。

**服务 B：安全电源状态管理服务**

它可能需要在系统启动阶段初始化，之后持续接收来自多个 Firmware Endpoint 的请求。

这类需求更接近长期存在的 Firmware Service，Secure Partition 可能更自然。

但“长期运行”本身不是必须使用 SP 的充分条件；如果服务只面向 GP TEE 客户端，采用 Keep-Alive User TA 或窄接口 PTA 仍可能更合适。

## **25.5.4 User TA 与 SP 哪个隔离更强？**

不能给出简单的统一排名。

User TA 的隔离通常依赖：

- Secure User/Kernel Privilege Separation。
- 独立 User Address Space。
- OP-TEE VM。
- TA Resource Ownership。
- Syscall Access Control。

SP 的隔离则依赖：

- SPMC 的隔离策略。
- SP 的执行特权级。
- SP Memory Ownership。
- FF-A Memory Transactions。
- SP Manifest。
- 对应平台的硬件隔离机制。

两种模型可以采用类似的底层 MMU 隔离能力，但拥有不同的服务接口和资源控制体系。

更重要的是：

**SP 是否真正拥有独立的安全边界，必须根据 SPMC 实现和硬件配置判断，不能仅凭 FF-A Endpoint ID 或 Manifest 的存在推断。**

对于你的 RISC-V 研究，这一点尤其重要：不能因为引入了某个 Domain 标识或消息路由机制，就认为相应的内存与设备隔离已经获得硬件保障。

# **25.6 TA Flags：它们实际上定义了什么运行时契约？**

我们现在深入到一个非常具体的源码层面。

OP-TEE 使用 `TA_FLAGS` 描述 TA 的部分运行行为。

核心定义在：

[lib/libutee/include/user_ta_header.h](https://github.com/OP-TEE/optee_os/blob/4.11.0/lib/libutee/include/user_ta_header.h?utm_source=chatgpt.com)

其中最值得先掌握的是三个 Flag：

```
TA_FLAG_SINGLE_INSTANCE
TA_FLAG_MULTI_SESSION
TA_FLAG_INSTANCE_KEEP_ALIVE
```

它们控制的是三个不同问题：

1. 同一个 UUID 是否共享一个 TA Instance？
2. 同一个 Instance 是否可以同时拥有多个 Session？
3. 没有 Session 时，该 Instance 是否继续保留？

## **25.6.1 Single Instance**

假设：

```
#define TA_FLAGS TA_FLAG_SINGLE_INSTANCE
```

那么针对同一个 UUID，OP-TEE 会尝试共享一个 TA Context。

这里的“一份实例”不是指所有 Client 使用同一个 Session。

正确关系是：

```
          TA Context
          UUID = X
             |
        +----+----+
        |         |
     Session A  Session B
```

是否允许 B 建立，还要看 `MULTI_SESSION`。

## **25.6.2 Multi Session**

如果一个 TA 同时设置：

```
TA_FLAG_SINGLE_INSTANCE |
TA_FLAG_MULTI_SESSION
```

意味着多个 Session 可以引用同一个 TA Instance。

但是这里非常容易产生一个错误结论：

> Multi Session 意味着多个 Session 可以在一个 User TA Instance 内任意并行执行。

这是不正确的。

必须区分：

- Session 可以同时存在。
- Session 的 Invoke 可以同时到达 OP-TEE。
- TA 的业务代码是否真正同时执行。

这是三个不同层次。

在当前传统 TA Manager 模型中，普通 User TA 的实例执行还受到 Busy/Locking 机制管理。

例如，4.11.0 的 `tee_ta_try_set_busy()` 对一般 TA 会使用 `tee_ta_mutex`、`busy` 状态和 Condition Variable，必要时等待实例可用。

只有特定的 `TA_FLAG_CONCURRENT` 情况才会绕开通常的 Busy 序列化路径；该标志在头文件中明确注明仅供 PTA 使用。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



因此：

\\[ \text{Multi-session}\neq\text{Parallel Execution} \\]

## **25.6.3 Keep Alive**

```
TA_FLAG_INSTANCE_KEEP_ALIVE
```

这个选项解决的是 Instance Lifetime，而不是 Session Lifetime。

不启用 Keep Alive 时，TA Context 可以在最后一个 Session 关闭后释放。

启用 Keep Alive 后，符合条件的 TA Instance 可以保留，即使当前没有活动 Session。

这对某些服务有价值，例如：

- 避免重复装载较大的 TA。
- 保留无需立即销毁的运行状态。
- 减少部分初始化开销。

但是 Keep Alive 会产生安全上的额外要求。

如果 TA 保存了敏感状态：

```
static uint8_t session_secret[32];
```

那么 Session Close 之后，这块内存是否还会继续存在？

如果另一个 Client 打开同一 TA，它是否可能间接观察到旧状态？

这是一个典型的跨 Session Information Leakage 问题。

因此，**Keep Alive 改变的是资源和状态的生命周期，不只是性能。**

## **25.6.4 组合语义**

| Single Instance | Multi Session | Keep Alive | 主要语义                     |
| --------------- | ------------- | ---------- | ------------------------ |
| 0               | 0             | 0          | 按 Session 创建独立实例         |
| 0               | 1             | 0          | Multi Session 标志没有实际共享意义 |
| 1               | 0             | 0          | 单实例，同时最多一个打开的 Session    |
| 1               | 1             | 0          | 单实例，多 Session，实例执行受同步约束  |
| 1               | 1             | 1          | 多 Session 共享实例，最后关闭后仍保留  |
| 1               | 0             | 1          | 单实例、单 Session，实例可长期保留    |

这是理解组合行为的模型表；其他扩展 Flag 可能进一步影响特定配置下的行为。

## **25.6.5 PTA 的特殊 Flag**

4.11.0 中：

```
#define PTA_MANDATORY_FLAGS \
    (TA_FLAG_SINGLE_INSTANCE | \
     TA_FLAG_MULTI_SESSION | \
     TA_FLAG_INSTANCE_KEEP_ALIVE)
```

因此 PTA 通常具有长期存在、可由多个 Session 访问的服务语义。

另外，PTA 还可以通过：

```
TA_FLAG_CONCURRENT
```

允许不同请求在同一 PTA 中并发执行。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这意味着 PTA 的设计者需要额外承担：

- 全局变量并发保护。
- Session-local Context 隔离。
- Driver Resource Locking。
- Refcount 和 Lifetime 管理。
- 中断与 RPC 的相互作用。

假设一个 PTA 原本没有设置 `TA_FLAG_CONCURRENT`，后来为了提高吞吐量加上这个 Flag。

这并不是一个简单的性能优化。

它实际上改变了 PTA 的核心执行不变量：

**从“实例执行被 TA Manager 序列化”变为“PTA 实现必须承担自己的共享状态同步责任”。**

这种修改应该按架构级并发变更进行审查。

# **25.7 UUID、Session 与 Client Identity：信任身份如何传播？**

这部分与 PTA 的安全设计有直接关系。

先看一个常见错误：

```
if (uuid == TRUSTED_CLIENT_UUID)
    allow_sensitive_operation();
```

这样写是否一定安全？

不一定。

因为需要区分三个概念：

- **Target UUID**：我要访问哪个服务。
- **Client Identity**：是谁发起了这个请求。
- **Session Handle**：一个已建立的通信关系及其状态。

它们的作用完全不同。

## **25.7.1 Target UUID 不是访问令牌**

UUID 的主要作用是标识目标服务。

```
OpenSession(Target UUID)
```

Core 根据它寻找对应的 TA 或服务实现。

但知道某个 UUID，并不意味着调用者获得相应权限。

UUID 不能被当作密码或 Capability Secret。

## **25.7.2 Client Identity 需要明确其信任来源**

对于 User TA → User TA / PTA 的调用，OP-TEE 可以基于安全执行上下文识别调用方 TA。

例如：

```
User TA-A
    |
    | OpenSession(B)
    v
OP-TEE Core
    |
    | Derive Caller Identity
    v
TA-B / PTA-B
```

内核能够从当前安全 Session/TA Context 识别调用者，而不是完全依赖用户提交的一段任意字符串。

但是对于 Normal World Client，身份可信度就复杂得多。

```
Linux Application
       |
       | TEEC_OpenSession
       v
Linux TEE Driver
       |
       v
OP-TEE
```

需要认真分析 Linux TEE Driver、Client Login Method 以及 OP-TEE 如何约束和解释这些身份信息。

特别是：

**TEE 中看到的某个 Normal World Identity，不一定构成对恶意或已被攻破的 Linux Kernel 的强身份认证。**

如果设计目标是阻止恶意 Normal World Kernel 伪造一个普通 Linux 应用身份，就必须增加更强的认证或授权机制。

## **25.7.3 Session 绑定关系的保护**

4.11.0 的 `tee_ta_manager.c` 有 `check_client()` 逻辑。

它检查调用者是否与已有 Session 的预期身份相匹配，并且明确阻止某些 Normal World 请求冒用 Trusted Application 创建的 Session。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这意味着 Session 不只是一个整数。

它代表了一种关系：

\\[ \text{Session}= (\text{Client Identity},\text{Target Context},\text{Session State}) \\]

再加上内核维护的 Handle 命名空间、引用与生命周期管理，构成真正的 Session 对象。

这里的安全目标是：

- 不让不相关的请求随意接管 Session。
- 不让 Session 引用已经销毁的 TA Context。
- 不让对象在正在执行时被错误释放。
- 不让异常退出留下可被重用的无效引用。

## **25.7.4 Session Identity 和 TA 的私有密钥身份不是同一回事**

假设 TA-A 打开一个安全存储对象。

OP-TEE 的存储隔离通常依赖 TA 身份与 Storage Namespace。

但 TA-A 创建 Session 访问 PTA-B 时，PTA-B 需要判断的是当前调用者是否被授权使用某个能力。

这两个身份使用场景不同：

```
TA Identity
   |
   +-- Storage Namespace
   |
   +-- TA Signing / Loading Policy
   |
   +-- Calling Client Identity
   |
   +-- Service Authorization
```

不能因为它们都涉及 UUID，就把它们混成一种统一认证机制。

一个安全的 PTA 应明确区分：

- 调用方是谁。
- 调用方是否被允许调用该 Command。
- 当前 Session 被授权访问哪些对象。
- 是否允许传入某个 Secure Memory Buffer。
- 是否允许代表其他主体执行敏感操作。

这正是预防 **Confused Deputy** 问题的关键。

# **25.8 从源码把 TA 类型真正串起来**

我们现在从抽象回到 4.11.0 的真实实现。

## **25.8.1 TA Manager 的 Context Abstraction**

首先看：

[core/include/kernel/tee_ta_manager.h](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/include/kernel/tee_ta_manager.h?utm_source=chatgpt.com)

该文件中的核心结构之一是：

```
/* 简化展示 */
struct tee_ta_ctx {
    uint32_t flags;
    struct ts_ctx ts_ctx;

    uint32_t panicked;
    uint32_t panic_code;
    uint32_t ref_count;

    bool busy;
    bool is_initializing;
    bool is_releasing;

    struct condvar busy_cv;
};
```

这里非常值得注意：

**它并不是专门针对 User TA 的 ELF Context。**

它提供的是更通用的 TA Execution Context 管理基础。

真正的执行差异通过 `ts_ctx.ops` 等接口进行分派。

例如：

```
                 ts_ctx
                   |
            +------+------+
            |             |
        User TA         Pseudo TA
            |             |
      user_ta_ops    pseudo_ta_ops
            |             |
      User Mode      Kernel Callback
```

源码中 User TA 的 Ops 包含对应的 Entry、Release State 和 Destroy 等操作；PTA 则具有自己的 `pseudo_ta_ops`。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



这是一种很典型的 C 语言 OS 多态设计：

```
ctx->ops->enter_invoke_cmd(...);
```

上层的 TA Manager 不需要在所有调用位置都显式判断底层是哪一种 TA。

它只需要执行统一的 Runtime Contract。

## **25.8.2 OpenSession 时如何寻找不同类型的目标**

4.11.0 的 `tee_ta_init_session()` 中，可以观察到以下核心顺序：

```
tee_ta_init_session()
    |
    v
Look for existing TA Context
    |
    +-- Found?
    |      |
    |      +-- Reuse / Validate
    |
    v
Look for Secure Partition / STMM
    |
    v
Look for Pseudo TA
    |
    v
Look for User TA
```

在源码中，对应的关键调用包括：

```
tee_ta_init_session_with_context(...)
stmm_init_session(...)
tee_ta_init_pseudo_ta_session(...)
tee_ta_init_user_ta_session(...)
```

这个顺序已经在 4.11.0 的 `core/kernel/tee_ta_manager.c` 中得到确认。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这里有三个值得注意的细节。

**第一，已有 Context 优先复用。**

这说明 UUID 查找并不意味着每次都必须重新加载 TA Binary。

**第二，目标类型存在查找优先级。**

如果一个 UUID 同时出现在不同来源，不能假定它们被随机选取。

**第三，正常的“未找到”与真实初始化错误不是同一个结果。**

源码只有在特定的 `TEE_ERROR_ITEM_NOT_FOUND` 条件下才继续尝试下一类来源。其他错误可以终止查找。

这是一个重要的安全约束：

**不能因为较高优先级的可信来源发生验证或初始化失败，就无条件降级到较低优先级来源。**

否则可能产生 Downgrade 或 Shadowing 攻击。

此外，这条查找链中的 STMM 分支属于具体配置与兼容实现，不能将它等同于通用 FF-A SP Endpoint 查找流程。

## **25.8.3 User TA Context 的额外资源**

真正的 User TA Context 还需要维护更多状态。

在 `user_ta.c` 的初始化代码中，可以看到与以下资源相关的初始化：

```
User TA Context
    |
    +-- Open Sessions
    +-- Crypto States
    +-- Object Handles
    +-- Storage Enumerators
    +-- Busy Condition Variable
    +-- User Virtual Memory Context
    +-- Syscall Handling
```

例如，初始化路径会建立 `open_sessions`、`cryp_states`、`objects`、`storage_enums`，随后初始化 VM Context，并将实例加入相应的 Context 管理结构。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这说明 User TA Context 不只是一个“保存 PC/SP 的 CPU Context”。

它实际代表了整个 TA 实例拥有的内核管理资源集合。

### **一个需要形成条件反射的设计问题**

当一个 User TA Panic 时，哪些资源必须释放？

答案不是仅仅释放 TA 的 Stack 和 Heap。

还需要分析：

- 它打开的其他 TA Session。
- Crypto Operation Context。
- Persistent Object Handles。
- Storage Enumeration。
- VM Mapping。
- Shared Memory Reference。
- 其他可能由 Session 或 TA Context 持有的资源。

这也解释了为什么不同 TA 类型的 Cleanup 逻辑不能简单复用一份完全相同的 `free()` 路径。

# **25.9 如何决定使用 User TA、PTA 还是 Secure Partition？**

我们现在把整章知识整合成工程决策方法。

我建议首先判断：

**某个服务是否真的需要直接拥有 Kernel Privilege？**

如果答案是否定的，那么就不应该因为 PTA 编写方便而自动选择 PTA。

## **25.9.1 服务类型选择决策图**

**新安全服务需求**

是否需要独立的 Firmware Endpoint / FF-A 服务生命周期？

是 ↓

**考虑 Secure Partition**

验证 SPMC、Manifest、内存隔离和通信需求

否 ↓

**考虑 GP TA 服务模型**

继续判断是否必须访问内核特权资源

**真正需要内核特权操作吗？**

若需要，优先将特权部分压缩成最小接口

**User TA**

业务逻辑、解析、策略、会话、标准 TEE API

**Minimal PTA + User TA**

窄接口特权能力 + 隔离的复杂业务逻辑

架构决策启发图。最终选择还必须考虑现有平台实际支持、性能、故障隔离及部署成本。

## **25.9.2 具体比较**

| 设计维度                     | User TA              | PTA                     | Secure Partition      |
| ------------------------ | -------------------- | ----------------------- | --------------------- |
| 典型权限                     | Secure User Mode     | Secure Kernel Privilege | 由 SP 运行环境决定           |
| 独立地址空间                   | 是                    | 不具备独立 User TA 地址空间      | 依赖 SPMC 隔离            |
| 主要 API                   | GP Internal Core API | OP-TEE Kernel API       | FF-A / SP Runtime API |
| 加载模型                     | 按需及配置相关              | Core 静态编译               | SPMC 管理               |
| 独立更新                     | 通常较容易                | 通常需要更新 Core             | 取决于 SP 交付流程           |
| 普通内存错误隔离                 | 较强                   | 较弱                      | 依赖 SP 隔离              |
| 直接访问 Kernel Internal API | 否                    | 可以                      | 通常不可以                 |
| 适合业务逻辑                   | 高                    | 不推荐大量承载                 | 视服务架构而定               |
| 适合窄特权操作                  | 通过 Syscall/PTA       | 高                       | 取决于权限配置               |

## **25.9.3 真实设计案例：Secure Key Service**

假设一个 SoC 中有 Hardware Key Manager。

要求：

- 应用可以请求签名。
- Private Key 不允许被导出。
- Key Material 由硬件保护。
- Linux 无法直接访问 Key Manager。
- 支持多个 Client。
- 支持未来增加证书管理和策略判断。

### **方案 A：所有逻辑放进 PTA**

```
Linux CA
   |
   v
Key PTA
   |
   +-- Certificate Parser
   +-- Authorization
   +-- Key Manager
   +-- Hardware Driver
```

优点是实现路径短、减少部分跨权限调用。

缺点是高复杂度逻辑直接进入 Kernel TCB。

如果证书解析器中发生越界写，可能直接威胁 Kernel。

### **方案 B：User TA + Minimal Key PTA**

```
Linux CA
   |
   v
Key Service User TA
   |
   +-- Certificate Parsing
   +-- Authorization Policy
   +-- Session Management
   |
   v
Minimal Key PTA
   |
   +-- Validate Capability / Caller
   +-- Execute Restricted Key Operation
   |
   v
Hardware Key Manager
```

这个方案将业务解析与特权硬件操作分离。

通常是更有利于内核最小权限原则的起点。

但还有一个非常关键的问题：

**Minimal Key PTA 是否仅因为请求来自 Key Service User TA 就允许访问所有密钥？**

如果是，那么这个 User TA 本身就成为强权限服务。

一旦它被攻破，攻击者可能通过合法 PTA 接口滥用硬件密钥。

因此我们还需要设计：

- Per-Key Authorization。
- Key Usage Policy。
- Key Handle 与 Session 绑定。
- 防止跨 Client 权限混淆。
- Rate Limiting。
- Audit / Error Reporting。
- Session Close 时的 Handle Cleanup。

这说明：**将代码从 PTA 移到 User TA 可以缩小内核攻击面，但并不自动构建完整的安全策略。**

# **25.10 修改影响分析：改变 TA 类型会影响什么？**

假设你准备把已有 PTA 改造成 User TA。

从普通功能开发角度看，你可能只需要重新封装几个函数。

但从 OP-TEE Core 维护角度看，这属于一次跨安全边界的架构调整。

## **25.10.1 Impact Matrix**

| 子系统            | 需要检查的问题                                |
| -------------- | -------------------------------------- |
| Build System   | 从 Core 静态对象变为独立 TA Binary 后，如何构建和签名？   |
| Boot           | 服务是否仍能在原初始化阶段使用？                       |
| Loader         | 新增了哪些 TA 加载与验证依赖？                      |
| MMU / VM       | TA 的内存是否能够访问原本的 Buffer？                |
| Syscall        | 以前直接调用的 Kernel API 是否有用户态替代接口？         |
| Session        | 原有生命周期是否变化？                            |
| Identity       | PTA 如何认证新的 User TA 调用方？                |
| Storage        | 持久化对象命名空间是否改变？                         |
| Crypto         | Key Handle 与 Operation Context 是否需要迁移？ |
| Driver         | 直接 MMIO 是否需要改为受控 PTA 接口？               |
| Concurrency    | 原来依赖 Kernel Lock 的代码如何同步？              |
| Error Handling | User TA Panic 后如何恢复硬件状态？               |
| Deployment     | 新版本 TA 与旧版 Core 是否兼容？                  |
| Testing        | 是否增加了跨权限、异常和并发路径？                      |

我尤其建议关注四个容易被忽略的问题。

### **问题一：Boot-time Dependency**

原来的 PTA 可以在 Core 已满足其初始化依赖后被调用。

变成 User TA 后，是否还需要：

- Loader 初始化？
- User VM 初始化？
- Crypto Verification？
- Normal World `tee-supplicant`？
- 特定的存储 Backend？

如果服务在 Normal World 尚未启动时就必须可用，REE FS TA 可能不是合适选择。

此时可以考虑 Early TA，但还需要验证具体初始化顺序。

### **问题二：Identity 与 Storage Namespace**

原来 PTA 可能使用 Core 内部 Key Manager。

变成 User TA 后，如果要访问 TA 私有安全存储：

- 其 Storage Namespace 是否变化？
- 原有密钥对象如何迁移？
- 是否会因为 UUID 和密钥派生策略的变化导致旧数据不可访问？

不能把数据兼容性视为简单的 Binary Migration。

### **问题三：Buffer 与 Memory Ownership**

原来的 PTA 可以直接访问 Kernel Buffer。

变成 User TA 后，可能需要：

```
Kernel Buffer
     |
     v
Validated Copy / Shared Mapping
     |
     v
User TA Buffer
```

这增加了新的 Memory Lifetime 和 Access Permission 问题。

不能把一个内核指针直接作为 User TA Pointer 传递。

### **问题四：Fault Containment**

假设原来 PTA 的某个操作会：

```
Configure Hardware
       |
       v
Start DMA
       |
       v
Wait Completion
       |
       v
Release Resources
```

改成 User TA + PTA 后，如果 User TA 在 DMA 启动后 Panic，谁负责清理正在运行的设备？

必须明确资源所有权。

User TA 可以拥有逻辑上的 Request，但 Device Context 和 DMA 的实际清理能力可能需要由 PTA/Driver 保持。

# **25.11 本章源码实验：从零跟踪 User TA 和 PTA 的区别**

建议在你已有的 OP-TEE QEMU 开发环境中完成。

实验分为四个部分。

## **Experiment A：分析现有 PTA**

使用源码：

```
core/pta/stats.c
core/include/kernel/pseudo_ta.h
core/kernel/pseudo_ta.c
core/kernel/tee_ta_manager.c
```

先进行静态分析：

```
git checkout 4.11.0

rg -n 'pseudo_ta_register' core/pta
rg -n 'pseudo_ta_enter_invoke_cmd' core/kernel
rg -n 'tee_ta_init_pseudo_ta_session' core
rg -n 'PTA_DEFAULT_FLAGS' core
```

目标是验证：

- PTA 如何注册。
- UUID 如何被查找。
- PTA 如何连接到 TA Manager。
- Session Context 如何传给 PTA。
- PTA Callback 在哪里执行。

实验中可以对一个测试专用 PTA 加入日志，记录当前 Thread ID 和调用计数。

不要通过输出任意内核指针或敏感参数内容来进行调试。

## **Experiment B：分析 User TA**

选择 `optee_test` 中的一个简单 User TA。

检查：

```
rg -n 'TA_CreateEntryPoint|TA_OpenSessionEntryPoint' .
rg -n 'TA_InvokeCommandEntryPoint' .
rg -n 'TA_FLAGS|TA_STACK_SIZE|TA_DATA_SIZE' .
```

然后追踪：

```
TEEC_OpenSession
    |
    v
tee_ta_open_session
    |
    v
tee_ta_init_user_ta_session
    |
    v
tee_ta_complete_user_ta_session
    |
    v
ldelf
    |
    v
TA_CreateEntryPoint
    |
    v
TA_OpenSessionEntryPoint
```

记录：

- 是否创建新的 TA Context。
- 是否建立 User VM。
- 当前 Session 数量。
- 是否触发 TA Loader。
- 最后一个 Session Close 后 TA 是否释放。

## **Experiment C：修改 TA Flags**

使用同一个 User TA 分别测试：

```
/* Case A */
#define TA_FLAGS 0

/* Case B */
#define TA_FLAGS TA_FLAG_SINGLE_INSTANCE

/* Case C */
#define TA_FLAGS \
    (TA_FLAG_SINGLE_INSTANCE | TA_FLAG_MULTI_SESSION)

/* Case D */
#define TA_FLAGS \
    (TA_FLAG_SINGLE_INSTANCE | \
     TA_FLAG_MULTI_SESSION | \
     TA_FLAG_INSTANCE_KEEP_ALIVE)
```

构造两个 CA 并发调用。

建议采集：

| 测试项                      | 观察目标                   |
| ------------------------ | ---------------------- |
| 两个 Client 同时 OpenSession | 是否创建两个 Context         |
| 同一 UUID 的多个 Session      | 是否共享 TA 静态变量           |
| 两个 Session 同时 Invoke     | 是否被序列化                 |
| 关闭最后一个 Session           | Context 是否销毁           |
| 再次打开 Session             | 是否保留之前的状态              |
| TA 在 Invoke 中 Panic      | Session 与 Context 如何恢复 |

这里最重要的是通过实际状态证明行为，不要只依据日志出现的先后顺序推断并发模型。

## **Experiment D：PTA 的安全边界评估**

设计一个测试专用 PTA，要求接收：

```
CMD_READ_PUBLIC_STATUS
CMD_RESET_SESSION_STATE
CMD_GET_INTERNAL_STATS
```

分别设计授权策略。

例如：

- `READ_PUBLIC_STATUS`：允许普通 Client。
- `RESET_SESSION_STATE`：只允许符合策略的调用者。
- `GET_INTERNAL_STATS`：限制为特定的可信调用方。

然后测试：

- Normal World Client 是否能够调用敏感 Command？
- 不同 User TA 是否具有相同权限？
- 是否能使用无效参数绕过检查？
- 是否能复用其他 Session 的状态？
- 是否存在 TOCTOU？
- 多个 CPU 同时调用是否安全？

这个实验的目的不是构造一个复杂 PTA，而是理解 **Privilege Boundary 不是由 PTA 自动建立的，必须由 Kernel Interface 和 Service Policy 共同实现。**

# **25.12 Staff Engineer Assessment — 10 道深度面试题**

以下问题不以背诵定义为考核重点。

每一道都要求分析具体情景，提出设计方案，识别安全不变量，并说明如何验证推论。

我将参考分析放在可展开的区域中，建议先独立思考再查看。

Q1 · 安全隔离是否真的因 PTA → User TA 而增强？

一个证书解析 PTA 存在 Buffer Overflow。团队计划把它迁移成 User TA，认为这样就彻底解决了安全问题。你是否批准这一方案？还需要什么条件？

查看参考分析

Q2 · UUID 相同，能否替换安全服务的真实实现？

同一个 UUID 同时存在于编译进 Core 的 PTA 和 Normal World 的 signed REE FS TA。攻击者能否只通过替换文件，使请求进入 REE FS TA？如果 PTA 初始化失败又会怎样？

查看参考分析

Q3 · Early TA 为什么不一定更安全？

产品安全评审认为 REE FS TA 不够安全，因此要求所有 TA 都改成 Early TA。请评审这种方案。

查看参考分析

Q4 · Multi Session 是否意味着 Thread Safe？

某 Single Instance TA 开启 Multi Session。两个 CA 同时执行 ModifyCounter()，你是否需要在 TA 业务代码里加 Mutex？

查看参考分析

Q5 · 一份 Global Key 能否被多个 Client 安全共享？

你设计的 Single Instance Key Service TA 会缓存一个已解密密钥以提高性能。多个 Normal World Client 可以打开 Session。如何避免跨租户泄露？

查看参考分析

Q6 · 可以把 OP-TEE Crypto PTA 直接变成 Secure Partition 吗？

团队为了模块化，准备将一个硬件 Crypto PTA 全量迁移为 FF-A Secure Partition。你最先审查哪些设计条件？

查看参考分析

Q7 · 共享 Buffer 的安全边界在哪里？

Linux CA 向 PTA 传入一个 Non-Secure Shared Buffer，PTA 先读取 Buffer 长度和授权字段，再对 Buffer 中的数据进行签名。攻击者可以在 PTA 执行期间修改这块内存。你如何设计？

查看参考分析

Q8 · TA Panic 后为什么业务恢复不一定正确？

一个 User TA 通过 Key PTA 启动 DMA 操作后发生 Panic。TA Manager 释放 User TA Context，下一次 Session 又能够正常打开。系统就一定恢复了吗？

查看参考分析

Q9 · TA 类型变化会破坏密钥和持久化数据兼容吗？

一个安全服务从 PTA 改为 User TA，保留原 UUID，旧设备上的数据突然不可读取。团队认为 UUID 没变就不应该发生这种情况。你如何排查？

查看参考分析

Q10 · 如何证明一种 TA 架构选择是正确的？

你负责设计未来十年使用的设备安全服务框架。必须兼顾可更新性、最小 TCB、多供应商组件、硬件隔离和高并发。要求提交 Staff Engineer 级架构评审材料，而不仅是一张系统框图。

查看参考分析

## **Staff Engineer 答题评价标准**

我建议不要以“是否答出了标准答案”作为主要判断依据，而是从四个维度评价：

| 维度        | 权重  | 评价重点                  |
| --------- | --- | --------------------- |
| 问题建模      | 25% | 能否明确威胁模型、设计边界和隐藏约束    |
| 架构推理      | 30% | 能否基于不变量和资源所有权进行设计     |
| Trade-off | 20% | 能否识别性能、复杂度、TCB、可维护性取舍 |
| 验证策略      | 25% | 能否提出可复现、可证伪的测试和验证方法   |

尤其是在 Staff 级别，我认为应该鼓励这样的答案：

> 在目前信息不足的情况下，我不会直接选择方案 A 或 B。我首先需要确认三个系统约束；如果这些条件成立，我选择 A，否则选择 B。然后通过某项实验验证关键假设。

这种回答往往比机械地背出一个设计原则更有价值。

# **25.13 本章总结：必须形成的五个核心认识**

**第一，Trusted 不等于 Privileged。**

User TA 是可信应用，但它仍然应该受到内核强制的权限和地址空间约束。PTA 则拥有内核权限。

**第二，Deployment Model 与 Execution Model 是正交的。**

Early TA、REE FS TA 和 Secure Storage TA 的主要差别在于交付与加载路径，它们都可以使用 User TA Runtime。

**第三，Session、Context 与 Endpoint 不能混为一谈。**

Session 是 GP 服务调用关系；TA Context 是应用执行实例；FF-A Endpoint 则属于另一种安全通信抽象。

**第四，Flag 是架构契约，不只是配置。**

Single Instance、Multi Session、Keep Alive 和 Concurrent 会影响状态共享、资源生命周期和并发安全不变量。

**第五，安全服务应遵循最小特权原则。**

除非确有必要，不应该把复杂业务逻辑编译进 PTA。对必须使用特权操作的业务，应优先研究 User TA + Minimal Privileged Service 的分层方案。

## **本章源码索引**

| 源文件                                                                                                                            | 阅读重点                        |
| ------------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| [tee_ta_manager.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/tee_ta_manager.c?utm_source=chatgpt.com)         | Session/Context 管理与 TA 类型选择 |
| [user_ta.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/user_ta.c?utm_source=chatgpt.com)                       | User TA Context 与 Runtime   |
| [pseudo_ta.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/pseudo_ta.c?utm_source=chatgpt.com)                   | PTA Invocation 与参数管理        |
| [pseudo_ta.h](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/include/kernel/pseudo_ta.h?utm_source=chatgpt.com)           | PTA 描述符、注册与 Flag            |
| [user_ta_header.h](https://github.com/OP-TEE/optee_os/blob/4.11.0/lib/libutee/include/user_ta_header.h?utm_source=chatgpt.com) | TA Flags 与 Header           |
| [early_ta.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/early_ta.c?utm_source=chatgpt.com)                     | Early TA 存储与加载接口            |
| [stats.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/pta/stats.c?utm_source=chatgpt.com)                              | 实际 PTA 注册示例                 |

### **与后续章节的联系**

本章建立了 TA 类型、权限边界及执行模型的基础。

接下来的三个章节将深入其实现机制：

- **Chapter 26：** TA Binary、Signing、Authentication 与 Loading Source。
- **Chapter 27：** `ldelf`、ELF Relocation、TA Address Space 与真正的 User Mode Entry。
- **Chapter 28：** TA Context Creation、Execution、Panic 与完整 Resource Cleanup。

Chapter 29 则会进一步从源码层面彻底拆解 Session、Single Instance、Concurrent Invocation 和 Lifetime。

本章最值得长期保留的一条架构原则是：

**真正的安全不是“代码是否位于 Secure World”，而是系统是否能明确限定每段代码的权限、资源所有权、可观察状态和故障影响范围，并对这些限制提供可验证的保证。**