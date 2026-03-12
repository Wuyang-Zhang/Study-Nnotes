## **有些模型需要自己写算子（custom operator / plugin）？**

本质原因只有一句话：**部署框架只支持有限的算子集合，如果模型里出现不支持的计算，就必须自己实现。

---

1 深度学习框架 vs 推理框架的设计目标不同

训练框架（PyTorch / TensorFlow）

目标是：

```
表达能力最大
```

所以允许：

* Python 控制流
* 任意 Tensor 操作
* 自定义函数
* 动态 shape
* 动态图

例如：

```python
if x.mean() > 0:
    x = x * 2
else:
    x = x / 2
```

训练框架完全可以运行。

---

推理框架（TensorRT / OpenVINO / TFLite）

目标是：

```
性能最大
```

因此必须：

```
算子固定
计算图静态
kernel提前优化
```

例如 TensorRT 只支持一部分 operator：

```
Conv
GEMM
Pooling
Elementwise
Activation
Concat
Reshape
```

如果模型出现：

```
grid_sample
deformable_conv
roi_align
```

可能就不支持。

---

2 新模型为什么容易出现“不支持算子”

现代模型经常提出  **新的结构设计** 。

例如：

| 模型             | 新操作               |
| ---------------- | -------------------- |
| Deformable DETR  | deformable attention |
| Swin Transformer | window attention     |
| YOLOv8           | dynamic detect head  |
| Segment Anything | prompt encoder       |
| Diffusion        | timestep embedding   |

这些操作：

```
在 TensorRT 内部没有 kernel
```

所以必须：

```
写自定义算子
```

---

3 自定义算子本质是什么

自定义算子其实就是：

> **自己写 GPU kernel 实现某个计算。**

例如一个算子：

```
deformable attention
```

可能要实现：

```
采样
权重计算
加权求和
```

你需要写：

```
CUDA kernel
```

或者：

```
TensorRT plugin
```

---

4 TensorRT plugin 的结构

一个 plugin 通常包含：

① shape 推导

```cpp
getOutputDimensions()
```

告诉 TensorRT：

```
输入 shape → 输出 shape
```

---

② kernel 执行

```cpp
enqueue()
```

在这里启动 CUDA kernel：

```cpp
my_kernel<<<grid, block>>>(...)
```

---

③ serialization

```cpp
serialize()
deserialize()
```

用于 engine 保存。

---

5 为什么不能直接用 PyTorch 实现

例如 PyTorch 中：

```python
x = torch.grid_sample(input, grid)
```

这是：

```
C++ + CUDA kernel
```

但 TensorRT 不知道：

```
grid_sample
```

因此需要：

```
重新实现
```

---

6 一个非常典型的例子

Deformable Attention

在 PyTorch 中：

```python
output = deform_attn(query, key, value, offset)
```

内部实现：

```
bilinear interpolation
attention weight
sum
```

TensorRT 默认没有这个 operator。

所以：

```
Deformable DETR TensorRT 部署
必须写 plugin
```

---

7 有些算子可以“分解”

有时候不需要写算子。

例如：

```
SiLU(x) = x * sigmoid(x)
```

可以变成：

```
sigmoid
mul
```

TensorRT 支持。

所以可以  **算子拆解** 。

---

8 为什么有些算子很难拆

例如：

```
ROIAlign
grid_sample
deform_conv
attention
```

这些算子涉及：

```
动态索引
插值
复杂 memory pattern
```

拆成基础算子效率会非常差。

所以：

```
必须写 kernel
```

---

9 Jetson 部署为什么经常需要写算子

因为 Jetson 上通常用：

```
TensorRT
```

而 TensorRT 的 operator 数量  **远小于 PyTorch** 。

所以很多论文模型：

```
需要 plugin
```

---

10 一个现实经验

很多工程团队会：

方案1

修改模型结构：

```
换掉不支持算子
```

例如：

```
grid_sample → interpolate
```

---

方案2

写 plugin

---

方案3

用 ONNXRuntime / TorchScript

但性能通常比 TensorRT 差。

---

11 一个你现在研究 TensorRT 特别关键的事实

很多模型部署难点  **不在网络结构** ，而在：

