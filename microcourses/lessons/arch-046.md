---
title: "GPU执行流水线：指令延迟、吞吐、CUDA Core与Tensor Core"
track: arch
number: 46
date: 2026-12-04
week: 7
minutes: 16
kind: full
summary: "从流水线启动间隔推导指令吞吐，建立多执行管线资源下界，并计算CUDA Core、Tensor Core峰值及瓶颈迁移。"
tags: [GPU, Pipeline, CUDACore, TensorCore, FMA, MMA, Roofline]
diagram: mermaid
---

# GPU执行流水线：指令延迟、吞吐、CUDA Core与Tensor Core

2026年12月4日 · 第46课 · 第7周第4节 · 约16分钟（测评另计）

## 一、动机：4周期完成，为什么每周期都能接收指令？（2分钟）

第44课讨论如何找到Eligible Warp，第45课讨论能驻留多少Warp。今天追问：找到就绪指令以后，执行单元究竟能以多快的速度接收它们？

以一条教学流水线为例，运算分为4级，每级1周期。四条独立指令A、B、C、D的执行如下：

~~~text
周期        0  1  2  3  4  5  6
Stage 1     A  B  C  D  -  -  -
Stage 2     -  A  B  C  D  -  -
Stage 3     -  -  A  B  C  D  -
Stage 4     -  -  -  A  B  C  D
~~~

A在t=0启动，结果在t=4可用；B在t=1启动，结果在t=5可用。各阶段同时处理不同指令。流水线不减少单条指令的延迟，而是允许多条指令的执行重叠。

若B需要A的结果，则B不能在t=1开始。这是RAW依赖，而不是流水线入口不足。调度器可以选其他Warp，也可以由编译器安排独立指令填补空洞。

## 二、延迟、启动间隔和依赖链（3分钟）

| 符号 | 含义 |
|---|---|
| L | 启动到结果可供依赖者使用的延迟（周期） |
| I | 同一流水线相邻指令启动的最小间隔（周期） |
| n | 独立指令数量 |
| q | 可交错的独立依赖链数量 |
| μ | 流水线吞吐（指令/周期） |

本节假设一条入口、固定延迟，I与L为正整数，资源充足，第一条指令在t=0启动。对于独立指令：

$$t_j=jI,\quad t_{j,\rm ready}=jI+L.$$

所以有限批次完成时间和长期吞吐分别为

$$T_n=L+(n-1)I,\qquad \mu=\lim_{n\to\infty}\frac{n}{T_n}=\frac1I.$$

如果全部属于同一依赖链，相邻启动还须满足L，故间隔至少max(I,L)。q条独立链中每条最多每L周期发出一次，因此

$$\boxed{\mu_{\rm actual}\le\min(1/I,q/L)}.$$

完全填满单入口所需的最少独立链数为

$$q_{\min}=\lceil L/I\rceil.$$

在理想轮转模型中，该条件也充分：每隔I启动下一条链，同一条链两次启动相隔qI≥L。这里的链可来自多个Warp，也可来自同Warp的独立累加器（需编译器安排合法指令顺序）。

数值例题：L=6、I=2，8条独立指令。最后启动t=14，完成t=20；长期吞吐0.5条/周期。单依赖链8条指令在t=0,6,...,42启动，最后t=48完成。三条独立链即可按A,B,C,A,...每2周期启动。只有两条链时，可在0,2,6,8,12,14,...发出，稳态吞吐2/6=1/3。

反例：流水线深度、依赖延迟、入口间隔并不必然相等；存在结构冲突、操作数读取、可变延迟和队列阻塞时，上述模型只提供理想界限。

## 三、SM中的多种执行管线（3分钟）

~~~mermaid
flowchart TD
 A["Resident Warp / Scoreboard"] --> B["Warp Scheduler"]
 B --> C["FP32 / FP64流水线"]
 B --> D["INT / 地址计算"]
 B --> E["Load / Store"]
 B --> F["Tensor MMA"]
 B --> G["特殊函数 / SFU"]
 C --> H["结果写回与依赖解除"]
 D --> H
 E --> H
 F --> H
 G --> H
~~~

CUDA Core通常指用于标量算术的执行lane，而不是一颗完整CPU；多个lane共同处理Warp指令。Tensor Core是面向矩阵乘加的专用资源。Load/Store管线负责内存操作，SFU处理部分特殊数学函数。具体映射随GPU代际与指令类型变化，不能假定每条路径完全独立，也不能假定所有数学指令吞吐相同。

设某SM总发射上限为S条Warp指令/周期，第j类执行管线吞吐为μ_j、指令数为N_j，总指令数N=ΣN_j。任一资源在T周期内必须完成其工作量：

$$N\le ST,\qquad N_j\le\mu_jT.$$

于是

$$\boxed{T\ge\max(N/S,\max_j N_j/\mu_j,T_{\rm dep},D/BW)}.$$

T_dep为依赖关键路径下界，D/BW为物理字节与对应带宽的时间下界。各资源必须使用一致的周期口径；若多个类型共享同一管线，应为共享资源单独增加约束，而非重复计算独立容量。max是下界，不保证存在达到它的合法调度。

