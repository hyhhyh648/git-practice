# Git 与 GitHub 连接说明

## 一、本机环境信息
- GitHub 账号：hyhhyh648
- Git 邮箱：hyh2026103162@qq.com
- 连接方式：SSH 密钥（校园网 443 端口不通，22 端口可用）
- 本地 Git 安装目录：`D:\1.software\23.Git\install\Git`
- 私钥位置：`C:\Users\ASUS\.ssh\id_ed25519_new`
- SSH 配置：`C:\Users\ASUS\.ssh\config`
- 远程仓库：`git@github.com:hyhhyh648/git-practice.git`

## 二、Git 全局身份配置
```bash
git config --global user.name "hyhhyh648"
git config --global user.email "hyh2026103162@qq.com"
```

查看配置：
```bash
git config --global --list
```

## 三、SSH 密钥生成（已完成）
```bash
ssh-keygen -t ed25519 -C "hyh2026103162@qq.com"
```
生成后把 `.pub` 公钥内容添加到 GitHub：
https://github.com/settings/keys

## 四、SSH config 配置
文件路径：`C:\Users\ASUS\.ssh\config`
```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_new
  IdentitiesOnly yes
```

## 五、测试 SSH 连接
```bash
ssh -T git@github.com
```
成功返回：
```
Hi hyhhyh648! You've successfully authenticated, but GitHub does not provide shell access.
```

## 六、本地仓库关联远程
```bash
git init
git remote add origin git@github.com:hyhhyh648/git-practice.git
git remote -v
```

切换远程地址（HTTPS 改 SSH）：
```bash
git remote set-url origin git@github.com:hyhhyh648/git-practice.git
```

## 七、首次提交并推送
```bash
git add .
git commit -m "first commit"
git branch -M main
git push -u origin main
```

## 八、日常基础命令
| 操作 | 命令 |
| --- | --- |
| 查看状态 | `git status` |
| 暂存全部更改 | `git add .` |
| 提交版本 | `git commit -m "提交说明"` |
| 推送远程 | `git push` |
| 拉取更新 | `git pull` |
| 查看提交历史 | `git log --oneline` |
| 查看分支 | `git branch` |
| 切换分支 | `git checkout 分支名` |
| 查看远程地址 | `git remote -v` |

## 九、以后新建仓库连接流程
1. GitHub 网页新建空仓库（不要勾选初始化 README）
2. 本地文件夹执行：
```bash
git init
git remote add origin git@github.com:用户名/仓库名.git
git add .
git commit -m "first commit"
git branch -M main
git push -u origin main
```
