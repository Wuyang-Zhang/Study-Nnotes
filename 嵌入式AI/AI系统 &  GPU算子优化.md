## **现代**深度**学习**系统**结构**

 **理解现代 AI 系统架构的关键框架** 。很多技术（FlashAttention、TensorRT、vLLM、DeepSpeed 等）如果不放在同一个体系里，很容易感觉“零散”。

实际上现代深度学习系统通常可以分成  **三层结构** ：

```text
1 模型层 (Model Layer)
2 算子层 (Operator Layer)
3 系统层 (System Layer)
```

这三层分别解决  **不同的问题** 。

---

一、整体结构图

一个完整 AI 系统大致是这样：

```text
应用
 │
 ▼
模型层
 │
 ▼
算子层
 │
 ▼
系统层
 │
 ▼
GPU / CPU / 硬件
```

或者更直观：

```text
LLM / CNN / Transformer
        ↓
Attention / Conv / MatMul
        ↓
TensorRT / CUDA / GPU
```

---

二、模型层（Model Layer）

模型层解决的问题：如何让模型更聪明。

也就是：、算法设计、网络结构：

例如：

| 模型层技术         | 说明       |
| ------------------ | ---------- |
| Transformer        | 注意力机制 |
| ResNet             | 残差结构   |
| Vision Transformer | 视觉建模   |
| Diffusion Model    | 生成模型   |
| Deformable DETR    | 检测模型   |

这些技术改变的是：模型数学结构。

例如：Attention、MLP、Residual。

---

三、算子层（Operator Layer）

算子层解决的问题：如何高效计算这些数学操作。

例如 Transformer 中的：QK^T、softmax、matmul。这些操作会变成：GPU kernel。

算子层技术包括：

| 技术            | 作用           |
| --------------- | -------------- |
| FlashAttention  | 优化 attention |
| Fused MLP       | 融合多个算子   |
| Fused LayerNorm | 减少IO         |
| Triton kernels  | 高性能算子     |
| cuDNN / cuBLAS  | 基础算子库     |

这些优化：不改变模型数学。只是：改变计算方式

---

四、系统层（System Layer）

系统层解决的问题：如何让 GPU 利用率更高。关注的是：调度、内存管理、并行、batch。

典型技术：

| 系统技术      | 作用        |
| ------------- | ----------- |
| TensorRT      | 推理优化    |
| vLLM          | LLM推理系统 |
| DeepSpeed     | 训练系统    |
| Megatron-LM   | 模型并行    |
| Triton Server | 推理服务    |

例如：、PagedAttention、continuous batching、kernel scheduling。这些优化：不改变算子。只是：优化运行方式。

五、用 FlashAttention 举例

FlashAttention 属于：算子层。因为：它优化的是 attention 计算。而不是：改变模型结构

六、用 TensorRT 举例

TensorRT 属于：系统层。因为：它优化的是推理执行。例如：kernel fusion、memory planning、tactic search

七、用 vLLM 举例

vLLM 也是：系统层。因为它优化：推理调度、KV cache管理、batch调度。例如：PagedAttention、continuous batching。

八、三层之间的关系

三层是  **逐层依赖的** ：

模型层决定需要哪些算子。例如：Transformer需要：Attention、MatMul

算子层：实现这些算子。例如：FlashAttention

系统层：调度算子执行。例如：TensorRT

---

九、一个完整例子

LLM 推理：

```text
模型层
   Transformer
```

↓

```text
算子层
   FlashAttention
   Fused MLP
```

↓

```text
系统层
   vLLM
   TensorRT
```

↓

```text
GPU执行
```

---

十、为什么理解这三层很重要

因为很多技术其实在  **不同层解决问题** 。

例如：

| 技术           | 层级   |
| -------------- | ------ |
| Transformer    | 模型层 |
| FlashAttention | 算子层 |
| TensorRT       | 系统层 |
| vLLM           | 系统层 |

如果不分层：

```text
会感觉这些技术很混乱
```

但分层后就清晰了。

---

现代 AI 系统其实是三层架构：

```text
模型层：设计模型
算子层：高效计算
系统层：高效运行
```

