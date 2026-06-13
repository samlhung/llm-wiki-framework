# Lint Workflow

Use this workflow for periodic wiki health checks.

Check for:

- claims without provenance;
- contradictions between pages;
- newer sources superseding older statements;
- stale source links;
- orphan pages with no inbound links;
- important concepts or entities mentioned without pages;
- weak page titles or ambiguous filenames;
- broken local links;
- duplicated pages;
- tables that no longer match source evidence;
- calculations that need rechecking;
- domain rules that were not applied.

Write findings to `wiki/log.md`. If the lint pass fixes pages, update `wiki/index.md` and cite the pages changed.