```
算子支持
```

例如：

```
DETR
Deformable DETR
SAM
Diffusion
```

部署难点都在：

```
custom operator
```

---

12 一句话总结

新模型需要写算子的原因：

```
模型提出了新的计算方式
而推理框架没有实现对应 kernel
```

所以必须：

```
自己实现 GPU kernel / plugin
```

---

## **写 **TensorRT **plugin（**自**定义**算**子），**还是**修改**模型**结构？**

经验上，大多数团队会  **优先修改模型结构** ，只有在不得不的情况下才写 plugin。原因主要有下面几个方面。

---

1 写 TensorRT Plugin 的工程成本非常高

写 plugin 其实相当于自己实现一个  **GPU算子库** 。

通常需要做这些事情：

① CUDA kernel 实现

你需要写 CUDA：

```cpp
__global__ void my_kernel(...)
{
    ...
}
```

要处理：

* thread block
* shared memory
* memory coalescing
* warp divergence

如果实现不好：

```text
速度可能比 PyTorch 还慢
```

---

② TensorRT Plugin 接口

一个 plugin 至少要实现：

```cpp
class MyPlugin : public nvinfer1::IPluginV2DynamicExt
```

里面包括：

| 函数                      | 作用           |
| ------------------------- | -------------- |
| getOutputDimensions       | 推导输出shape  |
| supportsFormatCombination | 支持的数据格式 |
| configurePlugin           | 配置           |
| enqueue                   | 执行kernel     |
| serialize                 | 序列化         |
| clone                     | 复制           |

通常代码  **几百到上千行** 。

---

③ 多精度支持

TensorRT 推理可能使用：

```text
FP32
FP16
INT8
```

你的 plugin 需要支持：

```text
多精度
```

否则 engine 构建会失败。

---

④ 不同 GPU 架构

Jetson GPU：

```
SM72
SM87
```

桌面 GPU：

```
SM75
SM80
SM89
```

kernel 有时需要针对不同架构优化。

---

2 plugin 维护成本很高

TensorRT 每个版本 API 都可能变化：

| 版本 | 变化           |
| ---- | -------------- |
| TRT7 | plugin API v1  |
| TRT8 | dynamic shape  |
| TRT9 | plugin接口变化 |

升级 TensorRT 时：

```
plugin 可能需要重新编译甚至重写
```

---

3 Debug 非常困难

如果 plugin 出错：

你可能会看到：

```
Engine execution failed
```

或者：

```
illegal memory access
```

但：

```
没有 stack trace
```

Debug CUDA kernel 非常痛苦。

---

4 部署团队通常不是 CUDA 专家

大部分团队成员是：

```
算法工程师
```

而不是：

```
GPU kernel 工程师
```

写高性能 CUDA kernel 是  **另一个专业领域** 。

---

5 修改模型结构通常更简单

例如：

原模型

```text
grid_sample
```

TensorRT 不支持。

可以改成：

```text
bilinear interpolate
```

---

原模型

```text
SiLU
```

可以拆成：

```
sigmoid
mul
```

---

原模型

```text
LayerNorm
```

可以替换为：

```
GroupNorm
```

---

原模型

```text
deformable attention
```

可以改为：

```
普通 attention
```

很多论文结构其实可以  **等价替换** 。

---

6 工业界常见策略

部署 pipeline 通常是：

```
模型设计
      ↓
检查 TensorRT 支持算子
      ↓
如果不支持
      ↓
修改模型
      ↓
再部署
```

只有当：

```
结构必须保留
```

才会：

```
写 plugin
```

---

7 一个真实例子

**YOLO 系列**

早期 YOLOv5 有：

```
Focus layer
```

TensorRT 不支持。

后来直接改为：

```
slice + concat
```

这样就不用写 plugin。

---

8 什么时候必须写 plugin

通常只有以下情况：

① 算子是模型核心

例如：

```
Deformable Attention
```

这是 Deformable DETR 的核心。

不能改。

---

② 算子拆解后效率极低

例如：

```
ROIAlign
```

如果拆解成基本算子：

```
性能非常差
```

---

③ 行业标准算子

例如：

```
NMS
```

TensorRT 就提供 plugin。

