---
title: "GPU Warp Collective与并行归约：Shuffle、Ballot、树形归约与Scan"
track: arch
number: 48
date: 2026-12-06
week: 7
minutes: 16
kind: full
summary: "推导Warp内树形归约与Scan的Work和Span，掌握Shuffle、Ballot参与约束及稳定压紧的分层实现。"
tags: [GPU, CUDA, shuffle, ballot, reduction, scan, compaction, memory-model]
diagram: mermaid
---

# 第48课：GPU Warp Collective与并行归约——Shuffle、Ballot、树形归约与Scan

2026年12月6日，第7周第6节新课，约16分钟（测评另计）。第43—47课解释了SIMT、Warp调度、Occupancy、执行流水线和同步。今天把这些机制用于并行算法：如何在不频繁访问共享内存的情况下交换数据、汇总结果，以及为不规则任务分配连续输出位置？

## 一、动机：为什么求和不是每个线程直接atomicAdd？（2分钟）

假设32个线程各持有一个数。若每个线程都向同一全局地址执行atomicAdd，需要32次原子更新；若先在Warp内归约，然后由一个lane写结果，则只需要一次全局更新。上节课讲过原子聚合，今天研究聚合内部究竟如何执行。关键是通过寄存器之间的数据交换构造树，而不是让线程逐个更新同一地址。

| 操作 | 输入到输出 | 用途 |
|---|---|---|
| Broadcast | 一个值到多个lane | 共享索引、参数 |
| Reduction | 多个值到一个结果 | 求和、最大值、范数 |
| Scan | 多个值到每个前缀结果 | 压紧、分桶、任务分配 |
| Ballot | 布尔值到位掩码 | 找出参与者、计算局部位置 |

记Warp宽度为w（NVIDIA通常为32），输入数量n，二元运算为⊕，单位元为e。假设运算满足结合律；需要交换输入顺序的算法还要求交换律。Work记为A（实际标量二元运算总数），Span记为D（最长依赖链的二元运算数）。除非特别说明，算例采用整数加法、不溢出；CUDA代码是教学示例。

## 二、Shuffle：不同线程的寄存器如何交换？（3分钟）

线程逻辑上各有寄存器。假设8个lane分别持有0到7。Shuffle通过Warp内数据交换机制取得其他参与lane的寄存器值，无须先写Shared Memory再读取。它依然有指令成本和依赖延迟，并不是任意线程直接读写别人的寄存器文件。

| CUDA intrinsic | lane i读取的来源（在有效范围内） |
|---|---|
| __shfl_sync(mask,v,j) | 指定lane j |
| __shfl_down_sync(mask,v,d) | i+d |
| __shfl_up_sync(mask,v,d) | i-d |
| __shfl_xor_sync(mask,v,d) | i XOR d |

例如全32-lane Warp合法调用 __shfl_sync(0xffffffffu,v,0)，所有lane获得lane 0的值。down/up越过width定义的子组边界时返回自身值，而指向子组内不参与的源lane则不能得到有定义的值。width只能是合法的2的幂，mask指定参与者而不是把稀疏lane压缩重编号。所有被mask指定且未退出的线程必须满足相应的调用约束。

对于不足32个有效输入但所有物理lane都存在的情形，可以让无效输入线程取单位元0，并让全部32个lane参加collective；不要直接让无效线程提前return。对于真正的部分Warp或稀疏参与集合，可使用合适的Cooperative Groups或支持该mask的归约操作，不能盲用完整Warp的Shuffle算法。Compute Capability 8.x及以上支持特定整数归约intrinsic，例如 __reduce_add_sync；它不是通用浮点归约。

尤其注意：shuffle、ballot和reduce的sync后缀并不提供普通内存访问的排序保证。参考[NVIDIA CUDA C++语言扩展](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html)。

## 三、树形归约：32个数为何只需要5轮？（3分钟）

先以8个输入[1,2,3,4,5,6,7,8]为例，采用相邻区间配对的二叉树。

~~~mermaid
flowchart BT
  a["1 + 2 = 3"] --> e["3 + 7 = 10"]
  b["3 + 4 = 7"] --> e
  c["5 + 6 = 11"] --> f["11 + 15 = 26"]
  d["7 + 8 = 15"] --> f
  e --> g["10 + 26 = 36"]
  f --> g
~~~

