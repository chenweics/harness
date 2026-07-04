# Changelog

本项目遵循 [Semantic Versioning](https://semver.org/)。

## [Unreleased]

## [1.3.0] - 2026-07-03

### Added

- 新增 agent/skill 前的重复检查阶段：Phase 3-0、Phase 4-0。
- `references/agent-design-patterns.md` 新增“Agent 复用设计”章节。
- `references/skill-writing-guide.md` 新增“Skill 复用设计”章节。
- **OpenCode 运行时支持**：新增 `opencode.json`、`AGENTS.md`、`.opencode/commands/harness.md`，支持 `.opencode/agents/` 和 `.opencode/skills/` 输出路径。
- **OpenCode 中文路径**：支持中文 prompt，例如 `配置 harness`、`设计智能体团队`，支持中文用户可见 agent/skill 正文，同时保持 machine identifiers 为 lowercase-hyphen ASCII。
- `references/runtime-adapters.md`：记录 Claude Code 与 OpenCode 的文件位置、orchestration primitives、`_workspace/` 文件 handoff 映射。
- `docs/opencode-user-install.md`：新增 OpenCode 用户目录安装指南，覆盖 `~/.config/opencode/skills/harness/` 和可选 `~/.config/opencode/commands/harness.md`。

### Changed

- 在 Phase 选择矩阵中明确 3-0/4-0。
- Phase 2-3 增加复用检查阶段指针。
- 产物检查清单增加 2 个复用检查项。
- Harness 正文和 reference 模板扩展为 runtime-aware：Claude Code 使用 Agent Teams，OpenCode 使用 orchestrator + subagents + 文件 handoff。
- README、docs、site、issue template、manifest 从 Claude Code-only 定位更新为 Claude Code + OpenCode 支持。
- 将主要 skill/reference 文档从韩文翻译为中文，强化 OpenCode 中文优先体验。
- `/harness` OpenCode command 文案改为可全局安装的安全路由：仅在当前项目是 Harness 仓库且 `optimization-audit` 可用时才转交本仓库审计工作流。

---

## [1.2.1] - 2026-04-18

### Fixed

- **版本一致性同步**：README.md / README_KO.md / README_JA.md badge 为 `v1.0.1`，`.claude-plugin/marketplace.json` 为 `1.1.0`，`.claude-plugin/plugin.json` 为 `1.2.0`，三处不一致。现统一为 **v1.2.0**，以 plugin.json 为准。
- **为解决无 tagged release 状态做准备**：制定 v1.0.0 / v1.0.1 / v1.1.0 / v1.2.0 追溯 tag 计划，见 `_workspace/release/audit-2026-04-18.md` §4。

### Added

- **定位声明：“harness factory”**：在 README 顶部引入类别自定义表述，将项目定位为“按领域生成 agents + skills 的 harness factory”，区别于单 agent/prompt framework。
- **CONTRIBUTING.md**：新增贡献指南和 SLA，PR 首次响应 72h，Issue triage 48h，降低社区参与门槛。
- **docs/ 目录**：新增长期文档空间，用于架构、迁移、模式目录等内容，避免 README 过长并提高可检索性。
- **Issue #3 响应策略**：新增社区 issue 的官方响应模板和 triage 流程。

### Changed

- `.claude-plugin/marketplace.json` version: `1.1.0` -> `1.2.0`
- README badges，EN/ZH/JA 三份：`Version-1.0.1` -> `Version-1.2.0`
- **重写 `.claude-plugin/plugin.json` description**：从 `"Agent Team & Skill Architect — Meta-skill that designs..."` 改为 `"The team-architecture factory for Claude Code — a meta-skill that turns a domain description into an agent team and the skills they use, with six pre-defined team-architecture patterns..."`，体现 L3 Meta-Factory 定位。
- **扩展 `.claude-plugin/plugin.json` keywords**：从 5 个扩展到 17 个，新增 `harness-factory`、`team-architecture-factory`、`claude-code-plugin`、`agent-scaffolding`、`multi-agent` 和 6 个模式关键词。

## [1.2.0] - 2026-04-08

### Changed

- **简化 CLAUDE.md 注册策略，去重**：Phase 5-4 从“注册上下文”改为“注册指针”。从 CLAUDE.md 中移除 agent 列表、skill 列表、目录结构和执行规则细节，只保留**触发规则 + 变更记录**。agent/skill 列表由 `.claude/agents/`、`.claude/skills/` 和 orchestrator skill 作为单一事实来源管理。
- **删除 Phase 3/4 临时同步步骤**：降低 CLAUDE.md 同步负担。最终指针注册只在 Phase 5-4 执行一次。
- **重新定义核心原则 3**：从“在 CLAUDE.md 注册 harness 上下文”改为“在 CLAUDE.md 注册 harness 指针”。
- **删除 CLAUDE.md 与 orchestrator 职责分工表**：指针策略简化后，该表不再必要。

### Added

- **Phase 2-1：Hybrid 执行模式**：在 Agent Teams / Sub-agents 外，增加可按 Phase 混合执行的模式。列出常见组合：并行收集 -> 共识整合、team 生成 -> 验证、Phase 间 team 重组。
- **Phase 2-1 执行模式比较表**：提供 team/sub/hybrid 三类特性和 3 步决策顺序。
- **Phase 5-0 Hybrid orchestrator 模式**：要求 hybrid 配置在每个 Phase 顶部标明执行模式。
- **Phase 5-1 基于返回值的数据交接**：为 sub-agent 模式增加结果传递策略，补充既有 message/task/file 策略。
- **Phase 5-1 推荐组合**：增加 sub-agent 和 hybrid 中的数据传递推荐组合。

## [1.1.0] - 2026-04-05

### Added

- **Phase 0：现状审计**：触发后先检查既有 harness 状态，再分流到新建、扩展、运维三类路径。
- **既有扩展 Phase 选择矩阵**：按新增 agent、新增 skill、架构调整明确需要执行的 Phase。
- **Phase 3/4 CLAUDE.md 临时同步**：agent/skill 创建后立即反映到 CLAUDE.md，提升会话中断容错。
- **Phase 5-4：CLAUDE.md harness 上下文注册**：记录 agent team 结构、skill 列表、执行规则、目录结构和变更记录，包含 CLAUDE.md 与 orchestrator 职责分工表。
- **Phase 5-5：后续任务支持**：要求 orchestrator description 包含后续关键词，并通过 Phase 0 上下文检查自动判断初次执行、局部重跑或新执行。
- **Phase 5 orchestrator 修改路径**：扩展既有 harness 时修改原 orchestrator，而不是新建。
- **Phase 7：harness 演化机制**：运行后收集反馈，将反馈类型映射到修改对象，记录变更历史，并触发自动演化。
- **Phase 7-5：运维工作流**：现状审计 -> 渐进修改 -> CLAUDE.md 同步 -> 变更验证。
- **description 运维触发词**：加入“检查 harness”、“审计 harness”、“harness 状态”、“同步 agent/skill”等关键词。
- **强化产物检查清单**：增加 CLAUDE.md 同步完成、变更记录、Phase 0 上下文检查等项目。
- 在 orchestrator 模板中新增 Phase 0 上下文检查，适用于 Agent Teams 和 Sub-agents 模式。
- 在 orchestrator description 模板中增加后续任务关键词指南。

### Changed

- 核心原则从 2 条扩展到 4 条，加入 CLAUDE.md 注册和演化系统。
- **统一“演化日志”为“变更记录”**：全篇统一名称和 4 列 schema：日期、变更内容、对象、原因。
- **Phase 1 Step 3**：改为基于 Phase 0 审计结果分析冲突，减少重复。
- **5-4 CLAUDE.md 模板代码块**：修复嵌套 Markdown 渲染问题，将三反引号改为四反引号。
- **扩展职责分工表**：新增 skill 列表、目录结构、变更记录行。
- **orchestrator 模板**：新增 Phase 0 上下文检查和后续任务关键词指南。

## [1.0.1] - 2026-03-28

### Changed

- 去除 SKILL.md 与 references 之间的重复内容，约从 330 行减少到 285 行。
- Phase 2-1：执行模式比较表和说明移动到 `agent-design-patterns.md`，正文只保留核心原则和指针。
- Phase 2-3：agent 拆分标准从长列表压缩为 4 轴摘要，并指向 `agent-design-patterns.md`。
- Phase 3：agent 定义模板代码块改为必需章节列表和 reference 指针。
- Phase 5-2：错误处理 5 行表改为核心原则和 `orchestrator-template.md` 指针。

## [1.0.0] - 2026-03-27

### Added

- 基于 6 Phase 工作流的 harness 配置 meta-skill。
- 6 种 agent 架构模式：Pipeline、Fan-out/Fan-in、Expert Pool、Producer-Reviewer、Supervisor、Hierarchical Delegation。
- 支持 Agent Teams 和 Sub-agents 执行模式。
- 基于 Progressive Disclosure 的 skill 生成指南。
- orchestrator 模板，包含 Agent Teams 模式和 Sub-agents 模式。
- QA agent 集成指南，基于实际项目中的 7 个 bug 案例。
- skill 测试和评估方法，包括 With-skill vs Without-skill 对比。
- 5 类实战团队配置示例：研究、小说、webtoon、代码审查、迁移。
