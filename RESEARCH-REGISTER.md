# Historical Research and Testing Register

Status: ACTIVE  
Initiative: STS Manual Trading Research & Education  
Guiding Principle: Evidence over assumptions; test before trusting.

## Purpose

Record research questions, testable hypotheses, pre-committed testing rules, results (including failures), limitations, and next steps.

## Research Standards

- **Pre-Commitment:** Define all measurement and testing rules before inspecting test outcomes.
- **No Hindsight Edits:** Never alter historical rules retrospectively to improve past results; log any rule revision as a new version.
- **Preserve Failures:** Record losing trades, failed setups, and contradictory chart examples alongside supportive ones.
- **Full Cost Accounting:** Model spread, commission, and slippage explicitly in every quantitative evaluation.
- **Out-of-Sample Separation:** Keep rule-discovery data separate from out-of-sample validation data.
- **Bounded Inference:** Never treat a small sample or historical backtest as proof of future live profitability.

## Research Record Template

- **Research ID:** `RES-XXX`
- **Date Opened:** `YYYY-MM-DD`
- **Question:**
- **Instrument:**
- **Timeframes:**
- **Evidence Status:** `HYPOTHESIS` | `IN-TESTING` | `TESTED` | `VALIDATED` | `INCONCLUSIVE` | `FALSIFIED`
- **Linked Records:** `LR-XXX`, `STRAT-XXX`

### Observation
*(What price demonstrably did—separated from interpretation.)*

### Hypothesis
*(Falsifiable statement of expected behavior or relationship.)*

### Alternative Explanations
*(Other mechanisms, noise, or correlated variables that could explain the observation.)*

### Rules Defined Before Testing
*(Exact swing, candle-close, zone, and invalidation definitions locked before evaluation.)*

### Data Source and Period
*(Broker/feed source, symbol specification, and exact date range.)*

### Sample Size
*(Total number of observations or trades evaluated.)*

### Testing Procedure
*(Step-by-step manual or deterministic audit procedure.)*

### Results
*(Complete metrics, win/loss distribution, drawdown, and qualitative breakdown.)*

### Trading Costs Considered
*(Assumed spread, commission, and slippage per trade.)*

### Limitations and Possible Bias
*(Selection bias, hindsight risk, tick-volume limitations, or small-sample uncertainty.)*

### Conclusion
*(What the evidence supports, what it falsifies, and what remains unknown.)*

### Next Research Step
*(Concrete follow-up action or gate decision.)*

---

## Active & Queued Research Questions (From `LR-001`–`LR-005`)

| Research ID | Date Opened | Research Question | Source Records | Status |
| :--- | :--- | :--- | :--- | :--- |
| `RES-001` | 2026-12-10 | What objective candle-count and wick-vs.-close rules define a meaningful swing high/low, BOS, and CHoCH on EUR/USD H1 and M15? | `LR-002`, `LR-005` | `HYPOTHESIS` |
| `RES-002` | 2026-12-10 | What objective criteria define support/resistance zone boundaries, price rejection vs. acceptance, and a valid 50% retracement on EUR/USD? | `LR-003`, `LR-005` | `HYPOTHESIS` |
| `RES-003` | 2026-12-10 | What objective criteria distinguish a liquidity sweep/reclaim from a failed breakout without double-counting correlated price levels? | `LR-005` | `HYPOTHESIS` |
| `RES-004` | 2026-12-10 | How should spread, commission, and slippage be standardized across EUR/USD sessions when measuring net expectancy? | `LR-001` | `HYPOTHESIS` |

---

## Pre-Committed Protocol Definitions (Locked Baseline v1.0 — 2026-12-11)

The definitions below establish the uniform measurement rules for `RES-001` through `RES-004` prior to Module 05 (`LR-006`) study and any historical sampling. No backtest performance or profitability is claimed.

---

### RES-001 — Objective Swing High/Low, BOS, and CHoCH Rules

- **Research ID:** `RES-001`
- **Date Opened:** `2026-12-10` (Rules v1.0 locked: `2026-12-11`)
- **Question:** What objective candle-count and wick-vs.-close rules define a meaningful swing high/low, BOS, and CHoCH on EUR/USD H1 and M15?
- **Instrument:** EUR/USD
- **Timeframes:** H1 (operational bias) and M15 (structural execution context)
- **Evidence Status:** `HYPOTHESIS`
- **Linked Records:** `LR-002`, `LR-005`, `LR-006`

