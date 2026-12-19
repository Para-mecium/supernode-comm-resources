正文可直接阅读。要保存为 `.md`，请复制文末「全文 Markdown 源码」下的整个代码块。源码用 `~~~` 标记内部代码块和 Mermaid 图，兼容 GitHub Markdown。

# 从主机 RDMA 到 GPU 自主发起通信：追踪一次跨节点 RC WRITE

**研究范围**　Linux · NVIDIA 独立 GPU · PCIe · ConnectX / mlx5 · 双机 InfiniBand RC · 2026-12-17

A 的 GPU 刚算出第 17 个数据块，共 128 B。按这轮计算的路由，它应写进 B 的槽 3，供 B 的 GPU 继续计算。我们先从结果倒推一次通信必须回答的三个问题。

1. A 的网卡能否直接读这 128 字节，B 的网卡能否直接把它写进显存？

2. 数据就绪的那个时刻，谁知道目的地，谁有权把这个决定变成网卡能执行的请求？

3. B 的 GPU 看到什么证据后可以读槽 3？A 又要等到什么时候，才能用下一块数据覆盖同一个槽？

**读这条路径，先分清数据和指令。** 把 128 B 从 A 搬到 B 的是两端网卡。让网卡开始搬运，通常要有人写好工作队列元素（WQE），还要有人通知网卡执行。第 6.2 节先把触发动作交给 GPU，第 7.3 节再看 GPU 怎样连 WQE 也自己写。谁能读写显存、谁能提交指令、谁知道数据已经可用，需要分别判断。

### 读法

- 想跟着数据走，先读第 1～4 节的主存基准，再读第 5 节的显存路径。第 4.4 节先让主机接收通知并归还槽位，第 9 节再看 GPU 如何完成同样的交接。

- 想跟着控制权走，从第 1.2 节的分工表出发，比较第 6～8 节。每遇到一个 `put` 或 `submit`，都问它写的是软件请求、硬件 WQE，还是网卡的门铃寄存器。

- 想判断优化是否值得，先读第 10 节的对照表，再看第 11～12 节。同一套 H200 平台上，单请求等待和大量并行请求得出不同结论。

- 源码链接是可选的验证入口。第 13 节给出最短阅读路线，第 14 节列出迁移到 UB 时要重新取证的问题。

**证据约定**　协议和 API 决定调用者能依赖的行为。固定版本代码解释某条具体路径。实验数字是公开测量，本文未做本机硬件实测。第 11 节给出可验证的预测，第 12 节说明哪些预测已有实验支持。示例地址、页表项和时间算例均为教学设定。以下不推测 ConnectX 未公开的缓存层数、查表时钟周期或每条消息实际发出的 PCIe 包数。

## 1　把载荷位置和提交者分开考察

先把第 17 块交给两端 CPU 生产和消费，让网卡读写主存。借助这个简化场景，可以先弄清一次 WRITE 本身怎样执行。恢复 GPU 任务时，生产者、消费者和同步方法都会变。要单独看显存直达的作用，就在同一个 GPU 任务内比较有无主机暂存区时的执行过程。

| 读到哪里 | 保持什么 | 在这里改变或检验什么 |
| - | - | - |
| 第 2～4 节 | CPU 写 WQE 并敲门铃，网卡读写主存 | 顺次追踪建资源、投递、跨网和完成。第 3.3 节另看两项优化，第 4.4 节另加目标通知 |
| 第 5 节 | 两端 GPU 计算，CPU 提交 | 分别让源网卡直读显存、目标网卡直写显存，再组合两端 |
| 第 6～8 节 | 两端网卡都能直达显存，仍写同一块数据 | 比较目的地何时确定，谁写 WQE、谁触发、谁回收。不同实现也可能改变队列位置 |
| 第 9 节 | B 要读到第 17 块，读完前不能覆盖槽 3 | 分别给 CPU 提交和 GPU 提交配上通知与回执，比较两套完整协议 |
| 第 10～13 节 | 沿用前面的路径和消费条件 | 按同一口径数操作、选计时终点，再看实验能否支持相应预测 |

两个表面相近的实现如果同时换了提交者和队列位置，测得的时间差就包含两项影响。下文遇到这种情况，会指明哪些开销仍需另做对照。

### 1.1　两端载荷的位置

本文用 H 表示主存、D 表示显存、R 表示跨节点。HCA 是执行 RDMA 的网卡，也称 NIC。下表按 A 的 HCA 从哪里读、B 的 HCA 向哪里写来命名，四种组合都可以由 CPU 提交。先取可靠连接（RC）上的一次非内联 WRITE，源和目的各是一段连续的虚拟地址区间，A 指定要读取的源字节以及在 B 的放置位置。

| 模式 | A 的 HCA 从哪里取有效载荷 | B 的 HCA 向哪里放有效载荷 | 相对 H2RH 新增的主要问题 |
| - | - | - | - |
| H2RH | A 主存 | B 主存 | 建立基准，包括目标如何获知完成 |
| H2RD | A 主存 | B 显存 | B 的显存注册、P2P 写、GPU 消费前的可见性 |
| D2RH | A 显存 | B 主存 | A 的生产完成、显存注册、P2P 读及返回流量 |
| D2RD | A 显存 | B 显存 | 两侧独立满足前述条件 |

应用看见的端点和网卡接触的内存可能不同。若 A 先把数据从显存拷到主存（D2H），网卡跨机写入 B 的主存，B 再从主存拷回显存（H2D），应用仍在两块 GPU 之间传数据，表中对应的网络路径却是 H2RH。下文把这种做法称为双端暂存（staging）。

因此，「GPU 自主发起的 D2RD」在载荷位置表里仍属于最后一行。要描述新增的能力，还需要下一张表。

### 1.2　控制权可以拆成四个动作

沿着 A 端的一次请求，可以看到四个动作。**决定发送**包括确定本次的目标、地址、长度和时机。**构造 WQE**把这些参数编码成网卡可执行的指令。**触发网卡**让它知道哪些指令已可执行，在本文的普通门铃路径上就是写最后一次门铃。**观察完成**决定谁回收本端发送资源。下文用「提交」指中间两项。CPU 同时构造 WQE 并触发网卡时称为 CPU 提交，即使目的地是 GPU 决定的。

这里的 provider 是应用进程中的用户态设备库。它在 CPU 上运行，和负责建立设备资源的 Linux 内核驱动分工不同。表中先读每一行的分工，技术名称在第 6～8 节结合实例解释。

| 路径 | 谁决定此刻发送 | 谁生成网卡 WQE | 谁敲门铃 | 谁观察发送完成 |
| - | - | - | - | - |
| CPU verbs，载荷可为 H 或 D | CPU，可能等 GPU 事件 | CPU 上的 provider | CPU | CPU |
| NVSHMEM IBRC 传统代理 | GPU 写软件请求 | CPU 上的 provider | CPU | CPU 再向 GPU 返回进度 |
| GDA 的预制请求 | CPU 预定内容，GPU 到达触发点 | CPU | GPU 侧触发机制 | 取决于预制的等待和回收路径 |
| IBGDA 的 CPU 辅助路径 | GPU | GPU | CPU | GPU |
| 原生 IBGDA，GPU handler | GPU | GPU | GPU | GPU |
| GPUNetIO Verbs GDAKI | GPU | GPU | GPU 或 CPU 辅助 | 通常 GPU |

这张表能解释一个常见现象。代码里在 CUDA kernel 中调用了 `put`，抓到的网络消息也是 RDMA WRITE，CPU 上却仍有一个忙轮询线程。GPU 可以只负责产生意图，也可以把几乎所有工作做完，仅留下最后一次内存映射 I/O（MMIO）写给 CPU。要定位线程的责任，检查它在读完整请求还是只读生产者索引。

### 1.3　用 128 B 追地址，用 10 KiB 区分页和包

**小例子**　在主存基准中，A 从已注册的源内存区域（MR）的 `0x400FC0` 起取 128 B，写到 B 目标 MR 的 `0x801080`，这里约定它是槽 3 的起点。两端按 4 KiB 的页翻译，下列地址只用于主存算例。A 的 MR 起点 `0x400000`，B 的 MR 起点 `0x800000`，各长 64 KiB。这次读取的起点距 4 KiB 边界只剩 64 B，B 这次写不跨页。设路径 MTU 为 4096 B。先让 WQE 只描述源数据的位置，网卡从发送队列取 WQE，再另读源数据。暂时不用内联载荷（inline）或整条 WQE 推送（BlueFlame），并为每条请求显式要求成功完成记录。第 3.3 节再分别打开这两个选项。

**大例子**　这是另一次独立测试，预留足够大的可写范围。只把长度改成 10 KiB，保持两端起点、MTU 和单个源描述不变。第 2.3 节算要覆盖几页，第 3.1 节算需要多大的 WQE，第 4.1 节把页数、WQE 数、网络包数和成功完成数并排核对。

## 2　H2RH 的准备工作，先建立三套寻址关系

现在只做准备工作，尚未提交第 17 块。按用途区分三套寻址关系。**门铃**决定 CPU 往哪里写通知，**队列**决定 HCA 从哪里取指令、往哪里写完成记录，**载荷**决定 A 的 HCA 从哪里读、B 的 HCA 往哪里写。第 2.1 节解释门铃和队列，第 2.2～2.3 节解释载荷。

### 2.1　队列、数据、门铃由谁看见

A 的用户进程打开设备，拿到 context，分配保护域 PD，创建完成队列 CQ 和可靠连接队列对 QP。QP 包含发送队列 SQ 和接收队列 RQ，可以让多个队列共享 CQ。普通单边 WRITE 的目标地址随请求送达，不从 B 的 RQ 领一个目的缓冲区。

建立 RC 连接时，两端通过连接管理器或另一路控制消息协调寻址和连接参数，例如 QP 编号、起始包序号 PSN、路径和 MTU。软件使 QP 经过 RESET、INIT、RTR、RTS 等状态。A 的发送上下文已经知道对端 QP。B 还要注册一段可写内存区域（MR），把起始地址、远端访问键 rkey、可用长度及槽位规则交给 A。A 也注册自己的源 MR，取得本地访问键 lkey。**连上哪个 QP** 与 **允许写哪段内存** 是两件独立的事。

| 资源 | 用户态怎样访问 | HCA 怎样访问 | 谁预先建立关联 |
| - | - | - | - |
| SQ 环、CQ 环 | provider 持有普通指针，分别写入、读取 | 队列上下文中的缓冲区寻址信息、大小和索引 | provider 分配，内核驱动登记并创建硬件队列 |
| Doorbell Record，简称 DBR | 普通内存中的进度字段 | 队列或 CQ 上下文知道它的 DMA 地址 | provider 分配，内核网卡驱动单独建立映射 |
| 用户访问区（UAR）中的门铃寄存器 | CPU 向映射到进程的设备地址写入 | 网卡接收 MMIO 写事务 | 内核授权，provider 映射设备页 |
| 源和目的 MR | 应用指针或通信库中的地址和句柄 | 由本机 key、访问地址、PD、权限及翻译信息解释 | 内存注册，随后交换目标描述 |
| `wr_id` 对应表 | provider 维护的本地软件状态 | HCA 无须直接读取，provider 用硬件返回的队列信息查表 | 发请求时保存，处理完成时查回 |

三类用途只涉及两个访问方向。**门铃**由 CPU 访问设备。**队列和载荷**都由设备访问内存，但网卡从不同的对象获得地址。下面的图先画 A 端。

```mermaid
flowchart TD
    P["A 进程的 CPU 指令"] -->|"普通 store"| Q["SQ 和 DBR 的主存页"]
    P -->|"映射设备页后的 MMIO store"| U["网卡 UAR"]
    U --> N["A HCA 执行引擎"]
    N -->|"队列上下文定位描述符"| Q
    N -->|"本地 key 和 MR 地址"| M["A 的源载荷页"]
    N -->|"完成队列上下文定位写入点"| C["CQ 环"]
    C -->|"provider 读取"| P
```

**还没取到 WQE，网卡怎样知道去哪里取它？** 读队列用的是建队时保存的寻址信息，无须先读出 WQE 里的 lkey。以 mlx5 用户 QP 为例，内核 mlx5_ib 驱动把队列缓冲区的页地址数组 PAS、页偏移、队列尺寸和 DBR 地址等放入创建命令。假设门铃已经通知 A 的 HCA 有新工作。用 A 的本地 QPN 选中 QP 后，设备能结合 SQ 的布局和当前消费位置，算出下一个描述符的队列内偏移，再按建队时提供的页信息定位相应的 DMA 地址。这里不要求队列的所有页物理连续。描述符里的 lkey 用于随后访问业务数据。CQ 又有自己的寻址上下文。

