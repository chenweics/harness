# Optimization Audit Tasks

日期: 2026-07-03

## 任务列表

| Agent | 范围 | 输入 | 输出 |
|-------|------|------|------|
| `opencode-runtime-reviewer` | OpenCode runtime 配置、agent/skill/command/frontmatter/schema 兼容性 | `_workspace/optimization-audit/00_input.md`、`opencode.json`、`AGENTS.md`、`.opencode/**` | `_workspace/optimization-audit/01_opencode_runtime_audit.md` |
| `harness-skill-auditor` | Harness skill 与 references 中的 OpenCode/Claude Code 边界、生成规则和旧运行时残留 | `_workspace/optimization-audit/00_input.md`、`skills/harness/SKILL.md`、`skills/harness/references/*.md` | `_workspace/optimization-audit/01_harness_skill_audit.md` |
| `release-docs-reviewer` | README/docs/CHANGELOG/manifest/site 中 OpenCode 迁移表述和 Claude 发布面残留 | `_workspace/optimization-audit/00_input.md`、`README*.md`、`docs/**`、`CHANGELOG.md`、`.claude-plugin/**` | `_workspace/optimization-audit/01_release_docs_audit.md` |
| `quality-optimizer` | 整合迁移完成度结论、剩余风险、最小修复建议 | 三份 `01_*_audit.md` | `_workspace/optimization-audit/02_optimization_plan.md` |

## 执行策略

1. 前三项可并行执行。
2. `quality-optimizer` 依赖前三份报告。
3. 本次只检查并汇报迁移状态，不修改项目配置。

## 最终复跑任务

日期: 2026-07-04

| Agent | 范围 | 输出 |
|-------|------|------|
| `opencode-runtime-reviewer` | 复查 `opencode.json`、`AGENTS.md`、`.opencode/agents`、`.opencode/skills`、`.opencode/commands` 是否可发现且无旧单数 command 路径 | `_workspace/optimization-audit/05_opencode_runtime_reaudit.md` |
| `harness-skill-auditor` | 复查 Harness skill/references 的 OpenCode/Claude Code 边界、QA 分流、command 模板和禁用项 | `_workspace/optimization-audit/05_harness_skill_reaudit.md` |
| `release-docs-reviewer` | 复查 README/docs/CHANGELOG/manifest/site/privacy 的版本、安装命令、运行时叙述和旧路径残留 | `_workspace/optimization-audit/05_release_docs_reaudit.md` |
| `quality-optimizer` | 整合最终迁移状态和剩余修复项 | `_workspace/optimization-audit/06_final_migration_status.md` |

本轮允许按复跑结果执行小范围明确修复，并写入 `_workspace/optimization-audit/07_final_verification.md`。
