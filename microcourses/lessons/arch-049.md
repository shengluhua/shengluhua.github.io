---
title: "SIMD/SIMT/GPU综合复盘：从Warp发散到调度、资源、同步与Collective"
track: arch
number: 49
date: 2026-12-07
week: 7
minutes: 16
kind: full
summary: "复盘第43—48课，用分层性能模型联合分析分支发散、依赖隐藏、驻留资源、执行流水线、同步与Collective，并构造计算与数据移动之间的优化反例。"
tags: [GPU, SIMT, occupancy, scoreboard, pipeline, memory-model, collective, review]
diagram: mermaid
---

# 第49课：SIMD/SIMT/GPU综合复盘

2026年12月7日，第7周第7节复盘，约16分钟（测评另计）。进度49/84。本课不引入新的专题，而是把六讲串成一套可用于真实Kernel的诊断方法。

## 一、动机：为什么GPU算力很高，却可能大部分时间没做有效计算？（2分钟）

一条指令从程序到硬件结果，至少经过几个不同层次：任务映射决定Warp内部哪些lane有用；资源分配决定多少Warp能常驻；依赖检查决定哪些Warp就绪；调度器与执行流水线决定每周期完成多少指令；内存系统决定数据供应。正确性是独立约束，任何优化都不能破坏内存顺序或同步。

```mermaid
flowchart TD
 A["任务布局：有效lane与分支"] --> B["Block驻留：寄存器、Shared Memory"]
 B --> C["Scoreboard：操作数与依赖就绪"]
 C --> D["Scheduler：发射"]
 D --> E["执行流水线：吞吐与延迟"]
 E --> F["有效计算与数据移动"]
 G["内存模型、同步、进展"] -.约束.-> A
 G -.约束.-> C
 G -.约束.-> F
```

| 符号 | 含义 |
|---|---|
| W | Warp宽度，默认32 |
| M,U | Warp指令总数、有效lane-instruction数 |
| N,q,L | 常驻Warp数、每Warp独立链数、链间隔（周期） |
| S | 单发射调度器数 |
| D,B | 物理数据量（B）、有效带宽（B/cycle） |
| H | 严格串行额外开销（周期） |

所有算例采用明确的教学模型，不对应特定GPU实测。

## 二、计算有多少是有用的？第43课SIMT复盘（2分钟）

对于第j条Warp指令，有a_j个有效lane，总有效工作量U=Σa_j。等成本指令模型下，槽位效率为 η=U/(WM)。这不是Occupancy。

对于满Warp、两条非空分支A/B和公共路径C，若n个线程走A，则

$$
M=L_A+L_B+L_C,\quad U=nL_A+(W-n)L_B+WL_C.
$$

若某一分支为空，可以跳过其路径。独立分支概率p下，Warp发散概率为

$$
P_{div}=1-p^W-(1-p)^W.
$$

因为仅当全部走A或全部走B时不发散。若线程标签具有相关性，不能套用独立概率公式。循环次数为k_i的锁步掩码模型中，效率为 Σk_i/(W max k_i)，因为全组必须执行到最长循环结束。

算例：8个Warp，每Warp 24个快任务走8条指令、8个慢任务走24条指令，最后共同执行4条。原始M=8×(8+24+4)=288，U=8×(24×8+8×24+32×4)=4096，效率4096/9216=44.44%。若任务独立且允许重排，192个快任务组成6个纯快Warp，64个慢任务组成2个纯慢Warp。M'=6×12+2×28=128，U不变，效率100%。这是发射工作量减少2.25倍，而非真实加速2.25倍。重排可能损害访存合并或需要恢复输出顺序。

## 三、常驻、就绪、发射：第44—45课复盘（3分钟）

常驻Warp保留各自寄存器与执行状态；Eligible Warp的下一条指令满足发射条件；Issued Warp实际被选中。常驻Warp切换不需要传统软件上下文保存恢复，但寄存器与共享内存并非无限。

设Block线程数T，Warp宽32，每线程寄存器r，共享内存需求s，分配粒度G_R、G_S。则

$$
w=\lceil T/32\rceil,\quad R_b=wG_R\lceil32r/G_R\rceil,\quad S_b=G_S\lceil s/G_S\rceil.
$$

