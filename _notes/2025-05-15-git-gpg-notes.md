---
layout: post
title: "Git 实用排错与 GPG 签名备忘"
description: "合并整理自早年的 6 篇 Git 与密码学笔记：日常回退、SSH 端口代理、Git LFS 大文件、清空提交历史，以及公钥密码学与 GPG Commit 签名。"
date: 2025-05-15
last_updated: 2026-12-17
kind: tech
tags: [Git, GPG]
giscus_comments: true
author: Arnold
toc:
  sidebar: right
---

这篇笔记合并整理了我 2022–2025 年间写过的 6 篇 Git 与密码学备忘，只保留实际工作里最容易反复查的几类操作：版本回退、SSH 连接排错、大文件处理、彻底清历史以及 GPG 提交签名。

## 一、Git 核心区域与常用回退

Git 仓库分成三个区域：**工作区**（本地文件）→ `git add` → **暂存区**（Index）→ `git commit` → **版本库**（Repository）。大部分撤销操作，本质上都是把改动从后一个区域退回前一个区域：

```bash
# 1. 仅修改了工作区，还没 git add：丢弃工作区修改
git checkout -- <file>
# 或使用较新的写法
git restore <file>

# 2. 已经 git add 到暂存区，还没 commit：撤出暂存区（保留工作区修改）
git reset HEAD <file>
# 或
git restore --staged <file>

# 3. 已经 commit，想回退到上一个版本（保留代码在工作区）
git reset HEAD~1

# 4. 记不清版本号或误删了 commit：用 reflog 找回历史指针
git reflog
git reset <commit_id>
```

常用基础速查：

```bash
# 配置身份
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 查看简洁提交日志
git log --pretty=oneline --abbrev-commit

# 分支创建、切换与合并
git switch -c <branch>     # 创建并切换
git merge <branch>         # 合并到当前分支
git branch -d <branch>     # 删除已合并分支
```

## 二、SSH 连接 GitHub 报错（port 22 / 443）

使用代理工具（如 Clash TUN/TAP 模式）时，常遇到下面两类 SSH 报错：

### 1. `Failed to connect to github.com port 22: Connection refused`

通常是默认 22 端口被阻断或与虚拟网卡冲突。编辑 `~/.ssh/config`（Windows 下为 `C:\Users\<Username>\.ssh\config`），改为走 443 端口：

```sshconfig
Host github.com
  Hostname ssh.github.com
  Port 443
```

### 2. `Failed to connect to github.com port 443: Timed out`

本地开了代理，但 SSH 没走代理。在 `~/.ssh/config` 中加上 `ProxyCommand`（以下假设本地代理端口为 `1086`，按实际修改）：

- **macOS / Linux**：

```sshconfig
Host github.com
  Hostname ssh.github.com
  Port 443
  ProxyCommand nc -v -x 127.0.0.1:1086 %h %p
```

- **Windows**（使用 Git 自带的 `connect`，`-S` 为 SOCKS5，`-H` 为 HTTP）：

```sshconfig
Host github.com
  Hostname ssh.github.com
  Port 443
  ProxyCommand connect -S 127.0.0.1:1086 %h %p
```

## 三、提交大文件与 Git LFS

推送时遇到 `remote: fatal: pack exceeds maximum allowed size`，不要直接硬推：

1. **先撤回已经误提交的大文件 commit**：

```bash
git reset HEAD~1
# 若已连续提交多次，先用 git reflog 找到干净的 commit_id 再 reset
```

2. **启用 Git LFS 追踪大文件并重新提交**：

```bash
git lfs install
git lfs track "*.bin"      # 或具体文件名
git add .gitattributes
git add <大文件>
git commit -m "Track large files with LFS"
git push
```

## 四、彻底清除 GitHub 仓库的 Commit 记录

如果不慎把密钥或隐私信息提交进了公开仓库，需要保留当前代码但清空全部历史记录（注意：敏感凭据本身也应立即吊销轮换）：

```bash
# 1. 新建一个没有历史记录的孤立分支
git checkout --orphan latest_branch

# 2. 添加当前所有文件并提交
git add -A
git commit -m "Initial commit"

# 3. 删除旧主分支（若分支名为 main 请相应替换）
git branch -D master

# 4. 重命名当前分支为原主分支名并强制推送
git branch -m master
git push -f origin master
```

## 五、公钥密码学与 Git GPG 签名

### 公钥密码学与数字签名原理

常见的锁用同一把钥匙开和关；公钥密码学（Public Key Cryptography）则生成一对数学上关联的密钥——**公钥**公开给所有人，**私钥**只留给自己，且无法从公钥反推出私钥。

- **加密通信**：别人用你的公钥加密消息，只有持有私钥的你能解开。
- **数字签名**：你用私钥对消息（或 Git Commit）签名，任何人都能用你的公钥验证这段内容确实出自你手、且在传输中没有被篡改。PGP 是早期商业方案，如今开源社区普遍使用兼容的 **GnuPG（GPG）**。

### 在 Git 中开启 GPG Commit 签名

1. **安装并生成密钥**（从 [GnuPG 官网](https://gnupg.org/download/) 或包管理器安装）：

```bash
gpg --full-generate-key
```

> 邮箱必须与 GitHub 账号中验证过的邮箱一致，否则签名会显示未验证。

2. **查看密钥 ID 并导出公钥粘贴到 GitHub**：

```bash
# 查看密钥 ID（sec 行斜杠后的长字符串）
gpg --list-secret-keys --keyid-format LONG

# 导出 ASCII 格式公钥，粘贴到 GitHub Settings -> SSH and GPG keys
gpg --armor --export <key_id>
```

3. **配置 Git 自动签名**：

```bash
git config --global user.signingkey <key_id>
git config --global commit.gpgsign true
```

若只想单次签名，提交时加 `-S`：`git commit -S -m "..."`。

4. **Windows 环境常见坑**（感谢 [@KanoDeer](https://github.com/YunTianming675) 补充）：

Windows 终端默认调用独立安装的 `GnuPG\bin\gpg.exe`，而 Git 有时会调用自带的 `Git\usr\bin\gpg.exe`，导致提交时报找不到密钥。解决方法是在 Git Bash 里同样导入私钥（`gpg --import private.key`），或用 `git config --global gpg.program "<gpg.exe 路径>"` 统一指定同一个 `gpg.exe`。
