# x86 Ubuntu 手动更新模式：APT、unattended-upgrades、update-notifier 与 Snap 完整笔记

> 目标：让 x86 Ubuntu 尽量维持当前已验证的软件环境，不自动检查、不自动下载、不自动安装更新；什么时候更新由管理员自己决定。

---

# 1. 问题背景

设备：

```text
x86 Ubuntu
ThinkPad T480
```

目标：

```text
不自动更新
不后台偷偷下载
不自动安装
需要更新时自己手动执行
尽量维持当前系统环境
```

这个问题和 Jetson 上某个业务自动更新脚本是两回事。这里讨论的是 Ubuntu 自己的软件包更新机制。

---

# 2. Ubuntu 更新体系总览

Ubuntu 常见的软件更新可以分成三部分：

```text
Ubuntu 软件更新
│
├── APT
│   ├── apt update
│   ├── apt upgrade
│   ├── apt-daily.timer
│   ├── apt-daily-upgrade.timer
│   └── unattended-upgrades
│
├── update-notifier
│   └── 桌面更新提醒
│
└── Snap
    ├── snapd
    ├── snap refresh
    └── auto-refresh
```

三者职责不同：

```text
APT
= Ubuntu/Debian 软件包管理

update-notifier
= 提醒你“有更新”

Snap
= 另一套独立的软件包管理系统
```

所以：

```text
关闭 APT 自动更新
≠
关闭更新通知

关闭 APT 自动更新
≠
关闭 Snap 自动更新
```

---

# 3. 如何判断 APT 自动更新是否开启

当时执行：

```bash
systemctl is-enabled apt-daily.timer
systemctl is-enabled apt-daily-upgrade.timer
```

输出都是：

```text
enabled
```

说明两个 timer 都处于启用状态。

进一步：

```bash
systemctl status apt-daily.timer
systemctl status apt-daily-upgrade.timer
```

能看到：

```text
Active: active (waiting)
Trigger: ...
```

含义是：

```text
timer 已经加载
正在等待下一次计划时间
```

---

# 4. apt-daily.timer 是什么

链路：

```text
apt-daily.timer
      ↓
到达计划时间
      ↓
apt-daily.service
      ↓
执行周期性 APT 操作
```

它主要负责周期性软件包列表刷新、下载等 APT daily 行为。

---

# 5. apt-daily-upgrade.timer 是什么

链路：

```text
apt-daily-upgrade.timer
        ↓
apt-daily-upgrade.service
        ↓
自动升级/清理相关逻辑
        ↓
unattended-upgrade
```

它比 `apt-daily.timer` 更接近真正的自动安装更新链路。

---

# 6. `systemctl list-timers --all | grep apt`

这是非常重要的排查命令：

```bash
systemctl list-timers --all | grep apt
```

它回答的问题不是：

```text
“这个 unit 是否存在？”
```

而是：

> systemd 当前有没有安排未来自动执行 APT 任务。

当最初看到：

```text
apt-daily.timer
apt-daily-upgrade.timer
```

说明系统确实还有自动调度。

后来再次执行：

```bash
systemctl list-timers --all | grep apt
```

没有任何输出，说明：

```text
当前没有 apt 相关 timer 在等待未来触发
```

---

# 7. APT Periodic 配置

当时执行：

```bash
apt-config dump | grep -i -E 'Periodic|Unattended'
```

最初看到：

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

这里：

```text
"1"
```

代表相关周期动作启用。

也就是说：

```text
自动更新软件包索引 = 开
无人值守升级       = 开
```

---

# 8. `/etc/apt/apt.conf.d/`

继续检查：

```bash
grep -R "APT::Periodic" /etc/apt/apt.conf.d/
```

看到：

```text
/etc/apt/apt.conf.d/10periodic
/etc/apt/apt.conf.d/20auto-upgrades
```

说明 APT 配置来自多个配置片段。

可以理解为：

```text
/etc/apt/apt.conf.d/
│
├── 10periodic
├── 20auto-upgrades
├── 50unattended-upgrades
├── 99manual-updates
└── ...
```

APT 会读取这些配置形成最终结果。

---

