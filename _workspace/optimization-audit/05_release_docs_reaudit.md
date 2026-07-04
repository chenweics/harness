# Release Docs Reaudit

## 摘要

本轮按当前工作树复查 `README.md`、`README_KO.md`、`README_JA.md`、`docs/**`、`CHANGELOG.md`、`.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json`、`index.html`、`privacy.html`，并读取 `_workspace/optimization-audit/00_input.md` 与 `tasks.md`。当前用户指令限定为不修改项目文件，因此本轮只写入本报告。

结论：发布/文档层未发现仍会阻断 OpenCode 迁移发布的事项。主版本归属已经闭合到 `1.3.0`：README badges、Claude plugin manifest、marketplace manifest、CHANGELOG 当前发布段一致；OpenCode local project mode 在 README 与 quickstart 中可执行；`.claude-plugin/` 已被解释为 Claude Code marketplace/plugin 发布面；活动发布面未发现旧 `.opencode/command/` 单数路径。

剩余问题属于发布前应修或后续优化：Claude Code plugin 安装命令在 README/site 与 quickstart 之间使用了两套命令形态；`docs/experimental-dependency.md` 仍把未来 GA 场景的发布号写成当前 `v1.3.0`；站点首页的 OpenCode local mode 比 README/docs 更简略；少量日文/站点文案仍偏 Claude Code Agent Teams 语境；docs 中仍有 TODO、placeholder 或 forthcoming 链接。

## 发现

