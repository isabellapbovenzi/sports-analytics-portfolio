# Methods and detailed results

This document holds the full method, the choices made and the sensitivity results behind the summary in `README.md`. Every number below is produced by `draft_pick_valuation.ipynb`. All results follow from the `CONFIG` cell at the top of the notebook. The bootstrap uses a fixed seed (6560), so the numbers reproduce exactly.

The scenario is fictional and was written by the course instructor: a club called the Aviators holds pick #15 and has two offers, one from the Continentals (trade down) and one from the Titans (trade up). None of these is an NFL team.

## Data source and vintage

- **Source:** nflverse `nflverse-data` `draft_picks` release, which mirrors Pro-Football-Reference draft data. Downloaded 2026-08-25 (per the file header).
- **Coverage:** 5,350 picks across 21 draft classes, 2000-2020.
- **Classes used for the curve:** the 16 mature classes, 2000-2015 (4,079 picks). The 2016-2020 classes are used only as a sensitivity check.
- **Missing values:** 514 picks (9.6%) have no career AV. All of them also have no games, starts or Pro Bowls, and 87% are from rounds 5-7: they never appeared in an NFL game. They are counted as 0 AV. Dropping them instead would inflate late-pick values; the sensitivity table shows the conclusion is unchanged either way.

## Career-value proxy

**Weighted Career Approximate Value (wAV)**, mature classes only.

- It is the only value measure in the file, it is comparable across positions, and it is the measure the public draft-value literature is built on.
- It is a full-career metric, so classes still in progress understate their eventual value. Round-1 picks average 44.7 AV in mature classes against 38.9 in the partial classes. Restricting to 2000-2015 reduces that bias at the cost of five classes. It does not remove it: some 2011-2015 picks were still active in 2025.
- A first-N-years measure would fit the rookie-contract horizon better, but it needs season-level AV, which the file does not contain.
- **Limitations to keep in mind:** career AV counts seasons after the rookie contract, when the team is paying market price or the player has left, so it overstates the value a pick delivers to the drafting team. It also underrates offensive line and defensive backs, depends on team success, and is a poor measure of quarterback value. The mature sample ends in 2015, so it mostly pre-dates the current passing environment.

## Smoothing method and functional form

Five candidates were fitted to player-level data by least squares and compared with leave-one-draft-class-out cross-validation (notebook section 3):

| Form | CV RMSE, player | CV RMSE, 10-pick bins | RMSE vs pick means, top 64 |
|---|---|---|---|
| Weibull | 18.93 | 5.94 | 5.63 |
| Exponential | 18.95 | 5.92 | 5.88 |
| LOWESS (span 0.20) | 18.97 | 5.97 | 5.88 |
| Logarithmic | 18.98 | 6.14 | 6.26 |
| Power | 19.73 | 7.97 | 10.42 |

**Chosen: Weibull**, V(p) = a · exp(−λ (p−1)^k), with a = 64.23, λ = 0.0644, k = 0.665.

- It has the lowest error against individual players and against pick means in the top 64, where every pick in this decision sits, and it is the form used in the academic draft-market literature.
- Weibull, exponential and LOWESS have nearly identical cross-validation error (18.93-18.97 at the player level) and agree closely through the first two rounds.
- The curve is a smoothed average, not a prediction for a player. At #15 the middle half of historical outcomes runs from about 26 to 63 AV around a curve value of 44.

## Discount rate

**Chosen: 35% per year**, so a 2027 pick is worth V(slot) / 1.35.

The rate was set by triangulating the anchors below, which are reproduced in the last notebook cell of section 6.

| Anchor | Implied annual rate |
|---|---|
| Time value only (assumed floor for a patient or rebuilding club) | about 10% |
| Market convention ("a future pick is worth the same pick one round later"), priced on our curve: #55 vs #87 | 39% |
| Same convention on our curve: #115 vs #147 | 31% |
| Same convention on the legacy chart: #55 vs #87 | 126% |
| Window arithmetic, 3-season window (a 2027 pick plays 2 of 3 seasons) | 50% |
| Window arithmetic, 2-season window (1 of 2 seasons) | 100% |

- **Why 35%:** it sits at the market's own price for waiting a year once that price is measured in empirical units (31-39%). The Aviators are contending with a 2-3 year runway and a 34-year-old quarterback coming off an ACL tear, so a rate below the market's would be hard to justify. The cap cuts the other way: it tightens two years out, which makes a cheap 2027 rookie contract more valuable and argues for a lower rate. That does not change the result, because a lower rate only raises Offer 1's surplus (+18.6 AV at 0%).
- **Why not higher:** the legacy-chart figure mostly reflects how steep that chart is, not time preference. The window-arithmetic figures are a ceiling, because they treat seasons after the window as worthless when the player is still under contract.
- **Slot uncertainty is not part of the rate.** The curve is convex, so an uncertain slot centered on #55 is worth slightly more in expectation than a certain #55. Slot risk is handled in the sensitivity tables instead.
- The recommendation does not depend on this choice. Offer 1 beats holding at every rate up to 262% per year, and Offer 2 loses to holding at every rate.

## Expected-value comparison

Weibull curve, mature classes, r = 35%, 2027 slots at #55 and #115. Values in career AV.