完整Block驻留上界取Block槽、线程槽、Warp槽、寄存器、共享内存各上限的最小值：

$$
b=\min(B_{max},\lfloor T_{max}/T\rfloor,\lfloor W_{max}/w\rfloor,\lfloor R/R_b\rfloor,\lfloor S_{mem}/S_b\rfloor).
$$

零共享内存时省略相应约束。Occupancy=bw/W_max。需求向上取整，容量向下取整。

每条独立链每L周期最多发射一次；对每个静态分区j有n_j个Warp、每Warp q条独立链，单发射且流水线充足：

$$
IPC_{SM}\le\sum_{j=1}^{S}\min(1,n_jq/L).
$$

均匀且可轮转时，Nq≥SL才足以填满所有调度器；不均衡时不能只看总数。

例：4个调度器、L=12，方案A有48 Warp、q=1，每调度器12条链；方案B有24 Warp、q=2，也各12条链。两者理想IPC均为4，但若最大Warp数64，Occupancy分别为75%和37.5%。B增加寄存器活跃值可能引发Spill，必须实际验证。

反例：四个调度器有24、8、8、8条独立链，L=12，总链数48，但IPC上界=1+3×8/12=3，而不是4。空闲发射槽可能出现在没有就绪Warp的分区，不能直接由其他分区填补。

## 四、从发射到执行与数据供应：第46课及跨层综合算例（4分钟）

固定流水线延迟L、启动间隔I，n条独立指令从t=0开始，则最后结果在L+(n-1)I可用；q条链的稳态吞吐上界为min(1/I,q/L)，饱和至少需ceil(L/I)条链。Latency不是Throughput。标量FMA按2 FLOP计，满32-lane Warp执行64 FLOP；矩阵MMA的m×n×k计算量为2mnk，不再乘Warp宽度。

设固定工作量有M条Warp指令，发射速率上界J（Warp指令/周期），第j类流水线需要M_j条指令、吞吐μ_j，依赖关键路径下界T_dep，物理流量D，带宽B。则

$$
T_{kernel}\ge\max(M/J,\max_j M_j/\mu_j,T_{dep},D/B).
$$

因为每种资源在T内最多处理其速率乘T的工作量。严格串行预处理H必须另加，不能直接放入max。该式是下界，不保证可达；比较实际加速必须测量。

现在将第二节的8 Warp算例扩展为同一批固定工作量的三种实现，假设发射上限2 Warp指令/周期，物理带宽32 B/cycle，其他资源不限制，Kernel内可理想重叠：

| 方案 | Warp指令 | HBM物理字节 | 串行开销 | 发射下界 | HBM下界 | 理想总时间 |
|---|---:|---:|---:|---:|---:|---:|
| 原始混合 | 288 | 2048 | 0 | 144 | 64 | 144 |
| 仅按标签重组 | 128 | 8192 | 0 | 64 | 256 | 256 |
| 重组并压紧数据布局 | 128 | 2560 | 24 | 64 | 80 | 104 |

单位：时间为周期。第三种方案相对原始的理想时间比144/104≈1.38；第二种即使不计重排成本仍变慢。原因是访存地址离散增加物理事务，瓶颈从发射转移到HBM。第三种优化后严格获益的串行开销条件是H+80<144，即H<64。物理流量是教学设定，不是由指令数直接推断。

还需区分延迟与带宽：Little定律给出在途事务限制 Kb_tx/ell（K为在途数，b_tx为每事务字节，ell为平均占用周期）。Long Scoreboard较高但HBM带宽较低可能源自依赖访存、低MLP或缓存等待，而不意味着HBM饱和。增大并发还可能增加排队延迟。

## 五、正确性必须独立证明：第47课复盘（3分钟）

| 机制 | 保证 | 不能推出 |
|---|---|---|
| Scoreboard | 本地指令依赖就绪 | 跨线程内存发布 |
| Barrier | 合法参与者会合及相应内存排序 | 任意Grid中全部Block同时驻留 |
| Fence | 调用者内存顺序及相应作用域 | 其他线程已到达 |
| Relaxed原子RMW | 相应作用域的原子更新 | 其他普通数据已发布 |
| Release/Acquire | 匹配发布获取可建立同步 | 消费者必然取得执行进展 |

