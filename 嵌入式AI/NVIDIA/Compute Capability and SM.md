## Compute Capability & SM 定义

 GPU 架构里一个**非常核心但经常被混淆的概念**：

- **Compute Capability（计算能力）**
- **SM（Streaming Multiprocessor）**

两者是 **不同层级的概念**，但在 CUDA / TensorRT / 编译时经常一起出现。

可以先用一句话理解：

| 概念               | 含义                 |
| ------------------ | -------------------- |
| Compute Capability | GPU **架构版本号**   |
| SM                 | GPU **内部计算单元** |

也就是说：

```text
Compute Capability = GPU架构版本
SM = GPU内部核心模块
```

**Compute Capability（计算能力）** 是 NVIDIA 定义的：

```text
GPU架构功能版本号
```

格式：

```text
major.minor
```

例如：

| GPU         | Compute Capability |
| ----------- | ------------------ |
| GTX1080     | 6.1                |
| RTX2080     | 7.5                |
| RTX3090     | 8.6                |
| Jetson Orin | 8.7                |
| H100        | 9.0                |

含义：

```text
这个 GPU 支持哪些 CUDA 功能
```

例如：

| 功能           | 需要 Compute Capability |
| -------------- | ----------------------- |
| FP16           | ≥ 5.3                   |
| Tensor Core    | ≥ 7.0                   |
| INT8 inference | ≥ 7.0                   |
| TF32           | ≥ 8.0                   |

所以 TensorRT 文档常写：

```text
GPU compute capability ≥ 7.0
```

意思是：

```text
支持 TensorCore 和 INT8
```

SM 是：

```text
Streaming Multiprocessor
```

中文：

```text
流式多处理器
```

它是 GPU 的 **基本计算单元**。

GPU 的结构其实是：

```
GPU
 ├── SM
 ├── SM
 ├── SM
 ├── SM
```

例如：

| GPU         | SM 数量 |
| ----------- | ------- |
| RTX3090     | 82      |
| Jetson Orin | 16      |
| A100        | 108     |

每个 SM 里面包含：

```
CUDA cores
Tensor cores
Warp scheduler
Registers
Shared memory
```

**SM 的内部结构（简化）**

一个 SM 大致结构：

```
SM
 ├─ CUDA cores
 ├─ Tensor cores
 ├─ Warp scheduler
 ├─ Shared memory
 ├─ Register file
```

例如 Ampere GPU：

一个 SM 包含：

| 组件            | 数量 |
| --------------- | ---- |
| CUDA cores      | 64   |
| Tensor cores    | 4    |
| Warp schedulers | 4    |

所以：

```
GPU性能 ≈ SM数量 × SM能力
```

------

 CUDA 编译时会看到 `sm_86`

很多 CUDA 代码编译时会看到：

```bash
nvcc -arch=sm_86
```

这里的 `sm_86` 表示：

```
compute capability 8.6
```

规则是：

```
sm_xy = compute capability x.y
```

例如：

| compute capability | sm    |
| ------------------ | ----- |
| 6.1                | sm_61 |
| 7.5                | sm_75 |
| 8.6                | sm_86 |
| 8.7                | sm_87 |

所以：

```text
sm = compute capability 的代码形式
```

------

为什么要区分 compute capability

因为不同 GPU 架构 **功能不同**。

例如：

| 架构   | compute capability | 特点       |
| ------ | ------------------ | ---------- |
| Pascal | 6.x                | FP16       |
| Volta  | 7.0                | TensorCore |
| Turing | 7.5                | INT8优化   |
| Ampere | 8.x                | TF32       |

CUDA 编译器需要知道：

```text
生成哪种 GPU 指令
```

例如：

```bash
nvcc -arch=sm_87
```

表示：

```text
生成适用于 Jetson Orin 的代码
```

------

为什么 TensorRT Engine 也和 SM 有关

TensorRT build engine 时会记录：

```
GPU architecture
SM version
kernel选择
```

例如：

```
sm_87 kernel
```

如果你：

```
RTX3090 build engine (sm_86)
↓
Jetson Orin run (sm_87)
```

