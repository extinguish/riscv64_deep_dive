# **OP-TEE OS Internals — Chapter 28**

## **User TA Context Creation, Execution & Destruction**

Advanced / Staff Engineer Level · OP-TEE 4.11.0 · Kernel / TA Runtime

这一章是 OP-TEE OS Internals 课程中非常关键的一章。

如果 Chapter 27 研究的是 **如何把一个 ELF 文件加载成能够执行的 User TA**，那么 Chapter 28 要回答一个更深层次的问题：

**一个 User TA 在 OP-TEE 内核中究竟以什么形式存在？它的状态由谁管理？它如何执行？当发生正常退出、异常、Panic 或并发竞争时，内核如何保证资源和安全状态始终正确？**

学习完本章，我们应该有能力独立分析：

- 为什么 OP-TEE 需要分别定义 TA Context、Session 和 Trusted Thread。
- User TA Context 如何创建、初始化、发布给其他线程，以及最终销毁。
- User TA 从 Kernel 进入用户态，再通过 Syscall 返回 Kernel 的完整过程。
- TA Panic 与普通 API Error、Kernel Panic 的本质区别。
- TA Context、Session、Memory Mapping、Object Handle、Cryptographic State 的所有权。
- 多核、嵌套调用和异常清理中可能出现的 Race、UAF、Deadlock 与资源泄漏。
- 修改生命周期相关代码时，应该检查哪些不变量，以及哪些模块可能受到影响。

本章的重点是 **Lifecycle、Ownership、State Machine、Failure Atomicity 和 Concurrency**，而不是记忆函数名。

### **源码基线**

本章依据 2026 年 10 月 16 日发布的 OP-TEE 4.11.0 tag，重点使用以下上游文件：

| 代码文件                                   | 本章研究内容                             |
| -------------------------------------- | ---------------------------------- |
| `core/kernel/tee_ta_manager.c`         | Session、TA Context 管理、Busy、引用计数与销毁 |
| `core/kernel/user_ta.c`                | User TA 创建、进入用户态、Panic 处理、资源释放     |
| `core/kernel/ts_manager.c`             | 通用 Trusted Service Session 栈       |
| `core/kernel/ldelf_loader.c`           | `ldelf` 加载与 TA 初始化                 |
| `core/kernel/scall.c`                  | TA Syscall Dispatch                |
| `core/mm/vm.c`                         | TA VM、参数映射与内存释放                    |
| `core/include/kernel/tee_ta_manager.h` | 主要数据结构与接口                          |
| `core/include/kernel/user_ta.h`        | User TA 特有数据结构                     |
| `lib/libutee/`                         | User TA 入口调用与用户态运行时                |

这里特别注意一个版本差异：**4.11.0 的 User TA 核心生命周期实现在&#x20;**`core/kernel/user_ta.c`**，不是早期版本中常见的&#x20;**`core/arch/arm/kernel/user_ta.c`**。** 另外，当前实现通过通用 `ts_ctx` / `ts_ops` 层连接 User TA、PTA 和其他 Trusted Service，不应该继续仅用旧版的 TA-specific 结构理解所有执行路径。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google+3



# **28.1 首先建立正确的三个对象模型**

理解这一章最重要的起点，是不要把 TA Context、TA Session 和 Trusted Thread 混为一谈。

从操作系统的角度，可以将它们近似理解为：

| OP-TEE 对象      | 类比                       | 核心职责               |
| -------------- | ------------------------ | ------------------ |
| TA Context     | Process / Address Space  | 保存 TA 实例级别的运行状态与资源 |
| TA Session     | Client Connection        | 表示客户端与 TA 之间的逻辑会话  |
| Trusted Thread | Kernel Execution Context | 承载一次进入安全内核的执行过程    |

但要注意，这三个类比都不完全等同于 Linux。

尤其是：

**TA Context 不是 Linux Task，Session 不是 CPU Thread，Trusted Thread 也不必永久绑定某一个 TA。**

## **28.1.1 三者之间的关系**

TA Instance / Session / Trusted Thread

**TA Context A**

UUID · VM · TA Heap · Crypto State · Handles

Session 1

Client A

Session 2

Client B

Invocation / Execution

**Trusted Thread 0**

CPU 0 · Kernel Stack

**Trusted Thread 1**

CPU 1 · Kernel Stack

逻辑示意。是否允许两个 Trusted Thread 并行进入同一个 TA Context，取决于 TA Flags、内核配置和同步策略；图中两个线程并不意味着一定允许同时执行该 TA。

这里隐藏着三个关键事实。

**第一，TA Context 的生命周期可能比单个 Session 长。**

例如 Single Instance TA 可以让多个 Session 共享同一个 Context，而 Keep Alive 配置还可能让 Context 在所有 Session 关闭后继续存在。

**第二，TA Session 的生命周期可能跨越很多次 InvokeCommand。**

每次 InvokeCommand 都是新的调用过程，但通常不会因此重新创建整个 TA Context。

**第三，Trusted Thread 的生命周期独立于某个具体 TA。**

一个 Trusted Thread 执行完当前请求后可以用于其他请求；通过 RPC 挂起时，也不代表 TA Context 已经退出或销毁。

这三个对象必须分别管理。否则，任何一个 Session Close、Panic 或内存释放操作，都可能影响不该被影响的对象。

## **28.2 从真实数据结构理解 TA 生命周期**

下面深入 4.11.0 的主要结构体。

### **28.2.1&#x20;**`struct user_ta_ctx`**：一个 TA 实例真正拥有什么**

在 `core/include/kernel/user_ta.h` 中：

```
struct user_ta_ctx {
    struct tee_ta_session_head open_sessions;
    struct tee_cryp_state_head cryp_states;
    struct tee_obj_head objects;
    struct tee_storage_enum_head storage_enums;
    struct user_mode_ctx uctx;
    struct tee_ta_ctx ta_ctx;
};
```

这是本章最重要的数据结构之一。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



我们不要简单地将它当成若干字段的集合，而应该从资源所有权的角度看。

user_ta_ctx · 实例级资源容器

`ta_ctx`**&#x20;— 通用 TA 生命周期状态**

UUID / Flags / Refcount / Busy / Panic / Initialization

`uctx`**&#x20;— User Mode Execution State**

VM Regions / Entry PC / User Stack / Address Space / VFP

open_sessions

该 TA 向其他 TA 打开的会话

cryp_states

Crypto Operation States

objects

Crypto / Storage Object Handles

storage_enums

Persistent Object Enumerators

需要特别指出：

`utc->open_sessions` 并不是所有客户端打开该 TA 的 Session 列表。

它是 **该 TA 作为 Client，向其他 TA 发起的 Session 列表**。

例如：

```
CA-A ---- Session S1 ----> TA-X
                             |
                             | TEE_OpenTASession()
                             v
                         Session S2
                             |
                             v
                            TA-Y
```

在这个场景下：

- `S1` 属于 CA-A 所持有的 Session 集合。
- `S2` 属于 `TA-X` 的 `utc->open_sessions`。
- `TA-X` 和 `TA-Y` 各有自己的 TA Context。
- `S2` 的目标 Context 是 `TA-Y`，但其所有者是 `TA-X`。

因此，当 `TA-X` 被销毁时，必须先关闭 `S2`，否则 `TA-Y` 可能仍然保留一个再也不会被正常关闭的 Session。

这正是后面 `release_utc_state()` 首先遍历 `open_sessions` 的原因。

### **28.2.2&#x20;**`struct tee_ta_ctx`**：通用 TA 生命周期管理**

核心字段如下：

```
struct tee_ta_ctx {
    uint32_t flags;
    TAILQ_ENTRY(tee_ta_ctx) link;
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

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google

这里最值得关注的不是 UUID，而是五个状态字段：

| 字段                | 核心意义                    | 如果使用错误             |
| ----------------- | ----------------------- | ------------------ |
| `ref_count`       | Context 仍被多少生命周期引用持有    | 过早释放、泄漏            |
| `busy`            | 当前实例是否处于受保护的执行状态        | 并发破坏实例状态           |
| `is_initializing` | 是否完成初始化并可供后续 Session 使用 | 访问半初始化对象           |
| `is_releasing`    | 是否已进入释放流程               | 重复 Release、重复摘链    |
| `panicked`        | TA 实例是否已发生致命错误          | 在不可用 Context 中继续执行 |

这几个字段构成了一个非常重要的 Lifecycle State Machine。

不要将它们理解为彼此完全独立的布尔变量。

例如：

```
is_initializing = true
```

意味着这个 Context 已经可能存在于内核的全局列表中，但并不意味着它可以被其他客户端正常使用。

同样：

```
panicked = true
```

不意味着 `user_ta_ctx` 已经从内存中释放。

因为它的 Session 可能还没有全部关闭，甚至在某些 Flags 组合下，内核会有意保留已崩溃的 Context 记录。

**这里要区分 Execution Validity、Resource Lifetime 和 Discoverability。**

一个 Context 已经不能继续执行，并不等于它所占用的所有资源都能够立即释放。

### **28.2.3&#x20;**`struct tee_ta_session`**：一次 Client Connection 的状态**

关键字段：

```
struct tee_ta_session {
    TAILQ_ENTRY(tee_ta_session) link;
    struct ts_session ts_sess;

    uint32_t id;
    TEE_Identity clnt_id;
    struct tee_ta_param *param;
    TEE_ErrorOrigin err_origin;

    bool cancel;
    bool cancel_mask;
    TEE_Time cancel_time;

