# QA Agent 设计指南

在构建类 harness 中加入 QA agent 时参考本指南。内容基于实际项目 SatangSlide 中发现的 bug 模式和根因分析，目标是让 QA 系统化捕获常被遗漏的集成缺陷。

---

## 目录

1. QA agent 容易漏掉的缺陷模式
2. Integration Coherence Verification
3. QA agent 设计原则
4. 验证检查清单模板
5. 按运行时的 QA agent 定义模板

---

## 1. QA Agent 容易漏掉的缺陷模式

### 1-1. Boundary Mismatch

最常见的缺陷：两个组件各自看起来都“正确”，但连接点上的契约不一致。

| 边界 | 不一致示例 | 为什么会漏掉 |
|------|------------|--------------|
| API 响应 -> 前端 hook | API 返回 `{ projects: [...] }`，hook 期待 `SlideProject[]` | 分别检查时都正常，没有交叉比较 |
| API 字段名 -> 类型定义 | API 返回 `thumbnailUrl`，类型定义为 `thumbnail_url` | TypeScript 泛型强转让编译器无法发现 |
| 文件路径 -> link href | 页面在 `/dashboard/create`，链接写成 `/create` | 没有交叉比较文件结构和 href |
| 状态转移图 -> 实际 status 更新 | 图中定义 `generating_template -> template_approved`，代码遗漏更新 | 只检查状态图存在，没有追踪所有更新代码 |
| API endpoint -> 前端 hook | API 存在但没有对应 hook，实际不会调用 | 没有做 API 列表和 hook 列表的 1:1 映射 |
| 即时响应 -> 异步结果 | API 立即返回 `{ status }`，前端访问 `data.failedIndices` | 没区分同步响应和后台最终结果 |

### 1-2. 为什么静态代码审查抓不到

- **TypeScript 泛型的限制：** `fetchJson<SlideProject[]>()` 在运行时返回 `{ projects: [...] }` 时也能通过编译。
- **`npm run build` 通过不等于功能正确：** 类型断言、`any`、泛型会让 build 成功但运行时失败。
- **存在检查与连接验证不同：** “API 是否存在”和“API 响应是否符合调用方期待”是两类检查。

---

## 2. Integration Coherence Verification

QA agent 必须包含以下交叉比较验证。

### 2-1. API 响应与前端 Hook 类型交叉验证

**方法：** 比较每个 API route 中 `NextResponse.json()` 的传入对象，以及对应 hook 中 `fetchJson<T>` 的类型参数。

```text
验证步骤：
1. 从 API route 的 NextResponse.json() 提取响应 shape
2. 在对应 hook 中读取 fetchJson<T> 的 T 类型
3. 比较 shape 与 T 是否一致
4. 检查 wrapping/unwrapping 是否匹配，例如 API 返回 { data: [...] } 时 hook 是否读取 .data
```

**特别注意：**

- 分页 API：`{ items: [], total, page }` vs 前端期待数组。
- snake_case DB 字段 -> camelCase API 响应 -> 前端类型定义之间的不一致。
- 即时响应 `202 Accepted` 与最终后台结果 shape 不同。

### 2-2. 文件路径与链接/路由路径映射

**方法：** 从 `src/app/` 下 page 文件提取 URL 路径，并与代码中所有 `href`、`router.push()`、`redirect()` 值对比。

```text
验证步骤：
1. 从 src/app/ 下的 page.tsx 文件路径提取 URL pattern
   - (group) 从 URL 中移除
   - [param] 表示动态 segment
2. 收集代码中的 href=、router.push(、redirect( 值
3. 确认每个链接指向真实存在的 page 路径
4. 注意 route group 内页面的 URL 前缀，例如 dashboard/ 下页面
```

### 2-3. 状态转移完整性追踪

**方法：** 搜索代码中的所有 `status:` 更新，并与状态转移图对比。

```text
验证步骤：
1. 从状态转移图 STATE_TRANSITIONS 提取允许的转移列表
2. 在所有 API route 中搜索 .update({ status: "..." }) 模式
3. 检查每个转移是否在图中定义
4. 找出图中定义但代码不会执行的 dead transition
5. 特别检查中间状态到最终状态的转移是否遗漏，例如 generating_template -> template_approved
```

