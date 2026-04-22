---
name: ab-test
description: "Designs a statistically valid A/B test for a sequence element (subject line, CTA, body copy, send day). Outputs test spec with sample size and success metric."
argument-hint: "[element] [campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /ab-test

## Overview
Guides the user through designing a rigorous A/B test for one variable in a campaign sequence. Enforces single-variable isolation, calculates the required sample size for statistical validity, and produces a test spec ready for execution.

## Phase 1: Select Element to Test
If the element was passed as an argument, use it. Otherwise ask:

"What element do you want to A/B test? Choose one:
1. Subject line
2. CTA (call to action — the ask or link in the email)
3. Body copy angle (the value framing or story)
4. Send day / time"

Record the selected element.

## Phase 2: Enforce Single-Variable Isolation
Confirm with the user: "For a valid A/B test, only ONE thing can differ between the two variants. Everything else — send time, prospect cohort, from-name, sequence length — must be identical."

Ask: "Can you confirm that only the [selected element] will change between variants A and B, and all other variables will stay the same?" If the user indicates multiple changes are planned, stop and explain why this invalidates the test. Do not proceed until single-variable isolation is confirmed.

## Phase 3: Calculate Sample Size
Spawn `ab-analyst` (via Task) to calculate the required sample size with these parameters:
- Statistical power: 80%
- Significance threshold: p < 0.05
- Minimum detectable effect (MDE): ask the user — "What is the smallest improvement you'd consider meaningful? For example, open rate going from 15% to 18% (a 3 percentage point lift)."
- Baseline rate: ask the user for current baseline metric (e.g., current open rate or reply rate)

`ab-analyst` must return: required sample size per variant (total N / 2), and minimum test duration at current daily send volume.

## Phase 4: Define Test Spec
With the user, define:
- **Control variant (A)**: the existing version (exact copy)
- **Test variant (B)**: the changed version (exact copy)
- **Success metric**: open rate (for subject line / send day tests) or reply rate (for CTA / body copy tests)
- **Minimum detectable effect**: from Phase 3
- **Required sample per cohort**: from Phase 3
- **Estimated test duration**: required sample ÷ daily send volume (days)

## Phase 5: Write Test Spec
Write `analytics/reports/ab-[campaign-id]-[element].md` with:

```markdown
# A/B Test Spec: [campaign-id] — [element]

## Test Parameters
- Element tested: [element]
- Success metric: [open rate / reply rate]
- Baseline rate: [X%]
- Minimum detectable effect: [X percentage points]
- Required sample per cohort: [N]
- Total list required: [2N]
- Estimated duration: [N days] at [daily send volume]/day
- Statistical power: 80%
- Significance threshold: p < 0.05

## Variant A (Control)
[Exact text of control variant]

## Variant B (Test)
[Exact text of test variant]

## Generated: [ISO 8601 timestamp]
```

## Phase 6: Execution Instructions
Tell the user: "Split your send-list.csv into two equal cohorts (rows 1–N for Cohort A, rows N+1–2N for Cohort B). Create two sequence variants — one for each cohort — and run each through `/send-campaign` with the respective sequence file. Do not interpret results until the required sample size is reached in both cohorts."
