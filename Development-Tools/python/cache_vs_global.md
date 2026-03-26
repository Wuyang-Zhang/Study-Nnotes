# 全局变量 vs lru_cache 缓存 —— 工程级对比与使用指南

## 一、问题背景

在实时系统（如 Jetson + 视觉 + TensorRT 推理）中，经常需要加载一些“静态数据”：

- 相机内参（K, D）
- IPM变换矩阵
- 畸变矫正参数
- 模型配置

这些数据如果每帧从磁盘读取（如 np.load），会导致严重的 I/O 开销。

因此需要“缓存”。

---

## 二、两种常见方案

### 1. 全局变量（推荐）

```python
def load_camera_params(path):
    with np.load(path) as f:
        return {
            "K": np.array(f["K"]),
            "D": np.array(f["D"]),
            "roi": np.array(f["roi"]),
            "new_K": np.array(f["new_K"]),
        }

# 初始化阶段加载一次
CAMERA_PARAMS = load_camera_params(param_path)
```

---

### 2. lru_cache 缓存

```python
from functools import lru_cache

@lru_cache(maxsize=4)
def load_camera_params_cached(path):
    with np.load(path) as f:
        return {
            "K": np.array(f["K"]),
            "D": np.array(f["D"]),
            "roi": np.array(f["roi"]),
            "new_K": np.array(f["new_K"]),
        }
```

---

## 三、本质区别

| 维度 | 全局变量 | lru_cache |
|------|----------|----------|
| I/O 次数 | 1次 | 1次 |
| 访问速度 | 内存访问 | 内存访问 |
| 代码复杂度 | 简单 | 稍复杂 |
| 多参数支持 | 手动管理 | 自动支持 |
| 生命周期控制 | 清晰 | 隐式 |
| 缓存失效控制 | 易控制 | 不易 |
| 多进程行为 | 每进程一份 | 每进程一份 |

---

## 四、性能分析

### 1. I/O vs 内存

| 操作 | 时间 |
|------|------|
| np.load（磁盘） | 1~5 ms |
| 内存访问 | < 0.001 ms |

👉 结论：两者运行时性能几乎一致（都在内存中）

---

## 五、优缺点分析

### ✅ 全局变量

#### 优点：
- 简单直观
- 无隐藏逻辑
- 生命周期清晰
- 易于调试
- 适合实时系统

#### 缺点：
- 不支持多参数自动缓存
- 需要手动管理

---

### ⚠️ lru_cache

#### 优点：
- 自动缓存多个输入
- 代码复用性强
- 适合工具函数

#### 缺点：
- 行为隐式（不易理解）
- 不自动更新缓存
- 调试困难
- 多进程不共享

---

## 六、典型使用场景

### ✅ 使用全局变量（推荐）

适用于：

- 实时系统（机器人 / 自动驾驶 / 推理）
- 单一配置（如单相机）
- 高频调用（每帧）

---

### ✅ 使用 lru_cache

适用于：

- 多配置加载（多相机）
- 工具函数
- 离线数据处理

---

## 七、工程最佳实践

### 🚀 原则

> 把“每帧执行的操作”，变成“初始化执行一次”

---

### 🚀 推荐结构

```python
class Pipeline:
    def __init__(self):
        self.params = load_camera_params(path)

    def run(self):
        K = self.params["K"]
```

---

## 八、常见错误

❌ 每帧 np.load  
❌ 每帧构造 dict  
❌ 不缓存计算结果（如IPM）

---

## 九、总结（核心结论）

👉 全局变量 = 工程优化手段（推荐）  
👉 lru_cache = 通用优化工具  

在实时系统中：

🔥 优先使用全局变量  

---

## 十、判断准则（非常重要）

如果数据：

- 不变（或很少变）
- 每帧都会用
- 获取成本高（IO / 计算）

👉 必须缓存（优先全局变量）

---

## 完