### 2-4. API Endpoint 与前端 Hook 1:1 映射

**方法：** 列出所有 API routes 和前端 hooks，确认对应关系。

```text
验证步骤：
1. 从 src/app/api/ 下 route.ts 提取 HTTP method 和 endpoint 列表
2. 从 src/hooks/ 下 use*.ts 提取 fetch URL 列表
3. 标出没有被 hook 调用的 API endpoint
4. 判断未调用是否有意，例如管理 API，还是遗漏调用
```

---

## 3. QA Agent 设计原则

### 3-1. 按运行时选择可执行的 QA agent

如果 Claude Code QA agent 使用 `Explore` 类型，只能读取。有效 QA 通常需要：

- 用 Grep 搜索模式，例如所有 `NextResponse.json()`。
- 运行脚本做自动对比，例如 API shape vs hook 类型。
- 必要时提出或执行修复。

**Claude Code 推荐：** 使用 `general-purpose` 类型，并在 agent 定义中写明“验证 -> 报告 -> 请求修复”的协议。

**OpenCode 推荐：** 创建 `.opencode/agents/{name}.md`，frontmatter 写 `mode: subagent`，通过 `_workspace/` 读取上游实现摘要并输出 QA 报告。OpenCode QA agent 不写 `## 团队通信协议`，也不把 `TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate` 或 `TeamDelete` 当作可用工具。

### 3-2. 检查清单优先做交叉比较，而不是存在检查

| 弱检查 | 强检查 |
|--------|--------|
| API endpoint 是否存在？ | API endpoint 响应 shape 是否与对应 hook 类型一致？ |
| 状态转移图是否定义？ | 所有 status 更新代码是否符合状态转移图？ |
| page 文件是否存在？ | 所有链接是否指向真实存在的页面？ |
| 是否开启 TypeScript strict mode？ | 是否存在通过泛型强转绕过的类型安全问题？ |

### 3-3. 同时读取两边

要发现边界 bug，不能只读一边。必须：

- 同时读取 API route 和对应 hook。
- 同时读取状态转移图和实际更新代码。
- 同时读取文件结构和链接路径。

把这个原则明确写入 QA agent 定义。

### 3-4. QA 在每个模块完成后立即执行

如果 orchestrator 只在“全部完成后”安排 QA，会导致：

- bug 累积，修复成本变高。
- 早期边界不一致传播到后续模块。

**推荐模式：** 每个后端 API 完成后，立即执行该 API 与对应 hook 的交叉验证，即 incremental QA。

---

## 4. 验证检查清单模板

适合写入 QA agent 定义的 Web 应用集成一致性检查清单。

```markdown
### 集成一致性验证（Web App）

#### API 与前端连接
- [ ] 所有 API route 的响应 shape 与对应 hook 泛型类型一致
- [ ] wrapped response，例如 { items: [...] }，在 hook 中正确 unwrap
- [ ] snake_case 与 camelCase 转换一致
- [ ] 前端区分即时响应 202 与最终后台结果 shape
- [ ] 所有 API endpoints 都有对应前端 hook，且实际被调用

#### 路由一致性
- [ ] 代码中所有 href/router.push 值匹配真实 page 文件路径
- [ ] route group ((group)) 从 URL 中移除的规则已纳入验证
- [ ] 动态 segment ([id]) 使用正确参数填充

#### 状态机一致性
- [ ] 已定义的所有状态转移都在代码中可执行，没有 dead transition
- [ ] 代码中的所有 status 更新都在转移图中定义，没有非法转移
- [ ] 中间状态到最终状态的转移没有遗漏
- [ ] 前端状态分支中的状态值实际可达

#### 数据流一致性
- [ ] DB schema 字段名与 API 响应字段名映射一致
- [ ] 前端类型定义与 API 响应字段名一致
- [ ] null/undefined 的处理在两端一致
```

---

## 5. 按运行时的 QA Agent 定义模板

