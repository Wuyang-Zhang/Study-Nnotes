



------

# ROS 2 Humble 工作空间与包结构详解  
## ——以 rosser_ws / rosser_demo 为例（已验证可运行）

> 适用环境：
> - Ubuntu 22.04 (jammy)
> - ROS 2 Humble
> - 构建工具：colcon
> - 语言：Python（ament_python）

---

## 一、目标说明

本文档目标：

- 从 **0** 创建一个 ROS 2 工作空间
- 创建一个 **可运行的 Python 包**
- 跑通 `ros2 run`
- **彻底理解目录结构为什么要这样放**
- 避免 `ModuleNotFoundError` 等典型错误

---

## 二、最终正确的目录结构（非常重要）

这是**正确、标准、推荐**的结构：

```
rosser_ws/
├── src/ # 源码区（你唯一手动写代码的地方）
│ └── rosser_demo/ # 一个 ROS 2 包
│ ├── package.xml # 包的元信息（依赖、名称、版本）
│ ├── setup.py # Python 包安装与入口点声明
│ ├── setup.cfg
│ ├── resource/
│ │ └── rosser_demo
│ └── rosser_demo/ # ⭐ Python 模块目录（必须同包名）
│ ├── **init**.py
│ ├── talker.py # 发布者节点
│ └── listener.py # 订阅者节点
│
├── build/ # colcon 生成（中间文件）
├── install/ # ⭐ colcon 安装结果（ros2 run 从这里找）
└── log/ # 编译日志
```



### ⭐ 关键结论一句话

> **`ros2 run` 运行的不是 `src/` 里的文件，  
> 而是 `install/` 里“被正确安装的 Python 模块”。**

---

## 三、完整创建流程（已验证）

### 1️⃣ 创建工作空间

```bash
mkdir -p ~/rosser_ws/src
cd ~/rosser_ws
```

------

### 2️⃣ 创建 Python 包

```bash
cd ~/rosser_ws/src
ros2 pkg create rosser_demo \
  --build-type ament_python \
  --dependencies rclpy std_msgs
```

------

### 3️⃣ 正确放置节点文件（关键）

进入 **Python 模块目录**：

```bash
cd ~/rosser_ws/src/rosser_demo/rosser_demo
```

在这里创建：

- `talker.py`
- `listener.py`

⚠️ **不是** 放在：

```
src/rosser_demo/talker.py   ❌
```

而必须是：

```
src/rosser_demo/rosser_demo/talker.py   ✅
```

------

### 4️⃣ setup.py 中注册入口点

编辑：

```bash
nano ~/rosser_ws/src/rosser_demo/setup.py
```

确保有：

```python
entry_points={
    'console_scripts': [
        'talker = rosser_demo.talker:main',
        'listener = rosser_demo.listener:main',
    ],
},
```

含义解释：

- `rosser_demo.talker`
  👉 Python 模块路径
- `main`
  👉 文件里的 `main()` 函数

------

### 5️⃣ 编译并安装

```bash
cd ~/rosser_ws
colcon build --symlink-install
source install/setup.bash # 第一种
#--------------------------------
# 永久
echo "source ~/rosser_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

------

### 6️⃣ 运行验证

```bash
ros2 run rosser_demo talker
ros2 run rosser_demo listener
```

------

## 四、为什么“放错目录就会报错？”

你遇到的错误是：

```
ModuleNotFoundError: No module named 'rosser_demo.talker'
```

### 根本原因只有一句话：

> **Python import 路径 ≠ ROS 包路径**

------

### ROS 2 Python 包的加载逻辑是：

1. `colcon build`
2. 把 `rosser_demo/rosser_demo/*.py`
3. 安装到：

```
install/rosser_demo/lib/python3.10/site-packages/rosser_demo/
```

1. `ros2 run` 实际执行的是：

```
install/.../talker  → import rosser_demo.talker
```

------

### ❌ 你当时的情况（典型错误）

```
src/rosser_demo/
├── talker.py        ❌
├── listener.py      ❌
└── rosser_demo/
```

👉 `rosser_demo.talker` 根本不存在
👉 Python import 失败
👉 报 `ModuleNotFoundError`

------

## 五、每个目录“是干什么的？”

### 📁 src/

- 你**唯一应该手动改代码的地方**
- Git 管理
- 不会被自动删除

------

### 📁 build/

- CMake / Python 构建中间产物
- **可以随时删**
- 出问题：`rm -rf build`

------

### 📁 install/ ⭐

- **ROS 运行时真正使用的代码**
- `ros2 run` 从这里找
- source 的就是这里的 `setup.bash`

------

### 📁 log/

- 编译日志
- 查 colcon 报错用

------

## 六、工程级注意事项（非常重要）

### ⚠️ 1. 改 Python 文件后，要不要重新 build？

- 内容改了（函数逻辑） → ❌ 不一定
- **新增 / 移动文件 / 改入口点** → ✅ 必须重新 build

------

### ⚠️ 2. 报错时第一反应

```bash
rm -rf build install log
colcon build --symlink-install
```

这是 **ROS 工程里的“清缓存重来”**。

------

### ⚠️ 3. 永远记住这条映射关系

```
setup.py entry_points
        ↓
Python 模块路径
        ↓
install/ 里的 site-packages
        ↓
ros2 run
```

只要这条链条不断，ROS 一定能跑。

------

## 七、你现在已经掌握了什么（阶段性总结）

✅ ROS 2 工作空间
✅ Python 包结构
✅ colcon 构建模型
✅ ros2 run 的真实执行逻辑
✅ 一个“工程级”的排错案例

> **你已经不是“只会照教程敲命令”的状态了。**



