# RPMI Memory Parcel 与 RISC-V Smmpt 动态内存保护

**实现与验证清单 · RV64 · Linux ↔ OpenSBI/RDSM ↔ OP-TEE**  
基线核对日期为 2026-12-28。本文是源码走读和工程设计，所有勾选框均为待移植、待确认或待验证工作。已有的协议代码也要在目标平台上验收。文末 Python 示例用于检查数值与判据，不访问硬件。

## 1　先确定需要证明的命题

在一块 Linux 独占、允许出借的普通 DRAM 上，保持测试用的 S-stage PTE 条件一致。OP-TEE 域在最终接受前不能读写，最终接受后可以读写且不能执行，成功释放后再次不能读写。Linux 在成功回收前持有页面，回收后重用页面时，历史上运行过 OP-TEE 的 hart 也不能再接触该页。更换成真实 TA 时还要验证引用、映射和跨 hart 恢复。

首版约束是单 REE、单 TEE、每个端点独占一个 Supervisor Domain、SPA 直接寻址、4 KiB、单接收方、原 Linux 权限为 RW/NX、SHARE 双方 RW/NX、无设备访问。首版从专用动态候选池取页，未授权时 TEE 无权访问。LEND、DONATE、G-stage、跨设备和多代理端点的增量分别在末节列出。地址仅为假设的测试向量，须先由平台保留。文中的 strict、epoch、隔离记录和事务函数都是设计建议，不是现有 RPMI 消息或 ABI 承诺。

### 版本与源码入口

