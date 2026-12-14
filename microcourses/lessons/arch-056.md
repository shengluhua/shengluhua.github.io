---
title: "第8周复盘与第二次阶段考核：从内存一致性到GPU数据移动的统一性能模型"
track: arch
number: 56
date: 2026-12-14
week: 8
minutes: 16
kind: full
summary: "综合第5至8周内存模型、DRAM/HBM、SIMT与GPU Kernel优化，使用统一资源下界和同步证明分析跨层瓶颈。"
tags: [TSO, coherence, HBM, MLP, GPU, roofline, tiling, pipeline, phase-exam]
diagram: mermaid
---

# 第56课：第8周复盘与第二次阶段考核——从内存一致性到GPU数据移动的统一性能模型

2026年12月14日，第8周第7节复盘暨第二次阶段考核，约16分钟（测评另计）。进度56/84。

## 一、动机（2分钟）：为什么优化了访存，GPU还是不快？

一个Kernel原有100个单位计算、200个单位访存等待。减少一半HBM字节后，运行时间却不变；提高Occupancy后，运行时间反而增加。可能是延迟隐藏不足、片上请求压力、长尾或者同步开销。今天建立两个独立的判断体系：性能由资源和依赖共同限制；正确性由合法的内存顺序及执行进展决定。不能用一个体系代替另一个。

| 周 | 核心问题 |
|---|---|
| 5 一致性/内存模型/NUMA | 谁可以观察哪个写入？ |
| 6 DRAM/HBM | 物理事务如何并行服务？ |
| 7 SIMD/SIMT/GPU | 谁常驻、谁就绪、谁发射？ |
| 8 Kernel/访存 | 如何减少、重组、复用或隐藏数据移动？ |

## 二、统一数据路径与符号（2分钟）

~~~mermaid
flowchart TD
 A["有效任务与依赖图"] --> B["Warp分组和指令发射"]
 B --> C["地址集合：Sector / Bank"]
 C --> D["L1 / L2与缓存复用"]
 D --> E["HBM事务、分区和带宽"]
 F["寄存器与Shared资源"] --> B
 F --> C
 G["内存模型、同步、执行进展"] -.合法性约束.-> A
 G -.合法性约束.-> C
~~~

令 I 为Warp指令数，J 为有效发射速率，S 为上层Sector请求数，c 为Sector处理速率，V 为Shared服务轮数，u 为每周期服务轮数，D 为实际HBM字节，B 为物理带宽，K 为在途HBM事务上限，g 为每个事务字节，L 为平均占用周期，F 为FLOP数，P 为计算能力，T_dep 为依赖关键路径下界。所有资源按同一工作量、同一时间单位归一化。示例均为教学模型，不是实机测量。

## 三、从Cache到HBM：延迟与带宽是不同的（3分钟）

请求计数：一条Warp Load访问的Sector集合由各Lane字节区间的并集决定；对于自然对齐FP32及32B对齐基址，S=|{floor(index_i/8)}|。缓存命中可以减少下游字节，但无法撤销已经发生的上层请求。简化读模型 D_HBM=32 S(1-h1)(1-h2)，其中h2为L1 miss后请求的条件命中率，忽略预取、写回、合并及额外填充。CPU Cache/TLB同理：数据Cache命中和地址翻译命中是不同事件；页表遍历也可能产生访存。NUMA中远端访问还需经过互连，局部和全局带宽不能互换。

DRAM行缓冲中，Row Hit可直接发列访问，Row Conflict可能需要预充电及激活。简化无排队模型中，行已打开的访问时间为t_CL，冲突访问为t_RP+t_RCD+t_CL；真实系统还受总线、Bank组、刷新和调度约束。例如t_RP=t_RCD=14ns、t_CL=12ns，则冲突为40ns，命中12ns；70%命中的简单平均为20.4ns。HBM有许多通道及Bank，但一个依赖链仍可能只能串行等待。

Little定律 K_avg=λL。若最多K个独立在途事务，则λ≤K/L；物理字节吞吐≤Kg/L，且不超过B：

