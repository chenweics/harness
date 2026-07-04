# Orchestrator Skill 模板

orchestrator 是协调整个团队的顶层 skill 或 primary agent。先判断目标运行时，再选择模板。本文件按执行模式提供 4 类模板：

- **模板 D：OpenCode 模式**，目标运行时是 OpenCode 时优先使用，基于 `.opencode/agents`、`.opencode/skills` 和 `_workspace/` 文件交接。
- **模板 A：Claude Code Agent Teams 模式**，目标运行时是 Claude Code 且 2 个以上 agents 需要协作时优先考虑。
- **模板 B：Claude Code Sub-agent 模式**，目标运行时是 Claude Code 且不需要团队通信时使用。
- **模板 C：Hybrid 模式**，目标运行时是 Claude Code 且不同 Phase 需要不同执行模式时使用。

---

## 模板 A：Claude Code Agent Teams 模式

当目标运行时是 Claude Code 且 2 个以上 agents 需要协作时，这是 Claude Code 的优先模式。用 `TeamCreate` 创建 team，并通过共享任务列表和 `SendMessage` 协调。OpenCode 不使用本模板，改用模板 D。

```markdown
---
name: {domain}-orchestrator
description: "协调 {domain} agent team 的 orchestrator。{初始触发关键词}。后续任务：修改 {domain} 结果、局部重跑、更新、补充、重新执行、基于之前结果改进时也必须使用此 skill。"
---

# {Domain} Orchestrator

协调 {domain} 的 agent team，生成 {最终产物}。

## 执行模式：Claude Code Agent Teams

## Agent 配置

| 成员 | Agent 类型 | 角色 | Skill | 输出 |
|------|------------|------|-------|------|
| {teammate-1} | {custom 或 built-in} | {角色} | {skill} | {output-file} |
| {teammate-2} | {custom 或 built-in} | {角色} | {skill} | {output-file} |
| ... | | | | |

## 工作流

### Phase 0: 上下文检查，支持后续任务

检查既有产物是否存在，并决定执行模式。

1. 检查 `_workspace/` 是否存在。
2. 决定执行模式：
   - **`_workspace/` 不存在** -> 初次执行，进入 Phase 1。
   - **`_workspace/` 存在 + 用户要求局部修改** -> 局部重跑。只重新调用相关 agent，只覆盖被修改的产物。
   - **`_workspace/` 存在 + 用户提供新输入** -> 新执行。先把旧 `_workspace/` 移到 `_workspace_{YYYYMMDD_HHMMSS}/`，再进入 Phase 1。
3. 局部重跑时，把旧产物路径写入 agent prompt，让 agent 读取旧结果并应用反馈。

### Phase 1: 准备
1. 分析用户输入，识别 {需要识别的内容}。
2. 在工作目录中创建 `_workspace/`。
   - **初次执行**: 创建新的 `_workspace/`。
   - **新执行**: 归档旧 `_workspace/` 后重新创建。
3. 将输入数据保存到 `_workspace/00_input/`。

### Phase 2: 组建团队
1. 创建 team：
   ```text
   TeamCreate(
     team_name: "{domain}-team",
     members: [
       { name: "{teammate-1}", agent_type: "{type}", model: "opus", prompt: "{角色说明和任务指令}" },
       { name: "{teammate-2}", agent_type: "{type}", model: "opus", prompt: "{角色说明和任务指令}" }
     ]
   )
   ```
2. 注册任务：
   ```text
   TaskCreate(tasks: [
     { title: "{任务1}", description: "{详情}", assignee: "{teammate-1}" },
     { title: "{任务2}", description: "{详情}", assignee: "{teammate-2}" },
     { title: "{任务3}", description: "{详情}", depends_on: ["{任务1}"] }
   ])
   ```

每个成员 5 到 6 个任务较合适。有依赖的任务用 `depends_on` 明确标注。

### Phase 3: {主要任务，例如调研/生成/分析}
**执行方式：** 成员自协调。

成员从共享任务列表中认领任务并独立执行。leader 监控进度，必要时介入。

**成员通信规则：**
- {teammate-1} 用 SendMessage 把 {信息} 发给 {teammate-2}。
- {teammate-2} 完成任务后保存结果文件并通知 leader。
- 成员需要其他成员结果时，用 SendMessage 请求。

**产物保存：**

| 成员 | 输出路径 |
|------|----------|
| {teammate-1} | `_workspace/{phase}_{teammate-1}_{artifact}.md` |
| {teammate-2} | `_workspace/{phase}_{teammate-2}_{artifact}.md` |

**leader 监控：**
- 成员空闲时接收自动通知。
- 某个成员卡住时，用 SendMessage 指示或重新分配任务。
- 用 TaskGet 查看整体进度。

### Phase 4: {后续任务，例如验证/整合}
1. 等待所有成员完成任务，用 TaskGet 检查状态。
2. 用 Read 收集每个成员的产物。
3. 执行 {整合/验证逻辑}。
4. 生成最终产物：`{output-path}/{filename}`。

### Phase 5: 清理
1. 用 SendMessage 请求成员结束。
2. 用 TeamDelete 清理 team。
3. 保留 `_workspace/`，中间产物用于后续验证和审计。
4. 向用户报告结果摘要。

如果不同 Phase 需要不同专家组合，先 TeamDelete 当前 team，再 TeamCreate 下一 Phase 的 team。旧 team 产物保存在 `_workspace/`，新 team 可读取。

## 数据流

```text
[leader] -> TeamCreate -> [teammate-1] <-SendMessage-> [teammate-2]
                         |                              |
                         v                              v
                  artifact-1.md                  artifact-2.md
                         |                              |
                         +------------ Read ------------+
                                      v
                              [leader integrate]
                                      v
                                final output
