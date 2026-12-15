# TripMate data

Real, verified tourism data for Al Dhafra and Liwa (English + Arabic). No paid APIs.

## Files
| File | What it holds |
|---|---|
| `events.json` | Liwa International Festival 2027 and its events, Liwa Village, Al Dhafra Festival, Dates Festival |
| `heritage.json` | Liwa forts, Al Dhafra Fort, Delma Museum |
| `attractions.json` | Tal Moreeb, Sir Bani Yas Island |
| `accommodation.json` | Hotels, resorts, festival camping |
| `transport.json` | Etihad Rail to Liwa and Madinat Zayed, driving |
| `dining.json` | Empty for now: no restaurant could be verified from an official source yet. Festival dining is inside Liwa Village and the fort records. |
| `sources.json` | Every source used, with link and publisher |
| `db.js` | Generated file the website loads. Do not edit by hand. |
| `REVIEW-LIST.md` | One-line-per-record list for the team to check |

## Rules
- Every record has at least one source link and a `verified` date.
- Anything we could not confirm is `null` (for example most prices and many opening hours). We never guess.
- `status`: `verified`, `partially_verified` (booking sites only), `past_edition`, `season_not_announced`.
- Local businesses are only added as partners with their written permission (`partner: true`).
- `planner` is TripMate's own classification (time slot, zone, effort) used by the trip planner. It is not a fact from the source.

## How to update
1. Edit or add a record in the right `.json` file (copy an existing record as a template).
2. Update `verified` to the date you checked it.
3. Run `python3 data/build.py`. It checks every record and rebuilds `db.js`.