可能会失败。

因为：

```
kernel 不兼容
```

所以 TensorRT engine 一般：

```text
必须在同架构 GPU 上 build
```

------

SM 数量决定 GPU 并行能力

GPU 的计算能力主要来自：

```
SM数量
```

例如：

| GPU            | SM数量 |
| -------------- | ------ |
| Jetson Orin NX | 16     |
| RTX3090        | 82     |
| A100           | 108    |

每个 SM 可以同时执行：

```
多个 warp
```

所以 GPU 可以同时运行：

```
几千个线程
```

------

为什么 CUDA 线程是 32 个一组

GPU 调度单位是：

```
warp
```

一个 warp：

```
32 threads
```

而 warp 运行在：

```
SM
```

所以执行结构是：

```
GPU
 ├ SM
 │  ├ warp
 │  │  ├ thread
```

最准确的理解是：

```
Compute Capability = GPU架构版本
SM = GPU计算单元
```

关系：

```
GPU
 ├ Compute Capability (架构版本)
 ├ SM × N
 │  ├ CUDA cores
 │  ├ Tensor cores
 │  └ Warp scheduler
```

GPU 架构不断升级。

例如：

```
Pascal → Volta → Turing → Ampere → Hopper
```

每一代：

```
SM结构不同
新功能不同
```

所以用：

```
compute capability
```

来区分 GPU 能力。

## **GPU → SM → Warp → Thread** 的结构系统

一、GPU 的整体结构

GPU 其实不是一个“单核处理器”，而是由 **很多计算单元组成的并行计算阵列**。

一个简化结构如下：

```
GPU
 ├── SM (Streaming Multiprocessor)
 │
 ├── SM
 │
 ├── SM
 │
 ├── SM
 │
 └── Global Memory
```

例如：

| GPU            | SM 数量 |
| -------------- | ------- |
| Jetson Orin NX | 16      |
| RTX3090        | 82      |
| A100           | 108     |

可以理解为：

```
GPU = 多个 SM 组成
```

------

二、SM（Streaming Multiprocessor）

SM 是：

```
GPU 的基本计算单元
```

每个 SM 内部包含多个组件：

```
SM
 ├── CUDA cores
 ├── Tensor cores
 ├── Warp scheduler
 ├── Registers
 ├── Shared memory
 └── L1 cache
```

例如 **Ampere 架构 SM**：

| 组件            | 数量 |
| --------------- | ---- |
| CUDA cores      | 64   |
| Tensor cores    | 4    |
| Warp schedulers | 4    |

因此 GPU 性能大致：

```
GPU算力 ≈ SM数量 × 每个SM算力
```

------

三、CUDA Core

CUDA core 是：

```
最基本的计算单元
```

类似 CPU 的 ALU。

可以执行：

```
加
减
乘
除
逻辑运算
```

例如：

RTX3090：

```
82 SM × 64 CUDA cores ≈ 5248 CUDA cores
```

------

四、Tensor Core

Tensor core 是：

```
专门用于矩阵运算的硬件
```

用于加速：

```
深度学习
矩阵乘法
卷积
```

例如：

```
A × B + C
```

TensorRT 和深度学习框架会大量使用：

```
Tensor Core
```

特别是：

```
FP16
INT8
```

推理。

------

五、Warp（GPU 调度单位）

GPU 执行线程时，不是单个线程执行，而是：

```
32个线程一组
```

这组线程叫：

```
Warp
```

结构：

```
Warp
 ├── thread 0
 ├── thread 1
 ├── thread 2
 ...
 └── thread 31
```

也就是说：

```
warp = 32 threads
```

GPU 调度单位是：

```
warp
```

而不是单个 thread。

------

六、为什么是 32 个线程

因为 GPU 设计成：

```
SIMT
```

即：

```
Single Instruction Multiple Threads
```

一个 warp 中：

```
32个线程执行同一条指令
```

例如：

```
a[i] = b[i] + c[i]
```

warp 会并行计算：

```
i = 0~31
```

------

七、Thread Block

CUDA 程序中还有一个概念：

```
Thread Block
```