FlashAttention 属于：

```text
算子层优化
```

TensorRT、vLLM 属于：

```text
系统层优化
```

## **AI系统 / GPU算子优化**

FlashAttention 属于**IO-aware operator optimization（面向内存IO优化的算子设计）技术。**或者更广义地说：High-performance GPU kernel optimization

FlashAttention 的核心思想：减少 GPU global memory IO、提高算子执行效率。所以它属于：IO-aware algorithm、GPU kernel optimization。也就是：重新设计算子实现。而不是改变模型数学公式。

类似 FlashAttention 的典型技术。现在 AI 系统中有很多类似优化算子。

1 FlashAttention

优化：

```
Attention
```

核心思想：

```
block计算
shared memory
避免N×N matrix
```

速度提升：

```
5×~10×
```

---

2 FlashAttention-2 / FlashAttention-3

进一步优化：

```
GPU并行度
warp调度
load balancing
```

提升：

```
LLM训练和推理
```

---

3 PagedAttention（vLLM）

优化：

```
KV cache访问
```

核心思想：

```
分页显存管理
```

解决：

```
KV cache碎片
```

---

4 Fused Attention

将多个算子融合：

```
QK^T
softmax
×V
```

变成：

```
一个 kernel
```

减少：

```
kernel launch
memory IO
```

---

5 Fused MLP

Transformer 中：

```
Linear
GELU
Linear
```

通常会做：

```
kernel fusion
```

变成：

```
一个kernel
```

很多库：

```
Megatron-LM
DeepSpeed
```

都这么做。

---

6 LayerNorm / RMSNorm fused kernel

优化：

```
LayerNorm
```

将：

```
mean
variance
normalize
scale
```

合并成：

```
一个kernel
```

减少：

```
memory读写
```

---

7 Fused optimizer

训练中常见：

```
Adam
AdamW
```

会做：

```
fused Adam
```

减少：

```
kernel数量
```

---

8 TensorRT kernel fusion

TensorRT 会自动做：

```
Conv + BN + ReLU
```

融合成：

```
一个kernel
```

9 Triton language kernels

OpenAI / DeepMind 常用：

```
Triton language
```

写高性能 GPU kernel，例如：

```
FlashAttention
LayerNorm
softmax
```

这些技术的共同目标，几乎所有这些优化都有同一个目标：减少 GPU memory IO因为 GPU 的瓶颈通常是：

memory bandwidth，而不是：compute。所以优化方向通常是：减少global memory访问、减少kernel数量、提高并行度。

这些技术的主要手段。总结一下常见方法：

1 Kernel Fusion

把多个算子合并：A → B → C，变成：kernel(A,B,C)，减少：memory读写

2 Blocked computation

例如 FlashAttention：分块计算，利用：shared memory。

3 Memory layout optimization

改变数据布局：tensor layout，提高：cache命中。

4 Asynchronous execution

利用：CUDA stream，提高：并行度

5 Persistent kernel

让 kernel 持续运行：减少launch开销

整个领域通常叫：AI system optimization。更具体一点：High-performance deep learning operators。或者：GPU kernel optimization。在论文里常见名称：、IO-aware algorithm、kernel fusion、operator optimization。

因为现代 GPU：算力增长很快。但内存带宽增长慢所以越来越多算子变成：memory-bound，优化 IO 就非常重要。

FlashAttention 并不是孤立技术，它属于：高性能深度学习算子优化。

类似技术包括：

```
FlashAttention
PagedAttention
Fused MLP
Fused LayerNorm
Fused optimizer
TensorRT kernel fusion
Triton kernels
```

这些技术的核心目标都是：

```
减少GPU memory IO
减少kernel launch
提高GPU利用率
```

## **现代 **AI **推理**系统**的**完整**技术**栈

一、AI 推理完整技术栈（从上到下）

整个推理系统大致可以分为  **5 层** ：

```text
应用层
模型框架层
模型表示层
推理引擎层
硬件计算层
```

结构图：

```text
应用
 │
 ▼
PyTorch / TensorFlow
 │
 ▼
ONNX
 │
 ▼
TensorRT / ONNXRuntime
 │
 ▼
CUDA / cuDNN / cuBLAS
 │
 ▼
GPU
```

