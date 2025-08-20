# GIT-USE
使用指南
好的 👍
 我给你整理一份 **从 0 到熟练的 Git 完整指南**，适合你以后遇到类似 push/pull 冲突时查阅。内容包括安装、配置、常用命令、上传项目到 GitHub，以及常见问题处理。

------

# 🚀 Git 完整指南（从 0 开始）

## 1. 安装 Git

- **Windows**: [下载 Git](https://git-scm.com/download/win) 并安装。

- **Linux**:

  ```bash
  sudo apt update
  sudo apt install git
  ```

- **Mac**:

  ```bash
  brew install git
  ```

------

## 2. 配置 Git（只需做一次）

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
git config --global core.editor "code --wait"   # VSCode 作为默认编辑器，可选
git config --global init.defaultBranch main     # 默认分支改为 main
```

查看配置：

```bash
git config --list
```

------

## 3. 初始化本地仓库

进入你的项目目录：

```bash
cd 项目路径
git init
```

------

## 4. 添加远程仓库

在 GitHub 上新建仓库（例如：`https://github.com/username/repo.git`），然后执行：

```bash
git remote add origin https://github.com/username/repo.git
```

验证是否添加成功：

```bash
git remote -v
```

------

## 5. 常用操作

### 📌 添加文件到暂存区

```bash
git add 文件名        # 添加单个文件
git add .             # 添加所有修改
```

### 📌 提交代码

```bash
git commit -m "提交说明"
```

### 📌 推送到远程仓库

第一次推送（并建立 tracking 关系）：

```bash
git push -u origin main
```

以后推送直接用：

```bash
git push
```

### 📌 拉取远程仓库最新代码

```bash
git pull origin main
```

------

## 6. 常见问题处理

### ❌ 错误：远程有 README，本地推送失败

```bash
git pull origin main --rebase   # 先把远程同步到本地
git push origin main            # 再推送
```

### ❌ 如果要覆盖远程（危险操作）

```bash
git push origin main --force
```

### ❌ 错误：`fatal: The current branch main has no upstream branch.`

说明本地分支没有和远程绑定，解决：

```bash
git push -u origin main
```

------

## 7. 分支管理

### 创建新分支

```bash
git checkout -b feature-branch
```

### 切换分支

```bash
git checkout main
```

### 合并分支

```bash
git merge feature-branch
```

------

## 8. 查看历史 & 状态

```bash
git status         # 查看工作区状态
git log --oneline  # 简洁历史
git diff           # 查看修改
```

------

## 9. .gitignore

在项目根目录创建 `.gitignore`，忽略不需要提交的文件：

```
__pycache__/
*.log
*.tmp
.vscode/
```

------

## 10. 推荐工作流（团队协作）

1. `git pull origin main --rebase` → 确保代码最新
2. 修改代码
3. `git add . && git commit -m "功能描述"`
4. `git push origin main`

------

🔑 **总结**

- 初始化：`git init` + `git remote add origin URL`
- 提交：`git add . && git commit -m "msg"`
- 推送：`git push -u origin main`
- 更新：`git pull origin main --rebase`
- 冲突：手动解决文件冲突 → `git add . && git rebase --continue`

------

要不要我帮你写一个 **“本地已有项目，推送到 GitHub 并避免冲突” 的完整操作脚本**，直接复制就能用？
