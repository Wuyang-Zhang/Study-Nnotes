## 检查Ubuntu系统是否安装了英伟达（NVIDIA）驱动程序

### 方法 1: 使用 `nvidia-smi` 命令

1. 打开终端。

2. 输入命令：

   ```bash
   nvidia-smi
   ```

   如果系统已经安装了英伟达驱动，您将看到类似以下的输出，其中包含GPU的详细信息：

   ```
   +-----------------------------------------------------------------------------+
   | NVIDIA-SMI 450.66       Driver Version: 450.66       CUDA Version: 11.0     |
   |-------------------------------+----------------------+----------------------+
   | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
   | Fan  Temp  Perf  Pwr:Usage/Cap| Memory-Usage | GPU-Util  Compute M. |
   |===============================+======================+======================|
   |   0  Tesla K80           On   | 00000000:00:1E.0 Off |                    0 |
   +-----------------------------------------------------------------------------+
   ```

   如果提示找不到命令，说明系统未安装英伟达驱动。

### 方法 2: 检查系统中是否安装了 NVIDIA 驱动包

1. 打开终端。

2. 输入以下命令来查看已安装的 NVIDIA 驱动包：

   ```bash
   dpkg -l | grep nvidia
   ```

   如果返回了以 `nvidia` 开头的驱动包信息，说明系统已经安装了英伟达驱动。

....

## 安装NVIDIA 驱动



### 步骤 1: 更新软件包列表

首先，确保系统的软件包列表是最新的。打开终端并运行：

```bash
sudo apt update
```

### 步骤 2: 安装 NVIDIA 驱动程序

不确定应该安装哪个版本的驱动，可以通过以下命令查看推荐的 NVIDIA 驱动：

```bash
ubuntu-drivers devices
```

它会显示推荐的驱动版本。

```
(base) zhangwuyang@zhangwuyang:~$ ubuntu-drivers devices
== /sys/devices/pci0000:00/0000:00:01.0/0000:01:00.0 ==
modalias : pci:v000010DEd000028E0sv000017AAsd00003CF2bc03sc00i00
vendor   : NVIDIA Corporation
driver   : nvidia-driver-535 - distro non-free
driver   : nvidia-driver-570-server-open - distro non-free recommended
driver   : nvidia-driver-570-open - distro non-free
driver   : nvidia-driver-570-server - distro non-free
driver   : nvidia-driver-535-open - distro non-free
driver   : nvidia-driver-570 - distro non-free
driver   : nvidia-driver-535-server - distro non-free
driver   : nvidia-driver-535-server-open - distro non-free
driver   : xserver-xorg-video-nouveau - distro free builtin
```

`buntu-drivers devices` 的输出，系统检测到你有一块 NVIDIA 显卡，并且推荐安装以下驱动版本：

- **推荐驱动**: `nvidia-driver-570-server-open`
- 其他可选驱动：`nvidia-driver-535`, `nvidia-driver-570`, `nvidia-driver-535-server` 等。

然后你可以根据推荐的驱动版本来安装。

### 步骤 3: 安装 NVIDIA 驱动

根据你的显卡型号，选择一个合适的驱动版本进行安装。

```bash
sudo apt install nvidia-driver-570-server-open
```

### 

### 步骤 4: 重启系统

安装完成后，重启系统以确保驱动程序正确加载：

```bash
sudo reboot
```

### 步骤 5: 验证驱动是否安装成功

重启后，你可以再次运行 `nvidia-smi` 来检查驱动是否安装成功：

```bash
nvidia-smi
```

先有 NVIDIA 驱动 → 再装 CUDA（工具链）

## CUDA install

ensure

```
① 安装 NVIDIA 驱动
② 重启
③ 再安装 CUDA Toolkit

```

推荐方案（最稳）：**APT 安装 CUDA（不下.run文件）**

> 优点：
>
> - 不破坏系统
> - 不覆盖驱动
> - 和 Ubuntu / Jetson / TensorRT 生态兼容最好

### 1️⃣ 查看你现在系统适合的 CUDA 版本

先看 `nvidia-smi` 输出里一行：

```
CUDA Version: 12.x
```

👉 这个 **不是你装的 CUDA**，而是**驱动支持的最高 CUDA 版本**

一般建议：

| 驱动            | 推荐 CUDA        |
| --------------- | ---------------- |
| 535 / 550 / 570 | CUDA 12.1 / 12.2 |

------

### 2️⃣ 安装 CUDA Toolkit

```bash
sudo apt install nvidia-cuda-toolkit
```

