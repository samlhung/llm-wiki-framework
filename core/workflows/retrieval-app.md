# Retrieval App Workflow

Use this workflow for a web app that serves an LLM wiki repository through Java Spring Boot, PostgreSQL, text embeddings, and simple no-tool AI model APIs.

The web app is a retrieval and serving layer. It does not replace the authoring workflow. It should not require model tool calling. Its quality depends on ingestion producing retrieval-ready wiki pages, promoted sources, domain rules, links, and query pages.

## Boundary

Authoring agents:

- fetch webpages and assets;
- extract Word, PDF, Excel, and PowerPoint files;
- promote `raw/inbox` material into `raw/sources`;
- update wiki layers;
- update domain rules;
- write `wiki/queries`;
- verify ingestion;
- commit repository changes.

The Java/PostgreSQL app:

- syncs the Git repo;
- parses `domains/`, `wiki/`, and `raw/sources`;
- indexes text, metadata, links, assets, and embeddings;
- stores searchable source and wiki content in PostgreSQL;
- keeps display assets addressable from filesystem or object storage;
- applies domain retrieval rules;
- builds model-ready context;
- calls no-tool AI models;
- returns answers with citations;
- records draft ingestion improvements for later authoring-agent review.

The app should not need an agent at runtime. It should be able to retrieve context, pack the prompt, call a simple model API, and cite evidence using only its database index.

## Indexing Pipeline

1. Pull or receive the latest Git revision.
2. Parse machine-readable metadata from Markdown frontmatter and HTML `<meta>` tags.
3. Parse visible metadata, assets, links, headings, tables, and body content.
4. Store files and pages in PostgreSQL.
5. Chunk `wiki/` pages and `raw/sources/` pages with stable chunk IDs.
6. Generate text embeddings for searchable chunks.
7. Store embeddings in PostgreSQL with `pgvector` or an equivalent vector index.
8. Store local links and source citations as graph edges.
9. Parse `domains/<domain>/AGENTS.md` and store domain retrieval rules.
10. Store asset metadata, original paths, promoted paths, MIME types, hashes, captions, descriptions, and display URLs.
11. Keep asset binaries in filesystem or object storage unless there is a specific reason to store small assets in PostgreSQL.
12. Mark `raw/inbox/` as unavailable for normal retrieval.

## Asset and Link Resolution

The retrieval app must preserve wiki interlinks and asset references so retrieved pages can be displayed correctly.

Recommended storage:

- `wiki/` and `raw/sources` text, metadata, headings, chunks, and links in PostgreSQL;
- embeddings in PostgreSQL with `pgvector` or equivalent;
- asset binaries in filesystem or object storage;
- asset metadata and display paths in PostgreSQL.

During indexing:

1. Resolve Markdown links, HTML links, wiki-relative links, source citations, and asset references.
2. Normalise links to repository-relative paths.
3. Store graph edges for page-to-page, page-to-source, page-to-asset, and chunk-to-source relationships.
4. Preserve unresolved links as index warnings.
5. Generate stable display URLs for assets without changing the repository paths.
6. Ensure retrieved snippets can carry their related asset references into the UI.

## Retrieval-Ready Ingestion Requirements

The authoring workflow should produce files that make this indexing pipeline effective:

1. Clear page titles and opening paragraphs.
2. Subject-specific headings that create useful chunk boundaries.
3. Stable metadata for page type, source path, author, version, dates, domains, and status.
4. Explicit aliases, abbreviations, identifiers, and synonyms when useful for search.
5. Links between related concepts, entities, claims, queries, sources, places, dates, and synthesis pages.
6. Claims tied to promoted source evidence.
7. Tables and figures described in nearby text.
8. Domain retrieval rules that tell Java how to rank pages and sources.
9. `wiki/queries` pages for reusable Q&A.
10. No dependency on `raw/inbox` for normal answers.

## Query-Time Retrieval

1. Classify the question into one or more domains.
2. Load relevant domain retrieval rules first.
3. Load `wiki/index.md` and any domain routing pages.
4. Expand the query into typed subqueries:
   - lexical subqueries for exact terms, names, quoted phrases, identifiers, dates, and acronyms;
   - semantic subqueries for natural-language intent;
   - optional hypothetical-answer subqueries when useful and allowed by the domain.
5. Run parallel retrieval over wiki pages for each subquery:
   - PostgreSQL full-text search for lexical subqueries;
   - embedding/vector search for semantic subqueries;
   - metadata filters;
   - domain filters.
6. Fuse result lists with Reciprocal Rank Fusion (RRF).
7. Preserve exact-match strength with original-query weighting and top-rank bonuses.
8. Select a bounded candidate set for reranking.
9. Rerank candidates with a reranker model or scoring model. If no reranker is available, use RRF-only scoring.
10. Expand through related pages, backlinks, citations, and source links.
11. Retrieve `raw/sources` evidence for exact facts, direct quotations, tables, calculations, legal text, policy wording, and disputed claims.
12. Build a context packet for the no-tool model.
13. Call the model API.
14. Return an answer with citations to wiki pages and promoted source pages.

