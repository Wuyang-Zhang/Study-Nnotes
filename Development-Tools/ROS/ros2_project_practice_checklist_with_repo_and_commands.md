
# ROS 2 进阶项目实战清单（7–10 天｜含 Repo 与命令）

> 目标：从“会用 ROS2 命令”进阶到“能看懂、拆解、修改一个完整机器人系统（含仿真）”  
> 主线项目：**TurtleBot3 + Nav2 + Gazebo（ROS 2 官方生态）**

---

## 使用前说明
- **推荐系统**
  - Ubuntu 22.04 + ROS 2 Humble（首选）
  - Ubuntu 20.04 + ROS 2 Foxy（可用，但命令/包名略有差异）
- **默认 shell**：bash
- **工作空间**：`~/ros2_ws`

---

## Day 0｜准备工作（一次性）

### 0.1 创建工作空间
```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

### 0.2 安装核心依赖（Humble）
```bash
sudo apt update
sudo apt install -y   ros-humble-desktop   ros-humble-navigation2   ros-humble-nav2-bringup   ros-humble-gazebo-ros-pkgs   ros-humble-xacro   ros-humble-tf-transformations
```

### 0.3 环境变量
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

目标：**环境稳定，不被安装问题反复打断**

---

## Day 1｜跑起来（不改代码）

### 使用 TurtleBot3 官方仿真

#### 1.1 安装 TurtleBot3
```bash
sudo apt install -y ros-humble-turtlebot3*
```

#### 1.2 设置机器人型号
```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

#### 1.3 启动 Gazebo 仿真
```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

#### 1.4 启动 Nav2 + RViz
```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True
```

检查：
```bash
ros2 node list
ros2 topic list
```

---

## Day 2｜拆 launch（进阶分水岭）

### 关键文件位置
```text
/opt/ros/humble/share/turtlebot3_gazebo/launch/
/opt/ros/humble/share/turtlebot3_navigation2/launch/
```

你要搞清楚：
- Gazebo 是在哪个 launch 里被启动的
- Nav2 的 bringup launch 做了什么
- `use_sim_time` 如何传递

建议动作：
- 用 nano / VS Code 打开 launch 文件
- 画一个 **launch → node 启动关系图**

---

## Day 3｜URDF / TF（机器人本体）

### 关键文件
```text
/opt/ros/humble/share/turtlebot3_description/urdf/
```

### 实操任务
- 修改轮子间距或雷达高度
- 重新启动仿真
- 在 RViz 中查看 TF：
```bash
ros2 run tf2_tools view_frames
```

你要看到：
- TF 树变化
- 导航行为异常（这是正常的）

---

## Day 4｜Nav2 参数与行为树

### Nav2 参数目录
```text
/opt/ros/humble/share/turtlebot3_navigation2/param/
```

### 建议修改项
- planner：NavFn ↔ Smac
- controller 频率
- goal tolerance

理解重点：
- Nav2 = 多个 lifecycle node
- 行为逻辑通过 **BT XML + 参数** 控制

---

## Day 5｜系统闭环理解

回答下面 3 个问题（写下来）：
1. LaserScan 从哪来？
2. 目标点是怎么变成速度指令的？
3. `/cmd_vel` 最终是谁在用？

辅助命令：
```bash
ros2 topic echo /cmd_vel
ros2 topic info /scan
```

---

## Day 6｜加入你自己的节点（关键）

### 6.1 创建 package（Python 示例）
```bash
cd ~/ros2_ws/src
ros2 pkg create my_debug_node --build-type ament_python --dependencies rclpy std_msgs
```

### 6.2 示例功能
- 订阅 `/cmd_vel`
- 打印线速度 / 角速度

### 6.3 构建并 source
```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

### 6.4 加入 launch（可选进阶）
- 把你的 node 加进 Nav2 启动流程

---

## Day 7｜总结与复盘

你应该能说清楚：
- 系统 package 结构
- launch 组织方式
- TF / topic / 参数关系
- 仿真 ↔ 实机如何切换

最终成果（至少一个）：
- 系统结构图
- 节点通信图
- 启动流程说明

---

## 官方 Repo（建议收藏）

- TurtleBot3  
  https://github.com/ROBOTIS-GIT/turtlebot3
- TurtleBot3 Simulation  
  https://github.com/ROBOTIS-GIT/turtlebot3_simulations
- Navigation2  
  https://github.com/ros-planning/navigation2

---

## 最终定位

完成本清单后，你已经具备：
- 阅读 ROS 2 项目仓库的能力
- 修改 launch / 参数 / 仿真的能力
- 系统级机器人软件视角

> **这是 ROS 2 工程进阶的真正起点**

---
