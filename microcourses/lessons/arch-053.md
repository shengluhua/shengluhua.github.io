---
title: "异步数据搬运与Software Pipelining：cp.async、双缓冲和多阶段流水线"
track: arch
number: 53
date: 2026-12-11
week: 8
minutes: 16
kind: full
summary: "区分复制延迟和启动间隔，推导有限循环缓冲的精确稳态吞吐与有限批次递推，理解cp.async完成语义及资源约束。"
tags: [GPU, CUDA, cp.async, TMA, software-pipelining, double-buffering, occupancy]
diagram: mermaid
---

# 第53课：异步数据搬运与Software Pipelining——cp.async、双缓冲和多阶段流水线

2026年12月11日，第8周第4节，约16分钟（测评另计），进度53/84。

## 一、动机：为什么Tile复用之后仍然会等数据？（2分钟）

上一课的Register Tiling减少了Shared→Register逻辑操作数读取，但每个K阶段仍需从Global Memory搬入A/B Tile。若搬运300周期、计算120周期，串行执行每Tile耗时420周期。计算单元在等待数据时无法处理这个Tile。

异步复制将发起搬运和等待搬运完成分开，使当前Tile计算可以与下一Tile复制重叠。传统Global→Shared复制通常经历Global Load→线程数据寄存器→Shared Store；Ampere（sm_80）起支持硬件加速的普通cp.async，可直接把Global数据送入Shared，减少用于中转数据的寄存器，但地址和控制仍有开销，且不保证绕过所有Cache。

~~~text
传统：Global → LD → Register → ST → Shared → 计算
异步：Global ───── cp.async ─────→ Shared → 计算
                              同时计算旧Tile
~~~

延迟隐藏不等于降低单次访问延迟，也不等于提高HBM峰值带宽。

## 二、双缓冲与多阶段缓冲（2分钟）

设p个Shared缓冲槽，Tile i使用槽i mod p。p=1时必须在消费者完成后才能填入下一Tile；p=2时可计算槽0并填入槽1，然后交换角色；p>2可提前发出更多复制。

~~~mermaid
flowchart LR
 F["FREE"] -->|"发起复制"| A["FILLING"]
 A -->|"确认复制完成并发布"| R["READY"]
 R -->|"消费者开始"| C["CONSUMING"]
 C -->|"全部消费者释放"| F
~~~

每槽必须遵守两条依赖：复制完成先于消费；全部消费完成先于覆盖。不能只等待复制而忘记缓冲区生命周期。循环使用槽时还要区分不同代际，避免将上一轮的ready当成下一轮的ready。

## 三、数学模型：到底需要几个缓冲槽？（4分钟）

| 符号 | 含义 |
|---|---|
| L | 从发起复制到数据就绪的固定延迟，周期 |
| D | 相邻Tile复制允许的最小启动间隔，周期 |
| C | 单计算资源处理一Tile的时间，周期 |
| p | 循环槽数，包括正在计算的槽 |
| n | Tile总数 |
| τ | 稳态平均每Tile间隔 |

假设复制可多笔在途，复制与计算可以独立重叠，计算按Tile顺序且一次只能执行一个Tile，槽从复制启动直到计算结束持续占用。无其他指令、同步、排队开销，使用连续时间理想模型。D体现复制吞吐限制；若每Tile物理流量为b、有效复制带宽为B，则D至少为b/B。L与D不能混为一谈。

三个独立的下界：复制资源要求τ≥D；计算资源要求τ≥C；每个Tile至少占用一个槽L+C周期，长期平均在用槽数至少为(L+C)/τ，因此pτ≥L+C。

$$\boxed{\tau^*=\max\left(D,C,\frac{L+C}{p}\right)}$$

为什么不仅是下界？令第i个Tile在a_i=iτ启动复制，s_i=a_i+L开始计算，f_i=s_i+C结束。τ≥D保证复制入口合法，τ≥C保证计算不重叠，a_(i+p)≥f_i由pτ≥L+C保证，所以取该最大值即可构造合法均匀调度。这里是连续时间的稳态最优值；真实离散周期和硬件约束需另行分析。

