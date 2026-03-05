
# Git 常用命令速查表

**最后修改：2025年11月3日**

---

# 一、Git 基本概念

## 1. Git 基本操作流程

```
workspace → add → staging area → commit → local repository → push → remote repository
local repository ← pull/checkout ← workspace
local repository ← fetch/clone ← remote repository
```

---

## 2. Git 文件状态

```
Untracked → (Add the file) → Unmodified → (Edit the file)
Modified → (Stage the file) → Staged → (Commit) → Unmodified

Unmodified ← (Remove the file) ← Untracked
```

---

# 二、创建版本库

Git 有两种方式创建版本库：

1. 克隆已有仓库（推荐）
2. 创建新的仓库

---

## 1. clone

**作用：** 克隆远程仓库

```bash
# 克隆远程仓库
git clone https://github.com/libgit2/libgit2

# 克隆并修改本地目录名称
git clone https://github.com/libgit2/libgit2 mylibgit

# 克隆包含子模块的仓库
git clone --recurse-submodules https://xxx.org/xx/fe.git fe_xxx
```

---

## 2. init

**作用：** 初始化本地仓库

```bash
git init
```

执行后会生成 `.git` 目录。

---

# 三、修改与提交

## 1. add

**作用：** 将文件加入暂存区（staging area）

```bash
git add LICENSE
```

用途：

* 添加新文件
* 添加已修改文件

---

## 2. status

**作用：** 查看当前文件状态

```bash
git status
```

简洁模式：

```bash
git status -s
```

开启颜色高亮：

```bash
git config --global color.status auto
```

---

## 3. commit

**作用：** 将暂存区提交到本地仓库

```bash
git commit -m "Add LICENSE"
```

自动 add 后再 commit：

```bash
git commit -a -m "Add xxx"
```

---

## 4. diff

**作用：** 查看文件变更

```bash
# 工作区 vs 暂存区
git diff LICENSE

# 暂存区 vs 本地仓库
git diff --cached LICENSE

# 工作区 vs 本地仓库
git diff HEAD LICENSE

# 工作区 vs 远程仓库
git diff origin/master LICENSE
```

---

## 5. rm

**作用：** 删除 Git 管理的文件

```bash
# 从暂存区移除
git rm --cached filename

# 删除并提交
git rm file2
```

---

## 6. mv

**作用：** 重命名文件

```bash
git mv old_file new_file
```

需要再次 commit。

---

# 四、查看提交历史

## 1. log

**查看提交历史**

```bash
git log
```

常用格式：

```bash
git log --oneline
git log --oneline --graph
git log --oneline --graph -20
git log --stat
git log -p
```

---

## 2. blame

**查看每一行代码的提交记录**

```bash
git blame setup.sh
```

---

# 五、撤销与补充提交

## 1. reset

**取消暂存**

```bash
git reset HEAD file_a
```

**丢弃所有修改**

```bash
git reset --hard HEAD
```

⚠ 慎用

---

## 2. checkout

恢复文件：

```bash
git checkout HEAD filename
```

---

## 3. revert

撤销某个 commit

```bash
git revert <commit-id>
```

---

## 4. amend

修改上一次提交

```bash
git commit --amend
```

---

## 5. restore

Git 2.23 之后推荐使用

```bash
git restore --staged file_a
git restore file
```

---

# 六、分支与标签

## 1. branch

查看分支：

```bash
git branch
```

创建分支：

```bash
git branch new_branch
```

查看远程分支：

```bash
git branch -r
```

查看所有分支：

```bash
git branch -a
```

切换分支：

```bash
git checkout new_branch
```

---

## 2. tag

查看标签：

```bash
git tag
```

创建标签：

```bash
git tag v1.0
```

创建带注释标签：

```bash
git tag -a v1.0 -m "version 1.0"
```

推送标签：

```bash
git push origin v1.0
```

删除标签：

```bash
git tag -d v1.0
```

删除远程标签：

```bash
git push origin :refs/tags/v1.0
```

---

# 七、远程仓库操作

## 1. remote

查看远程仓库：

```bash
git remote -v
```

添加远程仓库：

```bash
git remote add origin https://github.com/username/repo.git
```

修改 URL：

```bash
git remote set-url origin https://new-url.git
```

---

## 2. fetch

获取远程更新

```bash
git fetch origin
```

不会自动 merge。

---

## 3. pull

拉取并合并远程代码

```bash
git pull origin master
```

更新子模块：

```bash
git submodule update --init --recursive
```

或：

```bash
git pull --recurse-submodules
```

---

## 4. push

推送代码

```bash
git push origin master
```

关联远程分支：

```bash
git push -u origin master
```

推送到不同分支：

```bash
git push origin serverfix:awesomebranch
```

---

# 八、Rebase

Git 合并分支有两种方式：

* merge
* rebase

---

## Merge

```
master
  C1 — C2 — C3
          \
           C4 (experiment)
```

合并：

```bash
git checkout master
git merge experiment
```

会产生新的 merge commit。

---

## Rebase

```
master
  C1 — C2 — C3
               \
                C4 (experiment)
```

操作：

```bash
git checkout experiment
git rebase master
git checkout master
git merge experiment
```

优点：

* 历史记录更整洁
* 没有 merge commit

⚠ 注意：

**不要对已经 push 的提交进行 rebase。**

---

# 九、常用配置

忽略权限变化：

```bash
git config --add core.filemode false
```

缓存认证密码：

```bash
git config --global credential.helper cache
```

---

# 十、常见问题 Q&A

## 1 Git 仓库结构

| 概念                | 说明   |
| ----------------- | ---- |
| workspace         | 工作区  |
| staging area      | 暂存区  |
| local repository  | 本地仓库 |
| remote repository | 远程仓库 |

---

## 2 本地仓库 vs 远程仓库

| 操作     | 含义      |
| ------ | ------- |
| commit | 提交到本地仓库 |
| push   | 上传到远程仓库 |

---

## 3 Git 是否有版本号

Git 使用 **commit ID** 表示版本。

可以通过 **tag** 创建版本号：

```bash
git tag -a Version_0.9 -m "Version 0.9"
```

切换版本：

```bash
git checkout Version_0.9
```

---

## 4 git checkout vs git clone

| 命令       | 作用           |
| -------- | ------------ |
| clone    | 从远程仓库复制一份到本地 |
| checkout | 切换分支或版本      |

---

## 5 git diff 对比关系

| 对比         | 命令                                      |
| ---------- | --------------------------------------- |
| 工作区 vs 远程  | git fetch && git diff origin/<branch>   |
| 暂存区 vs 远程  | git diff --staged origin/<branch>       |
| 本地仓库 vs 远程 | git diff HEAD origin/<branch>           |
| 本地分支 vs 远程 | git diff <local-branch> origin/<branch> |

---

# 推荐学习资料

📚 **《Pro Git》**

Git 官方推荐书籍。

---

如果你愿意，我可以 **把你这三份文档整合成一个完整的技术笔记仓库结构**（很多芯片公司内部 wiki 就是这样组织的），例如：

```
tech-notes/
│
├── git/
│   └── git_commands.md
│
├── soc/
│   ├── soc_memory.md
│   ├── romcode.md
│   └── boot_process.md
│
└── README.md
