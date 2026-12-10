# **Chapter 31 — OP-TEE System Call Architecture**

OP-TEE OS Internals · PART VI / Chapter 31 · Advanced / Staff Engineer Level

## **本章目标：真正理解 OP-TEE 的 User/Kernel Boundary**

在前面的课程中，我们已经研究过 OP-TEE 的 Thread、TA Runtime、Session、Memory Management 等子系统。

现在需要把它们串联到一条非常重要的执行路径上：

**User TA 如何调用 OP-TEE Secure Kernel 提供的服务？**

这个问题表面上很简单：用户态执行一条 Trap 指令，内核完成服务后返回。

但是，从 OP-TEE OS 设计者的角度看，Syscall 实际上涉及五个核心问题：

1. **Privilege Transition：** 如何从 User TA 进入 Secure Kernel，同时保证用户态不能绕过访问控制。
2. **Execution Context：** Kernel 如何知道是谁在调用，以及调用发生在哪个 Trusted Thread、TA Context 和 Session。
3. **Memory Isolation：** Kernel 如何安全处理来自 User TA 的指针、Buffer、Handle。
4. **Resource Ownership：** Syscall 创建的 Crypto、Storage、Session 等对象属于谁，由谁负责释放。
5. **ABI Stability：** 当 Kernel 实现升级时，如何保证已有 TA 仍然能够安全运行。

我们不应该仅仅把 Syscall 理解为一个函数分发机制。

更准确地说：

> **Syscall 是 OP-TEE Secure Kernel 对 User TA 暴露的受控能力边界（Controlled Capability Boundary）。它把用户态请求转换为内核操作，并在权限、身份、内存与资源所有权约束下执行。**

这是本章最重要的设计思想。

### **31.0 学习范围与源码基线**

本章以 OP-TEE OS `4.11.0` 为源码基线，重点分析成熟的 Arm AArch64 User TA Syscall 路径，同时抽象出适用于 RISC-V 移植的通用设计原则。

需要特别澄清三个概念：

| 接口             | 调用双方                                        | 主要用途              |
| -------------- | ------------------------------------------- | ----------------- |
| SMC / FF-A     | Normal World、Firmware、Secure World 组件       | 进入 OP-TEE、跨世界通信   |
| OP-TEE Syscall | User TA ↔ OP-TEE Secure Kernel              | 用户态访问安全内核服务       |
| RPC            | OP-TEE Secure Kernel ↔ Normal World Service | 请求文件系统、TA 加载等外部服务 |

在经典 Arm AArch64 OP-TEE 中，User TA 使用 `SVC` 进入 Secure Kernel，不需要为每一次 Syscall 都经过 EL3，也不需要每次进入 Normal World。

对于 RISC-V，用户态到更高权限执行环境的 Trap 机制与 Arm 不同，具体使用什么指令及如何路由取决于平台实现。不能简单地把 Arm 的 `SVC` 机制逐字替换成 OpenSBI SBI `ecall`。后者代表的是不同的 ABI 和服务边界。

### **本章源码入口**

下面这些是研究本章必须熟悉的文件：

| 源码                                          | 职责                              |
| ------------------------------------------- | ------------------------------- |
| `lib/libutee/include/utee_syscalls.h`       | 用户态 Syscall 原型与 ABI 类型约束        |
| `lib/libutee/include/tee_syscall_numbers.h` | Syscall Number 分配               |
| `lib/libutee/include/utee_syscalls_asm.S`   | Syscall Wrapper 注册清单            |
| `lib/libutee/arch/arm/utee_syscalls_a64.S`  | AArch64 User Syscall Wrapper    |
| `core/arch/arm/kernel/thread_a64.S`         | Exception Entry、Kernel Stack 切换 |
| `core/arch/arm/kernel/`                     | Syscall Dispatch、Thread Context |
| `core/tee/tee_svc.c`                        | 通用 Syscall 服务实现                 |
| `core/tee/tee_svc_cryp.c`                   | Crypto Syscall                  |
| `core/tee/tee_svc_storage.c`                | Storage Syscall                 |
| `core/include/kernel/user_access.h`         | 用户地址访问接口                        |
| `core/mm/vm.c`                              | TA 虚拟地址空间和访问权限                  |
| `core/kernel/user_ta.c`                     | User TA 执行上下文及相关管理              |

其中，4.11.0 的 `tee_syscall_numbers.h` 定义了编号 0 到 70 的 Syscall 槽位，包含历史废弃的 Secure Element API 编号；并不意味着 71 个编号都对应可用服务。它还定义了 `TEE_SVC_MAX_ARGS = 8`。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



# **31.1 为什么需要独立的 Syscall Layer？**

## **31.1.1 User TA 和 Secure Kernel 不处于相同的权限域**

以 Armv8-A 经典 OP-TEE 为例：

**User TA — S-EL0**

GP API · libutee · User Stack · TA Address Space

SVC / Exception Return

**OP-TEE Secure Kernel — S-EL1**

Dispatch · Validation · Core Services · Drivers

**Secure Hardware Resources**

Crypto Engine · Protected Storage · Secure Device

User TA 不能因为自身运行在 Secure World 中，就获得 Secure Kernel 的全部权限。

例如：

- TA-A 不应该读取 TA-B 的私有内存。
- TA 不能直接访问 Secure Kernel 的任意内存。
- TA 不能直接修改内核的页表。
- TA 不应绕过安全策略操作任意硬件 Key Slot。
- TA 不应该通过伪造其他 Session 的 Handle 获得服务权限。

这些限制都要求内核有一个可控的服务入口。

### **一个重要区分：Secure World 不等于统一的可信权限域**

Secure World 只能说明它与 Normal World 之间具有硬件提供的隔离条件。

它不意味着 Secure World 内部所有代码都具备相同的可信级别。

对于 OP-TEE：

**User TA 是受到内核隔离和约束的执行主体，不能被当成无条件可信的内核组件。**

因此，Kernel 必须把 Syscall 参数当成来自较低权限域的输入进行验证，即便 TA 镜像经过认证。

## **31.1.2 为什么不直接把 Kernel Function 链接到 TA？**

假设允许 User TA 直接调用：

```
void *core_malloc(size_t size);
void core_mmu_map_region(...);
void crypto_hw_program_key(...);
```

这里真正的问题不是 C 函数调用本身，而是没有可信的权限转换和资源管理机制。

如果这些函数仍以 S-EL0 执行，TA 无法获得内核所需权限；如果让 TA 提升到 S-EL1，那么它就可以绕过原本的隔离体系。

因此，我们需要同时满足：

\\[ \text{User Request} \xrightarrow{\text{Controlled Trap}} \text{Kernel Validation} \xrightarrow{\text{Authorized Operation}} \text{Kernel Service} \\]

**Trap 负责权限转换，Syscall Layer 负责受控调用，具体 Service 负责业务语义与安全规则。**

这三个角色必须分开理解。

# **31.2 OP-TEE Syscall 的完整分层**

下面我们先建立一个贯穿本章的实际调用链。

以 `TEE_GenerateRandom()` 为例：

