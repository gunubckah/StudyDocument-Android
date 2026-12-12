# GIT 实际使用场景

## 1. 同步项目到仓库

### 1.1 完整流程

```bash
cd D:\你的项目目录

git init
git add .
git commit -m "init: 初始化项目"

git branch -M main
git remote add origin git@github.com:你的用户名/你的仓库名.git
git push -u origin main
```

如果使用 HTTPS：

```bash
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

这两条命令看起来简单，但它们分别解决两个不同的问题：

| 步骤 | 命令 | 作用 | 是否联网 | 是否上传代码 |
|---|---|---|---|---|
| 第 1 条 | `git remote add origin <地址>` | 给远程仓库起一个别名 | 否 | 否 |
| 第 2 条 | `git push -u origin main` | 把本地 `main` 分支推送到远程，并建立跟踪关系 | 是 | 是 |

**顺序不能反。** 第 2 条命令里的 `origin`，就是第 1 条命令刚创建的名字。

可以把它类比成手机通讯录：

- `git remote add`：在通讯录里存一个号码，取名叫“家”；
- `git push -u`：第一次打电话，并把这个号码设为快捷拨号；
- 以后直接按快捷拨号，就不用每次都输入完整号码。

---

### 1.2 `git remote add origin <地址>` 详解

命令：

```bash
git remote add origin git@github.com:你的用户名/你的仓库名.git
```

拆开看：

```text
git remote add origin git@github.com:你的用户名/你的仓库名.git
│    │      │    │
│    │      │    └── 远程仓库的真实地址
│    │      └─────── 给这个远程仓库起的别名，约定俗成叫 origin
│    └────────────── 子命令：添加一个远程仓库
└─────────────────── 远程仓库管理命令
```

#### `git remote` 是什么

`git remote` 用来管理“远程仓库地址”。

常见子命令：

```bash
git remote -v                  # 查看当前配置了哪些远程仓库
git remote add origin <地址>    # 添加一个远程仓库
git remote remove origin       # 删除名为 origin 的远程配置
git remote rename origin old   # 把 origin 改名为 old
git remote set-url origin <新地址>  # 修改 origin 的地址
git remote show origin         # 查看 origin 的详细信息
```

#### `add` 做了什么

`git remote add` 不会连接 GitHub，也不会上传任何文件。

它只会在本地 `.git/config` 中写入一段配置，例如：

```ini
[remote "origin"]
    url = git@github.com:你的用户名/你的仓库名.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```

所以它本质上只是：

> 在本地的 Git 配置里记录：“以后我说 origin，指的就是这个 GitHub 地址。”

#### `origin` 是固定名字吗

不是。

`origin` 只是 Git 的约定俗成叫法，表示“原始远程仓库”。你完全可以叫别的名字：

```bash
git remote add github git@github.com:你的用户名/你的仓库名.git
git push -u github main
```

但日常开发中，绝大多数项目都叫 `origin`，跟着约定走更不容易混淆。

#### 地址的两种形式

SSH：

```bash
git@github.com:你的用户名/你的仓库名.git
```

HTTPS：

```bash
https://github.com/你的用户名/你的仓库名.git
```

两者的区别：

| 方式 | 地址形式 | 认证方式 | 适用场景 |
|---|---|---|---|
| SSH | `git@github.com:用户/仓库.git` | SSH Key | 本机长期开发，推荐 |
| HTTPS | `https://github.com/用户/仓库.git` | GitHub Token | 临时环境、公司网络限制 SSH 时 |

