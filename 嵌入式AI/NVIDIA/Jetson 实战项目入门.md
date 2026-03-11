------

## Jetson + TensorRT 完整技术体系

真正的 Jetson AI 系统其实是 **五层结构**：

```
AI Application
      ↑
TensorRT
      ↑
CUDA
      ↑
Multimedia Pipeline
      ↑
Jetson System
```

具体：

| 层级   | 技术                        |
| ------ | --------------------------- |
| 系统层 | Jetson Linux / memory / DMA |
| 视频层 | GStreamer / NVMM            |
| GPU层  | CUDA                        |
| 推理层 | TensorRT                    |
| 应用层 | detection / tracking        |

很多人只学了：

```
TensorRT
```

但真正的难点在：

```
视频 + CUDA + pipeline
```

------

### 阶段一：Jetson 基础

这一阶段重点理解 **Jetson 系统架构**。

需要搞清楚：

1 Jetson SoC 架构

Jetson 芯片内部：

```
CPU
GPU
ISP
NVENC
NVDEC
DLA
Memory Controller
```

理解：

```
共享内存架构
```

Jetson：

```
CPU 与 GPU 共享 RAM
```

不像 PC：

```
GPU 有独立显存
```

------

2 Jetson 视频硬件

Jetson 有专用视频硬件：

```
ISP
NVDEC
NVENC
```

作用：

```
Camera
decode
encode
```

必须理解：

```
NV12
NVMM
DMA buffer
```

------

### 阶段二：GStreamer / DeepStream

这一层解决：

```
视频数据怎么进入 GPU
```

核心概念：

```
pipeline
```

GStreamer pipeline：

```
camera
 ↓
nvarguscamerasrc
 ↓
nvvidconv
 ↓
appsink
```

DeepStream pipeline：

```
decoder
 ↓
nvstreammux
 ↓
nvinfer
 ↓
tracker
```

必须理解：

```
NVMM
zero copy
video/x-raw(memory:NVMM)
```

DeepStream 本质是：GPU 视频 AI pipeline framework；可以理解为：GStreamer + TensorRT + CUDA

组成：

```
video decode
video preprocess
TensorRT inference
tracking
analytics
render
```

全部 GPU pipeline。

DeepStream 优点：零拷贝 NVMM、多路视频、GPU pipeline、插件式结构。所以很多：智能安防、无人零售、工业检测。都用 DeepStream。

------

### 阶段三：CUDA

这是 Jetson AI 工程师最重要的技能。

重点不是：

```
复杂 CUDA 算法
```

而是：

```
GPU pipeline
```

需要理解：

CUDA memory

```
global memory
shared memory
register
```

CUDA stream

```
async execution
```

CUDA kernel

用于：

```
resize
color convert
normalize
```

真正高性能系统通常自己写：preprocess kernel、postprocess kernel。例如：resize、color convert、decode bbox。

TensorRT kernel 非常依赖：tensor layout。例如：NCHW、CHW32、NHWC。错误 layout：memory bandwidth 降低。

------

### 阶段四：TensorRT

TensorRT 本质是：

```
GPU kernel scheduler
```

需要理解：

Engine

```
serialized execution plan
```

tactic

```
kernel selection
```

optimization

```
FP16
INT8
layer fusion
```

还需要掌握：

```
plugin
dynamic shape
```

------

### 阶段五：完整推理系统

真正的系统 pipeline：

```
Camera
 ↓
NVMM
 ↓
CUDA preprocess
 ↓
TensorRT
 ↓
CUDA postprocess
 ↓
tracker
 ↓
display
```

目标：

```
0 CPU copy
```

全部 GPU pipeline。

------

## 10 个必须看的 Jetson 项目

如果你想做工程，这些项目非常重要。

1 jetson-inference

GitHub：

```
dusty-nv/jetson-inference
```

内容：

```
camera
CUDA preprocess
TensorRT
```

------

2 DeepStream reference apps

```
deepstream_reference_apps
```

工业级视频 pipeline。

------

3 trt_pose

```
NVIDIA-AI-IOT/trt_pose
```

完整 TensorRT 姿态识别。

------

4 torch2trt

```
PyTorch → TensorRT
```

很多部署会用。

------

5 DeepStream Python Apps

```
deepstream_python_apps
```

学习 pipeline。

------

6 jetson-utils

```
video
CUDA
tensor
```

很多 GPU 图像操作。

------

7 TensorRT samples

安装 TensorRT 后：

```
/usr/src/tensorrt/samples
```

------

8 YOLO TensorRT

社区项目：

```
yolov5-tensorrt
```

------

9 Isaac ROS

机器人 pipeline。

------

10 Jetson multimedia API

官方 sample：

```
/usr/src/jetson_multimedia_api
```

------

## Jetson 工程最常见性能坑

真实项目 90% 的性能问题来自这些。

------

坑 1 NV12 → RGB

很多人：

```
CPU cvtColor
```

正确：

```
CUDA kernel
```

------

坑 2 CPU resize

很多人：

```
cv::resize
```

正确：

```
CUDA resize
```

------

坑 3 memory copy

错误 pipeline：

```
camera → CPU → GPU
```

正确：

```
camera → NVMM → CUDA
```

------

坑 4 pipeline 串行

错误：

```
preprocess
inference
postprocess
```

正确：

```
async pipeline
```

------

坑 5 TensorRT engine rebuild

Engine 不能跨 GPU。

很多人：

```
部署失败
```

原因：

```
SM 架构不同
```

------

## Jetson 工程能力的真正分水岭

初级：

```
会 TensorRT
```

中级：

```
会 CUDA preprocess
```

高级：

```
会 GPU pipeline
```

专家：

```
会 GPU system optimization
```

在 Jetson AI 项目里：

```
模型只占 20%
```

剩下：

```
80% 是系统工程
```

包括：

```
video pipeline
GPU memory
CUDA
TensorRT
```

------

