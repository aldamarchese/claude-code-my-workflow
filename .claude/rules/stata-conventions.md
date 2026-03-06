---
paths:
  - "scripts/**/*.do"
  - "scripts/**/*.ado"
  - "explorations/**/*.do"
  - "explorations/**/*.ado"
---

# Stata Code Conventions

**Standard:** Reproducible, publication-ready applied microeconomics code

---

## 1. Reproducibility Header

Every do-file must begin with:

```stata
version 17                      // pin Stata version
set more off
clear all
set seed 20240101               // YYYYMMDD format
```

Never hardcode absolute paths. Use globals:

```stata
global root "/path/to/project"  // set ONCE at top of master.do
global data "$root/Data"
global output "$root/quality_reports/replications"
```

All other scripts call `do "$root/scripts/00_globals.do"` to load paths.

---

## 2. Do-File Organization

```
scripts/
├── 00_globals.do       # paths + version + seed
├── 01_clean.do         # raw → analysis data
├── 02_analysis.do      # regressions, DiD, etc.
├── 03_figures.do       # plots (exported to Figures/)
└── 04_tables.do        # regression tables → LaTeX
```

Each file: load data, do ONE thing, save output, exit cleanly.

---

## 3. Output Standards

**Regression tables:** use `esttab` (preferred) or `outreg2`

```stata
eststo clear
eststo m1: reg y x1 x2, vce(cluster id)
eststo m2: reg y x1 x2 x3, vce(cluster id)
esttab m1 m2 using "$output/table1.tex", ///
    replace booktabs label se star(* 0.10 ** 0.05 *** 0.01) ///
    title("Main Results")
```

Always export to `LaTeX` for Beamer inclusion.

---

## 4. DiD Conventions

### Clean DiD (two periods, two groups)
```stata
reg y treated##post controls, vce(cluster id)
```

### Staggered DiD — use `csdid` (Callaway-Sant'Anna)
```stata
ssc install csdid
csdid y controls, ivar(id) time(t) gvar(first_treat) method(dripw)
csdid_plot  // plot dynamic ATTs
```

**Parallel trends check (visual + pre-trend test):**
```stata
// Event-study specification
csdid y, ivar(id) time(t) gvar(first_treat) notyet
csdid_estat pretrend   // formal pre-trend test
```

**Never** use TWFE without checking for treatment effect heterogeneity in staggered designs.
Flag if `estat teffects` (TWFE decomposition) shows negative weights.

---

## 5. Shift-Share (Bartik) Conventions

### Instrument construction
```stata
// ssaggregate (Borusyak-Hull-Jaravel)
ssc install ssaggregate
ssaggregate y x [aw=emp_share], n(industry) l(location) t(year) ///
    controls(controls)
```

### Diagnostics (required before any 2SLS)
```stata
// First-stage F-statistic (should exceed 10, prefer Montiel-Pflueger)
ivreg2 y (x = bartik) controls, robust first
// Rotemberg weights: check that dominant industries are plausible
// Overid test if multiple instruments
```

**Document** the assumed exogeneity condition in a comment block for every shift-share specification.

---

## 6. Common Pitfalls

| Pitfall | Impact | Prevention |
|---------|--------|------------|
| Forgetting `vce(cluster id)` | Wrong SEs | Always cluster at treatment unit |
| `areg` with few clusters | Biased SEs | Use `reghdfe` with `vce(cluster)` |
| Singletons in FE | Inflated precision | Use `reghdfe, dropsingleton` |
| TWFE with staggered treatment | Biased ATT | Use `csdid` or `did_imputation` |
| `.dta` version mismatch | File won't open | `saveold` for sharing with older Stata |
| Globals not set before sourcing | Missing path error | Always run `00_globals.do` first |
| `set seed` after `clear all` | Seed reset | Set seed AFTER `clear all` |

---

## 7. `reghdfe` vs `areg`

Prefer `reghdfe` for high-dimensional FE:

```stata
ssc install reghdfe ftools
reghdfe y x controls, absorb(id year) vce(cluster id)
```

`areg` is fine for single FE with large datasets if `reghdfe` is unavailable.

---

## 8. Do-File Checklist

```
[ ] version + set more off + clear all + set seed at top
[ ] All paths via globals (no hardcoded paths)
[ ] Cluster SEs at treatment unit level
[ ] Staggered DiD: csdid not raw TWFE
[ ] Shift-share: first-stage F + Rotemberg weights documented
[ ] Tables: esttab → LaTeX, saved to quality_reports/replications/
[ ] Figures: graph export to Figures/ in .pdf or .eps
[ ] File ends with log close (if logging)
```
