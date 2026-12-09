在 RISC-V **SmMPT**（Supervisor Memory Protection Table，通常隶属于 SMMTT 规范体系）中，**MPT（Memory Protection Table）本质上是一棵面向物理地址空间的 Radix Tree（基数树）**。

如果把传统页表（如 Sv39/Sv48）看作“把虚拟地址 VA 翻译成物理地址 PA”，那么 MPT Radix Tree 做的则是另一件事：**拿着物理地址 PA 一路向下索引，查出这段物理内存对当前 S/U 域允许哪些访问权限（`X` / `W` / `R`）**。它专门用来约束高特权级（如 S-mode）对物理内存的访问，避免传统 PMP 条目数量有限、难以覆盖大范围动态物理内存的问题。

---

### 一、整棵树怎么走？——从 `mmpt` 到叶子 MPTE

你可以把 MPT Radix Tree 想象成一棵**按物理地址高位分段跳转的多叉树**：

1. **树根入口（`mmpt` CSR）**：
硬件从 `mmpt` 寄存器的 `PPN` 字段拿到根表物理页地址，结合当前 MPT 模式确定树高（`LEVELS`）和每个表项大小（`MPTESIZE`）。注意：M-mode 访问通常不走 `mmpt` 约束，主要对非 M-mode 访问生效。
2. **逐层切分地址下标（Radix 索引）**：
以 RV64 常见的多级结构为例，物理地址的高位会被拆成若干个索引字段（例如 `pn[LEVELS-1]` 逐级向下到 `pn[0]`），每一层表项按 `addr + index * MPTESIZE` 做数组寻址，跳转到下一级表的物理页。
3. **遇到叶子节点（`MPTE.L = 1`）终止遍历**：
树**不一定非要走满最底层**。只要在某一层读到的表项 `L=1`，它就是**叶子 MPTE（Leaf MPTE）**，直接给出对应物理范围的 `X/W/R` 权限；若 `L=0`，则是**非叶子 MPTE（Non-leaf MPTE）**，其 `PPN` 指向下一级 MPT 表的基址。
4. **权限检查与 Fault**：
若表项无效（`V=0`）、保留位非法、越界或权限不满足当前访存类型（Load/Store/Fetch），硬件直接触发对应的 Access Fault。

---

### 二、MPT Radix Tree 的关键工程设计亮点

它之所以被称为“Radix Tree”而不只是死板的满高页表，核心在于**压缩层数**与**打包权限位**：

* **提前终止（类似 Radix 压缩/块聚合）**：当一大块连续物理内存拥有相同属性时，可以在较高层级直接放叶子表项（`L=1`），不必为底下所有子页分配下级页表，节省内存和 walk 开销。
* **单个叶子打包多页权限（`XWR` 向量）**：在非 NAPOT 叶子表项中，单个 MPTE 并非只存 1 份 `XWR`，而是打包了多个子页/子槽位的 `XWR` 权限元组（具体数量随模式和层级而定，例如按地址段的高位子索引选出对应的 `XWR[pi]`）。这意味着**一条 MPTE 能同时表达多个页的细粒度权限**，大幅降低表项密度。
* **NAPOT 连续范围压缩（`L=1, N=1`）**：当连续 $2^{G+1}$ 个 MPTE 共享相同的权限与属性时，可通过 `N=1` 与参数 `G` 表达对齐的 2 的幂次大块范围（如常见的大页/巨页对齐块），方便硬件权限缓存（类似 TLB/权限缓存）做聚合缓存。

---

### 三、不同 MPT 模式的规格差异

SmMPT 针对不同位宽和物理地址空间定义了多种模式（如 `Smmpt34`、`Smmpt43`、`Smmpt52`、`Smmpt64`）：

| 模式 | 适用架构 | 寻址位宽 | 树高（`LEVELS`） | 单表项大小（`MPTESIZE`） |
| --- | --- | --- | --- | --- |
| **Smmpt34** | RV32 | 34-bit PA | 2 级 | 4 字节 |
| **Smmpt43** | RV64 | 43-bit PA | 3 级 | 8 字节 |
| **Smmpt52** | RV64 | 52-bit PA | 4 级 | 8 字节 |
| **Smmpt64** | RV64 | 64-bit PA | 5 级 | 8 字节 |

> 实战调试提示：在搭建或验证 SmMPT 时，最容易踩坑的是 **Non-leaf vs. Leaf（`L` 位）判断**、**保留位/非法组合（如 `L=0` 却设了 `N=1`，或 `G` 编码不在当前模式允许集合内）触发的 Access Fault**，以及**权限缓存失效/同步时机**与常规页表 walk 的交互顺序。

