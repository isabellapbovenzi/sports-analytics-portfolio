# Data

The analysis reads one file, `data/raw/historical_draft_outcomes.csv`. It is not included in this repository because it mirrors Pro-Football-Reference data and its redistribution terms have not been confirmed. The notebook runs as-is once a file with the layout below is placed at that path.

## Source

- The [`nflverse/nflverse-data`](https://github.com/nflverse/nflverse-data) `draft_picks` release, which mirrors Pro-Football-Reference draft data.
- Downloaded on 2026-08-25.
- 5,350 picks across 21 draft classes, 2000 to 2020. One row per drafted player.

Career totals keep changing for players who are still active, so a file downloaded later will differ slightly for the more recent classes. The analysis fits its curve on the 2000 to 2015 classes, where careers are essentially complete.

## Layout

The file may begin with comment lines starting with `#`. The notebook skips them and reads the data from the first line that does not.

| Column | Meaning |
|---|---|
| `season` | Draft year |
| `round` | Draft round |
| `pick` | Overall pick number (1 is the first pick) |
| `team` | Drafting team |
| `player_name` | Drafted player |
| `position` | Primary position, in Pro-Football-Reference's simplified categories |
| `college` | College attended |
| `career_seasons_started` | Seasons in which the player was a primary starter |
| `weighted_career_av` | Pro-Football-Reference Weighted Career Approximate Value. Blank for players who never appeared in a game |
| `career_games` | Games played |
| `career_probowls` | Pro Bowl selections |
| `career_allpro_selections` | First-team All-Pro selections |
| `last_season_played` | Final season, for players whose careers have ended |
| `career_maturity` | `mature` for the 2000 to 2015 classes, `partial` for 2016 to 2020 |

## About Weighted Career AV

Approximate Value is Pro-Football-Reference's single-number rating of a player-season, designed to be comparable across positions. Weighted Career AV sums a player's seasons with more weight on his best ones. It is the standard public measure of career value and the one most draft-value research is built on.
