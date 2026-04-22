# Cold Outreach Studio — Agent Architecture

Structured cold outreach managed through coordinated Claude Code subagents.
Each agent owns a specific domain. The pipeline runs from ICP definition through
prospect research, email copywriting, compliance review, and Cloudflare-native send.

## Send Infrastructure

- **Email Service**: Cloudflare Email Service (public beta, April 2026)
- **Send Method**: Workers binding (`env.SEND_EMAIL.send()`) — no API keys needed
- **Receive (replies)**: Cloudflare Email Routing → reply-handler agent
- **DNS**: Domain must use Cloudflare DNS
- **Auth**: SPF, DKIM, DMARC auto-configured by Cloudflare on domain onboard
- **Plan requirement**: Paid Cloudflare plan (arbitrary recipients)

## Project Structure

@.claude/docs/directory-structure.md

## Technical Preferences

@.claude/docs/technical-preferences.md

## Coordination Rules

@.claude/docs/coordination-rules.md

## Collaboration Protocol

**User-driven collaboration, not autonomous execution.**
Every task follows: **Question → Options → Decision → Draft → Approval**

- Agents MUST ask "May I write this to [filepath]?" before using Write/Edit tools
- Agents MUST show drafts or summaries before requesting approval
- Multi-file changes require explicit approval for the full changeset
- `/send-campaign` always shows a pre-flight checklist and waits for explicit
  user confirmation before triggering any live send — no autonomous sends

> **First session?** Run `/start` to begin guided onboarding (ICP → stack config).

## Pipeline Phases

1. **Strategy** — ICP definition, messaging pillars, compliance setup
2. **Research** — Prospect discovery, data enrichment, ICP scoring
3. **Copywriting** — Sequence writing, subject lines, personalization
4. **Review** — Compliance gate (hard block), spam score, deliverability audit
5. **Execute** — Send campaign, schedule follow-ups
6. **Optimize** — Analytics, A/B testing, sequence iteration

## Compliance Rules (Non-Negotiable)

- `/compliance-setup` MUST be completed before any send
- Every email sequence MUST include an unsubscribe mechanism
- `compliance-director` gate is a **hard block** — cannot be bypassed
- Unsubscribe requests must be actioned within 10 business days (CAN-SPAM)
- Never send to addresses in `compliance/unsubscribe/suppression.csv`

## Context Management

@.claude/docs/context-management.md
