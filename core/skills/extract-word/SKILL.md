# Extract Word Skill

Use this skill to extract Word documents into the immutable inbox layer.

## Inputs

- A `.docx`, `.doc`, or compatible word-processing file.
- Optional related files or domain instructions.

## Output

- Extracted main content under `raw/inbox/words/<slug>.md` or `raw/inbox/words/<slug>.html`.
- Embedded or linked usable assets under `raw/inbox/assets/<slug>/`.
- Extraction metadata in the main inbox file.

## Rules

1. Preserve headings, paragraphs, lists, footnotes, endnotes, comments, tracked-change visibility, tables, captions, headers, footers, and document metadata when extractable.
2. Preserve original wording. Do not correct grammar or spelling in this skill.
3. Extract embedded images, charts, diagrams, and attachments when usable.
4. Record missing, unsupported, encrypted, or corrupted content.
5. Preserve table structure even when later cleanup will be required.
6. Do not create `raw/sources/` files.
7. Do not update wiki pages directly.

## Procedure

1. Copy or reference the original document as immutable input.
2. Generate a stable slug from document title or filename.
3. Extract text and structure into Markdown when sufficient, or HTML when layout fidelity is needed.
4. Extract assets into `raw/inbox/assets/<slug>/`.
5. Add metadata listing original filename, document properties, extraction tool, asset inventory, and extraction warnings.
6. Leave the captured file ready for `source-faithful-rewrite`.

