# Git Branching & Conventional Commits for Developers 开发者的 Git 分支与提交规范

**Applies to:** any Git project (platform-independent 平台无关) · **Difficulty:** beginner-intermediate · **Time:** ~20 min

> 说明：本篇为开发者向通用实践整理，与具体云平台无关；文末附一个把 Git 直接用于云服务器部署的衔接章节。

Why does this matter? Clear branches and readable commit history make code review easier, releases predictable, and `git log` actually useful six months later.

清晰的分支与提交历史让 code review 更顺畅、发版更可预期，也让半年后的 `git log` 真正可读。

## 1. Pick a branching style 选择分支风格

**Trunk-based（推荐中小团队/持续交付）：**

```bash
git switch -c feat/add-webhook-retries   # 从 main 切短生命周期分支
# ...commit, push, open PR...
git switch main && git pull               # 合并后尽快同步
```

**Git Flow（适合有明确版本发布节奏的项目）：** 长期分支 `main`（生产）+ `develop`（集成），发布用 `release/x.y.z`，紧急修复用 `hotfix/*`。

选型原则：发布越频繁，分支越短；团队越大，规范越要写进 CONTRIBUTING.md。

## 2. Conventional Commits 提交信息规范

Format 格式：`<type>(<scope>): <short description>`

| Type | 用途 | Example 示例 |
|---|---|---|
| `feat` | 新功能 | `feat(api): add pagination to /vps list` |
| `fix` | 修复 | `fix(auth): prevent token reuse on retry` |
| `docs` | 仅文档 | `docs: expand ssh hardening guide` |
| `chore` | 构建/杂项 | `chore: bump lint to v9` |
| `refactor` | 无行为变化 | `refactor: extract billing client` |

破坏性变更在描述后加 `!` 并附 `BREAKING CHANGE:` 正文说明。

```bash
git commit -m "fix(auth): prevent token reuse on retry"
```

## 3. Semantic Versioning 语义化版本

`vMAJOR.MINOR.PATCH`：`feat` → MINOR，`fix` → PATCH，破坏性 → MAJOR。发版时打 tag 并写 release notes：

```bash
git tag -a v1.4.0 -m "Release 1.4.0: webhook retries"
git push origin v1.4.0
```

## 4. 与云服务器的衔接：把实例当部署目标 Tying it to your server

这套流程最直接的收益场景之一：**在你的云实例上做简单部署**。任何一台 Linux 服务器（比如你已开通的 RakSmart VPS/独立服务器）都可以作为部署目标：

```bash
# 服务器上建裸仓库
git init --bare /srv/git/myapp.git

# 本地推送
git remote add deploy deploy@YOUR_SERVER_IP:/srv/git/myapp.git
git push deploy main

# 服务器上检出工作副本（可选 post-receive 钩子自动部署）
git --work-tree=/var/www/myapp --git-dir=/srv/git/myapp.git checkout -f main
```

进阶可用 GitHub Actions 在 push 时 SSH 到服务器执行上面的命令，实现推送即部署。

## ✅ Verify 自查

```bash
git log --oneline          # 每行一条可读提交
git branch --merged        # 确认可删的已合并分支
```

---
**遇到问题：** 开 issue 附 `git log --oneline -5` 输出与你的 Git 版本（`git --version`）。
