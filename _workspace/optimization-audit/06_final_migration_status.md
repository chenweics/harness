# Final Migration Status

日期: 2026-07-04

## 摘要

本报告整合以下输入：

- `_workspace/optimization-audit/05_opencode_runtime_reaudit.md`
- `_workspace/optimization-audit/05_harness_skill_reaudit.md`
- `_workspace/optimization-audit/05_release_docs_reaudit.md`
- 本轮已执行的小修复：`qa-agent-guide.md` 禁用项补齐、`docs/experimental-dependency.md` 未来版本改为 next minor、README/站点安装命令上下文说明、站点 OpenCode local project mode 提示。

三份复审报告的共同结论是：当前未发现会阻断 OpenCode 迁移的 runtime、Harness skill/reference 或发布文档问题。结合本轮小修复后，复审中原本标记为低风险或发布前应修的关键一致性缺口已进一步闭合。

## 最终结论

当前项目已经迁移到 OpenCode 兼容模式。

判断依据：`opencode.json` 可解析并保留 OpenCode schema；`skills.paths` 可发现 `skills/harness` 与 `.opencode/skills`；项目级 agents、skills、commands 已位于 `.opencode/agents/`、`.opencode/skills/`、`.opencode/commands/`；旧 `.opencode/command/` 活动路径已移除；Harness skill/reference 已把 Claude Code Agent Teams 与 OpenCode orchestrator/subagent + `_workspace/` 文件交接模型分开；活动文档已说明 OpenCode local project mode。

当前还不能称为“完全发布就绪”，因为尚未做 OpenCode TUI/CLI 实机加载、slash command 路由、外部链接、Markdown/HTML 链接检查和样例 harness 端到端生成验证。但这些剩余项不阻断 OpenCode 兼容，它们属于发布验收和文档质量验证。

## 已闭合项

1. OpenCode runtime 配置闭合：`opencode.json` 字段、schema、`skills.paths`、agent frontmatter、skill frontmatter、command frontmatter 的静态检查通过。
2. Command 路径迁移闭合：活动项目面使用 `.opencode/commands/`，旧 `.opencode/command/` 单数路径已不再作为有效配置出现。
3. Claude-only primitive 隔离闭合：`.opencode/**`、`AGENTS.md` 和 Harness OpenCode 产物规则未把 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `## 团队通信协议` 当作 OpenCode 可用机制。
4. Harness skill/reference 运行时边界闭合：OpenCode 模板使用 `mode: primary` / `mode: subagent` 与 `_workspace/` 文件交接；Claude Code Agent Teams 表述已限定运行时。
5. QA 指南低风险缺口已闭合：`qa-agent-guide.md` 的 OpenCode QA 推荐已补齐 `TaskUpdate` 与 `TeamDelete` 禁用项。
6. 发布版本归属闭合：README badges、Claude plugin manifest、marketplace manifest、CHANGELOG 当前主线保持 `1.3.0`；未来去除 experimental flag 的场景已改为 next minor release，不再占用当前版本号。
7. 安装说明上下文闭合：README 与站点已说明 `/plugin ...` 命令是在 Claude Code 交互式命令输入中执行。
8. OpenCode 本地项目模式说明闭合：README/docs 已给出从仓库根目录运行 `opencode` 的路径，站点 install 区也已补充 clone/copy 仓库并从仓库根目录运行 `opencode` 的提示。
9. `.claude-plugin/` 边界闭合：文档将其限定为 Claude Code marketplace/plugin 发布面，不作为 OpenCode runtime signal。

## 剩余非阻断项

1. 未在新的 OpenCode 会话中确认 `/harness` 与 `/optimization-audit` 出现在命令列表并能路由到预期 agent。
2. 未用 OpenCode 自身加载并解析当前 agent、skill、command frontmatter；现有结论来自静态检查和复审报告。
3. 未生成一个样例 OpenCode harness 来验证 `skills/harness` 的端到端产物路径。
4. 未实际验证 Claude Code plugin 安装命令在当前 Claude Code 版本中的官方推荐形态；当前已补足使用上下文，但仍缺少实机安装验证。
5. 未运行 Markdown/HTML 链接检查器，也未验证外部网络链接可达性。
6. 少量多语言文案、TODO、placeholder 或 forthcoming 链接仍属于发布质量优化，不影响 OpenCode 兼容主路径。

## 验证建议

1. 在仓库根目录启动新的 OpenCode 会话，确认 `/harness` 与 `/optimization-audit` 可见，并分别用最小请求触发一次路由。
2. 用 OpenCode 实际加载当前项目，确认 `AGENTS.md`、`skills/harness/SKILL.md`、`.opencode/skills/optimization-audit/SKILL.md` 都能被发现。
3. 新建临时目标项目，使用 `/harness 为这个项目配置一个代码审查团队` 生成 OpenCode harness，检查产物是否只写入 `.opencode/agents/`、`.opencode/skills/`、`AGENTS.md`、`opencode.json` 和必要的 `.opencode/commands/`。
4. 对活动发布面运行链接检查，覆盖 README、docs、CHANGELOG、站点 HTML 和 marketplace metadata。
5. 发布前在 Claude Code 中实测 marketplace/plugin 安装命令，确认 README 与站点说明和实际入口一致。

## 未验证项

1. OpenCode TUI/CLI 实机命令发现与路由。
2. OpenCode runtime 对 frontmatter 的真实解析结果。
3. 样例 OpenCode harness 端到端生成。
4. Claude Code marketplace/plugin 安装命令实机可用性。
5. 外部链接、Markdown 链接、HTML 站点链接的自动化检查结果。
6. 用户全局 OpenCode 配置、全局 skills、全局 commands 或其他机器环境对本项目加载行为的影响。