```

## 错误处理

| 场景 | 策略 |
|------|------|
| 1 个成员失败或停止 | leader 检测后用 SendMessage 确认状态，再重启或替换成员 |
| 过半成员失败 | 告知用户并确认是否继续 |
| 超时 | 使用已收集的部分结果，结束未完成成员 |
| 成员间数据冲突 | 标注来源并并列保留，不静默删除 |
| 任务状态延迟 | leader 用 TaskGet 检查，再手动 TaskUpdate |

## 测试场景

### 正常流程
1. 用户提供 {输入}。
2. Phase 1 得到 {分析结果}。
3. Phase 2 创建 team，包含 {N} 个成员和 {M} 个任务。
4. Phase 3 成员自协调并执行任务。
5. Phase 4 整合产物并生成最终结果。
6. Phase 5 清理 team。
7. 预期结果：生成 `{output-path}/{filename}`。

### 错误流程
1. Phase 3 中 {teammate-2} 因错误停止。
2. leader 收到空闲/失败通知。
3. leader 用 SendMessage 确认状态并尝试重启。
4. 重启失败时，将 {teammate-2} 的任务重新分配给 {teammate-1}。
5. 使用剩余结果继续 Phase 4。
6. 最终报告中说明“{teammate-2} 负责区域部分缺失”。
```

---

## 模板 B：Sub-agent 模式

适用于不需要团队通信的场景。orchestrator 直接调用 `Agent` 工具，并通过返回值收集结果。

