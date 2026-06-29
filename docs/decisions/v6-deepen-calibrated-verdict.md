---
title: "v6 — Deepen the Calibrated Verdict (not a learned net)"
tags: [calibrated-verdict, possibility, abstention, timeout, jepa, v6, v5, decision]
---

# v6 — Deepen the Calibrated Verdict (Possibility/Necessity + ABSTAIN + CE-replay), Not a Learned Net

**Status:** Implemented (v6)
**Date/version:** 2026-06-23 · branch `build/v6`

## Context

v5 broke the 4-iteration flat-aggregate wall: a calibrated Beta-Binomial verdict with Clopper–Pearson
guaranteed bounds, strongly discriminative (AUC 0.985→1.0; directed-search edge p=5e-8) where the
binary mutation-score was flat. Two honest gaps remained (`runs/v5/REPORT.md` §5–§7):

1. **No per-call timeout.** The in-process differential `phi(x)` cannot be interrupted on Windows
   (`signal.alarm` is Unix-only; a thread cannot stop a CPU-bound loop). A loop-prone csvnorm mutant
   caused the open-ended-D run to hang indefinitely and be killed. The open-ended-D smoothness witness
   was therefore structurally blocked in v5.
2. **EvalPlus AUC ceiling.** AUC was already 0.985 at budget 8. The pre-registered "AUC rises > 0.02"
   test had no room — the clean smoothness witness requires an open-ended-D task where θ\* is not
   trivially separable at small budget.

v6 attacks exactly these two gaps. The direction came from the v5 forward-decision workflow (51
adversarial agents): deepen with cheap, grounded steps — **do not bolt on a learned net**.

## Options

| Option | Why kept / rejected |
|--------|---------------------|
| **Bolt on a JEPA / learned-net director to prioritize likely-failure inputs as the verdict arbiter** | **Rejected on evidence.** Adversarially killed in v5 (see [`jepa-world-model-parked.md`](jepa-world-model-parked.md)): dominated by the exact, free coverage-directed `discover()`; FSE-2023 "Revisiting Neural Program Smoothing for Fuzzing" shows learned input-prioritization usually loses to coverage; the ~81-CE bank is far too small to train; v4 mutant-specificity refutes the cross-mutant transfer a net would need. A learned verdict sits below the exact-execution ceiling and gets gamed as an optimization target. |
| **Deepen v5 with cheap, grounded steps — execution as the sole per-input arbiter** | **Chosen.** Four additions with no new ML: a kill-on-timeout subprocess differential, a possibility/necessity verdict pair, a first-class ABSTAIN label, and opt-in CE-replay in `discover()`. Each is independently falsifiable and carries a pre-registered A/B or gate. |

## Decision

Four grounded deepenings, implemented in the order the v5 milestone pre-registered them. Execution
stays the sole per-input arbiter throughout.

### (0) Kill-on-timeout subprocess differential

A killable worker subprocess computes the i.i.d. `phi` stream (`_phi_stream_timeout` in
`verifier/verdict.py`). A per-input timeout or a repeated worker crash counts as `phi=1` — a
candidate that hangs disagrees with a reference that returns. Opt-in via `timeout_s` kwarg on
`calibrated_verdict` and `exact_theta`; `timeout_s=None` (the default) keeps the byte-identical
in-process EvalPlus path unchanged.

Three non-obvious engineering constraints, each found by measuring the actual failure mode rather
than guessing (`v6-timeout-executor-lessons` memory, confirmed in the `runs/v6/REPORT.md` §3
write-up):

- **READY handshake:** worker startup (import + pool harvest, up to ~111 s for csvnorm at
  `harvest_cap=8192`) must be separated from the per-input timeout. Without it, every index is
  wrongly marked a violation because startup is charged as a spurious hang.
- **Parent harvests inputs once to a temp file:** worker (initial and every respawn) reads from
  that file, so a respawn after a hang costs no re-harvest and the inputs remain identical to the
  in-process path.
- **Cache `_collect_pool`:** the csvnorm Hypothesis harvest costs ~13 s at `cap=1024` and ~111 s
  at `cap=8192` per call. At witness scale (80 mutants × full budget sweep) this is hours of pure
  harvesting without the cache. The harvest is seed-independent (only the shuffle uses the seed),
  so pre-shuffle caching is behavior-preserving.

Soundness preserved: the timeout executor changes only *where* each i.i.d. `phi(x)` is computed,
never *what* enters `(k, n)`. The v5 i.i.d. wall (`test_directed_then_calibrate_soundness_iid_only`)
is untouched.

### (A) Possibility / necessity verdict pair

`clopper_pearson_lower(k, n, delta)` was added to `verifier/confidence.py` as the exact frequentist
dual of the existing upper bound. The identity `cp_lower(k,n,d) == 1 − cp_upper(n−k, n, d)` is
verified by test. The `Verdict` dataclass in `verifier/verdict.py` gains three fields:

