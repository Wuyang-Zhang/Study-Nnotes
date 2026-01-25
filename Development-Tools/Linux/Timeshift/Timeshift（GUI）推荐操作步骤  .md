

# Timeshift 详细学习与实操文档  
## —— Ubuntu 系统快照、回退原理与命令行指南（初学者到工程级）

> 适用场景：
> - Ubuntu 20.04 → 22.04 升级前的系统保护
> - 显卡驱动 / 内核 / ROS / CUDA 等高风险操作前
> - 系统异常后的快速回滚

---

## 0. 为什么我要用 Timeshift？

在 Linux 里：

- **系统升级 ≠ 可逆操作**
- Ubuntu 官方 **不支持发行版降级**
- 一旦升级失败，常见结局是：
  - 无法启动
  - 软件环境被破坏
  - 只能重装系统

👉 **Timeshift 的作用**：  
> 在你做“系统级操作”之前，创建一个**系统状态快照**，  
> 出问题时，可以把系统恢复到那个时间点。

你可以把它理解为：

- Windows 的「系统还原」
- macOS 的「时间机器（只保系统）」
- 服务器上的「系统回滚点」

---

## 1. Timeshift 是什么？它做什么 / 不做什么

### 1.1 Timeshift 做什么（核心能力）

Timeshift 主要保护的是 **系统目录**：

- `/usr`：已安装的软件、库
- `/etc`：系统配置
- `/var`：服务状态、缓存
- `/boot`：内核、引导文件
- `/lib`、`/lib64` 等

👉 **恢复的是“系统状态”**，而不是某几个文件。

---

### 1.2 Timeshift 不做什么（非常重要）

❌ Timeshift **不是个人数据备份工具**

- 它 **不适合** 用来备份：
  - 项目代码
  - 数据集
  - 文档 / 图片 / 视频
- `/home` 建议：
  - 用 git
  - rsync
  - 云盘 / 外接硬盘
  - 单独打包

一句工程总结：

> **Timeshift = 系统保险  
> 个人数据 = 你要自己再做一套备份**

---

## 2. Timeshift 的两种模式：RSYNC vs BTRFS

### 2.1 RSYNC 模式（你这次用的，也是推荐）

- 适用于 **ext4（Ubuntu 默认）**
- 原理：
  - 使用 `rsync`
  - 利用 hard link 做“伪增量”
- 特点：
  - 第一次快照占空间较大
  - 后续快照增量为主
  - 稳定、通用、好恢复

👉 **大多数 Ubuntu 用户都应该选 RSYNC**

---

### 2.2 BTRFS 模式（仅限特定系统）

- 前提：
  - 系统本身就是 BTRFS
  - 子卷布局符合要求
- 优点：
  - 快
  - 占空间更少
- 缺点：
  - 对新手不友好
  - 配错容易炸

👉 你是 ext4，**不用考虑它**。

---

## 3. 为什么我一生成快照，磁盘空间就少了很多？

你遇到的现象：

- 系统盘 50GB
- 原剩余 28GB
- 创建一次快照后 → 剩余 5.8GB

### 3.1 这是错误吗？
❌ 不是错误  
✅ 是 **正常且说明快照真的生成成功了**

### 3.2 原因
RSYNC 模式下：

- 第一次快照 ≈ 复制当前系统
- `/usr`、`/lib` 等体积很大
- 所以空间下降明显

### 3.3 为什么这会影响系统升级？
Ubuntu 发行版升级需要大量临时空间：

- 新包下载
- 解包
- 缓冲
- 回滚信息

👉 **升级前建议根分区至少空 20GB**

---

## 4. Timeshift 的目录结构是怎么回事？

你在文件管理器看到类似：

/run/timeshift/backup/timeshift/snapshots/

```
### 4.1 `/run` 是什么？
- Linux 的运行时目录
- 系统启动后动态生成
- Timeshift 会把“快照存储设备”挂载到这里

👉 你看到的是 **映射路径**，不是原始物理位置。

---

## 5. 为什么不能直接剪切 snapshots 到别的硬盘？

你问过一个关键问题：

> 我能不能直接把 snapshots 剪切到别的盘？

### 5.1 结论
❌ **不建议这样做**

### 5.2 原因（工程级）

1. `/run` 是运行时挂载点  
2. Timeshift 有自己的快照索引与设备记录  
3. 手动移动会导致：
   - 快照“失联”
   - Timeshift 识别失败
   - 恢复时报错

👉 **正确做法**：
- 在 Timeshift 设置里切换 Location
- 删除旧快照
- 在新位置重新创建

---

## 6. 为什么快照里有 `localhost`？

你在 Browse 里看到：
```

快照日期/
└── localhost/
├── usr/
├── etc/
├── boot/
├── var/
└── home/username/

```
### 6.1 `localhost` 是什么？
- Timeshift 用来表示“这台机器”的命名层
- 即使只有一台电脑，也会这样组织

👉 **完全正常**

---

### 6.2 判断“能不能回退”的关键标准

不看 `/home`，只看有没有：

- `localhost/usr`
- `localhost/etc`
- `localhost/boot`

👉 这三者在 = **完整系统快照**

---

## 7. 我怎么确定这个快照以后一定能回退？

这是你问的最核心的问题。

### 7.1 验证 1：Timeshift 能识别快照
```bash
sudo timeshift --list
```

应当看到：

- 快照正常列出
- 无 missing / invalid

------

### 7.2 验证 2：快照内容完整

在 GUI 的 Browse 里确认存在：

- `localhost/usr`
- `localhost/etc`
- `localhost/boot`

------

### 7.3 验证 3：快照所在的盘“将来可用”

- home 独立分区 → 最稳
- 外接硬盘 → 恢复时必须插着

```bash
lsblk
df -h
```

------

### 7.4 终极验证（可选）

- 在 Timeshift 里点 Restore
- 一路 Next
- 到最后一步 **不要确认**
- 能走到最后 = 恢复链路 OK

------

## 8. 常用 Timeshift 命令（你应该掌握的）

### 8.1 查看快照列表

```bash
sudo timeshift --list
```

------

### 8.2 创建快照

```bash
sudo timeshift --create \
  --comments "Before upgrade to Ubuntu 22.04" \
  --tags D
```

------

### 8.3 删除快照

```bash
sudo timeshift --delete --snapshot '2026-01-25_15-40-Upgrade'
```

------

### 8.4 恢复快照（交互式）

```bash
sudo timeshift --restore
```

------

### 8.5 查看帮助

```bash
timeshift --help
man timeshift
```

------

## 9. 官方 / 权威学习资料（推荐）

- Timeshift 项目主页
  https://github.com/teejee2008/timeshift
- Timeshift Wiki（恢复流程必读）
  https://github.com/teejee2008/timeshift/wiki
- Timeshift man page（命令行最权威）
  https://man.archlinux.org/man/timeshift.1.en
- Linux Mint 官方 Timeshift 说明（通俗）
  https://linuxmint-installation-guide.readthedocs.io/en/latest/timeshift.html
- RSYNC vs BTRFS 原理对比
  https://askubuntu.com/questions/1143954

------

## 10. 升级 Ubuntu 前的最终检查清单

-  `df -h /` ≥ 20GB
-  `sudo timeshift --list` 正常
-  快照不在系统盘
-  知道：升级失败只能靠 Timeshift 或重装

------

## 结语

Timeshift 不是“玄学工具”，
而是一个 **工程上可验证、可推理、可恢复的系统保护机制**。



