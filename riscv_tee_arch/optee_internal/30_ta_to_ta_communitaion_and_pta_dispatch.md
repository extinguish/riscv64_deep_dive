# **Chapter 30 — TA-to-TA Communication、PTA Dispatch 与复杂调用链**

OP-TEE OS Internals & Architecture · Advanced / Staff Engineer Level

**源码基线：** OP-TEE OS 4.11.0\
**核心模块：** `tee_ta_manager.c`、`tee_svc.c`、`ts_manager.c`、`pseudo_ta.c`、`user_ta.c`

## **本章的核心目标**

这一章我们研究 OP-TEE 内部最容易被低估的一项能力：**一个 Trusted Application 如何安全地调用另一个 Trusted Application，以及 OP-TEE Core 如何在多级调用中维护正确的身份、执行上下文、资源所有权和安全边界。**

表面上看，TA-to-TA Communication 非常简单：

```
TEE_OpenTASession(...);
TEE_InvokeTACommand(...);
TEE_CloseTASession(...);
```

但如果从操作系统内部实现的角度看，它实际上涉及多个独立的问题：

1. 谁是当前正在执行的 TA？
2. 谁是当前调用的 Client？
3. 一次 TA-to-TA 调用会创建新的 Trusted Thread 吗？
4. TA-A 和 TA-B 的虚拟地址空间如何切换？
5. 如果调用对象是 PTA，是否仍然需要切换执行权限？
6. TA-A 传递给 TA-B 的 Buffer 到底属于谁？
7. TA-B 是否应该继承原始 CA 的身份和权限？
8. TA-A → TA-B → TA-A 的递归调用会发生什么？
9. TA-B Panic 后，TA-A 的 Session 和 Memory 如何恢复？
10. 如果 PTA 在服务 TA-A 时访问安全硬件，它应当信任谁？

这些问题分别涉及 Session Manager、Trusted Thread、Virtual Memory、Syscall、PTA Runtime、Identity 和 Kernel Concurrency。

所以本章并不是一章简单的通信 API 教程，而是一章讨论 **安全操作系统如何实现跨隔离域服务调用** 的课程。

## **30.1 先建立完整的系统模型**

我们从下面这条调用链开始：

Normal World — Client Application

TEEC_OpenSession / TEEC_InvokeCommand

Linux TEE Driver · SMC / FF-A

**OP-TEE Core**

Entry · Trusted Thread · TA Manager

**User TA-A — Service Orchestrator**

libutee · TEE_OpenTASession

Syscall · Session Manager

**User TA-B — Crypto / Key Service**

Independent TA Context & Address Space

Syscall · UUID Dispatch

**PTA — Privileged Kernel Service**

Core Address Space · Hardware / Secure Service

概念执行链：实际的 OpenSession、InvokeCommand 与 CloseSession 是不同操作；PTA 为 Kernel 内执行的服务，不是具有独立用户态地址空间的普通 TA。

这条路径揭示了本章最重要的几个事实。

**第一，Session 不等于 Trusted Thread。** 一个 Trusted Thread 可以在嵌套调用过程中执行多个 TA 的服务，但每个调用关系都有自己的 Session。

**第二，TA-to-TA 调用不意味着启动新的 CPU Thread。** 在通常的同步调用路径中，OP-TEE 在现有 Trusted Thread 上执行内核分发和上下文切换。

**第三，当前执行身份和调用者身份是两个不同概念。** TA-B 的当前执行上下文属于 TA-B，但 TA-B 所看到的直接 Client Identity 是 TA-A，而不是自动继承最初的 Linux CA 身份。

**第四，PTA 运行在内核特权上下文。** 因此 TA-B → PTA 并不是普通的两个用户进程相互调用。它是一个用户态安全服务进入更高权限内核服务的过程。

这些结论都能在 4.11.0 的 `syscall_open_ta_session()`、`tee_ta_manager.c` 和 `ts_manager.c` 中找到对应实现。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



### **30.1.1 五种必须区分的对象**

| 对象                         | 作用                   | 本章特别关注                       |
| -------------------------- | -------------------- | ---------------------------- |
| Trusted Thread             | 提供实际内核执行上下文          | 多级调用是否复用同一 Thread            |
| TA Context                 | 表示一个 TA 实例及其运行资源     | 是否共享实例、是否有独立 VA              |
| TA Session                 | 表示 Client 与目标 TA 的会话 | Session Handle、Identity、生命周期 |
| Current Session Stack      | 保存当前嵌套执行关系           | 如何找到当前 TA 和直接调用者             |
| Memory Object / VM Mapping | 描述数据和访问能力            | Buffer 跨隔离域传递的安全性            |

后面所有源码分析，都将围绕这五种对象展开。

## **30.2 TA-to-TA 调用的对象模型：Context、Session 与 Thread**

先解决一个容易混淆的问题：

**在 OP-TEE 中，TA Context、TA Session 和 Trusted Thread 之间究竟是什么关系？**

### **30.2.1 Context 表示服务实例，Session 表示服务关系**

考虑：

```
CA-1 ── Session S1 ──┐
                     │
                     v
                TA-A Context
                     │
                     ├── Session S2 ──> TA-B Context
                     │
                     └── Session S3 ──> PTA Context

CA-2 ── Session S4 ──┘
```

这里假设 TA-A 配置为允许多个 Client Session 共享同一个实例。

其中：

- S1、S4 是两个 Normal World Client 对 TA-A 建立的 Session。
- S2 是 TA-A 对 TA-B 建立的 Session。
- S3 是 TA-A 对 PTA 建立的 Session。
- TA-A 的 `open_sessions` 保存它作为 Client 主动打开的 Session。
- TA-A 自身对外提供的 S1、S4，并不属于 TA-A 的 `open_sessions` 列表，而是由其调用方维护。

这是一个很重要的所有权设计。

```
/* OP-TEE 4.11.0: core/include/kernel/tee_ta_manager.h */
/* 仅保留关键字段，省略其他成员 */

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

struct tee_ta_session {
    struct ts_session ts_sess;

    uint32_t id;
    TEE_Identity clnt_id;
    struct tee_ta_param *param;

    TEE_ErrorOrigin err_origin;
    uint32_t ref_count;
    short int lock_thread;
    bool unlink;
};
```

这些关键字段来自 4.11.0 的实际定义。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



注意：这里存在两种不同的 Reference Count。

| 引用计数                       | 管理对象       | 主要意义                      |
| -------------------------- | ---------- | ------------------------- |
| `tee_ta_ctx.ref_count`     | TA Context | 有多少 Session 正在引用 TA 实例    |
| `tee_ta_session.ref_count` | Session    | Session 是否仍被执行路径或其他内核操作引用 |

因此：

**Session 仍然存在，不一定意味着它对应的 TA 正在运行；TA Context 存在，也不一定意味着它当前有正在执行的 Trusted Thread。**

这三个对象处于不同的生命周期。

### **30.2.2 为什么&#x20;**`open_sessions`**&#x20;必须属于调用者？**

在 `syscall_open_ta_session()` 中，调用流程包含：

```
struct ts_session *sess = ts_get_current_session();
struct user_ta_ctx *utc = to_user_ta_ctx(sess->ctx);

/* 部分代码省略 */
res = tee_ta_open_session(
    &ret_o,
    &sess_id,
    &utc->open_sessions,
    uuid,
    clnt_id,
    cancel_req_to,
    param
);
```

关键不是 `tee_ta_open_session()`，而是：

```
&utc->open_sessions
```

它意味着：

**TA-A 打开的 Session Handle 由 TA-A 所属的 User TA Context 管理，而不是放进一个所有 TA 共享、可任意索引的全局 Session Handle 空间。**

当 TA-B 收到一个整数形式的 Session Handle 时，它也不能仅凭这个数字访问 TA-A 的 Session。

在 `syscall_invoke_ta_command()` 中，内核使用当前 TA 的 `utc->open_sessions` 查找目标 Session，同时重建调用者身份。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



这种设计提供两层保护：

1. **命名空间隔离：** 相同的数值 Handle 在不同 TA Context 中可能代表不同资源。
2. **身份绑定：** 找到 Session 后，内核仍然验证当前请求者与建立 Session 时的 Client Identity 是否匹配。

不过要注意，这不是一个通用、不可伪造的跨进程 Capability Token 设计。Handle 是局部索引，安全性还依赖内核的 Context 选择和访问检查。

### **30.2.3 一个隐蔽问题：Session Handle 能不能跨 TA 传递？**

假设 TA-A 打开了 TA-C：

```
TA-A:
    session_handle = 7

TA-A ---> TA-B:
    pass handle = 7
```

TA-B 如果直接拿这个 Handle 调用 `TEE_InvokeTACommand()`，会发生什么？

内核不会自动查找 TA-A 的 Session。

它会在 TA-B 所属 Context 的 `open_sessions` 中查找编号 7。

可能出现两种结果：

- TA-B 没有编号 7 的 Session：查找失败。
- TA-B 自己恰好有编号 7 的 Session：访问的是 TA-B 自己的那个 Session，而不是 TA-A 的。