结构：

```
Thread Block
 ├ warp
 ├ warp
 ├ warp
```

例如：

```
blockDim = 128
```

表示：

```
128 threads
```

实际 GPU 调度：

```
128 / 32 = 4 warp
```

------

八、完整 CUDA 执行结构

完整结构如下：

```
GPU
 ├── SM
 │    ├── Warp
 │    │    ├── Thread
 │    │    ├── Thread
 │    │    └── Thread
 │    │
 │    ├── Warp
 │    └── Warp
 │
 ├── SM
 │
 └── SM
```

执行关系：

```
Kernel
 ↓
Grid
 ↓
Block
 ↓
Warp
 ↓
Thread
```

------

九、CUDA Kernel 的执行

一个 CUDA kernel：

例如：

```cpp
__global__ void add(float *a, float *b, float *c)
{
    int i = threadIdx.x;
    c[i] = a[i] + b[i];
}
```

执行流程：

```
Kernel launch
 ↓
Grid
 ↓
Thread blocks
 ↓
Warps
 ↓
Threads
```

GPU 会：

```
把 block 分配到 SM
```

SM 再执行：

```
warp
```

------

十、为什么 GPU 适合深度学习

因为深度学习计算是：

```
大规模矩阵计算
```

例如：

```
C = A × B
```

GPU 可以：

```
成千上万线程并行
```

例如：

```
SM × warp × thread
```

远超 CPU 并行能力。

------

十一、Compute Capability 在这里的作用

Compute capability 决定：

```
SM 的结构
```

例如：

| 架构   | Compute Capability |
| ------ | ------------------ |
| Pascal | 6.x                |
| Volta  | 7.0                |
| Turing | 7.5                |
| Ampere | 8.x                |
| Hopper | 9.0                |

不同架构：

```
SM内部结构不同
TensorCore能力不同
```

例如：

```
Ampere TensorCore
支持 TF32
```

------

十二、TensorRT 与 SM 的关系

TensorRT build engine 时会：

```
选择适合当前 SM 的 kernel
```

例如：

```
sm_87 kernel
```

如果 GPU 不同：

```
kernel 不兼容
```

所以 TensorRT engine：

```
通常不能跨 GPU 使用
```

------

十三、总结一张结构图

最终关系：

```
GPU
 ├ Compute Capability (架构版本)
 │
 ├ SM × N
 │   ├ CUDA cores
 │   ├ Tensor cores
 │   ├ Warp scheduler
 │   └ Shared memory
 │
 ├ Warp
 │   └ 32 threads
 │
 └ Thread
```

最简单理解：

```
GPU = 多个 SM
SM = 多个 Warp
Warp = 32 Threads
```

------

##  CUDA kernel 线程数通常写成 **128 / 256 / 512**？

很好，这个问题其实涉及 **GPU 调度效率和 CUDA 编程的一个核心原则**。几乎所有 CUDA / TensorRT / 深度学习 kernel 都喜欢用：

```
128
256
512
1024
```

作为 **线程数量（threads per block）**，而很少看到：

```
37
73
150
```

这是因为 **GPU 的调度单位是 warp（32 threads）**。下面系统解释。

------

一、CUDA 线程调度的基本单位：Warp

GPU 不会单独调度一个 thread，而是调度：

```
warp
```

一个 warp：

```
32 threads
```

结构：

```
warp
 ├ thread0
 ├ thread1
 ├ ...
 └ thread31
```

GPU 的执行单位就是：

```
warp
```

而不是单个 thread。

------

二、如果线程不是 32 的倍数会发生什么

例如：

```
blockDim = 40
```

GPU 会分配：

```
ceil(40 / 32) = 2 warp
```

实际结构：

```
warp0 → thread0~31
warp1 → thread32~63
```

但真实线程只有：

```
40
```

于是：

```
warp1 只有 8 个线程工作
```

剩下：

```
24 个线程 idle
```

效率下降。

------

三、为什么常见线程数是 128 / 256

因为这些值刚好是：

```
32 × N
```

例如：

