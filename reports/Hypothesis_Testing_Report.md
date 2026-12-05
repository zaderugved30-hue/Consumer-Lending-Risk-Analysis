# Hypothesis testing report

Significance level: 0.05. Tests are exploratory and evaluated individually.

| Business question | Test | Statistic | p-value | Decision |
|---|---|---:|---:|---|
| Lower mean income among payment-difficulty cases | Welch t-test (left-tailed) | -0.7307 | 0.2325 | Fail to reject H0 |
| CODE_GENDER associated with TARGET | Pearson chi-square | 920.4291 | 3.555e-202 | Reject H0 |
| NAME_EDUCATION_TYPE associated with TARGET | Pearson chi-square | 1019.2132 | 2.448e-219 | Reject H0 |
| Higher risk among previously refused applicants | Two-proportion z-test (right-tailed) | 30.3688 | 7.103e-203 | Reject H0 |
| Rate exceeds hypothetical 8% benchmark | One-proportion z-test (right-tailed) | 1.4897 | 0.06815 | Fail to reject H0 |
| Mean income differs across education groups | Welch ANOVA | 1649.0480 | 0 | Reject H0 |
| Income variance differs by TARGET | Median-centered Levene | 2.4337 | 0.1188 | Fail to reject H0 |

## Assumptions and limitations

- Welch t-test: independent groups assumed; unequal variances permitted. Extreme income skew and influential observations limit mean-based inference.
- Chi-square: independent categorical observations assumed; unknown gender excluded. Expected counts should be checked in the notebook.
- Proportion tests: binary outcomes, independent observations assumed, large expected event/non-event counts. The refusal test uses applicants with matching history only.
- Welch ANOVA: independent groups assumed; unequal variance permitted. Extreme skew and unequal group sizes limit interpretation.
- Median-centered Levene: independent observations assumed; more robust to skew than a classical variance F-test.
- The 8% benchmark is hypothetical, not an industry statistic. A displayed p-value of zero indicates numerical underflow. No multiple-testing adjustment is applied.

Statistical significance is not practical significance or causation.