这意味着，**跨 TA 传递原始 Session Handle 既不能实现 Session 转移，也不能构成可靠的授权委托。**

如果你需要跨 TA 的服务委托，必须专门设计协议和授权机制。

## **30.3 核心机制：Current Session Stack**

这是本章最重要的源码之一。

上游实现位于：

`core/kernel/ts_manager.c`

### **30.3.1 为什么需要 Session Stack？**

我们先考虑 CA 调用 TA-A。

进入 TA-A 时，OP-TEE 需要知道：

- 当前执行的是 TA-A。
- 当前 Session 是 S1。
- 当前 TA Context 是 A。
- 当前用户态地址空间是 VA-A。

现在 TA-A 调用 TA-B。

内核不能简单地把当前 Context 从 A 覆盖成 B，否则 TA-B 返回后，内核将不知道如何恢复 A 的调用环境。

因此需要保存嵌套调用关系。

同一个 Trusted Thread 的 Session Stack

执行 TA-A

S1: TA-A

A 调用 B

S2: TA-B

S1: TA-A

B 调用 PTA

S3: PTA

S2: TA-B

S1: TA-A

栈顶在上方。Session Stack 表示当前嵌套执行链，并不等同于保存了所有 TA 的 CPU 寄存器上下文。

4.11.0 中的核心接口为：

```
void ts_push_current_session(struct ts_session *s);
struct ts_session *ts_pop_current_session(void);

struct ts_session *ts_get_current_session(void);
struct ts_session *ts_get_calling_session(void);
```

其实现使用当前 Trusted Thread 的 `thread_specific_data`，内部维护 `sess_stack`。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



例如：

```
/* 摘取实际逻辑 */

void ts_push_current_session(struct ts_session *s)
{
    struct thread_specific_data *tsd = thread_get_tsd();

    /* 省略 ftrace 相关处理 */
    TAILQ_INSERT_HEAD(&tsd->sess_stack, s, link_tsd);
    update_current_ctx(tsd);
}
```

这里有两个非常重要的设计点。

**第一，Session Stack 属于当前 Trusted Thread。**

如果 CPU0 和 CPU1 分别在两个不同 Trusted Thread 中调用同一个 TA，它们有各自独立的 Session Stack。

**第二，Session Stack 的改变会触发当前 User Context 的更新。**

这通过 `update_current_ctx()` 实现，而不是单纯维护一个链表。

### **30.3.2&#x20;**`update_current_ctx()`**&#x20;的特殊设计**

看看 4.11.0 的逻辑：

```
static void update_current_ctx(struct thread_specific_data *tsd)
{
    struct ts_ctx *ctx = NULL;
    struct ts_session *s = TAILQ_FIRST(&tsd->sess_stack);

    if (s) {
        if (is_pseudo_ta_ctx(s->ctx))
            s = TAILQ_NEXT(s, link_tsd);

        if (s)
            ctx = s->ctx;
    }

    if (tsd->ctx != ctx)
        vm_set_ctx(ctx);

    /* 另外检查用户态 Mapping 的状态一致性 */
}
```

请注意这一句：

```
if (is_pseudo_ta_ctx(s->ctx))
    s = TAILQ_NEXT(s, link_tsd);
```

**当 Session Stack 顶部是 PTA 时，OP-TEE 不一定切换到某个属于 PTA 的独立用户态地址空间，而是选择其下方调用者的 Context。**

因为 PTA 本身运行在 Secure Kernel 中，不是普通 User TA。

所以，执行以下路径时：

```
TA-B User Mode
      |
      | Syscall
      v
OP-TEE Core
      |
      v
PTA Handler
```

PTA Handler 执行的是内核 C 代码，但它可以在经过正确检查的前提下，通过内核用户访问接口处理调用方 TA-B 的用户态数据。

这解释了为什么 PTA 源码中经常需要：

```
struct ts_session *s = ts_get_calling_session();
```

并且根据调用者 Context 执行 `copy_from_user()` 或 `vm_check_access_rights()`。

这个机制并不意味着 PTA 的安全权限自动降低到 User TA，也不意味着任意用户指针可以直接解引用。

PTA 仍是内核特权代码，必须正确处理用户态输入。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



### **30.3.3 一个必须掌握的区别**

| 概念                      | 代表什么                          |
| ----------------------- | ----------------------------- |
| Current Session         | 当前执行所处的目标 TA/PTA Session      |
| Calling Session         | 嵌套调用链中直接调用者的 Session          |
| Current User VM Context | 当前配置下激活的用户态映射所属 Context       |
| CPU Privilege           | 当前 CPU 实际执行代码的权限              |
| Session Client Identity | 建立 Session 时经过内核确定的 Client 身份 |

它们之间有关联，但绝不能混为一谈。

尤其是：

**当前激活 TA-B 的用户态映射，并不意味着内核正在执行 TA-B 的用户态代码。**

在 Syscall Handler、PTA Handler 等路径中，CPU 仍然执行特权内核代码。

## **30.4 TA-to-TA 身份模型：为什么不能继承原始 CA 身份？**

现在深入一个真正的安全问题。

假设：

```
Linux CA
   |
   v
TA-A
   |
   v
TA-B
   |
   v
PTA
```

四个实体的身份各不相同。

### **30.4.1 OP-TEE 到底传递什么身份？**

4.11.0 的 `syscall_open_ta_session()` 中包含：

```
clnt_id->login = TEE_LOGIN_TRUSTED_APP;

memcpy(
    &clnt_id->uuid,
    &sess->ctx->uuid,
    sizeof(TEE_UUID)
);
```

随后：

```
tee_ta_open_session(
    &ret_o,
    &sess_id,
    &utc->open_sessions,
    uuid,
    clnt_id,
    cancel_req_to,
    param
);
```

这表明，TA-A 调用 TA-B 时，内核构建的 Client Identity 是：

```
Login Method = TEE_LOGIN_TRUSTED_APP
Client UUID  = TA-A UUID
```

而不是：

```
Client UUID = Original Linux CA Identity
```

同理，TA-B 调用 PTA 时，PTA 接收到的直接 Client Identity 是 TA-B。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **30.4.2 为什么这是正确的设计？**

假设一个高权限 CA 打开 TA-A。

TA-A 又调用 TA-B。

如果 TA-B 自动继承原始 CA 的高权限身份，会导致一种潜在的安全风险：

**TA-A 可能借助上游 Client 的权限，执行它自身原本没有资格执行的操作。**

这就是典型的 Confused Deputy / 权限委托设计问题。

安全系统应该区分：

- **Caller Identity：** 谁直接调用了这个服务？
- **Original Requester：** 最初是谁发起请求？
- **Delegated Authority：** 原始请求者究竟允许中间服务代替它执行哪些操作？

OP-TEE 的直接 TA-to-TA 身份模型解决了第一项，但并不会自动实现第三项。

如果要让 TA-B 代表原始 CA 执行某种操作，TA-A 必须通过专门设计的授权协议传递可验证的 Delegation Credential，不能仅传递一个字符串或者声称自己代表某个 CA。

### **30.4.3 一个实际应用：Secure Key Service**

假设有：

```
CA-A -> Payment TA -> Key Service PTA

CA-B -> Debug TA   -> Key Service PTA
```

如果 Key Service PTA 只根据 Client 是否来自 Secure World 就授予密钥访问权限，那几乎等于没有有效的 TA 级授权。

正确的策略至少需要：

- 验证直接调用的 TA Identity。
- 根据命令类型进行授权。
- 区分能否创建、使用、导出或删除 Key。
- 将 Key Namespace 与可信身份绑定。
- 防止一类 TA 通过另一个 TA 间接获得额外权限。
- 必要时设计能表达原始请求者及其权限范围的 Delegation Token。

因此，**安全决策应该基于服务所认可的身份和能力，而不是简单依赖“调用来自 Secure World”。**

## **30.5 从源码完整追踪 TA-A → TA-B**

现在我们深入真实调用链。

假设 TA-A 已经在运行，想调用 TA-B 的 `CMD_SIGN_DATA`。

### **30.5.1 第一阶段：User TA-A 发起调用**

在 TA-A 中，典型代码如下：

```
TEE_TASessionHandle sess = TEE_HANDLE_NULL;
uint32_t origin = 0;

TEE_Result res = TEE_OpenTASession(
    &ta_b_uuid,
    TEE_TIMEOUT_INFINITE,
    TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
                    TEE_PARAM_TYPE_NONE,
                    TEE_PARAM_TYPE_NONE,
                    TEE_PARAM_TYPE_NONE),
    NULL,
    &sess,
    &origin
);

if (res != TEE_SUCCESS)
    return res;

/* 后续可通过 sess 调用 TA-B */

TEE_CloseTASession(sess);
```

这是 User TA 使用的 GP Internal Core API，不是 Normal World 的 `TEEC_OpenSession()`。

完整路径如下：

