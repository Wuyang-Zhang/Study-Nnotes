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

| 平台    | Python结构             |
| ------- | ---------------------- |
| Linux   | `/usr/lib/python3.x` |
| Windows | registry + DLL         |
| macOS   | framework              |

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


### `Python3::Python` → `target_link_libraries` → `.so` → `import`

事情本质是C++代码  --编译-->  .so动态库  --Python解释器-->  import加载

中间 CMake 做的是
find_package → 创建 target → 链接 → 生成 .so

Python3::Python  本质：一个“Imported Target”  不是库文件！不是变量！而是： CMake里的“对象”，描述如何使用 Python

```
Python3::Python = {
    include_dirs: /usr/include/python3.10
    libraries: libpython3.10.so
    compile_flags: ...
    link_flags: ...
}
```

实际可以验证：

```
get_target_property(_inc Python3::Python INTERFACE_INCLUDE_DIRECTORIES)
message(STATUS "Python include: ${_inc}")
```

target_link_libraries

当你写：

```
target_link_libraries(my_module Python3::Python)
```

CMake实际做了

① 加 include 路径

```
-I/usr/include/python3.10
```

② 加 link 库

```
-lpython3.10
```

③ 传递依赖（关键！）

如果 Python 还依赖：pthread、dl、util会自动加上

这就是现代CMake的核心：不让你手写 include/lib通过 target 自动传播

编译后会得到

```
my_module.cpython-310-x86_64-linux-gnu.so
```

用工具看一下

```
ldd my_module.so
```

```
libpython3.10.so => /usr/lib/libpython3.10.so
libc.so.6 => ...
```

说明.so 已经“绑定”了 Python runtime

.so 依赖 libpython3.10必须匹配 Python

#### Python import 到底做了什么？

当你写：

```
import my_module
```

#####  内部流程（非常关键）

① 找文件

```
sys.path → 找到 my_module.so
```

② 调用动态加载器

本质是：

```
dlopen("my_module.so")
```

③ 找入口函数

```
PyInit_my_module
```

④ 执行初始化

```
PyObject* PyInit_my_module() {
    // 注册函数/类
}
```

pybind11 在干嘛？你写：

```
PYBIND11_MODULE(my_module, m) {
    m.def("add", &add);
}
```

它会生成：

```
PyObject* PyInit_my_module() {
    // 创建module
    // 注册函数
}
```

 这就是 Python import 的入口！

#### 从 CMake 到 Python

##### 阶段1：CMake阶段（构建）

 找材料：

- Python在哪？
- 头文件在哪？
- NumPy在哪？

```
find_package(Python3)
        ↓
找到 python解释器
        ↓
用解释器获取 include/lib
        ↓
编译 C++ → 生成 .so
```

此时：**完全没有涉及 `PyInit_xxx`

##### 阶段2：编译阶段（pybind11）

```
PYBIND11_MODULE(my_module, m)
```

 展开后：

```
PyObject* PyInit_my_module()
```

 被编译进 `.so```

如果没有 `PYBIND11_MODULE``.so` 仍然能编译 但：import my_module

```
ImportError: dynamic module does not define module export function (PyInit_my_module)
```

`PYBIND11_MODULE` 的本质：

```
extern "C" PyObject* PyInit_my_module();
```

 Python import 时：

```
Python import 时：
```



##### 阶段3：运行阶段（Python import）

房子建好了（.so）开门：PyInit_my_module

```
import my_module
```

 Python 做：

```
1. 找到 my_module.so
2. dlopen()
3. 查找 PyInit_my_module
4. 调用它
```

```
find_package(Python3)
        ↓
Python3::Python（target）
        ↓
target_link_libraries
        ↓
编译 → .so
        ↓
.so 链接 libpython
        ↓
python import
        ↓
dlopen + PyInit_xxx
        ↓
模块加载完成
```

| 层级   | 谁在用 | 入口是什么         |
| ------ | ------ | ------------------ |
| 构建期 | CMake  | Python解释器       |
| 编译期 | 编译器 | C++代码            |
| 运行期 | Python | `PyInit_my_module` |

#### 小小工程案例

 实验目标

我们要实现：

```python
import test
```

然后终端输出：

```text
hello import!
```

写最小 C 代码（核心）

新建文件：

```bash
test.c
```

写入

```c
#include <Python.h>
#include <stdio.h>

// 模块初始化函数（必须这个名字！）
PyMODINIT_FUNC PyInit_test(void) {
    printf("hello import!\n");

    // 创建一个最简单的模块对象
    static struct PyModuleDef moduledef = {
        PyModuleDef_HEAD_INIT,
        "test",   // 模块名（必须和文件名一致）
        NULL,
        -1,
        NULL
    };

    return PyModule_Create(&moduledef);
}
```

