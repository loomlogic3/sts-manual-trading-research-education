# LR-007 — Trade Planning and Execution

**Record ID:** LR-007  
**Module:** 06 — Trade Planning and Execution  
**Date:** 2026-12-11  
**Evidence status:** LEARNING  
**Linked Research IDs:** RES-001, RES-002, RES-003, RES-004  
**Linked Governance Templates:** `STRATEGY-LIBRARY.md`, `TRADE-JOURNAL.md`, `templates/trade-record.md`  
**Initiative:** STS Manual Trading Research & Education  

## 1. Learning objective

Translate the analytical concepts from Modules 01–05 (`LR-001`–`LR-006`) and pre-committed definitions (`RES-001`–`RES-004` v1.0) into complete, repeatable pre-trade plans with explicit setup conditions, objective entry triggers, separated trade vs. directional bias invalidation rules, and mandatory no-trade filters—before observing trade outcomes.

## 2. Core concepts

### 2.1 The five mandatory components of a valid pre-trade plan

Under STS methodology (**"Before you add power, add more control"**), no setup may be executed—even in demo or replay—unless five non-negotiable components are written down before entry:

1. **Higher-Timeframe Context & Bias (`Monthly` + `H1`):**
   - Confirmed H1 structure (`HH`+`HL` bullish or `LH`+`LL` bearish per `RES-001`) and active H1 body-to-wick support/resistance zone (`RES-002`).
2. **Setup Conditions (Area of Interest):**
   - Objective structural prerequisite before watching for a trigger—for example: a confirmed H1 `BOS` followed by a `>= 50%` corrective pullback (`RES-002`) into an unmitigated H1 zone, or a confirmed breakout followed by a retest (`LR-006`).
3. **Entry Trigger (Execution Signal):**
   - Exact, unambiguous price action on `M15` (refined on `M5` only if stop distance satisfies `>= 8.0` pips per `RES-004`): e.g., an `M15` rejection close back outside the inner zone boundary (`RES-002`) or an `M15` `CHoCH` body close in the H1 bias direction (`RES-001`).
   - Touching a zone alone is **never** an entry trigger.
4. **Dual Invalidation Rules (`RES-002`):**
   - **Trade / Stop-Loss Invalidation:** Exact price level (anchored beyond the structural swing extreme or outer zone boundary plus buffer) where the individual trade thesis is proven wrong.
   - **Directional Bias Invalidation:** Exact H1 price close (`CHoCH` beyond protected H1 `HL`/`LH` per `RES-001`) that invalidates the broader directional thesis and cancels any re-entry attempts.
5. **No-Trade Filters (Mandatory Veto Gates):**
   - Explicit conditions that force a **PASS** even when bias and zone alignment look attractive.

### 2.2 Explicit no-trade filters (`RES-001`–`RES-004` enforcement)

A candidate setup is immediately disqualified if **any** of the following veto conditions apply:

- **Session & Spread Filter (`RES-004`):** Entry signal occurs outside active London/New York overlap hours (`07:00 – 17:00 UTC`), during daily rollover (`21:00 – 23:00 UTC`), or when live spread exceeds `1.5` pips on EUR/USD.
- **High-Impact News Filter:** Scheduled Tier-1 macro release (FOMC, NFP, US CPI, ECB rate decision) within `30` minutes before or `15` minutes after trigger evaluation.
- **Stop-Loss Friction Filter (`RES-004`):** Required structural stop-loss distance is smaller than **`8.0` pips** (where `2.0` pips round-turn friction consumes `>= 25%` of `1R` risk) or so wide that the nearest opposing H1 barrier offers less than `1.5R` net reward-to-risk.
- **Missed Retracement / Extended Price Filter (`LR-002` / `LR-006`):** Price has already moved more than `50%` of the distance toward the primary H1 target before presenting an M15 trigger; chasing late entries is prohibited.
- **Double-Counting Filter (`RES-003`):** Treating co-located `EQH`/`EQL` and an H1 zone (`<= 3.0` pips apart) as two separate confirmations to justify an otherwise weak setup.

