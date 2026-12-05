---
title: "GPU同步、原子操作与Warp/Block内存作用域"
track: arch
number: 47
date: 2026-12-05
week: 7
minutes: 16
kind: full
summary: "区分同步会合、内存排序、原子性和调度进展，推导屏障等待及原子聚合成本。"
tags: [GPU, CUDA, synchronization, atomics, memory-model, TSO]
diagram: mermaid
---

# 第47课：GPU同步、原子操作与Warp/Block内存作用域

第7周第5节，约16分钟，测评另计。第43—46课解释了SIMT、调度、Occupancy和执行流水线；今天解决并行线程如何正确交换数据。

## 一、动机：数据写了，为什么别人还不能读？（2分钟）

假设Warp A把数据写入Shared Memory，Warp B需要用这些数据做矩阵乘法。即使A和B位于同一SM，调度器也可以先发射B；A的Store发射、完成与B可以合法观察其结果并非同一事件。

必须分别检查四个性质：

| 性质 | 问题 |
|---|---|
| 原子性 atomicity | 一次读改写是否不可分割？ |
| 排序 ordering | 哪些内存操作必须先于另一些操作被观察？ |
| 会合 rendezvous | 消费者是否等待生产者到达指定位置？ |
| 进展 progress | 生产者能否获得资源继续执行？ |

Scoreboard解决操作数依赖，不提供一般跨线程同步。Cache coherence解决相应地址的数据一致性，也不自动建立跨地址的程序顺序。

## 二、Barrier：让一组线程在同一阶段会合（3分钟）

例如一个64线程Block，前32个线程写入共享数组，后32个线程读取：

~~~cpp
__shared__ int s[32];
int t = threadIdx.x;
if (t < 32) s[t] = input[t];
__syncthreads();
if (t >= 32) output[t - 32] = s[t - 32];
~~~

屏障必须位于所有参与者都能到达的位置，不能只放在生产者的分支内部。假设一维Block恰为64线程，数组地址合法，无其他写入。Block屏障同时提供会合和参与者之间相应的内存顺序；同Warp通信可使用合法mask的 __syncwarp(mask)。

~~~mermaid
flowchart LR
 A["Warp A 写入 s"] --> C["Block Barrier"]
 B["Warp B 到达"] --> C
 C --> D["Warp B 读取 s"]
 C --> E["Warp A 继续"]
~~~

定义第i个Warp抵达时刻 a_i，屏障完成附加开销 h，参与Warp数 n。采用所有Warp在同一时刻释放、没有其他阻塞的教学模型：

$$t_{\rm release}=\max_i a_i+h,\qquad w_i=t_{\rm release}-a_i.$$

总等待为：

$$W_{\rm stall}=\sum_i w_i=n(\max_i a_i+h)-\sum_i a_i.$$

平均等待为 max(a_i)−mean(a_i)+h。因此最慢Warp决定阶段释放时间，而不是平均Warp。

例：四个Warp于10、14、18、30周期到达，h=4。共同释放时刻34；等待24、20、16、4，合计64 warp-cycles，平均16周期。若将最后一个Warp的到达提前到22，释放为26，等待16、12、8、4，合计40。屏障的硬件开销不变，负载均衡仍能减少等待。

warp-cycles是累计等待，不是Kernel墙钟时间；其他Block可能隐藏等待。真实屏障吞吐、线程参与规则、调度开销依架构而异。

## 三、Fence与Scope：排序不是会合（2分钟）

| 操作 | 作用 |
|---|---|
| __syncwarp(mask) | 指定Warp参与者会合及内存排序 |
| __syncthreads() | Block内参与线程会合及内存排序 |
| __threadfence_block() | 调用线程的Block作用域内存排序 |
| __threadfence() | 调用线程的Device作用域内存排序 |
| __threadfence_system() | 调用线程的System作用域内存排序 |

Fence不是等待所有其他线程抵达的Barrier，也不是保证脏数据已经物理写入HBM的命令。共享内存的地址空间与同步作用域是两个概念：扩大scope不会使普通Block私有Shared Memory自动变成跨Block共享空间。

对于两个不同Block之间的同步，block scope不足；同一GPU可使用device scope。CPU与GPU之间直接原子通信需要system scope并满足内存类型、硬件原子支持等条件，或者使用CUDA运行时的事件、Stream同步与数据传输。

## 四、Release/Acquire：如何证明消息发布正确？（3分钟）

考虑一次性消息传递。payload为普通全局内存对象，flag为初始0的device-scope原子变量，两个参与线程均最终能执行，无其他读写及复用。

~~~cpp
#include <cuda/atomic>
// 以下为两个GPU线程分别执行的伪代码
// flag: cuda::atomic<int, cuda::thread_scope_device>
// producer:
payload = 42;
flag.store(1, cuda::memory_order_release);
// consumer:
while (flag.load(cuda::memory_order_acquire) != 1) {}
int v = payload;
~~~

