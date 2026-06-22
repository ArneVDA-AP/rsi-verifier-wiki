---
title: "Watchdog Layer Deferred to v5+"
tags: [watchdog, vision, srl, sequencing, decision]
---

# Watchdog Layer Deferred to v5+

**Status:** Deferred
**Date/version:** stated 2026-06-20; re-affirmed each iteration (gated on the active-search result)

## Context

The project's north-star is bigger than the current build: an AI equivalent of human
recursive self-improvement — a **multi-layered verifier that runs BOTH continuously
(watchdog-like, monitoring *during* generation) AND terminally (final verification),
recursively self-improving**. This mirrors the self-regulated-learning (SRL) loop the
author uses as the architecture blueprint
(`~/.claude/.../memory/verifier-vision-multilayer-watchdog-srl.md`):

- **Forethought** = spec/task analysis (what "correct" means; the properties/oracle).
- **Performance with continuous monitoring** = the **watchdog** verifier that checks
  *during* generation and feeds localized in-flight correction — *the layer not yet built*.
- **Self-reflection** = the **terminal** verifier (oracle + properties + accumulated
  counterexamples) + banking what was missed.
- **Recursive self-improvement** = the loop strengthening the verifier itself across cycles.

The build so far (MVP/v2/v3) has only constructed the **terminal + reflection** layer:
falsify → bank CE → refine → accumulate. The continuous/watchdog layer is the genuinely
new, harder piece.

## Options

| Option | Sequencing | Why kept / rejected |
|---|---|---|
| **Defer the watchdog; prove the terminal-layer claims first** (chosen) | watchdog gated on active-search working | The terminal layer's two spec claims (depth>breadth, RSI real) are *still unproven*; building a more complex layer on an unproven foundation would compound risk. Honest foundation first. |
| Build the watchdog now | jump to the north-star | **Rejected** — premature. The watchdog should emit *precise in-flight signals*; whether precise localized feedback even helps is exactly what the terminal-layer depth/RSI experiments are probing in miniature. |

## Decision

**Defer the watchdog/continuous layer to v5+, explicitly gated on the terminal-layer
self-improvement working first.** v3 stated this as scope ("Not the watchdog/continuous
layer — deferred to v4, explicitly gated on these two claims holding",
`docs/superpowers/specs/2026-06-20-v3-prove-the-claims-design.md`); v4 carried the same
gate forward, now keyed to the active-search result ("Not the watchdog/continuous layer —
still v5+, gated on active-search working",
`docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md`).

The gate is substantive, not bureaucratic: the v2/v3 experiments — minimal localized
counterexample vs coarse suite-level signal — are, in miniature, a **first empirical probe
of the SRL principle that specific, actionable self-feedback beats diffuse feedback**. A
clean depth/RSI win is the evidence that a watchdog emitting precise in-flight signals is
worth building at all.

## Consequences

- The current build stays scoped to the **terminal + reflection** layer; v4's active
  search strengthens *that* layer's RSI rather than adding a new layer.
- The gate has **not yet opened**: v3's two claims came back null/negative
  ([v3 Claim-1 Null](../findings/v3-claim1-null.md),
  [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md)), and v4's active-search
  result is still pending ([v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)).
  So the watchdog remains correctly deferred.
- The deferral keeps the design honest: each iteration maps its choices back to the SRL
  phases, growing *toward* the multi-layer system rather than skipping to it.

## Sources

- `~/.claude/.../memory/verifier-vision-multilayer-watchdog-srl.md` — the north-star, the
  SRL→architecture mapping, and "where we are vs the vision."
- `docs/superpowers/specs/2026-06-20-v3-prove-the-claims-design.md` — v3 "What this is NOT"
  (watchdog deferred, gated on the two claims).
- `docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md` — v4 "What this is NOT"
  (watchdog still v5+, gated on active-search working).

## Related

- Concept: [Watchdog + Terminal Verifier Vision](../concepts/watchdog-terminal-verifier-vision.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Gradient Granularity](../concepts/gradient-granularity.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Decision: [v3: Prove the Claims](v3-prove-the-claims.md) · [v4: Pivot to Active Search](pivot-to-active-search-v4.md) · [Two Falsifiable Success Criteria](two-falsifiable-success-criteria.md)
- Finding: [v3 Claim-1 Null](../findings/v3-claim1-null.md) · [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)
