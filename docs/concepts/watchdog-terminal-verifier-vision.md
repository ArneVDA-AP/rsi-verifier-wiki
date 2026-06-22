---
title: "Watchdog + Terminal Verifier Vision"
tags: [vision, north-star, srl, watchdog, terminal-verifier, rsi, concept]
---

# Watchdog + Terminal Verifier Vision

**One line:** The project's north-star — an AI equivalent of human self-regulated / recursive self-improvement — is a *multi-layered* verifier that runs **both continuously (a watchdog, during generation) and terminally (at the end)**, recursively strengthening itself across cycles; the current build is only the terminal+reflection layer of that larger system.

!!! note "Vision, not current state"
    This page records the project's **intent/north-star** (a durable design memory), not a built or measured capability. The watchdog/continuous layer described here is **not implemented**. The original 2026-06-20 north-star memory framed it as the *"v3+ direction"*; v3 and v4 then both shipped *without* it (each spec explicitly scoping it out), so per the authority model the later deferral decision supersedes that dated intent — the watchdog is now the **v5+ direction**. Only the terminal+reflection layer exists today. The deferral decision and its v-number are recorded separately ([Watchdog Layer Deferred to v5+](../decisions/watchdog-layer-deferred.md)).

## Why this concept exists in this stack

Arne employs a self-regulated-learning (SRL) / recursive-self-improvement loop in his own work and wants to build the equivalent *for AIs*. The RSI Verifier is the seed of that system. The north-star is explicitly a complex system that functions as a verifier **constantly** (watchdog-like, monitoring during generation) **and** **at the end** (terminal verification) — mirroring how a human runs iterative recursive-self-improvement loops. Stated 2026-06-20; it is the load-bearing "why" behind the whole multi-iteration arc and governs what each v-iteration grows toward.

## How it applies here: the SRL loop *is* the verifier architecture blueprint

The four SRL phases map one-to-one onto verifier layers:

| SRL phase | Verifier layer | Status in this project |
|---|---|---|
| **Forethought** | Spec/task analysis — what "correct" means: the oracle + properties | Built ([TaskSpec Contract](../components/task-spec-contract.md), [Oracle Harness](../components/oracle-harness.md)) |
| **Performance with continuous monitoring** | A **WATCHDOG** verifier checking *during* generation — flags divergence early, feeds localized in-flight correction | **Not built** — deferred to v5+ (originally framed "v3+" in the 2026-06-20 memory; superseded as v3/v4 shipped without it — see [decision](../decisions/watchdog-layer-deferred.md)) |
| **Self-reflection** | The **TERMINAL** verifier: oracle + properties + accumulated counterexamples, banking what was missed | Built ([Falsifier](../components/falsifier.md), [Counterexample Accumulator](../components/counterexample-accumulator.md)) |
| **Recursive self-improvement** | The loop strengthens the *verifier itself* (accumulation → stronger check-set) and the method, across cycles | Partially built — the RSI mechanism exists; its empirical lift is so far flat |

### Where we are vs. the vision
MVP/v2/v3 built the **terminal + reflection** layer: falsify → bank counterexample → refine → accumulate. The vision adds (1) the **continuous/watchdog** layer (verify mid-generation), (2) multi-layer composition, and (3) provably-sound recursive strengthening. The intent is to build first-principles, step by step, toward that.

### The live connection (why current work serves the vision)
The decisive A/B at the heart of v2–v4 — a *minimal, localized* counterexample vs. a *coarse, suite-level* signal, measured by convergence efficiency — is, in miniature, a first empirical probe of the SRL principle that **specific, actionable self-feedback beats diffuse feedback**. A minimal-gradient win would be evidence that the future watchdog should emit *precise* in-flight signals rather than blunt pass/fail. This ties the vision directly to:

- [Counterexample Gradient Granularity](gradient-granularity.md) and [Depth vs Breadth (Conditional Bet)](depth-vs-breadth-conditional.md) — the granularity of the self-feedback signal.
- [Granularity to Convergence Efficiency (Open)](granularity-convergence-efficiency-open.md) — the still-open question whether finer feedback converges faster.
- [Passive vs Active Search](passive-vs-active-search.md) — the v4 pivot from passively *banking* counterexamples to actively *hunting* them, which a watchdog would do continuously.

So the watchdog vision is not a separate idea bolted on; it is the continuous-monitoring phase the current terminal layer is being shaped to grow into.

## Where it appears in the stack

- Grounds the [RSI on the Verifier](rsi-on-the-verifier.md) framing and its soundness requirement ([RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md)): a recursively self-improving verifier must keep a non-vanishing grounding (oracle + banked counterexamples) for the strengthening to stay sound.
- The watchdog layer is explicitly scoped *out* of the current builds — see [Watchdog Layer Deferred to v5+](../decisions/watchdog-layer-deferred.md).
- The flat RSI trajectory so far ([MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md), [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md), root cause [The Verifier Is Passive](../findings/v3-root-cause-passive.md)) is the gap between today's terminal layer and the active, multi-layer vision.

## Key distinctions

- **Terminal verifier (built) vs. watchdog verifier (vision):** terminal runs *after* a candidate is produced, on the whole artifact; watchdog runs *during* generation, emitting localized early-correction signals. Same correctness machinery, different time of application. Today only the terminal exists.
- **vs. the [CEGIS](cegis.md) loop:** CEGIS is the *terminal-layer* refine loop. The vision wraps CEGIS inside a larger continuous+terminal+recursive system; CEGIS is necessary but not the whole north-star.
- **Vision vs. proven:** everything on this page is intent. Nothing here claims a measured watchdog result — the watchdog does not yet exist.

## Sources

- Memory topic: `verifier-vision-multilayer-watchdog-srl.md` (project north-star, stated 2026-06-20). This is an *intent* source — superseded by code/results for any current-state claim. Note: this memory frames the watchdog as the **"v3+ direction"** (its lines 14, 18); the **"v5+"** figure used on this page comes instead from the [Watchdog Layer Deferred to v5+](../decisions/watchdog-layer-deferred.md) decision, which records how v3 and v4 each scoped the watchdog out (per their design specs), pushing it past those iterations.
- Related memory: `work-philosophy-srl-and-research-while-building.md` (the SRL meta-method) — referenced for the SRL-phase mapping.

## Related

- Concepts: [RSI on the Verifier](rsi-on-the-verifier.md) · [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md) · [CEGIS](cegis.md) · [Passive vs Active Search](passive-vs-active-search.md) · [Counterexample Gradient Granularity](gradient-granularity.md) · [Depth vs Breadth (Conditional Bet)](depth-vs-breadth-conditional.md) · [Granularity to Convergence Efficiency (Open)](granularity-convergence-efficiency-open.md)
- Decisions: [Watchdog Layer Deferred to v5+](../decisions/watchdog-layer-deferred.md) · [v3: Prove the Claims](../decisions/v3-prove-the-claims.md) · [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md)
- Components: [Falsifier (multi-rung)](../components/falsifier.md) · [Counterexample Accumulator](../components/counterexample-accumulator.md) · [CEGIS Loop](../components/cegis-loop.md)
- Findings: [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) · [v3 Claim-2 Flat/Negative](../findings/v3-claim2-flat-null.md) · [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md)
