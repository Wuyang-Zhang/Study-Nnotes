# 为什么在 Transformer 解码器中 MLP（Linear）往往优于卷积（Conv）——数学视角说明文档

---

## 一、问题背景

在以 SegFormer 为代表的 Transformer 语义分割模型中，解码器（Decoder）普遍采用 **MLP / Linear 投影 + 上采样 + 拼接** 的极简结构，而不是传统 CNN 解码器中常见的多层卷积（如 FPN、UPerNet）。

这一设计并非工程上的“简化”，而是**与 Transformer 特征的数学结构和归纳偏置高度一致的选择**。

本文从**算子级别（Operator-level）**出发，对 **Linear（MLP）与 Conv（卷积）**进行严格的数学对比，解释：**为什么在 Transformer 解码阶段，MLP 比卷积更自然、更匹配。**

---

## 二、统一数学表示

设 Transformer Backbone 的输出特征为：

- 特征图形式：


$\mathbf{X} \in \mathbb{R}^{C \times H \times W}$

- Token 序列形式（展平空间维）：


$\mathbf{X}_{tok} \in \mathbb{R}^{HW \times C}$

其中，第 \(i\) 个 token 表示为：


$\mathbf{x}_i \in \mathbb{R}^{C}$

在 Transformer 中，\($\mathbf{x}_i$\) 通常已通过自注意力机制融合了**全局或大范围上下文信息**，不再是纯粹的局部像素特征。

---

## 三、Linear（MLP）的数学本质

### 3.1 单个 token 的线性映射

对每一个 token，MLP 的核心操作为：


$\mathbf{y}_i = \mathbf{W}\mathbf{x}_i + \mathbf{b}$

其中：
- \($\mathbf{W} \in \mathbb{R}^{D \times C}$ \)​
- \($\mathbf{b} \in \mathbb{R}^{D}$\)

### 3.2 整体矩阵形式

将所有 token 组合：


$\mathbf{Y}_{tok} = \mathbf{X}_{tok} \mathbf{W}^T + \mathbf{1}\mathbf{b}^T$

### 3.3 数学性质总结

- **Token 独立性**：每个输出 token 仅依赖其自身输入
- **无空间耦合**：不涉及任何空间邻域关系
- **仅作用于通道维（语义维）**
- **无平移等变性假设**

从算子角度看，Linear 是一个：**在 token 语义空间上的独立仿射变换**

---

## 四、卷积（Conv2D）的数学本质

### 4.1 标准二维卷积定义

以 \($k \times k$\) 卷积为例，其核为：


$\mathbf{K} \in \mathbb{R}^{D \times C \times k \times k}$

对空间位置 \((u, v)\)，输出为：


$\mathbf{y}_{u,v} = \sum_{c=1}^{C} \sum_{i,j}
\mathbf{K}_{:,c,i,j} \cdot \mathbf{X}_{c,u+i,v+j}$

### 4.2 Token 视角下的卷积

将特征看作 token 图结构，则卷积可写为：


$\mathbf{y}_i = \sum_{j \in \mathcal{N}(i)} \mathbf{W}_{\Delta(i,j)} \, \mathbf{x}_j$

其中：
- \($\mathcal{N}(i)$\)：$token (i) $的空间邻域
- \($\Delta(i,j)$\)：相对位移

### 4.3 数学性质总结

- **多 token 依赖**：输出 token 显式依赖邻域 token
- **空间强耦合**：权重与空间相对位置绑定
- **平移等变性假设**
- **显式引入局部结构先验**

---

## 五、Linear 与 Conv 的算子级对比

| 维度 | Linear / MLP | Conv2D |
|---|---|---|
| 基本形式 | ($y_i = W x_i$\) | ($y_i = \sum_{j \in \mathcal{N}(i)} W_{\Delta} x_j$\) |
| 输入依赖 | 单一 token | 多个 token |
| 空间假设 | 无 | 强 |
| 作用维度 | 通道 / 语义维 | 空间 + 通道 |
| 平移等变性 | 否 | 是 |
| 归纳偏置 | Token 语义完整 | 局部相关性 |

---

## 六、归纳偏置（Inductive Bias）差异

### 6.1 Linear 的隐含假设


$\mathbf{x}_i \text{ 本身是一个语义完备的表示}$

- Token 已经编码了足够上下文
- 不需要从邻域补充信息
- 解码阶段仅需语义空间变换

这与 Transformer 的 **self-attention 表征假设完全一致**。

---

### 6.2 Conv 的隐含假设


$\mathbf{x}_i \text{ 的语义依赖其空间邻域}$

- 局部连续性重要
- 邻域结构决定语义

这是 CNN 的核心假设，但在 Transformer 特征上可能：
- 冗余
- 引入不匹配的空间先验

---

## 七、为什么 Transformer Decoder 更偏向 Linear？

在 Transformer Backbone 中：

- 长程依赖已由 self-attention 建模
- 多尺度上下文已被编码进 token

因此 Decoder 的主要任务不再是“建模空间关系”，而是：

1. **通道（语义）对齐**
2. **尺度对齐（上采样）**

数学上等价于：
$\forall i:\quad \mathbf{y}_i = W \mathbf{x}_i$

而非重新引入：


$\mathbf{y}_i = \sum_{j \in \mathcal{N}(i)} W_{\Delta} \mathbf{x}_j$

---

## 八、1×1 Conv 与 Linear 的关系说明

当卷积核大小为 \($1 \times 1$\) 时：


$\mathbf{y}_{u,v} = W \mathbf{x}_{u,v}$

在数值上等价于 Linear，但二者仍存在**语义建模层面的差异**：

- Conv：定义在规则空间网格上
- Linear：定义在 token 序列上

**算子等价 ≠ 表征假设等价**。

---

## 九、总结性结论

> 从数学算子角度看，Linear（MLP）是在 token 语义空间上的独立仿射映射，而卷积算子通过对局部邻域 token 的加权求和显式引入空间耦合假设。对于已通过自注意力机制充分建模全局依赖的 Transformer 特征，在解码阶段使用 Linear 可避免不必要的空间归纳偏置，从而实现更自然、更高效的多尺度语义对齐。

---

## 十、适用范围说明

- **适合 Linear 的场景**：
  - Transformer / ViT / MiT Backbone
  - Token 已具备全局语义

- **仍需 Conv 的场景**：
  - CNN Backbone
  - 需要显式局部几何建模
  - 边界细节强依赖空间连续性

---

（完）

