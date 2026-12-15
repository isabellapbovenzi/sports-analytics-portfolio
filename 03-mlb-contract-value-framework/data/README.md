# Data

The analysis reads one file, `data/raw/batting_lines.csv`. It is not included in this repository because its redistribution terms have not been confirmed. The notebook runs as-is once a file with the layout below is placed at that path.

## Contents

- 2023 MLB regular season.
- 212 position players with at least 400 plate appearances, one row per player.
- For players traded during the season, counts are summed across teams and `team` lists every club (for example `MIA/MIN`).

## Columns

| Column | Meaning |
|---|---|
| `player_id` | Player identifier |
| `player_name` | Player name |
| `team` | Team code, or codes separated by `/` for traded players |
| `primary_pos` | Position where the player appeared most often (context only, not used in scoring) |
| `bats` | Batting side: L, R or B (switch) |
| `G` | Games |
| `PA` | Plate appearances |
| `AB` | At-bats |
| `H` | Hits |
| `singles`, `doubles`, `triples`, `home_runs` | Hits by type |
| `walks` | All walks, including intentional walks |
| `intentional_walks` | Intentional walks |
| `hit_by_pitch` | Times hit by a pitch |
| `sac_fly`, `sac_hit` | Sacrifice flies and sacrifice bunts |
| `strikeouts` | Strikeouts |
| `stolen_bases`, `caught_stealing` | Stolen-base attempts by outcome |
| `grounded_into_dp` | Times grounded into a double play |
| `AVG`, `OBP`, `SLG` | Batting average, on-base percentage, slugging percentage |

Season batting lines with these fields are available from public baseball statistics sources.
