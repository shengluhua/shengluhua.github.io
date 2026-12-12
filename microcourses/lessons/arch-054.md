---
title: "Kernel Fusion与IO-aware算法：从Softmax到FlashAttention"
track: arch
number: 54
date: 2026-12-12
week: 8
minutes: 16
kind: full
summary: "从中间数组物化的成本出发，推导在线Softmax、可结合的Attention状态及分块IO复杂度，理解FlashAttention和split-KV的资源与同步边界。"
tags: [GPU, kernel-fusion, FlashAttention, online-softmax, IO-complexity, Roofline, split-KV]
diagram: mermaid
---

# 第54课：Kernel Fusion与IO-aware算法——从Softmax到FlashAttention

2026年12月12日，第8周第5节，约16分钟（测评另计），进度54/84。

## 一、动机：让中间数据根本不进入HBM（2分钟）

上一课用异步复制隐藏数据搬运；今天尝试通过算法变换消除搬运本身。考虑 y_i=a_i+b_i，z_i=y_i²，三个数组均FP32，y不需要保存。拆成两个Kernel时，第一个读a/b并写y，第二个读y并写z，共20N B；融合后读a/b并写z，共12N B。假设所有全局读写均经过HBM，流量减少40%，纯带宽受限的理想加速为5/3。算术次数未变，实际HBM流量可能因Cache复用而不同。

~~~mermaid
flowchart LR
 A["a,b"] --> B["Kernel 1: Add"]
 B --> C["HBM: y"]
 C --> D["Kernel 2: Square"]
 D --> E["HBM: z"]
 F["a,b"] --> G["Fused Kernel: Add + Square"]
 G --> H["HBM: z"]
~~~

Attention更难：Softmax的分母依赖整行分数，无法直接在只看到局部score时完成输出。关键是找到能够在线更新的充分状态，而不只是合并两个Kernel的代码。

## 二、标准Attention：成本在哪里？（2分钟）

设单头非因果稠密Attention，Q,K,V∈R^{N×d}，每个元素e字节，N为序列长度、d为head维度，忽略bias/dropout。定义：

$$S=QK^T/\sqrt d,\quad P_{ij}=\frac{\exp(S_{ij})}{\sum_t\exp(S_{it})},\quad O=PV.$$

两次矩阵乘法共约 F=4N²d FLOP（不含缩放、exp、归约）。朴素三Kernel分别写出S、读S写P、读P得到O。假设Q/K/V各读一次，O写一次，S/P同为e字节，Softmax读写各一次，所有这些字节经过HBM，不计GEMM内部重复读取：

$$D_{\rm naive}=4eNd+4eN^2.$$

因此需要Θ(N²)中间数组空间。这里统计的是教学模型字节，不是实测DRAM计数；同一中间数组的读写均必须记账。

~~~text
Q,K → GEMM → S[N,N] → Softmax → P[N,N] → GEMM with V → O
                ↑写/读HBM          ↑写/读HBM
~~~

为什么不能对每个tile独立Softmax后直接相加？两个tile的分母不同，局部概率不是全局概率。

## 三、在线Softmax：从一个标量状态到向量状态（4分钟）

固定一个query，把分数写作s_j，value向量写作v_j∈R^d。对非空且含有限分数的key子集A，定义：

$$m_A=\max_{j\in A}s_j,\quad l_A=\sum_{j\in A}e^{s_j-m_A},\quad u_A=\sum_{j\in A}e^{s_j-m_A}v_j.$$

其中m为最大分数、l为缩放后的归一化分母、u为缩放后的向量分子，局部输出o_A=u_A/l_A。减去最大值使指数不大于1。

对不重叠的A、B，令m=max(m_A,m_B)，α=exp(m_A-m)，β=exp(m_B-m)。因为exp(s_j-m)=exp(s_j-m_A)exp(m_A-m)，所以：

$$\boxed{l=\alpha l_A+\beta l_B,\qquad u=\alpha u_A+\beta u_B.}$$