```
User TA
  |
  | TEE_GenerateRandom(buf, len)
  v
libutee
  |
  | _utee_cryp_random_number_generate(buf, len)
  v
Syscall Wrapper
  |
  | Syscall Number = 33
  | AArch64: SVC #0
  v
CPU Exception Entry
  |
  | EL0 -> EL1
  | Save Registers / Switch Stack
  v
thread_scall_handler()
  |
  | Validate Syscall Number
  | Dispatch Syscall
  v
syscall_cryp_random_number_generate()
  |
  | Validate User Buffer
  | Random Generation
  | Copy Result to User
  v
Kernel Return Path
  |
  | Restore User Context
  | ERET
  v
libutee
  |
  v
User TA
```

上述编号 `33`、Wrapper 与 `SVC` 的使用都可以直接在 4.11.0 上游源码中确认。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+3



注意：从 `TEE_GenerateRandom()` 到最终随机数生成 Backend 的内部处理，需要进一步研究 `libutee` 和 Crypto Driver 的具体实现。我们会把这一条链作为贯穿的源码实验。

# **31.3 从 AArch64 汇编深入：Syscall 到底如何进入 Kernel？**

这一节是本章最重要的源码分析之一。

我们不从 Kernel Handler 开始，而是沿着 CPU 指令真正执行的顺序研究。

## **31.3.1&#x20;**`libutee`**&#x20;如何构造 Syscall？**

在 4.11.0 中，`TEE_GenerateRandom()` 的用户态实现位于：

`lib/libutee/tee_api_operations.c`

关键代码：

```
void TEE_GenerateRandom(void *randomBuffer,
                        size_t randomBufferLen)
{
    TEE_Result res;

    res = _utee_cryp_random_number_generate(
        randomBuffer, randomBufferLen);

    if (res != TEE_SUCCESS)
        TEE_Panic(res);
}
```

这个函数已经揭示了一个容易被忽略的细节：

**GlobalPlatform API 的错误处理语义，不一定与底层 Syscall 的返回语义完全一致。**

这里 `TEE_GenerateRandom()` 是 `void` 函数，底层 `_utee_cryp_random_number_generate()` 却返回 `TEE_Result`。

如果底层失败，`libutee` 会执行 `TEE_Panic()`。因此不能简单认为每个 Syscall 错误都会原样返回 TA 的业务代码。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **31.3.2 Syscall Number 是如何定义的？**

查看：

`lib/libutee/include/tee_syscall_numbers.h`

可以找到：

```
#define TEE_SCN_CRYP_RANDOM_NUMBER_GENERATE 33
#define TEE_SCN_MAX 70
#define TEE_SVC_MAX_ARGS 8
```

Syscall Number 的本质是用户态和 Kernel 共同遵守的服务编号。

它不应该与 Kernel Function Address 绑定，因为 Function Address 可能随着链接和代码布局变化而改变。

而编号代表的是稳定的逻辑服务。

在同一个 ABI 版本下，用户态使用编号 33，Kernel 就必须按照约定解释该调用。

## **31.3.3 AArch64 的真实 Syscall Wrapper**

查看：

`lib/libutee/arch/arm/utee_syscalls_a64.S`

它使用 `UTEE_SYSCALL` 宏生成 Wrapper。

去除可选的 Ftrace Instrumentation 后，核心逻辑可以简化为：

```
.macro UTEE_SYSCALL name, scn, num_args
    /* function prologue / symbol declaration */

    mov x8, #(\scn)
    svc #0
    ret

    /* function end */
.endm
```

之后：

`lib/libutee/include/utee_syscalls_asm.S`

通过类似下面的声明实例化 Wrapper：

```
UTEE_SYSCALL _utee_cryp_random_number_generate, \
             TEE_SCN_CRYP_RANDOM_NUMBER_GENERATE, 2
```

因此在 AArch64 上，执行 Syscall 前的关键寄存器状态是：

| Register | 含义                    |
| -------- | --------------------- |
| `x0`     | `randomBuffer`        |
| `x1`     | `randomBufferLen`     |
| `x8`     | Syscall Number = 33   |
| `PC`     | 指向 `svc #0`           |
| `SP_EL0` | User TA Stack Pointer |

CPU 执行 `svc #0` 后，进入 EL1 的同步异常入口。

**这里&#x20;**`x8`**&#x20;是 OP-TEE 自己定义的 Syscall ABI 约定，而不是 Arm 硬件强制规定所有 SVC 都必须使用&#x20;**`x8`**。**

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



### **AArch32 为什么不完全一样？**

在 4.11.0 中，AArch32 ABI 使用 `r7` 传递 Syscall Number，`r6` 表示附加参数数量；AArch64 Kernel 运行 AArch32 TA 时，还需要完成相应的参数适配。

这是跨 32/64 位 ABI 开发中很容易被遗漏的部分。

尤其是整数符号扩展、指针宽度、结构体布局和栈上传参，不能直接依赖 C 编译器碰巧给出的结果。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **31.3.4&#x20;**`SVC #0`**&#x20;触发了什么？**

假设当前 CPU 运行在 S-EL0。

执行：

```
svc #0
```

之后，CPU 根据异常路由进入对应的异常级别。在我们研究的典型 AArch64 OP-TEE 配置中，会进入 S-EL1。

CPU 自动处理部分异常状态，例如保存返回地址和原执行状态：

- `ELR_EL1`：Exception Link Register，记录返回地址。
- `SPSR_EL1`：Saved Program Status Register。
- `ESR_EL1`：Exception Syndrome Register，描述异常原因。

但是，**CPU 不会自动替内核保存全部通用寄存器，也不会自动建立一个完整、可供 C 函数使用的 Kernel Stack Frame。**

后两项必须由异常入口汇编完成。

这也是为什么 Syscall Entry Assembly 不是一段可以随意简化的代码。

### **从 Exception Vector 到&#x20;**`el0_svc`

在：

`core/arch/arm/kernel/thread_a64.S`

可以看到对 `ESR_EL1` 的 Exception Class 进行判断：

```
mrs x2, esr_el1
lsr x2, x2, #ESR_EC_SHIFT

cmp x2, #ESR_EC_AARCH64_SVC
b.eq el0_svc

b el0_sync_abort
```

这段代码的作用是区分：

- 正常的 User TA Syscall。
- 其他同步异常，例如异常的内存访问或非法指令。

因此，Syscall 只是同步异常的一种特殊情况，不是所有同步异常都应该进入 Syscall Dispatcher。

## **31.3.5 为什么需要切换 Kernel Stack？**

接下来进入：

```
el0_svc:
```

这里的工作包括：

1. 获取当前 CPU 正在运行的 Trusted Thread。
2. 保存必要的用户态执行状态。
3. 找到该 Thread 已保存的 Kernel Stack Pointer。
4. 切换到 Kernel Stack。
5. 建立 `struct thread_scall_regs`。
6. 调用 `thread_scall_handler()`。

其中最值得关注的是：

```
ldr x3, [x0, #THREAD_CTX_KERN_SP]
```

这条指令从 Thread Context 中取出已保存的 Kernel Stack Pointer。

`thread_a64.S` 中也明确包含了 `struct thread_scall_regs` 的栈空间建立、寄存器保存和调用 `thread_scall_handler` 的过程。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



为什么不能直接继续使用 TA User Stack？

因为 User Stack 属于用户态地址空间，其内容可以由 TA 修改。

如果 Kernel 依赖 User Stack 保存关键控制流状态，就会给低权限程序创造干扰内核运行的机会。

内核所需的 Stack 必须受到适当保护。

还有一个更深层的问题：

**Kernel Stack 不仅用于存放局部变量，也保存了执行控制流，包括返回地址、异常上下文以及嵌套调用链。**