第1轮做4次加法，第2轮2次，第3轮1次。对于n=2^k，A=n/2+n/4+...+1=n-1，D=log2(n)。每个二元节点最多把覆盖的叶节点数翻倍，所以经过d轮最多覆盖2^d个输入，必须有d≥ceil(log2 n)。因此平衡树达到了二元运算的深度下界。

理想p处理单元模型满足 T_p≥max(A/p,D)。这不是精确GPU周期公式，因为实际执行还需考虑Warp发射、Shuffle、同步和内存。

完整Warp整数求和可用：

~~~cpp
// 一维Block大小为32的倍数；所有32个lane调用
unsigned lane = threadIdx.x & 31;
int v = /* 当前输入，不存在的输入置0 */;
for (int d = 16; d > 0; d >>= 1) {
    int other = __shfl_down_sync(0xffffffffu, v, d);
    if (lane < d) v += other;
}
if (lane == 0) { /* v为Warp总和 */ }
~~~

8-lane示意中，down算法先以距离4配对，再距离2，再距离1：有效区间的值依次是[6,8,10,12]、[16,20]、[36]。32-lane需要5轮Shuffle和16+8+4+2+1=31次逻辑有效加法。注意这与前面相邻配对树的结合顺序不同；对非交换运算不可直接套用这个down树。若希望每个lane获得总和，可用最后一次广播，或者采用XOR蝶形all-reduce；后者每轮每个lane都参与加法，32×5=160次逻辑加法。即便Work不同，Warp发射数量也可能相近。

浮点反例：FP32中(a+b)+c与a+(b+c)可能不相同，例如a=1e20,b=-1e20,c=1，前者为1，后者为0。高效归约不必与串行浮点结果逐位相同；需要根据误差容忍、可复现性要求选择累加精度和树顺序。

## 四、Scan：不仅求总和，还求每个前缀（3分钟）

inclusive scan定义 y_i=x_0⊕...⊕x_i；exclusive scan定义 z_0=e，z_i=x_0⊕...⊕x_(i-1)。对[2,0,3,1]，inclusive=[2,2,5,6]，exclusive=[0,2,2,5]。总和仅是最后一个inclusive结果，而Scan返回所有位置。

Hillis–Steele倍增算法每轮距离d=1,2,4,...，从上一轮快照读取。对于i≥d，令 v_i'=v_(i-d)⊕v_i，否则保持原值。注意非交换运算必须保持左操作数在前。初始v_i=x_i，归纳可知第k轮后v_i覆盖以i结尾、最长2^k个元素的连续区间，因此ceil(log2 n)轮后得到全部前缀。

| 阶段 | lane 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 初始 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| d=1 | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 |
| d=2 | 1 | 3 | 6 | 10 | 14 | 18 | 22 | 26 |
| d=4 | 1 | 3 | 6 | 10 | 15 | 21 | 28 | 36 |

~~~cpp
// 完整32-lane Warp，整数加法
int v = /* input */;
for (int d = 1; d < 32; d <<= 1) {
    int left = __shfl_up_sync(0xffffffffu, v, d);
    if (lane >= d) v = left + v;
}
int prev = __shfl_up_sync(0xffffffffu, v, 1);
int exclusive = lane == 0 ? 0 : prev;
~~~

对于n=2^k，每轮实际加法数为n-2^j（j=0,...,k-1），故 A=n log2 n-(n-1)，D=log2 n。

Blelloch scan则采用上扫建立局部和，再把根置为单位元并下扫：每个节点将原来的前缀传给左子树，将该前缀与左子树总和按顺序合并后传给右子树。上扫和下扫各n-1次加法，共2(n-1)次，2log2 n轮（不计根清零与赋值）。

| n=32 | 实际标量加法数 | 二元运算轮数 |
|---|---:|---:|
| 只求总和 | 31 | 5 |
| Hillis–Steele inclusive scan | 129 | 5 |
| Blelloch exclusive scan | 62 | 10 |

Hillis–Steele虽非渐近Work-efficient，但在单Warp内五轮即可完成，常适合寄存器级Scan；大规模Scan通常采用分层策略。不能仅根据标量运算数预测实际速度。参考[GPU Gems 3第39章：Parallel Prefix Sum](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda)。

## 五、Ballot与Stream Compaction：如何给不规则任务分配位置？（3分钟）

