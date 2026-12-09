---
title: "Shared Memory Bank Conflict：从地址映射到矩阵转置、Padding与Swizzle"
track: arch
number: 51
date: 2026-12-09
week: 8
minutes: 16
kind: full
summary: "通过不同字地址的Bank集合与最大负载推导冲突度，证明gcd规律，结合矩阵转置、Padding、XOR Swizzle和Occupancy优化。"
tags: [GPU, CUDA, shared-memory, bank-conflict, transpose, padding, swizzle, occupancy]
diagram: mermaid
---

# 第51课：Shared Memory Bank Conflict

2026年12月9日，第8周第2节，约16分钟（测评另计）。进度51/84。

## 一、动机：为什么片上存储也会慢？（2分钟）

上一讲的Global Memory Coalescing希望多个lane访问尽量少的32B Sector。Shared Memory的目标却不同：希望不同字分布在尽量多的独立Bank，使其能够并行服务。片上SRAM的低延迟并不意味着任意32个地址都能同一轮读完。

~~~text
8-bank教学示意，每个格子代表一个4B字
字地址    0  1  2  3  4  5  6  7
Bank      0  1  2  3  4  5  6  7
字地址    8  9 10 11 12 13 14 15
Bank      0  1  2  3  4  5  6  7
~~~

字地址0、1、2、3可以并行读；0、8、16、24落在Bank 0的不同位置，必须分轮读取；四个lane全部读字0则可以广播。Bank是并行服务资源，不是Cache Line，也不是HBM的Bank。

NVIDIA官方指南描述的现代CUDA Shared Memory通常有32个Bank，连续32-bit字依次映射到各Bank。以下先用每Bank每轮返回一个4B字、Bank间并行、同字读可广播的教学模型。服务轮数不是指令端到端延迟。

## 二、从地址集合精确推导冲突度（3分钟）

设B为Bank数量（默认32），g=4B为字宽，活跃lane集合为A，lane i的自然对齐32-bit字节地址为a_i，字地址w_i=a_i/g。

$$b_i=w_i\bmod B.$$

对每个Bank j，构造不同字地址集合：

$$Q_j=\{w_i: i\in A,\ w_i\bmod B=j\},\quad c_j=|Q_j|.$$

一次请求至少需要

$$C=\max_{0\le j<B}c_j$$

轮服务。证明：最忙Bank每轮最多服务一个不同字，因此至少C轮；其他Bank可并行服务，每轮从各非空Bank取一个剩余字，则C轮足够。在此模型中，C也是精确服务轮数。

| 32个lane的字地址 | 活跃Bank | 每个最忙Bank的不同字数 | 服务轮数 |
|---|---:|---:|---:|
| i | 32 | 1 | 1 |
| 2i | 16 | 2 | 2 |
| 4i | 8 | 4 | 4 |
| 32i | 1 | 32 | 32 |
| 全部为0 | 1 | 1 | 1 |

最后一行不是32路冲突：32个读取者共享同一个字，只需广播一次。相反，同一普通地址的多线程写入不等于广播归约，不能保证每次写入都生效，更不能代替原子加。

可定义独特字服务效率

$$\eta_{\rm bank}=\frac{\sum_j c_j}{BC}.$$

对于32个不同字，效率为1/C；同字广播时分子是1，虽然该指标仅1/32，但全部32个lane都收到数据。因此不要把独特字效率误读为有效线程比例。

## 三、为什么最大公约数决定冲突？（3分钟）

设完整Warp有B=32个lane，每lane读取不同的32-bit字，w_i=w_0+di，d为正整数步长（单位为字）。

两个lane落入同一Bank的条件为

$$d(i-k)\equiv0\pmod B.$$

令 h=gcd(d,B)，d=hd'，B=hB'，且gcd(d',B')=1。于是B'必须整除i-k。最小正重复周期就是B/h。

因此

$$B_{\rm active}=\frac{B}{\gcd(d,B)},\qquad C=\gcd(d,B).$$

