# RISC-V 指令集速查 {#app:riscv-ref}

本附录汇总 RV64I 基本整数指令集的编码与语义，以及本书正文涉及的常用扩展。完整规范以 RISC-V 基金会发布的文档为准[<a href="/bibliography#waterman2019">waterman2019</a>]；本附录只覆盖阅读本书所需的子集，不含特权架构、向量扩展的完整指令表。

## 指令格式

RV32I/RV64I 的所有指令长度均为 32 位，分为六种格式。下表中位编号 31 为 MSB，0 为 LSB。

<div class="center">

| <strong>格式</strong> | <strong>字段布局（由高位到低位）</strong>                                                                   | <strong>立即数的构成</strong>                                                                                                                       |
|:---------|:-----------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| R        | `funct7`\[31:25\] `rs2`\[24:20\] `rs1`\[19:15\] `funct3`\[14:12\] `rd`\[11:7\] `opcode`\[6:0\] | 无立即数                                                                                                                               |
| I        | `imm`\[31:20\] `rs1`\[19:15\] `funct3`\[14:12\] `rd`\[11:7\] `opcode`\[6:0\]                   | 12 位，符号扩展                                                                                                                        |
| S        | `imm`\[31:25\] `rs2`\[24:20\] `rs1`\[19:15\] `funct3`\[14:12\] `imm`\[11:7\] `opcode`\[6:0\]   | 12 位由 inst\[31:25\] 与 inst\[11:7\] 拼成，符号扩展                                                                                   |
| B        | 同 S，但立即数位序不同                                                                         | 13 位，最低位恒为 0：inst\[31\]$\to$imm\[12\]，inst\[7\]$\to$imm\[11\]，inst\[30:25\]$\to$imm\[10:5\]，inst\[11:8\]$\to$imm\[4:1\]     |
| U        | `imm`\[31:12\] `rd`\[11:7\] `opcode`\[6:0\]                                                    | 20 位置于结果的 \[31:12\]，低 12 位补 0                                                                                                |
| J        | 同 U，但立即数位序不同                                                                         | 21 位，最低位恒为 0：inst\[31\]$\to$imm\[20\]，inst\[19:12\]$\to$imm\[19:12\]，inst\[20\]$\to$imm\[11\]，inst\[30:21\]$\to$imm\[10:1\] |

</div>

B 型与 J 型把立即数的位打散，目的是让各字段在不同格式之间尽量落在相同的线位上，从而减少解码器里立即数选择的多路复用宽度。这一设计权衡在[第 18.0 章](/part4/ch18)中讨论。

## 主操作码

<div class="center">

| <strong>opcode\[6:0\]</strong> | <strong>名称</strong>  | <strong>格式</strong> | <strong>指令</strong>                                                                                            |
|:------------------|:----------|:---------|:----------------------------------------------------------------------------------------------------|
| `0110111`         | LUI       | U        | <strong>`LUI`</strong>                                                                                           |
| `0010111`         | AUIPC     | U        | <strong>`AUIPC`</strong>                                                                                         |
| `1101111`         | JAL       | J        | <strong>`JAL`</strong>                                                                                           |
| `1100111`         | JALR      | I        | <strong>`JALR`</strong>                                                                                          |
| `1100011`         | BRANCH    | B        | <strong>`BEQ`</strong> <strong>`BNE`</strong> <strong>`BLT`</strong> <strong>`BGE`</strong> <strong>`BLTU`</strong> <strong>`BGEU`</strong>                                       |
| `0000011`         | LOAD      | I        | <strong>`LB`</strong> <strong>`LH`</strong> <strong>`LW`</strong> <strong>`LD`</strong> <strong>`LBU`</strong> <strong>`LHU`</strong> <strong>`LWU`</strong>                                   |
| `0100011`         | STORE     | S        | <strong>`SB`</strong> <strong>`SH`</strong> <strong>`SW`</strong> <strong>`SD`</strong>                                                                 |
| `0010011`         | OP-IMM    | I        | <strong>`ADDI`</strong> <strong>`SLTI`</strong> <strong>`SLTIU`</strong> <strong>`XORI`</strong> <strong>`ORI`</strong> <strong>`ANDI`</strong> <strong>`SLLI`</strong> <strong>`SRLI`</strong> <strong>`SRAI`</strong>  |
| `0110011`         | OP        | R        | <strong>`ADD`</strong> <strong>`SUB`</strong> <strong>`SLL`</strong> <strong>`SLT`</strong> <strong>`SLTU`</strong> <strong>`XOR`</strong> <strong>`SRL`</strong> <strong>`SRA`</strong> <strong>`OR`</strong> <strong>`AND`</strong> |
| `0011011`         | OP-IMM-32 | I        | <strong>`ADDIW`</strong> <strong>`SLLIW`</strong> <strong>`SRLIW`</strong> <strong>`SRAIW`</strong>（仅 RV64）                                          |
| `0111011`         | OP-32     | R        | <strong>`ADDW`</strong> <strong>`SUBW`</strong> <strong>`SLLW`</strong> <strong>`SRLW`</strong> <strong>`SRAW`</strong>（仅 RV64）                                   |
| `0001111`         | MISC-MEM  | I        | <strong>`FENCE`</strong> <strong>`FENCE.I`</strong>                                                                           |
| `1110011`         | SYSTEM    | I        | <strong>`ECALL`</strong> <strong>`EBREAK`</strong> <strong>`CSRRW`</strong> 等                                                             |

