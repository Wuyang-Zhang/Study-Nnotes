- [Windows Subsystem for Linux 文档 | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/wsl/)；
- [在 WSL 2 上设置 Node.js | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/dev-environment/javascript/nodejs-on-wsl)；

# 安装以及工具配置

------

## Win11 安装 WSL2（推荐方案）

>  Win11 **默认支持 WSL2**，**不需要手动装内核、不需要复杂配置**。

1️⃣ 确认 Windows 版本

- **Windows 11（任何版本）✅**
- 家庭版 / 专业版都行

2️⃣ BIOS 要求

- CPU 支持虚拟化（Intel VT-x / AMD-V）
- BIOS 里 **Virtualization = Enabled**

> ⚠️ 这一步通常已经开了，不放心再查一次

------

## 【最推荐】一条命令安装（官方方式）

🟢 用 **管理员权限** 打开 PowerShell

右键开始菜单 → **Windows Terminal（管理员）**

🟢 执行这一条命令

```powershell
wsl --install
wsl --install -d Ubuntu-22.04  # install
wsl --set-version Ubuntu-22.04 2 # 选择默认的 WSL 版本 将 Ubuntu 设置为 WSL 2：
wsl
```

系统会自动做这些事：

- ✔️ 启用 WSL
- ✔️ 启用 Virtual Machine Platform
- ✔️ 安装 WSL2 内核
- ✔️ 默认安装 **Ubuntu**
- ✔️ 设置 WSL2 为默认版本

👉 **执行完会提示你重启**

------

### wsl: 检测到 localhost 代理配置，但未镜像到 WSL。NAT 模式下的 WSL 不支持 localhost 代理

when you install process , meet the error "wsl: 检测到 localhost 代理配置，但未镜像到 WSL。NAT 模式下的 WSL 不支持 localhost 代理。"

**✅ 方案一（强烈推荐）：启用 mirrored 网络模式**

这是 **Win11 新版 WSL 的最佳实践**，一句话：

> **让 WSL 和 Windows 共用网络栈**

1️⃣ 编辑配置文件（Windows 侧）

在 **Windows PowerShell（管理员）** 执行：

```
notepad $env:USERPROFILE\.wslconfig
```

填入👇

```
[wsl2]
networkingMode=mirrored
dnsTunneling=true
autoProxy=true
firewall=true
```

保存。

2️⃣ 重启 WSL

```
wsl --shutdown
wsl
```

✅ 效果

- WSL 能直接访问 `127.0.0.1:7890`
- Windows 代理 **自动同步**
- 不再出现你刚才那条提示

👉 **这是现在最干净、最稳的方案**

------

**🟡 方案二：WSL 手动走 Windows 网关（传统）**

如果你不想改网络模式，也可以这样：

1️⃣ 在 WSL 里查 Windows IP

```
ip route | grep default
```

例如：

```
default via 172.28.0.1
```

2️⃣ 设置代理（WSL 内）

```
export http_proxy=http://172.28.0.1:7890
export https_proxy=http://172.28.0.1:7890
```

⚠️ 缺点：

- IP 会变
- 重启要重设
- 很“工程师式”，但不优雅

------

**🔵 方案三：完全忽略（如果不用外网）**

如果你现在只是：

- 本地写代码
- 跑已有环境
- 不 `apt install`

👉 **可以完全不管**

这条提示不会影响系统稳定性。

***

## 重启后：初始化 Ubuntu

重启后会自动弹出 Ubuntu 终端：

```text
Installing, this may take a few minutes...
```

然后你需要：

1️⃣ 设置 **Linux 用户名**（随便取）
2️⃣ 设置 **Linux 密码**（和 Windows 无关）

⚠️ 输入密码时 **不显示字符**，这是正常的

在 **Ubuntu 登录完成后**，系统自动给你显示了这一段**标准提示**：

```
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.
```

这是 Ubuntu 的欢迎/权限提示，不是错误。

```
whoami
```

```
sudo whoam
```

i

------

## 确认用的是 WSL2

在 PowerShell 里执行：

```powershell
wsl -l -v
```

你应该看到类似：

```text
NAME      STATE   VERSION
Ubuntu    Running 2
```

如果 VERSION = 2
✅ **说明你已经是 WSL2**

------

## 常用基础命令

