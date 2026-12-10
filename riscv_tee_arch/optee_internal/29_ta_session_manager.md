# **Chapter 29 — OP-TEE TA Session Manager 与并发调用语义**

OP-TEE OS Internals · Advanced / Staff Engineer Level

**源码基线：** OP-TEE OS 4.11.0\
**核心源码：** `core/kernel/tee_ta_manager.c`\
**关联模块：** `ts_manager`、`user_ta`、`pseudo_ta`、`thread`、`ldelf`、`tee_svc`

本章要解决一个很重要的架构问题：

> 当多个 Normal World Client 或 User TA 同时访问一个 Trusted Application 时，OP-TEE 如何决定创建多少 TA Instance、多少 Session、使用哪些 Trusted Thread，以及如何保证资源所有权、调用顺序和并发安全？

这不仅是 TA 生命周期问题，实际上涉及 OS 中四种非常基础的机制：

- Object Lifetime Management
- Resource Ownership & Reference Counting
- Concurrency Control & Deadlock Avoidance
- Isolation & Security Context Propagation

本章按照 OP-TEE 4.11.0 的实际源码展开，重点区分 **已实现的行为、GlobalPlatform 语义和潜在的架构设计方案**。

## **本章学习目标**

完成本章后，需要具备以下能力：

1. 准确区分 TA Context、TA Session 和 Trusted Thread。
2. 理解 TA Flags 如何决定 Instance 和 Session 的关系。
3. 从源码追踪 OpenSession、InvokeCommand、CloseSession。
4. 理解 `tee_ta_mutex`、`busy`、Session Lock、Reference Count 的不同职责。
5. 能够解释同一 TA 的并发调用为什么通常被串行化。
6. 理解 Cancel、Timeout、Panic 对 Session 生命周期的影响。
7. 能够分析 TA-to-TA 嵌套调用产生的复杂死锁。
8. 能够设计 TA Manager 修改的影响分析及回归测试。

# **29.1 从 OS 架构角度重新理解 Session**

先从一个常见场景开始。

假设 Linux 中运行两个 Client Application：

```
CA-A: Secure Payment Application
CA-B: Device Authentication Application
```

它们同时访问同一个 Trusted Application：

```
TA: Secure Key Service
UUID = X
```

两个 CA 的调用分别是：

```
TEEC_OpenSession(..., UUID_X, ...);
TEEC_InvokeCommand(...);
```

直觉上很容易形成以下理解：

```
CA-A
  -> TA-A

CA-B
  -> TA-B
```

但这并不一定正确。

OP-TEE 可以让两个 Client 使用不同 Session，却共享同一个 TA Instance。

更重要的是，**Session 不是 TA Instance，TA Instance 也不是 Trusted Thread**。

这是本章首先必须建立的心智模型。

## **29.1.1 三类对象分别解决什么问题？**

TA Instance、Session、Thread 关系

**Client A**

Session S1

**Client B**

Session S2

Session references

**TA Context X**

Loaded Image · User VA · Heap · Global State

Session S1 State

Client A

Session S2 State

Client B

Execution is mediated by TA Manager

Trusted Thread T0

Execution context

Trusted Thread T1

Execution context

示意为 Single Instance + Multi Session 的场景。底部线程不代表两个 Session 必须并行进入同一个 TA，默认并发策略仍可能串行化访问。

### **TA Context：解决程序实例的问题**

TA Context 描述一个已加载或已建立的 TA 实例，包括运行环境、地址空间、程序状态及生命周期管理。

它在概念上更接近 Linux 的 Process Context。

但它不是完整的 Linux `task_struct`，也不拥有独立的通用 CPU 调度模型。

### **TA Session：解决客户端关系的问题**

Session 描述一个 Client 与 TA 之间的逻辑连接。

它需要保存：

- Session ID
- Client Identity
- Session 所属 TA Context
- 当前 Operation 的取消状态
- Session 的引用和并发访问状态
- 调用参数以及错误信息
- TA 私有的 Per-Session State

Session 在概念上更接近一个由内核管理的 Service Connection。

### **Trusted Thread：解决请求在哪里执行的问题**

Trusted Thread 提供内核执行上下文和栈，承载进入 Secure World 的调用。

在支持多线程的 OP-TEE 配置中，多个 Trusted Thread 可以服务不同的 TA Session。

一个 Session 也可以在先后两次调用中由不同的 Trusted Thread 执行。

因此：

\\[ \text{TA Context}\neq\text{TA Session}\neq\text{Trusted Thread} \\]

这三个对象具有不同的创建时机、引用关系与释放条件。

## **29.1.2 为什么不直接给每个 Client 创建一个 TA Instance？**

如果像普通 Linux Process 一样，给每个 Client 创建一个独立 TA 实例，当然容易理解。

但存在明显代价：

**第一，内存开销。** 每个 TA Instance 可能需要独立代码映射、Heap、Stack、页表及运行时元数据。

**第二，安全状态共享。** 例如 Key Management TA 可能需要所有 Client 访问同一个受管理的安全服务状态。

**第三，初始化成本。** TA 的加载、认证、Relocation、初始化可能相对昂贵。

**第四，资源独占需求。** 某些 TA 绑定特定安全硬件资源，不能任意复制状态。

因此 GlobalPlatform 和 OP-TEE 都允许根据 TA 属性选择多实例或单实例模型。默认多实例模型和 Single Instance / Multi Session 的组合具有不同语义。

