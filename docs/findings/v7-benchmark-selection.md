---
title: "V7 Benchmark Selection — Headroom AND Differential-Mechanism Fit"
tags: [finding, v7, headroom, saturation, evalplus, calibrated-verdict]
---

# V7 Benchmark Selection — Headroom *and* Differential-Mechanism Fit

<!-- material/tags -->

!!! warning "Selection methodology — no efficacy results yet"
    This page records **how** the v7 confirmatory benchmark suite was chosen (the Phase B→C
    boundary, 2026-06-30). The generator-in-the-loop experiment has **not** run; **no** claim
    about whether the calibrated verdict helps is made here. Numbers below are *headroom
    scouting* (a design input), not the pre-registered confirmatory gate.

!!! note "Low-N caveat"
    Headroom numbers here are first-measurement, low-N, one model (Haiku-4.5):
    EvoEval *n*=15, MBPP+ *n*=36, HumanEval+ *n*=65, BCB-Hard *n*=5. **Directional, not robust** —
    they decide benchmark *viability*, not effect sizes.

**Status:** Selection in progress · v7 · 2026-06-30
**Component:** [Tasks & Benchmarks](../components/tasks-and-benchmarks.md)
**Severity:** Insight (methodology) — benchmark-selection rationale, not an efficacy result

## The recurring blocker, restated

Saturation killed four prior iterations: a Haiku-class generator solves easy hand-rolled
tasks at best-of-K ≈ 1.0, leaving no residual headroom to improve, so "does the verifier
help?" dissolves into ceiling ties. The v7 strategic reset reframed the problem —
**saturation is a property of the *test*, not the model** — so the fix is to keep the
capable generator (Haiku-4.5) and pose genuinely harder, *documented* problems rather than
swap in a weaker model. See [EvalPlus MBPP+ Saturated for Haiku](evalplus-mbpp-saturated.md).

## The two-axis fit test (the keystone refinement)

v7 surfaced a **second** requirement that headroom alone does not capture. The verifier's
central contribution is a **calibrated, non-binary verdict** computed from a **differential**:
run a reference solution and a candidate on inputs sampled from a distribution *D*, compare
outputs, and estimate the candidate's failure probability θ (see
[Calibrated Verdict](../decisions/v5-calibrated-verdict.md)). For a benchmark to *exercise*
that mechanism it must satisfy **both**:

- **R1 — pure function with clean input→output.** `ref(x)` vs `cand(x)` must be a meaningful
  comparison. Functions that act by *side effect* (write a file, move a file, draw a plot),
  tested via mocks, fail R1 — there is no return value to differentiate.
- **R2 — rich, samplable input distribution *D*.** The sequential test of θ needs many
  *distinct* inputs. A fixed ~5-input test set collapses the verdict to ≈binary, so the
  calibrated signal cannot carry more information than plain pass/fail test feedback.

Headroom decides whether there is *room to improve*; **R1 + R2 decide whether the calibrated
verdict can be exercised at all.** A confirmatory benchmark must pass all three.

## Results (Haiku-4.5, measured this session)

| Benchmark | Headroom (scouting) | R1 pure | R2 rich *D* | Verdict |
|---|---|---|---|---|
| **EvalPlus MBPP+** | 7/36 in-band (~19%) | ✓ | ✓ — base+plus augmented inputs | **Confirmatory #1** |
| **EvoEval_difficult** | in-band confirmed (see below) | ✓ (~97%) | ✓ — `get_evo_eval().inputs`, ~50/problem | **Confirmatory #2** |
| EvalPlus HumanEval+ | **0/65 in-band** (58 saturated, 7 floored) | ✓ | ✓ | **Excluded** — saturates for Haiku |
| BigCodeBench-Hard | has headroom (~22–28% pass@1 tier) | ✗ effectful | ✗ ~5–6 fixed mock inputs | **Demoted** → descriptive only |
| LiveCodeBench | — | ✗ no executable ref twin | ✗ stdin/stdout opaque grammars | **Rejected** |

## Why BigCodeBench-Hard was demoted *despite* having headroom

BCB-Hard is the cautionary case that motivated the two-axis test. A surface headroom smoke
looked promising, but the adapter analysis showed it cannot exercise the calibrated verdict:
its functions are **effectful** (create/delete files, move files, K-means + plot) tested via
mocks (R1 ✗), and each problem ships only **~5–6 hand-written, non-expandable** test inputs
(R2 ✗). With *D* that small the sequential estimate of θ degenerates toward the exact oracle —
the calibrated signal ≈ binary — so BCB cannot test the calibration hypothesis. A *clean*
re-measure (per-test-rate metric, robust extraction, 120 s ML timeout, canonical-solution
controls) confirmed the muddy picture: **1/5 in-band**, the rest split across saturated,
floored, harness-artifact, and extraction-fail. **Headroom is necessary but not sufficient.**
BCB-Hard is retained only as a possible *descriptive* external-validity datapoint on binary
CEGIS — never in the confirmatory pool.

## EvoEval — the structurally-correct second benchmark

[EvoEval](https://github.com/evo-eval/evoeval) evolves the 164 HumanEval problems into harder
variants. EvoEval_difficult is a clean fit: ~97% of problems are **pure** transformations with
an executable `canonical_solution` (R1 ✓), and — the load-bearing find — the native
`get_evo_eval()` API exposes an **`inputs`** field of pre-generated inputs (~50 per problem for
Difficult, ~770 for Subtle), giving a rich samplable *D* for free (R2 ✓). *(The HuggingFace
`load_dataset` view hides `inputs`, which is why earlier surveys mistakenly thought EvoEval had
none.)* It runs Docker-free on Windows, Apache-2.0.

Because it is HumanEval-derived and Haiku saturated HumanEval+, headroom had to be **measured**,
not assumed. A differential-vs-canonical probe over the native inputs (validated by a self-test:
the canonical solution matches itself on 100% of inputs) found a clear spread — Haiku writes
mostly-correct code that fails some edge inputs (the *ideal* competent-but-edge-buggy regime,
e.g. one problem at 93% mean input-pass-rate with **no** candidate fully solving it). Over a 15-problem scouting sample (K=4): **5 in-band, 8 saturated, 2 floored — 33% in-band**, a *higher* in-band fraction than MBPP+'s ~19%. EvoEval_difficult is confirmed as confirmatory #2. *(At 33% in-band the full 100-problem pool yields ~33 in-band; if the pre-registered ≥40 floor needs more, EvoEval_subtle — richer D, ~770 inputs/problem — supplements.)*

The committed fallback chain, if EvoEval_difficult under-powers: EvoEval_subtle (≈770 inputs/
problem), then SWE-bench as a binary-only external-validity datapoint (it has guaranteed
headroom but, like BCB, fits binary CEGIS rather than the differential verdict, and needs Docker).

## Engineering-honesty notes

- The headroom probe originally had **no per-task timeout** and hung for hours on a single
  pathological task; this was fixed (Windows-safe process kill) before the large runs — see
  [Engineering Gotchas](engineering-gotchas.md).
- The EvoEval differential scorer is validated by a **canonical-as-candidate self-test** (must
  match 100%), and each candidate is scored in a timeout-bounded subprocess so a runaway
  generation cannot hang the host.

## Related

- [Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md) — the v4 policy this refines
- [EvalPlus over BIRD](../decisions/evalplus-over-bird.md)
- [V7 Generator-in-the-Loop RSI](../decisions/v7-generator-in-the-loop-rsi.md)
- [EvalPlus MBPP+ Saturated for Haiku](evalplus-mbpp-saturated.md)
- [Calibrated Verdict](../decisions/v5-calibrated-verdict.md)
