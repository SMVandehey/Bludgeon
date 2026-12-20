---
name: legacy-card-import
description: "Import legacy combatant card PDFs into machine-readable Bludgeon JSON. Use for PDF card conversion, combatant transcription, and schema validation."
argument-hint: "Provide a PDF path or URL and the destination for the JSON output"
user-invocable: true
disable-model-invocation: false
---

# Legacy Card Import

## Use This Skill When

- A legacy combatant card is supplied as a PDF or a PDF URL.
- A PDF page or extracted image must be transcribed into combatant JSON.
- An existing combatant JSON file must be checked against the project schema.

## Project Files

- Card field template: the Combatant section in `Documentation/Card Definitions/CardTemplates.md`
- Combatant JSON schema: `Import/Combatant.schema.json`
- Legacy example: `Import/LegacyCombatantExample.json`
- Legacy example image: `Import/LegacyCombatantExample.png`
- Generated card assets: `cards/<snake_case_card_name>.json` and `cards/<snake_case_card_name>.<image_extension>`
- Image tooling dependency: `Pillow>=12.0.0` in `requirements.txt`

## Image Tool

- Use Pillow (`PIL`) for image splitting, cropping, resizing, format conversion, and PNG export.
- Open sources with `Image.open(...)`, create crops with `Image.crop(...)`, and save artwork with `save(..., format="PNG")` when exporting a PNG.
- Document exact source-pixel crop coordinates for every layout. Do not replace known bounds with visual-only estimates.
- Inspect the exported image edges after cropping; re-crop when any card border, frame, text, or unrelated padding remains.

## OCR Tool

- An external OCR tool is not necessary for this skill. Visual inception of the card image is sufficient for transcription.

## Conversion Procedure

1. Obtain the source PDF locally. Keep the original filename, unless a clearer output name is supplied.
2. Extract text and page images. Prefer extracted text when it is accurate; use page images for layout or values that text extraction misses.
3. Read the card fields in the order defined by the combatant template:
   - name
   - cost
   - image
   - health
   - power
   - range
   - movement_speed
   - upkeep
   - research
   - rarity
   - background.country
   - background.profession
   - proficiencies
   - keywords
   - additionalInfo
   - flavorText
4. Preserve the template's established JSON conventions:
   - Use integers for numeric card attributes unless the source explicitly establishes a different type.
   - Preserve the image-derived order of proficiencies and keywords.
   - Represent keywords as objects with `name` and `value` fields.
   - Store blank text areas as `""`; do not invent missing values.
5. Write one JSON object per card and one matching artwork image in `import/cards/combatants`. Convert the card name to lowercase snake_case for both filenames, for example `arcadian_cadet.json` and `arcadian_cadet.png`.
6. Crop attached or rendered card images to the artwork region only. Do not copy the full card image or include the title, cost, health, stat row, rarity, background, proficiency, keyword, flavor-text, additional-information, or card-border areas.
   - Use Pillow for splitting, cropping, and saving the final artwork PNG.
   - Trim to the character or scene silhouette and remove all surrounding card-frame padding.
   - Do not leave border lines, corner arcs, stat-row fragments, white/cream gutters, or duplicate edge fragments in the exported PNG.
   - Inspect every output edge: if the left, right, top, or bottom edge contains a card border or unrelated frame color, shrink the crop and recheck.
   - Prefer a tighter crop over a safety-margin crop. Preserve all intentional character/scene details, but omit empty background padding.
   - For a 495×812 source card, use exact Pillow coordinates `crop((22, 60, 475, 341))`. This is a fixed 453×281-pixel artwork region, not an inspection-based estimate.
   - When the source has another size or layout, determine and document exact source pixel bounds before cropping; do not replace them with visual-only estimates.
7. Detect the artwork boundaries from the card layout. Remove excess padding, then verify that the output contains only the character or scene artwork. Prefer PNG for a newly cropped asset; use another format only when the source or user requires it.
8. If automated artwork boundaries are ambiguous, inspect the image manually or request confirmation before overwriting an existing asset.
9. Use the exact same snake_case basename for the JSON and image. Do not place the asset pair in `Import/` unless the user explicitly requests that location.
10. Validate the JSON syntax and validate every output object against `Import/Combatant.schema.json`.

## Verification

- Confirm that required schema fields are present.
- Confirm that no fields are added outside the schema.
- Confirm that the matching image is cropped to artwork only and contains no visible card text or border chrome.
- Confirm that health, range, and movement_speed satisfy their schema minimum values.
- Report ambiguous or unreadable values explicitly instead of guessing.
- Do not modify `Combatant.schema.json` or the legacy example unless the user explicitly requests that change.

## Output

Return:
- The output JSON path.
- The matching image path.
- A concise source-to-field summary.
- Any unreadable, ambiguous, or inferred values that require confirmation.
