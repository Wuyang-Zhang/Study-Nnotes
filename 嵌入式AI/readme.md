

机器人系统架构师,机器人 AI 系统工程师.



## 嵌入式 AI 部署导读

- Jetson AI Fundamentals：NVIDIA官方课程：[Learn | NVIDIA Developer](https://developer.nvidia.com/embedded/learn)；（重点：Getting Started with AI on Jetson）；

-  TensorRT 官方文档：[Architecture Overview — NVIDIA TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/architecture/architecture-overview.html)；核心文档。重点章节：

  ```
  TensorRT Architecture
  TensorRT API
  INT8 Calibration
  Dynamic Shape
  ```

- 官方 GitHub 示例：最好的学习方式：[NVIDIA/TensorRT: NVIDIA® TensorRT™ is an SDK for high-performance deep learning inference on NVIDIA GPUs. This repository contains the open source components of TensorRT.](https://github.com/NVIDIA/TensorRT)；examples 目录
- 需要补充：TensorRT内部优化、INT8量化、plugin layer

## TinyML导读：

- [TinyML系列：综述 ](https://zhuanlan.zhihu.com/p/721036970)；
- [TinyML：边缘设备上的轻量化 AI 模型开发与部署](https://blog.csdn.net/dinofish/article/details/155208120)；

关键词：**TinyML**，**Edge**；

------

## TinyML vs 嵌入式 AI 部署

它们属于 **两个不同等级的硬件平台和技术体系**

### 最核心区别：运行硬件完全不同

| 方向                   | 运行硬件            | 典型设备                           |
| ---------------------- | ------------------- | ---------------------------------- |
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

| 方向     | 模型大小    |
| -------- | ----------- |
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

------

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

