# Manual Forex Strategy Library

Status: ACTIVE (Research Phase)  
Initiative: STS Manual Trading Research & Education  
Guiding Principle: Before you add power, add more control.

## Purpose & Governance

This library contains documented manual forex strategy candidates and their formal evaluation status.

An idea is never treated as a validated strategy merely because it looks convincing on historical charts, aligns across multiple timeframes, or produces an isolated profitable trade.

## Evidence Status Lifecycle

Every strategy record must carry exactly one status:

- `CONCEPT` — Early structural idea or market observation; rules are not yet measurable.
- `HYPOTHESIS` — Complete, objective rule set defined prior to testing; awaiting formal evaluation.
- `TESTED` — Evaluated across a defined sample with spread, commission, and slippage modeled; edge not yet confirmed.
- `VALIDATED` — Met pre-defined sample size, out-of-sample, drawdown, and net-expectancy criteria under human review.
- `RETIRED` — Superseded or falsified by recorded test evidence; preserved for institutional memory.

## Strategy Record Template

- **Strategy ID:** `STRAT-XXX`
- **Name:**
- **Version:** `0.1`
- **Evidence Status:** `CONCEPT` | `HYPOTHESIS` | `TESTED` | `VALIDATED` | `RETIRED`
- **Linked Research IDs:** `RES-XXX`
- **Linked Learning Records:** `LR-XXX`

### Market and Instrument Scope
*(Specify currency pairs and session windows.)*

### Timeframes and Roles
*(Specify higher-timeframe bias, structural timeframe, and entry refinement timeframe without double-counting correlated signals.)*

### Market Conditions Required
*(Trending, ranging, or post-sweep transition conditions.)*

### Setup Conditions
*(Objective structural and zone prerequisites.)*

### Entry Conditions
*(Exact trigger criteria, including candle-close vs. wick requirements.)*

### No-Trade Filters
*(Conditions that prohibit entry even if directional bias aligns, e.g., spread spikes, major news releases, missed retracements.)*

### Stop-Loss and Trade Invalidation Rules
*(Exact placement and price behavior that invalidates the individual trade.)*

### Directional Bias Invalidation Rules
*(Price behavior that invalidates the broader higher-timeframe thesis.)*

### Exit Conditions
*(Take-profit targets, partial management, or time/structure exits.)*

### Risk-Management Rules
*(Fixed fractional risk per trade, minimum reward-to-risk threshold, and daily/weekly drawdown caps.)*

### Known Limitations
*(Conditions under which the setup is expected to underperform or fail.)*

### Testing Method & Acceptance Criteria
*(In-sample vs. out-of-sample split, minimum sample size, and required net expectancy after costs.)*

### Results and Evidence References
*(Links to `RESEARCH-REGISTER.md`, `TRADE-JOURNAL.md`, and Control Desk evidence records.)*

### Changes Between Versions
*(Dated log of rule modifications and the empirical reason for each change.)*

---

## Initial Research Candidates

| Candidate ID | Candidate Theme | Prerequisite Modules | Current Status | Blocking Open Questions |
| :--- | :--- | :--- | :--- | :--- |
| `CAND-01` | Trend continuation after a pullback (e.g., ~50% retracement into structure/zone) | `LR-002`, `LR-003` | `PROMOTED -> STRAT-001` | Resolved in `RES-001`–`RES-004` v1.0; formal specification logged as `STRAT-001` v0.1 (`HYPOTHESIS`) |
| `CAND-02` | Breakout followed by a retest | `LR-002`, `LR-003`, `Module 05` | `CONCEPT` | Queued behind `STRAT-001` evaluation (`RES-001`–`RES-003` v1.0 available) |
| `CAND-03` | Failed breakout and potential reversal | `LR-003`, `LR-005`, `Module 05` | `CONCEPT` | Queued behind `STRAT-001` evaluation (`RES-002`–`RES-003` v1.0 available) |
| `CAND-04` | Market structure shift (MSS) after a liquidity sweep | `LR-002`, `LR-005` | `CONCEPT` | Queued behind `STRAT-001` evaluation (`RES-001`–`RES-003` v1.0 available) |

These candidates are exploratory research themes only—not trading recommendations or proven profitable systems.

---

## Formal Strategy Specifications

### STRAT-001 — H1 Trend Continuation Pullback into Structural Zone (M15 Confirmation)