```powershell
exit  # 退出

wsl            # 进入 Linux
wsl --shutdown # 关闭 WSL
wsl -l -v      # 查看发行版和版本
wsl --update   # 更新 WSL 内核
```

```bash
zhangwuyang@LAPTOP-H5RK0T3B:/mnt/c/WINDOWS/system32$ wsl -l -v
Command 'wsl' not found, but can be installed with:
sudo apt install wsl  # install
```



------

## WSL2 和 Windows 文件互通（重点）

🔁 Windows → WSL

```bash
/mnt/c/Users/你的用户名/
```

例如：

```bash
cd /mnt/c/Users/Joy/Desktop
```

🔁 WSL → Windows

在 WSL 里执行：

```bash
explorer.exe .
```

👉 会直接打开 Windows 文件夹

------

## 强烈推荐的工程配置

1️⃣ 安装基础工具

```bash
sudo apt update
sudo apt install -y build-essential git curl wget
```

2️⃣ Python / Conda（可选）

如果你搞 AI / ROS / 推理：

```bash
# Miniconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

------

## WSL2 的“工程级注意事项”（很重要）

⚠️ 1. 实时 & EtherCAT

> ❌ **WSL2 不能做实时控制**

- 不能跑 RT Linux
- 不适合 EtherCAT 主站

👉 **WSL2 = 开发 / 编译 / 仿真 / 非实时测试**

------

⚠️ 2. 网络行为和 Windows 不完全一致

- localhost 通常 OK
- 原始网卡访问 ❌
- 工业网口 ❌

------

⚠️ 3. 文件系统性能建议

| 场景     | 建议             |
| -------- | ---------------- |
| 频繁 I/O | 放在 WSL 的 home |
| 代码编辑 | VS Code Remote   |
| 大模型   | WSL 内           |

------

## 强烈推荐：VS Code + WSL

安装插件

- **Remote - WSL**

然后：

```bash
code .
```

👉 VS Code 会自动连到 WSL
👉 **Linux 环境 + Windows UI**

> **WSL2 = Win11 上最舒服的 Linux 开发环境，但不是实时系统。**

------

# AI 配置

## **WSL2 + Python + CUDA + TensorRT**

**可落地、最少踩坑**的 **WSL2 + Python + CUDA + TensorRT** 配置方案（Win11 + NVIDIA 显卡场景）。

**推荐路径优先级**给你：**Docker 路线（最稳）** → **本地安装路线（可用但更容易踩坑）**。

------

**关键事实**

- **WSL2 的 GPU 加速依赖 Windows 侧显卡驱动**（不是你在 WSL 里装个驱动就行）
- **WSL2 的 CUDA 是“WSL 版 CUDA”**：你在 WSL 里看到的 `nvidia-smi` 实际是透传到 Windows 驱动
- **TensorRT 最稳的方式是用 NVIDIA 官方 Docker 容器**（少折腾、版本对齐、依赖全）

------

### 1) 前置检查

**1.1 Windows 侧：装好支持 WSL 的 NVIDIA 驱动**

- 你要装 **NVIDIA Game Ready / Studio Driver 的较新版本**（支持 WSL CUDA）
- 安装后 **重启**

**1.2 WSL2：更新 WSL 内核 & 确保是 WSL2**

在 PowerShell（管理员）：

```powershell
wsl --update
wsl --shutdown
wsl -l -v
```

确认你的 Ubuntu 是 `VERSION = 2`

**1.3 WSL 里确认能看到 GPU**

进 Ubuntu：

```bash
nvidia-smi
```

能显示显卡信息 = ✅ GPU 透传 OK
如果 `nvidia-smi` 找不到/报错：说明 Windows 驱动或 WSL GPU 组件没通（先别往下装 CUDA/TensorRT）

------

### 2) 推荐方案 A：Docker（最稳、最工程化）

> 适合：**TensorRT 推理、版本管理、复现、少踩坑**
> 我强烈建议你用这个方案。

**2.1 在 Windows 安装 Docker Desktop**

设置里启用：

- ✅ “Use WSL 2 based engine”
- ✅ 资源里给 Ubuntu 开启集成（WSL Integration）

**2.2 WSL 里安装基础工具**

```bash
sudo apt update
sudo apt install -y build-essential git curl
```

**2.3 测试 GPU 容器能跑**

在 WSL 里运行：

```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