```
TA-A
  TEE_OpenTASession()
    |
    v
lib/libutee/tee_api.c
  map_tmp_param()
  _utee_open_ta_session()
    |
    v
Architecture Syscall Entry
    |
    v
core/tee/tee_svc.c
  syscall_open_ta_session()
    |
    +-- ts_get_current_session()
    +-- determine caller UUID
    +-- tee_svc_copy_param()
    |
    v
core/kernel/tee_ta_manager.c
  tee_ta_open_session()
    |
    +-- tee_ta_init_session()
    +-- check_params()
    +-- tee_ta_try_set_busy()
    |
    v
target_ctx->ops->enter_open_session()
    |
    v
TA-B
  TA_OpenSessionEntryPoint()
```

这是基于 4.11.0 代码整理的主要路径；实际进入目标 TA 之前可能还要执行目标 TA 镜像加载和初始化。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+3



### **30.5.2 第二阶段：Session Manager 查找目标 TA**

我们需要重点研究：

```
tee_ta_init_session()
```

这个函数决定目标 UUID 对应哪一种 Trusted Service。

4.11.0 的主要查找顺序为：

**目标 TA UUID**

1

Existing TA Context

已有的可复用 TA 实例

2

Secure Partition / STMM

启用相应功能且 UUID 匹配

3

Pseudo TA Registry

内核中已注册的 PTA

4

User TA Loader

创建或加载新的 User TA Context

按顺序查找，只有返回 ITEM_NOT_FOUND 才继续下一级。若返回其他错误，通常不会无条件降级到下一个来源。

对应的关键代码形态：

```
res = tee_ta_init_session_with_context(s, uuid);

if (res == TEE_ERROR_ITEM_NOT_FOUND)
    res = stmm_init_session(uuid, s);

if (res == TEE_ERROR_ITEM_NOT_FOUND)
    res = tee_ta_init_pseudo_ta_session(uuid, s);

if (res == TEE_ERROR_ITEM_NOT_FOUND)
    res = tee_ta_init_user_ta_session(uuid, s);
```

上面是为了说明查找顺序而简化的伪代码。实际实现还包括锁释放、完成初始化、返回错误以及 Context 清理。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



为什么这个顺序重要？

假设一个系统中既有某 UUID 的 PTA，也存在相同 UUID 的 User TA 文件。

按上述顺序，PTA 注册表会在加载新 User TA 之前被检查。

这意味着，**UUID 是服务发现的重要标识，但它不是一个能够消除所有来源冲突的完整命名系统。**

在设计 PTA ABI 时，必须管理 UUID，避免冲突；更不能通过部署同 UUID 的 User TA 来替换已注册的 PTA。

### **30.5.3 第三阶段：通过&#x20;**`ts_ops`**&#x20;执行目标服务**

OP-TEE 为不同 Trusted Service 提供一组通用操作：

```
struct ts_ops {
    TEE_Result (*enter_open_session)(struct ts_session *);
    TEE_Result (*enter_invoke_cmd)(struct ts_session *,
                                   uint32_t cmd);
    void (*enter_close_session)(struct ts_session *);

    /* 其余为销毁、诊断、系统调用等操作 */
};
```

它实际上是一个以 C 结构体函数指针实现的多态接口。

对于 User TA：

```
.enter_open_session = user_ta_enter_open_session,
.enter_invoke_cmd = user_ta_enter_invoke_cmd,
```

对于 PTA：

```
.enter_open_session = pseudo_ta_enter_open_session,
.enter_invoke_cmd = pseudo_ta_enter_invoke_cmd,
```

这些操作共享 Session Manager 的上层逻辑，但各自实现不同的执行环境。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



这里体现了一个值得借鉴的 OS 设计思想：

**将 Service Lifecycle 的通用机制，与 Service Execution Backend 分离。**

这样 TA Manager 不需要针对每个 TA 类型重新实现 Session Handle 分配、Busy 管理、引用计数和客户端身份检查。

但也产生一个安全要求：

所有 Backend 必须履行相同的生命周期和错误处理契约，否则某一 Backend 的缺陷可能破坏整个 TA Manager 的不变量。

### **30.5.4 第四阶段：进入 User TA-B**

如果目标是 User TA，最终会走向：

```
user_ta_enter()
```

核心执行路径是：

```
TA-B Context
     |
     v
vm_map_param()
     |
     v
ts_push_current_session(TA-B)
     |
     v
thread_enter_user_mode()
     |
     v
TA-B Entry Point
     |
     v
Return to OP-TEE Core
     |
     v
vm_clean_param()
     |
     v
ts_pop_current_session()
```

这里有几个必须理解的细节。

首先，`vm_map_param()` 将调用参数映射到目标 TA 的地址空间。

其次，`ts_push_current_session()` 更新当前执行链及 User Context。

接下来，`thread_enter_user_mode()` 进入目标 TA 的用户态执行环境。

最后，TA-B 返回后，内核清理参数映射并恢复上一层 Session Context。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



因此，一次 TA-A → TA-B 调用虽然发生在同一个 Trusted Thread 的同步执行链内，但它不是直接使用 TA-A 的用户态 PC 跳转到 TA-B。

中间必须经过 OP-TEE Core，并重新建立目标用户态执行环境。

### **30.5.5 第五阶段：返回 TA-A**

TA-B 返回后：

1. TA-B 的返回值和输出参数交给内核。
2. 内核从 Current Session Stack 弹出 TA-B Session。
3. 恢复 TA-A 对应的 User Context。
4. 将输出参数更新到 TA-A 可以访问的位置。
5. Syscall 返回 TA-A。
6. TA-A 继续执行。

`syscall_open_ta_session()` 在目标 Session 初始化结束后，还有一处值得注意的调用：

```
vm_set_ctx(&utc->ta_ctx.ts_ctx);
```

它显式确保回到发起调用的 User TA Context。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这里要建立一个强烈的认识：

**只要安全内核允许嵌套跨 TA 调用，任何被临时切换的地址空间、Session、映射和调用状态，都必须具备明确的恢复协议。**

## **30.6 PTA Dispatch：为什么 PTA 是一个特殊的安全边界？**

PTA 与 User TA 共享 Session 调用模型，但它们的安全属性完全不同。

### **30.6.1 PTA 是如何注册的？**

OP-TEE 使用：

```
pseudo_ta_register(...)
```

注册 PTA。

例如 4.11.0 的 `core/pta/system.c`：

```
pseudo_ta_register(
    .uuid = PTA_SYSTEM_UUID,
    .name = "system.pta",
    .flags = PTA_DEFAULT_FLAGS | TA_FLAG_CONCURRENT,
    .open_session_entry_point = open_session,
    .invoke_command_entry_point = invoke_command
);
```

注册信息会进入由 `pseudo_tas` 管理的编译期 Scattered Array。

在打开 Session 时：

```
tee_ta_init_pseudo_ta_session()
```

遍历注册项，匹配目标 UUID，随后创建相应的 PTA Context。

这不是运行时从磁盘动态加载一个 PTA 二进制文件，而是定位已经编译进 OP-TEE Core 的服务。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



### **30.6.2 PTA 与 User TA 的本质区别**

| 属性        | User TA             | PTA               |
| --------- | ------------------- | ----------------- |
| 运行位置      | User Mode           | Secure Kernel     |
| 独立用户态地址空间 | 有                   | 没有                |
| 执行入口      | User TA Runtime     | Kernel C Function |
| 服务发现      | TA Context / Loader | PTA Registry      |
| 处理参数      | User Mapping        | 内核处理参数与用户访问       |
| 安全风险      | 通常限于 TA 隔离边界        | 缺陷可能直接危及 Core     |
| 访问硬件能力    | 需经安全服务接口            | 可调用内核驱动接口         |
| 适合实现      | 复杂应用逻辑              | 必须拥有内核权限的服务       |

最重要的是：

**PTA 的 UUID 和 Session 接口只是一种服务调用机制，不构成硬件级 Privilege Isolation。**

如果 PTA 中发生越界写、Use-After-Free 或错误的用户指针解引用，其安全影响可能直接到达 OP-TEE Core。

因此，上游开发时需要非常谨慎地扩大 PTA 数量与接口。

### **30.6.3 PTA 如何识别调用者？**

`core/pta/system.c` 给了我们一个很好的真实案例。

其 OpenSession Handler 包含如下逻辑：

```
static TEE_Result open_session(
    uint32_t param_types,
    TEE_Param params[TEE_NUM_PARAMS],
    void **sess_ctx)
{
    struct ts_session *s = ts_get_calling_session();

    if (!s)
        return TEE_ERROR_ACCESS_DENIED;

    if (!is_user_ta_ctx(s->ctx))
        return TEE_ERROR_ACCESS_DENIED;

    return TEE_SUCCESS;
}
```

以上省略了未使用参数标记。

这段逻辑说明：

- PTA 并非天然允许所有调用者访问。
- 它可以要求直接调用者必须是 User TA。
- 它可以通过 Calling Session 获取实际调用上下文。
- 后续的不同 Command 还可以实施更细的权限验证。

`system.pta` 的 Invoke Handler 也会使用调用方的 `user_mode_ctx` 来执行与用户映射和内存访问有关的操作。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **30.6.4&#x20;**`user_ctx`**&#x20;与 PTA Session State**

在 PTA Runtime 中：

