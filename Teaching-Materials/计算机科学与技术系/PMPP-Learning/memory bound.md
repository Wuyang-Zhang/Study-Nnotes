
# 一、什么是算术强度（Arithmetic Intensity）

算术强度定义为：

```text
Arithmetic Intensity = 计算量 / 内存访问量
```

单位通常是：

```text
FLOP / Byte
```

意思是：

> **每读取 1 Byte 数据，能做多少次计算。**

---

# 二、向量加法例子

向量加法：

[  
C[i] = A[i] + B[i]  
]

CUDA kernel 可能是：

```cpp
C[i] = A[i] + B[i];
```

---

# 三、每个元素需要访问多少内存

假设数据类型是：

```text
float
```

大小：

```text
4 Bytes
```

计算一个元素需要：

### 1 读取 A[i]

```text
4 Bytes
```

### 2 读取 B[i]

```text
4 Bytes
```

### 3 写入 C[i]

```text
4 Bytes
```

所以总共：

```text
4 + 4 + 4 = 12 Bytes
```

这就是：

```text
读2个float + 写1个float = 12 Bytes
```

---

# 四、计算量是多少

向量加法只做：

```text
1 次浮点加法
```

也就是：

```text
1 FLOP
```

FLOP = Floating Point Operation

---

# 五、算术强度计算

算术强度：

[  
\frac{计算}{内存访问}  
]

所以：

[  
\frac{1\ FLOP}{12\ Bytes}  
]

约等于：

```text
0.083 FLOP / Byte
```

---

# 六、这个数值意味着什么

这个值：

```text
0.083
```

非常低。

意味着：

> **GPU 每读取很多数据，却几乎没做多少计算。**

所以 GPU 大部分时间在：

```text
等待内存
```

而不是：

```text
做计算
```

这叫：

```text
Memory Bound
```

---

# 七、为什么叫“内存受限”

假设 GPU：

计算能力：

```text
30 TFLOPS
```

显存带宽：

```text
1000 GB/s
```

如果算术强度是：

```text
0.083 FLOP/Byte
```

最大计算速度只能达到：

[  
1000 \times 0.083 = 83\ GFLOPS  
]

但 GPU 理论算力：

```text
30000 GFLOPS
```

实际只能用：

```text
83 GFLOPS
```

利用率：

```text
0.3%
```

因为瓶颈在：

```text
显存带宽
```

---

# 八、对比一个高算术强度例子

矩阵乘法：

[  
C = A \times B  
]

每次读取数据后，会做：

```text
很多次乘加
```

例如：

```text
1 次读取
做 100 次计算
```

算术强度可能是：

```text
50 FLOP/Byte
```

这种情况：

GPU 大部分时间：

```text
在计算
```

这叫：

```text
Compute Bound
```

---

# 九、总结对比

|任务|算术强度|瓶颈|
|---|---|---|
|向量加法|0.083|内存带宽|
|矩阵乘法|高|计算能力|


```text
算术强度：1 FLOP / 12 Bytes ≈ 0.083 FLOP/Byte
```

意思是：

> **每读取 12 字节数据，GPU 只做 1 次计算，因此性能主要受内存带宽限制，而不是 GPU 算力。**

---

