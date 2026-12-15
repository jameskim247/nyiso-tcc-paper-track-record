# CurrentIQ | NYISO TCC Trading

**Hypothetical NYISO results at 3× modeled net P&L. No live trades.**

[Investor brief (PDF)](../../data/docs/currentiq-nyiso-tcc-investor-brief.pdf) · [Record](../../README.md)

## Performance

January 2023 – November 2026 · 47 delivery months · Simulated results in USD

| Net P&L | Annualized Sharpe | Maximum daily drawdown |
|---:|---:|---:|
| **$2,466,397** | **1.293** | **-$514,712** |

## Cumulative P&L and drawdown

![Daily cumulative P&L and drawdown](../../data/docs/assets/performance.svg)

## Annual results

| Period | Net P&L | Sharpe | Maximum daily drawdown |
|---|---:|---:|---:|
| 2023 | $1,179,555 | 4.350 | -$29,838 |
| 2024 | $64,294 | 0.106 | -$514,712 |
| 2025 | $441,039 | 1.006 | -$314,454 |
| 2026 to Nov | $781,509 | 1.509 | -$283,579 |
| Total | $2,466,397 | 1.293 | -$514,712 |

## Risk

The worst day was June 19, 2024 (-$97,500). The weakest month was June 2024 (-$339,421). [Annual risk breakdown](../../data/risk/stress.csv)

Includes modeled auction fees. Financing, price impact and overhead are excluded. Hypothetical returns multiply modeled net P&L by three, including losses. Awards use shared endpoint limits. Capacity at this scale is unverified. No actual awards. Data through November 2026 are retrospective.

## How to read the figures

Sharpe uses mean monthly net P&L divided by its sample standard deviation, annualized with √12. Drawdown measures the decline from the previous cumulative P&L peak. Annual rows reset each January. The daily ledger groups Transmission Congestion Contracts by delivery date. Weekly and monthly results sum those same daily amounts. Reported periods include scheduled idle days. Daily P&L uses hourly day-ahead congestion. Auction payments and fees are allocated across delivery hours. Data may include revisions.

## Data

[Daily](../../data/core/daily.csv) · [Weekly](../../data/core/weekly.csv) · [Monthly](../../data/core/monthly.csv) · [Summary](../../data/core/summary.csv)
