# Runtime Adapters: Claude Code and OpenCode

Harness can generate the same team-architecture concept for different coding-agent runtimes. The architecture patterns stay the same, but file locations, agent registration, and orchestration primitives differ.

## Runtime Detection

Use existing project files to choose the target runtime:

| Signal | Runtime |
|--------|---------|
| `.claude/`, `CLAUDE.md` | Claude Code |
| `.opencode/`, `opencode.json`, `opencode.jsonc`, `AGENTS.md` | OpenCode |
| Both are present | Ask one short clarification question |
| Neither is present | Default to OpenCode only when the user explicitly mentions OpenCode; otherwise ask |

`.claude-plugin/` is a Claude plugin packaging and release surface. Treat it as a target runtime signal only when the user explicitly asks about Claude plugin packaging, marketplace metadata, or Claude Code release surfaces. In repositories that contain both `.claude-plugin/` and OpenCode project files, prefer the project runtime signals above for ordinary harness generation or audit requests.

Do not generate both runtime structures unless the user explicitly asks for a dual-runtime harness.

## File Layout Mapping

| Concept | Claude Code | OpenCode |
|---------|-------------|----------|
| Project instructions | `CLAUDE.md` | `AGENTS.md` |
| Agent definitions | `.claude/agents/{name}.md` | `.opencode/agents/{name}.md` |
| Skills | `.claude/skills/{name}/SKILL.md` | `.opencode/skills/{name}/SKILL.md` |
| Commands | Avoid `.claude/commands/` in this harness | `.opencode/commands/{name}.md` when a command entry is useful |
| Project config | Claude plugin / Claude runtime settings | `opencode.json` or `opencode.jsonc` |
| Intermediate artifacts | `_workspace/` | `_workspace/` |

Generated machine identifiers must stay lowercase-hyphen ASCII in both runtimes. User-facing prose can be localized.

## OpenCode Chinese Support

OpenCode harnesses should support Chinese as a first-class user-facing language:

- Accept prompts such as `为这个项目配置一个代码审查团队`, `生成 OpenCode agents 和 skills`, `检查当前 harness 是否同步`.
- Write agent role descriptions, workflows, handoff rules, and test scenarios in Chinese when the user is working in Chinese.
- Keep `name`, folder names, command names, and JSON keys in lowercase-hyphen ASCII for tool compatibility.
- Prefer bilingual trigger descriptions only when useful. Chinese-first descriptions are valid as long as concrete trigger keywords are front-loaded.

## OpenCode Project Bootstrap

For a project-level OpenCode harness, write the minimal config unless the user asks for model/provider customization:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["AGENTS.md"],
  "skills": {
    "paths": [".opencode/skills"]
  }
}
```

If the harness skill itself is installed from this repository, `skills.paths` can also point at `skills` so OpenCode discovers `skills/harness/SKILL.md`.

Do not set `model`, `provider`, `permission`, or `default_agent` by default. Those are user-environment choices and project policies.

## OpenCode Agent File Template

OpenCode agents are Markdown files with frontmatter. The body is the prompt.

```markdown
---
description: 使用场景一句话说明，包含触发关键词。
mode: subagent
permission:
  edit: ask
  bash: ask
---

# Agent Title

你是{domain}中的{role}专家。

## 核心职责
1. ...

## 输入/输出协议
- 输入: ...
- 输出: `_workspace/...`

## 协作规则
- 通过 `_workspace/` 读取上游产物。
- 完成后写入约定输出文件，并在最终回复中报告路径和风险。
```

Use `mode: subagent` for specialist workers. Use a primary orchestrator agent only when the target project needs a persistent OpenCode entrypoint. Prefer file-based agent definitions over large inline `opencode.json` prompts.

## OpenCode Skill Template

```markdown
---
name: skill-name
description: 中文触发词优先。说明这个 skill 做什么，以及什么请求必须使用它。
compatibility: opencode
---

# Skill Name

按步骤描述工作流、输入、输出、验证和失败处理。
```

`name` must match the folder name, use lowercase-hyphen ASCII, and remain under 64 characters.

## OpenCode Command Template

Create command files only when the harness needs a stable slash-command entrypoint. Put each command in `.opencode/commands/{name}.md`; the file name becomes the slash command name.

```markdown
---
description: 中文触发词优先。说明这个命令何时使用。
agent: orchestrator-agent-name
---

Use the `{orchestrator-skill-name}` skill for this request.

User request:

`$ARGUMENTS`
```

Use the `agent` field only when the target project has a matching OpenCode agent. If a project prefers JSON configuration, declare the command under `opencode.json` `command` instead of creating a Markdown file.

## Orchestration Mapping

Claude Code Agent Teams use `TeamCreate`, `SendMessage`, and `TaskCreate`. OpenCode does not expose equivalent team primitives. Map collaboration to a primary orchestrator plus subagents and files:

| Claude Code primitive | OpenCode equivalent |
|-----------------------|--------------------|
| `TeamCreate` | Orchestrator invokes specialist subagents |
| `SendMessage` | File handoff through `_workspace/` plus explicit prompts |
| `TaskCreate` / `TaskUpdate` | Todo list in orchestrator prompt and `_workspace/tasks.md` |
| Team idle/completion notifications | Subagent return summaries and output-file existence checks |
| `TeamDelete` | End the orchestration phase; keep `_workspace/` artifacts |

OpenCode orchestration must not claim real-time team chat. State that coordination is file-based and orchestrator-mediated.

## Runtime-Specific Output Rules

### Claude Code

- Generate `.claude/agents/` and `.claude/skills/`.
- Register the harness pointer in `CLAUDE.md`.
- Use Agent Teams only when the user has enabled `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`.
- It is valid to describe `TeamCreate`, `SendMessage`, and `TaskCreate`.

### OpenCode

- Generate `.opencode/agents/` and `.opencode/skills/`.
- Generate `.opencode/commands/` only when a slash-command entrypoint is useful.
- Register the harness pointer in `AGENTS.md`.
- Create or update `opencode.json` only with schema-valid fields, preserving existing user config.
- Do not mention `TeamCreate`, `SendMessage`, `TaskCreate`, `TaskUpdate`, or `TeamDelete` as available OpenCode tools. OpenCode generated artifacts also must not contain `## 团队通信协议`.
- Tell the user to restart OpenCode after config, agent, command, or skill changes.

## Validation Checklist

- [ ] Runtime was detected or confirmed.
- [ ] Generated paths match the selected runtime.
- [ ] OpenCode config includes `$schema` and uses only schema-valid fields.
- [ ] Chinese prompts are supported in descriptions and examples when OpenCode is selected.
- [ ] Machine identifiers are lowercase-hyphen ASCII.
- [ ] File-based handoffs are explicit for OpenCode.
- [ ] Claude-only primitives are absent from OpenCode generated artifacts.
