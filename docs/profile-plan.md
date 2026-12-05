# `@noble0305` GitHub 主页与仓库规划

## 1. 个人资料（Profile）

- **Display Name**：`Joke`
- **Bio（107 chars）**：
  `8y Backend (Java) → AI Agent Engineering. Building developer workspaces, agent harnesses & minimal tools.`
- **可选中文 Bio（85 chars）**：
  `8年 Java 后端 → AI Agent 工程实践者｜关注 Agent Harness、上下文引擎与极简效率工具`
- **通过 CLI 一键更新命令**（需先授权 `user` scope）：
  ```bash
  gh auth refresh -h github.com -s user
  gh api --method PATCH user \
    -f name="Joke" \
    -f bio="8y Backend (Java) → AI Agent Engineering. Building developer workspaces, agent harnesses & minimal tools."
  ```

## 2. 6 个 Pinned Repositories 编排（网页端 `Customize your pins`）

1. **`herdr-spaces-tree`**（最新活跃 · 2026-12-04）— Herdr 工作台空间树、Handoff v2 与 Antigravity 额度/上下文栏改造套件
2. **`design-kit`**（最新开源 · 2026-12-05）— 完全隔离、按需 `/design-kit` 触发的 Google 设计工作流工具箱
3. **`mini-agent-lab`** — 零重框架手写最小可运行 Agent（ReAct / 双模型路由 / 压缩记忆 / 离线回归评测）
4. **`codar`** — 零依赖代码库架构雷达 & 按 Token 预算打包上下文引擎
5. **`skillforge`** — 跨端 AI Coding Skill 分发 CLI
6. **`code-review-agent`** — 集成 Ruff & Semgrep 的 8 维度 AI 代码审查 Agent

## 3. 仓库元数据优化进度

- [x] `herdr-spaces-tree`：已补充 Description 与 Topics
- [x] `design-kit`：已补充 Topics
- [x] `mini-agent-lab`：已补充 Topics
- [x] `codar`：已补充 Topics
- [x] `skillforge`：已补充 Topics
- [x] `code-review-agent`：已补充 Topics
- [x] `hotfeed` / `daily-recipe-cli`：已补充 Description 与 Topics
- [ ] `test-worktree`：建议确认后归档（Archive）或转私有，减少主页噪点