    uint32_t ref_count;
    struct condvar refc_cv;
    struct condvar lock_cv;
    short int lock_thread;
    bool unlink;
};
```

我们可以看到，它不仅仅保存一个 Session ID。

它还包含：

- 当前客户端身份 `clnt_id`。
- 当前调用参数 `param`。
- Cancellation 状态。
- Session 自身的引用计数。
- 防止重复进入和并发 Close 的锁状态。
- 是否即将从 Session List 中摘除的标记。

这说明 Session 本身也是一个需要同步管理的对象，而不是简单的整数句柄。

尤其要注意两种 Reference Count：

`tee_ta_ctx.ref_count` 和 `tee_ta_session.ref_count`。

它们分别维护不同层面的资源生存期。

**前者决定 TA Context 的生命周期；后者帮助保证 Session 对象在被使用期间不遭到释放。**

不能因为它们都叫 `ref_count`，就认为可以互相替代。

### **28.2.4&#x20;**`struct ts_ctx`**&#x20;与&#x20;**`ts_ops`**：通用服务多态**

4.11.0 的 `ts_ctx` 非常简洁：

```
struct ts_ctx {
    TEE_UUID uuid;
    const struct ts_ops *ops;
};
```

而 `ts_ops` 提供了多种生命周期操作：

```
struct ts_ops {
    TEE_Result (*enter_open_session)(...);
    TEE_Result (*enter_invoke_cmd)(...);
    void (*enter_close_session)(...);

    /* 其他操作 */

    void (*release_state)(struct ts_ctx *ctx);
    void (*destroy)(struct ts_ctx *ctx);
};
```

以上为省略部分可选成员的摘录。完整定义见 `core/include/kernel/ts_manager.h`。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



设计思想非常重要：

OP-TEE 通过统一的 Trusted Service Operations，让通用 Manager 不必知道一个 Service 的全部内部细节。

例如，通用 TA Manager 可以调用：

```
ts_ctx->ops->enter_invoke_cmd(...)
```

而对应操作可由 User TA、PTA 或其他服务类型的实现提供。

这实际上是一种 C 语言的多态设计。

**好处：**

- 通用生命周期管理逻辑不依赖 User TA 的具体执行细节。
- User TA 与 PTA 可以在共享部分管理逻辑的同时，保留不同实现。
- 后续新增服务类型时，能够复用通用接口。

**风险：**

- 如果某个 Backend 的 `destroy()` 没有满足通用 Manager 的生命周期契约，就可能发生资源泄漏或 UAF。
- `release_state()` 与 `destroy()` 不应随意互换，它们表达不同的操作语义。
- Generic Manager 必须明确何时可以调用这些函数，以及它们是否可能阻塞、重新进入其他服务。

这些是面向 Maintainer 的关注点。

# **28.3 User TA Context 的创建全过程**

现在真正进入源码。

假设 Normal World 的 CA 首次执行：

```
TEEC_OpenSession(...);
```

目标是一个尚未加载的 User TA。

## **28.3.1 第一个关键入口：**`tee_ta_open_session()`

核心路径可以概括为：

```
tee_ta_open_session()
    |
    v
tee_ta_init_session()
    |
    +-- Allocate tee_ta_session
    |
    +-- Allocate Session ID
    |
    +-- Search existing TA Context
    |
    +-- Try other Trusted Service types
    |
    +-- tee_ta_init_user_ta_session()
    |
    +-- tee_ta_complete_user_ta_session()
    |
    v
enter_open_session()
    |
    v
User TA runtime
```

这里有一个常见的误解：

`tee_ta_open_session()`**&#x20;不会无条件创建新的 TA Context。**

它会先尝试查找现有 Context，再根据其 Flags 确定是否能够复用；对于多实例 User TA，则可能创建新的 Context。

在 4.11.0 中，相关代码位于 `tee_ta_manager.c` 的 `tee_ta_init_session()`。可以看到它先查询已加载 Context，再尝试其他服务类型，最后才进入 User TA 创建流程。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



## **28.3.2 第一步：创建 Session 对象**

`tee_ta_init_session()` 的关键操作包括：

```
s = calloc(1, sizeof(struct tee_ta_session));

s->cancel_mask = true;
condvar_init(&s->refc_cv);
condvar_init(&s->lock_cv);

s->lock_thread = thread_get_id();
s->ref_count = 1;
```

随后在 `tee_ta_mutex` 保护下：

```
s->id = new_session_id(open_sessions);
TAILQ_INSERT_TAIL(open_sessions, s, link);
```

这里需要关注一个生命周期设计问题。

Session 在其初始化完成之前，就会被插入客户端对应的 Session List。

这并不必然构成 Bug，因为：

- Session 初始化流程持有适当的同步保护。
- 新 Session 的独占访问状态已经建立。
- 失败路径负责从列表中撤销并释放对象。

我们可以把它理解为：

**对象被注册到受控容器，不等于对象已经对所有使用者开放执行。**

这种“注册”和“可使用”分离的设计，在内核对象、驱动 Probe、虚拟机创建和安全域初始化中都很常见。

## **28.3.3 第二步：创建&#x20;**`user_ta_ctx`

核心函数：

```
tee_ta_init_user_ta_session()
```

它完成的主要工作是：

1. 分配 `user_ta_ctx`。
2. 初始化各种资源链表。
3. 初始化 `busy_cv`。
4. 建立初始引用计数。
5. 配置 `user_ta_ops`。
6. 通过 `vm_info_init()` 初始化用户态 VM 信息。
7. 标记 `is_initializing = true`。
8. 让 Session 指向该 Context。
9. 将 Context 插入全局 `tee_ctxes` 列表。

其关键源码如下：

```
utc = calloc(1, sizeof(struct user_ta_ctx));

TAILQ_INIT(&utc->open_sessions);
TAILQ_INIT(&utc->cryp_states);
TAILQ_INIT(&utc->objects);
TAILQ_INIT(&utc->storage_enums);

condvar_init(&utc->ta_ctx.busy_cv);
utc->ta_ctx.ref_count = 1;

set_ta_ctx_ops(&utc->ta_ctx);

utc->ta_ctx.ts_ctx.uuid = *uuid;
res = vm_info_init(&utc->uctx, &utc->ta_ctx.ts_ctx);
```

如果成功：

```
utc->ta_ctx.is_initializing = true;

s->ts_sess.ctx = &utc->ta_ctx.ts_ctx;
s->ts_sess.handle_scall =
    s->ts_sess.ctx->ops->handle_scall;

TAILQ_INSERT_TAIL(&tee_ctxes, &utc->ta_ctx, link);
```

以上为按执行顺序选取的关键代码段，省略了错误检查和部分条件编译分支。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这里有三个非常重要的细节。

**第一：新 Context 的&#x20;**`ref_count`**&#x20;初始化为 1。**

它代表当前已经创建的 Session 对 Context 的生命周期引用。

这与后续另一个 Session 复用现有 Context 时增加 `ref_count` 相对应。

**第二：先创建 VM Context，再加载 TA ELF。**

`vm_info_init()` 建立的是 VM 管理基础，而不是已经将完整 TA ELF 装入内存。

实际 `ldelf` 初始化属于下一阶段。

**第三：Context 在完成加载前就进入全局列表。**

这可能是本章最值得深入研究的设计。

为什么不等 TA 全部加载成功后再插入？

因为其他 CPU 可能同时请求同一个 UUID，尤其是 Single Instance TA。

如果新 Context 不在全局列表中，其他线程就无法识别“这个 TA 已经有人正在初始化”。

## **28.3.4 第三步：以&#x20;**`is_initializing`**&#x20;管理并发创建**

假设两个 CPU 同时打开同一个 Single Instance TA。

```
CPU 0                              CPU 1
  |                                  |
  | OpenSession(UUID-X)              |
  |                                  |
  | Allocate Context X               |
  | is_initializing = true           |
  | Insert into tee_ctxes            |
  |                                  | OpenSession(UUID-X)
  |                                  | Find Context X
  |                                  | is_initializing == true
  |                                  | Wait on tee_ta_init_cv
  |                                  |
  | ldelf_load_ldelf()               |
  | ldelf_init_with_ldelf()          |
  |                                  |
  | is_initializing = false          |
  | condvar_broadcast()              |
  |                                  | Wake up
  |                                  | Re-search Context X
  |                                  | Check TA Flags
  |                                  | Reuse or reject
```

源码中：

```
while (true) {
    ctx = tee_ta_context_find(uuid);
    if (!ctx)
        return TEE_ERROR_ITEM_NOT_FOUND;

    if (!ctx->is_initializing)
        break;

    condvar_wait(&tee_ta_init_cv, &tee_ta_mutex);
}
```

关键不是等待本身，而是：

**唤醒后必须重新搜索 Context。**

因为 CPU 0 加载可能失败，并在唤醒 CPU 1 之前将 Context 从全局列表中删除。

如果 CPU 1 在等待期间保留旧 `ctx` 指针，醒来后直接访问，就可能产生 Use-After-Free。

这是一种典型的并发初始化协议：

- 全局锁保护共享对象的注册与查找。
- `is_initializing` 描述对象的可用状态。
- Condition Variable 通知状态发生改变。
- 等待者醒来后重新验证条件和对象身份。

对 Staff Engineer 来说，真正需要理解的是这一组约束，而不是 Condition Variable 的 API 名字。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



## **28.3.5 第四步：完成&#x20;**`ldelf`**&#x20;加载和初始化**

第二阶段入口：

```
tee_ta_complete_user_ta_session()
```

核心路径：

```
ts_push_current_session(&s->ts_sess);

