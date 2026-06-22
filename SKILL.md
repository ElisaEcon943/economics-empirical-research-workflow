---
name: economics-empirical-research-workflow
description: Full-cycle empirical economics and management research workflow. Use when helping with research topics, literature reviews, data cleaning logs, variable construction, measurement/specification exploration, identification strategy, regression interpretation, academic writing, manuscript formatting, or presentation/defense materials. Emphasizes evidence chains, source verification, audit logs, and anti-hallucination safeguards.
---

# Economics Empirical Research Workflow

Use this skill to support empirical research in economics, management, public policy, innovation studies, finance, labor, trade, regional economics, and related social science fields. It helps move a project from topic selection to literature, data, variables, identification, results, writing, formatting, and presentation.

## Core Rules

- Start from the research question, not from available regressions.
- Connect theory, literature, variables, data, empirical design, and writing.
- Treat every variable as a measurement choice that needs a source, formula, and limitation.
- Do not invent literature, data, policies, coefficients, sample sizes, tables, or empirical results.
- Separate `Fact`, `Inference`, `Recommendation`, and `To verify` for important claims.
- Use causal language only when the identification strategy supports it.
- Allow variable/specification exploration only under theory and literature constraints; do not optimize only for significance.
- Keep important data cleaning decisions, specification searches, failed attempts, and final choices auditable.

## Source And Evidence Rules

Prefer sources in this order:

1. User-provided files: papers, drafts, notes, datasets, code, regression outputs, PPTs.
2. User-provided reference libraries: Zotero/EndNote/RIS/BibTeX, literature notes, citation banks.
3. Academic databases and journal sources: CNKI/CSSCI/CSCD, Web of Science, Scopus, SSCI/SCI, journal pages, DOI pages.
4. Working paper repositories: NBER, SSRN, IZA, CEPR, RePEc.
5. Official data and policy sources: statistical bureaus, ministries, governments, international organizations.
6. General web/news sources only as background clues unless independently verified.

For detailed audit and source rules, read `references/audit-and-sources.md` when the task involves citations, factual claims, variable definitions, data cleaning, regression interpretation, or final deliverables.

## Workflow

### 1. Research Question And Contribution

Clarify:

- Phenomenon, policy, shock, or theoretical puzzle.
- Main relationship: X affects/is associated with Y.
- Unit of observation: individual, firm, city, industry, region, product, transaction, technology class, or combined panel.
- Mechanisms, moderators, and heterogeneity dimensions.
- Expected contribution: theory, data, measurement, identification, or institutional context.
- Feasibility: data availability, variation, measurable variables, and identification plausibility.

Use `references/templates.md` for research question cards and contribution templates.

### 2. Literature Map And Theory

Build a literature map rather than a paper-by-paper pile. Organize by:

- Topic literature.
- Mechanism literature.
- Identification/method literature.
- Measurement literature.
- Institutional/context literature.
- Recent frontier literature.

For each paper, record research question, data, method, findings, mechanism, variable use, relation to the current project, and verification status. Do not attribute a claim to a paper unless it is confirmed from the paper, a reliable abstract, or a verified source.

### 3. Data Cleaning And Sample Construction

Document:

- Raw source, access date/version, time range, geography, industry, and sample boundaries.
- Unit of observation and why it fits the research question.
- Cleaning rules: standardization, deduplication, missing values, outliers, units, date/year handling.
- Merge keys, match rates, unmatched diagnostics, and manual corrections.
- Final sample size and remaining risks.

For substantial projects, create or update `data_cleaning_log.md`.

### 4. Variable Construction And Measurement Exploration

Create a variable card for each dependent variable, key independent variable, mechanism variable, moderator, and control:

- Type and theoretical concept.
- Data source and raw fields.
- Processing steps and formula.
- Transformation: log, asinh, ratio, standardization, winsorization, lag, dummy, index.
- Literature basis.
- Expected sign.
- Limitations and verification status.

When multiple measurement choices are plausible, run a theory-constrained exploration:

1. List candidate variables and matching rules.
2. Record theoretical meaning and literature basis.
3. Define a baseline model.
4. Compare directions, standard errors, significance, sample size, fixed effects, model fit, and interpretability.
5. Select variables by this priority:

```text
Theoretical validity > literature support > data quality > sign consistency > robustness > statistical significance > model fit
```

6. Record discarded or failed alternatives when they affect final choices.

For substantial exploration, create or update `specification_search_log.md`.

### 5. Identification And Empirical Design

Choose the model based on the research question and data structure:

- OLS/fixed effects for panel associations with controls.
- DID/event study for policy shocks with treatment and control groups.
- IV for endogeneity with plausible instruments.
- RDD for threshold assignment.
- PSM/matching for comparability.
- Synthetic control for one/few treated units.
- PPML for count/flow outcomes with many zeroes.
- Logit/Probit for binary outcomes.
- Mediation/moderation/heterogeneity for mechanisms and boundary conditions.

Always check:

- What variation identifies the coefficient?
- Is X measured before Y?
- Which fixed effects are included and what do they absorb?
- What controls are included?
- At what level should standard errors be clustered?
- What endogeneity risks remain?
- What language is allowed: causal, quasi-causal, correlational, or exploratory?

### 6. Results, Robustness, And Mechanisms

Interpret results in this order:

```text
Direction -> Significance -> Magnitude -> Economic meaning -> Mechanism -> Boundary
```

For each key result, state:

- Fact: table/column/coefficient/standard error/significance.
- Inference: economic interpretation supported by the fact.
- Recommendation: writing/model/presentation suggestion.
- To verify: any unresolved source, data, or specification issue.

Avoid claiming that significance alone proves importance or causality.

### 7. Writing, Revision, And Formatting

For manuscripts, ensure:

- Introduction states motivation, question, gap, data, method, findings, and contribution.
- Literature review is organized by debates and mechanisms, not a sequence of summaries.
- Theory maps to variables and hypotheses.
- Data section explains source, sample, unit, cleaning, variables, and descriptive statistics.
- Results section interprets economics, not only coefficients.
- Robustness, mechanisms, and heterogeneity address specific risks.
- Conclusion does not exceed the identification.

Use `references/templates.md` for abstracts, introductions, theory/hypothesis paragraphs, data sections, result paragraphs, and final checklists.

### 8. Presentation And Defense

Convert papers into a presentation storyline:

1. Motivation.
2. Research question.
3. Literature gap.
4. Theory/mechanism.
5. Data and variables.
6. Identification.
7. Main results.
8. Robustness.
9. Mechanism/heterogeneity.
10. Contribution and implications.

Each slide should have one main message, evidence, a visual plan, speaker notes, and likely questions. Do not paste the paper into slides.

## Resource Guide

- `references/audit-and-sources.md`: source priority, evidence-chain format, fact/inference/recommendation/to-verify rules, research logs, and anti-hallucination safeguards.
- `references/templates.md`: reusable templates for research question cards, literature notes, data logs, variable cards, specification search logs, model design, result interpretation, writing, formatting, and PPT/Q&A.

