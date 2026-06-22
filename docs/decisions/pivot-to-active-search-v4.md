---
title: "v4: Pivot to Active Search"
tags: [v4, active-search, passive-vs-active, mutation-directed, cegis, decision]
---

# v4: Pivot to Active Search

!!! warning "Adopted — result pending"
    This is the central v4 build decision. The active-search mechanism is implemented but
    the headline result (directed beats passive) is **not proven** — the only run so far is
    a smoke null on an unconfirmed-headroom task. See
    [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md).

**Status:** Adopted (result pending)
**Date/version:** v4 · 2026-06-21 · branch `build/v4`

## Context

v3 returned two honest negatives on mini_sql, and a single diagnosis unified both:
**the verifier is passive.** It banks the counterexamples that *fall out of* generator
failures rather than *actively hunting* the hard region. Depth (Claim 1) wins only where
the candidate's residual errors happen to be localized by those passive CEs; RSI (Claim 2)
stays flat because the passive CEs never target the surviving mutants
(`runs/v3/REPORT.md`).

The Gate-0 survivor diagnostic quantified the opportunity: of 19 mini_sql survivors,
**8 are coverable** (a directed input *would* kill them, but passive accumulation missed
them) and 11 are likely-equivalent (a genuine ceiling). So the flat RSI is *part
missing-mechanism* (fixable by active search) and *part real ceiling* (unfixable on this
task) — recorded in the memory note `v4-direction-active-cegis.md`.

A self-verifying angle-vetting workflow then chose the direction adversarially, and in
doing so **overturned the prior favorite**: "separate-execution-verifier gap-vs-generator-
scale" was *refuted* as crowded (Mind-the-Gap, Aletheia, et al.). Active counterexample
search survived as the vetted-novel, maximally thesis-relevant, cheapest-to-falsify angle.

## Options

| Option | What it tests | Why kept / rejected |
|---|---|---|
| **Active mutation-directed CE search** (chosen) | Can verifier-side RSI be made to *rise* by directing the search at the hard/uncovered region? | Vetted-novel; directly attacks the v3 root cause; the 8 coverable survivors prove a real target exists; cheapest to falsify. |
| Cross-generator counterexample transfer | Is the CE bank a reusable asset, not ephemeral scaffolding? | **Held as runner-up** — tests a different spec claim; de-risk cheaply with the offline twin as "generator B." |
| Gap-vs-scale / SQL-equivalence-proving / Lean pivot | various novelty framings | **Rejected (refuted by adversarial vetting)** as crowded / low marginal novelty — see [Refuted v4 Angles](refuted-v4-angles.md). |

## Decision

Make the verifier **active**: direct its counterexample search at the hard/uncovered
region instead of passively banking generator-failure CEs. The v4 falsifiable question:
**does making the verifier active make verifier-side RSI rise (and depth>breadth hold) on a
task with genuine residual headroom?** — pre-registered, honest either way.

Concrete mechanism (`docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md`,
generalizing `verifier/search.py:discover()`): for each surviving mutant, read its mutated
line, generate candidate inputs via the task's Hypothesis strategy, keep only inputs that
**cover the mutated line** (under `sys.settrace`), run the reference-vs-mutant differential
on those covering inputs, and bank the first divergence as the killing CE. Across rounds,
drop killed mutants and re-allocate budget to still-surviving ones (boosting). Paired with
**equivalent-mutant filtering** so the mutation-score denominator reflects *killable*
mutants.

The decisive experiment is **ARM-PASSIVE vs ARM-DIRECTED**: same candidate stream, a
frozen train/exam mutant split, both arms restricted to train mutants, scored on held-out
**exam** mutation-score lift with equivalents filtered and **equal budget per arm**.
**Decision rule:** `score(DIRECTED) > score(PASSIVE)` (paired) → "verifier-side RSI can be
made to rise via active search." Flat/negative is a valid result (active search doesn't
help even with headroom → deeper rethink).

## Consequences

- The active mechanism is **built and committed**: coverage-directed `discover()` +
  `_linecov` (git `a861959`), and equivalent-mutant filtering feeding an
  `effective_total` denominator (git `77048cb`). See
  [Active Discovery Search](../components/active-discovery-search.md),
  [Line-Coverage Tracer](../components/line-coverage-tracer.md),
  [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md).
- The A/B requires a **headroom task**. The chosen benchmark (EvalPlus MBPP+) **saturated**
  the calibration gate ([EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md)),
  so the gate said ESCALATE before a full run.
- The only A/B that ran is a **2-problem smoke** on MBPP+ — it returned NULL (Δ=0, both
  arms killed 0 exam mutants). Because the task's headroom was never confirmed, the null is
  uninformative about the thesis ([v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)).
- Hard guardrails carried over: strict **anti-leakage** (no exam-mutant index enters
  `discover()` or the equivalent-filter before scoring), equal budget per arm, identical
  denominators, machine-safety temp-dir scoping (the v3 session leaked 893 temp dirs).

## Sources

- `docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md` — the active-search design
  (mechanism, the decisive A/B, pre-registered rules).
- `~/.claude/.../memory/v4-direction-active-cegis.md` — the adversarial angle-vetting that
  chose active search and refuted the alternatives; Gate-0 result (8 coverable / 11 equiv).
- `runs/v3/REPORT.md` — the passive root-cause diagnosis this pivot answers.

## Related

- Decision: [v3: Prove the Claims](v3-prove-the-claims.md) · [RSI Driven by Coverage (Mechanisms 1-3)](rsi-driven-by-coverage.md) · [EvalPlus over BIRD (v4)](evalplus-over-bird.md) · [v4 Two-Part Calibration Gate](v4-two-part-calibration-gate.md) · [Refuted v4 Angles](refuted-v4-angles.md) · [Watchdog Layer Deferred to v5+](watchdog-layer-deferred.md)
- Concept: [Passive vs Active Search](../concepts/passive-vs-active-search.md) · [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) · [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md)
- Component: [Active Discovery Search (discover)](../components/active-discovery-search.md) · [Line-Coverage Tracer](../components/line-coverage-tracer.md) · [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) · [Train/Exam Mutant Partition](../components/exam-partition.md)
- Finding: [v3 Root Cause: Passive](../findings/v3-root-cause-passive.md) · [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)