```
void **user_ctx = &s->user_ctx;
```

然后将其传递给：

```
open_session_entry_point(..., user_ctx);
```

这个字段名字虽然叫 `user_ctx`，但这里并不代表用户态 Address Space。

它是一个 **Session-specific Opaque Context**。

例如，一个 PTA 可能需要为每个 Client Session 维护：

```
struct key_service_session {
    uint32_t permissions;
    uint32_t active_key_handle;
    bool authenticated;
};
```

OpenSession 时创建；Invoke 时通过 Session Context 访问；CloseSession 时释放。

设计时应避免把所有 Client 的会话状态简单放在 PTA 的全局静态变量中。

否则会产生 Client State Leakage、权限串用和并发安全问题。

### **30.6.5&#x20;**`TA_FLAG_CONCURRENT`**&#x20;对 PTA 为什么尤其危险？**

我们已经看到 `system.pta` 注册时启用了：

```
TA_FLAG_CONCURRENT
```

在 4.11.0 的 TA Manager 中，带有这一标志的 Context 在 Busy 管理中会走并发允许路径。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这意味着：

**你不能再把 TA Manager 的串行化假定为 PTA 内部的线程安全保证。**

如果 PTA 使用一个全局 Crypto Context：

```
static struct crypto_context global_ctx;
```

并且两个 Trusted Thread 同时访问它，那么需要由 PTA 或底层 Driver 维护正确同步。

特别是包含以下操作时：

- 非原子的 Hardware Register Sequence。
- DMA Descriptor Ring。
- Global Key Slot Selection。
- Reset Controller。
- Power Management Reference。
- 一次性硬件命令状态机。

启用并发支持不是简单的性能优化，而是改变模块的同步契约。

## **30.7 Memory Reference：TA-A 的内存如何安全传递给 TA-B？**

这是本章另一个容易产生错误理解的地方。

假设 TA-A 有：

```
uint8_t secret[64];
```

TA-A 想将它交给 TA-B 处理。

很容易误以为：

```
TA-A VA
    |
    v
直接作为 TA-B VA 使用
```

这种理解是错误的。

### **30.7.1 两个 TA 不共享普通私有地址空间**

假设：

```
TA-A
    VA 0x100000 -> Physical Page PA-1

TA-B
    VA 0x100000 -> Physical Page PA-2
```

两个 TA 虽然可以使用相同数值的 VA，但它们属于不同的地址空间。

因此 TA-A 传递：

```
params[0].memref.buffer = secret;
```

并不意味着 TA-B 可以直接解引用 TA-A 的原始指针值。

内核必须通过安全的参数转换、Mapping 或 Copy 机制让目标 TA 获得合法可访问的数据。

### **30.7.2 普通 TA 私有内存默认不能直接暴露给其他 TA**

OP-TEE 4.11.0 的 `libutee/tee_api.c` 中，有一个非常重要的函数：

```
map_tmp_param()
```

其实现明确考虑了 TA Private Memory 不应该直接暴露给被调用 TA 的情况。

对需要传递的私有 Buffer，它会使用临时可共享内存并复制内容。调用结束时，再根据参数方向更新原 Buffer。

TA Private Buffer 的跨 TA 传递

**TA-A**

Private Buffer

Copy In

**Temporary Buffer**

Secure · Shareable

Mapped to B

**TA-B**

Parameter Mapping

Operate

对于 OUTPUT / INOUT，返回时按允许长度执行 Copy Back，随后清理临时映射。

关键行为可以概括为：

| Param Type      | 调用前             | 调用后                 |
| --------------- | --------------- | ------------------- |
| `VALUE_INPUT`   | 复制数值            | 无输出                 |
| `VALUE_OUTPUT`  | 提供输出位置          | 更新数值                |
| `MEMREF_INPUT`  | 私有内存需要时 Copy In | 不 Copy Back         |
| `MEMREF_OUTPUT` | 准备输出缓冲区         | Copy Back + 更新 Size |
| `MEMREF_INOUT`  | Copy In         | Copy Back + 更新 Size |

这些规则在 `map_tmp_param()` 和 `update_out_param()` 中可以直接验证。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



注意，并不是所有 Memref 都需要复制。

如果 TA-A 传递的是已经允许共享的内存，内核可以经由 MOBJ 与 VM Mapping 将它映射到目标 TA。

### **30.7.3&#x20;**`tee_svc_copy_param()`**：用户参数如何变成内核参数**

在 `core/tee/tee_svc.c` 中：

```
tee_svc_copy_param()
```

负责把 User TA 传递的参数转换成内核可处理的 `tee_ta_param`。

对于 Memref，转换过程中包含：

```
TA-A User VA
      |
      v
Verify Access Rights
      |
      v
Validate Memory Region
      |
      v
Resolve MOBJ + Offset
      |
      v
Kernel tee_ta_param
      |
      v
Target TA Mapping
```

如果 Buffer 属于不能直接对外暴露的 Private Memory，Kernel 会拒绝不符合约束的直接共享请求。

因此，整个设计是分层的：

- `libutee` 负责为普通 TA 调用准备合适的参数表示。
- Kernel 负责验证 User Pointer、Access Rights 和 Memory Object。
- TA Runtime 负责建立目标 TA 对参数的映射。
- 返回路径负责更新结果和撤销临时 Mapping。

不是简单地将一个用户态指针交给另一个 TA。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **30.7.4 PTA 的特殊性：它可以借用调用者的 Mapping**

在 `tee_svc_copy_param()` 中，4.11.0 有一条特殊路径：

```
if (called_sess && is_pseudo_ta_ctx(called_sess->ctx)) {
    /* pseudo TA borrows the mapping of the calling TA */
    return TEE_SUCCESS;
}
```

由于 PTA 在内核中运行，其处理参数的方式与普通 User TA 不同。

对于 PTA：

- 不需要建立独立的 PTA 用户态地址空间。
- PTA 可以借助当前 User TA 的 Mapping 访问经过验证的内存。
- 需要使用正确的 User Access Helper。
- 必须处理 User Pointer 可能无效、访问权限不足等情况。
- 不能把调用者的临时用户映射当作长期有效的内核指针。

`pseudo_ta.c` 中的 `copy_in_param()` 还会处理 MOBJ Mapping 引用，`unmap_mapped_param()` 则负责对应清理。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



这产生一个特别重要的安全不变量：

> PTA 不能因为自己运行在 Kernel Mode，就把从 User TA 取得的指针视为永久有效、完全可信的内核对象。

更深入一点，如果 PTA 准备发起 RPC、Sleeping Operation 或异步 DMA，那么还要重新审查 Buffer 是否在操作期间持续有效，是否具备正确的所有权和固定映射机制。

### **30.7.5 为什么 Output Buffer 比 Input Buffer 更难设计？**

Input Buffer 可以通过安全 Copy 形成 Snapshot。

但 Output Buffer 涉及三个更复杂的问题：

1. 谁拥有可写 Buffer？
2. 调用完成前，Buffer 是否允许被释放或重新映射？
3. 目标 TA 返回的 Output Size 是否超过原始 Capacity？

对于多级调用：

```
TA-A
  |
  +-- Input Buffer
  |
  v
TA-B
  |
  +-- Output Buffer
  |
  v
PTA
```

我们应当分清两种长度：

```
Allocated Capacity = 实际可写入容量
Returned Size      = 服务实际产生或要求的长度
```

**返回长度可以大于提供的容量，作为 Short Buffer 场景的信息；但实际写入不能越过容量边界。**

另外，如果原始 Buffer 是 Normal World Shared Memory，那么即使 TA-B 已经对它做过权限检查，也不意味着数据内容在整个调用期间保持不变。

这仍然需要面对 TOCTOU 问题。

## **30.8 嵌套调用、递归与 Deadlock**

现在进入最能体现 OS 内部理解深度的部分。

假设：

```
Trusted Thread T0

TA-A
   |
   v
TA-B
   |
   v
TA-A
```

这种调用是否合法？如果不合法，应该返回什么错误？

不能简单回答“OP-TEE 不允许递归调用”。

因为实际行为取决于：

- 目标是否是 Single Instance TA。
- 当前 TA Context 是否 Busy。
- 是否启用了 Concurrent Execution。
- 触发的是 OpenSession 还是 InvokeCommand。
- 是否达到最大递归深度。
- 使用什么版本和编译配置。

### **30.8.1 Busy State 和 Context Reentrancy**

`tee_ta_manager.c` 中：

```
tee_ta_try_set_busy()
```

用于管理目标 Context 的执行状态。

如果没有 `TA_FLAG_CONCURRENT`，通常不能让多个执行路径不受约束地同时进入同一个 Context。

因此：

```
TA-A enters
  ctx_A.busy = true

TA-A calls TA-B
  ctx_B.busy = true

TA-B calls TA-A
  ctx_A.busy already true
```

如果内核直接等待 A 释放 Busy：

```
TA-B waits for TA-A

But TA-A waits for TA-B to return
```

就形成了典型的循环等待。

### **30.8.2 4.11.0 如何处理部分死锁情况？**