每一层解决  **不同的问题** 。

---

二、应用层（Application Layer）

这一层是：

```text
实际业务
```

例如：

```text
机器人视觉
自动驾驶
视频分析
LLM聊天
```

应用代码可能是：

```python
result = model(image)
```

但这只是最上层。

---

三、模型框架层（Framework Layer）

典型框架：

```text
PyTorch
TensorFlow
JAX
```

作用：

```text
训练模型
定义网络结构
自动求导
```

例如：

```python
x = self.conv(x)
x = self.relu(x)
```

框架负责：

```text
构建计算图
调度算子
```

但框架的推理效率通常不是最高。

---

四、模型表示层（Model IR Layer）

这一层的代表就是：

```text
ONNX
```

ONNX 是：

```text
模型中间表示
```

作用：

```text
不同框架之间交换模型
```

例如：

```text
PyTorch
 ↓
ONNX
 ↓
TensorRT
```

ONNX 本质是：

```text
计算图描述
```

例如：

```text
Conv
Relu
MatMul
Add
```

---

五、推理引擎层（Inference Engine）

这一层的代表：

```text
TensorRT
ONNXRuntime
OpenVINO
TVM
```

作用：优化推理执行

例如 TensorRT 会做：

```text
kernel fusion
precision optimization
memory planning
tactic search
```

把 ONNX graph 转换为：高性能执行图，并生成：TensorRT engine

六、算子库层（Operator Library）

推理引擎底层通常调用：

```text
CUDA
cuDNN
cuBLAS
CUTLASS
```

这些库提供：高性能 GPU 算子

例如：

| 库             | 功能          |
| -------------- | ------------- |
| cuBLAS         | 矩阵乘        |
| cuDNN          | 卷积          |
| CUTLASS        | 自定义kernel  |
| FlashAttention | attention算子 |

这些库本质是：GPU kernel 实现

七、硬件层（Hardware Layer）

最底层是：GPU / CPU / NPU。

例如：

```text
NVIDIA GPU
Jetson
TPU
Ascend
```

这些硬件提供：并行计算能力

例如：

```text
Tensor Core
SM
shared memory
```

八、完整推理流程

一个模型推理完整流程：

```text
PyTorch模型
      ↓
导出ONNX
      ↓
TensorRT build
      ↓
生成 engine
      ↓
runtime加载 engine
      ↓
调用 CUDA kernel
      ↓
GPU执行
```

九、一个真实例子

例如一个机器人视觉系统：

训练PyTorch，训练模型。

导出，torch.onnx.export。生成：model.onnx

优化，TensorRT，生成：model.engine

运行TensorRT runtime，执行：GPU推理

十、为什么要这么多层

原因是：

```text
分层设计
```

每一层负责不同任务：

| 层       | 职责       |
| -------- | ---------- |
| PyTorch  | 训练和建模 |
| ONNX     | 模型交换   |
| TensorRT | 推理优化   |
| CUDA     | GPU算子    |
| GPU      | 硬件计算   |

这样系统：更灵活、更可扩展

AI 推理技术栈其实就是：

```text
模型框架
 ↓
模型表示
 ↓
推理引擎
 ↓
GPU算子
 ↓
硬件执行
```

例如：

```text
PyTorch
 ↓
ONNX
 ↓
TensorRT
 ↓
CUDA
 ↓
GPU
```

十二、一个非常重要的理解

很多性能优化其实发生在  **不同层** ：

| 技术           | 层     |
| -------------- | ------ |
| Transformer    | 模型层 |
| FlashAttention | 算子层 |
| TensorRT       | 系统层 |
| vLLM           | 系统层 |

理解这个分层以后，你看 AI 系统技术就会非常清晰。

## **AI**系统**工程（**AI **Infra / **推理**部署 / **GPU**优**化）**完整**知识**地图**

**AI**系统**工程**师 / **推理**工程**师 / **GPU**工程**师

**从 ****底层 → **上层****讲，**因为**整个**领域**其实是  **自下而上**的**技术**体系**** **。**

