# CurrentIQ | NYISO TCC Trading

**Hypothetical NYISO results. No live trades.**

[Investor brief (PDF)](../../data/docs/currentiq-nyiso-tcc-investor-brief.pdf) · [Record](../../README.md)

> **Restated December 20, 2026.** Results through November 2026 are retrospective. The model fills strictly competitive bids at historical prices. Actual awards, prices and returns may differ. This replaces the prior dollar multiplier. The simulation sizes whole MW proportionally within each delivery group before clearing. Results include the resulting gains and losses once. Shared endpoint limits would materially reduce simulated income.

## Performance

January 2023 – November 2026 · 47 delivery months · Simulated results in USD

| Net P&L | Annualized Sharpe | Maximum daily drawdown |
|---:|---:|---:|
| **$2,178,817** | **1.595** | **-$334,584** |

## Cumulative P&L and drawdown

![Daily cumulative P&L and drawdown](../../data/docs/assets/performance.svg)

## Annual results

| Period | Net P&L | Sharpe | Maximum daily drawdown |
|---|---:|---:|---:|
| 2023 | $1,047,838 | 3.742 | -$16,043 |
| 2024 | $81,214 | 0.211 | -$334,584 |
| 2025 | $368,214 | 1.184 | -$188,246 |
| 2026 to Nov | $681,551 | 1.914 | -$248,338 |
| Total | $2,178,817 | 1.595 | -$334,584 |

## Risk

The worst day was January 18, 2024 (-$58,631). The weakest month was June 2026 (-$199,563). [Annual risk breakdown](../../data/risk/stress.csv)

Includes modeled auction fees. Financing, price impact and overhead are excluded.

## How to read the figures

Sharpe uses mean monthly net P&L divided by its sample standard deviation, annualized with √12. Drawdown measures the decline from the previous cumulative P&L peak. Annual rows reset each January. The daily ledger groups Transmission Congestion Contracts by delivery date. Weekly and monthly results sum those same daily amounts. Reported periods include scheduled idle days. Daily P&L uses hourly day-ahead congestion. Auction payments and fees are allocated across delivery hours. Data may include revisions.

## Data

[Daily](../../data/core/daily.csv) · [Weekly](../../data/core/weekly.csv) · [Monthly](../../data/core/monthly.csv) · [Summary](../../data/core/summary.csv)
