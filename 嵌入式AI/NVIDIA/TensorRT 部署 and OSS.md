**TensorRT OSS** 指的是 **TensorRT Open Source Software**，即 **TensorRT 的开源组件集合**。它不是完整的 TensorRT，而是 NVIDIA 将 **部分插件、解析器和扩展模块开源**，方便开发者扩展 TensorRT 的能力。

因为很多模型在官方 TensorRT 中是 **不能直接解析或推理的，需要 OSS 插件支持**。

## TensorRT OSS

**TensorRT OSS = TensorRT 的开源扩展库**

官方 TensorRT 是闭源核心 + 开源组件组成：

| 部分          | 是否开源 | 内容                         |
| ------------- | -------- | ---------------------------- |
| TensorRT Core | 闭源     | 推理优化器、Builder、Runtime |
| TensorRT OSS  | 开源     | 插件、Parser、示例           |
| CUDA / cuDNN  | 闭源     | GPU计算库                    |

TensorRT OSS 的源码在 GitHub： https://github.com/NVIDIA/TensorRT

TensorRT OSS 主要包含 **三个核心模块**：

1 Parser（模型解析器）

负责把模型转成 TensorRT 网络。

常见：

| Parser       | 用途             |
| ------------ | ---------------- |
| ONNX Parser  | ONNX → TensorRT |
| UFF Parser   | TensorFlow旧格式 |
| Caffe Parser | Caffe模型        |

例如：

```python
parser = trt.OnnxParser(network, logger)
parser.parse(model)
```

---

2 Plugin（插件算子）

这是 **最重要的部分**。

很多深度学习算子 **TensorRT官方没有实现**，就需要 Plugin。

例如：

| Plugin     | 用途              |
| ---------- | ----------------- |
| NMSPlugin  | YOLO / FasterRCNN |
| ROIAlign   | MaskRCNN          |
| DeformConv | DCN               |
| GroupNorm  | Transformer       |
| BatchedNMS | 目标检测          |

比如 YOLO 的：

```
BatchedNMS_TRT
```

如果没有这个插件：

```
TensorRT build engine failed
unsupported layer
```

所以很多 YOLO TensorRT 教程第一步就是：

```
build TensorRT OSS
```

---

3 Sample（示例）

TensorRT 官方示例：

例如

```
sampleMNIST
sampleONNXMNIST
sampleUffSSD
sampleDynamicReshape
```

这些例子其实就是：

**TensorRT API 标准用法模板**

很多模型 **默认 TensorRT 不支持**。

例如：

| 模型            | 是否需要 OSS    |
| --------------- | --------------- |
| ResNet          | 不需要          |
| YOLOv5          | 需要 NMS plugin |
| YOLOv7          | 需要 plugin     |
| YOLOv8          | 需要 plugin     |
| MaskRCNN        | 需要 ROIAlign   |
| Deformable DETR | 需要 DCN        |

所以工程流程通常是：

```
PyTorch
   ↓
ONNX
   ↓
TensorRT + OSS plugin
   ↓
Engine
```

Jetson 自带 TensorRT：

```
/usr/lib/aarch64-linux-gnu/
```

但是：很多 **plugin 没编译进去**。所以需要自己编译：TensorRT OSS

典型流程：

```
git clone https://github.com/NVIDIA/TensorRT
cd TensorRT
git checkout release/10.x
mkdir build
cmake ..
make
```

编译后得到：libnvinfer_plugin.so替换系统库。

完整部署结构：

```
PyTorch
   │
   │ export
   ▼
ONNX
   │
   │ parse
   ▼
TensorRT Network
   │
   │ plugin (OSS)
   ▼
TensorRT Engine
   │
   ▼
CUDA Runtime
   │
   ▼
GPU 推理
```

所以：TensorRT OSS = TensorRT 的算子扩展库

很多人以为：TensorRT OSS = TensorRT。其实不是。

## TensorRT 的核心结构

```
TensorRT
 ├─ Builder
 ├─ Network Definition
 ├─ Optimizer
 ├─ Runtime
 ├─ Plugins
 └─ Parser
```

| 模块         | 是否开源 | 主要作用       |
| ------------ | -------- | -------------- |
| Builder      | 闭源     | 构建推理引擎   |
| Optimizer    | 闭源     | 图优化、层融合 |
| Runtime      | 闭源     | 执行推理       |
| CUDA kernels | 闭源     | GPU计算实现    |

在系统里看到的库基本都是这些：libnvinfer.so、libnvinfer_builder.so、libnvinfer_runtime.so

| 问题                 | 是否需要 OSS |
| -------------------- | ------------ |
| unsupported layer    | ✔           |
| NMS                  | ✔           |
| dynamic shape plugin | ✔           |
| custom layer         | ✔           |

所以：TensorRT OSS 几乎是 Jetson 部署必备知识。

会 TensorRT API≠会 TensorRT 部署

真正的工程能力：

```
模型 → ONNX → TensorRT → Plugin → Engine → Pipeline
```

很多人 **不会 plugin 和 OSS**。

所以会出现：

```
TensorRT build failed
unsupported layer
```

然后就卡住。

### Builder（构建器）【闭源】

作用：把网络结构编译成 TensorRT Engine

Builder 会做：

- 图优化
- kernel选择
- layer fusion
- precision选择
- memory规划

例如：

```
Conv
BatchNorm
ReLU
```

Builder 会融合为：Conv+BN+ReLU。这样 GPU 只执行一次 kernel。

典型代码：

```
builder = trt.Builder(logger)
engine = builder.build_engine(network)
```

输出：model.engine

### Optimizer（优化器）【闭源】

Optimizer 是 Builder 内部的一部分。

负责：图优化

例如：

```
Conv
BatchNorm
Scale
```

变成：Conv

Layer Fusion

```
Conv + ReLU
```

融合为：

```
ConvReluKernel
```

Precision优化

选择：

```
FP32
FP16
INT8
```

Kernel自动调优

TensorRT 会在 GPU 上测试：

```
kernel1
kernel2
kernel3
```

选择最快的。

### Runtime（运行时）【闭源】

Runtime 的作用：

**执行已经编译好的 engine**

流程：

```
load engine
allocate memory
execute inference
```

代码示例：

```
runtime = trt.Runtime(logger)
engine = runtime.deserialize_cuda_engine(data)
context = engine.create_execution_context()

context.execute_v2(bindings)
```

Runtime 不做优化，只做：

- memory binding
- kernel launch
- CUDA stream执行

---

### Parser（解析器）【开源】

Parser 的作用：

**把模型文件解析成 TensorRT network**

例如：

```
ONNX
↓
TensorRT Network
```

代码：

```
parser = trt.OnnxParser(network, logger)
parser.parse(onnx_model)
```

Parser 只负责：

```
模型结构解析
```

不负责优化。

---

### Plugins（插件）【开源】

Plugin 用来解决：

**TensorRT 不支持的算子**

例如：

| 算子       | 是否需要plugin |
| ---------- | -------------- |
| NMS        | ✔             |
| ROIAlign   | ✔             |
| DeformConv | ✔             |
| GroupNorm  | ✔             |

例如 YOLO：

```
BatchedNMS_TRT
```

Plugin 实际上是：

```
C++ + CUDA kernel
```

### Network Definition

这是 TensorRT 内部的：计算图，类似：PyTorch graph，结构类似：

```
Input
 ↓
Conv
 ↓
ReLU
 ↓
Pooling
 ↓
Output
```

### 完整 TensorRT 工作流程

完整 pipeline：

```
PyTorch
   │
   │ export
   ▼
ONNX
   │
   │ Parser (OSS)
   ▼
TensorRT Network
   │
   │ Builder + Optimizer (闭源)
   ▼
TensorRT Engine
   │
   │ Runtime (闭源)
   ▼
CUDA kernel execution
```

---

### Engine

Engine 是：TensorRT 编译后的推理程序。里面包含：

```
优化后的计算图
kernel选择
memory layout
layer fusion
precision
```

文件：model.engine。加载就能直接跑 GPU。

可以把 Engine 理解为：Engine = 编译后的神经网络执行计划

更准确一点：

```
Engine =
{
  optimized graph
  kernel selection
  memory layout
  layer fusion plan
  execution schedule
}
```

类似：

| 领域      | 类比                    |
| --------- | ----------------------- |
| C/C++程序 | 已编译的 ELF 可执行文件 |
| TensorRT  | GPU推理执行文件         |

所以：PyTorch模型 → 编译 → TensorRT Engine，Engine 已经是 **GPU可执行版本**。

Engine 中主要包含 **6类信息**。

1 优化后的计算图

原始网络：

```
Conv
BatchNorm
ReLU
```

TensorRT 会变成：

```
ConvBNReLU
```

Engine 中存的是：

```
优化后的层结构
```

而不是原始网络。

示例结构：

```
Input
 ↓
ConvFusion
 ↓
Activation
 ↓
TensorCoreGEMM
 ↓
Output
```

---

2 GPU kernel 选择

每一层在 GPU 上有很多实现方式。

例如一个卷积：

```
im2col + GEMM
Winograd
Direct convolution
TensorCore kernel
```

Builder 会测试多种 kernel：

```
kernelA  0.6ms
kernelB  0.4ms
kernelC  0.35ms
```

选最快的。

Engine 中会记录：

```
layer1 → kernelC
layer2 → kernelA
```

所以运行时不需要再搜索。

---

3 Tensor memory layout

GPU性能很大程度取决于 **tensor排列方式**。

例如：

```
NCHW
NHWC
CHW32
CHW16
```

TensorRT可能把：

```
NCHW
```

改成：

```
CHW32
```

方便 TensorCore 计算。

Engine 中记录：

```
tensor format
tensor stride
memory alignment
```

---

4 GPU内存规划

推理时最耗时的一件事是：

```
GPU memory allocation
```

TensorRT 在构建 Engine 时就规划好：

```
workspace
activation memory
temporary buffer
```

例如：

```
Layer1 output → bufferA
Layer2 output → bufferA (复用)
Layer3 output → bufferB
```

Engine中存的是：

```
memory reuse plan
```

因此 runtime 不需要再申请内存。

---

5 执行顺序（Execution schedule）

GPU执行需要调度。

例如：

```
Layer1
Layer2
Layer3
```