因此 Kernel Stack 的完整性属于安全不变量，而不只是普通内存管理问题。

### **31.3.6 为什么 Syscall 结束时还需要保存 Kernel SP？**

假设有一条调用路径：

```
CA
 └─ TA-A
     └─ Syscall: OpenSession(TA-B)
         └─ TA-B
             └─ Syscall: Crypto
```

这条路径可能涉及同一个 Trusted Thread 中多层用户态执行上下文。

当 TA-B 进入 Kernel 时，Kernel 必须恢复 TA-B 对应的内核执行现场。

等 TA-B 返回后，Kernel 又要继续完成 TA-A 的 OpenSession。

这说明：

**Syscall 不仅发生在 User/Kernel 权限边界，也嵌在 OP-TEE 的 Thread、Session 和 TA Context 调用栈中。**

OP-TEE 的 AArch64 异常处理代码在 Syscall 返回前更新 Kernel SP，源码注释明确指出这与一个 TA 调用另一个 TA 的场景有关。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



# **31.4 Kernel Dispatcher：Syscall 如何找到正确的 C 函数？**

这是本章第二个重点。

## **31.4.1&#x20;**`thread_scall_handler()`**&#x20;为什么不直接调用 Crypto Handler？**

查看：

`core/arch/arm/kernel/thread.c`

在 4.11.0 中可以看到：

```
void __weak thread_scall_handler(
    struct thread_scall_regs *regs)
{
    /* ... */

    sess = ts_get_current_session();

    /* ... */

    assert(sess && sess->handle_scall);

    if (sess->handle_scall(regs)) {
        /* Return to user mode */
    } else {
        setup_unwind_user_mode(regs);
    }
}
```

这是保留关键结构的摘录。

最重要的是：

```
sess->handle_scall(regs)
```

请注意，它并没有在这里直接使用 Syscall Number 查询全局表。

它首先通过当前 Session 找到合适的 Syscall Handler。

为什么要这样设计？

因为并不是所有用户态执行代码都属于普通 User TA。

例如，`ldelf` 也运行在受控的用户态上下文中，但它需要的内核服务与普通 TA 并不完全相同。

所以可以把这里理解成：

```
Trusted Thread
      |
      v
Current TS Session
      |
      v
Session-specific handle_scall
      |
      +---- User TA Syscall Handler
      |
      +---- ldelf Syscall Handler
```

这个设计避免把所有特权内核接口都暴露给普通 User TA。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **31.4.2 为什么&#x20;**`ldelf`**&#x20;需要独立的 Syscall Table？**

因为 `ldelf` 需要管理程序加载，包括：

- 加载 Binary。
- 映射或解除映射内存。
- 设置映射权限。
- 对 ELF Segment 进行处理。

这些都是普通 User TA 不应该随意获得的权限。

如果我们把普通 TA 和 `ldelf` 放入同一张具有全部权限的 Syscall Table，会产生非常大的攻击面。

OP-TEE 4.11.0 在 `core/kernel/scall.c` 中分别定义：

```
static const struct syscall_entry
    tee_syscall_table[] = {
    /* ... */
};

static const struct syscall_entry
    ldelf_syscall_table[] = {
    /* ... */
};
```

这两张表甚至可以复用部分编号，但其含义取决于当前选定的 Handler。

**所以 Syscall Number 的安全含义，不是全局唯一的数字，而是数字与当前执行身份及分发域的组合。**

这也是一个非常值得借鉴的 OS 设计思想：同一条 Trap 路径可以服务不同用户态运行环境，但最终能力集合需要受到上下文约束。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **31.4.3&#x20;**`scall_handle_user_ta()`**&#x20;的核心工作**

继续看：

`core/kernel/scall.c`

核心逻辑可以简化为：

```
bool scall_handle_user_ta(
    struct thread_scall_regs *regs)
{
    size_t scn = 0;
    size_t max_args = 0;
    syscall_t scf = NULL;

    bb_reset();

    scall_get_max_args(regs, &scn, &max_args);

    if (max_args > TEE_SVC_MAX_ARGS) {
        scall_set_retval(regs, TEE_ERROR_GENERIC);
        return true;
    }

    scf = get_tee_syscall_func(scn);

    scall_set_retval(regs,
                     scall_do_call(regs, scf));

    return scn != TEE_SCN_RETURN &&
           scn != TEE_SCN_PANIC;
}
```

这是去掉 Tracing 和部分细节后的教学摘录。

这里需要理解四件事。

**第一：**`bb_reset()`

每次 Syscall 开始，都重置用于安全拷贝等操作的 Bounce Buffer 分配状态。

因此这类 Buffer 不应该被当作能够跨 Syscall 生命周期持有的普通持久内存。

**第二：Syscall Number Validation**

如果编号超出支持范围，Kernel 不应该访问越界的函数指针。

**第三：**`scall_do_call()`

它是通用分发逻辑与实际 C Handler 之间的 ABI 适配层。

**第四：特殊返回语义**

`TEE_SCN_RETURN` 和 `TEE_SCN_PANIC` 并不是普通的“执行 C 函数，然后返回 User TA”。

它们会结束或异常终止当前用户态执行过程。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



### **31.4.4 Syscall Table 的安全设计**

`get_tee_syscall_func()` 不是简单地把未经约束的输入用作数组下标。

4.11.0 实现具有范围检查、静态表大小断言和 `load_no_speculate()`：

```
if (num > TEE_SCN_MAX)
    return (syscall_t)syscall_not_supported;

return load_no_speculate(...);
```

这种设计同时考虑两种不同的威胁：

- **Architectural Bounds Safety：** 防止真正的越界读取和非法函数调用。
- **Speculative Execution Safety：** 降低错误路径上的瞬态执行风险。

后者并不意味着仅靠一个 `load_no_speculate()` 就能防止所有 Spectre 类攻击，但它说明 Syscall Dispatcher 已被视为重要的攻击边界。

**Staff Engineer 应该意识到：普通的&#x20;**`if (idx < count)`**&#x20;与完整的边界安全分析，不一定是同一回事。**

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



# **31.5 一个 Syscall 的 ABI 到底包含什么？**

讨论 ABI 时，很多人只关注 Syscall Number。

这远远不够。

OP-TEE Syscall ABI 至少包括：

| ABI 维度                 | 典型内容                               |
| ---------------------- | ---------------------------------- |
| Trap Mechanism         | `SVC` 或对应架构的同步陷入机制                 |
| Syscall Identification | 编号寄存器、编号定义                         |
| Argument Passing       | 参数寄存器、栈和参数数量                       |
| Data Types             | `size_t`、`unsigned long`、指针、固定宽度整数 |
| Structure Layout       | 字段宽度、对齐、Padding                    |
| Return Convention      | 结果寄存器、`TEE_Result`                 |
| Context Semantics      | 正常返回、Panic、User Mode Exit          |
| Service Semantics      | 错误码、副作用、Handle 生命周期                |

其中，跨 AArch32/AArch64 最容易发生问题的是数据类型。

## **31.5.1 为什么不能在 Syscall ABI 中随便使用&#x20;**`long`**？**

考虑：

```
struct request {
    unsigned long size;
    void *buffer;
};
```

在不同架构中，字段宽度可能不一致。

对于一个同时支持 32-bit TA 和 64-bit TA 的 Kernel，直接读取该结构体可能导致：

