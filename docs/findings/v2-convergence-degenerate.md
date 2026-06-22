---
title: "v2 Convergence Degenerate (0/0)"
tags: [v2, convergence, gradient-granularity, jha-seshia, mini-sql, proxy-metric, finding]
---

# v2 Convergence Degenerate (0/0)

**Component:** [CEGIS Loop](../components/cegis-loop.md) · [Falsifier (multi-rung)](../components/falsifier.md) · [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
**Severity:** Insight

The v2 granularity A/B was built precisely to answer the **convergence-efficiency** question
that CEGIS theory leaves open — *does a finer counterexample converge in fewer iterations?* —
and the answer is: **the run could not measure it.** Nothing converged. `convergence_rate` was
**0.0 in both arms** (0/0), so the literal iteration-count question remains **open after** v2,
exactly as it was before.

## What happened (the numbers)

The A/B ran on **mini_sql** (trusted oracle = stdlib `sqlite3`) at budget M=4, N=4 trials
(`runs/v2/results.json`, `runs/v2/REPORT.md`). Both arms — coarse (suite-level signal) and
minimal (concrete input signal) — reported:

| arm | convergence-rate within M | median rounds (converged) | mean final edge-pass-rate |
|---|---|---|---|
| coarse (suite-level) | **0.0** | n/a — none converged | 0.6167 |
| minimal (input-level) | **0.0** | n/a — none converged | 0.8000 |

**Zero of 8 arm-runs** reached full not-falsified convergence in M=4 (every run is
`status: "exhausted"`, `converged: false` in `results.json`). mini_sql is simply hard for
Haiku at this budget.

The metric that *did* discriminate was **final edge-pass-rate at a fixed budget** — minimal
0.80 vs coarse 0.62, Δ **+0.18**. But that is a **proxy** for efficiency, not the literal
"fewer iterations to converge."

## Root cause

The intended discriminating metrics — `convergence_rate` and `rounds-to-converge` — are
**degenerate (0/0)** because the denominator (runs that converged) was empty. With a task hard
enough that nothing fully converges in M=4, there are no "rounds-to-converge" to compare, and
"fraction converged" is 0 in both arms by construction. So the experiment fell back to its
proxy: final quality at a fixed call budget.

This is a **measurement-regime mismatch**, not an instrument failure. The instrument is valid —
the two arms **demonstrably diverged on 2/4 trials**, so `gradient_mode` is not a no-op. The
problem is only that M=4 on a hard task leaves the literal convergence question unobservable.

The theory at stake (`docs/superpowers/research/2026-06-20-findings-interpretation.md`):
Jha-Seshia 2014 prove **MinCEGIS = CEGIS in power** but leave convergence **efficiency /
iteration-count explicitly open** — and this v2 run was the experimental probe of that open
question. The probe ran; the answer did not resolve.

## Resolution / workaround

The v3 go/no-go (`runs/v2/REPORT.md`) makes "make convergence measurable" the first mandate:
scale N (≥12) and **either raise M (≥8) or redefine convergence as `edge-pass-rate ≥ τ`** so
rounds-to-converge stops being degenerate; also **persist per-round histories** and report a
**paired statistic**. v3 ran the powered-up version — and the literal convergence-efficiency
question *still* did not resolve cleanly (see [v3 Claim-1 Null](v3-claim1-null.md)), keeping
[Granularity → Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md)
genuinely open.

## Lessons

- **A degenerate metric is not a null result — it is a non-measurement.** 0/0 convergence does
  not say "granularity does not help"; it says the run never entered the regime where the
  metric is defined. Report the proxy, but never let it stand in for the open question.
- **Pick the budget/task so the metric you care about is observable.** If you want
  rounds-to-converge, the budget must be large enough (or τ-convergence loose enough) that
  things actually converge.
- **A valid instrument can still produce an unanswered question.** The arms diverged, so the
  dial works — but the headline metric stayed undefined. Separate "is the instrument valid"
  from "did the experiment resolve."

!!! note "Low-N caveat"
    First-measurement, low-N result: v2 N=4 trials, one task (mini_sql), one model (Haiku-4.5).
    Directional, not robust.

## Related

- [Concept: Granularity → Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md) · [Concept: Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Concept: CEGIS](../concepts/cegis.md) · [Concept: Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- [Component: CEGIS Loop](../components/cegis-loop.md) · [Component: Falsifier (multi-rung)](../components/falsifier.md) · [Component: Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
- [Finding: v2 Signal Weak / One-Trial-Deep](v2-weak-one-trial-signal.md) — the sibling caveat on the proxy metric that *did* register.
- [Finding: v3 Claim-1 (Depth>Breadth) Null](v3-claim1-null.md) — the powered-up re-run.
- [Decision: Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md) · [Decision: mini_sql Escalation](../decisions/mini-sql-escalation.md)
