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
