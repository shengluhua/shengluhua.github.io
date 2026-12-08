---
title: "GPU Global Memory Coalescing：从Warp地址集合到Sector事务与实际HBM流量"
track: arch
number: 50
date: 2026-12-08
week: 8
minutes: 16
kind: full
summary: "从逐lane字节集合推导32B sector计数，区分访存合并、缓存复用、HBM流量和LSU吞吐，并分析AoS/SoA及向量化的成本。"
tags: [GPU, CUDA, coalescing, sector, cache, AoS, SoA, roofline]
diagram: mermaid
---

# 第50课：GPU Global Memory Coalescing

2026年12月8日，第8周第1节，约16分钟（测评另计）。进度50/84。

## 一、动机：为什么同样读取128B，却可能请求1024B？（2分钟）

上一周学习了Warp发射、Occupancy和Scoreboard。现在研究一条Warp Load从发射到内存系统究竟产生多少工作。完整32-lane Warp，每线程读取4B，逻辑需求均为128B。若连续且32B对齐，只触及4个32B sector；若每个线程间隔32B，则触及32个sector，分别请求128B与1024B。两者有效计算量相同，内存系统负担却不同。Coalescing是同一条Warp访存指令的地址合并，不是将32个线程强制变成顺序执行。

NVIDIA CUDA Best Practices Guide对CC 6.0及以后设备使用32B访问单元解释global memory合并。本课采用32B sector模型；实际请求拆分、缓存填充、写入、ECC与物理HBM burst可能不同。

~~~mermaid
flowchart LR
 A["Warp Load：各lane地址"] --> B["合并并统计32B sector"]
 B --> C["L1/TEX：请求与命中"]
 C --> D["L2：请求与命中"]
 D --> E["设备内存：实际DRAM流量"]
~~~

## 二、从字节集合精确推导sector数（3分钟）

令W=32，活跃lane集合为A，lane i起始地址为a_i，读取e_i个字节，sector大小g=32B。定义每lane实际读取的整数地址集合 B_i={a_i,...,a_i+e_i-1}。所有请求覆盖的字节集合为 B=并集 B_i。

$$
Q_i=\left\{\left\lfloor a_i/g\right\rfloor,\ldots,\left\lfloor(a_i+e_i-1)/g\right\rfloor\right\}
$$

$$
Q=\bigcup_{i\in A}Q_i,\quad S=|Q|,\quad D_{\rm req}=gS.
$$

这同时处理跨sector读取、部分Warp、任意排列和重复地址。定义逻辑字节 D_logical=各lane读取长度之和，唯一有用字节 D_unique=|B|，唯一字节效率：

$$
\eta=\frac{D_{\rm unique}}{D_{\rm req}}\le1.
$$

同一地址被32个lane读取时，逻辑字节可能是128B，但唯一字节仅4B；只触及1个sector，唯一字节效率12.5%，逻辑字节/请求字节却为4。后者表示广播复用而不是400%的物理传输效率。

对连续无重叠的元素，基址余数delta=a_0 mod g，覆盖区间长度We，则：

$$
S=\left\lfloor\frac{\delta+We-1}{g}\right\rfloor+1
=\left\lceil\frac{\delta+We}{g}\right\rceil.
$$

对32个FP32、基址偏移0，S=4；偏移4B，S=5。若每lane起始地址为a_0+is，且e<=s<=g，sector编号相邻增量至多1，整个区间没有空缺sector，因此：

$$
S=\left\lceil\frac{\delta+(W-1)s+e}{g}\right\rceil.
$$

当s>=g且所有自然对齐的元素均不跨sector时，每lane至少位于不同sector，故S=W。更一般情况直接使用集合公式，不能只用首尾跨度。

| FP32访问模式（基址32B对齐，满Warp） | sector数 | 请求字节 | 唯一效率 |
|---|---:|---:|---:|
| 连续，stride 4B | 4 | 128 | 100% |
| 连续，基址偏移4B | 5 | 160 | 80% |
| stride 8B | 8 | 256 | 50% |
| stride 16B | 16 | 512 | 25% |
| stride 32B | 32 | 1024 | 12.5% |
| stride 64B | 32 | 1024 | 12.5% |

地址递增不是必要条件，任意重排同一个地址集合保持S不变；但是实际硬件内部处理分组、wavefront及其他资源不一定完全相同。部分Warp若只有lane 0..7活跃且地址连续，只需1个sector，不能用4作为所有load的固定目标。

## 三、缓存为什么能消除一部分不合并成本？（3分钟）

假设两个相邻Warp分别读取连续的128B，整体基址偏移4B：
~~~text
Warp 0: sector [0 1 2 3 4]
Warp 1: sector         [4 5 6 7 8]
~~~
每Warp请求5个sector，共10个，即320B。但是唯一集合只有9个。如果L1全miss、L2冷启动、共享sector保留且无其他填充，HBM读取只有288B。若两个Warp都对齐，只需256B。所以在此例中请求增幅25%，HBM读增幅12.5%。推广到m个连续偏移Warp，sector请求5m，唯一sector 4m+1，理想跨Warp复用后相对对齐流量比为1+1/(4m)。

