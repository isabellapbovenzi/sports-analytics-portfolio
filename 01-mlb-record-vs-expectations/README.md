# Did the Cardinals' 2024 record overstate the team?

**Finding:** The 2024 St. Louis Cardinals won 83 games, about 7 more than their run totals supported. Gaps of that size have not carried over from one season to the next, so the forecast for 2025 is about 78 wins, with an 80% range of 64 to 91.

*Illustrative case study built on public data through the 2024 season. Not affiliated with the club.*

## The question

A club's ownership is setting next season's budget and roster commitments. Should it plan around last season's 83–79 record, or around what the team's scoring says about its underlying quality?

## Why it matters

The Cardinals finished above .500 in 2024 while being outscored by 47 runs. A budget built on 83 wins assumes a winning team. The scoring describes a 76-win team, on the losing side of .500. Which baseline ownership plans from changes how aggressively it should spend.

## Data

- 270 MLB team-seasons: all 30 teams, 2015 to 2024. The 60-game 2020 season is excluded.
- One row per team-season with games, wins, losses, runs scored and runs allowed.
- Source: Sean Lahman's Baseball Database (via the `Lahman` R package), redistributed under its CC BY-SA license.
- The file is included unmodified at `data/raw/mlb_pathway.csv`.

## Method

1. **Expected wins.** A Pythagorean expectation model converts runs scored and allowed into an expected win percentage. The exponent was fitted to the data (1.748) and tested against the published value of 1.83 on held-out seasons.
2. **Residuals.** Actual wins minus expected wins for every team-season, to see how unusual the Cardinals' 2024 gap was.
3. **Persistence.** Three tests of whether beating the model carries into the next season: the league-wide year-to-year correlation, the next-season results of teams that overperformed by 5 or more wins, and the Cardinals' own nine-season history.
4. **Cross-check.** A regression of wins on run differential, as a second estimate of expected wins.
5. **Forecast.** A regression of next-season win percentage on expected win percentage, with a prediction interval.
6. **Robustness.** The forecast is re-run with the published exponent, with a second prior season added, and across the plausible range of the carry-over slope.

## Key findings

![Wins above or below expectation for all 30 teams in 2024](figures/residuals_2024.png) 

- The Cardinals' scoring profile matches a 76-win team under both methods (76.2 Pythagorean, 76.5 regression). They won 83.
- The gap of +6.8 wins was the largest in MLB in 2024 and larger than about 96% of all team-seasons since 2015.
- Overperformance does not persist. The year-to-year correlation of residuals is −0.02, and the 21 teams that beat expectation by 5 or more wins won about 9.5 fewer games the following season.
- Expected record predicts the next season better than actual record does (R² of 0.37 against 0.32).
- The 2025 forecast is 77.8 wins, with roughly a one-in-three chance of matching 83.
- The exponent choice does not change the answer: 77.772 wins with the fitted value, 77.767 with 1.83.

![Cardinals actual and expected wins, 2015 to 2024, with the 2025 forecast](figures/cardinals_actual_vs_expected.png)

**Recommendation:** plan the 2025 budget around a 78-win baseline, not the 83-win record.

## Limitations

- The model sees only runs scored and allowed. It does not know about roster moves, injuries, trades or schedule strength, so the forecast assumes a typical offseason.
- Next season is hard to predict. Scoring explains about 90% of same-season wins but only about 37% of the following season's, which is why the 80% range is 27 wins wide.
- The data cannot say where the extra 2024 wins came from. Game-level data, such as the record in one-run games and bullpen performance, would be needed to test whether any of the edge is durable.
- The interval calibration check (82% of outcomes inside the 80% range) uses the same seasons the model was fitted on, so it is an optimistic test.
- The fitted exponent beat 1.83 out of sample by only about 0.02 wins per team-season.

## How to reproduce

1. Python 3.13 or later.
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the notebook: `jupyter nbconvert --to notebook --execute cardinals_analysis.ipynb`, or open it and run all cells.

The notebook reads `data/raw/mlb_pathway.csv`, prints every number cited in the memo and writes both figures to `figures/`. Nothing in the analysis is random, so the results are identical on every run.

## Files

| File | Contents |
|---|---|
| `cardinals_analysis.ipynb` | The full analysis |
| `decision_memo.pdf` | The decision memo written for ownership |
| `data/raw/mlb_pathway.csv` | Team-season data, 2015 to 2024 |
| `figures/residuals_2024.png` | League-wide wins above or below expectation, 2024 |
| `figures/cardinals_actual_vs_expected.png` | Cardinals actual and expected wins, with the 2025 forecast |
| `requirements.txt` | Package versions |

## AI use

I used Claude substantially as a coding assistant throughout the analysis.

**What Claude did.** It drafted the Python code section by section and proposed analyses (out-of-sample exponent validation, the residual persistence test, the two-season forecast model and interval calibration) from the context I gave it. It also drafted the outline of the memo. 

**How I verified it.** I ran and re-ran every cell myself. The wins + losses = games check failed on my data, and I confirmed the two flagged rows were a real tie game before adopting the wins / (wins + losses) fix. I checked metrics against hand calculations, confirmed the exponent robustness check was a real comparison by printing results to three decimals (77.772 against 77.767), and fixed bugs in Claude's code, including hardcoded inputs and errors that stopped the code from running.

**Decisions I made.** Which analyses to run. Adopting the fitted exponent after it slightly outperformed 1.83 out of sample, and testing further to confirm it. Testing whether a prior season should enter the forecast (it did not improve it, so I kept the one-season model). Choosing which results were strong enough to support the recommendation.
