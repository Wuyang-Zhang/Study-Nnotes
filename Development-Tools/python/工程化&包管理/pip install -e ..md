## `pip install -e .`

这条命令拆开看是什么意思

```bash
pip install -e .
```

可以拆成三部分：

- `pip`
  - Python 的包管理工具,就是把一个Python包安装到当前环境（venv / conda / 系统）
- `install`
  - 安装一个包
- `-e .`
  - 以可编辑模式安装当前目录这个项目

这里：

- `-e` 是 `editable（可编辑模式）,核心行为：不是复制代码，而是“软链接”到你的源码目录`
- `.` 表示“当前目录”

因为你是在仓库根目录执行，所以这个命令的完整含义就是：把当前这个仓库，以可编辑模式安装到当前 Python 环境(以“可编辑模式（editable mode）”安装当前目录这个Python包)把“当前这个项目”当作Python包安装

**什么叫“可编辑模式”**

可编辑模式的核心意思是：

- 不是把代码复制一份到环境里再用
- 而是让环境直接指向你当前这份源码目录

所以你修改仓库里的源码后，通常：

- 不需要重新安装
- 再运行脚本时就会直接使用你改过的版本

这就是为什么它特别适合：

- 正在开发的项目
- 研究代码
- 需要频繁改源码和 YAML 的仓库

**为什么这个项目建议用它**

这个仓库不是单纯拿来调用的第三方库，而是你要本地修改、调试、训练的项目。

你现在已经在动这些内容：

- `predict.py`
- `model/*.yaml`
- `ultralytics/*`

如果不用 `pip install -e .`，那很容易出现：

- 你改了源码
- 但 Python 运行时没有使用你当前改的这份代码

所以这里推荐它的根本原因是：

- 让当前环境始终使用你工作区里的这份源码

它和 `pip install .` 的区别

`pip install .`

- 普通安装
- 更像把当前项目“打包后装进去”,把代码 **复制一份** 到 site-packages
- 改完源码后，不一定立即反映到环境里
- 必须重新 install

`pip install -e .`

- 开发模式安装
- 更像给环境和当前源码目录建立连接,在 site-packages 里放一个 `.egg-link,指向你的源码目录`
- 你改源码后，通常立即生效,代码直接引用你当前文件

所以对当前仓库：

- 开发、调试、训练阶段用 `pip install -e .`
- 只有在你做正式打包发布时，才更可能考虑 `pip install .`

| 操作     | 是否生效 |
| -------- | -------- |
| 改源码   | 立即生效 |
| 重新安装 | 不需要   |

它会读取当前仓库里的：[pyproject.toml](/g:/Code_Repository/YOLOv8_dual_Stream/pyproject.toml)

然后根据其中定义：

- 安装当前项目
- 安装声明过的依赖
- 注册命令入口，比如 `yolo`

所以它不是只做一件事，而是同时完成：

- 项目注册
- 依赖安装
- 环境关联

这个仓库最关键的一点是：

- 你本地可能已经装过官方 `ultralytics`
- 但这个仓库里的 `ultralytics` 已经被改成双流版本了

如果不做：

```bash
pip install -e .
```

就可能出现：

- 你以为在运行当前仓库的双流代码
- 实际导入的是系统里原来装的官方单流 `ultralytics`

那最终结果就是：

- 双流链路不生效
- 你看到的行为和仓库源码对不上

所以这个命令对当前项目不是可有可无，而是非常关键。

执行完后，建议立刻跑：

```bash
python -c "import ultralytics; print(ultralytics.__file__)"
python -c "from ultralytics import YOLO; print('ultralytics ok')"
```

第一条最重要。

如果输出类似：

```text
G:\Code_Repository\YOLOv8_dual_Stream\ultralytics\__init__.py
```

才说明当前环境真正导入的是你这个仓库里的源码。