在默认使用全局 Single Instance 锁的配置路径中，`tee_ta_try_set_busy()` 检测到当前执行链已经持有相关锁，且目标 Context 仍然 Busy 时，可以拒绝等待。

其核心逻辑是：

```
if (has_single_instance_lock()) {
    if (ctx->busy) {
        rc = false;
        /* release single-instance lock as needed */
    }
}
```

随后，在 OpenSession 路径：

```
if (tee_ta_try_set_busy(ctx)) {
    /* enter TA */
} else {
    res = TEE_ERROR_BUSY;
}
```

这体现的是：

**与其让系统进入无法解除的等待，不如明确拒绝当前调用。**&#x20;

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



但是需要注意两个细节。

首先，`tee_ta_invoke_command()` 走的是：

```
tee_ta_set_busy(ta_ctx);
```

其遇到无法获得 Busy 权限的处理并不等同于 OpenSession 的 `TEE_ERROR_BUSY` 返回路径。

其次，配置项 `CFG_CONCURRENT_SINGLE_INSTANCE_TA` 会改变 Single Instance Lock 相关机制。因此，不能把上述死锁检测理解为一个能够阻止所有跨 TA Deadlock 的通用检测器。

### **30.8.3 实际存在递归深度限制**

4.11.0 的 `user_ta.c` 中有：

```
static bool inc_recursion(void)
{
    struct thread_specific_data *tsd = thread_get_tsd();

    if (tsd->syscall_recursion >=
        CFG_CORE_MAX_SYSCALL_RECURSION)
        return false;

    tsd->syscall_recursion++;
    return true;
}
```

默认配置中：

```
CFG_CORE_MAX_SYSCALL_RECURSION ?= 4
```

这个限制主要针对 User TA Entry 的嵌套深度，用于防止无限层级的调用耗尽有限执行资源。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



这里要非常谨慎：

**最大递归层级限制不是一个死锁检测算法。**

它只能防止某些过深的嵌套执行，不能解决任意两个 Trusted Thread、多个 TA Context 或 RPC 服务之间形成的 Wait-for Cycle。

### **30.8.4 更复杂的跨线程死锁**

考虑：

```
Trusted Thread T0:
    TA-A owns Lock-A
    TA-A calls TA-B
    TA-B waits for Lock-B

Trusted Thread T1:
    TA-B owns Lock-B
    TA-B calls TA-A
    TA-A waits for Lock-A
```

这里存在两个不同层级的依赖：

- TA Manager 的 Context Busy / Session Lock。
- 应用层或 Driver 层的 Lock-A / Lock-B。

即使 TA Manager 正确管理 Context Busy，也不能保证应用层锁不存在循环依赖。

从设计角度，可以将其表示为 Wait-for Graph：

```
T0 -> Lock-B -> T1
T1 -> Lock-A -> T0
```

这个问题必须在架构层解决：

- 尽量避免循环 TA Dependency。
- 定义跨服务 Lock Ordering。
- 避免在持有长期锁时发起下游调用。
- 对可重入服务明确规定并发语义。
- 对 RPC 和硬件等待明确规定取消与恢复策略。

`TA_FLAG_CONCURRENT` 不能自动消除这些问题。它只是改变执行并发约束，可能将原本被串行执行掩盖的竞态暴露出来。

## **30.9 TA Panic、Session Cleanup 与 Error Propagation**

一个成熟的 OS 设计不能只考虑正常调用路径。

尤其在多层 TA 调用中，需要明确区分：

- Target TA 正常返回错误。
- 目标 TA 在进入之前发生错误。
- Target TA 发生 Panic。
- 下游服务无法响应。
- 调用者自身发生 Panic。
- Session Close 与其他调用并发发生。

它们代表不同的状态转换。

### **30.9.1 TA-B Panic 后会发生什么？**

考虑：

```
CA
 |
 v
TA-A
 |
 v
TA-B
 |
 +-- TEE_Panic()
```

如果 TA-B 发生 Panic，OP-TEE Core 必须保证：

1. 识别发生 Panic 的 TA Context。
2. 不再把这个 Context 视为正常可执行实例。
3. 将错误转换为适当的 `TEE_Result`。
4. 将执行控制返回上一层。
5. 处理 TA-B 内部资源的清理。
6. 避免留下错误的 Session Stack 或 User Mapping。
7. 不允许其他调用在未完成清理时使用损坏的 Context。

在 4.11.0 的 `tee_ta_invoke_command()` 中可以看到：

```
panicked = ta_ctx->panicked;

if (panicked) {
    maybe_release_ta_ctx(ta_ctx);
    res = TEE_ERROR_TARGET_DEAD;
}
```

而 User TA Entry 中也会检测 `panicked` 标志，并通过 `TEE_ERROR_TARGET_DEAD` 反映目标实例无法继续执行。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



但是请注意：

**TA-B Panic 并不必然意味着 TA-A 自身也应该 Panic。**

对 TA-A 而言，TA-B 是一个下游服务。

TA-A 完全可以采取以下策略：

```
res = TEE_InvokeTACommand(...);

if (res == TEE_ERROR_TARGET_DEAD) {
    /*
     * 下游服务失败。
     * 清理本地请求状态，决定是否终止当前事务。
     */
    return TEE_ERROR_GENERIC;
}
```

对于包含密钥操作和金融交易的服务，一般不应该在下游 TA 失败后，直接假定之前的操作没有发生。

可能需要进行更严格的 Transaction Recovery。

### **30.9.2 谁负责清理 TA-B 已打开的下游 Session？**

假设：

```
TA-A
 |
 v
TA-B
 |
 +-- OpenSession(TA-C)
 |
 +-- OpenSession(PTA-D)
 |
 +-- Panic
```

这里 TA-B 可能还有两个未关闭的 Session。

如果这些 Session 永远保留，就可能产生：

- Context Reference Leak。
- 下游资源长期占用。
- TA Context 无法销毁。
- 下游 PTA Session-specific State 泄漏。

OP-TEE 的解决机制可以在 `core/kernel/user_ta.c` 中找到。

```
static void release_utc_state(struct user_ta_ctx *utc)
{
    /*
     * Close sessions opened by this TA
     */
    while (!TAILQ_EMPTY(&utc->open_sessions)) {
        tee_ta_close_session(
            TAILQ_FIRST(&utc->open_sessions)->id,
            &utc->open_sessions,
            KERN_IDENTITY
        );
    }

    vm_info_final(&utc->uctx);

    /* 继续释放 Crypto、Storage 等状态 */
}
```

源码中还包含 Crypto State、Object 和 Storage Enumeration 的清理。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这里出现了一个特殊身份：

```
KERN_IDENTITY
```

它不是普通 User TA 的 Identity。

它表示调用由受信任的 Kernel Cleanup 路径发起，因此允许内核清理由原 TA 打开的 Session，而不必伪造该 TA 已经不可用的用户态调用环境。

这个设计的意义是：

**资源清理不能依赖已经崩溃的 User TA 自己继续执行。**

进一步说，资源所有权最好能被内核数据结构直接表达，而不是只隐含在用户态 Handle 中。

### **30.9.3 CloseSession 并不等于立即 Free**

现在考虑两个 Trusted Thread：

```
T0: 正在 Invoke Session S
T1: 请求 Close Session S
```

如果 T1 立即释放 Session，T0 将可能访问已经释放的对象。

这就是典型的 Use-After-Free。

OP-TEE 的 `tee_ta_get_session()`、`tee_ta_put_session()`、`tee_ta_unlink_session()` 共同维护 Session 引用和独占访问状态。

特别是 `tee_ta_unlink_session()`：

- 将 Session 标记为 Unlinking。
- 唤醒等待该 Session 的执行路径。
- 等待其他 Session 引用退出。
- 再从 Open Session List 删除该对象。

4.11.0 的实现会等待 `ref_count` 回落到只剩下当前清理方持有的引用之后才移除链表节点。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这和 Linux Kernel 中常见的对象生命周期设计思想非常接近：

**逻辑上不可再访问，不等于物理内存可以立即释放。**

### **30.9.4 Error Origin 不能忽略**

调用：

```
TEE_InvokeTACommand(..., &returnOrigin);
```

除了返回 `TEE_Result`，还会告诉调用者错误来自哪个执行层。

常见的类别包括：

| Error Origin             | 含义       |
| ------------------------ | -------- |
| `TEE_ORIGIN_API`         | API 层    |
| `TEE_ORIGIN_COMMS`       | 通信层      |
| `TEE_ORIGIN_TEE`         | TEE Core |
| `TEE_ORIGIN_TRUSTED_APP` | 目标 TA    |

假设 TA-B 返回：

```
TEE_ERROR_ACCESS_DENIED
```

和内核在进入 TA-B 之前拒绝参数，虽然错误码可能相同，但定位方向不同。

更有意思的是，`libutee` 对某些不符合预期的内部错误并不会简单地把它们直接返回。

4.11.0 中的 `TEE_InvokeTACommand()` 会结合 `returnOrigin` 和错误类型决定是否执行 `TEE_Panic()`。因此不能假设所有内核错误都能被 TA 应用逻辑捕获并恢复。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