TensorRT可能优化为：

```
Layer1
Layer3
Layer2
```

或者：

```
Layer1
Layer2
    └─parallel branch
Layer3
```

Engine 中存的是：execution DAG，即：执行依赖图

---

6 Precision信息

Engine 中记录每层使用的精度：

```
layer1 → FP16
layer2 → FP16
layer3 → INT8
```

这样 runtime 不需要再决定精度。

---

Engine 文件实际上就是序列化数据。文件：model.engine。实际上是：serialized execution plan。加载：runtime.deserialize_cuda_engine(engine_bytes)就恢复为 GPU执行图。

TensorRT Engine 其实更接近于 GPU 程序，而不是神经网络。换句话说：PyTorch模型 → GPU程序。TensorRT做的事情本质是：AI编译器。类似：TVM、XLA、MLIR。

---

Engine 的内部结构（简化）

Engine 可以抽象为：

```
TensorRT Engine
│
├─ Network definition
│
├─ Layer implementations
│
├─ Kernel selection
│
├─ Tensor formats
│
├─ Memory plan
│
├─ Execution schedule
│
└─ Plugin metadata
```

为什么加载后可以直接跑 GPU？原因是 **所有优化已经在 Builder 阶段完成**。

推理流程变成：

```
加载engine
↓
绑定输入输出地址
↓
launch kernels
```

Runtime 实际做的事情非常简单：

```
cudaMemcpy(input)

for layer in execution_plan:
    launch_cuda_kernel(layer)

cudaMemcpy(output)
```

所以推理速度很快。

## Builder vs Runtime

| 阶段    | 作用     |
| ------- | -------- |
| Builder | 编译模型 |
| Runtime | 执行模型 |

流程：

```
PyTorch
   ↓
ONNX
   ↓
Builder (耗时)
   ↓
Engine
   ↓
Runtime (快速)
```

Builder 可能：

```
几十秒
甚至几分钟
```

Runtime：

```
几毫秒
```

## 速度快的工作原理

TensorRT 为什么能快 3–10 倍，核心原因其实只有 **4个**：

| 原因               | 作用                   |
| ------------------ | ---------------------- |
| Kernel Fusion      | 减少 GPU kernel 启动   |
| Memory Reuse       | 减少显存读写           |
| Tensor Layout 优化 | 提高 TensorCore 利用率 |
| Kernel 自动选择    | 使用最快算法           |

这四件事 **PyTorch 很难全部做到**。

### 第一大优化：Kernel Fusion（核融合）

这是 **TensorRT 提速最大的原因之一**。普通框架执行方式

假设网络是：

```
Conv
BatchNorm
ReLU
```

PyTorch 会执行：

```
Kernel1: Conv
Kernel2: BatchNorm
Kernel3: ReLU
```

流程：

```
GPU launch kernel
写显存
GPU launch kernel
写显存
GPU launch kernel
写显存
```

每次 kernel launch 都有开销。

---

TensorRT 执行方式

TensorRT 会融合成：

```
ConvBNReLU Kernel
```

流程：

```
GPU launch kernel
完成所有操作
```

减少：

```
kernel launch
global memory access
```

性能提升非常明显。

---

### 第二大优化：Memory Reuse（显存复用）

深度网络很多 tensor **生命周期很短**。

例如：

```
Layer1 output
Layer2 input
```

Layer1结束后：

```
tensor1 不再使用
```

PyTorch：

```
tensor1
tensor2
tensor3
tensor4
```

显存会一直占用。

---

TensorRT 会做生命周期分析

例如：

```
Layer1 → bufferA
Layer2 → bufferA (复用)
Layer3 → bufferB
Layer4 → bufferA (复用)
```

类似：

```
内存池
```

好处：

```
减少显存访问
减少显存占用
```

这在 Jetson 上 **特别重要**。

---

### 第三大优化：Tensor Layout 优化

GPU TensorCore 对数据排列非常敏感。

例如：

普通格式：

```
NCHW
```

TensorCore 最优格式：

```
CHW32
CHW16
```

TensorRT 会自动把 tensor 改成：

```
TensorCore-friendly layout
```

例如：

```
CHW32
```

这样 GPU 的：

```
TensorCore
```

可以满负荷运算。

PyTorch 很难自动做到这一点。

---

### 第四大优化：Kernel 自动选择

同一个卷积有很多实现方式：

```
GEMM convolution
Winograd convolution
FFT convolution
Direct convolution
TensorCore convolution
```

TensorRT Builder 会：

```
benchmark
```

在 GPU 上测试：

```
algorithm1 → 0.7ms
algorithm2 → 0.5ms
algorithm3 → 0.35ms
```

选择最快。

这叫：

```
auto tuning
```

PyTorch 通常不会在部署阶段做这么重的搜索。

---

### 第五个隐藏优化：Layer Scheduling

GPU计算其实是：

```
任务调度
```

TensorRT 会重新安排执行顺序。

例如：

原始：

```
Layer1
Layer2
Layer3
```

TensorRT：

```
Layer1
Layer3
Layer2
```

或者：

```
Layer1
   ├─branch1
   └─branch2
parallel
```

提高 GPU occupancy。

---

### FP16 / INT8 优化

TensorRT 很擅长：

```
FP16
INT8
```

例如：

```
FP32 → FP16
```

速度提升：

```
2x
```

INT8：

```
4x
```

Jetson Orin TensorCore：

```
INT8 TensorCore
```

速度更高。

---

### PyTorch 为什么慢

因为 PyTorch 的设计目标是：

```
训练框架
```

而不是：

```
部署框架
```

特点：

```
动态图
通用性
调试友好
```

所以：

```
优化不激进
```

TensorRT 是：

```
专门部署优化器
```

---

### 真实性能差异

一个真实例子：

YOLOv5s

| 框架          | 延迟   |
| ------------- | ------ |
| PyTorch       | 12 ms  |
| ONNXRuntime   | 8 ms   |
| TensorRT FP16 | 4 ms   |
| TensorRT INT8 | 2.5 ms |

Jetson 上差距更大。

---

### TensorRT本质

很多人理解错了。TensorRT 不是：推理框架。而更像：AI 编译器。类似：TVM、XLA、MLIR。

流程：

```
神经网络
   ↓
编译优化
   ↓
GPU执行程序
```

---

### 部署工程师真正需要理解的体系

完整体系其实是：

```
Model
 ↓
ONNX
 ↓
TensorRT Builder
 ↓
Engine
 ↓
Runtime
 ↓
CUDA Kernel
 ↓
GPU
```

真正难的是：Builder阶段。而不是 runtime。

## **如何把 TensorRT 推理 pipeline 做到最低延迟（Jetson 实际工程方法）**

这一部分其实是 **真实工程系统中最关键的优化**。
像现在做的 **Jetson + TensorRT + 农业视觉（苗带识别 / 目标检测）**，如果 pipeline 设计不好，即使 TensorRT 很快，整体系统仍然会慢。

真正的工程优化目标是：

```
End-to-End latency 最小
```

而不是只优化：

```
模型推理时间
```

下面是 **Jetson 上常用的 5 个核心优化方法**。

---

一、Zero-Copy（零拷贝）

很多系统最大的瓶颈其实是：

```
CPU ↔ GPU 数据拷贝
```

常见 pipeline：

```
Camera
 ↓
CPU memory
 ↓
memcpy
 ↓
GPU memory
 ↓
TensorRT inference
 ↓
memcpy
 ↓
CPU postprocess
```

每一帧可能有：

```
2 次 memcpy
```

在 Jetson 上：

```
1920×1080 RGB
≈ 6MB
```

30FPS：

```
6MB × 30 × 2 ≈ 360MB/s
```

非常浪费带宽。

---

Zero-Copy 的思路

让 GPU **直接访问摄像头 buffer**：

```
Camera → GPU memory → TensorRT
```

避免：

```
CPU copy
```

Jetson 上常用：

```
NVMM
DMA buffer
CUDA mapped memory
```

---

二、Pinned Memory（锁页内存）

如果必须 CPU ↔ GPU 传输，应该使用：Pinned memory

普通内存：malloc，问题：需要额外拷贝到 pinned buffer

而 pinned memory：cudaHostAlloc()

优点：DMA 直接传输，速度更快


示例：

```cpp
cudaHostAlloc(&host_buffer, size, cudaHostAllocDefault);
```

这样：

```
memcpy H2D 更快
```

---

三、CUDA Stream 并行

默认情况下程序是：

```
Frame1 preprocess
Frame1 inference
Frame1 postprocess
Frame2 preprocess
Frame2 inference
```

GPU 经常：

```
等待 CPU
```

更好的方式是 **流水线并行**：

```
Frame1 inference
Frame2 preprocess
Frame3 capture
```

通过：

```
CUDA stream
```

实现。

示例：

```
Stream0 → inference
Stream1 → memcpy
```

GPU 可以：

```
compute + copy overlap
```

---

四、Pipeline 并行

完整视觉 pipeline：

```
Camera capture
 ↓
Preprocess
 ↓
TensorRT inference
 ↓
Postprocess
 ↓
Control decision
```

如果串行：

```
capture → preprocess → inference → postprocess
```

每一帧必须等上一帧完成。

工程中会做：

```
多线程 pipeline
```

例如：

| 线程    | 任务        |
| ------- | ----------- |
| Thread1 | Camera      |
| Thread2 | Preprocess  |
| Thread3 | TensorRT    |
| Thread4 | Postprocess |

这样：

```
各阶段并行
```

系统 FPS 会明显提高。

---

五、Batch / Tensor 优化

有时候模型很小：

```
GPU 利用率很低
```

可以使用：

```
Batch inference
```

例如：

```
batch = 4
```

GPU kernel 更饱和。

但在 **机器人系统**中通常：

```
batch = 1
```

因为：

```
实时性更重要
```

---

六、真实 Jetson 系统 pipeline

一个优化后的 pipeline 通常是：

```
Camera
 ↓
DMA buffer
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
CUDA postprocess
 ↓
CPU decision
```

关键原则：

```
尽量减少 CPU 参与
```

---

七、很多系统慢的真正原因

真实系统中常见情况：

| 阶段        | 时间 |
| ----------- | ---- |
| Preprocess  | 8 ms |
| TensorRT    | 4 ms |
| Postprocess | 6 ms |

