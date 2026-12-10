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
| `CAND-01` | Trend continuation after a pullback (e.g., ~50% retracement into structure/zone) | `LR-002`, `LR-003` | `CONCEPT` | Objective swing definition, zone boundaries, and retracement measurement (`RES-001`, `RES-002`) |
| `CAND-02` | Breakout followed by a retest | `LR-002`, `LR-003`, `Module 05` | `CONCEPT` | Candle-close breakout confirmation and retest hold/failure criteria (`RES-001`) |
| `CAND-03` | Failed breakout and potential reversal | `LR-003`, `LR-005`, `Module 05` | `CONCEPT` | Distinguishing temporary wick probes from sustained acceptance (`RES-002`) |
| `CAND-04` | Market structure shift (MSS) after a liquidity sweep | `LR-002`, `LR-005` | `CONCEPT` | Objective sweep/reclaim rules and meaningful vs. minor swing breaks (`RES-001`, `RES-002`) |

These candidates are exploratory research themes only—not trading recommendations or proven profitable systems.
