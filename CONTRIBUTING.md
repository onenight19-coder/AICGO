# Contributing to AICGO | 参与 AICGO

Thank you for helping AICGO become a more rigorous and useful open growth research project.

感谢你帮助 AICGO 成为一个更严谨、更有用的开放增长研究项目。

## Before You Contribute | 贡献之前

Please read:

请先阅读：

- [Research Principles](docs/Research-Principles.md) | [研究原则](docs/Research-Principles.md)
- [Research Roadmap](docs/Research-Roadmap.md) | [研究路线图](docs/Research-Roadmap.md)
- [Review Process](docs/Review-Process.md) | [评审流程](docs/Review-Process.md)

The central rule is simple: theory follows evidence. A contribution does not need to support DGT; a well-documented counterexample can be more valuable than a confirming case.

最核心的规则很简单：理论跟随证据。贡献不需要支持 DGT；一个记录充分的反例可能比支持性案例更有价值。

## Ways to Contribute | 贡献类型

- Add a successful, failed, or ambiguous product case. | 添加成功、失败或结果尚不明确的产品案例。
- Strengthen a claim with better primary or reliable secondary sources. | 用更好的第一手来源或可靠的第二手来源加强论证。
- Correct facts, dates, links, translations, or interpretations. | 修正事实、日期、链接、翻译或解释。
- Add structured observations to `dataset/projects.csv`. | 向 `dataset/projects.csv` 添加结构化观察。
- Propose a pattern, counterexample, or falsifiable hypothesis. | 提出规律、反例或可证伪假设。
- Improve research methods, templates, or review criteria. | 改进研究方法、模板或评审标准。

## Contribution Workflow | 贡献流程

### English

1. Check existing cases and open conversations to avoid duplicate work.
2. For a substantial new case or framework change, open a research conversation before writing the full proposal.
3. Create a focused branch and keep the change limited to one research purpose.
4. Follow the relevant template and include sources for factual claims.
5. Check local Markdown links and review your own diff.
6. Open a pull request explaining the evidence, conclusion, uncertainty, and files changed.

### 中文

1. 先检查已有案例与开放讨论，避免重复工作。
2. 对较大的新案例或框架修改，先发起研究讨论，再撰写完整提案。
3. 创建目标明确的分支，并让一次修改只服务于一个研究目的。
4. 使用对应模板，为事实性主张提供来源。
5. 检查本地 Markdown 链接，并自行审阅差异。
6. 发起 Pull Request，说明证据、结论、不确定性和修改文件。

## Case Contributions | 案例贡献

Create `cases/<project-slug>.md` using the [Case Template](docs/Case-Template.md). A strong case:

使用[案例模板](docs/Case-Template.md)创建 `cases/<project-slug>.md`。高质量案例应当：

- separate observed facts from interpretation; | 区分可观察事实与研究解释；
- include source links and access dates; | 包含来源链接和访问日期；
- analyze Value, Entry, Propagation, and Timing without forcing equal importance; | 分析 Value、Entry、Propagation、Timing，但不强迫四者同等重要；
- name one dominant variable and one concrete growth constraint; | 明确一个主导变量和一个具体增长约束；
- include counter-evidence and uncertainty; | 包含反向证据和不确定性；
- state what a founder should test next. | 说明创业者下一步应验证什么。

If the case adds a dataset row, use this schema:

如需添加数据集记录，请使用以下字段：

```text
id,name,era,category,value,entry,propagation,timing,growth_potential
```

## Framework Contributions | 框架贡献

Framework changes require more than a compelling idea. State:

框架修改不能只依赖一个有吸引力的观点。请说明：

1. the observation or case set behind the proposal; | 提案所依据的观察或案例集合；
2. the proposed mechanism; | 所提出的机制；
3. what evidence would disprove it; | 什么证据能够推翻它；
4. which existing cases must be re-evaluated; | 哪些已有案例需要重新评估；
5. how the dataset or templates should change. | 数据集或模板应如何变化。

## Pull Request Checklist | Pull Request 检查清单

- [ ] The change has one clear research purpose. | 修改只有一个明确的研究目的。
- [ ] Facts are sourced; inference and uncertainty are labeled. | 事实有来源，推断与不确定性已标注。
- [ ] Chinese and English content express the same research meaning. | 中英文表达的研究含义一致。
- [ ] Local links resolve and Markdown renders cleanly. | 本地链接有效，Markdown 渲染正常。
- [ ] A new case follows the case template. | 新案例符合案例模板。
- [ ] Dataset changes follow the existing schema. | 数据集修改符合现有字段结构。
- [ ] No unrelated, promotional, or personal material is included. | 不包含无关、宣传性或私人内容。

## Research Conduct | 研究交流准则

Critique claims, evidence, and methods—not people. Disclose conflicts of interest, do not fabricate evidence, and revise conclusions when better evidence appears.

请讨论主张、证据与方法，而不是针对个人。主动披露利益关系，不伪造证据，并在出现更好证据时修正结论。
