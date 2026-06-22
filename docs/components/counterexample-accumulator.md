---
title: "Counterexample Accumulator"
tags: [counterexample-accumulator, counterexample-accumulation, frozen-oracle-anchor, rsi-soundness, execution-grounding, component]
---

# Counterexample Accumulator

**Role:** The verifier's permanent memory — bank every counterexample forever and re-check each one against new candidates, so a fix can never silently reintroduce an old failure.
**Source:** `verifier/accumulator.py` (`load`, `add`, `replay`, `ce_holds`)
**Status:** Implemented (MVP), task-parameterized in v2 (`task_spec` distinct from `store_key`), EvalPlus closure-call path added in v4.

## How it works in this stack

!!! warning "EvalPlus replay path is v4 — result pending"
    The core accumulator (`load`/`add`/`replay`/`ce_holds`, csvnorm + generic branches) is
    MVP-era and proven. The **EvalPlus closure-call replay branch** documented below
    (commit `0dcadc3`, the `evalplus` runner branch, the Gap-10 fix) was added in **v4** to
    let rung-5 replay work for EvalPlus tasks. It is wired and exercised by the v4 smoke run,
    but the v4 active-search result it supports is **not yet proven** — treat that path as
    adopted-pending, not validated.

The accumulator is **rung 5** of the [Falsifier](falsifier.md) and the durable substrate of
[Counterexample Accumulation](../concepts/counterexample-accumulation.md). It is an
append-only JSONL store: each counterexample the [CEGIS loop](cegis-loop.md) discovers is
banked once and replayed against every future candidate. Because the store only grows, the
verifier's discriminating power is **monotone** — this is the non-vanishing grounding that
keeps RSI sound ([RSI Soundness](../concepts/rsi-soundness-non-vanishing-grounding.md)).

A banked CE "holds" against a candidate iff the candidate still **disagrees** with the trusted
reference on that input. Agreement = the CE no longer discriminates (the fix took). This is the
[Trusted-Reference Validation](../concepts/trusted-reference-validation.md) check, run by
differential execution against the [Reference Generator](reference-generator.md)'s twin.

## Key behavior / interfaces

```text
load(store_key)                                 -> list[Counterexample]
add(store_key, ce)                              -> bool   # True=new CE written, False=dedup
replay(cand_src, ref_src, task_spec, store_key) -> Counterexample | None
ce_holds(cand_src, ref_src, ce, task_spec)      -> bool   # True iff candidate still DISAGREES
```

- **`store_key`** — the CE-bank namespace; the file is `runs/_accumulated/<store_key>.jsonl`.
  `_store_path` rejects keys containing `/ \ .. \0` (path-traversal guard).
- **`task_spec` vs `store_key` are distinct (spec §9.2).** The MVP carried only the store-key;
  v2 separates the [TaskSpec](task-spec-contract.md) (used to import the candidate package and
  invoke `task_spec.call`) from the bank namespace. For back-compat the 3rd positional arg of
  `replay`/`ce_holds` may be *either* a store-key string (MVP → defaults to csvnorm) *or* a
  `TaskSpec` (v2); the code disambiguates by type.
- **`add` is monotonic and deduped.** It only ever appends; a CE whose input matches one already
  banked is dropped (`add` returns `False`). The dedup key (`_identity`) is a task-agnostic
  SHA-256 over the serialized *input* (csvnorm CEs key on `input`+`schema`+`on_error`; generic
  CEs key on `input` alone).
- **`replay`** scans every banked CE and returns the first where the candidate still disagrees,
  wrapped with `property_broken="accum:replay"`, `rung=5`, and preserved csvnorm flat fields.
  Returns `None` if the candidate now agrees on *all* banked CEs.

### Subprocess isolation

Two same-named packages cannot coexist in one interpreter's `sys.modules`, so each `(src, ce)`
evaluation runs a tiny driver (`_RUNNER`) in a **fresh subprocess** that imports the candidate
package from `src` and runs the *same* `task.call` used in-process by the property differential.
The runner has three input-reconstruction branches:

- **`csvnorm`** — rebuild the `(input, schema, on_error)` tuple; import `verifier.tasks.csvnorm`
  and call its `call(module, input_tuple)`.
- **`evalplus`** — the EvalPlus TaskSpec's `call` is a **per-task closure** (factory-based),
  so there is no importable `verifier.tasks.evalplus_<id>` module. The runner skips the
  task-module import entirely and calls the entry-point function (`payload["fn"]`) directly on
  the candidate. JSON round-trips a tuple to a list, so `tuple(raw)` coerces it back for `*args`
  (the "Gap-10" fix). The module passes `task_mod_name="-"` to select this branch. This path was
  added in v4 to make rung-5 replay work for [EvalPlus tasks](tasks-and-benchmarks.md).
- **generic** — pass `input` through, coerce list→tuple.

`_disagree` compares the two execution envelopes: differing `kind` ⇒ disagree; both `ok` ⇒
compare outcomes; both `raised` ⇒ disagree only if exception *types* differ; both
`import_error` ⇒ treated as **agreement** (no discriminating signal). This is a deliberate
[binary verdict](../concepts/verdict-binary-vs-graded.md) on each CE.

## Gotchas

- The EvalPlus closure-call adapter (commit `0dcadc3`) was needed precisely because the
  factory-based TaskSpec has no importable per-task module — replaying a banked CE against an
  EvalPlus candidate would otherwise fail to reconstruct the call. See
  [Engineering Gotchas](../findings/engineering-gotchas.md).
- The store lives under `runs/_accumulated/`; it must never be confused with the committed MVP
  deliverable files (`runs/results.json`, `runs/REPORT.md`) — that path-hygiene trap is logged
  in [Engineering Gotchas](../findings/engineering-gotchas.md).
- Banking is necessary but **not sufficient** for RSI: the MVP held-out trajectory stayed flat
  because the loop only banked what the passive falsifier happened to surface
  ([MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md),
  [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md)).

## Related

- Concepts: [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Independence Ladder](../concepts/independence-ladder.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)
- Components: [Falsifier (multi-rung)](falsifier.md) · [CEGIS Loop (verify_refine)](cegis-loop.md) · [Reference Generator (zero-LLM twin)](reference-generator.md) · [TaskSpec Contract + Registry](task-spec-contract.md) · [Core Types + Machine Safety](core-types.md) · [Task Ladder & Benchmarks](tasks-and-benchmarks.md)
- Decisions: [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md) · [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md) · [Invariant: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md)
- Findings: [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) · [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