SSH 方式需要先把本机公钥添加到 GitHub：

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
ssh -T git@github.com
```

HTTPS 方式不能直接使用 GitHub 登录密码，需要使用 Personal Access Token。

#### 执行后如何验证

```bash
git remote -v
```

正常会输出：

```text
origin  git@github.com:你的用户名/你的仓库名.git (fetch)
origin  git@github.com:你的用户名/你的仓库名.git (push)
```

如果没有输出，说明远程仓库没有配置成功。

#### 常见错误：`remote origin already exists`

说明当前仓库已经有一个叫 `origin` 的远程仓库，不需要重复添加。

先查看：

```bash
git remote -v
```

如果地址不对，修改地址：

```bash
git remote set-url origin 新的仓库地址
```

如果确实想删掉重新添加：

```bash
git remote remove origin
git remote add origin 新的仓库地址
```

---

### 1.3 `git push -u origin main` 详解

命令：

```bash
git push -u origin main
```

拆开看：

```text
git push -u origin main
│    │    │  │
│    │    │  └── 本地要推送的分支名
│    │    └───── 推送到哪个远程仓库
│    └────────── 设置上游分支，--set-upstream 的简写
└─────────────── 推送命令
```

逐段解释：

- `git push`：把本地已经提交的内容推送到远程仓库；
- `origin`：使用第 1 条命令配置的远程仓库；
- `main`：推送本地 `main` 分支；
- `-u`：第一次推送时建立“本地分支”和“远程分支”的跟踪关系。

#### `push` 到底推送了什么

`git push` 推送的是**已经提交的 commit**，不是工作区文件，也不是暂存区内容。

也就是说，下面这些内容不会被推上去：

- 还没有 `git add` 的修改；
- 已经 `git add` 但还没有 `git commit` 的内容；
- 被 `.gitignore` 忽略的文件；
- 未跟踪的临时文件。

所以推送前通常要先：

```bash
git add .
git commit -m "提交说明"
git push
```

#### `main` 表示什么

`main` 是本地分支名。

如果当前本地分支叫 `master`，执行：

```bash
git push -u origin main
```

就会报错，因为本地没有 `main` 分支。

可以先查看当前分支：

```bash
git branch
```

如果当前是 `master`，但你希望统一叫 `main`：

```bash
git branch -M main
```

然后再推送：

```bash
git push -u origin main
```

#### `origin main` 的完整写法

`git push -u origin main` 其实是下面这个形式的简写：

```bash
git push -u origin main:main
```

其中：

```text
main:main
│    │
│    └── 远程分支名
└─────── 本地分支名
```

如果要推送到不同名的远程分支：

```bash
git push -u origin local-branch:remote-branch
```

表示把本地 `local-branch` 推送到远程 `remote-branch`。

#### `-u` 的作用

`-u` 是 `--set-upstream` 的缩写。

第一次推送时：

```bash
git push -u origin main
```

Git 不仅会把本地 `main` 推送到远程 `main`，还会在本地配置中记录：

```ini
[branch "main"]
    remote = origin
    merge = refs/heads/main
```

建立关系之后，以后就可以直接使用：

```bash
git push
git pull
git status
```

Git 会自动知道：

- 当前分支要推送到哪个远程；
- 当前分支要拉取哪个远程分支；
- 当前分支和远程分支相差多少个提交。

#### 如何验证上游分支

```bash
git branch -vv
```

正常输出类似：

```text
* main 3f2a1c7 [origin/main] feat: 初始化项目
```

`[origin/main]` 表示：

- 本地 `main` 已经跟踪 `origin/main`；
- 后续直接执行 `git push` 就会推到 `origin/main`。

也可以查看远程仓库详情：

```bash
git remote show origin
```

#### 第一次推送时远程没有 `main` 分支怎么办

如果远程仓库是空的，`git push -u origin main` 会自动在远程创建 `main` 分支。

如果远程仓库创建时勾选了 README、`.gitignore` 或 License，远程会先有一个初始提交。这时直接推送可能报错：

```text
! [rejected] main -> main (fetch first)
```

解决方式：

```bash
git pull --rebase origin main
git push -u origin main
```

如果本地和远程是两条完全无关的历史，可能需要：

```bash
git pull origin main --allow-unrelated-histories
```

但更推荐创建 GitHub 仓库时不要勾选“初始化 README”，保持空仓库，这样第一次推送最简单。

---

### 1.4 本地分支、远程分支、远程跟踪分支

这三个概念很容易混：

| 名称 | 示例 | 在哪里 | 含义 |
|---|---|---|---|
| 本地分支 | `main` | 本地 | 你当前开发的分支 |
| 远程跟踪分支 | `origin/main` | 本地 `.git` 中 | 本地记录的“远程 main 最后一次看到的状态” |
| 远程分支 | GitHub 上的 `main` | GitHub 服务器 | 真正存放在远程仓库的分支 |

关系可以表示为：

```text
本地 main
   │
   │ git push
   ▼
origin/main（本地缓存的远程状态）
   │
   │ 网络同步
   ▼
GitHub 上的 main
```

几个关键点：

- `git push` 会把本地提交送到远程，并更新本地的 `origin/main`；
- `git fetch` 只更新 `origin/main`，不会自动修改你的本地 `main`；
- `git pull` 相当于 `git fetch` 加合并或变基；
- `git status` 比较的是本地 `main` 和 `origin/main`。

---

### 1.5 SSH 和 HTTPS 如何切换

查看当前地址：

```bash
git remote -v
```

从 HTTPS 切换为 SSH：

```bash
git remote set-url origin git@github.com:你的用户名/你的仓库名.git
```

从 SSH 切换为 HTTPS：

```bash
git remote set-url origin https://github.com/你的用户名/你的仓库名.git
```

切换后验证：

```bash
git remote -v
git push
```

---

### 1.6 首次推送的完整执行顺序

```bash
# 1. 进入项目目录
cd D:\你的项目目录

# 2. 初始化本地仓库
git init

# 3. 添加文件
git add .

# 4. 第一次提交
git commit -m "init: 初始化项目"

# 5. 把当前分支重命名为 main
git branch -M main

