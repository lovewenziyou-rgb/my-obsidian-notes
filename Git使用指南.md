---
tags:
  - 使用指南
  - git
  - obsidian
created: 2026-12-29
updated: 2026-12-29
---

# Git 使用指南（Obsidian 新手版）

> 配套阅读：[[DSH与Obsidian新手指南]]

## 一、Git 是什么，为什么记笔记也要用

可以把 Git 理解成笔记的**时光机 + 存档点**：

- 每次 `commit`（提交）保存一份版本；只有放进暂存区的改动才会进入这次提交。
- 以后改坏了，可以找回某个文件以前的版本。
- 可选：用 `push`（推送）把已提交的版本保存到 GitHub 等远程仓库。本地提交不会自动上传。
- 改了什么一目了然，适合和 DSH 一起打理知识库。

三个关键词：

| 名称 | 通俗理解 |
|---|---|
| 工作区 | 你现在看到的笔记文件夹 |
| 暂存区 | 准备放进这次快照的改动 |
| 提交（commit） | 一份保存在 Git 历史中的版本，带说明文字 |

## 二、当前库的状态：iCloud Drive 里的「我的脑库」

2026-12-29 核对结果：

- 当前库是 `C:\Users\莫思文\iCloudDrive\iCloud~md~obsidian\我的脑库`，不是旧教程里的 D: 盘库。
- 当前 PowerShell 找不到 `git` 命令：先在新终端运行 `git --version`；如果仍找不到，再安装 Git for Windows 或检查 PATH。
- 库根目录没找到 `.git` 和 `.gitignore`；也没找到本库的 Obsidian Git 插件文件或社区插件启用清单，不需要先装插件才能学 Git。

**推荐先在 iCloud 之外建一个本地练习文件夹**，用一篇测试笔记练习提交、查看历史，再决定要不要给正式库加 Git。iCloud 主要负责多设备同步文件，删除或覆盖也可能同步；Git 保存的是你主动提交的版本，两者不是一回事。

## 三、第一步：安装和配置 Git（只需做一次）

### 1. 安装 Git for Windows

如果新终端里 `git --version` 已经能显示版本，可以跳过安装。否则二选一：

