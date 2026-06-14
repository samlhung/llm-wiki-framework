# Ingest Workflow

Use this workflow when new material needs to become wiki knowledge.

The output must be optimised for the strongest possible downstream retrieval layer, such as a Java Spring Boot + PostgreSQL app using full-text search, text embeddings, vector search, Reciprocal Rank Fusion, reranking, and simple no-tool AI model APIs. The ingestion agent has tools; the retrieval app may not. Therefore, ingestion must do the hard structuring work before query time.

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
4. Choose the wiki ingestion mode:
   - `semantic-heavy` is the default. Use it for concepts, research, analysis, narrative material, synthesis, and materials where semantic meaning matters more than exact tokens.
   - `identifier-heavy` is for procedural documentation, operational runbooks, API references, configuration guides, legal/policy clauses, command references, code-adjacent documentation, product IDs, error codes, tickets, and any material where exact terms, tokens, order, or step identity matter.
   - Use specialised modes when appropriate: `temporal-heavy`, `evidence-heavy`, `decision-heavy`, `procedural-heavy`, `reference-heavy`, `narrative-heavy`, `quantitative-heavy`, or `visual-heavy`.
   - Use `wiki_mode` for the primary mode and `secondary_modes` for additional concerns.
5. Check whether a domain extension applies under `domains/<domain>/`.

## Wiki Ingestion Modes

### Semantic-Heavy Mode

Use semantic-heavy mode by default.

Optimise for:

- concepts and relationships;
- synthesis across sources;
- natural-language search;
- entity and concept linking;
- contradictions and uncertainty;
- source-backed summaries.

### Identifier-Heavy Mode

Use identifier-heavy mode when exact terms, tokens, labels, commands, IDs, or ordered procedures are central to retrieval or correctness.

Optimise for:

- exact lexical search;
- aliases and acronyms;
- procedure names;
- ordered steps;
- commands, flags, configuration keys, endpoint names, error codes, ticket IDs, product names, legal clauses, and policy labels;
- token-preserving page headings;
- source-evidence links for every operational or procedural claim.

Identifier-heavy pages may still include semantic descriptions, but they must not weaken exact-token fidelity.

### Temporal-Heavy Mode

Use temporal-heavy mode for events, timelines, incidents, releases, regulations, project histories, and anything likely to become stale or superseded.

Optimise for:

- event date, source date, created date, modified date, effective date, and expiry date;
- `freshness_status`;
- `supersedes` and `superseded_by`;
- timeline links;
- current vs historical distinction.

### Evidence-Heavy Mode

Use evidence-heavy mode when claims require strong provenance.

Optimise for:

- claim-by-claim citations;
- confidence values;
- quote support;
- source priority;
- disputed or incomplete evidence markers;
- clear separation of fact, synthesis, inference, and uncertainty.

### Decision-Heavy Mode

Use decision-heavy mode for architecture, business, product, governance, and policy decisions.

Optimise for:

- decision date and owner;
- options considered;
- rationale;
- assumptions and constraints;
- rejected alternatives;
- consequences;
- reversal criteria.

### Procedural-Heavy Mode

Use procedural-heavy mode when ordered action matters.

Optimise for:

- step order;
- prerequisites;
- warnings;
- commands and parameters;
- validation;
- rollback;
- expected outcomes;
- procedural conflicts.

### Reference-Heavy Mode

Use reference-heavy mode for lookup-style material.

Optimise for:

- exact definitions;
- identifiers;
- examples;
- compatibility;
- deprecation;
- stable tables.

### Narrative-Heavy Mode

Use narrative-heavy mode for books, interviews, transcripts, meeting records, historical accounts, and interpretation-sensitive material.

Optimise for:

- actors;
- chronology;
- themes;
- direct quotations;
- source facts separated from interpretation.

### Quantitative-Heavy Mode

Use quantitative-heavy mode for numeric data, spreadsheets, tables, KPIs, reports, charts, and calculations.

Optimise for:

- units;
- formulas;
- assumptions;
- calculation checks;
- table lineage;
- chart provenance;
- numeric contradictions.

### Visual-Heavy Mode

Use visual-heavy mode for diagrams, screenshots, maps, slide decks, architecture drawings, and figure-led sources.

Optimise for:

- asset descriptions;
- OCR and alt text;
- figure-to-text links;
- visual entities;
- layout notes;
- relationship between visual evidence and written claims.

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

## Heading and Structure Transformation

During source promotion and wiki ingestion, inspect the source heading hierarchy and page structure.

Allowed:

- rewrite weak, vague, duplicated, or extraction-damaged headings;
- split overloaded sections;
- merge tiny sections when no information is lost;
- rearrange non-procedural sections for clearer publish-quality reading and better retrieval;
- introduce subject-specific headings that make lexical and semantic retrieval stronger.

Required:

1. Preserve all source information overall.
2. Keep source meaning intact.
3. Keep tables, figures, notes, caveats, and citations attached to the relevant content.
4. Preserve procedural step order when order matters.
5. Preserve chronology in temporal-heavy pages unless explicitly reorganising into a clearly labelled thematic section.
6. Preserve exact headings or labels when they are identifiers, UI labels, commands, policy clauses, legal clauses, API names, error messages, or otherwise token-sensitive.
7. Record ambiguity when a heading cannot be confidently mapped.
8. Do not invent new information to make a heading structure look complete.

