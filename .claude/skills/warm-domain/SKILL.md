---
name: warm-domain
description: "Generates a domain warm-up schedule for a new sending domain. Produces a day-by-day volume ramp plan and Worker cron config."
argument-hint: "[domain] [target-daily-volume]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
---

# /warm-domain

## Overview
Builds a structured warm-up plan for a cold sending domain, starting at 20 emails per day and ramping up to the user's target volume. Outputs a day-by-day schedule and the Cloudflare Worker cron trigger configuration to enforce the ramp.

## Phase 1: Gather Warm-Up Parameters
Ask the user two questions (can be answered together):
1. "What is your target daily send volume once the domain is fully warmed?" (Use the argument if provided.)
2. "How many days do you want to use for the warm-up ramp? (Default: 30 days. Shorter ramps increase inbox risk.)"

Record both values. If the user accepts defaults, use 30 days.

## Phase 2: Calculate Volume Ramp
Spawn `send-scheduler` (via Task) to calculate the warm-up ramp with these rules:
- Day 1–2: 20 emails/day
- Double volume every 2–3 days
- Do not exceed the target daily volume
- If target is reached before the warm-up period ends, hold at target for remaining days
- Output a day-by-day table: Day | Volume

Collect the ramp table from `send-scheduler` before proceeding.

## Phase 3: Write Warm-Up Schedule
Write the ramp schedule to `docs/architecture/warm-up-schedule.md` with:
- Domain being warmed
- Target daily volume
- Warm-up period (days)
- Full day-by-day volume table from Phase 2
- Key risk thresholds: bounce rate must stay under 2%, complaint rate under 0.1%

## Phase 4: Output Worker Cron Configuration
Output the `wrangler.toml` cron trigger configuration block for the send Worker that enforces the daily volume cap. Example structure:

```toml
[triggers]
crons = ["0 9 * * *"]  # Run at 9 AM UTC daily

[vars]
DAILY_SEND_CAP = "[volume for current day — update daily during warm-up]"
SENDING_DOMAIN = "[domain]"
```

Explain that the `DAILY_SEND_CAP` variable must be updated each day during warm-up to match the schedule, or that the Worker can read it from the schedule file dynamically.

## Phase 5: Warm-Up Guidance
Remind the user of the critical warm-up rules:
- Bounce rate must stay under 2% at all times — pause immediately if exceeded
- Complaint rate must stay under 0.1% — pause immediately if exceeded
- Send to the most engaged prospects first during warm-up (highest open likelihood)
- Monitor daily at `dash.cloudflare.com` → Email Workers → Analytics
- Run `/track-campaign [campaign-id]` after each send day to check metrics
