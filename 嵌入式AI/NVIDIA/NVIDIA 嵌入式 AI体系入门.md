## 入门关键

### 一、NVIDIA 的整体体系

NVIDIA 的嵌入式 AI 技术栈其实是这样的：

```
PyTorch / TensorFlow
        ↓
      ONNX
        ↓
    TensorRT
        ↓
     CUDA
        ↓
Jetson GPU / DLA
```

在 **Jetson 部署 AI**，核心就是：

**PyTorch → ONNX → TensorRT → 推理**

### 二、最推荐的入门顺序（非常重要）

#### 第一步：Jetson + CUDA 基础

先理解：

- GPU计算
- CUDA
- memory
- kernel

但不需要深入写 CUDA kernel。

理解：

- GPU并行
- tensor memory
- batch
- latency

就够了。

推荐资料：

**NVIDIA Jetson AI Fundamentals**

https://developer.nvidia.com/embedded/learn/jetson-ai-certification-programs

------

#### 第二步：ONNX（非常关键）

90%的部署流程都会经过 ONNX。

学习：

```
PyTorch → ONNX export
```

例子：

```python
torch.onnx.export(
    model,
    dummy_input,
    "model.onnx",
    opset_version=11
)
```

理解：

- opset
- dynamic shape
- unsupported op

------

#### 第三步：TensorRT（核心）

TensorRT就是：

**深度学习推理优化器**

核心功能：

- graph optimization
- kernel fusion
- FP16 / INT8
- layer fusion

典型流程：

```
ONNX model
   ↓
TensorRT builder
   ↓
engine
   ↓
inference
```

------

#### 第四步：TensorRT 推理代码

你需要掌握：

1 build engine

2 load engine

3 inference

典型代码结构：

```python
runtime = trt.Runtime(TRT_LOGGER)
engine = runtime.deserialize_cuda_engine(engine_data)
context = engine.create_execution_context()
```

------

### 三、最需要学的 4 个核心点

如果目标是 **嵌入式AI工程师**，只需要重点掌握：

#### 1 模型导出

```
PyTorch → ONNX
```

#### 2 TensorRT Engine

```
onnx → trt engine
```

#### 3 推理 pipeline

```
preprocess
↓
inference
↓
postprocess
```

#### 4 INT8量化

这是企业非常看重的。

------

### 四、最推荐的官方学习资源（精简版）

#### 1 Jetson AI Fundamentals

NVIDIA官方课程：

https://developer.nvidia.com/embedded/learn

重点：

```
Getting Started with AI on Jetson
```

------

#### 2 TensorRT 官方文档

这是核心文档：

https://docs.nvidia.com/deeplearning/tensorrt/developer-guide/index.html

重点章节：

```
TensorRT Architecture
TensorRT API
INT8 Calibration
Dynamic Shape
```

------

#### 3 官方 GitHub 示例

最好的学习方式：

https://github.com/NVIDIA/TensorRT

examples 目录。

------

真正需要补的是：

```
TensorRT内部优化
INT8量化
plugin layer
```

------

真正工程师的学习路径（推荐）

如果让我给一个 **最短路径**：

Step1

PyTorch → ONNX

Step2

ONNX → TensorRT engine

Step3

Jetson inference pipeline

Step4

FP16 / INT8

只要搞懂这四个，你就已经是：

**嵌入式AI部署工程师**



## **Jetson + TensorRT 的完整工程学习路线图**

是按 **真实工程系统结构**来的，而不是按文档章节来的。从 **底层硬件 → 推理引擎 → 系统优化 → 工程架构**讲。

### 一、 Jetson 的计算架构

Jetson 本质是一个 **AI SoC**，结构是：

```
Camera / Sensor
      │
      ▼
CPU (ARM)
      │
      ▼
GPU (CUDA cores)
      │
      ▼
TensorRT Engine
      │
      ▼
DLA (部分型号)
```

关键组件：

| 模块   | 作用           |
| ------ | -------------- |
| CPU    | 数据处理、调度 |
| GPU    | AI计算         |
| DLA    | 低功耗AI推理   |
| Memory | CPU/GPU共享    |

Jetson 的一个重要特点：

```
CPU 和 GPU 共享内存
```

这就是很多优化的基础。

### 二、TensorRT 架构（核心理解）

TensorRT 是一个 **推理优化编译器**。

核心流程：

```
ONNX Model
    │
    ▼
TensorRT Builder
    │
    ▼
TensorRT Engine
    │
    ▼
Execution Context
    │
    ▼
Inference
```

三个核心对象

**Builder**

```
负责模型编译
```

**Engine**

```
优化后的推理图
```

**ExecutionContext**

```
实际执行推理
```

