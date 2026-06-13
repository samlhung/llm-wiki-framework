# Ingest Workflow

Use this workflow when new material needs to become wiki knowledge.

## Stage 0: Acquisition and Extraction

Use this stage when the material is not already available in `raw/inbox/`, or when a binary/container format needs a stable extracted representation.

Choose the relevant core intake skill:

- `core/skills/fetch-webpage` for a URL, including usable images and other local assets.
- `core/skills/extract-word` for Word documents.
- `core/skills/extract-pdf` for PDF files.
- `core/skills/extract-spreadsheet` for Excel and other spreadsheet files.
- `core/skills/extract-presentation` for PowerPoint and other slide decks.

The output of this stage belongs in `raw/inbox/<type>/`, with related assets under `raw/inbox/assets/<main-material-name>/`.

This stage captures or extracts material. It does not improve prose, verify calculations, normalise into UK English, or create wiki pages.

## Stage 1: Intake Triage

1. Identify the main material and its type-specific location under `raw/inbox/<type>/`.
2. Identify related assets under `raw/inbox/assets/<main-material-name>/`.
3. Determine whether the promoted source should be Markdown or HTML:
   - Use Markdown for mostly textual material, simple tables, references, and ordinary images.
   - Use HTML when layout, nested tables, sidebars, mathematical notation, or visual structure would lose meaning in Markdown.
4. Check whether a domain extension applies under `domains/<domain>/`.

## Stage 2: Faithful Source Promotion

Run the `core/skills/source-faithful-rewrite` skill.

The promoted file in `raw/sources/` must be a clean, publishable representation of the original material, not a dump. It must:

- start with complete machine-readable metadata;
- include a visible metadata section with file name, URL, version or revision, author, source creation date, source modified date, capture or extraction date, and promotion date when available;
- include an assets section before the main content, listing every asset used in the page with descriptions and source context;
- present the main content as a human-readable, information-only, publish-like wiki/reference page;
- avoid workflow narration, extraction-debug notes, and generic rewrite labels in the main content;
- preserve all source information;
- add no invented information;
- use UK English unless quoting;
- correct spelling and grammar unless quoting;
- preserve quotations exactly;
- preserve tables accurately;
- verify links where network access is available;
- fix mathematical notation;
- verify calculations;
- move and rename assets into `raw/sources/assets/` with meaningful names;
- record provenance in machine-readable metadata.

## Stage 3: Wiki Layer Integration

Run the `core/skills/wiki-layer-ingest` skill against the promoted source, not the inbox material.

Update the relevant layers:

- `wiki/sources/` for source notes and source-level summaries;
- `wiki/authors/` for people or organisations that authored material;
- `wiki/entities/` for named organisations, products, systems, people, or other concrete entities;
- `wiki/concepts/` for reusable ideas, mechanisms, methods, models, themes, and definitions;
- `wiki/places/` for locations;
- `wiki/dates/` for dated events and timelines;
- `wiki/claims/` for important factual claims that need provenance or may be disputed;
- `wiki/queries/` for open queries, Q&A propagation, and research prompts;
- `wiki/synthesis/` for cross-source summaries, comparisons, contradictions, and higher-level analysis.

## Stage 4: Navigation and Log

1. Update `wiki/index.md`.
2. Append an entry to `wiki/log.md` using the format in `core/templates/log-entry.md`.
3. Record contradictions and uncertainty rather than smoothing them away.
4. Confirm that new pages have backlinks and outbound links where useful.

## Stage 5: Ingestion Verification

Run the `core/skills/ingestion-verification` skill.

Before declaring ingestion complete, verify the full workflow and record the result in both the promoted source and `wiki/log.md`.

Required checks:

1. The source came from `raw/inbox/` or was captured there by a core intake skill.
2. The inbox material was not modified.
3. Source metadata was captured at the top of the promoted source.
4. The assets section appears before the main content.
5. Every asset used in the page is listed with a description and source context.
6. The faithful rewrite contains no invented information.
7. UK English, spelling, and grammar checks were completed except for quotations.
8. Tables were checked against the source.
9. Mathematical notation and calculations were checked or marked not applicable.
10. Links were checked or explicitly marked unchecked with a reason.
11. Wiki layer updates were completed where applicable.
12. `wiki/index.md` was updated.
13. `wiki/log.md` was updated.
14. Any unresolved quality issue was recorded.

If any required check fails, mark the promoted source as `draft`, set `workflow_verification_status: "failed"`, and describe the failure in `## Workflow Verification`.

## Done Criteria

- New acquisitions or extractions have been written to `raw/inbox/`.
- The inbox material remains unchanged.
- The promoted source exists in `raw/sources/`.
- The promoted source starts with metadata, then assets, then publish-quality main content.
- The main content is human-readable, information-only, and free of workflow narration.
- Assets used by the promoted source exist in `raw/sources/assets/`.
- Wiki pages cite the promoted source.
- `wiki/index.md` and `wiki/log.md` are updated.
- Workflow verification has passed or failures are explicitly documented.
- Any quality failures are documented in the log.
