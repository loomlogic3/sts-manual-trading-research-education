# LR-010 — Journaling and Strategy Testing

**Record ID:** LR-010  
**Module:** 09 — Journaling and Strategy Testing  
**Date:** 2026-12-11  
**Evidence status:** LEARNING  
**Linked Research IDs:** RES-001, RES-002, RES-003, RES-004  
**Linked Governance Templates:** `STRATEGY-LIBRARY.md`, `RESEARCH-REGISTER.md`, `TRADE-JOURNAL.md`, `templates/trade-record.md`  
**Initiative:** STS Manual Trading Research & Education  

## 1. Learning objective

Establish an institutional-grade manual strategy testing workflow—converting a `CONCEPT` candidate into a pre-committed `HYPOTHESIS` (`STRAT-XXX`), separating in-sample discovery from out-of-sample validation, logging every trade (including losses and rule violations) in `TRADE-JOURNAL.md`, and evaluating net expectancy after costs (`RES-004`) without curve-fitting.

## 2. Core concepts

### 2.1 Strategy lifecycle promotion gates (`STRATEGY-LIBRARY.md`)

No strategy candidate may skip evidence tiers:

1. **`CONCEPT` -> `HYPOTHESIS` (`STRAT-XXX` v0.1):**
   - Requires complete, unambiguous rules for market scope, timeframes, setup conditions, entry trigger, no-trade filters, dual invalidation, exit targets, and risk caps—all anchored to pre-committed definitions (`RES-001`–`RES-004`).
   - Logged in `STRATEGY-LIBRARY.md` and `RESEARCH-REGISTER.md` **before** inspecting test outcomes (`Pre-Commitment` standard).
2. **`HYPOTHESIS` -> `TESTED`:**
   - Requires completing a pre-defined historical replay / demo sample (minimum **`N >= 50` qualifying setups** across distinct market regimes) with full `RES-004` cost accounting (`2.0` pips round-turn friction) and zero hindsight rule edits mid-sample.
   - Reaching `TESTED` means the sample has been audited honestly—**not** that the strategy is profitable.
3. **`TESTED` -> `VALIDATED` (or `RETIRED`):**
   - Advancing to `VALIDATED` requires positive net expectancy ($E_{\text{net}} > 0$) across both **in-sample** and **out-of-sample** windows, acceptable maximum drawdown within `LR-008` risk limits, high rule-adherence rate (`>= 90%`), and explicit human review.
   - If net expectancy is negative or collapses out-of-sample, the strategy is marked **`RETIRED`** (or revised as a new version `v0.2` tested on fresh out-of-sample data) and preserved for institutional memory.

### 2.2 In-sample vs. out-of-sample separation (anti-curve-fitting)

- **In-Sample Window (Rule Discovery / Calibration — ~60–70% of data):** Used to verify that `STRAT-001` rules execute unambiguously and to identify major structural failure modes.
- **Out-of-Sample Window (Blind Validation — ~30–40% of held-out data):** Evaluated **only once** with frozen parameters. Adjusting stop distances, session windows, or filters after seeing out-of-sample losses invalidates the test and resets the protocol.
- **Blind Bar-by-Bar Replay Discipline:** When running historical replay, advance candles sequentially without scrolling ahead so zone reactions (`RES-002`) and retest holds (`LR-006`) are judged with genuine forward uncertainty.

### 2.3 Core evaluation metrics (mandatory in `RESEARCH-REGISTER.md`)

Every `TESTED` strategy summary must report:
- **Total Sample Size ($N$):** Qualifying setups executed plus qualifying setups skipped (and why).
- **Win Rate ($W$) & Loss Rate ($1 - W$):** Calculated strictly on executed setups.
- **Average Winner ($\bar{R}_W$) & Average Loser ($\bar{R}_L$):** Reported in both gross R and net R after `RES-004` friction (`Cost_R = 2.0 pips / Stop_Loss_Pips`).
- **Net Expectancy ($E_{\text{net}}$):**
  $$E_{\text{net}} = (W \times \bar{R}_{W,\text{net}}) - ((1 - W) \times \bar{R}_{L,\text{net}})$$
- **Maximum Consecutive Losses & Peak-to-Trough Drawdown (%):** Measured under `LR-008` fixed fractional sizing (`0.5%` or `1.0%` per trade).
- **Rule Adherence Rate (%):** Percentage of trades logged as `Followed plan completely` in `TRADE-JOURNAL.md`.

## 3. Practical exercise — end-to-end evaluation blueprint (`STRAT-001` readiness)

**Exercise Objective:** Prepare the deterministic audit blueprint to evaluate either `CAND-01` (Trend Continuation after `>= 50%` Retracement) or `CAND-02` (Confirmed Breakout & Retest) as **`STRAT-001` v0.1**:
1. **Pre-Commit Rules:** Freeze all `RES-001`–`RES-004` v1.0 thresholds inside `STRATEGY-LIBRARY.md` (`STRAT-001`) and `RESEARCH-REGISTER.md` (`RES-005`) before opening the test chart window.
2. **Define Data Split:** Specify exact EUR/USD feed source, in-sample date range (target `35` setups), and held-out out-of-sample date range (target `25` setups; total `N = 60 >= 50`).
3. **Log Every Trade (`templates/trade-record.md`):** Record `TRD-001` through `TRD-060` in `TRADE-JOURNAL.md`, preserving every full stop-out, whipsaw, and rule deviation alongside winners.
4. **Gate Decision:** Compute $E_{\text{gross}}$, $E_{\text{net}}$, max drawdown, and rule adherence; classify `STRAT-001` honestly as `VALIDATED` or `RETIRED` without hindsight edits.

**Exercise status:** Evaluation methodology documented (`LEARNING`); ready to be executed once `STRAT-001` is promoted from `CONCEPT` to `HYPOTHESIS`.

## 4. Evidence and limitations

Evidence used for this learning record:

- Expectancy and cost formulas from `LR-001` and `RES-004` v1.0.
- Pre-trade planning and risk governance from `LR-007` and `LR-008`.
- Research and strategy standards in `RESEARCH-REGISTER.md`, `STRATEGY-LIBRARY.md`, and `TRADE-JOURNAL.md`.

Limitations:

- Completing Module 09 establishes *how* to test strategies without bias (`LEARNING` tier); `STRAT-001` has not yet been tested (`Sample Size: 0`), and no historical or live edge is claimed.

## 5. Next step

Proceed to **Module 10 — Responsible Education (`LR-011`)** to complete the Pre-Publication Control Gate audit exercise (`PUBLICATION-STANDARDS.md`) and close out `M-TRADING-004` across all 10 curriculum modules.

**STS learning principle:** A test designed to confirm what you already hope is true is not research—design every test to give your hypothesis a fair chance to fail.