### 2.3 Order types and execution discipline

- **Limit Order at Zone Boundary:** Placed only when a pre-defined structural zone (`RES-002`) and fixed invalidation stop exist, accepting the risk that price may run through the zone without M15 rejection confirmation (higher fill rate, lower confirmation).
- **Stop / Market Confirmation Entry (Preferred in Current Curriculum):** Wait for price to reach the H1 zone, observe M15 rejection or structural shift (`RES-001`/`RES-002`), and enter only after the confirmation candle closes—accepting occasional missed moves in exchange for filtering immediate zone breakdowns like the Dec 10 `1.07895` support failure in `LR-003`.

## 3. Practical exercise — three EUR/USD pre-trade plans (including 1 mandatory NO-TRADE pass)

*Note: These three structured pre-trade plans are illustrative `LEARNING` exercises built on the `LR-003` EUR/USD price levels and `RES-001`–`RES-004` v1.0 rules. They are educational planning templates—not live trade signals or backtested results.*

---

### Plan 1 — Candidate `CAND-01` / `CAND-02` Short Continuation Plan (Resistance Rejection at `1.09201 – 1.09253`)

- **Plan ID:** `PLAN-EX-01` | **Pair:** EUR/USD | **Direction:** `SHORT` | **Decision:** `CONDITIONAL PLAN (AWAIT TRIGGER)`
- **H1 Context & Bias:** H1 price rallies back into pre-defined H1 resistance zone `1.09201 – 1.09253` (`5.2` pips thick, body-to-wick per `RES-002`) within a broader bearish swing context; H1 has not closed a body above `1.09253`.
- **Setup Conditions:** Price trades into `1.09201 – 1.09253` during active London/NY hours (`07:00 – 17:00 UTC`), sweeping M15 `EQH` near `1.09253` (logged as **1 composite factor** per `RES-003`).
- **Entry Trigger:** M15 prints a bearish rejection candle closing strictly below `1.09201` (inner zone boundary per `RES-002`) followed by an M15 `CHoCH` body close below the prior M15 `HL`.
- **Stop-Loss (Trade Invalidation):** `1.09275` (`2.2` pips above the `1.09253` outer zone boundary; total stop distance = `10.5` pips from a `1.09170` trigger close, satisfying the `>= 8.0`-pip `RES-004` guardrail).
- **Directional Bias Invalidation:** Any H1 candle body close strictly above `1.09253` (`RES-001` / `RES-002` H1 acceptance).
- **Target & Net R:R (`RES-004`):** Primary structural target at `1.08900` (`+27.0` pips gross; `+25.0` pips net after `2.0`-pip friction = **`2.38R` net**).
- **No-Trade Veto Check:** Pass — active session, stop `10.5` pips (`>= 8.0` pips), net R:R `2.38R`, no imminent red-folder news.

---

### Plan 2 — Candidate `CAND-02` Short Break-and-Retest Plan (Support Breakdown Below `1.07895 – 1.07950`)

- **Plan ID:** `PLAN-EX-02` | **Pair:** EUR/USD | **Direction:** `SHORT` | **Decision:** `CONDITIONAL PLAN (AWAIT RETEST)`
- **H1 Context & Bias:** Bearish H1 impulse down from `1.08975` breaks below the H1 support zone `1.07895 – 1.07950` (`5.5` pips thick per `RES-002`).
- **Setup Conditions:** H1 confirms bearish acceptance with a full candle body close strictly below `1.07895` (`RES-002`), flipping `1.07895 – 1.07950` from former support into candidate resistance (`LR-003` / `LR-006`).
- **Entry Trigger:** Price pulls back into `1.07895 – 1.07950` (achieving `>= 50%` retracement of the immediate M15 breakdown leg per `RES-002`) during `07:00 – 17:00 UTC` and prints an M15 bearish rejection close below `1.07895` without closing 2 consecutive M15 bars back above `1.07950`.
- **Stop-Loss (Trade Invalidation):** `1.07975` (`2.5` pips above the `1.07950` flipped zone boundary; total stop distance = `9.5` pips from a `1.07880` trigger close, satisfying `>= 8.0` pips per `RES-004`).
- **Directional Bias Invalidation:** Any H1 candle body close back above `1.07950` (reclaim / failed breakdown per `RES-003`).
- **Target & Net R:R (`RES-004`):** Prior H1 swing low at `1.07620` (`+26.0` pips gross; `+24.0` pips net after `2.0`-pip friction = **`2.53R` net**).
- **No-Trade Veto Check:** Pass — requires waiting for the pullback/retest; chasing the breakdown candle at `1.07600` is strictly prohibited.