$$B_{\mathrm{eff}}\le\min(B,Kg/L),\qquad T_{\mathrm{HBM}}\ge\max(D/B,DL/(Kg)).$$

例：g=32B，L=200周期，B=32 B/cycle，K=50。有效物理带宽上界8 B/cycle，只达到峰值25%。饱和所需K≥ceil(BL/g)=200。若K不变，峰值带宽翻倍仍无收益；若请求只有1/4字节有用，则有效数据吞吐上界仅2 B/cycle。这个推导是稳态模型；有限批次有填充排空，L还会随排队变化。

## 四、第7、8周统一复盘：六种优化改变了什么？（3分钟）

| 机制 | 核心公式或不变量 | 不能推出的结论 |
|---|---|---|
| SIMT发散 | lane效率=有效槽位/(32×Warp指令数) | 效率提升等于端到端加速 |
| 调度与驻留 | IPC≤Σ min(1,n_j q/L_dep) | 高Occupancy意味着高Eligible |
| Coalescing | Sector集合并集计数 | Sector请求等于HBM字节 |
| Shared Bank | C=max_b(不同字数)，完整标量Warp固定非零步长d时C=gcd(d,32) | 同字广播也要串行32轮 |
| Register Tiling | I_s=2mn/[e(m+n)] | 逻辑读量等于SRAM物理流量 |
| 软件流水线 | τ=max(D_copy,C_compute,(L_copy+C_compute)/p) | 双缓冲必然隐藏延迟 |
| IO-aware融合 | 免去不必要的中间矩阵物化 | FLOP必然减少 |
| 不规则计算 | 连续分块额外片段≤J_chunk−1 | 均分nnz必然均分实际时间 |

其中n_j为第j个调度器的常驻Warp数，q为每Warp独立链数。Register Tiling固定mn时，m+n≥2√(mn)，但真实最优形状还受向量化、Bank布局与资源分配限制。

软件流水线：每Tile从复制发起到计算结束至少占槽L_copy+C_compute；吞吐1/τ要求平均占槽数不超过p，因此τ≥(L_copy+C_compute)/p。复制入口和计算资源也分别要求τ≥D_copy、C_compute。固定延迟且独立资源的理想模型中，按iτ发起复制、iτ+L_copy开始计算即可达到max。若D_copy≤C_compute，完全隐藏复制延迟最少需要1+ceil(L_copy/C_compute)个槽。增加槽会减少CTA驻留，因此真实C_compute未必固定。

FlashAttention的数学关键：对于非空Key集合，m=max(s)，l=Σexp(s−m)，u=Σexp(s−m)v。合并两个集合时取m'=max(m_A,m_B)，l'=exp(m_A−m')l_A+exp(m_B−m')l_B，u'同样缩放合并，输出u'/l'。在精确实数下，这就是集合并集对应的状态，因而可结合；全掩码空状态需单独处理，浮点不保证逐位一致。它减少中间数据搬运，而非改变稠密Attention的Θ(N²d)主计算量。

## 五、统一资源模型与综合算例（3分钟）

每个资源必须完成其工作量，任意可行执行时间满足：

$$T\ge\max\left(\frac{I}{J},\frac{S}{c},\frac{V}{u},\frac{F}{P},\frac{D}{B},\frac{DL}{Kg},T_{\rm dep}\right).$$

若若干阶段必须串行，各阶段下界相加，而不是全部放进同一个max。把max视为实际时间需要额外的理想重叠、资源利用和可达调度假设。

例：固定任务，一个融合Kernel与基线比较。两者HBM峰值32 B/cycle，事务32B，平均占用200周期；原有发射下界600周期，融合后800周期（额外地址计算），Shared下界分别200和300周期，其他约束不限制。

| 指标 | 基线 | 融合 |
|---|---:|---:|
| HBM物理字节 | 16000 | 8000 |
| 在途事务K | 50 | 25 |
| 峰值带宽时间 | 500 | 250 |
| MLP时间下界 | 2000 | 2000 |
| 综合下界 | 2000 | 2000 |

融合减少了50%物理字节，但可能因更高资源压力和较少独立访存导致K减半，所以时间下界不变。这不是说Occupancy减半必然使K减半，而是此例明确给定两者的K。