定义 sb 为同线程 sequenced-before，sw 为 synchronizes-with，hb 为 happens-before。若acquire读取本次release写入的1，且作用域覆盖双方，则：

~~~mermaid
flowchart LR
 W["写 payload=42"] -->|sb| R["release flag=1"]
 R -->|sw: acquire读到本次写入| A["acquire flag=1"]
 A -->|sb| L["读 payload"]
~~~

$$W_{\rm payload}\xrightarrow{sb}S_{\rm release}
\xrightarrow{sw}L_{\rm acquire}\xrightarrow{sb}R_{\rm payload}.$$

hb包含上述关系的传递闭包，故写payload happens-before读payload。在没有其他写入时，v必须为42。原子flag不是数据本身，作用是发布完成状态并连接双方的顺序。

反例：如果flag采用relaxed原子读写，则flag本身仍具有原子性，但不单独建立payload的hb；普通payload冲突读写可能构成未定义行为的数据竞争，不能把它描述成仅仅“有时读0”。volatile也不能替代正确同步。Release/acquire并非任意两条操作自动同步，必须满足读自关系与scope要求。复用缓冲还需消费者完成的反向确认或其他生命周期协议。

## 五、重新理解TSO Store Buffering（2分钟）

初始X=Y=0；两个CPU核心各执行一个普通机器级Store和另址Load：

~~~text
Core 0                 Core 1
STORE X=1              STORE Y=1
r0=LOAD Y              r1=LOAD X
~~~

x86-TSO允许(0,0)：各Store可先留在本核Store Buffer，随后另址Load读到尚未被其他核更新的值。Store退休不等于其他核可见，更不等于DRAM写回。

SC则禁止双零，因为程序顺序与读到初始值要求：
$$S_X\prec L_Y\prec S_Y\prec L_X\prec S_X,$$
形成顺序环。

CUDA/C++中若用覆盖双方的同一作用域原子X、Y表达同样测试，relaxed允许双零。仅将store改为release、load改为acquire仍不排除双零：两个load都读初始值，没有读到对方release，因此没有跨线程sw边。若四个操作均为同一覆盖双方作用域的seq_cst原子操作，则双零被禁止。不要把x86机器指令litmus直接写成无同步的普通C++共享变量测试；那可能是数据竞争。

## 六、Atomic：防止丢失更新，却可能引入争用（3分钟）

两个线程执行 counter++，如果拆成读、加、写，两者可同时读0并各自写1，最终为1而不是2。atomicAdd等原子RMW使各次更新不可分割；传统CUDA原子函数通常采用relaxed排序，原子计数不等于其他数据已经发布。

定义N为全局原子请求数，地址j承担请求比例p_j，每个地址的理想服务率μ_j，整个原子执行资源服务率μ_total（请求/周期）。固定流量与服务率模型：

$$\lambda\le\min\left(\mu_{\rm total},\min_{j:p_j>0}\frac{\mu_j}{p_j}\right),\qquad
T\ge\max\left(\frac{N}{\mu_{\rm total}},\max_j\frac{Np_j}{\mu_j}\right).$$

例如1024次加法集中于一个地址，每地址每8周期服务1次，服务工作量为8192周期。若均匀分布到4个独立地址，整体资源足够，理想服务工作量下界变为2048周期。实际GPU可能合并原子请求、在L2等处处理或受到共享管线限制，这不是任何硬件固定的原子延迟。

若1024个线程都对同一个bin加1，且每Warp满32线程，可先局部归约再执行一次全局加32：

~~~text
原始：32 lanes → 32 atomicAdd(counter, 1)
聚合：32 lanes → warp reduction → 1 atomicAdd(counter, 32)
~~~

Warp聚合将全局请求从1024降至32，计数仍为1024。若局部归约与全局服务严格串行，额外局部成本H的严格盈亏条件为：

