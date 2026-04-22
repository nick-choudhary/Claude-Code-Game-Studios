---
name: compliance-setup
description: "Sets up compliance requirements before any send — covers CAN-SPAM and GDPR basics, unsubscribe mechanism, physical sender address, and suppression list initialization."
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /compliance-setup

## Overview

Compliance must be configured before any prospect list is built or email is sent. This skill walks through the legal framework requirements, collects the mandatory sender address and unsubscribe mechanism, writes `compliance/compliance-setup.md`, and initializes the suppression list CSV. A `compliance-director` subagent validates the setup before a gate file is written.

## Phase 1: Legal Framework

Use AskUserQuestion to ask:

> "Which regulatory frameworks apply to your campaign?
> (1) CAN-SPAM only — sending to US prospects
> (2) GDPR only — sending to EU/EEA prospects
> (3) Both — sending to US and EU/EEA prospects
> (4) Other / I'm not sure — I'll describe my situation"

If the user selects option 4, ask them to describe their prospect geography. Based on their answer, recommend the appropriate framework(s) and confirm before continuing.

Note the selected framework(s) — they determine which requirements appear in subsequent phases.

## Phase 2: Physical Sender Address

Use AskUserQuestion to ask:

> "CAN-SPAM requires a valid physical postal address in every commercial email. Please provide your sender address (street address, city, state/country, postal code). This will appear in the footer of all emails."

Validate that the response includes at least a street, city, and country. If it appears incomplete, ask the user to confirm or expand it.

## Phase 3: Unsubscribe Mechanism

Use AskUserQuestion to ask:

> "Which unsubscribe mechanism will you use?
> (a) One-click unsubscribe link — a unique link in the email footer that logs the opt-out immediately
> (b) Reply STOP — recipient replies with the word STOP and you process it manually
> (c) Both — one-click link AND reply STOP instruction"

Note the chosen mechanism. Remind the user that:
- CAN-SPAM requires opt-out requests to be honored within **10 business days**
- GDPR requires opt-out to be honored **immediately** (no grace period)

If GDPR applies and the user chose option (b) only, warn them: "Reply-based opt-out is difficult to process immediately. Consider adding a one-click link for GDPR compliance."

## Phase 4: Write Compliance Document

Create the `compliance/` directory if it does not exist.

Write `compliance/compliance-setup.md` with the following structure:

```markdown
# Campaign Compliance Setup

_Configured: [today's date]_

## Regulatory Framework
[List selected frameworks with brief description of each]

## Physical Sender Address
[Address as provided]

## Unsubscribe Mechanism
[Chosen mechanism(s)]

## Suppression List
- Location: compliance/unsubscribe/suppression.csv
- Format: email, dateAdded, reason
- Must be checked against every send list before dispatch

## Opt-Out Processing Deadlines
- CAN-SPAM: 10 business days from opt-out request
- GDPR: Immediate (same business day)

## Applicable Requirements Summary

### CAN-SPAM (if applicable)
- Physical address in every email footer
- Clear identification as an advertisement (commercial email)
- Honest subject lines — no deceptive headers
- Functioning opt-out mechanism
- Honor opt-out within 10 business days

### GDPR (if applicable)
- Legitimate interest basis documented (or explicit consent obtained)
- Data minimization — collect only what is needed for outreach
- Right to erasure: delete prospect data upon request
- Immediate opt-out processing
- Do not re-add opted-out contacts without new explicit consent
```

## Phase 5: Initialize Suppression List

Create the `compliance/unsubscribe/` directory if it does not exist.

Write `compliance/unsubscribe/suppression.csv` with the following header row only:

```
email,dateAdded,reason
```

Confirm: "Suppression list initialized at compliance/unsubscribe/suppression.csv with column headers. Add opted-out addresses here as they come in."

## Phase 6: Director Review

Read `production/review-mode.txt`. If mode is `solo`, skip to Phase 7.

Spawn a `compliance-director` subagent via Task with:
- The full content of `compliance/compliance-setup.md`
- The selected framework(s)
- The instruction: "Review this compliance setup for completeness and legal sufficiency under the applicable framework(s). Flag any missing requirements, ambiguous language, or gaps that could create legal exposure. Return APPROVE with rationale, or CONCERNS with specific items to address."

Display the verdict to the user.

**If CONCERNS**: Show each concern. Use AskUserQuestion to ask whether to address them now or proceed. Do not write the gate file until concerns are resolved or the user explicitly overrides.

## Phase 7: Write Compliance Gate

Write `production/compliance-gate.txt` with:

```
PASSED
Framework: [CAN-SPAM / GDPR / Both]
Configured: [today's date and time]
```

Tell the user:
> "Compliance gate passed. Run `/find-prospects` to begin building your prospect list."
