# Agent Team Design Patterns

## 执行模式：Claude Code Teams、Sub-agents 与 OpenCode Orchestration

先理解运行时差异，再选择合适的团队模式。运行时文件位置和 primitive 映射优先参考 `runtime-adapters.md`。Claude Code 可使用 Agent Teams primitives；OpenCode 使用 orchestrator + subagents + `_workspace/` 文件交接来实现同类团队架构。

### Claude Code Agent Teams，Claude Code 优先模式

team leader 使用 `TeamCreate` 创建团队，成员作为独立 Claude Code 实例运行。成员之间用 `SendMessage` 直接通信，并通过共享任务列表 `TaskCreate`/`TaskUpdate` 自协调。

```text
[leader] <-> [member A] <-> [member B]
   |             |             |
   +------ shared task list ----+
```

**核心工具：**

- `TeamCreate`: 创建团队并启动成员
- `SendMessage({to: name})`: 给指定成员发消息
- `SendMessage({to: "all"})`: 广播，成本高，少用
- `TaskCreate` / `TaskUpdate`: 管理共享任务列表

**特点：**

- 成员之间可以直接讨论、质疑和验证
- 信息不必全部经过 leader
- 可通过共享任务列表自协调和认领任务
- 成员空闲时会自动通知 leader
- 可在危险操作前用计划审批模式检查

**限制：**

- 每个会话只能有一个活跃 team，但可以在 Phase 间解散旧 team 并创建新 team
- 不支持嵌套 team，成员不能再创建自己的 team
- leader 固定，不能转移
- token 成本较高

**团队重组模式：**
如果不同 Phase 需要不同专家组合，先把旧团队产物写入 `_workspace/`，再清理旧 team，最后创建新 team。新 team 可读取旧产物继续工作。

### Sub-agents，轻量模式

主 agent 通过 `Agent` 工具创建 subagent。subagent 只把结果返回给主 agent，彼此之间不通信。

```text
[main] -> [sub A] -> result
       -> [sub B] -> result
       -> [sub C] -> result
```

**核心工具：**

- `Agent(prompt, subagent_type, run_in_background)`: 创建 subagent

**特点：**

- 轻量、快速
- 结果会摘要回主上下文
- token 使用更可控

**限制：**

- subagents 之间不能直接通信
- 主 agent 负责全部协调
- 不适合需要实时协作、互相挑战的任务

### OpenCode Orchestration，文件模式

OpenCode 不使用 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate` 或 `TeamDelete`。orchestrator 调用 specialist subagents，每个 subagent 将产物保存到 `_workspace/`。后续 subagent 通过文件路径读取上游产物。

```text
[orchestrator]
      ├── subagent A -> _workspace/01_a.md
      ├── subagent B -> _workspace/01_b.md
      └── read + integrate -> final output
```

**特点：**

- 与 OpenCode 原生配置兼容：`opencode.json`、`.opencode/agents/`、`.opencode/skills/`
- 文件审计链清晰
- 自然支持中文 prompt 和中文 agent/skill 正文

**限制：**

- 不是成员之间的实时直接对话
- 协调依赖 orchestrator 和文件 handoff
- 生成的 OpenCode 产物不能引用 Claude-only primitives

### 模式选择决策树

```text
先判断目标运行时。
├── OpenCode -> OpenCode Orchestration
│              primary orchestrator + subagents + `_workspace/` 文件交接。
└── Claude Code -> 是否需要 2 个以上 agents？
    ├── Yes -> 是否需要 agents 之间通信？
    │         ├── Yes -> Claude Code Agent Teams，Claude Code 优先选择
    │         │         适合交叉验证、发现共享、实时反馈。
    │         └── No  -> Sub-agents 也可
    │                   适合只需要结果汇总的生成-验证或专家池。
    └── No  -> Sub-agent
              单 agent 不需要组 team。
```

**原则：** 先确认运行时。Claude Code 中优先考虑 Agent Teams，选择 subagent 前先确认“成员间通信真的没有价值吗？” OpenCode 中使用文件化 orchestration，不生成 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `## 团队通信协议`。

---

## Agent Team 架构类型

### 1. Pipeline

顺序工作流，前一个 agent 的输出是下一个 agent 的输入。

```text
[analysis] -> [design] -> [implementation] -> [verification]
```

**适用：** 每一步强依赖前一步产物。

**示例：** 小说创作：世界观 -> 角色 -> 情节 -> 写作 -> 编辑。

**注意：** 瓶颈会拖慢整条 pipeline。尽量让每步足够独立。

**团队适配：** 纯顺序任务的 team 收益有限；若 pipeline 内有并行段，team 模式有价值。

### 2. Fan-out/Fan-in

并行处理后整合。多个独立任务同时执行。

```text
          ┌-> [expert A] ┐
[router] -├-> [expert B] ┼-> [integrator]
          └-> [expert C] ┘
```

