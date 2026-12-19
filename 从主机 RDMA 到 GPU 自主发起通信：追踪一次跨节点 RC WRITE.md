# 从主机 RDMA 到 GPU 自主发起通信：追踪一次跨节点 RC WRITE

**研究范围**　Linux · NVIDIA 独立 GPU · PCIe · ConnectX / mlx5 · 双机 InfiniBand 可靠连接（RC）

两台服务器 A 和 B 各有一块 GPU 和一块支持远程直接内存访问（RDMA）的网卡。A 每处理一份输入就产生 32 个单精度数，共 128 B。B 收到一份结果后，用它计算一个分数。两端约定把 B 的接收数组分成若干个槽，每槽能放一份结果。结果和槽都从 0 编号。我们跟踪编号 17 的结果，简称「块 17」。A 刚算完这 128 B，B 也已同意 A 使用槽 3。

站在写程序的人的位置，我们希望说一句「把块 17 写进 B 的槽 3」，然后继续计算。要把这句话变成一段正确的程序，至少要解决三个问题。

1. A 的网卡能否直接读这 128 字节，B 的网卡能否直接把它写进显存？

2. 数据就绪的那个时刻，谁知道目的地，谁有权把这个决定变成网卡能执行的请求？

3. B 的 GPU 看到什么证据后可以读槽 3？A 又要等到什么时候，才能用下一块数据覆盖同一个槽？

**先看整个任务，再进入网卡内部。** 应用决定发什么。通信软件把这次决定写成网卡能执行的指令，称为工作队列元素（WQE），再通过一次称为「敲门铃」的设备写通知网卡。A 的网卡按指令取数，B 的网卡把收到的字节放进槽 3。B 的程序还要知道哪一代数据可以读，读完后把槽还给 A。指令、数据和槽位使用权沿着不同的路径传递。

### 从哪一层进入这次写入

| 读者要做的事 | 本文用什么来解释 | 读到哪里 |
| --- | --- | --- |
| 已经会调 CPU 上的 `ibv_post_send`，想知道其后发生了什么 | 从应用的工作请求追到网卡指令、网络包和完成记录 | 第 1～4 章 |
| 希望网卡直接搬运 GPU 算出的 128 B | 保留 CPU 提交，只改变网卡能访问的内存 | 第 5 章 |
| 希望 GPU 算完就决定发送 | 从 GPU 程序里调用通信库 NVSHMEM 的一行 `put`，换两种库内实现，跟踪谁写指令、谁通知网卡 | 第 6～7 章 |
| 在另一份 GPU 程序里看到不同的通信接口 | 对照应用调用和底层队列操作，判断它与前面哪一步相同 | 第 8 章 |
| 要让 B 读对数据，还要让 A 安全复用槽 3 | 从到达证据一路追到消费回执 | 第 9 章 |
| 要判断更换路径是否值得 | 对齐测量终点、推导上界、核对实验，再列出迁移到另一种互连前要重查的条件 | 第 10～14 章 |

**证据约定**　协议和 API 决定调用者能依赖的行为。固定版本代码解释某条具体路径。实验数字是公开测量，本文未做本机硬件实测。第 11 章给出可验证的预测，第 12 章说明哪些预测已有实验支持。示例地址、页表项和时间算例均为教学设定。以下不推测 ConnectX 未公开的缓存层数、查表时钟周期或每条消息实际发出的 PCIe 包数。

## 1　把载荷位置和提交者分开考察

先做两个相互独立的选择。第一个选择决定**网卡从哪里搬数据**。即使结果来自 GPU，程序也可以先把它复制到主存。第二个选择决定**谁把指令交给网卡**。即使网卡可以直接读显存，仍然可以由 CPU 下指令。反过来，只看到 GPU 在调用通信函数，也无法知道最后是谁通知网卡。

为了给后面的比较找一个起点，第 2～4 章暂时让 CPU 生产和消费相同的 128 B。先在这条熟悉的路径上弄清数据地址、队列地址和完成事件各有什么用。第 5 章再恢复两端的 GPU 计算，在同一个 GPU 任务内比较有无主机暂存区。

### 1.1　两端载荷的位置

A 的程序指定源地址、长度和 B 的目标地址，B 不必为普通 RDMA WRITE 逐条提供接收数据的缓冲区描述。两端事先约定好可写范围。下面采用非内联方式，即网卡指令里只记录源数据在哪里，网卡另行去读那 128 B。

本文把执行 RDMA 的网络适配器称为 HCA，泛称网卡（NIC）。H 表示主存，D 表示显存，R 表示跨节点。读表时看名称的首尾两个字母，例如 H2RD 表示从 A 的主存读，跨网后写入 B 的显存。P2P 在这里指一台机器内网卡与 GPU 之间的直接设备访问。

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

把这四个动作分给不同的执行者，得到下面几条路径。先只看分工。表中「代理」指持续检查请求或进度、替 GPU 做一部分工作的 CPU 线程。CPU 提交时，实际编码 WQE 的通常是应用进程中的用户态设备库，后文称为 provider。

| A 端的分工 | 谁决定目标和时机 | 谁生成 WQE | 谁通知网卡 | 谁观察发送完成 |
| --- | --- | --- | --- | --- |
| CPU 直接提交（第 3、5 章） | CPU 组织发送，必要时等 GPU 算完 | CPU | CPU | CPU |
| GPU 触发预制请求（6.2） | CPU 预定目标，GPU 决定触发时机 | CPU | GPU | 取决于预制的回收安排 |
| GPU 交出完整请求（6.3） | GPU | CPU 代理经 provider | CPU | CPU，再按需回复 GPU |
| GPU 直接操作网卡（7.1～7.5） | GPU | GPU | GPU | GPU |
| GPU 只请 CPU 代敲门铃（7.6） | GPU | GPU | CPU | GPU |

最后三行中的 GPU 程序可以写出完全相同的一次调用。判断实际分工，最有用的一条证据是 CPU 线程正在读什么。要是它读到「从哪里取 128 B，写往谁的哪个槽」，它还得组织这条写入。要是它只读到「这条队列可以向前推进两个位置」，网卡需要的指令已经有人填好了。

### 1.3　用 128 B 追地址，用 10 KiB 区分页和包

**小例子**　在主存基准中，A 从已注册的源内存区域（MR）的 `0x400FC0` 起取 128 B，写到 B 目标 MR 的 `0x801080`，这里约定它是槽 3 的起点。两端按 4 KiB 的页翻译，下列地址只用于主存算例。A 的 MR 起点 `0x400000`，B 的 MR 起点 `0x800000`，各长 64 KiB。B 的接收数组从 MR 内偏移 `0xF00` 开始。槽 3 之前有三个槽，故它的起点是 `0x800000 + 0xF00 + 3 × 128 = 0x801080`。

这次读取的起点距 4 KiB 边界只剩 64 B，B 这次写不跨页。设路径的最大传输单元（MTU）为 4096 B，用它决定这次 WRITE 的载荷如何分包。先让 WQE 只描述源数据的位置，网卡从发送队列取 WQE，再另读源数据。暂时不用内联载荷（inline）或整条 WQE 推送（BlueFlame），并为每条请求显式要求成功完成记录。第 3.3 节再分别打开这两个选项。

**大例子**　这是另一次独立测试，预留足够大的可写范围。只把长度改成 10 KiB，保持两端起点、MTU 和单个源描述不变。第 2.3 节算要覆盖几页，第 3.1 节算需要多大的 WQE，第 4.1 节把页数、WQE 数、网络包数和成功完成数并排核对。

## 2　H2RH 的准备工作，先建立三套寻址关系

块 17 要从 A 主存的 `0x400FC0` 写到 B 主存的 `0x801080`。即使两个进程都知道这对地址，A 的 CPU 仍得知道往哪里通知网卡，网卡也得知道去哪里取指令。因而第一次投递之前要建立三套寻址关系。

- **门铃**让 CPU 找到网卡上接收通知的设备寄存器。
- **队列**让网卡找到存放指令和完成记录的内存。
- **载荷**让两端网卡分别在授权范围内找到源字节和目标字节。

这些关系可以在多次投递中复用。准备完成时，还没有搬运块 17 的任何字节。

### 2.1　队列、数据、门铃由谁看见

在用户态 verbs 接口下，A、B 的进程各自打开本机设备，得到设备上下文（context），后续操作通过它选用相应的用户态 provider。进程分配保护域（PD），再创建完成队列（CQ）和可靠连接队列对（QP）。同一端参与本次访问的 QP 和内存区域（MR）属于同一 PD，网卡据此检查这条队列能否使用这块内存。

一个 QP 有发送队列（SQ）和接收队列（RQ）。应用通过工作请求（WR）描述一次操作，provider 将它编码为网卡可执行的 WQE。A 用 SQ 提交 WRITE，网卡把要求报告的完成记录写入关联的 CQ。多个队列可以共享 CQ。普通单边 WRITE 自带目标地址，B 无须从 RQ 取一个接收请求来指定目的缓冲区。

A 要选中 B 的槽 3，还需要两类彼此独立的信息。

1. **送给哪个 QP。** 两端通过连接管理器或另一路控制消息协调 QP 编号（QPN）、起始包序号（PSN）、传输路径及其最大传输单元（MTU）等参数。软件让 QP 从复位（RESET）经初始化（INIT）进入可接收（RTR）、可发送（RTS）状态。此后 A 选用本地 RC QP 时，网卡可从该 QP 的设备上下文取得对端 QPN。
2. **在该端允许写哪里。** B 注册允许远端写的目标 MR，把起始地址、远端访问键（rkey）、可用长度和槽位规则交给 A。由此 A 得知槽 3 的起点是 `0x801080`。A 也要注册自己的源 MR，取得本地访问键（lkey），供本机网卡读取源数据。

以 Linux 上的 mlx5 为例，provider 在用户进程内准备队列，内核驱动把设备所需的寻址信息配置给网卡。下表中的「队列上下文」指网卡为一条队列保留的状态，区别于进程打开设备时得到的 context。网卡直接访问内存的操作称为 DMA。

CPU 通知网卡时，访问方向反过来。内存映射 I/O（MMIO）把设备寄存器映射到 CPU 能寻址的区域。CPU 向这个区域写入，事务会被送到设备。下表 UAR 中的门铃就用这种方式。

| 资源 | 用户态怎样访问 | HCA 怎样访问 | 谁预先建立关联 |
| - | - | - | - |
| SQ 环、CQ 环 | provider 用普通指针写 SQ、读 CQ | HCA 依据各自队列上下文中的地址、大小和索引读 SQ、写 CQ | provider 分配，内核驱动登记并创建硬件队列 |
| 门铃记录（Doorbell Record，DBR） | provider 更新普通内存中的队列进度字段 | 相应的 QP 或 CQ 上下文保存该记录的 DMA 地址 | provider 分配，内核网卡驱动单独建立映射 |
| 用户访问区（UAR）中的门铃寄存器 | CPU 向映射到进程的设备地址写入 | 网卡接收 MMIO 写事务 | 内核授权，provider 映射设备页 |
| 源和目的 MR | 应用指针或通信库中的地址和句柄 | 由本机 key、访问地址、PD、权限及翻译信息解释 | 内存注册，随后交换目标描述 |
| 请求标识 `wr_id` 的对应表 | provider 保存应用给 WR 指定的标识 | HCA 无须读该表，完成记录提供查表所需的队列信息 | provider 投递时保存，处理完成时查回 |

图中只画 A 端。CPU 写 SQ 和 DBR 时写的是主存，写用户访问区（UAR）中的门铃时，发出的是到网卡的 MMIO 写。反过来，HCA 访问队列和载荷时都在访问内存，区别在于它依据什么找到相应的内存。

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

**还没取到 WQE，网卡怎样知道去哪里取它？** 创建用户 QP 时，内核驱动 `mlx5_ib` 把队列缓冲区的页地址数组（PAS）、页偏移、队列尺寸和 DBR 地址等放入设备创建命令。假设门铃已经通知 A 的 HCA 有新工作。HCA 用本地 QPN 选中 QP，结合 SQ 布局和当前消费位置，算出下一个 WQE 在队列内的偏移，再按建队时提供的页信息定位 DMA 地址。即使队列各页物理上不连续，HCA 也能取到这条指令。稍后访问源载荷时才会用到指令里的 lkey。写完成记录时，HCA 另用 CQ 自己的寻址上下文。

这条建队路径以 rdma-core v56.0 和 Linux v6.12 为例。第 2.2 节另用 Linux v6.14 说明 MR 注册，两组代码分别解释建队和注册。可核验 [UAR 映射](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5.c#L2179-L2205)、[用户 QP 地址传递](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L2650-L2661)、Linux 的 [QP 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/qp.c#L990-L1048)、[CQ 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/cq.c#L753-L794) 和 [DBR 映射](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/doorbell.c#L48-L84)。用户态 verbs 的稳态提交通常不需要每条 WR 再陷入内核。

### 2.2　MR 注册究竟准备了什么

A 的 CPU 能用进程指针读出 `0x400FC0` 处的 128 B。另一个进程也可能有同样的指针值，却指向不同的物理页。A 的 HCA 将来只收到一条源描述 `{addr = 0x400FC0, length = 128, lkey = 0x123456AB}`，它怎样判断要读谁的哪两页？

应用先把源区间连同 PD 和访问权限交给 `ibv_reg_mr`。注册成功后，应用得到一个 `ibv_mr` 对象，从中读出 lkey。这里假设返回值为 `0x123456AB`。凭这个键和请求地址，HCA 可以检查访问并找到数据。注册只建立访问条件，应用仍须保证数据已经写好。

具体到普通主存、提前注册、非内联、mlx5 直接页翻译这条路径，内核和设备要衔接以下三步。

| 问题 | 预先准备的状态 | 这一步单独做完还缺什么 |
| - | - | - |
| CPU 指针背后的页能否一直供设备使用 | 内核取得并固定这段进程内存背后的页 | HCA 可用于 DMA 的地址 |
| HCA 发起总线事务时该填什么地址 | Linux DMA 子系统为该设备取得 DMA 地址段，按平台需要建立 I/O 内存管理单元（IOMMU）的地址映射 | 怎样把 WR 中的地址换成 DMA 地址，如何限制访问 |
| HCA 怎样从请求找到这些地址并检查权限 | 设备保存内存键（MKey）对应的上下文与翻译条目，包括 PD、范围、操作权限、页大小和页地址信息 | 业务数据何时就绪仍由应用同步 |

#### 2.2.1　同一个 mlx5 名字，谁在用户态，谁在内核态？

`ibv_reg_mr` 是应用看到的入口。rdma-core 里的 mlx5 provider 在应用进程中运行，Linux 里的 `mlx5_ib` 和 `mlx5_core` 属于内核驱动。注册要固定用户页和配置设备，调用会从用户态进入内核。以后每次投递时，provider 可以直接使用已经建好的资源。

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

按注册调用的先后，四处源码分别对应图中的跨层交接。

1. [rdma-core 的 mlx5_reg_mr](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L630-L650) 在应用进程内运行。它准备用户态 MR 对象，调用 `ibv_cmd_reg_mr`，把用户区间起点和 HCA 使用的 MR 起点等参数传入内核。普通注册时这里的两个起点都取 `0x400000`。第 3 章里写 SQ、敲门铃的也是这个用户态 provider。

2. [内核 uverbs 的分派](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/uverbs_cmd.c#L700-L741) 从 PD 找到对应的 RDMA 设备，再调 `pd->device->ops.reg_user_mr`。这里的 `ops` 是内核设备操作表。第 3 章投递时另有一张用户态函数表。

3. [内核 mlx5_ib 的 mlx5_ib_reg_user_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1519-L1544) 在普通预注册分支调用 `ib_umem_get` 准备这些页，再调用 `create_real_mr` 配置设备的 MR。这里执行的是内核态注册逻辑。

4. [内核 mlx5_core 的创建命令](https://github.com/torvalds/linux/blob/v6.14/drivers/net/ethernet/mellanox/mlx5/core/mr.c#L39-L56) 展示了新建 MKey 时内核和网卡之间的分工。若复用缓存的对象，执行的是相应的更新路径。真正执行后续业务 WQE 的是 HCA 硬件。

#### 2.2.2　「针对这块 HCA 做 DMA 映射」究竟做了什么？

第 2.2.1 节中，`mlx5_ib` 调用 `ib_umem_get` 处理 A 从 `0x400000` 开始的 64 KiB 主存区间。页大小为 4 KiB，先取前两页。假设 IOMMU 启用了地址翻译，设备直接读这块内存，无须中转。表中每行的进程虚拟地址（VA）、主机物理地址（PA）和设备 DMA 地址都指向同一页的开头。第 5 章讨论 GPU 对等访问时，会重新检查这里的平台假设。

| MR 中的位置 | 进程 CPU VA 页首 | 主机物理页首 PA | 这块 HCA 可用的 DMA 页首 |
| - | - | - | - |
| 第 0 页 | `0x00400000` | `0x31200000` | `0x90000000` |
| 第 1 页 | `0x00401000` | `0x78A00000` | `0xB2000000` |

**第一步，固定页。** 内核沿当前进程的地址空间取得这些页并持有必要的引用。CPU 虚拟地址连续，物理页可以相距很远。固定页是为了让设备在约定的有效期内能持续访问这些物理页。它不会把两页拼成连续物理内存，也不会把 CPU 页表交给网卡。

**第二步，为指定设备取得 DMA 地址。** Linux 把页组织成散布/聚集表，交给 DMA 映射接口。这个调用同时有「哪些内存」和「哪个设备来访问」两个输入。内核根据该设备的 DMA 寻址能力、总线路由和所绑定的 IOMMU 翻译域，返回它可以使用的地址段。若需要 IOMMU 翻译，在本例中就要让该设备发出的 `0x90000000` 对应 PA `0x31200000`，`0xB2000000` 对应 PA `0x78A00000`。

为什么强调「这块」？换一块 HCA，设备可能处在另一个 IOMMU 域中。同一物理页可以获得另一组 DMA 地址，同一个 DMA 数值也可能指向不同物理页。两块设备也可能共享域而获得相同数值。结论是映射结果有设备适用范围，不能仅凭数值相同就跨设备复用。映射按设备及其翻译环境生效，并不要求每个 MR 都建一个独立的 IOMMU 域。

如果平台使用直接 DMA 或恒等映射，DMA 地址可能与 PA 数值相同，Linux 仍通过相应接口取得可用地址，并不一定新增 IOMMU 页表项。映射建立阶段准备的是地址关系，本例没有拷贝这 128 B 业务数据。

[Linux v6.14 的 ib_umem_get](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem.c#L209-L244) 先调用 `pin_user_pages_fast`，再组织页列表，最后调用 `ib_dma_map_sgtable_attrs(device, …)`。这里的 `device` 就是「针对谁」。接口把 DMA 地址和长度记录到散布/聚集表里，映射后的段数不一定等于原始物理页数。[Linux DMA API 的 X、Y、Z 地址示例](https://docs.kernel.org/core-api/dma-api-howto.html)解释了这三类地址。

#### 2.2.3　既然有了 DMA 地址，为什么还需要 MPT 和 MTT？

DMA 映射完成后，内核拿到了前两页的 DMA 地址。应用将来交给网卡的却是 lkey 和 `0x400FC0`，并没有给它第一字节的 DMA 地址 `0x90000FC0`。内核还得把这两组地址的对应关系和访问限制配置给网卡。这就是第 2.2.1 节里 `create_real_mr` 要解决的问题。

在 Mellanox 编程手册的模型中，**内存保护表（Memory Protection Table，MPT）**保存 MKey 上下文。HCA 用 key 选中其中一项，检查该项是否有效、是否允许本次访问，再按项内的翻译参数解释地址。这里的 MKey Context 就是被选中的那项状态。在直接页模式下，**内存翻译表（Memory Translation Table，MTT）**为这个区域逐页提供 DMA 地址。

假设 A 的源 MR 和发送 QP 都属于本机编号为 7 的 PD。对示例 key `0x123456AB`，先把 `0x123456` 看作选表项的索引，把 `0xAB` 看作表项要求的匹配值（variant）。

| 设备可用的逻辑状态 | 本例 A 端的简化值 | HCA 用它回答的问题 |
| - | - | - |
| MPT 中索引 `0x123456` 处的上下文 | 有效，variant 为 `0xAB`，PD 为 7，允许本地读 | 当前 key 和使用它的 QP 能否发起此类访问 |
| 同一上下文中的区间 | MR 起点 `0x400000`，长度 `0x10000` | 请求是否越界，区间内偏移多少 |
| 同一上下文中的翻译参数 | 直接页模式，页大小 4096 B，关联本 MR 的一段翻译条目 | 按多大的粒度拆分偏移，到哪里取翻译信息 |
| 关联的 MTT 第 0 项和第 1 项 | 页首 DMA 地址分别是 `0x90000000`、`0xB2000000` | 对这两页分别发往哪个 DMA 地址 |

这是教学模型，省略了条目标志和设备内部布局。Linux [create_real_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1415-L1458) 展示了直接创建和复用后更新两条路径。更新时，[mlx5_ib 准备 MTT 条目](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/umr.c#L716-L740) 用的是 `rdma_block_iter_dma_address` 返回的地址并附加有效标志。这一行把上一步 Linux DMA 映射的输出，接到了本步 HCA 翻译信息的输入。

#### 2.2.4　MKey 怎么拆？为什么有了索引还要低 8 位？

上例使用 mlx5 的 32 位普通内存键。第 31～8 位共 24 位给出索引（index），第 7～0 位共 8 位给出匹配值（variant）。手册图中也把低 8 位称为 key。下式中 K 表示完整的 32 位值。

```text
完整 key K = 0x123456AB
索引     i = K >> 8   = 0x123456
匹配值   v = K & 0xff = 0xAB
```

高 24 位让 HCA 找到候选上下文。低 8 位让它区分同一索引配不同匹配值的情况。假设此时上下文接受的值是 `0xAB`，而某条请求携带 `0x123456AC`。它仍然选中索引 `0x123456`，但低位不符，不能作为这条普通 MR 的有效 key 通过检查。即使匹配，仍要检查对象状态、PD、访问类型和地址范围。

这可以帮助识别某些旧引用。例如同一索引后来关联了不同匹配值时，旧 key 就无法匹配。低位只有 256 种取值，会重复。不能保证每次重新注册都会改变，不能把它当作永不回绕的 MR 版本号、密码、权限位或页号。

在 Linux v6.14 的一条新建路径中，`mlx5_ib` [取设备计数器的低 8 位并设置 mkey_7_0](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L90-L108)，硬件提供对象索引，`mlx5_core` [把索引左移 8 位](https://github.com/torvalds/linux/blob/v6.14/include/linux/mlx5/driver.h#L1113-L1121)后与低位合并。应用使用注册返回的完整值，无须自己拼装。位域依据见 [Mellanox 设备编程参考手册（PRM） 第 54～55 页，图 5、图 6](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=54) 和[第 60 页的上下文定义](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=60)。其他厂商的 verbs 实现可以有不同编码。

还要分清两个容易混淆的「同一个」。[mlx5_ib 对普通 MR 的赋值](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1088-L1097)可以让**同一块 MR** 的 lkey 和 rkey 数值相同。**一次跨机 WRITE** 用的却是 A 源 MR 的 lkey 和 B 目标 MR 的 rkey，两者分别在各自 HCA 解释。A 的 lkey 不过网。B 的 rkey 由 B 交给 A，再由 A 放进请求发回 B。

回到第 2.2 节开头的同址问题。两个进程可以都把 `0x400FC0` 放进源描述。假定各自独立注册、使用不同 PD，HCA 通过各自的 lkey 选到不同 MR 上下文，再用各自 QP 的 PD 等条件检查访问。即使 VA 数值相同，两个上下文也可以把它翻译到不同的页。若两者有意共享底层页，则可能抵达同一处。HCA 无须从这个 VA 反推出进程号。

#### 2.2.5　注册结束后，第一笔访问如何走到同一个物理字节？

假设 A 在注册完成后投递了这条非内联 WRITE。取第一字节时，HCA 用 `0x123456AB` 选定源 MR 并检查请求，算出 `0x400FC0 − 0x400000 = 0xFC0`。该偏移落在第 0 页，因此要在第 0 项的 DMA 页首上加 `0xFC0`。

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

CPU 通过进程页表找到物理字节。HCA 先在网卡内求出 DMA 地址，再由平台按设备所属的域翻译。两路汇合在同一物理地址。

```text
CPU 页表(0x400FC0)                             = 0x31200FC0
HCA 翻译(0x123456AB, 0x400FC0)                = 0x90000FC0
IOMMU 在该设备所属域中的翻译(0x90000FC0)        = 0x31200FC0
```

若通过 `ibv_reg_mr_iova` 把同一块内存的 HCA 起点改成 `0x600000`，第一次取数的 WQE 地址就要改为 `0x600FC0`，CPU 仍用 `0x400FC0`。这能验证网卡按 MR 规则解释地址。下文的主存算例恢复默认注册方式。见 [verbs 对 hca_va 的约定](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)。

**MPT 和 MTT 是否每次都要依次从主存读一遍？** 这两张表分别提供保护上下文和页翻译信息。上图给出逻辑依赖，不能从图中数出 PCIe 访问次数。设备可能已有上下文或翻译条目的缓存副本，一次取回也可能覆盖多个条目。即使跨页需要两个翻译结果，也不能推出有两次独立的主存读。若启用了 IOMMU，它还有自己的地址翻译及缓存。最终读取业务载荷又是另一类访问。[NSDI 2023 的 RNIC 微架构研究](https://users.cs.duke.edu/~alvy/papers/NSDI23-Husky.pdf#page=5)报告了 ConnectX 的 MTT 缓存失效观测。具体型号对这条请求产生了多少读事务，不能由公开结构体单独确定。

**把同样的检查放到两端。** A 的普通源 MR 默认允许本地读。B 则要允许远端写，目标 MR 通常设置 `IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE`，响应 QP 也须允许远端写。两机的 PD 互相独立，B 在本机核对响应 QP 和目标 MR 所属的 PD，无须比较 A 和 B 的 PD 编号。下面假设注册和映射持续有效，分别算出 128 B 涉及的全部地址。

### 2.3　手算一次跨页翻译

对任一端，令 V 为 HCA 使用的 MR 起点，L 为 MR 长度，x 为请求起点，n 为请求字节数。先检查 x ≥ V、n ≤ L、x − V ≤ L − n。按此顺序检查可避免直接计算 x + n 造成溢出。两端均取 L = 65536、n = 128，翻译粒度 P = 4096，单位均为字节。请求起点在 MR 内的偏移 d = x − V 分别为

- A 端 `0x400FC0 − 0x400000 = 0xFC0 = 4032`。
- B 端 `0x801080 − 0x800000 = 0x1080 = 4224`。

两端 V 均按页对齐。令 `page_dma[j]` 为本端 MR 第 j 页的 DMA 页首，页号从 0 开始。对请求中的第 i 个字节（0 ≤ i < n），用商取页号，余数取页内偏移。

```text
j      = floor((d + i) / P)
offset = (d + i) mod P
DMA(i) = page_dma[j] + offset
```

A 起点距页末边界还剩 4096 − 4032 = 64 B，余下 64 B 从下一页开头取。B 的偏移 4224 = 4096 + 128，整段都落在第 1 页。假设 B 的这页 DMA 页首为 `0xD0000000`。

| 所在端 | MR 内偏移 | 假设的页首 DMA 地址 | 本次访问 |
| - | - | - | - |
| A 第 0 页 | `0xFC0…0xFFF` | `0x90000000` | 从 `0x90000FC0` 读前 64 B |
| A 第 1 页 | `0x1000…0x103F` | `0xB2000000` | 从 `0xB2000000` 读后 64 B |
| B 第 1 页 | `0x1080…0x10FF` | `0xD0000000` | 从 `0xD0000080` 写 128 B |

A 的两个 DMA 区间不连续，B 仍然只看到一段有序的 128 B。A 无须知道 B 的 DMA 页首，B 也无须知道 A 从两页取数。这个逐字节公式只描述地址关系。硬件可以合并连续段、流水翻译和预取。若 V 不对齐，还需在计算页号和页内偏移时计入 V 在第一页内的偏移。

**同一起点改读 10 KiB。** A 从页内偏移 4032 开始，四页依次取 64、4096、4096、1984 B。B 从页内偏移 128 开始，三页依次放 3968、4096、2176 B。两端各自合计都是 10240 B。这里数的是触及的翻译页，连续的 DMA 地址可能合并访问，页数不能直接用来数总线事务。

I/O 虚拟地址（IOVA）在这里有两种用法。`ibv_reg_mr_iova` 指定的起点 V 属于 **MR 地址**，在上式中用来求出 d。IOMMU 文献说的 IOVA 则可能指上式输出的**设备 DMA 地址**。下文用这两个全称区分翻译的输入与输出。

至此，第 2 章开头的三类地址都有了出处。CPU 从 UAR 映射找到门铃，HCA 从各自的队列上下文找到 SQ 和 CQ，两端 HCA 再各自用本机的 MR 规则定位载荷。

## 3　H2RH 的热路径，从一段 C 代码到网卡拿到数据

现在让 A 的 CPU 提交块 17。沿用第 1.3 节的 128 B、单个源描述、普通门铃、非内联和成功完成报告。A 的 CPU 先写队列、发通知，A 的 HCA 再读队列、取载荷。第 3.3 节暂时改变 WQE 和载荷的传递方式，比较完再回到这条路径。

### 3.1　WR 怎样变成 WQE

假设 B 已允许 A 本轮使用槽 3，A 的 CPU 已填好源区。如果另一个 CPU 线程生产数据，应先用锁、原子发布与获取等应用同步把所有权交给提交线程。provider 在投递时使用的内存屏障无法修复两个应用线程之间的数据竞争。

这次调用需要第 2 章准备好的三个对象或参数。`qp` 是 A 上已进入 RTS 状态、连到 B 的 RC QP，`src_mr` 是 A 的源 MR，`src_mr->lkey` 为 `0x123456AB`。`peer_rkey` 是 B 交给 A 的目标 MR 的 rkey，A 无法从地址算出它。

应用先用散布/聚集元素（SGE）`s` 描述本地源区，再用发送工作请求（WR）`w` 指定操作、源描述列表和目标位置。`sg_list` 指向按顺序取数的 SGE 数组，本例只有一个元素。`IBV_SEND_SIGNALED` 要求这条请求成功时也生成完成记录。

```c
// 单条请求，使用默认 MR 基址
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

`ibv_post_send` 的第二个参数指向 WR 链表的首项。这里其余成员已零初始化，`w.next` 为空，只投一条。`bad` 初值为空，传入它的地址是为了让接口在投递失败时指出第一条失败的 WR。返回值 `rc` 反映投递结果，第 3.2 节说明成功返回后哪些对象可以复用。

调用经过设备 context 的用户态函数表，进入 rdma-core v56.0 的 mlx5 provider。CPU 现在要把软件描述写成 HCA 能解码的 WQE。普通 RC 路径取得必要的队列锁，检查 SQ 剩余空间、操作和 SGE 限制，保存软件关联，通常直接在 SQ 空位按设备字节序写入以下三段。A 的 provider 无法替 B 确认其 rkey 是否仍有效。

这条 SQ 以 64 B 的 WQE 基本块（WQEBB）分配空间。假设初始 SQ 为空，下一个可写基本块的索引为 0。控制段中的 DS 字段按 16 B 计量有效长度，本例三段各占 16 B，所以 DS = 3。

| WQE 相对字节偏移 | 段 | 128 B 例子中的内容 |
| - | - | - |
| 0～15 | 控制段 CTRL | A 的本地 QPN、WQE 索引 0、WRITE 操作码、完成控制、DS = 3 |
| 16～31 | 远端地址段 RADDR | `0x801080`、B 的 rkey、保留位 |
| 32～47 | 数据段 DATA | 长度 128、A 的 lkey `0x123456AB`、源地址 `0x400FC0` |
| 48～63 | 该基本块剩余空间 | 不属于这三个有效段，也不存放本次 128 B 载荷 |

48 B 有效描述占用第 0 块，provider 将下一个可写基本块的索引推进到 1。把长度改成 10 KiB，只要仍用一条非内联 SGE，就只需改变 DATA 中的长度，WQE 仍占一个基本块。

还有两个编号要留在 A 本地。`wr_id = 17` 是应用借用数据块号给请求起的标识，provider 把它存到软件关联表中，供第 4.3 节处理完成时查回。B 无法据此获知块号或槽号。CTRL 中的 QPN 标识 A 的本地队列，发往 B 的包头使用连接状态里的对端 QPN。

[verbs 入口](https://github.com/linux-rdma/rdma-core/blob/v56.0/libibverbs/verbs.h#L3382-L3386) · [段布局](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5dv.h#L1255-L1323) · [RC 操作分支](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L896) · [数据段、wrid 与索引推进](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1177)

### 3.2　已经写进 SQ，为什么还要发布

SQ 是会回绕的有界环。provider 作为生产者，要取得互不重叠且可复用的位置，写完内容，保证 HCA 能按要求看到描述符和先前准备好的数据，再通知 HCA 执行。这一步称为发布。HCA 作为消费者用完相应位置、软件确认可以回收之后，生产者才能在下一圈覆写。刚才索引从 0 变到 1，只说明 provider 已经为这条 WQE 分配并填好了空间。

**若两个 CPU 线程同时向一个 QP 发送呢？** 设甲刚填完远端地址，源地址还没写，乙已准备好下一条请求。若乙能直接把整段队列交给网卡，网卡就可能读到甲的半条指令。rdma-core v56.0 的普通 mlx5 共享 SQ 路径把这段工作串行化。甲[先拿 SQ 锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L833)，填好本批 WQE，调用下方的 `post_send_db`，[返回后才解锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1147-L1156)。乙得等甲交完这批工作才能进来。下文的共享门铃锁另有用途，它保护的是多个写入者可能共用的 MMIO 区域。

这条 CPU 路径用 SQ 锁把多个生产者的填入和通知串行化。第 6.3 节会让多个生产者并行填写，由消费者检查就绪标记。第 7.4 节则让生产者自己确认哪些工作已经连续填好。

锁内的发布函数是 [post_send_db](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L754-L801)。本例只有一条 WQE，走普通门铃分支。伪代码同时保留第 3.3 节要比较的 BlueFlame 分支。

```text
完成本批 WQE 与软件记账
udma_to_device_barrier()
把下一个 WQEBB 索引的低 16 位转成大端 32 位，写入发送 DBR
进入 MMIO 写合并区间，必要时获取共享门铃锁
若满足 BlueFlame 条件，向 UAR 推送对齐后的 WQE
否则从 WQE 控制段开头取 8 字节，写入 UAR
排出本 CPU 的 MMIO 写合并缓冲，再结束受保护区间
```

- **先记进度。** 发送 DBR 位于主存。本例下一个基本块索引为 1，因此写入的数值为 1。网卡可按实现用这项记录恢复或核对进度。记录的低 16 位会回绕，软件还维护其他计数。DBR 中没有 128 B 载荷。

- **再通知设备。** 普通门铃把控制段开头的 8 字节写到 UAR，让 HCA 得知有新工作。在本例中，控制段里有本地 QPN 和这条 WQE 的起点索引 0，DBR 记的是下一个空位 1。两处数值分别回答「从哪里开始」和「已经写到哪里」。一次门铃可以通知多条 WQE。这样网卡无须不断扫描所有主存队列，避免为空闲队列消耗访存和调度资源。

- **保证设备按所需顺序观察写入。** `udma_to_device_barrier()` 约束此前的内存写与后续进度发布的顺序，否则 HCA 可能收到新通知却读到上一轮的地址。CPU 还可能暂存并合并发往设备的 MMIO 写。多个 CPU 共用这样的门铃映射时，仅释放普通内存里的锁，前一个核的 MMIO 写仍可能滞留。因此 provider 按架构要求在退出受保护区间前排出这些写。尤其在 AArch64 上，不能仅凭 C 语句的先后推断设备观察顺序。

**返回应用时，`rc` 说明了什么？** 单条调用返回 0 表示投递成功。临时的 `w` 和 `s` 此时可复用，非内联 WQE 引用的源区却仍可能被 HCA 读取，必须保留。如果一次提交 WR 链表，返回非零时可能已有一部分成功，`bad` 指出第一条失败的 WR，它及后续项都未提交。已成功投递的部分仍须跟踪完成。

### 3.3　两种独立的优化，有四种组合

同样由 CPU 向 B 的槽 3 提交 128 B，网卡可能需要从主存读两类内容。**内联（inline）**改变载荷放在哪里，CPU 将字节复制进 WQE，HCA 无须另读源区。**BlueFlame** 改变 WQE 怎样送达，CPU 通过 MMIO 将对齐后的 WQE 推给 HCA，后者可省去从 SQ 取描述符的读。两项选择可以分别考虑。实际能否采用某一组合，取决于 QP 能力、长度、门铃映射和 provider 策略。

| 组合 | 网卡如何拿 WQE | 是否另读原始源区 | 移到提交者身上的工作 |
| - | - | - | - |
| 普通门铃、非 inline | 从队列取 | 是 | 填地址和 key |
| 普通门铃、inline | 从队列取，内含数据 | 否 | 复制数据到更长的 WQE |
| BlueFlame、非 inline | 经 MMIO 收到推送的描述符 | 是 | 把描述符推入设备 |
| BlueFlame、inline | 经 MMIO 同时得到描述符和数据 | 否 | 复制载荷并推送更长的描述符 |

由于提交过程中已经复制了载荷，采用 inline 时，[verbs 契约](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)允许提交返回后复用原始源区，不检查该源 SGE 的 lkey。单独启用 BlueFlame 时，WQE 仍通过地址引用源数据，原始源区必须继续保留。所有组合都要接受 B 的 rkey 检查。因此即使消息长度同为 128 B，两个测试也可能分别在测 CPU 拷贝和网卡取数。第 12.1 节会用一组跨过 inline 阈值的测量检验这个区别。

下面恢复第 1.3 节的普通门铃、非内联组合。此时两类读取都要发生。

### 3.4　HCA 取请求和取载荷是两次不同的寻址

**取指令。** A 的 HCA 收到普通门铃后，按本地 QPN 选中队列。本例从空队列起步，待消费的是 SQ 第 0 个基本块。HCA 用建队时保存的页信息定位这块内存。若尚未预取，典型实现会发出 PCIe 内存读请求（Memory Read），从主机收到带数据的读响应（Completion）。

**取载荷。** HCA 解码 CTRL、RADDR、DATA 后，才知道要用 `0x123456AB` 从 `0x400FC0` 开始读 128 B。按第 2.3 节的本地保护和翻译规则，前 64 B 从 DMA 地址 `0x90000FC0` 开始取，后 64 B 从 `0xB2000000` 开始取。两段按源顺序组成同一条 WRITE 的载荷。这里区分的是两种寻址，实际 PCIe 事务数还取决于预取和拆分等因素。

PCIe 读需要请求和响应往返，称为非投递式（non-posted）事务。一次读的响应可以拆成多个 Completion，多笔独立读也可以同时在途。B 的网卡向内存发出的普通 PCIe 内存写（Memory Write）则是投递式（posted）事务，载荷随写请求走，没有逐笔返回的同类事务层完成包。读和写对往返时间的敏感度因此不同，这也是后面比较显存读写开销时要考虑的因素。

接下来还会出现另外两种「完成」。**PCIe Completion** 回应总线读，**RC 确认（ACK）**由 B 的网卡沿网络发回 A，报告可靠传输进度，**完成队列元素（CQE）**由设备写入本机 CQ，供本地软件读取。

## 4　跨网以后，什么时候可以说完成

现在 A 的 HCA 已知道要传哪些字节，以及 B 授权的目标 MR 地址。接下来，两端各有一个问题。A 何时可以改写源区？B 何时可以读取槽 3？先按普通 WRITE 追踪报文和发送完成，再在第 4.4 节给 B 增加通知。

### 4.1　实际跨网的是什么

A 的 HCA 要让 B 知道目标位置和字节顺序，B 无须理解 A 的 SQ 布局。以 InfiniBand RC 为例，A 按路径 MTU 组织报文，把本地指令与连接状态中的信息分别写入两种传输头。

- **基础传输头（BTH）**随每个包发送。目的 QPN 来自 A 的 RC 连接状态，包序号（PSN）标识传输进度，操作码说明这是单包 WRITE（Only），或多包 WRITE 的首包（First）、中间包（Middle）、末包（Last）。
- **RDMA 扩展头（RETH）**出现在普通 WRITE 的 Only 包或 First 包中。远端地址和 rkey 取自 RADDR，整条 WRITE 的长度由要传输的总字节数决定，本例就是唯一 DATA 段里的长度。

B 的 HCA 依据目的 QPN 找到本地连接状态，检查包序和请求类型，用该 QP 关联的 PD 和收到的 rkey 解释目标 MR。RoCEv2（基于融合以太网的 RDMA 第 2 版）的外层封装、拥塞管理和路由不同，这里只借用同类 RC 操作语义。

仍取路径 MTU 为 4096 B。下表比较第 1.3 节的两次独立测试，假设均成功、无重传，且各用一个源 SGE、每条 WR 要求一次成功报告（signaled）。最后一列数的是 A 的应用从 CQ 轮询得到的工作完成结果（WC）。

| 长度 | A 读页数 / B 写页数 | WR / WQE | 按发送顺序的网络载荷 | RETH 所在包 | A 成功 WC 数 |
| - | - | - | - | - | - |
| 128 B | 2 / 1 | 1 / 1 | Only，128 B | Only | 1 |
| 10 KiB | 4 / 3 | 1 / 1 | First 4096 B、Middle 4096 B、Last 2048 B | First | 1 |

10 KiB = 10240 B，按 4096 B 划分，两个满包后还剩 2048 B。首包的 4096 B 来自 A 第 0 页末尾的 64 B 和第 1 页开头的 4032 B，写到 B 时又分成第 1 页的 3968 B 和第 2 页的 128 B。**翻译页的边界由各端地址决定，网络包的边界由分包规则决定，应用仍只提交了一条 WR。**

若首包 PSN 为 p，忽略计数回绕，三包的 PSN 依次为 p、p+1、p+2。B 为这条消息维护已接收的进度，后续包沿目标区间继续写入，无须重复发送 RETH。A 的 lkey、源虚拟地址、`wr_id` 和本机 DMA 地址都无须传给 B。无论 128 B 来自主存两页、显存一页还是内联数据，B 都按同一规则解释目标。

B 的 HCA 对非零 WRITE 检查 QP 能力、目标 key、PD、写权限和区间。可按包推进检查与放置。发生错误不要默认旧内容完整保留，WRITE 不提供整块事务回滚。零长度 RC WRITE 在所引规范中有特例，不能用它测试非零访问权限。见 [IBTA 卷一 §9.4.3、§9.7.4.1.5、C9-88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=257) 和 [Linux RXE 的包头表](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/sw/rxe/rxe_opcode.c)。RXE 是软件实现，可帮助阅读协议，不能用作 ConnectX 微码证据。

回到 128 B 单包请求。B 从 Only 包的 RETH 取出 `0x801080`、B 签发的 rkey 和长度 128。通过检查后，`0x801080 − 0x800000 = 0x1080` 选中第 1 页，页内偏移为 `0x80`。加到 B 的 DMA 页首 `0xD0000000` 上，得到目标地址 `0xD0000080`。至此 B 的网卡知道往哪里写，B 的应用还需要获知何时能读。

### 4.2　可靠交付有两条后续路径

B 的 HCA 接受请求后，一边要向 A 的 HCA 确认可靠传输进度，一边要把载荷写入 B 的主存。图中的两条分支表示两项责任，二者的完成先后不能从画图顺序推断。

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

A 的 HCA 需要获得覆盖这条请求的有效确认，才能报告成功。RC 可以合并确认，丢包、序号异常或超时可能导致重传，超过重试限制会报告错误。10 KiB 拆成三个包，确认由网卡处理，应用仍只等这一条 signaled WR 的成功完成。

**收到 ACK 能推断 B 已经读到数据吗？** [IBTA 卷一 C9-60](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=284) 与[第 324 页](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=324)允许响应端在实际写入内存之前安排 ACK。一旦确认，响应节点就承担可靠交付责任，之后该节点自身的故障仍可能影响数据。要断言写入已全局可见、正在运行的 GPU kernel 能读到新值、应用已处理完毕或数据已掉电持久化，还需各自的保证。[IBTA/SNIA 说明第 8～10 页](https://www.snia.org/sites/default/files/2025-05/SNIA-SDC21-Douglas-InfiniBand-RoCE%2520RDMA%2520Specification%2520Update.pdf#page=9)也区分了确认与内存放置。

### 4.3　CQE 如何变回程序里的完成

先沿返回 A 的分支走。A 的 HCA 用 CQ 上下文找到下一个可写位置，为本次要求报告的 WRITE 写入发送 CQE。应用调用 `ibv_poll_cq(cq, 1, &wc)`，其中 `cq` 是发送 QP 关联的完成队列，1 表示本次至多取一条结果，`wc` 是接收结果的 `struct ibv_wc` 对象。

| 调用结果 | 应用能据此判断什么 |
| - | - |
| 返回负值 | 轮询调用本身出错 |
| 返回 0 | 这次没有取到完成，不能据此复用源区 |
| 返回 1 | 取到一条 WC。先核对请求标识并检查 `wc.status`，仅当对应请求返回 `IBV_WC_SUCCESS` 才能按成功处理 |

一个 CQ 可以服务多个队列，先取到的 WC 可能属于别的请求。在本例中，应用给这一条 WR 指定了 `wr_id = 17`。即使这个值没有写进 WQE，mlx5 provider 也能在轮询时还原它。

1. provider 按 CQ 的消费位置找到候选 CQE。环会回绕，它用条目中的归属位（owner）与当前轮次判断读到的是新记录还是上一圈的旧内容。确认有效后，执行设备读屏障，再读取其余字段。
2. provider 用 CQE 中的队列标识和 WQE 计数查找第 3.1 节留下的软件记录，把 17 填回 `wc.wr_id`。本例中，应用据此把成功结果对应到块 17。
3. provider 推进 SQ 的可回收位置和 CQ 的消费索引，更新 CQ 的 DBR。前者允许以后复用相应的发送队列空间，后者让网卡知道哪些完成记录已经读走。

[mlx5 检查有效性和读屏障](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L538-L560) · [查回 wrid 并推进队尾](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) · [CQ 消费位置](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L1018-L1030)

**若要减少成功报告。** 创建 QP 时设 `sq_sig_all = 0`，由每条 WR 的标志决定是否报告成功。同一 SQ 上每 16 条有序 WRITE 组成一批，只让批尾要求成功报告。最后不足 16 条也要让末条报告。在成功路径上，后面这条的完成可用于回收它所覆盖的先前请求。此时必须控制队列深度，及时安排能触发回收的请求，并处理错误。没有要求成功报告的 WR 仍可能产生错误完成。若使用 CQ 事件通知，事件只提示去轮询，同样不能用事件数推算成功 WR 数。下面恢复每条请求都要求成功报告的设定。

### 4.4　最终要交还两份不同的所有权

假设 A 已经拿到块 17 的成功发送 WC，接下来还要往 B 的槽 3 写另一块数据。A 可以重写本地源区，但 B 可能连槽 3 都还没开始读。为防止覆盖，双方按槽位约定使用次数，每次使用称为一代。B 发给 A 的一次写入许可称为一个 credit。首次使用前由 B 授予，A 每使用一次就消耗这份许可，等 B 消费完并归还后，才能再写同一槽。

| 观察到的事实 | 可以做什么 | 还缺什么 |
| - | - | - |
| A 的普通非内联投递返回成功 | 复用临时 WR 和 SGE 描述对象 | 源数据仍须保留 |
| A 取得对应 signaled WRITE 的成功 WC | 复用本地源区和已完成的发送资源 | 不能据此判断 B 能否读取或是否读完 |
| B 获得与数据有序的通知，并已满足该消费者的可见性要求 | 读取本代目标槽 | B 还可能正在用这份数据 |
| B 读完并归还本代 credit，A 收到 | A 获准向槽 3 写下一代 | 若沿用原源区，仍须确认它已可复用且新数据已准备好 |

**B 怎样得到表中第三行的通知？** 普通 WRITE 不消耗 B 的接收 WR，也不会自动给 B 一条接收 CQE。保留普通 WRITE 时，双方需要另外安排与数据有序的通知。也可把操作改成带立即数的 WRITE（WRITE WITH IMMEDIATE）。载荷仍写往 RETH 指定的地址，成功时额外消耗一个 B 预先投到 RQ 的接收 WR，并在接收完成中报告 32 位立即数。缺少接收资源时可能遇到接收方未就绪（RNR）。补充 RQ 只提供接收通知的资源，能否覆盖槽 3 仍由 credit 决定。详见 [C10-86～88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=511)。

**让 B 的 CPU 消费块 17。** 假设主机 DMA 一致，数据写入和接收通知满足所需的排序，双方约定用立即数编码槽号和代次。

1. B 预投接收 WR，并授予 A 本轮使用槽 3 的 credit。A 取得许可且源数据就绪后，投递带立即数的 WRITE，在立即数中指明槽 3 和本轮代次。
2. B 的轮询线程从接收 CQ 取到成功 WC，核对槽号和预期代次后读取 `0x801080` 起的 128 B。若交给另一线程消费，还需在线程间同步。
3. B 确认消费者已经用完这 128 B，再把槽 3 的 credit 归还给 A。A 收到后才能复用这个目标槽。A 对本地源区的回收仍单独依据发送 WC。

第 9.2 节保留 B 的 CPU 核验槽号和代次这一步，再加入 GPU 消费前必须满足的可见性条件。

## 5　CPU 仍填 WQE、敲门铃，改让两端 GPU 生产和消费

现在让 A 的 GPU 生成块 17，让 B 的 GPU 读取槽 3。先假设 A 的 CPU 知道本次目的地，B 已授予槽 3 的首次写入许可。沿用第 3 章的提交方式，A 的 CPU 通过 provider 在主存 SQ 中写 WQE，经 UAR 敲门铃，最后轮询主存 CQ。跨网的仍是 128 B 普通、非内联、要求成功报告的 RC WRITE。

要让 GPU 参与计算，究竟要换掉第 2.1 节的哪套寻址关系？先试一次门铃、队列和载荷全都保持原样的办法。

### 5.1　两端 GPU 计算时，网卡从哪里读、往哪里写

在两台机器上各留一块可复用、已向本机 HCA 注册的主存，称为暂存区（staging buffer 或 bounce buffer）。A 先把结果从显存拷到暂存区（D2H），网卡执行第 4 章的 H2RH，B 再把收到的数据从暂存区拷到显存（H2D）。CPU 可以调度 GPU 的拷贝引擎做这两次本机拷贝，无须逐字节搬运。

**怎样排好计算和拷贝的先后？** 在 CUDA 中，这里由 CPU 启动、交给 GPU 并行执行的函数称为核函数（kernel）。CPU 可把核函数和拷贝等工作依次提交到一条流（stream），让它们按流内顺序执行。提交调用返回时，GPU 可能还没算完。把事件（event）记录在流中的某项工作之后，CPU 等到该事件完成，就知道这条流排在事件之前的工作已经完成。

- A 在同一条流中依次安排生产 kernel、D2H 和事件。CPU 等到事件完成才提交 WRITE，否则 HCA 可能读到暂存区里的旧数据。
- B 需要先拿到与本次主存写入有序的就绪通知，才能安排 H2D，再在同一条流中排入消费 kernel。第 4.4 节说明了怎样用带立即数的 WRITE 得到通知。本节只追踪普通 WRITE 的载荷，图里没有这一步，不能据此直接启动消费。

若要让拷贝与计算重叠，暂存区还须满足 CUDA 异步拷贝的要求，例如使用 CUDA 认可的页锁定主存。仅向 HCA 注册不能证明这一点。对连续多块数据，每端用两块暂存区轮换，在硬件支持、不同块之间允许并发的条件下，可以让第 `i+1` 块的 D2H、第 `i` 块的网络传输和第 `i−1` 块的 H2D 重叠。A 要等本地发送完成才可重写相应源暂存区，B 要等 H2D 读完相应目标暂存区才可把它重新交给网卡。各块需要分别记录进度，重叠的工作还可能争用同一条 PCIe 链路。

**哪次拷贝可以省？** 如果同一台机器上的 HCA 可以通过 PCIe 直接访问 GPU 显存，这种设备间访问称为对等访问（P2P）。NVIDIA 的 GPUDirect RDMA（GDR）提供这项能力。下图在两端各画出两条可选路径，一次传输在每一端各选一条。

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

从双端暂存（H2RH）出发，只删去 A 的 D2H，就得到 D2RH。A 的 HCA 直接读源显存，B 仍要做 H2D。若只删去 B 的 H2D，就得到 H2RD。A 仍做 D2H，B 的 HCA 直接写目标显存。两端各自满足条件，才能同时删去两次拷贝，得到直接 D2RD。

这次改变的是**载荷寻址**。在 A，要让网卡找到生产 kernel 写下的 128 B，还要把 CPU 等待的事件从 D2H 之后移到生产结束之后。在 B，要让网卡找到槽 3，还要解决原来由 H2D 和流内顺序承担的交接。先看怎样找到同一段显存，第 9 章再解决 B 何时能读。

### 5.2　CUDA 指针已经是一个地址，为什么还要注册

假设 A 已通过 CUDA 分配了源显存，生产 kernel 用一个 CUDA 虚拟地址（VA）写块 17。统一虚拟寻址（UVA）有助于识别指针所属的分配类型。即便 CPU 持有这个指针值，也未必能用普通 load 指令读出它指向的显存。HCA 要按第 2.2 节的规则检查 key、访问范围和权限，还需要这块 HCA 可用的 DMA 地址。这些信息要通过注册取得。

以经典 PCIe P2P 路径为例，GPU 向总线上的其他设备提供一段地址范围，称为 BAR1 窗口。NVIDIA 内核 GPU 驱动管理窗口地址与显存字节之间的映射。沿下图从 GPU 和 HCA 分别出发，两条路应落到同一组字节。第三条路供 CPU 可选地访问显存，第 5.5 节再用到它。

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

先追块 17 的第 65 个字节，它距起点 64 B。设 GPU 访问该块首字节用的 CUDA 地址为 `g₀`，对应的显存位置为 `v₀`。HCA 从 WQE 取出源 MR 地址和 lkey，经自身翻译得到 DMA 地址。平台把读请求路由到 GPU 的 BAR1 窗口，假设首字节对应窗口地址 `w₀`。若这 128 B 在两条路径上都落在各自的一段线性映射中，GPU 写 `g₀ + 64`，网卡的读请求到达 `w₀ + 64`，两者访问的都是 `v₀ + 64`。这里要求两条路径的终点一致，三个地址的数值可以不同。

**窗口能覆盖多少显存？** 用 `W` 表示 BAR1 的地址范围，`V_GPU` 表示显存字节位置的集合。时刻 `t`，只有子集 `W_t ⊆ W` 中的窗口地址已有效映射到所讨论的显存。沿总线访问的方向，可以把窗口映射和它覆盖的显存写成

```math
f_t: W_t \longrightarrow V_{\mathrm{GPU}},\qquad S_t=f_t(W_t)\subseteq V_{\mathrm{GPU}}.
```

上例只用到一小段，满足 `f_t(w₀ + δ) = v₀ + δ`，其中 `0 ≤ δ < 128`。在这段上可反查窗口地址。推广到整个窗口，只有 `S_t` 内的显存位置有原像，一个位置还可能有多个原像，不能假设存在全局反函数。

举一个小窗口的例子，假设 BAR1 为 256 MiB，显存为 24 GiB。一次只需把通信涉及的区域映射出来，无法把整块显存一一放进这个小窗口。换一批注册区间，`W_t` 和 `S_t` 可以变化，但不能在旧 DMA 仍在使用映射时随意改指向。实际 GPU 的窗口大小可以不同，部分空间还可能由驱动保留或由重叠注册共享。参见 [NVIDIA 对 BAR 大小与占用的说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#displaying-gpu-bar-space)。

BAR1 只提供访问窗口，无须先在 BAR1 存一份 128 B 再搬到显存。硬件也可能支持其他访问路径。对照第 2.2.5 节，`f_t` 只描述下表最后一格里事务到达 BAR1 后的那一步。

| 内存 | 第一步，HCA 的翻译 | 第二步，系统解释 DMA 地址 |
| - | - | - |
| 普通主存 | 本 QP 的 PD、key、MR 地址、长度与访问类型 → DMA 段 | 按平台 IOMMU、互连和内存系统规则定位主存 |
| 本节的离散显存 | 同样的保护检查 → 注册时针对该 HCA 准备的 peer DMA 段 | PCIe 路由到 GPU 窗口，窗口再定位显存 |

HCA 在本例中无须为每条 WRITE 遍历 CUDA 的进程页表。它依靠注册时准备的 peer DMA 段，也就是这块 HCA 能用来访问对等设备内存的 DMA 地址段。网卡驱动怎样得到这些段？

### 5.3　两条显存注册路线怎样得到地址和 key

注册主存时，Linux 可以从进程地址找到它管理的页。换成显存，要请 GPU 驱动识别分配、维持底层内存和映射的有效性。内核网卡驱动需要的结果仍与第 2.2.2 节相同，一份散布/聚集（scatter-gather，SG）表逐段给出**本机这块 HCA 可用的 DMA 起始地址和长度**。这是注册时使用的清单。第 3.1 节每次发送填的 SGE 只给出请求的 MR 地址、长度和 lkey，背后可以跨多个 DMA 段。

以下两条路线分别说明 RDMA 栈怎样找到 GPU 驱动并取得映射。A 注册源显存、B 注册目标显存时各自在本机完成这些工作。

**通过 nvidia-peermem 按地址注册。** 在支持 PeerDirect 的 RDMA 栈中，内核可以请管理对等设备内存的模块接手有关注册工作。NVIDIA 提供的这个模块叫 `nvidia-peermem`，它在这里充当 peer-memory 客户端。应用或库提供 GPU 分配的地址区间。识别出这段显存由 NVIDIA 驱动管理后，模块向 GPU 驱动取得对应的页，保持它们有效，再针对实际发起 DMA 的 HCA 取得映射，把 DMA 地址填进 SG 表，供内核网卡驱动配置翻译条目。看 [nv_mem_get_pages](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L397-L465) 和 [nv_dma_map](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L245-L302)。后者的重要信息是传入了实际的 PCI 设备，输出来自 DMA 映射结果。

**通过 DMA-BUF 按共享对象注册。** Linux 提供了跨驱动共享缓冲区的通用接口。应用先让 GPU 驱动把分配包装成一个共享对象，拿到指向它的文件描述符 `fd`。把 `fd` 交给 RDMA 栈就指明了「哪块内存」。作为导入方，RDMA 栈还要把对象与 HCA 关联（attach），指明「谁来访问」，再为这项关联取得映射（map），才知道「用哪些 DMA 地址」。这三步都引用原来的显存。参见 [Linux DMA-BUF 导出与导入](https://docs.kernel.org/driver-api/dma-buf.html#basic-operation-and-device-dma-access)。

以 A 的源显存为例。A 的 CPU 先调用 CUDA 导出接口，再调用 verbs 注册接口。下面列出两次调用的参数关系，假设设备支持，所有范围和对齐已经检查，这里只展示成功路径。

```c
int fd;
cuMemGetHandleForAddressRange(&fd, gpu_base, export_len,
    CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, flags);
struct ibv_mr *mr = ibv_reg_dmabuf_mr(pd, offset, length, V, fd, access);
```

| 参数 | 在本次注册中表示什么 |
| - | - |
| `gpu_base`、`export_len` | 要导出的 CUDA 地址起点和字节数 |
| `flags`、`&fd` | 导出时要求的映射选项，以及接收文件描述符的位置 |
| `pd`、`access` | 这块 HCA 上选用的保护域与 MR 访问权限 |
| `offset`、`length` | 在 `fd` 代表的对象中，从哪个字节开始注册、多长 |
| `V` | 第 2.3 节的 MR 起点，HCA 用这个地址表示导出对象中偏移为 `offset` 的那个字节 |

**把块 17 放进这个 MR。** 设 `V = 0x50000000`，`offset = 0x2000`，块 17 的 MR 地址 `x = 0x50000180`。本例取 4 KiB 主机页，假定导出区间满足平台的对齐与粒度要求，`offset` 与 `V` 的页内偏移相同，且 `offset + length ≤ export_len`。块 17 在 MR 内的起点偏移是 `x − V = 0x180`，128 B 占用区间 `[0x180, 0x200)`，所以 `length` 至少为 `0x200`。换到导出对象内，首字节的偏移为

```text
offset + (x − V) = 0x2000 + 0x180 = 0x2180
```

于是第 5.2 节的 `g₀ = gpu_base + 0x2180`（按字节计），而 A 在 SGE 中填 `s.addr = 0x50000180` 和 `s.lkey = mr->lkey`。第 65 个字节在导出对象中的偏移为 `0x21C0`。这次把 `V` 选得独立于 CUDA 指针，两种地址仍能指向同一批字节。

[CUDA 13.0.3 导出接口](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__MEM.html)中，`CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE` 在支持的平台要求经 PCIe BAR1 映射，否则报错。`flags` 为 0 时不要从 DMA-BUF 这个名字断言硬件路径。核对 [GPU Operator 对两种驱动路线的条件](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/25.3.1/gpu-operator-rdma.html)，尤其是开放内核模块与软件版本。不能仅凭没有加载 nvidia-peermem 就判定 GDR 失败。

**Linux v6.14 的 mlx5 驱动何时建立 DMA-BUF 翻译？** 在普通 MTT 分支中， [reg_user_mr_dmabuf](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1566-L1624)取得对象并准备 MR。[mlx5_ib_init_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L912-L928) 在初始化阶段就调用 [pagefault_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L820-L850)。[ib_umem_dmabuf_map_pages](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem_dmabuf.c#L15-L78) 取得映射并裁剪起止范围，随后 mlx5 驱动更新网卡翻译条目。从函数名含 pagefault 推出每次 WRITE 都要走一次内核缺页处理，会误判整条路径。

**注册成本如何摊销。** 长寿命显存池常把注册、交换 key 放到初始化阶段，应用可用池内偏移指定数据，构造硬件请求时仍须还原相应的地址和 key。缓存注册结果时要识别分配的生命周期，不能只按 VA 判断，同一 VA 可能被新分配复用。释放时先停止新访问，与对端协调并排空相关在途操作，再按 API 解除注册、导出和分配关系。驱动失效回调、页表撤销与应用所有权都要有对应处理。普通设备分配、可迁移托管内存和各种内存池的导出能力也不能互相推断。

**回到第 3.1 节的 WR。** 无论走哪条注册路线，A 都要给出源显存对应的 MR 地址和 lkey。B 要让目标 MR 和 QP 允许远端写，向 A 提供目标 MR 地址、rkey、可写范围及槽位布局。若 B 的目标 MR 起点为 `V_B`，约定槽 3 的字节偏移为 `d₃`，A 就填 `w.wr.rdma.remote_addr = V_B + d₃` 和 B 给出的 rkey。A 无须知道 B 的 BAR1 地址，WQE 也不携带 DMA-BUF 的 `fd`。

这里坚持非内联还有一个原因。若 CPU 要按第 3.3 节把显存载荷复制进 WQE，它得先能读到这 128 B。把普通 CUDA 指针交给 CPU 的 `memcpy` 未必可行。由 GPU 自己填写内联段又会改变提交分工。

### 5.4　CPU 提交一次显存直达的 D2RD

两端都已注册显存，A 知道目的槽。A 的 CPU 在生产 kernel 后向同一 CUDA 流记录事件，等 `cudaEventSynchronize` 成功返回。假设这条流覆盖全部生产工作，所用分配与映射满足 GDR 的同步要求，此时 HCA 可以读源区，CPU 便调用 `ibv_post_send`。第 3.2 节 provider 的屏障负责把队列内容发布给网卡，无法代替这次对生产者的等待。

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

图中的 CPU A 泳道也包括主存队列。A 的 HCA 仍从主存取 WQE，仍把发送 CQE 写回主存。CPU 查回 `wr_id = 17` 的成功 WC 后，才可允许下一次生产覆盖这一非内联源区。和第 4.2 节的 H2RH 比，网卡访问载荷的两个方向发生了变化。

- **只换 A，得到 D2RH。** A 的 HCA 按源 MR 发出 PCIe 对等读（Memory Read），GPU 侧用带数据的完成报文（Completion with Data）把字节送回 HCA。这是本机一次读请求的响应，早于相应字节跨网，不能拿它当发送 CQE。B 仍写主存。若变慢，先查 A 的拓扑和同时在途的读请求数。
- **只换 B，得到 H2RD。** A 仍读主存。B 的 HCA 把数据随 PCIe 写请求发往 GPU 窗口。这种 posted 写没有像上面读操作那样的逐请求完成报文。B 的应用仍缺少本代数据就绪的通知。只计到 A 的发送 CQE，不能保证计入 B 取得通知、保证可见性和启动消费 kernel 的全部成本。
- **两端都换，得到图中的 D2RD。** 两端的 P2P 访问各在本机完成，中间仍由两块 HCA 执行可靠传输。A 的 GPU 无须执行一条跨机器访问 B 显存的 load 或 store 指令。

第 9 章会为 B 补上通知和消费协议。现在先检查图中的两处 P2P 访问在实际机器上能否成立。

### 5.5　怎样确认直达路径，GDRCopy 又让谁访问谁

先查每端 GPU 与 HCA 分别接在哪个 PCIe 交换机或根端口上。同一交换机下的设备有机会就近交换事务。若交换机的访问控制服务（ACS）等策略把事务重定向到上游，或事务需要经过根端口、跨 CPU 插槽，可能降低读带宽，甚至无法进行 P2P。**事务途经 CPU 的根复合体，仍可能直达 GPU。** 判断是否发生暂存，要看业务字节是否另在主存落地并发生拷贝。

第 2.2.2 节用 IOMMU 翻译说明主存 DMA 地址，不能把那组平台设定直接搬到显存 P2P 上。[NVIDIA 传统 GDR 文档 §3.4～3.7](https://docs.nvidia.com/cuda/gpudirect-rdma/)要求相关设备对地址有一致视图，描述了 IOMMU 关闭或 1:1 直通的约束。[Linux PCI P2PDMA](https://docs.kernel.org/driver-api/pci/p2pdma.html)说明了桥和 ACS 的影响。对实际机器，先读拓扑、驱动能力与注册日志，再做单向测试。不要把某版硬件约束推广成共享服务器上关闭 IOMMU 或 ACS 的通用建议。

还要检查库实际注册的是哪块内存。例如 A 的 GPU 产生了结果，但 A 的发送 SGE 引用的是 D2H 后的主存 MR，该次请求仍从主存取数。可像第 5.4 节那样分端替换，分别验证 HCA 直读和直写显存时的数据正确性。带宽变化本身不能证明走了哪一条路径。

第 5.2 节图中还画了 CPU 的可选访问路径。[GDRCopy](https://github.com/NVIDIA/gdrcopy) 可让 **CPU 直接读写映射的 GPU 内存**。例如固定一小段显存，用 `gdr_map` 得到 CPU 可访问的映射，按映射信息调整偏移，再用 `gdr_copy_to_mapping` 向显存写，或用 `gdr_copy_from_mapping` 从显存读。CPU 读映射的代价常比顺序写更高，还应摊销建立映射的开销。

第 7.6 节有这样一个例子。GPU 在显存中写一个数，告诉 CPU 发送队列已准备到哪个位置。CPU 可经 GDRCopy 读取这个索引，而整块 128 B 业务载荷仍由 HCA 直接读取。GDRCopy 只提供上述 CPU 访问手段，MR、QP、门铃和远端同步仍要另行安排。

### 5.6　载荷已经绕过主存，为什么 CPU 还在等？

回看第 5.4 节的第一步。A 的 GPU 已经算完，CPU 还要观察事件、填主存 SQ、更新 DBR、写 UAR，网卡才开始处理请求。回到开头第一问，在两端设备、拓扑、注册和权限支持时，**网卡可以直接读写显存**。这并不要求 GPU 亲自触发网卡。

接下来的对照都保留两端显存直达和跨网 RC WRITE。先问一个关于时间的问题。假如在生产 kernel 开始前就知道目的地，能否把构造 WQE 的工作提前，只在数据就绪时触发网卡？若目标要到计算结束时才揭晓，答案又会怎样变化？

## 6　GPU 算完以后，谁把发送决定变成网卡指令

第 5 章已经让网卡直接读取 A 的显存。现在站到 A 的程序员这边。既然 GPU 最先知道结果什么时候算好，为什么还要等 CPU 发现这件事？

得先看 CPU 在等待期间能准备好多少内容。设 B 已经给了 A 一组可写的槽，A 的计算结果可能分发给不同的接收者。这次块 17 发往 B 的槽 3。我们用两种程序得到同一个结果。

- **固定分配。** 启动计算前就有一张表，索引为 17 的那一行写着 B 和槽 3。CPU 唯一缺的是触发时间。第 6.2 节先试着让 GPU 只管触发。
- **动态分配。** GPU 算完后才选出接收者和槽位。既然当时才知道要写哪里，就要有人在运行时填进地址。第 6.3 节开始改用 GPU 通信库 **NVSHMEM**，先让 GPU 把决定交给 CPU，第 7 章再让 GPU 自己填网卡指令。

这两种程序都要先回答一个更小的问题。许多 GPU 线程共同生产块 17，谁能代表大家说「这 128 B 齐了」？

### 6.1　一份结果由哪些 GPU 线程生产，谁负责发出它

沿用开头的 32 个单精度数。假设 A 要处理 64 份输入，每份由 128 个线程合作完成。以下用 CUDA，也就是编写和运行 NVIDIA GPU 程序的编程平台，描述这次计算。

在 GPU 上执行的函数称为 kernel（核函数）。在一维启动 `route<<<64, 128>>>(...)` 中，第一个数指定线程块数，第二个数指定每块线程数。总共 8192 个线程，层级关系如下。

| 层级 | 这次启动包含什么 | 在例子中承担的工作 |
| --- | --- | --- |
| grid（网格） | 64 个线程块 | 这一批输入共用一次启动 |
| block，又称 CTA（cooperative thread array） | 每个 CTA 有 128 个线程 | 一个 CTA 协作处理一份输入，产生一个 128 B 数据块 |
| warp（线程束） | 每个 CTA 分成 4 个 warp，每个有 32 个线程 | 硬件按 warp 调度指令，线程 0～31 属于第一个 warp |
| thread（线程）与 lane（束内位置） | 一个 warp 内的 lane 编号为 0～31 | 块内线程 0、32、64、96 都是各自的 lane 0，只有一个是块内线程 0 |

**SM（流式多处理器）是运行这些线程的硬件。** 一个 CTA 驻留在一个 SM 上，一个 SM 可以同时容纳多个 CTA。程序不能从块号推断哪一个先完成。

这次启动中，`blockIdx.x` 是线程块编号（0～63），`threadIdx.x` 是块内线程编号（0～127）。我们让编号 17 的 CTA 负责 `src[17]`。这个 CTA 内有一个线程 0，其他 63 个 CTA 也各有一个线程 0。

假设四个 warp 各算出 32 个部分和，放在块内共享内存中。执行一次 `__syncthreads()`，让全块线程在这里汇合，确保部分和都已写好。随后第一个 warp 内编号为 `i` 的线程把四份第 `i` 项相加，写到本 CTA 独占、已注册的全局显存 `src[块号][i]`。这样 32 个线程分别写一个数，正好填满 128 B。

还差一步。线程 0 写完自己的第一个数时，其他 31 个数未必已经就位。128 个线程再执行一次块内屏障，之后才让 `threadIdx.x == 0` 的线程代表这个 CTA 发起一次单线程通信调用。若写成「每个 warp 的 lane 0 都发同一份」，同一块结果就会发四次。这里选代表的做法用于后面的动态分配程序。固定分配程序还可以等整个计算核函数结束后再触发。

这里的「数据块」是应用处理的字节，「线程块」是协作计算的线程集合。二者一一对应只是一种任务划分。参见 [CUDA 线程层级](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#thread-hierarchy)、[warp 与 SM](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#simt-architecture) 和 [PTX 中的 CTA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#programming-model)。

块内屏障只解决这个 CTA 内的协作。它既不等待另一个 CTA，也没有替通信库通知网卡。下面分别看两种程序怎样接上这一步。

### 6.2　目标事先已知，CPU 预制 WQE，GPU 触发网卡

A 的 CPU 查固定分配表中索引为 17 的一行，得知源为 `src[17]`，长度 128 B，目的地是 B 的槽 3。它已取得本地 lkey 和 B 发来的 rkey。即使数组里的新结果还没算出来，CPU 也能先写好引用这个数组的 WQE。此刻必须让网卡等着。若立刻敲铃，网卡就可能把上一轮的结果取走。

这要求接口允许把第 3.2 节的「填写」和「发布」分开。CPU 先准备描述符和触发动作，等计算依赖满足，再由触发机制发布 SQ 进度并通知网卡。在使用 DBR 和 UAR 的实现上，还要按要求安排这两项写入。第 3.2 节的普通 `ibv_post_send` 在成功返回前就已经执行了发布，不能事后再让它等 GPU。

一种安排是把计算和触发动作放在同一条 CUDA 流（stream）上。流规定了其中工作的执行顺序。先执行生产结果的 kernel，再由受支持的设备触发机制通知网卡，确保先前的写入按要求对网卡可见。CPU 事先排好这两件事，无须在两者之间醒来。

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

例如把一张大网格切成两半，每一轮计算都要把相同边界上的值交给相邻节点。这样的边界交换（halo exchange）反复使用相同的地址和长度，适合预制。若两个独立 CUDA 流共用一条按序交付的 SQ，后面那块数据即使先算好，也可能被前面尚未就绪的请求挡住。可以分开队列或改变预制顺序，代价是要管理更多队列或额外的依赖。

**从这一步理解 GPUDirect Async。** 第 5 章的 GPUDirect RDMA（GDR）解决网卡能否访问显存。NVIDIA 还把让 GPU 参与触发或准备网卡工作的机制称为 GPUDirect Async（GDA）。上图中 CPU 预制内容、GPU 触发。按触发动作由流、预先定义的任务图（graph）或核函数执行，资料中分别会看到 ST、GT、KT。等到核函数自己生成请求时，再用到第 7 章的 KI。参见[GTC 2024 S61368 第 19～22 页](https://static.rainfocus.com/nvidia/gtcs24/sess/1693876934119001DqDe/FinalPresPDF/S61368_1710778532525001A5Z4.pdf#page=19)。

早期 [libgdsync](https://github.com/gpudirect/libgdsync) 展示了 CUDA stream memory operations 与网络工作的衔接。这里采用其设计思路，实际系统须核对当前支持的 API。把 `ibv_post_send` 放进普通 CPU 回调仍然由 CPU 执行 provider，不能据此认定为 GPU 写门铃。

如果生产结束时才知道该写 B 的槽 3 还是槽 4，触发已有的槽 3 请求不会自动把它改成写槽 4。若为每个候选地址都准备了模板，可以让它们分别独立触发，或先选定再排入待发布的 SQ。同一条 SQ 只用一个末端标示可取范围时，不能直接跳过排在前面的未选模板。若真实地址或长度无法预制，就需要在运行时填入这些字段。

### 6.3　用 NVSHMEM 发出一条动态请求，先由 CPU 代理提交

现在改用动态分配。计算结束后，A 的线程 0 得到了目标 B 和槽号 3。若它能直接说出「将 `src[17]` 的 128 B 写到 B 的槽 3」，就不必亲自管理网卡的 QP 和密钥。

**NVSHMEM 是提供这种接口的通信库。** 它把参加通信的执行实体称为 PE（processing element）。本例每台机器一个进程，每个进程使用一块 GPU，分别记作 PE A 和 PE B。库让各 PE 以相同方式分配一组彼此对应的对象，称为对称对象。例如 A 和 B 各有一份 `recv` 数组，都有槽 3。A 可以用「自己这份数组中槽 3 的地址，加上目标 B 的编号」指代 B 的槽 3。

在第 6.1 节的块内同步之后，代表线程执行下面这一行。这里 `recv[3]` 和 `src[17]` 各表示一个含 32 个 float 的数组，`pe_B` 是 B 的 PE 编号。

```cpp
nvshmem_putmem_nbi(&recv[3][0], &src[17][0], 128, pe_B);
```

按参数顺序读就是「目标对象中的位置、本地源地址、字节数、目标 PE」。`put` 表示发起方主动把数据写到对端。后缀 `nbi` 表示非阻塞发起（nonblocking implicit）。调用者可以在返回后做不依赖这次传输的计算。若要重写源区，本例由发起者调用 `nvshmem_quiet()` 等待它此前发起的相应操作完成，再让其他复用源区的线程知道结果。B 怎样得知可以读，是第 9 章的问题。参见 [NVSHMEM 编程模型](https://docs.nvidia.com/nvshmem/api/latest/using.html)与[数据传输接口](https://docs.nvidia.com/nvshmem/api/latest/gen/api/rma.html)。

**这行代码里没有网卡指令。谁生成它？** NVSHMEM 把执行跨节点操作的具体实现称为传输后端（transport）。从这里到第 7 章，我们固定 NVSHMEM v3.4.5-0，用同一行调用比较两种后端。

| 所选后端 | A 的 GPU 写出什么 | A 的 CPU 在每次请求上做什么 |
| --- | --- | --- |
| 本节的 IBRC | 一条供 CPU 读取的软件请求 | 代理线程解码，调用 verbs 提交，处理完成 |
| 第 7 章的 IBGDA | 网卡可直接执行的 WQE | 直接模式无须逐条参与，辅助模式中负责代敲门铃 |

先选第一行。IBRC 使用 InfiniBand 的可靠连接。CPU 代理是运行在 A 上、持续处理 GPU 所交请求的线程。图中让它从收到请求一直工作到向 GPU 回复完成进度。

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
X->>Y: 跨网 WRITE，目标为 B 的槽 3
    Y-->>X: ACK
    X-->>P: 主存 CQE
    P-->>G: 按 quiet 等要求返回完成进度
```

**先跟着块 17 走过两条队列。** 第一条是 GPU 写、CPU 读的软件请求环。GPU 交出本地地址、远端偏移、长度、目标 PE 和操作类型，128 B 载荷留在显存里。第二条是 CPU 通过 provider 写、HCA 读的硬件 SQ。CPU 代理把软件请求还原出来，按注册范围决定是否切片，构造 WR，随后走第 3 章的提交路径。CPU 还要处理完成。GPU 调用 `quiet` 等待相应操作完成时，代理需要知道等待目标并返回确认。**软件请求环上腾出了空间，只能说明代理不再需要原来的请求记录，不能据此改写源数据。**

现在让两个 CTA 各派一个线程发起通信。甲把块 17 送到 B 的槽 3，乙把块 18 送到 B 的槽 4。两个目的槽都已获准写入。乙先写完请求，CPU 就能先发乙吗？

看 IBRC 的同一条软件请求环。这里的「环」是一段写到末尾后可以从头复用的存储区。库在 A 的主存中准备请求环，通过 [cudaHostGetDevicePointer 取得映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L85-L110)。GPU 通过设备指针写，CPU 通过主机指针读，两者看到的是同一段存储。

本例每条请求占 32 B，分成四个 8 B 单元。假设环有足够空间，共享计数器初值为 0。每人用一次不可分割的加法把它加 32，取回加之前的数作为起点。甲得到 0，乙得到 32。甲的四个单元分别从偏移 0、8、16、24 开始，最后一个存放目标 PE。这里的 32 B 是控制信息，网卡稍后才会去读 128 B 载荷。

CPU 怎样区分「这次已写好」和「这里还有上一圈的内容」？GPU 在每个单元里连同字段一起写入一位标记，同一物理位置每绕一圈就翻转标记。这里以一个 8 B 单元为交接单位，标记和内容按协议一起写出、一起读取。若分开写，CPU 就可能把新标记配上旧字段。CPU 知道自己正读第几圈，只有标记符合这一圈的预期才接受该单元。生产者也必须先检查容量，不能绕过尚未消费的请求再写一圈。

| CPU 观察到的状态 | 代理能做什么 |
| --- | --- |
| 乙的四个单元齐了，甲的首单元还没到 | 当前读位置仍指向甲。代理检查这个位置的标记，不能拿乙的请求代替甲 |
| 甲的首单元到了，偏移 24 的最后一个单元仍是旧标记 | 已能识别操作类型，还不能拿旧单元里的目标 PE 发请求 |
| 甲的四个单元都经检查，代理已按协议处理甲 | 推进该通道的读位置，接着处理乙 |

所以即使只有一个 CPU 线程往硬件 SQ 写，**多个 GPU 生产者仍会在上游的软件环相遇**。这里由 CPU 按位置核验每个单元。第 7.4 节去掉这个中间环后，同样要防止读取半成品，检查工作会移到提交硬件 SQ 的一侧。参见[代理检查首单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L898-L945)和[等待其余单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L392-L423)。

只发一条时，GPU 写完请求就能继续计算，CPU 可以利用主机缓存和已有的 provider 批量提交。许多 CTA 同时发小请求时，即便每条请求都已写齐，代理每秒能解码、查表、提交和处理完成的数量仍然有限。到达率逼近服务率时，排队和尾延迟会放大。代理是否被调度、与 NIC 的 NUMA 距离和请求环的位置都会影响结果。

源码沿 [GPU 软件请求](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/proxy_device.cuh#L156-L239) → [CPU 解析](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L381-L435) → [IBRC 构造 WR](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1172-L1243) → [处理 CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1072-L1108) → [代理确认 quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L746-L794) 阅读。注意代理控制消息经过主机，载荷仍然可以走 GDR。

现在回到 `nvshmem_putmem_nbi`。IBRC 让 GPU 很早就能从调用返回，网卡却要等 CPU 把软件请求翻译成 WQE 才能开始。能否保留这行代码，把翻译工作移到 GPU 上？

## 7　NVSHMEM 怎样让 GPU 直接填写网卡队列

第 6.3 节用 NVSHMEM 的 IBRC 后端发出了块 17。现在保持同一行调用、同一份源数据、同一个远端槽，改用 NVSHMEM 的 **IBGDA 后端**。它让 GPU 在运行时确定目标后，自己查地址和 key，构造硬件 WQE。这类由核函数准备并发起工作的方式称为 GPUDirect Async Kernel-Initiated（GDA-KI 或 GDAKI）。第 6.2 节的 Kernel-Triggered 只让核函数触发 CPU 已准备好的请求。

GPU 能写 WQE 之后，还要决定由谁敲门铃。下文把**负责把可执行进度通知网卡的一方**称为门铃处理者（handler）。

- 第 7.1～7.5 节选择 GPU 直接敲门铃。先追踪一条请求，再让两条请求共享一条 SQ。
- 第 7.6 节保留 GPU 填好的 WQE，改让 CPU 代敲门铃。届时再比较这个 CPU 线程与 IBRC 代理分别读了什么。

### 7.1　CPU 必须先为 GPU 准备哪些资源

仍用 NVSHMEM v3.4.5-0 和跨节点 RC 连接。选取 GPU 可直接写网卡 UAR 的配置，并把 SQ、CQ 放在显存中。相比第 6.3 节，写 WQE 的人和存 WQE 的地方都变了，后面测得的差值会同时包含这两项影响。

第 6.3 节的代表线程只持有数组地址和 PE 编号。为了把它们变成网卡操作，CPU 需要在初始化时完成下面的准备。

1. 给各 PE 创建第 6.3 节中存放对称对象的内存区，称为对称堆。建立通信连接，注册所需内存，交换各端的堆基址、key 和端点信息。这些准备使 GPU 稍后能根据 `pe_B` 查到 B 的资源。

2. 把 GPU 要访问的队列、计数器、查表信息组织成设备侧可读的数据结构。HCA 要能读 SQ 和 DBR、写 CQ。GPU 要能写 SQ、读 CQ。两者需要针对同一批内存各自建立合法映射。

3. 若由 GPU 直接触发，单独把网卡 UAR 的适当区域映射成 GPU 可访问的设备地址。**HCA 能访问显存**和**GPU 能写 HCA 的寄存器**是两个方向的能力。前者可用、后者不可用，正是辅助门铃模式存在的原因。

4. 热路径调用开始时，GPU 拿到可直接使用的设备指针、队列编号、容量、地址与 key 的查表信息和进度状态。它不需要在每次提交时重新通过 CPU 申请 MR 或创建连接。

参阅 [UAR 分配及映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1838-L1905)、[控制缓冲及 QP 状态](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1756-L1819) 与 [NVIDIA 的 IBRC/IBGDA 对照图](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。

### 7.2　从对称指针和 PE 到硬件描述符

回看应用调用 `nvshmem_putmem_nbi(&recv[3][0], &src[17][0], 128, pe_B)`。网卡需要 B 的目标地址。GPU 手里的第一个指针却在 A 的地址空间里。第 6.3 节由 CPU 代理处理这个差别，现在由 A 的 GPU 来算。

如果只有一个固定接收数组，A 保存各端数组的起点也能找到槽 3。现在考虑许多接收数组。若每个 PE 的对称堆按相同相对布局放入这些数组，A 就能用本地对象算出偏移，再配合 B 的堆基址找到远端对应位置。地址换算之外，仍须查对应注册范围和密钥。

仿照第 1.3 节的布局，接收数组从对称堆内的 `0xF00` 开始，所以槽 3 距堆起点 `0xF00 + 3 × 128 = 0x1080`。这里复用第 2.3 节的偏移数值，基址、内存对象和 key 都已更换。这个偏移包含数组起点在堆中的位置，不能只用槽号乘以 128 来推算。

设每个 PE 按约定在对称堆的相同相对位置分配接收槽。A 的堆基址为 `0x40000000`，B 的为 `0x90000000`。A 传给 put 的对称目的指针为 `0x40001080`，目标 PE 是 B。简化到单一连续堆、相同偏移布局，可写成

```text
offset    = 0x40001080 − 0x40000000 = 0x1080
remote_va = 0x90000000 + 0x1080     = 0x90001080
```

A 给出的是自己地址空间里代表该对称对象的指针。运行时知道目标是谁，因而能找到 B 的堆基址、该段对应的 rkey，并按所选网卡查源 lkey。这个算式不要求两边指针数值相同。若跨注册范围，库可能先把一次 put 拆成多个 WQE。第 3 章中「一个 WR 产生一条 WQE」的例子仍成立，只是一个高层调用未必只有一条底层请求。

还记得第 5.3 节里 CUDA 地址和 MR 地址可以不同吗？这里特意让两端各自按 CUDA 地址等值注册，故 B 的 `remote_va` 可直接作为远端 MR 地址，A 的源地址也可直接使用。若两种地址不同，就要在各自的注册段里计算 `MR 起点 + (CUDA 地址 − 该段 CUDA 起点)`，再配上该段的 key。

再把地址放回第 3.1 节的三段。假设源和目标各自落在一个注册范围内，采用普通 RC、非内联、单个源描述。GPU 先选一条通向 B 的 QP，在其 SQ 上取得一个可用位置，再把以下 48 B 有效描述写进去。

| WQE 的部分 | 本次写入的字段从哪里来 |
| --- | --- |
| CTRL 控制段 | 所选本地 QP 的 QPN、此次预留的 SQ 起点和 WRITE 命令 |
| RADDR 远端地址段 | 上面算出的 `0x90001080` 和 B 在这一段对应的 rkey |
| DATA 源数据段 | 长度 128、A 的 `src[17]` 对应的源地址，以及该网卡可用的 lkey |

**源码核对。** 同节点若有直接 peer 映射，某些 NVSHMEM 调用会选 GPU 直接复制。跨节点才沿本文选定的网络路径分派。先看[本地 peer 判断](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/common/nvshmemi_common_device.cuh#L493-L516) 和 [远端 NBI 分派](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/transfer_device.cuh#L175-L185)。 [QP 选择](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1853-L1861)会检查是否启用了 RC 以及目标身份。RC 的连接已记录目标，非内联单 SGE 的 [GPU 填 WQE 分支](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705)和用户态 provider 同样填 CTRL、RADDR、DATA 三段。换用动态连接时，发起端队列（DCI）可以面向不同目标端点（DCT），描述符还要提供目标信息，例如地址向量。以下继续用 RC。

### 7.3　GPU 如何把刚写好的 WQE 交给网卡

先假设只有一个代表线程发一次请求，队列有空间，也没有其他待发工作。第 7.2 节只放大了图中的填表步骤。现在从 GPU 得到结果开始，把前后动作接起来。图中发起的是 NBI 调用，末尾的完成检查发生在需要回收资源或等待完成时。

```mermaid
sequenceDiagram
    participant S as A 的 GPU 线程
    participant Q as A 显存中的队列与源区
    participant X as A HCA
    participant Y as B HCA
    participant B as B 显存
    S->>Q: 32 个线程分别写源数据，共 128 B
    S->>S: 全块同步，代表线程调用库并查地址与 key
    S->>Q: 预留一个位置并填写 WRITE 指令
    S->>Q: 按后端要求让源数据和 WQE 先于通知可见
    S->>Q: 登记连续就绪的末端，确定可提交位置，再更新 DBR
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

与第 5.4 节的 CPU 提交对照，两端网卡仍在搬同一份显存数据。变化发生在取指令这一步。固定普通门铃时，网卡原来从主存读取 WQE，现在从显存读取 WQE。若把对照组换成 CPU 通过 BlueFlame 直接推送 WQE，才可能相对它多出一次取描述符的依赖。

与第 6.3 节的 IBRC 对照，应用仍然调用同一个 NVSHMEM 函数，A 的 GPU 现在能从决定目的地一直做到通知网卡。CPU 仍在初始化时建立资源。B 侧 GPU 何时能读数据，还要等第 9 章的消费协议。

上图里的「可提交位置」在只有一条请求时很容易判断，填好自己的指令就够了。换成两个线程各填一条，这个判断为什么会失效？

### 7.4　两个 CTA 共享一条 SQ，为什么原子取号还不够

沿用第 6.3 节的两份结果。这次甲、乙的代表线程直接往硬件 SQ 填 WQE。它们都发往 B，假设只有一块网卡，A 到 B 只配一条 RC QP。于是两个线程即使写不同的远端地址，也要使用同一条本地 SQ。配置多条 QP 时，库可以按 CTA、SM 或 warp 编号选择队列，多个生产者仍可能选中同一条。可核对[这个版本的 RC 选择函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1815-L1851)。

| 谁调用单线程 put | A 要发的业务数据 | B 已授权的目的地 | A 本地 SQ 的逻辑位置 |
| --- | --- | --- | --- |
| CTA 甲的线程 0 | 块 17，128 B | 槽 3 | 100 |
| CTA 乙的线程 0 | 块 18，128 B | 槽 4 | 101 |

甲、乙各自先做第 6.1 节的块内同步。这样甲的代表线程知道自己的 128 B 已经准备好，仍然不知道乙填 WQE 的进度。这里先假设每条 WRITE 只占一个 64 B 基本块（WQEBB），无切片、无额外指令。**100 和 101 按发送队列的基本块计数**，与数据块编号、接收槽编号各自独立。

#### 7.4.1　先拿到位置，再确认可以写

假设 SQ 有 128 个基本块。把环展开，逻辑编号 `k` 落在物理位置 `k mod 128`。这条 SQ 上有一个共享计数器 `resv_head`，保存下一个可分配的逻辑编号，初值为 100。每人调用一次 `atomicAdd(&resv_head, 1)`。读取旧值、加一并写回是不可分割的一次更新，调用者得到旧值。假设甲先执行，甲得到 100 并留下 101，乙得到 101 并留下 102。只要物理位置可用，两人就能并行填写各自的 WQE。若要一次占用三个基本块，就加 3，得到的是连续三块的起点。

取号只保证编号不同。下一圈的 228 和这一圈的 100 都落在物理位置 100。若网卡还在使用旧指令，新的生产者即使取到了 228 也得等。代码[先取号](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1945-L1970)，再[检查旧位置能否复用](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1715-L1732)。本轮假设 100 和 101 都已可写。

#### 7.4.2　乙先写完，网卡为什么还得等甲

本例网卡按 SQ 顺序取工作。用一个数字表示「这次可以取到哪里」，约定它是**结束位置，不含该位置**。若先前已通知到 100，这次通知到 102，新增的就是 `[100, 102)`，包括甲和乙两条。乙没法用这个数字单独表达「只取 101，跳过 100」。

这样做节约了什么？假设固定起点之后有 N 个位置。若允许通知任意已填好的位置子集，就有 2ᴺ 种组合。若只能通知从起点连续填好的部分，连同空集只有 N + 1 种，一个末端就能表示。代价是即使两份数据毫无依赖，前面的空缺也会挡住后面的工作。这里限制的是对网卡发布的范围，两个线程仍可按任意次序填完。

先看两个数。`resv_head` 是下一个可分配的编号。`ready_head` 是从队首连续准备好的区间末端，也就是第一个还没接上的位置。假设之前的工作均已处理，从 100 开始。

| 发生的事 | `resv_head` | `ready_head` | 现在能向网卡多交哪些指令 |
| --- | --- | --- | --- |
| 甲取到 100，填到一半暂停 | 101 | 100 | 无 |
| 乙取到 101，先填完 | 102 | 100 | 无。100 还缺字段 |
| 甲填完并按要求发布自己的写入，推进就绪位置 | 102 | 101 | 最多交出 100 |
| 乙发现前一段已接上，推进就绪位置 | 102 | 102 | 如果尚未敲铃，可一起交出 100 和 101 |

第二行若直接拿 `resv_head = 102` 敲门铃，HCA 可能把甲刚写的新目标地址和尚未更新的源地址字段拼成一条请求。甲乙即使从未写过同一个字节，这个错误仍然会发生。

源码怎样把第二行挡住？[ibgda_submit_requests](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1649-L1696) 使用原子比较并交换（CAS）。乙尝试「仅当 `ready_head` 等于我的起点 101 时，才把它改为 102」。读到 100 就保持原值并重试。甲先把 100 推到 101，乙才会成功。若甲长期停顿，已经填好的乙也被堵住，这就是这条共享 SQ 上的队头阻塞。

**还要保证谁能看到这些写入。** 数字按顺序变化，只证明两次更新有先后。若乙最终代甲敲铃，甲写的描述符也必须对网卡可见。跨 CTA 共享时，这个版本要求每个写入者在推进就绪位置前执行规定的内存屏障。乙事后的屏障无法替甲补上这一步。回看第 7.3 节，块内同步让代表线程等齐同一 CTA 的 32 份写入。随后还要由库按后端要求保证网卡能读到源数据和描述符。第 5.4 节由 CPU 等待生产事件后提交，这里改由 GPU 上的代码完成交接。

至此两条 WQE 都可以交给网卡。究竟由谁敲铃、敲几次，还没有决定。

### 7.5　两条 WQE 都准备好了，谁来敲门铃

甲推进 `ready_head` 到 101，乙才能接着推进到 102。这规定了登记就绪的次序，却没有规定两人离开登记步骤后，谁能先执行下一条指令。下面分别比较「本来就只打算敲一次」和「两人都打算敲铃，但一人后来发现可以省掉」两种情况。

#### 7.5.1　什么时候可以少敲一次

先按第 7.4 节表格中的顺序走一遍。假设合批阈值为 32，甲做判断时乙已取号，后面没人继续取号。甲把就绪位置推到 101，看到已经分配到 102，100 到 101 也没有跨过下一个 32 的倍数 128，于是先不敲铃。乙随后把就绪位置推到 102，追上了分配位置，一次门铃就能交出两条 WRITE。

如果这次只有甲一条呢？甲准备好时，就绪位置和分配位置都是 101。它自己就会尝试敲铃，无须再等 31 条。若新请求源源不断，还可以在越过批次边界或本次提交量达到阈值时尝试发布。三项条件满足任一项即可，见[发布条件](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1682-L1696)。

#### 7.5.2　甲要报 101，乙已经报过 102，怎么办

现在只把合批阈值改为 1，让两人都满足发布条件。`prod_idx` 记录这条 QP 上软件已经选定要提交到哪里，初值为 100。每个线程都有一个局部候选值 `candidate = 本段起点 + 占用的基本块数`。甲算出 `100 + 1 = 101`，乙算出 `101 + 1 = 102`。即使共享的 `ready_head` 后来变成 102，甲手里的候选值仍是 101。这两位 GPU 线程都能写设备。为了防止它们同时操作同一条 QP 的 DBR 和门铃，库让它们共用一把提交锁。谁先拿到锁，谁先检查自己还有没有必要发通知。

| 顺序 | 谁做了什么 | `prod_idx` | 软件向 UAR 发出什么通知 |
| --- | --- | --- | --- |
| 1 | 甲已把就绪位置推到 101，拿着候选值 101，在拿锁前暂停 | 100 | 无 |
| 2 | 乙把就绪位置推到 102，先拿到这条 QP 的提交锁 | 100 | 无 |
| 3 | 乙将软件记录从 100 提到 102，更新 DBR，写门铃，释放锁 | 102 | 到 102，包含 100 和 101 |
| 4 | 甲恢复，拿锁，发现自己的 101 小于已记录的 102，直接释放锁 | 102 | 无 |

甲的块 17 照常发送。**跳过的是甲迟到的那次通知。** 乙通知到 102 时，甲的位置 100 已经包含在内。若甲再写回 101，就会把较旧的位置放到较新的通知之后。

把上表里的判断写精确一些。令 `P` 表示共享的 `prod_idx`，`c` 表示当前线程的候选末端。`old = atomicMax(&P, c)` 把**更新前的 P 与本线程的 c** 作比较，把较大者写回 P，向调用者返回旧的 P。其他并发更新不能插进这次读、比较、写回之间。乙执行时 `old = 100`，写回 `max(100, 102) = 102`，因此 `102 > old` 成立。甲随后得到 `old = 102`，写回 `max(102, 101) = 102`，因此 `101 > old` 不成立。

比较大小和加锁各保护什么？分别去掉一项看看。

- **只加锁，拿到锁就写。** 甲仍可能最后拿锁。若不检查旧值，它就会在乙写完 102 后写出 101。
- **保留原子比较更新，去掉锁。** 换一种停顿位置。甲先把 P 从 100 改成 101，通过了 `101 > 100` 的判断，尚未写 DBR 就暂停。乙把 P 从 101 改成 102 并敲铃。甲回来继续执行先前通过的判断，仍可能写出旧的 101。内存里的计数始终递增，两次设备写却反了。

所以[GPU 直接敲铃的提交函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1603-L1627)把判断与设备写放进同一个临界区。下面是跨 CTA 共享时的逻辑，省略类型、地址和字节序。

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

锁保护的范围从检查一直延续到写设备。单看锁内写入者，普通的比较再更新也能说明这个逻辑。源码还存在锁外读取进度的线程，不能据此把实际原子访问直接换成普通读写。

这里软件先更新 `prod_idx`，之后才执行 MMIO。即使看到 `prod_idx = 102`，也不能单凭这个读数断言设备已收到通知。锁只覆盖这一段提交工作，甲、乙仍能并行填 WQE。若改为从填第一笔开始就持锁，就更接近第 3.2 节的 CPU 做法，代价是把填不同槽的时间也串行化。

**末端、数组下标和门铃是三个不同的量。** 完整进度 `k` 按 WQEBB 计数。队列深度为 128 时，写槽用 `k mod 128` 定位，通知设备时则在相应字段中编码 `k mod 65536`。例如 100 和 228 使用同一个物理位置，低 16 位仍分别是 100 和 228。软件用展开的计数比较进度，不能把回绕的低位直接当成永远递增的整数。

本例 GPU 向 UAR 写 8 B，其中编码了新末端低 16 位和 QPN。SQ 里一个基本块占 64 B，仍留在那里等网卡读取。第 3.2 节的 CPU 普通门铃取自 WQE 控制段开头，字段含义应分别看各自实现。参见[DBR 和门铃的写法](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1570-L1601)与[屏障的具体实现](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L186-L219)。

#### 7.5.3　通知到 102，为什么还不能覆盖 100

在第 7.5.2 节乙写完门铃的时刻，网卡可能才刚准备读取 100。此时若允许下一圈的 228 写进来，甲的指令就会被覆盖。还需要第四个位置 `cons_idx`，记录软件已根据成功完成确认可以回收的范围。

| 这条 SQ 上的事件 | 预留 `resv_head` | 连续就绪 `ready_head` | 提交记录 `prod_idx` | 可回收 `cons_idx` |
| --- | --- | --- | --- | --- |
| 开始，旧工作全已回收 | 100 | 100 | 100 | 100 |
| 乙先填完，甲仍未填完 | 102 | 100 | 100 | 100 |
| 两条均就绪，尚无人提交 | 102 | 102 | 100 | 100 |
| 乙已敲铃，尚未检查完成 | 102 | 102 | 102 | 100 |
| 已确认成功完成覆盖 101 | 102 | 102 | 102 | 102 |

这张表记录逻辑时刻的状态。对正常运行的这条由 GPU 直接提交的 SQ，把回绕计数展开后，有 `cons_idx ≤ prod_idx ≤ ready_head ≤ resv_head`。容量为 128 时，位置 `k` 可覆写旧槽的条件是 `k < cons_idx + 128`。倒数第二行代入 `228 < 228`，不成立。最后一行代入 `228 < 230`，对 229 也有 `229 < 230`。因此轮到它们时两个物理槽都可写。若只确认到末端 101，在这两个位置里就只能写 228，写 229 还得等。

**门铃次数和完成报告次数分开算。** 这里两个线程分别发起单条普通 RC put，各自都可能在本组末条 WQE 上[请求 CQ 更新](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L2170-L2197)。共用一次门铃仍能有两个完成更新。这个版本启用 [collapsed CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1176-L1188)，软件可以从最新进度判断先前的工作是否完成。若首次检查就读到了覆盖 101 的成功进度，仍可一次回收两个位置，无需逐条取回两个 `ibv_wc`。

[轮询代码](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L455-L574)把设备报告的 WQE 编号换算成不含末端的进度，并处理低位回绕。例如本轮报告 101，对应的末端就是 102。队列快满时，即便发起的是 NBI，下一次取槽也可能等在这里。[单 QP quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1698-L1713)则取当时的 `ready_head` 作为等待目标，再查完成。

**若甲没敲铃就调用 `quiet`，谁让它等到完成？** 回到阈值 32 的例子。假设甲读到 `ready_head = 101`，此时 `prod_idx = 100`，乙已经取号但还没接上。甲等的是覆盖位置 100 的完成。[这段轮询](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L505-L514)会先等提交进度赶上目标，再检查设备完成计数。按这个时序，乙必须继续推进到 102 并敲铃，甲才有机会等到自己的完成。乙迟迟不推进，甲也可能卡住。

回到上表，`cons_idx = 102` 只说明 A 已回收这段 SQ 空间。第 7.2 节的应用要复用 NBI 源区，仍需完成相应的 `quiet` 并同步复用者。要再次写 B 的槽 3，还得等第 9 章的消费回执。

#### 7.5.4　如果 GPU 写不了门铃，能否保留已做的工作

刚才的锁保护了两个动作，先在内存中确认有新进度，再把这个进度写给设备。假设 GPU 能做前一个动作，却没有权限执行后一个。能否让它把进度留在内存中，由一个 CPU 线程来完成设备写？这会改变甲、乙竞争的对象，也会改变保护进度的方法。

### 7.6　NVSHMEM 仍由 GPU 填 WQE，改由 CPU 敲门铃

先固定第 7.5.2 节的两条请求、同一条 SQ 和合批阈值 1。甲负责位置 100，乙负责位置 101。两人填好并按序登记后，可以发布的区间是 `[100,102)`。网卡还要等通知。仍由 GPU 计算地址、填 WQE、检查连续就绪并在需要时读完成队列。

**这次换掉的是从「确认可提交」到「通知网卡」之间的步骤。** 第 7.5 节的 GPU 线程拿锁后亲自更新 DBR、写 UAR。现在假设 GPU 不能写 UAR，CPU 可以。NVSHMEM 的 IBGDA 后端允许改由一个 CPU 线程轮询每条队列的进度，代为更新位于主存的 DBR，再写 UAR。第 6.3 节的 IBRC 代理要读出请求里的目标 PE，再决定用哪条连接。这里 GPU 已根据目标 PE 选好通向 B 的 RC QP，把源地址、目标 MR 地址、长度和相应的 key 填进 WQE。CPU 只需要知道哪条 SQ 可以提交到哪里。

#### 7.6.1　同一条 SQ，为什么会有三份进度记录

假设甲、乙都在 A 的 GPU 上，只有一个 CPU 线程负责这条 SQ 的门铃。两者需要一处都能访问的内存来交接。把代码里分散在不同位置的三份记录放在一起看。以下字母仅用于推演，每个数都表示不包含该位置的末端。

| 记号与存储位置 | 谁更新，谁读取 | 值为 102 能说明什么 |
| --- | --- | --- |
| `P`，GPU 维护的 `mvars->tx_wq.prod_idx` | GPU 提交者更新，GPU 侧检查进度的代码也会读 | GPU 已选定提交到 102，可能还没把它传给 CPU |
| `S`，GPU 和 CPU 共享的内存位置，这条路径中由 `qp->tx_wq.bf` 指向 | GPU 发布，CPU 轮询 | CPU 下次读到这个值就能代敲到 102，可能还没读 |
| `D`，CPU 私有的 `prod_idx_cache[i]`，`i` 是该队列的编号 | CPU 写完 UAR 后记录，下一轮轮询前用来去重 | CPU 已发出到 102 的门铃写，网卡是否执行完还要看 CQ |

这里的 `S` 和 DBR 是两处内存。前者把 GPU 的决定告诉 CPU，后者由 CPU 更新给网卡使用。只要把 CPU 暂停在轮询前，就可能同时看到 `P = 102`、`S = 102`、`D = 100`。若只保留一列「已提交」，就看不出是谁还没做完自己的工作。

#### 7.6.2　甲先更新 GPU 记录，乙却先把进度交给 CPU

先把登记规则写清楚。甲负责位置 100，登记时把 `ready_head` 从 100 推到 101，手里的候选末端 `c甲 = 101`。乙负责位置 101，要等甲登记后才能把 `ready_head` 从 101 推到 102，手里的 `c乙 = 102`。这两个局部值不会随着别人更新共享变量而改变。

各线程登记后，怎样告诉 CPU？`c` 取当前线程自己的值。下面把[GPU 向 CPU 发布进度的函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1629-L1647)中的跨线程块路径写成伪代码。

```text
old = atomicMax(&P, c)         // 取回 P 的旧值，并把 max(P 的旧值, c) 写回 P
如果 c > old                   // 这次调用确实提高了 P，才尝试通知 CPU
    atomicMax_system(&S, c)   // 用 S 此刻的值和同一个 c 比较，把较大者写回 S
```

第二次更新用系统作用域的原子操作，目标是 CPU 也能访问的 `S`。两次操作各自不可分割，**线程可能在两次操作之间暂停**。下表只推演这个空隙对进度的影响。两个取最大值的操作都不能代替第 7.4 节中保证源数据和 WQE 可见的定序步骤。

| 时刻 | 当前执行的动作 | P | S | D |
| --- | --- | --- | --- | --- |
| 0 | 前一批已通知到 100。CPU 暂时没有轮询 | 100 | 100 | 100 |
| 1 | 甲登记到 101，更新 P，留下 `max(100,101) = 101`，得到旧值 100。`101 > 100` 成立，甲在写 S 前暂停 | 101 | 100 | 100 |
| 2 | 乙登记到 102，更新 P，留下 `max(101,102) = 102`，得到旧值 101。`102 > 101` 成立 | 102 | 100 | 100 |
| 3 | 乙更新 S，留下 `max(100,102) = 102` | 102 | 102 | 100 |
| 4 | 甲恢复，继续更新 S。它仍拿着 101，但 S 已是 102，留下 `max(102,101) = 102` | 102 | 102 | 100 |
| 5 | CPU 读到 S 为 102，大于 D 的 100，于是更新 DBR、写 UAR，随后把 D 记为 102 | 102 | 102 | 102 |

**如果第二次只做普通赋值 `S = c`，会发生什么？** 第 4 步甲会把 102 改回 101。CPU 到第 5 步才来读，就只会通知网卡取位置 100。乙的 WQE 明明填好了，若此后没有新的发布，位置 101 就可能一直等不到通知。

与第 7.5.2 节相比，甲停下来的地方变了。那一次甲在拿锁**之前**暂停，恢复时看到 `P = 102`，于是跳过通知。这一次甲在更新 P **之后**暂停，早已通过 `101 > 100` 的判断，恢复后会继续写 S。对 P 的检查不能保护另一个地址 S，第二次比较才挡住了这次回退。

#### 7.6.3　两条 WRITE 最终会敲几次门铃

[CPU 轮询代码](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492)只读取共享位置 S 的快照。若快照大于 D，就把快照中的进度写入 DBR，执行规定的写入定序，再向 UAR 写门铃，最后用同一份快照更新 D。否则这轮什么也不做。对同一条队列，发出设备写的只有这一位 CPU 提交者。

在上表的时序里，S 从 100 直接变成 102，**只敲一次**。即使 CPU 每一步都轮询，也读不到 101。要出现两次门铃，得另换一种时序，让甲在乙之前更新 S。

| GPU 对 S 的更新顺序 | CPU 依次读到的 S，初始 D 为 100 | 实际通知 |
| --- | --- | --- |
| 甲先写 101，乙再写 102，CPU 在中间轮询 | 101、102 | 两次，先交出位置 100，再交出位置 101 |
| GPU 更新顺序相同，CPU 晚一步才来 | 102、102 | 一次，同时交出两个位置。第二次读到的值等于 D |

所以通知次数同时取决于 GPU 实际发布过哪些值，以及 CPU 观察到其中哪些值。无论敲几次，网卡要执行的仍是两条 WRITE。位置 100、101 何时可以复用，仍由 GPU 按第 7.5.3 节检查成功完成进度。

#### 7.6.4　怎样辨认程序实际使用的路径

先确认传输后端是 IBGDA，再看谁处理门铃。这个版本允许共享位置 S 放在显存或主存。若 S 在显存，CPU 可以借助第 5.5 节的 GDRCopy 读取它。下面的选项改变了控制信息怎么走，两端的 128 B 仍可走显存直达。

| v3.4.5-0 的 handler | GPU 发布到何处 | 谁实际写 UAR | 一个可观察差别 |
| - | - | - | - |
| `gpu` | GPU 侧直接提交通路 | GPU | 无需逐批 CPU 代敲 |
| `cpu` | GPU 内存中的共享索引，CPU 通过 GDRCopy 读 | CPU | CPU 读显存控制量 |
| `cpu_host_memory` | 主机侧共享索引 | CPU | GPU 向主机发布控制量 |
| `auto` | 按可用能力选择 | 需查看实际选择 | 环境变量本身不能证明走哪条路 |

[固定版本参数定义](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/common/env_defs.h#L123-L154) 中 `NVSHMEM_IBGDA_NIC_HANDLER` 和 `NVSHMEM_IBGDA_FORCE_NIC_BUF_MEMTYPE` 分别用于选择门铃处理者和控制缓冲区的内存类型。确认实际配置时，还要单独检查 SQ、CQ 位于何处，业务数据注册在哪块内存上。只看进程里是否有忙轮询的 CPU 线程，不能区分 IBRC 和 CPU 代敲门铃的 IBGDA。

**回到多生产者的共同问题。** 一条队列可以由多个生产者共同填写，但消费者必须知道哪部分已经完整可读。对照甲慢、乙快的例子，可以把这项检查放在不同地方。

| 路径 | 甲、乙在哪里相遇 | 谁防止半成品被消费 | 谁通知 HCA |
| --- | --- | --- | --- |
| 第 3.2 节，两个 CPU 线程共享 SQ | 硬件 SQ | 普通 mlx5 provider 用 SQ 锁把填队列到提交串起来 | 当前持锁的 CPU 线程 |
| 第 6.3 节，IBRC 单代理写这条 SQ | GPU 到 CPU 的软件环 | CPU 按读位置检查本轮标记，恢复完整请求后才填硬件 SQ | CPU 经 provider 提交 |
| 第 7.4～7.5 节，GPU 直接敲铃的 IBGDA | GPU 直接写硬件 SQ | GPU 各自填槽，按连续前缀发布，再串行处理门铃 | 取得提交锁且带来新进度的 GPU 线程 |
| 第 7.6 节，CPU 辅助 IBGDA | GPU 仍共享硬件 SQ，另有共享进度值 | GPU 仍要排除空缺，再把递增的末端交给 CPU | CPU 只对新的进度敲铃 |

如果单个代理独占硬件 SQ，这一层没有两名提交者争着敲铃，但上游可能有许多生产者。若多个代理共写同一条 SQ，又要在这一层协调。也可以把甲、乙分到不同 QP，减少彼此等待，代价是维护更多队列和完成状态，跨队列需要的顺序也要另外保证。可对照[多 QP 的完成与排序处理](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3419-L3483)。

至此，同一行 NVSHMEM 调用已经走过三种分工。接下来遇到另一套库里的 `put`，我们还能顺着参数和队列找到最后写门铃的人吗？

## 8　换一套通信接口，怎样找出块 17 的实际发送路径

第 6、7 章一直站在 **NVSHMEM 使用者**的位置上。应用调用同一个 `nvshmem_putmem_nbi`，库可以交给 IBRC 或 IBGDA 执行。现在打开另一份程序，GPU 里写的是 `gin.put(...)`。还能沿用前面的分析吗？

先从上往下分清三层。**应用接口**规定程序员用什么来描述「槽 3」。**传输后端**决定在这台机器上由谁把描述变成网络操作。**队列操作**负责把地址和 key 写进 WQE、发布、检查完成。这三层是三项职责，有的库自己实现了其中几项，有的把队列操作交给另一个库。

有两个新名字需要放到这三层里。**NCCL** 是 NVIDIA 的通信库。它提供一组让 GPU 核函数发起跨节点通信的接口，叫 **GIN**（GPU-Initiated Networking）。我们可以在写应用的地方把 GIN 的 `put` 和 NVSHMEM 的 `put` 并排看。**GPUNetIO** 是 NVIDIA DOCA 软件开发套件中的网络编程库。它提供的 Verbs 接口能让 GPU 操作网卡队列。应用可以直接用它，通信库也可以在内部调用它。

### 8.1　从应用入手，同一份数据如何指明目的地

保持 A 的块 17、B 的槽 3、128 B 和跨节点传输。先只比较请求参数表达了什么，不假设两套接口的完成保证相同。

| 应用需要告诉库什么 | 第 6.3 节的 NVSHMEM | NCCL 的 GIN |
| --- | --- | --- |
| 发往谁 | 目标 PE 的编号 `pe_B` | 一个通信组（team），以及 B 在这个组内的成员编号（rank） |
| 写到哪里 | A 本地与 B 槽 3 对应的对称指针 | 目标窗口的句柄和槽 3 在窗口内的字节偏移 |
| 从哪里读 | A 的源指针 | 源窗口的句柄和块 17 在其中的字节偏移 |
| 传多少 | 128 B | 128 B |

这里的**窗口**是程序交给 NCCL 管理、可用句柄和偏移指认的一段内存。第 5.2 节的 BAR1 窗口则是 PCIe 设备访问显存时经过的硬件地址范围。两个「窗口」处在不同层次。

算一次目标位置。假定为 NCCL 注册的目标窗口从接收数组首字节开始，槽从 0 编号，每槽 128 B。槽 3 的窗口内偏移是 `3 × 128 = 384 B = 0x180`。第 7.2 节算出的却是 `0x1080`，因为那里从对称堆起点量。若同一数组始于堆内 `0xF00`，两者相加恰好是 `0x1080`。这是对照两种坐标原点的算例，运行任一程序都无须先运行另一套库。

下面仅摘出[GIN 的 put 接口](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/user-guide/docs/api/device_gin.html)里负责寻址的参数。假设源窗口直接从 `src[17]` 起算，所以源偏移为 0。实际调用还要按版本选择参与线程、通知和完成动作。

```text
NVSHMEM    nvshmem_putmem_nbi(&recv[3][0], &src[17][0], 128, pe_B)
NCCL GIN   gin.put(team, rank_B, dstWindow, 384, srcWindow, 0, 128, …)
```

两行都没有写 QPN。要找出谁操作了 QP，得向下追到本次实际选择的后端。

### 8.2　从通信库走到网卡，GPUNetIO 在哪一步出现

先沿 NCCL GIN 的第二行往下走。假设本次选用了第 7 章介绍的 GDAKI 方式，由 GPU 准备并发起网卡工作。在 [NCCL 的 GDAKI 实现](https://github.com/NVIDIA/nccl/blob/master/src/include/nccl_device/gin/gdaki/gin_gdaki.h#L40-L115)中，可以看到代码取出面向该成员的 QP、取得地址和 key，并按操作类型调用 `doca_gpu_dev_verbs_put` 等函数。到这个调用点，程序已经从 NCCL 的窗口和偏移走到了 **GPUNetIO Verbs** 的队列接口。

若运行时选中 [GIN Proxy 实现](https://github.com/NVIDIA/nccl/blob/master/src/include/nccl_device/gin/proxy/gin_proxy.h#L252-L323)，GPU 代码则会组织一份交给代理的操作描述并发布给代理。这个位置可以和第 6.3 节类比。两边都有「先请求 CPU 办事」这一步，不能据此把 NVSHMEM 的四个 8 B 单元、标记格式或等待协议搬到 NCCL。两个 NCCL 源码链接指向开发分支，核对实机时应切到所用版本。

现在再把 NVSHMEM 放回图里。第 7 章固定的 v3.4.5-0 已有自己的 IBGDA 队列实现，前面看到的 `ibgda_submit_requests` 就属于这条路。后来 NVSHMEM 又增加了一种可选后端，也能调用 GPUNetIO。图里的分叉表示不同运行配置，每次只沿一条已选路径往下读。

```mermaid
flowchart TD
    N["应用调用 NVSHMEM put"] --> I["IBRC（6.3）"]
    N --> B["IBGDA（第 7 章）"]
    N --> T["3.7.0 新增的 GPUNetIO 后端"]
    C["应用调用 NCCL GIN put"] --> G["GIN 的 GDAKI 后端"]
    C --> P["GIN Proxy 后端"]
    I --> H["CPU 代理处理请求"]
    P --> H
    B --> W["NVSHMEM 自己的 GPU 队列代码"]
    T -->|开启 GPU 发起| V["GPUNetIO Verbs"]
    G --> V
    W --> Q["填硬件 SQ，再按配置敲门铃"]
    V --> Q
```

[NVSHMEM 3.7.0 发行说明](https://docs.nvidia.com/nvshmem/release-notes-install-guide/prior-releases/release-3700.html)说明怎样选择这条新增路径。`NVSHMEM_REMOTE_TRANSPORT=gpunetio` 选择传输后端，`NVSHMEM_GPUNETIO_ENABLE_GDAKI=1` 启用其 GPU 发起功能。实际运行时还要核对[对应的 handler 和队列参数](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)。第 7 章固定的 v3.4.5-0 代码不包含这个新后端。

**为什么还需要看 GPUNetIO 里面的步骤？** 即使知道 GPU 调用了网络库，依然要区分「GPU 填指令」和「GPU 实际写 UAR」。现在只沿图中汇入 GPUNetIO Verbs 的分支向下走，仍用 RC WRITE。CPU 在初始化时准备 PD、MR、QP、CQ，借助 `doca_gpu_verbs_export_qp` 和 `doca_gpu_verbs_export_cq` 把操作队列所需的对象交给 GPU，作用对应第 7.1 节。参见 [GPUNetIO 仓库](https://github.com/NVIDIA-DOCA/gpunetio)。

应用可以调高层函数一次说明要写什么，也可用低层接口自行安排队列工作。下面把[官方示例](https://developer.nvidia.com/blog/doca-gpunetio-gda-ki-unified-gpu-networking/)中的低层操作写成单生产者伪代码，展示高层接口需要解决的问题。这里的 `dst` 和 `src` 已经分别换算成 B 端目标和 A 端源的 MR 地址，`rkey` 和 `lkey` 分别对应这两个注册段。窗口句柄和对称指针只用于上层寻址。具体 GIN 调用可能把下面几步封装在一个函数里。

```text
k = reserve_wq_slots(qp, 1)             // 预留一个可写基本块，假定返回 100
wqe = get_wqe_ptr(qp, k)               // 定位这条 SQ 上编号为 100 的逻辑位置
wqe_prepare_write(wqe, dst, rkey, src, lkey, 128, CQ_UPDATE)
按接口要求保证数据和描述符可见
submit(qp, k + 1)                      // 交出到 101 的工作，交给谁取决于门铃配置
poll_cq_at(send_cq, 本批对应的完成目标)   // 需要回收时，检查覆盖这条工作的成功完成
```

`CQ_UPDATE` 要求网卡为这项工作更新完成信息。第 7 章的取号、填槽、发布、回收在这里都能找到对应动作。具体怎样处理并发、如何表示完成目标，要看本库接口。单凭 `submit` 这个名字，仍不知道设备写由谁执行。

### 8.3　从代码判断执行者，还缺哪一条证据

假设我们已经看到 GPU 填好了位置 100。最后要查的是该 QP 实际使用的门铃处理方式。根据 [DOCA 3.6.1 API 参考](https://networking-docs.nvidia.com/doca/archive/3-6-1/gpunetio-api-reference)，选择 GPU SM 时由 GPU 直接敲铃。选择 CPU proxy 时 GPU 交出进度，CPU 还要持续调用 `doca_gpu_verbs_cpu_proxy_progress`。这个 CPU 角色更接近第 7.6 节负责门铃的辅助线程。两者如何交接进度则要按各自实现核实。

**再看两个容易误判的地方。**

**有多少线程参与调用？** 第 6.1 节中，一个 CTA 合作生产一份结果，只需要发一条请求。现在换一个任务，一个完整 warp 已经有 32 份独立数据要发。假设所选低层接口允许这样分工，每条描述符占一个基本块，代表线程一次为 32 条请求保留 `[100,132)`。lane 0 填 100，lane 1 填 101，依次到 lane 31 填 131。沿用深度 128，最后四条回绕到物理位置 0～3。

若 lane 0 先填好就直接提交 132，lane 31 还没写完，就重现了第 7.4 节的空缺。先按接口要求让所有参与者完成写入、同步并保证可见，再由约定的代表提交整段。假设之前的位置都已连续就绪，这 32 条请求只用一次通知。若另一个 warp 负责的 99 还没填完，本 warp 内同步再多次也不能越过它直接报 132。

要求整个 warp 参与的调用由全体相应线程进入，即使库内部最后只选一个 lane 写门铃。只有允许单线程调用的那一步才能由代表单独执行。也不要在同一队列上任意混用库代管索引和调用者自行维护索引的路径。

**没看到发送 DBR 更新，是否就没有敲铃？** ConnectX-8 在探测到 Reliable Doorbell 支持、创建 QP 时启用对应属性并选择 `GPU_SM_NO_DBR` 后，可以跳过发送侧 QP DBR 更新。省去一条进度写并没有取消发布顺序，也不意味着 CQ 的所有记录都不再需要。该版本还把 GPU BlueFlame 路径列为实验性，不能仅从设备代际判断程序实际启用了哪种模式。

回到本章开头的 `gin.put`。只看到这一行时，能确定 GPU 提出了写入意图。再看到它走 GDAKI 并进入 GPUNetIO Verbs，才能把「构造 WQE」填为 GPU。如果还查到这条路径实际启用了 CPU 代理门铃，才可以把「通知网卡」填为 CPU。谁检查完成，还要继续找对应的等待或轮询代码。这就是第 1.2 节四个动作在一份实际程序里的查法。

现在已经沿着 A 的提交路径走到网卡。无论 A 选了哪套库，B 的程序要读槽 3 都得有自己的依据。第 9 章回到第 5 章的 CPU 提交和第 7 章的 NVSHMEM 提交，分别给 B 补上这一环。

## 9　让 B 真正读对数据，给出两套闭环协议

A 的网卡已经发出块 17。假如 B 的 GPU 现在读槽 3，它凭什么知道 128 B 都属于这一块？即使读到了正确的开头，怎样保证读到末尾时 A 还没把它覆盖？

继续让两端网卡直接读写显存，给第 5.4 节和第 7.3 节各补一套通知与回执。第一套由 B 的 CPU 核验带立即数的 WRITE，再启动新的消费 kernel。第二套由 B 已在执行的 GPU 线程等待 NVSHMEM 信号。两套方案同时改变了提交者、通知和消费方式，时间差不能单独归给门铃。

### 9.1　先把需要的因果边写出来

槽 3 可以反复使用。令 `e` 表示它的第几次使用，称为代次。约定槽 3 的第 1 代装块 17。数据块号标识计算结果，槽号标识放置位置，代次用来区分同一位置先后收到的结果。B 先授予第 1 代的写入许可，此后 A 每写下一代都要先收到 B 对上一代的回执。

下图以 CPU 提交、非内联的 verbs 请求为例。箭头表示先决条件，分支之间没有画出的先后关系不能靠图中高低推断。

```mermaid
flowchart TD
    A["A 完成第 e 代生产并使 HCA 可读"] --> W["A 提交，HCA 取数并发送"]
    T["A 已获准写槽 3 的第 e 代"] --> W
    W --> R["B HCA 接受请求"]
    R --> X["A HCA 收到覆盖本请求的确认"]
    X --> S["A 核验成功发送 WC，可复用本地源区"]
    R --> P["B 取得与目标数据放置有序的通知"]
    P --> F["B 满足 GPU 读取的可见性条件"]
    F --> G["B 读取第 e 代"]
    G --> C["B 读完并归还本代 credit"]
    C --> D["A 收到回执，可写槽 3 的下一代"]
```

沿确认分支，A 用成功发送 WC 判断何时可以复用源区。由第 4.2 节可知，RC ACK 不能证明目标 GPU 已能读取这次写入。第 9.4 节改用 NVSHMEM 时，源区何时可复用由库的调用契约决定，应用也无须自行轮询 CQ。

沿 B 的消费分支，需要分别检查两个条件。第一，**通知必须能证明配套数据已到达要求的位置**。例如 A 先在一个 QP 发数据，再在另一个 QP 写就绪标志，若两者没有额外排序保证，B 可能先看见标志。第二，**目标 GPU 随后的读取必须能观察到这些写入**。即便传输已经按要求到达，和外部写入并发执行的 kernel 也未必满足这一条件。下面先解决通知，再看 CUDA 侧的交接。

### 9.2　协议一，CPU 提交的直接 D2RD

沿用第 5.4 节两端已注册的显存。选择单 RC QP、单硬件写入路径，不启用放宽顺序，每个槽至多有一代尚未消费完。另须确认平台保证 B 的接收完成与本次数据放置有序，足以作为第 9.3 节可见性处理的到达依据。若缺这项保证，单凭接收到立即数就不能启动消费。

A 把普通 WRITE 改成第 4.4 节的 WRITE WITH IMMEDIATE。双方约定 32 位立即数的高 16 位编码槽号，低 16 位编码代次。这是应用协议，槽 3 的实际地址仍由 A 填在 `w.wr.rdma.remote_addr` 中。下例限制在代次回绕之前，长期运行需另行约定回绕与重连规则。

1. **B 准备一个空槽和一次通知。** B 的 CPU 确认旧 kernel 已不再访问槽 3，向 RQ 预投一个接收 WR，再通过双方约定的可靠控制通道告诉 A 可以写槽 3 的第 1 代。目标 MR 承接 128 B 数据，接收 WR 供网卡报告通知，数据不会改写到这个 WR 描述的接收缓冲区里。
2. **A 等源区就绪。** A 的 CPU 在生产 kernel 之后向同一 CUDA 流记录事件，等 `cudaEventSynchronize` 成功返回。若有多条生产流，先让记录事件的流等待所有相关流。否则事件可能只覆盖部分字节的生产。
3. **A 提交，双方分别检查完成。** 沿用第 3.1 节的 `w` 及第 5.3 节换好的显存地址与 key，保留 `IBV_SEND_SIGNALED`。投递前把 `w.opcode` 改为 `IBV_WR_RDMA_WRITE_WITH_IMM`，把 `w.imm_data` 设成 `htonl((3u << 16) | 1u)`。括号内的值为 `0x00030001`，`htonl` 将它转为网络字节序。A 的 CPU 调用 `ibv_post_send` 投递这条请求。成功投递后，两端分别推进。

   - A 的 CPU 轮询发送 CQ，查到 `wr_id = 17` 的成功 WC 后可复用本地源区。这个编号只存在于 A 的记账中。
   - B 的 CPU 轮询接收 CQ，先检查 `wc.status` 表示成功，再检查 `wc.opcode` 为 `IBV_WC_RECV_RDMA_WITH_IMM` 且 `wc.wc_flags` 含 `IBV_WC_WITH_IMM`。对 `wc.imm_data` 做 `ntohl`，右移 16 位得到槽号 3，取低 16 位得到代次 1。与预期相符才继续。B 可以立即补投接收 WR，此时槽 3 仍归 B 使用。

4. **B 交给 GPU 读取。** 若轮询 CQ 和提交 CUDA 工作的是两个 CPU 线程，先通过线程间同步传递核验结果。提交线程按第 9.3 节满足可见性条件，再启动一个新的消费 kernel 读取槽 3。
5. **B 读完才归还槽。** 若只有这个 kernel 使用槽 3，B 的 CPU 可在同一流中紧跟着它记录事件，再等事件成功完成。随后经可靠控制通道回报「槽 3 第 1 代已读完」。A 核对槽号和代次后，才可向同一槽发送第 2 代，届时立即数为 `0x00030002`（转字节序前）。

例如 A 已经收到成功 WC，B 也已补投接收 WR，但 B 的消费 kernel 只读了前 64 B。此时 A 可以用原来的源区准备下一块，若立即写入槽 3，B 的后 64 B 就可能读到下一代。第 5 步的回执专门防止这件事。

若坚持用普通 WRITE，B 仍需要有序的到达证据。可以考虑在同一有序传输路径上追加能让 B 得到接收完成的通知操作，核实它覆盖前面的数据。A 看到自己的成功 WC 后再从独立 TCP 通道发一个字节，只建立了 A 端的操作顺序，尚未证明 B 的 GPU 已经可以读取。

### 9.3　CUDA 可见性究竟补哪一步

现在停在第 9.2 节第 4 步。B 的 CPU 已从接收 WC 解出槽 3、第 1 代，平台也保证对应写入已到达约定位置。还需确定谁将读取这块显存，以及外部 DMA 写入对这些读取者是否可见。

这里有两个先后相接的判断，各有自己的证据。

| 要验证的命题 | 要查的依据 | 缺少保证会怎样 |
| --- | --- | --- |
| CPU 在主存中读到接收 CQE 时，本次显存写已经到达 | 此次 HCA、平台与配置对数据写和 CQE 写的顺序保证 | 通知可能过早，此时执行一次 flush 也可能早于数据到达 |
| 已经到达的显存写对即将读取它的 GPU 可见 | CUDA 对相应读取范围的排序保证，或受支持的显式同步操作 | 读取者仍可能看见旧数据 |

下文的 CUDA 属性只回答第二行。第一行缺乏依据时，应先改用能证明到达的交付协议。

[NVIDIA 的同步说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#synchronization-and-memory-ordering)指出，和外部 DMA 并发运行的 GPU 工作可能看到旧值、局部更新或乱序。把这一现象完全归结为「某一级 L2 没有被刷掉」过于具体。应用真正能依赖的是设备、映射、顺序域、同步 API 及其作用域的组合。

CUDA 上下文（context）管理 GPU 执行和内存资源。这里说的「拥有者」是拥有目标显存分配的 CUDA 上下文，与第 2.1 节打开网卡时取得的 verbs context 分属两套接口。假设 B 只在拥有者上下文中启动新 kernel。若设备原生保证外部写对拥有者有序可见，B 便可提交。否则，若平台支持 CPU 调用 flush，B 需要让该上下文成为提交线程的当前上下文，执行 flush 并确认成功，再提交。

这里的 **flush** 是让已经到达的 GPUDirect RDMA 写入在指定范围内可见的同步操作。它没有槽号、代次或「等到块 17」这样的参数。如果先做 flush，稍后第 1 代才到达，这次 flush 就不能为它提供可见性保证。

可在准备阶段按前两行选出所需范围，再按后三行确定收到通知后应执行的动作。

| 判断 | 范围或动作 |
| - | - |
| 只有拥有该显存的上下文要读 | 选择 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_OWNER` |
| 其他 CUDA 设备也要观察 | 需要更广范围时选择 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_ALL_DEVICES`，另查访问权限 |
| 设备属性 `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WRITES_ORDERING` 已覆盖所需范围 | 显式 flush 在此范围内为空操作，可省略 |
| 原生顺序不足，设备属性 `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_FLUSH_WRITES_OPTIONS` 表明支持 HOST | 调用 `cuFlushGPUDirectRDMAWrites`，第一个参数指定当前上下文，第二个参数指定上面选出的范围，检查返回成功 |
| 原生顺序不足，也没有所选 flush 能力 | 改用平台明确支持的同步协议、库路径或主机中转，不能靠延长等待时间推断可见性 |

[CUDA 设备 API](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__DEVICE.html)还专门说明不同硬件路径的写入可能属于不同排序域，即一条路径内的顺序保证未必覆盖另一条路径。若数据和通知走不同路径，应用要另外建立它们之间的顺序。

某些设备还支持把等待操作排入 CUDA 流，让后续工作等到指定内存值满足条件再执行。给这种等待操作附加 `CU_STREAM_WAIT_VALUE_FLUSH` 时，必须另有保证，确保相应写入在等待条件满足前已到达设备。详见[枚举与先决条件](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-driver-api/group__CUDA__TYPES.html)。

还有两个顺序问题发生在别处。传统注册路径涉及的指针属性 `CU_POINTER_ATTRIBUTE_SYNC_MEMOPS` 约束这块分配上相关 CUDA 内存操作的同步行为，避免某些本来可能异步返回的操作与外部访问冲突。它不能通知 B，也不能让已在执行的消费 kernel 自动同步。A 的单个生产线程执行内存栅栏（fence），也无法保证其他线程已经写完，仍须先同步所有生产者。

在本例中，接收 WC 核验通过、目标范围的可见性满足后，B 才提交消费 kernel。此时刚取得读取许可，第 9.2 节第 5 步要求的消费完成事件还在后面。

### 9.4　协议二，两个 GPU 用 NVSHMEM 的信号协作

如果 B 的消费 kernel 已在运行，怎样让它在槽 3 的第 1 代交付后才开始读？仍让 GPU 像第 7.3 节那样通过 IBGDA 直接敲门铃，把第 7.2 节的普通 NBI put 换成阻塞式 `nvshmem_putmem_signal`。A 的 GPU 请求把 128 B 写到 B 的槽 3，并把 B 显存中的一个 64 位信号设为 1。B 的 GPU 使用库的等待接口观察这个信号，无须等 CPU 核验接收 WC 再启动新 kernel。

[put-with-signal 契约](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)保证，按约定观察到信号更新，就能确认**这一操作配套的目的数据**已交付。此前独立发起的 put 不自动包含在内。阻塞式调用在 A 返回时，调用线程获得复用源区的许可。至于 B 何时读完，仍要靠 B 另发回执。

**先放好数据和两个信号。** 令 `pe_A`、`pe_B` 分别为两个参与者的 PE 编号。双方按第 7.2 节的方式准备对称对象，各用本地对称指针表示对应的对象。下表列出这轮真正访问的实例。信号指针类型为 `uint64_t *`，两个信号各自按 64 位对齐，信号和数据区彼此独立、互不重叠。

| 代码中的指针 | 这轮取用哪一端的对象 | 谁写、谁读 |
| - | - | - |
| `src` | A 本地可供通信使用的 128 B 源区 | A 的生产线程填入数据，供 put 取数 |
| `dst` | B 的槽 3，容量至少 128 B | A 发起 put 写入，B 的消费线程读取 |
| `ready` | B 上记录已交付代次的信号 | A 的 put 更新，B 在本地等待 |
| `credit` | A 上记录 B 已读完代次的信号 | B 反向更新，A 在本地等待 |

例如 A 的 `dst` 仍可取第 7.2 节的 `0x40001080`，与 `pe_B` 一起选中 B 的 `0x90001080`。同理，A 传入自己的对称指针 `ready` 和 `pe_B`，实际更新的是 B 上的信号。B 回执时用自己一侧的 `credit` 和 `pe_A`，实际更新 A 上的信号。下文写 `ready == 1` 或 `credit == 1`，比较的都是本地信号的值，代码传给等待函数的是信号地址。这里的 `ready` 按应用代次计数，与第 7.4 节按 SQ 基本块计数的 `ready_head` 无关。

**启动前双方确认槽 3 为空，信号已清零，初始化已完成。** 约定 `credit == 0` 授予首次写入许可，`ready == 0` 表示还没有数据可读。A 和 B 各用一个一维 CTA 管这个槽，两个 CTA 分处两块 GPU，与第 7.4 节在 A 上争用 SQ 的甲、乙不同。每端的 kernel 启动一次，在 GPU 上循环处理多代，称为常驻 kernel。

因为核函数要调用设备端等待接口，这里由参加通信的全部 PE 共同调用 [`nvshmemx_collective_launch`](https://docs.nvidia.com/nvshmem/api/latest/api/launch.html)，两端用相同的网格和线程块尺寸，核函数按本端 PE 编号进入下面对应的代码。第 6.1 节的普通启动写法只用来说明线程层级。这里若等待者占满执行资源，负责发出信号的工作却调度不上来，两端就可能一直等下去。

下面让双方各处理两代，`e = 1` 对应块 17。两端各自维护循环变量 `e`，无需同时进入下一轮。每个 CTA 只有线程 0 执行单线程通信调用，全体线程都要参加每一道块内屏障。两个应用函数 `produce_my_part` 和 `consume_my_part` 分别表示每个线程写、读自己负责的部分，合起来覆盖 128 B，返回时本线程的相应访问已经结束。

**A 先等写入许可，再发数据和就绪信号。** `NVSHMEM_CMP_EQ` 表示等待本地信号值等于指定代次。`NVSHMEM_SIGNAL_SET` 表示把远端信号设为 `e`。带信号的 put 前三个参数给出目标、源和字节数，接着给出信号地址、更新值和更新方式，最后一个参数选定两个目标对象所在的 PE。

```cpp
// A 的生产 CTA
const size_t n = 128;
for (uint64_t e = 1; e <= 2; ++e) {
    if (threadIdx.x == 0) {
        nvshmem_signal_wait_until(credit, NVSHMEM_CMP_EQ, e - 1);
    }
    __syncthreads();  // 全块等线程 0 取得槽 3 的本代写入许可
    produce_my_part(src, e);
    __syncthreads();  // 线程 0 等全部 128 B 写好
    if (threadIdx.x == 0) {
        nvshmem_putmem_signal(dst, src, n, ready, e, NVSHMEM_SIGNAL_SET, pe_B);
    }
    __syncthreads();  // put 已返回，其他生产线程也可复用 src
}
// 这一轮实验还要等到最后一代消费完毕
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(credit, NVSHMEM_CMP_EQ, 2);
}
__syncthreads();
```

**B 等本代就绪，全块读完后才发回执。** 反向只需要更新 A 上的信号，不携带另一块业务数据，使用 [NVSHMEM 的信号更新操作](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)。`__syncthreads()` 只同步本 CTA，两端传递进度靠的是信号。

```cpp
// B 的消费 CTA
for (uint64_t e = 1; e <= 2; ++e) {
    if (threadIdx.x == 0) {
        nvshmem_signal_wait_until(ready, NVSHMEM_CMP_EQ, e);
    }
    __syncthreads();  // 其他线程等线程 0 确认本代已经交付
    consume_my_part(dst, e);
    __syncthreads();  // 线程 0 等全块读完
    if (threadIdx.x == 0) {
        nvshmemx_signal_op(credit, e, NVSHMEM_SIGNAL_SET, pe_A);
    }
    __syncthreads();  // 本块一起转入下一轮，不代表 A 已看到回执
}
```

**手推两代。** 表中列的是更新已在接收方生效时的信号值。A 的 put 返回时间无需与 B 的等待返回时间排出固定先后。

| 进度 | B 的 `ready` | A 的 `credit` | 下一步允许做什么 |
| - | - | - | - |
| 初始化完成 | 0 | 0 | A 的 `e = 1` 等待通过，B 仍等 1 |
| 块 17 和配套信号交付 | 1 | 0 | B 读第 1 代，A 还不能写第 2 代 |
| B 读完，第 1 代回执到达 | 1 | 1 | A 的 `e = 2` 等待通过 |
| 第 2 代和配套信号交付 | 2 | 1 | B 读第 2 代 |
| B 读完，第 2 代回执到达 | 2 | 2 | A 获得再次写槽 3 的许可 |

A 在第 2 次循环开头等的是 `credit == 1`。循环结束时，第 2 次 put 虽已返回，B 未必读完，所以 A 在循环外还等了一次 `credit == 2`。销毁对象之前仍要按库要求排空在途操作并协调两端退出。

**等号为什么不会错过某一代？** 要把 `ready` 从 `e` 推进到 `e + 1`，A 必须看到 `credit == e`。而 B 只有在看到 `ready == e` 且全块读完之后才会发这个回执。若删掉回执及对它的等待，B 第一次检查时可能已看到 `e + 1`，从此等不到 `e`。改等 `ready >= e` 能通过条件，却找不回已被覆盖的字节。上述推理假设代次不回绕。

代码选择先等回执再生产，因而第 2 代生产也会等待 B 读完。若想重叠计算，A 在上一次阻塞式 put 返回且全块同步后，就能复用 `src` 生产下一份结果。等到准备写同一目标槽时，再由线程 0 确认回执已到。

**一次调用在网卡上做了什么？** NVSHMEM v3.4.5-0 的一个 [IBGDA 快路径](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3107-L3186)依次准备 RDMA WRITE 和更新信号的原子操作 WQE，必要时补一条空操作（NOP）形成完成点。一次调用可能占多个 WQEBB。第 9.2 节的 32 位立即数由 B 的接收完成报告，本例的 64 位信号保存在 B 的对称内存中。应用按库的交付保证判断何时可读，不依赖这条实现分支使用多少条 WQE。

| NVSHMEM 操作 | 调用者拿到的保证 | 常见误读 |
| - | - | - |
| blocking put 返回 | 调用者可复用源 | 认为 B 已经读完 |
| `put_nbi` 返回 | 已发起非阻塞操作 | 立即覆盖源，忽略后续 quiet |
| `fence` | 对相同目标 PE 的受约束操作建立交付顺序 | 当成所有 PE 和线程全局完成 |
| `quiet` | 等待契约覆盖的先前操作完成 | 当成目标 PE 收到通知或已消费 |
| `signal_wait_until` 满足 | 根据对应信号协议解释交付 | 把任意普通轮询都当成同等的同步 |

[传输调用](https://docs.nvidia.com/nvshmem/api/latest/gen/api/rma.html) · [fence 与 quiet](https://docs.nvidia.com/nvshmem/api/latest/gen/api/ordering.html) · [等待与测试](https://docs.nvidia.com/nvshmem/api/latest/gen/api/sync.html) · [CUDA 交互](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)

若把示例改为带信号的 NBI，A 的线程 0 要在允许其他线程复用源区前完成相应的 `quiet`，再让全块通过本轮 put 后的屏障。多 CTA 生产要另建跨块同步，如拆成有依赖的 kernel 或使用满足条件的协作启动。若所有驻留线程块都在等待尚未调度的通知块，程序会死锁。按 NVSHMEM 对设备端同步和启动方式的约束设计进度，不能指望 `volatile`、忙等或另一个 CPU 线程上的 quiet 自动补足这些关系。

### 9.5　同一块数据，三种许可分别由谁给出？

| A 或 B 接下来要做的事 | CPU 提交、带立即数的 WRITE | GPU 直接敲门铃的 IBGDA 上的 NVSHMEM 信号协议 |
| - | - | - |
| A 复用本地源 | A 看到覆盖该非内联请求的成功 WC | 阻塞 put 返回并同步相关线程，或 NBI 完成相应 quiet 后同步复用线程 |
| B 读取槽 3 | B 的 CPU 核验接收 WC 和代次，满足可见性条件后提交消费 kernel | B 的 GPU 按库契约等到本次 ready，再同步消费线程 |
| A 覆盖槽 3 | A 收到 B 消费结束后发回的本代回执 | A 的 GPU 等到对应代次的 credit |

开头第三问的关键是最后两行之间还有一次真实的消费。即使通知已经可见、接收 WR 已经补好、A 的发送队列也已回收，B 仍可能正在计算。两套协议都把覆盖许可放在消费结束之后。接下来统计成本时，先数两者都要做的数据搬运，再把各自需要的通知和回执加回去。

## 10　把所有改变放回同一条 WRITE

现在给块 17 的通信计成本。先问把这 128 B 写到 B 需要哪些动作，再问让 B 安全读取、让 A 安全覆盖各要追加什么。第一问沿用第 1.3 节的普通 RC WRITE，关闭 inline 和 BlueFlame。第二问才引入第 9 章的协议。这样可以看清一次传输与一次完整交接各自的代价。

### 10.1　逐环节对照

先横读 ⑦ 和 ⑨。第一列让网卡读写主存，后三列都让网卡直接读写显存。再只比较后三列的 ④～⑥ 和 ⑩，看看同样的载荷路径可以由谁驱动。GPU 直接敲门铃的 IBGDA 取第 7.1 节队列在显存、GPU 直接写 UAR 的配置。

①～② 是可多次摊用的准备工作，③～⑩ 跟踪一条 WRITE，⑪～⑫ 需要额外的应用协议。行号只用于对照。⑧ 的确认与 ⑨ 的数据放置可以重叠，⑩ 和 ⑪ 也没有固定先后。

| 阶段 | H2RH | CPU 提交 D2RD | GPU 请求，IBRC 代理 | GPU 直接敲门铃的 IBGDA |
| - | - | - | - | - |
| ① 创建长期资源 | CPU 建 PD、QP、CQ、UAR | 同左，加 GPU 运行时 | CPU 另建共享请求环与代理线程 | CPU 准备设备队列、GPU 可访问的 UAR 与元数据 |
| ② 内存注册 | 两端主机页与 DMA 映射 | 两端各自导出或注册显存 | 同直接 D2RD | 同直接 D2RD，另建显存队列映射 |
| ③ 源就绪 | CPU 生产者同步 | CPU 等 GPU 事件 | GPU 同步后发布请求 | GPU 同步后准备硬件请求 |
| ④ 谁写 WQE | 用户态 provider | 用户态 provider | CPU 解析软件请求再经 provider | GPU 分配槽、查表、填段 |
| ⑤ 谁发布 | CPU DBR、MMIO | 同左 | 代理侧 CPU DBR、MMIO | GPU 确认连续就绪范围、更新 DBR、写 MMIO |
| ⑥ HCA 从哪取 WQE | 主存 SQ | 主存 SQ | 主存 SQ | 显存 SQ |
| ⑦ 源鉴权与载荷 | 本地 lkey → 主存 DMA 读 | lkey → 显存 P2P 读 | 同左 | 同左 |
| ⑧ 网络 | RC 分包、PSN、ACK 和重试 | 同一类 RC WRITE | 同左 | 同左 |
| ⑨ B 端鉴权与放置 | rkey → 主存 DMA 写 | rkey → 显存 P2P 写 | 同左 | 同左 |
| ⑩ 谁处理 A 完成 | CPU 读主存 CQ | 同左 | CPU 处理，按需通知 GPU | GPU 查完成进度与回收 |
| ⑪ B 何时可读 | 目标协议与主机内存序 | 目标协议和 GPU 可见性 | 等库保证有序的通知并同步 | 例如等本代 ready 并同步 |
| ⑫ 何时能覆盖 B | 消费后归还槽位 | 同左 | 同左 | 同左 |

**只改一端的载荷位置。** 从 CPU 提交 D2RD 出发，A 换成主存，⑦ 改为主存读，得到 H2RD。B 单独换成主存，⑨ 改为主存写，得到 D2RH。相应端的 ② 和生产或消费同步也跟着变。第 12.2 节用这两种单端替换判断哪一端更可能限速。

**保留显存载荷，改变分工。** 预制请求把 ④ 提到生产完成之前，到 ⑤ 才由 GPU 侧触发，⑩ 取决于具体的等待和回收机制。CPU 辅助的 IBGDA 把 ⑤ 拆成 GPU 发布索引、CPU 更新 DBR 并敲铃。GPUNetIO 的低层 API 允许应用显式安排 ④、⑤、⑩。GDRCopy 可以供 CPU 读取 ⑤ 中的显存索引，单凭这一点还无法判定其余各行由谁负责。

### 10.2　为 128 B 写一份总线明细

只看第 4.2、5.4、7.3 节时序图里一条独立请求，假定没有预取，并跟踪到 A 观察成功完成。先看前两列。将两端载荷改放显存后，CPU 仍在主存里填队列。再看后两列。换到 GPU 直接敲门铃的 IBGDA 后，载荷去向不变，连描述符和完成进度也在显存中交接。表中每行列一次逻辑访问的参与者和方向，实际硬件可以拆分、合并或命中缓存。

| 对象 | CPU 提交 H2RH | CPU 提交 D2RD | GPU 直接敲门铃的 IBGDA |
| - | - | - | - |
| WQE 与 DBR 写入 | CPU 写主机内存 | CPU 写主机内存 | GPU 写本地显存 |
| 设备通知 | CPU 向 NIC 写门铃 | 同左 | GPU 向 NIC 发 P2P MMIO 写 |
| 描述符获取 | HCA 读主存处的描述符 | 同左 | HCA P2P 读显存处的描述符 |
| 128 B 源数据 | HCA 读主存两段，各 64 B | HCA P2P 读 GPU 数据，分段依实际映射 | 与前列相同 |
| 128 B 目标数据 | B HCA 写主存 | B HCA P2P 写显存 | 与前列相同 |
| A 完成进度 | HCA 写主存 CQ，CPU 读 | 同左 | HCA 写显存 CQ，GPU 读 |

第 2.3 节特意选了跨页且 DMA 地址不连续的主存源，所以第一列要读两个 64 B 区间。显存映射未必有相同的页边界。两段源数据仍可装进一个网络包。CPU 写主存 DBR 是一次内存更新，另向 UAR 写门铃才是 MMIO。网络包数、逻辑访问数都不能直接用来数 PCIe 事务。

以第一列为起点，分别改变一项条件。打开 inline，CPU 将 128 B 复制进更长的 WQE，网卡省去独立的源 DMA 读。改用 BlueFlame 推送完整 WQE，门铃方向写入的字节增多，网卡可省去相应的描述符读取。若恢复 GPU 生产和消费却保留 H2RH，前后就要各加一次 128 B 拷贝和相应的同步，这就是双端暂存。

**把终点推进到 B 可读。** 第 9.2 节改用带立即数的 WRITE，还要准备 B 的接收队列（RQ）资源、核验接收完成、处理 GPU 可见性。第 9.4 节则要更新就绪信号、等待并同步消费线程，具体 IBGDA 分支还可能多出原子或 NOP 描述符。**再推进到 A 可覆盖。** 两条路径都还要等 B 消费完并送回本代回执。第 4.1 节的「一条 WQE、一次本地成功 WC」只描述原来那条主机 WRITE。

## 11　性能预测，先选计时终点

同一条 WRITE，A 的接口已经返回时，B 可能还不能读。先选定起点和终点，估算单条请求要等多久。再放开单条在途的限制，判断哪种资源会先限制吞吐。最后把通信放回计算迭代，检查提前发出数据能否缩短整轮时间。

### 11.1　四个终点各自能回答什么问题

令 t₀ 为 A 的生产者完成这 128 B 的时刻。A 的 CPU 可能稍后才通过事件得知这一点。把这段交接时间算进去，才能比较 CPU 提交与 GPU 自行发起。下表的第一项是发起方最容易打点的事件，后三项对应第 9.5 节的三种许可。

| 从 t₀ 计到 | 可观察的结束事件 | 到这里还有什么没解决 |
| - | - | - |
| 发起接口返回 | 选定的 post 或 put 调用返回 | 对代理可能只到软件入队，网卡尚未得到请求 |
| A 的源区可复用 | 非内联 verbs 的成功发送 WC，或库规定的源复用条件成立 | B 可能还未收到通知 |
| B 具备读取条件 | 本代有序通知已被观察，目标可见性和必要的线程同步已满足 | 消费者可能尚未执行第一次读取 |
| A 重新取得目标槽 | A 观察到 B 返回本代 credit | 下一代源数据可能还没生产完 |

四个时间都从 t₀ 算起，不能相加。第 9.4 节的阻塞 put 一返回，调用线程同时取得前两项，其他线程要在获知这一进度后才能复用源区。若只在调用入口和出口打点，量到的是调用耗时，还差 t₀ 到入口的等待。

取第 9.2 节 CPU 提交、带立即数的 128 B WRITE，限制为一条在途。B 已准备空槽和接收 WR。请求到达 B 的 HCA 后，沿第 4.2 节的两条分支分别追到 A 的发送完成、B 的读取许可。下式用「共同前段」表示从 t₀ 到这次单包请求被 B 的 HCA 接受所花的时间。各项只计尚未被重叠隐藏的等待。

```text
接口返回时间 ≈ t₀ 到 post 入口的等待 + 本次 post 调用耗时
共同前段     ≈ 生产者交接 + 排队 + 请求准备与发布 + WQE 获取
               + 源数据读取 + 单包传输与响应端接收
A 可复用源   ≈ 共同前段 + 等待覆盖本次请求的确认 + 本地 CQ 更新和观察
B 具备读条件 ≈ 共同前段 + 剩余数据放置与有序通知 + 可见性处理与必要同步
A 可覆盖目标 ≈ B 具备读条件 + 消费者调度等待 + 消费时间 + 反向 credit 延迟
```

这里把「具备读条件」定在消费所需的最后一项数据依赖满足的时刻。对第 9.2 节的直接写入，B 的 CPU 此时可以安全提交消费 kernel。若像第 5.1 节那样先把消费排在同一条流的 H2D 之后，提交可以更早，数据依赖要到 H2D 完成时才满足。此后到实际执行的间隔计入调度等待。若实际只能在第一条消费指令处打点，测量便还包含这段等待。接口返回时间也不能直接加到共同前段上，网卡可能在函数返回前就开始取 WQE。

换成第 6.2 节的预制请求，t₀ 之前已经完成的构造时间应从本次等待中扣除。换成第 6.3 节的代理，GPU 调用返回后尚待 CPU 处理的部分仍属于交付时间。换成第 7.3 节的路径，GPU 预留、等待连续前缀和敲铃都可能落在关键路径上。

这是依赖分解，并没有规定本地完成一定早于远端可用。一条长消息按块流水后，源读、网络、目标写大量重叠，不能把三次「总长度除以带宽」直接相加。只有完全串行的 staging 才近似在核心传输前后顺次加 D2H 和 H2D。

### 11.2　吞吐量的上界，为什么小消息最吃提交率

现在给 A 足够多的独立数据块，统计稳态下每秒成功传送的**有效载荷字节数**。先假定每块只用一条网络 WRITE，每条承载 n 字节，不计包头。10 KiB 那条 WRITE 虽然分成三个包，在这里仍算一个请求。

先看数据通路。源读、网络净载荷、目标写的可持续带宽分别记为 Bsrc、Bnet、Bdst，单位均为 B/s。每个业务字节都要经过这三处，因此吞吐不会超过其中最小者。再看控制通路。若从构造请求到提交网卡每秒最多持续送出 R 条请求，就最多送出 n × R 字节。

还有一项来自资源周转。把某种资源允许同时在途的请求数上限称为窗口，记作 W，每条从取得资源到释放平均花 T 秒。稳态每秒完成 λ 条，则平均占用数为 λ × T，至多为 W，因而 λ ≤ W / T。三类限制合起来得到

```text
B有效 ≤ min(Bsrc, Bnet, Bdst, n × R, n × W / T)
```

**同一个请求可以占用两种资源。** 假设 A 的 SQ 容得下 128 条这样的请求，B 却只发放一个可写槽。SQ 的 T 从占用队列空间计到本地可回收，目标槽的 T 从占用写入许可计到 B 消费完且 A 收到 credit。要分别计算两个 n × W / T 再取小值。即使本地立刻完成，第二条 WRITE 也要等那个唯一的槽归还。第 11.1 节的 t₀ 若晚于占用槽的时刻，直接用从 t₀ 起的时间还会漏算一段占用。

若通知或回执还有独立的处理率上限，也要换成有效字节率一同取最小值。换算时，**先问一次占用这项资源能送多少字节**。假设一次 128 B 的 put 拆成四条 32 B 的 WRITE，B 每消费整块才归还一个槽。提交速率 R 按每秒 WRITE 数计，给出的上界是 `32 × R`。目标槽按整块周转，给出的上界却是 `128 × W槽 / T槽`。反过来，若多次 put 合成一条 WRITE，换算 R 时要用合并后的字节数。

这个简化上界适合排除不可能的目标，不能预报拥塞、共享链路、缓存失效和尾部排队带来的损失。

**手算一次窗口需求。** 另设 200 Gb/s 链路，忽略协议开销，目标有效带宽取 25 GB/s。先不限制槽数和 SQ 深度，反过来求达到该目标需要的请求率和最小窗口。设回收时间 T 为 5 μs，按 `所需请求率 = 25 × 10⁹ / n`、`最小窗口 = ⌈所需请求率 × T⌉` 计算，取整前用未舍入的请求率。以 128 B 为例，每秒需 195,312,500 条，平均占用 976.5625 个位置，容量至少为 977。表中 M/s 表示每秒百万条请求。

| n | 所需请求率 | 所需最小在途数 |
| - | - | - |
| 128 B | 195.31 M/s | 977 |
| 512 B | 48.83 M/s | 245 |
| 2 KiB | 12.21 M/s | 62 |
| 10 KiB | 2.44 M/s | 13 |
| 16 KiB | 1.53 M/s | 8 |

换一项假设。若代理只能持续处理 4 M 请求/s，128 B 的有效吞吐即使无其他瓶颈也只有 0.512 GB/s。10 KiB 时同样的请求率理论上可供应 40.96 GB/s，已超过 25 GB/s 的裸链路上限。第 4.1 节里这两个尺寸都只有一条 WR，差异来自每次提交可携带的有效字节数。此时再把提交率翻倍不一定改变带宽。反过来，如果算法每发一条就必须等 B 回执，业务窗口 W 就是 1，增配 64 条队列也不会凭空产生 64 份独立工作。

**同一算法也能估算源读的限制。** 第 5.4 节中，A 的 HCA 向 GPU 发出 PCIe 读请求后还要等数据返回，这种读称为非 posted 读。硬件用标签区分尚未返回的请求。若等长读请求最多有 F 字节的数据在途，平均读返回时间为 τ 秒，则带宽受 F/τ 限制。较长的 PCIe 路径、较少可用读标签或较小有效读块都可能让 D2RH 比 H2RD 更早遇到上限。这个模型提出候选原因，不能仅凭方向差就锁定某一硬件结构。

### 11.3　每条技术路线能消掉什么成本

把第 10 章中改变的动作与上界逐一对应。暂存和显存直达主要改变数据经过的路径。换提交者主要改变从就绪到发布的等待和可持续请求率。这两类改动可以组合。下表是选择下一项测量的假设，尚未给出性能排名。

| 路线 | 最可能获益的条件 | 为什么可能更慢 | 区分原因的观察 |
| - | - | - | - |
| staging | 直连不可用、P2P 读弱、长块可流水 | 额外拷贝、同步和主存流量 | 比较不分块与双缓冲，观察 D2H/H2D 有多少时间无法重叠 |
| CPU 提交的 GDR | 载荷已在 GPU，大块且 CPU 已掌握目标 | 等 GPU 事件、CPU 调度、源端 P2P 读 | 先测 H2RD 和 D2RH，分别检查写和读 |
| 预制后触发 | 地址和长度稳定，数据就绪时间不可预测 | 模板准备、复用以及多个流共队列的等待 | 固定路由和动态路由分别测 |
| IBRC 代理 | 独立请求少，CPU 有空闲核，短请求依赖强 | 高并发代理排队、CPU 抢占或降频 | 记录代理核利用率、频率、环积压和长尾 |
| CPU 辅助 IBGDA | GPU 可填队列但不能写 UAR，许多 WQE 可合批 | GPU 仍需维护队列，CPU 仍须发现进度 | 记录索引发布到真实门铃的间隔 |
| GPU 直接敲门铃的 IBGDA | GPU 动态决定，大量独立小消息，代理已饱和 | 单线程建 WQE、锁、屏障、P2P 取 WQE、轮询占 SM | 分别扫并发、QP、批次和 quiet 频率 |
| GPUNetIO GDAKI | 能针对线程或 warp 定制队列、完成和合批范围 | 共享保护、等待或不合适的 handler 增加开销 | 对齐同一操作语义，明确控制缓冲与门铃方式 |
| GDRCopy 辅助 | 高频、短小、可长期映射的 CPU 控制访问 | CPU 读显存慢，映射成本或同步占主导 | 分开测映射、稳态写和稳态读 |

**计算通信重叠要按整个迭代计时。** 假设计算单跑 40 μs，代理通信单跑 20 μs，二者理想重叠时总时间约 40 μs。将通信移入 GPU 后即使通信缩到 12 μs，若计算因 SM、寄存器、内存带宽争用变成 47 μs，整轮就至少要 47 μs，比先前理想重叠时还长 7 μs。反过来，GPU 能在每个小块就绪时提早发出，哪怕单条请求较慢，也可能缩短末尾等待。此例是反事实算例，实际要同时记录计算独跑、通信独跑、并行运行和最后一个消费者完成的时间。

## 12　用公开实验检验五个性能问题

下面沿第 10.1 节的表做五次对照。先改 WQE 里是否带数据，再改网卡接触的内存，随后把 GPU 生产和消费之间的拷贝算进去。最后保留 GPU 端点，比较提交路径在并发传输与单次问答中的表现。每次先认清计数单位和计时终点，只在同组内比较。带宽用十进制 GB/s 或二进制 MiB/s，RTT 表示一次往返耗时。

### 12.1　主机 WRITE，inline 的分界能被看见吗

第 3.3 节有一个可以检查的预测。短消息放进 WQE 后，网卡不用另读源数据。一旦消息长到放不下，即使仍装得进一个网络包，时延也可能出现台阶。

[AMD EPYC 9006 HPC Tuning Guide，文档 73207，§7.6 表 7-5～7-7](https://docs.amd.com/api/khub/documents/dmYspIYnfq3hd3wjwSMJmw/content#page=43)给出了两节点的测试。两端使用 ConnectX-7、NDR 400 Gb/s、PCIe 5.0 ×16、MTU 4096，进程绑核，每个长度测 10000 次。固定平台扫描消息长度，分别运行单向双 QP 的 `ib_write_bw` 和来回写的 `ib_write_lat`。前者量持续吞吐，后者报告往返时间的一半。

| 消息 | 平均带宽 MiB/s | 平均 RTT/2，μs |
| - | - | - |
| 8 B | 31.25 | 1.35 |
| 128 B | 498.62 | 1.42 |
| 256 B | 995.54 | 1.95 |
| 4 KiB | 18013.19 | 2.12 |
| 16 KiB | 46967.84 | 2.49 |
| 1 MiB | 47089.55 | 24.02 |

先读时延列。测试报告的 inline 上限为 220 B，128 B 和 256 B 分居两侧，却都小于 MTU。RTT/2 从 1.42 升至 1.95 μs，与网卡开始另读源数据的解释相符。消息长度也变了，所以这 0.53 μs 不能直接当作一次 DMA 读的代价。要单独估计 inline 的净收益，可固定 128 B 和门铃方式，再开关 inline。本文第 3 章关闭它，正是为了确保能追到 lkey 取数这一步。

再读带宽列。16 KiB 已很接近 1 MiB 的吞吐，继续增大单次载荷几乎不再提高带宽。两列来自不同运行，不能把同一行的两个数相乘来反推在途数。

### 12.2　只替换一端，能定位瓶颈在哪边吗

若 A 的网卡从显存取数已经限速，第 11.2 节的最小值模型预测，D2RH 会低于 H2RH，而再把 B 换成显存时，D2RD 未必继续下降。要排除 B 自己写入过慢，还得看 H2RD。

[NVIDIA，Benchmarking GPUDirect RDMA on Modern Server Platforms，表 1 与图 9～11](https://developer.nvidia.com/blog/benchmarking-gpudirect-rdma-on-modern-server-platforms/)用 Tesla K40 与 FDR IB 测了 RC WRITE 带宽。下表按 A、B 的缓冲区位置列出作者汇总的最佳值，单位 GB/s。原文包含同时使用两条链路的双轨测试和不同 GPU 频率，不能把各列当成严格只改了一个参数的一次运行。

| 主机平台或连接方式 | H2RH | H2RD | D2RH | D2RD |
| - | - | - | - | - |
| Ivy Bridge | 12.3 | 9.8 | 3.7 | 3.7 |
| PCIe switch，PLX | 12.3 | 11.6 | 7.0 | 7.0 |

看 PLX 一行。A 仍用主存时，换成 B 写显存能到 11.6，明显高于 7.0。换成 A 读显存后，无论 B 写主存还是显存都只有 7.0。Ivy Bridge 一行也有同样的模式，两个以显存为源的结果都是 3.7。优先检查 A 的 P2P 读有依据，但仅凭表格还不能确定是读标签、返回延迟还是别的资源在限制它。改换门铃写入者也不会直接增加 PCIe 读的在途字节数。

### 12.3　GPU 到 GPU 的传输省去主机中转后快多少

上一组比较网卡接触的四种内存组合。现在固定应用两端都用 GPU 缓冲区，让通信库在直接传输和主机暂存之间切换。此时 H2RH 只是暂存方案的网络段。要评价整个方案，还得把两端拷贝及同步纳入同一测试。

[Bruel 等，IEEE Computer，2024 年 1 月，第 141 页图 6](https://frachtenberg.org/eitan/pubs/papers/bruel24%3Apredicting.pdf#page=6)在 A100 跨节点环境中使用 200 Gb/s InfiniBand、PCIe 4.0 ×16 和 Open MPI 4.1.1，运行 OSU 的 MPI 点对点带宽和时延测试。图 6(a) 比较单位时间送达的字节，直接路径带宽约为中转的 1.2～3 倍，峰值约 24 GB/s。图 6(b) 比较同长度传输耗时，小于 8 MB 时，中转耗时约为直接路径的 1.2～5 倍，大于 16 MB 时二者趋近。

因此，在这套 MPI 环境里，省去暂存可以改善端到端表现。测量同时包含库协议、拷贝调度和同步，无法单独给一条裸 WRITE 的 PCIe 操作定价。大块时延趋近与分块流水隐藏部分拷贝的解释相容。要查明到底隐藏了多少，还需固定块长、改变流水方式并给拷贝单独计时。

### 12.4　绕开代理，小消息更容易填满链路吗

现在保留 GPU 缓冲区和显存直达，改由 NVSHMEM 的两种后端提交。第 11.2 节预测，若代理每秒处理的请求数先到上限，继续增加生产者也难以提高小消息带宽。可以固定消息长度增加生产者，看吞吐何时停止增长，再看多大的消息才足以跑满链路。

[NVIDIA，2022，NVSHMEM 与 GPUDirect Async，图 3～5](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)使用四台 DGX-A100、ConnectX-6、200 Gb/s IB 和 Quantum HDR 交换机，关闭 NVLink 通信。点对点带宽测试取不同节点的两个 PE。下列两项实验均按每个 CTA 一条 QP 配置，增加 CTA 也就增加了队列。因此无法从这组数据单独算出第 7.4～7.5 节多个 CTA 共享一条 SQ 时的锁开销。

**先测连续数据块的带宽。** `shmem_put_bw` 用 `nvshmem_double_put_nbi_block` 发送固定总量的数据，这是块级接口，CTA 的线程要按约定共同调用。报告所说的单线程，指该实现内部由一个线程承担实际的跨节点发送工作。改变每块长度和 CTA 数，比较传完这些数据达到的平均带宽。IBRC 从 4 个 CTA 起，用 16 KiB 就能达到峰值，继续增加 CTA 没有进一步降低所需块长。IBGDA 用 64 个 CTA 时，2 KiB 即可达到峰值。块长小于 1 KiB 时，IBGDA 的吞吐最高为 IBRC 的 9.5 倍。这里比较的是两条路径随并行资源增加能达到的结果。

**再测单个标量写的操作率。** `shmem_p_bw` 改为每 CTA 1024 个线程，每个线程调用一次 `nvshmem_double_p` 就从寄存器发出 8 B。每秒一百万次这样的调用记作 1 MOPS。IBRC 约为 1.7 MOPS，IBGDA 在每次调用各发一条请求时最高约 180 MOPS。若同一 warp 各线程的目标地址连续且满足库的合并条件，逻辑操作率可接近 2000 MOPS。为什么它能超过网卡单独处理消息的速率？

以一个 warp 的 32 个线程各写 8 B 为例，假设这批工作只敲一次门铃。第 7 章的批量发布与这里的载荷合并可以分开数。

| 写入同样的 256 B | 逻辑写次数 | 网络 WRITE 数 | 每条载荷 n | 门铃次数 |
| - | - | - | - | - |
| 32 条 WQE 共用一次门铃 | 32 | 32 | 8 B | 1 |
| 相邻写合成一条 WRITE | 32 | 1 | 256 B | 1 |

2000 MOPS 对应约 16 GB/s 有效载荷。只有假设每次都恰好 32 合 1，才可折算成每秒约 6250 万条 WRITE，实际合并宽度还要查实现。代入第 11.2 节时，R 总按每秒网络请求数计。共用门铃有机会提高 R，合并载荷还会改变 n。两组实验都支持代理提交能力可能限制小消息吞吐，仍没有回答每发一条就等对端回复时谁更快。

### 12.5　同一平台，单条慢与吞吐高能否同时成立

[GPU-Initiated Communication: Dissecting Down to the Bone，预印本，表 2、3、5 与图 8](https://arxiv.org/abs/2610.01380)在同一套 P-IB 平台上分别做了单操作、并发带宽和消息率测试。平台使用 H200、ConnectX-7 和 200 Gb/s IB，选择与 GPU 共用 PCIe 交换机的网卡。下面分开读这三项实验。

**第一项，每次只准一条在途。** 固定一对节点，一个 GPU 线程发 8 B。表 3 报告三次独立进程运行的中位数（p50）。NVSHMEM 的公开 IBGDA 接口为每个对端配两条 RC QP。先读懂三个独立计时区间，再比较数值。

- **发起**测的是 GPU 线程从进入调用到返回的时间。IBRC 在 GPU 发布软件请求后即可返回，后续 CPU 构造 WQE 没计入。直接提交路径还要在设备侧做队列工作。
- **发起并等完成**从调用开始量到相应完成例程返回，包含前一项。NVSHMEM 的公开接口用 `nvshmem_putmem_nbi` 加 `nvshmem_quiet`，GIN GDAKI 采用一个上下文、每个对端一条 RC QP，发出 `flushAsync` 后再用 `wait` 等待完成。
- **RTT**另跑一轮问答，量到发起端观察到远端 GPU 的回答。NVSHMEM 用带信号的 put，GIN 用 `putValue` 配合信号递增。问答实验没有包含第 9 章中 B 的实际业务计算，不能直接代替真实的槽位回收时间。

| 路径 | GPU 发起调用耗时，μs | put 加相应完成等待，μs | 收到远端回答的 RTT，μs |
| - | - | - | - |
| NVSHMEM IBRC | 0.99 | 6.40 | 11.07 |
| NVSHMEM IBGDA 公共接口 | 5.31 | 11.10 | 21.50 |
| NCCL GIN GDAKI，inline | 1.60 | 6.02 | 10.50 |

在这组 NVSHMEM 测试中，IBRC 的发起只需 0.99 μs，不能据此断言它更早交付。继续看包含完成等待的 6.40 对 11.10 μs，再看问答的 11.07 对 21.50 μs，IBRC 在两个更长的计时区间里也都更快。少一次 CPU 交接并不足以抵消直接路径的其他工作。跨库还同时改变了请求形式、队列数和完成范围。

**第二项，允许多条请求并行。** 图 8 改测流水线有效带宽。作者用参考带宽 24.8 GB/s 的 90%，即 22.32 GB/s，作为接近饱和的门槛。扫描消息长度，记录第一个达到门槛的实测点。IBGDA 为 512 B，IBRC 冷态为 32 KiB，预热后为 7 KiB。论文把代理线程闲置 45 秒后的状态称为冷态，持续负载 20 秒后的状态称为热态，二者的 CPU 频率也不同。上表 IBRC 采用冷态。图 8 的生产者 CTA 数还随消息增大从 16 降至 1，这些长度不能解释为固定并发下精确的切换点。

**第三项，固定 8 B 再增加并行资源。** 表 5 采用内联写，保持多条在途，定期回收队列，最后等待余下操作完成。NVSHMEM 3.7.2 每 CTA 256 线程，每次门铃发布 32 条 WQE。从 1 条 QP、1 个 SM、256 个线程扩到 16 条 QP、16 个 SM、4096 个线程，消息率从 25.2 Mmsg/s 升至 250 Mmsg/s（每秒 2.50 亿条消息）。这组数据解释了为何单条耗时较长仍能有高吞吐。多条请求的等待可以重叠，多个生产者还能同时构造请求。代价是更多的队列与 GPU 资源。预印本的具体数字仍待独立复现。

**换一项独立研究，只复核单次问答。** [GPU-Initiated Networking for NCCL，表 III、§V-A、图 4](https://arxiv.org/pdf/2511.15076#page=10) 在 EOS 的两块 H100 上测试 put-with-signal ping-pong，节点配置 8×400 Gb/s 计算网络，NVSHMEM 3.4.5、NCCL 2.28。4～128 B 的 RTT 分别为 IBRC 16.0 μs、IBGDA 24.3 μs、GIN Proxy 18.0 μs、GIN GDAKI 16.7 μs。NVSHMEM 内部是代理较快，GIN 内部则是直接提交较快。选择路径时要比较实际运行时与信号协议。这组数据没有复核前一项研究的吞吐门槛，节点端口数也不能说明一条小消息动用了八条链路。

### 12.6　哪些判断可以带回这次 128 B 写入？

对块 17，先确认网卡是否另读这 128 B。主机测试可能将它内联，本文的基准特意保留源读。若显存直达的吞吐偏低，先用两次单端替换定位方向，再用同一 GPU 任务比较有无暂存的整段耗时。

随后检查槽 3 的复用规则。若只有这一个槽且每发一块就等 B 回执，优先测同一协议下从发起到收到回执的时间。第 12.5 节说明直接提交未必缩短一次问答。若改成许多独立的块和槽，再检查提交率和在途窗口。第 12.4～12.5 节给出了这时直接提交可能获益的证据。这些公开数据没有给出本例 128 B 完整交接的实测值。

要为自己的机器选路径，还缺四项测量。预制请求能节省多少就绪后的等待？改由 CPU 代敲门铃要付出多少代价？采用 CPU 辅助时，把共享索引放在显存或主存有什么差别？这三项分别对应第 13.2 节第二轮的三组配对。第四项是整轮计算能否提前结束，要在第三轮回到真实负载上测。

## 13　如何用最少的源码和测量验证整条路径

准备在自己的机器上回答这四个问题时，先别急着计时。同一段 `put` 可能选到不同后端。先按第 8.3 节确认运行时分派，再沿以下字段核对实际操作。测量和预期不符时，用第 13.3 节的反例区分可能的原因。

### 13.1　沿四组字段确认实际路径

把一次请求拆成四个问题。网卡从哪里取数，写到哪里，谁让它开始执行，谁认出这次交付？下表给出主机和显存两组示例。地址是教学设定，读源码时跟踪地址的来源与去向即可。

| 字段与示例值 | 从哪里开始 | 到哪里停 | 读完应能解释 |
| - | - | - | - |
| A 的源地址 | 第 3.1 节主存 `s.addr = 0x400FC0`，第 7.2 节换用源显存地址 | [用户态 provider 填段](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1152) 与 [GPU 填段](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705) | 哪些字段最终交给 HCA，何时根本没有外部源地址 |
| B 的目标地址 | 主存 `remote_addr = 0x801080`，对称堆例为 `0x90001080` | [RC RADDR](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L888-L896) 和协议 RETH | 为什么 A 能写 B，却无需获知 B 的物理页 |
| 连续就绪末端 102 | [GPU submit](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1652-L1696) | GPU 直接写 UAR，或 [CPU 辅助线程读取进度](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492) | 取号后谁验证连续就绪，最终谁写门铃 |
| 块 17、槽 3、第 1 代 | `wr_id = 17`、立即数 `0x00030001`，或 `ready` 与 `credit` | [本地完成处理](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) 或 B 的等待 | 哪些信息只留在本地，哪一个允许读，哪一个允许覆盖 |

例如查第三行的 `qp->tx_wq.bf`。它是一个指针，先追初始化，再看写入动作。若它指向 UAR，GPU 写到的是设备寄存器。若它指向共享槽，还要找到 CPU 轮询索引并代敲门铃的代码。两次都能追到数字 102，含义只是 A 端这段队列的末端。B 端认出第 1 代要靠第四行的通知。

### 13.2　用三轮对照区分载荷、提交和迭代成本

**先验证数据。** 每轮先做正确性测试，用槽号、代次和分块编号生成确定的字节模式。测试前让双方共享一张从（槽号，代次）到块号的表。A 的 `wr_id = 17` 只留在本地，B 不能从它得知块号。若块号由运行时才决定，另在交付协议里传递它。短至 8 B 时可由双方按约定生成同长度的预期值，无须扩大消息。B 在约定的可读事件后校验所有字节，再归还槽。随机延迟消费，让 A 一度比 B 快，并覆盖跨页、跨 MTU、队列回绕和不足一批的末尾请求。只检查最后一个字节可能漏掉前半段仍属旧一代的错误。若 WC 报错、代次错误或字节不符，先排查正确性，弃用本轮性能结果。

**第一轮，分开测网卡访问和应用搬运。** 固定双机、NIC、端口、CPU 亲和性、路径 MTU 和 CPU 提交。尽量统一非内联、单 SGE、队列深度、在途数和每隔多少条请求报告一次完成（CQ moderation）。测 8 B、128 B、512 B、2 KiB、10 KiB、16 KiB、1 MiB。若用 [perftest](https://github.com/linux-rdma/perftest)，检查版本、编译时 CUDA 支持和两端实际分配的缓冲区。

1. 预先填好缓冲区。B 专门划出已授权、计时期间没有消费者的测试区，允许 A 反复写入。逐次通知、校验和归还槽位已在前面的正确性测试中单独验证。用同样数量的 WRITE，从 A 开始投递计到 A 观察到各条 QP 均已成功完成本轮工作，用总有效字节除以耗时。H2RH 对 D2RH 隔离源读方向，H2RH 对 H2RD 隔离目标写方向，最后用 D2RD 检查两端叠加。这个指标仍包含提交和完成处理，不能直接当作某一端的 PCIe 带宽。
2. 恢复两端 GPU 生产和消费，比较双端暂存与直接 D2RD。按第 11.1 节从 A 生产结束量到 B 消费所需的最后一项数据依赖满足。暂存路径在 B 的流里用紧跟 H2D 的事件标记拷贝完成。消费 kernel 可提前排在它后面，无须 CPU 等事件再提交。直达路径记录第 9.2～9.3 节通知和可见性条件均已满足的时刻。两者都计入 A 端生产后的交接。

**第二轮，保持直接 D2RD，比较提交路径。** 在相同的数据交付要求下比较 CPU verbs、IBRC、IBGDA 直接门铃、可用时的辅助门铃及 GPUNetIO。先用单个发起线程，每发一条就等完成，分开记录发起耗时、含完成等待的总耗时和另测的同协议问答 RTT。再允许多条在途，测稳定吞吐。依次改变窗口、CTA 数、QP 数，每次只变一项，记录逐请求或按批次执行 `quiet` 的区别。若设置联动或发生自动回退，按实际路径和资源报告。跨库差值包含整条路径的变化。

要验证第 7.4～7.5 节，先固定一条 QP、每个 CTA 只用一个通信线程，给同时在途的请求各分一个远端槽。先比较一个和多个 CTA，再固定 CTA 数调整每批最多发布多少条 WQE。若能插桩，分别记录取号到可写、填好到接上连续前缀、等提交锁、等回收的时间，以及实际门铃次数。若减少门铃后吞吐仍无变化，先查生产者是否在等前一段就绪或等旧槽回收。IBRC 对照组另测软件环占用与代理处理率。单凭总耗时无法分辨这几种等待。

接着按第 12.6 节前三问的顺序做配对。硬件或软件不支持时保留空项，不把不同系统的差值算作某个动作的成本。

- **配对一，预制和即时构造。** 固定目的与地址，在支持的平台上比较 CPU 即时提交和 GPU 触发预制 WQE。分别报告准备总成本、复用次数以及从数据就绪到目标可读的时间。这组测量同时改变构造时间和触发者。动态路由另测模板能否覆盖。

- **配对二，谁写门铃。** 让 GPU 生成相同的 WQE，尽量保持相同 SQ、CQ 位置、QP 数量与批大小。只切换直接门铃和 CPU 辅助。若切换时 DBR 位置等也随之变化，就把结果标成两条完整发布路径的差异。

- **配对三，索引放在哪里。** 两组都用 CPU 辅助，比较 `cpu` 与 `cpu_host_memory`。前者让 CPU 经 GDRCopy 读显存，后者让 GPU 发布到主存。记录 CPU 核的忙等时间与索引发布到敲铃的间隔，测得的是 GPU 发布与 CPU 读取的合计差异，不能据此单独给 GDRCopy 的一次读取定价。

**第三轮，整轮计算有没有提前结束？** 先固定同一计算和发送策略，替换第二轮选出的提交路径。再固定提交路径，比较每块就绪即发、按目的地聚齐再发、积累固定数量的小块后成批发送三种策略。

例如，假设 B 运行混合专家模型中的一个子网络（专家）。它要集齐本轮分给它的块才能开始计算。保留真实的路由分布，包括少数专家收到格外多的数据的情况。若块 17 是 B 所缺的最后一块，让其他块更早到达却推迟块 17 的交付，即使平均带宽提高，B 也会更晚开工。分别测计算独跑、通信独跑、两者并行。并行时从迭代开始计到最后一个消费者结束，同时记录各目标第一块和最后一个必需块可读的时刻。将并行时的计算耗时和独跑值对照，检查是否还有 GPU 资源争用。

**统一计时和报告口径。** A、B 跨机器打点，或用 GPU 与 CPU 时间戳相减，都应先校准时钟并估计误差。无法可靠对齐时在同一端计问答 RTT，保留往返口径。用 RTT/2 估单向耗时还需往返近似对称且应答处理时间可忽略。

每轮记录硬件与软件版本、拓扑、GPU/NIC 配对、实际传输后端和门铃处理方式、注册方式、控制缓冲位置、生产与消费协议、CPU 频率与核占用、GPU SM 使用和在途窗口。区分首次注册、热态与闲置后恢复。时延报告中位数（p50）和第 99 百分位（p99），吞吐同时给有效 GB/s、逻辑操作率及可获得的硬件消息计数。

### 13.3　怎样用反例推翻一个初步诊断

例如，怀疑小消息受提交率限制时，先固定每条的有效字节和完成条件。若只扩大 B 的槽位窗口就能提高吞吐，就不能把原来的吞吐上限完全归因于提交者处理不过来。下表用同样的方法，给每个初步判断安排一次能区分原因的对照。

| 现象 | 首先怀疑 | 下一项最有区分力的对照 |
| - | - | - |
| D2RH 与 D2RD 同慢，H2RD 接近主机基准 | 源端 P2P 读受限 | 先核实直连，固定读并发更换 A 的 GPU/NIC 配对，再固定配对改变读并发 |
| 直接门铃提高小包消息率，大包无变化 | 提交率提高，大包已受链路限制 | 逐步增大消息，检查链路利用率、请求率及每秒门铃数 |
| GPU 发起后单条更慢，多条更快 | 单线程填 WQE 和等待成本较高，能靠并发摊薄 | 控制相同完成范围，逐步放大 W，再扫 QP 数 |
| A 收到成功发送 WC，B 偶见半新半旧 | 通知与数据无序、消费可见性或过早复用 | 单 QP、单写路径、每槽一代、明确同步后再启动新 kernel |
| CPU 仍忙但 GPU 确实写 WQE | 辅助门铃或其他运行时线程 | 看 CPU 调用栈，区分解析完整请求、读索引后敲铃与管理事务 |
| 通信基准变快，推理迭代反而慢 | GPU 资源争用或末块延迟 | 对比计算独跑与重叠时长，画每个目标最后一块的到达时间 |

### 13.4　结论的适用边界

规范和 API 说明程序可以依赖的顺序与完成条件。固定版本源码解释其中一条分支怎样注册内存、填字段、发布和观察完成。要确认本机确实选中它，还需要运行时日志、正确性测试和计数器。

这些证据仍不足以还原某次 WQE 在 ConnectX 上的缓存命中、实际 DMA 读笔数、内部鉴权与翻译的微观先后，或特定 GPU 各级缓存的失效时刻。第 12 章的测量只适用于各自报告的条件，不能据此保证另一台机器的速度。

### 13.5　回到开头，B 什么时候能用这 128 B？

回到块 17 写入槽 3 的第 1 代。两端已注册显存，拓扑也支持相应的 P2P 读写，因而网卡可以直接搬运这 128 B。假设第 9.4 节的带信号调用选中 GPU 直接敲门铃的 IBGDA。A 的 GPU 根据源地址查 lkey，再根据目标 PE 与对称指针找到 B 的目标地址和 rkey，填好数据和信号操作的描述符，确认前面没有未就绪的队列位置后直接敲门铃。A 的网卡取数，B 的网卡把数据写进槽 3。

**B 的读取条件**是等待线程通过库的信号等待接口观察到本次 `ready == 1`，再让同一 CTA 的消费线程完成同步。这个信号与本次写入配对，按库契约证明配套数据已交付。A 的阻塞调用返回并同步生产线程，只解决 A 的源区复用。B 全体读完才发回 `credit = 1`，A 观察到它才能向槽 3 写第 2 代。

若实测发现写门铃的是 CPU，回查它读的是完整软件请求还是一个队列索引。这会改变对提交分工的判断。是否显存直达还要查载荷映射，B 能否读取和 A 能否覆盖仍要查交接协议。换一套互连，也要分别取得这三类证据。

## 14　TODO　把同一条 WRITE 迁移到华为 UB 体系

下一步计划让 A 的加速器把块 17 写入 B 的槽 3，并由 B 消费后归还槽位。这里用 WRITE 指这项远端写入任务。华为 UB 的请求格式、授权方法、发布机制及完成保证都要重新核实。下表列出待查项，不预设它们与 ConnectX 对象一一对应。

| 沿用的问题 | 要找的 UB 证据 | 能否定错误类比的最小观察 |
| - | - | - |
| 谁定位队列，谁解释源字节 | 建队列时的上下文、源地址和长度描述、内存段（Segment）的注册与设备库填入的字段 | 改变一个本地段描述，检查哪一处硬件可见字段真实变化 |
| 远端地址和权限从何而来 | A 从 B 导入的信息、网络请求字段、B 的保护与翻译规则 | 保持地址不变，比较授权描述或访问类型的变化 |
| 加速器内存如何供通信引擎访问 | 实际设备、驱动注册与映射 API、可达性和拓扑 | 先验证设备内存可直接作为载荷，再独立验证设备能否访问门铃 |
| 加速器能控制到哪一步 | 请求队列、完成队列、发布机制及 CPU 进度线程 | 区分软件代理、代敲门铃、预制触发和设备动态提交 |
| 完成以后谁能读 | 本地完成、目标通知、设备可见性与内存序规范 | 代次协议下延迟消费、跨队列和回绕测试 |
| 性能收益来自哪里 | 同任务、同计时边界的分层对照 | 分别对照载荷位置、提交者、并发窗口与目标通知，记录随之改变的其他条件 |

下一轮先沿用第 4.1 节的两种消息长度，即 128 B 和 10 KiB，分别查明 UB 实际采用的翻译粒度、分包边界和完成单位，再尝试复现第 9.4 节演示的两代槽位交接。凡是没有规范、源码或设备测量支持的步骤，先标为待验证。

<details>
<summary>全文 Markdown 源码（展开后可整段复制）</summary>

```markdown
# 从主机 RDMA 到 GPU 自主发起通信：追踪一次跨节点 RC WRITE

**研究范围**　Linux · NVIDIA 独立 GPU · PCIe · ConnectX / mlx5 · 双机 InfiniBand 可靠连接（RC）

两台服务器 A 和 B 各有一块 GPU 和一块支持远程直接内存访问（RDMA）的网卡。A 每处理一份输入就产生 32 个单精度数，共 128 B。B 收到一份结果后，用它计算一个分数。两端约定把 B 的接收数组分成若干个槽，每槽能放一份结果。结果和槽都从 0 编号。我们跟踪编号 17 的结果，简称「块 17」。A 刚算完这 128 B，B 也已同意 A 使用槽 3。

站在写程序的人的位置，我们希望说一句「把块 17 写进 B 的槽 3」，然后继续计算。要把这句话变成一段正确的程序，至少要解决三个问题。

1. A 的网卡能否直接读这 128 字节，B 的网卡能否直接把它写进显存？

2. 数据就绪的那个时刻，谁知道目的地，谁有权把这个决定变成网卡能执行的请求？

3. B 的 GPU 看到什么证据后可以读槽 3？A 又要等到什么时候，才能用下一块数据覆盖同一个槽？

**先看整个任务，再进入网卡内部。** 应用决定发什么。通信软件把这次决定写成网卡能执行的指令，称为工作队列元素（WQE），再通过一次称为「敲门铃」的设备写通知网卡。A 的网卡按指令取数，B 的网卡把收到的字节放进槽 3。B 的程序还要知道哪一代数据可以读，读完后把槽还给 A。指令、数据和槽位使用权沿着不同的路径传递。

### 从哪一层进入这次写入

| 读者要做的事 | 本文用什么来解释 | 读到哪里 |
| --- | --- | --- |
| 已经会调 CPU 上的 `ibv_post_send`，想知道其后发生了什么 | 从应用的工作请求追到网卡指令、网络包和完成记录 | 第 1～4 章 |
| 希望网卡直接搬运 GPU 算出的 128 B | 保留 CPU 提交，只改变网卡能访问的内存 | 第 5 章 |
| 希望 GPU 算完就决定发送 | 从 GPU 程序里调用通信库 NVSHMEM 的一行 `put`，换两种库内实现，跟踪谁写指令、谁通知网卡 | 第 6～7 章 |
| 在另一份 GPU 程序里看到不同的通信接口 | 对照应用调用和底层队列操作，判断它与前面哪一步相同 | 第 8 章 |
| 要让 B 读对数据，还要让 A 安全复用槽 3 | 从到达证据一路追到消费回执 | 第 9 章 |
| 要判断更换路径是否值得 | 对齐测量终点、推导上界、核对实验，再列出迁移到另一种互连前要重查的条件 | 第 10～14 章 |

**证据约定**　协议和 API 决定调用者能依赖的行为。固定版本代码解释某条具体路径。实验数字是公开测量，本文未做本机硬件实测。第 11 章给出可验证的预测，第 12 章说明哪些预测已有实验支持。示例地址、页表项和时间算例均为教学设定。以下不推测 ConnectX 未公开的缓存层数、查表时钟周期或每条消息实际发出的 PCIe 包数。

## 1　把载荷位置和提交者分开考察

先做两个相互独立的选择。第一个选择决定**网卡从哪里搬数据**。即使结果来自 GPU，程序也可以先把它复制到主存。第二个选择决定**谁把指令交给网卡**。即使网卡可以直接读显存，仍然可以由 CPU 下指令。反过来，只看到 GPU 在调用通信函数，也无法知道最后是谁通知网卡。

为了给后面的比较找一个起点，第 2～4 章暂时让 CPU 生产和消费相同的 128 B。先在这条熟悉的路径上弄清数据地址、队列地址和完成事件各有什么用。第 5 章再恢复两端的 GPU 计算，在同一个 GPU 任务内比较有无主机暂存区。

### 1.1　两端载荷的位置

A 的程序指定源地址、长度和 B 的目标地址，B 不必为普通 RDMA WRITE 逐条提供接收数据的缓冲区描述。两端事先约定好可写范围。下面采用非内联方式，即网卡指令里只记录源数据在哪里，网卡另行去读那 128 B。

本文把执行 RDMA 的网络适配器称为 HCA，泛称网卡（NIC）。H 表示主存，D 表示显存，R 表示跨节点。读表时看名称的首尾两个字母，例如 H2RD 表示从 A 的主存读，跨网后写入 B 的显存。P2P 在这里指一台机器内网卡与 GPU 之间的直接设备访问。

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

把这四个动作分给不同的执行者，得到下面几条路径。先只看分工。表中「代理」指持续检查请求或进度、替 GPU 做一部分工作的 CPU 线程。CPU 提交时，实际编码 WQE 的通常是应用进程中的用户态设备库，后文称为 provider。

| A 端的分工 | 谁决定目标和时机 | 谁生成 WQE | 谁通知网卡 | 谁观察发送完成 |
| --- | --- | --- | --- | --- |
| CPU 直接提交（第 3、5 章） | CPU 组织发送，必要时等 GPU 算完 | CPU | CPU | CPU |
| GPU 触发预制请求（6.2） | CPU 预定目标，GPU 决定触发时机 | CPU | GPU | 取决于预制的回收安排 |
| GPU 交出完整请求（6.3） | GPU | CPU 代理经 provider | CPU | CPU，再按需回复 GPU |
| GPU 直接操作网卡（7.1～7.5） | GPU | GPU | GPU | GPU |
| GPU 只请 CPU 代敲门铃（7.6） | GPU | GPU | CPU | GPU |

最后三行中的 GPU 程序可以写出完全相同的一次调用。判断实际分工，最有用的一条证据是 CPU 线程正在读什么。要是它读到「从哪里取 128 B，写往谁的哪个槽」，它还得组织这条写入。要是它只读到「这条队列可以向前推进两个位置」，网卡需要的指令已经有人填好了。

### 1.3　用 128 B 追地址，用 10 KiB 区分页和包

**小例子**　在主存基准中，A 从已注册的源内存区域（MR）的 `0x400FC0` 起取 128 B，写到 B 目标 MR 的 `0x801080`，这里约定它是槽 3 的起点。两端按 4 KiB 的页翻译，下列地址只用于主存算例。A 的 MR 起点 `0x400000`，B 的 MR 起点 `0x800000`，各长 64 KiB。B 的接收数组从 MR 内偏移 `0xF00` 开始。槽 3 之前有三个槽，故它的起点是 `0x800000 + 0xF00 + 3 × 128 = 0x801080`。

这次读取的起点距 4 KiB 边界只剩 64 B，B 这次写不跨页。设路径的最大传输单元（MTU）为 4096 B，用它决定这次 WRITE 的载荷如何分包。先让 WQE 只描述源数据的位置，网卡从发送队列取 WQE，再另读源数据。暂时不用内联载荷（inline）或整条 WQE 推送（BlueFlame），并为每条请求显式要求成功完成记录。第 3.3 节再分别打开这两个选项。

**大例子**　这是另一次独立测试，预留足够大的可写范围。只把长度改成 10 KiB，保持两端起点、MTU 和单个源描述不变。第 2.3 节算要覆盖几页，第 3.1 节算需要多大的 WQE，第 4.1 节把页数、WQE 数、网络包数和成功完成数并排核对。

## 2　H2RH 的准备工作，先建立三套寻址关系

块 17 要从 A 主存的 `0x400FC0` 写到 B 主存的 `0x801080`。即使两个进程都知道这对地址，A 的 CPU 仍得知道往哪里通知网卡，网卡也得知道去哪里取指令。因而第一次投递之前要建立三套寻址关系。

- **门铃**让 CPU 找到网卡上接收通知的设备寄存器。
- **队列**让网卡找到存放指令和完成记录的内存。
- **载荷**让两端网卡分别在授权范围内找到源字节和目标字节。

这些关系可以在多次投递中复用。准备完成时，还没有搬运块 17 的任何字节。

### 2.1　队列、数据、门铃由谁看见

在用户态 verbs 接口下，A、B 的进程各自打开本机设备，得到设备上下文（context），后续操作通过它选用相应的用户态 provider。进程分配保护域（PD），再创建完成队列（CQ）和可靠连接队列对（QP）。同一端参与本次访问的 QP 和内存区域（MR）属于同一 PD，网卡据此检查这条队列能否使用这块内存。

一个 QP 有发送队列（SQ）和接收队列（RQ）。应用通过工作请求（WR）描述一次操作，provider 将它编码为网卡可执行的 WQE。A 用 SQ 提交 WRITE，网卡把要求报告的完成记录写入关联的 CQ。多个队列可以共享 CQ。普通单边 WRITE 自带目标地址，B 无须从 RQ 取一个接收请求来指定目的缓冲区。

A 要选中 B 的槽 3，还需要两类彼此独立的信息。

1. **送给哪个 QP。** 两端通过连接管理器或另一路控制消息协调 QP 编号（QPN）、起始包序号（PSN）、传输路径及其最大传输单元（MTU）等参数。软件让 QP 从复位（RESET）经初始化（INIT）进入可接收（RTR）、可发送（RTS）状态。此后 A 选用本地 RC QP 时，网卡可从该 QP 的设备上下文取得对端 QPN。
2. **在该端允许写哪里。** B 注册允许远端写的目标 MR，把起始地址、远端访问键（rkey）、可用长度和槽位规则交给 A。由此 A 得知槽 3 的起点是 `0x801080`。A 也要注册自己的源 MR，取得本地访问键（lkey），供本机网卡读取源数据。

以 Linux 上的 mlx5 为例，provider 在用户进程内准备队列，内核驱动把设备所需的寻址信息配置给网卡。下表中的「队列上下文」指网卡为一条队列保留的状态，区别于进程打开设备时得到的 context。网卡直接访问内存的操作称为 DMA。

CPU 通知网卡时，访问方向反过来。内存映射 I/O（MMIO）把设备寄存器映射到 CPU 能寻址的区域。CPU 向这个区域写入，事务会被送到设备。下表 UAR 中的门铃就用这种方式。

| 资源 | 用户态怎样访问 | HCA 怎样访问 | 谁预先建立关联 |
| - | - | - | - |
| SQ 环、CQ 环 | provider 用普通指针写 SQ、读 CQ | HCA 依据各自队列上下文中的地址、大小和索引读 SQ、写 CQ | provider 分配，内核驱动登记并创建硬件队列 |
| 门铃记录（Doorbell Record，DBR） | provider 更新普通内存中的队列进度字段 | 相应的 QP 或 CQ 上下文保存该记录的 DMA 地址 | provider 分配，内核网卡驱动单独建立映射 |
| 用户访问区（UAR）中的门铃寄存器 | CPU 向映射到进程的设备地址写入 | 网卡接收 MMIO 写事务 | 内核授权，provider 映射设备页 |
| 源和目的 MR | 应用指针或通信库中的地址和句柄 | 由本机 key、访问地址、PD、权限及翻译信息解释 | 内存注册，随后交换目标描述 |
| 请求标识 `wr_id` 的对应表 | provider 保存应用给 WR 指定的标识 | HCA 无须读该表，完成记录提供查表所需的队列信息 | provider 投递时保存，处理完成时查回 |

图中只画 A 端。CPU 写 SQ 和 DBR 时写的是主存，写用户访问区（UAR）中的门铃时，发出的是到网卡的 MMIO 写。反过来，HCA 访问队列和载荷时都在访问内存，区别在于它依据什么找到相应的内存。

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

**还没取到 WQE，网卡怎样知道去哪里取它？** 创建用户 QP 时，内核驱动 `mlx5_ib` 把队列缓冲区的页地址数组（PAS）、页偏移、队列尺寸和 DBR 地址等放入设备创建命令。假设门铃已经通知 A 的 HCA 有新工作。HCA 用本地 QPN 选中 QP，结合 SQ 布局和当前消费位置，算出下一个 WQE 在队列内的偏移，再按建队时提供的页信息定位 DMA 地址。即使队列各页物理上不连续，HCA 也能取到这条指令。稍后访问源载荷时才会用到指令里的 lkey。写完成记录时，HCA 另用 CQ 自己的寻址上下文。

这条建队路径以 rdma-core v56.0 和 Linux v6.12 为例。第 2.2 节另用 Linux v6.14 说明 MR 注册，两组代码分别解释建队和注册。可核验 [UAR 映射](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5.c#L2179-L2205)、[用户 QP 地址传递](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L2650-L2661)、Linux 的 [QP 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/qp.c#L990-L1048)、[CQ 页地址](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/cq.c#L753-L794) 和 [DBR 映射](https://github.com/torvalds/linux/blob/v6.12/drivers/infiniband/hw/mlx5/doorbell.c#L48-L84)。用户态 verbs 的稳态提交通常不需要每条 WR 再陷入内核。

### 2.2　MR 注册究竟准备了什么

A 的 CPU 能用进程指针读出 `0x400FC0` 处的 128 B。另一个进程也可能有同样的指针值，却指向不同的物理页。A 的 HCA 将来只收到一条源描述 `{addr = 0x400FC0, length = 128, lkey = 0x123456AB}`，它怎样判断要读谁的哪两页？

应用先把源区间连同 PD 和访问权限交给 `ibv_reg_mr`。注册成功后，应用得到一个 `ibv_mr` 对象，从中读出 lkey。这里假设返回值为 `0x123456AB`。凭这个键和请求地址，HCA 可以检查访问并找到数据。注册只建立访问条件，应用仍须保证数据已经写好。

具体到普通主存、提前注册、非内联、mlx5 直接页翻译这条路径，内核和设备要衔接以下三步。

| 问题 | 预先准备的状态 | 这一步单独做完还缺什么 |
| - | - | - |
| CPU 指针背后的页能否一直供设备使用 | 内核取得并固定这段进程内存背后的页 | HCA 可用于 DMA 的地址 |
| HCA 发起总线事务时该填什么地址 | Linux DMA 子系统为该设备取得 DMA 地址段，按平台需要建立 I/O 内存管理单元（IOMMU）的地址映射 | 怎样把 WR 中的地址换成 DMA 地址，如何限制访问 |
| HCA 怎样从请求找到这些地址并检查权限 | 设备保存内存键（MKey）对应的上下文与翻译条目，包括 PD、范围、操作权限、页大小和页地址信息 | 业务数据何时就绪仍由应用同步 |

#### 2.2.1　同一个 mlx5 名字，谁在用户态，谁在内核态？

`ibv_reg_mr` 是应用看到的入口。rdma-core 里的 mlx5 provider 在应用进程中运行，Linux 里的 `mlx5_ib` 和 `mlx5_core` 属于内核驱动。注册要固定用户页和配置设备，调用会从用户态进入内核。以后每次投递时，provider 可以直接使用已经建好的资源。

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

按注册调用的先后，四处源码分别对应图中的跨层交接。

1. [rdma-core 的 mlx5_reg_mr](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/verbs.c#L630-L650) 在应用进程内运行。它准备用户态 MR 对象，调用 `ibv_cmd_reg_mr`，把用户区间起点和 HCA 使用的 MR 起点等参数传入内核。普通注册时这里的两个起点都取 `0x400000`。第 3 章里写 SQ、敲门铃的也是这个用户态 provider。

2. [内核 uverbs 的分派](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/uverbs_cmd.c#L700-L741) 从 PD 找到对应的 RDMA 设备，再调 `pd->device->ops.reg_user_mr`。这里的 `ops` 是内核设备操作表。第 3 章投递时另有一张用户态函数表。

3. [内核 mlx5_ib 的 mlx5_ib_reg_user_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1519-L1544) 在普通预注册分支调用 `ib_umem_get` 准备这些页，再调用 `create_real_mr` 配置设备的 MR。这里执行的是内核态注册逻辑。

4. [内核 mlx5_core 的创建命令](https://github.com/torvalds/linux/blob/v6.14/drivers/net/ethernet/mellanox/mlx5/core/mr.c#L39-L56) 展示了新建 MKey 时内核和网卡之间的分工。若复用缓存的对象，执行的是相应的更新路径。真正执行后续业务 WQE 的是 HCA 硬件。

#### 2.2.2　「针对这块 HCA 做 DMA 映射」究竟做了什么？

第 2.2.1 节中，`mlx5_ib` 调用 `ib_umem_get` 处理 A 从 `0x400000` 开始的 64 KiB 主存区间。页大小为 4 KiB，先取前两页。假设 IOMMU 启用了地址翻译，设备直接读这块内存，无须中转。表中每行的进程虚拟地址（VA）、主机物理地址（PA）和设备 DMA 地址都指向同一页的开头。第 5 章讨论 GPU 对等访问时，会重新检查这里的平台假设。

| MR 中的位置 | 进程 CPU VA 页首 | 主机物理页首 PA | 这块 HCA 可用的 DMA 页首 |
| - | - | - | - |
| 第 0 页 | `0x00400000` | `0x31200000` | `0x90000000` |
| 第 1 页 | `0x00401000` | `0x78A00000` | `0xB2000000` |

**第一步，固定页。** 内核沿当前进程的地址空间取得这些页并持有必要的引用。CPU 虚拟地址连续，物理页可以相距很远。固定页是为了让设备在约定的有效期内能持续访问这些物理页。它不会把两页拼成连续物理内存，也不会把 CPU 页表交给网卡。

**第二步，为指定设备取得 DMA 地址。** Linux 把页组织成散布/聚集表，交给 DMA 映射接口。这个调用同时有「哪些内存」和「哪个设备来访问」两个输入。内核根据该设备的 DMA 寻址能力、总线路由和所绑定的 IOMMU 翻译域，返回它可以使用的地址段。若需要 IOMMU 翻译，在本例中就要让该设备发出的 `0x90000000` 对应 PA `0x31200000`，`0xB2000000` 对应 PA `0x78A00000`。

为什么强调「这块」？换一块 HCA，设备可能处在另一个 IOMMU 域中。同一物理页可以获得另一组 DMA 地址，同一个 DMA 数值也可能指向不同物理页。两块设备也可能共享域而获得相同数值。结论是映射结果有设备适用范围，不能仅凭数值相同就跨设备复用。映射按设备及其翻译环境生效，并不要求每个 MR 都建一个独立的 IOMMU 域。

如果平台使用直接 DMA 或恒等映射，DMA 地址可能与 PA 数值相同，Linux 仍通过相应接口取得可用地址，并不一定新增 IOMMU 页表项。映射建立阶段准备的是地址关系，本例没有拷贝这 128 B 业务数据。

[Linux v6.14 的 ib_umem_get](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem.c#L209-L244) 先调用 `pin_user_pages_fast`，再组织页列表，最后调用 `ib_dma_map_sgtable_attrs(device, …)`。这里的 `device` 就是「针对谁」。接口把 DMA 地址和长度记录到散布/聚集表里，映射后的段数不一定等于原始物理页数。[Linux DMA API 的 X、Y、Z 地址示例](https://docs.kernel.org/core-api/dma-api-howto.html)解释了这三类地址。

#### 2.2.3　既然有了 DMA 地址，为什么还需要 MPT 和 MTT？

DMA 映射完成后，内核拿到了前两页的 DMA 地址。应用将来交给网卡的却是 lkey 和 `0x400FC0`，并没有给它第一字节的 DMA 地址 `0x90000FC0`。内核还得把这两组地址的对应关系和访问限制配置给网卡。这就是第 2.2.1 节里 `create_real_mr` 要解决的问题。

在 Mellanox 编程手册的模型中，**内存保护表（Memory Protection Table，MPT）**保存 MKey 上下文。HCA 用 key 选中其中一项，检查该项是否有效、是否允许本次访问，再按项内的翻译参数解释地址。这里的 MKey Context 就是被选中的那项状态。在直接页模式下，**内存翻译表（Memory Translation Table，MTT）**为这个区域逐页提供 DMA 地址。

假设 A 的源 MR 和发送 QP 都属于本机编号为 7 的 PD。对示例 key `0x123456AB`，先把 `0x123456` 看作选表项的索引，把 `0xAB` 看作表项要求的匹配值（variant）。

| 设备可用的逻辑状态 | 本例 A 端的简化值 | HCA 用它回答的问题 |
| - | - | - |
| MPT 中索引 `0x123456` 处的上下文 | 有效，variant 为 `0xAB`，PD 为 7，允许本地读 | 当前 key 和使用它的 QP 能否发起此类访问 |
| 同一上下文中的区间 | MR 起点 `0x400000`，长度 `0x10000` | 请求是否越界，区间内偏移多少 |
| 同一上下文中的翻译参数 | 直接页模式，页大小 4096 B，关联本 MR 的一段翻译条目 | 按多大的粒度拆分偏移，到哪里取翻译信息 |
| 关联的 MTT 第 0 项和第 1 项 | 页首 DMA 地址分别是 `0x90000000`、`0xB2000000` | 对这两页分别发往哪个 DMA 地址 |

这是教学模型，省略了条目标志和设备内部布局。Linux [create_real_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1415-L1458) 展示了直接创建和复用后更新两条路径。更新时，[mlx5_ib 准备 MTT 条目](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/umr.c#L716-L740) 用的是 `rdma_block_iter_dma_address` 返回的地址并附加有效标志。这一行把上一步 Linux DMA 映射的输出，接到了本步 HCA 翻译信息的输入。

#### 2.2.4　MKey 怎么拆？为什么有了索引还要低 8 位？

上例使用 mlx5 的 32 位普通内存键。第 31～8 位共 24 位给出索引（index），第 7～0 位共 8 位给出匹配值（variant）。手册图中也把低 8 位称为 key。下式中 K 表示完整的 32 位值。

~~~text
完整 key K = 0x123456AB
索引     i = K >> 8   = 0x123456
匹配值   v = K & 0xff = 0xAB
~~~

高 24 位让 HCA 找到候选上下文。低 8 位让它区分同一索引配不同匹配值的情况。假设此时上下文接受的值是 `0xAB`，而某条请求携带 `0x123456AC`。它仍然选中索引 `0x123456`，但低位不符，不能作为这条普通 MR 的有效 key 通过检查。即使匹配，仍要检查对象状态、PD、访问类型和地址范围。

这可以帮助识别某些旧引用。例如同一索引后来关联了不同匹配值时，旧 key 就无法匹配。低位只有 256 种取值，会重复。不能保证每次重新注册都会改变，不能把它当作永不回绕的 MR 版本号、密码、权限位或页号。

在 Linux v6.14 的一条新建路径中，`mlx5_ib` [取设备计数器的低 8 位并设置 mkey_7_0](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L90-L108)，硬件提供对象索引，`mlx5_core` [把索引左移 8 位](https://github.com/torvalds/linux/blob/v6.14/include/linux/mlx5/driver.h#L1113-L1121)后与低位合并。应用使用注册返回的完整值，无须自己拼装。位域依据见 [Mellanox 设备编程参考手册（PRM） 第 54～55 页，图 5、图 6](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=54) 和[第 60 页的上下文定义](https://network.nvidia.com/files/doc-2020/ethernet-adapters-programming-manual.pdf#page=60)。其他厂商的 verbs 实现可以有不同编码。

还要分清两个容易混淆的「同一个」。[mlx5_ib 对普通 MR 的赋值](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1088-L1097)可以让**同一块 MR** 的 lkey 和 rkey 数值相同。**一次跨机 WRITE** 用的却是 A 源 MR 的 lkey 和 B 目标 MR 的 rkey，两者分别在各自 HCA 解释。A 的 lkey 不过网。B 的 rkey 由 B 交给 A，再由 A 放进请求发回 B。

回到第 2.2 节开头的同址问题。两个进程可以都把 `0x400FC0` 放进源描述。假定各自独立注册、使用不同 PD，HCA 通过各自的 lkey 选到不同 MR 上下文，再用各自 QP 的 PD 等条件检查访问。即使 VA 数值相同，两个上下文也可以把它翻译到不同的页。若两者有意共享底层页，则可能抵达同一处。HCA 无须从这个 VA 反推出进程号。

#### 2.2.5　注册结束后，第一笔访问如何走到同一个物理字节？

假设 A 在注册完成后投递了这条非内联 WRITE。取第一字节时，HCA 用 `0x123456AB` 选定源 MR 并检查请求，算出 `0x400FC0 − 0x400000 = 0xFC0`。该偏移落在第 0 页，因此要在第 0 项的 DMA 页首上加 `0xFC0`。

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

CPU 通过进程页表找到物理字节。HCA 先在网卡内求出 DMA 地址，再由平台按设备所属的域翻译。两路汇合在同一物理地址。

~~~text
CPU 页表(0x400FC0)                             = 0x31200FC0
HCA 翻译(0x123456AB, 0x400FC0)                = 0x90000FC0
IOMMU 在该设备所属域中的翻译(0x90000FC0)        = 0x31200FC0
~~~

若通过 `ibv_reg_mr_iova` 把同一块内存的 HCA 起点改成 `0x600000`，第一次取数的 WQE 地址就要改为 `0x600FC0`，CPU 仍用 `0x400FC0`。这能验证网卡按 MR 规则解释地址。下文的主存算例恢复默认注册方式。见 [verbs 对 hca_va 的约定](https://man7.org/linux/man-pages/man3/ibv_reg_mr.3.html)。

**MPT 和 MTT 是否每次都要依次从主存读一遍？** 这两张表分别提供保护上下文和页翻译信息。上图给出逻辑依赖，不能从图中数出 PCIe 访问次数。设备可能已有上下文或翻译条目的缓存副本，一次取回也可能覆盖多个条目。即使跨页需要两个翻译结果，也不能推出有两次独立的主存读。若启用了 IOMMU，它还有自己的地址翻译及缓存。最终读取业务载荷又是另一类访问。[NSDI 2023 的 RNIC 微架构研究](https://users.cs.duke.edu/~alvy/papers/NSDI23-Husky.pdf#page=5)报告了 ConnectX 的 MTT 缓存失效观测。具体型号对这条请求产生了多少读事务，不能由公开结构体单独确定。

**把同样的检查放到两端。** A 的普通源 MR 默认允许本地读。B 则要允许远端写，目标 MR 通常设置 `IBV_ACCESS_LOCAL_WRITE | IBV_ACCESS_REMOTE_WRITE`，响应 QP 也须允许远端写。两机的 PD 互相独立，B 在本机核对响应 QP 和目标 MR 所属的 PD，无须比较 A 和 B 的 PD 编号。下面假设注册和映射持续有效，分别算出 128 B 涉及的全部地址。

### 2.3　手算一次跨页翻译

对任一端，令 V 为 HCA 使用的 MR 起点，L 为 MR 长度，x 为请求起点，n 为请求字节数。先检查 x ≥ V、n ≤ L、x − V ≤ L − n。按此顺序检查可避免直接计算 x + n 造成溢出。两端均取 L = 65536、n = 128，翻译粒度 P = 4096，单位均为字节。请求起点在 MR 内的偏移 d = x − V 分别为

- A 端 `0x400FC0 − 0x400000 = 0xFC0 = 4032`。
- B 端 `0x801080 − 0x800000 = 0x1080 = 4224`。

两端 V 均按页对齐。令 `page_dma[j]` 为本端 MR 第 j 页的 DMA 页首，页号从 0 开始。对请求中的第 i 个字节（0 ≤ i < n），用商取页号，余数取页内偏移。

~~~text
j      = floor((d + i) / P)
offset = (d + i) mod P
DMA(i) = page_dma[j] + offset
~~~

A 起点距页末边界还剩 4096 − 4032 = 64 B，余下 64 B 从下一页开头取。B 的偏移 4224 = 4096 + 128，整段都落在第 1 页。假设 B 的这页 DMA 页首为 `0xD0000000`。

| 所在端 | MR 内偏移 | 假设的页首 DMA 地址 | 本次访问 |
| - | - | - | - |
| A 第 0 页 | `0xFC0…0xFFF` | `0x90000000` | 从 `0x90000FC0` 读前 64 B |
| A 第 1 页 | `0x1000…0x103F` | `0xB2000000` | 从 `0xB2000000` 读后 64 B |
| B 第 1 页 | `0x1080…0x10FF` | `0xD0000000` | 从 `0xD0000080` 写 128 B |

A 的两个 DMA 区间不连续，B 仍然只看到一段有序的 128 B。A 无须知道 B 的 DMA 页首，B 也无须知道 A 从两页取数。这个逐字节公式只描述地址关系。硬件可以合并连续段、流水翻译和预取。若 V 不对齐，还需在计算页号和页内偏移时计入 V 在第一页内的偏移。

**同一起点改读 10 KiB。** A 从页内偏移 4032 开始，四页依次取 64、4096、4096、1984 B。B 从页内偏移 128 开始，三页依次放 3968、4096、2176 B。两端各自合计都是 10240 B。这里数的是触及的翻译页，连续的 DMA 地址可能合并访问，页数不能直接用来数总线事务。

I/O 虚拟地址（IOVA）在这里有两种用法。`ibv_reg_mr_iova` 指定的起点 V 属于 **MR 地址**，在上式中用来求出 d。IOMMU 文献说的 IOVA 则可能指上式输出的**设备 DMA 地址**。下文用这两个全称区分翻译的输入与输出。

至此，第 2 章开头的三类地址都有了出处。CPU 从 UAR 映射找到门铃，HCA 从各自的队列上下文找到 SQ 和 CQ，两端 HCA 再各自用本机的 MR 规则定位载荷。

## 3　H2RH 的热路径，从一段 C 代码到网卡拿到数据

现在让 A 的 CPU 提交块 17。沿用第 1.3 节的 128 B、单个源描述、普通门铃、非内联和成功完成报告。A 的 CPU 先写队列、发通知，A 的 HCA 再读队列、取载荷。第 3.3 节暂时改变 WQE 和载荷的传递方式，比较完再回到这条路径。

### 3.1　WR 怎样变成 WQE

假设 B 已允许 A 本轮使用槽 3，A 的 CPU 已填好源区。如果另一个 CPU 线程生产数据，应先用锁、原子发布与获取等应用同步把所有权交给提交线程。provider 在投递时使用的内存屏障无法修复两个应用线程之间的数据竞争。

这次调用需要第 2 章准备好的三个对象或参数。`qp` 是 A 上已进入 RTS 状态、连到 B 的 RC QP，`src_mr` 是 A 的源 MR，`src_mr->lkey` 为 `0x123456AB`。`peer_rkey` 是 B 交给 A 的目标 MR 的 rkey，A 无法从地址算出它。

应用先用散布/聚集元素（SGE）`s` 描述本地源区，再用发送工作请求（WR）`w` 指定操作、源描述列表和目标位置。`sg_list` 指向按顺序取数的 SGE 数组，本例只有一个元素。`IBV_SEND_SIGNALED` 要求这条请求成功时也生成完成记录。

~~~c
// 单条请求，使用默认 MR 基址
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

`ibv_post_send` 的第二个参数指向 WR 链表的首项。这里其余成员已零初始化，`w.next` 为空，只投一条。`bad` 初值为空，传入它的地址是为了让接口在投递失败时指出第一条失败的 WR。返回值 `rc` 反映投递结果，第 3.2 节说明成功返回后哪些对象可以复用。

调用经过设备 context 的用户态函数表，进入 rdma-core v56.0 的 mlx5 provider。CPU 现在要把软件描述写成 HCA 能解码的 WQE。普通 RC 路径取得必要的队列锁，检查 SQ 剩余空间、操作和 SGE 限制，保存软件关联，通常直接在 SQ 空位按设备字节序写入以下三段。A 的 provider 无法替 B 确认其 rkey 是否仍有效。

这条 SQ 以 64 B 的 WQE 基本块（WQEBB）分配空间。假设初始 SQ 为空，下一个可写基本块的索引为 0。控制段中的 DS 字段按 16 B 计量有效长度，本例三段各占 16 B，所以 DS = 3。

| WQE 相对字节偏移 | 段 | 128 B 例子中的内容 |
| - | - | - |
| 0～15 | 控制段 CTRL | A 的本地 QPN、WQE 索引 0、WRITE 操作码、完成控制、DS = 3 |
| 16～31 | 远端地址段 RADDR | `0x801080`、B 的 rkey、保留位 |
| 32～47 | 数据段 DATA | 长度 128、A 的 lkey `0x123456AB`、源地址 `0x400FC0` |
| 48～63 | 该基本块剩余空间 | 不属于这三个有效段，也不存放本次 128 B 载荷 |

48 B 有效描述占用第 0 块，provider 将下一个可写基本块的索引推进到 1。把长度改成 10 KiB，只要仍用一条非内联 SGE，就只需改变 DATA 中的长度，WQE 仍占一个基本块。

还有两个编号要留在 A 本地。`wr_id = 17` 是应用借用数据块号给请求起的标识，provider 把它存到软件关联表中，供第 4.3 节处理完成时查回。B 无法据此获知块号或槽号。CTRL 中的 QPN 标识 A 的本地队列，发往 B 的包头使用连接状态里的对端 QPN。

[verbs 入口](https://github.com/linux-rdma/rdma-core/blob/v56.0/libibverbs/verbs.h#L3382-L3386) · [段布局](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/mlx5dv.h#L1255-L1323) · [RC 操作分支](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L896) · [数据段、wrid 与索引推进](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1177)

### 3.2　已经写进 SQ，为什么还要发布

SQ 是会回绕的有界环。provider 作为生产者，要取得互不重叠且可复用的位置，写完内容，保证 HCA 能按要求看到描述符和先前准备好的数据，再通知 HCA 执行。这一步称为发布。HCA 作为消费者用完相应位置、软件确认可以回收之后，生产者才能在下一圈覆写。刚才索引从 0 变到 1，只说明 provider 已经为这条 WQE 分配并填好了空间。

**若两个 CPU 线程同时向一个 QP 发送呢？** 设甲刚填完远端地址，源地址还没写，乙已准备好下一条请求。若乙能直接把整段队列交给网卡，网卡就可能读到甲的半条指令。rdma-core v56.0 的普通 mlx5 共享 SQ 路径把这段工作串行化。甲[先拿 SQ 锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L804-L833)，填好本批 WQE，调用下方的 `post_send_db`，[返回后才解锁](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1147-L1156)。乙得等甲交完这批工作才能进来。下文的共享门铃锁另有用途，它保护的是多个写入者可能共用的 MMIO 区域。

这条 CPU 路径用 SQ 锁把多个生产者的填入和通知串行化。第 6.3 节会让多个生产者并行填写，由消费者检查就绪标记。第 7.4 节则让生产者自己确认哪些工作已经连续填好。

锁内的发布函数是 [post_send_db](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L754-L801)。本例只有一条 WQE，走普通门铃分支。伪代码同时保留第 3.3 节要比较的 BlueFlame 分支。

~~~text
完成本批 WQE 与软件记账
udma_to_device_barrier()
把下一个 WQEBB 索引的低 16 位转成大端 32 位，写入发送 DBR
进入 MMIO 写合并区间，必要时获取共享门铃锁
若满足 BlueFlame 条件，向 UAR 推送对齐后的 WQE
否则从 WQE 控制段开头取 8 字节，写入 UAR
排出本 CPU 的 MMIO 写合并缓冲，再结束受保护区间
~~~

- **先记进度。** 发送 DBR 位于主存。本例下一个基本块索引为 1，因此写入的数值为 1。网卡可按实现用这项记录恢复或核对进度。记录的低 16 位会回绕，软件还维护其他计数。DBR 中没有 128 B 载荷。

- **再通知设备。** 普通门铃把控制段开头的 8 字节写到 UAR，让 HCA 得知有新工作。在本例中，控制段里有本地 QPN 和这条 WQE 的起点索引 0，DBR 记的是下一个空位 1。两处数值分别回答「从哪里开始」和「已经写到哪里」。一次门铃可以通知多条 WQE。这样网卡无须不断扫描所有主存队列，避免为空闲队列消耗访存和调度资源。

- **保证设备按所需顺序观察写入。** `udma_to_device_barrier()` 约束此前的内存写与后续进度发布的顺序，否则 HCA 可能收到新通知却读到上一轮的地址。CPU 还可能暂存并合并发往设备的 MMIO 写。多个 CPU 共用这样的门铃映射时，仅释放普通内存里的锁，前一个核的 MMIO 写仍可能滞留。因此 provider 按架构要求在退出受保护区间前排出这些写。尤其在 AArch64 上，不能仅凭 C 语句的先后推断设备观察顺序。

**返回应用时，`rc` 说明了什么？** 单条调用返回 0 表示投递成功。临时的 `w` 和 `s` 此时可复用，非内联 WQE 引用的源区却仍可能被 HCA 读取，必须保留。如果一次提交 WR 链表，返回非零时可能已有一部分成功，`bad` 指出第一条失败的 WR，它及后续项都未提交。已成功投递的部分仍须跟踪完成。

### 3.3　两种独立的优化，有四种组合

同样由 CPU 向 B 的槽 3 提交 128 B，网卡可能需要从主存读两类内容。**内联（inline）**改变载荷放在哪里，CPU 将字节复制进 WQE，HCA 无须另读源区。**BlueFlame** 改变 WQE 怎样送达，CPU 通过 MMIO 将对齐后的 WQE 推给 HCA，后者可省去从 SQ 取描述符的读。两项选择可以分别考虑。实际能否采用某一组合，取决于 QP 能力、长度、门铃映射和 provider 策略。

| 组合 | 网卡如何拿 WQE | 是否另读原始源区 | 移到提交者身上的工作 |
| - | - | - | - |
| 普通门铃、非 inline | 从队列取 | 是 | 填地址和 key |
| 普通门铃、inline | 从队列取，内含数据 | 否 | 复制数据到更长的 WQE |
| BlueFlame、非 inline | 经 MMIO 收到推送的描述符 | 是 | 把描述符推入设备 |
| BlueFlame、inline | 经 MMIO 同时得到描述符和数据 | 否 | 复制载荷并推送更长的描述符 |

由于提交过程中已经复制了载荷，采用 inline 时，[verbs 契约](https://man7.org/linux/man-pages/man3/ibv_post_send.3.html)允许提交返回后复用原始源区，不检查该源 SGE 的 lkey。单独启用 BlueFlame 时，WQE 仍通过地址引用源数据，原始源区必须继续保留。所有组合都要接受 B 的 rkey 检查。因此即使消息长度同为 128 B，两个测试也可能分别在测 CPU 拷贝和网卡取数。第 12.1 节会用一组跨过 inline 阈值的测量检验这个区别。

下面恢复第 1.3 节的普通门铃、非内联组合。此时两类读取都要发生。

### 3.4　HCA 取请求和取载荷是两次不同的寻址

**取指令。** A 的 HCA 收到普通门铃后，按本地 QPN 选中队列。本例从空队列起步，待消费的是 SQ 第 0 个基本块。HCA 用建队时保存的页信息定位这块内存。若尚未预取，典型实现会发出 PCIe 内存读请求（Memory Read），从主机收到带数据的读响应（Completion）。

**取载荷。** HCA 解码 CTRL、RADDR、DATA 后，才知道要用 `0x123456AB` 从 `0x400FC0` 开始读 128 B。按第 2.3 节的本地保护和翻译规则，前 64 B 从 DMA 地址 `0x90000FC0` 开始取，后 64 B 从 `0xB2000000` 开始取。两段按源顺序组成同一条 WRITE 的载荷。这里区分的是两种寻址，实际 PCIe 事务数还取决于预取和拆分等因素。

PCIe 读需要请求和响应往返，称为非投递式（non-posted）事务。一次读的响应可以拆成多个 Completion，多笔独立读也可以同时在途。B 的网卡向内存发出的普通 PCIe 内存写（Memory Write）则是投递式（posted）事务，载荷随写请求走，没有逐笔返回的同类事务层完成包。读和写对往返时间的敏感度因此不同，这也是后面比较显存读写开销时要考虑的因素。

接下来还会出现另外两种「完成」。**PCIe Completion** 回应总线读，**RC 确认（ACK）**由 B 的网卡沿网络发回 A，报告可靠传输进度，**完成队列元素（CQE）**由设备写入本机 CQ，供本地软件读取。

## 4　跨网以后，什么时候可以说完成

现在 A 的 HCA 已知道要传哪些字节，以及 B 授权的目标 MR 地址。接下来，两端各有一个问题。A 何时可以改写源区？B 何时可以读取槽 3？先按普通 WRITE 追踪报文和发送完成，再在第 4.4 节给 B 增加通知。

### 4.1　实际跨网的是什么

A 的 HCA 要让 B 知道目标位置和字节顺序，B 无须理解 A 的 SQ 布局。以 InfiniBand RC 为例，A 按路径 MTU 组织报文，把本地指令与连接状态中的信息分别写入两种传输头。

- **基础传输头（BTH）**随每个包发送。目的 QPN 来自 A 的 RC 连接状态，包序号（PSN）标识传输进度，操作码说明这是单包 WRITE（Only），或多包 WRITE 的首包（First）、中间包（Middle）、末包（Last）。
- **RDMA 扩展头（RETH）**出现在普通 WRITE 的 Only 包或 First 包中。远端地址和 rkey 取自 RADDR，整条 WRITE 的长度由要传输的总字节数决定，本例就是唯一 DATA 段里的长度。

B 的 HCA 依据目的 QPN 找到本地连接状态，检查包序和请求类型，用该 QP 关联的 PD 和收到的 rkey 解释目标 MR。RoCEv2（基于融合以太网的 RDMA 第 2 版）的外层封装、拥塞管理和路由不同，这里只借用同类 RC 操作语义。

仍取路径 MTU 为 4096 B。下表比较第 1.3 节的两次独立测试，假设均成功、无重传，且各用一个源 SGE、每条 WR 要求一次成功报告（signaled）。最后一列数的是 A 的应用从 CQ 轮询得到的工作完成结果（WC）。

| 长度 | A 读页数 / B 写页数 | WR / WQE | 按发送顺序的网络载荷 | RETH 所在包 | A 成功 WC 数 |
| - | - | - | - | - | - |
| 128 B | 2 / 1 | 1 / 1 | Only，128 B | Only | 1 |
| 10 KiB | 4 / 3 | 1 / 1 | First 4096 B、Middle 4096 B、Last 2048 B | First | 1 |

10 KiB = 10240 B，按 4096 B 划分，两个满包后还剩 2048 B。首包的 4096 B 来自 A 第 0 页末尾的 64 B 和第 1 页开头的 4032 B，写到 B 时又分成第 1 页的 3968 B 和第 2 页的 128 B。**翻译页的边界由各端地址决定，网络包的边界由分包规则决定，应用仍只提交了一条 WR。**

若首包 PSN 为 p，忽略计数回绕，三包的 PSN 依次为 p、p+1、p+2。B 为这条消息维护已接收的进度，后续包沿目标区间继续写入，无须重复发送 RETH。A 的 lkey、源虚拟地址、`wr_id` 和本机 DMA 地址都无须传给 B。无论 128 B 来自主存两页、显存一页还是内联数据，B 都按同一规则解释目标。

B 的 HCA 对非零 WRITE 检查 QP 能力、目标 key、PD、写权限和区间。可按包推进检查与放置。发生错误不要默认旧内容完整保留，WRITE 不提供整块事务回滚。零长度 RC WRITE 在所引规范中有特例，不能用它测试非零访问权限。见 [IBTA 卷一 §9.4.3、§9.7.4.1.5、C9-88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=257) 和 [Linux RXE 的包头表](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/sw/rxe/rxe_opcode.c)。RXE 是软件实现，可帮助阅读协议，不能用作 ConnectX 微码证据。

回到 128 B 单包请求。B 从 Only 包的 RETH 取出 `0x801080`、B 签发的 rkey 和长度 128。通过检查后，`0x801080 − 0x800000 = 0x1080` 选中第 1 页，页内偏移为 `0x80`。加到 B 的 DMA 页首 `0xD0000000` 上，得到目标地址 `0xD0000080`。至此 B 的网卡知道往哪里写，B 的应用还需要获知何时能读。

### 4.2　可靠交付有两条后续路径

B 的 HCA 接受请求后，一边要向 A 的 HCA 确认可靠传输进度，一边要把载荷写入 B 的主存。图中的两条分支表示两项责任，二者的完成先后不能从画图顺序推断。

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

A 的 HCA 需要获得覆盖这条请求的有效确认，才能报告成功。RC 可以合并确认，丢包、序号异常或超时可能导致重传，超过重试限制会报告错误。10 KiB 拆成三个包，确认由网卡处理，应用仍只等这一条 signaled WR 的成功完成。

**收到 ACK 能推断 B 已经读到数据吗？** [IBTA 卷一 C9-60](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=284) 与[第 324 页](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=324)允许响应端在实际写入内存之前安排 ACK。一旦确认，响应节点就承担可靠交付责任，之后该节点自身的故障仍可能影响数据。要断言写入已全局可见、正在运行的 GPU kernel 能读到新值、应用已处理完毕或数据已掉电持久化，还需各自的保证。[IBTA/SNIA 说明第 8～10 页](https://www.snia.org/sites/default/files/2025-05/SNIA-SDC21-Douglas-InfiniBand-RoCE%2520RDMA%2520Specification%2520Update.pdf#page=9)也区分了确认与内存放置。

### 4.3　CQE 如何变回程序里的完成

先沿返回 A 的分支走。A 的 HCA 用 CQ 上下文找到下一个可写位置，为本次要求报告的 WRITE 写入发送 CQE。应用调用 `ibv_poll_cq(cq, 1, &wc)`，其中 `cq` 是发送 QP 关联的完成队列，1 表示本次至多取一条结果，`wc` 是接收结果的 `struct ibv_wc` 对象。

| 调用结果 | 应用能据此判断什么 |
| - | - |
| 返回负值 | 轮询调用本身出错 |
| 返回 0 | 这次没有取到完成，不能据此复用源区 |
| 返回 1 | 取到一条 WC。先核对请求标识并检查 `wc.status`，仅当对应请求返回 `IBV_WC_SUCCESS` 才能按成功处理 |

一个 CQ 可以服务多个队列，先取到的 WC 可能属于别的请求。在本例中，应用给这一条 WR 指定了 `wr_id = 17`。即使这个值没有写进 WQE，mlx5 provider 也能在轮询时还原它。

1. provider 按 CQ 的消费位置找到候选 CQE。环会回绕，它用条目中的归属位（owner）与当前轮次判断读到的是新记录还是上一圈的旧内容。确认有效后，执行设备读屏障，再读取其余字段。
2. provider 用 CQE 中的队列标识和 WQE 计数查找第 3.1 节留下的软件记录，把 17 填回 `wc.wr_id`。本例中，应用据此把成功结果对应到块 17。
3. provider 推进 SQ 的可回收位置和 CQ 的消费索引，更新 CQ 的 DBR。前者允许以后复用相应的发送队列空间，后者让网卡知道哪些完成记录已经读走。

[mlx5 检查有效性和读屏障](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L538-L560) · [查回 wrid 并推进队尾](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) · [CQ 消费位置](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L1018-L1030)

**若要减少成功报告。** 创建 QP 时设 `sq_sig_all = 0`，由每条 WR 的标志决定是否报告成功。同一 SQ 上每 16 条有序 WRITE 组成一批，只让批尾要求成功报告。最后不足 16 条也要让末条报告。在成功路径上，后面这条的完成可用于回收它所覆盖的先前请求。此时必须控制队列深度，及时安排能触发回收的请求，并处理错误。没有要求成功报告的 WR 仍可能产生错误完成。若使用 CQ 事件通知，事件只提示去轮询，同样不能用事件数推算成功 WR 数。下面恢复每条请求都要求成功报告的设定。

### 4.4　最终要交还两份不同的所有权

假设 A 已经拿到块 17 的成功发送 WC，接下来还要往 B 的槽 3 写另一块数据。A 可以重写本地源区，但 B 可能连槽 3 都还没开始读。为防止覆盖，双方按槽位约定使用次数，每次使用称为一代。B 发给 A 的一次写入许可称为一个 credit。首次使用前由 B 授予，A 每使用一次就消耗这份许可，等 B 消费完并归还后，才能再写同一槽。

| 观察到的事实 | 可以做什么 | 还缺什么 |
| - | - | - |
| A 的普通非内联投递返回成功 | 复用临时 WR 和 SGE 描述对象 | 源数据仍须保留 |
| A 取得对应 signaled WRITE 的成功 WC | 复用本地源区和已完成的发送资源 | 不能据此判断 B 能否读取或是否读完 |
| B 获得与数据有序的通知，并已满足该消费者的可见性要求 | 读取本代目标槽 | B 还可能正在用这份数据 |
| B 读完并归还本代 credit，A 收到 | A 获准向槽 3 写下一代 | 若沿用原源区，仍须确认它已可复用且新数据已准备好 |

**B 怎样得到表中第三行的通知？** 普通 WRITE 不消耗 B 的接收 WR，也不会自动给 B 一条接收 CQE。保留普通 WRITE 时，双方需要另外安排与数据有序的通知。也可把操作改成带立即数的 WRITE（WRITE WITH IMMEDIATE）。载荷仍写往 RETH 指定的地址，成功时额外消耗一个 B 预先投到 RQ 的接收 WR，并在接收完成中报告 32 位立即数。缺少接收资源时可能遇到接收方未就绪（RNR）。补充 RQ 只提供接收通知的资源，能否覆盖槽 3 仍由 credit 决定。详见 [C10-86～88](https://www.afs.enea.it/asantoro/V1r1_2_1.Release_12062007.pdf#page=511)。

**让 B 的 CPU 消费块 17。** 假设主机 DMA 一致，数据写入和接收通知满足所需的排序，双方约定用立即数编码槽号和代次。

1. B 预投接收 WR，并授予 A 本轮使用槽 3 的 credit。A 取得许可且源数据就绪后，投递带立即数的 WRITE，在立即数中指明槽 3 和本轮代次。
2. B 的轮询线程从接收 CQ 取到成功 WC，核对槽号和预期代次后读取 `0x801080` 起的 128 B。若交给另一线程消费，还需在线程间同步。
3. B 确认消费者已经用完这 128 B，再把槽 3 的 credit 归还给 A。A 收到后才能复用这个目标槽。A 对本地源区的回收仍单独依据发送 WC。

第 9.2 节保留 B 的 CPU 核验槽号和代次这一步，再加入 GPU 消费前必须满足的可见性条件。

## 5　CPU 仍填 WQE、敲门铃，改让两端 GPU 生产和消费

现在让 A 的 GPU 生成块 17，让 B 的 GPU 读取槽 3。先假设 A 的 CPU 知道本次目的地，B 已授予槽 3 的首次写入许可。沿用第 3 章的提交方式，A 的 CPU 通过 provider 在主存 SQ 中写 WQE，经 UAR 敲门铃，最后轮询主存 CQ。跨网的仍是 128 B 普通、非内联、要求成功报告的 RC WRITE。

要让 GPU 参与计算，究竟要换掉第 2.1 节的哪套寻址关系？先试一次门铃、队列和载荷全都保持原样的办法。

### 5.1　两端 GPU 计算时，网卡从哪里读、往哪里写

在两台机器上各留一块可复用、已向本机 HCA 注册的主存，称为暂存区（staging buffer 或 bounce buffer）。A 先把结果从显存拷到暂存区（D2H），网卡执行第 4 章的 H2RH，B 再把收到的数据从暂存区拷到显存（H2D）。CPU 可以调度 GPU 的拷贝引擎做这两次本机拷贝，无须逐字节搬运。

**怎样排好计算和拷贝的先后？** 在 CUDA 中，这里由 CPU 启动、交给 GPU 并行执行的函数称为核函数（kernel）。CPU 可把核函数和拷贝等工作依次提交到一条流（stream），让它们按流内顺序执行。提交调用返回时，GPU 可能还没算完。把事件（event）记录在流中的某项工作之后，CPU 等到该事件完成，就知道这条流排在事件之前的工作已经完成。

- A 在同一条流中依次安排生产 kernel、D2H 和事件。CPU 等到事件完成才提交 WRITE，否则 HCA 可能读到暂存区里的旧数据。
- B 需要先拿到与本次主存写入有序的就绪通知，才能安排 H2D，再在同一条流中排入消费 kernel。第 4.4 节说明了怎样用带立即数的 WRITE 得到通知。本节只追踪普通 WRITE 的载荷，图里没有这一步，不能据此直接启动消费。

若要让拷贝与计算重叠，暂存区还须满足 CUDA 异步拷贝的要求，例如使用 CUDA 认可的页锁定主存。仅向 HCA 注册不能证明这一点。对连续多块数据，每端用两块暂存区轮换，在硬件支持、不同块之间允许并发的条件下，可以让第 `i+1` 块的 D2H、第 `i` 块的网络传输和第 `i−1` 块的 H2D 重叠。A 要等本地发送完成才可重写相应源暂存区，B 要等 H2D 读完相应目标暂存区才可把它重新交给网卡。各块需要分别记录进度，重叠的工作还可能争用同一条 PCIe 链路。

**哪次拷贝可以省？** 如果同一台机器上的 HCA 可以通过 PCIe 直接访问 GPU 显存，这种设备间访问称为对等访问（P2P）。NVIDIA 的 GPUDirect RDMA（GDR）提供这项能力。下图在两端各画出两条可选路径，一次传输在每一端各选一条。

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

从双端暂存（H2RH）出发，只删去 A 的 D2H，就得到 D2RH。A 的 HCA 直接读源显存，B 仍要做 H2D。若只删去 B 的 H2D，就得到 H2RD。A 仍做 D2H，B 的 HCA 直接写目标显存。两端各自满足条件，才能同时删去两次拷贝，得到直接 D2RD。

这次改变的是**载荷寻址**。在 A，要让网卡找到生产 kernel 写下的 128 B，还要把 CPU 等待的事件从 D2H 之后移到生产结束之后。在 B，要让网卡找到槽 3，还要解决原来由 H2D 和流内顺序承担的交接。先看怎样找到同一段显存，第 9 章再解决 B 何时能读。

### 5.2　CUDA 指针已经是一个地址，为什么还要注册

假设 A 已通过 CUDA 分配了源显存，生产 kernel 用一个 CUDA 虚拟地址（VA）写块 17。统一虚拟寻址（UVA）有助于识别指针所属的分配类型。即便 CPU 持有这个指针值，也未必能用普通 load 指令读出它指向的显存。HCA 要按第 2.2 节的规则检查 key、访问范围和权限，还需要这块 HCA 可用的 DMA 地址。这些信息要通过注册取得。

以经典 PCIe P2P 路径为例，GPU 向总线上的其他设备提供一段地址范围，称为 BAR1 窗口。NVIDIA 内核 GPU 驱动管理窗口地址与显存字节之间的映射。沿下图从 GPU 和 HCA 分别出发，两条路应落到同一组字节。第三条路供 CPU 可选地访问显存，第 5.5 节再用到它。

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

先追块 17 的第 65 个字节，它距起点 64 B。设 GPU 访问该块首字节用的 CUDA 地址为 `g₀`，对应的显存位置为 `v₀`。HCA 从 WQE 取出源 MR 地址和 lkey，经自身翻译得到 DMA 地址。平台把读请求路由到 GPU 的 BAR1 窗口，假设首字节对应窗口地址 `w₀`。若这 128 B 在两条路径上都落在各自的一段线性映射中，GPU 写 `g₀ + 64`，网卡的读请求到达 `w₀ + 64`，两者访问的都是 `v₀ + 64`。这里要求两条路径的终点一致，三个地址的数值可以不同。

**窗口能覆盖多少显存？** 用 `W` 表示 BAR1 的地址范围，`V_GPU` 表示显存字节位置的集合。时刻 `t`，只有子集 `W_t ⊆ W` 中的窗口地址已有效映射到所讨论的显存。沿总线访问的方向，可以把窗口映射和它覆盖的显存写成

~~~math
f_t: W_t \longrightarrow V_{\mathrm{GPU}},\qquad S_t=f_t(W_t)\subseteq V_{\mathrm{GPU}}.
~~~

上例只用到一小段，满足 `f_t(w₀ + δ) = v₀ + δ`，其中 `0 ≤ δ < 128`。在这段上可反查窗口地址。推广到整个窗口，只有 `S_t` 内的显存位置有原像，一个位置还可能有多个原像，不能假设存在全局反函数。

举一个小窗口的例子，假设 BAR1 为 256 MiB，显存为 24 GiB。一次只需把通信涉及的区域映射出来，无法把整块显存一一放进这个小窗口。换一批注册区间，`W_t` 和 `S_t` 可以变化，但不能在旧 DMA 仍在使用映射时随意改指向。实际 GPU 的窗口大小可以不同，部分空间还可能由驱动保留或由重叠注册共享。参见 [NVIDIA 对 BAR 大小与占用的说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#displaying-gpu-bar-space)。

BAR1 只提供访问窗口，无须先在 BAR1 存一份 128 B 再搬到显存。硬件也可能支持其他访问路径。对照第 2.2.5 节，`f_t` 只描述下表最后一格里事务到达 BAR1 后的那一步。

| 内存 | 第一步，HCA 的翻译 | 第二步，系统解释 DMA 地址 |
| - | - | - |
| 普通主存 | 本 QP 的 PD、key、MR 地址、长度与访问类型 → DMA 段 | 按平台 IOMMU、互连和内存系统规则定位主存 |
| 本节的离散显存 | 同样的保护检查 → 注册时针对该 HCA 准备的 peer DMA 段 | PCIe 路由到 GPU 窗口，窗口再定位显存 |

HCA 在本例中无须为每条 WRITE 遍历 CUDA 的进程页表。它依靠注册时准备的 peer DMA 段，也就是这块 HCA 能用来访问对等设备内存的 DMA 地址段。网卡驱动怎样得到这些段？

### 5.3　两条显存注册路线怎样得到地址和 key

注册主存时，Linux 可以从进程地址找到它管理的页。换成显存，要请 GPU 驱动识别分配、维持底层内存和映射的有效性。内核网卡驱动需要的结果仍与第 2.2.2 节相同，一份散布/聚集（scatter-gather，SG）表逐段给出**本机这块 HCA 可用的 DMA 起始地址和长度**。这是注册时使用的清单。第 3.1 节每次发送填的 SGE 只给出请求的 MR 地址、长度和 lkey，背后可以跨多个 DMA 段。

以下两条路线分别说明 RDMA 栈怎样找到 GPU 驱动并取得映射。A 注册源显存、B 注册目标显存时各自在本机完成这些工作。

**通过 nvidia-peermem 按地址注册。** 在支持 PeerDirect 的 RDMA 栈中，内核可以请管理对等设备内存的模块接手有关注册工作。NVIDIA 提供的这个模块叫 `nvidia-peermem`，它在这里充当 peer-memory 客户端。应用或库提供 GPU 分配的地址区间。识别出这段显存由 NVIDIA 驱动管理后，模块向 GPU 驱动取得对应的页，保持它们有效，再针对实际发起 DMA 的 HCA 取得映射，把 DMA 地址填进 SG 表，供内核网卡驱动配置翻译条目。看 [nv_mem_get_pages](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L397-L465) 和 [nv_dma_map](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/570.124.06/kernel-open/nvidia-peermem/nvidia-peermem.c#L245-L302)。后者的重要信息是传入了实际的 PCI 设备，输出来自 DMA 映射结果。

**通过 DMA-BUF 按共享对象注册。** Linux 提供了跨驱动共享缓冲区的通用接口。应用先让 GPU 驱动把分配包装成一个共享对象，拿到指向它的文件描述符 `fd`。把 `fd` 交给 RDMA 栈就指明了「哪块内存」。作为导入方，RDMA 栈还要把对象与 HCA 关联（attach），指明「谁来访问」，再为这项关联取得映射（map），才知道「用哪些 DMA 地址」。这三步都引用原来的显存。参见 [Linux DMA-BUF 导出与导入](https://docs.kernel.org/driver-api/dma-buf.html#basic-operation-and-device-dma-access)。

以 A 的源显存为例。A 的 CPU 先调用 CUDA 导出接口，再调用 verbs 注册接口。下面列出两次调用的参数关系，假设设备支持，所有范围和对齐已经检查，这里只展示成功路径。

~~~c
int fd;
cuMemGetHandleForAddressRange(&fd, gpu_base, export_len,
    CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, flags);
struct ibv_mr *mr = ibv_reg_dmabuf_mr(pd, offset, length, V, fd, access);
~~~

| 参数 | 在本次注册中表示什么 |
| - | - |
| `gpu_base`、`export_len` | 要导出的 CUDA 地址起点和字节数 |
| `flags`、`&fd` | 导出时要求的映射选项，以及接收文件描述符的位置 |
| `pd`、`access` | 这块 HCA 上选用的保护域与 MR 访问权限 |
| `offset`、`length` | 在 `fd` 代表的对象中，从哪个字节开始注册、多长 |
| `V` | 第 2.3 节的 MR 起点，HCA 用这个地址表示导出对象中偏移为 `offset` 的那个字节 |

**把块 17 放进这个 MR。** 设 `V = 0x50000000`，`offset = 0x2000`，块 17 的 MR 地址 `x = 0x50000180`。本例取 4 KiB 主机页，假定导出区间满足平台的对齐与粒度要求，`offset` 与 `V` 的页内偏移相同，且 `offset + length ≤ export_len`。块 17 在 MR 内的起点偏移是 `x − V = 0x180`，128 B 占用区间 `[0x180, 0x200)`，所以 `length` 至少为 `0x200`。换到导出对象内，首字节的偏移为

~~~text
offset + (x − V) = 0x2000 + 0x180 = 0x2180
~~~

于是第 5.2 节的 `g₀ = gpu_base + 0x2180`（按字节计），而 A 在 SGE 中填 `s.addr = 0x50000180` 和 `s.lkey = mr->lkey`。第 65 个字节在导出对象中的偏移为 `0x21C0`。这次把 `V` 选得独立于 CUDA 指针，两种地址仍能指向同一批字节。

[CUDA 13.0.3 导出接口](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__MEM.html)中，`CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE` 在支持的平台要求经 PCIe BAR1 映射，否则报错。`flags` 为 0 时不要从 DMA-BUF 这个名字断言硬件路径。核对 [GPU Operator 对两种驱动路线的条件](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/25.3.1/gpu-operator-rdma.html)，尤其是开放内核模块与软件版本。不能仅凭没有加载 nvidia-peermem 就判定 GDR 失败。

**Linux v6.14 的 mlx5 驱动何时建立 DMA-BUF 翻译？** 在普通 MTT 分支中， [reg_user_mr_dmabuf](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/mr.c#L1566-L1624)取得对象并准备 MR。[mlx5_ib_init_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L912-L928) 在初始化阶段就调用 [pagefault_dmabuf_mr](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/hw/mlx5/odp.c#L820-L850)。[ib_umem_dmabuf_map_pages](https://github.com/torvalds/linux/blob/v6.14/drivers/infiniband/core/umem_dmabuf.c#L15-L78) 取得映射并裁剪起止范围，随后 mlx5 驱动更新网卡翻译条目。从函数名含 pagefault 推出每次 WRITE 都要走一次内核缺页处理，会误判整条路径。

**注册成本如何摊销。** 长寿命显存池常把注册、交换 key 放到初始化阶段，应用可用池内偏移指定数据，构造硬件请求时仍须还原相应的地址和 key。缓存注册结果时要识别分配的生命周期，不能只按 VA 判断，同一 VA 可能被新分配复用。释放时先停止新访问，与对端协调并排空相关在途操作，再按 API 解除注册、导出和分配关系。驱动失效回调、页表撤销与应用所有权都要有对应处理。普通设备分配、可迁移托管内存和各种内存池的导出能力也不能互相推断。

**回到第 3.1 节的 WR。** 无论走哪条注册路线，A 都要给出源显存对应的 MR 地址和 lkey。B 要让目标 MR 和 QP 允许远端写，向 A 提供目标 MR 地址、rkey、可写范围及槽位布局。若 B 的目标 MR 起点为 `V_B`，约定槽 3 的字节偏移为 `d₃`，A 就填 `w.wr.rdma.remote_addr = V_B + d₃` 和 B 给出的 rkey。A 无须知道 B 的 BAR1 地址，WQE 也不携带 DMA-BUF 的 `fd`。

这里坚持非内联还有一个原因。若 CPU 要按第 3.3 节把显存载荷复制进 WQE，它得先能读到这 128 B。把普通 CUDA 指针交给 CPU 的 `memcpy` 未必可行。由 GPU 自己填写内联段又会改变提交分工。

### 5.4　CPU 提交一次显存直达的 D2RD

两端都已注册显存，A 知道目的槽。A 的 CPU 在生产 kernel 后向同一 CUDA 流记录事件，等 `cudaEventSynchronize` 成功返回。假设这条流覆盖全部生产工作，所用分配与映射满足 GDR 的同步要求，此时 HCA 可以读源区，CPU 便调用 `ibv_post_send`。第 3.2 节 provider 的屏障负责把队列内容发布给网卡，无法代替这次对生产者的等待。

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

图中的 CPU A 泳道也包括主存队列。A 的 HCA 仍从主存取 WQE，仍把发送 CQE 写回主存。CPU 查回 `wr_id = 17` 的成功 WC 后，才可允许下一次生产覆盖这一非内联源区。和第 4.2 节的 H2RH 比，网卡访问载荷的两个方向发生了变化。

- **只换 A，得到 D2RH。** A 的 HCA 按源 MR 发出 PCIe 对等读（Memory Read），GPU 侧用带数据的完成报文（Completion with Data）把字节送回 HCA。这是本机一次读请求的响应，早于相应字节跨网，不能拿它当发送 CQE。B 仍写主存。若变慢，先查 A 的拓扑和同时在途的读请求数。
- **只换 B，得到 H2RD。** A 仍读主存。B 的 HCA 把数据随 PCIe 写请求发往 GPU 窗口。这种 posted 写没有像上面读操作那样的逐请求完成报文。B 的应用仍缺少本代数据就绪的通知。只计到 A 的发送 CQE，不能保证计入 B 取得通知、保证可见性和启动消费 kernel 的全部成本。
- **两端都换，得到图中的 D2RD。** 两端的 P2P 访问各在本机完成，中间仍由两块 HCA 执行可靠传输。A 的 GPU 无须执行一条跨机器访问 B 显存的 load 或 store 指令。

第 9 章会为 B 补上通知和消费协议。现在先检查图中的两处 P2P 访问在实际机器上能否成立。

### 5.5　怎样确认直达路径，GDRCopy 又让谁访问谁

先查每端 GPU 与 HCA 分别接在哪个 PCIe 交换机或根端口上。同一交换机下的设备有机会就近交换事务。若交换机的访问控制服务（ACS）等策略把事务重定向到上游，或事务需要经过根端口、跨 CPU 插槽，可能降低读带宽，甚至无法进行 P2P。**事务途经 CPU 的根复合体，仍可能直达 GPU。** 判断是否发生暂存，要看业务字节是否另在主存落地并发生拷贝。

第 2.2.2 节用 IOMMU 翻译说明主存 DMA 地址，不能把那组平台设定直接搬到显存 P2P 上。[NVIDIA 传统 GDR 文档 §3.4～3.7](https://docs.nvidia.com/cuda/gpudirect-rdma/)要求相关设备对地址有一致视图，描述了 IOMMU 关闭或 1:1 直通的约束。[Linux PCI P2PDMA](https://docs.kernel.org/driver-api/pci/p2pdma.html)说明了桥和 ACS 的影响。对实际机器，先读拓扑、驱动能力与注册日志，再做单向测试。不要把某版硬件约束推广成共享服务器上关闭 IOMMU 或 ACS 的通用建议。

还要检查库实际注册的是哪块内存。例如 A 的 GPU 产生了结果，但 A 的发送 SGE 引用的是 D2H 后的主存 MR，该次请求仍从主存取数。可像第 5.4 节那样分端替换，分别验证 HCA 直读和直写显存时的数据正确性。带宽变化本身不能证明走了哪一条路径。

第 5.2 节图中还画了 CPU 的可选访问路径。[GDRCopy](https://github.com/NVIDIA/gdrcopy) 可让 **CPU 直接读写映射的 GPU 内存**。例如固定一小段显存，用 `gdr_map` 得到 CPU 可访问的映射，按映射信息调整偏移，再用 `gdr_copy_to_mapping` 向显存写，或用 `gdr_copy_from_mapping` 从显存读。CPU 读映射的代价常比顺序写更高，还应摊销建立映射的开销。

第 7.6 节有这样一个例子。GPU 在显存中写一个数，告诉 CPU 发送队列已准备到哪个位置。CPU 可经 GDRCopy 读取这个索引，而整块 128 B 业务载荷仍由 HCA 直接读取。GDRCopy 只提供上述 CPU 访问手段，MR、QP、门铃和远端同步仍要另行安排。

### 5.6　载荷已经绕过主存，为什么 CPU 还在等？

回看第 5.4 节的第一步。A 的 GPU 已经算完，CPU 还要观察事件、填主存 SQ、更新 DBR、写 UAR，网卡才开始处理请求。回到开头第一问，在两端设备、拓扑、注册和权限支持时，**网卡可以直接读写显存**。这并不要求 GPU 亲自触发网卡。

接下来的对照都保留两端显存直达和跨网 RC WRITE。先问一个关于时间的问题。假如在生产 kernel 开始前就知道目的地，能否把构造 WQE 的工作提前，只在数据就绪时触发网卡？若目标要到计算结束时才揭晓，答案又会怎样变化？

## 6　GPU 算完以后，谁把发送决定变成网卡指令

第 5 章已经让网卡直接读取 A 的显存。现在站到 A 的程序员这边。既然 GPU 最先知道结果什么时候算好，为什么还要等 CPU 发现这件事？

得先看 CPU 在等待期间能准备好多少内容。设 B 已经给了 A 一组可写的槽，A 的计算结果可能分发给不同的接收者。这次块 17 发往 B 的槽 3。我们用两种程序得到同一个结果。

- **固定分配。** 启动计算前就有一张表，索引为 17 的那一行写着 B 和槽 3。CPU 唯一缺的是触发时间。第 6.2 节先试着让 GPU 只管触发。
- **动态分配。** GPU 算完后才选出接收者和槽位。既然当时才知道要写哪里，就要有人在运行时填进地址。第 6.3 节开始改用 GPU 通信库 **NVSHMEM**，先让 GPU 把决定交给 CPU，第 7 章再让 GPU 自己填网卡指令。

这两种程序都要先回答一个更小的问题。许多 GPU 线程共同生产块 17，谁能代表大家说「这 128 B 齐了」？

### 6.1　一份结果由哪些 GPU 线程生产，谁负责发出它

沿用开头的 32 个单精度数。假设 A 要处理 64 份输入，每份由 128 个线程合作完成。以下用 CUDA，也就是编写和运行 NVIDIA GPU 程序的编程平台，描述这次计算。

在 GPU 上执行的函数称为 kernel（核函数）。在一维启动 `route<<<64, 128>>>(...)` 中，第一个数指定线程块数，第二个数指定每块线程数。总共 8192 个线程，层级关系如下。

| 层级 | 这次启动包含什么 | 在例子中承担的工作 |
| --- | --- | --- |
| grid（网格） | 64 个线程块 | 这一批输入共用一次启动 |
| block，又称 CTA（cooperative thread array） | 每个 CTA 有 128 个线程 | 一个 CTA 协作处理一份输入，产生一个 128 B 数据块 |
| warp（线程束） | 每个 CTA 分成 4 个 warp，每个有 32 个线程 | 硬件按 warp 调度指令，线程 0～31 属于第一个 warp |
| thread（线程）与 lane（束内位置） | 一个 warp 内的 lane 编号为 0～31 | 块内线程 0、32、64、96 都是各自的 lane 0，只有一个是块内线程 0 |

**SM（流式多处理器）是运行这些线程的硬件。** 一个 CTA 驻留在一个 SM 上，一个 SM 可以同时容纳多个 CTA。程序不能从块号推断哪一个先完成。

这次启动中，`blockIdx.x` 是线程块编号（0～63），`threadIdx.x` 是块内线程编号（0～127）。我们让编号 17 的 CTA 负责 `src[17]`。这个 CTA 内有一个线程 0，其他 63 个 CTA 也各有一个线程 0。

假设四个 warp 各算出 32 个部分和，放在块内共享内存中。执行一次 `__syncthreads()`，让全块线程在这里汇合，确保部分和都已写好。随后第一个 warp 内编号为 `i` 的线程把四份第 `i` 项相加，写到本 CTA 独占、已注册的全局显存 `src[块号][i]`。这样 32 个线程分别写一个数，正好填满 128 B。

还差一步。线程 0 写完自己的第一个数时，其他 31 个数未必已经就位。128 个线程再执行一次块内屏障，之后才让 `threadIdx.x == 0` 的线程代表这个 CTA 发起一次单线程通信调用。若写成「每个 warp 的 lane 0 都发同一份」，同一块结果就会发四次。这里选代表的做法用于后面的动态分配程序。固定分配程序还可以等整个计算核函数结束后再触发。

这里的「数据块」是应用处理的字节，「线程块」是协作计算的线程集合。二者一一对应只是一种任务划分。参见 [CUDA 线程层级](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#thread-hierarchy)、[warp 与 SM](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html#simt-architecture) 和 [PTX 中的 CTA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#programming-model)。

块内屏障只解决这个 CTA 内的协作。它既不等待另一个 CTA，也没有替通信库通知网卡。下面分别看两种程序怎样接上这一步。

### 6.2　目标事先已知，CPU 预制 WQE，GPU 触发网卡

A 的 CPU 查固定分配表中索引为 17 的一行，得知源为 `src[17]`，长度 128 B，目的地是 B 的槽 3。它已取得本地 lkey 和 B 发来的 rkey。即使数组里的新结果还没算出来，CPU 也能先写好引用这个数组的 WQE。此刻必须让网卡等着。若立刻敲铃，网卡就可能把上一轮的结果取走。

这要求接口允许把第 3.2 节的「填写」和「发布」分开。CPU 先准备描述符和触发动作，等计算依赖满足，再由触发机制发布 SQ 进度并通知网卡。在使用 DBR 和 UAR 的实现上，还要按要求安排这两项写入。第 3.2 节的普通 `ibv_post_send` 在成功返回前就已经执行了发布，不能事后再让它等 GPU。

一种安排是把计算和触发动作放在同一条 CUDA 流（stream）上。流规定了其中工作的执行顺序。先执行生产结果的 kernel，再由受支持的设备触发机制通知网卡，确保先前的写入按要求对网卡可见。CPU 事先排好这两件事，无须在两者之间醒来。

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

例如把一张大网格切成两半，每一轮计算都要把相同边界上的值交给相邻节点。这样的边界交换（halo exchange）反复使用相同的地址和长度，适合预制。若两个独立 CUDA 流共用一条按序交付的 SQ，后面那块数据即使先算好，也可能被前面尚未就绪的请求挡住。可以分开队列或改变预制顺序，代价是要管理更多队列或额外的依赖。

**从这一步理解 GPUDirect Async。** 第 5 章的 GPUDirect RDMA（GDR）解决网卡能否访问显存。NVIDIA 还把让 GPU 参与触发或准备网卡工作的机制称为 GPUDirect Async（GDA）。上图中 CPU 预制内容、GPU 触发。按触发动作由流、预先定义的任务图（graph）或核函数执行，资料中分别会看到 ST、GT、KT。等到核函数自己生成请求时，再用到第 7 章的 KI。参见[GTC 2024 S61368 第 19～22 页](https://static.rainfocus.com/nvidia/gtcs24/sess/1693876934119001DqDe/FinalPresPDF/S61368_1710778532525001A5Z4.pdf#page=19)。

早期 [libgdsync](https://github.com/gpudirect/libgdsync) 展示了 CUDA stream memory operations 与网络工作的衔接。这里采用其设计思路，实际系统须核对当前支持的 API。把 `ibv_post_send` 放进普通 CPU 回调仍然由 CPU 执行 provider，不能据此认定为 GPU 写门铃。

如果生产结束时才知道该写 B 的槽 3 还是槽 4，触发已有的槽 3 请求不会自动把它改成写槽 4。若为每个候选地址都准备了模板，可以让它们分别独立触发，或先选定再排入待发布的 SQ。同一条 SQ 只用一个末端标示可取范围时，不能直接跳过排在前面的未选模板。若真实地址或长度无法预制，就需要在运行时填入这些字段。

### 6.3　用 NVSHMEM 发出一条动态请求，先由 CPU 代理提交

现在改用动态分配。计算结束后，A 的线程 0 得到了目标 B 和槽号 3。若它能直接说出「将 `src[17]` 的 128 B 写到 B 的槽 3」，就不必亲自管理网卡的 QP 和密钥。

**NVSHMEM 是提供这种接口的通信库。** 它把参加通信的执行实体称为 PE（processing element）。本例每台机器一个进程，每个进程使用一块 GPU，分别记作 PE A 和 PE B。库让各 PE 以相同方式分配一组彼此对应的对象，称为对称对象。例如 A 和 B 各有一份 `recv` 数组，都有槽 3。A 可以用「自己这份数组中槽 3 的地址，加上目标 B 的编号」指代 B 的槽 3。

在第 6.1 节的块内同步之后，代表线程执行下面这一行。这里 `recv[3]` 和 `src[17]` 各表示一个含 32 个 float 的数组，`pe_B` 是 B 的 PE 编号。

~~~cpp
nvshmem_putmem_nbi(&recv[3][0], &src[17][0], 128, pe_B);
~~~

按参数顺序读就是「目标对象中的位置、本地源地址、字节数、目标 PE」。`put` 表示发起方主动把数据写到对端。后缀 `nbi` 表示非阻塞发起（nonblocking implicit）。调用者可以在返回后做不依赖这次传输的计算。若要重写源区，本例由发起者调用 `nvshmem_quiet()` 等待它此前发起的相应操作完成，再让其他复用源区的线程知道结果。B 怎样得知可以读，是第 9 章的问题。参见 [NVSHMEM 编程模型](https://docs.nvidia.com/nvshmem/api/latest/using.html)与[数据传输接口](https://docs.nvidia.com/nvshmem/api/latest/gen/api/rma.html)。

**这行代码里没有网卡指令。谁生成它？** NVSHMEM 把执行跨节点操作的具体实现称为传输后端（transport）。从这里到第 7 章，我们固定 NVSHMEM v3.4.5-0，用同一行调用比较两种后端。

| 所选后端 | A 的 GPU 写出什么 | A 的 CPU 在每次请求上做什么 |
| --- | --- | --- |
| 本节的 IBRC | 一条供 CPU 读取的软件请求 | 代理线程解码，调用 verbs 提交，处理完成 |
| 第 7 章的 IBGDA | 网卡可直接执行的 WQE | 直接模式无须逐条参与，辅助模式中负责代敲门铃 |

先选第一行。IBRC 使用 InfiniBand 的可靠连接。CPU 代理是运行在 A 上、持续处理 GPU 所交请求的线程。图中让它从收到请求一直工作到向 GPU 回复完成进度。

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
X->>Y: 跨网 WRITE，目标为 B 的槽 3
    Y-->>X: ACK
    X-->>P: 主存 CQE
    P-->>G: 按 quiet 等要求返回完成进度
~~~

**先跟着块 17 走过两条队列。** 第一条是 GPU 写、CPU 读的软件请求环。GPU 交出本地地址、远端偏移、长度、目标 PE 和操作类型，128 B 载荷留在显存里。第二条是 CPU 通过 provider 写、HCA 读的硬件 SQ。CPU 代理把软件请求还原出来，按注册范围决定是否切片，构造 WR，随后走第 3 章的提交路径。CPU 还要处理完成。GPU 调用 `quiet` 等待相应操作完成时，代理需要知道等待目标并返回确认。**软件请求环上腾出了空间，只能说明代理不再需要原来的请求记录，不能据此改写源数据。**

现在让两个 CTA 各派一个线程发起通信。甲把块 17 送到 B 的槽 3，乙把块 18 送到 B 的槽 4。两个目的槽都已获准写入。乙先写完请求，CPU 就能先发乙吗？

看 IBRC 的同一条软件请求环。这里的「环」是一段写到末尾后可以从头复用的存储区。库在 A 的主存中准备请求环，通过 [cudaHostGetDevicePointer 取得映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L85-L110)。GPU 通过设备指针写，CPU 通过主机指针读，两者看到的是同一段存储。

本例每条请求占 32 B，分成四个 8 B 单元。假设环有足够空间，共享计数器初值为 0。每人用一次不可分割的加法把它加 32，取回加之前的数作为起点。甲得到 0，乙得到 32。甲的四个单元分别从偏移 0、8、16、24 开始，最后一个存放目标 PE。这里的 32 B 是控制信息，网卡稍后才会去读 128 B 载荷。

CPU 怎样区分「这次已写好」和「这里还有上一圈的内容」？GPU 在每个单元里连同字段一起写入一位标记，同一物理位置每绕一圈就翻转标记。这里以一个 8 B 单元为交接单位，标记和内容按协议一起写出、一起读取。若分开写，CPU 就可能把新标记配上旧字段。CPU 知道自己正读第几圈，只有标记符合这一圈的预期才接受该单元。生产者也必须先检查容量，不能绕过尚未消费的请求再写一圈。

| CPU 观察到的状态 | 代理能做什么 |
| --- | --- |
| 乙的四个单元齐了，甲的首单元还没到 | 当前读位置仍指向甲。代理检查这个位置的标记，不能拿乙的请求代替甲 |
| 甲的首单元到了，偏移 24 的最后一个单元仍是旧标记 | 已能识别操作类型，还不能拿旧单元里的目标 PE 发请求 |
| 甲的四个单元都经检查，代理已按协议处理甲 | 推进该通道的读位置，接着处理乙 |

所以即使只有一个 CPU 线程往硬件 SQ 写，**多个 GPU 生产者仍会在上游的软件环相遇**。这里由 CPU 按位置核验每个单元。第 7.4 节去掉这个中间环后，同样要防止读取半成品，检查工作会移到提交硬件 SQ 的一侧。参见[代理检查首单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L898-L945)和[等待其余单元](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L392-L423)。

只发一条时，GPU 写完请求就能继续计算，CPU 可以利用主机缓存和已有的 provider 批量提交。许多 CTA 同时发小请求时，即便每条请求都已写齐，代理每秒能解码、查表、提交和处理完成的数量仍然有限。到达率逼近服务率时，排队和尾延迟会放大。代理是否被调度、与 NIC 的 NUMA 距离和请求环的位置都会影响结果。

源码沿 [GPU 软件请求](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/proxy_device.cuh#L156-L239) → [CPU 解析](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L381-L435) → [IBRC 构造 WR](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1172-L1243) → [处理 CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibrc/ibrc.cpp#L1072-L1108) → [代理确认 quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/host/proxy/proxy.cpp#L746-L794) 阅读。注意代理控制消息经过主机，载荷仍然可以走 GDR。

现在回到 `nvshmem_putmem_nbi`。IBRC 让 GPU 很早就能从调用返回，网卡却要等 CPU 把软件请求翻译成 WQE 才能开始。能否保留这行代码，把翻译工作移到 GPU 上？

## 7　NVSHMEM 怎样让 GPU 直接填写网卡队列

第 6.3 节用 NVSHMEM 的 IBRC 后端发出了块 17。现在保持同一行调用、同一份源数据、同一个远端槽，改用 NVSHMEM 的 **IBGDA 后端**。它让 GPU 在运行时确定目标后，自己查地址和 key，构造硬件 WQE。这类由核函数准备并发起工作的方式称为 GPUDirect Async Kernel-Initiated（GDA-KI 或 GDAKI）。第 6.2 节的 Kernel-Triggered 只让核函数触发 CPU 已准备好的请求。

GPU 能写 WQE 之后，还要决定由谁敲门铃。下文把**负责把可执行进度通知网卡的一方**称为门铃处理者（handler）。

- 第 7.1～7.5 节选择 GPU 直接敲门铃。先追踪一条请求，再让两条请求共享一条 SQ。
- 第 7.6 节保留 GPU 填好的 WQE，改让 CPU 代敲门铃。届时再比较这个 CPU 线程与 IBRC 代理分别读了什么。

### 7.1　CPU 必须先为 GPU 准备哪些资源

仍用 NVSHMEM v3.4.5-0 和跨节点 RC 连接。选取 GPU 可直接写网卡 UAR 的配置，并把 SQ、CQ 放在显存中。相比第 6.3 节，写 WQE 的人和存 WQE 的地方都变了，后面测得的差值会同时包含这两项影响。

第 6.3 节的代表线程只持有数组地址和 PE 编号。为了把它们变成网卡操作，CPU 需要在初始化时完成下面的准备。

1. 给各 PE 创建第 6.3 节中存放对称对象的内存区，称为对称堆。建立通信连接，注册所需内存，交换各端的堆基址、key 和端点信息。这些准备使 GPU 稍后能根据 `pe_B` 查到 B 的资源。

2. 把 GPU 要访问的队列、计数器、查表信息组织成设备侧可读的数据结构。HCA 要能读 SQ 和 DBR、写 CQ。GPU 要能写 SQ、读 CQ。两者需要针对同一批内存各自建立合法映射。

3. 若由 GPU 直接触发，单独把网卡 UAR 的适当区域映射成 GPU 可访问的设备地址。**HCA 能访问显存**和**GPU 能写 HCA 的寄存器**是两个方向的能力。前者可用、后者不可用，正是辅助门铃模式存在的原因。

4. 热路径调用开始时，GPU 拿到可直接使用的设备指针、队列编号、容量、地址与 key 的查表信息和进度状态。它不需要在每次提交时重新通过 CPU 申请 MR 或创建连接。

参阅 [UAR 分配及映射](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1838-L1905)、[控制缓冲及 QP 状态](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1756-L1819) 与 [NVIDIA 的 IBRC/IBGDA 对照图](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)。

### 7.2　从对称指针和 PE 到硬件描述符

回看应用调用 `nvshmem_putmem_nbi(&recv[3][0], &src[17][0], 128, pe_B)`。网卡需要 B 的目标地址。GPU 手里的第一个指针却在 A 的地址空间里。第 6.3 节由 CPU 代理处理这个差别，现在由 A 的 GPU 来算。

如果只有一个固定接收数组，A 保存各端数组的起点也能找到槽 3。现在考虑许多接收数组。若每个 PE 的对称堆按相同相对布局放入这些数组，A 就能用本地对象算出偏移，再配合 B 的堆基址找到远端对应位置。地址换算之外，仍须查对应注册范围和密钥。

仿照第 1.3 节的布局，接收数组从对称堆内的 `0xF00` 开始，所以槽 3 距堆起点 `0xF00 + 3 × 128 = 0x1080`。这里复用第 2.3 节的偏移数值，基址、内存对象和 key 都已更换。这个偏移包含数组起点在堆中的位置，不能只用槽号乘以 128 来推算。

设每个 PE 按约定在对称堆的相同相对位置分配接收槽。A 的堆基址为 `0x40000000`，B 的为 `0x90000000`。A 传给 put 的对称目的指针为 `0x40001080`，目标 PE 是 B。简化到单一连续堆、相同偏移布局，可写成

~~~text
offset    = 0x40001080 − 0x40000000 = 0x1080
remote_va = 0x90000000 + 0x1080     = 0x90001080
~~~

A 给出的是自己地址空间里代表该对称对象的指针。运行时知道目标是谁，因而能找到 B 的堆基址、该段对应的 rkey，并按所选网卡查源 lkey。这个算式不要求两边指针数值相同。若跨注册范围，库可能先把一次 put 拆成多个 WQE。第 3 章中「一个 WR 产生一条 WQE」的例子仍成立，只是一个高层调用未必只有一条底层请求。

还记得第 5.3 节里 CUDA 地址和 MR 地址可以不同吗？这里特意让两端各自按 CUDA 地址等值注册，故 B 的 `remote_va` 可直接作为远端 MR 地址，A 的源地址也可直接使用。若两种地址不同，就要在各自的注册段里计算 `MR 起点 + (CUDA 地址 − 该段 CUDA 起点)`，再配上该段的 key。

再把地址放回第 3.1 节的三段。假设源和目标各自落在一个注册范围内，采用普通 RC、非内联、单个源描述。GPU 先选一条通向 B 的 QP，在其 SQ 上取得一个可用位置，再把以下 48 B 有效描述写进去。

| WQE 的部分 | 本次写入的字段从哪里来 |
| --- | --- |
| CTRL 控制段 | 所选本地 QP 的 QPN、此次预留的 SQ 起点和 WRITE 命令 |
| RADDR 远端地址段 | 上面算出的 `0x90001080` 和 B 在这一段对应的 rkey |
| DATA 源数据段 | 长度 128、A 的 `src[17]` 对应的源地址，以及该网卡可用的 lkey |

**源码核对。** 同节点若有直接 peer 映射，某些 NVSHMEM 调用会选 GPU 直接复制。跨节点才沿本文选定的网络路径分派。先看[本地 peer 判断](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/common/nvshmemi_common_device.cuh#L493-L516) 和 [远端 NBI 分派](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/transfer_device.cuh#L175-L185)。 [QP 选择](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1853-L1861)会检查是否启用了 RC 以及目标身份。RC 的连接已记录目标，非内联单 SGE 的 [GPU 填 WQE 分支](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705)和用户态 provider 同样填 CTRL、RADDR、DATA 三段。换用动态连接时，发起端队列（DCI）可以面向不同目标端点（DCT），描述符还要提供目标信息，例如地址向量。以下继续用 RC。

### 7.3　GPU 如何把刚写好的 WQE 交给网卡

先假设只有一个代表线程发一次请求，队列有空间，也没有其他待发工作。第 7.2 节只放大了图中的填表步骤。现在从 GPU 得到结果开始，把前后动作接起来。图中发起的是 NBI 调用，末尾的完成检查发生在需要回收资源或等待完成时。

~~~mermaid
sequenceDiagram
    participant S as A 的 GPU 线程
    participant Q as A 显存中的队列与源区
    participant X as A HCA
    participant Y as B HCA
    participant B as B 显存
    S->>Q: 32 个线程分别写源数据，共 128 B
    S->>S: 全块同步，代表线程调用库并查地址与 key
    S->>Q: 预留一个位置并填写 WRITE 指令
    S->>Q: 按后端要求让源数据和 WQE 先于通知可见
    S->>Q: 登记连续就绪的末端，确定可提交位置，再更新 DBR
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

与第 5.4 节的 CPU 提交对照，两端网卡仍在搬同一份显存数据。变化发生在取指令这一步。固定普通门铃时，网卡原来从主存读取 WQE，现在从显存读取 WQE。若把对照组换成 CPU 通过 BlueFlame 直接推送 WQE，才可能相对它多出一次取描述符的依赖。

与第 6.3 节的 IBRC 对照，应用仍然调用同一个 NVSHMEM 函数，A 的 GPU 现在能从决定目的地一直做到通知网卡。CPU 仍在初始化时建立资源。B 侧 GPU 何时能读数据，还要等第 9 章的消费协议。

上图里的「可提交位置」在只有一条请求时很容易判断，填好自己的指令就够了。换成两个线程各填一条，这个判断为什么会失效？

### 7.4　两个 CTA 共享一条 SQ，为什么原子取号还不够

沿用第 6.3 节的两份结果。这次甲、乙的代表线程直接往硬件 SQ 填 WQE。它们都发往 B，假设只有一块网卡，A 到 B 只配一条 RC QP。于是两个线程即使写不同的远端地址，也要使用同一条本地 SQ。配置多条 QP 时，库可以按 CTA、SM 或 warp 编号选择队列，多个生产者仍可能选中同一条。可核对[这个版本的 RC 选择函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1815-L1851)。

| 谁调用单线程 put | A 要发的业务数据 | B 已授权的目的地 | A 本地 SQ 的逻辑位置 |
| --- | --- | --- | --- |
| CTA 甲的线程 0 | 块 17，128 B | 槽 3 | 100 |
| CTA 乙的线程 0 | 块 18，128 B | 槽 4 | 101 |

甲、乙各自先做第 6.1 节的块内同步。这样甲的代表线程知道自己的 128 B 已经准备好，仍然不知道乙填 WQE 的进度。这里先假设每条 WRITE 只占一个 64 B 基本块（WQEBB），无切片、无额外指令。**100 和 101 按发送队列的基本块计数**，与数据块编号、接收槽编号各自独立。

#### 7.4.1　先拿到位置，再确认可以写

假设 SQ 有 128 个基本块。把环展开，逻辑编号 `k` 落在物理位置 `k mod 128`。这条 SQ 上有一个共享计数器 `resv_head`，保存下一个可分配的逻辑编号，初值为 100。每人调用一次 `atomicAdd(&resv_head, 1)`。读取旧值、加一并写回是不可分割的一次更新，调用者得到旧值。假设甲先执行，甲得到 100 并留下 101，乙得到 101 并留下 102。只要物理位置可用，两人就能并行填写各自的 WQE。若要一次占用三个基本块，就加 3，得到的是连续三块的起点。

取号只保证编号不同。下一圈的 228 和这一圈的 100 都落在物理位置 100。若网卡还在使用旧指令，新的生产者即使取到了 228 也得等。代码[先取号](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1945-L1970)，再[检查旧位置能否复用](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1715-L1732)。本轮假设 100 和 101 都已可写。

#### 7.4.2　乙先写完，网卡为什么还得等甲

本例网卡按 SQ 顺序取工作。用一个数字表示「这次可以取到哪里」，约定它是**结束位置，不含该位置**。若先前已通知到 100，这次通知到 102，新增的就是 `[100, 102)`，包括甲和乙两条。乙没法用这个数字单独表达「只取 101，跳过 100」。

这样做节约了什么？假设固定起点之后有 N 个位置。若允许通知任意已填好的位置子集，就有 2ᴺ 种组合。若只能通知从起点连续填好的部分，连同空集只有 N + 1 种，一个末端就能表示。代价是即使两份数据毫无依赖，前面的空缺也会挡住后面的工作。这里限制的是对网卡发布的范围，两个线程仍可按任意次序填完。

先看两个数。`resv_head` 是下一个可分配的编号。`ready_head` 是从队首连续准备好的区间末端，也就是第一个还没接上的位置。假设之前的工作均已处理，从 100 开始。

| 发生的事 | `resv_head` | `ready_head` | 现在能向网卡多交哪些指令 |
| --- | --- | --- | --- |
| 甲取到 100，填到一半暂停 | 101 | 100 | 无 |
| 乙取到 101，先填完 | 102 | 100 | 无。100 还缺字段 |
| 甲填完并按要求发布自己的写入，推进就绪位置 | 102 | 101 | 最多交出 100 |
| 乙发现前一段已接上，推进就绪位置 | 102 | 102 | 如果尚未敲铃，可一起交出 100 和 101 |

第二行若直接拿 `resv_head = 102` 敲门铃，HCA 可能把甲刚写的新目标地址和尚未更新的源地址字段拼成一条请求。甲乙即使从未写过同一个字节，这个错误仍然会发生。

源码怎样把第二行挡住？[ibgda_submit_requests](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1649-L1696) 使用原子比较并交换（CAS）。乙尝试「仅当 `ready_head` 等于我的起点 101 时，才把它改为 102」。读到 100 就保持原值并重试。甲先把 100 推到 101，乙才会成功。若甲长期停顿，已经填好的乙也被堵住，这就是这条共享 SQ 上的队头阻塞。

**还要保证谁能看到这些写入。** 数字按顺序变化，只证明两次更新有先后。若乙最终代甲敲铃，甲写的描述符也必须对网卡可见。跨 CTA 共享时，这个版本要求每个写入者在推进就绪位置前执行规定的内存屏障。乙事后的屏障无法替甲补上这一步。回看第 7.3 节，块内同步让代表线程等齐同一 CTA 的 32 份写入。随后还要由库按后端要求保证网卡能读到源数据和描述符。第 5.4 节由 CPU 等待生产事件后提交，这里改由 GPU 上的代码完成交接。

至此两条 WQE 都可以交给网卡。究竟由谁敲铃、敲几次，还没有决定。

### 7.5　两条 WQE 都准备好了，谁来敲门铃

甲推进 `ready_head` 到 101，乙才能接着推进到 102。这规定了登记就绪的次序，却没有规定两人离开登记步骤后，谁能先执行下一条指令。下面分别比较「本来就只打算敲一次」和「两人都打算敲铃，但一人后来发现可以省掉」两种情况。

#### 7.5.1　什么时候可以少敲一次

先按第 7.4 节表格中的顺序走一遍。假设合批阈值为 32，甲做判断时乙已取号，后面没人继续取号。甲把就绪位置推到 101，看到已经分配到 102，100 到 101 也没有跨过下一个 32 的倍数 128，于是先不敲铃。乙随后把就绪位置推到 102，追上了分配位置，一次门铃就能交出两条 WRITE。

如果这次只有甲一条呢？甲准备好时，就绪位置和分配位置都是 101。它自己就会尝试敲铃，无须再等 31 条。若新请求源源不断，还可以在越过批次边界或本次提交量达到阈值时尝试发布。三项条件满足任一项即可，见[发布条件](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1682-L1696)。

#### 7.5.2　甲要报 101，乙已经报过 102，怎么办

现在只把合批阈值改为 1，让两人都满足发布条件。`prod_idx` 记录这条 QP 上软件已经选定要提交到哪里，初值为 100。每个线程都有一个局部候选值 `candidate = 本段起点 + 占用的基本块数`。甲算出 `100 + 1 = 101`，乙算出 `101 + 1 = 102`。即使共享的 `ready_head` 后来变成 102，甲手里的候选值仍是 101。这两位 GPU 线程都能写设备。为了防止它们同时操作同一条 QP 的 DBR 和门铃，库让它们共用一把提交锁。谁先拿到锁，谁先检查自己还有没有必要发通知。

| 顺序 | 谁做了什么 | `prod_idx` | 软件向 UAR 发出什么通知 |
| --- | --- | --- | --- |
| 1 | 甲已把就绪位置推到 101，拿着候选值 101，在拿锁前暂停 | 100 | 无 |
| 2 | 乙把就绪位置推到 102，先拿到这条 QP 的提交锁 | 100 | 无 |
| 3 | 乙将软件记录从 100 提到 102，更新 DBR，写门铃，释放锁 | 102 | 到 102，包含 100 和 101 |
| 4 | 甲恢复，拿锁，发现自己的 101 小于已记录的 102，直接释放锁 | 102 | 无 |

甲的块 17 照常发送。**跳过的是甲迟到的那次通知。** 乙通知到 102 时，甲的位置 100 已经包含在内。若甲再写回 101，就会把较旧的位置放到较新的通知之后。

把上表里的判断写精确一些。令 `P` 表示共享的 `prod_idx`，`c` 表示当前线程的候选末端。`old = atomicMax(&P, c)` 把**更新前的 P 与本线程的 c** 作比较，把较大者写回 P，向调用者返回旧的 P。其他并发更新不能插进这次读、比较、写回之间。乙执行时 `old = 100`，写回 `max(100, 102) = 102`，因此 `102 > old` 成立。甲随后得到 `old = 102`，写回 `max(102, 101) = 102`，因此 `101 > old` 不成立。

比较大小和加锁各保护什么？分别去掉一项看看。

- **只加锁，拿到锁就写。** 甲仍可能最后拿锁。若不检查旧值，它就会在乙写完 102 后写出 101。
- **保留原子比较更新，去掉锁。** 换一种停顿位置。甲先把 P 从 100 改成 101，通过了 `101 > 100` 的判断，尚未写 DBR 就暂停。乙把 P 从 101 改成 102 并敲铃。甲回来继续执行先前通过的判断，仍可能写出旧的 101。内存里的计数始终递增，两次设备写却反了。

所以[GPU 直接敲铃的提交函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1603-L1627)把判断与设备写放进同一个临界区。下面是跨 CTA 共享时的逻辑，省略类型、地址和字节序。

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

锁保护的范围从检查一直延续到写设备。单看锁内写入者，普通的比较再更新也能说明这个逻辑。源码还存在锁外读取进度的线程，不能据此把实际原子访问直接换成普通读写。

这里软件先更新 `prod_idx`，之后才执行 MMIO。即使看到 `prod_idx = 102`，也不能单凭这个读数断言设备已收到通知。锁只覆盖这一段提交工作，甲、乙仍能并行填 WQE。若改为从填第一笔开始就持锁，就更接近第 3.2 节的 CPU 做法，代价是把填不同槽的时间也串行化。

**末端、数组下标和门铃是三个不同的量。** 完整进度 `k` 按 WQEBB 计数。队列深度为 128 时，写槽用 `k mod 128` 定位，通知设备时则在相应字段中编码 `k mod 65536`。例如 100 和 228 使用同一个物理位置，低 16 位仍分别是 100 和 228。软件用展开的计数比较进度，不能把回绕的低位直接当成永远递增的整数。

本例 GPU 向 UAR 写 8 B，其中编码了新末端低 16 位和 QPN。SQ 里一个基本块占 64 B，仍留在那里等网卡读取。第 3.2 节的 CPU 普通门铃取自 WQE 控制段开头，字段含义应分别看各自实现。参见[DBR 和门铃的写法](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1570-L1601)与[屏障的具体实现](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L186-L219)。

#### 7.5.3　通知到 102，为什么还不能覆盖 100

在第 7.5.2 节乙写完门铃的时刻，网卡可能才刚准备读取 100。此时若允许下一圈的 228 写进来，甲的指令就会被覆盖。还需要第四个位置 `cons_idx`，记录软件已根据成功完成确认可以回收的范围。

| 这条 SQ 上的事件 | 预留 `resv_head` | 连续就绪 `ready_head` | 提交记录 `prod_idx` | 可回收 `cons_idx` |
| --- | --- | --- | --- | --- |
| 开始，旧工作全已回收 | 100 | 100 | 100 | 100 |
| 乙先填完，甲仍未填完 | 102 | 100 | 100 | 100 |
| 两条均就绪，尚无人提交 | 102 | 102 | 100 | 100 |
| 乙已敲铃，尚未检查完成 | 102 | 102 | 102 | 100 |
| 已确认成功完成覆盖 101 | 102 | 102 | 102 | 102 |

这张表记录逻辑时刻的状态。对正常运行的这条由 GPU 直接提交的 SQ，把回绕计数展开后，有 `cons_idx ≤ prod_idx ≤ ready_head ≤ resv_head`。容量为 128 时，位置 `k` 可覆写旧槽的条件是 `k < cons_idx + 128`。倒数第二行代入 `228 < 228`，不成立。最后一行代入 `228 < 230`，对 229 也有 `229 < 230`。因此轮到它们时两个物理槽都可写。若只确认到末端 101，在这两个位置里就只能写 228，写 229 还得等。

**门铃次数和完成报告次数分开算。** 这里两个线程分别发起单条普通 RC put，各自都可能在本组末条 WQE 上[请求 CQ 更新](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L2170-L2197)。共用一次门铃仍能有两个完成更新。这个版本启用 [collapsed CQ](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L1176-L1188)，软件可以从最新进度判断先前的工作是否完成。若首次检查就读到了覆盖 101 的成功进度，仍可一次回收两个位置，无需逐条取回两个 `ibv_wc`。

[轮询代码](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L455-L574)把设备报告的 WQE 编号换算成不含末端的进度，并处理低位回绕。例如本轮报告 101，对应的末端就是 102。队列快满时，即便发起的是 NBI，下一次取槽也可能等在这里。[单 QP quiet](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1698-L1713)则取当时的 `ready_head` 作为等待目标，再查完成。

**若甲没敲铃就调用 `quiet`，谁让它等到完成？** 回到阈值 32 的例子。假设甲读到 `ready_head = 101`，此时 `prod_idx = 100`，乙已经取号但还没接上。甲等的是覆盖位置 100 的完成。[这段轮询](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L505-L514)会先等提交进度赶上目标，再检查设备完成计数。按这个时序，乙必须继续推进到 102 并敲铃，甲才有机会等到自己的完成。乙迟迟不推进，甲也可能卡住。

回到上表，`cons_idx = 102` 只说明 A 已回收这段 SQ 空间。第 7.2 节的应用要复用 NBI 源区，仍需完成相应的 `quiet` 并同步复用者。要再次写 B 的槽 3，还得等第 9 章的消费回执。

#### 7.5.4　如果 GPU 写不了门铃，能否保留已做的工作

刚才的锁保护了两个动作，先在内存中确认有新进度，再把这个进度写给设备。假设 GPU 能做前一个动作，却没有权限执行后一个。能否让它把进度留在内存中，由一个 CPU 线程来完成设备写？这会改变甲、乙竞争的对象，也会改变保护进度的方法。

### 7.6　NVSHMEM 仍由 GPU 填 WQE，改由 CPU 敲门铃

先固定第 7.5.2 节的两条请求、同一条 SQ 和合批阈值 1。甲负责位置 100，乙负责位置 101。两人填好并按序登记后，可以发布的区间是 `[100,102)`。网卡还要等通知。仍由 GPU 计算地址、填 WQE、检查连续就绪并在需要时读完成队列。

**这次换掉的是从「确认可提交」到「通知网卡」之间的步骤。** 第 7.5 节的 GPU 线程拿锁后亲自更新 DBR、写 UAR。现在假设 GPU 不能写 UAR，CPU 可以。NVSHMEM 的 IBGDA 后端允许改由一个 CPU 线程轮询每条队列的进度，代为更新位于主存的 DBR，再写 UAR。第 6.3 节的 IBRC 代理要读出请求里的目标 PE，再决定用哪条连接。这里 GPU 已根据目标 PE 选好通向 B 的 RC QP，把源地址、目标 MR 地址、长度和相应的 key 填进 WQE。CPU 只需要知道哪条 SQ 可以提交到哪里。

#### 7.6.1　同一条 SQ，为什么会有三份进度记录

假设甲、乙都在 A 的 GPU 上，只有一个 CPU 线程负责这条 SQ 的门铃。两者需要一处都能访问的内存来交接。把代码里分散在不同位置的三份记录放在一起看。以下字母仅用于推演，每个数都表示不包含该位置的末端。

| 记号与存储位置 | 谁更新，谁读取 | 值为 102 能说明什么 |
| --- | --- | --- |
| `P`，GPU 维护的 `mvars->tx_wq.prod_idx` | GPU 提交者更新，GPU 侧检查进度的代码也会读 | GPU 已选定提交到 102，可能还没把它传给 CPU |
| `S`，GPU 和 CPU 共享的内存位置，这条路径中由 `qp->tx_wq.bf` 指向 | GPU 发布，CPU 轮询 | CPU 下次读到这个值就能代敲到 102，可能还没读 |
| `D`，CPU 私有的 `prod_idx_cache[i]`，`i` 是该队列的编号 | CPU 写完 UAR 后记录，下一轮轮询前用来去重 | CPU 已发出到 102 的门铃写，网卡是否执行完还要看 CQ |

这里的 `S` 和 DBR 是两处内存。前者把 GPU 的决定告诉 CPU，后者由 CPU 更新给网卡使用。只要把 CPU 暂停在轮询前，就可能同时看到 `P = 102`、`S = 102`、`D = 100`。若只保留一列「已提交」，就看不出是谁还没做完自己的工作。

#### 7.6.2　甲先更新 GPU 记录，乙却先把进度交给 CPU

先把登记规则写清楚。甲负责位置 100，登记时把 `ready_head` 从 100 推到 101，手里的候选末端 `c甲 = 101`。乙负责位置 101，要等甲登记后才能把 `ready_head` 从 101 推到 102，手里的 `c乙 = 102`。这两个局部值不会随着别人更新共享变量而改变。

各线程登记后，怎样告诉 CPU？`c` 取当前线程自己的值。下面把[GPU 向 CPU 发布进度的函数](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1629-L1647)中的跨线程块路径写成伪代码。

~~~text
old = atomicMax(&P, c)         // 取回 P 的旧值，并把 max(P 的旧值, c) 写回 P
如果 c > old                   // 这次调用确实提高了 P，才尝试通知 CPU
    atomicMax_system(&S, c)   // 用 S 此刻的值和同一个 c 比较，把较大者写回 S
~~~

第二次更新用系统作用域的原子操作，目标是 CPU 也能访问的 `S`。两次操作各自不可分割，**线程可能在两次操作之间暂停**。下表只推演这个空隙对进度的影响。两个取最大值的操作都不能代替第 7.4 节中保证源数据和 WQE 可见的定序步骤。

| 时刻 | 当前执行的动作 | P | S | D |
| --- | --- | --- | --- | --- |
| 0 | 前一批已通知到 100。CPU 暂时没有轮询 | 100 | 100 | 100 |
| 1 | 甲登记到 101，更新 P，留下 `max(100,101) = 101`，得到旧值 100。`101 > 100` 成立，甲在写 S 前暂停 | 101 | 100 | 100 |
| 2 | 乙登记到 102，更新 P，留下 `max(101,102) = 102`，得到旧值 101。`102 > 101` 成立 | 102 | 100 | 100 |
| 3 | 乙更新 S，留下 `max(100,102) = 102` | 102 | 102 | 100 |
| 4 | 甲恢复，继续更新 S。它仍拿着 101，但 S 已是 102，留下 `max(102,101) = 102` | 102 | 102 | 100 |
| 5 | CPU 读到 S 为 102，大于 D 的 100，于是更新 DBR、写 UAR，随后把 D 记为 102 | 102 | 102 | 102 |

**如果第二次只做普通赋值 `S = c`，会发生什么？** 第 4 步甲会把 102 改回 101。CPU 到第 5 步才来读，就只会通知网卡取位置 100。乙的 WQE 明明填好了，若此后没有新的发布，位置 101 就可能一直等不到通知。

与第 7.5.2 节相比，甲停下来的地方变了。那一次甲在拿锁**之前**暂停，恢复时看到 `P = 102`，于是跳过通知。这一次甲在更新 P **之后**暂停，早已通过 `101 > 100` 的判断，恢复后会继续写 S。对 P 的检查不能保护另一个地址 S，第二次比较才挡住了这次回退。

#### 7.6.3　两条 WRITE 最终会敲几次门铃

[CPU 轮询代码](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492)只读取共享位置 S 的快照。若快照大于 D，就把快照中的进度写入 DBR，执行规定的写入定序，再向 UAR 写门铃，最后用同一份快照更新 D。否则这轮什么也不做。对同一条队列，发出设备写的只有这一位 CPU 提交者。

在上表的时序里，S 从 100 直接变成 102，**只敲一次**。即使 CPU 每一步都轮询，也读不到 101。要出现两次门铃，得另换一种时序，让甲在乙之前更新 S。

| GPU 对 S 的更新顺序 | CPU 依次读到的 S，初始 D 为 100 | 实际通知 |
| --- | --- | --- |
| 甲先写 101，乙再写 102，CPU 在中间轮询 | 101、102 | 两次，先交出位置 100，再交出位置 101 |
| GPU 更新顺序相同，CPU 晚一步才来 | 102、102 | 一次，同时交出两个位置。第二次读到的值等于 D |

所以通知次数同时取决于 GPU 实际发布过哪些值，以及 CPU 观察到其中哪些值。无论敲几次，网卡要执行的仍是两条 WRITE。位置 100、101 何时可以复用，仍由 GPU 按第 7.5.3 节检查成功完成进度。

#### 7.6.4　怎样辨认程序实际使用的路径

先确认传输后端是 IBGDA，再看谁处理门铃。这个版本允许共享位置 S 放在显存或主存。若 S 在显存，CPU 可以借助第 5.5 节的 GDRCopy 读取它。下面的选项改变了控制信息怎么走，两端的 128 B 仍可走显存直达。

| v3.4.5-0 的 handler | GPU 发布到何处 | 谁实际写 UAR | 一个可观察差别 |
| - | - | - | - |
| `gpu` | GPU 侧直接提交通路 | GPU | 无需逐批 CPU 代敲 |
| `cpu` | GPU 内存中的共享索引，CPU 通过 GDRCopy 读 | CPU | CPU 读显存控制量 |
| `cpu_host_memory` | 主机侧共享索引 | CPU | GPU 向主机发布控制量 |
| `auto` | 按可用能力选择 | 需查看实际选择 | 环境变量本身不能证明走哪条路 |

[固定版本参数定义](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/common/env_defs.h#L123-L154) 中 `NVSHMEM_IBGDA_NIC_HANDLER` 和 `NVSHMEM_IBGDA_FORCE_NIC_BUF_MEMTYPE` 分别用于选择门铃处理者和控制缓冲区的内存类型。确认实际配置时，还要单独检查 SQ、CQ 位于何处，业务数据注册在哪块内存上。只看进程里是否有忙轮询的 CPU 线程，不能区分 IBRC 和 CPU 代敲门铃的 IBGDA。

**回到多生产者的共同问题。** 一条队列可以由多个生产者共同填写，但消费者必须知道哪部分已经完整可读。对照甲慢、乙快的例子，可以把这项检查放在不同地方。

| 路径 | 甲、乙在哪里相遇 | 谁防止半成品被消费 | 谁通知 HCA |
| --- | --- | --- | --- |
| 第 3.2 节，两个 CPU 线程共享 SQ | 硬件 SQ | 普通 mlx5 provider 用 SQ 锁把填队列到提交串起来 | 当前持锁的 CPU 线程 |
| 第 6.3 节，IBRC 单代理写这条 SQ | GPU 到 CPU 的软件环 | CPU 按读位置检查本轮标记，恢复完整请求后才填硬件 SQ | CPU 经 provider 提交 |
| 第 7.4～7.5 节，GPU 直接敲铃的 IBGDA | GPU 直接写硬件 SQ | GPU 各自填槽，按连续前缀发布，再串行处理门铃 | 取得提交锁且带来新进度的 GPU 线程 |
| 第 7.6 节，CPU 辅助 IBGDA | GPU 仍共享硬件 SQ，另有共享进度值 | GPU 仍要排除空缺，再把递增的末端交给 CPU | CPU 只对新的进度敲铃 |

如果单个代理独占硬件 SQ，这一层没有两名提交者争着敲铃，但上游可能有许多生产者。若多个代理共写同一条 SQ，又要在这一层协调。也可以把甲、乙分到不同 QP，减少彼此等待，代价是维护更多队列和完成状态，跨队列需要的顺序也要另外保证。可对照[多 QP 的完成与排序处理](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3419-L3483)。

至此，同一行 NVSHMEM 调用已经走过三种分工。接下来遇到另一套库里的 `put`，我们还能顺着参数和队列找到最后写门铃的人吗？

## 8　换一套通信接口，怎样找出块 17 的实际发送路径

第 6、7 章一直站在 **NVSHMEM 使用者**的位置上。应用调用同一个 `nvshmem_putmem_nbi`，库可以交给 IBRC 或 IBGDA 执行。现在打开另一份程序，GPU 里写的是 `gin.put(...)`。还能沿用前面的分析吗？

先从上往下分清三层。**应用接口**规定程序员用什么来描述「槽 3」。**传输后端**决定在这台机器上由谁把描述变成网络操作。**队列操作**负责把地址和 key 写进 WQE、发布、检查完成。这三层是三项职责，有的库自己实现了其中几项，有的把队列操作交给另一个库。

有两个新名字需要放到这三层里。**NCCL** 是 NVIDIA 的通信库。它提供一组让 GPU 核函数发起跨节点通信的接口，叫 **GIN**（GPU-Initiated Networking）。我们可以在写应用的地方把 GIN 的 `put` 和 NVSHMEM 的 `put` 并排看。**GPUNetIO** 是 NVIDIA DOCA 软件开发套件中的网络编程库。它提供的 Verbs 接口能让 GPU 操作网卡队列。应用可以直接用它，通信库也可以在内部调用它。

### 8.1　从应用入手，同一份数据如何指明目的地

保持 A 的块 17、B 的槽 3、128 B 和跨节点传输。先只比较请求参数表达了什么，不假设两套接口的完成保证相同。

| 应用需要告诉库什么 | 第 6.3 节的 NVSHMEM | NCCL 的 GIN |
| --- | --- | --- |
| 发往谁 | 目标 PE 的编号 `pe_B` | 一个通信组（team），以及 B 在这个组内的成员编号（rank） |
| 写到哪里 | A 本地与 B 槽 3 对应的对称指针 | 目标窗口的句柄和槽 3 在窗口内的字节偏移 |
| 从哪里读 | A 的源指针 | 源窗口的句柄和块 17 在其中的字节偏移 |
| 传多少 | 128 B | 128 B |

这里的**窗口**是程序交给 NCCL 管理、可用句柄和偏移指认的一段内存。第 5.2 节的 BAR1 窗口则是 PCIe 设备访问显存时经过的硬件地址范围。两个「窗口」处在不同层次。

算一次目标位置。假定为 NCCL 注册的目标窗口从接收数组首字节开始，槽从 0 编号，每槽 128 B。槽 3 的窗口内偏移是 `3 × 128 = 384 B = 0x180`。第 7.2 节算出的却是 `0x1080`，因为那里从对称堆起点量。若同一数组始于堆内 `0xF00`，两者相加恰好是 `0x1080`。这是对照两种坐标原点的算例，运行任一程序都无须先运行另一套库。

下面仅摘出[GIN 的 put 接口](https://docs.nvidia.com/deeplearning/nccl/archives/nccl_2312/user-guide/docs/api/device_gin.html)里负责寻址的参数。假设源窗口直接从 `src[17]` 起算，所以源偏移为 0。实际调用还要按版本选择参与线程、通知和完成动作。

~~~text
NVSHMEM    nvshmem_putmem_nbi(&recv[3][0], &src[17][0], 128, pe_B)
NCCL GIN   gin.put(team, rank_B, dstWindow, 384, srcWindow, 0, 128, …)
~~~

两行都没有写 QPN。要找出谁操作了 QP，得向下追到本次实际选择的后端。

### 8.2　从通信库走到网卡，GPUNetIO 在哪一步出现

先沿 NCCL GIN 的第二行往下走。假设本次选用了第 7 章介绍的 GDAKI 方式，由 GPU 准备并发起网卡工作。在 [NCCL 的 GDAKI 实现](https://github.com/NVIDIA/nccl/blob/master/src/include/nccl_device/gin/gdaki/gin_gdaki.h#L40-L115)中，可以看到代码取出面向该成员的 QP、取得地址和 key，并按操作类型调用 `doca_gpu_dev_verbs_put` 等函数。到这个调用点，程序已经从 NCCL 的窗口和偏移走到了 **GPUNetIO Verbs** 的队列接口。

若运行时选中 [GIN Proxy 实现](https://github.com/NVIDIA/nccl/blob/master/src/include/nccl_device/gin/proxy/gin_proxy.h#L252-L323)，GPU 代码则会组织一份交给代理的操作描述并发布给代理。这个位置可以和第 6.3 节类比。两边都有「先请求 CPU 办事」这一步，不能据此把 NVSHMEM 的四个 8 B 单元、标记格式或等待协议搬到 NCCL。两个 NCCL 源码链接指向开发分支，核对实机时应切到所用版本。

现在再把 NVSHMEM 放回图里。第 7 章固定的 v3.4.5-0 已有自己的 IBGDA 队列实现，前面看到的 `ibgda_submit_requests` 就属于这条路。后来 NVSHMEM 又增加了一种可选后端，也能调用 GPUNetIO。图里的分叉表示不同运行配置，每次只沿一条已选路径往下读。

~~~mermaid
flowchart TD
    N["应用调用 NVSHMEM put"] --> I["IBRC（6.3）"]
    N --> B["IBGDA（第 7 章）"]
    N --> T["3.7.0 新增的 GPUNetIO 后端"]
    C["应用调用 NCCL GIN put"] --> G["GIN 的 GDAKI 后端"]
    C --> P["GIN Proxy 后端"]
    I --> H["CPU 代理处理请求"]
    P --> H
    B --> W["NVSHMEM 自己的 GPU 队列代码"]
    T -->|开启 GPU 发起| V["GPUNetIO Verbs"]
    G --> V
    W --> Q["填硬件 SQ，再按配置敲门铃"]
    V --> Q
~~~

[NVSHMEM 3.7.0 发行说明](https://docs.nvidia.com/nvshmem/release-notes-install-guide/prior-releases/release-3700.html)说明怎样选择这条新增路径。`NVSHMEM_REMOTE_TRANSPORT=gpunetio` 选择传输后端，`NVSHMEM_GPUNETIO_ENABLE_GDAKI=1` 启用其 GPU 发起功能。实际运行时还要核对[对应的 handler 和队列参数](https://docs.nvidia.com/nvshmem/api/latest/gen/env.html)。第 7 章固定的 v3.4.5-0 代码不包含这个新后端。

**为什么还需要看 GPUNetIO 里面的步骤？** 即使知道 GPU 调用了网络库，依然要区分「GPU 填指令」和「GPU 实际写 UAR」。现在只沿图中汇入 GPUNetIO Verbs 的分支向下走，仍用 RC WRITE。CPU 在初始化时准备 PD、MR、QP、CQ，借助 `doca_gpu_verbs_export_qp` 和 `doca_gpu_verbs_export_cq` 把操作队列所需的对象交给 GPU，作用对应第 7.1 节。参见 [GPUNetIO 仓库](https://github.com/NVIDIA-DOCA/gpunetio)。

应用可以调高层函数一次说明要写什么，也可用低层接口自行安排队列工作。下面把[官方示例](https://developer.nvidia.com/blog/doca-gpunetio-gda-ki-unified-gpu-networking/)中的低层操作写成单生产者伪代码，展示高层接口需要解决的问题。这里的 `dst` 和 `src` 已经分别换算成 B 端目标和 A 端源的 MR 地址，`rkey` 和 `lkey` 分别对应这两个注册段。窗口句柄和对称指针只用于上层寻址。具体 GIN 调用可能把下面几步封装在一个函数里。

~~~text
k = reserve_wq_slots(qp, 1)             // 预留一个可写基本块，假定返回 100
wqe = get_wqe_ptr(qp, k)               // 定位这条 SQ 上编号为 100 的逻辑位置
wqe_prepare_write(wqe, dst, rkey, src, lkey, 128, CQ_UPDATE)
按接口要求保证数据和描述符可见
submit(qp, k + 1)                      // 交出到 101 的工作，交给谁取决于门铃配置
poll_cq_at(send_cq, 本批对应的完成目标)   // 需要回收时，检查覆盖这条工作的成功完成
~~~

`CQ_UPDATE` 要求网卡为这项工作更新完成信息。第 7 章的取号、填槽、发布、回收在这里都能找到对应动作。具体怎样处理并发、如何表示完成目标，要看本库接口。单凭 `submit` 这个名字，仍不知道设备写由谁执行。

### 8.3　从代码判断执行者，还缺哪一条证据

假设我们已经看到 GPU 填好了位置 100。最后要查的是该 QP 实际使用的门铃处理方式。根据 [DOCA 3.6.1 API 参考](https://networking-docs.nvidia.com/doca/archive/3-6-1/gpunetio-api-reference)，选择 GPU SM 时由 GPU 直接敲铃。选择 CPU proxy 时 GPU 交出进度，CPU 还要持续调用 `doca_gpu_verbs_cpu_proxy_progress`。这个 CPU 角色更接近第 7.6 节负责门铃的辅助线程。两者如何交接进度则要按各自实现核实。

**再看两个容易误判的地方。**

**有多少线程参与调用？** 第 6.1 节中，一个 CTA 合作生产一份结果，只需要发一条请求。现在换一个任务，一个完整 warp 已经有 32 份独立数据要发。假设所选低层接口允许这样分工，每条描述符占一个基本块，代表线程一次为 32 条请求保留 `[100,132)`。lane 0 填 100，lane 1 填 101，依次到 lane 31 填 131。沿用深度 128，最后四条回绕到物理位置 0～3。

若 lane 0 先填好就直接提交 132，lane 31 还没写完，就重现了第 7.4 节的空缺。先按接口要求让所有参与者完成写入、同步并保证可见，再由约定的代表提交整段。假设之前的位置都已连续就绪，这 32 条请求只用一次通知。若另一个 warp 负责的 99 还没填完，本 warp 内同步再多次也不能越过它直接报 132。

要求整个 warp 参与的调用由全体相应线程进入，即使库内部最后只选一个 lane 写门铃。只有允许单线程调用的那一步才能由代表单独执行。也不要在同一队列上任意混用库代管索引和调用者自行维护索引的路径。

**没看到发送 DBR 更新，是否就没有敲铃？** ConnectX-8 在探测到 Reliable Doorbell 支持、创建 QP 时启用对应属性并选择 `GPU_SM_NO_DBR` 后，可以跳过发送侧 QP DBR 更新。省去一条进度写并没有取消发布顺序，也不意味着 CQ 的所有记录都不再需要。该版本还把 GPU BlueFlame 路径列为实验性，不能仅从设备代际判断程序实际启用了哪种模式。

回到本章开头的 `gin.put`。只看到这一行时，能确定 GPU 提出了写入意图。再看到它走 GDAKI 并进入 GPUNetIO Verbs，才能把「构造 WQE」填为 GPU。如果还查到这条路径实际启用了 CPU 代理门铃，才可以把「通知网卡」填为 CPU。谁检查完成，还要继续找对应的等待或轮询代码。这就是第 1.2 节四个动作在一份实际程序里的查法。

现在已经沿着 A 的提交路径走到网卡。无论 A 选了哪套库，B 的程序要读槽 3 都得有自己的依据。第 9 章回到第 5 章的 CPU 提交和第 7 章的 NVSHMEM 提交，分别给 B 补上这一环。

## 9　让 B 真正读对数据，给出两套闭环协议

A 的网卡已经发出块 17。假如 B 的 GPU 现在读槽 3，它凭什么知道 128 B 都属于这一块？即使读到了正确的开头，怎样保证读到末尾时 A 还没把它覆盖？

继续让两端网卡直接读写显存，给第 5.4 节和第 7.3 节各补一套通知与回执。第一套由 B 的 CPU 核验带立即数的 WRITE，再启动新的消费 kernel。第二套由 B 已在执行的 GPU 线程等待 NVSHMEM 信号。两套方案同时改变了提交者、通知和消费方式，时间差不能单独归给门铃。

### 9.1　先把需要的因果边写出来

槽 3 可以反复使用。令 `e` 表示它的第几次使用，称为代次。约定槽 3 的第 1 代装块 17。数据块号标识计算结果，槽号标识放置位置，代次用来区分同一位置先后收到的结果。B 先授予第 1 代的写入许可，此后 A 每写下一代都要先收到 B 对上一代的回执。

下图以 CPU 提交、非内联的 verbs 请求为例。箭头表示先决条件，分支之间没有画出的先后关系不能靠图中高低推断。

~~~mermaid
flowchart TD
    A["A 完成第 e 代生产并使 HCA 可读"] --> W["A 提交，HCA 取数并发送"]
    T["A 已获准写槽 3 的第 e 代"] --> W
    W --> R["B HCA 接受请求"]
    R --> X["A HCA 收到覆盖本请求的确认"]
    X --> S["A 核验成功发送 WC，可复用本地源区"]
    R --> P["B 取得与目标数据放置有序的通知"]
    P --> F["B 满足 GPU 读取的可见性条件"]
    F --> G["B 读取第 e 代"]
    G --> C["B 读完并归还本代 credit"]
    C --> D["A 收到回执，可写槽 3 的下一代"]
~~~

沿确认分支，A 用成功发送 WC 判断何时可以复用源区。由第 4.2 节可知，RC ACK 不能证明目标 GPU 已能读取这次写入。第 9.4 节改用 NVSHMEM 时，源区何时可复用由库的调用契约决定，应用也无须自行轮询 CQ。

沿 B 的消费分支，需要分别检查两个条件。第一，**通知必须能证明配套数据已到达要求的位置**。例如 A 先在一个 QP 发数据，再在另一个 QP 写就绪标志，若两者没有额外排序保证，B 可能先看见标志。第二，**目标 GPU 随后的读取必须能观察到这些写入**。即便传输已经按要求到达，和外部写入并发执行的 kernel 也未必满足这一条件。下面先解决通知，再看 CUDA 侧的交接。

### 9.2　协议一，CPU 提交的直接 D2RD

沿用第 5.4 节两端已注册的显存。选择单 RC QP、单硬件写入路径，不启用放宽顺序，每个槽至多有一代尚未消费完。另须确认平台保证 B 的接收完成与本次数据放置有序，足以作为第 9.3 节可见性处理的到达依据。若缺这项保证，单凭接收到立即数就不能启动消费。

A 把普通 WRITE 改成第 4.4 节的 WRITE WITH IMMEDIATE。双方约定 32 位立即数的高 16 位编码槽号，低 16 位编码代次。这是应用协议，槽 3 的实际地址仍由 A 填在 `w.wr.rdma.remote_addr` 中。下例限制在代次回绕之前，长期运行需另行约定回绕与重连规则。

1. **B 准备一个空槽和一次通知。** B 的 CPU 确认旧 kernel 已不再访问槽 3，向 RQ 预投一个接收 WR，再通过双方约定的可靠控制通道告诉 A 可以写槽 3 的第 1 代。目标 MR 承接 128 B 数据，接收 WR 供网卡报告通知，数据不会改写到这个 WR 描述的接收缓冲区里。
2. **A 等源区就绪。** A 的 CPU 在生产 kernel 之后向同一 CUDA 流记录事件，等 `cudaEventSynchronize` 成功返回。若有多条生产流，先让记录事件的流等待所有相关流。否则事件可能只覆盖部分字节的生产。
3. **A 提交，双方分别检查完成。** 沿用第 3.1 节的 `w` 及第 5.3 节换好的显存地址与 key，保留 `IBV_SEND_SIGNALED`。投递前把 `w.opcode` 改为 `IBV_WR_RDMA_WRITE_WITH_IMM`，把 `w.imm_data` 设成 `htonl((3u << 16) | 1u)`。括号内的值为 `0x00030001`，`htonl` 将它转为网络字节序。A 的 CPU 调用 `ibv_post_send` 投递这条请求。成功投递后，两端分别推进。

   - A 的 CPU 轮询发送 CQ，查到 `wr_id = 17` 的成功 WC 后可复用本地源区。这个编号只存在于 A 的记账中。
   - B 的 CPU 轮询接收 CQ，先检查 `wc.status` 表示成功，再检查 `wc.opcode` 为 `IBV_WC_RECV_RDMA_WITH_IMM` 且 `wc.wc_flags` 含 `IBV_WC_WITH_IMM`。对 `wc.imm_data` 做 `ntohl`，右移 16 位得到槽号 3，取低 16 位得到代次 1。与预期相符才继续。B 可以立即补投接收 WR，此时槽 3 仍归 B 使用。

4. **B 交给 GPU 读取。** 若轮询 CQ 和提交 CUDA 工作的是两个 CPU 线程，先通过线程间同步传递核验结果。提交线程按第 9.3 节满足可见性条件，再启动一个新的消费 kernel 读取槽 3。
5. **B 读完才归还槽。** 若只有这个 kernel 使用槽 3，B 的 CPU 可在同一流中紧跟着它记录事件，再等事件成功完成。随后经可靠控制通道回报「槽 3 第 1 代已读完」。A 核对槽号和代次后，才可向同一槽发送第 2 代，届时立即数为 `0x00030002`（转字节序前）。

例如 A 已经收到成功 WC，B 也已补投接收 WR，但 B 的消费 kernel 只读了前 64 B。此时 A 可以用原来的源区准备下一块，若立即写入槽 3，B 的后 64 B 就可能读到下一代。第 5 步的回执专门防止这件事。

若坚持用普通 WRITE，B 仍需要有序的到达证据。可以考虑在同一有序传输路径上追加能让 B 得到接收完成的通知操作，核实它覆盖前面的数据。A 看到自己的成功 WC 后再从独立 TCP 通道发一个字节，只建立了 A 端的操作顺序，尚未证明 B 的 GPU 已经可以读取。

### 9.3　CUDA 可见性究竟补哪一步

现在停在第 9.2 节第 4 步。B 的 CPU 已从接收 WC 解出槽 3、第 1 代，平台也保证对应写入已到达约定位置。还需确定谁将读取这块显存，以及外部 DMA 写入对这些读取者是否可见。

这里有两个先后相接的判断，各有自己的证据。

| 要验证的命题 | 要查的依据 | 缺少保证会怎样 |
| --- | --- | --- |
| CPU 在主存中读到接收 CQE 时，本次显存写已经到达 | 此次 HCA、平台与配置对数据写和 CQE 写的顺序保证 | 通知可能过早，此时执行一次 flush 也可能早于数据到达 |
| 已经到达的显存写对即将读取它的 GPU 可见 | CUDA 对相应读取范围的排序保证，或受支持的显式同步操作 | 读取者仍可能看见旧数据 |

下文的 CUDA 属性只回答第二行。第一行缺乏依据时，应先改用能证明到达的交付协议。

[NVIDIA 的同步说明](https://docs.nvidia.com/cuda/gpudirect-rdma/#synchronization-and-memory-ordering)指出，和外部 DMA 并发运行的 GPU 工作可能看到旧值、局部更新或乱序。把这一现象完全归结为「某一级 L2 没有被刷掉」过于具体。应用真正能依赖的是设备、映射、顺序域、同步 API 及其作用域的组合。

CUDA 上下文（context）管理 GPU 执行和内存资源。这里说的「拥有者」是拥有目标显存分配的 CUDA 上下文，与第 2.1 节打开网卡时取得的 verbs context 分属两套接口。假设 B 只在拥有者上下文中启动新 kernel。若设备原生保证外部写对拥有者有序可见，B 便可提交。否则，若平台支持 CPU 调用 flush，B 需要让该上下文成为提交线程的当前上下文，执行 flush 并确认成功，再提交。

这里的 **flush** 是让已经到达的 GPUDirect RDMA 写入在指定范围内可见的同步操作。它没有槽号、代次或「等到块 17」这样的参数。如果先做 flush，稍后第 1 代才到达，这次 flush 就不能为它提供可见性保证。

可在准备阶段按前两行选出所需范围，再按后三行确定收到通知后应执行的动作。

| 判断 | 范围或动作 |
| - | - |
| 只有拥有该显存的上下文要读 | 选择 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_OWNER` |
| 其他 CUDA 设备也要观察 | 需要更广范围时选择 `CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_ALL_DEVICES`，另查访问权限 |
| 设备属性 `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WRITES_ORDERING` 已覆盖所需范围 | 显式 flush 在此范围内为空操作，可省略 |
| 原生顺序不足，设备属性 `CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_FLUSH_WRITES_OPTIONS` 表明支持 HOST | 调用 `cuFlushGPUDirectRDMAWrites`，第一个参数指定当前上下文，第二个参数指定上面选出的范围，检查返回成功 |
| 原生顺序不足，也没有所选 flush 能力 | 改用平台明确支持的同步协议、库路径或主机中转，不能靠延长等待时间推断可见性 |

[CUDA 设备 API](https://docs.nvidia.com/cuda/archive/13.0.3/cuda-driver-api/group__CUDA__DEVICE.html)还专门说明不同硬件路径的写入可能属于不同排序域，即一条路径内的顺序保证未必覆盖另一条路径。若数据和通知走不同路径，应用要另外建立它们之间的顺序。

某些设备还支持把等待操作排入 CUDA 流，让后续工作等到指定内存值满足条件再执行。给这种等待操作附加 `CU_STREAM_WAIT_VALUE_FLUSH` 时，必须另有保证，确保相应写入在等待条件满足前已到达设备。详见[枚举与先决条件](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-driver-api/group__CUDA__TYPES.html)。

还有两个顺序问题发生在别处。传统注册路径涉及的指针属性 `CU_POINTER_ATTRIBUTE_SYNC_MEMOPS` 约束这块分配上相关 CUDA 内存操作的同步行为，避免某些本来可能异步返回的操作与外部访问冲突。它不能通知 B，也不能让已在执行的消费 kernel 自动同步。A 的单个生产线程执行内存栅栏（fence），也无法保证其他线程已经写完，仍须先同步所有生产者。

在本例中，接收 WC 核验通过、目标范围的可见性满足后，B 才提交消费 kernel。此时刚取得读取许可，第 9.2 节第 5 步要求的消费完成事件还在后面。

### 9.4　协议二，两个 GPU 用 NVSHMEM 的信号协作

如果 B 的消费 kernel 已在运行，怎样让它在槽 3 的第 1 代交付后才开始读？仍让 GPU 像第 7.3 节那样通过 IBGDA 直接敲门铃，把第 7.2 节的普通 NBI put 换成阻塞式 `nvshmem_putmem_signal`。A 的 GPU 请求把 128 B 写到 B 的槽 3，并把 B 显存中的一个 64 位信号设为 1。B 的 GPU 使用库的等待接口观察这个信号，无须等 CPU 核验接收 WC 再启动新 kernel。

[put-with-signal 契约](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)保证，按约定观察到信号更新，就能确认**这一操作配套的目的数据**已交付。此前独立发起的 put 不自动包含在内。阻塞式调用在 A 返回时，调用线程获得复用源区的许可。至于 B 何时读完，仍要靠 B 另发回执。

**先放好数据和两个信号。** 令 `pe_A`、`pe_B` 分别为两个参与者的 PE 编号。双方按第 7.2 节的方式准备对称对象，各用本地对称指针表示对应的对象。下表列出这轮真正访问的实例。信号指针类型为 `uint64_t *`，两个信号各自按 64 位对齐，信号和数据区彼此独立、互不重叠。

| 代码中的指针 | 这轮取用哪一端的对象 | 谁写、谁读 |
| - | - | - |
| `src` | A 本地可供通信使用的 128 B 源区 | A 的生产线程填入数据，供 put 取数 |
| `dst` | B 的槽 3，容量至少 128 B | A 发起 put 写入，B 的消费线程读取 |
| `ready` | B 上记录已交付代次的信号 | A 的 put 更新，B 在本地等待 |
| `credit` | A 上记录 B 已读完代次的信号 | B 反向更新，A 在本地等待 |

例如 A 的 `dst` 仍可取第 7.2 节的 `0x40001080`，与 `pe_B` 一起选中 B 的 `0x90001080`。同理，A 传入自己的对称指针 `ready` 和 `pe_B`，实际更新的是 B 上的信号。B 回执时用自己一侧的 `credit` 和 `pe_A`，实际更新 A 上的信号。下文写 `ready == 1` 或 `credit == 1`，比较的都是本地信号的值，代码传给等待函数的是信号地址。这里的 `ready` 按应用代次计数，与第 7.4 节按 SQ 基本块计数的 `ready_head` 无关。

**启动前双方确认槽 3 为空，信号已清零，初始化已完成。** 约定 `credit == 0` 授予首次写入许可，`ready == 0` 表示还没有数据可读。A 和 B 各用一个一维 CTA 管这个槽，两个 CTA 分处两块 GPU，与第 7.4 节在 A 上争用 SQ 的甲、乙不同。每端的 kernel 启动一次，在 GPU 上循环处理多代，称为常驻 kernel。

因为核函数要调用设备端等待接口，这里由参加通信的全部 PE 共同调用 [`nvshmemx_collective_launch`](https://docs.nvidia.com/nvshmem/api/latest/api/launch.html)，两端用相同的网格和线程块尺寸，核函数按本端 PE 编号进入下面对应的代码。第 6.1 节的普通启动写法只用来说明线程层级。这里若等待者占满执行资源，负责发出信号的工作却调度不上来，两端就可能一直等下去。

下面让双方各处理两代，`e = 1` 对应块 17。两端各自维护循环变量 `e`，无需同时进入下一轮。每个 CTA 只有线程 0 执行单线程通信调用，全体线程都要参加每一道块内屏障。两个应用函数 `produce_my_part` 和 `consume_my_part` 分别表示每个线程写、读自己负责的部分，合起来覆盖 128 B，返回时本线程的相应访问已经结束。

**A 先等写入许可，再发数据和就绪信号。** `NVSHMEM_CMP_EQ` 表示等待本地信号值等于指定代次。`NVSHMEM_SIGNAL_SET` 表示把远端信号设为 `e`。带信号的 put 前三个参数给出目标、源和字节数，接着给出信号地址、更新值和更新方式，最后一个参数选定两个目标对象所在的 PE。

~~~cpp
// A 的生产 CTA
const size_t n = 128;
for (uint64_t e = 1; e <= 2; ++e) {
    if (threadIdx.x == 0) {
        nvshmem_signal_wait_until(credit, NVSHMEM_CMP_EQ, e - 1);
    }
    __syncthreads();  // 全块等线程 0 取得槽 3 的本代写入许可
    produce_my_part(src, e);
    __syncthreads();  // 线程 0 等全部 128 B 写好
    if (threadIdx.x == 0) {
        nvshmem_putmem_signal(dst, src, n, ready, e, NVSHMEM_SIGNAL_SET, pe_B);
    }
    __syncthreads();  // put 已返回，其他生产线程也可复用 src
}
// 这一轮实验还要等到最后一代消费完毕
if (threadIdx.x == 0) {
    nvshmem_signal_wait_until(credit, NVSHMEM_CMP_EQ, 2);
}
__syncthreads();
~~~

**B 等本代就绪，全块读完后才发回执。** 反向只需要更新 A 上的信号，不携带另一块业务数据，使用 [NVSHMEM 的信号更新操作](https://docs.nvidia.com/nvshmem/api/latest/gen/api/signal.html)。`__syncthreads()` 只同步本 CTA，两端传递进度靠的是信号。

~~~cpp
// B 的消费 CTA
for (uint64_t e = 1; e <= 2; ++e) {
    if (threadIdx.x == 0) {
        nvshmem_signal_wait_until(ready, NVSHMEM_CMP_EQ, e);
    }
    __syncthreads();  // 其他线程等线程 0 确认本代已经交付
    consume_my_part(dst, e);
    __syncthreads();  // 线程 0 等全块读完
    if (threadIdx.x == 0) {
        nvshmemx_signal_op(credit, e, NVSHMEM_SIGNAL_SET, pe_A);
    }
    __syncthreads();  // 本块一起转入下一轮，不代表 A 已看到回执
}
~~~

**手推两代。** 表中列的是更新已在接收方生效时的信号值。A 的 put 返回时间无需与 B 的等待返回时间排出固定先后。

| 进度 | B 的 `ready` | A 的 `credit` | 下一步允许做什么 |
| - | - | - | - |
| 初始化完成 | 0 | 0 | A 的 `e = 1` 等待通过，B 仍等 1 |
| 块 17 和配套信号交付 | 1 | 0 | B 读第 1 代，A 还不能写第 2 代 |
| B 读完，第 1 代回执到达 | 1 | 1 | A 的 `e = 2` 等待通过 |
| 第 2 代和配套信号交付 | 2 | 1 | B 读第 2 代 |
| B 读完，第 2 代回执到达 | 2 | 2 | A 获得再次写槽 3 的许可 |

A 在第 2 次循环开头等的是 `credit == 1`。循环结束时，第 2 次 put 虽已返回，B 未必读完，所以 A 在循环外还等了一次 `credit == 2`。销毁对象之前仍要按库要求排空在途操作并协调两端退出。

**等号为什么不会错过某一代？** 要把 `ready` 从 `e` 推进到 `e + 1`，A 必须看到 `credit == e`。而 B 只有在看到 `ready == e` 且全块读完之后才会发这个回执。若删掉回执及对它的等待，B 第一次检查时可能已看到 `e + 1`，从此等不到 `e`。改等 `ready >= e` 能通过条件，却找不回已被覆盖的字节。上述推理假设代次不回绕。

代码选择先等回执再生产，因而第 2 代生产也会等待 B 读完。若想重叠计算，A 在上一次阻塞式 put 返回且全块同步后，就能复用 `src` 生产下一份结果。等到准备写同一目标槽时，再由线程 0 确认回执已到。

**一次调用在网卡上做了什么？** NVSHMEM v3.4.5-0 的一个 [IBGDA 快路径](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L3107-L3186)依次准备 RDMA WRITE 和更新信号的原子操作 WQE，必要时补一条空操作（NOP）形成完成点。一次调用可能占多个 WQEBB。第 9.2 节的 32 位立即数由 B 的接收完成报告，本例的 64 位信号保存在 B 的对称内存中。应用按库的交付保证判断何时可读，不依赖这条实现分支使用多少条 WQE。

| NVSHMEM 操作 | 调用者拿到的保证 | 常见误读 |
| - | - | - |
| blocking put 返回 | 调用者可复用源 | 认为 B 已经读完 |
| `put_nbi` 返回 | 已发起非阻塞操作 | 立即覆盖源，忽略后续 quiet |
| `fence` | 对相同目标 PE 的受约束操作建立交付顺序 | 当成所有 PE 和线程全局完成 |
| `quiet` | 等待契约覆盖的先前操作完成 | 当成目标 PE 收到通知或已消费 |
| `signal_wait_until` 满足 | 根据对应信号协议解释交付 | 把任意普通轮询都当成同等的同步 |

[传输调用](https://docs.nvidia.com/nvshmem/api/latest/gen/api/rma.html) · [fence 与 quiet](https://docs.nvidia.com/nvshmem/api/latest/gen/api/ordering.html) · [等待与测试](https://docs.nvidia.com/nvshmem/api/latest/gen/api/sync.html) · [CUDA 交互](https://docs.nvidia.com/nvshmem/api/latest/cuda-interactions.html)

若把示例改为带信号的 NBI，A 的线程 0 要在允许其他线程复用源区前完成相应的 `quiet`，再让全块通过本轮 put 后的屏障。多 CTA 生产要另建跨块同步，如拆成有依赖的 kernel 或使用满足条件的协作启动。若所有驻留线程块都在等待尚未调度的通知块，程序会死锁。按 NVSHMEM 对设备端同步和启动方式的约束设计进度，不能指望 `volatile`、忙等或另一个 CPU 线程上的 quiet 自动补足这些关系。

### 9.5　同一块数据，三种许可分别由谁给出？

| A 或 B 接下来要做的事 | CPU 提交、带立即数的 WRITE | GPU 直接敲门铃的 IBGDA 上的 NVSHMEM 信号协议 |
| - | - | - |
| A 复用本地源 | A 看到覆盖该非内联请求的成功 WC | 阻塞 put 返回并同步相关线程，或 NBI 完成相应 quiet 后同步复用线程 |
| B 读取槽 3 | B 的 CPU 核验接收 WC 和代次，满足可见性条件后提交消费 kernel | B 的 GPU 按库契约等到本次 ready，再同步消费线程 |
| A 覆盖槽 3 | A 收到 B 消费结束后发回的本代回执 | A 的 GPU 等到对应代次的 credit |

开头第三问的关键是最后两行之间还有一次真实的消费。即使通知已经可见、接收 WR 已经补好、A 的发送队列也已回收，B 仍可能正在计算。两套协议都把覆盖许可放在消费结束之后。接下来统计成本时，先数两者都要做的数据搬运，再把各自需要的通知和回执加回去。

## 10　把所有改变放回同一条 WRITE

现在给块 17 的通信计成本。先问把这 128 B 写到 B 需要哪些动作，再问让 B 安全读取、让 A 安全覆盖各要追加什么。第一问沿用第 1.3 节的普通 RC WRITE，关闭 inline 和 BlueFlame。第二问才引入第 9 章的协议。这样可以看清一次传输与一次完整交接各自的代价。

### 10.1　逐环节对照

先横读 ⑦ 和 ⑨。第一列让网卡读写主存，后三列都让网卡直接读写显存。再只比较后三列的 ④～⑥ 和 ⑩，看看同样的载荷路径可以由谁驱动。GPU 直接敲门铃的 IBGDA 取第 7.1 节队列在显存、GPU 直接写 UAR 的配置。

①～② 是可多次摊用的准备工作，③～⑩ 跟踪一条 WRITE，⑪～⑫ 需要额外的应用协议。行号只用于对照。⑧ 的确认与 ⑨ 的数据放置可以重叠，⑩ 和 ⑪ 也没有固定先后。

| 阶段 | H2RH | CPU 提交 D2RD | GPU 请求，IBRC 代理 | GPU 直接敲门铃的 IBGDA |
| - | - | - | - | - |
| ① 创建长期资源 | CPU 建 PD、QP、CQ、UAR | 同左，加 GPU 运行时 | CPU 另建共享请求环与代理线程 | CPU 准备设备队列、GPU 可访问的 UAR 与元数据 |
| ② 内存注册 | 两端主机页与 DMA 映射 | 两端各自导出或注册显存 | 同直接 D2RD | 同直接 D2RD，另建显存队列映射 |
| ③ 源就绪 | CPU 生产者同步 | CPU 等 GPU 事件 | GPU 同步后发布请求 | GPU 同步后准备硬件请求 |
| ④ 谁写 WQE | 用户态 provider | 用户态 provider | CPU 解析软件请求再经 provider | GPU 分配槽、查表、填段 |
| ⑤ 谁发布 | CPU DBR、MMIO | 同左 | 代理侧 CPU DBR、MMIO | GPU 确认连续就绪范围、更新 DBR、写 MMIO |
| ⑥ HCA 从哪取 WQE | 主存 SQ | 主存 SQ | 主存 SQ | 显存 SQ |
| ⑦ 源鉴权与载荷 | 本地 lkey → 主存 DMA 读 | lkey → 显存 P2P 读 | 同左 | 同左 |
| ⑧ 网络 | RC 分包、PSN、ACK 和重试 | 同一类 RC WRITE | 同左 | 同左 |
| ⑨ B 端鉴权与放置 | rkey → 主存 DMA 写 | rkey → 显存 P2P 写 | 同左 | 同左 |
| ⑩ 谁处理 A 完成 | CPU 读主存 CQ | 同左 | CPU 处理，按需通知 GPU | GPU 查完成进度与回收 |
| ⑪ B 何时可读 | 目标协议与主机内存序 | 目标协议和 GPU 可见性 | 等库保证有序的通知并同步 | 例如等本代 ready 并同步 |
| ⑫ 何时能覆盖 B | 消费后归还槽位 | 同左 | 同左 | 同左 |

**只改一端的载荷位置。** 从 CPU 提交 D2RD 出发，A 换成主存，⑦ 改为主存读，得到 H2RD。B 单独换成主存，⑨ 改为主存写，得到 D2RH。相应端的 ② 和生产或消费同步也跟着变。第 12.2 节用这两种单端替换判断哪一端更可能限速。

**保留显存载荷，改变分工。** 预制请求把 ④ 提到生产完成之前，到 ⑤ 才由 GPU 侧触发，⑩ 取决于具体的等待和回收机制。CPU 辅助的 IBGDA 把 ⑤ 拆成 GPU 发布索引、CPU 更新 DBR 并敲铃。GPUNetIO 的低层 API 允许应用显式安排 ④、⑤、⑩。GDRCopy 可以供 CPU 读取 ⑤ 中的显存索引，单凭这一点还无法判定其余各行由谁负责。

### 10.2　为 128 B 写一份总线明细

只看第 4.2、5.4、7.3 节时序图里一条独立请求，假定没有预取，并跟踪到 A 观察成功完成。先看前两列。将两端载荷改放显存后，CPU 仍在主存里填队列。再看后两列。换到 GPU 直接敲门铃的 IBGDA 后，载荷去向不变，连描述符和完成进度也在显存中交接。表中每行列一次逻辑访问的参与者和方向，实际硬件可以拆分、合并或命中缓存。

| 对象 | CPU 提交 H2RH | CPU 提交 D2RD | GPU 直接敲门铃的 IBGDA |
| - | - | - | - |
| WQE 与 DBR 写入 | CPU 写主机内存 | CPU 写主机内存 | GPU 写本地显存 |
| 设备通知 | CPU 向 NIC 写门铃 | 同左 | GPU 向 NIC 发 P2P MMIO 写 |
| 描述符获取 | HCA 读主存处的描述符 | 同左 | HCA P2P 读显存处的描述符 |
| 128 B 源数据 | HCA 读主存两段，各 64 B | HCA P2P 读 GPU 数据，分段依实际映射 | 与前列相同 |
| 128 B 目标数据 | B HCA 写主存 | B HCA P2P 写显存 | 与前列相同 |
| A 完成进度 | HCA 写主存 CQ，CPU 读 | 同左 | HCA 写显存 CQ，GPU 读 |

第 2.3 节特意选了跨页且 DMA 地址不连续的主存源，所以第一列要读两个 64 B 区间。显存映射未必有相同的页边界。两段源数据仍可装进一个网络包。CPU 写主存 DBR 是一次内存更新，另向 UAR 写门铃才是 MMIO。网络包数、逻辑访问数都不能直接用来数 PCIe 事务。

以第一列为起点，分别改变一项条件。打开 inline，CPU 将 128 B 复制进更长的 WQE，网卡省去独立的源 DMA 读。改用 BlueFlame 推送完整 WQE，门铃方向写入的字节增多，网卡可省去相应的描述符读取。若恢复 GPU 生产和消费却保留 H2RH，前后就要各加一次 128 B 拷贝和相应的同步，这就是双端暂存。

**把终点推进到 B 可读。** 第 9.2 节改用带立即数的 WRITE，还要准备 B 的接收队列（RQ）资源、核验接收完成、处理 GPU 可见性。第 9.4 节则要更新就绪信号、等待并同步消费线程，具体 IBGDA 分支还可能多出原子或 NOP 描述符。**再推进到 A 可覆盖。** 两条路径都还要等 B 消费完并送回本代回执。第 4.1 节的「一条 WQE、一次本地成功 WC」只描述原来那条主机 WRITE。

## 11　性能预测，先选计时终点

同一条 WRITE，A 的接口已经返回时，B 可能还不能读。先选定起点和终点，估算单条请求要等多久。再放开单条在途的限制，判断哪种资源会先限制吞吐。最后把通信放回计算迭代，检查提前发出数据能否缩短整轮时间。

### 11.1　四个终点各自能回答什么问题

令 t₀ 为 A 的生产者完成这 128 B 的时刻。A 的 CPU 可能稍后才通过事件得知这一点。把这段交接时间算进去，才能比较 CPU 提交与 GPU 自行发起。下表的第一项是发起方最容易打点的事件，后三项对应第 9.5 节的三种许可。

| 从 t₀ 计到 | 可观察的结束事件 | 到这里还有什么没解决 |
| - | - | - |
| 发起接口返回 | 选定的 post 或 put 调用返回 | 对代理可能只到软件入队，网卡尚未得到请求 |
| A 的源区可复用 | 非内联 verbs 的成功发送 WC，或库规定的源复用条件成立 | B 可能还未收到通知 |
| B 具备读取条件 | 本代有序通知已被观察，目标可见性和必要的线程同步已满足 | 消费者可能尚未执行第一次读取 |
| A 重新取得目标槽 | A 观察到 B 返回本代 credit | 下一代源数据可能还没生产完 |

四个时间都从 t₀ 算起，不能相加。第 9.4 节的阻塞 put 一返回，调用线程同时取得前两项，其他线程要在获知这一进度后才能复用源区。若只在调用入口和出口打点，量到的是调用耗时，还差 t₀ 到入口的等待。

取第 9.2 节 CPU 提交、带立即数的 128 B WRITE，限制为一条在途。B 已准备空槽和接收 WR。请求到达 B 的 HCA 后，沿第 4.2 节的两条分支分别追到 A 的发送完成、B 的读取许可。下式用「共同前段」表示从 t₀ 到这次单包请求被 B 的 HCA 接受所花的时间。各项只计尚未被重叠隐藏的等待。

~~~text
接口返回时间 ≈ t₀ 到 post 入口的等待 + 本次 post 调用耗时
共同前段     ≈ 生产者交接 + 排队 + 请求准备与发布 + WQE 获取
               + 源数据读取 + 单包传输与响应端接收
A 可复用源   ≈ 共同前段 + 等待覆盖本次请求的确认 + 本地 CQ 更新和观察
B 具备读条件 ≈ 共同前段 + 剩余数据放置与有序通知 + 可见性处理与必要同步
A 可覆盖目标 ≈ B 具备读条件 + 消费者调度等待 + 消费时间 + 反向 credit 延迟
~~~

这里把「具备读条件」定在消费所需的最后一项数据依赖满足的时刻。对第 9.2 节的直接写入，B 的 CPU 此时可以安全提交消费 kernel。若像第 5.1 节那样先把消费排在同一条流的 H2D 之后，提交可以更早，数据依赖要到 H2D 完成时才满足。此后到实际执行的间隔计入调度等待。若实际只能在第一条消费指令处打点，测量便还包含这段等待。接口返回时间也不能直接加到共同前段上，网卡可能在函数返回前就开始取 WQE。

换成第 6.2 节的预制请求，t₀ 之前已经完成的构造时间应从本次等待中扣除。换成第 6.3 节的代理，GPU 调用返回后尚待 CPU 处理的部分仍属于交付时间。换成第 7.3 节的路径，GPU 预留、等待连续前缀和敲铃都可能落在关键路径上。

这是依赖分解，并没有规定本地完成一定早于远端可用。一条长消息按块流水后，源读、网络、目标写大量重叠，不能把三次「总长度除以带宽」直接相加。只有完全串行的 staging 才近似在核心传输前后顺次加 D2H 和 H2D。

### 11.2　吞吐量的上界，为什么小消息最吃提交率

现在给 A 足够多的独立数据块，统计稳态下每秒成功传送的**有效载荷字节数**。先假定每块只用一条网络 WRITE，每条承载 n 字节，不计包头。10 KiB 那条 WRITE 虽然分成三个包，在这里仍算一个请求。

先看数据通路。源读、网络净载荷、目标写的可持续带宽分别记为 Bsrc、Bnet、Bdst，单位均为 B/s。每个业务字节都要经过这三处，因此吞吐不会超过其中最小者。再看控制通路。若从构造请求到提交网卡每秒最多持续送出 R 条请求，就最多送出 n × R 字节。

还有一项来自资源周转。把某种资源允许同时在途的请求数上限称为窗口，记作 W，每条从取得资源到释放平均花 T 秒。稳态每秒完成 λ 条，则平均占用数为 λ × T，至多为 W，因而 λ ≤ W / T。三类限制合起来得到

~~~text
B有效 ≤ min(Bsrc, Bnet, Bdst, n × R, n × W / T)
~~~

**同一个请求可以占用两种资源。** 假设 A 的 SQ 容得下 128 条这样的请求，B 却只发放一个可写槽。SQ 的 T 从占用队列空间计到本地可回收，目标槽的 T 从占用写入许可计到 B 消费完且 A 收到 credit。要分别计算两个 n × W / T 再取小值。即使本地立刻完成，第二条 WRITE 也要等那个唯一的槽归还。第 11.1 节的 t₀ 若晚于占用槽的时刻，直接用从 t₀ 起的时间还会漏算一段占用。

若通知或回执还有独立的处理率上限，也要换成有效字节率一同取最小值。换算时，**先问一次占用这项资源能送多少字节**。假设一次 128 B 的 put 拆成四条 32 B 的 WRITE，B 每消费整块才归还一个槽。提交速率 R 按每秒 WRITE 数计，给出的上界是 `32 × R`。目标槽按整块周转，给出的上界却是 `128 × W槽 / T槽`。反过来，若多次 put 合成一条 WRITE，换算 R 时要用合并后的字节数。

这个简化上界适合排除不可能的目标，不能预报拥塞、共享链路、缓存失效和尾部排队带来的损失。

**手算一次窗口需求。** 另设 200 Gb/s 链路，忽略协议开销，目标有效带宽取 25 GB/s。先不限制槽数和 SQ 深度，反过来求达到该目标需要的请求率和最小窗口。设回收时间 T 为 5 μs，按 `所需请求率 = 25 × 10⁹ / n`、`最小窗口 = ⌈所需请求率 × T⌉` 计算，取整前用未舍入的请求率。以 128 B 为例，每秒需 195,312,500 条，平均占用 976.5625 个位置，容量至少为 977。表中 M/s 表示每秒百万条请求。

| n | 所需请求率 | 所需最小在途数 |
| - | - | - |
| 128 B | 195.31 M/s | 977 |
| 512 B | 48.83 M/s | 245 |
| 2 KiB | 12.21 M/s | 62 |
| 10 KiB | 2.44 M/s | 13 |
| 16 KiB | 1.53 M/s | 8 |

换一项假设。若代理只能持续处理 4 M 请求/s，128 B 的有效吞吐即使无其他瓶颈也只有 0.512 GB/s。10 KiB 时同样的请求率理论上可供应 40.96 GB/s，已超过 25 GB/s 的裸链路上限。第 4.1 节里这两个尺寸都只有一条 WR，差异来自每次提交可携带的有效字节数。此时再把提交率翻倍不一定改变带宽。反过来，如果算法每发一条就必须等 B 回执，业务窗口 W 就是 1，增配 64 条队列也不会凭空产生 64 份独立工作。

**同一算法也能估算源读的限制。** 第 5.4 节中，A 的 HCA 向 GPU 发出 PCIe 读请求后还要等数据返回，这种读称为非 posted 读。硬件用标签区分尚未返回的请求。若等长读请求最多有 F 字节的数据在途，平均读返回时间为 τ 秒，则带宽受 F/τ 限制。较长的 PCIe 路径、较少可用读标签或较小有效读块都可能让 D2RH 比 H2RD 更早遇到上限。这个模型提出候选原因，不能仅凭方向差就锁定某一硬件结构。

### 11.3　每条技术路线能消掉什么成本

把第 10 章中改变的动作与上界逐一对应。暂存和显存直达主要改变数据经过的路径。换提交者主要改变从就绪到发布的等待和可持续请求率。这两类改动可以组合。下表是选择下一项测量的假设，尚未给出性能排名。

| 路线 | 最可能获益的条件 | 为什么可能更慢 | 区分原因的观察 |
| - | - | - | - |
| staging | 直连不可用、P2P 读弱、长块可流水 | 额外拷贝、同步和主存流量 | 比较不分块与双缓冲，观察 D2H/H2D 有多少时间无法重叠 |
| CPU 提交的 GDR | 载荷已在 GPU，大块且 CPU 已掌握目标 | 等 GPU 事件、CPU 调度、源端 P2P 读 | 先测 H2RD 和 D2RH，分别检查写和读 |
| 预制后触发 | 地址和长度稳定，数据就绪时间不可预测 | 模板准备、复用以及多个流共队列的等待 | 固定路由和动态路由分别测 |
| IBRC 代理 | 独立请求少，CPU 有空闲核，短请求依赖强 | 高并发代理排队、CPU 抢占或降频 | 记录代理核利用率、频率、环积压和长尾 |
| CPU 辅助 IBGDA | GPU 可填队列但不能写 UAR，许多 WQE 可合批 | GPU 仍需维护队列，CPU 仍须发现进度 | 记录索引发布到真实门铃的间隔 |
| GPU 直接敲门铃的 IBGDA | GPU 动态决定，大量独立小消息，代理已饱和 | 单线程建 WQE、锁、屏障、P2P 取 WQE、轮询占 SM | 分别扫并发、QP、批次和 quiet 频率 |
| GPUNetIO GDAKI | 能针对线程或 warp 定制队列、完成和合批范围 | 共享保护、等待或不合适的 handler 增加开销 | 对齐同一操作语义，明确控制缓冲与门铃方式 |
| GDRCopy 辅助 | 高频、短小、可长期映射的 CPU 控制访问 | CPU 读显存慢，映射成本或同步占主导 | 分开测映射、稳态写和稳态读 |

**计算通信重叠要按整个迭代计时。** 假设计算单跑 40 μs，代理通信单跑 20 μs，二者理想重叠时总时间约 40 μs。将通信移入 GPU 后即使通信缩到 12 μs，若计算因 SM、寄存器、内存带宽争用变成 47 μs，整轮就至少要 47 μs，比先前理想重叠时还长 7 μs。反过来，GPU 能在每个小块就绪时提早发出，哪怕单条请求较慢，也可能缩短末尾等待。此例是反事实算例，实际要同时记录计算独跑、通信独跑、并行运行和最后一个消费者完成的时间。

## 12　用公开实验检验五个性能问题

下面沿第 10.1 节的表做五次对照。先改 WQE 里是否带数据，再改网卡接触的内存，随后把 GPU 生产和消费之间的拷贝算进去。最后保留 GPU 端点，比较提交路径在并发传输与单次问答中的表现。每次先认清计数单位和计时终点，只在同组内比较。带宽用十进制 GB/s 或二进制 MiB/s，RTT 表示一次往返耗时。

### 12.1　主机 WRITE，inline 的分界能被看见吗

第 3.3 节有一个可以检查的预测。短消息放进 WQE 后，网卡不用另读源数据。一旦消息长到放不下，即使仍装得进一个网络包，时延也可能出现台阶。

[AMD EPYC 9006 HPC Tuning Guide，文档 73207，§7.6 表 7-5～7-7](https://docs.amd.com/api/khub/documents/dmYspIYnfq3hd3wjwSMJmw/content#page=43)给出了两节点的测试。两端使用 ConnectX-7、NDR 400 Gb/s、PCIe 5.0 ×16、MTU 4096，进程绑核，每个长度测 10000 次。固定平台扫描消息长度，分别运行单向双 QP 的 `ib_write_bw` 和来回写的 `ib_write_lat`。前者量持续吞吐，后者报告往返时间的一半。

| 消息 | 平均带宽 MiB/s | 平均 RTT/2，μs |
| - | - | - |
| 8 B | 31.25 | 1.35 |
| 128 B | 498.62 | 1.42 |
| 256 B | 995.54 | 1.95 |
| 4 KiB | 18013.19 | 2.12 |
| 16 KiB | 46967.84 | 2.49 |
| 1 MiB | 47089.55 | 24.02 |

先读时延列。测试报告的 inline 上限为 220 B，128 B 和 256 B 分居两侧，却都小于 MTU。RTT/2 从 1.42 升至 1.95 μs，与网卡开始另读源数据的解释相符。消息长度也变了，所以这 0.53 μs 不能直接当作一次 DMA 读的代价。要单独估计 inline 的净收益，可固定 128 B 和门铃方式，再开关 inline。本文第 3 章关闭它，正是为了确保能追到 lkey 取数这一步。

再读带宽列。16 KiB 已很接近 1 MiB 的吞吐，继续增大单次载荷几乎不再提高带宽。两列来自不同运行，不能把同一行的两个数相乘来反推在途数。

### 12.2　只替换一端，能定位瓶颈在哪边吗

若 A 的网卡从显存取数已经限速，第 11.2 节的最小值模型预测，D2RH 会低于 H2RH，而再把 B 换成显存时，D2RD 未必继续下降。要排除 B 自己写入过慢，还得看 H2RD。

[NVIDIA，Benchmarking GPUDirect RDMA on Modern Server Platforms，表 1 与图 9～11](https://developer.nvidia.com/blog/benchmarking-gpudirect-rdma-on-modern-server-platforms/)用 Tesla K40 与 FDR IB 测了 RC WRITE 带宽。下表按 A、B 的缓冲区位置列出作者汇总的最佳值，单位 GB/s。原文包含同时使用两条链路的双轨测试和不同 GPU 频率，不能把各列当成严格只改了一个参数的一次运行。

| 主机平台或连接方式 | H2RH | H2RD | D2RH | D2RD |
| - | - | - | - | - |
| Ivy Bridge | 12.3 | 9.8 | 3.7 | 3.7 |
| PCIe switch，PLX | 12.3 | 11.6 | 7.0 | 7.0 |

看 PLX 一行。A 仍用主存时，换成 B 写显存能到 11.6，明显高于 7.0。换成 A 读显存后，无论 B 写主存还是显存都只有 7.0。Ivy Bridge 一行也有同样的模式，两个以显存为源的结果都是 3.7。优先检查 A 的 P2P 读有依据，但仅凭表格还不能确定是读标签、返回延迟还是别的资源在限制它。改换门铃写入者也不会直接增加 PCIe 读的在途字节数。

### 12.3　GPU 到 GPU 的传输省去主机中转后快多少

上一组比较网卡接触的四种内存组合。现在固定应用两端都用 GPU 缓冲区，让通信库在直接传输和主机暂存之间切换。此时 H2RH 只是暂存方案的网络段。要评价整个方案，还得把两端拷贝及同步纳入同一测试。

[Bruel 等，IEEE Computer，2024 年 1 月，第 141 页图 6](https://frachtenberg.org/eitan/pubs/papers/bruel24%3Apredicting.pdf#page=6)在 A100 跨节点环境中使用 200 Gb/s InfiniBand、PCIe 4.0 ×16 和 Open MPI 4.1.1，运行 OSU 的 MPI 点对点带宽和时延测试。图 6(a) 比较单位时间送达的字节，直接路径带宽约为中转的 1.2～3 倍，峰值约 24 GB/s。图 6(b) 比较同长度传输耗时，小于 8 MB 时，中转耗时约为直接路径的 1.2～5 倍，大于 16 MB 时二者趋近。

因此，在这套 MPI 环境里，省去暂存可以改善端到端表现。测量同时包含库协议、拷贝调度和同步，无法单独给一条裸 WRITE 的 PCIe 操作定价。大块时延趋近与分块流水隐藏部分拷贝的解释相容。要查明到底隐藏了多少，还需固定块长、改变流水方式并给拷贝单独计时。

### 12.4　绕开代理，小消息更容易填满链路吗

现在保留 GPU 缓冲区和显存直达，改由 NVSHMEM 的两种后端提交。第 11.2 节预测，若代理每秒处理的请求数先到上限，继续增加生产者也难以提高小消息带宽。可以固定消息长度增加生产者，看吞吐何时停止增长，再看多大的消息才足以跑满链路。

[NVIDIA，2022，NVSHMEM 与 GPUDirect Async，图 3～5](https://developer.nvidia.com/blog/improving-network-performance-of-hpc-systems-using-nvidia-magnum-io-nvshmem-and-gpudirect-async/)使用四台 DGX-A100、ConnectX-6、200 Gb/s IB 和 Quantum HDR 交换机，关闭 NVLink 通信。点对点带宽测试取不同节点的两个 PE。下列两项实验均按每个 CTA 一条 QP 配置，增加 CTA 也就增加了队列。因此无法从这组数据单独算出第 7.4～7.5 节多个 CTA 共享一条 SQ 时的锁开销。

**先测连续数据块的带宽。** `shmem_put_bw` 用 `nvshmem_double_put_nbi_block` 发送固定总量的数据，这是块级接口，CTA 的线程要按约定共同调用。报告所说的单线程，指该实现内部由一个线程承担实际的跨节点发送工作。改变每块长度和 CTA 数，比较传完这些数据达到的平均带宽。IBRC 从 4 个 CTA 起，用 16 KiB 就能达到峰值，继续增加 CTA 没有进一步降低所需块长。IBGDA 用 64 个 CTA 时，2 KiB 即可达到峰值。块长小于 1 KiB 时，IBGDA 的吞吐最高为 IBRC 的 9.5 倍。这里比较的是两条路径随并行资源增加能达到的结果。

**再测单个标量写的操作率。** `shmem_p_bw` 改为每 CTA 1024 个线程，每个线程调用一次 `nvshmem_double_p` 就从寄存器发出 8 B。每秒一百万次这样的调用记作 1 MOPS。IBRC 约为 1.7 MOPS，IBGDA 在每次调用各发一条请求时最高约 180 MOPS。若同一 warp 各线程的目标地址连续且满足库的合并条件，逻辑操作率可接近 2000 MOPS。为什么它能超过网卡单独处理消息的速率？

以一个 warp 的 32 个线程各写 8 B 为例，假设这批工作只敲一次门铃。第 7 章的批量发布与这里的载荷合并可以分开数。

| 写入同样的 256 B | 逻辑写次数 | 网络 WRITE 数 | 每条载荷 n | 门铃次数 |
| - | - | - | - | - |
| 32 条 WQE 共用一次门铃 | 32 | 32 | 8 B | 1 |
| 相邻写合成一条 WRITE | 32 | 1 | 256 B | 1 |

2000 MOPS 对应约 16 GB/s 有效载荷。只有假设每次都恰好 32 合 1，才可折算成每秒约 6250 万条 WRITE，实际合并宽度还要查实现。代入第 11.2 节时，R 总按每秒网络请求数计。共用门铃有机会提高 R，合并载荷还会改变 n。两组实验都支持代理提交能力可能限制小消息吞吐，仍没有回答每发一条就等对端回复时谁更快。

### 12.5　同一平台，单条慢与吞吐高能否同时成立

[GPU-Initiated Communication: Dissecting Down to the Bone，预印本，表 2、3、5 与图 8](https://arxiv.org/abs/2610.01380)在同一套 P-IB 平台上分别做了单操作、并发带宽和消息率测试。平台使用 H200、ConnectX-7 和 200 Gb/s IB，选择与 GPU 共用 PCIe 交换机的网卡。下面分开读这三项实验。

**第一项，每次只准一条在途。** 固定一对节点，一个 GPU 线程发 8 B。表 3 报告三次独立进程运行的中位数（p50）。NVSHMEM 的公开 IBGDA 接口为每个对端配两条 RC QP。先读懂三个独立计时区间，再比较数值。

- **发起**测的是 GPU 线程从进入调用到返回的时间。IBRC 在 GPU 发布软件请求后即可返回，后续 CPU 构造 WQE 没计入。直接提交路径还要在设备侧做队列工作。
- **发起并等完成**从调用开始量到相应完成例程返回，包含前一项。NVSHMEM 的公开接口用 `nvshmem_putmem_nbi` 加 `nvshmem_quiet`，GIN GDAKI 采用一个上下文、每个对端一条 RC QP，发出 `flushAsync` 后再用 `wait` 等待完成。
- **RTT**另跑一轮问答，量到发起端观察到远端 GPU 的回答。NVSHMEM 用带信号的 put，GIN 用 `putValue` 配合信号递增。问答实验没有包含第 9 章中 B 的实际业务计算，不能直接代替真实的槽位回收时间。

| 路径 | GPU 发起调用耗时，μs | put 加相应完成等待，μs | 收到远端回答的 RTT，μs |
| - | - | - | - |
| NVSHMEM IBRC | 0.99 | 6.40 | 11.07 |
| NVSHMEM IBGDA 公共接口 | 5.31 | 11.10 | 21.50 |
| NCCL GIN GDAKI，inline | 1.60 | 6.02 | 10.50 |

在这组 NVSHMEM 测试中，IBRC 的发起只需 0.99 μs，不能据此断言它更早交付。继续看包含完成等待的 6.40 对 11.10 μs，再看问答的 11.07 对 21.50 μs，IBRC 在两个更长的计时区间里也都更快。少一次 CPU 交接并不足以抵消直接路径的其他工作。跨库还同时改变了请求形式、队列数和完成范围。

**第二项，允许多条请求并行。** 图 8 改测流水线有效带宽。作者用参考带宽 24.8 GB/s 的 90%，即 22.32 GB/s，作为接近饱和的门槛。扫描消息长度，记录第一个达到门槛的实测点。IBGDA 为 512 B，IBRC 冷态为 32 KiB，预热后为 7 KiB。论文把代理线程闲置 45 秒后的状态称为冷态，持续负载 20 秒后的状态称为热态，二者的 CPU 频率也不同。上表 IBRC 采用冷态。图 8 的生产者 CTA 数还随消息增大从 16 降至 1，这些长度不能解释为固定并发下精确的切换点。

**第三项，固定 8 B 再增加并行资源。** 表 5 采用内联写，保持多条在途，定期回收队列，最后等待余下操作完成。NVSHMEM 3.7.2 每 CTA 256 线程，每次门铃发布 32 条 WQE。从 1 条 QP、1 个 SM、256 个线程扩到 16 条 QP、16 个 SM、4096 个线程，消息率从 25.2 Mmsg/s 升至 250 Mmsg/s（每秒 2.50 亿条消息）。这组数据解释了为何单条耗时较长仍能有高吞吐。多条请求的等待可以重叠，多个生产者还能同时构造请求。代价是更多的队列与 GPU 资源。预印本的具体数字仍待独立复现。

**换一项独立研究，只复核单次问答。** [GPU-Initiated Networking for NCCL，表 III、§V-A、图 4](https://arxiv.org/pdf/2511.15076#page=10) 在 EOS 的两块 H100 上测试 put-with-signal ping-pong，节点配置 8×400 Gb/s 计算网络，NVSHMEM 3.4.5、NCCL 2.28。4～128 B 的 RTT 分别为 IBRC 16.0 μs、IBGDA 24.3 μs、GIN Proxy 18.0 μs、GIN GDAKI 16.7 μs。NVSHMEM 内部是代理较快，GIN 内部则是直接提交较快。选择路径时要比较实际运行时与信号协议。这组数据没有复核前一项研究的吞吐门槛，节点端口数也不能说明一条小消息动用了八条链路。

### 12.6　哪些判断可以带回这次 128 B 写入？

对块 17，先确认网卡是否另读这 128 B。主机测试可能将它内联，本文的基准特意保留源读。若显存直达的吞吐偏低，先用两次单端替换定位方向，再用同一 GPU 任务比较有无暂存的整段耗时。

随后检查槽 3 的复用规则。若只有这一个槽且每发一块就等 B 回执，优先测同一协议下从发起到收到回执的时间。第 12.5 节说明直接提交未必缩短一次问答。若改成许多独立的块和槽，再检查提交率和在途窗口。第 12.4～12.5 节给出了这时直接提交可能获益的证据。这些公开数据没有给出本例 128 B 完整交接的实测值。

要为自己的机器选路径，还缺四项测量。预制请求能节省多少就绪后的等待？改由 CPU 代敲门铃要付出多少代价？采用 CPU 辅助时，把共享索引放在显存或主存有什么差别？这三项分别对应第 13.2 节第二轮的三组配对。第四项是整轮计算能否提前结束，要在第三轮回到真实负载上测。

## 13　如何用最少的源码和测量验证整条路径

准备在自己的机器上回答这四个问题时，先别急着计时。同一段 `put` 可能选到不同后端。先按第 8.3 节确认运行时分派，再沿以下字段核对实际操作。测量和预期不符时，用第 13.3 节的反例区分可能的原因。

### 13.1　沿四组字段确认实际路径

把一次请求拆成四个问题。网卡从哪里取数，写到哪里，谁让它开始执行，谁认出这次交付？下表给出主机和显存两组示例。地址是教学设定，读源码时跟踪地址的来源与去向即可。

| 字段与示例值 | 从哪里开始 | 到哪里停 | 读完应能解释 |
| - | - | - | - |
| A 的源地址 | 第 3.1 节主存 `s.addr = 0x400FC0`，第 7.2 节换用源显存地址 | [用户态 provider 填段](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L1080-L1152) 与 [GPU 填段](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L637-L705) | 哪些字段最终交给 HCA，何时根本没有外部源地址 |
| B 的目标地址 | 主存 `remote_addr = 0x801080`，对称堆例为 `0x90001080` | [RC RADDR](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/qp.c#L888-L896) 和协议 RETH | 为什么 A 能写 B，却无需获知 B 的物理页 |
| 连续就绪末端 102 | [GPU submit](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/include/non_abi/device/pt-to-pt/ibgda_device.cuh#L1652-L1696) | GPU 直接写 UAR，或 [CPU 辅助线程读取进度](https://github.com/NVIDIA/nvshmem/blob/v3.4.5-0/src/modules/transport/ibgda/ibgda.cpp#L429-L492) | 取号后谁验证连续就绪，最终谁写门铃 |
| 块 17、槽 3、第 1 代 | `wr_id = 17`、立即数 `0x00030001`，或 `ready` 与 `credit` | [本地完成处理](https://github.com/linux-rdma/rdma-core/blob/v56.0/providers/mlx5/cq.c#L738-L808) 或 B 的等待 | 哪些信息只留在本地，哪一个允许读，哪一个允许覆盖 |

例如查第三行的 `qp->tx_wq.bf`。它是一个指针，先追初始化，再看写入动作。若它指向 UAR，GPU 写到的是设备寄存器。若它指向共享槽，还要找到 CPU 轮询索引并代敲门铃的代码。两次都能追到数字 102，含义只是 A 端这段队列的末端。B 端认出第 1 代要靠第四行的通知。

### 13.2　用三轮对照区分载荷、提交和迭代成本

**先验证数据。** 每轮先做正确性测试，用槽号、代次和分块编号生成确定的字节模式。测试前让双方共享一张从（槽号，代次）到块号的表。A 的 `wr_id = 17` 只留在本地，B 不能从它得知块号。若块号由运行时才决定，另在交付协议里传递它。短至 8 B 时可由双方按约定生成同长度的预期值，无须扩大消息。B 在约定的可读事件后校验所有字节，再归还槽。随机延迟消费，让 A 一度比 B 快，并覆盖跨页、跨 MTU、队列回绕和不足一批的末尾请求。只检查最后一个字节可能漏掉前半段仍属旧一代的错误。若 WC 报错、代次错误或字节不符，先排查正确性，弃用本轮性能结果。

**第一轮，分开测网卡访问和应用搬运。** 固定双机、NIC、端口、CPU 亲和性、路径 MTU 和 CPU 提交。尽量统一非内联、单 SGE、队列深度、在途数和每隔多少条请求报告一次完成（CQ moderation）。测 8 B、128 B、512 B、2 KiB、10 KiB、16 KiB、1 MiB。若用 [perftest](https://github.com/linux-rdma/perftest)，检查版本、编译时 CUDA 支持和两端实际分配的缓冲区。

1. 预先填好缓冲区。B 专门划出已授权、计时期间没有消费者的测试区，允许 A 反复写入。逐次通知、校验和归还槽位已在前面的正确性测试中单独验证。用同样数量的 WRITE，从 A 开始投递计到 A 观察到各条 QP 均已成功完成本轮工作，用总有效字节除以耗时。H2RH 对 D2RH 隔离源读方向，H2RH 对 H2RD 隔离目标写方向，最后用 D2RD 检查两端叠加。这个指标仍包含提交和完成处理，不能直接当作某一端的 PCIe 带宽。
2. 恢复两端 GPU 生产和消费，比较双端暂存与直接 D2RD。按第 11.1 节从 A 生产结束量到 B 消费所需的最后一项数据依赖满足。暂存路径在 B 的流里用紧跟 H2D 的事件标记拷贝完成。消费 kernel 可提前排在它后面，无须 CPU 等事件再提交。直达路径记录第 9.2～9.3 节通知和可见性条件均已满足的时刻。两者都计入 A 端生产后的交接。

**第二轮，保持直接 D2RD，比较提交路径。** 在相同的数据交付要求下比较 CPU verbs、IBRC、IBGDA 直接门铃、可用时的辅助门铃及 GPUNetIO。先用单个发起线程，每发一条就等完成，分开记录发起耗时、含完成等待的总耗时和另测的同协议问答 RTT。再允许多条在途，测稳定吞吐。依次改变窗口、CTA 数、QP 数，每次只变一项，记录逐请求或按批次执行 `quiet` 的区别。若设置联动或发生自动回退，按实际路径和资源报告。跨库差值包含整条路径的变化。

要验证第 7.4～7.5 节，先固定一条 QP、每个 CTA 只用一个通信线程，给同时在途的请求各分一个远端槽。先比较一个和多个 CTA，再固定 CTA 数调整每批最多发布多少条 WQE。若能插桩，分别记录取号到可写、填好到接上连续前缀、等提交锁、等回收的时间，以及实际门铃次数。若减少门铃后吞吐仍无变化，先查生产者是否在等前一段就绪或等旧槽回收。IBRC 对照组另测软件环占用与代理处理率。单凭总耗时无法分辨这几种等待。

接着按第 12.6 节前三问的顺序做配对。硬件或软件不支持时保留空项，不把不同系统的差值算作某个动作的成本。

- **配对一，预制和即时构造。** 固定目的与地址，在支持的平台上比较 CPU 即时提交和 GPU 触发预制 WQE。分别报告准备总成本、复用次数以及从数据就绪到目标可读的时间。这组测量同时改变构造时间和触发者。动态路由另测模板能否覆盖。

- **配对二，谁写门铃。** 让 GPU 生成相同的 WQE，尽量保持相同 SQ、CQ 位置、QP 数量与批大小。只切换直接门铃和 CPU 辅助。若切换时 DBR 位置等也随之变化，就把结果标成两条完整发布路径的差异。

- **配对三，索引放在哪里。** 两组都用 CPU 辅助，比较 `cpu` 与 `cpu_host_memory`。前者让 CPU 经 GDRCopy 读显存，后者让 GPU 发布到主存。记录 CPU 核的忙等时间与索引发布到敲铃的间隔，测得的是 GPU 发布与 CPU 读取的合计差异，不能据此单独给 GDRCopy 的一次读取定价。

**第三轮，整轮计算有没有提前结束？** 先固定同一计算和发送策略，替换第二轮选出的提交路径。再固定提交路径，比较每块就绪即发、按目的地聚齐再发、积累固定数量的小块后成批发送三种策略。

例如，假设 B 运行混合专家模型中的一个子网络（专家）。它要集齐本轮分给它的块才能开始计算。保留真实的路由分布，包括少数专家收到格外多的数据的情况。若块 17 是 B 所缺的最后一块，让其他块更早到达却推迟块 17 的交付，即使平均带宽提高，B 也会更晚开工。分别测计算独跑、通信独跑、两者并行。并行时从迭代开始计到最后一个消费者结束，同时记录各目标第一块和最后一个必需块可读的时刻。将并行时的计算耗时和独跑值对照，检查是否还有 GPU 资源争用。

**统一计时和报告口径。** A、B 跨机器打点，或用 GPU 与 CPU 时间戳相减，都应先校准时钟并估计误差。无法可靠对齐时在同一端计问答 RTT，保留往返口径。用 RTT/2 估单向耗时还需往返近似对称且应答处理时间可忽略。

每轮记录硬件与软件版本、拓扑、GPU/NIC 配对、实际传输后端和门铃处理方式、注册方式、控制缓冲位置、生产与消费协议、CPU 频率与核占用、GPU SM 使用和在途窗口。区分首次注册、热态与闲置后恢复。时延报告中位数（p50）和第 99 百分位（p99），吞吐同时给有效 GB/s、逻辑操作率及可获得的硬件消息计数。

### 13.3　怎样用反例推翻一个初步诊断

例如，怀疑小消息受提交率限制时，先固定每条的有效字节和完成条件。若只扩大 B 的槽位窗口就能提高吞吐，就不能把原来的吞吐上限完全归因于提交者处理不过来。下表用同样的方法，给每个初步判断安排一次能区分原因的对照。

| 现象 | 首先怀疑 | 下一项最有区分力的对照 |
| - | - | - |
| D2RH 与 D2RD 同慢，H2RD 接近主机基准 | 源端 P2P 读受限 | 先核实直连，固定读并发更换 A 的 GPU/NIC 配对，再固定配对改变读并发 |
| 直接门铃提高小包消息率，大包无变化 | 提交率提高，大包已受链路限制 | 逐步增大消息，检查链路利用率、请求率及每秒门铃数 |
| GPU 发起后单条更慢，多条更快 | 单线程填 WQE 和等待成本较高，能靠并发摊薄 | 控制相同完成范围，逐步放大 W，再扫 QP 数 |
| A 收到成功发送 WC，B 偶见半新半旧 | 通知与数据无序、消费可见性或过早复用 | 单 QP、单写路径、每槽一代、明确同步后再启动新 kernel |
| CPU 仍忙但 GPU 确实写 WQE | 辅助门铃或其他运行时线程 | 看 CPU 调用栈，区分解析完整请求、读索引后敲铃与管理事务 |
| 通信基准变快，推理迭代反而慢 | GPU 资源争用或末块延迟 | 对比计算独跑与重叠时长，画每个目标最后一块的到达时间 |

### 13.4　结论的适用边界

规范和 API 说明程序可以依赖的顺序与完成条件。固定版本源码解释其中一条分支怎样注册内存、填字段、发布和观察完成。要确认本机确实选中它，还需要运行时日志、正确性测试和计数器。

这些证据仍不足以还原某次 WQE 在 ConnectX 上的缓存命中、实际 DMA 读笔数、内部鉴权与翻译的微观先后，或特定 GPU 各级缓存的失效时刻。第 12 章的测量只适用于各自报告的条件，不能据此保证另一台机器的速度。

### 13.5　回到开头，B 什么时候能用这 128 B？

回到块 17 写入槽 3 的第 1 代。两端已注册显存，拓扑也支持相应的 P2P 读写，因而网卡可以直接搬运这 128 B。假设第 9.4 节的带信号调用选中 GPU 直接敲门铃的 IBGDA。A 的 GPU 根据源地址查 lkey，再根据目标 PE 与对称指针找到 B 的目标地址和 rkey，填好数据和信号操作的描述符，确认前面没有未就绪的队列位置后直接敲门铃。A 的网卡取数，B 的网卡把数据写进槽 3。

**B 的读取条件**是等待线程通过库的信号等待接口观察到本次 `ready == 1`，再让同一 CTA 的消费线程完成同步。这个信号与本次写入配对，按库契约证明配套数据已交付。A 的阻塞调用返回并同步生产线程，只解决 A 的源区复用。B 全体读完才发回 `credit = 1`，A 观察到它才能向槽 3 写第 2 代。

若实测发现写门铃的是 CPU，回查它读的是完整软件请求还是一个队列索引。这会改变对提交分工的判断。是否显存直达还要查载荷映射，B 能否读取和 A 能否覆盖仍要查交接协议。换一套互连，也要分别取得这三类证据。

## 14　TODO　把同一条 WRITE 迁移到华为 UB 体系

下一步计划让 A 的加速器把块 17 写入 B 的槽 3，并由 B 消费后归还槽位。这里用 WRITE 指这项远端写入任务。华为 UB 的请求格式、授权方法、发布机制及完成保证都要重新核实。下表列出待查项，不预设它们与 ConnectX 对象一一对应。

| 沿用的问题 | 要找的 UB 证据 | 能否定错误类比的最小观察 |
| - | - | - |
| 谁定位队列，谁解释源字节 | 建队列时的上下文、源地址和长度描述、内存段（Segment）的注册与设备库填入的字段 | 改变一个本地段描述，检查哪一处硬件可见字段真实变化 |
| 远端地址和权限从何而来 | A 从 B 导入的信息、网络请求字段、B 的保护与翻译规则 | 保持地址不变，比较授权描述或访问类型的变化 |
| 加速器内存如何供通信引擎访问 | 实际设备、驱动注册与映射 API、可达性和拓扑 | 先验证设备内存可直接作为载荷，再独立验证设备能否访问门铃 |
| 加速器能控制到哪一步 | 请求队列、完成队列、发布机制及 CPU 进度线程 | 区分软件代理、代敲门铃、预制触发和设备动态提交 |
| 完成以后谁能读 | 本地完成、目标通知、设备可见性与内存序规范 | 代次协议下延迟消费、跨队列和回绕测试 |
| 性能收益来自哪里 | 同任务、同计时边界的分层对照 | 分别对照载荷位置、提交者、并发窗口与目标通知，记录随之改变的其他条件 |

下一轮先沿用第 4.1 节的两种消息长度，即 128 B 和 10 KiB，分别查明 UB 实际采用的翻译粒度、分包边界和完成单位，再尝试复现第 9.4 节演示的两代槽位交接。凡是没有规范、源码或设备测量支持的步骤，先标为待验证。
```

</details>