# 9. 为什么创建 `99manual-updates`

比起直接修改系统自带的：

```text
10periodic
20auto-upgrades
```

更推荐创建管理员自己的覆盖文件：

```bash
sudo tee /etc/apt/apt.conf.d/99manual-updates >/dev/null <<'EOF'
APT::Periodic::Enable "0";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";
EOF
```

这样做的思想是：

```text
发行版默认配置保留
+
管理员用后置配置覆盖
```

---

# 10. 各配置项含义

最终：

```text
APT::Periodic::Enable "0";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";
```

含义：

```text
Enable = 0
整个 APT 周期机制关闭

Update-Package-Lists = 0
不自动刷新包索引

Download-Upgradeable-Packages = 0
不自动预下载可升级软件包

AutocleanInterval = 0
不周期性自动清理

Unattended-Upgrade = 0
不自动执行无人值守升级
```

---

# 11. unattended-upgrades 是什么

当时：

```bash
systemctl status unattended-upgrades
```

看到：

```text
Active: active (running)
```

不要简单理解成：

```text
“此时正在升级软件”
```

但这个组件确实属于 Ubuntu 无人值守升级体系。

典型链路：

```text
apt-daily-upgrade.timer
        ↓
apt-daily-upgrade.service
        ↓
unattended-upgrade
        ↓
安装允许范围内的更新
```

---

# 12. disable 与 mask

执行过：

```bash
sudo systemctl disable --now apt-daily.timer
sudo systemctl disable --now apt-daily-upgrade.timer
```

其中：

```text
disable
= 不让 unit 通过正常 enable 链路自动启动

--now
= 现在立即停止
```

进一步执行：

```bash
sudo systemctl mask apt-daily.timer
sudo systemctl mask apt-daily-upgrade.timer
sudo systemctl mask apt-daily.service
sudo systemctl mask apt-daily-upgrade.service
```

当时系统返回：

```text
Created symlink /etc/systemd/system/apt-daily.timer → /dev/null.
```

`mask` 可以理解成：

```text
把 unit 的 systemd 入口指向 /dev/null
```

所以：

```text
disable
= 不安排它上班

mask
= 入口直接封住
```

---

# 13. unattended-upgrades.service 也被禁用

执行：

```bash
sudo systemctl disable --now unattended-upgrades.service
```

出现：

```text
Removed /etc/systemd/system/multi-user.target.wants/unattended-upgrades.service.
```

说明原来的开机启动 wants 关系被移除了。

---

# 14. 修改后的验证结果

再次执行：

```bash
systemctl list-timers --all | grep apt
```

没有输出。

再执行：

```bash
apt-config dump | grep 'APT::Periodic'
```

结果：

```text
APT::Periodic "";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";
APT::Periodic::Enable "0";
```

这是我们想要的状态。

---

# 15. `APT::Periodic "";` 不是开启

这一行：

```text
APT::Periodic "";
```

不是开关。

它更像配置树中的父节点：

```text
APT
└── Periodic
    ├── Enable = 0
    ├── Update-Package-Lists = 0
    └── Unattended-Upgrade = 0
```

真正要看的是下面各子项的值。

---

# 16. Allowed-Origins 为什么还存在

还能看到：

```text
Unattended-Upgrade::Allowed-Origins:: ...
```

这不表示自动升级还在运行。

它只是：

```text
如果有一天运行 unattended-upgrade
允许从哪些软件源安装更新
```

配置存在：

```text
≠
功能正在执行
```

---

# 17. 当前 APT 最终状态

现在可以概括为：

```text
APT 周期机制             ×
自动刷新包列表           ×
自动下载                 ×
自动升级                 ×
apt-daily.timer          ×
apt-daily-upgrade.timer  ×
unattended-upgrades      ×
```

但手动 APT 完全保留：

```bash
sudo apt update
sudo apt install xxx
sudo apt upgrade
```

---

# 18. 关闭自动更新会不会导致软件加载失败

一般不会。

程序运行依赖：

```text
当前磁盘上的可执行文件
当前动态库
配置文件
驱动
内核
```

例如：

```bash
./my_program
```

可能依赖：

```text
libc.so.6
libstdc++.so.6
libopencv_core.so
```