编译成 .so（关键步骤）

在终端执行

```bash
gcc -shared -fPIC test.c -o test.so \
    $(python3-config --includes) \
    $(python3-config --ldflags)
```



| 参数                        | 含义             |
| --------------------------- | ---------------- |
| `-shared`                   | 生成动态库       |
| `-fPIC`                     | 位置无关代码     |
| `python3-config --includes` | Python头文件路径 |
| `python3-config --ldflags`  | 链接Python库     |

运行测试

在当前目录执行：

```bash
python3
```

然后：

```python
import test
```

会看到：

```text
hello import!
```

这一步发生了什么？（重点！！！）

当你写：

```python
import test
```

Python内部做了

① 找文件

```text
test.so
```

② 加载动态库

```c
dlopen("test.so")
```

③ 找函数

```c
dlsym("PyInit_test")
```



④ 调用函数

```c
PyInit_test()
```

 所以：

```text
printf("hello import!\n");
```

被执行了！

这就是 import 的本质！

 Python import C扩展 ≠ 解释代码
Python import C扩展 = 调用一个 C 函数

❗1️⃣ 函数名必须严格匹配

```c
PyInit_test
```

必须对应：

```python
import test
```

❗2️⃣ 文件名必须一致

```bash
test.so
```

❗3️⃣ 必须返回模块对象

```c
return PyModule_Create(...)
```

否则：

```text
ImportError
```

再升级一点（加一个函数）

修改代码

```c
#include <Python.h>
#include <stdio.h>

// 一个简单函数
static PyObject* add(PyObject* self, PyObject* args) {
    int a, b;
    PyArg_ParseTuple(args, "ii", &a, &b);
    return PyLong_FromLong(a + b);
}

// 方法表
static PyMethodDef methods[] = {
    {"add", add, METH_VARARGS, "add two numbers"},
    {NULL, NULL, 0, NULL}
};

// 模块定义
static struct PyModuleDef moduledef = {
    PyModuleDef_HEAD_INIT,
    "test",
    NULL,
    -1,
    methods
};

// 初始化函数
PyMODINIT_FUNC PyInit_test(void) {
    return PyModule_Create(&moduledef);
}
```

再编译：

```bash
gcc -shared -fPIC test.c -o test.so \
    $(python3-config --includes) \
    $(python3-config --ldflags)
```

测试：

```python
import test
print(test.add(3, 5))
```

 输出：8

之前写的：

```cpp
PYBIND11_MODULE(my_module, m) {
    m.def("add", &add);
}
```

本质就是生成：

```c
PyObject* PyInit_my_module()
```

- 方法注册表

 所以： pybind11 = 帮你自动写这些 C API 代码



 import 的本质

```text
import = dlopen + dlsym + 调用函数
```

Python C扩展结构

- PyInit_xxx
- PyModuleDef
- PyMethodDef

CMake / pybind11 背后的原理

### dlsym

动态链接器（dynamic loader）层面，`.so` + `import` 的核心机制

`dlsym` 是一个用来“在已加载的动态库中查找函数地址”的函数

它属于哪个体系？ 来自：

- 标准：POSIX
- 头文件：

```c
#include <dlfcn.h>
```

函数原型

```c
void* dlsym(void* handle, const char* symbol);
```

参数解释：

| 参数     | 含义                           |
| -------- | ------------------------------ |
| `handle` | 动态库句柄（由 `dlopen` 返回） |
| `symbol` | 符号名（函数名 / 变量名）      |

返回值：

```text
函数地址（void*）
```

 需要你手动转成函数指针！

最小示例

1️⃣ 先有一个动态库

```c
// libtest.c
#include <stdio.h>

void hello() {
    printf("hello from so\n");
}
```

编译：

```bash
gcc -shared -fPIC libtest.c -o libtest.so
```

2️⃣ 主程序调用它

```c
#include <stdio.h>
#include <dlfcn.h>

int main() {
    // ① 加载动态库
    void* handle = dlopen("./libtest.so", RTLD_LAZY);

    // ② 找函数
    void (*hello_func)() = dlsym(handle, "hello");

    // ③ 调用函数
    hello_func();

    return 0;
}
```

编译：

```bash
gcc main.c -ldl -o main
```

运行：

```bash
./main
```

输出：

```text
hello from so
```

和 Python import 的关系（重点！！！）

当你写：

```python
import test
```

------

Python内部做的事情：

① 加载 `.so`

```c
dlopen("test.so")
```

------

② 找入口函数

```c
dlsym(handle, "PyInit_test")
```

------

③ 调用

