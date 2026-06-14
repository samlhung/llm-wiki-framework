# Java + PostgreSQL Retrieval Integration

This guide describes how a Spring Boot + PostgreSQL web app can serve an LLM wiki repository using text embeddings and simple no-tool AI model APIs.

## Recommended Architecture

```text
LLM wiki Git repo
  -> Spring Boot sync job
  -> Markdown/HTML parser
  -> PostgreSQL + pgvector
  -> hybrid retrieval and reranking
  -> no-tool AI model API
  -> web app answer with citations
```

The repository is the durable knowledge contract. PostgreSQL is the retrieval, serving, and audit layer.

The ingestion workflow is designed to optimise this retrieval layer. The authoring agent does the tool-heavy work once, then the Java app can answer later with database retrieval and a simple model call.

Store searchable source and wiki content in PostgreSQL. Keep asset binaries in filesystem or object storage for display, and store asset metadata, paths, hashes, captions, descriptions, and display URLs in PostgreSQL.

## Two Separate Workflows

Authoring workflow:

```text
VS Code/Codex/repo-aware agent
  -> fetch/extract
  -> raw/inbox
  -> raw/sources
  -> wiki layers
  -> domains
  -> verification
  -> Git commit
```

Retrieval workflow:

```text
Spring Boot web app
  -> sync repo
  -> parse and index
  -> resolve links and assets
  -> retrieve with domain rules
  -> build prompt context
  -> call no-tool model
  -> answer with citations
```

## Why No-Tool Models Work

The model does not need tool calling because the Java app performs retrieval before the model call.

The app should provide:

- applicable domain rules;
- wiki routing context;
- relevant wiki chunks;
- exact promoted-source evidence;
- citation metadata;
- unresolved uncertainty or conflict notes.

The model only reasons over the provided context.

This only works well when ingestion has already made the repository retrieval-ready: clean source pages, strong wiki layers, domain rules, explicit links, stable metadata, and reusable `wiki/queries`.

## Retrieval-Optimised Ingestion Contract

Authoring agents should produce repository content that the Java app can index and retrieve reliably.

Required ingestion qualities:

- every promoted source is human-readable and publish-quality;
- every wiki page has a clear title, first paragraph, and subject-specific headings;
- important aliases, abbreviations, product names, IDs, and alternate names are written into page text or metadata;
- important claims cite promoted source evidence;
- source-backed facts are separated from synthesis and inference;
- domain retrieval rules identify preferred pages, source ranking, freshness, and citation requirements;
- cross-links connect entities, concepts, claims, dates, places, sources, synthesis, and queries;
- tables, calculations, and figures have nearby explanatory text for chunking;
- reusable Q&A is propagated into `wiki/queries`;
- `raw/inbox` is never required for ordinary retrieval.

The better this contract is followed, the less the no-tool model has to infer.

## Retrieval Stack

Use QMD-style retrieval as the repo grows:

- domain-first routing;
- query expansion into lexical and semantic subqueries;
- PostgreSQL full-text search for lexical retrieval;
- text embeddings with vector search for semantic retrieval;
- Reciprocal Rank Fusion across retrieval lists;
- metadata filters;
- link/backlink expansion;
- source-evidence expansion from `raw/sources`;
- reranking;
- citation-aware context packing.

QMD's public design is the reference pattern: typed subqueries such as lexical and vector queries, hybrid BM25/vector retrieval, RRF fusion, bounded candidate reranking, and structured output for agentic or application workflows.

## Asset and Interlink Handling

The web app must parse and preserve all links needed to display retrieved pages correctly.

Recommended split:

- store `wiki/` and `raw/sources` text, metadata, chunks, and embeddings in PostgreSQL;
- store page links, source citations, and asset references in PostgreSQL;
- keep asset binaries in filesystem or object storage;
- expose assets through stable display URLs;
- never require `raw/inbox` assets for normal retrieval or display.

During indexing, parse:

- Markdown links and images;
- HTML anchors and image/media references;
- relative paths between wiki pages;
- links from wiki pages to promoted sources;
- links from promoted sources to `raw/sources/assets`;
- unresolved references as warnings.