- **Strategy ID:** `STRAT-001`
- **Name:** H1 Trend Continuation Pullback into Structural Zone (M15 Confirmation)
- **Version:** `0.1`
- **Evidence Status:** `HYPOTHESIS` (Pre-committed rule set; `Sample Size: 0`)
- **Linked Research IDs:** `RES-001`, `RES-002`, `RES-003`, `RES-004`, `RES-005`
- **Linked Learning Records:** `LR-001` through `LR-011`

#### Market and Instrument Scope
- **Instrument:** EUR/USD (`1` standard lot = `$10.00/pip`; `0.01` micro lot = `$0.10/pip`).
- **Execution Session Window (`RES-004`):** London and New York active overlap hours (`07:00 – 17:00 UTC`). Rollover (`21:00 – 23:00 UTC`) and Asian-session entries are excluded.

#### Timeframes and Roles
- **Monthly / Weekly (Macro Filter):** Identify major macro support/resistance barriers so setups are not entered directly into an opposing higher-timeframe wall.
- **H1 (Directional Bias & Zone Anchor):** Defines confirmed trend direction (`BOS` per `RES-001`), the `>= 50%` impulse retracement threshold (`RES-002`), and the body-to-wick support/resistance zone (`RES-002`).
- **M15 (Trigger & Trade Invalidation):** Provides rejection/structural confirmation inside or at the H1 zone and sets the structural stop-loss swing (`RES-001`, `RES-002`).
- **M5 (Optional Risk Refinement Only):** May refine stop placement **only** after H1 bias and M15 confirmation align, and never below the `8.0`-pip minimum stop guardrail (`RES-004`).
- **Non-Double-Counting Rule (`RES-003`):** Co-located H1 zones and `EQH`/`EQL` liquidity pools within `3.0` pips are logged as **1 composite barrier**, never as 2 independent confirmations.

#### Market Conditions Required
- Established directional H1 trend confirmed by at least one full-body-close `BOS` (`RES-001`):
  - **Bullish Trend:** Confirmed `HH` + `HL` sequence with a candle body close strictly above the prior confirmed `N=2` swing high (`SH`).
  - **Bearish Trend:** Confirmed `LH` + `LL` sequence with a candle body close strictly below the prior confirmed `N=2` swing low (`SL`).
- Ranging, choppy, or post-`CHoCH` transitional H1 markets are excluded until a new `BOS` establishes direction.

#### Setup Conditions
1. Following the confirmed H1 `BOS` impulse leg (`0%` origin to `100%` extreme), price initiates a corrective pullback without triggering an H1 `CHoCH` (`RES-001`).
2. The pullback reaches or exceeds the **`50%` retracement level** of the confirmed H1 impulse leg (`RES-002`):
   - Bullish leg (`Low` to `High`): pullback trades at or below `High - 0.50 * (High - Low)`.
   - Bearish leg (`High` to `Low`): pullback trades at or above `Low + 0.50 * (High - Low)`.
3. Price enters an unmitigated H1 body-to-wick support zone (for longs) or resistance zone (for shorts) constructed per `RES-002` (`4 – 15` pips standard thickness; zones `> 20` pips excluded).

#### Entry Conditions
1. Price trades into the H1 zone (`RES-002`) during `07:00 – 17:00 UTC` without triggering H1 or M15 acceptance (`>= 2` consecutive M15 closes or `1` H1 body close beyond the outer zone boundary).
2. **M15 Confirmation Trigger (`RES-001` / `RES-002`):** Either:
   - **Option A (Zone Rejection Close):** M15 prints a reversal candle closing back outside the H1 zone's inner boundary in the H1 trend direction; **OR**
   - **Option B (M15 Micro-`CHoCH`):** M15 prints a full candle body close breaking the most recent internal counter-trend `N=2` swing (`LH` for longs; `HL` for shorts) in the H1 trend direction.
3. Entry is executed on the close of the qualifying M15 confirmation candle (no blind limit orders on initial zone touch).

#### No-Trade Filters
Disqualify the setup immediately if **any** veto condition applies (`LR-007` / `RES-004`):
- **Outside Active Session:** Trigger candle closes outside `07:00 – 17:00 UTC` or inside `21:00 – 23:00 UTC` rollover.
- **Spread Spike:** Live EUR/USD spread exceeds `1.5` pips at trigger close.
- **Tier-1 News Blackout:** Within `30` minutes prior to or `15` minutes after scheduled FOMC, NFP, US CPI, or ECB rate releases.
- **Stop-Loss Friction Violation (`RES-004`):** Required structural stop-loss distance is less than `8.0` pips (where `2.0` pips round-turn friction equals `>= 25%` of `1R` risk).
- **Insufficient Net Reward-to-Risk:** Net R:R to the primary H1 structural target after deducting `2.0` pips round-turn friction (`RES-004`) is less than `1.8R`.
- **Extended Trigger / Chasing:** The M15 confirmation candle closes more than `50%` of the way from the H1 zone to the primary H1 target.