- 字段偏移不一致。
- 长度解释错误。
- 指针截断。
- 签名扩展错误。
- 结构体尾部 Padding 不一致。

上游的 `utee_syscalls.h` 明确限制了适合用于 Syscall 的参数类型，并强调结构体字段应使用固定宽度整数，长度字段建议使用 `uint64_t`。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



因此，一个比较合理的跨架构数据结构设计是：

```
struct example_request {
    uint32_t version;
    uint32_t flags;
    uint64_t offset;
    uint64_t length;
};
```

但需要说明：这只是 ABI 结构体设计示例。如果它必须引用 User Buffer，还需要定义跨架构的地址表达方式及其校验规则，不能直接假定任何 `uint64_t` 都是有效的用户地址。

## **31.5.2 为什么要区分 API ABI 与 Kernel Syscall ABI？**

举个例子：

```
GlobalPlatform API
    TEE_GenerateRandom()
             |
             v
OP-TEE libutee ABI
    _utee_cryp_random_number_generate()
             |
             v
Kernel Syscall ABI
    TEE_SCN_CRYP_RANDOM_NUMBER_GENERATE
             |
             v
Internal Kernel Interface
    syscall_cryp_random_number_generate()
             |
             v
Crypto Framework
    crypto_rng_read()
```

每层都有不同的稳定性要求。

GlobalPlatform API 对 TA 开发者提供统一语义。

`libutee` 可以进行参数转换、内部状态管理和错误语义处理。

Syscall ABI 是 TA Binary 与 Secure Kernel 之间的接口。

Crypto Framework 则可以随着内部架构演进而调整。

**这意味着我们可以重构内部 Crypto Framework，但不能未经评估就改变已发布 TA Binary 依赖的 Syscall 编号、布局或行为。**

这种分层正是 OS 长期演进的重要基础。

# **31.6 User Pointer Validation：整个 Syscall 安全性的关键**

现在进入本章的核心安全问题。

假设 User TA 执行：

```
TEE_GenerateRandom(buf, len);
```

这里有两个参数：

```
void *buf;
size_t len;
```

`len` 是用户态提供的整数。

`buf` 是用户态提供的虚拟地址。

Kernel 不能因为自己已经进入 S-EL1，就认为这个地址是安全的。

## **31.6.1 为什么不能直接解引用 User Pointer？**

考虑一个存在缺陷的 Handler：

```
TEE_Result syscall_example(void *user_buf, size_t len)
{
    memset(user_buf, 0, len);
    return TEE_SUCCESS;
}
```

如果 `user_buf` 指向的是不应该允许写入的内核地址，这段代码就可能破坏内核内存。

即使 User TA 无法在 S-EL0 访问该地址，也不代表 Kernel 进入 S-EL1 后访问它会被硬件阻止。

因此我们必须区分：

- 指针是不是来自 User TA。
- 指针所指向的地址是否有效。
- 该地址是否允许指定方向的访问。
- 该地址属于哪个 Memory Context。
- 地址区间是否跨越了不允许访问的 Region。
- 在实际访问期间，映射和内存内容是否仍然满足安全要求。

其中最后一点非常重要。

**Address Validation 只是在某个时间点建立了对地址访问权限的判断，不自动保证后续整个操作期间对象内容不会变化。**

## **31.6.2&#x20;**`copy_from_user()`**&#x20;的实现**

查看：

`core/kernel/user_access.c`

4.11.0 中的核心实现是：

```
TEE_Result copy_from_user(void *kaddr,
                          const void *uaddr,
                          size_t len)
{
    uint32_t flags =
        TEE_MEMORY_ACCESS_READ |
        TEE_MEMORY_ACCESS_ANY_OWNER;

    TEE_Result res = TEE_SUCCESS;

    uaddr = memtag_strip_tag_const(uaddr);

    res = check_user_access(flags, uaddr, len);

    if (!res && kaddr && uaddr) {
        enter_user_access();
        memcpy(kaddr, uaddr, len);
        exit_user_access();
    }

    return res;
}
```

`check_user_access()` 最终通过当前 User Mode Context 调用：

```
vm_check_access_rights(...)
```

判断访问权限。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



这里包含三个值得深入理解的设计点。

### **第一：Access Check 基于当前 User Mode Context**

OP-TEE 不只是做简单的：

```
ptr != NULL
```

或者：

```
ptr < USER_VA_END
```

它需要检查该地址区间在对应 User Mode Context 中的映射权限。

两个 TA 完全可以使用相同的虚拟地址，但这些地址可以映射到不同的物理内存。

所以真正有意义的是：

\\[ \operatorname{ValidAccess}(Context, VA, Length, Permission) \\]

而不只是：

\\[ \operatorname{ValidAddress}(VA) \\]

### **第二：**`ANY_OWNER`**&#x20;是一个安全语义**

`copy_from_user()` 使用 `TEE_MEMORY_ACCESS_ANY_OWNER`。

而 `copy_from_user_private()` 不使用这个 Flag。

两者并不等价。

前者允许访问符合条件的用户可访问区域，包括适当的共享映射；后者要求更严格的私有访问条件。

因此一个 Syscall 选择使用哪种 Copy Helper，实际是在做安全策略选择。

不能仅仅因为 `copy_from_user()` 可以成功，就把所有用户输入都视为调用 TA 私有的可信数据。

### **第三：为什么需要&#x20;**`enter_user_access()`**？**

访问用户内存可能受架构特定的安全控制约束。

在某些硬件配置下，内核态直接访问用户地址需要显式启用相应访问机制。

因此实现被分成两层：

```
Architecture-Neutral:
    check_user_access()
    copy_from_user()
    copy_to_user()

Architecture-Specific:
    enter_user_access()
    exit_user_access()
```

这正是 Core 和 Architecture Backend 的典型分工。

## **31.6.3 为什么需要 Bounce Buffer？**

假设一个安全服务接收如下请求：

```
struct request {
    uint32_t algorithm;
    uint32_t flags;
    uint64_t key_size;
};
```

如果 Kernel 直接在业务逻辑中反复读取 User Pointer：

```
if (req->algorithm == ALGO_AES) {
    /* ... */
}

if (req->flags & KEY_EXPORTABLE) {
    /* ... */
}
```

那么在存在共享映射或其他并发修改来源时，不同读取可能获得不同版本的数据。

更安全的典型设计是：

```
struct request local;

res = copy_from_user(&local,
                     user_req,
                     sizeof(local));
if (res)
    return res;

/* Validate and use local snapshot */
```

这就是 Snapshot 思想。

OP-TEE 的 Bounce Buffer 机制支持这类操作。

`bb_alloc()` 使用与 User Mode Context 关联的临时区域，并通过 `bb_reset()` 在新的 Syscall 入口重置分配状态。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



但是我们必须注意：

**Bounce Buffer 解决的是特定数据快照和临时存储问题，并不能自动解决所有并发问题。**

例如，如果两个并发请求修改同一个 Kernel Object，仍然需要正确的对象锁或其他同步机制。

另外，任何进入 Bounce Buffer 的敏感数据，都需要根据生命周期分析其清理与擦除要求。

# **31.7 真实案例：**`TEE_GenerateRandom()`**&#x20;的完整 Kernel Handler**

接下来把前面的调用链真正走完。

在：

`core/tee/tee_svc_cryp.c`

4.11.0 中的实现是：

