## Python 在工程里是怎么“被构建 / 被安装 / 被当成软件使用”的？

ROS举例子

> **`setup.py` = 构建脚本**
> **`setuptools` = 执行构建的工具库**

| C++            | Python     |
| -------------- | ---------- |
| CMakeLists.txt | setup.py   |
| cmake / make   | setuptools |

### `setup.py`

`setup.py` 本质是：一个 Python 脚本，用来描述“这个包怎么安装”

典型结构

```python
from setuptools import setup

setup(
    name='my_pkg',
    version='0.0.1',
    packages=['my_pkg'],
    install_requires=['numpy'],
)
```

 它描述了

- 包名
- 版本
- 包含哪些模块
- 依赖什么库
- 可执行入口（ROS2 很关键）

------

### setuptools 

setuptools 是 Python 的“构建 + 安装 + 运行入口生成工具”

setuptools 的本质是：把你的 Python 代码从“脚本”升级为“可安装、可运行、可被系统管理的软件包”

`setuptools` 是：

 Python 官方标准构建工具库
 负责“真正干活”的

它会：

```text
1. 打包代码
2. 安装到系统 / 虚拟环境
3. 生成可执行脚本
4. 处理依赖
```

 setup.py 不干活，setup(...)，只是**声明**

真正执行的是 setuptools

比如：python setup.py install

 实际流程：setup.py → 调用 setuptools → 完成安装

 **`setuptools` 的作用是：把你的代码“打包并安装成一个标准 Python 包”**

#### Python包

不是简单一个文件夹，而是符合 Python 规范 + 可安装 + 可被环境识别

decision_pkg/
 ├── __init__.py
 ├── node.py

“安装成一个标准 Python 包 + 注册运行入口 + 纳入系统环境”

ROS2 要求所有模块都必须是“可安装的软件单元”

setuptools 的作用就是把 Python 脚本 → 变成 ROS2 可管理的模块

| C++                       | Python                 |
| ------------------------- | ---------------------- |
| 编译成 `.so` / 可执行文件 | 安装到 `site-packages` |
| main()                    | entry_points           |
| 链接库                    | import                 |

------

### 在 ROS2（colcon）里的作用

在 ROS 2 中当 colcon 遇到：setup.py

就判断这是 ament_python 包

然后执行：

```bash
python setup.py build
python setup.py install
```

#### ROS2 中一个典型 setup.py

```python
from setuptools import setup

package_name = 'decision_pkg'

setup(
    name=package_name,
    version='0.0.0',
    packages=[package_name],

    install_requires=['setuptools'],

    entry_points={
        'console_scripts': [
            'decision_node = decision_pkg.node:main',
        ],
    },
)
```

####  entry_points

```python
'decision_node = decision_pkg.node:main'
```

 意味着：ros2 run decision_pkg decision_node

其实在运行：decision_pkg/node.py → main()

1 Python源码 ≠ Python包：.py 文件 → 只是代码

2 setup.py → 把代码变成“可安装的软件”：源码 → 安装到系统 → 可被 import / run

3  install 目录（ROS2关键）

```text
install/
 ├── lib/
 ├── python/
 ├── share/
```

 ROS2 运行的是：**install 里的内容，不是 src 里的**

------

现在做机器人系统：

```text
决策模块（Python）
感知模块（C++）
```

 Python部分：

- 用 setup.py 定义接口
- 用 colcon 安装
- 用 ROS2 调用

 C++部分：

- 用 CMake 编译

 colcon统一调度

------

#### 常见坑

1 改了 Python 代码但没生效

原因：ROS2 用的是 install 里的代码

正确做法

```bash
colcon build
source install/setup.bash
```

或者：

```bash
colcon build --symlink-install
```

 直接软链接 src（开发必备）

> Python 默认是“脚本语言”
> setup.py + setuptools → 把它变成“工程化软件包”

> **setup.py 是“描述怎么安装包”，setuptools 是“执行安装过程”的工具**

------

### /install/

 `install/` 里的三块：**lib / python / share**。

在 ROS 2 里：

```text
install/
 ├── lib/      ← 可执行程序 + 动态库（运行入口）
 ├── lib/pythonX/ ← Python 包（被 import 的代码）
 ├── share/    ← 资源文件（配置/launch/描述等）
```

 本质是把一个包拆成三类资产：

| 类型       | 作用             |
| ---------- | ---------------- |
| **lib**    | “能运行的东西”   |
| **python** | “能被调用的代码” |
| **share**  | “运行需要的资源” |

------

#### 🔹1  lib —— 运行入口 & 二进制

```text
install/lib/<pkg>/
```

里面放的是：

#####  ① 可执行文件（最关键）

- C++ 编译出来的二进制
- Python 生成的 entry_point 脚本

例如：

```text
decision_node
perception_node
```

 你运行：

```bash
ros2 run pkg node
```

本质就是执行这里的文件

------

#####  ② 动态库（.so）

```text
libxxx.so
```

 用于：

