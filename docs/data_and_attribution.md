# Data source and attribution

- **Dataset:** Online Shoppers Purchasing Intention Dataset, UCI Machine Learning Repository (donated 2018).
- **Authors (UCI citation):** C. Sakar and Y. Kastro.
- **DOI:** https://doi.org/10.24432/C5F88Q
- **Dataset page:** https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (attribution required).
- **Unmodified input file:** `online_shoppers_intention.csv`, 12,330 records. The analysis creates in-memory transformations; it does not overwrite this source CSV.

## Analytical sample

1. Remove 85 sessions with `VisitorType == 'Other'` (outside the defined new-versus-returning comparison).
2. Remove 2 New Visitor sessions with `ProductRelated == 0` and `Revenue == True`. These rows were judged suspicious, **not independently verified as erroneous**. The analysis notebook checks sensitivity to reinstatement.
3. Retain **12,243 sessions** for the preferred OLS and logistic models.

`SpecialDay` is an original **0–1 index** with six recorded values (0, 0.2, 0.4, 0.6, 0.8, 1). It measures proximity to special occasions, not whether a purchase happened *on* the holiday. A binary recoding appears in exploratory notebook work but **is not used in the preferred models or final presentation charts**.

## Citation

> Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q.

This is a portfolio analysis of a public dataset, not an endorsement by UCI or a study of a named retailer.
