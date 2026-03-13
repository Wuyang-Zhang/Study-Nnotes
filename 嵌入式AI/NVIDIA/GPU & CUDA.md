## GPU 内存体系整体结构

典型 CUDA 内存层级：

```text
CPU RAM
   │
   │ PCIe
   │
Pinned Memory
   │
   │ cudaMemcpy
   │
GPU Global Memory (VRAM)
   │
   │
L2 Cache
   │
   │
L1 Cache / Texture Cache
   │
   │
Shared Memory
   │
   │
Registers
```

越往下, 速度更快，容量更小

### Register（寄存器）

位置：每个 CUDA thread 私有，特点：

|属性|说明|
|---|---|
|速度|最快|
|延迟|~1 cycle|
|大小|非常小|

示例：

```cpp
__global__ void kernel(float *a)
{
    int idx = threadIdx.x;

    float x = a[idx];   // x 存在 register
}
```

寄存器用于：

```text
中间变量
临时计算
```

如果寄存器不够：spill → local memory。性能会下降。

### Shared Memory

Shared Memory（共享内存），位置：SM (Streaming Multiprocessor)

特点：

|属性|说明|
|---|---|
|共享范围|同一个 block|
|速度|非常快|
|延迟|~20 cycles|

示例：

```cpp
__shared__ float tile[32][32];
```

用途：

```text
线程之间共享数据
矩阵计算
卷积
```

例如：

```text
矩阵乘法
卷积
attention
```

都会用 shared memory。

### L1 Cache

每个 SM 有：L1 Cache

作用：缓存 global memory 数据

特点：

|属性|说明|
|---|---|
|自动管理|是|
|开发者控制|否|

### L2 是：GPU 全局共享缓存

结构：

```text
SM1
SM2
SM3
  │
  │
 L2 Cache
  │
  │
Global Memory
```

特点：

|属性|说明|
|---|---|
|所有 SM 共享|是|
|容量|几 MB|

### Global Memory

Global Memory（GPU显存）也叫：VRAM（Video Random Access Memory，视频随机存取存储器 / 显存：GPU 上专门用于图形和计算的数据存储器，即显卡的内存）

|属性|VRAM（显存）|RAM（系统内存）|
|---|---|---|
|位置|GPU 上|CPU 主板上|
|带宽|非常高|较低|
|延迟|较高|较低|
|用途|GPU计算|CPU计算|


典型带宽：所以 GPU 才能进行：大规模并行计算

|类型|带宽|
|---|---|
|DDR5 RAM|~50 GB/s|
|GDDR6X VRAM|~1000 GB/s|
VRAM 常见类型

不同 GPU 使用不同显存技术：

| 类型   | 用途         |
| ------ | ------------ |
| GDDR6  | 游戏 GPU     |
| GDDR6X | 高端显卡     |
| HBM    | 数据中心 GPU |

| GPU      | 显存类型 |
| -------- | -------- |
| RTX 4090 | GDDR6X   |
| A100     | HBM2e    |
| H100     | HBM3     |

在 CUDA / TensorRT 里，VRAM通常叫：Global Memory

例如：cudaMalloc()，就是：在 VRAM 里分配内存。用于存储：模型
输入数据、中间计算、输出结果。

例如：

|GPU|显存|
|---|---|
|RTX4090|24GB|
|A100|80GB|
|Jetson Orin|16GB|

特点：

|属性|说明|
|---|---|
|容量|很大|
|延迟|高|
|带宽|很高|

典型带宽：

```text
500 GB/s
1000 GB/s
```

但延迟：400–800 cycles

所以 CUDA 优化核心原则：减少 global memory 访问

Pinned Memory（页锁定内存），这是：CPU 内存

但：page locked

通过：cudaMallocHost()申请。

结构：

```text
CPU RAM (Pinned)
      │
      │ DMA
      │
GPU Global Memory
```

优点：

```text
DMA 直接访问
更快 memcpy
```

典型速度：

|类型|带宽|
|---|---|
|普通 RAM|6 GB/s|
|Pinned RAM|12 GB/s|

### Unified Memory

CUDA 还有一种：cudaMallocManaged()，叫：Unified Memory

特点：CPU GPU 共享地址

结构：

```text
CPU
 │
 │ page migration
 │
GPU
```

优点：代码简单

缺点：性能不可控

AI 推理一般：不用

TensorRT 推理时内存结构

TensorRT pipeline：