工程上，应该将：

```
Result + Origin + Target State
```

一起用于判断失败原因。

## **30.10 一个完整场景：CA → TA-A → TA-B → PTA**

接下来将前面所有知识串联。

假设构建以下系统：

```
CA: Payment Application
 |
 v
TA-A: Payment Service
 |
 v
TA-B: Key Service
 |
 v
PTA: Secure Crypto Hardware
```

业务需求：

CA 请求进行一次交易签名。

TA-A 负责业务规则验证。

TA-B 负责密钥管理与签名操作。

PTA 控制 SoC 中的安全加密硬件。

### **30.10.1 Step 1：CA 调用 TA-A**

Normal World 进入 OP-TEE。

Core 为 TA-A 建立 Session：

```
Session S1
  Target = TA-A
  Client = Normal World Application
  Context = ctx_A
```

开始执行 TA-A。

此时：

```
Trusted Thread T0

Current Session Stack:
    S1 (TA-A)

Current User Context:
    ctx_A
```

### **30.10.2 Step 2：TA-A 调用 TA-B**

TA-A 执行：

```
TEE_OpenTASession(&uuid_b, ...);
```

内核识别调用者为 TA-A。

建立：

```
Session S2
  Target = TA-B
  Client Login = TEE_LOGIN_TRUSTED_APP
  Client UUID = UUID_A
  Owner List = ctx_A.open_sessions
```

执行 TA-B 后：

```
Current Session Stack:
    S2 (TA-B)
    S1 (TA-A)

Current User Context:
    ctx_B
```

注意，**TA-B 看到的直接 Client Identity 是 TA-A。**

### **30.10.3 Step 3：TA-B 调用 PTA**

TA-B 再调用 PTA：

```
TEE_OpenTASession(&pta_uuid, ...);
```

建立：

```
Session S3
  Target = PTA
  Client Login = TEE_LOGIN_TRUSTED_APP
  Client UUID = UUID_B
  Owner List = ctx_B.open_sessions
```

进入 PTA 时：

```
Current Session Stack:
    S3 (PTA)
    S2 (TA-B)
    S1 (TA-A)
```

但由于 PTA 没有独立的 User TA Address Space，此时激活的 User Mapping 仍可以对应直接调用者 TA-B。

而 CPU 正在执行 OP-TEE Kernel 中的 PTA Handler。

### **30.10.4 Step 4：PTA 授权并访问安全硬件**

PTA 不能仅因为请求是从某个 TA 进入，就允许直接使用所有密钥。

它应该执行：

```
Check Direct Caller Identity
            |
            v
Check Command Permission
            |
            v
Check Parameter Types / Sizes
            |
            v
Check Buffer Access Rights
            |
            v
Acquire Hardware Resources
            |
            v
Execute Crypto Operation
            |
            v
Release Resources
```

尤其需要考虑下面的安全不变量：

**只有经过授权的请求，才能将相应密钥用于相应的硬件操作。**

例如：

```
TA-B 可以请求 Signature
TA-A 不允许直接访问 Key Slot
CA 不允许直接操作 Crypto Engine
```

此时若 TA-A 能通过伪造请求将 PTA 误认为是 TA-B，就说明身份检查存在严重缺陷。

若 TA-B 可以在没有授权约束的情况下代理任意 TA-A 请求，仍然可能产生更高层的 Confused Deputy 问题。

### **30.10.5 Step 5：逐层返回**

PTA 完成硬件调用后：

```
PTA
 |
 | Return
 v
TA-B
 |
 | Return
 v
TA-A
 |
 | Return
 v
CA
```

每一次返回都包含相应状态恢复：

| 返回阶段            | 需要恢复或清理的内容                                |
| --------------- | ----------------------------------------- |
| PTA → TA-B      | PTA Session Stack、临时参数 Mapping、输出结果       |
| TA-B → TA-A     | B 的调用 Context、A 的 User Mapping、输出参数       |
| TA-A → CA       | CA 的输出参数、Normal World 调用返回状态              |
| Session Close   | Session Reference、Session-specific State  |
| Context Destroy | 未关闭 Session、VM、Crypto 和 Storage Resources |

从整个系统来看，每次跨服务调用本质上都是一个 **受安全内核控制的同步服务调用事务**。

它需要维护多个上下文，但不是数据库意义上的完整原子事务，也不保证下游服务失败后所有外部状态都会自动回滚。

## **30.11 如何修改这部分代码而不破坏整个 OS？**

这一节是把本章知识应用到实际内核开发中的关键。

假设你准备修改：

```
tee_ta_invoke_command()
```

来增加一个新的安全检查。

你不能只考虑 TA-A 调用 TA-B 的正常路径。

需要建立下面的影响分析矩阵。

| 影响维度             | 必须检查的问题                            |
| ---------------- | ---------------------------------- |
| User TA          | 普通 CA → User TA 是否受影响              |
| TA-to-TA         | 内部 Session 调用是否仍然正确                |
| PTA              | 是否影响 PTA Dispatch                  |
| Secure Partition | 是否影响共享的 Trusted Service Manager 路径 |
| Session Lifetime | 是否正确释放 Session Reference           |
| Concurrency      | 是否改变 Busy、Lock、Condvar 行为          |
| Memory           | 是否改变 MOBJ、VM Mapping 生命周期          |
| Identity         | 是否改变调用者验证逻辑                        |
| Error Path       | Panic、OOM、Bad Params 是否正确          |
| Configuration    | 单实例、多实例、并发配置是否一致                   |
| Architecture     | Arm 与 RISC-V Backend 是否都符合接口契约     |

### **案例：修改&#x20;**`check_client()`**&#x20;会影响什么？**

假设有人提出：

> 既然 Session Handle 已经保存在每个 TA Context 的 `open_sessions` 中，我们能否删除 `check_client()`，减少一次身份验证？

这个建议表面上有一定合理性。

但我们需要追问：

**这个验证是完全冗余，还是在解决另外一个安全问题？**

上游 `check_client()` 具有一些重要行为：

- 对内核清理操作使用特殊的 `KERN_IDENTITY`。
- 对 Normal World 请求执行单独的身份检查逻辑。
- 阻止 Non-Secure Client 劫持由 Trusted App 打开的 Session。
- 对明确提供身份的 TA Client 检查是否与原始 Session Client 匹配。

这是一个需要结合不同入口分析的安全机制，而不是简单的数值 Handle 检查。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



在删除之前，必须分析：

1. `entry_std.c` 中的 Non-Secure Session 访问路径。
2. User TA 内部 Session Handle 的查找范围。
3. Kernel Cleanup 对 `KERN_IDENTITY` 的使用。
4. 不同入口是否共享 Session List。
5. Normal World Client Identity 的建立和验证。
6. 其他 Trusted Service Backend 是否依赖此检查。
7. 是否存在跨 Client Session 劫持的可能。

只有完整证明某一检查确实被更强的不变量覆盖，才有理由删除它。

**安全内核优化不能仅以“当前代码路径看起来不会出问题”作为依据。**

## **30.12 实践实验：建立可验证的多级 TA 调用环境**

本章建议做三个实验。

### **Experiment A — 多级调用身份与 Context Trace**

实现：

```
CA → TA-A → TA-B → PTA
```

在每层记录：

- 当前 TA UUID。
- 当前调用者 Identity。
- Session Handle。
- Trusted Thread ID（Kernel Trace）。
- Session Stack 深度。
- Current User Context。
- Open Session List 长度。

在 QEMU 中设置断点：

```
syscall_open_ta_session
tee_ta_open_session
tee_ta_init_session
user_ta_enter
pseudo_ta_enter_invoke_cmd
ts_push_current_session
ts_pop_current_session
```

验证：

- S1、S2、S3 是不同的 Session。
- S2、S3 所属的 Owner List 不同。
- 直接 Client Identity 随调用链发生变化。
- PTA 执行时不需要创建独立用户态地址空间。
- 所有层返回后，Current Session Stack 回到正确状态。

### **Experiment B — TA-to-TA Memory Isolation**

构造以下参数类型：

```
MEMREF_INPUT
MEMREF_OUTPUT
MEMREF_INOUT
```

分别使用：

- TA Private Heap Buffer。
- TA Stack Buffer。
- 合法的 Secure Shared Buffer。
- 合法的 Non-Secure Shared Buffer。
- Zero-size Buffer。
- 非法或部分越界 Buffer。

观察：

```
map_tmp_param()
tee_svc_copy_param()
vm_map_param()
vm_clean_param()
update_out_param()
```

验证：

- 私有内存不会被未经授权地直接暴露。
- 内核能够拒绝错误参数。
- Output Size 可以正确回传。
- 内存访问权限符合 Input/Output 方向。
- 返回后不存在残留的错误 Mapping。
- 同一物理共享页上的数据变化不会被错误地理解为内容不可变。

### **Experiment C — 递归调用与异常恢复**

构造：

```
TA-A → TA-B → TA-A
```

然后分别测试：

