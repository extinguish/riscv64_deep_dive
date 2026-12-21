# 从 UART 到 Linux，再到 OP-TEE

**16 Hart RISC-V 服务器 SoC · AIA 中断路径与硅前推演**

设想验证同事给了你一段波形。UART 的中断线一直为高，APLIC 的 pending 已经是 0，Hart 5 却在执行 OP-TEE。串口暂时没有收到字符。你会把问题报给哪一组？

这三个观测可以同时出现在一条**完全正常**的中断路径上。关键证据是 APLIC 是否已经发出过 MSI、谁执行了第一次 `stopei` 写操作，以及 Linux 最终有没有读走 UART FIFO 里的数据。

```mermaid
flowchart TD
  A["UART0 · RX FIFO 达到 8 字节"] -->|"高电平 IRQ"| B["APLIC · 源 10"]
  B -->|"MSI 0x28028000 / 45"| C["Hart 5 · IMSIC S 文件"]
  C -->|"SEIP"| D["S 级向量 · cause 9"]
  D --> E["Linux · 认领 45，分发 IRQ 73"]
  E -->|"读 RBR"| A
  E -->|"EOI 写源号 10"| B
```

### 怎样读这份讲义

| 章节 | 需要解决的工程问题 |
|---|---|
| 01–03　编号与启动 | 源 10、Hart 5、EIID 45、cause 9 和 IRQ 73 如何关联？ |
| 04–06　Linux 配置 | 设备树如何转成 IRQ domain、MSI 消息和真实寄存器值？ |
| 07–13　一次接收 | 从第八个字节入 FIFO，到两层中断分发、读 RBR、EOI 和返回。 |
| 14–18　切换到 OP-TEE | 同一个 S 文件由谁认领？如何挂起、返回、恢复？ |
| 19–21　硅前排查 | 按第一处不符合预期的证据定位，估算延迟，复核设计。 |

> **快速翻阅**　先看第 13 节的波形、第 17 节的跨域交接和文末的完整执行记录，再按需返回各节。

> **使用范围**　这是一份基于公开规范和固定版本源码的纸面推演。全部地址、路由、线程号和时序均用于演算，未在目标芯片或仿真器上实测。代码旁的链接直接定位到所读版本。

---

## 01　把五个编号放回各自的空间

假设 Linux 正运行在逻辑 CPU 5 上，UART0 归 Linux 管理。使用 RV64、小端、S-mode、`V=0`，没有外部中断注入，也没有更高优先级的竞争中断。后面再逐项放宽假设。

### 01.1　从串口线到 Linux 描述符

| 这一级看到的值 | 含义 | 从哪里得到 |
|---|---|---|
| Source ID **10** | APLIC 的第 10 路物理输入 | SoC 连线、DT 的 `interrupts` |
| Hart Index **5** | S 域 target 中的目的索引 | IMSIC 页地址及平台拓扑 |
| EIID **45** | 目的 S 文件中的本地向量 | Linux IMSIC 分配器 |
| Interrupt Code **9** | Supervisor External Interrupt，简称 SEI | Hart 硬件写入 `scause` |
| Linux IRQ **73** | 这个串口在当前内核里的 virq | IRQ core 分配，驱动收到 `port->irq` |

**容易看错的地方**是把这五项当成一串改名操作。APLIC 确实把输入 10 映射成投往某页的数据 45。Hart 只收到外部中断条件，写下 9。Linux 读取 IMSIC 后才能找回 45，再查表找到 73。中间没有任何一步能通过加减常数完成。

### 01.2　为什么必须把 Hart 写进记录

本例刻意设定 `CPU 5 = mhartid 5 = S 域 Hart Index 5 = M 域 Hart Index 5`，且页表项顺序从 0 开始连续排列。实际系统还可能有 OpenSBI 的稠密 hartindex。它们各自有映射规则，不能凭数值相等推导。

例如 CPU 5 的 S 文件和 CPU 6 的 S 文件都可以有 EIID 45，所对应的设备却完全不同。记录 `(CPU, file, EIID, 时刻)` 才能覆盖 IRQ 迁移的情况。

> **一个很实用的反推**　看到 `scause=0x8000000000000009` 只能确认曾进入 S 外部中断。若波形中缺少目标页地址、claim 返回值和当时的向量映射，就无法把这次 trap 归因到 UART。

**源码与规范**　[AIA §3.1、§3.6、§4.9.1](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=23) · [Linux 将 DT 顺序换算成 CPU 与 MSI 页](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L813-L853) · [本地向量表](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L361-L388)

---

## 02　顺着设备树找到四条连接

这里假定固件用设备树描述平台。先读**固件接收的原始 DT**，再读传给 Linux 的最终 DT。M 域节点可能已被固件保留或禁用。下例为教学片段，省略父总线、CPU 节点、M 文件定义、时钟和兼容串前缀等，不能直接编译为整板 DTB。

```dts
aplic_m: interrupt-controller@c000000 {
    compatible = "riscv,aplic";
    reg = <0 0x0c000000 0 0x4000>;
    interrupt-controller; #interrupt-cells = <2>;
    riscv,num-sources = <63>; msi-parent = <&imsic_m>;
    riscv,children = <&aplic_s>;
    riscv,delegation = <&aplic_s 1 63>;
};
aplic_s: interrupt-controller@d000000 {
    compatible = "riscv,aplic";
    reg = <0 0x0d000000 0 0x4000>;
    interrupt-controller; #interrupt-cells = <2>;
    riscv,num-sources = <63>; msi-parent = <&imsic_s>;
};
imsic_s: interrupt-controller@28000000 {
    compatible = "riscv,imsics";
    reg = <0 0x28000000 0 0x80000>;
    interrupt-controller; #interrupt-cells = <0>;
    msi-controller; #msi-cells = <0>; riscv,num-ids = <255>;
    riscv,guest-index-bits = <3>; riscv,hart-index-bits = <4>;
    interrupts-extended = <&cpu0_intc 9>, <&cpu1_intc 9>,
        /* 依次补齐 CPU 2 至 14 */ <&cpu15_intc 9>;
};
serial@84000000 {
    compatible = "ns16550a"; reg = <0 0x84000000 0 0x10000>;
    interrupt-parent = <&aplic_s>; interrupts = <10 4>;
};
```

**顺着 phandle 读。** 串口接 S 域输入 10，第二个 cell 的 4 是 Linux 高电平标志。S 域的 MSI 目的控制器是 `imsic_s`。S 文件通过每个本地 INTC 的 9 号入口送达 Hart。M 域把 1 至 63 号源交给第一个子域，包含 10。此处整段委托只用于教学，产品应按设备归属划分。

