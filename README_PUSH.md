# 推送到 GitHub 指南

本项目已初始化为 Git 仓库。按以下步骤创建远程仓库并推送：

## 1. 在 GitHub 创建空仓库
- 打开 https://github.com/new
- Repository name: 例如 `SegMAN`
- 可见性: Public 或 Private
- 不要勾选初始化 README / .gitignore（本地已存在）

## 2. 绑定远程并推送
将下面命令中的 YOUR_GITHUB_USERNAME 和 REPO_NAME 替换为你的信息：

```bash
cd /stu-1027/SegMAN-main/SegMAN-main
# 设置用户信息（如未设置）
git config user.name "YOUR_GITHUB_USERNAME"
git config user.email "YOUR_EMAIL@example.com"

# 添加远程
git remote add origin git@github.com:YOUR_GITHUB_USERNAME/REPO_NAME.git
# 或使用 HTTPS：
# git remote add origin https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME.git

# 首次提交并推送（如还未提交）
git add -A
git commit -m "chore: initial commit"

git branch -M main
git push -u origin main
```

若使用 SSH 方式需先配置 SSH Key：
```bash
ssh-keygen -t ed25519 -C "YOUR_EMAIL@example.com"
# 一路回车
cat ~/.ssh/id_ed25519.pub
# 将输出的公钥添加到 https://github.com/settings/keys
ssh -T git@github.com
```

## 3. 常用操作
```bash
# 拉取最新代码
git pull --rebase
# 查看远程
git remote -v
# 新建分支
git checkout -b feature/xxx
# 推送分支
git push -u origin feature/xxx
# 打标签
git tag v0.1.0 && git push origin v0.1.0
```

## 4. 忽略文件
`.gitignore` 已包含：
- 训练输出：`outputs/`, `work_dirs/`
- 数据集：`segmentation/data/`
- 编译产物：`*.so`, `kernels/**/build/`
- 虚拟环境：`.venv/` 等

如需上传某些被忽略的文件，可临时使用：
```bash
git add -f path/to/file
```
