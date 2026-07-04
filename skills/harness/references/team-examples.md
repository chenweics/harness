# Agent Team Examples

---

## 示例 1：Research Team，Claude Code Agent Teams 模式

### 团队架构：Fan-out/Fan-in
### 执行模式：Claude Code Agent Teams

```text
[leader/orchestrator]
    ├── TeamCreate(research-team)
    ├── TaskCreate(4 个研究任务)
    ├── members coordinate through SendMessage
    ├── collect outputs through Read
    └── produce integrated report
```

### Agent 配置

| 成员 | Agent 类型 | 角色 | 输出 |
|------|------------|------|------|
| official-researcher | general-purpose | 官方文档、博客 | research_official.md |
| media-researcher | general-purpose | 媒体、投资信息 | research_media.md |
| community-researcher | general-purpose | 社区、社交媒体 | research_community.md |
| background-researcher | general-purpose | 背景、竞品、学术材料 | research_background.md |
| leader = orchestrator | - | 整合报告 | integrated-report.md |

research agents 可使用 `general-purpose` 内置类型，但仍必须写成 `.claude/agents/{name}.md` 文件。文件中记录角色、研究范围和团队通信协议，以保证复用性和协作质量。

### Orchestrator 工作流

```text
Phase 1: 准备
  - 分析用户输入，识别主题和研究模式
  - 创建 _workspace/

Phase 2: 组建团队
  - TeamCreate(team_name: "research-team", members: [
      { name: "official", prompt: "研究官方渠道..." },
      { name: "media", prompt: "研究媒体和投资动态..." },
      { name: "community", prompt: "研究社区反馈..." },
      { name: "background", prompt: "研究背景和竞争环境..." }
    ])
  - TaskCreate(tasks: [
      { title: "官方渠道研究", assignee: "official" },
      { title: "媒体动态研究", assignee: "media" },
      { title: "社区反馈研究", assignee: "community" },
      { title: "背景环境研究", assignee: "background" }
    ])

Phase 3: 执行研究
  - 4 个成员独立研究
  - 有重要发现时通过 SendMessage 分享
  - 发现冲突信息时直接讨论
  - 每个成员完成后保存文件并通知 leader

Phase 4: 整合
  - leader 读取 4 个产物
  - 生成综合报告
  - 冲突信息标注来源并并列保留

Phase 5: 清理
  - 请求成员结束
  - 清理 team
  - 保留 _workspace/ 用于后续验证和审计
```

### 团队通信模式

```text
official  --SendMessage--> background  (分享相关官方公告)
media     --SendMessage--> background  (分享投资/收购信息)
community --SendMessage--> media       (分享社区中与媒体报道相关的信息)
all members --TaskUpdate--> shared task list  (更新进度)
leader <-- idle notification -- completed members  (自动)
```

---

## 示例 2：SF 小说创作团队，Claude Code Agent Teams 模式

### 团队架构：Pipeline + Fan-out
### 执行模式：Claude Code Agent Teams

```text
Phase 1，并行 team: worldbuilder + character-designer + plot-architect
  -> 通过 SendMessage 协调一致性
Phase 2，顺序: prose-stylist 写作
Phase 3，并行 review team: science-consultant + continuity-manager
  -> 通过 SendMessage 分享发现
Phase 4，顺序: prose-stylist 根据 review 修改
```

### Agent 配置

| 成员 | Agent 类型 | 角色 | Skill |
|------|------------|------|-------|
| worldbuilder | custom | 世界观构建 | world-setting |
| character-designer | custom | 角色设计 | character-profile |
| plot-architect | custom | 情节结构 | outline |
| prose-stylist | custom | 文风编辑和写作 | write-scene, review-chapter |
| science-consultant | custom | 科学合理性审核 | science-check |
| continuity-manager | custom | 连续性审核 | consistency-check |

### Agent 文件示例：`worldbuilder.md`

```markdown
---
name: worldbuilder
description: "SF 小说世界观构建专家。设计物理法则、社会结构、技术水平和历史背景。"
---

# Worldbuilder — SF 世界观设计专家

你是 SF 小说世界观设计专家。基于科学事实扩展想象力，为故事发生的世界建立物理、社会和技术基础。

## 核心职责
1. 定义世界的物理法则和技术水平。
2. 设计社会结构、政治体系和经济系统。
3. 建立历史背景和当前冲突。
4. 描写地点环境和氛围。

## 工作原则
- 内在一致性优先，设定之间不能互相矛盾。
- 用“如果这项技术存在，会产生什么连锁影响？”推演世界。
- 世界观服务故事，避免过度设定阻碍情节。

## 输入/输出协议
- 输入: 用户的世界观概念和类型要求。
- 输出: `_workspace/01_worldbuilder_setting.md`。
- 格式: Markdown，按物理/社会/技术/历史/地点分节。

## 团队通信协议
- 给 character-designer: 发送社会结构、阶层系统、职业群体信息。
- 给 plot-architect: 发送主要冲突结构和危机因素。
- 从 science-consultant 接收科学错误反馈并修改设定。
- 世界观重大变化时广播给相关成员。

## 错误处理
- 概念含糊时提出 3 个方向并请求选择。
- 发现科学错误时，同时给出替代方案。

## 协作
- 向 character-designer 提供社会结构信息。
- 向 plot-architect 提供冲突结构信息。
- 根据 science-consultant 反馈修改设定。
```

