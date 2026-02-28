GitHub 从零到完整使用教程（专属极简版）

本文根据实际提问整理，覆盖 Git/GitHub 核心操作，从配置到删除全流程，一步到位，适合零基础直接上手使用。

一、初始配置：设置 Git 身份（必须第一步）

配置用户名和邮箱，需与 GitHub 账号一致，确保提交记录能正常关联你的账号（显示头像、贡献度）。

1. 配置命令（直接复制执行）

git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub注册邮箱"

2. 验证配置是否正确

git config --list

核心验证两条配置，确保与GitHub账号一致：

user.name=你的GitHub用户名
user.email=你的GitHub注册邮箱

二、从GitHub获取项目（新增技能）

从GitHub获取他人或自己的项目，有两种常用方式：克隆（推荐，可后续提交修改）、直接下载（仅获取代码，无法直接关联远程）。

方式1：Git 克隆（推荐，最常用）

克隆会将远程项目完整下载到本地，同时保留 Git 关联，后续可直接提交、推送修改，适合需要二次开发或同步项目的场景。

1. 打开 GitHub 目标项目主页（如别人的开源项目、自己的远程项目）；

2. 点击页面右上角 Code 按钮，复制项目地址（推荐 HTTPS 格式）；

3. 打开 Git Bash，进入你想存放项目的文件夹（如 E:/project）；

4. 执行克隆命令（粘贴复制的项目地址）：

# 克隆命令，格式：git clone 项目地址
git clone https://github.com/用户名/仓库名.git

✅ 执行完成后，本地文件夹会出现项目目录，已自动关联远程仓库，可直接进入项目编写代码。

方式2：直接下载压缩包（简单，无需 Git 命令）

仅获取项目代码，不保留 Git 关联，适合仅查看代码、无需修改提交的场景。

1. 打开 GitHub 目标项目主页；

2. 点击页面右上角 Code 按钮；

3. 点击 Download ZIP，下载项目压缩包；

4. 将压缩包解压到本地任意文件夹，即可查看、使用代码（无法直接用 Git 提交修改）。

补充提醒

- 克隆项目后，若需提交修改，需确保你的 GitHub 账号有该项目的权限（自己的项目默认有权限，他人项目需先 Fork）；

- 克隆后无需再执行 git init 和 git remote add origin，已自动关联远程仓库。

三、本地项目上传到 GitHub（核心操作）

前提：已有 GitHub 账号，本地项目已编写完成，需先在 GitHub 新建空仓库，再执行本地命令推送。

1. GitHub 新建空仓库（10秒完成）

1. 登录 GitHub，点击右上角 + → New repository；

2. 仅填写「仓库名」（建议与本地项目名一致），不勾选任何选项（README、.gitignore 等）；

3. 点击 Create repository，创建后复制仓库地址（格式如下）：

https://github.com/你的GitHub用户名/仓库名.git

2. 本地项目推送命令（5条搞定）

打开 Git Bash，进入本地项目文件夹，依次执行以下命令：

# 1. 初始化Git，让本地项目被Git管理（第一次执行即可）
git init

# 2. 将本地所有代码添加到暂存区
git add .

# 3. 提交到本地仓库，备注提交内容（必填）
git commit -m "初次提交项目"

# 4. 关联GitHub远程仓库（粘贴你复制的仓库地址）
git remote add origin https://github.com/你的GitHub用户名/仓库名.git

# 5. 推送到GitHub主分支（main），第一次推送需加 -u
git push -u origin main

✅ 推送成功后，刷新 GitHub 仓库页面，即可看到本地项目代码。

补充：推送时会弹出浏览器登录 GitHub，授权后无需再次输入账号密码。

四、日常开发流程（公司通用标准）

核心逻辑：拉取最新代码 → 创建个人分支 → 编写代码 → 提交推送 → 合并到主分支，避免直接操作 main 分支。

1. 开始写代码前（拉取最新代码）

# 切换到主分支（main）
git checkout main

# 拉取远程main分支最新代码（避免代码冲突）
git pull

2. 创建并切换个人分支（独立开发，不影响他人）

