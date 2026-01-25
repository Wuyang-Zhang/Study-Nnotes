
# ROS 2 × Conda 使用边界说明与常见报错处理文档

> 适用对象：ROS 2（尤其是 Humble）初学到进阶用户  
> 目的：解释 **为什么 ROS 不推荐直接使用 conda 运行**，以及 **正确的工程级使用方式**  
> 背景案例：`spawn_entity.py` 报错 `ModuleNotFoundError: No module named 'numpy'`

---

## 1. 问题起因：从一个真实报错说起

在运行以下命令时：

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

出现错误：

```text
ModuleNotFoundError: No module named 'numpy'
```

但用户已经在 conda `(base)` 环境中安装过 numpy。

---

## 2. 核心原因（结论先行）

> **ROS 2 的运行环境 ≠ conda 环境**

- ROS 2 的 Python 节点、CLI 工具、Gazebo 脚本：
  - 使用的是 **系统 Python（Ubuntu 自带）**
- conda 激活后：
  - 修改 `PATH / PYTHONPATH`
  - `numpy` 安装在 conda 私有目录
- 结果：
  - ROS 脚本运行时 **看不到 conda 里的 numpy**
  - 导致 `ModuleNotFoundError`

---

## 3. ROS 一般使用什么环境？（工程共识）

### ✅ ROS 运行态（强烈推荐）
- **系统级环境**
- 包来源：
  - `apt install ros-humble-xxx`
  - `apt install python3-xxx`
  - `colcon build` 的 workspace 包
- Python 解释器：
  - `/usr/bin/python3`

### ❌ 不推荐
- 在 conda 环境中直接运行：
  - `ros2 launch`
  - `gazebo_ros` 脚本
  - Nav2 / 仿真

常见训练模块

- 视觉感知模型（目标检测 / 分割 / 关键点）
- 深度学习定位 / 语义理解
- 强化学习策略（有时）
- 轨迹预测 / 行为模型（离线）

👉 **它们本质上是“普通 Python / C++ 程序”**
 👉 不依赖 ROS 运行时

---

## 4. 那 conda 在 ROS 项目里“完全不能用吗”？

不是。**conda 非常有用，但只用于“离线模块”**。

### 典型 conda 使用场景
- 深度学习模型训练（PyTorch / TensorFlow）
- 数据预处理 / 标注 / 分析
- Notebook / 实验代码

### 核心原则
> **训练在 ROS 外，推理与系统集成在 ROS 内**

---

## 5. 推荐的工程级工作流（非常重要）

### 5.1 环境分离结构

训练在 ROS 外，推理 / 部署在 ROS 内

```text
[ 离线训练（conda） ]
        ↓  导出模型
     .pt / .onnx / .engine
        ↓
[ ROS 2 节点（系统环境） ]
        ↓
  感知 / 决策 / 控制




project/
├── training/        # conda 环境（训练、实验）
│   └── train.py
│
├── models/          # 训练导出的模型
│   └── model.onnx
│
└── ros_ws/           # ROS 2 workspace（系统环境）
    └── src/
        └── perception_node/
        
        
 robot_project/
├── perception/
│   ├── training/        # 训练代码（conda）
│   ├── datasets/
│   └── export_model.py
│
├── ros_ws/
│   ├── src/
│   │   ├── perception_node/   # ROS2 节点（推理）
│   │   ├── navigation/
│   │   └── bringup/
│   └── install/
│
├── models/
│   ├── detector.onnx
│   └── segment.engine
│
└── README.md
       
        
```

- `training/`：永远不 source ROS
- `ros_ws/`：永远不 activate conda

***

为什么要把“训练”和“ROS 运行”拆开？

原因 1：环境完全不同

- 训练需要：CUDA、PyTorch、各种版本组合
- ROS 需要：系统稳定、ABI 一致、gazebo / nav2 不炸

混在一起：

- 环境冲突
- debug 成本爆炸
- 升级一个包可能把整个系统弄坏

------

原因 2：生命周期不同

- 训练：阶段性（改模型、调参）
- ROS 运行：长期、稳定、可复现

👉 工程上一定要拆。

---

### 5.2 终端使用规范（强烈建议）

#### ROS 终端（系统环境）
```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 launch ...
```

#### 训练终端（conda）
```bash
conda activate ml
python train.py
```

---

## 6. 必须知道的一个设置：关闭 conda 自动激活

`conda deactivate`

默认 conda 会让终端一打开就是 `(base)`，极易污染 ROS。

### 一次性解决：
```bash
conda config --set auto_activate_base false
```

重新打开终端后：
- 默认是干净系统环境
- 需要训练时再 `conda activate xxx`

---

## 7. ROS 运行态 Python 依赖的正确安装方式

### 正确方式（推荐）
```bash
sudo apt install python3-numpy
```

### 可用但不推荐
```bash
python3 -m pip install --user numpy
```

### ❌ 错误方式
```bash
pip install numpy      # 装进 conda / 错误 python
```

---

## 8. 判断一个包“该装在哪”的快速法则

问自己一句话：

> **这个包，是在 ros2 launch 启动的节点里用吗？**

- 是 → **系统级安装（apt / workspace）**
- 否 → **conda 自由使用**

---

## 9. 从这次报错你应该形成的长期认知

- ROS 是 **系统工程**
- conda 是 **算法/实验环境**
- 二者职责不同，必须解耦
- 强行混用 = 不稳定 + 难调试

---

## 10. 一句话总结（工程共识）

> **ROS 要稳定，就用系统环境；  
> conda 很强，但别让它碰 ROS 的运行态。**

---

文档结束。
