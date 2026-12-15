# Methods and detailed results

This document holds the full method, sample sizes, sensitivity results and cost framing behind the summary in `README.md`. Every number below is printed by `fourth_down_chart.ipynb` or written to `outputs/fourth_down_analysis.xlsx` when the notebook is run.

The "legacy chart" is the fictional instructor-created chart used iin the case. The settings that someone might reasonably change sit in one parameter cell in Section 1 of the notebook. Quantities that can be measured from the file (kick-distance offset, number of team-seasons, field-goal range) are computed, not typed in.

## 1. Data source and preprocessing

**Source.** `data/raw/fourth_down_pbp.csv.gz`: nflverse play-by-play for the 2022–2025 seasons, regular season and playoffs, downloaded on 2026-08-25. 155,579 rows, 1,139 games.

**Preprocessing.**

- All 155,579 rows have the modeled `wp` and `ep` fields and are used.
- Sorted by `game_id` and `play_id`, and attached the next snap of the same game to each play. The file has no kickoff or extra-point rows, so the next row after a punt or a score is the next scrimmage snap. This is how punt outcomes are measured.
- Fourth-down decisions: `down == 4` with `play_type` in run, pass, field_goal, punt (16,287 plays). Run and pass are "go". Kneel-downs are excluded. One go attempt with no outcome flag is dropped from the conversion estimate.
- Yards to go above 20 are treated as 20.
- **Neutral window:** quarters 1–3, score within 8 points, excluding the last two minutes of the second quarter. It covers 48% of all plays and 7,710 fourth downs (about 58 per team per regular season). The window is used for state values, cell weights and the cost estimate. Input rates use all game situations.

## 2. Objective

**Win probability.** Ownership asked what the old chart costs in wins. Summed over plays, differences in win probability are differences in expected wins.

One chart cannot cover every score and clock, so the values are built for the neutral window, where the score and clock are not driving the call. Late-game and end-of-half situations are overrides by design.

Expected points was rerun as a cross-check (see section 5).

**Value model.** All values are plain averages of the file's modeled `wp`:

| State | Value used | Sample |
|---|---|---|
| Our first down at a yard line | Average `wp` of first-down snaps at that yard line, in the window, with the score tied | 10,211 snaps |
| Opponent's first down | 1 minus the value above | same |
| After our touchdown | Average post-play win probability (`wp + wpa`) after real touchdowns in the window with the score tied | 866 |
| After our made field goal | Average post-play win probability (`wp + wpa`) after real made field goals in the window with the score tied | 637 |

Only tied-score snaps are used for the values. Win probability depends on the score as well as on field position, and offenses at different yard lines are ahead or behind by different amounts on average: in the window, offenses inside their own 20 lead by 0.16 points on average, while offenses elsewhere trail by 0.57. Averaging over tied snaps keeps field position from being mixed up with score. Section 5 reports a rerun with values from all snaps within 3 points.

The post-play value already reflects the kickoff that follows a score. The notebook checks this against the opponent's win probability at their next snap: after touchdowns the two averages are 0.682 and 0.680, and after made field goals 0.561 and 0.557.

**Expected value of each action.**

- Go: P(convert) × value after converting + P(fail) × value after failing. The value after converting averages over the real distribution of yards gained on converted fourth downs, including touchdowns. The value after failing averages over how far short failed attempts ended.
- Field goal: P(make) × value after a make + P(miss) × value with the opponent taking over at the spot of the kick (or their own 20).
- Punt: average value over real punt outcomes from that yard line, taken from the receiving team's next snap, so returns, touchbacks and blocks are included.

Calibration check: for real fourth downs in the window with the score tied, the modeled value of the action actually taken is within 0.85 win-probability points of what those plays produced, for all three actions (360 go attempts, 723 field goals, 1,667 punts).

## 3. Sparse states: grouping choices

