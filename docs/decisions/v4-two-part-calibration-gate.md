---
title: "v4 Two-Part Calibration Gate"
tags: [v4, calibration, headroom, gate, evalplus, decision]
---

# v4 Two-Part Calibration Gate

!!! warning "Adopted — result pending"
    This is a v4 build decision. The gate ran and returned **ESCALATE** (MBPP+ saturated);
    the downstream active-search result is unproven — see
    [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md).

**Status:** Implemented
**Date/version:** v4 Phase 0.3 · 2026-06-21 · git `2a9fd71`

## Context

Every iteration v1→v3 stumbled on the same thing: the task **saturated** best-of-K for a
Haiku-class model, leaving no residual headroom, so "depth>breadth" and "RSI" became
untestable (`runs/v3/REPORT.md`). The v4 lesson, written into the plan as a hard rule, is
**do not build any experiment until a task with measured in-band headroom is confirmed**
(`docs/superpowers/plans/2026-06-21-rsi-verifier-v4.md`, Phase 0).

An adversarial review (`wds4a6mg0`) flagged that **headroom alone is insufficient**: v3
had 4/12 trials tie at the 1.0 ceiling, and a small fixed subset can collapse the paired
test to a vector of zeros (a degenerate 0/0, the same failure mode that sank v2). So the
gate was made **two-part** — headroom *and* non-degenerate per-problem variance, both
required.

## Options

| Option | What it checks | Why kept / rejected |
|---|---|---|
| **Two-part gate: headroom ∧ variance** (chosen) | Gate A: `0.30 ≤ mean best-of-K ≤ 0.70`; Gate B: mean per-problem pass-rate variance > 0.01 | Catches both failure modes — saturation/floor *and* the ceiling-tie degeneracy that produces an all-zeros paired test. |
| Headroom only (mean best-of-K in band) | Gate A alone | **Rejected** — v3 proved a task can be "in band" on average yet collapse the paired statistic to zeros at the ceiling. |
| Trust documented leaderboard numbers | external pass@1 figures | **Rejected** — those are old `claude-3-haiku` (Mar 2024); Haiku-4.5 is markedly stronger and best-of-K inflates. Standing rule: *measure, never assume.* |

## Decision

Gate v4 on a **two-part calibration** measured locally with the real generator, before
anything downstream is built. Implemented in `verifier/calibrate_v4.py`:

- Generate **K=8** Haiku candidates per problem over a calibration pool, score each with
  the frozen oracle, and compute per-problem `best_of_k`, `mean`, and pass-rate `variance`.
- **Gate A (headroom):** `_GATE_A_LO=0.30 ≤ mean_best_of_k ≤ _GATE_A_HI=0.70`.
- **Gate B (variance):** mean per-problem variance > `_GATE_B_MIN_VARIANCE=0.01` (not all
  problems pinned at ceiling/floor).
- **Decision tree:** `PROCEED` iff A ∧ B; `ESCALATE` if `mean_best_of_k > 0.70` (saturated
  → MBPP+ hardest slice → BigCodeBench-Hard); `FLOOR` if `< 0.30`; `DEGENERATE` if A passes
  but B fails.

The controller **re-runs the calibration personally** before accepting the gate — never
trusting a subagent's "green."

## Consequences

- The gate ran on the MBPP+ calibration pool (K=8, 10 problems, Haiku-4.5) and returned
  **ESCALATE**: `mean_best_of_k = 0.969`, `mean_variance = 0.00436`, `frac_in_band = 0.10`.
  **Gate A FAILED** (`SATURATED (>0.70)`) and **Gate B FAILED** (`degenerate, var ≤ 0.01`).
  Only one problem (Mbpp/468) landed in-band. Full result:
  [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md).
- The gate did its job as a **kill-switch**: it prevented building the experiment on a
  saturated task. Per the pre-registered tree, the next move is BigCodeBench-Hard, not BIRD.
- The smoke A/B that *was* run (on two MBPP+ problems) inherits the unresolved headroom
  caveat — its null is uninformative about the thesis, exactly as the gate predicted (see
  [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)).

## Sources

- `verifier/calibrate_v4.py` — the two-part gate implementation (`_compute_agg`, gate
  thresholds, decision tree).
- `runs/v4/calib/evalplus_calibration.json` — the gate's actual output (decision=ESCALATE).
- `docs/superpowers/plans/2026-06-21-rsi-verifier-v4.md` — Task 0.3 (the gate spec, review
  `wds4a6mg0` variance-gate addition).

## Related

- Component: [v4 Calibration Gate](../components/calibrate-v4.md) · [Tasks & Benchmarks](../components/tasks-and-benchmarks.md)
- Decision: [EvalPlus over BIRD (v4)](evalplus-over-bird.md) · [Adopt a Documented Benchmark](adopt-documented-benchmark.md) · [v4: Pivot to Active Search](pivot-to-active-search-v4.md)
- Concept: [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Finding: [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)