屏障到达时间a_i、全部到齐后成本h，则t_release=max a_i+h，累计等待=Σ(t_release-a_i)。这是warp-cycles，不是整个Kernel时间。

消息发布：生产者写普通payload，然后release store flag；消费者acquire load读到该发布值后读payload，且作用域覆盖双方。

$$
W_{payload}\xrightarrow{sb}S_{release}\xrightarrow{sw}L_{acquire}\xrightarrow{sb}R_{payload}.
$$

传递性建立happens-before，无其他冲突写入时可保证正确读取。普通Grid内跨Block自旋仍可能因消费者占满驻留资源、生产者未被调度而无进展。可拆成同一Stream顺序Kernel，或使用满足条件的合作式启动。

### TSO易错点

初始X=Y=0，两核心分别执行STORE X=1; LOAD Y和STORE Y=1; LOAD X。x86-TSO允许双零：Store可以退休并暂留本地Store Buffer，两个不同地址Load读取共享旧值，之后Store才传播。SC禁止双零，因为 S_X < L_Y < S_Y < L_X < S_X 形成顺序环。若改为覆盖双方作用域的release/acquire原子操作，双零仍允许，因为两个Acquire都读初始值、没有获取对方发布。覆盖双方的seq_cst原子操作在该测试中禁止双零。

Store退休 ≠ 相干全局可见 ≠ DRAM写回。GPU不能直接套用x86-TSO；数据竞争的普通C++变量也不能用作合法的机器级测试。

## 六、Collective与算法选择：第48课复盘（2分钟）

| 原语 | 解决的问题 |
|---|---|
| Shuffle | Warp内交换寄存器值 |
| Ballot + Popcount | 得到参与掩码及相对排名 |
| Reduction | n个输入汇总为一个结果 |
| Scan | 每个元素得到有序前缀 |

n为2的幂且运算满足结合律时，二叉归约Work=n-1，Span=log₂n；因为每轮最多合并两组，经过d轮最多覆盖2^d个输入。Hillis–Steele inclusive Scan的Work=n log₂n-(n-1)，轮数log₂n；Blelloch exclusive Scan的Work=2(n-1)，轮数2 log₂n（不计赋值等）。32元素分别为129次/5轮和62次/10轮；若需比较同一种输出语义，应计入转换成本。更多标量工作但更少依赖轮次可能更快，需看实际Warp指令与通信。

Ballot得到掩码m，lane i的有效元素排名是popcount(m & (2^i-1))。每个非空Warp只需一次原子空间分配；不同Warp获得空间的顺序未必稳定。稳定压紧需要按原始顺序计算全局exclusive scan，令保留位b_i，输出位置p_i=Σ_{j<i}b_j。任意被保留的i<j有p_j-p_i≥1，故无冲突且保序。

边界：稀疏mask不重编号；Shuffle/Ballot的sync不提供普通内存屏障。跨Warp交换需合法Block同步。浮点加法不严格结合，非交换运算也不能任意重排。

## 七、性能诊断与下一讲（1分钟）

| 现象 | 首先检查 |
|---|---|
| 高Occupancy、低Eligible | 依赖链、Scoreboard、Barrier |
| 高Eligible、低发射 | 目标流水线、发射与共享资源 |
| 高发射、低有效计算 | 活跃lane、分支、指令组合 |
| HBM低而访存等待高 | MLP、缓存、依赖访问 |
| HBM接近饱和 | 物理字节、合并、复用 |
| 重组后变慢 | 额外流量、重排及同步 |
| 偶发错误或不终止 | 数据竞争、Scope、进展 |

使用Nsight Compute检查Scheduler Statistics、Warp Stall、Memory Workload等指标；固定工作量、精度、频率与输入，分别改变任务布局、独立链、Block Size，并检查SASS、Spill和Kernel时间。单个stall计数不能单独证明端到端瓶颈。

本周主线：有多少有用lane → 有多少常驻Warp → 有多少就绪指令 → 有多少能发射及完成 → 数据供应是否足够；独立检查同步、内存模型及执行进展。

参考：[CUDA Advanced Kernel Programming](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html)、[Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)。

