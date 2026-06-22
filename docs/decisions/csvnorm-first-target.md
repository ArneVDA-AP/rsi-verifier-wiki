---
title: "csvnorm as First Target"
tags: [csvnorm, task-ladder, headroom, edge-cases, decision]
---

# csvnorm as First Target

**Status:** Implemented (MVP) — superseded as the *experiment* task once it proved near-ceiling.
**Date/version:** MVP design 2026-06-19; spec's named first build.

## Context

The MVP needed one bounded, formally-checkable task to carry all three claims.
The spec (`uploads/rsi-verifier-final-spec.md`) names **`csvnorm`** as its chosen
first build: normalize a raw CSV string against a `{column: type_token}` schema with
an `on_error` policy of `"skip"` or `"strict"`, returning normalized records plus a
list of per-cell errors. It has a small, enumerable set of behaviors — RFC-4180
quoting, BOM handling, ragged (short/long) rows, mixed line endings, per-type
coercion (`int`/`float`/`bool`/`date`/`str`), and strict-vs-skip error semantics —
each of which is exactly the kind of edge-case surface where an LLM-generated
candidate plausibly diverges from a trusted reference.

The csvnorm input contract is the comparable tuple `(text, schema, on_error)`, and
the differential comparator returns `("ok", records, errors)` / `("raise", line,
reason)` / `("error", repr)` so two implementations are equal iff they agree
(`verifier/tasks/csvnorm.py`).

## Options

| Option | Why kept / rejected |
|---|---|
| **`csvnorm`** (chosen) | The spec's named first build; ~8 bounded behaviors; an edge-case surface rich enough to make "depth beats breadth" visible; all tooling (oracle, Hypothesis, coverage, AST mutation) is Python. |
| A larger agentic-code task | Rejected for the MVP — too much surface to freeze a clean oracle/reference and to attribute the depth-vs-breadth signal cleanly. |
| A trivial single-function task | Rejected — too little edge-case headroom; the loop would converge in one shot and prove nothing about accumulation. |

## Decision

Build the MVP on **`csvnorm`**, with:

- a **frozen, human-authored pytest oracle** (~25–35 assertions over the 8
  behaviors, `@happy`/`@edge` tagged, sha256-locked) as the rung-1 anchor — see
  [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md);
- a **trusted reference implementation**, authored fresh and *validated before
  trust* (must pass the frozen oracle 100% and cross-check its RFC-4180 parsing
  against Python's stdlib `csv`, so oracle and reference are not two Claude-authored
  artifacts wrong the same way) — see
  [Trusted-Reference Validation](../concepts/trusted-reference-validation.md);
- the Hypothesis differential strategy (`csvnorm_inputs`) that draws schemas,
  headers, ragged rows, quoting, line endings, and BOM-prefixed text to hunt
  divergences from the reference.

Fitness is measured by **mutation score** over the reference's AST mutants — see
[Mutation Score as Fitness](../concepts/mutation-score-fitness.md).

## Consequences

- csvnorm anchored the whole MVP and remains the **default TaskSpec** after the v2
  [parameterization](taskspec-parameterization-v2.md): `falsify`, `mutation`, and
  the experiment drivers all fall back to `csvnorm` so the MVP self-test stays green.
- But csvnorm turned out to be **near-ceiling** for Haiku — the depth-vs-breadth
  premise was tested *outside its validity region* (≈0.99 ceiling, no residual
  headroom). See [MVP Depth Tested Outside Validity](../findings/mvp-depth-outside-validity.md)
  and [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md). This
  is what drove the [mini_sql escalation](mini-sql-escalation.md) and, later, the
  search for a [documented benchmark with proven headroom](adopt-documented-benchmark.md).
- The csvnorm reference is pure Python and therefore AST-mutatable, which is why it
  could serve as the mutation target directly — a property the sqlite-backed
  [mini_sql](mini-sql-escalation.md) reference lacked, forcing the
  [mini_sql_py](mini-sql-py-reenable-mutation.md) workaround later.

## Sources

- `verifier/tasks/csvnorm.py` (the registered TaskSpec, the Hypothesis strategy, the
  `call` comparator, the generator prompt).
- `uploads/rsi-verifier-final-spec.md` (csvnorm as the first build target).

## Related

- Component: [TaskSpec Contract + Registry](../components/task-spec-contract.md)
- Component: [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
- Component: [Property / Differential Checks](../components/property-differential.md)
- Concept: [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md)
- Concept: [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- Decision: [Clean-Room Staged Rebuild (M0-M2)](clean-room-rebuild-staged.md)
- Decision: [mini_sql Escalation](mini-sql-escalation.md)
- Finding: [MVP Depth Tested Outside Validity](../findings/mvp-depth-outside-validity.md)