一、AI系统技术栈总图

整体结构可以理解为  **6 层** ：

```text
硬件层
GPU编程层
算子层
推理引擎层
模型框架层
AI应用层
```

完整结构：

```text
AI应用
 │
 ▼
模型框架
 │
 ▼
推理引擎
 │
 ▼
算子优化
 │
 ▼
GPU编程
 │
 ▼
硬件架构
```

每一层解决  **完全不同的问题** 。

---

二、硬件层（Hardware）

这一层是：

```text
GPU / CPU / NPU
```

例如：

| 硬件       | 公司        |
| ---------- | ----------- |
| NVIDIA GPU | A100 / H100 |
| Jetson     | 嵌入式GPU   |
| TPU        | Google      |
| Ascend     | 华为        |

这一层的知识包括：

```text
GPU架构
SM
warp
Tensor Core
shared memory
global memory
memory hierarchy
```

这是：所有性能优化的基础

---

三、GPU编程层（CUDA）

这一层是：GPU编程

典型技术：

```text
CUDA
OpenCL
HIP
```

CUDA 中核心概念：

```text
thread
block
grid
warp
shared memory
global memory
```

典型代码：

```cpp
__global__ void kernel(...) {
}
```

这一层解决：如何在GPU上写并行程序

---

四、算子层（Operator Layer）

这一层解决的问题：如何高效实现深度学习算子

例如：

```text
Conv
MatMul
Attention
LayerNorm
Softmax
```

典型技术：

| 技术           | 作用           |
| -------------- | -------------- |
| cuDNN          | 卷积算子       |
| cuBLAS         | 矩阵乘         |
| CUTLASS        | GPU kernel模板 |
| FlashAttention | attention优化  |
| Fused kernel   | 算子融合       |

这里就是：深度学习算子优化

例如：

```text
FlashAttention
Fused MLP
Fused LayerNorm
```

---

五、推理引擎层（Inference Engine）

这一层负责：

```text
推理优化
```

典型系统：

| 系统        | 用途           |
| ----------- | -------------- |
| TensorRT    | NVIDIA推理引擎 |
| ONNXRuntime | 跨平台推理     |
| OpenVINO    | Intel推理      |
| TVM         | 自动优化编译   |

这些系统会做：

```text
算子融合
precision优化
memory规划
kernel选择
```

输出：优化后的推理程序，例如：TensorRT Engine

六、模型框架层（Framework）

这一层是：深度学习框架

例如：

```text
PyTorch
TensorFlow
JAX
```

它们负责：

```text
模型训练
自动求导
计算图
```

例如：

```python
x = self.conv(x)
x = self.relu(x)
```

七、AI系统层（System Layer）

这一层解决：如何高效运行大模型

典型技术：

| 系统          | 作用        |
| ------------- | ----------- |
| vLLM          | LLM推理系统 |
| DeepSpeed     | 训练优化    |
| Megatron-LM   | 模型并行    |
| Triton Server | 推理服务    |

例如：

```text
PagedAttention
continuous batching
model parallel
pipeline parallel
```

八、应用层（Application）

最上层就是：实际AI应用

例如：

```text
自动驾驶
机器人视觉
视频分析
LLM聊天
医学影像
```

这些应用最终都会：

```text
调用AI模型
```

九、完整技术链路

一个 AI 推理系统通常是这样：

```text
应用
 ↓
PyTorch
 ↓
ONNX
 ↓
TensorRT
 ↓
CUDA kernel
 ↓
GPU
```

每一层都做：不同优化

十、不同岗位关注的层级

不同工程师关注的层级不同：

| 岗位         | 关注层     |
| ------------ | ---------- |
| 算法工程师   | 模型层     |
| 部署工程师   | 推理引擎层 |
| AI系统工程师 | 系统层     |
| GPU工程师    | 算子层     |
| CUDA工程师   | GPU编程层  |

AI系统学习路线

如果从工程角度学习，大致路线是：

```text
1 深度学习基础
2 PyTorch
3 ONNX
4 TensorRT
5 CUDA
6 GPU架构
7 算子优化
8 AI系统（vLLM等）
```

