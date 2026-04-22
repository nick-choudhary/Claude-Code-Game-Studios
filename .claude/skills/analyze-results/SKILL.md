---
name: analyze-results
description: "Deep-dives into campaign underperformance. Identifies root cause and recommends specific changes to sequence, targeting, or subject lines."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /analyze-results

## Overview
Reads the campaign analytics report, sequence, and ICP definition together to diagnose the specific root cause of underperformance. Routes to the appropriate fix skill based on diagnosis. Produces specific, actionable recommendations rather than generic advice.

## Phase 1: Load All Context
Read all three of these files before spawning any subagent:
- `analytics/reports/[campaign-id]-report.md` — metrics and flags
- `sequences/templates/[campaign-id]-sequence.md` — the actual copy and structure
- `design/icp/icp.md` — the ICP definition and targeting criteria

If any file is missing, tell the user which file is missing and how to create it (suggest the relevant skill).

## Phase 2: Run Diagnostic Analysis
Spawn `analytics-lead` (via Task) to diagnose the underperformance. Provide `analytics-lead` with the full content of all three files read in Phase 1.

`analytics-lead` must produce a specific diagnosis for each underperforming metric using this decision tree:

| Symptom | Primary Hypothesis | Secondary Hypothesis |
|---|---|---|
| Low open rate (<10%) | Subject line fails to create curiosity or relevance | From-name not recognized, send time wrong |
| Low reply rate (<2%) | Body copy lacks specificity or clear CTA | Wrong value angle for this ICP |
| High bounce rate (>2%) | List quality problem — stale or scraped emails | Wrong email format guessed for domain |
| High unsubscribe rate (>0.5%) | Wrong audience — ICP mismatch | Sequence too aggressive or too long |
| Low positive reply rate | Offer or ask is unclear or too large | Sequence not building trust before asking |

For each flagged metric, `analytics-lead` must return:
- Root cause hypothesis
- Specific evidence from the copy or ICP that supports the hypothesis
- One concrete, specific recommendation (not generic)

## Phase 3: Present Diagnosis
Display the diagnosis clearly:
- Each underperforming metric
- Root cause hypothesis with evidence
- Specific recommendation

## Phase 4: Route to Fix
Ask the user: "Which recommendation do you want to act on first?"

Present the options as numbered choices, then route based on selection:
- Subject line or copy problems → suggest `/optimize-sequence [campaign-id]`
- Targeting or ICP mismatch → suggest `/score-prospects` to re-filter the list
- Full sequence rewrite needed → suggest `/write-sequence` (or equivalent)
- List quality problem → ask user to review and clean the send-list.csv before re-running `/review-copy`

Do not automatically invoke another skill — present the suggestion and let the user decide.
