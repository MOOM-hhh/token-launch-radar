# Token Radar (radar-2-peer)

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/MOOM-hhh/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/MOOM-hhh/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: every pre-token protocol in the sealed DefiLlama
snapshot, ranked by an implied value from a peer-multiple model, with a farm
plan for each and a static dashboard to read it in.

## Model

`implied = round(tvl_usd x peer_multiple(category) x growth x maturity)`

- **Peer multiple**: the median market-cap-to-TVL ratio of the live-token
  protocols in the same category, winsorized to 0.01x-3x, shrunk toward the
  global median (prior: 5 protocols), capped at 0.02x-1.2x.
- **Growth**: `1 + clamp(change_7d, -50, 100) / 100 x 0.4`.
- **Maturity**: `0.65 + min(age_days, 1095) / 1095 x 0.35`; age is the time
  since the protocol was first listed, the record of how long it has run with
  no token. Unknown age uses 365 days.

The board covers the whole 40-protocol watchlist plus every other rankable
pre-token protocol below the floor (226 rows). Live-token protocols are set
aside with their market caps shown; they are the peers the multiples come
from. A leave-one-out check of the model on the live set is shown in the
dashboard: token multiples are noisy, and the check says so.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`,
copies `dashboard/` and `screenshots/`, and writes `dossier.json` with the
vendored `vendor/makefun-board.ts`.

## Layout

- `main.ts` — entrypoint: snapshot in, board + dashboard data + dossier out
- `lib/model.ts` — peer-multiple model, board builder, farm plans
- `dashboard/` — static page, no network: board, detail view, filters
- `screenshots/` — board, detail, filtered views of the dashboard
- `vendor/makefun-board.ts` — make.fun dossier library, copied from the kit
