### **若仓库已迁移或重命名**

找到仓库的新地址，使用 `git remote set-url origin <新仓库地址>` 命令更新本地仓库的远程仓库地址

比如：

```
git remote set-url origin https://github.com/Wuyang-Zhang/lanedetect-decision.git
```

### **查看本地分支**

使用 `git branch` 命令。它会列出本地所有的分支，并且当前所在分支会以高亮（通常是绿色）并且在前面有 `*` 号标记的方式来显示

```
$ git branch
* jetson
  main

```

### 更改远程分支的名称

重命名本地分支

确保你在本地当前分支是你要重命名的分支

```
git checkout <old-branch-name>
```

```
$ git checkout x86win
Already on 'x86win'
Your branch is ahead of 'lanedetect-decision/jetson' by 1 commit.
  (use "git push" to publish your local commits)
```

使用以下命令重命名本地分支

```
git branch -m <new-branch-name>
# git branch -m x86u
```

推送重命名后的分支到远程仓库

```
git push origin <new-branch-name>
# git push origin  x86u
```

删除远程的旧分支名称

```
git push origin --delete <old-branch-name>
# git push origin --delete x86win
```

### 删除远程 `main`分支

- 切换到 `main`分支

  git checkout main

- 删除远程 `main`分支

  git push origin --delete main

  如果上述步骤仍然失败，可能是因为远程仓库的设置不允许删除默认分支。这种情况下，你可能需要通过GitHub的Web界面来更改默认分支：

1. 登录到你的GitHub账户。
2. 进入对应的仓库。
3. 点击“Settings”（设置）选项。
4. 在左侧菜单中找到“Branches”（分支）选项。
5. 在“Default branch”（默认分支）下拉菜单中选择另一个分支（如 `jetson`分支）作为新的默认分支。
6. 保存更改后，再次尝试删除 `main`分支。

   git push origin --delete main

- 删除本地 `main`分支（可选）

  如果你已经成功删除了远程 `main`分支，并且不再需要本地的 `main`分支，可以使用以下命令删除本地分支：

```
git branch -d main
```

### 创建新分支

要创建新分支，可以使用以下命令

```bash
git branch <new-branch-name>
# git branch arrch64jetson
```

切换到新分支

```
git checkout <new-branch-name>
git checkout arrch64jetson
```

或者，可以使用以下命令一步创建并切换到新分支：

```
git checkout -b <new-branch-name>
git checkout -b arrch64jetson
```

推送新分支到远程仓库

```
git push -u origin <new-branch-name>
# git push -u origin arrch64jetson
```

`-u`选项用于建立本地分支与远程分支的跟踪关系

检查远程分支

要查看远程仓库是否已经成功创建新分支，可以使用以下命令

```
git branch -r
```

### 创建一个新分支并将项目文件添加到该分支

首先要先下载其中的一个分支在远程仓库中，才能在这里面切换分支

步骤 1：创建并切换到新分支

在本地仓库中创建并切换到一个新的分支：

```bash
git checkout -b new-branch-name
```

步骤 2：添加项目文件到工作目录

将项目文件添加到工作目录中：

```bash
# 如果项目文件还没有添加到工作目录
git add .
```

步骤 3：提交更改

将更改提交到新分支：

```bash
git commit -m "Add project files to new branch"
```

步骤 4：将新分支推送到远程仓库

将新分支推送到远程仓库：

```bash
git push origin new-branch-name
```
