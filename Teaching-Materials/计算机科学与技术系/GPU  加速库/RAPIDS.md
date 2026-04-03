- 中文文档：[cuML —— GPU 加速的机器学习 | NVIDIA 开发者](https://developer.nvidia.cn/topics/ai/data-science/cuda-x-data-science-libraries/cuml)；（cuML 包含一个 API (cuml.accel) ，可在 GPU 上运行现有的 scikit-learn、UMAP 或 HDBSCAN 代码，无需修改代码。）（cuML 包含两个接口：用于热门机器学习算法的零代码更改 API，以及类似于 scikit-learn 且全面覆盖的 Python GPU 专用机器学习库）

- GitHub：[rapidsai/cuml: cuML - RAPIDS Machine Learning Library](https://github.com/rapidsai/cuml)；
- [Accelerated Machine Learning | RAPIDS | GPU Accelerated Data Science](https://rapids.ai/cuml-accel/)；

## 定义

Rapid Data Science on GPUs

快速（Rapid）数据科学处理能力

RAPIDS 是一个基于 GPU 的数据科学与机器学习加速平台，让传统 CPU 数据处理流程全部搬到 GPU 上执行。NVIDIA 主导开发

| CPU世界  | RAPIDS GPU世界 |
| -------- | -------------- |
| pandas   | cuDF           |
| numpy    | CuPy           |
| sklearn  | cuML           |
| networkx | cuGraph        |

```
cuDF`, `cuML`, `cuGraph`, `nx-cugraph`, `cuxfilter`, `cuCIM`, `RAFT`, `cuVS
```



由 NVIDIA 开发，属于 RAPIDS 生态

RAPIDS 是一个完整的 GPU 数据科学框架：

| 组件      | 类似谁   | 作用          |
| --------- | -------- | ------------- |
| cuDF      | pandas   | GPU DataFrame |
| cuML      | sklearn  | GPU机器学习   |
| cuGraph   | networkx | 图计算        |
| cuSpatial | GIS工具  | 空间数据      |

### 核心模块

#### ① cuDF（GPU版 pandas）

```
import cudf
```

 用法几乎和 pandas 一样：

```
df = cudf.read_csv("data.csv")
```

 但：

- 数据在 GPU 上
- 处理速度大幅提升

#### ② cuML（GPU版 sklearn）

```
from cuml.cluster import KMeans
from cuml.decomposition import PCA
```

 用于：

- 聚类
- 降维
- 分类

#### ③ CuPy（GPU版 numpy）

 类似 numpy：

```
import cupy as cp
```

 所有数组操作在 GPU 上

#### ④ cuGraph（图计算）

 类似 networkx：

- 图遍历
- 最短路径
- 社交网络分析

#### ⑤ cuSpatial（空间数据）

 GIS / 地理数据处理

------

###  RAPIDS 的核心价值

####  1. 把“数据处理瓶颈”搬上 GPU

传统 pipeline：

```
CPU（数据处理） → GPU（模型） → CPU（后处理）
```

 问题：

- 来回拷贝
- 非常慢

RAPIDS pipeline：

```
GPU（数据） → GPU（ML） → GPU（模型）
```

 全程GPU

####  2. 加速幅度

| 任务     | 提升 |
| -------- | ---- |
| 数据处理 | 10x  |
| 聚类     | 50x  |
| PCA      | 20x  |

### RAPIDS 的平台限制

| 平台            | 支持 |
| --------------- | ---- |
| Linux x86 + GPU | ✅    |
| Windows         | ❌    |
| Jetson（ARM）   | ❌    |

### RAPIDS vs PyTorch

| 工具    | 作用              |
| ------- | ----------------- |
| PyTorch | 深度学习          |
| RAPIDS  | 数据处理 + 传统ML |

------

### RAPIDS vs Faiss

| 工具   | 作用          |
| ------ | ------------- |
| Faiss  | 相似搜索      |
| RAPIDS | 数据处理 + ML |

 可以组合：

PyTorch → 提特征
RAPIDS → 降维
Faiss → 检索

## cuML

**RAPIDS cuML = GPU版本的机器学习库（类似 sklearn，但跑在 GPU 上）**

 cuML 核心能力： 把传统 CPU ML 全部搬到 GPU

###  支持算法

#### ① 聚类

```python
from cuml.cluster import KMeans
```

 比 sklearn 快很多（10x~100x）

#### ② PCA

```python
from cuml.decomposition import PCA
```

 GPU版 PCA，比 `torch.pca_lowrank` 更“标准PCA”

#### ③ 最近邻（Faiss 类似功能）

```python
from cuml.neighbors import NearestNeighbors
```

 GPU KNN

#### ④ 回归 / 分类

```python
from cuml.linear_model import LogisticRegression
```

因为：传统 ML 在 CPU 上太慢，而深度学习在 GPU 上太快 → 中间断层

 cuML 填补了这个 gap：

```text
传统ML（CPU） 慢
深度学习（GPU） 快
cuML（GPU ML） 统一
```

### 应用

感知（DL） + 决策（规则/ML） + 控制

 cuML 可以强化“决策层”

####  1. GPU PCA（替代 torch.pca_lowrank）

```python
from cuml.decomposition import PCA

pca = PCA(n_components=32)
X_reduced = pca.fit_transform(X)
```

 优点：

- 真正PCA（不是近似）
- GPU加速
- 批量处理更友好

####  2. 特征聚类（农田场景很有用）

比如：

- 杂草类型聚类
- 土壤状态分组

```python
kmeans = KMeans(n_clusters=5)
labels = kmeans.fit_predict(features)
```

####  3. 相似性检索（轻量版 Faiss）

```python
nn = NearestNeighbors(n_neighbors=5)
nn.fit(database)
dist, idx = nn.kneighbors(query)
```

 用于：

- 连续学习
- 相似场景匹配

####  4. 数据降维 + 加速推理

pipeline：

```text
原始特征 → cuML PCA → 低维特征 → 下游模型
```

 效果：

- 减少计算量
- 降低延迟
- 减少显存

 这是一个**非常合理的工程解释路径**

###  cuML vs PyTorch vs Faiss

| 工具    | 作用            |
| ------- | --------------- |
| PyTorch | 深度学习        |
| cuML    | 传统ML（GPU版） |
| Faiss   | 相似搜索        |

 可以组合：

```text
PyTorch → 提特征
cuML → 降维/聚类
Faiss → 检索
```

 这就是工业级 pipeline

### 注意

#### 1. Jetson支持有限

 cuML：

- 官方主要支持 x86 + CUDA
- Jetson（ARM）支持较弱（需要自己编译）

#### 2. 数据格式

 cuML 用的是：

```python
cudf.DataFrame / cupy array
```

不是 torch tensor

#### 3. 不适合端侧实时推理核心路径

 更适合：

- 训练阶段
- 数据分析
- 离线优化

RAPIDS cuML 是一个基于 GPU 的高性能机器学习库，通过将传统机器学习算法并行化至 GPU，实现数据处理与特征建模的显著加速，可用于提升多模态感知系统中的特征降维、聚类分析与相似性计算效率。

### install

支持情况

| 平台           | 支持           |
| -------------- | -------------- |
| Linux (x86_64) | 支持           |
| Windows        | （基本不支持） |
| Jetson (ARM)   | （几乎不支持） |