很多人只优化：

```
TensorRT
```

其实应该优化：

```
Preprocess
Postprocess
```

---

八、农业机器人视觉系统的典型架构

类似你做的系统通常是：

```
Camera
 ↓
GPU preprocess
 ↓
TensorRT detection / segmentation
 ↓
BEV/IPM transform
 ↓
轨迹 / 控制决策
 ↓
CAN / EtherCAT 控制
```

如果 pipeline 设计好：

Jetson Orin 上可以做到：

```
30–60 FPS
```

---

九、一个非常实用的工程经验

很多团队在 Jetson 上会这样做：

```
CPU → 只做控制
GPU → 做所有视觉计算
```

包括：

```
resize
normalize
warp
NMS
```

全部放 GPU。

这样 CPU 不会成为瓶颈。

真正的系统优化不是：

```
TensorRT 快
```

而是：

```
整个视觉 pipeline 快
```

## **工业机器人常用的低延迟视觉架构（很多农业机器人、无人车都在用）**

这种架构的核心目标只有一个：

```text
尽可能减少 CPU 参与 + 减少内存拷贝 + 全流程 GPU 化
```

在 Jetson 上可以把 **端到端视觉延迟压到 10 ms 左右**。

---

一、工业级视觉 pipeline 架构

推荐结构通常是：

```
Camera
 ↓
GStreamer capture
 ↓
NVMM buffer (GPU memory)
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
CUDA postprocess
 ↓
CPU control decision
```

关键思想：

```
图像一旦进入 GPU，就尽量不要回 CPU
```

---

二、为什么 GStreamer 很重要

很多人用 OpenCV 读摄像头：

```
cv::VideoCapture
```

实际流程是：

```
Camera
↓
CPU buffer
↓
OpenCV
↓
memcpy → GPU
```

问题：

```
CPU 拷贝一次
GPU 再拷贝一次
```

延迟会增加。

---

三、Jetson 推荐的摄像头 pipeline

Jetson 上 NVIDIA 推荐：

```
GStreamer + NVMM
```

例如：

```
nvarguscamerasrc
```

典型 pipeline：

```bash
nvarguscamerasrc !
video/x-raw(memory:NVMM), width=1920, height=1080 !
nvvidconv !
video/x-raw(memory:NVMM), format=RGBA !
appsink
```

关键点：

```
memory:NVMM
```

表示：

```
GPU memory
```

而不是 CPU 内存。

---

四、NVMM buffer 的意义

NVMM 是：

```
NVIDIA Multimedia Memory
```

特点：

```
DMA
GPU可直接访问
零拷贝
```

所以 pipeline 变成：

```
Camera
↓
NVMM buffer
↓
CUDA
```

避免：

```
CPU memcpy
```

---

五、GPU 预处理

传统预处理：

```
CPU resize
CPU normalize
CPU padding
```

优化方案：

```
CUDA kernel preprocess
```

例如：

```
resize
normalize
BGR→RGB
padding
```

全部 GPU 完成。

Jetson 常见库：

```
NPP
CUDA kernel
VPI
```

---

六、TensorRT 推理

这一部分你已经比较熟悉：

```
TensorRT engine
↓
CUDA stream
↓
GPU kernel execution
```

推理时间通常：

```
3–6 ms
```

取决于模型。

---

七、GPU 后处理

检测模型常见：

```
decode
NMS
bbox transform
```

很多人写在 CPU：

```
CPU NMS
```

优化方法：

```
TensorRT plugin
```

例如：

```
EfficientNMS_TRT
BatchedNMS_TRT
```

这样：

```
NMS 在 GPU 完成
```

---

八、BEV / IPM GPU 化

你之前提到在做：

```
IPM
warpPerspective
```

如果使用：

```
cv::warpPerspective
```

是 CPU。

更好的方案：

```
CUDA warpPerspective
```

或者：

```
VPI perspective warp
```

GPU 上通常：

```
1 ms
```

CPU 上可能：

```
5 ms
```

---

九、CPU 只做决策

最终 CPU 只做：

```
路径规划
控制逻辑
通信
```

例如：

```
CAN
EtherCAT
控制算法
```

CPU 不参与视觉计算。

---

十、完整工业视觉 pipeline

一个成熟系统通常是：

```
Camera (GStreamer)
 ↓
NVMM buffer
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
CUDA postprocess
 ↓
CUDA IPM / BEV
 ↓
CPU control decision
```

优点：

```
低延迟
高 FPS
CPU 占用低
```

---

十一、延迟对比（真实系统）

普通 pipeline：

```
Camera → CPU → GPU → CPU
```

延迟：

| 阶段            | 时间 |
| --------------- | ---- |
| CPU preprocess  | 8 ms |
| TensorRT        | 4 ms |
| CPU postprocess | 6 ms |

总：

```
≈ 18 ms
```

---

优化 pipeline：

```
Camera → GPU → TensorRT → GPU
```

延迟：

| 阶段            | 时间 |
| --------------- | ---- |
| GPU preprocess  | 1 ms |
| TensorRT        | 4 ms |
| GPU postprocess | 1 ms |

总：

```
≈ 6 ms
```

提升非常明显。

---

十二、农业机器人系统中的意义

对于你这种：

```
苗带识别
导航
IPM
控制
```

低延迟非常重要。

因为：

```
机器人速度
×
视觉延迟
=
控制误差
```

例如：

机器人：

```
1 m/s
```

如果视觉延迟：

```
100 ms
```

位置误差：

```
10 cm
```

这在除草作业里已经很大。

如果延迟：

```
10 ms
```

误差：

```
1 cm
```

系统稳定性会明显提高。

---

十三、一个非常关键的工程建议

很多机器人团队都会做：

```
视觉系统独立 GPU pipeline
```

而不是：

```
ROS 节点 + OpenCV + CPU
```

因为 ROS 默认 pipeline：

```
CPU copy 很多
```

延迟会变大。

## Q & A

### **为什么 NVIDIA 只开源 OSS？**

原因很简单：TensorRT 的核心价值在：

```
优化器
kernel选择
性能优化
```

这些都是 NVIDIA 的商业核心技术。

所以：

| 部分      | 是否开源 |
| --------- | -------- |
| Builder   | F        |
| Optimizer | F        |
| Runtime   | F        |
| Parser    | T        |
| Plugins   | T        |

真正做 **Jetson + TensorRT部署** 时，需要掌握的是：

必须掌握

1. ONNX导出
2. TensorRT Builder
3. TensorRT Runtime
4. Plugin机制
5. CUDA memory

高级能力

1. TensorRT OSS编译
2. custom plugin
3. INT8 calibration
4. pipeline优化

### 为什么 Engine 只能在特定 GPU 上运行

Engine 中包含：

```
GPU architecture
kernel selection
tensorcore configuration
```

例如：

```
SM75
SM86
SM87
```

如果 GPU 不一样：

```
kernel 不兼容
```

所以 Engine **通常不能跨GPU使用**。

例如：

```
A100 engine
不能直接跑
Jetson Orin
```

### 为什么 TensorRT Engine 有时候会变得非常大（几百MB）？

很好，我们把这个问题彻底讲清楚。很多人在部署时都会遇到：

```
model.onnx  20MB
↓
TensorRT engine  200MB
```

甚至：

```
ONNX 30MB
Engine 500MB
```

很多人会疑惑：**为什么 TensorRT Engine 会这么大？**

核心原因其实有 **4个主要部分**。

---

1 Engine 里面存了大量 kernel tactic 信息

TensorRT 在构建 Engine 时，会为每一层选择 **最佳算法（tactic）**。

例如一个卷积：

```
Conv
```

GPU可能有多种实现：

```
tactic 1  GEMM
tactic 2  Winograd
tactic 3  TensorCore kernel
tactic 4  implicit GEMM
```

Builder 在构建 Engine 时会做：

```
benchmark
```

测试：

```
tactic1 → 0.7ms
tactic2 → 0.4ms
tactic3 → 0.32ms
```

然后选择：

```
tactic3
```

Engine 中需要保存：

```
每一层使用哪个 tactic
kernel 参数
tensor format
```

如果网络有：

```
300 layers
```

每层都要保存 metadata。

---

2Kernel 实现信息

Engine 中并不是简单存一个“层”。

它需要记录 GPU 执行信息：

```
kernel launch configuration
thread block size
shared memory
tensor layout
```

例如：

```
blockDim
gridDim
tile size
vector width
```

这些信息全部会被序列化到 engine 里。

---

3、Dynamic Shape 支持

如果模型支持：

```
dynamic batch
dynamic resolution
```

TensorRT 需要为不同 shape 生成执行计划。

例如：

```
batch = 1
batch = 4
batch = 8
```

每一种 shape 都可能对应不同 kernel。

Engine 中会包含：

```
多个 execution plan
```

这会显著增大 Engine。

---

4 Plugin 信息

如果模型中使用 plugin（例如 YOLO NMS），Engine 中需要存储：

```
plugin metadata
plugin parameters
plugin serialization data
```

例如：

```
NMS thresholds
anchor configs
class numbers
```

这些都会被写入 Engine。

---

5、INT8 calibration 数据

如果使用：

```
INT8
```

Engine 中会包含：

```
scale factors
quantization parameters
activation calibration
```

例如：

```
layer1 scale
layer2 scale
layer3 scale
```

这些也是额外数据。

---

6 Tensor Memory Plan

TensorRT 在构建 Engine 时会规划：

```
workspace memory
activation memory
tensor reuse
```

Engine 中保存：

```
memory layout plan
```

例如：

```
tensorA → buffer1
tensorB → buffer2
tensorC → buffer1 reuse
```

---

7 为什么 ONNX 很小

ONNX 本质只是：

```
模型结构 + 权重
```

例如：

```
Conv weight
Bias
Graph structure
```

所以：

```
ONNX ≈ 模型描述文件
```

而 Engine 是：

```
可执行推理程序
```

包含：

```
执行计划
kernel策略
memory规划
tensor格式
```

---

八、一个真实案例

YOLOv5：

```
YOLOv5s.onnx   27MB
TensorRT FP16 engine   120MB
TensorRT INT8 engine   210MB
```

原因：

