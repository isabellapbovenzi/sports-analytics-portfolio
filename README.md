# Sports Analytics Portfolio 
Five decision-focused analyses in Python, built from work in DATA 6560, Sports Analytics. 

## Individual 
Isabella Bovenzi
MBA, AI and Analytics, Fairfield University, expected May 2027

## Portfolio Description
Each piece starts from a question a decision-maker in sport would ask. Each one answers that question with a recommendation, says how certain the answer is, and tests which assumptions the answer depends on.

Every folder contains: a notebook with the full analysis, a decision memo written for the stakeholder(s), and a README covering the question, the data, the method, key findings, the limitations, and how to reproduce the work.

Tools: Python with pandas, NumPy, SciPy, statsmodels and Matplotlib, in Jupyter notebooks.

The scenarios. These are illustrative case studies built on public data. The clients and scenarios are fictional, and none of the work is affiliated with any club, team or player.

About the data. Three pieces include their data, credited to its source. Two describe their data without redistributing it, and their notebooks are published with outputs saved.

About AI use. I used Claude as a coding and drafting assistant. Each folder's README states what it was used for. 

## Selected Showcased Items

### Item 1: Did the Cardinals' 2024 record overstate the team?
01-mlb-record-vs-expectation

Question: Should an ownership group plan next season around an 83-win record, or around what the team's scoring says about its quality?
Method: A Pythagorean expectation model fitted to 270 team-seasons, tests of whether overperformance carries into the next season, and a regression forecast with a prediction interval.
Finding: The 2024 Cardinals won about 7 more games than their run totals supported. Gaps like that have not persisted, so the 2025 forecast is about 78 wins, with an 80% range of 64 to 91.

Wins above or below expectation for all 30 MLB teams in 2024

### Item 2: Where will Manchester United finish?
02-epl-season-simulation

Question: Halfway through the 2018–19 season, how likely is a top-four finish, and how confident should a club be in that number before the January transfer window?
Method: 20,000 Monte Carlo simulations of the 171 remaining fixtures, using team ratings shrunk toward the league average and a Poisson goals model, with convergence checks and a six-assumption sensitivity analysis.
Finding: United finish 6th in 62% of simulated seasons. The chance of a top-four finish is about 6%, but it ranges from 3% to 25% depending on how much weight recent form is given.

### Item 3: What are three hitters worth?
03-mlb-contract-value-framework

Question: How can a negotiator value hitters in a way that can be defended line by line, and where does a player's reputation differ from his measured value?
Method: Published linear weights applied to every plate appearance, a margin of error for each player, and tiers drawn from a pool of 212 regulars, re-checked under alternative cutoffs and weights.
Finding: On 2023 offense, Luis Arraez grades as Elite but borderline, while José Ramírez and Kyle Schwarber are firmly Above-average. Schwarber's .197 batting average hides run value in the 72nd percentile.

Run value and tier for three hitters, and where each player's value comes from

### Item 4: Rebuilding a fourth-down decision chart
04-fourth-down-decision-chart

Question: What should a fourth-down chart built from current league data say, and what has a conservative inherited chart been costing in wins?
Method: Four seasons of NFL play-by-play, a three-way comparison of going for it, kicking and punting by expected win probability, a cushion before changing any call, and eleven sensitivity scenarios.
Finding: The rebuilt chart changes 20 of 63 situations, all toward the more aggressive call. The legacy chart costs about 0.37 wins per season.

The legacy fourth-down chart and the rebuilt chart on the same grid

### Item 5: Trade down, trade up, or hold?
05-nfl-draft-pick-valuation

Question: A club holds pick #15 with offers to trade down or trade up. Which option has the highest expected value?
Method: A pick-value curve fitted to 16 draft classes and chosen by cross-validation, discounted future picks, break-even analysis and 2,000 bootstrap resamples.
Finding: Trading down is worth about 12 AV more than holding, 27% of the pick's value, and stays the best option under every curve and sample tested.

Five candidate pick-value curves fitted to historical NFL draft outcomes

## How to reproduce
Each folder is self-contained. Install the packages listed in that folder's requirements.txt and run its notebook from inside the folder. The folder's README gives the exact steps and says whether its data file is included.
