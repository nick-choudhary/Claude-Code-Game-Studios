# Scoring Models

Reference scoring rubrics for the `icp-analyst` agent and the `/score-prospects`
skill. Defines how to translate enriched prospect signals into numeric scores
and tier assignments. Complements `design/icp/icp.md`, which holds the
campaign-specific weight choices — this doc is the durable methodology behind
those weights.

## Core Scoring Inputs

Every prospect is scored across four signal categories. The campaign-specific
ICP defines which signals are weighted and how heavily; this rubric defines what
each signal *means* and how to evaluate it.

| Category | Owner | Source data |
| -------- | ----- | ----------- |
| Fit signals | `icp-analyst` | enriched CSV columns: industry, employeeCountVerified, fundingStage, geo |
| Timing signals | `icp-analyst` | enriched CSV columns: triggerEvent, recentNews |
| Intent signals | `icp-analyst` | enriched CSV columns: techStackSignals, linkedinActivity |
| Negative signals | `icp-analyst` | enriched CSV columns: companyDescription, title, anything matching disqualification list |

See `.claude/docs/personalization-signals.md` for the data-collection rubric the
enricher follows; this doc covers what to do with the data once collected.

## Weight Scale

The ICP file uses a 1–5 weight per signal:

| Weight | Meaning | When to use |
| ------ | ------- | ----------- |
| 5 | Critical | A prospect missing this is almost never a fit (e.g., ICP-defining industry) |
| 4 | Important | Strong tier-determinant; absence is a meaningful negative |
| 3 | Standard | Default for typical fit signals |
| 2 | Bonus | Adds confidence but not required (e.g., growth stage match) |
| 1 | Tiebreaker | Used to break ties between equally-scored prospects |

A campaign should keep total max weights ≤25 to make scores interpretable. If
the sum exceeds that, the model is too diffuse — fewer, sharper signals score
better.

## Scoring Algorithm

```
score = sum(weight_i for each signal_i where prospect matches signal_i)
       - sum(disqualifier_penalty for each disqualifier matched)

if any disqualifier matched and is hard-block:
    score = 0
    disqualified = true
```

Hard-block disqualifiers (from ICP §6) override the score entirely. Soft
disqualifiers reduce score but allow tier C placement.

## Tier Assignment

After scoring all qualified prospects, sort by score and split into thirds:

| Tier | Position | Treatment |
| ---- | -------- | --------- |
| **A** | Top third | Bespoke personalization (Level 4 hook required); first to send; highest sequence touch count |
| **B** | Middle third | Semi-custom personalization (Level 3 hook); second wave |
| **C** | Bottom third | Template only; only included if total send capacity allows |
| **DQ** | Hard-disqualified | Excluded entirely; logged with disqualifyReason |

### Why Tier-Aware Capping Matters

Per `.claude/docs/outreach-benchmarks.md`, sends ≤50 contacts achieve 2.76× the
reply rate of 500+ contact blasts. The `icp-analyst` should recommend capping
Tier A at the volume the user can actually personalize at Level 4 — typically
20–50 prospects per cohort. Tier A overflow should drop into Tier B treatment
rather than receive Tier A treatment with weaker personalization.

## Standard Fit-Signal Rubrics

These are the reusable rubrics for common signals. The campaign ICP imports
these and assigns weights.

### Industry Match

| Match type | Score multiplier |
| ---------- | --------------- |
| Exact industry match | 1.0× weight |
| Adjacent industry (sibling sub-vertical) | 0.5× weight |
| Out of ICP industries | 0 |
| In Excluded industries | hard-block disqualifier |

### Company Size (Employee Count)

| Match | Score multiplier |
| ----- | --------------- |
| Within ICP range | 1.0× weight |
| Within ±25% of ICP range edges | 0.5× weight |
| Outside ICP range | 0 (or hard-block if ICP marks it as disqualifier) |

### Persona Title Match

| Match | Score multiplier |
| ----- | --------------- |
| Exact title match | 1.0× weight |
| Same seniority + adjacent function | 0.7× weight |
| Same function + one seniority level off | 0.5× weight |
| Outside persona definition | 0 |

Use `.claude/docs/outreach-benchmarks.md` "Response Rates by Seniority" table
for context — under-saturated seniorities (CTO, Founder) deserve a small bonus
even when not explicitly on the persona list, as long as title is on-function.

### Geography Match

| Match | Score multiplier |
| ----- | --------------- |
| Within target region | 1.0× weight |
| Adjacent region with same language | 0.5× weight |
| Outside ICP geo | 0 |
| GDPR/CASL territories without lawful basis documented | hard-block |

## Standard Timing-Signal Rubrics

### Trigger Event Recency

| Recency | Score multiplier |
| ------- | --------------- |
| Within 30 days | 1.0× weight |
| 31–90 days | 0.7× weight |
| 91–180 days | 0.4× weight |
| Older than 180 days | 0 (treat as no trigger) |

### Trigger Event Strength

| Event type | Multiplier |
| ---------- | ---------- |
| Funding round, M&A, IPO | 1.0× |
| Executive hire in relevant function | 0.9× |
| Job posting in relevant function | 0.7× |
| Product launch, expansion announcement | 0.6× |
| Generic press mention | 0.3× |

Composite: `trigger_score = recency_multiplier × strength_multiplier × weight`.

## Standard Intent-Signal Rubrics

### Tech Stack Signal

| Signal | Score multiplier |
| ------ | --------------- |
| Uses a tool we replace | 1.0× weight |
| Uses a tool we integrate with | 0.8× weight |
| Tech stack indicates buying readiness (e.g., uses our prerequisites) | 0.6× weight |
| No detectable stack signal | 0 |

### LinkedIn Activity Signal

| Signal | Score multiplier |
| ------ | --------------- |
| Posted in the last 30 days about ICP-relevant topic | 1.0× weight |
| Engaged (comment/reaction) on relevant content in last 30 days | 0.6× weight |
| No recent relevant activity | 0 |

## Standard Negative-Signal Rubrics

| Signal | Effect |
| ------ | ------ |
| Currently a customer | hard-block |
| Currently in active deal cycle (CRM check) | hard-block |
| Competitor employee | hard-block |
| In suppression list (`compliance/unsubscribe/suppression.csv`) | hard-block |
| Bounced previously | hard-block |
| Email format invalid | hard-block (excluded by `/build-list`) |
| Generic role mailbox (info@, sales@) | -3 to score, soft block |

## Score Reproducibility

Every scored CSV row must include the `scoringModelVersion` column so a future
re-score uses the same logic. Bump the version when this doc changes
methodology, or when the ICP weights change. Store the model version string in
the scored CSV header comment as well.

Format: `v[major].[minor]` — e.g., `v1.0`, `v1.1`. Major bumps for methodology
changes; minor bumps for new optional signals.

## Tier Cohort Naming

When a scored CSV is split into cohorts for sending, use this naming
convention so analytics can reconcile cohort performance back to the model:

```
[campaign-id]-[tier]-cohort-[N].csv
```

Example: `q2-saas-founders-A-cohort-1.csv`. The `analytics-lead` reports
performance per cohort to validate that Tier A actually outperforms B/C — if it
doesn't, the scoring model needs revision.
