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
  2. 在对话中明确要求 Agent **先切分支再改代码**，例如：
     > 「先基于最新 `main` 创建一个 `feat/你的名字-xxx` 分支，再开始实现功能。」

* **CLI 类 Agent（Claude Code / Codex / OpenClaw 等）**
  1. 在终端进入项目根目录：
     ```bash
     cd chuanziqun
     ```
  2. 直接在该目录下启动 Agent，Agent 会自动读取当前仓库结构和 Git 状态。
  3. 需要提交或提 PR 时，直接让 Agent 调用本地的 `git` 和 `gh pr create` 命令即可。

### 3. Agent 协作约束（重要）

* **禁止直接推送到 `main` 分支**：所有 Agent 改动必须在独立分支完成，经人工 Review 后再合并。
* **敏感信息隔离**：API Key、Token 等配置写入 `.env` 并加入 `.gitignore`，严禁提交到仓库。

---

## 三、如何创建并使用自己的分支

为了避免多人或多 Agent 并行开发产生冲突，每次开发新功能或修复问题都应基于最新的 `main` 创建独立分支。

### 1. 分支命名规范

| 类型 | 命名格式 | 示例 |
| :--- | :--- | :--- |
| 新功能开发 | `feat/<你的名字>-<功能简述>` | `feat/xiaoqiu-login` |
| 问题修复 | `fix/<你的名字>-<问题简述>` | `fix/xiaoqiu-timeout` |
| 文档更新 | `docs/<你的名字>-<文档内容>` | `docs/xiaoqiu-readme` |
| Agent 实验分支 | `agent/<任务简述>` | `agent/init-scaffold` |

### 2. 标准操作流程

```bash
# 1. 切回主分支并拉取最新代码
git checkout main
git pull origin main

# 2. 创建并切换到自己的新分支
git checkout -b feat/你的名字-功能名

# 3. 开发完成后，查看改动并暂存
git status
git add .

# 4. 提交改动（建议写清改动类型和内容）
git commit -m "feat: 完成 xxx 功能"

# 5. 首次推送分支到远程并建立关联
git push -u origin feat/你的名字-功能名
```

### 3. 合并回 `main`（发起 Pull Request）

推送完成后，用以下任意方式发起合并请求：

* **网页端**：打开仓库页面，点击顶部提示的 **Compare & pull request**，填写改动说明后提交。
* **命令行（已登录 `gh`）**：
  ```bash
  gh pr create --base main --fill
  ```

待确认无误后点击 **Merge pull request** 即可合并。
