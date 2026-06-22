---
title: "BIRD Gold-SQL Noise"
tags: [v4, bird-sql, oracle-soundness, gold-noise, benchmark, finding]
---

# BIRD Gold-SQL Noise

**Component:** [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md) · [Oracle Harness (frozen suite)](../components/oracle-harness.md)
**Severity:** Blocker (it disqualified raw BIRD as a CEGIS oracle and steered v4 to EvalPlus)

!!! warning "Adopted — result pending"
    This finding comes from a **v4-era research pass** that informed the
    [EvalPlus-over-BIRD decision](../decisions/evalplus-over-bird.md). It is an
    operational-readiness finding about a benchmark the project ultimately **did not
    adopt as the oracle**, not a verifier result.

!!! note "Low-N / provenance caveat"
    The noise figures are from a **secondary analysis paper** (arXiv 2402.12243, ACL 2024)
    with replicable code; several per-DB audits are **20-question samples** (denominator
    /20), so 40%/30% are sample estimates, not a full census. **Directional, not robust.**

## What happened

When the v3 post-mortem pointed at **BIRD-SQL** as a high-headroom escalation task, a deep
research pass (`docs/superpowers/research/2026-06-21-bird-readiness.json`, 102 agents,
adversarially verified) audited BIRD's **operational readiness as a CEGIS oracle**. The
disqualifying finding: **BIRD's gold SQL is frequently wrong** (verbatim from arXiv
2402.12243, Table 1):

| BIRD dev database | erroneous gold | total noisy data points |
|---|---|---|
| Financial | 20.7% (22/106) | 49% |
| California Schools | 40% (8/20 sample) | 45% |
| Thrombosis Prediction | 30% (6/20 sample) | — |
| Toxicology | 10% | — |
| Superhero | 5% (cleanest) | ~15% |

Independent 2025–2026 work ("Text-to-SQL Benchmarks are Broken", VLDB 2026; "Pervasive
Annotation Errors Break Text-to-SQL Benchmarks") corroborates and reports **EX swings up
to +30.6% relative after gold correction.**

## Root cause

A CEGIS verifier's leverage is being a **frozen, trustworthy oracle**
([Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md),
[Execution Grounding](../concepts/execution-grounding.md)). BIRD's oracle is genuinely
execution-grounded — correctness is decided by **executing** predicted vs gold SQL against
the `.sqlite` DB and comparing **result-sets** (order-insensitive). That is exactly the
right *shape*. But the oracle's ground truth — the **gold SQL** — is itself 20–40% wrong in
several dev databases. Banking counterexamples against a wrong gold means **banking
incorrect "corrections" permanently**: the accumulator would treat a *correct* candidate as
a counterexample because the *gold* is the one that's wrong. That makes the entire
self-improvement loop **unsound** ([RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md)).

The research also flagged two oracle-mechanics gotchas inherited from BIRD's
`set()`-equality: it is **DISTINCT-insensitive** (a query missing DISTINCT still scores
correct) and **column-order-sensitive** within a row (a verifier must copy gold's
SELECT-column order). And any execution error/timeout scores 0.

## Resolution / workaround

Two paths, and v4 took the second:

1. **Re-validate gold first** — adopt BIRD only after re-validating the gold SQL on the
   chosen subset (or prefer the cleanest DBs, e.g. Superhero at ~5% erroneous gold). The
   research's verdict was "GO for a bounded local subset, **with one mandatory pre-step:
   re-validate gold SQL**".
2. **Fall back to EvalPlus** — its ground-truth solutions are **actively curated and fixed
   across releases** (documented multi-version curation track record), a trustworthy
   mutatable reference *without* the noisy-gold problem and *without* the multi-GB
   `.sqlite` dependency. This is the path v4 chose
   ([EvalPlus over BIRD](../decisions/evalplus-over-bird.md),
   [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)).

Note BIRD's headroom itself was *attractive* (accessible models cluster ~0.24–0.58 EX, far
below the 92.96% human ceiling) — the blocker was **oracle soundness**, not headroom. The
irony: the headroom-rich task had an untrustworthy oracle, while the trustworthy-oracle
task ([EvalPlus](evalplus-mbpp-saturated.md)) saturated for Haiku.

## Lessons

- **An execution-grounded oracle is only as sound as its ground truth.** "Runs the real
  DB" is necessary but not sufficient — if the gold answer is wrong 20–40% of the time, the
  grounding is poisoned and RSI built on it is unsound.
- **Reference cleanliness is a first-class task-selection criterion**, ranking alongside
  headroom. v4 explicitly traded BIRD's superior headroom for EvalPlus's superior reference
  quality.
- **Adversarial research earns its keep on go/no-go calls.** A 102-agent verified pass
  surfaced the disqualifying gold-noise figure *before* the project wired a verifier to a
  benchmark that would have silently corrupted the counterexample bank.

## Related

- [EvalPlus over BIRD (v4)](../decisions/evalplus-over-bird.md) — the decision this finding drives.
- [Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md) — the broader "stop hand-rolling tasks" decision BIRD was a candidate for.
- [Refuted v4 Angles](../decisions/refuted-v4-angles.md) — other v4 directions the vetting cut.
- [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Execution Grounding](../concepts/execution-grounding.md)
- [RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md) — why a noisy oracle breaks the loop.
- [EvalPlus MBPP+ Saturated for Haiku](evalplus-mbpp-saturated.md) — the trustworthy-oracle task that saturated instead.
- [mini_sql Escalation](../decisions/mini-sql-escalation.md) · [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md) — the prior SQL task whose machinery BIRD would have reused.
- [Oracle Harness (frozen suite)](../components/oracle-harness.md) · [Reference Generator (zero-LLM twin)](../components/reference-generator.md)

## Sources

- `docs/superpowers/research/2026-06-21-bird-readiness.json` — the 102-agent readiness pass: gold-noise table, oracle mechanics, GO-with-re-validation verdict, EvalPlus fallback.
