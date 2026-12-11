# Python Statistical Analysis Collection

Four statistics projects in Python. Each one starts from a real question, cleans and explores the data, and uses statistics or simulation to answer it.

| # | Project | Question | Methods |
|---|---|---|---|
| 01 | [Health, Exercise and Weight Goals of U.S. Adults](01-cdc-brfss-health-data-analysis/) | How do smoking, BMI, exercise and weight goals differ across 20,000 CDC survey respondents? | Descriptive statistics, feature engineering, chi-square test, data-quality checks |
| 02 | [Was Kobe Bryant Really "On Fire"?](02-kobe-bryant-hot-hand-simulation/) | Are a star player's shooting streaks evidence of a "hot hand", or just chance? | Conditional probability, Monte Carlo simulation (10,000 runs) |
| 03 | [Does Smoking During Pregnancy Lower Birth Weight?](03-smoking-and-birth-weight-inference/) | Is the weight gap between babies of smokers and non-smokers larger than chance? | Welch's t-test, confidence intervals, chi-square test |
| 04 | [Do Better-Looking Professors Get Better Evaluations?](04-professor-evaluation-regression/) | What predicts a professor's course evaluation score? | Multiple linear regression, dummy variables, backward selection, residual diagnostics |

---

## 01 · Health, Exercise and Weight Goals of U.S. Adults

![BMI by self-rated health and exercise](01-cdc-brfss-health-data-analysis/images/bmi_by_health_and_exercise.png)

- **BMI tracks self-rated health:** median BMI rises from 24.4 ("excellent") to 27.3 ("fair"/"poor"), and the obese share more than triples, from 9.8% to 32.9%.
- **Most people want to weigh less:** 72% of women and 55% of men reported a desired weight below their current weight.
- **Smoking history differs by gender:** 52.5% of men vs 42.4% of women have smoked 100+ cigarettes (chi-square p < 0.001).

## 02 · Was Kobe Bryant Really "On Fire"?

![Hot hand simulation](02-kobe-bryant-hot-hand-simulation/images/hot_hand_simulation.png)

- Kobe's streak pattern in the 2009 NBA Finals matches a shooter whose shots are **completely independent**.
- After a make, his next shot went in **less** often (36.4%) than after a miss (47.9%).
- 95% of 10,000 simulated independent shooters had a streak at least as long as Kobe's longest (4).
- **Conclusion:** no evidence of a hot hand in this sample.

## 03 · Does Smoking During Pregnancy Lower Birth Weight?

![Birth weight by smoking status](03-smoking-and-birth-weight-inference/images/birth_weight_by_smoking.png)

- Babies of smokers were **0.32 lb (5 oz) lighter on average** (p = 0.02; 95% CI 0.05 to 0.58 lb).
- The low-birth-weight rate was higher for smokers (14.3% vs 10.5%), but not significantly so with only 126 smokers.

## 04 · Do Better-Looking Professors Get Better Evaluations?

![Final model coefficients](04-professor-evaluation-regression/images/final_model_coefficients.png)

- Each extra point of beauty rating is linked to **+0.05** on a 5-point score, even after controlling for gender, age and course type.
- For the same beauty rating, male professors score about **0.2 points higher**.
- The final model (8 predictors, chosen by backward selection) explains about 17% of the variation.

---

## Repository Structure

```
python-statistical-analysis-collection/
├── 01-cdc-brfss-health-data-analysis/
│   ├── data/brfss_2000.csv
│   ├── images/
│   ├── cdc_brfss_health_data_analysis.ipynb
│   └── README.md
├── 02-kobe-bryant-hot-hand-simulation/
│   ├── data/kobe.csv
│   ├── images/
│   ├── kobe_hot_hand_probability_simulation.ipynb
│   └── README.md
├── 03-smoking-and-birth-weight-inference/
│   ├── data/nc.csv
│   ├── images/
│   ├── smoking_and_birth_weight_inference.ipynb
│   └── README.md
├── 04-professor-evaluation-regression/
│   ├── data/evals.csv
│   ├── images/
│   ├── professor_evaluation_regression.ipynb
│   └── README.md
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/FOFOLN6/python-statistical-analysis-collection.git
cd python-statistical-analysis-collection
pip install -r requirements.txt
jupyter notebook
```

Open any project folder and run its notebook from top to bottom. The data is included, so no internet connection is needed.

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · SciPy · statsmodels · Jupyter

## Author

**Liora Lin**
[LinkedIn](https://www.linkedin.com/in/fangfang99) · [GitHub](https://github.com/FOFOLN6)
