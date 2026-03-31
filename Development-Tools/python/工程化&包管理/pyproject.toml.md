pyproject.toml = Python项目的“统一构建配置文件”

用来告诉工具（pip）：这个项目叫什么、怎么安装、依赖是什么、用什么方式构建。在它出现之前（老时代）setup.py（执行Python代码）、requirements.txt（依赖）、setup.cfg（配置）非常混乱.pyproject.toml 的目标统一入口（一个文件搞定）标准来源：PEP 517 / PEP 518 / PEP 621

```TOML
[build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"

[project]
name = "my_robot"
version = "0.1.0"
```

### `[build-system]`（必须）

```
[build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"
```

意思是用 setuptools 来构建这个包;pip 会安装 setuptools\用它来“打包你的项目”

### `[project]`（描述信息）

```
[project]
name = "my_robot"
version = "0.1.0"
```

作用定义这个包的“身份”,pip install 后`import my_robot`：

类比:`pyproject.toml = CMakeLists.txt（Python版）`;或者 `= package.json（Node.js）`,或者= 工程的“说明书 + 构建脚本”.

它和 setup.py 的关系:老方式 `setup(...)`是“代码驱动配置”;新方式（pyproject.toml）是“声明式配置”;

| 对比     | setup.py   | pyproject.toml |
| -------- | ---------- | -------------- |
| 可读性   | ❌         | ✅             |
| 标准化   | ❌         | ✅             |
| 工具支持 | 一般       | 很强           |
| 安全性   | 可执行代码 | 纯配置         |

```
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my_robot"
version = "0.1.0"
dependencies = [
    "numpy",
    "opencv-python"
]
```

构建这个项目时，需要先安装 `setuptools 和 wheel`，然后 `pip install -e .`，pip 的真实流程：1️⃣ 创建一个“临时构建环境”（隔离环境），2️⃣ 安装 requires 里写的工具，3️⃣ 用这些工具来构建你的包；告诉 pip用哪些工具来“打包我”.

setuptools（核心）是 Python 最基础的打包工具

```
负责：
✔ 找到你的代码（packages）
✔ 生成包信息（metadata）
✔ 处理依赖
✔ 支持 editable 模式
```

wheel（构建格式）是“打包后的格式工具”，.whl = wheel 文件（Python二进制包），作用：

```
✔ 加速安装（不用重新编译）
✔ 标准分发格式
✔ pip默认优先用wheel
```

类比：setuptools = 编译器，wheel      = 生成的安装包格式；

| 类型         | 用途     | 什么时候用     |
| ------------ | -------- | -------------- |
| requires     | 构建工具 | pip install 时 |
| dependencies | 运行依赖 | import 时      |

#### dependencies = [  "numpy",   "opencv-python"]

dependencies = 告诉 pip：“安装这个包时，把这些库也一起装上”，它们是运行你的包所需要的依赖（runtime dependencies）。

执行 `pip install -e .`pip内部干了（1） 读取 pyproject.toml，（2） 发现 dependencies，（3） 去“包仓库”查找这些依赖，（4） 下载并安装，（5） 再安装你的包；依赖默认来源是PyPI（Python官方包仓库（类似 npm registry / apt仓库，比如numpy → 从 PyPI 下载，opencv-python → 从 PyPI 下载，torch → 从 PyPI 下载（或镜像）），pip做的事情（1） 解析依赖名（例如 numpy），（2） 查询 PyPI 上的版本，（3） 选择兼容版本，（4） 下载 wheel 或源码，（5） 安装，优先顺序：（1） wheel（.whl，预编译） 快，（2） 源码（.tar.gz） 需要编译；安装完后被安装到 `site-packages/`（例如：`/usr/lib/python3.x/site-packages/`），然后就可以 `import numpy`，`import cv2`；这些依赖不是运行时动态下载，而是 install 时一次性安装，流程：pip install → 安装依赖 → 之后 import 直接用。

##### 版本控制

```
dependencies = [
    "numpy>=1.21",
    "opencv-python==4.8.0"
]
```

pip 会选一个满足条件的版本；

##### 依赖树（递归）

```
你依赖 torch
torch 又依赖 numpy
```

pip 会自动装torch + numpy + 所有子依赖；如果已经安装过 numpypip 会✔ 检查版本；✔ 已满足 → 不重新安装；✔ 不满足 → 升级/降级。dependencies = “安装我之前，请先把这些库准备好”。

