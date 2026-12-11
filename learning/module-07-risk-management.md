# LR-008 — Risk Management

**Record ID:** LR-008  
**Module:** 07 — Risk Management  
**Date:** 2026-12-11  
**Evidence status:** LEARNING  
**Linked Research IDs:** RES-001, RES-002, RES-003, RES-004  
**Linked Governance Templates:** `STRATEGY-LIBRARY.md`, `TRADE-JOURNAL.md`, `templates/trade-record.md`  
**Initiative:** STS Manual Trading Research & Education  

## 1. Learning objective

Establish objective capital-preservation and drawdown-control rules—fixed fractional risk per trade, daily and weekly loss caps, correlated pair exposure limits, and multi-trade drawdown stress evaluation—before running formal historical or forward tests in Module 09 (`Control Gate 3`).

## 2. Core concepts

### 2.1 Fixed fractional risk per trade

- Fixed fractional sizing risks a constant small percentage of current account equity (e.g., `0.5%` to `1.0%` per trade in research/evaluation stages) rather than a fixed lot size.
- As equity contracts during a losing streak, the dollar risk per trade shrinks automatically, slowing percentage drawdown compared with constant-lot or martingale/averaging-down approaches.
- **Position Size Formula:**
  $$\text{Position Units} = \frac{\text{Account Equity} \times \text{Risk \%}}{\text{Stop-Loss Distance (in price units)}}$$
  For EUR/USD (`$10.00` per pip per standard lot; `$0.10` per pip per micro lot):
  $$\text{Standard Lots} = \frac{\text{Risk Amount (\$)}}{\text{Stop-Loss (pips)} \times \$10.00}$$

### 2.2 Daily and weekly drawdown circuit breakers

Single-trade stops do not prevent clustered losses across multiple sessions or correlated pairs. Baseline circuit breakers for research/demo evaluation:

- **Daily Loss Cap:** Maximum **`2.0%` of starting daily equity** (equivalent to two `1.0%` losses or four `0.5%` losses). Once hit, trading stops for the remainder of the UTC day—no "win it back" entries.
- **Weekly Loss Cap:** Maximum **`5.0%` of starting weekly equity**. Once hit, trading pauses for the rest of the trading week to audit rule adherence (`TRADE-JOURNAL.md`) and market regime conditions (`RESEARCH-REGISTER.md`).

### 2.3 Correlated pair exposure limits

- Trading multiple pairs that share a dominant currency (for example, `EUR/USD`, `GBP/USD`, and `EUR/JPY` simultaneously) can concentrate risk onto a single US dollar or euro macro impulse.
- **Correlation Guardrail:** Cap **aggregate open risk** across pairs sharing a common base or quote currency at **`1.5%` total** (or at most two positions sharing the same directional currency exposure at any given time).

### 2.4 Friction and session impact on net R (`RES-004`)

- Under `RES-004` v1.0, each EUR/USD trade models `2.0` pips round-turn friction (`1.0` pip spread + `0.7` pip round-turn commission equivalent + `0.3` pip slippage) during `07:00 – 17:00 UTC`.
- If a trade's stop-loss is `10.0` pips, friction equals `2.0 / 10.0 = 0.20R`. A gross `+2.0R` winner yields `+1.80R` net after costs, while a gross `-1.0R` loser yields `-1.20R` net after costs (or `-1.0R` if stop-out already reflects the price move, tracked transparently in `TRADE-JOURNAL.md`).

## 3. Practical exercise — 30-trade sequence simulation (`1.0%` risk per trade)

*Note: This 30-trade deterministic sequence is an illustrative `LEARNING` risk-control exercise (`1.0%` fixed fractional risk on a hypothetical `$10,000` starting balance). It is a mathematical risk-simulation exercise—not a historical backtest or live performance claim.*

### 3.1 Assumed sequence parameters

- **Starting Balance:** `$10,000.00`
- **Risk per Trade:** `1.0%` of current balance (`$100.00` on trade 1)
- **Illustrative Sequence (30 trades):**
  - Trades `1–5` (initial drawdown cluster): `L, L, L, W(+2.0R), L` (`4` losses, `1` win)
  - Trades `6–15` (mixed chop / recovery): `W(+1.5R), L, W(+2.0R), L, L, W(+1.8R), L, W(+2.2R), L, L` (`5` losses, `5` wins)
  - Trades `16–25` (trend expansion): `W(+2.5R), L, W(+2.0R), W(+1.5R), L, W(+2.4R), L, W(+1.8R), L, W(+2.0R)` (`4` losses, `6` wins)
  - Trades `26–30` (late mixed): `L, W(+1.6R), L, W(+2.1R), L` (`3` losses, `2` wins)
- **Total Sequence:** `16` losses (`-1.0R` each) and `14` wins (`+28.0R` cumulative gross), for a **net `+12.0R` gross** before any extra slippage/cost adjustments.

### 3.2 Key simulation takeaways

1. **Early Drawdown Containment:** After the opening `L, L, L` sequence (`-3.0%` cumulative), a single `+2.0R` winner (`+2.0%`) brings equity back within `~1.0%` of starting balance before the 5th trade (`L`, bringing cumulative drawdown to roughly `-2.0%` depending on compounding order).
2. **Circuit Breaker Enforcement:** Whenever three consecutive losses occur across a single day or week, hitting the `2.0%` daily or `5.0%` weekly cap halts execution until review—preventing emotional escalation into a `-10%` or `-15%` hole.
3. **Asymmetry of Recovery:** A `10%` drawdown requires `+11.1%` to recover; a `50%` drawdown requires `+100.0%` just to break even. Capping per-trade risk (`<= 1.0%` in research/evaluation) and enforcing daily/weekly stops keeps recovery math tractable.

## 4. Evidence and limitations

Evidence used for this learning record:

- Mathematical foundations from `LR-001`.
- Pre-committed cost and session rules from `RES-004` v1.0 (`RESEARCH-REGISTER.md`).
- Governance and trade-logging structure in `STRATEGY-LIBRARY.md`, `TRADE-JOURNAL.md`, and `templates/trade-record.md`.

Limitations:

- The 30-trade sequence in Section 3 is a synthetic illustrative exercise (`LEARNING` tier) with fixed R assumptions; real-world fill variance, correlation clusters during macro shocks, and behavioral rule breaks require empirical `IN-TESTING` / `TESTED` records in Module 09 (`LR-010`).

## 5. Next step

With **Module 06 (`LR-007`)** and **Module 07 (`LR-008`)** complete under `M-TRADING-003`, **Control Gate 3 (`Planning -> Testing`)** is satisfied. Proceed to **Module 08 (`LR-009`: Trading Psychology)** and **Module 09 (`LR-010`: Journaling and Strategy Testing)** under `M-TRADING-004` before evaluating any candidate setup in `STRATEGY-LIBRARY.md`.

**STS learning principle:** Protect downside first; compounding only works if you stay in the game long enough for your sample to play out.
