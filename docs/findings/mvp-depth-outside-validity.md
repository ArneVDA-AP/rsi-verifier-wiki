---
title: "MVP Depth Tested Outside Validity"
tags: [claim1, depth-vs-breadth, near-ceiling, headroom, weak-oracle, finding]
---

# MVP Depth Tested Outside Validity

**Component:** [CEGIS Loop](../components/cegis-loop.md) · [Tasks & Benchmarks](../components/tasks-and-benchmarks.md)
**Severity:** Insight

The MVP's headline bet — *depth (verify-refine) beats breadth (best-of-K) at equal budget* —
returned a **FAIL**, but it is an **honest, trustworthy FAIL that proves nothing about the
bet**: the test was run **outside its validity region**. `csvnorm` was near-ceiling for Haiku,
so there was no residual headroom for depth to recover, and the gradient was
[coarse](mvp-coarse-gradient-rung1.md). Both conjuncts of the conditional failed at once.

## What happened (the numbers)

Gate 3 (`runs/REPORT.md`): best-of-K **0.986** vs verify-refine **0.943** (N=5). Breadth
nominally "won," but look at the band — both arms sit at **~0.94–0.99 edge-pass-rate**. This
is a **near-ceiling** task. `verify_refine` had essentially no room to climb because the
single-shot candidates were already almost perfect, and every verify-refine trial
`exhausted` its budget without converging.

## Root cause

Two things made the result uninterpretable as a test of the bet:

1. **No residual headroom.** best-of-K at ~0.99 means there is almost nothing left for
   iterative refinement to fix — depth can only "win" when single-shot leaves real defects on
   the table. `csvnorm`'s ~0.99 ceiling is most likely a **weak-oracle artifact**: the
   report notes EvalPlus-style edge-augmentation drops pass@k by 19–29 points even for GPT-4,
   suggesting the frozen 26-test oracle simply was not catching the edge cases that would
   separate the arms.
2. **Coarse gradient.** Even where there *was* a defect to fix, `falsify` returned a
   suite-level summary, not a localized input — see [MVP Falsify Stalls at Coarse
   Rung-1](mvp-coarse-gradient-rung1.md).

The premise, re-scoped by two adversarially-verified deep-research passes (`runs/REPORT.md`
Premise update):

> **Depth > breadth IFF residual-headroom remains AND the falsifier returns a localized
> (input-level) gradient.**

The MVP data is *consistent with both conjuncts failing at once* — so the MVP **tested the bet
outside its validity region**. It neither confirmed nor refuted depth-vs-breadth; it
established that `csvnorm` + a coarse gradient is the wrong place to ask the question.

## Resolution / workaround

Two of the four iteration-2 plan items target exactly this (`runs/REPORT.md` Iteration-2
plan):

- **Re-measure depth-vs-breadth against the stronger checker** on a **headroom task** in the
  **~30–70% Haiku best-of-K band** before concluding `csvnorm` is saturated. This motivated
  the move off hand-rolled `csvnorm` toward documented, headroom-bearing benchmarks — see
  [Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md) and the v4
  [EvalPlus over BIRD](../decisions/evalplus-over-bird.md) calibration.
- **Re-architect `falsify`** so the localized gradient is available (resolves the second
  conjunct).

## Lessons

- **A near-ceiling task cannot test depth-vs-breadth.** If best-of-K is already ~0.99, you are
  measuring noise at the ceiling, not the lever. Calibrate the task's headroom band *first*.
- **State the validity region before reading the verdict.** "Depth lost" is meaningless until
  you know whether the precondition (headroom + localized gradient) held — here neither did.
- **A weak oracle inflates the ceiling.** The likely `csvnorm` ceiling is an artifact of an
  oracle too weak to expose edge cases, not evidence the task is genuinely easy.

!!! note "Low-N caveat"
    First-measurement, low-N result: N=5 trials, one task (`csvnorm`), one model (Haiku-4.5).
    The depth result reflects *this implementation's* coarse gradient on a near-ceiling task,
    not depth-vs-breadth in general. Directional, not robust.

## Related

- [Concept: Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) · [Concept: Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Concept: Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Concept: CEGIS](../concepts/cegis.md)
- [Component: CEGIS Loop](../components/cegis-loop.md) · [Component: Oracle Harness](../components/oracle-harness.md) · [Component: Tasks & Benchmarks](../components/tasks-and-benchmarks.md)
- [Finding: MVP Falsify Stalls at Coarse Rung-1](mvp-coarse-gradient-rung1.md) — the second failed conjunct.
- [Finding: EvalPlus MBPP+ Saturated for Haiku](evalplus-mbpp-saturated.md) — the recurring saturation problem, re-confirmed on a documented benchmark.
- [Decision: csvnorm as First Target](../decisions/csvnorm-first-target.md) · [Decision: Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md)
