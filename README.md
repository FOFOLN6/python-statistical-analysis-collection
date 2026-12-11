# Python Statistical Analysis Collection

Two statistics projects in Python. Each one starts from a real question, cleans and explores the data, and uses statistics or simulation to answer it.

| # | Project | Question | Methods |
|---|---|---|---|
| 01 | [Health, Exercise and Weight Goals of U.S. Adults](01-cdc-brfss-health-data-analysis/) | How do smoking, BMI, exercise and weight goals differ across 20,000 CDC survey respondents? | Descriptive statistics, feature engineering, chi-square test, data-quality checks |
| 02 | [Was Kobe Bryant Really "On Fire"?](02-kobe-bryant-hot-hand-simulation/) | Are a star player's shooting streaks evidence of a "hot hand", or just chance? | Conditional probability, Monte Carlo simulation (10,000 runs) |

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

Open either project folder and run its notebook from top to bottom. The data is included, so no internet connection is needed.

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · SciPy · Jupyter

## Author

**Liora Lin**
[LinkedIn](https://www.linkedin.com/in/fangfang99) · [GitHub](https://github.com/FOFOLN6)