This allows the Java app to retrieve text from PostgreSQL and render images, figures, charts, and attachments from the filesystem without breaking page interlinks.

## Retrieval Order

1. Classify the query domain.
2. Load `domains/<domain>/AGENTS.md` retrieval rules.
3. Load domain routing pages if the domain defines them.
4. Load `wiki/index.md`.
5. Expand the user query into typed subqueries:
   - `lex`: exact terms, aliases, quoted phrases, names, dates, identifiers, acronyms;
   - `vec`: natural-language semantic intent;
   - `hyde`: optional hypothetical-answer query when useful.
6. Search `wiki/` first using both lexical and semantic retrieval.
7. Fuse lexical and semantic result lists with Reciprocal Rank Fusion.
8. Rerank a bounded candidate set.
9. Expand from synthesis, concepts, entities, claims, dates, places, source notes, backlinks, and citations.
10. Pull `raw/sources` snippets only for exact evidence.
11. Exclude `raw/inbox` from normal retrieval.
12. Build the model context.
13. Call the no-tool model API.

## Query Expansion and RRF

The retrieval service should perform query expansion before both lexical and semantic search.

Example expanded query packet:

```json
{
  "original": "How do database connection pools fail under load?",
  "intent": "Find causes, symptoms, mitigation, and source-backed operational guidance.",
  "queries": [
    {
      "type": "lex",
      "query": "\"connection pool\" timeout saturation \"max connections\""
    },
    {
      "type": "vec",
      "query": "why database connection pools fail when traffic is high and how to mitigate it"
    },
    {
      "type": "hyde",
      "query": "Connection pools fail under load when requests exhaust available connections, queue wait time rises, and database limits or slow queries prevent timely release."
    }
  ]
}
```

Implementation rules:

- always include the original user query;
- weight the original query higher than generated variants;
- run lexical subqueries through PostgreSQL full-text search;
- run semantic and hypothetical-answer subqueries through vector search;
- apply domain filters before fusion when the domain is known;
- combine all ranked lists with RRF;
- use a small top-rank bonus for exact matches from the original query;
- rerank only a bounded candidate set;
- skip reranking when latency matters, but keep the RRF result;
- log the expanded queries, RRF contributions, reranker scores, and final stop state.

## Ingestion Optimisation

The retrieval app can optimise the wiki ingestion process without writing repository files.

Before ingestion, it can retrieve and present:

- duplicate or near-duplicate sources;
- related source pages;
- target wiki pages likely to need updates;
- stale claims;
- contradictory claims;
- relevant domain rules;
- useful `wiki/queries` candidates.

During ingestion, this context can be passed to the authoring agent. The authoring agent still performs the file edits, wiki updates, and verification.

After user Q&A, the Java app can store proposed durable updates:

```text
wiki_ingestion_suggestions
- source: model_answer
- user_query
- answer
- citations
- suggested_query_page_path
- suggested_related_pages
- status: pending_authoring_agent
```

## Finite Retrieval and Agent Loop

The retrieval app may orchestrate an agent loop for ingestion optimisation, but it must be finite and minimal.

Recommended query loop:

```text
START
  -> classify domain
  -> load domain rules
  -> expand query into lex/vec/hyde subqueries
  -> retrieve lexical and semantic results
  -> fuse with RRF
  -> rerank bounded candidates
  -> expand linked pages and promoted sources
  -> evaluate evidence
  -> call no-tool model once
  -> validate citations
  -> stop
```

Recommended ingestion-suggestion loop:

```text
START
  -> retrieve related sources and wiki pages
  -> detect duplicates, conflicts, stale claims, and target pages
  -> create suggestion draft
  -> stop
```

Stop states:

- `ANSWER_READY`: answer is supported by retrieved evidence and citations.
- `DRAFT_SUGGESTION_READY`: useful ingestion optimisation was found.
- `NO_RESULT`: no sufficient evidence, domain rules missing, confidence too low, or attempt limit reached.
- `ERROR`: sync, index, database, or model API failure.

