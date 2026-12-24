# Customer Engagement and Purchase Conversion Analysis
## Figure captions, source notes, and table notes

### Figure 1. Product-Page Browsing and Purchase Conversion by Visitor Type and SpecialDay Proximity
Comparison of median product-page visits and session purchase rates by visitor type and the original SpecialDay index.

**Source:** UCI Online Shoppers Purchasing Intention Dataset (https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset); author's calculations. Analytical sample: 12,243 shopping sessions.

**Note:** SpecialDay is a 0–1 index of proximity to holidays such as Valentine's Day and Mother's Day. Zero is outside a recorded holiday-proximity period; higher values indicate greater proximity. Purchase rate is the percentage of sessions that resulted in a purchase. The panels use different scales for page visits and percentages. SpecialDay group sizes differ substantially.

### Table 1. OLS Regression Results — Product-Page Visits
Preferred OLS model estimating the conditional association of visitor type and SpecialDay proximity with the number of product-related pages visited.

**Source:** UCI Online Shoppers Purchasing Intention Dataset; author's calculations. Analytical sample: 12,243 shopping sessions.

**Note:** Coefficients are expressed in product-page visits; 95% confidence intervals and p-values use HC3 heteroskedasticity-robust standard errors. Returning Visitor is compared with New Visitor (reference category). SpecialDay uses the original 0–1 index. Estimates describe conditional associations, not causal effects.

### Table 2. Logistic Regression Results — Purchase Completion
Preferred logistic regression results showing log-odds coefficients, odds ratios, and average marginal effects (AMEs), with 95% confidence intervals.

**Source:** UCI Online Shoppers Purchasing Intention Dataset; author's calculations. Analytical sample: 12,243 shopping sessions.

**Note:** Returning Visitor is compared with New Visitor (reference category). SpecialDay uses the original 0–1 proximity index. Odds ratios describe differences in odds, not probabilities. The Returning Visitor AME is an average discrete probability difference; the SpecialDay AME is an average local derivative. AMEs are reported in percentage points (pp). Results are associational, not causal.

### Figure 2. OLS Residual Distributions by Visitor Type and SpecialDay Proximity
Boxplots of residuals from the preferred OLS model, grouped by visitor type and original SpecialDay index values.

**Source:** UCI Online Shoppers Purchasing Intention Dataset; author's calculations. Analytical sample: 12,243 shopping sessions.

**Note:** Boxes show the interquartile range and center lines show the median; whiskers depict spread beyond the box according to the plotting convention. Dashed horizontal lines mark zero residual. The displayed y-axis is restricted to −60 to 60 pages for readability; observations outside that range remain in the model, and individual outlier points are not displayed. The original 0–1 SpecialDay index is used.
