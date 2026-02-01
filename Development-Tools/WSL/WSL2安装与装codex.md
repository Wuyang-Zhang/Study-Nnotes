



# WSL 安装

## 查看你现在有几个 WSL（最重要）

在 **Windows PowerShell（管理员或普通都行）**里执行：

```
wsl -l -v
```

说明：

- `*` 号：**当前默认**
- `STATE`：是否在运行
- `VERSION`：WSL1 / WSL2

 彻底删除 `Ubuntu`

```
wsl --unregister Ubuntu
```

### 再确认一次/确认当前真的“一个 WSL 都没有”

```
wsl -l -v
```

1️⃣ 确认 WSL 功能已启用（一般已启用）

```
wsl --status
```

如果有输出，说明 WSL 已就绪。

```
(base) PS C:\Users\Administrator> wsl --status
默认版本: 2
当前计算机配置不支持 WSL1。
若要使用 WSL1，请启用“Windows Subsystem for Linux”可选组件。
```

2️⃣ 直接安装 Ubuntu 22.04

```
wsl --install -d Ubuntu-22.04

#------------------------------------
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.167.4-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Jan 28 19:17:58 CST 2026

  System load:           0.31
  Usage of /:            0.1% of 1006.85GB
  Memory usage:          4%
  Swap usage:            0%
  Processes:             72
  Users logged in:       0
  IPv4 address for eth0: 10.6.36.70
  IPv6 address for eth0: 2400:dd01:1032:2010:d4c0:2024:f60c:c968
  IPv6 address for eth0: 2400:dd01:1032:2010:6e6c:cbee:aa69:683b


This message is shown once a day. To disable it please create the
/home/zhangwuyang/.hushlogin file.
```

## 首次初始化

进 Ubuntu 后，立刻执行：

```
sudo apt update
sudo apt upgrade -y
```

然后装几个基础工具：

```
sudo apt install -y git curl wget build-essential ca-certificates
```

# 工具配置

## 设置 Git + SSH  

### 1️⃣ 配 Git 身份

```
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

------

### 2️⃣ 生成新的 SSH key（WSL 内部用）

```
ssh-keygen -t ed25519 -C "你的邮箱"
```

一路回车即可。

### 3️⃣ 启动 agent + 加载 key

```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### 4️⃣ 把公钥加到 GitHub

```
cat ~/.ssh/id_ed25519.pub
```

复制 → GitHub → **Settings → SSH and GPG keys → New SSH key**

### 5️⃣ 验证

```
ssh -T git@github.com
```

输入yes

看到：

```
Hi xxx! You've successfully authenticated...
```

就说明 OK。

# WSL 网络建议

**先别折腾 mirrored networking**。
 用默认 **NAT** 是最稳的。

### 推荐你暂时不要动 `/etc/wsl.conf`

如果你之前动过，确认里面**没有网络相关内容**：

```
cat /etc/wsl.conf
```

如有复杂配置，我们之后再加。

```
zhangwuyang@DESKTOP-QINAI5C:~$ cat /etc/wsl.conf
[boot]
systemd=true
```

## 验证端口 & 网络（30 秒自检）

```
python3 -m http.server 9001
```

浏览器访问：

```
http://localhost:9001
```

能打开 → 网络没问题。

```
zhangwuyang@DESKTOP-QINAI5C:~$ python3 -m http.server 9001
Serving HTTP on 0.0.0.0 port 9001 (http://0.0.0.0:9001/) ...
127.0.0.1 - - [28/Jan/2026 19:26:27] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [28/Jan/2026 19:26:27] code 404, message File not found
127.0.0.1 - - [28/Jan/2026 19:26:27] "GET /favicon.ico HTTP/1.1" 404 -
```

WSL 里 `python3 -m http.server 9001` 能正常监听、并且浏览器能访问到（`GET / 200`），说明：

- ✅ **WSL 网络 + localhost 转发是通的**
- ✅ 端口监听没被系统策略卡住
- ✅ 你之前的 socket/端口问题，现在基础环境已经“干净可用”

## （可选）让 Windows & WSL Git 不打架的建议

- **Windows Git**：用 Windows 的 SSH key
- **WSL Git**：用 WSL 里的 SSH key
- GitHub 上同时存在两把 key → **完全没问题**

# codex 安装

## Codex 的正确打开方式（在 Windows 上最稳）

