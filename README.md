# Does Changing the Rules Ever Change the Winner?

**A data analysis of Formula 1 regulation eras, 1958–2026**

Every few years Formula 1 throws away its technical rulebook, officially to make racing closer. After the last three big rule changes, one team dominated anyway: Mercedes in 2014, Red Bull in 2022, and Mercedes again in 2026. This project uses 69 seasons of race data to test whether rule changes actually reshuffle the order of teams, and whether the 2026 rules changed the racing itself.

📺 **Video presentation:** https://youtu.be/DH8vIZFtHQg
📄 **Full report:** [`F1_rule_changes.html`](F1_rule_changes.html) (download and open in a browser)

![How dominant was the best team each season?](figures/01_dominance.png)

## Key findings

| Question | Finding |
|---|---|
| Does the top team change after a rule change? | Yes, usually: a new top team after **8 of 11** major rule changes (73%), against 47% of normal seasons (Fisher's exact test, one-sided p = 0.11). |
| Does a reset make the championship more balanced? | No: the top team's share of points is about as high after a reset as in other seasons. The usual pattern is a **new dominant team, not a closer fight**. |
| Where does 2026 fit? | It follows the script: the top team changed (McLaren → Mercedes), Mercedes won 12 of the first 20 races, and the team order was more shuffled than in 81% of seasons since 1959. |
| Did the 2026 rules bring more overtaking? | Yes, moderately: **+8.0 overtakes per race (+22%)** at the same circuits compared with 2022–25, with 11 of 18 circuits up (sign-flip test p = 0.03; Wilcoxon p = 0.11). |
| Is the field closer in 2026? | No: the qualifying gap from the fastest to the median team grew from **0.57% to 0.88%**. Stable rules close the gap between teams; resets open it again. |

**In one line:** changing the rules usually changes the winner, but it rarely creates a closer fight.

## Data science questions

1. **Q1.** Do major F1 regulation changes reshuffle the order of teams and make championships more balanced, or do they just hand dominance to a new team? Where does 2026 fit in this history?
2. **Q2.** Beyond who wins, did the 2026 regulations change the racing itself, with more position changes on track and a closer field, compared with 2022–2025 at the same circuits?

## Data

- **[Jolpica F1 API](https://github.com/jolpica/jolpica-f1)**, the open-source, community-maintained successor to the Ergast API. Downloaded as a CSV snapshot from [TracingInsights/RaceData](https://github.com/TracingInsights/RaceData) after the 2026 São Paulo Grand Prix (8 November 2026): race and qualifying results, lap-by-lap positions, pit stops and safety-car periods.
- **`team_lineage.csv`**, a table I built by hand that links teams that changed names (e.g. Tyrrell → BAR → Honda → Brawn → Mercedes), so a team can be followed across seasons.

The snapshot covers 1,102 Grands Prix over 69 seasons, plus about 212,000 car-laps of position data for 2018–2026. The 2026 season includes 20 of 23 races.

## Methods

- **One points system for every era.** Every race since 1958 is re-scored with today's 25-18-15-12-10-8-6-4-2-1 system, so a team's share of points means the same in 1962 as in 2026.
- **Competitive balance per season:**
  - the top team's share of points and of wins
  - the Herfindahl–Hirschman index (HHI) of points
  - whether the top team changed from the previous season
  - a *reshuffle index*: 1 − Spearman rank correlation between this season's and last season's team order
- **11 major rule changes** (1961, 1966, 1983, 1989, 1995, 1998, 2009, 2014, 2017, 2022, 2026) compared with normal seasons using **permutation tests** and **Fisher's exact test**, with a sensitivity check on the list of rule changes.
- **Overtakes estimated from lap data:** the number of pairs of cars whose order flips between consecutive laps, excluding lap 1, pit-stop laps and safety-car / VSC laps.
- **Same-circuit comparison** of 2026 against the 2022–25 average, tested with a sign-flip permutation test, a Wilcoxon signed-rank test and a regression with circuit fixed effects.
- **Field spread** from each team's best Q1 qualifying lap.

## Repository structure

```
├── F1_rule_changes.Rmd     # the full analysis (R Markdown)
├── F1_rule_changes.html    # the knitted report
├── data/                   # CSV snapshot + team_lineage.csv
├── figures/                # key charts as PNG
└── README.md
```

## How to reproduce

1. Clone the repository and open `F1_rule_changes.Rmd` in RStudio.
2. Click **Knit**. Missing packages are installed automatically, and the report reads everything from `data/`, so no internet connection is needed for the analysis.
3. To re-export the charts in `figures/`, knit with the parameter `save_figures: true`.

Built with R 4.6 and dplyr, tidyr, readr, stringr, purrr, forcats, ggplot2, scales, ggrepel, patchwork, knitr and kableExtra.

## More charts

| Overtakes in 2026 vs the same circuit in 2022–25 | Gap between teams in qualifying |
|---|---|
| ![Paired circuits](figures/07_paired.png) | ![Field spread](figures/08_spread.png) |

## Limitations

- Only 11 major rule changes, so statistical power is low: the results are evidence, not proof.
- Which rule changes count as "major" is a judgement call (see the sensitivity check in the report).
- The overtake count misses passes undone within the same lap, and wet races are not separated.
- 2026 is incomplete (20 of 23 races) and its calendar differs from earlier years.

## References

- Mastromarco, C., & Runkel, M. (2009). Rule changes and competitive balance in Formula One motor racing. *Applied Economics, 41*(23), 3003–3014. https://doi.org/10.1080/00036840701349182
- Bell, A., Smith, J., Sabel, C. E., & Jones, K. (2016). Formula for success: Multilevel modelling of Formula One driver and constructor performance, 1950–2014. *Journal of Quantitative Analysis in Sports, 12*(2), 99–112. https://doi.org/10.1515/jqas-2015-0050

## Acknowledgements

- Course project for **COMP2501** at the University of Hong Kong.
- Data from the [Jolpica F1](https://github.com/jolpica/jolpica-f1) project and the [TracingInsights/RaceData](https://github.com/TracingInsights/RaceData) CSV mirror. The data belongs to its sources; please credit them if you reuse it.
- Developed with help from Claude (Anthropic) for coding, writing and video editing.