# Ingestion Verification Skill

Use this skill as the final step of ingestion.

## Inputs

- The original inbox material under `raw/inbox/<type>/`.
- Related inbox assets under `raw/inbox/assets/<main-material-name>/`, if any.
- The promoted source under `raw/sources/`.
- Promoted assets under `raw/sources/assets/`, if any.
- Updated wiki pages.
- `wiki/index.md`.
- `wiki/log.md`.
- Relevant domain instructions under `domains/<domain>/AGENTS.md`, if any.

## Output

- Updated `## Workflow Verification` section in the promoted source.
- Updated `workflow_verification_status` metadata in the promoted source.
- Verification result recorded in `wiki/log.md`.

## Rules

1. Do not mark verification as passed unless every required workflow step has evidence.
2. Do not silently fix missing source facts during verification. Record failures and return the source to draft if needed.
3. Treat unchecked links, unchecked calculations, missing metadata, missing asset descriptions, missing wiki updates, or missing log entries as failures unless explicitly marked not applicable with a reason.
4. Verify domain-specific ingestion and retrieval rules when a domain applies.
5. If verification fails, set `faithfulness_status: "draft"` and `workflow_verification_status: "failed"`.
6. If verification passes, set `workflow_verification_status: "passed"`.

## Required Checks

1. The source came from `raw/inbox/` or was captured there by a core intake skill.
2. The inbox material was not modified.
3. Machine-readable metadata is present at the top of the promoted source.
4. Visible metadata appears before assets and main content.
5. Metadata includes file name, URL or `Unknown`, version or `Unknown`, author or `Unknown`, source creation date or `Unknown`, source modified date or `Unknown`, capture or extraction date, and promotion date.
6. The assets section appears before the main content.
7. Every asset used in the page is listed with a description, source context, and verification status.
8. Promoted assets exist in `raw/sources/assets/`.
9. The main content is a human-readable, publish-like information page.
10. The main content is not a file dump, extraction log, agent note, or workflow report.
11. The main content is a faithful rewrite of the source and contains no invented information.
12. UK English, spelling, and grammar checks were completed except for quotations.
13. Direct quotations remain exact.
14. Tables were checked against the source.
15. Mathematical notation and calculations were checked or marked not applicable.
16. Links were checked or explicitly marked unchecked with a reason.
17. Ambiguity, illegible content, extraction issues, and unresolved quality problems are recorded.
18. Source headings were inspected and transformed faithfully where useful.
19. Heading transformations preserved information, caveats, citations, assets, chronology, and procedural order where applicable.
20. Wiki layers were updated where applicable.
21. Retrieval optimisation was completed for lexical search, semantic search, RRF fusion, reranking, linked-page expansion, and source-evidence expansion.
22. Aliases, acronyms, identifiers, synonyms, and likely user search terms were added where useful.
23. Page sections are chunkable and contain enough context to be useful when retrieved alone.
24. `wiki/queries` was updated when reusable Q&A was found.
25. The selected primary `wiki_mode` and any `secondary_modes` are declared and followed.
26. Cross-cutting metadata is present: freshness, confidence, source priority, applicability, review status, retrieval terms, semantic summary, supersession, and evidence requirement.
27. Identifier-heavy pages preserve exact tokens, commands, labels, IDs, and procedure names.
28. Temporal-heavy pages distinguish current, historical, and superseded material.
29. Evidence-heavy pages cite material claims and mark disputed, inferred, or incomplete evidence.
30. Quantitative-heavy pages preserve units, formulas, assumptions, table lineage, and calculation checks.
31. Visual-heavy pages include asset descriptions, display links, and figure-to-text context.
32. Procedural steps preserve source order, prerequisites, warnings, validation, rollback, and expected outcomes.
33. Conflicting procedural steps from multiple sources are surfaced for review instead of merged.
34. Domain-specific retrieval rules were applied or updated where relevant.
35. `wiki/index.md` was updated.
36. `wiki/log.md` was updated.

## Procedure

1. Read the promoted source metadata, assets section, main content, quality sections, and workflow verification section.
2. Compare the promoted source against the inbox material and promoted assets.
3. Compare the source heading hierarchy with the promoted heading structure and confirm transformation preserved all information.
4. Check relevant wiki page updates, `wiki/index.md`, and `wiki/log.md`.
5. Apply relevant domain rules.
6. Simulate retrieval quality with likely lexical queries, semantic queries, linked-page expansion, and source-evidence lookup.
7. For procedural material, compare the wiki page against the promoted source and confirm no step was missed, invented, reordered, or silently merged with a conflicting source.
8. Fill each workflow verification row with `Passed`, `Failed`, or `Not applicable`, plus a short note.
9. Update source metadata with the final verification status.
10. Append or update the related `wiki/log.md` entry with the verification result.
