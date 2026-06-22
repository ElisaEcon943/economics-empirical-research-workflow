# Audit, Sources, And Anti-Hallucination Rules

Use this reference whenever a task involves literature, factual claims, policies, data, variables, regressions, manuscript claims, or presentation conclusions.

## Source Priority

1. User-provided files: papers, drafts, notes, datasets, code, regression outputs, PPTs.
2. User-provided reference libraries: Zotero/EndNote/RIS/BibTeX, reading notes, citation banks.
3. Academic databases and journal sources: CNKI/CSSCI/CSCD, Web of Science, Scopus, SSCI/SCI, journal pages, DOI pages.
4. Working papers: NBER, SSRN, IZA, CEPR, RePEc.
5. Official data/policy sources: statistical bureaus, ministries, government websites, international organizations.
6. General webpages/news: background only unless independently verified.

If a literature item, policy, coefficient, sample size, or variable definition cannot be confirmed, mark it as `To verify` or `待核验` instead of inventing details.

## Evidence Chain Format

Use this compact format for important outputs:

```text
Evidence:
- User file: [filename], section/table/page if known
- Data file: [dataset], variable/field
- Code file: [script], function/step
- Literature: [Author, Year]
- Policy/source: [institution, document, date]

Fact:
- ...

Inference:
- ...

Recommendation:
- ...

To verify:
- ...
```

## Fact / Inference / Recommendation / To Verify

- `Fact`: directly supported by a source, dataset, code, table, or user file.
- `Inference`: economic interpretation based on facts.
- `Recommendation`: writing, modeling, variable, or presentation advice.
- `To verify`: unresolved claims, missing sources, ambiguous code paths, or uncertain data definitions.

Example:

```text
Fact: Table 5 shows a positive and significant coefficient for the key variable.
Inference: This supports the proposed mechanism, but does not by itself prove causality.
Recommendation: Write "supports the mechanism" rather than "proves the mechanism."
To verify: Confirm whether the variable was winsorized.
```

## Research Logs

For substantial or iterative projects, create/update these logs.

### research_log.md

```markdown
## YYYY-MM-DD

### Task
### Input Files
### Actions Taken
### Output Files
### Key Decisions
### Evidence Sources
### Open Questions
### Next Steps
```

### data_cleaning_log.md

```markdown
## Dataset Name / Version

### Raw Source
### Time Range
### Unit of Observation
### Initial Sample Size
### Cleaning Steps
### Deleted or Excluded Observations
### Missing Value Treatment
### Outlier Treatment
### Variable Construction
### Output Dataset
### Remaining Risks
```

### specification_search_log.md

| ID | Dependent Variable | Key Variable | Model | Sample | Lag | Controls/FE | Result | Keep? | Reason |
|---|---|---|---|---|---|---|---|---|---|

Record failed or discarded specifications when they affect final variable choice, model choice, or interpretation.

## Hard Rules

Never:

- Invent literature, policies, datasets, variables, coefficients, tables, sample sizes, or results.
- Attribute a claim to a paper unless confirmed from the paper or a reliable source.
- Turn exploratory correlations into causal claims.
- Choose variables only because they are significant.
- Hide important failed variable or model attempts.
- Use text-mined or AI-classified variables as ground truth without noting validation and limitations.
- Mix variable definitions or sample scopes without explaining the change.
- State that a mechanism is proven when only indirect evidence is available.

