# Integrations Registry

Reference for all third-party tools and services used across the outreach pipeline.
Owned by the `ops-lead` agent. Used by `data-enricher`, `prospect-researcher`,
`crm-integrator`, `deliverability-specialist`, and the `/find-prospects` skill.

## Prospect Sourcing

| Tool | Use | Free tier | Notes |
| ---- | --- | --------- | ----- |
| **Apollo.io** | Prospecting, email find, phone, enrichment | 10k export/mo | Primary sourcing tool; use for ICP title + industry filters |
| **Hunter.io** | Email find + verification by domain | 25 searches/mo | Best for domain-level email pattern discovery |
| **LinkedIn Sales Navigator** | Advanced prospect search | None | Required for granular title/seniority filters; export via Phantom/Apify |
| **Phantombuster** | LinkedIn profile scrape, connection export | 2hr/day runtime | Use for list-building automation from Sales Nav search results |
| **Apify** | LinkedIn scraper, web crawl, news | Pay-per-compute | Use when Phantombuster quotas are exhausted |

Workflow: Apollo / Sales Nav → raw CSV → `prospects/raw/[campaign]-raw.csv`.

## Data Enrichment

| Tool | Signals provided | Notes |
| ---- | ---------------- | ----- |
| **Apollo.io** | Company size, funding, industry, tech stack, emails | Preferred; covers ~80% of B2B |
| **Clearbit (now Hubspot Enrichment)** | Firmographics, tech stack, social | Use when Apollo coverage is low |
| **Hunter.io** | Email verification, domain format | Run after Apollo for bounce risk reduction |
| **Builtwith / Wappalyzer** | Tech stack detection by domain | Use for tech signal enrichment (`.claude/docs/personalization-signals.md §Tech stack`) |
| **Google News / Bing News API** | Recent company news, press mentions | Used by `data-enricher` for trigger event signals |
| **LinkedIn (manual/Phantom)** | Recent activity, posts, career changes | Required for Level 4 personalization |

Output: `prospects/enriched/[campaign]-enriched.csv`. See
`.claude/docs/personalization-signals.md` for the column schema the enricher must populate.

## Email Verification

Run before `/build-list` finalizes the send list. Goal: bounce rate <2%.

| Tool | Notes |
| ---- | ----- |
| **NeverBounce** | Batch verification; integrates with Apollo exports |
| **ZeroBounce** | Alternative; better catch-all domain detection |
| **Hunter.io Email Verifier** | Single-address verification; fine for small lists |
| **Apollo built-in verify** | Acceptable for Tier B/C; not sufficient alone for Tier A |

Hard rule: any address returning `invalid` or `catch-all` status is excluded by
`/build-list`. Catch-all addresses require manual spot-check before inclusion.

## Send Infrastructure

| Component | Service | Notes |
| --------- | ------- | ----- |
| **Email send** | Cloudflare Email Service (public beta) | `env.SEND_EMAIL.send()` binding in Worker — no API keys |
| **Inbound routing** | Cloudflare Email Routing | Forwards replies to `reply-worker.ts` |
| **DNS** | Cloudflare DNS | Required; SPF/DKIM/DMARC auto-configured on domain onboard |
| **Worker runtime** | Cloudflare Workers | `workers/src/send-worker.ts`, `reply-worker.ts` |
| **Scheduling** | Cloudflare Cron Triggers | Configured by `/warm-domain` and `send-scheduler` |

Plan requirement: paid Cloudflare plan for arbitrary recipient sends.
See `docs/architecture/` for Worker deployment ADRs.

## CRM

The `crm-integrator` agent maps prospect lifecycle state to the CRM. Configure
the active CRM below — only one should be active per deployment.

| CRM | Integration method | Notes |
| --- | ------------------ | ----- |
| **HubSpot** | REST API (OAuth or private app token) | Preferred; native timeline events + deal stages |
| **Salesforce** | REST API (connected app, OAuth2) | Use when enterprise requires it |
| **Pipedrive** | REST API (API key) | Lightweight; good for solo operators |
| **Notion** | Notion API | Fallback for teams not using a CRM |

Active CRM: **[TO BE CONFIGURED — set in `campaign.md` per campaign]**

Field mapping spec: `docs/architecture/crm-integration-spec.md`.

## Analytics & Reporting

| Tool | Use | Notes |
| ---- | --- | ----- |
| **Cloudflare Analytics** | Worker invocation counts, error rates | Free; built-in |
| **Custom campaign logs** | Per-send metrics (opens, replies, bounces) | Written to `analytics/reports/` by the Worker |
| **Google Sheets / Notion** | Human-readable reporting | Optional; `analytics-lead` exports summaries here |

The `analytics-lead` agent reads `analytics/reports/[campaign]-report.md` as
the canonical metric source. External dashboards are supplementary.

## Spam & Deliverability Testing

| Tool | Use | Notes |
| ---- | --- | ----- |
| **Mail-tester.com** | Spam score (manual spot check) | Run once per new domain |
| **MXToolbox** | SPF/DKIM/DMARC validation | Use during `/check-deliverability` |
| **Google Postmaster Tools** | Domain reputation, spam rate | Requires verified sending domain; monitor weekly |
| **Glockapps** | Inbox placement testing across providers | Use when deliverability issues are suspected |

Thresholds: Gmail complaint rate must stay below 0.1% (bulk sender requirement).
The `/check-deliverability` skill runs MXToolbox-equivalent checks automatically.

## Adding a New Integration

1. Add the tool row to the relevant section above.
2. Note any credentials needed in the environment — store in `.dev.vars` (never committed).
3. If the tool requires a new Worker binding, add to `wrangler.toml` and document in `docs/architecture/`.
4. Update the `ops-lead` agent definition if the integration affects send infrastructure.