---

9 一个部署经验总结

工程里通常遵循：

```
优先级1：替换算子
优先级2：算子拆解
优先级3：写plugin
```

---

10 一句话总结

很多团队不写 plugin 的原因：

```
开发成本高
维护成本高
调试困难
```

所以通常：

```
修改模型结构更经济
```

---

如果你继续深入  **TensorRT / Jetson 部署** ，还有一个非常关键但很多人不知道的问题：

> **为什么很多 ONNX 模型能导出，但 TensorRT 构建 engine 时会失败？**

这个问题其实涉及：

```
ONNX operator set
TensorRT parser
dynamic shape
plugin fallback
```

理解这个以后，你会对 **模型部署流程（PyTorch → ONNX → TensorRT）**完全清楚。

## **算子（operator）在训练和推理中都会存在，但大多数情况下你在训练阶段不需要自己写算子。**

是否需要写算子，取决于 **框架是否已经实现了这个计算。**

1 什么是“算子”（Operator）

在深度学习里，算子就是：

```text
一个张量计算操作
```

例如：

| 算子      | 功能   |
| --------- | ------ |
| Conv      | 卷积   |
| MatMul    | 矩阵乘 |
| ReLU      | 激活   |
| BatchNorm | 归一化 |
| Softmax   | 归一化 |

每个算子底层都对应：

```text
CPU实现
或
CUDA kernel
```

例如：

```
Conv → cuDNN
MatMul → cuBLAS
```

---

2 训练阶段为什么通常不需要写算子

训练框架（如 PyTorch）已经实现了大量算子：

```
torch.nn
torch.nn.functional
torch.ops
```

例如：

```python
x = torch.conv2d(x, w)
x = torch.relu(x)
x = torch.softmax(x)
```

这些算子内部已经有：

```
CUDA kernel
```

你直接调用即可。

---

3 CUDA 训练并不等于自己写算子

当你写：

```python
model.cuda()
```

或者：

```python
tensor.cuda()
```

只是：

```
把 tensor 移动到 GPU
```

然后调用的算子会自动执行 GPU kernel。

例如：

```python
x = conv(x)
```

内部会调用：

```
cuDNN convolution kernel
```

所以：

> **使用 CUDA 训练 ≠ 写 CUDA 算子**

---

4 什么时候训练阶段需要写算子

只有当你设计了  **新的计算方式** 。

例如：

① 新的注意力机制

例如论文：

```
Deformable Attention
Flash Attention
Sparse Attention
```

如果 PyTorch 没有实现：

```
需要自己写 CUDA kernel
```

---

② 自定义 loss

例如：

```
Focal loss
IoU loss
GIoU loss
```

但这些通常可以用已有算子组合实现。

---

③ 高性能优化

例如：

```
FlashAttention
xFormers
DeepSpeed
```

这些为了加速训练：

```
重新实现算子
```

---

5 推理阶段为什么更容易需要写算子

原因是：

推理框架支持的算子更少。

例如：

| 框架     | 算子数量     |
| -------- | ------------ |
| PyTorch  | 几百个       |
| ONNX     | 几百个       |
| TensorRT | 几十到一百个 |

因此：

```
训练能跑
推理框架不支持
```

就需要写 plugin。

---

6 举个真实例子

PyTorch训练

```python
x = torch.grid_sample(input, grid)
```

PyTorch 内部已经有：

```
grid_sample CUDA kernel
```

训练完全没问题。

---

TensorRT 推理

TensorRT 没实现：

```
grid_sample
```

所以：

```
engine build 失败
```

必须：

```
写 TensorRT plugin
```

---

7 一个非常关键的理解

训练框架：

```
功能优先
```

推理框架：

```
性能优先
```

所以训练框架：

```
支持算子非常多
```

推理框架：

```
只支持高性能算子
```

---

8 一个简单对比

训练

```
PyTorch
 ↓
调用现有 CUDA kernel
 ↓
训练
```

通常：

```
不需要写算子
```

---

推理

```
PyTorch
 ↓
ONNX
 ↓
TensorRT
```

如果 TensorRT 不支持：

```
需要写 plugin
```

---

9 实际工程经验

