# Template Library

Use these templates as needed. Adapt them to the field, dataset, model, and paper stage.

## 1. Research Topic And Contribution

### Research Question Card

```markdown
# Research Question Card

## Topic

## Core Research Question
Does / how does [X] affect [Y] among/in [sample/context]?

## Motivation
- Real-world motivation:
- Theoretical motivation:
- Policy relevance:

## Core Variables
- X:
- Y:
- Mechanism variables:
- Moderator variables:
- Control variables:

## Unit of Observation

## Data Sources
- Main data:
- Supplementary data:
- Policy/event data:
- Text/patent/geographic/financial data:

## Identification Strategy

## Expected Contribution
- Literature contribution:
- Data contribution:
- Measurement contribution:
- Method contribution:
- Institutional/context contribution:

## Main Risks
- Data risk:
- Measurement risk:
- Identification risk:
- Interpretation risk:

## Next Steps
1.
2.
3.
```

### Contribution Paragraph

```text
本文可能的边际贡献主要体现在三个方面。第一，在研究对象上，本文将既有关于 [broader literature] 的讨论推进到 [specific sample/context]，从而补充了现有研究对 [gap] 关注不足的问题。第二，在机制识别上，本文不仅考察 [X] 对 [Y] 的总体影响，还进一步从 [mechanism 1]、[mechanism 2] 和 [mechanism 3] 等维度揭示其作用路径。第三，在测度与数据上，本文基于 [data sources] 构建 [unit of observation] 数据，并对 [key variable] 进行细化测度，为理解 [research issue] 提供了新的经验证据。
```

## 2. Literature Review

### Single Paper Reading Note

```markdown
# Literature Note

## Citation
[Author(s), Year, Title, Journal]

## Research Question

## Theoretical Background

## Data and Sample
- Country/region:
- Period:
- Unit of observation:
- Data sources:
- Sample size:

## Key Variables
- Dependent variable:
- Independent variable:
- Mechanism variables:
- Control variables:

## Method
- Empirical model:
- Identification strategy:
- Fixed effects:
- Standard errors:
- Robustness checks:

## Main Findings
1.
2.
3.

## Mechanism

## Contribution

## Limitations

## Useful for Current Project
- Theory:
- Variable measurement:
- Empirical method:
- Writing/citation:
- Robustness design:

## Citation-Ready Sentences
1.
2.
3.

## Verification Status
- Source file:
- Pages/sections checked:
- Items requiring verification:
```

### Literature Matrix

| Theme | Paper | Question | Data | Method | Key Finding | Mechanism | Use in Current Paper | Verified? |
|---|---|---|---|---|---|---|---|---|

### Literature Review Structure

```markdown
# Literature Review Structure

## Stream 1: [Theme]
- What this literature studies:
- Representative papers:
- Main findings:
- Limitations:

## Stream 2: [Theme]
- What this literature studies:
- Representative papers:
- Main findings:
- Limitations:

## Stream 3: [Theme]
- What this literature studies:
- Representative papers:
- Main findings:
- Limitations:

## Research Gap
Existing literature has made progress in [known findings], but these issues remain insufficiently addressed:
1.
2.
3.

## Position of This Paper
This paper addresses these gaps by:
1.
2.
3.
```

### Citation-Ready Statement Bank

```markdown
# Citation-Ready Statement Bank

## Theme: [Theme Name]

### Established Findings
- [Statement]（Author, Year）

### Mechanism Claims
- [Statement]（Author, Year）

### Measurement Methods
- [Statement]（Author, Year）

### Research Gaps
- [Statement]（Author, Year）

### Relation to Current Paper
- [Statement]
```

## 3. Data Cleaning And Sample Construction

### Data Inventory

| Dataset | Source | Raw File | Time Range | Unit | Key Fields | Use | Version | Verified? |
|---|---|---|---|---|---|---|---|---|

### Data Cleaning Log

```markdown
# Data Cleaning Log

## Dataset

## Raw Source
- File path:
- Provider:
- Download/access date:
- Original format:

## Sample Scope
- Time range:
- Region:
- Industry:
- Entity type:
- Inclusion rules:
- Exclusion rules:

## Unit of Observation

## Initial Sample
- Observations:
- Unique entities:
- Years:

## Cleaning Steps

### Step 1: [Name]
- Operation:
- Reason:
- Observations before:
- Observations after:
- Deleted observations:
- Code/file used:

## Missing Values
- Variables with missing values:
- Treatment:
- Reason:

## Outliers
- Variables checked:
- Treatment:
- Winsorization level:
- Reason:

## Duplicates
- Duplicate key:
- Number of duplicates:
- Resolution rule:

## Output
- Output file:
- Final observations:
- Final entities:
- Final years:

## Risks and Notes
- Remaining concerns:
- Items requiring verification:
```

