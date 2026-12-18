**研究范围**　Linux · NVIDIA 独立 GPU · PCIe · ConnectX / mlx5 · 双机 InfiniBand RC · 2026-12-17

A 的 GPU 刚算出 128 字节，B 的 GPU 要用它继续计算。我们要回答三个可以分别验证的问题。

1. A 的网卡能否直接读这 128 字节，B 的网卡能否直接把它写进显存？

2. 数据就绪的那个时刻，谁知道目的地，谁有权把这个决定变成网卡能执行的请求？

3. B 的哪个执行者，看见什么事件之后，才能安全地读这 128 字节？A 何时才能覆盖下一轮的目标槽？

**最重要的结论**　GPUDirect RDMA 解决网卡如何访问显存。GPUDirect Async 把请求准备与触发拆开，GPU 可以只触发预制请求，也可以动态准备并提交。NVSHMEM IBGDA 和 DOCA GPUNetIO 的 GPU 路径给出了具体实现。即使三个路径搬的是同一份显存数据，提交代价、完成观察者和同步协议也可能完全不同。预测性能时，先看相邻两次请求是否互相依赖。

### 读法

- 想建立运行时模型，按第 1～5 节读完一次完整 WRITE。每遇到地址就问「它给谁用，依赖哪个对象解释」。

- 想看 GPU 怎样接管通信，直接对照第 6～8 节的三条时序和一个队列空洞。第 9 节给出可按事件检查的正确性协议。

- 想判断优化是否值得，先读第 10 节的对照表，再看第 11～12 节。同一套 H200 平台上，单请求等待和大量并行请求得出不同结论。

- 源码链接是可选的验证入口。第 13 节给出最短阅读路线，第 14 节列出迁移到 UB 时要重新取证的问题。

**证据约定**　协议和 API 决定调用者能依赖的行为。固定版本代码解释某条具体路径。实验数字是公开测量，本文未做本机硬件实测。带「模型」「推断」的段落提出可验证预测。示例地址、页表项和时间算例均为教学设定。以下不推测 ConnectX 未公开的缓存层数、查表时钟周期或每条消息实际发出的 PCIe 包数。

## 1　先固定任务，逐次只改一个条件

### 1.1　两端载荷的位置

H 指主机内存，D 指设备显存，R 指跨节点。本文沿用这一记法。H2RH 等名称是本文的实验标签。表内先规定 CPU 提交、单个非内联 WRITE、无中转，源和目的各一块连续的虚拟地址区间。RC 表示可靠连接，WRITE 在本端指定源字节和远端放置位置。

| 模式 | A 的 HCA 从哪里取有效载荷 | B 的 HCA 向哪里放有效载荷 | 相对 H2RH 新增的主要问题 |
| - | - | - | - |
| H2RH | A 主存 | B 主存 | 建立基准，包括目标如何获知完成 |
| H2RD | A 主存 | B 显存 | B 的显存注册、P2P 写、GPU 消费前的可见性 |
| D2RH | A 显存 | B 主存 | A 的生产完成、显存注册、P2P 读及返回流量 |
| D2RD | A 显存 | B 显存 | 两侧独立满足前述条件 |
| Device-initiated D2RD | A 显存 | B 显存 | 再问谁生成 WQE、发布、检查完成，以及 GPU 为此花多少资源 |

如果 D2RD 允许中转，应用仍看到 D 到 D，**网卡实际执行的可能是 H2RH**。例如 A 先 D2H，网络写主存，B 再 H2D。分析中必须同时标出应用端点和网卡端点。

### 1.2　控制权可以拆成四个动作

假设 GPU 算出第 17 个块应该发给 B。分别记录做出决定、填写硬件描述符、最后写网卡门铃、观察本端完成的执行者。表中列典型实现，具体版本见后文。

| 路径 | 谁决定此刻发送 | 谁生成网卡 WQE | 谁敲门铃 | 谁观察发送完成 |
| - | - | - | - | - |
| CPU verbs，载荷可为 H 或 D | CPU，可能等 GPU 事件 | CPU 上的 provider | CPU | CPU |
| NVSHMEM IBRC 传统代理 | GPU 写软件请求 | CPU 上的 provider | CPU | CPU 再向 GPU 返回进度 |
| GDA 的预制请求 | CPU 预定内容，GPU 到达触发点 | CPU | GPU 侧触发机制 | 取决于预制的等待和回收路径 |
| IBGDA 的 CPU 辅助路径 | GPU | GPU | CPU | GPU |
| 原生 IBGDA，GPU handler | GPU | GPU | GPU | GPU |
| GPUNetIO Verbs GDAKI | GPU | GPU | GPU 或 CPU 辅助 | 通常 GPU |

这张表能解释一个常见现象。代码里在 CUDA kernel 中调用了 `put`，抓到的网络消息也是 RDMA WRITE，CPU 上却仍有一个忙轮询线程。GPU 可以只负责产生意图，也可以把几乎所有工作做完，仅留下最后一次 MMIO 给 CPU。要定位线程的责任，检查它在读完整请求还是只读生产者索引。

### 1.3　贯穿全文的两个尺寸

**小例子**　A 从源 MR 的 `0x400FC0` 起取 128 B，写到 B 目标 MR 的 `0x801080`。保持和已有源地址翻译笔记相同的源起点。A 的 MR 起点 `0x400000`，B 的 MR 起点 `0x800000`，各长 64 KiB。A 起点距 4 KiB 边界只剩 64 B，B 这次写不跨页。设路径 MTU 为 4096 B。模型中先排除 inline 和整条 WQE 推送，每条成功请求都要求本地完成。

**大例子**　只把长度改成 10 KiB。两块 MR 仍够用。此时单个 WR 可以对应一个 WQE、三段网络载荷及多次本地读写。先弄清这四种粒度，再分析吞吐。

## 2　H2RH 的准备工作，先建立三套寻址关系

### 2.1　队列、数据、门铃由谁看见

HCA 是主机通道适配器，这里就是能执行 RDMA 的网卡。A 的用户进程打开设备，拿到 context，分配保护域 PD，创建完成队列 CQ 和可靠连接队列对 QP。QP 包含发送队列 SQ 和接收队列 RQ，可以让多个队列共享 CQ。普通单边 WRITE 的目标地址随请求送达，不从 B 的 RQ 领一个目的缓冲区。

建立 RC 连接时，两端通过连接管理器或另一路控制消息协调寻址和连接参数，例如 QP 编号、起始包序号 PSN、路径和 MTU。软件使 QP 经过 RESET、INIT、RTR、RTS 等状态。A 的发送上下文已经知道对端 QP。B 还要把可写区域的地址、rkey、可用长度及应用槽位规则交给 A。**连上哪个 QP** 与 **允许写哪段内存** 是两件独立的事。

| 资源 | 用户态怎样访问 | HCA 怎样访问 | 谁预先建立关联 |
| - | - | - | - |
| SQ 环、CQ 环 | provider 持有普通指针，分别写入、读取 | 队列上下文中的缓冲区寻址信息、大小和索引 | provider 分配，内核驱动登记并创建硬件队列 |
| Doorbell Record，简称 DBR | 普通内存中的进度字段 | 队列或 CQ 上下文知道它的 DMA 地址 | provider 分配，驱动单独建立映射 |
| UAR 中的门铃区域 | CPU 向映射到进程的设备地址写入 | 网卡接收 MMIO 写事务 | 内核授权，provider 映射设备页 |
| 源和目的 MR | 应用指针或通信库中的地址和句柄 | 由本机 key、访问地址、PD、权限及翻译信息解释 | 内存注册，随后交换目标描述 |
| `wr_id` 对应表 | provider 维护的本地软件状态 | 典型 mlx5 路径用硬件返回的队列信息找回它 | 发请求时保存，处理完成时查回 |

这里有两个方向相反的映射。CPU 写门铃需要「CPU 能访问设备」。网卡取 WQE 或写 CQE 需要「设备能访问内存」。二者可以在同一次 QP 创建流程中准备好，却不需要相同页表或权限。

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

**第一个容易绕进去的问题**　HCA 还没读到 WQE，怎么知道用哪个 lkey 去读 WQE 本身？队列建立时已经解决了第一级寻址。以 mlx5 用户 QP 为例，驱动把队列缓冲区的页地址数组 PAS、页偏移、队列尺寸和 DBR 地址等放入创建命令。设备有 QP 标识和消费位置就能找到待取描述符。描述符里的 lkey 用于随后访问业务数据。CQ 又有自己的寻址上下文。

