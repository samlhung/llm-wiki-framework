# Extract Spreadsheet Skill

Use this skill to extract Excel and other spreadsheet files into the immutable inbox layer.

## Inputs

- A `.xlsx`, `.xls`, `.ods`, `.csv`, `.tsv`, or compatible spreadsheet file.
- Optional domain instructions.

## Output

- Extracted workbook representation under `raw/inbox/spreadsheets/<slug>.md` or `raw/inbox/spreadsheets/<slug>.html`.
- Charts, images, embedded files, or other usable assets under `raw/inbox/assets/<slug>/`.
- Extraction metadata in the main inbox file.

## Rules

1. Preserve workbook structure, sheet names, visible and hidden sheets, tables, ranges, formulas, calculated values, comments, notes, charts, images, filters, merged cells, and workbook metadata when extractable.
2. Do not recalculate or correct formulas in this skill unless the extraction tool naturally reports cached values. Calculation verification happens during `source-faithful-rewrite`.
3. Preserve raw values and display values when they differ.
4. Record hidden rows, hidden columns, protected sheets, external links, macros, data validation, pivot tables, and unsupported features.
5. Extract charts and images as usable assets when possible.
6. Do not create `raw/sources/` files.
7. Do not update wiki pages directly.

## Procedure

1. Generate a stable slug from workbook metadata or filename.
2. Inventory sheets and workbook-level metadata.
3. Extract each sheet into a clearly labelled section.
4. Preserve formulas and cached values together where available.
5. Extract usable assets into `raw/inbox/assets/<slug>/`.
6. Add metadata listing original filename, sheet inventory, extraction method, asset inventory, unsupported features, and warnings.
7. Leave the captured file ready for `source-faithful-rewrite`.