---

**RISC-V SmMPT（Supervisor Memory Protection Table）的 MPT walk** 与 **Sv39/Sv48 地址翻译** 虽然都走多级页表遍历，但设计目标完全不同：Sv39/Sv48 负责**虚拟地址（VA）到物理地址（PA）的映射与按需分页**，遇到缺失/越界优先报 **Page Fault**；SmMPT 负责**物理地址（PA）的域访问权限检查（`X/W/R`）**，查表过程本质是做物理内存权限过滤，出错时直接报 **Access Fault**。

---

### 一、核心差异总览

| 对比维度 | SmMPT Walk（物理内存权限表） | Sv39 / Sv48 地址翻译（虚拟地址映射） |
| --- | --- | --- |
| **输入与目标** | 输入 **PA**，输出物理内存对目标域的 **X / W / R** 权限 | 输入 **VA**，输出映射后的 **PA** 及页属性（`R/W/X/U/G/A/D`） |
| **根控制寄存器** | `mmpt` CSR | `satp` CSR（或 `hgatp` / `vsatp`） |
| **表项（MPTE vs. PTE）** | 携带 `L`、`N` 等控制位，以及**多页打包的 `XWR` 权限向量**或 NAPOT 块信息 | 携带 `V`、`R`、`W`、`X`、`U`、`G`、`A`、`D` 及 `PPN`（单页映射） |
| **叶子判定逻辑** | 由 `L` 位（Leaf 标记）及 `N` / `G` 编码决定，**可在非最底层提前终止** | 由 `R/W/X` 组合决定：**三者全 0 为非叶子指针**，任一非 0 为叶子（超级页/大页需检查低位 `PPN` 对齐） |
| **主要异常类型** | **Access Fault**（Load/Store/Instruction access fault） | **Page Fault**（为主，如无效/未映射/权限不足/超级页未对齐）；特定非法/越界或底层硬件错误可触发 **Access Fault** |

---

### 二、页表项（MPTE vs. PTE）格式差异

1. **Sv39 / Sv48 PTE 格式**：
* 64 位表项中，`PPN` 占高位（通常 44 位，随架构/规范定义），低 10 位为标志位（`V` 有效位、读 `R`、写 `W`、执行 `X`、`U` 用户态、`G` 全局、`A` 访问、`D` 脏位，以及保留/扩展位如 `PBMT`）。
* **单页单一映射**：一个 PTE 对应一个物理页框（4KB，或在高层级作为超级页对应 2MB / 1GB / 512GB 对齐块）。


2. **SmMPT MPTE 格式**：
* 面向物理地址空间查权限，不把 `VA -> PA` 翻译当作主输出，而是围绕**权限位压缩与范围表达**组织字段。
* **叶子节点携带权限向量/范围参数**：非叶子表项指向下一级 MPT 表的 `PPN`；叶子 MPTE 则给出目标物理地址段允许的读/写/执行权限，并支持通过标记位/参数表达**多页权限打包**或 **NAPOT（Naturally Aligned Power-of-Two）对齐块压缩**，从而显著降低大块物理内存的 MPT 内存占用。



---

### 三、叶子判定（Leaf Determination）差异

1. **Sv39 / Sv48 的叶子判定**：
* 读出某级 PTE 后，先看 `V=0` 则直接判定无效（触发 Page Fault）。
* 若 `V=1`，看 **`R`、`W`、`X` 是否全为 0**：
* **全为 0**：说明它是**非叶子 PTE（指针）**，取其 `PPN` 继续走下一级页表。
* **任一不为 0**（注意 `R=0` 且 `W=1` 在规范中属于保留/非法组合）：说明它是**叶子 PTE**。若当前不在第 0 级（最底层），则构成超级页（Superpage），硬件还必须检查较低层级对应的 `PPN` 字段是否为 0；若不为 0，属于非对齐超级页，直接终止并报 Page Fault。




2. **SmMPT 的叶子判定**：
* 核心看 **Leaf 标志位（`L`）**（以及 NAPOT 相关编码）：
* **叶子 MPTE（`L=1`）**：不再继续向下一级 MPT 表下钻，直接用该 MPTE 携带的权限信息对当前物理地址做权限校验。
* **非叶子 MPTE（`L=0`）**：继续按地址段索引跳转到下一级 MPT 表。


