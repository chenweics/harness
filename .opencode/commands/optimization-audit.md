---
description: 审核、优化、发布前检查或重跑本仓库的 OpenCode harness 配置与文档一致性。
agent: optimization-audit-orchestrator
---

Use the `optimization-audit` skill for this request.

User request:

`$ARGUMENTS`

Scope:

- Audit or optimize this repository's OpenCode runtime configuration: `opencode.json`, `AGENTS.md`, `.opencode/agents`, `.opencode/skills`, and `.opencode/commands`.
- Audit or optimize this repository's Harness skill and references under `skills/harness/`.
- Audit or optimize release and documentation consistency across README, docs, CHANGELOG, Claude plugin manifest, marketplace metadata, and site files.
- Support follow-up requests such as 重新执行、再次运行、更新、修改、补充、只重做某部分、基于之前结果改进.

For audit-only requests, write reports under `_workspace/optimization-audit/` and do not modify project files. For explicit optimization or repair requests, make the smallest correct changes and verify them.