- Single Instance / Multi Session。
- 多实例 TA。
- 允许并发的 PTA。
- 不同的递归深度。
- TA-B Panic。
- TA-B 返回普通错误。
- TA-A 在下游调用期间被取消。
- 两个 Trusted Thread 同时访问同一 TA Context。

特别观察：

```
tee_ta_try_set_busy()
tee_ta_get_session()
tee_ta_put_session()
tee_ta_unlink_session()
release_utc_state()
```

实验必须区分：

**正常返回、拒绝调用、Busy、Panic、Cancellation 和实际 Deadlock**，而不能将它们都归类为“调用失败”。

# **十一、Staff Engineer 级别面试与设计评审题**

本章安排 12 道题目。

这些题目并不是为了测试你能否记住某个函数名，而是考察你是否能结合 **OS Architecture、Concurrency、Security、Resource Ownership 和 Failure Recovery** 完成有说服力的技术推理。

我会同时提供参考推理方向，但这些方向不是唯一正确的设计方案。

## **Question 1 — 为什么 Session 和 Thread 必须解耦？**

**场景：**

有人提出一种 OP-TEE 优化方案：

> 每个 TA Session 对应一个固定 Trusted Thread，这样不需要 Current Session Stack，也可以简化 Context Switch。

请评估这个设计。

要求考虑：

- 资源开销与有限 Trusted Thread Pool。
- TA-to-TA 嵌套调用。
- RPC Suspend/Resume。
- SMP。
- Session Lifetime。
- 锁与死锁。
- 多 Session 共享 TA Context。
- 对现有代码架构的影响。

参考推理方向

需要认识到 Thread 是执行资源，Session 是逻辑服务关系，它们有不同的生命周期。

如果固定绑定：

- 长期存活的空闲 Session 可能耗尽执行资源。
- 嵌套调用可能需要递归分配 Thread。
- RPC 的调度和恢复语义将发生变化。
- 多 Session 共享 Context 仍然需要同步。
- 无法因为移除了 Session Stack，就消除复杂的 Context 和调用者状态管理。

真正的设计问题是：**我们是否愿意通过大量资源和新的调度复杂度，换取一部分 Context 管理上的简化？**

必须给出明确的性能、资源和正确性证明。

## **Question 2 — 是否应该让 TA-B 继承 TA-A 的原始 CA 身份？**

**场景：**

```
Privileged CA → TA-A → TA-B
Unprivileged CA → TA-A → TA-B
```

TA-B 需要根据最初 CA 的权限执行操作。

有人建议修改：

```
syscall_open_ta_session()
```

将 TA-A 当前 Session 中的 `clnt_id` 原样传递给 TA-B。

你是否支持？

参考推理方向

不能简单支持。

直接继承将混淆：

- Original Requester。
- Immediate Caller。
- Delegated Authority。

TA-A 自身可能被入侵。若 TA-B 无条件接受原始身份，TA-A 就可能成为 Confused Deputy。

合理的设计应当是：

- 保留内核建立的 Immediate Caller Identity。
- 由明确的协议表达 Delegation。
- 验证 Delegation Scope、Issuer、Subject、Expiry 和 Audience。
- 必要时由可信组件参与签发或约束。
- 对授权结果进行最小权限处理。

优秀答案还应讨论如何防止 Token Replay 和跨服务复用。

## **Question 3 — TA-A → TA-B → TA-A 是否一定产生死锁？**

**场景：**

```
T0:
  TA-A opens TA-B
  TA-B opens TA-A
```

请分别讨论：

1. A、B 都是 Single Instance。
2. A 是 Multi Instance。
3. B 是 Concurrent PTA。
4. `CFG_CONCURRENT_SINGLE_INSTANCE_TA=y`。
5. A、B 发生在两个不同 Trusted Thread 中。

要求区分：

- Busy Rejection。
- Blocking。
- Recursive Entry。
- Deadlock。
- Panic。

参考推理方向

正确答案应当强调：不能只根据调用图确定行为。

需要把调用图映射到：

- Context Busy 状态。
- Instance Flags。
- Global Single Instance Lock。
- Session Lock。
- User TA Entry 递归深度。
- 是否执行允许递归的特权内核服务。

对于 4.11.0，还需要具体分析 `tee_ta_try_set_busy()` 和 `tee_ta_set_busy()` 的不同错误处理行为。

最高水平的答案应该能够构造 Wait-for Graph，并说明内核现有机制无法检测哪些类型的循环依赖。

## **Question 4 — 共享 Session Handle 是否构成安全漏洞？**

**场景：**

TA-A 打开 TA-C，得到 Handle 5。

TA-A 把整数 5 发给 TA-B。

TA-B 也有一个值为 5 的 Session Handle。

那么 TA-B 执行：

```
TEE_InvokeTACommand(5, ...);
```

到底调用哪个 Session？

如果它碰巧调用了一个高权限服务，这算不算越权？

参考推理方向

应该从 Namespace Ownership 分析，而不是从整数本身分析。

关键检查点：

- Session 查找使用哪个 `open_sessions`。
- Handle 是否跨 Context 全局唯一。
- 会不会误用 TA-B 自身的另一个 Session。
- 是否进行了 Client Identity 检查。
- 能否通过 Handle Confusion 构成业务逻辑攻击。

需要区分：

**Kernel Isolation Failure** 和 **Application Protocol Confusion**。

前者是跨 Context 访问未经授权的 Session；后者可能是在自己合法的 Session 命名空间中使用了错误资源。

## **Question 5 — 如何实现真正安全的 Zero-Copy TA-to-TA Communication？**

**场景：**

两个 User TA 需要处理大量 4 MB 数据。

现有路径由于 Private Buffer Copy 带来较高性能开销。

你被要求实现一个 Zero-Copy 方案。

要求设计：

- Memory Object。
- Share / Map / Unmap。
- Ownership。
- Access Permissions。
- Reference Count。
- Cache Coherency。
- Concurrent Access。
- Revocation。
- Cancellation。
- TA Crash Cleanup。

参考推理方向

真正的问题不是如何避免 `memcpy()`，而是怎样安全地共享同一份底层数据。

需要考虑：

- 独立 Shared Memory Object。
- Mapping 权限与 Lifetime。
- 共享期间是否允许写入。
- 多核访问的数据一致性。
- TA-B Crash 后资源如何收回。
- TA-A 提前退出后如何保持映射有效。
- 撤销共享权限时如何处理 In-flight Access。

如果有人提出“给 TA-B 直接映射 TA-A 的整个 Private Heap”，应该指出这会严重扩大攻击面。

## **Question 6 — PTA 运行在 Kernel Mode，为什么还要使用 User Access Helpers？**

**场景：**

PTA 开发者写了：

```
memcpy(kernel_buf,
       params[0].memref.buffer,
       params[0].memref.size);
```

代码通过测试，而且 TA-A 传入的地址确实有效。

你会批准这个 Patch 吗？

参考推理方向

不能只凭正常测试批准。

需要审查：

- `params` 指向的是哪类 Memory。
- 用户地址是否已经验证。
- 当前激活的是哪个 User Context。
- 是否启用 PAN 等用户访问保护。
- Size 是否可能溢出。
- Mapping 在操作期间是否稳定。
- 是否存在 TOCTOU。
- 是否允许原始 User Buffer 与 Kernel Buffer 重叠。

这里的关键是：

**地址恰好可以解引用，不等于访问符合安全协议。**

优秀答案还应对比 `copy_from_user()`、`vm_check_access_rights()` 和 Bounce Buffer 方案的适用边界。

## **Question 7 — 一个 Concurrent PTA 为什么会导致偶发硬件状态污染？**

**场景：**

PTA 实现了加密硬件服务。

两个 Trusted Thread 同时执行：

```
Thread T0:
  Select Key Slot 1
  Configure DMA
  Start AES

Thread T1:
  Select Key Slot 2
  Configure DMA
  Start AES
```

硬件只有一个 Global Key Slot Selector。

但 PTA 启用了：

```
TA_FLAG_CONCURRENT
```

请设计修复方案。

参考推理方向

关键是确定硬件的真实并发能力。

可能方案包括：

- PTA 内部序列化。
- Driver Request Queue。
- Per-request Hardware Context。
- 受锁保护的完整 Register Transaction。
- 对设备并发能力进行 Capability Detection。

不能只对 `Select Key Slot` 加锁。

必须确保从选择密钥到提交硬件命令之间，整个需要保持一致的状态序列满足原子性要求。

如果引入异步 DMA，还应讨论中断、超时、Reset 和 Power Management。

## **Question 8 — TA-B Panic 会不会造成跨 TA 的资源泄漏？**

**场景：**

```
TA-A → TA-B → TA-C
                  |
                  +-- Hardware Crypto Context
                  +-- Secure Storage Handle

TA-B Panic
```

你如何证明系统不会泄漏 Session、Mapping 和资源？

参考推理方向

应当建立 Resource Ownership Graph：

```
TA-B Context
   |
   +-- Sessions opened by B
   +-- VM Mappings
   +-- Crypto States
   +-- Storage Objects
   +-- Enumerators
```

然后验证：

