# Optimization Plan

## 摘要

本次整合已读取 `_workspace/optimization-audit/00_input.md` 以及三份 Phase 2 审计报告：`01_opencode_runtime_audit.md`、`01_harness_skill_audit.md`、`01_release_docs_audit.md`。输入完整，未发现报告缺失。

围绕“检查项目是否完全迁移到了opencode兼容模式”的结论是：项目已经具备 OpenCode 本地运行的基础兼容性，但尚未完成“完全迁移”。`opencode.json`、`AGENTS.md`、`.opencode/agents`、`.opencode/skills` 的核心发现面基本正确；未发现会导致 OpenCode 启动失败或项目级 agent/skill 无法发现的 P0 runtime 问题。

去重后的关键缺口有三类：第一，slash command 入口仍使用 `.opencode/command/`，与 OpenCode 文档中的 `.opencode/commands/` 不一致，`/harness` 和 `/optimization-audit` 可能无法被自动发现；第二，Harness skill 的部分生成规则和 QA reference 仍混入 Claude Code agent/team 约定；第三，发布文档和版本元数据还没有把 OpenCode 迁移闭合，尤其是 `CHANGELOG.md` 的 `Unreleased` 与 README badge、plugin manifest 版本叙述不一致。

## 迁移完成度结论

当前状态：未完全迁移，但已经达到“OpenCode 基础兼容、发布级和生成规则未闭合”的阶段。

| 范围 | 完成度 | 证据 | 结论 |
|------|--------|------|------|
| OpenCode 启动基础 | 基本完成 | `opencode.json` 可解析，保留 `$schema`，`skills.paths` 覆盖 `skills/harness` 与 `.opencode/skills`；项目根目录未发现 `.claude/` 或 `CLAUDE.md`。 | 不阻断本地 OpenCode 启动。 |
| Agent/skill 发现 | 基本完成 | `.opencode/agents/*.md` 文件名符合 lowercase-hyphen ASCII，frontmatter 包含 `description` 和 `mode`；`.opencode/skills/optimization-audit/SKILL.md` 的 `name` 与目录一致。 | 项目级 agent/skill 发现面可用。 |
| Slash command 入口 | 未完成 | 当前文件在 `.opencode/command/`；runtime 和 Harness skill 两份报告均指出 OpenCode 文档使用 `.opencode/commands/`。 | 影响 `/harness`、`/optimization-audit` 用户入口，属于迁移阻断项。 |
| Harness 生成规则 | 部分完成 | 主 `skills/harness/SKILL.md` 已区分 OpenCode/Claude Code，但 command 规则和 QA reference 仍有 Claude Code 模板残留。 | 会影响后续生成 OpenCode 产物的正确性，属于应修项。 |
| 旧 Claude 发布面隔离 | 基本完成 | `.claude-plugin/` 已被多处说明为 Claude plugin 发布包信号，当前没有证据显示它会干扰 OpenCode discovery。 | 可保留，不建议为迁移目的删除。 |
| 发布文档和版本叙述 | 未完成 | OpenCode 支持仍在 `CHANGELOG.md` 的 `Unreleased`，但 README badge 与 `.claude-plugin` manifest 仍显示 `1.2.0`；部分 README/site/privacy 文案仍是 Claude-only。 | 发布级迁移未闭合，用户会误判当前支持状态。 |

## 最小修复计划

### 阻断项（建议立即处理）

| 优先级 | 目标文件 | 最小改动 | 收益 | 验证方法 |
|--------|----------|----------|------|----------|
| P0 - 发布级 | `CHANGELOG.md`、`README.md`、`README_KO.md`、`README_JA.md`、`.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json` | 选择一个明确发布版本，把 OpenCode migration 从 `Unreleased` 闭合到该版本，或明确声明当前 README/site 描述的是未发布 HEAD；同步 README badge 和两个 manifest 版本。 | 消除 OpenCode 支持到底属于 `1.2.0`、HEAD 还是下一版的发布元数据矛盾。 | 搜索版本号和 `Unreleased`；确认 README badge、plugin manifest、marketplace manifest、CHANGELOG 当前段对同一发布状态给出一致答案。 |
| P1 | `.opencode/command/harness.md`、`.opencode/command/optimization-audit.md`、可新增或迁移到 `.opencode/commands/harness.md`、`.opencode/commands/optimization-audit.md`、`AGENTS.md`、`skills/harness/SKILL.md`、`skills/harness/references/runtime-adapters.md` | 将 OpenCode command 路径统一为 `.opencode/commands/{name}.md`，或改为在 `opencode.json` 的 `command` 对象显式声明；同步所有文档和生成规则中的 `.opencode/command/` 表述。 | 让 `/harness`、`/optimization-audit` 这类用户入口能被 OpenCode 发现，避免用户按文档操作失败。 | 静态检查不存在未解释的 `.opencode/command/` 旧路径；实际启动 OpenCode 后确认 `/harness` 和 `/optimization-audit` 出现在命令列表并能路由到预期 agent。 |

### 应修项（建议立即处理）