官方文档明确说：**Windows 支持是实验性**；要在 Windows 上体验最好，建议 **在 WSL 工作区里用 Codex，并从 WSL 启动 VS Code**。

**WSL 里装 Codex CLI**（先跑通）

再装 **Codex IDE 扩展**（VS Code / Cursor 都行）

## 在 WSL 里安装 Codex CLI

### 1.1 先确认 Node/npm（Codex CLI 支持用 npm 安装）(先不用这也个，先看“**✅ 最稳解决方案（推荐）：用 nvm 管 Node + 全局包装到用户目录**”，如果已经使用了，可以报错修改看这个)

在 WSL 终端执行：

```
node -v && npm -v
```

如果提示没有 node/npm，就装：

```
sudo apt update
sudo apt install -y nodejs npm
```

> （有些 Ubuntu 源里的 node 版本偏旧，但一般够用；如果你遇到版本过低报错，我再给你升级到新版本的最稳方式。）

### 1.2 安装 Codex

官方给的方式：

```
npm i -g @openai/codex
```

------

#### 报错

```
zhangwuyang@DESKTOP-QINAI5C:~$ npm i -g @openai/codex
npm error code EBUSY
npm error syscall copyfile
npm error path C:\Users\Administrator\AppData\Roaming\npm\node_modules\@openai\codex\vendor\x86_64-pc-windows-msvc\codex\codex.exe
npm error dest C:\Users\Administrator\AppData\Roaming\npm\node_modules\@openai\.codex-awaeVzrD\vendor\x86_64-pc-windows-msvc\codex\codex.exe
npm error errno -4082
npm error EBUSY: resource busy or locked, copyfile 'C:\Users\Administrator\AppData\Roaming\npm\node_modules\@openai\codex\vendor\x86_64-pc-windows-msvc\codex\codex.exe' -> 'C:\Users\Administrator\AppData\Roaming\npm\node_modules\@openai\.codex-awaeVzrD\vendor\x86_64-pc-windows-msvc\codex\codex.exe'
npm error A complete log of this run can be found in: C:\Users\Administrator\AppData\Local\npm-cache\_logs\2026-01-28T11_31_58_218Z-debug-0.log
```



> ❌ 不是你不会装 Codex
> ❌ 不是 npm 坏了
> ❌ 也不是权限问题

👉 **你现在是在 WSL 里跑 `npm -g`，但它实际在往「Windows 的 npm 目录」里拷贝一个 `codex.exe`，而这个 exe 正在被 Windows 占用/锁定**
所以报了：

```
EBUSY: resource busy or locked
copyfile ... codex.exe
```

这是 **WSL × Windows × npm 全局安装** 的一个**经典坑**。

------

这个问题为什么会出现  你看路径就知道问题根源了 👇

```text
C:\Users\Administrator\AppData\Roaming\npm\node_modules\...
```

这说明：

- 你 **在 WSL 里运行 npm**
- 但 `npm prefix` 指向的是 **Windows 的全局 npm 目录**
- Codex 安装时会解压一个 **Windows 原生的 codex.exe**
- 此时：
  - 可能有旧的 codex / npm / antivirus 正在占用
  - Windows 对 `.exe` 文件加了锁
    👉 **WSL 无法覆盖它 → EBUSY**

------

✅ 最稳、最推荐的解决方案

🔥 （推荐）：**只在 WSL 里用“纯 Linux 版 Codex”，不碰 Windows 的 npm**

我们直接避免 Windows `.exe` 这个坑。

Step 1️⃣：确认你在用的是 WSL 的 node / npm（不是 Windows 的）

在 **WSL** 里执行：

```bash
which node
which npm
```

如果你看到的是类似：

```
/mnt/c/Program Files/nodejs/node.exe
```

❌ 这说明你现在用的是 **Windows Node**

```
zhangwuyang@DESKTOP-QINAI5C:~$ which node
which npm
/usr/bin/node
/usr/bin/npm
```

`/usr/bin/node`、`/usr/bin/npm` 说明你现在用的是 **WSL 里的 Linux Node/npm**，不是 Windows 的 node。
但你报错路径却是 `C:\Users\Administrator\AppData\Roaming\npm\...`，这意味着：**你的 npm 全局安装前缀（prefix）被配置成了 Windows 路径**（常见于以前装过、或环境变量/配置被改过），所以它在往 Windows 目录写入并触发 `.exe` 文件锁定。

