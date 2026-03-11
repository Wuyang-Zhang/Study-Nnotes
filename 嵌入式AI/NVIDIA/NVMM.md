`NVMM` 是 **NVIDIA Multimedia Memory** 的缩写。
它通常出现在 **Jetson / NVIDIA 多媒体管线（GStreamer / V4L2 / NVDEC / NVENC）** 中，表示一种 **GPU 可直接访问的零拷贝视频内存类型**。

简单理解：

```text
NVMM = NVIDIA 专用的视频缓冲区内存
```

它允许 **摄像头 → GPU → 编码器 → 显示** 在 **不拷贝到 CPU 内存** 的情况下直接处理。

------

一、NVMM 的本质

在 Jetson 或 NVIDIA 视频框架里，视频帧可以存放在不同类型的内存中：

| 内存类型    | 说明               |
| ----------- | ------------------ |
| CPU memory  | 普通 RAM           |
| CUDA memory | GPU 显存           |
| NVMM        | GPU/多媒体共享缓冲 |

NVMM 的核心特点：

```text
Zero-copy
```

也就是：

```text
CPU 不需要拷贝数据
```

GPU、编码器、解码器都可以直接访问。

------

二、为什么 NVMM 很重要

视频处理管线中，如果每一步都复制数据：

```
Camera → CPU memory → GPU → CPU → Encoder
```

每一帧都会产生：

```
memcpy
```

例如：

```
1920×1080×3 ≈ 6MB
```

30fps 就是：

```
180MB/s
```

CPU 和内存都会成为瓶颈。

NVMM 可以做到：

```
Camera → NVMM → GPU → Encoder
```

完全避免：

```
CPU copy
```

------

三、NVMM 在 GStreamer 中的表现

在 Jetson 上经常会看到：

```bash
video/x-raw(memory:NVMM)
```

例如：

```bash
nvarguscamerasrc !
video/x-raw(memory:NVMM), width=1920, height=1080 !
nvvidconv !
nvv4l2h264enc
```

这里：

```
memory:NVMM
```

表示：

```
buffer 在 NVMM 内存中
```

------

四、NVMM 的典型视频管线

Jetson 摄像头 pipeline：

```
Camera
  ↓
nvarguscamerasrc
  ↓
NVMM buffer
  ↓
nvvidconv
  ↓
CUDA
  ↓
TensorRT
  ↓
encoder
```

整个过程：

```
0 次 CPU 拷贝
```

------

五、NVMM 和 CUDA 的关系

NVMM 可以：

```
映射到 CUDA
```

这样 GPU kernel 可以直接读取视频帧。

典型流程：

```
NVMM buffer
     ↓
EGLImage
     ↓
CUDA
```

Jetson SDK 里常见函数：

```cpp
NvBufSurfaceMapEglImage
cudaGraphicsEGLRegisterImage
cudaGraphicsResourceGetMappedEglFrame
```

这样 CUDA kernel 就可以直接处理视频帧。

------

六、NVMM vs 普通内存

| 特性       | NVMM | 普通 RAM  |
| ---------- | ---- | --------- |
| CPU访问    | 可以 | 可以      |
| GPU访问    | 可以 | 需要 copy |
| 视频编码器 | 可以 | 需要 copy |
| Zero-copy  | 支持 | 不支持    |

------

七、为什么 TensorRT 推理经常配合 NVMM

很多 Jetson 推理 pipeline：

```
Camera
 ↓
NVMM
 ↓
CUDA
 ↓
TensorRT
 ↓
Result
```

如果不用 NVMM：

```
Camera → CPU → GPU
```

每帧都会：

```
memcpy
```

延迟和 CPU 占用都会变高。

------

八、DeepStream 中 NVMM 更常见

DeepStream pipeline 里几乎所有数据都是：

```text
NVMM buffers
```

例如：

```
nvstreammux
nvinfer
nvtracker
nvdsosd
```

它们之间传递的都是：

```
NVMM surface
```

因此 DeepStream 才能做到：

```
几十路视频实时推理
```

