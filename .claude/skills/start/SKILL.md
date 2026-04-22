---
name: start
description: "First-time onboarding for Cold Outreach Studio — guides the user through the pipeline overview, review mode selection, and Cloudflare Email Service configuration, then hands off to /define-icp."
user-invocable: true
allowed-tools: Read, Glob, AskUserQuestion, Task
---

# /start

## Overview

First-time onboarding for Cold Outreach Studio. Walks the user through the full pipeline orientation, review mode selection, and Cloudflare Email Service configuration before handing off to the strategy phase.

## Phase 1: Welcome

Print a clear welcome message explaining the Cold Outreach Studio pipeline and what each phase produces:

- **Strategy**: Define your Ideal Customer Profile (ICP) and messaging pillars — who you are targeting and what you say to them
- **Research**: Source, enrich, and score prospects against the ICP to build a qualified list
- **Copy**: Write a multi-touch cold email sequence with subject lines, personalization hooks, and a single CTA per touch
- **Review**: Director gate checks for compliance, copy quality, and ICP fit before any email is sent
- **Execute**: Build the final deduplicated, suppression-checked send list and dispatch via Cloudflare Email Service
- **Optimize**: Track replies, unsubscribes, and bounce rates — iterate on sequence performance based on real data

Explain the send infrastructure: outbound emails are sent via **Cloudflare Email Service** (Cloudflare's transactional email API). This requires a domain onboarded to Cloudflare with Email Sending enabled and a verified from-address. No third-party ESP required.

## Phase 2: Review Mode

Use AskUserQuestion to ask:

> "Which review mode do you want?
> (1) full — all director gates active at every phase, slower but thorough
> (2) lean — only phase-transition gates, recommended for most campaigns
> (3) solo — no gates, maximum speed (use only if you trust all outputs)"

Accept the user's answer as a number (1, 2, or 3) or the words full/lean/solo.

Write the chosen mode as a single lowercase word (full, lean, or solo) to `production/review-mode.txt`. Create the `production/` directory if it does not exist.

Confirm the written value to the user: "Review mode set to [mode] and saved to production/review-mode.txt."

## Phase 3: Cloudflare Config Check

Use AskUserQuestion to ask:

> "Do you have a domain onboarded to Cloudflare with Email Sending enabled? (yes / no)"

**If yes**: Ask for the from-address they want to use (e.g. outreach@yourdomain.com). Then use Read to open `.claude/docs/technical-preferences.md`. Append a send infrastructure block at the bottom of the file under a heading `## Email Send Infrastructure` with the following fields:
- `From Address: [address]`
- `Provider: Cloudflare Email Service`
- `Configured: [today's date]`

Confirm the write to the user.

**If no**: Output the following setup instructions and tell the user to re-run `/start` after completing them:

1. Log in to the Cloudflare dashboard at dash.cloudflare.com
2. Select your domain (or add one if needed — a domain is required)
3. Navigate to **Email** → **Email Sending** → **Onboard Domain**
4. Follow the DNS verification steps Cloudflare provides (typically two TXT records)
5. Once the domain is verified, create a sending address under **Email Addresses**
6. Return here and re-run `/start` to continue setup

## Phase 4: Next Step

Tell the user:

> "Setup complete. Run `/define-icp` to begin the strategy phase and define your Ideal Customer Profile — the foundation every other phase depends on."
