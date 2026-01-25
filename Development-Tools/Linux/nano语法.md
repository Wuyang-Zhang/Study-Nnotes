**nano 是一个终端里的“傻瓜式”文本编辑器**
👉 适合：改配置文件、临时编辑、服务器/ROS/Linux 环境
👉 不适合：大型工程、复杂代码（那是 vim / VS Code 的地盘）

------

## 1️⃣ 启动与打开文件

```bash
nano 文件名
```

常见用法：

```bash
nano test.txt
nano ~/.bashrc
sudo nano /etc/apt/sources.list
```

📌 没有文件就创建，有就打开

------

## 2️⃣ 界面怎么看？（很重要）

nano 底部会显示类似：

```
^G Help  ^O Write Out  ^W Where Is  ^K Cut  ^X Exit
```

### 记住这个规则：

- `^` 表示 **Ctrl**
- `^X` = `Ctrl + X`

------

## 3️⃣ 最常用快捷键（核心 10 个）

### 🔹 保存 / 退出

| 操作       | 快捷键                         |
| ---------- | ------------------------------ |
| 保存       | `Ctrl + O` → 回车              |
| 退出       | `Ctrl + X`                     |
| 保存并退出 | `Ctrl + O` → 回车 → `Ctrl + X` |

------

### 🔹 编辑

| 操作     | 快捷键                                                       |
| -------- | ------------------------------------------------------------ |
| 开始选   | Ctrl + ^                                                     |
| 全选     | Ctrl + ^ → Alt + /     ； Ctrl + ^  ，PageDown / ↓ 一直拉到末尾 |
| 剪切     | Ctrl + K                                                     |
| 粘贴     | `Ctrl + U`                                                   |
| 删除字符 | `Backspace / Delete`                                         |
| 撤销     | `Alt + U`                                                    |
| 重做     | `Alt + E`                                                    |

nano 没有独立的“Delete Selection”键**删除选中内容 = 剪切（Cut）**'Ctrl + K'选中的内容会被**删除**，同时被放进 nano 的“剪贴缓冲区”

------

### 🔹 查找 / 跳转

| 操作       | 快捷键     |
| ---------- | ---------- |
| 查找       | `Ctrl + W` |
| 查找下一个 | `Alt + W`  |
| 跳到指定行 | `Ctrl + _` |

------

## 4️⃣ 选择 & 批量操作（很多人不会）

### 选中一段文本

```text
Ctrl + ^
```

（有的终端是 `Ctrl + Shift + 6`）

然后：

- `Ctrl + K` → 剪切选中内容
- `Ctrl + U` → 粘贴

📌 这是 nano 里“块操作”的方式

------

## 5️⃣ nano 在 Linux / ROS 场景中的典型用途

你以后会经常用在这些地方 👇

### 🔹 编辑环境变量

```bash
nano ~/.bashrc
nano ~/.profile
```

### 🔹 改系统配置

```bash
sudo nano /etc/hosts
sudo nano /etc/fstab
```

### 🔹 ROS / 开发常见

```bash
nano ~/.bashrc        # source ROS
nano config.yaml
nano launch.py
```

------

## 6️⃣ 常见“新手卡死点”

### ❓ 保存不了怎么办？

👉 一定要：

```
Ctrl + O → 回车
```

### ❓ 退出不了？

👉

```
Ctrl + X
```

### ❓ 提示是否保存？

- `Y`：保存
- `N`：不保存
- `Ctrl + C`：取消

------

## 7️⃣ nano vs vim（给你一个定位）

| nano       | vim             |
| ---------- | --------------- |
| 上手快     | 学习曲线陡      |
| 类似记事本 | 模式复杂        |
| 改配置首选 | 写代码/工程首选 |

👉 **新手 / 运维 / 改配置 → nano**
👉 **长期写代码 → vim / VS Code**

------

> 

