# Git 从零到精通完整教程

> 一份专属极简版 Git/GitHub 完整教程，覆盖从配置到项目管理的全流程，适合零基础直接上手。

---

## 📑 目录

- [一、初始配置](#一初始配置)
- [二、从GitHub获取项目](#二从github获取项目)
- [三、本地项目上传到GitHub](#三本地项目上传到github)
- [四、日常开发流程](#四日常开发流程)
- [五、分支合并](#五分支合并)
- [六、分支常用命令](#六分支常用命令)
- [七、Git图形化工具推荐](#七git图形化工具推荐)
- [八、GitHub仓库删除](#八github仓库删除)
- [九、万能流程小抄](#九万能流程小抄)

---

## 一、初始配置

### 为什么要配置？

配置用户名和邮箱后，你的每次提交都会自动关联到你的 GitHub 账号，他人查看项目时能看到你的头像和贡献记录。

### 配置步骤

```bash
# 配置用户名（必须与GitHub用户名一致）
git config --global user.name "你的GitHub用户名"

# 配置邮箱（必须与GitHub注册邮箱一致）
git config --global user.email "你的GitHub注册邮箱"
```

### 验证配置

```bash
# 查看所有配置
git config --list
```

检查输出中是否包含以下两条配置：

```
user.name=你的GitHub用户名
user.email=你的GitHub注册邮箱
```

> ✅ **提示**：配置只需执行一次，之后所有项目都会使用此身份。

---

## 二、从GitHub获取项目

### 方式一：Git 克隆（推荐）

**适用场景**：需要参与项目开发、提交修改、保持代码同步

**操作步骤**：

1. 打开 GitHub 目标项目主页
2. 点击绿色 **Code** 按钮，复制项目地址（HTTPS 格式）
3. 打开 Git Bash，进入目标目录（如 `E:/project`）
4. 执行克隆命令：

```bash
git clone https://github.com/用户名/仓库名.git
```

> ✅ 克隆完成后，本地会自动生成项目目录，并已关联远程仓库，无需再执行 `git init` 和 `git remote add`

---

### 方式二：直接下载压缩包

**适用场景**：仅查看代码，无需修改提交

**操作步骤**：

1. 打开 GitHub 目标项目主页
2. 点击绿色 **Code** 按钮
3. 点击 **Download ZIP**
4. 解压到本地即可使用

> ⚠️ 注意：下载的代码不保留 Git 关联，无法直接用 Git 命令提交修改

---

### 补充说明

| 对比项 | 克隆 | 下载ZIP |
|--------|------|---------|
| Git 关联 | ✅ 有 | ❌ 无 |
| 代码同步 | ✅ 支持 pull/push | ❌ 不支持 |
| 权限要求 | 需要仓库访问权限 | 无需权限 |

VB|> 💡 如果是他人的开源项目，提交修改前需要先 **Fork** 到自己的账号下
VB|
VB|---
VB|
VB|### 方式三：参与开源项目（Fork + PR 完整流程）
VB|
VB|**核心概念**：开源项目不能直接推送，需要先 Fork 到自己的账号下，修改后再提交 Pull Request（PR）
VB|
VB|**操作步骤**：
VB|
VB|#### 第一步：Fork 项目到自己的账号
VB|
VB|1. 打开目标开源项目主页（如 `https://github.com/vuejs/core`）
VB|2. 点击页面右上角 **Fork** 按钮
VB|3. 选择自己的账号，等待 Fork 完成
VB|4. Fork 后你会拥有自己的副本：`https://github.com/你的用户名/core`
VB|
VB|#### 第二步：克隆 Fork 的项目到本地
VB|
VB|```bash
VB|# 克隆你 Fork 的项目（用自己的用户名）
VB|git clone https://github.com/你的用户名/仓库名.git
VB|
VB|# 进入项目目录
VB|cd 仓库名
VB|```
VB|
VB|#### 第三步：关联原项目（保持同步更新）
VB|
VB|```bash
VB|# 添加原项目为上游远程仓库（upstream）
VB|git remote add upstream https://github.com/原项目作者/仓库名.git
VB|
VB|# 查看远程仓库配置
VB|git remote -v
VB|# 输出示例：
VB|# origin    https://github.com/你的用户名/仓库名.git (fetch)
VB|# origin    https://github.com/你的用户名/仓库名.git (push)
VB|# upstream  https://github.com/原项目作者/仓库名.git (fetch)
VB|# upstream  https://github.com/原项目作者/仓库名.git (push)
VB|```
VB|
VB|#### 第四步：创建分支并开发
VB|
VB|```bash
VB|# 1. 切换到主分支
VB|git checkout main
VB|
VB|# 2. 拉取原项目最新代码
VB|git fetch upstream
VB|git pull upstream main
VB|
VB|# 3. 创建开发分支
VB|git checkout -b fix/bug修复 -b feature/新功能
VB|
VB|# 4. 编写代码...
VB|
VB|# 5. 提交修改
VB|git add .
VB|git commit -m "修复XXX问题"
VB|```
VB|
VB|#### 第五步：推送并创建 PR
VB|
VB|```bash
VB|# 1. 推送到自己的远程仓库
VB|git push -u origin 你的分支名
VB|
VB|# 2. 打开 GitHub 你 Fork 的项目页面
VB|# 3. GitHub 会自动提示 "Compare & pull request"
VB|# 4. 点击创建 PR
VB|# 5. 填写 PR 描述，说明修改内容
VB|# 6. 提交等待审核
VB|```
VB|
VB|#### 第六步：保持 Fork 与原项目同步
VB|
VB|```bash
VB|# 定期同步最新代码
VB|git fetch upstream
VB|git checkout main
VB|git pull upstream main
VB|git push origin main
VB|```
VB|
VB|> 💡 **提示**：参与开源项目时，建议：
VB|- 仔细阅读项目的 **CONTRIBUTING.md** 贡献指南
VB|- 遵守项目的代码规范
VB|- 提交有意义的修改，不要提交无用的改动
VB|- PR 描述要清晰说明解决的问题
VB|
VB|---

---

## 三、本地项目上传到GitHub

> **前提**：已有 GitHub 账号，本地项目已编写完成

### 第一步：GitHub 新建空仓库

1. 登录 GitHub，点击右上角 **+** → **New repository**
2. 填写**仓库名**（建议与本地项目名一致）
3. 选择 **Public** 或 **Private**
4. **不要**勾选 README、.gitignore 等选项（保持空仓库）
5. 点击 **Create repository**
6. 复制仓库地址：`https://github.com/你的GitHub用户名/仓库名.git`

---

### 第二步：本地推送命令

打开 Git Bash，进入本地项目文件夹，依次执行：

```bash
# 1️⃣ 初始化Git仓库（每个项目只需执行一次）
git init

# 2️⃣ 将所有代码添加到暂存区
git add .

# 3️⃣ 提交到本地仓库（必填提交说明）
git commit -m "初次提交项目"

# 4️⃣ 关联远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的GitHub用户名/仓库名.git

# 5️⃣ 推送到GitHub（-u 设置上游分支，之后可省略）
git push -u origin main
```

> ✅ 推送成功后，刷新 GitHub 仓库页面即可看到代码

---

### 常见问题

**Q: 推送时需要每次输入账号密码？**

> A: 首次推送会弹出浏览器登录窗口，授权后 Windows 会保存凭证，后续无需再输入。

**Q: 推送失败怎么办？**

> A: 检查两点：
> 1. 仓库地址是否正确
> 2. 是否有该仓库的推送权限（自己的仓库默认有权限）

---

## 四、日常开发流程

> 核心思想：**不要在主分支直接开发**，使用独立分支开发后再合并

### 完整流程图

```
main 分支拉取最新
      ↓
创建个人开发分支
      ↓
在分支上编写代码
      ↓
提交并推送到远程
      ↓
合并到 main 分支
```

### Step 1：拉取最新代码

```bash
# 切换到主分支
git checkout main

# 拉取远程最新代码（必做，避免冲突）
git pull
```

### Step 2：创建开发分支

```bash
# 创建并切换到新分支（推荐写法）
git checkout -b 你的分支名

# 分支命名建议（带前缀更清晰）
git checkout -b feature/功能名      # 新功能
git checkout -b fix/bug编号        # 修复bug
git checkout -b hotfix/问题描述    # 紧急修复
```

### Step 3：开发并提交代码

```bash
# 查看当前修改状态（推荐）
git status

# 添加所有修改到暂存区
git add .

# 提交到本地仓库（说明要清晰）
git commit -m "完成登录功能：实现账号密码输入、表单验证"

# 推送到远程分支（首次推送需要 -u）
git push -u origin 你的分支名

# 后续推送（无需再写 -u）
git push
```

---

### 完整示例

```bash
# 小明的完整开发流程
git checkout main
git pull
git checkout -b feature/user-profile
# ... 编写代码 ...
git add .
git commit -m "完成用户资料页面"
git push -u origin feature/user-profile
```

---

## 五、分支合并

### 方式一：GitHub 网页端合并（推荐）

**适用场景**：团队协作、代码审查、需要他人审核

**操作步骤**：

1. 打开 GitHub 仓库页面
2. 点击 **Compare & pull request**
3. 设置合并方向：
   - **base**: main（目标分支）
   - **compare**: 你的分支名（源分支）
4. 填写 PR 描述，说明修改内容
5. 点击 **Create pull request**
6. 等待代码审查通过后，点击 **Merge pull request**
7. 删除已合并的分支（可选）

> ✅ 网页端合并可以避免本地冲突，也方便追溯修改历史

---

### 方式二：本地合并

**适用场景**：个人项目、快速迭代

```bash
# 1️⃣ 切换到主分支
git checkout main

# 2️⃣ 拉取最新代码
git pull

# 3️⃣ 合并个人分支到主分支
git merge 你的分支名

# 4️⃣ 推送到远程
git push

# 5️⃣ 删除本地分支（合并后可选）
git branch -d 你的分支名

# 6️⃣ 删除远程分支（可选）
git push origin --delete 你的分支名
```

---

### 分支合并冲突解决

如果合并时出现冲突，Git 会提示你手动解决：

```bash
# 1. 查看冲突文件
git status

# 2. 手动编辑冲突文件，保留需要的内容
# 冲突标记格式：
# <<<<<<< HEAD
# 当前分支的内容
# =======
# 被合并分支的内容
# >>>>>>> 分支名

# 3. 解决后添加文件
git add 冲突文件

# 4. 完成合并提交
git commit -m "解决合并冲突"
```

---

## 六、分支常用命令

### 查看与切换

```bash
# 查看所有本地分支（* 开头的是当前分支）
git branch

# 查看远程分支
git branch -r

# 查看所有分支（本地+远程）
git branch -a

# 切换到已有分支
git checkout main

# 切换分支（现代写法，推荐）
git switch main
```

### 创建与删除

```bash
# 创建新分支（不切换）
git branch 新分支名

# 创建并切换到新分支
git checkout -b 新分支名

# 创建并切换（现代写法，推荐）
git switch -c 新分支名

# 删除本地分支（需先合并）
git branch -d 分支名

# 强制删除本地分支（未合并也删除）
git branch -D 分支名

# 删除远程分支
git push origin --delete 分支名
```

### 合并与变基

```bash
# 合并分支
git merge 分支名

# 变基（让提交历史更线性）
git rebase main

# 撤销合并
git merge --abort
```

---

## 七、Git图形化工具推荐

### 为什么推荐图形化工具？

对于初学者，命令行操作容易出错，图形化工具更直观。

### 推荐工具

| 工具 | 平台 | 特点 |
|------|------|------|
| **GitHub Desktop** | Windows/Mac | 官方出品，全中文，一键提交推送 |
| **TortoiseGit** | Windows | 右键菜单操作，稳定可靠 |
| **SourceTree** | Windows/Mac | 功能强大，界面美观 |
| **GitKraken** | Windows/Mac/Linux | 界面炫酷，分支可视化 |

> 💡 **个人推荐**：Windows 用户首选 **GitHub Desktop** 或 **TortoiseGit**，简单易上手

---

### TortoiseGit 安装使用

1. 下载安装：[TortoiseGit 官网](https://tortoisegit.org/)
2. 安装时选择中文语言包
3. 使用方式：右键点击文件夹 → 选择 Git 操作

---

## 八、GitHub仓库删除

> ⚠️ **警告**：删除仓库不可逆！请务必提前备份代码

### 删除步骤

1. 登录 GitHub，进入要删除的仓库主页
2. 点击仓库顶部的 **Settings**（设置图标）
3. 滚动到页面底部，找到 **Danger Zone**（危险区域）
4. 点击 **Delete this repository**
5. 依次确认：
   - 输入仓库名称：`你的GitHub用户名/仓库名`
   - 点击确认
   - 输入 GitHub 密码

### 删除后断开本地关联

```bash
# 断开本地与远程仓库的关联
git remote remove origin
```

> 💡 删除远程仓库后，本地代码不受影响，可以重新关联到其他仓库或删除本地文件夹。

---

## 九、万能流程小抄

### 快速上手模板

```bash
# ==================== 获取项目 ====================
git clone https://github.com/用户名/仓库名.git

# ==================== 日常开发 ====================
git checkout main          # 切换主分支
git pull                  # 拉取最新
git checkout -b 分支名    # 创建开发分支

# ... 编写代码 ...

git add .                 # 添加所有修改
git commit -m "描述"       # 提交
git push -u origin 分支名  # 首次推送

# 后续开发
git add .
git commit -m "描述"
git push

# ==================== 合并到主分支 ====================
git checkout main         # 切回主分支
git pull                  # 拉取最新
git merge 分支名          # 合并分支
git push                  # 推送
```

---

### 常用命令速查表

| 命令 | 作用 |
|------|------|
| `git init` | 初始化仓库 |
| `git clone url` | 克隆项目 |
| `git status` | 查看状态 |
| `git add .` | 添加所有文件 |
| `git commit -m "信息"` | 提交 |
| `git push` | 推送到远程 |
| `git pull` | 拉取最新 |
| `git checkout -b 分支` | 创建并切换 |
| `git merge 分支` | 合并分支 |
| `git branch -d 分支` | 删除分支 |
| `git remote -v` | 查看远程仓库 |

---

### 表情符号速查

| 场景 | 推荐表情 |
|------|----------|
| 新功能 | ✨ |
| Bug修复 | 🐛 |
| 文档更新 | 📝 |
| 样式调整 | 💄 |
| 代码重构 | ♻️ |
| 性能优化 | ⚡️ |
| 初次提交 | 🎉 |

---

## 📌 常见问题汇总

**Q: 如何修改已提交的说明？**

```bash
git commit --amend -m "新的提交说明"
```

**Q: 如何撤销本地的修改？**

```bash
# 撤销所有未提交的修改
git checkout .
# 或
git restore .
```

**Q: 如何查看提交历史？**

```bash
# 简洁版
git log --oneline

# 详细版
git log
```

**Q: 推送被拒绝怎么办？**

```bash
# 强制推送（谨慎使用，会覆盖远程）
git push -f origin main

# 或者先拉取再推送
git pull --rebase origin main
git push origin main
```

---

> 📝 **最后更新**：2025年
> 
> 欢迎 Star ⭐️ 和 Fork