```text
CPU
 │
 │ pinned memory
 │
cudaMemcpyAsync
 │
 │
GPU global memory
 │
 │
TensorRT kernels
 │
 │
workspace memory
 │
 │
output buffer
 │
 │
cudaMemcpyAsync
 │
CPU
```

关键 buffer：

```text
input buffer
output buffer
workspace
intermediate tensor
```

|层级|速度|大小|
|---|---|---|
|Register|⭐⭐⭐⭐⭐|极小|
|Shared Memory|⭐⭐⭐⭐|小|
|L1 Cache|⭐⭐⭐⭐|小|
|L2 Cache|⭐⭐⭐|中|
|Global Memory|⭐⭐|大|
|CPU RAM|⭐|很大|

CUDA kernel 优化核心是：

1 减少 global memory 访问

多用：shared memory、register

2 合并内存访问（coalesced access）

让线程：连续读取内存

3 减少 CPU ↔ GPU copy

尽量：GPU pipeline

TensorRT 能这么快，因为它做了：kernel fusion

例如：

```text
Conv
BatchNorm
ReLU
```

变成：一个 kernel减少：global memory 读写

真正的 AI 推理瓶颈很多真实系统：

```text
GPU inference        1 ms
CPU preprocess       4 ms
CPU-GPU copy         3 ms
```

所以优化方向是：减少数据移动，而不是：提升 GPU FLOPS

## 显存碎片

GPU 有 24GB VRAM，但模型到 18GB 就 OOM 了

这通常不是显存不够，而是 **显存碎片（memory fragmentation）**。显存并不是一整块连续空间，很多人以为 GPU 显存是：

```text
[ 24 GB 连续空间 ]
```

但实际情况更像：

```text
|----2GB----|--1GB--|----4GB----|--0.5GB--|---6GB---|---3GB---|
```

也就是：显存被很多块分割。因为程序不断：

```text
cudaMalloc
cudaFree
```

为什么会出现碎片，GPU 内存分配类似：malloc / free

例如：第一步申请：8GB

显存：

```text
|------8GB------|--------16GB--------|
```

第二步，再申请：6GB

显存：

```text
|------8GB------|------6GB------|----10GB----|
```

第三步，释放 8GB

```text
|  free 8GB |------6GB------|----10GB----|
```

第四步，再申请：9GB

这时候问题来了：free 8GB，free 10GB

但没有：连续 9GB。所以：cudaMalloc 失败，即使：8 + 10 = 18GB，仍然 OOM。

深度学习为什么容易碎片化？

因为模型推理 / 训练会：不断申请：

```text
tensor
workspace
activation
temporary buffer
```

例如：

```text
conv output
attention matrix
temporary workspace
```

这些 tensor 生命周期不同：创建 → 使用 → 释放。所以显存会：反复切割

PyTorch 为什么有缓存分配器？

PyTorch 使用：CUDA caching allocator

机制是：申请一大块显存、自己管理子分配

例如：cudaMalloc 8GB

然后 PyTorch 内部：

```text
split → tensor
reuse → tensor
```

这样可以避免：频繁 cudaMalloc，也减少碎片。

 `torch.cuda.empty_cache()` 有用，这个函数会：把未使用显存还给 driver。也就是：清理缓存。但它不会：释放正在使用的 tensor

TensorRT 如何避免碎片？TensorRT 在 build engine 时会计算：

```text
最大 workspace
最大 tensor size
```

推理时：预分配所有内存

结构：

```text
| input buffer |
| output buffer |
| workspace |
| intermediate tensors |
```

这样：推理过程中不再 malloc，所以：几乎没有碎片

为什么推理比训练更稳定？

训练：

```text
tensor shape
batch size
可能变化
```

推理：shape 固定，memory layout 固定，所以：TensorRT 非常稳定

显存碎片的真实例子：例如：GPU：24GB VRAM，当前状态：

```text
|4GB|3GB|2GB|5GB|1GB|3GB|6GB|
```

总空闲：15GB，但最大连续块：6GB，如果申请：8GB。就会：OOM

### 解决碎片的常见办法

方法1：重启程序。因为：显存重新整理

方法2：减少：频繁 malloc/free

方法3：使用：memory pool

方法4：TensorRT / CUDA：提前分配 buffer

一个工程经验（非常重要），很多 AI 推理系统性能差的原因是：推理循环里 cudaMalloc

正确写法应该是：

```text
程序初始化
    cudaMalloc

推理循环
    reuse buffer
```

