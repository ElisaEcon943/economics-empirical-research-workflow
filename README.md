# economics-empirical-research-workflow
README 可以写得简洁一点，说明这个 skill 是做什么的、适合什么场景、文件结构和怎么使用即可。你可以直接用下面这版：

```markdown
# Economics Empirical Research Workflow

A Codex skill for full-cycle empirical research in economics, management, public policy, innovation studies, finance, labor, trade, regional economics, and related social science fields.

This skill supports the research process from topic selection to literature review, data cleaning, variable construction, identification strategy, empirical interpretation, academic writing, formatting, and presentation preparation.

## Features

- Research question and contribution positioning
- Literature review and citation-ready notes
- Data cleaning and sample construction logs
- Variable construction cards and measurement documentation
- Theory-constrained variable and specification exploration
- Empirical model and identification design
- Regression result interpretation
- Manuscript writing and formatting support
- PPT, defense, and Q&A preparation
- Evidence-chain and anti-hallucination safeguards

## Structure

```text
economics-empirical-research-workflow/
├─ SKILL.md
├─ agents/
│  └─ openai.yaml
└─ references/
   ├─ audit-and-sources.md
   └─ templates.md
```

## When To Use

Use this skill when working on empirical economics or management research tasks such as:

- Designing a research topic
- Building a literature review
- Cleaning and merging datasets
- Constructing variables
- Comparing alternative variable definitions or model specifications
- Choosing an empirical strategy
- Interpreting regression results
- Revising an academic manuscript
- Preparing a conference or thesis defense presentation

## Core Principles

This skill emphasizes:

- Evidence traceability
- Source verification
- Data and variable transparency
- Research logs
- Careful distinction between facts, inferences, recommendations, and items requiring verification
- Avoiding unsupported causal claims
- Avoiding fabricated references, data, or empirical results

## Suggested Use

Example prompt:

```text
Use $economics-empirical-research-workflow to help me design an empirical economics paper on [topic], including research question, literature map, data structure, variables, identification strategy, and writing plan.
```

Another example:

```text
Use $economics-empirical-research-workflow to review my regression results and help me write the empirical results section with evidence chains and cautious causal language.
```

## Notes

This skill does not replace domain judgment. It is designed to help structure research workflows, document assumptions, verify sources, and make the research process more transparent and reproducible.
```