新状态(m,l,u)就是并集的精确状态。旧状态必须同时缩放分母和分子；只更新最大值或只缩放分母都会错。初始状态(-∞,0,0)视作单位元，用分支跳过空块，避免∞-∞。处理完所有key后，o=u/l。

数值例题：一行score=[0,ln2,ln4]，对应标量value=[2,8,10]。前两个元素组成A，m_A=ln2，l_A=1.5，u_A=9，o_A=6。最后一个元素组成B，m_B=ln4，l_B=1，u_B=10。新最大值ln4使α=1/2、β=1，合并后l=1.75，u=14.5，o=58/7≈8.285714。直接全局Softmax也得到(2+16+40)/(1+2+4)=58/7。未保存任何概率数组。

~~~text
前块状态 (ln2, 1.5, 9) --乘1/2--> (0.75, 4.5)
后块状态 (ln4, 1, 10)  --乘1----> (1, 10)
                                   ↓ 合并
                           (ln4, 1.75, 14.5)
                                   ↓ u/l
                                 58/7
~~~

合并的结合律：由于状态由key集合唯一确定，先合并A/B再合并C，与先合并B/C再合并A表示同一并集，实数结果相同。因此可以顺序扫描，也可以树形归约。这里的可结合性不是浮点逐位一致性；不同归约顺序仍可能有舍入差异。

定义LSE_A=m_A+ln(l_A)=ln(Σexp(s_j))。若某些CTA只返回归一化结果o_j及LSE_j，则可令h=max_j LSE_j，合并：

$$o=\frac{\sum_j e^{LSE_j-h}o_j}{\sum_j e^{LSE_j-h}}.$$

这就是split-KV局部输出的加权合并。局部结果不能简单等权平均；空段应跳过。全掩码行的普通Softmax分母为零，必须依具体API定义处理（例如返回零）。

## 四、FlashAttention的分块实现与IO复杂度（4分钟）

一个教学Q-outer实现：每CTA负责B_q行Q，保留这些行的m、l、u；循环读取B_k行K/V，计算临时score block，形成局部状态并合并；最后只写O。B_q、B_k整除N。临时分数与概率只在片上存在。

~~~mermaid
flowchart TD
 Q["加载Q tile；初始化m,l,u"] --> K["读取下一块K,V"]
 K --> S["Q tile × K tile 转置"]
 S --> M["计算局部max、exp和sum"]
 M --> V["局部exp-score × V"]
 V --> U["重标定并合并m,l,u"]
 U --> C{"所有KV块已处理？"}
 C -->|否| K
 C -->|是| O["O=u/l，写出O"]
~~~

伪代码（数学级别，非可直接运行CUDA）：

~~~python
for Qb in query_tiles:
    m, l, u = empty_state_per_row()
    for Kb, Vb in kv_tiles:
        S = Qb @ Kb.T / sqrt(d)
        mb = rowmax(S)
        E = exp(S - mb[:, None])
        lb = rowsum(E)
        ub = E @ Vb
        m, l, u = merge(m,l,u,mb,lb,ub)
    store(u / l[:, None])
~~~

忽略掩码特殊情况、同步、对齐和流水线细节。这里每个Q tile扫描全部K/V一次，Q/O各一次，不计L2复用、重复加载和状态溢出：

$$\boxed{D_{\rm tiled}=2eNd+2eNd\frac{N}{B_q}.}$$

B_q越大，K/V重复读取次数越少。但暂存容量（以标量个数计）为O(B_qd+B_kd+B_qB_k)，还需留出归约状态、寄存器及流水线空间。若片上容量为M个标量，在该抽象中选B_q=Θ(M/d)、B_k=Θ(min(d,M/d))并留足常数空间（d≤M≤Nd，整数取整），则：

$$D_{\rm tiled}/e=O(Nd+N^2d^2/M)=O(N^2d^2/M).$$

