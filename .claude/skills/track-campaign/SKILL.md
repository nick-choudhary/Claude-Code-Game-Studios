---
name: track-campaign
description: "Reads and summarizes campaign metrics: open rate, reply rate, positive reply rate, bounce rate, unsubscribe rate."
argument-hint: "[campaign-id]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, AskUserQuestion, Task
model: haiku
---

# /track-campaign

## Overview
Collects current campaign metrics from the user, calculates key rates, flags any metrics outside safe deliverability thresholds, and writes a report. Issues a PAUSE signal immediately if bounce or complaint rates are critical.

## Phase 1: Load Campaign State
Read `campaigns/active/[campaign-id]/state.md` for current status (ACTIVE, PAUSED, COMPLETED), total prospects, current touch, and send start date. If the file does not exist, tell the user the campaign has not been started yet and suggest `/send-campaign [campaign-id]`.

## Phase 2: Collect Metrics
Ask the user to paste or provide the latest metrics from Cloudflare Worker logs or the Cloudflare dashboard (Email Workers → Analytics). Request these specific numbers:
- Emails sent (total this reporting period)
- Unique opens
- Clicks (if tracked)
- Replies received
- Positive replies (interested / meeting booked / asked a question)
- Hard bounces
- Soft bounces
- Spam complaints
- Unsubscribes

## Phase 3: Calculate Rates
Calculate the following rates from the provided numbers:

| Metric | Formula |
|---|---|
| Open rate | (Unique opens / Emails sent) × 100 |
| Reply rate | (Replies / Emails sent) × 100 |
| Positive reply rate | (Positive replies / Replies) × 100 |
| Bounce rate | ((Hard bounces + Soft bounces) / Emails sent) × 100 |
| Complaint rate | (Spam complaints / Emails sent) × 100 |
| Unsubscribe rate | (Unsubscribes / Emails sent) × 100 |

## Phase 4: Threshold Flags
Compare each calculated rate against safe thresholds and flag accordingly:

| Metric | Safe | Warning | Action |
|---|---|---|---|
| Bounce rate | <1% | 1–2% | >2% → PAUSE |
| Complaint rate | <0.05% | 0.05–0.1% | >0.1% → PAUSE |
| Unsubscribe rate | <0.3% | 0.3–0.5% | >0.5% → REVIEW |
| Open rate | >20% good | 10–20% acceptable | <10% → REVIEW |
| Reply rate | >5% good | 2–5% acceptable | <2% → REVIEW |

Mark each metric as HEALTHY, WARNING, or CRITICAL with the flag action.

## Phase 5: Write Report
Write `analytics/reports/[campaign-id]-report.md` with:
- Campaign ID and reporting period
- Raw numbers provided by user
- Calculated rates table
- Threshold flag for each metric
- Overall campaign health: HEALTHY / WARNING / CRITICAL
- Timestamp

## Phase 6: Output and Routing
Display the metrics summary and all flags clearly.

If any PAUSE flag was triggered: "ACTION REQUIRED — Pause sends immediately. Continued sending above these thresholds risks domain blacklisting. Run `/analyze-results [campaign-id]` to diagnose the root cause before resuming."

If only REVIEW flags: "Campaign is running but metrics need attention. Run `/analyze-results [campaign-id]` for recommendations."

If all HEALTHY: "Campaign is performing within safe thresholds. Run `/track-campaign [campaign-id]` again after the next send day."