------

九、NVMM 的底层实现

NVMM 实际上通常基于：

```
NvBufSurface
```

这是 NVIDIA 提供的一种 **多媒体缓冲结构**：

```cpp
NvBufSurface
{
    surfaceList[]
    width
    height
    pitch
}
```

底层使用：

```
DMA buffer
```

可以在：

```
GPU
ISP
Encoder
Decoder
CUDA
```

之间共享。

------

十、一句话理解 NVMM

最简单理解：

```text
NVMM = Jetson 上 GPU/视频硬件共享的零拷贝图像内存
```

它的目标是：

```
减少 CPU copy
提高视频处理效率
```

------



## **NVMM → CUDA → TensorRT 的零拷贝推理 pipeline 是怎么实现的？**

把 **Jetson 上从摄像头到 TensorRT 推理的零拷贝数据路径**完整讲清楚。这个流程在 **DeepStream、GStreamer + CUDA、Jetson AI 推理**里非常常见。理解它之后，就能看懂很多 NVIDIA 的视频推理代码。

------

一、整体零拷贝 Pipeline

Jetson 上典型的实时推理 pipeline：

```
Camera
  ↓
nvarguscamerasrc
  ↓
NVMM buffer
  ↓
NvBufSurface
  ↓
EGLImage
  ↓
CUDA
  ↓
TensorRT
```

关键目标：

```
避免 CPU memcpy
```

也就是：

```
Zero-copy pipeline
```

------

二、第一步：摄像头输出 NVMM

Jetson 摄像头通常使用：

```
nvarguscamerasrc
```

例如 GStreamer：

```
nvarguscamerasrc !
video/x-raw(memory:NVMM)
```

这表示：

```
视频帧存储在 NVMM 内存
```

数据结构通常是：

```
NvBufSurface
```

------

三、NvBufSurface 是什么

`NvBufSurface` 是 NVIDIA 多媒体缓冲结构。

简化结构：

```
NvBufSurface
 ├ surfaceList[]
 │   ├ width
 │   ├ height
 │   ├ pitch
 │   └ dataPtr
 ├ batchSize
 └ memType
```

每个 surface 就是一帧图像。

常见格式：

```
NV12
RGBA
YUV
```

------

四、NVMM 为什么 GPU 可以访问

NVMM 底层使用：

```
DMA buffer
```

可以被多个硬件共享：

```
ISP
GPU
Encoder
Decoder
```

因此：

```
不需要 CPU copy
```

------

五、第二步：NVMM → EGLImage

CUDA 不能直接处理 NVMM。

需要先转换为：

```
EGLImage
```

调用函数：

```cpp
NvBufSurfaceMapEglImage()
```

示例：

```cpp
NvBufSurfaceMapEglImage(surface, index);
```

结果：

```
NVMM → EGLImage
```

EGLImage 是一种 **GPU 共享图像对象**。

------

六、第三步：EGLImage → CUDA

然后把 EGLImage 注册到 CUDA：

```cpp
cudaGraphicsEGLRegisterImage()
```

示例：

```cpp
cudaGraphicsResource *cudaResource;

cudaGraphicsEGLRegisterImage(
    &cudaResource,
    eglImage,
    cudaGraphicsRegisterFlagsNone
);
```

现在 CUDA 已经能访问这个图像。

------

七、第四步：获取 CUDA 指针

接下来获取 CUDA frame：

```cpp
cudaGraphicsResourceGetMappedEglFrame()
```

示例：

```cpp
cudaEglFrame eglFrame;

cudaGraphicsResourceGetMappedEglFrame(
    &eglFrame,
    cudaResource,
    0,
    0
);
```

返回结构：

```
cudaEglFrame
```

里面包含：

```
CUDA pointer
pitch
width
height
```

------

八、CUDA 现在可以直接访问视频帧

此时 CUDA kernel 可以直接读取图像：

例如：

```cpp
uchar3* img = (uchar3*)eglFrame.frame.pPitch[0];
```

然后 GPU kernel：