| 线程数 | warp 数 |
| ------ | ------- |
| 128    | 4 warp  |
| 256    | 8 warp  |
| 512    | 16 warp |
| 1024   | 32 warp |

这样：

```
所有 warp 都满负荷运行
```

不会浪费资源。

------

四、SM 的并行执行能力

每个 SM 可以同时执行 **多个 warp**。

例如 Ampere GPU：

```
每个 SM 可以同时调度 64 warp
```

所以 block 线程数如果是：

```
256 threads
```

就是：

```
8 warp
```

SM 可以同时运行多个 block。

------

五、为什么 block 不能太小

如果 block 太小，例如：

```
blockDim = 32
```

只有：

```
1 warp
```

SM 资源利用率低。

因为：

```
shared memory
register
scheduler
```

都没有充分利用。

------

六、为什么 block 不能太大

CUDA 规定：

```
threads per block ≤ 1024
```

如果 block 很大：

```
1024 threads
```

有时候会导致：

```
register 不够
shared memory 不够
```

SM 无法同时运行多个 block。

结果：

```
occupancy 下降
```

------

七、什么是 occupancy

occupancy 是：

```
SM 上活跃 warp 数
```

例如：

```
最大 64 warp
```

如果实际只有：

```
16 warp
```

occupancy：

```
25%
```

SM 很多计算单元会空闲。

------

八、为什么 256 是最常见选择

很多 CUDA kernel 默认：

```
blockDim = 256
```

原因：

```
256 = 8 warp
```

优点：

```
warp 数合理
register 使用适中
shared memory 不容易爆
occupancy 高
```

所以很多库（包括 TensorRT）默认：

```
256 threads per block
```

------

九、TensorRT kernel 为什么也这样

TensorRT 生成的 CUDA kernel 常见：

```
blockDim = 128
blockDim = 256
blockDim = 512
```

因为：

```
warp alignment
```

可以保证：

```
GPU 调度效率最高
```

------

十、举一个简单例子

假设：

```
1024 elements
```

线程设计：

方案1

```
blockDim = 256
gridDim = 4
```

每个 block：

```
256 threads
```

warp：

```
8 warp
```

运行效率很好。

------

方案2

```
blockDim = 150
gridDim = 7
```

warp：

```
ceil(150/32) = 5 warp
```

warp 利用率：

```
150 / 160 = 93%
```

部分线程浪费。

------

十一、GPU 并行结构总结

完整层级：

```
GPU
 ├ SM
 │   ├ Warp
 │   │   ├ 32 threads
 │   │
 │   └ Warp scheduler
 │
 └ Global memory
```

CUDA 执行层级：

```
Kernel
 ↓
Grid
 ↓
Block
 ↓
Warp
 ↓
Thread
```

------

十二、一句话记忆

最重要原则：

```
threads per block = 32 × N
```

通常选择：

```
128
256
512
```

这样可以：

```
充分利用 warp
提高 SM occupancy
提高 GPU 利用率
```

------

十三、一个很多人不知道但非常重要的事实

在 GPU 上：

```
线程数量 ≠ 性能
```

真正影响性能的是：

```
warp 利用率
SM occupancy
memory bandwidth
```

所以 CUDA kernel 调优时，通常会调整：

```
block size
grid size
shared memory
register usage
```



## **为什么 GPU 计算很快，但很多 kernel 却被 memory bandwidth 限制？**

这个问题是 **GPU 性能分析里最核心的概念之一**。很多人以为 GPU 慢是因为 **算力不够（compute bound）**，但在深度学习推理和 CUDA 程序中，很多 kernel 实际上是：

```text
memory bound
```

也就是：

```text
受内存带宽限制，而不是计算能力限制
```

------

一、GPU 的两种性能瓶颈

GPU 程序通常有两种瓶颈：

| 类型          | 含义         |
| ------------- | ------------ |
| Compute bound | 计算能力限制 |
| Memory bound  | 内存带宽限制 |

可以理解为：

```
程序运行时间 =
max(计算时间, 内存访问时间)
```

如果：

```
内存访问时间 > 计算时间
```

程序就是：

```
memory bound
```

------