- 谁触发 `release_state()`。
- 谁执行 `release_utc_state()`。
- Context 是否仍被其他 Session 引用。
- CloseSession 是否等待 In-flight References。
- 下游资源是否包含硬件异步状态。
- 失败清理是否可能阻塞。

不能仅通过“所有 malloc 最终都会 free”来证明正确性。

## **Question 9 — 如何防止一个低权限 TA 通过另一个 TA 获得高权限？**

**场景：**

```
Untrusted TA-X
    |
    v
Authorized TA-A
    |
    v
Privileged PTA
```

PTA 只接受 TA-A 的 UUID。

但 TA-A 提供一个通用命令：

```
FORWARD_PTA_COMMAND
```

允许上层传入任意 PTA Command ID 和参数。

请评估整个系统的安全性。

参考推理方向

这是一道典型的 Confused Deputy 题。

即使 PTA 正确验证了 TA-A 的身份，仍然可能出现越权。

因为 TA-A 可能把自己的高权限能力无约束地暴露给 TA-X。

修复方向包括：

- 不提供任意 Command Forwarding。
- 将授权绑定到具体操作。
- 在 TA-A 实施最小权限。
- 明确区分 User Delegation 和 Service Delegation。
- 防止参数替换和授权结果重放。
- 对 PTA 高危操作实施额外约束。

真正的结论是：

**Identity Validation 不等于 Authorization Correctness。**

## **Question 10 — 能否将所有 PTA 都改成 User TA 来缩小 TCB？**

**场景：**

公司安全审计认为 OP-TEE Core 中 PTA 数量太多，影响 TCB 大小。

因此提出：

> 所有 PTA 都应改成 User TA，只有 Driver 保留在 Kernel。

你认为这是正确的架构方向吗？

参考推理方向

减少 Kernel TCB 通常是合理目标，但不能一刀切。

需要区分：

- 必须控制特权寄存器或 Secure MMIO 的功能。
- 普通可隔离的业务逻辑。
- 依赖 Early Boot 的服务。
- 需要内核特权数据访问的接口。
- 必须处理 Kernel Internal State 的模块。

更合理的方式可能是：

```
User TA:
    Policy / Protocol / Business Logic

PTA:
    Narrow Privileged Service ABI

Kernel Driver:
    Hardware Access
```

还要考虑额外的 Context Switch、资源开销、错误恢复以及协议设计。

优秀答案应提出可量化的 TCB 和 Attack Surface 比较方法，而不只是“User TA 更安全”。

## **Question 11 — 如何设计跨 TA 的事务一致性？**

**场景：**

```
TA-A: Payment Transaction
    |
    +-- TA-B: Debit Account
    |
    +-- TA-C: Update Secure Counter
    |
    +-- PTA: Hardware Signature
```

假设 Debit 已经完成，但 TA-C Panic。

系统如何保证不会出现重复扣款或者签名状态不一致？

参考推理方向

这是典型的跨服务事务问题。

OP-TEE 的 Session 调用语义不等于分布式事务管理器。

需要设计：

- Transaction ID。
- Idempotency。
- Commit/Abort State。
- Durable Journal。
- Recovery Protocol。
- Replay Protection。
- 硬件不可回滚操作的处理。
- Power Failure Recovery。
- Transaction Version 和 Counter。

优秀答案还需要说明：哪些操作可以回滚，哪些操作必须采用补偿事务，哪些操作一旦执行就只能通过状态机继续完成。

特别是 Monotonic Counter 和不可撤销的硬件密钥操作，不能随意假定能够 Undo。

## **Question 12 — 你要重构 OP-TEE 的 TA Manager，如何证明不破坏现有系统？**

**场景：**

你准备对以下三个模块做架构重构：

```
tee_ta_manager.c
ts_manager.c
pseudo_ta.c
```

目标是简化 Session 管理、减少锁争用，并提高多核吞吐量。

请制定一份完整的 Engineering Plan。

需要覆盖：

- Architecture Design。
- Existing Invariants。
- API/ABI Compatibility。
- Session and Context Lifetime。
- Identity。
- Lock Ordering。
- User TA、PTA、Secure Partition。
- SMP。
- Panic Handling。
- Fault Injection。
- Regression Tests。
- Performance Benchmark。

参考推理方向

这是本章难度最高的一道题。

一份成熟的方案应该具备下面几个阶段。

**阶段 A：建立原有系统的不变量**

明确 Session、Context、Thread、Mapping、Reference Count 的所有权及状态转换。

**阶段 B：构建正确性模型**

对重要操作建立状态机：

```
Open
  -> Active
  -> In Use
  -> Closing
  -> Unlinked
  -> Freed
```

并给出并发情况下的允许和禁止转换。

**阶段 C：识别可能的线性化点**

例如：

- Session 从何时起可以被其他执行路径查找到。
- 什么时候变为不可再获取。
- 什么时候允许实际释放内存。

**阶段 D：评估锁的变化**

要说明新锁设计是否会影响：

- 单实例 TA 的互斥语义。
- 多 CPU 同时 OpenSession。
- In-flight Invoke。
- CloseSession。
- Panic Cleanup。
- RPC 和异常等待。

**阶段 E：设计测试**

包括：

- 两个 CPU 同时 OpenSession 同一个 Single Instance TA。
- Close 和 Invoke 并发。
- Panic 和 Close 并发。
- Session Handle 重用。
- OOM 注入。
- 多级嵌套调用。
- 非法 Memory Reference。
- PTA Concurrent Invocation。
- 不同配置组合和不同 Architecture Backend。

**阶段 F：证明性能改善没有牺牲安全性**

不能只提供吞吐量提升数字。

还要确认：

- 是否引入新的 Race Condition。
- 是否减少了不必要的序列化。
- 是否改变内存消耗。
- 是否增加锁竞争或饥饿。
- 是否扩大了资源耗尽攻击面。
- 是否保持全部已定义的安全属性。

真正的 Staff Engineer 级答案，不是立刻给出一个新的锁算法，而是能够说明 **先证明什么、再修改什么、如何发现错误、如何控制回归风险**。

## **十二、本章的最终知识检查**

如果你真正掌握了 Chapter 30，应该能够独立完成下面五个任务。

**Chapter 30 掌握度检查**

0 / 5

从 TEE_OpenTASession() 追踪到 TA-B/PTA 的真实执行入口，并解释 Session Stack 的变化。

说明 Current Session、Calling Session、Client Identity、Current User Mapping 和 CPU Privilege 的区别。

解释 Private Buffer 的跨 TA 传递机制，以及为什么需要 MOBJ、Bounce Buffer 和 Mapping Validation。

为 TA-A → TA-B → TA-A 及并发 Close/Panic 场景建立 Wait-for Graph 和资源生命周期模型。

评审一个 PTA Patch，判断是否存在 Identity Confusion、越权、并发问题或错误的内存访问。

### **重点源码索引**

建议优先阅读以下文件。所有链接固定在 4.11.0 tag，以避免 `master` 更新后实现发生变化。

| 源文件                                                                                                                    | 核心研究内容                                 |
| ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [tee_ta_manager.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/tee_ta_manager.c?utm_source=chatgpt.com) | Session、Context、Busy、Refcount、Identity |
| [ts_manager.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/ts_manager.c?utm_source=chatgpt.com)         | Current Session Stack、VM Context       |
| [tee_svc.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/tee/tee_svc.c?utm_source=chatgpt.com)                  | TA-to-TA Syscall、参数转换                  |
| [user_ta.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/user_ta.c?utm_source=chatgpt.com)               | User TA Entry、Panic、Context Cleanup    |
| [pseudo_ta.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/pseudo_ta.c?utm_source=chatgpt.com)           | PTA Dispatch、参数 Mapping                |
| [system.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/pta/system.c?utm_source=chatgpt.com)                    | 真实 PTA Identity 与权限检查                  |
| [tee_api.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/lib/libutee/tee_api.c?utm_source=chatgpt.com)               | Internal Client API、Bounce Buffer      |

## **Chapter 30 — 结束语**

本章最值得保留的认识是：

**TA-to-TA Communication 的本质不是安全世界内部的函数调用，而是一次由安全内核管理的、跨独立服务上下文的权限受控调用。**

它至少包含四个互相独立的机制：

- **Execution Context：** 通过 Trusted Thread 与 Current Session Stack 管理嵌套执行和恢复。
- **Identity & Authorization：** 将直接调用者的身份与 Session 绑定，但不自动授予跨服务权限委托。
- **Memory Isolation：** 通过用户指针验证、MOBJ、VM Mapping 和必要的 Buffer Copy 实现跨 TA 数据传递。
- **Lifecycle & Concurrency：** 通过 Context、Session、Busy、Reference Count 及清理协议管理并发与异常退出。

从 OS 架构角度看，最有价值的问题不是“TA-A 如何调用 TA-B”，而是：

> **当一个安全服务调用另一个安全服务时，如何在不共享不必要权限、不泄漏资源、不破坏隔离的前提下，实现正确的嵌套执行、错误恢复与并发处理？**

能够把这个问题解释清楚，再结合具体源码证明设计中的关键不变量，才算真正掌握了 Chapter 30。