90% 情况：

```
训练阶段不需要写算子
```

只有：

```
研究新模型
```

才可能写。

但部署阶段：

```
更容易需要写算子
```

---

10 总结

| 问题                 | 答案                   |
| -------------------- | ---------------------- |
| 算子只在推理出现吗   | 不是                   |
| 训练需要算子吗       | 需要，但框架已实现     |
| CUDA训练需要写算子吗 | 通常不需要             |
| 什么时候写算子       | 新算法或推理框架不支持 |

---

一句话总结：

```text
训练框架已经帮你写好了大部分算子
推理框架支持较少，所以更容易需要自己实现
```

---

## **FlashAttention 能比普通 attention 快 5～10 倍？**

**GPU**算**子**优**化**领域**的**经典**案例** **。****关键**点**不是**计算**量，**而是  **GPU **内存**访问（**memory **IO）** **。FlashAttention **的**核心**思想**就是：****减少 **GPU **的 **global **memory **读写**次数。

---

1 传统 Attention 的计算流程

标准 self-attention：

$Attention(Q,K,V) = softmax(\frac{QK^T}{\sqrt{d}})V$

计算步骤：

```
1 QK^T
2 softmax
3 softmax * V
```

如果序列长度是：

```
N
```

那么：

```
Q : N × d
K : N × d
V : N × d
```

---

2 传统实现的 GPU 计算流程

通常实现是：

```
Step1
QK^T → attention matrix (N×N)
```

写入 GPU memory

```
Step2
softmax(attention matrix)
```

再写回 memory

```
Step3
attention matrix × V
```

再写回 memory

---

3 关键问题：N×N attention matrix

attention matrix：

```
N × N
```

如果：

```
N = 4096
```

矩阵大小：

```
4096 × 4096 ≈ 16M
```

如果 batch 较大：

```
显存读写巨大
```

而 GPU 的瓶颈通常不是算力，而是：

```
memory bandwidth
```

---

4 GPU计算 vs GPU内存

现代 GPU：

```
算力：TFLOPS
```

但 memory bandwidth：

```
几百 GB/s
```

很多深度学习算子其实是：

```
memory bound
```

不是：

```
compute bound
```

Attention 就是典型。

---

5 FlashAttention 的核心思想

FlashAttention 的关键思路：

> **不要把 N×N attention matrix 写入 global memory**

而是：分块计算

流程：block_Q × block_K

计算：partial attention

然后直接：softmax× V

最后输出。

整个过程中：attention matrix 不写入显存

只存在：shared memory

---

6 GPU memory hierarchy

GPU 内存层次：

```
register (最快)
shared memory
L2 cache
global memory (最慢)
```

传统 attention：

```
大量 global memory 访问
```

FlashAttention：

```
主要使用 shared memory
```

速度差异非常大。

---

7 传统 Attention 的 IO

传统 attention：

```
读取 Q
读取 K
写入 QK^T

读取 QK^T
写入 softmax

读取 softmax
读取 V
写入 output
```

大量 IO。

---

8 FlashAttention 的 IO

FlashAttention：

```
读取 Q block
读取 K block
计算 attention

在 shared memory 中：
softmax
× V

直接写 output
```

避免了：

```
N×N matrix 写入
```

IO 减少很多。

---

9 理论 IO 复杂度

论文给出的结论：

传统 attention IO：

```
O(N²)
```

FlashAttention IO：

```
O(N² / block_size)
```

当 block 较大时：

```
IO 大幅下降
```

---

10 为什么速度可以快 5～10 倍

原因总结：

```
减少 global memory 访问
减少 kernel launch
更好的 GPU occupancy
```

所以 GPU 利用率大幅提高。

---

11 这就是“算子优化”的本质

很多人以为算子优化是：

```
减少计算量
```

其实大多数时候是：

```
减少 memory access
```

GPU 中：

```
memory access 比 FLOPs 更昂贵
```

---

12 FlashAttention 的意义

FlashAttention 是一个典型例子：

```
同样的数学公式
不同的 GPU实现
```

速度差：

```
5× ~ 10×
```

这也是为什么很多新模型会重新写算子。

---

13 一个重要总结