| 基线 | 阅读入口 | 重点 |
|---|---|---|
| RPMI 工作稿 a0fb99be | [Parcel 定义](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L228-L353) · [服务](https://github.com/riscv-non-isa/riscv-rpmi/blob/a0fb99be8f01919910fa9d1f9650f09fcdc9b3aa/src/srvgrp-tee.adoc#L1698-L2707) | 0x0d–0x12、独占来源、分段与取消 |
| SDAP 69b7da3 | [Smsd](https://github.com/riscv/riscv-smmtt/blob/69b7da33e40652472ceed79f6bcd22ea59c4a6f8/modules/ROOT/pages/smsd.adoc) · [MPT 结构](https://github.com/riscv/riscv-smmtt/blob/69b7da33e40652472ceed79f6bcd22ea59c4a6f8/modules/ROOT/pages/smmpt.adoc#L332-L357) | 本地 MFENCE.PA、SDID、XWR |
| Build f41394f0 | [实验边界](https://github.com/qc-azarrabi/build/blob/f41394f0995e1988a5bde6f486a618a3cb6aad00/qemu_riscv64_rpmi.md#L77-L102) · [板级配置](https://github.com/qc-azarrabi/build/tree/f41394f0995e1988a5bde6f486a618a3cb6aad00/br-ext/board/qemu/riscv64-rpmi) | 单 hart，TEST_SHARED_RAM，未验证动态隔离 |
| Linux 6bd53111 | [驱动](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/optee/rpmi_abi.c#L67-L198) · [传输](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/firmware/riscv_rpmi_tee/driver.c#L546-L860) · [页释放](https://github.com/qc-azarrabi/linux/blob/6bd5311149113286017e5152d420811ad3aed39f/drivers/tee/tee_shm.c) | 页所有权、SG、nonce、错误出口 |
| OpenSBI 0a5f1527 | [内存服务](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/utils/mpxy/rpmi_tee_memory.c) · [域切换](https://github.com/qc-azarrabi/opensbi/blob/0a5f15274d2a477d0577cd880b6a7565c3ebb981/lib/sbi/sbi_domain_context.c#L108-L193) | 保护钩子、busy、disconnect |
| OP-TEE 46b9e1ec | [内存对象](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_shm.c) · [线程](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/optee_rpmi_thread.c) · [协议](https://github.com/qc-azarrabi/optee_os/blob/46b9e1ecf9a2cd211c1c8aece7954625db9662e0/core/arch/riscv/kernel/rpmi_tee.c#L277-L438) | PR #8144 实验代码，lazy accept |
| 独立的 OpenSBI RFC v7 | [完整系列](https://lore.kernel.org/opensbi/20261102043400.287938-1-rahul.pathak@oss.qualcomm.com/) · [5/6 源码](https://lore.kernel.org/opensbi/20261102043400.287938-6-rahul.pathak@oss.qualcomm.com/) | 需要移植及核对依赖。上面的固件快照没有自动合入它 |

### 三份状态与两种授权策略

MPT 决定某域能碰哪些 PA，PTE 决定哪条 VA 路径可以使用这些 PA，MOBJ 决定这个软件对象是否还能被借用。每一层都有独立的失效点。即使 OP-TEE 删除了所有合法 PTE，只有 MPT 已撤权，才能约束该域重新建立 PTE 后的物理访问能力。

| 事件 | 固件状态 | OP-TEE 缓存 | Linux / TEE 的 MPT | 允许 Linux 把页交给别的用途 |
|---|---|---|---|---|
| CREATE 前，Linux 已准备页 | 无记录 | 无 | RW / 无 | 仅在放弃操作且没有待决请求时 |
| CREATE 分段 | CREATING | 无 | RW / 无 | 否 |
| FINALIZE | CREATED | 未见过 | RW / 无 | 否 |
| 首次 ACCEPT 尚有块 | ACCEPTING | ACCEPTING | RW / 无 | 否 |
| 最终 ACCEPT 已提交，OP-TEE 正校验 | ACCEPTED | ACCEPTING | RW / RW | 否 |
| 正在使用或 RPC 挂起 | ACCEPTED | ACTIVE | RW / RW | 否 |
| 末次 put，保留接受缓存 | ACCEPTED | INACTIVE | RW / RW | 否 |
| RELEASE 成功 | CREATED | 清理完成后无 | RW / 无 | 否 |
| RECLAIM 成功且 Linux 本地引用也释放 | 无记录 | 无 | RW / 无 | 是 |
| 超时或硬件状态不确定 | 需保留隔离记录 | 禁止复用 | 未证实 | 否 |

上表采用按注册期授权的缓存策略。若产品要求在最后一次调用结束即撤权，则必须在引用排空后执行 RELEASE，下一次使用重新 ACCEPT，同时避免在自旋锁内做同步调用。INACTIVE 不能同时表示“仍已接受”和“已撤权可直接复用”。

### 单笔测试向量

以已保留的三页 P0=0x85005000、P1=0x85006000、P2=0x86201000 为例。Linux 第一个块包含两页，第二个块包含一页。offset=0xf80，length=0x2000。三个有效片段为 128、4096、3968 字节。总授权覆盖 12288 字节，超出逻辑缓冲区 4096 字节。原始用户页首尾含其他数据时，使用独占页或拷贝缓冲区。MPT 对 TA 别名及字节范围不做隔离。

| 项 | 计算结果 |
|---|---|
| 两对 BLOCK_LOW / HIGH | (0x85005001, 0)、(0x86201000, 0)，均按小端传输 |
| 访问标志 | RPMI RW 为 0x60000000，XWR 为 0b011 |
| P0、P1 | 同一个 L0 非 NAPOT MPTE，slot 5、6，对应 shift 23、26 |
| P2 | 另一 MPTE，slot 1，shift 11 |
| 第一个 MPTE | 起始 0x3（V=1、L=1），两个 slot 写入后为 0x0d800003 |
| 第二个 MPTE | 起始 0x3，写入后为 0x1803 |
| 完成撤权 | 在没有其他修改时两项均回 0x3。若邻页被其他事务更改，保留邻页现值 |

## 2　开发清单与合并顺序

每项均写明操作对象和可观察结果。先按顺序完成单 hart 闭环，再开放多 hart。首版测试保留独立的控制通道与动态数据页。控制通道不依赖需要由它申请的那笔授权。

### P01　冻结版本和启动环境 · 平台与固件

- [ ] 01.01 保存 manifest -r、三份 DT、OpenSBI .config、OP-TEE 配置、链接 map、RTL 或模型版本。记录支持的 mmpt.MODE、SDID 位数、每 hart 的可用模式。验收时从归档能唯一确定实验组合。
- [ ] 01.02 在原始单 hart 配置跑服务发现、xtest 和解绑重绑，结果单列为协议基线。交付日志注明 TEST_SHARED_RAM、CPU 数、实际测试数量。
- [ ] 01.03 将 RFC v7 的 domain state、memory class、DT 探测、hart 扩展、MPT core、coldboot 依赖按顺序移植。检查使用的指令编码、CSR WARL 回读与 RTL 版本。模型不实现扩展时停止硬件结论，仍可执行后端单测。
- [ ] 01.04 让测试后端与真实后端互斥。当前 rpmi_tee_memory.c 的 #else 是编译错误，须实现实际分支并修改 Kconfig 依赖。严格构建缺少能力时禁用该项服务或拒绝启动，不自动改成预共享。
- [ ] 01.05 修改 firmware.dts 的 tee_domain，取消候选池上来自 &ram 0x1b 的预授权，保留 OP-TEE 私有 RAM、DTB、UART、必要的每 hart MPXY 通道。确认没有其他大范围映射提高最终权限。检查 PMP/Smepmp 不会继续挡住授权后的页。
- [ ] 01.06 分离候选区与实际可访问区。optee.dts 给出可信的候选 RAM 描述，core_pbuf_is 仍能识别合法 NS 页。排除 OpenSBI、MPT 表、固件 DT、所有私有 RAM、控制页及 MMIO。验证候选页在接受前的真实读写被拒绝。
- [ ] 01.07 重新计算固件堆、MPT 表池和最大事务日志。示例 firmware.dts 的 heap-size 为 0x40000，构建还有固件保留上限。16 hart 的栈、每 hart scratch 和表页都要计入。内存不足须在写表前返回。

### P02　定义可共享页面和输入校验 · Linux 与 OpenSBI

- [ ] 02.01 用专用的 Linux 动态候选池分配测试页，原始权限固定 RW/NX。把命令、RPC 和数据页都纳入策略。未接入的普通用户页走受控拷贝或拒绝，明确何时复制输入与输出。
- [ ] 02.02 在 optee_rpmi_shm_register → rpmi_tee_op_memory_share → rpmi_tee_parcel_create / append 记录 page_count、block_count、nonce。校验分段前后页顺序和偏移一致，不因物理排序而改变 TA 所见内容。
- [ ] 02.03 在 parcel_decode_blocks 保留区间溢出、块内和跨批次及跨 Parcel 重叠检查。4096 页是该固件整笔上限，协议单块也能描述 4096 页。测试 4096、4097、跨越 PA 上限和 4 GiB 以上地址。
- [ ] 02.04 在 parcel_protect_check 将“双方已 RW”改为“来源具备独占且可授予的权限，目标域目前无权，页面处于候选池”。按有效权限与平台所有权表校验每一段，检查申请权限是原始权限子集。允许当前 Parcel 自己占有的历史 batch 通过复核。
- [ ] 02.05 校验真实调用端点、目标端点、对应域和协议特性。只接收单 receiver 的 SHARE RW/RW，拒绝不支持的标志、空最终列表、同域映射和可执行授权。不能让 RPMI 高位标志直接写入 XWR。
- [ ] 02.06 ID 由固件分配，nonce 来自此分支 Linux IDA。校验 creator_id、receiver、id、nonce、两端权限。为断连和延迟响应增加端点代次和内部事务序号。不能向未扩展的 RELEASE/RECLAIM 消息擅加字段。
- [ ] 02.07 决定分段 ACCEPT 时的 RECLAIM 语义。工作稿要求取消未完成的接受，本分支直接拒绝。实现符合所选版本的取消，保留当前 busy 操作的串行化。确认迟到的 ACCEPT_MEMORY 无法命中新一代操作。

### P03　MPT 后端 · OpenSBI/RDSM

- [ ] 03.01 接口以可信 domain 对象和事务为入参。通过 rpmi_tee_endpoint_domain 取得域，复用 RFC 的 domain state。首版可在所有 hart 上保持同一软件域的 SDID 取值一致，但必须验证每个 hart 都可表示且不冲突。标识不足时采用可证明的全同步切换或拒绝该配置。
- [ ] 03.02 为 tee_parcel 关联保护记录，保存规范化后的区间副本、原权限、目标权限、已提交代次、当前结果。页保留从首批被登记时开始，贯穿 CREATED、ACCEPTED 和已 RELEASE 的状态，直到 RECLAIM 确认。创建和 APPEND 失败只释放本次未提交的资源。
- [ ] 03.03 在候选池预建普通 L0 叶并固定上级指针。拒绝非预期的大叶、NAPOT 及非叶变化。按每个 L0 表覆盖 32 MiB 计算预算，计入非对齐边界、上层表及多域副本。验收时授权路径不因现场分配表页失败而部分写入。
- [ ] 03.04 研究 RFC lib/sbi/sbi_hart_mpt.c 的 sbi_mpt_share_region、sbi_mpt_unshare_region、sbi_mpt_query_access，以及 lib/sbi/sbi_mpt.c 的 rv64_walk_alloc、rv64_split_leaf、rv64_napot_demote、__rv64_map_range。保留静态区域与动态授权之间清晰的账本边界。不能让碎片数量依赖静态 regions[] 的剩余槽数。
- [ ] 03.05 以 (目标根表, MPTE 实际位置) 合并修改。每项记录 mask、old_bits、new_bits。页 5 和 6 可共用一项。并发回滚只能恢复本事务持有的字段，不覆盖其他事务后来写入的邻页权限。
- [ ] 03.06 在写前预留事务日志、同步资源和恢复记录。校验所有旧权限、根表版本、端点代次。对一个域使用串行提交令牌，或按可信域序号固定排序。不同 parcel 的 busy 不保护同一 MPTE。
- [ ] 03.07 首版写表前暂停所有能使用目标权限的执行者并阻止进入。在保护锁下对齐、整宽读改写 64-bit MPTE，保留 V/L、邻页和保留位约束。整笔涉及多个 MPTE 时，仅靠单项原子写不能提供整体不可见性。
- [ ] 03.08 使用可信平台的发布、远程同步和确认协议。单 hart 先用 MFENCE.PA x0,x0。写 mmpt、普通 FENCE、SFENCE.VMA、FENCE.I 均不替代该操作。指令或模型必须匹配选定规范。
- [ ] 03.09 sbi_mpt_query_access 用于诊断内存中表的权限。它不能证明硬件缓存、远端 hart 或设备已经同步。强制额外做实际 S-mode 访问验证。
- [ ] 03.10 事务结果至少区分未改表、已提交、旧状态已恢复且已同步、结果未知四类。授权失败若已部分写入，必须保持隔离，恢复本事务字段并重新同步。撤权失败优先维持禁止进入并继续收紧，禁止自动重新开放。

### P04　绑定 OpenSBI 状态机 · lib/utils/mpxy/rpmi_tee_memory.c

- [ ] 04.01 在 108–192 行附近接入真实 protection ops。保留 parcel_protect_run 在全局锁外执行慢操作的模式。单独增加保护状态和令牌，防止 busy 清除被误认为硬件同步完成。
- [ ] 04.02 CREATE / APPEND 的最终批才调用 protect_create。首版 Linux 权限不变，仍需确认原权限与可共享性。若后来允许创建者降权，在 FINALIZE 响应前完成创建者侧同步。
- [ ] 04.03 parcel_accept 与 parcel_accept_memory 两个最终出口共用提交函数。只在全部块可成功交付时授予 TEE，返回中间片段时记录 receive_next，禁止提前访问；错误时恢复为未接受或进入隔离处理。
- [ ] 04.04 parcel_release 分开处理取消 ACCEPTING 与撤销 ACCEPTED。前者无需撤掉未授予的权限，后者仅在旧访问排空、写表、同步并验证完成后才能回到 CREATED 并发 SUCCESS。
- [ ] 04.05 parcel_reclaim 遇到已接受的对象拒绝。对未完成的创建允许取消。对已释放或从未接受的对象确认无有效接收者、无未决硬件事务、创建者权限已恢复，再删除登记并回收 id。
- [ ] 04.06 在 protect_run 重新加锁后复核 endpoint epoch、busy 所属者、事务结果和 disconnected。断连先封闭新提交，等待或接管进行中的提交，再撤销所有已生效权限。只有受保护的旧请求不可能晚到时才允许 id 重用。
- [ ] 04.07 改造 CREATE 的 out_free、APPEND 的回滚、parcel_abort_accept、请求尾部自动改 CREATED 和 disconnect 清理。硬件结果不确定时保留区间与恢复信息，普通 RECLAIM 不可越过隔离。不能仅加一个 enum 而保留旧的自动清理。
- [ ] 04.08 当前 disconnect 主要处理 receiver。补充 creator 消失、双方复位和固件重启策略。若无法证明历史授权消失，冻结池和相关域直至可信恢复，拒绝分配旧页。

### P05　OP-TEE 生命周期 · core/arch/riscv/kernel

- [ ] 05.01 保留 optee_rpmi_shm.c 的 (creator_id, global_id) 索引和 ACCEPTING 排重。缓存命中须匹配当前连接代次。未认证来源不可用消息内自报值代替。
- [ ] 05.02 rpmi_tee.c 区分明确拒绝、分段中止、返回格式错误和传输结果未知。needs_release=true 表示可能需要清理。最终接受后 core_pbuf_is、页列表复制、分配或映射失败均需对账。
- [ ] 05.03 rpmi_parcel_accept 在完整接受、验证页序列和容量后才发布借用引用。严格模式下 CORE_MEM_NON_SEC 表示候选地址通过分类。不得在查询前访问尚未接受的普通 RAM。
- [ ] 05.04 区分 mobj.refc、mapcount、activation_pins、固件 ACCEPTED。parcel_dec_map 仅释放 Core VA。检查 User TA 的 vm_map_param、vm_clean_param、会话异常退出、PTA 临时内核映射和 RPC view 对父引用的持有。
- [ ] 05.05 保留最后引用回调的并发语义。选定注销策略。可以返回 BUSY 由可靠工作队列重试，或登记关闭意图后拒绝新借用并等待排空。不能持自旋锁等待其他线程释放，不能阻塞唯一能使 RPC 继续的执行上下文。
- [ ] 05.06 release_entry 改为可返回结果。RELEASING 期间禁止新借用，收到确定成功后才移除本地记录。失联时记录待对账键、父对象状态和错误，必要时保留页列表。不得丢掉最后的恢复线索。
- [ ] 05.07 rpmi_shm_unregister 必须传播 RELEASE 结果；未知键的成功仅表示本地没有借用，不能给 Linux 充当物理撤权凭据。release_payload 先确认成功再通知 SHM_FREE，失败时安排可恢复的清理。
- [ ] 05.08 在 yielding_call_with_arg 检查命令区与 RPC 区不重叠、长度、偏移；在 set_pmem_param 检查数据范围。RPC 期间命令对象、数据对象和子 view 按各自生命周期持有。resume token 与原调用者、代次、挂起状态绑定，跨 hart 不复用旧 hart 的临时请求指针。
- [ ] 05.09 校核 parcel_inc_map、unmap_entry 与 tlbi_remote 的锁顺序。现有映射路径可能在 ctx->lock 下触发底层同步。M-mode 同步处理者不能回调等待该锁，必要时两阶段拆分。验证已切回 Linux 的 hart 返回时没有旧的 OP-TEE VA→PA。

### P06　Linux 页的最后一道保护 · drivers/tee 与 drivers/firmware

- [ ] 06.01 在 CREATE 发出前建立独立的页持有记录。保存设备/上下文引用、已 pin 用户页或池分配句柄、nonce、可用时的 id、端点代次及完成状态。记录自身内存不能依赖通信失败后临时分配。
- [ ] 06.02 optee_rpmi_shm_unregister 先禁止普通查找，再区分 TEE 注销结果和固件 reclaim 结果。若先移除公开映射，须由独立恢复表接管。不能用第二次返回码覆盖第一处诊断。
- [ ] 06.03 过滤 tee_shm_release 的 release_registered_pages、tee_dyn_shm_free_helper 的 free_pages_exact 及注册失败出口。在通用层显式转移资源所有权或使用后端专属生命周期。仅返回错误或保留 nonce 不足以保页。
- [ ] 06.04 还要覆盖 memory_share 响应丢失且未拿到 id、APPEND 失败且中止失败、handle_map_add 失败、supplicant 路径、设备解绑和进程关闭。支持查询时对账；无查询且不能确认时隔离、保留 pin 或由可信复位清理。
- [ ] 06.05 消除重复释放。确认同一事务的 RECLAIM 成功并排空本地引用后才 free/unpin 并回收 nonce，处理队列和正常关闭路径只能有一方执行最终释放。超时、INVALID_PARAM 或普通 NOT_FOUND 单独均不证明已回收。
- [ ] 06.06 用户页 pin 保证物理驻留，不能阻止 Linux 用户进程继续写。共享输入先复制到 TEE 私有内存再用于稳定的安全判断。需要不可变或保密语义时明确选择复制或独占协议。

### P07　16 hart 与域切换 · 固件优先

- [ ] 07.01 首版使用所有可能运行目标域的在线 hart 做保守同步，另为掉电和暂停 hart 记录重入要求。不要只取 assigned_harts。若硬件 SDID 是本地分配，查目标 hart 的映射，调试版直接做本地全量 MFENCE.PA。
- [ ] 07.02 在域激活、warmboot、RPC 恢复及从 M-mode 返回被打断上下文的所有入口建立同一准入检查。关闭入口与枚举在运行 hart 必须串行化，保证进入者要么在同步集合中，要么等待新代次。
- [ ] 07.03 准备阶段让其他目标 hart 进入不再访问旧页的可信上下文，按平台要求排空在途访存，保持门关闭。协调 hart 自己也参加。不要在持有远端处理路径必需的锁时等待 ACK。
- [ ] 07.04 发布阶段完成所有 MPTE 修改后，用有序的请求/应答和平台所需的内存与 I/O 屏障确保远端先看见更新，再执行本地 MFENCE.PA。确认回复带事务序号、域和 hart 标识。收齐前禁止返回成功。
- [ ] 07.05 单独跟踪 S-stage 页表变化，确认 SFENCE.VMA 作用于正确的 SDID。重入时将历史 TLB 和 MPT 同步分开处理。SDID 复用还要处理旧地址转换及其他按 SDID 标记的状态。
- [ ] 07.06 超时注入时保留资源，明确失联 hart 是否已可信停机。未得到可信停机证明不得直接把它从等待集合删除。测试 2→4→16 hart，覆盖跨 hart RPC 和重复切换。
- [ ] 07.07 先完成保守版，再考虑 resident mask、代次延迟失效、按 PA 失效等优化。按地址操作前验证 rs1=PA>>2，仅适用于覆盖叶项的修改；修改非叶、改变模式或无法确定范围时扩大同步范围。

### P08　测试与交付 · 仿真、RTL、板级

使用可信测试固件事先登记的无敏感内容页，给每个探针设置可恢复的预期故障处理。在独立的硬件权限试验中保留测试 VA 映射作为对照，正常 OP-TEE 业务路径仍要在 RELEASE 前移除映射。用相同权限的 PTE、相同 PMP/PMA 和不同 MPT 进行 A/B，避免把没有映射产生的 page fault 误诊为隔离成功。

| 用例 | 操作 | 通过条件 |
|---|---|---|
| V01 | 原始预共享环境跑 xtest | 记录功能基线，无硬件撤权结论 |
| V02 | 创建前与 FINALIZE 后测试 TEE 的读写 | 两次均拒绝，Linux 保持 RW |
| V03 | 强制两段 ACCEPT，首段已返回部分 PA | 首段两块均不可访问，最后一段提交后两块都可用 |
| V04 | 接受分段期间发 RELEASE，再重新接受 | 取消不更改 MPTE，后续完整接受成功 |
| V05 | 在 ACCEPTING 发 RECLAIM | 按锁定的工作稿测试取消及过期片段，单列原分支差异 |
| V06 | 第 2 个 MPTE 更新前注入失败 | 任何可运行 TEE hart 均未见半份权限；回滚后邻页不变 |
| V07 | 同一 MPTE 上两个不同 Parcel 分别修改不同页 | 两笔更新均保留，独立释放不影响另一笔 |
| V08 | 同页重复、部分交叉、跨 APPEND 或跨 Parcel 重叠 | 拒绝，已有保留和 MPTE 不受影响，原 Parcel 仍可回收 |
| V09 | 接受后访问数据并检查 NX | 读写成功，受控执行探针被拒绝；授予页以外不变 |
| V10 | 内核 mapcount 归零，TA 仍持有引用 | 不能成功注销或回收 |
| V11 | 末次 put 后再次使用 | INACTIVE 缓存期仍 ACCEPTED，命中时不重复 ACCEPT |
| V12 | hart 0 RPC 挂起、并发注销、hart 7 恢复 | 挂起期间保留对象，恢复后数据和调用者身份正确 |
| V13 | TEE 在 hart 7 预热旧权限，切回 Linux，hart 0 撤权 | hart 7 重新入域首次访问即被拒绝 |
| V14 | 发布后缺少一个远端 ACK，另注入旧代次 ACK | 不接受旧确认，不返回成功，不回收页 |
| V15 | 硬件已接受但 OP-TEE 页数组分配失败 | 补偿 RELEASE，失败则保留可对账记录 |
| V16 | RELEASE 或 RECLAIM 已提交，故意丢响应 | 不误报成功，不按裸 ID 盲重试，确认后恰好释放一次 |
| V17 | ACCEPT 提交与断连同时发生 | 断连完成后无迟到授权，无页泄漏到新连接 |
| V18 | Linux 注册失败、进程退出、supplicant 停止、unbind/rebind | 不确定的页保留且可追踪；确认清理后资源恢复 |
| V19 | 持续运行单页与碎片化大请求，跨 2/4/16 hart | 计数回归基线，记录同步次数、P50/P99 和表池峰值 |
| V20 | Linux 回收后用新内容重用，TEE 执行受控读写探针 | 读写均拒绝，新内容未被旧域修改，所有 hart 均有证据 |

- [ ] 08.01 在可信日志记录时间、事件、事务代次、端点代次、hart、逻辑域、SDID、Parcel 键、页数、块数、软件状态、旧/新 XWR、目标与 ACK 掩码、错误层次。正式环境隐藏敏感物理地址、内容和可复用标识。
- [ ] 08.02 用 V02、V03、V09、V20 证明授权前、授权中、授权后的访问能力。M-mode 直接读取或单纯 dump 表项不能代替有效 S-mode 访问。访问故障同时保存 mcause/mepc/mtval、satp、mmpt 与表项快照，mtval 不当成必然有效的 SPA。
- [ ] 08.03 分别撤掉“远端确认”和“本地页面保留”的模拟成功条件，证明测试能够发现缺少 ACK 和提前复用。任何未知硬件结果都要有隔离记录和唯一清理责任人。
- [ ] 08.04 完成 V01–V20 后逐项归档配置、日志和触发方法，区分代码审查、软件模型、真实 Smmpt 模型及 RTL 结果。未跑的项目保持未勾选。

### 后续独立增量

- [ ] E1 只读共享同步改 Linux 的权限请求、OP-TEE 的接受期望、firmware 校验、内核和用户映射，补充同一 Parcel 多个不同方向 memref 的策略。
- [ ] E2 LEND 在 FINALIZE 撤销 creator，在 ACCEPT 允许 receiver，在 RELEASE 撤销 receiver，在 RECLAIM 恢复 creator；处理 ZERO 标志、在途 DMA 与非一致缓存。DONATE 接受后切换所有权并销毁 Parcel，不套用 RECLAIM。
- [ ] E3 DMA 需要独立的 IOMMU/总线访问控制、设备静止、在途请求排空、IOTLB/设备缓存管理，以及故障确认。GPA 必须解析并固定到可验证 SPA，G-stage 变化分别同步。
- [ ] E4 多个 endpoint 共用同一 Supervisor Domain 时，MPT 仅能按域隔离。细分接口授权、代理身份和生命周期，若要求物理隔离则拆分域或增加其他硬件机制。

## 3　离线自检

将下面代码作为普通 Python 3 脚本运行，不使用 -O。它只验证示例数值、一个接收方的简化 SHARE 状态和 ACK 判据。没有实现 RPMI 传输、并发、页表遍历或真实 fence。None 表示硬件结果不确定，并不表示权限为零。

```python
"""Python 3.10+. Offline assertions for the restricted SHARE profile."""
from dataclasses import dataclass

P0, P1, P2 = 0x85005000, 0x85006000, 0x86201000
PAGE = 4096

def decode(lo, hi):
    assert 0 <= lo < 2**32 and 0 <= hi < 2**32
    n = 1 + (lo & 4095)
    start = (hi << 32) | (lo & ~4095)
    assert start + n * PAGE <= (1 << 43)  # Smmpt43 example
    return [start + i * PAGE for i in range(n)]

def shift(pa):
    return 8 + 3 * ((pa >> 12) & 15)

def replace(entry, pa, rights):
    assert entry & 7 == 3 and pa % PAGE == 0
    assert rights in (0, 1, 3)
    return (entry & ~(7 << shift(pa))) | (rights << shift(pa))

@dataclass
class Share:
    state: str = 'CREATED'
    refs: int = 0
    xwr: int = 0
    pinned: bool = True

    def accept(self, last):
        assert self.state in ('CREATED', 'ACCEPTING')
        self.state = 'ACCEPTED' if last else 'ACCEPTING'
        self.xwr = 3 if last else 0

    def release(self, ack, targets):
        if self.refs:
            return 'BUSY'
        if self.state == 'ACCEPTING':
            self.state = 'CREATED'
            return 'CANCELLED'
        assert self.state == 'ACCEPTED'
        if not targets.issubset(ack):
            self.state, self.xwr = 'QUARANTINED', None
            return 'UNKNOWN'
        self.state, self.xwr = 'CREATED', 0
        return 'OK'

    def reclaim(self):
        if self.state != 'CREATED' or self.refs or self.xwr != 0:
            return False
        self.state, self.pinned = 'NONE', False
        return True

def test():
    assert decode(0x85005001, 0) + decode(0x86201000, 0) == [P0, P1, P2]
    assert decode(0x1000, 1) == [0x100001000]
    assert len(decode(0xfff, 0)) == 4096
    assert (0xf80 + 8192 + PAGE - 1) // PAGE == 3
    assert sum([128, 4096, 3968]) == 8192
    assert [shift(p) for p in (P0, P1, P2)] == [23, 26, 11]
    a = replace(replace(3, P0, 3), P1, 3)
    b = replace(3, P2, 3)
    assert (a, b) == (0x0d800003, 0x1803)
    other = P1 + PAGE
    a = replace(a, other, 1)
    a = replace(replace(a, P0, 0), P1, 0)
    assert a == replace(3, other, 1) and replace(b, P2, 0) == 3
    target = {0, 7}
    s = Share()
    s.accept(False)
    assert s.xwr == 0 and s.release(set(), target) == 'CANCELLED'
    s.accept(False)
    s.accept(True)
    s.refs = 1
    assert s.release(target, target) == 'BUSY' and not s.reclaim()
    s.refs = 0
    assert s.xwr == 3 and not s.reclaim()
    assert s.release(target, target) == 'OK' and s.pinned
    assert s.reclaim() and not s.pinned
    u = Share()
    u.accept(True)
    assert u.release({0}, target) == 'UNKNOWN'
    assert u.xwr is None and not u.reclaim() and u.pinned
    print("PASS: block decoding, XWR, independent slots, cancellation, busy, ACK, quarantine")

if __name__ == '__main__':
    test()
```
