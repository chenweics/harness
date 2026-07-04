# Skill 测试与迭代改进指南

这份指南说明如何验证 harness 生成的 skill 质量，并通过迭代改进让 skill 更稳定。它是 `SKILL.md` Phase 6 的补充参考。

---

## 目录

1. [测试框架概览](#1-测试框架概览)
2. [测试 Prompt 写法](#2-测试-prompt-写法)
3. [执行测试：With-skill vs Baseline](#3-执行测试with-skill-vs-baseline)
4. [定量评估：Assertion 评分](#4-定量评估assertion-评分)
5. [使用专业评估 Agents](#5-使用专业评估-agents)
6. [迭代改进循环](#6-迭代改进循环)
7. [Description 触发验证](#7-description-触发验证)
8. [Workspace 结构](#8-workspace-结构)

---

## 1. 测试框架概览

skill 质量验证由**定性评估**和**定量评估**组成。

| 评估类型 | 方法 | 适合的 skill |
|----------|------|--------------|
| **定性** | 用户直接审阅产物 | 文风、设计、创作类主观质量 |
| **定量** | assertion 自动评分 | 文件生成、数据提取、代码生成等可客观验证任务 |

核心循环：**编写 -> 执行测试 -> 评估 -> 改进 -> 重新测试**。

---

## 2. 测试 Prompt 写法

### 原则

测试 prompt 必须像真实用户会输入的具体自然语言。过度抽象或人为构造的 prompt 测试价值低。

### 差例

```text
"处理 PDF"
"提取数据"
"生成图表"
```

### 好例

```text
"下载目录里的 'Q4_revenue_final_v2.xlsx' 中，使用 C 列收入和 D 列成本新增利润率(%)列，然后按利润率降序排序。"
```

```text
"从这个 PDF 的第 3 页提取表格并转成 CSV。表头有两行，第一行是类别，第二行才是真正列名。"
```

### Prompt 多样性

- 混合正式和随意语气。
- 混合显式和隐式意图，例如直接说文件类型，或只从上下文推断。
- 混合简单和复杂任务。
- 包含少量缩写、错别字和口语表达。

### 覆盖范围

从 2 到 3 个 prompt 开始，至少覆盖：

- 1 个核心用例
- 1 个边界用例
- 可选：1 个复合任务

---

## 3. 执行测试：With-skill vs Baseline

### 3-1. 对比执行结构

针对每个测试 prompt，同时启动两个 subagents。

**With-skill 执行：**

```text
prompt: "{测试 prompt}"
skill path: {skill path}
output path: _workspace/iteration-N/eval-{id}/with_skill/outputs/
```

**Baseline 执行：**

```text
prompt: "{测试 prompt}"  (相同)
skill: none
output path: _workspace/iteration-N/eval-{id}/without_skill/outputs/
```

### 3-2. Baseline 选择

| 场景 | Baseline |
|------|----------|
| 新建 skill | 不使用 skill，执行同一 prompt |
| 改进既有 skill | 修改前的 skill 版本，保留快照 |

### 3-3. 捕获时间数据

在 subagent 完成通知中**立即**保存 `total_tokens` 和 `duration_ms`。这类数据通常只在通知时可见，之后无法恢复。

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

---

## 4. 定量评估：Assertion 评分

### 4-1. 编写 Assertion

如果产物可客观验证，为自动评分定义 assertions。

**好的 assertion：**

- 能客观判断真/假。
- 名称清楚，看到结果就知道检查什么。
- 验证 skill 的核心价值。

**差的 assertion：**

- 不管有没有 skill 都会通过，例如“输出存在”。
- 需要主观判断，例如“写得不错”。

### 4-2. 可编程验证

如果 assertion 可用代码验证，就写成脚本。脚本比人工目测更快、更可靠，也能在每次 iteration 中复用。

### 4-3. 注意 Non-discriminating Assertion

如果某个 assertion 在 with-skill 和 baseline 中都 100% 通过，它无法衡量 skill 的差异化价值。应删除或替换为更有挑战性的 assertion。

### 4-4. 评分结果 Schema

```json
{
  "expectations": [
    {
      "text": "已新增利润率列",
      "passed": true,
      "evidence": "E 列存在 'profit_margin_pct'"
    },
    {
      "text": "按利润率降序排序",
      "passed": false,
      "evidence": "仍保持原始顺序，没有排序"
    }
  ],
  "summary": {
    "passed": 1,
    "failed": 1,
    "total": 2,
    "pass_rate": 0.50
  }
}
```

---

## 5. 使用专业评估 Agents

测试和评估过程中可使用专业角色 agents 提升质量。

### 5-1. Grader

执行 assertion 评分，从产物中提取可验证 claim 并交叉验证。

**职责：**

- 判断每个 assertion 通过/失败，并给出证据。
- 从产物中提取事实性 claim 并验证。
- 反馈 eval 本身的质量，例如 assertion 太容易或太模糊。

### 5-2. Comparator

将两个产物匿名为 A/B，在不知道哪个用了 skill 的情况下比较质量。

**使用时机：** 想严谨确认新版本是否真的更好。普通迭代中可省略。

**判断标准：**

- 内容：准确性、完整度。
- 结构：组织、格式、可用性。
- 综合得分。

### 5-3. Analyzer

分析 benchmark 数据中的统计模式：

- Non-discriminating assertions：两种配置都通过，缺乏区分度。
- 高方差 eval：每次运行差异很大，结果不稳定。
- 时间/token 权衡：skill 提升质量，但成本也显著增加。

---

## 6. 迭代改进循环

### 6-1. 收集反馈

把产物展示给用户并收集反馈。空反馈视为“没有问题”。

### 6-2. 改进原则

1. **泛化反馈。** 不要只修测试样例，要提炼为原则。
2. **删除不创造价值的内容。** 阅读 transcript，如果 skill 让 agent 做了无效工作，删掉对应内容。
3. **说明原因。** 即便用户反馈很短，也要理解为什么重要，并把理解写进 skill。
4. **打包重复工作。** 如果每次测试都会生成同一 helper 脚本，把它放入 `scripts/`。

### 6-3. 迭代步骤

```text
1. 修改 skill
2. 在新的 iteration-N+1/ 目录中重新执行所有测试用例
3. 向用户展示结果，并与上一轮比较
4. 收集反馈
5. 再次修改并重复
```

**结束条件：**

- 用户满意。
- 所有反馈为空，产物没有明显问题。
- 已无有意义改进。

### 6-4. 草稿 -> 复审模式

修改 skill 时，先写草稿，再用新的视角复读并改进。不要试图一次写到完美。

---

## 7. Description 触发验证

### 7-1. 编写触发 Eval 查询

准备 20 个 eval 查询：10 个 should-trigger，10 个 should-NOT-trigger。

**查询质量标准：**

- 像真实用户输入的具体自然语言。
- 包含文件路径、个人上下文、列名、公司名等具体细节。
- 混合长度、语气和格式。
- 关注边界 case，而不是明显答案。

**Should-trigger 查询：**

- 同一意图的不同表达，包含正式和口语。
- 不直接说 skill 或文件类型，但从任务可明确推断需要该 skill。
- 非主流但合理的使用场景。
- 与其他 skill 竞争，但该 skill 应该胜出。

**Should-NOT-trigger 查询：**

- 重点是 near-miss：关键词相似，但其他工具/skill 更合适。
- 明显无关的查询测试价值低，例如“写 Fibonacci 函数”。
- 包含相邻领域、模糊表达、关键词重叠但上下文不同的查询。

### 7-2. 验证既有 Skill 冲突

检查新 skill 的 description 是否与既有 skill 触发范围重叠。

1. 收集既有 skills 的 description。
2. 确认新 skill 的 should-trigger 查询不会错误触发旧 skill。
3. 发现冲突时，补充更明确的边界条件。

### 7-3. 自动优化，可选高级功能

当 description 需要优化时：

1. 将 20 个 eval 查询分成 Train 60% 和 Test 40%。
2. 用当前 description 测量触发准确率。
3. 分析失败 case，生成改进版 description。
4. 按 Test set 选择最佳 description，不按 Train set，避免过拟合。
5. 最多重复 5 次。

这个过程可用 `claude -p` 脚本自动化。token 成本较高，建议在 skill 足够稳定后作为最终阶段执行。

---

## 8. Workspace 结构

用于系统管理测试和评估结果的目录结构：

```text
{skill-name}-workspace/
├── iteration-1/
│   ├── eval-descriptive-name-1/
│   │   ├── eval_metadata.json
│   │   ├── with_skill/
│   │   │   ├── outputs/
│   │   │   ├── timing.json
│   │   │   └── grading.json
│   │   └── without_skill/
│   │       ├── outputs/
│   │       ├── timing.json
│   │       └── grading.json
│   ├── eval-descriptive-name-2/
│   │   └── ...
│   └── benchmark.json
├── iteration-2/
│   └── ...
└── evals/
    └── evals.json
```

**规则：**

- eval 目录使用描述性名称，不用纯数字，例如 `eval-multi-page-table-extraction`。
- 每个 iteration 独立保存，禁止覆盖上一轮。
- 不删除 `_workspace/`，用于后续验证和审计追踪。
