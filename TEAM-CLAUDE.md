# Meridian — Team PM Context

## Company Shared Context
Meridian builds workflow orchestration software for mid-market operations teams (50–500 employees).
ARR: $4.2M | Growth: 80% YoY | Customers: 142 | Stage: Series B

Core value prop: Replace manual approval chains, escalations, and reporting with automated
workflows that connect existing SaaS tools.

## Shared Terminology (enforce across all PM docs)
- "Workflow node" — individual step (never "block", "action", or "step")
- "Connector" — external tool integration (never "plugin" or "integration")
- "Orchestration run" — one complete workflow execution
- "ORR" — Orchestration Run Rate (core engagement metric)
- "Routing sequence" — ordered list of approvers in a conditional workflow
- "Trigger" — event that starts a workflow (not "webhook" unless technical context)

## Company OKRs (Q2 2026)
1. Accelerate time-to-value for enterprise customers
   - Reduce median activation time from 14 days to 7 days
   - Increase 30-day workflow creation rate from 60% to 85%
2. Reach $5M ARR by June 30
3. Launch 3 enterprise connector templates by June 30
4. SOC 2 Type II compliance audit by August

## Cross-PM Stakeholder Map

| Name | Role | Key Motivation | Framing Rule |
|------|------|----------------|-------------|
| Dev Kapoor | CEO | Revenue + growth speed | Lead with ARR or customer count; open with the number, max 3 sentences async, details in thread |
| Tara Novak | CTO | Engineering velocity, low debt | Frame in effort and risk |
| James Whitfield | CFO | ROI, burn efficiency | Lead with payback period |
| Priya Singh | Head of Design | User evidence | Show research before solutions |
| Rohan Mehta | Head of Sales | Deal velocity | Frame in "closes deals" or "removes objections" |

## Primary Users

### Olivia — VP of Operations (Buyer)
- Pain: 4 hours/week compiling status reports manually
- Goal: Real-time operational visibility without chasing people
- Success metric: Manual reporting time drops 80%

### Marcus — Operations Manager (End User)
- Pain: 15+ active workflows in spreadsheets that break constantly
- Goal: One place to build, monitor, and fix all operational workflows
- Success metric: Workflow creation time drops from 2 days to 2 hours

## Cross-PM Process Rules
- PRDs must include a "What we're NOT building" section
- Every feature shipped needs a success metric defined before launch
- Use RICE for prioritization — include scores in roadmap decisions
- Research must be sourced — no "users want X" without evidence
- All generated outputs saved to CLAUDE-OUTPUTS/

## PM Squad Map
- Platform (workflow builder core): [Name]
- Integrations (connectors and API): [Name]
- Enterprise (SSO, audit, admin): [Name]
- Growth (activation, onboarding, retention): [Name]

## Shared File Locations
- User research: /research/interviews/
- Analytics: /analytics/exports/
- Project outputs: /CLAUDE-OUTPUTS/
- Course lessons: /module-[n]/