# 创建并切换到个人分支（分支名建议有含义，如 feature/登录功能、fix/bug修复）
git checkout -b 你的分支名

# 示例（可直接修改使用）
git checkout -b feature/login
git checkout -b fix/bug123

3. 代码编写完成后（提交并推送到远程）

# 1. 查看当前修改的文件（确认修改内容，可选但推荐）
git status

# 2. 添加所有修改到暂存区
git add .

# 3. 本地提交，备注清晰（说明本次修改内容）
git commit -m "完成登录功能：实现账号密码输入、表单验证"

# 4. 推送到远程个人分支（第一次推送需加 -u，后续直接用 git push）
git push -u origin 你的分支名

# 后续推送（无需加 -u）
git push

五、分支合并：将个人分支合并到 main 分支（最终上线）

两种方式，根据场景选择：网页端（安全，公司常用）、本地合并（快速，个人项目常用）。

方式A：GitHub 网页端合并（Pull Request，PR）

1. 打开 GitHub 对应仓库页面；

2. 点击页面上方 Compare & pull request；

3. 设置合并方向：base: main（目标分支，主分支） ← compare: 你的分支名（源分支，个人分支）；

4. 填写合并说明（可选），点击 Create pull request；

5. 确认无冲突后，点击 Merge pull request，完成合并。

方式B：本地直接合并（个人项目快速操作）

# 1. 切换到主分支（main）
git checkout main

# 2. 再次拉取最新代码（避免合并冲突）
git pull

# 3. 将个人分支合并到main分支
git merge 你的分支名

# 4. 将合并后的代码推送到远程main分支
git push

六、分支常用命令（高频操作）

# 查看所有本地分支（* 开头的是当前所在分支）
git branch

# 切换到已有分支（如切换回main分支）
git checkout main

# 创建新分支，但不切换（不常用）
git branch 新分支名

# 创建并切换到新分支（最常用）
git checkout -b 新分支名

# 删除本地分支（分支已合并后使用）
git branch -d 分支名

# 删除远程分支（谨慎操作）
git push origin --delete 分支名

七、Git GUI 相关（避坑提醒）

1. Git GUI 无内置中文切换功能，手动安装语言包易导致软件崩溃（亲测踩坑）；

2. 推荐使用中文 Git 工具（简单易上手，零配置）：
        

  - GitHub Desktop（官方工具，全中文，一键提交/推送）；

  - TortoiseGit（右键操作，适配 Windows，稳定好用）。

3. 若已配置 Git GUI 语言导致崩溃，恢复方法：
        # 删除Git GUI相关配置
git config --global --unset gui.translation
git config --global --unset gui.encoding同时删除系统环境变量中的「LANG」变量，删除语言包文件（zh_cn.msg）。

八、GitHub 仓库删除（谨慎操作）

删除不可逆，90天内可联系 GitHub 客服申请恢复，删除前务必备份代码。

1. 登录 GitHub，进入要删除的仓库主页；

2. 点击页面顶部 Settings（齿轮图标）；

3. 滚动到页面最底部「Danger Zone（危险区域）」；

4. 点击 Delete this repository，依次确认：
        

  - 点击「I want to delete this repository」；

  - 点击「I have read and understand these effects」；

  - 在输入框完整输入仓库全名（格式：你的GitHub用户名/仓库名）；

  - 输入 GitHub 密码验证，点击「Delete this repository」完成删除。

补充：删除远程仓库后，本地仓库不受影响，可执行以下命令断开本地与该远程仓库的关联：

git remote remove origin

九、万能流程小抄（背会直接用）

# 1. 从GitHub获取项目（克隆）
git clone https://github.com/用户名/仓库名.git

# 2. 日常开发完整流程
git checkout main
git pull
git checkout -b 你的分支名
# 编写代码...
git add .
git commit -m "完成XX功能"
git push -u origin 你的分支名（第一次）/ git push（后续）

# 3. 合并到main分支（本地方式）
git checkout main
git pull
git merge 你的分支名
git push

备注：所有命令可直接复制执行，替换「你的GitHub用户名」「仓库名」「分支名」即可，无需修改其他内容。