程序启动时：

```text
ELF 程序
   ↓
dynamic loader
   ↓
加载现有动态库
   ↓
运行
```

APT 自动更新并不参与这个过程。

---

# 19. 一个很好理解的类比

可以把：

```text
当前已安装的软件和库
=
机器已经装好的零件
```

而：

```text
APT
=
负责安装/升级/删除零件的维修人员
```

现在做的是：

```text
禁止维修人员未经允许自己进来换零件
```

不是：

```text
把机器里的零件拆掉
```

因此：

```text
关闭 APT 自动更新
≠
软件不能运行
≠
APT 被删除
≠
系统不能装新软件
```

---

# 20. 这是不是“基本维持当前系统状态”

是，但要加一个限定：

> 主要是把 **APT 管理的软件栈** 固定在当前版本附近。

例如：

```text
Linux kernel
systemd
glibc
OpenSSL
gcc
Mesa
大量系统库
APT 安装的软件
```

不会再因为 `apt-daily` 或 `unattended-upgrades` 自己变化。

这对工程环境的好处是：

```text
版本可预测
调试变量减少
环境更容易复现
```

---

# 21. 但这不是完整系统快照

系统里还有其他更新体系：

```text
Snap
Flatpak
pip
conda
npm
Docker
浏览器扩展
VS Code 扩展
应用自身 updater
```

所以：

```text
APT 自动更新关闭
```

只代表：

```text
APT 这一层受控
```

不代表整台机器绝对不会有任何软件变化。

---

# 22. `apt update` 与 `apt upgrade`

必须分清。

## apt update

```bash
sudo apt update
```

作用：

```text
访问软件源
 ↓
更新本地软件包目录
```

通常不会直接升级已安装的软件。

可以理解成：

```text
刷新商品目录
```

---

## apt upgrade

```bash
sudo apt upgrade
```

作用：

```text
根据最新包索引
 ↓
下载新版本
 ↓
替换现有版本
```

这才是真正改变系统软件版本。

---

# 23. 安装新软件时怎么办

例如：

```bash
sudo apt install nginx
```

如果包索引已经很久没更新，可能比较旧。

通常先：

```bash
sudo apt update
```

然后：

```bash
sudo apt install nginx
```

这不等于必须：

```bash
sudo apt upgrade
```

整个系统。

---

# 24. 为什么开发机/工程机往往喜欢受控更新

工程软件常见依赖：

```text
应用
 ↓
Python
 ↓
OpenCV
 ↓
FFmpeg
 ↓
CUDA/Driver
 ↓
glibc/system library
```

如果后台自动升级：

```text
库版本变化
驱动变化
内核变化
行为变化
```

就可能出现：

```text
代码没变
昨天能跑
今天突然不能跑
```

因此工程机器更强调：

```text
稳定版本
受控维护窗口
升级后重新验证
```

---

# 25. 代价：安全补丁也不会自动安装

关闭自动升级后：

```text
安全更新
```

也不会自己装。

所以管理员要主动维护：

```bash
sudo apt update
apt list --upgradable
```

先查看。

确认后：

```bash
sudo apt upgrade
```

这叫：

```text
受控更新
controlled update
```

---

# 26. update-notifier 是什么

`update-notifier` 和自动升级执行器不是一个角色。

可以记成：

```text
update-notifier
= 告诉你有更新

unattended-upgrades
= 帮你自动装更新
```

它主要负责：

```text
桌面环境
  ↓
发现有可用更新信息
  ↓
弹出提醒
```

---

# 27. update-notifier 可以不关吗

可以。

如果你的要求是：

```text
不要自动改系统
提醒我一下没关系
```

那就可以保留。

当前状态可以是：

```text
APT 自动更新           ×
unattended-upgrades     ×
update-notifier         ✓
```

这意味着：

```text
它可以提醒你
但不会因为这个提醒器本身就自动完成系统升级
```

所以保留它不破坏“人工决定何时更新”的原则。

---

# 28. 如果以后不想收到通知

再单独处理：

```text
/etc/xdg/autostart/update-notifier.desktop
```

可以在用户级：

