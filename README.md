# CurrentIQ · NYISO TCC Trading

The strategy seeks compensation for carrying congestion across overlapping delivery periods.

**Simulated results · January 1, 2023 – November 30, 2026 · 47 months**  
After modeled auction execution and settlement charges. We selected this strategy after reviewing the historical period.

[One-page brief](investor-brief.pdf) · [Records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)

**Record change · December 27, 2026.** This [public-data replay](methodology.md) replaces the [earlier simulation](https://github.com/jameskim247/nyiso-tcc-paper-track-record/tree/8868566d6870903802928c1504516b608d4c2a1f) that relied on historical holder information. Both parts of the strategy now use the public inputs available to the paper process. The historical account carries overlapping positions. The first paper auction starts with no prior positions.

## Results

| Strategy | P&L / year | Sharpe | ROC | Max drawdown | Worst month | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Core](data/strategies/core/monthly.csv)** | $722,001 | 2.09 | 26.60% | -6.21% | -$148,950 | 39 / 47 |

P&L, Sharpe and return on capital (ROC) are annualized. The largest month-end drawdown was -$168,704 on $2,714,487 of modeled funding. Intramonth losses can be larger.

![Cumulative simulated P&L and month-end drawdown](assets/performance.png)

## Trading P&L by year

| Strategy | 2023 | 2024 | 2025 | 2026 to Nov | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Core | $1,604,108 | $294,190 | $639,887 | $289,652 | $2,827,837 |

Each year shows the actual period covered. The 2026 column is a partial year.

[Monthly](data/strategies/core/monthly.csv) · [Annual](data/strategies/core/annual.csv) · [Capital](data/strategies/core/capital.csv) · [Daily](data/strategies/core/daily.csv) · [Weekly](data/strategies/core/weekly.csv)

## Risks and coverage

The replay assumes advance payments can fund later obligations. A ten-business-day delay reduces modeled return to 24.40%. Without reuse, funding rises to $3.43M and return falls to 21.03%.

Historical simulations cannot establish executable volume or future returns. Only independently verified observations from this same strategy may extend the record. No prospective results are included.

[Contact CurrentIQ](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