只写“你直接使用的依赖”，不要写“传递依赖（别人依赖的依赖）”，比如安装 torch→ torch 依赖 numpy→ 自动安装 numpy→ numpy 依赖其他库→ 继续递归安装。依赖树（dependency tree）。还要不要写 numpy？情况1：你代码**直接用到了 numpy，必须写，情况2：你**没直接用 numpy只是 torch 用了，不要写 numpy；不能乱写“传递依赖”，原因1：版本冲突风险（非常真实），原因2：增加维护成本（你要跟踪：torch依赖的numpy版本变化，opencv依赖的numpy版本变化），原因3：破坏依赖解耦（你不应该关心：torch内部用啥版本numpy那是 torch 的责任）；

**原则（非常重要）只声明“你import过的库”**；

什么时候“可以”写传递依赖？（少数情况）：情况1：你“间接使用”但强依赖`torch.from_numpy(...)`实际你在依赖 numpy；情况2：你需要“锁版本”（工程部署），比如 Jetson：`dependencies = [    "numpy==1.23.5"]`，为了环境一致 / 避免崩溃；

#### [project.optional-dependencies]  dev = ["pytest", "black"]

[pip install -e .解释](https://chatgpt.com/c/69ca489e-6fe0-83a2-bac1-58aeec024750)；

### 进阶

🔹1. 管依赖

```
dependencies = [
    "torch",
    "numpy",
]
```

🔹2. 命令行工具

```
[project.scripts]
my_robot = "my_robot.main:run"
```

之后`my_robot`：

🔹3. 多构建工具

```
build-backend = "poetry.core.masonry.api"
```

支持：setuptools、poetry、hatch


### 系统兼容

✔ Windows 会自动选兼容版本
✔ 依据：Python版本 + 操作系统 + 架构 + 依赖约束
❗但不是100%不会出错（有边界条件）

当执行pip install numpy，pip 实际在做

```
1️⃣ 获取当前环境信息
   - Python版本（3.8 / 3.10 / 3.12）
   - 操作系统（Windows / Linux）
   - 架构（x86 / x64 / ARM）

2️⃣ 去 PyPI 查找所有可用版本

3️⃣ 过滤不兼容的版本

4️⃣ 选择“最合适”的版本（通常最新）
```

pip 在 Windows 会自动选“兼容版本”，但它只是“规则匹配”，不是“智能保证”

### 开发与部署

#### pyproject.toml（开发）

描述：我希望依赖是什么，pyproject 只锁“直接依赖”`dependencies = ["torch==2.0"]`，pip 实际会装：

```
torch==2.0
+ numpy（某个版本）
+ typing-extensions（某个版本）
+ protobuf（某个版本）
```

这些不会被锁死，情况：只用 pyproject 锁 `dependencies = ["torch==2.0"]`，第一次安装：`numpy==1.23`；第二次安装（未来）：`numpy==1.26`；结果：行为变化、数值变化、甚至崩溃。

pyproject.toml（开发）

```
✔ 描述依赖
✔ 控制范围（>=, <）
✔ 保持灵活
```

pyproject.toml 可以锁版本（技术上没问题），但它的职责是“声明依赖规则”，不是“冻结环境”； requirements.txt 才是“环境快照”；

#### requirements.txt（部署）

描述：我当前环境实际是什么，`requirements.txt `会锁“整个依赖树”

```
torch==2.0.0
numpy==1.23.5
typing-extensions==4.5.0
protobuf==3.20.3
```

这才是真正的“完全锁死”，作用 锁死环境、 Jetson稳定、 可复现，本质把当前环境“拍照”；`requirements.txt `的真正作用（核心）锁的是“整个环境”，而不是“你的声明”；`pip freeze > requirements.txt`。它记录的是✔ 所有依赖（包括递归）✔ 精确版本✔ 当前环境状态。

```
✔ 锁死所有版本
✔ 保证一致性
✔ 用于复现环境
```

推荐组合：`pyproject.toml`（宽松）+`requirements.txt`（锁死）；

`pip install -r requirements.txt`pip 变成“执行清单模式”：不是：帮你选版本，而是：按你写的版本逐条安装，本质变化：

```
dependencies（pyproject）→ 描述需求（宽松）“我需要什么”，菜谱（我要做什么菜）；放盐适量；控制依赖范围
requirements.txt→ 描述结果（确定）“我实际用了什么版本”，成品（这道菜已经做好了）；盐 3g，油 10ml；固定依赖结果
```

| 机制    | pyproject.toml | requirements.txt |
| ------- | -------------- | ---------------- |
| 作用    | 描述依赖       | 固定版本         |
| pip行为 | 解析（选版本） | 执行（不选）     |
| 稳定性  | 不稳定         | 稳定             |
| 适合    | 开发           | 部署             |

不要这样做（不推荐）

```
dependencies = [
    "numpy==1.23.5",
    "opencv-python==4.5.5"
]
```

问题：不灵活、 影响开发、 仍然锁不住递归依赖