#### Observation
Inconsistent swing selection and treating wick spikes identically to full candle closes causes subjective re-labeling of trend continuations (`BOS`) versus reversals (`CHoCH`).

#### Hypothesis
Applying a symmetric 5-bar fractal swing rule (`N=2`) combined with a strict full-body-close requirement for `BOS` and `CHoCH` will yield repeatable structural classifications across H1 and M15 without hindsight adjustment.

#### Alternative Explanations
Fixed bar-count fractals may lag during high-volatility news impulses or generate excessive internal swings inside tight Asian-session consolidations.

#### Rules Defined Before Testing (v1.0)
1. **Swing High (`SH`):** A candle whose `High` is strictly higher than the highs of the 2 preceding candles and the 2 succeeding candles (`N=2`, 5-bar window). Equal highs require the rightmost bar to complete the 2-bar right-hand confirmation.
2. **Swing Low (`SL`):** A candle whose `Low` is strictly lower than the lows of the 2 preceding candles and the 2 succeeding candles (`N=2`, 5-bar window).
3. **Break of Structure (`BOS` — Trend Continuation):** In an established bullish structure (`HH` + `HL`), a `BOS` is confirmed **only** when a candle **closes its body** strictly above the most recent confirmed `SH` extreme. In bearish structure (`LH` + `LL`), a `BOS` requires a **body close** strictly below the most recent confirmed `SL` extreme.
4. **Change of Character (`CHoCH` — Potential Reversal):** In an established bullish structure, a `CHoCH` requires a full **body close** strictly below the protected `HL` (the swing low that produced the most recent `HH`). In bearish structure, a `CHoCH` requires a full **body close** strictly above the protected `LH`.
5. **Wick-Only Excursion Rule:** A wick beyond a confirmed `SH`/`SL` without a body close is **not** a `BOS` or `CHoCH`; it is routed to `RES-003` for evaluation as a potential liquidity sweep or failed break.

#### Data Source and Period
To be specified prior to historical sampling (separate discovery vs. out-of-sample EUR/USD H1/M15 windows).

#### Sample Size
`0` (Protocol definition stage; minimum `N >= 50` structural events required before moving to `TESTED`).

#### Testing Procedure
Audit historical H1 and M15 charts bar-by-bar using `N=2` swing markers and body-close rules; log ambiguous cases, whipsaws, and session anomalies without altering v1.0 criteria mid-sample.

#### Results
Not yet tested (`HYPOTHESIS`).

#### Trading Costs Considered
Governed by `RES-004` baseline (`2.0` pips round-turn friction) whenever structural breaks are linked to trade hypotheses.

#### Limitations and Possible Bias
Single-timeframe `N=2` fractals do not automatically filter low-liquidity session noise unless paired with session filters (`RES-004`).

#### Conclusion
Baseline structural rules v1.0 locked for Module 05 (`LR-006`) application and future deterministic sampling.

#### Next Research Step
Apply v1.0 swing and body-close definitions consistently across Module 05 (`LR-006`) breakout/retest study and prepare a 50-event historical audit sheet.

---

### RES-002 — Support/Resistance Zone Boundaries, Acceptance vs. Rejection, and 50% Retracement Rules

- **Research ID:** `RES-002`
- **Date Opened:** `2026-12-10` (Rules v1.0 locked: `2026-12-11`)
- **Question:** What objective criteria define support/resistance zone boundaries, price rejection vs. acceptance, and a valid 50% retracement on EUR/USD?
- **Instrument:** EUR/USD
- **Timeframes:** H1 (zone definition and directional bias), M15 (reaction classification), M5 (refinement only)
- **Evidence Status:** `HYPOTHESIS`
- **Linked Records:** `LR-003`, `LR-005`, `LR-006`

#### Observation
In `LR-003`, defining H1 zones from candle body close to wick extreme produced narrow, repeatable zones (`1.09201 – 1.09253` resistance; `1.07895 – 1.07950` support), where zone touches produced either rejection or breakdown/acceptance depending on lower-timeframe follow-through.

#### Hypothesis
Standardizing zone boundaries (body-to-wick), acceptance (consecutive closes beyond the outer boundary), rejection (close back outside the inner boundary without acceptance), and a mathematical 50% retracement threshold will prevent premature entries on simple zone touches.

#### Alternative Explanations
News-driven volatility spikes can pierce narrow 5–8 pip H1 zones and immediately reverse, creating false acceptance signals on M15.