| 步长d（字） | 不同Bank数 | 冲突度 |
|---:|---:|---:|
| 1 | 32 | 1 |
| 2 | 16 | 2 |
| 3 | 32 | 1 |
| 8 | 4 | 8 |
| 16 | 2 | 16 |
| 31 | 32 | 1 |
| 32 | 1 | 32 |
| 33 | 32 | 1 |
| 34 | 16 | 2 |

对于32-bank系统，任意奇数正步长都与32互质；所有完整Warp标量访问因此无冲突。在Global Memory中奇数大步长却可能很不合并。两种优化目标不同。

若仅有前m个lane连续活跃且地址不同，周期P=B/gcd(d,B)，则活跃Bank数为min(m,P)，最忙Bank负载为ceil(m/P)。任意稀疏mask、重复字或不规则地址仍须回到集合公式。d=0是广播，不能套用不同字假设。

例：12个活跃lane以d=8读取，P=4，每个Bank收到3个不同字，C=3，而不是8。

## 四、矩阵转置：Padding为何只加一列就有效？（3分钟）

设输入是M行N列的FP32行主序矩阵，输出为N行M列。直接转置可让Warp连续读取输入的一行，但写出时跨行，步长为4M字节。若M,N为32的倍数且基址32B对齐，单Warp读需要4个32B Sector，直接跨行写需要32个Sector（这是上层请求数，不是实测HBM字节）。

用Shared Memory作为重排缓冲，可令Global读写都连续：

~~~mermaid
flowchart LR
 A["Global输入：按行连续读取"] --> B["Shared Tile：按行写入"]
 B --> C["Block Barrier"]
 C --> D["Shared Tile：按列读取"]
 D --> E["Global输出：按行连续写入"]
~~~

对物理行宽P的tile[r][c]，bank(r,c)=(rP+c+base) mod32。base是基址的Bank偏移，只造成循环平移。

以base=0为例：

~~~text
P=32:                P=33:
          c=0 1 2 3             c=0 1 2 3
r=0           0 1 2 3   r=0         0 1 2 3
r=1           0 1 2 3   r=1         1 2 3 4
r=2           0 1 2 3   r=2         2 3 4 5
r=3           0 1 2 3   r=3         3 4 5 6
~~~

固定行：步长1，始终1轮；固定列：步长P，冲突度gcd(P,32)。P=32时为32路冲突；P=33时为1。Padding增加的容量仅32×4=128B，即3.125%，但列访问服务轮数从32降至1。

教学CUDA代码（独立输入输出，M、N是32的倍数，block=(32,8)，grid=(N/32,M/32)，索引不溢出）：

~~~cpp
__global__ void transpose(float* out, const float* in,
                          int M, int N) {
    __shared__ float tile[32][33];
    int x = threadIdx.x, y = threadIdx.y;
    int bx = blockIdx.x * 32, by = blockIdx.y * 32;
    for (int j = 0; j < 32; j += 8)
        tile[y+j][x] = in[(by+y+j)*N + bx+x];
    __syncthreads();
    for (int j = 0; j < 32; j += 8)
        out[(bx+y+j)*M + by+x] = tile[x][y+j];
}
~~~

每个Warp固定y，x为0至31。第一段写共享行，第二段读共享列，两段Global访问均沿连续地址。屏障保证跨Warp数据准备完成。非整除尺寸应分别给读写加边界谓词，确保有效输出的来源已初始化，所有线程仍参加屏障。

实际架构案例：NVIDIA Best Practices Guide的C=AA^T矩阵乘法优化示例（Tesla V100，不是上述转置Kernel实测）中，有效带宽从未优化的12.8 GB/s，经共享内存改善全局访问达到140.2 GB/s，再通过消除Bank冲突达到199.4 GB/s。这显示两个层次都重要，不表示所有Padding均有相同收益。

## 五、XOR Swizzle：不增加容量也能消除冲突？（2分钟）

对32×32的物理数组，定义逻辑坐标(r,c)到物理坐标的映射

$$f(r,c)=(r,c\mathbin{\mathrm{XOR}}r).$$

由于0≤r,c<32，XOR结果仍在0至31。固定r时，XOR是一个排列；固定c时同样是排列。所以

