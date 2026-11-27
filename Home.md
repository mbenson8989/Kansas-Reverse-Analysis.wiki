# Kansas Reverse Analysis

> **\*2026 results are unofficial** (Kansas Secretary of State election-night update of 11/08/2026; certification December 1, 2026). Kansas has official party registration; Democratic registration share is the actual SOS figure, not a stand-in. Vote shares use each race’s total votes, never ballots cast. **Treating the removed votes as injected votes is the analyst’s hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing. Treating the offset as fully injected is an upper-bound assumption. Cast vote record (CVR) access may be blocked; this analysis does not use CVRs.

The full reverse-factoring reversal for Kansas’s 2026\* statewide races, all 105 counties. The locked Kansas constant is the Governor line, S = 67.6004 × (D/100) + 6.3014 (R² = 0.6806). Each of the other races uses its own 2026\* fit. The work was run by the analyst. Two independent verification passes over all 105 counties and all six races agreed with 0 mismatches.

**Bottom line (2026\*, unofficial).** Primary view: estimated votes moved from Democrat to Republican, totals unchanged. Secondary line: the same votes subtracted from the Democrat and from the total.

| Race | 2026* before | After transfer | After subtract-only | Votes moved (counties) | Statewide flip? |
|---|---|---|---|---:|---|
| United States Senate | D +5.05 (+55,585) | R -8.59 (-94,529) | R -1.90 (-19,472) | 75,057 (102) | Yes, D → R |
| Governor | D +0.70 (+7,644) | R -12.40 (-135,762) | R -6.26 (-64,059) | 71,703 (101) | Yes, D → R |
| Secretary of State | R -0.81 (-8,817) | R -10.32 (-112,083) | R -5.84 (-60,450) | 51,633 (97) | No (stays R) |
| Attorney General | D +1.23 (+13,456) | R -12.36 (-135,030) | R -5.97 (-60,787) | 74,243 (103) | Yes, D → R |
| State Treasurer | R -6.88 (-74,556) | R -9.12 (-98,750) | R -8.09 (-86,653) | 12,097 (47) | No (stays R) |
| Commissioner of Insurance | R -1.59 (-17,203) | R -10.13 (-109,631) | R -6.12 (-63,417) | 46,214 (93) | No (stays R) |

Three races flip statewide under both views: United States Senate, Governor, and Attorney General. Secretary of State, State Treasurer, and Commissioner of Insurance are already Republican in the unofficial 2026\* count and stay Republican, with a larger Republican margin after the transfer.

These six injection totals describe the same voters looked at through six races. **They must not be added together.**

## Start here

1. [Full Reversal Analysis](Full-Reversal-Analysis): the equation, statewide before and after, counties that flip, the historical hypothesis, and verification
2. [Reverse Math](Reverse-Math): the locked equation, each race’s constants, residual plus offset, and the Sedgwick worked example
3. [Methodology](Methodology): every step the analyst took
4. [Graphs](Graphs): all presentation graphics, including the Sedgwick callout
5. [Top Ten Counties](Top-Ten-Counties) · [Statewide Totals](Statewide-Totals)
6. Data and verification logs in the [repository](https://github.com/mbenson8989/Kansas-Reverse-Analysis)

## Highlighted graphic

![Sedgwick County: 16,693 votes removed in the Governor race — the largest single-county injection in Kansas.](https://raw.githubusercontent.com/mbenson8989/Kansas-Reverse-Analysis/main/graphics/KS_Sedgwick_largest_injection_callout.png)

Sedgwick’s Governor total is 16,693 votes (9.1883% × 181,679). Johnson is a close second at 15,569, or 1,124 votes behind. Together they account for 32,262 of 71,703 statewide.

**Verification:** two independent passes, 13,544 checks, 0 mismatches, plus 6,914 checks of the tables, graphics, and report against the second pass, also 0 mismatches.

**Language:** this wiki describes a measured pattern and labels the injection reading as a hypothesis. It does not claim proof.


---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Reverse Math](Reverse-Math) · [Methodology](Methodology) · [Graphs](Graphs) · [Top Ten Counties](Top-Ten-Counties) · [Statewide Totals](Statewide-Totals)
