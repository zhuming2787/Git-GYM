# Git💕

系统化学习 Git 的使用。

## 阶段 1：Git 核心认知与环境搭建 🧱

<kbd>📖 学习目标 </kbd>

1、理解 Git 的核心价值（分布式版本控制），区分 Git 与 SVN 的差异

2、完成本地 Git 环境配置，能独立排查环境问题

<kbd>🧠 核心知识点 </kbd>

1、版本控制的分类：本地版本控制、集中式（SVN）、分布式（Git）

2、Git 的核心设计：快照（Snapshot）而非差异、三大区域（工作区 / 暂存区 / 版本库）

3、Git 安装：Windows/macOS/Linux 的安装方式（官网 / 包管理器）

4、基础配置：git config（用户名、邮箱、默认编辑器、换行符）

5、配置文件层级：本地（仓库）、全局、系统

<kbd>🔬 实操任务</kbd>

1、安装 Git 并验证：**_git --version_**

2、配置全局用户名和邮箱：
**_git config --global user.name "你的名字"_**
**_git config --global user.email "你的邮箱"_**

3、查看配置信息：**_git config --list_**，修改错误配置并验证

4、配置默认编辑器（如 VS Code）：**_git config --global core.editor "code --wait"_**

## 阶段 2：Git 本地仓库核心操作

<kbd>📖 学习目标</kbd>

1、能独立初始化本地仓库，完成「工作区 → 暂存区 → 版本库」的基础流转

2、理解提交的本质，能规范编写提交信息

<kbd>🧠 核心知识点</kbd>

1、仓库初始化：**_git init_**（空目录初始化、已有项目初始化）

2、状态查看：**_git status_**（区分已跟踪 / 未跟踪、修改 / 未修改）

3、文件暂存：**_git add_**（单个文件、多个文件、所有文件、指定目录）

4、版本提交：**_git commit_**（基础提交、带备注提交-m、修改最后一次提交--amend）

5、.gitignore：忽略规则编写（文件 / 目录、通配符、例外规则）

6、Git 目录结构：**_.git_** 文件夹的核心文件（HEAD、objects、refs 等）

<kbd>🔬 实操任务</kbd>

1、新建文件夹，用 **_git init_** 初始化仓库，创建测试文件（如 test.txt）

2、执行 **_git add test.txt_** -> **_git commit -m "feat: 新增 test.txt 测试文件"_**，观察 **git status** 的状态变化

3、修改 _test.txt_ 内容，分别执行 **_git add_** 和 **_git commit_**，对比每次操作后的状态

4、编写.gitignore 文件，忽略日志文件（\*.log）、临时目录（temp/）、IDE 配置文件（.idea/），验证忽略效果

5、练习 **_git commit --amend_** 修改最后一次提交信息，理解「修改提交」的适用场景

## 阶段 3：Git 版本管理进阶

<kbd>📖 学习目标</kbd>

1、能追溯版本历史，灵活撤销 / 回滚本地操作

2、理解 Git 的哈希值、分支指针的核心逻辑

<kbd>🧠 核心知识点</kbd>

1、**历史查看**：**_git log_**（基础日志、精简日志--oneline、图形化--graph、指定作者 / 时间范围）

2、**版本回退**：**_git reset_**（软重置--soft、混合重置--mixed、硬重置--hard）

3、**撤销修改**：**_git checkout_** -- 文件（撤销工作区修改）、git restore（Git 2.23 + 替代 checkout 的新命令）

4、**暂存区撤销**：**_git reset HEAD_** 文件、git restore --staged 文件

5、**版本对比**：**_git diff_**（工作区 vs 暂存区、暂存区 vs 版本库、两个版本之间）

6、**提交对象**：哈希值的生成规则、commit/tree/blob 对象的关系

<kbd>🔬 实操任务</kbd>

1、多次提交不同内容，用 **git log --oneline --graph --all** 查看提交历史

2、练习 **_git reset_** 的三种模式：

> **工作流** : git add -> git commit
>
> **_git reset --soft_** <哈希> 上一个提交哈希（撤销 git commit）
>
> **_git reset --mixed_** <哈希> 上一个提交哈希（撤销 git commit + git add）
>
> **_git reset --hard_** 上一个提交哈希（清空 git,**<span style="color:red;font-height:900;">谨慎使用!</span>**）

3、修改文件后，分别用 **git checkout** -- 文件和 **git restore** 文件撤销工作区修改

4、用 **git diff HEAD** -- 文件对比工作区与最新版本的差异，理解 diff 的输出格式

