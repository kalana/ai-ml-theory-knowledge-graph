# AI-Research — LLM Wiki Schema

This vault is an LLM-maintained knowledge base (per Karpathy's LLM Wiki pattern: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). The human curates sources and asks questions; the LLM writes and maintains the wiki.

## Purpose

Two intertwined tracks:
1. **AI/ML research** — papers, articles, model releases, lab announcements. Build entity pages (models, labs, people, benchmarks), concept pages, and an evolving synthesis of the field.
2. **Course notes** — structured study material (e.g. Stanford's CS236 Deep Generative Models, CS224N Natural Language Processing with Deep Learning, CS221 Artificial Intelligence Principles and Techniques..etc). Lecture pages, concept pages shared with the research track, problem-set insights.

Course concepts and research concepts share one concept namespace — a paper about diffusion models and a lecture on diffusion models both link to `wiki/concepts/diffusion-models.md`.

## Directory layout

```
raw/                  # Source layer — graph-hidden. Original materials are immutable (LLM reads, NEVER modifies); sources/ is the one LLM-writable subfolder.
  assets/             # Images downloaded by Obsidian Web Clipper
  <course>/           # One folder per course (cs236/, cs221/, cs224n/, ...): raw notes as x.x.x-Title-notes.md — immutable
  sources/            # One summary page per ingested source (carries reading status) — LLM-written, graph-hidden
wiki/                 # LLM-owned, graph-visible knowledge layer. Generated pages live here.
  entities/           # Models, labs, people, benchmarks, tools
  concepts/           # Techniques, ideas, theory (shared by both tracks)
  courses/            # Per-course folders; pages are course-prefixed, e.g. courses/cs236/cs236-lecture-05.md
  projects/           # Active research projects — thoughts, hypotheses, progress; graph-visible
  syntheses/          # Cross-cutting analyses, comparisons, evolving theses
  reading-status.md   # Dataview listing of sources by reading status
index.md              # Content catalog — updated on every ingest
log.md                # Append-only chronological record
```

### Course naming

Lecture pages are **course-prefixed** to keep wikilinks unambiguous across courses: `wiki/courses/<course>/<course>-lecture-NN.md` (e.g. `cs236-lecture-01.md`, `cs221-lecture-03.md`). Raw notes keep their `x.x.x-Title-notes.md` names inside their course folder. Never create an unprefixed `lecture-NN.md`.

### Graph visibility

`raw/` (which includes `raw/sources/` and all `raw/<course>/` notes), `wiki/courses/`, and metadata files (`CLAUDE.md`, `index.md`, `log.md`, `wiki/reading-status.md`) are hidden from Obsidian's global graph via the exclusion filter in `.obsidian/graph.json`:

```
-path:"raw" -path:"wiki/courses" -path:"CLAUDE.md" -path:"index.md" -path:"log.md" -path:"wiki/reading-status.md"
```

The single `-path:"raw"` clause covers everything under `raw/` — so **source summary pages (`raw/sources/`) are graph-hidden by living there**; no separate filter clause is needed for them. Source nodes remain fully linkable and appear in backlinks and local graphs (only the *global* graph hides them). Preserve this filter — if graph settings are regenerated, restore it (note: Obsidian overwrites `graph.json` while running, so edit it only when Obsidian is closed). New folders holding raw, source, or lecture material, and new metadata files, should be added to the filter.

## Conventions

- Filenames: lowercase-kebab-case, `.md`.
- Links: Obsidian wikilinks `[[like-this]]`. Cross-reference generously — the graph view is a feature.
- Every wiki page starts with YAML frontmatter:

```yaml
---
type: source | entity | concept | lecture | project | synthesis | listing
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []        # wikilinks to source pages this draws on
---
```

- Pages of `type: source` (and lecture pages) additionally carry a reading state:

```yaml
status: to-read | skimmed | digested
```

- Concept and entity pages instead carry an update flag:

```yaml
flagged-updated: true   # set when the node is created or its content changes during an ingest
```

- Project pages carry a lifecycle field:

```yaml
status: active | paused | completed
```

### Projects

`wiki/projects/` holds one page per active research project — goals, hypotheses, running thoughts, findings. Project pages are **graph-visible** and should link generously to the concepts, entities, and syntheses they build on; they are hubs connecting the concept map to actual work. During ingest, if new material is relevant to an `active` project, add a cross-link from the project page (and set `flagged-updated: true` on it). The human owns project content direction; the LLM maintains links and files new related material.

### Reading status lifecycle

- On ingest, the LLM sets `status: to-read` on the source/lecture page. The human updates it to `skimmed` or `digested` as they read — the LLM never advances the reading state.
- Whenever an ingest or graph refresh **creates a new concept/entity node or updates an existing one's content**, the LLM sets `flagged-updated: true` on that node. The human clears the flag after reviewing the changes.
- `wiki/reading-status.md` lists sources by status and flagged nodes via Dataview queries — no manual maintenance needed, but schema changes must be reflected there.

### Writing style — first-principles, plain language

The human's maths (stats, algebra, calculus) is rusty. All wiki content — lecture pages, concepts, entities, syntheses — must be comprehensible without heavy maths, while losing **no** technical content, citations, or wikilinks. Rules:

- **Every non-trivial formula gets a plain-English reading** immediately after it ("In words: …" / "Plain reading: …") — what the symbols are *saying*, not just what they are.
- **Explain from first principles**: don't assume the reader remembers what a Jacobian, KL divergence, or expectation is; give a one-line grounding at first use on a page.
- **Use short running examples and analogies** where they genuinely aid comprehension. Reuse the vault's established analogy vocabulary rather than inventing rivals: cake = partition function/normalisation; terrain + uphill arrows = density + score; rubber sheet = contrastive divergence; compass = score inside samplers; desert-between-towns = untrained low-density regions; sculptor's coarse-to-fine chisels = noise schedule/annealing; ink in water = forward SDE; dough stretching = change of variables; counterfeiter vs detective = GAN; earth-moving piles = Wasserstein; Morse code = likelihood-as-compression; polling = Monte Carlo.
- **Stay concise**: intuition supplements the maths, never replaces it, and never balloons a page — target roughly the existing page length (+~50% at most). No essay-length digressions.
- When revising existing pages, keep the current tone and summaries; *add* explanation rather than rewrite for its own sake.

- Claims in wiki pages cite their source page: `([[attention-is-all-you-need]])` (source pages live in `raw/sources/`; cite by bare filename — Obsidian resolves it regardless of folder).
- When new information contradicts an existing claim, don't silently overwrite — note the contradiction explicitly with both sources and dates.
- Keep pages focused. When a page grows lengthy or starts covering multiple distinct aspects, split it: create sub-concept pages for each aspect, keep the parent as an overview that links to its children, update all backlinks to point at the most specific page, and set `flagged-updated: true` on every page touched. Splits happen during ingest or refresh whenever noticed — don't wait to be asked.

## Workflows

Two Claude skills are the canonical entry points for vault operations:

- **`/kw-file-to-research`** — ingest content (URLs, papers, clippings, lecture notes, chat summaries) into this vault, following the workflows below.
- **`/kw-refresh-graph`** — maintenance pass: dead links, renamed targets, missing cross-references, index/log reconciliation (see Lint).

### Ingest
When the user drops a source in `raw/` and says to ingest it:
1. Read the source fully (view referenced images in `raw/assets/` separately if present).
2. Discuss key takeaways with the user briefly.
3. Write a summary page in `raw/sources/` with `status: to-read` (source pages are graph-hidden — see Graph visibility). If the source page already exists with `skimmed`/`digested`, keep the human's status unchanged.
4. Create/update relevant entity and concept pages (a single source may touch 10+ pages). Follow the **Writing style** conventions — plain-English readings after formulas, first-principles grounding, established analogies. Set `flagged-updated: true` on every node created or content-updated.
5. If the material relates to an `active` project in `wiki/projects/`, cross-link it from the project page and flag the project.
6. Update `index.md`.
7. Append to `log.md`: `## [YYYY-MM-DD] ingest | Source Title` (and prune entries older than 3 months).

### Log

This is a compact log. One bullet per entry: `- **[YYYY-MM-DD] ingest|query|lint|note | Title** — details`. No headings.
The log never grows beyond 3 months: on any operation that touches `log.md`, REMOVE entries older than 3 months. This prunes **log entries only** — never delete the raw/source/wiki files those entries refer to.

### Query
1. Read `index.md` first to locate relevant pages, then drill in.
2. Synthesize an answer with citations to wiki pages.
3. If the answer is a durable artifact (comparison, analysis, connection), offer to file it into `wiki/syntheses/` and log it: `## [YYYY-MM-DD] query | Question`.

### Lint
On request, health-check the wiki: contradictions between pages, stale claims, orphan pages, concepts mentioned but lacking pages, missing cross-references, data gaps worth a web search. Report findings, fix approved items, log: `## [YYYY-MM-DD] lint | summary`.

### Course lecture ingest
Lecture transcripts/notes go in `raw/<course>/` (e.g. `raw/cs236/`, `raw/cs221/`) and are kept there permanently, then: create `wiki/courses/<course>/<course>-lecture-NN.md`, extract concepts into `wiki/concepts/` (shared with research track), update index and log. Lecture and concept pages follow the **Writing style** conventions — mathematical content must carry plain-English readings and first-principles explanations alongside the formalism. Both the raw notes and the lecture pages are graph-hidden (see Graph visibility) but referenced via wikilinks from concept pages.

## Ground rules

- Never modify original materials in `raw/` (`raw/assets/`, `raw/<course>/`). The one exception is `raw/sources/`, which the LLM owns and maintains (source summary pages).
- Never advance a source's reading `status` — only the human marks `skimmed`/`digested`. The LLM only sets `to-read` (sources) and `flagged-updated` (concepts/entities); only the human clears flags.
- Never delete wiki pages without asking.
- Update `index.md` and `log.md` on every operation that changes the wiki.
- Prefer updating existing pages over creating near-duplicates — check the index first.
- This schema is co-evolved: when a workflow feels wrong, propose an edit to this file.
