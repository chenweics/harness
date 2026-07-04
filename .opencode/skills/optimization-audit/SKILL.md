---
name: optimization-audit
description: "优化与审核、代码审查、发布前检查、OpenCode 配置审计、Harness skill 审核、文档一致性检查时必须使用。用户说重新执行、再次运行、更新、修改、补充、只重做某部分、基于之前结果改进时也使用。"
compatibility: opencode
---

# Optimization Audit

本 skill 用于本仓库的优化与审核团队。它把用户的审计或优化请求路由给 `.opencode/agents/` 中的专业 agents，并通过 `_workspace/optimization-audit/` 保存中间产物。

## 使用场景

在以下请求中使用本 skill：

1. “审核这个项目”“代码审查”“发布前检查”。
2. “优化这个 harness”“找出维护风险”“配置一致性检查”。
3. “检查 OpenCode agents/skills/AGENTS.md/opencode.json”。
4. “检查 Harness skill、reference、QA 指南、orchestrator 模板”。
5. “重新执行”“只重做 OpenCode 配置审核”“基于之前结果改进”。

不要在普通问答、单文件解释、无需项目审计的泛泛建议中使用本 skill。

## 团队入口

首选入口是 `optimization-audit-orchestrator` primary agent。主 agent 负责创建任务文件、调用 subagents、整合报告，并在用户明确要求时执行最小修复。

OpenCode 中也可以使用 `/optimization-audit {请求}` 明确触发本团队，避免与 `/harness` 的目标项目 harness 构建入口混淆。

## 团队成员

| Agent | 负责范围 | 输出 |
|-------|----------|------|
| `harness-skill-auditor` | Harness skill、reference、生成规则、运行时边界 | `_workspace/optimization-audit/01_harness_skill_audit.md` |
| `opencode-runtime-reviewer` | `opencode.json`、`AGENTS.md`、`.opencode/agents`、`.opencode/skills`、commands | `_workspace/optimization-audit/01_opencode_runtime_audit.md` |
| `release-docs-reviewer` | README、docs、CHANGELOG、plugin manifest、站点文案 | `_workspace/optimization-audit/01_release_docs_audit.md` |
| `quality-optimizer` | 去重、排序、最小改动计划、验证矩阵 | `_workspace/optimization-audit/02_optimization_plan.md` |

## 工作流

### Phase 0: 判断执行类型

检查用户请求和 `_workspace/optimization-audit/`：

1. 初次执行：创建完整审计任务。
2. 局部重跑：读取旧报告，只调用相关 agent。
3. 新目标：保留旧报告，写入新的输入摘要。
4. 修复请求：先生成或读取优化计划，再执行小范围改动。

### Phase 1: 记录输入

写入 `_workspace/optimization-audit/00_input.md`，包含：

1. 用户原始请求。
2. 运行时选择：OpenCode。
3. 审核范围。
4. 是否允许修改文件。
5. 当前已知风险或用户限制。

写入 `_workspace/optimization-audit/tasks.md`，列出 agent、输入文件和输出路径。

### Phase 2: 专家审计

按范围调用 subagents。互不依赖的审计可以并行执行。每个 subagent 必须输出 Markdown 报告，并把无法验证的内容明确列为未验证项。

每个 subagent 返回后，检查目标报告文件是否存在、非空，并包含“摘要”和“未验证项”章节。文件缺失、为空或缺少必要章节时，重试一次；再次失败时，主流程记录缺口并继续整合可用报告。

### Phase 3: 整合优化计划

调用 `quality-optimizer` 读取所有审计报告，生成 `02_optimization_plan.md`。计划中每个立即处理项必须有目标文件和验证方式。

### Phase 4: 执行或汇报

如果用户只要求审核，直接汇报结论。如果用户要求优化或修复，按计划执行最小改动，并把验证结果写入 `03_verification.md`。

## 质量标准

1. 发现必须可定位到文件或明确的项目表面。
2. 高严重度只给会影响启动、触发、发布或用户操作的事项。
3. 审核要做跨文件比较，例如 README 与 docs、manifest 与 CHANGELOG、`opencode.json` 与实际 skill 路径。
4. 不做无关重构，不回退用户已有修改。
5. 中文请求的最终回复使用中文；machine identifiers 保持 lowercase-hyphen ASCII。

## 验证要求

配置或修复后至少检查：

1. `.opencode/agents/*.md` 存在且包含 `mode` 和 `description`。
2. `.opencode/skills/*/SKILL.md` 的目录名与 `name` 一致。
3. `opencode.json` 是可解析 JSON，保留 `$schema`。
4. `skills.paths` 能发现 `skills/harness` 和 `.opencode/skills`。
5. `AGENTS.md` 包含最小触发指针和变更记录。
6. OpenCode 项目产物不写入其他运行时的团队通信原语。

## 测试 Prompts

应该触发：

1. “审核这个项目的 OpenCode harness 配置，并给出优化建议。”
2. “为当前 Harness 项目做发布前检查。”
3. “基于之前结果，只重做文档一致性审核。”
4. “优化这个项目的 agents/skills 团队配置。”
5. “重新执行 optimization-audit，只检查 AGENTS.md 和 opencode.json。”
6. “检查本仓库 Harness skill 和 references 是否一致。”
7. “为这个仓库做 Claude plugin manifest 与 README 的发布一致性审核。”
8. “修复上一轮优化审核发现的 P1 问题。”
9. “只补充 OpenCode runtime 配置审计报告。”
10. “审查 `.opencode/commands`、`.opencode/agents`、`.opencode/skills` 是否同步。”

不应触发：

1. “解释 README 第一段是什么意思。”
2. “帮我写一个 Fibonacci 函数。”
3. “读取某个图片文件的尺寸。”
4. “介绍 OpenCode 是什么，不需要检查本项目。”
5. “为另一个目标项目配置一个客服 agent team。”
6. “迁移某个项目的 Claude Code harness 到 OpenCode。”
7. “设计一个新的风险评估 agent team。”
8. “只修改 README 的一句措辞，不需要审核项目配置。”
9. “给我讲解 harness 的六种架构模式。”
10. “创建一个普通 OpenCode command 示例，不涉及本仓库审计。”

## 失败处理

1. 某个 subagent 输出缺失、为空或缺少必要章节时重试一次。
2. 再次失败时继续整合已有报告，并在最终回复中说明缺失范围和是否由主流程补写。
3. 发现相互冲突的结论时保留来源，由 orchestrator 给出最终判断。
4. 需要外部网络、发布凭据或用户确认时，不擅自执行，只记录阻塞点。