res = ldelf_load_ldelf(&utc->uctx);

if (!res)
    res = ldelf_init_with_ldelf(
        &s->ts_sess, &utc->uctx);

ts_pop_current_session();
```

随后更新共享状态：

```
mutex_lock(&tee_ta_mutex);

if (!res) {
    utc->ta_ctx.is_initializing = false;
} else {
    s->ts_sess.ctx = NULL;
    TAILQ_REMOVE(&tee_ctxes, &utc->ta_ctx, link);
    condvar_destroy(&utc->ta_ctx.busy_cv);
    free_utc(utc);
}

condvar_broadcast(&tee_ta_init_cv);
mutex_unlock(&tee_ta_mutex);
```

这里是理解 **Failure Atomicity** 的一个非常好的例子。

如果 TA Load 失败，内核不应该留下一个“已经注册，但缺少代码映射或部分初始化资源”的半成品 Context。

必须做到：

- 不再允许新的 Session 复用它。
- 撤销它与当前 Session 的关联。
- 从全局 Context List 移除。
- 释放已经分配的 VM 和其他资源。
- 通知等待该 TA 初始化的线程。
- 返回明确的失败状态。

这里还隐藏着重要的锁边界：

`ldelf_load_ldelf()` 与 `ldelf_init_with_ldelf()` 不能简单地放在一直持有 `tee_ta_mutex` 的临界区中。

上游源码明确注释，页表分配过程中持有这把 Mutex 可能引发死锁。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



因此：

**初始化流程不是靠一把全局锁从头锁到尾，而是使用锁、初始化状态、Condition Variable 和失败清理共同保证一致性。**

# **28.4&#x20;**`ldelf`**&#x20;完成以后，TA 就已经开始运行了吗？**

这里需要做一个非常重要的区分。

OP-TEE User TA 生命周期至少包含三个不同阶段：

1. **Kernel Context Creation**

   建立 `user_ta_ctx`、VM 管理对象、资源链表和生命周期状态。
2. **ELF Loading & Runtime Preparation**

   加载 `ldelf`，解析 TA，建立映射、入口地址、用户栈和运行环境。
3. **TA Instance Initialization**

   第一次进入 TA Runtime，初始化用户态库，调用 `TA_CreateEntryPoint()`，然后调用 `TA_OpenSessionEntryPoint()`。

为什么强调这三个阶段？

因为：

```
User TA Context successfully loaded
```

不等于：

```
TA_CreateEntryPoint() succeeded
```

更不等于：

```
TA_OpenSessionEntryPoint() succeeded
```

它们之间存在不同的失败和清理规则。

## **28.4.1 User TA Runtime 如何初始化**

在 `lib/libutee/user_ta_entry.c` 中：

```
static TEE_Result init_instance(void)
{
    static bool internal_init_done;
    static bool init_done;
    TEE_Result res;

    if (init_done)
        return TEE_SUCCESS;

    if (internal_init_done)
        goto create_entrypoint;

    /* Initialize the user-mode runtime */

    internal_init_done = true;

create_entrypoint:
    res = TA_CreateEntryPoint();
    if (!res)
        init_done = true;

    return res;
}
```

这是保留主要状态与分支的简化片段。实际初始化还包含 Heap、TCB、ELF Constructor、Memory Tagging 等操作。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



它揭示了一个不容易注意到的区别：

- `internal_init_done`：用户态运行时内部初始化已完成。
- `init_done`：`TA_CreateEntryPoint()` 已经成功。

假设：

```
User Runtime Init       SUCCESS
TA_CreateEntryPoint     FAILURE
```

那么系统必须区别这两种状态。

在相关运行时路径中，重复尝试 `TA_CreateEntryPoint()` 并不等价于重复执行整个用户态运行时初始化。

这体现了一个通用的 OS 设计原则：

**生命周期中的不同初始化阶段必须具有独立的完成状态。**

否则，任何阶段失败后都可能出现重复初始化、资源覆盖或状态不一致。

## **28.4.2 第一次 OpenSession 时的 User TA 入口顺序**

完整逻辑可以概括为：

```
Kernel enter_open_session()
            |
            v
User TA __utee_entry()
            |
            v
entry_open_session()
            |
            v
ta_header_add_session()
            |
            v
init_instance()
            |
            +-- Runtime initialization
            |
            +-- TA_CreateEntryPoint()
            |
            v
Create user-mode session record
            |
            v
TA_OpenSessionEntryPoint()
            |
            +-- SUCCESS: keep session
            |
            +-- FAILURE: remove session
```

这里有一个很重要的细节：

User TA Runtime 自己也维护了一个 `ta_sessions` 列表。

它与 Kernel 的 `tee_ta_session` 不是同一个数据结构。

用户态 Session Record 保存的 `session_ctx` 是 `TA_OpenSessionEntryPoint()` 返回给 TA Runtime 的应用级会话指针。

Kernel 不能简单地把这个应用指针当作自己的内核指针使用。

该字段完全属于 User TA 的逻辑语义。

上游 `entry_open_session()` 会先执行 `ta_header_add_session()`，然后调用 TA 自己实现的 `TA_OpenSessionEntryPoint()`；如果后者失败，则撤销用户态 Session Record。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



## **28.4.3 为什么 Session 初始化失败不代表整个 TA 必须永久失效？**

假设：

```
TEE_Result TA_CreateEntryPoint(void)
{
    return TEE_SUCCESS;
}

TEE_Result TA_OpenSessionEntryPoint(...)
{
    if (resource_unavailable)
        return TEE_ERROR_BUSY;

    return TEE_SUCCESS;
}
```

一个 Session Open 失败，并不意味着 TA Context 已损坏。

它可能只是业务资源暂时不可用。

因此我们要区分：

| 失败位置                           | 失败对象        | 典型处理                                |
| ------------------------------ | ----------- | ----------------------------------- |
| Kernel Context Allocation      | Context 创建  | 撤销部分初始化，释放资源                        |
| `ldelf` / TA Load              | Context 初始化 | 从全局列表移除并销毁 Context                  |
| `TA_CreateEntryPoint()`        | TA 实例初始化    | 当前 OpenSession 失败，按生命周期策略清理         |
| `TA_OpenSessionEntryPoint()`   | Session 创建  | 当前 Session 失败；Context 是否继续存在取决于实例策略 |
| `TA_InvokeCommandEntryPoint()` | 一次操作        | 返回错误；正常错误一般不销毁整个 TA                 |
| TA Panic                       | TA 实例执行     | 标记目标死亡，进入异常资源管理流程                   |

不要把所有非 `TEE_SUCCESS` 的结果都视为 TA Crash。

这是后面异常处理和 Panic 一节的基础。

# **28.5 User TA 真正执行时，Kernel 到底做了什么？**

接下来研究整个生命周期最重要的一条路径：

```
tee_ta_invoke_command()
          |
          v
ts_ops->enter_invoke_cmd()
          |
          v
user_ta_enter()
          |
          v
thread_enter_user_mode()
          |
          v
User TA: __utee_entry()
          |
          v
TA_InvokeCommandEntryPoint()
          |
          v
Return to Secure Kernel
```

## **28.5.1 第一阶段：准备调用上下文**

在 `tee_ta_manager.c` 中，`tee_ta_invoke_command()` 需要完成：

1. 检查当前 Client 是否可以使用此 Session。
2. 验证请求参数是否满足安全要求。
3. 获得 TA Context 的执行权限。
4. 设置当前调用参数、Cancellation Timeout。
5. 通过 `ts_ops` 进入具体 TA。
6. 返回后检查 Panic，清理当前调用状态。

例如：

```
tee_ta_set_busy(ta_ctx);

/* 当前 TA 未 Panic 时才进入 */
sess->param = param;
set_invoke_timeout(sess, cancel_req_to);

res = ts_ctx->ops->enter_invoke_cmd(
    &sess->ts_sess, cmd);
```

上述代码仅演示成功路径中的关键操作，并非完整函数实现。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这里最重要的是：

**InvokeCommand 操作并不会重新创建整个&#x20;**`user_ta_ctx`**。**

它复用已有 Context，并建立一次临时的执行过程。

## **28.5.2 第二阶段：参数映射与当前 Session 切换**

在 `core/kernel/user_ta.c` 的 `user_ta_enter()` 中，有一段关键逻辑：

```
user_ta_enter()
    |
    +-- Check syscall recursion depth
    |
    +-- vm_map_param()
    |
    +-- ts_push_current_session()
    |
    +-- Prepare user stack / utee_params
    |
    +-- thread_enter_user_mode()
    |
    +-- Update output parameters
    |
    +-- vm_clean_param()
    |
    +-- ts_pop_current_session()
    |
    +-- Reset cancellation state
