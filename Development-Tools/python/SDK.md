## pyinstaller PyPI

### usage

#### --onedir

#### --onefile  参数

`pyinstaller --onefile example_module.py` 和 `pyinstaller example_module.py` 之间的主要区别在于生成的可执行文件格式。

1. **`pyinstaller example_module.py`**

* 该命令将 `example_module.py` 打包成一个目录（通常是在 `dist/` 目录下，名称为 `example_module/`）。
* 这个目录包含多个文件，包括：
  * **可执行文件** ：`example_module`（Linux 或 MacOS）或 `example_module.exe`（Windows）。
  * **依赖的库和资源** ：PyInstaller 会将 Python 解释器、标准库、第三方依赖库等一并打包成多个文件。
* 用户需要确保将整个 `example_module/` 目录一起分发。

2. **`pyinstaller --onefile example_module.py`**

* 该命令将 `example_module.py` 打包成  **单个可执行文件** 。
* 所有的依赖、库和 Python 解释器都被打包到一个文件中，生成的可执行文件将更大。
* 这种方式更适合需要分发的场景，因为用户只需要一个文件即可运行，而不需要处理多个文件和目录。
* 但是，生成的文件通常会稍微大一些，因为它将所有必要的内容都包含在一个文件中。

总结：

* **`pyinstaller example_module.py`** ：生成一个包含多个文件的文件夹（包含可执行文件和所有依赖）。
* **`pyinstaller --onefile example_module.py`** ：生成一个包含所有内容的单一可执行文件。

#### **--paths 用法**

如果没有使用 `--paths` 或 `--hidden-import` 明确指定额外的包路径，PyInstaller 会默认从系统安装的 Python 环境中查找和打包已安装的库和模块，包括通过 `pip` 安装的包，通常是 Python 环境中的 `site-packages` 目录。

`--paths` 选项用于告诉 PyInstaller 搜索额外的目录路径，以便它能够找到自定义模块或包。这个选项常用于 Python 脚本引用了某些自定义的模块，而这些模块不在默认的 Python 路径下时。

```python-repl
from models.stdc_model import model_stages
from modelswq.pidnet_model import pidnet
```

```bash
pyinstaller --paths=/path/to/project/src/models --paths=/path/to/project/src/modelswq --onefile example_with_dependency.py
```

#### --hidden-import 参数

显式告诉 PyInstaller 打包某些未自动检测到的模块。

##### 懒加载 Lazy Loading

懒加载（Lazy Loading）是一种延迟加载技术，它意味着程序或库在启动时不会立即加载所有模块或资源，而是在真正需要时才加载它们。这通常用于优化性能和节省内存，因为只有在某个特定模块或资源被实际使用时，它才会被加载到内存中。

在 Python 中，懒加载的经典例子就是某些模块在使用时才会被导入，而不是在程序一开始就导入。这通常是为了提高程序的启动速度，避免加载不必要的模块。`matplotlib` 是一个数据可视化库，其中 `mpl_toolkits.mplot3d.Axes3D` 这个模块在大多数使用 `matplotlib` 绘图时并不会立即加载。只有当你真正调用它时，它才会被加载。这就是懒加载的一种应用。

**关键点：**

1. **懒加载是模块行为** ：

* 懒加载通常是由模块内部设计决定的。模块可能通过某些机制（例如在需要时才初始化或导入某些子模块）来延迟加载资源。
* 并不是所有模块都会使用懒加载机制。只有一些设计上支持懒加载的库，或者依赖于特定条件触发加载的库，才会表现出懒加载的特性。

注意：Python 的 `import` 语句本身并不决定模块是否懒加载。`import` 只是让你引入一个模块。如果模块本身有懒加载的特性，那么即使你在代码中使用了 `import`，它也不会立即加载所有资源。

懒加载通常用于一些较大的库或有复杂子模块的库。例如：* `matplotlib` 在不使用 3D 绘图时，不会加载 `mpl_toolkits.mplot3d`。

* 一些大型框架（例如 `TensorFlow` 或 `PyTorch`）可能会延迟加载特定功能或模型，直到你真正需要它们时。

举例：

```python
# 是pip安装  
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
from collections import Counter  
```

像 `matplotlib` 或 `mpl_toolkits` 这样的库时，PyInstaller 通常会自动识别并包含这些库。然而，有时 PyInstaller 可能无法正确识别某些模块，特别是那些动态导入的模块或某些特殊子模块。