二、GPU 算力 vs 内存带宽

以 RTX3090 为例：

GPU 算力

```
≈ 35 TFLOPS
```

也就是说：

```
每秒 35000000000000 次浮点运算
```

GPU 显存带宽

```
936 GB/s
```

意味着：

```
每秒最多读取 936GB 数据
```

------

三、一个简单例子

假设一个 kernel：

```
c[i] = a[i] + b[i]
```

每次计算：

需要读取：

```
a[i] → 4 bytes
b[i] → 4 bytes
```

写入：

```
c[i] → 4 bytes
```

总共：

```
12 bytes
```

但计算只有：

```
1 次加法
```

于是：

```
计算量很小
内存访问很多
```

这个 kernel 就是：

```
memory bound
```

------

四、深度学习中 memory bound 的操作

很多深度学习操作其实不是计算密集型。

例如：

| 操作        | 瓶颈   |
| ----------- | ------ |
| ReLU        | memory |
| Add         | memory |
| Concat      | memory |
| Reshape     | memory |
| Elementwise | memory |

原因：

```
计算很少
数据搬运很多
```

------

五、真正 compute heavy 的操作

只有少数操作是：

```
compute bound
```

例如：

| 操作      | 特点         |
| --------- | ------------ |
| GEMM      | 大量矩阵乘法 |
| Conv      | 大量乘加     |
| Attention | 矩阵乘       |

这些操作：

```
计算量非常大
```

例如：

```
C = A × B
```

需要：

```
N³ 运算
```

------

六、为什么 TensorCore 可以加速

TensorCore 专门优化：

```
矩阵乘法
```

例如：

```
A(16×16) × B(16×16)
```

TensorCore 可以：

```
一次完成
```

所以：

```
Conv
GEMM
Attention
```

都能受益。

------

七、为什么 TensorRT 会做 layer fusion

TensorRT 一个重要优化是：

```
kernel fusion
```

例如：

原始网络：

```
Conv
BatchNorm
ReLU
```

如果不融合：

```
global memory write
global memory read
global memory write
global memory read
```

很多内存访问。

TensorRT 会变成：

```
Conv+BN+ReLU kernel
```

这样：

```
数据只读写一次
```

大幅减少：

```
memory bandwidth
```

------

八、为什么 elementwise 很慢

例如：

```
y = x * 2
```

每个元素：

```
读取 x
乘法
写入 y
```

但乘法：

```
几乎不耗计算资源
```

主要时间花在：

```
读取显存
写入显存
```

所以 GPU 利用率可能只有：

```
10% ~ 20%
```

------

九、Memory hierarchy

GPU 内存分层：

```
Registers
↓
Shared memory
↓
L1 cache
↓
L2 cache
↓
Global memory
```

访问速度：

| 类型          | 速度 |
| ------------- | ---- |
| Register      | 最快 |
| Shared memory | 很快 |
| L1/L2         | 中等 |
| Global memory | 最慢 |

优化 CUDA kernel 时，会尽量：

```
减少 global memory
使用 shared memory
```

------

十、为什么 shared memory 很重要

例如矩阵乘法：

```
C = A × B
```

如果直接访问 global memory：

```
每次乘法都读显存
```

非常慢。

优化方法：

```
把 A 和 B 读到 shared memory
```

然后：

```
SM 内重复使用
```

这样可以减少：

```
global memory 访问
```

------

十一、TensorRT 的 memory 优化

TensorRT 在 build engine 时会做：

1 memory reuse

例如：

```
Layer1 output
Layer2 input
```

TensorRT 会：

```
复用 buffer
```

减少显存。

------

2 kernel fusion

减少：

```
global memory write/read
```

------

3 tensor layout

改变 tensor 排列：

```
NCHW → CHW32
```

提高：

```
memory coalescing
```

------

十二、什么是 memory coalescing

GPU 最喜欢：

```
连续内存访问
```

例如：

```
thread0 → a[0]
thread1 → a[1]
thread2 → a[2]
```

这样：

```
一次内存读取
```

如果访问：

```
thread0 → a[0]
thread1 → a[1000]
thread2 → a[2000]
```

