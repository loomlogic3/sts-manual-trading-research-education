# LR-006 — Breakouts, False Breakouts, Pullbacks and Retests

**Record ID:** LR-006  
**Module:** 05 — Breakouts, False Breakouts, Pullbacks and Retests  
**Date:** 2026-12-11  
**Evidence status:** LEARNING  
**Linked Research IDs:** RES-001, RES-002, RES-003, RES-004  
**Initiative:** STS Manual Trading Research & Education  

## 1. Learning objective

Distinguish confirmed breakouts, wick-only liquidity sweeps, and failed breakouts using pre-committed candle-close and bar-count definitions (`RES-001`–`RES-003`), separate corrective pullbacks from structural reversals across timeframes, and establish objective rules for evaluating retest hold versus retest failure without chasing initial boundary breaks.

## 2. Core concepts (grounded in `RES-001`–`RES-004`)

### 2.1 Why raw breakouts fail and why candle closes matter

- A price spike beyond a support or resistance zone (`RES-002`) or swing extreme (`RES-001`) frequently triggers breakout orders and stop-losses without establishing genuine directional acceptance.
- **Foundational Principle:** A boundary breach has no meaning until subsequent price behaviour confirms acceptance or failure.
- Under `RES-001` and `RES-002`, an intra-bar pierce or wick beyond a boundary without a qualifying body close is **never** treated as a confirmed breakout.

### 2.2 Three-way classification of boundary excursions (`RES-002` & `RES-003`)

Every interaction with an H1 or M15 boundary falls into one of three mutually exclusive classifications:

1. **Liquidity Sweep & Reclaim (`RES-003`):**
   - Price trades beyond a confirmed `SH`/`SL` or `EQH`/`EQL` pool (`<= 2.0`-pip tolerance), fails to achieve 2 consecutive closes beyond the pool, and closes back inside the prior range within **1 to 3 candles**.
   - Represents stop-clearing and immediate rejection rather than directional expansion.
2. **Failed Breakout / False Breakout (`RES-003`):**
   - Price prints a single-bar close beyond the boundary or achieves initial acceptance (`>= 2` consecutive closes beyond the outer zone boundary per `RES-002`), fails to generate sustained structural follow-through (`BOS`), and closes back inside the broken boundary within **4 to 8 candles**.
   - Traps early breakout buyers/sellers who entered without waiting for retest confirmation or who ignored higher-timeframe opposing zones.
3. **Confirmed Breakout (`RES-001` & `RES-002`):**
   - Price achieves full body-close acceptance beyond the outer zone boundary (`>= 2` consecutive closes on M15 or `1` full body close on H1) and holds beyond the boundary without closing back inside the broken zone.

### 2.3 Corrective pullbacks vs. structural reversals (`RES-001` & `RES-002`)

- **Corrective Pullback (Counter-Trend Retracement):**
  - After a confirmed bullish `BOS` (`HH` + `HL`), price retraces toward the broken resistance zone or the `>= 50%` retracement threshold (`High - 0.50 * (High - Low)` per `RES-002`) while keeping the protected higher-timeframe `HL` intact.
  - Lower-timeframe (`M15`/`M5`) bearish swings during this pullback are internal retracement legs unless they trigger an H1 `CHoCH`.
- **Structural Reversal (`CHoCH`):**
  - Occurs **only** when price prints a full body close strictly beyond the protected `HL` (in an uptrend) or protected `LH` (in a downtrend) per `RES-001`.
  - Conflating a deep corrective pullback with a confirmed reversal causes premature counter-trend entries; conflating a `CHoCH` with a harmless pullback causes holding losing trend trades past invalidation.

### 2.4 Retest mechanics: hold vs. failure

- **Polarity Flip (Role Reversal):** Following a confirmed breakout, broken resistance becomes a candidate support zone and broken support becomes a candidate resistance zone (`LR-003`).
- **Retest Hold (Confirmation):** Price returns to the broken zone boundary, tests it without closing back across the opposite boundary (`RES-002` acceptance in the reverse direction), and prints lower-timeframe (`M15`/`M5`) rejection or structural shift in the breakout direction.
- **Retest Failure (Thesis Invalidation):** Price returns to the broken level and closes decisively back inside the prior range (`>= 2` consecutive M15 closes or `1` H1 body close back through the zone), invalidating the breakout thesis immediately.
- **Late / Extended Retests:** A return to the zone after an extended multi-day run or after higher-timeframe structure has already shifted carries lower structural clarity and must not be treated as a fresh breakout retest.

