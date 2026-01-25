# ROS 2（Humble）在 Ubuntu 22.04 上：Parameter + Launch
> 适用对象：第一次系统性接触 ROS 2 的同学  
> 环境：Ubuntu 22.04（jammy）+ ROS 2 Humble  
> 示例工程：`~/rosser_ws`（工作空间）+ `rosser_demo`（Python 包）

---

## 0. 你将学到什么（完成后你会具备的能力）

1. **理解 ROS 2 工程的目录结构**：哪些东西放哪里，为什么要这样放  
2. **理解 Parameter（参数）**：如何在节点里声明/读取参数，如何在运行时覆盖参数  
3. **理解 Launch（启动编排）**：为什么要 launch，它与 `ros2 run` 的区别是什么  
4. **用 Launch 启动节点，并传入参数**：一条命令稳定复现运行环境  
5. **掌握最常见的坑**：例如文件放错位置、忘记 build、忘记 source 等

---

## 1. ROS 2 工作空间与包：目录结构必须搞清楚

### 1.1 正确的工作空间结构（colcon 工作空间）

工作空间（workspace）是 ROS 2 推荐的工程容器。正确结构如下：

```
rosser_ws/
├── src/                 # 你写的源码只放这里（手动维护）
│   └── rosser_demo/      # 一个 ROS 2 包（package）
│       ├── package.xml
│       ├── setup.py
│       ├── setup.cfg
│       ├── resource/rosser_demo
│       ├── launch/                     # ⭐ 放 launch 文件
│       │   └── rosser_demo.launch.py
│       └── rosser_demo/                # ⭐ Python 模块目录（必须与包名一致）
│           ├── __init__.py
│           ├── talker.py
│           └── listener.py
├── build/               # colcon 自动生成（可删）
├── install/             # colcon 自动生成（ros2 run/launch 实际从这里找）
└── log/                 # colcon 自动生成（编译日志）
```

**关键理解：**
- 你写的代码在 `src/` 里。
- 但是 **`ros2 run` 运行时使用的是 `install/` 里安装后的结果**。
- `build/ install/ log/` 都是编译生成物，出问题可以删掉重新 build。

---

### 1.2 为什么 `talker.py` 必须放在 `rosser_demo/rosser_demo/` 里？

你之前遇到的典型错误是：

```
ModuleNotFoundError: No module named 'rosser_demo.talker'
```

原因是：`setup.py` 里写了入口点：

```python
'talker = rosser_demo.talker:main'
```

这句话的意思是：Python 需要能 `import rosser_demo.talker`。  
所以你的 Python 文件必须满足模块路径：

- 模块包名：`rosser_demo`（目录）
- 模块文件：`talker.py`

也就是必须存在：

```
src/rosser_demo/rosser_demo/talker.py
```

如果你把 `talker.py` 放在：

```
src/rosser_demo/talker.py   ❌
```

那 Python 根本找不到 `rosser_demo.talker`，就会报错。

---

## 2. Parameter（参数）是什么？有什么用？

### 2.1 小白理解版：参数 = “运行时可配置的开关/数值”
你可以把 Parameter 理解为：
- 不改代码，也能改变节点行为的配置项
- 例如：发布频率、话题名、消息前缀、阈值、模型路径等

在真实机器人里，参数常用于：
- 不同相机/不同机具配置切换
- debug / release 模式切换
- 阈值与控制策略的快速调参

---

### 2.2 talker 节点参数设计（本例）

我们给 `talker` 设计 3 个参数：

| 参数名 | 类型 | 作用 | 默认值 |
|---|---|---|---|
| `publish_topic` | string | 发布到哪个 topic | `rosser_chatter` |
| `publish_period` | float | 发布间隔（秒） | `0.5` |
| `message_prefix` | string | 消息前缀 | `hello rosser` |

---

## 3. 改造 talker：声明参数 + 读取参数 + 用参数运行

文件位置（务必确认）：

```
~/rosser_ws/src/rosser_demo/rosser_demo/talker.py
```

代码（示例，可直接使用）：

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class RosserTalker(Node):
    def __init__(self):
        super().__init__('rosser_talker')

        # 1) 声明参数（declare）：告诉 ROS 这个节点有哪些参数，并给默认值
        self.declare_parameter('publish_topic', 'rosser_chatter')
        self.declare_parameter('publish_period', 0.5)  # seconds
        self.declare_parameter('message_prefix', 'hello rosser')

        # 2) 读取参数（get）：把参数取出来用于本节点逻辑
        self.publish_topic = self.get_parameter('publish_topic').get_parameter_value().string_value
        self.publish_period = self.get_parameter('publish_period').get_parameter_value().double_value
        self.message_prefix = self.get_parameter('message_prefix').get_parameter_value().string_value

        # 3) 简单保护：避免 period <= 0 导致 timer 异常
        if self.publish_period <= 0.0:
            self.get_logger().warn('publish_period <= 0, fallback to 0.5s')
            self.publish_period = 0.5

        # 4) 用参数创建 publisher 和 timer
        self.pub = self.create_publisher(String, self.publish_topic, 10)
        self.timer = self.create_timer(self.publish_period, self.on_timer)
        self.count = 0

        self.get_logger().info(
            f'Configured: topic="{self.publish_topic}", period={self.publish_period}, prefix="{self.message_prefix}"'
        )

    def on_timer(self):
        msg = String()
        msg.data = f'{self.message_prefix} #{self.count}'
        self.pub.publish(msg)
        self.get_logger().info(msg.data)
        self.count += 1


def main():
    rclpy.init()
    node = RosserTalker()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 4. Launch（启动文件）是什么？有什么作用？

