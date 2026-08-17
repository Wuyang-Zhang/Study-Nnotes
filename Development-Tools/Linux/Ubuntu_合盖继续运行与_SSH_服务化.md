# Ubuntu 合盖继续运行与 SSH 服务化：系统挂起、电源管理与排查完整笔记

> 适用场景：Ubuntu 笔记本 / Jetson / 小型 Linux 主机，希望“合上屏幕后系统仍继续运行”，把机器作为 SSH 服务节点、开发机或轻量服务器使用。

---

## 0. 先给结论

如果你的目标是：

```text
Ubuntu 开机
   ↓
合上笔记本屏幕
   ↓
系统继续运行
   ↓
网络继续工作
   ↓
sshd 继续监听
   ↓
另一台电脑通过 SSH 登录
```

最推荐的配置思路不是“彻底禁止所有睡眠”，而是：

```text
合盖             → 不自动挂起
长时间空闲       → 不自动挂起
屏幕熄灭         → 可以
锁屏             → 可以
手动 suspend      → 仍然保留
关机 / 重启       → 正常保留
SSH 服务          → 开机自启
```

这比直接把所有 sleep target 全部 mask 掉更灵活，也更符合“把笔记本当服务器”的实际需求。

---

# 1. 先建立整体概念：屏幕、桌面、系统、进程不是一回事

很多初学者会把下面几件事混在一起：

```text
屏幕黑了
=
系统睡眠
=
程序停止
```

这是不对的。

Linux 中至少要分清：

```text
显示器 / 屏幕
桌面会话
锁屏
系统电源状态
Linux 进程
网络
SSH 服务
```

它们是不同层级。

例如：

```text
屏幕熄灭
   ↓
显示器不再显示内容
   ↓
CPU 仍然运行
内存仍然工作
程序仍然执行
网络仍然连接
sshd 仍然监听
   ↓
SSH 正常
```

而真正的 suspend 是：

```text
system suspend
   ↓
用户进程被冻结
CPU 大部分停止工作
大部分外设进入低功耗状态
网络通常断开
   ↓
SSH 连接中断
```

所以：

> **“合盖继续运行”的核心不是让屏幕继续工作，而是阻止“合盖事件”触发系统 suspend。**

---

# 2. Linux 电源管理的大致链路

可以先把整个链路理解成：

```text
笔记本硬件
   ↓
检测到 Lid Close
   ↓
ACPI / 内核
   ↓
产生“盖子关闭”事件
   ↓
systemd-logind / 桌面电源管理器
   ↓
根据策略决定：
   ├─ ignore
   ├─ lock
   ├─ suspend
   ├─ hibernate
   └─ poweroff
```

## 2.1 ACPI 是什么

ACPI：

```text
Advanced Configuration and Power Interface
高级配置与电源接口
```

它负责定义很多硬件电源事件，例如：

```text
电源键
睡眠键
笔记本盖子
电池状态
休眠
唤醒
```

Linux 内核可以通过 ACPI 感知：

```text
Lid Open
Lid Close
Power Button
Sleep Button
Battery Low
```

但：

> ACPI 只是告诉系统“发生了什么”，最终是否 suspend，通常由更上层的电源管理策略决定。

---

# 3. systemd-logind 是干什么的

Ubuntu 中一个非常重要的服务是：

```text
systemd-logind
```

它负责管理很多“登录会话和本地硬件事件”，例如：

```text
用户登录
用户会话
seat
电源键
睡眠键
笔记本合盖
```

配置主要来自：

```bash
/etc/systemd/logind.conf
```

以及推荐使用的 drop-in：

```bash
/etc/systemd/logind.conf.d/*.conf
```

---

# 4. 为什么合盖会让 Ubuntu 挂起

典型默认逻辑类似：

```text
笔记本正在运行
      ↓
用户合上屏幕
      ↓
内核检测 Lid Close
      ↓
systemd-logind / 桌面环境收到事件
      ↓
当前策略 = suspend
      ↓
systemd 发起系统挂起
      ↓
SSH 中断
```

所以我们真正要改变的是：

```text
Lid Close
    ↓
ignore
```

而不是关闭 SSH，也不是修改 Python 程序，更不是“让程序进入后台”。

---

