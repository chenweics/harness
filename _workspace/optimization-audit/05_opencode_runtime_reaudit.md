# OpenCode Runtime Re-audit

日期: 2026-07-04

## 摘要

本次基于当前工作树复查 OpenCode runtime 迁移状态，并已读取 `_workspace/optimization-audit/00_input.md` 与 `_workspace/optimization-audit/tasks.md`。

结论：runtime 层未发现仍会阻断 OpenCode 迁移的项目。`opencode.json` 可解析，保留 `$schema: "https://opencode.ai/config.json"`，只使用当前 schema 支持的 `$schema`、`instructions`、`skills.paths` 字段，且没有项目级默认 `model` 或 `provider`。`skills.paths` 覆盖 `skills` 和 `.opencode/skills`，可发现 `skills/harness/SKILL.md` 与 `.opencode/skills/optimization-audit/SKILL.md`。

旧 `.opencode/command/` 已移除；项目 slash commands 位于官方项目路径 `.opencode/commands/`，当前有 `.opencode/commands/harness.md` 和 `.opencode/commands/optimization-audit.md`。`.opencode/agents/*.md` 与 `.opencode/skills/*/SKILL.md` 的 frontmatter 静态检查通过。

`.opencode/**` 与 `AGENTS.md` 中未发现 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete`、`run_in_background`、`subagent_type`、`TodoWrite`、`MultiEdit`、`Task tool` 或 `## 团队通信协议` 等 Claude-only / Claude Code Agent Teams primitives。存在的 Claude Code 文字均用于运行时边界说明、迁移说明或发布面说明，不构成 OpenCode runtime 阻断。

## 发现

### 启动风险

| 严重度 | 文件/表面 | 发现 | 结论 |
|--------|-----------|------|------|
| 无 | `opencode.json` | JSON 解析通过；字段为 `$schema`、`instructions`、`skills.paths`；未设置 `model` 或 `provider`。 | 无启动阻断项。 |
| 无 | `opencode.json` -> `skills.paths` | `paths` 为数组，包含 `skills` 和 `.opencode/skills`；`skills/harness/SKILL.md`、`.opencode/skills/optimization-audit/SKILL.md` 均存在。 | skill discovery 路径闭合。 |
| 无 | `.opencode/agents/*.md` | 5 个 agent 文件名均为 lowercase-hyphen ASCII；frontmatter 均包含 `description` 与 `mode`；`mode` 为 `primary` 或 `subagent`。 | agent frontmatter 完整。 |
| 无 | `.opencode/skills/optimization-audit/SKILL.md` | frontmatter 包含 `name: optimization-audit`、`description`、`compatibility: opencode`；目录名与 `name` 一致。 | skill frontmatter 完整。 |

### 触发风险

| 严重度 | 文件/表面 | 发现 | 结论 |
|--------|-----------|------|------|
| 无 | `.opencode/commands/` | 官方项目 command 目录存在，包含 `harness.md` 与 `optimization-audit.md`；两者 frontmatter 均有 `description` 和 `agent`。 | slash command 路径已迁移到官方复数目录。 |
| 无 | `.opencode/command/` | 目录不存在；排除 `_workspace/` 历史报告后，活动文件未发现旧 `.opencode/command/` 路径。 | 旧单数 command 路径已移除。 |
| 无 | `.opencode/commands/*.md` | 两个 command 都把 `$ARGUMENTS` 放在 `User request` 语境下；`/harness` 会先分类请求，`/optimization-audit` 明确绑定 `optimization-audit-orchestrator`。 | `$ARGUMENTS` 语义清晰，未见触发冲突。 |
| 无 | `AGENTS.md` | 包含 `harness` 与 `optimization-audit` 的触发分流、OpenCode runtime 路径约定、命名约定和变更记录；未复制完整 agent/skill roster。 | 指针文档职责保持轻量。 |

### 维护风险

| 严重度 | 文件/表面 | 发现 | 建议 |
|--------|-----------|------|------|
| 低 | `skills/harness/SKILL.md` | 该 skill 通过 `skills.paths` 可被 OpenCode 发现，并包含 Claude Code Agent Teams primitives 的运行时说明；当前文本已明确这些 primitives 属于 Claude Code，并禁止 OpenCode 产物宣称支持 `TeamCreate`、`SendMessage`、`TaskCreate` 等。 | 不构成 runtime 阻断；后续修改 Harness skill/references 时继续把 Claude-only primitive 扫描作为必做验证。 |
| 低 | `.opencode/commands/*.md` | `agent` frontmatter 静态上与当前 OpenCode command/agent 概念一致，且 `optimization-audit-orchestrator` 是现有 primary agent；但本次未通过 OpenCode TUI/CLI 实际加载命令列表。 | 发布前或交付前重启 OpenCode 后确认 `/harness` 与 `/optimization-audit` 可见并能路由到预期 agent。 |

## 结论

OpenCode runtime 层当前没有仍需阻断迁移的项目级问题。

已闭合的关键项包括：`opencode.json` schema 与 discovery 路径、`.opencode/agents` frontmatter、`.opencode/skills` frontmatter、旧 `.opencode/command/` 移除、slash commands 位于 `.opencode/commands/`、以及 `.opencode/**` 中无 Claude-only team primitives。

剩余事项不是迁移阻断，而是端到端加载验证：需要在新的 OpenCode 会话中确认 `/harness` 与 `/optimization-audit` 是否出现在命令列表，并实际触发一次路由。

## 未验证项

1. 未启动 OpenCode TUI/CLI，未实际确认 `/harness`、`/optimization-audit` 在命令列表中可见。
2. 未用 OpenCode 自身解析 agent、skill、command frontmatter；本次为静态文件检查、schema 字段对照和 Node JSON 解析。
3. 未检查用户全局 OpenCode 配置、全局 skills、全局 commands 或其他机器环境。
4. 未重新生成一个样例 OpenCode harness 来验证 `skills/harness` 的端到端生成路径。
