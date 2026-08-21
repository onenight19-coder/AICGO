# AICGO Review Process | AICGO 评审流程

The review process protects evidence quality without turning a developing research project into a closed system. Review evaluates whether a contribution is traceable, useful, and appropriately uncertain—not whether it agrees with DGT.

评审流程用于保护证据质量，同时避免把发展中的研究项目变成封闭体系。评审关注贡献是否可追溯、有用并恰当地表达不确定性，而不是它是否赞同 DGT。

## 1. Submission | 提交

A contribution should have one clear research purpose. The pull request description should include:

一项贡献应当只有一个明确的研究目的。Pull Request 描述应包含：

- the research question; | 研究问题；
- the main evidence and sources; | 主要证据与来源；
- the proposed conclusion or correction; | 建议结论或修正内容；
- known uncertainty and counter-evidence; | 已知不确定性与反向证据；
- the files changed. | 修改的文件。

New cases should use the [Case Template](Case-Template.md). All submissions should follow [CONTRIBUTING.md](../CONTRIBUTING.md).

新案例应使用[案例模板](Case-Template.md)。所有提交都应遵循[贡献指南](../CONTRIBUTING.md)。

## 2. Completeness Check | 完整性检查

Before substantive review, confirm that:

进入实质评审前，先确认：

- required sections are present; | 必要章节完整；
- factual claims have traceable sources; | 事实性主张具有可追溯来源；
- local links resolve and Markdown renders correctly; | 本地链接有效，Markdown 渲染正确；
- bilingual sections carry the same research meaning; | 中英文表达的研究含义一致；
- dataset changes follow the existing schema; | 数据集修改符合现有字段结构；
- unrelated or promotional material is absent. | 不包含无关或宣传性内容。

Incomplete submissions can be revised before research review.

不完整的提交可以在研究评审前继续修改。

## 3. Evidence Review | 证据评审

Reviewers examine:

评审者检查：

### English

1. **Traceability | 可追溯性** — Can another researcher find the evidence?
2. **Source quality | 来源质量** — Are primary or reliable secondary sources used where possible?
3. **Fact–inference separation | 事实与推断分离** — Are interpretations labeled rather than presented as facts?
4. **Coverage | 证据覆盖** — Are important contrary facts or missing periods acknowledged?
5. **Currency | 时效性** — Are dates and observation periods clear enough to interpret the claim?

### 中文

1. **可追溯性**——其他研究者能否找到对应证据？
2. **来源质量**——是否尽可能使用第一手来源或可靠的第二手来源？
3. **事实与推断分离**——研究解释是否被明确标注，而不是被写成事实？
4. **证据覆盖**——是否说明重要的反向事实或缺失时期？
5. **时效性**——日期与观察期是否足够清楚，能够正确解释主张？

## 4. Reasoning Review | 推理评审

Reviewers then assess whether:

随后评审者判断：

- the conclusion follows from the cited evidence; | 结论是否能够由所引用的证据支持；
- the dominant variable is singular and justified; | 主导变量是否唯一且理由充分；
- the growth constraint is concrete; | 增长约束是否具体；
- current traction is distinguished from future potential; | 是否区分当前增长表现与未来潜力；
- competing explanations and falsifying evidence are considered; | 是否考虑替代性解释与可推翻结论的证据；
- the conclusion helps define a useful next test. | 结论是否能帮助定义有价值的下一步验证。

## 5. Review Outcome | 评审结果

A submission may be:

提交可能得到以下结果：

- **Accepted | 接受** — evidence and reasoning meet the current standard;
- **Accepted with limitations | 有限制地接受** — useful contribution with material uncertainty clearly recorded;
- **Revision requested | 请求修改** — promising work that needs clearer evidence, scope, or reasoning;
- **Not accepted | 不接受** — unsupported, out of scope, duplicative, or incompatible with the research principles.

- **接受**——证据与推理达到当前标准；
- **有限制地接受**——贡献有价值，但必须明确记录重要不确定性；
- **请求修改**——工作有潜力，但需要更清楚的证据、范围或推理；
- **不接受**——缺乏支持、超出范围、内容重复或违反研究原则。

Acceptance means the contribution is useful under the present evidence. It does not make the conclusion permanent.

“接受”表示该贡献在当前证据条件下有用，并不意味着结论永久正确。

## 6. Corrections and Re-Review | 修正与重新评审

When better evidence appears, open a focused correction that identifies the affected claim, prior evidence, new evidence, and required downstream changes. Update the case, dataset row, and framework references together when they depend on the same conclusion.

出现更好证据时，应提交目标明确的修正，说明受影响的主张、原有证据、新证据以及需要同步修改的下游内容。如果案例、数据集记录和框架引用依赖同一结论，应当一并更新。

## 7. Disagreement | 分歧处理

If reviewers disagree, record the competing interpretations and the evidence that would distinguish them. Preserve unresolved questions rather than forcing false consensus.

如果评审者存在分歧，应记录竞争性解释，以及能够区分这些解释的证据。对于尚未解决的问题，应保留分歧，而不是制造虚假的共识。