```
TEE_Result syscall_cryp_random_number_generate(
    void *buf, size_t blen)
{
    TEE_Result res = TEE_SUCCESS;
    void *bbuf = NULL;

    bbuf = bb_alloc(blen);
    if (!bbuf)
        return TEE_ERROR_OUT_OF_MEMORY;

    res = crypto_rng_read(bbuf, blen);
    if (res != TEE_SUCCESS)
        return res;

    res = copy_to_user(buf, bbuf, blen);
    return res;
}
```

这是一个非常适合学习 Syscall 设计的例子，因为它虽然简单，却涉及多个安全原则。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **31.7.1 为什么不直接调用&#x20;**`crypto_rng_read(buf, blen)`**？**

考虑两种设计。

**设计 A：**

```
crypto_rng_read(user_buf, len);
```

**设计 B：**

```
kernel_buf = bb_alloc(len);

crypto_rng_read(kernel_buf, len);

copy_to_user(user_buf, kernel_buf, len);
```

设计 B 的优势在于：

- RNG Backend 不需要直接处理任意 User Pointer。
- Kernel 可以在受控的临时 Buffer 中生成结果。
- 拷贝用户数据的权限判断集中在 User Access Layer。
- Crypto Backend 与 User Memory Mapping 解耦。

代价是额外的内存占用和数据拷贝。

这是一种典型的 **Safety vs Zero-Copy Performance** 设计权衡。

对于随机数生成这样不需要大规模持续流式处理的接口，这种设计通常是容易接受的。

但如果对象变成大吞吐量 Secure DMA Engine，就需要重新评估 Zero-Copy 的安全性、Pinning、Cache Coherency 和设备访问权限。

## **31.7.2 这里有什么潜在的改进空间？**

假设调用者提供了一个不可写的 User Buffer。

当前调用顺序是：

```
bb_alloc()
    |
crypto_rng_read()
    |
copy_to_user()  -> Access Check
```

如果目标 Buffer 不可写，错误会在 `copy_to_user()` 阶段出现。

从代码可见，RNG 结果已经生成，但无法交付给调用者。

这不一定构成安全漏洞，但它提出了一个设计问题：

**是否应该在执行昂贵的操作之前验证 Output Buffer？**

进一步考虑一个带有不可逆副作用的 Syscall：

```
Increment Monotonic Counter
        |
        v
Return Updated Counter to User
```

如果已经增加 Counter，但 `copy_to_user()` 失败，会发生什么？

调用者看到失败，却无法确认系统状态是否已经改变。

这正是设计 Kernel Service 时必须考虑的 **Commit Point** 问题。

对于不可逆操作，仅仅“先检查再写入”也未必足够，因为检查后到写入之间仍可能发生状态变化。

需要根据服务性质设计事务、对象生命周期和故障恢复语义。

# **31.8 Session Identity、Handle 与 Resource Ownership**

前面我们解决了 User Pointer 的问题。

但是，Syscall 中还有另一类重要参数：

**Handle。**

例如：

```
_utee_invoke_ta_command(session_handle, ...);
```

这里的 `session_handle` 并不是一个内核可以无条件信任的地址或指针。

它实际上是用户态持有的一个资源引用。

## **31.8.1 为什么 Handle 不能被理解为普通整数？**

假设两个 TA：

```
TA-A -> Session Handle 0x1234

TA-B -> Session Handle 0x5678
```

如果 TA-B 在 Syscall 中传入：

```
0x1234
```

Kernel 不能只因为这个 Handle 在系统中存在，就允许 TA-B 使用它。

必须确认：

\\[ \operatorname{HandleValid}(CallerContext, Handle, Operation) \\]

也就是说，需要验证：

- Handle 是否存在。
- Handle 属于哪个资源命名空间。
- 当前 TA 是否有权引用这个资源。
- 对象是否仍然处于有效生命周期。
- 当前操作是否符合该对象的状态和访问权限。

## **31.8.2 看真实的 TA-to-TA Syscall**

在 4.11.0 的：

`core/tee/tee_svc.c`

`syscall_invoke_ta_command()` 中，可以看到：

```
struct ts_session *sess = ts_get_current_session();
struct user_ta_ctx *utc = to_user_ta_ctx(sess->ctx);
```

随后，通过当前 TA 的 Session List 获取目标 Session：

```
called_sess = tee_ta_get_session(
    (uint32_t)ta_sess,
    true,
    &utc->open_sessions);
```

然后建立调用身份：

```
clnt_id.login = TEE_LOGIN_TRUSTED_APP;

memcpy(&clnt_id.uuid,
       &sess->ctx->uuid,
       sizeof(TEE_UUID));
```

最终才进入：

```
tee_ta_invoke_command(...);
```

这些都是源码中的真实实现。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



特别注意两个细节。

### **细节一：Session 查找被限制在当前 TA 的资源集合中**

核心不是查找全系统任何一个数值相同的 Handle。

而是通过：

```
&utc->open_sessions
```

将资源引用与当前 TA Context 关联起来。

这是资源隔离的重要基础。

### **细节二：Client Identity 由 Kernel 构造**

`TEE_LOGIN_TRUSTED_APP` 和调用者 UUID 不是直接信任用户态传进来的字符串。

Kernel 根据当前已建立的 TA Context 构造 Identity。

这避免了 User TA 随意声明自己是另一个 TA。

但是，作为维护者仍要区分：**身份认证并不自动等于所有操作都获得授权。**

具体 PTA 或安全服务仍然需要判断该身份是否被允许执行目标 Command。

# **31.9 Syscall Error、Panic 与 User Mode Exit**

这是一个很容易在源码修改中被低估的问题。

普通 Syscall 的控制流类似：

```
TA
 |
 SVC
 |
 Kernel Handler
 |
 Return TEE_Result
 |
 ERET
 |
 TA
```

但是 `TEE_Panic()` 和 TA Return 的执行语义不同。

## **31.9.1&#x20;**`TEE_SCN_RETURN`**&#x20;不只是普通返回**

回顾 Syscall Number：

```
#define TEE_SCN_RETURN 0
#define TEE_SCN_PANIC  2
```

它们属于特殊 Syscall。

在 `core/kernel/scall.c` 中：

```
return scn != TEE_SCN_RETURN &&
       scn != TEE_SCN_PANIC;
```

意味着普通 Syscall 返回用户态，而这两类特殊 Syscall 需要退出当前用户态执行过程。

AArch64 的：

`core/arch/arm/kernel/arch_scall_a64.S`

对此有专门实现。

`syscall_sys_return()` 和 `syscall_panic()` 会通过专门的 Helper 修改保存的执行状态，让控制流返回之前的 Kernel 调用链，而不是直接回到原来的 TA PC。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **31.9.2 为什么不能简单让 Panic 返回错误码？**

假设 TA 执行了：

```
TEE_Panic(0xdead);
```

如果 Kernel 只是返回一个错误值，而让 TA 继续执行，就违反了 Panic 的语义。

因为 Panic 表示当前 TA 执行已经进入不能正常继续的状态。

需要让上层 TA Manager 感知：

- TA 是否已经终止。
- 当前命令是否失败。
- 是否需要销毁 TA Context。
- Open Session 是否应变为不可用。
- 哪些资源必须清理。
- 调用方最终应该看到什么 Error 和 Return Origin。

这解释了为什么 Panic 不应简单地被当作普通 Syscall Failure。

## **31.9.3 一个极其重要的错误传播问题**

考虑一个安全 Syscall：