就会：

```
很多次内存访问
```

性能下降。

------

十三、深度学习推理为什么很多是 memory bound

因为：

```
模型越来越轻量
```

例如：

```
MobileNet
EfficientNet
```

特点：

```
depthwise conv
elementwise
```

计算减少。

但：

```
内存访问不变
```

于是：

```
memory bound
```

------

十四、TensorRT 优化的核心目标

TensorRT 本质上是在：

```
减少 memory traffic
```

方法包括：

```
kernel fusion
tensor layout
memory reuse
kernel selection
```

这样可以：

```
提高 GPU 利用率
```

------

十五、一句话总结

GPU 性能很多时候不是被：

```
算力
```

限制，而是被：

```
memory bandwidth
```

限制。

所以 CUDA / TensorRT 优化核心是：

```
减少显存访问
```

而不是单纯：

```
增加计算
```



## **为什么 GPU 的 global memory 明明 900GB/s，但很多程序只有 100GB/s？**

这个问题是 **GPU 性能优化里最核心、但很多人没有真正理解的部分**。
理论上 GPU 的显存带宽很高，例如：

| GPU         | 显存带宽  |
| ----------- | --------- |
| RTX3090     | 936 GB/s  |
| A100        | 1555 GB/s |
| Jetson Orin | ~204 GB/s |

但实际程序中经常只能看到：

```text
50–150 GB/s
```

甚至更低。原因主要来自 **三个关键因素**：

```
memory coalescing
warp 访问模式
shared memory bank conflict
```

------

一、Memory Coalescing（内存合并访问）

GPU 读取显存时最理想的情况是：

```
一个 warp（32 threads）
连续读取一段内存
```

例如：

```
thread0 → a[0]
thread1 → a[1]
thread2 → a[2]
...
thread31 → a[31]
```

访问模式：

```
a[0..31]
```

GPU 可以：

```
一次内存事务完成
```

这叫：

```
memory coalesced access
```

带宽利用率接近：

```
100%
```

------

二、非连续访问会发生什么

如果 warp 访问模式是：

```
thread0 → a[0]
thread1 → a[1000]
thread2 → a[2000]
thread3 → a[3000]
```

地址非常分散。

GPU 就必须：

```
执行多次 memory transaction
```

例如：

```
32 次
```

结果：

```
带宽利用率大幅下降
```

可能变成：

```
10% ~ 20%
```

------

三、Warp 访问模式的重要性

因为 GPU 调度单位是：

```
warp = 32 threads
```

所以显存访问是：

```
warp 级别
```

如果 warp 中线程访问模式不好：

```
memory access pattern
```

就会严重降低性能。

------

四、Stride Access 问题

一个常见错误是 **stride 访问**。

例如二维数组：

```
matrix[row][col]
```

如果线程这样访问：

```
thread0 → matrix[0][0]
thread1 → matrix[1][0]
thread2 → matrix[2][0]
thread3 → matrix[3][0]
```

实际上访问的是：

```
每一行首元素
```

在内存中间隔很大：

```
stride access
```

结果：

```
每个线程触发一次显存读取
```

性能很差。

正确方式通常是：

```
thread0 → matrix[0][0]
thread1 → matrix[0][1]
thread2 → matrix[0][2]
```

这样是：

```
连续访问
```

------

五、Shared Memory Bank Conflict

GPU 的 shared memory 被划分为：

```
32 banks
```

每个 bank 可以：

```
同时服务一个线程
```

理想情况：

```
thread0 → bank0
thread1 → bank1
thread2 → bank2
```

这样：

```
并行访问
```

------

六、Bank Conflict 是什么

如果多个线程访问同一个 bank：

```
thread0 → bank0
thread1 → bank0
thread2 → bank0
```

GPU 必须：

```
串行执行
```

例如：

```
32 次访问
```

性能会下降：

```
32 倍
```

这就是：

```
shared memory bank conflict
```

------

七、为什么矩阵乘法要用 shared memory

矩阵乘法：

```
C = A × B
```

如果直接访问 global memory：

```
每次乘法
都读显存
```

