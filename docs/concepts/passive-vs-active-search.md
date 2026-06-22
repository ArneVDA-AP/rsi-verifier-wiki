---
title: "Passive vs Active Search"
tags: [active-search, passive-accumulation, counterexample, rsi, boosting, concept]
---

# Passive vs Active Search

**The distinction the v3 post-mortem named as the root cause of flat RSI.** A
counterexample-driven verifier can acquire its counterexamples two ways:

- **Passive accumulation** — bank whatever falling-out-of-generation counterexamples the
  generator's own failures happen to produce. The verifier waits; the CEs that arrive are
  whatever the candidate stream coughed up.
- **Active search** — the verifier *itself hunts* the hard/uncovered region for a killing
  input, independent of the generator. It directs probes at the specific code sites that
  are still surviving.

The classic CEGIS formulation assumes the verifier *actively* discovers corner cases. The
MVP–v3 builds, in practice, only **replayed banked CEs** — they were passive.

## How it applies here

The v3 results came back as two honest negatives (`runs/v3/REPORT.md`): depth>breadth
NULL, and RSI **flat** (mutation score stuck at 0.81 across all 5 cycles; 20 banked CEs
deduped to ~8 unique and killed **0** of the 19 survivors). The unifying diagnosis:

> **The verifier is passive, not active** — it banks the counterexamples that *fall out of*
> generator failures rather than *actively hunting* the hard region.

The Gate-0 survivor diagnostic made it concrete: of 19 survivors, **8 are COVERABLE** (a
directed input kills them, but passive accumulation never targeted them) and 11 are
[likely-equivalent](equivalent-mutant-problem.md) (unkillable). So flat RSI is *part
real ceiling, part missing mechanism* — and the missing mechanism is active search. See
[v3 Root Cause: Passive](../findings/v3-root-cause-passive.md) and
[v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md).

This is what motivates the [v4 pivot to active search](../decisions/pivot-to-active-search-v4.md).

## What active search looks like in code

The v4 implementation is `verifier/search.py:discover()` — coverage-directed,
mutation-targeted, **generator-independent (no LLM)**, deterministic given a seed:

1. Build a deterministic input pool from `task_spec.hypothesis_strategy()`.
2. **Precompute coverage** — for each pool input, which reference lines it covers
   (`verifier/_linecov.py`), computed **once** and *not charged to the eval budget*.
3. For each currently-**surviving** train mutant, restrict to pool inputs that cover that
   mutant's source line (`mut.lineno`), then probe those inputs for a reference-vs-mutant
   divergence — the first divergence is a killing CE.
4. **Boosting across rounds** — killed mutants drop out; budget is reallocated to the
   survivors; a round ends when budget is exhausted or a full round kills nothing
   (convergence). This is the Amin "Escaping Collapse" boosting idea: concentrate the
   verifier's search on the *hardest* (still-surviving) inputs.

An **anti-leakage guard** fires before any evaluation: if `exam_indices` is passed and any
train mutant's index appears in it, `discover()` raises `RuntimeError` — the
[train/exam partition](../components/exam-partition.md) must stay clean. Materialized
mutants are cleaned up in a `finally` block (temp-dir safe).

The decisive v4 experiment is the active A/B: **ARM-PASSIVE vs ARM-DIRECTED** held-out
(exam) mutation-score lift, with [equivalent mutants filtered](equivalent-mutant-problem.md).

!!! warning "Adopted — result pending"
    Active search is the v4 direction. As of this wiki build only a **smoke A/B** has run
    (2 problems, NULL — see [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)).
    Active-beats-passive is **not yet proven**; flat/negative remains a valid outcome.

## Where it appears in the stack

- [Active Discovery Search (discover)](../components/active-discovery-search.md) — the implementation.
- [Line-Coverage Tracer](../components/line-coverage-tracer.md) — `_linecov` supplies the per-input coverage that directs the search.
- [Counterexample Accumulator](../components/counterexample-accumulator.md) — passive accumulation is what active search supplements.
- [CEGIS](cegis.md) — classic CEGIS assumes active discovery; the MVP–v3 builds did not.
- [RSI on the Verifier](rsi-on-the-verifier.md) — active search is the mechanism meant to make verifier-side RSI actually *rise*.
- [The Equivalent-Mutant Problem](equivalent-mutant-problem.md) — the ceiling active search cannot break (the other half of flat RSI).

## Key distinctions

- **Active search uses no LLM.** It is pure execution (coverage + differential), keeping
  the [verifier-never-calls-an-LLM invariant](../decisions/verifier-never-calls-llm.md).
- **Coverage-directed ≠ random fuzzing.** `discover()` restricts to inputs that *cover the
  mutated line* before probing — it spends budget where a kill is possible, not blindly.
- **Passive is not wrong, just insufficient.** The banked CEs are still permanent grounding
  ([non-vanishing grounding](rsi-soundness-non-vanishing-grounding.md)); active search adds
  the targeting passive accumulation lacks.

## Sources

- `verifier/search.py` — `discover()`, the coverage-directed boosting algorithm + anti-leakage guard.
- `runs/v3/REPORT.md` — the flat-RSI negative and the "verifier is passive" root cause.
- `docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md` — the active-CEGIS design (Component 2, the ARM-PASSIVE vs ARM-DIRECTED A/B).