```
User TA
   |
   v
syscall_secure_operation()
   |
   +-- Allocate Kernel Object
   |
   +-- Modify Secure State
   |
   +-- Copy Result to User
```

可能出现以下情况：

| 出错阶段               | 状态       | 应考虑的问题        |
| ------------------ | -------- | ------------- |
| 参数验证失败             | 尚无副作用    | 能否直接返回错误      |
| 对象分配失败             | 无对象或部分分配 | 如何清理          |
| 修改 Secure State 失败 | 可能部分执行   | 是否需要 Rollback |
| Copy Result 失败     | 操作可能已成功  | 如何报告真实状态      |
| TA Panic           | 用户态执行结束  | 如何清理并保持对象一致性  |
| RPC Failure        | 外部服务不确定  | 是否允许重试        |

这里不应该简单假设：

```
Error == No Side Effect
```

这是很多复杂 Kernel Bug 的根源。

**API 返回错误，不代表底层状态一定没有变化。**

对于 Secure Storage、Monotonic Counter、Key Provisioning 和硬件访问，这个问题尤其重要。

# **31.10 如何设计一个新的 OP-TEE Syscall？**

假设你需要为 SoC 增加一个安全硬件服务。

User TA 需要请求 Kernel 执行某种受控的硬件操作。

先不要立即在 Syscall Table 中增加编号。

我们应该先问：

**这项服务真的应该成为通用 Syscall 吗？**

## **31.10.1 先做架构选择**

可以考虑三种方式。

| 方案                | 适用场景                       | 主要代价           |
| ----------------- | -------------------------- | -------------- |
| 新增 Kernel Syscall | 通用 User/Kernel 能力，已有接口难以表达 | 扩大低层 ABI 与攻击面  |
| 增加 PTA Service    | 专有安全服务、有明确身份及 Command 权限   | 需要安全定义 PTA ABI |
| 使用已有 GP API / PTA | 已有接口能表达功能                  | 可能需要适配 Backend |

对于单个平台的专有硬件能力，通常应该优先评估 PTA，而不是直接向通用 Syscall Table 增加入口。

原因是：

Syscall 属于 OP-TEE 核心用户态 ABI，一旦公开并被 TA 使用，就可能产生长期维护责任。

PTA 也属于安全接口，但它允许把某些服务组织为 UUID、Command 和明确的客户端访问规则。

### **31.10.2 一个新接口应该满足什么要求？**

假设经过评审，我们确实决定新增一个通用 Syscall。

可以建立这样的接口契约：

```
struct service_request {
    uint32_t version;
    uint32_t flags;
    uint64_t operation;
    uint64_t input_length;
    uint64_t output_length;
};
```

这里仅展示接口结构，不是可以直接应用到上游的完整 Patch。

一个可靠的 Kernel Handler 应满足：

**输入约束**

- 所有长度都有上限。
- 检查整数溢出和缓冲区边界。
- 校验 Flag 和 Operation 枚举。
- 验证当前调用身份。
- 对输入结构使用可信快照。
- 明确 32/64-bit ABI。

**资源约束**

- 所有资源具有明确所有者。
- 成功与失败路径都能释放资源。
- 中途取消不会导致 Use-After-Free。
- 并发访问必须遵守锁顺序。
- 硬件状态能够在异常后恢复。

**安全约束**

- Kernel 不应根据用户提供的任意 PA 执行访问。
- 输出地址必须经过权限检查。
- 不允许泄露内核地址、密钥或其他 TA 的资源。
- 权限判断不能被非可信调用者绕过。
- 对不可逆操作定义明确的 Commit Point。

**兼容性约束**

- 新编号不破坏已有编号。
- 不随意改变已有结构体布局。
- 明确老版本 TA 如何与新 Core 交互。
- 支持的 Config 和 Architecture Backend 必须清楚。

## **31.10.3 新增 Syscall 需要修改哪些源码？**

至少需要审查以下位置：

| 位置                         | 修改/检查内容                             |
| -------------------------- | ----------------------------------- |
| `tee_syscall_numbers.h`    | 编号分配                                |
| `utee_syscalls.h`          | 用户态函数原型                             |
| `utee_syscalls_asm.S`      | Wrapper 声明和参数数量                     |
| `core/kernel/scall.c`      | Dispatcher Table                    |
| `core/tee/` 或适当的 Kernel 模块 | Handler 实现                          |
| `core/include/`            | Kernel Service Interface            |
| `libutee/`                 | API Wrapper（如需要）                    |
| Architecture Backend       | Trap/ABI 支持和寄存器适配                   |
| `optee_test`               | Positive、Negative、Concurrency Tests |
| API/ABI 文档                 | 兼容性与行为描述                            |

但这只是代码位置上的检查表。

真正完整的 Impact Analysis 还应该回答：

> 如果这个 Syscall 修改了一个正在被其他 CPU 使用的 Secure Hardware Resource，系统是否还能保证资源状态和安全隔离？

这才是架构级别的问题。

# **31.11 Arm 与 RISC-V Syscall Architecture 如何抽象？**

你目前的工作与 RISC-V OP-TEE 密切相关，因此这一节非常值得单独讨论。

我们不把它写成某个 RISC-V 分支已经具备的具体功能，而是讨论 RISC-V OP-TEE Backend 应该如何设计相同的抽象。

## **31.11.1 哪些部分应该保持 Architecture-Neutral？**

可以保持通用的模块有：

```
OP-TEE Generic Syscall Layer
    |
    +-- Syscall Number
    +-- Syscall Table
    +-- Kernel Handler
    +-- User Pointer Validation Policy
    +-- Session Identity
    +-- Resource Ownership
    +-- Error Semantics
```

这些不应该因为 CPU 从 Arm 换成 RISC-V 而整体重写。

真正需要架构适配的主要是：

```
Architecture Backend
    |
    +-- Trap Instruction
    +-- Trap Entry / Return
    +-- Register Calling Convention
    +-- User/Kernel Stack Transition
    +-- CSR / CPU State Management
    +-- User Memory Access Mechanism
    +-- Address Space Activation
```

## **31.11.2 RISC-V 上的特殊挑战**

RISC-V 中，User Mode 发出的 `ecall` 根据 Trap Delegation 和具体执行环境，可能被交付给相应的更高权限模式。

但是这里有一个非常重要的区分：

**User TA 发起的 Syscall，与 Linux 调用 SBI 进入 OpenSBI，是两种不同的服务语义。**

例如：

```
Linux S-mode
    |
    | SBI ecall
    v
OpenSBI / SBI Implementation
```

与：

```
User TA U-mode
    |
    | ecall
    v
TEE Kernel / Supervisor Trap Handler
```

即使都使用 `ecall` 指令，也不能将二者混为同一个 ABI。

在 RISC-V OP-TEE 移植中，需要根据 Secure Domain、Trap Delegation 和平台的权限模型设计 User TA → TEE Kernel 的 Trap 路由。

具体要回答：

1. User TA 运行在什么权限模式？
2. 该模式的 `ecall` 应被哪个 Trap Handler 接收？
3. Trap 进入时，如何识别当前 Secure Domain 和 TA Context？
4. 如何从用户栈切换到内核栈？
5. 如何避免与 SBI Calling Convention 混淆？
6. 如何处理多 Hart 下的 Per-Hart Trap State？
7. 如何恢复用户态执行现场？
8. 如何保证共享内存、MMU 和 SMMPT 等隔离机制在 Syscall 前后持续有效？

