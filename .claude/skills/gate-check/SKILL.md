---
name: gate-check
description: "Runs a phase-transition gate with campaign-director and compliance-director reviewing all artifacts for the specified phase."
argument-hint: "[phase: strategy|research|copywriting|review|execute]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
model: opus
---

# /gate-check

## Overview
Validates that all required artifacts for a given pipeline phase are complete and of sufficient quality before the campaign can advance. The review gate is a hard block — compliance-director must approve before any sends occur.

## Phase 1: Load Phase and Artifacts
Read the phase argument. Valid values: `strategy`, `research`, `copywriting`, `review`, `execute`.

If no argument is provided, ask: "Which phase gate do you want to check? Options: strategy, research, copywriting, review, execute."

Load all artifacts relevant to the specified phase from `workflow-catalog.yaml` if it exists, or use this default artifact map:

| Phase | Required Artifacts |
|---|---|
| strategy | `design/icp/icp.md`, `design/strategy/campaign-strategy.md` |
| research | `campaigns/active/[id]/send-list.csv`, `design/icp/icp.md` |
| copywriting | `sequences/templates/[campaign-id]-sequence.md`, `design/icp/icp.md` |
| review | `campaigns/active/[id]/compliance-gate.txt`, `sequences/templates/[campaign-id]-sequence.md` |
| execute | `campaigns/active/[id]/compliance-gate.txt`, `campaigns/active/[id]/deliverability-report.md`, `campaigns/active/[id]/send-list.csv`, `campaigns/active/[id]/send-schedule.md` |

Read each required artifact and check that it exists and is non-empty.

## Phase 2: Check Review Mode
Read `production/review-mode.txt` if it exists. If the file contains "solo", skip the subagent review and output:

```
AUTO-APPROVED (solo mode)
Gate: [phase]
All required artifacts present.
```

Then write `production/stage.txt` with the completed phase name and stop.

## Phase 3: Run Phase-Specific Gate Review
For `strategy`, `copywriting`, or `execute` gates:
- Spawn `campaign-director` (via Task) to review all loaded artifacts
- Provide `campaign-director` with the full content of each artifact
- `campaign-director` must return one of: READY, CONCERNS, or NOT READY, with specific feedback for each finding

For the `review` gate:
- Spawn `compliance-director` (via Task) instead of `campaign-director`
- `compliance-director` reviews the sequence against CAN-SPAM and GDPR requirements
- `compliance-director` verdict is a hard block — NOT READY cannot be overridden

For the `research` gate:
- Spawn `campaign-director` (via Task) to verify list quality: does the send-list match the ICP, are there obvious non-ICP entries, is the list large enough to be statistically useful

## Phase 4: Present Verdict
Display the verdict clearly:

**If READY**: Confirm all artifacts passed. Write `production/stage.txt` with the completed phase name. Tell the user which phase comes next and what skill to run.

**If CONCERNS**: List each concern with the specific artifact and issue. Ask the user: "How do you want to address these concerns? Proceed anyway, or fix them first?" If the user chooses to proceed, note the override in `production/stage.txt` with a `[OVERRIDE]` flag. If the user chooses to fix, do not advance the stage.

**If NOT READY** (or compliance BLOCK): List every blocking issue with the specific artifact location and required fix. Do not write `production/stage.txt`. Do not suggest proceeding. Tell the user: "These issues must be resolved before this gate can pass. Fix them and re-run `/gate-check [phase]`."
