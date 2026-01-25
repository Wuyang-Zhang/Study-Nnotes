# 指令升级版本是什么？

```bash
do-release-upgrade -c
```

```bash
Checking for a new Ubuntu release
New release '22.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.
```

## 升级过程中只要记住 3 条“选项原则”

1. **第三方源被禁用 → 同意**
2. **配置文件冲突 → Keep the local version**
3. **移除过时软件包 → Yes**



# 如果升级失败了怎么办？

- Ubuntu **不能降级**
- 但你有 **Timeshift**

如果真的出问题：

1. 进得了系统 → Timeshift → Restore
2. 进不了系统 → Live USB → Timeshift → Restore

👉 **可以完整回到升级前状态**

好，这一段我给你**系统地、一步一步地“讲清楚该怎么做、什么时候做、为什么要这样做”**。
不急着让你敲命令，而是**先把路线图给你立住**。

------

# 升级到 Ubuntu 22.04 之后

## 「第三方组件」应该如何**正确重新安装**

> **20.04 的第三方软件 ≠ 22.04 可直接用的软件**
> 👉 必须“按 22.04 的规则重新来一遍”

下面我分 **ROS** 和 **CUDA / NVIDIA** 两条线给你讲。

------

## 一、整体原则（非常重要，先看）

### ❌ 升级后**不要做的事**

- ❌ 不要试图“复用 20.04 的源”
- ❌ 不要把 `focal` 强行改成 `jammy`
- ❌ 不要从旧的 `.deb` 包直接装

这些做法 **短期能装上，长期一定炸**。

------

### ✅ 升级后**正确的做法**

- 系统先稳定跑在 **纯 22.04**
- 然后：
  - ROS → 按 **22.04 官方流程**
  - CUDA / NVIDIA → 按 **22.04 对应版本**

------

## 二、ROS：20.04 → 22.04 的正确迁移方式

### 1️⃣ 你原来的状态（升级前）

- Ubuntu 20.04
- ROS 2 **Foxy**
- ROS 源是：`focal`

------

### 2️⃣ 升级到 22.04 之后会发生什么？

- ROS Foxy **不再被支持**
- 原来的 ROS 源：
  - 会被 **自动禁用**
  - 或即使存在，也**不能再用**

👉 这是**正常且正确的**

------

### 3️⃣ 22.04 上 ROS 的“正确版本”

| Ubuntu    | ROS 2             |
| --------- | ----------------- |
| 20.04     | Foxy              |
| **22.04** | **Humble（LTS）** |
| 24.04     | Jazzy             |

👉 **你现在的目标：ROS 2 Humble**

------

### 4️⃣ 正确的 ROS 迁移逻辑（不急着敲）

等你确认：

```bash
lsb_release -a
```

是 `Ubuntu 22.04 LTS`

然后才做这件事：

> **重新添加 ROS 2 Humble 的官方源**

而不是“修旧源”。

------

### 5️⃣ ROS 迁移的一句话总结

> ❌ 不是“升级 Foxy”
> ✅ 而是“在 22.04 上全新安装 Humble”

你的 ROS 工作空间（代码）可以继续用，
但 **系统级 ROS 必须重装**。

------

## 三、CUDA / NVIDIA：升级后应该怎么处理

这块我讲得稍微细一点，因为这里是**最容易翻车的地方**。

------

### 1️⃣ 升级后 NVIDIA 驱动会发生什么？

- Ubuntu 22.04 会：
  - 自动适配 **新的内核**
  - 可能切换驱动版本
- 原来 20.04 的 NVIDIA 驱动：
  - **不保证兼容**
  - CUDA 绑定关系也会变化

👉 所以你的直觉是对的：
**“CUDA 版本要重新选”**

------

### 2️⃣ 升级后 CUDA 的正确姿势

#### ❌ 错误做法

- 继续用：

  ```
  ubuntu2004
  cuda-repo-ubuntu2004
  ```

- 或者强行装旧 CUDA

#### ✅ 正确做法

- 升级完成
- 确认系统稳定
- **重新选择：**
  - CUDA 11.x / 12.x
  - 对应 **Ubuntu 22.04（jammy）**

------

### 3️⃣ NVIDIA / CUDA 的推荐顺序（记住这个）

> **驱动 → CUDA → 框架（PyTorch / TensorRT）**

永远不要反着来。

------

### 4️⃣ 一个很实用的工程建议

如果你之后要：

- Jetson / x86 双平台
- ROS + CUDA + TensorRT

👉 **强烈建议：**

- CUDA / ROS 版本 **固定**
- 用 Docker / Conda / venv 做隔离

------

```bash
(base) zhangwuyang@zhangwuyang:~$ nvcc -V
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Tue_Jun_13_19:16:58_PDT_2023
Cuda compilation tools, release 12.2, V12.2.91
Build cuda_12.2.r12.2/compiler.32965470_0
(base) zhangwuyang@zhangwuyang:~$ nvidia-smi
Sun Jan 25 19:19:21 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 570.211.01             Driver Version: 570.211.01     CUDA Version: 12.8     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 4060 ...    Off |   00000000:01:00.0  On |                  N/A |
| N/A   46C    P8              4W /   55W |     567MiB /   8188MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
                                                                                         
+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            1498      G   /usr/lib/xorg/Xorg                      272MiB |
|    0   N/A  N/A            1730      G   /usr/bin/gnome-shell                     53MiB |
|    0   N/A  N/A            3674      G   ...rack-uuid=3190708988185955192        136MiB |
|    0   N/A  N/A            9875      G   gnome-control-center                      2MiB |
|    0   N/A  N/A           10658      G   /usr/share/typora/Typora                 60MiB |
+-----------------------------------------------------------------------------------------+

```

1️⃣  CUDA 是“相对独立”的工具链，不是紧耦合 Ubuntu 版本;

- CUDA **12.2** 已经完整安装在：

  ```
  /usr/local/cuda-12.2
  ```

- `nvcc` 本身：

  - 是一个**独立的编译器**
  - 不依赖 GNOME、不依赖 systemd
  - 对 Ubuntu 版本不敏感

所以：

```
nvcc -V
```

能正常输出 → **完全合理**

2️⃣ 内核 / 驱动这一层也没炸

CUDA 真正“危险”的不是 nvcc，而是：

- **NVIDIA 驱动**
- **内核 ABI 兼容性**

你现在还能用，说明：

- Ubuntu 22.04
- 当前内核（你的是 6.8.x）
- NVIDIA 驱动

👉 **三者是匹配的**

所以 CUDA runtime 还能正常工作。

***

- 原来用的驱动版本本身就已经：
  - 很新（570 系列）
  - 能支持新内核
- Ubuntu 22.04 升级时：
  - **不会强制降级或替换一个“可用且新”的 NVIDIA 驱动**

系统升级了
 内核升级了
 但 NVIDIA 驱动保持不变

新内核 + 新驱动 + 稍旧但完全兼容的 CUDA Toolkit