## QMD-Style Retrieval Algorithm

The Java/PostgreSQL implementation should follow the same logic as QMD without requiring QMD itself at runtime.

Recommended stages:

1. `QUERY_EXPANSION`: create a small set of typed subqueries. Include the original query and give it extra weight.
2. `LEXICAL_RETRIEVAL`: run PostgreSQL full-text search over titles, headings, metadata, aliases, and chunk text.
3. `SEMANTIC_RETRIEVAL`: run vector search over embedded chunks.
4. `RRF_FUSION`: combine ranked lists using Reciprocal Rank Fusion.
5. `TOP_RANK_BONUS`: add a small bonus when a page or chunk ranks at the top of any original-query list.
6. `CANDIDATE_LIMIT`: keep only a bounded candidate set for reranking.
7. `RERANK`: score candidates for the user question and domain intent.
8. `POSITION_AWARE_BLEND`: preserve high-confidence RRF matches while giving reranker scores more influence lower in the candidate list.
9. `EVIDENCE_EXPANSION`: fetch linked wiki pages and promoted source evidence for the final candidates.
10. `CONTEXT_PACKING`: pass only cited, ranked, bounded context to the no-tool model.

Default bounds:

- expanded subqueries: 2-6;
- candidates before rerank: 30-50;
- final chunks passed to the model: as few as possible, normally 8-20;
- retrieval passes: one primary pass plus at most one linked-evidence expansion pass.

## No-Tool Model Contract

The model should not fetch files, browse, call tools, or search. The Java app must provide all context.

Prompt shape:

```text
System:
You answer only from the provided context. Follow domain retrieval rules first.
Distinguish source-backed facts, synthesis, inference, uncertainty, and missing evidence.
Cite promoted sources for factual claims.

Domain Rules:
...

Wiki Routing:
...

Relevant Wiki Pages:
...

Promoted Source Evidence:
...

User Question:
...
```

## Ingestion Optimisation Loop

The retrieval app can improve ingestion quality without directly editing repository files. This is an optimisation loop, not a runtime agent dependency.

Before an authoring agent ingests material, the Java app can retrieve:

- likely duplicate sources;
- related `raw/sources` pages;
- related authors, entities, concepts, places, dates, claims, and synthesis pages;
- applicable domain rules;
- stale or conflicting claims;
- likely target pages to update;
- candidate `wiki/queries` pages for Q&A propagation.

The app should pass this retrieval packet to the authoring agent as context. The agent still performs the file edits and verification.

After a no-tool model answers a user question, the app can store a draft:

```text
query text
retrieved context
answer
citations
candidate wiki/queries page
candidate pages to update
status: pending_authoring_agent
```

An authoring agent later reviews the draft and writes durable changes to the repository.

## Finite Orchestration Loop

If the retrieval app orchestrates an agent-assisted optimisation loop, the loop must be finite and minimal.

Use bounded states:

```text
START
  -> RETRIEVE_CONTEXT
  -> EVALUATE_CONTEXT
  -> CALL_MODEL
  -> CHECK_ANSWER
  -> STORE_RESULT
```

Allowed stop states:

- `ANSWER_READY`: enough cited evidence exists and the no-tool model produced an acceptable answer.
- `DRAFT_SUGGESTION_READY`: the app found useful ingestion improvements for later authoring-agent review.
- `NO_RESULT`: retrieval found no usable evidence, confidence is too low, required domain rules are missing, or maximum attempts were reached.
- `ERROR`: indexing, model API, or repository sync failed.

Minimum loop rules:

1. Set a small maximum attempt count, usually one retrieval pass plus one expansion pass.
2. Stop immediately when domain rules forbid the answer or required evidence is missing.
3. Do not keep calling the model to compensate for weak retrieval.
4. Prefer returning `NO_RESULT` over producing an unsupported answer.
5. Record the stop state, attempts, retrieved pages, evidence gaps, and next recommended action.
6. If `NO_RESULT` reveals missing durable knowledge, create an ingestion suggestion instead of answering.

## PostgreSQL Tables

Recommended tables:

- `wiki_repositories`
- `wiki_sync_runs`
- `wiki_files`
- `wiki_pages`
- `wiki_page_metadata`
- `wiki_assets`
- `wiki_links`
- `wiki_domains`
- `wiki_domain_rules`
- `wiki_chunks`
- `wiki_embeddings`
- `wiki_queries`
- `wiki_ingestion_suggestions`
- `retrieval_runs`
- `model_answer_runs`

PostgreSQL should serve retrieval and audit needs. It is not the source of truth for durable knowledge.

## Quality Target

To approach authoring-agent answer quality, the Java app should mimic the same read order:

1. domain retrieval rules;
2. domain routing pages;
3. `wiki/index.md`;
4. wiki synthesis and concept pages;
5. entity, claim, date, place, and source-note pages;
6. `raw/sources` evidence;
7. no `raw/inbox` retrieval unless auditing ingestion.