## 阶段 4：Git 分支高级操作

<kbd>📖 学习目标</kbd>

1、掌握分支的核心逻辑，能独立创建、切换、合并、删除分支

2、解决分支合并中的冲突，理解变基（rebase）的适用场景

<kbd>🧠 核心知识点</kbd>

1、分支基础：**git branch**（查看、创建）、**git checkout**/**git switch**（切换分支）

2、分支合并：**git merge**（快进合并、三方合并）、合并冲突的产生与解决

3、变基操作：**git rebase**（变基 vs 合并的差异、变基的黄金法则）

4、分支管理：git branch -d/-D（删除分支）、git stash（暂存工作区）

5、标签管理：**git tag**（轻量标签、附注标签、推送标签）

<kbd>🔬 实操任务</kbd>

1、基于 master 创建 feature 分支，在 feature 上提交修改，切换回 master 合并 feature：

> 1、**git checkout -b feature**
>
> -b = 创建分支 + 切换分支，等价于 git branch + git checkout
>
> 2、git branch
>
> 判断是否切换成功，输出中带\*的就是当前分支
>
> 3、编辑文件 -> git status 查看 -> git add .加入暂存区 -> git commit -m "docs:修改 readme.md"
>
> 4、用 git checkout main，我们可以发现当前修改的文件变回了之前的时候
>
> 5、此时我们是 main 分支，所以我们可以用 git merge feature 将刚刚的分支和当前 main 分支合并。**<span style="color:red;">注意的是</span>**：合并时，可能出现合并冲突，注意修改！并且 Git 会在文件中标记出来
>
> 6、推送合并文件到远程 git push origin main
>
> 7、删除 feature 分支！
>
> git branch -d feature 删除本地分支 feature
>
> git branch -D feature 强制删除本地分支
>
> git push origin --delete feature 删除远程仓库里面的分支

2、练习快进合并（无冲突）

> git checkout -b feature/new
>
> echo "- 快进合并测试内容" >> README.md
>
> git add README.md
>
> git commit -m "feat: 添加快进合并测试内容"
>
> echo "- 第二个提交" >> README.md
>
> git add README.md
>
> git commit -m "feat: 新增第二个测试内容"
>
> git log --oneline
>
> git checkout main
>
> git merge feature/new
>
> git log --oneline
>
> cat README.md

3、手动制造合并冲突（修改同一文件的同一行），解决冲突后完成合并

> 1、创建 wrong 分支，修改目标行并提交
>
> 2、切回 main 分支，修改同一行（那就你吧！）（制造冲突的关键）
>
> 3、执行合并，触发冲突！
>
> 4、解决合并冲突
>
> 5、查看冲突文件，识别冲突标记
>
> 6、手动解决冲突，保留需要的代码，删除冲突标记
>
> 7、暂存解决后的文件，完成合并提交
>
> 8、验证冲突解决结果
>
> 9、清理分支

4、练习 git stash：在未提交的分支上暂存修改，切换分支后恢复（git stash pop）

> 1、创建分支 stash
>
> 2、修改 stash 分支内容并提交
>
> 3、用 git stash 来暂存未提交的修改
>
> 4、切换 main，发现 main 没有被修改
>
> 5、切回 feature，用 git stash pop 恢复暂存的修改
>
> 6、完成修改的提交
>
> 5、对比 git merge 和 git rebase：在 feature 分支上基于 master 变基，理解提交历史的变化
>
> 6、stash 可以用 git stash save "第一次/第二次"生成多个记录，用 git stash list 查看

6、为重要提交打标签（git tag v1.0），推送标签到远程（git push origin v1.0）

> 1、给重要提交打[轻量标签] git tag v0.1
>
> 2、查看标签列表，git tag
>
> 3、查看标签对应的提交详情 git show v0.1
>
> 4、git tag -a v1.0-official -m "v1.0 正式发布：完成核心功能开发"
>
> 5、git push origin v1.0 推送单个标签到远程
>
> 6、git push origin --tags 推送所有本地标签到远程

## 阶段 5：远程仓库操作

<kbd>📖 学习目标</kbd>

1、掌握远程仓库的核心操作，能独立推送、拉取、同步代码

2、理解远程分支与本地分支的映射关系，解决同步冲突

<kbd>🧠 核心知识点</kbd>

1、远程仓库基础：**git remote**（添加、查看、重命名、删除远程仓库）

2、代码推送：git push（首次推送-u、推送指定分支、强制推送-f）

3、代码拉取：git pull（=git fetch + git merge）、git fetch（仅拉取不合并）

4、克隆仓库：git clone（克隆指定分支、指定深度）

5、远程分支：git branch -r（查看远程分支）、git checkout -b 本地分支 远程分支（跟踪远程分支）

6、同步远程：git fetch origin、git pull --rebase（同步并变基）

<kbd>🔬 实操任务</kbd>

1、在 GitHub/Gitee 创建远程仓库，用 git remote add origin 仓库地址关联本地仓库

> 1、在 gitee 或者 github 创建仓库
>
> 2、git remote add origin https://github.com/..../...
>
> 3、git remote -v 查看远程仓库是哪一个
>
> 4、git push -u origin main 推送远程仓库
>
> 5、后续只需 git push

2、首次推送：git push -u origin main，验证远程仓库的代码同步

3、在本地修改代码后推送，模拟多人协作：

> 1、拉取仓库 git pull origin main
>
> 2、本地修改代码
>
> 3、在 github 上修改代码
>
> 4、本地提交代码,会触发“需求拉取”
>
> 5、此时 VSCode 会弹出警告（比较 or 覆盖），我们将所有有冲突的地方修复完毕以后，点击覆盖，然后 git add . | git commit -m "解决冲突"。去提交一次冲突。
>
> 6、git log --oneline 查看历史版本即可

4、另一终端 / 同事修改远程仓库的同一文件，本地执行 git pull，解决同步冲突

> 1、在 github 上修改代码
>
> 2、本地 git pull，触发同步冲突
>
> 3、解决同步冲突，打开冲突文件，处理冲突标记
>
> 4、合并双方修改
>
> 5、完成合并 并 提交

5、练习 git fetch：拉取远程最新代码到本地远程分支，用 git diff 对比后再合并

> 1、在 github 上修改代码
>
> 2、执行 git fetch 拉取远程最新代码（核心）
>
> 3、用 git diff 对比本地与远程的差异
>
> 4、手动合并远程代码

## 阶段 6：Git 协作规范与工作流

<kbd>📖 学习目标</kbd>

1、掌握企业级 Git 工作流（Git Flow、GitHub Flow），能按规范协作开发

2、理解 Pull Request/Merge Request 的使用流程

<kbd>🧠 核心知识点</kbd>

1、Git Flow：master、develop、feature、release、hotfix 分支的分工

2、GitHub Flow：简化版工作流（master 为主分支，feature 分支开发，PR 合并）

3、提交规范：Conventional Commits（feat/fix/docs/style 等类型）

4、PR/MR 流程：创建 PR、代码评审、CI/CD 集成、合并 PR

5、协作禁忌：禁止直接推送到 master、变基已推送的分支

<kbd>🔬 实操任务</kbd>

1、按 Git Flow 规范模拟项目开发：

> 1、git checkout -b develop main
>
> git push -u origin develop
>
> 初始化 Git Flow 核心分支 develop 分支
>
> 2、功能开发（feature 分支）
>
> 3、合并 feature 分支到 develop 分支
>
> 4、发布准备，创建 release 分支做分布准备
>
> 5、热修复(hotfix)分支，修复生产环境 bug
>
> 6、验证 Git Flow 流程
>
> 总结：Git Flow 核心流程：develop 分支做日常开发 → feature 分支开发功能 → release 分支准备发布 → main 分支存放生产代码 → hotfix 分支紧急修复生产 bug；

2、编写符合 Conventional Commits 的提交信息（如 feat(login): 新增手机号登录功能）

> 1、语法：<类型>[可选作用域]: <简短描述>
> [可选的详细正文].
> [可选的脚注(如关闭 Issue、标记破坏性变更)]

|   类型   |     适用场景      |                 实例                  |
| :------: | :---------------: | :-----------------------------------: |
|   feat   |     新增功能      |    feat(login):新增手机号登录功能     |
|   fix    |     修复 bug      |  fix(login): 修复验证码过期验证逻辑   |
|   docs   |    仅修改文档     |  docs(readme): 更新登录功能使用说明   |
|  style   |    仅格式修改     | style(login): 统一代码缩进为 4 个空格 |
| refactor |     重构代码      | refactor(login):优化登录接口参数命名  |
|   test   | 添加/修改测试代码 |  test(login): 补充手机号登录单元测试  |
|  chore   |  构建/工具类变更  |   chore(deps): 升级 axios 到 1.6.0    |

3、在 GitHub 上创建 PR，邀请同事评审，修改评审意见后合并 PR

> 1、推送本地 develop 分支到远程 git push -u origin develop
>
> 2、进入 PR 创建页面，选择源分支和目标分支，创建 PR
>
> 3、邀请其他人评审 PR，确认无误后才能合并
>
> 4、处理评审意见
>
> 5、合并 PR 到 main 分支
>
> 6、本地同步远程修改，清理本地 develop

## 阶段 7：Git 高级技巧与问题排查

<kbd>📖 学习目标</kbd>

1、掌握 Git 的高级技巧，能独立排查常见问题（如误删分支、提交回滚）

2、提升 Git 操作效率，理解底层命令的逻辑

<kbd>🧠 核心知识点</kbd>

1、高级日志：git reflog（恢复误删的提交 / 分支）、git log -S"关键词"（搜索提交内容）

2、交互式变基：git rebase -i（合并提交、修改提交顺序、删除提交）

3、部分提交：git add -p（交互式暂存）、git commit -p（交互式提交）

4、问题排查：

恢复误删的分支：git checkout -b 分支名 哈希值

回滚已推送的提交：git revert（创建反向提交）

清理未跟踪文件：git clean -fd

5、Git 底层命令：git cat-file（查看对象内容）、git ls-tree（查看树对象）

<kbd>🔬 实操任务</kbd>

1、练习 git reflog：删除一个有提交的分支，用 reflog 找到最后一次提交的哈希，恢复分支

2、用 git rebase -i 合并多个提交为一个（squash），修改提交信息

3、练习 git revert：回滚已推送到远程的错误提交，理解 revert 与 reset 的差异

4、用 git clean -fd 清理本地未跟踪的临时文件，验证清理效果

## 阶段 8：Git 工具链与集成

<kbd>📖 学习目标</kbd>

1、掌握 Git 可视化工具和 IDE 集成，提升日常开发效率

2、理解 Git 与 CI/CD 的基础集成逻辑

<kbd>🧠 核心知识点</kbd>

1、可视化工具：Git GUI、SourceTree、VS Code Git 插件

2、IDE 集成：IntelliJ IDEA/Eclipse 的 Git 插件使用（提交、合并、解决冲突）

3、Git 与 CI/CD：GitHub Actions/GitLab CI 触发条件（分支推送、PR 创建）

4、Git 钩子：pre-commit、commit-msg、pre-push（自定义钩子脚本）

<kbd>🔬 实操任务</kbd>

1、用 VS Code 的 Git 插件完成分支切换、提交、解决冲突等操作

2、编写 pre-commit 钩子：禁止提交包含 debugger 的代码

3、在 GitHub 上配置简单的 GitHub Actions：推送代码后自动执行 lint 检查

# 阶段 9：Git 面试 / 实战高频问题

<kbd>📖 学习目标</kbd>

1、梳理 Git 核心考点，解决实战中高频问题

<kbd>🧠 核心知识点</kbd>

高频面试题：

1、Git reset 三种模式的差异

> --soft --mixed --hard,第一种只回退 git commit
>
> 第二种回退 git add
>
> 第三种直接回退到上一个版本(谨慎使用)

2、merge vs rebase 的区别与适用场景

> merge 相当于把两个分支合并一起
>
> rebase 相当于基于新的分支上 合入自己的功能
>
> merge 适用于大部分场景
>
> rebase 适用于自己本地小功能，不影响他人的情况下。

3、如何恢复误删的提交 / 分支

> Git 不会立刻彻底删除任何提交/分支，只是标记为不可达；
>
> 而 git reflog 会记录你本地仓库的所有操作记录，这是恢复的救命稻草，哪怕你用 git reset --hard 删了提交、用 git branch -D 删了分支，都能通过 reflog 找回
>
> git reflog 找到彻底删除操作的前一个分支哈希
>
> git checkout -b recover-login d4e6f49 回到这个哈希
>
> git log --oneline 验证结果

4、合并冲突的解决思路

> 1、识别冲突：明确是哪里冲突，是什么类型的冲突
>
> 2、分析冲突：明确冲突双方的来源和修改意图
>
> 3、解决冲突：按策略合并，删净冲突标记
>
> 4、验证冲突解决：执行代码，运行项目或者执行单元测试，确保冲突处代码无语法错误、功能正常；
>
> 5、完成合并：提交解决结果

<kbd>实战踩坑</kbd>

1、强制推送导致的代码丢失

2、变基已推送分支的风险

3、大型仓库的 Git 优化（浅克隆、gc）

<kbd>🔬 实操任务</kbd>

1、整理自己的 Git 操作笔记，总结高频问题的解决方案

2、模拟大型仓库操作：用 git clone --depth 1 浅克隆仓库，减少克隆时间
