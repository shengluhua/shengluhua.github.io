---
title: "Occupancy、Register Pressure与Shared Memory资源约束"
track: arch
number: 45
date: 2026-12-03
week: 7
minutes: 16
kind: full
summary: "推导完整Block驻留约束、寄存器分配悬崖、ILP与TLP权衡以及Grid尾波效应。"
tags: [GPU, Occupancy, Register, SharedMemory, ILP, TLP]
diagram: mermaid
---

# Occupancy、Register Pressure与Shared Memory资源约束

2026年12月3日 · 第45课 · 第7周第3节 · 约16分钟（测评另计）

## 一、动机：为什么多一个寄存器可能让GPU慢下来？（2分钟）

昨天我们得到单发射调度器的依赖吞吐上界 min(1,nq/L)，其中n是常驻Warp数，q是每Warp独立依赖链数，L是依赖间隔。今天追问：n由什么决定？

GPU不是在每次切换Warp时重新分配寄存器，而是让多个Warp的状态同时常驻SM。每个Block进入SM时需要预留寄存器、共享内存、Warp槽位和Block槽位；即使它因Load或Barrier等待，这些资源通常仍被占用。

Occupancy定义为常驻Warp数与硬件最大常驻Warp数之比。理论Occupancy根据资源限制计算；实际Occupancy是执行期间观测的活跃Warp比例。它既不是活跃lane比例，也不是发射槽利用率或算力利用率。

## 二、完整Block驻留：一个整数资源分配问题（3分钟）

| 符号 | 含义 | 教学SM参数 |
|---|---|---:|
| W | Warp宽度 | 32线程 |
| Wmax | 最大常驻Warp数 | 64 |
| Bmax | 最大常驻Block数 | 16 |
| Tmax | 最大常驻线程数 | 2048 |
| R | 32-bit寄存器总数 | 65536 |
| S | 可用共享内存 | 64 KiB |
| G_R | 每Warp寄存器分配粒度 | 256个寄存器 |
| G_S | 每Block共享内存分配粒度 | 256 B |

设每Block线程数为T，每线程逻辑寄存器数为r，静态与动态共享内存合计为s字节。假定T为32的整数倍，T≤1024，参数合法，忽略物理分区、保留空间及其他实现限制。ceil表示向上取整，floor表示向下取整。

每Block的Warp数：

$$w=\lceil T/W\rceil.$$

每Warp实际分配的寄存器数：

$$R_w=G_R\left\lceil \frac{Wr}{G_R}\right\rceil.$$

完整Block的实际资源需求：

$$R_b=wR_w,\quad S_b=G_S\left\lceil\frac{s}{G_S}\right\rceil.$$

各资源分别限制完整Block数，因此：

$$
b=\min\left(B_{\max},\left\lfloor\frac{W_{\max}}w\right\rfloor,\left\lfloor\frac{T_{\max}}T\right\rfloor,\left\lfloor\frac R{R_b}\right\rfloor,\left\lfloor\frac S{S_b}\right\rfloor\right).
$$

若s=0，省略共享内存项。Grid足够大、其他条件理想时，理论Occupancy为：

$$O=\frac{bw}{W_{\max}}.$$

```mermaid
flowchart TD
 A["Block: T, r, s"] --> B["Warp数与资源向上对齐"]
 B --> C["Warp、线程与Block槽位"]
 B --> D["Register File容量"]
 B --> E["Shared Memory容量"]
 C --> F["取各完整Block上限的最小值"]
 D --> F
 E --> F
 F --> G["常驻Warp数与Occupancy"]
```

关键：不能直接把总寄存器除以每线程寄存器数，再任意分配剩余线程；必须考虑分配粒度与完整Block。真实GPU还可能有SM子分区、每Block上限、共享内存保留和分配粒度差异。

## 三、寄存器悬崖与共享内存悬崖（3分钟）

取T=256、s=8 KiB，每Block有8 Warp。r=32时每Warp分配1024寄存器，每Block8192，寄存器允许8 Block；共享内存、Warp和线程限制也允许8 Block，因此64 Warp，Occupancy=100%。

r=33时，每Warp逻辑需求1056，但向上对齐后是1280；每Block需要10240寄存器。寄存器允许floor(65536/10240)=6 Block，因此48 Warp，Occupancy=75%。

| 每线程寄存器 | 每Warp分配 | 寄存器允许Block | 理论Occupancy |
|---:|---:|---:|---:|
| 32 | 1024 | 8 | 100% |
| 33 | 1280 | 6 | 75% |
| 40 | 1280 | 6 | 75% |
| 41 | 1536 | 5 | 62.5% |
| 64 | 2048 | 4 | 50% |

这些是本课固定T与s的计算结果，而非所有GPU通用表。33到40不变，40到41突然下降，表明性能搜索空间有离散阶梯。