**源码与规范**　[APLIC 委托格式](https://github.com/torvalds/linux/blob/v6.12/Documentation/devicetree/bindings/interrupt-controller/riscv,aplic.yaml#L65-L93) · [MSI 模式范例](https://github.com/torvalds/linux/blob/v6.12/Documentation/devicetree/bindings/interrupt-controller/riscv,aplic.yaml#L151-L171) · [IMSIC 拓扑字段](https://github.com/torvalds/linux/blob/v6.12/Documentation/devicetree/bindings/interrupt-controller/riscv,imsics.yaml#L69-L109) · [触发类型转换](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-main.c#L33-L64)

---

## 03　OpenSBI 在两个不同位置做委托

先把 Hart 的特权级路由和 APLIC 的源管理分开。前者按中断类别设置，后者按物理来源设置。两者任缺其一，Linux 都可能收不到预期的 UART SEI。

### 03.1　每个 Hart 何时允许 S-mode 接管 SEI

OpenSBI v1.7 的 `sbi_init.c` 在冷启动和暖启动路径中分别进入 `sbi_hart_init()`、`sbi_irqchip_init()`。沿 `sbi_hart_init()` 找到 `delegate_traps()`。在支持 S 的路径里，下面是与本例直接有关的两行源码，中间还会加入其他中断位。

```c
interrupts = MIP_SSIP | MIP_STIP | MIP_SEIP;
/* 省略其余委托策略 */
csr_write(CSR_MIDELEG, interrupts);
```

读回目标 Hart 的 `mideleg & 0x200`。这一位允许 SEI 按 S 级规则处理。它不负责把 M 文件中的 MEI 转成 SEI，也没有携带 UART 对应的 10。只看 boot Hart 的打印，无法证明 Hart 5 经暖启动后具备同样的状态。

### 03.2　APLIC 的第 10 路源由谁控制

`irqchip_aplic_cold_init()` 先调用 `fdt_parse_aplic_node()`，再调用 `aplic_cold_irqchip_init()`。解析器从 `riscv,children` 的排列找到子域编号，从委托三元组取开始和结束源号。初始化代码先关闭域、清使能、初始化各源，再把委托信息写回对应源。

| 核对位置 | 本例读数或动作 |
|---|---|
| M 域 `sourcecfg[10]` | `0x0c000028`，D 位为 1，child index 为 0，值 `0x400` |
| S 域 `sourcecfg[10]` | Linux 配置后在 `0x0d000028` 读到 Level1 编码 `0x6` |
| 根域 MSI 地址配置 | 从 M/S 两套 IMSIC 描述取得布局，检查是否锁定、固定或可写 |
| M 级 IMSIC 驱动 | `irqchip_imsic_cold_init()` 仅继续处理目标为 M 的节点 |

> **判定**　如果 M 域 D=0 或子域号错了，优先查固件的 DT 和委托写入。反复调整 Linux 的 `sie.SEIE` 无法把源 10 交给正确的 S 域。

**源码与规范**　[冷启动](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_init.c#L258-L290) · [暖启动](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_init.c#L421-L442) · [delegate_traps](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_hart.c#L209-L246) · [APLIC 入口](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/irqchip/fdt_irqchip_aplic.c#L19-L37) · [FDT 解析](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/fdt/fdt_helper.c#L691-L766) · [硬件编程](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/irqchip/aplic.c#L192-L259) · [M 文件](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/irqchip/fdt_irqchip_imsic.c#L61-L80)

---

## 04　先让每个 CPU 知道怎样接收外部中断

启动期间，Linux 需要搭好两种关系。一种把本地 cause 9 接到 IMSIC 处理程序，另一种让设备可以申请一个目的 CPU 和一个本地 ID。只看到 IMSIC 的启动日志，还不能推出串口已完成第二步。

### 04.1　早期路径建立本地入口

1. `arch/riscv/kernel/head.S` 把 `handle_exception` 地址写入 `CSR_TVEC`。本文 S 内核下对应 `stvec`，采用 Direct 入口。
2. `riscv_intc_init_common()` 创建本地 `intc_domain`。检测到 `SxAIA` 时，通过 `set_handle_irq()` 注册 `riscv_intc_aia_irq`，这决定了运行时会读 `stopi`。
3. `imsic_early_dt_init()` 解析拓扑。`imsic_early_probe()` 在本地 INTC 域为 `RV_IRQ_EXT=9` 建立映射，再为得到的父 IRQ 挂接 `imsic_handle_irq` 这个 chained handler。
4. 每个 CPU 上线时，`imsic_starting_cpu()` 使能该 CPU 的父 IRQ。[riscv_intc_irq_unmask](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-intc.c#L60-L66) 在本 Hart 置位 `sie[9]`。随后同步本地向量状态，再用 `imsic_local_delivery(true)` 配置阈值和投递。SMP 路径还单独处理 IPI。

### 04.2　后续路径给设备建立分配器

`imsic_irqdomain_init()` 创建作为 MSI 父域的 `imsic->base_domain`。APLIC 驱动的 `aplic_probe()` 在 DT 路径看见 `msi-parent`，选择 `aplic_msi_setup()`，建立类型为 `DOMAIN_BUS_WIRED_TO_MSI` 的设备 IRQ 域。

这里的“父”容易混淆。**INTC 的父 IRQ** 是进入 IMSIC 解复用程序的入口。**IMSIC 作为 MSI 父域** 描述 UART 这条 IRQ 在分配时需要向谁索取向量。它们分别回答“CPU 进来先调用谁”和“设备的向量从哪里分配”。

> **可以排除什么？** Hart 5 的 IMSIC IPI 能用，只能说明相关文件和一部分本地路径可用。Linux 为 IPI 预留 local ID 1，处理时走独立分支。它无法验证第 10 路 APLIC、EIID 45 或 UART 的设备 IRQ 映射。

**源码与规范**　[stvec](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/head.S#L180-L191) · [本地 INTC](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-intc.c#L177-L193) · [CPU 上线](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L108-L128) · [早期注册](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L142-L204) · [MSI 父域](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-platform.c#L313-L339) · [模式选择](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-main.c#L182-L209) · [APLIC 子域](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L249-L275)

---

## 05　设备树里的 10 怎样变成 IRQ 73

用 Linux v6.12 的通用 OF 8250 路径。把创建映射、安装处理函数和写硬件分开读。重复查询可能复用已有映射，具体回调时间也会受 probe 顺序和激活策略影响。

### 05.1　分配一条层次化 IRQ

| 顺序 | 源码切入点 | 此时知道了什么 |
|---|---|---|
| 1 | [8250_of.c](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_of.c#L110-L126) → [serial_port.c](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/serial_port.c#L260-L297) | 获取端口属性，经 `platform_get_irq` 取第 0 个中断。 |
| 2 | [platform.c](https://github.com/torvalds/linux/blob/v6.12/drivers/base/platform.c#L175-L195) → [of_irq_get](https://github.com/torvalds/linux/blob/v6.12/drivers/of/irq.c#L449-L469) | 解析到 S-APLIC。父域未就绪时可以返回 `-EPROBE_DEFER`。 |
| 3 | [irq_create_fwspec_mapping](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/irqdomain.c#L896-L979) | [翻译器](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-main.c#L66-L81) 得到 hwirq 10、type 4。未有映射时走 wired-to-MSI 分配。 |
| 4 | [msi_device_domain_alloc_wired](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/msi.c#L1513-L1534) | `icookie.value = (4ULL << 32) \| 10`，APLIC 从低 32 位取回源号。 |
| 5 | [msi_domain_alloc](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/msi.c#L700-L729) → [imsic_irq_domain_alloc](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-platform.c#L144-L163) | 假定内核分到 virq 73，父域再分到 CPU 5 的 local ID 45。 |

同一条 IRQ 的 `irq_desc` 可串起多层 `irq_data`。本版本的 IMSIC 父域把 **virq 的数值也用作该层 hwirq**，见实际调用中的两个 `virq`。这是 Linux 的实现选择，和 AIA 对外部中断编号的定义无关。

```c
/* v6.12 的两处关键调用，摘自同一个分配函数 */
vec = imsic_vector_alloc(virq, cpu_online_mask);
irq_domain_set_info(domain, virq, virq, &imsic_irq_base_chip, vec,
                    handle_simple_irq, NULL, NULL);
```

### 05.2　安装 UART 处理函数

打开端口时，`serial8250_do_startup()` 调用 `up->ops->setup_irq()`。通用实现走 `univ8250_setup_irq()`、`serial_link_irq_chain()`。第一次建立该链时通过 `request_irq()` 注册 `serial8250_interrupt`。共享同一 IRQ 的端口可加入已有链。

> **反向查表**　运行时先按 `(CPU 5, 45)` 取得向量，再用 `vec->hwirq=73` 查 IMSIC base domain。设备侧的 `irq_data.hwirq` 仍为 10，稍后 APLIC 的 EOI 要用它。

**源码与规范**　[APLIC 的映射和 flow handler](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L131-L172) · [向量分配](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L361-L389) · [端口启动](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L2296-L2305) · [request_irq](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_core.c#L132-L175) · [setup_irq](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_core.c#L287-L295)

---

## 06　从 CPU 5 的目标页算出 target 寄存器

Linux 先让 IMSIC 父域生成一条 MSI 消息，再让 APLIC 驱动把消息拆回硬件字段。运行时由 APLIC 硬件重建这条消息。**两次计算得到的地址和数据应该相同。** 这是非常有用的硅前一致性检查。

### 06.1　先由 Linux 算目标页

每个文件占一个 4 KiB 地址页。假设单组 16 个 Hart，S 区基址 `0x28000000`，guest index 占 3 位。每 Hart 预留 8 个页槽，0 号槽为本 Hart 的 S 文件，其余槽位留给 guest，实际实现数量看平台。总窗口长 `16 × 8 × 4096 = 0x80000`。

```text
stride       = 1 << (12 + 3)                   = 0x8000
S_page[5]    = 0x28000000 + 5 * 0x8000         = 0x28028000
msg.data     = vec->local_id                   = 45 = 0x2d
target[10]   = (5 << 18) | (0 << 12) | 45      = 0x0014002d
target_PA    = 0x0d000000 + 0x3004 + 4*(10-1)  = 0x0d003028
```

`msi_domain_activate()` 通过芯片回调先 compose 再 write。`imsic_irq_compose_vector_msg()` 取 CPU 的第 0 页和 local ID。`aplic_msi_write_msg()` 从地址的 PPN 反解组、Hart 和 guest，写入 `target[10]`。此时软件写的是 APLIC 配置寄存器，UART 还没收到字符。

### 06.2　再让 APLIC 按规范反算一次

假定根域采用标准、可见的 MSI 地址配置。S 目的地址使用 `smsiaddrcfg/h` 的 Base PPN 与 LHXS，**LHXW、HHXW、HHXS 则来自 `mmsiaddrcfgh`**。设 Base PPN=0x28000、LHXS=3、LHXW=4、HHXW=0，且两域的 Hart 索引相同。

```text
S MSI PA = (0x28000 | (5 << 3) | 0) << 12 = 0x28028000
```

本例根域 `+0x1bc8` 是 `0x28000`，`+0x1bcc` 的 LHXS 为 3。对照 `+0x1bc4` 的 LHXW。S 内核这条路径只启用域的 IE、DM，写整套 MSI 地址的 Linux 代码受 `CONFIG_RISCV_M_MODE` 限制。若平台锁定、隐藏或固定该配置，要向 RTL 查实际译码。

### 06.3　驱动已经 unmask，目标 EIE 可能还没更新

[aplic_msi_irq_unmask](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L23-L33) 先请求父域 unmask，再开启 APLIC 源。[imsic_vector_unmask](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L259-L278) 更新软件 enable 与 dirty 位。若配置线程在另一颗 CPU 上，v6.12 的 [__imsic_remote_sync](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L201-L228) 可在目标 CPU 上安排定时器，稍后才写本地 EIE。所以 EIP 已置位而 EIE 暂时为 0，可能只是同步尚未完成。若一直不恢复，查目标 CPU 的同步与定时器是否运行。

**源码与规范**　[MSI 激活](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/msi.c#L680-L689) · [生成消息](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-platform.c#L66-L84) · [反解地址](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L80-L129) · [域启用](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-main.c#L83-L109) · [固件编程](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/irqchip/aplic.c#L118-L149) · [AIA §4.9.1](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=53)

---

## 07　第八个字节让 UART 拉高中断线

用兼容 16550A 的串口举例。设 RX FIFO 深度 16、触发水位 8、115200 baud、8N1、PIO 接收。字符 A 到 G 已入 FIFO，紧接着 H 到来，期间没有超时、线路错误、DMA、流控或其他中断原因。

### 07.1　先用寄存器解释触发条件

| 寄存器 | 示例物理地址 | 要看什么 |
|---|---|---|
| LCR | `0x84000003` | DLAB=0，偏移 0、1 才是正常接收及中断寄存器。 |
| IER | `0x84000001` | RDI 位为 1。RLSI 属于接收线路状态使能。 |
| FCR 写 | `0x84000002` | FIFO 开启，RX 触发编码为二进制 10 对应该型号的 8 字节。 |
| IIR 读 | `0x84000002` | bit 0 为 0 表示有中断，`IIR & 0x0e = 0x04` 表示接收数据可用。 |
| LSR | `0x84000005` | DR=1 只表明有数据，OE=1 提示发生过溢出。 |
| RBR 读 | `0x84000000` | 每次正常读取弹出最早到达的字节。第一次读到 A。 |

上表假设 `reg-shift=0`、8 位访问。若 `reg-shift=2`，LSR 位于基址加 `5 << 2 = 0x14`。访问宽度还须看 `reg-io-width` 和平台驱动。**读 IIR 无法回读 FCR**，要从写事务或驱动影子值找水位。

### 07.2　从 Linux 配置倒推波形

`PORT_16550A` 表项给出 1、4、8、14 四档，所选基线的默认 FCR 使用 `UART_FCR_R_TRIG_10`。`serial8250_do_startup()` 中的 `up->ier` 赋值先更新软件影子，实际硬件写入还要追踪 `serial8250_do_set_termios()` 等路径。具体配置可能调整水位。

A 到达时 DR 已经为 1。第八个字节 H 才使本例 RDI 条件成立。若只发 A 就停止，兼容器件可能在字符超时后才产生中断，常见 IIR 原因码为 `0x0c`。这时先查 UART 时钟、超时逻辑和水位。

**源码与规范**　[16550A 表项](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L74-L81) · [IER 与 IIR](https://github.com/torvalds/linux/blob/v6.12/include/uapi/linux/serial_reg.h#L24-L47) · [IER 影子](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L2431-L2437) · [硬件写入](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L2798-L2847) · [MMIO 访问](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L355-L365) · [TI TL16C550C 数据手册](https://www.ti.com/lit/ds/symlink/tl16c550c.pdf)

---

## 08　线还高着，为什么 pending 已经清零

APLIC 的 Level1 模式先把物理输入解释为高有效信号。规范称极性处理后的值为 rectified input。这里它与原始输入同极性。先确认自己看的究竟是输入电平，还是控制器保存的转发请求。

### 08.1　按地址找状态与动作

| S-APLIC 地址 | 读写语义 | 主例预期 |
|---|---|---|
| `0x0d000000` | `domaincfg` | IE=1、DM=1、BE=0，含只读位时为 `0x80000104` |
| `0x0d000028` | `sourcecfg[10]` | D=0、SM=6，即 Level1 |
| `0x0d001e00` | 读 `setie[0]` | bit 10 置位，掩码 `0x400` |
| `0x0d001edc` | 写 `setienum` | 写十进制 10 启用源，按编号写入 |
| `0x0d001d00` | 读 `in_clrip[0]` | bit 10 反映极性处理后的输入。写此处会改变状态。 |
| `0x0d001c00` | 读 `setip[0]` | bit 10 反映尚待转发的请求 |
| `0x0d003028` | `target[10]` | `0x0014002d`，指向 Hart 5 的 S 文件 |
| `0x0d002000` | 写 `setipnum_le` | 处理结束时写源号 10，作用见第 12 节 |

### 08.2　把 Level1 与 MSI 放在一起理解

**输入从低变高。** APLIC 记录源 10 的 pending。域和源都允许转发且目标有效时，硬件向 `0x28028000` 发起一次 32 位小端写，数据为 `0x0000002d`。总线字节顺序为 `2d 00 00 00`。

**MSI 已转发。** APLIC 清掉本次 pending。若线一直高，不会每拍都重发 MSI。若线在转发前已降为低，高电平源的 pending 也会清掉。故单独一个 pending=0 快照既不能证明“没触发”，也不能证明“已成功送达”。

> 把观察点放在发起端和 IMSIC 页译码端。仅凭 APLIC 发出了写请求，无法排除互连错误响应、访问过滤、地址落到错误页或下游未接受事务。

**源码与规范**　[AIA §4.5、§4.7、§4.9.2](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=49) · [域与源编码](https://github.com/torvalds/linux/blob/v6.12/include/linux/irqchip/riscv-aplic.h#L14-L34) · [寄存器偏移](https://github.com/torvalds/linux/blob/v6.12/include/linux/irqchip/riscv-aplic.h#L87-L122) · [源使能与极性](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-main.c#L19-L63)

---

## 09　从一笔写事务到 sip.SEIP

IMSIC 根据写入的地址选中 Hart 5 的 S 文件，根据数据 45 置位 EIP[45]。请求中没有 UART 的源编号 10。哪台设备可以写这个地址、能发哪些 ID，取决于平台的访问控制和中断路由设计。

### 09.1　先区分记账、候选和投递

```text
candidate(i) = EIP[i] && EIE[i] && (threshold == 0 || i < threshold)
winner       = 最小的有效候选 ID，若没有则为 0
file_signal  = (eidelivery == 1) && (winner != 0)
```

该模型限定为普通 IMSIC 投递。多个 MSI 使用同一个 ID 时，pending 位可以合并。UART FIFO 保存字符，IMSIC 只保存待处理的通知。ID 更小的候选优先。阈值为 45 时 ID 45 被挡住，阈值为 46 时它可以通过。

| RV64 选择器 | sireg 的目标 | 主例观察 |
|---|---|---|
| `0x70` | `eidelivery` | 1 允许本文件驱动 Hart 的外部中断输入 |
| `0x72` | `eithreshold` | 0 允许所有已经使能的候选 |
| `0x80` | `eip0` | claim 前检查 bit 45，掩码 `0x0000200000000000` |
| `0xc0` | `eie0` | bit 45 应为 1，其他位可同时为 1 |

RV64 每个有效寄存器覆盖 64 位，选择器仍按 32 位编号。ID 80 要访问 `0x82` 和 `0xc2` 的 bit 16。使用奇数号 `0x81` 读取 RV64 的下一组 pending 会触发异常。访问间接 CSR 还要防止本 Hart 的其他代码改写选择器。

### 09.2　一个容易漏掉的反例

设 EIP[45]=1、EIE[45]=1、阈值为 0，只有 `eidelivery=0`。此时纯读 `stopei` 仍可见 `0x002d002d`，文件却没有向 Hart 投递 SEI。把 `sie.SEIE` 打开也无法补上这一步。反过来，关闭 `sie.SEIE` 不会阻止 IMSIC 记录新到的 MSI。

**源码与规范**　[AIA §3.7–3.10](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=28) · [RV64 间接访问](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L65-L118) · [本地同步与投递](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L127-L188) · [CSR 编号](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/include/asm/csr.h#L304-L310)

---

## 10　SEIP 变为 1 后，CPU 什么时候进入 stvec

先停在 Hart 5 上。此时硬件还没执行 Linux 的中断入口，也没从 FIFO 取数据。对于一个仅由 S 文件驱动的 SEI，IMSIC 的投递输出在 Hart 侧形成外部 pending。M 级还可能有软件置位的 SEIP 分量，本文把它设为 0。

### 10.1　用特权级判断当前是否能陷入 S

在 `V=0`、普通委托、其余中断不竞争的模型下，先确认 `mideleg[9]=1`，再检查下面的条件。这里的 `sie.SEIE` 是外部中断类别使能，`sstatus.SIE` 是在 S 级执行时的全局使能。

```text
ready = sip.SEIP && sie.SEIE
take_S = ready && (priv == U || (priv == S && sstatus.SIE))
```

| 当前执行位置 | 若 ready=1 | 实际含义 |
|---|---|---|
| Linux 内核 S，SIE=1 | 可以进入 S trap | 此刻的 `stvec` 指向 Linux |
| Linux 内核 S，SIE=0 | 暂缓 | 等待退出关中断区间 |
| Linux 应用或 TA，U | 可以进入 S trap | U 级不受 SIE 这一全局位阻挡，仍需 SEIE |
| OpenSBI，M | 不下陷到 S | 返回较低特权级后重新判断 |
| OP-TEE 内核 S，SIE=1 | 可以进入 S trap | 此刻的 `stvec` 若指向 OP-TEE，先进入 TEE |

### 10.2　以 Linux 内核被打断为例

硬件把可恢复 PC 放入 `sepc`，把 `scause` 写成 `0x8000000000000009`，并令 `SPP=1`、`SPIE=旧 SIE`、`SIE=0`。Direct 模式进入 `stvec.BASE`。若平台使用 Vectored，SEI 的入口为 `BASE + 4 × 9`。这一步不自动压入整套通用寄存器，也不清 IMSIC pending。

> **为何断点一停，SIE 总是 0？** 你看到的是 trap 之后的状态。要判断进入前是否开中断，应看硬件进入前的采样、刚进入时的 SPIE 和 SPP，或入口保存的状态。普通异步 IRQ 返回时不要对 `sepc` 机械地加 4。

**源码与规范**　[特权规范 M 级中断与委托](https://docs.riscv.org/reference/isa/priv/machine.html) · [S 级状态、向量和中断](https://docs.riscv.org/reference/isa/priv/supervisor.html) · [Linux 入口设置](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/head.S#L180-L190) · [保存 CSR](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/entry.S#L140-L161)

---

## 11　入口读 scause，随后还有两层循环

`handle_exception` 保存通用寄存器和 CSR，组装 `pt_regs`。RV64 把 cause 当有符号数看，最高位为 1 时值为负。下列为入口的两段关键指令，中间省略保存现场等内容。

```asm
csrr s4, CSR_CAUSE
# ...
bge  s4, zero, 1f
call do_irq
j    ret_from_exception
```

`do_irq()` 根据配置和当前栈决定是否切换 IRQ 栈，随后到 `handle_riscv_irq()`、`handle_arch_irq()`。第 04 节注册的函数指针在这里生效。

### 11.1　第一层选择本地中断类别

```c
/* riscv_intc_aia_irq() 的核心循环 */
while ((topi = csr_read(CSR_TOPI)))
        generic_handle_domain_irq(intc_domain, topi >> TOPI_IID_SHIFT);
```

S 内核中 `CSR_TOPI` 是 `stopi`。本次取到的 IID 为 9，通过本地 INTC 域进入 `imsic_handle_irq()`。`scause` 保存进入那一刻的原因，`stopi` 反映此刻的候选，二者可能因为新中断而不同。trap 入口已清全局 SIE，仍可读到本地候选。

### 11.2　第二层认领文件中的具体 EIID

```asm
# 对应 csr_swap(CSR_TOPEI, 0) 的等价操作，非编译器反汇编
csrrw t0, stopei, zero
srli  t1, t0, 16
```

本例 `t0=0x002d002d`，高部 ID 与低部优先级均为 45。写入动作清掉当时选中 ID 的 EIP，写入的数据本身被忽略。纯读 `csrr t0, stopei` 不认领。不要先读再单独写，两条指令之间优先级可能改变。

内层循环用 CPU 5 和 ID 45 查向量，再调用 `generic_handle_domain_irq(imsic->base_domain, vec->hwirq)`，本例 hwirq 为 73。它会解析 IRQ 描述符，并进入设备域配置的 flow handler。内层读到 0 才退出，外层继续检查本地类别。因此一次 trap 可以处理多条设备中断。

**源码与规范**　[入口汇编](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/entry.S#L148-L188) · [do_irq](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/traps.c#L370-L391) · [两种本地分发](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-intc.c#L29-L43) · [IMSIC 循环](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L73-L106) · [查描述符](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/irqdesc.c#L736-L750) · [AIA §3.9、§5.4.2](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=30)

---

## 12　字符到底在哪条指令上被取走

以普通、非线程化的硬中断为例。APLIC 的 MSI 模板选择 `handle_fasteoi_irq`。父域分配中出现的 `handle_simple_irq` 只说明父层初始化，最后要看设备域为这条 IRQ 装上的处理流程。

### 12.1　从 IRQ 描述符回到设备

| 路径 | 执行效果 |
|---|---|
| `handle_fasteoi_irq` → `handle_irq_event` | 统计这条 IRQ，执行注册的 action。 |
| `__handle_irq_event_percpu` | 调用 `action->handler(irq, dev_id)`，此处 irq 为 73。 |
| `serial8250_interrupt` | 遍历同一 IRQ 链上的端口，调用各自的 `port->handle_irq`。 |
| `serial8250_default_handle_irq` | 读 IIR，交给 `serial8250_handle_irq`，若 NO_INT 为 1 则返回未处理。 |
| `serial8250_handle_irq` | 读 LSR。本例 DR=1、没有 DMA、未跳过 RX，进入接收循环。 |
| `serial8250_rx_chars` → `serial8250_read_char` | DR 成立时用 `serial_in(up, UART_RX)` 读 RBR，更新接收计数，普通字符交给 `uart_insert_char`。 |

对本例的 8 位 MMIO 访问器，最终是 `readb(membase + offset)`。第一个 RBR 读事务返回 `0x41`，FIFO 从 8 降至 7，RDI 条件就可能解除。**中断线已经拉低，FIFO 里还有七个字节**。接收循环继续看 DR，正常读到 H，再由 `tty_flip_buffer_push()` 把数据送往 TTY 后续处理。

### 12.2　设备处理完成后还有一次写

普通非 oneshot 路径中，`cond_unmask_eoi_irq()` 调用芯片的 `irq_eoi`。APLIC MSI 实现用 `aplic_msi_irq_retrigger_level()` 在高、低电平类型下执行下面这行代码。

```c
writel(d->hwirq, priv->regs + APLIC_SETIPNUM_LE);
```

本例写 `0x0d002000 ← 10`。输入为低时不会设 pending。若输入仍为高，允许再次置 pending 并转发。它让持续高电平的第二个原因有机会被处理。配置触发类型时也会调用这段重检逻辑，所以启动时的一笔相同写入不能单独证明 UART handler 跑过。之后循环排空，`ret_from_exception` 恢复上下文并执行 `sret`。

**源码与规范**　[fasteoi](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/chip.c#L657-L723) · [action](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/handle.c#L139-L161) · [端口链](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_core.c#L68-L103) · [IIR 和 LSR](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1889-L1953) · [读 RBR 与 TTY](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1686-L1768) · [电平重触发](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L35-L77) · [sret](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/entry.S#L248-L281)

---

## 13　用一次接收验证三处状态的寿命

以下各时刻表示因果顺序，不代表固定的时钟周期数。忽略跨时钟域和总线传播延迟，以单次触发、没有额外数据到达为例。对于无法拉出内部 pending 的仿真环境，用 MSI 收发与 CSR 提交记录夹住它的变化区间。

| 状态区间 | UART IRQ | APLIC IP[10] | IMSIC EIP[45] | SEIP（稳定后） |
|---|---|---|---|---|
| A 之前 | 0 | 0 | 0 | 0 |
| A 至 B | 1 | 1 | 0 | 0 |
| B 至 C | 1 | 0 | 0 | 0 |
| C 至 E | 1 | 0 | 1 | 1 |
| E 至 F | 1 | 0 | 0 | 0 |
| F 之后 | 0 | 0 | 0 | 0 |

| 时点 | 应观察的事件 | 此时能下的结论 |
|---|---|---|
| A | 第八字节入 FIFO，线升高 | UART 已提出服务请求。 |
| B | APLIC 转发 MSI，源 pending 清零 | 发送方已经转发，接收方尚待证明。 |
| C | 目的页接受，EIP[45] 置位，随后出现 SEIP | 文件已记住通知，CPU 未必已进 trap。 |
| D | Hart 进入 S trap，保存 cause 9 | 当前 S 向量取得控制，尚未认领 45。 |
| E | `csrrw stopei` 返回 `0x002d002d` | 认领 45。若没有其他候选，SEIP 随后撤销。 |
| F | RBR 第一次返回 A，水位降至 7 | UART 的 RDI 条件解除，继续排空 FIFO。 |
| G | RBR 已读完 H，EOI 写源号 10 | 若线已低，不再生成该源的新请求。 |

### 13　如何读一段看似矛盾的波形

在 E 到 F 之间暂停。此时 UART IRQ=1、APLIC IP=0、IMSIC EIP=0、SEIP=0，完全合理。关键在于 **E 已经发生**。如果相同的快照发生在 C 之后、Linux 第一次认领之前，就要追查先前是否有另一段代码写过 `stopei` 或 EIP。

> **最有区分度的一笔记录**　保存 claim 指令的 Hart、当前执行域、PC、返回值和时刻。只有一个 “EIP 从 1 变 0” 的信号，辨别不了 Linux、OP-TEE、迁移代码或调试操作中的哪一个改变了状态。

**源码与规范**　[AIA §4.7、§4.9.2](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=53) · [认领](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L80-L105) · [接收循环](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1754-L1768) · [EOI 重检](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L35-L64)

---

## 14　把同一笔 MSI 放到域切换的不同阶段

从现在起只改变一项条件。Hart 5 进入了 OP-TEE。假定 Linux 与 OP-TEE 在同一物理 Hart 上分时使用 S-mode，Monitor 在 M-mode，TA 在 U-mode。UART 仍由 Linux 管理，目标仍是 Hart 5 的物理 S 文件，路由和文件内容保持不变。

### 14.1　硬件先看当前入口，软件再决定如何处理

| MSI 到达的时刻 | 第一处响应 | Linux 何时可能读 RBR |
|---|---|---|
| Linux 在 CPU 5 正常运行 | Linux `stvec` | 按第 11、12 节执行 |
| Hart 5 正在 M 级切换 | 已委托的 SEI 等待 | 返回哪个 S 上下文、何时开中断，决定下一步 |
| OP-TEE 内核处于屏蔽区 | 文件可记录，暂不 trap | TEE 解除屏蔽后让出，或正常结束调用返回 |
| OP-TEE 标准调用允许外来中断 | OP-TEE `thread_trap_vect` | 挂起可信线程、交回 Linux 且允许 SEI 后 |
| TA 在 U 级，SEIE=1 | 进入当前 OP-TEE S 向量 | 用户入口保存 TA 现场，随后与内核分支汇合 |
| 仅 Hart 3 在跑 OP-TEE | Hart 5 的 Linux 仍可处理 | 若没有共享资源阻塞，通常无需等待 Hart 3 |

### 14.2　这条推演成立的边界

**规范能保证的部分**包括文件状态、特权级中断条件和 trap CSR 的行为。AIA 不会根据“这个 UART 归 Linux”自动切换 `stvec`。S 文件本身也没有 Linux/OP-TEE 两套由软件域名自动选择的状态。

**可由源码确认的部分**包括 OP-TEE OS 4.8.0 的 `plat-virt` 外来中断分类、线程挂起和 RPC 返回，以及 OpenSBI v1.7 通用上下文切换函数保存的内容。

**平台必须提供的部分**是把 TEE 返回交给正确的 Linux 调用者、恢复 Linux 的完整执行环境、保留外设通知、再发恢复调用。三套选定源码用来解释各层机制，未经拼装、编译或运行验证。若采用独占 Hart、VS guest 文件或专用安全中断控制器，需重新确定物理文件归属。

**源码与规范**　[plat-virt 构建默认值](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/plat-virt/conf.mk#L22-L46) · [中断归类](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/plat-virt/platform_config.h#L112-L114) · [OpenSBI 上下文切换](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_domain_context.c#L96-L145) · [S 级 trap 条件](https://docs.riscv.org/reference/isa/priv/supervisor.html)

---

## 15　为什么 OP-TEE 见到 9 就能选择让出

先看 `core/arch/riscv/plat-virt/platform_config.h`。在所选版本中，这个平台把外部、定时器、软件中断都归为 foreign。foreign 表示由当前可信执行环境之外的软件负责服务。**它不意味着出现了非法中断。**

```c
#define PLAT_THREAD_EXCP_FOREIGN_INTR \
        (CSR_XIE_EIE | CSR_XIE_TIE | CSR_XIE_SIE)
#define PLAT_THREAD_EXCP_NATIVE_INTR (0)
```

### 15.1　什么时候打开 foreign

`init_regs()` 将新线程的初始 `ie` 设为 native 掩码。本例初值为 0。标准调用进入 `__tee_entry_std()` 后执行 `thread_set_foreign_intr(true)`，记录线程标志，并通过 `thread_set_exceptions()` 将抽象的屏蔽位反转为硬件使能位。后面遇到临界区仍会临时屏蔽。

`thread_init_per_cpu()` 调用 `thread_init_tvec()` 使 `stvec` 指向 `thread_trap_vect`。这是当前 S 级的硬件 trap 向量。另一个 `thread_vector_table` 是交给 M 级 Monitor 的 ABI 入口表，二者不能混用。

### 15.2　按汇编推一遍

`thread_trap_vect` 通过 `csrrw tp, CSR_XSCRATCH, tp` 区分来自内核还是用户。内核路径按约定 scratch 为 0，用户路径借它找回内核的 per-Hart 数据。两个分支都保存线程寄存器、原 `sie`、状态和 EPC，清 `sie` 后判断中断类别。

```text
cause       = 0x8000000000000009
code        = cause - (1 << 63)                = 9
xip_mask    = 1 << code                        = 0x200
foreign     = (1 << 9) | (1 << 5) | (1 << 1)  = 0x222
intersection = xip_mask & foreign              = 0x200
```

交集非零，控制流跳到 `thread_foreign_interrupt_handler`。这里连 `stopei` 都无需读，更没有 claim。OP-TEE 只知道“当前策略下 SEI 由外部服务”。此时 UART、PCIe 和 IMSIC IPI 都可能贡献 SEI。要按设备区分，必须额外设计路由或可信分发机制。

**源码与规范**　[初始 ie](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L193-L208) · [标准调用](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/tee/entry_std.c#L523-L542) · [foreign 标志](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/kernel/thread.c#L703-L738) · [掩码反转](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L45-L74) · [stvec](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L470-L491) · [内核入口](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_rv.S#L45-L143) · [用户入口](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_rv.S#L280-L380) · [ABI 表](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_optee_abi_rv.S#L211-L232)

---

## 16　挂起可信线程，把 CPU 交还 Linux

假设正在处理一次标准调用，当前可信线程编号为 0。此时既要保存被打断的可信线程，又要恢复早先发起调用的 Linux 上下文。**这是两个层次的保存与恢复。** 前一个属于 OP-TEE，后一个需要平台 Monitor 配合。

### 16.1　OP-TEE 实际执行的操作

`thread_foreign_interrupt_handler` 取被打断上下文的 status 和 EPC，传入 `THREAD_FLAGS_EXIT_ON_FOREIGN_INTR` 标志并调用 `thread_state_suspend()`。后者在锁保护下把 ACTIVE 改为 SUSPENDED，保存需要的用户映射并解除当前映射，清除本核正在运行的线程号，返回被挂起的编号。

| OP-TEE → Monitor | 4.8.0 所选的 M-mode SM 分支 |
|---|---|
| `a0` | `TEEABI_OPTEED_RETURN_CALL_DONE`，标识返回类别 |
| `a1` | `OPTEE_ABI_RETURN_RPC_FOREIGN_INTR`，低 32 位 `0xffff0004` |
| `a2 / a3 / a5` | 此处清零 |
| `a4` | 线程编号 0，供后续恢复，不是 EIID |
| `a7 / a6` | `thread_return_to_udomain` 设为 `0x544545 / 0` 并执行 `ecall` |

### 16.2　为什么 ABI 文档又写 a0 是 RPC 返回码

上表在 Monitor **入口**采样。面向普通世界的 OP-TEE ABI 将 foreign RPC 结果放在 `a0`。因此需要匹配的 Monitor 或传输层完成封装转换。回来的标准调用由 `thread_handle_std_abi()` 检测 `a0 == OPTEE_ABI_CALL_RETURN_FROM_RPC`，从 `a3` 取得线程编号。检查寄存器时务必记录接口边界。

**在 OpenSBI 查到哪一步为止？** v1.7 的 `sbi_ecall_handler()` 按 a7 查扩展并调用 handle，找不到就返回 `SBI_ENOTSUPP`。通用扩展构建列表里没有对应的 TEE 专用处理器。项目若走该 ABI，应找厂商注册点、寄存器搬运、PC 更新及上下文切换点。仅有 `sbi_domain_context_exit()` 不能证明这些工作已经完成。

**源码与规范**　[挂起与返回寄存器](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_rv.S#L760-L795) · [线程状态](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L416-L459) · [ecall](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_optee_abi_rv.S#L19-L41) · [扩展号](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/include/sbi.h#L30-L37) · [普通世界 ABI](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/include/tee/optee_abi.h#L643-L656) · [SBI 分发](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_ecall.c#L120-L164) · [扩展表](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/objects.mk#L16-L65)

---

## 17　谁真正执行了 UART 的 claim

下图描述满足上述约定的一种成功交接。虚线所涉及的 TEE 交接需要平台提供。设没有其他中断、没有更改亲和性，S 文件的 EIP[45] 从送达后一直保留到 Linux 执行 claim。

```mermaid
sequenceDiagram
    participant I as IMSIC S 文件
    participant T as OP-TEE
    participant M as M 级 Monitor
    participant L as Linux
    I->>T: EIP[45] 置位，SEI
    T->>M: 挂起可信线程，ecall
    M-->>L: 恢复 Linux 环境
    I->>L: 同一 SEI 仍待处理
    L->>I: stopei 读写认领 45
    Note over L: 读 RBR，EOI 写回源 10
    L-->>M: RETURN_FROM_RPC
    M-->>T: 恢复可信线程
```

### 17.1　Linux 得到运行机会之后

Monitor 恢复 Linux 的入口、地址空间和上下文。只有在 Linux 可接收 SEI 时才会进入正常中断路径。IRQ 可能在第一条普通世界返回处理代码执行前就进来，也可能等局部中断恢复后才进入。**RPC 提供调度机会，设备编号依旧由 IMSIC 提供。**

Linux v6.12 的 `smc_abi.c` 中有一个易读的设计参照。`OPTEE_SMC_RPC_FUNC_FOREIGN_INTR` 分支无需调用具体设备驱动，由普通异常向量处理真实 IRQ。该版本的 OP-TEE 驱动依赖 `HAVE_ARM_SMCCC`，这段 Arm 代码只用于解释 RPC 语义。

### 17.2　沿原调用恢复

普通世界用 RETURN_FROM_RPC 带回线程编号。`thread_resume_from_rpc()` 检查线程范围与 SUSPENDED 状态，恢复用户映射等。foreign 路径保留被中断寄存器，不用普通世界的新参数覆盖它们。最后 `thread_resume` 恢复 `sepc/sstatus/sie`、scratch 和 GPR，通过 `sret` 回到原执行点。即使可信线程随后迁到别的 Hart，已送达的物理 EIP 也不会跟着线程迁移。

**源码与规范**　[Linux 版本边界](https://github.com/torvalds/linux/blob/v6.12/drivers/tee/optee/Kconfig#L3-L9) · [foreign RPC 参照](https://github.com/torvalds/linux/blob/v6.12/drivers/tee/optee/smc_abi.c#L842-L872) · [恢复入口](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_optee_abi.c#L53-L80) · [可信线程恢复](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L336-L391) · [汇编返回](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_rv.S#L721-L758)

---

## 18　两个 S 级系统能否共用一个 S 文件

通用域切换保住了哪些状态？从 OpenSBI v1.7 的 `switch_to_next_domain_context()` 读起。它调整 Hart 的域归属、重配 PMP，交换 S 级 CSR 和 trap 上下文。下面这两行尤其容易引起误解。

```c
ctx->stvec = csr_swap(CSR_STVEC, dom_ctx->stvec);
ctx->sip   = csr_swap(CSR_SIP, dom_ctx->sip);
```

### 18.1　保存 sip 的局限

`sip.SEIP` 在 S 视图中只读，反映外部状态。向 `sip` 写入旧快照，无法重建之前的 MSI。该函数也没有复制 IMSIC 的 EIP、EIE、阈值或 delivery 状态，更没有按软件域创建新的 S 文件。还应单独审查 `siselect` 在被抢占的间接访问中是否保留。

**默认配置也要核实。** OP-TEE 4.8.0 的 `plat-virt/conf.mk` 默认 PLIC 开，APLIC-MSI 与 IMSIC 关。若只为 Linux 使用 AIA，不应据此猜测 OP-TEE 也在使用 IMSIC 驱动。若改为启用，`imsic_init_per_hart()` 会改写一批 EIE 和投递控制，`imsic_it_handle()` 会先 claim 再分发。后者属于 native 分支，默认 foreign 分类不会因此自动改变。

### 18.2　用三个设计问题检查所有权

| 设计问题 | 在本文模型中可采用的安排 |
|---|---|
| UART 只归 Linux，TEE 不服务该文件 | 保持 S 文件的 Linux 状态。TEE 把 SEI 视为 foreign，不抢先 claim。只在可抢占区间让出。 |
| Linux 与可信外设都要求独立中断 | 核实是否有独立的受保护终点，例如 M 文件配可信 Monitor、专用 Hart 或平台隔离机制。明确谁能写 MSI、控制路由和读取设备。 |
| 都想在同一 S 文件按 EIID 区分 | 需要能证明单一认领者、并发到达、重投递和隔离策略。仅把 ID 分段或修改 foreign 掩码不能形成安全边界。 |

> **评审反例**　若 OP-TEE 先 claim 掉 45，又没有保存或转交通知，Linux 回来时可能只见一根持续为高的 UART 线。APLIC 已转发，Linux 没执行 EOI，后续没有新的上升沿，服务就可能停住。

**源码与规范**　[域切换](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_domain_context.c#L96-L145) · [默认配置](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/plat-virt/conf.mk#L27-L46) · [平台中断入口](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/plat-virt/main.c#L55-L86) · [IMSIC 初始化与认领](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/drivers/imsic.c#L353-L395) · [OP-TEE 自有源路由](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/drivers/aplic_msi.c#L74-L87) · [native 分支](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L151-L168)

---

## 18B　如何在项目分支里找到缺失的那段代码

有时 OP-TEE 能打印启动日志，Linux 也正常启动，却在第一次可信调用被打断后卡死。此时最有效的检查是把**一次调用的返回约定**写清楚。启动成功只验证了一部分入口。

### 18.3　先辨认调用通路

| 代码里发现的线索 | 应沿着什么追踪 |
|---|---|
| `a7=0x544545` 和 `ecall` | 查 Monitor 如何注册扩展、识别 CALL_DONE、恢复调用者寄存器。 |
| `SBI MPXY`、`RPMI TEE_CALL` | 查 TEE 服务组、端点、UUID、消息缓冲以及应答中保存的返回值。 |
| 只有 `sbi_domain_context_enter/exit` | 找调用它们的上层代码，确认谁负责 TEE 服务语义和目标上下文选择。 |
| OP-TEE 位于独立 Hart | 查共享内存和跨核通知。不能假设 RPC 会把执行权交还同一颗物理 Hart。 |

2026 年 9 月公开的一版 Linux RFC 提供了后一类消息通路的实例。`optee_rpmi_invoke_fn()` 把 a0 至 a7 封装成小端 64 位参数，使用 `RPMI_TEE_SRV_CALL` 和 `riscv_sbi_mpxy_mbox_call()`，从应答恢复 a0 至 a3。服务请求在调用 Hart 上等待，直到完成、RPC 或外来中断让出。

这条参考实现解释了为什么要检查调用期间持有的锁和本地中断状态。它是独立的 RFC 代码，不能直接接在第 16 节那条专用 ECALL 后面。**MPXY 承载 TEE 调用，UART 的 MSI 仍走第 06 至 09 节的硬件路径。**

### 18.4　建议记录四个交接点

1. Linux 发起调用。记录 CPU、调用类型及进入前的 IRQ 状态，确认允许的抢占时长。
2. OP-TEE 挂起。记录线程号、被打断的 EPC 和 foreign 返回值，不记录 TA 数据。
3. Monitor 返回。对照恢复后的 Linux `stvec/satp/sie` 和返回 PC，确认有机会让 Linux 处理 SEI。通用 SBI 返回逻辑会推进 mepc 并写回结果，切换到另一套上下文时务必核对 `skip_regs_update` 的语义。
4. 恢复调用。核实编号匹配、状态从 SUSPENDED 回到 ACTIVE、程序继续推进。如果 TEE 一再让出且 Linux 从未 claim，先检查返回时是否仍关中断。

**源码与规范**　[Linux RFC v1 6/6 · RPMI TEE conduit](https://lists.trustedfirmware.org/archives/list/op-tee%40lists.trustedfirmware.org/message/OAHXQXLYHW2J4TQRIBXIOBP7I5IVNENW/) · [SBI 返回规则](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_ecall.c#L120-L164) · [域进入和退出](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_domain_context.c#L161-L232) · [恢复编号](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_optee_abi.c#L53-L81)

---

## 19　从第一处不符合预期的证据下手

以下判断以同一事件、同一目标文件、无并发迁移为前提。现场有多条 IRQ 时，先按时间、物理页和 EIID 配对。不能把不同时间取得的几个快照拼成同一次丢中断。

### 19　从现象回到应查模块

| 已确认的最后一步 | 缺失的下一步 | 先查什么 |
|---|---|---|
| 收到字符，LSR.DR=1 | UART 线没拉高 | IER 写入、FIFO 水位、超时、时钟、引脚极性或桥接逻辑。 |
| UART 引脚为高 | S 域读不到有效输入 | 源编号、极性、M 域委托、S 域 SM、跨时钟域同步。 |
| 输入为高，未见新 MSI | 源 IP=0 | 扩大抓取窗口找更早的 MSI。检查是否一直高、电平重检是否执行。 |
| 源 IP=1 持续 | 未转发 | 域 IE、源 IE、DM、target、下游请求是否被阻塞。 |
| 看到发出的 MSI | 目标 EIP 未见 | 核对地址、数据、字节使能、响应、实际页译码及是否已被快速认领。 |
| EIP[45]=1 | `stopei=0` | EIE、阈值和当前文件。单独关闭 delivery 解释不了这个读数。 |
| `stopei` 给出 45 | SEIP 未出现 | `eidelivery`、外部信号连接、委托与 S 可见性，检查采样时刻。 |
| SEIP 已有 | 未进 Linux | 当前特权级、SEIE、进入前 SIE、当前 `stvec`，是否仍在 TEE。 |
| 访问 AIA CSR 异常 | illegal instruction | Ssaia、IMSIC、选择器奇偶。若有 Smstateen，查 `mstateen0` 位 60、59、58。 |
| Linux 认领了 45 | 没进入 UART | 查当前 CPU 的 vector、base domain 映射、IRQ 描述符、action 和共享端口链。 |
| UART handler 运行 | 没读走字符 | IIR、LSR、DMA、流控、是否已被轮询者或调试器读取。 |
| 首次工作，后续停住 | 线持续为高 | 找 EOI 的源号写入、触发类型、是否一直保留第二个原因。 |
| 仅 TEE 调用期间异常 | Linux 迟迟没认领 | 对齐 foreign mask、挂起、Monitor 出口和 Linux 开中断窗口。 |

> 若已确认 `serial8250_read_char` 正常读走全部字符，用户态仍无显示，下一步查 TTY flip buffer、线路规程、规范模式和应用读取策略。此时已经有证据说明中断链完成了服务。

**源码与规范**　[AIA 的 Smstateen 访问控制](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf#page=20) · [选择器](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L67-L118) · [RX 分支](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1889-L1937)

---

## 20　中断没丢，为什么字符仍可能丢

对串口，最重要的服务时延是从接收水位达到阈值，到第一笔 RBR 读真正完成的时间。即使所有中断都正确传递，长时间运行的可信调用仍可能导致 FIFO 溢出。

### 20.1　先算出能承受多长的等待

8N1 每个字符占 10 个比特。设持续满速输入、无流控、FIFO 深度 16、触发时恰有 8 字节、此前没有排队延迟。下面用“占满前剩余时间”作为保守预算。

```text
Tchar = 10 / baud
Tfill = (FIFO_depth - trigger_level) * Tchar
115200 baud   -> 86.806 us/字符 -> 694.44 us 占满
3000000 baud  ->  3.333 us/字符 ->  26.67 us 占满
```

第 16 个字节占满 FIFO 后，再到来的字符才面临溢出风险。具体覆盖或丢弃行为取决于 UART IP。实际还应扣除线路同步、总线、接收器相位等余量，并验证后续排空速率。不能把占满时间当成精确的硬件 overrun 触发点。

### 20.2　把延迟拆成五段

| 区间 | 主要影响因素 |
|---|---|
| IRQ 线有效 → 目的页接收 | APLIC、互连、桥接与访问控制 |
| 目的页接收 → 首次 S trap | 文件使能、阈值、Hart 屏蔽、M 级停留 |
| 首次 TEE trap → Linux 获得可抢占窗口 | 挂起、Monitor、调用方原本的关中断区间 |
| Linux trap → claim 到 45 | 入口保存、优先级、其他候选、两层循环 |
| claim → 首次 RBR 读完成 | IRQ 分发、端口锁、共享链长度、MMIO 延迟 |

**例题。** 在 3 Mbaud 下，若从水位触发到首读耗时 40 μs，则这段时间约可进入 12 个字符，超过 8 个剩余槽。即使日志里每次都有正确的 `0x002d002d`，仍应优先查 LSR.OE 和这五段延迟。用仿真的 SoC 时间或校准后的周期换算，不能用主机上等待仿真跑完的墙钟时间。

**源码与规范**　[TI TL16C550C · FIFO 与流控](https://www.ti.com/lit/ds/symlink/tl16c550c.pdf) · [FIFO 参数](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L74-L81) · [接收状态处理](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1686-L1745)

---

## 21　三段记录，分别定位到哪一层

每段记录都是独立的假想观测。先写出一个最可能的解释，再找一条能够推翻它的证据。在拿不到板卡时，这样读代码可以发现缺失的设计约束。

### 21.1　MSI 落在了另一张页上

目标仍为 index 5，却看到 `0x28005000 ← 45`。位于 `0x28028000` 的 S 文件始终没有 pending。先核对哪个字段？

**推演。** 在本文的 3 位 guest 布局下，错误地址对应页号 5，即 Hart 0 的 guest 槽 5，实际可能未实现。它恰好等于将每 Hart 步长误当成 4 KiB 的结果。先核对根域 S 的 LHXS、Linux 的 guest-index-bits 和发起端 target。若硬件真实布局就是零个 guest 位，应重新修订预期地址。

### 21.2　读到记录，仍没有 trap

`EIP[45]=1`、`EIE[45]=1`、阈值为 0，读 `stopei` 得到 45，Hart 在 S-mode，SIE 和 SEIE 都为 1。能否就此认定 CPU 出错？

**推演。** 先确认 `eidelivery` 以及同一时刻的 SEIP 和委托。若 delivery 为 0，所有观测都合理。若此时执行一次写 `stopei` 的“调试读取”，会主动清掉这个 pending，破坏现场。

### 21.3　改亲和性后 Linux IRQ 号没变

IRQ 73 从 CPU 5 移到 CPU 9，新 target 的低 11 位变成 31。旧 CPU 仍可能收到在途 MSI。如何证明没有丢通知？

**推演。** 检查 `imsic_irq_set_affinity()` 是否分配了新 vector、改写消息并记录旧向量迁移。再查 `__imsic_local_sync()` 对旧 pending 的读清与向新页重发。重发可能来自 CPU 的 MMIO 写。以旧、新页、两组 ID、迁移时间和最终设备服务为证据，不能要求两颗 CPU 都认领 45。

> **交付给验证同事的最小记录**　同一时间轴上保留 UART 水位与 IRQ、APLIC 输入和转发、MSI 地址和数据、目标文件 EIP/EIE、Hart 特权级与向量、claim 的 PC/结果、首笔 RBR、EOI 写入，以及发生切换时的 Monitor 进出点。优先使用被动观测，避免探针改变设备状态。

**源码与规范**　[修改亲和性](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-platform.c#L95-L130) · [在途通知迁移](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-state.c#L127-L164) · [目标 CPU 认领](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L73-L106)

---

## 附录 A　一次接收的完整执行记录

下列是可对照 RTL 与软件符号的**示例记录**。编号仅表示先后，缩进文字标记条件分支。部分内联、回调和循环已合并。正常路径与 TEE 让出路径都在 Linux 入口处汇合。

```text
01  UART0        RX FIFO 7 -> 8，IER.RDI=1，IRQ=1
02  S-APLIC      source=10，SM=6，target=0x0014002d
03  Interconnect write32_le(0x28028000, 0x0000002d)
04  IMSIC 5/S    EIP[45]=1，EIE[45]=1，threshold=0，delivery=1
05  Hart 5       SEIP=1，检查当前执行域、模式、SEIE 和 SIE

    若此时 OP-TEE 允许 foreign，且具有匹配的 Monitor
5a  OP-TEE       thread_trap_vect -> trap_from_kernel 或 trap_from_user
5b  OP-TEE       (1 << 9) & 0x222 -> thread_foreign_interrupt_handler
5c  OP-TEE       thread_state_suspend -> thread_return_to_udomain
5d  Monitor      恢复 Linux，未认领 45，等待 Linux 能够响应 SEI

06  Linux        scause=0x8000000000000009，PC=handle_exception
07  Linux        do_irq -> handle_riscv_irq -> handle_arch_irq
08  INTC         riscv_intc_aia_irq，stopi.IID=9
09  INTC         generic_handle_domain_irq(intc_domain, 9)
10  IMSIC        imsic_handle_irq，stopei 读写返回 0x002d002d
11  IMSIC        imsic_vector_from_local_id(5, 45) -> hwirq=73
12  IRQ core     generic_handle_domain_irq(imsic->base_domain, 73)
13  IRQ core     handle_fasteoi_irq -> handle_irq_event -> action
14  8250         serial8250_interrupt -> serial8250_default_handle_irq
15  8250         serial8250_handle_irq -> serial8250_rx_chars
16  8250         serial8250_read_char，RBR 读到 0x41 ... 0x48
17  TTY          uart_insert_char 逐字节入队，tty_flip_buffer_push
18  APLIC        aplic_msi_irq_eoi -> aplic_msi_irq_retrigger_level
19  S-APLIC      write32_le(0x0d002000, 10)，输入低则不再触发
20  Linux        stopei=0，stopi=0，ret_from_exception -> sret

    若步骤 5c 挂起过可信线程，后续还有恢复调用
21  REE / TEE    RETURN_FROM_RPC -> thread_resume_from_rpc
22  OP-TEE       thread_resume -> sret，回到可信线程原执行点
```

> **读记录时的三个问题**　最早缺失的是哪一个动作？视角是否一直在同一颗 Hart 和同一个文件上？哪一次操作改变了后面能看到的状态？

**源码与规范**　[本地循环](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-intc.c#L37-L43) · [认领循环](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L73-L106) · [设备 flow handler 安装](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/msi.c#L786-L798) · [逐字节处理](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1686-L1768) · [OP-TEE 挂起和恢复](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_rv.S#L721-L795)

---

## 附录 B　复核版本与阅读入口

正文中的短链接固定在以下版本，点击可跳到相应源码行。寄存器演算、流程图、时序图和故障样本为独立教学示例。若厂商分支更改了代码，以实际编译配置、固件和最终 DT 所描述的硬件为准。

### 规范与设备模型

- [RISC-V AIA 1.0，修订版 2025-03-12](https://docs.riscv.org/reference/aia/_attachments/riscv-interrupts.pdf)。优先读 §3.7–3.10 的 IMSIC 文件、§4.5 的 APLIC 寄存器、§4.7 的 pending、§4.9 的 MSI 转发，以及 §5.4.2 的 stopi。
- [特权规范 M 级](https://docs.riscv.org/reference/isa/priv/machine.html) 与 [S 级](https://docs.riscv.org/reference/isa/priv/supervisor.html)。重点是 delegation、pending、trap 栈和返回条件。
- [TL16C550C 数据手册](https://www.ti.com/lit/ds/symlink/tl16c550c.pdf)。用作 16550 兼容寄存器与水位的实例，片上 UART 的寄存器跨度、FIFO 深度、超时和清除语义须按实际 IP 校准。

### 代码分三遍读

| 固定基线 | 第一遍看配置 | 第二遍看运行 | 第三遍看边界 |
|---|---|---|---|
| OpenSBI v1.7 | [fdt_helper.c](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/fdt/fdt_helper.c#L656-L766)、[aplic.c](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/irqchip/aplic.c#L168-L259) | [sbi_hart.c](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_hart.c#L209-L246)、[fdt_irqchip_imsic.c](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/utils/irqchip/fdt_irqchip_imsic.c#L61-L80) | [sbi_domain_context.c](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_domain_context.c#L96-L158)、[sbi_ecall.c](https://github.com/riscv-software-src/opensbi/blob/v1.7/lib/sbi/sbi_ecall.c#L120-L164) |
| Linux v6.12 | [aplic-msi](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-aplic-msi.c#L80-L173)、[imsic-platform](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-platform.c#L66-L164) | [entry.S](https://github.com/torvalds/linux/blob/v6.12/arch/riscv/kernel/entry.S#L95-L188)、[intc](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-intc.c#L29-L43)、[imsic-early](https://github.com/torvalds/linux/blob/v6.12/drivers/irqchip/irq-riscv-imsic-early.c#L73-L106) | [fasteoi](https://github.com/torvalds/linux/blob/v6.12/kernel/irq/chip.c#L657-L723)、[8250_core](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_core.c#L68-L103)、[8250_port](https://github.com/torvalds/linux/blob/v6.12/drivers/tty/serial/8250/8250_port.c#L1889-L1951) |
| OP-TEE OS 4.8.0 | [conf.mk](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/plat-virt/conf.mk#L22-L46)、[platform_config.h](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/plat-virt/platform_config.h#L112-L114) | [thread_rv.S](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_rv.S#L45-L143)、[thread_arch.c](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_arch.c#L416-L459) | [返回通路](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_optee_abi_rv.S#L19-L41)、[RPC 恢复](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/arch/riscv/kernel/thread_optee_abi.c#L53-L80)、[imsic.c](https://github.com/OP-TEE/optee_os/blob/4.8.0/core/drivers/imsic.c#L353-L395) |

### 开始审查项目分支时，先拿到四样材料

1. UART 寄存器手册、SoC 中断源表，以及 APLIC 与 IMSIC 的物理地址译码。
2. OpenSBI 输入 DT、Linux 最终 DT、CPU 编号和 IMSIC 页次序的对照表。
3. 三个软件工程的 commit 和实际构建配置，特别是 TEE 的 foreign/native 掩码。
4. Monitor 与普通世界的调用入口、返回约定、S 文件所有权和最长不可抢占时间。

> **最后的验收标准**　能用同一组证据解释谁记录了通知、谁取得执行权、谁认领了这条 IRQ、谁消除了设备条件，以及可信线程是否从正确位置继续执行。
