



## 核心加速库兼容性总表

| 类别       | 工具             | Windows | Linux x86 | Jetson (ARM)  | GPU支持  | 备注             |
| ---------- | ---------------- | ------- | --------- | ------------- | -------- | ---------------- |
| 深度学习   | PyTorch          | ✅       | ✅         | ✅             | ✅        | Jetson官方支持   |
| 推理加速   | TensorRT         | ⚠️       | ✅         | ✅             | ✅        | Jetson核心组件   |
| 向量检索   | Faiss            | ⚠️       | ✅         | ⚠️（需编译）   | ✅        | Jetson需源码编译 |
| 向量检索   | cuVS             | ❌       | ✅         | ❌             | ✅        | RAPIDS体系       |
| 数据处理   | CuPy             | ⚠️       | ✅         | ⚠️（部分支持） | ✅        | Jetson安装复杂   |
| 机器学习   | cuML（RAPIDS）   | ❌       | ✅         | ❌             | ✅        | 不支持Jetson     |
| 聚类       | DBSCAN (sklearn) | ✅       | ✅         | ✅             | ❌（CPU） | 可用但慢         |
| 视觉处理   | OpenCV           | ✅       | ✅         | ✅             | ⚠️        | GPU支持有限      |
| 数值计算   | numpy            | ✅       | ✅         | ✅             | ❌        | CPU              |
| 数值计算   | CuPy             | ⚠️       | ✅         | ⚠️             | ✅        | GPU版numpy       |
| ANN（CPU） | hnswlib          | ✅       | ✅         | ✅             | ❌        | 很轻量           |

##  ① 向量检索类

###  Faiss

- GPU支持
- ANN搜索
- 工业级

###  cuVS（新一代）

 NVIDIA出的“Faiss升级版”

特点：

- GPU原生优化
- 支持：
  - ANN
  - clustering
- 比Faiss更快（某些场景） 

 甚至已经：

```
Faiss + cuVS（融合）
```

 未来趋势

###  hnswlib（轻量CPU方案）

 特点：

- CPU超快
- 小规模很好用 

##  ② 数值计算加速

###  CuPy

 GPU版 numpy

```
import cupy as cp
```

 能做：

- 矩阵计算
- PCA前处理
- 特征处理

 支持 CUDA GPU 

PyTorch tensor ≈ CuPy ≈ numpy（GPU版）

##  ③ 深度学习加速

###  TensorRT

 用于：

- 模型推理加速
- Jetson必备

###  PyTorch

 用于：

- 特征提取
- embedding

| 工具       | x86  | ARM（Jetson） | GPU  | 说明                 |
| ---------- | ---- | ------------- | ---- | -------------------- |
| PyTorch    | ✅    | ✅             | ✅    | 训练 + 推理 + 后处理 |
| TensorFlow | ✅    | ⚠️             | ✅    | Jetson支持较弱       |
| TensorRT   | ✅    | ✅             | ✅    | 推理极致加速🔥        |

##  ④ 传统视觉加速

### OpenCV

 但注意：

- CPU为主
- GPU版本有限 

| 工具        | x86  | ARM  | GPU  | 说明       |
| ----------- | ---- | ---- | ---- | ---------- |
| OpenCV      | ✅    | ✅    | ⚠️    | GPU支持弱  |
| OpenCV CUDA | ⚠️    | ⚠️    | ✅    | 需自己编译 |

##  ⑤ 通用GPU计算（底层）

### CUDA（核心）

 所有GPU加速基础

| 工具   | x86  | ARM  | GPU  | 说明     |
| ------ | ---- | ---- | ---- | -------- |
| CUDA   | ✅    | ✅    | ✅    | 核心     |
| cuDNN  | ✅    | ✅    | ✅    | DL加速   |
| cuBLAS | ✅    | ✅    | ✅    | 矩阵计算 |

### oneAPI

 Intel方案（你可以了解但不用）

在嵌入式AI系统（如Jetson）中，应优先选择跨架构支持良好且可GPU部署的轻量级库（如PyTorch与Faiss），而将依赖复杂生态（如RAPIDS/cuML）的计算任务限制在PC端离线执行。

 RAPIDS / cuML：强依赖 CUDA + libcudf + raft   Jetson：CUDA版本固定（JetPack） 不兼容