原始FlashAttention论文Algorithm 1采用K/V外循环，重复访问Q及输出状态；其Theorem 2给出的HBM访问复杂度为Θ(N²d²/M)，标准实现为Θ(Nd+N²)，假设d≤M≤Nd，M以元素容量计。本课Q-outer计数不是原版循环顺序的逐字节复现。论文的Proposition 3是针对整个容量范围的下界陈述，不能据此推出每个固定M上的最优性。这里并没有降低稠密Attention的二次算术复杂度，也不是说HBM总流量必为线性；线性是指不存储N×N中间矩阵后的主要额外全局存储规模。来源：Dao等，NeurIPS 2022，https://arxiv.org/abs/2205.14135 。

## 五、数值例题：从IO瓶颈转为计算瓶颈（2分钟）

N=4096，d=64，e=2，B_q=128，B_k=64。Q/K/V/O及朴素S/P均以FP16存储，假设精确数学工作量相同（真实中间舍入可能不同）。教学模型：

| 项目 | 朴素 | 分块融合 |
|---|---:|---:|
| 两次矩阵乘法FLOP | 4,294,967,296 | 4,294,967,296 |
| HBM字节 | 130 MiB | 33 MiB |
| HBM时间（1 TB/s） | 136.315 µs | 34.603 µs |
| 计算时间（100 TFLOP/s） | 42.950 µs | 42.950 µs |
| 理想综合下界 | 136.315 µs | 42.950 µs |

采用T≥max(F/P,D/B)，资源理想重叠，忽略exp、启动及同步等开销，时间下界之比约3.17×，不是实际加速保证。朴素流量4eNd=2 MiB，4eN²=128 MiB；融合流量2eNd=1 MiB，K/V扫描32次=32 MiB。

举例：若Q/K/V按2B存储，u和score scratch用4B，m/l每行各4B，统一片上暂存=2B_qd+4B_kd+4B_qd+4B_qB_k+8B_q=97 KiB。真实GPU的寄存器与Shared是分开的资源，不能直接互换，且实际布局可能无需保留整个score scratch或需要额外双缓冲。

论文Fig.2的A100实验（GPT-2 medium，N=1024，d=64，16 heads，batch=64，forward+backward）报告：标准Attention 66.6 GFLOPs、40.3 GB HBM R/W、41.7 ms；FlashAttention 75.2 GFLOPs、4.4 GB、7.3 ms。计算增加约13%，HBM流量减少约9.16倍，时间约5.71倍改善。这是论文实验，不是本课模型或新测数据。来源：https://arxiv.org/pdf/2205.14135#page=6 。

## 六、适用边界、Decode与内存正确性（2分钟）

融合并非越多越好。大Tile可能引起Register Spill、降低Occupancy、增加同步和地址计算；小N或很高算术强度的算子可能由计算而非IO限制。若中间值必须被其他算子消费，不能直接删除它。训练时可保存每行LSE并在backward重算score/probability，使用额外计算换取较低存储和流量；dropout、mask、梯度与随机状态仍需正确处理。

对单query Decode，若每个key/value只读一次，F≈4Nd，D_KV≈2eNd，故I≈2/e FLOP/B，FP16下约1 FLOP/B。在线Softmax可以避免概率物化，但通常无法消除精确稠密Attention所需的KV读取。split-KV并行化适合query数量不足时，但会额外写出局部输出及LSE、执行合并。

普通Grid中不能把所有CTA视作同时驻留。安全的split-KV方案是让各CTA写独占的局部输出/LSE，随后在同一stream启动合并kernel，或者用Event建立跨stream依赖。若使用其他发布协议，必须同时证明内存排序、读自关系、scope和执行进展。联系TSO：Store退休≠全局可见≠DRAM写回；融合、无Bank冲突或某个CTA局部完成都不会自动建立跨CTA的happens-before。

实验建议：固定精度、mask与输入，检查输出误差；扫描N、B_q、B_k、pipeline depth，记录DRAM/L2 bytes、Tensor/数学流水线利用率、Shared/寄存器占用、Spill、eligible warps与kernel time；分辨流量减少、计算效率和并行性变化。教学算例未在GPU实测。

## 七、总结与下一讲

