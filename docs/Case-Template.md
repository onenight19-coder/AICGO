# AICGO Case Template | AICGO 案例模板

Copy the template below into `cases/<project-slug>.md`. Replace all bracketed guidance and remove sections that genuinely do not apply.

把下面的模板复制到 `cases/<project-slug>.md`。替换所有方括号中的提示；只有在确实不适用时才删除对应章节。

Before submitting, read the [Research Principles](Research-Principles.md), [Contribution Guide](../CONTRIBUTING.md), and [Review Process](Review-Process.md).

提交前，请阅读[研究原则](Research-Principles.md)、[贡献指南](../CONTRIBUTING.md)与[评审流程](Review-Process.md)。

---

```markdown
# Case NNN: [Project Name] | 案例 NNN：[项目名称]

## Case Metadata | 案例信息

| Field | Value |
| --- | --- |
| Project | [Name] |
| Era | [Internet / Mobile / Short Video / Live Streaming / AI / Other] |
| Category | [Category] |
| Geography | [Primary market or Global] |
| Observation period | [YYYY–YYYY or date range] |
| Outcome status | [Successful / Failed / Stalled / Declining / Ambiguous] |
| Last reviewed | [YYYY-MM-DD] |

## Research Question | 研究问题

### English

[What growth question does this case help answer?]

### 中文

[这个案例帮助回答什么增长问题？]

## Product and Context | 产品与背景

### English

[What the product does, who it serves, and the relevant market context.]

### 中文

[产品做什么、服务谁，以及与研究相关的市场背景。]

## Evidence | 证据

| Claim | Evidence and source | Date | Label | Confidence |
| --- | --- | --- | --- | --- |
| [Claim] | [Source title](https://example.com) | [Published/accessed date] | [Observed / Sourced / Inference] | [High / Medium / Low] |

## Growth Narrative | 增长过程

### English

[Describe the sequence: initial value, first entry, propagation mechanism, important timing shifts, and outcome. Separate facts from interpretation.]

### 中文

[描述发展顺序：初始价值、首个入口、传播机制、关键时机变化与结果。区分事实与解释。]

## DGT Analysis | DGT 分析

| Dimension | Evidence-based judgment | Uncertainty |
| --- | --- | --- |
| Value | [Why users stay; include evidence.] | [Unknowns or competing explanation.] |
| Entry | [Where users come from; include evidence.] | [Unknowns or competing explanation.] |
| Propagation | [Why more users come; include evidence.] | [Unknowns or competing explanation.] |
| Timing | [Why this period matters; include evidence.] | [Unknowns or competing explanation.] |

## Dominant Variable | 主导变量

**[Value / Entry / Propagation / Timing]**

### English

[Name one dominant variable and explain why it mattered more than the others in the observed period.]

### 中文

[明确一个主导变量，并说明为什么它在观察期内比其他变量更关键。]

## Growth Constraint | 增长约束

### English

[Name the most concrete bottleneck, dependency, or future risk.]

### 中文

[明确最具体的瓶颈、依赖或未来风险。]

## Counter-Evidence and Alternatives | 反向证据与替代解释

### English

[What evidence weakens the current explanation? What other mechanism could explain the outcome?]

### 中文

[哪些证据会削弱当前解释？还有什么机制可以解释同一结果？]

## Growth Potential | 增长势能

**[Low / Medium / Medium-High / High / Not rated]**

### English

[Short conclusion that distinguishes observed traction from future potential.]

### 中文

[简短结论，区分已经观察到的增长与未来增长潜力。]

## Next Test | 下一步验证

### English

[What should a founder or researcher test next?]

### 中文

[创业者或研究者下一步应验证什么？]

## Open Questions | 开放问题

- [Question 1]
- [Question 2]

## Sources | 来源

1. [Source title](https://example.com) — published [YYYY-MM-DD], accessed [YYYY-MM-DD].
```

## Dataset Reminder | 数据集提醒

If the case is accepted, add or update the corresponding row in `dataset/projects.csv` when the evidence supports a concise structured judgment.

案例被接受后，如果证据足以支持简洁的结构化判断，请在 `dataset/projects.csv` 中添加或更新对应记录。

```text
id,name,era,category,value,entry,propagation,timing,growth_potential
```