| Input | Choice | Why |
|---|---|---|
| Conversion rate | One rate per distance group (1, 2, 3–4, 5–6, 7–10, 11+), pooled across the whole field and all game situations | Go attempts by field row and distance are too thin to estimate separately; pooling gives at least 234 attempts per group |
| Goal-to-go | Separate rates when the line to gain is the goal line | They are clearly lower (58% vs 70% on 4th-and-1) |
| Field goal | Make rate by kick-distance bin: under 30 yards, then 5-yard bins. A bin is used only if it has at least 30 attempts | Follows the data dictionary's suggested approach. The rule puts field goals in range through 64 yards; the 65–69 bin has 11 attempts and is not used |
| Punt | Average outcome at each yard line; estimates start at the opponent's 39, the closest yard line with at least 30 punts | Closer in, punts almost never happen |
| Chart cells | Expected values averaged over the yard lines and distances inside each cell, weighted by how often real fourth downs occurred there | Better than representing a cell by its center |

No smoothing is applied across yard lines. Each chart cell already averages over several yard lines.

**Cells that cannot occur.** Three of the legacy chart's 66 cells are masked, leaving 63. Two have more yards to go than yards to the goal line (7–10 and 11+ to go from the opponent's 1–5). The third is 1 yard to go inside our own 10: the line to gain would be so close to our own goal line that the series would have had to start behind it. The file confirms this: no play on any down falls in such a state.

**Decision rule with a cushion.** The chart changes a legacy call only if the new action beats it by at least 1.0 win-probability point. The size of the cushion is a judgment call. It is set below the error the data dictionary reports for the modeled `wp` (2–3 points per state), because the difference between two actions at the same state is more reliable than either level.

- The model prefers a different action than the legacy chart in 27 of 63 cells.
- 20 clear the cushion and are changed.
- 7 fall short and are held at the legacy call.

**Season check on the cushion.** For each of the four seasons, the conversion, field-goal and punt inputs were re-estimated from that season alone and the gain over the legacy call recomputed. Where a single season has fewer than 30 attempts in a group, that group keeps the all-season rate.

- All 20 changed cells beat the legacy call in each of the four seasons.
- Of the 7 held cells, 5 beat the legacy call in all four seasons and 2 in only two of four.

Four seasons is a small number of comparisons, and single-season inputs are noisy at the longer distances, so this is a consistency check and not a measure of statistical precision.

**Flags.** The analysis marks 13 cells as close, meaning the top two actions are within the cushion. It marks 2 cells as thin (some real fourth downs in the window, but fewer than 30: they have 7 and 11) and 1 cell as no data (2 to go inside our own 10, which has none). The next-smallest cell has 37 plays, so any cutoff from 12 to 37 flags the same two thin cells.

**How the charts show them.** Both the sideline chart and the comparison figure use the same marks:

- **Striped (13 cells).** Twelve are close cells. The thirteenth is 11+ to go at the opponent's 36–45, which clears the cushion but calls for a 54 to 63 yard field goal, so it is marked as depending on the kicker's range.
- **Outlined and labelled "coach's call" (3 cells).** The two thin cells and the no-data cell, all inside our own 10. The no-data cell is also close, but it is shown as a coach's call because having no data is the stronger reason for caution.
- **Solid (47 cells).** Everything else.

In the comparison figure only, a white dot marks the 20 cells where the rebuilt chart differs from the legacy chart.

**Cross-checks on the grouping.**

- Third-down conversion rates at the same distances (3 to 23 times the sample, depending on distance) are within 4 points of the fourth-down rates in every group. Using them flips no cells.
- Splitting 3, 4, 5 and 6 yards into separate groups flips no cells.
- Using 10-yard field-goal bins in place of 5-yard bins flips no cells.
- Within-cell agreement: 10 of 63 cells contain some yard lines that disagree with the cell's call. The three lowest are 1 to go at our own 20–29, 7–10 to go at the opponent's 36–45, and 5–6 to go at our own 40–44. All three are close cells.

On the sideline chart, 12 of the 13 close cells are striped; the thirteenth is the no-data cell, which is outlined as a coach's call along with the two thin cells. The chart also stripes 11+ to go at the opponent's 36–45. That cell clears the cushion, but the call is a 54 to 63 yard field goal, so it is marked as depending on the kicker's range.

## 4. Sample sizes behind the threshold recommendations

Conversion rates used (excluding goal-to-go), with the neutral-window and third-down rates for comparison:

| Yards to go | Rate used | Attempts | Neutral-window rate (attempts) | Third-down rate (plays) |
|---|---|---|---|---|
| 1 | 69.6% | 1,206 | 70.3% (572) | 70.3% (3,293) |
| 2 | 58.5% | 441 | 58.1% (160) | 57.8% (2,258) |
| 3–4 | 52.3% | 545 | 53.2% (171) | 50.0% (4,413) |
| 5–6 | 46.6% | 292 | 53.6% (56) | 42.8% (4,532) |
| 7–10 | 30.2% | 334 | 26.7% (30) | 31.7% (7,801) |
| 11+ | 17.1% | 234 | 66.7% (3) | 15.0% (5,147) |

Goal-to-go rates: 58.2% at 1 yard (122 attempts), 50.8% at 2 (59), 52.3% at 3–4 (65), 28.0% at 5+ (50).

Field-goal make rates (4,518 attempts):

| Kick distance | Attempts | Make rate | Used |
|---|---|---|---|
| Under 30 | 988 | 97.8% | Yes |
| 30–34 | 620 | 96.8% | Yes |
| 35–39 | 628 | 90.4% | Yes |
| 40–44 | 632 | 83.7% | Yes |
| 45–49 | 616 | 76.6% | Yes |
| 50–54 | 665 | 74.1% | Yes |
| 55–59 | 309 | 64.1% | Yes |
| 60–64 | 48 | 45.8% | Yes |
| 65–69 | 11 | 36.4% | No |
| 70+ | 1 | 0% | No |

Of the 60 kicks longer than 59 yards, 82% came in the last two minutes of a half (against 24% of all kicks), so the long end rests on few kicks that are not ordinary attempts.

The 20 changed cells. "Plays" is real fourth downs in the cell in the neutral window; "Attempts" is the go attempts behind the conversion rate used; "Gain" is in win-probability points. Every one beats the legacy call in all four single-season runs.

| Field position | To go | Legacy | Rebuilt | Plays | Attempts | Gain |
|---|---|---|---|---|---|---|
| Opp 1–5 | 2 | FG | GO | 63 | 59 | 3.4 |
| Opp 1–5 | 3–4 | FG | GO | 104 | 65 | 2.6 |
| Opp 6–15 | 2 | FG | GO | 46 | 441 | 2.7 |
| Opp 6–15 | 3–4 | FG | GO | 89 | 545 | 1.7 |
| Opp 16–25 | 2 | FG | GO | 40 | 441 | 2.1 |
| Opp 16–25 | 3–4 | FG | GO | 92 | 545 | 1.4 |
| Opp 26–35 | 2 | FG | GO | 63 | 441 | 2.2 |
| Opp 26–35 | 3–4 | FG | GO | 115 | 545 | 1.4 |
| Opp 36–45 | 1 | FG | GO | 102 | 1,206 | 3.9 |
| Opp 36–45 | 2 | FG | GO | 54 | 441 | 3.3 |
| Opp 36–45 | 3–4 | PUNT | GO | 127 | 545 | 4.7 |
| Opp 36–45 | 5–6 | PUNT | GO | 111 | 292 | 4.0 |
| Opp 36–45 | 7–10 | PUNT | FG | 197 | 334 | 2.2 |
| Opp 36–45 | 11+ | PUNT | FG | 199 | 234 | 2.3 |
| Midfield | 2 | PUNT | GO | 68 | 441 | 3.0 |
| Midfield | 3–4 | PUNT | GO | 135 | 545 | 2.4 |
| Midfield | 5–6 | PUNT | GO | 142 | 292 | 1.9 |
| Own 40–44 | 1 | PUNT | GO | 62 | 1,206 | 2.0 |
| Own 40–44 | 2 | PUNT | GO | 45 | 441 | 1.6 |
| Own 30–39 | 1 | PUNT | GO | 184 | 1,206 | 1.0 |

**Thresholds that rest on little data or thin margins.**

- **4th-and-1 from our own 30–39 (GO).** Its gain is 1.0, right at the cushion. With single-season inputs the gain stays positive every year but falls under the cushion in three of the four.
- **Goal-to-go at 2 and 3–4 yards (Opp 1–5).** The rates rest on 59 and 65 attempts.
- **Long field goals (Opp 36–45, 7+ to go).** These are 54–63 yard kicks. The 60–64 bin has 48 attempts, and most of the longest kicks in the data are end-of-half attempts.

