# Harness for OpenCode

本仓库提供 Harness meta-skill，用于为目标项目设计 agent team、生成 agents 和 skills，并维护已有 harness。中文是 OpenCode 路径的首选用户界面语言；英文仍保持兼容。

当用户提出以下请求时，加载 `harness` skill：

- 构建、配置、设计或扩展 harness
- 设计智能体团队、agent team、subagent 工作流
- 生成或维护 OpenCode agents/skills
- 检查、审计、同步目标项目已有 harness
- 迁移 Claude Code harness 到 OpenCode

本仓库自身的优化、审核、代码审查、发布前检查、OpenCode 配置一致性检查和基于既有审计结果的重跑请求，使用 `optimization-audit` skill，不走 `harness` skill。

OpenCode 运行时约定：

- 项目级 agents 写入 `.opencode/agents/{name}.md`
- 项目级 skills 写入 `.opencode/skills/{name}/SKILL.md`
- 项目级指令写入 `AGENTS.md`
- 需要命令入口时写入 `.opencode/commands/{name}.md`
- 中间产物保存在 `_workspace/`，用于 agent 之间文件交接和审计追踪

命名约定：文件夹名、agent 名、skill 名和 command 名使用 lowercase-hyphen ASCII，例如 `risk-analyst`、`harness-orchestrator`。用户可见说明、角色定义、流程和测试场景可以使用中文。

如果目标项目同时存在 Claude Code 和 OpenCode 配置，先确认用户要更新哪个运行时。若只存在 OpenCode 配置，默认生成 OpenCode 结构；若只存在 Claude Code 配置，默认生成 Claude Code 结构。`.claude-plugin/` 是本仓库的 Claude plugin 发布包信号；只有用户明确要求 Claude plugin 或 Claude Code 发布面时，才把它作为目标运行时判断依据。

## Harness: 优化与审核团队

**目标:** 为本仓库提供 OpenCode 原生的优化与审核工作流，覆盖 Harness skill、OpenCode 配置、发布文档和质量改进建议。

**触发:** 处理本项目的优化、审核、代码审查、发布前检查、配置一致性检查、重新执行、更新、补充、只重做某部分、基于之前结果改进等请求时，使用 `optimization-audit` skill。OpenCode 可使用 `/optimization-audit {请求}`。简单事实问题可以直接回答。

**变更记录:**
| 日期 | 变更内容 | 对象 | 原因 |
|------|----------|------|------|
| 2026-07-03 | 初始配置优化与审核团队 | `.opencode/agents`、`.opencode/skills`、`AGENTS.md`、`opencode.json` | 用户要求为本项目配置优化与审核团队 |
| 2026-07-03 | 收窄触发边界并登记命令入口 | `AGENTS.md`、`.opencode/commands` | 审计发现 `harness` 与 `optimization-audit` 入口竞争 |
| 2026-07-03 | 修正 OpenCode command 目录 | `.opencode/commands`、`skills/harness/references/runtime-adapters.md` | OpenCode 官方 command 发现路径使用复数 `commands` |