若D≤C，要让计算侧持续忙碌，须满足pC≥L+C：

$$\boxed{p_{\min}=1+\left\lceil L/C\right\rceil}$$

多出的1代表正在计算、尚未释放的槽。若D>C，则无论槽数多大都无法持续每C周期处理一个Tile，复制吞吐成为瓶颈。

例：L=300、D=60、C=120周期。

| p | 最优稳态间隔（周期） | 计算资源利用率 C/τ |
|---:|---:|---:|
| 1 | 420 | 28.57% |
| 2 | 210 | 57.14% |
| 3 | 140 | 85.71% |
| 4 | 120 | 100% |

双缓冲只能提前覆盖一个计算周期，仍不足以完全隐藏300周期复制延迟。4个槽才足够。进一步增加槽数不再提高这个模型的稳态吞吐。

### 有限批次：不能直接用nτ估计完成时间

令a_i为复制启动时刻，s_i为计算开始，f_i为计算结束。初始a_0=0；不存在的前驱约束忽略。

$$a_i=\max(a_{i-1}+D,f_{i-p})$$
$$s_i=\max(a_i+L,f_{i-1}),\qquad f_i=s_i+C$$

该递推总是尽早启动；所有约束仅依赖更早的事件且为单调下界，按i归纳可证其给出此模型的最早完成时刻。总时间为f_(n-1)，包括填充、气泡与排空。

上例取5个Tile：

| i | 双缓冲复制启动 | 双缓冲计算区间 | 四缓冲复制启动 | 四缓冲计算区间 |
|---:|---:|---|---:|---|
| 0 | 0 | 300–420 | 0 | 300–420 |
| 1 | 60 | 420–540 | 60 | 420–540 |
| 2 | 420 | 720–840 | 120 | 540–660 |
| 3 | 540 | 840–960 | 180 | 660–780 |
| 4 | 840 | 1140–1260 | 420 | 780–900 |

单缓冲总时间2100周期，双缓冲1260周期，四缓冲900周期。四缓冲填充后计算连续，但仍支付首个Tile的300周期等待。有限批次加速比约2.33，而理想长期比值420/120=3.5。

## 四、cp.async的真实执行语义（3分钟）

Ampere普通cp.async支持每线程4、8、16B复制（具体缓存限定符有额外限制），自然对齐且地址合法。cp.async.commit_group将调用线程尚未提交的复制组成一组，不代表完成。cp.async.wait_group N确保较旧的组完成，允许最近N组仍在途；N=0等待已提交的所有组。wait_all也会提交未提交的复制。线程级wait仅提供相应复制的完成与可见性保证，不是普通内存操作的通用Fence，也不是Block屏障。

~~~text
commit G0 → commit G1 → commit G2
wait_group 1：G0、G1已完成；G2可能仍在途
wait_group 0：全部已提交组完成
~~~

下例是双缓冲的CUDA C primitives教学片段，假设Block恰有128线程，tiles>0，输入输出各有128*tiles元素且不别名，每个CTA独立处理自己的切片。每个线程复制一个自然对齐float，读取邻居的数据以展示跨线程同步。所有线程统一执行commit、wait与屏障；仅示意单CTA切片，实际多CTA需加独立偏移。

~~~cpp
#include <cuda_pipeline.h>
__global__ void example(const float* in, float* out, int tiles) {
    __shared__ float buf[2][128];
    int t = threadIdx.x;
    __pipeline_memcpy_async(&buf[0][t], &in[t], 4);
    __pipeline_commit();
    for (int i = 0; i < tiles; ++i) {
        int cur = i & 1, nxt = cur ^ 1;
        if (i+1 < tiles) {
            __pipeline_memcpy_async(&buf[nxt][t],
                                    &in[(i+1)*128+t], 4);
            __pipeline_commit();
            __pipeline_wait_prior(1);
        } else {
            __pipeline_wait_prior(0);
        }
        __syncthreads(); // 所有线程的当前复制均完成
        out[i*128+t] = 2.0f * buf[cur][(t+1)&127];
        __syncthreads(); // 全部消费者结束，才允许复用槽
    }
}
~~~

