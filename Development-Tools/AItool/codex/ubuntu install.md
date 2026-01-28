### install

Install the Codex CLI with npm.

```
npm i -g @openai/codex
```

```
zhangwuyang@zhangwuyang:~$ npm i -g @openai/codex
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
npm ERR!     /home/zhangwuyang/.npm/_logs/2026-01-28T14_08_50_860Z-debug-0.log
```



❌ 问题 1：Node.js 版本太老

```
required: node >=16
current: node v12.22.9
```

❌ 问题 2：没有全局 npm 写权限

```
EACCES: permission denied, mkdir '/usr/local/lib/node_modules'
```

👉 **这两个都必须解决**，否则你怎么装都会炸。

------

一、问题 1：Node 版本不够

你现在：

```bash
node -v
# v12.22.9
```

而 Codex CLI 要求：

```text
Node >= 16（实际上推荐 >=18）
```

⚠️ **这个不是 warning 能忍的那种**，12.x 根本跑不了。

------

二、问题 2：npm 全局目录权限错误（典型 Linux/WSL 问题）

你在做：

```bash
npm i -g @openai/codex
```

npm 想往这里写：

```text
/usr/local/lib/node_modules
```

但这个目录：

- 属于 `root`
- 你当前用户 `zhangwuyang` **没权限**

于是直接：

```
EACCES: permission denied
```

------

✅ 正确 & 强烈推荐的解决方案（一次性根治）

⭐ 方案：**用 nvm 管理 Node（强烈推荐，工程师标准做法）**

> **不要 sudo npm**
> **不要动系统 Node**
> **用 nvm**

------

三、一步一步来（你照抄就行）

① 安装 nvm（Node Version Manager）

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

安装完成后 **一定要**：

```bash
source ~/.bashrc
```

确认 nvm 可用：

```bash
nvm --version
```

------

② 用 nvm 安装新 Node（推荐 18 或 20）

```bash
nvm install 18
nvm use 18
nvm alias default 18
```

检查：

```bash
node -v
npm -v
```

你应该看到类似：

```
node v18.x.x
npm 9.x / 10.x
```

✅ **这一步同时解决了：**

- Node 版本问题
- npm 全局权限问题（nvm 的 node 在你 home 目录）

------

③ 再装 Codex（这次一定能成）

```bash
npm install -g @openai/codex
```

验证：

```bash
codex --version
```

如果能输出版本号，说明 **已经完全 OK** 🎉

------

四、⚠️ 不要用的“歪路”

❌ 不推荐方案 1（但你可能会想到）

```bash
sudo npm i -g @openai/codex
```

**为什么不行？**

- 会污染系统 Node
- 以后 npm / node 版本会乱
- Cursor / WSL / ROS / Python 共存会很痛苦

------

❌ 不推荐方案 2：升级系统自带 node

```bash
apt install nodejs
```

👉 Ubuntu 仓库里的 node **又老又慢**，迟早还得推翻。

***

👉 **nvm 是必备基础设施，不是可选项**

你今天把这个 nvm 搞定，
后面 **Codex / Cursor Agent / Claude Code / 各种 CLI**
都会非常顺。

### Run

Run Codex in a terminal. It can inspect your repository, edit files, and run commands.

```bash
codex
```

The first time you run Codex, you'll be prompted to sign in. Authenticate with your ChatGPT account or an API key.

See the [pricing page](https://developers.openai.com/codex/pricing) if you're not sure which plans include Codex access.

### Upgrade

New versions of the Codex CLI are released regularly. See the [changelog](https://developers.openai.com/codex/changelog) for release notes. To upgrade with npm, run:

```bash
npm i -g @openai/codex@latest
```

