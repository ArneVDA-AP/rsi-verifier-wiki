---
title: "EvalPlus MBPP+ Saturated for Haiku"
tags: [v4, evalplus, mbpp-plus, calibration, saturation, headroom, finding]
---

# EvalPlus MBPP+ Saturated for Haiku

**Component:** [v4 Calibration Gate](../components/calibrate-v4.md) · [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
**Severity:** Result (the in-band calibration that escalated the v4 task search)

!!! warning "Adopted — result pending"
    This is a **v4 calibration measurement**, not a verifier result. It is the in-band
    check the project requires *before* committing a task — and it came back SATURATED.
    EvalPlus is **adopted** for v4's mutation machinery; the v4 verifier result that uses
    it is still **pending**.

!!! note "Low-N caveat"
    The calibration is **K=8, 10 MBPP+ problems, one model (Haiku-4.5)** — a small,
    fast-and-cheap probe, **directional, not robust.** It establishes a task-fit signal,
    not a benchmark-grade pass-rate.

## What happened

Before adopting EvalPlus MBPP+ as the v4 headroom task, the project ran the
[two-part calibration gate](../decisions/v4-two-part-calibration-gate.md): does a Haiku-4.5
best-of-K land in the **0.30–0.70** headroom band with non-degenerate variance? The
measurement (`runs/v4/calib/evalplus_calibration.json`, K=8, 10 problems):

| metric | value |
|---|---|
| mean best-of-K | **0.969** |
| median best-of-K | 1.0 |
| fraction of problems in-band | **0.1** (only 1 of 10) |
| mean per-problem variance | **0.0044** |
| Gate A (headroom) | **FAIL — SATURATED (> 0.70)** |
| Gate B (variance) | **FAIL — degenerate (≤ 0.01)** |
| decision | **ESCALATE** |

Per-problem: **9 of 10** hit best-of-K = 1.0, and **6** of those have exactly zero
variance (Mbpp/100, 245, 721, 239, 129, 123). Only **Mbpp/468** sits in band (best-of-K =
0.690, the only problem with substantial residual failure). The other three ceiling
problems reach best-of-K = 1.0 despite non-zero variance from a few low samples (Mbpp/306
var 0.024, Mbpp/622 var 0.0029, Mbpp/247 var 3.8e-5).

**Both gates fail → ESCALATE.** Haiku-4.5 saturates the MBPP+ calibration pool.

## Root cause

Haiku-4.5 is **markedly stronger than the leaderboard anchor.** The prior deep-research
pass (`docs/superpowers/research/2026-06-21-evalplus-headroom.json`, 97 agents,
adversarially verified) had flagged this exact risk: the documented EvalPlus headroom
anchors on the **old claude-3-haiku** (Mar 2024, MBPP+ 68.8 pass@1), not a Haiku-4.5-class
model. The research **predicted** that best-of-K would likely push a Haiku-4.5-class
generator toward/into saturation — and explicitly told the project to **calibrate
in-band before committing** (the recurring "hand-rolled tasks saturate" trap, here
inherited even by a *documented* benchmark). The calibration confirmed the prediction:
mean best-of-K 0.969, well above the 0.70 ceiling.

This is the **third time** task saturation has blocked a Haiku-class measurement (csvnorm
in MVP, mini_sql in v2/v3, now MBPP+) — see
[the depth bet's recurring confound](v3-claim1-null.md).

## Resolution / workaround

The calibration's own decision_reason sets the path: *"Escalate to MBPP+ hardest-slice,
then BigCodeBench-Hard if still saturated."* The deep-research pass independently
recommended the same escalation ladder:

- **BigCodeBench / BigCodeBench-Hard** is the correct **same-shape** escalation
  (single function, docstring-specified, execution-tested, pass@1) with a structurally low
  ceiling — even frontier models reach only ~60% Complete; Claude-3.5-Haiku sits at
  34.5 / 25.7 on the Hard subset, giving durable headroom.

Despite the saturation, EvalPlus is **still adopted** for v4's mutation-testing machinery
([EvalPlus over BIRD](../decisions/evalplus-over-bird.md)) because its **ground-truth
solutions are clean and curated** — a trustworthy mutatable reference, unlike
[BIRD's noisy gold SQL](bird-gold-sql-noise.md). The v4 smoke A/B in fact ran on EvalPlus
MBPP problems ([v4 Directed-vs-Passive Smoke Null](v4-ab-smoke-null.md)). Saturation hurts
the *best-of-K depth-vs-breadth* test, not the *mutation-score* test, which is what v4's
active-search experiment measures.

## Lessons

- **Even a documented benchmark must be calibrated in-band.** EvalPlus has *documented*
  small-model headroom, yet Haiku-4.5 saturated it — the leaderboard anchor was a weaker
  model. Adopting a published benchmark does not skip the calibration gate.
- **Calibrate cheaply, fail fast.** A K=8 × 10-problem probe (~18 min) caught the
  saturation before any expensive verifier run was wired to MBPP+. This is the gate working
  as designed.
- **"Saturated for depth-vs-breadth" ≠ "useless".** A clean, curated reference is valuable
  for mutation testing even when best-of-K saturates — separate the task's *headroom*
  property from its *reference-quality* property.

## Related

- [v4 Calibration Gate](../components/calibrate-v4.md) — the `calibrate_v4` harness that produced this.
- [v4 Two-Part Calibration Gate](../decisions/v4-two-part-calibration-gate.md) — the headroom+variance gate definition.
- [EvalPlus over BIRD (v4)](../decisions/evalplus-over-bird.md) · [Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md)
- [BIRD Gold-SQL Noise](bird-gold-sql-noise.md) — why EvalPlus was adopted despite saturating.
- [v4 Directed-vs-Passive Smoke Null](v4-ab-smoke-null.md) — the v4 A/B that ran on EvalPlus MBPP.
- [v3 Claim-1 (Depth>Breadth) Null](v3-claim1-null.md) — the prior task-saturation confound.
- [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
- [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md) — where MBPP+ sits in the task ladder.

## Sources

- `runs/v4/calib/evalplus_calibration.json` — K=8, 10 problems; mean best-of-K 0.969; Gate A/B FAIL; decision ESCALATE.
- `docs/superpowers/research/2026-06-21-evalplus-headroom.json` — the deep-research pass that predicted the saturation risk and set the BigCodeBench escalation.