#### Stop-Loss and Trade Invalidation Rules
- **Long Stop-Loss:** Placed `2.0` pips below the lower of (a) the M15 pullback swing low or (b) the outer lower boundary of the H1 support zone (`RES-002`).
- **Short Stop-Loss:** Placed `2.0` pips above the higher of (a) the M15 pullback swing high or (b) the outer upper boundary of the H1 resistance zone (`RES-002`).
- **Trade Invalidation:** Triggered immediately upon stop-loss hit or M15 acceptance (`>= 2` consecutive closes) beyond the outer H1 zone boundary (`RES-002`). No widening stops or averaging down.

#### Directional Bias Invalidation Rules
- **H1 Directional Bias Invalidation (`RES-001` / `RES-002`):** Triggered **only** if H1 closes a full candle body beyond the protected H1 `HL` (in a bullish trend) or protected H1 `LH` (in a bearish trend), confirming an H1 `CHoCH`. If H1 bias remains intact after a single M15 stop-out, at most **one** fresh re-entry attempt is permitted on a new valid M15 trigger.

#### Exit Conditions
- **Primary Take-Profit (`TP1` — Full Exit in v0.1 Baseline):** Placed `2.0` pips ahead of the opposing H1 impulse swing extreme (`100%` origin of the pullback—the prior H1 `SH` for longs or H1 `SL` for shorts) or the nearest opposing H1 zone boundary, whichever is closer.
- **Break-Even Rule:** Move stop-loss to entry price (`+0.2` pips buffer) once price reaches `+1.5R` unrealized profit; no manual early exits before `TP1` or stop-loss unless a scheduled Tier-1 news blackout approaches within `15` minutes.

#### Risk-Management Rules
- **Fixed Fractional Risk (`LR-008`):** Risk `1.0%` of current account equity per trade (`0.5%` optional during initial calibration).
- **Circuit Breakers (`LR-008`):** Halt trading for the UTC day upon hitting `2.0%` daily loss; halt for the trading week upon hitting `5.0%` weekly loss.
- **Correlated Exposure Cap (`LR-008`):** Maximum `1.5%` aggregate open risk across pairs sharing USD or EUR exposure.
- **Standardized Cost Deduction (`RES-004`):** Deduct `2.0` pips round-turn friction (`1.0` pip spread + `0.7` pip commission equivalent + `0.3` pip slippage) on every evaluated trade.

#### Known Limitations
- Underperforms during tight multi-day H1 consolidations where `N=2` swing breaks represent range edges rather than sustained trends.
- Waiting for an M15 body-close trigger forfeits V-shaped reversals that bounce sharply off the H1 zone without pausing.
- High-impact macro releases can gap through structural stops with slippage exceeding the `0.3`-pip baseline assumption.

#### Testing Method & Acceptance Criteria
- **Linked Protocol:** `RES-005` (`RESEARCH-REGISTER.md`).
- **Sample Structure (`LR-010`):** Total `N = 60` qualifying setups evaluated via blind bar-by-bar historical replay / forward demo on EUR/USD (`35` in-sample discovery setups + `25` held-out out-of-sample validation setups evaluated once with frozen v0.1 rules).
- **Minimum Criteria to Advance from `TESTED` to `VALIDATED`:**
  1. Net expectancy after `RES-004` costs of at least `+0.20R` across both the `35`-trade in-sample set and the `25`-trade out-of-sample set.
  2. Maximum peak-to-trough drawdown of `10.0%` or less at `1.0%` fixed fractional risk.
  3. Rule adherence rate of at least `90%` across `TRD-001` through `TRD-060` in `TRADE-JOURNAL.md`.
  4. Explicit human review and Control Desk verification.

#### Results and Evidence References
- **Status:** `HYPOTHESIS` (`Sample Size: 0` — not yet tested).
- **References:** `RESEARCH-REGISTER.md` (`RES-001`–`RES-005`), `TRADE-JOURNAL.md` (pending `TRD-001`–`TRD-060`), `LR-001`–`LR-011`.

#### Changes Between Versions
- **`v0.1` (`2026-12-11`):** Initial pre-committed `HYPOTHESIS` specification promoted from `CAND-01`, locked to `RES-001`–`RES-004` v1.0 definitions.