深度学习算子优化通常关注三件事：

```
kernel fusion
memory access
parallelism
```

FlashAttention 就是：

```
IO-aware algorithm
```

---

我们刚才讨论的：为什么新模型需要写算子

FlashAttention 就是典型原因：

```
原始 Attention 实现效率低
重新写 CUDA kernel
```

## **Transformer 的 KV cache 能让推理速度提高几十倍？**

这个其实涉及：

```
attention复杂度
O(N²) → O(N)
```

---

1 Transformer 推理的真实过程

假设我们在做  **自回归生成（autoregressive generation）** ：

```text
输入: "Hello"
输出: "Hello world ..."
```

模型生成流程是：

```text
token1 → token2 → token3 → token4 ...
```

每生成一个 token：

```text
都要跑一遍 Transformer
```

---

2 如果没有 KV cache

假设当前生成到第  **t 个 token** 。

输入序列：

```text
x1 x2 x3 ... xt
```

计算 attention：

[
$Attention(Q,K,V) = softmax(QK^T)V$
]

其中：

```text
Q,K,V 都来自整个序列
```

所以每一步都需要重新计算：

```text
K1 K2 K3 ... Kt
V1 V2 V3 ... Vt
```

---

3 计算量会发生什么

如果生成长度是：

```text
T
```

每一步计算：

```text
attention size = t × t
```

总计算量：

```text
1² + 2² + 3² + ... + T²
```

约等于：

$O(T^3)$

这是非常慢的。

---

4 但其实有很多重复计算

注意：

```text
x1 x2 x3
```

的：

```text
K1 K2 K3
V1 V2 V3
```

是不会变的。

但如果没有 KV cache：

```text
每一步都重新算
```

例如：

```
step1
K1

step2
K1 K2

step3
K1 K2 K3
```

K1 被算了三次。

---

5 KV cache 的核心思想

KV cache 就是：

> **把已经计算过的 K 和 V 保存下来。**

流程变成：

```text
step1
计算 K1 V1
缓存

step2
只计算 K2 V2
拼接缓存

step3
只计算 K3 V3
拼接缓存
```

所以：

```text
旧 token 不再重复计算
```

---

6 Attention 计算方式改变

有 KV cache 时：

当前 token 的 attention：

```text
Qt × [K1 K2 ... Kt]
```

而不是：

```text
[Q1 Q2 ... Qt] × [K1 K2 ... Kt]
```

只计算：

```text
一个 query
```

---

7 复杂度变化

没有 KV cache：

```text
O(T²)
```

每一步都重新算 attention。

总复杂度：

```text
O(T³)
```

---

有 KV cache：

每一步：

```text
O(T)
```

总复杂度：

```text
O(T²)
```

速度差非常大。

---

8 举个真实例子

生成：

```text
1000 tokens
```

没有 KV cache：

```text
≈ 1000³
```

有 KV cache：

```text
≈ 1000²
```

理论上：

```text
1000× 加速
```

实际可能：

```text
20× ~ 100×
```

---

9 KV cache 的结构

每一层 Transformer 都有：

```text
K cache
V cache
```

结构类似：

```text
layers
 ├ layer1
 │   ├ K cache
 │   └ V cache
 ├ layer2
 │   ├ K cache
 │   └ V cache
 ...
```

如果：

```text
32 layers
seq_len = 4096
hidden = 4096
```

KV cache 会占用：

```text
几 GB 显存
```

---

10 为什么 LLM 推理显存很大

显存来源：

```text
模型参数
+
KV cache
+
activation
```

其中 KV cache 通常占：

```text
30% ~ 60%
```

---

11 KV cache 的实际实现

例如 PyTorch：

```python
past_key_values
```

结构：

```python
[(K1,V1),(K2,V2)...]
```

每个 layer 一对。

---

12 这就是为什么 LLM 推理优化很多围绕 KV cache

例如：

```text
PagedAttention (vLLM)
FlashAttention-2
KV cache compression
```

都是优化：

```text
KV cache memory
```

---

13 一个非常关键的理解

训练阶段：

```text
sequence 一次输入
```

不需要 KV cache。

推理阶段：

```text
token-by-token
```

必须使用 KV cache。

