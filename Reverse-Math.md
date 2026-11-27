# Reverse Math

> **\*2026 results are unofficial** (Kansas Secretary of State election-night update of 11/08/2026; certification December 1, 2026). Kansas has official party registration; Democratic registration share is the actual SOS figure, not a stand-in. Vote shares use each race’s total votes, never ballots cast. **Treating the removed votes as injected votes is the analyst’s hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing. Treating the offset as fully injected is an upper-bound assumption. Cast vote record (CVR) access may be blocked; this analysis does not use CVRs.

The arithmetic behind the full reversal, in one place. Every number here is from the two verified passes (see [Full Reversal Analysis](Full-Reversal-Analysis#verification)).

## The forward equation

- **D** = Democratic registered voters ÷ all registered voters × 100 (actual Kansas SOS registration, October 2026: 521,669 Democratic of 2,027,520 statewide)
- **V** = Democratic votes ÷ that race’s total votes × 100 (never ballots cast)
- **S** (surplus) = V − D, in points

## The locked Kansas line

The locked Kansas Governor constant is

$$S = 67.6004 \times (D/100) + 6.3014$$

with R² = 0.6806. Attorney General and the other statewide races use the same form, each with its own 2026\* ordinary-least-squares fit across all 105 counties, except that Governor keeps the locked constants and Attorney General keeps its previously stated fit.

| Race | Candidates | m (multiplier) | b (offset) | R² | Source | Votes moved* |
|---|---|---:|---:|---:|---|---:|
| United States Senate | Adam Hamilton (D) vs Roger Marshall (R) | 69.2709 | **6.2765** | 0.6771 | Fitted on this race, rounded to four decimals | 75,057 |
| Governor | Cindy Holscher (D) vs Ty Masterson (R) | 67.6004 | **6.3014** | 0.6806 | Locked Governor constant | 71,703 |
| Secretary of State | Jennifer Day (D) vs Pat Proctor (R) | 65.0917 | **3.8183** | 0.6904 | Fitted on this race, rounded to four decimals | 51,633 |
| Attorney General | Chris Mann (D) vs Kris Kobach (R) | 67.5582 | **6.4993** | 0.6680 | Stated Attorney General fit | 74,243 |
| State Treasurer | Juan C. Luengo (D) vs Steven Johnson (R) | 69.6773 | **-0.4427** | 0.7240 | Fitted on this race, rounded to four decimals | 12,097 |
| Commissioner of Insurance | Dinah Sykes (D) vs Daniel Hawkins (R) | 65.7184 | **3.6113** | 0.7150 | Fitted on this race, rounded to four decimals | 46,214 |

The Treasurer offset is slightly negative (−0.4427). In that race, residual plus offset is often smaller than the residual alone, and 58 counties clamp to zero.

## Residual + offset: the full reversal

1. **Line value** for a county = m × (D/100) + b.
2. **Residual** (distance from the line) = actual S − line value. Positive = above the line.
3. **Full reversal (injection points)** = residual + b. Algebraically this is actual S − m × (D/100). This takes out the distance from the line *and* that race’s offset.
4. If the result is negative, it is set to 0 (clamped). The count is also capped at the county’s Democratic votes, which did not bind in any race.
5. **Votes** = points ÷ 100 × the county’s race total, rounded half away from zero.
6. **Move** those votes from the Democrat to the Republican; the race total does not change (the transfer, or flip, view). A secondary subtract-only view removes the same votes from the Democrat and from the total.
7. **Sum** all 105 counties for the statewide total, one race at a time. Races are never added together (same voters in every race).

A county sitting exactly on the line still loses b points, because the offset is taken off as well as the residual.

## Worked example: Sedgwick County, Governor 2026\*

| Step | Value |
|---|---|
| Democratic registration share D | 90,047 ÷ 349,829 × 100 = 25.74% |
| Surplus S | 26.59 points |
| Part attributed to registration, 67.6004 × 25.74% | 17.40 points |
| Injection points = 26.59 − 17.40, or residual 2.8869 + offset 6.3014 | 9.19 points (exactly 9.1883) |
| Votes = 9.1883% × 181,679 | **16,693** |

The rounded 9.19% × 181,679 is 16,696; the 16,693 figure is the correctly rounded exact value.

Counties that come out negative are set to zero. For Governor that is Wyandotte (−1,195), Douglas (−48), Nemaha (−7), and Trego (−4).


---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Reverse Math](Reverse-Math) · [Methodology](Methodology) · [Graphs](Graphs) · [Top Ten Counties](Top-Ten-Counties) · [Statewide Totals](Statewide-Totals)
