---
title: "Register Tiling与GEMM：从线程级复用到寄存器压力"
track: arch
number: 52
date: 2026-12-10
week: 8
minutes: 16
kind: full
summary: "从线程级外积推导寄存器复用、分层GEMM流量、微块形状与资源驻留，构建多层性能下界并讨论同步。"
tags: [GPU, CUDA, GEMM, register-tiling, arithmetic-intensity, occupancy, roofline]
diagram: mermaid
---

# 第52课：Register Tiling与GEMM——从线程级复用到寄存器压力

2026年12月10日，第8周第3节，约16分钟（测评另计）。进度52/84。

## 一、动机：为什么一个线程计算多个输出反而更快？（2分钟）

第50课优化了Global Memory的地址合并，第51课优化了Shared Memory的Bank并行性。今天研究第三层：如何让读入寄存器的操作数被反复使用。矩阵乘法 \(C=AB\) 的每个输出需要K次乘加。如果每个线程只负责一个输出，它通常在每个k步读取一个A和一个B，然后执行一次FMA。如果一个线程负责一个2×2输出微块，它只需读取2个A和2个B，就能执行4次FMA，而不是读取8个操作数。计算量不变，逻辑操作数读取减半。

~~~text
             b0       b1
 a0        c00+=    c01+=
 a1        c10+=    c11+=
 每行复用a，每列复用b；四个c在寄存器内累加
~~~

~~~mermaid
flowchart TD
 A["HBM：完整矩阵"] --> B["Shared Memory：CTA Tile"]
 B --> C["Register File：线程微块与操作数"]
 C --> D["FMA / 矩阵运算"]
 D --> E["寄存器累加器"]
 E --> F["Epilogue：输出重排并写回"]
~~~

这不是减少数学计算量，而是提高每次数据搬运的产出。CUTLASS的分层GEMM也采用CTA、Warp、线程或MMA层次的分块；标量SIMT路径可以用线程级外积，Tensor Core则使用协同矩阵片段。

## 二、从外积推导Register Tiling公式（3分钟）

设A为M×K，B为K×N，C为M×N，FP32元素大小e=4B。一个CTA独占BM×BN输出Tile，每个线程独占m×n连续逻辑微块；所有维度整除，beta=0（不读旧C），不使用Split-K。沿K轴每次推进BK，线程累加器一直保留到最终写回。下文的逻辑Shared读取量按每线程取得的操作数字节计数，不是实际SRAM物理流量。

对固定k，一个线程读取m个A和n个B，形成外积：
\[
 c_{ij}\leftarrow c_{ij}+a_i b_j.
\]
共有mn次FMA，按每次2 FLOP计数：
\[
 F_k=2mn,\quad D_{s,k}=e(m+n).
\]
因此线程级逻辑算术强度：
\[
 I_s=\frac{2mn}{e(m+n)}.
\]
K步后，每线程计算量为2mnK，逻辑Shared读取量为eK(m+n)，算术强度不变。若m=n=t，FP32下 \(I_s=t/4\) FLOP/B。

| 微块 | 每步FMA | 每步逻辑读取 | 强度(FLOP/B) |
|---|---:|---:|---:|
| 1×1 | 1 | 8B | 0.25 |
| 2×2 | 4 | 16B | 0.5 |
| 4×4 | 16 | 32B | 1 |
| 8×8 | 64 | 64B | 2 |

固定每线程输出面积Q=mn，则 \(m+n\ge2\sqrt Q\)，等号仅在m=n成立（连续正数模型）。故正方形微块最小化逻辑操作数读取；实际整数因子、CTA形状、向量化、Bank冲突可能使矩形更优。例如固定16个输出，1×16需要17个操作数，4×4仅需8个。这个结论不包含地址生成和物理服务成本。

## 三、两层Tiling究竟分别减少什么？（3分钟）

