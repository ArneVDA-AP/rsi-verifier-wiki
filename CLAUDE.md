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

## Routing — where does new work go? (decide this *before* writing)

The single biggest source of friction is not *how* to write a page but *whether* to write one at
all, and *which* bucket it lands in. Work top-to-bottom; stop at the first match:

1. **A recurring operational / Windows / harness / path trap** (cost build time, will bite again)?
   → **Do not create a page.** Append a numbered entry to the one running log
   [`findings/engineering-gotchas.md`](docs/findings/engineering-gotchas.md). The cp1252-decode,
   detached-`nohup`, deliverable-path, and `%TEMP%`-leak traps all live there as `## N.` entries.
2. **A new empirical result / insight / blocker** tied to a milestone (a run, an A/B, a null)?
   → new `findings/<slug>.md` (one finding per page).
3. **A significant architectural or empirical *choice*** (has options + a status)? → new
   `decisions/<slug>.md`.
4. **A cross-cutting *idea*** that already recurs on ≥2 other pages? → new `concepts/<slug>.md`.
   A one-off idea stays inline on the page that needs it — don't mint a concept page for it.
5. **A real subsystem/module** under `verifier/`? → new `components/<slug>.md`.
6. **Otherwise** it's a detail on a page that already exists — edit that page.

**The load-bearing rule:** a *single* trap/bug/fact becomes an **entry inside an existing page**;
only a topic that will be *linked to on its own* earns a new page (which then triggers the
[propagation checklist](#cross-referencing-rules)). When unsure between an entry and a page,
prefer the entry — splitting later is cheap, an orphaned thin page is not.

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

**Collection / log pages** (the exception to "one topic per page"). A few pages aggregate many
same-kind items: [`findings/engineering-gotchas.md`](docs/findings/engineering-gotchas.md)
(numbered operational traps), [`findings/mvp-bugs-found-by-running.md`](docs/findings/mvp-bugs-found-by-running.md),
and the [`components/tasks-and-benchmarks.md`](docs/components/tasks-and-benchmarks.md) ladder. To
add one, **match the page's existing internal shape** — for `engineering-gotchas.md` that is a
`## N. <title>` header then bold-lead **What happened. / Why it's nasty. / Fix.** paragraphs,
each citing the source file, the commit, and the *actual numbers* — then extend that page's own
**Lessons / Related / Sources**. Adding an entry needs **no new file, no nav edit, no catalog row**.

**Tags.** Reuse the *existing* vocabulary; do not coin synonyms. List what's in use first:
`grep -h '^tags:' docs/**/*.md | tr ',[]' '\n' | sort -u`. The set has already drifted
(`mutation` vs `mutation-engine` vs `mutation-score`; `null-result` vs `negative-result`;
`cegis` vs `cegis-loop`) — pick the closest existing slug rather than adding a new variant. Every
page carries **exactly one** structural tag (`component|concept|decision|finding|architecture`);
the rest are lowercase-kebab topic slugs already in use; milestone slugs are `mvp|v2|v3|v4|v5|v6`.

---

## Cross-referencing rules

- Every component page links every relevant concept page, and vice versa.
- Every decision page is linked from the component (or concept) it most affects.
- Every finding page is linked from the component it concerns.
- `index.md` lists every page in the catalog table.
- Relative links only (`../concepts/cegis.md`), never absolute paths.

**Page-level vs entry-level linking.** The bullets above govern **pages**: a standalone page gets
reciprocal links + a catalog row. A single **entry inside a collection page** (e.g. one new gotcha
in the running log) does **not** oblige touching every related page — link *outward* from the entry
and from the collection page's own Related, and add a back-link from a component page only when that
component is the entry's **primary home** (e.g. gotcha #6, the self-test temp-leak, back-links only
Experiment Harnesses and Core Types — its two homes — not every page that mentions mutation). Link
from the home(s) and stop; tangential back-links are noise.

**Propagation checklist — after adding a NEW page, do all of:**
1. add its path to `nav:` in `mkdocs.yml`, under the right section;
2. add a row to the matching catalog table in `docs/index.md` (Components / Concepts / Decisions / Findings);
3. add reciprocal links to the component ↔ concept ↔ decision/finding it concerns;
4. set frontmatter `title` + `tags` (one structural tag + existing topic slugs);
5. run the lint recipe (see *Build, lint, deploy*) and confirm a clean `--strict` build.

After adding only an **entry to a collection page**, steps 1–2 do **not** apply; do 3 lightly + 5.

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
- **Keep milestone/status markers current.** Page titles ("(MVP–v4)"), `**Status:**` lines, the
  index storyline, and the standing caveat all hard-code a milestone — these **drift** as the
  project advances (v5 has since shipped, merged to `master`, and is live, yet several pages still
  read "MVP–v4 / v4 in-flight"). When your edit touches such a page, correct its marker to match
  the code + `runs/` ground truth; don't preserve a stale "in-flight". The `index.md` ingest log is
  dated — **append** a dated line, never silently overwrite the history.

---

## Build, lint, deploy

- **Build + lint locally** (`mkdocs` 1.6+ is on PATH with `mkdocs-material`; a venv is optional):

  ```bash
  cd wiki && mkdocs build --strict -d /tmp/wiki_check   # --strict makes unresolved links/nav fatal
  ```

  A clean `--strict` build *is* the mechanical lint (it catches broken internal links and nav typos
  — the most common breakage). For a non-fatal scan: `mkdocs build 2>&1 | grep -iE "link|not found"`
  (empty output = clean). The **judgement** half is not automated — confirm by eye: every component
  in `architecture.md` has a page; every concept used on ≥2 pages has its own page; the `index.md`
  catalog is complete; no stray `<!-- TODO -->`. Clean up any throwaway build dir afterward.
- **Repo topology** (verify, don't assume). The wiki **source** is tracked **inside this private
  verifier repo** — `git ls-files wiki/` lists it; it is *not* a separate checkout. So committing a
  wiki edit is a normal commit in this repo (only `wiki/site/` is gitignored). The **published**
  site is a *separate*, public, **docs-only** GitHub Pages target
  (https://arnevda-ap.github.io/rsi-verifier-wiki/) — the verifier source never appears there.
- **Deploy is the author's decision, never the agent's.** Do not `mkdocs gh-deploy` (and don't guess
  the publish remote wiring) without explicit OK. Build to verify, then stop.