```
layer tactics
kernel config
dynamic shape
INT8 scale
```

---

九、Engine 是否可以缩小

有几种方法：

1 关闭 dynamic shape

```
固定输入尺寸
```

例如：

```
640x640
```

Engine 会小很多。

---

2 减少 optimization profile

例如：

```
profile1 batch1
profile2 batch8
profile3 batch16
```

每个 profile 都增加 Engine。

---

3 减少 tactic sources

TensorRT 有：

```
cuBLAS
cuDNN
TensorRT kernels
```

限制来源可以减小 Engine。

---

4 使用 FP16 而不是 INT8

INT8 Engine 往往更大。

---

十、Engine 为什么加载很快

虽然 Engine 很大，但加载很快，因为：

Engine 已经包含：

```
execution plan
kernel choice
memory layout
```

Runtime 只需要：

```
deserialize engine
allocate memory
launch kernels
```

不需要再优化。

---

十一、TensorRT Engine 的本质

最准确的理解其实是：

```
TensorRT Engine = GPU inference executable
```

它类似：

```
ELF binary (Linux程序)
```

而不是：

```
模型文件
```

### 为什么有时候 TensorRT 反而比 PyTorch 慢？

理论上 TensorRT 应该更快，但在实际工程中经常会出现：

```
PyTorch        12 ms
TensorRT       15 ms
```

甚至更慢。
通常原因集中在 **6类问题**。

---

一、Layer Fusion 没成功

TensorRT 的最大加速来源之一是：

```
Layer Fusion
```

例如：

原始网络：

```
Conv
BatchNorm
ReLU
```

如果 fusion 成功：

```
ConvBNReLU
```

只需要 **一个 kernel**。

但如果 fusion 失败：

```
Conv
BatchNorm
ReLU
```

就会变成 **三个 kernel**。

常见 fusion 失败原因

| 原因         | 说明             |
| ------------ | ---------------- |
| ONNX结构异常 | 导出图不规范     |
| 动态 shape   | TensorRT难以融合 |
| plugin插入   | 阻断fusion       |
| 特殊算子     | 不支持融合       |

所以有时候：

```
TensorRT kernel数量 > PyTorch
```

自然就慢。

---

二、Kernel tactic 选错

TensorRT 在构建 engine 时会测试很多 kernel：

```
tactic1
tactic2
tactic3
```

但是 benchmark 有时候 **并不准确**。

原因包括：

- GPU频率波动
- workspace限制
- batch太小

结果：

```
TensorRT 选择了 suboptimal kernel
```

比如：

```
Winograd kernel
```

在某些 shape 下反而更慢。

解决方法通常是：

```
增大 workspace
重新 build engine
```

---

三、Dynamic Shape 带来的开销

Dynamic shape 很方便：

```
batch = 1~8
resolution = 512~1024
```

但代价是：

TensorRT runtime 每次都要：

```
shape check
kernel selection
memory adjustment
```

这会带来额外开销。

所以很多高性能部署都会：

```
固定输入尺寸
```

例如：

```
640 × 640
batch = 1
```

这样 TensorRT 可以：

```
完全静态优化
```

---

四、Memory Bandwidth 成为瓶颈

有些模型不是计算瓶颈，而是：

```
memory bandwidth bottleneck
```

例如：

```
大量 elementwise
大量 reshape
大量 concat
```

这种情况下：

GPU 主要时间在：

```
global memory read/write
```

TensorRT 的优化空间就很小。

---

五、Plugin 实现效率低

如果模型包含 plugin：

例如：

```
NMS plugin
custom layer
```

性能取决于：

```
plugin CUDA kernel
```

很多开源 plugin 实现并不高效。

例如：

YOLO 的某些 NMS plugin：

```
TensorRT NMS
可能比 PyTorch慢
```

因为：

```
shared memory利用不好
warp调度不好
```

---

六、小模型 GPU 利用率低

如果模型非常小，例如：

```
MobileNet
小型检测模型
```

GPU可能：

```
compute utilization 很低
```

很多时间花在：

```
kernel launch
memory transfer
```

这时 TensorRT优势不明显。

---

七、CPU / GPU 数据拷贝成为瓶颈

在实际系统里，推理时间不只是：

```
GPU计算
```

还包括：

```
CPU → GPU memcpy
GPU → CPU memcpy
preprocess
postprocess
```

如果 pipeline 设计不好：

```
memcpy > compute
```

TensorRT再快也没用。

---

八、真实工程中最常见的原因

在实际部署里，我见过最多的是：

| 问题              | 占比 |
| ----------------- | ---- |
| dynamic shape     | 40%  |
| plugin效率低      | 20%  |
| fusion失败        | 15%  |
| kernel tactic     | 15%  |
| memory bottleneck | 10%  |

---

九、如何判断 TensorRT 是否优化成功

工程上最常用的方法是：

使用 TensorRT profiler

可以看到：

```
layer time
kernel name
execution order
```

例如：

```
Layer1  Conv_0      0.12 ms
Layer2  ReLU_1      0.02 ms
Layer3  NMS         2.4 ms
```

一眼就能看出：

```
瓶颈在哪
```

---

十、一个实际经验

在 Jetson Orin 上：

YOLOv5：

| 框架          | 延迟   |
| ------------- | ------ |
| PyTorch       | 14 ms  |
| ONNXRuntime   | 10 ms  |
| TensorRT FP16 | 4.5 ms |
| TensorRT INT8 | 3 ms   |

但如果：

```
dynamic shape
+ inefficient NMS
```

可能变成：

```
TensorRT 12 ms
```

几乎没提升。

---

十一、真正的 TensorRT 工程能力

真正的部署工程师会做：

```
模型结构优化
ONNX图优化
plugin优化
memory pipeline优化
kernel profiling
```

而不仅仅是：

```
torch → onnx → trt
```

### 为什么 TensorRT Builder 有时候要跑几十秒甚至几分钟？

触及 **TensorRT 的核心设计思想**。很多人第一次 build engine 时都会惊讶：

```text
TensorRT build engine ...
building engine, please wait ...
```

有时候 **几十秒甚至几分钟**。

很多人以为：TensorRT只是在“转换模型”。其实完全不是。**TensorRT Builder 本质上是在做一次“编译 + 搜索优化”过程。**

---

一、TensorRT Builder 在干什么

Builder 的核心任务是：

```
为每一层找到 GPU 上最快的执行方式
```

这个过程叫：

```
tactic search
```

或者：

```
kernel auto-tuning
```

一个卷积层到底有多少实现方式，以一个卷积为例：Conv2D


GPU上可能有很多算法：

| 算法          | 特点       |
| ------------- | ---------- |
| Implicit GEMM | 通用       |
| Winograd      | 小卷积快   |
| FFT           | 大卷积快   |
| Direct        | 小尺寸稳定 |
| TensorCore    | FP16/INT8  |

每种算法又有不同：

```
tile size
block size
thread layout
memory strategy
```

组合起来可能是：组合起来可能是：

三、TensorRT 如何选择最快 kernel

Builder 会做：

```
真实 GPU benchmark
```

流程类似：

```
for layer in network:
    for tactic in candidate_kernels:
        run kernel
        measure latency
    choose fastest kernel
```

例如：

```
Conv layer
```

测试结果：

```
tactic1   0.52 ms
tactic2   0.41 ms
tactic3   0.33 ms
tactic4   0.45 ms
```

最终选择：

```
tactic3
```

并写入 engine。

---

四、为什么需要真实 benchmark

因为 GPU 性能非常依赖：

```
tensor shape
GPU architecture
memory layout
precision
```

同一个 kernel：

```
A100 快
Jetson Orin 可能慢
```

所以必须：

```
在当前 GPU 上测试
```

---

五、Builder 实际执行流程

TensorRT Builder 大致流程：

```
ONNX
 ↓
Parse network
 ↓
Graph optimization
 ↓
Layer fusion
 ↓
Kernel tactic search
 ↓
Memory planning
 ↓
Precision calibration
 ↓
Serialize engine
```

最耗时的是：

```
Kernel tactic search
```

---

六、为什么模型越大 build 越慢

因为每层都要搜索。

例如：

```
YOLOv5
```

大约：

```
300 layers
```

如果每层测试：

```
20 tactics
```

那就是：

```
6000 次 GPU benchmark
```

每次：

```
0.1~2 ms
```

累积起来就可能：

```
几十秒
```

---

七、workspace 对 build 时间影响很大

TensorRT 有一个重要参数：

```
max_workspace_size
```

例如：

```
1GB
```

workspace 越大：

```
可选 kernel 越多
```

Builder 会测试更多算法。

结果：

```
更慢 build
更快 inference
```

---

八、Dynamic Shape 会进一步放大搜索空间

如果模型支持：

```
dynamic batch
dynamic resolution
```

Builder 需要为多个 shape 搜索 kernel。

例如：

```
batch 1
batch 4
batch 8
```

每种 shape 都要：

```
重新搜索 tactics
```

所以 build 时间会成倍增加。

---

九、为什么 build 完后推理很快

因为 **所有搜索都已经完成**。

Runtime 只做：

```
load engine
allocate memory
launch kernels
```

完全不需要：

```
kernel selection
graph optimization
```

所以 runtime 非常快。

---

十、TensorRT Builder 本质是什么

从计算机体系结构角度看：

TensorRT Builder 是一个：

```
AI 编译器 + 自动性能搜索系统
```

类似：

| 系统     | 作用             |
| -------- | ---------------- |
| TVM      | AI编译器         |
| XLA      | TensorFlow编译器 |
| TensorRT | GPU推理编译器    |

它不是简单的：

```
模型转换工具
```

而是：

```
模型 → GPU程序
```

---

十一、工程实践中的经验

很多生产系统会：

```
离线 build engine
```

例如：

```
开发机 build engine
部署机只运行 runtime
```

因为：

```
build 太慢
runtime 很快
```

---

十二、为什么 Jetson 上 build 特别慢

原因：

```
GPU算力低
CPU弱
内存小
```

所以很多团队会：

```
PC build engine
复制到 Jetson
```

但前提是：

```
GPU架构一致
```

例如：

```
Orin build → Orin run
```

---

### **为什么 TensorRT 有时候 build 成功，但 runtime 会报错？**

