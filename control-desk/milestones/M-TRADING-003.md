---
id: M-TRADING-003
record_type: milestone
project_id: sts-manual-trading-research-education
milestone_id: M-TRADING-003
created_at: 2026-12-11
updated_at: 2026-12-11
status: completed
current_stage: completed
risk_level: low
approval_id: APP-03
risk_id: RSK-01
verification_id: EV-03
next_milestone_id: M-TRADING-004
---

# Milestone Record: M-TRADING-003

## Identification

- Project: sts-manual-trading-research-education
- Milestone ID: M-TRADING-003
- Milestone title: Planning Phase Curriculum Study — Module 06 (Trade Planning and Execution, LR-007) and Module 07 (Risk Management, LR-008)
- Date opened: 2026-12-11
- Date completed: 2026-12-11
- Owner: AI Assistant / Gemini
- Accountable human: Human operator
- Current stage: Completed
- Status: Completed
- Risk level: Low
- Last state transition: Approved -> Completed
- Current next permitted action: Secure explicit human commit/push approval for `M-TRADING-003` artifacts, then proceed to `M-TRADING-004` (Module 08 Trading Psychology `LR-009` and Module 09 Journaling and Strategy Testing `LR-010`).

### Linked records

- Prior milestone ID: M-TRADING-002 (`completed`, commit `d2c0ff8`)
- Approval record ID: APP-03 (`control-desk/approvals/APP-03.md`)
- Risk record ID: RSK-01 (`control-desk/risks/RSK-01.md` — ongoing governance enforcement)
- Verification/evidence record ID: EV-03 (`control-desk/evidence/EV-03.md`)
- Git checkpoint: Pending explicit human commit/push approval for `M-TRADING-003` files (`CURRICULUM.md`, `LEARNING-JOURNAL.md`, `control-desk/historical-inventory.md`, `control-desk/approvals/APP-03.md`, `control-desk/evidence/EV-03.md`, `control-desk/milestones/M-TRADING-003.md`, `learning/module-06-trade-planning-and-execution.md`, `learning/module-07-risk-management.md`).
- Next milestone ID: M-TRADING-004

### Control health

- Scope: Validated
- Approval: Validated (`APP-03`)
- Risks: Mitigated (`RSK-01` controls active)
- Acceptance criteria: Validated (verified in `EV-03` Checks 1–3)
- Evidence: Validated (`EV-03`)
- Verification: Verified (`EV-03`)
- Recovery: Validated
- Git state: Working tree updates ready for human-approved commit and push

## 1. Mission

Complete the Planning Phase curriculum modules—Module 06 (`LR-007`: Trade Planning and Execution) and Module 07 (`LR-008`: Risk Management)—translating `LR-001`–`LR-006` and `RES-001`–`RES-004` v1.0 into objective setup, trigger, dual-invalidation, no-trade, and portfolio risk rules prior to Control Gate 3 (`Planning -> Testing`).

## 2. Current State — Observe

- `M-TRADING-001` (`8e586a1`) and `M-TRADING-002` (`d2c0ff8`) are closed, satisfying Control Gate 1 and Control Gate 2 prerequisites.
- `learning/module-06-trade-planning-and-execution.md` (`LR-007`) and `learning/module-07-risk-management.md` (`LR-008`) are completed at `LEARNING` tier, synchronized across `CURRICULUM.md` (v0.5) and `LEARNING-JOURNAL.md`, and verified under `EV-03`.

## 3. Goal and Scope

### In scope
- Open `M-TRADING-003` and `APP-03` governance records.
- Draft and complete `learning/module-06-trade-planning-and-execution.md` (`LR-007`) with pre-trade planning templates, no-trade filters, and 3 worked EUR/USD pre-trade plans (including 1 explicit "NO-TRADE" pass).
- Draft and complete `learning/module-07-risk-management.md` (`LR-008`) covering fixed fractional risk, drawdown caps, correlation limits, and a 30-trade sequence simulation.
- Synchronize `CURRICULUM.md`, `LEARNING-JOURNAL.md`, `control-desk/historical-inventory.md`, and `EV-03.md`.

### Out of scope
- Promoting `CAND-01`–`CAND-04` to `TESTED` / `VALIDATED` prior to Module 09 empirical testing.
- Live order execution, automated bots, or any Git commit/push without explicit human approval.

## 4. Risks and Mitigation

- **Risk (`RSK-01`):** Treating illustrative Module 06 pre-trade plans or Module 07 simulations as live strategy performance proof, or bypassing explicit no-trade filters.
- **Mitigation:** Labeled all Module 06 and Module 07 artifacts strictly as `LEARNING`, included a deliberate "NO-TRADE" pass in `LR-007`, verified under `EV-03`, and enforced human commit/push approval gates.

## 5. Acceptance Criteria

- [x] `M-TRADING-003` and `APP-03` initialized under Control Desk governance (`EV-03` Check 1).
- [x] `learning/module-06-trade-planning-and-execution.md` (`LR-007`) completed and synchronized in `CURRICULUM.md` and `LEARNING-JOURNAL.md` (`EV-03` Check 2).
- [x] `learning/module-07-risk-management.md` (`LR-008`) completed and synchronized in `CURRICULUM.md` (v0.5) and `LEARNING-JOURNAL.md` (`EV-03` Check 3).
- [ ] Explicit human sign-off secured before Git commit/push.