#### Rules Defined Before Testing (v1.0)
1. **Zone Boundary Construction (H1 Anchor):**
   - **Resistance Zone:** Lower boundary = highest bullish/bearish candle body close/open at the confirmed H1 `SH`; Upper boundary = highest wick extreme of that swing cluster.
   - **Support Zone:** Upper boundary = lowest candle body close/open at the confirmed H1 `SL`; Lower boundary = lowest wick extreme of that swing cluster.
   - **Width Guardrail:** Typical H1 zone thickness is `4 – 15` pips on EUR/USD; zones wider than `20` pips must be refined or flagged as broad range areas.
2. **Rejection Criterion (M15):** Price enters the H1 zone (trades at or past the inner boundary), fails to produce 2 consecutive M15 closes beyond the outer boundary, and prints an M15 candle closing back outside the inner boundary in the reversal direction.
3. **Acceptance Criterion (M15 / H1):** At least **2 consecutive candle closes** strictly beyond the outer zone boundary on M15 (or **1 full candle close** strictly beyond the outer boundary on H1) followed by price holding beyond that boundary without immediate reclaim.
4. **50% Retracement Criterion:** Measured strictly from the confirmed impulse leg origin (`0%`) to its confirmed impulse extreme (`100%`) prior to pullback:
   - Bullish impulse leg (`Low` to `High`): pullback must reach or trade below `High - 0.50 * (High - Low)`.
   - Bearish impulse leg (`High` to `Low`): pullback must reach or trade above `Low + 0.50 * (High - Low)`.
5. **Dual Invalidation Separation:**
   - **Setup / Entry Invalidation:** Triggered immediately upon **Acceptance** beyond the active entry zone's outer boundary (or breach of the M15/M5 structural invalidation swing).
   - **H1 Directional Bias Invalidation:** Triggered **only** when H1 prints a confirmed `CHoCH` (`RES-001`) against the prevailing bias—not by a single M15 zone failure.

#### Data Source and Period
To be specified prior to historical sampling.

#### Sample Size
`0` (Protocol definition stage; `LR-003` provided 2 illustrative post-reaction observations, which do not count toward statistical sample size).

#### Testing Procedure
Mark H1 zones blindly prior to forward bar reveal; classify every subsequent zone interaction as Rejection, Acceptance, or Unresolved, and record whether a 50% retracement preceded valid reactions.

#### Results
Not yet tested (`HYPOTHESIS`).

#### Trading Costs Considered
Governed by `RES-004` baseline (`2.0` pips round-turn friction).

#### Limitations and Possible Bias
`LR-003` observations were post-reaction; prospective blind replay sampling is mandatory to test whether these thresholds hold without hindsight.

#### Conclusion
Baseline zone, acceptance/rejection, 50% retracement, and dual invalidation rules v1.0 locked.

#### Next Research Step
Apply v1.0 zone and acceptance/rejection rules to Module 05 (`LR-006`) break-and-retest scenarios.

---

### RES-003 — Liquidity Sweep/Reclaim vs. Failed Breakout & Non-Double-Counting Rules

- **Research ID:** `RES-003`
- **Date Opened:** `2026-12-10` (Rules v1.0 locked: `2026-12-11`)
- **Question:** What objective criteria distinguish a liquidity sweep/reclaim from a failed breakout without double-counting correlated price levels?
- **Instrument:** EUR/USD
- **Timeframes:** H1 and M15
- **Evidence Status:** `HYPOTHESIS`
- **Linked Records:** `LR-005`, `LR-006`

#### Observation
Equal highs/lows and major swing extremes frequently sit directly on top of H1 support/resistance boundaries; treating a single level as both an S/R zone and an independent liquidity pool inflates perceived confluence.

#### Hypothesis
Separating wick-based liquidity sweeps from multi-bar failed breakouts by candle close count, while enforcing a single-factor attribution rule for co-located levels, will eliminate double-counting bias.

#### Alternative Explanations
Low-volume off-session drift can produce 1–3 pip excursions beyond equal highs without genuine institutional stop-run dynamics.

#### Rules Defined Before Testing (v1.0)
1. **Equal Highs (`EQH`) / Equal Lows (`EQL`):** Two or more confirmed swing highs (or swing lows) whose extremes fall within a **`2.0`-pip tolerance band** on H1 or M15.
2. **Liquidity Sweep & Reclaim:** Price trades beyond a confirmed `SH`/`SL` or `EQH`/`EQL` pool, never achieves 2 consecutive closes beyond the pool, and closes back inside the prior range within **1 to 3 candles** on the observed timeframe.
3. **Failed Breakout (False Breakout):** Price achieves initial acceptance (`>= 2` consecutive closes beyond the boundary per `RES-002`) or triggers a single-bar close break, fails to produce structural follow-through (`BOS`), and closes back inside the broken boundary within **4 to 8 candles**.
4. **Non-Double-Counting Rule:** When an `EQH`/`EQL` liquidity pool overlaps an H1 support/resistance zone within `3.0` pips, both features describe the **same price barrier** and must be logged as **1 composite confluence factor**, never counted as 2 independent confirmations.