```markdown
---
name: {domain}-orchestrator
description: "协调 {domain} agents 的 orchestrator。{初始触发关键词}。包含后续任务关键词。"
---

## 执行模式：Sub-agents

## Agent 配置

| Agent | subagent_type | 角色 | Skill | 输出 |
|-------|---------------|------|-------|------|
| {agent-1} | {built-in 或 custom} | {角色} | {skill} | {output-file} |
| {agent-2} | ... | ... | ... | ... |

## 工作流
### Phase 0: 上下文检查
与模板 A 相同，按 `_workspace/` 是否存在分支。

### Phase 1: 准备
1. 分析输入。
2. 创建 `_workspace/`；新执行时先归档旧 `_workspace/`。

### Phase 2: 并行执行
在单条消息中并行调用 N 个 Agent 工具。

| Agent | 输入 | 输出 | model | run_in_background |
|-------|------|------|-------|-------------------|
| {agent-1} | {source} | `_workspace/{phase}_{agent}_{artifact}.md` | opus | true |
| {agent-2} | {source} | `_workspace/{phase}_{agent}_{artifact}.md` | opus | true |

### Phase 3: 整合
1. 收集每个 agent 的返回值。
2. 文件产物用 Read 读取。
3. 执行整合逻辑并生成最终产物。

### Phase 4: 清理
1. 保留 `_workspace/`。
2. 报告结果摘要。

## 错误处理
- 1 个 agent 失败：重试 1 次；再次失败时标明缺口并继续。
- 过半失败：告知用户并确认是否继续。
- 超时：使用当前已收集的部分结果。
```

---

## 模板 C：Claude Code Hybrid 模式

目标运行时是 Claude Code 且不同 Phase 使用不同执行模式时使用本模板。每个 Phase 顶部必须标明 `**执行模式:** {team | subagent}`。OpenCode 不使用本模板，改用模板 D。

```markdown
---
name: {domain}-orchestrator
description: "{domain} orchestrator，hybrid 模式。{关键词}。包含后续任务关键词。"
---

## 执行模式：Claude Code Hybrid

| Phase | 模式 | 原因 |
|-------|------|------|
| Phase 2，并行收集 | Sub-agents | 独立资料收集，不需要团队通信 |
| Phase 3，共识整合 | Claude Code Agent Teams | 需要讨论冲突数据并达成共识 |
| Phase 4，独立验证 | Sub-agent | 单个 QA agent 客观验证 |

## 工作流
### Phase 2: 并行资料收集
**执行模式:** Sub-agents

在单条消息中用 Agent 工具并行调用 N 个 agents，设置 `run_in_background: true`。每个结果保存到 `_workspace/02_{agent}_raw.md`。

### Phase 3: 基于共识整合
**执行模式:** Claude Code Agent Teams

1. 用 `TeamCreate` 创建整合 team，例如 editor + fact-checker + synthesizer。
2. 用 `TaskCreate` 分配任务，所有成员读取 Phase 2 的 `_workspace/02_*` 文件。
3. 成员用 `SendMessage` 讨论冲突数据，通过文件产物形成共识。
4. 生成 `_workspace/03_integrated.md`。
5. 用 `TeamDelete` 清理 team。

### Phase 4: 独立验证
**执行模式:** Sub-agent

单个 QA subagent 读取 `_workspace/03_integrated.md`，生成验证报告。
```

**Hybrid 转换规则：**

- team -> subagent：必须先 `TeamDelete`，再调用 Agent 工具。
- subagent -> team：把 subagent 文件产物路径交给 team 成员读取。
- team -> team：先清理旧 team，再 `TeamCreate` 新 team。每个会话只能有一个活跃 team。

---

## 模板 D：OpenCode 模式

OpenCode 不提供 Claude Code Agent Teams primitives。orchestrator 调用 subagents，并用 `_workspace/` 文件连接产物。中文用户场景中，agent/skill 正文和测试场景使用中文。

```markdown
---
description: "{domain} OpenCode harness orchestrator。构建/更新/检查 {domain} 智能体团队、OpenCode agents/skills、AGENTS.md 指针时使用。"
mode: primary
---

# {Domain} OpenCode Orchestrator

协调 `.opencode/agents/` 中的 specialist subagents 和 `.opencode/skills/` 中的 skills，完成 {domain} 任务。

## 执行模式：OpenCode orchestrator + subagents

OpenCode 不使用 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `## 团队通信协议`。所有协作状态写入 `_workspace/` 文件。每个 subagent 读取指定输入文件，并写入指定输出文件。