在 **Jetson + TensorRT 部署**里非常常见。很多人都会遇到这种情况：

```text
TensorRT build 成功
↓
engine 保存
↓
部署到设备
↓
Runtime 报错
```

例如：

```
engine deserialization failed
invalid binding
plugin not found
CUDA error
```

很多人会困惑：**既然 build 成功了，为什么运行还会出错？**

实际上原因通常集中在 **6类问题**。

---

一、GPU 架构不一致（最常见）

TensorRT Engine 是 **针对特定 GPU 架构编译的**。

例如 GPU 架构：

| GPU           | Compute Capability |
| ------------- | ------------------ |
| RTX3090       | SM86               |
| A100          | SM80               |
| Jetson Orin   | SM87               |
| Jetson Xavier | SM72               |

Engine 中保存的是：

```
针对 SM87 编译的 kernel
```

如果你：

```
RTX3090 build engine
↓
Jetson Orin run
```

很可能报错：

```
engine deserialization failed
```

原因：

```
kernel 不兼容
```

正确方式

Engine 必须：

```
同一 GPU 架构 build
```

例如：

```
Orin build → Orin run
```

---

二、TensorRT 版本不一致

Engine 依赖 **TensorRT 版本 ABI**。

例如：

```
TensorRT 8.5 build
↓
TensorRT 8.2 runtime
```

可能报错：

```
engine deserialization failed
```

原因：

```
内部结构不同
```

一般要求：

```
build TRT version = runtime TRT version
```

---

三、Plugin 没加载

如果模型使用 plugin：

例如：

```
NMS plugin
ROIAlign
custom plugin
```

build 时 plugin 被序列化到 engine。

但是 runtime 必须：

```
加载 plugin library
```

否则会报错：

```
plugin not found
```

典型解决方法：

```cpp
initLibNvInferPlugins(logger, "");
```

或者：

```bash
LD_PRELOAD=libnvinfer_plugin.so
```

---

四、Dynamic Shape 没设置

如果模型是 dynamic shape：

runtime 必须设置输入尺寸。

例如：

```cpp
context->setBindingDimensions(inputIndex, dims)
```

如果没设置：

可能报错：

```
invalid binding dimensions
```

因为 TensorRT 不知道：

```
实际 tensor shape
```

---

五、Binding Index 错误

TensorRT 的输入输出是通过：

```
binding index
```

绑定的。

例如：

```
input = 0
output = 1
```

如果代码写错：

```
binding mismatch
```

就会出现：

```
invalid binding
```

常见错误是：

```
输入输出顺序搞错
```

---

六、GPU 内存不足

Jetson 上经常出现：

```
CUDA out of memory
```

因为：

```
workspace
activation memory
input buffer
```

全部要占 GPU 显存。

Jetson 的显存通常：

```
8GB / 16GB
```

如果 engine 很大：

```
加载失败
```

---

七、ONNX 与 Engine 不一致

有时候流程是：

```
model.onnx
↓
build engine
↓
修改 ONNX
↓
runtime 仍使用旧 engine
```

导致：

```
shape mismatch
```

---

八、一个真实 Jetson 例子

很多人会这么做：

```
PC RTX3090 build engine
↓
copy 到 Jetson Orin
↓
运行
```

结果：engine deserialization failed，原因：SM86 kernel，不能运行在 SM87


正确流程：Jetson build engine，或者：cross build 同架构

排查 Runtime 错误的标准步骤，工程中通常这么排查：

1 查看 TensorRT 版本

```bash
dpkg -l | grep TensorRT
```

2 查看 GPU 架构

```bash
deviceQuery
```

3 打开 TensorRT verbose

```cpp
ILogger::Severity::kVERBOSE
```

4 打印 binding

```cpp
engine->getBindingName(i)
```

5 查看 dynamic shape

```cpp
context->getBindingDimensions
```

部署工程师最重要的一条经验，**TensorRT Engine 不应该跨环境使用。**推荐做法：每个设备 build 自己的 engine。而不是：build once run everywhere，TensorRT 并不是这样设计的。

---

### **为什么很多 Jetson 系统 FPS 会突然掉到一半？**

这个问题在 **Jetson 实际工程系统里非常常见**。很多团队在田间测试或者机器人长时间运行时都会遇到：

```text
刚启动： 40 FPS
运行10分钟： 20 FPS
再过一会： 15 FPS
```

算法没有变，代码也没变，但 **系统突然变慢**，90% 的原因其实是：Jetson 热降频（Thermal Throttling）。

Jetson 的 CPU / GPU 都有温度保护机制。当温度超过阈值时：系统自动降低频率

例如：

| 状态  | GPU频率  |
| ----- | -------- |
| 正常  | 1100 MHz |
| 降频1 | 900 MHz  |
| 降频2 | 600 MHz  |

一旦降频：TensorRT 推理速度直接下降。Jetson 是 **嵌入式 SoC**：

特点：

- CPU + GPU + ISP 在同一芯片
- 散热空间小
- 功耗限制严格

例如 **Jetson Orin NX**：

| 参数         | 值     |
| ------------ | ------ |
| GPU          | Ampere |
| 最大功耗     | 25W    |
| 核心温度限制 | ~85°C |

如果视觉系统一直满载：

```text
GPU 100%
CPU 70%
```

温度会很快上升。

热降频在机器人系统里非常常见，例如农业机器人：

```
Camera
↓
TensorRT detection
↓
BEV/IPM
↓
控制决策
↓
EtherCAT通信
```

CPU + GPU 同时高负载。

再加上：

- 户外温度高
- 机箱散热差
- 风道不合理

很容易触发：thermal throttle。如何判断是不是热降频，Jetson 有一个非常好用的工具：tegrastats

运行：

```bash
sudo tegrastats
```

输出类似：

```
RAM 4100/8000MB
CPU [70%@1800, 65%@1800]
GPU 99%@1100
temp GPU 82C
```

如果出现：

```
GPU 600 MHz
```

或者：

```
temp GPU 90C
```

基本可以确认：

```
发生热降频
```

---

查看频率变化也可以查看 GPU 当前频率：

```bash
cat /sys/devices/17000000.ga10b/devfreq/17000000.ga10b/cur_freq
```

例如：

```
1109250000
```

表示：

```
1109 MHz
```

如果变成：

```
600 MHz
```

说明已经降频。

---

Jetson 默认功耗模式，Jetson 默认并不是最高性能模式。

查看当前模式：

```bash
sudo nvpmodel -q
```

常见模式：

| 模式 | 功耗   |
| ---- | ------ |
| 10W  | 低功耗 |
| 15W  | 默认   |
| 25W  | 高性能 |

如果不切换模式：

```
GPU频率被限制
```

---

开启最大性能模式，工程系统通常会这样设置：

```bash
sudo nvpmodel -m 0
sudo jetson_clocks
```

作用：

```
CPU频率锁定
GPU频率锁定
内存频率锁定
```

这样可以避免：

```
动态频率波动
```

---

散热设计非常关键，很多系统 FPS 不稳定的原因其实是：

```
散热不够
```

常见解决方案：

1 加大散热片

工业系统通常使用：

```
大尺寸铝散热器
```

---

2 主动风扇

比被动散热稳定很多。

---

3 风道设计

保证：

```
进风 → 散热片 → 出风
```

---

4 外壳散热

很多机器人会：

```
Jetson 散热器连接机箱
```

机箱本身当散热器。

---

九、农业机器人实际案例

很多农业机器人系统：

刚启动：

```
TensorRT 35 FPS
```

10分钟后：

```
TensorRT 20 FPS
```

原因：

```
GPU 1100 MHz → 600 MHz
```

解决后：

```
稳定 35 FPS
```

---

十、工程上一个非常重要的习惯

所有 Jetson 系统上线前都应该监控：

```
temperature
GPU frequency
CPU frequency
power
```

常用工具：

```
tegrastats
jtop
```

`jtop` 非常直观：

```bash
sudo pip install jetson-stats
jtop
```

可以看到：

- GPU使用率
- 温度
- 频率
- 功耗

如果 Jetson 系统：

```
运行一段时间后 FPS 掉
```

优先检查：

```
thermal throttling
```

而不是先怀疑：

```
算法问题
```

---

### 为什么很多 Jetson 视觉系统 GPU 只有 40% 利用率？

这个问题在 **Jetson + TensorRT 视觉系统**里其实非常典型。很多人打开 `jtop` 或 `tegrastats` 时会看到：

```text
GPU usage: 40%
CPU usage: 90%
```

然后会困惑：GPU 明明还很空，为什么 FPS 上不去？

其实大多数情况下是 **CPU 在拖慢 GPU**，导致 GPU 一直在“等数据”。

---

一、GPU 推理其实非常快

例如在 Jetson Orin 上：

一个中等模型：

```
TensorRT inference ≈ 4 ms
```

理论上：

```
1 / 0.004 ≈ 250 FPS
```

但实际系统只有：

```
20 FPS
```

原因是 pipeline 中其他部分更慢。

---

二、典型视觉 pipeline

很多系统的结构是：

```
Camera
 ↓
CPU resize
 ↓
CPU normalize
 ↓
memcpy → GPU
 ↓
TensorRT inference
 ↓
GPU → CPU memcpy
 ↓
CPU NMS
 ↓
控制逻辑
```

时间分布可能是：

| 阶段              | 时间  |
| ----------------- | ----- |
| Preprocess (CPU)  | 10 ms |
| TensorRT          | 4 ms  |
| Postprocess (CPU) | 8 ms  |

GPU 实际只干了 **很少的工作**。

---

三、CPU 会成为瓶颈的几个典型环节

1 图像预处理

例如：

```
resize
color convert
normalize
padding
```

很多人直接用：

```
OpenCV CPU
```

例如：

```cpp
cv::resize()
```

如果是：

```
1920×1080 → 640×640
```

CPU 可能要：

```
6–10 ms
```

---

2 NMS（非极大值抑制）

检测模型常见：

```
YOLO
FasterRCNN
```

很多代码会在 CPU 做：

```
NMS
```

如果检测框多：

```
CPU NMS ≈ 5–10 ms
```

---

3 BEV / IPM 变换

你之前提到你在做：

```
IPM (Inverse Perspective Mapping)
warpPerspective
```

如果在 CPU：