CTA线程数 \(T=BM\,BN/(mn)\)。每个K阶段从HBM向Shared搬入BM×BK的A与BK×BN的B，逻辑容量为 \(S_b=eBK(BM+BN)\)；假设输入只为本CTA读取一次、没有跨CTA缓存复用、无额外事务且输出写一次，则整个CTA：
\[
 F=2BM\,BN\,K,\quad D_g=eK(BM+BN)+eBM\,BN.
\]
而逻辑Shared→Register读取量为：
\[
 D_s=T\,eK(m+n)=eK\,BM\,BN(1/m+1/n).
\]
这里BK在D_g中消失，因为阶段数K/BK与每阶段流量BK成反比。BK仍影响Shared容量、Barrier次数、搬运粒度与流水线，不能认为它没有作用。对于K远大于Tile尺寸且忽略输出，方形CTA Tile边长b的HBM算术强度约为b/4 FLOP/B；方形线程微块边长t的逻辑Shared强度则为t/4。两级Tiling分别提升不同层次复用。

数值例题：BM=BN=64，K=256，BK=16。无论微块如何选择，F=2097152 FLOP、D_g=147456B、单缓冲Shared=8192B。改变微块得到：

| 微块 | 线程/CTA | 逻辑Shared读取 |
|---|---:|---:|
| 2×2 | 1024 | 4194304B |
| 4×4 | 256 | 2097152B |
| 8×8 | 64 | 1048576B |

注意：逻辑Shared读取量可以远大于Shared容量，因为同一存储空间被多次读取。它也可能大于物理Bank读取量，因为相同字能够广播。不能将逻辑字节直接当成Nsight的DRAM Bytes。

## 四、实现：为什么必须保留累加器？（2分钟）

下面是标量SIMT GEMM的单线程计算伪代码（不包含CTA协同加载与索引边界）：

~~~cpp
float acc[m][n] = {0}; // m,n为编译期常量
for (int k0 = 0; k0 < K; k0 += BK) {
    // 所有线程协同填充As和Bs
    __syncthreads();
    for (int k = 0; k < BK; ++k) {
        float a[m], b[n];
        for (int i = 0; i < m; ++i) a[i] = As[row+i][k];
        for (int j = 0; j < n; ++j) b[j] = Bs[k][col+j];
        for (int i = 0; i < m; ++i)
            for (int j = 0; j < n; ++j)
                acc[i][j] = fmaf(a[i], b[j], acc[i][j]);
    }
    __syncthreads();
}
// 按合法输出映射将acc写回C
~~~

第一道Barrier保证Shared输入已写完，第二道保证所有消费者读完才允许覆盖Tile。每个acc元素属于独立累加链，增加微块既提高复用又提供ILP。但局部数组不保证真正驻留寄存器，应使用编译期展开并检查SASS与Spill。输出微块的连续逻辑坐标不保证相邻Lane的Store合并；高性能GEMM常在Epilogue重排输出。Tensor Core的矩阵片段由Warp协同持有，不应直接套用每线程独占全部矩阵元素的模型。

## 五、寄存器压力与多层Roofline（4分钟）

以 \(r(m,n)=r_0+mn+m+n\) 作为教学寄存器模型，r0包含索引等开销。这假设FP32每个标量占一个32-bit寄存器且操作数同时驻留；实际编译器的活跃区间、预取和地址计算会改变r。

设Warp宽32、寄存器分配粒度GR、Shared分配粒度GS、SM资源R和S。若每CTA有w=ceil(T/32)个Warp，p个Shared缓冲，则
\[
 R_b=wG_R\lceil32r/G_R\rceil,\quad
 S'_b=G_S\lceil peBK(BM+BN)/G_S\rceil.
\]
驻留Block数是Block、线程、Warp、寄存器、Shared五个完整Block容量上限的最小值。常驻Warp Nw=bw，Occupancy=Nw/Wmax。

沿用第三节例题，设SM有65536寄存器、64KiB Shared、64 Warp、2048线程、16 Block上限，GR=256个寄存器、GS=256B，r0=16，单缓冲，Grid足够大。