#### Data Source and Period
To be specified prior to historical sampling.

#### Sample Size
`0` (Protocol definition stage).

#### Testing Procedure
Classify historical boundary excursions on EUR/USD H1/M15 into Sweep/Reclaim, Failed Breakout, or Confirmed Breakout using the exact bar-count rules above; audit confluence logs to verify zero double-counting.

#### Results
Not yet tested (`HYPOTHESIS`).

#### Trading Costs Considered
Governed by `RES-004` baseline (`2.0` pips round-turn friction).

#### Limitations and Possible Bias
Bar-count cutoffs (`1–3` bars vs. `4–8` bars) are initial operational thresholds (`HYPOTHESIS`) and may require sensitivity checks across H1 vs. M15.

#### Conclusion
Baseline sweep vs. failed breakout and non-double-counting rules v1.0 locked for Module 05 (`LR-006`).

#### Next Research Step
Integrate v1.0 sweep vs. false-breakout distinctions directly into `learning/module-05-breakouts-and-retests.md` (`LR-006`).

---

### RES-004 — Standardized EUR/USD Cost & Net Expectancy Protocol

- **Research ID:** `RES-004`
- **Date Opened:** `2026-12-10` (Rules v1.0 locked: `2026-12-11`)
- **Question:** How should spread, commission, and slippage be standardized across EUR/USD sessions when measuring net expectancy?
- **Instrument:** EUR/USD (`1` standard lot = `$10.00/pip`; `0.01` micro lot = `$0.10/pip`)
- **Timeframes:** All evaluated strategy timeframes (H1, M15, M5)
- **Evidence Status:** `HYPOTHESIS`
- **Linked Records:** `LR-001`, `STRAT-001`

#### Observation
In `LR-001`, deducting realistic transaction costs materially reduced strategy expectancy compared with gross pip or gross R-multiple calculations, especially on tight stop-loss setups.

#### Hypothesis
Enforcing a standardized `2.0`-pip round-turn friction baseline and excluding wide-spread rollover/off-session windows will prevent overestimating edge on M15/M5 setups.

#### Alternative Explanations
Actual broker ECN spreads during peak London/New York overlap may average closer to `0.8–1.2` pips all-in, making a `2.0`-pip stress baseline slightly conservative—which is desirable for research safety.

#### Rules Defined Before Testing (v1.0)
1. **Standard Round-Turn Friction Assumption:** Every evaluated EUR/USD trade must deduct **`2.0` pips total round-turn cost** (`1.0` pip average spread + `0.7` pips round-turn commission equivalent + `0.3` pips combined entry/exit slippage).
2. **Minimum Stop-Loss Friction Guardrail:** Any setup with a stop-loss distance smaller than **`8.0` pips** is flagged as high friction sensitivity (since `2.0` pips cost represents `>= 25%` of `1R` risk).
3. **Session Window Standard:** Baseline research evaluations apply to **London and New York active hours (`07:00 – 17:00 UTC`)**; trades occurring during the daily rollover window (`21:00 – 23:00 UTC`) are excluded from standard execution assumptions due to spread widening.
4. **Dual Expectancy Reporting:** Every sample summary must report both:
   - **Gross Expectancy ($E_{\text{gross}}$)** in `R` before costs.
   - **Net Expectancy ($E_{\text{net}}$)** in `R` after deducting `Cost_R = 2.0 pips / Stop_Loss_Pips` from every trade outcome.

#### Data Source and Period
To be specified prior to historical sampling.

#### Sample Size
`0` (Protocol definition stage; `LR-001` contained a 20-trade arithmetic learning exercise only).

#### Testing Procedure
Apply the `2.0`-pip friction deduction and `Cost_R` adjustment across all future `IN-TESTING` trade logs in `TRADE-JOURNAL.md` and `RESEARCH-REGISTER.md`.

#### Results
Not yet tested (`HYPOTHESIS`).