```
(base) zhangwuyang@zhangwuyang:~$ nvcc -V
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2019 NVIDIA Corporation
Built on Sun_Jul_28_19:07:16_PDT_2019
Cuda compilation tools, release 10.1, V10.1.243
```

你现在看到的是：

```
Cuda compilation tools, release 10.1, V10.1.243
```

这说明：

✅ 事实 1：系统里「确实装过 CUDA」

但这是 **很老的 CUDA 10.1（2019 年）**

❌ 事实 2：这和你现在的驱动推荐（570）完全不在一个时代

对照一下：

| 组件          | 年代             |
| ------------- | ---------------- |
| CUDA 10.1     | 2019             |
| 驱动 570      | 2024–2025        |
| PyTorch 主流  | CUDA 11.8 / 12.x |
| TensorRT 10.x | CUDA ≥ 12        |

👉 **这是一个典型“旧 CUDA 残留环境”**

在工程里，这种状态会导致：

- ❌ PyTorch：`CUDA not available`
- ❌ TensorRT：编译能过，运行报错
- ❌ nvcc 能用，但 runtime 对不上
- ❌ 多个 `/usr/local/cuda-*` 混在一起

而且**最坑的是**：
 👉 **有时候还能跑，但结果不对 / 随机崩**

#### 干掉 CUDA 10.1 → 装 CUDA 12.x → 路径对齐

##### 1️⃣ 卸载 apt 装的旧 CUDA

```
sudo apt purge "cuda*" "nvidia-cuda-toolkit"
sudo apt autoremove
```

##### 2️⃣ 删除旧目录（如果存在）

```
sudo rm -rf /usr/local/cuda-10.1
sudo rm -rf /usr/local/cuda
```

##### 3️⃣ 再检查一次

```
ls /usr/local | grep cuda
```

👉 **理想状态：什么都没有**

#### 安装新的 CUDA（和 570 驱动配套）

```
sudo apt update
sudo apt install cuda-toolkit-12-2

```

```
(base) zhangwuyang@zhangwuyang:~$ sudo apt install cuda-toolkit-12-2
Reading package lists... Done
Building dependency tree       
Reading state information... Done
E: Unable to locate package cuda-toolkit-12-2
```

现在的 **APT 源里根本没有 NVIDIA CUDA 的官方仓库**；Ubuntu 20.04 自带仓库通常只有 `nvidia-cuda-toolkit`（对应老版本 CUDA 10.x），所以你会一直 “Unable to locate”。

------

1) 先确认系统版本与架构（避免装错源）

```bash
lsb_release -a
uname -m
```

这边大概率是 **Ubuntu 20.04 + x86_64**。下面按这个给步骤。

------

#### 添加 NVIDIA CUDA 官方 APT 源（Ubuntu 20.04）

2.1 安装 keyring（关键一步）

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
```

> 如果你机器不能访问外网，用能联网的机器把这个 `.deb` 拷过来再执行 `dpkg -i` 也行。

```
Get:4 https://developer.download.nvidia.cn/compute/cuda/repos/ubuntu2004/x86_64  InRelease
Get:6 https://developer.download.nvidia.cn/compute/cuda/repos/ubuntu2004/x86_64  Packages

