---
name: check-deliverability
description: "Audits domain deliverability: Cloudflare Email Service DNS config, spam score assessment, domain reputation check, and warm-up status."
argument-hint: "[domain]"
user-invocable: true
allowed-tools: Read, Glob, Write, Edit, Bash, AskUserQuestion, Task
---

# /check-deliverability

## Overview
Audits the sending domain's deliverability posture by verifying DNS authentication records, checking warm-up status, and assessing spam score risk. Produces a deliverability report and issues either a DELIVERABLE or BLOCKED status.

## Phase 1: Load From-Domain Config
Read `.claude/docs/technical-preferences.md` to get the configured from-domain. If no domain is configured and one was passed as an argument, use the argument value. If neither is available, ask the user: "What sending domain should be audited?"

## Phase 2: Cloudflare Email Service Verification
Ask the user to confirm two things before proceeding:
1. "Is this domain onboarded in the Cloudflare Email Routing or Email Workers dashboard at dash.cloudflare.com → [your domain] → Email?"
2. "Has Cloudflare auto-configured SPF, DKIM, and DMARC for this domain? You can verify under DNS → Records in the Cloudflare dashboard — look for TXT records containing 'v=spf1', 'v=DKIM', and 'v=DMARC1'."

Wait for user confirmation before continuing.

## Phase 3: DNS Deliverability Checklist
Spawn `deliverability-specialist` (via Task) to produce a structured checklist covering:
- SPF record present and valid (v=spf1 include:... ~all)
- DKIM record present and valid (v=DKIM1 with public key)
- DMARC record present with at minimum p=none policy
- MX records correctly configured for the domain
- Sending domain age (new domains under 6 months carry higher risk)
- Current warm-up status (cold, warming, warmed)

Collect all checklist results before proceeding.

## Phase 4: Warm-Up Status Check
Ask the user: "Has this domain been warmed up? If yes, what is the current daily send volume you have reached? If no, reply 'not started'."

Record the answer. If the domain has not been warmed up, flag this as a risk and recommend running `/warm-domain [domain] [target-volume]` before sending.

## Phase 5: Write Deliverability Report
Write `campaigns/active/[campaign-id]/deliverability-report.md` with all findings from Phases 2–4, including:
- Domain audited
- Date of audit
- DNS checklist results (pass/fail per item)
- Warm-up status and current daily volume
- Overall risk assessment

## Phase 6: Gate Decision
If any critical issues were found (SPF missing, DKIM missing, domain not warmed, MX misconfigured):
- Output status: **BLOCKED**
- List each critical issue with the specific fix required
- Do not suggest proceeding to send

If all critical checks pass:
- Output status: **DELIVERABLE**
- Suggest the user run `/send-campaign [campaign-id]` as the next step