| 优先级 | 目标文件 | 最小改动 | 收益 | 验证方法 |
|--------|----------|----------|------|----------|
| P1 | `README_JA.md`、`README.md`、`index.html` | 将仍写成 Claude-only 的用例、产物示例和 workflow 文案改为 “Claude Code or OpenCode”；产物示例并列 `.claude/` 与 `.opencode/`，OpenCode 路径明确使用 orchestrator + subagents + `_workspace/` 文件交接。 | 避免用户在文档后半段被重新导向 Claude Code，提升 OpenCode 原生路径可信度。 | 搜索 `Claude Code` 的单运行时表述；确认面向通用使用场景的位置同时出现 OpenCode 路径，且 `.opencode/agents`、`.opencode/skills` 示例可见。 |
| P1 | `.claude-plugin/marketplace.json`、`README.md`、`README_KO.md`、`README_JA.md`、`docs/quickstart.md`、`index.html` | 统一 Claude Code marketplace/plugin 安装命令；标题明确写成 “Claude Code marketplace/plugin”；OpenCode 安装路径单独说明为 clone/copy repo 后在仓库根目录运行 `opencode` 和对应 command。 | 消除 Claude plugin 兼容发布面和 OpenCode local project mode 的入口混淆。 | 全仓搜索 `/plugin install`；确认同一 marketplace 命令只保留一种写法，且 OpenCode 安装段不要求通过 Claude plugin 安装。 |
| P1 | `privacy.html` | 将 short version 中 “your local Claude Code environment” 改为 “local Claude Code or OpenCode runtime environment”，并保持生成文件列表中的 `.claude/` 与 `.opencode/` 并列。 | 修复隐私页对运行范围的直接矛盾，避免 OpenCode 用户和合规审阅者误读。 | 搜索 privacy 页中的 `Claude Code environment`；确认短说明和详细说明都覆盖 OpenCode。 |
| P2 | `skills/harness/SKILL.md`、`skills/harness/references/runtime-adapters.md` | 补齐 OpenCode command 生成规则：给出 `.opencode/commands/{name}.md` 模板，至少包含 `description`、可选 `agent` 和正文 template；说明何时使用 command 文件，何时使用 `opencode.json.command`。 | 后续生成的新 harness 不再重复旧 command 路径问题。 | 检查 reference 中存在 command 模板；用静态样例验证生成路径为 `.opencode/commands/` 或明确的 `opencode.json.command`。 |
| P2 | `skills/harness/SKILL.md`、`skills/harness/references/qa-agent-guide.md` | 拆分 Claude Code 与 OpenCode QA agent 模板；OpenCode 模板使用 `description` + `mode: subagent`，章节改为 `## 文件协作协议`，输出固定到 `_workspace/`。 | 避免生成 OpenCode QA agent 时缺少 `mode`，或带入 `general-purpose`、`Explore`、`## 团队通信协议` 等 Claude Code 约定。 | 生成或审阅 QA agent 示例；确认 OpenCode 模板包含 `mode: subagent`，且不包含 `general-purpose`、`Explore`、`## 团队通信协议`。 |
| P2 | `docs/experimental-dependency.md`、`docs/quickstart.md` | 对不存在的 `docs/show-hn-launch-kit.md`、`docs/cost-controls.md` 链接补齐文档，或加 `forthcoming`/`pending` 标注并从主路径移除。 | 避免发布文档承诺不可访问内容。 | 运行 Markdown 链接检查或静态检查 `docs/**` 目标文件存在；不存在的目标必须明确标注 pending。 |

### 可后续优化（可排期处理）

| 优先级 | 目标文件 | 最小改动 | 收益 | 验证方法 |
|--------|----------|----------|------|----------|
| P3 | `skills/harness/references/orchestrator-template.md`、`skills/harness/references/agent-design-patterns.md` | 将 “Agent Teams 默认模式” 改为 “Claude Code Agent Teams（Claude Code 默认）”；决策树第一步先判断运行时，OpenCode 分支直接导向 OpenCode orchestrator + subagents + `_workspace/`。 | 降低局部阅读 reference 时把 Claude Code team primitives 带入 OpenCode 设计稿的概率。 | 搜索 `Agent Teams`、`TeamCreate`、`SendMessage`、`TaskCreate`；确认 OpenCode 分支没有把这些作为 primitives。 |
| P3 | `skills/harness/SKILL.md` 或 Phase 6 检查清单所在 reference | 增加内容扫描检查：OpenCode 产物不得包含 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `## 团队通信协议`。 | 提升生成物审计质量，提前发现旧 Claude Code 团队通信原语泄漏。 | 对生成样例或现有 OpenCode 产物运行文本搜索；命中项必须是反例说明或禁止规则，不得是生成模板正文。 |
| P3 | `README.md`、`README_KO.md`、可新增 `README_ZH.md`、`index.html` | 解决中文 README 使用 `README_KO.md` 命名的问题；可新增 `README_ZH.md` 并保留旧路径兼容说明。 | 降低多语言发布入口和自动化同步混淆。 | README 语言链接与实际文件名一致；站点语言映射不再把 `ko` 当作中文主入口。 |
| P3 | `README.md`、`README_KO.md`、`README_JA.md`、`docs/quickstart.md` | 在 OpenCode 安装段补一句：`.claude-plugin/` 仅用于 Claude Code marketplace/plugin 发布，不参与 OpenCode runtime discovery。 | 帮助熟悉 Claude plugin 的用户正确理解仓库中的旧发布面。 | 搜索 `.claude-plugin`；确认 OpenCode 安装说明中有隔离说明，且没有把它作为 OpenCode 运行时判断依据。 |
| P3 | `docs/quickstart.md` | 移除顶部 Loom embed TODO，或补齐对应视频链接。 | 提升发布成品感，不影响 OpenCode 兼容性。 | 搜索 `TODO`；quickstart 主路径不再包含未处理占位。 |

