### `find_package` 的标准语法（核心结构）

`find_package(...)` 是 **CMake 依赖管理的核心入口**

```cmake
find_package(<PackageName> [version] [EXACT] [QUIET] [REQUIRED]
             [COMPONENTS <components>...]
             [OPTIONAL_COMPONENTS <components>...]
             [CONFIG | MODULE]
)
```

`<PackageName>`

```cmake
find_package(Python3)
```

* 要查找的“包名”
* 本质：找一个 **配置文件 or 模块文件**

`[version]`

```cmake
find_package(Python3 3.8)
```

* 最低版本要求（默认 ≥）
* 如果写：

```cmake
EXACT
```

 必须完全匹配版本

`QUIET`

```cmake
QUIET
```

* 查找失败时：
  * 不报错
  * 不中断
* 常用于：
  * fallback机制（比如你写多个方案）

`REQUIRED`

```cmake
REQUIRED
```

* 查找失败：
  * 直接报错并停止 CMake

 和 QUIET 对比：

| 选项     | 行为               |
| -------- | ------------------ |
| QUIET    | 静默失败           |
| REQUIRED | 强制成功，否则退出 |

`COMPONENTS`

```cmake
COMPONENTS Interpreter Development NumPy
```

 表示：这个包里有多个“子模块”，你要指定要哪些

`OPTIONAL_COMPONENTS`

和 COMPONENTS 类似，但找不到不会报错

`CONFIG / MODULE`

控制查找方式：

| 模式           | 说明                               |
| -------------- | ---------------------------------- |
| MODULE（默认） | 用 CMake 自带的 `FindXXX.cmake`  |
| CONFIG         | 用库自己提供的 `XXXConfig.cmake` |

```cmake
find_package(Python3 ${PYTHON_BINDING_VERSION} QUIET 
             COMPONENTS Interpreter Development NumPy)
```

拆解为语法结构：

| 位置                      | 含义               |
| ------------------------- | ------------------ |
| Python3                   | 包名               |
| ${PYTHON_BINDING_VERSION} | 版本要求           |
| QUIET                     | 静默失败           |
| COMPONENTS                | 指定子模块         |
| Interpreter               | Python解释器       |
| Development               | 头文件 + libpython |
| NumPy                     | numpy头文件        |

翻译成人话：

 CMake 在说：

> “帮我找一个符合版本 `${PYTHON_BINDING_VERSION}` 的 Python3，
> 我需要：
>
> * Python 解释器
> * Python 开发库（用于编译C++绑定）
> * NumPy 支持
>   如果找不到先别报错”

find_package 背后到底干了什么（核心理解）

本质是：**找文件 + 设置变量**

CMake 会去找：

① Module 模式

```
/usr/share/cmake/Modules/FindPython3.cmake
```

② Config 模式

```
Python3Config.cmake
```

找到之后会设置变量：

比如 Python3：

```cmake
Python3_EXECUTABLE
Python3_INCLUDE_DIRS
Python3_LIBRARIES
Python3_NumPy_INCLUDE_DIRS
```

以及更现代的：

```cmake
Python3::Interpreter
Python3::Python
Python3::NumPy
```

这些叫：**Imported Targets（现代CMake核心概念）**

现代写法 vs 传统写法（非常重要）

传统（变量风格）

```cmake
include_directories(${Python3_INCLUDE_DIRS})
target_link_libraries(app ${Python3_LIBRARIES})
```

现代（推荐）

```cmake
target_link_libraries(app Python3::Python)
```

 优势：

* 自动带 include
* 自动带依赖
* 更安全

这个例子为什么要 NumPy？

这个点很关键

如果在做：

* pybind11
* TensorRT Python binding
* numpy array 互操作

必须要：Python3_NumPy_INCLUDE_DIRS

否则：#include <numpy/arrayobject.h>

