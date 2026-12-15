# What are three hitters worth? A transparent run-value framework

**Finding:** On 2023 offensive value, Luis Arraez grades as Elite but borderline, while José Ramírez and Kyle Schwarber are both firmly Above-average. Schwarber is the player whose reputation and measured value diverge most: a .197 batting average, but run value in the 72nd percentile of everyday regulars.

*Illustrative case study built on public 2023 batting statistics. Not affiliated with any club or player.*

## The question

A club's lead negotiator is heading into contract talks and needs a value framework that holds up across the table. A number pulled from a public site is not enough. Every figure has to trace back to its inputs in a sentence or two, and the negotiator needs to know where the common description of a player could lead the club wrong.

## Why it matters

Agents push back on valuations. A framework the negotiator cannot explain is easy to dismiss, however sophisticated it is. A simpler one that can be walked end to end is more useful in the room, and knowing which tier assignments are firm and which are borderline tells the negotiator where there is room to give.

## Data

- 2023 batting lines for 212 MLB position players with at least 400 plate appearances, including the three players analysed.
- One row per player, with plate appearances, hits by type, walks, hit-by-pitches, sacrifices, stolen bases and caught stealing.
- The data file is not included in this repository because its redistribution terms have not been confirmed. `data/README.md` describes every column.

## Method

1. **Events.** Every plate appearance is assigned to exactly one event: single, double, triple, home run, unintentional walk, intentional walk, hit by pitch or out.
2. **Weights.** Each event is multiplied by its published run value. Because outs carry a negative weight (−0.26), the sum is runs above a league-average hitter. Stolen bases and caught stealing are added.
3. **Normalization.** Value is expressed per 600 plate appearances, about one full season, so players with different playing time can be compared. Season totals are shown alongside.
4. **Margin of error.** The standard error of each player's runs per 600 PA is calculated from the spread of his own plate-appearance outcomes and confirmed with 10,000 simulated seasons.
5. **Tiers.** Players are tiered, not ranked, because the margin of error is about ±10 runs per 600 PA. Boundaries sit at the 10th, 35th, 65th and 90th percentiles of the 212-player pool.
6. **Sensitivity.** Each tier is re-checked under fixed cutoffs, batting events only, and an alternative published weight set.

## Key findings

![Run value and tier for each player, and where each player's value comes from](figures/run_value_tiers.png)

| Player | Runs above average per 600 PA | Pool percentile | Tier |
|---|---|---|---|
| Luis Arraez | +27.9 | 92nd | Elite (borderline) |
| José Ramírez | +21.3 | 81st | Above-average (firm) |
| Kyle Schwarber | +17.3 | 72nd | Above-average (firm) |

- **Arraez is 1.3 runs above the Elite cutoff.** Under FanGraphs' 2022 weights he falls just below it (+28.2 against a cutoff of 28.9), so his tier is borderline.
- **Ramírez and Schwarber held their tiers in every check.**
- **Schwarber's reputation undersells him.** Batting average ignores walks and treats every hit alike. Home runs (46%) and walks and hit-by-pitches (28%) make up 74% of his positive run value.
- **Arraez's reputation is consistent with the data, but less separated.** He has the highest batting average in the pool, and singles make up 60% of his positive run value.
- **Ramírez shows no meaningful gap.** His batting average is in the 86th percentile and his run value in the 81st.

## Framework choices and sources

- **Weights:** Tango, T., Lichtman, M., & Dolphin, A. (2007). *The Book: Playing the Percentages in Baseball*. Potomac Books; updated for the modern run environment through the FanGraphs linear-weights framework.
- **Primary baseline:** league average, built into the weights.
- **Secondary baseline:** replacement level, 20.5 runs per 600 PA below average (Baseball Reference, ["Position Player WAR Calculations and Details"](https://www.baseball-reference.com/about/war_explained_position.shtml)).
- **Alternative weight set:** FanGraphs ["Guts!"](https://www.fangraphs.com/guts.aspx?type=cn) constants for the 2022 season.
- **Positional adjustments** (used only in the limitations): FanGraphs Library, ["Positional Adjustment"](https://library.fangraphs.com/misc/war/positional-adjustment/).

## Limitations

- All values describe one season and carry a margin of error of about ±10 runs per 600 PA.
- Arraez and Schwarber are each within about one run per 600 PA of a tier boundary, so those two assignments are the least certain.
- Defense is not measured, including the difficulty of each player's position. Published positional adjustments suggest the framework understates Ramírez and overstates Schwarber, and the positional gap between them is larger than the 4.0-run gap in their offensive value.
- Double plays are scored as ordinary outs. Adjusting for them moves each player by roughly 1 to 3 runs, which would be enough to place Arraez just below the Elite cutoff.
- Home ballpark effects were not estimated.
- The analysis describes 2023 only and does not project the future seasons a contract would cover.

## How to reproduce

1. Use Python 3.13 or later.
2. Install the dependencies: `pip install -r requirements.txt`
3. Place a batting file matching `data/README.md` at `data/raw/batting_lines.csv`.
4. Run the notebook: `jupyter nbconvert --to notebook --execute contract_value_framework.ipynb`, or open it and run all cells.

The data file is not distributed here, so the notebook is published with its outputs saved. Every number in the memo can be read directly from it. The one random step, the simulation that checks the margin of error, uses a fixed seed (5000).

## Files

| File | Contents |
|---|---|
| `contract_value_framework.ipynb` | The full analysis, with outputs |
| `decision_memo.pdf` | The decision memo written for the negotiator |
| `data/README.md` | Description of the data file and its columns |
| `figures/run_value_tiers.png` | Summary chart |
| `requirements.txt` | Package versions |

## AI use

I used Claude substantially throughout this analysis.

**What Claude did.** It suggested code for each section and assembled the final notebook from cells. It helped me organise my citations for the framework choices listed above and outline the memo.

**How I verified it.** I ran verification checks on each cell, debugged lines of code, and made sure the inputs came only from the sources I gave it and that nothing was hardcoded without a stated source. I verified all outputs for accurate calculations.

**Decisions I made.** The analytical choices were mine: the weight source, the baselines, the tiering method and the sensitivity checks.
