# Source Page Schema

Promoted source files under `raw/sources/` must start with machine-readable metadata.

Markdown files must start with YAML frontmatter:

```yaml
---
title: ""
source_id: ""
source_type: ""
source_format: "markdown|html"
file_name: ""
original_path: "raw/inbox/<type>/<file>"
promoted_path: "raw/sources/<file>.md"
asset_source_path: "raw/inbox/assets/<main-material-name>/"
asset_promoted_path: "raw/sources/assets/"
source_url: ""
canonical_url: ""
version: ""
author: ""
source_created: "YYYY-MM-DD|unknown"
source_modified: "YYYY-MM-DD|unknown"
captured_at: "YYYY-MM-DD"
promoted_at: "YYYY-MM-DD"
language: "en-GB"
faithfulness_status: "draft|reviewed|verified"
link_check_status: "not_checked|checked|partial|failed"
calculation_check_status: "not_applicable|checked|partial|failed"
asset_check_status: "not_applicable|checked|partial|failed"
workflow_verification_status: "not_checked|passed|failed"
domains: []
---
```

HTML files must put the same fields in `<meta>` tags inside `<head>` before the page body. Use `core/templates/source-page.html`.

The body must also include a human-readable metadata section at the top so the page remains self-explanatory outside tooling.

Required body sections:

1. `# <Title>`
2. `## Metadata`
3. `## Assets`
4. `## Main Content`
5. `## Workflow Verification`

Do not omit a section. If it does not apply, write `Not applicable.`

## Main Content Section

The `## Main Content` section must be a publish-like, human-readable information page. It must not read like an extraction log or agent work note.

Required qualities:

- preserve all information from the source;
- use clear headings that match the subject, not generic workflow labels;
- inspect the source heading hierarchy and transform headings only when the result remains faithful;
- allow heading rewrite, merge, split, or rearrangement for publish quality and retrieval when no information is lost;
- preserve exact headings or labels when they are identifiers, commands, UI labels, legal or policy clauses, API names, error messages, or procedural step labels;
- include tables, figures, mathematical expressions, links, quotations, and citations where they naturally belong;
- keep source meaning intact while improving readability and correctness;
- use UK English except inside direct quotations, names, identifiers, code, and source titles;
- exclude workflow commentary, extraction-debug notes, and verification notes.

Do not use headings such as `Faithful Rewrite` inside the published main content. Use subject-specific headings instead.

## Metadata Section

The `## Metadata` section must list, when available:

- file name;
- source URL;
- canonical URL;
- version or revision identifier, such as a Confluence version;
- author or owning organisation;
- source creation date;
- source modified date;
- capture or extraction date;
- promotion date;
- original inbox path;
- promoted source path.

Use `Unknown` for unavailable metadata rather than leaving fields blank.

## Assets Section

The `## Assets` section must appear before `## Main Content`. It must list every asset used in the promoted page with:

- promoted asset path;
- original inbox asset path or source URL;
- description;
- surrounding source context;
- usage in the page;
- verification status.

If there are no assets, write `No assets used.`

## Workflow Verification Section

The `## Workflow Verification` section is a final audit appendix. It must record whether each required ingestion step was followed:

- intake or extraction completed;
- inbox material left unchanged;
- metadata captured;
- assets inventoried and promoted;
- faithful rewrite completed;
- heading structure inspected and faithfully transformed;
- UK English pass completed;
- spelling and grammar checked;
- links checked or explicitly marked unchecked;
- tables checked;
- calculations checked or marked not applicable;
- wiki layers updated where applicable;
- `wiki/index.md` updated;
- `wiki/log.md` updated;
- unresolved issues recorded.

Keep verification details out of `## Main Content`.