可核验 [UAR 映射](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5.c#L2179-L2205)、[用户 QP 地址传递](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L2650-L2661)、Linux 的 [QP 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/qp.c#L990-L1048)、[CQ 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/cq.c#L753-L794) 和 [DBR 映射](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/doorbell.c#L48-L84)。用户态 verbs 的稳态提交通常不需要每条 WR 再陷入内核。

### 2.2　MR 注册究竟准备了什么

A 的进程已经能用 CPU 读出 `0x400FC0` 处的 128 B。现在应用只给网卡一条源描述 `{addr = 0x400FC0, length = 128, lkey = 0x123456AB}`，网卡凭什么知道该从哪两页取数？如果另一个进程也有同样的虚拟地址，它又怎么知道在访问谁的内存？

先固定普通主机内存、提前注册、非 inline、mlx5 直接页翻译模式。**注册要在热路径开始前，准备好一份带权限的地址解释规则，让指定 HCA 能独立找到这段内存。** 规则里有三类信息，分别解决三个问题。

| 问题 | 预先准备的状态 | 这一步单独做完还缺什么 |
| --- | --- | --- |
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

设应用使用普通 `ibv_reg_mr` 注册从 `0x400000` 开始的 64 KiB 主存区间。这里只看前两页。页大小设为 4 KiB，假设 IOMMU 启用地址翻译，内存直接用于 DMA，无中转。下表三列地址都表示**同一行对应的那一页**，数值是例子。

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

```text
完整 key K = 0x123456AB
索引     i = K >> 8   = 0x123456
匹配值   v = K & 0xff = 0xAB
```

高 24 位让 HCA 找到候选上下文。低 8 位让它区分同一索引配不同匹配值的情况。假设此时上下文接受的值是 `0xAB`，而某条请求携带 `0x123456AC`。它仍然选中索引 `0x123456`，但低位不符，不能作为这条普通 MR 的有效 key 通过检查。即使匹配，仍要检查对象状态、PD、访问类型和地址范围。

这可以帮助识别某些旧引用。例如同一索引后来关联了不同匹配值时，旧 key 就无法匹配。低位只有 256 种取值，会重复。不能保证每次重新注册都会改变，不能把它当作永不回绕的 MR 版本号、密码、权限位或页号。

在 Linux v6.14 的一条新建路径中，`mlx5_ib` [取设备计数器的低 8 位并设置 mkey_7_0](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L90-L108)，硬件提供对象索引，`mlx5_core` [把索引左移 8 位](https://github.com/torvalds/linux/blob/v6.14/include/linux/mlx5/driver.h#L1113-L1121)后与低位合并。应用使用注册返回的完整值，无须自己拼装。位域依据见 [Mellanox PRM 第 54～55 页，图 5、图 6](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=54) 和[第 60 页的上下文定义](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=60)。其他厂商的 verbs 实现可以有不同编码。

还要分清两个容易混淆的「同一个」。[mlx5_ib 对普通 MR 的赋值](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1088-L1097)可以让**同一块 MR** 的 lkey 和 rkey 数值相同。**一次跨机 WRITE** 用的却是 A 源 MR 的 lkey 和 B 目标 MR 的 rkey，两者分别在各自 HCA 解释。A 的 lkey 不过网。B 的 rkey 由 B 交给 A，再由 A 放进请求发回 B。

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

这种相等是两条访问路径引用同一底层内存的结果。若通过 `ibv_reg_mr_iova` 把同一块内存的 HCA 起点改成 `0x600000`，第一次取数的 WQE 地址就要改为 `0x600FC0`，CPU 仍用 `0x400FC0`。这能验证网卡按 MR 规则解释地址。见 [verbs 对 hca_va 的约定](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)。

**MPT 和 MTT 是否每次都要依次从主存读一遍？** 这两张表分别提供保护上下文和页翻译信息。上图给出逻辑依赖，不能从图中数出 PCIe 访问次数。设备可能已有上下文或翻译条目的缓存副本，一次取回也可能覆盖多个条目。即使跨页需要两个翻译结果，也不能推出有两次独立的主存读。若启用了 IOMMU，它还有自己的地址翻译及缓存。最终读取业务载荷又是另一类访问。[NSDI 2023 的 RNIC 微架构研究](https://users.cs.duke.edu/~alvy/papers/NSDI23-Husky.pdf#page=5)报告了 ConnectX 的 MTT 缓存失效观测。具体型号对这条请求产生了多少读事务，不能由公开结构体单独确定。

**收束到这次 WRITE。** A 源 MR 普通本地读默认允许。B 目标 MR 要允许远端写，通常设置 `IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE`，响应 QP 也须允许该操作。两机的 PD 独立。只有注册信息和所需映射仍有效、数据已按同步协议就绪时，HCA 才能正确取数。下面把 128 B 跨页的剩余部分算完。

### 2.3　手算一次跨页翻译

令 V 是 HCA 看到的 MR 起点，L 是长度，x 是请求地址，n 是字节数。本例页对齐，翻译粒度 P 为 4096。先验证 x ≥ V、n ≤ L、x − V ≤ L − n，这样写还能避免直接计算 x + n 溢出。令 d = x − V。第 i 个字节的逻辑映射为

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

还有一个名称冲突。`ibv_reg_mr_iova` 的 HCA 虚拟起点可以由调用者指定，通常 `ibv_reg_mr` 让它等于用户指针。IOMMU 文献也把设备侧 DMA 地址称为 IOVA。前者是 MKey 翻译的输入，后者可能是翻译的输出。画图时分别记作 **MR 地址** 和 **设备 DMA 地址**。

## 3　H2RH 的热路径，从一段 C 代码到网卡拿到数据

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

WR 是软件提出的工作请求。`sg_list` 指向一组散布/聚集元素 SGE，描述从哪里依次取字节。`ibv_post_send` 经 context 的函数表进入具体 provider。此时 CPU 执行的代码从「描述要做什么」转入「按这块网卡认识的二进制布局写队列」。通常直接在 SQ 的空位置构造 WQE，不要求先在别处构造完整 WQE 再拷入 SQ。

本例采用 rdma-core v56.0 的普通 mlx5 RC 路径。provider 取得必要的队列锁，检查队列空间、操作和 SGE 限制，保存软件关联，按设备字节序写入三段。它没有替远端确认 rkey 仍然有效。

| WQE 相对偏移 | 段 | 128 B 例子中的内容 |
| - | - | - |
| 0～15 | CTRL | 本地 QPN、WQE 索引、WRITE opcode、完成控制、DS = 3 |
| 16～31 | RADDR | `0x801080`、B 的 rkey、保留位 |
| 32～47 | DATA | 128、A 的 lkey、`0x400FC0` |
| 48～63 | 该基本块剩余空间 | 不属于这三个有效段，也不存放本次 128 B 载荷 |

DS 按 16 B 计数。这里 48 B 有效描述占一个 64 B WQEBB，后者是发送队列分配和推进的基本块。`wr_id = 17` 存到本端 provider 的关联表，远端不会因此获知槽位 17。控制段 QPN 帮本地网卡识别队列，线上 BTH 里的目的 QPN 来自连接状态。把长度改成 10 KiB、仍用一条 SGE 时，描述符仍可占这一个基本块。

[verbs 入口](https://github.com/linux-rdma/rdma-core/blob/v56.0/libibverbs/verbs.h#L3382-L3386) · [段布局](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5dv.h#L1255-L1323) · [RC 操作分支](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L896) · [数据段、wrid 与索引推进](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1177)

### 3.2　已经写进 SQ，为什么还要发布

把 SQ 看作一段会回绕的数组。生产者有权写某个槽，只说明它预留了空间。设备得知此槽可以执行之前，还需要保证描述符和先前准备好的数据已经能按要求被设备观察到。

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

- **门铃是设备事务。** 写 UAR 把「有一批新工作」送给 HCA。门铃可以合并多条 WQE。若靠设备不断扫描所有主存队列，空闲队列也会消耗访存和调度资源。

- **屏障回答谁先被谁看见。** 如果设备先看到门铃，再看到旧的 WQE，可能用上一轮的地址取数。若多个 CPU 共用写合并映射，只在普通内存上解锁，前一个核的 MMIO 写仍可能滞留。provider 依架构处理这些顺序。AArch64 上尤其不能从 C 语句的书写次序直接推断设备观察次序。

- **提交返回与完成分开。** 单条调用成功只说明提交被接受。链表批量提交可能部分成功，失败时要从 `bad_wr` 判断未提交部分。已提交的普通非内联源区仍由请求使用，不能立即覆盖。WR 和 SGE 这两个临时描述对象通常可在调用返回后复用。

### 3.3　两种独立的优化，有四种组合

inline 改变载荷存在哪里，BlueFlame 改变 WQE 怎么到网卡。下表按能成功采用相应路径的情况讨论，实际组合受 QP 能力、长度、门铃映射和 provider 策略约束。

| 组合 | 网卡如何拿 WQE | 是否另读原始源区 | 移到提交者身上的工作 |
| - | - | - | - |
| 普通门铃、非 inline | 从队列取 | 是 | 填地址和 key |
| 普通门铃、inline | 从队列取，内含数据 | 否 | 复制数据到更长的 WQE |
| BlueFlame、非 inline | 经 MMIO 收到推送的描述符 | 是 | 把描述符推入设备 |
| BlueFlame、inline | 经 MMIO 同时得到描述符和数据 | 否 | 复制载荷并推送更长的描述符 |

inline 时，[verbs 契约](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)允许提交返回后复用原始源区，不检查该源 SGE 的 lkey。B 的 rkey 鉴权仍在。CPU provider 若要 inline 一块普通 CUDA 显存，先得能把内容读到 CPU，直接把 CUDA 指针交给 CPU 的 memcpy 可能失败。GPU 自己从寄存器填内联段时，这个限制完全不同。小消息比较必须记录 inline 路径。

### 3.4　HCA 取请求和取载荷是两次不同的寻址

常规门铃到达后，HCA 识别本地队列，利用上下文定位待执行 WQE。如果尚未预取，典型实现需发 PCIe Memory Read 请求，从主机获得携带数据的 Completion。解析 CTRL、RADDR、DATA 后才能知道这条指令指定哪个源 MR。此时才用第 2 节的本地保护与翻译逻辑，向两个 DMA 区间取 64 B 和 64 B。

PCIe 的读是非 posted 事务，发出请求后还要等带数据的返回，且可能拆成多个 Completion。独立读可以多笔在途。目标端网卡发往内存的普通 PCIe Memory Write 则是 posted 写，载荷随请求走，不会为每笔写返回同样的事务层数据完成包。二者对往返时间的敏感度不同。后面看到「显存读慢于显存写」时，先想这件事。

要避免同名词混用。**PCIe Completion** 回应一次总线读，**RC ACK** 回应可靠传输进度，**CQE** 是设备写给本地队列消费者的完成记录。三者发生在不同层。

## 4　跨网以后，什么时候可以说完成

### 4.1　实际跨网的是什么

以 InfiniBand RC 为例，A 已选定一个 RC QP。HCA 按路径 MTU 组织报文，基础传输头 BTH 携带操作分段类型、目的 QP、PSN 等。RDMA 扩展头 RETH 描述远端地址、rkey 和整条 WRITE 的长度。B 按连接状态检查包序、请求类型等，用该 QP 关联的权限域和 rkey 解释目标 MR。RoCEv2 的外层封装、拥塞管理和路由不同，这里只借用同类 RC 操作语义。

| 例子 | 按发送顺序的网络载荷 | RETH 在哪里 | 本端期望成功完成 |
| - | - | - | - |
| 128 B | Only，128 B | Only | 一条 signaled WR 对应一次成功 WC |
| 10 KiB | First 4096 B、Middle 4096 B、Last 2048 B | First | 同样一次成功 WC |

后续包按响应端为这条消息维护的进度继续写入。若第一包起始 PSN 是 p，三包依次为 p、p+1、p+2，忽略计数回绕。A 的 lkey、源虚拟地址、`wr_id`、本机 DMA 地址都无须传给 B。对 B 而言，128 B 可以来自主存两页、显存一页或内联数据，目标解释方式相同。

B 侧对非零 WRITE 检查 QP 能力、目标 key、PD、写权限和区间。可按包推进检查与放置。发生错误不要默认旧内容完整保留，WRITE 不提供整块事务回滚。零长度 RC WRITE 在所引规范中有特例，不能用它测试非零访问权限。见 [IBTA 卷一 `9.4.3、`9.7.4.1.5、C9-88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=257) 和 [Linux RXE 的包头表](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/sw/rxe/rxe_opcode.c)。RXE 可帮助阅读协议，不能用作 ConnectX 微码证据。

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

这张图表达依赖关系，两条分支没有固定的应用可见先后。RC 可以合并确认。丢包、序号异常或超时可能导致重传，超过限制会报告错误。正常情况下请求方需获得覆盖该请求的有效确认才能成功完成，不能把「分了三包」推成「软件收到三个 ACK 或三条 CQE」。

**为什么不能把 ACK 画在最后一个内存写之后？** [IBTA 卷一 C9-60](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=284) 与[第 324 页](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=324)允许响应端在实际写入内存之前安排 ACK。此时可靠交付责任已进入响应节点的故障域。远端内存全局可观察、GPU 正在运行的 kernel 已能读取、应用已经处理、掉电持久化，都需要各自的保证。[IBTA/SNIA 说明第 8～10 页](https://www.snia.org/sites/default/files/2025-05/SNIA-SDC21-Douglas-InfiniBand-RoCE%2520RDMA%2520Specification%2520Update.pdf#page=9)也区分了确认与内存放置。

### 4.3　CQE 如何变回程序里的完成

在要求成功报告的这条请求上，A HCA 通过 CQ 上下文找到下一个可写位置并写入 CQE。CPU 调 `ibv_poll_cq`，provider 检查环上该位置的 owner 和轮次，在设备读屏障之后读其余字段，经队列标识和 WQE 计数查回软件表中的 `wr_id = 17`，更新 SQ 可回收位置、CQ 消费索引和相应 DBR。应用最终读到的是 `ibv_wc`，要检查状态。负的 poll 返回值、暂时无完成和 WC 报错是不同分支。

[mlx5 检查有效性和读屏障](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L538-L560) · [查回 wrid 并推进队尾](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) · [CQ 消费位置](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L1018-L1030)

若每 16 条同一 SQ 上的有序 WRITE 才有一条 signaled，成功路径可用后面的完成回收此前覆盖的请求。仍须控制队列深度、及时制造回收点并处理错误。未请求成功报告也可能产生错误完成。CQ 通知事件只提示去 poll，不等于一条事件对应一条成功 WR。

### 4.4　最终要交还两份不同的所有权

| 观察到的事实 | 可以做什么 | 还缺什么 |
| - | - | - |
| A 的普通非内联 post 返回成功 | 回收临时 WR 描述对象 | 源数据仍须保留 |
| A 的 signaled WRITE 成功 WC | 复用对应源数据及已完成的发送资源 | B 的消费许可与消费进度 |
| B 获得与数据有序的通知，并已满足该消费者的可见性要求 | 读取本代目标槽 | B 还可能正在用这份数据 |
| B 读完并归还本代 credit，A 收到 | A 可写下一代目标槽 | 仍须确认新一代源数据已准备好 |

普通 WRITE 不消耗 B 的接收 WR，也不会自动给 B 一条接收 CQE。需要远端通知时，可选择 WRITE WITH IMMEDIATE。其数据仍写往 RETH 指定的目标地址，成功时额外消耗一个 B 的接收 WR，在接收完成中报告 32 位立即数。若没有接收资源，可能遇到 RNR。提前补 RQ 解决通知资源短缺，无法保证业务缓冲区已经读完。详见 [C10-86～88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=511)。第 9 节把这条补充分支连到目标 GPU。

## 5　把内存换成显存，先保持 CPU 提交不变

### 5.1　没有 P2P 时，究竟多走了哪段路

先把目标固定为「A 的 GPU 生产，B 的 GPU 消费」。最直接的兼容方案在两机各放一个可复用、已注册的主机缓冲区，也称 staging buffer 或 bounce buffer。下图只画业务载荷。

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

读图时每端各选一条边。两边均绕主存是双端 staging。只有源端绕主存，网络执行 H2RD。只有目标端绕主存，网络执行 D2RH。两边取短路才是直接 D2RD。所谓 CPU staging 常由 CPU 调度 GPU 拷贝引擎搬运，CPU 核心不必逐字节 memcpy。

未分块时，A 要等 D2H 写完才能让 HCA 读暂存区。B 要先获得目标数据就绪的证据，再发 H2D，最后让消费 kernel 排在 H2D 后。若用双缓冲分块，可以让第 i+1 块的 D2H、第 i 块的网络传输和第 i−1 块的 H2D 重叠。代价是每块另有进度、就绪和回收状态，且共享 PCIe 链路可能争用。

### 5.2　CUDA 指针已经是一个地址，为什么还要注册

CPU、GPU、HCA 都能发起访存，但各自访问的对象和翻译规则不同。CUDA 统一虚拟寻址 UVA 有助于区分某个指针属于哪类分配。GPU 可解引用某个数值，不会自动让 CPU 能以普通 load 读同一显存，也不会为网卡创建 MR。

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

图中 BAR1 是 GPU 对外提供的一段 PCIe 地址窗口。驱动使窗口中的某些区间对应选定的显存页。假设 $V$ 是 GPU 显存地址空间，$W$ 是 BAR1 窗口，通常 $|W| \leqslant |V|$，例如 BAR1 256 MB，显存 24 GB. 某一时刻 $t$，GPU 硬件/驱动维护一个映射：$f_t: V \to W$，它是一个单射，把 BAR1 窗口内的 PCIe 地址映射到当前被暴露出来的一段显存切片：
$$
S_t = f_t(W) \subseteq V
$$
并且在这个窗口内是一一对应的。一般来说，BAR1 窗口 $W$ 在设备生命周期内是固定的，而 $f_t$ 和 $S_t$ 可以随时间变化（取决于 BAR1 窗口大小和显存大小）。

HCA 向这些地址发出读写事务，GPU 的接口将其导向显存。**BAR1 不需要先存一份完整数据再搬到 HBM**。窗口可映射的资源有限，映射生命周期、对齐和驱动支持都重要。经典 PCIe BAR1 是本节的具体实例，新平台还可能提供其他硬件路径。

把第 2 节的模型写成两次函数复合，差异就很小了。

| 内存 | 第一步，HCA 的翻译 | 第二步，系统解释 DMA 地址 |
| - | - | - |
| 普通主存 | 本 QP 的 PD、key、MR 地址、长度与访问类型 → DMA 段 | 按平台 IOMMU、互连和内存系统规则定位主存 |
| 本节的离散显存 | 同样的保护检查 → 注册时针对该 HCA 准备的 peer DMA 段 | PCIe 路由到 GPU 窗口，窗口再定位显存 |

因而「网卡能访问 GPU 内存」不要求它在每次 WRITE 时遍历 CUDA 的进程页表。两条路径可以在最终字节处会合，中间地址值无须相同。

### 5.3　两条注册路线，得到同一类可执行描述

**路线 A，nvidia-peermem。** 在支持 PeerDirect 的内核与 RDMA 栈中，应用或库可以对 GPU 分配走相应的 MR 注册入口。识别到该区间由 NVIDIA 驱动管理后，由 peer-memory 客户端取得并保持 GPU 页的有效性。随后依具体 PCI 设备做 DMA 映射，将返回的 DMA 地址填入 scatter-gather 条目，交给网卡驱动编程。看 [nv_mem_get_pages](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L397-L465) 和 [nv_dma_map](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L245-L302)。后者的重要信息是传入了实际的 PCI 设备，输出来自 DMA 映射结果。

**路线 B，DMA-BUF。** GPU 驱动作为导出者，提供一段内存对象的文件描述符。RDMA 驱动作为导入者，将对象附着到实际访问的设备并取得 DMA 段。下列调用只表达参数关系，省略了设备能力检查、错误处理、对齐和销毁。

```c
cuMemGetHandleForAddressRange(&fd, gpu_base, export_len,
    CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, flags);
mr = ibv_reg_dmabuf_mr(pd, offset, length, V, fd, access);
```

若 `V = 0x50000000`，`offset = 0x2000`，访问 `x = 0x50000180`，则命中导出对象的偏移 `0x2180`，计算式为 `offset + (x − V)`。调用者必须满足导出粒度以及 `offset` 与 V 页内偏移一致等约束。这个例子特意让 V 独立于 CUDA 指针。fd 只在本机用于建立关系，远端只需获准访问的 MR 地址、rkey 和应用元数据。

[CUDA 13.0.3 导出接口](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__MEM.html)中，`CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE` 在支持的平台要求经 PCIe BAR1 映射，否则报错。flags 为 0 时不要从 DMA-BUF 这个名字断言硬件路径。核对 [GPU Operator 对两种驱动路线的条件](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/25.3.1/gpu-operator-rdma.html)，尤其是开放内核模块与软件版本。不能仅凭没有加载 nvidia-peermem 就判定 GDR 失败。

**源码放大镜，Linux v6.14 的普通 mlx5 MTT 分支。** [reg_user_mr_dmabuf](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1566-L1624)取得对象并准备 MR。[mlx5_ib_init_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L912-L928) 在初始化阶段就调用 [pagefault_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L820-L850)。[ib_umem_dmabuf_map_pages](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem_dmabuf.c#L15-L78) 取得映射并裁剪起止范围，最后更新网卡翻译条目。从函数名含 pagefault 推出每次 WRITE 都要走一次内核缺页处理，会误判整条路径。

**注册成本如何摊销。** 长寿命显存池常把注册、交换 key 放到初始化阶段，热路径只传池内偏移。缓存注册结果时要识别分配的生命周期，不能只按 VA 判断，同一 VA 可能被新分配复用。释放时先停止新访问，与对端协调并排空相关在途操作，再按 API 解除注册、导出和分配关系。驱动失效回调、页表撤销与应用所有权都要有对应处理。普通设备分配、可迁移托管内存和各种内存池的导出能力也不能互相推断。

### 5.4　重新播放一次完全直接的 D2RD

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
        Note over Y,H: 等目标通知和显存可见性条件
    end
```

指向 CPU 泳道的 WQE 读取与 CQE 写入代表该侧主存资源。CPU 既不响应每个 DMA 读，也不替网卡转发数据。对照 H2RH 逐端替换即可。

- **D2RH** 只换前半段。先让 GPU 生产对外可读，A HCA 按源 MR 找到显存的 peer DMA 地址，发出读并等待返回。B 仍按主存规则写。性能若显著下降，先隔离发送端拓扑和读并发。

- **H2RD** 只换后半段。A 仍读主存，B HCA 发 posted 写到显存窗口。测量截至 A 的发送 CQE，可能漏掉 B 的通知、可见性与后续 kernel 启动成本。

- **D2RD** 组合上述变化。A 侧的读和 B 侧的写不会自动变成跨机器的 GPU load/store。中间仍有两块 HCA 各自解释地址、执行可靠传输。

### 5.5　拓扑与第三种映射，别把 GDRCopy 混进主路径

同一 PCIe switch 下的 GPU 与网卡有机会就近交换事务。若 ACS 等策略把事务向上游重定向、需通过根端口或跨 CPU 插槽，可能额外绕行、降低读带宽或根本无法进行这类 P2P。**经过 CPU 的根复合体不等于经过主机缓冲区**。一个描述路由，一个描述是否发生了额外的数据落点和拷贝。

[NVIDIA 传统 GDR 文档 \`3.4～3.7](https://docs.nvidia.com/cuda/gpudirect-rdma/)要求相关设备对地址有一致视图，描述了 IOMMU 关闭或 1:1 直通的约束。[Linux PCI P2PDMA](https://docs.kernel.org/driver-api/pci/p2pdma.html)说明了桥和 ACS 的影响。对实际机器，先读拓扑、驱动能力与注册日志，再做单向测试。不要把某版硬件约束推广成共享服务器上关闭 IOMMU 或 ACS 的通用建议。

[GDRCopy](https://github.com/NVIDIA/gdrcopy) 提供的访问方向是 **CPU 直接读写映射的 GPU 内存**。例如固定一小段显存、`gdr_map` 得到 CPU 可访问的映射，依据映射信息调整偏移，再经 `gdr_copy_to_mapping` 或 `gdr_copy_from_mapping` 拷贝。它适合某些小控制字段，CPU 读映射常比顺序写更不利，还需摊销映射成本。在 CPU 辅助 IBGDA 中，CPU 可以用它读 GPU 发布的索引。即使此时 CPU 碰到了几个字节的显存，128 B 业务载荷仍可完全由 HCA 直读。GDRCopy 单独不能替代 MR、QP、门铃或远端同步。

## 6　GPU 决定发送以后，谁把决定交给网卡

### 6.1　用同一个场景区分几个相似名字

设 GPU 的第 17 个块完成计算，目的 PE 是 B。PE 可以先理解为通信库里可寻址的一个参与者。现在比较两类应用。第一类在启动 kernel 之前就知道每个块的地址、长度和目标，只有完成时间未知。第二类要等 GPU 算出路由，才知道该把哪些字节送给谁。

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

### 6.2　CPU 预制，GPU 定时触发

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
    Note over C,N: 依实现等完成，回收预制槽
```

普通 CPU 提交需要 CPU 在数据就绪之后获得控制。预制方案能把填写描述符提前，让流顺序直接衔接通信触发。它适合重复的 halo 交换、固定地址的流水线。若两个独立 CUDA 流共用按序提交的 SQ，后面的请求即使先准备好，也可能被前面的未就绪描述符挡住。可拆队列或重新安排预制顺序，代价是更多状态和回收点。

早期 [libgdsync](https://github.com/gpudirect/libgdsync) 展示了 CUDA stream memory operations 与网络工作的衔接。这里采用其设计思路，实际系统须核对当前支持的 API。把 `ibv_post_send` 放进普通 CPU 回调仍然由 CPU 执行 provider，不能据此认定为 GPU 写门铃。

### 6.3　NVSHMEM IBRC，GPU 写一条软件请求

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

GPU 先在共享环上取得一段位置，写入操作类型、本地地址、远端偏移、长度和 PE 等信息，按协议发布。以 NVSHMEM v3.4.5-0 的普通 DMA 请求为例，软件描述用四个 8 B 单元编码，含用于判定轮次或就绪的标记。网卡不会直接执行它。CPU 代理读出各单元，恢复请求，根据本地和远端注册范围决定是否切片，然后在 IBRC 后端执行 verbs 提交。进度线程轮询完成。GPU 等待 quiet 时，还要让代理知道要等到哪个进度，并获得确认。

为什么这样做有时很快？一个 GPU 线程只需把意图放进环。CPU 可在附近的主机缓存中准备描述符，使用成熟的 CPU provider 和批量机制，GPU 能早些回去计算。为什么它又会卡住？当很多流式多处理器（SM） 同时产生小请求，代理的解码、查表、提交与完成处理速率可能先到顶。平均到达率逼近服务率时，排队和尾延迟会放大。代理是否被调度、与 NIC 的 NUMA 距离、请求环位于何处，都会影响结果。

源码沿 [GPU 软件请求](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/proxy_device.cuh#L156-L239) → [CPU 解析](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L381-L435) → [IBRC 构造 WR](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1172-L1243) → [处理 CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1072-L1108) → [代理确认 quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L746-L794) 阅读。注意代理控制消息经过主机，载荷仍然可以走 GDR。

## 7　把 provider 的热路径搬进 GPU，拆开 IBGDA

### 7.1　CPU 先交给 GPU 哪些能力

以 NVSHMEM **v3.4.5-0、跨节点、RC、GPU handler、网卡控制缓冲在显存**为例。以下说明这个固定分支。不同版本和配置可以选择 DCI/DCT、不同控制缓冲位置或 CPU 辅助。

1. CPU 初始化运行时、建立通信参与者关系，创建并连接网卡资源，注册对称堆等内存，通过控制面交换远端地址、key 和必要的端点元数据。

2. 把 GPU 要访问的队列、计数器、查表信息组织成设备侧可读的数据结构。HCA 要能读 SQ 和 DBR、写 CQ。GPU 要能写 SQ、读 CQ。两者需要针对同一批内存各自建立合法映射。

3. 若由 GPU 直接触发，单独把网卡 UAR 的适当区域映射成 GPU 可访问的设备地址。**HCA 能访问显存**和**GPU 能写 HCA 的寄存器**是两个方向的能力。前者可用、后者不可用，正是辅助门铃模式存在的原因。

4. 热路径调用开始时，GPU 拿到可直接使用的设备指针、队列编号、容量、地址与 key 的查表信息和进度状态。它不需要在每次提交时重新通过 CPU 申请 MR 或创建连接。

参阅 [UAR 分配及映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1838-L1905)、[控制缓冲及 QP 状态](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1756-L1819) 与 [NVIDIA 的 IBRC/IBGDA 对照图](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。

### 7.2　从对称指针和 PE 到硬件描述符

设每个 PE 按约定在对称堆的相同相对位置分配接收槽。A 的堆基址为 `0x40000000`，B 的为 `0x90000000`。A 传给 put 的对称目的指针为 `0x40001080`，目标 PE 是 B。简化到单一连续堆、相同偏移布局，可写成

```text
offset    = 0x40001080 − 0x40000000 = 0x1080
remote_va = 0x90000000 + 0x1080     = 0x90001080
```

A 给出的是自己地址空间里代表该对称对象的指针。运行时知道目标是谁，因而能找到 B 的堆基址、该段对应的 rkey，并按所选网卡查源 lkey。这个算式不要求两边指针数值相同。若跨注册范围，库可能先把一次 put 拆成多个 WQE。第 3 节中「一个 WR 产生一条 WQE」的例子仍成立，只是一个高层调用未必只有一条底层请求。

同节点若有直接 peer 映射，某些 NVSHMEM 调用会选 GPU 直接复制。跨节点才沿本文选定的网络路径分派。先看[本地 peer 判断](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/common/nvshmemi_common_device.cuh#L493-L516) 和 [远端 NBI 分派](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/transfer_device.cuh#L175-L185)。

[QP 选择](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1853-L1861)会检查是否启用了 RC 以及目标身份。RC 的连接已记录目标，非内联单 SGE 的 [GPU 填 WQE 分支](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705)和 CPU provider 同样填 CTRL、RADDR、DATA 三段。换成动态连接 DCI 时还要提供目标信息，例如地址向量，段数可变。本文后面的 48 B 算例只用于 RC。

### 7.3　一条完整的原生路径

```mermaid
sequenceDiagram
    participant S as A 的 GPU 线程
    participant Q as A 显存队列
    participant X as A HCA
    participant Y as B HCA
    participant B as B 显存
    S->>S: 同步生产者，解析 PE、地址和 key
    S->>Q: 预留槽并构造一条或多条 WQE
    S->>Q: 推进连续就绪进度，按需更新 DBR
    S->>X: 有序写入映射的 UAR 门铃
    X->>Q: P2P 读 WQE
    X->>S: P2P 读 A 显存中的非内联载荷
    X->>Y: RC WRITE
    par 目标放置
        Y->>B: P2P 写显存
    and 本端完成
        Y-->>X: ACK
        X-->>Q: 写完成进度
        S->>Q: 需要回收或 quiet 时检查
    end
```

图中网卡对 A 的两次读取分别取描述符与业务字节，GPU 线程不逐字节应答。与 CPU 提交的直接 D2RD 比，变化最大的地方恰恰是那几十字节的控制信息。WQE 以前可能由 CPU 经 BlueFlame 推过去，现在可能要 HCA 先读一次显存才能获得源地址，随后再读一次显存才能取到数据。这两次读取对同一请求有真实依赖。若内联、推送、预取或多请求重叠，实际代价会变化。

### 7.4　两个 CTA 抢一条 SQ，为什么原子加还不够

CTA 是 CUDA 线程块，warp 是通常由 32 个线程组成的执行组。假设两个 CTA 共用一条队列，当前可以从编号 100 的 WQEBB 开始写。以下把回绕索引展开成单调计数。

| 时刻 | CTA 甲 | CTA 乙 | 可安全告诉网卡的下一个空位 |
| - | - | - | - |
| t0 | 原子预留 100，随后暂时停顿 | 尚未预留 | 100 |
| t1 | 仍未写完 | 预留 101，先填完 | 100 |
| t2 | 填完 100，并按要求发布 | 等前一段连续就绪 | 可推进到 101 |
| t3 | 完成协作 | 101 的就绪已和前缀连接 | 可一次发布到 102 |

t1 若乙直接把 102 写给设备，设备有权读取 100，而该槽里可能仍是上一次绕环留下的地址。**原子预留解决唯一性，连续就绪解决完整性，内存序解决可见性。** 三件事要同时满足。

[ibgda_submit_requests](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1652-L1696) 的核心是等待 `ready_head` 等于自己预留的起点，再用 CAS 把它连到本段终点。某个 CTA 可能替另一个 CTA 敲门铃，因而原写入者必须先建立必要的可见性。另一个 CTA 事后执行屏障，未必能替它完成这一点。

在原生模式中，可以用以下不变量理解逻辑进度。它省略了正在执行的 MMIO 和计数器回绕。

```text
已确认可回收的前缀 ≤ 已提交的前缀 ≤ 连续填好的前缀 ≤ 已预留的前缀
已预留的末端 − 已回收的末端 ≤ SQ 容量
```

实际代码分别涉及 `cons_idx`、`prod_idx`、`ready_head`、`resv_head`。CPU 辅助时还要单独记住 CPU 真实敲铃的进度。GPU 发布给代理的索引并不证明 MMIO 已经发生。某个 CTA 卡住，后面的生产者也可能等待，这解释了共享 QP 的队头阻塞。

### 7.5　合并门铃、回收完成与锁的代价

在 v3.4.5-0 中，提交末端追上当前预留末端、跨过批次边界或本批已达到阈值，都可能触发发布。因此即使批阈值配置为 32，孤立请求也不需要等第 32 条才发送。原生分支获取提交锁，单调更新已提交位置，跳过被其他线程覆盖的旧进度，按路径执行屏障、写 DBR、再次定序、写门铃。这里门铃是包含生产位置与 QPN 的 8 B 写入，变量名含 bf 也不能据此断定推送了整个 WQE。

[设备端 DBR 和门铃](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1570-L1650) 与 [屏障实现](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L186-L219) 值得合起来看。使用何种屏障依内存位置、共享范围和编译路径变化，不能一律写成两次 `__threadfence_system()`。多请求共用门铃也不代表多个 WRITE 自动合并成一条网络消息。

这一实现启用 [collapsed CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1176-L1188)，用 CQ 观察累计完成进度。GPU 在需要时读取设备更新的 WQE 计数，处理低位回绕，推进已消费位置。并非每个应用线程都要拿一个完整 `ibv_wc`。队列快满时，即使应用选用 NBI，也可能被迫等待以回收槽。看[完成计数处理](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L455-L574)、[单 QP quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1698-L1729) 和 [多 QP 完成与排序](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3419-L3483)。多配 QP 可能减轻抢锁，同时增大遍历、状态和跨队列同步开销。

### 7.6　CPU 辅助的 IBGDA 到底还剩多少 CPU 工作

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

| v3.4.5-0 的 handler | GPU 发布到何处 | 谁实际写 UAR | 一个可观察差别 |
| - | - | - | - |
| `gpu` | GPU 侧直接提交通路 | GPU | 无需逐批 CPU 代敲 |
| `cpu` | GPU 内存中的共享索引，CPU 通过 GDRCopy 读 | CPU | CPU 读显存控制量 |
| `cpu_host_memory` | 主机侧共享索引 | CPU | GPU 向主机发布控制量 |
| `auto` | 按可用能力选择 | 需查看实际选择 | 环境变量本身不能证明走哪条路 |

[固定版本参数定义](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/common/env_defs.h#L123-L154) 中 `NVSHMEM_IBGDA_NIC_HANDLER` 和 `NVSHMEM_IBGDA_FORCE_NIC_BUF_MEMTYPE` 是不同变量。SQ、CQ 等控制缓冲也可能映射主存。CPU 辅助路径的 QP DBR 在主存。确认实际路径时要同时核对 transport、handler、控制缓冲和 payload MR 的位置。只看到 GPU 内存分配、进程有 CPU 线程或设置了某个环境变量，都不足以下结论。

## 8　DOCA GPUNetIO 和 NCCL GIN 如何放进这张图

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

在 warp 协作模式中，每个 lane 可填不同槽，由一个 lane 统一提交。需要遵守参与范围和同步约定，不能随手用 `if (lane == 0)` 包住要求整个 warp 参与的接口。也不要在同一队列上任意穿插自行维护索引的低层路径与代管索引的高层路径。

[DOCA 3.6.1 API 参考](https://networking-docs.nvidia.com/doca/archive/3-6-1/gpunetio-api-reference)给出一个重要硬件例外。普通 GPU SM 模式直接敲门铃，CPU proxy 模式需要 CPU 持续调用 `doca_gpu_verbs_cpu_proxy_progress`，该版 GPU BlueFlame 路径标为实验性。ConnectX-8 在探测到 Reliable Doorbell 支持、创建 QP 时启用对应属性并选择 `GPU_SM_NO_DBR` 后，可以跳过发送侧 QP DBR 更新。省去一条进度写并没有取消发布顺序，也不意味着 CQ 的所有记录都不再需要。

### 8.2　同一个 put 为什么走不同的实现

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

## 9　让 B 真正读对数据，给出两套闭环协议

### 9.1　先把需要的因果边写出来

```mermaid
flowchart TD
    A["A 完成第 e 代数据生产"] --> V["A 对外发布，HCA 可正确读取"]
    V --> W["HCA 取数并跨网发送"]
    W --> R["B HCA 接受请求"]
    R --> X["A 收到覆盖请求的确认"]
    X --> S["A 成功完成，允许复用源"]
    R --> P["B 数据放置和有序就绪通知"]
    P --> F["满足目标消费者可见性"]
    F --> G["B 读取第 e 代"]
    G --> C["消费完毕，B 归还 credit"]
    C --> D["A 才可覆盖同一目标槽"]
```

图里故意没有从「A 成功完成」直接连向「B 读取」。通知必须与数据建立明确关系。例如 A 在一个 QP 发数据，另一个 QP 写 flag，即便 CPU 先调用前者，B 仍可能先看到 flag。相反，先建立交付顺序也不能代替目标 GPU 所需的内存可见性。

### 9.2　协议一，CPU 提交的直接 D2RD

为把普通 WRITE 所缺的远端通知讲完整，这里只替换为同族的 WRITE WITH IMMEDIATE。假设单 RC QP、单硬件写路径、无放宽顺序、正确注册、每槽一代在途。为了简洁，双方预先约定一张表，用 32 位立即数编码槽号与有限位代次，并另行处理回绕。

1. B 预投接收 WR 并向 A 发放可用槽。发放时 B 保证没有旧 kernel 仍在使用该槽。B 的目的 MR 和接收通知资源分别准备。

2. A 在生产 kernel 之后、同一 CUDA 流记录事件。若源数据由多条流产生，先让记录事件的流等待所有相关流。CPU 等 `cudaEventSynchronize` 成功后再提交。这样不会在 kernel 刚启动时就让 HCA 读半成品。

3. A 投递带立即数的 signaled WRITE。A 收到成功发送 WC 后，可以复用对应非内联源区。B 收到成功接收 WC 后，核验 `IBV_WC_RECV_RDMA_WITH_IMM`、立即数有效标记、网络字节序、槽号与代次，并及时补接收资源。

4. B 确认这条通知在当前 provider 和平台上意味着对应 DMA 已达到后续可见性处理所需的完成点。若通知线程与提交 CUDA 的线程不同，做线程间同步。持有目标 CUDA 上下文的线程按下文检查可见性范围，再提交一个**新**的消费 kernel。不要让旧 kernel 一直无协议地读写这块区域。

5. B 确认消费 kernel 完成后，才经可靠控制通道归还该槽本代的 credit。A 核对代次再复用目的槽。只补 RQ 而提前归还数据槽，会让快发送端覆盖慢消费者。

如果坚持普通 WRITE，就必须另行建立有保证的就绪事件。一种思路是同一有序传输路径上的后续通知操作，为 B 提供明确的接收完成，并确认其对前面数据的排序范围。不能只在 A 看到本地 WC 后立即通过独立 TCP 通道发一个字节，便断言所有平台的远端 GPU 都已可读。

### 9.3　CUDA 可见性究竟补哪一步

[NVIDIA 的同步说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#synchronization-and-memory-ordering)指出，和外部 DMA 并发运行的 GPU 工作可能看到旧值、局部更新或乱序。把这一现象完全归结为「某一级 L2 没有被刷掉」过于具体。应用真正能依赖的是设备、映射、顺序域、同步 API 及其作用域的组合。

**在已获得有效到达证据之后**，以 CUDA Driver API 为例，在拥有目标数据的 context 上执行下列判断。

| 条件 | 行动 |
| - | - |
| 只要求拥有数据的 context 能读 | 所需范围取 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_OWNER` |
| 其他 CUDA 设备上下文也要观察 | 按实际需求取 `…TO_ALL_DEVICES`，同时检查访问权限 |
| `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WRITES_ORDERING` 已覆盖目标范围 | 显式 flush 在这个范围内是空操作，可省略 |
| 原生顺序不足，且 `…FLUSH_WRITES_OPTIONS` 支持 HOST | 以当前 context 为目标调用 `cuFlushGPUDirectRDMAWrites`，检查返回成功 |
| 原生顺序不足，也没有所选 flush 能力 | 改用平台明确支持的同步协议、库路径或主机中转，不能假设等待足够久就有保证 |

[CUDA 设备 API](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__DEVICE.html)还专门说明多个硬件路径可属于不同排序域。同时使用时，即使设备回报很强的原生范围，也要自行保证路径间顺序。flush 不负责等待尚未到达的未来消息。另一种可用手段是设备支持的 stream wait 加 `CU_STREAM_WAIT_VALUE_FLUSH`，其保证依赖写操作在等待条件满足前已确保到达设备，详见[枚举与先决条件](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-driver-api/group__CUDA__TYPES.html)。

传统注册路线涉及的 `CU_POINTER_ATTRIBUTE_SYNC_MEMOPS` 约束相关 CUDA 内存操作的同步行为，避免某些本来可能异步返回的路径与外部访问冲突。它不能通知远端，也不能使已在执行的消费 kernel 自动同步。类似地，GPU 生产者自己执行 fence 并不等于所有其他线程已经完成生产。要先把所需生产者纳入同步范围。

### 9.4　协议二，两个 GPU 用 NVSHMEM 的信号协作

现在不要求 CPU 在每条消息中交接。设每槽有对称的 `dst` 和独立、不重叠、符合 API 对齐的 64 位 `sig`，初始化为 0，代次 e 从 1 开始。每端各一个一维 CTA 负责这一槽，A 同一时刻只允许一个未归还代次。示意代码省略初始化、错误和反向 credit 实现。

```cpp
// A 的生产 CTA
produce_my_part(src);
__syncthreads();
if (threadIdx.x == 0) {
    nvshmem_putmem_signal(dst, src, n, sig, e, NVSHMEM_SIGNAL_SET, pe_B);
}
__syncthreads();  // 整个 CTA 再复用本地源

// B 的消费 CTA
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(sig, NVSHMEM_CMP_EQ, e);
}
__syncthreads();
consume_my_part(dst);
__syncthreads();
// 由一个线程通过反向协议归还本代 credit
```

A 的第一次 CTA 同步确保发请求的线程能观察同块其他线程的生产结果。B 的等待使用库定义的同步原语，随后同块线程再共同读取。B 读完才发回执。若 A 允许下一代抢先覆盖，B 等于 e 的等待可能永远错过该值。改用大于等于只能解决部分计数等待问题，不能找回被覆盖的业务字节。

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

## 10　把所有改变放回同一条 WRITE

### 10.1　逐环节对照

下表固定非内联、普通门铃。后三列均为两端直接显存访问，IBGDA 列选原生 GPU handler、GPU 控制缓冲。H2RD 只替换表中的目标端，D2RH 只替换源端。预制路径与辅助门铃的差异见表后。

| 阶段 | H2RH | CPU 提交 D2RD | GPU 请求，IBRC 代理 | 原生 IBGDA |
| - | - | - | - | - |
| ① 长期资源 | CPU 建 PD、QP、CQ、UAR | 同左，加 GPU 运行时 | 加共享请求环与代理线程 | 加设备队列、GPU 可访问的 UAR 与元数据 |
| ② 内存注册 | 两端主机页与 DMA 映射 | 两端各自导出或注册显存 | 同直接 D2RD | 同直接 D2RD，另注册控制缓冲 |
| ③ 源就绪 | CPU 生产者同步 | CPU 等 GPU 事件 | GPU 同步后发布请求 | GPU 同步后准备硬件请求 |
| ④ 谁写 WQE | CPU provider | CPU provider | CPU 解析软件请求再经 provider | GPU 分配槽、查表、填段 |
| ⑤ 谁发布 | CPU DBR、MMIO | 同左 | 代理侧 CPU DBR、MMIO | GPU 连续前缀、DBR、MMIO |
| ⑥ HCA 从哪取 WQE | 主存 SQ | 主存 SQ | 主存 SQ | 显存 SQ |
| ⑦ 源鉴权与载荷 | 本地 lkey → 主存 DMA 读 | lkey → 显存 P2P 读 | 同左 | 同左，内联分支另算 |
| ⑧ 网络 | RC 分包、PSN、ACK 和重试 | 同一类 RC WRITE | 同左 | 选 RC 时同左 |
| ⑨ B 端鉴权与放置 | rkey → 主存 DMA 写 | rkey → 显存 P2P 写 | 同左 | 同左 |
| ⑩ 谁处理 A 完成 | CPU 读主存 CQ | 同左 | CPU 处理，按需通知 GPU | GPU 查完成进度与回收 |
| ⑪ B 何时可读 | 目标协议与主机内存序 | 目标协议和 GPU 可见性 | 依所用库的通知及同步 | 同样需要目标协议 |
| ⑫ 何时能覆盖 B | 消费后归还槽位 | 同左 | 同左 | 同左 |

预制请求把第 ④ 步提前，在第 ⑤ 步由 GPU 侧触发。CPU 辅助 IBGDA 在第 ⑤ 步拆成 GPU 发布索引、CPU 代写门铃。GPUNetIO 的低层 API 允许显式安排第 ④、⑤、⑩ 步。GDRCopy 是 CPU 访问显存的可选方法，可能服务于这些步骤中的某个控制字段，无法单独填满一列。

### 10.2　为 128 B 写一份总线明细

下面数的是逻辑访问，假设单请求、无预取、成功报告、无 inline 和 BlueFlame。忽略链路层开销和硬件内部缓存。表里的「一次」代表一次逻辑动作，实际可能被拆分、合并或命中缓存。

| 对象 | CPU 提交 H2RH | CPU 提交 D2RD | GPU 原生 IBGDA |
| - | - | - | - |
| WQE 与 DBR 写入 | CPU 写主机内存 | CPU 写主机内存 | GPU 写本地显存 |
| 设备通知 | CPU 向 NIC 写门铃 | 同左 | GPU 向 NIC 发 P2P MMIO 写 |
| 描述符获取 | HCA 读主存处的描述符 | 同左 | HCA P2P 读显存处的描述符 |
| 128 B 源数据 | HCA 读主存的两段 | HCA P2P 读 GPU 数据，分段依实际映射 | 与前列相同 |
| 128 B 目标数据 | B HCA 写主存 | B HCA P2P 写显存 | 与前列相同 |
| A 完成进度 | HCA 写主存 CQ，CPU 读 | 同左 | HCA 写显存 CQ，GPU 读 |

给这张表做三次删改就能得到更多路径。inline 删除独立源 DMA 读，增加描述符长度。BlueFlame 可省相应的描述符 DMA 获取，增加门铃方向写入的字节。双端 staging 在 H2RH 列前后各加一次 128 B 拷贝，外加拷贝完成与控制交接。**不要把 CPU 写主存 DBR 自动记成一笔 PCIe MMIO**，也不要把网络单包当成 PCIe 单个事务。

## 11　性能预测，先选计时终点

### 11.1　同一条消息至少有四种计时终点

设 t₀ 为数据在 A 生产完成的时刻。随后可以分别量到应用提交返回、A 侧确认完成、B 侧安全可读、B 消费并归还槽位。对比两条方案时，必须从同一事件开始并截至同类事件。若基准从 kernel 内第一条计时指令开始，就没有包含 CPU 启动 kernel 的时间。若只量 GPU 往代理环写请求的时间，也没有量到 CPU 真正让 NIC 开始工作。

对一个没有并发的小消息，先用下式追踪依赖。各项指不能被前一步隐藏的增量，时间允许流水重叠。

```text
共同前段 ≈ 生产者交接 + 排队 + 请求准备 + 发布 + WQE 获取
          + 首段源数据读取 + 首包传输与响应端接收
本地完成 ≈ 共同前段 + 余下请求的可靠确认进度 + 本地 CQ 更新和观察
远端可用 ≈ 共同前段 + 余下数据放置与有序通知 + 可见性处理 + 消费者调度
槽位回收 ≈ 远端可用 + 消费时间 + 反向 credit 延迟
```

这是依赖分解，并没有规定本地完成一定早于远端可用。一条长消息按块流水后，源读、网络、目标写大量重叠，不能把三次「总长度除以带宽」直接相加。只有完全串行的 staging 才近似在核心传输前后顺次加 D2H 和 H2D。

### 11.2　吞吐量的上界，为什么小消息最吃提交率

令 n 为每个独立网络请求的有效字节，R 为整条控制路径能够持续驱动的请求数每秒，W 为最多在途请求数，T 为实际限制该窗口回收的平均时间。Bsrc、Bnet、Bdst 分别为可持续源读、网络净载荷和目标写带宽。简化上界为

```text
B有效 ≤ min(Bsrc, Bnet, Bdst, n × R, n × W / T)
```

若通知与回收另有上限，还要对每个受限资源分别取最小值。若一条逻辑 put 拆成四个网络请求，R 用硬件请求率时必须相应换算。若多个线程合并成一条网络请求，也要反向换算。这个不等式适合排除不可能的目标，没有包含拥塞、共享链路、缓存失效和尾部排队。

**手算**　200 Gb/s 的十进制裸速率是 25 GB/s，每条消息要达到线速所需的请求率如下，先忽略所有协议开销。假设用于回收的 T 为 5 μs，取窗口需求的向上整数。

| n | 所需请求率 | 所需最小在途数 |
| - | - | - |
| 128 B | 195.31 M/s | 977 |
| 512 B | 48.83 M/s | 245 |
| 2 KiB | 12.21 M/s | 62 |
| 16 KiB | 1.53 M/s | 8 |

若代理只能持续处理 4 M 请求/s，128 B 的有效吞吐即使无其他瓶颈也只有 0.512 GB/s。16 KiB 时同样的请求率已足够覆盖链路需求。此时再把提交率翻倍不一定改变带宽。反过来，如果算法每发一条就必须等 B 返回，W 接近 1，增配 64 条队列也不会凭空产生 64 份独立工作。

对 PCIe 非 posted 读还可以独立使用同一思路。若最多有 F 字节读请求在途，平均读返回时间为 τ，则带宽受 F/τ 限制。较长拓扑、较少可用读标签或较小有效读块都可能让 D2RH 比 H2RD 更早遇到上限。这个模型提出候选原因，不能仅凭方向差就锁定某一硬件结构。

### 11.3　每条技术路线能消掉什么成本

| 路线 | 最可能获益的条件 | 为什么可能更慢 | 区分原因的观察 |
| - | - | - | - |
| staging | 直连不可用、P2P 读弱、长块可流水 | 额外拷贝、同步和主存流量 | 比较不分块与双缓冲，观察 D2H/H2D 是否暴露 |
| CPU 驱动 GDR | 载荷已在 GPU，大块且 CPU 已掌握目标 | 等 GPU 事件、CPU 调度、源端 P2P 读 | 先测 H2RD 和 D2RH，隔离方向 |
| 预制后触发 | 地址和长度稳定，数据就绪时间不可预测 | 模板准备、复用以及多个流共队列的等待 | 固定路由和动态路由分别测 |
| IBRC 代理 | 独立请求少，CPU 有空闲核，短请求依赖强 | 高并发代理排队、CPU 抢占或降频 | 记录代理核利用率、频率、环积压和长尾 |
| CPU 辅助 IBGDA | GPU 可填队列但不能写 UAR，许多 WQE 可合批 | GPU 仍需维护队列，CPU 仍须发现进度 | 记录索引发布到真实门铃的间隔 |
| 原生 IBGDA | GPU 动态决定，大量独立小消息，代理已饱和 | 单线程建 WQE、锁、屏障、P2P 取 WQE、轮询占 SM | 分别扫并发、QP、批次和 quiet 频率 |
| GPUNetIO GDAKI | 能针对线程或 warp 定制队列、完成和合批范围 | 共享保护、等待或不合适的 handler 增加开销 | 对齐同一操作语义，明确控制缓冲与门铃方式 |
| GDRCopy 辅助 | 高频、短小、可长期映射的 CPU 控制访问 | CPU 读显存慢，映射成本或同步占主导 | 分开测映射、稳态写和稳态读 |

**计算通信重叠要按整个迭代计时。** 假设计算单跑 40 μs，代理通信单跑 20 μs，二者理想重叠时总时间约 40 μs。将通信移入 GPU 后即使通信缩到 12 μs，若计算因 SM、寄存器、内存带宽争用变成 47 μs，总时间也可能增加。反过来，GPU 能在每个小块就绪时提早发出，哪怕单条请求较慢，也可能缩短末尾等待。此例是反事实算例，实际要同时记录计算独跑、通信独跑、并行运行和最后一个消费者完成的时间。

## 12　用五组公开实验检验预测

以下只在每组内部比较。微秒数绝不按不同论文直接相减。GB/s 为十进制，MiB/s 为二进制。公开数据未能统一代际、消息语义、队列配置和计时端点，因而不能据此给所有技术排一个总名次。

### 12.1　主机 WRITE，inline 的分界能被看见吗

[AMD EPYC 9006 HPC Tuning Guide，文档 73207，`7.6 表 7-5～7-7](https://docs.amd.com/api/khub/documents/dmYspIYnfq3hd3wjwSMJmw/content#page=43)。两节点、ConnectX-7、NDR 400 Gb/s、PCIe 5.0 ×16、MTU 4096，绑核，10000 次。带宽是单向双 QP 的 `ib_write_bw`，时延是另跑的 `ib_write_lat\`，以往返的一半报告。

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

[NVIDIA，2022，NVSHMEM 与 GPUDirect Async，图 3～5](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。测试环境为四台 DGX-A100，ConnectX-6、200 Gb/s IB、Quantum HDR。点对点带宽实验用不同节点的两个 PE，按 CTA 分配 QP。

- `shmem_put_bw` 每 CTA 一个通信线程。IBRC 在至少 4 个 CTA、16 KiB 时能达到峰值，IBGDA 在 64 个 CTA、2 KiB 时即可达到峰值。小于 1 KiB 的 block put 吞吐最高相差 9.5 倍。这是各自扩展并发的结果。

- `shmem_p_bw` 换成每 CTA 1024 个线程，每次提交 8 B 标量。IBRC 约 1.7 MOPS，IBGDA 未合并时最高约 180 MOPS。满足 warp 内连续地址等合并条件后，逻辑操作率可接近 2000 MOPS。多个逻辑操作共用网络请求，不能将它解读为网卡每秒处理 20 亿条独立 WRITE。

### 12.5　同一平台，单条慢与吞吐高能否同时成立

[GPU-Initiated Communication: Dissecting Down to the Bone，预印本，表 2、3、5 与图 8](https://arxiv.org/abs/2610.01380)。取 P-IB 平台，H200、ConnectX-7、200 Gb/s IB，选与 GPU 共 PCIe switch 的 NIC。单操作测试固定一对节点，一个 GPU 线程发 8 B，最多一条在途，报告三次独立进程运行的 p50。NVSHMEM 公共 IBGDA 路径采用每个 peer 两条 RC QP。

| 路径 | GPU 发起调用耗时，μs | put 加相应完成等待，μs | 收到远端回答的 RTT，μs |
| - | - | - | - |
| NVSHMEM IBRC | 0.99 | 6.40 | 11.07 |
| NVSHMEM IBGDA 公共接口 | 5.31 | 11.10 | 21.50 |
| NCCL GIN GDAKI，inline | 1.60 | 6.02 | 10.50 |

要先解释表头。代理第一列只量到 GPU 发布软件请求，CPU 后续建 WQE 还没计入。第二列按照各库完成例程结束。第三列是单独的问答协议，NVSHMEM 用 put-with-signal，GIN 有自己的信号语义。看同一栈的 IBRC 与 IBGDA，连第二列也出现前者更快的结果，单凭「少一次 CPU 交接」不能确定胜负。

同一研究改为并发流水线，用 24.8 GB/s 的 90% 作门槛。IBGDA 在 512 B 首次达到，IBRC 预热后是 7 KiB，冷态是 32 KiB。这里的冷暖包括代理 CPU 运行状态。另一个 8 B inline 的消息率实验中，NVSHMEM 3.7.2 采用每 CTA 256 线程、每门铃 32 个 WQE，从 1 QP 和 1 SM 的 25.2 Mmsg/s 扩到 16 QP 和 16 SM 的 250 Mmsg/s。这些点改变了并行资源，不应当作免费加速。预印本数据宜等待独立复现。

**独立交叉检查。** [GPU-Initiated Networking for NCCL，表 III、\`V-A、图 4](https://arxiv.org/pdf/2511.15076#page=10) 在 EOS 的两块 H100 上测试 put-with-signal ping-pong，节点配置 8×400 Gb/s 计算网络，NVSHMEM 3.4.5、NCCL 2.28。4～128 B 的 RTT 分别为 IBRC 16.0 μs、IBGDA 24.3 μs、GIN Proxy 18.0 μs、GIN GDAKI 16.7 μs。一个库内代理较快，另一个库内直接提交较快，进一步说明运行时实现与完成范围必须进入性能模型。节点总端口配置没有证明一个小消息动用了八条链路。

## 13　如何用最少的源码和测量验证整条路径

### 13.1　只追四个值，先不用读懂完整驱动

| 追踪值 | 从哪里开始 | 到哪里停 | 读完应能解释 |
| - | - | - | - |
| `0x400FC0` | 第 3 节的 `s.addr` | [CPU provider 填段](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1152) 与 [GPU 填段](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705) | 哪些字段最终交给 HCA，何时根本没有外部源地址 |
| `0x801080` | `w.wr.rdma.remote_addr` | [RC RADDR](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L888-L896) 和协议 RETH | 为什么 A 能写 B，却无需获知 B 的物理页 |
| 下一空位 102 | [GPU submit](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1652-L1696) | GPU 直接写 UAR，或 [CPU 代理读取进度](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492) | 为什么原子加不能替代发布，为什么 handler 改变最后一跳 |
| 标识 17 或代次 e | 发送 `wr_id`，应用立即数，或对称信号 | [本地完成处理](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) 或 B 的等待 | 这三种信息各给谁看，哪一种能触发 B 消费 |

第一次读只找「哪个对象被写入，下一次是谁读它」。例如 `qp->tx_wq.bf` 是一个指针，先看初始化时它指向 UAR 还是共享槽，再看写入的值。只沿变量名猜硬件角色，容易把辅助模式认成 GPU 直接门铃。

### 13.2　一次可执行的实验设计，不给未经测试的跑分脚本

**第一轮，隔离载荷。** 使用相同的双机、NIC、端口、CPU 亲和性和路径 MTU，单向运行 H2RH、H2RD、D2RH、D2RD，再跑双端 staging。尽可能统一非内联、单 SGE、CQ moderation、队列深度、消息尺寸和在途数。先验证注册和远端正确性，再比较 8 B、128 B、512 B、2 KiB、16 KiB、1 MiB。检查 [perftest](https://github.com/linux-rdma/perftest) 所用版本、编译时 CUDA 支持和接收端配置，不能仅凭命令名称判断两端缓冲类型。

**第二轮，隔离控制。** 保持直接 D2RD。比较 CPU verbs、IBRC、IBGDA 直接门铃、可用时的辅助门铃及 GPUNetIO。先做单线程、单在途、每次完成等待，再逐步增加在途、CTA、QP，每轮只改变一项。若系统不支持某种模式，将该格记为不可用，禁止把自动回退后的结果贴上原生标签。逐请求 quiet 和批量 quiet 分开报告。

**第三轮，回到工作负载。** 例如每个专家收到若干路由块才能开始计算。保留真实目的分布、热专家倾斜和末块到达时间。比较每块就绪即发、每个目的聚合后再发、固定大小微批三种策略。记录第一个块可用、最后一个必需块可用、整轮计算完成的时间。最繁忙的目标或最后一块可能比平均带宽更能决定迭代延迟。

每轮都应记录硬件和软件版本、拓扑与 GPU/NIC 配对、实际 transport 与 handler、注册方式、控制缓冲位置、生产与消费协议、CPU 频率和核占用、GPU SM 使用及在途窗口。区分首次注册、热态与闲置后恢复。报告 p50、p99、有效 GB/s、逻辑操作率及可获得的硬件消息计数。单向跨机器时间戳要先校准时钟，否则使用本地计时的问答，并明确 RTT/2 依赖对称性。

**正确性判据。** 每一代写入槽号、代次、分块编号和确定性的字节模式。B 在约定的可读事件后校验完整内容，随机延迟消费，并让发送速度超过消费速度一段时间。测试要覆盖跨页、跨 MTU、队列回绕与尾批。仅检查最后一个字节，可能漏掉前半段仍属于旧一代的错误。出现 WC 错误、代次错误或校验不一致时，先停用该轮性能结果。

### 13.3　怎样用反例推翻一个初步诊断

| 现象 | 首先怀疑 | 下一项最有区分力的对照 |
| - | - | - |
| D2RH 与 D2RD 同慢，H2RD 接近主机基准 | 源端 P2P 读受限 | 只改变 A 的 GPU/NIC 配对与读并发，检查实际直连 |
| 直接门铃提高小包消息率，大包无变化 | 控制提交率上限移走 | 增大消息、检查线速及每秒门铃数 |
| GPU 发起后单条更慢，多条更快 | 单线程建队列和等待成本较高，能靠并发摊薄 | 控制相同完成范围，逐步放大 W，再扫 QP 数 |
| A 已成功，B 偶见半新半旧 | 通知与数据无序、消费可见性或过早复用 | 单 QP、单写路径、每槽一代、明确同步后再启动新 kernel |
| CPU 仍忙但 GPU 确实写 WQE | 辅助门铃或其他运行时线程 | 看 CPU 栈是否读取完整请求、只更新索引，或只处理管理事务 |
| 通信基准变快，推理迭代反而慢 | GPU 资源争用或末块延迟 | 对比计算独跑与重叠时长，画每个目标最后一块的到达时间 |

### 13.4　结论的适用边界

能从公开代码确认的是提交对象、字段、内存注册路径、发布操作和软件如何观察完成。本文没有证据给出特定 ConnectX 对某次 WQE 的确切缓存命中、实际 DMA 读笔数、内部鉴权与翻译的微观先后、特定 GPU 每级缓存的失效时刻。实际环境是否选择了某条路径，需要运行时日志、正确性测试和计数器。第 12 节的数字是有条件的参照，不构成对另一台机器的速度承诺。

## 14　TODO　把同一条 WRITE 迁移到华为 UB 体系

本节只定义下一轮取证任务。把已经掌握的机制当作问题清单，不预设另一套架构有同名或一一对应的硬件对象。

| 沿用的问题 | 要找的 UB 证据 | 能否定错误类比的最小观察 |
| - | - | - |
| 谁定位队列，谁解释源字节 | 建队列时的上下文字段、源 SGE、Segment 注册与实际 provider 填写 | 改变一个本地段描述，检查哪一处硬件可见字段真实变化 |
| 远端地址和权限从何而来 | 导入对象、事务字段、目标保护与翻译规则 | 保持地址不变，比较授权描述或访问类型的变化 |
| 加速器内存如何供通信引擎访问 | 实际设备、驱动注册与映射 API、可达性和拓扑 | 先验证设备内存可直接作为载荷，再独立验证设备能否访问门铃 |
| 加速器能控制到哪一步 | 请求队列、完成队列、发布机制及 CPU 进度线程 | 区分软件代理、代敲门铃、预制触发和设备动态提交 |
| 完成以后谁能读 | 本地完成、目标通知、设备可见性与内存序规范 | 代次协议下延迟消费、跨队列和回绕测试 |
| 性能收益来自哪里 | 同任务、同计时边界的分层对照 | 依次只改载荷位置、提交者、并发窗口与目标通知 |

下一轮仍从 128 B 跨页和 10 KiB 分段两个实例开始。先按实际设备确认能力，再判断能否推广到加速器直接访问与自主发起。最后要能分别指出，哪段数据少走了一次拷贝，哪一次通知换了执行者，哪一个完成事件改变了后续可安全执行的动作。