| 机制 | 数学核心 |
|---|---|
| 融合 | 消除不必要的中间物化 |
| 在线Softmax | m、l、u三个状态 |
| 稳定合并 | 旧状态乘exp(m_old-m_new) |
| LSE合并 | 按exp(LSE_j-h)加权 |
| 稠密Attention FLOP | Θ(N²d) |
| Q-outer分块IO | 2eNd(1+N/B_q) |
| 分层性能下界 | max(F/P,D/B) |

下一讲：第55课（2026年12月13日，第8周第6节）《GPU Reduction与不规则访存优化：从稀疏Gather/Scatter到负载均衡》。将研究访存模式不可预知时，如何在合并访问、任务分组、原子争用与预处理成本之间权衡。

## 八、四级分级测评（100分）

首次不公布答案。前三题客观判分，第四题人工按Rubric评阅。80分及以上按计划继续，60–79分补一例，低于60分重点复习再练，不改变课号。

### Lv1｜融合与中间物化（15分，预计2分钟）

对长度N的向量，先计算y_i=a_i+b_i，再计算z_i=y_i²。不需要保留y，输入输出不别名。融合成一个Kernel后，哪项最准确？

A. 融合让数学加法和乘法次数减半。

B. 融合允许y留在寄存器，避免中间数组的写出和重新读取，但仍需检查资源压力。

C. 融合必然使HBM流量为零。

D. 融合自动为任意跨CTA的数据依赖提供全局屏障。

可选提示：区分算术工作量、中间物化与同步。


### Lv2｜LSE合并（20分，预计4分钟）

同一query的两段不重叠KV分别返回归一化标量输出o_A=4、o_B=12，以及LSE_A=ln(3)、LSE_B=ln(5)。假设精确实数计算，求完整attention输出。

可选提示：每段的归一化分母可由LSE恢复，先合并分子与分母。


### Lv3｜算法边界与同步（25分，预计5分钟）

关于稠密FlashAttention、在线Softmax、分块合并和GPU内存模型，选择所有正确陈述。默认至少一个有效key，除非选项另有说明。

A. 精确稠密FlashAttention不物化完整N×N概率矩阵，但主要矩阵乘法仍为Θ(N²d)。

B. 只要每段独立Softmax，直接等权平均其输出必然得到全局Attention。

C. 全掩码块应作为空状态跳过或专门处理，避免计算exp(-∞-(-∞))。

D. 实数等价保证不同Tile顺序在浮点运算中逐位相同。

E. 跨CTA的split-KV合并需要合法的阶段依赖；普通Kernel中不能假定所有CTA同时驻留。

F. 若一个方案减少HBM读写，则任何GPU和任何输入尺寸上都一定更快。

可选提示：分别检查数学语义、浮点特殊值、内存排序与性能下界。


### Lv4｜分块容量、IO与合并证明（40分，预计12分钟）

单头稠密Attention，N=2048、d=64、Q/K/V/O均FP16（2B），状态u、m、l及score scratch按FP32（4B）。B_k=32，比较B_q=64与128。教学SM可分配统一片上暂存容量96 KiB，假设每CTA仅需Q tile、K/V tile、u、score scratch以及每行m/l两标量，无分配碎片，其他资源允许驻留至少两个CTA；这是统一容量抽象，不是真实寄存器/Shared可互换。每CTA独占一块Q并遍历全部K/V，忽略L2复用及其他流量。A（12分）：列出容量公式、两个方案的容量和最大驻留CTA数；推导两者HBM流量。B（10分）：计算两次矩阵乘法的FLOP；假设HBM带宽1 TB/s，B_q=64的有效计算能力100 TFLOP/s、B_q=128为50 TFLOP/s，用max模型求两方案时间下界并选择；求128方案严格更优所需的有效计算能力阈值。C（10分）：证明两个不重叠key集合的(m,l,u)合并满足结合律（实数且非空），并说明怎样处理空集合、全掩码行以及浮点舍入。D（8分）：若split-KV由多个CTA产生局部输出及LSE，设计正确合并和跨CTA阶段协议，给出至少三类指标以区分IO、计算和驻留瓶颈。

可选提示：容量按实际数据类型记账；IO与驻留独立计算。证明合并时恢复未缩放的分子、分母，或直接使用集合不变量。