$$H<(N-N')/\mu.$$

对单地址每8周期服务一次的例子，H必须小于7936周期。若原子本身不是瓶颈、归约带来大量共享内存和同步开销，收益可能消失。浮点归约改变加法顺序，可能改变舍入；整数计数示例假设无溢出和无外部观察中间状态的需求。

## 七、正确性之外：跨Block进展与实验（1分钟）

普通Grid不保证所有Block同时驻留。若消费者占满SM资源并自旋，生产者尚未获得驻留机会，即使release/acquire使用完全正确，也可能无法终止。优先使用同一Stream的两个顺序Kernel；不同Stream用Event建立依赖。主机消费前等待相关操作完成，若需要D2H也要等待传输。需要Grid内屏障时，使用满足设备支持及驻留限制的合作式启动与grid.sync()。

实验：固定总任务量、精度、频率与数据布局，分别扫描bin分布、局部归约方式、Block Size、到达偏斜。观察原子请求数及吞吐、Barrier stall、Eligible Warp、Shared Memory流量及冲突、HBM物理字节和Kernel时间。用Compute Sanitizer的synccheck/racecheck辅助检查其支持范围内的问题；不能将未报告错误当成完整内存模型证明。

## 八、总结与下一讲

屏障等待由最大到达时刻决定；Fence提供排序而不提供会合；原子性不等于发布；匹配的release/acquire通过hb证明消息传递；正确的内存顺序也不保证调度进展。原子聚合用局部计算换取较少的全局争用。

参考： [CUDA C++ Memory Model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html)、[Cooperative Groups](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cooperative-groups.html)、[PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html)、[CUDA Programming Guide 12.6](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-c-programming-guide/index.html)。

下一讲：第48课（2026-12-06），GPU Warp Collective与并行归约：Shuffle、Ballot、树形归约与Scan。进一步研究如何在正确同步的前提下减少共享内存流量及原子争用。

## 九、四级分级测评（100分）

首次发放不展示标准答案，第四题按Rubric人工审阅。

### Lv1｜Fence与Barrier（15分，预计2分钟）

同一个Block内，Warp A写入共享内存数组，Warp B随后需要读取。A执行了__threadfence_block()，B没有执行任何同步或握手。哪项最准确？

A. Fence会等待B抵达相同位置，因此读必然正确。
B. Fence会使所有Block同时驻留。
C. 仅有A的Fence不能建立B已在写入之后读取的保证；需要合法的Block屏障或匹配的发布/获取协议。
D. 只要A和B同属一个SM，普通读写就自动同步。

提示（可选）：分开考虑写入的顺序和消费者何时开始。

### Lv2｜屏障等待Trace（20分，预计4分钟）

四个Warp到达同一Block屏障的时刻分别为8、13、21、26周期。教学模型中全部到齐后还需3周期才能释放所有Warp，期间没有其他开销。求四个Warp从到达至释放的等待时间之和（warp-cycles）。

提示（可选）：先求共同释放时刻，再分别减去各Warp的到达时刻。

### Lv3｜读自关系、作用域与进展（25分，预计5分钟）

考虑两个不同Block中的线程，X、Y、flag均为初始0的device-scope原子整数。假设线程最终均能运行，无其他写入。另考虑普通payload的消息发布与CUDA同步。选择全部正确陈述。

A. 两个线程分别执行X.store(1,relaxed); r0=Y.load(relaxed) 和 Y.store(1,relaxed); r1=X.load(relaxed)，两个读均为0不被relaxed规则禁止。
B. 将上述store改为release、load改为acquire，便必然禁止两个读均为0。
C. 若消费者的device-scope acquire load读取生产者对同一flag的device-scope release store，则此前普通payload写入可以通过happens-before与消费者随后读取建立正确顺序。
D. 将两个不同Block之间的发布和获取都改为block scope，仍必然建立相同的同步关系。
E. 原子加能够避免计数器的丢失更新，但relaxed原子加本身不构成其他普通数据的发布协议。
F. 普通Grid内使用正确的device-scope release/acquire即可保证任何跨Block自旋协议终止。

提示（可选）：检查acquire实际读到了谁写入的值、作用域是否覆盖双方，以及内存安全和进展是否为同一性质。

### Lv4｜原子聚合、发布与进展综合设计（40分，预计12分钟）

某GPU直方图Kernel有64个Block，每Block256线程（8个32线程Warp），每线程恰好产生一个对同一bin的增量1。初始计数为0，不溢出。A（12分）：朴素版每线程做一次全局原子加，优化版每Warp归约后由一个lane做全局原子加，再优化版每Block局部归约后由一个线程做全局原子加。计算三者全局原子请求数及最终计数，证明批量聚合保持整数加法结果。B（10分）：教学模型中该bin的全局原子服务率为1次/8周期，三种方案的局部处理成本分别为0、5000、12000周期，已包含所有归约与同步开销，且与全局原子服务严格串行。求三者时间及最快方案；写出Block聚合相对Warp聚合的局部额外成本盈亏条件。C（10分）：各Block还写入独立普通payload，最后主机或后续Kernel需读取全部payload。给出安全的同一stream分阶段方案，并解释为何将全局计数器改为relaxed原子操作不能单独发布payload；若改用每Block一个device-scope ready flag，给出release/acquire协议及其适用范围。D（8分）：解释普通Grid消费者自旋可能死锁的资源条件，给出避免方案，并设计微基准区分原子争用、屏障负载不均、额外局部流量和全局访存瓶颈。

提示（可选）：先区分请求次数与累加值；再计算同一地址的服务时间。发布协议要检查读自关系、作用域与进展。

评分后：80分及以上按计划进入下一专题，60—79分补一例，低于60分重点复习再练，不改变课号。
