---
title: "v3 Gate-0 Survivor Diagnostic"
tags: [v3, gate-0, survivor, equivalent-mutant, coverable, mini-sql, finding]
---

# v3 Gate-0 Survivor Diagnostic

**Component:** [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) · [Active Discovery Search](../components/active-discovery-search.md)
**Severity:** Insight (it diagnoses the flat-RSI result and sets the v4 direction)

!!! note "Low-N caveat"
    The diagnostic is **one task (mini_sql), 100 fixed mutants, 19 survivors, seed 0,
    1,500 differential examples per survivor**. The COVERABLE / LIKELY-EQUIVALENT split is
    an *empirical* probe (no counterexample found in 1,500 tries ≠ proof of equivalence),
    **directional, not robust.**

## What happened

After [Claim-2 came back flat](v3-claim2-flat-null.md) (mutation score stuck at 0.81),
**Gate-0** asked *why*: it took the **19 oracle survivors** (the mutants the frozen oracle
fails to kill) and probed each with up to **1,500 differential inputs** to classify it
(`runs/v3/_survivor_diag.json`):

| classification | count | meaning |
|---|---|---|
| **COVERABLE** | **8** | a differential input *does* kill it — killable, just never targeted |
| **LIKELY-EQUIVALENT** | **11** | no counterexample in 1,500 examples → semantically identical to the reference, unkillable by any input |
| total survivors | 19 | |

The 8 coverable survivors are mutant indices **69, 71, 73, 75, 77, 93, 95, 99**; the 11
likely-equivalent are **19, 55, 57, 58, 59, 60, 61, 62, 63, 67, 97**.

## Root cause

The flat RSI is **two distinct effects superimposed**, and the survivor split separates
them:

- **A genuine ceiling (11/19).** Equivalent mutants change the source but not its
  behavior — no input distinguishes them from the reference, so **no verifier of any kind
  can kill them.** Counting them in the denominator drags the score down artificially: the
  true oracle mutation score **excluding** equivalents is **81 / 89 = 0.91**, not the
  reported 0.81.
- **A missing mechanism (8/19).** These survivors *are* killable — a directed input finds
  a reference-vs-mutant divergence — but **passive accumulation never aimed at them.** The
  generator's fall-out CEs do not cover those mutants' source lines.

So flat ≠ "RSI is impossible"; flat = "**dirty denominator + passive search**".

## Resolution / workaround

The diagnostic is the *go-signal* for v4, not a dead end. It proves there is a real target
(8 coverable mutants) and a real measurement bug (the 0.81 vs 0.91 denominator):

1. **Filter equivalent mutants** so fitness is measured against the 0.91 reachable
   ceiling ([The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md),
   [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md)).
2. **Actively search the 8 coverable survivors** — bias input search toward each surviving
   mutant's AST/source site ([Active Discovery Search](../components/active-discovery-search.md),
   [Line-Coverage Tracer](../components/line-coverage-tracer.md)).

The diagnostic also tempers expectations: mini_sql offers only **~8 coverable targets**
(modest headroom), which is part of why v4 also adopts a richer documented benchmark
([EvalPlus over BIRD](../decisions/evalplus-over-bird.md)).

!!! warning "Adopted — result pending"
    The "actively kill the 8 coverable survivors" plan is the **v4 direction**. As of this
    wiki build the directed-vs-passive A/B is a [smoke run, NULL](v4-ab-smoke-null.md);
    active-beats-passive is **not yet proven.**

## Lessons

- **Always split survivors before declaring RSI flat.** Without the COVERABLE /
  LIKELY-EQUIVALENT classification, an 11-equivalent-mutant floor masquerades as a failed
  mechanism, and a clean +10-point denominator correction is invisible.
- **"Coverable" is the falsifiable target set.** It turns "make RSI rise" from a wish into
  a concrete checklist of 8 mutant indices the active search must kill.
- The probe is one-sided: 1,500 examples without a kill is *evidence of* equivalence, not a
  proof — a mutant labelled LIKELY-EQUIVALENT could still be killable by an input outside
  the sampled distribution.

## Related

- [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md) — the ceiling half of the split.
- [Passive vs Active Search](../concepts/passive-vs-active-search.md) — the missing-mechanism half.
- [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md)
- [v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) — the flat result this explains.
- [v3 Root Cause: The Verifier Is Passive](v3-root-cause-passive.md) — the unifying diagnosis.
- [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md) · [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md)
- [Train/Exam Mutant Partition](../components/exam-partition.md) — how survivors are split for held-out measurement in v4.

## Sources

- `runs/v3/_survivor_diag.json` — the 19 survivors with COVERABLE / LIKELY-EQUIVALENT labels and mutant indices.
- `runs/v3/REPORT.md` — the Gate-0 section (true score 81/89 = 0.91; "genuine ceiling + missing mechanism").