假设8个lane的保留条件为[1,0,1,1,0,0,1,0]。Ballot产生位掩码0x4D（二进制01001101，低位对应lane 0），popcount为4。每个保留lane的组内输出位置就是它之前所有保留lane的数量。

设m为ballot掩码，i为lane编号，则 rank(i)=popcount(m & (2^i-1))。当i=0时掩码为0。

| 保留lane | 0 | 2 | 3 | 6 |
|---|---:|---:|---:|---:|
| 局部输出位置 | 0 | 1 | 2 | 3 |

完整32-lane Warp的非稳定全局压紧可实现为：

~~~cpp
unsigned lane = threadIdx.x & 31;
bool keep = /* predicate */;
unsigned m = __ballot_sync(0xffffffffu, keep);
if (m != 0) { // 所有lane观察相同m
    int leader = __ffs(m) - 1;
    unsigned base = 0;
    if (lane == (unsigned)leader)
        base = atomicAdd(counter, (unsigned)__popc(m));
    base = __shfl_sync(0xffffffffu, base, leader);
    unsigned rank = __popc(m & ((1u << lane) - 1u));
    if (keep) out[base + rank] = input_value;
}
~~~

假设counter初始0、输出空间足够、计数不溢出、输入输出不别名。这里一次原子操作分配一个Warp连续区间；Warp内部保持输入顺序，但不同Warp谁先取得区间由执行顺序决定，因此全局不保证稳定。counter也不是发布已写完payload的标记，必须用Kernel完成或其他正确同步再消费结果。

若保留概率p且lane之间独立，朴素方案每Warp期望原子请求wp，聚合版仅非空Warp产生一次请求，期望为1-(1-p)^w。w=32,p=0.1时，分别为3.2和约0.966次，期望请求数比约3.31倍。这不是实际加速比，因为额外Ballot、Shuffle和局部处理也有成本。

若需要稳定输出，使用全局exclusive scan：令b_i为是否保留，p_i=sum_{j<i} b_j。仅在b_i=1时写out[p_i]。对任意两个保留输入i<j，p_j-p_i=sum_{t=i}^{j-1}b_t≥1，故输出位置严格递增且互不冲突；最后一个位置与总保留数共同保证输出连续。

## 六、从Warp扩展到Block和Grid：为什么需要两次屏障？（2分钟）

假设Block有256个线程、8个Warp，求全Block和：各Warp先在寄存器内归约；各Warp的lane 0将结果写入不同的Shared Memory位置；所有线程执行__syncthreads()；第一个Warp读取8个局部和（其余lane补0），再归约并由lane 0写出Block结果。仅输出最终结果时，不需要额外Block屏障；若所有Warp需要读取第一个Warp生成的Block级偏移，则需要第二次屏障发布这些偏移。

~~~mermaid
flowchart TD
 A["各Warp寄存器内归约或Scan"] --> B["lane 0写各Warp总和到Shared Memory"]
 B --> C["全Block Barrier"]
 C --> D["第一个Warp求总和或前缀偏移"]
 D --> E["若其他Warp要读取偏移，再执行全Block Barrier"]
 E --> F["各Warp应用偏移"]
~~~

稳定Grid压紧可分三阶段：各Block独立统计保留数量；对Block计数做exclusive scan；各Block重新计算局部前缀并加全局Block基址后scatter。通过同一Stream的顺序Kernel或跨Stream事件建立依赖。普通Grid不保证所有Block同时驻留，因此不能让后续Block无限自旋等待先前Block发布。高Occupancy也不能替代进展保证。

联系TSO：CPU Store退休不等于全局可见；GPU的寄存器Shuffle完成不等于普通Shared Memory写入对其他Warp建立happens-before。上一课的原子性、排序、会合、进展仍须分别检查。

## 七、实验与适用边界（约1分钟）

分别实现串行单线程、Shared Memory树、Shuffle树和分层Scan，保持输入规模、运算精度、输出语义一致。测量Kernel时间、实际Shuffle与算术指令、Barrier等待、Shared Memory Bank冲突、寄存器占用、HBM流量。增加输入规模、改变保留概率及其空间相关性，并检查稳定输出。生产代码通常可使用CUB WarpReduce、BlockReduce、DeviceScan或DeviceSelect等成熟原语，具体数值复现与类型支持以库文档为准。上述CUDA片段未在具体GPU上编译或基准测试，所有周期/运算模型均为教学推导。