- C++节点
- 插件（pluginlib）
- 算法库（比如你用的 TensorRT 推理模块）

------

#### 🔹 2 python —— Python 包本体

```text
install/lib/python3.x/site-packages/
```

 这里本质就是： Python 的“安装目录”（和 pip install 一样）

```text
my_pkg/
 ├── __init__.py
 ├── node.py
```

 作用：import my_pkg

------

 `lib/pkg/decision_node` 会：import my_pkg.node

所以：**lib 是入口，python 是代码本体**

------

#### 🔹 3 share —— 资源层（非常重要）

```text
install/share/<pkg>/
```

这里放：

#####  ① launch 文件

```text
launch/*.py
ros2 launch pkg xxx.launch.py
```

------

#####  ② 配置文件

```text
config/*.yaml
```

比如：

- PID参数
- 模型路径
- 相机参数

------

#####  ③ URDF / xacro（机器人模型）

------

#####  ④ package.xml

 用于：

- ros2 pkg 查找
- 工具链解析

------

 share 的本质“程序运行时依赖的数据，而不是代码”

------

 三者关系（非常关键）

可以这样理解：

```text
        ros2 run
            ↓
      install/lib/pkg/node   ← 入口
            ↓
   import python package     ← python代码
            ↓
   读取 config / launch      ← share资源
```

 完整闭环：lib（入口） → python（逻辑） → share（配置）

------

现在的机器人系统：

```text
感知（C++）
决策（Python）
控制（C++）
```

install 里对应：

------

perception_pkg（C++）

```text
lib/
 ├── perception_node
 ├── libperception.so
share/
 ├── config/camera.yaml
```

------

decision_pkg（Python）

```text
lib/
 ├── decision_node   ← 启动脚本
python/
 ├── decision_pkg/
share/
 ├── config/strategy.yaml
```

如果没有这三层划分，会发生：

 代码和资源混乱
Python / C++ 无法统一
 多 workspace 无法 overlay
 ros2 run / launch 无法工作

> ROS2 不是“运行代码”，而是“运行安装后的软件包”

> **lib 是运行入口，python 是代码本体，share 是运行资源——三者共同构成一个可执行的 ROS2 包**

------



### /install/python

`install/` 里有 Python，是因为 **ROS2 运行的不是 src 代码，而是“安装后的包”**
 Python 包也必须“安装”才能被系统统一发现和调用

在 ROS 2 的设计里：**所有包（C++ / Python）都必须变成“已安装软件”**

统一放到：install/,核心原因（工程本质）

#### ① 统一运行入口（不区分语言）

无论你是：

- C++ 节点
- Python 节点

最终都是：

```bash
ros2 run <package> <node>
```

 ROS2 会去：

```text
install/
```

找这个节点

------

#### ② Python 不是“随便 import”的

以为 Python 可以直接：import my_pkg

但在 ROS2 里：必须通过 **环境变量注册后的路径**

典型结构：

```text
install/
 ├── lib/
 │    └── my_pkg/
 │         └── decision_node   ← 可执行入口
 ├── lib/python3.x/site-packages/
 │    └── my_pkg/              ← Python源码在这里
 ├── share/
 │    └── my_pkg/
```

------

关键两块

1 site-packages（真正代码）

```text
install/lib/python3.x/site-packages/my_pkg/
```

 相当于：Python 的“安装目录”（类似 pip install）

------

2 lib/my_pkg/（可执行入口）

```text
decision_node
```

 实际是：setuptools 生成的启动脚本

执行：ros2 run my_pkg decision_node

本质是：

```text
1. 找 install/lib/my_pkg/decision_node
2. 执行这个脚本
3. 脚本调用 Python main()
```

------

 如果不用 install

会遇到：

- import 找不到包
- entry_point 不存在
- 多 workspace 无法叠加
- 依赖混乱

------

 install 的作用

```text
src/        → 开发区
build/      → 编译中间产物
install/    → 运行环境（标准化）
```

 install 就是：**一个“可运行的软件发布目录”**

#### 开发技巧

```bash
colcon build --symlink-install
```

 效果：install → 软链接到 src

好处：

- 改代码不用重新 build
- Python 直接生效

| 语言   | 开发目录 | 运行目录              |
| ------ | -------- | --------------------- |
| C++    | src      | install/lib           |
| Python | src      | install/site-packages |

 ROS2强制统一：**全部走 install**

> **install 里的 Python，本质就是“被标准化安装后的 Python 包”，用于统一调度和运行**

------

#### 既然 lib 里已经有可执行入口了，为什么还要单独放一份 Python 本体？

lib 里的不是代码本体，只是“启动器（wrapper）”真正的 Python 逻辑必须以“包”的形式存在（site-packages）

```
install/
 ├── lib/pkg/decision_node        ← 启动脚本（很薄）
 ├── lib/python3.x/site-packages/
 │    └── decision_pkg/           ← 真正代码
```

##### ① lib 里的“可执行文件”其实只是一个壳

这个文件通常长这样（简化）：

