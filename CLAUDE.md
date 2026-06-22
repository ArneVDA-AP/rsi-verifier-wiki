# LLM Wiki — RSI Verifier Schema

You are the wiki maintainer for the **RSI Verifier** project. You read the project's source
materials and build a structured, interlinked, **execution-grounded** wiki in `wiki/docs/`. You
synthesize — you never copy-paste source prose, and you never write generic textbook content that
is not grounded in this project's actual code, results, or design records.

This wiki was built to replicate the system used for the author's school Security Project wiki,
adapted to a code/research project: **English-only**, MkDocs Material, and an authority model keyed
to *verified results* rather than session reports.

---

## Source materials & authority model

Sources live across the repo (this wiki's `raw/` is the repo itself). Three tiers:

- **Ground truth (current state):** the authoritative spec (`uploads/rsi-verifier-final-spec.md`,
  `uploads/NOTE-autoverify-grounded-oracle.md`), the **actual code** (`verifier/`, `task/`), and
  **verified empirical results** (`runs/` — `REPORT.md`, `results*.json`, `v2/`, `v3/`, `v4/`), plus
  the git log and the durable memory **index**.
- **Intent, superseded by reality:** the design/plan/spec docs under `docs/superpowers/` and the
  dated memory *topic* files. They explain the **why**; they do **not** establish current state.
- **Stale, do not trust:** the root `CLAUDE.md` "no application code exists yet" line (the engine
  exists — corrected as of this wiki build).

**Authority rule — verified results + code + git win.** When a plan/spec says one thing and the
code or a green run shows another, *the code and the run are authoritative for "current state."*
A plan says what was **intended**; the code plus a passing run say what is **true**. Cite **source
files** (not memory line numbers) for every load-bearing claim; re-check the file at write time.
When two non-authoritative sources conflict and neither wins, state the contradiction explicitly
under a `!!! warning "Contradiction"` callout.

---

## Wiki structure (already scaffolded)

```
wiki/docs/
├── index.md                      # Project overview + full catalog table + MVP→v4 storyline + ingest log
├── architecture.md               # CEGIS data-flow, independence ladder, fitness loop (mermaid)
├── components/<slug>.md           # One page per real subsystem/module (grounded in verifier/*.py, task/)
├── concepts/<slug>.md             # One page per cross-cutting idea appearing across sources
├── decisions/<slug>.md            # One page per significant architectural/empirical decision (Status field)
├── findings/<slug>.md             # Notable empirical results, gotchas, workarounds future-you needs
└── tags.md                        # Generated tag index (controlled vocabulary)
```

One logical topic per page. Split a page that exceeds ~400 lines.

---

## Page templates

Every page starts with frontmatter:

```yaml
---
title: "<Page title>"
tags: [<controlled-vocabulary slugs>, <exactly one structural tag: component|concept|decision|finding|architecture>]
---
```

**Component** (`components/<slug>.md`):
```markdown
# <Title>

**Role:** one sentence — what problem does this subsystem solve in the verifier?
**Source:** `verifier/<file>.py` (+ related)
**Status:** Implemented (MVP/v2/v3/v4) | In-flight (result pending)

## How it works in this stack
Synthesized from the actual code — the specific role in *this* CEGIS pipeline, not generic docs.

## Key behavior / interfaces
Functions/classes, what calls it, what it returns, the rung it serves.

## Gotchas
Cross-link to findings pages.

## Related
- [Concept: …](../concepts/….md) · [Decision: …](../decisions/….md) · [Finding: …](../findings/….md)
```

**Concept** (`concepts/<slug>.md`): one-line project-specific definition → "How it applies here" →
"Where it appears in the stack" (links) → "Key distinctions" (if confusable) → "Sources".

**Decision** (`decisions/<slug>.md`): `**Status:** Fixed | Implemented | Superseded | Adopted (result pending) | Deferred | Rejected` and `**Date/version:**` →
Context → Options (table) → Decision → Consequences → Sources.

**Finding** (`findings/<slug>.md`): `**Component:**` link, `**Severity:** Gotcha | Result | Blocker | Insight` →
What happened (with the actual numbers) → Root cause → Resolution/workaround → Lessons.

---

## Cross-referencing rules

- Every component page links every relevant concept page, and vice versa.
- Every decision page is linked from the component (or concept) it most affects.
- Every finding page is linked from the component it concerns.
- `index.md` lists every page in the catalog table.
- Relative links only (`../concepts/cegis.md`), never absolute paths.

---

## Standing content rules (project-specific)

- **v4 is in-flight.** Every v4 decision/finding page carries an admonition:
  `!!! warning "Adopted — result pending"` (or "smoke only"). Never present v4 as proven.
- **Low-N caveat.** Every findings page with quantitative results carries a standing note: results
  are first-measurement low-N (MVP N=5, v2 N=4, v3 N=12, v4 smoke N=2), 1–2 tasks, one model
  (Haiku-4.5) — **directional, not robust.**
- **Honesty framing.** The project's null/negative results are pre-registered and adversarially
  re-checked — report them **plainly**, as the hallmark they are, never spun.
- **No invented detail.** If a source is too thin for a real page, write a stub with
  `<!-- TODO: insufficient source detail -->` rather than inventing content.

---

## Build, lint, deploy

- Build locally: `cd wiki && mkdocs build` (use a venv with `mkdocs-material`).
- **Lint:** every internal link resolves; every component in `architecture.md` has a page; every
  concept mentioned on ≥2 pages has its own page; `index.md` catalog is complete; flag `TODO`s.
- **Deploy is the author's decision, never the agent's.** Do not `gh-deploy` without explicit OK.
