# Wiki Query Skill

Use this skill to answer questions against the wiki.

## Rules

1. Identify relevant domains under `domains/` before retrieving wiki pages.
2. Read applicable `domains/<domain>/AGENTS.md` files and prioritise their `Retrieval Rules`.
3. Use `wiki/index.md` after domain retrieval rules to orient across the full wiki.
4. Prefer wiki pages for orientation and promoted sources for evidence.
5. Cite promoted sources for factual claims.
6. Do not retrieve from `raw/inbox/` unless auditing original intake or extraction quality.
7. Distinguish fact, synthesis, inference, uncertainty, and missing evidence.
8. If the answer becomes durable knowledge, write it back to the wiki and log it.

## Procedure

1. Inspect `domains/` for applicable domains.
2. Read each applicable domain's `AGENTS.md`.
3. Apply domain retrieval rules, including any source ranking, routing pages, freshness requirements, and citation requirements.
4. Read `wiki/index.md`.
5. Select relevant wiki pages.
6. Read promoted sources if evidence is needed.
7. Answer the question.
8. Offer or perform a wiki update when the answer should persist.