非常慢。

优化方式：

```
block 把 A 和 B
加载到 shared memory
```

然后：

```
SM 内重复使用
```

这样可以：

```
减少 global memory 访问
```

------

八、TensorRT 如何避免 memory bottleneck

TensorRT 在构建 engine 时会做很多优化：

1 Kernel Fusion

例如：

```
Conv
BatchNorm
ReLU
```

融合为：

```
ConvBNReLU kernel
```

减少：

```
memory write
memory read
```

------

2 Tensor Layout 优化

例如：

```
NCHW → CHW32
```

让 warp 访问：

```
连续内存
```

提高：

```
memory coalescing
```

------

3 Kernel Tactic Selection

TensorRT 会测试多个 kernel：

```
不同 tile size
不同 memory layout
```

选择：

```
带宽利用率最高
```

------

九、深度学习中常见 memory bound 操作

很多操作其实是：

```
memory bound
```

例如：

| 操作    | 原因        |
| ------- | ----------- |
| ReLU    | 读写多      |
| Add     | elementwise |
| Concat  | 数据复制    |
| Reshape | 内存操作    |

这些操作：

```
计算很少
内存访问很多
```

------

十、为什么卷积更容易 compute bound

卷积操作：

```
Conv
```

包含：

```
大量乘加运算
```

例如：

```
3×3×256×256
```

计算量非常大。

GPU 可以：

```
充分利用 TensorCore
```

所以：

```
compute bound
```

------

十一、为什么 TensorRT 可以比 PyTorch 快

TensorRT 优化重点就是：

```
减少 memory traffic
```

通过：

```
layer fusion
memory reuse
tensor layout
kernel tuning
```

让 GPU：

```
更少访问显存
```

性能就会提高。

------

十二、GPU 性能优化核心公式

GPU kernel 时间：

```
T = max(Tcompute , Tmemory)
```

如果：

```
Tmemory > Tcompute
```

就是：

```
memory bound
```

优化方法就是：

```
减少 memory access
```

------

十三、一句话总结

很多 GPU 程序慢，不是因为：

```
算力不够
```

而是因为：

```
显存访问效率太低
```

真正的优化核心是：

```
memory access pattern
```

------



## **为什么 GPU 可以同时运行几十万个线程，而 CPU 只能运行几十个线程？**

这个问题其实是 **理解 GPU 架构最关键的一步**。
很多人第一次学 CUDA 时都会问：**为什么 GPU 可以同时跑几十万线程，而 CPU 只能跑几十个线程？**

核心原因是 **设计目标完全不同**：

| 处理器 | 设计目标           |
| ------ | ------------------ |
| CPU    | 低延迟、复杂控制   |
| GPU    | 高吞吐、大规模并行 |

一、CPU 的设计思想

CPU 的目标是：

```text
尽可能快地完成单个任务
```

所以 CPU 会做很多复杂设计：

CPU 内部结构大致：

```
CPU Core
 ├ Branch Predictor
 ├ Out-of-order execution
 ├ Large cache
 ├ Complex pipeline
 ├ Speculative execution
 └ Vector unit
```

特点：

| 特点         | 作用             |
| ------------ | ---------------- |
| 分支预测     | 提前猜测程序路径 |
| 乱序执行     | 提高指令效率     |
| 大缓存       | 减少内存访问     |
| 复杂控制逻辑 | 提高单线程性能   |

因此 CPU 核心：

```
非常复杂
非常昂贵
```

所以 CPU 核心数量通常：

| CPU    | 核心数 |
| ------ | ------ |
| 普通PC | 8~16   |
| 服务器 | 32~128 |

------

二、GPU 的设计思想

GPU 的目标是：

```text
同时处理大量相同计算
```

例如：

```
矩阵运算
图像像素处理
神经网络
```

所以 GPU 设计成：

```
大量简单计算单元
```

结构类似：

```
GPU
 ├ SM
 │   ├ CUDA core
 │   ├ CUDA core
 │   ├ CUDA core
 │   └ CUDA core
 ├ SM
 ├ SM
 └ SM
```

特点：

