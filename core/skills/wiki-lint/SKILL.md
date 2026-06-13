# Wiki Lint Skill

Use this skill to inspect wiki health.

## Checks

- Claims without source citations.
- Broken local links.
- Pages missing from `wiki/index.md`.
- Index entries pointing to missing pages.
- Orphaned pages.
- Duplicate or overlapping pages.
- Contradictions not recorded in synthesis or claims pages.
- Stale statements superseded by newer sources.
- Unchecked links or calculations in promoted sources.
- Assets referenced but missing.
- Domain rules not applied.

## Output

Write fixes directly when they are clear and low-risk. For ambiguous issues, append findings to `wiki/log.md` and create or update pages under `wiki/queries/`.