* 如果设置了 NAPOT 块压缩（如 `L=1` 且带 NAPOT 范围编码），则一个叶子条目可覆盖对齐的 $2^k$ 字节/页范围，无需逐页展开。



---

### 四、Fault 触发机制与行为差异

1. **异常类型不同（Page Fault vs. Access Fault）**：
* **Sv39 / Sv48**：地址映射缺失（`V=0`）、写只读页、执行不可执行页、S-mode 访问无 `SUM` 的 U 页、超级页未对齐等，主要触发 **Page Fault**（`scause` 对应 Instruction / Load / Store Page Fault）。这样操作系统内核的缺页异常处理程序（page fault handler）才能介入做按需分配（Demand Paging）、写时复制（CoW）或换入。
* **SmMPT**：MPT 用于物理内存隔离与权限约束，不属于常规按需调页的软件缺页机制。当 MPT 表项无效/配置非法、遍历越界，或访问权限不满足当前操作（读/写/取指）时，触发的是 **Access Fault**（Load / Store / Instruction access fault）。


2. **与地址翻译的交互与调试关注点**：
* 在同时启用页表地址翻译与 SmMPT 的系统中，实际访存既要过虚拟内存页表，也要受 MPT 物理权限约束；排查挂死或意外 trap 时，需要分清是页表 walk 失败（Page Fault）还是 **MPT 权限/表项校验失败（Access Fault）**。
* 实现或验证 SmMPT 模型时，重点核对三类边界条件：**`mmpt` 模式与树高匹配**、**叶子/非叶子与 NAPOT 编码的合法性组合**，以及**各类非法表项/越界/权限不匹配是否准确上报对应的 Access Fault**。

---

下面用伪代码展示 **SmMPT 的 MPT 表（Memory Protection Table）** 在系统软件（通常由 M-mode 固件/安全监控器管理）中的**生成、更新、权限查询及回收**核心逻辑。

为了突出 Radix Tree 结构，伪代码把物理地址按固定位宽（设每级索引占 `IDX_BITS` 位，步长为 `STEP = 1 << IDX_BITS`）切分成多级表；实际规范中不同 `Smmpt*` 模式、叶子打包权限和 NAPOT 编码细节会有差异，这里聚焦于**树形构建、范围覆盖与节点分裂/合并**的状态机思路。

---

### 一、数据结构定义

```c
struct mpte {
    uint64_t raw;          // 原始表项（含控制位、PPN 或权限字段）
};

struct mpt_node {
    struct mpte *entries;  // 指向当前级 MPT 表页（共 2^IDX_BITS 个表项）
    uint64_t base_pa;      // 该表页的物理基址
    int level;             // 当前层级：LEVELS-1 为根，0 为最底层
};

struct mpt_ctx {
    struct mpt_node *root; // 根表节点，其 base_pa 写入 mmpt.PPN
    int levels;            // 树总层数（如 Smmpt43 为 3，Smmpt52 为 4）
    int idx_bits;          // 每级索引位数
    uint64_t page_size;    // 基础页大小（如 4096）
};

```

---

### 二、MPT 表生成与动态更新（Set Range Permissions）

当固件需要为某段物理地址 `[start_pa, end_pa)` 设置访问权限 `perm`（如 `R | W`、`R | X` 或 `NONE`）时，核心动作是**自顶向下递归遍历 Radix Tree**：

* 若当前范围**完整对齐并覆盖**整棵子树/整个块，直接写入叶子/聚合表项，无需继续下钻。
* 若当前节点原本是**叶子或聚合块**，但新设置要**破坏其整体一致性**（只改其中一部分），先做拆分（Split）展开下级表，再递归处理子区间。