## Agent 配置

| Agent | mode | 角色 | Skill | 输出 |
|-------|------|------|-------|------|
| {agent-1} | subagent | {角色} | {skill} | `_workspace/01_{agent-1}.md` |
| {agent-2} | subagent | {角色} | {skill} | `_workspace/01_{agent-2}.md` |

## 工作流
### Phase 0: 上下文检查
1. 检查 `_workspace/` 是否存在。
2. 在局部重跑、新执行、初次执行之间分支。
3. 如果已有产物，把相关文件路径写入 subagent prompt。

### Phase 1: 准备
1. 分析用户请求。
2. 将输入摘要保存到 `_workspace/00_input.md`。
3. 将任务列表和负责 agent 写入 `_workspace/tasks.md`。

### Phase 2: 执行 subagents
对每个 subagent 明确：
- 要读取的输入文件。
- 要写入的输出文件。
- 要使用的 skill。
- 失败时记录的 fallback 格式。

### Phase 3: 整合
1. 检查所有输出文件是否存在。
2. 缺失文件重试 1 次。
3. 只读取成功输出并整合，缺失区域在最终结果中说明。

### Phase 4: 验证
1. 验证边界和数据流。
2. 中文请求的最终用户可见结果也用中文。
3. 确认 OpenCode 产物中没有 Claude-only primitives。

## 数据流
```text
用户请求
  -> _workspace/00_input.md
  -> subagents read input + write artifacts
  -> orchestrator reads artifacts
  -> final output
```

## 测试场景
### 正常流程
1. 用户输入：“为这个项目配置一个代码审查团队”。
2. 生成 `.opencode/agents/` 和 `.opencode/skills/`。
3. 更新 `AGENTS.md` 指针。
4. 输出最终说明，并提醒重启 OpenCode。

### 错误流程
1. 某个 subagent 未生成输出文件。
2. orchestrator 重试一次。
3. 仍失败则整合其他结果，并在最终报告中说明缺口。
```

---

## 写作原则

1. **先标明执行模式。** orchestrator 顶部必须写明 Agent Teams、Sub-agents、Hybrid 或 OpenCode。Hybrid 必须有 Phase 模式表。
2. **team 模式具体写出 `TeamCreate`、`SendMessage`、`TaskCreate` 用法。** 包括 team 配置、任务注册和通信规则。
3. **subagent 模式完整写出 Agent 参数。** 包括 name、subagent_type、prompt、run_in_background、model。
4. **文件路径必须明确。** 以 `_workspace/` 为基准，不写含糊相对路径。
5. **明确 Phase 间依赖。** 写清哪个 Phase 依赖哪个 Phase 的结果。Hybrid 特别强调模式切换点。
6. **错误处理要现实。** 不假设所有事情都会成功。
7. **测试场景必需。** 至少 1 个正常流程和 1 个错误流程。
8. **OpenCode 产物禁止 Claude-only primitives。** `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 和 `## 团队通信协议` 只用于 Claude Code 模板。

## Description 中的后续任务关键词

orchestrator description 不能只覆盖初次执行。必须加入以下后续表达：

- 重新执行、再次运行、更新、修改、补充。
- “只重做 {domain} 的 {部分}”。
- “基于之前结果”、“改进结果”。
- 领域内日常请求，例如 launch strategy harness 应包含“发布”、“推广”、“trending”等。

没有后续关键词时，harness 在第一次运行后会变成难以触发的死代码。

## 实际 Orchestrator 参考

Fan-out/Fan-in 模式的基本结构：

准备 -> Phase 0 上下文检查 -> TeamCreate + TaskCreate -> N 个成员并行执行 -> Read + 整合 -> 清理。

参考 `references/team-examples.md` 中的 research team 示例。
