---
name: catalog-check
description: "Checks the Nav Durga Sports photo catalog and its WhatsApp preview. Use when adding or changing products, photos, prices or the share picture."
---

# Catalog check

## Steps
1. Before: `python3 .claude/skills/catalog-check/scripts/check_site.py` from the repo root. Note what already fails.
2. Make the change. Keep the single-file style; add no framework or build step.
3. Run the check again. Then open the page at 390 px and 1280 px wide and look at it. Test every button you touched, including WhatsApp and call links.
4. Confirm there is no sideways scrolling and no console error.

## Rules for this project
- Also run `python3 validate.py`. All its checks must pass before release.
- `index.html` is the share page that sends people to `catalog.html`. Keep the preview tags above the redirect.
- Pass `catalog.html` to the check script too.
- Product name, weight, pack size and price come from the owner. Do not guess.
- WhatsApp keeps old previews. Use a new picture file name when the preview changes.

## Finish
- Work on a new branch, never straight on the default branch. Show the owner the diff in plain words.
- Say honestly what was tested and what was not. Never print or commit secrets.
