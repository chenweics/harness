<p align="center">
  <img src="harness_banner.png" alt="Harness Banner" width="600">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.3.0-brightgreen.svg" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Claude_Code_%2B_OpenCode-Harness-purple.svg" alt="Claude Code and OpenCode Harness">
  <img src="https://img.shields.io/badge/Patterns-6_Architectures-orange.svg" alt="6 Architecture Patterns">
  <img src="https://img.shields.io/badge/Mode-Agent_Teams-green.svg" alt="Agent Teams">
  <a href="https://github.com/revfactory/harness/stargazers"><img src="https://img.shields.io/github/stars/revfactory/harness?style=social" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="#类别--harness-在哪里"><img src="https://img.shields.io/badge/Layer-L3%20Meta--Factory-orange" alt="Layer"></a>
  <a href="#类别--harness-在哪里"><img src="https://img.shields.io/badge/Sub--layer-Team--Architecture%20Factory-teal" alt="Sub-layer"></a>
  <a href="#"><img src="https://img.shields.io/badge/README-EN%20%7C%20ZH%20%7C%20JA-lightgrey" alt="i18n"></a>
</p>

# Harness — 面向 Claude Code 和 OpenCode 的团队架构工厂

[English](README.md) | **中文** | [日本語](README_JA.md)

> **Harness 是面向 Claude Code 和 OpenCode 的 team-architecture factory。** 只要说 **“配置 harness”**、**“build a harness for this project”** 或 **“ハーネスを構成して”**，它就能把你的领域描述转换成 agent team 以及这些 agents 使用的 skills，并从 6 种预定义团队架构模式中选择合适方案。

## 概览

Harness 是一个架构工具，用来把复杂任务拆解并编排为专业 agent team。Claude Code 路径生成 `.claude/agents/`、`.claude/skills/` 和 `CLAUDE.md`；OpenCode 路径生成 `.opencode/agents/`、`.opencode/skills/`、`AGENTS.md`，必要时生成 `.opencode/commands/`。OpenCode 路径优先支持中文 prompt 和中文用户可见的 agent/skill 正文。

## 类别 — Harness 在哪里

Harness 位于 Claude Code / OpenCode 生态中的 **L3 Meta-Factory** 层，也就是“生成其他 harness 的层”。在这个层级中，Harness 选择的是 **Team-Architecture Factory** 子层。