---

### Plan 3 — Deliberate `NO-TRADE` Pass (Asian Rollover / Sub-Minimum Stop Distance)

- **Plan ID:** `PLAN-EX-03` | **Pair:** EUR/USD | **Direction:** `LONG (REJECTED)` | **Decision:** `NO-TRADE (VETOED)`
- **Observed Scenario:** At `21:45 UTC` (daily rollover window), EUR/USD dips `2.5` pips below a minor M15 swing low inside an H1 range and prints a bullish pin bar with a `4.5`-pip range while live broker spread widens to `2.8` pips.
- **Veto Triggers Violated (`RES-001`–`RES-004`):**
  1. **Session & Spread Violation (`RES-004`):** Occurs during the prohibited `21:00 – 23:00 UTC` rollover window with spread at `2.8` pips (exceeding the `1.5`-pip max threshold).
  2. **Stop-Loss Friction Violation (`RES-004`):** Structural stop below the pin-bar low is `5.5` pips (`< 8.0` pips minimum), meaning `2.0–2.8` pips of friction consumes `36% – 51%` of `1R` risk before price moves.
  3. **Missing Higher-Timeframe Anchor (`RES-002`):** Level is an internal M15 swing with no confirmed H1 support zone or H1 `BOS` alignment.
- **Outcome & Discipline Lesson:** Logged as a deliberate **`NO-TRADE`** pass (`Rule Adherence: Followed plan completely`). Avoiding negative-expectancy friction traps is a primary edge-preservation mechanism.

## 4. Mapping pre-trade plans to `TRADE-JOURNAL.md`

When any future `REPLAY`, `DEMO`, or `FORWARD-TEST` trade is logged under `templates/trade-record.md`, every field above maps one-to-one:
- `Market Context` + `Setup Conditions` -> H1 structure (`RES-001`) + H1 zone (`RES-002`) + no-trade filter check (`RES-004`).
- `Stop-Loss and Trade Invalidation` vs. `Directional Bias Invalidation` -> Dual invalidation fields (`RES-002`).
- `Trading Costs` -> Standardized `2.0`-pip baseline (`RES-004`) plus actual observed spread/commission/slippage.
- `Rule Adherence` -> Audited against pre-committed rules regardless of whether the trade won or lost.

## 5. Evidence and limitations

Evidence used for this learning record:

- Curriculum progression from `LR-001` through `LR-006`.
- Locked protocol definitions `RES-001` through `RES-004` v1.0 in `RESEARCH-REGISTER.md`.
- Governance schemas in `STRATEGY-LIBRARY.md`, `TRADE-JOURNAL.md`, and `templates/trade-record.md`.

Limitations:

- The three pre-trade plans in Section 3 are structured `LEARNING` exercises demonstrating rule application and veto discipline; they are not historical backtest samples (`N = 0` live/demo trades) and make no profitability claim.

## 6. Next step

Proceed to **Module 07 — Risk Management (`LR-008`)** under `M-TRADING-003` to define fixed fractional position sizing, daily/weekly drawdown caps, correlated exposure limits, and a 30-trade drawdown simulation before clearing **Control Gate 3 (`Planning -> Testing`)**.

**STS learning principle:** A disciplined "NO-TRADE" decision is a complete, successful execution of a trading plan.
