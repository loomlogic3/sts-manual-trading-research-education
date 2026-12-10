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