**适用：** 同一输入需要多角度、多领域分析。

**示例：** 综合研究：官方、媒体、社区、背景并行调查，再整合报告。

**注意：** 整合阶段质量决定最终质量。

**团队适配：** Agent Teams 最自然的模式。成员共享发现、互相质疑，一个成员的发现能实时影响其他成员的调查方向，质量通常明显优于孤立调查。

### 3. Expert Pool

根据输入类型选择合适专家。

```text
[router] -> { expert A | expert B | expert C }
```

**适用：** 不同输入需要不同处理。

**示例：** 代码审查中按需要调用安全、性能或架构专家。

**注意：** router 分类准确度是关键。

**团队适配：** subagent 通常更合适，因为只需要调用相关专家，不必常驻团队。

### 4. Producer-Reviewer

生成 agent 和审核 agent 成对工作。

```text
[producer] -> [reviewer] -> if issues -> [producer retry]
```

**适用：** 产物质量要求高，且有客观验证标准。

**示例：** Webtoon：artist 生成，reviewer 检查，不合格面板重新生成。

**注意：** 设置最大重试次数，通常 2 到 3 次，防止无限循环。

**团队适配：** Agent Teams 有价值，producer 与 reviewer 可通过 `SendMessage` 实时交换反馈。

### 5. Supervisor

中央 agent 根据状态管理工作，并动态分配给下级 agents。

```text
             ┌-> [worker A]
[supervisor] ├-> [worker B]
             └-> [worker C]
```

**适用：** 工作量可变，或运行时才决定分配。

**示例：** 大规模代码迁移：supervisor 分析文件列表并给 workers 分批。

**与 fan-out 的区别：** fan-out 预先固定分工；supervisor 根据进度动态调整。

**注意：** 委派粒度要足够大，避免 supervisor 成为瓶颈。

**团队适配：** Claude Code 的共享任务列表非常适合 supervisor 模式。用 `TaskCreate` 注册任务，成员自行认领。

### 6. Hierarchical Delegation

上级 agent 递归委派给下级，将复杂问题分层拆解。

```text
[lead] -> [frontend lead] -> [ui worker]
                            -> [logic worker]
       -> [backend lead]  -> [api worker]
```

**适用：** 问题天然可层级拆分。

**示例：** 全栈应用开发：总负责人 -> 前端负责人/后端负责人 -> 具体 UI、逻辑、API、DB。

**注意：** 超过 3 层会带来延迟和上下文损失，建议不超过 2 层。

**团队适配：** Agent Teams 不支持嵌套 team。可用第一层 team、第二层 subagents，或扁平化为单个 team。

## 复合模式

实战中经常混合多种模式。

| 复合模式 | 构成 | 示例 |
|----------|------|------|
| **Fan-out + Producer-Reviewer** | 并行生成后分别审核 | 多语言翻译：4 种语言并行翻译，再由 native reviewer 审核 |
| **Pipeline + Fan-out** | 顺序阶段中嵌入并行段 | 分析 -> 并行实现 -> 集成测试 |
| **Supervisor + Expert Pool** | supervisor 动态调用专家 | 客服处理：先分类，再调用合适专家 |

### 复合模式的执行模式

Claude Code 中默认优先用 Agent Teams，因为成员之间的活跃沟通是质量提升的关键。OpenCode 中用 orchestrator 组织 subagents 和文件交接。

| 场景 | 推荐模式 | 原因 |
|------|----------|------|
| 研究 + 分析 | Agent Teams / OpenCode file orchestration | 需要共享发现和处理冲突信息 |
| 设计 + 实现 + 验证 | Agent Teams / OpenCode file orchestration | 需要设计、实现、验证之间有反馈环 |
| Supervisor + Workers | Agent Teams / OpenCode task file | 需要动态分配和进度追踪 |
| 生成 + 验证 | Agent Teams 或 subagents | 有反馈价值时用 team；只需结果时用 subagent |

---

## Agent 类型选择

Claude Code 调用 agent 时通过 Agent 工具的 `subagent_type` 指定类型。team 成员也可使用自定义 agent 定义。OpenCode 用 `.opencode/agents/{name}.md` frontmatter 的 `mode` 区分 primary/subagent。

### 内置类型

| 类型 | 工具访问 | 适合用途 |
|------|----------|----------|
| `general-purpose` | 全部工具，含 WebSearch/WebFetch | Web 调研、通用任务、QA 执行 |
| `Explore` | 只读 | 代码库探索和分析 |
| `Plan` | 只读 | 架构设计和计划 |

### 自定义类型

在 `.claude/agents/{name}.md` 定义后，可用 `subagent_type: "{name}"` 调用。自定义 agent 可访问完整工具。

### 选择标准