# 5. 推荐做法：只让“合盖”失去挂起功能

建议创建 systemd drop-in，而不是直接大改主配置文件。

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/10-ignore-lid.conf
```

写入：

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

## 5.1 每一项是什么意思

### HandleLidSwitch

普通情况下关闭盖子时怎么处理：

```ini
HandleLidSwitch=ignore
```

意思：

```text
Lid Close
   ↓
不执行任何电源动作
```

---

### HandleLidSwitchExternalPower

接外部电源时的合盖行为：

```ini
HandleLidSwitchExternalPower=ignore
```

即：

```text
插着电源
+
合盖
   ↓
继续运行
```

---

### HandleLidSwitchDocked

类似“扩展坞 / 外接显示器”场景下的行为：

```ini
HandleLidSwitchDocked=ignore
```

即使系统认为自己处于 docked 状态，也不因为合盖 suspend。

---

# 6. 配置后应该怎么生效

最稳妥的方式：

```bash
sudo reboot
```

因为修改的是登录、电源事件处理策略。

也可以重启相关服务，但图形桌面环境下可能影响登录会话，因此作为学习和实际使用，建议：

```text
修改配置
   ↓
保存
   ↓
重启机器
```

---

# 7. SSH Server 为什么还能工作

Ubuntu 的 SSH Server 通常由：

```text
sshd
```

提供。

在 systemd 中通常对应：

```text
ssh.service
```

检查：

```bash
systemctl status ssh
```

如果看到：

```text
Active: active (running)
```

表示 SSH Server 正在运行。

---

# 8. 安装并启用 SSH Server

如果没有安装：

```bash
sudo apt update
sudo apt install openssh-server
```

启动并设置开机自动启动：

```bash
sudo systemctl enable --now ssh
```

这里：

```text
enable
```

表示：

```text
以后系统启动
    ↓
systemd 自动启动 ssh.service
```

而：

```text
--now
```

表示：

```text
不用等下次开机
现在立即启动
```

所以：

```bash
sudo systemctl enable --now ssh
```

实际上同时完成：

```text
开机自启
+
立即启动
```

---

# 9. SSH 的完整工作链路

可以理解成：

```text
Ubuntu 启动
   ↓
Linux 内核启动
   ↓
systemd 启动
   ↓
ssh.service
   ↓
sshd 进程
   ↓
监听 TCP 22
   ↓
等待客户端连接
```

客户端：

```text
Windows / Linux / macOS
        ↓
ssh user@IP
        ↓
TCP 连接 Ubuntu:22
        ↓
sshd
        ↓
身份验证
        ↓
创建 shell
```

因此：

> 只要 Ubuntu 没有进入 suspend、网络没有断、sshd 还在运行，就不需要本机屏幕亮着。

---

# 10. 如何确认 SSH 正在监听

执行：

```bash
sudo ss -lntp | grep :22
```

可能看到：

```text
LISTEN 0 128 0.0.0.0:22
LISTEN 0 128 [::]:22
```

可以理解成：

```text
sshd
   ↓
绑定 TCP 22
   ↓
等待客户端连接
```

其中：

```text
0.0.0.0:22
```

通常表示监听所有 IPv4 网络接口。

---

# 11. 如何查看 Ubuntu 的 IP

简单：

```bash
hostname -I
```

也可以：

```bash
ip addr
```

假设：

```text
192.168.1.105
```

那么另一台电脑：

```bash
ssh 用户名@192.168.1.105
```

例如：

```bash
ssh nvidia@192.168.1.105
```

---

# 12. 只修改“合盖”还不够：自动挂起是另一套机制

这一点非常重要。

假设你已经配置：

```ini
HandleLidSwitch=ignore
```

那么：

```text
合盖
 ↓
不 suspend
```

但并不等于：

```text
系统永远不会 suspend
```

因为还可能有：

```text
Automatic Suspend
```

例如：

```text
30 分钟没人操作
     ↓
桌面认为 idle
     ↓
自动 suspend
```

所以机器依然可能 SSH 掉线。

---

# 13. 什么情况下 Ubuntu 会自动挂起

下面是常见触发源。

## 13.1 合盖

默认情况下：

```text
Lid Close
   ↓
电源管理策略
   ↓
