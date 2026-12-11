# Does Smoking During Pregnancy Lower Birth Weight?

Hypothesis testing and confidence intervals on 1,000 births from the 2004 North Carolina birth records.

## Results

| Question | Result |
|---|---|
| Are babies of smokers lighter? | Yes: **0.32 lb (5 oz) lighter on average** (6.83 vs 7.14 lb) |
| Is the difference more than chance? | Yes: Welch's t-test **p = 0.02**; 95% CI for the difference: **0.05 to 0.58 lb** |
| Low birth weight (under 5.5 lb) | 14.3% of smokers' babies vs 10.5% of non-smokers', not statistically significant (chi-square p = 0.27) with only 126 smokers |
| Do older mothers (35+) have lighter babies? | No (p = 0.72) |
| Average pregnancy length | 38.3 weeks (95% CI: 38.15 to 38.52) |

![Birth weight by smoking status](images/birth_weight_by_smoking.png)

## Methods

- Exploratory analysis: group summaries, box plots and density plots
- Checking the conditions for inference (independence, sample size)
- Welch's two-sample t-test and a hand-computed 95% confidence interval for the difference in means
- Chi-square test for low-birth-weight rates
- One-sample confidence interval for pregnancy length

**Limitations:** observational data shows association, not causation; smokers may differ in other ways (age, income, prenatal care).

## Files

- `smoking_and_birth_weight_inference.ipynb` – full analysis
- `data/nc.csv` – 1,000 births, 13 variables (source: OpenIntro)
- `images/` – charts
