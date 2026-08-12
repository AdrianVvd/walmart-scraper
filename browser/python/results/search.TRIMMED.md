`search.json` holds **3 of the 116 records** from the verification run on 2026-08-12 — two `Product` records and one placeholder, so both shapes are visible.

The full run emitted 111 `Product` records plus 5 placeholders (`AdPlaceholder`, `TileTakeOverProductPlaceholder`), totalling 1.70 MB — Walmart's data layer ships a wide schema per item, most of it empty.

Re-run `SAVE_TEST_RESULTS=true python run.py` to regenerate the full set.
