# Extract Presentation Skill

Use this skill to extract PowerPoint and other presentation files into the immutable inbox layer.

## Inputs

- A `.pptx`, `.ppt`, `.odp`, or compatible slide deck.
- Optional domain instructions.

## Output

- Extracted slide representation under `raw/inbox/slides/<slug>.md` or `raw/inbox/slides/<slug>.html`.
- Slide images, embedded media, charts, diagrams, speaker-note assets, or attachments under `raw/inbox/assets/<slug>/`.
- Extraction metadata in the main inbox file.

## Rules

1. Preserve slide order, slide titles, body text, speaker notes, tables, charts, diagrams, captions, alt text, visible metadata, and embedded media when extractable.
2. Preserve original wording. Do not correct grammar or spelling in this skill.
3. Record visual layout notes when layout affects meaning.
4. Extract images, videos, audio, charts, and embedded objects when useful and supported.
5. Record missing fonts, unsupported embedded objects, unreadable slides, hidden slides, and extraction warnings.
6. Do not create `raw/sources/` files.
7. Do not update wiki pages directly.

## Procedure

1. Generate a stable slug from deck title metadata or filename.
2. Extract slides in order, one section per slide.
3. Include speaker notes and hidden-slide status when available.
4. Extract usable assets into `raw/inbox/assets/<slug>/`.
5. Add metadata listing original filename, slide count, extraction method, asset inventory, hidden slides, unsupported objects, and warnings.
6. Leave the captured file ready for `source-faithful-rewrite`.

