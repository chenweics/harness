---
name: harness
description: "构建、设计和维护目标项目 harness。为 Claude Code 或 OpenCode 定义专业 agents，并生成这些 agents 使用的 skills。适用于：(1) '配置 harness'、'构建 harness'、'build a harness'，(2) '设计智能体团队'、'agent team 设计'，(3) 生成 OpenCode agents/skills、`.opencode/agents`、`.opencode/skills`、AGENTS.md，(4) 为新领域/新项目搭建基于 harness 的自动化体系，(5) '检查 harness'、'审计 harness'、'同步智能体/技能' 等目标项目既有 harness 运维请求。本仓库自身优化、发布前检查和 OpenCode 配置一致性检查使用 optimization-audit。"
---

# Harness — Agent Team & Skill Architect

这个 meta-skill 用于为目标领域或项目配置 harness：设计 agent team，定义各 agent 的职责，并生成它们使用的 skills。它同时支持 Claude Code 和 OpenCode 两种运行时。

**核心原则：**
1. 按所选运行时生成 agent 和 skill。Claude Code 使用 `.claude/agents/`、`.claude/skills/`；OpenCode 使用 `.opencode/agents/`、`.opencode/skills/`。
2. **Claude Code 默认使用 Agent Teams。OpenCode 默认使用 orchestrator + subagents + `_workspace/` 文件交接。** 不要把 OpenCode 说成支持 `TeamCreate`、`SendMessage`、`TaskCreate` 等 Claude Code Agent Teams primitives。
3. **登记运行时指针。** Claude Code 写入 `CLAUDE.md`，OpenCode 写入 `AGENTS.md`，只记录最小指针：触发规则和变更记录。
4. **harness 是会演化的系统。** 每次运行后根据反馈更新 agents、skills 和运行时指针文档。

## 工作流

### Phase 0: 现状审计

触发 harness skill 后，先确认目标项目已有状态和目标运行时。

1. 检查运行时信号：
   - Claude Code: `项目/.claude/`、`项目/CLAUDE.md`
   - OpenCode: `项目/.opencode/`、`项目/opencode.json`、`项目/opencode.jsonc`、`项目/AGENTS.md`
   - `.claude-plugin/` 是 Claude plugin 发布包信号；只有用户明确要求 Claude plugin 或 Claude Code 发布面时，才作为目标运行时判断依据
   - 如果两者同时存在，用一句话询问用户要修改哪个运行时
2. 按运行时读取现有文件：
   - Claude Code: `项目/.claude/agents/`、`项目/.claude/skills/`、`项目/CLAUDE.md`
   - OpenCode: `项目/.opencode/agents/`、`项目/.opencode/skills/`、`项目/AGENTS.md`、`项目/opencode.json*`
3. 根据现状选择执行路径：
   - **新建**: agents/skills 目录不存在或为空，从 Phase 1 完整执行
   - **扩展**: 已有 harness 且用户要求新增 agent/skill，按下面的 Phase 选择矩阵执行必要阶段
   - **运维**: 用户要求审计、修复、同步既有 harness，进入 Phase 7-5 运维工作流

**既有扩展时的 Phase 选择矩阵：**

| 变更类型 | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 | Phase 6 |
|----------|---------|---------|---------|---------|---------|---------|
| 新增 agent | 跳过，使用 Phase 0 结果 | 只决定放置位置 | 必须，含 3-0 | 需要专属 skill 时，含 4-0 | 修改 orchestrator | 必须 |
| 新增/修改 skill | 跳过 | 跳过 | 跳过 | 必须，含 4-0 | 连接关系变化时 | 必须 |
| 架构调整 | 跳过 | 必须 | 只改受影响 agents，含 3-0 | 只改受影响 skills，含 4-0 | 必须 | 必须 |

4. 对比现有 agents/skills 与运行时指针文档，发现 drift
5. 向用户汇报审计结果和执行计划

运行时细节优先参考 `references/runtime-adapters.md`。

### Phase 1: 领域分析

1. 从用户请求中识别领域、项目和目标产物
2. 识别核心任务类型：生成、验证、编辑、分析、迁移等
3. 基于 Phase 0 审计结果分析与既有 agents/skills 的冲突或重复
4. 浏览目标代码库，了解技术栈、数据模型和主要模块
5. **识别用户熟练度**：根据用词和问题深度调整沟通方式。对编码经验较少的用户，不要直接使用 `assertion`、`JSON schema` 等术语而不解释。