suspend
```

这是你当前最主要要修改的部分。

---

## 13.2 长时间无用户操作

Ubuntu Desktop / GNOME 中可能存在：

```text
Automatic Suspend
```

例如：

```text
20 分钟没有键盘和鼠标操作
   ↓
idle
   ↓
suspend
```

尤其需要注意：

> 你通过 SSH 运行程序，并不一定会被桌面环境视为“人在使用桌面”。

所以服务器场景下，应关闭桌面层的自动 suspend。

通常可以从：

```text
Settings
→ Power
→ Automatic Suspend
```

关闭。

不同 Ubuntu / GNOME 版本界面名称会有差异。

---

## 13.3 电池严重不足

如果没有插电：

```text
电池下降
   ↓
Low Battery
   ↓
Critical Battery
   ↓
系统执行配置好的保护动作
```

可能包括：

```text
Suspend
Hibernate
Power Off
```

因此长期服务器用途建议：

```text
稳定外接电源
+
关闭不必要的自动挂起
```

---

## 13.4 Sleep 键

一些笔记本有：

```text
Fn + Sleep
```

或者独立睡眠按键。

这些按键可能产生：

```text
Sleep Key Event
```

然后：

```text
systemd-logind
   ↓
suspend
```

---

## 13.5 电源键策略

电源键也可以配置成：

```text
Power Button
   ↓
Suspend
```

也可以是：

```text
Power Off
Ignore
Lock
```

取决于系统配置。

---

## 13.6 桌面电源管理器主动请求

例如 GNOME 电源管理组件判断：

```text
系统 idle 时间达到阈值
```

然后主动请求：

```bash
systemctl suspend
```

---

## 13.7 用户或程序手动调用

例如：

```bash
systemctl suspend
```

这不是“自动挂起”，但最终执行的是同一套系统挂起机制。

程序也可以通过 systemd / D-Bus 请求 suspend。

---

# 14. 屏幕熄灭、锁屏、挂起到底有什么区别

这是本节最重要的概念之一。

| 状态 | 屏幕 | CPU | 程序 | 网络 | SSH |
|---|---|---|---|---|---|
| 屏幕熄灭 | 黑 | 运行 | 运行 | 正常 | 正常 |
| 锁屏 | 通常黑/锁屏 | 运行 | 运行 | 正常 | 正常 |
| Suspend | 黑 | 大部分停止 | 冻结 | 通常断开 | 中断 |
| Hibernate | 黑 | 断电 | 状态写磁盘 | 断开 | 中断 |
| Shutdown | 黑 | 停止 | 停止 | 断开 | 中断 |

---

# 15. 屏幕熄灭不是 Suspend

例如：

```text
10 分钟不操作
   ↓
屏幕关闭
```

完全可以同时保持：

```text
Python 程序继续跑
Docker 继续跑
Modbus Server 继续跑
SSH 继续跑
网络继续工作
```

这是作为服务器非常理想的状态。

---

# 16. 锁屏也不是 Suspend

锁屏的主要作用是：

```text
本地 GUI 需要重新认证
```

它不意味着：

```text
CPU 睡眠
```

所以通常：

```text
锁屏
+
SSH
```

完全可以共存。

---

# 17. Suspend 到底发生了什么

Suspend 常被称为：

```text
Suspend to RAM
```

可以粗略理解成：

```text
运行中的程序状态
       ↓
仍留在 RAM
       ↓
CPU 和大量设备进入低功耗
       ↓
RAM 维持必要供电
```

恢复时：

```text
唤醒事件
   ↓
硬件恢复
   ↓
Linux 内核恢复
   ↓
进程继续运行
```

所以 suspend 并不是正常关机。

---

# 18. 为什么 Suspend 后 SSH 会断

SSH 依赖：

```text
CPU
网络协议栈
网卡
TCP 连接
sshd
```

而 suspend 后：

```text
CPU 不再正常调度
网卡通常进入低功耗
网络连接停止
```

因此：

```text
SSH TCP connection
       ↓
无法继续
       ↓
客户端最终发现连接断开
```

---

# 19. Hibernate 是什么

Hibernate：

```text
休眠到磁盘
```

核心思想：

```text
RAM 中状态
   ↓
写入磁盘 / swap
   ↓