```cpp
__global__ void preprocess(...)
```

做：

```
resize
normalize
color convert
```

全部在 GPU 上完成。

------

九、CUDA → TensorRT

预处理完成后：

```
tensor → TensorRT input buffer
```

TensorRT 推理：

```cpp
context->enqueueV2(...)
```

GPU 直接计算。

------

十、完整数据路径

完整流程：

```
Camera
  ↓
NVMM buffer
  ↓
NvBufSurface
  ↓
EGLImage
  ↓
CUDA pointer
  ↓
CUDA preprocess
  ↓
TensorRT inference
```

整个过程：

```
没有 CPU memcpy
```

------

十一、为什么这个 pipeline 很重要

如果不用 NVMM：

```
Camera → CPU → GPU
```

每帧都需要：

```
memcpy
```

例如：

```
1920×1080×3 ≈ 6MB
```

30fps：

```
180MB/s
```

CPU 压力很大。

NVMM pipeline：

```
0 copy
```

性能会提升很多。

------

十二、DeepStream 为什么能跑很多路视频

DeepStream pipeline：

```
decoder
 ↓
NVMM
 ↓
nvstreammux
 ↓
nvinfer
 ↓
nvtracker
 ↓
display
```

所有模块之间传递：

```
NvBufSurface
```

也就是：

```
NVMM
```

因此可以做到：

```
几十路视频推理
```

------

十三、Jetson 推理 pipeline 常见结构

很多 Jetson AI 项目：

```
Camera
 ↓
NVMM
 ↓
CUDA preprocess
 ↓
TensorRT
 ↓
Postprocess
 ↓
Display
```

特点：

```
全 GPU pipeline
```

------

十四、一句话理解 NVMM pipeline

最简单理解：

```
NVMM = Jetson 上 GPU 共享的视频帧内存
```

通过：

```
NVMM → EGLImage → CUDA
```

实现：

```
零拷贝视频推理
```



## **为什么很多 Jetson 项目推理速度慢，是因为 NV12 → RGB 转换？**

这个问题在 **Jetson + TensorRT 实际部署**中非常常见，很多项目推理慢并不是模型慢，而是卡在：

```text
NV12 → RGB
```

的图像格式转换上。这个步骤如果处理不好，会成为 **整个推理 pipeline 最大瓶颈之一**。下面系统讲清楚。

------

一、Jetson 摄像头输出为什么是 NV12

Jetson 摄像头（ISP）默认输出：

```text
NV12
```

这是视频领域常见格式。

NV12 结构：

```
Y plane
UV plane
```

具体：

```
YYYYYYYY
YYYYYYYY
YYYYYYYY
YYYYYYYY

UVUVUVUV
UVUVUVUV
```

含义：

| 分量 | 说明 |
| ---- | ---- |
| Y    | 亮度 |
| UV   | 色度 |

特点：

```
4:2:0 采样
```

即：

```
1 个 UV 对应 4 个像素
```

优点：

```
带宽小
编码效率高
```

所以摄像头、编码器都喜欢 NV12。

------

二、深度学习模型通常需要 RGB

神经网络输入通常是：

```
RGB
```

例如：

```
[3, H, W]
```

或者：

```
BGR
```

因此必须进行：

```
NV12 → RGB
```

转换。

------

三、NV12 → RGB 为什么慢

NV12 → RGB 转换涉及：

1 颜色空间变换

公式：

```
R = Y + 1.402(V-128)
G = Y - 0.344(U-128) - 0.714(V-128)
B = Y + 1.772(U-128)
```

每个像素都需要：

```
多个乘法
多个加法
```

------

2 数据布局变化

NV12：

```
planar
```

RGB：

```
interleaved
```

需要：

```
重排内存
```

------

3 分辨率较大

例如：

```
1920 × 1080
```

像素数量：

```
≈ 2M
```

30fps：

```
≈ 60M pixel/s
```

如果 CPU 做：

```
很容易成为瓶颈
```

------

四、很多项目的错误 pipeline

很多人写的代码：