```

### **先看&#x20;**`vm_map_param()`

它将本次 Invoke 所需要的 Memory Reference 映射到目标 TA 的虚拟地址空间。

这里需要区分两种内存：

- **TA Private Memory：** 属于 TA Context，通常在多次 Invoke 之间持续存在。
- **Invocation Parameter Mapping：** 为本次调用临时建立，完成调用后需要清理。

在 `core/mm/vm.c` 中，这类参数映射通过 `VM_FLAG_EPHEMERAL` 标识，`vm_clean_param()` 清理相应的临时区域。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



为什么要区分？

假设 Client A 通过 Shared Memory 传入一个 Buffer。

当 InvokeCommand 完成以后：

- TA 自己的 Heap 不应该被释放。
- TA 的 Code/Data 映射不应该被销毁。
- 本次 Invoke 的临时参数映射应该被撤销。
- Shared Memory 的底层所有权应该遵守原来的 MOBJ/Client 生命周期。

因此：

**一次 Invocation 的结束，不等于 TA Address Space 的结束。**

这是一条非常关键的 Memory Lifetime Invariant。

### **再看&#x20;**`ts_push_current_session()`

它不仅仅是在 Thread 中保存一个 Session 指针。

4.11.0 中的 `ts_manager.c` 会更新当前 Thread 的 Session Stack，并通过 `update_current_ctx()` 确保正确的 User Context 和 MMU Mapping 被激活。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



例如：

```
Trusted Thread 0
    |
    +-- Current Session: TA-A
    |
    +-- TA-A invokes TA-B
    |        |
    |        +-- Push TA-B Session
    |        +-- Activate TA-B VM
    |        +-- Execute TA-B
    |        +-- Pop TA-B Session
    |
    +-- Restore TA-A VM
```

这也解释了为什么嵌套 TA 调用不一定需要另一个独立的 Trusted Thread。

内核可以在同一个执行链中切换当前 Trusted Service Context。

但这不是免费操作。

它涉及：

- 当前 Session Stack。
- 当前 TA 的 Virtual Address Space。
- Client Identity。
- Syscall Dispatch。
- 用户态 Stack 和 CPU Register。
- 嵌套调用深度与资源限制。

如果只保存 Session ID，而没有正确恢复 VM Context，就可能让 TA-A 在执行恢复后使用 TA-B 的映射。

这会变成严重的隔离错误。

## **28.5.3 第三阶段：**`thread_enter_user_mode()`

这是 Secure Kernel 与 User TA 的核心执行边界。

`user_ta_enter()` 实际调用时会传入：

- Entry Function 类型。
- Session Reference。
- User Parameter Pointer。
- Command ID。
- User Stack Pointer。
- User Entry Address。
- 目标执行模式。
- Panic 状态输出位置。

源码对应 `thread_enter_user_mode()`。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



简化执行流程如下：

```
Secure Kernel
    |
    | Prepare user arguments
    | Prepare user SP
    | Select user entry PC
    | Activate user context
    v
Architecture-specific transition
    |
    | Set CPU state / privilege
    | Set return PC and user SP
    | Apply appropriate user mapping
    v
User TA
    |
    | __utee_entry()
    | TA_InvokeCommandEntryPoint()
    |
    v
Return / Syscall Trap
    |
    | Restore kernel execution context
    v
Secure Kernel
```

对于 Armv8-A，经典 User TA 通常在 S-EL0 运行，而 OP-TEE Core 在 S-EL1。

对于 RISC-V，这种职责需要由目标平台的 TEE Domain/Privilege 设计来实现。

这里不能直接认定 RISC-V 上的某个 U-mode 执行路径与 Arm S-EL0 的隔离能力天然等价。必须验证实际特权级、PMP/SMMPT、页表和 Trap Delegation 的配置。

**Architecture-Neutral 的目标，是让上层生命周期管理不需要关心具体怎样进入 User Mode。**

### **一个值得深入思考的问题**

为什么 `thread_enter_user_mode()` 需要接收 Entry PC 和 User SP？

因为它执行的是一个明确的 Kernel → User Execution Transition。

但是为什么没有像 Linux `schedule()` 那样，通过 `task_struct` 自动选择下一个可运行任务？

因为 OP-TEE 的主要调用模型不同。

这里不是进行一次通用 OS 任务调度，而是由已存在的 Trusted Thread，主动进入指定 User TA Context 执行一个受控入口函数。

## **28.5.4 第四阶段：User TA Runtime 分发**

进入用户态后：

```
__utee_entry()
    |
    +-- OPEN_SESSION
    |       |
    |       v
    |   TA_OpenSessionEntryPoint()
    |
    +-- INVOKE_COMMAND
    |       |
    |       v
    |   TA_InvokeCommandEntryPoint()
    |
    +-- CLOSE_SESSION
            |
            v
        TA_CloseSessionEntryPoint()
```

在 `lib/libutee/user_ta_entry.c` 中，`__utee_entry()` 根据 `UTEE_ENTRY_FUNC_*` 进行分发。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这里的 User TA Entry Points 不是独立的 OS Thread Entry。

它们是一个 User TA Instance 在不同逻辑操作下的函数入口。

例如：

```
TEE_Result TA_InvokeCommandEntryPoint(
    void *session_ctx,
    uint32_t cmd_id,
    uint32_t param_types,
    TEE_Param params[4])
{
    /* TA application logic */
    return TEE_SUCCESS;
}
```

当函数返回时，User TA 不代表立即销毁。

User TA Runtime 把执行结果返回 Kernel，随后内核可以继续处理同一个 TA 的其他 Session/Invocation。

## **28.5.5 第五阶段：返回 Kernel，清理临时状态**

这是很容易被忽略的一步。

在 `user_ta_enter()` 返回路径中：

- 读取用户态输出参数。
- 移除临时参数映射。
- Pop 当前 Session。
- 恢复调用方的 Memory Context。
- 重置 Cancellation State。
- 将执行结果交还 TA Manager。

如果发生 TA Panic，还会将结果转化为 `TEE_ERROR_TARGET_DEAD`，由上一层管理 Context 的状态。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这一阶段有四个必须成立的不变量：

**Invariant A：** 当前 Thread 的 Session Stack 必须恢复到进入前的逻辑状态。

**Invariant B：** 当前 Invocation 的临时 Memory Mapping 不能泄漏到后续调用。

**Invariant C：** 当前调用的 Cancellation State 不能污染下一次调用。

**Invariant D：** 如果 TA 已经 Panic，后续代码不能继续把它当成正常实例执行。

# **28.6 Session、Context 与并发执行的关系**

现在分析一个复杂场景。

假设一个 Single Instance TA 同时接收多个 Client。

```
Client A ── Session A ──┐
                        ├── TA Context X
Client B ── Session B ──┘
```

两个 Session 都指向同一个 Context，但请求可能在不同 CPU 上并发到达。

OP-TEE 必须同时解决两个不同问题：

1. **Session Lifetime：** Session A 被关闭时，不能让 Session B 持有的 Context 消失。
2. **Execution Serialization：** 当两个请求同时进入一个 TA Context 时，不能破坏该实例的数据一致性。

## **28.6.1 Context&#x20;**`ref_count`**&#x20;和 Session&#x20;**`ref_count`

假设：

```
Context X:
    ref_count = 2

Session A:
    ref_count = 1

Session B:
    ref_count = 1
```

这是用于说明对象所有权的示例状态，不代表所有执行时刻的精确计数。

如果关闭 Session A：

```
Session A:
    Unlink
    Wait for outstanding references
    Free

Context X:
    ref_count: 2 -> 1
```

因为 Session B 仍然引用 Context X，所以 Context X 不能被释放。

关闭 Session B 后：

```
Context X:
    ref_count: 1 -> 0
```

这时才进入最终的 Context 保留或销毁决策。

这个例子说明：

**Context 的引用计数不是“当前有多少 Trusted Thread 正在执行它”。**

它首先属于 TA 实例的生命周期管理。

Session 本身还需要独立的引用和同步逻辑，才能防止正在进行的调用与 CloseSession 产生竞争。

## **28.6.2 Session Close 与 Invoke 并发**

假设同一个 Session 同时接收到：

```
Thread 0: InvokeCommand(Session A)

Thread 1: CloseSession(Session A)
```

如果内核直接允许两者执行：

```
Thread 0:
    sess = lookup(id)
    ...
    use(sess)

Thread 1:
    free(sess)
```

那么 Thread 0 可能在 `free(sess)` 后继续使用它。

这就是典型的 UAF。

4.11.0 中的 Session 管理通过 `tee_ta_get_session()`、`tee_ta_put_session()`、`tee_ta_unlink_session()` 和相应的 Reference/Condition Variable 机制控制这一问题。

特别是 `tee_ta_unlink_session()` 会先标记 `unlink`，唤醒等待者，等待相关 Session 引用退出，然后才从链表中摘除。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google+1



概念上可以理解为：

```
Session LIVE
     |
     | Close requested
     v
Session CLOSING
     |
     +-- Prevent new users
     |
     +-- Wait for existing users
     |
     v
Session UNLINKED
     |
     v
Session FREED
```

这里有一个通用的并发生命周期模式：

**先阻止新的使用者进入，再等待已有使用者退出，最后释放对象。**

单纯添加一个 Mutex 不一定足够，因为调用过程可能很长，甚至涉及 RPC 和等待。

## **28.6.3 TA Context 的&#x20;**`busy`**&#x20;机制**

OP-TEE 还有一个与 Session 独立的 TA Busy 机制。

在 `tee_ta_try_set_busy()` 中，内核会根据 Context Flags 选择处理方式。

4.11.0 中，`TA_FLAG_CONCURRENT` 的判断位于该函数入口附近；而 `ldelf` 返回的 User TA Flags 会由 Kernel 再次检查，明确拒绝将 `TA_FLAG_CONCURRENT` 用于普通 User TA。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google+1



因此，不能简单地因为 User TA 是 Multi-Session，就认为它支持两个 CPU 同时执行自己的 Entry Point。

**Multi-Session 与 Concurrent Execution 是两回事。**

例如：

```
Single Instance + Multi Session