```

NVIDIA CUDA 源 **生效**

```
Err: http://ppa.launchpad.net/git-core/ppa/ubuntu
```

- 这个 **git-core PPA 访问失败**
- ❌ 和 NVIDIA / CUDA / 驱动 **完全无关**
- 不影响现在做的任何事

2.2 现在再查一下 CUDA 包是否出现

```bash
apt-cache search cuda-toolkit | head
```

如果能看到 `cuda-toolkit-12-2` / `cuda-toolkit-12-1` 之类，说明源已生效。

------

```
(base) zhangwuyang@zhangwuyang:~$ apt-cache search cuda-toolkit | head
nvidia-cuda-toolkit - NVIDIA CUDA development toolkit
nvidia-cuda-toolkit-gcc - NVIDIA CUDA development toolkit (GCC compatibility)
cuda-toolkit-11-0 - CUDA Toolkit 11.0 meta-package
cuda-toolkit-11-1 - CUDA Toolkit 11.1 meta-package
cuda-toolkit-11-2 - CUDA Toolkit 11.2 meta-package
cuda-toolkit-11-3 - CUDA Toolkit 11.3 meta-package
cuda-toolkit-11-config-common - Common config package for CUDA Toolkit 11.
cuda-toolkit-config-common - Common config package for CUDA Toolkit.
cuda-toolkit-11-3-config-common - Common config package for CUDA Toolkit 11.3.
cuda-toolkit-11-4 - CUDA Toolkit 11.4 meta-package
```

**你的 NVIDIA APT 源里：只有 CUDA 11.x，没有 12.x**这是**正常现象**（Ubuntu 20.04 + 国内镜像常见）

- ❌ `cuda-toolkit-12-2 / 12-1` —— **源里没有**
- ✅ **最高可用：CUDA 11.4**
- ❌ `nvidia-cuda-toolkit` —— 这是 Ubuntu 老包（10.x 体系），**不要装**

- CUDA 11.4：
  - ✔ APT 官方包（干净）
  - ✔ 对 PyTorch / TensorRT / Jetson / x86 **兼容性最好**
  - ✔ 不需要 runfile（避免系统污染）
- CUDA 12.x：
  - 你现在这个系统 **必须走 runfile**
  - 后面会和驱动 / 库版本反复打架

👉 **工程上：11.4 > 勉强 12.x**

***

#### CUDA 12.2 install

1️⃣ **装完了，但 nvcc 还是 10.1 / 11.x**
 2️⃣ **要装 PyTorch（CUDA 12.2 对齐）**
 3️⃣ **要装 TensorRT（CUDA 12.2 版）**
 4️⃣ **想并存 11.4 + 12.2（高级玩法）**

CUDA 12.x 意味着什么？

- ✔ PyTorch 要用 **cu121 / cu122**
- ✔ TensorRT 要 ≥ **9.2 / 10.x**
- ⚠️ 一些老项目（10.x CUDA）**会直接不兼容**
   **选 12.2 是完全合理的**

***

```
① 确认：驱动已装好（570）
② 下载 CUDA 12.2 / 12.4 runfile
③ 用 runfile 安装【只选 Toolkit】
④ 手动配置环境变量
⑤ 验证 nvcc / nvidia-smi

```

推荐版本

- **CUDA 12.2（最稳，PyTorch / TensorRT 兼容最好）**
- CUDA 12.4（更新，但生态稍弱一点）

```
wget https://developer.download.nvidia.com/compute/cuda/12.2.0/local_installers/cuda_12.2.0_535.54.03_linux.run
```

> 文件名里带的 `535.54.03` **不用管**
>  我们不会装它的驱动部分

1️⃣ 给执行权限

```
chmod +x cuda_12.2.0_535.54.03_linux.run

```

2️⃣ 开始安装（**一定用 sudo**）

```
sudo ./cuda_12.2.0_535.54.03_linux.run

```

3️⃣ 安装界面这样选（非常重要）

进入交互界面后：

- ❌ **Driver** → **取消勾选**
- ✅ **CUDA Toolkit** → **勾选**
- ❌ CUDA Samples → 可不装（无所谓）

```
[ ] Driver
[X] CUDA Toolkit 12.2
[ ] CUDA Samples
```

👉 **只装 Toolkit，不碰驱动**

在这个界面里：

- **方向键 ↑ ↓**：上下移动
- **方向键 ← →**：左右切换
- **Enter（回车）**：进入 / 确认
- **Space（空格）**：✔ 勾选 / 取消勾选（最关键）
- **Tab**：在按钮之间切换

👉 **取消勾选用的是「空格键」，不是回车**

```
┌──────────────────────────────────────────────┐
│ CUDA Installer                                │
│                                              │
│ [X] Driver                                    │
│ [X] CUDA Toolkit 12.2                         │
│ [ ] CUDA Samples                              │
│                                              │
│ < Back >            < Install >               │
└──────────────────────────────────────────────┘

```

⚠️ **默认 Driver 是打勾的，这正是坑点**

***

**4 配置环境变量**

编辑：

```
nano ~/.bashrc
```

加（或改成）👇：

```
export CUDA_HOME=/usr/local/cuda-12.2
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

生效：

```
source ~/.bashrc
```

***

**5 验证**

1️⃣ nvcc

```
which nvcc
nvcc -V
```

你**必须看到**：

```
Cuda compilation tools, release 12.2
```

2️⃣ 驱动仍然正常

```
nvidia-smi
```

#### 清理旧 CUDA（强烈建议）

你现在**一定还有 10.1 / 11.x 残留**。

看一眼：

```
ls /usr/local | grep cuda
```

```
(base) zhangwuyang@zhangwuyang:~$ ls /usr/local | grep cuda
cuda
cuda-12.2
(base) zha
```

如果看到：

```
cuda-10.1
cuda-11.4
```

可以删（不影响 12.2）：

```
sudo rm -rf /usr/local/cuda-10.1
sudo rm -rf /usr/local/cuda-11.4
```

**保留：**

```
/usr/local/cuda-12.2
```

***
