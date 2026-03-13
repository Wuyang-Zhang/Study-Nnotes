
# AI推理系统底层原理图解手册（Deep Version）

版本：v6  
语言：中文  
定位：AI部署 / GPU计算 / Jetson / Ascend / 推理优化

本手册重点解释 **AI推理系统底层原理**，包括：
- CUDA执行机制
- GPU硬件流水线
- TensorRT优化原理
- GPU显存访问模式
- Ascend算子机制

------------------------------------------------------------

# 第一章 AI推理系统完整链路

AI推理系统可以抽象为：

模型
↓
计算图
↓
算子
↓
Kernel
↓
GPU线程执行

具体层级：

| 层级 | 内容 |
|---|---|
AI模型 | CNN / Transformer |
计算图 | ONNX Graph |
算子 | Conv / MatMul |
Kernel | CUDA kernel |
线程 | GPU线程执行 |

------------------------------------------------------------

# 第二章 CUDA执行模型（深入）

CUDA执行结构：

Grid
 ├─ Block
 │   ├─ Warp
 │   │   ├─ Thread

### Thread

最小执行单元。

### Warp

32个线程组成一个warp。

GPU调度单位：

**warp**

------------------------------------------------------------

# 第三章 Warp Scheduler

GPU每个SM内部有 **warp scheduler**。

作用：

从多个warp中选择一个执行。

执行方式：

Warp1 → 指令1  
Warp2 → 指令1  
Warp3 → 指令1

通过warp切换隐藏延迟。

------------------------------------------------------------

# 第四章 GPU流水线

SM内部执行流水线：

Instruction Fetch
↓
Decode
↓
Execute
↓
Writeback

Tensor Core执行矩阵乘。

------------------------------------------------------------

# 第五章 GPU显存访问

GPU memory hierarchy：

HBM / GDDR
↓
L2 Cache
↓
Shared Memory
↓
Register

访问延迟：

| 类型 | 延迟 |
|---|---|
Register | 最快 |
Shared Memory | 快 |
L2 | 中 |
HBM | 最慢 |

------------------------------------------------------------

# 第六章 Memory Coalescing

GPU优化关键：

**Memory Coalescing**

如果warp中32个线程访问连续地址：

可以合并为一次访问。

否则会产生：

memory divergence。

------------------------------------------------------------

# 第七章 TensorRT优化原理

TensorRT主要优化：

### Operator Fusion

例如：

Conv + ReLU

合并为一个kernel。

减少显存访问。

### Kernel Selection

TensorRT会测试多种kernel：

选择最快版本。

------------------------------------------------------------

# 第八章 TensorRT Tactic

TensorRT为每个layer生成多种实现：

tactic1  
tactic2  
tactic3

通过benchmark选择最快实现。

------------------------------------------------------------

# 第九章 TensorRT Engine结构

Engine包含：

- layer
- kernel
- tensor
- memory plan

Engine是：

GPU执行计划。

------------------------------------------------------------

# 第十章 FlashAttention原理

传统attention：

QK^T → Softmax → V

问题：

需要大量显存。

FlashAttention：

将计算拆分为多个block。

每个block在shared memory完成。

减少HBM访问。

------------------------------------------------------------

# 第十一章 GPU瓶颈分析

GPU瓶颈分为两类：

### compute bound

计算能力不足。

### memory bound

显存带宽不足。

AI推理多数属于：

**memory bound**

------------------------------------------------------------

# 第十二章 Ascend算子机制

Ascend执行模式：

计算图 → 编译 → AI Core执行

算子必须提前编译。

------------------------------------------------------------

# 第十三章 Ascend AI Core

AI Core结构：

AI Core
 ├─ Cube Unit
 ├─ Vector Unit
 └─ Scalar Unit

### Cube Unit

矩阵乘计算。

------------------------------------------------------------

# 第十四章 Ascend自定义算子

当算子不存在时：

需要开发自定义算子。

开发方式：

- TBE
- Ascend C

------------------------------------------------------------

# 第十五章 Jetson部署关键问题

Jetson常见限制：

- 显存小
- 带宽低
- 功耗限制

优化方式：

- FP16
- TensorRT
- 模型裁剪

------------------------------------------------------------

# 第十六章 AI部署工程师核心能力

AI部署工程师需要掌握：

1 深度学习框架
2 ONNX
3 TensorRT
4 CUDA
5 GPU架构
6 推理优化

------------------------------------------------------------

# 总结

AI推理系统核心逻辑：

模型
↓
算子
↓
CUDA kernel
↓
GPU线程执行

理解 **GPU执行机制** 才能真正理解 AI部署。