尾轮必须排空；否则只等待旧组可能使最后一组仍未完成。真实CUDA还需要注意warp entanglement：发散的commit可能使底层warp共享批次序列推进多次，引发额外等待，宜保持提交和相关到达操作会合。Hopper（sm_90）起TMA可通过描述符组织大块多维数据搬运，配合异步完成屏障与生产者/消费者分工。普通cp.async与TMA的完成协议不可机械互换。

CUTLASS在CTA Shared Tile和Warp寄存器片段两层应用流水线，使搬运与计算重叠；低Occupancy的GEMM尤其受益，但不能据此推断任何配置的实测速度。

## 五、资源约束：为什么更多阶段可能更慢？（3分钟）

沿用第52课GEMM，单槽Shared容量s=e B_K(B_M+B_N)。p槽容量为ps，忽略对齐碎片和额外临时空间时：

$$b(p)=\min(b_{\rm other},\lfloor S/(ps)\rfloor),\quad N(p)=w b(p)$$

其中S是SM可用Shared，b_other包含寄存器、线程、Block等其他驻留上限，w为每CTA Warp数。真实分配还需向上对齐。C、D、L也可能随驻留量和并发流量改变，因此应重新建模，而不是固定其他指标后无限加深流水线。

教学反例：64 KiB Shared、单槽8 KiB、每CTA 8 Warp，其他资源最多8 CTA。L=300，D=60。人为设C(N)=max(120,3840/N)，模拟低驻留导致有效计算吞吐下降。

| p | 常驻CTA | 常驻Warp | C(N) | τ |
|---:|---:|---:|---:|---:|
| 1 | 8 | 64 | 120 | 420 |
| 2 | 4 | 32 | 120 | 210 |
| 3 | 2 | 16 | 240 | 240 |
| 4 | 2 | 16 | 240 | 240 |

最优p=2而非4。这里C(N)是教学设定，不能直接拿Occupancy比例推断实际计算能力。

联系Little定律：若发起速率为λ Tile/cycle，平均在途复制约λL个Tile；槽总占用还包括等待消费和正在消费的Tile，至少λ(L+C)。固定p不等于所有p个槽都在进行复制。若HBM带宽已经饱和，加深流水线不能突破带宽上限；若是MLP不足，增加合理的在途请求才可能提高吞吐。

## 六、正确性、实验与下一讲（2分钟）

CPU TSO中Store退休不等于对其他核心全局可见，也不等于写回DRAM。GPU异步复制同理必须区分发起、完成、向消费者发布以及槽释放，但GPU不采用x86-TSO。只执行普通Block Barrier不能替代异步复制的完成等待；只执行线程级wait也不能替代跨线程会合。生产者与消费者如果位于普通Grid不同Block，还必须独立检查执行进展，不可默认所有Block同时驻留。

实际调优时固定GEMM维度、精度、Tile形状与工作量，扫描p=1…可行上限，检查实际SASS是否生成异步复制、Shared/寄存器分配及Spill、Active/Eligible Warp、Scoreboard和Barrier等待、DRAM字节与吞吐、最终Kernel时间。用相同驻留资源的对照隔离复制机制，用不同工作集和独立请求数量区分延迟与带宽瓶颈。所有本课周期数据均为理论算例，代码未实机编译。

本课核心：τ*=max(D,C,(L+C)/p)，完全隐藏复制延迟的条件是D≤C且p≥1+ceil(L/C)，有限批次需用事件递推，最优深度还受到Shared/寄存器和Occupancy的约束。

