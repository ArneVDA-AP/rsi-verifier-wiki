---
title: "v7 — Generator-in-the-Loop RSI with Calibrated Verdict (IN PROGRESS)"
tags: [calibrated-verdict, rsi, refinement-loop, evalplus, saturation, headroom, pre-registration, reproducibility, v7, decision]
---

# v7 — Generator-in-the-Loop RSI with Calibrated Verdict (IN PROGRESS)

**Status:** Adopted — Phase B complete; Phase C (experimental results) PENDING
**Date/version:** 2026-06-29 · branch `build/v7`

!!! warning "v7 — IN PROGRESS (not yet complete; results PENDING)"
    v7 is an active milestone on branch `build/v7`. The architecture is built and committed;
    the multi-benchmark evaluation (Phase C) has **not yet run**. **No v7 experimental results
    exist.** This page documents the design, the stable build, and the honest headroom findings
    to date. All result claims are marked PENDING.

## Context

v6 delivered a calibrated, sound, graded verdict with first-class ABSTAIN — Brier-witnessed
on csvnorm (35×), AUC 0.985→1.0 on EvalPlus, directed-vs-i.i.d. p=5e-8. The one gap v6
does not close: **the verifier has never driven a real LLM generator in the loop.** MVP–v4
used mutant-stand-ins; v5/v6 used the same mutants to validate the verdict. The RSI thesis
(a *real* generator refines toward correctness under calibrated feedback) remains untested.

v7 is the generator-in-the-loop experiment: close that gap, do it on multiple benchmarks,
and produce a publication-grade paper with pre-registered hypotheses evaluated honestly.

The mission is governed by `docs/V7-MISSION-CHARTER.md`; the full scientific design is in
`docs/v7/V7-MASTER-PLAN.md`; the pre-registered hypotheses, metrics, and analysis methods
are in `docs/v7/PREREG.md`; acceptance criteria are in `docs/v7/PUBLICATION-RUBRIC.md`.

## Options

| Option | Why kept / rejected |
|--------|---------------------|
| **Generator-in-the-loop RSI with calibrated verdict (v7)** | **Chosen.** The verdict machinery is validated; the thesis is the RSI loop it drives. The calibrated possibility/necessity + ABSTAIN routing is exactly the signal a refinement loop needs. |
| **Add a learned JEPA/world-model net as the verdict** | **Rejected on evidence (v5 deep-research, 3 adversarial agents).** Dominated by exact coverage-directed search; a learned verdict sits below the execution ceiling; gets gamed; shares generator blind spots. See [JEPA/World-Model parked](jepa-world-model-parked.md). |
| **Continue deepening on mutant-stand-ins only** | **Rejected.** The flat-aggregate wall (broken by v5) was always a measurement problem; the deeper unanswered question is whether real generators benefit from calibrated feedback over binary-test feedback. |

## Decision

Run a **pre-registered, multi-benchmark, multi-arm** generator-in-the-loop experiment:

### Arms (PREREG §3, LOCKED)

- **A0 — No-feedback control:** best-of-K independent generations; no counterexample; no verdict.
- **A1 — Binary test-feedback CEGIS:** `verify_refine`; one failing oracle test drives refinement; CE bank ON.
- **A2 — Calibrated-verdict + CE-bank (full v7):** `rsi_loop`; possibility/necessity + ABSTAIN routing + banked CEs + directed search; calibrated distributional summary injected into refine prompt.
- **Ablations of A2:** −calibration (diagnosis='', verdict for ABSTAIN only), −abstain routing, −directed search, −CE bank.

### Hypotheses (PREREG §2, LOCKED)

- **H1 (sanity floor):** verifier feedback (A1 or A2) > A0 on binary oracle pass.
- **H2 (novel, high-risk):** A2 > A1 on binary oracle pass (MCID ≥ +0.05 absolute, paired). May be null — reported honestly; the framework is the primary contribution regardless.
- **H3 (efficiency — ABSTAIN routing):** A2-with-ABSTAIN reaches target correctness at lower generator-call cost than −abstain ablation.
- **H4 (search efficiency):** directed CE search surfaces falsifying inputs faster than i.i.d. on real (non-mutant) candidates.

Family-wise error controlled by Holm–Bonferroni at α=0.05. Paired Wilcoxon + bootstrap 95% CI.

### Generator choice (rev.3, 2026-06-30 — Haiku-4.5 primary; design input from in-band headroom, PREREG §1/§6)

