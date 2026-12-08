[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/Clyan-yan/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/Clyan-yan/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

# Token Radar — pre-token protocols ranked by implied value

A radar for token launches that have not happened yet. It reads a sealed
DefiLlama snapshot of every protocol DefiLlama tracks, finds the ones that
record no token, ranks them by what their launch would be worth, and shows a
reader how to farm each one.

Entry for the [make.fun bounty "Build the best token launch radar"](https://make.fun/bounty/token-radar-01).

## What it covers

- **226 pre-token rows**: all 40 protocols on the snapshot's watchlist
  (TVL ≥ $50M, no token on record), plus all 186 other rankable pre-token
  protocols below the floor — every one in the snapshot, not a sample.
- **36 live-token protocols set aside** on a separate tab, shown with their
  market cap, never mixed into the ranking.
- A **detail view for every protocol**: the model's full breakdown and a
  7-step farm plan with costs and times.
- **Filters**: search, category, chain, minimum TVL, watchlist-only, and
  sorting by implied value, TVL, growth, age or name.

## The model (radar-2)

One function scores every protocol from the snapshot's own figures; no
protocol name is special-cased:

```
implied = round( tvl_usd x 0.30 x growth x maturity x breadth )
growth   = max(0.55, 1 + clamp(change_7d, -60, 120) / 100 x 0.60)
maturity = 0.55 + min(age_days, 1460) / 1460 x 0.45
breadth  = 1 + 0.04 x min(chains - 1, 4)
```

TVL is the size of the business a token would price; seven-day growth is
momentum, clamped so one hot week cannot dominate; age is how long the
protocol has run with no token, capped at four years; chain breadth is reach
across chains. The 0.30 base multiple is the model's one stated assumption:
a launch priced at roughly three-tenths of TVL. An implied value is a model,
not a promise — it predicts nothing about whether or when a token launches.

Farm plans are derived from each protocol's own record (category, main
chain, TVL, age): the action, the capital ($50–$250 by TVL), chain-aware gas
bands, a weekly cadence, a hold window, a points-page check, an exit plan
and a farm log.

## Data

The snapshot is sealed: DefiLlama `https://api.llama.fi/protocols`,
fetched 2026-11-14, 758 protocols at or above $5M TVL. The dashboard renders
with no network from its own data file; there are no live prices here.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`,
copies `dashboard/` and `screenshots/`, and writes `dossier.json` with the
vendored make.fun library. Open `out/dashboard/index.html` in a browser.

## License

MIT — see `LICENSE`.