```c
// 提取物理地址 pa 在第 level 层的索引（0 <= level < levels）
uint64_t pa_index(struct mpt_ctx *ctx, uint64_t pa, int level) {
    int shift = ctx->page_shift + level * ctx->idx_bits;
    uint64_t mask = (1ULL << ctx->idx_bits) - 1ULL;
    return (pa >> shift) & mask;
}

// 计算当前 level 单个表项覆盖的物理字节跨度
uint64_t level_span(struct mpt_ctx *ctx, int level) {
    int shift = ctx->page_shift + (level + 1) * ctx->idx_bits;
    return 1ULL << shift;
}

// 在层级 level 上，将 [start_pa, end_pa) 设为权限 perm
int mpt_set_range(struct mpt_ctx *ctx, struct mpt_node *node,
                  uint64_t start_pa, uint64_t end_pa, uint32_t perm) {
    uint64_t span = level_span(ctx, node->level);
    uint64_t cur = align_down(start_pa, span);

    while (cur < end_pa) {
        uint64_t next = cur + span;
        uint64_t seg_start = max(start_pa, cur);
        uint64_t seg_end   = min(end_pa, next);
        uint64_t idx = pa_index(ctx, cur, node->level);
        struct mpte *entry = &node->entries[idx];

        // Case 1: 整块被当前请求完全覆盖，且对齐到 span 边界
        if (seg_start == cur && seg_end == next) {
            // 若原表项指向下级表，先释放其子表资源
            if (!mpte_is_leaf(entry) && mpte_has_child(entry)) {
                mpt_free_subtree(ctx, entry, node->level - 1);
            }
            // 写入叶子表项（若 level > 0 且支持提前终止/块权限，可设 Leaf 标记）
            *entry = make_leaf_mpte(ctx, node->level, cur, perm);
        }
        // Case 2: 部分覆盖，需要下钻到下一级
        else {
            if (node->level == 0) {
                return -ERR_UNALIGNED_SUBPAGE; // 已到底层，无法再细分
            }
            // 若当前条目是叶子/聚合块，必须先展开为下一级表并继承原权限
            if (mpte_is_leaf(entry)) {
                uint32_t old_perm = mpte_get_perm(entry);
                struct mpt_node *child = mpt_alloc_node(ctx, node->level - 1);
                if (!child) return -ERR_NO_MEM;
                mpt_fill_all(child, old_perm);
                *entry = make_nonleaf_mpte(child->base_pa);
            }
            struct mpt_node *child = mpt_get_child_node(ctx, entry, node->level - 1);
            int rc = mpt_set_range(ctx, child, seg_start, seg_end, perm);
            if (rc != 0) return rc;

            // 可选优化：若 child 内所有表项权限完全一致，可尝试合并回当前层叶子
            if (mpt_children_uniform(child, &old_perm)) {
                mpt_free_subtree(ctx, entry, node->level - 1);
                *entry = make_leaf_mpte(ctx, node->level, cur, old_perm);
            }
        }
        cur = next;
    }
    return 0;
}

```

---

### 三、MPT 表查询（软件模拟 Walk / 调试校验）

在验证模型或软件查表时，按层级自顶向下走即可；遇到**叶子 MPTE**立即返回权限，遇到**无效条目**则返回拒绝（对应硬件侧的 Access Fault）：

```c
bool mpt_walk_lookup(struct mpt_ctx *ctx, uint64_t pa, uint32_t *out_perm) {
    struct mpt_node *node = ctx->root;

    for (int lvl = ctx->levels - 1; lvl >= 0; lvl--) {
        uint64_t idx = pa_index(ctx, pa, lvl);
        struct mpte entry = node->entries[idx];

        if (!mpte_is_valid(&entry)) {
            return false; // 无效表项 -> 触发 Access Fault
        }
        if (mpte_is_leaf(&entry)) {
            *out_perm = mpte_extract_perm(&entry, pa, lvl);
            return true;  // 命中叶子，提前结束遍历
        }
        if (lvl == 0) {
            return false; // 最底层仍非叶子 -> 配置非法
        }
        node = mpt_get_child_node(ctx, &entry, lvl - 1);
    }
    return false;
}

```

---

### 四、生命周期管理与同步要点

管理 MPT 表除了改表项，还必须注意**物理页分配对齐**与**缓存一致性**：

```c
void mpt_apply_update(struct mpt_ctx *ctx, uint64_t start_pa,
                      uint64_t end_pa, uint32_t perm) {
    spin_lock(&mpt_lock);

    // 1. 更新内存中的 MPT Radix Tree
    mpt_set_range(ctx, ctx->root, start_pa, end_pa, perm);

    // 2. 确保新写入的 MPTE 已对硬件 MPT walker 可见（如 cache clean / 内存屏障）
    memory_barrier_rw();

    // 3. 使能/刷新硬件 MPT 权限缓存（视具体规范与实现提供的维护指令而定）
    mpt_invalidate_range(start_pa, end_pa);

    spin_unlock(&mpt_lock);
}

```

* **页对齐与零初始化**：每一级 MPT 表通常占一个或多个对齐的物理页，分配后必须清零，防止残留数据被误读为有效指针或权限。
* **合并与分裂的代价平衡**：频繁把大块区间切成零散小块会增加下级表分配；若频繁合并/拆分，则要注意并发读写时的锁顺序与缓存失效开销。
  