## 5. States that depend on a modeling choice

Eleven scenarios were run, each changing one thing and recomputing the whole chart with the cushion rule. 14 of 63 cells move under at least one of them.

| Scenario | Cells that flip |
|---|---|
| Third-down conversion rates | 0 |
| Finer distance groups | 0 |
| Wider field-goal bins (10 yards) | 0 |
| Backed-up conversion rate (inside our own 20) | 0 |
| Inputs from 2022 only | 3 |
| Inputs from 2023 only | 1 |
| Inputs from 2024 only | 2 |
| Inputs from 2025 only | 3 |
| State values from snaps within 3 points (not tied only) | 2 |
| Punt net 4 yards shorter | 2 |
| Expected points as the objective | 12 |

**Changed cells that could have gone the other way.**

- **1 to go at our own 30–39 (GO).** Reverts to a punt with inputs from 2022, 2023 or 2025 alone.
- **2 to go at our own 40–44 (GO).** Reverts to a punt with 2022 inputs.
- **7+ to go at the opponent's 36–45 (FG).** Reverts to a punt under expected points.

**Held cells that lean toward going for it.** In all seven held cells the model prefers going. Five of them beat the legacy call in every season, and four of those have gains of 0.7 to 0.9 points:

- 3–4 to go at our own 40–44 (gain 0.90). Flips to GO with 2025 inputs, with values from snaps within 3 points, with a shorter punt net, or under expected points.
- 5–6 to go at the opponent's 26–35 (gain 0.73). Flips to GO with 2024 inputs or under expected points.
- 1 to go at our own 10–19 (gain 0.71). Flips to GO with 2025 inputs, with values from snaps within 3 points, with a shorter punt net, or under expected points.
- 5–6 to go at the opponent's 16–25 (gain 0.69). Flips to GO with 2022 or 2024 inputs, or under expected points.

**1 to go at our own 10–19 depends on pooling the conversion rate.** The cell has 50 real fourth downs in the window, but coaches went for it on only 2, so there is almost no direct evidence on conversion from that deep. The break-even conversion rate there is 65%. The rate pooled across the field is 69.6% (1,206 attempts), which favors going. On third-and-1 from inside their own 20, teams converted 62.5% (128 plays) against 70.6% elsewhere; scaling the fourth-down rate by the same proportion gives 61.6%, which is below the break-even. The pooled rate is kept as the input because it rests on far more attempts, but the gain is under the cushion either way, so the chart holds the legacy punt.

**Objective.** Under expected points, 12 cells differ, almost all toward going for it (1 to 6 yards to go in our own territory and 5–6 to go in field goal range). The exceptions are the two long field goals at the opponent's 36–45, which become punts. Win probability is the more conservative of the two objectives here. The expected-points cross-check values a touchdown at 7.0, which is the six points plus the extra point as the file’s expected-points model treats it. The file has no extra-point rows, so that assumption cannot be checked here.

**Tied-score values.** Using all snaps within 3 points for the state values flips 2 cells toward going and raises the cost estimate to 0.40.

**Neutral window.** Redrawing the window (within 3 points, within 14 points, first half only, through the fourth quarter until the final 5:00) changes at most 1 cell each time. The two score-margin windows change only how the cells are weighted, because state values use tied snaps in every window. The effect of score margin on the values themselves is tested by the "snaps within 3 points" rerun above.

## 6. Framing of the legacy chart's cost

**Method.** For every real fourth down a team faced in the neutral window during the four regular seasons, look up what each chart would call and take the difference in expected win probability at that exact yard line and distance. Sum over plays and divide by the 128 team-seasons. The result is in wins per season.

**Assumptions.**

- Both charts are followed exactly, by a league-average team with a league-average kicker.
- The rebuilt chart is the cushioned chart, so calls the model favors by less than 1.0 point are not counted as gains.
- Only neutral-window fourth downs count (about 58 per team-season). Outside the window both charts say to override. This makes the headline conservative.
- The legacy chart is assumed to have actually been followed. If the staff were already overriding it in obvious spots, the realized cost is smaller.

