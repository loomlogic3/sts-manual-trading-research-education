# LR-009 — Trading Psychology

**Record ID:** LR-009  
**Module:** 08 — Trading Psychology  
**Date:** 2026-12-11  
**Evidence status:** LEARNING  
**Linked Governance Templates:** `TRADE-JOURNAL.md`, `LEARNING-JOURNAL.md`, `templates/trade-record.md`  
**Initiative:** STS Manual Trading Research & Education  

## 1. Learning objective

Recognize and interrupt the four primary behavioural failure modes in manual trading—Fear of Missing Out (FOMO), revenge trading, execution hesitation, and post-win overconfidence—and separate **process quality** (rule adherence) from **outcome quality** (win or loss) inside `TRADE-JOURNAL.md`.

## 2. Core concepts

### 2.1 Process quality vs. outcome quality (the 2x2 evaluation matrix)

Under uncertainty, individual trade outcomes contain random noise (`LR-001`, `LR-008`). Evaluating decisions solely by P&L reinforces dangerous habits:

| | **Followed Pre-Committed Rules** | **Violated Rules / Impulsive Entry** |
| :--- | :--- | :--- |
| **Winning Trade** | **Good Process / Good Outcome:** Reinforce rule execution; do not increase size prematurely. | **Bad Process / Good Outcome (Dangerous):** Market rewarded an undisciplined entry; log as a `Rule violation` in `TRADE-JOURNAL.md`. |
| **Losing Trade** | **Good Process / Normal Variance:** Expected cost of doing business (`1R` capped loss); review calmly without tweaking rules mid-sample. | **Bad Process / Bad Outcome:** Double failure (rule breach + capital loss); trigger mandatory cooling-off pause. |

### 2.2 The four behavioural triggers and structural circuit breakers

1. **Fear of Missing Out (FOMO / Chasing):**
   - *Trigger:* Watching price break out or move strongly away from a zone without waiting for M15 confirmation (`LR-002`, `LR-006`).
   - *Control:* Enforce the `LR-007` anti-chasing filter—if price has already traveled `> 50%` toward the primary H1 target without a trigger, the setup is automatically marked **Missed / No-Trade**.
2. **Revenge Trading:**
   - *Trigger:* Immediate urge to re-enter after a stop-out (`-1.0R`) to erase a red day.
   - *Control:* Enforce the `LR-008` `2.0%` daily loss circuit breaker plus a mandatory `30`-minute screen-away cooling period after any two consecutive losses.
3. **Hesitation / Analysis Paralysis:**
   - *Trigger:* Skipping valid, pre-planned triggers (`PLAN-EX-01` / `PLAN-EX-02` style) immediately after a drawdown streak due to fear of taking another normal `-1.0R` loss.
   - *Control:* Pre-write all 5 plan components (`LR-007`) before the trigger candle closes and keep risk small (`0.5% – 1.0%` per `LR-008`) so every valid setup is emotionally affordable.
4. **Post-Win Overconfidence:**
   - *Trigger:* Doubling lot size, ignoring no-trade filters (such as rollover spread or news blackouts), or treating 3–5 wins as proof of mastery.
   - *Control:* Lock position sizing to fixed fractional rules (`LR-008`) and require full `N >= 50` statistical sample completion (`RESEARCH-REGISTER.md`) before changing any parameter.

### 2.3 Behavioural tagging in `TRADE-JOURNAL.md`

Every `REPLAY`, `DEMO`, or `FORWARD-TEST` record in `templates/trade-record.md` must explicitly log:
- **Rule Adherence Classification:** `Followed plan completely` | `Minor deviation` | `Rule violation` (with exact reason).
- **Preceding Context Tag:** Note whether the trade followed a win, a loss, a missed setup, or a multi-day idle stretch so emotional patterns become visible across 20–50 trades.

## 3. Practical exercise — behavioural audit protocol

**Exercise Objective:** Apply a 4-question behavioural audit to every logged demo/replay trade block (every 10 trades):
1. How many trades were marked `Followed plan completely` regardless of win/loss?
2. Did any entry occur within 30 minutes of a stop-out or a missed move (`FOMO` / `Revenge` check)?
3. Were all `LR-007` no-trade filters (`07:00–17:00 UTC`, `<= 1.5`-pip spread, `>= 8.0`-pip stop, news blackout) respected 100% of the time?
4. Did position risk stay strictly within `LR-008` caps (`<= 1.0%` per trade, `2.0%` daily, `5.0%` weekly)?

**Exercise status:** Audit protocol defined (`LEARNING`); ready to be applied directly to live/demo journal blocks in Module 09 (`LR-010`).

## 4. Evidence and limitations

Evidence used for this learning record:

- Risk and expectancy foundations from `LR-001`, `LR-007`, and `LR-008`.
- Trade-logging governance in `TRADE-JOURNAL.md` and `templates/trade-record.md`.

Limitations:

- Written behavioural checklists prevent casual mistakes during calm study, but emotional pressure only surfaces under real-time uncertainty; strict adherence must be verified across actual `DEMO` / `FORWARD-TEST` journal entries in Module 09.

## 5. Next step

Proceed to **Module 09 — Journaling and Strategy Testing (`LR-010`)** to establish the exact protocol for converting a candidate (`CAND-01`–`CAND-04`) into a formal `STRAT-001` `HYPOTHESIS` and evaluating it with in-sample vs. out-of-sample discipline.

**STS learning principle:** You cannot control whether the next valid setup wins or loses; you have 100% control over whether you follow your rules.