会直接编译失败

 `find_package(...)` 本质就是：**在系统中查找某个库 → 加载配置 → 提供变量和 target → 供编译使用**

在 `find_package(Python3 ...)` 里，Interpreter 的作用不是“运行代码”，而是： **作为“信息源”和“环境锚点”，反向告诉 CMake：Python 生态到底长什么样**

 Interpreter 看成什么？不是“执行 Python 的工具”，而是： **Python 环境的“权威入口”**

它在 CMake 里到底干了什么？（关键机制）

当写：

```cmake
find_package(Python3 COMPONENTS Interpreter Development NumPy)
```

 实际发生的是：

Step 1 找到 Python 可执行文件

```bash
/usr/bin/python3
# 或
~/venv/bin/python
```

Step 2用这个解释器“反查环境” 

CMake 内部会执行类似：

```python
import sys
import sysconfig
import numpy
```

 获取的信息包括：

1 Python include 路径：sysconfig.get_paths()['include']，对应：Python3_INCLUDE_DIRS

2 libpython 路径 ：sysconfig.get_config_var('LIBDIR')， 对应：Python3_LIBRARIES

3 NumPy 头文件  numpy.get_include()   对应：Python3_NumPy_INCLUDE_DIRS

4 Python 版本 & ABI  sys.version  用来保证：编译版本一致、ABI兼容

本质：Interpreter = “环境探测器”

| 角色        | 作用                                 |
| ----------- | ------------------------------------ |
| Development | 提供“材料”（头文件 + lib）         |
| Interpreter | 提供“地图”（这些材料在哪、怎么用） |

必须用 Interpreter核心原因

原因1：Python安装是“非标准化”的

不像 C++：

```bash
/usr/include
/usr/lib
```

Python 是：

```bash
/usr/lib/python3.10
~/anaconda/envs/xxx
~/.venv/xxx
```

完全不固定！

原因2：NumPy路径只能运行时获取

```bash
site-packages/numpy/core/include
```

这个路径：

* 不在标准 include 目录
* 只能通过：

```python
numpy.get_include()
```

原因3：虚拟环境（致命）

可能：conda activate myenv， 那么：

| 项目   | 路径                             |
| ------ | -------------------------------- |
| python | ~/anaconda/envs/myenv/bin/python |
| numpy  | ~/anaconda/envs/myenv/lib/...    |

 **只有 Interpreter 知道这些**

如果没有 Interpreter， CMake 就变成“盲找”：

 可能出现：

1 找错 Python

```bash
系统 python3.10
vs
你实际用 python3.8
```

2 NumPy 丢失

```bash
fatal error: numpy/arrayobject.h
```

3 最严重：ABI mismatch 

```bash
undefined symbol: PyExc_TypeError
```

 类比：现在在做一件事： 编译 Python 扩展 没 Interpreter：就像：在一个陌生城市里找地址： 没地图、 没导航、 靠猜

 有 Interpreter：就像：有一个本地人带你：✔ 哪里是 include、✔ 哪里是 lib、✔ numpy在哪、✔ 当前环境是哪一个

 CMake 在这里其实做的是：把 Python 从“黑盒运行时”变成“可查询的构建系统数据源”

认知模型：要把这三个区分开：

| 组件        | 本质           |
| ----------- | -------------- |
| Interpreter | 环境信息来源   |
| Development | 编译资源       |
| NumPy       | Python生态依赖 |

Interpreter 在 CMake 里的作用不是执行代码，而是： **通过执行 Python，动态获取整个 Python 生态的真实配置（路径 + 版本 + ABI + 依赖）**

#### FindPython3.cmake