GPU OOM 不一定是显存不够，而可能是显存碎片导致没有足够的连续空间。

## Memory Coalescing（内存合并访问）

为什么 GPU 有 1000GB/s 显存带宽，但 kernel 仍然“显存瓶颈”？

很多时候 GPU kernel 慢，不是因为显存带宽不够，而是因为 **访问方式不对**。

GPU 的显存带宽确实非常大

| GPU     | 显存带宽   |
| ------- | ---------- |
| RTX4090 | ~1000 GB/s |
| A100    | ~2000 GB/s |

看起来：带宽非常夸张。但问题是：GPU 只有在访问模式正确时，才能用满带宽。否则可能只用到：5% - 20%。

GPU 是按“warp”访问内存的，CUDA 的执行单位是：warp。一个 warp：32 个线程。这 32 个线程 **一起执行同一条指令**。

### Warp 访问显存的方式

假设代码：

```
data[idx] = input[idx];
```

线程访问：

```
thread0 → data[0]
thread1 → data[1]
thread2 → data[2]
...
thread31 → data[31]
```

访问地址：0 1 2 3 4 ... 31

这是：连续内存访问。GPU 可以：一次 memory transaction 读取：128 bytes。这叫：Coalesced Memory Access（合并访问），效率最高。

#### 错误访问模式

如果线程访问：

```
thread0 → data[0]
thread1 → data[100]
thread2 → data[200]
thread3 → data[300]
```

访问地址：0 100 200 300 ...

这叫：stride access，GPU 需要：32 次 memory transaction，效率下降：32 倍

### 示意图

#### 正确访问（coalesced）

```
warp threads
 ↓
[0][1][2][3][4][5][6]...[31]
```

GPU：1 次显存读取

#### 错误访问（non-coalesced）

```
warp threads
 ↓
[0]   [100]   [200]   [300]
```

GPU：32 次显存读取

为什么 GPU 会这样设计？因为 GPU 是：

```
SIMT (Single Instruction Multiple Thread)
```

32 个线程：同时执行。GPU 硬件希望：一次读取一整块连续数据

这样带宽利用率最高。

真实性能差距：同样的 kernel：

| 访问模式  | 带宽      |
| --------- | --------- |
| coalesced | ~900 GB/s |
| random    | ~50 GB/s  |

差：18 倍

深度学习为什么要 tensor 连续？例如 PyTorch：

```
tensor.is_contiguous()
```

原因就是：保证 memory coalescing，否则 kernel 会：变慢。

典型 CUDA 优化策略，为了保证 coalescing，通常：

1 让线程访问连续地址

例如：

```
idx = blockIdx.x * blockDim.x + threadIdx.x
```

2 使用 shared memory 做数据重排

例如：

```
global memory → shared memory → compute
```

3 避免 stride 访问

例如：

错误：

```
data[i * stride]
```

为什么 Transformer 非常吃显存带宽？

因为 attention 计算：Q × K^T，访问模式复杂：matrix tiles。如果优化不好：memory bound。所以才有：FlashAttention，本质就是：优化 memory access

**GPU 性能很多时候不是算力瓶颈，而是内存访问模式瓶颈。**关键原则：让 32 个线程访问连续内存
## Tensor Core

 **为什么 GPU 有几十 TFLOPS 算力，但深度学习还必须使用 Tensor Core**。这个问题和 **Roofline Model + 算术强度**直接相关。
先理解 TFLOPS 是怎么来的，GPU 宣称的算力，例如：

|GPU|FP32算力|
|---|---|
|RTX4090|~82 TFLOPS|
|A100|~19.5 TFLOPS|

意思是：每秒能做多少次浮点计算

例如：1 TFLOP = 10^12 FLOPs

但这个数字成立有一个前提：计算单元必须一直有数据可算

否则算力就发挥不出来。

---

普通 CUDA Core 的问题:传统 CUDA Core 结构大致是：

```text
load data → register → compute → store result
```

也就是：

```text
global memory → compute → global memory
```

问题是：显存访问很慢

例如：

|类型|延迟|
|---|---|
|Register|~1 cycle|
|Shared memory|~20 cycles|
|Global memory|400~800 cycles|

所以 GPU 经常：在等待数据

而不是：在计算

---

矩阵乘法的真实计算过程，深度学习核心计算：
$C = A \times B$  

如果直接写 CUDA kernel：每次计算一个元素

流程：

```text
读 A
读 B
计算
写 C
```

这样算术强度不够高。