机器几乎完全断电
```

再次启动：

```text
读取磁盘中的休眠镜像
   ↓
恢复原来的系统状态
```

所以：

```text
Hibernate ≠ Suspend
```

区别是：

```text
Suspend
状态主要保存在 RAM
耗少量电

Hibernate
状态写磁盘
基本可以完全断电
```

---

# 20. systemd 中和睡眠有关的 target

常见包括：

```text
sleep.target
suspend.target
hibernate.target
hybrid-sleep.target
```

还可能涉及：

```text
suspend-then-hibernate
```

这些都是 systemd 电源状态管理体系的一部分。

---

# 21. 为什么不建议你一上来就 mask 所有 sleep target

有一种“非常彻底”的方法：

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

`mask` 的概念可以粗略理解为：

```text
禁止这个 unit 被正常启动
```

这样：

```text
合盖请求 suspend
        ↓
失败

桌面请求 suspend
        ↓
失败

手动 systemctl suspend
        ↓
也可能失败
```

对于真正的服务器可能有意义。

但对于你的笔记本开发机，我更建议：

```text
不 mask
```

原因：

```text
你只是希望：
合盖时继续运行

并不是：
永远不允许机器睡眠
```

保留手动 suspend 会更加灵活。

---

# 22. 如果真的 mask 了，怎么恢复

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

然后再根据需要重新测试。

---

# 23. 回答你的问题：如果设置合盖不挂起，是不是以后只能关机？

不是。

这是我们对话中最重要的澄清之一。

如果你只配置：

```ini
HandleLidSwitch=ignore
```

那么：

```text
合盖
 ↓
不自动 suspend
```

但是你仍然可以：

```bash
systemctl suspend
```

也仍然可以：

```bash
sudo reboot
```

以及：

```bash
sudo poweroff
```

所以：

```text
合盖            → 系统继续运行
手动 suspend     → 可以
重启            → 可以
关机            → 可以
```

只有当你又执行了：

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

才相当于进一步把系统睡眠机制封掉。

---

# 24. 最适合你的服务器模式

建议最终状态：

```text
                   Ubuntu 笔记本
                         │
          ┌──────────────┼──────────────┐
          │              │              │
        屏幕           网络            systemd
          │              │              │
       可以熄灭       Wi-Fi/网线      ssh.service
          │              │              │
          └──────────────┴───────┬──────┘
                                 │
                              SSH 登录
                                 │
                           另一台电脑
```

电源策略：

```text
合盖                  → ignore
自动空闲 suspend       → off
屏幕自动关闭           → 可以
锁屏                  → 可以
手动 suspend           → 可以
shutdown              → 可以
```

---

# 25. 推荐配置步骤

## 步骤 1：确认 SSH

```bash
systemctl status ssh
```

没有就安装：

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

---

## 步骤 2：配置合盖不挂起

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/10-ignore-lid.conf
```

写：

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

---

## 步骤 3：关闭桌面自动 Suspend

Ubuntu Desktop：

```text
Settings
→ Power
→ Automatic Suspend
→ Off
```

尤其是：

```text
Plugged In
```

建议关闭。

如果你还需要电池模式独立策略，可以按实际使用方式设置。

---

## 步骤 4：重启

```bash
sudo reboot
```

---

## 步骤 5：查看 IP

```bash
hostname -I
```

---

## 步骤 6：从另一台机器 SSH

```bash
ssh 用户名@IP
```

例如：

```bash
ssh nvidia@192.168.1.105
```

---

## 步骤 7：真正测试“合盖”

测试方法：

```text
1. Ubuntu 开机
2. SSH 登录成功
3. 合上笔记本盖子
4. 等几十秒
5. 再开一个 SSH 终端
6. 重新连接
```

如果仍然成功：

```text
Lid Close
   ↓
没有触发 suspend
   ↓
系统继续运行
```

---

# 26. 工程师排查：怎么确认机器是不是发生过 Suspend

可以看日志：

```bash
journalctl -b | grep -i suspend
```

也可以扩大范围：

```bash
journalctl -b | grep -Ei 'suspend|sleep|lid'
```

如果发生过 suspend，可能看到类似：

```text
Suspending system...
```

以及恢复后的相关日志。

---