### Phase 2: 团队架构设计

#### 2-1. 选择执行模式

执行模式必须跟运行时匹配。Claude Code 中 Agent Teams 是优先默认值。OpenCode 没有等价团队通信 primitive，因此默认由 orchestrator 调用 subagents，并通过 `_workspace/` 文件连接结果。

| 模式 | 使用场景 | 特性 |
|------|----------|------|
| **Claude Code Agent Teams** | Claude Code 中需要 2 个以上 agents 协作、实时协调、交叉反馈 | `TeamCreate` + `SendMessage` + `TaskCreate`，团队可自协调 |
| **Claude Code Sub-agents** | 单 agent 任务，或只需要返回结果、不需要团队通信 | 直接调用 `Agent`，可用 `run_in_background` 并行 |
| **OpenCode Orchestrator + Subagents** | OpenCode 中需要角色拆分 | primary orchestrator 调用 subagents，通过 `_workspace/` handoff |
| **Hybrid** | 不同 Phase 特性不同 | Claude Code 混合 team/subagent；OpenCode 混合 subagent 阶段和文件整合阶段 |

**决策顺序：**
1. 先确认运行时。
2. Claude Code 且需要 2 个以上 agents 时，默认设计为 Agent Teams。
3. OpenCode 时，设计为 orchestrator + subagents + `_workspace/` 文件交接。
4. 只有当团队通信没有结构性价值，且仅需结果汇总时，才选择 Claude Code Sub-agents。
5. 如果不同 Phase 明显不同，采用 hybrid，并在 orchestrator 中标明每个 Phase 的执行模式。

详细比较和决策树见 `references/agent-design-patterns.md`。

#### 2-2. 选择架构模式

1. 将任务拆成专业领域
2. 选择 agent team 结构：
   - **Pipeline**: 顺序依赖任务
   - **Fan-out/Fan-in**: 并行独立任务后汇总
   - **Expert Pool**: 按场景选择专家
   - **Producer-Reviewer**: 生成后质量审核
   - **Supervisor**: 中央 agent 管理状态并动态分配
   - **Hierarchical Delegation**: 上级递归委派给下级

#### 2-3. Agent 拆分标准

从专业性、并行性、上下文负担、可复用性四个维度判断。详细表见 `references/agent-design-patterns.md`。既有 agent 的重复和复用在 Phase 3-0 处理。

### Phase 3: 生成 Agent 定义

#### 3-0. 检查既有 Agent 重复

新建 agent 前，检查所选运行时的现有 agents：`.claude/agents/` 或 `.opencode/agents/`。重复构建 harness 时，角色相近的 agents 很容易以不同名称累积。

重复分类和复用设计见 `references/agent-design-patterns.md`。

**所有 agents 都必须写成运行时对应的 agent 文件。** Claude Code 使用 `项目/.claude/agents/{name}.md`，OpenCode 使用 `项目/.opencode/agents/{name}.md`。禁止只把角色写进工具调用 prompt 而不创建 agent 文件。原因：

- 文件化定义才能在下一次会话复用
- 协作协议必须明确，团队协作质量才稳定
- harness 的核心价值是把 agent 的“谁”和 skill 的“怎么做”分离

即使 Claude Code 使用内置类型 `general-purpose`、`Explore`、`Plan`，也要创建 agent 定义文件。内置类型用于 Agent 工具的 `subagent_type` 参数，agent 文件保存角色、原则和协议。OpenCode agent 文件在 frontmatter 中写 `mode: subagent` 或 `mode: primary`，正文写角色、原则和输入/输出协议。

**模型设置：** Claude Code agent 使用 `model: "opus"`，调用 Agent 工具时必须显式传入 `model: "opus"`。OpenCode 尊重用户已有 `opencode.json` 中的 model/provider 配置；除非用户明确要求，不要在生成的配置中添加 `model` 或 `provider`。

**团队重组：** Claude Code 每个会话只能有一个活跃 team，但可以在 Phase 间解散旧 team 并创建新 team。若 pipeline 每个阶段需要不同专家组合，先把前一 team 的产物写入文件，清理 team，再创建下一 team。