FindPython3.cmake` 本质就是： **先找到 Python 解释器 → 再用它执行 Python 代码 → 反向获取路径/版本/依赖**

真实流程：当你写：

```cmake
find_package(Python3 COMPONENTS Interpreter Development NumPy)
```

Step 1：找 Python 解释器

CMake 会尝试：

```bash
python3
python
python3.10
python3.8
```

或者你手动指定：

```cmake
set(Python3_EXECUTABLE /path/to/python)
```

 Step 2：执行 Python 脚本（关键！）

CMake内部会干类似这种事：

```cmake
execute_process(
    COMMAND ${Python3_EXECUTABLE} -c "..."
)
```

真正执行的 Python 代码

① 获取 Python 基本信息

```bash
python3 -c "
import sys
print(sys.version)
print(sys.executable)
"
```

② 获取 include / lib 路径（最关键）

```bash
python3 -c "
import sysconfig
print(sysconfig.get_paths())
"
```

返回类似：

```python
{
  'include': '/usr/include/python3.10',
  'platinclude': '/usr/include/python3.10',
  'purelib': '/usr/lib/python3.10/site-packages',
  ...
}
```

③ 获取 libpython

```bash
python3 -c "
import sysconfig
print(sysconfig.get_config_var('LIBDIR'))
print(sysconfig.get_config_var('LDLIBRARY'))
"
```

 可能得到：

```bash
/usr/lib
libpython3.10.so
```

④ 获取 NumPy 路径（重点）

```bash
python3 -c "
import numpy
print(numpy.get_include())
"
```

返回：

```bash
/home/user/.venv/lib/python3.10/site-packages/numpy/core/include
```

这些信息如何传回 CMake？

CMake 会解析 stdout，然后设置变量：

变量形式（传统）

```cmake
Python3_INCLUDE_DIRS
Python3_LIBRARIES
Python3_NumPy_INCLUDE_DIRS
Python3_EXECUTABLE
```

 现代形式（推荐）

```cmake
Python3::Interpreter
Python3::Python
Python3::NumPy
```

CMake 并不“自己找 Python”，它其实是在做： “我知道 Python 在哪”， “我问 Python 自己：你在哪？”

为什么必须这么设计？这是整个系统最关键的工程原因

原因1：Python环境是动态的

```bash
conda activate xxx
```

 路径全部变：

- include
- lib
- numpy

原因2：跨平台复杂性

| 平台    | Python结构           |
| ------- | -------------------- |
| Linux   | `/usr/lib/python3.x` |
| Windows | registry + DLL       |
| macOS   | framework            |

 CMake没法硬编码

原因3：NumPy完全不在标准路径

 必须 runtime 获取：

```python
numpy.get_include()
```

模拟一遍（强烈建议）

在终端运行：

 查看 include

```bash
python3 -c "import sysconfig; print(sysconfig.get_paths()['include'])"
```

查看 lib

```bash
python3 -c "import sysconfig; print(sysconfig.get_config_var('LIBDIR'))"
```

 查看 numpy

```bash
python3 -c "import numpy; print(numpy.get_include())"
```

会发现： CMake 做的事情 = 你手动查这些路径

关键坑

 坑1：多个 Python

```bash
which python3
```

 CMake找的 vs 你运行的不同

 坑2：虚拟环境没激活

 CMake找的是系统 Python，你运行的是 venv Python

 坑3：NumPy缺失

```bash
ModuleNotFoundError: numpy
```

 CMake直接找不到 NumPy include

 `FindPython3.cmake` 本质是：把 Python runtime 转化为 build-time metadata provider**

CMake 找 Python 的流程是：

1. 找到 Python 解释器
2. 运行 Python 代码
3. 让 Python 自己报告：include 在哪、lib 在哪、numpy 在哪
4. CMake 再用这些信息构建 C++ 项目



## 🔥 方向1（工程向）

👉 我带你写一个完整工程：

- pybind11 + numpy
- CMake + Python3
- Debug ABI mismatch

------

## 🔥 方向2（底层向）

👉 我带你拆：

- `Python3::Python` target内部是什么
- `target_link_libraries` 到底干了啥
- `.so` 如何被 import

------

你说一声你想走哪条，我直接带你进“工程实战级理解”。