Session A ────────┐
                  ├── Context X
Session B ────────┘

Invocation A: Running
Invocation B: Waiting / Rejected by deadlock policy
```

上游还实现了 Single Instance 相关的锁与 Deadlock Avoidance 逻辑。

这对嵌套调用尤其重要：

```
TA-A invokes TA-B
TA-B invokes TA-A
```

如果 TA-A 仍然占有自己的执行锁，而 TA-B 试图再次进入 TA-A，就可能形成循环等待。

在某些锁状态下，上游选择返回 `TEE_ERROR_BUSY`，而不是无限等待。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这一点提醒我们：

**任何为提高 TA 并发性能而修改&#x20;**`busy`**&#x20;机制的方案，都必须先证明嵌套调用与资源生命周期仍然正确。**

# **28.7 正常 Error、TA Panic 与 Kernel Panic**

这三种情况需要严格区分。

## **28.7.1 正常 API Error**

例如：

```
return TEE_ERROR_BAD_PARAMETERS;
```

表示 TA 正常执行并返回了一个错误结果。

通常：

- 当前调用结束。
- TA Context 仍然有效。
- 已建立的其他 Session 不一定受影响。
- 后续仍可继续调用。

正常业务错误不应该默认触发整个 TA 销毁。

## **28.7.2 TA Panic**

例如：

```
TEE_Panic(0x1234);
```

或者 TA 发生无法正常恢复的用户态异常。

典型结果是：

- 当前 User TA Execution 被终止。
- Context 标记为 Panicked。
- 调用者收到 `TEE_ERROR_TARGET_DEAD`。
- 不再正常调用该实例的用户态 Entry Point。
- 由 Manager 根据引用、Flags 和其他状态决定后续资源释放。

在 `user_ta_enter()` 中，`thread_enter_user_mode()` 返回后会检查 `utc->ta_ctx.panicked`，并将结果转换为 Target Dead。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



## **28.7.3 Kernel Panic**

Kernel Panic 则代表 Secure Kernel 自身遇到无法继续安全执行的错误。

例如：

- 关键内核状态不变量遭到破坏。
- 严重的内部引用或同步错误。
- 无法安全恢复的特权态异常。

Kernel Panic 与 User TA Panic 在故障隔离范围上存在根本差异。

**一个健壮的 TEE 必须努力把普通 User TA Fault 限制在目标 TA Instance 的故障域内，而不能因为用户程序崩溃就破坏整个 Secure Kernel。**

当然，这需要底层 Trap/Abort Handler、MMU、User Access 和 Kernel Cleanup 共同保证。

## **28.7.4 一个容易忽略的 4.11.0 特性：保留崩溃状态**

在当前版本的 `tee_ta_manager.c` 中，可以看到针对以下 Flag 组合的处理：

```
TA_FLAG_SINGLE_INSTANCE
TA_FLAG_INSTANCE_KEEP_ALIVE
TA_FLAG_INSTANCE_KEEP_CRASHED
```

当满足相关条件时，Kernel 可以保留已崩溃 TA 的 Context 记录，以维持其 Panicked 状态并阻止简单地重新创建实例。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这是一项值得研究的安全策略。

假设一个安全服务在连续遇到恶意输入时不断 Panic。

如果每次 Panic 后都立即允许创建一个全新实例：

```
Attack
  |
  v
TA Panic
  |
  v
TA Reload
  |
  v
Attack Again
```

那么攻击者可能持续诱导系统重新加载 TA，造成资源消耗、故障循环，或者反复触发特定的漏洞路径。

保留崩溃状态是一种不同的设计选择。

它的代价是：

- 该服务可能持续不可用。
- 系统需要明确恢复策略。
- 不能将所有 Panic 后的资源释放路径与普通实例销毁路径混为一谈。

因此本章需要建立：

**Panic Detection、Execution Revocation、Resource Reclamation 和 Recovery Policy 是四个不同问题。**

## **28.7.5&#x20;**`release_state()`**&#x20;为什么不同于&#x20;**`destroy()`**？**

`user_ta_ops` 中包含：

```
.release_state = user_ta_release_state,
.destroy       = user_ta_ctx_destroy,
```

两者最终都会涉及 User TA 资源，但语义不同。

`release_state()` 主要服务于已经 Panic、需要提前释放实例所持有资源的场景。

`destroy()` 则负责生命周期终止时的完整 Context 对象释放。

在当前实现中，`release_utc_state()` 可被用于这两条路径，而最终的 `free_utc()` 还会释放 `user_ta_ctx` 本身。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这意味着相关资源清理代码必须能够正确处理提前释放过状态的 Context。

例如，`vm_info_final()` 会检查 ASID 是否已经有效，并在释放后将其清零，避免同一个 VM Context 反复执行底层清理。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这是一个非常有代表性的设计要求：

**需要支持多阶段清理的内核模块，必须清楚区分“资源已经释放”和“对象存储本身已经释放”。**

否则，很容易出现 Double Free 或 UAF。

# **28.8 User TA 的销毁全过程**

现在研究生命周期的最后一个阶段。

很多工程师第一次阅读 OP-TEE 时，会认为：

```
CloseSession()
    |
    v
free(user_ta_ctx)
```

但真正的逻辑远比这复杂。

因为这里可能涉及：

- 多个 Client Session。
- 嵌套 TA Session。
- 尚未完成的 Invoke。
- TA Crypto State。
- Storage Object Handle。
- Virtual Memory Region。
- Page Table 与 ASID。
- Panic 后的部分清理。
- Keep Alive。

## **28.8.1 一次正常 CloseSession 的完整路径**

概念性调用链：

```
Client CloseSession
       |
       v
tee_ta_close_session()
       |
       +-- Lookup Session
       +-- Validate Client Identity
       |
       v
close_session()
       |
       +-- Acquire TA execution access
       |
       +-- enter_close_session()
       |       |
       |       v
       |   User TA Runtime
       |       |
       |       v
       |   TA_CloseSessionEntryPoint()
       |
       +-- destroy_session()
       |
       +-- Release TA execution access
       |
       +-- Decrement TA Context ref_count
       |
       +-- Keep Context or Destroy Context
```

与之对应的 Kernel 实现主要是 `tee_ta_close_session()`、`close_session()`、`destroy_session()` 和 `destroy_context()`。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google+1



注意：如果 TA 已经 Panic，或者存在为了避免死锁而无法安全进入 TA 的情况，并不保证每次 CloseSession 都会执行用户态的 `TA_CloseSessionEntryPoint()`。

这是异常路径与正常路径的重要区别。

## **28.8.2 User TA 的 Session Close 与 Instance Destroy 是两回事**

从 `lib/libutee/user_ta_entry.c` 可以看到：

```
entry_close_session()
       |
       v
TA_CloseSessionEntryPoint()
       |
       v
ta_header_remove_session()
       |
       +-- Other sessions remain
       |       |
       |       v
       |   Keep TA instance
       |
       +-- Last session removed
               |
               +-- Keep Alive?
               |       |
               |       +-- Yes: retain instance
               |       |
               |       +-- No: uninit_instance()
```

`uninit_instance()` 包含调用 `TA_DestroyEntryPoint()` 和 ELF Finalizer 的逻辑。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



这里有两种不同的释放动作：

**User TA Runtime 的销毁：** `TA_DestroyEntryPoint()`，允许 TA 执行自己的终止逻辑。

**Kernel Context 的销毁：** 回收 VM、对象句柄及 Kernel 管理的资源。

不能因为 User TA 已经执行了 Destroy Entry Point，就认为 Kernel 可以跳过底层资源回收。

同样，TA Panic 时不能依赖 `TA_DestroyEntryPoint()` 一定得到执行。

所以：

> User-level Cleanup 是正常生命周期的一部分，但 Kernel-level Reclamation 必须具备独立的可靠性。

## **28.8.3 Kernel 如何销毁 Context**

`destroy_context()` 会销毁 Context 级的同步对象，再通过 `ts_ops` 进入具体服务类型的销毁实现。

对于 User TA，最终会进入：

```
user_ta_ctx_destroy()
        |
        v
free_utc()
        |
        v
release_utc_state()
        |
        +-- Close outbound TA sessions
        |
        +-- Finalize VM
        |
        +-- Release crypto operation states
        |
        +-- Close object handles
        |
        +-- Close storage enumerators
        |
        v
free(utc)
```

这条清理路径可以直接在 4.11.0 的 `core/kernel/user_ta.c` 中找到。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



重点分析一下释放顺序。

### **先关闭 Outbound Sessions**

假设 TA-A 持有 TA-B 的 Session。

如果直接释放 TA-A Context，TA-B 可能仍然拥有一个由 TA-A 创建但无法再正确管理的 Session。

更复杂的情况：

```
TA-A
  |
  +-- Session to TA-B
  |        |
  |        +-- Session to TA-C
  |
  +-- Crypto Object
  +-- Storage Object
```

当 TA-A 销毁时，它可能会触发 TA-B 的 Close 逻辑，而 TA-B 又可能进一步触发其他服务调用。

因此，TA Context 清理不只是执行 `free()`。

它可能包含跨 TA 的操作及复杂的同步关系。

### **然后释放 VM**

在 `vm_info_final()` 中，内核需要：

- Flush Page Table Cache。
- 移除相关 Pager Region。
- 对 ASID 进行 TLB Invalidation。
- 释放 ASID。
- 解除剩余 VM Region 与底层 Memory Object 的关联。

这项操作的重要性不仅是回收内存。

**还必须确保旧 TA 的地址翻译状态不会在新的 Context 复用 ASID 或 Page Table 时继续有效。**

从安全角度看，如果释放了物理页，但硬件仍然保留可用的旧翻译，那么资源已经被重新分配，并不等于旧访问权限已经消失。

因此：

```
Memory Lifetime
       +