我们现在就把 npm 的全局目录改回 WSL（Linux）路径，立刻能装。

------

1) 先确认 npm prefix 现在到底指到哪

在 WSL 执行：

```bash
npm config get prefix
npm config list -l | grep -E 'prefix|cache'
```

你大概率会看到 prefix 指向 `/mnt/c/Users/.../AppData/Roaming/npm` 或类似。

------

2) 把 npm 全局目录改回 WSL（推荐用 ~/.npm-global）

2.1 创建目录

```bash
mkdir -p ~/.npm-global
```

2.2 设置 prefix 到 Linux 目录

```bash
npm config set prefix "$HOME/.npm-global"
```

2.3 把全局 bin 加到 PATH（bash）

```bash
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

> 如果你用的是 zsh，把 `.bashrc` 换成 `~/.zshrc`

------

3) 再验证 prefix 已经变成 Linux 路径

```bash
npm config get prefix
which npm
echo $PATH | tr ':' '\n' | head
```

你应该看到 prefix 是 `/home/zhangwuyang/.npm-global` 这种。

------

4) 重新安装 Codex

```bash
npm npm i -g @openai/codex

```

只要 prefix 修正了，`npm i -g @openai/codex` 这步就会稳稳成功。

```
zhangwuyang@DESKTOP-QINAI5C:~$ npm i -g @openai/codex
npm WARN EBADENGINE Unsupported engine {
npm WARN EBADENGINE   package: '@openai/codex@0.92.0',
npm WARN EBADENGINE   required: { node: '>=16' },
npm WARN EBADENGINE   current: { node: 'v12.22.9', npm: '8.5.1' }
npm WARN EBADENGINE }
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules
npm ERR! errno -13
npm ERR! Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules'
npm ERR!  [Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules'] {
npm ERR!   errno: -13,
npm ERR!   code: 'EACCES',
npm ERR!   syscall: 'mkdir',
npm ERR!   path: '/usr/local/lib/node_modules'
npm ERR! }
npm ERR!
npm ERR! The operation was rejected by your operating system.
npm ERR! It is likely you do not have the permissions to access this file as the current user
npm ERR!
npm ERR! If you believe this might be a permissions issue, please double-check the
npm ERR! permissions of the file and its containing directories, or try running
npm ERR! the command again as root/Administrator.

