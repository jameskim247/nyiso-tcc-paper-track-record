# NYISO TCC · Methodology

The historical simulation covers 47 delivery months from January 2023 through November 2026.

## Auctions and settlement

The simulation uses public awards without grouping buyers by identity. At each of 49 auction cutoffs, it uses disclosed auction data and congestion history through two months before first delivery. It sizes overlapping positions before restricting the performance report to the delivery window. Two opening auctions in 2022 contribute to the results. Eleven orders lacking a published price receive zero modeled awards. Estimates of award volume and price response use observations from five other markets during 2023–2026.

The model estimates partial awards and changes in clearing prices. Published prices alone do not determine available volume. For each delivery, the calculation multiplies modeled awards by the congestion settlement less auction costs, payout reductions and applicable per-unit fees. It deducts bid charges even on unfilled orders where applicable. The figures exclude corporate overhead and income on idle cash.

## Performance measures

Annualized trading P&L equals 12 times average monthly P&L. Sharpe divides that average by the sample standard deviation of monthly P&L and multiplies by the square root of 12. Months with no exposure count as zero. Drawdown measures the decline from the highest cumulative balance, starting at zero. Each annual row resets drawdown in January and reports the return earned over the months shown.

Daily amounts allocate settlement by delivery day and accrue auction costs and charges by hours or days. The timing of cash payments can differ. The largest daily drawdown was -$172,734.

## Capital and stress

Annual return on capital (ROC) divides annualized trading P&L by the unrounded modeled funding in [capital.csv](data/strategies/core/capital.csv). Actual credit requirements depend on the account.

The modeled budget of $2,714,487 covers collateral and stress reserves. A thinner-market scenario assumes tougher execution and lower positive payouts. In that scenario, annualized P&L was about $508,234 and Sharpe was 1.93. The weakest rolling twelve months earned $21,753 in the main simulation and lost $55,025 in the stress scenario.

The calculation assumes advance payments can fund later obligations. A ten-business-day delay reduces annual return to 24.40%. Without reuse, modeled funding rises to $3.43M and return falls to 21.03%.

[CSV guide](data/README.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)
