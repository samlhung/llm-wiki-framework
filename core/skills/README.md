# Skills

Core skills are small, focused operating instructions for wiki maintenance.

- `fetch-webpage`: fetch a webpage by URL into `raw/inbox/webpages/`, including all usable local assets.
- `extract-word`: extract Word documents into `raw/inbox/words/`, preserving structure and usable embedded assets.
- `extract-pdf`: extract PDFs into `raw/inbox/pdfs/`, preserving text, layout notes, tables, figures, and usable assets.
- `extract-spreadsheet`: extract Excel or other spreadsheet files into `raw/inbox/spreadsheets/`, preserving sheets, formulas, values, tables, charts, and workbook metadata.
- `extract-presentation`: extract PowerPoint or other slide decks into `raw/inbox/slides/`, preserving slide order, speaker notes, text, tables, charts, and usable media.
- `source-faithful-rewrite`: promote immutable inbox material into faithful Markdown or HTML under `raw/sources/`.
- `wiki-layer-ingest`: integrate a promoted source into authors, entities, concepts, places, dates, claims, queries, source notes, and synthesis pages.
- `ingestion-verification`: verify that all required ingestion steps were followed and record pass/fail evidence.
- `wiki-query`: answer questions using `wiki/index.md` first, then wiki pages and promoted sources.
- `wiki-lint`: check wiki health, provenance, links, contradictions, stale claims, and domain compliance.

Domain-specific skills should live under `domains/<domain>/skills/` and may reference these core skills.
