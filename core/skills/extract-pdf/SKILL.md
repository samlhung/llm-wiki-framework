# Extract PDF Skill

Use this skill to extract PDF files into the immutable inbox layer.

## Inputs

- A `.pdf` file.
- Optional OCR output, attachments, or domain instructions.

## Output

- Extracted content under `raw/inbox/pdfs/<slug>.md` or `raw/inbox/pdfs/<slug>.html`.
- Usable images, figures, page snapshots, attachments, or extracted assets under `raw/inbox/assets/<slug>/`.
- Extraction metadata in the main inbox file.

## Rules

1. Preserve page order, headings, paragraphs, lists, tables, captions, footnotes, headers, footers, references, and page numbers when extractable.
2. Preserve original wording. Do not correct grammar or spelling in this skill.
3. Use OCR when the PDF has no extractable text, and record that OCR was used.
4. Extract figures, diagrams, charts, and embedded files when useful.
5. Record extraction confidence, OCR uncertainty, missing glyphs, rotated pages, damaged pages, and table issues.
6. Do not silently drop marginalia, footnotes, captions, or references.
7. Do not create `raw/sources/` files.
8. Do not update wiki pages directly.

## Procedure

1. Generate a stable slug from PDF title metadata or filename.
2. Inspect whether text extraction, OCR, or both are needed.
3. Extract text and structure into Markdown when sufficient, or HTML when layout fidelity is needed.
4. Extract usable assets into `raw/inbox/assets/<slug>/`.
5. Include page references in the captured material where helpful for later citation.
6. Add metadata listing original filename, page count, extraction method, OCR status, asset inventory, and warnings.
7. Leave the captured file ready for `source-faithful-rewrite`.