例题：单SM需要80条FP、40条INT、20条LD指令；S=2，三类吞吐为1、1、0.5条/周期。总发射、FP、INT、LD资源下界分别为70、80、40、40周期，故综合至少80周期。若FP吞吐翻倍，则下界变为70周期；进一步增大FP吞吐也无法消除共享发射瓶颈。真实指令依赖和端口竞争可能增加时间。

注意：GPU的Warp IPC是发出的Warp指令/周期，不能直接当作线程指令/周期或FLOP/周期。高Eligible但低发射可能来自执行管线拥塞；高Occupancy也不保证流水线满载。

## 四、CUDA Core、Tensor Core与峰值算力（3分钟）

标量FMA执行d=a×b+c。按HPC常用统计口径，一个FMA计2 FLOP，而不是两条指令；满32-lane Warp的一条标量FMA指令计64 FLOP。若部分lane被屏蔽，有用FLOP相应减少。

设GPU有M个SM，每SM有C个对应精度的算术lane，每lane每周期完成u个FMA，时钟f GHz，则

$$\boxed{P_{\rm peak}=2MCuf/1000\quad\mathrm{TFLOP/s}}.$$

教学例：80个SM、每SM 64个FP32 lane、每lane每周期1个FMA、1.5 GHz，峰值=15.36 TFLOP/s；一个SM每周期完成64个标量FMA，相当于2条满Warp FMA，而不是64条Warp指令。

真实架构例：NVIDIA A100有108个SM、6912个FP32 CUDA Core、432个Tensor Core；官方标称稠密FP32峰值19.5 TFLOP/s，TF32 Tensor为156，FP16/BF16 Tensor为312 TFLOP/s。A100 80GB SXM标称HBM带宽2039 GB/s。624 TFLOP/s是符合指定结构化稀疏条件时的FP16/BF16有效峰值，并非任意稠密计算的算力。来源见文末NVIDIA官方资料。

Tensor Core采用矩阵乘加（MMA）：

$$D_{m\times n}=A_{m\times k}B_{k\times n}+C_{m\times n}.$$

~~~text
 A (m×k)     B (k×n)       C (m×n)
     \          /             |
      +------ MMA ------------+
                 |
             D (m×n)
~~~

按每个输出执行k次FMA统计，一条矩阵操作包含

$$F_{\rm MMA}=2mnk.$$

例如PTX中的Warp级m16n8k16操作计4096 FLOP，等价于64条满32-lane标量FMA的算术工作量。矩阵片段由Warp各线程共同持有，不能再乘32；也不能把64倍算术工作量直接当作64倍速度。PTX是虚拟ISA，可能映射为不同数量的实际SASS指令；执行延迟、吞吐与精度均取决于硬件。

若教学SM每8周期可启动一条上述MMA，则矩阵吞吐为4096/8=512 FLOP/周期。若频率1.5 GHz、80个SM，理想峰值61.44 TFLOP/s。这与4个Tensor Core/SM等物理单元数量不是简单的一对一关系，不能用CUDA Core的标量公式直接计算每个Tensor Core的能力。

## 五、为什么Tensor Core峰值很高，GEMV仍然慢？（3分钟）

回顾分层Roofline。设P为同一精度和计算模式下的峰值，B为HBM带宽，D为实际物理字节数，F为FLOP数。

$$I_{\rm arith}=F/D,\qquad P_{\rm attainable}\le\min(P,BI_{\rm arith}).$$

教学GPU：标量计算峰值20 TFLOP/s，矩阵计算峰值160 TFLOP/s，HBM 2 TB/s。两种模式的ridge point分别为10、80 FLOP/B。

| 算术强度 (FLOP/B) | 标量上界 (TFLOP/s) | 矩阵上界 (TFLOP/s) |
|---:|---:|---:|
| 1 | 2 | 2 |
| 20 | 20 | 40 |
| 100 | 20 | 160 |

假设同一算法可以合法使用两种计算模式且物理流量相同，算力增加8倍并不总能提高实际性能。对于FP16权重的稠密GEMV，若每个权重仅使用一次，权重流量主导，1次FMA/2B≈1 FLOP/B。Batch增加后，若同一权重为b个向量复用，忽略激活、输出及KV Cache，算术强度近似b FLOP/B。因此小Batch Decode可能远低于Tensor Core ridge point，大Batch或Prefill的GEMM更容易利用矩阵硬件。

反例：若矩阵尺寸不匹配指令形状，Padding可能增加无效FLOP；量化解包、数据转换、布局搬运和归约也可能使用其他流水线。切换FP32到TF32/FP16/BF16还可能改变舍入误差，必须验证精度，不能只比较峰值。

## 六、实验、正确性与下一讲（2分钟）

