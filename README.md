# CurrentIQ · NYISO TCC Trading

The simulation tracks congestion rights across overlapping delivery periods.

**Simulated results · January 1, 2023 – November 30, 2026 · 47 months**

Results include modeled auction execution and settlement charges.

[One-page brief](investor-brief.pdf) · [Records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)

## Results

| Record | P&L / year | Sharpe | ROC | Max drawdown | Worst month | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Monthly](data/strategies/core/monthly.csv)** | $722,001 | 2.09 | 26.60% | -6.21% | -$148,950 | 39 / 47 |

P&L, Sharpe and return on capital (ROC) are annualized. The largest month-end drawdown was -$168,704 on $2,714,487 of modeled funding.

![Cumulative simulated P&L and month-end drawdown](assets/performance.png)

## Trading P&L by year

| Record | 2023 | 2024 | 2025 | 2026 to Nov | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Simulation | $1,604,108 | $294,190 | $639,887 | $289,652 | $2,827,837 |

Each year shows the actual period covered. The 2026 column is a partial year.

[Monthly](data/strategies/core/monthly.csv) · [Annual](data/strategies/core/annual.csv) · [Capital](data/strategies/core/capital.csv) · [Daily](data/strategies/core/daily.csv) · [Weekly](data/strategies/core/weekly.csv)

The calculation assumes advance payments can fund later obligations. A ten-business-day delay reduces annual return to 24.40%. Without reuse, modeled funding rises to $3.43M and return falls to 21.03%.

[Contact CurrentIQ](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
