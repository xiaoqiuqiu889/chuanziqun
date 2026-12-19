# chuanziqun
chuanc
# chuanziqun

chuanc

---

## 一、快速开始（克隆仓库）

将仓库克隆到本地：

```bash
# HTTPS 方式（推荐新手）
git clone [https://github.com/xiaoqiuqiu889/chuanziqun.git](https://github.com/xiaoqiuqiu889/chuanziqun.git)
cd chuanziqun

# 或使用 SSH 方式（需提前在 GitHub 配置 SSH Key）
git clone git@github.com:xiaoqiuqiu889/chuanziqun.git
cd chuanziqun
```

首次使用 Git 建议确认本地身份配置：

```bash
git config user.name "你的名字"
git config user.email "你的邮箱"
```

---

## 二、本地 Agent 接入方法

无论是 IDE 内置 Agent 还是命令行（CLI）Agent，核心都是**在本地克隆好的仓库目录中运行**，并确保本地终端具备 Git 推送权限。

### 1. 准备本地推送权限（二选一）

为了让本地 Agent 能正常拉取代码、创建分支和提 PR，先在终端完成鉴权：

* **方式 A：GitHub CLI（推荐，支持自动提 PR）**
  ```bash
  # 安装 gh 后执行登录，按提示在浏览器完成授权
  gh auth login
  ```
* **方式 B：SSH Key**
  在本地生成密钥并将公钥（`~/.ssh/id_ed25519.pub`）添加到 GitHub `Settings → SSH and GPG keys`。

### 2. 接入常见本地 Agent

* **IDE 类 Agent（Cursor / Trae / Windsurf 等）**
  1. 直接用 IDE 打开本地的 `chuanziqun` 文件夹。
  2. 在对话中明确要求 Agent **在自己的专属分支上开发**，例如：
     > 「切换到我的个人分支 `<你的名字>`，先同步最新 `main`，再开始实现功能。」

* **CLI 类 Agent（Claude Code / Codex / OpenClaw 等）**
  1. 在终端进入项目根目录：
     ```bash
     cd chuanziqun
     ```
  2. 直接在该目录下启动 Agent，Agent 会自动读取当前仓库结构和 Git 状态。
  3. 需要提交或提 PR 时，直接让 Agent 调用本地的 `git` 和 `gh pr create` 命令即可。

### 3. Agent 协作约束（重要）

* **禁止直接推送到 `main` 分支**：所有 Agent 改动必须在各自专属的个人分支完成，经人工 Review 后再合并。
* **敏感信息隔离**：API Key、Token 等配置写入 `.env` 并加入 `.gitignore`，严禁提交到仓库。

---

## 三、分支提交方案（每人一个分支）

为了简化协作并避免多人或多 Agent 并行开发产生冲突，本仓库采用**每人固定维护一个专属分支**的提交方案：所有开发、修复和 Agent 修改都在各自的个人分支上进行，完成后通过 Pull Request 合并到 `main`。

### 1. 分支命名规范

每位成员使用**唯一且固定**的分支名，建议使用英文名、拼音或 GitHub 用户名（不要包含空格或中文）：

| 成员 | 分支名示例 | 说明 |
| :--- | :--- | :--- |
| 成员 A | `xiaoqiu` | 个人专属长期分支 |
| 成员 B | `zhangsan` | 个人专属长期分支 |

> **原则**：只提交到自己的分支，不向他人分支或 `main` 分支直接推送代码。

### 2. 首次创建个人分支

每位成员仅需在第一次参与开发时执行一次：

```bash
# 1. 切回主分支并拉取最新代码
git checkout main
git pull origin main

# 2. 创建并切换到自己的专属分支
git checkout -b 你的名字

# 3. 首次推送分支到远程并建立关联
git push -u origin 你的名字
```

### 3. 日常开发与提交流程

后续每次开发都在自己的专属分支上进行，开发前先同步最新 `main` 以减少冲突：

```bash
# 1. 确保当前在自己的分支
git checkout 你的名字

# 2. 同步最新 main 分支代码
git fetch origin
git merge origin/main

# 3. 开发完成后，查看改动并暂存
git status
git add .

# 4. 提交改动（建议在提交信息中写清改动类型和内容）
git commit -m "feat: 完成 xxx 功能"

# 5. 推送到自己的远程分支
git push
```

### 4. 合并回 `main`（发起 Pull Request）

推送完成后，用以下任意方式将个人分支的改动合并到 `main`：

* **网页端**：打开仓库页面，点击顶部提示的 **Compare & pull request**（或进入 **Pull requests → New pull request**，选择 `base: main` ← `compare: 你的名字`），填写改动说明后提交。
* **命令行（已登录 `gh`）**：
  ```bash
  gh pr create --base main --fill
  ```

待确认无误后点击 **Merge pull request** 即可合并。

> **注意**：合并 PR 时请**保留你的个人分支（不要点击 Delete branch）**，后续继续在该分支同步 `main` 并开发即可。
