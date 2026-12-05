# Executive Summary | Consumer Lending Risk

## Portfolio snapshot

| Metric | Result |
|---|---:|
| Current loan applications | 307,511 |
| Previous applications (full source) | 1,670,214 |
| Payment-difficulty cases | 24,825 |
| Payment-difficulty rate | 8.07% |
| Applicants with matching history | 291,057 |
| Applicants without matching history | 16,454 |

## Key findings

- External score 3 has the largest absolute target correlation among selected variables (-0.1789); it is a modest association, not a standalone predictor.
- Applicants with previous refusals have a 10.32% observed payment-difficulty rate versus 7.07% for those without refusals among applicants with matching history: a 3.25 percentage-point difference.
- 55,374 unrealistic employment-duration values were treated as missing. Original applicant rows were retained.
- Four of seven individual statistical tests reject the null hypothesis at 5%. The income t-test does not establish that mean income is lower in the payment-difficulty group.

![External scores](../visualizations/eda/external_scores.png)

![Previous refusal comparison](../visualizations/eda/previous_refusal.png)

## Recommendations

1. Evaluate external scores and previous refusals as candidate risk indicators, with independent validation.
2. Verify employment information and improve missing data collection.
3. Assess affordability using verified income and loan terms together.
4. Use demographic comparisons for descriptive and fairness monitoring rather than automatic eligibility or pricing.
5. Validate any proposed credit limit, pricing or approval policy before implementation.

## Limitations

TARGET=1 represents recorded early-installment payment difficulties, not necessarily legal default. The 8% comparison benchmark is hypothetical. Monetary units and annuity frequency are not established. Missing information and sample coverage affect interpretation. Association is not causation; independence and population representativeness are assumed for inference. No predictive model or validated lending thresholds were developed.

See [hypothesis testing report](Hypothesis_Testing_Report.md) and [aggregate tables](tables/).