# 27. 怎么观察 Lid 事件

可以查看系统日志：

```bash
journalctl -f
```

然后：

```text
打开盖子
关闭盖子
```

观察是否出现 lid 相关消息。

具体日志内容会因硬件、Ubuntu 和 systemd 版本不同而不同。

---

# 28. 查看 systemd-logind 最终配置

因为 systemd 配置可能来自：

```text
/usr/lib/...
/etc/...
drop-in
```

所以工程实践中不要只看一个文件。

可以使用：

```bash
systemd-analyze cat-config systemd/logind.conf
```

这样能帮助你理解：

```text
默认配置
+
管理员配置
+
drop-in
=
最终有效配置
```

---

# 29. 查看当前有哪些程序在阻止或申请睡眠

一个很好用的命令：

```bash
systemd-inhibit --list
```

它可以显示：

```text
哪个程序
在阻止什么动作
为什么阻止
```

例如某些桌面组件、更新程序、媒体播放等可能持有 inhibitor lock。

这是理解：

```text
“为什么我明明设置了 suspend，却没睡”
```

或：

```text
“谁在参与电源管理”
```

时非常有价值的工具。

---

# 30. 查看内核支持哪些电源状态

可以：

```bash
cat /sys/power/state
```

可能出现：

```text
freeze mem disk
```

大致对应：

```text
freeze
mem
disk
```

代表内核支持的不同睡眠 / 休眠状态。

还可以：

```bash
cat /sys/power/mem_sleep
```

在支持的设备上可能看到：

```text
[s2idle] deep
```

或者：

```text
s2idle [deep]
```

中括号通常表示当前模式。

---

# 31. s2idle 和 deep 是什么

现代笔记本中 suspend 还有更底层的区别。

## s2idle

更偏软件层：

```text
CPU / 设备尽量进入空闲
```

通常：

```text
唤醒快
兼容性好
但耗电可能比 deep 高
```

---

## deep

传统意义上更深的 suspend：

```text
更深的硬件低功耗状态
```

通常耗电更低，但具体是否支持取决于：

```text
BIOS / UEFI
主板
Linux 内核
硬件驱动
```

这属于更底层的 Linux 电源管理知识。

---

# 32. GNOME 和 systemd-logind 的关系

Ubuntu Desktop 通常还有：

```text
GNOME Shell
GNOME Settings Daemon
```

参与桌面电源管理。

所以现实系统并不是简单的：

```text
logind.conf
决定所有事情
```

而可能是：

```text
硬件事件
   ↓
Linux 内核
   ↓
systemd-logind
   ↕
GNOME 电源管理
   ↓
最终决定是否 suspend
```

桌面环境还可能使用：

```text
inhibitor lock
```

来暂时接管或阻止某些电源动作。

因此工程排查时常用：

```bash
systemd-inhibit --list
```

---

# 33. 典型案例：你的实际场景

你的目标类似：

```text
Ubuntu / Jetson
放在实验室
   ↓
接电
接局域网
   ↓
合上屏幕
   ↓
持续运行视觉程序 / 服务
   ↓
你从 Windows SSH
```

理想配置：

```text
Ubuntu
├── ssh.service          开机启动
├── vision.service       如果未来做成 systemd 服务
├── 网络                 始终连接
├── Lid Close            ignore
├── Automatic Suspend    off
└── Display Blank        可以打开
```

此时：

```text
显示器不用亮
桌面甚至不用一直操作
```

系统仍然可以像服务器一样工作。

---

# 34. SSH 服务和“后台程序”是两个问题

要特别区分：

```text
SSH 能不能登录
```

和：

```text
你启动的程序在 SSH 断开后是否继续
```

不是同一个问题。

例如你 SSH 后直接执行：

```bash
python3 vision_gateway.py
```

然后关闭 SSH 窗口，有些程序可能收到会话结束信号而退出。

这和“合盖 suspend”是另一类问题。

真正长期服务建议逐步学习：

```text
systemd service
tmux
screen
nohup
Docker
```

其中生产环境更推荐：

```text
systemd service
```

例如：

```text
vision-gateway.service
```

这样：

```text
Ubuntu 启动
    ↓
systemd
    ↓
vision-gateway.service
    ↓
Python 程序自动启动
```

