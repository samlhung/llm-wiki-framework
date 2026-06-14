# Domain Instructions

Replace this template with domain-specific rules.

## Scope

Describe what source material belongs to this domain.

## Vocabulary

List preferred terms, forbidden terms, abbreviations, and spelling choices.

## Ingestion Rules

Add requirements that are stricter than the core workflow.

## Wiki Mode Rules

Define whether this domain normally uses `semantic-heavy`, `identifier-heavy`, `temporal-heavy`, `evidence-heavy`, `decision-heavy`, `procedural-heavy`, `reference-heavy`, `narrative-heavy`, `quantitative-heavy`, `visual-heavy`, or a mix.

Include:

- terms, source types, or page types that require identifier-heavy ingestion;
- procedural documents that require exact step preservation;
- identifiers, commands, error codes, endpoint names, labels, clauses, or tokens that must not be normalised away;
- rules for when semantic synthesis is allowed.

## Cross-Cutting Metadata Rules

Define domain expectations for:

- `freshness_status`;
- `confidence`;
- `source_priority`;
- `applies_to`;
- `supersedes` and `superseded_by`;
- `review_status`;
- `retrieval_terms`;
- `semantic_summary`;
- `evidence_required`.

## Retrieval Rules

Define how AI retrieval should work for this domain.

Include, where relevant:

- domain routing pages to read before `wiki/index.md`;
- canonical wiki pages that should rank first;
- preferred source types or specific promoted sources;
- source freshness requirements;
- citation requirements;
- pages or sources to avoid;
- rules for resolving contradictions;
- required exact-source checks, such as tables, calculations, policy wording, or legal text;
- fallback behaviour when domain evidence is missing.

## Retrieval Optimisation Rules

Define what ingestion must do so Java/PostgreSQL retrieval can achieve the best result with simple no-tool models.

Include, where relevant:

- required aliases, acronyms, identifiers, and alternate names;
- canonical pages that must be linked from new pages;
- terms that should appear for lexical search;
- natural-language descriptions that should appear for semantic search;
- preferred chunk boundaries or required sections;
- high-value claims that must link to promoted source evidence;
- reusable Q&A patterns that should become `wiki/queries`;
- domain-specific reranking or source-priority hints;
- rules for avoiding duplicate pages or split retrieval relevance.

## Procedural Conflict Rules

Define how to surface conflicting procedures for review.

Include:

- where to record conflicting steps;
- who or what source has priority, if any;
- when to create a `wiki/queries` review page;
- when to block verification because procedure conflict is unresolved.

## Wiki Layers

Describe required pages or page sections for this domain.

## Lint Rules

Describe domain-specific health checks.
