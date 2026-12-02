---
title: "GPU Warp Scheduler与Scoreboard：为什么大量Warp能够隐藏访存延迟？"
track: arch
number: 44
date: 2026-12-02
week: 7
minutes: 16
kind: full
summary: "从常驻Warp、依赖跟踪和调度器发射到TLP/ILP、MLP与寄存器压力。"
tags: [GPU, SIMT, Warp, Scoreboard, ILP, MLP]
diagram: mermaid
---

# GPU Warp Scheduler与Scoreboard：为什么大量Warp能够隐藏访存延迟？

2026年12月2日 · 第44课 · 第7周第2节 · 约16分钟（测评另计）

## 一、动机：等待1000周期，GPU为什么仍然可以工作？（2分钟）

上一讲学习了SIMT与分支发散。今天关注另一种浪费：Warp的下一条指令需要尚未返回的数据。假设Load在周期0发出，数据周期1000才可用。紧接的依赖ADD不能提前执行，但其他没有依赖的Warp可以工作。延迟隐藏不是缩短Load的物理延迟，而是利用等待期间的执行资源。Load在执行流水线之外保持在途状态，调度器不必等待它返回才发射其他Warp。

## 二、常驻、就绪与发射（3分钟）

~~~mermaid
flowchart TD
 A["Resident Warps：寄存器、PC等状态已分配"] --> B["Scoreboard检查依赖"]
 B --> C{"操作数与发射资源可用？"}
 C -->|"否"| D["等待：访存、依赖、同步或资源"]
 D --> B
 C -->|"是"| E["Eligible Warps"]
 E --> F["Scheduler仲裁"]
 F --> G["Issued Warp"]
 G --> B
~~~

Resident/Active Warp指已经分配在SM上的、尚未完成的Warp；Eligible Warp指当前满足发射条件的Warp；Issued Warp指真正被选中发出指令的Warp。未选中的就绪Warp仍可在以后发射。通常每个常驻Warp的逻辑寄存器状态和执行上下文在片上保留，物理寄存器文件由多个Warp共享并分配空间，而不是每个Warp都有一块独立物理芯片。切换发射对象只需选择另一个常驻上下文，不需要像OS线程切换一样先保存/恢复全部寄存器；不等同于抢占或迁移零成本。GPU也存在寄存器spill。

Scoreboard是记录尚未完成的依赖及相关可用性的硬件机制。示例（教学伪SASS）：

~~~text
LD   R1, [R0]       // R1 pending
ADD  R2, R1, R3     // RAW：等待R1
MUL  R4, R5, R6     // 独立，但经典顺序发射模型不能越过前面的阻塞ADD
~~~

可将独立MUL在语义允许时提前安排到ADD前，让它在Load等待期间发出。真实编译器和硬件对固定/可变延迟指令有不同依赖管理机制，不能把示意图当作所有GPU的RTL实现。多个Warp交错发射也不意味着单Warp具备CPU式通用乱序窗口。指令发射和指令完成是不同事件。

## 三、延迟隐藏的定量模型（4分钟）

定义每个调度器的常驻Warp数n，依赖指令的最小发射间隔L（周期），每Warp独立依赖链数q，调度器每周期最多发一条Warp指令。假设每链反复执行、固定延迟、轮转可实现、指令流水线吞吐充分、没有访存或同步等额外限制。

每条链每L周期最多发一条，nq条链的吞吐上界：

$$IPC_{sched}\le\min(1,nq/L).$$

单链时q=1。若有S个静态分区的调度器、各自有n_j条Warp上下文，则

$$IPC_{SM}\le\sum_{j=1}^{S}\min(1,n_jq/L).$$

均匀分布时，隐藏固定延迟的必要条件是每个调度器nq≥L，而不只是全SM总数足够。

例：L=4，单发射调度器，两个Warp，每个仅一条依赖链：

~~~text
cycle   0 1 2 3 | 4 5 6 7
issue   A B - - | A B - -
~~~

