# CurrentIQ · NYISO TCC Trading

The strategy seeks compensation for carrying congestion across overlapping delivery periods.

**Simulated results · January 1, 2023 – November 30, 2026 · 47 months**  
After modeled auction execution and settlement charges. We selected this strategy after reviewing the historical period.

[One-page brief](investor-brief.pdf) · [Records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)

**Record change · December 27, 2026.** This simulation replaces the [previous report](https://github.com/jameskim247/nyiso-tcc-paper-track-record/tree/5ffed2a1b166280e1f8fd434b2a59d4c054c96c4). Its results stand alone. Earlier figures and paper decisions are excluded.

Historical results use holder information that the prospective process cannot reproduce at bid time. The paper process uses available public data instead. The reported capital return also depends on the treatment of advance payments.

## Results

| Strategy | P&L / year | Sharpe | ROC | Max drawdown | Worst month | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Core](data/strategies/core/monthly.csv)** | $761,781 | 2.03 | 25.78% | -5.95% | -$154,158 | 38 / 47 |

P&L, Sharpe and return on capital (ROC) are annualized. The largest month-end drawdown was -$175,763 on $2,954,747 of modeled funding. Intramonth losses can be larger.

![Cumulative simulated P&L and month-end drawdown](assets/performance.png)

## Trading P&L by year

| Strategy | 2023 | 2024 | 2025 | 2026 to Nov | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Core | $1,742,247 | $299,154 | $644,231 | $298,011 | $2,983,642 |

Each year shows the actual period covered. The 2026 column is a partial year.

[Monthly](data/strategies/core/monthly.csv) · [Annual](data/strategies/core/annual.csv) · [Capital](data/strategies/core/capital.csv) · [Daily](data/strategies/core/daily.csv) · [Weekly](data/strategies/core/weekly.csv)

## Risks and coverage

This version uses revised expected awards and a modeled cost allowance. Whole-unit simulations lose the positive rolling-year result in 22% to 30% of draws. A ten-business-day capital delay lowers modeled return to 23.86%.

Historical simulations cannot establish executable volume or future returns. Only independently verified observations from this same strategy may extend the record. No prospective results are included.

[Contact CurrentIQ](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