---

14 总结一句话

KV cache 的核心作用：

```text
避免重复计算 K 和 V
```

把 attention 复杂度：

```text
O(T³) → O(T²)
```

使得 LLM 推理成为可能。

---

## vLLM 比 **HuggingFace **推理**快**很多（**10×**甚至**更高）**

1 HuggingFace 推理的问题

传统 HuggingFace 推理流程是：

```text
请求1 → 推理
请求2 → 推理
请求3 → 推理
```

GPU 执行：

```
| req1 | idle | req2 | idle | req3 |
```

GPU 经常处于：

```text
等待状态
```

原因是：

```text
每个请求独立运行
```

---

2 HuggingFace batching 的限制

HuggingFace 也可以 batch：

```text
batch = [req1, req2, req3]
```

但问题是：

请求长度不同：

```text
req1: 50 tokens
req2: 200 tokens
req3: 500 tokens
```

batch 只能运行到：

```text
最长序列
```

导致：

```text
padding浪费
```

GPU计算：

```
| req1 | padding |
| req2 | padding |
| req3 | real |
```

效率很低。

---

3 vLLM 的核心思想

vLLM 的关键设计是：

> **Continuous batching（连续批处理）**

意思是：

```text
新的请求可以随时加入 GPU batch
```

而不是：

```text
等当前 batch 完成
```

示意：

```
t0  req1
t1  req2加入
t2  req3加入
t3  req1结束
t4  req4加入
```

GPU 始终保持：

```text
高利用率
```

---

4 最大问题：KV cache 内存

LLM 推理最大的问题其实是：

```text
KV cache 占用显存
```

例如：

```
LLaMA-7B
seq_len=4096
layers=32
hidden=4096
```

KV cache 大约：

```text
3~5 GB
```

如果同时服务多个请求：

```text
显存很快耗尽
```

---

5 传统 KV cache 的问题

传统实现：

```
每个请求分配连续显存
```

例如：

```
req1
[ KV KV KV KV KV KV ]

req2
[ KV KV KV KV KV KV ]
```

如果请求结束：

```
req1结束
```

显存变成：

```
[ 空 空 空 ][req2 KV KV]
```

出现：

```text
显存碎片
```

---

6 vLLM 的解决方案：PagedAttention

vLLM 引入：

```text
PagedAttention
```

思想类似：

```text
操作系统分页内存
```

KV cache 不再连续存储，而是：

```text
page block
```

结构：

```
page1
page2
page3
page4
```

请求使用：

```
req1 → page1 page3 page7
req2 → page2 page4 page8
```

不是连续内存。

---

7 PagedAttention 的好处

① 减少显存碎片

因为：

```text
page可以复用
```

---

② 动态扩展 KV cache

如果请求增长：

```
token增加
```

只需要：

```
分配新page
```

不用重新分配整块内存。

---

③ 支持连续 batch

因为：

```
KV cache 不需要连续
```

可以灵活调度。

---

8 GPU 利用率变化

传统推理：

```
GPU利用率
20%~40%
```

vLLM：

```
80%~95%
```

吞吐量提升：

```
10×甚至更高
```

---

9 vLLM GPU 执行流程

GPU每一步执行：

```
token step
```

batch 里包含：

```
req1 token
req2 token
req3 token
req4 token
```

不同请求混在一起。

示意：

```
batch = [token1, token2, token3, token4]
```

GPU始终保持满负载。

---

10 vLLM 的核心创新总结

三个关键技术：

1️⃣ PagedAttention

解决：

```
KV cache碎片
```

---

2️⃣ Continuous batching

解决：

```
GPU空闲
```

---

3️⃣ 高效KV cache管理

支持：

```
动态序列
高并发
```

---

11 为什么现在很多推理框架都借鉴 vLLM

例如：

```
TensorRT-LLM
SGLang
DeepSpeed-MII
LMDeploy
```

都实现了类似：

```
Paged KV cache
continuous batching
```

---

12 一句话总结

vLLM 的核心突破是：

```text
把 LLM 推理从“模型问题”
变成“系统问题”
```

通过：

```
内存管理
GPU调度
batch调度
```

极大提升吞吐量。

---