```
Camera
 ↓
NV12
 ↓
CPU convert
 ↓
RGB
 ↓
CUDA
 ↓
TensorRT
```

问题：

```
CPU memcpy
CPU color convert
```

CPU 占用很高。

------

五、正确 pipeline（GPU转换）

推荐 pipeline：

```
Camera
 ↓
NVMM (NV12)
 ↓
CUDA
 ↓
NV12→RGB
 ↓
TensorRT
```

即：

```
GPU color convert
```

------

六、Jetson 官方方案：nvvidconv

GStreamer 提供：

```
nvvidconv
```

可以使用 GPU 做转换。

例如：

```bash
nvarguscamerasrc !
video/x-raw(memory:NVMM),format=NV12 !
nvvidconv !
video/x-raw(memory:NVMM),format=RGBA
```

特点：

```
GPU 转换
NVMM 保持
零拷贝
```

------

七、DeepStream 的做法

DeepStream pipeline：

```
decoder
 ↓
NV12
 ↓
nvstreammux
 ↓
nvvideoconvert
 ↓
RGBA
 ↓
nvinfer
```

所有转换：

```
GPU 完成
```

------

八、更高性能方法：CUDA kernel

很多高性能项目直接写 CUDA kernel：

```cpp
__global__ void nv12_to_rgb(...)
{
}
```

流程：

```
NV12
 ↓
CUDA kernel
 ↓
RGB float
 ↓
TensorRT input
```

这样可以：

```
一次完成
color convert
normalize
resize
```

减少：

```
memory access
```

------

九、TensorRT preprocess 优化

很多推理 pipeline 会把：

```
resize
normalize
color convert
```

合并成一个 kernel：

```
fused preprocess kernel
```

例如：

```
NV12 → RGB → float → normalize
```

一次完成。

------

十、为什么 NVIDIA 示例经常用 RGBA

很多 Jetson 示例使用：

```
RGBA
```

原因：

GPU 更适合处理：

```
4 channel aligned data
```

例如：

```
uchar4
```

访问更快。

------

十一、实际性能对比

假设 1080p 视频：

| 方法          | FPS   |
| ------------- | ----- |
| CPU NV12→RGB  | 20–40 |
| GPU nvvidconv | 200+  |
| CUDA kernel   | 300+  |

差距非常明显。

------

十二、Jetson 推理 pipeline 最优结构

推荐结构：

```
Camera
 ↓
NVMM NV12
 ↓
CUDA preprocess
    NV12→RGB
    resize
    normalize
 ↓
TensorRT
 ↓
postprocess
```

特点：

```
0 CPU copy
0 CPU color convert
```

------

十三、Jetson 推理性能三大瓶颈

很多项目慢不是模型问题，而是：

```
1 NV12 → RGB
2 resize
3 CPU memcpy
```

如果全部改成 GPU：

```
性能会提升数倍
```

------

十四、一句话总结

Jetson 推理 pipeline 最佳原则：

```
所有图像处理都在 GPU
```

避免：

```
CPU 参与图像处理
```

------



## **为什么很多 TensorRT 推理只有 50% GPU 利用率？**

这个问题是 **Jetson / CUDA / TensorRT 实际工程中最关键的性能问题之一**。很多项目会发现：

```text
TensorRT 推理很快
但 GPU 利用率只有 30%–50%
```

很多人以为是 **模型太轻**，但实际上常见原因是：

```text
GPU pipeline 没有并行
```

也就是 **没有利用 CUDA 的异步执行能力**。

------

一、最常见的错误 pipeline（串行执行）

很多推理代码是这样的逻辑：

```text
Frame1
 ↓
preprocess
 ↓
inference
 ↓
postprocess

Frame2
 ↓
preprocess
 ↓
inference
 ↓
postprocess
```

时间轴看起来是：

```
CPU: preprocess1 → preprocess2 → preprocess3
GPU:      infer1 → infer2 → infer3
```

GPU 大部分时间：

```
在等待 CPU
```

所以 GPU 利用率很低。