如果容器里也能 `nvidia-smi` = ✅ Docker GPU 就绪

> 如果你这里报 `--gpus` 不认识 / 找不到 runtime：通常是 Docker Desktop 没启用 WSL2 engine 或没开启 WSL integration。

**2.4 直接用 TensorRT 官方容器（推荐）**

你可以用 NVIDIA NGC 上的 TensorRT 容器（里面 CUDA/cuDNN/TensorRT/Python 环境基本齐全）。

运行风格一般是这样：

```bash
docker run --rm -it --gpus all \
  -v $PWD:/workspace \
  -w /workspace \
  nvcr.io/nvidia/tensorrt:xx.xx-py3
```

然后在容器里：

- `python` / `pip` 可用
- `import tensorrt as trt` 应该直接成功
- `trtexec` 一般也自带（用于 benchmark 和 engine 构建）

✅ **优点**

- 版本对齐（CUDA / cuDNN / TensorRT 兼容性最好）
- 不污染你的 WSL 系统
- 项目可复现（别人拉同一镜像就能跑）

------

### 3) 方案 B：WSL 本地安装 CUDA + TensorRT（更“系统化”，但更容易坑）

> 适合：你要在 WSL 里本地编译 CUDA 程序、自己管理库依赖
> 缺点：TensorRT 的安装依赖和版本匹配更麻烦。

**3.1 安装 CUDA Toolkit（WSL 内）**

一般走 `apt` 安装 CUDA Toolkit（注意版本与你目标 TensorRT 兼容）：

```bash
sudo apt update
sudo apt install -y build-essential
```

然后按 NVIDIA 的 [Ubuntu/WSL CUDA repo](Ubuntu/WSL CUDA repo) 装 `cuda-toolkit-12-x`（这里不同版本命令会变，**版本必须匹配**，否则后面 TensorRT/驱动容易冲突）。

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-6
```

装完验证：

```
nvcc --version
```

```
nvcc: command not found
```

CUDA 12.6 已经安装成功，但没有加入 `PATH / LD_LIBRARY_PATH`，
 所以 `nvcc` 还“没被系统看见”。

在 WSL / Ubuntu 里执行：

```
ls /usr/local | grep cuda  # 确认 CUDA 12.6 的真实位置
ls /usr/local/cuda-12.6/bin/nvcc  # 再确认里面有没有 nvcc：
```

正确、标准、可维护的加载方式（推荐）

**不要手动 export 一堆散乱变量**, 我们用 **软链接 + bashrc** 的标准做法

✅ 第 1 步：创建统一软链接（非常关键）

```
sudo ln -sfn /usr/local/cuda-12.6 /usr/local/cuda
```

`/usr/local/cuda` → 永远指向你当前“主 CUDA”

以后你装 12.7 / 13.0，只要改这个链接

所有项目不用动

```bash
ls -l /usr/local/cuda   # 验证
```

✅ 第 2 步：把 CUDA 加入环境变量

编辑 `~/.bashrc`：

```bash
nano ~/.bashrc
```

在**文件最底部**加入

```bash
# >>> CUDA 12.6 >>>
export CUDA_HOME=/usr/local/cuda
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
# <<< CUDA 12.6 <<<
```

保存并退出。

✅ 第 3 步：立即生效

```
source ~/.bashrc
```

立刻验证

```bash
which nvcc  # nvcc 是否生效
# /usr/local/cuda/bin/nvcc  # 期望看到
nvcc --version
ls $CUDA_HOME/lib64 | head  # CUDA Runtime 是否可见（很重要）  如果能看到 libcudart.so 等文件，说明 runtime OK
```

CUDA Toolkit ≠ GPU 可用在 **WSL** 里你还需要确认 GPU 是通的：

```
nvidia-smi
```

如果看到显卡信息 👉**Windows 驱动 → WSL → CUDA Toolkit** 这条链是完整的

***



```bash
# sudo apt install nvidia-cuda-toolkit # 不要使用这个  ubuntu apt 仓库通常更新不及时 比较老
```

> ⚠️ 说明：WSL2 下通常**不需要**在 WSL 里装 “驱动”，只装 toolkit（编译器/头文件/库）即可。

如果错误安装了apt repo中的cuuda：纯净卸载

首先确认

```bash
which nvcc
```

得到的是：

```bash
/usr/bin/nvcc
```

这说明：当前生效的是 Ubuntu App 自带那套

 第 1 步：确认 Ubuntu App 装的是哪个包

```bash
dpkg -S /usr/bin/nvcc

