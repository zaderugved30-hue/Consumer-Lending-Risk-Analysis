<div align="center">

# Consumer Lending Risk Insights
### Data-Driven Credit Risk Analytics

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)

**Exploratory Data Analysis · Statistical Inference · Responsible Lending**

[Overview](#project-overview) · [Findings](#key-findings) · [Reports](#reports-and-results) · [Run locally](#run-locally)

</div>

---

## Project overview

This consumer lending analytics case study investigates customer characteristics, financial information, external credit scores and historical loan applications to identify factors associated with payment difficulties. The business goal is to reduce credit risk while avoiding unnecessary rejection of creditworthy applicants.

**Scope:** data cleaning, feature engineering, univariate, bivariate and multivariate EDA, previous loan history, correlation and statistical hypothesis testing. This is an analytical study, not a deployed credit scoring model.

## Portfolio at a glance

| Current applications | Previous applications | Payment-difficulty cases | Observed rate |
|---:|---:|---:|---:|
| **307,511** | **1,670,214** | **24,825** | **8.07%** |

![Payment outcomes](visualizations/eda/target_distribution.png)

## Datasets

| File | Rows | Original columns | Purpose |
|---|---:|---:|---|
| `credit_risk_applicants.csv` | 307,511 | 122 | Current applications and TARGET |
| `credit_risk_previous_loans.csv` | 1,670,214 | 37 | Previous applications and outcomes |
| `credit_risk_metadata.csv` | 160 | 5 | Data dictionary (`encoding="cp1252"`) |

`SK_ID_CURR` links both application datasets. Previous loans are aggregated before a one-to-one left merge to preserve one row per current application. TARGET=1 represents recorded payment difficulties; TARGET=0 represents other cases. Raw and processed customer-level data are excluded from the repository.

## Analytical workflow

```mermaid
flowchart TD
  A[Raw CSV files] --> B[Data understanding and cleaning]
  B --> C[Feature engineering]
  C --> D[Aggregate previous loan applications]
  D --> E[One-to-one left merge]
  E --> F[Exploratory data analysis]
  F --> G[Correlation and hypothesis testing]
  G --> H[Business recommendations]
```

### Data cleaning and feature engineering

| Issue | Treatment |
|---|---|
| 55,374 unrealistic employment-day values | Flag and replace 365243 with NaN |
| Missing occupation | Label Unknown |
| Missing external scores | Retain missing values; flag availability |
| Income outliers | Detect with IQR; retain potentially valid extremes |
| Repeated historical applicant IDs | Preserve legitimate applications; aggregate history |
| Missing historical match | Preserve applicant; do not infer no borrowing ever occurred |

Engineered features include age and employment duration in years, credit-to-income and annuity-to-income ratios, income and credit groups, previous application count and previous refusal rate.

## Key findings

### 1. External scores

All three external scores are negatively associated with payment difficulties. EXT_SOURCE_3 has the largest absolute target correlation among selected features (**-0.1789**).

![External credit scores](visualizations/eda/external_scores.png)

### 2. Previous loan refusals

| Matching-history group | Applicants | Payment-difficulty rate |
|---|---:|---:|
| No previous refusal | 190,763 | 7.07% |
| At least one previous refusal | 100,294 | 10.32% |

The observed difference is **3.25 percentage points**. Previous refusal is a candidate risk indicator, not a causal finding or automatic rejection criterion.

![Previous loan refusals](visualizations/eda/previous_refusal.png)

### 3. Combined financial characteristics

The heatmap compares observed payment-difficulty rates across relative income and credit groups. Group sizes and quantile boundaries must be considered when interpreting results.

![Income and credit heatmap](visualizations/eda/income_credit_heatmap.png)

### 4. Correlation analysis

![Target correlations](visualizations/eda/target_correlation.png)

[View full correlation heatmap](visualizations/eda/correlation_heatmap.png)

## Statistical validation

Seven statistical tests were evaluated at a 5% significance level. Four reject H0.

| Business question | Test | Statistic | p-value | Decision |
|---|---|---:|---:|---|
| Lower mean income among payment-difficulty cases | Welch t-test (left-tailed) | -0.7307 | 0.2325 | Fail to reject H0 |
| CODE_GENDER associated with TARGET | Pearson chi-square | 920.4291 | 3.555e-202 | Reject H0 |
| NAME_EDUCATION_TYPE associated with TARGET | Pearson chi-square | 1019.2132 | 2.448e-219 | Reject H0 |
| Higher risk among previously refused applicants | Two-proportion z-test (right-tailed) | 30.3688 | 7.103e-203 | Reject H0 |
| Rate exceeds hypothetical 8% benchmark | One-proportion z-test (right-tailed) | 1.4897 | 0.06815 | Fail to reject H0 |
| Mean income differs across education groups | Welch ANOVA | 1649.0480 | 0 | Reject H0 |
| Income variance differs by TARGET | Median-centered Levene | 2.4337 | 0.1188 | Fail to reject H0 |

The 8% benchmark is hypothetical. A displayed zero p-value indicates numerical underflow. Tests were assessed individually, without multiple-testing adjustment.

## Reports and results

| Report | Description |
|---|---|
| [Executive summary](reports/Executive_Summary.md) | Key insights, recommendations and limitations |
| [Hypothesis testing report](reports/Hypothesis_Testing_Report.md) | Statistical tests and assumptions |
| [KPI summary](reports/tables/kpi_summary.csv) | Portfolio snapshot |
| [Applicant cleaning summary](reports/tables/applicant_cleaning_summary.csv) | Before/after missingness, selected columns |
| [Previous loan cleaning summary](reports/tables/previous_loan_cleaning_summary.csv) | Before/after missingness, selected columns |
| [External score analysis](reports/tables/external_score_analysis.csv) | Average scores by target |
| [Previous refusal analysis](reports/tables/previous_refusal_analysis.csv) | Counts and observed rates |
| [Income-credit analysis](reports/tables/income_credit_analysis.csv) | Default-rate pivot table |
| [Target correlations](reports/tables/target_correlation.csv) | Ranked correlations |
| [Correlation matrix](reports/tables/correlation_matrix.csv) | Selected numerical features |
| [Hypothesis test results](reports/tables/hypothesis_testing_results.csv) | Machine-readable results |

[Browse all tables](reports/tables/) · [Browse all EDA charts](visualizations/eda/)

## Business recommendations

- Validate external scores and previous refusal patterns as candidate risk indicators.
- Verify missing or anomalous employment information.
- Assess affordability using verified financial characteristics and loan terms together.
- Use demographic findings for descriptive and fairness monitoring, not automatic lending decisions.
- Validate lending policies on independent data before implementation.

## Tools and technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Statsmodels · Jupyter Notebook · Git · GitHub

## Project structure

```text
Consumer-Lending-Risk-Analysis/
├── data/
│   ├── raw/                  # Local source CSVs (excluded)
│   └── processed/            # Local cleaned CSVs (excluded)
├── notebooks/
│   └── credit_risk_eda.ipynb  # Main notebook
├── scripts/                  # Optional reusable scripts
├── reports/
│   ├── Executive_Summary.md
│   ├── Hypothesis_Testing_Report.md
│   └── tables/
├── visualizations/
│   └── eda/
├── presentation/             # Final presentation, when available
├── requirements.txt
├── .gitignore
└── README.md
```

## Run locally

```bash
git clone https://github.com/zaderugved30-hue/Consumer-Lending-Risk-Analysis.git
cd Consumer-Lending-Risk-Analysis
python -m pip install -r requirements.txt
python -m notebook
```

Place all three authorized source CSV files in `data/raw/` before executing the notebook. Open the main notebook in `notebooks/`, restart the kernel and run all cells in order. If the notebook retains its original name (`01_data_understanding.ipynb`), open that file instead.

The aggregate reports were independently calculated from the supplied CSVs using the documented feature definitions. Compare them with your local notebook results before submission.

## Limitations

- Recorded payment difficulties are not necessarily legally defined defaults.
- External scores and housing characteristics contain missing information.
- Currency and annuity payment frequency are not established.
- Independence and population representativeness are assumed for inference.
- Statistical association is not causation.
- The 8% benchmark is illustrative, not a verified industry default rate.
- No predictive model or validated approval thresholds were developed.

---

<div align="center">

**Rugved Zade** | Data Analytics Portfolio

[GitHub profile](https://github.com/zaderugved30-hue)

</div>