------

二、GPU 理想 pipeline（流水线）

正确的结构应该是 **流水线**：

```
Frame1 preprocess
Frame1 inference

Frame2 preprocess
Frame2 inference

Frame3 preprocess
Frame3 inference
```

时间轴：

```
CPU : preprocess1 preprocess2 preprocess3
GPU :        infer1       infer2       infer3
```

这样：

```
CPU 和 GPU 同时工作
```

------

三、CUDA 的核心机制：Stream

CUDA 提供：

```
cudaStream
```

用于实现 **异步执行**。

例如：

```cpp
cudaStream_t stream;
cudaStreamCreate(&stream);
```

然后 GPU 操作可以：

```
异步执行
```

例如：

```cpp
cudaMemcpyAsync(...)
kernel<<<...>>>(...)
context->enqueueV2(...)
```

------

四、TensorRT 的异步推理

TensorRT 推理函数：

```cpp
context->enqueueV2(...)
```

本身就是：

```
异步执行
```

如果使用 stream：

```cpp
context->enqueueV2(bindings, stream, nullptr);
```

GPU 会：

```
后台运行推理
```

CPU 可以继续处理下一帧。

------

五、理想推理 pipeline

高性能系统通常是：

```
Capture thread
 ↓
Preprocess thread
 ↓
Inference thread
 ↓
Postprocess thread
```

同时运行。

数据结构通常是：

```
ring buffer
```

例如：

```
frame queue
```

------

六、Jetson 推理常见 pipeline

一个高效 pipeline：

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
```

所有步骤：

```
GPU + async
```

CPU 只负责：

```
调度
```

------

七、为什么 GPU 利用率会低

常见原因：

1 CPU preprocess

例如：

```
cv::resize
cv::cvtColor
```

CPU 做图像处理。

GPU 等待。

------

2 memcpy 阻塞

如果使用：

```
cudaMemcpy
```

而不是：

```
cudaMemcpyAsync
```

CPU 会阻塞。

------

3 单 buffer

如果只有一个输入 buffer：

```
GPU 推理时
CPU 不能写入
```

形成等待。

------

八、解决方法：Double Buffer

很多推理系统使用：

```
double buffer
```

结构：

```
buffer0
buffer1
```

执行顺序：

```
Frame1 → buffer0 → inference
Frame2 → buffer1 → preprocess
Frame3 → buffer0 → preprocess
```

CPU 与 GPU 可以同时工作。

------

九、更高级：Triple Buffer

更高性能系统使用：

```
triple buffer
```

时间轴：

```
Frame1 preprocess
Frame1 inference
Frame1 postprocess

Frame2 preprocess
Frame2 inference
Frame2 postprocess
```

三个阶段：

```
并行执行
```

------

十、CUDA Graph（更高级优化）

最新 TensorRT / CUDA 优化会使用：

```
CUDA Graph
```

优点：

```
减少 kernel launch overhead
```

适合：

```
固定推理 pipeline
```

TensorRT 8+ 已支持。

------

十一、Jetson 推理性能最佳结构

理想 pipeline：

```
Camera thread
 ↓
NVMM
 ↓
CUDA preprocess kernel
 ↓
TensorRT enqueue
 ↓
CUDA postprocess kernel
 ↓
Display / network
```

所有 GPU 操作：

```
同一个 CUDA stream
```

或者：

```
多 stream pipeline
```

------

十二、GPU 利用率提升示例

一个真实案例：

原始 pipeline：

```
CPU preprocess
GPU inference
CPU postprocess
```

GPU 利用率：

```
40%
```

优化后：

```
CUDA preprocess
TensorRT async
CUDA postprocess
```

GPU 利用率：

```
85%+
```

FPS 提升：

```
2~3 倍
```

------

十三、一句话总结

很多 TensorRT 系统 GPU 利用率低，是因为：

```
pipeline 串行执行
```

真正高性能系统应该：

```
CPU 与 GPU 并行
GPU kernel 异步执行
多 buffer pipeline
```