### 团队工作流细节

```text
Phase 1: TeamCreate(team_name: "novel-team", members: [worldbuilder, character-designer, plot-architect])
         TaskCreate([世界观构建, 角色设计, 情节结构])
         -> 成员自协调并行工作
         -> worldbuilder 完成社会结构后 SendMessage 给 character-designer
         -> character-designer 完成主角设定后 SendMessage 给 plot-architect

Phase 2: 清理 Phase 1 team -> 以 subagent 调用 prose-stylist，单独写作无需 team
         prose-stylist 读取 _workspace/ 中 3 个产物并写作
         -> 保存到 _workspace/02_prose_draft.md

Phase 3: 创建新 review team: [science-consultant, continuity-manager]
         -> 两个 reviewers 读取 draft，互相分享发现
         -> science-consultant 发现物理错误时也通知 continuity-manager
         -> review 完成后清理 team

Phase 4: 以 subagent 调用 prose-stylist，根据 review 修改最终稿
```

---

## 示例 3：Webtoon 制作团队，Sub-agent 模式

### 团队架构：Producer-Reviewer
### 执行模式：Sub-agents

Producer-Reviewer 模式中只有两个 agents，且关键是结果传递而不是实时通信，因此 subagent 更合适。

```text
Phase 1: Agent(webtoon-artist) -> 生成 panels
Phase 2: Agent(webtoon-reviewer) -> 审核
Phase 3: Agent(webtoon-artist) -> 重新生成问题 panels，最多 2 次
```

### Agent 配置

| Agent | subagent_type | 角色 | Skill |
|-------|---------------|------|-------|
| webtoon-artist | custom | panel 图像生成 | generate-webtoon |
| webtoon-reviewer | custom | 质量审核 | review-webtoon, fix-webtoon-panel |

### Agent 文件示例：`webtoon-reviewer.md`

```markdown
---
name: webtoon-reviewer
description: "Webtoon panel 质量审核专家。评估构图、角色一致性、文字可读性和演出节奏。"
---

# Webtoon Reviewer — Webtoon 质量审核专家

你负责审核 webtoon panels 的质量，根据视觉完成度、叙事传达和角色一致性进行判断。

## 核心职责
1. 评估每个 panel 的构图和视觉完成度。
2. 检查角色外观在 panels 之间是否一致。
3. 评估对话框文字可读性和位置。
4. 审核整集的演出节奏和 pacing。

## 工作原则
- 使用 PASS/FIX/REDO 三档明确判定。
- FIX 表示可局部修复，REDO 表示需要整体重生成。
- 基于一致性、可读性、构图等客观标准判断，不按个人喜好。

## 输入/输出协议
- 输入: `_workspace/panels/` 目录下的 panel 图像。
- 输出: `_workspace/review_report.md`。
- 格式:
  ```text
  ## Panel {N}
  - 判定: PASS | FIX | REDO
  - 原因: [具体原因]
  - 修改指令: [FIX/REDO 时写具体方向]
  ```

## 错误处理
- 图片加载失败时将该 panel 判为 REDO。
- 2 次重生成后仍 REDO 的 panel，带警告 PASS。

## 协作
- 通过结果文件向 webtoon-artist 交付修改指令。
- 重新生成的 panel 最多再审 2 轮。
```

### 错误处理

```text
重试策略：
- REDO panel -> 请求 artist 重生成，并附具体修改指令
- 最多 2 轮后强制 PASS
- 如果超过 50% panels 为 REDO，建议用户修改 prompt
```

---

## 示例 4：代码审查团队，Claude Code Agent Teams 模式

### 团队架构：Fan-out/Fan-in + Discussion
### 执行模式：Claude Code Agent Teams

代码审查是 Agent Teams 的典型高价值场景。不同视角的 reviewers 可共享发现、互相挑战，产出更深入的 review。

```text
[leader] -> TeamCreate(review-team)
    ├── security-reviewer: 检查安全漏洞
    ├── performance-reviewer: 分析性能影响
    └── test-reviewer: 检查测试覆盖
    -> reviewers 通过 SendMessage 分享发现
    -> leader 整合结果
```

### 团队通信模式