$$bank(r,c)=c\mathbin{\mathrm{XOR}}r$$

对完整行与列都遍历全部32个Bank。并且(c XOR r) XOR r=c，映射可逆，不会覆盖其他逻辑元素。

使用相同的映射写入与读取，例如tile[y+j][x ^ (y+j)]和tile[x][(y+j) ^ x]。全局地址不变。

| 布局 | 容量 | 行服务轮数 | 列服务轮数 |
|---|---:|---:|---:|
| 32×32 | 4096B | 1 | 32 |
| 32×33 | 4224B | 1 | 1 |
| 32×32 XOR | 4096B | 1 | 1 |

Swizzle并非任意访问模式都无冲突：例如逻辑对角线r=c全部映射到Bank 0的不同字。也可能增加地址计算，破坏向量对齐，或不适合特定Tensor Core/异步搬运指令的布局要求。它是根据访问集合设计的置换，不是普适加速开关。

## 六、跨层成本：Padding为什么可能降低Occupancy？（2分钟）

假设教学SM有32 KiB可用共享内存，分配粒度256B；其他资源允许至少8个Block驻留，每Block 128线程（4 Warp），最多64 Warp/SM。

未Padding时4096B恰好对齐，可驻留8个Block。Padding后4224B需向上对齐为4352B，可驻留floor(32768/4352)=7个Block。因此Warp从32降为28，Occupancy从50%降至43.75%。Swizzle保持原容量。

设M_j为第j类Shared指令次数，C_j为其服务轮数，u为每周期可服务的轮数，J为有效Warp IPC，I为全部Warp指令数，D为HBM物理字节，BW为带宽，T_dep为依赖下界，则

$$T\ge\max\left(\frac{\sum_j M_j C_j}{u},\frac{I}{J},\frac{D}{BW},T_{\rm dep}\right).$$

例：某教学Kernel有100次共享行写及100次列读，服务能力1轮/周期；其他资源时间下界为240周期。未Padding时共享下界3300周期，综合3300；Padding后共享下界200周期，综合240。即使共享轮数减少16.5倍，综合下界比也只有13.75倍。若额外资源压力使发射下界变大，还要重新计算。下界不是实测时间。

## 七、适用边界、实测方法与内存模型（1分钟）

每lane读取8B或16B时，整个Warp可能需要多个基本服务单元，即使每个单元内部没有额外Bank冲突。以完整Warp连续8B读为例，总数据256B，若按128B基本服务单元处理，理想也至少2个wavefront。必须按实际指令拆分及架构分析，不能看到两个wavefront就认为2路冲突。亚字访问、广播、原子操作与不同代际硬件也有专门规则。

Nsight Compute的Shared Memory表可检查Requests、Wavefronts、Bank Conflicts；结合实际SASS、理想wavefront数量、Short Scoreboard、寄存器/共享内存分配、Eligible Warp、DRAM bytes和Kernel Time。比较相同工作量、频率、Block形状和Global访问的原布局、Padding与Swizzle，另控制共享容量使驻留相同，隔离地址指令成本和Occupancy影响。不要把Short Scoreboard单独当成Bank冲突证据。

正确性：Bank Conflict是资源竞争，Data Race是缺少合法同步的冲突访问。两个不同字在同一Bank可以合法访问；同一字的无同步写读即使不产生Bank冲突也不安全。跨Warp共享内存交换应使用合法的Block屏障；循环复用Tile时还要保证所有消费者完成后再覆盖。与TSO的联系：Store退休、相干全局可见和DRAM写回是不同事件；同样，GPU无冲突服务不能推出跨线程happens-before。

本课结论：Global Memory减少Sector请求；Shared Memory分散不同字到Bank；Padding用容量换并行，Swizzle用地址置换换并行。最终应联合考虑指令、驻留资源和数据移动。

