# 上传到 GitHub

本机已创建本地 git 仓库并完成第一次提交。由于当前环境没有安装 GitHub CLI `gh`，自动创建远程 GitHub 仓库需要你完成最后一步。

本地仓库路径：

```text
C:\Users\14925\nexent-campusmind-agent
```

## 方式一：网页创建仓库后推送

1. 打开 GitHub。
2. 点击 `New repository`。
3. 仓库名填写：

```text
nexent-campusmind-agent
```

4. 建议选择 `Public`。
5. 不要勾选自动生成 README、LICENSE、.gitignore，因为本地已经有这些文件。
6. 创建后，GitHub 会给出远程地址。

如果你的 GitHub 用户名是 `YOUR_NAME`，执行：

```powershell
cd C:\Users\14925\nexent-campusmind-agent
git remote add origin https://github.com/YOUR_NAME/nexent-campusmind-agent.git
git branch -M main
git push -u origin main
```

也可以使用本仓库提供的脚本：

```powershell
cd C:\Users\14925\nexent-campusmind-agent
.\scripts\push_after_repo_created.ps1 https://github.com/YOUR_NAME/nexent-campusmind-agent.git
```

## 方式二：安装并登录 GitHub CLI 后自动创建

如果你安装了 GitHub CLI，并已登录：

```powershell
cd C:\Users\14925\nexent-campusmind-agent
gh auth login
gh repo create nexent-campusmind-agent --public --source . --remote origin --push
```

## 推送后要修改的内容

推送成功后，把仓库链接填入：

```text
docs/github_discussion_submission.md
```

替换这一行：

```text
仓库地址：请在创建 GitHub 仓库后替换为你的链接。
```

例如：

```text
仓库地址：https://github.com/YOUR_NAME/nexent-campusmind-agent
```

## 检查远程状态

推送成功后可以执行：

```powershell
git remote -v
git status
```

预期状态：

```text
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```
