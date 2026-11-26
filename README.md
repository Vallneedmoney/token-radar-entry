# Token Radar — pre-token protocols ranked by implied value

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/Vallneedmoney/token-radar-entry/rank.svg)](https://make.fun/c/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/Vallneedmoney/token-radar-entry/reward.svg)](https://make.fun/c/token-radar-01)

A token launch radar built from a sealed DefiLlama snapshot (14 November 2026).
It ranks every pre-token protocol the snapshot can rank — the 40-protocol
watchlist as the floor, plus 158 early pre-token protocols below the $50M
floor — by an implied launch value, and gives each one a concrete farm plan.

## The model (radar-2)

```
implied = round( tvl_usd x ratio(category)
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

`ratio(category)` is the median market-cap/TVL of the live-token protocols in
that category, when at least 4 of them trade; otherwise the global median of
live-token mcap/TVL (0.214 in this snapshot, from the 128 live tokens with a
positive market cap), clamped to 0.02–0.60. Age is the
time since the protocol was first listed. No protocol name is special-cased:
the same function scores every row, and the dashboard recomputes each row
from the snapshot figures so the page and `board.json` agree.

Live-token protocols are kept apart in their own view with their market caps —
a fact, not a model — and their ratios are the market the model prices from.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

`main.ts` (Node 22, standard library only) reads the snapshot, writes
`board.json` (198 rows), `data.js`, copies `dashboard/` and `screenshots/`,
and writes `dossier.json` with the vendored make.fun library.

## The dashboard

`dashboard/` is a static page with no network: search, category and chain
filters, sortable columns, a top-5 spotlight, tier badges (S/A/B/C),
watchlist and early badges, a per-protocol detail view with the model's
breakdown and a 7-step farm plan (each step states its cost and time), and a
separate live-token view.

Implied value is an estimate from one snapshot, not a price and not a
prediction that a token will launch.
