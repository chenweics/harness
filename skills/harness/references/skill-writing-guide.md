# Skill 写作指南

这份参考文档用于提升 harness 生成 skills 的质量，是 `SKILL.md` Phase 4 的补充材料。

---

## 目录

1. [Description 写作模式](#1-description-写作模式)
2. [正文写作风格](#2-正文写作风格)
3. [输出格式定义模式](#3-输出格式定义模式)
4. [示例写作模式](#4-示例写作模式)
5. [Progressive Disclosure 模式](#5-progressive-disclosure-模式)
6. [脚本打包判断标准](#6-脚本打包判断标准)
7. [数据 schema 标准](#7-数据-schema-标准)
8. [不要放进 skill 的内容](#8-不要放进-skill-的内容)
9. [Skill 复用设计](#9-skill-复用设计)

---

## 1. Description 写作模式

Description 是 skill 的核心触发机制。Claude Code 和 OpenCode 都会从 `available_skills` 中的 name + description 判断是否使用 skill。

### 理解触发机制

Claude/OpenCode 对可以用基础工具直接处理的简单请求，可能不会调用 skill。例如“读一下这个 PDF”这种请求，即使 description 很完整，也未必触发。越复杂、越多步骤、越专业的任务，skill 触发概率越高。

### 写作原则

1. 同时写清 **skill 做什么** 和 **具体触发场景**。
2. 写明边界条件，区分相似但不该触发的场景。
3. 写得略主动一些，补偿模型保守判断触发的倾向。
4. OpenCode 中文路径中，把用户会实际输入的中文表达放在前面。

### 好例子

```yaml
description: "读取 PDF 文件，提取文本/表格，合并、拆分、旋转、水印、加密/解密、OCR。用户提到 .pdf、PDF 报告，或需要从 PDF 中提取结构化数据时必须使用此技能。"
```

```yaml
description: "处理 Excel/CSV/TSV 电子表格：新增列、计算公式、格式化、生成图表、数据清洗、排序和列类型转换。用户提到 xlsx、csv、表格、数据清洗或生成报表时必须使用此技能。"
```

```yaml
description: "处理电子表格、Excel、CSV、TSV 数据清洗、公式计算、图表、排序和列转换。用户提到 xlsx、csv、表格、数据清洗、生成报表时必须使用此技能。"
compatibility: opencode
```

### 差例子

- `"处理数据的 skill"`：太模糊，不知道文件类型和任务范围。
- `"PDF 相关任务"`：没有列出动作，也没有写触发场景。

---

## 2. 正文写作风格

### Why-First 原则

LLM 理解原因后，在边界情况中更容易做出正确判断。单纯强制规则不如给出上下文。

**差例：**

```markdown
ALWAYS use pdfplumber for table extraction. NEVER use PyPDF2 for tables.
```

**好例：**

```markdown
提取表格时使用 pdfplumber。PyPDF2 更适合文本提取，无法稳定保留表格行列结构。pdfplumber 能识别单元格边界并返回结构化数据。
```

### 泛化原则

从反馈或测试中发现问题后，不要只为某个例子打补丁，而要提炼为原则。

**过拟合修复：**

```markdown
如果有“Q4 收入”列，就把该列转换为数字。
```

**泛化修复：**

```markdown
如果列名包含“收入”、“金额”、“数量”等暗示数值的关键词，将该列转换为数字类型。转换失败时保留原始值。
```

### 命令式语气

skill 是给 agent 的指令书。使用“执行、检查、输出、不要”等明确指令，而不是软性的说明口吻。

### 节省上下文

上下文窗口是公共资源。每句话都要回答三个问题：

- “模型是否已经知道？”如果是，删除。
- “没有这句话会不会出错？”如果会，保留。
- “一个具体示例是否比长解释更有效？”如果是，用示例替代。

---

## 3. 输出格式定义模式

适用于输出格式重要的 skill。

```markdown
## 报告结构
严格按以下模板输出：

# [标题]
## 摘要
## 核心发现
## 建议
```

格式定义要简洁。加入一个实际示例通常比抽象解释更有效。

---

## 4. 示例写作模式

示例通常比长解释更有效。

```markdown
## Commit Message 格式

**示例 1:**
输入: 新增基于 JWT token 的用户认证
输出: feat(auth): implement JWT authentication

**示例 2:**
输入: 修复登录页密码显示按钮无效的问题
输出: fix(login): repair password visibility toggle
```

---

## 5. Progressive Disclosure 模式

### 模式 1：按领域拆分

```text
bigquery-skill/
├── SKILL.md (概览 + 领域选择指南)
└── references/
    ├── finance.md (收入、账单指标)
    ├── sales.md (商机、pipeline)
    └── product.md (API 使用量、功能)
```

用户询问收入时，只加载 `finance.md`。

### 模式 2：条件式细节

```markdown
# DOCX 处理

## 创建文档
使用 docx-js 创建新文档。见 [DOCX-JS.md](references/docx-js.md)。

## 编辑文档
简单编辑直接修改 XML。
**需要跟踪修订时**: 读取 [REDLINING.md](references/redlining.md)。
```

### 模式 3：大型 reference 文件结构

300 行以上的 reference 文件顶部必须包含目录。

```markdown
# API Reference

## 目录
1. [认证](#认证)
2. [端点列表](#端点列表)
3. [错误码](#错误码)
4. [限流](#限流)

---

## 认证
...
```

---

## 6. 脚本打包判断标准

观察测试运行中的 agent transcript。出现下列表现时，把逻辑打包到 skill 资源中。

| 信号 | 处理 |
|------|------|
| 3 次测试中 3 次都生成同一个 helper 脚本 | 放入 `scripts/` |
| 每次都执行同样的 pip install/npm install | 在 skill 中明确依赖安装步骤 |
| 重复相同多步骤方法 | 写入 skill 正文作为标准流程 |
| 遇到相似错误后总用同一 workaround | 在 skill 中写入已知问题和解决法 |

打包后的脚本必须实际运行测试。

---

## 7. 数据 Schema 标准

为保持 skills 之间的数据交换一致，使用标准 schema。也可用于 harness 生成 skills 的测试和评估。

### eval_metadata.json

每个测试用例的元数据：

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "用户任务 prompt",
  "assertions": [
    "产物包含 X",
    "以 Y 格式生成了文件"
  ]
}
```

### grading.json

assertion 评分结果：

```json
{
  "expectations": [
    {
      "text": "产物包含 '北京'",
      "passed": true,
      "evidence": "第 3 步中确认提取了 '北京地区数据'"
    }
  ],
  "summary": {
    "passed": 2,
    "failed": 1,
    "total": 3,
    "pass_rate": 0.67
  }
}
```

**字段名要求：** 必须使用 `text`、`passed`、`evidence`，不要改成 `name`、`met`、`details` 等变体。

### timing.json

运行时间和 token 统计：

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

在 subagent 完成通知中立刻保存 `total_tokens` 和 `duration_ms`。这类数据通常只在通知时可见，之后无法恢复。

---

## 8. 不要放进 Skill 的内容

- README.md、CHANGELOG.md、INSTALLATION_GUIDE.md 等面向用户的附加文档。
- skill 生成过程中的元信息，如测试结果和迭代历史。
- 用户说明书。skill 是给 AI agent 的指令书。
- 模型已经知道的一般知识。

### OpenCode 路径注意事项

- OpenCode project skill 位置是 `.opencode/skills/{skill-name}/SKILL.md`。
- `name` 和文件夹名使用 lowercase-hyphen ASCII。
- 中文正文和 description 可以使用，但 JSON key 和文件名保持 ASCII。
- 不要在 OpenCode skill 正文中写入 Claude Code 专属工具名或章节：`TeamCreate`、`SendMessage`、`TaskCreate`、`TaskUpdate`、`TeamDelete`、`## 团队通信协议`。

---

## 9. Skill 复用设计

新建 skill 前，先检查与既有 skills 是否重复。反复构建 harness 时，相同功能容易以不同名称堆积。

| 场景 | 处理 |
|------|------|
| 既有 skill 完全覆盖新功能 | 不新建，把既有 skill 连接到 agent |
| 既有 skill 部分覆盖且可泛化 | 泛化并扩展既有 skill |
| 部分覆盖但刻意保持领域专属 | 新建，保持独立 skill |
| 功能范围完全不同 | 新建 |

**原则：** 一个 skill 越专注于一个职责，复用性越高，重复越少。若一个 skill 承担两类职责，先考虑拆分。

### 泛化到什么程度

泛化没有上限，因此必须停在**预期职责范围**内。保留有意的领域特化，只移除偶然依赖。

示例：“fintech 风险评估 PDF” skill：

| 步骤 | 结果 |
|------|------|
| 移除 fintech 依赖 | “评估结果 PDF”。如果职责是评估报告，到这里停止 |
| 移除评估依赖 | “PDF 格式化”。如果已有该 skill，不要新建，复用即可 |

如果预期职责就是“fintech 风险评估”，不要泛化成通用 PDF 工具，保留为独立 skill。

扩展既有 skill 会影响依赖它的 agents。扩展前确认依赖关系，扩展后把新的使用范围写入 description。