</div>

## RV32I 基本指令

| <strong>指令</strong>     | <strong>格式</strong> | <strong>funct3/funct7</strong> | <strong>语义</strong>                                                                  |
|:-------------|:---------|:------------------|:--------------------------------------------------------------------------|
| <strong>指令</strong>     | <strong>格式</strong> | <strong>funct3/funct7</strong> | <strong>语义</strong>                                                                  |
| <strong>`LUI`</strong>    | U        | —                 | `rd` $\leftarrow$ imm\[31:12\] $\ll$ 12                                   |
| <strong>`AUIPC`</strong>  | U        | —                 | `rd` $\leftarrow$ pc + (imm\[31:12\] $\ll$ 12)                            |
| <strong>`JAL`</strong>    | J        | —                 | `rd` $\leftarrow$ pc + 4；pc $\leftarrow$ pc + imm                        |
| <strong>`JALR`</strong>   | I        | 000               | `rd` $\leftarrow$ pc + 4；pc $\leftarrow$ (`rs1` + imm) & $\sim$1 |
| <strong>`BEQ`</strong>    | B        | 000               | if `rs1` $=$ `rs2` then pc $\leftarrow$ pc + imm                          |
| <strong>`BNE`</strong>    | B        | 001               | if `rs1` $\neq$ `rs2`                                                     |
| <strong>`BLT`</strong>    | B        | 100               | 有符号 $<$                                                                |
| <strong>`BGE`</strong>    | B        | 101               | 有符号 $\geq$                                                             |
| <strong>`BLTU`</strong>   | B        | 110               | 无符号 $<$                                                                |
| <strong>`BGEU`</strong>   | B        | 111               | 无符号 $\geq$                                                             |
| <strong>`LB`</strong>     | I        | 000               | `rd` $\leftarrow$ sext(M\[`rs1`+imm\]\[7:0\])                             |
| <strong>`LH`</strong>     | I        | 001               | `rd` $\leftarrow$ sext(M\[$\cdot$\]\[15:0\])                              |
| <strong>`LW`</strong>     | I        | 010               | `rd` $\leftarrow$ sext(M\[$\cdot$\]\[31:0\])（RV32 下为全字）             |
| <strong>`LBU`</strong>    | I        | 100               | 零扩展字节                                                                |
| <strong>`LHU`</strong>    | I        | 101               | 零扩展半字                                                                |
| <strong>`SB`</strong>     | S        | 000               | M\[`rs1`+imm\]\[7:0\] $\leftarrow$ `rs2`\[7:0\]                           |
| <strong>`SH`</strong>     | S        | 001               | 半字存储                                                                  |
| <strong>`SW`</strong>     | S        | 010               | 字存储                                                                    |
| <strong>`ADDI`</strong>   | I        | 000               | `rd` $\leftarrow$ `rs1` + sext(imm)                                       |
| <strong>`SLTI`</strong>   | I        | 010               | 有符号比较，结果 0/1                                                      |
| <strong>`SLTIU`</strong>  | I        | 011               | 无符号比较；<strong>`SLTIU rd,rs1,1`</strong> 等价于 `rd = (rs1 == 0)`                 |
| <strong>`XORI`</strong>   | I        | 100               | 按位异或；<strong>`XORI rd,rs1,-1`</strong> 等价于按位取反                             |
| <strong>`ORI`</strong>    | I        | 110               | 按位或                                                                    |
| <strong>`ANDI`</strong>   | I        | 111               | 按位与                                                                    |
| <strong>`SLLI`</strong>   | I        | 001 / `0000000`   | 逻辑左移，移位量取 imm 低位（RV32 取 5 位，RV64 取 6 位）                 |
| <strong>`SRLI`</strong>   | I        | 101 / `0000000`   | 逻辑右移                                                                  |
| <strong>`SRAI`</strong>   | I        | 101 / `0100000`   | 算术右移                                                                  |
| <strong>`ADD`</strong>    | R        | 000 / `0000000`   | `rd` $\leftarrow$ `rs1` + `rs2`                                           |
| <strong>`SUB`</strong>    | R        | 000 / `0100000`   | `rd` $\leftarrow$ `rs1` $-$ `rs2`                                         |
| <strong>`SLL`</strong>    | R        | 001 / `0000000`   | 逻辑左移                                                                  |
| <strong>`SLT`</strong>    | R        | 010 / `0000000`   | 有符号小于置 1                                                            |
| <strong>`SLTU`</strong>   | R        | 011 / `0000000`   | 无符号小于置 1                                                            |
| <strong>`XOR`</strong>    | R        | 100 / `0000000`   | 按位异或                                                                  |
| <strong>`SRL`</strong>    | R        | 101 / `0000000`   | 逻辑右移                                                                  |
| <strong>`SRA`</strong>    | R        | 101 / `0100000`   | 算术右移                                                                  |
| <strong>`OR`</strong>     | R        | 110 / `0000000`   | 按位或                                                                    |
| <strong>`AND`</strong>    | R        | 111 / `0000000`   | 按位与                                                                    |
| <strong>`FENCE`</strong>  | I        | 000               | 按 `pred`/`succ` 位域约束内存访问顺序，见[第 37.0 章](/part5/ch37)        |
| <strong>`ECALL`</strong>  | I        | 000               | 环境调用，imm $=$ 0                                                       |
| <strong>`EBREAK`</strong> | I        | 000               | 断点，imm $=$ 1                                                           |

