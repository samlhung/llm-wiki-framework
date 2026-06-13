# LLM Wiki Framework

A filesystem-native framework for building LLM-maintained wikis from curated source material.

This repository instantiates the pattern from Andrej Karpathy's LLM Wiki idea: raw sources remain preserved, while an LLM incrementally maintains a structured, interlinked wiki that compounds over time.

## Repository Shape

```text
.
├── AGENTS.md
├── core/
│   ├── workflows/
│   ├── skills/
│   ├── schemas/
│   └── templates/
├── domains/
│   └── _template/
├── raw/
│   ├── inbox/
│   └── sources/
└── wiki/
    ├── index.md
    ├── log.md
    ├── authors/
    ├── entities/
    ├── concepts/
    ├── places/
    ├── dates/
    ├── synthesis/
    ├── sources/
    ├── claims/
    └── queries/
```

## Layer Contract

`raw/inbox/` is immutable intake. Put original material here by type, for example `webpages/`, `words/`, `pdfs/`, and `spreadsheets/`. Assets captured with a main material live under `raw/inbox/assets/<main-material-name>/`.

`raw/sources/` is the faithful promoted source layer. Files here are rewritten from inbox material into publishable Markdown or HTML. They are not raw dumps, extraction logs, or agent work notes. They must be human-readable, information-only, publish-like wiki/reference pages that preserve all information, add no invented information, use UK English, correct spelling and grammar except inside quotes, fix mathematical notation, verify calculations, preserve tables accurately, and use verified links.

`raw/sources/assets/` contains promoted assets with meaningful names derived from nearby text and usage context.

Every promoted Markdown or HTML source starts with metadata, then an assets inventory, then the main content. It ends with workflow verification so ingestion quality is auditable.

`wiki/` is the LLM-maintained knowledge layer. It contains indexed synthesis, source notes, authors, entities, concepts, places, dates, claims, queries, contradictions, and cross-references.

`domains/` contains optional domain packs. Each domain can extend vocabulary, workflows, page types, quality gates, and naming rules without changing the core framework.

`core/` contains the reusable framework: workflows, skills, schemas, and templates.

## Canonical Flow

1. Acquire or extract original material into `raw/inbox/<type>/` using a core intake skill when useful.
2. Add related captured assets to `raw/inbox/assets/<main-material-name>/`.
3. Run `core/skills/source-faithful-rewrite` to promote the material into `raw/sources/`.
4. Run `core/skills/wiki-layer-ingest` to update the wiki layers from the promoted source.
5. Update `wiki/index.md` and append to `wiki/log.md`.
6. Complete ingestion verification and record the result in the promoted source and `wiki/log.md`.
7. Periodically run `core/skills/wiki-lint` to catch drift, stale claims, weak citations, missing pages, and orphaned knowledge.

Core intake skills include:

- `fetch-webpage` for fetching a webpage URL and all usable local assets.
- `extract-word` for extracting Word documents.
- `extract-pdf` for extracting PDFs.
- `extract-spreadsheet` for extracting Excel or other spreadsheet files.
- `extract-presentation` for extracting PowerPoint or other slide decks.

## Important Naming Note

This framework uses `raw/inbox/` as the canonical intake path. If a note, conversation, or external tool says `raw/income/`, treat that as an alias or typo and move the material into `raw/inbox/`.
