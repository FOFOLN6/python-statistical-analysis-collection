# Was Kobe Bryant Really "On Fire"? Testing the Hot Hand with Simulation

Basketball fans believe in the **hot hand**: after a few makes, a player is more likely to make the next shot. This project tests that belief with Kobe Bryant's 133 shots in the 2009 NBA Finals.

## Question

Are Kobe's shooting streaks longer or more common than those of a shooter whose shots are completely independent?

## Approach

1. **Measure streaks:** count made shots in a row before each miss.
2. **Conditional probability:** compare Kobe's hit rate right after a make with his hit rate right after a miss (within the same game).
3. **Monte Carlo simulation:** simulate 10,000 independent shooters with Kobe's hit rate (43.6%) over 133 shots and see where Kobe's real results fall.

## Results

| Statistic | Kobe | Independent shooter (median of 10,000 runs) | Runs at least as streaky as Kobe |
|---|---|---|---|
| Longest streak | 4 | 5 | 95% |
| Average streak length | 0.77 | 0.77 | 50% |
| Share of streaks with 2+ makes | 17.3% | 18.9% | 64% |

| Previous shot | Kobe's hit rate on the next shot |
|---|---|
| Make | 36.4% (55 shots) |
| Miss | 47.9% (73 shots) |

![Hot hand simulation](images/hot_hand_simulation.png)

## Conclusion

Kobe's streaks are exactly what chance produces, and a make did not make his next shot more likely. **There is no evidence of a hot hand in this sample.**

**Limitations:** 133 shots is a small sample, and shot difficulty is not controlled for. A player who feels "hot" may take harder shots, which could hide a small real effect. Later research that adjusts for shot difficulty has found a modest hot-hand effect in much larger datasets.

## Data

Shot-by-shot results for Kobe Bryant in the five games of the 2009 NBA Finals (L.A. Lakers vs Orlando Magic): game, quarter, time, play description, and result (H = hit, M = miss). Source: OpenIntro.

## Files

- `kobe_hot_hand_probability_simulation.ipynb` – full analysis
- `data/kobe.csv` – dataset
- `images/` – charts
