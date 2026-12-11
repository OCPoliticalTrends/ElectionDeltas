# Who Ran Ahead of Their Party: How the Skew Model Works

This guide explains, without the statistics, what the Orange County skew model measures, how to read its numbers, which of its two versions answers which question, and what the numbers do not say. The technical record (data, code, and every run) is in `PLAN.md`.

## The question

In a partisan race, most of a candidate's vote comes from the party label. A Democrat in a Democratic precinct does well; a Republican in a Republican precinct does well. The interesting part is what is left over: did this candidate do better or worse than a typical candidate of the party would have done, on the same ballot, in the same precincts?

The model answers that question for every race in Orange County's November general elections from 2016 to 2026 that pits one Democrat against one Republican.

## How it works, in plain terms

The method is a **mixed-effects logistic regression** (a standard model for shares of a vote, fitted with the R package `glmmTMB`). Its equation says that the Democratic share of the two-party vote in a precinct, in one race, is built from four parts:

> Democratic share (on the log-odds scale) = **election baseline** + **precinct lean** + **Democratic candidate's effect** − **Republican candidate's effect**

In words:

1. **Election baseline.** How Democratic the county voted that year. A wave year such as 2018 lifts every Democrat; the baseline absorbs that, so a wave does not show up as candidate strength.
2. **Precinct lean.** How Democratic each precinct is. The model learns it from all the D-vs-R races on that precinct's ballot that year: a precinct that votes 70% Democratic for Governor, Controller, and Congress is a 70% Democratic precinct.
3. **Candidate effects.** Whatever the baseline and the lean do not explain. If a Democrat wins 58% in precincts where the party's other candidates average 55%, that gap is the race's skew.

Every candidate is judged against the precincts where they were on the ballot. A congressional candidate is compared with how those same precincts voted in the statewide races, not with the county as a whole.

## Reading a skew

The main output is the **race skew**: how far the Democrat ran ahead of the Republican, compared with what the precincts' partisanship predicts.

- **Positive** means the Democrat ran ahead of the party baseline relative to the Republican; **negative** means the Republican did.
- Each skew is reported on the model's log-odds scale and in **percentage points** of the two-party vote. Near a 50-50 race, 0.1 on the log-odds scale is about 2.5 points.
- Each skew is relative to **the average D-vs-R race of the same year**, not to zero in some absolute sense. A skew of zero means the race went exactly as partisanship and that year's average race predict.

**Examples** (2026 general election, fitted alone, December 2, 2026):

| Race | Skew (points) | Reading |
|---|---|---|
| Congressional District 49: Mike Levin (D) vs. Armen Kurdian (R) | +2.7 | Levin ran 2.7 points ahead of what his precincts' partisanship predicts, relative to Kurdian. |
| Governor: Xavier Becerra (D) vs. Steve Hilton (R) | −0.6 | Close to the average race; Hilton slightly ahead. |
| Assembly District 70: Paula Swift (D) vs. Tri Ta (R) | −4.0 | Ta ran 4.0 points ahead of partisanship relative to Swift, the largest Republican edge of 2026. |

The model also checks itself. For every race, it re-estimates the precinct leans with that race left out and asks how well they predict it. In 2026, the leans predicted 93–99.6% of the precinct-to-precinct variation in every race (same run). A race that partisanship predicts poorly is marked with a **fit flag**; its skew is an average over a pattern that the party lens does not describe well.

## Two versions of the model

The model comes in two versions, and they answer different questions.

### Race skews: one number per race

The **contest model** gives every race its own skew. A candidate who ran three times has three skews, one per race. Use it to see:

- which races in a given year ran furthest ahead of or behind partisanship;
- how a candidate's showing changed from race to race.

### Candidate effects: one number per person

The **candidate model** gives each person a single effect, the same in every race they ran. It describes a candidate's typical strength across their career in this data, for example whether Lou Correa tends to run ahead of other Orange County Democrats. Use it to rank or define candidates.

## One election at a time or all together

The data can be fitted one election at a time or all elections together. For race skews it makes no practical difference. Fitting each general election 2016–2026 alone and all six together (December 2, 2026), the 126 race skews differ by at most 0.2 percentage points, far less than their uncertainty, and the ranking of races within each year is unchanged. Each election keeps its own baseline, its own precinct leans, and its own spread of skews, so the elections share almost nothing in the fit.

Race skews can therefore be presented as fitted one election at a time, which is easier to explain.

Candidate effects are different: they exist only when several elections are fitted together. Within one race, the data show only the gap between the two candidates, not how much of it belongs to each. A candidate who runs again against a different opponent is what separates the two. With one election, the model has no such links and simply splits each race's skew evenly between its two candidates.

## Which to use

