# Cold Outreach Studio

A Claude Code agent architecture for end-to-end cold outreach — from ICP definition
and prospect research through personalized email sequences, compliance review, and
send via **Cloudflare Email Service**.

## What It Does

| Phase | What happens |
|-------|-------------|
| **Strategy** | Define your ICP, messaging pillars, and compliance setup |
| **Research** | Find and enrich prospects; score by ICP fit |
| **Copywriting** | Write multi-touch sequences with personalized subject lines |
| **Review** | Compliance gate (hard block), spam score, deliverability audit |
| **Execute** | Send via Cloudflare Email Service; schedule follow-ups |
| **Optimize** | Track results, run A/B tests, iterate sequences |

## Quick Start

```
/start
```

Guides you through: ICP → messaging pillars → compliance setup → Cloudflare domain config.

## Key Skills

| Skill | What it does |
|-------|-------------|
| `/define-icp` | Define your Ideal Customer Profile |
| `/find-prospects` | Source prospects matching the ICP |
| `/enrich-prospect` | Enrich prospect data (company, tech stack, news) |
| `/score-prospects` | Score and tier the prospect list (A/B/C) |
| `/write-sequence` | Write a full multi-touch email sequence |
| `/review-copy` | Compliance + deliverability check before send |
| `/send-campaign` | Pre-flight → compliance gate → send |
| `/track-campaign` | Open/click/reply/bounce analytics |
| `/optimize-sequence` | Rewrite underperforming touches based on data |

## Send Infrastructure

Uses **Cloudflare Email Service** (public beta, April 2026) — no third-party ESP needed.
- Native Workers binding: `env.SEND_EMAIL.send()`
- SPF/DKIM/DMARC auto-configured on domain onboard
- Bidirectional: send outbound + receive replies via Email Routing
- Requires: Cloudflare DNS + paid plan (arbitrary recipients)

## Agent Hierarchy

**Directors (Opus):** `campaign-director`, `compliance-director`
**Leads (Sonnet):** `research-lead`, `copy-lead`, `ops-lead`, `analytics-lead`
**Specialists:** `prospect-researcher`, `data-enricher`, `icp-analyst`, `copywriter`,
`subject-line-specialist`, `personalization-engineer`, `deliverability-specialist`,
`send-scheduler`, `reply-handler`, `ab-analyst`, `crm-integrator`

## Compliance

The `compliance-director` gate is a hard block on every send. `/compliance-setup`
must be completed before any campaign runs. Suppression list is enforced automatically.

## License

MIT
