# Core Framework

`core/` contains reusable, domain-neutral instructions for operating an LLM wiki.

- `workflows/` describes end-to-end operations.
- `skills/` contains focused agent behaviours that can be invoked by name.
- `schemas/` defines required page contracts.
- `templates/` provides starting files for sources, wiki pages, logs, and domain packs.

Domain-specific extensions belong in `domains/<domain>/`. A domain may add stricter requirements, extra page types, glossaries, source-quality rules, or ingestion checklists, but it must not weaken the core provenance and faithfulness rules.

