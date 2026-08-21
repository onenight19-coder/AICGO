# AICGO

## AI Chief Growth Officer

> An Open Growth Research Project | 一个开放的增长研究项目

AICGO studies how products acquire, retain, and expand their growth potential. It is an evidence-first research project for founders, product builders, and growth practitioners—not a fixed doctrine or a marketing playbook.

AICGO 研究产品如何获得、保持并扩大增长势能。它是一个面向创业者、产品建设者和增长实践者、以证据为先的开放研究项目，而不是一套不可修改的教条，也不是营销手册。

## Research Questions | 研究问题

AICGO asks three practical questions:

AICGO 关注三个实际问题：

1. Does this project have real growth potential? | 这个项目是否具备真实的增长势能？
2. Which variable currently dominates growth? | 当前主导增长的变量是什么？
3. What constraint should be tested next? | 下一步最需要验证的增长约束是什么？

## Working Hypothesis: DGT | 工作假设：DGT

[DGT (DaChun Growth Theory)](framework/DGT.md) is the current working hypothesis:

[DGT（DaChun Growth Theory）](framework/DGT.md)是当前的工作假设：

```text
Growth Potential = Value x Entry x Propagation x Timing
```

| Dimension | Research question | 研究问题 |
| --- | --- | --- |
| Value | Why do users stay? | 用户为什么留下？ |
| Entry | Where do users come from? | 用户从哪里来？ |
| Propagation | Why do more users come? | 用户为什么越来越多？ |
| Timing | Why now? | 为什么是现在？ |

DGT is provisional. Evidence may refine, expand, or overturn it.

DGT 是暂时性的。新的证据可以修正、扩展，甚至推翻它。

## Research Method | 研究方法

AICGO progresses through four evidence-led stages. See the [Research Roadmap](docs/Research-Roadmap.md) for entry criteria, outputs, and review gates.

AICGO 按照四个以证据为基础的阶段推进。各阶段的进入条件、产出与评审门槛见[研究路线图](docs/Research-Roadmap.md)。

### English

1. **Observation | 观察** — document successful, failed, and ambiguous cases without forcing them to confirm DGT.
2. **Pattern | 规律** — compare cases and identify recurring mechanisms and counterexamples.
3. **Theory | 理论** — turn supported patterns into falsifiable growth hypotheses.
4. **Reasoning Engine | 推理引擎** — encode sufficiently stable knowledge into prompts, skills, agents, APIs, and evaluation sets.

### 中文

1. **观察**——记录成功、失败和结果尚不明确的案例，不强迫案例证明 DGT。
2. **规律**——比较案例，寻找重复出现的机制与反例。
3. **理论**——把得到支持的规律转化为可证伪的增长假设。
4. **推理引擎**——把足够稳定的知识编码为 Prompt、Skill、Agent、API 与评测集。

### Current Stage | 当前阶段

Observation | 观察

## Current Research | 当前研究

### Internet Era | 互联网时代

- [Baidu Map](cases/baidu-map.md)
- [Miaopai](cases/miaopai.md)
- [Sogou Input Method](cases/sogou-input-method.md)

### AI Era | AI 时代

- [Kimi](cases/kimi.md)

Structured observations are maintained in [`dataset/projects.csv`](dataset/projects.csv).

结构化观察数据维护在 [`dataset/projects.csv`](dataset/projects.csv) 中。

## Contribute | 参与贡献

You can contribute a new case, improve source quality, add a failed or counterexample case, correct an existing analysis, extend the dataset, or challenge a research hypothesis.

你可以贡献新案例、提高来源质量、补充失败案例或反例、纠正已有分析、扩展数据集，或挑战现有研究假设。

### English

1. Read the [Research Principles](docs/Research-Principles.md).
2. Follow [CONTRIBUTING.md](CONTRIBUTING.md).
3. Use the [Case Template](docs/Case-Template.md) for case submissions.
4. Check the [Review Process](docs/Review-Process.md) before opening a pull request.

### 中文

1. 阅读[研究原则](docs/Research-Principles.md)。
2. 按照[贡献指南](CONTRIBUTING.md)准备修改。
3. 提交案例时使用[案例模板](docs/Case-Template.md)。
4. 发起 Pull Request 前检查[评审流程](docs/Review-Process.md)。

## Discussions | 开放讨论

GitHub Discussions is intended for research questions, proposed cases, competing explanations, counterexamples, and framework debates. Pull requests remain the place for changes that are ready to enter the repository. Until Discussions is enabled for this repository, use GitHub Issues for the same research conversations.

GitHub Discussions 用于研究问题、候选案例、竞争性解释、反例和框架讨论；准备进入仓库的正式修改仍通过 Pull Request 提交。在本仓库启用 Discussions 之前，请先使用 GitHub Issues 进行同类研究讨论。

Disagreement is welcome when it is specific, evidence-based, and open to revision.

我们欢迎具体、有证据、并且允许被修正的不同意见。

## Repository Structure | 仓库结构

```text
AICGO
├── README.md
├── CONTRIBUTING.md
├── framework
│   └── DGT.md
├── cases
│   ├── baidu-map.md
│   ├── kimi.md
│   ├── miaopai.md
│   └── sogou-input-method.md
├── dataset
│   └── projects.csv
└── docs
    ├── Case-Template.md
    ├── Research-Principles.md
    ├── Research-Roadmap.md
    └── Review-Process.md
```

## Status | 状态

Version 0.1 — Research in Progress | 研究进行中

## Author | 作者

DaChun
