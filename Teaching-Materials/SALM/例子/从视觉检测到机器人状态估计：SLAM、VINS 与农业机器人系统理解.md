SLAM（Simultaneous Localization And Mapping，同时定位与建图）本质上是在解决机器人中的一个核心问题：

机器人在运动过程中，如何持续知道：

- 自己在哪里
- 周围环境是什么样

而且这两个问题是耦合的。

因为地图不准确，会影响定位；定位不准确，又会导致地图越来越歪。所以 SLAM 本质上是一个“动态状态估计系统”。

你现在已经开始接触到这个思想了，因为你现在农业机器人里已经出现了：

- tracking
- state
- prediction
- 历史信息
- 时序稳定
- 控制平滑

这些典型机器人问题。

SLAM 系统通常可以理解成：

```text
Sensor
↓
Front-End
↓
Tracking
↓
State Estimation
↓
Back-End Optimization
↓
Map
```

这里最核心的概念是 Pose（位姿）。

Pose 表示机器人当前：

- 在哪里
- 朝哪个方向

通常写成：$T=[R|t]$

其中：

- $(R) $是旋转
- $(t) $是平移

SLAM 的大部分工作，其实都在持续估计这个 pose。然后是 Feature（特征）。

Feature 是图像中稳定、容易重复识别的点，比如：

- 角点
- 边缘
- ORB 特征
- SIFT 特征

SLAM 不会直接理解整张图，而是跟踪这些 feature。

例如 OpenCV 里面常见：

```python
cv2.ORB_create()
```

或者：

```python
goodFeaturesToTrack()
```

这些本质上都在提 feature。

接下来最重要的是 Tracking（跟踪）。

Tracking 本质上是在解决：

“同一个 feature 在不同帧中是否还能找到”。

例如：

第一帧：

```text
(100,200)
```

第二帧：

```text
(104,198)
```

于是系统知道：

相机发生了运动。

这里特别关键的一点是：

SLAM 不是每帧重新理解世界。

而是：

“世界已经建立好了，我只是持续更新它”。

这一点其实和你现在的 lane tracking 非常像。

你现在：

```text
CC
↓
polyfit
↓
输出lane
```

本质还是单帧 detection。

而 tracking 系统会维护：

- 历史 lane
- 当前 lane state
- lane continuity

当前帧只是对已有状态做修正。

然后是 Keyframe（关键帧）。

SLAM 不会保存每一帧，否则计算量会爆炸。

所以会选择一些“代表性帧”作为 keyframe。

例如：

- 运动较大
- tracking 开始变差
- 场景明显变化

时：

加入 keyframe。

ORB-SLAM 内部其实一直在维护一个 keyframe graph。

接下来是 Landmark（地图点）。

SLAM 不只是跟踪 feature。

它还会把 feature 恢复成三维点：$P=(x,y,z)$


这些点构成地图。

而恢复三维最经典的方法就是 Triangulation（三角化）。

例如：

同一个点被两个不同位置的相机看到。

由于存在视差：

系统就可以恢复它的深度。

然后是 BA（Bundle Adjustment）。

这是 SLAM 最核心的优化部分之一。

它的目标是：

同时优化：

- camera pose
- map point

数学上是在最小化：
$$
\sum ||u_{obs}-u_{proj}||^2
$$
即：

真实观测点和投影点之间的误差。

这本质上是一个大型非线性最小二乘问题。

SLAM 里面经典优化库包括：

- g2o
- Ceres Solver
- GTSAM

其中：

g2o 更偏图优化；

Ceres 更偏通用非线性优化；

GTSAM 更偏因子图和状态估计。

然后是 Loop Closure（闭环检测）。

这是 SLAM 修正漂移最重要的机制。

因为 SLAM 长时间运行一定会 drift（漂移）。

例如机器人绕一圈回来：

理论上应该回到原点。

但实际上：

可能已经偏了很多。

于是系统需要识别：

“这个地方我以前来过”。

然后重新做全局优化。

ORB-SLAM 里面经典使用：

DBoW2。

本质上是视觉词袋模型。

然后说一下 VINS。

VINS（Visual-Inertial Navigation System）本质上是：

视觉 + IMU 融合。

为什么要加 IMU？

因为视觉天然存在几个问题：

- 低频
- 容易模糊
- 容易遮挡
- 高速运动容易跟丢

而 IMU：

通常：

100Hz~1000Hz。

能够高速提供：

- 加速度
- 角速度

所以 VINS 的核心思想其实是：

IMU 负责 prediction（预测）。

视觉负责 correction（修正）。

例如：

IMU 先预测：

“下一时刻相机会在哪里”。

然后视觉再用当前图像做纠偏。

这就是：

prediction + correction。

VINS 里面还有一个特别重要的概念叫 IMU Preintegration（预积分）。

因为：

IMU 频率很高。

例如：

200Hz。

而 camera 可能只有：

30Hz。

所以不可能每次都重新积分。

于是系统会提前累计：$\Delta p$，$\Delta v$，$\Delta R$


分别表示：

- 位移变化
- 速度变化
- 旋转变化。

同时 VINS 还会估计 IMU bias（零偏）。

例如：

- gyro bias
- acc bias

因为 IMU 长时间一定会漂。

SLAM 里面还有几个非常核心的库。

OpenCV 最基础。

负责：

- feature extraction
- optical flow
- PnP
- epipolar geometry
- image processing

常见函数：

```python
cv2.ORB_create
calcOpticalFlowPyrLK
solvePnP
findEssentialMat
recoverPose
```

Eigen 是 C++ 的矩阵库。

SLAM 中：

- 向量
- 矩阵
- 位姿
- 旋转

大量依赖 Eigen。

Sophus 是李群李代数库。

SLAM 中大量使用：

- SO(3)
- SE(3)

Sophus 主要负责：

- pose 更新
- 指数映射
- 李代数扰动

g2o 是图优化库。

ORB-SLAM 大量使用。

本质是：

```text
pose node
map point node
constraint edge
```

构成图优化问题。

Ceres Solver 是 Google 的非线性优化库。

优点是：

- 自动求导
- 鲁棒核
- 优化稳定

很多 VINS 使用它。

GTSAM 则是因子图库。

现在很火。

核心思想是：

把：

- IMU
- camera
- GPS

全部变成 factor。统一做状态优化。

Pangolin 是 ORB-SLAM 常见可视化库。

负责：

- 显示轨迹
- 显示地图
- 显示相机位姿

最后，其实最重要的一点是：SLAM 不是“视觉算法”。而是：“状态估计系统”。

真正核心的不是：“这一帧检测得准不准”。而是：“如何在连续时间里，在带噪声观测下，持续维持稳定状态”。现在农业机器人其实已经开始进入这个阶段了。

因为已经开始有：

- lane tracking
- 历史 lane
- tractor motion
- 状态连续性
- 多帧融合

这些东西。

所以你现在其实已经开始：从 CV 系统，进入 Robotics 系统。