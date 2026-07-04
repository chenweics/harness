---
description: 构建、扩展、维护或迁移 Harness agent/skill 系统；支持中文 OpenCode prompts。
agent: build
---

Classify the request first.

- Use the `harness` skill when the user wants to build, configure, extend, migrate, or maintain a harness for a target project.
- If the current project is the Harness repository and the `optimization-audit` skill is available, use it instead when the user asks to optimize, audit, code-review, release-check, rerun, update, supplement, or inspect this repository's OpenCode runtime configuration, Harness skill, docs, or previous optimization-audit results.

User request:

`$ARGUMENTS`

Runtime selection:

- Prefer OpenCode when the target project has `opencode.json`, `opencode.jsonc`, `AGENTS.md`, or `.opencode/`.
- Prefer Claude Code when the target project has `CLAUDE.md` or `.claude/`.
- Treat `.claude-plugin/` as a Claude plugin packaging surface, not by itself as a target runtime signal. Use it only when the user explicitly asks about Claude plugin packaging, marketplace, or Claude Code release surfaces.
- If both runtimes are present and the requested target is ambiguous, ask one short clarification question.

For OpenCode output, support Chinese prompts and Chinese user-visible content. Keep machine identifiers lowercase-hyphen ASCII.
