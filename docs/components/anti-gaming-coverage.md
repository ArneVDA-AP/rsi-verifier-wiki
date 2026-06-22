---
title: "Anti-Gaming Coverage Gate"
tags: [anti-gaming, coverage, reward-hacking, csvnorm, component]
---

# Anti-Gaming Coverage Gate

**Role:** Reject degenerate / reward-hacking candidates that "pass" without doing real work, by measuring the fraction of the candidate's own module lines that actually execute when driven through a battery of real inputs.
**Source:** `verifier/coverage.py`
**Status:** Implemented (MVP; csvnorm-specific battery)

## How it works in this stack

A verifier that only checks outputs can be fooled by a candidate that *short-circuits* — e.g. a `normalize` that always returns `[]`, or one that never reaches the coercion branch. Such a stub can sail through a thin oracle while executing almost none of its own logic. The coverage gate is the [coverage anti-gaming](../concepts/coverage-anti-gaming.md) defense: it runs the candidate's `csvnorm` against a battery exercising **all 8 documented behaviors** and reports the fraction of executable lines covered. A degenerate candidate leaves most statements un-run and scores low, so **coverage < 0.6 is a reliable rejection signal** for reward-hacking passers.

This complements the [frozen-oracle anchor](../concepts/frozen-oracle-anchor.md): the oracle says "the outputs look right"; the coverage gate says "and the candidate actually computed them." Together they close the gap a purely output-level check leaves open.

## Key behavior / interfaces

- **`candidate_coverage(cand_src, exercises=None)`** → `float` in `[0, 1]`. The covered-line fraction of the candidate's `csvnorm` module. Returns `0.0` if the candidate can't be imported or measurement fails (a conservative default that *fails closed* — an unmeasurable candidate scores 0, not 1).

### Isolation and the subprocess runner

Measurement runs in a **subprocess** (`_COV_RUNNER`) so the candidate's `csvnorm` never collides with an already-imported module in the parent. The runner:

1. Puts `cand_src` on `sys.path`, locates the candidate's `csvnorm` via `importlib.util.find_spec` (handles both single-file and package layouts).
2. Starts the `coverage` library, `exec`s the exercises source and calls its top-level `exercises(csvnorm, cand_src)` function.
3. Sums executable statements vs. missing lines and prints `{ok, covered, total, fraction}` as JSON on the last stdout line.

**`__main__.py` is excluded from the denominator** — the CLI glue runs even for a degenerate stub, so counting it would inflate the score and defeat the gate.

### The default battery

`exercises=None` uses the module-level `_DEFAULT_EXERCISES_SRC` (a string, so it `exec`s cleanly in the subprocess). It drives all 8 csvnorm behaviors — header-keyed records, RFC-4180 quoting, BOM, mixed line endings, trim/preserve-quoted, every coercion type (`int`/`float`/`bool`/`date`) plus coercion failures, ragged rows, empty/header-only — and both `on_error` modes (`skip`/`strict`), then exercises the **CLI entry point in-process** (capturing stdout/stderr) so `__main__` lines also execute. A caller may pass a custom `exercises` callable; `_exercises_src` extracts its source via `inspect.getsource` and renames it to `exercises` if needed.

### What calls it

The MVP CEGIS / acceptance path uses the gate to filter degenerate passers before they reach the verifier's verdict, alongside the [oracle harness](oracle-harness.md). The `< 0.6` threshold is applied by the caller, not baked into `candidate_coverage` (which only reports the fraction).

## Gotchas

- **csvnorm-specific battery.** `_DEFAULT_EXERCISES_SRC` hard-codes csvnorm's 8 behaviors and schema; it does not generalize to the v2+ tasks (`mini_sql`, EvalPlus). For those tasks anti-gaming is carried by the [active discovery search](active-discovery-search.md) / [line-coverage tracer](line-coverage-tracer.md) instead.
- **Fails closed by design.** Any import error, timeout (120 s), empty stdout, or non-`ok` result yields `0.0` — an unmeasurable candidate is treated as maximally degenerate, never given the benefit of the doubt.
- **0.6 is a tuned heuristic, not a proof.** It separates the degenerate stubs seen in MVP from real candidates; it is not a formal lower bound.

## Related
- Concepts: [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) · [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Execution Grounding](../concepts/execution-grounding.md)
- Components: [Oracle Harness](oracle-harness.md) · [Line-Coverage Tracer](line-coverage-tracer.md) · [Active Discovery Search](active-discovery-search.md) · [Reference Generator](reference-generator.md) · [CEGIS Loop](cegis-loop.md)
- Decisions: [csvnorm as First Target](../decisions/csvnorm-first-target.md)
- Findings: [Four MVP Bugs Found Only by Running](../findings/mvp-bugs-found-by-running.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