`x0` 恒为 0，写入被丢弃。许多常用操作由此以伪指令形式实现：`NOP` 即 <strong>`ADDI x0,x0,0`</strong>，`MV rd,rs` 即 <strong>`ADDI rd,rs,0`</strong>，`RET` 即 <strong>`JALR x0,ra,0`</strong>。

## RV64I 新增指令

RV64I 把寄存器宽度扩展到 64 位，并补入一组只作用于低 32 位、结果符号扩展到 64 位的 `*W` 指令。

<div class="center">

| <strong>指令</strong>    | <strong>格式</strong> | <strong>funct3/funct7</strong> | <strong>语义</strong>                            |
|:------------|:---------|:------------------|:------------------------------------|
| <strong>`LWU`</strong>   | I        | 110               | 零扩展装载 32 位字                  |
| <strong>`LD`</strong>    | I        | 011               | 装载 64 位双字                      |
| <strong>`SD`</strong>    | S        | 011               | 存储 64 位双字                      |
| <strong>`ADDIW`</strong> | I        | 000               | 32 位加立即数，结果符号扩展到 64 位 |
| <strong>`SLLIW`</strong> | I        | 001 / `0000000`   | 32 位逻辑左移，移位量 5 位          |
| <strong>`SRLIW`</strong> | I        | 101 / `0000000`   | 32 位逻辑右移                       |
| <strong>`SRAIW`</strong> | I        | 101 / `0100000`   | 32 位算术右移                       |
| <strong>`ADDW`</strong>  | R        | 000 / `0000000`   | 32 位加，符号扩展                   |
| <strong>`SUBW`</strong>  | R        | 000 / `0100000`   | 32 位减，符号扩展                   |
| <strong>`SLLW`</strong>  | R        | 001 / `0000000`   | 32 位逻辑左移                       |
| <strong>`SRLW`</strong>  | R        | 101 / `0000000`   | 32 位逻辑右移                       |
| <strong>`SRAW`</strong>  | R        | 101 / `0100000`   | 32 位算术右移                       |

</div>

## 本书涉及的扩展

<div class="center">

| <strong>扩展</strong>  | <strong>名称</strong>   | <strong>内容与相关章节</strong>                                                                                                                                              |
|:----------|:-----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| M         | 整数乘除   | <strong>`MUL`</strong> <strong>`MULH`</strong> <strong>`MULHSU`</strong> <strong>`MULHU`</strong> <strong>`DIV`</strong> <strong>`DIVU`</strong> <strong>`REM`</strong> <strong>`REMU`</strong> 及 RV64 的 `*W` 变体。乘法器与除法器的微架构见[第 30.0 章](/part5/ch30) |
| A         | 原子操作   | <strong>`LR`</strong>/<strong>`SC`</strong> 与 `AMO*` 系列，带 `aq`/`rl` 位。硬件实现见[第 37.0 章](/part5/ch37)                                                                          |
| F / D / Q | 浮点       | 单精度/双精度/四倍精度。浮点单元见[第 31.0 章](/part5/ch31)                                                                                                     |
| C         | 压缩指令   | 16 位编码，覆盖常用指令的高频形式。对取指带宽与解码的影响见[第 19.0 章](/part4/ch19)                                                                            |
| V         | 向量       | 给定实现的VLEN固定。`vl`指定当前向量长度（元素数），`vtype`中的LMUL控制寄存器分组。见[第 26.0 章](/part5/ch26)                                                  |
| B         | 位操作     | Zba、Zbb、Zbs。见[第 19.0 章](/part4/ch19)                                                                                                                      |
| Zbc       | 无进位乘法 | 独立扩展，不能从支持B推断支持Zbc                                                                                                                                |
| Zicsr     | CSR 访问   | <strong>`CSRRW`</strong> <strong>`CSRRS`</strong> <strong>`CSRRC`</strong> 及其立即数形式                                                                                                              |
| Zifencei  | 取指屏障   | <strong>`FENCE.I`</strong>，用于自修改代码                                                                                                                                   |
| Zicond    | 条件操作   | <strong>`CZERO.EQZ`</strong> <strong>`CZERO.NEZ`</strong>，用于消除短分支                                                                                                                 |

</div>

本附录给出的编码取自 RISC-V 非特权规范。规范本身仍在演进，各扩展的批准状态和版本号请以 RISC-V 基金会发布的最新文档为准，不要以本表为实现依据。