```c
PyInit_test()
```

 所以： `dlsym` = Python 找模块入口的关键函数

什么是“symbol”（符号）？

你传给 `dlsym` 的 `"hello"` 或 `"PyInit_test"`： 叫做： **符号（symbol）**

可以用这个命令查看：

```bash
nm -D test.so
```

你会看到：

```text
0000000000001130 T PyInit_test
```

 说明：

- `PyInit_test` 是导出的函数
- `dlsym` 就是从这里找它

常见错误

 错误1：符号找不到

```c
dlsym(handle, "hello_wrong");
```

返回：

```text
NULL
```

错误2：忘记 extern "C"（C++）

```cpp
void hello() {}
```

编译后变成：

```text
_Z5hellov
```

 `dlsym("hello")` 找不到！

正确写法：

```cpp
extern "C" void hello() {}
```

错误3：函数签名不匹配

```c
void (*func)() = dlsym(...)
```

 如果类型不对： segmentation fault

dlopen / dlsym / dlclose 三件套

🔹 1️⃣ dlopen

```c
void* handle = dlopen("xxx.so", RTLD_LAZY);
```

 加载动态库

🔹 2️⃣ dlsym

```c
func = dlsym(handle, "func_name");
```

 找函数地址

🔹 3️⃣ dlclose

```c
dlclose(handle);
```

 卸载库

 `.so` 本质：一个函数表（symbol table）

 `dlsym` 本质：根据名字 → 查表 → 拿到函数地址

dlsym` 就是： **在动态库中，根据函数名找到函数地址的机制** Python import C扩展就是靠它找到 `PyInit_xxx`

### 我的理解

1️⃣ **构建阶段（CMake）**：找“信息”（头文件在哪、库在哪）
 2️⃣ **编译/链接阶段（gcc/clang）**：生成 `.so`（里面包含函数实现 + 依赖）
 3️⃣ **运行阶段（Python import）**：加载 `.so` 并调用 `PyInit_xxx`

####  阶段1：CMake（找信息，不生成代码）

```
find_package(Python3)
```

得到：

```
include 路径
libpython.so 路径
numpy 路径
```

 本质：❗只是“收集编译参数”

####  阶段2：编译 + 链接（生成 .so）

🔹 2.1 编译（compile）

```
.cpp → .o
```

用到：

- 头文件（#include）

 不涉及 `.so`

🔹 2.2 链接（link）

```
.o → my_module.so
```

链接时发生什么？你代码里有：

```
PyObject* ...
```

 编译器不知道在哪实现，链接器去：

```
libpython3.10.so
```

 找这些函数，注意：链接器做的是：✔ 检查符号是否存在✔ 记录依赖关系，不会执行 `.so`**、 **不会调用 `.so`， 最终生成的 `.so` 包含：

```
你的函数（PyInit_xxx）
+ 对 libpython 的依赖记录
```

`.so` 文件中必须有一个函数：PyInit_<模块名> ，Python 通过这个函数来“识别并初始化模块”；PyInit_xxx  是 **Python 强制规定的初始化函数（ABI协议）**；`PyInit_xxx` 是 Python import 时**必须存在的入口函数**；入口必须符合 Python ABI”

Python import C扩展 =`dlopen` + `dlsym("PyInit_xxx")` + 调用函数

为什么必须叫 `PyInit_xxx`？这是 Python 的**硬编码规则（ABI约定）**

Python源码里就是这么写的（逻辑）类似：

```
func = dlsym(handle, "PyInit_" + module_name);
```

| 模块名    | 必须函数名       |
| --------- | ---------------- |
| test      | PyInit_test      |
| my_module | PyInit_my_module |

如果你不用这个名字？

```
PyObject* Init_test() { ... }
```

Python import：

```
import test
```

结果：

```
ImportError: dynamic module does not define module export function (PyInit_test)
```

Python只认这个名字，不是“标记”，而是“唯一入口”，因为 Python 需要一个统一接口：Python 不知道：你写了哪些函数，你有哪些变量，所以规定： “你必须给我一个入口函数，我从这里初始化模块”；

可以这样理解，`.so` 是一个黑盒，Python 看不到里面结构，`PyInit_xxx` 是：这个黑盒的“启动函数”，Python 做的事情：打开盒子（dlopen），找开关（PyInit_xxx），按下去（调用函数）；

pybind11 在干嘛，PYBIND11_MODULE(my_module, m)；它帮你生成：PyObject* PyInit_my_module()；并自动：创建模块、注册函数、绑定类型，pybind11 = 自动帮你实现 Python ABI

`.so` 本质就是普通 C/C++ 动态库，里面的函数和普通 C 没区别， 唯一特殊点是：必须提供一个 `PyInit_xxx` 函数，作为 Python import 的入口（ABI约定）

##### 如果不使用pybind11，自己写会怎么样？

**可以完全不用 pybind11，自己写 C API 没问题**但：**开发成本会显著增加（尤其是复杂场景）**

 你自己写（Python C API）

你要手写：

```c
PyObject* add(PyObject* self, PyObject* args) {
    int a, b;
    PyArg_ParseTuple(args, "ii", &a, &b);
    return PyLong_FromLong(a + b);
}
```

还要写：

```c
static PyMethodDef methods[] = {
    {"add", add, METH_VARARGS, "add two numbers"},
    {NULL, NULL, 0, NULL}
};
```

再写：

```c
static struct PyModuleDef moduledef = {
    PyModuleDef_HEAD_INIT,
    "test",
    NULL,
    -1,
    methods
};
```

最后：

```c
PyMODINIT_FUNC PyInit_test(void) {
    return PyModule_Create(&moduledef);
}
```

 pybind11 写法

```cpp
PYBIND11_MODULE(my_module, m) {
    m.def("add", &add);
}
```

差距： pybind11 = 帮你生成一整套 C API 模板代码

工作量对比（真实工程视角）

| 功能            | 手写 C API | pybind11   |
| --------------- | ---------- | ---------- |
| 简单函数        | 😐 还能接受 | 😄 很轻松   |
| 多参数/类型转换 | 😫 很麻烦   | 😄 自动     |
| 类绑定          | 💀 非常痛苦 | 😄 很简单   |
| STL容器         | 💀💀         | 😄 自动     |
| NumPy           | 😫          | 😄 原生支持 |
| 异常处理        | 😫          | 😄 自动     |
| 生命周期管理    | 💀          | 😄 RAII     |

为什么“自己写会很痛苦”？（核心原因）

1️⃣ 类型转换（最恶心的点）

Python → C++

你要手写：

```c
PyArg_ParseTuple(args, "ii", &a, &b);
```

返回值：

```c
PyLong_FromLong(result);
```

如果是：

- vector
- string
- numpy array

 复杂度爆炸

❗2️⃣ 引用计数（超级坑）

Python对象有：

```text
refcount
```

你必须：

```c
Py_INCREF(obj);
Py_DECREF(obj);
```

少写一个： 内存泄漏、 崩溃

 pybind11： 自动管理（RAII）

❗3️⃣ 类绑定（最致命）

如果你有：

```cpp
class Engine {
public:
    int infer();
};
```

 C API写法：

- 手写 struct

- 手写方法表

- 手写 getter/setter

- 手写对象生命周期

   几百行起步

 pybind11：

```cpp
py::class_<Engine>(m, "Engine")
    .def(py::init<>())
    .def("infer", &Engine::infer);
