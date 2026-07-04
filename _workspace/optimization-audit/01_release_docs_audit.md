# Release Docs Audit

## 摘要

结论：当前仓库的发布和文档表面已经从 Claude Code-only 迁移到 Claude Code + OpenCode 兼容叙述，但尚未完成发布级闭合。主 README、中文 README、quickstart、experimental dependency、站点首页、plugin manifest 都已出现 OpenCode 原生路径；不过版本/CHANGELOG、部分日文与站点文案、安装命令、隐私页短说明仍会让用户误判 Claude Code 是唯一或默认入口。

旧 `.claude-plugin/` 面目前更适合作为 Claude Code 兼容发布产物，而不是 OpenCode 原生入口。manifest 文案已提到 OpenCode 输出，但 README/site 的 marketplace 安装仍被放在前面，且命令写法不一致；发布前应明确标注“Claude Code marketplace/plugin 安装”和“OpenCode local project mode”是两条路径。

## 发现

### 发布阻断

| 文件 | 问题 | 影响 | 建议 |
|------|------|------|------|
| `CHANGELOG.md:5`-`CHANGELOG.md:23`、`README.md:6`、`README_KO.md:6`、`README_JA.md:6`、`.claude-plugin/plugin.json:4`、`.claude-plugin/marketplace.json:13` | OpenCode 支持被记录在 `Unreleased`，但三个 README badge 和两个 plugin manifest 仍显示 `1.2.0`；同时 README/docs/site 已把 OpenCode 当作当前可用能力描述。 | 如果当前状态直接发布，用户无法判断 OpenCode 兼容迁移属于已发布的 `1.2.0`、未发布 HEAD，还是下一版发布内容。版本叙述未闭合，是 OpenCode 兼容发布的阻断项。 | 选择一个发布版本并同步所有表面：要么把 OpenCode migration 发布为新版本并更新 README badge、`plugin.json`、`marketplace.json`、CHANGELOG 当前段；要么明确把这些 OpenCode 变更归入 `1.2.0` 并从 `Unreleased` 移走。 |

### 发布前应修

| 文件 | 问题 | 影响 | 建议 |
|------|------|------|------|
| `README_JA.md:32`、`README_JA.md:132`-`README_JA.md:138`、`README_JA.md:163`-`README_JA.md:180`、`README_JA.md:184`、`README.md:192`、`index.html:269`、`index.html:371`、`index.html:644`-`index.html:645`、`index.html:772`-`index.html:773` | 多语言 README 和站点仍保留 Claude-only 可见路径：日文 README 的使用段只说 Claude Code，产物段只展示 `.claude/`；英文 README use cases 仍说复制到 Claude Code；站点英文/日文 use cases 只写 Claude Code，workflow phase 3 只写 `.claude/agents/*.md`。 | 用户会看到首页/日文文档承认 OpenCode，但实际跟随用例和产物示例时仍被导向 Claude Code，削弱 OpenCode 原生路径可信度。 | 同步改为 “Claude Code or OpenCode”，并在产物示例中并列 `.claude/` 与 `.opencode/`，对 OpenCode 明确说明 orchestrator + subagents + `_workspace/` 文件交接。 |
| `.claude-plugin/marketplace.json:2`、`.claude-plugin/marketplace.json:10`、`README.md:80`-`README.md:90`、`README_KO.md:81`-`README_KO.md:86`、`README_JA.md:83`-`README_JA.md:93`、`docs/quickstart.md:21`-`docs/quickstart.md:35`、`index.html:525`、`index.html:532` | Claude plugin/marketplace 安装命令不一致：marketplace 名是 `harness-marketplace`、plugin 名是 `harness`；英文 README 用 `/plugin install harness@harness-marketplace`，中文/日文 README 用 `/plugin install harness-marketplace`，quickstart 和站点用 `harness@harness`。 | 旧 Claude plugin 发布面作为兼容产物可以保留，但当前命令冲突会让用户无法判断哪个发布路径可执行，也会误以为 OpenCode 需要通过 Claude plugin 安装。 | 统一 Claude Code marketplace 命令，并把标题写成 “Claude Code marketplace/plugin”。OpenCode 路径单独写为 clone/copy repo 后在仓库根目录运行 `opencode` 和 `/harness ...`。 |
| `privacy.html:36`、`privacy.html:40`、`privacy.html:54`-`privacy.html:57` | 隐私页开头承认 “Claude Code and OpenCode harness factory”，但 short version 仍说只运行在 “your local Claude Code environment”。 | 站点发布面仍有旧单运行时范围表述；对 OpenCode 用户和隐私/合规审阅者会形成直接矛盾。 | 将 short version 改为 “local Claude Code or OpenCode runtime environment”，并保持后续生成文件列表中的 `.claude/` 和 `.opencode/` 并列表述。 |
| `docs/experimental-dependency.md:162`、`docs/quickstart.md:150` | 文档链接指向当前 `docs/**` 中不存在的 `docs/show-hn-launch-kit.md` 和 `docs/cost-controls.md`；`compatibility-matrix.md` 在 `docs/experimental-dependency.md:163` 标为 pending，风险较低。 | 发布文档存在缺失承诺链接。虽然不阻断 OpenCode 启动，但会降低发布质量，并让用户怀疑文档迁移未完成。 | 对不存在且非当前发布必需的链接加 `forthcoming`/`pending` 标注或移除；对必须存在的文档补齐。 |

### 可后续优化

| 文件 | 问题 | 影响 | 建议 |
|------|------|------|------|
| `README.md:22`、`README_KO.md:20`-`README_KO.md:22`、`index.html:1174`、`index.html:1177` | 中文 README 文件名是 `README_KO.md`，但内容和导航都是中文；站点还把 `#ko` 和 stored `ko` 映射到 `zh`。 | 不影响 OpenCode 运行，但发布语言入口和自动化同步会混淆，尤其是 badge 写 `EN | ZH | JA` 时没有 `README_ZH.md`。 | 增加 `README_ZH.md` 或迁移中文内容，并保留旧路径兼容说明；若不提供韩文版，不要使用 `_KO` 作为中文主文件名。 |
| `README.md:101`、`README_KO.md:97`、`README_JA.md:104`、`docs/quickstart.md:50` | OpenCode 项目安装说明已能执行，但主要只说加载 `AGENTS.md` 和 `skills/harness/SKILL.md`，没有解释 `.claude-plugin/` 只是 Claude plugin 兼容发布包信号。 | 对熟悉 Claude plugin 的用户仍可能把 `.claude-plugin/` 当作当前仓库的运行时选择依据。 | 在 OpenCode 安装段补一句：`.claude-plugin/` 仅用于 Claude Code marketplace/plugin 发布，不参与 OpenCode runtime discovery。 |
| `docs/quickstart.md:5` | Quickstart 顶部仍有 Loom embed TODO。 | 不影响安装和 OpenCode 迁移判断，但发布成品感不足。 | 发布前移除 HTML TODO 或补齐视频。 |

## 未验证项

1. 未访问外部链接验证 GitHub、Anthropic、OpenCode 或 marketplace URL 的可达性。
2. 未运行 Claude Code plugin 安装命令、OpenCode `/harness` 端到端命令，也未验证实际 marketplace 解析 `harness@...` 的规则。
3. 未检查 GitHub repository About、release notes、GitHub Pages 部署后的线上内容是否与本地文件同步。
4. 未运行 markdownlint/html lint。