npm ERR! A complete log of this run can be found in:
npm ERR!     /home/zhangwuyang/.npm/_logs/2026-01-28T11_34_04_364Z-debug-0.log
```

------

你现在的两大问题

1) Node 版本太老（必须先升级）

你当前是：

- `node v12.22.9`

但 Codex 需要：

- `node >= 16`（你日志里写得很清楚）

所以 **不升级 Node，后面必然不稳定/直接不能用**。

------

2) npm 全局目录权限不足（EACCES）

npm 现在想写入：

- `/usr/local/lib/node_modules`

这是系统目录，普通用户没权限，所以报：

- `EACCES: permission denied`

------

### **✅ 最稳解决方案（推荐）：用 nvm 管 Node + 全局包装到用户目录**

这是 WSL/Ubuntu 上**最标准的做法**，不会再碰权限坑，也不会污染系统 Node。

------

Step 1：安装 nvm（只需要一次）

在 WSL 里执行：

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

然后让它生效：

```bash
source ~/.bashrc
```

验证 nvm 是否可用：

```bash
command -v nvm
```

如果输出 `nvm`，说明 OK。

------

Step 2：用 nvm 安装新版 Node（建议 LTS 20）

```bash
nvm install --lts
nvm use --lts
```

验证版本（这里要看到 >=16，最好 18/20）：

```bash
node -v
npm -v
which node
```

`which node` 应该指向 `/home/zhangwuyang/.nvm/...`，而不是 `/usr/bin/node`。

------

Step 3：现在再装 Codex（这次不会 EACCES）

```bash
npm i -g @openai/codex
```

验证：

```bash
codex --version
which codex
```

验证：

```
codex --version
```

#### 报错

在装 **Codex CLI**（多半是 `@openai/codex`）时，终端刷了这句：

```
Failed to cancel previous login server: Connection refused (os error 111)1)) 
```

**它不是“安装失败”的核心错误**，更像是 **登录流程的残留提示**：

- Codex 在做登录（通常会在本机起一个临时的本地回调/登录 server，比如 `127.0.0.1:xxxx`）。
- 你上一次登录流程可能没正常结束（比如你关了终端、端口被占用、WSL/Windows 网络模式切换、代理/防火墙拦截）。
- 这次它想“取消/关闭”那个旧的登录 server，但那个 server **已经不在了**，所以去连它就会得到 **Connection refused / os error 111**。

✅ **结论**：通常是“清理旧登录会话失败”的提示，**一般不影响继续安装**，但可能会影响你后续 `codex login` 这一步能不能顺利打开浏览器回调。

**解决办法：，直接用 device code（通常最稳）**

注意需要在 [ChatGPT 安全设置](https://chatgpt.com/#settings/Security)中**为 Codex 启用设备代码授权**，然后重新运行

```bash
codex login --device-auth
```

 登录后输入 设备码*（比如RHL8-403LU）即可

具体原因：

最稳的处理（Windows + WSL2 都适用）

1）先确认你到底在哪个环境装的

- **Windows PowerShell** 里装：就用 Windows 的 node/npm
- **WSL Ubuntu** 里装：就用 WSL 的 node/npm

⚠️ 不要混着来（比如在 Windows 装了 node，却在 WSL 里跑 `codex`），这会把登录回调搞得很乱。

------

2）把 Codex 的旧登录残留清掉（安全做法）

在你当前安装的那个环境里执行：

如果你在 **WSL Ubuntu**：

```bash
rm -rf ~/.config/openai ~/.config/codex 2>/dev/null || true
rm -rf ~/.cache/openai ~/.cache/codex 2>/dev/null || true
```

如果你在 **Windows PowerShell**：

（这两个目录常见其一存在）

```powershell
Remove-Item -Recurse -Force $env:APPDATA\openai -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force $env:APPDATA\codex -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force $env:LOCALAPPDATA\openai -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force $env:LOCALAPPDATA\codex -ErrorAction SilentlyContinue
```

------

3）把可能占用的“本地登录端口/旧进程”清掉

WSL：

```bash
ps aux | egrep -i "codex|openai" | grep -v grep
# 如果看到残留进程，再 kill：
# kill -9 <PID>
```

Windows：

```powershell
Get-Process | Where-Object { $_.ProcessName -match "codex|node" }
# 如果你确定是残留的 codex/node，再 Stop-Process -Id <PID> -Force
```

------

4）重新安装/重装

WSL：

```bash
node -v
npm -v
npm i -g @openai/codex
```

Windows PowerShell（管理员不一定必须）：

```powershell
node -v
npm -v
npm i -g @openai/codex
```

------

结合你前面提到过 **WSL NAT / mirrored / autoProxy**、以及“localhost 代理未镜像”等提示，你这类报错常见原因是：

- WSL 网络模式切换（NAT ↔ mirrored）后，本地回调行为变了
- Windows 代理/防火墙拦了 `127.0.0.1` 某些端口
- 你在 Windows 和 WSL 两边各装了一套 codex，登录状态互相打架

------



### 开发工具安装

 **Windows Cursor + WSL 环境 + VS Code Remote-WSL（或 Cursor 能远程就用远程）**

核心插件Remote - WSL  或者 WSL,让 **编辑器“连到 WSL”**, 所有终端 / 运行 / 调试都在 WSL

```
cursor .
```

第一次会自动安装

> **插件装在 Windows 的编辑器里，
> 运行环境、解释器、终端，全都指向 WSL。**

------

✅ 第一优先级

1️⃣ **Remote - WSL**

> 🔥 核心插件，没有它一切都不干净

- 作用：
  👉 让 **编辑器“连到 WSL”**
  👉 所有终端 / 运行 / 调试都在 WSL
- 安装名（VS Code / Cursor 搜索）：

```
Remote - WSL
```

📌 用法关键点：

- 以后**不要直接在 Windows 打开项目**

- 在 WSL 里：

  ```bash
  cd /mnt/d/Study-Nnotes
  code .
  ```

  或 Cursor 对应方式

------

2️⃣ **Python**

> Python 项目必装

- 作用：
  - 选择 **WSL 的 python 解释器**
  - 调试、lint、格式化
- 插件名：

```
Python (by Microsoft)
```

📌 装完一定要做的一件事：

- `Ctrl + Shift + P`
- `Python: Select Interpreter`
- 选 **WSL 里的 python**（路径一般是 `/usr/bin/python3` 或 venv）

------

3️⃣ **Pylance**

> Python 智能补全 / 类型提示

- 插件名：

```
Pylance
```

------

✅ 第二优先级（强烈推荐，体验直接升级）

4️⃣ **GitLens**

> Git 不是只用来 push 的

- 作用：
  - 看每一行是谁改的
  - 历史、diff、回滚
- 插件名：

```
GitLens
```

------

5️⃣ **Codex**

> 你刚刚折腾半天装好的那个，现在该“吃回本”了 😄

- 插件名（官方）：

```
Codex
```

- 作用：
  - 代码解释
  - 自动改代码
  - 项目级问答

📌 注意：

- **CLI Codex 在 WSL**
- **插件 Codex 在 Windows 编辑器**
- 两者登录同一个账号即可

------

✅ 第三优先级（按需装，不强制）

6️⃣ **ShellCheck**

> 写 bash / shell 脚本必备

```
ShellCheck
```

------

7️⃣ **Markdown All in One**

> 你经常写文档 / 笔记，这个很值

```
Markdown All in One
```

------

8️⃣ **YAML**

> 写 config / CI / docker / ros 配置用

```
YAML
```

------

🚫 我明确建议你现在不要装的（容易搞乱环境）

❌ 同时装 **Conda 插件 + 系统 Python 插件乱切**
❌ Windows Python 专用插件（会误选解释器）
❌ 自动“帮你创建虚拟环境”的未知插件
❌ 一堆 AI 插件同时开（Codex + Copilot + Cursor AI 全开会冲突）

------

🧠 一个“防混用”的黄金检查清单（你以后就靠它）

在编辑器里打开一个终端，**每次怀疑环境时就跑这三条**：

```bash
pwd
which python
which node
```

- 路径在 `/home/...` 或 `/mnt/d/...` → ✅ WSL
- 不是 `C:\` → ✅ 没混 Windows

------

🎯 给你一个“最小专业插件组合”

如果你只想装 **6 个**，那就这套（闭眼装）：

1. Remote - WSL
2. Python
3. Pylance
4. GitLens
5. Codex
6. Markdown All in One

# conda

**WSL 里还没有 conda**（推荐安装方式）

> ⚠️ 强烈建议 **Miniconda，不要 Anaconda**（轻、干净、可控）

2.1 下载并安装 Miniconda（WSL）

```
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