| 场景 | 推荐 | 原因 |
|------|------|------|
| 角色复杂且会跨会话复用 | **自定义类型** | persona、原则和协议文件化 |
| 简单调查或收集 | **`general-purpose` + 详细 prompt** | 开销低 |
| 只读代码分析/审查 | **`Explore`** | 避免误改文件 |
| 只做设计/计划 | **`Plan`** | 聚焦分析，不修改代码 |
| 需要改文件的实现任务 | **自定义类型** | 完整工具访问 + 专业指令 |

**Claude Code 原则：** 所有 agents 都必须定义为 `.claude/agents/{name}.md` 文件。即使用内置类型，也创建 agent 文件来记录职责、原则和协议。

**OpenCode 原则：** 所有 agents 都定义为 `.opencode/agents/{name}.md`。frontmatter 包含 `description` 和 `mode`。除非用户明确要求，不设置模型/provider。用户可见描述可以中文，文件名和 name 使用 lowercase-hyphen ASCII。

**模型：** Claude Code agents 使用 `model: "opus"`，调用 Agent 工具时显式传入。

---

## Agent 定义结构

### Claude Code

```markdown
---
name: agent-name
description: "用 1 到 2 句话说明角色和触发关键词。"
---

# Agent Name — 角色摘要

你是[领域]中的[角色]专家。

## 核心职责
1. 职责 1
2. 职责 2

## 工作原则
- 原则 1
- 原则 2

## 输入/输出协议
- 输入: [从哪里接收什么]
- 输出: [写到哪里]
- 格式: [文件格式和结构]

## 团队通信协议
- 接收消息: [从谁接收什么]
- 发送消息: [发给谁]
- 任务请求: [可在共享任务列表中认领/请求哪些任务]

## 错误处理
- [失败时行为]
- [超时时行为]

## 协作
- 与其他 agents 的关系
```

### OpenCode

```markdown
---
description: "中文触发词优先。说明什么时候使用这个 agent。"
mode: subagent
permission:
  edit: ask
  bash: ask
---

# Agent Name — 中文角色摘要

你是[领域]中的[角色]专家。

## 核心职责
1. 职责 1
2. 职责 2

## 输入/输出协议
- 输入: `_workspace/...` 或用户请求
- 输出: `_workspace/{phase}_{agent}_{artifact}.md`

## 文件协作协议
- 先读取上游文件，再执行任务
- 完成后写入约定输出路径
- 返回摘要中列出输出路径、假设和风险

## 错误处理
- 失败时记录原因和可恢复建议
```

---

## Agent 拆分标准

| 标准 | 拆分 | 合并 |
|------|------|------|
| 专业性 | 领域明显不同 | 领域重叠 |
| 并行性 | 可独立执行 | 强顺序依赖 |
| 上下文 | 上下文负担大 | 轻量快速 |
| 可复用性 | 其他团队也会用 | 只属于当前团队 |

## Agent 复用设计

新建 agent 前先检查既有 agents。重复构建 harness 时，角色相近的 agents 容易用不同名称堆积。

| 场景 | 处理 |
|------|------|
| 既有 agent 完全覆盖新角色 | 不新建，复用既有 agent |
| 既有 agent 部分覆盖且可泛化 | 泛化并扩展既有 agent |
| 部分覆盖但刻意保持领域专属 | 新建，作为独立 agent |
| 角色范围完全不同 | 新建 |

**原则：** 一个 agent 越专注于一个角色，复用性越高，重复越少。若一个角色包含两类职责，先考虑拆分。

**泛化既有 agent 时：** 依赖它的 orchestrator 和 team 行为可能改变。扩展前确认依赖，扩展后用 dry run 检查既有行为是否仍成立。

---

## Skill 与 Agent 的区别

| 项目 | Skill | Agent |
|------|-------|-------|
| 定义 | 程序性知识 + 工具资源 | 专家 persona + 行为原则 |
| Claude Code 位置 | `.claude/skills/` | `.claude/agents/` |
| OpenCode 位置 | `.opencode/skills/` | `.opencode/agents/` |
| 触发 | 用户请求关键词匹配 | 由 orchestrator 或 Agent 工具显式调用 |
| 作用 | “怎么做” | “谁来做” |

skill 是 agent 执行任务时参考的程序性指南。agent 是使用 skill 的专家角色定义。

## Skill 与 Agent 的连接方式

| 方式 | 实现 | 适用 |
|------|------|------|
| **调用 Skill 工具** | 在 agent prompt 中说明调用 `/skill-name` | skill 是独立工作流，可被用户直接调用 |
| **内联到 prompt** | 将简短 skill 内容直接写入 agent 定义 | skill 小于 50 行且专属于该 agent |
| **读取 reference** | 用 `Read` 按需读取 skill 的 references/ | 内容较大且只在特定场景需要 |

推荐：可复用性高时用 Skill 工具；专属且很短时内联；大型内容放 references/ 按需读取。