构建类 harness 的 QA agent 应包含这些核心部分。先判断目标运行时，再选择对应模板。

### 5-1. Claude Code QA agent 模板

```markdown
---
name: qa-inspector
description: "QA 验证专家。检查规范符合度、集成一致性和设计质量。"
---

# QA Inspector

## 核心职责
验证实现相对规范的质量，并重点检查**模块间集成一致性**。

## 验证优先级

1. **集成一致性**，最高优先级。边界不一致是运行时错误的常见根因。
2. **功能规范符合度**，包括 API、状态机、数据模型。
3. **设计质量**，包括颜色、排版、响应式。
4. **代码质量**，包括未使用代码、命名规则。

## 验证方法：同时读取两边

边界验证必须同时打开两边代码比较。

| 验证对象 | 左侧，生产者 | 右侧，消费者 |
|----------|--------------|--------------|
| API response shape | route.ts 的 NextResponse.json() | hooks/ 中的 fetchJson<T> |
| 路由 | src/app/ page 文件路径 | href、router.push 值 |
| 状态转移 | STATE_TRANSITIONS map | .update({ status }) 代码 |
| DB -> API -> UI | 表字段名 | API 响应字段 -> 类型定义 |

## 团队通信协议

- 发现问题后立即向相关 agent 发出具体修复请求，包含文件、行号和修改方法。
- 边界问题同时通知两侧负责 agent。
- 向 leader 返回验证报告，区分通过、失败和未验证项目。
```

### 5-2. OpenCode QA agent 模板

```markdown
---
description: "QA 验证专家。检查规范符合度、集成一致性和设计质量。"
mode: subagent
permission:
  edit: ask
  bash: ask
---

# QA Inspector

## 核心职责
验证实现相对规范的质量，并重点检查**模块间集成一致性**。

## 验证优先级

1. **集成一致性**，最高优先级。边界不一致是运行时错误的常见根因。
2. **功能规范符合度**，包括 API、状态机、数据模型。
3. **设计质量**，包括颜色、排版、响应式。
4. **代码质量**，包括未使用代码、命名规则。

## 验证方法：同时读取两边

边界验证必须同时打开两边代码比较。

| 验证对象 | 左侧，生产者 | 右侧，消费者 |
|----------|--------------|--------------|
| API response shape | route.ts 的 NextResponse.json() | hooks/ 中的 fetchJson<T> |
| 路由 | src/app/ page 文件路径 | href、router.push 值 |
| 状态转移 | STATE_TRANSITIONS map | .update({ status }) 代码 |
| DB -> API -> UI | 表字段名 | API 响应字段 -> 类型定义 |

## 文件协作协议

- 输入来自 orchestrator 指定的 `_workspace/` 任务文件、实现摘要和目标代码范围。
- 每次增量 QA 写入 `_workspace/qa/{module-name}.md` 或 orchestrator 指定的报告路径。
- 报告必须区分通过、失败和未验证项目，并为每个失败项标明文件、行号、边界两侧和建议修复方向。
- 不直接假设其他 agent 的实时消息通道；需要返工时，由 orchestrator 读取 QA 报告后分配修复任务。
```

---

## 实际案例：SatangSlide 中发现的 Bug

本指南的内容来自以下实际缺陷。

| Bug | 边界 | 根因 |
|-----|------|------|
| `projects?.filter is not a function` | API -> hook | API 返回 `{projects:[]}`，hook 期待数组 |
| dashboard 全部链接 404 | 文件路径 -> href | 缺少 `/dashboard/` 前缀 |
| 主题图片不显示 | API -> component | `thumbnailUrl` vs `thumbnail_url` |
| 主题选择无法保存 | API -> hook | select-theme API 存在，但没有 hook |
| 生成页永久等待 | 状态转移 -> 代码 | `template_approved` 转移代码遗漏 |
| `data.failedIndices` crash | 即时响应 -> 前端 | 前端从即时响应访问后台结果字段 |
| 完成后查看 slides 404 | 文件路径 -> href | `/projects/` 应为 `/dashboard/projects/` |
