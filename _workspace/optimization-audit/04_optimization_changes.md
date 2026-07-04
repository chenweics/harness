# Optimization Changes

日期: 2026-07-03

## 用户请求

确认是否有优化的必要，是的话直接优化。

## 判断

有优化必要。上一轮审计确认 3 个 P1 问题：

1. `harness` 与 `optimization-audit` 触发边界竞争。
2. `.claude-plugin/` 作为运行时信号的语义不一致。
3. `docs/quickstart.md` 的 OpenCode 后续步骤仍混入 Claude Code 验证路径。

本轮已直接执行这些高优先级优化，并补充一个实际运行中暴露的 P2 问题：subagent 返回成功但未写入报告文件时，orchestrator 必须检查和处理。

## 已修改文件

| 文件 | 改动 |
|------|------|
| `AGENTS.md` | 收窄 `harness` 触发边界；声明本仓库优化/审核走 `optimization-audit`；说明 `.claude-plugin/` 是发布包信号；登记 `/optimization-audit` 入口和变更记录。 |
| `.opencode/commands/harness.md` | 改为中文优先 description；增加请求分类规则；把本仓库优化/发布前检查/OpenCode runtime 审计转交 `optimization-audit`。 |
| `.opencode/commands/optimization-audit.md` | 新增明确命令入口，绑定 `optimization-audit-orchestrator`。 |
| `skills/harness/SKILL.md` | 收窄 description 为目标项目 harness；补充 `.claude-plugin/` 发布包信号规则。 |
| `skills/harness/references/runtime-adapters.md` | 统一 runtime detection：`.claude-plugin/` 只在 Claude plugin/marketplace/Claude Code release 请求中作为目标信号。 |
| `docs/quickstart.md` | 拆分 OpenCode 后续验证路径；补充 OpenCode 重启说明；避免 OpenCode 用户被引导到 Claude Code 实验 flag。 |
| `.opencode/agents/optimization-audit-orchestrator.md` | 增强文件交接：subagent 返回后检查报告文件存在、非空和必要章节。 |
| `.opencode/skills/optimization-audit/SKILL.md` | 增加 `/optimization-audit` 入口说明；扩展 trigger/near-miss prompts；强化失败处理。 |

## 验证

| 检查 | 结果 |
|------|------|
| `opencode.json` JSON 解析 | 通过，输出 `opencode.json valid`。 |
| `.opencode/commands/*.md` | 发现 `harness.md` 和 `optimization-audit.md`，frontmatter 有 description 和 agent。 |
| `.opencode/agents/*.md` | 发现 5 个 agent 文件。 |
| `.opencode/skills/**/SKILL.md` | 发现 `optimization-audit/SKILL.md`。 |
| OpenCode 运行时边界 | `.opencode/` 下未发现 `TeamCreate`、`SendMessage`、`TaskCreate`。 |

## 剩余风险

1. 未启动新的 OpenCode 会话做端到端命令触发测试。配置类文件需要重启 OpenCode 后才会加载。
2. `.opencode/commands/*.md` 的 `agent` frontmatter 形态按当前 OpenCode 文档摘要使用，发布前仍可用本机 OpenCode CLI 做一次实际命令验证。

## Command 路径修复

日期: 2026-07-03

用户请求：启动修复。

本轮已把 OpenCode command 入口从旧单数目录迁移到官方复数目录：

| 文件 | 改动 |
|------|------|
| `.opencode/commands/harness.md` | 新增官方路径下的 `/harness` command 文件。 |
| `.opencode/commands/optimization-audit.md` | 新增官方路径下的 `/optimization-audit` command 文件，并把 scope 改为 `.opencode/commands`。 |
| `.opencode/command/` | 删除旧单数目录中的两个 command 文件，并移除空目录。 |
| `AGENTS.md` | OpenCode 运行时约定改为 `.opencode/commands/{name}.md`，并补充变更记录。 |
| `.opencode/agents/opencode-runtime-reviewer.md` | 审计范围改为 `.opencode/commands`。 |
| `.opencode/skills/optimization-audit/SKILL.md` | 测试 prompt 改为 `.opencode/commands`。 |
| `skills/harness/SKILL.md` | Phase 6 结构验证改为 `.opencode/commands/`。 |
| `skills/harness/references/runtime-adapters.md` | 文件映射改为 `.opencode/commands/{name}.md`，并补充 OpenCode command 模板。 |
| README、CHANGELOG、docs | 将活动文档中的 `.opencode/command/` 路径改为 `.opencode/commands/`。 |