```
1920×1080 warpPerspective
≈ 5 ms
```

---

4 数据拷贝

如果 pipeline 是：

```
CPU → GPU
GPU → CPU
```

每帧可能：

```
2 次 memcpy
```

也会占几毫秒。

---

四、GPU 为什么会闲着

GPU 推理流程是：

```
等待输入数据
↓
执行 kernel
↓
等待 CPU postprocess
↓
等待下一帧
```

GPU真正工作时间：

```
4 ms
```

但 CPU pipeline：

```
20 ms
```

所以 GPU 利用率只有：

```
4 / 20 ≈ 20%
```

---

五、正确的工程做法

核心原则：

```
让 GPU 负责所有视觉计算
```

而不是：

```
CPU + GPU 混合
```

---

六、常见优化方法

1 GPU 预处理

把：

```
resize
normalize
color convert
```

放到 GPU。

例如：

```
CUDA kernel
NPP
VPI
```

Jetson 上 NVIDIA 推荐：

```
VPI (Vision Programming Interface)
```

---

2 GPU NMS

TensorRT plugin：

```
BatchedNMS_TRT
EfficientNMS_TRT
```

这样：

```
NMS 在 GPU 上完成
```

避免 CPU postprocess。

---

3 GPU BEV / warp

把：

```
cv::warpPerspective
```

换成：

```
CUDA warp
```

或者：

```
VPI warp
```

速度会明显提升。

---

4 减少 CPU↔GPU memcpy

尽量做到：

```
Camera → GPU
```

而不是：

```
Camera → CPU → GPU
```

Jetson 上常见方法：

```
NVMM buffer
DMA buffer
zero-copy
```

---

七、一个真实系统优化案例

某机器人视觉系统：

原 pipeline：

```
CPU resize
CPU normalize
TensorRT
CPU NMS
```

时间：

| 阶段           | 时间 |
| -------------- | ---- |
| CPU preprocess | 9 ms |
| TensorRT       | 4 ms |
| CPU NMS        | 7 ms |

总：

```
20 ms → 50 FPS 上限
```

优化后：

```
GPU preprocess
TensorRT
GPU NMS
```

时间：

| 阶段           | 时间 |
| -------------- | ---- |
| GPU preprocess | 1 ms |
| TensorRT       | 4 ms |
| GPU NMS        | 1 ms |

总：

```
6 ms → 160 FPS
```

---

八、农业机器人视觉系统建议架构

对于像你这种：

```
苗带识别
检测
IPM
导航
```

推荐 pipeline：

```
Camera
 ↓
GPU preprocess
 ↓
TensorRT inference
 ↓
GPU NMS
 ↓
GPU BEV/IPM
 ↓
CPU 决策
```

这样 CPU 只负责：

```
控制逻辑
通信
```

系统会非常稳定。

---

九、一个经验判断方法

如果你看到：

```
GPU usage < 60%
CPU usage > 80%
```

基本可以判断：

```
CPU bottleneck
```

而不是：

```
模型太慢
```

---

十、总结一句话

很多 Jetson 系统 FPS 不高的真正原因是：

```
CPU 在拖慢 GPU
```

而不是：

```
TensorRT 不够快
```

---

### **为什么 **ONNX **模型**可以**成功**导出，**但 **TensorRT **构**建 **engine **时**却**失败？

很多人第一次遇到都会觉得奇怪，因为流程是：

```
PyTorch → ONNX → TensorRT
```

既然 ONNX 已经成功生成了，为什么 TensorRT 还会报错？

原因在于：**ONNX 和 TensorRT 的角色不同。**

---

1 ONNX 只是一个“中间表示”

ONNX 的定位是：

```
模型交换格式
```

类似于：

```
深度学习界的 IR (Intermediate Representation)
```

ONNX 只做两件事：

```
描述计算图
定义算子
```

例如一个 ONNX graph：

```
Conv
BatchNorm
Relu
Add
Reshape
MatMul
```

它只是：

```
一种模型描述语言
```

并不保证：

```
推理框架能执行
```

---

2 TensorRT 必须真的执行这些算子

TensorRT 在解析 ONNX 时：

```
ONNX Parser
      ↓
构建 TensorRT network
      ↓
寻找 kernel
      ↓
生成 engine
```

如果 TensorRT 发现：

```
某个算子没有实现
```

就会报错。

例如：

```
Unsupported operator: grid_sample
```

---

3 ONNX 支持的算子远多于 TensorRT

ONNX 的 operator set 非常大，例如：

```
Conv
Add
Reshape
Gather
Scatter
GridSample
NonZero
TopK
Range
CumSum
```

而 TensorRT 支持的只有一部分：

```
Conv
Pooling
Activation
Elementwise
GEMM
Reduce
Concat
```

所以：

```
ONNX能导出
≠ TensorRT能执行
```

---

4 一个真实例子

例如 PyTorch 模型里：

```python
x = torch.arange(0, n)
```

ONNX 会导出：

```
Range operator
```

但 TensorRT 不支持：

```
Range
```

于是构建 engine 时就失败。

---

5 动态 shape 也可能导致失败

ONNX 支持非常复杂的：

```
dynamic shape
```

例如：

```
batch size 不固定
sequence length 不固定
```

但 TensorRT 有限制。

例如：

```
某些算子必须静态 shape
```

否则会报错。

---

6 有些 ONNX 算子 TensorRT 解析不了

例如：

```
GatherND
ScatterND
NonZero
GridSample
```

这些算子：

```
需要复杂 memory indexing
```

TensorRT 没实现。

---

7 ONNX exporter 有时会生成复杂 graph

有些 PyTorch 操作会被导出为：

```
很多基础算子组合
```

例如：

```
LayerNorm
```

可能变成：

```
ReduceMean
Sub
Pow
ReduceMean
Add
Sqrt
Div
Mul
Add
```

TensorRT 可能解析失败。

---

8 ONNX version 也可能导致问题

ONNX 有：

```
opset 9
opset 11
opset 13
opset 17
```

不同 opset：

```
算子定义不同
```

TensorRT 只支持某些版本。

---

9 一个典型错误流程

```
PyTorch 模型
    ↓
torch.onnx.export
    ↓
生成 onnx
    ↓
TensorRT parser
    ↓
报错 unsupported operator
```

这在部署里  **非常常见** 。

---

10 常见解决方案

工程上通常有几种解决方式：

① 修改模型结构

避免使用不支持算子。

---

② ONNX graph surgery

修改 ONNX graph：

```
删除节点
替换节点
```

常用工具：

```
onnx-graphsurgeon
polygraphy
```

---

③ 写 TensorRT plugin

实现自定义算子。

---

④ 使用 ONNXRuntime

如果 TensorRT 不支持：

```
退回 ONNXRuntime
```

但速度通常慢一些。

---

11 实际部署经验

很多团队在设计模型时就会考虑：

```
TensorRT friendly architecture
```

例如：

```
Conv
BN
ReLU
Add
Concat
Reshape
```

这些算子：

```
100% 支持
```

---

12 总结一句话

ONNX 能导出但 TensorRT 构建失败的原因：

```
ONNX 是模型描述格式
TensorRT 是执行框架
```

ONNX 可以描述很多算子：

```
但 TensorRT 不一定实现
```

---

### 大模型推理很多时候是 memory bound，而不是 compute bound？

GPU 这么多 TFLOPS，为什么推理还是很慢？

关键原因是：**很多深度学习计算是 memory-bound（受内存带宽限制），而不是 compute-bound（受算力限制）**。

---

1 Compute-bound vs Memory-bound

在 GPU 计算中，性能瓶颈通常来自两种资源：

| 类型                    | 含义                         |
| ----------------------- | ---------------------------- |
| **Compute-bound** | 计算能力不足（算力瓶颈）     |
| **Memory-bound**  | 内存带宽不足（数据读取瓶颈） |

简单理解：

```
Compute-bound → GPU算不过来
Memory-bound  → GPU在等数据
```

---

2 GPU 的算力 vs 内存带宽

现代 GPU 的算力非常高，例如（大致数量级）：

| GPU  | FP16算力     | 显存带宽  |
| ---- | ------------ | --------- |
| A100 | ~312 TFLOPS  | ~1.6 TB/s |
| H100 | ~1000 TFLOPS | ~3 TB/s   |

注意：

```
算力增长远快于内存带宽
```

所以很多算法变成：

```
GPU在等数据
```

而不是：

```
GPU在算
```

---

3 一个简单例子

假设计算：

```
y = a + b
```

计算量：

```
1 FLOP
```

但需要：

```
读a
读b
写y
```

需要  **3 次 memory access** 。

如果 memory 很慢：

```
GPU大部分时间在等数据
```

---

4 Transformer 为什么常常 memory-bound

Transformer 的很多操作属于：

```
elementwise operation
```

例如：

```
LayerNorm
Add
ReLU
Softmax
```

这些算子特点：

```
计算量少
数据量大
```

例如：

```
softmax
```

需要：

```
读tensor
算exp
写tensor
```

几乎所有时间都在  **读写显存** 。

---

5 Attention 的 memory 问题

传统 attention：

```
QK^T
softmax
softmax × V
```

中间会产生：

```
N × N attention matrix
```

如果：

```
N = 4096
```

矩阵大小：

```
4096² ≈ 16M
```

需要：

```
写入显存
再读取
```

大量 memory IO。

---

6 GPU 内存层次

GPU 内存有多个层级：

```
register        (最快)
shared memory
L2 cache
global memory   (最慢)
```

global memory（显存）延迟很高。

很多算子性能瓶颈就在：

```
global memory
```

---

7 FlashAttention 为什么快

FlashAttention 的关键思想：

```
减少 global memory 访问
```

传统 attention：

```
QK^T → 写显存
softmax → 写显存
```

FlashAttention：

```
block计算
shared memory
不写N×N矩阵
```

因此：

```
IO减少
速度提升
```

---

8 Transformer 推理中的 memory 瓶颈

LLM 推理的主要瓶颈其实是：

```
KV cache 读取
```

例如：

```
seq_len = 4096
hidden = 4096
layers = 32
```

每一步 attention 都要读取：

```
4096 × hidden
```

KV cache。

计算量不算特别大，但：

```
读取数据巨大
```

所以：