更极端的例子：T=1024、s=0，r=32时允许2 Block，r=33时每Block40960寄存器，只能驻留1 Block，理论Occupancy从100%降到50%。不意味着实际性能一定减半。

共享内存也有类似悬崖：保持T=256、r=32，如果s从8 KiB增加到16 KiB，则共享内存允许的Block由8降至4，Occupancy变为50%。增加1 B也可能跨过256 B对齐边界。

真实架构案例：NVIDIA A100（CC 8.0）每SM最多64 Warp、65536个32-bit寄存器、32个Block，共享内存最高164 KiB；单Block可寻址共享内存上限163 KiB。实际可用量还受carveout与预留影响。这里的教学SM刻意采用不同的Block和共享内存上限，不能直接用于预测A100的精确Occupancy。

## 四、为什么更高Occupancy不一定更快？（3分钟）

设一个SM有4个独立单发射调度器，Warp均匀分配。每条独立链的重复间隔为L周期，每Warp有q条链，常驻Warp总数N。由上一课：

$$IPC_{SM}\le4\min\left(1,\frac{Nq}{4L}\right).$$

取L=16。方案A：T=256、r=32、s=8 KiB、q=1，N=64，发射上界4 instructions/cycle。方案B：T=256、r=64、s=8 KiB、q=2，N=32，发射上界也是4。虽然B的理论Occupancy仅50%，其独立链总数仍为64。

| 方案 | 常驻Warp | 独立链/Warp | 独立链总数 | IPC上界 |
|---|---:|---:|---:|---:|
| A | 64 | 1 | 64 | 4 |
| B | 32 | 2 | 64 | 4 |

提高ILP可以弥补部分TLP损失；反过来，强制压低寄存器数可能引入spill。GPU的Local Memory是每线程私有的地址空间，但通常由设备内存支持，访问可能命中缓存，也可能到达HBM。Local不代表片上寄存器。

简单时间模型：若原始Kernel需要1200周期，降低寄存器压力使理想计算阶段缩短至900周期，但新增不可重叠的spill等待350周期，则新时间为1250周期，反而变慢。严格收益条件是额外暴露成本小于原有时间节省。

编译器可通过重排、展开、缩短变量活跃区间和重新计算等方式影响寄存器压力。限制寄存器的编译参数不是越小越好。浮点累加器重组还可能改变舍入结果。

## 五、Tile尺寸、双缓冲与Grid尾波（3分钟）

假设矩阵乘法每Block缓存两个FP32方形输入Tile，边长t。单缓冲共享内存需求8t²字节，双缓冲16t²字节。

若希望至少同时驻留k个Block，必要条件为：

$$k\cdot8t^2\le S$$

单缓冲得到t≤sqrt(S/(8k))；双缓冲得到t≤sqrt(S/(16k))。以S=64 KiB、k=4为例，单缓冲t≤45（整数），双缓冲t≤32。实际还要检查对齐、C累加器寄存器和Block形状等条件。

更大的Tile可提高复用，双缓冲可隐藏搬运时间，却可能减少常驻Block。片上存储容量不只是“能否运行”的约束，也影响并行性能。

另一种浪费来自Grid本身。设GPU有M个SM，每SM最多驻留b个Block，Grid共G个Block。在等时长Block、理想整波执行模型中：

$$n_{\rm wave}=\left\lceil\frac G{Mb}\right\rceil,\qquad
\eta_{\rm wave}=\frac G{Mb\,n_{\rm wave}}.$$

例如M=8、b=4、G=33：第一波32 Block，第二波仅1 Block，波次槽位效率33/64≈51.56%。这不是分支发散，也不是单SM资源不足。真实GPU动态补充Block，运行时长不等时不能机械地按整波预测时间。

## 六、性能诊断与内存模型边界（2分钟）

| 现象 | 优先检查 |
|---|---|
| 理论Occupancy低 | 寄存器、共享内存、Block槽位 |
| 理论高但实际低 | Grid大小、尾波、负载不均 |
| 常驻多但Eligible少 | Scoreboard、Barrier、依赖与MLP |
| 限制寄存器后变慢 | Local Memory、spill及缓存/DRAM流量 |
| 发射充足但性能低 | 指令数量、活跃lane、执行管线、数据移动 |

实际可用CUDA的cudaOccupancyMaxActiveBlocksPerMultiprocessor查询指定Kernel与Block大小的驻留能力，使用nvcc -Xptxas=-v查看编译资源信息，结合Nsight Compute的Occupancy、Scheduler Statistics、Warp State Statistics及Memory Workload Analysis，并测量端到端时间。固定输入、精度、数据布局，分别扫描Block尺寸、unroll和寄存器限制。