NVIDIA官方V100 offsetCopy案例观察到偏移访问带宽约为对齐访问的9/10，而不是单看4/5所预测的值；相邻Warp复用是原因之一。这是该实验的结果，不是所有GPU的固定比例。

区分三个边界：L1/TEX请求sector数、L2请求sector数和DRAM实际字节数。简化模型中D_L2=(1-h1)D_L1，D_HBM=(1-h2)D_L2，其中h1,h2为各级sector条件命中率；仅在每个miss恰好产生一次同尺寸下游请求、无合并/预取/写回等附加流量时成立。L2的request与L1的request不必一一对应。Nsight Compute的sector为32B，L1/L2的cache line为128B；一个request可能涉及多个sector。DRAM物理事务不能直接等同于一次32B sector请求。

## 四、AoS、SoA和向量化：减少字节还是减少指令？（3分钟）

考虑每条记录由四个float组成，大小16B，无填充。32线程各处理连续的一条记录，仅使用x字段。AoS（Array of Structures）将同一记录的四字段相邻存放；SoA（Structure of Arrays）将同一字段存入连续数组。

~~~cpp
struct Record { float x, y, z, w; };
// AoS: float v = records[i].x;
// SoA: float v = xs[i];
~~~

~~~text
AoS: [x0 y0 z0 w0][x1 y1 z1 w1]...
SoA: [x0 x1 x2 x3 ...][y0 y1 y2 ...]...
~~~

AoS的x地址stride=16B，16个sector/512B，唯一效率25%；SoA的x地址stride=4B，4个sector/128B，效率100%。如果四字段每轮全部使用，AoS的四条标量load可能分别请求相同16个sector，若缓存充分复用，HBM只需512B；SoA四条load共16个sector，也需512B。AoS并非必然在HBM流量上更差。

若AoS四字段用一条合法16B向量load（如对齐的float4，实际生成相应机器指令），单Warp请求16个sector，512B有效数据，效率100%。与四条标量load相比，可能降低指令与L1请求成本，却不必然降低已有缓存复用后的HBM字节。向量类型不保证编译器一定生成宽load；检查SASS、自然对齐与寄存器压力，避免越界或读取不需要的字段。

另一个例子：行主序FP32矩阵，行宽N=1024。若lane沿列索引增长访问一行，stride=4B；若lane沿行索引增长访问同一列，stride=4096B。前者4个sector，后者32个。优化可通过交换线程映射、分块转置或shared memory中转完成，但要检查共享内存bank冲突（下一讲）。

## 五、成本模型：什么时候值得改变数据布局？（3分钟）

假设固定有效工作量F，分别考虑共享发射速率J、访存处理能力c（sector/cycle）、HBM带宽B（B/cycle）、在途事务上限K和平均占用L（cycle），发出M条Warp指令、请求S个sector、真实HBM流量D。简化下界：

$$
T\ge\max\left(M/J,\ S/c,\ D/B,\ DL/(Kg),\ T_{\rm dep}\right).
$$

这里最后一个内存项采用HBM事务恰为g字节的教学假设，由Little定律得到吞吐不超过Kg/L；实际事务层级要重新核对。S/c与D/B对应不同边界。提高coalescing可能降低请求压力，即使HBM流量没变也可能加速。反过来，HBM带宽低不等于合并良好或带宽饱和。

数值例题：某内存受限任务每轮访问N条记录。原始布局每轮从HBM读取32N B，压紧后只读4N B；一次转换读取32N B并写4N B，严格先于计算；各轮冷缓存、相同读写带宽且无其他开销。执行k轮：

$$
D_{\rm old}=32Nk,\quad D_{\rm new}=36N+4Nk.
$$

严格获益要求36N+4Nk<32Nk，即k>9/7，最少2轮。一般若原布局每轮流量d0，新布局d1，转换成本C（秒），且两者都严格带宽受限，则：

$$
k>\frac{C}{(d_0-d_1)/B},\qquad d_0>d_1.
$$

若原/新方案还受计算、LSU、缓存等限制，改用实测每轮时间t0,t1，判断C+k t1<k t0。不要用理论字节比冒充实测加速比。

## 六、真实GPU诊断与正确性（2分钟）

可设计三组受控实验：固定每lane读取宽度及总有用工作量，改变stride和offset；固定地址集合，分别测冷缓存、热缓存；固定访问模式，改变独立load数量或常驻Warp。所有输入合法分配并保持结果可观察，避免编译器消除访问。记录实际SASS、L1/TEX sectors/request与wavefront、L2 sector hit rate、DRAM读写字节、Eligible Warps/Long Scoreboard、寄存器溢出、Kernel time。不同架构指标名可能变化，使用Nsight Compute Memory Workload Analysis及Scheduler Statistics核对。