Tensor Core 的核心思想:Tensor Core 的设计目标：**一次加载数据，多次重复计算**

例如一个 tile：

```text
16 × 16 matrix multiply
```

Tensor Core 可以：一次完成 256 次乘加

也就是：D = A × B + C，在硬件里直接完成。

为什么速度会提升?Tensor Core 的优势：

1 减少内存访问

普通计算：读取 → 计算 → 写回

Tensor Core：tile load → 多次计算 → 写回

数据被：重复利用

算术强度提高。

---

2 专用矩阵乘法单元

普通 CUDA Core：一次算 1 个乘加

Tensor Core：一次算 256 个

吞吐量大幅提升。

真实算力对比，例如 A100：

|类型|算力|
|---|---|
|FP32 CUDA Core|~19 TFLOPS|
|Tensor Core FP16|~312 TFLOPS|
|Tensor Core BF16|~312 TFLOPS|

差：16倍

为什么 AI 可以用低精度？神经网络对精度要求没那么高：

例如：

```text
FP32
FP16
BF16
INT8
```

Tensor Core 可以支持：

|精度|用途|
|---|---|
|FP16|训练|
|BF16|训练|
|INT8|推理|
|FP8|最新 AI|

这样：吞吐量更高

TensorRT 为什么特别快？TensorRT 在 build engine 时会：

1 Layer fusion

例如：

```text
Conv
BatchNorm
ReLU
```

变成：一个 kernel

减少显存访问。

2 Tensor Core kernel

TensorRT 会选择：最适合 Tensor Core 的 kernel

例如：

```text
WMMA
CUTLASS
Tensor Core GEMM
```

---

3 最优 tile 大小

TensorRT 会自动选择：

```text
block size
warp size
tile size
```

最大化：Tensor Core 使用率

为什么 PyTorch 有时没那么快？PyTorch 默认：通用 kernel

TensorRT：针对模型结构生成最优 kernel

所以：TensorRT inference 通常 2-10× 更快

Tensor Core 的本质是：**通过 tile 计算 + 数据复用，提高算术强度，让 GPU 算力真正发挥出来。**

完整 GPU AI 计算流程

深度学习 kernel 优化核心就是：

```text
global memory
      ↓
shared memory
      ↓
register
      ↓
Tensor Core
```

通过：

```text
tile
reuse
fusion
```

减少：global memory 访问

## Tile

这是 GPU / Tensor Core / CUDA 优化里的两个非常核心的概念。很多深度学习 kernel（如 **GEMM、Conv、Attention、FlashAttention**）都在使用它们。

**Tile（瓦片 / 块）** 的意思是：**把一个大矩阵切成很多小块进行计算**

例如一个矩阵乘法：
$C = A \times B$
]

如果矩阵是：1024 × 1024

直接算会产生问题：需要频繁访问显存

所以 GPU 会把矩阵切成：

```
16 × 16
32 × 32
64 × 64
```

这样的 **小块（tile）**。

示意：

```
大矩阵
┌─────────────────────┐
│  tile │ tile │ tile │
│───────┼──────┼──────│
│  tile │ tile │ tile │
│───────┼──────┼──────│
│  tile │ tile │ tile │
└─────────────────────┘
```

每个 tile：独立计算

为什么要用 Tile?原因只有一个：**减少 Global Memory（显存）访问**

因为显存访问：400~800 cycles，非常慢。

而 Shared Memory：~20 cycles，快很多。

所以 GPU 会：

```
global memory → shared memory → compute
```



**Tile Load** 指的是：**把一个 tile 从 global memory 读到 shared memory**

流程：

```
global memory
      ↓
tile load
      ↓
shared memory
```

例如：

```
global memory
   A matrix
      ↓
load tile
      ↓
shared memory
   A_tile
```

Tile + Tile Load 的完整流程：

以矩阵乘法为例：
$C = A \times B$

GPU kernel 通常这样做：

Step1：加载 A 的 tile

```
global memory
      ↓
A_tile → shared memory
```

Step2：加载 B 的 tile

```
global memory
      ↓
B_tile → shared memory
```

Step3：在 shared memory 计算

```
A_tile × B_tile
```

因为数据在：shared memory，所以：访问速度很快

为什么 Tile 能提高性能？

假设：tile = 16 × 16

读取：256 个元素

但计算：256 × 16 = 4096 次乘加

也就是：

```
读取一次
计算很多次
```

算术强度大幅提高。

简单 CUDA 代码结构

一个典型 tile kernel：

