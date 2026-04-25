# Outreach Benchmarks

Reference data for cold email performance baselines. Used by `check-deliverability`,
`track-campaign`, `analyze-results`, and the `analytics-lead` agent to set targets
and interpret campaign results.

**Note:** This file contains no copywriting guidance. For subject line or body copy
direction, see the `copy-lead` agent. These numbers are for measurement, targeting,
and forecasting only.

## Core Performance Metrics (2024–2025)

| Metric                      | Average  | Good     | Excellent |
| --------------------------- | -------- | -------- | --------- |
| Open rate                   | 27.7%    | 40–45%   | 50%+      |
| Reply rate                  | 4–5.8%   | 5–10%    | 10–15%    |
| Reply rate (best-in-class)  | —        | —        | 15–25%+   |
| Positive reply %            | ~48%     | 55–60%   | 62–65%    |
| Meeting booking rate        | 0.5–1%   | 1–2%     | 2.3%+     |
| Bounce rate                 | 7.5%     | <4%      | <2%       |

Sources: Belkins, Snov.io, Digital Bloom, Instantly, Reachoutly (2024–2025 aggregates).

**Bounce rate is also a deliverability gate.** `check-deliverability` uses <2%
as the pass threshold; >4% triggers a BLOCKED status and a domain reputation review.

## Realistic Funnel Model (average performer)

```
500 emails → 100 opens (20%) → 25 replies (5%) → 8 positive (30%) → 4 meetings (50%) → 1 client (25%)
```

End-to-end conversion: **~0.2%**. Use this to back into required send volume from
a pipeline target. Best-in-class funnels compress to ~0.8–1.0% end-to-end.

## Response Rates by Seniority

| Role                 | Reply rate | Notes                                             |
| -------------------- | ---------- | ------------------------------------------------- |
| Entry-level          | ~8%        | Highest engagement, lowest buying authority       |
| CTOs / VP Tech       | 7.68%      | Less saturated than sales roles                   |
| CEOs / Founders      | 7.63%      | Responsive when hook is high-signal               |
| Heads of Sales       | 6.60%      | Most-targeted role, highest saturation            |
| C-level (other)      | 6.4%       | 23% more likely to respond than non-C-suite       |
| Non-C-suite          | 5.2%       | Baseline                                          |

Feeds ICP scoring: under-saturated seniorities (technical VPs, founders) deserve
a positive weight relative to heavily-targeted roles (Heads of Sales).

## Industry Response Variation

**Highest:** Nonprofits (16.5%+), Legal (10%), EdTech (7.8%), Chemical (7.3%), Manufacturing (6.1%).
**Lowest:** SaaS (3.5%), Financial Services (3.4%), IT Services (3.5%).

Targeting a low-responding vertical does not mean avoid — it means plan for lower
reply rates and compensate with higher send volume or sharper targeting.

## Geographic Response Rates

| Region          | Average reply rate | ICP tuning notes                                |
| --------------- | ------------------ | ----------------------------------------------- |
| North America   | 4.1%               | Shorter sequences perform better                |
| Europe          | 3.1%               | GDPR-bound; more insight-led context required   |
| Asia-Pacific    | 2.8%               | Longer relationship-building cycles             |

## Impact Levers (ranked by impact on reply rate)

Non-copy levers the pipeline can control:

1. **Targeting precision** — campaigns of ≤50 contacts = 2.76× higher reply rates than 500+ contact blasts. Feeds `icp-analyst` tier selection: prefer Tier A only on small sends.
2. **Follow-up strategy** — first follow-up adds 49% more total replies. Feeds `schedule-followups` — a minimum of 2 touches.
3. **Send timing** — Thursday peaks at 6.87% reply rate (US). 9–11 AM local time for recipient. Feeds `send-scheduler`.
4. **Contacts per company** — 1–2 people = 7.8% reply; 10+ people = 3.8%. Feeds `build-list` dedup logic: cap per-domain contact count.
5. **Personalization depth** — Level 3+ (role-level or individual) drives 50–250% more replies. Feeds `data-enricher` — every Tier A prospect should have a Level 4 hook.

Copywriting levers (hook type, brevity, reading level, tone calibration) are
owned by the `copy-lead` agent and not captured here.

## Declining Baseline Trend

Reply rates dropped from 7–8% (2020–2022) to 4–5.8% (2024–2025) — roughly 15% YoY
decline. Drivers: inbox saturation (10+ cold emails/week, 20% of recipients say
none are relevant), stricter anti-spam (Gmail's 0.1% complaint threshold for
bulk senders), AI-generated email volume inflating supply.

Implication for targets: set campaign KPIs against current-year baselines, not
historical. Revisit these numbers annually.

## Cultural Calibration (ICP input only)

| Region      | Tone preference       | Social proof type         |
| ----------- | --------------------- | ------------------------- |
| US          | Direct, casual        | Outcome numbers           |
| UK          | Polite, professional  | Research-led credibility  |
| DACH        | Precise, data-driven  | Technical precision       |
| Scandinavia | Fact-based, egalitarian | Shared values           |

Feeds `icp-analyst` when ICP spans multiple regions — consider regional
sub-segments with their own proof points.
