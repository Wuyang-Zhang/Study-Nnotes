一、最直接的方法：`trtexec --help`

这是  **第一手资料** 。

在 Jetson 或 PC 终端运行：

```bash
trtexec --help
```

会显示全部参数，例如：

```
=== Model Options ===
  --onnx=<file>
  --uff=<file>
  --model=<file>

=== Build Options ===
  --fp16
  --int8
  --workspace

=== Inference Options ===
  --iterations
  --duration
  --streams

=== Reporting Options ===
  --verbose
  --dumpProfile
  --dumpLayerInfo
```

这些就是  **trtexec 的全部 CLI 参数** 。

优点：

```
最完整
与当前 TensorRT 版本一致
```

---

二、TensorRT 官方文档

NVIDIA 官方文档也有完整说明。

官方地址：

[https://docs.nvidia.com/deeplearning/tensorrt/developer-guide/index.html](https://docs.nvidia.com/deeplearning/tensorrt/developer-guide/index.html)

里面有：

```
Command-Line Programs
```

专门介绍：

```
trtexec
```

例如：

```
--fp16
Enable FP16 precision

--int8
Enable INT8 precision

--workspace
Maximum workspace size
```

---

三、查看 trtexec 源码（最权威）

trtexec 是  **开源示例程序** 。

源码在：

```
TensorRT/samples/trtexec
```

Jetson 本机路径：

```bash
/usr/src/tensorrt/samples/trtexec
```

你可以查看：

```
trtexec.cpp
```

里面有所有参数定义，例如：

```cpp
parser.addOption("fp16", ...);
parser.addOption("int8", ...);
parser.addOption("workspace", ...);
```

如果你想知道某个参数  **真正做了什么** ，源码是最好的资料。

---

四、TensorRT samples

TensorRT 安装后会有：

```bash
/usr/src/tensorrt/samples
```

里面有很多示例：

```
sampleOnnxMNIST
sampleINT8
sampleDynamicReshape
```

这些 sample 会对应使用：

```
trtexec 参数
```

帮助理解。

---

五、GitHub 搜索（工程实践）

很多真实部署项目都会使用 `trtexec`。

可以在 GitHub 搜：

```
trtexec --onnx
```

或者：

```
trtexec --fp16
```

会看到大量真实命令，例如：

```
trtexec \
--onnx=yolov5.onnx \
--fp16 \
--workspace=4096 \
--saveEngine=yolov5.engine
```

---

六、Jetson 本机查看 TensorRT 版本

不同 TensorRT 版本参数可能略有不同。

可以查看版本：

```bash
dpkg -l | grep tensorrt
```

或者：

```bash
trtexec --version
```

---

七、最常见 trtexec 参数来源总结

| 来源                      | 推荐程度   |
| ------------------------- | ---------- |
| `trtexec --help`        | ⭐⭐⭐⭐⭐ |
| TensorRT 官方文档         | ⭐⭐⭐⭐   |
| TensorRT samples          | ⭐⭐⭐⭐   |
| 源码 `/samples/trtexec` | ⭐⭐⭐⭐⭐ |
| GitHub 项目               | ⭐⭐⭐     |

---

八、Jetson 开发者的真实习惯

实际开发时，大多数工程师都是：

1️⃣ 先看参数

```bash
trtexec --help
```

2️⃣ 然后尝试：

```
--verbose
--dumpProfile
--fp16
--workspace
```

3️⃣ 如果有问题，再查：

```
TensorRT docs
```

---

九、一个非常重要的小技巧

如果你不知道  **某个参数怎么用** ，可以：

```bash
trtexec --help | grep fp16
```

或者：

```bash
trtexec --help | grep shape
```

快速查找。

## **TensorRT 工程师在实际部署中最常用的 trtexec 命令集合（实战版）**

基本涵盖了：

```
模型转换
性能测试
调试问题
分析瓶颈
```

我按 **真实工作流程顺序**给你整理。

---

一、最基础：ONNX → TensorRT Engine

最常用命令：

```bash
trtexec --onnx=model.onnx --saveEngine=model.engine
```

作用：

```
构建 TensorRT engine
```

输出：

```
build time
layer info
latency
throughput
```

---

二、开启 FP16（Jetson 必用）

Jetson GPU 对 FP16 支持很好。

```bash
trtexec \
--onnx=model.onnx \
--fp16 \
--saveEngine=model.engine
```

优点：

```
推理更快
显存更小
```

---

三、INT8 推理

如果需要 INT8：

```bash
trtexec \
--onnx=model.onnx \
--int8 \
--saveEngine=model.engine
```

如果需要校准：

```bash
--calib=<calibration.cache>
```

例如：

```bash
trtexec \
--onnx=model.onnx \
--int8 \
--calib=calib.cache \
--saveEngine=model.engine
```

---

四、动态 shape 模型

如果模型是 dynamic shape：

必须指定：

```
minShapes
optShapes
maxShapes
```

示例：

```bash
trtexec \
--onnx=model.onnx \
--minShapes=input:1x3x320x320 \
--optShapes=input:1x3x640x640 \
--maxShapes=input:1x3x1280x1280 \
--saveEngine=model.engine
```

作用：

```
建立 dynamic engine
```

---

五、测试 Engine 性能

如果已经有 engine：

```bash
trtexec --loadEngine=model.engine
```

输出：

```
FPS
latency
GPU compute time
```

---

六、查看每一层耗时

调试性能瓶颈：

```bash
trtexec \
--loadEngine=model.engine \
--dumpProfile
```

输出类似：

```
LayerName     Time(ms)
conv1         0.31
relu1         0.02
conv2         0.42
```

用于找：

```
慢的 layer
```

---

七、查看 TensorRT 网络结构

```bash
trtexec \
--onnx=model.onnx \
--dumpLayerInfo
```

输出：

```
layer type
tensor shape
datatype
```

非常适合：

```
debug ONNX
```

---

八、详细日志（非常重要）

调试 TensorRT 构建时：

```bash
trtexec \
--onnx=model.onnx \
--verbose
```

输出：

```
kernel tactic
layer fusion
optimization
```

例如：

```
tactic 23 selected
using TensorCore kernel
```

---

九、测试多 stream 推理

测试并发能力：

```bash
trtexec \
--loadEngine=model.engine \
--streams=4
```

作用：

```
测试多路推理
```

常用于：

```
视频多路检测
```

---

十、控制 workspace

TensorRT 在 build 时需要 workspace。

默认可能较小。

设置：

```bash
--workspace=4096
```

表示：

```
4GB workspace
```

完整命令：

```bash
trtexec \
--onnx=model.onnx \
--workspace=4096 \
--saveEngine=model.engine
```

---

十一、限制 GPU memory

可以限制 GPU 使用：

```bash
--memPoolSize=workspace:4096
```

用于：

```
embedded device
```

---

十二、指定输入数据

默认 trtexec 用随机数据。

可以指定：

```bash
--loadInputs=input:input.bin
```

用于：

```
精度测试
```

---

十三、测延迟（而不是吞吐）

默认：

```
benchmark throughput
```

如果要测 latency：

```bash
--iterations=100
```

例如：

```bash
trtexec \
--loadEngine=model.engine \
--iterations=100
```

---

十四、限制推理时间

例如：

```bash
--duration=10
```

表示：

```
测试 10 秒
```

示例：

```bash
trtexec \
--loadEngine=model.engine \
--duration=10
```

---

十五、查看 TensorRT tactic

非常重要：

```bash
--dumpLayerInfo
--verbose
```

可以看到：

```
CUBLAS kernel
CUDNN kernel
TensorCore kernel
```

用于：

```
性能调试
```

---

十六、保存 profiling 数据

可以保存：

```bash
--exportProfile=profile.json
```

例如：

```bash
trtexec \
--loadEngine=model.engine \
--dumpProfile \
--exportProfile=profile.json
```

用于：

```
分析每层性能
```

---

十七、导出 engine network

可以导出 graph：

```bash
--exportLayerInfo=layers.json
```

---

十八、强制 GPU fallback

有些 layer 在 DLA 上：

```bash
--allowGPUFallback
```

常见于 Jetson：

```
GPU + DLA
```

---

十九、测试 batch

例如：

```bash
--shapes=input:8x3x640x640
```

用于：

```
测试 batch=8
```

---

二十、最常见真实部署命令

真实工程里常见：

```bash
trtexec \
--onnx=yolo.onnx \
--fp16 \
--workspace=4096 \
--saveEngine=yolo.engine \
--verbose
```

然后测试：

```bash
trtexec \
--loadEngine=yolo.engine \
--streams=2 \
--dumpProfile
```

---

二十一、TensorRT 工程师的真实工作流程

真实部署流程：

```
ONNX
 ↓
trtexec build engine
 ↓
trtexec benchmark
 ↓
layer profiling
 ↓
写 TensorRT 推理代码
```

---

二十二、一个非常重要的事实

很多 TensorRT 工程师 **每天都用 trtexec** 来：

```
验证模型
调试 engine
测试性能
```

因为：

```
trtexec = TensorRT 官方 benchmark 工具
```

---

## **TensorRT + Jetson 工程调试秘籍（20个真实坑）** 

---

一、模型转换阶段（ONNX → TensorRT）

1 ONNX 模型无法解析

**现象**

```text
[TensorRT] ERROR: Network must have at least one output
```

或者

```text
Unsupported ONNX operator
```

**原因**

TensorRT 不支持某些 ONNX 算子，例如：

```
NonMaxSuppression
GridSample
Scatter
```

**解决**

方法：

```
修改 ONNX
写 TensorRT plugin
使用 onnx-simplifier
```

常用工具：

```bash
onnxsim model.onnx model_sim.onnx
```

---

2 dynamic shape 报错

**现象**

```text
Network has dynamic inputs but no optimization profile defined
```

**原因**

dynamic shape 模型必须指定：

```
minShapes
optShapes
maxShapes
```

**解决**

```bash
trtexec \
--onnx=model.onnx \
--minShapes=input:1x3x320x320 \
--optShapes=input:1x3x640x640 \
--maxShapes=input:1x3x1280x1280
```

---

3 workspace 不够

**现象**

```text
Could not find any implementation for node
```

**原因**

TensorRT 需要 GPU workspace。

默认：

```
16MB
```

太小。

**解决**

```bash
--workspace=4096
```

表示：

```
4GB workspace
```

---

4 engine build 非常慢

**现象**

```
构建 engine 需要几分钟
```

**原因**

TensorRT 在：

```
benchmark tactic
```

测试所有 kernel。

**解决**

正常现象。

也可以：

```
保存 engine
```

避免重复 build。

---

二、推理阶段问题

5 engine 不能跨 GPU

**现象**

```
engine 在另一台机器无法运行
```

**原因**

TensorRT engine 与：

```
GPU architecture
SM version
TensorRT version
```

绑定。

**解决**

每台机器重新 build engine。

---

6 GPU 利用率很低

**现象**

```
GPU utilization 30%
```

**原因**

pipeline 串行：

```
preprocess
inference
postprocess
```

**解决**

使用：

```
CUDA stream
async pipeline
double buffer
```

---

7 FPS 很低

**现象**

模型理论 100FPS
实际只有 30FPS。

**原因**

CPU preprocess：

```
cv::resize
cv::cvtColor
```

**解决**

改为：

```
CUDA preprocess
```

---

三、Jetson 特有问题

8 NV12 → RGB 成为瓶颈

**现象**

CPU 占用很高。

**原因**

摄像头输出：

```
NV12
```

模型输入：

```
RGB
```

CPU 转换。

**解决**

使用：

```
nvvidconv
CUDA kernel
```

---

9 CPU → GPU copy

**现象**

FPS 不稳定。

**原因**

pipeline：

```
camera → CPU → GPU
```

**解决**

使用：

```
NVMM
zero copy
```

pipeline：

```
camera → NVMM → CUDA
```

---

10 Jetson GPU 频率限制

**现象**

性能很低。

**原因**

Jetson 默认：

```
节能模式
```

**解决**

运行：

```bash
sudo nvpmodel -m 0
sudo jetson_clocks
```

---

四、TensorRT 模型精度问题

11 INT8 精度下降

**现象**

检测结果错误。

**原因**

INT8 calibration 不正确。

**解决**

使用：

```
更多 calibration 数据
```

或者：

```
FP16
```

---

12 FP16 精度异常

**现象**

数值不稳定。

**原因**

某些 layer 对 FP16 敏感。

**解决**

混合精度：

```
部分 layer FP32
```

---

五、性能调试

13 无法找到性能瓶颈

**解决**

使用：

```bash
trtexec --dumpProfile
```

输出：

```
layer latency
```

---

14 GPU kernel 选择不好

**解决**

查看：

```bash
trtexec --verbose
```

输出：

```
tactic selection
```

---

六、内存问题

15 GPU OOM

**现象**

```
out of memory
```

**原因**

workspace 或 batch 太大。

**解决**

减少：

```
batch
workspace
```

---

16 memory fragment

**现象**

推理越来越慢。

**原因**

频繁：

```
cudaMalloc
cudaFree
```

**解决**

使用：

```
memory pool
```

---

七、ONNX 导出问题

17 ONNX shape 错误

**现象**

```
dimension mismatch
```

**解决**

检查：

```
input shape
```

使用：

```python
print(model.graph.input)
```

---

18 ONNX 太复杂

**解决**

使用：

```bash
onnxsim
```

或：

```bash
polygraphy surgeon sanitize
```

---

八、DeepStream 问题

19 DeepStream pipeline 不运行

**原因**

plugin missing。

检查：

```bash
gst-inspect-1.0 nvinfer
```

---

20 多路视频性能低

**原因**

没有使用：

```
nvstreammux
batch inference
```

DeepStream 优化关键。

---

九、Jetson 工程经验总结

真实项目中：

```
20% 模型问题
80% 系统问题
```

主要来自：

```
video pipeline
memory copy
CPU preprocess
async pipeline
```

---

十、一个非常真实的事实

在 Jetson AI 项目里：

真正难的不是：

```
TensorRT
```

而是：

```
GPU pipeline optimization
```

例如：

```
NVMM
CUDA preprocess
async inference
multi-stream pipeline
```

---

## Jetson + TensorRT 最经典的 5 个完整实战项目（源码级）

---

一、Jetson-Inference（最经典项目）

项目地址：

```
https://github.com/dusty-nv/jetson-inference
```

这是  **NVIDIA 官方工程师维护的项目** 。

项目结构：

```
camera
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
postprocess
 ↓
display
```

核心代码：

```
jetson-utils
jetson-inference
```

能学到：

1 GPU 图像处理

CUDA kernel：

```
resize
color convert
normalize
```

2 TensorRT 推理 pipeline

例如：

```
detectNet
segNet
poseNet
```

3 camera → CUDA → TensorRT

真实 pipeline：

```
CSI camera
USB camera
RTSP
```

---

二、DeepStream Reference Apps（工业级视频 AI）

项目地址：

```
https://github.com/NVIDIA-AI-IOT/deepstream_reference_apps
```

这是  **生产级视频 AI pipeline** 。

结构：

```
decoder
 ↓
nvstreammux
 ↓
nvinfer
 ↓
tracker
 ↓
analytics
 ↓
display
```

能学到：

1 多路视频推理

```
8~64 cameras
```

2 NVMM pipeline

```
zero copy
GPU pipeline
```

3 视频 AI 系统架构

用于：

```
安防
零售
交通
```

---

三、TRT Pose（姿态识别）

项目地址：

```
https://github.com/NVIDIA-AI-IOT/trt_pose
```

结构：

```
camera
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
pose decode
 ↓
skeleton render
```

能学到：

1 TensorRT inference

```
PyTorch → TensorRT
```

2 GPU postprocess

姿态解析：

```
keypoints
PAF
```

3 GPU visualization

---

四、YOLO TensorRT（目标检测）

推荐项目：

```
https://github.com/wang-xinyu/tensorrtx
```

里面有：

```
YOLOv5
YOLOv7
YOLOv8
```

TensorRT 实现。

结构：

```
ONNX
 ↓
TensorRT engine
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
CUDA NMS
```

能学到：

1 TensorRT plugin

例如：

```
YoloLayer
```

2 CUDA postprocess

```
decode bbox
NMS
```

3 高性能 detection pipeline

---

五、Isaac ROS（机器人视觉）

项目地址：

```
https://github.com/NVIDIA-ISAAC-ROS
```

结构：

```
camera
 ↓
ROS2
 ↓
CUDA preprocess
 ↓
TensorRT
 ↓
robot control
```

能学到：

1 ROS2 + TensorRT

机器人系统。

2 多 sensor pipeline

```
camera
lidar
IMU
```

---

六、Jetson AI 项目真实结构

几乎所有 Jetson AI 项目结构都是：

```
Camera
 ↓
NVMM
 ↓
CUDA preprocess
 ↓
TensorRT inference
 ↓
CUDA postprocess
 ↓
Application
```

关键目标：

```
全部 GPU pipeline
```

避免：

```
CPU copy
CPU preprocess
```

---

七、真实项目最重要代码模块

所有 Jetson AI 项目都会有这些模块：

1 video input

```
GStreamer
NVMM
```

2 preprocess

CUDA kernel：

```
resize
NV12 → RGB
normalize
```

3 inference

TensorRT：

```
engine
execution context
```

4 postprocess

GPU：

```
NMS
decode
tracking
```

---

八、真正 Jetson AI 工程师的能力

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
GPU pipeline
```

专家：

```
系统级优化
```

包括：

```
memory
latency
pipeline
```

---

九、强烈建议你看的两个源码

如果时间有限， **最值得研究的两个项目是** ：

1 Jetson-Inference

学习：

```
CUDA preprocess
TensorRT pipeline
```

---

2 DeepStream reference apps

学习：

```
工业级视频 AI pipeline
```

---

十、一个非常重要的建议

不要一开始就：

```
写 TensorRT 推理代码
```

正确顺序是：

```
1 trtexec 验证模型
2 TensorRT engine
3 CUDA preprocess
4 完整 pipeline
```

否则调试会非常困难。



## **TensorRT **工程**师**几乎**每天**都**用**的**技巧** **：如何**用 **trtexec **判断**一个 **ONNX **模型**能不能**被 **TensorRT **支持，**以及**哪里**会**失败。**