参考：[CUDA Advanced Kernel Programming](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html)、[PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)、[CUDA Pipelines](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/pipelines.html)、[CUTLASS Efficient GEMM](https://docs.nvidia.com/cutlass/4.8.1/media/docs/cpp/efficient_gemm.html)。

下一讲：第54课（2026年12月12日，第8周第5节）《Kernel Fusion与IO-aware算法：从Softmax到FlashAttention》。研究中间张量物化成本、在线Softmax与分块归约、融合和资源压力的权衡。

## 七、四级测评（100分）

首次不公布答案。前三题客观判分，第四题人工按Rubric评阅。80分及以上继续下一专题，60–79分补一例，低于60分回顾第三至第六节并再练；不改变既定课号。

### Lv1｜异步复制与数据依赖（预计2分钟） · 15分

一个CTA发出下一Tile的异步Global→Shared复制，同时计算当前Tile。下一Tile尚未确认完成。下列哪项正确？

A. 异步指令返回意味着下一Tile已经可以由所有Warp读取。

B. 当前Tile与下一Tile必须共用同一缓冲区才能重叠。

C. 可以计算独立的当前Tile，但读取下一Tile前必须确认复制完成并建立所需的跨线程同步。

D. 只要使用异步复制，就不再受HBM带宽约束。

可选提示：区分请求发出、复制完成、跨线程可见性。

### Lv2｜有限双缓冲Trace（预计4分钟） · 20分

一个CTA有2个循环缓冲槽，4个Tile按序处理。复制延迟L=90周期，复制启动间隔D=30周期，单计算资源每Tile耗时C=40周期；复制和计算可重叠，同槽从复制启动到计算结束一直被占用，结束时可立即复用。第0个Tile在t=0启动，其余复制和计算均尽早进行。求第3个（最后一个）Tile计算结束时刻。

可选提示：分别写出复制启动、数据就绪、计算开始与结束时刻，并检查同槽的上一次计算。

### Lv3｜带宽、缓冲与完成语义（预计5分钟） · 25分

针对本课固定延迟、单计算资源、循环槽模型，以及Ampere普通cp.async，选择所有正确陈述。

A. 若复制最小启动间隔D大于计算耗时C，无限增加缓冲槽也不能达到每C周期一个Tile。

B. cp.async.commit_group表示本组复制已全部完成。

C. 当D≤C时，要在计算侧无气泡稳态运行，缓冲槽至少需要1+ceil(L/C)个（包括正在消费的槽）。

D. 每个线程对其复制组执行wait_group 0后，即使没有跨线程同步也必然可以读取其他Warp复制的任意数据。

E. 双缓冲可能降低CTA驻留数量；即使复制延迟重叠改善，端到端时间也可能增加。

F. 只要所有Bank均无冲突，生产者就可以覆盖仍被消费者读取的缓冲槽。

可选提示：区分带宽限制、槽生命周期及复制组的作用域。

### Lv4｜流水线深度联合优化（预计12分钟） · 40分

教学SM有64 KiB Shared Memory，最大64个常驻Warp，每CTA有8个Warp，每槽8 KiB；其余约束允许最多8个CTA。p为槽数，p∈{1,2,3,4}。复制延迟L=240周期，复制启动间隔D=80周期。给定驻留Warp数N时，每Tile计算耗时C(N)=max(100,3200/N)周期；这是人为给定的有效计算能力模型，不是硬件定律。各资源已按同一CTA等价工作量归一化，比较连续时间理想稳态启动间隔。A（12分）：证明τ≥max(D,C,(L+C)/p)，并构造达到此界的均匀调度。B（10分）：求每个p的驻留CTA/Warp、C(N)、τ，并选最优p。C（10分）：若Shared容量增至128 KiB、其他条件不变，重新计算各p，并解释瓶颈迁移；在C固定100且D≤C时求完全隐藏复制延迟的最小p。D（8分）：为循环缓冲设计正确的生产者/消费者协议，解释commit、wait和跨Warp同步的区别，并给出区分带宽不足、延迟不足、资源驻留损失的实测方法。

可选提示：先按完整CTA计算容量，再使用每种配置各自的C(N)；证明时考虑一个槽至少被占用多久。