工程代码结构通常是：

```python
runtime = trt.Runtime(TRT_LOGGER)

engine = runtime.deserialize_cuda_engine(engine_data)

context = engine.create_execution_context()
```

### 三、TensorRT Engine 内部结构

Engine 其实是：

```
Layer graph
+ kernel selection
+ memory planning
```

TensorRT会自动做：

1 layer fusion

例如：

```
Conv
+
BN
+
ReLU
```

合并为：

```
Fused kernel
```

2 kernel auto tuning

自动选择：

```
最优 CUDA kernel
```

3 memory reuse

减少显存占用。

### 四、CUDA Memory（非常重要）

很多部署工程师做几年都没理解清楚。

CUDA memory 有三种：

| 类型            | 说明        |
| --------------- | ----------- |
| Pageable memory | 普通CPU内存 |
| Pinned memory   | 固定内存    |
| Device memory   | GPU内存     |

推理 pipeline：

```
CPU memory
    │
cudaMemcpy
    ▼
GPU memory
    │
kernel
    ▼
GPU output
```

问题就在这里：copy latency。如果优化不好：**copy 比计算还慢。**

### 五、Zero Copy（Jetson优化关键）

Jetson支持：Unified Memory或者：zero copy。意思是CPU和GPU共享buffer减少memcpy。

在视觉系统里常见 pipeline：

```
camera
   │
NvBuffer
   │
CUDA pointer
   │
TensorRT
```

整个过程：**没有 CPU copy。**

### 六、DLA（Deep Learning Accelerator）

Jetson 有专门的 AI 加速器：DLA

特点：

| 特性   | 说明   |
| ------ | ------ |
| 功耗   | 很低   |
| 性能   | 中等   |
| 支持层 | 有限制 |

适合：轻量模型。例如：ResNet18、MobileNet。

如果模型支持：TensorRT 。可以：GPU + DLA 混合执行

### 七、推理 pipeline（真正工程核心）

真实系统推理 pipeline：

```
camera capture
      │
      ▼
preprocess
      │
      ▼
TensorRT inference
      │
      ▼
postprocess
      │
      ▼
decision / control
```

优化重点其实不在模型，而在：pipeline latency

常见优化：

1 async pipeline

```
capture
inference
postprocess
```

并行执行。

2 batch pipeline

多帧同时处理。

3 GPU preprocessing

避免 CPU preprocessing。

### 八、INT8 量化

部署优化最关键技能之一。量化目标：FP32 → INT8

优点：

| 项目 | 提升  |
| ---- | ----- |
| 速度 | 2-4倍 |
| 显存 | 减少  |
| 功耗 | 降低  |

TensorRT 支持：INT8 calibration。需要：calibration dataset

### 九、工程架构（很多人忽略）

真正成熟的部署系统一般是：

```
model_manager
│
├─ model_loader
├─ engine_cache
├─ inference_runner
└─ memory_pool
```

这样可以：

- 多模型
- 多线程
- 动态加载

### 十、一个完整 Jetson AI 系统

典型农业机器人视觉系统：

```
camera
  │
  ▼
GStreamer
  │
  ▼
CUDA preprocess
  │
  ▼
TensorRT engine
  │
  ▼
postprocess
  │
  ▼
ROS node
  │
  ▼
control
```

很多人三年都没搞明白的关键，真正核心其实只有 **四个点**：

```
TensorRT engine
CUDA memory
pipeline latency
quantization
```

掌握这四个，已经掌握了 **80% 。

## 工程级 Jetson AI 部署架构图

**机器人 / 自动驾驶 / 工业视觉真实系统常见的架构**。

```
Sensors
│
├─ Camera (CSI / GMSL / USB)
├─ LiDAR
├─ IMU
└─ GNSS

        │
        ▼
┌──────────────────────────┐
│   Data Acquisition Layer │
│                          │
│  GStreamer / V4L2       │
│  ROS sensor drivers     │
└──────────────────────────┘

        │
        ▼
┌──────────────────────────┐
│   Preprocess Layer       │
│                          │
│ CUDA preprocessing       │
│ resize / normalize       │
│ color convert            │
│ image crop               │
└──────────────────────────┘

        │
        ▼
┌──────────────────────────┐
│   Inference Layer        │
│                          │
│ TensorRT Engine          │
│ FP16 / INT8              │
│ GPU / DLA execution      │
└──────────────────────────┘

        │
        ▼
┌──────────────────────────┐
│   Postprocess Layer      │
│                          │
│ NMS                      │
│ decoding                 │
│ tracking                 │
│ geometry computation     │
└──────────────────────────┘

        │
        ▼
┌──────────────────────────┐
│   Decision Layer         │
│                          │
│ obstacle detection       │
│ crop row detection       │
│ navigation logic         │
└──────────────────────────┘

        │
        ▼
┌──────────────────────────┐
│   Control Layer          │
│                          │
│ trajectory generation    │
│ motor control            │
│ actuator commands        │
└──────────────────────────┘

        │
        ▼
Actuators
│
├─ steering
├─ lateral shift
├─ lifting mechanism
└─ weeding tool
```