```cpp
__shared__ float A_tile[16][16];
__shared__ float B_tile[16][16];

for (int t = 0; t < N/16; t++) {

    // tile load
    A_tile[ty][tx] = A[row][t*16 + tx];
    B_tile[ty][tx] = B[t*16 + ty][col];

    __syncthreads();

    // tile compute
    for(int k = 0; k < 16; k++)
        sum += A_tile[ty][k] * B_tile[k][tx];

    __syncthreads();
}
```

这里：

```
A_tile
B_tile
```

就是：

```
tile
```

而：

```
A_tile[...] = A[...]
```

就是：tile load

Tensor Core 也是 tile 计算：

例如：

```
16 × 16 × 16 matrix multiply
```

一次 Tensor Core 指令：

```
D = A × B + C
```

处理：16×16 tile

也就是：256 个元素

同时计算。

FlashAttention 为什么快？FlashAttention 使用：tile attention

流程：

```
load Q tile
load K tile
shared memory compute
```

避免：巨大的 attention matrix

显存访问减少。

Tile 的直觉理解

可以把 GPU 想象成：厨房

Global Memory：冰箱

Shared Memory：桌子

如果每次做菜：跑冰箱 → 切菜 → 跑冰箱 → 切菜，会很慢。

Tile 方法：

```
一次拿很多食材
放桌子上
连续做菜
```

效率高很多。

**Tile**：把大矩阵切成小块计算

**Tile Load**：把小块从显存加载到共享内存

目的：

```
减少显存访问
提高算术强度
```

### GPU kernel 执行结构图

GPU 的执行层级是这样的：

```text
Grid
 └─ Block
      └─ Warp
           └─ Thread
```

具体规模：

| 层级   | 大小             |
| ------ | ---------------- |
| Thread | 1                |
| Warp   | 32 threads       |
| Block  | 128~1024 threads |
| Grid   | 很多 blocks      |

Block 与 Tile 的关系,在深度学习 kernel 中：**一个 Block 通常负责计算一个 Tile**

例如矩阵乘法：
C = A \times B

矩阵大小：

```text
1024 × 1024
```

GPU 会切成：

```text
tile = 32 × 32
```

结构：

```text
C matrix
┌──────────────────────────┐
│ tile │ tile │ tile │ tile │
│──────┼──────┼──────┼──────│
│ tile │ tile │ tile │ tile │
│──────┼──────┼──────┼──────│
│ tile │ tile │ tile │ tile │
└──────────────────────────┘
```

每个 tile：一个 block 负责

Block 内部结构，一个 block 可能：

```text
256 threads
```

结构：

```text
Block
 ├─ Warp 0 (32 threads)
 ├─ Warp 1 (32 threads)
 ├─ Warp 2 (32 threads)
 ├─ Warp 3
 ├─ Warp 4
 ├─ Warp 5
 ├─ Warp 6
 └─ Warp 7
```

warp 是 GPU 的执行单位。

Tile Load 发生在哪里，当 block 开始计算时：

第一步就是：Tile Load

流程：

```text
Global Memory
      ↓
Tile Load
      ↓
Shared Memory
```

示意：

```text
GPU Memory (VRAM)

A matrix
B matrix
   │
   │ load tile
   ▼

Shared Memory (Block 内)

A_tile
B_tile
```

Shared Memory 的作用；Shared memory 是：Block 内共享缓存

结构：

```text
Block
 ├─ Threads
 │
 └─ Shared Memory
      ├─ A_tile
      └─ B_tile
```

特点：

| 属性     | 说明       |
| -------- | ---------- |
| 延迟     | ~20 cycles |
| 容量     | 几十 KB    |
| 共享范围 | block      |

计算过程:当 tile 已经加载到 shared memory：

```text
A_tile
B_tile
```

每个 thread 会计算：C_tile 的一部分

例如：tile = 32 × 32

一个 block：计算 1024 个结果

Tensor Core 在哪里工作?在现代 GPU（A100 / RTX40）里：

计算过程是：

```text
Shared Memory
      ↓
Registers
      ↓
Tensor Core
```

示意：

```text
global memory
      ↓
tile load
      ↓
shared memory
      ↓
register
      ↓
Tensor Core compute
      ↓
result
```

Tensor Core 一次可以计算：

```text
16 × 16 matrix multiply
```

完整 Kernel 数据流

完整流程：