如果输出指向别的 Python 安装目录下的 `site-packages`，那说明你没有成功用上当前仓库这份代码。

一般改普通 `.py` 文件时，不需要重复执行。

但如果改了下面这些内容，建议重新跑一次：

- `pyproject.toml`
- 依赖列表
- 包结构
- 命令行入口

多模块工程

```
project/
  ├── perception/
  ├── planning/
  ├── control/
```

可以：`pip install -e perception/`;然后 anywhere：`import perception`;

深度学习项目（常见）,比如：**Detectron2\MMDetection\PyTorch** 扩展库,官方安装就是：`pip install -e `.,

底层原理：pip 做了两件事：(1)生成 `.egg-link,`<`/usr/lib/python3.x/site-packages/yourpkg.egg-link`>内容是：<`/home/you/project`>;(2)修改 `easy-install.pth`,让Python解释器：`sys.path.append("你的源码路径")`.所以本质是：把源码目录加入Python搜索路径

推荐结构：

```
my_project/
  ├── setup.py
  ├── my_pkg/
  │     ├── __init__.py
  │     ├── infer.py
  │     ├── utils.py
```

然后：`pip install -e .`,之后你就可以：`from my_pkg.infer import Engine`,

### 常见坑

#### 没有 setup.py / pyproject.toml,会报错.

`pip install -e .`本质要求当前目录必须是一个**“可构建的Python项目”**而这个“可构建”的定义标准就是：有 `setup.py`（老规范）or 有 `pyproject.toml`（新规范）:核心原因：pip 不是在“安装代码”，而是在“构建一个Python包”,pip 的实际执行流程:

当你执行 `pip install -e .`,pip会做：

```
1️⃣ 识别当前目录是不是一个 package
2️⃣ 读取构建配置（setup.py / pyproject.toml）
3️⃣ 构建 metadata（名字、版本、依赖）
4️⃣ 执行安装（editable or normal）
```

如果没有这些文件pip会直接懵：

```
❌ 这个目录到底是什么？
❌ 包名叫什么？
❌ 依赖是什么？
❌ 要安装哪些模块？
```

于是报错：`ERROR: Directory '.' is not installable`,

##### setup.py vs pyproject.toml（本质区别）

###### setup.py（传统方式）

```
from setuptools import setup, find_packages

setup(
    name="my_pkg",
    version="0.1",
    packages=find_packages(),
)
```

pip会：执行这个Python脚本,获取包信息

###### pyproject.toml（现代方式，推荐）

```Toml
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my_pkg"
version = "0.1.0"
```

pip会：按PEP 517/518标准解析,用“构建后端”生成包,pip install -e .
= 想把这个目录变成“Python模块”pip需要一份说明：可以把这两个文件理解为：setup.py / pyproject.toml = “安装说明书”

```
这个模块叫什么？
入口在哪？
依赖谁？
结构是什么？
```

有 `xxx.py` 了，还不行,因为：Python ≠ Python包,.py 文件 → 只是脚本
package → 是“可安装、可分发”的工程结构

pip关心的是：

| 信息   | 必须吗 |
| ------ | ------ |
| 包名   | ✅     |
| 版本号 | ✅     |
| 依赖   | ✅     |
| 包路径 | ✅     |

没有这些信息 → pip无法工作

editable 模式更严格

普通：

```
pip install .
```

editable：

```
pip install -e .
```

 editable 还需要：

* 构建 backend 支持
* metadata 可追踪
* 路径绑定

 所以更依赖 `setup.py / pyproject.toml`

##### 为什么要“包”化？

只要开始做“系统级开发 / 多模块协同 / 可复用 / 可部署”，就必须包化

```text
写脚本 → 不需要包
做系统 → 必须包
做产品 → 强依赖包
```

###### 解决“导入混乱问题”

 不做包时

```python
# 到处写
import sys
sys.path.append("/home/xxx/project/utils")
```

 问题：