| Question | Use |
|---|---|
| Which 2026 races ran furthest ahead of or behind partisanship? | Race skews, from 2026 fitted alone |
| How did one candidate's showing change from race to race? | That candidate's race skews, year by year |
| Is this candidate stronger than other candidates of the same party? | Candidate effects, from all elections fitted together |
| Does a candidate's strength follow them from race to race, or is it mostly about the race? | Both; see "Persistence" below |

## What the numbers do not say

1. **A race skew belongs to both candidates.** A positive skew can mean a strong Democrat, a weak Republican, or both. A candidate's skew going up from one race to the next may reflect a weaker opponent, not a stronger candidate.
2. **Skews are relative to the year.** Each year's skews are measured against that year's average race. A candidate's skew can move between years because the other races that year were stronger or weaker.
3. **Candidate effects compare like with like.** A candidate effect can be compared with other candidates of the same party who are connected through shared opponents. The split of a race between the Democrat and the Republican comes from an assumption of the model, not from the data, so a Democrat's effect should not be set against a Republican's.
4. **Incumbency is mixed in.** Most repeat candidates are incumbents, so a candidate's effect combines the person with the advantage of holding the office. An optional version of the model adds an average incumbency advantage, worth about 1.5 percentage points in Orange County (2016–2026 run, December 11, 2026). With it, a race skew means "beyond the usual edge of an incumbent". It does not separate a candidate's own strength from the office, because most repeat candidates held the office in every race observed.
5. **Orange County only.** Many districts extend into neighboring counties. The skews describe each candidate's performance in the Orange County part of the district.
6. **District lines change.** Redistricting in 2022, and the new congressional districts of 2026, change which precincts a candidate faces. Measuring each race against its own precincts' partisanship corrects for much of this, but the Orange County part of a district can shift.
7. **Uncertainty.** Each skew has a standard error, typically 0.3–1.2 percentage points depending on the year (2016–2026 runs, December 2, 2026). Differences smaller than that are not meaningful.

## Persistence: is strength a trait of the candidate?

The two versions can be compared. On 2016–2024 (run of November 9, 2026), the contest model fits the data better than the candidate model, which suggests that only part of a candidate's over- or underperformance carries from one race to the next; the rest belongs to the particular race. A planned extension measures both at once: a lasting effect for each candidate, plus a race-specific part for each race, and how much of the total each accounts for.

## Nonpartisan races and ballot measures

The same method can be applied to races without party labels, such as county supervisor, once one candidate is designated the Democratic-aligned side and one the Republican-aligned side, and to statewide propositions, where the Democratic-aligned side is the choice that does better in Democratic precincts. These races follow partisanship less closely than partisan races, so their fit flags fire often, and races with more than two serious candidates are marked separately because the extra candidates take votes from one side. `PLAN.md` describes both.

## Reading the output

Each run writes its results to a folder under `output/` named for the general elections it pooled: `output/2026/` holds the 2026 general fitted alone, and `output/2016_2018_2020_2022_2024_2026/` holds all six fitted together. A folder ending in `_incumbency` holds the version with the incumbency term (see "What the numbers do not say"). Each run replaces the files in its folder. All files are comma-separated tables that open in a spreadsheet.

### Where to look

| Question | File | Find the row by |
|---|---|---|
| Did a candidate run ahead of partisanship in a partisan November race? | `results.csv` | `election` and `contest`, or a candidate's name |
| How strong is a candidate across all the races they ran in? | `candidate_effects.csv` | `name` |
| How did a partisan primary or special election go? | `secondary_skews.csv` | `election` and `contest` |
| How did a county supervisor race go? | `nonpartisan_skews.csv` | `election` and `contest` |
| How did a statewide proposition break, beyond partisanship? | `measure_skews.csv` | `election` and `contest` |
| How well does partisanship explain a race at all? | `leave_one_contest_out.csv`, or the fit columns of the files above | `contest` |
| Did the model run cleanly, and how large is the incumbency edge? | `model_summary.csv` | `model` and `term` |

`secondary_skews.csv` and `secondary_summary.csv` are written only by runs that include the primaries and special elections. Supervisor races and propositions on a primary or special election ballot appear in `nonpartisan_skews.csv` and `measure_skews.csv` only in those runs.

### Columns shared by several files

