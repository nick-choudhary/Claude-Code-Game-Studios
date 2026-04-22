# Directory Structure

```text
/
├── CLAUDE.md                    # Master configuration
├── README.md                    # Project overview
├── .gitignore                   # Ignores secrets, PII logs, session state
├── .claude/                     # Agent definitions, skills, hooks, rules, docs
│   ├── settings.json            # Hook wiring, permission allow/deny lists
│   ├── statusline.sh            # Single-line status bar
│   ├── agents/                  # 17 agent definition files
│   ├── skills/                  # 22 skill directories (one SKILL.md each)
│   ├── hooks/                   # 8 bash hook scripts
│   ├── rules/                   # Path-scoped data and code standards
│   └── docs/                    # Internal documentation
├── campaigns/                   # Campaign configurations and state
│   ├── sandbox/                 # Test campaigns (never live sends)
│   └── active/                  # Live campaign configs and logs
│       └── [campaign-id]/
│           ├── campaign.md          # Campaign brief and config
│           ├── send-schedule.md     # Timing, throttle, follow-up rules
│           ├── send-list.csv        # Final clean prospect list for this send
│           ├── compliance-gate.txt  # "APPROVED" + timestamp from compliance-director
│           ├── deliverability-report.md
│           └── state.md             # status=, phase=, sendStarted=, totalProspects=
├── prospects/                   # Prospect data pipeline
│   ├── raw/                     # [campaign]-raw.csv (prospect-researcher output)
│   ├── enriched/                # [campaign]-enriched.csv (data-enricher output)
│   └── scored/                  # [campaign]-scored.csv (icp-analyst output)
├── sequences/                   # Email sequence templates
│   ├── templates/               # Reusable sequence templates per campaign
│   └── active/                  # Sequences deployed to live campaigns
├── compliance/                  # Legal and compliance documents
│   ├── compliance-setup.md      # Framework, sender address, unsubscribe method
│   └── unsubscribe/
│       └── suppression.csv      # Master suppression list (email, dateAdded, reason)
├── analytics/                   # Campaign analytics and reports
│   └── reports/                 # [campaign]-report.md, ab-[id].md
├── workers/                     # Cloudflare Worker source code
│   └── src/
│       ├── send-worker.ts       # Main send Worker (env.SEND_EMAIL binding)
│       └── reply-worker.ts      # Inbound reply handler (Email Routing)
├── design/                      # Strategy documents
│   ├── icp/                     # icp.md — Ideal Customer Profile
│   ├── pillars/                 # pillars.md — Messaging pillars and value angles
│   └── personas/                # Buyer persona profiles
├── docs/                        # Technical documentation
│   └── architecture/            # ADRs, CRM integration spec, warm-up schedule
└── production/                  # Session state and sprint tracking
    ├── review-mode.txt          # full / lean / solo
    ├── stage.txt                # Current pipeline phase (written by /gate-check)
    ├── compliance-gate.txt      # Global compliance setup status
    ├── session-state/           # active.md (gitignored — file-backed memory)
    └── session-logs/            # agent-audit.log, compaction-log.txt (gitignored)
```
