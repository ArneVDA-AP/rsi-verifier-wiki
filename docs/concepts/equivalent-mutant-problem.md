---
title: "The Equivalent-Mutant Problem"
tags: [equivalent-mutant, mutation-score, fitness, denominator, concept]
---

# The Equivalent-Mutant Problem

**A mutation that changes the source but *not* the behavior — unkillable by any input,
so it permanently drags the mutation score down.** In this project mutation score is the
[fitness metric](mutation-score-fitness.md): `killed / total` surviving single-point AST
mutants of the trusted reference. The catch is that some "survivors" are not the
verifier's failure — they are **equivalent mutants**: no input distinguishes them from the
reference, so *no verifier, however strong, can kill them*. Counting them in the
denominator understates how good the check-set actually is.

## How it applies here

The problem surfaced as the *part-real-ceiling* half of v3's flat-RSI negative. The Gate-0
survivor diagnostic (`runs/v3/_survivor_diag.json`) classified the 19 mini_sql oracle
survivors:

| bucket | count |
|---|---|
| survivors | 19 |
| **coverable** (a differential input kills them) | **8** |
| **likely-equivalent** (no CE in 1,500 draws) | **11** |

So the raw mutation score `0.81` was misleading: the **true score excluding equivalents is
81 / 89 = 0.91**. Flat RSI was therefore *part real ceiling* (11/19 unkillable) and *part
missing mechanism* (8 killable but never targeted by [passive accumulation](passive-vs-active-search.md)).
See [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) and
[v3 Claim-2 Flat/Null](../findings/v3-claim2-flat-null.md).

## How the filter works

The v4 build banks this as an opt-in filter in `verifier/mutation.py`:

- **`is_likely_equivalent(target_src, m, ref_src, task_spec, …)`** materializes the mutant
  and runs `find_counterexample` (Hypothesis differential vs the reference). The pinned
  predicate (ground-truth, from the Gate-0 diagnostic):
  `killable = bool(ce is not None and ce.get("input") not in (None, ""))`. Returns
  `True` (likely equivalent), `False` (coverable), or `None` (couldn't materialize/import
  → indeterminate).
- **`classify_survivors(...)`** partitions a survivor list into `coverable` /
  `likely_equivalent` / `indeterminate`. **Indeterminate mutants stay in the denominator**
  (never counted as equivalent), so a classification failure can never *understate* the
  score.
- **`mutation_score(..., exclude_equivalent=True, ref_src=..., task_spec=...)`** re-scores
  against `effective_total = total − equivalent` and adds an `equivalent` field. `total`
  is left unchanged for back-compat; the recomputed `score = killed / effective_total`.

Crucially, the classification is computed **on the TRAIN split only**, **reference-relative**,
and **membership-agnostic** — it does not inspect which CE bank is active or which A/B arm
is running, so applying it identically to exam mutants for both arms introduces **no bias**.

!!! warning "It's a measurement ceiling, not a proof"
    "likely_equivalent" means *"not killable within the task's `hypothesis_strategy` pool
    at `diff_examples` draws"* (default 1500) — an empirical **ceiling on the achievable
    score, NOT a proof of semantic equivalence** (the code's own docstring caveat). True
    equivalence is undecidable in general; this is a budgeted approximation.

!!! warning "atol>0 inverts the failure"
    For float-output problems with `atol>0`, float noise can yield a **spurious CE** and
    mislabel a true equivalent as *coverable* (denominator too large → score
    **understated**). Skip the filter for any `atol>0` problem. All `atol==0` pool
    problems (verified) are safe.

!!! warning "Adopted — result pending"
    Equivalent-mutant filtering is a v4 mechanism. Its denominator-cleaning effect on the
    headline active-vs-passive A/B is **not yet proven** — only a smoke A/B has run
    (NULL, 2 problems). See [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md).

!!! note "Low-N caveat"
    The 8 / 11 / 19 split is a single mini_sql diagnostic, one model (Haiku-4.5).
    Directional, not robust.

## Where it appears in the stack

- [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) — `is_likely_equivalent`, `classify_survivors`, the `exclude_equivalent` path.
- [Mutation Score as Fitness](mutation-score-fitness.md) — the metric the filter cleans.
- [Mutation-Fitness Check-Sets](../components/mutation-fitness-checksets.md) — `m2_check` builds the check-set whose score this corrects.
- [Train/Exam Mutant Partition](../components/exam-partition.md) — the filter runs train-only, membership-agnostic.
- [Property / Differential Checks](../components/property-differential.md) — `find_counterexample` is the killability probe.
- [Passive vs Active Search](passive-vs-active-search.md) — the *other* half of flat RSI (the 8 coverable survivors active search must hunt).
- [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) — where the 8/11 split was measured.

## Key distinctions

- **Equivalent vs coverable.** Coverable survivors are a verifier *failure* (a killing
  input exists, the check-set missed it) — fixable by [active search](passive-vs-active-search.md).
  Equivalent survivors are a *ceiling* — no mechanism kills them; the only honest fix is to
  stop counting them.
- **"Likely-equivalent" vs "equivalent."** The filter measures *unkillability within a
  budget*, not true semantic equivalence (undecidable). Always report it as a ceiling.
- **Filtering changes the *denominator*, not the *kills*.** It never inflates `killed`; it
  only stops the score being unfairly penalized by mutants no one could kill.

## Sources

- `verifier/mutation.py` — `is_likely_equivalent`, `classify_survivors`,
  `mutation_score(exclude_equivalent=…)`, and the measurement-ceiling / `atol>0` caveats
  in the docstrings.
- `runs/v3/_survivor_diag.json` — the 8 coverable / 11 likely-equivalent / 19 survivors split.
- `runs/v3/REPORT.md` — the 0.81-vs-true-0.91 reading.
