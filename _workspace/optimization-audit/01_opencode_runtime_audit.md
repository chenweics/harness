# OpenCode Runtime Audit

## 摘要

Runtime 层结论：当前仓库还不能判定为“完全迁移到 OpenCode 兼容模式”。核心启动面已经兼容：`opencode.json` 可解析，保留 `$schema: "https://opencode.ai/config.json"`，只使用当前 schema 支持的 `$schema`、`instructions`、`skills.paths` 字段，且没有默认设置 `model` 或 `provider`。`skills.paths` 覆盖 `skills/harness/SKILL.md` 与 `.opencode/skills/optimization-audit/SKILL.md`；`.opencode/agents/*.md` 均为 lowercase-hyphen ASCII 文件名，frontmatter 包含有效 `description` 和 `mode`；`.opencode/skills/optimization-audit/SKILL.md` 的 `name` 与目录名一致。

未发现会阻断 OpenCode 启动的高风险项，也未发现项目根目录存在会让 OpenCode 误判运行时的旧 `.claude/` 或 `CLAUDE.md`。`.claude-plugin/` 仍存在，但当前 `AGENTS.md` 和 `/harness` command 都把它限定为 Claude plugin 发布包信号；OpenCode 官方 skill discovery 也不把 `.claude-plugin/` 作为项目 skill/agent 目录。

主要缺口是 command 发现路径：当前仓库把 slash command 文件放在 `.opencode/command/`，而 OpenCode 官方 commands 文档使用 `.opencode/commands/`。因此自然语言触发和 skill 发现可用，但 `/harness`、`/optimization-audit` 这类命令入口很可能不能被 OpenCode 自动发现。

## 发现

| 严重度 | 分类 | 文件路径 | 具体原因 | 最小修复建议 |
|--------|------|----------|----------|--------------|
| 高 | 触发风险 / command 发现 | `.opencode/command/harness.md`、`.opencode/command/optimization-audit.md`、`AGENTS.md:20`、`skills/harness/SKILL.md:321` | 当前命令文件位于 `.opencode/command/`，且 `.opencode/commands/` 不存在。Context7 与 `https://opencode.ai/docs/commands` 均说明 Markdown command 应放在 `.opencode/commands/`，文件名成为 slash command 名称。`AGENTS.md` 还声明 OpenCode 可使用 `/optimization-audit {请求}`，所以用户按当前入口操作时可能发现不了命令。 | 将目录统一为 `.opencode/commands/{name}.md`，同步更新 `AGENTS.md`、`skills/harness/SKILL.md` 和相关生成规则；或改为在 `opencode.json` 的 `command` 对象中显式声明 `harness` 与 `optimization-audit`。 |
| 低 | 维护风险 | `.opencode/agents/optimization-audit-orchestrator.md`、`.opencode/skills/optimization-audit/SKILL.md` | 优化审核团队成员、输出路径和阶段职责在 primary agent 与 skill 中各维护一份。当前内容基本一致，但新增或重命名 agent 时容易只改一处，导致触发说明和执行协议漂移。 | 明确一个文件作为 team roster 的主来源；后续改动时把这两个文件列为成组检查项。 |
| 低 | 建议 | `.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json`、`AGENTS.md:25`、`.opencode/command/harness.md:19` | `.claude-plugin/` 是旧 Claude Code 发布面残留，但当前已有隔离说明，且项目根目录没有 `.claude/` 或 `CLAUDE.md`。它目前不构成 OpenCode 启动或发现风险。 | 保留该发布面可以接受；后续文档中继续明确 `.claude-plugin/` 不参与 OpenCode runtime discovery，避免用户把它当作当前运行时信号。 |

## 未验证项

1. 未实际启动 OpenCode TUI，也未端到端确认 `/harness`、`/optimization-audit` 是否出现在命令列表；command 路径结论基于 OpenCode 官方文档、schema 文档和当前目录存在性静态审计。
2. 未检查用户全局 OpenCode 配置、全局 `.claude/skills` 或全局 `.agents/skills`；本报告只覆盖当前仓库会影响 OpenCode 启动、发现和触发的项目级文件。
3. 未修改项目配置文件；本次仅更新本审计报告。
