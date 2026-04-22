---
name: find-prospects
description: "Sources prospects matching the ICP — generates tool-specific sourcing instructions and a raw prospect CSV template ready to populate for the campaign."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, WebSearch, AskUserQuestion, Task
---

# /find-prospects

## Overview

Sets up the prospect sourcing step for a campaign. Reads the ICP, checks compliance gate status, asks which sourcing tool the user will use, spawns a `prospect-researcher` to generate precise sourcing queries or filters for that tool, and creates the raw CSV template. The user fills the CSV manually using their tool, then runs `/enrich-prospect` to continue.

## Phase 1: Compliance Gate Check

Read `production/compliance-gate.txt`.

If the file does not exist, or if its content does not begin with `PASSED`, block with:
> "Compliance setup has not been completed. Run `/compliance-setup` first — all prospect sourcing requires a passing compliance gate."

If the gate is PASSED, continue.

Determine the campaign-id: use the argument if provided, otherwise use AskUserQuestion to ask:
> "What campaign ID should I use for this prospect list? (e.g., q2-enterprise, saas-cto-apr26)"

## Phase 2: Read ICP

Read `design/icp/icp.md`. If it does not exist, block:
> "No ICP found. Run `/define-icp` before sourcing prospects."

Summarize the key sourcing criteria to the user:
- Target industries
- Company size and stage
- Buyer persona titles and seniority
- Disqualification criteria
- High-weight ICP signals to prioritize

## Phase 3: Sourcing Tool Selection

Use AskUserQuestion to ask:

> "Which sourcing tool will you use to find prospects?
> (1) LinkedIn Sales Navigator — filter-based search with Boolean operators
> (2) Apollo.io — database search with email finding
> (3) Hunter.io — domain-based email finding
> (4) Manual research — hand-curated from websites, LinkedIn, news, etc.
> (5) Existing list to import — I already have a list to load into the template"

Note the user's choice for use in Phase 4.

## Phase 4: Generate Sourcing Instructions

Spawn a `prospect-researcher` subagent via Task with:
- The full content of `design/icp/icp.md`
- The chosen sourcing tool
- The instruction: "Generate detailed, step-by-step sourcing instructions for this ICP using [chosen tool]. Include: exact filter settings or Boolean search strings, field-by-field configuration, how to export results, and what columns to map to the raw CSV template (firstName, lastName, email, company, title, linkedinUrl, source). Be as specific as possible — the user should be able to follow these instructions without interpretation."

Display the returned sourcing instructions in full to the user.

If the user selected option 5 (existing list), skip generating sourcing instructions and instead tell them how to format their existing data to match the raw CSV columns.

## Phase 5: Create Raw CSV Template

Create the `prospects/raw/` directory path if it does not exist.

Write `prospects/raw/[campaign-id]-raw.csv` with the following header row and one example row (commented out with a note to delete it):

```
firstName,lastName,email,company,title,linkedinUrl,source
# DELETE THIS EXAMPLE ROW: John,Smith,jsmith@example.com,Acme Corp,VP of Sales,https://linkedin.com/in/jsmith,LinkedIn Sales Navigator
```

Confirm: "Raw CSV template created at prospects/raw/[campaign-id]-raw.csv. Fill it using the sourcing instructions above."

## Phase 6: Hand Off

Tell the user:

> "Next steps:
> 1. Use the sourcing instructions above to find prospects in [chosen tool]
> 2. Export your results and paste them into prospects/raw/[campaign-id]-raw.csv (match the column headers exactly)
> 3. Once the CSV is populated, run `/enrich-prospect [campaign-id]` to add company intel and personalization hooks"