- 路径写死
- 换机器直接崩
- Jetson / Docker 全乱

做成包

```python
from my_robot.perception import detector
```

 优点：

- 不依赖路径
- 环境一致
- 工程稳定

 本质：包 = 统一 import 规范

相对路径 import，<from ..utils import xxx> 本质依赖的是：当前文件的“运行入口位置”.入口一变，全炸:

 **情况1：直接运行 vs 模块运行**

```
python perception/test.py  vs     python -m perception.test
```

相对路径 import 可能报错：ImportError: attempted relative import with no known parent package;

**情况2：换个目录运行**

```
cd scripts/
python ../perception/test.py
```

 直接炸

 **情况3：Jetson部署 / Docker**

```
python main.py
```

 working dir 不一样 → import 崩

本质问题：相对路径 import 依赖“运行位置”，而不是“代码结构”;

为什么“包”能解决这个问题？当你：pip install -e . Python做了一件关键的事：sys.path.append("你的项目根目录"),所以你可以：from my_robot.perception import detector, 不再依赖：当前路径 \运行方式 \脚本位置 ,本质变化：相对路径 → 运行时绑定
包 import → 结构绑定

举个例子

```
project/
  ├── perception/
  ├── control/
  ├── scripts/
```

 用相对路径

```
# scripts/run.py
from ..perception.detector import Detector
```

 报错：`ImportError`

用包 `from my_robot.perception.detector import Detector`，永远稳定

为什么工业界几乎不用相对路径，可以去看：PyTorch、TensorFlow、Detectron2

 全是：`from xxx.yyy import zzz`；几乎不用：`from ..yyy import zzz`；原因一句话：相对路径不具备“工程稳定性”。
很多人卡在这里，其实是混淆了两件事： **“代码的物理路径” vs “Python如何找到它”**

包内部路径还是不能变pip install -e . 也要在根目录执行， 这些都**是事实，但不是核心问题**

核心区别在这里：

| 方式            | 依赖什么                    |
| --------------- | --------------------------- |
| 相对路径 import | 当前运行位置（cwd）         |
| 包 import       | Python 搜索路径（sys.path） |

真正的本质变化：**“路径控制权”改变了**

❌ 相对路径

```python
from ..utils import xxx
```

 依赖：

```text
当前文件在哪执行
```

控制权在：

```text
运行方式（不稳定）
```

✅ 包 import

```python
from my_robot.utils import xxx
```

 依赖：my_robot 是否在 sys.path 里

 控制权在：环境（稳定）

pip install -e . 到底干了什么（关键点）

还是在根目录安装，但它做了一个关键动作：

```python
sys.path.append("/你的项目根目录")
```

之后：import my_robot， Python 会在 sys.path 里找 my_robot，而不是看你当前在哪运行

你其实在想的是：代码位置没变 → 那为什么更稳定？ 正确理解应该是：不是路径变，是“路径解析机制变了”

❌ 相对路径版本

```text
project/
  ├── perception/
  │     └── detector.py
  ├── scripts/
        └── run.py
# run.py
from ..perception.detector import Detector
```

运行方式不同 → 结果不同

```bash
python scripts/run.py        ❌ 可能报错
python -m scripts.run        ❌ 可能报错
cd scripts && python run.py  ❌ 又变了
```

 因为：相对路径依赖“你怎么运行”

包版本

```python
from my_robot.perception.detector import Detector
```

 无论你在哪运行：

```bash
python scripts/run.py
python -m scripts.run
cd anywhere && python ...
```

都成立  因为：import 不再依赖运行位置

需要在项目根目录执行：

```bash
pip install -e .
```

 但这是：

```text
“一次性初始化环境”
```

 之后就不需要了：

你可以：

```bash
cd /anywhere
python xxx.py
```

 都能 import

 对比：