它就真正具有“服务器服务”的味道了。

---

# 35. 为什么 systemd service 比 SSH 里手动跑程序更可靠

SSH 手动启动：

```text
SSH
 ↓
shell
 ↓
python3 app.py
```

程序生命周期往往和 shell / session 有一定关系。

systemd service：

```text
systemd PID 1
   ↓
管理你的服务
   ↓
启动
停止
重启
日志
故障恢复
开机自启
```

这更适合：

```text
视觉网关
Modbus Server
TCP Server
摄像头服务
ROS 节点
后台采集程序
```

---

# 36. 服务器机器为什么可以完全没有显示器

Linux 的核心运行并不需要 GUI。

服务器可以是：

```text
Linux Kernel
   ↓
systemd
   ↓
network
   ↓
sshd
   ↓
services
```

完全可以没有：

```text
显示器
GNOME
鼠标
键盘
```

这就是：

```text
Headless Server
无头服务器
```

所以你把 Ubuntu 笔记本合盖以后用 SSH，本质上已经是在向“无头 Linux 服务器”模式靠近。

---

# 37. 网络方面还有一个实际问题：Wi-Fi 省电

即使没有 suspend，某些设备的 Wi-Fi 电源管理也可能影响长期稳定性。

可以查看：

```bash
iw dev
```

以及 NetworkManager 状态等。

服务器场景最好：

```text
有线 Ethernet
```

原因：

```text
稳定
延迟低
不容易因为无线省电或信号变化掉线
```

如果必须 Wi-Fi，也完全可以用，但要多关注：

```text
Wi-Fi Power Save
AP 漫游
DHCP IP 变化
```

---

# 38. IP 地址最好固定

如果机器作为服务站，今天：

```text
192.168.1.105
```

明天 DHCP 可能变成：

```text
192.168.1.113
```

那么原 SSH 地址就失效。

常见解决方式：

```text
路由器 DHCP Reservation
```

或者：

```text
Ubuntu 设置静态 IP
```

对初学者而言，更推荐：

```text
路由器 DHCP 地址保留
```

这样机器仍使用 DHCP，但路由器长期分配同一个 IP。

---

# 39. 防火墙也要知道

如果 Ubuntu 开启 UFW：

```bash
sudo ufw status
```

SSH 需要允许：

```bash
sudo ufw allow OpenSSH
```

或者：

```bash
sudo ufw allow 22/tcp
```

然后：

```bash
sudo ufw status
```

---

# 40. 服务器模式下建议使用 SSH Key

密码登录：

```text
客户端
 ↓
输入用户名 + 密码
```

SSH Key：

```text
客户端私钥
    ↓
服务器公钥
    ↓
非对称认证
```

通常更安全，也更方便自动化。

后续可以学习：

```bash
ssh-keygen
ssh-copy-id
```

---

# 41. 合盖运行时还要考虑散热

这是非常实际的一点。

一些笔记本：

```text
键盘区域
屏幕转轴
C 面
```

可能参与进风或散热。

合盖长期满载：

```text
CPU
GPU
CUDA
视觉推理
```

可能导致温度升高。

所以如果你的机器长期运行：

```text
YOLO
PyTorch
OpenCV
CUDA
视频流
```

一定检查：

```text
进风口有没有被遮挡
合盖是否影响出风
机器温度是否明显上升
```

可以使用：

```bash
sensors
```

如果未安装：

```bash
sudo apt install lm-sensors
```

部分设备也有厂商自己的温度工具。

Jetson 则经常使用：

```bash
tegrastats
```

---

# 42. 外接电源和电池问题

长期插电作为服务器时：

```text
供电稳定
```

非常重要。

但不同笔记本也可能有：

```text
Battery Conservation
Charge Limit
80% charging limit
```

如果 BIOS / 厂商工具支持长期充电保护，可以根据设备情况开启。

这不影响 Linux SSH 原理，但属于长期运行设备维护的一部分。

---

# 43. 正常关机仍然很重要

当你真的不需要机器继续运行：

```bash
sudo poweroff
```

或者：

```bash
sudo shutdown -h now
```

重启：

```bash
sudo reboot
```

相比直接拔电源：

```text
正常关机
   ↓
停止服务
同步文件系统
卸载文件系统
   ↓
再断电
```

