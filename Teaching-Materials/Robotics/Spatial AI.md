### 定义

Spatial AI = AI + Robotics + 3D Vision + SLAM 的融合领域

**Spatial AI（空间智能）** 是一个交叉领域：让机器“理解空间、感知环境、在空间中行动与决策”的人工智能,Spatial AI = 感知空间 + 建模空间 + 在空间中决策.

🔷 1. 人工智能（AI）

* 视觉感知（CV）
* 多模态学习
* 大模型（VLM / embodied AI）

🔷 2. 机器人（Robotics）

* 导航（Navigation）
* 控制（Control）
* 行为决策（Planning）

🔷 3. 三维计算（3D Vision / Geometry）

* 点云 / RGB-D
* 空间建模
* 位姿估计

🔷 4. 自动驾驶 / SLAM

* 环境建图
* 定位
* 时空一致性

### Spatial AI 解决什么问题？

1️⃣ 空间感知（Perception）

 “世界长什么样？”

* 物体检测（你现在做的）
* 深度估计
* 分割 / 关键点

2️⃣ 空间理解（Understanding）

 “东西在哪？关系如何？”

* 3D 位置（3D box）
* 物体关系（前后左右）
* 地形理解

3️⃣ 空间决策（Action）

 “我该怎么动？”

* 路径规划
* 避障
* 操作（抓取 / 除草）

vs SLAM,SLAM：只解决“我在哪 + 地图”,Spatial AI：更大（包括识别、理解、决策）;

vs 自动驾驶,自动驾驶 = Spatial AI 的一个应用;

vs Embodied AI（具身智能）,Spatial AI：理解空间,Embodied AI：在空间中行动,Spatial AI 是 Embodied AI 的基础能力;

### 前沿方向

🔹 1. 多模态 Spatial AI

* RGB + Depth + LiDAR + Language

🔹 2. Neural Scene Representation

* Neural Radiance Fields（NeRF）
* 3D Gaussian Splatting

🔹 3. Spatial Foundation Model

* 世界模型（World Model）
* 3D-aware 大模型

🔹 4. End-to-End Spatial Decision

* 感知 → 控制一体化

空间智能（Spatial AI）是融合计算机视觉、机器人技术与三维空间建模的交叉领域，旨在实现对复杂环境的空间感知、语义理解与自主决策能力，是具身智能系统实现环境交互与自主作业的核心技术基础。
