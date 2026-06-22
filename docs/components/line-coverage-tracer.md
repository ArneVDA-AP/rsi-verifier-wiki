---
title: "Line-Coverage Tracer"
tags: [coverage-directed, active-search, line-coverage, settrace, v4, component]
---

# Line-Coverage Tracer

**Role:** Answer one question per input — *which reference lines does this input execute?* — so the active search can steer counterexample probing at the mutated line.
**Source:** `verifier/_linecov.py`
**Status:** Implemented (v4) — adopted, A/B result pending

!!! warning "Adopted — result pending"
    This tracer is the steering signal for v4 coverage-directed active search. The active-search
    result it feeds is still open — see [Finding: v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md).

## How it works in this stack

Coverage-directed search needs to know, cheaply and deterministically, which lines of the reference a
given input touches. `_linecov.py` provides exactly that and nothing more: a thin `sys.settrace`-based
tracer measured **in-process** (zero subprocess overhead), with the prior tracer restored in a
`finally` block so a raising input can never leave a stray tracer installed.

It is the enabling primitive for the [Active Discovery Search](active-discovery-search.md): for each
surviving mutant at reference line `mut.lineno`, `discover()` restricts its probes to pool inputs whose
covered-line set contains that line. Without this filter, directed search would have to probe every
input against every mutant; with it, the search only spends budget where a divergence is even
*possible* (an input that never executes the mutated line cannot distinguish the mutant). See
[Concept: Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) and
[Concept: Passive vs Active Search](../concepts/passive-vs-active-search.md).

## Key behavior / interfaces

```python
covered_lines(call_fn, module, input_tuple, target_file) -> set[int]
covers_line(call_fn, module, input_tuple, target_file, lineno) -> bool
```

- **`covered_lines`** installs a `tracer` via `sys.settrace`. On a `"call"` event whose frame's
  `co_filename` resolves (via `os.path.abspath`) to `target_file`, it returns itself as the *local*
  tracer for that frame so it also receives `"line"` events; for frames in other files it returns
  `None` (don't trace). Each `"line"` event adds `frame.f_lineno` to the set. It then calls
  `call_fn(module, input_tuple)`, swallows any exception, and **always** restores the previous tracer
  in `finally`. Returns the set of 1-based executed line numbers in `target_file`.
- **`covers_line`** is a convenience boolean: `lineno in covered_lines(...)`.

**Exceptions are deliberately swallowed.** A raising input still produces a valid (possibly partial)
covered-line set and is a *useful* probe — the lines reached *before* the exception are exactly the
ones worth steering toward. This matters because `discover()` probes inputs that may legitimately raise.

**Who calls it.** `verifier/search.py` calls `_linecov.covered_lines` from `_precompute_coverage`,
building `coverage[i]` = lines covered by `pool[i]` once per unique target file (not charged to the
eval budget). Coverage is keyed by *pool index* to sidestep unhashable inputs.

## Gotchas

- **Measure on the REFERENCE only.** The module-level docstring is explicit: `Mutation.lineno` is a
  *reference* line, and mutant line numbers shift under `ast.unparse`, so coverage must never be
  measured on a mutant. The contract is "reference coverage filtered to `mut.lineno`".
- **`co_filename` survives synthetic module names.** A module loaded via `importlib.util` with a
  synthetic name still has a `co_filename` pointing at its on-disk source path — so the
  `abspath(co_filename) == abspath(target_file)` filter is correct for `_load_pkg`-loaded modules.
- **`settrace` cost.** Line tracing adds per-line overhead; `discover()` mitigates this by precomputing
  coverage once over the whole pool rather than re-tracing per probe.
- **Nesting.** The tracer captures and restores `sys.gettrace()`, so it composes with an outer tracer
  (e.g. a debugger) without clobbering it — but two `_linecov` calls should not be nested concurrently.

## Related

- **Concepts:** [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) ·
  [Passive vs Active Search](../concepts/passive-vs-active-search.md) ·
  [Execution Grounding](../concepts/execution-grounding.md) ·
  [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- **Components:** [Active Discovery Search (discover)](active-discovery-search.md) ·
  [Mutation Engine + Equivalent-Mutant Filter](mutation-engine.md) ·
  [Anti-Gaming Coverage Gate](anti-gaming-coverage.md) ·
  [Core Types + Machine Safety](core-types.md)
- **Decisions:** [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md) ·
  [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md)
- **Findings:** [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md) ·
  [Engineering Gotchas](../findings/engineering-gotchas.md)