```

 结束

为什么 pybind11 会出现？（设计动机）

 **核心原因：Python C API 太底层 + 太容易出错**

 pybind11 做了三件事：

1️⃣ 把 Python C API “C++封装化”

```cpp
m.def("add", &add);
```

替代：

```c
PyMethodDef
```

2️⃣ 自动类型转换

```cpp
int add(int a, int b)
```

 自动：

- Python int → C++ int
- C++ int → Python int

3️⃣ 生命周期管理（最重要）

利用：

```cpp
RAII（C++特性）
```

 自动处理：

- refcount
- 内存释放

你可以不用 pybind11 的场景

 适合手写 C API

- 超简单函数（1~2个）
- 极致性能优化（避免额外抽象）
- 嵌入式极限环境

不建议手写

- 复杂类
- NumPy交互
- TensorRT / 深度学习
- 大项目

现在做的是： Jetson + TensorRT + Python binding

 典型需求：

- tensor ↔ numpy
- 类封装（Engine）
- 推理接口

 结论： **必须用 pybind11 或类似工具**

更高一层理解（你现在可以理解了）

Python C API 是：

```text
汇编级接口（非常底层）
```

 pybind11 是：

```text
高级语言封装（安全 + 易用）
```

✔ 不用 pybind11 完全可以，但你需要：手写 Python C API、手动处理类型转换、手动管理内存、手动处理异常

 pybind11 的本质：**用 C++ 把 Python ABI 封装成“人类可用的接口”**

#### 阶段3：Python import（运行阶段）

```
import my_module
```

编译/链接阶段只是“造一个模块”，Python import 才是“真正运行这个模块”

---

Python做的事情：

① 找文件

```
my_module.so
```

② 加载

```
dlopen("my_module.so")
```

③ 找入口

```
dlsym("PyInit_my_module")
```

④ 调用

```
PyInit_my_module()
```

 这一步才是： **真正执行 `.so`**