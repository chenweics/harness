# Harness Skill Audit

## 摘要

结论：Harness skill 层已经基本迁移到 OpenCode 兼容模式，但还不能判定为完全完成。`skills/harness/SKILL.md` 已明确要求先确认运行时，OpenCode 路径使用 `.opencode/agents/`、`.opencode/skills/`、`AGENTS.md`、`opencode.json*`，默认采用 orchestrator + subagents + `_workspace/` 文件交接，并禁止把 `TeamCreate`、`SendMessage`、`TaskCreate` 当作 OpenCode primitives。

主要缺口集中在 OpenCode command 规则和 QA reference 的运行时分流：当前文档把 command 路径写成 `.opencode/command/`，且没有提供 command 文件模板；QA 指南仍是 Claude Code 风格 agent 模板，可能把 `general-purpose`、`团队通信协议` 等旧约定带入 OpenCode QA agent。旧团队通信原语在主流程中已有禁止规则，但部分 reference 标题仍把 Agent Teams 写成“默认”，存在局部污染风险。

## 发现

以下为已确认问题，按严重度排序。

| 严重度 | 文件 | 问题 | 具体原因 | 影响 | 建议 |
|--------|------|------|----------|------|------|
| 高 | `skills/harness/SKILL.md:281`、`skills/harness/SKILL.md:288`、`skills/harness/SKILL.md:321`、`skills/harness/references/runtime-adapters.md:27` | OpenCode command 生成规则不完整，且路径写成 `.opencode/command/`。 | 本地规则多处提到 command 或 `/harness`，但只说明“有需要时生成 `.opencode/command/`”，没有给出 Markdown command 文件 frontmatter、template 内容、`agent` 绑定或 `opencode.json` 中 `command` 字段的选择规则。Context7 查询到的 OpenCode 官方文档使用 `.opencode/commands/` 目录。 | 生成的 command 可能无法被 OpenCode 发现；`AGENTS.md` 指针若直接建议 `/harness {请求}`，用户可能得到不可用入口。 | 将路径统一为 OpenCode 文档中的 `.opencode/commands/{name}.md`；在 `runtime-adapters.md` 增加 command 模板，至少包含 `description`、可选 `agent`，正文作为 template；明确何时使用 command 文件、何时写 `opencode.json.command`。 |
| 中 | `skills/harness/SKILL.md:117`、`skills/harness/SKILL.md:122`、`skills/harness/references/qa-agent-guide.md:105`、`skills/harness/references/qa-agent-guide.md:113`、`skills/harness/references/qa-agent-guide.md:182`、`skills/harness/references/qa-agent-guide.md:211` | QA 指南没有区分 OpenCode/Claude Code agent 模板。 | `SKILL.md` 对 QA agent 的要求直接指向 `qa-agent-guide.md`；该指南要求 QA agent 使用 `general-purpose`、避免 `Explore`，模板 frontmatter 只有 `name`/`description`，并包含 `## 团队通信协议`。这与 OpenCode agent 必须有 `mode: subagent` 或 `mode: primary`、通过 `_workspace/` 文件协作的规则不一致。 | 生成 OpenCode QA agent 时可能缺少 `mode`，或把团队通信协议/直接通知其他 agent 的旧约定写入 OpenCode 产物。 | 为 QA 指南拆出 `Claude Code` 与 `OpenCode` 两套模板；OpenCode 模板使用 `description` + `mode: subagent`，章节改为 `## 文件协作协议`，输出固定到 `_workspace/`。 |
| 低 | `skills/harness/references/orchestrator-template.md:5`、`skills/harness/references/orchestrator-template.md:14`、`skills/harness/references/agent-design-patterns.md:7`、`skills/harness/references/agent-design-patterns.md:93`、`skills/harness/references/agent-design-patterns.md:104` | 部分 reference 仍把 Agent Teams 表述为“默认模式”，运行时限定不够靠前。 | 主 skill 已在 `SKILL.md:12`、`SKILL.md:60`、`SKILL.md:72` 明确 OpenCode 默认文件化 orchestration，但 reference 中的标题和决策树先出现“Agent Teams，默认模式”，再补充 Claude Code/OpenCode 差异。 | 如果生成时只读取局部 reference，可能过早套用 Claude Code Agent Teams 思路，增加 `TeamCreate`、`SendMessage`、`TaskCreate` 泄漏到 OpenCode 设计稿的概率。 | 将标题改为“Claude Code Agent Teams（Claude Code 默认）”；决策树第一步先判断运行时，OpenCode 分支直接导向 template D。 |

## 风险

1. `team-examples.md` 中 Claude Code team 示例数量远多于 OpenCode 示例，但各示例标题已标明执行模式，且 `team-examples.md:371` 明确 OpenCode 不使用 `TeamCreate`、`SendMessage`、`TaskCreate`。这是污染风险，不是当前已确认缺陷。
2. OpenCode command 路径问题也出现在运行时约定层；本报告按用户范围只审计 `skills/harness/SKILL.md` 和 `skills/harness/references/**`，没有修改项目配置。
3. `runtime-adapters.md:16` 对 `.claude-plugin/` 的解释已经符合 OpenCode 迁移需求：它是 Claude plugin 发布包信号，普通 OpenCode harness 生成/审计不应据此判定为 Claude Code runtime。

## 优化建议

1. 先修 command 规则：统一 `.opencode/commands/`，补充 command 文件模板和 `opencode.json.command` 示例，并把 `/harness` 指针改为“仅当已生成 command 时可用”。
2. QA reference 按运行时拆分模板，避免 OpenCode QA agent 继承 Claude Code 的 `general-purpose`、`Explore`、`团队通信协议` 表述。
3. 在 `agent-design-patterns.md` 和 `orchestrator-template.md` 顶部增加运行时选择入口，让 OpenCode 读者先到 “OpenCode orchestrator + subagents + `_workspace/`”。
4. 在 Phase 6 检查清单中增加一次内容扫描：OpenCode 产物不得包含 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `## 团队通信协议`。

## 未验证项

1. 未启动 OpenCode 本地会话验证 `.opencode/commands/` 与 `opencode.json.command` 的实际发现行为；command 路径判断基于 Context7 返回的 OpenCode 官方文档片段。
2. 未生成新的样例 OpenCode harness 做端到端 dry run，因此未验证这些规则在真实生成产物中的触发稳定性。
3. 未审计 README、CHANGELOG、`.claude-plugin/` 等发布文档面；本轮按用户范围只覆盖 Harness skill 与 references。