```
memory bound
```

---

9 为什么很多算子优化关注 memory

很多优化其实是在减少 IO：

例如：

| 技术           | 作用                     |
| -------------- | ------------------------ |
| FlashAttention | 减少 attention matrix IO |
| Kernel fusion  | 减少中间tensor写入       |
| TensorRT       | 减少kernel数量           |
| PagedAttention | 优化KV cache访问         |

这些优化：

```
减少 memory access
```

而不是：

```
减少计算量
```

---

10 一个重要公式：Arithmetic Intensity

衡量算子是否 memory-bound 的指标：

```
Arithmetic Intensity
```

定义：

```
FLOPs / Memory Access
```

如果：

```
计算多
数据少
```

→ compute-bound

如果：

```
计算少
数据多
```

→ memory-bound

Transformer 很多算子属于后者。

---

11 一个直观例子

GPU 可以：

```
1秒计算 1000亿次
```

但显存读取只能：

```
1秒读取 1亿数据
```

如果算法需要：

```
读100亿数据
```

GPU 就会：

```
等待数据
```

---

12 总结

很多 AI 推理系统的瓶颈其实不是算力，而是：

```
memory bandwidth
```

所以现代优化重点是：

```
减少显存访问
算子融合
IO-aware algorithm
```

FlashAttention、vLLM、TensorRT 都是在解决这个问题。

### 为什么小模型在 GPU 上反而跑不快？

**很多做模型部署的人突然顿悟的知识点** ：理解这个之后，你会彻底明白：**什么时候 GPU 其实不适合跑模型。**

核心原因有三个：

```
1 kernel launch latency
2 GPU 并行度利用不足（occupancy）
3 数据传输开销
```

1 GPU 的设计目标

GPU 是为 **大规模并行计算**设计的。

一个 GPU 可能有：

```
几千个 CUDA core
```

例如：

| GPU         | CUDA core |
| ----------- | --------- |
| RTX 3090    | 10496     |
| A100        | 6912      |
| Jetson Orin | ~2000     |

这些核心只有在：

```
大量数据并行
```

时才有意义。

---

2 小模型的问题：并行度不足

假设一个模型只有：

```
64 × 64 matrix multiply
```

那么：

```
4096 个元素
```

GPU 的几千个核心其实用不满。

示意：

```
GPU core: ██████████████████████
实际使用: ███
```

大部分核心：

```
空闲
```

所以性能没有发挥出来。

---

3 Kernel launch latency

每次 GPU 计算都需要：

```
CPU → GPU 启动 kernel
```

这个启动开销通常是：

```
3 ~ 10 微秒
```

如果模型很小：

```
计算时间 < 启动时间
```

例如：

```
kernel launch: 5 μs
实际计算: 2 μs
```

那么：

```
大部分时间在启动 kernel
```

---

4 小模型通常算子很多

一个简单网络：

```
Conv
BN
ReLU
Conv
BN
ReLU
```

可能对应：

```
6 个 kernel
```

如果每个 kernel：

```
5 μs 启动
```

总启动时间：

```
30 μs
```

但实际计算可能只有：

```
10 μs
```

GPU效率就很低。

---

5 CPU 的优势

CPU 的特点：

```
低延迟
```

虽然并行度不高，但：

```
函数调用开销小
缓存效率高
```

所以对于：

```
小模型
小batch
```

CPU 反而更快。

---

6 数据传输问题

如果数据在 CPU：

```python
x = x.cuda()
```

需要：

```
PCIe / NVLink 传输
```

例如：

```
10~100 μs
```

如果模型计算只需要：

```
20 μs
```

那：

```
传输时间 > 计算时间
```

GPU反而慢。

---

7 GPU 最适合什么场景

GPU 最适合：

```
大模型
大 batch
大矩阵
```

例如：

```
Transformer
CNN
LLM
```

因为：

```
并行度高
计算量大
```

---

8 一个典型例子

假设：

```
模型A：ResNet50
```

batch=1：

```
GPU：10 ms
CPU：35 ms
```

GPU更快。

---

如果模型很小：

```
模型B：2层MLP
```

batch=1：

```
GPU：1 ms
CPU：0.4 ms
```

CPU更快。

---

9 Jetson 上更明显

Jetson 的 GPU：

```
算力有限
```

而 CPU：

```
延迟较低
```

如果模型很小：

```
CPU可能更合适
```

很多嵌入式系统都会：

```
小模型 → CPU
大模型 → GPU
```

---

10 TensorRT 为什么能改善这个问题

TensorRT 的优化包括：

```
kernel fusion
减少 kernel 数量
减少 launch latency
```

例如：

```
Conv + BN + ReLU
```

变成：

```
一个 kernel
```

这样：

```
launch 次数减少
```

小模型性能会好很多。

---

11 一个经验总结

什么时候 GPU 不适合：

```
模型很小
batch 很小
算子很多
```

什么时候 GPU 非常适合：

```
大模型
大 batch
大矩阵运算
```

---

12 一句话总结

GPU 的特点是：

```
吞吐量高
延迟高
```

CPU 的特点是：

```
吞吐量低
延迟低
```

所以：

```
小任务 → CPU
大任务 → GPU
```

### **为什么深度学习推理几乎全部都是 FP16 / INT8，而很少使用 FP32？**

这个问题和 **GPU 架构 + 推理优化**关系非常深。很多人在做部署时都会看到：

```text
FP32
FP16
INT8
```

而几乎所有推理系统都会优先使用  **FP16 或 INT8** ，很少用 FP32。原因主要来自  **三个方面** ：

```text
1 GPU Tensor Core 设计
2 内存带宽压力
3 数值精度需求其实没那么高
```

1 GPU 的 Tensor Core 是为低精度设计的

现代 GPU（Volta、Turing、Ampere、Hopper）都有  **Tensor Core** 。

Tensor Core 专门用于矩阵乘：

```text
A × B = C
```

但它们在不同精度下性能差别很大。

例如 A100（大致量级）：

| 精度 | 算力        |
| ---- | ----------- |
| FP32 | ~19 TFLOPS  |
| FP16 | ~312 TFLOPS |
| INT8 | ~624 TOPS   |

可以看到：

```text
FP16 ≈ FP32 的 10~16 倍
INT8 更高
```

所以如果用 FP32：

```text
很多 Tensor Core 用不上
```

性能会下降。

---

2 内存带宽压力

之前我们讲过：

```text
很多 AI 推理是 memory-bound
```

如果使用：

```text
FP32
```

每个数：

```text
4 bytes
```

而：

```text
FP16 → 2 bytes
INT8 → 1 byte
```

所以数据量：

| 精度 | 数据大小 |
| ---- | -------- |
| FP32 | 1×      |
| FP16 | 0.5×    |
| INT8 | 0.25×   |

这意味着：

```text
显存读取减少
```

从而：

```text
推理更快
```

---

3 模型其实不需要那么高精度

深度学习模型通常对数值误差比较  **鲁棒** 。

例如：

```text
ReLU
Softmax
Attention
```

这些计算对精度误差不敏感。

很多实验表明：

```text
FP32 → FP16
```

准确率几乎不变。

例如：

```text
ResNet50
FP32 accuracy: 76.1%
FP16 accuracy: 76.0%
```

差异非常小。

---

4 INT8 量化

INT8 进一步降低精度：

```text
8 bit
```

但需要：

```text
量化 (quantization)
```

例如：

```
float → int8
scale factor
```

TensorRT 在构建 engine 时会：

```text
INT8 calibration
```

来确定 scale。

---

5 Jetson 上 INT8 的意义

Jetson GPU / DLA 对 INT8 特别友好。

例如：

```
Jetson Orin
INT8 TOPS >> FP32
```

所以嵌入式部署通常：

```text
INT8 优先
```

可以获得：

```text
2× ~ 4× 加速
```

---

6 TensorRT 推理精度选择

TensorRT engine 通常会自动选择：

```
FP16
INT8
```

构建 engine 时可以指定：

```text
--fp16
--int8
```

如果 GPU 支持：

```text
Tensor Core
```

TensorRT 会优先使用。

---

7 什么时候仍然使用 FP32

少数情况下：

```text
数值非常敏感
```

例如：

```
某些科学计算
极深网络
训练阶段
```

但推理阶段：

```text
很少需要 FP32
```

---

8 推理精度的实际选择

常见策略：

| 场景       | 精度        |
| ---------- | ----------- |
| 训练       | FP32 / FP16 |
| 服务器推理 | FP16        |
| 边缘设备   | INT8        |

假设模型有：1GB 参数

使用：

```
FP32 → 1GB
FP16 → 0.5GB
INT8 → 0.25GB
```

不仅：显存减少  而且：读取更快  所以推理速度会提高。

深度学习推理使用 FP16 / INT8 的原因：1 GPU Tensor Core 对低精度优化  2 减少显存带宽压力    3 模型对数值误差不敏感

所以现代部署几乎都会：FP16 或 INT8而不是 FP32。

### **为什么 TensorRT 推理**前**一定**要分配 GPU **Buffer**

  **GPU 推理优化里一个非常核心的点** 。很多人在做 **TensorRT / CUDA 推理加速**时，性能瓶颈就卡在这里。

在 CUDA 中，最常见的代码是：

```python
err, d_input = cudart.cudaMalloc(input_batch.nbytes)
err, d_output = cudart.cudaMalloc(output.nbytes)
```

很多人第一反应：GPU 内存不是很快吗？为什么还要提前分配？

其实原因是：**`cudaMalloc()` 本身是一个非常慢的操作。**

`cudaMalloc()` 做的事情远不只是：申请一块内存

它实际上包含多个步骤：

1️⃣ GPU Driver 调用

当程序调用：

```cpp
cudaMalloc()
```

流程：

```
Python / C++
      ↓
CUDA Runtime
      ↓
CUDA Driver
      ↓
GPU memory manager
```

涉及：

* CPU ↔ GPU driver通信
* kernel mode 切换
* 内存管理表更新

这些都会带来开销。

2️⃣ GPU 页表管理（GPU Page Table）

现代 GPU 也有  **虚拟内存系统** ：

```
Virtual Address
       ↓
GPU Page Table
       ↓
Physical VRAM
```

`cudaMalloc()`需要：