| 特点     | 作用         |
| -------- | ------------ |
| 简单控制 | 减少硬件成本 |
| 小缓存   | 节省面积     |
| 大量核心 | 提供并行     |

例如：

| GPU     | CUDA cores |
| ------- | ---------- |
| RTX3090 | 10496      |
| A100    | 6912       |

------

三、CPU vs GPU 架构对比

一个经典图可以理解：

### CPU

```
CPU die
 ├ Control logic
 ├ Cache
 ├ Cache
 └ Few ALU
```

### GPU

```
GPU die
 ├ ALU
 ├ ALU
 ├ ALU
 ├ ALU
 ├ ALU
 ├ ALU
 └ Small control
```

GPU 把更多面积用来做：

```
算术单元
```

------

四、线程模型差异

CPU

线程模型：

```
MIMD
```

意思是：

```
Multiple Instruction
Multiple Data
```

每个线程：

```
执行不同程序
```

适合：

```
操作系统
数据库
Web服务
```

------

GPU

线程模型：

```
SIMT
```

意思是：

```
Single Instruction
Multiple Threads
```

例如：

```
warp = 32 threads
```

执行：

```
同一条指令
```

例如：

```
a[i] = b[i] + c[i]
```

GPU 同时计算：

```
i = 0~31
```

------

五、GPU 为什么能跑几十万线程

关键是：

```
线程非常轻量
```

GPU thread 只包含：

```
寄存器
少量状态
```

没有：

```
复杂调度
复杂上下文
```

所以 GPU 可以创建：

```
数十万个线程
```

例如：

```
kernel<<<grid, block>>>
```

可能产生：

```
100000 threads
```

GPU 会：

```
按 warp 调度
```

------

六、GPU 如何隐藏内存延迟

GPU 有一个非常关键的机制：

```
warp scheduling
```

当一个 warp 访问显存时：

```
需要等待
```

GPU 会立刻：

```
切换到另一个 warp
```

例如：

```
warp0 等待 memory
warp1 运行
warp2 运行
warp3 运行
```

这样 GPU 可以：

```
隐藏 memory latency
```

------

七、为什么 GPU 需要大量线程

因为显存访问延迟很高：

| 内存类型      | 延迟           |
| ------------- | -------------- |
| Register      | 1 cycle        |
| Shared memory | ~20 cycles     |
| Global memory | 400~800 cycles |

如果只有少量线程：

```
GPU 会一直等待内存
```

如果有很多 warp：

```
可以不断切换
```

保证 GPU 不闲着。

------

八、CUDA 线程执行结构

CUDA kernel 执行层级：

```
Kernel
 ↓
Grid
 ↓
Block
 ↓
Warp
 ↓
Thread
```

例如：

```
blockDim = 256
gridDim = 400
```

线程数量：

```
256 × 400 = 102400 threads
```

GPU 会：

```
把 block 分配给 SM
```

SM 再执行：

```
warp
```

------

九、GPU 为什么不适合复杂逻辑

因为 GPU 的设计是：

```
SIMT
```

如果 warp 中线程走不同分支：

```cpp
if(x > 0)
```

可能发生：

```
thread0 true
thread1 false
```

GPU 会：

```
先执行 true
再执行 false
```

叫做：

```
warp divergence
```

性能下降。

------

十、为什么深度学习特别适合 GPU

因为深度学习计算是：

```
矩阵运算
```

例如：

```
Conv
Matmul
Attention
```

特点：

```
大量重复计算
逻辑简单
并行度高
```

非常适合：

```
GPU
```

------

十一、TensorRT 正是利用 GPU 特性

TensorRT 的优化目标就是：

```
最大化 GPU 并行度
```

方法包括：

```
kernel fusion
tensor layout
warp-friendly kernels
memory reuse
```

最终目的：

```
让 GPU 所有 SM 都忙起来
```

------

十二、最重要的一句话总结

CPU 和 GPU 的核心区别：

```
CPU = 少量强大核心
GPU = 大量简单核心
```

CPU 追求：

```
低延迟
```

GPU 追求：

```
高吞吐
```

------