### Merge Audit

```markdown
# Merge Audit

## Merge Purpose

## Master Dataset
- File:
- Unit:
- Key:

## Using Dataset
- File:
- Unit:
- Key:

## Merge Keys
- Primary key:
- Secondary key:
- Fuzzy matching fields:
- Code standardization:

## Match Results
- Master observations:
- Using observations:
- Matched:
- Unmatched master:
- Unmatched using:
- Match rate:

## Unmatched Diagnosis
- Main reasons:
- Examples:
- Treatment:

## Manual Corrections
| Original | Corrected | Reason | Evidence |
|---|---|---|---|

## Output
- File:
- Remaining risks:
```

### Panel Construction

```markdown
# Panel Construction

## Panel Unit
[entity] x [time] x [optional dimension]

## Why This Unit?
- Theoretical reason:
- Data reason:
- Identification reason:

## Balanced or Unbalanced?
- Type:
- Reason:
- Consequence for interpretation:

## Variables Aggregated to Panel
| Variable | Original Level | Aggregation Rule | Panel Level |
|---|---|---|---|

## Final Panel
- Observations:
- Entities:
- Years:
- Additional groups:
- Missing cells:
- Zero-filled cells:

## Interpretation
Each row represents:
```

## 4. Variable Construction

### Variable Card

```markdown
# Variable Card: [Variable Name]

## Basic Information
- Variable name:
- Variable label:
- Variable type: dependent / independent / mechanism / moderator / control
- Unit of observation:

## Theoretical Concept

## Data Source
- Dataset:
- Raw fields:
- Time range:
- Source reliability:

## Construction Steps
1.
2.
3.

## Formula
```text
[formula]
```

## Transformation
- log:
- asinh:
- standardization:
- winsorization:
- lag:
- ratio:
- dummy:
- index construction:

## Literature Basis
- [Author, Year]:

## Expected Sign
- Expected direction:
- Reason:

## Interpretation
A higher value means:

## Limitations
- Measurement error:
- Missing data:
- Timing issue:
- Proxy limitation:

## Verification Status
- Checked against code:
- Checked against data:
- Checked against literature:
- Items requiring verification:
```

### Variable Construction Table

| Type | Variable | Concept | Data Source | Raw Fields | Construction | Transformation | Literature Basis | Limitation |
|---|---|---|---|---|---|---|---|---|

### Measurement Justification Paragraph

```text
为刻画 [theoretical concept]，本文构造 [variable name] 作为核心测度。具体而言，本文基于 [data source] 中的 [raw fields]，按照 [construction rule] 进行处理，并进一步采用 [transformation] 以缓解 [data issue]。该测度与既有文献中关于 [concept] 的处理思路一致（Author, Year；Author, Year）。需要说明的是，该变量仍属于代理指标，可能受到 [limitation] 的影响，因此本文在稳健性检验中进一步采用 [alternative measure] 进行验证。
```

## 5. Specification And Measurement Exploration

### Candidate Specification Grid

| ID | Research Purpose | Dependent Variable | Key Variable | Mechanism/Moderator | Controls | FE | Lag | Model | Sample |
|---|---|---|---|---|---|---|---|---|---|

### Specification Search Log

| ID | DV | Key IV | Model | FE | Controls | Lag | Sample | Coef. | SE | Sig. | N | Fit | Keep? | Reason |
|---|---|---|---|---|---|---|---:|---:|---|---:|---|---|---|

### Variable Selection Memo

```markdown
# Variable Selection Memo

## Concept

## Candidate Measures
1.
2.
3.

## Evaluation Criteria
- Theoretical validity:
- Literature support:
- Data quality:
- Interpretability:
- Stability:
- Significance:
- Robustness:

## Results Summary
| Candidate | Direction | Significance | Robustness | Interpretation | Decision |
|---|---|---|---|---|---|

## Final Choice
The preferred measure is [variable], because:

## Discarded Measures
- [variable]: discarded because...

## Risk
- Possible p-hacking concern:
- How addressed:
```

### Exploration Disclaimer

```text
变量口径探索并非无理论约束的显著性搜索。本文首先根据理论机制和既有文献确定候选变量集合，再比较不同变量口径在方向一致性、数据质量、经济含义和稳健性方面的表现。最终采用的主变量不仅具有较好的统计表现，也能够更准确地对应本文所讨论的理论概念。
```

## 6. Empirical Model And Identification

### Baseline Model Description

```text
本文采用 [unit] 面板固定效应模型估计 [X] 与 [Y] 之间的关系。基准模型设定如下：
[formula]

其中，i 表示 [entity]，t 表示 [time]；Y 为 [outcome]；X 为 [key variable]；Controls 为控制变量；mu_i 表示 [entity] 固定效应，用于控制不随时间变化的个体异质性；lambda_t 表示年份固定效应，用于控制共同时间冲击；标准误在 [cluster level] 层面聚类。
```

