 **GPU 性能分析里最经典的模型：Roofline Model（屋顶线模型）**。很多 CUDA / TensorRT / HPC 工程师就是用这个模型判断：

- **程序到底慢在哪里**
- **是算力瓶颈还是显存瓶颈**

# Roofline Model 是什么

Roofline 模型把 **算力 (FLOPS)** 和 **内存带宽 (Bandwidth)** 放在同一张图里分析。

核心变量只有两个：

| 变量                 | 含义                 |
| -------------------- | -------------------- |
| Arithmetic Intensity | 算术强度 (FLOP/Byte) |
| Performance          | 实际计算性能 (FLOPS) |

# Roofline 图长什么样

典型图形是这样的（概念图）：

```
Performance (FLOPS)
│
│                ────────────────  GPU Peak Compute
│               /
│              /
│             /
│            /
│           /
│__________/____________________________
          Arithmetic Intensity
```

图里有两个“屋顶”。

# 第一个屋顶：内存带宽限制

斜线部分：

```
Performance = Bandwidth × Arithmetic Intensity
```

意思是：

> **算术强度低时，性能由内存带宽决定。**

例如：

显存带宽：

```
1000 GB/s
```

算术强度：

```
0.083 FLOP/Byte
```

最大性能：

```
1000 × 0.083 = 83 GFLOPS
```

即使 GPU 算力是：

```
30000 GFLOPS
```

也用不上。

# 第二个屋顶：算力限制

横线部分：

```
GPU Peak Compute
```

例如：

| GPU     | 算力            |
| ------- | --------------- |
| RTX4090 | ~80 TFLOPS      |
| A100    | ~19 TFLOPS FP32 |

如果算术强度非常高：

GPU 不再受内存限制，而是：

```
算力限制
```

这叫：

```
Compute Bound
```

# 两个区域

Roofline 把算法分成两类：

| 区域 | 瓶颈          |
| ---- | ------------- |
| 左边 | Memory Bound  |
| 右边 | Compute Bound |

---

# 六、举例

## 1 向量加法

```
C[i] = A[i] + B[i]
```

算术强度：

```
1 FLOP / 12 Bytes
≈ 0.083
```

在 Roofline 图里：

```
非常靠左
```

属于：

```
Memory Bound
```

瓶颈：

```
显存带宽
```

## 矩阵乘法

```
C = A × B
```

每读取一次数据会：

```
重复使用很多次
```

算术强度可能：

```
20 ~ 100 FLOP/Byte
```

在 Roofline 图里：

```
靠右
```

属于：

```
Compute Bound
```

瓶颈：

```
GPU算力
```

# 为什么深度学习喜欢矩阵乘法

因为：

```
算术强度高
```

GPU 可以：

```
充分利用算力
```

例如：

| 操作            | 算术强度 |
| --------------- | -------- |
| Vector add      | 很低     |
| Conv            | 中       |
| Matrix multiply | 很高     |
| Attention       | 高       |

# FlashAttention 为什么能提速

原始 Attention：

```
memory access 非常多
```

算术强度低。

FlashAttention 做了：

```
tile + shared memory
```

减少：

```
global memory 访问
```

于是：

```
算术强度提高
```

性能大幅提升。

# TensorRT 为什么快

TensorRT 会做：

### Kernel Fusion

例如：

```
Conv
BatchNorm
ReLU
```

融合成：

```
一个 kernel
```

减少：

```
global memory 读写
```

于是：

```
算术强度提高
```

# GPU优化核心原则

所有 CUDA 优化，本质就是：

### 提高算术强度

方法：

1️⃣ **减少显存访问**

2️⃣ **数据复用（shared memory）**

3️⃣ **kernel fusion**

4️⃣ **tile/block 计算**

# 一句话总结 Roofline

Roofline 模型的核心思想：

> **GPU 性能 = min(算力上限, 带宽上限)**

也就是：

```
Performance ≤ min(
    Peak Compute,
    Bandwidth × Arithmetic Intensity
)
```

# 为什么很多 AI kernel 只有 20% GPU 利用率

因为它们是：

```
Memory Bound
```

GPU 在：

```
等待显存
```

而不是：

```
做计算
```

---
