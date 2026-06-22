---
title: "Adopt a Documented Benchmark"
tags: [v4, benchmark, headroom, saturation, calibration, decision]
---

# Adopt a Documented Benchmark

!!! warning "Adopted — result pending"
    This v4 decision changed the task-selection *policy*. The concrete benchmark it led to
    (EvalPlus MBPP+) then **saturated** the calibration gate, and the downstream result is
    unproven. See [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md).

**Status:** Adopted (result pending)
**Date/version:** v4 · 2026-06-20→21

## Context

The single most stubborn blocker across v1→v3 was **task saturation**: every hand-rolled
task (`csvnorm` in v1/MVP, `mini_sql` in v2/v3) saturated best-of-K for a Haiku-class
model. With no residual headroom, "depth>breadth" and "RSI is real" became *untestable* —
the claims kept dissolving into ceiling-ties (`runs/v3/REPORT.md`).

A 98-agent adversarially-verified deep-research pass concluded the fix is to **adopt a
published execution-grounded benchmark with proven in-band small-model headroom**
(~0.30–0.70 pass-rate) rather than keep authoring tasks that the author cannot guarantee
will land in-band. An earlier (2026-06-20) benchmark survey had reached a compatible
conclusion: standard suites *hide* residual error (EvalPlus drops pass@k by 19–29 pts when
edge cases are added), so the missing ingredient was documented headroom plus an
edge-augmented oracle.

## Options

| Option | Headroom evidence | Why kept / rejected |
|---|---|---|
| **Adopt a documented benchmark** (chosen policy) | published small-model pass-rates in-band | Stops the recurring saturation gamble; headroom is documented, not hoped-for. Candidates: BIRD-SQL, EvalPlus, BigCodeBench. |
| Author another bounded custom task | none until measured | **Rejected** — this is exactly what kept saturating; the author cannot reliably pre-calibrate a fresh task into the 0.30–0.70 band. |
| Spider 2.0 | refuted | **Rejected** — *floor*-saturates (small models ~5–13% → diffuse, non-localizable failures); the opposite-but-equally-untestable trap. |

## Decision

**Adopt a documented, execution-grounded benchmark with proven in-band headroom — never
hand-roll another task — and always calibrate the actual Haiku best-of-K before
committing.** The research ranked BIRD-SQL top (sqlite oracle, reuses the project's SQL
machinery), with EvalPlus (most bounded/cheap) and BigCodeBench (richest edge structure)
as alternatives.

A standing rule rides along: **do not trust the documented headroom un-checked.** The
published bands are dated (2023–2024 models) and best-of-K inflates pass rates, so the
real risk is drifting *toward* the ceiling, not flooring. Calibration against the real
generator is mandatory — operationalized as the
[v4 Two-Part Calibration Gate](v4-two-part-calibration-gate.md).

## Consequences

- The policy directly produced two follow-on decisions: the concrete benchmark pick
  ([EvalPlus over BIRD](evalplus-over-bird.md) — fit-to-verifier flipped the top pick from
  BIRD to EvalPlus) and the gate that checks it
  ([v4 Two-Part Calibration Gate](v4-two-part-calibration-gate.md)).
- The "calibrate before committing" rule paid off immediately: the gate caught that
  **MBPP+ saturated** Haiku-4.5 (mean best-of-K 0.969), exactly the failure this policy
  was meant to prevent — and returned ESCALATE rather than wasting an experiment
  ([EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md)).
- The pre-registered escalation ladder is documented-benchmark-only: MBPP+ hardest slice →
  **BigCodeBench-Hard** (same function-synthesis shape, deeper headroom) — never a relapse
  to an un-calibrated custom task.

## Sources

- `~/.claude/.../memory/documented-benchmark-for-headroom.md` — the adopt-don't-author
  policy + the BIRD/EvalPlus/BigCodeBench ranking + Spider-2.0 refutation.
- `docs/superpowers/research/2026-06-20-benchmark-replacement-for-csvnorm.md` — the earlier
  survey (standard suites hide residual error; calibrate the band directly; 14/25 claims
  killed under verification).
- `runs/v3/REPORT.md` — the recurring-saturation lesson that motivated the policy.

## Related

- Decision: [EvalPlus over BIRD (v4)](evalplus-over-bird.md) · [v4 Two-Part Calibration Gate](v4-two-part-calibration-gate.md) · [csvnorm as First Target](csvnorm-first-target.md) · [mini_sql Escalation](mini-sql-escalation.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- Component: [Tasks & Benchmarks](../components/tasks-and-benchmarks.md) · [v4 Calibration Gate](../components/calibrate-v4.md)
- Finding: [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) · [BIRD Gold-SQL Noise](../findings/bird-gold-sql-noise.md)
