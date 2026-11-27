# Full Reversal Analysis

> **\*2026 results are unofficial** (Kansas Secretary of State election-night update of 11/08/2026; certification December 1, 2026). Kansas has official party registration; Democratic registration share is the actual SOS figure, not a stand-in. Vote shares use each race’s total votes, never ballots cast. **Treating the removed votes as injected votes is the analyst’s hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing. Treating the offset as fully injected is an upper-bound assumption. Cast vote record (CVR) access may be blocked; this analysis does not use CVRs.

This page is the full write-up: constants, statewide results, county flips, the historical hypothesis, methodology in brief, and verification. The work was run by the analyst.

## The Kansas constant

The locked Kansas Governor equation is

$$S = 67.6004 \times (D/100) + 6.3014$$

where **S** is the Democratic surplus (Democratic share of that race’s total votes minus the Democratic registration share, in points) and **D** is the actual Kansas SOS Democratic registration share, in points. The 6.3014 term is the locked-page **offset**. In this analysis it is the pad: each county’s estimated injection, in points, is the residual from the fitted line plus the offset, which simplifies to actual S − m × (D/100). See [Reverse Math](Reverse-Math) for the steps and the Sedgwick worked example.

## Race constants (2026\*)

| Race | Slope m | Offset b | R² | Source |
|---|---:|---:|---:|---|
| United States Senate | 69.2709 | 6.2765 | 0.6771 | Fitted on this race, rounded to four decimals |
| Governor | 67.6004 | 6.3014 | 0.6806 | Locked Governor constant |
| Secretary of State | 65.0917 | 3.8183 | 0.6904 | Fitted on this race, rounded to four decimals |
| Attorney General | 67.5582 | 6.4993 | 0.6680 | Stated Attorney General fit |
| State Treasurer | 69.6773 | -0.4427 | 0.7240 | Fitted on this race, rounded to four decimals |
| Commissioner of Insurance | 65.7184 | 3.6113 | 0.7150 | Fitted on this race, rounded to four decimals |

Governor and Attorney General injection totals reproduce the earlier residual-plus-offset reversal exactly: 71,703 and 74,243.

## Statewide results

Primary view: transfer (move estimated votes from Democrat to Republican; totals unchanged). Secondary line: subtract-only.

| Race | 2026* before | After transfer | After subtract-only | Votes moved (counties) | Statewide flip? |
|---|---|---|---|---:|---|
| United States Senate | D +5.05 (+55,585) | R -8.59 (-94,529) | R -1.90 (-19,472) | 75,057 (102) | Yes, D → R |
| Governor | D +0.70 (+7,644) | R -12.40 (-135,762) | R -6.26 (-64,059) | 71,703 (101) | Yes, D → R |
| Secretary of State | R -0.81 (-8,817) | R -10.32 (-112,083) | R -5.84 (-60,450) | 51,633 (97) | No (stays R) |
| Attorney General | D +1.23 (+13,456) | R -12.36 (-135,030) | R -5.97 (-60,787) | 74,243 (103) | Yes, D → R |
| State Treasurer | R -6.88 (-74,556) | R -9.12 (-98,750) | R -8.09 (-86,653) | 12,097 (47) | No (stays R) |
| Commissioner of Insurance | R -1.59 (-17,203) | R -10.13 (-109,631) | R -6.12 (-63,417) | 46,214 (93) | No (stays R) |

Three races flip statewide under both views: United States Senate, Governor, and Attorney General. Secretary of State, State Treasurer, and Commissioner of Insurance are already Republican in the unofficial 2026\* count and stay Republican, with a larger Republican margin after the transfer. These six injection totals must not be added together.

Unclamped (pre-clamp) rounded statewide sums, for the record: Senate 73,166; Governor 70,449; Secretary of State 45,931; Attorney General 73,432; Treasurer −1,471; Insurance 43,595.

## Counties that flip under the transfer

All listed flips are Democrat → Republican. No county flips Republican → Democrat. Douglas, Johnson, Shawnee, and Wyandotte stay Democratic in every race after the transfer.

