# Token Radar — build the best token launch radar

[![make.fun bounty](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/kazuumaa/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/kazuumaa/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

A token launch radar for the [make.fun token-radar-01 bounty](https://make.fun/bounty/token-radar-01).
It reads a sealed DefiLlama snapshot of 758 protocols, ranks every protocol that records
no token by the implied value of a token it may one day issue, and gives each one an
8-step farm plan with costs and times.

Enter more bounties on make.fun: https://make.fun/?ref=w6sbyk7k

## The model (radar-2)

Implied value follows only from the snapshot's own figures — never from a hand-kept
list of names. The multiple is what the market already pays for the same kind of
protocol:

```
multiple(category) = median(mcap_usd / tvl_usd) over the snapshot's live-token
                     protocols in that category (at least 3 of them, else the
                     global median over all live-token protocols), clamped to [0.02, 2.5]
implied = round( tvl_usd × multiple(category)
                 × (1 + clamp(change_7d, -60, 120) / 100 × 0.5)
                 × (0.6 + min(age_days, 1095) / 1095 × 0.4)
                 × (1 + 0.02 × min(chains − 1, 10)) )
```

- **Growth** rewards a protocol whose TVL is rising and penalises one whose TVL is falling.
- **Maturity** rewards a protocol that has run longer with no token yet, with diminishing
  returns past three years; an unlisted age uses 365 days.
- **Chains diversity** adds up to 20% for protocols live on many chains.

The board covers all 40 watchlist protocols (TVL ≥ $50M, no token on record) plus 186
pre-token protocols below the floor, by TVL — 226 rows in all. Live-token protocols are
kept apart in their own view, shown with their market caps, and their mcap/TVL is what
sets the category multiples. "No token" means the protocol's DefiLlama record carries
no token; implied value is this radar's own claim, never a price and never a prediction
that a token will launch.

## Farm plans

Each row carries 8 steps, derived from the protocol's own record (category, chains,
TVL, age): a fresh wallet, a category-specific main action, a second action, a spread
across a second chain when the protocol runs on one, a weekly qualifying action, a
hold period from the protocol's age, a points check, and a farm log. Capital tiers
($50–$250) come from TVL; every step states its cost and its time.

## The dashboard

`dashboard/` is a static page with no framework and no network: a sortable table
(rank, implied value, TVL, growth, age, chains, category), text search, a category
filter, a pre-token / live-token toggle, a detail view per protocol showing its figures,
the model breakdown and its farm plan, and a methodology section stating the formula
and every category multiple. Deep links: `#/protocol/<slug>` opens a detail view,
`#/filter/<category>` applies a category filter.

## Run it

Node.js 22.18 or later, standard library only:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/`
and `out/dossier.json`. Two runs over the same snapshot write byte-identical outputs:
the program reads no clock and no randomness.

## Check it

```sh
node <kit>/cli/makefun.mjs check --kit <kit> --repo .
```

## License

MIT — see [LICENSE](LICENSE).
