# Clues

`clues.json` holds 544,110 clues from 9,354 games (1984-09-10 to 2026-07-24).

Grouped by year, then game ID (the air date), then board ID (`round1`, `round2`, `final`), then category:

```json
{"2008": {"2008-05-12": {"round2": {"NEW MEDIA": [
  {"value": 400, "row": 1, "daily_double": 0, "question": "...", "answer": "..."}
]}}}}
```

- `question` is what players read; `answer` is the correct response.
- `value` is the dollar value as aired (0 for the final).
- `row` is the position on the board, 1 (top) to 5, or `null` for the final. Use it to compare difficulty: dollar values doubled on 2001-11-26.
- `daily_double` is the amount wagered, or 0.
- `category_comments` and `game_notes` appear only when there is something to say.
- Some categories have fewer than 5 clues, because clues are missing or needed pictures, video or audio.

Source: `combined_season1-42.tsv` from https://github.com/jwolle1/jeopardy_clue_dataset. That project says the data is property of Jeopardy Productions, Inc. and asks that it not be used for public-facing sites, apps or products.
