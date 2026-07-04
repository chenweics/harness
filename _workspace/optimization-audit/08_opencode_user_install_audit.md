# OpenCode User Directory Install Audit

日期: 2026-07-04

## 摘要

本轮检查目标：确认 Harness 是否可以安装到 OpenCode 用户级配置目录，而不是只能作为项目级 `.opencode/` 配置使用。

结论：可以安装到 OpenCode 用户目录。推荐安装范围是 `skills/harness/` 到 `~/.config/opencode/skills/harness/`；可选安装全局 `/harness` command 到 `~/.config/opencode/commands/harness.md`。不建议把本仓库项目专用的 `/optimization-audit` command、`.opencode/agents/` 或 `.opencode/skills/optimization-audit/` 安装到普通用户全局目录。

## 官方路径依据

OpenCode 官方文档说明：

1. 全局配置目录为 `~/.config/opencode/`。
2. 全局 skills 路径为 `~/.config/opencode/skills/<name>/SKILL.md`。
3. 全局 commands 路径为 `~/.config/opencode/commands/<name>.md`。
4. 可用 `OPENCODE_CONFIG_DIR` 指向临时目录模拟用户级配置。

## 已修复/补充

| 文件 | 改动 |
|------|------|
| `.opencode/commands/harness.md` | 将 `optimization-audit` 路由改为条件分支：仅当前项目是 Harness 仓库且该 skill 可用时才使用，避免全局安装后硬依赖项目级审计团队。 |
| `docs/opencode-user-install.md` | 新增 OpenCode 用户目录安装指南，包含 macOS/Linux 与 Windows PowerShell 命令。 |
| `README.md`、`README_KO.md`、`README_JA.md` | 增加 OpenCode 用户目录安装入口并链接新文档。 |
| `docs/quickstart.md` | 增加用户级 OpenCode 安装指南链接。 |
| `CHANGELOG.md` | 记录 OpenCode 用户目录安装指南和全局安全 command 文案。 |

## 临时安装模拟

使用临时目录模拟用户级配置，不写入真实 `~/.config/opencode`：

```text
C:\Users\chenwei\AppData\Local\Temp\opencode\harness-user-install-test
├── commands/
│   └── harness.md
└── skills/
    └── harness/
        ├── SKILL.md
        └── references/
```

验证结果：

| 检查 | 结果 | 说明 |
|------|------|------|
| Skill 目录 | 通过 | `skills/harness/SKILL.md` 存在，`references/` 已复制。 |
| Skill frontmatter | 通过 | `name: harness` 与目录名一致，`description` 存在。 |
| Command 目录 | 通过 | `commands/harness.md` 存在，frontmatter 包含 `description` 和 `agent: build`。 |
| 项目专用 command 隔离 | 通过 | 临时用户目录未安装 `commands/optimization-audit.md`。 |
| 旧 command 路径 | 通过 | 新文档与安装模拟不使用 `.opencode/command/` 单数路径。 |
| OpenCode CLI 可用 | 通过 | 设置 `OPENCODE_CONFIG_DIR` 到临时目录后，`opencode --version` 返回 `1.17.13`。 |

## 判断

当前仓库已经具备 OpenCode 用户目录安装条件。用户级安装的最小可用集合是：

1. 必需：`skills/harness/**` -> `~/.config/opencode/skills/harness/`。
2. 可选：`.opencode/commands/harness.md` -> `~/.config/opencode/commands/harness.md`。

不要为普通全局安装复制以下项目级维护产物：

1. `.opencode/commands/optimization-audit.md`。
2. `.opencode/agents/*`。
3. `.opencode/skills/optimization-audit/`。
4. `AGENTS.md` 和 `opencode.json`。

这些文件用于本仓库自身审计和项目级 OpenCode runtime，不是 Harness meta-skill 的全局安装包。

## 未验证项

1. 未写入真实 `~/.config/opencode/`，避免覆盖用户已有配置。
2. 未启动 OpenCode TUI 验证全局 `/harness` 是否出现在命令列表。
3. 未用全局安装后的 Harness 在一个全新目标项目中执行端到端生成。
