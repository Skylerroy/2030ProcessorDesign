# 符号与约定

## 通用符号 {#通用符号 .unnumbered}

|                        |                                                                        |
|:-----------------------|:-----------------------------------------------------------------------|
| $f$                    | 时钟频率（Hz）                                                         |
| $T$                    | 时钟周期（s），$T = 1/f$                                               |
| $\mathrm{CPI}$         | 每条指令的平均时钟周期数（Cycles Per Instruction）                     |
| $\mathrm{IPC}$         | 每周期指令数（Instructions Per Cycle），$\mathrm{IPC}= 1/\mathrm{CPI}$ |
| $N$                    | 流水线级数或发射宽度（视上下文而定）                                   |
| $W$                    | 发射/提交宽度                                                          |
| $n$                    | 指令数量                                                               |
| $r_{\mathrm{miss}}$    | 缺失率                                                                 |
| $r_{\mathrm{hit}}$     | 命中率，$r_{\mathrm{hit}}= 1 - r_{\mathrm{miss}}$                      |
| $t_{\mathrm{penalty}}$ | 缺失惩罚（时钟周期数）                                                 |
| $\mathrm{Speedup}$     | 加速比                                                                 |

## 缩略语 {#缩略语 .unnumbered}

|      |                                                                       |
|:-----|:----------------------------------------------------------------------|
| ALU  | 算术逻辑单元（Arithmetic Logic Unit）                                 |
| AGU  | 地址生成单元（Address Generation Unit）                               |
| BHT  | 分支历史表（Branch History Table）                                    |
| BTB  | 分支目标缓冲区（Branch Target Buffer）                                |
| CPI  | 每指令周期数（Cycles Per Instruction）                                |
| CXL  | 计算快速链接（Compute Express Link）                                  |
| DVFS | 动态电压频率调节（Dynamic Voltage and Frequency Scaling）             |
| FMA  | 融合乘加（Fused Multiply-Add）                                        |
| GAA  | 全环绕栅极（Gate-All-Around）                                         |
| HBM  | 高带宽存储器（High Bandwidth Memory）                                 |
| ILP  | 指令级并行性（Instruction-Level Parallelism）                         |
| ISA  | 指令集架构（Instruction Set Architecture）                            |
| LLC  | 末级缓存（Last-Level Cache）                                          |
| LSQ  | 加载/存储队列（Load/Store Queue）                                     |
| MSHR | 缺失状态保持寄存器（Miss Status Holding Register）                    |
| NoC  | 片上网络（Network-on-Chip）                                           |
| OoO  | 乱序执行（Out-of-Order）                                              |
| PPA  | 性能-功耗-面积（Performance-Power-Area）                              |
| PRF  | 物理寄存器文件（Physical Register File）                              |
| PTW  | 页表遍历器（Page Table Walker）                                       |
| RAT  | 寄存器别名表（Register Alias Table）                                  |
| ROB  | 重排序缓冲区（Reorder Buffer）                                        |
| RAS  | 返回地址栈（Return Address Stack）                                    |
| SMT  | 同时多线程（Simultaneous Multithreading）                             |
| SoC  | 片上系统（System-on-Chip）                                            |
| TAGE | 标记化几何历史长度预测器（TAgged GEometric history length predictor） |
| TLB  | 翻译后备缓冲区（Translation Lookaside Buffer）                        |
| UCIe | 通用芯粒互连快速通道（Universal Chiplet Interconnect express）        |

## 译名约定：coherence 与 consistency {#译名约定coherence-与-consistency .unnumbered}

英文的cache coherence和memory consistency是两个不同的概念。前者管的是*同一个地址*在多个Cache副本之间最终取值是否相同，后者管的是*不同地址*的访存操作在各个核心看来的先后顺序。中文文献长期把两个词都译作"一致性"——cache coherence译"缓存一致性"，memory consistency译"内存一致性"。两个概念共用一个译名，读者只能靠"缓存"和"内存"这两个前缀去分辨，这个歧义引起过不少争论，也有改译作"连续性"的。

本书的取舍是：coherence译作"一致性"，consistency译作"连贯性"。这一区分沿用Sorin、Hill、Wood的《A Primer on Memory Consistency and Cache Coherence》中译本采用的约定。不取"连续性"有两个理由。其一，consistency约束的是内存操作在时间轴上的先后关系与不可插入，是时序性质；而"连续"在中文里首先指向空间上的相邻，用它译consistency会把读者的注意力引向错误的维度。其二，"连续性"一词在本书中已经用于表示地址或表项的物理相邻——连续物理帧、连续虚拟页、LMUL下物理寄存器的连续性约束、ROB从head连续读取若干表项，再用它译consistency会造成新的混淆。

需要提醒的是，"内存一致性"仍是中文资料里更常见的说法。读者查阅其它文献时，遇到的"内存一致性模型"与本书的"内存连贯性模型"是同一件事；Sequential Consistency在多数中文资料里译作"顺序一致性"，本书按上述约定写作"顺序连贯性"。

## 排版约定 {#排版约定 .unnumbered}

- 寄存器名使用等宽字体：`x5`、`sp`

- 信号名使用等宽字体：`MemWrite`、`RegDst`

- 指令助记符使用粗体等宽字体：<strong>`ADD`</strong>、<strong>`LW`</strong>

- 指令字段使用无衬线字体：`funct3`、`opcode`

- 首次出现的重要术语以中文（英文）格式标注，并收入索引