```text
Global Memory (VRAM)
      ↓
Tile Load
      ↓
Shared Memory
      ↓
Register
      ↓
Tensor Core / CUDA Core
      ↓
Register
      ↓
Shared Memory
      ↓
Global Memory
```

为什么这个结构很重要

因为：global memory 非常慢

延迟：400~800 cycles

而：shared memory 非常快

所以 GPU 设计原则是：尽量减少 global memory 访问

通过：

```text
tile
shared memory
data reuse
```

实现。

深度学习 kernel 的真实结构

例如：

GEMM（矩阵乘法）

```text
tile GEMM
```

Convolution

```text
im2col + tile GEMM
```

Attention

```text
tile attention
```

FlashAttention

```text
block-wise tile compute
```

所有核心优化都围绕：tile展开。

GPU kernel 的核心思想：

```text
大问题 → 切成 tile
tile → block
block → warp
warp → threads
```

数据流：

```text
global memory
      ↓
shared memory
      ↓
register
      ↓
compute
```

目标：

```text
减少显存访问
提高算术强度
```

## shared memory & “bank conflict”

 **Shared Memory Bank Conflict（共享内存银行冲突）**是 CUDA 优化里一个非常经典、也非常容易被忽视的性能问题。

为什么 Shared Memory 还会慢？

| 内存类型      | 延迟           |
| ------------- | -------------- |
| Register      | ~1 cycle       |
| Shared Memory | ~20 cycles     |
| Global Memory | 400~800 cycles |

所以看起来：Shared Memory 很快，但有一个前提：**线程访问方式必须正确**，否则会发生：Bank Conflict，导致访问被 **串行化**，速度下降很多。

### Shared Memory 的结构

Shared Memory 在硬件上不是一整块，而是分成：32 个 memory bank

示意：

```text
Shared Memory

Bank0
Bank1
Bank2
...
Bank31
```

每个 bank 可以：每个时钟周期处理一次访问

### Warp 与 Bank 的关系

一个 warp：32 个线程

刚好对应：32 个 bank

理想情况：

```text
thread0 → bank0
thread1 → bank1
thread2 → bank2
...
thread31 → bank31
```

这样：32 个线程可以同时访问，速度最快。

如果多个线程访问：同一个 bank，就会发生：Bank Conflict

例如：

```text
thread0 → bank0
thread1 → bank0
thread2 → bank0
thread3 → bank0
```

这时候 GPU 必须：排队访问

示意：

```text
cycle1 → thread0
cycle2 → thread1
cycle3 → thread2
cycle4 → thread3
```

本来：1 cycle现在变成：4 cycles，性能下降。

典型错误例子

假设 shared memory：

```cpp
__shared__ float tile[32][32];
```

如果线程访问：

```cpp
tile[threadIdx.x][0]
```

访问模式：

```text
thread0 → tile[0][0]
thread1 → tile[1][0]
thread2 → tile[2][0]
...
```

但 shared memory 在内存里是：row-major

地址计算：

```text
tile[row][col]
```

实际上这些访问可能落在：同一个 bank，产生冲突。

为什么矩阵转置容易产生冲突？

经典例子：

矩阵转置：

```text
tile[tx][ty]
```

读取：

```text
tile[ty][tx]
```

访问模式变成：

```text
stride 32
```

这会导致：

```text
所有线程访问同一个 bank
```

形成：

```text
32-way conflict
```

性能下降：32 倍

如何避免 Bank Conflict？

最常见的方法是：Padding

例如：

原来：

```cpp
__shared__ float tile[32][32];
```

改成：

```cpp
__shared__ float tile[32][33];
```

多一列：padding

这样：bank 映射改变

线程访问：分散到不同 bank，冲突消失。

原始结构：32 × 32

访问：stride = 32

所有线程落在：bank0，冲突。

加 padding：32 × 33

stride：33

访问变成：

```text
bank0
bank1
bank2
...
```

冲突消失。

为什么 FlashAttention 也要考虑 Bank Conflict？

FlashAttention 使用：tile attention

在 shared memory 中存：

```text
Q tile
K tile
V tile
```

如果布局不好：bank conflict，会严重拖慢 kernel。所以现代 kernel 会：careful memory layout避免冲突。

**Bank Conflict 的本质：****多个线程同时访问同一个 shared memory bank，导致访问被串行化。**

避免方法：

```text
改变 memory layout
padding
调整访问模式
```

[np.empty() 快速原因](https://chatgpt.com/c/69b271a1-51d8-83a8-90c9-3ec35629813d)

## Latency Hiding