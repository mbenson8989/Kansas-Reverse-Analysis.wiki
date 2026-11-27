# Statewide Totals

> **\*2026 results are unofficial** (Kansas Secretary of State election-night update of 11/08/2026; certification December 1, 2026). Kansas has official party registration; Democratic registration share is the actual SOS figure, not a stand-in. Vote shares use each race’s total votes, never ballots cast. **Treating the removed votes as injected votes is the analyst’s hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing. Treating the offset as fully injected is an upper-bound assumption. Cast vote record (CVR) access may be blocked; this analysis does not use CVRs.

One row per race. **These totals must not be added together.** They describe the same voters looked at through six races, not six independent piles of votes.

| Race | m | b | R² | 2026* before | After transfer | After subtract-only | Votes moved | Counties (I > 0) | Clamped to 0 | Statewide flip? |
|---|---:|---:|---:|---|---|---|---:|---:|---:|---|
| United States Senate | 69.2709 | 6.2765 | 0.6771 | D +5.05 (+55,585) | R -8.59 (-94,529) | R -1.90 (-19,472) | 75,057 | 102 | 3 | Yes, D → R |
| Governor | 67.6004 | 6.3014 | 0.6806 | D +0.70 (+7,644) | R -12.40 (-135,762) | R -6.26 (-64,059) | 71,703 | 101 | 4 | Yes, D → R |
| Secretary of State | 65.0917 | 3.8183 | 0.6904 | R -0.81 (-8,817) | R -10.32 (-112,083) | R -5.84 (-60,450) | 51,633 | 97 | 8 | No (stays R) |
| Attorney General | 67.5582 | 6.4993 | 0.6680 | D +1.23 (+13,456) | R -12.36 (-135,030) | R -5.97 (-60,787) | 74,243 | 103 | 2 | Yes, D → R |
| State Treasurer | 69.6773 | -0.4427 | 0.7240 | R -6.88 (-74,556) | R -9.12 (-98,750) | R -8.09 (-86,653) | 12,097 | 47 | 58 | No (stays R) |
| Commissioner of Insurance | 65.7184 | 3.6113 | 0.7150 | R -1.59 (-17,203) | R -10.13 (-109,631) | R -6.12 (-63,417) | 46,214 | 93 | 12 | No (stays R) |

Unclamped (pre-clamp) rounded statewide sums, for the record: Senate 73,166; Governor 70,449; Secretary of State 45,931; Attorney General 73,432; Treasurer −1,471; Insurance 43,595. Treasurer’s unclamped sum is negative because the offset is negative and more than half the counties sit below zero.

The [votes-removed-by-race graphic](Graphs) shows these six bars separately. Source table: [data/statewide_summary.csv](https://github.com/mbenson8989/Kansas-Reverse-Analysis/blob/main/data/statewide_summary.csv).


---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Reverse Math](Reverse-Math) · [Methodology](Methodology) · [Graphs](Graphs) · [Top Ten Counties](Top-Ten-Counties) · [Statewide Totals](Statewide-Totals)
