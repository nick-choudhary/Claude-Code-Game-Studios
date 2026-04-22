---
name: build-list
description: "Finalizes the send list by deduplicating, validating email formats, and checking against the suppression list — produces the clean final send list for the campaign."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /build-list

## Overview

The final step before copy writing or sending. Takes the scored prospect CSV, applies three quality gates — suppression list filtering, deduplication, and email format validation — and writes a clean `send-list.csv` that is safe to use for sequence dispatch. All removals are logged.

## Phase 1: Read Scored Prospects

Determine the campaign-id from the argument. If not provided, use AskUserQuestion to ask for it.

Read `prospects/scored/[campaign-id]-scored.csv`. If the file does not exist, block:
> "No scored prospect CSV found for '[campaign-id]'. Run `/score-prospects [campaign-id]` first."

Count the input rows (excluding header and any `excluded=true` rows from scoring). Show the user the starting count: "Starting with N active prospects."

## Phase 2: Suppression List Check

Read `compliance/unsubscribe/suppression.csv`. If the file does not exist, warn the user but do not block:
> "Warning: suppression list not found at compliance/unsubscribe/suppression.csv. Proceeding without suppression filtering — ensure you have no opted-out contacts in this list."

For each prospect in the scored CSV, check whether their email address appears in the suppression list (case-insensitive comparison).

Remove any matching prospects from the active list. Track:
- N prospects removed by suppression list
- Their email addresses (for the audit log)

## Phase 3: Deduplication

Check for duplicate email addresses within the scored prospect list (after suppression removal). For each set of duplicates, keep the record with the higher `icpScore`. Remove the lower-scoring duplicates.

Track:
- N duplicate records removed
- Which email addresses had duplicates

## Phase 4: Email Format Validation

For each remaining prospect, validate the email address format using a standard pattern check (must contain exactly one @, a domain with at least one dot, no spaces, no consecutive dots).

Flag any records with malformed email addresses. Do not automatically remove them — instead:

Use AskUserQuestion to ask:
> "Found N prospects with potentially malformed email addresses: [list emails]. What would you like to do?
> (1) Remove them — exclude from the send list
> (2) Keep them — I'll verify manually
> (3) Show me each one and let me decide case by case"

Apply the user's decision.

## Phase 5: Write Clean Send List

Create the `campaigns/active/[campaign-id]/` directory path if it does not exist.

Write `campaigns/active/[campaign-id]/send-list.csv` containing all remaining clean prospect records. Include all columns from the scored CSV plus a `listBuildDate` column with today's date.

## Phase 6: Build Summary

Show the user a final count report:

```
Build Summary — [campaign-id]
─────────────────────────────
Starting prospects:      N
Removed (suppression):   N
Removed (duplicate):     N
Flagged (format):        N
  └─ Removed by choice:  N
  └─ Kept for review:    N
─────────────────────────────
FINAL SEND LIST:         N prospects
  Tier A: N
  Tier B: N
  Tier C: N (if included)

Written to: campaigns/active/[campaign-id]/send-list.csv
```

Tell the user:
> "Send list is clean and ready. Run `/write-sequence [campaign-id]` to author the email sequence, or if a sequence already exists, run `/personalize-email [campaign-id]` to add personalization."