**关键理解：AI 只是中间一层**。很多人以为系统是：Camera → AI → Output

但真实系统是：

```
Sensor
 ↓
Data pipeline
 ↓
AI inference
 ↓
Postprocess
 ↓
Decision
 ↓
Control
 ↓
Actuator
```

AI **只占中间一小部分**。

### Jetson 系统内部计算架构

在 Jetson 设备内部：

```
Camera
 │
 ▼
CPU
 │
 ▼
CUDA preprocess
 │
 ▼
TensorRT engine
 │
 ▼
CUDA postprocess
 │
 ▼
CPU decision
```

其中：

| 部分        | 运行设备  |
| ----------- | --------- |
| Preprocess  | GPU       |
| Inference   | GPU / DLA |
| Postprocess | GPU       |
| Decision    | CPU       |

### Pipeline 很重要

很多人优化模型：YOLO 推理 5ms

但实际系统：

```
capture        12ms
preprocess     8ms
inference      5ms
postprocess    10ms
decision       4ms
--------------------
total latency  39ms
```

所以真正工程优化的是：pipeline latency。而不是单纯模型。

### Jetson 工程中的五个核心优化点

真正工程经验基本都集中在这五个点：

1 预处理 GPU 化

避免 CPU resize / normalize

CUDA kernel preprocess

2 zero-copy camera pipeline

避免：camera → CPU → GPU

直接：camera → GPU

------

3 TensorRT INT8

```
FP32 → INT8
```

速度提升：2x - 4x

------

4 异步 pipeline

```
frame 1 inference
frame 2 preprocess
frame 3 capture
```

并行运行。

5 memory pool

避免：cudaMalloc、cudaFree频繁调用。

农业机器人系统的真实结构大概是：

```
Camera
  │
  ▼
苗带检测网络
  │
  ▼
苗带几何建模
  │
  ▼
刀具位置计算
  │
  ▼
横移控制
  │
  ▼
除草机构
```

其实这就是：Perception → Decision → Control

如果一个工程师同时懂：视觉算法、TensorRT、Jetson、机器人控制。那其实已经是：Robotics AI System Engineer。而不是简单的：AI部署工程师

## Jetson 部署里最经典、最容易让人困惑的问题

为什么同一个 TensorRT 模型：PC GPU 上很快，但在 Jetson 上 FPS 很低？

**真正原因通常不只是算力**，而是 **系统架构 + pipeline + memory**。

 **五个关键原因**：

1 GPU算力差距：不是主要原因

先看硬件差距。例如：

| 设备           | GPU             |
| -------------- | --------------- |
| PC RTX 3080    | 8704 CUDA cores |
| Jetson Orin NX | 1024 CUDA cores |

算力差距大约：8~10倍，但很多情况下实际 FPS 下降 **远远超过10倍**，例如：

| 平台    | FPS     |
| ------- | ------- |
| RTX3080 | 200 FPS |
| Jetson  | 15 FPS  |

差了 **13倍以上**。所以还有其他问题。

2 内存带宽瓶颈（最常见问题）

- PC GPU：显存带宽760 GB/s；
- Jetson Orin：内存带宽 102 GB/s

Jetson 使用的是：Unified memory，CPU 和 GPU 共用内存。所以很多操作会变成：CPU ↔ GPU memory traffic。如果 pipeline 不好：**memory bandwidth 就成为瓶颈**。

3 小 batch 导致 GPU 利用率低

PC GPU 通常：batch = 16，batch = 32；Jetson 通常：batch = 1。原因：实时系统。batch=1 的时候：GPU occupancy 很低，很多 CUDA kernel 启动成本会变得明显。

4 kernel launch overhead

每个 layer 都需要：launch CUDA kernel，PC GPU：kernel launch latency ~5µs；Jetson：kernel launch latency ~20µs；如果模型 layer 很多，例如：200 layers；仅 launch overhead：200 × 20µs = 4ms；已经很明显了。

5 pipeline 没有 GPU 化

很多系统 pipeline 是：

```
Camera
 ↓
CPU resize
 ↓
CPU normalize
 ↓
TensorRT
 ↓
CPU NMS
```

这种 pipeline：CPU ↔ GPU 数据拷贝，严重拖慢系统。正确 pipeline 应该是：

