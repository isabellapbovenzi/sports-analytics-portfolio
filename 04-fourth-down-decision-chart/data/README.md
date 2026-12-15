# Data

## Source and licence

`raw/fourth_down_pbp.csv.gz` is an extract of NFL play-by-play data from the [`nflverse/nflverse-data`](https://github.com/nflverse/nflverse-data) play-by-play releases, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

- Seasons: 2022, 2023, 2024 and 2025, regular season and playoffs.
- Downloaded on 2026-08-25.
- 155,579 rows and 48 columns. One row per offensive play with expected-points and win-probability values. There are no kickoff or extra-point rows.

## Changes from the source

- The extract keeps a subset of the nflverse columns and plays, as prepared for a graduate sports analytics course.
- For this repository the file was compressed with gzip and five descriptive comment lines at the top were removed. The header row and all data rows are unchanged.

## Columns used by the analysis

| Column | Meaning |
|---|---|
| `season`, `week`, `game_id`, `play_id` | Identifiers. Weeks above 18 are playoff games |
| `posteam`, `defteam` | Team with the ball and team defending |
| `qtr`, `quarter_seconds_remaining`, `game_seconds_remaining` | Clock |
| `down`, `ydstogo` | Down and yards to go |
| `yardline_100` | Yards from the end zone the offense is attacking (1 to 99) |
| `score_differential` | Offense's score minus the defense's score before the play |
| `play_type` | `run`, `pass`, `field_goal`, `punt` and others |
| `desc` | Text description of the play |
| `yards_gained` | Yards gained on the play |
| `fourth_down_converted`, `fourth_down_failed` | Outcome flags for fourth-down attempts |
| `field_goal_attempt`, `field_goal_result`, `kick_distance` | Field-goal attempts and results |
| `punt_attempt` | Punt flag |
| `touchdown`, `return_touchdown`, `interception`, `fumble_lost` | Scoring and turnover flags |
| `ep`, `epa` | Expected points before the play and the change on the play (nflverse model) |
| `wp`, `wpa` | Win probability before the play and the change on the play (nflverse model) |

The remaining columns are not used.
