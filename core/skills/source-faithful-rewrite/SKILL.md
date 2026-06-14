# Source Faithful Rewrite Skill

Use this skill to promote material from `raw/inbox/` into `raw/sources/`.

## Inputs

- One main material file under `raw/inbox/<type>/`.
- Optional assets under `raw/inbox/assets/<main-material-name>/`.
- Optional domain instructions under `domains/<domain>/AGENTS.md`.

## Output

One promoted source file under `raw/sources/`, plus promoted assets under `raw/sources/assets/`.

The promoted source must be a human-readable, publish-like information page. It must begin with metadata, then an assets section, then publish-quality main content, and end with workflow verification.

## Rules

1. Do not alter the inbox material.
2. Preserve all information from the original.
3. Do not invent facts, sources, examples, or interpretations.
4. Rewrite into UK English unless preserving a direct quotation, title, code, command, identifier, or source-specific spelling.
5. Correct spelling and grammar unless inside a quotation.
6. Preserve direct quotations exactly and mark them as quotations.
7. Preserve tables accurately. Rebuild malformed tables if needed, but do not change their data.
8. Verify calculations. If a calculation cannot be verified, record why.
9. Fix mathematical notation without changing meaning.
10. Verify links when network access is available. Mark unavailable checks explicitly.
11. Promote assets into `raw/sources/assets/` with meaningful, stable filenames.
12. Capture source metadata at the top of the promoted page, including file name, URL, version or revision, author, source creation date, source modified date, capture or extraction date, and promotion date when available.
13. List every asset used in the page before the main content, with descriptions and source context.
14. Write the main content as a polished wiki/reference page using subject-specific headings.
15. Keep workflow notes, extraction-debug notes, and verification details out of the main content.
16. Inspect the source heading hierarchy. Rewrite, split, merge, or rearrange headings when it improves publish quality and retrieval, as long as all information remains faithful.
17. Preserve exact headings or labels when they are token-sensitive identifiers, commands, UI labels, policy clauses, legal clauses, API names, error messages, or procedural step labels.
18. Record any ambiguity, illegible content, failed extraction, or quality concern in workflow verification, not as narrative clutter in the main content.
19. Complete the workflow verification section before considering the promotion finished.

## Procedure

1. Read the inbox material and all related assets.
2. Decide Markdown or HTML based on the complexity of the source.
3. Create machine-readable metadata using `core/schemas/source-page.schema.md`.
4. Add a visible `Metadata` section immediately after the title.
5. Add an `Assets` section immediately after metadata, before main content.
6. Produce the publish-quality main content.
7. Transform headings and page structure for readability and retrieval while preserving all source information.
8. Integrate tables, figures, links, quotations, and mathematical expressions where they naturally belong in the content.
9. Rename and reference promoted assets.
10. Check links, tables, calculations, heading transformations, and ambiguity.
11. Fill the workflow verification section.
12. Do a final source-to-promotion consistency pass.

## Refusal Conditions

Do not promote a source as `reviewed` or `verified` if:

- major text could not be extracted;
- a table is incomplete;
- calculations are unresolved;
- links required for meaning could not be checked;
- assets are missing;
- metadata required by the source is missing without explanation;
- workflow verification has not been completed;
- the main content reads like a dump, extraction log, agent note, or workflow report;
- headings were rearranged in a way that drops information, changes procedural order, detaches caveats, or weakens source meaning;
- the rewrite contains unsupported additions.