#### Trading Costs Considered
`2.0` pips round-turn (`1.0` pip spread, `0.7` pip commission equivalent, `0.3` pip slippage).

#### Limitations and Possible Bias
Static cost modeling does not capture extreme NFP/CPI news spread spikes; any trade held across major red-folder releases must be stress-tested separately.

#### Conclusion
Baseline cost and net expectancy accounting rules v1.0 locked.

#### Next Research Step
Enforce v1.0 cost and stop-loss friction guardrails on all future candidate strategies (`STRAT-001` onward) and Module 05 (`LR-006`) risk examples.

---

### RES-005 — Empirical Evaluation of STRAT-001 v0.1 (H1 Trend Continuation Pullback into Structural Zone)

- **Research ID:** `RES-005`
- **Date Opened:** `2026-12-11` (Rules v0.1 locked: `2026-12-11`)
- **Question:** Does `STRAT-001` v0.1 achieve net expectancy of at least `+0.20R` after `2.0`-pip round-turn friction across in-sample (`N = 35`) and blind out-of-sample (`N = 25`) EUR/USD windows?
- **Instrument:** EUR/USD
- **Timeframes:** Monthly/Weekly (macro filter), H1 (bias & zone), M15 (trigger & stop), M5 (optional refinement `>= 8.0` pips)
- **Evidence Status:** `HYPOTHESIS`
- **Linked Records:** `LR-001`–`LR-011`, `RES-001`–`RES-004`, `STRAT-001`

#### Observation
In `LR-002` and `LR-003`, waiting for higher-timeframe directional alignment (`BOS`) and an H1 zone reaction avoided premature entries on raw zone touches, while `LR-001` showed that transaction costs materially reduce tight-stop expectancy.

#### Hypothesis
Enforcing `STRAT-001` v0.1 rules (`RES-001`–`RES-004` v1.0) during `07:00 – 17:00 UTC` with a minimum `8.0`-pip stop and `2.0`-pip round-turn cost deduction will yield net expectancy of at least `+0.20R` and peak-to-trough drawdown of `10.0%` or less over `N = 60` setups (`35` in-sample / `25` out-of-sample).

#### Alternative Explanations
Requiring both a `>= 50%` retracement and an M15 body-close trigger may filter out fast trend continuations, or `2.0`-pip friction on `8.0–12.0`-pip stops (`0.17R–0.25R` per trade) may offset structural gains.

#### Rules Defined Before Testing (v0.1)
Locked in `STRAT-001` v0.1 and `RES-001`–`RES-004` v1.0 (`2026-12-11`); zero parameter changes permitted mid-sample.

#### Data Source and Period
- **Instrument & Feed:** EUR/USD spot CFD/FX chart normalized strictly to **UTC** (`07:00 – 17:00 UTC` active window; `21:00 – 23:00 UTC` rollover excluded).
- **In-Sample Discovery Window (`N = 35` target setups):** `2025-01-02 07:00 UTC` to `2025-12-31 17:00 UTC` (sequential bar-by-bar blind replay).
- **Out-of-Sample Blind Validation Window (`N = 25` target setups):** `2026-01-02 07:00 UTC` to `2026-11-30 17:00 UTC` (held out completely until all `35` in-sample setups are logged and audited).

#### Sample Size
`0` (`HYPOTHESIS` stage; target `N = 60` qualifying setups: `35` in-sample + `25` out-of-sample).

#### Testing Procedure
Advance H1/M15 charts bar-by-bar in blind replay during `07:00 – 17:00 UTC`, log every qualifying setup (`TRD-001` through `TRD-060`) plus `NO-TRADE` filter vetoes, and compute gross R, net R after `2.0`-pip friction, win rate, max drawdown, and rule adherence separately for in-sample and out-of-sample blocks.

#### Results
Not yet tested (`HYPOTHESIS`).

#### Trading Costs Considered
`2.0` pips round-turn friction per trade (`1.0` pip spread + `0.7` pip commission equivalent + `0.3` pip slippage) per `RES-004` v1.0.

#### Limitations and Possible Bias
Historical replay cannot replicate live emotional hesitation (`LR-009`) or extreme macro news slippage spikes; `N = 60` is a bounded initial validation sample.

#### Conclusion
`STRAT-001` v0.1 and `RES-005` are specified at `HYPOTHESIS` tier (`Sample Size: 0`), ready for your first `TRD-001` replay/demo log once you select your EUR/USD data window.

#### Next Research Step
Pick your EUR/USD in-sample and out-of-sample date windows and log your first `TRD-001` trade record.