这基本就是：

```text
AI系统工程师成长路径
```

AI系统技术其实是：

```text
模型设计
+
GPU算子优化
+
系统调度
```

三者结合。

### **核心**抽象

很多复杂技术（FlashAttention、TensorRT、vLLM、CUDA优化）其实都可以归结为这四个问题：

```text
1 算什么（What to compute）
2 怎么算（How to compute）
3 在哪算（Where to compute）
4 怎么调度（How to schedule）
```

一、算什么（What to compute）

这是  **模型层的问题** 。

核心是：

```text
模型结构
```

也就是：

```text
神经网络数学公式
```

例如：

CNN

```text
Conv
ReLU
Pooling
```

Transformer

```text
Attention
MLP
LayerNorm
```

LLM

```text
Self-attention
KV cache
```

这一层的目标是：

```text
让模型更智能
```

典型技术：

| 技术                 | 说明       |
| -------------------- | ---------- |
| Transformer          | 注意力机制 |
| ResNet               | 残差网络   |
| Diffusion            | 生成模型   |
| Deformable Attention | 检测模型   |

这些技术改变的是：

```text
数学表达
```

而不是计算方式。

---

二、怎么算（How to compute）

这是  **算子层的问题** 。

核心是：

```text
如何高效计算这些数学公式
```

例如 Attention：

数学公式：

[
softmax(QK^T)V
]

但可以有很多实现方式。

普通实现

```text
QK^T
softmax
matmul
```

FlashAttention

```text
block计算
shared memory
避免N×N矩阵
```

计算结果相同，但：

```text
速度更快
```

典型技术：

| 技术            | 作用          |
| --------------- | ------------- |
| FlashAttention  | 优化attention |
| Fused MLP       | 融合算子      |
| Fused LayerNorm | 减少IO        |
| CUTLASS         | 高性能kernel  |

这一层优化：

```text
算子实现
```

---

三、在哪算（Where to compute）

这是  **硬件层的问题** 。

核心是：

```text
计算放在哪个硬件上
```

例如：

| 硬件 | 特点       |
| ---- | ---------- |
| CPU  | 低延迟     |
| GPU  | 高吞吐     |
| TPU  | 矩阵计算   |
| NPU  | AI专用芯片 |

例如：

```text
小模型 → CPU
大模型 → GPU
```

GPU 还会涉及：

```text
Tensor Core
shared memory
SM
```

这一层关注：

```text
硬件架构
```

---

四、怎么调度（How to schedule）

这是  **系统层的问题** 。

核心是：

```text
如何让硬件利用率更高
```

例如 LLM 推理。

如果一个请求一个请求跑：

```text
GPU利用率很低
```

系统层会优化：

```text
batch
并发
内存管理
```

典型技术：

| 技术      | 作用        |
| --------- | ----------- |
| TensorRT  | 推理优化    |
| vLLM      | LLM推理系统 |
| DeepSpeed | 训练优化    |
| Triton    | 推理服务    |

例如：

```text
PagedAttention
continuous batching
```

这些技术：

```text
不改变模型
```

只改变：

```text
执行方式
```

---

五、用一个例子串起来

假设你在跑  **LLM 推理** 。

1 算什么

模型：

```text
Transformer
```

---

2 怎么算

算子优化：

```text
FlashAttention
Fused MLP
```

---

3 在哪算

硬件：

```text
GPU
```

---

4 怎么调度

系统：

```text
vLLM
continuous batching
```

最终形成完整系统：

```text
模型
 ↓
算子优化
 ↓
GPU
 ↓
系统调度
```

---

六、为什么这个框架很重要

因为几乎所有 AI 系统技术都能归类到这里：

| 技术           | 属于     |
| -------------- | -------- |
| Transformer    | 算什么   |
| FlashAttention | 怎么算   |
| GPU            | 在哪算   |
| TensorRT       | 怎么调度 |

这样你看任何论文或技术都能快速定位。

AI系统工程其实就是解决四个问题：

```text
算什么
怎么算
在哪算
怎么调度
```

分别对应：

```text
模型
算子
硬件
系统
```