- `necessity = 1 − cp_upper` — a guaranteed correctness floor under D ("at least this fraction of
  inputs are handled correctly").
- `possibility = 1 − cp_lower` — an optimistic correctness ceiling under D.
- `residual_width = cp_upper − cp_lower` — the unresolved band; drives ABSTAIN routing.

Load-bearing caveat (carried in `verifier/confidence.py` docstring): at `k=0` the lower bound
is 0 (possibility=1), so the pair adds nothing in the clean, discrimination-critical regime. It is
a severity-ranking aid among already-failing (`k>0`) candidates only.

### (B) First-class ABSTAIN

Budget depletion without an SPRT crossing is promoted to a first-class label in `_derive_label`
(`verifier/verdict.py`). `label ∈ {correct, buggy, abstain}` — the "cannot determine" state is
never silently collapsed into a decided verdict. ABSTAIN carries `k`, `n`, `cp_upper`, and
`residual_width` for downstream budget-adapt or ESCALATE routing.

### (C) Opt-in cross-mutant CE-replay in `discover()`

Before fresh coverage-directed probing of each surviving mutant, banked CE inputs (reconstructed to
task tuples, ordered by historical kill-frequency) are replayed against it. A transfer hit is a kill
at zero fresh-harvest cost. Gated behind `replay_first=False` (default); never enters the calibrated
`(k, n)` rate (the i.i.d. wall is preserved by construction — replay lives entirely inside
`discover()`). A/B'd on Mbpp/771 (5 seeds, bank=10/test=10, budget=30). **Result: NULL** (zero
replay-only hits across all seeds; Wilcoxon W=0, p=1.0). Confirms v4 mutant-specificity — CEs are
specific to the mutant that generated them; cross-mutant transfer adds no savings at this scale.

## Consequences

**What v6 delivered:**

- The open-ended-D witness is **runnable** for the first time. The csvnorm run completed in 1067 s
  with no hang (`runs/v6/results_csvnorm.json`, 80 mutants, `timeout_s=5`). This is the primary
  v6 deliverable.
- **Brier witnesses the budget-response** on csvnorm: 0.1914 → 0.0055 (35×, monotone). AUC was
  ceilinged at 0.9848 → 1.0 (rise 0.0152 < 0.02). The informativeness pre-gate (`n_in_window=7 < 10`)
  correctly classifies the AUC result as `INCONCLUSIVE_BY_CONSTRUCTION` — csvnorm's mutant
  population is bimodal (θ\*=0 equivalent or θ\*>0.30 broken), with too few rare-but-resolvable
  mutants to witness an AUC rise. A flat AUC here is not a thesis-NULL.
- **EvalPlus regression is exact** (`runs/v6/results_evalplus.json`): AUC, Brier, and CP coverage
  0.9706 are byte-identical to v5. The v6 additions are coverage-neutral on the finite-pool path,
  as designed.
- CE-replay A/B came back **NULL** — expected per v4 mutant-specificity, and now empirically
  confirmed.

**Standing caveats (carried into the deliverable, not just the chat):**

- Every verdict is confidence **relative to D**, never a worst-case proof. The possibility/necessity
  pair is an under-D envelope, not the modal "IMPOSSIBLE" of a formal proof.
- `timeout = violation` makes `phi` a (rare, boundary-only) wall-clock-dependent variable; the
  Clopper–Pearson Bernoulli(θ) precondition holds *modulo* timeout-boundary inputs, conditional on
  the wide margin (5 s vs csvnorm's ≪1 s typical runtime) catching only genuine hangs.
- csvnorm θ\* is a finite-pool estimate (resolution ~1/`harvest_cap`); mutants triggered only
  outside the harvested pool are mislabeled θ\*=0.
- **The deepest open question v6 does not resolve:** there is still no worst-case necessity
  certificate (correct for *all* inputs, including out-of-D / adversarial) without formal methods
  (SMT/Lean). That is the genuine frontier beyond v6.

**v7 recommendation — GO, pivot to generator-in-the-loop RSI.** The verdict-quality question is
now answered: calibrated, sound, Brier-witnessed, with ABSTAIN routing. The next leverage is the
original RSI thesis — use the calibrated verdict and the first-class ABSTAIN/ESCALATE state to
drive a generator to refine. A possibility/necessity-ranked, abstaining verdict is exactly the
signal a refinement loop needs. Secondary v7 option: construct a task with a dense rare-edge mutant
band to obtain the clean AUC-rise witness that neither EvalPlus nor csvnorm can provide.

## Sources

- `runs/v6/REPORT.md` §1–§8 — authoritative write-up with all numbers
- `docs/superpowers/plans/2026-06-23-rsi-verifier-v6-deepen-calibrated-verdict.md` — pre-registered plan + folded adversarial review
- `verifier/confidence.py` — `clopper_pearson_lower`, `clopper_pearson_upper`, Jeffreys Beta prior
- `verifier/verdict.py` — `Verdict` dataclass, `_derive_label`, `calibrated_verdict`, `_phi_stream_timeout`
- `verifier/search.py` — `discover(replay_first=...)`, `_collect_pool`
- git commits `e195504` (Task 1: Π/N + ABSTAIN), `0bef8e4` (Task 0: timeout subprocess + pool cache), `b7097f8` (Task 2: csvnorm witness wiring), `470b7ea` (Task 3: CE-replay + A/B)

## Related

- [v5 — Calibrated Non-Binary Verdict (SMC)](v5-calibrated-verdict.md) — the wall-break this decision deepens
- [JEPA / World-Model: Framing Kept, Net Parked](jepa-world-model-parked.md) — the rejected alternative that drove the "no learned net" constraint
- [Component: Calibrated Verdict](../components/calibrated-verdict.md)
- [Finding: v6 csvnorm Witness — Brier Budget-Response](../findings/v6-csvnorm-witness-brier.md)
- [Finding: v6 CE-replay A/B — NULL](../findings/v6-ce-replay-null.md)
- [Concept: Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)
