# Changelog

Each entry says whether a change can move a number in an existing result.

## 2026-12-11

**No numbers move** (documentation only).

- METHOD.md gains "Reading the output": which file answers which question, and every column of every output file in plain language.
- PLAN.md's description of `run.R` lists all eight output files.


**No numbers move** in a run without the new option: rerunning 2016–2026 with `--secondary` reproduces every value in `output/2016_2018_2020_2022_2024_2026/`, whose `results.csv` gains only an `incumbent` column. The new option `--incumbency` gives new numbers, written to their own folder.

- `run.R --incumbency` adds an average incumbency term to every fit (+1 Democratic incumbent, −1 Republican, 0 otherwise) and writes to `output/<years>_incumbency/`; `model_summary.csv` reports the term and its standard error.
- `candidates.csv` gains hand-edited columns `incumbent` and `incumbent_source`, filled for the D and R candidates of the 2016–2026 general elections (95 incumbents). The definition and the judgment calls, confirmed by Michael on December 11, 2026, are in PLAN.md under "Incumbency (optional)", with first results: the term is 0.062 logit (standard error 0.008) in the main fit and near zero in the candidate model.
- Tests of the incumbency coding, the formula term, and lookup columns added to an older file.
- METHOD.md's incumbency caveat describes the option.
- With `--incumbency`, designated supervisor races are net of the same incumbency term: `nonpartisan.csv` gains `incumbent` and `incumbent_source` (11 incumbent rows), and `nonpartisan_skews.csv` an `incumbent` column. Without the option their skews are unchanged (checked on the 2016–2026 run with `--secondary`).

## 2026-12-02 (documentation)

**No numbers move.** `METHOD.md` is a plain-language guide to the method, its two versions (race skews and candidate effects), when to fit one election or several, and how to read the results. PLAN.md gains "One election at a time or all together": fitting each general election 2016–2026 alone or all six together changes no race skew by more than 0.006 logit.

## 2026-12-02

**Numbers move** in the June 2026 primary: its anchor general changes from November 2024 to November 2026, so its 13 secondary race skews move by up to 0.13 logit, and its two designated supervisor races move (Traut vs. Shaw −0.10 → −0.16, Foley vs. Dixon +0.07 → +0.19). No other existing result moves: the files in `output/2016_2018_2020_2022_2024/` are not rewritten, and in the new 2016–2026 run the 2016–2024 race skews differ from them by at most 0.002 and the other secondary elections by at most 0.005.

- The November 3, 2026 general election is added (`data/2026-11-03_general.txt`, layout `tab_2022` with `Choice Name1`): 26 D-vs-R races. New outputs `output/2026/` (2026 alone) and `output/2016_2018_2020_2022_2024_2026/` (2016–2026 with `--secondary`); PLAN.md gains a "2016–2026 combined" section.
- The June 2, 2026 primary is anchored to November 2026 (99.9% of its ballots in matching precinct numbers, against 85% for November 2024).
- Candidate links confirmed: Linda Sánchez's 2026 rows to `LINDA_T_SANCHEZ`, Denis R. Bilodeau (June 2022) to `DENIS_BILODEAU`, and Don Wagner (2026, Secretary of State) as `DONALD_P_WAGNER`.
- The November 2026 supervisor runoffs, Traut vs. Shaw and Foley vs. Dixon, are designated in `nonpartisan.csv` as in their June primaries.

## 2026-11-12 (documentation)

**No numbers move.** A project `CLAUDE.md` points to `PLAN.md` as the source of background and lists how to run, test, and log changes.

## 2026-11-10 (documentation)

**No numbers move.** PLAN.md gains a "Fit flags" section stating the poor-fit and vote-split rules in full: the two regressions, the thresholds and how they were chosen, where each kind of race gets its prediction, and the limits. The comment on `fit_flag()` in `R/diagnostics.R` now matches it.

## 2026-11-10

**No numbers move** in the general-election results: `results.csv`, `candidate_effects.csv`, `model_summary.csv`, and `leave_one_contest_out.csv` for 2024, 2022–2024, and 2016–2024 are byte-for-byte identical to those of the first commit. New results are added (below).

- Code reorganized into modules under `R/` (loaded by `R/setup.R`), with paths and constants in `R/config.R` and the election registry in `R/elections.R`. The leave-one-contest-out refits run in parallel.
- Tests of the documented rules: `Rscript tests/run_tests.R` (44 tests, base R, made-up inputs). Each test was checked by breaking the code it covers.
- Data files moved to `data/` and named `<date>_<type>.<csv|txt>` after their actual format; tab-separated files now end in `.txt`.
- Eleven secondary elections (statewide primaries 2014–2026, the 2015 and 2025 State Senate special primaries, the November 2019 district election, the November 2025 statewide special) and the 2019 and 2021 supervisor vacancy elections downloaded and registered with `role = "secondary"`; layouts added for the party-split 2020 and 2024 presidential primaries.
- Second stage (`Rscript run.R --secondary`, `R/secondary.R`): race skews of secondary elections against the precinct leans of the main fit, with a shift and a slope per election. New outputs `secondary_skews.csv` and `secondary_summary.csv`.
- Candidate links confirmed by hand carry over to new rows with the same ballot name; Catherine Blakespear linked across 2022 and 2026.
- Every contested county supervisor race of 2016–2026 listed in `nonpartisan.csv`; 19 designated D and R. Designated races held in secondary elections are estimated with the second stage. `nonpartisan_skews.csv` gains `candidates`, `designated_vote_share`, `vote_split`, and `lean_source`. The skews of the three races designated before this change are unchanged.
- Every statewide proposition tested automatically as a two-choice race, with the D side chosen from the data (`R/measures.R`). New output `measure_skews.csv`.
- Fixed: elections of different layouts are combined by column name (`read_elections()`); before, combining a party-split layout with another would have misaligned columns. No earlier run combined them, so no earlier result was affected.