| 微块 | r | 寄存器/CTA | 驻留Block | Warp | Occupancy |
|---|---:|---:|---:|---:|---:|
| 2×2 | 24 | 24576 | 2 | 64 | 100% |
| 4×4 | 40 | 10240 | 6 | 48 | 75% |
| 8×8 | 96 | 6144 | 8 | 16 | 25% |

8×8的Shared读取减少，但常驻Warp也减少。一个简化的多层资源下界为：
\[
 T_{\rm lower}=\max(F/P,D_s/B_s,D_g/B_g,T_{\rm dep}).
\]
P为有效计算能力，Bs为给定的逻辑操作数交付能力（并非物理SRAM带宽），Bg为HBM字节吞吐。所有资源按同一SM固定工作量归一化，假设可以理想重叠。取P=128 FLOP/cycle、Bs=128逻辑B/cycle、Bg=32 B/cycle，暂不计其他约束：
 
| 微块 | 计算 | Shared | HBM | 综合下界(周期) |
|---|---:|---:|---:|---:|
| 2×2 | 16384 | 32768 | 4608 | 32768 |
| 4×4 | 16384 | 16384 | 4608 | 16384 |
| 8×8 | 16384 | 8192 | 4608 | 16384 |

从2×2到4×4，理想下界减半；从4×4到8×8，Shared逻辑读取再次减半，却不再降低综合下界。反例：如果8×8因较少常驻Warp而使有效P下降到64 FLOP/cycle，计算下界反而变为32768周期。这里没有声称Occupancy与P严格线性；真实吞吐应实测。

## 六、实际优化：如何选择微块？（2分钟）

将寄存器容量、Shared容量、线程映射和整数Tile约束作为可行域，在其中最小化时间模型，而非单独最大化算术强度。寄存器预算至少要考虑mn个累加器以及m+n个操作数的教学活跃集合；实际编译器可能复用寄存器或引入更多临时值。若发生Spill，Local Memory可能增加缓存及HBM流量。

推荐实验：固定CTA Tile、K、精度和输入，扫线程微块形状；记录SASS FMA和Load数量、寄存器/线程和Spill、理论/实际Occupancy、Eligible Warp、Shared wavefront及Bank Conflict、DRAM Bytes、实际时间。再固定微块改变CTA Tile或BK，分别隔离不同层级复用与流水线的收益。