* 创建 GPU 虚拟地址
* 更新 GPU 页表
* 注册 memory mapping

3️⃣ 内存碎片管理

GPU Driver 需要：寻找连续内存、合并碎片、更新 allocator

类似：malloc / free     但 GPU 内存管理更复杂。

---

典型测试：

```cpp
cudaMalloc(100MB)
```

时间可能是：

```
10 μs
100 μs
甚至 1 ms
```

如果你在推理循环里这样写：

```python
for frame in video:
    cudaMalloc()
    inference()
    cudaFree()
```

性能会崩。

TensorRT 的典型结构：

```
初始化阶段
    ↓
分配 GPU buffer
    ↓
创建 execution context
    ↓
推理循环
```

代码通常是：

```python
# 初始化
cudaMalloc(input)
cudaMalloc(output)

while True:
    cudaMemcpyAsync()
    context.execute_async_v3()
```

推理循环里  **绝对不会再 malloc** 。

GPU 最推荐的模式

专业 CUDA 工程师都用：Memory Pool

思路：

```
程序启动
      ↓
申请大块 GPU memory
      ↓
自己管理子分配
```

例如：

```
1GB buffer
 ├─ input
 ├─ output
 ├─ intermediate tensor
 └─ workspace
```

这样：0 次 cudaMalloc    推理速度最稳定。

TensorRT engine 在 build 时会计算：最大 workspace

例如：workspace = 256MB

推理时：所有 layer 共享 workspace

避免频繁分配。

PyTorch 使用：CUDA caching allocator

第一次：cudaMalloc

之后：reuse memory

类似：GPU memory pool

所以：torch.cuda.empty_cache()     只是把缓存还给 driver。

真正的推理 pipeline：

```
CPU RAM
   ↓
pinned memory
   ↓
cudaMemcpyAsync
   ↓
GPU global memory
   ↓
TensorRT kernel
   ↓
GPU output buffer
   ↓
cudaMemcpyAsync
   ↓
CPU RAM
```

关键 buffer：

```
input buffer
output buffer
workspace
binding buffer
```

真实工程中一个常见错误

很多人写代码：

```python
def infer(img):
    d_input = cudaMalloc(...)
    d_output = cudaMalloc(...)

    cudaMemcpy(...)
    context.execute_v2()

    cudaFree(...)
```

这种写法：

```
性能下降 5-20 倍
```

正确写法：

```
程序初始化
    cudaMalloc

推理循环
    reuse buffer
```

DeepStream 很快，NVIDIA DeepStream 做了：Zero-copy pipeline

视频 pipeline：

```
Camera
 ↓
NVMM buffer
 ↓
Decoder
 ↓
TensorRT
 ↓
Tracker
 ↓
Display
```

所有模块：共享 GPU buffer       几乎没有：CPU copy

AI 推理优化的第一原则：避免 runtime memory allocation    也就是：不要在推理循环里 cudaMalloc

一个很多人不知道的 TensorRT 事实  在 TensorRT 中：Engine = GPU program        里面已经包含：

```
kernel
memory layout
layer fusion
execution plan
```

所以加载 engine 后：几乎不需要再做 GPU graph 构建

这就是为什么：TensorRT inference 非常快

### 为什么 GPU 的 `cudaMemcpy` 有时比计算还慢？

**AI**部署 / **CUDA / **TensorRT **优**化**里**最**关键**的**瓶颈**之一**** **。**很多**系统**推理**慢，**并不**是**因为  **GPU**算**力**不够**** **，**而是**卡**在：**CPU ↔ **GPU **数据**传输（`cudaMemcpy`）

很多时候：

```text
GPU计算：0.5 ms
数据拷贝：3 ms
```

也就是说  **拷贝比计算还慢** 。

CPU 和 GPU 是两个完全独立的内存系统，计算机结构是这样的：

```
CPU
 │
 │  (DDR RAM)
 │
System Memory
 │
 │   PCIe Bus
 │
GPU
 │
 │ (VRAM / GDDR)
 │
GPU Memory
```

关键点：**CPU 内存 和 GPU 显存不是同一块内存。**

所以如果你要推理：

```
image → GPU → inference → result → CPU
```

必须经历：

```
CPU RAM → GPU VRAM
GPU VRAM → CPU RAM
```

这就是：

```cpp
cudaMemcpy()
```

PCIe 带宽是瓶颈   CPU ↔ GPU 传输走的是：PCIe

典型带宽：

| 接口         | 带宽     |
| ------------ | -------- |
| PCIe 3.0 x16 | ~16 GB/s |
| PCIe 4.0 x16 | ~32 GB/s |
| PCIe 5.0 x16 | ~64 GB/s |

看起来很快，但问题是：

**GPU显存带宽远远更高**

例如：

| 设备         | 带宽       |
| ------------ | ---------- |
| RTX4090 VRAM | ~1000 GB/s |
| Jetson Orin  | ~200 GB/s  |

所以：GPU内部计算速度 >> CPU-GPU拷贝速度

为什么 `cudaMemcpy` 还更慢  因为不仅仅是带宽问题，还涉及：

1 CPU Memory 不是连续物理内存

普通 RAM 是：virtual memory，而 GPU DMA 需要：physical contiguous memory，所以 CUDA driver 需要：page lock、page table mapping增加额外成本。

**Pinned Memory（页锁定内存）**  为了提高传输速度，CUDA提供：`cudaMallocHost()`  也叫：`Pinned Memory`  `Page-locked memory`

特点：不能被操作系统换页，这样 GPU 可以直接：DMA 访问，而不用：CPU copy → staging buffer，速度会提升  **2~3倍** 。

**很多**人**以为：CPU 把数据复制到 GPU，其实**不是。**真正**搬**数据**的是：DMA Engine（Direct Memory Access）。结构是：
```
CPU RAM  ----PCIe----  GPU VRAM
           ↑
         DMA
```
DMA 是 GPU 里的一个硬件模块，可以：直接从 RAM 读取数据，而不需要 CPU 一点一点复制。
DMA 有一个硬性要求：必须知道数据的物理地址，也就是：Physical Address，但问题来了。普通内存是虚拟内存（Virtual Memory），当你在程序里申请：a = np.zeros((1000,1000))CPU看到的是：虚拟地址  例如：0x7ff81234abcd  但实际物理内存可能是：
page1 → 0x123000
page2 → 0x8f4000
page3 → 0x5a2000
也就是：内存被分页管理  所以：虚拟地址是连续的，物理地址可能是离散的。DMA 无法处理分页虚拟内存。DMA 不理解：虚拟地址 DMA 只认识：物理地址  所以如果 GPU 要读取普通 RAM：驱动必须先做一件事：把数据复制到一块连续的物理内存。流程变成：
```
普通 RAM
   ↓
CPU copy
   ↓
Staging Buffer（连续物理内存）
   ↓
DMA
   ↓
GPU
```
也就是：两次拷贝，示意：CPU RAM → staging → GPU VRAM。
Pinned Memory （页锁定内存）的作用通过：cudaMallocHost()CUDA 告诉操作系统：这块内存不能换页，必须固定在物理内存，锁定这些物理页，于是：虚拟地址 ↔ 物理地址。保持稳定。

Pinned Memory 的好处：因为物理地址固定：GPU DMA 可以：直接读取 RAM，流程变成：
```
Pinned RAM
   ↓
DMA
   ↓
GPU VRAM
```
只需要：一次传输，而不是：CPU copy + DMA。

流程对比，普通内存

```
CPU RAM  
   ↓  
CPU copy  
   ↓  
Staging buffer  
   ↓  
DMA  
   ↓  
GPU
```

两次复制。

Pinned Memory

```
Pinned RAM  
   ↓  
DMA  
   ↓  
GPU
```

一次复制。
速度能提升 2~3 倍，而且：DMA 是硬件传输，速度非常高。

|内存类型|带宽|
|---|---|
|普通 RAM|6 GB/s|
|Pinned RAM|12 GB/s|

示例：

```cpp
float* input;
cudaMallocHost(&input, size);
```

普通内存 vs Pinned Memory

| 类型       | 路径                  |
| ---------- | --------------------- |
| 普通RAM    | RAM → staging → GPU |
| Pinned RAM | RAM → GPU            |

也就是：少一次拷贝

AI 推理必须用 Pinned Memory，PCIe带宽利用率最高


为什么 Jetson 没这个问题？Jetson 是：SoC (System on Chip)

结构是：

```
CPU
 │
 │
Unified Memory
 │
 │
GPU
```

CPU 和 GPU：共享内存，所以：zero-copy。这就是为什么 Jetson 推理 pipeline 很高效。

DeepStream 为什么快？   DeepStream pipeline：

```
Camera
 ↓
NVMM buffer
 ↓
Decoder
 ↓
TensorRT
 ↓
Tracker
 ↓
Display
```

关键点：所有模块共享 GPU buffer，没有：CPU ↔ GPU copy，这就是： zero-copy pipeline

AI推理的真正瓶颈   很多真实项目：

```
GPU inference     1 ms
CPU preprocess    4 ms
memcpy            3 ms
```

最终：总延迟 = 8 ms ，GPU只占：12%

真正的优化方向  AI部署优化通常是：

1 减少 memcpy ：例如：preprocess → GPU   而不是 CPU。

2 使用异步拷贝：cudaMemcpyAsync，结合：CUDA stream，实现： 计算 + 传输 overlap

3 使用 pinned memory  提高 DMA 速度。

4 使用 zero-copy pipeline  例如：DeepStream，GStreamer + CUDA

TensorRT 最推荐的 pipeline  ，真正高性能推理 pipeline：

```
Camera
 ↓
GPU decode
 ↓
GPU preprocess
 ↓
TensorRT inference
 ↓
GPU postprocess
 ↓
Display
```

CPU只负责：调度  而不是：计算

一个真实案例   YOLOv5 推理：

普通 pipeline：

```
CPU preprocess
CPU → GPU memcpy
GPU inference
GPU → CPU memcpy
CPU NMS
```

延迟：

```
15 ms
```

优化 pipeline：

```
GPU preprocess
GPU inference
GPU NMS
```

延迟：5 ms   性能提升：3x

AI部署中：**最大瓶颈往往不是 GPU 算力，而是数据移动。**

核心原则： 减少数据移动