# 6. 添加远程仓库，起名 origin
git remote add origin git@github.com:你的用户名/你的仓库名.git

# 7. 第一次推送，并建立跟踪关系
git push -u origin main
```

每一步的作用：

| 步骤 | 命令 | 作用 |
|---|---|---|
| 1 | `cd` | 进入项目目录 |
| 2 | `git init` | 创建本地 `.git` 仓库 |
| 3 | `git add .` | 把文件加入暂存区 |
| 4 | `git commit` | 生成第一个本地提交 |
| 5 | `git branch -M main` | 把当前分支重命名为 `main` |
| 6 | `git remote add origin` | 记录远程仓库地址 |
| 7 | `git push -u origin main` | 上传提交并建立跟踪关系 |

---

### 1.7 常见报错与处理

#### 1. `fatal: not a git repository`

原因：当前目录不是 Git 仓库。

处理：

```bash
git init
```

或者确认自己是否进入了正确目录：

```bash
pwd
```

#### 2. `remote origin already exists`

原因：已经配置过名为 `origin` 的远程仓库。

处理：

```bash
git remote -v
git remote set-url origin 新的地址
```

#### 3. `src refspec main does not match any`

原因通常是：

- 还没有任何提交；
- 本地分支不叫 `main`；
- 分支名拼写错误。

检查：

```bash
git branch
git log --oneline
```

如果还没有提交：

```bash
git add .
git commit -m "init"
```

如果当前分支是 `master`：

```bash
git branch -M main
```

#### 4. `Permission denied (publickey)`

原因：SSH Key 没有配置，或者公钥没有添加到 GitHub。

检查：

```bash
ssh -T git@github.com
```

生成密钥：

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

然后把 `~/.ssh/id_ed25519.pub` 的内容添加到：

```text
GitHub → Settings → SSH and GPG keys → New SSH key
```

#### 5. `Authentication failed`

原因：HTTPS 方式使用了账号密码，或者 Token 失效。

GitHub 现在不支持账号密码推送，需要使用 Personal Access Token。

#### 6. `rejected non-fast-forward`

原因：远程仓库有你本地没有的提交。

处理：

```bash
git pull --rebase origin main
git push origin main
```

不要直接使用：

```bash
git push --force
```

强制推送会覆盖远程历史，风险很高。确实需要时，优先使用更安全的：

```bash
git push --force-with-lease
```

#### 7. `failed to push some refs`

先看完整报错。如果是远程有新提交，按上面的 `pull --rebase` 处理；如果是权限问题，检查 SSH Key 或 Token。

#### 8. 本地是 `main`，远程默认分支是 `master`

先确认远程分支：

```bash
git branch -r
```

如果远程只有 `master`，可以：

```bash
git push -u origin main:master
```

但更推荐统一命名。可以在 GitHub 仓库设置中把默认分支改为 `main`，然后推送：

```bash
git push -u origin main
```

---

### 1.8 推送后的验证

```bash
git status
git branch -vv
git log --oneline --decorate -5
git remote -v
```

正常状态：

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

`git branch -vv` 应该能看到：

```text
* main 3f2a1c7 [origin/main] init: 初始化项目
```

这表示本地 `main` 已经成功跟踪远程 `origin/main`。

---

### 1.9 一句话记忆

- `git remote add origin <地址>`：把远程仓库地址存进本地通讯录，别名叫 `origin`；
- `git push -u origin main`：把本地 `main` 分支推上去，并把 `origin/main` 设为它的默认上游；
- `origin`：远程仓库的别名，不是固定关键字；
- `main`：本地分支；
- `origin/main`：本地记录的远程分支状态；
- `-u`：只需要第一次推送时使用，之后直接 `git push` 即可。

---

## 2. 日常同步流程

首次推送完成后，日常开发只需要：

```bash
git status
git add .
git commit -m "feat: 完成某个功能"
git pull --rebase origin main
git push
```

如果多人协作，推荐每次推送前先拉取：

```bash
git pull --rebase origin main
```

如果出现冲突：

```bash
git status
# 手动解决冲突文件
git add 冲突文件
git rebase --continue
git push
```

如果不想继续这次 rebase：

```bash
git rebase --abort
```

---

## 3. 常用远程仓库命令

```bash
# 查看远程仓库
git remote -v

# 查看某个远程仓库的详细信息
git remote show origin

# 添加远程仓库
git remote add origin <地址>

# 修改远程仓库地址
git remote set-url origin <新地址>

# 重命名远程仓库别名
git remote rename origin github

# 删除远程仓库配置（不会删除 GitHub 上的仓库）
git remote remove origin

# 拉取远程分支信息，但不合并
git fetch origin

# 拉取并变基
git pull --rebase origin main

# 推送当前分支
git push

# 第一次推送并建立跟踪
git push -u origin main

# 推送指定本地分支到指定远程分支
git push origin local-branch:remote-branch
```
