# Rebuilding a fourth-down decision chart from league play-by-play data

**Finding:** A fourth-down chart rebuilt from four seasons of NFL play-by-play changes 20 of 63 situations, every one toward the more aggressive call. Followed exactly, the conservative legacy chart costs about 0.37 wins per season, roughly one extra win every three seasons.

*Illustrative case study built on public play-by-play data. The legacy chart is a fictional baseline created by the instructor to go along with the case. Not affiliated with any team.*

## The question

A football coaching staff has inherited a fourth-down chart from the previous regime. Ownership suspects it is conservative and out of date. Two audiences need an answer: the head coach needs a chart he can use on the sideline, and ownership needs a defensible estimate of what the old chart has been costing.

## Why it matters

A team faces about 58 fourth downs a season in close games through three quarters. Each call is small, but they add up, and a chart that punts or kicks when going for it is better gives away win probability a little at a time.

## Data

- NFL play-by-play for the 2022 to 2025 seasons, regular season and playoffs: 155,579 plays across 1,139 games, including 16,287 fourth-down decisions.
- Source: [`nflverse/nflverse-data`](https://github.com/nflverse/nflverse-data) play-by-play releases, licensed CC BY 4.0, downloaded on 2026-08-25.
- The file is included at `data/raw/fourth_down_pbp.csv.gz`. See `data/README.md` for details.

## Method

1. **Three inputs measured from the league.** How often teams convert at each distance, how often kicks are made at each distance, and where the opponent ends up after a punt.
2. **One objective.** Every option is valued by win probability, using the play-by-play file's modeled win probability averaged over tied-score snaps in a neutral window: quarters 1 to 3, score within 8 points, excluding the last two minutes of the half.
3. **A three-way comparison.** For each situation, the expected win probability of going for it, kicking and punting.
4. **A cushion before changing anything.** A legacy call changes only when the alternative is better by at least 1.0 win-probability point.
5. **A season-by-season check.** Inputs are re-estimated from each season alone to see whether each change holds.
6. **Sensitivity and cost.** Eleven alternative scenarios test which calls depend on a modelling choice, and the cost of the legacy chart is summed over every real fourth down in the neutral window.

`METHODS.md` gives the full method, sample sizes and results.

## Key findings

![The legacy chart and the rebuilt chart on the same grid](figures/chart_comparison.png)

- **20 of 63 situations change**, all toward going for it or kicking instead of punting. All 20 beat the legacy call in each of the four seasons tested separately.
- **The biggest gap is between the opponent's 36 and 45.** The legacy chart punts there on 3 or more to go. About half of its total cost comes from that stretch of field.
- **The legacy chart costs about 0.37 wins per season**, with a range of 0.33 to 0.42 across reruns. The two charts disagree on 26% of neutral-window fourth downs.
- **13 situations are toss-ups**, where the top two options are within the cushion. Twelve are striped on the chart and left to the coach's read.
- **Three situations inside a team's own 10 are too rare to call** and are marked as the coach's call. One of them is the thirteenth toss-up.

The one-page sideline version is at `figures/sideline_chart.pdf`.

## Limitations

- The chart is built for a one-score game in the first three quarters. Late-game and end-of-half situations are outside its scope.
- It assumes a league-average team and a league-average kicker.
- The cost estimate assumes both charts are followed exactly, and that the legacy chart was actually being followed. If the staff were already overriding it, the realised cost is smaller.
- The 0.33 to 0.42 range is a range across reasonable reruns, not a statistical interval. It does not include the error in the underlying win-probability model, so the true uncertainty is wider.
- Some calls rest on thin evidence: 4th-and-1 from a team's own 30 to 39 sits right at the cushion, the goal-to-go rates rest on 59 and 65 attempts, and the long field goals rest on few kicks, most of them end-of-half attempts.
- The model does not account for safeties, turnover returns on failed attempts, timeouts and clock, weather, the specific opponent or personnel.

## How to reproduce

1. Use Python 3.13 or later.
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the main notebook: `jupyter nbconvert --to notebook --execute fourth_down_chart.ipynb`, or open it and run all cells. It takes under a minute.
4. Optionally run `verification_checks.ipynb` afterwards. It recomputes three figures independently of the main notebook.

The notebook writes its tables to `outputs/fourth_down_analysis.xlsx` and the comparison chart to `figures/chart_comparison.png`. Nothing in the main analysis is random, so results are identical on every run.

## Files

| File | Contents |
|---|---|
| `fourth_down_chart.ipynb` | The full analysis |
| `verification_checks.ipynb` | Independent spot checks against the raw data |
| `METHODS.md` | Detailed method, sample sizes, sensitivity results and cost framing |
| `decision_memo.pdf` | The decision memo written for the head coach and ownership |
| `figures/chart_comparison.png` | Legacy and rebuilt charts side by side |
| `figures/sideline_chart.pdf` | The one-page chart for the sideline |
| `outputs/fourth_down_analysis.xlsx` | Every table exported by the notebook |
| `data/raw/fourth_down_pbp.csv.gz` | Play-by-play data |
| `data/README.md` | Data source, licence and column notes |
| `requirements.txt` | Package versions |

## AI use

Claude was used as a co-analyst throughout this analysis: discussing the objective, the neutral window, the grouping choices and the cost framing; drafting the notebook code and explanatory text; and building the chart. For the public version, it helped remove course-specific wording, reorganise the files and review the code.

I verified the outputs by re-running the notebook from the raw file, by nine sanity checks built into it, by alternative-specification checks, and by recomputing key figures by hand from the raw data. Section 7 of `METHODS.md` lists each check and what it found.
