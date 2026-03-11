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
| ONNX Parser  | ONNX → TensorRT  |
| UFF Parser   | TensorFlow旧格式 |
| Caffe Parser | Caffe模型        |

例如：

```python
parser = trt.OnnxParser(network, logger)
parser.parse(model)
```

------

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

------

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
| unsupported layer    | ✔            |
| NMS                  | ✔            |
| dynamic shape plugin | ✔            |
| custom layer         | ✔            |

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

------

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

------

### Plugins（插件）【开源】

Plugin 用来解决：

**TensorRT 不支持的算子**

例如：

| 算子       | 是否需要plugin |
| ---------- | -------------- |
| NMS        | ✔              |
| ROIAlign   | ✔              |
| DeformConv | ✔              |
| GroupNorm  | ✔              |

例如 YOLO：

```
BatchedNMS_TRT
```

Plugin 实际上是：

```
C++ + CUDA kernel
```

### Network Definition

这是 TensorRT 内部的：

```
计算图
```

类似：

```
PyTorch graph
```

结构类似：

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

------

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

------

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

------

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

------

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

------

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

------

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

这是 **TensorRT 提速最大的原因之一**。

普通框架执行方式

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

二、Pinned Memory（锁页内存）

如果必须 CPU ↔ GPU 传输，应该使用：

```
Pinned memory
```

普通内存：

```
malloc
```

问题：

```
需要额外拷贝到 pinned buffer
```

而 pinned memory：

```
cudaHostAlloc()
```

优点：

```
DMA 直接传输
速度更快
```

示例：

```cpp
cudaHostAlloc(&host_buffer, size, cudaHostAllocDefault);
```

这样：

```
memcpy H2D 更快
```

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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
5.  CUDA memory

高级能力

1. TensorRT OSS编译
2.  custom plugin

3. INT8 calibration
4.  pipeline优化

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

2 减少 optimization profile

例如：

```
profile1 batch1
profile2 batch8
profile3 batch16
```

每个 profile 都增加 Engine。

------

3 减少 tactic sources

TensorRT 有：

```
cuBLAS
cuDNN
TensorRT kernels
```

限制来源可以减小 Engine。

------

4 使用 FP16 而不是 INT8

INT8 Engine 往往更大。

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

八、真实工程中最常见的原因

在实际部署里，我见过最多的是：

| 问题              | 占比 |
| ----------------- | ---- |
| dynamic shape     | 40%  |
| plugin效率低      | 20%  |
| fusion失败        | 15%  |
| kernel tactic     | 15%  |
| memory bottleneck | 10%  |

------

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

------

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

------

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

------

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

------

二、一个卷积层到底有多少实现方式

以一个卷积为例：

```
Conv2D
```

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

组合起来可能是：

```
几十到上百种 kernel
```

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

八、一个真实 Jetson 例子

很多人会这么做：

```
PC RTX3090 build engine
↓
copy 到 Jetson Orin
↓
运行
```

结果：

```
engine deserialization failed
```

原因：

```
SM86 kernel
不能运行在 SM87
```

正确流程：

```
Jetson build engine
```

或者：

```
cross build 同架构
```

------

九、排查 Runtime 错误的标准步骤

工程中通常这么排查：

1 查看 TensorRT 版本

```bash
dpkg -l | grep TensorRT
```

------

2 查看 GPU 架构

```bash
deviceQuery
```

------

3 打开 TensorRT verbose

```cpp
ILogger::Severity::kVERBOSE
```

------

4 打印 binding

```cpp
engine->getBindingName(i)
```

------

5 查看 dynamic shape

```cpp
context->getBindingDimensions
```

------

十、部署工程师最重要的一条经验

**TensorRT Engine 不应该跨环境使用。**

推荐做法：

```
每个设备 build 自己的 engine
```

而不是：

```
build once run everywhere
```

TensorRT 并不是这样设计的。

------

### **为什么很多 Jetson 系统 FPS 会突然掉到一半？**

这个问题在 **Jetson 实际工程系统里非常常见**。很多团队在田间测试或者机器人长时间运行时都会遇到：

```text
刚启动： 40 FPS
运行10分钟： 20 FPS
再过一会： 15 FPS
```

算法没有变，代码也没变，但 **系统突然变慢**。
90% 的原因其实是：

```text
Jetson 热降频（Thermal Throttling）
```

------

一、什么是热降频

Jetson 的 CPU / GPU 都有温度保护机制。

当温度超过阈值时：

```text
系统自动降低频率
```

例如：

| 状态  | GPU频率  |
| ----- | -------- |
| 正常  | 1100 MHz |
| 降频1 | 900 MHz  |
| 降频2 | 600 MHz  |

一旦降频：

```text
TensorRT 推理速度直接下降
```

------

二、为什么 Jetson 特别容易热降频

Jetson 是 **嵌入式 SoC**：

特点：

- CPU + GPU + ISP 在同一芯片
- 散热空间小
- 功耗限制严格

例如 **Jetson Orin NX**：

| 参数         | 值     |
| ------------ | ------ |
| GPU          | Ampere |
| 最大功耗     | 25W    |
| 核心温度限制 | ~85°C  |

如果视觉系统一直满载：

```text
GPU 100%
CPU 70%
```

温度会很快上升。

------

三、热降频在机器人系统里非常常见

例如农业机器人：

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

很容易触发：

```
thermal throttle
```

------

四、如何判断是不是热降频

Jetson 有一个非常好用的工具：

```bash
tegrastats
```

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

------

五、查看频率变化

也可以查看 GPU 当前频率：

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

------

六、Jetson 默认功耗模式

Jetson 默认并不是最高性能模式。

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

------

七、开启最大性能模式

工程系统通常会这样设置：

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

------

八、散热设计非常关键

很多系统 FPS 不稳定的原因其实是：

```
散热不够
```

常见解决方案：

1 加大散热片

工业系统通常使用：

```
大尺寸铝散热器
```

------

2 主动风扇

比被动散热稳定很多。

------

3 风道设计

保证：

```
进风 → 散热片 → 出风
```

------

4 外壳散热

很多机器人会：

```
Jetson 散热器连接机箱
```

机箱本身当散热器。

------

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

------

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

------

### 为什么很多 Jetson 视觉系统 GPU 只有 40% 利用率？

这个问题在 **Jetson + TensorRT 视觉系统**里其实非常典型。很多人打开 `jtop` 或 `tegrastats` 时会看到：

```text
GPU usage: 40%
CPU usage: 90%
```

然后会困惑：GPU 明明还很空，为什么 FPS 上不去？

其实大多数情况下是 **CPU 在拖慢 GPU**，导致 GPU 一直在“等数据”。

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

五、正确的工程做法

核心原则：

```
让 GPU 负责所有视觉计算
```

而不是：

```
CPU + GPU 混合
```

------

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

------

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

------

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

------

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

------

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

------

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

------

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

------

十、总结一句话

很多 Jetson 系统 FPS 不高的真正原因是：

```
CPU 在拖慢 GPU
```

而不是：

```
TensorRT 不够快
```

------





