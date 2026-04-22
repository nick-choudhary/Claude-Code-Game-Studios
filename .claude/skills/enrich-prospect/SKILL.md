---
name: enrich-prospect
description: "Enriches a raw prospect list with company intel, tech stack, recent news, and personalization hooks — reads raw CSV, writes enriched CSV."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, WebSearch, AskUserQuestion, Task
---

# /enrich-prospect

## Overview

Takes the populated raw prospect CSV and adds enrichment data that makes personalization possible: company description, employee count verification, recent funding or news, tech stack signals, trigger events, and a personalization hook for each prospect. Outputs an enriched CSV ready for scoring.

## Phase 1: Read Raw CSV

Determine the campaign-id from the argument. If not provided, use AskUserQuestion to ask for it.

Read `prospects/raw/[campaign-id]-raw.csv`.

If the file does not exist, block:
> "No raw prospect CSV found for campaign '[campaign-id]'. Run `/find-prospects [campaign-id]` first and populate the CSV."

Count the data rows (excluding the header). Show the user:
- Total prospects loaded: N
- Sample of first 3 rows (first name, company, title)
- Any rows with missing required fields (email, company, firstName) flagged for attention

If required fields are missing for any rows, use AskUserQuestion to ask whether to skip those rows or abort and fix the CSV first.

## Phase 2: Spawn Data Enricher

Spawn a `data-enricher` subagent via Task with:
- The full content of `prospects/raw/[campaign-id]-raw.csv`
- The full content of `design/icp/icp.md`
- The following instruction:

  "For each prospect in this CSV, research the company and person to add enrichment data. Use WebSearch for recent news, funding announcements, product launches, job postings, and tech stack signals. For each row, populate these additional columns:
  - **companyDescription**: 1-2 sentence description of what the company does
  - **employeeCountVerified**: verified headcount from LinkedIn or Crunchbase
  - **fundingStage**: latest known funding round (Seed, Series A, etc.) or 'Bootstrapped' or 'Unknown'
  - **recentNews**: most relevant recent news headline (within 6 months) or 'None found'
  - **techStackSignals**: key technologies in use that are relevant to the ICP (comma-separated, or 'Unknown')
  - **triggerEvent**: specific trigger event found, matching the ICP trigger event types (or 'None found')
  - **personalizationHook**: one specific, concrete fact about this company or person that could open a cold email naturally (e.g., 'Saw you recently hired 3 BDRs — congrats on the growth')

  Return the full enriched CSV content including the original columns plus these new columns."

## Phase 3: Write Enriched CSV

Create the `prospects/enriched/` directory if it does not exist.

Write the enriched CSV content returned by the `data-enricher` to `prospects/enriched/[campaign-id]-enriched.csv`.

## Phase 4: Enrichment Summary

Parse the enriched CSV and show the user a summary:

- **Total records enriched**: N
- **Trigger events found**: N records (list the trigger event types found)
- **Personalization hooks generated**: N records with specific hooks vs. N with generic fallbacks
- **Tech stack signals found**: N records with known tech stack
- **Rows with missing or thin enrichment**: List any rows where enrichment was minimal (flag these as lower-confidence personalizations)

If a significant number of rows have no trigger event and no personalization hook, note: "Consider removing these from the campaign or placing them in a lower-priority tier during scoring."

## Phase 5: Hand Off

Tell the user:
> "Enrichment complete. Run `/score-prospects [campaign-id]` to apply ICP scoring and assign tiers."