若通过独立请求预取将融合K提高到100，则MLP项为500周期，综合下界为800周期，瓶颈转为发射，理想下界比值为2.5。再提高K也无法改善这一模型中的800周期限制。若预取另有严格串行成本H，则融合严格优于原方案需要H<1200周期。

反例：下界减半并不证明实际时间减半；同一资源的工作量也可能因互相竞争而无法理想重叠。实际瓶颈要靠测量检验。

## 六、内存模型重点复盘（2分钟）：退休、可见、写回

在x86普通可缓存内存的机器级TSO模型中，Store→不同地址Load可以表现为重排。示例：初始X=Y=0。

| Core 0 | Core 1 |
|---|---|
| Store X=1 | Store Y=1 |
| r0=Load X | r2=Load Y |
| r1=Load Y | r3=Load X |

一种合法执行是两笔Store先进入各自FIFO Store Buffer；自身Load从Store Buffer转发得到1；交叉Load仍从共享相干状态读取0；最后两笔Store传播。因此(r0,r1,r2,r3)=(1,0,1,0)合法。

~~~mermaid
flowchart LR
 C0["Core 0：自己的X=1"] --> S0["Store Buffer X=1"]
 C1["Core 1：自己的Y=1"] --> S1["Store Buffer Y=1"]
 S0 -.尚未传播.-> M["相干共享状态 X=0,Y=0"]
 S1 -.尚未传播.-> M
 M -->|"读Y=0"| C0
 M -->|"读X=0"| C1
~~~

SC下双零会要求 S_X≺L_Y≺S_Y≺L_X≺S_X，形成顺序环。x86两侧Store与交叉Load之间均使用完整Store→Load屏障可排除双零。相干性保证同地址写入的序列一致，但不是不同地址的SC全序；Store可在ROB退休后仍缓冲，最终相干可见也不要求已写回DRAM。普通有数据竞争的C++变量不能直接当作机器级litmus test。

GPU消息发布的合法链条是 W_payload →sb Release(flag) →sw Acquire(flag) →sb R_payload。Acquire须读到对应发布，作用域覆盖双方（device scope还需同一内存同步域），没有冲突访问。原子性、内存排序、会合和进展是四个不同性质。普通Grid中的消费者若占满驻留资源，未调度生产者可能无法继续；更强内存顺序无法保证进展。可用同Stream分阶段Kernel或适当Event依赖，复用缓冲区前还要等待消费者结束。

## 七、研究实践与下一讲（1分钟）

建议按如下顺序定位瓶颈：首先固定正确性和有效工作量；随后测量DRAM字节与带宽、L1 Sector/Request、Shared Wavefront、Eligible Warp与Scoreboard、寄存器溢出及CTA尾部时间。高Occupancy低Eligible低带宽优先怀疑依赖或MLP，不应直接判断HBM饱和。提高单个指标不如降低端到端时间。对不规则网表计算，可在已就绪拓扑层进行边级并行，按目标节点max归约；不得为了均衡任务破坏前驱依赖。

复习索引：第5周TSO/MESI/NUMA，第6周DRAM/HBM，第7周SIMT与调度，第50–55课GPU访存优化。下一讲：第57课（2026-12-15，第9周第1节）《NoC与互连基础：拓扑、路由、链路带宽与延迟》，从存储系统和GPU中的局部资源扩展到片上通信，推导Hop Count、序列化延迟与Bisection Bandwidth。