参考资料：
- [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
- [CUDA Programming Guide: Writing CUDA SIMT Kernels](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/02-basics/writing-cuda-kernels.html)
- [Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/)
- [Nsight Compute Triage Guide](https://docs.nvidia.com/nsight-compute/ComputeTriage/)

下一讲：第52课（2026-12-10，第8周第3节）《Register Tiling与GEMM：从线程级复用到寄存器压力》。将推导每线程输出微块的计算/Shared Memory流量比，分析Tile大小与Occupancy的权衡。

## 八、四级分级测评（100分）

首次发放不提供标准答案；前三题客观判分，第四题按Rubric审阅。

### Lv1｜广播与Bank冲突（15分，单选，2分钟）

完整32-lane Warp执行一次32-bit Shared Memory读。方案A的所有lane读取同一个字；方案B读取32个不同的字，字地址依次为0,32,64,...,992。两种方案都只涉及Bank 0。在32-bank单字服务教学模型中，哪项正确？

A. 两者均需32轮服务，因为都访问Bank 0。

B. A需1轮，B需32轮，因为同字读取可广播而不同字需分开服务。

C. 两者均需1轮，因为都只涉及一个Bank。

D. A需32轮，B需1轮，因为B的地址不同。

可选提示：统计每个Bank需要返回的不同字，而不是统计线程数量。

### Lv2｜混合地址服务Trace（20分，数值，4分钟）

完整32-lane Warp读取32-bit字，字地址以32-bank对齐基址为原点：lane 0–15读取w=4i（i为lane编号）；lane 16–23读取w=64+8(i−16)；lane 24–31均读取w=0。每Bank每轮返回一个不同字，同字可广播，Bank之间并行。求服务完该指令至少需要多少轮。

可选提示：按bank=w mod 32分组，再对每组的字地址去重。

### Lv3｜模映射、访问宽度与正确性（25分，多选，5分钟）

考虑32-bank、4B字的Shared Memory教学模型，以及实际CUDA访存和同步。选择所有正确陈述。

A. 32个lane按不同字地址、固定正整数步长12读取32-bit数据时，冲突度为4。

B. 32×34的FP32物理布局可以同时使完整Warp的行访问与列访问都无冲突。

C. 若每lane读取8B，理想无冲突指令也可能需要至少两个128B服务单元；不能仅凭两个wavefront判定存在Bank Conflict。

D. 多个lane普通写入同一个字，可以借助读广播语义保证所有写入都正确累加。

E. Padding降低Bank Conflict后，仍可能因共享内存分配粒度而降低Occupancy。

F. Shared Memory地址不冲突意味着跨Warp读写自动满足happens-before。

可选提示：分别检查模运算、访问宽度、资源分配以及内存同步。

### Lv4｜Padding与Swizzle综合设计（40分，开放题，12分钟）

设计32×32 FP32矩阵转置的Shared Memory布局，比较A: tile[32][32]；B: tile[32][33]；C: tile[32][32]，逻辑(r,c)存于物理(r,c XOR r)。行/列均由满32-lane Warp访问32个不同字。教学SM：32 KiB共享内存，分配粒度256B，64 Warp、2048线程、16 Block上限；每Block 128线程、每线程32寄存器，寄存器总数65536，忽略寄存器碎片；4个静态均匀分配的单发射调度器，每Warp一条独立链，依赖间隔8周期。固定工作量每SM有128次Shared行写和128次列读，A/B共1120条Warp指令（含共享访存）；C另有X条地址计算指令，先取X=96。每周期可处理1个Shared服务轮，HBM流量4096B、带宽32B/cycle；各资源理想重叠，按max比较下界，忽略其他成本。A（12分）：证明三种布局行列Bank映射与冲突度，并说明C可逆。B（10分）：计算共享内存实际分配、常驻Block/Warp和理想IPC。C（10分）：计算三种综合时间下界，推导C严格优于B的X阈值；指出下界并非实际加速保证。D（8分）：给出合法跨Warp同步与边界处理，设计区分Bank冲突、地址计算和Occupancy变化的微基准。

可选提示：先逐布局求每行/列服务轮数，再计算完整Block容量，最后比较各资源时间下界；XOR映射按固定行或固定列分析。

80分及以上按计划进入下一专题；60–79分补一例；低于60分重点复习第二至第六节再练。不改变课号。