Translation Lifetime
       +
ASID Lifetime
```

必须保持一致。

上游 `vm_info_final()` 的确包含 Page Table、Pager、TLB 与 ASID 的清理处理。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



### **最后释放实例拥有的其他资源**

例如：

- Crypto Operation State。
- Persistent/Transient Object Handle。
- Storage Enumerator。
- `user_ta_ctx` 对象存储。

但要注意：

关闭一个 Storage Object Handle，通常不等于删除对应的 Persistent Storage Data。

**Handle Lifetime 和 Persistent Data Lifetime 是不同的概念。**

如果误将两者绑定，TA 一退出就删除其安全存储数据，会完全破坏 GlobalPlatform Persistent Object 的语义。

# **28.9 把整个生命周期整理为状态机**

前面我们已经研究了 Context 的创建、加载、执行和销毁。

现在将它们统一成一个逻辑状态机。

User TA Context Lifecycle

教学用逻辑状态机，不是上游源码中的枚举。实际实现使用 `is_initializing`、`busy`、`panicked`、`is_releasing`、引用计数和 TA Flags 共同编码状态；某些 Flag 组合允许保留 READY 或 PANICKED Context。

状态机背后有几个必须强调的原则。

### **28.9.1 State Transition 必须可证明**

例如：

```
INITIALIZING -> READY
```

必须建立在：

- VM 初始化成功。
- `ldelf` 成功。
- 必要的入口信息已经建立。
- TA Context Flags 已经过 Kernel 验证。
- 对等待者正确发布最终初始化状态。

这不只是简单地修改：

```
is_initializing = false;
```

而是确保该标志代表的全部条件已经成立。

### **28.9.2 RELEASING 不能产生新的使用者**

进入资源释放阶段以后：

- 不应该再建立新的正常执行引用。
- 现有调用必须按生命周期协议处理。
- 所有悬挂在其他资源中的引用必须被解除。
- 需要考虑已经在等待锁或 Condition Variable 的线程。

尤其在 SMP 系统中，对象从全局列表删除之前，其他 CPU 可能已经观察过它。

所以需要验证：

**从 Context 查找到成功获得稳定生命周期引用之间，是否存在没有同步保护的时间窗口？**

### **28.9.3 Context Destroy 不能先于使用者退出**

在一个实际实现中，不能仅通过：

```
if (ctx->ref_count == 0)
    free(ctx);
```

就认定安全。

还必须检查：

- 当前是否仍有正在执行的 Session？
- 是否有其他 Trusted Thread 正等待获得 Context？
- 是否有 RPC 请求尚未恢复？
- 是否存在嵌套调用链？
- 是否有 Kernel Worker 或设备异步操作引用 Context？

当前 OP-TEE 的 Session Refcount、Busy、Thread Execution Context 和资源所有权共同构成这一保证。

如果新增异步资源，原有的销毁条件未必仍然充分。

# **28.10 四个真实工业场景分析**

下面开始从 Maintainer 角度思考。

## **场景 A：TA 加载过程中 Out-of-Memory**

假设：

```
Allocate user_ta_ctx       SUCCESS
vm_info_init()             SUCCESS
ldelf_load_ldelf()         SUCCESS
ldelf_init_with_ldelf()    OOM
```

此时可能已经存在：

- `user_ta_ctx`。
- ASID。
- 多个 VM Region。
- `ldelf` Code/Data Mapping。
- `ldelf` Stack。
- 部分 TA Code/Data Mapping。

我们要回答：

**究竟谁负责回滚？**

不能仅靠 `ldelf_init_with_ldelf()` 自己释放所有资源，因为它未必知道所有 Context 级别的状态。

合理的设计是：

- Loader 可以清理自身局部资源。
- Context 创建流程负责整体失败回滚。
- VM 子系统负责实际内存映射及 Page Table 清理。
- Session Manager 负责撤销对这个失败 Context 的引用与注册状态。

4.11.0 的 Loader 源码也明确允许某些加载错误路径暂时留下部分映射，随后通过整体 Context 清理恢复。

[image](https://www.google.com/s2/favicons?domain=https://chromium.googlesource.com\&sz=32)

Git at Google



**设计原则：一个阶段拥有局部资源的清理责任；整个创建事务的管理者拥有失败回滚的最终责任。**

这与 Linux Driver Probe、VM Creation、Process Exec 的设计非常类似。

## **场景 B：TA-A 调用 TA-B，TA-B 发生 Panic**

```
Client
  |
  v
TA-A
  |
  +-- Open Session to TA-B
  |
  +-- Invoke TA-B
           |
           v
         PANIC
```

关键分析：

第一，TA-B 的 Context 进入 Panicked State。

第二，TA-A 的调用必须收到明确的错误结果，不能继续假设 TA-B 正常完成。

第三，TA-A 自己不应该自动被当成 Panicked TA。

第四，TA-B 的 Resource Cleanup 可能触发尚未结束的其他 Session 管理操作。

第五，TA-A 之后是否继续执行、重试或者关闭目标 Session，应该由对应调用语义和错误处理逻辑决定。

这里有一个安全问题：

如果 TA-B Panic 时，TA-A 先前传入了 Shared Memory，TA-A 能否立即释放这个 Buffer？

正确答案需要基于实际的参数映射和调用完成状态，而不能仅凭 `TEE_ERROR_TARGET_DEAD` 一个返回值判断。

必须证明：

- 内核已经退出 TA-B 的执行。
- 相关临时映射已经撤销。
- 任何使用该 Buffer 的异步操作都已停止或被正确隔离。
- 相关资源引用已经按协议释放。

这是 Runtime、VM、MOBJ 和异步硬件访问之间的典型交叉问题。

## **场景 C：同一个 Single Instance TA 被多个 CPU 同时打开**

假设：

```
CPU 0: OpenSession(UUID-X)
CPU 1: OpenSession(UUID-X)
CPU 2: OpenSession(UUID-X)
```

测试时故意让 TA Loading 很慢。

可能出现：

```
CPU 0: Context X initializing
CPU 1: Wait
CPU 2: Wait
```

CPU 0 初始化成功后，CPU 1 和 CPU 2 都被唤醒。

但它们不能简单地同时增加引用并进入 TA。

必须再次检查：

- TA 是否 Single Instance。
- 是否允许 Multi Session。
- Context 是否已经 Panic。
- 是否存在特殊保留/释放状态。
- 是否能够安全取得当前 Session 的执行权限。

这就是为什么 Context 初始化同步和 TA Busy 同步要分开设计。

它们解决的是不同的问题：

**Initialization Synchronization：** 保证对象完成构建后才能使用。

**Execution Synchronization：** 保证对象被使用时不会发生非法并发。

两个机制不能互相替代。

## **场景 D：引入异步 Crypto 操作以后如何销毁 TA？**

这是一个更具有开放性的架构问题。

假设原有 Crypto API 是同步的：

```
TA Invoke
   |
   v
Crypto Service
   |
   v
HW Crypto
   |
   v
Completion
   |
   v
Return
```

现在希望优化性能，增加：

```
Crypto Submit
    |
    v
Return immediately
    |
    v
HW DMA works asynchronously
```

这时 TA 可以在 DMA 尚未完成时执行：

```
CloseSession()
```

甚至发生：

```
TA Panic
```

原有 Context 生命周期协议是否依然正确？

不一定。

因为异步 DMA 可能还持有：

- TA Buffer 的物理地址。
- DMA Descriptor。
- Hardware Key Slot。
- Driver Request Context。
- Completion Callback 中的 TA/Session 指针。

原本由同步调用隐式保证的资源有效性，已经不复存在。

这种情况下，必须引入一个新的 **Asynchronous Operation Lifetime Model**。

例如：

```bash
TA Context
   |
   +-- Async Request
   |       |
   |       +-- MOBJ Reference
   |       +-- DMA Mapping
   |       +-- Driver State
   |       +-- Completion State
   |
   +-- Session
```

销毁时可以采用类似如下的协议：

```
Block new submissions
        |
        v
Cancel / Drain outstanding requests
        |
        v
Synchronize DMA completion / device access
        |
        v
Revoke DMA mapping
        |
        v
Release buffer references
        |
        v
Destroy TA Context
```

这里最重要的约束：

**只要设备还能够访问某块 Buffer，负责该访问的内存和权限状态就不能被错误地回收或重新分配。**

因此，改动一次 TA Runtime 生命周期实现，可能会涉及 DMA Driver、Memory Object、IOMMU/SMMPT、Interrupt 和 Power Management。

这就是为什么真正的 Core 修改不能只看一个 C 文件。

# **28.11 源码实验与 Debug Lab**

建议在上游支持的 Arm QEMU 环境先完成以下实验，再对照自己的 RISC-V 平台。

## **Lab 1 — 完整记录一个 User TA 的生命周期**

在 Debug 配置中，观察以下位置：

```bash
tee_ta_init_session()
tee_ta_init_user_ta_session()
tee_ta_complete_user_ta_session()
ldelf_load_ldelf()
ldelf_init_with_ldelf()
user_ta_enter()
thread_enter_user_mode()
release_utc_state()
user_ta_ctx_destroy()
```

可以使用 GDB，例如：

```bash
set pagination off