验证结果：`opencode.json` 可解析；`.opencode/commands/` 存在且两个 command 文件包含 `description` 和 `agent`；`.opencode/command/` 已不存在；排除 `_workspace/` 历史审计报告后，活动文件未发现 `.opencode/command` 旧路径。

## 发布闭合修复

日期: 2026-07-03

用户请求：继续。

本轮继续处理发布/文档闭合问题，把 OpenCode 迁移从未发布叙述闭合为明确版本，并统一 Claude Code plugin 兼容入口与 OpenCode 本地入口。

| 文件 | 改动 |
|------|------|
| `CHANGELOG.md` | 将 OpenCode runtime 迁移段落闭合为 `1.3.0 - 2026-07-03`。 |
| `README.md`、`README_KO.md`、`README_JA.md` | README badge 升级到 `1.3.0`；安装命令统一为 `harness@harness-marketplace`；OpenCode 安装段补充 `.claude-plugin/` 仅为 Claude Code 发布面；结构和输出示例同步 `.opencode/commands/`。 |
| `.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json` | 版本同步到 `1.3.0`。 |
| `docs/quickstart.md` | Claude Code 安装、FAQ 和 OpenCode local project mode 说明同步。 |
| `index.html` | 站点用例、workflow、安装命令和 i18n 文案同步为 Claude Code + OpenCode。 |
| `privacy.html` | short version 改为 local Claude Code or OpenCode runtime environment，并更新日期。 |

验证结果：UTF-8 JSON 解析通过；活动文件未发现旧 `Version-1.2.0` badge 或 manifest 版本、旧 plugin install 命令、旧 `.opencode/command` 路径、privacy 页旧 Claude-only short version。历史 changelog 和 `_workspace/` 旧审计记录保留原始版本和旧状态描述。

## QA Reference 分流修复

日期: 2026-07-03

用户请求：继续。

本轮处理 Harness QA reference 的运行时分流问题，避免 OpenCode QA agent 继承 Claude Code 的 `general-purpose`、`Explore` 和 `## 团队通信协议` 模板。

| 文件 | 改动 |
|------|------|
| `skills/harness/SKILL.md` | QA agent 规则改为运行时分流：Claude Code 使用 `general-purpose`，OpenCode 使用 `.opencode/agents/{name}.md` + `mode: subagent` + `_workspace/` 文件交接。 |
| `skills/harness/SKILL.md` | Phase 6 和产物检查清单增加 OpenCode 禁用项：`TaskUpdate`、`TeamDelete`、`## 团队通信协议`。 |
| `skills/harness/references/qa-agent-guide.md` | 将单一 QA 模板拆为 Claude Code QA agent 模板和 OpenCode QA agent 模板；OpenCode 模板使用 `## 文件协作协议`。 |
| `skills/harness/references/runtime-adapters.md` | OpenCode 输出规则补充禁止 `TaskUpdate`、`TeamDelete` 和 `## 团队通信协议`。 |
| `skills/harness/references/skill-writing-guide.md` | OpenCode skill 写作注意事项同步完整禁用项。 |

验证结果：无条件 `QA agent 使用 general-purpose` 规则已消失；OpenCode QA 模板包含 `mode: subagent` 和 `## 文件协作协议`；`.opencode/` 产物扫描未发现 Claude-only team primitives 或 `团队通信协议`。

## Reference 运行时边界修复

日期: 2026-07-03

用户请求：继续。

本轮处理 reference 中 “Agent Teams 默认模式” 的残留表述，避免 OpenCode 生成路径先套用 Claude Code Agent Teams 再补丁式转换。

| 文件 | 改动 |
|------|------|
| `skills/harness/references/agent-design-patterns.md` | 将 Agent Teams 标题改为 `Claude Code Agent Teams，Claude Code 优先模式`；模式选择决策树改为先判断目标运行时，OpenCode 直接导向 OpenCode orchestration。 |
| `skills/harness/references/orchestrator-template.md` | 顶部模板选择改为运行时优先；模板 D 作为 OpenCode 入口；模板 A/C 明确限定为 Claude Code。 |
| `skills/harness/references/orchestrator-template.md` | OpenCode 模板和写作原则补齐禁用项：`TaskUpdate`、`TeamDelete`、`## 团队通信协议`。 |
| `skills/harness/references/team-examples.md` | Agent Teams 示例标题和执行模式标为 `Claude Code Agent Teams`；OpenCode 示例禁用项补齐。 |

验证结果：`skills/harness/references/**` 未发现未限定运行时的 Agent Teams 默认表述；`.opencode/` 产物扫描未发现 Claude-only team primitives 或 `团队通信协议`；`opencode.json` 仍可解析。
