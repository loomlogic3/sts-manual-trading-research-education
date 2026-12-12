---
id: M-TRADING-006
record_type: milestone
project_id: sts-manual-trading-research-education
milestone_id: M-TRADING-006
created_at: 2026-12-12
updated_at: 2026-12-12
status: completed
current_stage: completed
risk_level: low
approval_id: APP-06
risk_id: RSK-01
verification_id: EV-06
next_milestone_id: M-TRADING-007
---

# Milestone Record: M-TRADING-006

## Identification

- Project: sts-manual-trading-research-education
- Milestone ID: M-TRADING-006
- Milestone title: Pre-Committed Sample Partitioning & Journal Infrastructure for STRAT-001 v0.1 (`RES-005`)
- Date opened: 2026-12-12
- Date completed: 2026-12-12
- Owner: AI Assistant / Gemini
- Accountable human: Human operator
- Current stage: Completed
- Status: Completed
- Risk level: Low
- Last state transition: Approved -> Completed
- Current next permitted action: Secure explicit human commit/push approval for `M-TRADING-006` files, then begin blind bar-by-bar EUR/USD replay logging (`TRD-001` onward) under `M-TRADING-007`.

### Linked records

- Prior milestone ID: M-TRADING-005 (`completed`, commit `1d94627`)
- Approval record ID: APP-06 (`control-desk/approvals/APP-06.md`)
- Risk record ID: RSK-01 (`control-desk/risks/RSK-01.md`)
- Verification/evidence record ID: EV-06 (`control-desk/evidence/EV-06.md`)
- Next milestone ID: M-TRADING-007

## 1. Mission

Lock the EUR/USD in-sample (`2025-01-02` to `2025-12-31`, `N = 35`) and blind out-of-sample (`2026-01-02` to `2026-11-30`, `N = 25`) replay date windows in `RESEARCH-REGISTER.md` (`RES-005`) and initialize the master tracking tables in `TRADE-JOURNAL.md` before viewing any test bars.

## 2. Acceptance Criteria

- [x] `RES-005` Data Source and Period updated in `RESEARCH-REGISTER.md` prior to chart replay (`EV-06` Check 1).
- [x] `TRADE-JOURNAL.md` updated with sample progress, trade index tables, and `NO-TRADE` veto counters (`EV-06` Check 2).
- [x] `APP-06.md`, `EV-06.md`, `M-TRADING-006.md`, and `control-desk/historical-inventory.md` synchronized.
- [ ] Explicit human sign-off secured before Git commit/push.
