---
name: review-copy
description: "Reviews a campaign sequence for compliance violations, spam triggers, and deliverability risks. The compliance-director gate is a hard block — sequence cannot be sent until this passes."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /review-copy

## Overview
Runs a two-stage review of a campaign sequence: first a deliverability audit for spam triggers and technical issues, then a hard compliance gate enforced by compliance-director. The sequence cannot proceed to send until compliance-director issues an APPROVE verdict.

## Phase 1: Load Sequence
Read `sequences/templates/[campaign-id]-sequence.md`. If the file does not exist, block immediately and tell the user the expected path. Do not proceed without the sequence file.

## Phase 2: Deliverability Audit
Spawn `deliverability-specialist` (via Task) to check the sequence for:
- Spam trigger words in subject lines and body copy
- Missing unsubscribe link or mechanism
- Missing plain-text version alongside HTML
- Subject line length (flag if over 60 characters)
- HTML weight (flag if over 100KB)

Collect and display the deliverability findings before proceeding to Phase 3.

## Phase 3: Compliance Review
Spawn `compliance-director` (via Task) to review the sequence for:
- CAN-SPAM compliance: valid unsubscribe mechanism, physical mailing address present, truthful and non-deceptive subject lines
- GDPR compliance if any EU prospects are in scope: lawful basis for processing, opt-out honored, no pre-ticked consent

compliance-director must return either APPROVE or BLOCK with specific, itemized reasons for each finding.

## Phase 4: Gate Decision
Evaluate the compliance-director verdict:

**If BLOCK**: List every violation clearly, one per line, with the relevant regulation or rule cited. Do not write any approval file. Do not suggest proceeding. Tell the user: "Fix the violations above and re-run `/review-copy [campaign-id]` to pass the compliance gate."

**If APPROVE**: Proceed to Phase 5.

## Phase 5: Write Approval Gate
Write `campaigns/active/[campaign-id]/compliance-gate.txt` with the content:

```
APPROVED
Reviewed: [ISO 8601 timestamp]
Reviewer: compliance-director
```

Confirm the file was written. Suggest the user run `/check-deliverability [campaign-id]` as the next step.
