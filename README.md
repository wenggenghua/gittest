# gittest

一个用于练习和演示 Git / GitHub 工作流的示例仓库。

## 内容

- `README.md` — 项目说明
- `.gitignore` — 常见忽略规则
- `.claude/skills/` — 已安装的 Superpowers skills（见下）

## Superpowers Skills

本仓库内置了 [Superpowers](https://github.com/obra/superpowers)（Agentic skills framework）的 skills，作为**项目级 skills** 安装在 `.claude/skills/` 下。

- 来源：`obra/superpowers` v7.1.0（commit `522986dabe61efd8bee711a6ffe30df679cf6195`，2026-12-31 获取）
- 许可：MIT License（见 `.claude/skills/LICENSE`）
- 自动触发：`.claude/settings.json` 配置了 `SessionStart` hook（`.claude/hooks/`），会话开始时会注入 `using-superpowers` 引导
- 与上游的差异：去掉了 `superpowers:` 名称前缀引用，改为项目级 skill 名；`session-start` 适配了项目级 `.claude/` 路径

| Skill | 用途 |
| --- | --- |
| `brainstorming` | 动手前先澄清需求、产出设计 |
| `writing-plans` | 编写可执行的实施计划 |
| `executing-plans` | 在当前会话内按计划执行 |
| `subagent-driven-development` | 每个任务派发给独立子代理并审查 |
| `test-driven-development` | RED-GREEN-REFACTOR 测试驱动开发 |
| `systematic-debugging` | 四阶段根因排查 |
| `verification-before-completion` | 完成前先验证 |
| `requesting-code-review` / `receiving-code-review` | 代码审查的发起与回应 |
| `using-git-worktrees` | 使用 git worktree 隔离开发 |
| `finishing-a-development-branch` | 分支收尾（合并 / PR） |
| `dispatching-parallel-agents` | 并行子代理工作流 |
| `using-superpowers` | Skills 系统入口说明 |
| `writing-skills` | 编写新 skill 的最佳实践 |
| `diagnosing-superpowers` | 排查 skill 未按预期工作的问题 |

## 快速开始

```bash
git clone https://github.com/wenggenghua/gittest.git
cd gittest
```

## 更新记录

- 2026-12-30：创建仓库并完成首次提交
- 2026-12-30：更新 README，添加更新记录
- 2026-12-31：安装 Superpowers skills（v7.1.0）到 `.claude/skills/`，并配置 SessionStart 自动触发 hook
