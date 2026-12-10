# Long-Term Capital Market Assumptions

A collation of long-term asset class views published by global asset managers and consultants, compiled by Peresec.

This repository holds the data behind the Peresec [*Long-Term Capital Market Assumptions* summary](https://www.peresec.com/insights/ltcma-summary/): the 2024, 2025 and 2026 editions.

## What is in the data

Each edition collects the expected return, standard deviation and correlation views that institutions publish in their capital market assumption reports. Every institution's own asset classes are mapped to 36 standard asset names in four classes (Equities, Fixed Income, Cash, Alternative).

| Edition | Institutions | Return views | Standard deviation views | Correlation views |
|---|---|---|---|---|
| 2024 | 46 | 753 | 619 | 691 |
| 2025 | 48 | 807 | 579 | 6,455 |
| 2026 | 51 | 870 | 685 | 6,933 |

Correlations for 2024 come from five institutions only, so no consensus correlation matrix is given for that edition.

The intended CMA basis for every return is a **10-year horizon in USD, as an annualised nominal geometric return**. Risk is the forecast annual standard deviation. Not every institution publishes on that basis: see below for more information, and `data/basis_by_institution.csv` for detail.

### Currency convention

Returns are shown from the point of view of a USD investor:

- **Equities** are unhedged, in USD.
- **Bonds** are hedged to USD. Emerging-market local-currency debt is the exception and is unhedged.
- **Developed Markets Ex US Cash** is the local-currency cash rate, not a USD return.
- **Alternatives** are in USD as published.

Where a report gives its own USD figure on this convention, that figure is used. Where it gives only a local-currency or differently hedged figure, Peresec converted it by interest-rate parity: USD return = published return + (USD cash rate - local cash rate), applied to each country or regional component before averaging, using the cash rates in the same report. Reports with no usable cash rates are left as published and marked as such. Only returns are converted. Volatilities and correlations are as published, so for converted lines they reflect local-currency risk.

### Currency basis of non-US bonds

Institutions publish non-US and global bonds on different bases, so each of these views is tagged in `currency_basis`:

- *hedged*: the report gives the view hedged to USD. Where a report publishes both a hedged and an unhedged line, the hedged line is used.
- *converted (hedged equivalent)*: converted from local currency by interest-rate parity, as above.
- *unhedged*: the report gives only an unhedged USD figure.
- *unhedged (inferred)*: the report does not say, but a government or aggregate bond volatility of 7.5% or more is treated as unhedged. Stated hedged views of these assets sit at 3.1% to 7.1%, and stated unhedged views at 6.4% to 13.2%. No inference is made for credit, high yield or inflation-linked bonds.
- *local currency*: published in a non-USD currency and left as published.
- *not stated*: the report does not say, and no inference is made.

All values are kept in `cma_2024_2026.csv`. In the web summary and in `consensus_summary.csv`, the volatilities and correlations of views tagged *unhedged*, *unhedged (inferred)* or *local currency* are left out, because currency risk dominates them; their returns are used. Filter on `currency_basis` to make a different choice.

## Files

- `data/cma_2024_2026.csv`: the full dataset, one row per view.
  Columns: `edition`, `asset_class_1`, `asset_1`, `asset_class_2`, `asset_2`, `institution`, `statistic` (`Return`, `Standard Deviation` or `Correlation`), `forecast` (a decimal: 0.065 is 6.5%), `currency_basis` (for non-US and global bond views only; see below). `asset_class_2` and `asset_2` are filled only for correlations, which are stored in both directions with the diagonal.
- `data/basis_by_institution.csv`: for each institution and edition, the report title and date, horizon, currency, return basis, and where the views depart from the intended CMA basis.
- `data/consensus_summary.csv`: for each edition, asset and statistic, the median, mean, number of views, range and middle half, and the change in the median on the prior edition.
- `data/consensus_correlation_core_2026.csv` and `..._2025.csv`: the consensus (median) correlation matrix for the 11 core assets, adjusted where needed to be a valid correlation matrix, the building blocks of a global balanced fund: US Large Cap, Developed Markets Ex US, Emerging Markets, US Government, US Inv. Grade Corporate, US High Yield, US TIPS, Emerging Markets Govt (Hard), US Cash, REITS and Commodities.

## How to read the figures

- **Median as the headline.** The consensus for an asset is the median across the institutions that publish a view for it, so the number of views differs from asset to asset. Treat any figure resting on fewer than five views with care.
- **Changes between editions** in `consensus_summary.csv` are the difference between the two editions' medians, each taken over every institution with a view that year. Coverage grows from 46 to 48 to 51 institutions, so a change reflects both revised views and changes in which institutions contribute.
- **CMA basis.** Each institution is marked as one of the following in `basis_by_institution.csv`:
  - *on basis*: published on the intended CMA basis.
  - *converted*: Peresec converted the report's figures to the intended CMA basis: arithmetic to geometric (arithmetic less half the variance), real to nominal (real plus inflation), or to the currency convention above.
  - *basis not stated*: the report does not say whether its returns are geometric or arithmetic; the figures are used as they stand.
  - *as published*: the report uses another horizon or currency and offers no means of converting, so the figures are used as they stand.
- **Regional averages.** Some lines, mostly the "Developed Markets Ex US" assets, are simple averages of an institution's country or regional figures where it publishes no aggregate.
- **Zero standard deviations.** BlackRock, Schroders and EFG publish a volatility of zero for cash, treating it as the risk-free asset. These are held as zero and counted as views in the consensus.
- **Consensus correlation matrix.** Each cell is the median over the institutions that publish that pair, and every pair among the 11 core assets has at least five views. The 2025 core matrix is a valid correlation matrix (positive definite) as it stands. The 2026 median matrix falls marginally short (smallest eigenvalue -0.015), so the file gives the nearest valid matrix; no cell moves by more than 0.01. Matrices built in other ways from this data, for example over a wider set of assets or with weighted averages, may not be valid and would need adjusting before use in portfolio construction or risk management.
- **Names.** BNY Mellon was renamed BNY Investments in 2026 and appears as BNY Mellon throughout.

## Sources

All figures are taken from publicly available reports; the reports themselves belong to their publishers and are not reproduced here.

## Scope

The data is a collation of third-party views, provided for information and research. It is not investment advice, and Peresec does not endorse any individual forecast.

## Licence

The dataset and the files in this repository are released by Peresec under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0): see `LICENSE`. You may copy, share and adapt the data, including commercially, provided you credit Peresec, link to the licence and say if you changed anything.

The licence covers Peresec's compilation only. The underlying forecasts and the source reports remain the property of their publishers.

Suggested citation: Peresec Research (2026), *Long-Term Capital Market Assumptions: Institutional Views, 2024 to 2026*.
Compiled by Emlyn Flint, Florence Chikurunhe and L. van Schaik