IPC=0.5。四个Warp则可A B C D循环，IPC=1。若只有两个Warp，但每个有两个独立累加器，可以A0 B0 A1 B1循环，每条链间隔4周期，同样满发射。这就是TLP与ILP的互补。四个这样的调度器理论共4 Warp instructions/cycle。NVIDIA CUDA指南以部分架构的4周期算术依赖、4个调度器为例，给出16个活跃Warp隐藏该延迟的条件，前提是指令吞吐、分布与依赖符合模型。

反例：总计16个Warp集中于少数调度分区、目标流水线饱和或所有Warp同时等待Barrier，仍可能出现发射空洞。IPC为Warp指令数/周期，不是每线程指令数，更不等于FLOP/s；还需检查活跃lane和指令类型。

## 四、1000周期Load：到底能否隐藏？（3分钟）

考虑简化循环，每Warp发出一次Load，随后必须等待1000周期才可发出下一条依赖指令。单调度器只有16个Warp，且每Warp只允许一个此类请求在途，前16周期可以发出16条Load，然后如果没有独立指令，仍有约984周期没有就绪Warp。真实GPU不会为每个请求都额外等待完整1000周期之后才服务下一请求；等待可能重叠，但各请求依赖的消费者仍需等自己的结果。

在更一般的教学周期模型中，若每Warp每轮有c条可发射指令，整轮最短重复间隔为T，则长期需求上界为min(1,nc/T)，其中T必须包含依赖关键路径，不能武断设为Load延迟。若一个Warp在t=0发Load，在t=L发第一条依赖计算，共c条指令且最后一条下一周期才可开始新轮，则在理想情况下T=L+c-1。更多独立计算、提前Load、软件流水线以及多个独立在途访存都可以改善延迟隐藏。

结合Little定律：如果每Warp最多q_m条Load在途，每Load产生s个物理事务，常驻Warp总数N，则在这些事务均能同时在途的假设下K≤Nq_m s。若每事务b字节、平均占用时间ell ns：

$$BW\le\min(BW_{mem},K b/\ell).$$

例：N=32，q_m=2，s=4，b=32B，ell=200ns，则K≤256，带宽上界40.96GB/s。若物理资源只提供30GB/s，额外并发不能突破30GB/s，反而可能增加排队。Warp数、Load数和内存事务数不能互换。GPU Load也可能命中L1/L2，并非每次都到HBM。

## 五、为什么不一味增加每线程计算元素？（2分钟）

用多个独立累加器、每线程处理更多元素，可以增加ILP、减少重复索引开销，甚至增加数据复用。但更多活跃变量可能增加寄存器需求，降低常驻Warp数；过多还会spill到local memory。教学SM有65536个32-bit寄存器，暂忽略分配粒度，64个Warp上限。每Warp 32线程：

$$N\le\min(64,\lfloor65536/(32r)\rfloor).$$

每线程32寄存器时可容纳64个Warp；64寄存器时最多32个Warp。实际以Block为单位分配，并受Shared Memory、线程数、分配粒度及调度分区约束。若ILP增加一倍而Warp数减半，nq可能不变；若出现spill则还可能变慢。Occupancy是常驻Warp数相对硬件上限的比例，不是每周期发射利用率。

## 六、实际诊断与正确性（2分钟）

用Nsight Compute查看SchedulerStats、WarpStateStats、MemoryWorkloadAnalysis与LaunchStats。Active多、Eligible少、发射空洞多：优先检查依赖、Barrier或资源等待。Eligible多且发射接近上限：检查执行流水线和指令数量。Long Scoreboard通常与L1TEX路径上的依赖有关，不直接证明HBM带宽饱和；Short Scoreboard常涉及非L1TEX的MIO依赖；Wait可对应固定延迟执行依赖。具体名称及定义随版本/设备而变。不要单看某个Stall比例：其他Warp可能已隐藏它。实验保持工作量、频率、数据布局及精度相同，改变独立链数、Block大小、访存工作集和同步方式，同时记录寄存器数、spill、active/eligible/issued、DRAM流量、流水线利用率与完成时间。

Scoreboard等待本Warp的寄存器结果，不提供跨Warp普通共享内存访问的同步关系。生产者写shared memory、消费者读取时，应在同Block中使用满足参与规则的__syncthreads()，或使用正确作用域的发布/获取协议。回顾CPU TSO，Store退休并不等于全局可见，DRAM写回也不等于全局可见；GPU发射、操作数就绪、跨线程可见性同样是不同概念，不能直接套用TSO。

