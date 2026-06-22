---
title: "CEGIS Loop (verify_refine)"
tags: [cegis-loop, cegis, falsifier, counterexample-accumulation, gradient-granularity, component]
---

# CEGIS Loop (verify_refine)

**Role:** Drive the generate → falsify → bank-counterexample → refine cycle that is the spine of the whole verifier; it is the outer loop that turns an isolated falsifier into a self-improving CEGIS engine.
**Source:** `verifier/cegis.py` (`verify_refine`, `_coarsen_ce`, `_snapshot_to`)
**Status:** Implemented (MVP), extended in v2 (gradient-mode A/B), reused unchanged through v3/v4.

## How it works in this stack

`verify_refine(generate, refine, …)` runs the bounded counterexample-guided inductive
synthesis loop described in the spec. Each round it:

1. Scores the current candidate against the frozen oracle and keeps a best-so-far
   snapshot (best-by-oracle: `pass_rate` then `edge_rate`).
2. Calls [`falsify`](falsifier.md) to hunt for a counterexample across the rung ladder.
3. If a counterexample comes back, **banks the full CE** via the
   [Counterexample Accumulator](counterexample-accumulator.md) so it is checked forever
   after, then hands a (possibly coarsened) signal to `refine`.
4. Stops early as *converged* only when the candidate survives all rungs **and** clears
   the anti-gaming coverage gate (`coverage >= 0.6`).

The two injected callables `generate` and `refine` are the only things that ever touch an
LLM — see [The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md). The
loop itself is pure machinery: it could be driven by the real Haiku solver
([Reference Generator](reference-generator.md) `make_generator`) or by the zero-LLM twin
`reference_generator`, and behaves identically either way. This is the concrete embodiment
of [CEGIS](../concepts/cegis.md) and [RSI on the Verifier](../concepts/rsi-on-the-verifier.md).

## Key behavior / interfaces

```text
verify_refine(generate, refine, task=None, ref_src=None, M=3, *,
              task_spec=None, store_key=None, gradient_mode=None,
              initial_cand_src=None, result_dir=None)
  -> {candidate_src, status, rounds, history, final_edge_rate, residual?}
```

- **`generate` / `refine`** — injected callables. `generate() -> src_dir`;
  `refine(cand_src, ce, diagnosis) -> src_dir`. Never LLM-aware inside `cegis.py`.
- **`M`** — round cap (default 3). On exhaustion the loop returns the **best** candidate
  seen, not the last (which may have regressed).
- **`task` / `task_spec` / `store_key`** — the v2 [TaskSpec](task-spec-contract.md) carriage.
  A bare positional `task` string is the MVP store-key and defaults `task_spec` to csvnorm,
  so every MVP caller `verify_refine(gen, ref_fn, "<key>", ref_src, M)` is byte-compatible.
- **`gradient_mode`** — the decisive v2 A/B knob (spec §9.5). `None` = MVP behavior (refine
  sees falsify's CE as-is). `"minimal"` = the localizing falsify emits a **concrete minimal
  failing input**. `"coarse"` = `_coarsen_ce` strips the concrete input down to a suite-level
  summary before handing it to refine, so the coarse arm never sees a localized input. Both
  non-`None` arms run the *identical* localizing falsify and bank the *same* full CEs — they
  differ **only** in the granularity handed to refine. This isolates
  [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) as the single
  manipulated variable. See [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
  and [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md).
- **`initial_cand_src`** — start from a deep copy of this snapshot so paired A/B arms never
  share or mutate one directory (spec §9.3).
- **`result_dir`** — when set, the winning snapshot is copied into this persistent directory
  *outside* any scoped tempdir, so the returned path survives a sweep. The module docstring
  flags a coupling: `reference_generator` also bare-`mkdtemp`s its `work_root`, so a caller
  wrapping the loop in a scoped tempdir must give the generator an explicit `work_root` or
  only call `generate`/`refine` inside the scope.
- **Return value** — `status` is `"converged"` (survived + coverage ≥ 0.6) or `"exhausted"`;
  `history` is the per-round trace (status, `rung_used`, diagnosis, coverage, pass/edge rate);
  on exhaustion a `residual` block carries the last falsification result.

### The convergence gate

Convergence requires **both** `status == NOT_FALSIFIED` **and** `coverage >= 0.6`. The
coverage half is the [Anti-Gaming Coverage Gate](anti-gaming-coverage.md): a candidate that
passes every check by not executing the relevant code does **not** count as converged. When
falsify returns "survived" but coverage is too low, the loop synthesizes a
`coverage:anti-gaming` counterexample (rung 0) and feeds *that* back into refine.

## Gotchas

- The best-candidate snapshot lifecycle (`_snapshot`, `_snapshot_to`, the eager
  `rmtree`) exists specifically to avoid the use-after-sweep trap with scoped tempdirs —
  see [Engineering Gotchas](../findings/engineering-gotchas.md).
- This loop ran the v2 A/B and v3 experiments; their **null** results
  ([v2 Convergence Degenerate](../findings/v2-convergence-degenerate.md),
  [v3 Claim-1 Null](../findings/v3-claim1-null.md),
  [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md)) trace back to the loop's
  *passive* posture — it only banks CEs the falsifier already found, it does not actively hunt.
  That diagnosis is the reason for the [v4 pivot to active search](../decisions/pivot-to-active-search-v4.md)
  and [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md).

## Related

- Concepts: [CEGIS](../concepts/cegis.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md) · [RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md)
- Components: [Falsifier (multi-rung)](falsifier.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [Reference Generator (zero-LLM twin)](reference-generator.md) · [Anti-Gaming Coverage Gate](anti-gaming-coverage.md) · [TaskSpec Contract + Registry](task-spec-contract.md) · [Core Types + Machine Safety](core-types.md)
- Decisions: [Invariant: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md) · [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md) · [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md)
- Findings: [v2 Convergence Degenerate (0/0)](../findings/v2-convergence-degenerate.md) · [v3 Claim-1 (Depth>Breadth) Null](../findings/v3-claim1-null.md) · [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
