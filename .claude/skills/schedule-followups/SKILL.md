---
name: schedule-followups
description: "Configures follow-up timing rules per reply state. Defines wait days between touches and stop conditions."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /schedule-followups

## Overview
Reads the campaign sequence to determine how many touches exist, then guides the user through setting wait-day intervals between each touch and defining stop conditions. Outputs a send-schedule.md that the Worker reads to control follow-up timing.

## Phase 1: Load Sequence
Read `sequences/templates/[campaign-id]-sequence.md` to determine:
- Total number of touches in the sequence
- Labels or names for each touch (e.g., Touch 1: Initial, Touch 2: First Follow-Up, etc.)

If the file does not exist, block and tell the user the expected path.

## Phase 2: Gather Timing Preferences
Ask the user for wait-day intervals between each pair of touches. Present defaults and ask if they want to change them:

- Days to wait after Touch 1 with no reply before sending Touch 2 (default: 3 days)
- Days to wait after Touch 2 with no reply before sending Touch 3 (default: 5 days)
- Days to wait after Touch 3 with no reply before sending Touch 4 (default: 7 days)
- Continue the pattern for any additional touches in the sequence

Remind the user: "Wait days are calculated from the send time of the previous touch, not from open or click events."

## Phase 3: Gather Stop Conditions
Ask the user which events should stop the sequence for a given prospect:

"When should a prospect be removed from the sequence? (Choose one or more):"
- (a) Any reply received — stop immediately regardless of sentiment
- (b) Positive reply only — continue sequence if reply is out-of-office or negative
- (c) Explicit unsubscribe request only — only stop on opt-out

Record the selected stop conditions. Note: option (a) is the safest default and is recommended.

## Phase 4: Generate Timing Spec
Spawn `send-scheduler` (via Task) to format the timing rules into a structured spec, including:
- Per-touch wait intervals
- Stop condition rules
- Timezone for send window (ask if not already configured)
- Send window hours (e.g., 9 AM–5 PM prospect local time)

## Phase 5: Write Send Schedule
Write `campaigns/active/[campaign-id]/send-schedule.md` with:

```markdown
# Send Schedule: [campaign-id]

## Touch Intervals
- Touch 1 → Touch 2: [N] days (if no reply)
- Touch 2 → Touch 3: [N] days (if no reply)
- [Additional touches...]

## Stop Conditions
- [Selected stop conditions]

## Send Window
- Timezone: [timezone]
- Hours: [start]–[end]

## Generated: [ISO 8601 timestamp]
```

Confirm the file was written. Tell the user: run `/send-campaign [campaign-id]` when ready to execute the campaign.
