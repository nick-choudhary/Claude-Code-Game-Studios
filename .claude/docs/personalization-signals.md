# Personalization Signals

Research framework for the `data-enricher` agent and `icp-analyst`. Defines what
signals to collect during enrichment, how to find them, and how they map to ICP
scoring weights. Not a copywriting guide — personalization hooks are research
outputs used by the copywriting phase, not generated here.

Source: adapted from coreyhaines31/marketingskills personalization.md.

## Four Levels of Personalization

Used by `icp-analyst` to grade enriched prospects and assign tier weights.
Higher-level personalization requires higher-quality enrichment data.

| Level | What it is | Scoring implication |
| ----- | ---------- | ------------------- |
| **1 — Merge tags** | First name, company, title | Table stakes; no tier lift |
| **2 — Industry/segment** | Industry pain, trends, regulations | Enables Tier B personalization |
| **3 — Role-level** | Role-specific challenges, seniority | Enables Tier B/A personalization |
| **4 — Individual (gold standard)** | Specific, timely, prospect-unique observation | Required for Tier A |

A prospect without a Level 3+ hook should not be placed in Tier A regardless of
fit score — the sequence quality ceiling is capped by available enrichment data.

## Research Signal Stack

The `data-enricher` agent populates the `personalizationHook` column from these
signals. Ranked by conversion impact.

| Signal | Where to find it | ICP application |
| ------ | ---------------- | --------------- |
| **Recent funding** | Crunchbase, LinkedIn, press releases | Signals growth → hiring pain, stack changes, new budget |
| **Job postings** | LinkedIn Jobs, company careers page | Reveals current initiatives, team structure, stack choices |
| **Tech stack** | BuiltWith, Wappalyzer, HG Insights, Snov.io | Confirms tech-fit ICP signal; surfaces integration opportunities |
| **LinkedIn activity** | Prospect's posts, comments, reactions | Reveals priorities, pain language, recent wins |
| **Company news** | Google News, PR Newswire, company blog | M&A, product launch, leadership change, expansion |
| **Podcast/talks** | Google, YouTube, podcast apps | Reveals thought-leadership topics, stated priorities |
| **Website changes** | Manual review, Visualping alerts | Pricing restructure, new product pages, rebrand |
| **Org changes** | LinkedIn people search, 6sense | New executive hire, reorg, leadership gap |

### Signal Priority for Tier A Enrichment

For Tier A prospects (top ICP fit), the `data-enricher` should attempt signals
in this order and stop once a specific hook is found:

1. Funding or acquisition (highest relevance — always implies change)
2. Job postings in relevant function (team growth signal)
3. Tech stack match or gap
4. LinkedIn activity in the last 30 days
5. Company news in the last 90 days
6. Website pricing/product changes

If none found: flag the prospect as `enrichmentConfidence: low` in the enriched
CSV. The `score-prospects` phase treats low-confidence Tier A records as Tier B.

## The Four-Graphic Dimensions (Becc Holland)

The `icp-analyst` assigns ICP scores across four dimensions. Prospects strong in
all four score highest.

| Dimension | What it captures | ICP scoring fields |
| --------- | ---------------- | ------------------ |
| **Firmographic** | Company size, funding stage, industry, growth stage, revenue | companySize, fundingStage, industry, revenueRange |
| **Technographic** | Tech stack in use, tools being replaced, integration opportunities | techStackSignals |
| **Demographic** | Job title, seniority, department, tenure | title, seniority |
| **Psychographic** | Stated values, passions, beliefs, leadership style | triggerEvent, linkedinActivity |

Psychographic signals (what a prospect publicly cares about) are the
highest-impact dimension for reply rates. They are also the hardest to collect
at scale — reserve deep psychographic research for Tier A only.

## Signal Quality Standards

The `data-enricher` agent must follow these quality rules:

- **Specificity**: A hook must reference a verifiable, named fact. "I saw your
  LinkedIn profile" is not a hook. "Saw you recently posted about pipeline
  velocity at SaaStr" is.
- **Recency**: Funding rounds, news, and posts should be within 6 months.
  Events older than 12 months are stale and should not be used as triggers.
- **Relevance**: The hook must logically connect to the prospect's business
  situation. A recent rebrand is only a hook if the ICP's value proposition
  relates to brand, customer experience, or growth.
- **Verifiability**: Do not infer or fabricate. If a signal cannot be confirmed
  via a cited source, mark it as `enrichmentConfidence: low`.

## Enrichment Column Mapping

Required columns written by `data-enricher` to the enriched CSV:

| Column | Source signal(s) | Quality gate |
| ------ | ---------------- | ------------ |
| `companyDescription` | Company website, Crunchbase | Required for all records |
| `employeeCountVerified` | LinkedIn, Crunchbase | Required; flag if conflicting sources |
| `fundingStage` | Crunchbase, LinkedIn | Seed / Series A–D / Growth / Bootstrapped / Unknown |
| `recentNews` | Google News, press | Within 6 months; "None found" if absent |
| `techStackSignals` | BuiltWith, Wappalyzer, Snov | Comma-separated; "Unknown" if absent |
| `triggerEvent` | Any signal stack source | Specific event string or "None found" |
| `personalizationHook` | Best signal found | Level 3+ required for Tier A |
| `enrichmentConfidence` | Derived | `high` / `medium` / `low` |
