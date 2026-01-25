注意:这个要和[这个](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)结合着看,这只是一些注意事项。

***

## 0) 背景与资源入口（Resources）

这一段告诉你：Humble 的 deb 包面向 **Ubuntu 22.04 (Jammy)**，并给出构建/仓库状态页等链接，方便你确认当前仓库可用性、架构（amd64/arm64）等。 ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))

------

## 1) Set locale：把系统语言环境设成 UTF-8

这一步是为了避免后续工具链（Python、CMake、colcon、终端输出等）在遇到非 ASCII 字符时出现编码问题。它做的事情是：

- 检查当前 locale 是否是 UTF-8
- 安装 locales 包
- 生成 `en_US.UTF-8`
- 设置 `LC_ALL` / `LANG` 并验证生效 ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))

------

## 2) Setup Sources：让 apt “认识 ROS 2 的软件源”

这一段是在配置 **ROS 2 官方 apt 源**，否则你执行 `apt install ros-humble-...` 会找不到包。它主要做了三件事：

1. 确保 Ubuntu 的 **Universe** 仓库启用（ROS 依赖里很多包在 Universe 里） ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))
2. 安装 curl 等工具
3. 通过安装 `ros2-apt-source` 这个 deb 包，把 **apt source 配置 + GPG key** 一并装好，并且后续仓库配置更新也能随这个包自动更新 ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))

------

## 3) Install ROS 2 packages：更新系统并选择安装哪一套 ROS 2

这部分开始真正安装 ROS 2（但还没“激活环境”）。流程是：

- `sudo apt update` 刷新索引
- `sudo apt upgrade` 让系统先升级到较新状态（文档特别提醒 22.04 早期版本里 `systemd/udev` 相关升级很关键，否则可能触发严重依赖问题） ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))
- 然后在三种安装“档位”里选一种：(ros-humble-desktop+ros-dev-tools)
  - `ros-humble-desktop`（ROS 2 核心;rcl / rclcpp / rclpy;rviz2;demo 节点 常用工具）⭐ 推荐安装方式（90% 人选这个）适合科研 / 机器人 / 仿真 / 真实系统;运行 ROS 的“能力;
  - `ros-humble-ros-base`（更精简，无 GUI）
  - `ros-dev-tools`（开发工具链，通常建议也装） ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)) 不影响 ROS 能不能跑;但对“写代码 / 编译 / 查问题”非常有用;强烈建议装（尤其是工程开发用户）开发辅助工具合集。ROS 的开发工具箱”，而不是“运行时依赖.一次性装齐,ROS 2 编译体系的核心,没有它，你就没法正经编 ROS 2 工程,ROS 里**非常关键但新手最容易忽略的工具**,自动帮你安装 ROS 包依赖的“系统依赖”;只跑现成 demo可不装;开发 ROS 的“工具”

***

**Environment setup 之前：把系统编码弄对 → 把 ROS 2 的 apt 源和密钥装好 → apt 更新/升级 → 安装你选择的 ROS 2 套件。** ([ROS](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html))

***

## 4) 配置 ROS 环境变量（必须做）

👉 **让当前终端“认识并能使用 ROS 2”。**

“ROS 2 装在哪？有哪些命令？有哪些库？以后运行节点时要去哪里找东西？”ROS 已经装在磁盘上了，但只有 `source setup.bash` 之后，它才真正“可用”。

***

**source `/opt/ros/humble/setup.bash` 会：**

1. 把 `ros2 / rviz2 / colcon` 加进 `PATH`
2. 告诉系统 ROS 装在哪（`AMENT_PREFIX_PATH`）
3. 让程序能找到 ROS 的动态库（`LD_LIBRARY_PATH`）
4. 让 Python 能 import ROS（`PYTHONPATH`）
5. 标记当前 ROS 版本（`ROS_DISTRO=humble`）

------

- `source` **只对当前终端生效**
- 新终端 / 新窗口 / 重启 → 全部失效
  👉 所以一般写进 `~/.bashrc` 自动加载

***

- **支持多工作空间叠加（overlay）**

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

- 后 source 的，会**覆盖 / 扩展**前面的环境
  👉 这是 ROS 多工程开发的核心机制

***

| 现象                      | 本质原因          |
| ------------------------- | ----------------- |
| `ros2: command not found` | 没 source         |
| 找不到包 / 节点           | 路径没加载        |
| `.so` 报错                | 动态库路径缺失    |
| Python 节点跑不了         | PYTHONPATH 没设置 |

***

> **安装 ROS 是“放到硬盘上”，
> Environment setup 是“把它接到你的终端里”。**

***

1️⃣ 先临时测试（当前终端）

```
source /opt/ros/humble/setup.bash
```

------

2️⃣ 永久写入 `.bashrc`

```
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 5) 验证 ROS 2 是否安装成功

ROS 2 的版本确认方式，**和普通 Linux 软件不一样**，常用下面几种

1️⃣ 检查 ROS 版本

```
echo $ROS_DISTRO
```

应能正常输出（无 command not found）。

看 ROS 2 包信息

```
ros2 pkg list

```

如果能刷出大量包名（几百上千行），说明 **ROS 2 完全正常**。

2) 如果你只是想看前 10 行，用这个更稳（避免 BrokenPipe）

方案 A：用 `sed`（不会触发 broken pipe）

```
ros2 pkg list | sed -n '1,10p'
```

方案 B：用 `head` 但让它更“温和”（通常也能避免）

```
ros2 pkg list | head -n 10
```

> 说明：
>  `BrokenPipeError` 在很多 Python 程序通过管道输出时都会出现（因为 `head` 读够就退出了）。它不影响功能本身。

------

## 

------

2️⃣ 跑官方 demo（非常重要）

**终端 1：**

```
ros2 run demo_nodes_cpp talker
```

**终端 2（新开一个）：**

```
ros2 run demo_nodes_py listener
```

你应该看到：

- talker 不断发消息
- listener 不断收到消息

👉 **这一步成功 = ROS 2 Humble 安装 100% 成功**