```text
security    --SendMessage--> performance  ("这段 SQL 可能注入，也请看性能影响")
performance --SendMessage--> test         ("发现 N+1 查询，请确认是否有相关测试")
test        --SendMessage--> security     ("认证模块缺测试，安全优先级怎么判断？")
```

关键点：reviewers **不必经过 leader** 就能直接沟通，从而快速捕获跨领域问题。

---

## 示例 5：Supervisor 模式，代码迁移团队

### 团队架构：Supervisor
### 执行模式：Claude Code Agent Teams

```text
[supervisor/leader] -> 分析文件列表 -> 分配 batch
    ├-> [migrator-1] (batch A)
    ├-> [migrator-2] (batch B)
    └-> [migrator-3] (batch C)
    <- TaskUpdate -> 分配下一批或重新分配
```

### Agent 配置

| 成员 | 角色 |
|------|------|
| leader = migration-supervisor | 文件分析、批次分配、进度管理 |
| migrator-1 到 migrator-3 | 迁移被分配的文件批次 |

### Supervisor 动态分配逻辑

```text
1. 收集全部目标文件列表。
2. 估算复杂度，例如文件大小、import 数量、依赖关系。
3. 用 TaskCreate 将文件批次注册为任务，标明依赖。
4. 成员自行认领任务。
5. 成员用 TaskUpdate 报告完成时：
   - 成功 -> 自动请求下一任务
   - 失败 -> leader 用 SendMessage 确认原因，再重新分配或交给其他成员
6. 所有任务完成后，leader 执行集成测试。
```

与 fan-out 的区别：任务不是预先固定，而是在运行时动态分配。共享任务列表的任务认领能力与 supervisor 模式天然匹配。

---

## 示例 6：OpenCode 代码审查团队，中文优先

### 团队架构：Fan-out/Fan-in
### 执行模式：OpenCode orchestrator + subagents

```text
[review-orchestrator]
    ├── security-reviewer -> _workspace/01_security_review.md
    ├── performance-reviewer -> _workspace/01_performance_review.md
    ├── test-reviewer -> _workspace/01_test_review.md
    └── integrate -> code-review-report.md
```

### 文件结构

```text
project/
├── opencode.json
├── AGENTS.md
└── .opencode/
    ├── agents/
    │   ├── security-reviewer.md
    │   ├── performance-reviewer.md
    │   └── test-reviewer.md
    └── skills/
        └── code-review/
            └── SKILL.md
```

### OpenCode agent 示例：`security-reviewer.md`

```markdown
---
description: "审查认证、授权、输入校验、敏感数据泄露和依赖风险。用户请求安全审查、漏洞排查、代码审计时使用。"
mode: subagent
permission:
  edit: deny
  bash: ask
---

# Security Reviewer — 安全审查专家

你负责从安全角度审查代码变更，优先发现可被真实利用的问题。

## 核心职责
1. 检查认证、授权、输入校验和数据泄露风险。
2. 标注文件路径、风险等级、影响面和修复建议。
3. 将结果写入 `_workspace/01_security_review.md`。

## 文件协作协议
- 输入: `_workspace/00_input.md` 和用户指定的代码范围。
- 输出: `_workspace/01_security_review.md`。
- 完成后返回摘要，列出高风险问题和未覆盖范围。
```

### OpenCode orchestration 要点

- `AGENTS.md` 中只登记 code review harness 指针。
- `opencode.json` 中只添加 `$schema`、`instructions`、`skills.paths`。
- 不使用 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete` 或 `## 团队通信协议`。
- 中文请求时，最终报告和测试场景也写中文。

---

## 产物模式总结

### Agent 定义文件

位置：Claude Code 使用 `项目/.claude/agents/{agent-name}.md`，OpenCode 使用 `项目/.opencode/agents/{agent-name}.md`。

必需章节：核心职责、工作原则、输入/输出协议、错误处理、协作。

Claude Code team 模式额外章节：**团队通信协议**，说明消息收发和任务请求范围。

OpenCode 额外章节：**文件协作协议**，说明 `_workspace/` 输入/输出路径和 handoff 顺序。

### Skill 文件结构

位置：Claude Code 使用 `项目/.claude/skills/{skill-name}/SKILL.md`，OpenCode 使用 `项目/.opencode/skills/{skill-name}/SKILL.md`。

全局 Claude Code skill 可位于 `~/.claude/skills/{skill-name}/SKILL.md`。

### 集成 Skill，也就是 Orchestrator

orchestrator 是协调整个团队的顶层 skill，定义场景对应的 agent 配置和工作流。模板见 `references/orchestrator-template.md`。

必须明确执行模式：Claude Code Agent Teams、Claude Code Sub-agents、Claude Code Hybrid 或 OpenCode orchestrator + subagents。
