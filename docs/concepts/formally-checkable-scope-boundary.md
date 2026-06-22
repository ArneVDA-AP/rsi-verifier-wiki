---
title: "Formally-Checkable Scope Boundary"
tags: [scope-boundary, formally-checkable, falsifier, out-of-scope, concept]
---

# Formally-Checkable Scope Boundary

**The verifier only works where you can *execute* or *formally check* the output — code,
structured data, math, logic.** Outside that boundary there is no falsifier, so the
project deliberately does not go there. This is the first thing the spec says to read,
and it is marked **non-negotiable scope** (`uploads/rsi-verifier-final-spec.md` §1).

## How it applies here

| | |
|---|---|
| **Works** | Formally-checkable domains: code, structured data, math, logic — anywhere you can execute or formally check. The targets: csvnorm, agentic code, structured outputs. |
| **Does not work** | Fuzzy / open-ended outputs (research, judgment, prose). There is no falsifier for "is this insight correct." That regime falls back to an LLM-judge — **out of scope.** |

The boundary is not a limitation bolted on afterward; it is *why the design works*. A
[Popperian falsifier](verdict-binary-vs-graded.md) needs a concrete check that can return
"this input breaks the candidate." That check is only definable where the output can be
run or formally verified. Inside the boundary the verifier can be a
[different machine](different-machine-leverage.md) grounded in
[execution](execution-grounding.md); outside it, the only available checker is another
model — which collapses the very gap the project depends on.

## Why the boundary is honest, not a hedge

The spec frames this as the reason the field does **not** treat execution-grounded
self-improving verification as a general RSI/AGI solution: it does not generalize past
checkable domains. And that is *exactly* why it is the right tool for a bounded build
that lives entirely inside that domain (spec §1, §8 — "Isn't … a general RSI or AGI
mechanism"). The caveat lives in the deliverable, not just the chat: the scope boundary
is stated up front and the out-of-scope regime (LLM-judge for fuzzy outputs) is named and
[deferred](../decisions/defer-formal-specmining-llmjudge.md).

## Where it appears in the stack

- [Scope: Formally-Checkable Only](../decisions/scope-formally-checkable-only.md) — the decision that fixes this boundary.
- [Execution Grounding](execution-grounding.md) — the property that *is* available inside the boundary.
- [Different-Machine Leverage](different-machine-leverage.md) — why a non-LLM verifier is possible only inside the boundary.
- [Binary vs Graded Verdict](verdict-binary-vs-graded.md) — the falsifier's verdict shape, which presupposes a checkable output.
- [Defer SMT / Spec-Mining / LLM-Judge](../decisions/defer-formal-specmining-llmjudge.md) — the out-of-scope fallback, explicitly parked.
- [csvnorm as First Target](../decisions/csvnorm-first-target.md) · [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md) — concrete tasks chosen to stay inside the boundary.

## Key distinctions

- **Formally-checkable vs merely automatable.** Many tasks can be *attempted* by a model;
  the boundary is narrower — the output must admit a *check that can fail it* by
  execution or formal verification, not just a plausible-looking answer.
- **Inside-boundary fallback vs out-of-boundary fallback.** *Inside* the boundary, when
  execution is partial the project pushes the oracle as high up the
  [grounding ladder](execution-grounding.md) as possible. *Outside* the boundary, the
  only fallback is an LLM-judge — and that regime is simply declared out of scope for
  this component.

## Sources

- `uploads/rsi-verifier-final-spec.md` §1 ("Domain boundary — read first; non-negotiable scope"), §8 (what it isn't).