| Pick | Curve value | Present value |
|---|---|---|
| #9 | 49.7 | 49.7 |
| #15 | 44.3 | 44.3 |
| #26 | 37.1 | 37.1 |
| 2027 R2 (~#55) | 25.7 | 19.1 |
| #79 | 20.0 | 20.0 |
| 2027 R4 (~#115) | 14.3 | 10.6 |

| Option | Receive | Give | Surplus vs hold | As % of #15 value |
|---|---|---|---|---|
| **Offer 1: down to #26 + 2027 R2** | 56.2 | 44.3 | **+12.0** | +27% |
| Hold #15 | 44.3 | 44.3 | 0.0 | 0% |
| Offer 2: up to #9 | 49.7 | 74.8 | −25.1 | −57% |

**Legacy chart, for reference only.** On the Jimmy Johnson chart at face value, Offer 1 is exactly even (700 + 350 = 1,050) and Offer 2 favors the Aviators by 41 points (1,350 received against 1,309 given). Both counterparties can therefore present their offers as fair. With the league's usual one-round markdown on a future pick, the 2027 second-rounder prices as #87 (155 points) and Offer 1 is 855 against 1,050: 195 points short, which is the chart value of pick #79. On the Continentals' own pricing the offer is light, so there is room to ask for an added pick before accepting. The empirical curve is much flatter than the chart: relative to #15, the chart prices #9 about 15% higher than the curve does, and prices #26, #55 and #79 at roughly 80%, 57% and 41% of their curve value.

## Break-even and sensitivity analysis

**Offer 1 (the closer option to holding):**

- **Discount rate:** ties with holding at 262% per year. Across 2,000 bootstrap resamples of draft classes, the 5th percentile of that break-even is 217%.
- **2027 slot:** ties only if the Continentals' second-rounder were worth what pick ~#163 is worth. Any second-round slot keeps Offer 1 ahead.
- **Player premium:** holding wins only if the player targeted at #15 is worth more than 19.1 AV above the player the club would take at #26, and he would be gone by #26. The 19.1 AV is the present value of the 2027 second-rounder. If the #26 player is slot-average, that is 1.27× the #15 slot average, roughly the #4 pick on the curve. This is the assumption the result is most exposed to, and it is a scouting judgment the data cannot settle.
- **Within the model**, the discount rate moves the surplus most (+10.1 to +18.6 across 0-50%), then the 2027 slot (+10.2 to +15.7 across #40-#64). Sample choice and sampling error each move it by under 3 AV, as does curve form among the four well-fitting forms. Including the poorly fitting power form widens the curve-form range to +8.6 to +13.0. None changes the sign.

**Offer 2:** #9 is worth 14.6 AV less than #15 + #79 before the 2027 fourth-rounder is counted, so no discount rate rescues it. The player taken at #9 would have to be worth 1.51× the slot average, which is above the curve value of the first overall pick.

**Robustness:** Offer 1 is the best option in all 20 combinations of curve form (5) and sample treatment (4), and in 100% of bootstrap resamples. The bootstrap interval for its surplus is +10.7 to +13.3 AV. That interval reflects sampling error in the curve only, not uncertainty about the players actually on the board.

**Hit rates (notebook section 9):** from mature-class picks within three slots of each pick, the end-state portfolios produce an expected 1.46 four-year starters under Offer 1, 1.16 under hold and 0.73 under Offer 2. The chance of at least one Pro Bowler is about the same for Offer 1 and hold (57% and 56%) and 53% for Offer 2.

**Position (small samples, read as context only):** edge rushers (DE/OLB) taken at #11-19 averaged 44 AV with 42% reaching a Pro Bowl (n = 24), against 35 AV and 12% at #22-30 (n = 16). For the club's edge need, that steeper drop narrows Offer 1's margin from +12 to about +10 AV (35 + 19.1 against 44) but does not flip it. Offensive linemen show almost no drop-off across the same range. Quarterbacks taken at #5-13 became four-year starters 44% of the time, with a median of 32 AV against a mean of 49 (n = 9). Before the 2015 class the file has no OLB code, so some 3-4 edge rushers are coded LB and are not in the edge figures.

**Quarterback (notebook section 9c):** the succession question is the strongest case for Offer 2 and the one place the curve cannot settle the argument, because AV understates quarterback value. The hit rate above, a developmental timeline that does not fit a 2-3 year window, and a price of 25 AV of surplus weigh against it. Trading up is defensible only if scouting grades the quarterback as a likely franchise starter.

## AI assistance and verification

- **What AI was used for:** Claude (Anthropic) was used to write the notebook code, run the curve fits and sensitivities, and draft this write-up. It helped with README. METHODS, and memo wording, reorganising the files and reviewing the code. I chose the Weibull form, the 35% discount rate, and the mature-class sample with never-played picks counted as zero. 
- **How outputs were verified:**
  - The notebook was executed top to bottom in a clean kernel with no errors.
  - Curve values were compared against raw pick-window means. 
  - Recomputation by me gave the same Weibull parameters (64.23, 0.0644, 0.665), all six pick values, both surpluses (+11.96 and −25.15) and every break-even (262%, slot #163, 1.27× / pick #4.0, 1.51×).
  - Legacy chart values for picks 1-115 were checked against a published copy of the chart (NBC's NFL draft trade value chart breakdown).
