
# AI推理系统与GPU/Ascend硬件架构深度解析手册

版本：v5 工程师版  
语言：中文  
适用对象：
- AI部署工程师
- 嵌入式AI工程师（Jetson / 机器人 / 边缘AI）
- 算法工程师
- AI系统工程师

本手册目标：
系统理解 **AI模型 → 计算图 → 算子 → 推理引擎 → 硬件执行** 的完整技术链。

------------------------------------------------------------

# 第一章 AI系统整体架构

AI系统可以抽象为以下结构：

AI应用
↓
AI模型
↓
计算图（Graph / IR）
↓
算子（Operator）
↓
推理引擎（Runtime）
↓
硬件执行（GPU / Ascend / TPU）

### AI软件栈

| 层级 | 内容 |
|---|---|
应用层 | 自动驾驶、机器人、农业机器人 |
算法层 | CNN / Transformer / Diffusion |
框架层 | PyTorch / TensorFlow |
计算图层 | ONNX / IR |
推理层 | TensorRT / CANN |
硬件层 | GPU / Ascend |

------------------------------------------------------------

# 第二章 AI模型与计算图

AI模型在部署时会转换为 **计算图（Computation Graph）**。

### 计算图结构

Graph
 ├── Node（算子）
 ├── Edge（数据流）
 └── Tensor（张量）

### 示例

Conv → ReLU → Conv → Softmax

每一个节点都是一个算子。

------------------------------------------------------------

# 第三章 算子（Operator）体系

算子是计算图中的基本计算单元。

常见算子：

| 算子 | 作用 |
|---|---|
Conv | 卷积 |
MatMul | 矩阵乘 |
ReLU | 激活 |
Softmax | 概率归一 |
LayerNorm | 归一化 |
Attention | 注意力机制 |

模型本质：

**算子组成的有向图**

------------------------------------------------------------

# 第四章 为什么AI计算几乎都是MatMul

神经网络核心公式：

Y = W × X + b

这意味着：

绝大多数计算都是 **矩阵乘法**。

### CNN

Conv → im2col → MatMul

### Transformer

Attention → MatMul

现代大模型 FLOPs：

| 操作 | 占比 |
|---|---|
MatMul | >90% |
Activation | <5% |
Norm | <3% |

------------------------------------------------------------

# 第五章 GPU架构

GPU结构：

GPU
 ├── GPC
 │   ├── SM
 │   │   ├── CUDA Core
 │   │   ├── Tensor Core
 │   │   ├── Register
 │   │   └── Shared Memory

### CUDA Core

基础运算单元：

- 加法
- 乘法
- 比较

### Tensor Core

AI专用矩阵乘单元：

A × B + C

------------------------------------------------------------

# 第六章 CUDA执行模型

CUDA执行模型：

thread → warp → block → grid

| 单元 | 说明 |
|---|---|
thread | 最小执行单位 |
warp | 32个线程 |
block | 线程块 |
grid | block集合 |

Warp是GPU调度基本单位。

------------------------------------------------------------

# 第七章 GPU显存体系

GPU memory hierarchy：

HBM / GDDR
↓
L2 Cache
↓
Shared Memory
↓
Register

优化推理性能的关键：

减少 **显存访问**。

------------------------------------------------------------

# 第八章 TensorRT推理引擎

TensorRT是NVIDIA推理优化引擎。

核心优化：

- operator fusion
- kernel selection
- precision optimization
- memory optimization

### TensorRT流程

PyTorch
↓
ONNX
↓
TensorRT builder
↓
Engine
↓
GPU runtime

------------------------------------------------------------

# 第九章 TensorRT Engine

Engine内部包含：

- 计算图
- kernel选择
- Tensor Core策略
- memory layout

Engine本质：

**GPU执行计划**

------------------------------------------------------------

# 第十章 TensorRT Plugin

当TensorRT不支持某些算子时：

需要开发 plugin。

plugin作用：

实现自定义算子。

------------------------------------------------------------

# 第十一章 Ascend架构

Ascend AI Core：

AI Core
 ├── Cube Unit
 ├── Vector Unit
 └── Scalar Unit

### Cube Unit

矩阵乘运算

### Vector Unit

向量计算

------------------------------------------------------------

# 第十二章 Ascend软件栈

Ascend软件栈：

MindSpore
↓
CANN
↓
ATC
↓
OM模型

------------------------------------------------------------

# 第十三章 Ascend算子问题

ATC编译需要：

ONNX算子 → Ascend算子

如果映射失败：

部署失败。

常见不支持算子：

- grid_sample
- roi_align
- deform_conv

------------------------------------------------------------

# 第十四章 Ascend自定义算子

开发方式：

1 TBE算子
2 Ascend C算子
3 CPU算子

开发流程：

算子定义
↓
kernel实现
↓
编译
↓
注册
↓
部署

------------------------------------------------------------

# 第十五章 GPU vs Ascend

| 特性 | GPU | Ascend |
|---|---|---|
计算模式 | 程序驱动 | 编译驱动 |
灵活性 | 高 | 较低 |
开发难度 | 低 | 高 |
效率 | 高 | 很高 |

------------------------------------------------------------

# 第十六章 Jetson与Atlas

Jetson = NVIDIA GPU开发板

Atlas = Ascend开发板

| 平台 | 芯片 |
|---|---|
Jetson | NVIDIA GPU |
Atlas | Ascend |

------------------------------------------------------------

# 第十七章 嵌入式AI部署

常见平台：

- Jetson Nano
- Jetson Xavier
- Jetson Orin
- Atlas 200

嵌入式部署挑战：

- 内存限制
- 功耗限制
- 推理延迟

------------------------------------------------------------

# 第十八章 AI推理优化

推理优化目标：

减少计算
减少显存访问
提高并行度

常见技术：

- TensorRT
- kernel fusion
- quantization
- FlashAttention

------------------------------------------------------------

# 第十九章 GPU性能瓶颈

GPU瓶颈通常来自：

1 compute bound
2 memory bound

memory bound更常见。

------------------------------------------------------------

# 第二十章 AI部署工程师学习路线

推荐路线：

阶段1 深度学习框架
PyTorch

阶段2 模型格式
ONNX

阶段3 推理引擎
TensorRT

阶段4 GPU计算
CUDA

阶段5 硬件架构
GPU / Ascend

阶段6 系统优化
推理优化 / kernel开发

------------------------------------------------------------

# 结语

AI系统核心链路：

模型
↓
算子
↓
矩阵计算
↓
硬件执行

理解这一点，就理解了 **AI推理系统的本质**。
