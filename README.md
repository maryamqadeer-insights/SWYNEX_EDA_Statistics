# SWYNEX EDA Statistics

Task 2 of the SWYNEX Technologies internship: exploratory data analysis (EDA) with statistics and visualizations, and at least five insights that could influence a model or a decision.

## Dataset

**Palmer Penguins**, the same dataset prepared in Task 1 (SWYNEX-Data-Preparation): body measurements of 344 penguins from three species on three islands in Antarctica, 2007 to 2009.

Source: Gorman KB, Williams TD, Fraser WR (2014). *PLoS ONE* 9(3): e90081. Released under CC0.

The notebook uses the cleaned Task 1 file (`data/processed/penguins_clean.csv`). If that file is missing, it downloads the raw data and applies the same Task 1 cleaning rules, so the result is identical.

| Column | Meaning | Type |
|---|---|---|
| species | Adelie, Chinstrap or Gentoo | category |
| island | Biscoe, Dream or Torgersen | category |
| bill_length_mm | Bill length | float |
| bill_depth_mm | Bill depth | float |
| flipper_length_mm | Flipper length | integer |
| body_mass_g | Body mass | integer |
| sex | Male, Female or Unknown | category |

## What the analysis covers

1. **Overview:** shape, types, missing values, descriptive statistics, skewness.
2. **Group sizes:** counts and shares for species, island and sex.
3. **Distributions:** histograms with mean and median, then the same split by species.
4. **Group comparisons:** box plots by species, body mass by species and sex.
5. **Relationships:** Pearson and Spearman correlation, pair plot, bill length vs depth overall and per species.
6. **Statistical tests:** one-way ANOVA with eta squared and Tukey HSD, Welch t-test with Cohen's d, chi-square with Cramer's V, variance inflation factor (VIF), outlier check by species (IQR rule).
7. **Baseline model:** 5-fold cross-validated accuracy of a majority-class guess, a decision tree and logistic regression.

## Key insights

| # | Insight | Model impact | Decision impact |
|---|---|---|---|
| 1 | Species strongly drives body mass | Keep species as a core feature | Compare per species, not overall |
| 2 | Flipper length and body mass are strongly correlated | Watch multicollinearity (VIF) | Flipper length can stand in for body mass |
| 3 | The pooled bill length and depth relationship is reversed inside each species (Simpson's paradox) | Include species in the model | Check subgroups before concluding |
| 4 | Males are heavier than females in every species | Keep sex, handle `Unknown` carefully | Balance sexes in comparisons |
| 5 | Island is tied to species | Avoid using both, risk of learning place | Do not report island effects alone |
| 6 | The four measurements nearly separate the species | A simple model is enough | Cheap field identification is possible |
| 7 | Few outliers once species are separated | Do not trim pooled data | Keep the full sample |

The exact numbers behind each insight are printed in the notebook (section 11) and saved in `tables/`.

## Repository structure

SWYNEX-EDA-Statistics/
├── eda_penguins.ipynb          Notebook with the full analysis and explanations
├── requirements.txt            Python packages needed
├── README.md
├── data/
│   └── processed/penguins_clean.csv    Cleaned data from Task 1
├── figures/                    9 charts (PNG)
└── tables/                     10 result tables (CSV)


## How to run


pip install -r requirements.txt


Then open `eda_penguins.ipynb` in Jupyter or Google Colab and choose **Run all**. An internet connection is needed only if the cleaned file is not already in `data/processed/`.

## Notes and assumptions

- Tests that involve sex use only penguins with a known sex. Penguins with `Unknown` sex are kept in all other analyses.
- The significance level is 0.05.
- Outliers are judged inside each species, not on the pooled data.
- The baseline model is a quick check of how much information the measurements carry, not a tuned final model.
