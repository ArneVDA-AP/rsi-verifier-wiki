---
title: "Falsifier (multi-rung)"
tags: [falsifier, cegis, execution-grounding, independence-ladder, frozen-oracle-anchor, coverage-anti-gaming, component]
---

# Falsifier (multi-rung)

**Role:** The verifier's actual hunting engine — given a candidate and a trusted reference, search a ladder of independent checks and return the first counterexample found (or a clean "not falsified" with an anti-gaming coverage reading).
**Source:** `verifier/falsify.py` (`falsify`), `verifier/types.py` (`FalsificationResult`)
**Status:** Implemented (MVP), task-parameterized + input-rung localization added in v2.

## How it works in this stack

`falsify(cand_src, ref_src, …)` is the [different machine](../concepts/different-machine-leverage.md)
that the generator must satisfy. It runs a fixed rung ladder and **stops at the first rung that
produces a counterexample**, returning a structured `FalsificationResult`. The rung order is
deliberate (see [Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md)):

1. **Rung 1 — frozen oracle.** Score the candidate against the frozen acceptance suite
   ([Oracle Harness](oracle-harness.md)). If `total == 0` (candidate doesn't even run/import)
   or it does not pass, that is a falsification. This rung is the
   [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) — the non-vanishing grounding
   that keeps RSI sound ([RSI Soundness](../concepts/rsi-soundness-non-vanishing-grounding.md)).
2. **Rung 5 — accumulator replay.** Re-run every banked counterexample via
   [`accumulator.replay`](counterexample-accumulator.md); the first one the candidate still
   disagrees on is returned. This is the permanent memory that makes the loop monotone
   ([Counterexample Accumulation](../concepts/counterexample-accumulation.md)).
3. **Rung 3 — property / differential.** Run the Hypothesis property differential against the
   reference ([Property / Differential Checks](property-differential.md)) to discover a *new*
   counterexample.

If all rungs are survived, falsify returns `NOT_FALSIFIED` plus an anti-gaming **coverage**
reading ([Anti-Gaming Coverage Gate](anti-gaming-coverage.md)) so the
[CEGIS loop](cegis-loop.md) can reject reward-hacking "passes" that never execute the code.

## Key behavior / interfaces

```text
falsify(cand_src, ref_src, task=None, rungs="highest", *,
        task_spec=None, store_key=None, localize_oracle_fail=False)
  -> FalsificationResult(status, counterexample, diagnosis, rung_used, coverage)
```

- **`task` (positional)** — the MVP store-key string; defaults `task_spec` to csvnorm, so
  every MVP caller `falsify(cand, ref, "<store_key>")` is byte-compatible.
- **`task_spec` / `store_key` (keyword)** — the distinct v2 carriage (spec §9.2). A `TaskSpec`
  passed positionally as `task` is detected (non-string) and routed correctly. See
  [TaskSpec Contract + Registry](task-spec-contract.md).
- **`localize_oracle_fail`** — the v2 "change (b)" knob (spec §9.5). When `True`, an oracle
  failure *also* runs the differential rung to emit a **concrete minimal failing input**, with
  the oracle pass-rate summary attached so a coarse A/B arm can still use the suite-level
  signal. Default `False` reproduces the MVP exactly: a suite-level oracle CE with no concrete
  input, so the self-test's "falsified at rung 1" stays green. This is the mechanism behind the
  [re-architected input-level rung](../decisions/rearchitect-falsify-input-rung.md) and the
  knob the [CEGIS loop](cegis-loop.md) turns on for its `"minimal"` / `"coarse"` arms.
- **Return** — a `FalsificationResult` ([Core Types](core-types.md)). `rung_used` is
  `1` oracle, `5` accumulator, `3` property, or `0` none. `coverage` is only meaningful when
  `NOT_FALSIFIED`; falsified results carry `coverage=0.0`.

### Counterexample shape

Each rung emits a `Counterexample` dict (`input`, `schema`, `on_error`, `expected`, `actual`,
`property_broken`, `rung`, `diagnosis`, sometimes `oracle_summary`). The `property_broken`
slug names which rung tripped: `oracle:suite`, `oracle:unscorable`, `accum:replay`, or a
property name. The accumulator banks these dicts verbatim.

### Coverage gate is csvnorm-specific

`_compute_coverage` only runs the real [Line-Coverage Tracer](line-coverage-tracer.md) for
csvnorm (`task_spec.pkg == "csvnorm"`); for other tasks (mini_sql, EvalPlus) the probe is
relaxed to `1.0` because the candidate-coverage probe is csvnorm-specific and would otherwise
block convergence on tasks it cannot measure. This is a known coverage-gate limitation —
see [Engineering Gotchas](../findings/engineering-gotchas.md).

## Gotchas

- **The falsifier is passive.** It only finds counterexamples through the three rungs above; it
  does not *generate adversarial inputs to break the candidate*. The MVP found that the loop
  stalls at the coarse rung-1 oracle signal ([MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md))
  and that this passivity is the root cause of the flat v3 results
  ([v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md)). The v4
  answer is the [Active Discovery Search](active-discovery-search.md) component and the
  [pivot to active search](../decisions/pivot-to-active-search-v4.md).
- The rung order means a candidate that fails the oracle is never even *checked* against banked
  CEs or properties that round — that is intentional (cheapest, most authoritative signal first)
  but means rung-5/rung-3 CEs only accrue once the oracle is green.

## Related

- Concepts: [CEGIS](../concepts/cegis.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Independence Ladder](../concepts/independence-ladder.md) · [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) · [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)
- Components: [CEGIS Loop (verify_refine)](cegis-loop.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [Oracle Harness (frozen suite)](oracle-harness.md) · [Property / Differential Checks](property-differential.md) · [Anti-Gaming Coverage Gate](anti-gaming-coverage.md) · [Line-Coverage Tracer](line-coverage-tracer.md) · [Active Discovery Search (discover)](active-discovery-search.md) · [Core Types + Machine Safety](core-types.md) · [TaskSpec Contract + Registry](task-spec-contract.md)
- Decisions: [Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md) · [Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md) · [Invariant: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md)
- Findings: [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md) · [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