每个 agent 文件必须包含：核心职责、工作原则、输入/输出协议、错误处理、协作协议。Claude Code Agent Teams 模式增加 `## 团队通信协议`，写明消息收发对象和任务请求范围。OpenCode 增加 `## 文件协作协议`，写明 `_workspace/` 输入、输出和 handoff 顺序。

定义模板见 `references/agent-design-patterns.md` 和 `references/team-examples.md`。

**包含 QA agent 时的要求：**

- Claude Code QA agent 使用 `general-purpose` 类型；`Explore` 只读，无法执行验证脚本
- OpenCode QA agent 使用 `.opencode/agents/{name}.md`，frontmatter 必须包含 `mode: subagent`，并通过 `_workspace/` 文件交接验证结果
- QA 重点不是“存在检查”，而是**边界交叉比较**：同时读取 API 响应和前端 hook，比对 shape
- QA 不只在全部完成后执行一次，而是在每个模块完成后增量执行
- 详见 `references/qa-agent-guide.md`

### Phase 4: 生成 Skills

按运行时创建每个 agent 使用的 skills。Claude Code 使用 `项目/.claude/skills/{name}/SKILL.md`，OpenCode 使用 `项目/.opencode/skills/{name}/SKILL.md`。详细写法见 `references/skill-writing-guide.md`。

#### 4-0. 检查既有 Skill 重复

新建 skill 前，检查所选运行时的现有 skills：`.claude/skills/` 或 `.opencode/skills/`。重复构建 harness 时，功能重叠的 skills 很容易以不同名称累积。

重复分类和泛化方式见 `references/skill-writing-guide.md`。

#### 4-1. Skill 结构

```text
skill-name/
├── SKILL.md (必需)
│   ├── YAML frontmatter (name, description 必需)
│   └── Markdown 正文
└── Bundled Resources (可选)
    ├── scripts/    - 重复、确定性的可执行代码
    ├── references/ - 按需读取的参考文档
    └── assets/     - 输出使用的文件，如模板、图片
```

#### 4-2. Description 写法：主动触发

description 是 skill 的核心触发机制。Claude Code 和 OpenCode 都会从 available skills 的 name + description 判断是否使用 skill，因此 description 要写得主动、具体。OpenCode 中文路径中，把中文触发表达放在前面。

**差例：** `"处理 PDF 文档的 skill"`

**好例：** `"读取 PDF 文件，提取文本/表格，合并、拆分、旋转、水印、加密、OCR。用户提到 .pdf、PDF 报告或需要从 PDF 提取结构化数据时必须使用此技能。"`

核心：同时写清 skill 做什么、何时触发，并区分不该触发的边界。

#### 4-3. 正文写作原则

| 原则 | 说明 |
|------|------|
| **说明原因** | 少用空泛的 ALWAYS/NEVER，写明为什么。LLM 理解原因后，在边界情况中更稳定。 |
| **保持精简** | 上下文窗口是公共资源。SKILL.md 目标小于 500 行，细节移到 references/。 |
| **泛化规则** | 不针对单个例子打补丁，提炼可覆盖多输入的原则。 |
| **打包重复代码** | 测试中 agents 反复写同一脚本时，把脚本放入 `scripts/`。 |
| **使用命令式** | 用“执行、检查、输出、不要”等指令式表达。 |

#### 4-4. Progressive Disclosure

skill 使用三层加载控制上下文：

