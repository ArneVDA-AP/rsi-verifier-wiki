---
title: "Core Types + Machine Safety"
tags: [core-types, falsifier, independence-ladder, machine-safety, component]
---

# Core Types + Machine Safety

**Role:** Define the single structured verdict every rung speaks — `FalsificationResult` and the `Counterexample` dict — plus the rung-number vocabulary and the run-scoped tempdir discipline that keeps mutation/CEGIS from leaking workspace dirs.
**Source:** `verifier/types.py` (`FalsificationResult`, `Counterexample`, rung constants); `verifier/_tmpscope.py` (`scoped_tempdir`)
**Status:** Implemented (MVP), unchanged through v2/v3/v4.

## How it works in this stack

Every checker in the [Falsifier](falsifier.md) ladder — whatever its machinery — returns the
*same* dataclass, `FalsificationResult`. That uniformity is what lets the
[CEGIS Loop](cegis-loop.md) treat all rungs identically: it reads `status`, `counterexample`,
`diagnosis`, `rung_used`, and `coverage` without caring which rung produced them. The
[`Counterexample`](../concepts/counterexample-accumulation.md) is a plain JSON-serializable dict
(documented as a `TypedDict`) so the [Accumulator](counterexample-accumulator.md) can persist and
replay it forever.

`scoped_tempdir` is the machine-safety half: every entrypoint that triggers mutation or CEGIS
snapshots must wrap its work in it, so the `cegis_best_/mutant_/oracle_` temp dirs land under one
swept run dir. Its docstring records the cost of getting this wrong — *"This session leaked 893
%TEMP% dirs."*

## Key behavior / interfaces

```text
@dataclass FalsificationResult:
    status: "falsified" | "not_falsified"
    counterexample: Counterexample | None   # required iff falsified; forbidden iff survived
    diagnosis: str                          # what refine() conditions on
    rung_used: int                          # 1 oracle | 3 property | 5 accumulator | 0 none
    coverage: float                         # anti-gaming line-coverage 0..1, always set

    .falsified -> bool
    .as_dict() -> dict
    classmethod falsified_with(ce) / survived(coverage, diagnosis)
```

- **Invariants enforced in `__post_init__`.** A falsified result *must* carry a counterexample; a
  not-falsified result *must not*. `status` is validated against the two literals. This is the
  contract that keeps the ladder honest — a rung cannot return "falsified" without evidence.
- **Rung vocabulary** (`RUNG_NONE=0`, `RUNG_ORACLE=1`, `RUNG_PROPERTY=3`, `RUNG_ACCUMULATOR=5`).
  The gaps are deliberate: rung 4 (active discovery) sits between property and accumulator
  numerically but runs in the M2 loop, not the per-round ladder
  ([Independence Ladder](../concepts/independence-ladder.md),
  [Falsifier Rung Order](../decisions/falsify-rung-order.md)).
- **`coverage` is always populated**, even on a falsified result, so the
  [Anti-Gaming Coverage Gate](anti-gaming-coverage.md) reading is available regardless of verdict.

## Gotchas

- **Path trap (in the module docstring):** never add `verifier/` itself to `sys.path` — `types.py`
  would shadow stdlib `types`.
- **The 893-leaked-dirs lesson** lives in `_tmpscope.py`; any new mutation/CEGIS entrypoint that
  forgets `scoped_tempdir` reintroduces the leak — the MVP self-test's `_c10` did (15 `mutant_*`
  dirs per `--self-test` run, fixed @`6a82a6e`). On Windows the trap is silent: mutant src files
  are read-only, so a plain `ignore_errors=True` rmtree leaks them while `rmtree_robust` (clears
  the read-only bit) does not. See [Engineering Gotchas #6](../findings/engineering-gotchas.md).

## Related

- Concepts: [Independence Ladder](../concepts/independence-ladder.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)
- Components: [Falsifier (multi-rung)](falsifier.md) · [CEGIS Loop (verify_refine)](cegis-loop.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [Anti-Gaming Coverage Gate](anti-gaming-coverage.md)
- Decisions: [Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md)
- Findings: [Engineering Gotchas](../findings/engineering-gotchas.md)
