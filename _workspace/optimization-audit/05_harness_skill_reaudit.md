# Harness Skill OpenCode Reaudit

## 摘要

本次按当前工作树复查 Harness skill/reference 的 OpenCode 兼容边界，范围来自 `_workspace/optimization-audit/00_input.md:32-38` 和 `_workspace/optimization-audit/tasks.md:24-29`，重点读取 `skills/harness/SKILL.md`、`runtime-adapters.md`、`qa-agent-guide.md`、`agent-design-patterns.md`、`orchestrator-template.md`、`team-examples.md`、`skill-writing-guide.md` 与 `AGENTS.md`。

结论：Harness skill/reference 层未发现仍会阻断 OpenCode 迁移的规则问题。此前的 command 目录、QA 模板分流、OpenCode orchestrator/subagent 文件协作、Agent Teams 运行时限定和 Claude-only primitive 禁用项已基本闭合。仅发现一个非阻断一致性小缺口：`qa-agent-guide.md` 的 OpenCode QA 说明只列出 3 个禁用 primitive，未列全 `TaskUpdate` 和 `TeamDelete`，但主规则和其他 reference 已给出完整禁用清单。

## 发现

| 严重度 | 位置 | 发现 | 影响 | 判断 |
|--------|------|------|------|------|
| 通过 | `skills/harness/references/runtime-adapters.md:107-124`、`skills/harness/SKILL.md:322`、`AGENTS.md:20` | OpenCode command 模板和运行时约定使用 `.opencode/commands/{name}.md`，并说明只有需要稳定 slash-command 入口时才创建 command 文件。 | 旧 `.opencode/command/` 单数路径不再存在于活动 Harness skill/reference 规则中。 | 不构成迁移阻断。 |
| 通过 | `skills/harness/references/qa-agent-guide.md:180-262`、`skills/harness/SKILL.md:117-123` | QA 模板已按 Claude Code/OpenCode 分流：Claude Code 模板保留 `## 团队通信协议`，OpenCode 模板包含 `mode: subagent` 和 `_workspace/` 文件协作协议。 | OpenCode QA agent 不再被默认引向 Claude Code team 通信模型。 | 不构成迁移阻断。 |
| 通过 | `skills/harness/references/runtime-adapters.md:60-89`、`skills/harness/references/agent-design-patterns.md:314-344`、`skills/harness/references/orchestrator-template.md:260-333`、`skills/harness/references/team-examples.md:312-371` | OpenCode agent/orchestrator 模板包含 `mode: subagent` 或 `mode: primary`，并明确通过 `_workspace/` 读取输入、写入产物和整合结果。 | OpenCode 产物路径和协作方式与本仓库 OpenCode 约定一致。 | 不构成迁移阻断。 |
| 通过 | `skills/harness/SKILL.md:12`、`skills/harness/SKILL.md:60-73`、`skills/harness/references/agent-design-patterns.md:91-108`、`skills/harness/references/agent-design-patterns.md:227-236` | “Agent Teams 默认/优先”表述已限定在 Claude Code；同处说明 OpenCode 使用 orchestrator + subagents + `_workspace/` 文件交接。精确搜索未发现未限定运行时的“Agent Teams 默认模式”残留。 | OpenCode 不会被主规则默认引向 Claude Code Agent Teams。 | 不构成迁移阻断。 |
| 通过 | `skills/harness/SKILL.md:423`、`skills/harness/references/runtime-adapters.md:155`、`skills/harness/references/orchestrator-template.md:276`、`skills/harness/references/orchestrator-template.md:346`、`skills/harness/references/agent-design-patterns.md:107`、`skills/harness/references/skill-writing-guide.md:278`、`skills/harness/references/team-examples.md:371` | OpenCode 产物禁用项在主规则和多数 reference 中完整覆盖 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete`、`## 团队通信协议`。 | 禁止把 Claude-only primitives 写入 OpenCode 产物的规则足够明确。 | 不构成迁移阻断。 |
| 低 | `skills/harness/references/qa-agent-guide.md:115` | OpenCode QA 推荐说明只写“不把 `TeamCreate`、`SendMessage`、`TaskCreate` 当作可用工具”，未同步列出 `TaskUpdate` 和 `TeamDelete`。 | 单独读取 QA 指南时，禁用项清单不如主规则完整；但同文件 OpenCode 模板没有使用这些 primitive，且上游规则已完整禁止。 | 非阻断；建议后续统一措辞。 |

## 结论

Harness skill/reference 层当前没有 OpenCode 迁移阻断项。生成路径已经指向 `.opencode/agents/`、`.opencode/skills/`、`AGENTS.md`、`opencode.json` 和必要时的 `.opencode/commands/`；OpenCode 模板使用 `mode: subagent` 或 `mode: primary`，并通过 `_workspace/` 做文件交接；Claude Code Agent Teams 规则与 OpenCode orchestration 规则已分开。

剩余需要处理的只是低风险一致性优化：把 `qa-agent-guide.md:115` 的 OpenCode QA 禁用项扩展为与主规则相同的完整列表，避免未来局部复制模板时遗漏 `TaskUpdate`/`TeamDelete`。

## 未验证项

1. 未启动 OpenCode 本地会话验证 `.opencode/commands/` slash command 的实际发现行为；本次只复查 Harness skill/reference 规则文本。
2. 未重新查询外部 OpenCode 文档或 schema；判断基于当前仓库已落地的运行时约定、模板和历史修复记录。
3. 未复查用户指定范围之外的全部发布文档；本报告只覆盖 Harness skill/reference 与 `AGENTS.md` 中的运行时边界。