[image](https://www.google.com/s2/favicons?domain=https://globalplatform.org\&sz=32)

globalplatform.org+1



从架构设计角度看：

**Instance 是资源与地址空间的共享边界；Session 是客户身份与会话状态的隔离边界；Thread 是执行边界。**

不要把这三种边界混在一起。

# **29.2 从源码认识 TA Manager 的核心对象**

本章重点关注以下文件：

| 文件                                     | 职责                                |
| -------------------------------------- | --------------------------------- |
| `core/kernel/tee_ta_manager.c`         | Session 生命周期、Context 复用、并发控制      |
| `core/include/kernel/tee_ta_manager.h` | `tee_ta_ctx`、`tee_ta_session` 等定义 |
| `core/kernel/ts_manager.c`             | 通用 Trusted Service Session 栈      |
| `core/tee/user_ta.c`                   | User TA 加载与执行后端                   |
| `core/kernel/pseudo_ta.c`              | PTA 的实例和 Entry Point              |
| `core/tee/entry_std.c`                 | 标准调用进入 TA Manager 的路径             |
| `lib/libutee/include/user_ta_header.h` | TA Flags 和 TA 属性                  |

可以直接查看 [OP-TEE 4.11.0：tee_ta_manager.c](https://github.com/OP-TEE/optee_os/blob/4.11.0/core/kernel/tee_ta_manager.c?utm_source=chatgpt.com)。

## **29.2.1&#x20;**`struct tee_ta_ctx`

上游结构体中最需要关注的字段如下：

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

这是一段对应 4.11.0 结构布局的源码摘录。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



逐项理解：

| 字段                | 作用                                        |
| ----------------- | ----------------------------------------- |
| `flags`           | Instance、Multi Session、Keep Alive 等 TA 属性 |
| `ts_ctx`          | Trusted Service 通用上下文                     |
| `ref_count`       | 当前 TA Context 被多少个 Session 引用             |
| `busy`            | 控制不允许并发进入的 Context                        |
| `panicked`        | 标记 TA 实例已发生 Panic                         |
| `is_initializing` | 标记初始化尚未完成                                 |
| `is_releasing`    | 标记 Context 正在释放                           |
| `busy_cv`         | 等待 TA Context 可进入的条件变量                    |

其中最重要的是：

`ref_count`**&#x20;负责对象生命周期，**`busy`**&#x20;负责执行互斥。**

这是两个完全不同的概念。

假设一个 TA Context：

```
ctx->ref_count = 3
ctx->busy      = true
```

表示三个 Session 引用了该 TA Context，而这个 Context 正处于不允许其他调用进入的 Busy 状态。

这并不代表有三个线程同时运行该 TA。

同样：

```
ctx->ref_count = 0
ctx->busy      = false
```

也不意味着 Context 必须已经被释放。对于启用 Keep Alive 的单实例 TA，它仍然可以存在。

## **29.2.2&#x20;**`struct tee_ta_session`

4.11.0 中的重要字段包括：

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

特别注意：Session 自己也有 `ref_count`，但它和 TA Context 的 `ref_count` 不是同一个引用计数。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



需要建立以下区分：

|        | TA Context `ref_count`      | Session `ref_count`              |
| ------ | --------------------------- | -------------------------------- |
| 保护对象   | TA Context                  | Session 对象                       |
| 表达关系   | 活跃 Session 对 Context 的引用    | 正在访问 Session 的内核执行路径             |
| 主要用途   | 确定 Context 能否被销毁            | 防止 Session 被并发访问者提前释放            |
| 配套机制   | Context Lifecycle、Busy      | `lock_thread`、`unlink`、`refc_cv` |
| 归零后的行为 | 结合 Keep Alive、Panic 等条件判断释放 | 必须遵守 Session Unlink/Destroy 协议   |

这里的一个典型错误是：

> 既然 `ctx->ref_count` 已经存在，为什么 Session 自身还要拥有 Reference Count？

原因是存在两类并发问题：

- **Context 生命周期问题：** 最后一个 Session 关闭时，整个 TA Instance 能否销毁？
- **Session 生命周期问题：** 一个 Session 正在 Invoke，另一个路径同时 Close，怎样保证 Session 结构体不会提前 `free()`？

单一 Reference Count 无法同时清楚描述这两种关系。

## **29.2.3 通用&#x20;**`ts_ctx`**&#x20;和&#x20;**`ts_session`

你会注意到两个嵌入式成员：

```
struct ts_ctx ts_ctx;
struct ts_session ts_sess;
```

这里的 TS 指 Trusted Service。

OP-TEE 把一些通用操作抽象到 `ts_ctx` 和 `ts_session`：

```
Trusted Service Abstraction
           |
           +-- User TA
           |
           +-- Pseudo TA
           |
           +-- Other supported secure services
```

这种设计让 TA Manager 可以通过 Operations 接口执行不同服务：

```
ts_ctx->ops->enter_open_session(...);
ts_ctx->ops->enter_invoke_cmd(...);
ts_ctx->ops->enter_close_session(...);
```

这里列出的是关键函数调用形式，具体 Operations Signature 应以相应版本的 `ts_manager.h` 为准。

这一层抽象非常重要。

**TA Manager 负责通用的 Session/Context 生命周期策略，具体如何进入 User TA、PTA 或其他受支持的 Trusted Service，由相应的 Backend 完成。**

因此，当我们修改 Session Manager 时，不能只验证 User TA，也需要检查 PTA 等后端。

# **29.3 TA Flags 如何决定 Instance 与 Session 的关系**

这是 Session Manager 的核心策略。

先给出完整的配置矩阵，然后再从源码分析。

## **29.3.1 三个主要 TA Flags**

```
#define TA_FLAG_SINGLE_INSTANCE      BIT32(2)
#define TA_FLAG_MULTI_SESSION        BIT32(3)
#define TA_FLAG_INSTANCE_KEEP_ALIVE  BIT32(4)
```

这三个标志决定：

- 是否复用 TA Instance；
- 一个 Instance 是否允许多个 Session；
- 最后一个 Session 关闭后，Instance 是否继续存在。

请注意，三个标志的意义并不是完全独立的。

`MULTI_SESSION` 和 `KEEP_ALIVE` 只有放在 Single Instance 语境下，才具有我们这里讨论的实际生命周期意义。

## **29.3.2 四种典型模式**

| Single Instance | Multi Session | Keep Alive | 行为                                |
| --------------- | ------------- | ---------- | --------------------------------- |
| 0               | 0             | 0          | 每个 Session 建立独立 Instance          |
| 1               | 0             | 0          | 同一 UUID 同时仅允许一个 Session；关闭后销毁     |
| 1               | 1             | 0          | 多个 Session 共享同一 Instance；最后关闭后销毁  |
| 1               | 1             | 1          | 多个 Session 共享同一 Instance；最后关闭后仍保留 |

还有一个有意义的组合：`SINGLE_INSTANCE=1, MULTI_SESSION=0, KEEP_ALIVE=1`。此时最多一个活跃 Session，但 Context 可以跨 Session 复用。

官方 TA 属性文档与 4.11.0 的 Manager 实现均支持上述基本语义。

[image](https://www.google.com/s2/favicons?domain=https://optee.readthedocs.io\&sz=32)

OP-TEE documentation documentation+2



## **29.3.3 通过模拟观察不同配置**

TA Instance 模型交互示意

Multi Instance

Single Instance + Single Session

Single Instance + Multi Session

Single Instance + Multi Session + Keep Alive

TA UUID = X

实例数：1

Context 1

S1

S2

S3

三个 Session 引用同一个 Context；它们可以有不同的 Per-Session State，但共享 TA 全局状态。

全部 Session 关闭之后

最后一个 Session 关闭后，Context 被销毁。

这里要强调一个经常被忽略的区别：

`MULTI_SESSION`**&#x20;允许多个 Session 存在，并不自动意味着允许多个 CPU 同时执行同一个 TA Instance。**

这是两个独立的并发维度。

## **29.3.4 从源码验证复用策略**

看 `tee_ta_init_session_with_context()`。

它首先根据 UUID 搜索已有 TA Context：

```
ctx = tee_ta_context_find(uuid);
```

如果发现 Context 正在初始化：

```
if (ctx->is_initializing)
    condvar_wait(&tee_ta_init_cv, &tee_ta_mutex);
```

等待后重新查找 Context，而不是无条件继续使用原来的指针。

为什么？

因为等待期间 Mutex 被释放，其他 Thread 可能完成初始化，也可能因为失败而移除并释放对应的 Context。

继续使用旧指针会存在 Use-After-Free 风险。

接着，源码根据 Flags 决定是否复用：

```
if ((ctx->flags & TA_FLAG_SINGLE_INSTANCE) == 0)
    return TEE_ERROR_ITEM_NOT_FOUND;

if (!(ctx->flags & TA_FLAG_MULTI_SESSION) &&
    ctx->ref_count)
    return TEE_ERROR_BUSY;

ctx->ref_count++;
s->ts_sess.ctx = &ctx->ts_ctx;
```

这是经过删减的主要判断逻辑。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



注意第一个 `TEE_ERROR_ITEM_NOT_FOUND`：

它不一定表示磁盘上没有这个 TA。

在这里，它还表示：

> 找不到一个适合复用的现有 TA Context，调用方应该继续创建新的 Instance。

这体现了一种常见的 OS 内部接口设计：使用“未找到可复用对象”表达继续走创建路径。

阅读源码时必须结合函数的调用上下文，不能仅根据错误码名称理解其意义。

# **29.4 OpenSession：从 Linux 请求到 TA Session 创建**

这一节完整追踪：

```
TEEC_OpenSession()
```

## **29.4.1 先建立调用链**

```
Normal World
============

CA
  |
  +-- TEEC_OpenSession()
        |
        +-- Linux TEE ioctl
              |
              +-- Linux OP-TEE Driver
                    |
                    +-- OPTEE_MSG_CMD_OPEN_SESSION
                          |
                          v

Secure World
============

entry_open_session()
  |
  +-- get_open_session_meta()
  |
  +-- copy_in_params()
  |
  +-- tee_ta_open_session()
        |
        +-- tee_ta_init_session()
        |     |
        |     +-- Allocate Session
        |     +-- Generate Session ID
        |     +-- Insert into open_sessions
        |     |
        |     +-- Find reusable Context
        |     |
        |     +-- Otherwise initialize
        |           appropriate service
        |
        +-- check_params()
        |
        +-- tee_ta_try_set_busy()
        |
        +-- ts_ctx->ops->enter_open_session()
        |
        +-- tee_ta_clear_busy()
        |
        +-- return Session ID
```

在 4.11.0 的标准入口中，`entry_open_session()` 负责解析 UUID、Client Identity、请求参数，然后调用 `tee_ta_open_session()`。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



**要点：Session Manager 不直接信任 Linux 传来的消息结构，而是由 Entry Layer 先完成基础解析与转换。**

## **29.4.2 第一步：Session 对象的创建**

进入：

```
tee_ta_init_session()
```

关键初始化如下：

```
s = calloc(1, sizeof(*s));

s->cancel_mask = true;
condvar_init(&s->refc_cv);
condvar_init(&s->lock_cv);

s->lock_thread = thread_get_id();
s->ref_count = 1;
```

这里有一个容易误解的地方：

**Session 初始化时&#x20;**`ref_count=1`**，并不是说已经有一个外部 Client 正在执行 Invoke。**

这是创建路径为自身取得的初始引用及独占访问状态。

初始化完成后，创建路径需要正确释放这个临时持有状态，使之后的 Invoke 能安全获取 Session。

然后生成 Session ID：

```
s->id = new_session_id(open_sessions);
```

OP-TEE 在对应 Session List 中避免 ID 冲突，并且规定 ID 0 无效。

接着插入 Session List：

```
TAILQ_INSERT_TAIL(open_sessions, s, link);
```

这段操作处于 `tee_ta_mutex` 保护之下。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## **29.4.3 第二步：找到已有 Context 或创建新 Context**

4.11.0 的主要查找顺序是：

```
Already Loaded Context
          |
          | Not reusable / Not found
          v
Standalone MM / Secure Partition path
          |
          v
Pseudo TA
          |
          v
User TA
```

这里需要注意：

- 这是 Manager 的服务查找顺序，并非说每次都执行四种服务。
- User TA 路径才会触发对应的 User TA Loading。
- 如果已有 Single Instance Context 正在初始化，可能先等待。
- 如果某个服务返回明确错误，而不是 `ITEM_NOT_FOUND`，通常不会继续尝试其他后端。

对于 User TA：

```
tee_ta_init_user_ta_session(uuid, s);
tee_ta_complete_user_ta_session(s);
```

两个阶段被有意分开。

第一个阶段建立 Context 并登记到全局 Context List；第二个阶段执行更重的加载初始化操作。

在 User TA Backend 中，这种拆分还允许在不持有 `tee_ta_mutex` 的情况下分配页表并调用 `ldelf`。源码明确说明，持有此 Mutex 进行页表分配可能导致死锁。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这是一个非常值得学习的设计。

**不要因为初始化需要保护共享对象，就把整个初始化过程放在一个大锁里。**

正确做法通常是：

1. 在锁内建立可识别的初始化中状态。
2. 发布受保护的对象引用。
3. 释放锁，完成可能阻塞的工作。
4. 再次获取锁，发布最终初始化结果。
5. 唤醒等待者。

但这种设计必须证明：等待者不会使用未完成初始化的对象，也不会在失败后使用已经释放的对象。

## **29.4.4 第三步：执行 TA Open Entry Point**

成功得到 Context 后：

```
s->clnt_id = *clnt_id;
s->param = param;

set_invoke_timeout(s, cancel_req_to);

res = ts_ctx->ops->enter_open_session(&s->ts_sess);
```

对 User TA 而言，最终进入相应用户态执行路径，调用：

```
TEE_Result TA_OpenSessionEntryPoint(
    uint32_t param_types,
    TEE_Param params[4],
    void **session_context);
```

User TA 可以在这里分配 Per-Session State：

```
struct my_session {
    uint32_t access_level;
    uint64_t request_counter;
};
```

并把指针保存在：

```
*session_context = my_session;
```

这份 Per-Session State 属于 TA 应用层，不等于内核的 `struct tee_ta_session`。

因此可以得到这样的内存关系：

```
OP-TEE Kernel Memory

  tee_ta_session
      |
      +-- Session ID
      +-- Client Identity
      +-- TS Context Pointer
      +-- Cancellation State
      +-- Locking / Lifetime State


User TA Memory

  TA Global Variables
      |
      +-- Shared Instance State

  my_session_A
      |
      +-- Per-Session State A

  my_session_B
      |
      +-- Per-Session State B
```

两个 Session 的 Per-Session State 可以独立，但它们仍可能共享 TA 全局变量。

这意味着 Session Isolation 与 Address Space Isolation 不是同一个性质。

# **29.5 InvokeCommand：一次命令执行的完整状态变化**

Session 创建之后，Client 开始发起 Invoke。

假设：

```
TEEC_InvokeCommand(&session, CMD_SIGN, ...);
```

Secure World 的主要路径是：

```
entry_invoke_command()
    |
    +-- copy_in_params()
    |
    +-- tee_ta_get_session(id, true, ...)
    |
    +-- tee_ta_invoke_command()
    |     |
    |     +-- check_client()
    |     +-- check_params()
    |     +-- tee_ta_set_busy(ctx)
    |     +-- setup cancellation timeout
    |     |
    |     +-- enter_invoke_cmd()
    |     |
    |     +-- handle panic if needed
    |     +-- tee_ta_clear_busy(ctx)
    |
    +-- tee_ta_put_session()
    |
    +-- copy_out_param()
```

这条路径直接对应 4.11.0 的 `entry_std.c` 和 `tee_ta_manager.c`。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **29.5.1 为什么 Invoke 前要检查 Client Identity？**

在 `tee_ta_invoke_command()` 中首先执行：

```
if (check_client(sess, clnt_id) != TEE_SUCCESS)
    return TEE_ERROR_BAD_PARAMETERS;
```

内核需要阻止无权的调用方使用其他 Client 的 Session。

但是权限检查不能简单地理解成“把 Session ID 与 Linux PID 绑定”。

OP-TEE 的 `check_client()` 区分了：

- `KERN_IDENTITY`：内部内核管理路径。
- `NSAPP_IDENTITY`：Normal World 发起的请求。
- 显式 `TEE_Identity`：需要匹配 Session 原始 Client 身份的调用方，例如 TA-to-TA 路径。

对于来自 Normal World 的路径，源码特别防止其劫持标记为 `TEE_LOGIN_TRUSTED_APP` 的内部 Session。

这层检查并不代表 Normal World 的每个进程都靠 `check_client()` 独立认证；Session Handle 的可访问范围还依赖 Normal World Driver Context、内核 Session List 及入口层的约束。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



因此审查 Session Security 时，必须把 Linux Driver 和 Secure Kernel 一起分析。

## **29.5.2 为什么需要两个互斥层次？**

假设两个 Linux Thread 同时执行：

```
Thread A -> Session S1 -> TA X
Thread B -> Session S2 -> TA X
```

如果 `S1` 与 `S2` 指向同一个 Context：

```
S1.ctx == S2.ctx
```

单独锁住 Session S1，并不能阻止 S2 进入共享的 TA Context。

所以要区分：

**Session Lock：**

保护同一个 Session 不被多条操作路径不安全地并发使用，并确保 Close 能等待正在引用 Session 的操作结束。

**TA Context Busy：**

控制多个 Session 是否可以同时进入同一个 TA Instance。

这就是 `tee_ta_get_session(..., true, ...)` 和 `tee_ta_set_busy(ctx)` 同时存在的原因。

接下来我们深入这两套机制。

# **29.6 并发控制：Session Lock、Context Busy 与全局锁**

这是本章最重要的源码分析部分。

## **29.6.1&#x20;**`tee_ta_mutex`**&#x20;到底保护什么？**

在 `tee_ta_manager.c` 中：

```
struct mutex tee_ta_mutex = MUTEX_INITIALIZER;
```

它用于保护 TA Manager 中多个共享数据结构和状态，例如：

- 已加载 Context 的全局链表 `tee_ctxes`；
- Session List 的查找、插入和删除；
- Session 的引用计数与独占访问状态；
- Context 的初始化、释放和 Busy 状态转换；
- 相应 Condition Variable 的等待条件。

但它**不是用于保护整个 TA 执行过程的锁**。

假设某次 TA Invoke 需要调用 Secure Storage，最终触发 RPC：

```
TA Invoke
    |
    +-- Storage API
           |
           +-- RPC to Normal World
                  |
                  +-- Linux Filesystem
```

如果始终持有 `tee_ta_mutex`，其他 Thread 可能无法访问 Session Manager，甚至由于后续服务的反向依赖形成死锁。

正确的原则是：

> 使用 Manager Mutex 保护管理数据结构的短临界区，而不是把整个 TA Invocation 放在 Manager Mutex 中执行。

这一点同样可以从源码中的初始化拆分、`condvar_wait()` 以及 `tee_ta_set_busy()` 的实现看出来。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **29.6.2 Session 的 Exclusive Lock**

重点看：

```
tee_ta_get_session(id, true, open_sessions);
```

源码核心逻辑可以简化成：

```
mutex_lock(&tee_ta_mutex);

s = tee_ta_find_session_nolock(id, open_sessions);

if (!s || s->unlink)
    goto out;

s->ref_count++;

while (s->lock_thread != THREAD_ID_INVALID &&
       !s->unlink)
    condvar_wait(&s->lock_cv, &tee_ta_mutex);

if (s->unlink) {
    dec_session_ref_count(s);
    s = NULL;
    goto out;
}

s->lock_thread = thread_get_id();

out:
mutex_unlock(&tee_ta_mutex);
```

这段是为了突出关键设计而省略了 `exclusive=false` 分支和若干检查的教学伪代码。实际实现还会防止同一个 Thread 非法重复获取该 Session Exclusive Lock。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



为什么需要这个锁？

假设：

```
T0: Invoke(S1)
T1: Invoke(S1)
T2: Close(S1)
```

如果没有 Session 级别的独占访问机制，三个请求可能同时操作：

```
s->param
s->cancel_mask
s->cancel_time
s->ts_sess
```

就会出现严重的数据竞争。

尤其是：

```
s->param = param;
```

其中 `param` 通常指向当前调用路径管理的参数对象。

如果两个 Invoke 同时覆盖这个指针，第一个 Invoke 就可能在后续访问时拿到第二个请求的参数，造成逻辑混淆甚至安全问题。

因此：

**即使 TA Context 允许并行执行，也不意味着同一个 Session 的所有操作可以无约束并行。**

## **29.6.3 Session Reference Count 如何阻止 Use-After-Free？**

考虑这个时间线：

Invoke 与 Close 的并发竞争

| 时间 | **Thread T0 — Invoke** | **Thread T1 — Close** |
| -- | ---------------------- | --------------------- |
| t0 | 获取 Session S           | —                     |
| t1 | 增加引用并获得独占权             | 尝试获取 S                |
| t2 | 执行 TA Invoke           | 等待独占权                 |
| t3 | 释放 Session 引用          | 获得独占权                 |
| t4 | —                      | 标记 unlink             |
| t5 | —                      | 等待其他引用退出              |
| t6 | —                      | 从 List 删除并释放 S        |

基于正常的 Invoke/Close 路径构造的时序示意；真实顺序取决于 Thread 调度和锁竞争。

最核心的操作是：

```
s->unlink = true;

condvar_broadcast(&s->lock_cv);

while (s->ref_count != 1)
    condvar_wait(&s->refc_cv, &tee_ta_mutex);

TAILQ_REMOVE(open_sessions, s, link);
```

为什么是 `ref_count != 1`，而不是等待到 0？

因为执行 Unlink 的 Thread 自己仍然持有一个引用。

需要等待的是：

\\[ \text{Session RefCount} = \text{Closing Thread's Reference} \\]

所有其他引用结束之后，Closing Thread 才可以安全删除 Session。

这个实现本质上融合了：

1. 禁止新的使用者获得 Session。
2. 等待已有使用者退出。
3. 在确认独占所有权后销毁对象。

`unlink` 是生命周期状态标志，不是普通链表删除的附属细节。

**如果只做&#x20;**`TAILQ_REMOVE()`**&#x20;和&#x20;**`free()`**，却不协调仍在执行的 Thread，就会产生 Use-After-Free。**&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## **29.6.4 Context Busy：为什么需要另一层串行化？**

现在看：

```
tee_ta_set_busy(ctx);
```

它会通过：

```
tee_ta_try_set_busy(ctx);
```

进入 Context 级别的并发控制。

对于不允许并行执行的 Context，核心操作包括：

```
while (ctx->busy)
    condvar_wait(&ctx->busy_cv, &tee_ta_mutex);

ctx->busy = true;
```

操作结束之后：

```
ctx->busy = false;
condvar_signal(&ctx->busy_cv);
```

这是普通非并发 Context 的基本模型，实际代码还需要处理 Single Instance 的特殊锁策略。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



假设：

```
TA Context X
   |
   +-- Session S1
   |
   +-- Session S2
```

两个 Thread：

```
T0 -> Invoke(S1)
T1 -> Invoke(S2)
```

即使 S1、S2 的 Session Lock 完全独立，T0 和 T1 也可能因为共享 Context X 而需要串行化。

这里有一个值得强调的 OS 设计原则：

**锁的作用范围应该对应受保护的共享状态，而不是简单对应 API 或对象名称。**

Session Lock 保护 Session 状态；Context Busy 保护 TA Instance 的执行约束。

## **29.6.5&#x20;**`TA_FLAG_CONCURRENT`**&#x20;与真正的并发执行**

OP-TEE 还有一个特殊标志：

```
#define TA_FLAG_CONCURRENT BIT32(8)
```

4.11.0 明确标注该标志仅供 Pseudo-TA 使用。

对于允许并发的 PTA：

```
if (ctx->flags & TA_FLAG_CONCURRENT)
    return true;
```

`tee_ta_try_set_busy()` 可以直接跳过普通 Context Busy 串行化。

这允许不同 Session 并行执行同一个 PTA 服务，但也把并发安全责任交给了相应的服务实现，包括其共享数据、内存对象、驱动和锁。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **一个非常值得研究的真实安全案例**

2026 年披露的 **CVE-2026-71968**，正好说明这一点的重要性。

在受影响的旧版本中，User TA 可以通过签名头部携带原本应仅供 PTA 使用的 `TA_FLAG_CONCURRENT`。这样两个 Session 可能同时操作同一个 User TA Context 的 VM Region 管理结构，造成竞争与 Use-After-Free。

上游通过提交 `8794043` 在 `ldelf` 与 Core Loader 两个位置拒绝 User TA 使用该标志。4.11.0 已包含此修复。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



这并不只是一个 Flag Validation Bug。

它说明：

> 一个看似只修改并发策略的属性，可能实际上改变 Kernel Memory Manager 默认依赖的同步不变量。

这是本章非常典型的跨模块安全影响分析案例。

## **29.6.6 Single Instance Global Lock 与嵌套调用死锁**

4.11.0 中还包含一种可选的全局 Single Instance 同步机制。

在没有启用 `CFG_CONCURRENT_SINGLE_INSTANCE_TA` 的配置下，代码使用：

```
tee_ta_single_instance_thread
tee_ta_single_instance_count
tee_ta_cv
```

对 Single Instance 入口建立跨 Context 的协调。

其中 `tee_ta_single_instance_count` 是持有次数，支持同一 Trusted Thread 的嵌套进入，而不是一个 TA 的 Session 数。

假设：

```
Thread T0
    |
    +-- TA-A
          |
          +-- TA-B
```

T0 已经进入 TA-A，并且在同一 Thread 上需要继续进入 TA-B。

系统需要允许合法的递归式嵌套，否则任何 Single Instance TA 间调用都可能直接死锁。

但再考虑：

```
Thread T0
    |
    +-- TA-A
          |
          +-- TA-B
                |
                +-- TA-A
```

T0 已经持有 Single Instance 协调状态，而 TA-A Context 又处于 Busy。

如果在这里等待 TA-A 解除 Busy：

```
T0 等待 TA-A 退出
TA-A 等待 T0 的调用链完成
```

就形成自等待死锁。

因此源码中存在如下判断思想：

```
if (has_single_instance_lock() && ctx->busy) {
    /* Do not wait: deadlock risk */
    return false;
}
```

在 OpenSession 路径上，这可能被转换成：

```
TEE_ERROR_BUSY
```

而不是无限期等待。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



注意，`CFG_CONCURRENT_SINGLE_INSTANCE_TA` 与 `TA_FLAG_CONCURRENT` 不是同一个概念。前者影响全局 Single Instance 协调策略；后者影响特定 PTA Context 是否跳过 Busy 串行化。两者都需要结合具体配置分析。

# **29.7 CloseSession 与 Context Destruction**

这部分要研究的不是“如何调用 Close Entry Point”，而是：

**Session 关闭之后，系统到底应该销毁哪些对象？**

## **29.7.1 CloseSession 的调用路径**

对于 Normal World：

```
TEEC_CloseSession()
    |
    +-- Linux TEE Driver
          |
          +-- OPTEE_MSG_CMD_CLOSE_SESSION
                |
                +-- entry_close_session()
                      |
                      +-- tee_ta_close_session()
                            |
                            +-- tee_ta_get_session(
                            |       id, true, ...)
                            |
                            +-- check_client()
                            |
                            +-- close_session()
                                  |
                                  +-- enter_close_session()
                                  |
                                  +-- destroy_session()
                                  |
                                  +-- ctx->ref_count--
                                  |
                                  +-- possibly destroy_context()
```

4.11.0 的 `entry_close_session()` 进入 `tee_ta_close_session()`，后者先获取 Session 独占访问权，然后进行 Client Check 和内部关闭处理。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **29.7.2 Session Destroy 与 Context Destroy 必须分离**

假设：

```
Context X
  ref_count = 3

  S1
  S2
  S3
```

关闭 S1：

```
Destroy S1
Context ref_count: 3 -> 2
```

关闭 S2：

```
Destroy S2
Context ref_count: 2 -> 1
```

关闭 S3：

```
Destroy S3
Context ref_count: 1 -> 0
```

此时才需要根据 Context 的 Flag 和 Panic 状态判断是否销毁。

不能在关闭 S1 时直接销毁 Context X。

更微妙的是，`ctx->ref_count` 归零后也不一定马上销毁，因为存在 Keep Alive 策略。

## **29.7.3 真实源码中的 Context 释放条件**

4.11.0 的 `close_session()` 最终会判断：

```
ctx->ref_count--;

if (ctx->flags & TA_FLAG_SINGLE_INSTANCE)
    keep_alive =
        ctx->flags & TA_FLAG_INSTANCE_KEEP_ALIVE;
```

然后结合：

```
ctx->panicked
TA_FLAG_INSTANCE_KEEP_CRASHED
```

判断是否需要将 Context 从全局 List 移除并销毁。

特别要注意 `TA_FLAG_INSTANCE_KEEP_CRASHED`：

它允许特定配置的 Keep Alive Single Instance TA 在 Panic 后保留崩溃状态，以阻止后续请求无条件重新创建实例。

这是一项安全生命周期策略，而不只是内存资源优化。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



对于正常运行的 Keep Alive TA：

```
Session Count = 0
Context still loaded
```

这意味着 `TA_CreateEntryPoint()` 产生的全局状态可以跨多次 OpenSession 存活。

因此如果 TA 把某个 Client 的敏感信息错误地保存在全局变量中，Keep Alive 会放大这种数据残留问题。

## **29.7.4 Close Entry Point 不一定能够执行**

这是很容易遗漏的异常路径。

在 `close_session()` 中：

```
if (tee_ta_try_set_busy(ctx)) {
    if (!ctx->panicked)
        ts_ctx->ops->enter_close_session(...);

    destroy_session(...);
    tee_ta_clear_busy(ctx);
} else {
    destroy_session(...);
}
```

当 Context 已经 Busy，且当前调用链不能安全等待时，OP-TEE 可能跳过 TA 的 Close Entry Point，直接释放 Session 管理状态，以避免死锁。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



因此，对 TA 开发者而言：

**不能把&#x20;**`TA_CloseSessionEntryPoint()`**&#x20;当成保证执行的事务提交或安全擦除机制。**

在异常、Panic 或特殊死锁规避路径中，TA 的用户代码可能根本没有机会运行。

如果某个资源必须被可靠回收，应该明确由哪一层保证其回收，并研究该层在异常退出时的行为。

例如：

- 用户态 Session 私有对象可以在正常 Close 时释放。
- Kernel 管理的 VM、MOBJ、Crypto Handle 等必须有对应的 Kernel Cleanup 机制。
- 外部 Secure Device 可能还需要 Driver Reset 或 Recovery。
- 已经提交的持久化写入不能仅依赖 TA Close 作为事务边界。

# **29.8 Cancellation、Timeout、Panic 与异常路径**

## **29.8.1 Cancellation 不是强制终止 Thread**

Session 包含：

```
bool cancel;
bool cancel_mask;
TEE_Time cancel_time;
```

OP-TEE 的 Cancellation 主要属于协作式取消模型。

当外部请求取消一次 Operation 时，系统可以记录取消请求，但不意味着立即把 Trusted Thread 的 Program Counter 强行跳到某个异常退出函数。

TA 可以通过相应 API 检查取消状态，支持取消的等待型服务也可以据此返回取消结果。

例如：

```
TEE_GetCancellationFlag()
TEE_UnmaskCancellation()
TEE_Wait()
```

内核中的 `syscall_get_cancellation_flag()`、`syscall_wait()` 等接口会访问当前 Session 的取消状态。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



为什么不直接强制中断 TA？

因为 TA 可能正处于以下临界状态：

```
1. 更新内存对象
2. 持有 Crypto Driver Lock
3. 修改 Secure Storage Metadata
4. 正在进行 DMA
5. 等待设备完成
```

如果在任意位置强制销毁整个执行栈，可能造成：

- 锁无法释放；
- 数据结构只更新一半；
- 设备仍然访问已经释放的 Buffer；
- 存储元数据不一致；
- 资源引用计数丢失。

因此取消机制必须与资源生命周期、可中断点和异常清理协议共同设计。

## **29.8.2 Timeout 不等于硬实时执行预算**

`set_invoke_timeout()` 会根据超时参数建立 Session 的取消时间。

但是：

```
Cancellation Deadline Reached
```

并不自动等于：

```
CPU immediately preempts TA
```

如果 TA 长时间执行不主动检查取消状态的计算任务，或者某个底层硬件调用不支持安全取消，那么用户可观察到的完成时间可能超过预期。

所以这里至少有三种不同概念：

| 概念           | 含义               |
| ------------ | ---------------- |
| Cancellation | 请求停止当前 Operation |
| Timeout      | 根据时间判断应当取消       |
| Preemption   | CPU 执行权被调度机制剥夺   |

它们不能混为一谈。

设计一个面向硬件 Accelerator 的 PTA 时，还必须明确：取消只是不再等待结果，还是确实能够停止硬件操作？如果 DMA 仍在进行，Buffer 就不能立即被释放。

## **29.8.3 TA Panic 是什么级别的故障？**

例如 User TA 执行：

```
TEE_Panic(0x1234);
```

或者发生不可恢复的用户态异常。

内核会把对应 Context 标记为 Panicked，并让调用返回：

```
TEE_ERROR_TARGET_DEAD
```

而不是简单让调用方获得一个普通 TA 返回码。

源码中：

```
if (panicked) {
    maybe_release_ta_ctx(ta_ctx);
    res = TEE_ERROR_TARGET_DEAD;
}
```

其后还需要完成 Busy 释放和 Session/Context 生命周期管理。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这里有三个需要明确区分的行为：

**普通 TA 错误：** TA 返回 `TEE_ERROR_BAD_PARAMETERS` 等错误，但 TA Context 本身仍然可用。

**TA Panic：** 当前 TA Instance 进入不可正常执行状态，需要按 Panic Cleanup 规则处理；其他引用同一实例的 Session 也会受到影响。

**Secure Kernel Panic：** 内核自身发生严重错误，可能导致整个 TEE 无法继续安全执行，不能按照普通 TA Panic 来处理。

在 4.11.0 中，`release_state()` 和最终 `destroy()` 也属于不同的 Operations：前者用于对 Panicked Service 尽可能释放状态，后者负责最终销毁对象。这种区分有助于避免在仍有 Session 引用时过早释放全部 Context 管理结构。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



# **29.9 TA-to-TA 调用：嵌套 Session 与调用者身份**

这是另一处容易产生系统级错误的区域。

假设：

```
CA
 |
 v
TA-A
 |
 +-- TEE_OpenTASession(TA-B)
 |
 +-- TEE_InvokeTACommand(TA-B)
```

此时 TA-A 是 TA-B 的 Client。

## **29.9.1 TA-to-TA Session 存在哪里？**

对于 Normal World Client，Session 由普通入口的 Session List 管理。

对于 TA-to-TA：

```
syscall_open_ta_session()
```

通过当前 User TA Context：

```
struct user_ta_ctx *utc;
```

访问：

```
utc->open_sessions
```

然后调用：

```
tee_ta_open_session(
    ...,
    &utc->open_sessions,
    ...);
```

4.11.0 直接采用调用方 User TA Context 所管理的 Open Session List。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



这说明 Session Handle 并不是无条件有效的全局对象。

一个用于 TA-A→TA-B 的 Session ID，不应该仅凭整数数值就能够从任意其他 Client Context 使用。

## **29.9.2 Client Identity 如何建立？**

在 TA-to-TA 调用中，内核使用：

```
clnt_id->login = TEE_LOGIN_TRUSTED_APP;
clnt_id->uuid = caller_ta_uuid;
```

这里的 UUID 由内核从当前 TA Context 获取，而不是无条件相信用户态传入的一个自称身份。

这样 TA-B 可以知道调用方是一个 Trusted Application，并获得相应身份信息。

但仍然需要在服务层实施授权策略：

**知道调用者是谁，并不意味着调用者自动拥有执行所有命令的权限。**

例如一个 PTA 的 Secure Key Export 命令，仍然需要检查调用方 UUID、命令类型、密钥属性或平台策略。

## **29.9.3 Session Stack 的作用**

`ts_manager.c` 中：

```
ts_push_current_session()
ts_pop_current_session()
ts_get_current_session()
ts_get_calling_session()
```

共同建立当前执行路径中的嵌套 Session 关系。

例如：

```
Trusted Thread T0

Current Session Stack:

+----------------------+
| TA-C session         | <- current
+----------------------+
| TA-B session         | <- calling
+----------------------+
| TA-A session         |
+----------------------+
```

这样的结构用于识别当前 Trusted Service 和其调用者，并支持不同 Trusted Service 之间的上下文维护。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



特别注意：

Session Stack 是执行路径状态，不是整个 OP-TEE 系统的唯一全局调用栈。

在多核系统中，不同 Trusted Thread 可以拥有不同的 Session Stack。

## **29.9.4 嵌套调用为什么会放大锁设计问题？**

假设：

```
TA-A -> TA-B -> TA-C
```

三个 TA 需要不同的 Session/Context Lock。

如果存在反向调用：

```
TA-C -> TA-A
```

就可能产生等待环。

更复杂的情况是：

```
Thread T0:
   Acquire A
   Invoke B
   Wait on B

Thread T1:
   Acquire B
   Invoke A
   Wait on A
```

虽然每个锁本身都实现正确，但整体等待关系仍然构成死锁。

在 OP-TEE 中，除了锁的获取顺序，还要考虑：

- 一个 Trusted Thread 可能嵌套多个 TA Session；
- `RPC` 可能造成 Thread Suspend；
- Single Instance 全局协调可能产生跨 TA 的串行化；
- 某些 Close Entry Point 可能被调用，也可能因死锁规避而跳过；
- Driver/Storage 内部锁可能参与同一个等待环。

因此：

> 正确的并发设计不仅要分析 Lock Ownership，还必须分析整个调用图上的 Wait-For Dependency。

这是 Staff Engineer 级别必须掌握的分析能力。

# **29.10 三个真实工业场景：把 Session Manager 与整个 OS 串联**

前面主要解释了机制，这里开始训练系统级分析能力。

## **Case A — 多核平台上 Single Instance TA 性能下降**

### **场景**

一个 RISC-V SoC 有 16 个 Hart，OP-TEE 配置为支持多个 Trusted Thread。

系统存在一个 Key Management TA：

```
#define TA_FLAGS \
    (TA_FLAG_SINGLE_INSTANCE | TA_FLAG_MULTI_SESSION)
```

16 个 Linux Client 分别建立 Session，并持续发起签名请求。

测试发现：

- CPU 利用率并不高。
- 单请求签名耗时约 2 ms。
- 并发增加后，部分请求的端到端耗时上升到几十毫秒。
- Hardware Crypto Engine 的利用率也不高。

问题：增加 `CFG_NUM_THREADS` 能解决吗？

### **分析**

首先需要建立一个假设：

即使 OP-TEE 有足够的 Trusted Thread，所有请求仍然进入同一个 TA Context。

由于该 User TA 没有被允许使用 `TA_FLAG_CONCURRENT`：

```
S1 --> Context X
S2 --> Context X
S3 --> Context X
...
S16 -> Context X
```

Context 的 Busy 机制将这些执行请求串行化。

增加 Trusted Thread 只能增加可以承载请求的执行上下文数量，并不能解除 Context X 自身的串行执行约束。

这里需要区分两个瓶颈：

\\[ L\_{\text{request}} = L\_{\text{queue}} + L\_{\text{execution}} + L\_{\text{RPC/IO}} \\]

随着并发增加，`L_queue` 可能成为主导。

**不能因为 CPU 有 16 个 Hart，就假设 TA 可以在 16 个 Hart 上同时执行。**

### **可能的优化方案**

第一种方案：减少一次 TA Invoke 内的执行时间。

第二种方案：把长时间的、可并行的计算放到适当设计的 PTA/Driver Backend，而不简单取消 User TA 的串行约束。

第三种方案：评估 Multi Instance 是否符合安全服务的状态模型，让部分独立请求使用不同实例。

第四种方案：将请求拆分成短的 TA 事务及异步硬件工作，但必须仔细设计 Buffer Ownership、Completion、Session Lifetime 和 Cancellation。

每种方案都需要重新评估安全语义。

例如改成 Multi Instance 后，如果两个实例各自维护独立的 Monotonic Counter，却共享同一持久化密钥，那么原本依赖全局状态的安全协议可能不再正确。

性能优化不能以破坏安全状态的一致性为代价。

## **Case B — CloseSession 偶尔导致系统长时间挂起**

### **场景**

系统偶发以下现象：

```
T0 -> Invoke(S1) -> Storage RPC
T1 -> Close(S1)
```

T0 正在等待 Normal World 的文件系统服务。

T1 的 CloseSession 也一直没有返回。

### **分析路径**

首先检查：

```
tee_ta_get_session(id, true, open_sessions);
```

T0 已经获取了 Session S1 的独占访问权。

T1 试图关闭相同 Session，需要等待 T0 释放该访问权。

于是：

```
T0:
    Owns S1
    Waits on Storage RPC

T1:
    Waits on S1 Exclusive Lock
```

如果 Storage RPC 长时间不返回，CloseSession 自然也会受阻。

这不一定是 TA Manager 的 Deadlock，也可能只是 RPC 服务不能及时完成。

但如果 Storage RPC 的完成又依赖某个正在等待 CloseSession 结果的资源，就会形成真正的等待环。

### **正确 Debug 方法**

记录并关联：

- Trusted Thread ID；
- Session ID 和 TA UUID；
- `lock_thread`、`ref_count`、`unlink`；
- Context 的 `busy`；
- RPC Command、请求时间和返回时间；
- Linux `tee-supplicant` 的对应操作；
- 是否存在嵌套的 TA-to-TA 调用。

**判断一个系统是否 Deadlock，需要证明存在不可消除的等待依赖，而不能仅因为某个 Thread 等待时间很长就判定死锁。**

## **Case C — TA Panic 后访问同一个 Session**

### **场景**

一个 Single Instance / Multi Session TA：

```
Context X
    |
    +-- S1
    +-- S2
```

S1 执行某个命令时发生 Panic。

随后 S2 再次执行 Invoke。

### **要分析什么？**

首先，Panic 发生在共享的 Context X，而不只是一个普通的 Session S1 状态错误。

因此，S2 不能简单地认为自己没有发生 Panic，就可以继续进入相同的已崩溃实例。

其次，需要区分：

- Context 是否仍在全局 Context List 中；
- `release_state()` 是否已经执行；
- 原有 Session 是否仍然引用这个 Context；
- 后续 OpenSession 是否允许创建新的 Instance；
- 是否启用了 Keep Alive 和 Keep Crashed 策略。

第三，发生 Panic 并不意味着可以立即：

```
free(ctx);
```

因为 S2 可能还引用这个 Context。

正确的做法是按既有生命周期规则清理服务状态，阻止对 Panicked Instance 的正常执行，并等待所有相关引用按协议结束。

这正是 `panicked`、`is_releasing`、`ref_count` 和 `maybe_release_ta_ctx()` 需要配合的原因。

# **29.11 实践：怎样验证自己真正理解了 Session Manager？**

我建议完成一个小型实验项目。

## **实验一：Session 与 Instance 生命周期观测**

实现一个用于测试的 User TA：

```
#define TA_FLAGS \
    (TA_FLAG_SINGLE_INSTANCE | TA_FLAG_MULTI_SESSION)
```

TA 内部维护：

```
static uint32_t global_counter;

struct session_state {
    uint32_t session_counter;
};
```

在 Create、Open、Invoke、Close、Destroy Entry Point 记录事件。

然后从三个独立 CA 建立 Session。

预期需要验证：

- `TA_CreateEntryPoint()` 在共享 Instance 初始化时执行；
- 三个 Session 分别执行 Open；
- `global_counter` 是 Instance 级共享状态；
- `session_counter` 是各自的 Per-Session State；
- 最后一个 Session 关闭后 Context 才进入正常销毁流程。

再改变 Flags，测试 Multi Instance 与 Keep Alive 模型。

## **实验二：构造并发 Invoke/Close**

两个线程共享同一个 CA Session：

```
Thread A:
    InvokeCommand(S1)

Thread B:
    CloseSession(S1)
```

为保证实验有意义，应使用适当的同步屏障安排并发时序，并在底层增加仅用于测试的状态日志。

检查：

```
Session ID
Session ref_count
lock_thread
unlink
Context ref_count
Context busy
```

观察 Close 是否等待已有引用完成，以及是否存在对象过早释放。

注意：不同客户端库和调用方式对同一个用户态 `TEEC_Session` 对象的并发操作可能有额外约束。实验应明确哪些行为属于可支持接口，哪些是在专用测试环境中故意制造的竞态。

## **实验三：嵌套 TA 调用与死锁分析**

建立：

```
TA-A --> TA-B --> TA-A
```

并比较不同 Single Instance 配置下的结果。

核心验证不是只看返回了什么错误，而是确认：

- 哪一层获得了 Session Lock；
- 哪一层设置了 Context Busy；
- 哪一层持有 Single Instance 协调状态；
- 是否进入阻塞等待；
- 是否出现 Deadlock Avoidance 分支；
- 失败后是否能够正确释放 Session 和 Context 引用。

## **实验四：异常退出**

构造 TA Panic。

检查：

```
TA Panic
   |
   +-- TARGET_DEAD
   |
   +-- release_state()
   |
   +-- Session Cleanup
   |
   +-- Context Cleanup
```

然后尝试：

- 原有 Session Invoke；
- 新的 OpenSession；
- Close 原有 Session；
- 不同 Keep Alive / Keep Crashed 配置。

比较行为是否符合预期。

### **推荐调试入口**

源码与验证入口

建议重点阅读以下函数：

tee_ta_init_session()\
tee_ta_init_session_with_context()\
tee_ta_open_session()\
tee_ta_get_session()\
tee_ta_put_session()\
tee_ta_invoke_command()\
tee_ta_try_set_busy()\
tee_ta_clear_busy()\
tee_ta_close_session()\
tee_ta_unlink_session()\
maybe_release_ta_ctx()

以及跨模块入口：

entry_open_session()\
entry_invoke_command()\
entry_close_session()\
syscall_open_ta_session()\
syscall_invoke_ta_command()\
syscall_close_ta_session()\
ts_push_current_session()\
ts_pop_current_session()

源码路径以 4.11.0 为准：本章 User TA Backend 的实际文件是 `core/kernel/user_ta.c`；这一点修正前面源码索引表中的 `core/tee/user_ta.c` 路径。

# **29.12 Change Impact Analysis：修改 TA Manager 时如何评估影响？**

假设现在收到一份 Patch：

> 为了提高多核性能，计划减少 `tee_ta_mutex` 的锁竞争，并对部分 Session 路径使用更细粒度的锁。

不能直接根据 Benchmark 判断 Patch 是否正确。

必须分析多个维度。

| 修改范围                   | 可能影响                  | 必须维护的不变量                          |
| ---------------------- | --------------------- | --------------------------------- |
| Session Lookup         | Invoke、Close、Cancel   | 返回的 Session 在使用期间不能被释放            |
| Session RefCount       | 多线程、Session Cleanup   | 引用增加、释放必须严格配对                     |
| Session Exclusive Lock | 同一 Session 的并发调用      | Session 内的 Operation State 不被并发覆盖 |
| Context Busy           | 共享 TA Instance        | 非并发 TA 不能被不安全地并行进入                |
| Context List           | Load、Reuse、Panic      | 不得返回未完成或已释放的 Context              |
| Context RefCount       | Keep Alive、Destroy    | 活跃 Session 引用的 Context 不能销毁       |
| TA Identity            | Normal World、TA-to-TA | 不能通过 Session Handle 越权访问          |
| Loader                 | TA 初始化、MMU            | 不得在错误的锁状态下进行阻塞操作                  |
| PTA Backend            | Kernel Service        | 新锁不能破坏 PTA 的特殊并发模型                |

我建议每一次修改都生成这样的分析资料：

```
Patch Impact Report
===================

1. Changed functions
2. Changed data structures
3. Lock ownership before/after
4. Resource ownership before/after
5. Affected lifecycle transitions
6. Concurrency interleavings
7. Error and cleanup paths
8. Security invariants
9. Cross-architecture impact
10. Regression test evidence
```

真正的 Review 重点不只是：

```
Does it work?
```

而是：

```
For every reachable state,
can the implementation preserve
the required invariants?
```

这一点对于 Session Manager 这种处理共享状态与生命周期的模块尤其重要。

# **29.13 Staff Engineer 级别面试题**

以下设计 12 道题。

这些题目不以记住函数名称为目标，而是考察架构抽象、并发推理、源码理解、故障诊断、资源所有权与工程决策。

建议先独立思考，再展开参考分析。

12 道综合题 · 点击展开参考分析

显示全部答案

Q1 — 用一个 RefCount 能否管理 Session 与 Context？

Architecture / Lifetime

设计一个简化版 TA Manager。你认为能否删除 Session 的 ref_count，只保留 TA Context 的 ref_count？要求给出最小并发反例，并提出最小修复方案。

查看参考分析

Q2 — 为何增加 Trusted Thread 数量无法提升 TA 吞吐？

Performance / Concurrency

16 Hart，CFG_NUM_THREADS 足够大，一个 Single Instance + Multi Session 的 User TA 每次 Invoke 需要 5 ms。并发测试吞吐量近似保持在每秒 200 次。你会怎样定位？是否建议开启 TA_FLAG_CONCURRENT？

查看参考分析

Q3 — 修改 Context 初始化路径时，怎样避免 UAF？

Race / Initialization

T0 正在初始化 Single Instance TA X；T1 同时 Open X。T1 发现 is_initializing 后等待。T0 随后初始化失败并释放 Context。设计 T1 的正确恢复路径，说明为什么等待结束不能继续使用旧 ctx 指针。

查看参考分析

Q4 — 如果把全局 Mutex 拆成 per-Session Lock，会有什么风险？

Lock Architecture

你计划删除 tee_ta_mutex，并为每个 Session 增加独立 Mutex。请分析该方案不能直接替换现有锁的原因，并设计一种分层锁策略。

查看参考分析

Q5 — 如何设计 Close 与 Invoke 并发的正确性证明？

Formal Reasoning / Lifetime

T0 Invoke(S1)，T1 Close(S1)，T2 再次 Invoke(S1)。请为 Session 设计一个简化状态机，并指出关键的线性化点。

查看参考分析

Q6 — TA-A→TA-B→TA-A 如何避免死锁？

Deadlock / Call Graph

假设 A、B 都是 Single Instance TA。线程进入 A，再进入 B，B 试图回调 A。解释为什么单纯使用可重入全局锁仍不足以保证系统正确。

查看参考分析

Q7 — 如何证明 TA-to-TA Session Identity 不可伪造？

Security / Identity

TA-A 打开 TA-B 的 Session。恶意 TA-C 猜到 TA-B Session ID，能否使用它？你会检查哪几个实现层，而不是只检查 check_client()？

查看参考分析

Q8 — TA Panic 后为什么不能立即销毁 Context？

Crash Recovery / Lifetime

Single Instance TA 有 S1、S2、S3 三个 Session。S1 Panic。设计完整的资源回收顺序，并解释 release_state()、destroy()、Session 引用各自扮演什么角色。

查看参考分析

Q9 — 如果要支持 User TA 并行执行，需要改哪些模块？

Cross-Subsystem Design

产品需求要求允许两个 CPU 同时进入同一个 User TA Instance，而不复制地址空间。不能简单打开 TA_FLAG_CONCURRENT。请提出一份系统级架构设计审查清单。

查看参考分析

Q10 — Cancellation 和硬件 DMA 正在执行时如何关闭 Session？

Hardware / Cancellation

一个 PTA 发起 DMA 并等待完成。CA 发送 Cancel，随后 CloseSession。DMA 中断比 Close 晚到达。你怎样确保不会发生 DMA Buffer UAF？

查看参考分析

Q11 — 你会如何评审一个声称性能提升 40% 的 Session Manager Patch？

Performance / Code Review

Patch 用原子变量替换部分 Mutex，并声称提升了 40% 并发吞吐。除了 Benchmark，你要求作者提供什么证据？

查看参考分析

Q12 — 如何将 Session Manager 的保证转化成可测试规范？

Testing / Maintainer

团队希望防止未来重构重新引入 Session UAF、双实例创建、死锁或权限绕过。请设计测试架构，要求不能只依赖几条 xtest 功能用例。

查看参考分析

## **面试考核标准**

对这类题目，我不建议仅用“回答是否正确”打分。

| 维度        | 权重  | 判断重点               |
| --------- | --- | ------------------ |
| 架构抽象      | 20% | 能否正确区分对象、职责与边界     |
| 并发与生命周期推理 | 25% | 能否给出完整竞态和不变量       |
| 安全分析      | 20% | 能否发现 UAF、权限与异常路径风险 |
| 系统级设计能力   | 20% | 能否提出有代价意识的实现方案     |
| 验证能力      | 15% | 能否设计证明结论的测试        |

尤其要注意：如果候选人只能背诵 `ref_count`、`busy`、`mutex` 各自的定义，却无法构造一个导致 UAF 或 Deadlock 的具体并发时序，那么还不能说明他真正理解了 Session Manager。

# **本章总结**

我希望你最终记住的不是几十个函数，而是下面六条原则。

**第一，Instance、Session、Thread 是不同的抽象。** 它们分别描述资源与地址空间、客户端关系和执行上下文。

**第二，Session 生命周期和 Context 生命周期必须独立管理。** Session RefCount 保护 Session 对象，Context RefCount 保护 TA Instance 的存续。

**第三，多会话不等于并行执行。** 同一 Context 中的多个 Session 可能仍需要通过 Busy 机制串行进入。

**第四，锁必须对应实际的共享状态与生命周期约束。** Session Lock、Context Busy、Manager Mutex、Single Instance 协调机制各有用途，不能简单互相替代。

**第五，异常路径决定实现是否真正可靠。** Open Failure、Close Race、Panic、Cancellation、RPC 和嵌套调用必须共同纳入正确性分析。

**第六，任何并发机制修改都可能改变跨模块安全不变量。** TA Manager 的一个 Flag 或锁修改，可能影响 VM、MOBJ、Pager、PTA、Crypto、Storage，甚至造成 Secure Kernel 内存安全问题。

本章最值得继续深入研究的实际案例，是 OP-TEE 的 `TA_FLAG_CONCURRENT` 安全修复。它把 Session Manager、TA Loader、User VM、内核同步机制及 UAF 风险全部联系起来，非常适合作为一次完整的 Maintainer 级源码审查练习。

**完成 Chapter 29 的最终标准：能够针对一个 Open/Invoke/Close 的并发时序，准确说明每个 Session 和 Context 的状态、引用、锁所有权、允许的状态转换和资源释放顺序，并据此证明代码不会出现越权、死锁或 Use-After-Free。**