`collections` 是 Python 标准库的一部分，通常不需要 `--hidden-import`，如果 PyInstaller 提示找不到 `collections` 的问题，显式地添加它。

```bash
pyinstaller --paths=/path/to/your/python/env/lib/site-packages
    --hidden-import=matplotlib
    --hidden-import=mpl_toolkits.mplot3d
    --onefile example_with_dependencies.py
```

#### **--add-data 用法**

`--add-data` 选项用于将额外的非 Python 文件（如数据文件、模型文件、配置文件、图片等）包含到打包的可执行文件中。对于依赖文件，如模型文件、图片文件等，使用此选项可以确保它们也被正确地打包。

格式：

```
--add-data "源路径;目标路径"
```

* **源路径** ：你希望打包的文件或目录的路径。
* **目标路径** ：这些文件或目录在打包后的可执行文件中的存放位置。

打包后的可执行文件将数据文件（如 `model_weights.h5`）存放在临时目录中。

举例：

```bash
pyinstaller --paths=/path/to/project/src/models --paths=/path/to/project/src/modelswq --add-data "data/model_weights.h5:data" --add-data "data/config.json:data" --onefile example_with_dependency.py
```

注意：

* `--add-data` 中的路径分隔符在 Windows 和 Linux 上不同：
  * **Windows** ：使用分号 `;` 作为分隔符。
  * **Linux/MacOS** ：使用冒号 `:` 作为分隔符。

#### --add-binary

使用 `tensorrt` 和 `pycuda`，这些库需要特别处理。确保它们的路径在打包时被正确识别和处理，特别是在 ARM 设备或自定义环境中可能需要额外的配置。

在 ARM 设备上，可能需要将 TensorRT 和 CUDA 相关的动态库手动包含在打包的可执行文件中。这可以通过 `--add-binary` 选项来实现：

```bash
pyinstaller --add-binary "/path/to/cuda/libs/.so:/path/to/libs" --add-binary "/path/to/tensorrt/libs/.so:/path/to/libs" --onefile example_with_dependency.py
```

`--add-binary` 将会将 `.so` 或 `.dll` 文件添加到打包的可执行文件中。左侧是源路径（即库文件的实际位置），右侧是目标路径（打包后在可执行文件中的存放位置）。

对于 ARM 设备，尤其是没有标准 CUDA 环境的设备，需要确保可执行文件在运行时能够正确加载 TensorRT 和 PyCUDA 的共享库。为此，使用 `LD_LIBRARY_PATH` 环境变量来指定库的查找路径，或者通过代码手动加载库。

```python
import os
import pycuda.driver as cuda
import tensorrt as trt手动指定库路径

os.environ['LD_LIBRARY_PATH'] = '/path/to/cuda/libs:/path/to/tensorrt/libs' + os.pathsep + os.environ.get('LD_LIBRARY_PATH', '')初始化 

PyCUDA 和 TensorRTcuda.init()
```

#### --debug all  调试

`--debug all` 来查看更详细的调试信息，帮助识别哪些模块没有被正确打包。

### Examples

#### 打包Python脚本

```
# 示例一：hello.py

def say_hello():
    print("Hello, World!")

if __name__ == '__main__':
    say_hello()

```

PyInstaller将会自动分析脚本的依赖关系，并生成可执行文件

目录结构

```bash
|--hello_test.py
|--build
|------hello_test/
|--dist
|------hello_test
|----------hello_test
|----------_internal/
|--hello_test.spec
```

源文件：/home/rooter/pyinstaller_test/hello_test.py

运行文件目录：/home/rooter/pyinstaller_test/dist/hello_test

```python
./hello_test
```

#### 打包Python模块

```python
# 示例二：example_module.py

def do_something():
    print("Doing something...")

if __name__ == '__main__':
    do_something()

```

pyinstaller --onefile example_module.py

PyInstaller将会生成一个独立的、可执行的二进制文件

```
|--example_module.py
|--build
|------example_module/
|--dist
|------hello_test
|----------hello_test
|--example_module.spec


```

#### 打包带有依赖库的Python脚本

```python
# 示例三：example_with_dependency.py

import numpy as np

def calculate_mean(numbers):
    return np.mean(numbers)

if __name__ == '__main__':
    data = [1, 2, 3, 4, 5]
    print("Mean:", calculate_mean(data))

```

在命令行中加入 `--hidden-import`参数来告诉PyInstaller加载这些库

```bash
pyinstaller --hidden-import numpy example_with_dependency.py
```