对于32个活跃lane且各读取不同连续数据，4B、8B、16B load的理想sector/request分别为4、8、16；不能对不同访问宽度、活跃lane数或重复读取直接套用统一阈值。

内存语义：合并只处理访存地址，不提供同步、原子性或跨线程可见性。两个lane读同一个sector可以合法；两个线程写同一普通变量而没有适当同步仍可能是数据竞争。不同字节位于同一sector本身并不构成数据竞争（仍需考虑语言对象边界和访问方式）。AoS→SoA转换后消费数据，应使用同一Stream或记录/等待CUDA event建立依赖，并确保缓冲区生命周期；不能只因访存对齐就认为数据已发布。CPU TSO中Store退休、相干全局可见与DRAM写回仍是不同事件；GPU必须使用自身的内存模型和作用域。

## 七、总结与下一讲

核心：一条Warp访存指令的地址集合决定sector需求；cache决定哪些请求向下传递；实际HBM字节决定带宽成本。三层不可混为一谈。

参考：[CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)；[Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)。全部计算为教学模型，未在真实GPU编译实测。

下一讲：第51课（2026-12-09），《Shared Memory Bank Conflict：从地址映射到矩阵转置与Padding》。研究为什么global memory合并正确后，shared memory仍可能串行化，以及如何使用模运算设计无冲突布局。

## 八、四级分级测评（100分）

首次不提供答案。前三题客观判分，第四题依据rubric人工审阅。

### Lv1｜核心概念：地址集合（2分钟） · 15分

完整32-lane Warp各读取一个不同FP32元素，基址32B对齐。方案A按lane编号读取连续32个元素，方案B按31-lane编号逆序读取同一批元素。仅比较单条load触及的32B sector数，哪项正确？

A. B需要32个sector，因为地址递减。

B. A和B均需要4个sector，因为地址集合相同。

C. B需要8个sector，因为读取顺序逆转。

D. 只有lane 0的地址决定事务数量。

可选提示：比较两种方案触及的字节集合，而不是lane访问的排列。


### Lv2｜Sector计数Trace（4分钟） · 20分

完整32-lane Warp执行一条8B自然对齐的load，lane i地址为A+16+24i，A按32B对齐。采用32B sector模型，不考虑缓存。求该指令请求的sector字节数（B）。

可选提示：先判断每个8B区间是否跨sector，再统计不同sector编号。


### Lv3｜请求、缓存与HBM边界（5分钟） · 25分

A按32B对齐。两个完整Warp分别读取A+4到A+128、A+132到A+256的连续FP32元素（地址为各元素起始地址）。每Warp一条load。仅考虑读；假定L1全miss，L2初始为空，两个请求依次处理且sector不驱逐、不预取、每个L2 miss只从HBM读32B。选择所有正确说法。

A. 两个Warp各请求5个sector。

B. 两条指令合计请求10个sector，即320B。

C. 理想模型下HBM只需读取9个不同sector，即288B。

D. 因为两Warp共享一个sector，所以两者存在普通内存数据竞争。

E. L2命中可以减少HBM流量，但不必然减少L1侧已经发生的sector请求数。

F. 任何实际GPU都必然恰好产生288B的DRAM读流量。

可选提示：先为每条指令列出sector集合，再求两个集合的并集；区分请求与miss。


### Lv4｜布局转换与端到端设计（12分钟） · 40分

N=2^20条记录，每条16B，由4个FP32字段a,b,c,d组成，无填充。每轮每条记录仅读a和c，32个线程处理连续32条记录，数组均32B对齐，所有Warp满员。A为AoS，每Warp两条独立4B load；B为SoA，a和c分别存放在连续数组，也用两条4B load。A（12分）：分别求每Warp每条指令sector数、两条指令合计请求字节数、唯一有效字节比例。B（10分）：假设每轮L1全miss、L2初始为空且同轮不驱逐，HBM仅按32B sector填充，求每轮两方案HBM读取字节数，解释为何请求流量的减少倍数不同于HBM流量的减少倍数。C（10分）：一次性AoS→SoA打包严格先于所有轮次，读取16N B并写出8N B；各轮之间无缓存复用，所有读写共享固定HBM带宽1 TB/s，所有阶段均精确带宽受限且其他成本忽略。求打包后严格更快的最小整数轮数K、K=8时两方案时间及加速比。D（8分）：设计微基准区分sector浪费、L2复用、LSU/MLP不足，并解释跨Stream打包与消费如何保证正确性及为何改变layout不自动建立内存顺序。

可选提示：对每条指令单独求集合；再对同轮两字段的sector求并集。打包成本只支付一次。
