# OpenCode User Directory Install

This guide installs Harness into the OpenCode user config directory so it is available across projects.

## Official OpenCode Paths

OpenCode discovers user-level files under `~/.config/opencode/`:

- Skills: `~/.config/opencode/skills/<name>/SKILL.md`
- Commands: `~/.config/opencode/commands/<name>.md`
- Config: `~/.config/opencode/opencode.json`

You can test without touching your real user directory by setting `OPENCODE_CONFIG_DIR` to a temporary directory.

## Install The Harness Skill

From this repository root:

### macOS/Linux

```shell
mkdir -p ~/.config/opencode/skills/harness
cp -R skills/harness/. ~/.config/opencode/skills/harness/
```

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.config\opencode\skills\harness" | Out-Null
Copy-Item -Recurse -Force "skills\harness\*" "$HOME\.config\opencode\skills\harness\"
```

## Optional Slash Command

Install the global `/harness` command only if you want a stable slash-command entrypoint. Natural-language prompts can use the skill without this command.

### macOS/Linux

```shell
mkdir -p ~/.config/opencode/commands
cp .opencode/commands/harness.md ~/.config/opencode/commands/harness.md
```

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.config\opencode\commands" | Out-Null
Copy-Item -Force ".opencode\commands\harness.md" "$HOME\.config\opencode\commands\harness.md"
```

Do not install `.opencode/commands/optimization-audit.md` globally unless you are maintaining this repository. That command depends on this repo's project-local optimization audit team.

## Verify

Start a new OpenCode session in any target project and run:

```text
/harness 为这个项目配置一个代码审查团队
```

Expected behavior: Harness should design an OpenCode-compatible harness for the target project and write project-level files such as `.opencode/agents/`, `.opencode/skills/`, `AGENTS.md`, `opencode.json`, and optional `.opencode/commands/`.

## Upgrade

Repeat the skill copy command from a newer checkout. The command copies `SKILL.md` and `references/` into the existing user-level `harness` skill directory.
