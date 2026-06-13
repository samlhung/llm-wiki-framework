# Fetch Webpage Skill

Use this skill to fetch a webpage by URL into the immutable inbox layer.

## Input

- A webpage URL.
- Optional domain instructions under `domains/<domain>/AGENTS.md`.

## Output

- Main captured material under `raw/inbox/webpages/<slug>.md` or `raw/inbox/webpages/<slug>.html`.
- Usable assets under `raw/inbox/assets/<slug>/`.
- Capture metadata in the main inbox file.

## Rules

1. Capture the URL, fetch date, page title, canonical URL when available, and retrieval method.
2. Preserve source text and source structure as captured. Do not rewrite into UK English in this skill.
3. Download usable images, figures, diagrams, downloadable attachments, and other assets that are meaningful to the page content.
4. Store assets under `raw/inbox/assets/<slug>/` using stable capture names.
5. Preserve original asset URLs and alt text when available.
6. Record assets that could not be fetched.
7. Keep tracking, advertising, navigation clutter, and cookie banners out of the main capture when they are not part of the source content.
8. Do not create `raw/sources/` files. Source promotion is handled by `source-faithful-rewrite`.
9. Do not update wiki pages directly.

## Procedure

1. Generate a stable slug from the page title or URL.
2. Fetch the page and identify the primary content.
3. Capture the primary content as Markdown when structure is simple, or HTML when structure is needed.
4. Download usable assets into `raw/inbox/assets/<slug>/`.
5. Add a metadata block listing source URL, canonical URL, fetch timestamp, asset inventory, and fetch failures.
6. Leave the captured file ready for `source-faithful-rewrite`.

## Quality Notes

If network access is unavailable, blocked, or incomplete, record the failed URL and reason. Do not fabricate missing content.

