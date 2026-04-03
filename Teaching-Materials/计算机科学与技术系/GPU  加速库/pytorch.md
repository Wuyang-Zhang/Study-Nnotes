*PyTorch 本身就是一个“深度学习加速框架”，不仅能训练，还能在 GPU 上高速推理。**

PyTorch 的核心不是 Python，而是Python（接口） + CUDA（底层GPU执行）

 本质执行路径

```text
你写的代码（Python）
        ↓
ATen / C++ backend
        ↓
CUDA kernel
        ↓
GPU执行
```

 所以真正跑的是 GPU，不是 Python

PyTorch 的加速能力有哪些？

##  1. GPU并行计算（最核心🔥）

```python
x = x.cuda()
```

 后面所有操作：

```python
y = model(x)
```

 都在 GPU 上执行

##  2. 自动张量并行（SIMD）

比如：

```python
y = x * 2
```

 GPU会：

```text
成千上万个线程同时算
```

##  3. cuDNN 加速（卷积优化）

PyTorch内部调用：

```text
NVIDIA cuDNN
```

 用于：

- Conv
- RNN
- BN

 比自己写快很多

##  4. Tensor Core（混合精度）

```python
with torch.cuda.amp.autocast():
    y = model(x)
```

 使用：

- FP16
- Tensor Core

 加速 2×～8×

##  5. TorchScript / 编译优化

```python
torch.jit.trace / torch.compile
```

 减少 Python overhead

PyTorch ≠ 最快推理

对比：

| 框架     | 速度  |
| -------- | ----- |
| PyTorch  | 快    |
| TensorRT | 🚀更快 |

 原因：

- PyTorch 通用
- TensorRT 专门优化推理

PyTorch 本身就是一个基于 CUDA 的 GPU 加速框架，在训练和推理中都能提供高效并行计算能力，但在极致推理性能上通常由 TensorRT 进一步优化。

```text
① 去掉 CPU（最重要）
② PyTorch GPU后处理
③ TensorRT 推理
④ Faiss 检索
```