## 3. Multi-timeframe application (Monthly -> H1 -> M15 -> M5)

- **Monthly / Weekly:** Identify major macro barriers so intraday breakouts are not bought directly into higher-timeframe opposing resistance.
- **H1:** Define the active support/resistance zone (`RES-002`), confirmed `HH`/`HL` or `LH`/`LL` bias (`RES-001`), and verify whether H1 achieved a body-close break.
- **M15:** Classify the boundary event (Sweep/Reclaim vs. Failed Breakout vs. Confirmed Breakout) and observe whether the pullback/retest holds or fails (`RES-002`, `RES-003`).
- **M5:** Refine risk placement only after H1 bias and M15 retest confirmation align, ensuring stop-loss distance respects the `>= 8.0`-pip friction guardrail (`RES-004`).

## 4. Worked analytical examples (grounded in `LR-003` EUR/USD observations)

### 4.1 Example A — Resistance Rejection & Liquidity Sweep Behaviour (`1.09201 – 1.09253`)

- In `LR-003` (EUR/USD Dec 1 window), price rallied into the pre-defined H1 resistance zone (`1.09201 – 1.09253`) and formed equal highs on M15/M5 near `1.09253`.
- Because H1 never closed a candle body above `1.09253` (`RES-001` / `RES-002`), no bullish breakout occurred. Applying `RES-003` prevents double-counting the `1.09253` equal highs and the `1.09201 – 1.09253` resistance zone as two separate signals—they form **1 composite barrier**.

### 4.2 Example B — Support Breakdown, Acceptance, and Subsequent Reclaim (`1.07895 – 1.07950`)

- In `LR-003` (EUR/USD Dec 10 window), price approached the H1 support zone (`1.07895 – 1.07950`) within a bearish H1 swing down from `1.08975`.
- On M15, price briefly paused inside the zone, produced a shallow counter-move to `~1.0804`, and then closed decisively below `1.07895` (`RES-002` acceptance), continuing down to `1.07539`.
- **Key Lesson:** Entering long solely on the first touch of `1.07895 – 1.07950` without waiting for M15 rejection confirmation would have failed when acceptance occurred below `1.07895`. Conversely, shorting after the breakdown required waiting for a clean retest hold below `1.07895` rather than chasing the extended drop into `1.07539`.

## 5. Practical exercise — classification framework (EUR/USD)

**Exercise Objective:** Using the locked `RES-001`–`RES-004` rules, classify **6 historical EUR/USD H1/M15 boundary events** (blind bar-by-bar replay) into:
1. **Confirmed Breakout + Retest Hold** (minimum 2 examples)
2. **Failed Breakout / False Breakout** (minimum 2 examples)
3. **Liquidity Sweep & Reclaim (Wick-Only)** (minimum 2 examples)

For each event, log:
- Date/time and session window (`07:00–17:00 UTC` check per `RES-004`).
- H1 zone boundaries (`body-to-wick` per `RES-002`).
- Exact close count beyond boundary (`1–3` bars vs. `4–8` bars vs. sustained acceptance).
- Retest outcome (`Hold` vs. `Failure`) and hypothetical stop distance (`>= 8.0` pips check per `RES-004`).

**Exercise status:** Framework defined (`LEARNING`); blind replay sample logging queued for Module 09 (`LR-010`) audit sheet integration.

## 6. Evidence and limitations

Evidence used for this learning record:

- Curriculum progression from `LR-001` through `LR-005`.
- Pre-committed protocol rules `RES-001` through `RES-004` in `RESEARCH-REGISTER.md`.
- Multi-timeframe EUR/USD zone observations recorded in `LR-003`.

Limitations:

- The bar-count thresholds (`1–3` candles for sweep/reclaim; `4–8` candles for failed breakout) are `HYPOTHESIS`-tier definitions pending statistical testing (`N >= 50`).
- No backtest win rate, expectancy, or live profitability claim is made.
- Real-time execution during high-impact news releases can violate standard candle-close assumptions due to spread widening and slippage (`RES-004`).

## 7. Next step

Proceed to **Module 06 — Trade Planning and Execution (`LR-007`)** under Control Gate 2 (`CURRICULUM.md`), translating `LR-001` through `LR-006` into structured setup, trigger, dual-invalidation, and explicit no-trade plans before any strategy testing.

**STS learning principle:** Never chase the initial break; wait for acceptance and evaluate the retest against pre-committed invalidation rules.