### 4.1 小白理解版：Launch = “一键启动配置”
你可以把 launch 理解为：
- 把你平时一大串 `ros2 run ... --ros-args -p ...` 固化成一个文件  
- 以后只需要一条命令就能启动一整套系统（多个节点、参数、命名空间、remap 等）

### 4.2 为什么你现在“感觉不到区别”？
因为你目前只是一个节点、少量参数——命令行也能凑合。  
但一旦你进入真实工程（相机节点 + 感知 + 规划 + 控制），你会遇到：
- 需要启动多个节点
- 参数很多且容易写错
- 启动顺序/命名空间/话题映射复杂
- 给同事/换机器时无法复现

Launch 能解决的核心痛点就是：
> **一键可复现、可版本管理、可扩展的启动编排。**

---

## 5. 新增 Launch 文件：把参数集中管理并传给节点

### 5.1 创建 launch 目录与文件

文件位置（必须是包目录下的 `launch/`）：

```
~/rosser_ws/src/rosser_demo/launch/rosser_demo.launch.py
```

示例代码：

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration

from launch_ros.actions import Node


def generate_launch_description():
    # 1) 声明 launch 参数（命令行可覆盖）
    publish_topic = LaunchConfiguration('publish_topic')
    publish_period = LaunchConfiguration('publish_period')
    message_prefix = LaunchConfiguration('message_prefix')

    return LaunchDescription([
        DeclareLaunchArgument(
            'publish_topic',
            default_value='rosser_chatter',
            description='Topic name for the talker publisher'
        ),
        DeclareLaunchArgument(
            'publish_period',
            default_value='0.5',
            description='Publish period in seconds'
        ),
        DeclareLaunchArgument(
            'message_prefix',
            default_value='hello rosser',
            description='Prefix text for published messages'
        ),

        # 2) 启动 talker 节点，并把参数传进去
        Node(
            package='rosser_demo',
            executable='talker',
            name='rosser_talker',
            output='screen',
            parameters=[{
                'publish_topic': publish_topic,
                'publish_period': publish_period,
                'message_prefix': message_prefix,
            }]
        ),
    ])
```

**它做了什么？**
- 声明了 3 个“launch 级别”的参数（可在命令行覆盖）
- 启动 `rosser_demo` 包里的 `talker` 可执行入口
- 把 launch 参数传给节点参数（Node(parameters=[...])）

---

## 6. 非常关键的一步：让 launch 文件被安装（否则 ros2 launch 找不到）

ROS 运行时会从 `install/share/<pkg>/launch/` 查找 launch 文件。  
所以你必须在 `setup.py` 的 `data_files` 里把 launch 安装进去。

### 6.1 修改 `setup.py`

确保有：

```python
import os
from glob import glob
```

并在 `setup(...)` 里包含（或加入）：

```python
data_files=[
    ('share/ament_index/resource_index/packages', ['resource/rosser_demo']),
    ('share/rosser_demo', ['package.xml']),
    (os.path.join('share', 'rosser_demo', 'launch'), glob('launch/*.launch.py')),
],
```

---

## 7. 编译与运行（流程一定要按这个顺序）

### 7.1 编译（新增文件/改入口点时必须重新 build）

```bash
cd ~/rosser_ws
colcon build --symlink-install
```

### 7.2 source（每次新开终端都要）

```bash
source /opt/ros/humble/setup.bash
source ~/rosser_ws/install/setup.bash
```

---

## 8. 验证：Parameter 生效 + Launch 可运行

### 8.1 直接 run 并覆盖参数（不使用 launch）

```bash
ros2 run rosser_demo talker --ros-args \
  -p publish_period:=0.2 \
  -p message_prefix:="hi" \
  -p publish_topic:="my_topic"
```

另开终端观察：

```bash
ros2 topic echo /my_topic
```

---

### 8.2 使用 launch（推荐工程方式）

启动默认配置：

```bash
ros2 launch rosser_demo rosser_demo.launch.py
```

覆盖 launch 参数（会传递给节点参数）：

```bash
ros2 launch rosser_demo rosser_demo.launch.py \
  publish_period:=0.2 \
  message_prefix:="launch_hi" \
  publish_topic:=launch_topic
```

---

## 9. 常见坑（小白必看）

### 9.1 文件放错位置（你已遇到）
**现象：**
`ModuleNotFoundError: No module named 'rosser_demo.talker'`

**原因：**
`talker.py` 没放在 `src/rosser_demo/rosser_demo/` 下。

**解决：**
把 `.py` 文件放回正确的 Python 模块目录，再重新 build。

---

### 9.2 修改了代码但运行还是旧的
**原因：**
忘了 source `install/setup.bash`，或者没有重新 build。

**解决：**
```bash
cd ~/rosser_ws
colcon build --symlink-install
source ~/rosser_ws/install/setup.bash
```

---

### 9.3 `ros2 launch` 找不到 launch 文件
**原因：**
- launch 文件没在 `launch/` 目录
- `setup.py` 没把 launch 安装进 `data_files`
- 忘了重新 build / source

**解决：**
按本文第 6、7 节检查并重建。

---

### 9.4 清理重来（遇到奇怪问题的万能手段）
```bash
cd ~/rosser_ws
rm -rf build install log
colcon build --symlink-install
source install/setup.bash
```

---

## 10. 下一步建议（更工程化）
当你后续节点变多时，建议：
1. 用 launch 一次性启动多个节点（talker + listener + 其他）
2. 参数从 launch 迁移到 YAML（更适合大型配置）
3. 引入 namespace / remap（多相机、多机器人必备）

---

## 附：一张“你该记住的因果链”
```
你写的源码（src/）
   ↓ colcon build
安装产物（install/）
   ↓ source install/setup.bash
ros2 run / ros2 launch 从 install/ 中找到可执行入口与 launch 文件
```

只要这条链不断，ROS 工程就稳定。