### United States Senate

Candidates: Adam Hamilton (D) vs Roger Marshall (R). Democratic counties before 11, after 4.

| County | Before | After transfer | Votes moved |
|---|---|---|---:|
| Finney | D +2.52 (+233) | R -21.84 (-2,017) | 1,125 |
| Ford | D +1.07 (+77) | R -16.02 (-1,153) | 615 |
| Geary | D +5.51 (+372) | R -18.66 (-1,260) | 816 |
| Lyon | D +8.10 (+916) | R -12.82 (-1,450) | 1,183 |
| Riley | D +21.14 (+4,232) | R -2.48 (-496) | 2,364 |
| Sedgwick | D +7.66 (+13,997) | R -10.37 (-18,955) | 16,476 |
| Seward | D +13.47 (+564) | R -18.91 (-792) | 678 |

### Governor

Candidates: Cindy Holscher (D) vs Ty Masterson (R). Democratic counties before 9, after 4.

| County | Before | After transfer | Votes moved |
|---|---|---|---:|
| Geary | D +0.06 (+4) | R -24.69 (-1,658) | 831 |
| Lyon | D +2.55 (+286) | R -18.44 (-2,068) | 1,177 |
| Riley | D +17.42 (+3,474) | R -6.20 (-1,236) | 2,355 |
| Sedgwick | D +4.66 (+8,463) | R -13.72 (-24,923) | 16,693 |
| Seward | D +8.96 (+374) | R -23.00 (-960) | 667 |

### Secretary of State

Candidates: Jennifer Day (D) vs Pat Proctor (R). Democratic counties before 9, after 4.

| County | Before | After transfer | Votes moved |
|---|---|---|---:|
| Geary | D +1.23 (+82) | R -20.52 (-1,370) | 726 |
| Lyon | D +0.83 (+91) | R -14.03 (-1,541) | 816 |
| Riley | D +14.63 (+2,903) | R -3.47 (-689) | 1,796 |
| Sedgwick | D +2.51 (+4,509) | R -11.51 (-20,647) | 12,578 |
| Seward | D +9.61 (+400) | R -20.28 (-844) | 622 |

### Attorney General

Candidates: Chris Mann (D) vs Kris Kobach (R). Democratic counties before 10, after 4.

| County | Before | After transfer | Votes moved |
|---|---|---|---:|
| Finney | D +1.13 (+104) | R -25.81 (-2,370) | 1,237 |
| Geary | D +0.39 (+26) | R -24.69 (-1,658) | 842 |
| Lyon | D +0.70 (+78) | R -18.45 (-2,054) | 1,066 |
| Riley | D +17.90 (+3,556) | R -6.22 (-1,236) | 2,396 |
| Sedgwick | D +5.01 (+9,073) | R -13.74 (-24,865) | 16,969 |
| Seward | D +10.80 (+450) | R -23.03 (-960) | 705 |

### State Treasurer

Candidates: Juan C. Luengo (D) vs Steven Johnson (R). Democratic counties before 6, after 4.

| County | Before | After transfer | Votes moved |
|---|---|---|---:|
| Riley | D +6.32 (+1,244) | R -0.45 (-88) | 666 |
| Seward | D +5.45 (+226) | R -18.42 (-764) | 495 |

### Commissioner of Insurance

Candidates: Dinah Sykes (D) vs Daniel Hawkins (R). Democratic counties before 6, after 4.

| County | Before | After transfer | Votes moved |
|---|---|---|---:|
| Riley | D +12.15 (+2,390) | R -3.81 (-750) | 1,570 |
| Seward | D +6.21 (+258) | R -18.97 (-788) | 523 |

## Historical pattern (hypothesis)

**Hypothesis, not a finding.** The same surplus-line form can be fitted to prior cycles. A further hypothesis, sometimes described as a CD3-style saturation pattern, is that Democratic surplus in baseline high-Democratic counties flattens or falls while it grows in other counties — as if the baseline counties had little room left and any added support appeared elsewhere.

