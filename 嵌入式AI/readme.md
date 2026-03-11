机器人系统架构师,机器人 AI 系统工程师.

## 学习项目

* [Wuyang-Zhang/tensorrt-learning: TensorRT learning notes and experiments](https://github.com/Wuyang-Zhang/tensorrt-learning)（内含有学习项目doc）；

## Edge AI / Embedded AI（边缘 AI）导读

- Jetson AI Fundamentals：NVIDIA官方课程：[Learn | NVIDIA Developer](https://developer.nvidia.com/embedded/learn)；（重点：Getting Started with AI on Jetson）；
- TensorRT 官方文档：[Architecture Overview — NVIDIA TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/architecture/architecture-overview.html)；核心文档。重点章节：

```
  TensorRT Architecture
  TensorRT API
  INT8 Calibration
  Dynamic Shape
```

- 官方 GitHub 示例：最好的学习方式：[NVIDIA/TensorRT: NVIDIA® TensorRT™ is an SDK for high-performance deep learning inference on NVIDIA GPUs. This repository contains the open source components of TensorRT.](https://github.com/NVIDIA/TensorRT)；examples 目录
- 需要补充：TensorRT内部优化、INT8量化、plugin layer

## MCU AI（TinyML）导读：

- [TinyML系列：综述 ](https://zhuanlan.zhihu.com/p/721036970)；
- [TinyML：边缘设备上的轻量化 AI 模型开发与部署](https://blog.csdn.net/dinofish/article/details/155208120)；

关键词：**TinyML**，**Edge**；

## 嵌入式 AI 核心定义

嵌入式 AI（Embedded AI）可以定义为：**将人工智能算法部署在嵌入式计算系统中，使设备能够在本地实时感知、决策并驱动物理系统执行任务的技术体系。**

关键点有三个：设备内计算、实时推理、参与设备功能或控制。也就是说：AI 不在云端，而是在 **设备内部计算单元**上运行，并直接服务于设备任务。

### 嵌入式 AI 的系统结构

典型嵌入式 AI 系统一般具有这样的结构：

```text
Sensors
 │
 ▼
Embedded Compute
 │
 ▼
AI Model
 │
 ▼
Decision Logic
 │
 ▼
Actuators
```

例如农业机器人：

```text
Camera
 ↓
苗带识别模型
 ↓
刀具位置计算
 ↓
横移控制
 ↓
除草机构
```

AI处于系统中间，负责  **感知与决策支持** 。

### 嵌入式 AI 的关键特征

嵌入式 AI 与普通 AI 系统的区别主要体现在以下方面：

| 特征     | 说明                       |
| -------- | -------------------------- |
| 本地计算 | 推理在设备端完成           |
| 实时性   | 必须满足实时或准实时要求   |
| 资源受限 | 算力、内存、功耗有限       |
| 系统耦合 | 与传感器和执行机构直接交互 |
| 专用任务 | 通常只服务于特定功能       |

因此嵌入式 AI 更像是：AI + Embedded System + Control System

### 嵌入式 AI 的主要计算平台

嵌入式 AI 按计算能力通常可以分为两类。

#### 1 TinyML（MCU级嵌入式 AI）

运行平台：

* STM32
* ESP32
* Arduino

特点：

| 指标     | 典型值          |
| -------- | --------------- |
| RAM      | 几十 KB         |
| 模型大小 | 几 KB ~ 几百 KB |
| 功耗     | mW 级           |

应用场景：

* 语音唤醒
* 传感器异常检测
* 可穿戴设备

#### 2 Edge AI（高性能嵌入式 AI）

运行平台：

* NVIDIA Jetson
* Qualcomm Snapdragon
* RK3588
* Ascend

特点：

| 指标     | 典型值    |
| -------- | --------- |
| RAM      | GB 级     |
| 模型大小 | MB ~ GB   |
| 算力     | 数十 TOPS |

应用场景：

* 自动驾驶
* 机器人
* 工业视觉
* 农业机器人

### 嵌入式 AI 在整个 AI 体系中的位置

AI系统通常可以分为三个层级：

```text
Cloud AI
 │
 └─ 数据中心训练与推理

Edge AI
 │
 └─ 边缘设备推理

Embedded AI
 │
 └─ 嵌入设备控制系统
```

关系可以理解为：

```text
Embedded AI ⊂ Edge AI ⊂ AI System
```

### 嵌入式 AI 与通用计算 AI 的区别

| 项目     | 通用计算 AI  | 嵌入式 AI     |
| -------- | ------------ | ------------- |
| 运行设备 | PC / 服务器  | 嵌入式设备    |
| 任务类型 | 通用软件应用 | 专用设备任务  |
| 系统关系 | AI 是应用    | AI 是设备功能 |
| 实时性   | 通常不严格   | 通常要求实时  |
| 系统耦合 | 与设备弱耦合 | 与设备强耦合  |

例如：

**PC AI**

```text
图片
 ↓
AI识别
 ↓
显示结果
```

**机器人 AI**

```text
Camera
 ↓
AI识别
 ↓
控制电机
 ↓
机器人运动
```

后者属于嵌入式 AI。

### 嵌入式 AI 的典型技术栈

一个完整的嵌入式 AI 系统通常涉及：

AI模型

* CNN
* Transformer
* Detection / Segmentation

推理框架

* TensorRT
* TFLite
* ONNX Runtime
* TVM

硬件加速

* GPU
* NPU
* DLA

系统软件

* Linux
* RTOS
* ROS

硬件接口

* Camera
* LiDAR
* CAN
* Ethernet

### 嵌入式 AI 的核心技术挑战

嵌入式 AI 的研究重点主要包括：

| 方向     | 说明          |
| -------- | ------------- |
| 模型压缩 | 剪枝、量化    |
| 推理优化 | TensorRT、NPU |
| 系统架构 | pipeline设计  |
| 功耗优化 | 低功耗推理    |
| 实时性   | latency控制   |

因此很多工程优化并不在模型本身，而在：

```text
系统架构
内存管理
数据pipeline
```

嵌入式 AI 的典型应用领域，目前应用最广的领域包括：

机器人
自动驾驶
无人机
工业检测
智能安防
农业机器人

嵌入式 AI 可以总结为：将 AI 模型部署到设备内部的嵌入式计算平台上，使设备能够在本地实时感知环境并参与物理系统控制的一种智能计算技术。

它融合了三个技术领域：人工智能、嵌入式系统、自动控制。在机器人、自动驾驶和智能装备领域尤为重要。

## 嵌入式 AI 技术栈全景图（从硬件到应用）

---

**嵌入式 AI 技术栈全景结构**

整体可以分为 **六层**：

```text
Application Layer
Decision Layer
AI Model Layer
Inference Engine Layer
System Software Layer
Hardware Layer
```

完整结构：

```text
Applications
│
├─ Autonomous Driving
├─ Robotics
├─ Industrial Vision
├─ Smart Agriculture
└─ Edge Devices
│
▼
Decision & Control
│
├─ Task Planning
├─ Path Planning
├─ Motion Control
└─ Safety Logic
│
▼
AI Model Layer
│
├─ Object Detection
├─ Semantic Segmentation
├─ Pose Estimation
├─ SLAM / Localization
└─ Tracking
│
▼
Inference Engine Layer
│
├─ TensorRT
├─ TFLite
├─ ONNX Runtime
├─ OpenVINO
└─ TVM
│
▼
System Software Layer
│
├─ Linux / RTOS
├─ ROS / ROS2
├─ Driver Framework
└─ Middleware
│
▼
Hardware Layer
│
├─ CPU
├─ GPU
├─ NPU
├─ DLA
└─ Memory / Bus
```

---

**最底层：硬件层（Hardware Layer）**

这是 **计算能力的来源**。

常见硬件：

| 类型 | 例子          |
| ---- | ------------- |
| CPU  | ARM Cortex    |
| GPU  | NVIDIA CUDA   |
| NPU  | Huawei Ascend |
| DLA  | Jetson DLA    |

典型设备：

- Jetson Orin
- RK3588
- Qualcomm Snapdragon
- STM32（TinyML）

硬件决定：

```text
算力
功耗
延迟
```

---

**系统软件层（System Layer）**

这一层负责 **设备管理和资源调度**。

主要包括：

| 组件    | 作用       |
| ------- | ---------- |
| Linux   | 操作系统   |
| RTOS    | 实时系统   |
| ROS     | 机器人框架 |
| Drivers | 设备驱动   |

例如 Jetson：

```text
Ubuntu
CUDA
cuDNN
Driver
```

---

**推理引擎层（Inference Engine）**

这一层负责：

> **让 AI 模型高效运行**

常见推理框架：

| 框架         | 特点       |
| ------------ | ---------- |
| TensorRT     | NVIDIA优化 |
| TFLite       | 轻量设备   |
| ONNX Runtime | 通用       |
| OpenVINO     | Intel      |

主要功能：

```text
模型优化
kernel选择
memory优化
量化支持
```

---

**AI 模型层（AI Model）**

这是 **算法层**。

常见模型：

| 任务 | 模型      |
| ---- | --------- |
| 检测 | YOLO      |
| 分割 | SegFormer |
| 姿态 | OpenPose  |
| SLAM | ORB-SLAM  |

这些模型负责：

```text
环境感知
```

例如农业机器人：

```text
Camera
 ↓
苗带识别模型
```

---

决策控制层（Decision Layer）

AI模型输出之后，还需要 **决策逻辑**。

例如：

```text
苗带位置
 ↓
计算刀具偏移
 ↓
控制横移机构
```

典型模块：

- Path planning
- Motion planning
- Control

---

应用层（Application）

最上层就是具体设备。

例如：

```text
机器人
自动驾驶
无人机
农业机器人
```

完整流程：

```text
Sensors
 ↓
AI perception
 ↓
Decision
 ↓
Control
 ↓
Actuator
```

---

**嵌入式 AI 的完整数据流**

如果画成数据流：

```text
Sensor
 ↓
Driver
 ↓
Preprocess
 ↓
Inference
 ↓
Postprocess
 ↓
Decision
 ↓
Control
 ↓
Actuator
```

### 嵌入式 AI 的三个核心研究方向

整个领域最重要的三个方向是：

1 模型优化

例如：

```text
剪枝
量化
蒸馏
```

2 推理优化

例如：

```text
TensorRT
NPU
kernel fusion
```

3 系统优化

例如：

```text
pipeline设计
memory管理
并行计算
```

农业机器人大致属于：

```text
Application
 └─ Agriculture Robot

Decision
 └─ 横移 / 抬升控制

AI Model
 └─ 苗带检测

Inference
 └─ TensorRT (未来)

System
 └─ Linux / ROS

Hardware
 └─ Jetson / Camera
```

所以实际上在做的是：嵌入式AI + 机器人系统

一个很多人忽略但非常重要的事实嵌入式 AI 的能力其实是：

```text
AI算法
+
系统工程
+
硬件理解
```

也就是三者交叉：

```text
        AI
       / \
      /   \
System --- Hardware
```

真正厉害的工程师通常在 **这个交叉区域**。

---

## TinyML vs 嵌入式 AI 部署区别

它们属于 **两个不同等级的硬件平台和技术体系**

### 最核心区别：运行硬件完全不同

| 方向                         | 运行硬件                  | 典型设备                           |
| ---------------------------- | ------------------------- | ---------------------------------- |
| **嵌入式AI部署工程师** | **SoC / GPU / NPU** | Jetson、RK3588、Ascend、Snapdragon |
| **TinyML**             | **MCU（微控制器）** | STM32、ESP32、Arduino              |

简单理解：嵌入式AI部署 → 有操作系统 + 有GPU/NPU;TinyML → 没操作系统 + 几十KB内存.

举例：Jetson Orin*

```
RAM: 8GB
GPU: 1024 CUDA
```

**STM32**

```
RAM: 256KB
Flash: 1MB
```

差距是 **几万倍**。

### 模型规模完全不同

| 方向     | 模型大小     |
| -------- | ------------ |
| 嵌入式AI | 1MB – 1GB   |
| TinyML   | 1KB – 500KB |

Jetson,可以跑YOLO、SegFormer、ResNet、Transformer

TinyML只能跑keyword spotting、anomaly detection、tiny CNN

例如：3层 CNN、参数 20k

### 工具链完全不同

嵌入式AI部署

常见 pipeline：

```
PyTorch
   ↓
ONNX
   ↓
TensorRT / RKNN / SNPE
   ↓
推理
```

常见框架：

- TensorRT
- RKNN
- OpenVINO
- TFLite
- TVM

TinyML：TinyML pipeline：

```
TensorFlow
   ↓
TFLite
   ↓
TFLite Micro
   ↓
MCU
```

常见工具：

- TensorFlow Lite Micro
- Edge Impulse
- STM32Cube.AI

### 工程目标完全不同

嵌入式AI工程师目标

优化：

- latency
- throughput
- GPU utilization

例如：

```
YOLOv8
30FPS
Jetson
```

---

TinyML工程师目标

优化：

- RAM
- Flash
- power

例如：

```
MCU功耗 < 10mW
模型 < 200KB
```

### 工作岗位差异

嵌入式AI部署工程师

公司：

- 自动驾驶
- 机器人
- 农业机器人
- 安防
- 工业视觉

工作内容：

```
模型优化
TensorRT部署
INT8量化
CUDA优化
```

TinyML工程师

公司：

- IoT
- 可穿戴设备
- 语音唤醒
- 传感器AI

工作内容：

```
极小模型设计
C代码推理
功耗优化
```

### 难度差异

很多人会觉得 TinyML 简单，其实：

| 方向     | 难度         |
| -------- | ------------ |
| 嵌入式AI | 工程复杂     |
| TinyML   | 硬件限制极强 |

TinyML最大问题是：

```
RAM只有几十KB
```

很多层根本跑不起来。

Jetson、TensorRT、农业机器人视觉：嵌入式AI部署工程师路线

也就是：Robot AI Engineer

TinyML其实和你现在做的**关系不大**。

```
TinyML = MCU上的AI
嵌入式AI部署 = SoC/GPU上的AI
```

一个是：Arduino；一个是：Jetson