| 层级 | 做什么 | 相邻项目 |
|------|--------|----------|
| **L3 — Meta-Factory / Team-Architecture Factory**，本项目 | 领域描述 -> agent team + skills，6 种预定义 team pattern | - |
| L3 — Meta-Factory / Runtime-Configuration Factory | 生成确定性、可重复的运行时配置 | [coleam00/Archon](https://github.com/coleam00/Archon) |
| L3 — Meta-Factory / Codex Runtime Port | 同一概念的 Codex runtime 版本 | [SaehwanPark/meta-harness](https://github.com/SaehwanPark/meta-harness) |
| L2 — Cross-Harness Workflow | 在多个 harness 之上标准化 skills、rules 和 hooks | [affaan-m/ECC](https://github.com/affaan-m/everything-claude-code) |

Archon 生成确定性 runtime 配置。Harness 生成团队架构，包括 Pipeline、Fan-out/Fan-in、Expert Pool、Producer-Reviewer、Supervisor、Hierarchical Delegation，以及 agents 使用的 skills。两者属于同一 L3 的不同子层，可单独使用，也可组合使用。

## 核心功能

- **Agent team 设计**：支持 Pipeline、Fan-out/Fan-in、Expert Pool、Producer-Reviewer、Supervisor、Hierarchical Delegation 6 种架构模式。
- **Skill 生成**：基于 Progressive Disclosure 管理上下文，自动生成 agent 使用的 skills。
- **Orchestration**：包含 agent 间数据交接、错误处理和团队协调协议。
- **验证体系**：包含 trigger 验证、dry run、with-skill vs without-skill 对比测试。

## Harness 演化机制

Harness 演化机制把“什么有效、什么无效”的差异反馈给 factory，让下一代 harness 生成结果更接近可发布状态。实际项目使用生成出的 harness 后，`/harness:evolve` skill 会捕获初始架构和最终发布架构之间的变化，并反馈给 factory。下一次生成相似领域 harness 时，会从更接近最终状态的草稿开始。

```text
初始 harness -> 实际项目使用 -> 发布 harness
                                  |
                                  v  (/harness:evolve 捕获差异)
                            +-------------+
                            |   factory   | <- 更好的下一代草稿
                            +-------------+
```

## 工作流

```text
Phase 1: 领域分析
    ↓
Phase 2: 团队架构设计，选择 Agent Teams / Sub-agents / OpenCode orchestration
    ↓
Phase 3: 生成 agent 定义，写入 .claude/agents/ 或 .opencode/agents/
    ↓
Phase 4: 生成 skills，写入 .claude/skills/ 或 .opencode/skills/
    ↓
Phase 5: 集成和 orchestration
    ↓
Phase 6: 验证和测试
```

## 安装

### Claude Code Marketplace 安装

在 Claude Code 交互式命令输入中执行：

```text
/plugin marketplace add revfactory/harness
/plugin install harness@harness-marketplace
```

### Claude Code 全局 skill 安装

```shell
# 将 skills 目录复制到 ~/.claude/skills/harness/
cp -r skills/harness ~/.claude/skills/harness
```

### OpenCode 项目安装

在本仓库根目录运行 OpenCode。仓库内置的 `opencode.json` 会加载 `AGENTS.md` 和 `skills/harness/SKILL.md`。

`.claude-plugin/` 仅用于 Claude Code marketplace/plugin 发布，不参与 OpenCode runtime discovery。

```shell
opencode
/harness 为这个项目配置一个代码审查团队
```

### OpenCode 用户目录安装

如需在多个项目中全局使用 Harness，把 `skills/harness/` 安装到 `~/.config/opencode/skills/harness/`。详见 [docs/opencode-user-install.md](docs/opencode-user-install.md)。

## 插件结构

```text
harness/
├── .claude-plugin/
│   └── plugin.json                 # plugin manifest
├── .opencode/
│   └── commands/
│       └── harness.md              # OpenCode command entry
├── opencode.json                   # OpenCode project config
├── AGENTS.md                       # OpenCode project instructions
├── skills/
│   └── harness/
│       ├── SKILL.md                # main skill definition
│       └── references/
│           ├── agent-design-patterns.md
│           ├── orchestrator-template.md
│           ├── runtime-adapters.md
│           ├── team-examples.md
│           ├── skill-writing-guide.md
│           ├── skill-testing-guide.md
│           └── qa-agent-guide.md
└── README.md
```

## 使用方式

Claude Code 中可以这样触发：

```text
配置 harness
设计一个 harness
为这个项目构建 agent team
```

OpenCode 中可以这样触发：

```text
/harness 为这个项目配置一个代码审查团队
/harness 设计智能体团队并生成 OpenCode agents 和 skills
```

### 执行模式

| 模式 | 说明 | 推荐场景 |
|------|------|----------|
| **Claude Code Agent Teams** | `TeamCreate` + `SendMessage` + `TaskCreate` | Claude Code 中需要 2 个以上 agents 协作 |
| **Claude Code Sub-agents** | 直接调用 Agent 工具 | 单次任务，不需要 team 通信 |
| **OpenCode Orchestrator + Subagents** | primary orchestrator + `.opencode/agents/` + `_workspace/` 文件交接 | OpenCode 项目和中文优先工作流 |

<p align="center">
  <img src="harness_team.png" alt="Harness Agent Team" width="500">
</p>

### 架构模式

| 模式 | 说明 |
|------|------|
| Pipeline | 顺序依赖任务 |
| Fan-out/Fan-in | 并行独立任务后汇总 |
| Expert Pool | 根据场景选择专家 |
| Producer-Reviewer | 生成后质量审核 |
| Supervisor | 中央 agent 动态分配和管理状态 |
| Hierarchical Delegation | 上级递归委派给下级 |

## 产物

Harness 生成的文件示例：

```text
project/
├── .claude/
│   ├── agents/
│   │   ├── analyst.md
│   │   ├── builder.md
│   │   └── qa.md
│   └── skills/
│       ├── analyze/
│       │   └── SKILL.md
│       └── build/
│           ├── SKILL.md
│           └── references/
└── .opencode/
    ├── agents/
    │   ├── analyst.md
    │   ├── builder.md
    │   └── qa.md
    ├── commands/
    └── skills/
        ├── analyze/
        │   └── SKILL.md
        └── build/
            └── SKILL.md
```

## 使用案例 — 可以直接复制这些 prompt

**深度研究**

```text
配置一个研究 harness。需要一个 agent team，可以从多个角度研究任意主题：Web 搜索、学术资料、社区反馈，并在交叉验证后生成综合报告。
```

**网站开发**

```text
配置一个全栈网站开发 harness。需要设计、前端 React/Next.js、后端 API、QA 测试 agents，从 wireframe 到部署按 pipeline 协作。
```

**Webtoon 制作**

```text
配置一个 webtoon 单集制作 harness。需要故事编写、角色设计 prompt、panel layout 规划、对白编辑 agents，并从风格一致性角度互相 review。
```

**YouTube 内容策划**

```text
配置一个 YouTube 内容制作 harness。需要趋势调研、脚本编写、标题/标签 SEO 优化、缩略图概念规划，并由 supervisor agent 协调。
```

**代码审查**

```text
配置一个综合代码审查 harness。让架构、安全漏洞、性能瓶颈、代码风格 reviewers 并行审计，并把结果整合成一份报告。
```

**技术文档**

```text
为这个代码库配置一个自动生成 API 文档的 harness。需要 endpoint 分析、说明撰写、示例生成和完整性 review，按 pipeline 处理。
```

**数据 pipeline 设计**

```text
配置一个数据 pipeline 设计 harness。让 schema 设计、ETL 逻辑、数据验证规则、监控配置 agents 按层级委派协作。
```

**营销活动**

```text
配置一个营销活动制作 harness。需要目标市场研究、广告文案、视觉概念设计、A/B 测试计划，并带有迭代质量 review。
```

## 共存 — Harness 与相邻项目

Harness 并不是 Claude Code / OpenCode / agent framework 生态中的孤立项目。下面的项目位于相邻层级，可以按用途选择或组合。

| 项目 | 定位 | 与 Harness 的关系 |
|------|------|-------------------|
| [coleam00/Archon](https://github.com/coleam00/Archon) | runtime configuration factory | 同属 L3，相邻子层。Archon 负责 runtime determinism，Harness 负责 team architecture |
| [SaehwanPark/meta-harness](https://github.com/SaehwanPark/meta-harness) | 同一概念的 Codex port | 同属 L3，不同 runtime |
| [affaan-m/ECC](https://github.com/affaan-m/everything-claude-code) | 在现有 harness 上的 workflow 标准化层 | 不同层级。ECC 标准化多个 harness，Harness 生成 harness |
| [wshobson/agents](https://github.com/wshobson/agents) | subagents / skills catalog | 部件目录。Harness 做团队设计，可吸收 catalog 中的 agents/skills |
| [LangGraph](https://langchain-ai.github.io/langgraph/) | 状态图 orchestration，LLM-agnostic | 如果核心需求是长运行和状态恢复，用 LangGraph；如果核心需求是 Claude/OpenCode native 的快速 team design，用 Harness |

## 使用 Harness 构建的项目

### Harness 100

**[revfactory/harness-100](https://github.com/revfactory/harness-100)**：10 个领域、100 个 production-ready agent team harness，双语包。每个 harness 包含 4 到 5 个专业 agents、orchestrator skill 和领域专用 skills，全部由本 plugin 生成。

### 研究：Harness 前后 A/B 测试

**[revfactory/claude-code-harness](https://github.com/revfactory/claude-code-harness)**：对 15 个软件工程任务进行控制实验，测量结构化预配置对 LLM code agent 输出质量的影响。

| 指标 | 不使用 Harness | 使用 Harness | 改进 |
|------|:-:|:-:|:-:|
| 平均质量分 | 49.5 | 79.3 | **+60%** |
| 胜率 | - | - | **100%** (15/15) |
| 输出方差 | - | - | **-32%** |

核心发现：任务难度越高，改进越明显，Basic +23.8、Advanced +29.6、Expert +36.2。

**建议完整引用：** 平均质量 +60% (49.5 -> 79.3)，15/15 胜率，输出方差 -32% (n=15，作者自测 A/B，第三方复现实验进行中)。

论文全文：*Hwang, M. (2026). Harness: Structured Pre-Configuration for Enhancing LLM Code Agent Output Quality.*

## 要求

- Claude Code Agent Teams 路径：[启用 Agent Teams](https://code.claude.com/docs/en/agent-teams)：`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
- OpenCode 路径：使用 OpenCode 项目配置，不需要 Claude Code experimental flag。

## FAQ

<details>
<summary><b>Q1. “+60%”是否过度包装？</b></summary>

**A.** +60% 来自**作者自测 A/B，n=15，15 个任务，在姊妹仓库 `claude-code-harness` 中测量**。本仓库引用该数值时，会同时写明“n=15、作者自测、第三方复现实验进行中”。组织内部采用前，建议用 2 到 4 周 pilot 测量自己的数据。

**Evidence:**
- 作者 A/B: [revfactory/claude-code-harness](https://github.com/revfactory/claude-code-harness)
- 论文: *Hwang, M. (2026). Harness: Structured Pre-Configuration for Enhancing LLM Code Agent Output Quality*
</details>

<details>
<summary><b>Q2. 为什么叫 “harness factory”，不是 “harness builder”？它和 Archon 竞争吗？</b></summary>

**A.** Archon 更像 **Runtime-Configuration Factory**，生成确定性 runtime 配置。Harness 是 **Team-Architecture Factory**，生成 agent team 架构，包括团队结构、消息协议和 review gates。两者位于同一 L3 Meta-Factory 层的相邻子层，用途不同。需要 deterministic runtime 时用 Archon；需要 6 种 team architecture 预定义模式时用 Harness；也可以先用 Harness 设计架构，再用 runtime 工具部署。

**Evidence:**
- Archon 自我定位: [clawfit docs/reference-levels.md](https://github.com/hongsw/clawfit/blob/main/docs/reference-levels.md)
- 子层声明: 本 README 的“类别 — Harness 在哪里”章节
- Archon 仓库: [github.com/coleam00/Archon](https://github.com/coleam00/Archon)
</details>

<details>
<summary><b>Q3. Harness 只支持 Claude Code 吗？OpenCode、Gemini、Codex 呢？</b></summary>

**A.** 当前 Harness 支持 Claude Code 和 OpenCode。Claude Code 是原始 plugin runtime，也是公开 A/B 测量的基准。OpenCode 支持使用 `opencode.json`、`AGENTS.md`、`.opencode/agents/`、`.opencode/skills/` 和 `_workspace/` 文件编排。Codex 方向已有同一概念的公开 port：[SaehwanPark/meta-harness](https://github.com/SaehwanPark/meta-harness)。

**Evidence:**
- Codex port: [github.com/SaehwanPark/meta-harness](https://github.com/SaehwanPark/meta-harness)
- Cross-runtime scaffolder: [github.com/Gizele1/harness-init](https://github.com/Gizele1/harness-init)
</details>

## License

Apache 2.0