一路：

- `yes`
- 安装路径默认（`~/miniconda3`）
- **最后一步问你要不要 initialize：一定选 yes**

然后：

```
source ~/.bashrc
```

验证：

```
conda --version
```

## 安装虚拟环境

```
conda create -n dev310 python=3.10 -y

```

报错

```
(base) zhangwuyang@DESKTOP-QINAI5C:~$ conda create -n dev310 python=3.10 -y

CondaToSNonInteractiveError: Terms of Service have not been accepted for the following channels. Please accept or remove them before proceeding:
    - https://repo.anaconda.com/pkgs/main
    - https://repo.anaconda.com/pkgs/r

To accept these channels' Terms of Service, run the following commands:
    conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
    conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r

For information on safely removing channels from your conda configuration,
please see the official documentation:

    https://www.anaconda.com/docs/tools/working-with-conda/channels
```

“第一次使用必须确认条款

方案 A（最直接，推荐）：接受官方仓库条款 ✅

你现在用的是 **Anaconda 官方源**（`repo.anaconda.com`），第一次创建环境必须确认 ToS。

在 **WSL 终端**里，直接复制粘贴下面两条：

```
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

然后**立刻重试**：

```
conda create -n dev310 python=3.10 -y
```

👉 这一步完成后，**以后不会再提示**。

方案 B（进阶 / 更科研友好）：改用 conda-forge（无需 ToS） 🚀

如果你更偏科研 / 开源 / 想少碰 ToS（很多人这么做），可以直接用 `conda-forge`：

1️⃣ 设置 conda-forge 为默认源

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

2️⃣ 再创建环境

```
conda create -n dev310 python=3.10 -y
```

👉 `conda-forge` **不需要 ToS**，而且包更新更快。

创建成功后的“验收三连”（一定要做）

环境建好后：

```
conda activate dev310
python --version
which python
```

你应该看到类似：

```
Python 3.10.x
/home/zhangwuyang/miniconda3/envs/dev310/bin/python
```

✅ conda 环境 OK
 ✅ 是 **WSL 的 conda**
 ✅ 没混 Windows