```text
~/.config/autostart/update-notifier.desktop
```

设置：

```ini
Hidden=true
```

但当前没有必要必须关闭。

---

# 29. Snap 是另一套体系

即使 APT 全部关掉：

```text
Snap 仍然可能自动更新
```

因为 Snap 由：

```text
snapd
```

管理。

链路：

```text
snapd
 ↓
Snap Store
 ↓
发现新版本
 ↓
auto-refresh
```

所以：

```text
APT 关闭自动更新
≠
Snap 关闭自动更新
```

---

# 30. 查看 Snap 状态

查看安装了哪些 Snap：

```bash
snap list
```

查看自动 refresh 时间：

```bash
snap refresh --time
```

查看哪些 Snap 有更新：

```bash
snap refresh --list
```

---

# 31. 禁止 Snap 自动 refresh

如果希望 Snap 也只手动更新：

```bash
sudo snap refresh --hold
```

其目标是：

```text
自动 refresh
×
```

以后管理员仍可自己执行：

```bash
sudo snap refresh
```

---

# 32. 整个系统最终更新策略

推荐状态：

```text
                   Ubuntu
                      │
        ┌─────────────┼─────────────┐
        │             │             │
       APT      update-notifier     Snap
        │             │             │
自动检查 ×         可保留提醒     自动刷新 ×
自动下载 ×
自动安装 ×
        │                           │
        └────────────┬──────────────┘
                     │
                 管理员手动
```

---

# 33. 推荐的手动维护流程

平时不更新。

想检查 APT：

```bash
sudo apt update
apt list --upgradable
```

真正决定升级：

```bash
sudo apt upgrade
```

Snap：

```bash
snap refresh --list
sudo snap refresh
```

---

# 34. 更新前建议记录系统状态

以后准备做较大升级前，可以先记录：

```bash
uname -r
lsb_release -a
apt list --upgradable
```

如果有 NVIDIA GPU：

```bash
nvidia-smi
```

重要包：

```bash
dpkg -l | grep 包名
```

这样升级后如果出现问题，容易比较。

---

# 35. 更进一步：apt-mark hold

以后还可以学习：

```bash
sudo apt-mark hold 包名
```

它和关闭自动更新不是同一层。

```text
关闭自动更新
= 平时系统不自己升级

apt-mark hold
= 即使以后你手动 apt upgrade，这个特定包也不升级
```

这对：

```text
NVIDIA driver
kernel
CUDA 相关包
ROS
关键系统库
```

等工程环境很有价值。

解除：

```bash
sudo apt-mark unhold 包名
```

---

# 36. 各组件一句话记忆

```text
apt
= 手动管理 Ubuntu 软件包

apt-daily.timer
= 定时叫 APT 干活

apt-daily-upgrade.timer
= 定时触发升级相关动作

unattended-upgrades
= 无人值守自动安装更新

update-notifier
= 告诉你“有更新”

snapd
= Snap 包管理后台

snap auto-refresh
= Snap 自动升级
```

---

# 37. 最终记忆口诀

> **APT 负责改软件，timer 负责定时叫它，unattended-upgrades 负责自动装，update-notifier 负责提醒，Snap 是另一套独立更新体系。**

你的目标不是：

```text
永远不允许 Ubuntu 更新
```

而是：

```text
禁止未经管理员同意的自动变化
+
保留手动更新能力
```

这才是更适合开发机、服务机和工程设备的“受控更新模式”。

---

# 38. 工程师视角总结

这次问题背后的完整链路是：

```text
systemd timer
   ↓
APT periodic policy
   ↓
apt-daily / apt-daily-upgrade
   ↓
unattended-upgrades
   ↓
软件包版本变化
   ↓
运行环境变化
   ↓
工程稳定性与复现性
```

以后如果遇到：

```text
为什么系统自己升级了？
为什么昨天能跑今天不能？
为什么内核版本变了？
为什么 Firefox 变了但 apt 没升级？
为什么系统只提醒我但没有自动安装？
```

就应该分别判断：

```text
APT？
systemd timer？
unattended-upgrades？
update-notifier？
Snap？
```

而不是把所有“更新”都当成同一个机制。
