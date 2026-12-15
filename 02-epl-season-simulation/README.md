# Where will Manchester United finish? A Monte Carlo season simulation

**Finding:** Starting from the Premier League table on 2 January 2019, Manchester United finish 6th in 62% of 20,000 simulated seasons. The chance of a top-four finish is about 6%, and relegation did not occur in any simulation.

*Illustrative case study built on public match data, analysed as of 2 January 2019. Not affiliated with the club.*

## The question

A club's ownership must decide how aggressively to spend in the January transfer window. That decision depends on where the club is likely to finish. The sporting director briefing them needs more than a single prediction. The brief calls for an honest probabilistic picture: how likely is a top-four finish, how likely is relegation, and how confident should anyone be in those numbers?

## Why it matters

A top-four finish brings Champions League qualification, and the value of a January signing depends heavily on whether that place is within reach. On 2 January 2019 United sat 6th, six points behind 4th place with 17 matches left. A club that overestimates its chances overspends on a target it is unlikely to hit.

## Data

- 209 Premier League matches played through 2 January 2019, with dates, teams and scores.
- The 171 fixtures remaining in the 2018–19 season, without scores.
- Source: the [`footballcsv/england`](https://github.com/footballcsv/england) repository, released under CC0 1.0 (public domain).
- Both files are included at `data/raw/`.

## Method

1. **Team strength.** Each club's goals scored and conceded per match, relative to the league average. Ratings are pulled toward average by an amount estimated from the data (empirical-Bayes shrinkage), because 20 matches is a small sample.
2. **Home advantage.** Home teams scored 53.3% of goals, so expected goals are scaled up 6.6% for home sides and down 6.6% for away sides.
3. **Match model.** Each remaining match's score is drawn from Poisson distributions of each side's expected goals.
4. **Season simulation.** All 171 remaining fixtures are simulated 20,000 times. Played results stay fixed. Clubs are ranked by points, then goal difference, then goals scored, with any remaining ties broken at random.
5. **Convergence.** The estimate is tracked as simulations accumulate and re-run under five other random seeds.
6. **Sensitivity.** Six modelling assumptions are changed one at a time, 10,000 seasons each, using the same random numbers so that differences come from the assumption and not from noise.

## Key findings

![Manchester United's finishing positions across 20,000 simulated seasons](figures/finishing_position_distribution.png)

- **Most likely finish: 6th**, in 62% of simulated seasons. About 91% of seasons end between 5th and 7th.
- **Top four: 5.8%**, about 1 chance in 17. United's median final total is 66 points, while the club finishing 4th has a median of 76.
- **Relegation: below 0.1%.** None of the 20,000 seasons ended with United in the bottom three.
- **The top-four estimate is the least certain.** Across the alternatives tested it ranges from about 3% to 25%.

![Sensitivity of the top-four probability to six modelling assumptions](figures/sensitivity_tornado.png)

- **Recent form is the assumption that matters most.** United had won their last four matches. Weighting recent results more heavily raises the top-four chance from 5.7% to 13.1% (90-day half-life) or 24.9% (45-day half-life).
- Uncertainty in the team ratings and the amount of shrinkage each move the estimate by about 3 percentage points.
- Home advantage, the overall scoring level and a correction for draw frequency barely move it.
- Simulation noise is small by comparison, about ±0.3 percentage points.

**Recommendation:** brief ownership that 6th is the most likely finish, that a top-four place is possible but unlikely, and that the top-four figure should be presented as a range, not a single number.

## Limitations

- The model sees only results up to 2 January 2019. It knows nothing about transfers, injuries or a change of manager after that date.
- Ratings come from about 20 matches per club, a small sample that includes luck. Shrinkage reduces this problem but does not remove it.
- The top-four estimate depends heavily on one judgment call: how much recent form should count. The data alone cannot settle that.

## How to reproduce

1. Python 3.13 or later.
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the notebook: `jupyter nbconvert --to notebook --execute season_simulation.ipynb`, or open it and run all cells.

The random seed is 50. Every simulation draws its random numbers from that seed, so re-running gives identical results. The full notebook runs in under a minute and writes three figures to `figures/`.

## Files

| File | Contents |
|---|---|
| `season_simulation.ipynb` | The full analysis |
| `decision_memo.pdf` | The decision memo written for the sporting director |
| `data/raw/epl_played.csv` | Matches played through 2 January 2019 |
| `data/raw/epl_remaining.csv` | The 171 remaining fixtures |
| `figures/finishing_position_distribution.png` | United's simulated finishing positions |
| `figures/sensitivity_tornado.png` | Sensitivity of the top-four probability |
| `figures/convergence.png` | Convergence of the top-four estimate |
| `requirements.txt` | Package versions |

## AI use

I used Claude substantially throughout this analysis.

**What Claude did.** It drafted the code and explanatory commentary. It helped with memo wording and tidying the notebook and chart formatting.

**How I verified it.** I ran the full notebook end to end and confirmed that all built-in checks passed: fixture integrity, goal totals, a cross-check of the fast simulation engine against a readable table-builder with 0 mismatches, and probability sums of 1. I traced each hard-coded value to the data files and reconciled the data files against their accompanying data note.

**Decisions I made.** I validated that the outputs were accurate and relevant to the question, interpreted them and wrote the recommendation. I made several bug fixes and changes to the model structure to complete it.
