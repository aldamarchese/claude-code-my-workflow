---
paths:
  - "Slides/**/*.tex"
  - "scripts/**/*.R"
  - "scripts/**/*.do"
---

# Quality Gates & Scoring Rubrics

## Thresholds

- **80/100 = Commit** -- good enough to save
- **90/100 = PR** -- ready for deployment
- **95/100 = Excellence** -- aspirational

## Stata Do-Files (.do)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Syntax error / file aborts | -100 |
| Critical | Hardcoded absolute paths | -20 |
| Critical | TWFE used for staggered DiD without justification | -20 |
| Critical | Missing `vce(cluster)` where treatment is clustered | -15 |
| Major | Missing `set seed` | -10 |
| Major | No first-stage diagnostics for IV/shift-share | -10 |
| Major | Singletons not dropped in HDFE | -5 |
| Major | Tables not exported to LaTeX | -5 |
| Minor | Missing `version` pin | -2 |
| Minor | Missing `set more off` or `clear all` | -2 |
| Minor | Globals not used for paths | -2 |

## R Scripts (.R)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Syntax errors | -100 |
| Critical | Domain-specific bugs | -30 |
| Critical | Hardcoded absolute paths | -20 |
| Major | Missing set.seed() | -10 |
| Major | Missing figure generation | -5 |

## Beamer Slides (.tex)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | XeLaTeX compilation failure | -100 |
| Critical | Undefined citation | -15 |
| Critical | Overfull hbox > 10pt | -10 |

## Enforcement

- **Score < 80:** Block commit. List blocking issues.
- **Score < 90:** Allow commit, warn. List recommendations.
- User can override with justification.

## Quality Reports

Generated **only at merge time**. Use `templates/quality-report.md` for format.
Save to `quality_reports/merges/YYYY-MM-DD_[branch-name].md`.

## Tolerance Thresholds (Research)

Applied microeconomics defaults (regression tables, DiD, shift-share):

| Quantity | Tolerance | Rationale |
|----------|-----------|-----------|
| Point estimates | < 0.001 | Tight for published regression tables |
| Standard errors | < 0.005 | Accounts for minor numerical differences |
| Coverage rates | +/- 0.01 | Monte Carlo variability at B ≥ 999 reps |