**Result.** The two charts disagree on 26% of neutral-window fourth downs. The legacy chart costs about **0.37 wins per season, with a range of 0.33 to 0.42**.

The range is the lowest and highest result across the reruns below, with the rebuilt chart held fixed. It is a range across reasonable reruns, not a statistical interval.

| Framing | Wins per season |
|---|---|
| Base case | 0.37 |
| Inputs from each single season | 0.33 to 0.42 |
| Fourth downs from each single season | 0.35 to 0.40 |
| Third-down conversion rates | 0.34 |
| Finer distance groups / wider field-goal bins / backed-up conversion rate | 0.37 / 0.38 / 0.37 |
| State values from snaps within 3 points | 0.40 |
| Punt net 4 yards shorter | 0.41 |
| Alternative quarter windows (first half only; through the fourth quarter until the final 5:00), same plays | 0.37 to 0.38 |
| Upper bound: same values applied to all game situations | 0.81 |

The upper bound is not a forecast. It applies neutral-game values to late-game and blowout situations where they do not belong.

**Where the cost comes from.** The largest single source is the opponent's 36–45 row. The legacy chart punts there on 3 or more to go and kicks on 4th-and-1 and 4th-and-2, where going for it is worth 3 to 4 win-probability points more. Six cells in that row account for about half of the total. The rebuilt chart still calls a long field goal there on 7 or more to go; that call rests on few kicks and reverts to a punt under expected points (see section 4).

**Uncertainty not captured.** The modeled `wp` behind every value carries its own error. Differences between two actions at the same state are more reliable than either level, but the cost inherits some of that error and none of the reruns measure it.

The model does not account for safeties, turnover returns on failed attempts, timeouts and clock, weather, the specific opponent, or our own personnel, so any of these can justify overriding the chart.

## 7. AI assistance and verification

**What was used.** Claude was used as a co-analyst throughout the analytical work: discussing the objective, the neutral window, grouping choices and the cost framing; drafting the notebook code and explanatory text; drafting this write-up; and building the chart. Claude helped with memo wording, organzing the files, and reviewing the code.

**How outputs were verified.**

- **Full re-execution.** The notebook was rerun from the CSV.
- **Sanity checks in the notebook (Section 9).** Nine checks on the shape of the inputs, the value model and the chart, including the calibration check against real outcomes. Passed.
- **Alternative-specification checks (notebook Sections 3a, 6 and 8).** Third-down conversion rates, finer distance groups, wider field-goal bins, the backed-up conversion rate, single-season inputs, and alternative windows, as reported in sections 3 and 5 above. These use the same file with one assumption changed at a time; they are not an independent data source.
- **Verification.**
  - 37 rows with missing `wp` corrupted the first version of the value curve. The monotonicity check failed, which exposed it, and the rows were dropped at load. During the review for publication the cause was traced: the file was being read with `#` treated as a comment marker, which cut short 37 rows whose play descriptions contain that character. None was a fourth down. The loader now reads every row; the chart, all 20 changes and the cost estimate are unchanged, and a few counts moved slightly (for example, 10,209 first-down snaps became 10,211). The monotonicity check runs on chart-row averages. Yard by yard the curve is unsmoothed and still wobbles by up to about a point, which is one reason calls within the 1.0-point cushion are marked close and left unchanged.
  - A curved field-goal model over-rated very long kicks and had the chart kicking from its own territory. Field-goal rates are now plain make rates by kick-distance bin.
  - The first version of the expected-points cross-check applied the cushion in the wrong units; it is now converted to points.
  - I recomputed the 4th-and-1 conversion rate, a field-goal bin and the punt count directly from the CSV. The field goal and punt figures matched exactly. The conversion rate differed by one play, which I traced to a 4th-and-1 run nullified by an offensive holding penalty; the notebook correctly excludes it because it has no recorded outcome.
  - I worked the field-goal expected value for 4th-and-1 at the opponent’s 40 by hand from the exported tables (make rate, value after a make, and the opponent’s value at the spot of the kick) and got 0.527, matching the notebook.
  - I traced three punts from the CSV to the next snap in the same game. In each, the receiving team’s starting yard line matched the play description, including one punt with a 13-yard return, which confirms the punt outcomes include returns.
