# NestWorth · Pune housing

**Team 2 · PS1 · PML_CS01**

How much could a flat sell for, and how likely is a sale within 30 days? The case study has two targets. We estimate the final price in ₹ lakh (`price_lakh`) and the probability of a quick sale (`sold_30d`).

## Step 1 · EDA and data quality

Open [01_EDA_Data_Quality.ipynb](01_EDA_Data_Quality.ipynb) to review the executed notebook. It includes all seven executed code cells, three embedded figures and eight written findings in section 6. The analysis covers 4,000 labelled training listings, 1,500 test listings, 15 predictors and 12 localities. We excluded the ID and both targets from the predictors. Only training rows supplied outcome statistics.

| Notebook section | Evidence |
| --- | --- |
| 1. Inputs | Schema, IDs, target separation and row counts |
| 2. Data quality | Missing values, duplicate feature rows and floor consistency |
| 3. Outliers and distributions | IQR fences, area box plot, feature histograms and skew of raw versus log price |
| 4. Class balance and location | Sale counts, sale rates by BHK and median prices by locality |
| 5. Correlations | Pearson and Spearman correlations and a heatmap |
| 6. Written insights | Eight findings and their implications for modelling |

### Eight findings

1. **Missing values.** Only school rating has gaps. The 264 missing training values account for 6.6% of listings. Another 101 are missing in the test set. We retain these rows and recommend fitting the imputer on each training fold. We found zero duplicate feature rows and zero listings whose floor exceeds the building's total floors.
2. **Class balance.** Of 4,000 training listings, 1,974 sold within 30 days (49.35%) and 2,026 did not (50.65%). Stratified folds can preserve this near-even split.
3. **Target skew.** Mean price was ₹97.31 lakh and median price was ₹90.55 lakh. Skewness fell from 1.474 to 0.018 on the log scale. Compare both target scales using errors in lakh.
4. **Area outliers.** The 1.5 × IQR rule flagged 61 areas. A smaller group of 21 flats exceeded 4,000 sq ft, separated by a gap between 2,712 and 5,550 sq ft. Review both groups before deciding how to handle extreme sizes.
5. **Area and price.** Pearson correlation was 0.546 across all listings and 0.700 for flats up to 4,000 sq ft. The unusually large listings materially affect a single linear relationship.
6. **BHK and sale speed.** The 30-day sale rate was 61.7% for 2 BHK flats, compared with 43.5% for 1 BHK, 43.3% for 3 BHK and 24.1% for 4 BHK. A category indicator can represent this peak.
7. **Locality.** Baner's median price was ₹112.60 lakh with a 32.9% quick-sale rate. Undri's median was ₹65.30 lakh with a 64.2% quick-sale rate. Different listing mixes could contribute to this gap.
8. **Amenities.** Amenities correlated more strongly with price (0.213) than with the sale indicator (0.154). Both associations are modest. Neither establishes causation.

## Reproduce the analysis

Use Python 3.12 with Jupyter, NumPy, pandas, Matplotlib and scikit-learn. Place the organizer's `nestworth_train.csv`, `nestworth_test.csv` and `nestworth_sample_submission.csv` in a local `data/` folder next to the notebook. The sample checks the submission schema and ID order. Restart the kernel and select **Run All**. The notebook displays plots inline and writes the audit tables to `proof_results/`.
