用途1：WSL + Docker + Jetson仿真 + TensorRT开发环境（完整工业级方案）

包括：CUDA版本匹配、TensorRT容器、Jetson交叉编译、DeepStream容器

 **在 WSL2（Ubuntu 22.04）上安装 Docker 的完整、工程级步骤** ，保证你直接能用。

### 前置确认

先确认是 **WSL2 + Ubuntu 22.04**

```bash
wsl -l -v
```

应该看到类似：

```bash
Ubuntu-22.04    Running    2
```

如果不是 2，需要升级：

```bash
wsl --set-version Ubuntu-22.04 2
```

### Windows 侧准备

WSL 用 Docker **必须依赖 Windows Docker Desktop**

安装：

去官网：[https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

安装时注意：勾选：✔ Use WSL2 instead of Hyper-V

#### 安装后必须配置

打开 Docker Desktop：

##### 启用 WSL 集成

Settings → Resources → WSL Integration

✔ 勾选：

* Enable integration with my default WSL distro
* Ubuntu-22.04（必须打开）

### WSL 内安装 Docker CLI（推荐方式）

注意：**WSL 不需要完整 docker daemon（dockerd），** 用 Docker Desktop 提供的

#### 方式一（推荐）：只装 CLI

```bash
sudo apt update
sudo apt install -y docker.io
```

#### 方式二（官方方式）

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
"deb [arch=$(dpkg --print-architecture) \
signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

权限配置（避免 sudo）

```bash
sudo usermod -aG docker $USER
```

然后：

```bash
newgrp docker
```

### 测试 Docker

```bash
docker version
```

应该看到：

* Client ✔
* Server ✔（来自 Docker Desktop）

再测试：

```bash
docker run hello-world
```

如果输出：

```text
Hello from Docker!
```

 完全成功

问题1：Docker 拉镜像时访问 Docker Hub 失败（网络问题）

```
Get "https://registry-1.docker.io/v2/":
Client.Timeout exceeded while awaiting headers
```

解决方式：

执行：

```
curl https://registry-1.docker.io/v2/
```

返回：

```
{"errors":[{"code":"UNAUTHORIZED","message":"authentication required"}]}
```

WSL 网络是通的  **DNS 正常**  可以访问 Docker H

| 操作        | 网络路径                  |
| ----------- | ------------------------- |
| curl        | WSL 自己                  |
| docker pull | Docker Desktop（Windows） |

**Docker Desktop（Windows）访问外网失败**

docker context ls

```
(base) zhangwuyang@DESKTOP-QINAI5C:/mnt/c/WINDOWS/system32$ docker context ls
NAME            DESCRIPTION                               DOCKER ENDPOINT                             ERROR
default *       Current DOCKER_HOST based configuration   unix:///var/run/docker.sock
desktop-linux   Docker Desktop                            npipe:////./pipe/dockerDesktopLinuxEngine
```

当前使用的是：`default`（WSL 本地 docker socket）

正确应该用：`desktop-linux`（Docker Desktop）

WSL → 本地 docker.sock （没有 daemon 或网络不通）

```
docker context use desktop-linux
```

```

(base) zhangwuyang@DESKTOP-QINAI5C:/mnt/c/WINDOWS/system32$ docker context use desktop-linux
desktop-linux
Current context is now "desktop-linux"
(base) zhangwuyang@DESKTOP-QINAI5C:/mnt/c/WINDOWS/system32$ docker run hello-world
Failed to initialize: protocol not available
```

WSL 当前版本 / 配置 不支持 Docker Desktop 使用的通信协议（npipe / vsock）

WSL → Docker Desktop（连接方式不兼容）

desktop-linux → npipe:////./pipe/dockerDesktopLinuxEngine是Windows 命名管道（npipe）,WSL 默认不支持直接访问,正确的机制应该是WSL → /var/run/docker.sock（由 Docker Desktop 挂载）而不是 npipe,Docker Desktop 没有正确把 socket 挂进 WSL

### 常见坑

1. docker: command not found

 没装 CLI

2. Cannot connect to the Docker daemon

 原因：

* Docker Desktop没启动
* 或 WSL integration没开

3. 权限问题

```bash
permission denied while trying to connect to docker.sock
```

解决：

```bash
sudo usermod -aG docker $USER
newgrp docker
```

4. 网络问题

WSL里：

```bash
ping google.com
```

如果不通：需要代理

现在的架构是：

```
Windows
 └── Docker Desktop（真正的 Docker Engine）
      └── WSL2 Ubuntu（只是客户端）
```

 也就是说：

* WSL 不跑 dockerd
* ✔ Windows 在跑
* ✔ WSL 只是调用

### 进阶

#### GPU 支持（做 TensorRT 必须）

安装：

 NVIDIA Container Toolkit

 Windows + WSL GPU 支持：

```bash
docker run --gpus all nvidia/cuda:12.2.0-base nvidia-smi
```

模拟 Jetson 环境

```bash
docker run -it nvcr.io/nvidia/l4t-base:r35.3.1
```

**WSL装Docker = Windows装Docker Desktop + WSL当客户端**