The final heading structure should be better for humans and retrieval than the raw source structure, but it must remain faithful.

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

## Procedural Material Rules

When a source contains solutions, procedures, runbooks, ordered steps, troubleshooting flows, configuration sequences, recipes, checklists, or operational instructions:

1. Preserve step order exactly unless the source explicitly says the order is optional.
2. Preserve required conditions, prerequisites, warnings, rollback steps, validation steps, and expected outcomes.
3. Do not omit steps that look repetitive, obvious, low-level, or environment-specific.
4. Do not invent missing steps, commands, parameters, or validation checks.
5. Do not merge steps from multiple sources into one procedure unless the sources agree and provenance remains clear.
6. Keep commands, flags, identifiers, paths, keys, API names, UI labels, error messages, and tokens exact.
7. If multiple sources disagree on steps, order, prerequisites, expected output, or command syntax, surface the conflict in `wiki/claims/`, `wiki/synthesis/`, or a review-oriented `wiki/queries` page.
8. Mark conflicting procedures as needing review instead of silently summarising them into one answer.
9. Link each procedure or disputed step back to promoted source evidence.
10. Prefer identifier-heavy mode for procedural material unless a domain rule says otherwise.

## Stage 3.5: Retrieval Optimisation

Before navigation and logging, optimise the ingested result for Java/PostgreSQL retrieval.

Required outputs:

1. Pages have clear titles, headings, and first paragraphs that work well as search snippets.
2. Important entities, concepts, claims, dates, places, and source notes are linked.
3. Synonyms, abbreviations, product names, identifiers, and alternate names are captured where they affect retrieval.
4. Claims that require exact evidence link back to promoted `raw/sources` pages.
5. Tables and calculations are kept close to explanatory text so chunking preserves context.
6. Domain-specific retrieval rules are applied and updated if the new source changes routing or source priority.
7. `wiki/queries` is updated when the source answers a reusable user question.
8. Contradictions and uncertainty are explicit so the retrieval layer can surface them.
9. The page structure supports stable chunking by heading path.
10. `raw/inbox` remains out of normal retrieval scope.

Retrieval maximisation requirements:

1. Add an explicit `Aliases` or equivalent section when alternate names, acronyms, IDs, spellings, or user search terms are likely.
2. Add concise page summaries that work as both full-text snippets and embedding input.
3. Write headings as natural retrieval handles, not vague labels.
4. Keep each chunk self-contained enough to survive vector retrieval without neighbouring sections.
5. Put exact terms and semantic descriptions close together so lexical and semantic retrieval both succeed.
6. Link from broad synthesis pages to narrow claim/entity/source pages and back again.
7. Mark high-value exact evidence so the retrieval layer can pull `raw/sources` after wiki search.
8. Add likely reusable user questions to `wiki/queries` when the source clearly answers them.
9. Update domain retrieval rules when the source changes preferred routing, ranking, freshness, or citation requirements.
10. Avoid duplicate pages; merge or cross-link existing pages so RRF and reranking do not split relevance across near-duplicates.
11. For identifier-heavy material, exact identifiers and likely search tokens appear in titles, aliases, headings, metadata, or nearby explanatory text.
12. For procedural material, steps remain ordered, complete, source-backed, and conflict-aware.
13. For temporal-heavy material, freshness, supersession, and effective dates are explicit.
14. For evidence-heavy material, claims carry confidence and source priority.
15. For quantitative-heavy material, units, formulas, assumptions, and calculation checks are explicit.
16. For visual-heavy material, assets have displayable links, descriptions, and nearby text for retrieval.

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
11. Source headings were inspected and transformed only where faithful.
12. Heading rearrangement preserved all information and did not detach caveats, tables, assets, or citations.
13. Wiki layer updates were completed where applicable.
14. Retrieval optimisation was completed for the selected wiki mode: titles, headings, summaries, aliases, identifiers, links, claims, source-evidence paths, domain routing, query propagation, and chunkable structure.
15. Cross-cutting metadata was set: freshness, confidence, source priority, applicability, review status, retrieval terms, semantic summary, supersession, and evidence requirement.
16. `wiki/index.md` was updated.
17. `wiki/log.md` was updated.
18. Procedural steps were preserved, or conflicts were surfaced for review, where applicable.
19. Any unresolved quality issue was recorded.

If any required check fails, mark the promoted source as `draft`, set `workflow_verification_status: "failed"`, and describe the failure in `## Workflow Verification`.

## Done Criteria

- New acquisitions or extractions have been written to `raw/inbox/`.
- The inbox material remains unchanged.
- The promoted source exists in `raw/sources/`.
- The promoted source starts with metadata, then assets, then publish-quality main content.
- The main content is human-readable, information-only, and free of workflow narration.
- Assets used by the promoted source exist in `raw/sources/assets/`.
- Wiki pages cite the promoted source.
- Wiki pages are maximised for QMD-style retrieval: query expansion, full-text search, embeddings, RRF fusion, reranking, linked-page expansion, source-evidence expansion, and no-tool model context packing.
- The selected wiki mode is clear and followed.
- Cross-cutting metadata is complete enough for retrieval filtering, ranking, freshness checks, and evidence selection.
- Procedural material preserves ordered steps and surfaces conflicts for review.
- `wiki/index.md` and `wiki/log.md` are updated.
- Workflow verification has passed or failures are explicitly documented.
- Any quality failures are documented in the log.