## 七、总结与下一讲

本课核心：切换Warp是切换发射对象，而不是保存和恢复整套上下文；延迟隐藏依赖足够的独立工作，不能消除真正的数据依赖；每调度器的nq/L给出教学发射上界，Little定律给出内存并发上界。下一讲第45课（2026年12月3日）：Occupancy、Register Pressure与Shared Memory资源约束，将深入分析Block粒度与寄存器分配导致的阶梯效应。

参考：[CUDA C++ Programming Guide：Hardware Multithreading](https://docs.nvidia.com/cuda/archive/11.6.1/cuda-c-programming-guide/index.html)、[CUDA Multiprocessor Level](https://docs.nvidia.com/cuda/archive/11.7.1/cuda-c-programming-guide/index.html)、[Nsight Compute](https://docs.nvidia.com/nsight-compute/NsightCompute/)。

## 八、四级分级测评（100分）

首次不公布答案。80分及以上继续，60—79分补例，低于60分重点回顾再练，既定课号不变。

### Lv1｜常驻与就绪（15分，预计2分钟）

一个SM有16个常驻Warp，某周期其中15个等待Load返回，剩下1个操作数就绪且目标流水线可接收。单发射调度器该周期可以做什么？

A. 必须等待全部16个Warp就绪

B. 可发射就绪Warp的下一条指令，无需把等待Warp的寄存器保存到显存

C. 必须先把15个Warp从SM驱逐

D. 只要Occupancy高就一定可以每周期发射

可选提示：区分常驻、可发射和选中三个状态。

### Lv2｜单发射依赖链（20分，预计4分钟）

一个单发射调度器有6个常驻Warp，每个Warp反复执行一条依赖链指令。若在周期t发射，则同Warp下一条最早在t+10发射。所有Warp初始就绪，轮转调度，忽略其他限制。求长期稳态每周期发射的Warp指令数（instructions/cycle）。

可选提示：观察每个Warp的最小重复间隔和整组的发射容量。

### Lv3｜ILP与Scoreboard边界（25分，预计5分钟）

关于GPU延迟隐藏、Scoreboard与ILP，选择所有正确说法。

A. Scoreboard等待意味着所有SM必须停止发射。

B. 增加独立累加器可能减少同Warp RAW依赖造成的发射空洞。

C. 高Occupancy但低Eligible Warp数可能来自同步等待或长延迟依赖。

D. Long Scoreboard足以证明HBM带宽已经饱和。

E. 在固定延迟和独立性假设下，增加每Warp在途请求可以提高MLP，但可能消耗更多寄存器。

F. 只要两个Warp常驻同一SM，其普通共享内存读写就自动建立跨Warp happens-before。

可选提示：分别检查局部依赖、存储吞吐、资源成本和同步作用域。

### Lv4｜多调度器、MLP与同步综合设计（40分，预计12分钟）

A（12分）：教学SM有4个独立单发射调度器，每个静态绑定3个Warp，所有Warp初始就绪。每Warp只有一条循环依赖链，发射间隔至少8周期。构造稳态时间线并求SM IPC和发射槽利用率。B（10分）：保持Warp数不变，每Warp改为q条独立依赖链，每链间隔至少8周期，允许按程序顺序交错发射，求达到4 instructions/cycle所需最小整数q，并构造一个合法周期调度。C（10分）：另一个内存微基准有24个常驻Warp，每Warp最多4条独立Load在途，每条Load恰好产生4个32B事务，事务平均占用200ns。假设同一批事务同时在途、负载均衡、物理带宽上限80 GB/s。计算在途事务上限和物理带宽上界；若每Warp只能维持1条Load在途，重新计算。D（8分）：设计对照实验区分依赖等待、寄存器压力、HBM饱和与同步等待，至少列出四类指标；说明Scoreboard解除为何不能取代跨Warp生产者—消费者同步。

可选提示：A/B先对每个调度器建模；C把Warp、Load和事务三个单位分开；D区分依赖就绪与内存可见性。
