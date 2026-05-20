# Feature Context: Approval Routing

## Feature Brief

**Problem:** Operations teams need workflows where approval routing changes based on the value, department, or requester of a request. Currently, all approvals go to the same person regardless of context — causing bottlenecks and workarounds.

**Solution:** Allow workflow builders to define conditions (e.g., "if amount > $10,000, route to CFO") that dynamically select the next approver in a routing sequence.

**Target user:** Marcus (Operations Manager)
**Stage:** Active Development (Sprint 15)

## Overview
Approval Routing enables Operations Managers to define multi-step approval chains
for procurement, headcount, and expense workflows. Currently in Active Development.
  
  ## Key Decisions Made
  - Routing logic is condition-based, not role-based (locked in engineering sprint 14)
  - Max chain depth: 8 levels (legal requirement per compliance team)
  - Mobile approval UI is out of scope for v1
  
  ## Open Questions
  - Should we notify stakeholders mid-chain, or only at completion?
  - What happens when an approver is OOO? (Escalation logic not designed yet)

  ## Files
  - features/approval-routing/prd-draft.md
  - features/approval-routing/user-stories.md
  - features/approval-routing/research-notes.md