真实CUTLASS GEMM使用分层分块并通过软件流水线重叠数据移动与计算；较多累加器会消耗寄存器，Epilogue可能用Shared重排输出，说明较低Occupancy不一定意味着性能差。具体形状及吞吐随架构和数据类型而变。参考：[NVIDIA CUTLASS Efficient GEMM](https://docs.nvidia.com/cutlass/4.5.2/media/docs/cpp/efficient_gemm.html)、[CUTLASS 技术介绍](https://developer.nvidia.com/blog/cutlass-linear-algebra-cuda/)。

正确性边界：Tile重排与Bank无冲突不建立happens-before；双缓冲仍要保证生产完成后才消费、消费完成后才复用。跨Kernel用同一Stream或Event建立依赖。联系TSO：Store退休不等于相干全局可见，更不等于DRAM写回。GPU不直接采用x86-TSO，指令完成、操作数就绪和内存同步必须分别验证。浮点求和改变K归约顺序可能改变舍入结果。

## 七、总结与下一讲

核心公式：线程强度 \(2mn/[e(m+n)]\)，CTA逻辑Shared流量 \(eKBM BN(1/m+1/n)\)，CTA HBM流量 \(eK(BM+BN)+eBM BN\)。Register Tiling用寄存器容量换Shared层复用和ILP，CTA Tiling用片上容量换HBM层复用。性能取决于最慢资源，不能将各层流量减少倍数相乘。

下一讲：第53课（2026-12-11）《异步数据搬运与Software Pipelining：cp.async、双缓冲和多阶段流水线》。重点推导搬运与计算重叠的条件及缓冲复用正确性。

## 八、四级分级测评（100分）

首次发放不展示参考答案。

### Lv1｜线程级操作数复用（15分，预计2分钟）

固定CTA输出Tile和K，所有输入已在Shared Memory中。把每线程一个输出改为每线程2×2输出，且各输出仍只由一个线程负责。为什么可能减少Shared→Register的逻辑操作数读取量？

A. 因为每个C元素需要的FMA次数减少了。
B. 因为同一线程可将一个A操作数用于多个列、一个B操作数用于多个行，复用寄存器中的值。
C. 因为Shared Memory自动变成HBM的缓存，所有访问都免费。
D. 因为CTA输出Tile不变，所以寄存器数量和Occupancy必然不变。

可选提示：观察外积中一个A值和一个B值分别参与哪些更新。

### Lv2｜微块逻辑读取计数（20分，预计4分钟）

一个线程独占3×5的FP32输出微块，K=20。每个k步从Shared Memory分别读取3个A和5个B，读入寄存器后充分复用，累加器全程驻留寄存器。不计初始化、输出及其他流量。求该线程整个K循环的Shared→Register逻辑读取字节数。

可选提示：先计算每个k步需要的不同A/B操作数数量。

### Lv3｜分层复用与机制边界（25分，预计5分钟）

假设FP32标量外积模型、整除且无边界浪费。选择所有正确陈述。

A. 固定每线程16个输出时，4×4微块的逻辑Shared操作数读取量低于1×16微块。
B. 固定CTA输出面积与总K，仅将BK翻倍，理想CTA输入读取总量必然减半。
C. 将输出累加器留在寄存器中可以避免每个k步都向Shared Memory写回部分和。
D. 逻辑Shared读取量减半，实际Bank服务轮数和HBM流量必然都减半。
E. 更大的微块可能降低Occupancy或导致Spill，即使它提高了操作数复用。
F. 当多个Warp复用同一Shared Tile时，下一轮覆盖该Tile前仍须保证上一轮消费者完成读取。

可选提示：分别分析每线程、CTA、物理Bank与同步四个层次。

### Lv4｜微块选择与多资源联合优化（40分，预计12分钟）

教学SM上，一个64×64 FP32输出CTA完成K=128，BK=16，beta=0。方案A为4×4线程微块单缓冲，方案B为2×8单缓冲，方案C为8×8双缓冲。每线程独占连续逻辑微块。SM有65536个32-bit寄存器、64 KiB Shared Memory、64 Warp、2048线程、16 Block上限；每Warp寄存器向上对齐至256个，Shared按256B对齐，Grid足够大。每线程寄存器模型r=24+mn+m+n，忽略其他分配约束。每SM只按固定一个CTA等价的工作量归一化时间；有效计算能力P(N)=min(256,8N) FLOP/cycle，N为资源允许的常驻Warp数；逻辑Shared操作数交付能力128 B/cycle，HBM带宽32 B/cycle。CTA输入只从HBM读取一次，输出写一次；无跨CTA复用、额外流量、启动排空或其他瓶颈，资源理想重叠。A（12分）：计算三方案线程数、实际寄存器/Block、Shared/Block、常驻Block/Warp及Occupancy。B（10分）：计算三方案FLOP、逻辑Shared读取量、HBM流量与各资源时间下界，比较综合下界。C（10分）：把方案C改为单缓冲并保持其他条件不变，重新计算驻留与时间下界；推导使原双缓冲C严格优于A所需的有效计算能力阈值（固定其他吞吐）。D（8分）：证明固定输出面积mn时正方形连续微块最小化m+n，解释整数约束及物理Bank边界；给出双缓冲正确性条件和至少三类性能测量指标。

可选提示：先算每CTA的线程数和分配后的资源，再逐层记账；比较下界时不要把逻辑Shared字节当成HBM字节。

评分：80分及以上按计划推进，60—79分补一个算例，低于60分重点复习再练，补练不改变课号。开放题人工审阅。