- **`election`**, **`contest`**: the election date and the office as printed on the ballot. **`contest_id`** (and `contest_key` in `leave_one_contest_out.csv`) is the county's number for the contest.
- A column ending in **`_se`** (`slope_se`, `dem_effect_se`, `rep_effect_se`, `shift_se`) is the standard error of the column it extends.
- **`race_skew`**: the race skew on the log-odds scale. Positive means the Democratic (or Democratic-aligned) side ran ahead of the precincts' partisan lean; negative means the Republican side did.
- **`race_skew_se`**: the standard error of the skew. A skew smaller than about twice its standard error is not clearly different from zero.
- **`race_skew_pts`**: the skew in percentage points of the two-way vote, at the race's actual vote share. This is the column to quote.
- **`dem_share`**: the Democratic side's share of the two-way vote (the two named candidates only).
- **`precincts`** and **`two_party_votes`**: how many precincts and votes the race covers.
- **`slope`** and **`R2_shift`**: how closely the race follows partisanship. A slope near 1 means Democratic precincts and Republican precincts swung alike; a slope well below 1 means the race was less partisan than the precincts' lean. `R2_shift` is the share of the precinct-to-precinct variation that the partisan lean plus the race's skew explains (1 is perfect). `R2_slope` is the same with the slope free.
- **`fit_flag`**: `poor partisan fit` when `R2_shift` is below 0.75 or the slope is outside 0.75–1.33. The skew of a flagged race is an average over a pattern that the party lens does not describe well.
- **`lean_source`**: which precinct leans the race was measured against. `main fit` is the general election itself; `second stage` is a primary or special election, with the leans adjusted for that electorate; `anchor lean` is a primary or special election with no partisan race to adjust from, measured against the general's leans unadjusted, so its skew also includes the difference in who turned out.
- **`incumbent`**: `DEM` or `REP` when that side's candidate held the office, blank otherwise.

### `results.csv`: one row per partisan race in the general elections

- **`dem_candidate`**, **`rep_candidate`**: the two candidates.
- **`dem_effect`**, **`rep_effect`** (with `_se`): each candidate's own strength from the candidate model, on the log-odds scale, positive when the candidate ran ahead of their party's baseline. Read these with `candidate_effects.csv`.
- **`dem_contests`**, **`rep_contests`**: how many races each candidate's effect rests on. An effect resting on one race is that race's skew split between the two candidates, not a measure of the person.
- **`component`**: the group of candidates linked by having run against one another (see `candidate_effects.csv`).
- **`loco_slope`**, **`loco_R2`**: the slope and `R2_shift` of the leave-one-out check for this race, which drive `fit_flag`.

### `candidate_effects.csv`: one row per candidate

- **`effect`** and **`effect_se`**: the candidate's strength, on the log-odds scale. It compares the candidate only with others of the same party in the same component; it is not comparable across parties or components.
- **`n_contests`**, **`n_opponents`**: how many races and distinct opponents the effect rests on.
- **`component`**, **`component_size`**: the group of candidates linked by having run against one another, and its size.
- **`party`**: `DEM` or `REP`.
- **`person_id`**: the identifier that joins one person's races across elections and name spellings.

### `secondary_skews.csv` and `secondary_summary.csv`: primaries and special elections

`secondary_skews.csv` has one row per partisan race in a primary or special election, with the shared columns above. `type` is the kind of election, `anchor` the general election whose precinct leans it is measured against, and `general_race_skew` the skew of the same two candidates in that November, where they met again.

`secondary_summary.csv` has one row per primary or special election: `shift` and `slope` describe how that electorate differed from the general election's, `precincts_with_lean` and `vote_share_with_lean` the number of its precincts, and the share of its votes, that the general election also had, and `skew_sd` the typical size of a race skew in that election.

### `nonpartisan_skews.csv`: county supervisor races

The shared columns, plus the two designated candidates (`dem_candidate`, `rep_candidate`) and three columns about the field: `candidates` is the number of candidates on the ballot, `designated_vote_share` the share of all votes the two designated candidates won, and `vote_split` is `vote-split` when that share is below 90%. Skews of vote-split races include the effect of the other candidates and should not be compared with head-to-head races. `precincts_without_lean` counts precincts with no partisan lean (absent from the general election's partisan races); they are left out.

### `measure_skews.csv`: statewide propositions

The shared columns, plus `d_side`, the choice (Yes or No) that does better in Democratic precincts, and `yes_share`, the Yes share of the vote. A positive skew means `d_side` ran ahead of the precincts' partisan lean.

### `leave_one_contest_out.csv`: the self-check, in detail

One row per partisan race of the general elections: `shift` and `slope` from predicting the race with precinct leans estimated without it, `R2_shift` and `R2_slope` as above, `sd_between` the spread of the race across precincts, and `sd_resid_shift` and `sd_resid_slope` the spread left unexplained.

### `model_summary.csv`: diagnostics

One row per model and term, in three columns: `model`, `term`, and `value`. The model whose skews the other files report is `contest_olre_by_election`; the others (`contest_olre`, `contest_bb`, `cand_olre`, `cand_bb`) are variants kept as checks, and `cand_olre` supplies the candidate effects. Useful terms:

- **`converged`**: 1 when the fit finished properly. A 0 means the numbers from that model should not be used.
- **`AIC`**: a measure of fit for comparing models fitted to the same data; lower is better.
- **`intercept election <date>`**: the average race of that year, on the log-odds scale.
- **`sd contest_key ...`**: the typical size of a race skew; **`sd prec_key`**: the typical spread of precinct leans.
- **`incumbency`** and **`incumbency se`**: the average incumbent edge on the log-odds scale, in runs with the incumbency term.
