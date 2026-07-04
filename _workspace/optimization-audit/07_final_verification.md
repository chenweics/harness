# Final Verification

日期: 2026-07-04

## 范围

本次验证覆盖 OpenCode 兼容迁移的最终静态状态：runtime 配置、commands 路径、Harness references、发布版本、安装说明、manifest JSON、站点脚本和 `.opencode/` 产物边界。

## 结果

| 检查 | 结果 | 说明 |
|------|------|------|
| OpenCode runtime 配置 | 通过 | `opencode.json` 可解析，`$schema` 为 `https://opencode.ai/config.json`，`skills.paths` 为 `skills,.opencode/skills`。 |
| Command 路径 | 通过 | `.opencode/commands/` 存在，`harness.md` 与 `optimization-audit.md` 存在；`.opencode/command/` 不存在。 |
| 发布版本 | 通过 | `.claude-plugin/plugin.json` 与 `.claude-plugin/marketplace.json` 均解析为 `1.3.0`；README badges 和 CHANGELOG 当前段已归属 `1.3.0`。 |
| 旧路径/旧命令残留 | 通过 | 活动发布面未发现旧 `Version-1.2.0`、旧 manifest 版本、旧 plugin install 命令、旧 `.opencode/command` 路径或 privacy 页旧 Claude-only short version。 |
| Reference 运行时边界 | 通过 | `skills/harness/references/**` 未发现未限定运行时的 `Agent Teams 默认`、`默认模式`、`默认值` 等残留。 |
| OpenCode primitive 隔离 | 通过 | `.opencode/**/*.md` 未发现 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `团队通信协议`。 |
| Manifest JSON | 通过 | 使用 UTF-8 读取并解析 `.claude-plugin/plugin.json` 与 `.claude-plugin/marketplace.json` 成功。 |
| 站点脚本语法 | 通过 | Node 抽取 `index.html` 中 `<script>` 内容后语法解析成功。 |

## 已运行验证

```shell
rg --hidden --line-number 'Version-1\.2\.0|"version": "1\.2\.0"|Ship \*\*v1\.3\.0\*\*|harness@harness([^\-]|$)|/plugin install harness-marketplace|\.opencode/command([^s]|$)|your local Claude Code environment' README.md README_KO.md README_JA.md docs index.html privacy.html .claude-plugin AGENTS.md .opencode skills/harness --glob '!**/node_modules/**'
```

输出：无匹配。

```shell
rg --hidden --line-number 'Agent Teams，默认|默认模式|默认值|优先默认模式|^### 执行模式：Agent Teams$|^## 执行模式：Agent Teams$|模板 A：Agent Teams|必须明确执行模式：Agent Teams' skills/harness/references --glob '*.md'
```

输出：无匹配。

```shell
rg --hidden --line-number 'TeamCreate|SendMessage|TaskCreate|TaskUpdate|TeamDelete|团队通信协议' .opencode --glob '*.md' --glob '!**/node_modules/**'
```

输出：无匹配。

```shell
node -e "const fs=require('fs'); const html=fs.readFileSync('index.html','utf8'); const scripts=[...html.matchAll(/<script>([\\s\\S]*?)<\\/script>/g)].map(m=>m[1]).join('\\n'); new Function(scripts); console.log('index.html scripts syntax valid');"
```

输出：`index.html scripts syntax valid`。

## 最终判断

当前项目已经迁移到 OpenCode 兼容模式。剩余未验证项属于发布验收和实机验证，不阻断 OpenCode 兼容状态。

## 未验证项

1. 未启动新的 OpenCode TUI/CLI 会话确认 `/harness` 与 `/optimization-audit` 命令列表可见并可路由。
2. 未用 Harness 重新生成样例 OpenCode harness 做端到端 dry run。
3. 未运行 Markdown/HTML 链接检查器，也未验证外部链接可达性。
4. 未实测 Claude Code marketplace/plugin 安装命令。
