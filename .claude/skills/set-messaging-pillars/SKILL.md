---
name: set-messaging-pillars
description: "Defines 3-5 core messaging pillars (value angles) with proof points for the outreach campaign, producing design/pillars/pillars.md."
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /set-messaging-pillars

## Overview

Guides the user through defining 3 to 5 messaging pillars — the distinct value angles your cold outreach copy will rotate through. Each pillar includes a core claim, concrete proof points, the objection it addresses, and the ICP segment it targets best. The output is `design/pillars/pillars.md`.

## Phase 1: Init

Use Read to open `design/icp/icp.md`.

If the file does not exist, block with:
> "No ICP found. Run `/define-icp` first — messaging pillars must be grounded in a defined ICP."

If the ICP exists, summarize the key pain points and buyer persona to the user so the pillar authoring is grounded in context.

Check whether `design/pillars/pillars.md` already exists. If it does, use AskUserQuestion to ask:
> "A pillars document already exists. Overwrite it with a fresh set, or edit specific pillars?"

If overwriting, rename the existing file with a date suffix before creating a new one.

## Phase 2: Create Skeleton

Create the `design/pillars/` directory if needed. Write `design/pillars/pillars.md` immediately with this structure:

```markdown
# Messaging Pillars

_Linked ICP: design/icp/icp.md_
_Created: [today's date]_

## Pillar 1: [Name TBD]

### Core Claim
### Proof Points
### Objection Addressed
### Best Used For

## Pillar 2: [Name TBD]

### Core Claim
### Proof Points
### Objection Addressed
### Best Used For

## Pillar 3: [Name TBD]

### Core Claim
### Proof Points
### Objection Addressed
### Best Used For
```

Confirm: "Skeleton written. Now building each pillar."

Use AskUserQuestion to ask:
> "How many pillars do you want to define? (3 is the minimum recommended; 5 is the maximum for a focused campaign)"

Add additional pillar skeleton sections if the user chooses 4 or 5.

## Phase 3: Pillar-by-Pillar Authoring

For each pillar (from Pillar 1 to the chosen maximum), ask all four questions in a single AskUserQuestion call, then write the completed pillar to file before moving to the next.

Use this question template for each pillar:

> "**Pillar [N]** — answer all four:
>
> 1. **Pillar Name**: A short label for this value angle (e.g., 'Speed to Revenue', 'Risk Elimination', 'Implementation Ease')
> 2. **Core Claim**: One sentence — what specific result do you deliver for the ICP? Avoid vague language. Bad: 'We help you grow.' Good: 'We cut SDR ramp time from 90 days to 30.'
> 3. **Proof Points**: 2-3 specific, concrete supporting facts — metrics, named customers (if permitted), case study outcomes, or third-party validation
> 4. **Objection Addressed**: What concern or objection does this pillar overcome? (e.g., 'Too expensive', 'We already have a solution', 'Not a priority right now')
> 5. **Best Used For**: Which ICP tier, persona title, or trigger event is this angle most effective for?"

Write each completed pillar section to `design/pillars/pillars.md` using Edit immediately after the user responds.

## Phase 4: Director Review

Read `production/review-mode.txt`. If mode is `solo`, skip to Phase 5.

Spawn a `campaign-director` subagent via Task with:
- The full content of `design/pillars/pillars.md`
- The full content of `design/icp/icp.md`
- The instruction: "Review these messaging pillars against the ICP. Check that each pillar (1) maps to a specific ICP pain point, (2) has concrete (not vague) proof points, (3) addresses a real objection the target persona would have, and (4) is distinct from the other pillars. Return APPROVE with rationale, or CONCERNS with specific issues."

Display the verdict to the user.

**If CONCERNS**: Show each concern. Use AskUserQuestion to ask whether to address them now or proceed anyway.

## Phase 5: Confirm and Hand Off

Confirm that `design/pillars/pillars.md` is complete with all pillar sections filled.

Tell the user:
> "Messaging pillars complete. Run `/compliance-setup` to configure your sending compliance requirements before prospect sourcing begins."