# nvidia-cuda-toolkit: /usr/bin/nvcc
```

第 2 步：只卸 Ubuntu 官方仓库的 CUDA Toolkit（核心）

```bash
sudo apt-get purge -y nvidia-cuda-toolkit
```

 第 3 步：清理依赖（不影响官方 CUDA）

```bash
sudo apt-get autoremove -y
sudo apt-get autoclean
```

再看 nvcc 指向哪里

```bash
which nvcc
```

**3.2 Python 环境建议（非常重要）**

强烈建议你用 **venv** 或 **conda** 隔离：

**venv（简单稳）**

```bash
sudo apt install -y python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
```

**conda**

如果你用 conda，建议：

- 环境里装 PyTorch/ONNXRuntime 等
- CUDA Toolkit 仍然建议系统装（除非你只用轮子不编译）

**3.3 安装 TensorRT（本地）**

本地 TensorRT 有几条路径：

- A）装 NVIDIA 提供的 `.deb`/repo 包（最正统，但对版本匹配要求高）
- B）用 Python wheel（有时可行，但依赖仍可能卡）
- C）装完后用 `trtexec`、`import tensorrt` 验证

验证命令：

```bash
python -c "import tensorrt as trt; print(trt.__version__)"
trtexec --version
```

------

### **4) 版本匹配怎么选**

> **TensorRT ↔ CUDA ↔ 驱动** 必须兼容
> 最省心的方式就是：**用 TensorRT 官方容器**（它已经帮你配好一致性）。

如果你坚持本地装：

- 先确定你要的 **TensorRT 版本**
- 再反查它支持的 **CUDA 版本**
- 最后确保你的 **Windows NVIDIA 驱动**满足要求

------

### 5) “工程上最推荐”的落地组合

✅ **最佳实践（我最推荐）**

- Windows：装最新 NVIDIA 驱动 + Docker Desktop
- WSL2：只做开发/编辑/脚本
- TensorRT：**全部在 Docker 里跑**
- 代码目录：用 `-v $PWD:/workspace` 挂载

这样你：

- 不会被“库冲突 / 依赖地狱”拖死
- 一键复现
- 方便你之后迁移到服务器/CI

------

### 6) 快速排错清单

**问题 1：WSL 里 `nvidia-smi` 不存在**

- 优先检查 Windows 驱动
- `wsl --update` 后 `wsl --shutdown`
- 重启

**问题 2：Docker `--gpus all` 报错**

- Docker Desktop 没启 WSL2 engine / 没开 WSL integration
- 或 Docker 版本太旧

**问题 3：TensorRT `import tensorrt` 失败**

- 本地装经常是库依赖没对齐（所以推荐容器）

------

7) 3条info能把“版本”给钉死

```bash
nvidia-smi
uname -a
lsb_release -a
```



------

# 哪些事 **适合 WSL2**，哪些 **必须真 Linux**

1️⃣ 结论先给（最重要）

> **WSL2 = 开发 / 编译 / 推理 / 仿真 / 自动化**
> **真 Linux = 实时 / 工业通信 / 驱动 / 安全关键**

------

2️⃣ 任务级对照表（你以后就照这个判）

✅ 非常适合 WSL2 的事（放心用）

| 场景              | 说明                |
| ----------------- | ------------------- |
| Python / C++ 开发 | 和真 Linux 几乎一致 |
| AI 训练 / 推理    | CUDA 透传成熟       |
| TensorRT / ONNX   | **Docker 下极稳**   |
| ROS2 仿真         | Gazebo / RViz       |
| SLAM 算法开发     | 非实时              |
| 多 Agent / MCP    | CLI 驱动            |
| CI / 自动测试     | 很合适              |
| 文档 / 脚本       | 完美                |

👉 **你现在 80% 的工作都属于这一类**

------

⚠️ 勉强可用 / 有限制的事（要知道边界）

| 场景           | 限制          |
| -------------- | ------------- |
| ROS2 实机通信  | 延迟不可控    |
| TCP / UDP 测试 | 可以但不等价  |
| 相机 SDK       | 依赖 USB/驱动 |
| 多网卡绑定     | 不完全支持    |
| 精确时间同步   | PTP 不靠谱    |

👉 **能跑 ≠ 工程可交付**

------

❌ 必须真 Linux 的事（WSL 不要碰）

| 场景            | 原因           |
| --------------- | -------------- |
| RT Linux        | WSL 无法实时   |
| EtherCAT 主站   | 原始网卡不可控 |
| CAN / SPI / I2C | 无硬件访问     |
| 工业网口        | 驱动隔离       |
| 内核模块        | WSL 禁止       |
| 安全急停        | 不可验证       |

👉 **WSL 永远不能替代工业现场系统**

------

3️⃣ 你这个领域的“精准映射”（非常关键）

🌾 农业机器人 / 智能农机

| 模块                 | 放哪里        |
| -------------------- | ------------- |
| 苗带识别 / 视觉模型  | WSL2          |
| 推理加速（TensorRT） | WSL2 + Docker |
| 决策逻辑（非实时）   | WSL2          |
| 策略 Agent / LLM     | WSL2          |
| EtherCAT 主站        | ❌ 真 Linux    |
| 横移 / 抬升控制      | ❌ 真 Linux    |
| 安全回路             | ❌ 真 Linux    |

👉 **这是一个“天然分层架构”**

------

# Win11 + WSL2 工程开发最佳实践清单

（核心部分）

🧠 总原则

> **开发环境和部署环境解耦**
> **智能层和执行层解耦**

------

**1️⃣ 操作系统与环境**

Windows（宿主）

- ✔️ 只装：
  - NVIDIA 驱动
  - Docker Desktop
  - VS Code
- ❌ 不装：
  - CUDA Toolkit
  - TensorRT
  - 工业 SDK

WSL2（开发层）

- Ubuntu 20.04 / 22.04
- 用来：
  - 写代码
  - 跑模型
  - 跑 Agent
  - 跑仿真

------

**2️⃣ GPU / AI 最佳实践（极重要）**

⭐ 推荐组合

```text
WSL2 + Docker + NVIDIA 官方镜像
```

优点：

- 不污染系统
- 版本一致
- 可复现

**禁止**：

- 在 Windows 装 CUDA Toolkit
- 在 WSL 乱装多个 CUDA / TensorRT

------

**3️⃣ 文件系统规范（性能 + 稳定）**

✅ 强烈推荐

```bash
/home/用户名/project
```

❌ 不推荐

```bash
/mnt/c/Users/...
```

原因：

- WSL 原生 ext4 更快
- inode / 权限正常

------

**4️⃣ Python / 依赖管理**

推荐

- 每个项目一个 venv / conda
- Docker 镜像内再隔离

禁止

- 全局 pip
- 系统 Python 装 AI 包

------

**5️⃣ VS Code 开发姿势**

- 插件：
  - Remote - WSL
  - Python
  - C/C++
  - Docker
- 使用方式：

```bash
code .
```

👉 VS Code UI 在 Windows
👉 执行环境在 Linux

------

**6️⃣ CLI 设计规范（为 Agent / 自动化准备）**

**所有程序必须可 CLI 启动：**

```bash
weeding_nav \
  --camera front \
  --rows 6 \
  --mode shift_and_lift \
  --debug
```

好处：

- AI 能调
- CI 能跑
- Docker 能封

------

**7️⃣ Agent / MCP 放置原则**

| 模块          | 放哪     |
| ------------- | -------- |
| LLM Agent     | WSL2     |
| MCP Server    | WSL2     |
| 工具封装      | CLI      |
| 状态机 / 控制 | 真 Linux |

------

**8️⃣ 调试与部署分离（非常重要）**

| 阶段     | 平台     |
| -------- | -------- |
| 算法验证 | WSL2     |
| 参数调试 | WSL2     |
| 实机联调 | 真 Linux |
| 工业测试 | 真 Linux |

👉 **不要试图“一台机器全搞定”**

------

# 工程级铁律

**🔒 铁律 1**

> **WSL 不碰实时**

**🔒 铁律 2**

> **大模型不进控制闭环**

**🔒 铁律 3**

> **开发 ≠ 部署**

------

**现在的架构判断**

你现在的技术路线 **完全正确**：

- WSL2：智能层 / 决策层 / AI 层
- 真 Linux：执行层 / 控制层

👉 **这是工业界最稳妥的组合**

------

