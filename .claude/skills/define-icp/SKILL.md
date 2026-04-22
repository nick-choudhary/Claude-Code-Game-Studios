---
name: define-icp
description: "Guides the user through defining the Ideal Customer Profile (ICP) document section by section, producing design/icp/icp.md with all required fields."
argument-hint: "[campaign-name]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /define-icp

## Overview

Guides the user through building a complete Ideal Customer Profile document. Each section is drafted interactively via AskUserQuestion and written to file immediately before moving to the next. The ICP is the foundation for prospect sourcing, scoring, and copy — every downstream phase depends on it.

## Phase 1: Init

Check whether `design/icp/icp.md` already exists using Glob or Read.

**If it exists**: Use AskUserQuestion to ask:

> "An ICP document already exists at design/icp/icp.md. What would you like to do?
> (1) Edit the existing ICP — open it and update specific sections
> (2) Create a new ICP — for a new campaign (the existing file will be preserved under a versioned name)"

If the user chooses option 2, rename the existing file by appending the current date (e.g., `design/icp/icp-2026-04-21.md`) before creating a fresh one.

**If it does not exist**: Create the `design/icp/` directory path and proceed directly to Phase 2.

## Phase 2: Create Skeleton

Write `design/icp/icp.md` immediately with all section headers and empty bodies. Use this structure:

```markdown
# Ideal Customer Profile

_Campaign: [campaign-name if provided, otherwise TBD]_
_Created: [today's date]_

## 1. Target Industry

## 2. Company Profile

## 3. Buyer Persona

## 4. Pain Points

## 5. Trigger Events

## 6. Disqualification Criteria

## 7. ICP Score Weights
```

Confirm: "Skeleton created at design/icp/icp.md. Now filling each section."

## Phase 3: Section-by-Section Authoring

For each section below, use AskUserQuestion to gather input, then immediately write the completed section to the file using Edit before moving to the next. Do not batch sections.

### Section 1 — Target Industry

Ask:
> "Which industries are you targeting? List the primary industries. Are there any industries to explicitly exclude?"

Write the answer under `## 1. Target Industry` with two subsections: **Included** and **Excluded**.

### Section 2 — Company Profile

Ask:
> "Describe the ideal company profile:
> - Employee count range (e.g., 50–500)
> - Annual revenue range if relevant
> - Company stage: startup / SMB / mid-market / enterprise
> - Geography: which countries or regions?"

Write the answer under `## 2. Company Profile` with fields: Size, Revenue, Stage, Geography.

### Section 3 — Buyer Persona

Ask:
> "Describe the buyer persona:
> - Job title(s) you are targeting (e.g., VP of Sales, Head of Growth)
> - Seniority level (e.g., Director+, C-suite, Manager)
> - What does their typical day look like?
> - What do they care about most professionally?"

Write the answer under `## 3. Buyer Persona` with fields: Titles, Seniority, Day-in-the-Life, Priorities.

### Section 4 — Pain Points

Ask:
> "What are the top 3 problems your product solves for this persona? Be specific — vague pain points produce weak copy."

Write the answer under `## 4. Pain Points` as a numbered list of 3 pain points, each with a one-sentence description.

### Section 5 — Trigger Events

Ask:
> "What events signal that a prospect is a hot lead right now? Examples: recent funding round, new hire in a relevant role, technology switch, team growth, product launch, entering a new market."

Write the answer under `## 5. Trigger Events` as a bulleted list of trigger event types with a brief note on why each signals buying intent.

### Section 6 — Disqualification Criteria

Ask:
> "Who should NOT receive outreach? List any automatic disqualifiers — wrong size, wrong industry, competitor customers, geography, etc."

Write the answer under `## 6. Disqualification Criteria` as a bulleted list. These will be used as hard filters during prospect scoring.

### Section 7 — ICP Score Weights

Ask:
> "Assign a weight from 1 (low importance) to 5 (critical) to each of these signals. You can add or remove signals. Default signals:
> - Industry match
> - Company size match
> - Persona title match
> - Trigger event present
> - Geography match
> - Tech stack match (if applicable)"

Write the answer under `## 7. ICP Score Weights` as a table with columns: Signal | Weight (1–5) | Notes.

## Phase 4: Director Review

Read `production/review-mode.txt`. If the mode is `solo`, skip this phase and go directly to Phase 5.

Otherwise, spawn a `campaign-director` subagent via Task with:
- The full content of `design/icp/icp.md`
- The instruction: "Review this ICP for completeness, internal consistency, and strategic soundness. Return either APPROVE (with a brief rationale) or CONCERNS (with specific issues to address before proceeding)."

Display the director's verdict to the user.

**If CONCERNS**: Show each concern and use AskUserQuestion to ask whether the user wants to address them now or proceed anyway. If they choose to address them, loop back to the relevant section(s).

## Phase 5: Confirm and Hand Off

Confirm that `design/icp/icp.md` is fully written with all 7 sections.

Tell the user:
> "ICP complete. Run `/set-messaging-pillars` to define the value angles and proof points your copy will be built on."