参考：[Intel SDM Vol.3A §10.2.3.4](https://cdrdv2-public.intel.com/835754/253668-sdm-vol-3a.pdf#page=295)，[CUDA Best Practices](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)，[CUDA C++ Memory Model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html)，[Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)。

## 八、四级分级测评（100分）

首次不公布答案；前三题客观判分，第四题按Rubric人工评阅。80分及以上按计划进入第9周；60–79分补一个薄弱算例；低于60分重点回顾并再练，不改变既定课号。

### Lv1｜TSO与单侧MFENCE（预计2分钟）（15分）

初始X=Y=0，普通可缓存内存，x86机器级访存，无其他写入。P0执行Store X=1; MFENCE; Load Y→r0。P1执行Store Y=1; Load X→r1。关于(r0,r1)=(0,0)，哪项正确？

A. 禁止，因为一个MFENCE会清空所有核心的Store Buffer。

B. 允许，因为P1的Store仍可暂存在自己的缓冲区，P1可在P0的Store全局可见前读取X。

C. 禁止，因为Cache coherence等价于顺序一致性。

D. 允许，但前提是P0在MFENCE之后仍从自己的Store Buffer读取X的旧值。

可选提示：只约束执行MFENCE的核心，并尝试构造一条合法的事件时间线。

### Lv2｜缓存以下的MLP与有效带宽（预计4分钟）（20分）

某GPU读流在HBM侧最多有40个独立在途事务，每个事务32B，平均占用时间160周期，HBM物理带宽上限12 B/cycle。每个事务中仅8B是有效数据。假设稳态、可达到所有给定资源上界，无其他流量或瓶颈。求最大有效数据吞吐量（B/cycle）。

可选提示：先算物理事务吞吐，再按有效字节比例换算。

### Lv3｜跨层机制的适用边界（预计6分钟）（25分）

选择所有正确陈述。每个选项独立，使用课堂给定的简化模型。

A. 两个Kernel具有相同DRAM读字节数，不代表它们的L1 Sector请求数或服务轮数相同。

B. 32-bank、4B字、每Bank每轮服务一个不同字的模型中，8个连续活跃Lane读取不同字w_i=8i，其服务轮数为8。

C. 复制延迟200周期、启动间隔80周期、单计算资源每Tile耗时50周期、4个全生命周期槽的理想稳态模型中，再增加槽数也无法将Tile间隔降到80周期以下。

D. 同一设备同一内存同步域内，两个CTA之间的原子flag使用Relaxed Store和Acquire Load，即使读到该Store的值，也必然发布此前普通payload写入（无其他同步）。

E. 两个非空Attention分区的LSE分别为ln2、ln6，局部输出为1、5，则精确实数合并结果为4。

F. 普通非合作式Grid中，消费者占满所有驻留槽并自旋等待尚未驻留的生产者时，仅将flag改为Seq_cst就可保证终止。

可选提示：每个选项分别检查资源约束、地址集合、归一化权重和同步前提。

### Lv4｜不规则GPU流水线联合优化（预计15分钟）（40分）

固定一个SM等价工作量，每轮将边贡献归约到目标节点，拓扑固定。方案A按节点处理，B按边分块、局部归约再合并。参数（A/B）：Warp指令数1024/1408；上层Sector请求2048/1024；Shared服务轮数128/256；HBM物理流量32768/16384 B；独立在途HBM事务上限64/32；不可拆分关键路径700/300周期。共同参数：发射2 Warp指令/周期，Sector处理4个/周期，Shared服务1轮/周期，HBM峰值64 B/cycle，事务32B，平均占用128周期。阶段内部资源理想重叠，取max作为理想时间；B另有每轮严格串行的合并成本120周期（含全部额外流量），一次性预处理2400周期。其余开销忽略。
A（12分）：推导MLP项并计算两方案每项下界及每轮总时间（不含一次性成本），指出瓶颈。
B（10分）：只将B的独立在途事务上限改为整数K，其他参数不变。求B每轮严格优于A所需最小K；当K=64时，求B包含预处理后总时间严格优于A的最少迭代轮数。
C（10分）：为含空节点及长扇入节点的CSR式入边表设计均衡分块和两阶段max归约，推导非空行数R+、非空连续Chunk数J下额外片段不超过J-1的证明；说明空节点语义（可选-∞或明确定义的源节点初值）及拓扑前驱就绪条件。
D（8分）：给出无数据竞争的GPU阶段依赖方案和缓冲区复用条件；解释为什么仅有原子flag或更强排序不能保证普通Grid进展；设计至少三组受控实验检验MLP、局部性和负载长尾，解释下界为何不是实测速度保证。

可选提示：先统一到同一层级的物理字节与事务，再区分每轮和一次性串行成本。片段计数可用两个区间分割的公共细分。
