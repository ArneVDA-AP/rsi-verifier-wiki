---
title: "CEGIS"
tags: [cegis, counterexample, refinement-loop, concept]
---

# CEGIS

**Counterexample-Guided Inductive Synthesis** — a learner proposes a candidate, a
verifier hunts for an input where the candidate is wrong, that counterexample is fed
back, and the learner refines. Repeat until the verifier finds nothing. In this project
CEGIS is the *whole skeleton*: it is the loop the RSI Verifier runs, not a subroutine
inside something larger.

The spec is blunt about provenance: CEGIS "is not novel, and that is the point" — it is
Solar-Lezama's 2006–2008 program-synthesis loop, and the build deliberately *composes
~18 years of battle-tested primitives* rather than inventing a loop
(`uploads/rsi-verifier-final-spec.md` §0).

## How it applies here

The loop lives in [`verifier/cegis.py`](../components/cegis-loop.md), in
`verify_refine(generate, refine, …, M=3)`. Each round:

1. **Generate** a candidate (round 1: call `generate()` or copy `initial_cand_src`).
2. **Falsify** — `falsify(cand_src, ref_src, …)` searches for a counterexample across
   the [independence ladder](independence-ladder.md) rungs.
3. **Converge or accumulate** — if the candidate is `not_falsified` *and* coverage is
   adequate (`result.coverage >= 0.6`, the [anti-gaming](coverage-anti-gaming.md) gate),
   return it. Otherwise bank the counterexample permanently via the
   [accumulator](../components/counterexample-accumulator.md).
4. **Refine** — `refine(cand_src, refine_ce, refine_diag)` produces the next candidate,
   *conditioned on the counterexample and its diagnosis*. The counterexample is the
   gradient.

The role mapping is the project's organizing idea: the **generator is the only LLM**;
the **verifier is a different machine** (test runner + property engine + fuzzer +
mutation harness + a growing counterexample store). See
[Different-Machine Leverage](different-machine-leverage.md).

On budget exhaustion the loop returns the **best** candidate seen — selected by oracle
score `(pass_rate, edge_rate)`, not the last (possibly regressed) one — plus the open
`residual` counterexample (`verifier/cegis.py`, `_oracle_key` / `best_snap`). Default
budget is `M = 3` (spec §7).

## Why CEGIS is the right loop, not just *a* loop

CEGIS is where the project's two distinctive bets attach:

- **Counterexample accumulation makes the loop self-improving.** Banking every failing
  input as a permanent check is CEGIS's own core mechanism, and it is what lets the
  *verifier* (not the generator) recursively self-improve — see
  [RSI on the Verifier](rsi-on-the-verifier.md) and
  [Counterexample Accumulation](counterexample-accumulation.md).
- **The counterexample is a gradient, and granularity may matter.** The spec claims
  depth (refining against concrete counterexamples) beats breadth (single-shot
  generate-then-select) — the [depth-vs-breadth conditional bet](depth-vs-breadth-conditional.md).
  Whether the *granularity* of that counterexample changes convergence *speed* is the
  project's open research wedge:
  [granularity → convergence efficiency](granularity-convergence-efficiency-open.md).

## Where it appears in the stack

- [CEGIS Loop (verify_refine)](../components/cegis-loop.md) — the implementation.
- [Falsifier (multi-rung)](../components/falsifier.md) — the "find a counterexample" step.
- [Counterexample Accumulator](../components/counterexample-accumulator.md) — banks each CE permanently.
- [Reference Generator](../components/reference-generator.md) — the zero-LLM twin used as the differential reference.
- [Active Discovery Search](../components/active-discovery-search.md) — the v4 attempt to make the falsify step *actively* hunt CEs rather than passively replay banked ones.

## Key distinctions

- **CEGIS vs an LLM-judge.** An LLM-judge scores; CEGIS *falsifies* and *refines on the
  failure*. The verifier here never opines on correctness — see
  [Binary vs Graded Verdict](verdict-binary-vs-graded.md) and the invariant
  [The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md).
- **CEGIS vs passive accumulation.** Classic CEGIS lets the verifier *actively* discover
  corner cases. The MVP–v3 builds replayed banked CEs but did not actively search, which
  the v3 post-mortem named as the root cause of flat RSI —
  [Passive vs Active Search](passive-vs-active-search.md),
  [v3 Root Cause: Passive](../findings/v3-root-cause-passive.md).

## Sources

- `uploads/rsi-verifier-final-spec.md` §0, §3, §4 (the verify-refine loop), §7.
- `verifier/cegis.py` — `verify_refine`, the round loop, best-by-oracle selection.
