# Token Radar — a make.fun bounty entry

[![token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)

[![rank](https://make.fun/badge/token-radar-01/davidfrancis-bit/makefun-token-radar-entry/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/davidfrancis-bit/makefun-token-radar-entry/reward.svg)](https://make.fun/bounty/token-radar-01)

Build the best token launch radar. The program reads a sealed snapshot of every protocol
DefiLlama tracks, works out which ones still record no token, ranks them by what their
launch would be worth, and hands in a web dashboard that shows the board, a detail view
for each protocol and the steps to farm it.

## The model (radar-2)

`implied = round(tvl_usd x category multiple x plausibility x growth multiplier x maturity)`

- **Category multiple**: the median market-cap-to-TVL ratio of the trading protocols in the
  same DefiLlama category (at least 3 of them), clamped to 0.05–0.60; 0.25 when a category has
  too few trading protocols to read. Recomputed from the snapshot on every run.
- **Plausibility**: 0.2 for exchanges, bridges and liquid-staking products of tokens that
  already trade (the same categories the watchlist rule keeps out), 1.0 otherwise.
- **Growth multiplier**: `1 + clamp(change_7d, -60, 120) / 100 x 0.5`.
- **Maturity**: `0.6 + min(age_days, 1095) / 1095 x 0.4`; an unlisted age uses 365 days.

No protocol name is special-cased. The board covers all 40 watchlist protocols and adds
every pre-token protocol below the watchlist floor (226 rows). Live-token protocols are
kept apart with their market caps shown. A protocol "records no token" — that is never a
claim that it has none, and implied value is this entry's claim, never a price.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`, `dashboard/`,
`screenshots/` and `dossier.json` to the output directory. Open `out/dashboard/index.html`
in a browser to use the radar.

## Layout

- `main.ts` — the entry program
- `lib/model.ts` — the model, the board, the farm plans, the dashboard data
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit
- `dashboard/` — the static page (no network, no framework)
- `screenshots/` — the board, a detail view and a filtered view