PyInstaller将会将依赖库一同打包进可执行文件

```
|--example_with_dependency.py
|--build
|------example_with_dependency/
|--dist
|------example_with_dependency
|----------example_with_dependency
|----------_internal/
|--example_with_dependency.spec
```

### Reference：

[Python打包Linux完全攻略](https://geek-docs.com/python/python-ask-answer/247_hk_1707403839.html)

[官方用法](https://pyinstaller.org/en/stable/requirements.html#)

[官网](https://pypi.org/project/pyinstaller/)

## 在jeston （在 ubuntu系统）将python项目编译成可执行文件

相关资源：

[Python转Linux可执行程序(.py文件编译成Linux可执行程序)教学](https://www.bilibili.com/video/BV1hpHZefExs/?spm_id_from=333.337.search-card.all.click&vd_source=178bce3b288ca6048f07c56b908bc559)

遇到的问题:

1、直接yum安装python是3.6。8版本，与 pyinstaller-6.10.8版本不匹配

2、用源码安装python又比较困难;

3、去官网下载源码包，官网异常难打开，特别慢;

4、去第三方下载又怕不安全;
5、好不容易安装源码包又出现:Python3 ss1模块不可用的问题

安装python3

1)安装依赖项;
2)编译:./configure --enable-optimizations --prefix=/opt/python3 --enable-shared --with-ssl
3)编译并安装:make && make install
4)添加软链接:In-s /opt/python3/bin/python3 /opt/python3/5)输入python3 .。。没反应。。。。

## SDK

[GIT](https://github.com/galaxy-vagrant/Storage-Box/blob/main/SDK%E4%BA%86%E8%A7%A3.md)

什么是 SDK？

 **SDK** （Software Development Kit，软件开发工具包）是一组用于开发特定应用或功能的软件工具和资源的集合。

### API 的区别

* **SDK** ：包含了开发特定功能的完整工具包（不仅限于接口），可能包括库、工具和文档。
* **API** ：仅指开发者与服务或功能交互的接口，是 SDK 的一部分。

 **比喻** ：

* **SDK** ：是一整套工具箱，帮你完成一个完整的项目。
* **API** ：是工具箱里的一个工具，用于特定的任务。

### 环境搭建工具

SDK 可以被视为一种  **环境搭建工具** ，它为开发者提供了一整套开发、测试和部署应用所需的工具和资源。通过 SDK，开发者无需从零开始构建环境，而是可以直接利用已经封装好的库、API、工具和文档来加速开发过程。

可以将 SDK 看作是一个  **预设环境** ，它包括了所有必需的组件，帮助开发者快速集成特定平台、技术或服务。根据不同的 SDK 类型，它提供的“环境”也有所不同。

例子：

假设你要开发一个地图导航的应用：

* **API** ：Google Maps API 提供了访问地图数据的接口。
* **SDK** ：Google Maps SDK 不仅包含 API，还包含了一些工具、示例代码，以及集成指南，帮助你快速开发和调试。

### 私密性

**公开源代码 vs 闭源 SDK**

* **公开源代码 SDK** ：这种 SDK 允许开发者访问、修改和分发源代码，通常采用开放源代码许可证（如 MIT、GPL）。公开源代码的 SDK 有助于开源社区的创新，但它也可能带来一些私密性风险，特别是在代码中暴露了不应该公开的接口或数据。
* **闭源 SDK** ：闭源的 SDK 只有发布者拥有源代码，开发者只能使用已经编译好的库或工具。闭源 SDK 可以防止代码泄露，保护开发者的商业机密，但可能限制了开发者的自由度和灵活性。

#### **闭源 SDK** （Closed-source SDK）

 **闭源 SDK** （Closed-source SDK）是指那些源代码不对外公开，开发者只能使用**已经编译和打包好的二进制文件（如 `.dll`、`.so`、`.dylib` 或 `.exe`）的 SDK**。其存在形式主要是通过**二进制文件**和**库**的方式分发。这种 SDK 由提供方控制其源代码，并且只提供已经封装好的功能，开发者只能调用这些功能，无法访问、修改或查看 SDK 的内部实现。其他分发形式主要包括API 库、工具脚本、容器镜像、插件、硬件相关 SDK 和集成包等形式。

库文件是闭源的，开发者只能通过库的接口调用相应的功能，而无法查看或修改库的实现。

可执行文件（Executables）：开发者通过调用这些程序或通过命令行接口与其交互。
