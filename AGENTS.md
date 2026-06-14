# LLM Wiki Framework Instructions

You are maintaining an LLM wiki repository. Treat the filesystem as the durable state. Chat context is temporary; important outcomes must be written into the repository.

## Non-Negotiable Boundaries

- Never modify original files in `raw/inbox/`.
- Never treat `raw/inbox/` files as publishable source pages.
- Promote inbox material into `raw/sources/` before updating wiki knowledge layers.
- Do not add invented facts. If a fact is inferred, label it as an inference.
- Prefer UK English in promoted source files and wiki pages, except inside direct quotations and source titles.
- Preserve citations and provenance for every material claim.
- Keep domain-specific rules under `domains/<domain>/`, not in core framework files, unless the rule is generally useful.
- Maximise downstream retrieval quality during ingestion. The runtime app may only have Java/PostgreSQL retrieval plus a simple no-tool model running locally (on the local machine or an internal/on-premises network, not a cloud agent provider), so wiki pages must carry the structure, links, aliases, and evidence paths needed for strong results.
- Choose the correct wiki mode. Use `semantic-heavy` by default, and use specialised modes when material is identifier-heavy, temporal-heavy, evidence-heavy, decision-heavy, procedural-heavy, reference-heavy, narrative-heavy, quantitative-heavy, or visual-heavy.
- For procedural material, preserve ordered steps and exact tokens. Do not omit, invent, reorder, or silently merge steps. Surface conflicts for review.

## Read Order

For ingestion:

1. `core/workflows/ingest.md`
2. Relevant `domains/<domain>/AGENTS.md`, if any
3. Relevant skill under `core/skills/`
4. Source material in `raw/inbox/`
5. Existing `wiki/index.md`
6. Existing pages likely to be affected

For querying:

1. `core/workflows/query.md`
2. Inspect `domains/` and identify any domain that applies to the question.
3. Read relevant `domains/<domain>/AGENTS.md` files before selecting wiki pages.
4. Apply the domain's `Retrieval Rules` before the generic retrieval rules below.
5. Read `wiki/index.md`.
6. Read relevant wiki pages selected by domain rules and `wiki/index.md`.
7. Read `raw/sources/` pages only when source-level evidence is needed.

For Java/PostgreSQL retrieval apps:

1. `core/workflows/retrieval-app.md`
2. Relevant `domains/<domain>/AGENTS.md`
3. `wiki/index.md`
4. Indexed wiki pages and promoted sources
5. No-tool model prompt contract

For linting:

1. `core/workflows/lint.md`
2. `wiki/index.md`
3. `wiki/log.md`
4. Pages selected by the lint pass

## Required Output Discipline

Every ingest must leave the repository in a navigable state:

- `wiki/index.md` reflects new and changed pages.
- `wiki/log.md` has an append-only entry.
- New pages include frontmatter following `core/schemas/wiki-page.schema.md`.
- Source pages include machine-readable metadata following `core/schemas/source-page.schema.md`.
- Promoted source pages start with visible metadata, then assets, then main content.
- Every ingestion ends with workflow verification recorded in the promoted source and `wiki/log.md`.
- Cross-links are added where a reader would naturally expect them.
- Retrieval handles are added where useful: aliases, acronyms, identifiers, exact terms, semantic descriptions, backlinks, source-evidence links, and reusable `wiki/queries`.
- Pages are chunkable and useful under QMD-style retrieval: query expansion, lexical search, semantic search, RRF fusion, reranking, linked-page expansion, and source-evidence expansion.
- Every wiki page declares `wiki_mode`, freshness, confidence, applicability, review status, retrieval terms, semantic summary, and whether exact source evidence is required.
- Identifier-heavy and procedural pages preserve exact terms, commands, paths, flags, labels, error codes, endpoint names, and step order.
- Conflicting procedures or solutions from multiple sources are recorded for review rather than collapsed into a single summary.
- Contradictions, uncertainty, and missing data are recorded explicitly.

## Retrieval Policy

Retrieval must be domain-aware.

1. Domain rules have priority over core defaults whenever they are stricter or more specific.
2. If multiple domains apply, read all relevant domain instructions and merge their retrieval rules. If they conflict, report the conflict and prefer the rule that is most specific to the question.
3. If no domain applies, use the generic `wiki/index.md` first workflow.
4. Start broad questions from domain routing pages when a domain defines them; otherwise start from `wiki/index.md`.
5. Use wiki pages for orientation, synthesis, concepts, and entity context.
6. Use `raw/sources/` for exact evidence, direct quotations, tables, calculations, legal or policy wording, and disputed claims.
7. Do not use `raw/inbox/` for retrieval answers unless explicitly auditing extraction or source-promotion quality.
8. When a domain names preferred sources, canonical pages, forbidden sources, citation rules, freshness rules, or ranking rules, follow those before generic search order.
9. If retrieval is incomplete, say which layer was checked and which expected layer or source was missing.

## App Boundary

Authoring agents may use tools to fetch, extract, edit, verify, and commit repository files.

Web apps should normally not depend on model tool calling. A Java + PostgreSQL app should:

1. sync this repo;
2. parse and index `domains/`, `wiki/`, and `raw/sources/`;
3. use text embeddings, full-text search, and reranking outside the model;
4. build a complete context packet;
5. call a no-tool AI model for answer generation;
6. store proposed ingestion improvements as drafts for later authoring-agent review.

Sources and wiki pages should be searchable from PostgreSQL. Assets should remain addressable from filesystem or object storage for display, with asset metadata and links indexed in PostgreSQL.

Any app-orchestrated agent loop must be finite. It must define maximum attempts, success criteria, failure criteria, and a `NO_RESULT` stop signal when retrieval or optimisation cannot produce enough evidence.

The database is a serving and indexing layer. The repository remains the durable knowledge contract.