最后一点尤其重要。

**Syscall Context Switch 的正确性，不仅是寄存器能够恢复，还要求所有能够影响访问权限的状态满足一致的安全不变量。**

这与之前研究的 CoVE Domain Switch、RDSM 以及系统级内存保护具有相通的设计原则，但不能直接认为两者采用相同的实现机制。

# **31.12 Hands-on：三个建议完成的源码实验**

这三个实验不需要一开始就修改真实硬件，可以先在可用的 OP-TEE QEMU 环境中完成。

## **Lab 1 — 追踪一次真实的 Random Syscall**

目标：从 User TA 一直追踪到 `crypto_rng_read()`。

建议按照这个顺序设置断点：

```
TEE_GenerateRandom
       |
_utee_cryp_random_number_generate
       |
el0_svc
       |
thread_scall_handler
       |
scall_handle_user_ta
       |
scall_do_call
       |
syscall_cryp_random_number_generate
       |
crypto_rng_read
```

记录：

- Syscall Number。
- `x0`、`x1`、`x8`。
- `SP_EL0`、Kernel SP。
- `ELR_EL1`、`SPSR_EL1`。
- 当前 `ts_session`。
- 当前 User Mode Context。
- `copy_to_user()` 的地址权限检查结果。

验证问题：

**在这个 Syscall 执行期间，OP-TEE 是否发生了 World Switch？如果没有，为什么？**

预期答案：这条纯 Secure Kernel RNG 路径不要求每次进行 Normal/Secure World Switch，但是否触及其他平台服务，要以具体 RNG Backend 为准。

## **Lab 2 — Malicious User Pointer**

目标：理解 User Pointer Validation。

设计几种用户输入：

| 测试输入          | 希望验证的行为                 |
| ------------- | ----------------------- |
| 正常可写 Buffer   | 正常生成随机数                 |
| 只读 Buffer     | 拒绝不允许的写入                |
| 未映射地址         | 返回错误或按 API 语义终止 TA      |
| 跨越 Mapping 边界 | 不得越界写入                  |
| 超大长度          | 不得触发整数溢出或内核内存破坏         |
| 非法地址与零长度组合    | 验证实际 API 与 Helper 的边界语义 |

注意 `TEE_GenerateRandom()` 失败时可能触发 `TEE_Panic()`。

因此这个实验应该观察：

- Kernel Handler 返回什么。
- `libutee` 如何处理。
- TA 是否继续运行。
- Client 侧最终接收到什么结果。

## **Lab 3 — Syscall ABI & Compatibility Review**

目标：建立维护者思维。

选择一个现有 Syscall：

```
_utee_storage_obj_read(...)
```

假设希望增加一个新的 Flags 参数。

需要完成一个设计文档，回答：

- 能否直接修改现有参数列表？
- 旧版 TA Binary 将如何工作？
- 是否应新增一个 Syscall Number？
- 能否通过已有参数结构扩展？
- 对 AArch32 和 AArch64 有什么影响？
- 如何验证新的 ABI 不会让老版本 TA 产生错误解释？
- 对 `ldelf` 的独立 Syscall Table 是否有影响？
- 对 OP-TEE Storage Backend 是否有影响？

最终应形成一份简短的 ABI Compatibility Review，而不只是写出能够编译通过的代码。

# **31.13 Chapter 31 — Staff Engineer 级综合面试题**

这一部分我安排 **12 道题**。

题目的设计目标不是检查是否记得 `scall_do_call()` 的名称，也不是考察某个寄存器的固定值。

而是考察：架构理解、安全思维、抽象设计、并发分析、错误处理和影响范围判断。

每道题后面都给出参考分析方向。正式自测时，建议先独立回答，再展开参考答案。

## **Question 1 — 为什么 OP-TEE Syscall 不能只依赖 TA Signing 来保证安全？**

**场景：**

有人提出：

“OP-TEE 的 User TA 都经过签名认证。既然代码是我们认证过的，那是不是可以去掉部分 Kernel Syscall 的 User Pointer 和 Handle Validation，提升性能？”

你是否同意？如何进行安全论证？

展开参考分析

## **Question 2 — Syscall 接口能否做到真正 Zero-Copy？**

**场景：**

Secure Hardware Accelerator 需要处理 16 MB Buffer。

当前设计：

```
User Buffer -> Kernel Buffer -> DMA
```

性能不达标。

有人建议让硬件直接 DMA 访问 TA User Buffer。

请设计一个可靠的 Zero-Copy Syscall，并分析在 SMP、Cancellation、TA Panic、DMA Timeout 下如何保证安全。

参考分析方向：需要说明 User VA、PA、IOVA 的关系，内存对象 Pinning、访问授权、Cache Coherency、IOMMU/SMMPT、DMA Completion，以及取消映射和释放资源的正确顺序。尤其要避免设备仍然访问已经释放或重新分配的内存。

## **Question 3 — User Pointer Validation 是否存在 TOCTOU？**

**场景：**

Kernel 执行：

```
check_user_access(..., user_ptr, len);

/* Some work */

process_data(user_ptr, len);
```

你认为它安全吗？

假设地址属于 Shared Memory，并且 Normal World 可以并发修改 Buffer。

参考分析方向：区分映射有效性与内容稳定性；说明为什么一次 Permission Check 不意味着内容不可变；设计可信快照、固定映射、对象生命周期约束；对于超大 Buffer，分析分块处理是否会引入跨块语义不一致。

## **Question 4 — 两个 TA 是否可以共享同一个 Syscall Handle？**

**场景：**

TA-A 创建了 Hardware Crypto Session，获得 Handle `H`。

随后 TA-B 获得了相同的 Handle 数值。

如果 Kernel 的资源查找只检查 `H` 是否存在，会出现什么问题？

你会如何设计 Handle Namespace？

参考分析方向：Handle 不是授权证明。应考虑 Context-scoped Handle Table、Generation Counter、Reference Count、Capability Transfer Policy、防止 Use-After-Free 和 ABA；还要考虑 TA Panic 后旧 Handle 是否可能错误地指向新对象。

## **Question 5 — 一个 Syscall 执行过程中发生 Foreign Interrupt，会怎么样？**

**场景：**

TA 正在执行：

```
TA -> Syscall -> Kernel Crypto Handler
```

此时发生 Foreign Interrupt。

它可能导致 Trusted Thread Suspend，随后 Normal World 调度其他任务。

请分析：

- Kernel Stack 如何保存？
- Syscall 执行状态如何恢复？
- 哪些 Lock 不允许跨 Suspend 持有？
- 如果当前 Handler 正在修改共享 Kernel State，该怎么办？

参考分析方向：结合 Trusted Thread Suspend/Resume、Exception Mask、Spinlock、Mutex、Per-CPU State；区分“中断到达”和“当前状态允许真正交还执行权”。不能假定任意内核指令都可以无条件安全地被挂起并跨世界返回。

## **Question 6 — Syscall 成功修改了硬件状态，但向 TA 返回结果失败**

**场景：**

```
Syscall
  |
  +-- Program Hardware Key Slot
  |
  +-- Update Counter
  |
  +-- copy_to_user() fails
```

此时你如何定义 API 语义？

是否可以简单返回 `TEE_ERROR_BAD_PARAMETERS`？