break tee_ta_open_session
break tee_ta_init_user_ta_session
break tee_ta_complete_user_ta_session
break user_ta_enter
break user_ta_ctx_destroy

continue
```

对于静态函数，符号是否可见取决于优化、LTO、Debug Symbols 等构建选项；必要时应按源码位置下断点。

每次记录：

```
CPU ID
Trusted Thread ID
Session ID
TA UUID
user_ta_ctx Address
tee_ta_ctx.ref_count
tee_ta_ctx.is_initializing
tee_ta_ctx.panicked
VM ASID
```

你的目标不是收集很多日志，而是验证：

**同一个 TA 在多次 Invoke 之间，哪些状态保持不变？哪些状态在每次 Invoke 前后变化？**

## **Lab 2 — 对比 Single Instance 与 Multi Instance**

编写一个简单 User TA，增加静态计数器：

```
static uint32_t counter;
```

让不同 Client 分别 OpenSession 和 InvokeCommand。

测试：

- 默认多实例模式。
- Single Instance 模式。
- Single Instance + Multi Session。
- Single Instance + Keep Alive。

观察不同 Session 是否共享同一个计数器，以及最后一个 Session 关闭后是否保留 Context。

这是理解 TA Context 和 Session 区别的最直观实验。

## **Lab 3 — TA Panic 与资源清理**

在 TA 的 InvokeCommand 中故意调用：

```
TEE_Panic(0x1234);
```

事先创建：

- 一个 Crypto Operation。
- 一个 Transient Object。
- 一个 Persistent Object Handle。
- 一个向其他 TA 打开的 Session。

之后检查：

- 返回 Result 和 Error Origin。
- 是否重新进入 User TA Entry Point。
- Context 是否仍在全局列表。
- VM 是否释放。
- 对外 Session 是否关闭。
- Object Handle 是否回收。
- 再次 OpenSession 的行为。

必须区分“Persistent Data 仍存在”与“Persistent Object Handle 仍被占用”。

## **Lab 4 — 并发 Open/Invoke/Close 压力测试**

设计多线程 CA：

```bash
Thread A: Open -> Invoke -> Close
Thread B: Open -> Close
Thread C: Open -> Invoke -> Invoke -> Close
Thread D: Repeatedly open and close
```

增加 TA 延迟、随机 Panic 和异常参数。

测试重点：

- 同一 UUID 的并发初始化。
- Context Reuse。
- Session Close 与 Invoke 竞争。
- Deadlock。
- Refcount 下溢。
- 资源释放后重用。

实验结果不应该只看是否产生 Crash，而要同时记录成功次数、错误类型、退出后残留 Context 数量，以及资源占用趋势。

# **28.12 本章核心不变量与修改影响矩阵**

建议把下面的内容作为 Chapter 28 的技术笔记长期保存。

| 不变量                | 必须保证的条件                               | 典型违反结果         |
| ------------------ | ------------------------------------- | -------------- |
| Initialization     | Context 被正常使用前必须完成加载与初始化条件检查          | 使用半初始化对象       |
| Session Ownership  | Session 只有在引用有效时才能访问                  | UAF            |
| Context Lifetime   | Context 存活时间覆盖所有合法引用                  | UAF、悬挂 Session |
| Execution State    | Panicked TA 不得继续正常执行                  | 错误状态复用         |
| User Mapping       | 当前执行的 User Mapping 必须匹配目标 Context     | 跨 TA 数据泄露      |
| Parameter Lifetime | Invocation 结束时临时映射必须按协议撤销             | 信息泄露、映射残留      |
| Cleanup            | 所有 Context-owned 资源必须按所有权协议释放         | 泄漏、Double Free |
| Identity           | 不允许通过错误的 Session 复用改变 Client Identity | 越权调用           |
| Concurrency        | Busy、Refcount、Lock 的同步协议必须完整          | Race、Deadlock  |
| Failure Atomicity  | 创建失败不得留下可正常使用的半成品实例                   | 资源泄漏、安全状态损坏    |

实际修改时，可以建立如下检查矩阵：

| 修改组件                                | 必须复查                                          |
| ----------------------------------- | --------------------------------------------- |
| `tee_ta_init_session()`             | Concurrent Open、Context Reuse、Failure Cleanup |
| `tee_ta_init_user_ta_session()`     | VM 初始化、全局注册、Refcount                          |
| `tee_ta_complete_user_ta_session()` | `ldelf` 失败、等待者唤醒、锁边界                          |
| `user_ta_enter()`                   | User Mapping、Session Stack、参数映射、Panic         |
| `tee_ta_invoke_command()`           | Busy、Cancellation、Error Origin                |
| `close_session()`                   | Session References、Nested Calls、Keep Alive    |
| `release_utc_state()`               | Outbound Sessions、VM、Crypto、Storage           |
| `vm_info_final()`                   | Page Table、TLB、ASID、MOBJ、Pager                |

到这里，本章的源码和架构内容已经串联完成。

# **28.13 Staff Engineer 级别面试题（12 题）**

这部分专门考察架构理解、推理、技术判断与问题解决能力。

我不会把问题设计成“某函数在哪里定义”或者“某个 Flag 是什么意思”。

每道题都尽量模拟真实工业研发环境：信息不完整、存在多个设计选项、有安全与性能冲突，也可能需要质疑题目给定的前提。

每题附上核心考核方向，避免把开放式问题变成固定模板答案。

## **Q1 — 重新设计一个支持真正并发执行的 User TA Runtime**

Architecture Design · Concurrency · Security · 难度 5/5

当前 OP-TEE 普通 User TA 不使用 PTA 的 `TA_FLAG_CONCURRENT` 执行模型。

假设产品要求：一个 Single Instance User TA 必须允许 16 个 CPU 并发执行 `TA_InvokeCommandEntryPoint()`，并共享部分 TA Global State。

你负责设计这一能力。

请回答：现有的 TA Context、Session、Thread、VM、libutee Runtime、TA Heap 和 User Stack，哪些可以保留不变，哪些必须重新设计？是否允许多个调用同时执行 `TA_CreateEntryPoint()`？各调用的 TLS/TCB、Session Context 和异常状态如何隔离？如果有一个线程发生 Panic，是否必须终止全部 16 个 Invocation？如何证明这个新方案不破坏 GP API 的语义？

**考核方向：** 不只是添加一个锁或取消 Busy 检查，而是重新定义执行上下文、用户态运行时可重入性、栈和 TLS 隔离、Panic Propagation 及 Context Lifetime。

## **Q2 — 只有 10 微秒的 UAF 窗口**

Race Reconstruction · Debugging · 难度 5/5

一个 Patch 将 `tee_ta_context_find()` 的调用移到了 `tee_ta_mutex` 之外，以减少 OpenSession 的锁竞争。

大部分测试正常，但压力测试中偶尔出现 User TA Context UAF。

请从两个 CPU 的执行顺序出发，构造一个完整的 Race Timeline，并解释为什么在读取指针后立即增加 Refcount 仍然不一定安全。

你会怎样修复？使用全局锁、RCU、Hazard Pointer、Per-Context Lock 或 Epoch-Based Reclamation，各自需要满足什么前提？在 OP-TEE 当前执行模型中，你倾向于哪种方案？

**考核方向：** Lookup-to-Reference 的原子性、对象内存回收、ABA、等待者处理与同步原语的实际适用性。

## **Q3 — TA Panic 后，到底应该回收还是保留？**

Fault Containment · Security Policy · 难度 5/5

某个安全支付 TA 是 Single Instance + Keep Alive。

它因为异常输入发生 Panic。

产品团队希望立即自动创建新的 TA 实例，以减少业务不可用时间；安全团队则要求保留崩溃状态，阻止自动重启。

请从 Security、Availability、Key State、Persistent Storage、Anti-Replay 和 Attack Surface 角度比较两种策略。

是否可以设计一种有条件的安全恢复协议？哪些状态可以重新初始化，哪些状态必须由硬件 Root of Trust 或外部可信管理组件确认？

**考核方向：** 不只是可用性和安全性的取舍，还要理解重启安全服务并不自动恢复其此前的事务、密钥和单调状态。

## **Q4 — TA CloseSession 为什么不能简单地等待所有操作完成？**

Deadlock · Nested Invocation · 难度 5/5

有两个 TA：

```
TA-A -> TA-B -> TA-A
```

某次执行中，TA-A 进入 TA-B 后，TA-B 尝试关闭或者重新打开 TA-A 的 Session。

与此同时，另一个 Client 正在关闭 TA-A 的原始 Session。

你会如何识别潜在的 Wait-For Graph？

为什么一个正确实现的 Mutex 和 Refcount 系统仍然可能 Deadlock？在什么情况下应该返回 Busy 而不是等待？如果要支持这种调用模式，需要怎样重新设计 Session 和 TA Context 锁的顺序？

**考核方向：** 资源锁依赖图、嵌套调用、可重入策略，以及在某些路径上拒绝操作是正确设计的一部分。

## **Q5 —&#x20;**`ldelf`**&#x20;初始化失败后，怎样证明没有资源泄漏？**

Failure Atomicity · Memory Management · 难度 4/5

你正在 Review 一个 Patch，它在 `ldelf` 初始化过程中增加了新的 Memory Region 和临时 Loader State。

Patch 作者表示所有错误路径都调用了 `free()`，因此不存在泄漏。

你是否接受？

请建立完整资源清单，覆盖 ASID、VM Region、Page Table、MOBJ、File Object、Pager State、Loaded Segment、Session 和全局 Context Registration。

你如何验证部分成功的初始化能安全回滚？哪些资源应该由 Loader 自己释放，哪些必须交给整个 Context Cleanup？

**考核方向：** Resource Ownership Graph、Destructor Correctness、Fault Injection、Partial Initialization 和可验证的清理顺序。

## **Q6 — TA Runtime 是否可以借鉴 Linux 的&#x20;**`fork()`**&#x20;与 Copy-on-Write？**

OS Architecture · Memory Isolation · 难度 5/5

为了降低多个实例使用同一 TA ELF 的内存开销，有人提出：

> 只加载一次 TA，然后通过类似 Linux `fork()` 的机制创建多个实例，采用 Copy-on-Write 管理数据。

请评估这个架构。

TA Code 是否已经具备某些共享能力？TA Data、Heap、TLS、Key Object、Session State、ASID 和 Storage Handles 应如何处理？是否真的需要引入完整 `fork()`？如果不同 TA 实例共享 Page Table 或 File-backed Page，如何保证 COW 的正确性与机密性？

**考核方向：** 区分 Code Sharing、Physical Page Sharing、Address Space Isolation 和 Process Cloning，不盲目移植 Linux 机制。

## **Q7 — 在 RISC-V 上实现 User TA Runtime，需要建立哪些硬件安全不变量？**

Cross-Architecture · Domain Isolation · 难度 5/5

假设 RISC-V SoC 使用 OpenSBI 和某种安全域切换机制承载 OP-TEE。

请设计 `thread_enter_user_mode()` 的架构 Backend。

不能仅列出需要保存的 GPR/CSR。

请分析：

- TA Virtual Address Space 的激活。
- U-mode/S-mode 与安全 Domain 的对应关系。
- Context Switch 期间的内存访问窗口。
- PMP/SMMPT/IOMMU 的安全配置。
- `satp`、TLB、ASID 的生命周期。
- Interrupt 与 Trap Delegation。
- FPU/Vector State。
- TA Panic 时安全状态恢复的正确性。

如果 Domain Switch 中途发生异常，你如何保证不会带着错误的内存访问权限返回 Normal World？

**考核方向：** 把 OS 生命周期与 CPU/SoC 安全状态作为一个整体证明，而不是只验证 CSR 设置。

## **Q8 — 异步 DMA 能否安全地持有 User TA 的 Buffer？**

DMA · MOBJ · Lifetime · 难度 5/5

你为 OP-TEE 增加一个异步 Hardware Crypto Backend。

Crypto 请求提交后立即返回，但 DMA 可能持续数毫秒。

在 DMA 完成之前发生：

```bash
CloseSession
   +