Rules:

- Use one primary retrieval pass and at most one expansion pass by default.
- Do not repeatedly call the model hoping it will recover missing evidence.
- If required evidence is missing, return `NO_RESULT` with evidence gaps.
- If missing knowledge should be ingested, create a draft suggestion for the authoring agent.
- Store every loop attempt, stop state, retrieved page list, cited source list, and evidence gap for audit.

## Minimal Database Model

```sql
create table wiki_repositories (
  id bigserial primary key,
  name text not null,
  git_url text,
  local_path text not null,
  current_revision text,
  updated_at timestamptz not null default now()
);

create table wiki_files (
  id bigserial primary key,
  repository_id bigint not null references wiki_repositories(id),
  path text not null,
  file_type text not null,
  content_hash text not null,
  git_revision text not null,
  updated_at timestamptz not null default now(),
  unique (repository_id, path)
);

create table wiki_pages (
  id bigserial primary key,
  file_id bigint not null references wiki_files(id),
  page_type text not null,
  title text not null,
  metadata jsonb not null default '{}'::jsonb,
  body_text text not null,
  body_html text,
  updated_at timestamptz not null default now()
);

create table wiki_chunks (
  id bigserial primary key,
  page_id bigint not null references wiki_pages(id),
  chunk_key text not null,
  heading_path text,
  content text not null,
  token_count integer,
  metadata jsonb not null default '{}'::jsonb,
  unique (page_id, chunk_key)
);

create table wiki_embeddings (
  id bigserial primary key,
  chunk_id bigint not null references wiki_chunks(id),
  embedding_model text not null,
  embedding vector,
  created_at timestamptz not null default now()
);

create table wiki_assets (
  id bigserial primary key,
  repository_id bigint not null references wiki_repositories(id),
  path text not null,
  original_path text,
  display_url text not null,
  mime_type text,
  content_hash text,
  description text,
  metadata jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now(),
  unique (repository_id, path)
);

create table wiki_links (
  id bigserial primary key,
  repository_id bigint not null references wiki_repositories(id),
  from_path text not null,
  to_path text not null,
  link_type text not null,
  anchor_text text,
  resolved boolean not null default false,
  metadata jsonb not null default '{}'::jsonb
);

create table wiki_domain_rules (
  id bigserial primary key,
  repository_id bigint not null references wiki_repositories(id),
  domain_name text not null,
  rule_text text not null,
  metadata jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

create table wiki_ingestion_suggestions (
  id bigserial primary key,
  repository_id bigint not null references wiki_repositories(id),
  source text not null,
  user_query text,
  answer text,
  citations jsonb not null default '[]'::jsonb,
  suggested_changes jsonb not null default '{}'::jsonb,
  status text not null default 'pending_authoring_agent',
  created_at timestamptz not null default now()
);

create table retrieval_runs (
  id bigserial primary key,
  repository_id bigint not null references wiki_repositories(id),
  user_query text,
  stop_state text not null,
  attempt_count integer not null,
  retrieved_paths jsonb not null default '[]'::jsonb,
  cited_paths jsonb not null default '[]'::jsonb,
  evidence_gaps jsonb not null default '[]'::jsonb,
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);
```

The `embedding` column assumes `pgvector`. Choose the vector dimensions to match the selected text-embedding model.

## Prompt Packet

```text
System:
You are answering from a curated LLM wiki.
Use only the provided context.
Follow domain rules before generic retrieval assumptions.
Cite promoted source pages for factual claims.
Say when evidence is missing.

Domain Rules:
...

Wiki Index Route:
...

Relevant Wiki Pages:
...

Promoted Source Evidence:
...

User Query:
...
```

## Write-Back Boundary

The Java app should not directly rewrite `wiki/` pages as model output.

Instead:

1. store draft suggestions in PostgreSQL;
2. show them in the web UI;
3. pass approved suggestions to an authoring agent;
4. let the authoring agent edit the repository and run verification;
5. sync and re-index after commit.