做微基准时，固定精度、频率、工作量和输入；用单依赖链测延迟，用多独立链测稳态吞吐，扫独立链数与常驻Warp数；用不同FP/INT/LD/MMA组合观察共享发射和执行管线限制。使用cuobjdump或nvdisasm检查实际SASS，避免编译器消除测试运算。Nsight Compute可观察Scheduler Statistics、Instruction Stats、Compute Workload Analysis、Memory Workload Analysis及寄存器/Spill。高Math Pipe Throttle意味着相应执行资源可能拥塞，Long Scoreboard高不自动证明HBM饱和。计时应排除预热等无关开销，并报告测量频率及误差。

正确性：mma.sync.aligned是Warp协同矩阵操作，参与线程必须遵守相应指令约束，不能让任意lane跳过。矩阵指令的同步限定也不能替代共享内存生产者—消费者所需的内存排序；同Warp通信使用合法mask的__syncwarp，跨Warp/Block内通信使用合适的Block同步。回顾TSO：Store退休≠全局可见≠DRAM写回；经典Store Buffering的两个Load均读0可由两个Store仍滞留在各自Store Buffer解释。GPU有自己的内存模型，不能把流水线完成当成跨线程可见性保证。

核心公式：T_n=L+(n-1)I；μ≤min(1/I,q/L)；资源时间下界取各项最大值；标量峰值2MCuf/1000 TFLOP/s；MMA工作量2mnk。

下一讲：第47课（2026年12月5日，第7周第5节）《GPU同步、原子操作与Warp/Block内存作用域》，重点研究Barrier、Fence、Release/Acquire以及跨Block进展保证。

参考资料：
- [NVIDIA Ampere Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth/)
- [NVIDIA A100规格](https://www.nvidia.com/en-us/data-center/a100/)
- [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
- [PTX ISA 7.4：MMA](https://docs.nvidia.com/cuda/archive/11.4.0/parallel-thread-execution/index.html)
- [Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)

## 七、四级分级测评（100分）

首次发放仅展示题面和可选提示，不公布答案。前三题客观判分，第四题按Rubric人工审阅。

### Lv1｜延迟与吞吐（预计2分钟） · 15分

某流水线的指令延迟为12周期，启动间隔为1周期。大量操作数就绪的独立指令进入该流水线，以下哪项最准确？

A. 每12周期最多接受一条指令。
B. 可以每周期接受一条独立指令，但每条指令的结果仍需12周期。
C. 任何依赖链也可以每周期发射一条指令。
D. 只要流水线满载，单条指令延迟就变为1周期。

可选提示：分别考虑入口可用和结果可用的时刻。

### Lv2｜有限批次流水线Trace（预计4分钟） · 20分

单条流水线的启动间隔为2周期、结果延迟为7周期。9条独立指令均在t=0就绪，第一条在t=0发出，其后尽早发出。若在t发出，结果恰在t+7可用。求最后一条结果可用的时刻（周期）。

可选提示：先确定最后一条指令的启动时刻，再考虑尾部排空。

### Lv3｜多流水线瓶颈与矩阵指令（预计5分钟） · 25分

某教学SM共需发出60条FP、30条INT、30条LD Warp指令。总发射上限2条/周期；三类独立流水线的吞吐分别为1、1、0.5条/周期。忽略启动和排空，只比较资源下界。另考虑一般矩阵指令语义。选择所有正确陈述。

A. 共享发射资源给出的时间下界为60周期。
B. LD流水线也给出60周期的下界。
C. 仅将FP流水线吞吐翻倍，综合资源下界必定减半。
D. 三个流水线的资源时间必须全部相加，即使允许重叠。
E. 一个满32-lane的标量FMA Warp指令按常规计数完成64 FLOP。
F. Warp级mma.sync允许任意一半线程跳过该指令而保证结果正确。

可选提示：分别计算各资源的工作量除以容量，并检查FMA计数和MMA的参与约束。

### Lv4｜标量到Tensor Core的瓶颈迁移（预计12分钟） · 40分

教学SM的共享发射上限4条Warp指令/周期，FP、INT、LD、MMA流水线分别可接受2、2、1、1/8条指令/周期；HBM有效带宽32 B/周期。资源可理想重叠，忽略启动/排空及其他限制。原实现有2560条满32-lane FMA、1280条INT、640条LD，无MMA，HBM物理流量32768B。A（12分）：计算FLOP、各资源时间下界及综合下界。B（10分）：将标量FMA工作等量替换成m16n8k16 MMA（按2mnk计数，假设转换合法、数值精度满足要求），其余指令和流量不变。求MMA数和新的各资源下界；再将HBM流量减半，求新的综合下界及相对于原实现的理想下界比值。C（10分）：若MMA累加依赖间隔为16周期、硬件启动间隔为8周期，推导完全利用MMA流水线所需的最少独立累加链数；解释增加链数为什么可能降低Occupancy，以及比值为何不是实测加速保证。D（8分）：设计实验区分发射、执行管线、依赖和内存瓶颈；说明跨线程准备MMA输入时为什么仍需适当同步，并说明x86 TSO下Store退休不等于其他核心观察到该Store。

可选提示：先按指令类型和物理流量分别算时间下界，再检查独立链数与启动间隔。