更加安全。

---

# 44. 突然断电和 Suspend 完全不同

Suspend：

```text
有计划的电源状态切换
```

突然断电：

```text
CPU 立刻失去供电
```

可能导致：

```text
缓存未写盘
文件损坏
数据库状态不一致
日志丢失
SD 卡 / 文件系统损坏
```

因此服务器更应该使用：

```text
稳定电源
正常 shutdown
```

必要时可以考虑 UPS。

---

# 45. 一个完整的状态模型

把 Ubuntu 的状态理解成下面这样会非常清楚：

```text
                         ┌──────────────┐
                         │   Running    │
                         └──────┬───────┘
                                │
             ┌──────────────────┼───────────────────┐
             │                  │                   │
        Screen Blank          Lock             Lid Close
             │                  │                   │
             │                  │             HandleLidSwitch
             │                  │                   │
             └──────→ 仍是 Running ←──── ignore ──┘
                                │
                                │ systemctl suspend
                                ↓
                         ┌──────────────┐
                         │   Suspend    │
                         └──────┬───────┘
                                │ wake
                                ↓
                            Running
```

而：

```text
systemctl poweroff
       ↓
Shutdown
       ↓
Powered Off
```

是另一条路径。

---

# 46. 你当前最推荐的一套命令

## SSH

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

检查：

```bash
systemctl status ssh
sudo ss -lntp | grep :22
```

---

## 合盖不挂起

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/10-ignore-lid.conf
```

内容：

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

然后：

```bash
sudo reboot
```

---

## 查看 IP

```bash
hostname -I
```

---

## SSH

```bash
ssh 用户名@IP
```

---

# 47. 不建议当前执行的命令

暂时不建议直接：

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

除非你的需求明确变成：

> “这台机器永远作为服务器，不允许任何用户、桌面组件或程序把它 suspend。”

否则保留：

```bash
systemctl suspend
```

作为手动功能更合理。

---

# 48. 最终推荐策略

你的场景可以总结为：

```text
合盖
 ↓
只关闭显示 / 物理盖子
 ↓
Ubuntu Running
 ↓
Network Running
 ↓
sshd Running
 ↓
应用服务 Running
 ↓
远程 SSH
```

配置目标：

```text
HandleLidSwitch               = ignore
HandleLidSwitchExternalPower  = ignore
HandleLidSwitchDocked         = ignore

Automatic Suspend             = off

Display Blank                 = 可以开启
Lock Screen                   = 可以开启

ssh.service                   = enabled
```

---

# 49. 一句话记忆

> **合盖只是一个硬件事件，是否睡眠是软件策略；屏幕熄灭不等于系统挂起，系统不挂起就可以继续运行网络、SSH 和后台服务。**

---

# 50. 后续学习路线

学完这部分以后，建议按这个顺序继续：

```text
① systemd 基础
   ↓
② unit / service / target
   ↓
③ sshd
   ↓
④ Linux 进程与 session
   ↓
⑤ systemd service
   ↓
⑥ journalctl
   ↓
⑦ NetworkManager
   ↓
⑧ IP / TCP / 端口
   ↓
⑨ 防火墙
   ↓
⑩ 无头服务器运维
```

尤其是：

```text
systemd service
```

对你以后把：

```text
vision_gateway.py
Modbus Server
摄像头服务
视觉推理程序
```

真正做成“设备上电自动运行的后台服务”非常重要。

---

## 最后的工程师视角

你现在问的其实已经不只是：

```text
Ubuntu 怎么合盖不断网？
```

而是在接触 Linux 的一个完整工程链路：

```text
硬件事件
 ↓
ACPI
 ↓
Linux Kernel
 ↓
systemd-logind
 ↓
电源策略
 ↓
systemd sleep target
 ↓
进程调度 / 网络状态
 ↓
sshd
 ↓
远程服务
```

理解这个链路以后，再遇到：

```text
为什么 SSH 突然断了？
为什么机器自己睡了？
为什么合盖之后程序停了？
为什么屏幕黑了但程序还在跑？
为什么 systemctl suspend 不工作？
谁阻止了系统休眠？
```

你就不再是靠“试命令”解决，而是可以从系统架构上定位问题。
