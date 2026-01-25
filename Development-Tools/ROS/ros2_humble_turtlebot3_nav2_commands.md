
# ROS 2 Humble｜TurtleBot3 + Nav2 仿真完整启动命令清单

> 适用对象：正在 **系统性进阶 ROS 2** 的学习者  
> 系统假设：Ubuntu 22.04 + ROS 2 Humble  
> 目标：**一条命令一条命令地跑起完整机器人系统，并“知道每一步在干什么”**

---

## 0️⃣ 前置条件检查（只需一次）

### ROS 2 环境
```bash
echo $ROS_DISTRO
# 期望输出：humble
```

如果没有输出：
```bash
source /opt/ros/humble/setup.bash
```

---

## 1️⃣ 创建并初始化工作空间

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
source install/setup.bash
```

建议加入 `~/.bashrc`：
```bash
source ~/ros2_ws/install/setup.bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 2️⃣ 安装 TurtleBot3（Humble 官方支持）

```bash
sudo apt update
sudo apt install -y   ros-humble-turtlebot3   ros-humble-turtlebot3-simulations
```

设置机器人型号（仿真必须）：
```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

可选型号：`burger` / `waffle` / `waffle_pi`

---

## 3️⃣ 启动 Gazebo 仿真（只跑机器人）

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

你应该看到：
- Gazebo 打开
- TurtleBot3 出现在世界中
- `/tf`、`/scan` 等 topic 正常发布

📌 此时 **还没有导航**

---

## 4️⃣ 启动 Nav2 + RViz（导航系统）

新开一个终端（一定要 source）：

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

然后：
```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True
```

你现在拥有：
- Nav2 全套 lifecycle nodes
- RViz 可视化界面
- 行为树驱动的导航系统

---

## 5️⃣ 在 RViz 中下发导航目标

在 RViz：
1. 点击 **2D Pose Estimate**（如果有定位）
2. 点击 **Nav2 Goal**
3. 在地图中指定目标点

观察：
- `/cmd_vel` 是否发布
- Gazebo 中机器人是否运动

---

## 6️⃣ 常用调试命令（必会）

### 节点 / 话题
```bash
ros2 node list
ros2 topic list
ros2 topic echo /cmd_vel
```

### TF 查看
```bash
ros2 run tf2_tools view_frames
# 生成 frames.pdf
```

### Nav2 生命周期
```bash
ros2 lifecycle nodes
ros2 lifecycle get /controller_server
```

---

## 7️⃣ 参数与配置文件位置（非常重要）

Nav2 参数通常在：
```text
/opt/ros/humble/share/turtlebot3_navigation2/param/
```

你可以：
- 拷贝出来
- 自己修改
- 在 launch 中替换

这是你 **真正开始“改系统”的入口**

---

## 8️⃣ 常见问题速查

### ❓ 机器人不动？
- 是否设置了 `use_sim_time:=True`
- `/cmd_vel` 是否有数据
- TF 是否完整

### ❓ RViz 没地图？
- Gazebo world 是否加载成功
- 参数文件路径是否正确

### ❓ launch 报错？
- 是否 source 了 humble
- 是否 source 了 workspace

---

## 9️⃣ 你此刻应该理解的系统结构

```text
Gazebo
  └── 机器人模型（URDF）
       ├── 激光 / 里程计
       └── ros2_control / diff_drive

Nav2
  ├── Planner
  ├── Controller
  ├── Behavior Tree
  └── Lifecycle 管理

ROS 2
  └── launch / 参数 / TF / Topic 胶水层
```

---

## 🔚 总结一句话

> **如果你能独立把这一页的命令全部跑通，  
> 并且知道“为什么要开这几个终端”，  
> 你已经跨进 ROS 2 系统级开发的大门。**
