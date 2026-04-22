---
name: optimize-sequence
description: "Rewrites underperforming sequence touches based on analytics data. Uses the analysis to select a new value angle or copy approach."
argument-hint: "[campaign-id] [touch-number]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /optimize-sequence

## Overview
Reads campaign analytics and the existing sequence to identify the worst-performing touch, then uses a copywriter and subject-line-specialist in parallel to produce a rewrite with a different angle. Shows the rewrite side-by-side with the original for approval before modifying any files.

## Phase 1: Load Context
Read both files before doing anything else:
- `analytics/reports/[campaign-id]-report.md` — to identify which touch has the worst metrics
- `sequences/templates/[campaign-id]-sequence.md` — to get the full sequence copy

If either file does not exist, tell the user which is missing and how to create it.

## Phase 2: Identify Target Touch
If a touch number was passed as an argument (e.g., `/optimize-sequence my-campaign 2`), use that touch. Otherwise, identify the worst-performing touch from the analytics:
- If open rate is the primary problem: target Touch 1 (subject line is the main lever)
- If reply rate drops at a specific touch: target that touch
- If overall reply rate is low: target the touch with the lowest individual reply rate

Tell the user which touch was selected and why.

## Phase 3: Diagnose the Touch
Ask the user: "What's your hypothesis for why Touch [N] underperforms?" Offer the following options based on the analytics:
1. Subject line isn't generating opens
2. Copy isn't creating urgency or relevance for this ICP
3. CTA is unclear or asks for too much too soon
4. Value angle is wrong for this audience
5. Touch is too long — not getting to the point
6. Other (describe)

Record the hypothesis.

## Phase 4: Parallel Rewrite
Spawn `copywriter` and `subject-line-specialist` in parallel (two simultaneous Task calls) to rewrite the target touch:
- Provide both subagents with: the original touch copy, the ICP definition (read `design/icp/icp.md` if exists), the underperformance hypothesis, and instruction to use a different angle or approach — not a minor tweak
- `copywriter` rewrites the body copy and CTA
- `subject-line-specialist` produces three alternative subject lines

Collect both results before proceeding.

## Phase 5: Present Rewrite for Approval
Display the original touch and the proposed rewrite side-by-side:

```
--- ORIGINAL TOUCH [N] ---
Subject: [original subject]
Body: [original body]

--- PROPOSED REWRITE ---
Subject options:
  A: [subject option A]
  B: [subject option B]
  C: [subject option C]

Body: [new body copy]
```

Ask: "Do you approve this rewrite? If yes, which subject line (A, B, or C)? If no, describe what to change."

Do not modify any files until the user approves.

## Phase 6: Update Sequence File
Only after explicit approval:

Edit `sequences/templates/[campaign-id]-sequence.md` to replace the target touch with the approved rewrite. Preserve the original as a commented-out block immediately above the new version:

```
<!-- ORIGINAL TOUCH [N] — replaced [ISO 8601 date] due to [metric] underperformance
[original content here]
-->
```

Confirm the file was updated. Tell the user: "Re-run `/review-copy [campaign-id]` to pass the compliance gate before sending the updated sequence."