```
Camera
 ↓
CUDA preprocess
 ↓
TensorRT
 ↓
CUDA postprocess
```

这样几乎没有 CPU copy。

## 真实工程例子

某个检测模型：初始系统

```
capture        12 ms
CPU preprocess 10 ms
TensorRT       7 ms
CPU NMS        8 ms
```

总延迟：37 ms；FPS：27 FPS

优化 pipeline：

```
capture        12 ms
CUDA preprocess 2 ms
TensorRT        7 ms
CUDA NMS        1 ms
```

总延迟：22 ms；FPS：45 FPS；模型 **完全没变**。

Jetson部署真正需要优化的4件事

很多人误以为部署是：TensorRT优化模型

其实工程优化是：

1 pipeline latency：capture → preprocess → inference → postprocess

2 memory copy：减少：cpu ↔ gpu memcpy

3 GPU occupancy：提高：kernel utilization

4 quantization：FP32 → FP16 → INT8

在很多机器人公司：**模型优化只占性能提升的30%。**剩下70%来自：

```
pipeline设计
memory管理
并行架构
```

很多项目的“慢 pipeline”

最常见的写法是：

```
Camera
 ↓
OpenCV capture
 ↓
CPU resize
 ↓
CPU normalize
 ↓
memcpy 到 GPU
 ↓
TensorRT inference
 ↓
memcpy 回 CPU
 ↓
NMS
```

问题在这里：CPU ↔ GPU copy；一次推理通常会发生 **2~4次内存拷贝**。典型时间：

| 步骤            | 耗时  |
| --------------- | ----- |
| capture         | 10 ms |
| CPU preprocess  | 8 ms  |
| GPU inference   | 6 ms  |
| CPU postprocess | 7 ms  |

总计：31 ms≈ 32 FPS；如果 pipeline 更差甚至只有 **15 FPS**。

高手的 pipeline（零拷贝 GPU pipeline）；正确架构应该是：

```
Camera
 ↓
GStreamer (NVMM buffer)
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
CUDA postprocess
 ↓
CPU decision
```

关键点：数据始终在 GPU memory，几乎没有 memcpy。

Jetson 零拷贝 pipeline 结构，Jetson camera pipeline：

```
Camera
 ↓
nvarguscamerasrc
 ↓
NVMM buffer
 ↓
CUDA pointer
 ↓
TensorRT
```

关键组件：

| 组件             | 作用              |
| ---------------- | ----------------- |
| nvarguscamerasrc | Jetson相机驱动    |
| NVMM buffer      | GPU memory buffer |
| CUDA             | GPU处理           |
| TensorRT         | 推理              |

**典型 GStreamer pipeline**

例如 CSI 相机：

```
nvarguscamerasrc !
video/x-raw(memory:NVMM) !
nvvidconv !
video/x-raw(memory:NVMM) !
appsink
```

关键是：memory:NVMM；这意味着：buffer 在 GPU memory，不是 CPU。

**CUDA preprocess（GPU预处理）：**

如果使用 OpenCV：cv2.resize、cv2.cvtColor这些都是 **CPU操作**。正确做法：CUDA kernel preprocess。例如：resize、normalize、letterbox全部 GPU 完成。很多高性能系统甚至会：preprocess + inference融合。

**CUDA NMS（GPU后处理）：**YOLO后处理通常是：NMS。如果用 Python NMS：CPU。非常慢。正确方式：CUDA NMS kernel。TensorRT plugin 通常已经提供。

真正高性能 pipeline

最终结构：

```
Camera
 ↓
GStreamer NVMM
 ↓
CUDA preprocess
 ↓
TensorRT engine
 ↓
CUDA NMS
 ↓
CPU decision
```

时间可能变成：

| 步骤            | 耗时   |
| --------------- | ------ |
| capture         | 10 ms  |
| CUDA preprocess | 1.5 ms |
| TensorRT        | 6 ms   |
| CUDA NMS        | 0.5 ms |

总计：18 ms≈ 55 FPS

工程里常见的性能杀手：很多系统慢的原因其实是：

1 OpenCV capture：cv2.VideoCapture：CPU copy。

2 CPU resize ：cv2.resize

3 numpy preprocess ：image / 255

4 Python NMS

真正成熟的 Jetson AI 架构

```
Sensor thread
   │
   ▼
GPU preprocess
   │
   ▼
Inference thread
   │
   ▼
Postprocess thread
   │
   ▼
Decision thread
```

并行执行。

很多人觉得：TensorRT 很重要。

但实际上工程优化比例大概是：

| 部分     | 性能贡献 |
| -------- | -------- |
| TensorRT | 30%      |
| Pipeline | 40%      |
| Memory   | 20%      |
| 量化     | 10%      |