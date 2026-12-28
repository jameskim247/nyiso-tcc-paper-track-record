# NYISO TCC | Historical methodology

Version 2026.12-r2 covers 47 calendar months through 2026-11-30. This is a separate retrospective study. The release contains no prospective order receipts. File hashes check content only.

## Public inputs and timing

We reconstructed decisions at 49 monthly auction cutoffs, including two opening auctions in 2022. The reported results cover 47 delivery months. Each auction uses earlier published auction data and congestion history through two months before first delivery. We rebuilt the second set of orders against the first set and prior exposure. All eligible delivery periods entered sizing before we selected the reporting window. The reported capital and returns exclude rights delivering after November 2026. The first prospective auction starts flat. The historical replay carries overlapping positions.

The calculation uses public award quantities without grouping participants by holder identity. Award and clearing-price response estimates draw on 2023–2026 observations in five other markets. Those calibrations and strategy choices are retrospective. A public input history cannot establish how an added portfolio would have cleared. Eleven orders with no published price received zero modeled awards.

## Trading results

The two parts use different historical location classifications and can select the same path. In five auction, path and delivery combinations the lists overlap. In two, both parts receive modeled awards. Their effective costs include separate execution allowances. These costs do not represent two actual clearing prices for one right. Fractional modeled awards represent expected quantities. Actual awards are in whole MW.

A model estimates awards and the resulting auction costs. It allows partial awards and changes to prices. These are estimates of execution. The model cannot prove simultaneous network feasibility. For each delivery we multiply awards by congestion settlement less modeled auction price, the recorded payout reduction and applicable per-unit fees. We subtract recorded bid charges including those on unfilled orders. No second impact charge is added. The charges follow the frozen ledger. Any later fee, funding or settlement revision needs a new reconciliation and release. No corporate overhead or return on idle cash is included.

Calendar months with no exposure remain in the sample. Annualized trading P&L is 12 times average monthly P&L. Sharpe uses monthly sample deviation, a zero trading hurdle and the square root of 12. Monthly drawdown measures the fall from the highest cumulative month-end close, starting at zero. Annual drawdowns reset in January. Partial-year returns are unannualized. Download amounts retain extra decimals to support aggregation.

## Capital and stress

Trading ROC divides annualized trading P&L by the study's fixed modeled funding requirement, including collateral and stress reserves. It is not an actual posted balance or a credit determination. The thinner-market stress in the study models tougher execution and reduced positive payouts. Its historical annualized P&L was approximately $508,234 at Sharpe 1.93. The weakest rolling twelve months earned $21,753 under the base model and lost $55,025 under stress. More severe losses are possible.

The replay assumes advance payments can fund later obligations. A ten-business-day delay reduces modeled return to 24.40%. Without reuse, funding rises to $3.43M and return falls to 21.03%. The fixed capital budget covers both normal and stressed cases. It includes opening exposure, a reserve for drawdowns and a floor based on historical shocks.

Daily delivery accruals use time-specific congestion components. Auction prices and charges accrue by hours or days. Funding corrections reconcile to the monthly ledger. These dates do not represent cash receipts. Daily drawdown was -$172,734.

## Record policy

The historical ledger uses a fixed modeled funding requirement of **$2,714,487**. Return on capital uses the unrounded amount in [capital.csv](data/strategies/core/capital.csv). Strategy selection incorporated this history. Replaying settlements checks arithmetic and does not demonstrate profitability in live auctions.

Only this version is eligible for future observations. A prospective result requires a timely commitment for the same decision rule, independently verified inputs, a matching order digest and a reconciled delivery ledger. A missed decision stays missing. Any revised settlement needs a dated correction. [Commitments](commitments.csv) has only its header until publishable evidence exists.

[Data guide](data/README.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)
