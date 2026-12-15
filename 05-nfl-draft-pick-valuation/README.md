# Trade down, trade up or hold? Valuing draft picks with an empirical curve

**Finding:** For a club holding pick #15 with two trade offers, trading down to #26 plus a future second-round pick is worth about 12 AV more than holding, or 27% of the pick's value. Trading up to #9 costs about 25 AV. Trading down is the best option under every curve and sample tested.

*Illustrative case study built on public draft data. The scenario (the clubs, the two offers and the roster context) is fictional and was written by the course instructor. The Aviators, Continentals and Titans named here are invented clubs, not NFL teams.*

## The question

A general manager is on the clock at pick #15 with three options:

- **Hold** and take the best player available.
- **Trade down:** give #15 and receive #26 plus a 2027 second-round pick, expected to land around #55.
- **Trade up:** give #15, #79 and a 2027 fourth-round pick, and receive #9.

The club is in a contending window with a two to three year runway, an ageing quarterback coming off an injury, and a thin group of edge rushers. The GM needs a recommendation that will stand up to pushback from scouts and ownership.

## Why it matters

Most trades are priced off the traditional Jimmy Johnson chart, which values early picks far more steeply than historical outcomes support. A club that measures pick value from actual career results can see where that chart misprices an offer, and whether the other side's "fair" trade is fair.

## Data

- Career outcomes for 5,350 NFL draft picks across 21 draft classes, 2000 to 2020.
- Source: the [`nflverse/nflverse-data`](https://github.com/nflverse/nflverse-data) `draft_picks` release, which mirrors Pro-Football-Reference draft data. Downloaded on 2026-08-25.
- Value measure: Weighted Career Approximate Value (AV), a single number for a player's career that is comparable across positions.
- The data file is not included in this repository. `data/README.md` describes its columns and where to obtain it.

## Method

1. **Sample.** The curve is fitted on the 16 mature classes (2000 to 2015), whose careers are essentially complete. Players who never appeared in a game count as 0 AV.
2. **Curve.** Five functional forms are fitted and compared by leave-one-draft-class-out cross-validation. A Weibull curve is chosen.
3. **Discounting.** The 2027 picks are discounted at 35% a year, set by comparing several anchors, including the market's convention that a future pick is worth the same pick one round later.
4. **Comparison.** Each side of each offer is summed in curve value, and the surplus over holding is calculated.
5. **Break-even.** For each offer, the discount rate, future pick slot and player quality that would make it tie with holding.
6. **Sensitivity.** The comparison is re-run under every curve form and sample treatment, and across 2,000 bootstrap resamples of draft classes.

`METHODS.md` gives the full reasoning behind each choice and all the results.

## Key findings

![Five candidate pick-value curves fitted to historical draft outcomes](figures/pick_value_curves.png)

| Option | Receive (AV) | Give (AV) | Surplus vs hold |
|---|---|---|---|
| **Trade down to #26 + 2027 second-rounder** | 56.2 | 44.3 | **+12.0** |
| Hold #15 | 44.3 | 44.3 | 0.0 |
| Trade up to #9 | 49.7 | 74.8 | −25.1 |

- **Trading down wins on expected value** and is the best option in all 20 combinations of curve form and sample treatment, and in 100% of bootstrap resamples.
- **The discount rate is not what the answer rests on.** Trading down beats holding at any rate up to 262% a year.
- **The answer is most exposed to player quality.** Holding wins only if the player available at #15 is worth more than 19.1 AV above the player expected at #26, and would be gone by #26. If the #26 player is average for the slot, that requires roughly a #4-pick talent at #15.
- **Trading up loses at every discount rate.** Pick #9 is worth 14.6 AV less than #15 and #79 together, before the future fourth-rounder is counted.

![The Jimmy Johnson chart and the empirical curve, both indexed to pick #15](figures/legacy_chart_vs_curve.png)

- **The empirical curve is much flatter than the traditional chart.** On that chart's own terms, with the usual one-round markdown on a future pick, the trade-down offer is 195 points light, so there is room to ask for more.

## Limitations

- The curve is a smoothed average, not a prediction for a player. At #15 the middle half of historical outcomes runs from about 26 to 63 AV around a curve value of 44.
- Career AV counts seasons after the rookie contract, so it overstates the value a pick delivers to the team that drafted him.
- AV underrates offensive linemen and defensive backs, depends on team success, and is a poor measure of quarterback value.
- The mature sample ends with the 2015 class, so it mostly pre-dates the current passing environment.
- The bootstrap interval reflects sampling error in the curve only, not uncertainty about the players actually on the board.
- The position-specific figures rest on small samples (24 and 16 edge rushers, 9 quarterbacks) and are context, not a second estimate.
- Whether the player at #15 is special enough to justify holding is a scouting judgment the data cannot settle.

## How to reproduce

1. Use Python 3.13 or later.
2. Install the dependencies: `pip install -r requirements.txt`
3. Place the draft data at `data/raw/historical_draft_outcomes.csv`, in the layout described in `data/README.md`.
4. Run the notebook: `jupyter nbconvert --to notebook --execute draft_pick_valuation.ipynb`, or open it and run all cells. It takes under a minute.

The data file is not distributed here, so the notebook is published with its outputs saved and every reported number can be read directly from it. The bootstrap uses a fixed seed (6560), so results are identical on every run.

## Files

| File | Contents |
|---|---|
| `draft_pick_valuation.ipynb` | The full analysis, with outputs |
| `METHODS.md` | Detailed choices, sensitivity results and break-evens |
| `decision_memo.pdf` | The one-page decision memo written for the GM |
| `figures/pick_value_curves.png` | The five candidate curves |
| `figures/legacy_chart_vs_curve.png` | The traditional chart against the empirical curve |
| `outputs/results_summary.md` | Headline numbers written by the notebook |
| `data/README.md` | Data source, column notes and how to obtain the file |
| `requirements.txt` | Package versions |

## AI use

Claude was used to write the notebook code, run the curve fits and sensitivities, and draft the write-up. For the public version, it helped remove course-specific wording, reorganise the files and review the code.

I chose the Weibull form, the 35% discount rate, and the mature-class sample with never-played picks counted as zero. I verified the outputs by running the notebook in a clean kernel, comparing curve values with raw pick-window means, and recomputing the curve parameters, pick values, surpluses and break-evens myself. `METHODS.md` lists each check.
