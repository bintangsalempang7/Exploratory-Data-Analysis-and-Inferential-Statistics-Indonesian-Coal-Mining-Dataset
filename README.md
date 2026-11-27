# Exploratory Data Analysis and Inferential Statistics: Indonesian Coal Mining Dataset

Exploratory data analysis (EDA) and inferential statistics of 571 coal mines in Indonesia using Python. This project compares production capacity across mine statuses and tests its relationship with the year a mine started operating.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Google%20Colab-orange)

## Description

The dataset comes from the **Global Energy Monitor (Global Coal Mine Tracker)** and was obtained through **OverWatts – Open Energy Atlas**. Each row represents one mine, with information on its identity, operational status, operating company, geographic location, operating year, and production capacity.

- **Number of observations:** 571 mines
- **Number of variables:** 19 (5 numeric, 14 categorical)
- **Key variables:** `status`, `productionMtpa`, `yearOnline`, `yearRetired`, `latitude`, `longitude`

## Research Questions

1. What are the general characteristics of the dataset (number of observations, variables, distributions, descriptive statistics)?
2. What is the data quality (missing values, outliers, normality)?
3. How are mine statuses distributed (operating, idle, proposed, cancelled)?
4. Does the production capacity of operating mines differ significantly from that of idle mines?
5. Is there an association between mine status and production capacity category?
6. What is the estimated mean production capacity per status (95% confidence interval)?
7. Is the year a mine started operating linearly related to its production capacity?

## Methods

| Stage | Method |
|---|---|
| Data quality | Missing values, outliers (IQR), Shapiro-Wilk, Q-Q plot |
| Two-group comparison | Levene, Welch t-test, Mann-Whitney, Cohen's d |
| Multi-group comparison | Kruskal-Wallis (post-hoc Mann-Whitney + Bonferroni), One-Way ANOVA (post-hoc Tukey HSD) |
| Categorical association | Chi-Square, Cramér's V |
| Estimation | 90%, 95%, and 99% confidence intervals |
| Regression | Simple and multiple linear regression, Breusch-Pagan, VIF |

## Key Findings

- Most mines are **operating** (71.63%), followed by **idle** (23.64%), **proposed** (3.85%), and **cancelled** (0.88%).
- Production is strongly right-skewed: mean 1.83 Mtpa, median 0.34 Mtpa.
- **Operating** mines produce more than **idle** mines (Welch t-test p = 0.000122; Mann-Whitney p = 0.000453), but the effect size is small (Cohen's d = 0.25; median difference about 0.22 Mtpa).
- There is an association between status and production category (Chi-Square p = 0.000290; Cramér's V = 0.1686). About 33% of operating mines have high capacity (> 1 Mtpa), compared with about 14% of idle mines.
- `yearOnline` is negatively related to production (b = −0.313 Mtpa per year; p < 0.001), but the multiple regression model explains only about 11% of the variation (adjusted R² = 0.1100).

## Repository Structure

```
.
├── EDA_Tambang_Batu_Bara_Indonesia_FINAL.ipynb   # Full analysis notebook
├── dataset_tambang_indonesia_eda.csv             # Dataset
├── Laporan_Analisis_Data_Tambang_Batu_Bara.docx  # Full report
└── README.md
```

## How to Run

### Google Colab
1. Upload `EDA_Tambang_Batu_Bara_Indonesia_FINAL.ipynb` to Google Colab.
2. Run all cells from top to bottom.
3. Upload `dataset_tambang_indonesia_eda.csv` when prompted.

### Local
```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
jupyter notebook EDA_Tambang_Batu_Bara_Indonesia_FINAL.ipynb
```

## Libraries

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`

## Limitations

- The `coalType` variable is almost entirely empty (99.30%) and was therefore not used; `productionMtpa` has 18.04% missing data.
- The data are not normally distributed and contain outliers (61 in `productionMtpa`), so nonparametric tests were used for comparison.
- The `proposed` and `cancelled` groups have only 3 production records each, so their results cannot be generalized.
- Regression residuals are non-normal and heteroscedastic; the regression results do not imply causation.

## Future Work

- Complete the missing data using other official sources.
- Apply a log transformation to `productionMtpa` and robust standard errors (HC3) in the regression.
- Add variables such as mine scale, reserves, and investment.
- Add observations for the `proposed` and `cancelled` groups.

## Data Source

Global Energy Monitor. *Global Coal Mine Tracker*. Accessed through OverWatts – Open Energy Atlas. The data are subject to the license and terms of use of the original provider.
