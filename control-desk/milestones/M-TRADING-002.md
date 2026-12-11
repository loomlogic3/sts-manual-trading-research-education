---
id: M-TRADING-002
record_type: milestone
project_id: sts-manual-trading-research-education
milestone_id: M-TRADING-002
created_at: 2026-12-11
updated_at: 2026-12-11
status: completed
current_stage: completed
risk_level: low
approval_id: APP-02
risk_id: RSK-01
verification_id: EV-02
next_milestone_id: M-TRADING-003
---

# Milestone Record: M-TRADING-002

## Identification

- Project: sts-manual-trading-research-education
- Milestone ID: M-TRADING-002
- Milestone title: Research Protocol Formalization (RES-001 to RES-004) and Module 05 Curriculum Study (LR-006)
- Date opened: 2026-12-11
- Date completed: 2026-12-11
- Owner: AI Assistant / Gemini
- Accountable human: Human operator
- Current stage: Completed
- Status: Completed
- Risk level: Low
- Last state transition: Approved -> Completed
- Current next permitted action: Secure explicit human commit/push approval for `M-TRADING-002` artifacts, then proceed to `M-TRADING-003` (Module 06 Trade Planning `LR-007` and Module 07 Risk Management `LR-008` under Control Gate 2 -> 3).

### Linked records

- Prior milestone ID: M-TRADING-001 (`completed`, commit `8e586a1`)
- Approval record ID: APP-02 (`control-desk/approvals/APP-02.md`)
- Risk record ID: RSK-01 (`control-desk/risks/RSK-01.md` — ongoing governance enforcement)
- Verification/evidence record ID: EV-02 (`control-desk/evidence/EV-02.md`)
- Git checkpoint: Pending explicit human commit/push approval for `M-TRADING-002` files (`RESEARCH-REGISTER.md`, `CURRICULUM.md`, `LEARNING-JOURNAL.md`, `learning/module-05-breakouts-and-retests.md`, `control-desk/historical-inventory.md`, `control-desk/approvals/APP-02.md`, `control-desk/evidence/EV-02.md`, `control-desk/milestones/M-TRADING-002.md`).
- Next milestone ID: M-TRADING-003

### Control health

- Scope: Validated
- Approval: Validated (`APP-02`)
- Risks: Mitigated (`RSK-01` controls active)
- Acceptance criteria: Validated (verified in `EV-02` Checks 1–3)
- Evidence: Validated (`EV-02`)
- Verification: Verified (`EV-02`)
- Recovery: Validated
- Git state: Working tree updates ready for human-approved commit and push

## 1. Mission

Establish objective, pre-committed measurement definitions (`RES-001` through `RES-004`) in `RESEARCH-REGISTER.md` before conducting Module 05 study (`LR-006`: Breakouts, False Breakouts, Pullbacks, and Retests) or any historical sampling, preventing definition drift and hindsight re-labeling.

## 2. Current State — Observe

- `M-TRADING-001` is closed (`8e586a1`) with `LR-001` through `LR-005` completed at `LEARNING` tier.
- `RESEARCH-REGISTER.md` contains locked v1.0 pre-committed protocol definitions for `RES-001` through `RES-004` (`HYPOTHESIS` tier).
- `learning/module-05-breakouts-and-retests.md` (`LR-006`), `CURRICULUM.md` (v0.3), and `LEARNING-JOURNAL.md` are aligned at `LEARNING` tier, satisfying Control Gate 2 analytical prerequisites.

## 3. Goal and Scope

### In scope
- Open `M-TRADING-002` and `APP-02` governance records.
- Lock pre-committed definitions for `RES-001` (swings/BOS/CHoCH), `RES-002` (zones, rejection vs. acceptance, 50% retracement, dual invalidation), `RES-003` (sweeps vs. breakouts and non-double-counting), and `RES-004` (EUR/USD cost and net expectancy baseline) in `RESEARCH-REGISTER.md`.
- Draft and complete `learning/module-05-breakouts-and-retests.md` (`LR-006`) and update `CURRICULUM.md` and `LEARNING-JOURNAL.md` using the locked `RES-001`–`RES-004` definitions.

### Out of scope
- Historical backtest profitability claims, live order execution, or automated trading scripts.
- Any Git commit or push without explicit human approval.

## 4. Risks and Mitigation

- **Risk (`RSK-01`):** Definition drift during Module 05 chart study (re-labeling failed breakouts as sweeps or vice versa after seeing the outcome) or premature strategy claims.
- **Mitigation:** Froze `RES-001`–`RES-004` v1.0 rules in `RESEARCH-REGISTER.md` prior to Module 05 study, maintained strict `HYPOTHESIS` / `LEARNING` evidence boundaries, and verified under `EV-02`.

## 5. Acceptance Criteria

- [x] `M-TRADING-002` and `APP-02` initialized under Control Desk governance (`EV-02` Check 1).
- [x] `RES-001` through `RES-004` pre-committed protocol definitions v1.0 locked in `RESEARCH-REGISTER.md` (`EV-02` Check 2).
- [x] `learning/module-05-breakouts-and-retests.md` (`LR-006`), `CURRICULUM.md` (v0.3), and `LEARNING-JOURNAL.md` completed using `RES-001`–`RES-004` terminology (`EV-02` Check 3).
- [ ] Explicit human sign-off secured before Git commit/push.
