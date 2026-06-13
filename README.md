# Tasty Plaice — site notes

Static one-pager, Vercel-ready. No forms — conversion is the phone.

## The always-current menu
Entire menu + daily specials live in `menu.json`. Owner edits prices/items/specials there (GitHub mobile app → edit → commit; live in ~30s). Sections with `"special": true` render as the highlighted specials board.

## Setup
1. Search-replace `01392 000 000` / `+441392000000` and postcode `EX4 1JD`; confirm frying times (in page + JSON-LD).
2. All menu prices are realistic placeholders — set real ones in `menu.json`.

## SEO
FastFoodRestaurant JSON-LD with servesCuisine + hasMenu + split lunch/tea hours; targets "fish and chips Exeter", "chip shop St Thomas", "fish and chips Cowick Street"; sticky click-to-call everywhere.
