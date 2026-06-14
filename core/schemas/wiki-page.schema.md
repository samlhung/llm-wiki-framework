# Wiki Page Schema

Wiki pages must start with YAML frontmatter:

```yaml
---
title: ""
page_type: "source|author|entity|concept|place|date|claim|query|synthesis"
wiki_mode: "semantic-heavy|identifier-heavy|temporal-heavy|evidence-heavy|decision-heavy|procedural-heavy|reference-heavy|narrative-heavy|quantitative-heavy|visual-heavy"
secondary_modes: []
status: "draft|reviewed|stable"
review_status: "draft|needs_review|verified|deprecated"
freshness_status: "current|historical|superseded|unknown"
confidence: "source-backed|inferred|disputed|incomplete"
source_priority: "primary|secondary|tertiary|unknown"
applies_to: []
supersedes: []
superseded_by: []
retrieval_terms: []
semantic_summary: ""
evidence_required: false
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
sources: []
domains: []
tags: []
---
```

Required body sections depend on `page_type`, but every page must include:

- a clear first paragraph defining the subject;
- a `wiki_mode` value in frontmatter;
- optional `secondary_modes` when a page crosses mode boundaries;
- freshness, confidence, applicability, review status, retrieval terms, semantic summary, and evidence metadata in frontmatter;
- links to related wiki pages;
- citations to promoted source pages for material claims;
- an `Open Queries` section when uncertainty exists.

Use wiki links with relative Markdown links. Keep filenames lowercase, hyphenated, and stable.

Identifier-heavy pages should include an `Aliases and Identifiers` section when exact terms, IDs, commands, paths, flags, endpoint names, error codes, or product labels matter.

Procedural pages must preserve step order and cite source evidence for procedures. Do not silently merge conflicting procedures.

Mode-specific requirements:

- `temporal-heavy`: include event dates, source dates, effective dates, supersession, and timeline links.
- `evidence-heavy`: cite every material claim and mark unsupported, inferred, disputed, or incomplete evidence.
- `decision-heavy`: record options considered, rationale, assumptions, constraints, rejected alternatives, owner, date, and reversal criteria.
- `procedural-heavy`: preserve ordered steps, prerequisites, warnings, validation, rollback, and expected outcomes.
- `reference-heavy`: preserve exact identifiers, definitions, examples, compatibility, deprecation, and lookup tables.
- `narrative-heavy`: separate source facts, quotes, chronology, themes, and interpretation.
- `quantitative-heavy`: preserve units, formulas, assumptions, table lineage, chart provenance, and calculation checks.
- `visual-heavy`: describe assets, OCR or alt text, figure-to-text links, layout notes, and visual entities.