### Identification Checklist

```markdown
# Identification Checklist

## Key Variation
- What variation identifies beta?

## Timing
- Is X measured before Y?
- Are lags used?

## Fixed Effects
- Entity FE:
- Time FE:
- Region FE:
- Industry FE:
- Other FE:

## Controls
- Baseline controls:
- Additional controls:
- Time-varying controls:

## Standard Errors
- Cluster level:
- Reason:

## Endogeneity Risks
- Reverse causality:
- Omitted variables:
- Selection bias:
- Measurement error:

## Mitigation
- Lagged variables:
- Fixed effects:
- Alternative measures:
- Robustness:
- Placebo:
- IV/RDD/DID/event study if applicable:

## Causal Language Allowed?
- Yes / No / Limited
- Reason:
```

## 7. Result Interpretation

### Regression Result Interpretation

```markdown
# Result Interpretation

## Table and Column
- Table:
- Column:
- Dependent variable:
- Key independent variable:

## Fact
The coefficient of [variable] is [coef] with standard error [se], significant at [level].

## Direction
The coefficient is positive/negative, consistent/inconsistent with theoretical expectation.

## Economic Meaning
A one-unit increase in [X] is associated with [interpretation] in [Y].

## Mechanism Link
This supports the mechanism that [mechanism explanation].

## Boundary
This result should be interpreted as [causal/correlational/conditional] evidence because [reason].

## Writing Sentence
```

### Main Result Paragraph

```text
基准回归结果表明，在控制 [fixed effects] 和 [controls] 后，[X] 与 [Y] 呈显著 [正向/负向] 关系。具体而言，[X] 的系数为 [coef]，在 [significance level] 水平显著，说明 [economic interpretation]。这一结果与本文关于 [mechanism] 的理论预期一致，表明 [broader implication]。
```

### Non-Significant Result Paragraph

```text
值得注意的是，[X] 对 [Y] 的影响方向为 [positive/negative]，但统计上并不显著。这说明在当前样本和模型设定下，尚不能认为 [X] 与 [Y] 存在稳定关系。可能原因包括 [reason 1]、[reason 2] 或 [measurement limitation]。因此，本文对该结果保持谨慎解释。
```

## 8. Writing And Formatting

### Abstract Template

```text
本文研究 [X] 对 [Y] 的影响及其作用机制。基于 [data]，本文构建 [unit] 数据，并采用 [method] 进行实证检验。研究发现：[main finding 1]；[main finding 2]；[main finding 3]。机制分析表明，[mechanism]。异质性分析显示，[heterogeneity]。本文的研究为 [literature/policy] 提供了新的经验证据，并对 [policy implication] 具有启示意义。
```

### Final Manuscript Checklist

```markdown
# Final Manuscript Checklist

## Research Logic
- [ ] Research question is clear.
- [ ] Literature gap is explicit.
- [ ] Theory matches variables.
- [ ] Empirical design matches question.
- [ ] Conclusions do not exceed evidence.

## Data and Variables
- [ ] Data sources are documented.
- [ ] Sample construction is clear.
- [ ] Variable definitions are consistent.
- [ ] Transformations are explained.
- [ ] Missing values and outliers are handled.

## Empirical Results
- [ ] Main results are clearly interpreted.
- [ ] Robustness checks address key risks.
- [ ] Mechanism tests match theory.
- [ ] Heterogeneity analysis is justified.
- [ ] Standard errors and fixed effects are reported.

## Literature and Citations
- [ ] All cited papers appear in references.
- [ ] All references are cited in text.
- [ ] Citation style is consistent.
- [ ] No unverified references remain.
```

## 9. Presentation And Defense

### PPT Storyline

```markdown
# PPT Storyline

## 1. Motivation
## 2. Research Question
## 3. Literature Gap
## 4. Theory
## 5. Data
## 6. Variables
## 7. Empirical Strategy
## 8. Main Results
## 9. Robustness
## 10. Mechanism and Heterogeneity
## 11. Contribution
## 12. Implications
```

### Slide Planning Table

| Slide | Title | Main Message | Evidence | Visual | Speaker Notes | Possible Question |
|---|---|---|---|---|---|---|

### Q&A Preparation

| Question | Why They May Ask | Short Answer | Evidence | Backup Slide Needed? |
|---|---|---|---|---|

Common questions:

```text
为什么选择这个研究问题？
为什么选择这个样本？
核心变量为什么这样测度？
有没有内生性？
为什么使用这个模型？
固定效应控制了什么？
标准误为什么这样聚类？
结果是否稳健？
机制是否充分？
异质性为什么这样分组？
政策含义是否过度？
本文最大的局限是什么？
```