下面的队列代码取自 rdma-core v56.0 和 Linux v6.12。第 2.2 节另用 Linux v6.14 说明 MR 注册，两组代码分别解释建队和注册。可核验 [UAR 映射](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5.c#L2179-L2205)、[用户 QP 地址传递](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L2650-L2661)、Linux 的 [QP 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/qp.c#L990-L1048)、[CQ 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/cq.c#L753-L794) 和 [DBR 映射](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/doorbell.c#L48-L84)。用户态 verbs 的稳态提交通常不需要每条 WR 再陷入内核。

### 2.2　MR 注册究竟准备了什么

A 的进程已经能用 CPU 读出 `0x400FC0` 处的 128 B。现在应用只给网卡一条源描述 `{addr = 0x400FC0, length = 128, lkey = 0x123456AB}`，网卡凭什么知道该从哪两页取数？如果另一个进程也有同样的虚拟地址，它又怎么知道在访问谁的内存？

先固定普通主机内存、提前注册、非 inline、mlx5 直接页翻译模式。**注册要在热路径开始前，准备好一份带权限的地址解释规则，让指定 HCA 能独立找到这段内存。** 下面只展开第 2.1 节的载荷寻址。先保住底层页，再取得设备可用的地址，最后让网卡能用 key 和请求地址选中这些页。

| 问题 | 预先准备的状态 | 这一步单独做完还缺什么 |
| - | - | - |
| CPU 指针背后的页能否一直供设备使用 | 内核取得并固定这段进程内存背后的页 | HCA 可用于 DMA 的地址 |
| HCA 发起总线事务时该填什么地址 | Linux DMA 子系统为该设备取得 DMA 地址段，按平台需要建立 IOMMU 映射 | 这块 HCA 中，哪条 WR 有权使用这些地址 |
| HCA 怎样从请求找到这些地址并检查权限 | MKey 上下文与关联的翻译条目，包括 PD、范围、操作权限、页大小和页地址信息 | 业务数据何时就绪仍由应用同步 |

#### 2.2.1　同一个 mlx5 名字，谁在用户态，谁在内核态？

`mlx5` 可以出现在用户库和内核模块的名字里。判断某段代码做什么，先看它位于哪个仓库，再看调用发生在注册还是投递时。以常规用户态 verbs 为例，注册时的调用关系如下。

```mermaid
sequenceDiagram
    participant P as 应用与用户态 provider
    participant R as 内核 RDMA 子系统
    participant K as 内核 mlx5_ib 与 mlx5_core
    participant D as 内存管理与 DMA 子系统
    participant H as HCA
    P->>R: 注册用户区间，传入 PD、地址、长度、访问权限
    R->>K: 调用设备的 reg_user_mr
    K->>D: 经 ib_umem_get 固定用户页并做 DMA 映射
    D-->>K: 返回含设备 DMA 地址段的内存描述
    K->>H: 创建或更新 MKey 上下文与翻译信息
    H-->>K: 确认配置，必要时返回新对象索引
    K-->>R: 返回内核 MR 及可用的 key
    R-->>P: 返回注册结果，用户态得到 ibv_mr
```

如果只想读懂函数的分工，沿下面四处走就够了。

1. [rdma-core 的 mlx5_reg_mr](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L630-L650) 在应用进程内运行。它准备用户态 MR 对象，调用 `ibv_cmd_reg_mr`，把用户指针和 HCA 看到的起点等参数传入内核。第 3 节里写 SQ、敲门铃的也是这个用户态 provider。

2. [内核 uverbs 的分派](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/uverbs_cmd.c#L700-L741) 从 PD 找到对应的 RDMA 设备，再调 `pd->device->ops.reg_user_mr`。这里的 ops 指向内核回调，和第 3 节的用户态函数表分属两个层次。

3. [内核 mlx5_ib 的 mlx5_ib_reg_user_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1519-L1544) 在普通预注册分支调用 `ib_umem_get` 准备这些页，再调用 `create_real_mr` 配置设备的 MR。这里执行的是内核态注册逻辑。

4. [内核 mlx5_core 的创建命令](https://github.com/torvalds/linux/blob/v6.14/drivers/net/ethernet/mellanox/mlx5/core/mr.c#L39-L56) 展示了新建 MKey 时内核和网卡之间的分工。若复用缓存的对象，执行的是相应的更新路径。真正执行后续业务 WQE 的是 HCA 硬件。

#### 2.2.2　「针对这块 HCA 做 DMA 映射」究竟做了什么？

设应用使用普通 `ibv_reg_mr` 注册从 `0x400000` 开始的 64 KiB 主存区间。这里只看前两页。页大小设为 4 KiB，假设 IOMMU 启用地址翻译，内存直接用于 DMA，无中转。下表每一行用三种地址表示同一页。IOMMU 开启翻译是这组主存数值的假设，第 5 节会重新检查 GPU 对等访问的条件。

| MR 中的位置 | 进程 CPU VA 页首 | 主机物理页首 PA | 这块 HCA 可用的 DMA 页首 |
| - | - | - | - |
| 第 0 页 | `0x00400000` | `0x31200000` | `0x90000000` |
| 第 1 页 | `0x00401000` | `0x78A00000` | `0xB2000000` |

**第一步，固定页。** 内核沿当前进程的地址空间取得这些页并持有必要的引用。CPU 虚拟地址连续，物理页可以相距很远。固定页是为了让设备在约定的有效期内能持续访问这些物理页。它不会把两页拼成连续物理内存，也不会把 CPU 页表交给网卡。

**第二步，为指定设备取得 DMA 地址。** Linux 把页组织成散布/聚集表，交给 DMA 映射接口。这个调用同时有「哪些内存」和「哪个设备来访问」两个输入。内核根据该设备的 DMA 寻址能力、总线路由和所绑定的 IOMMU 翻译域，返回它可以使用的地址段。若需要 IOMMU 翻译，在本例中就要让该设备发出的 `0x90000000` 对应 PA `0x31200000`，`0xB2000000` 对应 PA `0x78A00000`。

为什么强调「这块」？换一块 HCA，设备可能处在另一个 IOMMU 域中。同一物理页可以获得另一组 DMA 地址，同一个 DMA 数值也可能指向不同物理页。两块设备也可能共享域而获得相同数值。结论是映射结果有设备适用范围，不能仅凭数值相同就跨设备复用。映射按设备及其翻译环境生效，并不要求每个 MR 都建一个独立的 IOMMU 域。

如果平台使用直接 DMA 或恒等映射，DMA 地址可能与 PA 数值相同，Linux 仍通过相应接口取得可用地址，并不一定新增 IOMMU 页表项。映射建立阶段准备的是地址关系，本例没有拷贝这 128 B 业务数据。

**看一眼实码。** [Linux v6.14 的 ib_umem_get](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem.c#L209-L244) 先调用 `pin_user_pages_fast`，再组织页列表，最后调用 `ib_dma_map_sgtable_attrs(device, …)`。这里的 `device` 就是「针对谁」。接口把 DMA 地址和长度记录到散布/聚集表里，映射后的段数不一定等于原始物理页数。[Linux DMA API 的 X、Y、Z 地址示例](https://docs.kernel.org/core-api/dma-api-howto.html)解释了这三类地址。

#### 2.2.3　既然有了 DMA 地址，为什么还需要 MPT 和 MTT？

现在只有内核掌握了两段 DMA 地址。WQE 中写的是 `0x400FC0`，并没有写 `0x90000FC0`。还缺一层从应用描述到设备 DMA 地址的解释，同时要防止一个 QP 随意越界读写别人的内存。

在 Mellanox 编程手册的模型中，**MPT（Memory Protection Table，内存保护表）管理 MKey 上下文。MTT（Memory Translation Table，内存翻译表）在直接页模式下提供所选区域的逐页翻译信息。** 可以把前者理解成选定一条带权限的映射规则，后者给出这条规则里的页地址。MKey Context 是 MPT 中被选中的对象状态，不需要再多画一张独立的上下文查找表。

| 设备可用的逻辑状态 | 本例 A 端的简化值 | HCA 用它回答的问题 |
| - | - | - |
| MPT 中索引 `0x123456` 处的上下文 | 有效，variant 为 `0xAB`，PD 为 7，允许本地读 | 当前 key 和使用它的 QP 能否发起此类访问 |
| 同一上下文中的区间 | MR 起点 `0x400000`，长度 `0x10000` | 请求是否越界，区间内偏移多少 |
| 同一上下文中的翻译参数 | 直接页模式，页大小 4096 B，关联本 MR 的一段翻译条目 | 按多大的粒度拆分偏移，到哪里取翻译信息 |
| 关联的 MTT 第 0 项和第 1 项 | 页首 DMA 地址分别是 `0x90000000`、`0xB2000000` | 对这两页分别发往哪个 DMA 地址 |

这是教学模型，省略了条目标志和设备内部布局。Linux [create_real_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1415-L1458) 展示了直接创建和复用后更新两条路径。更新时，[mlx5_ib 准备 MTT 条目](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/umr.c#L716-L740) 用的是 `rdma_block_iter_dma_address` 返回的地址并附加有效标志。这一行把上一步 Linux DMA 映射的输出，接到了本步 HCA 翻译信息的输入。

#### 2.2.4　MKey 怎么拆？为什么有了索引还要低 8 位？

以这里的 mlx5 32 位普通内存 key 为例。第 31～8 位共 24 位给出 index，第 7～0 位共 8 位是 variant，手册图中也称 key。为了避免重名，本文用「完整 key」指 32 位值，用「匹配值」指低 8 位。

```text
完整 key K = 0x123456AB
索引     i = K >> 8   = 0x123456
匹配值   v = K & 0xff = 0xAB
```

高 24 位让 HCA 找到候选上下文。低 8 位让它区分同一索引配不同匹配值的情况。假设此时上下文接受的值是 `0xAB`，而某条请求携带 `0x123456AC`。它仍然选中索引 `0x123456`，但低位不符，不能作为这条普通 MR 的有效 key 通过检查。即使匹配，仍要检查对象状态、PD、访问类型和地址范围。

这可以帮助识别某些旧引用。例如同一索引后来关联了不同匹配值时，旧 key 就无法匹配。低位只有 256 种取值，会重复。不能保证每次重新注册都会改变，不能把它当作永不回绕的 MR 版本号、密码、权限位或页号。

在 Linux v6.14 的一条新建路径中，`mlx5_ib` [取设备计数器的低 8 位并设置 mkey_7_0](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L90-L108)，硬件提供对象索引，`mlx5_core` [把索引左移 8 位](https://github.com/torvalds/linux/blob/v6.14/include/linux/mlx5/driver.h#L1113-L1121)后与低位合并。应用使用注册返回的完整值，无须自己拼装。位域依据见 [Mellanox PRM 第 54～55 页，图 5、图 6](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=54) 和[第 60 页的上下文定义](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=60)。其他厂商的 verbs 实现可以有不同编码。

还要分清两个容易混淆的「同一个」。[mlx5_ib 对普通 MR 的赋值](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1088-L1097)可以让**同一块 MR** 的 lkey 和 rkey 数值相同。**一次跨机 WRITE** 用的却是 A 源 MR 的 lkey 和 B 目标 MR 的 rkey，两者分别在各自 HCA 解释。A 的 lkey 不过网。B 的 rkey 由 B 交给 A，再由 A 放进请求发回 B。

回到第 2.2 节开头的同址问题。两个进程可以都把 `0x400FC0` 放进源描述。假定各自独立注册、使用不同 PD，HCA 通过各自的 lkey 选到不同 MR 上下文，再用各自 QP 的 PD 等条件检查访问。即使 VA 数值相同，两个上下文也可以把它翻译到不同的页。若两者有意共享底层页，则可能抵达同一处。HCA 无须从这个 VA 反推出进程号。

#### 2.2.5　注册结束后，第一笔访问如何走到同一个物理字节？

```mermaid
flowchart TD
    C["CPU 指令访问 VA 0x400FC0"] --> T["当前进程页表"]
    T --> P["主机物理字节 0x31200FC0"]
    W["WQE 提供 lkey、地址和长度"] --> M["HCA 从 MPT 选中上下文并做保护检查"]
    M --> E["偏移 0xFC0 选中 MTT 第 0 项"]
    E --> A["HCA 发出 DMA 读，地址 0x90000FC0"]
    A --> I["本例 IOMMU 按设备所属域翻译"]
    I --> P
```

图中两条路最终指向同一个字节。CPU 路径靠进程页表。HCA 路径先在网卡内解释 key 和 MR 地址，再让平台解释 DMA 地址。对于第一字节，本例满足

```text
CPU 页表(0x400FC0)                             = 0x31200FC0
HCA 翻译(0x123456AB, 0x400FC0)                = 0x90000FC0
IOMMU 在该设备所属域中的翻译(0x90000FC0)        = 0x31200FC0
```

这种相等是两条访问路径引用同一底层内存的结果。若通过 `ibv_reg_mr_iova` 把同一块内存的 HCA 起点改成 `0x600000`，第一次取数的 WQE 地址就要改为 `0x600FC0`，CPU 仍用 `0x400FC0`。这能验证网卡按 MR 规则解释地址。下文的主存算例恢复默认注册方式。见 [verbs 对 hca_va 的约定](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)。

**MPT 和 MTT 是否每次都要依次从主存读一遍？** 这两张表分别提供保护上下文和页翻译信息。上图给出逻辑依赖，不能从图中数出 PCIe 访问次数。设备可能已有上下文或翻译条目的缓存副本，一次取回也可能覆盖多个条目。即使跨页需要两个翻译结果，也不能推出有两次独立的主存读。若启用了 IOMMU，它还有自己的地址翻译及缓存。最终读取业务载荷又是另一类访问。[NSDI 2023 的 RNIC 微架构研究](https://users.cs.duke.edu/~alvy/papers/NSDI23-Husky.pdf#page=5)报告了 ConnectX 的 MTT 缓存失效观测。具体型号对这条请求产生了多少读事务，不能由公开结构体单独确定。

**收束到这次 WRITE。** A 源 MR 普通本地读默认允许。B 目标 MR 要允许远端写，通常设置 `IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE`，响应 QP 也须允许该操作。两机的 PD 独立。只有注册信息和所需映射仍有效、数据已按同步协议就绪时，HCA 才能正确取数。下面把 128 B 跨页的剩余部分算完。

### 2.3　手算一次跨页翻译

令 V 是 HCA 看到的 MR 起点，L 是长度，x 是请求地址，n 是字节数。本例两端 MR 起点页对齐，实际读写起点有页内偏移，翻译粒度 P 为 4096。先验证 x ≥ V、n ≤ L、x − V ≤ L − n，这样写还能避免直接计算 x + n 溢出。令 d = x − V。第 i 个字节的逻辑映射为

```text
j      = floor((d + i) / P)
offset = (d + i) mod P
DMA(i) = page_dma[j] + offset
```

这是解释地址的数学模型。硬件可合并连续段、流水翻译和预取，无须逐字节迭代。若 MR 起点不对齐，页号和页内偏移还要计入初始页偏移。

| 所在端 | MR 内偏移 | 假设的页首 DMA 地址 | 本次访问 |
| - | - | - | - |
| A 第 0 页 | `0xFC0…0xFFF` | `0x90000000` | 从 `0x90000FC0` 读前 64 B |
| A 第 1 页 | `0x1000…0x103F` | `0xB2000000` | 从 `0xB2000000` 读后 64 B |
| B 第 1 页 | `0x1080…0x10FF` | `0xD0000000` | 从 `0xD0000080` 写 128 B |

两个源 DMA 区间不连续，B 仍然只看到一段连续的 128 B。A 不知道 B 页首是 `0xD0000000`。B 不知道 A 从两页取数。双方只在网络上约定有序的字节序列和目标描述。

**同一起点改读 10 KiB。** A 从页内偏移 4032 开始，四页依次取 64、4096、4096、1984 B。B 从页内偏移 128 开始，三页依次放 3968、4096、2176 B。两端各自合计都是 10240 B。这里数的是触及的翻译页，连续的 DMA 地址可能合并访问，页数不能直接用来数总线事务。

从这次手算也能看清 IOVA 一词的两种用法。`ibv_reg_mr_iova` 指定的起点 V 属于 **MR 地址**，在上式中用来求出 d。IOMMU 文献说的 IOVA 则可能指上式输出的**设备 DMA 地址**。下文用这两个全称区分翻译的输入与输出。

至此，第 2 节开头的三类地址都有了出处。CPU 从 UAR 映射找到门铃，HCA 从各自的队列上下文找到 SQ 和 CQ，两端 HCA 再各自用本机的 MR 规则定位载荷。

## 3　H2RH 的热路径，从一段 C 代码到网卡拿到数据

现在让 A 的 CPU 提交第 17 块。恢复第 1.3 节的 128 B、单个源描述、普通门铃、非内联和成功完成报告。先跟着 CPU 写队列、发通知，再跟着 A 的 HCA 读队列、取载荷。第 3.3 节会暂时改变描述符和载荷的传递方式，比较完再回到这条路径。

### 3.1　WR 怎样变成 WQE

假设 A 的 CPU 已经填完源缓冲区。如果另一个 CPU 线程生产数据，应先用锁、原子发布与获取等应用同步把所有权交给提交线程。provider 内存屏障不能修复两个应用线程之间原本存在的数据竞争。

```c
// 教学片段，假设 QP 已 RTS，两端已交换授权描述，地址采用默认 MR 基址语义
struct ibv_sge s = {
    .addr = 0x400fc0, .length = 128, .lkey = src_mr->lkey
};
struct ibv_send_wr w = {
    .wr_id = 17, .sg_list = &s, .num_sge = 1,
    .opcode = IBV_WR_RDMA_WRITE, .send_flags = IBV_SEND_SIGNALED
};
w.wr.rdma.remote_addr = 0x801080;
w.wr.rdma.rkey = peer_rkey;
struct ibv_send_wr *bad = NULL;
int rc = ibv_post_send(qp, &w, &bad);
```

WR 是软件提出的工作请求。代码中 `src_mr->lkey` 取第 2.2 节的 `0x123456AB`，`peer_rkey` 来自 B，不在本地按地址计算。`sg_list` 指向一组散布/聚集元素 SGE，描述从哪里依次取字节。`ibv_post_send` 经 context 的函数表进入具体 provider。此时 CPU 执行的代码从「描述要做什么」转入「按这块网卡认识的二进制布局写队列」。通常直接在 SQ 的空位置构造 WQE，不要求先在别处构造完整 WQE 再拷入 SQ。

本例采用 rdma-core v56.0 的普通 mlx5 RC 路径。provider 取得必要的队列锁，检查队列空间、操作和 SGE 限制，保存软件关联，按设备字节序写入三段。它没有替远端确认 rkey 仍然有效。

| WQE 相对偏移 | 段 | 128 B 例子中的内容 |
| - | - | - |
| 0～15 | CTRL | 本地 QPN、WQE 索引、WRITE opcode、完成控制、DS = 3 |
| 16～31 | RADDR | `0x801080`、B 的 rkey、保留位 |
| 32～47 | DATA | 128、A 的 lkey、`0x400FC0` |
| 48～63 | 该基本块剩余空间 | 不属于这三个有效段，也不存放本次 128 B 载荷 |

DS 按 16 B 计数。这里 48 B 有效描述占一个 64 B WQEBB，后者是发送队列分配和推进的基本块。`wr_id = 17` 存到本端 provider 的关联表，这里借用数据块号方便本地记账，远端不会因此获知块号或槽号。控制段 QPN 帮本地网卡识别队列，线上 BTH 里的目的 QPN 来自连接状态。把长度改成 10 KiB、仍用一条 SGE 时，描述符仍可占这一个基本块。

[verbs 入口](https://github.com/linux-rdma/rdma-core/blob/v56.0/libibverbs/verbs.h#L3382-L3386) · [段布局](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5dv.h#L1255-L1323) · [RC 操作分支](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L896) · [数据段、wrid 与索引推进](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1177)

### 3.2　已经写进 SQ，为什么还要发布

把 SQ 看作一段会回绕的数组。生产者有权写某个槽，只说明它预留了空间。设备得知此槽可以执行之前，还需要保证描述符和先前准备好的数据已经能按要求被设备观察到。

**若两个 CPU 线程同时向一个 QP 发送呢？** 设甲刚填完远端地址，源地址还没写，乙已准备好下一条请求。若乙能直接把整段队列交给网卡，网卡就可能读到甲的半条指令。rdma-core v56.0 的普通 mlx5 共享 SQ 路径把这段工作串行化。甲[先拿 SQ 锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L833)，填好本批 WQE，调用下方的 `post_send_db`，[返回后才解锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1147-L1156)。乙得等甲交完这批工作才能进来。下文的共享门铃锁另有用途，它保护的是多个写入者可能共用的 MMIO 区域。

共享一个有界环，生产者需要拿到互不重叠且可复用的位置，写完内容，再让消费者看到完整的工作。消费者用完后，生产者才能在下一圈覆写。这条 CPU 路径把多位生产者的填入和通知串行化。第 6.3 节会让多个生产者并行填写，由消费者检查就绪标记。第 7.4 节则让生产者自己确认哪些工作已经连续填好。

以 [post_send_db](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L754-L801) 为例，按事件重写成伪代码如下。

```text
完成本批 WQE 与软件记账
udma_to_device_barrier()
写发送 DBR，内容是下一个 WQEBB 位置的低 16 位，转成大端 32 位
进入 MMIO 写合并区间，必要时获取共享门铃锁
若满足 BlueFlame 条件，向 UAR 推送对齐后的 WQE
否则向 UAR 写 8 字节，取自控制段开头
排出本 CPU 的 MMIO 写合并缓冲，再结束受保护区间
```

- **DBR 是内存记录。** 它保存进度，网卡可按实现用于恢复、核对等。它和每条 WQE 的有效载荷相互独立。发送 DBR 低位会回绕，完整软件状态还有其他计数。

- **门铃是设备事务。** 写 UAR 把「有一批新工作」送给 HCA。一次门铃可以通知网卡处理多条 WQE。若靠设备不断扫描所有主存队列，空闲队列也会消耗访存和调度资源。

- **屏障回答谁先被谁看见。** 如果设备先看到门铃，再看到旧的 WQE，可能用上一轮的地址取数。若多个 CPU 共用写合并映射，只在普通内存上解锁，前一个核的 MMIO 写仍可能滞留。provider 依架构处理这些顺序。AArch64 上尤其不能从 C 语句的书写次序直接推断设备观察次序。

- **提交返回与完成分开。** 单条调用成功只说明提交被接受。链表批量提交可能部分成功，失败时要从第一个失败的 WR（代码中的 `bad`）判断未提交部分。已提交的普通非内联源区仍由请求使用，不能立即覆盖。WR 和 SGE 这两个临时描述对象通常可在调用返回后复用。

### 3.3　两种独立的优化，有四种组合

仍由 CPU 提交同样的 128 B，B 的目标地址不变。inline 把载荷拷进 WQE，BlueFlame 改变 WQE 怎么到网卡。下表按能成功采用相应路径的情况讨论，实际组合受 QP 能力、长度、门铃映射和 provider 策略约束。

| 组合 | 网卡如何拿 WQE | 是否另读原始源区 | 移到提交者身上的工作 |
| - | - | - | - |
| 普通门铃、非 inline | 从队列取 | 是 | 填地址和 key |
| 普通门铃、inline | 从队列取，内含数据 | 否 | 复制数据到更长的 WQE |
| BlueFlame、非 inline | 经 MMIO 收到推送的描述符 | 是 | 把描述符推入设备 |
| BlueFlame、inline | 经 MMIO 同时得到描述符和数据 | 否 | 复制载荷并推送更长的描述符 |

inline 时，[verbs 契约](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)允许提交返回后复用原始源区，不检查该源 SGE 的 lkey。B 的 rkey 鉴权仍在。因此即使消息长度同为 128 B，两个测试也可能分别在测 CPU 拷贝和网卡取数。第 12.1 节会用一组跨过 inline 阈值的测量检验这个区别。

现在恢复第 1.3 节的基准组合，普通门铃、非内联。这样下面两次寻址都会发生。BlueFlame 可省去第一次对描述符的读取，inline 可省去第二次对原始源区的读取。

### 3.4　HCA 取请求和取载荷是两次不同的寻址

常规门铃到达后，HCA 识别本地队列，利用上下文定位待执行 WQE。如果尚未预取，典型实现需发 PCIe Memory Read 请求，从主机获得携带数据的 Completion。解析 CTRL、RADDR、DATA 后才能知道这条指令指定哪个源 MR。此时才用第 2 节的本地保护与翻译逻辑，分别从 `0x90000FC0` 和 `0xB2000000` 开始取 64 B。两段按原顺序拼成同一条 WRITE 的 128 B 载荷。

PCIe 的读是非 posted 事务，发出请求后还要等带数据的返回，且可能拆成多个 Completion。独立读可以多笔在途。目标端网卡发往内存的普通 PCIe Memory Write 则是 posted 写，载荷随请求走，不会为每笔写返回同样的事务层数据完成包。二者对往返时间的敏感度不同。后面看到「显存读慢于显存写」时，先想这件事。

要避免同名词混用。**PCIe Completion** 回应一次总线读，**RC ACK** 回应可靠传输进度，**CQE** 是设备写给本地队列消费者的完成记录。三者发生在不同层。

## 4　跨网以后，什么时候可以说完成

第 3.4 节已追到 A 的网卡取齐 128 B。保持两端主存和普通 WRITE，先用 10 KiB 对照分包，再沿两端分开追踪。A 关心何时能复用源区，B 关心何时可以读目标槽。只有到第 4.4 节讨论通知时，才引入带立即数的 WRITE。

### 4.1　实际跨网的是什么

以 InfiniBand RC 为例，A 已选定一个 RC QP。HCA 按路径 MTU 组织报文，基础传输头 BTH 携带操作分段类型、目的 QP、PSN 等。RDMA 扩展头 RETH 描述远端地址、rkey 和整条 WRITE 的长度。B 按连接状态检查包序、请求类型等，用该 QP 关联的保护域和 rkey 解释目标 MR。RoCEv2 的外层封装、拥塞管理和路由不同，这里只借用同类 RC 操作语义。

把第 1.3 节的两条请求放在一起。下表按成功、无重传、一个源 SGE、每条 WR 要求一次完成报告（signaled）计算。WC 是应用从完成队列轮询得到的工作完成结果。

| 长度 | A 读页数 / B 写页数 | WR / WQE | 按发送顺序的网络载荷 | RETH 所在包 | A 成功 WC 数 |
| - | - | - | - | - | - |
| 128 B | 2 / 1 | 1 / 1 | Only，128 B | Only | 1 |
| 10 KiB | 4 / 3 | 1 / 1 | First 4096 B、Middle 4096 B、Last 2048 B | First | 1 |

例如大消息首包的 4096 B 来自 A 第一页末尾的 64 B 和第二页开头的 4032 B，在 B 侧又会分到 3968 B 和 128 B 两段。**哪一页、哪一包、哪一条请求各有自己的边界。**

后续包按响应端为这条消息维护的进度继续写入。若第一包起始 PSN 是 p，三包依次为 p、p+1、p+2，忽略计数回绕。A 的 lkey、源虚拟地址、`wr_id`、本机 DMA 地址都无须传给 B。对 B 而言，128 B 可以来自主存两页、显存一页或内联数据，目标解释方式相同。

B 侧对非零 WRITE 检查 QP 能力、目标 key、PD、写权限和区间。可按包推进检查与放置。发生错误不要默认旧内容完整保留，WRITE 不提供整块事务回滚。零长度 RC WRITE 在所引规范中有特例，不能用它测试非零访问权限。见 [IBTA 卷一 §9.4.3、§9.7.4.1.5、C9-88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=257) 和 [Linux RXE 的包头表](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/sw/rxe/rxe_opcode.c)。RXE 可帮助阅读协议，不能用作 ConnectX 微码证据。

对 128 B 小例子，B 从 Only 包的 RETH 取得 `0x801080` 和本机 rkey。减去 B 的 MR 起点 `0x800000` 得到 `0x1080`，查第 1 页并加 `0x80`，得到第 2.3 节的目标 DMA 地址 `0xD0000080`。B 已知道往哪里写，B 的应用何时知道能读则是另一个问题。

### 4.2　可靠交付有两条后续路径

```mermaid
sequenceDiagram
    participant A as A 进程及其主存
    participant X as A HCA
    participant Y as B HCA
    participant B as B 内存与消费者
    A->>X: 发布 SQ 进度，敲门铃
    X->>A: 从主存读 WQE 和源字节
    X->>Y: RC WRITE，首包带目标描述
    Y->>Y: 校验并接受，维护传输进度
    par 可靠传输进度
        Y-->>X: 覆盖请求的 ACK
        X-->>A: 成功且要求报告时写发送 CQE
    and 目标内存路径
        Y->>B: DMA 放置，可与接包重叠
        Note over Y,B: 普通 WRITE 没有目标接收 CQE
    end
```

从 B 的 HCA 接受请求处分开看。确认沿网络返回 A，载荷则在 B 本地写向内存。两端应用观察到的事件没有固定先后。RC 可以合并确认。丢包、序号异常或超时可能导致重传，超过限制会报告错误。正常情况下请求方需获得覆盖该请求的有效确认才能成功完成，不能把「分了三包」推成「软件收到三个 ACK 或三条 CQE」。

**为什么不能把 ACK 画在最后一个内存写之后？** [IBTA 卷一 C9-60](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=284) 与[第 324 页](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=324)允许响应端在实际写入内存之前安排 ACK。此时可靠交付责任已进入响应节点的故障域。远端内存全局可观察、GPU 正在运行的 kernel 已能读取、应用已经处理、掉电持久化，都需要各自的保证。[IBTA/SNIA 说明第 8～10 页](https://www.snia.org/sites/default/files/2025-05/SNIA-SDC21-Douglas-InfiniBand-RoCE%2520RDMA%2520Specification%2520Update.pdf#page=9)也区分了确认与内存放置。

### 4.3　CQE 如何变回程序里的完成

在要求成功报告的这条请求上，A HCA 通过 CQ 上下文找到下一个可写位置并写入 CQE。CPU 调 `ibv_poll_cq`，provider 检查环上该位置的 owner 和轮次，在设备读屏障之后读其余字段，经队列标识和 WQE 计数查回软件表中的 `wr_id = 17`，更新 SQ 可回收位置、CQ 消费索引和相应 DBR。应用最终读到的是 `ibv_wc`，要检查状态。负的 poll 返回值、暂时无完成和 WC 报错是不同分支。

[mlx5 检查有效性和读屏障](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L538-L560) · [查回 wrid 并推进队尾](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) · [CQ 消费位置](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L1018-L1030)

另看批量回收。若每 16 条同一 SQ 上的有序 WRITE 才有一条 signaled，成功路径可用后面的完成回收此前覆盖的请求。仍须控制队列深度、及时制造回收点并处理错误。未请求成功报告也可能产生错误完成。CQ 通知事件只提示去 poll，不等于一条事件对应一条成功 WR。下面回到每条请求都要求成功报告的设定。

### 4.4　最终要交还两份不同的所有权

把 A 的源区与 B 的目标槽当作两份独立资源。下文把 B 发给 A 的「这个槽可以再写一次」称为一个 credit。首次使用前由 B 授予，后续每次都由 B 在消费完后归还。

| 观察到的事实 | 可以做什么 | 还缺什么 |
| - | - | - |
| A 的普通非内联 post 返回成功 | 回收临时 WR 描述对象 | 源数据仍须保留 |
| A 的 signaled WRITE 成功 WC | 复用对应源数据及已完成的发送资源 | B 的消费许可与消费进度 |
| B 获得与数据有序的通知，并已满足该消费者的可见性要求 | 读取本代目标槽 | B 还可能正在用这份数据 |
| B 读完并归还本代 credit，A 收到 | A 可写下一代目标槽 | 仍须确认新一代源数据已准备好 |

普通 WRITE 不消耗 B 的接收 WR，也不会自动给 B 一条接收 CQE。需要远端通知时，可选择 WRITE WITH IMMEDIATE。其数据仍写往 RETH 指定的目标地址，成功时额外消耗一个 B 的接收 WR，在接收完成中报告 32 位立即数。若没有接收资源，可能遇到 RNR。提前补 RQ 解决通知资源短缺，无法保证业务缓冲区已经读完。详见 [C10-86～88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=511)。第 9 节把这条补充分支连到目标 GPU。

先让 B 的 CPU 消费第 17 块，试走一次带立即数的分支。B 预投接收 WR，A 用带立即数的 WRITE 指明槽号和代次。在主机 DMA 一致、通知与数据按约定排序的前提下，B 的轮询线程核验成功接收 WC 后读取对应主存，处理完再归还槽位。若由另一线程消费，还需线程间同步。沿用普通 WRITE 时，B 则要另外取得有序通知。第 9.2 节会把同一套槽号和代次交给 B 的 CPU 核验，再补上 GPU 读取所需的条件。

## 5　CPU 仍填 WQE、敲门铃，改让两端 GPU 生产和消费

现在恢复开篇的 GPU 任务。A 的 GPU 生产第 17 块，B 的 GPU 消费它。暂时撤去第 4.4 节带立即数的通知，恢复普通、非内联的 128 B RC WRITE。仍由 A 的 CPU 在主存 SQ 中写 WQE，通过 UAR 敲门铃，再读主存 CQ。先让两端 GPU 都借助主存暂存，再分别撤去一端的拷贝。这样才能看清每一端直达显存改变了什么。

### 5.1　有无 GPU 与网卡的直接访问，载荷分别怎么走

这里的 P2P 指同一台机器内 GPU 与网卡之间的对等访问。GPUDirect RDMA（GDR）让网卡能直接访问显存。若两端都不能这样做，最直接的兼容方案是在两机各放一个可复用、已注册的主机缓冲区，也称 staging buffer 或 bounce buffer。下图只画业务载荷。

```mermaid
flowchart TD
    A["A GPU 显存"] -->|"D2H 拷贝"| H["A 暂存主存"]
    H -->|"网卡 DMA 读"| X["A HCA"]
    A -->|"GDR 可直接从显存读"| X
    X -->|"跨节点 RC WRITE"| Y["B HCA"]
    Y -->|"DMA 写"| J["B 暂存主存"]
    J -->|"H2D 拷贝"| B["B GPU 显存"]
    Y -->|"GDR 可直接写显存"| B
```

从双端暂存（H2RH）出发，先看 A。只省去 A 的 D2H，A 的网卡就要直读显存，B 仍收在主存，得到 D2RH。回到双端暂存，改为只省去 B 的 H2D，得到 H2RD。两项都能省去，才得到直接 D2RD。这里的拷贝可以由 CPU 调度 GPU 拷贝引擎执行，无须 CPU 核心逐字节搬运。

未分块时，A 要等 D2H 写完才能让 HCA 读暂存区。B 要先获得目标数据就绪的证据，再发 H2D，最后让消费 kernel 排在 H2D 后。若用双缓冲分块，可以让第 i+1 块的 D2H、第 i 块的网络传输和第 i−1 块的 H2D 重叠。代价是每块另有进度、就绪和回收状态，且共享 PCIe 链路可能争用。

若要删掉 A 的 D2H，必须让 A 的 HCA 能直接读到 GPU 刚写完的源区。若还要删掉 B 的 H2D，必须让 B 的 HCA 能直接写入 GPU 将要读取的目标区。两端各自解决可达性，任一端成功都不能推出另一端也成功。

### 5.2　CUDA 指针已经是一个地址，为什么还要注册

先撤去 A 的暂存区。GPU 写源数据，网卡读源数据，两者必须找到同一批字节。图中还画了 CPU 可选的显存访问路径，第 5.5 节再解释它的用途。CUDA 统一虚拟寻址 UVA 有助于区分某个指针属于哪类分配。GPU 可解引用某个数值，不会自动让 CPU 能以普通 load 读同一显存，也不会为网卡创建 MR。

```mermaid
flowchart TD
    G["GPU 指令中的 CUDA VA"] --> A["GPU 地址翻译"]
    A --> H["GPU 显存中的同一组字节"]
    N["网卡中的 key 和 MR 地址"] --> M["MKey 权限和翻译"]
    M --> D["该网卡可用的 DMA 地址"]
    D -->|"经典 PCIe P2P"| B["GPU BAR1 窗口"]
    B --> H
    P["可选的 CPU 用户映射"] -->|"如 GDRCopy"| B
```

先沿第 2.2 节的顺序追一次读。HCA 根据 MR 得到设备 DMA 地址，平台把事务路由到 GPU 对外提供的 BAR1 地址窗口，GPU 再把窗口地址映射到显存。NVIDIA 内核 GPU 驱动管理窗口与显存之间的映射。先只追第 17 块的第 65 个字节。若首字节经窗口地址 `w₀` 落到显存位置 `v₀`，这 128 B 又恰好落在同一段线性映射内，那么访问 `w₀ + 64` 就能到达 `v₀ + 64`。注册时要把这段映射保留到相关 DMA 不再使用它为止。

下面把例子推广到多段映射。为区分显存、窗口和第 2.3 节的 MR 起点，分别用 `V_GPU`、`W` 和 `V` 表示显存字节位置的集合、BAR1 的地址范围和 MR 的数值起点。

**沿 HCA 实际访问的方向写映射。** 时刻 `t`，设 `W_t ⊆ W` 是已映射到所讨论显存的有效窗口地址。网卡的访问到达窗口后，GPU 侧按以下关系定位显存字节。

```math
f_t: W_t \longrightarrow V_{\mathrm{GPU}},\qquad S_t=f_t(W_t)\subseteq V_{\mathrm{GPU}}.
```

上例在这一小段上满足 `f_t(w₀ + δ) = v₀ + δ`。若该段没有别名，就能从显存位置反查对应窗口地址。对于整个窗口，反查只对已暴露的集合 `S_t` 有意义，且一个显存位置可能有多个窗口地址。

举一个小窗口的例子，假设 BAR1 为 256 MiB，显存为 24 GiB。一次只需把通信涉及的区域映射出来，无法把整块显存一一放进这个小窗口。换一批注册区间，`W_t` 和 `S_t` 可以变化，但不能在旧 DMA 仍在使用映射时随意改指向。实际 GPU 的窗口大小可以不同，部分空间还可能由驱动保留或由重叠注册共享。这里不假定全局一一对应。参见 [NVIDIA 对 BAR 大小与占用的说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#displaying-gpu-bar-space)。

HCA 向这些地址发出读写事务，GPU 的接口将其导向显存。**BAR1 不需要先存一份完整数据再搬到 HBM**。窗口可映射的资源有限，映射生命周期、对齐和驱动支持都重要。经典 PCIe BAR1 是本节的具体实例，新平台还可能提供其他硬件路径。

把这个例子和第 2.2.5 节的主存路径并排看。`f_t` 只描述右下格中事务到达 BAR1 之后的那一步。

| 内存 | 第一步，HCA 的翻译 | 第二步，系统解释 DMA 地址 |
| - | - | - |
| 普通主存 | 本 QP 的 PD、key、MR 地址、长度与访问类型 → DMA 段 | 按平台 IOMMU、互连和内存系统规则定位主存 |
| 本节的离散显存 | 同样的保护检查 → 注册时针对该 HCA 准备的 peer DMA 段 | PCIe 路由到 GPU 窗口，窗口再定位显存 |

表格比较主存和显存两种去向。再看本节开头那张图的显存分支，GPU 通过 CUDA 地址、HCA 通过已注册的 MR，各自找到同一批显存字节。网卡无须在每次 WRITE 时遍历 CUDA 的进程页表。接下来要解决的是注册时怎样取得表中的 peer DMA 段。

### 5.3　两条注册路线，得到同一类可执行描述

第 2.2 节注册主存时，Linux 能从进程地址找到它管理的页。换成显存，知道这 128 B 属于哪次分配、怎样维持映射的是 GPU 驱动。现在网卡驱动缺的是一份清单，逐段列出**这块 HCA 能用的 DMA 起始地址和长度**。下文的 scatter-gather（SG）表就装着这些信息。两条路线的区别在于 RDMA 栈怎样找到显存的管理者、向它取得这份清单。

**路线 A，nvidia-peermem。** `nvidia-peermem` 是 NVIDIA 提供的内核模块，负责把 RDMA 栈的显存请求转交给 GPU 驱动。在支持 PeerDirect 的内核与 RDMA 栈中，应用或库可以对 GPU 分配走相应的 MR 注册入口。识别到该区间由 NVIDIA 内核 GPU 驱动管理后，由 peer-memory 客户端取得并保持 GPU 页的有效性。随后依具体 PCI 设备做 DMA 映射，将返回的 DMA 地址填入 scatter-gather 条目，交给内核网卡驱动配置翻译条目。看 [nv_mem_get_pages](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L397-L465) 和 [nv_dma_map](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L245-L302)。后者的重要信息是传入了实际的 PCI 设备，输出来自 DMA 映射结果。

**路线 B，DMA-BUF。** Linux 提供了跨驱动共享缓冲区的通用接口。应用先让 GPU 驱动把分配包装成一个共享对象，拿到指向它的文件描述符 `fd`。把 `fd` 交给 RDMA 栈就指明了「哪块内存」。导入方还要把对象与 HCA 关联（attach），指明「谁来访问」，再为这项关联取得映射（map），才知道「用哪些 DMA 地址」。这三步都引用原来的显存。参见 [Linux DMA-BUF 导出与导入](https://docs.kernel.org/driver-api/dma-buf.html#basic-operation-and-device-dma-access)。

下列调用只表达参数关系，省略了设备能力检查、错误处理、对齐和销毁。

```c
cuMemGetHandleForAddressRange(&fd, gpu_base, export_len,
    CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, flags);
mr = ibv_reg_dmabuf_mr(pd, offset, length, V, fd, access);
```

另取一个只用于说明 DMA-BUF 偏移量的地址例子。若 `V = 0x50000000`，`offset = 0x2000`，访问 `x = 0x50000180`，则命中导出对象的偏移 `0x2180`，计算式为 `offset + (x − V)`。调用者必须满足导出粒度以及 `offset` 与 V 页内偏移一致等约束。这个例子特意让 V 独立于 CUDA 指针。fd 只在本机用于建立关系，远端只需获准访问的 MR 地址、rkey 和应用元数据。

[CUDA 13.0.3 导出接口](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__MEM.html)中，`CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE` 在支持的平台要求经 PCIe BAR1 映射，否则报错。flags 为 0 时不要从 DMA-BUF 这个名字断言硬件路径。核对 [GPU Operator 对两种驱动路线的条件](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/25.3.1/gpu-operator-rdma.html)，尤其是开放内核模块与软件版本。不能仅凭没有加载 nvidia-peermem 就判定 GDR 失败。

**源码放大镜，Linux v6.14 的普通 mlx5 MTT 分支。** [reg_user_mr_dmabuf](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1566-L1624)取得对象并准备 MR。[mlx5_ib_init_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L912-L928) 在初始化阶段就调用 [pagefault_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L820-L850)。[ib_umem_dmabuf_map_pages](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem_dmabuf.c#L15-L78) 取得映射并裁剪起止范围，最后更新网卡翻译条目。从函数名含 pagefault 推出每次 WRITE 都要走一次内核缺页处理，会误判整条路径。

**注册成本如何摊销。** 长寿命显存池常把注册、交换 key 放到初始化阶段，应用可用池内偏移指定数据，构造硬件请求时仍须还原相应的地址和 key。缓存注册结果时要识别分配的生命周期，不能只按 VA 判断，同一 VA 可能被新分配复用。释放时先停止新访问，与对端协调并排空相关在途操作，再按 API 解除注册、导出和分配关系。驱动失效回调、页表撤销与应用所有权都要有对应处理。普通设备分配、可迁移托管内存和各种内存池的导出能力也不能互相推断。

两条注册路线到这里会合。A 得到本地源 MR 的 lkey，B 把自己的目标 MR 地址、rkey 和可写范围交给 A。第 3.1 节代码中要换的是两端地址与 key 对应的内存对象。`ibv_post_send` 仍由 CPU 调用，WQE 不携带 DMA-BUF 的 fd，也无须让对端知道本机 BAR1 地址。

这也解释了为何第 3.3 节的 inline 要单独比较。若 CPU 把显存载荷拷进 WQE，CPU 必须能读到这块数据，普通 CUDA 指针未必能直接交给 CPU 的 `memcpy`。由 GPU 自己填内联段又是另一种分工。下面继续让网卡按地址取数。

### 5.4　CPU 提交一次显存直达的 D2RD

```mermaid
sequenceDiagram
    participant G as GPU A
    participant P as CPU A 与主存
    participant X as HCA A
    participant Y as HCA B
    participant H as GPU B
    G-->>P: 生产完成，CPU 等到对应事件
    P->>X: 主存建 WQE，更新 DBR，MMIO
    X->>P: 从主存侧取 WQE，读事务无需 CPU 执行
    X->>G: PCIe P2P Memory Read
    G-->>X: Completion with Data
    X->>Y: RC WRITE
    par 请求端
        Y-->>X: RC ACK
        X-->>P: 主存 CQE，CPU 检查
    and 目标端
        Y->>H: PCIe P2P Memory Write
        Note over Y,H: 普通 WRITE 仍缺 B 可观察的就绪通知
    end
```

图中两端都已撤去暂存区，CPU 泳道还包括主存里的队列。A 的 HCA 读 WQE 和写 CQE 时访问这些主存资源，CPU 无须替它转发载荷。下面改用第 4 节的 H2RH 作参照，按网卡的读写方向拆解图中的两处变化。

- **D2RH** 只换前半段。先同步 GPU 生产者，使源数据对网卡可读，A HCA 按源 MR 找到显存的 peer DMA 地址，发出读并等待返回。B 仍按主存规则写。性能若显著下降，先隔离发送端拓扑和读并发。

- **H2RD** 只换后半段。A 仍读主存，B HCA 发 posted 写到显存窗口。测量截至 A 的发送 CQE，可能漏掉 B 的通知、可见性与后续 kernel 启动成本。

- **D2RD** 组合上述变化。A 侧的读和 B 侧的写不会自动变成跨机器的 GPU load/store。中间仍有两块 HCA 各自解释地址、执行可靠传输。

因此，图中最后的 P2P 写只回答了「B 的显存能否成为落点」。普通 WRITE 仍缺第 4.4 节要求的就绪通知，第 9 节会分别由 B 的 CPU 和 GPU 完成这一交接。在讨论通知前，先确认机器上确实能走图中的 P2P 路径，以及 CPU 此时仍可能访问哪些数据。

### 5.5　怎样确认直达路径，GDRCopy 又让谁访问谁

同一 PCIe switch 下的 GPU 与网卡有机会就近交换事务。若 ACS 等策略把事务向上游重定向、需通过根端口或跨 CPU 插槽，可能额外绕行、降低读带宽或根本无法进行这类 P2P。**经过 CPU 的根复合体不等于经过主机缓冲区**。一个描述路由，一个描述是否发生了额外的数据落点和拷贝。

第 2.2.2 节用 IOMMU 翻译说明主存 DMA 地址，不能把那组平台设定直接搬到显存 P2P 上。[NVIDIA 传统 GDR 文档 §3.4～3.7](https://docs.nvidia.com/cuda/gpudirect-rdma/)要求相关设备对地址有一致视图，描述了 IOMMU 关闭或 1:1 直通的约束。[Linux PCI P2PDMA](https://docs.kernel.org/driver-api/pci/p2pdma.html)说明了桥和 ACS 的影响。对实际机器，先读拓扑、驱动能力与注册日志，再做单向测试。不要把某版硬件约束推广成共享服务器上关闭 IOMMU 或 ACS 的通用建议。

[GDRCopy](https://github.com/NVIDIA/gdrcopy) 提供的访问方向是 **CPU 直接读写映射的 GPU 内存**。例如固定一小段显存、`gdr_map` 得到 CPU 可访问的映射，依据映射信息调整偏移，再经 `gdr_copy_to_mapping` 或 `gdr_copy_from_mapping` 拷贝。它适合某些小控制字段，CPU 读映射常比顺序写更不利，还需摊销映射成本。在 CPU 辅助 IBGDA 中，CPU 可以用它读 GPU 发布的索引。即使此时 CPU 碰到了几个字节的显存，128 B 业务载荷仍可完全由 HCA 直读。GDRCopy 单独不能替代 MR、QP、门铃或远端同步。

### 5.6　载荷已经绕过主存，为什么 CPU 还在等？

回看第 5.4 节的第一步。A 的 GPU 已经算完，CPU 还要观察事件、填主存 SQ、更新 DBR、写 UAR，网卡才开始处理请求。回到开头第一问，在两端设备、拓扑、注册和权限支持时，**网卡可以直接读写显存**。这并不要求 GPU 亲自触发网卡。

接下来的对照都保留两端显存直达和跨网 RC WRITE。先问一个关于时间的问题。假如在生产 kernel 开始前就知道目的地，能否把构造 WQE 的工作提前，只在数据就绪时触发网卡？若目标要到计算结束时才揭晓，答案又会怎样变化？

## 6　改变提交分工，比较 GPU 触发与 CPU 代理

把第 5.4 节的 CPU 提交作为共同参照。第 6.2 节固定目标，比较 CPU 等事件后提交与 GPU 触发预制请求。第 6.3 节另起一条分支，撤去目标已知的前提，让 GPU 算出路由后交给 CPU 代理。两条分支最终都把第 17 块送到 B 的槽 3，区别在于发送前谁掌握哪些信息。

### 6.1　用同一个场景区分几个相似名字

设 A 处理一批输入，每条输入产生 32 个单精度数，合计 128 B。B 的下一步任务是读取其中一部分结果，逐块计算一个分数。A 和 B 事先约定好接收数组的布局，槽 3 可写。第 17 份结果就是开篇的第 17 个数据块。通信库用 PE（processing element）标识参与者，这里目标 PE 是 B。

一种分工按输入编号预先分派任务，启动 GPU 计算前就知道第 17 块要写 B 的槽 3。另一种分工要根据计算结果选择后续处理者与槽位，运行时才决定这一次恰好也写 B 的槽 3。两次写入的字节和地址可以完全相同，能提前准备的工作却不同。

**这些决定由 GPU 上的谁做？** 在 GPU 上并行执行的函数称为 kernel（核函数）。以一维启动 `route<<<64, 128>>>(...)` 为例，先看程序怎样把 8192 个线程组织起来。

| 层级 | 这次启动包含什么 | 在例子中承担的工作 |
| --- | --- | --- |
| grid（网格） | 64 个线程块 | 这一批输入共用一次启动 |
| block，又称 CTA（cooperative thread array） | 每个 CTA 有 128 个线程 | 一个 CTA 协作处理一份输入，产生一个 128 B 数据块 |
| warp（线程束） | 每个 CTA 分成 4 个 warp，每个有 32 个线程 | 硬件按 warp 调度指令，线程 0～31 属于第一个 warp |
| thread（线程）与 lane（束内位置） | 一个 warp 内的 lane 编号为 0～31 | 块内线程 0、32、64、96 都是各自的 lane 0，只有一个是块内线程 0 |

**SM（流式多处理器）是运行这些线程的硬件。** 一个 CTA 驻留在一个 SM 上，一个 SM 可以同时容纳多个 CTA。程序不能从块号推断哪一个先完成。

假设四个 warp 各算出 32 个部分和，放在块内共享内存中。全块同步后，第一个 warp 的第 `i` 个线程把四份第 `i` 项加起来，写到本 CTA 独占、已注册的全局显存 `src[块号][i]`。32 个单精度数就这样落到 HCA 能读取的 128 B 源区。128 个线程都执行最后一道块内屏障 `__syncthreads()`，随后只有 `threadIdx.x == 0` 的线程调用一次单线程通信接口。这样每块发一份结果。若改成每个 warp 的 lane 0 都发同一份，就会发四次。块内屏障也不会让另一个 CTA 等在这里。

这里的「数据块」是应用处理的字节，「线程块」是协作计算的线程集合。二者一一对应只是一种任务划分。参见 [CUDA 线程层级](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#thread-hierarchy)、[warp 与 SM](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#simt-architecture) 和 [PTX 中的 CTA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#programming-model)。

回到这 64 个 CTA。它们有的只需触发已经准备好的发送，有的要临时指定目的地。下表按这一差别整理后文会用到的名称。

| 名称 | 它提供哪层能力 | 对第二类动态目的地的意义 |
| - | - | - |
| GPUDirect RDMA，GDR | 网卡直接 DMA 访问 GPU 内存 | 还需要有人构造并提交具体请求 |
| GPUDirect Async，GDA | 一组让 GPU 参与请求触发或准备的机制 | 具体能否动态填写，取决于子模式 |
| GDA-ST、GT、KT | CPU 预制，分别由 stream、graph、kernel 触发 | 可选已有模板，未预见的地址或长度需要额外准备或更新 |
| GDA-KI，也写作 GDAKI | GPU kernel 准备并发起具体工作 | GPU 可以在得到路由结果后直接形成 WQE |
| NVSHMEM IBGDA | NVSHMEM 的一种网络传输后端（transport），含具体队列和并发管理 | 将对称地址和 PE 转换为远端地址、key 和发送队列 |
| DOCA GPUNetIO Verbs | 给 CUDA 程序的网络队列与通信接口 | 可选高层 put，或显式管理 WQE、批次和 CQ |
| NCCL GIN | 更上层的 GPU 发起网络编程接口，可有不同后端 | 调同一接口仍可能走代理或 GDAKI |

这里使用 NVIDIA 的正式名称 GPUDirect。分类依据是 [GTC 2024 S61368 第 19～22 页](https://static.rainfocus.com/nvidia/gtcs24/sess/1693876934119001DqDe/FinalPresPDF/S61368_1710778532525001A5Z4.pdf#page=19)。**Kernel Triggered 与 Kernel Initiated 的分界是请求内容由谁准备。** 另一个维度是 GPU 能否直接写物理门铃。即使库把某路径归入 GPU 发起，也可能为兼容性保留 CPU 辅助门铃。

### 6.2　目标事先已知，CPU 预制 WQE，GPU 触发网卡

假设计算开始前就知道第 17 块要把 128 B 写到 B 的固定槽。CPU 可以提前填写地址、长度和 key，并安排一个排在生产工作之后的触发动作。**这里第一次不需要 CPU 在数据就绪时敲门铃。** 若提前把尚未就绪的描述符一起发布给网卡，预制就失去了应有的同步约束。

```mermaid
sequenceDiagram
    participant C as CPU
    participant G as GPU 流或内核
    participant N as A HCA
    participant R as B HCA
    C->>C: 准备已知目标和长度的 WQE
    C->>G: 安排触发动作和必要的等待
    G->>G: 前序计算完成，抵达触发点
    G->>N: 发布预制请求
    N->>G: 读取已就绪源显存
    N->>R: RC WRITE
    R-->>N: ACK
    Note over C,N: 按实现观察完成，确认可回收后再复用预制槽
```

普通 CPU 提交需要 CPU 在数据就绪之后获得控制。预制方案能把填写描述符提前，让流顺序直接衔接通信触发。它适合重复的 halo 交换、固定地址的流水线。若两个独立 CUDA 流共用按序提交的 SQ，后面的请求即使先准备好，也可能被前面的未就绪描述符挡住。可拆队列或重新安排预制顺序，代价是更多状态和回收点。

早期 [libgdsync](https://github.com/gpudirect/libgdsync) 展示了 CUDA stream memory operations 与网络工作的衔接。这里采用其设计思路，实际系统须核对当前支持的 API。把 `ibv_post_send` 放进普通 CPU 回调仍然由 CPU 执行 provider，不能据此认定为 GPU 写门铃。

如果生产结束时才知道该写 B 的槽 3 还是槽 4，触发已有的槽 3 请求不会自动把它改成写槽 4。已覆盖所有候选地址的模板可以按条件选用。若真实地址或长度无法预制，就需要在运行时填入这些字段。

### 6.3　目标由 GPU 算出，IBRC 仍由 CPU 提交

现在假设目标和偏移由 GPU 临时算出，现有模板无法覆盖。选用非阻塞发起的 put（NBI，nonblocking implicit），发起调用返回后可以继续计算，源区要保留到相应的完成条件满足。GPU 算得本次应写 B 的槽 3 后，先把「发哪 128 B、发往哪个 PE」写进软件请求环。**GPU 发布给 CPU 的是软件请求。CPU 代理构造硬件 WQE 并写门铃。**

```mermaid
sequenceDiagram
    participant G as GPU A
    participant P as CPU 代理
    participant X as HCA A
    participant Y as HCA B
    G->>P: 在共享请求环发布偏移、长度、PE 等
    P->>P: 解码、查句柄、构造 WR，provider 填 SQ
    P->>X: DBR 和门铃
    X->>G: 直接读显存载荷
    X->>Y: 跨网 WRITE
    Y-->>X: ACK
    X-->>P: 主存 CQE
    P-->>G: 按 quiet 等要求返回完成进度
```

**先跟着第 17 块走过两条队列。** 第一条是 GPU 写、CPU 读的软件请求环。GPU 交出本地地址、远端偏移、长度、目标 PE 和操作类型，128 B 载荷留在显存里。第二条是 CPU 通过 provider 写、HCA 读的硬件 SQ。CPU 代理把软件请求还原出来，按注册范围决定是否切片，构造 WR，随后走第 3 节的提交路径。CPU 还要处理完成。GPU 调用 `quiet` 等待相应操作完成时，代理需要知道等待目标并返回确认。**软件请求环上腾出了空间，只能说明代理不再需要原来的请求记录，不能据此改写源数据。**

现在让两个 CTA 各派一个线程发起通信。甲把第 17 块送到 B 的槽 3，乙把第 18 块送到 B 的槽 4。两个目的槽都已获准写入。乙先写完请求，CPU 就能先发乙吗？

看 NVSHMEM v3.4.5-0 的同一软件通道。假设环有足够空间，甲、乙依次原子取到从字节 0 和 32 开始的位置。一条普通 DMA 请求用四个 8 B 单元编码。每个单元都带一个标记，环回到同一位置时标记翻转，让 CPU 能认出这是新一轮写入。

| CPU 观察到的状态 | 代理能做什么 |
| --- | --- |
| 乙的四个单元齐了，甲的首单元还没到 | 当前读位置仍指向甲。代理检查这个位置的标记，不能拿乙的请求代替甲 |
| 甲的首单元到了，偏移 24 的最后一个单元仍是旧标记 | 已能识别操作类型，还不能拿旧单元里的目标 PE 发请求 |
| 甲的四个单元都经检查，代理已按协议处理甲 | 推进该通道的读位置，接着处理乙 |

所以即使只有一个 CPU 线程往硬件 SQ 写，**多个 GPU 生产者仍会在上游的软件环相遇**。这里由 CPU 按位置核验每个单元。第 7.4 节去掉这个中间环后，同样要防止读取半成品，检查工作会移到提交硬件 SQ 的一侧。参见[代理检查首单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L898-L945)和[等待其余单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L392-L423)。

只发一条时，GPU 写完请求就能继续计算，CPU 可以利用主机缓存和已有的 provider 批量提交。许多 CTA 同时发小请求时，即便每条请求都已写齐，代理每秒能解码、查表、提交和处理完成的数量仍然有限。到达率逼近服务率时，排队和尾延迟会放大。代理是否被调度、与 NIC 的 NUMA 距离和请求环的位置都会影响结果。

源码沿 [GPU 软件请求](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/proxy_device.cuh#L156-L239) → [CPU 解析](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L381-L435) → [IBRC 构造 WR](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1172-L1243) → [处理 CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1072-L1108) → [代理确认 quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L746-L794) 阅读。注意代理控制消息经过主机，载荷仍然可以走 GDR。

两条路的限制现在可以分别指出。预制请求把构造工作提前，却要求事先掌握足够多的参数。IBRC 可接收临时算出的参数，但每次都要等 CPU 把软件请求转成硬件请求。若保留动态目的地，又要让 GPU 自己填 WQE 和敲门铃，就得把操作网卡队列所需的地址、权限和并发规则交给它。

## 7　原生 IBGDA 由 GPU 构造 WQE、敲门铃并回收发送资源

沿用第 6.3 节的动态路由和直接 D2RD。现在撤去逐请求解码的 CPU 代理，改由 GPU 查地址、写 WQE、触发网卡并观察发送完成。这个例子还把 SQ 和 CQ 从主存移入显存，所以与 IBRC 的时间差会同时包含提交分工和队列位置的影响。先看一条请求，再让两个生产者共享队列，最后考察 GPU 不能写门铃时怎样工作。

### 7.1　CPU 先交给 GPU 哪些能力

以 NVSHMEM **v3.4.5-0、跨节点、RC、GPU handler、网卡控制缓冲在显存**为例。以下说明这个固定分支。不同版本和配置可以选择 DCI/DCT、不同控制缓冲位置或 CPU 辅助。

1. CPU 初始化运行时、建立通信参与者关系，创建并连接网卡资源，注册对称堆等内存，通过控制面交换远端地址、key 和必要的端点元数据。

2. 把 GPU 要访问的队列、计数器、查表信息组织成设备侧可读的数据结构。HCA 要能读 SQ 和 DBR、写 CQ。GPU 要能写 SQ、读 CQ。两者需要针对同一批内存各自建立合法映射。

3. 若由 GPU 直接触发，单独把网卡 UAR 的适当区域映射成 GPU 可访问的设备地址。**HCA 能访问显存**和**GPU 能写 HCA 的寄存器**是两个方向的能力。前者可用、后者不可用，正是辅助门铃模式存在的原因。

4. 热路径调用开始时，GPU 拿到可直接使用的设备指针、队列编号、容量、地址与 key 的查表信息和进度状态。它不需要在每次提交时重新通过 CPU 申请 MR 或创建连接。

参阅 [UAR 分配及映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1838-L1905)、[控制缓冲及 QP 状态](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1756-L1819) 与 [NVIDIA 的 IBRC/IBGDA 对照图](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。

### 7.2　从对称指针和 PE 到硬件描述符

第 6.3 节让 CPU 代理根据「B 的槽 3」找出远端地址。现在 GPU 要独立完成这一步。最直接的做法是预先给它一张表，按 PE 和接收数组查地址。若每个 PE 的接收对象都遵循同样的相对布局，就可以只记各个堆的起点，再用本地对象算出偏移。这是下面使用对称堆的理由。只有一个固定接收数组时，直接交换各端的数组起点也能定位槽 3。

沿用第 17 块的 128 B，但把地址示例换成设备侧对称堆。约定槽 3 距本机对称堆起点 `0x1080`。这里特意复用第 2.3 节的偏移数值，基址、内存对象和 key 都已更换。槽号与地址的对应关系来自应用约定。

设每个 PE 按约定在对称堆的相同相对位置分配接收槽。A 的堆基址为 `0x40000000`，B 的为 `0x90000000`。A 传给 put 的对称目的指针为 `0x40001080`，目标 PE 是 B。简化到单一连续堆、相同偏移布局，可写成

```text
offset    = 0x40001080 − 0x40000000 = 0x1080
remote_va = 0x90000000 + 0x1080     = 0x90001080
```

A 给出的是自己地址空间里代表该对称对象的指针。运行时知道目标是谁，因而能找到 B 的堆基址、该段对应的 rkey，并按所选网卡查源 lkey。这个算式不要求两边指针数值相同。若跨注册范围，库可能先把一次 put 拆成多个 WQE。第 3 节中「一个 WR 产生一条 WQE」的例子仍成立，只是一个高层调用未必只有一条底层请求。

继续跟踪第 6.3 节的 NBI 分支。调用返回后发起线程可以继续计算，但尚未获得复用源区的许可。先追到第 7.5 节的本地回收，再在第 9.4 节对照另一种带信号的阻塞调用。

同节点若有直接 peer 映射，某些 NVSHMEM 调用会选 GPU 直接复制。跨节点才沿本文选定的网络路径分派。先看[本地 peer 判断](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/common/nvshmemi_common_device.cuh#L493-L516) 和 [远端 NBI 分派](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/transfer_device.cuh#L175-L185)。

[QP 选择](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1853-L1861)会检查是否启用了 RC 以及目标身份。RC 的连接已记录目标，非内联单 SGE 的 [GPU 填 WQE 分支](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705)和用户态 provider 同样填 CTRL、RADDR、DATA 三段。换成动态连接 DCI 时还要提供目标信息，例如地址向量，段数可变。第 3.1 节的 48 B 描述符算例适用于这里选定的普通 RC 路径。

将算出的地址放回第 3.1 节的三段。CTRL 填 A 上连向 B 的本地 QPN、队列位置与 WRITE 命令，RADDR 填 `0x90001080` 和 B 的 rkey，DATA 填 128、A 的源显存地址与 lkey。这里假设两个区间各自落在一个注册范围内。原来 CPU 生成的硬件描述符，现在由 GPU 直接填好。

### 7.3　GPU 如何把刚写好的 WQE 交给网卡

```mermaid
sequenceDiagram
    participant S as A 的 GPU 线程
    participant Q as A 显存中的队列与源区
    participant X as A HCA
    participant Y as B HCA
    participant B as B 显存
    S->>S: 同步生产者，解析 PE、地址和 key
    S->>Q: 预留槽并构造一条或多条 WQE
    S->>Q: 推进连续就绪进度，按需更新 DBR
    S->>X: 有序写入映射的 UAR 门铃
    X->>Q: P2P 读 WQE
    X->>Q: P2P 读独立的 128 B 源区
    X->>Y: RC WRITE
    par 目标放置
        Y->>B: P2P 写显存
    and 本端完成
        Y-->>X: ACK
        X-->>Q: 写完成进度
        S->>Q: 需要回收或 quiet 时检查
    end
```

对照第 5.4 节，两块 HCA 之间的载荷和 B 的目标写没有改变。按第 1.2 节的四个动作逐项看，GPU 算出目的地、把请求写入显存 SQ、经 UAR 触发网卡、在需要时从显存 CQ 读完成进度。这就回答了开头第二问。**从决定目的地到通知网卡，A 的 GPU 都能在运行时独立完成。**CPU 仍在初始化时建立资源，B 也还需要自己的消费协议。

保持普通门铃和非内联，两个方案都要先取描述符、再取源数据。变化在于第一次读从主存移到显存。只有把对照组改成 CPU BlueFlame 推送时，才可能相对于该对照组多出一次取 WQE 的依赖。图里只跟踪一个提交者。再让其他 GPU 线程块也写同一个 SQ，就必须解释网卡如何避开尚未填完的槽。

### 7.4　两个 CTA 共享一条 SQ，为什么原子取号还不够

沿用第 6.3 节的两份结果。这次甲、乙的代表线程直接往硬件 SQ 填 WQE。它们都发往 B，假设只有一块网卡，A 到 B 只配一条 RC QP。于是两个线程即使写不同的远端地址，也要使用同一条本地 SQ。配置多条 QP 时，库可以按 CTA、SM 或 warp 编号选择队列，多个生产者仍可能选中同一条。可核对[这个版本的 RC 选择函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1815-L1851)。

| 谁调用单线程 put | A 要发的业务数据 | B 已授权的目的地 | A 本地 SQ 的逻辑位置 |
| --- | --- | --- | --- |
| CTA 甲的线程 0 | 第 17 块，128 B | 槽 3 | 100 |
| CTA 乙的线程 0 | 第 18 块，128 B | 槽 4 | 101 |

甲、乙各自先做第 6.1 节的块内同步。这样甲的代表线程知道自己的 128 B 已经准备好，仍然不知道乙填 WQE 的进度。这里先假设每条 WRITE 只占一个 64 B 基本块（WQEBB），无切片、无额外指令。**100 和 101 按发送队列的基本块计数**，与数据块编号、接收槽编号各自独立。

#### 7.4.1　先拿到位置，再确认可以写

假设 SQ 有 128 个基本块。先把环展开，逻辑编号 `k` 落在物理位置 `k mod 128`。甲、乙对同一计数器做原子加一，每次取回加之前的值。甲拿到 100，乙拿到 101，下一次就会分到 102。只要物理位置可用，两人就能并行填写各自的 WQE。

取号只保证编号不同。下一圈的 228 和这一圈的 100 都落在物理位置 100。若网卡还在使用旧指令，新的生产者即使取到了 228 也得等。代码[先取号](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1945-L1970)，再[检查旧位置能否复用](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1715-L1732)。本轮假设 100 和 101 都已可写。

#### 7.4.2　乙先写完，网卡为什么还得等甲

本例网卡按 SQ 顺序取工作。用一个数字表示「这次可以取到哪里」，约定它是**结束位置，不含该位置**。若先前已通知到 100，这次通知到 102，新增的就是 `[100, 102)`，包括甲和乙两条。乙没法用这个数字单独表达「只取 101，跳过 100」。这里的原生 IBGDA 把新末端的低位编码进门铃。第 3.2 节普通 CPU 路径的 8 B 取自 WQE 控制段，两条路径交付连续区间的要求相同，门铃编码各按实现解释。

先看两个数。`resv_head` 是下一个可分配的编号。`ready_head` 是从队首连续准备好的区间末端，也就是第一个还没接上的位置。假设之前的工作均已处理，从 100 开始。

| 发生的事 | `resv_head` | `ready_head` | 现在能向网卡多交哪些指令 |
| --- | --- | --- | --- |
| 甲取到 100，填到一半暂停 | 101 | 100 | 无 |
| 乙取到 101，先填完 | 102 | 100 | 无。100 还缺字段 |
| 甲填完并按要求发布自己的写入，推进就绪位置 | 102 | 101 | 最多交出 100 |
| 乙发现前一段已接上，推进就绪位置 | 102 | 102 | 如果尚未敲铃，可一起交出 100 和 101 |

第二行若直接拿 `resv_head = 102` 敲门铃，HCA 可能把甲刚写的新目标地址和上一圈的旧源地址拼成一条请求。甲乙即使从未写过同一个字节，这个错误仍然会发生。

源码怎样把第二行挡住？[ibgda_submit_requests](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1649-L1696) 使用原子比较并交换（CAS）。乙尝试「仅当 `ready_head` 等于我的起点 101 时，才把它改为 102」。读到 100 就保持原值并重试。甲先把 100 推到 101，乙才会成功。若甲长期停顿，已经填好的乙也被堵住，这就是这条共享 SQ 上的队头阻塞。

**还要保证谁能看到这些写入。** 数字按顺序变化，只证明两次更新有先后。若乙最终代甲敲铃，甲写的描述符也必须对网卡可见。跨 CTA 共享时，这个版本要求每个写入者在推进就绪位置前执行规定的内存屏障。乙事后的屏障无法替甲补上这一步。第 6.1 节的块内同步解决的是生产源数据时同一 CTA 内的协作，作用范围也不同。

至此两条 WQE 都可以交给网卡。究竟由谁敲铃、敲几次，还没有决定。

### 7.5　两条 WQE 都准备好了，谁来敲门铃

**先区分两种次序。** 甲必须先把就绪位置从 100 推到 101，乙才能推到 102。但甲推进后可能立刻暂停，乙完全可能先走到写门铃的代码。第 7.4 节保证了前一种次序。后一种次序需要另外处理。

#### 7.5.1　什么时候可以少敲一次

先按第 7.4 节表格中的顺序走一遍。假设合批阈值为 32，甲做判断时乙已取号，后面没人继续取号。甲把就绪位置推到 101，看到已经分配到 102，100 到 101 也没有跨过下一个 32 的倍数 128，于是先不敲铃。乙随后把就绪位置推到 102，追上了分配位置，一次门铃就能交出两条 WRITE。

如果这次只有甲一条呢？甲准备好时，就绪位置和分配位置都是 101。它自己就会尝试敲铃，无须再等 31 条。若新请求源源不断，还可以在越过批次边界或本次提交量达到阈值时尝试发布。三项条件满足任一项即可，见[发布条件](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1682-L1696)。

#### 7.5.2　甲要报 101，乙已经报过 102，怎么办

现在只把合批阈值改为 1，让两人都满足发布条件。`prod_idx` 记录这条 QP 上软件已经选定要提交到哪里，初值为 100。每个线程都有一个局部候选值 `candidate = 本段起点 + 占用的基本块数`。甲算出 `100 + 1 = 101`，乙算出 `101 + 1 = 102`。即使共享的 `ready_head` 后来变成 102，甲手里的候选值仍是 101。下面只看原生 IBGDA，即 GPU 自己写硬件门铃的分支。

| 顺序 | 谁做了什么 | `prod_idx` | 软件向 UAR 发出什么通知 |
| --- | --- | --- | --- |
| 1 | 甲已把就绪位置推到 101，拿着候选值 101，在拿锁前暂停 | 100 | 无 |
| 2 | 乙把就绪位置推到 102，先拿到这条 QP 的提交锁 | 100 | 无 |
| 3 | 乙将软件记录从 100 提到 102，更新 DBR，写门铃，释放锁 | 102 | 到 102，包含 100 和 101 |
| 4 | 甲恢复，拿锁，发现自己的 101 小于已记录的 102，直接释放锁 | 102 | 无 |

甲的第 17 块照常发送。**跳过的是甲迟到的那次通知。** 乙通知到 102 时，甲的位置 100 已经包含在内。若甲再写回 101，就会把较旧的位置放到较新的通知之后。

比较大小和加锁各保护什么？分别去掉一项，看看会出什么错。

- **只加锁，拿到锁就写。** 第 4 步仍会发生。锁保证两人轮流写，无法保证拿锁的顺序与候选值的大小一致。
- **只原子取最大值，随即在锁外写设备。** 换一种停顿位置。甲先把软件记录从 100 改成 101，尚未写 DBR 就暂停。乙把它改成 102 并敲铃。甲回来继续执行先前通过的判断，仍可能写出旧的 101。内存里的计数始终递增，两次设备写却反了。

所以[原生提交函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1603-L1627)把判断与设备写放进同一个临界区。下面是跨 CTA 共享时的逻辑，省略类型、地址和字节序。

```text
拿到本 QP 的提交锁
old = atomicMax(&prod_idx, candidate)    // 留下较大值，返回更新前的值
如果 candidate > old
    按该路径要求定序
    更新内存中的 DBR
    再次定序
    向 UAR 写门铃
释放提交锁
```

`atomicMax` 在这里同时完成比较、更新和取回旧值。要理解上面的竞态，可以假设所有写入者都受同一把锁保护，在锁内比较后决定是否更新。实际代码还要处理其他线程在锁外读取进度时的并发与内存序，不能由这个简化模型推断可以直接换成普通读写。

这里软件先更新 `prod_idx`，之后才执行 MMIO。即使看到 `prod_idx = 102`，也不能单凭这个读数断言设备已收到通知。锁只覆盖这一段提交工作，甲、乙仍能并行填 WQE。若改为从填第一笔开始就持锁，就更接近第 3.2 节的 CPU 做法，代价是把填不同槽的时间也串行化。

[DBR 和门铃的写法](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1570-L1601)还有两个细节。软件比较展开后的完整计数，设备字段只编码生产位置的低 16 位。这里写往 UAR 的 8 B 包含生产位置和 QPN，变量名虽含 `bf`，这次没有推送完整 WQE。[屏障的具体实现](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L186-L219)取决于内存位置和作用域。

#### 7.5.3　通知到 102，为什么还不能覆盖 100

在上表第 3 步，网卡可能才刚准备读取 100。此时若允许下一圈的 228 写进来，甲的指令就会被覆盖。还需要第四个位置 `cons_idx`，记录软件已根据成功完成确认可以回收的范围。

| 这条 SQ 上的事件 | 预留 `resv_head` | 连续就绪 `ready_head` | 提交记录 `prod_idx` | 可回收 `cons_idx` |
| --- | --- | --- | --- | --- |
| 开始，旧工作全已回收 | 100 | 100 | 100 | 100 |
| 乙先填完，甲仍未填完 | 102 | 100 | 100 | 100 |
| 两条均就绪，尚无人提交 | 102 | 102 | 100 | 100 |
| 乙已敲铃，尚未检查完成 | 102 | 102 | 102 | 100 |
| 已确认成功完成覆盖 101 | 102 | 102 | 102 | 102 |

这张表记录逻辑时刻的状态。对正常运行的这条原生 SQ，把回绕计数展开后，有 `cons_idx ≤ prod_idx ≤ ready_head ≤ resv_head`。容量为 128 时，位置 `k` 可覆写旧槽的条件是 `k < cons_idx + 128`。倒数第二行代入 `228 < 228`，不成立。最后一行代入 `228 < 230`，228 和 229 都能写了。若只确认到末端 101，在这两个位置里就只能写 228，写 229 还得等。

**门铃次数和完成报告次数分开算。** 这里两个线程分别发起单条普通 RC put，各自都可能在本组末条 WQE 上[请求 CQ 更新](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L2170-L2197)。共用一次门铃仍能有两个完成更新。这个版本启用 [collapsed CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1176-L1188)，软件可以从最新进度判断先前的工作是否完成。若首次检查就读到了覆盖 101 的成功进度，仍可一次回收两个位置，无需逐条取回两个 `ibv_wc`。

[轮询代码](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L455-L574)把设备报告的 WQE 编号换算成不含末端的进度，并处理低位回绕。例如本轮报告 101，对应的末端就是 102。队列快满时，即便发起的是 NBI，下一次取槽也可能等在这里。[单 QP quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1698-L1713)则取当时的 `ready_head` 作为等待目标，再查完成。

**若甲没敲铃就调用 `quiet`，谁让它等到完成？** 回到阈值 32 的例子。假设甲读到 `ready_head = 101`，此时 `prod_idx = 100`，乙已经取号但还没接上。甲等的是覆盖位置 100 的完成。[这段轮询](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L505-L514)会先等提交进度赶上目标，再检查设备完成计数。按这个时序，乙必须继续推进到 102 并敲铃，甲才有机会等到自己的完成。乙迟迟不推进，甲也可能卡住。

回到上表，`cons_idx = 102` 只说明 A 已回收这段 SQ 空间。第 7.2 节的应用要复用 NBI 源区，仍需完成相应的 `quiet` 并同步复用者。要再次写 B 的槽 3，还得等第 9 节的消费回执。

#### 7.5.4　换成 CPU 代理，哪些问题还在

把甲、乙想成任意两个生产者。共享有界环时，先问谁分配位置、谁确认旧位置能复用。再问谁检查新内容完整可见、谁按正确次序通知消费者。最后问消费者用什么证据归还空间。下面每一行都可以拿「甲慢、乙快」来检验。

| 路径 | 甲、乙在哪里相遇 | 谁防止半成品被消费 | 谁通知 HCA |
| --- | --- | --- | --- |
| 第 3.2 节，两个 CPU 线程共享 SQ | 硬件 SQ | 普通 mlx5 provider 用 SQ 锁把填队列到提交串起来 | 当前持锁的 CPU 线程 |
| 第 6.3 节，IBRC 单代理写这条 SQ | GPU 到 CPU 的软件环 | CPU 按读位置检查本轮标记，恢复完整请求后才填硬件 SQ | CPU 经 provider 提交 |
| 第 7.4～7.5 节，原生 IBGDA | GPU 直接写硬件 SQ | GPU 各自填槽，按连续前缀发布，再串行处理门铃 | 取得提交锁且带来新进度的 GPU 线程 |
| 第 7.6 节，CPU 辅助 IBGDA | GPU 仍共享硬件 SQ，另有共享进度值 | GPU 仍要排除空缺，再把递增的末端交给 CPU | CPU 只对新的进度敲铃 |

如果单个代理独占硬件 SQ，这一层没有两名提交者争着敲铃，但上游可能有许多生产者。若多个代理共写同一条 SQ，又要在这一层协调。也可以把甲、乙分到不同 QP，减少彼此等待，代价是维护更多队列和完成状态，跨队列需要的顺序也要另外保证。可对照[多 QP 的完成与排序处理](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3419-L3483)。

### 7.6　CPU 辅助的 IBGDA 到底还剩多少 CPU 工作

若 GPU 无法直接写 UAR，第 7.1 节第 3 项就不再成立。沿用第 7.4 节已经填好的 100 和 101，GPU 能写 SQ、读完成，HCA 也仍能读显存。GPU 把可发布的末端 102 交给 CPU，由 CPU 更新 DBR 并敲门铃。在下面这个实现中，DBR 的位置也随之改变。

```mermaid
sequenceDiagram
    participant G as GPU A
    participant S as 共享进度槽
    participant C as CPU 辅助线程
    participant X as A HCA
    G->>G: 填好硬件 WQE，推进连续前缀
    G->>S: 系统范围发布新的生产位置
    C->>S: 轮询并与上次位置比较
    C->>X: 更新主存 DBR，定序后写 UAR
    X->>G: 读 WQE 和业务数据
    Note over X,G: 网络完成后 HCA 更新 CQ，GPU 观察
```

查看 [GPU 发布索引](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1630-L1648) 和 [CPU progress 循环](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492)。CPU 在这里按队列检查递增位置，更新 DBR，执行 release fence，再写 UAR。它不必重新解析每个远端地址，也不必再次生成数据段。

再让甲的 101 晚到。第 7.5 节原生分支在锁内直接写设备，这个分支改为让 GPU 先对 `prod_idx` 取原子最大值，有新进度时再用 `atomicMax_system` 更新 CPU 也能观察的共享位置。如果甲通过了第一处判断却停在第二处更新前，乙已经把共享位置推到 102，甲再尝试写 101 也会留下 102。CPU 每次把读数和上次已经敲过的进度比较。若从 100 直接读到 102，就只敲一次。若先读到 101 并敲铃，稍后才读到 102，就敲两次。共享位置已经是 102 时，CPU 可能还没轮询到它。

| v3.4.5-0 的 handler | GPU 发布到何处 | 谁实际写 UAR | 一个可观察差别 |
| - | - | - | - |
| `gpu` | GPU 侧直接提交通路 | GPU | 无需逐批 CPU 代敲 |
| `cpu` | GPU 内存中的共享索引，CPU 通过 GDRCopy 读 | CPU | CPU 读显存控制量 |
| `cpu_host_memory` | 主机侧共享索引 | CPU | GPU 向主机发布控制量 |
| `auto` | 按可用能力选择 | 需查看实际选择 | 环境变量本身不能证明走哪条路 |

[固定版本参数定义](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/common/env_defs.h#L123-L154) 中 `NVSHMEM_IBGDA_NIC_HANDLER` 和 `NVSHMEM_IBGDA_FORCE_NIC_BUF_MEMTYPE` 是不同变量。SQ、CQ 等控制缓冲也可能映射主存。CPU 辅助路径的 QP DBR 在主存。确认实际路径时要同时核对 transport、handler、控制缓冲和 payload MR 的位置。只看到 GPU 内存分配、进程有 CPU 线程或设置了某个环境变量，都不足以下结论。

因此，同样看到 CPU 忙轮询，先看它拿到的输入。第 6.3 节 IBRC 的 CPU 读到的是「把这 128 B 写往 B」，还要生成硬件请求。这里的 CPU 读到的是「这条 SQ 已就绪到 102」，请求本身已经写好。第 5.5 节的 GDRCopy 可以服务于后者的索引读取，不改变业务载荷的路径。

## 8　换成 GPUNetIO 或 NCCL GIN，如何认出实际提交路径

第 6～7 节从已知分工推演路径。现在反过来，从一个设备侧 `put` 追到最后写 UAR 的执行者。仍以跨节点直接写显存为例，但先放下第 7 节固定的 NVSHMEM 版本和队列配置。第 8.1 节看 GPUNetIO 如何操作队列，第 8.2 节再看上层库何时选用它。

### 8.1　从队列 API 观察 GDAKI

这里讨论 GPUNetIO **Verbs RC 单边操作**，不把原始以太网收发包样例当成 RDMA WRITE。根据 [NVIDIA-DOCA/gpunetio](https://github.com/NVIDIA-DOCA/gpunetio) 的控制流程，CPU 打开设备、分配 PD、注册 MR，建立 GPU 句柄并用 DOCA Verbs 创建和连接 QP、CQ。`doca_gpu_verbs_export_qp` 和 `doca_gpu_verbs_export_cq` 给设备侧准备可用的对象。随后 CUDA kernel 用这些对象操作队列。

高层 `doca_gpu_dev_verbs_put` 隐藏了一些并发和队列细节。要理解低层路径，可以把[官方代码示例](https://developer.nvidia.com/blog/doca-gpunetio-gda-ki-unified-gpu-networking/)缩成下列单生产者伪代码。函数名是阅读线索，参数已简化，不可直接编译。

```text
slot = reserve_wq_slots(qp, 1)             // 获得不会与其他生产者冲突的槽
wqe  = get_wqe_ptr(qp, slot)              // 队列中的设备可写地址
wqe_prepare_write(wqe, dst, rkey, src, lkey, n, CQ_UPDATE)
确保数据及描述符已按库的作用域要求发布
submit(qp, next_producer_index)           // 触发网卡，可能交由辅助线程
poll_cq_at(send_cq, completion_target)    // 等到覆盖本次工作的进度
```

对照第 7.4 节，`reserve_wq_slots` 对应取号和等待可用，`wqe_prepare_write` 对应填槽，`submit` 承担发布。仅凭最后这个函数名还不能判断 GPU 是否亲自写了 UAR。要继续看它选择的门铃处理方式（handler）。

第 6.1 节由一个 CTA 产出一份结果。这里换一个任务，一个完整 warp 已经有 32 份独立数据要发。假设所选低层接口允许这样分工，每条描述符占一个基本块，代表线程一次为 32 条请求保留 `[100,132)`。lane 0 填 100，lane 1 填 101，依次到 lane 31 填 131。沿用深度 128，最后四条回绕到物理位置 0～3。若 lane 0 先填好就直接提交 132，lane 31 还没写完，就重现了第 7.4 节的空缺。先按接口要求让所有参与者完成写入、同步并保证可见，再由约定的代表提交整段。假设之前的位置都已连续就绪，这 32 条请求只用一次通知。若另一个 warp 负责的 99 还没填完，本 warp 内同步再多次也不能越过它直接报 132。

**调用接口的线程范围要看接口约定。** 要求整个 warp 参与的调用由全体相应线程进入，即使库内部最后只选一个 lane 写门铃。只有允许单线程调用的那一步才能由代表单独执行。也不要在同一队列上任意混用库代管索引和调用者自行维护索引的路径。

[DOCA 3.6.1 API 参考](https://networking-docs.nvidia.com/doca/archive/3-6-1/gpunetio-api-reference)给出一个重要硬件例外。普通 GPU SM 模式直接敲门铃，CPU proxy 模式需要 CPU 持续调用 `doca_gpu_verbs_cpu_proxy_progress`，该版 GPU BlueFlame 路径标为实验性。ConnectX-8 在探测到 Reliable Doorbell 支持、创建 QP 时启用对应属性并选择 `GPU_SM_NO_DBR` 后，可以跳过发送侧 QP DBR 更新。省去一条进度写并没有取消发布顺序，也不意味着 CQ 的所有记录都不再需要。

### 8.2　从 NVSHMEM 和 NCCL GIN 各自的 put 追到实际后端

```mermaid
flowchart TD
    A["GPU 上层调用"] --> N["NVSHMEM put"]
    A --> C["NCCL GIN put"]
    N --> P["IBRC 代理"]
    N --> I["IBGDA"]
    N --> D["另选 GPUNetIO transport"]
    C --> K["GIN GDAKI 后端"]
    C --> H["GIN Proxy 后端"]
    D --> V["启用 GPU 路径时使用 GPUNetIO Verbs"]
    K --> V
```

[NVSHMEM 3.7.0 发行说明](https://docs.nvidia.com/nvshmem/release-notes-install-guide/prior-releases/release-3700.html)记录了新增的 GPUNetIO transport。要使用其 GPU 发起路径，还要区分 `NVSHMEM_REMOTE_TRANSPORT=gpunetio` 与 `NVSHMEM_GPUNETIO_ENABLE_GDAKI=1`，并核对[对应的 handler 和队列参数](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)。第 7 节固定的 3.4.5 代码不包含这个新后端。

对 NCCL GIN，也要继续往下看[设备侧 GDAKI 后端](https://github.com/NVIDIA/nccl/blob/master/src/include/nccl_device/gin/gdaki/gin_gdaki.h)或代理后端。即使都能动态发请求，不同库对地址查找、并发保护、通知、错误与完成范围的处理会改变性能。对一个算子做决策时，要记录实际版本和实际后端，不宜只报告「用了 GPU 发起」。

**从调用名走到执行者。** 例如看到 NVSHMEM 的 `put`，先确认目标是否走跨节点后端，再查传输后端是 IBRC、IBGDA 还是 GPUNetIO。若为 IBGDA，按第 7.6 节确认实际 handler。若为 GPUNetIO，核对 GPU 路径是否开启、最终是谁触发。看到 GIN 则从 GIN 的后端分派开始。把结果填回第 1.2 节的四栏，分别记录谁决定目标和时机、谁写 WQE、谁触发网卡、谁检查发送完成。仅凭上层调用名无法确认的项应留空。

至此，A 端由谁提交已经可以判定。无论哪个后端负责，A 侧看到完成都不能直接用作 B 侧 GPU 的读取条件。下面专门补上第 5.4 节图中目标端缺失的事件。

## 9　让 B 真正读对数据，给出两套闭环协议

前面追到 A 的发送完成，还没让 B 的 GPU 读槽 3。现在保留 128 B 的直接 D2RD，放宽「只发一条普通 WRITE」的限制。第 9.2～9.3 节由 A 的 CPU 提交带立即数的 WRITE，再由 B 的 CPU 核验通知、处理可见性并启动消费 kernel。第 9.4 节由 GPU 发出带信号的 put，让 B 已经运行的线程块等待。两者连通知和消费方式也一起改变，不能用时间差单独衡量门铃开销。

### 9.1　先把需要的因果边写出来

```mermaid
flowchart TD
    A["A 完成第 e 代数据生产"] --> V["A 对外发布，HCA 可正确读取"]
    V --> W["HCA 取数并跨网发送"]
    W --> R["B HCA 接受请求"]
    R --> X["A 收到覆盖请求的确认"]
    X --> S["原始 verbs 分支：A 成功 WC 允许复用非内联源"]
    R --> P["B 数据放置，另由协议提供有序通知"]
    P --> F["满足目标消费者可见性"]
    F --> G["B 读取第 e 代"]
    G --> C["消费完毕，B 归还 credit"]
    C --> D["A 才可覆盖同一目标槽"]
```

图中分出两条依赖。A 何时可复用源区，看本地完成分支。B 何时可读、A 何时可覆盖目标槽，看目标放置和回执分支。图中 A 侧采用原始 verbs 的非内联操作。第 9.4 节换用 NVSHMEM 后，应用按库的源缓冲复用契约判断，无须自行轮询 CQ。B 侧的通知是本节额外引入的条件，普通 WRITE 不会自动产生它。

图里故意没有从「A 成功完成」直接连向「B 读取」。通知必须与数据建立明确关系。例如 A 在一个 QP 发数据，另一个 QP 写 flag，即便 CPU 先调用前者，B 仍可能先看到 flag。相反，先建立交付顺序也不能代替目标 GPU 所需的内存可见性。

### 9.2　协议一，CPU 提交的直接 D2RD

先延续第 5.4 节的 CPU 提交。将普通 WRITE 替换成 WRITE WITH IMMEDIATE。假设单 RC QP、单硬件写路径、无放宽顺序、正确注册、每槽一代在途。双方约定 32 位立即数高 16 位是槽号，低 16 位是代次。以槽 3 的第 1 代为例，编码是 `0x00030001`，发送前转为网络字节序。`wr_id = 17` 仍只在 A 本地标识请求。示例限制在代次回绕之前，长期运行需另行约定回绕与重连规则。

1. B 预投接收 WR 并向 A 发放可用槽。发放时 B 保证没有旧 kernel 仍在使用该槽。B 的目的 MR 和接收通知资源分别准备。

2. A 在生产 kernel 之后、同一 CUDA 流记录事件。若源数据由多条流产生，先让记录事件的流等待所有相关流。CPU 等 `cudaEventSynchronize` 成功后再提交。这样不会在 kernel 刚启动时就让 HCA 读半成品。

3. A 投递带立即数的 signaled WRITE。A 收到成功发送 WC 后，可以复用对应非内联源区。B 收到成功接收 WC 后，核验 `IBV_WC_RECV_RDMA_WITH_IMM`、立即数有效标记、网络字节序、槽号与代次，并及时补接收资源。

4. 这条路径要求平台保证接收完成与对应的数据放置有序，使 B 可以开始第 9.3 节的可见性处理。若这一前提没有得到保证，不能仅凭立即数启动消费。若通知线程与提交 CUDA 的线程不同，做线程间同步。持有目标 CUDA 上下文的线程按下文检查可见性范围，再提交一个**新**的消费 kernel。不要让旧 kernel 一直无协议地读写这块区域。

5. B 确认消费 kernel 完成后，才经可靠控制通道归还该槽本代的 credit。A 核对代次再复用目的槽。只补 RQ 而提前归还数据槽，会让快发送端覆盖慢消费者。

如果坚持普通 WRITE，就必须另行建立有保证的就绪事件。一种思路是同一有序传输路径上的后续通知操作，为 B 提供明确的接收完成，并确认其对前面数据的排序范围。不能只在 A 看到本地 WC 后立即通过独立 TCP 通道发一个字节，便断言所有平台的远端 GPU 都已可读。

**走完槽 3 的一轮。** A 查回 `wr_id = 17` 的成功 WC 后可以填下一块源数据。B 收到 `0x00030001` 并完成下一节的可见性处理后，才让 GPU 读取槽 3。即使 A 的下一块源数据已经准备好，仍要等 B 读完并交还槽 3 第 1 代的 credit，才能发往槽 3 第 2 代。

### 9.3　CUDA 可见性究竟补哪一步

[NVIDIA 的同步说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#synchronization-and-memory-ordering)指出，和外部 DMA 并发运行的 GPU 工作可能看到旧值、局部更新或乱序。把这一现象完全归结为「某一级 L2 没有被刷掉」过于具体。应用真正能依赖的是设备、映射、顺序域、同步 API 及其作用域的组合。

先跟 B 的 CPU 走一遍。假设它已核验槽 3 第 1 代的接收完成，平台也满足第 9.2 节的放置顺序。接下来只有拥有这块显存的 CUDA 上下文要读。若设备的原生顺序已覆盖这个范围，就可以提交新的消费 kernel。若没有覆盖，但支持主机端 flush，就要先在正确的上下文中执行 flush 并确认成功。假如一开始还没有到达证据，提前执行 flush 不能替代等待第 1 代。

把这个判断推广到不同的读取者，先用表中前两行确定范围，再用后三行选择动作。

| 条件 | 行动 |
| - | - |
| 只要求拥有数据的 context 能读 | 所需范围取 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_OWNER` |
| 其他 CUDA 设备上下文也要观察 | 按实际需求取 `…TO_ALL_DEVICES`，同时检查访问权限 |
| `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WRITES_ORDERING` 已覆盖目标范围 | 显式 flush 在这个范围内是空操作，可省略 |
| 原生顺序不足，且 `…FLUSH_WRITES_OPTIONS` 支持 HOST | 以当前 context 为目标调用 `cuFlushGPUDirectRDMAWrites`，检查返回成功 |
| 原生顺序不足，也没有所选 flush 能力 | 改用平台明确支持的同步协议、库路径或主机中转，不能假设等待足够久就有保证 |

[CUDA 设备 API](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__DEVICE.html)还专门说明多个硬件路径可属于不同排序域。同时使用时，即使设备回报很强的原生范围，也要自行保证路径间顺序。flush 不负责等待尚未到达的未来消息。另一种可用手段是设备支持的 stream wait 加 `CU_STREAM_WAIT_VALUE_FLUSH`，其保证依赖写操作在等待条件满足前已确保到达设备，详见[枚举与先决条件](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-driver-api/group__CUDA__TYPES.html)。

传统注册路线涉及的 `CU_POINTER_ATTRIBUTE_SYNC_MEMOPS` 约束相关 CUDA 内存操作的同步行为，避免某些本来可能异步返回的路径与外部访问冲突。它不能通知远端，也不能使已在执行的消费 kernel 自动同步。类似地，GPU 生产者自己执行 fence 并不等于所有其他线程已经完成生产。要先把所需生产者纳入同步范围。

这一步结束后，回到第 9.2 节第 4 步提交消费 kernel。第 5 步要等这个 kernel 真正读完。flush 返回本身还不能归还 credit。

### 9.4　协议二，两个 GPU 用 NVSHMEM 的信号协作

现在保留第 7.3 节的原生 IBGDA 提交方式，把第 7.2 节的普通 NBI put 换成阻塞式 `nvshmem_putmem_signal`。A 以调用返回判断源区能否复用，B 则在常驻 kernel 中等待配套的信号。这里没有第 9.2 节的立即数，也不走 CPU 核验接收 WC 后启动新 kernel 的流程。在槽 3 的对称数据区 `dst` 之外，再分配两个独立、对齐且互不重叠的 64 位对称信号。B 本地的 `ready` 表示已交付的代次，A 本地的 `credit` 表示 B 已读完的代次。两者初值为 0，初始槽为空。每端各用一个一维 CTA 负责这个槽，从 `e = 1` 开始，代次不回绕。

注意这里的两个 CTA 分别在 A 和 B 上。第 7.4 节的甲、乙都在 A 上，竞争同一条 SQ。这里 A 和 B 各用一个 CTA，通过远端信号交接一个数据槽。每个 CTA 内只有块内线程 0 执行下列单线程通信调用，其余线程也要参加块内屏障。以 B 为例，第一道屏障让其他线程等线程 0 确认数据已交付，第二道让线程 0 等全体读完才归还槽位。两端之间靠 `ready` 和 `credit` 传递进度，`__syncthreads()` 只约束本块。

令 `e = 1` 对应第 17 块，`n = 128` 表示字节数。B 的 `ready` 按应用代次计数，A 的 `ready_head` 按 SQ 基本块计数，看到其中一个不能推出另一个的值。下面两段代码分别在 A、B 的常驻 kernel 中并发执行，各展示循环中的一轮。假设启动方式满足所用 NVSHMEM 同步接口的要求，两个 CTA 均可取得执行进度。反向回执用 [NVSHMEM 的信号更新操作](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)。省略初始化、异常和最终退出时的资源清理。

```cpp
// A 端生产 CTA。先等上一代读完，再生产本代数据。
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(credit, NVSHMEM_CMP_EQ, e - 1);
}
__syncthreads();
produce_my_part(src);
__syncthreads();
if (threadIdx.x == 0) {
    nvshmem_putmem_signal(dst, src, n, ready, e, NVSHMEM_SIGNAL_SET, pe_B);
}
__syncthreads();  // blocking put 已返回，其他生产线程也可复用源
```

B 的消费 CTA 可以先进入等待。它只在收到本代信号后开始读数据。

```cpp
// B 端消费 CTA
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(ready, NVSHMEM_CMP_EQ, e);
}
__syncthreads();
consume_my_part(dst);
__syncthreads();
if (threadIdx.x == 0) {
    nvshmemx_signal_op(credit, e, NVSHMEM_SIGNAL_SET, pe_A);
}
__syncthreads();
```

**手推前两代。** 第一轮 A 等 `credit == 0`，初始值正好满足。全 CTA 生产完成并同步后，线程 0 发出带信号的 put。B 的线程 0 等到 `ready == 1`，再让全 CTA 越过屏障读取。B 全体读完后才更新 A 的 `credit = 1`。于是 A 的第二轮能够通过 `credit == 1` 的等待。即使 A 在第一轮早已从 put 返回，B 尚未归还第 1 代时，第 2 代也不会覆盖槽 3。

示例为了便于验证，在开始生产下一块前就等 credit。上一轮阻塞式 put 已返回且全块已同步时，A 就可以用同一块 `src` 提前生产下一份结果，只需在再次写入 B 的槽 3 之前等到回执。若完全删掉回执，A 可能在 B 检查前就把 `ready` 从 `e` 推进到 `e + 1`，B 会一直等不到 `ready == e`。改等 `ready >= e` 能越过等待，却找不回已经被覆盖的字节。

[put-with-signal 契约](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)保证观察到该信号更新能证明**这一操作配套的目的数据**已经交付。先前独立 put 不自动囊括在内。v3.4.5-0 的一个 [IBGDA 快路径](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3107-L3186)依次准备 RDMA WRITE 和更新信号的原子 WQE，必要时补 NOP 形成完成点。信号在目标内存中，和写入接收 CQE 的 32 位 immediate 属于不同协议。即使只调用一次函数，也未必只消耗一个 WQEBB。

| NVSHMEM 操作 | 调用者拿到的保证 | 常见误读 |
| - | - | - |
| blocking put 返回 | 调用者可复用源 | 认为目的用户已经读完 |
| `put_nbi` 返回 | 已发起非阻塞操作 | 立即覆盖源，忽略后续 quiet |
| `fence` | 对相同目标 PE 的受约束操作建立交付顺序 | 当成所有 PE 和线程全局完成 |
| `quiet` | 等待契约覆盖的先前操作完成 | 当成目标 PE 收到通知或已消费 |
| `signal_wait_until` 满足 | 根据对应信号协议解释交付 | 把任意普通轮询都当成同等的同步 |

[传输调用](https://docs.nvidia.com/nvshmem/api/latest/gen/api/rma.html) · [fence 与 quiet](https://docs.nvidia.com/nvshmem/api/latest/gen/api/ordering.html) · [等待与测试](https://docs.nvidia.com/nvshmem/api/latest/gen/api/sync.html) · [CUDA 交互](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)

若把示例换成 NBI，由发起端在复用源前完成相应 quiet，再向其他复用线程发布。多 CTA 生产要另建跨块同步，如拆成有依赖的 kernel 或使用满足条件的协作启动。若所有驻留线程块都在等待尚未调度的通知块，程序会死锁。按 NVSHMEM 对设备端同步和启动方式的约束设计进度，不能指望 `volatile`、忙等或另一个 CPU 线程上的 quiet 自动补足这些关系。

### 9.5　同一块数据，三种许可分别由谁给出？

| A 或 B 接下来要做的事 | CPU 提交、带立即数的 WRITE | 原生 IBGDA 上的 NVSHMEM 信号协议 |
| - | - | - |
| A 复用本地源 | A 看到覆盖该非内联请求的成功 WC | 阻塞 put 返回并同步相关线程，或 NBI 完成相应 quiet |
| B 读取槽 3 | B 的 CPU 核验接收 WC 和代次，满足可见性条件后提交消费 kernel | B 的 GPU 按库契约等到本次 ready，再同步消费线程 |
| A 覆盖槽 3 | A 收到 B 消费结束后发回的本代回执 | A 的 GPU 等到对应代次的 credit |

开头第三问的关键是最后两行之间还有一次真实的消费。即使通知已经可见、接收 WR 已经补好、A 的发送队列也已回收，B 仍可能正在计算。两套协议都把覆盖许可放在消费结束之后。接下来统计成本时，先数两者都要做的数据搬运，再把各自需要的通知和回执加回去。

## 10　把所有改变放回同一条 WRITE

先把第 9 节额外引入的通知和回执放在一旁，恢复第 1.3 节的 128 B 普通 WRITE，采用非内联和普通门铃。第 10.1 节逐项对照不同实现由谁做、在哪里做。第 10.2 节据此数出逻辑访问，再把目标可读和槽位回收需要的操作加回来。

### 10.1　逐环节对照

H2RH 列是主存基准，另外三列都让网卡直达两端显存。IBGDA 取第 7.1 节的原生配置。①～⑩ 覆盖从准备资源到观察发送完成的各项工作，⑪～⑫ 是第 9.5 节的应用条件。**行号只用于跨列比较。** 例如 ⑧ 的确认和 ⑨ 的目标放置可以重叠，⑩ 和 ⑪ 也没有固定的先后。

| 阶段 | H2RH | CPU 提交 D2RD | GPU 请求，IBRC 代理 | 原生 IBGDA |
| - | - | - | - | - |
| ① 创建长期资源 | CPU 建 PD、QP、CQ、UAR | 同左，加 GPU 运行时 | 加共享请求环与代理线程 | 加设备队列、GPU 可访问的 UAR 与元数据 |
| ② 内存注册 | 两端主机页与 DMA 映射 | 两端各自导出或注册显存 | 同直接 D2RD | 同直接 D2RD，另建显存队列映射 |
| ③ 源就绪 | CPU 生产者同步 | CPU 等 GPU 事件 | GPU 同步后发布请求 | GPU 同步后准备硬件请求 |
| ④ 谁写 WQE | 用户态 provider | 用户态 provider | CPU 解析软件请求再经 provider | GPU 分配槽、查表、填段 |
| ⑤ 谁发布 | CPU DBR、MMIO | 同左 | 代理侧 CPU DBR、MMIO | GPU 连续前缀、DBR、MMIO |
| ⑥ HCA 从哪取 WQE | 主存 SQ | 主存 SQ | 主存 SQ | 显存 SQ |
| ⑦ 源鉴权与载荷 | 本地 lkey → 主存 DMA 读 | lkey → 显存 P2P 读 | 同左 | 同左 |
| ⑧ 网络 | RC 分包、PSN、ACK 和重试 | 同一类 RC WRITE | 同左 | 同左 |
| ⑨ B 端鉴权与放置 | rkey → 主存 DMA 写 | rkey → 显存 P2P 写 | 同左 | 同左 |
| ⑩ 谁处理 A 完成 | CPU 读主存 CQ | 同左 | CPU 处理，按需通知 GPU | GPU 查完成进度与回收 |
| ⑪ B 何时可读 | 目标协议与主机内存序 | 目标协议和 GPU 可见性 | 依所用库的通知及同步 | 同样需要目标协议 |
| ⑫ 何时能覆盖 B | 消费后归还槽位 | 同左 | 同左 | 同左 |

以 CPU 提交 D2RD 为参照。若 A 端改用主存，⑦ 变成主存读，得到 H2RD。若仅 B 端改用主存，⑨ 变成主存写，得到 D2RH。相应端的注册与生产或消费同步也跟着改变。再看控制分工，预制请求把第 ④ 步提前，在第 ⑤ 步由 GPU 侧触发，第 ⑩ 步按该实现的等待与回收机制判断。CPU 辅助 IBGDA 在第 ⑤ 步拆成 GPU 发布索引、CPU 代写门铃。GPUNetIO 的低层 API 允许显式安排第 ④、⑤、⑩ 步。GDRCopy 是 CPU 访问显存的可选方法，可能服务于这些步骤中的某个控制字段，无法单独填满一列。

### 10.2　为 128 B 写一份总线明细

从上表选取三列，分别对应第 4.2、5.4、7.3 节的时序图。先比较前两列，观察载荷读写的去向，再比较后两列，观察 WQE、门铃和完成进度的去向。假设请求单独执行、无预取、需观察成功完成。每行只数逻辑访问，硬件事务可能拆分、合并或命中缓存。

| 对象 | CPU 提交 H2RH | CPU 提交 D2RD | GPU 原生 IBGDA |
| - | - | - | - |
| WQE 与 DBR 写入 | CPU 写主机内存 | CPU 写主机内存 | GPU 写本地显存 |
| 设备通知 | CPU 向 NIC 写门铃 | 同左 | GPU 向 NIC 发 P2P MMIO 写 |
| 描述符获取 | HCA 读主存处的描述符 | 同左 | HCA P2P 读显存处的描述符 |
| 128 B 源数据 | HCA 读主存的两段 | HCA P2P 读 GPU 数据，分段依实际映射 | 与前列相同 |
| 128 B 目标数据 | B HCA 写主存 | B HCA P2P 写显存 | 与前列相同 |
| A 完成进度 | HCA 写主存 CQ，CPU 读 | 同左 | HCA 写显存 CQ，GPU 读 |

以 H2RH 列为起点，分别做三次独立对照。inline 删除独立源 DMA 读，增加描述符长度。BlueFlame 可省相应的描述符 DMA 获取，增加门铃方向写入的字节。双端 staging 在 H2RH 列前后各加一次 128 B 拷贝，外加拷贝完成与控制交接。**不要把 CPU 写主存 DBR 自动记成一笔 PCIe MMIO**，也不要把网络单包当成 PCIe 单个事务。

**若计时终点是 B 可读或槽位回收，还要追加哪些动作？** 第 9.2 节在同一条 WRITE 中加入立即数，另有 B 的 RQ 资源消耗、接收完成、可见性处理与回执。第 9.4 节要加入就绪信号更新、目标等待和反向 credit。具体 IBGDA 分支还可能多出原子或 NOP 描述符。第 4.1 节的「一条 WQE、一次本地成功 WC」不能直接套在这整个问答过程上。

## 11　性能预测，先选计时终点

同一条 WRITE，A 的接口已经返回时，B 可能还不能读。先选定起点和终点，估算单条请求要等多久。再放开单条在途的限制，判断哪种资源会先限制吞吐。最后把通信放回计算迭代，检查提前发出数据能否缩短整轮时间。

### 11.1　四个终点各自能回答什么问题

用同一个起点 t₀，表示 A 已完成本块数据生产。第 9.5 节的三个许可分别给出后三个终点。再加上最容易测到的接口返回，一共得到四个指标。把消费者从「已经具备读取条件」到「实际获得调度」的等待单列，避免把调度时间当成内存可见性延迟。

| 从 t₀ 计到 | 可观察的结束事件 | 这个时间没有保证什么 |
| - | - | - |
| 发起接口返回 | 选定的 post 或 put 调用返回 | 对代理可能只到软件入队，网卡尚未得到请求 |
| A 的源区可复用 | 原始 verbs 成功 WC 或相应库的复用条件成立 | B 的消费者已取得数据 |
| B 具备读取条件 | 本代有序通知已被观察，目标可见性和必要的线程同步已满足 | GPU 消费者已经被调度并执行完 |
| A 重新取得目标槽 | A 观察到 B 返回本代 credit | 下一代数据本身已生产完成 |

这四个时间是从同一起点计量的候选指标，不能相加。例如第 9.4 节的阻塞调用返回时，调用者同时拿到前两项。若其他线程也要复用这块源内存，还需向它们传递这一进度。

以第 9.2 节带立即数、CPU 提交且只允许一条在途的 128 B 请求为例。下面四个指标共用起点，「共同前段」是计算后面三个指标的中间量。每项只计无法被其他阶段隐藏的时间。提交返回由 CPU 在调用前后直接打点，不假定网卡一定等函数返回才开始执行。

```text
提交返回 ≈ t₀ 到调用入口的等待 + 该次 post 调用耗时
共同前段 ≈ 生产者交接 + 排队 + 请求准备 + 发布 + WQE 获取
          + 首段源数据读取 + 首包传输与响应端接收
本地完成 ≈ 共同前段 + 等待覆盖本次请求的确认 + 本地 CQ 更新和观察
远端可用 ≈ 共同前段 + 余下数据放置与有序通知 + 可见性处理与必要同步
槽位回收 ≈ 远端可用 + 消费者调度等待 + 消费时间 + 反向 credit 延迟
```

换成第 6.2 节的预制请求，t₀ 之前已经完成的构造时间应从本次等待中扣除。换成第 6.3 节的代理，GPU 调用返回后尚待 CPU 处理的部分仍属于交付时间。换成第 7.3 节的路径，GPU 预留、等待连续前缀和敲铃都可能落在关键路径上。

这是依赖分解，并没有规定本地完成一定早于远端可用。一条长消息按块流水后，源读、网络、目标写大量重叠，不能把三次「总长度除以带宽」直接相加。只有完全串行的 staging 才近似在核心传输前后顺次加 D2H 和 H2D。

### 11.2　吞吐量的上界，为什么小消息最吃提交率

从一条请求的等待时间转向稳态吞吐。下面允许多条独立请求并发。令 n 为每个独立网络请求的有效字节，R 为整条控制路径能够持续驱动的请求数每秒，W 为最多在途请求数，T 为实际限制该窗口回收的平均时间。Bsrc、Bnet、Bdst 分别为可持续源读、网络净载荷和目标写带宽。简化上界为

```text
B有效 ≤ min(Bsrc, Bnet, Bdst, n × R, n × W / T)
```

若通知与回收另有上限，还要对每个受限资源分别取最小值。若一条逻辑 put 拆成四个网络请求，R 用硬件请求率时必须相应换算。若多个线程合并成一条网络请求，也要反向换算。这个不等式适合排除不可能的目标，没有包含拥塞、共享链路、缓存失效和尾部排队。

例如 A 的 SQ 最多容纳 128 条这样的请求，B 却只给一个可写槽。若必须等 B 消费后才能发下一条，则业务窗口 W 只有 1，T 应取到 credit 返回的时间。若 B 有很多空闲槽而先耗尽 SQ，限制发送的才是本地发送资源回收。对两种窗口应分别计算上界，取更小者。

**手算一次窗口需求。** 另设 200 Gb/s 链路，忽略协议开销，目标有效带宽取 25 GB/s。先不限制槽数和 SQ 深度，反过来求达到该目标需要的请求率和最小窗口。设回收时间 T 为 5 μs，按 `所需请求率 = 25 × 10⁹ / n`、`最小窗口 = ⌈所需请求率 × T⌉` 计算，取整前用未舍入的请求率。

| n | 所需请求率 | 所需最小在途数 |
| - | - | - |
| 128 B | 195.31 M/s | 977 |
| 512 B | 48.83 M/s | 245 |
| 2 KiB | 12.21 M/s | 62 |
| 10 KiB | 2.44 M/s | 13 |
| 16 KiB | 1.53 M/s | 8 |

若代理只能持续处理 4 M 请求/s，128 B 的有效吞吐即使无其他瓶颈也只有 0.512 GB/s。10 KiB 时同样的请求率理论上可供应 40.96 GB/s，已超过 25 GB/s 的裸链路上限。第 4.1 节里这两个尺寸都只有一条 WR，差异来自每次提交可携带的有效字节数。此时再把提交率翻倍不一定改变带宽。反过来，如果算法每发一条就必须等 B 返回，W 接近 1，增配 64 条队列也不会凭空产生 64 份独立工作。

对 PCIe 非 posted 读还可以独立使用同一思路。若最多有 F 字节读请求在途，平均读返回时间为 τ，则带宽受 F/τ 限制。较长拓扑、较少可用读标签或较小有效读块都可能让 D2RH 比 H2RD 更早遇到上限。这个模型提出候选原因，不能仅凭方向差就锁定某一硬件结构。

### 11.3　每条技术路线能消掉什么成本

| 路线 | 最可能获益的条件 | 为什么可能更慢 | 区分原因的观察 |
| - | - | - | - |
| staging | 直连不可用、P2P 读弱、长块可流水 | 额外拷贝、同步和主存流量 | 比较不分块与双缓冲，观察 D2H/H2D 是否暴露 |
| CPU 提交的 GDR | 载荷已在 GPU，大块且 CPU 已掌握目标 | 等 GPU 事件、CPU 调度、源端 P2P 读 | 先测 H2RD 和 D2RH，隔离方向 |
| 预制后触发 | 地址和长度稳定，数据就绪时间不可预测 | 模板准备、复用以及多个流共队列的等待 | 固定路由和动态路由分别测 |
| IBRC 代理 | 独立请求少，CPU 有空闲核，短请求依赖强 | 高并发代理排队、CPU 抢占或降频 | 记录代理核利用率、频率、环积压和长尾 |
| CPU 辅助 IBGDA | GPU 可填队列但不能写 UAR，许多 WQE 可合批 | GPU 仍需维护队列，CPU 仍须发现进度 | 记录索引发布到真实门铃的间隔 |
| 原生 IBGDA | GPU 动态决定，大量独立小消息，代理已饱和 | 单线程建 WQE、锁、屏障、P2P 取 WQE、轮询占 SM | 分别扫并发、QP、批次和 quiet 频率 |
| GPUNetIO GDAKI | 能针对线程或 warp 定制队列、完成和合批范围 | 共享保护、等待或不合适的 handler 增加开销 | 对齐同一操作语义，明确控制缓冲与门铃方式 |
| GDRCopy 辅助 | 高频、短小、可长期映射的 CPU 控制访问 | CPU 读显存慢，映射成本或同步占主导 | 分开测映射、稳态写和稳态读 |

**计算通信重叠要按整个迭代计时。** 假设计算单跑 40 μs，代理通信单跑 20 μs，二者理想重叠时总时间约 40 μs。将通信移入 GPU 后即使通信缩到 12 μs，若计算因 SM、寄存器、内存带宽争用变成 47 μs，总时间也可能增加。反过来，GPU 能在每个小块就绪时提早发出，哪怕单条请求较慢，也可能缩短末尾等待。此例是反事实算例，实际要同时记录计算独跑、通信独跑、并行运行和最后一个消费者完成的时间。

## 12　用公开实验检验五个性能问题

第 11 节用同一模型推演不同路径。下面换成公开实测，先看每组实验究竟改了什么、量到了哪一步。只在同组内比较，避免把不同硬件、消息语义或计时终点的结果直接相减。GB/s 为十进制，MiB/s 为二进制。

第 12.1～12.3 节依次看 inline、单端显存访问和双端暂存。第 12.4～12.5 节分别考察小消息吞吐和单条延迟与并发吞吐的关系。第五个问题另引一项独立研究复核，第 12.6 节再把结论带回第 17 块。

### 12.1　主机 WRITE，inline 的分界能被看见吗

[AMD EPYC 9006 HPC Tuning Guide，文档 73207，§7.6 表 7-5～7-7](https://docs.amd.com/api/khub/documents/dmYspIYnfq3hd3wjwSMJmw/content#page=43)。两节点、ConnectX-7、NDR 400 Gb/s、PCIe 5.0 ×16、MTU 4096，绑核，10000 次。带宽是单向双 QP 的 `ib_write_bw`，时延是另跑的 `ib_write_lat`，以往返的一半报告。

| 消息 | 平均带宽 MiB/s | 平均 RTT/2，μs |
| - | - | - |
| 8 B | 31.25 | 1.35 |
| 128 B | 498.62 | 1.42 |
| 256 B | 995.54 | 1.95 |
| 4 KiB | 18013.19 | 2.12 |
| 16 KiB | 46967.84 | 2.49 |
| 1 MiB | 47089.55 | 24.02 |

本次延迟测试报告的 inline 上限是 220 B。128 B 到 256 B 的台阶与开始另读源载荷相符。带宽在 16 KiB 左右已接近平台上限。两列来自不同运行，不能把某一行相乘反推真实在途数。这也说明本文第 3 节刻意关闭 inline 很重要，否则 128 B 基准可能根本没走想分析的 lkey 取数分支。

### 12.2　只替换一端，能定位瓶颈在哪边吗

[NVIDIA，Benchmarking GPUDirect RDMA on Modern Server Platforms，表 1 与图 9～11](https://developer.nvidia.com/blog/benchmarking-gpudirect-rdma-on-modern-server-platforms/)。历史平台，Tesla K40 级 GPU、FDR IB，含双轨带宽实验。下表是作者汇总的最好结果，单位 GB/s。

| 路径 | H2RH | H2RD | D2RH | D2RD |
| - | - | - | - | - |
| Ivy Bridge | 12.3 | 9.8 | 3.7 | 3.7 |
| PCIe switch，PLX | 12.3 | 11.6 | 7.0 | 7.0 |

如何读第二行？只把 B 换成 GPU，12.3 降到 11.6。只把 A 换成 GPU，降到 7.0。两端都换仍是 7.0。这个模式符合发送侧 peer read 先到上限的解释。它不证明每代 GPU 都有相同比例，也不能据此推出换门铃会把 7.0 提到 11.6。换门铃没有直接增加源读的在途字节数。

### 12.3　消除两端中转能带来多少收益

[Bruel 等，IEEE Computer，2024 年 1 月，第 141 页图 6](https://frachtenberg.org/eitan/pubs/papers/bruel24%3Apredicting.pdf#page=6)。A100 跨节点，200 Gb/s InfiniBand，PCIe 4.0 ×16，Open MPI 4.1.1 和 OSU 点对点测试。作者报告直接 GPU 路径的带宽约为主机中转的 1.2～3 倍，峰值约 24 GB/s。小于 8 MB 的测试中，中转与直接路径的时延比约为 1.2～5，大于 16 MB 时延趋近。

这组数据证明该 MPI 栈里省掉暂存会改变端到端表现。它包含通信库协议、拷贝调度与同步，无法单独测出一条裸 WRITE 节省的 PCIe 纳秒数。大块时延趋近也符合分块和流水可隐藏部分额外开销的模型，具体贡献仍需分段测量。

### 12.4　绕开代理，小消息更容易填满链路吗

[NVIDIA，2022，NVSHMEM 与 GPUDirect Async，图 3～5](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。测试环境为四台 DGX-A100，ConnectX-6、200 Gb/s IB、Quantum HDR。点对点带宽实验用不同节点的两个 PE，按 CTA 分配 QP。这里增加 CTA 会改变可用的并行队列资源。第 7.4 节则固定一条 SQ 让多个 CTA 共享，不能用下面的数字直接估算那把提交锁的成本。

- `shmem_put_bw` 每 CTA 一个通信线程。IBRC 在至少 4 个 CTA、16 KiB 时能达到峰值，IBGDA 在 64 个 CTA、2 KiB 时即可达到峰值。小于 1 KiB 的 block put 吞吐最高相差 9.5 倍。这是各自扩展并发的结果。

- `shmem_p_bw` 换成每 CTA 1024 个线程，每次提交 8 B 标量。IBRC 约 1.7 MOPS，IBGDA 未合并时最高约 180 MOPS。满足 warp 内连续地址等合并条件后，逻辑操作率可接近 2000 MOPS。多个逻辑操作共用网络请求，不能将它解读为网卡每秒处理 20 亿条独立 WRITE。

**用同样的 256 B 算两种合并。** 假设一个 warp 的 32 个线程各写 8 B。若各自生成一条 WRITE，共用一次门铃，就有 32 次逻辑写、32 条 WRITE、1 次门铃。若目的地和地址布局等条件允许库把相邻写入合成一条 256 B WRITE，且这批单独敲铃，就有 32 次逻辑写、1 条 WRITE、1 次门铃。因此 2000 MOPS 的 8 B 逻辑写对应约 16 GB/s 的载荷。只有假设每次都恰好 32 合 1，才可换算成约 62.5 M 条 WRITE/s。后一个数字是算例，实际合并宽度要看实现。把计数代入第 11.2 节的公式时，第一种方案的每请求字节数是 8，第二种是 256，速率 R 都要按每秒的网络请求数算。

这组实验支持「代理提交率可能限制小包吞吐」的预测。合并多个 WQE 的门铃减少的是通知次数，合并连续标量写还改变了每条网络请求承载的字节数。两者对第 11.2 节公式中的 R 和 n 有不同影响。实验没有回答每条消息都要等对端回复时谁更快。

### 12.5　同一平台，单条慢与吞吐高能否同时成立

[GPU-Initiated Communication: Dissecting Down to the Bone，预印本，表 2、3、5 与图 8](https://arxiv.org/abs/2610.01380)。取 P-IB 平台，H200、ConnectX-7、200 Gb/s IB，选与 GPU 共 PCIe switch 的 NIC。单操作测试固定一对节点，一个 GPU 线程发 8 B，最多一条在途，报告三次独立进程运行的 p50。NVSHMEM 公共 IBGDA 路径采用每个 peer 两条 RC QP。

| 路径 | GPU 发起调用耗时，μs | put 加相应完成等待，μs | 收到远端回答的 RTT，μs |
| - | - | - | - |
| NVSHMEM IBRC | 0.99 | 6.40 | 11.07 |
| NVSHMEM IBGDA 公共接口 | 5.31 | 11.10 | 21.50 |
| NCCL GIN GDAKI，inline | 1.60 | 6.02 | 10.50 |

要先解释表头。第一项计时从 GPU 调用开始。代理路径只量到软件请求发布，CPU 后续建 WQE 还没计入。第二项计时按各库完成例程结束。第三项计时采用单独的问答协议，NVSHMEM 用 put-with-signal，GIN 有自己的信号语义。在这组 NVSHMEM 单请求实验中，即使计入完成等待，IBRC 的 6.40 μs 仍短于 IBGDA 的 11.10 μs。单凭「少一次 CPU 交接」不能确定胜负。

同一研究改为并发流水线，用 24.8 GB/s 的 90% 作门槛。IBGDA 在 512 B 首次达到，IBRC 预热后是 7 KiB，冷态是 32 KiB。这里的冷暖包括代理 CPU 运行状态。另一个 8 B inline 的消息率实验中，NVSHMEM 3.7.2 采用每 CTA 256 线程、每门铃 32 个 WQE，从 1 QP 和 1 SM 的 25.2 Mmsg/s 扩到 16 QP 和 16 SM 的 250 Mmsg/s。这些点改变了并行资源，不应当作免费加速。预印本数据宜等待独立复现。

**独立交叉检查。** [GPU-Initiated Networking for NCCL，表 III、§V-A、图 4](https://arxiv.org/pdf/2511.15076#page=10) 在 EOS 的两块 H100 上测试 put-with-signal ping-pong，节点配置 8×400 Gb/s 计算网络，NVSHMEM 3.4.5、NCCL 2.28。4～128 B 的 RTT 分别为 IBRC 16.0 μs、IBGDA 24.3 μs、GIN Proxy 18.0 μs、GIN GDAKI 16.7 μs。一个库内代理较快，另一个库内直接提交较快，进一步说明运行时实现与完成范围必须进入性能模型。节点总端口配置没有证明一个小消息动用了八条链路。

### 12.6　哪些判断可以带回这次 128 B 写入？

若每发一块就等 B 回执，先比较同一协议的问答时间。第 12.5 节说明直接提交并不保证这个时间更短。若有大量独立块和目标槽，第 12.4～12.5 节则支持优先检查提交率和在途窗口。两种结论可以同时成立。

要为自己的机器选路径，还缺四项测量。预制请求能节省多少就绪后的等待？改由 CPU 代敲门铃要付出多少代价？采用 CPU 辅助时，把共享索引放在显存或主存有什么差别？这三项分别对应第 13.2 节第二轮的三组配对。第四项是整轮计算能否提前结束，要在第三轮回到真实负载上测。

## 13　如何用最少的源码和测量验证整条路径

准备在自己的机器上回答这四个问题时，先别急着计时。同一段 `put` 可能选到不同后端。第 13.1 节先沿四组字段确认实际路径，第 13.2 节再安排对照。测量和预期不符时，用第 13.3 节的反例区分可能的原因。

### 13.1　沿四组字段确认实际路径

| 字段与示例值 | 从哪里开始 | 到哪里停 | 读完应能解释 |
| - | - | - | - |
| A 的源地址 | 第 3.1 节主存 `s.addr = 0x400FC0`，第 7.2 节换用源显存地址 | [用户态 provider 填段](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1152) 与 [GPU 填段](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705) | 哪些字段最终交给 HCA，何时根本没有外部源地址 |
| B 的目标地址 | 主存 `remote_addr = 0x801080`，对称堆例为 `0x90001080` | [RC RADDR](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L888-L896) 和协议 RETH | 为什么 A 能写 B，却无需获知 B 的物理页 |
| 连续就绪末端 102 | [GPU submit](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1652-L1696) | GPU 直接写 UAR，或 [CPU 代理读取进度](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492) | 为什么原子加不能替代发布，为什么 handler 改变最后一跳 |
| 块 17、槽 3、代次 e | `wr_id`、立即数 `0x00030001`、ready 与 credit | [本地完成处理](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) 或 B 的等待 | 哪些信息只留在本地，哪一个允许读，哪一个允许覆盖 |

前两行追踪同一用途的字段。主存和显存各用自己的地址与 key，不要在 GPU 代码里搜索主存例子的地址常量。后两行追踪队列进度和应用身份，先问「哪个对象被写入，下一次是谁读它」。例如 `qp->tx_wq.bf` 是一个指针，先看初始化时它指向 UAR 还是共享槽，再看写入的值。只沿变量名猜硬件角色，容易把辅助模式认成 GPU 直接门铃。

### 13.2　用三轮对照区分载荷、提交和迭代成本

**第一轮，分开测网卡访问和应用搬运。** 固定双机、NIC、端口、CPU 亲和性、路径 MTU 和 CPU 提交。先用预先填好的缓冲区，分别把 H2RH 与 D2RH、H2RH 与 H2RD 对比，再测 D2RD，观察两端叠加的效果。随后固定两端 GPU 生产和消费，比较双端暂存与直接 D2RD，从同一生产完成事件量到 B 可读。前一组测网卡读写，后一组包含拷贝和必要的同步。尽可能统一非内联、单 SGE、CQ moderation、队列深度、消息尺寸和在途数。先验证注册和远端正确性，再比较 8 B、128 B、512 B、2 KiB、10 KiB、16 KiB、1 MiB。检查 [perftest](https://github.com/linux-rdma/perftest) 所用版本、编译时 CUDA 支持和接收端配置，不能仅凭命令名称判断两端缓冲类型。

**第二轮，比较提交路径。** 保持直接 D2RD 和相同的数据交付要求。比较 CPU verbs、IBRC、IBGDA 直接门铃、可用时的辅助门铃及 GPUNetIO。先做单线程、单在途、每次完成等待，再逐步增加在途、CTA、QP，每次扫描只调一个参数，其余固定。若系统不支持某种模式，将该格记为不可用，禁止把自动回退后的结果贴上原生标签。逐请求 quiet 和批量 quiet 分开报告。跨库比较先给出整条路径的差异，不能直接归给某个门铃动作。

要验证第 7.4～7.5 节，先固定一条 QP、每个 CTA 只用一个通信线程，给每个请求不同的远端槽。先比较一个和多个 CTA，再固定 CTA 数调整批阈值。若能插桩，分别记录取号到可写、填好到接上连续前缀、等提交锁、等回收的时间，以及实际门铃次数。若减少门铃后吞吐仍无变化，先查生产者是否在等前一段就绪或等旧槽回收。IBRC 对照组另测软件环占用与代理处理率。单凭总耗时无法分辨这几种等待。

接着按第 12.6 节前三问的顺序做配对。硬件或软件不支持时保留空项，不把不同系统的差值算作某个动作的成本。

- **配对一，预制和即时构造。** 固定目的与地址，在支持的平台上比较 CPU 即时提交和 GPU 触发预制 WQE。分别报告准备总成本、复用次数以及从数据就绪到目标可读的时间。这组测量同时改变构造时间和触发者。动态路由另测模板能否覆盖。

- **配对二，谁写门铃。** 让 GPU 生成相同的 WQE，尽量保持相同 SQ、CQ 位置、QP 数量与批大小。只切换直接门铃和 CPU 辅助。若切换时 DBR 位置等也随之变化，就把结果标成两条完整发布路径的差异。

- **配对三，索引放在哪里。** 两组都用 CPU 辅助，比较 `cpu` 与 `cpu_host_memory`。前者让 CPU 经 GDRCopy 读显存，后者让 GPU 发布到主存。记录 CPU 核的忙等时间与发布到敲铃的间隔，测得的是 GPU 发布与 CPU 读取的合计差异，不能据此单独给 GDRCopy 的一次读取定价。

**第三轮，回答第 12.6 节第四问。** 对同一套计算分别使用第二轮选出的提交路径，先固定发送策略，测整轮完成时间。然后固定提交路径，再改变发送策略。例如每个专家收到若干路由块才能开始计算。保留真实目的分布、热专家倾斜和末块到达时间。比较每块就绪即发、每个目的聚合后再发、固定大小微批三种策略。分别测计算独跑、通信独跑和两者并行。并行时记录第一个块可用、最后一个必需块可用、整轮计算完成的时间。用并行时的计算耗时与独跑值比较，检查 GPU 资源争用是否抵消了通信收益。最繁忙的目标或最后一块可能比平均带宽更能决定迭代延迟。

每轮都应记录硬件和软件版本、拓扑与 GPU/NIC 配对、实际 transport 与 handler、注册方式、控制缓冲位置、生产与消费协议、CPU 频率和核占用、GPU SM 使用及在途窗口。区分首次注册、热态与闲置后恢复。报告 p50、p99、有效 GB/s、逻辑操作率及可获得的硬件消息计数。单向跨机器时间戳要先校准时钟，否则使用本地计时的问答，并明确 RTT/2 依赖对称性。

**正确性判据。** 每一代写入槽号、代次、分块编号和确定性的字节模式。B 在约定的可读事件后校验完整内容，随机延迟消费，并让发送速度超过消费速度一段时间。测试要覆盖跨页、跨 MTU、队列回绕与尾批。仅检查最后一个字节，可能漏掉前半段仍属于旧一代的错误。出现 WC 错误、代次错误或校验不一致时，先停用该轮性能结果。

### 13.3　怎样用反例推翻一个初步诊断

| 现象 | 首先怀疑 | 下一项最有区分力的对照 |
| - | - | - |
| D2RH 与 D2RD 同慢，H2RD 接近主机基准 | 源端 P2P 读受限 | 先核实直连，固定读并发更换 A 的 GPU/NIC 配对，再固定配对改变读并发 |
| 直接门铃提高小包消息率，大包无变化 | 控制提交率上限移走 | 增大消息、检查线速及每秒门铃数 |
| GPU 发起后单条更慢，多条更快 | 单线程建队列和等待成本较高，能靠并发摊薄 | 控制相同完成范围，逐步放大 W，再扫 QP 数 |
| A 已成功，B 偶见半新半旧 | 通知与数据无序、消费可见性或过早复用 | 单 QP、单写路径、每槽一代、明确同步后再启动新 kernel |
| CPU 仍忙但 GPU 确实写 WQE | 辅助门铃或其他运行时线程 | 看 CPU 栈是否读取完整请求、只更新索引，或只处理管理事务 |
| 通信基准变快，推理迭代反而慢 | GPU 资源争用或末块延迟 | 对比计算独跑与重叠时长，画每个目标最后一块的到达时间 |

### 13.4　结论的适用边界

能从公开代码确认的是提交对象、字段、内存注册路径、发布操作和软件如何观察完成。本文没有证据给出特定 ConnectX 对某次 WQE 的确切缓存命中、实际 DMA 读笔数、内部鉴权与翻译的微观先后、特定 GPU 每级缓存的失效时刻。实际环境是否选择了某条路径，需要运行时日志、正确性测试和计数器。第 12 节的数字是有条件的参照，不构成对另一台机器的速度承诺。

### 13.5　回到开头，B 什么时候能用这 128 B？

假设 A 算出第 17 块应写入 B 的槽 3。两端已注册显存并支持相应的 P2P 读写，因而业务字节可以绕过主机暂存区。再假设第 9.4 节的带信号调用选中第 7.3 节的原生 IBGDA 后端。A 的 GPU 取出 B 的地址和 rkey，填好描述符，等连续的队列位置可以安全发布后直接写门铃。A 的网卡取数，B 的网卡把数据写到槽 3。

A 的阻塞调用返回后，生产线程同步并取得复用源区的许可。在 B 端，等待线程通过信号等待接口观察到 `ready == 1`，同块线程同步后读这 128 B。B 全体读完，才给 A 返回 `credit = 1`。至此 A 才能向同一槽发第 2 代。若实测发现写门铃的是 CPU，就回查它接收的是完整软件请求还是一个队列索引。这个发现改变了对提交路径的判断，单凭它还不能否定显存直达，也不能放宽 B 的读取条件。

回看开头，显存注册和拓扑解释了网卡能否直达，队列和门铃的写入者说明了谁提交，`ready` 与 `credit` 则分别回答何时可读和何时可覆盖。换到另一套互连时，要重新取得支持这三个判断的证据。

## 14　TODO　把同一条 WRITE 迁移到华为 UB 体系

这里保留第 17 块从 A 到 B 的任务，先不假设 UB 有与 ConnectX 一一对应的硬件对象。表中前三行拆解载荷寻址、权限与可达性，第四行追踪提交者，第五行检查消费条件，最后一行另列性能验证。

| 沿用的问题 | 要找的 UB 证据 | 能否定错误类比的最小观察 |
| - | - | - |
| 谁定位队列，谁解释源字节 | 建队列时的上下文字段、源 SGE、Segment 注册与实际 provider 填写 | 改变一个本地段描述，检查哪一处硬件可见字段真实变化 |
| 远端地址和权限从何而来 | 导入对象、事务字段、目标保护与翻译规则 | 保持地址不变，比较授权描述或访问类型的变化 |
| 加速器内存如何供通信引擎访问 | 实际设备、驱动注册与映射 API、可达性和拓扑 | 先验证设备内存可直接作为载荷，再独立验证设备能否访问门铃 |
| 加速器能控制到哪一步 | 请求队列、完成队列、发布机制及 CPU 进度线程 | 区分软件代理、代敲门铃、预制触发和设备动态提交 |
| 完成以后谁能读 | 本地完成、目标通知、设备可见性与内存序规范 | 代次协议下延迟消费、跨队列和回绕测试 |
| 性能收益来自哪里 | 同任务、同计时边界的分层对照 | 分别对照载荷位置、提交者、并发窗口与目标通知，记录随之改变的其他条件 |

下一轮先沿用第 4.1 节的两种消息长度，分别查明 UB 实际采用的翻译粒度、分包边界和完成单位，再尝试复现第 9.4 节演示的两代槽位交接。凡是没有规范、源码或设备测量支持的步骤，先标为待验证。

## 全文 Markdown 源码

```markdown
# 从主机 RDMA 到 GPU 自主发起通信：追踪一次跨节点 RC WRITE

**研究范围**　Linux · NVIDIA 独立 GPU · PCIe · ConnectX / mlx5 · 双机 InfiniBand RC · 2026-12-17

A 的 GPU 刚算出第 17 个数据块，共 128 B。按这轮计算的路由，它应写进 B 的槽 3，供 B 的 GPU 继续计算。我们先从结果倒推一次通信必须回答的三个问题。

1. A 的网卡能否直接读这 128 字节，B 的网卡能否直接把它写进显存？

2. 数据就绪的那个时刻，谁知道目的地，谁有权把这个决定变成网卡能执行的请求？

3. B 的 GPU 看到什么证据后可以读槽 3？A 又要等到什么时候，才能用下一块数据覆盖同一个槽？

**读这条路径，先分清数据和指令。** 把 128 B 从 A 搬到 B 的是两端网卡。让网卡开始搬运，通常要有人写好工作队列元素（WQE），还要有人通知网卡执行。第 6.2 节先把触发动作交给 GPU，第 7.3 节再看 GPU 怎样连 WQE 也自己写。谁能读写显存、谁能提交指令、谁知道数据已经可用，需要分别判断。

### 读法

- 想跟着数据走，先读第 1～4 节的主存基准，再读第 5 节的显存路径。第 4.4 节先让主机接收通知并归还槽位，第 9 节再看 GPU 如何完成同样的交接。

- 想跟着控制权走，从第 1.2 节的分工表出发，比较第 6～8 节。每遇到一个 `put` 或 `submit`，都问它写的是软件请求、硬件 WQE，还是网卡的门铃寄存器。

- 想判断优化是否值得，先读第 10 节的对照表，再看第 11～12 节。同一套 H200 平台上，单请求等待和大量并行请求得出不同结论。

- 源码链接是可选的验证入口。第 13 节给出最短阅读路线，第 14 节列出迁移到 UB 时要重新取证的问题。

**证据约定**　协议和 API 决定调用者能依赖的行为。固定版本代码解释某条具体路径。实验数字是公开测量，本文未做本机硬件实测。第 11 节给出可验证的预测，第 12 节说明哪些预测已有实验支持。示例地址、页表项和时间算例均为教学设定。以下不推测 ConnectX 未公开的缓存层数、查表时钟周期或每条消息实际发出的 PCIe 包数。

## 1　把载荷位置和提交者分开考察

先把第 17 块交给两端 CPU 生产和消费，让网卡读写主存。借助这个简化场景，可以先弄清一次 WRITE 本身怎样执行。恢复 GPU 任务时，生产者、消费者和同步方法都会变。要单独看显存直达的作用，就在同一个 GPU 任务内比较有无主机暂存区时的执行过程。

| 读到哪里 | 保持什么 | 在这里改变或检验什么 |
| --- | --- | --- |
| 第 2～4 节 | CPU 写 WQE 并敲门铃，网卡读写主存 | 顺次追踪建资源、投递、跨网和完成。第 3.3 节另看两项优化，第 4.4 节另加目标通知 |
| 第 5 节 | 两端 GPU 计算，CPU 提交 | 分别让源网卡直读显存、目标网卡直写显存，再组合两端 |
| 第 6～8 节 | 两端网卡都能直达显存，仍写同一块数据 | 比较目的地何时确定，谁写 WQE、谁触发、谁回收。不同实现也可能改变队列位置 |
| 第 9 节 | B 要读到第 17 块，读完前不能覆盖槽 3 | 分别给 CPU 提交和 GPU 提交配上通知与回执，比较两套完整协议 |
| 第 10～13 节 | 沿用前面的路径和消费条件 | 按同一口径数操作、选计时终点，再看实验能否支持相应预测 |

两个表面相近的实现如果同时换了提交者和队列位置，测得的时间差就包含两项影响。下文遇到这种情况，会指明哪些开销仍需另做对照。

### 1.1　两端载荷的位置

本文用 H 表示主存、D 表示显存、R 表示跨节点。HCA 是执行 RDMA 的网卡，也称 NIC。下表按 A 的 HCA 从哪里读、B 的 HCA 向哪里写来命名，四种组合都可以由 CPU 提交。先取可靠连接（RC）上的一次非内联 WRITE，源和目的各是一段连续的虚拟地址区间，A 指定要读取的源字节以及在 B 的放置位置。

| 模式 | A 的 HCA 从哪里取有效载荷 | B 的 HCA 向哪里放有效载荷 | 相对 H2RH 新增的主要问题 |
| --- | --- | --- | --- |
| H2RH | A 主存 | B 主存 | 建立基准，包括目标如何获知完成 |
| H2RD | A 主存 | B 显存 | B 的显存注册、P2P 写、GPU 消费前的可见性 |
| D2RH | A 显存 | B 主存 | A 的生产完成、显存注册、P2P 读及返回流量 |
| D2RD | A 显存 | B 显存 | 两侧独立满足前述条件 |

应用看见的端点和网卡接触的内存可能不同。若 A 先把数据从显存拷到主存（D2H），网卡跨机写入 B 的主存，B 再从主存拷回显存（H2D），应用仍在两块 GPU 之间传数据，表中对应的网络路径却是 H2RH。下文把这种做法称为双端暂存（staging）。

因此，「GPU 自主发起的 D2RD」在载荷位置表里仍属于最后一行。要描述新增的能力，还需要下一张表。

### 1.2　控制权可以拆成四个动作

沿着 A 端的一次请求，可以看到四个动作。**决定发送**包括确定本次的目标、地址、长度和时机。**构造 WQE**把这些参数编码成网卡可执行的指令。**触发网卡**让它知道哪些指令已可执行，在本文的普通门铃路径上就是写最后一次门铃。**观察完成**决定谁回收本端发送资源。下文用「提交」指中间两项。CPU 同时构造 WQE 并触发网卡时称为 CPU 提交，即使目的地是 GPU 决定的。

这里的 provider 是应用进程中的用户态设备库。它在 CPU 上运行，和负责建立设备资源的 Linux 内核驱动分工不同。表中先读每一行的分工，技术名称在第 6～8 节结合实例解释。

| 路径 | 谁决定此刻发送 | 谁生成网卡 WQE | 谁敲门铃 | 谁观察发送完成 |
| --- | --- | --- | --- | --- |
| CPU verbs，载荷可为 H 或 D | CPU，可能等 GPU 事件 | CPU 上的 provider | CPU | CPU |
| NVSHMEM IBRC 传统代理 | GPU 写软件请求 | CPU 上的 provider | CPU | CPU 再向 GPU 返回进度 |
| GDA 的预制请求 | CPU 预定内容，GPU 到达触发点 | CPU | GPU 侧触发机制 | 取决于预制的等待和回收路径 |
| IBGDA 的 CPU 辅助路径 | GPU | GPU | CPU | GPU |
| 原生 IBGDA，GPU handler | GPU | GPU | GPU | GPU |
| GPUNetIO Verbs GDAKI | GPU | GPU | GPU 或 CPU 辅助 | 通常 GPU |

这张表能解释一个常见现象。代码里在 CUDA kernel 中调用了 `put`，抓到的网络消息也是 RDMA WRITE，CPU 上却仍有一个忙轮询线程。GPU 可以只负责产生意图，也可以把几乎所有工作做完，仅留下最后一次内存映射 I/O（MMIO）写给 CPU。要定位线程的责任，检查它在读完整请求还是只读生产者索引。

### 1.3　用 128 B 追地址，用 10 KiB 区分页和包

**小例子**　在主存基准中，A 从已注册的源内存区域（MR）的 `0x400FC0` 起取 128 B，写到 B 目标 MR 的 `0x801080`，这里约定它是槽 3 的起点。两端按 4 KiB 的页翻译，下列地址只用于主存算例。A 的 MR 起点 `0x400000`，B 的 MR 起点 `0x800000`，各长 64 KiB。这次读取的起点距 4 KiB 边界只剩 64 B，B 这次写不跨页。设路径 MTU 为 4096 B。先让 WQE 只描述源数据的位置，网卡从发送队列取 WQE，再另读源数据。暂时不用内联载荷（inline）或整条 WQE 推送（BlueFlame），并为每条请求显式要求成功完成记录。第 3.3 节再分别打开这两个选项。

**大例子**　这是另一次独立测试，预留足够大的可写范围。只把长度改成 10 KiB，保持两端起点、MTU 和单个源描述不变。第 2.3 节算要覆盖几页，第 3.1 节算需要多大的 WQE，第 4.1 节把页数、WQE 数、网络包数和成功完成数并排核对。

## 2　H2RH 的准备工作，先建立三套寻址关系

现在只做准备工作，尚未提交第 17 块。按用途区分三套寻址关系。**门铃**决定 CPU 往哪里写通知，**队列**决定 HCA 从哪里取指令、往哪里写完成记录，**载荷**决定 A 的 HCA 从哪里读、B 的 HCA 往哪里写。第 2.1 节解释门铃和队列，第 2.2～2.3 节解释载荷。

### 2.1　队列、数据、门铃由谁看见

A 的用户进程打开设备，拿到 context，分配保护域 PD，创建完成队列 CQ 和可靠连接队列对 QP。QP 包含发送队列 SQ 和接收队列 RQ，可以让多个队列共享 CQ。普通单边 WRITE 的目标地址随请求送达，不从 B 的 RQ 领一个目的缓冲区。

建立 RC 连接时，两端通过连接管理器或另一路控制消息协调寻址和连接参数，例如 QP 编号、起始包序号 PSN、路径和 MTU。软件使 QP 经过 RESET、INIT、RTR、RTS 等状态。A 的发送上下文已经知道对端 QP。B 还要注册一段可写内存区域（MR），把起始地址、远端访问键 rkey、可用长度及槽位规则交给 A。A 也注册自己的源 MR，取得本地访问键 lkey。**连上哪个 QP** 与 **允许写哪段内存** 是两件独立的事。

| 资源 | 用户态怎样访问 | HCA 怎样访问 | 谁预先建立关联 |
| --- | --- | --- | --- |
| SQ 环、CQ 环 | provider 持有普通指针，分别写入、读取 | 队列上下文中的缓冲区寻址信息、大小和索引 | provider 分配，内核驱动登记并创建硬件队列 |
| Doorbell Record，简称 DBR | 普通内存中的进度字段 | 队列或 CQ 上下文知道它的 DMA 地址 | provider 分配，内核网卡驱动单独建立映射 |
| 用户访问区（UAR）中的门铃寄存器 | CPU 向映射到进程的设备地址写入 | 网卡接收 MMIO 写事务 | 内核授权，provider 映射设备页 |
| 源和目的 MR | 应用指针或通信库中的地址和句柄 | 由本机 key、访问地址、PD、权限及翻译信息解释 | 内存注册，随后交换目标描述 |
| `wr_id` 对应表 | provider 维护的本地软件状态 | HCA 无须直接读取，provider 用硬件返回的队列信息查表 | 发请求时保存，处理完成时查回 |

三类用途只涉及两个访问方向。**门铃**由 CPU 访问设备。**队列和载荷**都由设备访问内存，但网卡从不同的对象获得地址。下面的图先画 A 端。

~~~mermaid
flowchart TD
    P["A 进程的 CPU 指令"] -->|"普通 store"| Q["SQ 和 DBR 的主存页"]
    P -->|"映射设备页后的 MMIO store"| U["网卡 UAR"]
    U --> N["A HCA 执行引擎"]
    N -->|"队列上下文定位描述符"| Q
    N -->|"本地 key 和 MR 地址"| M["A 的源载荷页"]
    N -->|"完成队列上下文定位写入点"| C["CQ 环"]
    C -->|"provider 读取"| P
~~~

**还没取到 WQE，网卡怎样知道去哪里取它？** 读队列用的是建队时保存的寻址信息，无须先读出 WQE 里的 lkey。以 mlx5 用户 QP 为例，内核 mlx5_ib 驱动把队列缓冲区的页地址数组 PAS、页偏移、队列尺寸和 DBR 地址等放入创建命令。假设门铃已经通知 A 的 HCA 有新工作。用 A 的本地 QPN 选中 QP 后，设备能结合 SQ 的布局和当前消费位置，算出下一个描述符的队列内偏移，再按建队时提供的页信息定位相应的 DMA 地址。这里不要求队列的所有页物理连续。描述符里的 lkey 用于随后访问业务数据。CQ 又有自己的寻址上下文。

下面的队列代码取自 rdma-core v56.0 和 Linux v6.12。第 2.2 节另用 Linux v6.14 说明 MR 注册，两组代码分别解释建队和注册。可核验 [UAR 映射](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5.c#L2179-L2205)、[用户 QP 地址传递](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L2650-L2661)、Linux 的 [QP 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/qp.c#L990-L1048)、[CQ 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/cq.c#L753-L794) 和 [DBR 映射](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/doorbell.c#L48-L84)。用户态 verbs 的稳态提交通常不需要每条 WR 再陷入内核。

### 2.2　MR 注册究竟准备了什么

A 的进程已经能用 CPU 读出 `0x400FC0` 处的 128 B。现在应用只给网卡一条源描述 `{addr = 0x400FC0, length = 128, lkey = 0x123456AB}`，网卡凭什么知道该从哪两页取数？如果另一个进程也有同样的虚拟地址，它又怎么知道在访问谁的内存？

先固定普通主机内存、提前注册、非 inline、mlx5 直接页翻译模式。**注册要在热路径开始前，准备好一份带权限的地址解释规则，让指定 HCA 能独立找到这段内存。** 下面只展开第 2.1 节的载荷寻址。先保住底层页，再取得设备可用的地址，最后让网卡能用 key 和请求地址选中这些页。

| 问题 | 预先准备的状态 | 这一步单独做完还缺什么 |
| --- | --- | --- |
| CPU 指针背后的页能否一直供设备使用 | 内核取得并固定这段进程内存背后的页 | HCA 可用于 DMA 的地址 |
| HCA 发起总线事务时该填什么地址 | Linux DMA 子系统为该设备取得 DMA 地址段，按平台需要建立 IOMMU 映射 | 这块 HCA 中，哪条 WR 有权使用这些地址 |
| HCA 怎样从请求找到这些地址并检查权限 | MKey 上下文与关联的翻译条目，包括 PD、范围、操作权限、页大小和页地址信息 | 业务数据何时就绪仍由应用同步 |

#### 2.2.1　同一个 mlx5 名字，谁在用户态，谁在内核态？

`mlx5` 可以出现在用户库和内核模块的名字里。判断某段代码做什么，先看它位于哪个仓库，再看调用发生在注册还是投递时。以常规用户态 verbs 为例，注册时的调用关系如下。

~~~mermaid
sequenceDiagram
    participant P as 应用与用户态 provider
    participant R as 内核 RDMA 子系统
    participant K as 内核 mlx5_ib 与 mlx5_core
    participant D as 内存管理与 DMA 子系统
    participant H as HCA
    P->>R: 注册用户区间，传入 PD、地址、长度、访问权限
    R->>K: 调用设备的 reg_user_mr
    K->>D: 经 ib_umem_get 固定用户页并做 DMA 映射
    D-->>K: 返回含设备 DMA 地址段的内存描述
    K->>H: 创建或更新 MKey 上下文与翻译信息
    H-->>K: 确认配置，必要时返回新对象索引
    K-->>R: 返回内核 MR 及可用的 key
    R-->>P: 返回注册结果，用户态得到 ibv_mr
~~~

如果只想读懂函数的分工，沿下面四处走就够了。

1. [rdma-core 的 mlx5_reg_mr](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L630-L650) 在应用进程内运行。它准备用户态 MR 对象，调用 `ibv_cmd_reg_mr`，把用户指针和 HCA 看到的起点等参数传入内核。第 3 节里写 SQ、敲门铃的也是这个用户态 provider。
2. [内核 uverbs 的分派](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/uverbs_cmd.c#L700-L741) 从 PD 找到对应的 RDMA 设备，再调 `pd->device->ops.reg_user_mr`。这里的 ops 指向内核回调，和第 3 节的用户态函数表分属两个层次。
3. [内核 mlx5_ib 的 mlx5_ib_reg_user_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1519-L1544) 在普通预注册分支调用 `ib_umem_get` 准备这些页，再调用 `create_real_mr` 配置设备的 MR。这里执行的是内核态注册逻辑。
4. [内核 mlx5_core 的创建命令](https://github.com/torvalds/linux/blob/v6.14/drivers/net/ethernet/mellanox/mlx5/core/mr.c#L39-L56) 展示了新建 MKey 时内核和网卡之间的分工。若复用缓存的对象，执行的是相应的更新路径。真正执行后续业务 WQE 的是 HCA 硬件。

#### 2.2.2　「针对这块 HCA 做 DMA 映射」究竟做了什么？

设应用使用普通 `ibv_reg_mr` 注册从 `0x400000` 开始的 64 KiB 主存区间。这里只看前两页。页大小设为 4 KiB，假设 IOMMU 启用地址翻译，内存直接用于 DMA，无中转。下表每一行用三种地址表示同一页。IOMMU 开启翻译是这组主存数值的假设，第 5 节会重新检查 GPU 对等访问的条件。

| MR 中的位置 | 进程 CPU VA 页首 | 主机物理页首 PA | 这块 HCA 可用的 DMA 页首 |
| --- | --- | --- | --- |
| 第 0 页 | `0x00400000` | `0x31200000` | `0x90000000` |
| 第 1 页 | `0x00401000` | `0x78A00000` | `0xB2000000` |

**第一步，固定页。** 内核沿当前进程的地址空间取得这些页并持有必要的引用。CPU 虚拟地址连续，物理页可以相距很远。固定页是为了让设备在约定的有效期内能持续访问这些物理页。它不会把两页拼成连续物理内存，也不会把 CPU 页表交给网卡。

**第二步，为指定设备取得 DMA 地址。** Linux 把页组织成散布/聚集表，交给 DMA 映射接口。这个调用同时有「哪些内存」和「哪个设备来访问」两个输入。内核根据该设备的 DMA 寻址能力、总线路由和所绑定的 IOMMU 翻译域，返回它可以使用的地址段。若需要 IOMMU 翻译，在本例中就要让该设备发出的 `0x90000000` 对应 PA `0x31200000`，`0xB2000000` 对应 PA `0x78A00000`。

为什么强调「这块」？换一块 HCA，设备可能处在另一个 IOMMU 域中。同一物理页可以获得另一组 DMA 地址，同一个 DMA 数值也可能指向不同物理页。两块设备也可能共享域而获得相同数值。结论是映射结果有设备适用范围，不能仅凭数值相同就跨设备复用。映射按设备及其翻译环境生效，并不要求每个 MR 都建一个独立的 IOMMU 域。

如果平台使用直接 DMA 或恒等映射，DMA 地址可能与 PA 数值相同，Linux 仍通过相应接口取得可用地址，并不一定新增 IOMMU 页表项。映射建立阶段准备的是地址关系，本例没有拷贝这 128 B 业务数据。

**看一眼实码。** [Linux v6.14 的 ib_umem_get](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem.c#L209-L244) 先调用 `pin_user_pages_fast`，再组织页列表，最后调用 `ib_dma_map_sgtable_attrs(device, …)`。这里的 `device` 就是「针对谁」。接口把 DMA 地址和长度记录到散布/聚集表里，映射后的段数不一定等于原始物理页数。[Linux DMA API 的 X、Y、Z 地址示例](https://docs.kernel.org/core-api/dma-api-howto.html)解释了这三类地址。

#### 2.2.3　既然有了 DMA 地址，为什么还需要 MPT 和 MTT？

现在只有内核掌握了两段 DMA 地址。WQE 中写的是 `0x400FC0`，并没有写 `0x90000FC0`。还缺一层从应用描述到设备 DMA 地址的解释，同时要防止一个 QP 随意越界读写别人的内存。

在 Mellanox 编程手册的模型中，**MPT（Memory Protection Table，内存保护表）管理 MKey 上下文。MTT（Memory Translation Table，内存翻译表）在直接页模式下提供所选区域的逐页翻译信息。** 可以把前者理解成选定一条带权限的映射规则，后者给出这条规则里的页地址。MKey Context 是 MPT 中被选中的对象状态，不需要再多画一张独立的上下文查找表。

| 设备可用的逻辑状态 | 本例 A 端的简化值 | HCA 用它回答的问题 |
| --- | --- | --- |
| MPT 中索引 `0x123456` 处的上下文 | 有效，variant 为 `0xAB`，PD 为 7，允许本地读 | 当前 key 和使用它的 QP 能否发起此类访问 |
| 同一上下文中的区间 | MR 起点 `0x400000`，长度 `0x10000` | 请求是否越界，区间内偏移多少 |
| 同一上下文中的翻译参数 | 直接页模式，页大小 4096 B，关联本 MR 的一段翻译条目 | 按多大的粒度拆分偏移，到哪里取翻译信息 |
| 关联的 MTT 第 0 项和第 1 项 | 页首 DMA 地址分别是 `0x90000000`、`0xB2000000` | 对这两页分别发往哪个 DMA 地址 |

这是教学模型，省略了条目标志和设备内部布局。Linux [create_real_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1415-L1458) 展示了直接创建和复用后更新两条路径。更新时，[mlx5_ib 准备 MTT 条目](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/umr.c#L716-L740) 用的是 `rdma_block_iter_dma_address` 返回的地址并附加有效标志。这一行把上一步 Linux DMA 映射的输出，接到了本步 HCA 翻译信息的输入。

#### 2.2.4　MKey 怎么拆？为什么有了索引还要低 8 位？

以这里的 mlx5 32 位普通内存 key 为例。第 31～8 位共 24 位给出 index，第 7～0 位共 8 位是 variant，手册图中也称 key。为了避免重名，本文用「完整 key」指 32 位值，用「匹配值」指低 8 位。

~~~text
完整 key K = 0x123456AB
索引     i = K >> 8   = 0x123456
匹配值   v = K & 0xff = 0xAB
~~~

高 24 位让 HCA 找到候选上下文。低 8 位让它区分同一索引配不同匹配值的情况。假设此时上下文接受的值是 `0xAB`，而某条请求携带 `0x123456AC`。它仍然选中索引 `0x123456`，但低位不符，不能作为这条普通 MR 的有效 key 通过检查。即使匹配，仍要检查对象状态、PD、访问类型和地址范围。

这可以帮助识别某些旧引用。例如同一索引后来关联了不同匹配值时，旧 key 就无法匹配。低位只有 256 种取值，会重复。不能保证每次重新注册都会改变，不能把它当作永不回绕的 MR 版本号、密码、权限位或页号。

在 Linux v6.14 的一条新建路径中，`mlx5_ib` [取设备计数器的低 8 位并设置 mkey_7_0](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L90-L108)，硬件提供对象索引，`mlx5_core` [把索引左移 8 位](https://github.com/torvalds/linux/blob/v6.14/include/linux/mlx5/driver.h#L1113-L1121)后与低位合并。应用使用注册返回的完整值，无须自己拼装。位域依据见 [Mellanox PRM 第 54～55 页，图 5、图 6](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=54) 和[第 60 页的上下文定义](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=60)。其他厂商的 verbs 实现可以有不同编码。

还要分清两个容易混淆的「同一个」。[mlx5_ib 对普通 MR 的赋值](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1088-L1097)可以让**同一块 MR** 的 lkey 和 rkey 数值相同。**一次跨机 WRITE** 用的却是 A 源 MR 的 lkey 和 B 目标 MR 的 rkey，两者分别在各自 HCA 解释。A 的 lkey 不过网。B 的 rkey 由 B 交给 A，再由 A 放进请求发回 B。

回到第 2.2 节开头的同址问题。两个进程可以都把 `0x400FC0` 放进源描述。假定各自独立注册、使用不同 PD，HCA 通过各自的 lkey 选到不同 MR 上下文，再用各自 QP 的 PD 等条件检查访问。即使 VA 数值相同，两个上下文也可以把它翻译到不同的页。若两者有意共享底层页，则可能抵达同一处。HCA 无须从这个 VA 反推出进程号。

#### 2.2.5　注册结束后，第一笔访问如何走到同一个物理字节？

~~~mermaid
flowchart TD
    C["CPU 指令访问 VA 0x400FC0"] --> T["当前进程页表"]
    T --> P["主机物理字节 0x31200FC0"]
    W["WQE 提供 lkey、地址和长度"] --> M["HCA 从 MPT 选中上下文并做保护检查"]
    M --> E["偏移 0xFC0 选中 MTT 第 0 项"]
    E --> A["HCA 发出 DMA 读，地址 0x90000FC0"]
    A --> I["本例 IOMMU 按设备所属域翻译"]
    I --> P
~~~

图中两条路最终指向同一个字节。CPU 路径靠进程页表。HCA 路径先在网卡内解释 key 和 MR 地址，再让平台解释 DMA 地址。对于第一字节，本例满足

~~~text
CPU 页表(0x400FC0)                             = 0x31200FC0
HCA 翻译(0x123456AB, 0x400FC0)                = 0x90000FC0
IOMMU 在该设备所属域中的翻译(0x90000FC0)        = 0x31200FC0
~~~

这种相等是两条访问路径引用同一底层内存的结果。若通过 `ibv_reg_mr_iova` 把同一块内存的 HCA 起点改成 `0x600000`，第一次取数的 WQE 地址就要改为 `0x600FC0`，CPU 仍用 `0x400FC0`。这能验证网卡按 MR 规则解释地址。下文的主存算例恢复默认注册方式。见 [verbs 对 hca_va 的约定](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)。

**MPT 和 MTT 是否每次都要依次从主存读一遍？** 这两张表分别提供保护上下文和页翻译信息。上图给出逻辑依赖，不能从图中数出 PCIe 访问次数。设备可能已有上下文或翻译条目的缓存副本，一次取回也可能覆盖多个条目。即使跨页需要两个翻译结果，也不能推出有两次独立的主存读。若启用了 IOMMU，它还有自己的地址翻译及缓存。最终读取业务载荷又是另一类访问。[NSDI 2023 的 RNIC 微架构研究](https://users.cs.duke.edu/~alvy/papers/NSDI23-Husky.pdf#page=5)报告了 ConnectX 的 MTT 缓存失效观测。具体型号对这条请求产生了多少读事务，不能由公开结构体单独确定。

**收束到这次 WRITE。** A 源 MR 普通本地读默认允许。B 目标 MR 要允许远端写，通常设置 `IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE`，响应 QP 也须允许该操作。两机的 PD 独立。只有注册信息和所需映射仍有效、数据已按同步协议就绪时，HCA 才能正确取数。下面把 128 B 跨页的剩余部分算完。

### 2.3　手算一次跨页翻译

令 V 是 HCA 看到的 MR 起点，L 是长度，x 是请求地址，n 是字节数。本例两端 MR 起点页对齐，实际读写起点有页内偏移，翻译粒度 P 为 4096。先验证 x ≥ V、n ≤ L、x − V ≤ L − n，这样写还能避免直接计算 x + n 溢出。令 d = x − V。第 i 个字节的逻辑映射为

~~~text
j      = floor((d + i) / P)
offset = (d + i) mod P
DMA(i) = page_dma[j] + offset
~~~

这是解释地址的数学模型。硬件可合并连续段、流水翻译和预取，无须逐字节迭代。若 MR 起点不对齐，页号和页内偏移还要计入初始页偏移。

| 所在端 | MR 内偏移 | 假设的页首 DMA 地址 | 本次访问 |
| --- | --- | --- | --- |
| A 第 0 页 | `0xFC0…0xFFF` | `0x90000000` | 从 `0x90000FC0` 读前 64 B |
| A 第 1 页 | `0x1000…0x103F` | `0xB2000000` | 从 `0xB2000000` 读后 64 B |
| B 第 1 页 | `0x1080…0x10FF` | `0xD0000000` | 从 `0xD0000080` 写 128 B |

两个源 DMA 区间不连续，B 仍然只看到一段连续的 128 B。A 不知道 B 页首是 `0xD0000000`。B 不知道 A 从两页取数。双方只在网络上约定有序的字节序列和目标描述。

**同一起点改读 10 KiB。** A 从页内偏移 4032 开始，四页依次取 64、4096、4096、1984 B。B 从页内偏移 128 开始，三页依次放 3968、4096、2176 B。两端各自合计都是 10240 B。这里数的是触及的翻译页，连续的 DMA 地址可能合并访问，页数不能直接用来数总线事务。

从这次手算也能看清 IOVA 一词的两种用法。`ibv_reg_mr_iova` 指定的起点 V 属于 **MR 地址**，在上式中用来求出 d。IOMMU 文献说的 IOVA 则可能指上式输出的**设备 DMA 地址**。下文用这两个全称区分翻译的输入与输出。

至此，第 2 节开头的三类地址都有了出处。CPU 从 UAR 映射找到门铃，HCA 从各自的队列上下文找到 SQ 和 CQ，两端 HCA 再各自用本机的 MR 规则定位载荷。

## 3　H2RH 的热路径，从一段 C 代码到网卡拿到数据

现在让 A 的 CPU 提交第 17 块。恢复第 1.3 节的 128 B、单个源描述、普通门铃、非内联和成功完成报告。先跟着 CPU 写队列、发通知，再跟着 A 的 HCA 读队列、取载荷。第 3.3 节会暂时改变描述符和载荷的传递方式，比较完再回到这条路径。

### 3.1　WR 怎样变成 WQE

假设 A 的 CPU 已经填完源缓冲区。如果另一个 CPU 线程生产数据，应先用锁、原子发布与获取等应用同步把所有权交给提交线程。provider 内存屏障不能修复两个应用线程之间原本存在的数据竞争。

~~~c
// 教学片段，假设 QP 已 RTS，两端已交换授权描述，地址采用默认 MR 基址语义
struct ibv_sge s = {
    .addr = 0x400fc0, .length = 128, .lkey = src_mr->lkey
};
struct ibv_send_wr w = {
    .wr_id = 17, .sg_list = &s, .num_sge = 1,
    .opcode = IBV_WR_RDMA_WRITE, .send_flags = IBV_SEND_SIGNALED
};
w.wr.rdma.remote_addr = 0x801080;
w.wr.rdma.rkey = peer_rkey;
struct ibv_send_wr *bad = NULL;
int rc = ibv_post_send(qp, &w, &bad);
~~~

WR 是软件提出的工作请求。代码中 `src_mr->lkey` 取第 2.2 节的 `0x123456AB`，`peer_rkey` 来自 B，不在本地按地址计算。`sg_list` 指向一组散布/聚集元素 SGE，描述从哪里依次取字节。`ibv_post_send` 经 context 的函数表进入具体 provider。此时 CPU 执行的代码从「描述要做什么」转入「按这块网卡认识的二进制布局写队列」。通常直接在 SQ 的空位置构造 WQE，不要求先在别处构造完整 WQE 再拷入 SQ。

本例采用 rdma-core v56.0 的普通 mlx5 RC 路径。provider 取得必要的队列锁，检查队列空间、操作和 SGE 限制，保存软件关联，按设备字节序写入三段。它没有替远端确认 rkey 仍然有效。

| WQE 相对偏移 | 段 | 128 B 例子中的内容 |
| --- | --- | --- |
| 0～15 | CTRL | 本地 QPN、WQE 索引、WRITE opcode、完成控制、DS = 3 |
| 16～31 | RADDR | `0x801080`、B 的 rkey、保留位 |
| 32～47 | DATA | 128、A 的 lkey、`0x400FC0` |
| 48～63 | 该基本块剩余空间 | 不属于这三个有效段，也不存放本次 128 B 载荷 |

DS 按 16 B 计数。这里 48 B 有效描述占一个 64 B WQEBB，后者是发送队列分配和推进的基本块。`wr_id = 17` 存到本端 provider 的关联表，这里借用数据块号方便本地记账，远端不会因此获知块号或槽号。控制段 QPN 帮本地网卡识别队列，线上 BTH 里的目的 QPN 来自连接状态。把长度改成 10 KiB、仍用一条 SGE 时，描述符仍可占这一个基本块。

[verbs 入口](https://github.com/linux-rdma/rdma-core/blob/v56.0/libibverbs/verbs.h#L3382-L3386) · [段布局](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5dv.h#L1255-L1323) · [RC 操作分支](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L896) · [数据段、wrid 与索引推进](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1177)

### 3.2　已经写进 SQ，为什么还要发布

把 SQ 看作一段会回绕的数组。生产者有权写某个槽，只说明它预留了空间。设备得知此槽可以执行之前，还需要保证描述符和先前准备好的数据已经能按要求被设备观察到。

**若两个 CPU 线程同时向一个 QP 发送呢？** 设甲刚填完远端地址，源地址还没写，乙已准备好下一条请求。若乙能直接把整段队列交给网卡，网卡就可能读到甲的半条指令。rdma-core v56.0 的普通 mlx5 共享 SQ 路径把这段工作串行化。甲[先拿 SQ 锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L833)，填好本批 WQE，调用下方的 `post_send_db`，[返回后才解锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1147-L1156)。乙得等甲交完这批工作才能进来。下文的共享门铃锁另有用途，它保护的是多个写入者可能共用的 MMIO 区域。

共享一个有界环，生产者需要拿到互不重叠且可复用的位置，写完内容，再让消费者看到完整的工作。消费者用完后，生产者才能在下一圈覆写。这条 CPU 路径把多位生产者的填入和通知串行化。第 6.3 节会让多个生产者并行填写，由消费者检查就绪标记。第 7.4 节则让生产者自己确认哪些工作已经连续填好。

以 [post_send_db](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L754-L801) 为例，按事件重写成伪代码如下。

~~~text
完成本批 WQE 与软件记账
udma_to_device_barrier()
写发送 DBR，内容是下一个 WQEBB 位置的低 16 位，转成大端 32 位
进入 MMIO 写合并区间，必要时获取共享门铃锁
若满足 BlueFlame 条件，向 UAR 推送对齐后的 WQE
否则向 UAR 写 8 字节，取自控制段开头
排出本 CPU 的 MMIO 写合并缓冲，再结束受保护区间
~~~

- **DBR 是内存记录。** 它保存进度，网卡可按实现用于恢复、核对等。它和每条 WQE 的有效载荷相互独立。发送 DBR 低位会回绕，完整软件状态还有其他计数。

- **门铃是设备事务。** 写 UAR 把「有一批新工作」送给 HCA。一次门铃可以通知网卡处理多条 WQE。若靠设备不断扫描所有主存队列，空闲队列也会消耗访存和调度资源。

- **屏障回答谁先被谁看见。** 如果设备先看到门铃，再看到旧的 WQE，可能用上一轮的地址取数。若多个 CPU 共用写合并映射，只在普通内存上解锁，前一个核的 MMIO 写仍可能滞留。provider 依架构处理这些顺序。AArch64 上尤其不能从 C 语句的书写次序直接推断设备观察次序。

- **提交返回与完成分开。** 单条调用成功只说明提交被接受。链表批量提交可能部分成功，失败时要从第一个失败的 WR（代码中的 `bad`）判断未提交部分。已提交的普通非内联源区仍由请求使用，不能立即覆盖。WR 和 SGE 这两个临时描述对象通常可在调用返回后复用。

### 3.3　两种独立的优化，有四种组合

仍由 CPU 提交同样的 128 B，B 的目标地址不变。inline 把载荷拷进 WQE，BlueFlame 改变 WQE 怎么到网卡。下表按能成功采用相应路径的情况讨论，实际组合受 QP 能力、长度、门铃映射和 provider 策略约束。

| 组合 | 网卡如何拿 WQE | 是否另读原始源区 | 移到提交者身上的工作 |
| --- | --- | --- | --- |
| 普通门铃、非 inline | 从队列取 | 是 | 填地址和 key |
| 普通门铃、inline | 从队列取，内含数据 | 否 | 复制数据到更长的 WQE |
| BlueFlame、非 inline | 经 MMIO 收到推送的描述符 | 是 | 把描述符推入设备 |
| BlueFlame、inline | 经 MMIO 同时得到描述符和数据 | 否 | 复制载荷并推送更长的描述符 |

inline 时，[verbs 契约](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)允许提交返回后复用原始源区，不检查该源 SGE 的 lkey。B 的 rkey 鉴权仍在。因此即使消息长度同为 128 B，两个测试也可能分别在测 CPU 拷贝和网卡取数。第 12.1 节会用一组跨过 inline 阈值的测量检验这个区别。

现在恢复第 1.3 节的基准组合，普通门铃、非内联。这样下面两次寻址都会发生。BlueFlame 可省去第一次对描述符的读取，inline 可省去第二次对原始源区的读取。

### 3.4　HCA 取请求和取载荷是两次不同的寻址

常规门铃到达后，HCA 识别本地队列，利用上下文定位待执行 WQE。如果尚未预取，典型实现需发 PCIe Memory Read 请求，从主机获得携带数据的 Completion。解析 CTRL、RADDR、DATA 后才能知道这条指令指定哪个源 MR。此时才用第 2 节的本地保护与翻译逻辑，分别从 `0x90000FC0` 和 `0xB2000000` 开始取 64 B。两段按原顺序拼成同一条 WRITE 的 128 B 载荷。

PCIe 的读是非 posted 事务，发出请求后还要等带数据的返回，且可能拆成多个 Completion。独立读可以多笔在途。目标端网卡发往内存的普通 PCIe Memory Write 则是 posted 写，载荷随请求走，不会为每笔写返回同样的事务层数据完成包。二者对往返时间的敏感度不同。后面看到「显存读慢于显存写」时，先想这件事。

要避免同名词混用。**PCIe Completion** 回应一次总线读，**RC ACK** 回应可靠传输进度，**CQE** 是设备写给本地队列消费者的完成记录。三者发生在不同层。

## 4　跨网以后，什么时候可以说完成

第 3.4 节已追到 A 的网卡取齐 128 B。保持两端主存和普通 WRITE，先用 10 KiB 对照分包，再沿两端分开追踪。A 关心何时能复用源区，B 关心何时可以读目标槽。只有到第 4.4 节讨论通知时，才引入带立即数的 WRITE。

### 4.1　实际跨网的是什么

以 InfiniBand RC 为例，A 已选定一个 RC QP。HCA 按路径 MTU 组织报文，基础传输头 BTH 携带操作分段类型、目的 QP、PSN 等。RDMA 扩展头 RETH 描述远端地址、rkey 和整条 WRITE 的长度。B 按连接状态检查包序、请求类型等，用该 QP 关联的保护域和 rkey 解释目标 MR。RoCEv2 的外层封装、拥塞管理和路由不同，这里只借用同类 RC 操作语义。

把第 1.3 节的两条请求放在一起。下表按成功、无重传、一个源 SGE、每条 WR 要求一次完成报告（signaled）计算。WC 是应用从完成队列轮询得到的工作完成结果。

| 长度 | A 读页数 / B 写页数 | WR / WQE | 按发送顺序的网络载荷 | RETH 所在包 | A 成功 WC 数 |
| --- | --- | --- | --- | --- | --- |
| 128 B | 2 / 1 | 1 / 1 | Only，128 B | Only | 1 |
| 10 KiB | 4 / 3 | 1 / 1 | First 4096 B、Middle 4096 B、Last 2048 B | First | 1 |

例如大消息首包的 4096 B 来自 A 第一页末尾的 64 B 和第二页开头的 4032 B，在 B 侧又会分到 3968 B 和 128 B 两段。**哪一页、哪一包、哪一条请求各有自己的边界。**

后续包按响应端为这条消息维护的进度继续写入。若第一包起始 PSN 是 p，三包依次为 p、p+1、p+2，忽略计数回绕。A 的 lkey、源虚拟地址、`wr_id`、本机 DMA 地址都无须传给 B。对 B 而言，128 B 可以来自主存两页、显存一页或内联数据，目标解释方式相同。

B 侧对非零 WRITE 检查 QP 能力、目标 key、PD、写权限和区间。可按包推进检查与放置。发生错误不要默认旧内容完整保留，WRITE 不提供整块事务回滚。零长度 RC WRITE 在所引规范中有特例，不能用它测试非零访问权限。见 [IBTA 卷一 §9.4.3、§9.7.4.1.5、C9-88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=257) 和 [Linux RXE 的包头表](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/sw/rxe/rxe_opcode.c)。RXE 可帮助阅读协议，不能用作 ConnectX 微码证据。

对 128 B 小例子，B 从 Only 包的 RETH 取得 `0x801080` 和本机 rkey。减去 B 的 MR 起点 `0x800000` 得到 `0x1080`，查第 1 页并加 `0x80`，得到第 2.3 节的目标 DMA 地址 `0xD0000080`。B 已知道往哪里写，B 的应用何时知道能读则是另一个问题。

### 4.2　可靠交付有两条后续路径

~~~mermaid
sequenceDiagram
    participant A as A 进程及其主存
    participant X as A HCA
    participant Y as B HCA
    participant B as B 内存与消费者
    A->>X: 发布 SQ 进度，敲门铃
    X->>A: 从主存读 WQE 和源字节
    X->>Y: RC WRITE，首包带目标描述
    Y->>Y: 校验并接受，维护传输进度
    par 可靠传输进度
        Y-->>X: 覆盖请求的 ACK
        X-->>A: 成功且要求报告时写发送 CQE
    and 目标内存路径
        Y->>B: DMA 放置，可与接包重叠
        Note over Y,B: 普通 WRITE 没有目标接收 CQE
    end
~~~

从 B 的 HCA 接受请求处分开看。确认沿网络返回 A，载荷则在 B 本地写向内存。两端应用观察到的事件没有固定先后。RC 可以合并确认。丢包、序号异常或超时可能导致重传，超过限制会报告错误。正常情况下请求方需获得覆盖该请求的有效确认才能成功完成，不能把「分了三包」推成「软件收到三个 ACK 或三条 CQE」。

**为什么不能把 ACK 画在最后一个内存写之后？** [IBTA 卷一 C9-60](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=284) 与[第 324 页](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=324)允许响应端在实际写入内存之前安排 ACK。此时可靠交付责任已进入响应节点的故障域。远端内存全局可观察、GPU 正在运行的 kernel 已能读取、应用已经处理、掉电持久化，都需要各自的保证。[IBTA/SNIA 说明第 8～10 页](https://www.snia.org/sites/default/files/2025-05/SNIA-SDC21-Douglas-InfiniBand-RoCE%2520RDMA%2520Specification%2520Update.pdf#page=9)也区分了确认与内存放置。

### 4.3　CQE 如何变回程序里的完成

在要求成功报告的这条请求上，A HCA 通过 CQ 上下文找到下一个可写位置并写入 CQE。CPU 调 `ibv_poll_cq`，provider 检查环上该位置的 owner 和轮次，在设备读屏障之后读其余字段，经队列标识和 WQE 计数查回软件表中的 `wr_id = 17`，更新 SQ 可回收位置、CQ 消费索引和相应 DBR。应用最终读到的是 `ibv_wc`，要检查状态。负的 poll 返回值、暂时无完成和 WC 报错是不同分支。

[mlx5 检查有效性和读屏障](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L538-L560) · [查回 wrid 并推进队尾](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) · [CQ 消费位置](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L1018-L1030)

另看批量回收。若每 16 条同一 SQ 上的有序 WRITE 才有一条 signaled，成功路径可用后面的完成回收此前覆盖的请求。仍须控制队列深度、及时制造回收点并处理错误。未请求成功报告也可能产生错误完成。CQ 通知事件只提示去 poll，不等于一条事件对应一条成功 WR。下面回到每条请求都要求成功报告的设定。

### 4.4　最终要交还两份不同的所有权

把 A 的源区与 B 的目标槽当作两份独立资源。下文把 B 发给 A 的「这个槽可以再写一次」称为一个 credit。首次使用前由 B 授予，后续每次都由 B 在消费完后归还。

| 观察到的事实 | 可以做什么 | 还缺什么 |
| --- | --- | --- |
| A 的普通非内联 post 返回成功 | 回收临时 WR 描述对象 | 源数据仍须保留 |
| A 的 signaled WRITE 成功 WC | 复用对应源数据及已完成的发送资源 | B 的消费许可与消费进度 |
| B 获得与数据有序的通知，并已满足该消费者的可见性要求 | 读取本代目标槽 | B 还可能正在用这份数据 |
| B 读完并归还本代 credit，A 收到 | A 可写下一代目标槽 | 仍须确认新一代源数据已准备好 |

普通 WRITE 不消耗 B 的接收 WR，也不会自动给 B 一条接收 CQE。需要远端通知时，可选择 WRITE WITH IMMEDIATE。其数据仍写往 RETH 指定的目标地址，成功时额外消耗一个 B 的接收 WR，在接收完成中报告 32 位立即数。若没有接收资源，可能遇到 RNR。提前补 RQ 解决通知资源短缺，无法保证业务缓冲区已经读完。详见 [C10-86～88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=511)。第 9 节把这条补充分支连到目标 GPU。

先让 B 的 CPU 消费第 17 块，试走一次带立即数的分支。B 预投接收 WR，A 用带立即数的 WRITE 指明槽号和代次。在主机 DMA 一致、通知与数据按约定排序的前提下，B 的轮询线程核验成功接收 WC 后读取对应主存，处理完再归还槽位。若由另一线程消费，还需线程间同步。沿用普通 WRITE 时，B 则要另外取得有序通知。第 9.2 节会把同一套槽号和代次交给 B 的 CPU 核验，再补上 GPU 读取所需的条件。

## 5　CPU 仍填 WQE、敲门铃，改让两端 GPU 生产和消费

现在恢复开篇的 GPU 任务。A 的 GPU 生产第 17 块，B 的 GPU 消费它。暂时撤去第 4.4 节带立即数的通知，恢复普通、非内联的 128 B RC WRITE。仍由 A 的 CPU 在主存 SQ 中写 WQE，通过 UAR 敲门铃，再读主存 CQ。先让两端 GPU 都借助主存暂存，再分别撤去一端的拷贝。这样才能看清每一端直达显存改变了什么。

### 5.1　有无 GPU 与网卡的直接访问，载荷分别怎么走

这里的 P2P 指同一台机器内 GPU 与网卡之间的对等访问。GPUDirect RDMA（GDR）让网卡能直接访问显存。若两端都不能这样做，最直接的兼容方案是在两机各放一个可复用、已注册的主机缓冲区，也称 staging buffer 或 bounce buffer。下图只画业务载荷。

~~~mermaid
flowchart TD
    A["A GPU 显存"] -->|"D2H 拷贝"| H["A 暂存主存"]
    H -->|"网卡 DMA 读"| X["A HCA"]
    A -->|"GDR 可直接从显存读"| X
    X -->|"跨节点 RC WRITE"| Y["B HCA"]
    Y -->|"DMA 写"| J["B 暂存主存"]
    J -->|"H2D 拷贝"| B["B GPU 显存"]
    Y -->|"GDR 可直接写显存"| B
~~~

从双端暂存（H2RH）出发，先看 A。只省去 A 的 D2H，A 的网卡就要直读显存，B 仍收在主存，得到 D2RH。回到双端暂存，改为只省去 B 的 H2D，得到 H2RD。两项都能省去，才得到直接 D2RD。这里的拷贝可以由 CPU 调度 GPU 拷贝引擎执行，无须 CPU 核心逐字节搬运。

未分块时，A 要等 D2H 写完才能让 HCA 读暂存区。B 要先获得目标数据就绪的证据，再发 H2D，最后让消费 kernel 排在 H2D 后。若用双缓冲分块，可以让第 i+1 块的 D2H、第 i 块的网络传输和第 i−1 块的 H2D 重叠。代价是每块另有进度、就绪和回收状态，且共享 PCIe 链路可能争用。

若要删掉 A 的 D2H，必须让 A 的 HCA 能直接读到 GPU 刚写完的源区。若还要删掉 B 的 H2D，必须让 B 的 HCA 能直接写入 GPU 将要读取的目标区。两端各自解决可达性，任一端成功都不能推出另一端也成功。

### 5.2　CUDA 指针已经是一个地址，为什么还要注册

先撤去 A 的暂存区。GPU 写源数据，网卡读源数据，两者必须找到同一批字节。图中还画了 CPU 可选的显存访问路径，第 5.5 节再解释它的用途。CUDA 统一虚拟寻址 UVA 有助于区分某个指针属于哪类分配。GPU 可解引用某个数值，不会自动让 CPU 能以普通 load 读同一显存，也不会为网卡创建 MR。

~~~mermaid
flowchart TD
    G["GPU 指令中的 CUDA VA"] --> A["GPU 地址翻译"]
    A --> H["GPU 显存中的同一组字节"]
    N["网卡中的 key 和 MR 地址"] --> M["MKey 权限和翻译"]
    M --> D["该网卡可用的 DMA 地址"]
    D -->|"经典 PCIe P2P"| B["GPU BAR1 窗口"]
    B --> H
    P["可选的 CPU 用户映射"] -->|"如 GDRCopy"| B
~~~

先沿第 2.2 节的顺序追一次读。HCA 根据 MR 得到设备 DMA 地址，平台把事务路由到 GPU 对外提供的 BAR1 地址窗口，GPU 再把窗口地址映射到显存。NVIDIA 内核 GPU 驱动管理窗口与显存之间的映射。先只追第 17 块的第 65 个字节。若首字节经窗口地址 `w₀` 落到显存位置 `v₀`，这 128 B 又恰好落在同一段线性映射内，那么访问 `w₀ + 64` 就能到达 `v₀ + 64`。注册时要把这段映射保留到相关 DMA 不再使用它为止。

下面把例子推广到多段映射。为区分显存、窗口和第 2.3 节的 MR 起点，分别用 `V_GPU`、`W` 和 `V` 表示显存字节位置的集合、BAR1 的地址范围和 MR 的数值起点。

**沿 HCA 实际访问的方向写映射。** 时刻 $t$，设 $W_t \subseteq W$ 是已映射到所讨论显存的有效窗口地址。网卡的访问到达窗口后，GPU 侧按以下关系定位显存字节。

$$
f_t: W_t \longrightarrow V_{\mathrm{GPU}},\qquad S_t=f_t(W_t)\subseteq V_{\mathrm{GPU}}.
$$

上例在这一小段上满足 `f_t(w₀ + δ) = v₀ + δ`。若该段没有别名，就能从显存位置反查对应窗口地址。对于整个窗口，反查只对已暴露的集合 `S_t` 有意义，且一个显存位置可能有多个窗口地址。

举一个小窗口的例子，假设 BAR1 为 256 MiB，显存为 24 GiB。一次只需把通信涉及的区域映射出来，无法把整块显存一一放进这个小窗口。换一批注册区间，$W_t$ 和 $S_t$ 可以变化，但不能在旧 DMA 仍在使用映射时随意改指向。实际 GPU 的窗口大小可以不同，部分空间还可能由驱动保留或由重叠注册共享。这里不假定全局一一对应。参见 [NVIDIA 对 BAR 大小与占用的说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#displaying-gpu-bar-space)。

HCA 向这些地址发出读写事务，GPU 的接口将其导向显存。**BAR1 不需要先存一份完整数据再搬到 HBM**。窗口可映射的资源有限，映射生命周期、对齐和驱动支持都重要。经典 PCIe BAR1 是本节的具体实例，新平台还可能提供其他硬件路径。

把这个例子和第 2.2.5 节的主存路径并排看。$f_t$ 只描述右下格中事务到达 BAR1 之后的那一步。

| 内存 | 第一步，HCA 的翻译 | 第二步，系统解释 DMA 地址 |
| --- | --- | --- |
| 普通主存 | 本 QP 的 PD、key、MR 地址、长度与访问类型 → DMA 段 | 按平台 IOMMU、互连和内存系统规则定位主存 |
| 本节的离散显存 | 同样的保护检查 → 注册时针对该 HCA 准备的 peer DMA 段 | PCIe 路由到 GPU 窗口，窗口再定位显存 |

表格比较主存和显存两种去向。再看本节开头那张图的显存分支，GPU 通过 CUDA 地址、HCA 通过已注册的 MR，各自找到同一批显存字节。网卡无须在每次 WRITE 时遍历 CUDA 的进程页表。接下来要解决的是注册时怎样取得表中的 peer DMA 段。

### 5.3　两条注册路线，得到同一类可执行描述

第 2.2 节注册主存时，Linux 能从进程地址找到它管理的页。换成显存，知道这 128 B 属于哪次分配、怎样维持映射的是 GPU 驱动。现在网卡驱动缺的是一份清单，逐段列出**这块 HCA 能用的 DMA 起始地址和长度**。下文的 scatter-gather（SG）表就装着这些信息。两条路线的区别在于 RDMA 栈怎样找到显存的管理者、向它取得这份清单。

**路线 A，nvidia-peermem。** `nvidia-peermem` 是 NVIDIA 提供的内核模块，负责把 RDMA 栈的显存请求转交给 GPU 驱动。在支持 PeerDirect 的内核与 RDMA 栈中，应用或库可以对 GPU 分配走相应的 MR 注册入口。识别到该区间由 NVIDIA 内核 GPU 驱动管理后，由 peer-memory 客户端取得并保持 GPU 页的有效性。随后依具体 PCI 设备做 DMA 映射，将返回的 DMA 地址填入 scatter-gather 条目，交给内核网卡驱动配置翻译条目。看 [nv_mem_get_pages](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L397-L465) 和 [nv_dma_map](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L245-L302)。后者的重要信息是传入了实际的 PCI 设备，输出来自 DMA 映射结果。

**路线 B，DMA-BUF。** Linux 提供了跨驱动共享缓冲区的通用接口。应用先让 GPU 驱动把分配包装成一个共享对象，拿到指向它的文件描述符 `fd`。把 `fd` 交给 RDMA 栈就指明了「哪块内存」。导入方还要把对象与 HCA 关联（attach），指明「谁来访问」，再为这项关联取得映射（map），才知道「用哪些 DMA 地址」。这三步都引用原来的显存。参见 [Linux DMA-BUF 导出与导入](https://docs.kernel.org/driver-api/dma-buf.html#basic-operation-and-device-dma-access)。

下列调用只表达参数关系，省略了设备能力检查、错误处理、对齐和销毁。

~~~c
cuMemGetHandleForAddressRange(&fd, gpu_base, export_len,
    CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, flags);
mr = ibv_reg_dmabuf_mr(pd, offset, length, V, fd, access);
~~~

另取一个只用于说明 DMA-BUF 偏移量的地址例子。若 `V = 0x50000000`，`offset = 0x2000`，访问 `x = 0x50000180`，则命中导出对象的偏移 `0x2180`，计算式为 `offset + (x − V)`。调用者必须满足导出粒度以及 `offset` 与 V 页内偏移一致等约束。这个例子特意让 V 独立于 CUDA 指针。fd 只在本机用于建立关系，远端只需获准访问的 MR 地址、rkey 和应用元数据。

[CUDA 13.0.3 导出接口](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__MEM.html)中，`CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE` 在支持的平台要求经 PCIe BAR1 映射，否则报错。flags 为 0 时不要从 DMA-BUF 这个名字断言硬件路径。核对 [GPU Operator 对两种驱动路线的条件](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/25.3.1/gpu-operator-rdma.html)，尤其是开放内核模块与软件版本。不能仅凭没有加载 nvidia-peermem 就判定 GDR 失败。

**源码放大镜，Linux v6.14 的普通 mlx5 MTT 分支。** [reg_user_mr_dmabuf](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1566-L1624)取得对象并准备 MR。[mlx5_ib_init_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L912-L928) 在初始化阶段就调用 [pagefault_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L820-L850)。[ib_umem_dmabuf_map_pages](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem_dmabuf.c#L15-L78) 取得映射并裁剪起止范围，最后更新网卡翻译条目。从函数名含 pagefault 推出每次 WRITE 都要走一次内核缺页处理，会误判整条路径。

**注册成本如何摊销。** 长寿命显存池常把注册、交换 key 放到初始化阶段，应用可用池内偏移指定数据，构造硬件请求时仍须还原相应的地址和 key。缓存注册结果时要识别分配的生命周期，不能只按 VA 判断，同一 VA 可能被新分配复用。释放时先停止新访问，与对端协调并排空相关在途操作，再按 API 解除注册、导出和分配关系。驱动失效回调、页表撤销与应用所有权都要有对应处理。普通设备分配、可迁移托管内存和各种内存池的导出能力也不能互相推断。

两条注册路线到这里会合。A 得到本地源 MR 的 lkey，B 把自己的目标 MR 地址、rkey 和可写范围交给 A。第 3.1 节代码中要换的是两端地址与 key 对应的内存对象。`ibv_post_send` 仍由 CPU 调用，WQE 不携带 DMA-BUF 的 fd，也无须让对端知道本机 BAR1 地址。

这也解释了为何第 3.3 节的 inline 要单独比较。若 CPU 把显存载荷拷进 WQE，CPU 必须能读到这块数据，普通 CUDA 指针未必能直接交给 CPU 的 `memcpy`。由 GPU 自己填内联段又是另一种分工。下面继续让网卡按地址取数。

### 5.4　CPU 提交一次显存直达的 D2RD

~~~mermaid
sequenceDiagram
    participant G as GPU A
    participant P as CPU A 与主存
    participant X as HCA A
    participant Y as HCA B
    participant H as GPU B
    G-->>P: 生产完成，CPU 等到对应事件
    P->>X: 主存建 WQE，更新 DBR，MMIO
    X->>P: 从主存侧取 WQE，读事务无需 CPU 执行
    X->>G: PCIe P2P Memory Read
    G-->>X: Completion with Data
    X->>Y: RC WRITE
    par 请求端
        Y-->>X: RC ACK
        X-->>P: 主存 CQE，CPU 检查
    and 目标端
        Y->>H: PCIe P2P Memory Write
        Note over Y,H: 普通 WRITE 仍缺 B 可观察的就绪通知
    end
~~~

图中两端都已撤去暂存区，CPU 泳道还包括主存里的队列。A 的 HCA 读 WQE 和写 CQE 时访问这些主存资源，CPU 无须替它转发载荷。下面改用第 4 节的 H2RH 作参照，按网卡的读写方向拆解图中的两处变化。

- **D2RH** 只换前半段。先同步 GPU 生产者，使源数据对网卡可读，A HCA 按源 MR 找到显存的 peer DMA 地址，发出读并等待返回。B 仍按主存规则写。性能若显著下降，先隔离发送端拓扑和读并发。

- **H2RD** 只换后半段。A 仍读主存，B HCA 发 posted 写到显存窗口。测量截至 A 的发送 CQE，可能漏掉 B 的通知、可见性与后续 kernel 启动成本。

- **D2RD** 组合上述变化。A 侧的读和 B 侧的写不会自动变成跨机器的 GPU load/store。中间仍有两块 HCA 各自解释地址、执行可靠传输。

因此，图中最后的 P2P 写只回答了「B 的显存能否成为落点」。普通 WRITE 仍缺第 4.4 节要求的就绪通知，第 9 节会分别由 B 的 CPU 和 GPU 完成这一交接。在讨论通知前，先确认机器上确实能走图中的 P2P 路径，以及 CPU 此时仍可能访问哪些数据。

### 5.5　怎样确认直达路径，GDRCopy 又让谁访问谁

同一 PCIe switch 下的 GPU 与网卡有机会就近交换事务。若 ACS 等策略把事务向上游重定向、需通过根端口或跨 CPU 插槽，可能额外绕行、降低读带宽或根本无法进行这类 P2P。**经过 CPU 的根复合体不等于经过主机缓冲区**。一个描述路由，一个描述是否发生了额外的数据落点和拷贝。

第 2.2.2 节用 IOMMU 翻译说明主存 DMA 地址，不能把那组平台设定直接搬到显存 P2P 上。[NVIDIA 传统 GDR 文档 §3.4～3.7](https://docs.nvidia.com/cuda/gpudirect-rdma/)要求相关设备对地址有一致视图，描述了 IOMMU 关闭或 1:1 直通的约束。[Linux PCI P2PDMA](https://docs.kernel.org/driver-api/pci/p2pdma.html)说明了桥和 ACS 的影响。对实际机器，先读拓扑、驱动能力与注册日志，再做单向测试。不要把某版硬件约束推广成共享服务器上关闭 IOMMU 或 ACS 的通用建议。

[GDRCopy](https://github.com/NVIDIA/gdrcopy) 提供的访问方向是 **CPU 直接读写映射的 GPU 内存**。例如固定一小段显存、`gdr_map` 得到 CPU 可访问的映射，依据映射信息调整偏移，再经 `gdr_copy_to_mapping` 或 `gdr_copy_from_mapping` 拷贝。它适合某些小控制字段，CPU 读映射常比顺序写更不利，还需摊销映射成本。在 CPU 辅助 IBGDA 中，CPU 可以用它读 GPU 发布的索引。即使此时 CPU 碰到了几个字节的显存，128 B 业务载荷仍可完全由 HCA 直读。GDRCopy 单独不能替代 MR、QP、门铃或远端同步。

### 5.6　载荷已经绕过主存，为什么 CPU 还在等？

回看第 5.4 节的第一步。A 的 GPU 已经算完，CPU 还要观察事件、填主存 SQ、更新 DBR、写 UAR，网卡才开始处理请求。回到开头第一问，在两端设备、拓扑、注册和权限支持时，**网卡可以直接读写显存**。这并不要求 GPU 亲自触发网卡。

接下来的对照都保留两端显存直达和跨网 RC WRITE。先问一个关于时间的问题。假如在生产 kernel 开始前就知道目的地，能否把构造 WQE 的工作提前，只在数据就绪时触发网卡？若目标要到计算结束时才揭晓，答案又会怎样变化？

## 6　改变提交分工，比较 GPU 触发与 CPU 代理

把第 5.4 节的 CPU 提交作为共同参照。第 6.2 节固定目标，比较 CPU 等事件后提交与 GPU 触发预制请求。第 6.3 节另起一条分支，撤去目标已知的前提，让 GPU 算出路由后交给 CPU 代理。两条分支最终都把第 17 块送到 B 的槽 3，区别在于发送前谁掌握哪些信息。

### 6.1　用同一个场景区分几个相似名字

设 A 处理一批输入，每条输入产生 32 个单精度数，合计 128 B。B 的下一步任务是读取其中一部分结果，逐块计算一个分数。A 和 B 事先约定好接收数组的布局，槽 3 可写。第 17 份结果就是开篇的第 17 个数据块。通信库用 PE（processing element）标识参与者，这里目标 PE 是 B。

一种分工按输入编号预先分派任务，启动 GPU 计算前就知道第 17 块要写 B 的槽 3。另一种分工要根据计算结果选择后续处理者与槽位，运行时才决定这一次恰好也写 B 的槽 3。两次写入的字节和地址可以完全相同，能提前准备的工作却不同。

**这些决定由 GPU 上的谁做？** 在 GPU 上并行执行的函数称为 kernel（核函数）。以一维启动 `route<<<64, 128>>>(...)` 为例，先看程序怎样把 8192 个线程组织起来。

| 层级 | 这次启动包含什么 | 在例子中承担的工作 |
| --- | --- | --- |
| grid（网格） | 64 个线程块 | 这一批输入共用一次启动 |
| block，又称 CTA（cooperative thread array） | 每个 CTA 有 128 个线程 | 一个 CTA 协作处理一份输入，产生一个 128 B 数据块 |
| warp（线程束） | 每个 CTA 分成 4 个 warp，每个有 32 个线程 | 硬件按 warp 调度指令，线程 0～31 属于第一个 warp |
| thread（线程）与 lane（束内位置） | 一个 warp 内的 lane 编号为 0～31 | 块内线程 0、32、64、96 都是各自的 lane 0，只有一个是块内线程 0 |

**SM（流式多处理器）是运行这些线程的硬件。** 一个 CTA 驻留在一个 SM 上，一个 SM 可以同时容纳多个 CTA。程序不能从块号推断哪一个先完成。

假设四个 warp 各算出 32 个部分和，放在块内共享内存中。全块同步后，第一个 warp 的第 `i` 个线程把四份第 `i` 项加起来，写到本 CTA 独占、已注册的全局显存 `src[块号][i]`。32 个单精度数就这样落到 HCA 能读取的 128 B 源区。128 个线程都执行最后一道块内屏障 `__syncthreads()`，随后只有 `threadIdx.x == 0` 的线程调用一次单线程通信接口。这样每块发一份结果。若改成每个 warp 的 lane 0 都发同一份，就会发四次。块内屏障也不会让另一个 CTA 等在这里。

这里的「数据块」是应用处理的字节，「线程块」是协作计算的线程集合。二者一一对应只是一种任务划分。参见 [CUDA 线程层级](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#thread-hierarchy)、[warp 与 SM](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#simt-architecture) 和 [PTX 中的 CTA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#programming-model)。

回到这 64 个 CTA。它们有的只需触发已经准备好的发送，有的要临时指定目的地。下表按这一差别整理后文会用到的名称。

| 名称 | 它提供哪层能力 | 对第二类动态目的地的意义 |
| --- | --- | --- |
| GPUDirect RDMA，GDR | 网卡直接 DMA 访问 GPU 内存 | 还需要有人构造并提交具体请求 |
| GPUDirect Async，GDA | 一组让 GPU 参与请求触发或准备的机制 | 具体能否动态填写，取决于子模式 |
| GDA-ST、GT、KT | CPU 预制，分别由 stream、graph、kernel 触发 | 可选已有模板，未预见的地址或长度需要额外准备或更新 |
| GDA-KI，也写作 GDAKI | GPU kernel 准备并发起具体工作 | GPU 可以在得到路由结果后直接形成 WQE |
| NVSHMEM IBGDA | NVSHMEM 的一种网络传输后端（transport），含具体队列和并发管理 | 将对称地址和 PE 转换为远端地址、key 和发送队列 |
| DOCA GPUNetIO Verbs | 给 CUDA 程序的网络队列与通信接口 | 可选高层 put，或显式管理 WQE、批次和 CQ |
| NCCL GIN | 更上层的 GPU 发起网络编程接口，可有不同后端 | 调同一接口仍可能走代理或 GDAKI |

这里使用 NVIDIA 的正式名称 GPUDirect。分类依据是 [GTC 2024 S61368 第 19～22 页](https://static.rainfocus.com/nvidia/gtcs24/sess/1693876934119001DqDe/FinalPresPDF/S61368_1710778532525001A5Z4.pdf#page=19)。**Kernel Triggered 与 Kernel Initiated 的分界是请求内容由谁准备。** 另一个维度是 GPU 能否直接写物理门铃。即使库把某路径归入 GPU 发起，也可能为兼容性保留 CPU 辅助门铃。

### 6.2　目标事先已知，CPU 预制 WQE，GPU 触发网卡

假设计算开始前就知道第 17 块要把 128 B 写到 B 的固定槽。CPU 可以提前填写地址、长度和 key，并安排一个排在生产工作之后的触发动作。**这里第一次不需要 CPU 在数据就绪时敲门铃。** 若提前把尚未就绪的描述符一起发布给网卡，预制就失去了应有的同步约束。

~~~mermaid
sequenceDiagram
    participant C as CPU
    participant G as GPU 流或内核
    participant N as A HCA
    participant R as B HCA
    C->>C: 准备已知目标和长度的 WQE
    C->>G: 安排触发动作和必要的等待
    G->>G: 前序计算完成，抵达触发点
    G->>N: 发布预制请求
    N->>G: 读取已就绪源显存
    N->>R: RC WRITE
    R-->>N: ACK
    Note over C,N: 按实现观察完成，确认可回收后再复用预制槽
~~~

普通 CPU 提交需要 CPU 在数据就绪之后获得控制。预制方案能把填写描述符提前，让流顺序直接衔接通信触发。它适合重复的 halo 交换、固定地址的流水线。若两个独立 CUDA 流共用按序提交的 SQ，后面的请求即使先准备好，也可能被前面的未就绪描述符挡住。可拆队列或重新安排预制顺序，代价是更多状态和回收点。

早期 [libgdsync](https://github.com/gpudirect/libgdsync) 展示了 CUDA stream memory operations 与网络工作的衔接。这里采用其设计思路，实际系统须核对当前支持的 API。把 `ibv_post_send` 放进普通 CPU 回调仍然由 CPU 执行 provider，不能据此认定为 GPU 写门铃。

如果生产结束时才知道该写 B 的槽 3 还是槽 4，触发已有的槽 3 请求不会自动把它改成写槽 4。已覆盖所有候选地址的模板可以按条件选用。若真实地址或长度无法预制，就需要在运行时填入这些字段。

### 6.3　目标由 GPU 算出，IBRC 仍由 CPU 提交

现在假设目标和偏移由 GPU 临时算出，现有模板无法覆盖。选用非阻塞发起的 put（NBI，nonblocking implicit），发起调用返回后可以继续计算，源区要保留到相应的完成条件满足。GPU 算得本次应写 B 的槽 3 后，先把「发哪 128 B、发往哪个 PE」写进软件请求环。**GPU 发布给 CPU 的是软件请求。CPU 代理构造硬件 WQE 并写门铃。**

~~~mermaid
sequenceDiagram
    participant G as GPU A
    participant P as CPU 代理
    participant X as HCA A
    participant Y as HCA B
    G->>P: 在共享请求环发布偏移、长度、PE 等
    P->>P: 解码、查句柄、构造 WR，provider 填 SQ
    P->>X: DBR 和门铃
    X->>G: 直接读显存载荷
    X->>Y: 跨网 WRITE
    Y-->>X: ACK
    X-->>P: 主存 CQE
    P-->>G: 按 quiet 等要求返回完成进度
~~~

**先跟着第 17 块走过两条队列。** 第一条是 GPU 写、CPU 读的软件请求环。GPU 交出本地地址、远端偏移、长度、目标 PE 和操作类型，128 B 载荷留在显存里。第二条是 CPU 通过 provider 写、HCA 读的硬件 SQ。CPU 代理把软件请求还原出来，按注册范围决定是否切片，构造 WR，随后走第 3 节的提交路径。CPU 还要处理完成。GPU 调用 `quiet` 等待相应操作完成时，代理需要知道等待目标并返回确认。**软件请求环上腾出了空间，只能说明代理不再需要原来的请求记录，不能据此改写源数据。**

现在让两个 CTA 各派一个线程发起通信。甲把第 17 块送到 B 的槽 3，乙把第 18 块送到 B 的槽 4。两个目的槽都已获准写入。乙先写完请求，CPU 就能先发乙吗？

看 NVSHMEM v3.4.5-0 的同一软件通道。假设环有足够空间，甲、乙依次原子取到从字节 0 和 32 开始的位置。一条普通 DMA 请求用四个 8 B 单元编码。每个单元都带一个标记，环回到同一位置时标记翻转，让 CPU 能认出这是新一轮写入。

| CPU 观察到的状态 | 代理能做什么 |
| --- | --- |
| 乙的四个单元齐了，甲的首单元还没到 | 当前读位置仍指向甲。代理检查这个位置的标记，不能拿乙的请求代替甲 |
| 甲的首单元到了，偏移 24 的最后一个单元仍是旧标记 | 已能识别操作类型，还不能拿旧单元里的目标 PE 发请求 |
| 甲的四个单元都经检查，代理已按协议处理甲 | 推进该通道的读位置，接着处理乙 |

所以即使只有一个 CPU 线程往硬件 SQ 写，**多个 GPU 生产者仍会在上游的软件环相遇**。这里由 CPU 按位置核验每个单元。第 7.4 节去掉这个中间环后，同样要防止读取半成品，检查工作会移到提交硬件 SQ 的一侧。参见[代理检查首单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L898-L945)和[等待其余单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L392-L423)。

只发一条时，GPU 写完请求就能继续计算，CPU 可以利用主机缓存和已有的 provider 批量提交。许多 CTA 同时发小请求时，即便每条请求都已写齐，代理每秒能解码、查表、提交和处理完成的数量仍然有限。到达率逼近服务率时，排队和尾延迟会放大。代理是否被调度、与 NIC 的 NUMA 距离和请求环的位置都会影响结果。

源码沿 [GPU 软件请求](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/proxy_device.cuh#L156-L239) → [CPU 解析](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L381-L435) → [IBRC 构造 WR](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1172-L1243) → [处理 CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1072-L1108) → [代理确认 quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L746-L794) 阅读。注意代理控制消息经过主机，载荷仍然可以走 GDR。

两条路的限制现在可以分别指出。预制请求把构造工作提前，却要求事先掌握足够多的参数。IBRC 可接收临时算出的参数，但每次都要等 CPU 把软件请求转成硬件请求。若保留动态目的地，又要让 GPU 自己填 WQE 和敲门铃，就得把操作网卡队列所需的地址、权限和并发规则交给它。

## 7　原生 IBGDA 由 GPU 构造 WQE、敲门铃并回收发送资源

沿用第 6.3 节的动态路由和直接 D2RD。现在撤去逐请求解码的 CPU 代理，改由 GPU 查地址、写 WQE、触发网卡并观察发送完成。这个例子还把 SQ 和 CQ 从主存移入显存，所以与 IBRC 的时间差会同时包含提交分工和队列位置的影响。先看一条请求，再让两个生产者共享队列，最后考察 GPU 不能写门铃时怎样工作。

### 7.1　CPU 先交给 GPU 哪些能力

以 NVSHMEM **v3.4.5-0、跨节点、RC、GPU handler、网卡控制缓冲在显存**为例。以下说明这个固定分支。不同版本和配置可以选择 DCI/DCT、不同控制缓冲位置或 CPU 辅助。

1. CPU 初始化运行时、建立通信参与者关系，创建并连接网卡资源，注册对称堆等内存，通过控制面交换远端地址、key 和必要的端点元数据。

2. 把 GPU 要访问的队列、计数器、查表信息组织成设备侧可读的数据结构。HCA 要能读 SQ 和 DBR、写 CQ。GPU 要能写 SQ、读 CQ。两者需要针对同一批内存各自建立合法映射。

3. 若由 GPU 直接触发，单独把网卡 UAR 的适当区域映射成 GPU 可访问的设备地址。**HCA 能访问显存**和**GPU 能写 HCA 的寄存器**是两个方向的能力。前者可用、后者不可用，正是辅助门铃模式存在的原因。

4. 热路径调用开始时，GPU 拿到可直接使用的设备指针、队列编号、容量、地址与 key 的查表信息和进度状态。它不需要在每次提交时重新通过 CPU 申请 MR 或创建连接。

参阅 [UAR 分配及映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1838-L1905)、[控制缓冲及 QP 状态](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1756-L1819) 与 [NVIDIA 的 IBRC/IBGDA 对照图](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。

### 7.2　从对称指针和 PE 到硬件描述符

第 6.3 节让 CPU 代理根据「B 的槽 3」找出远端地址。现在 GPU 要独立完成这一步。最直接的做法是预先给它一张表，按 PE 和接收数组查地址。若每个 PE 的接收对象都遵循同样的相对布局，就可以只记各个堆的起点，再用本地对象算出偏移。这是下面使用对称堆的理由。只有一个固定接收数组时，直接交换各端的数组起点也能定位槽 3。

沿用第 17 块的 128 B，但把地址示例换成设备侧对称堆。约定槽 3 距本机对称堆起点 `0x1080`。这里特意复用第 2.3 节的偏移数值，基址、内存对象和 key 都已更换。槽号与地址的对应关系来自应用约定。

设每个 PE 按约定在对称堆的相同相对位置分配接收槽。A 的堆基址为 `0x40000000`，B 的为 `0x90000000`。A 传给 put 的对称目的指针为 `0x40001080`，目标 PE 是 B。简化到单一连续堆、相同偏移布局，可写成

~~~text
offset    = 0x40001080 − 0x40000000 = 0x1080
remote_va = 0x90000000 + 0x1080     = 0x90001080
~~~

A 给出的是自己地址空间里代表该对称对象的指针。运行时知道目标是谁，因而能找到 B 的堆基址、该段对应的 rkey，并按所选网卡查源 lkey。这个算式不要求两边指针数值相同。若跨注册范围，库可能先把一次 put 拆成多个 WQE。第 3 节中「一个 WR 产生一条 WQE」的例子仍成立，只是一个高层调用未必只有一条底层请求。

继续跟踪第 6.3 节的 NBI 分支。调用返回后发起线程可以继续计算，但尚未获得复用源区的许可。先追到第 7.5 节的本地回收，再在第 9.4 节对照另一种带信号的阻塞调用。

同节点若有直接 peer 映射，某些 NVSHMEM 调用会选 GPU 直接复制。跨节点才沿本文选定的网络路径分派。先看[本地 peer 判断](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/common/nvshmemi_common_device.cuh#L493-L516) 和 [远端 NBI 分派](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/transfer_device.cuh#L175-L185)。

[QP 选择](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1853-L1861)会检查是否启用了 RC 以及目标身份。RC 的连接已记录目标，非内联单 SGE 的 [GPU 填 WQE 分支](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705)和用户态 provider 同样填 CTRL、RADDR、DATA 三段。换成动态连接 DCI 时还要提供目标信息，例如地址向量，段数可变。第 3.1 节的 48 B 描述符算例适用于这里选定的普通 RC 路径。

将算出的地址放回第 3.1 节的三段。CTRL 填 A 上连向 B 的本地 QPN、队列位置与 WRITE 命令，RADDR 填 `0x90001080` 和 B 的 rkey，DATA 填 128、A 的源显存地址与 lkey。这里假设两个区间各自落在一个注册范围内。原来 CPU 生成的硬件描述符，现在由 GPU 直接填好。

### 7.3　GPU 如何把刚写好的 WQE 交给网卡

~~~mermaid
sequenceDiagram
    participant S as A 的 GPU 线程
    participant Q as A 显存中的队列与源区
    participant X as A HCA
    participant Y as B HCA
    participant B as B 显存
    S->>S: 同步生产者，解析 PE、地址和 key
    S->>Q: 预留槽并构造一条或多条 WQE
    S->>Q: 推进连续就绪进度，按需更新 DBR
    S->>X: 有序写入映射的 UAR 门铃
    X->>Q: P2P 读 WQE
    X->>Q: P2P 读独立的 128 B 源区
    X->>Y: RC WRITE
    par 目标放置
        Y->>B: P2P 写显存
    and 本端完成
        Y-->>X: ACK
        X-->>Q: 写完成进度
        S->>Q: 需要回收或 quiet 时检查
    end
~~~

对照第 5.4 节，两块 HCA 之间的载荷和 B 的目标写没有改变。按第 1.2 节的四个动作逐项看，GPU 算出目的地、把请求写入显存 SQ、经 UAR 触发网卡、在需要时从显存 CQ 读完成进度。这就回答了开头第二问。**从决定目的地到通知网卡，A 的 GPU 都能在运行时独立完成。**CPU 仍在初始化时建立资源，B 也还需要自己的消费协议。

保持普通门铃和非内联，两个方案都要先取描述符、再取源数据。变化在于第一次读从主存移到显存。只有把对照组改成 CPU BlueFlame 推送时，才可能相对于该对照组多出一次取 WQE 的依赖。图里只跟踪一个提交者。再让其他 GPU 线程块也写同一个 SQ，就必须解释网卡如何避开尚未填完的槽。

### 7.4　两个 CTA 共享一条 SQ，为什么原子取号还不够

沿用第 6.3 节的两份结果。这次甲、乙的代表线程直接往硬件 SQ 填 WQE。它们都发往 B，假设只有一块网卡，A 到 B 只配一条 RC QP。于是两个线程即使写不同的远端地址，也要使用同一条本地 SQ。配置多条 QP 时，库可以按 CTA、SM 或 warp 编号选择队列，多个生产者仍可能选中同一条。可核对[这个版本的 RC 选择函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1815-L1851)。

| 谁调用单线程 put | A 要发的业务数据 | B 已授权的目的地 | A 本地 SQ 的逻辑位置 |
| --- | --- | --- | --- |
| CTA 甲的线程 0 | 第 17 块，128 B | 槽 3 | 100 |
| CTA 乙的线程 0 | 第 18 块，128 B | 槽 4 | 101 |

甲、乙各自先做第 6.1 节的块内同步。这样甲的代表线程知道自己的 128 B 已经准备好，仍然不知道乙填 WQE 的进度。这里先假设每条 WRITE 只占一个 64 B 基本块（WQEBB），无切片、无额外指令。**100 和 101 按发送队列的基本块计数**，与数据块编号、接收槽编号各自独立。

#### 7.4.1　先拿到位置，再确认可以写

假设 SQ 有 128 个基本块。先把环展开，逻辑编号 `k` 落在物理位置 `k mod 128`。甲、乙对同一计数器做原子加一，每次取回加之前的值。甲拿到 100，乙拿到 101，下一次就会分到 102。只要物理位置可用，两人就能并行填写各自的 WQE。

取号只保证编号不同。下一圈的 228 和这一圈的 100 都落在物理位置 100。若网卡还在使用旧指令，新的生产者即使取到了 228 也得等。代码[先取号](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1945-L1970)，再[检查旧位置能否复用](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1715-L1732)。本轮假设 100 和 101 都已可写。

#### 7.4.2　乙先写完，网卡为什么还得等甲

本例网卡按 SQ 顺序取工作。用一个数字表示「这次可以取到哪里」，约定它是**结束位置，不含该位置**。若先前已通知到 100，这次通知到 102，新增的就是 `[100, 102)`，包括甲和乙两条。乙没法用这个数字单独表达「只取 101，跳过 100」。这里的原生 IBGDA 把新末端的低位编码进门铃。第 3.2 节普通 CPU 路径的 8 B 取自 WQE 控制段，两条路径交付连续区间的要求相同，门铃编码各按实现解释。

先看两个数。`resv_head` 是下一个可分配的编号。`ready_head` 是从队首连续准备好的区间末端，也就是第一个还没接上的位置。假设之前的工作均已处理，从 100 开始。

| 发生的事 | `resv_head` | `ready_head` | 现在能向网卡多交哪些指令 |
| --- | --- | --- | --- |
| 甲取到 100，填到一半暂停 | 101 | 100 | 无 |
| 乙取到 101，先填完 | 102 | 100 | 无。100 还缺字段 |
| 甲填完并按要求发布自己的写入，推进就绪位置 | 102 | 101 | 最多交出 100 |
| 乙发现前一段已接上，推进就绪位置 | 102 | 102 | 如果尚未敲铃，可一起交出 100 和 101 |

第二行若直接拿 `resv_head = 102` 敲门铃，HCA 可能把甲刚写的新目标地址和上一圈的旧源地址拼成一条请求。甲乙即使从未写过同一个字节，这个错误仍然会发生。

源码怎样把第二行挡住？[ibgda_submit_requests](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1649-L1696) 使用原子比较并交换（CAS）。乙尝试「仅当 `ready_head` 等于我的起点 101 时，才把它改为 102」。读到 100 就保持原值并重试。甲先把 100 推到 101，乙才会成功。若甲长期停顿，已经填好的乙也被堵住，这就是这条共享 SQ 上的队头阻塞。

**还要保证谁能看到这些写入。** 数字按顺序变化，只证明两次更新有先后。若乙最终代甲敲铃，甲写的描述符也必须对网卡可见。跨 CTA 共享时，这个版本要求每个写入者在推进就绪位置前执行规定的内存屏障。乙事后的屏障无法替甲补上这一步。第 6.1 节的块内同步解决的是生产源数据时同一 CTA 内的协作，作用范围也不同。

至此两条 WQE 都可以交给网卡。究竟由谁敲铃、敲几次，还没有决定。

### 7.5　两条 WQE 都准备好了，谁来敲门铃

**先区分两种次序。** 甲必须先把就绪位置从 100 推到 101，乙才能推到 102。但甲推进后可能立刻暂停，乙完全可能先走到写门铃的代码。第 7.4 节保证了前一种次序。后一种次序需要另外处理。

#### 7.5.1　什么时候可以少敲一次

先按第 7.4 节表格中的顺序走一遍。假设合批阈值为 32，甲做判断时乙已取号，后面没人继续取号。甲把就绪位置推到 101，看到已经分配到 102，100 到 101 也没有跨过下一个 32 的倍数 128，于是先不敲铃。乙随后把就绪位置推到 102，追上了分配位置，一次门铃就能交出两条 WRITE。

如果这次只有甲一条呢？甲准备好时，就绪位置和分配位置都是 101。它自己就会尝试敲铃，无须再等 31 条。若新请求源源不断，还可以在越过批次边界或本次提交量达到阈值时尝试发布。三项条件满足任一项即可，见[发布条件](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1682-L1696)。

#### 7.5.2　甲要报 101，乙已经报过 102，怎么办

现在只把合批阈值改为 1，让两人都满足发布条件。`prod_idx` 记录这条 QP 上软件已经选定要提交到哪里，初值为 100。每个线程都有一个局部候选值 `candidate = 本段起点 + 占用的基本块数`。甲算出 `100 + 1 = 101`，乙算出 `101 + 1 = 102`。即使共享的 `ready_head` 后来变成 102，甲手里的候选值仍是 101。下面只看原生 IBGDA，即 GPU 自己写硬件门铃的分支。

| 顺序 | 谁做了什么 | `prod_idx` | 软件向 UAR 发出什么通知 |
| --- | --- | --- | --- |
| 1 | 甲已把就绪位置推到 101，拿着候选值 101，在拿锁前暂停 | 100 | 无 |
| 2 | 乙把就绪位置推到 102，先拿到这条 QP 的提交锁 | 100 | 无 |
| 3 | 乙将软件记录从 100 提到 102，更新 DBR，写门铃，释放锁 | 102 | 到 102，包含 100 和 101 |
| 4 | 甲恢复，拿锁，发现自己的 101 小于已记录的 102，直接释放锁 | 102 | 无 |

甲的第 17 块照常发送。**跳过的是甲迟到的那次通知。** 乙通知到 102 时，甲的位置 100 已经包含在内。若甲再写回 101，就会把较旧的位置放到较新的通知之后。

比较大小和加锁各保护什么？分别去掉一项，看看会出什么错。

- **只加锁，拿到锁就写。** 第 4 步仍会发生。锁保证两人轮流写，无法保证拿锁的顺序与候选值的大小一致。
- **只原子取最大值，随即在锁外写设备。** 换一种停顿位置。甲先把软件记录从 100 改成 101，尚未写 DBR 就暂停。乙把它改成 102 并敲铃。甲回来继续执行先前通过的判断，仍可能写出旧的 101。内存里的计数始终递增，两次设备写却反了。

所以[原生提交函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1603-L1627)把判断与设备写放进同一个临界区。下面是跨 CTA 共享时的逻辑，省略类型、地址和字节序。

~~~text
拿到本 QP 的提交锁
old = atomicMax(&prod_idx, candidate)    // 留下较大值，返回更新前的值
如果 candidate > old
    按该路径要求定序
    更新内存中的 DBR
    再次定序
    向 UAR 写门铃
释放提交锁
~~~

`atomicMax` 在这里同时完成比较、更新和取回旧值。要理解上面的竞态，可以假设所有写入者都受同一把锁保护，在锁内比较后决定是否更新。实际代码还要处理其他线程在锁外读取进度时的并发与内存序，不能由这个简化模型推断可以直接换成普通读写。

这里软件先更新 `prod_idx`，之后才执行 MMIO。即使看到 `prod_idx = 102`，也不能单凭这个读数断言设备已收到通知。锁只覆盖这一段提交工作，甲、乙仍能并行填 WQE。若改为从填第一笔开始就持锁，就更接近第 3.2 节的 CPU 做法，代价是把填不同槽的时间也串行化。

[DBR 和门铃的写法](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1570-L1601)还有两个细节。软件比较展开后的完整计数，设备字段只编码生产位置的低 16 位。这里写往 UAR 的 8 B 包含生产位置和 QPN，变量名虽含 `bf`，这次没有推送完整 WQE。[屏障的具体实现](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L186-L219)取决于内存位置和作用域。

#### 7.5.3　通知到 102，为什么还不能覆盖 100

在上表第 3 步，网卡可能才刚准备读取 100。此时若允许下一圈的 228 写进来，甲的指令就会被覆盖。还需要第四个位置 `cons_idx`，记录软件已根据成功完成确认可以回收的范围。

| 这条 SQ 上的事件 | 预留 `resv_head` | 连续就绪 `ready_head` | 提交记录 `prod_idx` | 可回收 `cons_idx` |
| --- | --- | --- | --- | --- |
| 开始，旧工作全已回收 | 100 | 100 | 100 | 100 |
| 乙先填完，甲仍未填完 | 102 | 100 | 100 | 100 |
| 两条均就绪，尚无人提交 | 102 | 102 | 100 | 100 |
| 乙已敲铃，尚未检查完成 | 102 | 102 | 102 | 100 |
| 已确认成功完成覆盖 101 | 102 | 102 | 102 | 102 |

这张表记录逻辑时刻的状态。对正常运行的这条原生 SQ，把回绕计数展开后，有 `cons_idx ≤ prod_idx ≤ ready_head ≤ resv_head`。容量为 128 时，位置 `k` 可覆写旧槽的条件是 `k < cons_idx + 128`。倒数第二行代入 `228 < 228`，不成立。最后一行代入 `228 < 230`，228 和 229 都能写了。若只确认到末端 101，在这两个位置里就只能写 228，写 229 还得等。

**门铃次数和完成报告次数分开算。** 这里两个线程分别发起单条普通 RC put，各自都可能在本组末条 WQE 上[请求 CQ 更新](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L2170-L2197)。共用一次门铃仍能有两个完成更新。这个版本启用 [collapsed CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1176-L1188)，软件可以从最新进度判断先前的工作是否完成。若首次检查就读到了覆盖 101 的成功进度，仍可一次回收两个位置，无需逐条取回两个 `ibv_wc`。

[轮询代码](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L455-L574)把设备报告的 WQE 编号换算成不含末端的进度，并处理低位回绕。例如本轮报告 101，对应的末端就是 102。队列快满时，即便发起的是 NBI，下一次取槽也可能等在这里。[单 QP quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1698-L1713)则取当时的 `ready_head` 作为等待目标，再查完成。

**若甲没敲铃就调用 `quiet`，谁让它等到完成？** 回到阈值 32 的例子。假设甲读到 `ready_head = 101`，此时 `prod_idx = 100`，乙已经取号但还没接上。甲等的是覆盖位置 100 的完成。[这段轮询](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L505-L514)会先等提交进度赶上目标，再检查设备完成计数。按这个时序，乙必须继续推进到 102 并敲铃，甲才有机会等到自己的完成。乙迟迟不推进，甲也可能卡住。

回到上表，`cons_idx = 102` 只说明 A 已回收这段 SQ 空间。第 7.2 节的应用要复用 NBI 源区，仍需完成相应的 `quiet` 并同步复用者。要再次写 B 的槽 3，还得等第 9 节的消费回执。

#### 7.5.4　换成 CPU 代理，哪些问题还在

把甲、乙想成任意两个生产者。共享有界环时，先问谁分配位置、谁确认旧位置能复用。再问谁检查新内容完整可见、谁按正确次序通知消费者。最后问消费者用什么证据归还空间。下面每一行都可以拿「甲慢、乙快」来检验。

| 路径 | 甲、乙在哪里相遇 | 谁防止半成品被消费 | 谁通知 HCA |
| --- | --- | --- | --- |
| 第 3.2 节，两个 CPU 线程共享 SQ | 硬件 SQ | 普通 mlx5 provider 用 SQ 锁把填队列到提交串起来 | 当前持锁的 CPU 线程 |
| 第 6.3 节，IBRC 单代理写这条 SQ | GPU 到 CPU 的软件环 | CPU 按读位置检查本轮标记，恢复完整请求后才填硬件 SQ | CPU 经 provider 提交 |
| 第 7.4～7.5 节，原生 IBGDA | GPU 直接写硬件 SQ | GPU 各自填槽，按连续前缀发布，再串行处理门铃 | 取得提交锁且带来新进度的 GPU 线程 |
| 第 7.6 节，CPU 辅助 IBGDA | GPU 仍共享硬件 SQ，另有共享进度值 | GPU 仍要排除空缺，再把递增的末端交给 CPU | CPU 只对新的进度敲铃 |

如果单个代理独占硬件 SQ，这一层没有两名提交者争着敲铃，但上游可能有许多生产者。若多个代理共写同一条 SQ，又要在这一层协调。也可以把甲、乙分到不同 QP，减少彼此等待，代价是维护更多队列和完成状态，跨队列需要的顺序也要另外保证。可对照[多 QP 的完成与排序处理](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3419-L3483)。

### 7.6　CPU 辅助的 IBGDA 到底还剩多少 CPU 工作

若 GPU 无法直接写 UAR，第 7.1 节第 3 项就不再成立。沿用第 7.4 节已经填好的 100 和 101，GPU 能写 SQ、读完成，HCA 也仍能读显存。GPU 把可发布的末端 102 交给 CPU，由 CPU 更新 DBR 并敲门铃。在下面这个实现中，DBR 的位置也随之改变。

~~~mermaid
sequenceDiagram
    participant G as GPU A
    participant S as 共享进度槽
    participant C as CPU 辅助线程
    participant X as A HCA
    G->>G: 填好硬件 WQE，推进连续前缀
    G->>S: 系统范围发布新的生产位置
    C->>S: 轮询并与上次位置比较
    C->>X: 更新主存 DBR，定序后写 UAR
    X->>G: 读 WQE 和业务数据
    Note over X,G: 网络完成后 HCA 更新 CQ，GPU 观察
~~~

查看 [GPU 发布索引](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1630-L1648) 和 [CPU progress 循环](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492)。CPU 在这里按队列检查递增位置，更新 DBR，执行 release fence，再写 UAR。它不必重新解析每个远端地址，也不必再次生成数据段。

再让甲的 101 晚到。第 7.5 节原生分支在锁内直接写设备，这个分支改为让 GPU 先对 `prod_idx` 取原子最大值，有新进度时再用 `atomicMax_system` 更新 CPU 也能观察的共享位置。如果甲通过了第一处判断却停在第二处更新前，乙已经把共享位置推到 102，甲再尝试写 101 也会留下 102。CPU 每次把读数和上次已经敲过的进度比较。若从 100 直接读到 102，就只敲一次。若先读到 101 并敲铃，稍后才读到 102，就敲两次。共享位置已经是 102 时，CPU 可能还没轮询到它。

| v3.4.5-0 的 handler | GPU 发布到何处 | 谁实际写 UAR | 一个可观察差别 |
| --- | --- | --- | --- |
| `gpu` | GPU 侧直接提交通路 | GPU | 无需逐批 CPU 代敲 |
| `cpu` | GPU 内存中的共享索引，CPU 通过 GDRCopy 读 | CPU | CPU 读显存控制量 |
| `cpu_host_memory` | 主机侧共享索引 | CPU | GPU 向主机发布控制量 |
| `auto` | 按可用能力选择 | 需查看实际选择 | 环境变量本身不能证明走哪条路 |

[固定版本参数定义](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/common/env_defs.h#L123-L154) 中 `NVSHMEM_IBGDA_NIC_HANDLER` 和 `NVSHMEM_IBGDA_FORCE_NIC_BUF_MEMTYPE` 是不同变量。SQ、CQ 等控制缓冲也可能映射主存。CPU 辅助路径的 QP DBR 在主存。确认实际路径时要同时核对 transport、handler、控制缓冲和 payload MR 的位置。只看到 GPU 内存分配、进程有 CPU 线程或设置了某个环境变量，都不足以下结论。

因此，同样看到 CPU 忙轮询，先看它拿到的输入。第 6.3 节 IBRC 的 CPU 读到的是「把这 128 B 写往 B」，还要生成硬件请求。这里的 CPU 读到的是「这条 SQ 已就绪到 102」，请求本身已经写好。第 5.5 节的 GDRCopy 可以服务于后者的索引读取，不改变业务载荷的路径。

## 8　换成 GPUNetIO 或 NCCL GIN，如何认出实际提交路径

第 6～7 节从已知分工推演路径。现在反过来，从一个设备侧 `put` 追到最后写 UAR 的执行者。仍以跨节点直接写显存为例，但先放下第 7 节固定的 NVSHMEM 版本和队列配置。第 8.1 节看 GPUNetIO 如何操作队列，第 8.2 节再看上层库何时选用它。

### 8.1　从队列 API 观察 GDAKI

这里讨论 GPUNetIO **Verbs RC 单边操作**，不把原始以太网收发包样例当成 RDMA WRITE。根据 [NVIDIA-DOCA/gpunetio](https://github.com/NVIDIA-DOCA/gpunetio) 的控制流程，CPU 打开设备、分配 PD、注册 MR，建立 GPU 句柄并用 DOCA Verbs 创建和连接 QP、CQ。`doca_gpu_verbs_export_qp` 和 `doca_gpu_verbs_export_cq` 给设备侧准备可用的对象。随后 CUDA kernel 用这些对象操作队列。

高层 `doca_gpu_dev_verbs_put` 隐藏了一些并发和队列细节。要理解低层路径，可以把[官方代码示例](https://developer.nvidia.com/blog/doca-gpunetio-gda-ki-unified-gpu-networking/)缩成下列单生产者伪代码。函数名是阅读线索，参数已简化，不可直接编译。

~~~text
slot = reserve_wq_slots(qp, 1)             // 获得不会与其他生产者冲突的槽
wqe  = get_wqe_ptr(qp, slot)              // 队列中的设备可写地址
wqe_prepare_write(wqe, dst, rkey, src, lkey, n, CQ_UPDATE)
确保数据及描述符已按库的作用域要求发布
submit(qp, next_producer_index)           // 触发网卡，可能交由辅助线程
poll_cq_at(send_cq, completion_target)    // 等到覆盖本次工作的进度
~~~

对照第 7.4 节，`reserve_wq_slots` 对应取号和等待可用，`wqe_prepare_write` 对应填槽，`submit` 承担发布。仅凭最后这个函数名还不能判断 GPU 是否亲自写了 UAR。要继续看它选择的门铃处理方式（handler）。

第 6.1 节由一个 CTA 产出一份结果。这里换一个任务，一个完整 warp 已经有 32 份独立数据要发。假设所选低层接口允许这样分工，每条描述符占一个基本块，代表线程一次为 32 条请求保留 `[100,132)`。lane 0 填 100，lane 1 填 101，依次到 lane 31 填 131。沿用深度 128，最后四条回绕到物理位置 0～3。若 lane 0 先填好就直接提交 132，lane 31 还没写完，就重现了第 7.4 节的空缺。先按接口要求让所有参与者完成写入、同步并保证可见，再由约定的代表提交整段。假设之前的位置都已连续就绪，这 32 条请求只用一次通知。若另一个 warp 负责的 99 还没填完，本 warp 内同步再多次也不能越过它直接报 132。

**调用接口的线程范围要看接口约定。** 要求整个 warp 参与的调用由全体相应线程进入，即使库内部最后只选一个 lane 写门铃。只有允许单线程调用的那一步才能由代表单独执行。也不要在同一队列上任意混用库代管索引和调用者自行维护索引的路径。

[DOCA 3.6.1 API 参考](https://networking-docs.nvidia.com/doca/archive/3-6-1/gpunetio-api-reference)给出一个重要硬件例外。普通 GPU SM 模式直接敲门铃，CPU proxy 模式需要 CPU 持续调用 `doca_gpu_verbs_cpu_proxy_progress`，该版 GPU BlueFlame 路径标为实验性。ConnectX-8 在探测到 Reliable Doorbell 支持、创建 QP 时启用对应属性并选择 `GPU_SM_NO_DBR` 后，可以跳过发送侧 QP DBR 更新。省去一条进度写并没有取消发布顺序，也不意味着 CQ 的所有记录都不再需要。

### 8.2　从 NVSHMEM 和 NCCL GIN 各自的 put 追到实际后端

~~~mermaid
flowchart TD
    A["GPU 上层调用"] --> N["NVSHMEM put"]
    A --> C["NCCL GIN put"]
    N --> P["IBRC 代理"]
    N --> I["IBGDA"]
    N --> D["另选 GPUNetIO transport"]
    C --> K["GIN GDAKI 后端"]
    C --> H["GIN Proxy 后端"]
    D --> V["启用 GPU 路径时使用 GPUNetIO Verbs"]
    K --> V
~~~

[NVSHMEM 3.7.0 发行说明](https://docs.nvidia.com/nvshmem/release-notes-install-guide/prior-releases/release-3700.html)记录了新增的 GPUNetIO transport。要使用其 GPU 发起路径，还要区分 `NVSHMEM_REMOTE_TRANSPORT=gpunetio` 与 `NVSHMEM_GPUNETIO_ENABLE_GDAKI=1`，并核对[对应的 handler 和队列参数](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)。第 7 节固定的 3.4.5 代码不包含这个新后端。

对 NCCL GIN，也要继续往下看[设备侧 GDAKI 后端](https://github.com/NVIDIA/nccl/blob/master/src/include/nccl_device/gin/gdaki/gin_gdaki.h)或代理后端。即使都能动态发请求，不同库对地址查找、并发保护、通知、错误与完成范围的处理会改变性能。对一个算子做决策时，要记录实际版本和实际后端，不宜只报告「用了 GPU 发起」。

**从调用名走到执行者。** 例如看到 NVSHMEM 的 `put`，先确认目标是否走跨节点后端，再查传输后端是 IBRC、IBGDA 还是 GPUNetIO。若为 IBGDA，按第 7.6 节确认实际 handler。若为 GPUNetIO，核对 GPU 路径是否开启、最终是谁触发。看到 GIN 则从 GIN 的后端分派开始。把结果填回第 1.2 节的四栏，分别记录谁决定目标和时机、谁写 WQE、谁触发网卡、谁检查发送完成。仅凭上层调用名无法确认的项应留空。

至此，A 端由谁提交已经可以判定。无论哪个后端负责，A 侧看到完成都不能直接用作 B 侧 GPU 的读取条件。下面专门补上第 5.4 节图中目标端缺失的事件。

## 9　让 B 真正读对数据，给出两套闭环协议

前面追到 A 的发送完成，还没让 B 的 GPU 读槽 3。现在保留 128 B 的直接 D2RD，放宽「只发一条普通 WRITE」的限制。第 9.2～9.3 节由 A 的 CPU 提交带立即数的 WRITE，再由 B 的 CPU 核验通知、处理可见性并启动消费 kernel。第 9.4 节由 GPU 发出带信号的 put，让 B 已经运行的线程块等待。两者连通知和消费方式也一起改变，不能用时间差单独衡量门铃开销。

### 9.1　先把需要的因果边写出来

~~~mermaid
flowchart TD
    A["A 完成第 e 代数据生产"] --> V["A 对外发布，HCA 可正确读取"]
    V --> W["HCA 取数并跨网发送"]
    W --> R["B HCA 接受请求"]
    R --> X["A 收到覆盖请求的确认"]
    X --> S["原始 verbs 分支：A 成功 WC 允许复用非内联源"]
    R --> P["B 数据放置，另由协议提供有序通知"]
    P --> F["满足目标消费者可见性"]
    F --> G["B 读取第 e 代"]
    G --> C["消费完毕，B 归还 credit"]
    C --> D["A 才可覆盖同一目标槽"]
~~~

图中分出两条依赖。A 何时可复用源区，看本地完成分支。B 何时可读、A 何时可覆盖目标槽，看目标放置和回执分支。图中 A 侧采用原始 verbs 的非内联操作。第 9.4 节换用 NVSHMEM 后，应用按库的源缓冲复用契约判断，无须自行轮询 CQ。B 侧的通知是本节额外引入的条件，普通 WRITE 不会自动产生它。

图里故意没有从「A 成功完成」直接连向「B 读取」。通知必须与数据建立明确关系。例如 A 在一个 QP 发数据，另一个 QP 写 flag，即便 CPU 先调用前者，B 仍可能先看到 flag。相反，先建立交付顺序也不能代替目标 GPU 所需的内存可见性。

### 9.2　协议一，CPU 提交的直接 D2RD

先延续第 5.4 节的 CPU 提交。将普通 WRITE 替换成 WRITE WITH IMMEDIATE。假设单 RC QP、单硬件写路径、无放宽顺序、正确注册、每槽一代在途。双方约定 32 位立即数高 16 位是槽号，低 16 位是代次。以槽 3 的第 1 代为例，编码是 `0x00030001`，发送前转为网络字节序。`wr_id = 17` 仍只在 A 本地标识请求。示例限制在代次回绕之前，长期运行需另行约定回绕与重连规则。

1. B 预投接收 WR 并向 A 发放可用槽。发放时 B 保证没有旧 kernel 仍在使用该槽。B 的目的 MR 和接收通知资源分别准备。

2. A 在生产 kernel 之后、同一 CUDA 流记录事件。若源数据由多条流产生，先让记录事件的流等待所有相关流。CPU 等 `cudaEventSynchronize` 成功后再提交。这样不会在 kernel 刚启动时就让 HCA 读半成品。

3. A 投递带立即数的 signaled WRITE。A 收到成功发送 WC 后，可以复用对应非内联源区。B 收到成功接收 WC 后，核验 `IBV_WC_RECV_RDMA_WITH_IMM`、立即数有效标记、网络字节序、槽号与代次，并及时补接收资源。

4. 这条路径要求平台保证接收完成与对应的数据放置有序，使 B 可以开始第 9.3 节的可见性处理。若这一前提没有得到保证，不能仅凭立即数启动消费。若通知线程与提交 CUDA 的线程不同，做线程间同步。持有目标 CUDA 上下文的线程按下文检查可见性范围，再提交一个**新**的消费 kernel。不要让旧 kernel 一直无协议地读写这块区域。

5. B 确认消费 kernel 完成后，才经可靠控制通道归还该槽本代的 credit。A 核对代次再复用目的槽。只补 RQ 而提前归还数据槽，会让快发送端覆盖慢消费者。

如果坚持普通 WRITE，就必须另行建立有保证的就绪事件。一种思路是同一有序传输路径上的后续通知操作，为 B 提供明确的接收完成，并确认其对前面数据的排序范围。不能只在 A 看到本地 WC 后立即通过独立 TCP 通道发一个字节，便断言所有平台的远端 GPU 都已可读。

**走完槽 3 的一轮。** A 查回 `wr_id = 17` 的成功 WC 后可以填下一块源数据。B 收到 `0x00030001` 并完成下一节的可见性处理后，才让 GPU 读取槽 3。即使 A 的下一块源数据已经准备好，仍要等 B 读完并交还槽 3 第 1 代的 credit，才能发往槽 3 第 2 代。

### 9.3　CUDA 可见性究竟补哪一步

[NVIDIA 的同步说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#synchronization-and-memory-ordering)指出，和外部 DMA 并发运行的 GPU 工作可能看到旧值、局部更新或乱序。把这一现象完全归结为「某一级 L2 没有被刷掉」过于具体。应用真正能依赖的是设备、映射、顺序域、同步 API 及其作用域的组合。

先跟 B 的 CPU 走一遍。假设它已核验槽 3 第 1 代的接收完成，平台也满足第 9.2 节的放置顺序。接下来只有拥有这块显存的 CUDA 上下文要读。若设备的原生顺序已覆盖这个范围，就可以提交新的消费 kernel。若没有覆盖，但支持主机端 flush，就要先在正确的上下文中执行 flush 并确认成功。假如一开始还没有到达证据，提前执行 flush 不能替代等待第 1 代。

把这个判断推广到不同的读取者，先用表中前两行确定范围，再用后三行选择动作。

| 条件 | 行动 |
| --- | --- |
| 只要求拥有数据的 context 能读 | 所需范围取 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_OWNER` |
| 其他 CUDA 设备上下文也要观察 | 按实际需求取 `…TO_ALL_DEVICES`，同时检查访问权限 |
| `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WRITES_ORDERING` 已覆盖目标范围 | 显式 flush 在这个范围内是空操作，可省略 |
| 原生顺序不足，且 `…FLUSH_WRITES_OPTIONS` 支持 HOST | 以当前 context 为目标调用 `cuFlushGPUDirectRDMAWrites`，检查返回成功 |
| 原生顺序不足，也没有所选 flush 能力 | 改用平台明确支持的同步协议、库路径或主机中转，不能假设等待足够久就有保证 |

[CUDA 设备 API](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__DEVICE.html)还专门说明多个硬件路径可属于不同排序域。同时使用时，即使设备回报很强的原生范围，也要自行保证路径间顺序。flush 不负责等待尚未到达的未来消息。另一种可用手段是设备支持的 stream wait 加 `CU_STREAM_WAIT_VALUE_FLUSH`，其保证依赖写操作在等待条件满足前已确保到达设备，详见[枚举与先决条件](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-driver-api/group__CUDA__TYPES.html)。

传统注册路线涉及的 `CU_POINTER_ATTRIBUTE_SYNC_MEMOPS` 约束相关 CUDA 内存操作的同步行为，避免某些本来可能异步返回的路径与外部访问冲突。它不能通知远端，也不能使已在执行的消费 kernel 自动同步。类似地，GPU 生产者自己执行 fence 并不等于所有其他线程已经完成生产。要先把所需生产者纳入同步范围。

这一步结束后，回到第 9.2 节第 4 步提交消费 kernel。第 5 步要等这个 kernel 真正读完。flush 返回本身还不能归还 credit。

### 9.4　协议二，两个 GPU 用 NVSHMEM 的信号协作

现在保留第 7.3 节的原生 IBGDA 提交方式，把第 7.2 节的普通 NBI put 换成阻塞式 `nvshmem_putmem_signal`。A 以调用返回判断源区能否复用，B 则在常驻 kernel 中等待配套的信号。这里没有第 9.2 节的立即数，也不走 CPU 核验接收 WC 后启动新 kernel 的流程。在槽 3 的对称数据区 `dst` 之外，再分配两个独立、对齐且互不重叠的 64 位对称信号。B 本地的 `ready` 表示已交付的代次，A 本地的 `credit` 表示 B 已读完的代次。两者初值为 0，初始槽为空。每端各用一个一维 CTA 负责这个槽，从 `e = 1` 开始，代次不回绕。

注意这里的两个 CTA 分别在 A 和 B 上。第 7.4 节的甲、乙都在 A 上，竞争同一条 SQ。这里 A 和 B 各用一个 CTA，通过远端信号交接一个数据槽。每个 CTA 内只有块内线程 0 执行下列单线程通信调用，其余线程也要参加块内屏障。以 B 为例，第一道屏障让其他线程等线程 0 确认数据已交付，第二道让线程 0 等全体读完才归还槽位。两端之间靠 `ready` 和 `credit` 传递进度，`__syncthreads()` 只约束本块。

令 `e = 1` 对应第 17 块，`n = 128` 表示字节数。B 的 `ready` 按应用代次计数，A 的 `ready_head` 按 SQ 基本块计数，看到其中一个不能推出另一个的值。下面两段代码分别在 A、B 的常驻 kernel 中并发执行，各展示循环中的一轮。假设启动方式满足所用 NVSHMEM 同步接口的要求，两个 CTA 均可取得执行进度。反向回执用 [NVSHMEM 的信号更新操作](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)。省略初始化、异常和最终退出时的资源清理。

~~~cpp
// A 端生产 CTA。先等上一代读完，再生产本代数据。
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(credit, NVSHMEM_CMP_EQ, e - 1);
}
__syncthreads();
produce_my_part(src);
__syncthreads();
if (threadIdx.x == 0) {
    nvshmem_putmem_signal(dst, src, n, ready, e, NVSHMEM_SIGNAL_SET, pe_B);
}
__syncthreads();  // blocking put 已返回，其他生产线程也可复用源
~~~

B 的消费 CTA 可以先进入等待。它只在收到本代信号后开始读数据。

~~~cpp
// B 端消费 CTA
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(ready, NVSHMEM_CMP_EQ, e);
}
__syncthreads();
consume_my_part(dst);
__syncthreads();
if (threadIdx.x == 0) {
    nvshmemx_signal_op(credit, e, NVSHMEM_SIGNAL_SET, pe_A);
}
__syncthreads();
~~~

**手推前两代。** 第一轮 A 等 `credit == 0`，初始值正好满足。全 CTA 生产完成并同步后，线程 0 发出带信号的 put。B 的线程 0 等到 `ready == 1`，再让全 CTA 越过屏障读取。B 全体读完后才更新 A 的 `credit = 1`。于是 A 的第二轮能够通过 `credit == 1` 的等待。即使 A 在第一轮早已从 put 返回，B 尚未归还第 1 代时，第 2 代也不会覆盖槽 3。

示例为了便于验证，在开始生产下一块前就等 credit。上一轮阻塞式 put 已返回且全块已同步时，A 就可以用同一块 `src` 提前生产下一份结果，只需在再次写入 B 的槽 3 之前等到回执。若完全删掉回执，A 可能在 B 检查前就把 `ready` 从 `e` 推进到 `e + 1`，B 会一直等不到 `ready == e`。改等 `ready >= e` 能越过等待，却找不回已经被覆盖的字节。

[put-with-signal 契约](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)保证观察到该信号更新能证明**这一操作配套的目的数据**已经交付。先前独立 put 不自动囊括在内。v3.4.5-0 的一个 [IBGDA 快路径](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3107-L3186)依次准备 RDMA WRITE 和更新信号的原子 WQE，必要时补 NOP 形成完成点。信号在目标内存中，和写入接收 CQE 的 32 位 immediate 属于不同协议。即使只调用一次函数，也未必只消耗一个 WQEBB。

| NVSHMEM 操作 | 调用者拿到的保证 | 常见误读 |
| --- | --- | --- |
| blocking put 返回 | 调用者可复用源 | 认为目的用户已经读完 |
| `put_nbi` 返回 | 已发起非阻塞操作 | 立即覆盖源，忽略后续 quiet |
| `fence` | 对相同目标 PE 的受约束操作建立交付顺序 | 当成所有 PE 和线程全局完成 |
| `quiet` | 等待契约覆盖的先前操作完成 | 当成目标 PE 收到通知或已消费 |
| `signal_wait_until` 满足 | 根据对应信号协议解释交付 | 把任意普通轮询都当成同等的同步 |

[传输调用](https://docs.nvidia.com/nvshmem/api/latest/gen/api/rma.html) · [fence 与 quiet](https://docs.nvidia.com/nvshmem/api/latest/gen/api/ordering.html) · [等待与测试](https://docs.nvidia.com/nvshmem/api/latest/gen/api/sync.html) · [CUDA 交互](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)

若把示例换成 NBI，由发起端在复用源前完成相应 quiet，再向其他复用线程发布。多 CTA 生产要另建跨块同步，如拆成有依赖的 kernel 或使用满足条件的协作启动。若所有驻留线程块都在等待尚未调度的通知块，程序会死锁。按 NVSHMEM 对设备端同步和启动方式的约束设计进度，不能指望 `volatile`、忙等或另一个 CPU 线程上的 quiet 自动补足这些关系。

### 9.5　同一块数据，三种许可分别由谁给出？

| A 或 B 接下来要做的事 | CPU 提交、带立即数的 WRITE | 原生 IBGDA 上的 NVSHMEM 信号协议 |
| --- | --- | --- |
| A 复用本地源 | A 看到覆盖该非内联请求的成功 WC | 阻塞 put 返回并同步相关线程，或 NBI 完成相应 quiet |
| B 读取槽 3 | B 的 CPU 核验接收 WC 和代次，满足可见性条件后提交消费 kernel | B 的 GPU 按库契约等到本次 ready，再同步消费线程 |
| A 覆盖槽 3 | A 收到 B 消费结束后发回的本代回执 | A 的 GPU 等到对应代次的 credit |

开头第三问的关键是最后两行之间还有一次真实的消费。即使通知已经可见、接收 WR 已经补好、A 的发送队列也已回收，B 仍可能正在计算。两套协议都把覆盖许可放在消费结束之后。接下来统计成本时，先数两者都要做的数据搬运，再把各自需要的通知和回执加回去。

## 10　把所有改变放回同一条 WRITE

先把第 9 节额外引入的通知和回执放在一旁，恢复第 1.3 节的 128 B 普通 WRITE，采用非内联和普通门铃。第 10.1 节逐项对照不同实现由谁做、在哪里做。第 10.2 节据此数出逻辑访问，再把目标可读和槽位回收需要的操作加回来。

### 10.1　逐环节对照

H2RH 列是主存基准，另外三列都让网卡直达两端显存。IBGDA 取第 7.1 节的原生配置。①～⑩ 覆盖从准备资源到观察发送完成的各项工作，⑪～⑫ 是第 9.5 节的应用条件。**行号只用于跨列比较。** 例如 ⑧ 的确认和 ⑨ 的目标放置可以重叠，⑩ 和 ⑪ 也没有固定的先后。

| 阶段 | H2RH | CPU 提交 D2RD | GPU 请求，IBRC 代理 | 原生 IBGDA |
| --- | --- | --- | --- | --- |
| ① 创建长期资源 | CPU 建 PD、QP、CQ、UAR | 同左，加 GPU 运行时 | 加共享请求环与代理线程 | 加设备队列、GPU 可访问的 UAR 与元数据 |
| ② 内存注册 | 两端主机页与 DMA 映射 | 两端各自导出或注册显存 | 同直接 D2RD | 同直接 D2RD，另建显存队列映射 |
| ③ 源就绪 | CPU 生产者同步 | CPU 等 GPU 事件 | GPU 同步后发布请求 | GPU 同步后准备硬件请求 |
| ④ 谁写 WQE | 用户态 provider | 用户态 provider | CPU 解析软件请求再经 provider | GPU 分配槽、查表、填段 |
| ⑤ 谁发布 | CPU DBR、MMIO | 同左 | 代理侧 CPU DBR、MMIO | GPU 连续前缀、DBR、MMIO |
| ⑥ HCA 从哪取 WQE | 主存 SQ | 主存 SQ | 主存 SQ | 显存 SQ |
| ⑦ 源鉴权与载荷 | 本地 lkey → 主存 DMA 读 | lkey → 显存 P2P 读 | 同左 | 同左 |
| ⑧ 网络 | RC 分包、PSN、ACK 和重试 | 同一类 RC WRITE | 同左 | 同左 |
| ⑨ B 端鉴权与放置 | rkey → 主存 DMA 写 | rkey → 显存 P2P 写 | 同左 | 同左 |
| ⑩ 谁处理 A 完成 | CPU 读主存 CQ | 同左 | CPU 处理，按需通知 GPU | GPU 查完成进度与回收 |
| ⑪ B 何时可读 | 目标协议与主机内存序 | 目标协议和 GPU 可见性 | 依所用库的通知及同步 | 同样需要目标协议 |
| ⑫ 何时能覆盖 B | 消费后归还槽位 | 同左 | 同左 | 同左 |

以 CPU 提交 D2RD 为参照。若 A 端改用主存，⑦ 变成主存读，得到 H2RD。若仅 B 端改用主存，⑨ 变成主存写，得到 D2RH。相应端的注册与生产或消费同步也跟着改变。再看控制分工，预制请求把第 ④ 步提前，在第 ⑤ 步由 GPU 侧触发，第 ⑩ 步按该实现的等待与回收机制判断。CPU 辅助 IBGDA 在第 ⑤ 步拆成 GPU 发布索引、CPU 代写门铃。GPUNetIO 的低层 API 允许显式安排第 ④、⑤、⑩ 步。GDRCopy 是 CPU 访问显存的可选方法，可能服务于这些步骤中的某个控制字段，无法单独填满一列。

### 10.2　为 128 B 写一份总线明细

从上表选取三列，分别对应第 4.2、5.4、7.3 节的时序图。先比较前两列，观察载荷读写的去向，再比较后两列，观察 WQE、门铃和完成进度的去向。假设请求单独执行、无预取、需观察成功完成。每行只数逻辑访问，硬件事务可能拆分、合并或命中缓存。

| 对象 | CPU 提交 H2RH | CPU 提交 D2RD | GPU 原生 IBGDA |
| --- | --- | --- | --- |
| WQE 与 DBR 写入 | CPU 写主机内存 | CPU 写主机内存 | GPU 写本地显存 |
| 设备通知 | CPU 向 NIC 写门铃 | 同左 | GPU 向 NIC 发 P2P MMIO 写 |
| 描述符获取 | HCA 读主存处的描述符 | 同左 | HCA P2P 读显存处的描述符 |
| 128 B 源数据 | HCA 读主存的两段 | HCA P2P 读 GPU 数据，分段依实际映射 | 与前列相同 |
| 128 B 目标数据 | B HCA 写主存 | B HCA P2P 写显存 | 与前列相同 |
| A 完成进度 | HCA 写主存 CQ，CPU 读 | 同左 | HCA 写显存 CQ，GPU 读 |

以 H2RH 列为起点，分别做三次独立对照。inline 删除独立源 DMA 读，增加描述符长度。BlueFlame 可省相应的描述符 DMA 获取，增加门铃方向写入的字节。双端 staging 在 H2RH 列前后各加一次 128 B 拷贝，外加拷贝完成与控制交接。**不要把 CPU 写主存 DBR 自动记成一笔 PCIe MMIO**，也不要把网络单包当成 PCIe 单个事务。

**若计时终点是 B 可读或槽位回收，还要追加哪些动作？** 第 9.2 节在同一条 WRITE 中加入立即数，另有 B 的 RQ 资源消耗、接收完成、可见性处理与回执。第 9.4 节要加入就绪信号更新、目标等待和反向 credit。具体 IBGDA 分支还可能多出原子或 NOP 描述符。第 4.1 节的「一条 WQE、一次本地成功 WC」不能直接套在这整个问答过程上。

## 11　性能预测，先选计时终点

同一条 WRITE，A 的接口已经返回时，B 可能还不能读。先选定起点和终点，估算单条请求要等多久。再放开单条在途的限制，判断哪种资源会先限制吞吐。最后把通信放回计算迭代，检查提前发出数据能否缩短整轮时间。

### 11.1　四个终点各自能回答什么问题

用同一个起点 t₀，表示 A 已完成本块数据生产。第 9.5 节的三个许可分别给出后三个终点。再加上最容易测到的接口返回，一共得到四个指标。把消费者从「已经具备读取条件」到「实际获得调度」的等待单列，避免把调度时间当成内存可见性延迟。

| 从 t₀ 计到 | 可观察的结束事件 | 这个时间没有保证什么 |
| --- | --- | --- |
| 发起接口返回 | 选定的 post 或 put 调用返回 | 对代理可能只到软件入队，网卡尚未得到请求 |
| A 的源区可复用 | 原始 verbs 成功 WC 或相应库的复用条件成立 | B 的消费者已取得数据 |
| B 具备读取条件 | 本代有序通知已被观察，目标可见性和必要的线程同步已满足 | GPU 消费者已经被调度并执行完 |
| A 重新取得目标槽 | A 观察到 B 返回本代 credit | 下一代数据本身已生产完成 |

这四个时间是从同一起点计量的候选指标，不能相加。例如第 9.4 节的阻塞调用返回时，调用者同时拿到前两项。若其他线程也要复用这块源内存，还需向它们传递这一进度。

以第 9.2 节带立即数、CPU 提交且只允许一条在途的 128 B 请求为例。下面四个指标共用起点，「共同前段」是计算后面三个指标的中间量。每项只计无法被其他阶段隐藏的时间。提交返回由 CPU 在调用前后直接打点，不假定网卡一定等函数返回才开始执行。

~~~text
提交返回 ≈ t₀ 到调用入口的等待 + 该次 post 调用耗时
共同前段 ≈ 生产者交接 + 排队 + 请求准备 + 发布 + WQE 获取
          + 首段源数据读取 + 首包传输与响应端接收
本地完成 ≈ 共同前段 + 等待覆盖本次请求的确认 + 本地 CQ 更新和观察
远端可用 ≈ 共同前段 + 余下数据放置与有序通知 + 可见性处理与必要同步
槽位回收 ≈ 远端可用 + 消费者调度等待 + 消费时间 + 反向 credit 延迟
~~~

换成第 6.2 节的预制请求，t₀ 之前已经完成的构造时间应从本次等待中扣除。换成第 6.3 节的代理，GPU 调用返回后尚待 CPU 处理的部分仍属于交付时间。换成第 7.3 节的路径，GPU 预留、等待连续前缀和敲铃都可能落在关键路径上。

这是依赖分解，并没有规定本地完成一定早于远端可用。一条长消息按块流水后，源读、网络、目标写大量重叠，不能把三次「总长度除以带宽」直接相加。只有完全串行的 staging 才近似在核心传输前后顺次加 D2H 和 H2D。

### 11.2　吞吐量的上界，为什么小消息最吃提交率

从一条请求的等待时间转向稳态吞吐。下面允许多条独立请求并发。令 n 为每个独立网络请求的有效字节，R 为整条控制路径能够持续驱动的请求数每秒，W 为最多在途请求数，T 为实际限制该窗口回收的平均时间。Bsrc、Bnet、Bdst 分别为可持续源读、网络净载荷和目标写带宽。简化上界为

~~~text
B有效 ≤ min(Bsrc, Bnet, Bdst, n × R, n × W / T)
~~~

若通知与回收另有上限，还要对每个受限资源分别取最小值。若一条逻辑 put 拆成四个网络请求，R 用硬件请求率时必须相应换算。若多个线程合并成一条网络请求，也要反向换算。这个不等式适合排除不可能的目标，没有包含拥塞、共享链路、缓存失效和尾部排队。

例如 A 的 SQ 最多容纳 128 条这样的请求，B 却只给一个可写槽。若必须等 B 消费后才能发下一条，则业务窗口 W 只有 1，T 应取到 credit 返回的时间。若 B 有很多空闲槽而先耗尽 SQ，限制发送的才是本地发送资源回收。对两种窗口应分别计算上界，取更小者。

**手算一次窗口需求。** 另设 200 Gb/s 链路，忽略协议开销，目标有效带宽取 25 GB/s。先不限制槽数和 SQ 深度，反过来求达到该目标需要的请求率和最小窗口。设回收时间 T 为 5 μs，按 `所需请求率 = 25 × 10⁹ / n`、`最小窗口 = ⌈所需请求率 × T⌉` 计算，取整前用未舍入的请求率。

| n | 所需请求率 | 所需最小在途数 |
| --- | --- | --- |
| 128 B | 195.31 M/s | 977 |
| 512 B | 48.83 M/s | 245 |
| 2 KiB | 12.21 M/s | 62 |
| 10 KiB | 2.44 M/s | 13 |
| 16 KiB | 1.53 M/s | 8 |

若代理只能持续处理 4 M 请求/s，128 B 的有效吞吐即使无其他瓶颈也只有 0.512 GB/s。10 KiB 时同样的请求率理论上可供应 40.96 GB/s，已超过 25 GB/s 的裸链路上限。第 4.1 节里这两个尺寸都只有一条 WR，差异来自每次提交可携带的有效字节数。此时再把提交率翻倍不一定改变带宽。反过来，如果算法每发一条就必须等 B 返回，W 接近 1，增配 64 条队列也不会凭空产生 64 份独立工作。

对 PCIe 非 posted 读还可以独立使用同一思路。若最多有 F 字节读请求在途，平均读返回时间为 τ，则带宽受 F/τ 限制。较长拓扑、较少可用读标签或较小有效读块都可能让 D2RH 比 H2RD 更早遇到上限。这个模型提出候选原因，不能仅凭方向差就锁定某一硬件结构。

### 11.3　每条技术路线能消掉什么成本

| 路线 | 最可能获益的条件 | 为什么可能更慢 | 区分原因的观察 |
| --- | --- | --- | --- |
| staging | 直连不可用、P2P 读弱、长块可流水 | 额外拷贝、同步和主存流量 | 比较不分块与双缓冲，观察 D2H/H2D 是否暴露 |
| CPU 提交的 GDR | 载荷已在 GPU，大块且 CPU 已掌握目标 | 等 GPU 事件、CPU 调度、源端 P2P 读 | 先测 H2RD 和 D2RH，隔离方向 |
| 预制后触发 | 地址和长度稳定，数据就绪时间不可预测 | 模板准备、复用以及多个流共队列的等待 | 固定路由和动态路由分别测 |
| IBRC 代理 | 独立请求少，CPU 有空闲核，短请求依赖强 | 高并发代理排队、CPU 抢占或降频 | 记录代理核利用率、频率、环积压和长尾 |
| CPU 辅助 IBGDA | GPU 可填队列但不能写 UAR，许多 WQE 可合批 | GPU 仍需维护队列，CPU 仍须发现进度 | 记录索引发布到真实门铃的间隔 |
| 原生 IBGDA | GPU 动态决定，大量独立小消息，代理已饱和 | 单线程建 WQE、锁、屏障、P2P 取 WQE、轮询占 SM | 分别扫并发、QP、批次和 quiet 频率 |
| GPUNetIO GDAKI | 能针对线程或 warp 定制队列、完成和合批范围 | 共享保护、等待或不合适的 handler 增加开销 | 对齐同一操作语义，明确控制缓冲与门铃方式 |
| GDRCopy 辅助 | 高频、短小、可长期映射的 CPU 控制访问 | CPU 读显存慢，映射成本或同步占主导 | 分开测映射、稳态写和稳态读 |

**计算通信重叠要按整个迭代计时。** 假设计算单跑 40 μs，代理通信单跑 20 μs，二者理想重叠时总时间约 40 μs。将通信移入 GPU 后即使通信缩到 12 μs，若计算因 SM、寄存器、内存带宽争用变成 47 μs，总时间也可能增加。反过来，GPU 能在每个小块就绪时提早发出，哪怕单条请求较慢，也可能缩短末尾等待。此例是反事实算例，实际要同时记录计算独跑、通信独跑、并行运行和最后一个消费者完成的时间。

## 12　用公开实验检验五个性能问题

第 11 节用同一模型推演不同路径。下面换成公开实测，先看每组实验究竟改了什么、量到了哪一步。只在同组内比较，避免把不同硬件、消息语义或计时终点的结果直接相减。GB/s 为十进制，MiB/s 为二进制。

第 12.1～12.3 节依次看 inline、单端显存访问和双端暂存。第 12.4～12.5 节分别考察小消息吞吐和单条延迟与并发吞吐的关系。第五个问题另引一项独立研究复核，第 12.6 节再把结论带回第 17 块。

### 12.1　主机 WRITE，inline 的分界能被看见吗

[AMD EPYC 9006 HPC Tuning Guide，文档 73207，§7.6 表 7-5～7-7](https://docs.amd.com/api/khub/documents/dmYspIYnfq3hd3wjwSMJmw/content#page=43)。两节点、ConnectX-7、NDR 400 Gb/s、PCIe 5.0 ×16、MTU 4096，绑核，10000 次。带宽是单向双 QP 的 `ib_write_bw`，时延是另跑的 `ib_write_lat`，以往返的一半报告。

| 消息 | 平均带宽 MiB/s | 平均 RTT/2，μs |
| --- | --- | --- |
| 8 B | 31.25 | 1.35 |
| 128 B | 498.62 | 1.42 |
| 256 B | 995.54 | 1.95 |
| 4 KiB | 18013.19 | 2.12 |
| 16 KiB | 46967.84 | 2.49 |
| 1 MiB | 47089.55 | 24.02 |

本次延迟测试报告的 inline 上限是 220 B。128 B 到 256 B 的台阶与开始另读源载荷相符。带宽在 16 KiB 左右已接近平台上限。两列来自不同运行，不能把某一行相乘反推真实在途数。这也说明本文第 3 节刻意关闭 inline 很重要，否则 128 B 基准可能根本没走想分析的 lkey 取数分支。

### 12.2　只替换一端，能定位瓶颈在哪边吗

[NVIDIA，Benchmarking GPUDirect RDMA on Modern Server Platforms，表 1 与图 9～11](https://developer.nvidia.com/blog/benchmarking-gpudirect-rdma-on-modern-server-platforms/)。历史平台，Tesla K40 级 GPU、FDR IB，含双轨带宽实验。下表是作者汇总的最好结果，单位 GB/s。

| 路径 | H2RH | H2RD | D2RH | D2RD |
| --- | --- | --- | --- | --- |
| Ivy Bridge | 12.3 | 9.8 | 3.7 | 3.7 |
| PCIe switch，PLX | 12.3 | 11.6 | 7.0 | 7.0 |

如何读第二行？只把 B 换成 GPU，12.3 降到 11.6。只把 A 换成 GPU，降到 7.0。两端都换仍是 7.0。这个模式符合发送侧 peer read 先到上限的解释。它不证明每代 GPU 都有相同比例，也不能据此推出换门铃会把 7.0 提到 11.6。换门铃没有直接增加源读的在途字节数。

### 12.3　消除两端中转能带来多少收益

[Bruel 等，IEEE Computer，2024 年 1 月，第 141 页图 6](https://frachtenberg.org/eitan/pubs/papers/bruel24%3Apredicting.pdf#page=6)。A100 跨节点，200 Gb/s InfiniBand，PCIe 4.0 ×16，Open MPI 4.1.1 和 OSU 点对点测试。作者报告直接 GPU 路径的带宽约为主机中转的 1.2～3 倍，峰值约 24 GB/s。小于 8 MB 的测试中，中转与直接路径的时延比约为 1.2～5，大于 16 MB 时延趋近。

这组数据证明该 MPI 栈里省掉暂存会改变端到端表现。它包含通信库协议、拷贝调度与同步，无法单独测出一条裸 WRITE 节省的 PCIe 纳秒数。大块时延趋近也符合分块和流水可隐藏部分额外开销的模型，具体贡献仍需分段测量。

### 12.4　绕开代理，小消息更容易填满链路吗

[NVIDIA，2022，NVSHMEM 与 GPUDirect Async，图 3～5](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。测试环境为四台 DGX-A100，ConnectX-6、200 Gb/s IB、Quantum HDR。点对点带宽实验用不同节点的两个 PE，按 CTA 分配 QP。这里增加 CTA 会改变可用的并行队列资源。第 7.4 节则固定一条 SQ 让多个 CTA 共享，不能用下面的数字直接估算那把提交锁的成本。

- `shmem_put_bw` 每 CTA 一个通信线程。IBRC 在至少 4 个 CTA、16 KiB 时能达到峰值，IBGDA 在 64 个 CTA、2 KiB 时即可达到峰值。小于 1 KiB 的 block put 吞吐最高相差 9.5 倍。这是各自扩展并发的结果。

- `shmem_p_bw` 换成每 CTA 1024 个线程，每次提交 8 B 标量。IBRC 约 1.7 MOPS，IBGDA 未合并时最高约 180 MOPS。满足 warp 内连续地址等合并条件后，逻辑操作率可接近 2000 MOPS。多个逻辑操作共用网络请求，不能将它解读为网卡每秒处理 20 亿条独立 WRITE。

**用同样的 256 B 算两种合并。** 假设一个 warp 的 32 个线程各写 8 B。若各自生成一条 WRITE，共用一次门铃，就有 32 次逻辑写、32 条 WRITE、1 次门铃。若目的地和地址布局等条件允许库把相邻写入合成一条 256 B WRITE，且这批单独敲铃，就有 32 次逻辑写、1 条 WRITE、1 次门铃。因此 2000 MOPS 的 8 B 逻辑写对应约 16 GB/s 的载荷。只有假设每次都恰好 32 合 1，才可换算成约 62.5 M 条 WRITE/s。后一个数字是算例，实际合并宽度要看实现。把计数代入第 11.2 节的公式时，第一种方案的每请求字节数是 8，第二种是 256，速率 R 都要按每秒的网络请求数算。

这组实验支持「代理提交率可能限制小包吞吐」的预测。合并多个 WQE 的门铃减少的是通知次数，合并连续标量写还改变了每条网络请求承载的字节数。两者对第 11.2 节公式中的 R 和 n 有不同影响。实验没有回答每条消息都要等对端回复时谁更快。

### 12.5　同一平台，单条慢与吞吐高能否同时成立

[GPU-Initiated Communication: Dissecting Down to the Bone，预印本，表 2、3、5 与图 8](https://arxiv.org/abs/2610.01380)。取 P-IB 平台，H200、ConnectX-7、200 Gb/s IB，选与 GPU 共 PCIe switch 的 NIC。单操作测试固定一对节点，一个 GPU 线程发 8 B，最多一条在途，报告三次独立进程运行的 p50。NVSHMEM 公共 IBGDA 路径采用每个 peer 两条 RC QP。

| 路径 | GPU 发起调用耗时，μs | put 加相应完成等待，μs | 收到远端回答的 RTT，μs |
| --- | --- | --- | --- |
| NVSHMEM IBRC | 0.99 | 6.40 | 11.07 |
| NVSHMEM IBGDA 公共接口 | 5.31 | 11.10 | 21.50 |
| NCCL GIN GDAKI，inline | 1.60 | 6.02 | 10.50 |

要先解释表头。第一项计时从 GPU 调用开始。代理路径只量到软件请求发布，CPU 后续建 WQE 还没计入。第二项计时按各库完成例程结束。第三项计时采用单独的问答协议，NVSHMEM 用 put-with-signal，GIN 有自己的信号语义。在这组 NVSHMEM 单请求实验中，即使计入完成等待，IBRC 的 6.40 μs 仍短于 IBGDA 的 11.10 μs。单凭「少一次 CPU 交接」不能确定胜负。

同一研究改为并发流水线，用 24.8 GB/s 的 90% 作门槛。IBGDA 在 512 B 首次达到，IBRC 预热后是 7 KiB，冷态是 32 KiB。这里的冷暖包括代理 CPU 运行状态。另一个 8 B inline 的消息率实验中，NVSHMEM 3.7.2 采用每 CTA 256 线程、每门铃 32 个 WQE，从 1 QP 和 1 SM 的 25.2 Mmsg/s 扩到 16 QP 和 16 SM 的 250 Mmsg/s。这些点改变了并行资源，不应当作免费加速。预印本数据宜等待独立复现。

**独立交叉检查。** [GPU-Initiated Networking for NCCL，表 III、§V-A、图 4](https://arxiv.org/pdf/2511.15076#page=10) 在 EOS 的两块 H100 上测试 put-with-signal ping-pong，节点配置 8×400 Gb/s 计算网络，NVSHMEM 3.4.5、NCCL 2.28。4～128 B 的 RTT 分别为 IBRC 16.0 μs、IBGDA 24.3 μs、GIN Proxy 18.0 μs、GIN GDAKI 16.7 μs。一个库内代理较快，另一个库内直接提交较快，进一步说明运行时实现与完成范围必须进入性能模型。节点总端口配置没有证明一个小消息动用了八条链路。

### 12.6　哪些判断可以带回这次 128 B 写入？

若每发一块就等 B 回执，先比较同一协议的问答时间。第 12.5 节说明直接提交并不保证这个时间更短。若有大量独立块和目标槽，第 12.4～12.5 节则支持优先检查提交率和在途窗口。两种结论可以同时成立。

要为自己的机器选路径，还缺四项测量。预制请求能节省多少就绪后的等待？改由 CPU 代敲门铃要付出多少代价？采用 CPU 辅助时，把共享索引放在显存或主存有什么差别？这三项分别对应第 13.2 节第二轮的三组配对。第四项是整轮计算能否提前结束，要在第三轮回到真实负载上测。

## 13　如何用最少的源码和测量验证整条路径

准备在自己的机器上回答这四个问题时，先别急着计时。同一段 `put` 可能选到不同后端。第 13.1 节先沿四组字段确认实际路径，第 13.2 节再安排对照。测量和预期不符时，用第 13.3 节的反例区分可能的原因。

### 13.1　沿四组字段确认实际路径

| 字段与示例值 | 从哪里开始 | 到哪里停 | 读完应能解释 |
| --- | --- | --- | --- |
| A 的源地址 | 第 3.1 节主存 `s.addr = 0x400FC0`，第 7.2 节换用源显存地址 | [用户态 provider 填段](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1152) 与 [GPU 填段](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705) | 哪些字段最终交给 HCA，何时根本没有外部源地址 |
| B 的目标地址 | 主存 `remote_addr = 0x801080`，对称堆例为 `0x90001080` | [RC RADDR](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L888-L896) 和协议 RETH | 为什么 A 能写 B，却无需获知 B 的物理页 |
| 连续就绪末端 102 | [GPU submit](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1652-L1696) | GPU 直接写 UAR，或 [CPU 代理读取进度](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492) | 为什么原子加不能替代发布，为什么 handler 改变最后一跳 |
| 块 17、槽 3、代次 e | `wr_id`、立即数 `0x00030001`、ready 与 credit | [本地完成处理](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) 或 B 的等待 | 哪些信息只留在本地，哪一个允许读，哪一个允许覆盖 |

前两行追踪同一用途的字段。主存和显存各用自己的地址与 key，不要在 GPU 代码里搜索主存例子的地址常量。后两行追踪队列进度和应用身份，先问「哪个对象被写入，下一次是谁读它」。例如 `qp->tx_wq.bf` 是一个指针，先看初始化时它指向 UAR 还是共享槽，再看写入的值。只沿变量名猜硬件角色，容易把辅助模式认成 GPU 直接门铃。

### 13.2　用三轮对照区分载荷、提交和迭代成本

**第一轮，分开测网卡访问和应用搬运。** 固定双机、NIC、端口、CPU 亲和性、路径 MTU 和 CPU 提交。先用预先填好的缓冲区，分别把 H2RH 与 D2RH、H2RH 与 H2RD 对比，再测 D2RD，观察两端叠加的效果。随后固定两端 GPU 生产和消费，比较双端暂存与直接 D2RD，从同一生产完成事件量到 B 可读。前一组测网卡读写，后一组包含拷贝和必要的同步。尽可能统一非内联、单 SGE、CQ moderation、队列深度、消息尺寸和在途数。先验证注册和远端正确性，再比较 8 B、128 B、512 B、2 KiB、10 KiB、16 KiB、1 MiB。检查 [perftest](https://github.com/linux-rdma/perftest) 所用版本、编译时 CUDA 支持和接收端配置，不能仅凭命令名称判断两端缓冲类型。

**第二轮，比较提交路径。** 保持直接 D2RD 和相同的数据交付要求。比较 CPU verbs、IBRC、IBGDA 直接门铃、可用时的辅助门铃及 GPUNetIO。先做单线程、单在途、每次完成等待，再逐步增加在途、CTA、QP，每次扫描只调一个参数，其余固定。若系统不支持某种模式，将该格记为不可用，禁止把自动回退后的结果贴上原生标签。逐请求 quiet 和批量 quiet 分开报告。跨库比较先给出整条路径的差异，不能直接归给某个门铃动作。

要验证第 7.4～7.5 节，先固定一条 QP、每个 CTA 只用一个通信线程，给每个请求不同的远端槽。先比较一个和多个 CTA，再固定 CTA 数调整批阈值。若能插桩，分别记录取号到可写、填好到接上连续前缀、等提交锁、等回收的时间，以及实际门铃次数。若减少门铃后吞吐仍无变化，先查生产者是否在等前一段就绪或等旧槽回收。IBRC 对照组另测软件环占用与代理处理率。单凭总耗时无法分辨这几种等待。

接着按第 12.6 节前三问的顺序做配对。硬件或软件不支持时保留空项，不把不同系统的差值算作某个动作的成本。

- **配对一，预制和即时构造。** 固定目的与地址，在支持的平台上比较 CPU 即时提交和 GPU 触发预制 WQE。分别报告准备总成本、复用次数以及从数据就绪到目标可读的时间。这组测量同时改变构造时间和触发者。动态路由另测模板能否覆盖。
- **配对二，谁写门铃。** 让 GPU 生成相同的 WQE，尽量保持相同 SQ、CQ 位置、QP 数量与批大小。只切换直接门铃和 CPU 辅助。若切换时 DBR 位置等也随之变化，就把结果标成两条完整发布路径的差异。
- **配对三，索引放在哪里。** 两组都用 CPU 辅助，比较 `cpu` 与 `cpu_host_memory`。前者让 CPU 经 GDRCopy 读显存，后者让 GPU 发布到主存。记录 CPU 核的忙等时间与发布到敲铃的间隔，测得的是 GPU 发布与 CPU 读取的合计差异，不能据此单独给 GDRCopy 的一次读取定价。

**第三轮，回答第 12.6 节第四问。** 对同一套计算分别使用第二轮选出的提交路径，先固定发送策略，测整轮完成时间。然后固定提交路径，再改变发送策略。例如每个专家收到若干路由块才能开始计算。保留真实目的分布、热专家倾斜和末块到达时间。比较每块就绪即发、每个目的聚合后再发、固定大小微批三种策略。分别测计算独跑、通信独跑和两者并行。并行时记录第一个块可用、最后一个必需块可用、整轮计算完成的时间。用并行时的计算耗时与独跑值比较，检查 GPU 资源争用是否抵消了通信收益。最繁忙的目标或最后一块可能比平均带宽更能决定迭代延迟。

每轮都应记录硬件和软件版本、拓扑与 GPU/NIC 配对、实际 transport 与 handler、注册方式、控制缓冲位置、生产与消费协议、CPU 频率和核占用、GPU SM 使用及在途窗口。区分首次注册、热态与闲置后恢复。报告 p50、p99、有效 GB/s、逻辑操作率及可获得的硬件消息计数。单向跨机器时间戳要先校准时钟，否则使用本地计时的问答，并明确 RTT/2 依赖对称性。

**正确性判据。** 每一代写入槽号、代次、分块编号和确定性的字节模式。B 在约定的可读事件后校验完整内容，随机延迟消费，并让发送速度超过消费速度一段时间。测试要覆盖跨页、跨 MTU、队列回绕与尾批。仅检查最后一个字节，可能漏掉前半段仍属于旧一代的错误。出现 WC 错误、代次错误或校验不一致时，先停用该轮性能结果。

### 13.3　怎样用反例推翻一个初步诊断

| 现象 | 首先怀疑 | 下一项最有区分力的对照 |
| --- | --- | --- |
| D2RH 与 D2RD 同慢，H2RD 接近主机基准 | 源端 P2P 读受限 | 先核实直连，固定读并发更换 A 的 GPU/NIC 配对，再固定配对改变读并发 |
| 直接门铃提高小包消息率，大包无变化 | 控制提交率上限移走 | 增大消息、检查线速及每秒门铃数 |
| GPU 发起后单条更慢，多条更快 | 单线程建队列和等待成本较高，能靠并发摊薄 | 控制相同完成范围，逐步放大 W，再扫 QP 数 |
| A 已成功，B 偶见半新半旧 | 通知与数据无序、消费可见性或过早复用 | 单 QP、单写路径、每槽一代、明确同步后再启动新 kernel |
| CPU 仍忙但 GPU 确实写 WQE | 辅助门铃或其他运行时线程 | 看 CPU 栈是否读取完整请求、只更新索引，或只处理管理事务 |
| 通信基准变快，推理迭代反而慢 | GPU 资源争用或末块延迟 | 对比计算独跑与重叠时长，画每个目标最后一块的到达时间 |

### 13.4　结论的适用边界

能从公开代码确认的是提交对象、字段、内存注册路径、发布操作和软件如何观察完成。本文没有证据给出特定 ConnectX 对某次 WQE 的确切缓存命中、实际 DMA 读笔数、内部鉴权与翻译的微观先后、特定 GPU 每级缓存的失效时刻。实际环境是否选择了某条路径，需要运行时日志、正确性测试和计数器。第 12 节的数字是有条件的参照，不构成对另一台机器的速度承诺。

### 13.5　回到开头，B 什么时候能用这 128 B？

假设 A 算出第 17 块应写入 B 的槽 3。两端已注册显存并支持相应的 P2P 读写，因而业务字节可以绕过主机暂存区。再假设第 9.4 节的带信号调用选中第 7.3 节的原生 IBGDA 后端。A 的 GPU 取出 B 的地址和 rkey，填好描述符，等连续的队列位置可以安全发布后直接写门铃。A 的网卡取数，B 的网卡把数据写到槽 3。

A 的阻塞调用返回后，生产线程同步并取得复用源区的许可。在 B 端，等待线程通过信号等待接口观察到 `ready == 1`，同块线程同步后读这 128 B。B 全体读完，才给 A 返回 `credit = 1`。至此 A 才能向同一槽发第 2 代。若实测发现写门铃的是 CPU，就回查它接收的是完整软件请求还是一个队列索引。这个发现改变了对提交路径的判断，单凭它还不能否定显存直达，也不能放宽 B 的读取条件。

回看开头，显存注册和拓扑解释了网卡能否直达，队列和门铃的写入者说明了谁提交，`ready` 与 `credit` 则分别回答何时可读和何时可覆盖。换到另一套互连时，要重新取得支持这三个判断的证据。

## 14　TODO　把同一条 WRITE 迁移到华为 UB 体系

这里保留第 17 块从 A 到 B 的任务，先不假设 UB 有与 ConnectX 一一对应的硬件对象。表中前三行拆解载荷寻址、权限与可达性，第四行追踪提交者，第五行检查消费条件，最后一行另列性能验证。

| 沿用的问题 | 要找的 UB 证据 | 能否定错误类比的最小观察 |
| --- | --- | --- |
| 谁定位队列，谁解释源字节 | 建队列时的上下文字段、源 SGE、Segment 注册与实际 provider 填写 | 改变一个本地段描述，检查哪一处硬件可见字段真实变化 |
| 远端地址和权限从何而来 | 导入对象、事务字段、目标保护与翻译规则 | 保持地址不变，比较授权描述或访问类型的变化 |
| 加速器内存如何供通信引擎访问 | 实际设备、驱动注册与映射 API、可达性和拓扑 | 先验证设备内存可直接作为载荷，再独立验证设备能否访问门铃 |
| 加速器能控制到哪一步 | 请求队列、完成队列、发布机制及 CPU 进度线程 | 区分软件代理、代敲门铃、预制触发和设备动态提交 |
| 完成以后谁能读 | 本地完成、目标通知、设备可见性与内存序规范 | 代次协议下延迟消费、跨队列和回绕测试 |
| 性能收益来自哪里 | 同任务、同计时边界的分层对照 | 分别对照载荷位置、提交者、并发窗口与目标通知，记录随之改变的其他条件 |

下一轮先沿用第 4.1 节的两种消息长度，分别查明 UB 实际采用的翻译粒度、分包边界和完成单位，再尝试复现第 9.4 节演示的两代槽位交接。凡是没有规范、源码或设备测量支持的步骤，先标为待验证。
```
