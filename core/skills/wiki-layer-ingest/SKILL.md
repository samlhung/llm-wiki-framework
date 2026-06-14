# Wiki Layer Ingest Skill

Use this skill after a source has been promoted into `raw/sources/`.

## Inputs

- A promoted source file under `raw/sources/`.
- Existing `wiki/index.md`.
- Relevant existing wiki pages.
- Optional domain instructions under `domains/<domain>/AGENTS.md`.

## Output

Updated wiki pages, `wiki/index.md`, and `wiki/log.md`.

## Rules

1. Read from promoted sources, not directly from inbox material.
2. Every material claim must cite a promoted source.
3. Preserve uncertainty and contradictions.
4. Update existing pages before creating duplicates.
5. Create new pages when a concept, entity, author, place, date, claim, or query will be reused.
6. Keep page titles and filenames stable, lowercase, and hyphenated.
7. Add backlinks and related-page links.
8. Do not hide disagreement between sources.
9. Maximise retrieval quality for Java/PostgreSQL retrieval with no-tool models.
10. Add aliases, acronyms, identifiers, synonyms, and likely user search terms when they improve lexical or semantic retrieval.
11. Keep sections chunkable: each important section should include enough context, citations, and links to be useful when retrieved alone.
12. Prefer updating domain retrieval rules when a new source changes routing, freshness, source priority, or citation expectations.
13. Choose the correct primary `wiki_mode`. Use `semantic-heavy` by default; use `identifier-heavy`, `temporal-heavy`, `evidence-heavy`, `decision-heavy`, `procedural-heavy`, `reference-heavy`, `narrative-heavy`, `quantitative-heavy`, or `visual-heavy` when the source requires it. Use `secondary_modes` for additional concerns.
14. Preserve procedural steps exactly: order, prerequisites, warnings, commands, validation, rollback, and expected outcomes.
15. Surface conflicting procedural steps for review; do not silently merge or summarise them.
16. Set cross-cutting metadata needed for retrieval filtering and ranking: freshness, confidence, source priority, applicability, review status, retrieval terms, semantic summary, supersession, and evidence requirement.

## Procedure

1. Read `wiki/index.md`.
2. Read the promoted source.
3. Choose the wiki mode.
4. Identify authors, entities, concepts, places, dates, claims, queries, procedures, identifiers, and synthesis opportunities.
5. Search existing pages for overlap.
6. Update or create the smallest useful set of pages.
7. Add source evidence and links.
8. Add retrieval handles: aliases, concise summaries, exact terms, semantic descriptions, backlinks, and source-evidence paths.
9. Preserve ordered procedures and exact identifiers where applicable.
10. Surface procedural conflicts in claims, synthesis, or queries for review.
11. Set freshness, confidence, source priority, applicability, supersession, review status, retrieval terms, semantic summary, and evidence requirement.
12. Update `wiki/queries` for reusable Q&A propagation.
13. Update domain retrieval rules if routing or ranking changes.
14. Update `wiki/index.md`.
15. Append to `wiki/log.md`.
16. Run a quick link, provenance, metadata, and retrieval-quality check.

## Retrieval Quality Check

Before finishing, check that:

- a lexical query using exact names, acronyms, IDs, or quoted phrases can find the page;
- a semantic query using natural language can find the page;
- linked-page expansion can move from synthesis to evidence and from evidence back to synthesis;
- claims can be traced to promoted sources;
- procedural steps can be traced to promoted sources without missing, reordering, or invented steps;
- conflicting procedures are marked for review instead of merged;
- high-value assets referenced by retrieved content can be displayed;
- no duplicate page will compete with this page for the same retrieval intent.