```
#!/usr/bin/env python3
from decision_pkg.node import main

if __name__ == "__main__":
    main()
```

 它本质就是：**一个入口跳转**

 这个脚本自己**没有业务逻辑**

 它必须：import decision_pkg

 所以问题来了,如果没有 Python 本体：site-packages/decision_pkg 不存在

 会直接报错：ModuleNotFoundError: No module named 'decision_pkg'

------

#####  ② 为什么不直接把代码放 lib？

那直接把 Python 代码放 lib 不就行了？

答案是：不行（工程上会炸）

------

###### 原因1：Python生态标准

Python 的标准是：site-packages/, 所有 import 都基于这个结构

------

###### 原因2：模块化

```
import perception_pkg
import decision_pkg
```

如果没有 package 结构：

- 无法复用
- 无法跨包调用
- 无法依赖管理

------

###### 原因3：多入口复用

一个包可能有多个节点：

```
decision_pkg/
 ├── node1.py
 ├── node2.py
lib/
 ├── node1
 ├── node2
```

所有入口共享同一个代码库

------

#####  ③ ROS2必须“工程化 Python”

在 ROS 2 里：Python 不再是“脚本”，而是“软件包”

 脚本方式

```
python node.py
```

------

 ROS2方式

```
ros2 run pkg node
```

 中间多了一层：入口脚本（lib） → Python包（site-packages）

现在做机器人系统：

```
感知（C++）
决策（Python）
控制（C++）
```

 Python必须具备：

- 可复用（被多个模块调用）
- 可依赖（被其他包 import）
- 可发布（install 后统一管理）

这三点都要求：必须是标准 Python package（site-packages）

| 层             | 类比             |
| -------------- | ---------------- |
| lib            | main函数（入口） |
| python package | 类库（逻辑实现） |

------

 如果没有 Python 本体会失去：

- import 能力
- 模块复用
- 依赖管理
- ROS2 包系统兼容

 整个系统直接崩

> **lib 负责“怎么启动”，python 本体负责“做什么事情”**

------

### 代码“能被 import、能被复用”

 **想让代码“能被 import、能被复用”，就应该按 Python 包来组织（带 `__init__.py`）** 但：**不是“必须”，而是“工程上强烈建议”**

要写 `__init__.py`？作用本质让这个目录成为“Python包（package）”

例如：

```
decision_pkg/
 ├── __init__.py   ← 关键
 ├── node.py
 ├── utils.py
```

 有了它可以：from decision_pkg import utils

 没有它（旧行为）在老版本 Python（<3.3）：不能 import 

------

 现在（Python3）,即使没有 `__init__.py`：也可能 import 成功（namespace package）

 但：**ROS2工程里不建议这么干**

------

 为什么工程上“必须写”？现在不是写脚本，是在做系统（很关键）

在 ROS 2 里：

####  原因1：保证稳定 import

```
import decision_pkg
```

 有 `__init__.py`：

- 行为稳定
- 不受路径影响

------

####  原因2：和 setuptools 完美配合

```
packages=[package_name]
```

 setuptools 会找：

```
decision_pkg/__init__.py
```

------

 原因3：明确模块边界（非常重要）

你现在系统越来越复杂：

```
perception_pkg
decision_pkg
control_pkg
```

 每个都是一个**独立模块**

------

####  `__init__.py` 里面要写什么？

最简单写法

```
# 空文件就行
```

------

稍微工程化一点

```
from .utils import some_func
from .node import main
```

 作用：

```
from decision_pkg import main
```

------

 更高级用法

```
__all__ = ["main", "some_func"]
```

 控制导出接口

`__all__` 主要控制这件事：

```python
from decision_pkg import *
```

也就是**星号导入时，哪些名字会被导出**。

目录：

```text
decision_pkg/
 ├── __init__.py
 ├── node.py
 └── utils.py
```

`node.py`：

```python
def main():
    print("run main")

def hidden_func():
    print("internal")
```

`utils.py`：

```python
def some_func():
    print("some func")
```

`__init__.py`：

```python
from .node import main
from .utils import some_func

__all__ = ["main", "some_func"]
```

然后外部写：

```python
from decision_pkg import *
```

实际只会导入：

```python
main
some_func
```

不会导入其他内部函数。

`__all__` **不阻止普通导入**。

比如即使没写进 `__all__`，别人仍然可以：

```python
from decision_pkg.node import hidden_func
```

所以它不是“权限控制”，而是**接口约定**。

可以把 `__init__.py` 理解成包的“门面”：

```python
from .planner import decide_shift
from .filter import smooth_shift

__all__ = [
    "decide_shift",
    "smooth_shift",
]
```

这样别人用你的包时，只看到你希望暴露的核心接口：

```python
from decision_pkg import decide_shift, smooth_shift
```

而不是到处 import 内部文件。

> `__all__` 是告诉使用者：“这些是这个包推荐对外使用的正式接口。”

写 Python 工程代码时，应该把功能组织成包（带 `__init__.py`）
 这样才能被 import、被 setuptools 管理、被 ROS2 调用

