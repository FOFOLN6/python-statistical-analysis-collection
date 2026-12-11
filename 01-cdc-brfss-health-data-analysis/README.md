# Health, Exercise and Weight Goals of U.S. Adults

An exploratory analysis of 20,000 responses to the CDC's Behavioral Risk Factor Surveillance System (BRFSS) survey.

## Questions

1. Who is more likely to have smoked: men or women?
2. How does BMI relate to self-rated health and exercise?
3. How far apart are people's current weight and the weight they want, and does that differ by gender?

## Key Findings

| Topic | Finding |
|---|---|
| Smoking | 52.5% of men vs 42.4% of women have smoked 100+ cigarettes (chi-square p < 0.001) |
| BMI and health | Median BMI rises from 24.4 ("excellent" health) to 27.3 ("fair"/"poor"); the obese share rises from 9.8% to 32.9% |
| BMI and exercise | Median BMI is 25.1 for people who exercised in the past month vs 26.5 for those who did not |
| Weight goals | Current and desired weight are strongly correlated (r = 0.80), but 72% of women and 55% of men want to weigh less |
| Distribution | Weight is right-skewed (skewness 0.96), so 70.8% of values fall within one standard deviation, more than the 68% of a normal distribution |

These are associations in survey data, not causes.

![BMI by health and exercise](images/bmi_by_health_and_exercise.png)

![Weight goals](images/weight_goals.png)

![Smoking by gender](images/smoking_by_gender.png)

## Data

| Column | Meaning |
|---|---|
| genhlth | Self-rated general health (excellent, very good, good, fair, poor) |
| exerany | Exercised in the past month (1 = yes) |
| hlthplan | Has health coverage (1 = yes) |
| smoke100 | Has smoked at least 100 cigarettes (1 = yes) |
| height / weight / wtdesire | Height (in), current weight (lb), desired weight (lb) |
| age / gender | Age in years, m / f |

Source: CDC Behavioral Risk Factor Surveillance System (2000), 20,000-respondent sample distributed by OpenIntro.

## Methods

- **Feature engineering:** BMI (weight / height² × 703), BMI category, desired-minus-current weight, weight goal (lose / stay / gain)
- **Descriptive statistics:** medians, quartiles, relative frequencies, correlation, skewness
- **Hypothesis test:** chi-square test of independence for smoking history and gender
- **Data-quality check:** identified implausible desired weights (for example 680 lb) and used medians so outliers do not distort the results

## Files

- `cdc_brfss_health_data_analysis.ipynb` – full analysis
- `data/brfss_2000.csv` – dataset
- `images/` – charts