下一讲：第50课（2026年12月8日，第8周第1节），《GPU Global Memory Coalescing：从Warp地址集合到Sector事务与实际HBM流量》。

## 八、四级分级测评（100分）

首次不公布答案。前三题客观判分，第四题按Rubric人工审阅。80分及以上按计划继续，60—79分补一例，低于60分重点复习再练，不改变课号。

### Lv1｜性能诊断（预计2分钟）

15分 · 单选

某Kernel的理论与实测Occupancy均接近100%，发射槽利用率却只有25%，Eligible Warp很少，Long Scoreboard较高，HBM带宽仅为峰值的20%。哪项是最合理的下一步？

A. 立即增加HBM峰值带宽，因为Long Scoreboard证明HBM饱和。

B. 检查依赖访存、缓存命中、在途请求和ILP/MLP；高常驻量不代表下一条指令就绪。

C. 强制进一步减少寄存器，必然可以使Occupancy超过100%。

D. 直接删除全部同步指令，因为发射槽低说明所有同步都没有用。

可选提示：区分资源驻留、操作数就绪和实际带宽。

### Lv2｜调度分区不均衡（预计4分钟）

20分 · 数值

教学SM有4个独立单发射调度器，静态绑定Warp数依次为8、4、2、2。每Warp有2条独立依赖链，每链最小发射间隔8周期，允许按链轮转，忽略其他限制。求稳态SM总Warp IPC（指令/周期）。

可选提示：不要先把所有独立链合并；分别计算各调度器的上界。

### Lv3｜性能与内存模型边界（预计5分钟）

25分 · 多选

考虑合法CUDA原子变量、同一设备内不同Block及普通非合作式Grid。选择所有正确陈述。

A. 只要两个方案的全局原子请求数相同，它们的执行时间就必然相同。

B. 同一GPU不同Block间，若消费者的device-scope acquire读到生产者对同一flag的device-scope release发布值，且没有其他冲突访问，则此前普通payload写入可以与后续读取建立happens-before。

C. 使用相同的正确release/acquire协议，即使生产者未获得驻留资源，也一定能保证消费者自旋结束。

D. 一个合法参与的Warp Shuffle可以交换寄存器值，但不能自动为普通共享内存访问建立所需的内存屏障。

E. 在双向Store Buffering测试中，两个acquire都读到对方原子变量的初始值时，release/acquire本身并不排除双零结果。

F. 分支任务重排只要降低Warp指令数，就必然降低端到端时间，不必检查访存流量。

可选提示：检查原子地址热点、读自关系、参与范围、执行进展及跨层成本。

### Lv4｜融合与分组的跨层优化（预计12分钟）

40分 · 开放题

教学SM有64 Warp、16 Block、2048线程、65536个32-bit寄存器、64 KiB共享内存；Warp宽32，寄存器按每Warp 256个向上对齐，共享内存按256B对齐；4个独立单发射调度器均匀分配Warp，依赖链间隔20周期，HBM有效物理带宽64 B/cycle。A与B均为256线程/Block，Grid足够大。A：32寄存器/线程、8 KiB共享内存/Block、每Warp 1条独立链、每SM固定工作量640条Warp指令、HBM物理流量4096B。B：65寄存器/线程、16 KiB共享内存/Block、每Warp 4条独立链、相同有效工作量400条Warp指令、HBM物理流量8192B。忽略启动、排空、其他瓶颈，Kernel内部各资源理想重叠。A（12分）：求两方案每Block寄存器分配、驻留Block/Warp、Occupancy及依赖限制下SM IPC。B（10分）：求发射与HBM时间下界及综合下界；B另有串行任务重组成本H，求理想模型中严格胜出条件。C（10分）：若H=80周期，B通过数据压紧使HBM流量降至4096B，但增加另一个串行成本h≥0，求优化后严格胜出条件；解释为什么降低下界不是实测加速保证。D（8分）：给出区分发散、依赖等待、HBM和Spill的对照实验；若B的重组由多个Block生成任务队列，说明如何保证发布及执行进展，避免普通Grid内的跨Block无限自旋。

可选提示：先按完整Block及分配粒度算资源，再逐调度器求IPC；严格串行的额外成本不要放入max中。
