---
title: "Defer SMT / Spec-Mining / LLM-Judge"
tags: [deferral, smt, spec-mining, llm-judge, independence-ladder, decision]
---

# Defer SMT / Spec-Mining / LLM-Judge

**Status:** Deferred
**Date/version:** Spec §3 / §7 (final build spec); the explicit "build the core first"
deferral list.

## Context

The full design names more rungs and mechanisms than the first build uses. The spec
deliberately holds several back until the grounded core stands and calibrates
(`uploads/rsi-verifier-final-spec.md` §7): *"Deferred until the core stands and
calibrates: the formal/SMT rung, specification mining, the no-oracle LLM-judge path,
and all panel-breadth work."* Each deferral has a distinct reason — some are
speculative grounding, one is out of scope entirely.

## Options

Per deferred item, the choice was "include now" vs "defer":

| Deferred item | Where it sits | Why deferred (not removed) |
|---|---|---|
| **Formal / SMT rung** (rung 2) | [Independence ladder](../concepts/independence-ladder.md) rung 2 — types, contracts, SMT, symbolic execution | Gives *completeness* where the domain allows, but heavy to stand up; defer until the grounded rungs (oracle, property, search) prove the loop. |
| **Specification mining** (Daikon-style) | RSI mechanism 4 | **Speculative grounding** — can mine *spurious* invariants; must be gated against the oracle. Kept subordinate to mechanisms 1–3 (see [RSI Driven by Coverage](rsi-driven-by-coverage.md)). |
| **No-oracle LLM-judge path** | the regime *outside* the scope boundary | The same-machine regime the project rejects (see [Different-Machine Leverage](../concepts/different-machine-leverage.md)); only relevant where there is no falsifier — out of scope. |
| **Panel-breadth work** | breadth axis | The project's bet is verifier *depth*, not panel breadth; breadth is exactly what the depth-beats-breadth criterion tests against, so it is not built into the core. |

## Decision

**Defer the formal/SMT rung, specification mining, the no-oracle LLM-judge path, and
all panel-breadth work** until the grounded core stands and calibrates. The first cut
uses only the honest, execution-grounded rungs: the
[frozen oracle](../concepts/frozen-oracle-anchor.md) (`pytest`),
[property-based testing](../components/property-differential.md) (Hypothesis), and
[counterexample accumulation](../components/counterexample-accumulator.md) — the CEGIS
verify-refine loop with `M = 3`, fitness measured by mutation testing.

The deferrals are *ordered* by the spec's grounded → speculative ranking: mechanisms
1–3 (grounded) drive RSI now; mechanism 4 (spec mining, speculative) waits and, when
added, validates every mined property against the human-authored oracle before it is
trusted.

## Consequences

- This is what keeps the [composition of mature primitives](compose-mature-primitives.md)
  *de-risked*: the one speculative primitive (spec mining) is held out, so an early
  failure can't be blamed on an unproven part.
- Spec mining's deferral is conditional, not permanent — it returns *subordinate*,
  gated against the [frozen-oracle anchor](../concepts/frozen-oracle-anchor.md) so it
  cannot inject a spurious property and produce a confidently-wrong verifier
  (the "spec-as-ceiling" danger).
- The LLM-judge deferral is really a *scope* statement: it belongs to the fuzzy regime
  the project is [scoped out of](scope-formally-checkable-only.md), and admitting it
  would break the [verifier-never-calls-LLM invariant](verifier-never-calls-llm.md).
- Panel-breadth being deferred is the flip side of the depth bet
  ([success criterion 1](two-falsifiable-success-criteria.md)): breadth is the *control
  arm*, not part of the verifier core.
- The SMT rung remains a real future rung-2 option; the
  [independence ladder](../concepts/independence-ladder.md) reserves its slot.

## Sources

- `uploads/rsi-verifier-final-spec.md` §7 (explicit deferral list), §3 (mechanism 4
  speculative, must be gated against the oracle), §4 (independence ladder, rung 2 =
  formal/symbolic), §5 (spec-as-ceiling danger).

## Related

- Concept: [Independence Ladder](../concepts/independence-ladder.md)
- Concept: [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md)
- Concept: [Different-Machine Leverage](../concepts/different-machine-leverage.md)
- Decision: [Scope: Formally-Checkable Only](scope-formally-checkable-only.md)
- Decision: [Compose Mature Primitives](compose-mature-primitives.md)
- Decision: [RSI Driven by Coverage (Mechanisms 1-3)](rsi-driven-by-coverage.md)
- Decision: [Invariant: The Verifier Never Calls an LLM](verifier-never-calls-llm.md)
- Decision: [Two Falsifiable Success Criteria](two-falsifiable-success-criteria.md)
