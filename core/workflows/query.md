# Query Workflow

Use this workflow when answering questions against the wiki.

## Retrieval Order

1. Identify whether the question belongs to one or more domains under `domains/`.
2. Read each relevant `domains/<domain>/AGENTS.md`.
3. Apply domain `Retrieval Rules` before the generic rules in this workflow.
4. If a domain defines routing pages, canonical pages, source ranking, freshness rules, or required citation rules, use those first.
5. Read `wiki/index.md` to locate the general wiki map and cross-domain pages.
6. Identify relevant wiki pages from both the domain rules and `wiki/index.md`.
7. Read promoted source pages in `raw/sources/` only when the answer needs direct evidence, exact wording, tables, calculations, provenance, or dispute resolution.
8. Do not retrieve from `raw/inbox/` unless the task is explicitly about auditing original intake, extraction quality, or source-promotion quality.
9. Answer with citations to wiki pages and promoted sources.
10. If the answer creates reusable knowledge, add or update a page under `wiki/queries/`, `wiki/synthesis/`, `wiki/concepts/`, or another suitable layer.
11. Append significant query-derived additions to `wiki/log.md`.

## Generic Retrieval Rules

Use these only after applicable domain retrieval rules have been read.

- Prefer `wiki/index.md` for broad routing.
- Prefer `wiki/synthesis/` for cross-source conclusions.
- Prefer `wiki/concepts/` for definitions and reusable ideas.
- Prefer `wiki/entities/` for named organisations, products, systems, people, and concrete things.
- Prefer `wiki/claims/` for disputed, high-impact, quantitative, or freshness-sensitive claims.
- Prefer `raw/sources/` for exact evidence, direct quotations, tables, calculations, and provenance.
- Treat `raw/inbox/` as out of normal retrieval scope.

Answers should distinguish:

- source-backed facts;
- synthesis across sources;
- inference;
- uncertainty;
- missing evidence.