- 打开 [Git for Windows 下载页](https://git-scm.com/download/win) 下载安装包。
- 或者在 PowerShell 里运行：`winget install --id Git.Git -e --source winget`

安装完成后，**重新打开**一个新的终端窗口，输入：

```powershell
git --version
```

能看到类似 `git version 2.x.x` 就说明装好了。

### 2. 告诉 Git 你是谁

```powershell
git config --global user.name "你的名字或昵称"
git config --global user.email "你的邮箱"
```

`--global` 会作为当前 Windows 用户的默认配置。提交会记录这里的邮箱；如果以后推送到 GitHub 又不想暴露私人邮箱，可在首次提交前改用 GitHub 提供的 `noreply` 邮箱。还可以让中文文件名正常显示：

```powershell
git config --global core.quotepath false
```

## 四、第二步：把笔记库初始化成仓库（只需做一次）

**如果只是练习，把下面路径换成 iCloud 之外的练习文件夹。** 如果决定在正式库使用 Git，先等 iCloud 同步完成，确认文件已下载到本机，再把整个库备份到 iCloud 之外。建议只在这一台 Windows 电脑上手动操作 Git，先不开插件的自动提交、拉取和推送。即使只在一台设备操作，`.git` 也位于同步目录里；如果想把 Git 历史和 iCloud 同步分开，建议在 iCloud 之外维护独立的 Git 仓库。

打开 PowerShell，进入你要初始化的文件夹，并确认显示的是目标路径：

```powershell
Set-Location -LiteralPath 'C:\Users\莫思文\iCloudDrive\iCloud~md~obsidian\我的脑库' -ErrorAction Stop
Get-Location
```

进错目录就停下。可先运行 `git rev-parse --show-toplevel` 检查：如果显示当前库路径，不用再初始化；如果显示上级路径，先查清已有仓库的范围；如果提示 `not a git repository`，再运行：

```powershell
git init -b main
```

这会创建 `.git` 文件夹，本地提交历史保存在里面，**不要删除它**。

### 建议先建一个 `.gitignore`

在刚确认的仓库根目录新建名为 `.gitignore` 的纯文本文件（不要加 `.txt`），把下列内容写进去。这个示例让 Git 不跟踪 Obsidian 的设置、窗口布局和插件数据；只影响 Git，不改变 iCloud 的同步规则。

```gitignore
# Obsidian 设置、窗口布局和插件数据
/.obsidian/

# 回收站
.trash/

# 系统临时文件
.DS_Store
Thumbs.db
desktop.ini
```

（这一步也可以直接让 DSH 帮你创建。）

## 五、第三步：第一次提交

留在刚确认的仓库根目录。下面只把 Markdown 笔记和忽略规则加入暂存区，不会顺带加入附件；今后想跟踪附件，再按文件挑选。先检查要提交的内容：

```powershell
git status --short --untracked-files=all
git add -- "*.md" .gitignore
git diff --cached
```

确认暂存内容里没有误选的资料或隐私信息，再提交：

```powershell
git commit -m "初始提交：我的 Obsidian 知识库"
git log --oneline
```

`git commit -m "说明"` 记录这次存了什么；`git log --oneline` 每行开头的一串字母数字是这次提交的编号。第一次提交成功后，不用重复初始化仓库。

## 六、日常最常用的流程

### 方式 A：在 PowerShell 里手动提交（推荐先学）

按第四节确认目录。把 `某篇笔记.md` 替换成要提交的文件名（如果在子目录，写相对于仓库根目录的路径）：

```powershell
git status
git diff                       # 查看已跟踪文件尚未暂存的改动
git add -- '某篇笔记.md'
git diff --cached              # 检查这次实际要提交的内容
```

确认无误后：

```powershell
git commit -m '整理学习笔记'
git log --oneline -10
```

**好习惯**：每次完成一小段工作就提交一次。说明写具体，例如“整理 Python 列表的两个例子”。平时不要习惯性地用 `git add -A`，它也会把符合条件的新建文件和删除纳入暂存。

### 方式 B：在 Obsidian 里点按钮（可选）

先让 PowerShell 能运行 `git`，并完成第一次手动提交。以后想少敲命令，再在当前库的 Obsidian「设置 → 第三方插件」里浏览、安装并启用 Git 插件。按 `Ctrl+P` 搜索 `Git`，查看改动后再手动提交。插件的 `Commit all changes` 会提交全部符合条件的改动，不确定范围时仍用终端逐个选文件更稳妥。

## 七、改坏了怎么恢复

> 先用测试仓库练习。正式库里，要先把当前内容另存一份，再执行会覆盖笔记的命令；覆盖也可能同步到其他设备。把示例中的 `abc1234` 换成 `git log --oneline` 查到的实际提交编号。

### 1. 想丢弃某个文件尚未暂存的改动

```powershell
git restore -- "某篇笔记.md"
```

（危险：这会用暂存区里的内容覆盖工作区中的文件，尚未暂存的修改会丢失；已经暂存的改动不受影响。）

### 2. 想查看某次提交中的旧版本（不会覆盖笔记）

```powershell
git log --oneline -- "某篇笔记.md"
git show 'abc1234:某篇笔记.md'
```

如果只需要几段文字，从终端输出复制回笔记即可。如果确认要把整篇恢复到该版本，先备份当前内容，再用 `git restore --source=abc1234 -- '某篇笔记.md'`；这会覆盖当前文件。

### 3. 已经提交了，想撤销某次提交

```powershell
git revert abc1234
```

它会生成一个新的“反向提交”，比直接删历史更安全，适合已经推到远程仓库的情况。

### 4. 想临时回到过去的快照看看

这会切换工作区里的文件。在 iCloud 正式库里只想查看旧笔记时，优先用上面的 `git show`；切换整套文件只建议在独立的练习仓库里做，先用 `git status` 确认没有未提交的改动。

```powershell
git switch --detach abc1234
# 看完后回到最新：
git switch main
```

### 新手暂时不要碰的危险命令

```text
git reset --hard
git clean -fd
git push --force
删除 .git 文件夹
```

这些命令可能永久丢掉没保存的改动。如果 DSH 建议使用，先让它解释后果，并先做备份。

## 八、备份到 GitHub（可选，先学会本地提交）

只在本机提交，不等于有一份独立备份。想把版本历史保存到 GitHub 时，再做以下操作：

1. 新建一个仓库，选择 **Private（私有）**，不要勾选自动生成 README。
2. 在第四节确认过的库目录运行 `git remote -v`。如果已经有 `origin`，先核对它是不是你想用的仓库，不要盲目覆盖。
3. 如果还没有 `origin`，复制 GitHub 私有仓库的 HTTPS 地址，替换下面的示例地址再执行：

```powershell
git remote add origin 'https://github.com/你的用户名/你的仓库名.git'
git push -u origin main
```

第一次推送如果要求登录，按提示授权即可。

之后在这台电脑上提交完，手动运行 `git push` 即可上传新提交。如果另一端确实有新提交，先确认 iCloud 同步完成、`git status` 干净，再考虑用 `git pull --ff-only`；如果 Git 提示不能快进，先停下来检查，不要强制推送。

私有仓库也不要推送密码、密钥或私人资料。Git 会保留提交历史，从最新版删掉敏感内容，不表示历史版本里也删掉了。不要在多台设备上同时对同一个 iCloud 库自动拉取、提交或推送；如果经常要在多台设备操作 Git，优先使用不受 iCloud 同步的独立克隆。

## 九、分支和冲突（进阶，可先跳过）

- `main` 是主分支，日常笔记都提交在这里就够了。
- 想练习分支，先在 iCloud 之外的测试仓库里试：

```powershell
git switch -c 尝试新结构
# 改动并提交后，回到主线：
git switch main
git merge 尝试新结构
```

- 合并时如果提示冲突，文件里可能出现这些标记：

```text
<<<<<<< HEAD
当前分支的内容
=======
另一个分支的内容
>>>>>>> 尝试新结构
```

保留想要的内容、删掉冲突标记，再逐个暂存已解决的文件。用 `git status` 确认没有尚未解决的冲突后，再提交：

```powershell
git add -- '发生冲突的笔记.md'
git status
git commit -m "解决合并冲突"
```

看不懂就取消这次合并：

```powershell
git merge --abort
```

也可以把冲突文件交给 DSH，让它解释两边内容并帮你整理。

## 十、让 DSH 帮你用 Git

可以直接用自然语言让我执行，例如：

- “看一下当前 git 状态，解释每个改动是什么，先别提交。”
- “把这次改动提交，提交说明写‘整理读书笔记’。”
- “看看最近 10 次提交，帮我总结这周改了什么。”
- “我不小心改坏了某篇笔记，帮我找出它上一次正常保存的版本，先别覆盖。”
- “帮我把本地提交推送到远程仓库。”

建议：提交前先确认 DSH 当前所在的库，让它展示 `git status` 和 `git diff --cached`；涉及覆盖文件、推送或删除历史，要先确认范围和后果。

## 十一、第一周练习清单

- [ ] 在新 PowerShell 里运行 `git --version`；如果找不到，再安装 Git。
- [ ] 配置 `user.name` 和 `user.email`。
- [ ] 在 iCloud 之外建练习仓库，新建一篇测试笔记和忽略规则，完成第一次提交。
- [ ] 修改测试笔记并再次提交，用 `git log --oneline` 和 `git show` 看旧版本，不覆盖文件。
- [ ] （可选）备份正式库后，再决定是否给正式库初始化 Git、安装插件或连接私有远程仓库。

## 十二、命令速查表

| 目的 | 命令 |
|---|---|
| 看状态 | `git status` |
| 看未暂存改动 | `git diff` |
| 暂存指定笔记 | `git add -- '某篇笔记.md'` |
| 检查要提交的内容 | `git diff --cached` |
| 提交 | `git commit -m "说明"` |
| 看历史 | `git log --oneline -10` |
| 只查看旧版笔记 | `git show 'abc1234:某篇笔记.md'` |
| 丢弃某文件未暂存的改动 | `git restore -- "文件.md"` |
| 用旧版本覆盖笔记 | `git restore --source=abc1234 -- '某篇笔记.md'` |
| 撤销一次已提交的改动 | `git revert abc1234` |
| 查看已配置的远程仓库 | `git remote -v` |
| 首次推送 | `git push -u origin main` |
| 上传本地提交 | `git push` |
| 只允许快进的拉取 | `git pull --ff-only` |
