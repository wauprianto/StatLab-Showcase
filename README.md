# StatLab | Applied Statistics Workspace

**Make statistical analysis interpretable, reproducible, and approachable.**

Portfolio case study of a web-based statistical analysis workspace for students, researchers, educators, and practitioners.

> **Public showcase · Private implementation.** This repository only contains public-facing product documentation and synthetic examples, not source code.

## Problem & approach

Choosing the right statistical test and correctly interpreting uncertainty can be challenging. StatLab organizes data preparation, descriptive analysis, test selection, model diagnostics, and reporting in a single analytical workflow.

## Capabilities

| Area | What the project demonstrates |
| --- | --- |
| Data workspace | Import tabular data, clean and explore variables |
| Descriptive statistics | Summaries, distributions, plots and missing values |
| Hypothesis testing | Parametric and nonparametric test selection |
| Regression | Model estimation, diagnostics and interpretation |
| Advanced analytics | Correlation, multivariate methods and exploratory modeling |
| Reporting | Clear results, assumptions and export-oriented reports |
| AI assistance | Assistance interpreting statistical output; results require review |

## Conceptual workflow

```mermaid
flowchart LR
    A[Tabular data] --> B[Preparation]
    B --> C[Explore and check assumptions]
    C --> D[Select statistical method]
    D --> E[Estimate and visualize]
    E --> F[Interpret and report]
```

*Illustrative analytical workflow, not a deployment blueprint.*

## Example statistical scenario

Synthetic measurements for two independent groups:

- Group A: 4, 5, 6, 7, 8
- Group B: 5, 6, 7, 8, 9

| Metric | A | B |
| --- | ---: | ---: |
| Sample size | 5 | 5 |
| Mean | 6 | 7 |
| Sample standard deviation | 1.58 | 1.58 |

Illustrative Welch two-sample t-test: estimated mean difference (A − B) = -1; t = -1.00, df = 8, two-sided p ≈ 0.347. At a 5% significance level, fail to reject equal population means. The small sample limits confidence; this is not evidence that the groups are equivalent.

## Technology & skills

- React, TypeScript, Node.js and Express
- Python-assisted statistical computing and analytical visualization
- PostgreSQL, Supabase, and SQLite
- Data validation, model diagnostics, reproducible reporting and Docker

## Project status

Active development. The source application remains private. No public interactive demo or production-readiness claim is included.

[Additional illustrative case study](CASE_STUDY.md) · [Developer portfolio](https://github.com/wauprianto)