| 级别 | 文件 | 问题 | 影响 | 建议 |
|------|------|------|------|------|
| 已闭合 | `README.md:6`、`README_KO.md:6`、`README_JA.md:6`、`.claude-plugin/plugin.json:4`、`.claude-plugin/marketplace.json:13`、`CHANGELOG.md:7` | 当前发布版本主线均为 `1.3.0`。 | README badge、manifest、marketplace、CHANGELOG 当前段已经对齐。 | 保持 `1.3.0` 作为本次 OpenCode 迁移发布版本的单一归属。 |
| 发布前应修 | `docs/experimental-dependency.md:83`，并与 `README.md:6`、`.claude-plugin/plugin.json:4`、`.claude-plugin/marketplace.json:13`、`CHANGELOG.md:7` 冲突 | 未来 Scenario A 仍写“Ship **v1.3.0** release”，但 `1.3.0` 已是当前 OpenCode 支持发布版本。 | 读者会误判 `v1.3.0` 是未来去除 Claude Code experimental flag 的版本，而不是当前 OpenCode 兼容迁移版本。 | 将 Scenario A 的目标版本改成 `vNext`、`v1.4.0` 或“next minor release”，并同步更新该文档的 `Last updated` 日期。 |
| 发布前应修 | `README.md:82`-`README.md:90`、`README_KO.md:83`-`README_KO.md:85`、`README_JA.md:85`-`README_JA.md:92`、`index.html:524`-`index.html:532`、`docs/quickstart.md:21`-`docs/quickstart.md:35` | Claude Code plugin 安装命令不一致：README 和站点使用 `/plugin marketplace add`、`/plugin install`，quickstart 使用 `claude plugin marketplace add`、`claude plugin install`。 | 用户无法判断应在 Claude Code 交互界面输入 slash command，还是在 shell 中运行 CLI 命令。 | 统一为一种官方安装路径，或明确标注“Claude Code 内输入”和“shell CLI”两种等价上下文。 |
| 部分闭合 | `README.md:99`-`README.md:108`、`README_KO.md:95`-`README_KO.md:104`、`README_JA.md:102`-`README_JA.md:111`、`docs/quickstart.md:48`-`docs/quickstart.md:63`、`index.html:519`、`index.html:536`-`index.html:540` | OpenCode local project mode 在 README/docs 中清晰，但站点首页只写“OpenCode local command”并展示 `/harness ...`，没有同屏说明需要 clone/copy repo、从仓库根目录运行 `opencode`、由 `opencode.json` 加载 `AGENTS.md` 和 `skills/harness/SKILL.md`。 | 站点作为活动发布面时，OpenCode 用户可能只复制 `/harness`，但不知道前置本地项目模式。 | 在站点 install 区补一句本地项目模式前置条件，或链接 quickstart 对应 OpenCode 段落。 |
| 已闭合 | `README.md:103`、`README_KO.md:99`、`README_JA.md:106`、`docs/quickstart.md:50`、`.claude-plugin/plugin.json:3` | `.claude-plugin/` 已被限定为 Claude Code marketplace/plugin 发布面，不被描述为 OpenCode runtime signal。 | OpenCode runtime 判断不会被 `.claude-plugin/` 误导。 | 保持该隔离说明；manifest 保留双运行时产物说明是可接受的。 |
| 已闭合 | 活动发布面搜索结果；历史命中仅在 `_workspace/optimization-audit/*` | 指定范围内未发现旧 `.opencode/command/` 单数路径；README、docs、CHANGELOG 均使用 `.opencode/commands/`。 | 旧 command 路径不再构成 OpenCode command discovery 风险。 | 无需处理 `_workspace` 历史审计记录，它们是审计追踪而非活动发布面。 |
| 可后续优化 | `README_JA.md:32`、`index.html:350`-`index.html:371`、`index.html:763`-`index.html:765`、`index.html:1075`-`index.html:1078` | 少量文案仍偏 Claude Code Agent Teams 语境：日文 README 说 “Claude Code ecosystem”；站点英文/日文 workflow phase 2 写 Agent Teams/Subagents，而中文 i18n 已写 Agent Teams、Subagents 和 OpenCode orchestration。 | 不阻断迁移，因为同页标题、概览、FAQ 和安装区已说明 Claude Code + OpenCode；但多语言同步仍不够干净。 | 将日文 README 的生态描述同步为 Claude Code + OpenCode/coding-agent ecosystem；站点 EN/JA workflow 同步中文版本的 OpenCode orchestration 表述。 |
| 可后续优化 | `docs/quickstart.md:5`、`docs/quickstart.md:150`、`docs/experimental-dependency.md:75`、`docs/experimental-dependency.md:162`-`docs/experimental-dependency.md:163` | docs 仍有 Loom TODO、`docs/cost-controls.md` forthcoming、`[P-13](#)` placeholder、`docs/show-hn-launch-kit.md` 缺失链接、`docs/compatibility-matrix.md` pending。 | 不影响 OpenCode local project mode 或当前安装路径，但降低发布成品感和链接可信度。 | 发布前移除 TODO 或补齐链接；非当前发布必需内容保持明确 pending/forthcoming，并避免作为主路径依赖。 |

## 结论

发布/文档层当前没有 OpenCode 迁移阻断项。

可以认为迁移闭合的部分：版本主线归属为 `1.3.0`；README/docs/manifest/site/privacy 均已从 Claude Code-only 转为 Claude Code + OpenCode；OpenCode local project mode 在 README 和 quickstart 中可执行；`.claude-plugin/` 已解释为 Claude Code 发布包；活动发布面没有旧 `.opencode/command/` 路径。

发布前建议优先修三项：统一 Claude Code plugin 安装命令形态；修正 `docs/experimental-dependency.md` 中未来场景占用当前 `v1.3.0` 的版本叙述；补强 `index.html` 的 OpenCode local project mode 前置说明。其余 Claude-centric wording 和 TODO/placeholder 可作为发布质量优化处理，不构成 OpenCode 兼容迁移阻断。

## 未验证项

- 未实际启动 Claude Code 验证 `/plugin ...` 与 `claude plugin ...` 两套安装命令哪一套是当前官方推荐或是否都可用。
- 未实际启动 OpenCode 验证 `/harness` command 在 UI 中可见并能路由；本轮只做发布/文档静态复查。
- 未做外部网络链接可达性验证，包括 GitHub、Anthropic、star-history、论文/相邻项目链接。
- 未运行 Markdown/HTML 链接检查器；缺失链接判断基于当前 `docs/**` 文件清单和静态文本。