### 暂不建议处理

1. 暂不删除 `.claude-plugin/`。三份报告均未证明它会干扰 OpenCode runtime discovery；当前更合理的处理是继续把它标注为 Claude Code marketplace/plugin 兼容发布面。
2. 暂不大范围重写 `skills/harness/references/team-examples.md` 中的 Claude Code 示例。现有风险是局部 reference 误读，不是已确认的 OpenCode 产物损坏；先补运行时分流和扫描检查即可。
3. 暂不为“迁移完成”额外设置默认 `model` 或 `provider`。runtime 报告确认当前 `opencode.json` 的最小 schema 配置可解析，增加默认模型反而会扩大环境假设。
4. 暂不把所有文档命名和语言结构作为阻断项处理。`README_KO.md` 承载中文内容会造成发布维护混淆，但不影响 OpenCode 启动、发现或主路径操作，可按 P3 排期。

## 验证矩阵

| 检查 | 方法 | 通过标准 |
|------|------|----------|
| 输入完整性 | 读取 `_workspace/optimization-audit/00_input.md` 和三份 `01_*_audit.md`。 | 四份输入均存在、非空，并包含“摘要”和“未验证项”信息。 |
| OpenCode 配置基础 | 解析 `opencode.json`，检查 `$schema`、`instructions`、`skills.paths`。 | JSON 可解析；保留 `https://opencode.ai/config.json`；`instructions` 指向 `AGENTS.md`；`skills.paths` 覆盖 `skills/harness` 与 `.opencode/skills`。 |
| Agent/skill 发现 | 检查 `.opencode/agents/*.md` frontmatter 和 `.opencode/skills/*/SKILL.md`。 | agent 均有 `description` 与有效 `mode`；skill 目录名与 `name` 一致。 |
| Command 发现 | 检查 `.opencode/commands/{name}.md` 或 `opencode.json.command`；启动 OpenCode 查看 command 列表。 | `/harness`、`/optimization-audit` 可见，且路由到预期 agent；仓库中不再出现未解释的 `.opencode/command/` 旧路径。 |
| Harness 生成规则 | 审阅 `skills/harness/SKILL.md` 与 `skills/harness/references/runtime-adapters.md`。 | OpenCode command 模板完整；生成路径为 `.opencode/commands/` 或明确声明的 `opencode.json.command`。 |
| QA OpenCode 模板 | 审阅或生成 QA agent 样例。 | OpenCode QA agent frontmatter 包含 `mode: subagent`；协作协议使用 `_workspace/` 文件交接；不包含 Claude Code team primitives。 |
| 发布版本闭合 | 搜索 README badge、`CHANGELOG.md`、`.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json` 的版本和 OpenCode 支持描述。 | 所有发布面能明确判断 OpenCode migration 属于同一版本或同一未发布状态。 |
| 文档运行时叙述 | 搜索 README、docs、site、privacy 中 Claude-only 表述。 | 通用使用路径写成 Claude Code 或 OpenCode；Claude plugin 安装被限定为 Claude Code marketplace/plugin；OpenCode local project mode 单独可执行。 |
| 文档链接质量 | 运行 Markdown/HTML 链接检查，或静态检查报告列出的缺失链接。 | 主路径链接存在；未落地文档明确标注 pending/forthcoming，不误导用户立即点击执行。 |

## 未验证项

1. 未实际启动 OpenCode TUI/CLI，也未端到端确认 `/harness`、`/optimization-audit` 是否出现在命令列表；command 路径判断来自三份报告中的静态审计和官方文档引用。
2. 未执行一次新的 OpenCode harness 生成 dry run，因此 QA 模板和 command 生成规则的修复效果仍需在实施后验证。
3. 未检查用户全局 OpenCode 配置、全局 `.claude/skills` 或全局 `.agents/skills`；本计划只覆盖当前仓库的项目级文件。
4. 未访问外部 GitHub、marketplace、OpenCode 或 Anthropic 链接，也未检查 GitHub Pages 线上内容是否与本地文件同步。
5. 未运行 markdownlint、HTML lint 或自动链接检查；发布文档质量项需要在修复后补充验证。
6. 未验证当前 OpenCode 版本是否支持 command markdown frontmatter 中的 `agent` 字段；若选择保留该字段，需要用实际 OpenCode 版本或 schema 再确认。
