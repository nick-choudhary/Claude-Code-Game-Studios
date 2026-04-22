---
name: send-campaign
description: "Executes a campaign send after all gates have passed. Shows pre-flight checklist, requires explicit user confirmation, then generates the send Worker configuration."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, Bash, AskUserQuestion, Task
---

# /send-campaign

## Overview
Runs a full pre-flight checklist across all required campaign artifacts, requires explicit user confirmation before proceeding, then generates the Cloudflare Worker send configuration and wrangler deployment command. Nothing is sent without confirmation.

## Phase 1: Pre-Flight Checklist
Check each of the following conditions and display YES or NO for each:

| Check | Status |
|---|---|
| `compliance-setup.md` exists | YES / NO |
| `campaigns/active/[id]/compliance-gate.txt` contains "APPROVED" | YES / NO |
| `campaigns/active/[id]/deliverability-report.md` exists | YES / NO |
| `campaigns/active/[id]/send-list.csv` exists and has >0 data rows | YES / NO |
| `sequences/templates/[campaign-id]-sequence.md` exists | YES / NO |
| Suppression list checked against send-list.csv (no overlap) | YES / NO |

If ANY check returns NO: output **BLOCKED**. List each failed check and what the user must do to fix it. Do not proceed. Stop here.

## Phase 2: Send Summary
If all checks passed, display a send summary:
- Number of recipients (from send-list.csv row count)
- From-address (from technical-preferences.md or compliance-setup.md)
- Sequence name and number of touches
- Send window (from send-schedule.md if exists, otherwise ask)
- Daily send cap (from deliverability-report.md warm-up status)

## Phase 3: Explicit Confirmation
Use AskUserQuestion to ask: "All pre-flight checks passed. Ready to send to [N] prospects? This will generate the Cloudflare Worker send configuration and the Wrangler deploy command. Type YES to confirm, or anything else to cancel."

If the user does not type "YES" (case-insensitive): output "Send cancelled. No configuration was generated." and stop.

## Phase 4: Generate Send Configuration
Spawn `send-scheduler` (via Task) to generate:
- The Cloudflare Worker send configuration (worker script outline with rate limiting, send-list CSV binding, sequence template binding, suppression check, reply detection hook)
- The `wrangler.toml` schedule configuration with the cron trigger for the send window

Collect the generated configuration output.

## Phase 5: Write Campaign State
Write `campaigns/active/[campaign-id]/state.md` with:

```markdown
# Campaign State: [campaign-id]

status: ACTIVE
sendStarted: [ISO 8601 timestamp]
totalProspects: [N]
currentTouch: 1
lastUpdated: [ISO 8601 timestamp]
```

## Phase 6: Output Deploy Command
Display the Wrangler deploy command for the user to run manually:

```bash
cd workers && wrangler deploy
```

Remind the user: "This command deploys the Worker to Cloudflare. You must run it yourself — Claude Code does not execute deployments automatically."

Tell the user: "Run `/track-campaign [campaign-id]` after the first send day to monitor open rates, bounce rates, and replies."