| 操作          | 相对路径 | 包 |
| ------------- | -------- | -- |
| 换目录运行    | ❌       | ✅ |
| 多入口        | ❌       | ✅ |
| Docker/Jetson | ❌       | ✅ |

 Python import 本质：`import xxx`等价于：在 sys.path 里找 xxx

`pip install -e .` 做的就是：把你的项目加入 sys.path， 所以你得到“全局可见的模块”

那路径不还是固定的吗？ 是的但关键是：你不再“关心路径”

 这就是工程化的核心：从“管理路径” → “管理模块”

```text
相对路径：你告诉Python“怎么走过去”
包 import：你告诉Python“它叫什么”
```

###### 解决“多模块协同问题”

现在系统：

```text
感知（RGB-D）
↓
决策（对行纠偏）
↓
控制（横移 + 抬升）
↓
导航（RTK / SLAM）
```

不包化

```text
perception.py
control_v2.py
new_control_final.py
control_final_v3.py  
```

 问题：

- 文件地狱
- 版本混乱
- 谁调用谁不清楚

包化结构

```text
my_robot/
  ├── perception/
  ├── planning/
  ├── control/
  ├── navigation/
```

 优点：

- 分层清晰
- 调用明确
- 可扩展

 本质：包 = 系统架构的物理表达

###### 解决“复用问题”（科研 → 工程的关键）

现在的算法：

- 苗带检测
- RGB-D 3D box
- 对行决策

不包化

 只能复制代码：copy → 改 → copy → 改

 包化

```bash
pip install -e my_perception
```

 任意项目直接用：

```python
from my_perception import row_detector
```

 本质：包 = 可复用能力

###### 解决“部署问题”（你现在Jetson/TensorRT最关键）

现在做：

- TensorRT
- Jetson
- 多模块系统

不包化

```text
scp 一堆文件
路径错一个就炸
依赖不一致就崩
```

包化pip install my_robot-0.1.whl

 直接部署：

- 一条命令搞定
- 依赖自动安装
- 版本可控

 本质：包 = 部署单位

##### Python有两种代码形态：

| 类型           | 特点   |
| -------------- | ------ |
| 脚本（script） | 临时用 |
| 包（package）  | 工程用 |

 核心区别

```text
脚本 = 给“人”看的
包   = 给“系统”用的
```

1. TensorRT模块无法复用

```python
engine = load_engine()
```

 到处复制代码

2. 多相机/多模块耦合混乱

```text
camera1.py
camera1_fix.py
camera1_final_fix.py 
```

3. 农机系统无法扩展

未来要做：

- 除草机器人
- 喷药机器人
- 多机协同

 不包化直接崩

4. 团队协作困难

```text
A：我这边能跑
B：我这边 import 都不行
```

##### 什么时候“可以不包化”？

 只有这几种情况：

```text
✔ 单文件脚本
✔ 临时实验
✔ Demo
✔ Notebook
```

现在做的是：

- 多模态感知
- 农机控制系统
- TensorRT部署
- 多模块协同

 明确结论：已经进入“系统工程阶段”

 所以：必须包化（不是选择，是阶段要求）

```text
包不是为了“好看”，而是为了：
 控制复杂性
 支撑系统
 支持部署
```

未来会走向：

```text
单机代码
→ 包
→ 多包系统
→ 服务（ROS / RPC / 云端）
```

 包是中间关键层

```text
my_robot/
  ├── perception（RGB-D + TRT）
  ├── planning（对行决策）
  ├── control（横移抬升）
  ├── navigation（RTK/SLAM）
  ├── deploy（Jetson接口）
```

 支持：

- pip install -e .
- TensorRT调用封装
- 多模块解耦

#### 改了依赖但没重新install,`install_requires=[...]`,需要重新执行：`pip install -e .`,

#### C++扩展不会自动重新编译,改了 `.cpp / .cu`：`python setup.py build_ext --inplace`,

pip install .     = 拷贝代码（发布用）
pip install -e .  = 链接代码（开发用）