TA Panic
   +
Device Reset
```

如何保证 Buffer 不能被提前回收、重新分配或被其他 TA 访问？

请设计 Resource Lifetime Protocol，包括 MOBJ、DMA Mapping、Device Address Space、Session References、Request Cancellation、Completion 和 Error Recovery。

**考核方向：** CPU 访问权限与 DMA 访问权限的分离，异步请求所有权，以及撤销权限与资源回收的正确顺序。

## **Q9 — 如何证明 TA Context 的销毁过程具备可重入安全性？**

State Machine · Cleanup · 难度 5/5

`release_state()` 可能在 TA Panic 后先执行，而 `destroy()` 可能在最后一个 Session 关闭后再执行。

如果两者都触发某些共同 Cleanup 逻辑，如何证明没有 Double Free、重复 Unmap 或重复关闭 Handle？

请比较三种设计：

- Idempotent Destructor。
- 显式 Cleanup State Machine。
- Resource Ownership Transfer。

是否应该让所有 Cleanup Function 都天然幂等？这样做有哪些隐藏成本？

**考核方向：** 清理阶段的状态转换、幂等边界、锁顺序与资源所有权的可证明性。

## **Q10 — 一次看似无害的 Refcount 优化导致安全漏洞**

Patch Review · Security Engineering · 难度 5/5

为了降低 `tee_ta_mutex` 的竞争，你准备把 `tee_ta_ctx.ref_count` 改为原子变量，并移除部分全局锁。

Patch 编译通过，所有简单 Session Tests 也通过。

请作为 Maintainer 审查这个方案。

需要说明：原有 Mutex 除保护 Refcount 以外，还保护哪些关联状态？单独保证引用计数原子性，为什么不能自动保证 Context Lifetime？如何处理 `is_initializing`、`is_releasing`、全局列表操作和 Condition Variable？

你会要求 Patch 作者提供哪些形式化或半形式化的论证、压力测试及跨架构验证？

**考核方向：** Atomicity 不等于完整的生命周期同步；重点应放在对象状态的联合一致性。

## **Q11 — 如果每次 Invoke 都重新创建 TA Context，会怎样？**

Architecture Trade-off · GP Semantics · 难度 4/5

某个团队为了追求“无状态安全”，提出：

> 每次 `InvokeCommand()` 都重新加载 TA，执行命令后立即销毁，避免 TA 内部状态残留。

请判断这种设计能否直接兼容现有 OP-TEE/GP 模型。

如果不能，究竟违反了哪些语义？Session Context、Crypto Operation State、Transient Object、Persistent Object Handle、TA Global State 和 Keep Alive 会受到什么影响？

是否可以定义一个新的 Stateless TA Service Model，在不破坏现有 ABI 的情况下提供类似能力？

**考核方向：** 不只是讨论性能损耗，还需要讨论应用状态、接口契约与服务模型的可演化性。

## **Q12 — 如何证明一个 TA Runtime Patch 不会破坏整个 OP-TEE？**

Maintainer Challenge · Verification Strategy · 难度 5/5

假设你负责 Review 一个大型 Patch：

> 将 User TA Context 的部分初始化和销毁逻辑移动到一个新的 Generic Trusted Service Lifecycle Framework 中，以便 User TA、Secure Partition 和 PTA 共享。

作者提交了 1,500 行代码，但只附带了几个基本功能测试。

请提出一份完整的 Review Plan。

要求覆盖：设计边界、对象类型、多态接口、生命周期状态、锁依赖、Reference Count、Error Origin、Panic、Memory Mapping、性能、跨架构兼容、Configuration Matrix、Fault Injection 和 Regression Tests。

最后请回答：

**在什么情况下，即使 Patch 功能正确、测试全部通过，你仍然会拒绝合并？**

**考核方向：** 是否具备真正的 Core Maintainer 思维：不仅审查当前实现，还能判断新的抽象是否使未来维护更困难、攻击面更大或者安全契约更模糊。

## **面试评分建议**

这 12 题不建议按照是否给出某个预设架构方案来判分。

我更建议采用下面的评分标准：

| 维度      | 权重  | 重点                                     |
| ------- | --- | -------------------------------------- |
| 问题建模    | 20% | 是否正确区分对象、状态、资源和信任边界                    |
| 架构推理    | 25% | 能否从设计约束推导方案，而不是套用固定模式                  |
| 并发与失败分析 | 20% | 是否能构造 Race、Deadlock、Partial Failure 场景 |
| 安全不变量   | 20% | 是否明确哪些条件绝对不能破坏                         |
| 验证与技术权衡 | 15% | 是否提出可重复、可证伪的验证方法                       |

其中，我尤其看重回答者能否主动指出题目里隐含的错误前提。

例如：

- “使用 Atomic Refcount 就解决了生命周期竞争。”
- “TA Panic 后所有资源都会自动释放。”
- “Multi Session 就意味着 Multi Thread Concurrent Execution。”
- “Session Close 后所有 Shared Memory 都可以立即释放。”
- “Context 从全局链表摘除就意味着没有其他引用。”

能够识别这些前提并构造反例，比复述任何一个函数调用顺序都更有价值。

# **Chapter 28 总结**

本章最需要建立的，不是一组函数名，而是以下四个认知。

**第一，Context、Session 和 Thread 分别维护不同的生命周期。**

它们可以相互关联，但不能互相替代。

**第二，User TA 的加载、实例初始化、执行和销毁是分阶段的。**

每个阶段拥有不同的失败恢复要求，也需要不同的完成状态。

**第三，Panic 与正常退出不是同一条生命周期路径。**

TA Panic 必须终止不安全的执行，而资源释放可能受到 Session Reference、Keep Alive、保留崩溃状态及其他约束影响。

**第四，资源的所有权比释放函数本身更重要。**

只知道哪里调用 `free()`，无法证明一个系统的生命周期正确。必须知道对象何时可见、谁能使用、什么条件下失效，以及所有使用者退出后才允许进行哪些回收。

最后，我建议将这条分析链作为 Chapter 28 的核心复习目标：

```bash
TA Context Allocation
    |
    v
Global Registration
    |
    v
ldelf / VM Initialization
    |
    v
TA_CreateEntryPoint
    |
    v
Session Open
    |
    v
Invoke / Syscall / Nested Session
    |
    +---- Normal Return
    |          |
    |          v
    |     Session Close
    |
    +---- TA Panic
               |
               v
          Execution Revoked
               |
               v
        Resource Cleanup Policy
               |
               v
       Context Retain / Destroy
```

如果能在阅读 4.11.0 源码时，对这条路径的每一个节点解释清楚 **Ownership、State Transition、Locking、Failure Handling 和 Security Invariant**，就意味着你不再只是会使用或移植 OP-TEE，而是真正开始掌握它的 Core Runtime 设计。

这也正是 Chapter 28 的最终学习目标。
