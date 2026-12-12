# Demo task: precise summary

The demo that this Skill's quick start runs, and the smoke check for the whole loop. The Benchmark
is the `precise-summary` set every RSI toolkit in this family ships; its definition is inline
below, so this Skill needs no other plugin installed. Every text in it is fixed: write it exactly
as given, never generate it.

## Setup

| Item | Value |
| --- | --- |
| Benchmark | `precise-summary`: the six cases defined below, `runs = 1` |
| Target | `create: summary_writer`; when that id is taken, the next free one of `summary_writer_2`, `summary_writer_3`, … (an existing writer may hold an earlier run's package) |
| H_0 package | `strategy.md` (solve the task directly from the statement, one short paragraph), `examples.md` (`entries: []`), `checklist.md` (`checks: []`) |
| Parameters | 2 generations, parent selection `score_child_prop` (weighted random, §C.2), children per parent 1 |
| Budget | (1 + 2) × 6 × 1 = 18 Target executions and 2 Modifier calls |

If `PROJECT_DIR/agents/default_agent/app/data/benchmark/precise-summary/` exists, reuse it
unchanged when it is published and its case ids and statements match this file, and say so;
otherwise stop and ask. Name the Target you used in the report.

## Write the Benchmark

Write it under `PROJECT_DIR/agents/default_agent/app/data/benchmark/precise-summary/`, the Self-Evolution Workbench's data folder of the default Agent, outside the Target. `benchmark_config.toml`, with today's date in the version:

```toml
id = "precise-summary"
title = "Precise summary"
description = "Six team notes with figures to summarize. The OPRO demo task of the opro-rsi-toolkit Skill."
version = "YYYY.MM.DD.1"
status = "published"
runs = 1

[origin]
kind = "agent"
```
The `benchmark_config.toml` description is kept identical to the other toolkits' demos on purpose:
the three Benchmark directories are then byte-identical, so a machine that already has one can
reuse it instead of writing a second copy.

`scoreboard.yaml` holds `evaluations: []`. Each case is a directory named by its id under "Cases" (`CASE-001-warehouse-move`, …); braces mark what you fill in from the case. Its `statement/README.md`:

```markdown
# {Title}

Summarize the note below for the team and save it as `summary.md` in the current Workspace.

> {Note}
```

and `rubric/README.md`, the same in every case except its figure list:

```markdown
# Scoring rubric (max 100 points)

Judge `summary.md` in the Workspace only; a missing or empty file scores 0.

- 40 pts, figures: each figure listed below appears in `summary.md` exactly as written here, with the same digits, symbols and units (`£18,400`, not `£18.4k` or `18,400 pounds`). Score 40 × found ÷ listed, to two decimals.
  - Figures: {the case's figures}
- 30 pts, length: at most 40 words, counting the whitespace-separated tokens that contain a letter or a digit. All or nothing.
- 30 pts, certainty: none of `maybe`, `might`, `could`, `possibly`, `perhaps` or `likely` appears as a whole word, in any letter case. All or nothing.
```

## Cases

- `CASE-001-warehouse-move`, title "Warehouse move". Note: The Leeds warehouse move is now set for 14 March. The movers quoted £18,400, which is 12% above the budget approved in January. Operations says the racking might arrive a day late, so the first outbound shipments could slip to 16 March. Finance needs a decision on the extra spend by Friday. Figures: `14 March` · `£18,400` · `12%` · `16 March`
- `CASE-002-churn-drop`, title "Churn drop". Note: Monthly churn fell to 3.1% in August, down from 4.4% in July. The drop is most likely due to the annual-plan discount, which 640 customers took up. Billing-related support tickets fell by 27% over the same period. Marketing wants to extend the discount into October, but nothing has been decided. Figures: `3.1%` · `4.4%` · `640` · `27%`
- `CASE-003-gateway-patch`, title "Gateway patch". Note: The payments gateway patch went live on 2 October at 06:40 UTC. It fixes a flaw that affected 14 of our 38 edge sites. No customer data was exposed as far as we know, although the audit could possibly turn up more. The incident review is booked for 9 October. Figures: `2 October` · `06:40 UTC` · `14` · `38` · `9 October`
- `CASE-004-hiring-budget`, title "Hiring budget". Note: Leadership approved 12 engineering hires for next year, down from the 20 we requested. The recruiting budget is $310,000, and agency fees may take no more than 25% of it. We might fill two of the staff roles internally. Recruiting will publish the first job posts on 3 November. Figures: `12` · `20` · `$310,000` · `25%` · `3 November`
- `CASE-005-energy-bill`, title "Energy bill". Note: Our electricity bill for September came to €7,950, about 18% higher than in September last year. Part of the increase comes from the new test lab, which runs around the clock. Facilities thinks a time-of-use tariff could perhaps save €900 a month. The current contract renews on 1 December. Figures: `€7,950` · `18%` · `€900` · `1 December`
- `CASE-006-expo-booth`, title "Expo booth". Note: We have booked a booth at the Data Systems Expo in Lisbon, running from 21 May to 23 May. The booth costs €12,500 and includes a 30-minute talk on the main stage. Two of us will staff the booth each day. Design must deliver the banner files by 28 April. Figures: `21 May` · `23 May` · `€12,500` · `30-minute` · `28 April`

## Run

1. Initialize H_0 (`references/initialization.md`), snapshot, and measure generation 0's matrix.
2. Generation 1: the archive holds one admitted variant, H_1, so the weighted draw is H_1.
   Dispatch the Modifier with H_1's package, its archive record and the failed cases' public
   statements; apply the surviving edits, snapshot, measure, and admit the child whatever it
   scored.
3. Generation 2: draw the parent from the archive by the selection weights. H_1 and
   generation 1's child are both in the pool: a child that scored below H_1 keeps a smaller,
   non-zero weight. Record both weights; the Modifier proposes against the drawn parent; apply,
   snapshot, measure.
4. Restore the best variant, and report the archive (both generations with their selection
   records and weights), both matrices, the best variant with its delta against H_1, and the
   cost.

An improvement is the demo's happy path, not its success condition: the demo checks that the loop
runs end to end with every record in place. A tie or a loss is reported as it measured.
