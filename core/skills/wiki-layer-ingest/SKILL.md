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

## Procedure

1. Read `wiki/index.md`.
2. Read the promoted source.
3. Identify authors, entities, concepts, places, dates, claims, queries, and synthesis opportunities.
4. Search existing pages for overlap.
5. Update or create the smallest useful set of pages.
6. Add source evidence and links.
7. Update `wiki/index.md`.
8. Append to `wiki/log.md`.
9. Run a quick link and provenance check.