正确性反例：两个普通Block即使属于同一个Grid，也不保证同时驻留。若已经驻留的Block自旋等待尚未调度的生产者Block，并占满可用资源，可能永远无法推进。原子操作可以解决特定内存顺序问题，却不自动保证调度进展。可采用分阶段Kernel及正确的stream/event依赖，或在满足合作启动限制时使用grid级同步。

联系TSO：Store退休、全局可见、DRAM写回是不同事件；同样，Warp常驻、指令就绪、跨线程内存同步也是不同事件。__syncthreads()作用于Block，不是普通Grid的全局屏障。

## 七、总结与下一讲

本课主线：资源向上取整 → 完整Block容量向下取整 → 常驻Warp → 独立工作与发射效率 → 实际运行时间。Occupancy是约束与诊断指标，不是优化的最终目标。

参考资料：[NVIDIA Ampere Tuning Guide](https://docs.nvidia.com/cuda/ampere-tuning-guide/index.html)、[CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/archive/11.7.1/cuda-c-best-practices-guide/index.html)、[Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)。

下一讲：第46课（2026年12月4日，第7周第4节）《GPU执行流水线：指令延迟、吞吐、CUDA Core与Tensor Core》。将区分发射带宽、执行吞吐、流水线延迟及指令类型之间的资源竞争。

## 八、四级分级测评（100分）

首次发放仅展示题面和提示，不公布标准答案。前三题客观判分，第四题依据Rubric人工审阅。

### Lv1｜寄存器分配粒度（15分，预计2分钟）

在本课教学SM中，每Block有256线程、共享内存8 KiB，其他约束同正文。每线程寄存器从33增加到40，其他参数不变。关于理论Occupancy，哪项正确？

A. 一定下降，因为每线程逻辑寄存器变多。
B. 不变，因为每Warp的实际分配量仍处在同一个256寄存器分配区间。
C. 一定上升，因为ILP必然增加。
D. 无法驻留任何Block，因为40不是2的幂。

可选提示：先对每Warp的寄存器需求做向上取整，再计算Block容量。

### Lv2｜完整Block资源计算（20分，预计4分钟）

在本课教学SM中，每Block有192线程、每线程41个寄存器、每Block共享内存12 KiB，Grid足够大。按正文的Warp寄存器分配粒度和完整Block约束，求每SM最多常驻的Warp数量（整数）。

可选提示：分别求Warp数、实际寄存器分配量，以及各资源允许的完整Block数量。

### Lv3｜Grid尾波与实际Occupancy（25分，预计5分钟）

一台教学GPU有10个SM。某Kernel的每Block为8 Warp，每SM最多同时驻留4 Block，硬件上限64 Warp/SM。Grid共42个Block。假设所有Block执行时间相同，按整波执行，后一波在前一波全部完成后开始，每波内Block在各SM尽可能均匀分配。选择所有正确陈述。

A. 单SM资源允许的理论Occupancy是50%。
B. 第一波可覆盖40个Block。
C. 第二波仍能让所有SM拥有4个Block。
D. 两波等长，按全GPU所有SM和时间平均的实际常驻Warp比例为26.25%。
E. 即使没有分支发散，最后一波仍可能造成GPU整体资源闲置。
F. 只要增加每线程寄存器数量，必然消除最后一波的闲置。

可选提示：把单SM容量与全GPU的Grid波次分开，按SM×时间统计。

### Lv4｜ILP、驻留资源与性能综合设计（40分，预计12分钟）

使用正文教学SM：64 Warp、16 Block、65536寄存器、64 KiB共享内存，寄存器按Warp向上对齐到256个，共享内存按256 B向上对齐。4个独立单发射调度器，Warp均匀静态分配，依赖链间隔L=24周期，其他资源理想。比较方案A（128线程/Block、32寄存器/线程、4 KiB共享内存/Block、q=1条独立链/Warp）与方案B（256线程/Block、48寄存器/线程、16 KiB共享内存/Block、q=3）。A（12分）：分别求每Block资源、常驻Block/Warp及Occupancy。B（10分）：推导两方案稳态SM发射上界；若B的q从3增至4但每线程寄存器升至72、共享内存不变，重新计算并解释收益。C（10分）：假设A、B在同一固定工作量下分别需要1200、1000条有效Warp指令/SM，不计其他成本，比较理想发射时间；若B另有无法重叠的spill额外延迟H周期，求严格胜出条件。D（8分）：设计实验区分寄存器限制、依赖等待、spill和访存带宽；解释为何常驻同一SM的Block不应依赖对方必然同时驻留并自旋等待，说明合适的同步方式。

可选提示：先求完整Block容量，再按每个调度器的独立链数计算发射上界；把不可重叠开销单独计入。

作答后逐题评分：80分及以上按计划继续；60—79分补一例；低于60分重点复习再练。补练不改变既定编号。
