---
name: score-prospects
description: "Scores and tiers prospects by ICP fit (A/B/C) — reads the enriched CSV, applies the ICP scoring model, and writes a scored CSV with tier assignments."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /score-prospects

## Overview

Applies the ICP scoring model to each prospect in the enriched CSV. Each prospect receives a numeric ICP score and an A/B/C tier assignment based on their fit against the weighted signals defined in the ICP. Disqualified prospects are flagged and removed. The output is a scored CSV ready for list building.

## Phase 1: Read Inputs

Determine the campaign-id from the argument. If not provided, use AskUserQuestion to ask for it.

Read `prospects/enriched/[campaign-id]-enriched.csv`. If the file does not exist, block:
> "No enriched prospect CSV found for '[campaign-id]'. Run `/enrich-prospect [campaign-id]` first."

Read `design/icp/icp.md`. Locate the **ICP Score Weights** section. Extract the signal names and their weights (1–5 scale).

Show the user the scoring model that will be applied:
- List each signal and its weight
- Explain the tier cutoffs that will be used (A = top third, B = middle third, C = bottom third of qualified scores), and note that disqualification criteria from the ICP are applied as hard filters before tier assignment

## Phase 2: Spawn ICP Analyst

Spawn an `icp-analyst` subagent via Task with:
- The full content of `prospects/enriched/[campaign-id]-enriched.csv`
- The full content of `design/icp/icp.md`
- The following instruction:

  "Score each prospect against the ICP using the weighted signals in the '## 7. ICP Score Weights' section. For each signal present, add the signal's weight to the prospect's score. Maximum possible score equals the sum of all signal weights.

  Apply disqualification criteria from '## 6. Disqualification Criteria' as hard filters — any prospect matching a disqualifier gets a score of 0 and disqualified=true regardless of other signals.

  After scoring all qualified prospects, assign tiers:
  - Tier A: top third by score (highest ICP fit)
  - Tier B: middle third
  - Tier C: bottom third

  Return the full CSV with these additional columns added:
  - icpScore: numeric score (0 to max possible)
  - tier: A, B, or C
  - disqualified: true or false
  - disqualifyReason: the specific disqualification criterion matched, or empty string"

## Phase 3: Write Scored CSV

Create the `prospects/scored/` directory if it does not exist.

Write the scored CSV content to `prospects/scored/[campaign-id]-scored.csv`.

## Phase 4: Show Summary

Parse the scored CSV and display:

- **Tier A**: N prospects (highest ICP fit — prioritize for bespoke personalization)
- **Tier B**: N prospects (good fit — semi-custom personalization)
- **Tier C**: N prospects (marginal fit — template personalization only)
- **Disqualified**: N prospects (will not receive outreach) — list the most common disqualify reasons

Show the score distribution: min score, max score, average score across qualified prospects.

## Phase 5: Tier Selection

Use AskUserQuestion to ask:

> "Which tiers do you want to include in this campaign?
> (1) All tiers (A + B + C) — maximum reach
> (2) A and B only — recommended, better reply rates
> (3) A only — smallest list, highest quality

Note: Tier C prospects have weak ICP fit. Including them typically lowers reply rates and wastes sending capacity."

If the user chooses to exclude any tiers, mark the excluded records in the CSV with a `excluded=true` column, or remove them — use AskUserQuestion to ask which they prefer.

Write the final `prospects/scored/[campaign-id]-scored.csv` with the exclusion decisions applied.

## Phase 6: Hand Off

Tell the user:
> "Scoring complete. You now have [N] prospects in your active tiers. Run `/build-list [campaign-id]` to deduplicate, validate emails, and check the suppression list before writing the final send list."