总结：树归约A=n-1、D=log2 n；倍增Scan的A=n log2 n-(n-1)；Blelloch Scan的A=2(n-1)；Ballot局部rank由低位popcount给出。真正的GPU优化需要同时考虑Work、Span、Warp发射粒度、内存流量与同步。

下一讲：第49课（2026年12月7日，第7周复盘）《SIMD/SIMT/GPU综合复盘：从Warp发散到调度、资源、同步与Collective》。随后进入第8周GPU kernel与访存专题。

## 八、四级分级测评（100分）

首次发放不公布答案及解析。前三题客观判分，第四题依据Rubric审阅。

### Lv1｜Shuffle与内存语义（15分，预计2分钟）

完整32-lane Warp中，每个lane有一个不同的寄存器值。所有lane合法调用 __shfl_sync(0xffffffffu, v, 0)。哪项正确？

A. 每个lane读到自己的v。
B. 每个lane获得lane 0的v，但这不为此前普通共享内存写入提供内存排序。
C. 该操作将所有v求和并写回HBM。
D. 它等价于整个Block执行__syncthreads()。

可选提示：区分寄存器数据交换与内存屏障。

### Lv2｜Scan中间状态Trace（20分，预计4分钟）

8-lane教学Warp初始值为[3,1,4,1,5,9,2,6]。做inclusive scan，每轮从上一轮快照读取，依次执行offset=1和offset=2；仅lane>=offset的线程做加法。第二轮完成后lane 6的寄存器值是多少？（尚未执行offset=4。）

可选提示：第二轮必须读取第一轮的快照，而不是边更新边读取。

### Lv3｜Work、参与掩码与运算边界（25分，预计5分钟）

考虑完整Warp、稀疏参与掩码和任意结合但不一定交换的二元运算。选择所有正确说法。

A. 对稀疏参与mask，__shfl_down_sync(mask,v,1)会自动跳过不参与的lane并找到下一个参与者。
B. 对32个输入，平衡二叉归约至少需要5层二元依赖，且仅求一个结果可用31次二元运算完成。
C. 对32个输入，逐轮offset=1,2,4,8,16的inclusive scan在仅统计实际执行的标量加法时需要129次加法。
D. 只要运算满足结合律，任意重排输入顺序都保持结果不变。
E. 合法的Warp shuffle或ballot本身不能替代跨Warp共享内存生产者—消费者所需的同步。
F. 浮点求和采用树形归约时，结果必然与逐元素串行累加逐位相同。

可选提示：分别检查物理lane编号、加法次数、结合律与交换律，以及同步作用域。

### Lv4｜稳定压紧综合设计（40分，预计12分钟）

稳定过滤（stream compaction）：N=1024个32-bit元素，8个Block各处理连续128个元素，Warp宽32。谓词可从元素直接计算，无需存储flag，计数不溢出。各Block保留元素数依次为[17,0,128,5,32,64,1,19]。
A（12分）：设计局部exclusive scan→Block计数→全局exclusive scan→scatter算法，求各Block输出基址及总保留数。Block 3保留的局部下标为[1,4,9,12,127]，求下标9的全局输出位置（所有下标从0开始）。证明无冲突且稳定。
B（10分）：对128元素的局部scan，推导Hillis–Steele的实际标量加法数、轮数，以及Blelloch exclusive scan的加法数和轮数。说明为什么更少Work不保证Warp级实现更快。
C（10分）：三阶段教学流量模型：计数阶段读取所有输入一次并写每Block一个4B计数；扫描阶段读取全部计数并写每Block一个4B基址；scatter阶段再次读取全部输入，每Block只读取一次基址，写所有保留元素。假定这些字节均实际经过HBM，无其他流量，求总字节。对比逐保留元素执行一次全局atomicAdd分配输出位置的方案：讨论请求数与稳定性，不要求计算其流量。
D（8分）：说明跨Warp局部scan如何用共享内存和合法Block屏障；三个Kernel如何安全排序；为何普通Grid内自旋等待前一Block不保证进展，以及shuffle的sync后缀为何不能替代内存屏障。

可选提示：输出位置=此前Block保留数+当前Block内此前保留数；Work按每轮实际加法计数，流量按阶段逐项记账。

评分后：80分及以上按计划进入复盘；60—79分补一个Scan或同步算例；低于60分回顾本课并再练，不改变既定课号。
