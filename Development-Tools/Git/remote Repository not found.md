```
> git push origin main:main
'https://github.com/WuyangZhang/Study-Nnotes.git/'
```



### 1️⃣ GitHub **早就禁止了 HTTPS + 密码**

从 **2021 年 8 月**开始，GitHub 明确禁止：

> ❌ `username + GitHub 登录密码`
> ✅ 只能用：

- **HTTPS + Personal Access Token（PAT）**
- **SSH key**

你最开始用的是：

```bash
git push origin main
```

Git 发现你的 `origin` 是 **https://github.com/...**，
于是它问你：

```text
Username for 'https://github.com':
```

但如果你：

- 输入了 GitHub 登录密码
- 或系统里缓存了旧密码

GitHub 会直接拒绝，并返回：

```text
Repository not found.
Authentication failed
```

👉 **注意：这不是仓库不存在，而是 GitHub 在“装作不存在”**
（安全设计，防止暴露仓库是否存在）

------

### 2️⃣ HTTPS 的认证是“一次一次的”，非常容易出问题

HTTPS 模式下：

- Git 需要：
  - 用户名
  - PAT（当作密码）
- 凭据可能：
  - 缓存在系统里
  - 过期
  - 被换过 token
  - 被别的仓库覆盖

你前面出现的典型症状是：

- 一会儿 `Repository not found`
- 一会儿 `Authentication failed`
- 一会儿又让你重新输用户名

👉 **这是 HTTPS 模式最常见的混乱状态**

------

### 3️⃣ SSH 为什么一下子就“好了”？

因为 **SSH 的认证模型完全不同**。

SSH 的逻辑是：

> **“我不问你是谁，我只验证你是不是持有这把钥匙的人”**

流程是：

- 你本地有 **私钥**（`id_ed25519`）
- GitHub 保存你的 **公钥**
- 推送时：
  - GitHub 发一个挑战
  - 你用私钥签名
  - GitHub 用公钥验证

✔ 不需要用户名
✔ 不需要密码
✔ 不需要 token
✔ 不会过期

所以一旦配置好：

> **SSH = 稳定、无感、工程级方案**

------

# “因果链”复盘

- `origin` 是 HTTPS
- 本机没有有效的 GitHub PAT
- 或缓存了旧凭据

### 于是你看到：

```text
Repository not found.
fatal: Authentication failed
```

（并不是仓库真的不存在）

------

### 你后来做的关键转折

```bash
ssh-keygen -t ed25519
```

这一步做了三件事：

1. 生成本地身份（私钥）
2. 把公钥交给 GitHub
3. 改用 SSH 通道

然后：

```bash
git remote set-url origin git@github.com:Wuyn-Zhng/Study-Nnotes.git
```

从此以后：

- Git **不再走 HTTPS**
- GitHub **不再问你要密码**
- 认证完全靠密钥

👉 所以“一下子就好了”

------

# 完整正确流程总结

## ✅ 标准 GitHub SSH 方案（推荐长期使用）

### Step 1：生成 SSH key（一次性）

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

总结：一路回车即可。

***

这里直接按 **Enter**

```
Enter file in which to save the key (/home/zhangwuyang/.ssh/id_ed25519):
```

👉 **什么都别输，直接回车**
 这表示使用默认路径：

```
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

接下来你会看到两个提示

1️⃣ 是否设置 passphrase（密码）

```
Enter passphrase (empty for no passphrase):
```

- 如果这是你自己的电脑（个人开发机）
   👉 **直接回车（不设）**，省事
- 如果是公司服务器 / 很多人能接触
   👉 可以设一个（但你之后每次用都要输）

**建议你现在：直接回车两次（不设）**

第二步：确认 key 已生成

成功后你会看到类似：

```
Your identification has been saved in /home/zhangwuyang/.ssh/id_ed25519
Your public key has been saved in /home/zhangwuyang/.ssh/id_ed25519.pub
```

如果看到这个，说明 **key 已经在你本机了**。

------

### Step 2：把公钥加到 GitHub

```bash
cat ~/.ssh/id_ed25519.pub
```

会看到一行以 `ssh-ed25519` 开头的长字符串

GitHub：

```
Settings → SSH and GPG keys → New SSH key
```

在 GitHub 上操作：

1. 打开 GitHub → **Settings**
2. 左侧 **SSH and GPG keys**
3. 点击 **New SSH key**
4. Title：随便，比如 `zhangwuyang-linux`
5. Key：**粘贴刚才那一整行**
6. Save

------

### Step 3：测试连接

```bash
ssh -T git@github.com
```

第一次会问：

```
Are you sure you want to continue connecting (yes/no)?

```

 输入 `yes` 回车

看到：

```
Hi <username>! You've successfully authenticated.
```

说明通了。

------

### Step 4：把仓库 remote 从 HTTPS 改成 SSH

```
git remote set-url origin git@github.com:用户名/仓库名.git
```

***

在你的仓库目录里执行：

```
git remote set-url origin git@github.com:Wuyang-Zhang/Study-Nnotes.git
```

确认一下：

```
git remote -v
```

应该看到：

```
origin  git@github.com:Wuyang-Zhang/Study-Nnotes.git (fetch)
origin  git@github.com:Wuyang-Zhang/Study-Nnotes.git (push)
```

------

### Step 5：正常推送

```bash
git push -u origin main
```

以后 **再也不会被问用户名/密码/token**。

------

# 什么时候不用 SSH，用 HTTPS？

只有两种情况：

1. **临时机器 / 公共机器**
2. **公司强制只允许 HTTPS**

否则：

> 💡 **个人开发 + 工程项目 = SSH 是唯一推荐解**