The 2022 Governor fit, recomputed here from official precinct results and November 2022 SOS registration on all 105 counties, is

$$S_{2022} = 40.1640 \times (D/100) + 11.1047$$

with R² = 0.3044 (mean absolute residual 3.49 points). That matches the previously published 2022 constants (m = 40.1640, b = 11.1047, R² = 0.3044). The 2026\* locked line is steeper and has a lower offset (m = 67.6004, b = 6.3014, R² = 0.6806). The two years do not share one line.

A full 2018 surplus-line fit was **not** computed. Party registration by county for 2018 is not among the raw files on this computer, and the Kansas SOS site returns HTTP 403 here. The 2018 Governor precinct workbook is on hand, but the Wyandotte tab is a placeholder directing the reader to contact the SOS, so even the vote file is incomplete for all 105 counties.

### Saturation test (Governor surplus, 2022 official vs 2026\*)

Baseline counties, as named for this test: Wyandotte, Douglas, Johnson, and Shawnee.

| Group | Mean surplus 2022 | Mean surplus 2026* | Change | Governor votes moved |
|---|---:|---:|---:|---:|
| Baseline four | 26.11 | 28.22 | +2.11 | 19,730 |
| Wyandotte and Douglas only | 24.87 | 29.19 | +4.31 | 0 |
| Johnson and Shawnee only | 27.34 | 27.25 | -0.09 | 19,730 |
| Other 101 counties | 16.93 | 15.29 | -1.64 | 51,973 |

| County | Dem. reg. 2022 | Dem. reg. 2026* | Surplus 2022 | Surplus 2026* | Change | Residual+pad votes (Gov.) |
|---|---:|---:|---:|---:|---:|---:|
| Wyandotte | 48.28% | 45.16% | 19.56 | 27.74 | +8.18 | 0 |
| Douglas | 45.34% | 45.45% | 30.19 | 30.63 | +0.44 | 0 |
| Johnson | 32.59% | 33.48% | 26.46 | 27.90 | +1.44 | 15,569 |
| Shawnee | 31.42% | 30.50% | 28.22 | 26.59 | -1.63 | 4,161 |

**What the data show.** The simple saturation story does not hold for Kansas Governor surplus. Mean surplus in the four baseline counties **rose** 2.11 points (26.11 to 28.22), while mean surplus in the other 101 counties **fell** 1.64 points (16.93 to 15.29). Wyandotte’s surplus rose 8.18 points; Douglas was nearly flat (+0.44); Johnson rose 1.44; Shawnee fell 1.63.

A different pattern appears in the residual-plus-offset **injection** numbers, and it is mostly a consequence of the steeper 2026\* slope. Wyandotte and Douglas — the two counties with the highest Democratic registration share — clamp to zero (raw estimates −1,195 and −48) because a large registration share implies a high fitted surplus, so even a large actual surplus can sit below the line. Johnson and Shawnee remain positive after the pad is added (15,569 and 4,161). Ninety-nine of the other 101 counties are also positive. That is not the same thing as “Democrats ran out of votes in the baseline counties.” The hypothesis, as stated, is not supported by the surplus changes. The clamp in Wyandotte and Douglas should be read as a property of the 2026\* line, not as evidence of saturation.

## Verification

Two independent passes recomputed every figure from the raw SOS files with different tools. Pass 1 vs pass 2: 13,544 checks, 0 mismatches. A further check of the tables, graphics, and report against pass 2: 6,914 checks, 0 mismatches. Governor and Attorney General injection totals reproduce the earlier residual-plus-offset reversal exactly (71,703 and 74,243). The 2022 Governor constants reproduce the published values to four decimals.

Logs and county CSVs are in the [repository](https://github.com/mbenson8989/Kansas-Reverse-Analysis).


---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Reverse Math](Reverse-Math) · [Methodology](Methodology) · [Graphs](Graphs) · [Top Ten Counties](Top-Ten-Counties) · [Statewide Totals](Statewide-Totals)
