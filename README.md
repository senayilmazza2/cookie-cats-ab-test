# Cookie Cats A/B test: gate at level 30 or 40?

**Question:** Cookie Cats is a mobile puzzle game. At a "gate", players must wait or pay to continue. Should the first gate stay at level 30 or move to level 40?

**Decision:** Keep it at level 30. Day-7 retention was 19.02% with the gate at 30 and 18.20% at 40. That is about 8,200 more returning players for every 1 million new players.

![Retention by gate position, and the difference with 95% confidence intervals](cookie_cats_chart.png)

| Metric | Gate 30 | Gate 40 | Difference (points) | 95% interval | p-value |
| --- | --- | --- | --- | --- | --- |
| Day-1 retention | 44.82% | 44.23% | 0.59 | -0.06 to 1.24 | 0.0739 |
| Day-7 retention | 19.02% | 18.20% | 0.82 | 0.31 to 1.33 | 0.0016 |

**Caution:** The two groups are less equal in size than a fair split would usually give (p = 0.009). I would check how players were assigned before relying on the result.

## Files

- [One-page decision memo](Cookie_Cats_AB_Test_Sena_Yilmaz.pdf)
- [Notebook with the full analysis](cookie_cats_ab_test.ipynb)

## Run it yourself

1. Download `cookie_cats.csv` from [Kaggle](https://www.kaggle.com/yufengsui/mobile-games-ab-testing).
2. Put it in the same folder as the notebook.
3. Run all cells. You need Python with pandas and matplotlib.