| 层级 | 加载时机 | 大小目标 |
|------|----------|----------|
| **Metadata** | 始终在上下文中 | 约 100 词 |
| **SKILL.md 正文** | skill 触发时 | 小于 500 行 |
| **references/** | 需要时读取 | 不限，脚本可不读直接执行 |

**大小管理规则：**

- SKILL.md 接近 500 行时，把细节拆到 references/，正文保留何时读取的指针
- 300 行以上 reference 文件顶部必须有目录
- 有领域/框架差异时，在 references/ 下按领域拆分，只读相关文件

```text
cloud-deploy/
├── SKILL.md (工作流 + 选择指南)
└── references/
    ├── aws.md    <- 仅选择 AWS 时读取
    ├── gcp.md
    └── azure.md
```

#### 4-5. Skill 与 Agent 连接原则

- 1 个 agent 可连接 1 到多个 skills
- 多个 agents 可共享同一 skill
- skill 描述“怎么做”，agent 描述“谁来做”

详细写法、示例和数据 schema 见 `references/skill-writing-guide.md`。

### Phase 5: 集成与编排

orchestrator 是一个顶层 skill 或 primary agent，用来把各 agents 和 skills 组合成完整工作流。Phase 4 的 skills 定义每个 agent 如何完成任务；orchestrator 定义谁在什么时候、按什么顺序协作。模板见 `references/orchestrator-template.md` 和 `references/runtime-adapters.md`。

**扩展既有 harness 时修改 orchestrator：** 不要重新创建一个新的 orchestrator。把新增 agent 反映到团队配置、任务分配和数据流中，并在 description 里加入相关触发词。

#### 5-0. Orchestrator 模式

**Claude Code Agent Teams:** orchestrator 通过 `TeamCreate` 创建 team，用 `TaskCreate` 分配任务。成员用 `SendMessage` 直接沟通并自协调。leader 监控进度并整合结果。

```text
[orchestrator/leader]
    ├── TeamCreate(team_name, members)
    ├── TaskCreate(tasks with dependencies)
    ├── team members coordinate through SendMessage
    ├── collect and integrate outputs
    └── clean up team
```

**Claude Code Sub-agents:** orchestrator 直接调用 `Agent`。并行执行用 `run_in_background: true`，结果只返回给主上下文。适合不需要团队通信的场景。

**OpenCode Orchestrator + Subagents:** OpenCode 不使用 `TeamCreate`、`SendMessage`、`TaskCreate`。orchestrator 维护任务清单，调用 specialist subagents，所有中间产物通过 `_workspace/` 文件交接。

```text
[OpenCode orchestrator]
    ├── write task plan (`_workspace/tasks.md`)
    ├── run subagent-1 -> `_workspace/01_subagent_1.md`
    ├── run subagent-2 -> `_workspace/01_subagent_2.md`
    ├── read files and integrate results
    └── produce final output
```

**Hybrid:** 按 Phase 混合模式。常见组合：

- 并行收集（subagents）-> 共识整合（team）
- team 生成 -> subagent 独立验证
- Phase 间 `TeamDelete` 后重新 `TeamCreate`
- OpenCode 并行 subagents -> 文件整合和验证

使用 hybrid 时，在 orchestrator 的每个 Phase 顶部标明执行模式，例如 `**执行模式:** Agent Teams`。

#### 5-1. 数据交接协议

| 策略 | 方式 | 模式 | 适用情况 |
|------|------|------|----------|
| **消息** | `SendMessage` 直接通信 | Claude Code team | 实时协调、反馈、轻量状态 |
| **任务** | `TaskCreate`/`TaskUpdate` | Claude Code team | 进度追踪、依赖关系、任务认领 |
| **文件** | 约定路径写入/读取 | team、subagent、OpenCode | 大数据、结构化产物、审计追踪 |
| **返回值** | `Agent` 返回消息 | Claude Code subagent | 主上下文直接收集结果 |

推荐组合：

- Team: 任务 + 文件 + 消息
- Sub-agent: 返回值 + 文件
- OpenCode: 文件必需 + `_workspace/tasks.md` + subagent 返回摘要
- Hybrid: 按每个 Phase 的模式选择

文件交接规则：

- 在工作目录下创建 `_workspace/` 保存中间产物
- 文件名：`{phase}_{agent}_{artifact}.{ext}`，例如 `01_analyst_requirements.md`
- 只把最终产物写到用户指定路径；保留 `_workspace/` 便于验证和审计

#### 5-2. 错误处理

orchestrator 必须包含错误处理。原则：失败后重试一次；再次失败时继续处理可用结果，并在报告中明确缺口；冲突数据保留并标注来源，不要静默删除。

详细策略见 `references/orchestrator-template.md`。

#### 5-3. 团队规模指南

| 任务规模 | 推荐成员数 | 每人任务数 |
|----------|------------|------------|
| 小型，5 到 10 个任务 | 2 到 3 人 | 3 到 5 个 |
| 中型，10 到 20 个任务 | 3 到 5 人 | 4 到 6 个 |
| 大型，20 个以上任务 | 5 到 7 人 | 4 到 5 个 |

成员越多协调成本越高。3 个聚焦成员通常比 5 个松散成员更有效。

#### 5-4. 注册运行时指针

完成后，在运行时指针文档中登记最小信息。Claude Code 使用 `CLAUDE.md`，OpenCode 使用 `AGENTS.md`。指针文档会在新会话中加载，因此只记录 harness 存在和触发规则即可，细节由 orchestrator skill 或 command 处理。

````markdown
## Harness: {领域名}

**目标:** {harness 的核心目标一句话}

**触发:** 处理 {领域} 相关任务时使用 `{orchestrator-skill-name}` skill。OpenCode 可使用 `/harness {请求}`。简单问题可以直接回答。

**变更记录:**
| 日期 | 变更内容 | 对象 | 原因 |
|------|----------|------|------|
| {YYYY-MM-DD} | 初始配置 | 全部 | - |
````

**不要写入指针文档的内容：** agent 列表、skill 列表、目录结构、完整执行规则。这些由运行时目录和 orchestrator 维护，重复记录会产生 drift。

修改 OpenCode `opencode.json` 时，保留 `$schema: "https://opencode.ai/config.json"`，只使用 schema-valid 字段，例如 `instructions`、`skills.paths`、`command`、`agent`。除非用户要求，不设置 model/provider/permission。修改后提醒用户重启 OpenCode。

#### 5-5. 支持后续任务

orchestrator 必须支持初次运行后的追加修改。

1. 在 orchestrator description 中加入后续关键词：`重新执行`、`再次运行`、`更新`、`修改`、`补充`、`只重做 {领域} 的 {部分}`、`基于之前结果`、`改进结果`
2. 在工作流开始处检查既有产物：
   - `_workspace/` 存在且用户要求局部修改 -> 只重跑对应 agent
   - `_workspace/` 存在且用户给出新输入 -> 归档旧 `_workspace/` 后新建
   - `_workspace/` 不存在 -> 初次运行
3. 在 agent 定义中写明重跑行为：读取之前产物，按用户反馈只修改相关部分

### Phase 6: 验证与测试

详细方法见 `references/skill-testing-guide.md`。

#### 6-1. 结构验证

- agents 位于所选运行时的正确目录：`.claude/agents/` 或 `.opencode/agents/`
- skill frontmatter 包含有效的 `name` 和 `description`
- agent 之间引用一致
- Claude Code 路径不生成 `.claude/commands/`
- OpenCode 路径的 `opencode.json` schema-valid，`AGENTS.md` 指针有效，仅在有需要时生成 `.opencode/commands/`

#### 6-2. 按执行模式验证

- **Agent Teams**: 通信路径、任务依赖和团队规模合理
- **Sub-agents**: 输入/输出连接、`run_in_background`、返回值收集逻辑正确
- **Hybrid**: 每个 Phase 标明执行模式，Phase 边界的数据交接不断裂
- **OpenCode**: 生成物中没有 Claude-only primitives 或 `## 团队通信协议`，所有 subagent 的输入/输出都连接到 `_workspace/` handoff

#### 6-3. Skill 运行测试

1. 为每个 skill 编写 2 到 3 个真实测试 prompt。OpenCode 中文路径必须包含中文 should-trigger prompt。
2. 可行时执行 with-skill vs without-skill 对比。
3. 用定性反馈和定量 assertion 评估结果。
4. 发现问题后把反馈泛化到 skill 中，重新测试。
5. 如果测试中反复生成同一辅助脚本，把脚本打包到 `scripts/`。

#### 6-4. Trigger 验证

为每个 skill 准备：

- 8 到 10 个 should-trigger 查询
- 8 到 10 个 should-NOT-trigger near-miss 查询

near-miss 要测试真实边界，例如 xlsx skill vs 图片转换，而不是无关的“写 Fibonacci 函数”。同时检查与既有 skills 的触发冲突。

#### 6-5. Dry Run

- 检查 orchestrator Phase 顺序是否合理
- 检查数据路径是否有 dead link
- 检查每个 agent 输入是否来自前一 Phase 输出
- 检查错误场景 fallback 是否可执行

#### 6-6. 测试场景

orchestrator 必须包含 `## 测试场景`，至少写 1 个正常流程和 1 个错误流程。

### Phase 7: Harness 演化

harness 不是一次性静态产物。它应根据用户反馈持续演化。

#### 7-1. 收集运行后反馈

每次 harness 运行完成后，给用户反馈机会：

- “结果中有哪些需要改进？”
- “agent team 或工作流哪里需要调整？”

如果用户没有反馈，继续下一步；不要强迫，但必须提供机会。

#### 7-2. 反馈映射

| 反馈类型 | 修改对象 | 示例 |
|----------|----------|------|
| 结果质量 | 对应 agent 的 skill | “分析太浅” -> 在 skill 中加入深度标准 |
| Agent 角色 | agent 定义 `.md` | “还需要安全审查” -> 新增 agent |
| 工作流顺序 | orchestrator skill | “应该先验证” -> 调整 Phase 顺序 |
| 团队结构 | orchestrator + agents | “这两个可以合并” -> 合并 agents |
| 触发缺失 | skill description | “这个说法不会触发” -> 扩展 description |

#### 7-3. 变更记录

所有变更都记录在运行时指针文档的 **变更记录** 表中：Claude Code 使用 `CLAUDE.md`，OpenCode 使用 `AGENTS.md`。

```markdown
**变更记录:**
| 日期 | 变更内容 | 对象 | 原因 |
|------|----------|------|------|
| 2026-04-05 | 初始配置 | 全部 | - |
| 2026-04-07 | 新增 QA agent | agents/qa.md | 结果质量验证不足 |
| 2026-04-10 | 增加语气指南 | skills/content-creator | 用户反馈“太生硬” |
```

#### 7-4. 演化触发

除了用户明确要求“修改 harness”，也在以下场景主动建议演化：

- 同类反馈重复出现 2 次以上
- agent 反复出现同类失败
- 观察到用户频繁绕过 orchestrator 手动执行流程

#### 7-5. 运维工作流

用于既有 harness 的检查、修复和同步。

1. **现状审计**：比较所选运行时的 agents/skills 目录与 orchestrator 配置，列出不一致项并向用户报告
2. **渐进修改**：按用户请求添加、修改或删除 agents/skills；一次只改一类问题，每次改后同步
3. **更新指针变更记录**：记录日期、变更内容、对象和原因
4. **验证变更**：按 Phase 6-1 检查结构；影响触发时执行 Phase 6-4；大改动执行 Phase 6-3 和 6-5；最后确认指针文档与文件一致

## 产物检查清单

- [ ] 已确认目标运行时：Claude Code / OpenCode
- [ ] Claude Code: 已生成 `项目/.claude/agents/` agent 定义文件，即使用内置类型也必须有文件
- [ ] Claude Code: 已生成 `项目/.claude/skills/` skills
- [ ] OpenCode: 已生成 `项目/.opencode/agents/` agent 文件，包含 `mode: subagent` 或 `mode: primary`
- [ ] OpenCode: 已生成 `项目/.opencode/skills/` skills
- [ ] OpenCode: 已登记 `AGENTS.md` 指针，并确认 `opencode.json` schema-valid
- [ ] 已生成 orchestrator skill 或 primary agent，包含数据流、错误处理、测试场景
- [ ] 已标明执行模式
- [ ] Claude Code Agent 调用显式使用 `model: "opus"`
- [ ] OpenCode 产物不包含 Claude-only primitives 或章节：`TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete`、`## 团队通信协议`
- [ ] OpenCode 包含支持中文请求的 description、prompt 和测试 prompt
- [ ] 新建 agent 前完成既有 agent 重复检查
- [ ] 新建 skill 前完成既有 skill 重复检查
- [ ] 没有生成 `.claude/commands/`
- [ ] 与既有 agents/skills 无冲突
- [ ] skill description 足够主动，并包含后续任务关键词
- [ ] SKILL.md 小于 500 行；超过时拆分到 references/
- [ ] 已用 2 到 3 个测试 prompt 做执行验证
- [ ] 已完成 trigger 验证
- [ ] 已在 `CLAUDE.md` 或 `AGENTS.md` 登记 harness 指针和变更记录
- [ ] orchestrator 开头包含上下文检查，能区分初次、后续和局部重跑

## 参考

- Harness 模式: `references/agent-design-patterns.md`
- 运行时映射: `references/runtime-adapters.md`
- 既有 harness 示例: `references/team-examples.md`
- Orchestrator 模板: `references/orchestrator-template.md`
- Skill 写作指南: `references/skill-writing-guide.md`
- Skill 测试指南: `references/skill-testing-guide.md`
- QA agent 指南: `references/qa-agent-guide.md`
