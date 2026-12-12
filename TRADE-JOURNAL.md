# Manual Forex Trade Journal

Status: ACTIVE  
Initiative: STS Manual Trading Research & Education  
Guiding Principle: Process over individual trade outcomes; risk management before profit ambitions.

Record candidate, demo, or forward-test trades consistently—including losses, missed setups, and rule deviations.

A single journal entry or short series of trades never proves a repeatable strategy edge. Never include personal account numbers, broker credentials, or private financial details.

---

## Active Research Evaluation Tracker (`STRAT-001` v0.1 / `RES-005`)

- **Strategy Under Test:** `STRAT-001` v0.1 (`HYPOTHESIS` — H1 Trend Continuation Pullback into Structural Zone, M15 Confirmation)
- **Instrument & Session:** EUR/USD (`07:00 – 17:00 UTC` only; `2.0`-pip round-turn friction per `RES-004` v1.0)
- **In-Sample Window (`TRD-001` to `TRD-035`):** `2025-01-02 07:00 UTC` – `2025-12-31 17:00 UTC` (`0 / 35` logged)
- **Out-of-Sample Blind Window (`TRD-036` to `TRD-060`):** `2026-01-02 07:00 UTC` – `2026-11-30 17:00 UTC` (`0 / 25` logged — locked until In-Sample complete)
- **Individual Trade Files:** Stored in `journal/TRD-XXX.md` using `templates/trade-record.md`

### Sample Progress Summary

| Window | Logged (`N`) | Wins | Losses | Win Rate | Gross Expectancy ($E_{\text{gross}}$) | Net Expectancy ($E_{\text{net}}$) | Max Drawdown | Rule Adherence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| In-Sample (`2025`) | `0 / 35` | `0` | `0` | — | — | — | — | — |
| Out-of-Sample (`2026`) | `0 / 25` | `0` | `0` | — | — | — | — | — |
| **Total (`RES-005`)** | **`0 / 60`** | **`0`** | **`0`** | — | — | — | — | — |

### `NO-TRADE` Filter Veto Counter (`LR-007` / `STRAT-001`)

Track every H1 pullback setup that reached a zone during replay review but was disqualified by a pre-committed veto filter:

| Veto Filter Category | In-Sample Count (`2025`) | Out-of-Sample Count (`2026`) | Notes |
| :--- | :--- | :--- | :--- |
| Outside `07:00 – 17:00 UTC` / Rollover | `0` | `0` | — |
| Spread `> 1.5` pips / Tier-1 News Blackout | `0` | `0` | — |
| Stop-Loss `< 8.0` pips (`RES-004` friction floor) | `0` | `0` | — |
| Net R:R `< 1.8R` after `2.0`-pip friction | `0` | `0` | — |
| Chasing (`> 50%` to target) or Zone Acceptance (`CHoCH`) | `0` | `0` | — |

### Executed Setup Log (`TRD-001` – `TRD-060`)

| Trade ID | Window | Date/Time (UTC) | Dir | Stop (pips) | Cost (`R`) | Gross (`R`) | Net (`R`) | Adherence | Record File |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *(Pending `TRD-001`)* | — | — | — | — | — | — | — | — | — |

---

## Trade Record Template

- **Trade ID:** `TRD-XXX`
- **Date and Time:** `YYYY-MM-DD HH:MM`
- **Instrument:**
- **Session / Environment:** `DEMO` | `FORWARD-TEST` | `REPLAY` | `LIVE`
- **Timeframes:**
- **Direction:** `LONG` | `SHORT`
- **Strategy / Research Ref:** `STRAT-XXX` / `RES-XXX` / `LEARNING`

### Market Context

### Setup Conditions

### Entry Reasoning

### Stop-Loss and Trade Invalidation

### Directional Bias Invalidation

### Take-Profit Reasoning

### Planned Risk
*(Percentage and currency amount risked before entry.)*

### Actual Result
*(Pips, currency P/L, and R-multiple.)*

### Trading Costs
- **Spread:**
- **Commission:**
- **Slippage:**
- **Other Costs:**

### Rule Adherence
*(Followed plan completely, minor deviation, or rule violation—state why.)*

### Screenshot or Evidence Reference

### What Went Well?

### What Went Wrong?

### Lesson Learned

### Evidence Status
*(e.g., `LEARNING` exercise or `TESTED` sample record—not standalone proof of edge.)*

---

Use `templates/trade-record.md` for individual records in `journal/TRD-XXX.md` and redact all sensitive account identifiers before sharing or publishing.