!!! warning "Superseded direction corrected"
    An earlier rev.2 made a **local ollama model the primary generator**. That is **superseded.**
    Two independent reasons: (i) no local model tested (gemma4:e4b/e2b, qwen3.5:9b) cleared the
    in-band headroom band — they floored; and (ii) Haiku-4.5's apparent saturation is a property
    of *easy* benchmarks, **not of the model**. The fix for the recurring "no-headroom" confound
    is the **difficulty of the test set, not the generator**.

The **primary generator is Claude Haiku-4.5** (`claude -p`), selected scientifically for headroom,
never cost. Haiku saturates easy suites (HumanEval+ measured **0/65 in-band**; easy MBPP+ best-of-K
≈ 1.0) but sits in the competent-but-edge-buggy regime on harder slices (MBPP+ ~19% in-band;
EvoEval_difficult). A local open-weight model is retained only as an **optional** secondary
external-validity generator *if* it clears the same gate (a reproducibility win via fixed
seed+temperature); otherwise it is dropped transparently. The exact frozen differential oracle
remains the **sole arbiter** of correctness. See
[V7 Benchmark Selection](../findings/v7-benchmark-selection.md) for the full headroom journey, the
two-axis fit test, and why BigCodeBench-Hard was demoted despite having headroom.

### Reproducibility design

Every generator transcript is a **committed frozen artifact**; analysis + figures regenerate
deterministically from those artifacts + fixed verifier seeds. The `--live` path can regenerate
outputs (will differ — declared as a threat). Verifier sampling is seeded and exact-reproducible.
Frozen-output cache in `runs/v7/cache/` wraps both ollama and claude -p backends.

## Consequences

**Phase A (CLOSED @dc2f271):** Pre-registration committed and adversarially vetted (4 blockers
+ 11 majors folded). Venue: ISSTA/FSE (ACM `acmart sigconf`).

**Phase B (COMPLETE, committed):**
- `verifier/rsi_loop.py` — verdict-driven CEGIS loop (36 tests, 2× green).
- `verifier/experiment_v7.py` — arms harness A0/A1/A2 + 4 ablations, frozen-output cache, telemetry (21 tests).
- `verifier/ollama_generator.py` — local open-weight adapter, seed+temp reproducible (18 tests).
- Generator EvalPlus/HumanEval+/SQL seeding, HumanEval+ materialization (+41 problems).
- `scripts/v7_power.py`, `scripts/v7_analysis.py` (Wilcoxon + bootstrap + Holm + achieved-power).
- H2 mechanism fix: A2 now injects calibrated distributional summary (θ̂, k/n, possibility/necessity, ABSTAIN status) into the refine prompt so H2 cleanly isolates the calibrated-feedback effect.

**Phase C — PENDING:** multi-benchmark evaluation with real generator calls has NOT run.
**Phase D — PENDING:** full gate re-verify + artifact hardening.
**Phase E — PENDING:** paper write + adversarial mock review panel.

## Sources

- `docs/v7/V7-MASTER-PLAN.md` — authoritative plan + phase boundaries + checkpoint log
- `docs/v7/PREREG.md` (rev.2) — LOCKED hypotheses, metrics, analysis, N floor, outcome semantics
- `docs/v7/PUBLICATION-RUBRIC.md` (rev.2) — acceptance rubric (47 criteria, all must pass)
- `verifier/rsi_loop.py`, `verifier/experiment_v7.py`, `verifier/ollama_generator.py` — the v7 build
- `verifier/generator.py` — EvalPlus/HumanEval+/SQL seeding arms
- git commits `7ceb599` (rsi_loop), `c487560` (experiment_v7), `8710e9d` (ollama_generator),
  `bc66581` (H2-mechanism fix), `dc2f271` (Phase A close / prereg+rubric rev.2)

## Related

- [Component: Experiment Harness v7](../components/experiment-harnesses.md) — the A0/A1/A2 arms harness (`rsi_loop.py`, `experiment_v7.py`, `ollama_generator.py` live here)
- [Finding: V7 Benchmark Selection](../findings/v7-benchmark-selection.md) — headroom + two-axis fit test; HumanEval+ excluded, BCB demoted, EvoEval #2
- [v6 — Deepen the Calibrated Verdict](v6-deepen-calibrated-verdict.md) — the verdict machinery v7 uses
- [v5 — Calibrated Non-Binary Verdict](v5-calibrated-verdict.md) — the wall-break v7 builds on
- [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) — v4 saturation finding (same root cause)
- [Concept: Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md)