参考分析方向：引入 Commit Point、幂等性、操作 ID、状态查询、事务或两阶段提交思想。解释哪些操作可以 Rollback，哪些不可逆。错误码必须准确表达调用者能够安全做出的判断，而不能制造“失败意味着没有副作用”的错误假设。

## **Question 7 — 如何保证 Syscall ABI 在 32/64-bit 之间兼容？**

**场景：**

一个 OP-TEE Core 运行 AArch64。

系统同时支持 32-bit 和 64-bit User TA。

新增 Syscall 需要处理：

```
struct request {
    void *buffer;
    long offset;
    size_t length;
};
```

你认为这个接口设计有哪些问题？

如何修正？除了结构体，还需要检查哪些底层实现？

参考分析方向：固定宽度字段、Padding、Alignment、Sign Extension、用户地址表达、长度溢出、Calling Convention、栈传参、返回值；同时检查编译器 ABI、Wrapper 和 Kernel Dispatcher 的参数转换。

## **Question 8 — 为什么&#x20;**`ldelf`**&#x20;和 User TA 不应该使用相同的 Syscall Capability Set？**

**场景：**

为了减少代码重复，有人提出将 `ldelf_syscall_table` 与 `tee_syscall_table` 合并。

只保留一张表，通过参数判断当前请求是否允许。

你如何评审这个方案？

参考分析方向：分析 Separation of Privilege、Attack Surface、Capability Domain、Context-sensitive Authorization、维护复杂度。可以共用底层 Service Implementation，但不应因此无条件开放 Loader 的内存管理能力。要说明合并后的权限验证如何证明完备，以及与保留独立表相比有什么实际收益。

## **Question 9 — Syscall Dispatcher 面临哪些 Speculative Execution 风险？**

**场景：**

Kernel 使用：

```
if (scn <= MAX)
    handler = table[scn];
```

团队认为已经足够安全。

你需要评审该代码。

除了普通 Bounds Check，你还会考虑什么？

参考分析方向：瞬态执行、Spectre 类 Bounds Check Bypass、间接分支、敏感数据访问、不同 CPU 的硬件防护；分析 Barrier/Speculation-safe Load 的作用与限制。还需认识到防护必须结合具体硬件和编译代码，而不是依赖某个宏的名字。

## **Question 10 — RISC-V OP-TEE 如何设计自己的 Syscall ABI？**

**场景：**

你要将 OP-TEE User TA Runtime 移植到一个具有 Secure Domain 隔离机制的 RISC-V SoC。

你已经有 OpenSBI、Kernel Trap Handler 和 TA VM。

请设计完整的 User TA Syscall Path。

要求说明：

- `ecall` 如何路由。
- Syscall Number 和参数使用什么约定。
- 如何与 SBI ABI 区分。
- Per-Hart Kernel Stack 如何管理。
- TA Address Space 如何切换。
- 返回用户态时有哪些安全不变量。
- 如何测试多个 Hart 并发调用。

参考分析方向：不能直接照搬 Linux SBI。应设计独立的 TA-to-TEE ABI，检查 Trap Delegation、Hart-local State、Session Identity、页表与安全域访问权限，并说明 Core Generic Syscall Logic 与 Architecture Backend 的分工。

## **Question 11 — 如何在不阅读全部源码的情况下评估一个 Syscall Patch？**

**场景：**

Code Review 中有一个 Patch：

```
- res = copy_from_user_private(kbuf, ubuf, len);
+ res = copy_from_user(kbuf, ubuf, len);
```

作者声称：

“这是一个 Bug Fix。之前不支持 Shared Memory，现在可以了。”

你会问哪些问题？

参考分析方向：先判断该服务是否设计为允许 Shared Memory；分析 Owner 约束、Normal World 并发修改、数据 Snapshot、是否涉及密钥材料、源与目标缓冲区是否可别名、下游操作是否依赖私有内存，以及是否可能破坏 TA 间隔离。一个看似简单的 Helper 替换可能改变整个服务的安全语义。

## **Question 12 — 设计一个可长期维护的 OP-TEE Syscall Security Framework**

**场景：**

假设你成为 OP-TEE Core Maintainer。

你发现不同的 Syscall Handler 对 User Pointer、Handle、Identity、Memory Length 的校验方式不完全一致。

你想设计一套更统一的 Syscall Security Framework。

但是系统中存在：

- User TA
- `ldelf`
- PTA
- Crypto
- Storage
- Shared Memory
- Architecture-Specific User Access

请提出一个渐进式重构方案。

要求：

1. 减少重复检查代码。
2. 不破坏已有 ABI。
3. 不扩大攻击面。
4. 不引入明显性能回退。
5. 保持 Architecture-Neutral。
6. 能够通过测试证明兼容性。

参考分析方向：首先建立 Threat Model、API Contract 和 Invariant Catalog；识别通用 Pointer/Handle/Identity 验证逻辑；区分必须由 Handler 负责的业务授权与可由框架统一处理的基础检查；使用增量迁移、Differential Testing、Fuzzing、跨配置回归和性能测量来控制重构风险。最重要的是不要把不同权限语义强行压缩成一个过度通用的 API。

# **31.14 如何评价对本章的掌握程度？**

我建议按照下面的标准来验收。

| 能力等级                | 判断标准                                                 |
| ------------------- | ---------------------------------------------------- |
| L1 — Architecture   | 能解释 User TA 为什么需要 Syscall，以及与 SMC/RPC 的区别            |
| L2 — Implementation | 能完整追踪 `TEE_GenerateRandom()` 到 Kernel Crypto Handler |
| L3 — Security       | 能分析 Pointer、Handle、Identity、TOCTOU、Panic 和错误传播       |
| L4 — Maintainer     | 能设计新的 Syscall、评估 ABI 与跨模块影响，并提出验证方案                  |

其中，**L4 不要求记住全部 Syscall Number，但要求看到一段 Syscall Handler 代码时，能够主动识别它可能破坏的系统安全不变量。**

### **本章的五个核心结论**

1\. **Syscall 是安全边界，不只是函数分发。** Trap 完成权限转换，而 Kernel 还必须独立完成校验和授权。

2\. **Syscall 具有多层 ABI。** GlobalPlatform API、`libutee` ABI、Kernel Syscall ABI 和内部服务接口应该分别管理。

3\. **当前执行上下文决定可访问的能力集合。** `ts_session`、`user_ta_ctx`、独立的 `ldelf` Dispatcher 和 Resource Ownership 都是其组成部分。

4\. **User Pointer 和 Handle 不能直接信任。** Pointer 需要检查映射与访问权限；Handle 需要验证归属、状态和生命周期；两者还涉及并发及 TOCTOU。

5\. **Syscall 的错误处理是状态机问题。** 成功、失败、取消、Panic 和异常退出不能破坏资源与安全状态的一致性。

最后，我认为本章最有价值的一道考题其实是：

> **如果你被要求对 OP-TEE 的整个 Syscall Framework 进行一次架构重构，在不破坏 TA ABI 的前提下，你会保留哪些设计，修改哪些设计，又将如何证明修改后的安全性没有下降？**

要真正回答这道题，就必须把本章与前面的 Thread、Context、Memory、TA Manager、Session，以及后面的 Crypto、Storage 全部联系起来。

而这也正是我们学习 OP-TEE OS Internals 的最终目的：**不只是理解一个函数如何工作，而是理解它为什么必须这样工作，以及如何在修改它之后仍然保证整个系统的正确性。**
