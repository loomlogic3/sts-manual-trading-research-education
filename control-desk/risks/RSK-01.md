---
id: RSK-01
record_type: risk
project_id: sts-manual-trading-research-education
milestone_id: M-TRADING-001
created_at: 2026-12-11
updated_at: 2026-12-11
risk_level: low
status: mitigated
---

# Risk Record: RSK-01

## Provenance Note

- `RSK-01` appeared as an unlinked historical reference in `M-TRADING-001.md` when the Control Desk was initialized on `2026-12-02`, with its substantive risk and mitigation documented inline in `M-TRADING-001.md` Section 4.
- This standalone record formalizes `RSK-01` on `2026-12-11` without claiming an earlier standalone file existed.

## Identification

- **Project:** sts-manual-trading-research-education
- **Milestone ID:** M-TRADING-001
- **Risk ID:** RSK-01
- **Title:** Uncontrolled documentation drift, evidence overclaiming, and unauthorized repository mutations
- **Owner:** AI Assistant / opencode
- **Accountable Human:** Human operator
- **Risk Level:** Low
- **Status:** Mitigated (controls active and verified under `EV-01`)

## Risk Description

- Mixing `LEARNING` observations with `TESTED` or `VALIDATED` claims, allowing documentation drift across governance/template files, or executing Git commits/pushes without explicit human authorization.

## Controls & Mitigation

1. **Evidence Tier Enforcement:** Strict separation of `LEARNING`, `RESEARCH`, `TESTED`, and `VALIDATED` claims across all root governance files, journals, and learning records (`96ff79f`).
2. **Template & Schema Parity:** Standardized `templates/learning-record.md` and `templates/trade-record.md` aligned with journal headers and Control Desk frontmatter (`b0a96a4`).
3. **Scoped Verification:** Bounded verification checks recorded in `EV-01.md` (`Check 1` through `Check 4`), explicitly noting limitations such as post-reaction chart observation in `LR-003`.
4. **Human Approval Gate:** Zero `git add`, `git commit`, or `git push` commands executed or suggested for execution without explicit human sign-off (`APP-01`).

## Resolution Status

- **Status:** Mitigated and closed for `M-TRADING-001` (`2026-12-11`). Ongoing enforcement continues under subsequent milestones (`M-TRADING-002`).
