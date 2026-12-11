# Do Better-Looking Professors Get Better Course Evaluations?

Multiple linear regression on 463 courses taught by 94 professors at the University of Texas at Austin.

## Results

- **Beauty matters, but only a little:** each extra point of beauty rating (1–10 scale) is linked to about **+0.05** on the 5-point evaluation score, even after controlling for gender, age, ethnicity and course characteristics.
- For the same beauty rating, **male professors score about 0.2 points higher**.
- **Backward selection** kept 8 of 13 predictors. One-credit courses, a higher share of students filling out the evaluation, and black-and-white photos are also linked to higher scores; older professors and those trained at non-English-language universities score lower.
- The final model explains about **17% of the variation** in scores (adjusted R² 0.16), so most of what drives evaluations is not captured here.

![Final model coefficients](images/final_model_coefficients.png)

![Score by beauty and gender](images/score_by_beauty_and_gender.png)

## Methods

- Exploratory analysis and jittered scatter plots (overlapping points hid most of the data)
- Simple and multiple linear regression with `statsmodels`
- Categorical predictors with dummy coding; checking collinearity among the six beauty ratings
- **Automated backward selection** by p-value
- Coefficient plot with 95% confidence intervals
- Residual diagnostics (linearity, constant variance, normality, independence)

**Limitations:** observational data from one university; several courses share the same professor, so observations are not fully independent.

## Files

- `professor_evaluation_regression.ipynb` – full analysis
- `data/evals.csv` – 463 courses, 21 variables (source: OpenIntro)
- `images/` – charts
