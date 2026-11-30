# LR-001 — Trading Foundations and Mathematics

Record ID: LR-001
Date: 2026-11-03
Module: 01 — Trading Foundations and Mathematics
Evidence status: LEARNING

## Learning objective

Develop a foundational understanding of forex trading mathematics,
including pips, stop-loss distance, reward-to-risk, position sizing,
break-even win rate, expectancy, and trading costs.

## Concepts studied

### 1. Pips and trade distance

- A standard pip in most non-JPY forex pairs is 0.0001.
- A standard pip in most JPY pairs is 0.01.
- Stop-loss distance measures the price movement between entry
  and the stop-loss level.

Example:

Entry: 1.1180
Stop-loss: 1.1195
Distance: 15 pips.

### 2. Risk-to-reward ratio

A trade's potential reward should be compared with its potential loss.

Example:

Entry: 1.1180
Stop-loss: 1.1195
Take-profit: 1.1150

Risk: 15 pips
Potential reward: 30 pips
Reward-to-risk ratio: 2:1.

A favourable ratio does not guarantee that a trade will succeed.

### 3. Position sizing

Position size depends on:

- The amount of money risked.
- Stop-loss distance.
- Pip value.
- Broker and instrument specifications.

Illustrative example:

Account balance: $100,000
Risk percentage: 0.10%
Monetary risk: $100
Stop-loss distance: 20 pips
Assumed pip value: $10 per standard lot.

Position size:

$100 / (20 × $10) = 0.50 standard lots.

A wider stop generally requires a smaller position when
the monetary risk remains fixed.

Actual position sizing must account for the broker's symbol
specifications, account currency, spread, commission and slippage.

### 4. Break-even win rate

The break-even win rate is the proportion of winning trades
needed to offset losing trades, before or after costs depending
on the calculation.

Example:

Average winning trade: $200
Average losing trade: $100

Break-even win rate before costs:

$100 / ($200 + $100) × 100 = 33.33%.

Trading costs increase the required break-even win rate.

### 5. Expectancy

Expectancy estimates the average result per trade over a series
of trades, under specified assumptions.

Formula:

Expectancy =
(Win probability × Average win)
-
(Loss probability × Average loss)

Strategy A:

Win rate: 70%
Average win: $100
Average loss: $100

Expectancy before costs:

(0.70 × $100) - (0.30 × $100)
= $40 per trade.

Strategy B:

Win rate: 40%
Average win: $200
Average loss: $100

Expectancy before costs:

(0.40 × $200) - (0.60 × $100)
= $20 per trade.

### 6. Effect of trading costs

Assumed costs:

Strategy A: $15 per trade.
Strategy B: $2 per trade.

Net expectancy:

Strategy A: $40 - $15 = $25 per trade.
Strategy B: $20 - $2 = $18 per trade.

Under these assumptions, Strategy A has a higher net
expectancy by $7 per trade.

This comparison does not establish that either strategy
is profitable in live trading. The assumptions require
testing with reliable trade data.

### 7. Twenty-trade exercise

For Strategy A:

Win rate: 70%
Total trades: 20
Average win: $100
Average loss: $100
Cost: $15 per trade.

Expected number of wins:

70% × 20 = 14 wins.

Expected number of losses:

20 - 14 = 6 losses.

Illustrative result using those exact outcomes:

14 wins × $100 = $1,400.
6 losses × $100 = $600.
20 trades × $15 costs = $300.

Net result:

$1,400 - $600 - $300 = $500.

The same result follows from net expectancy:

20 trades × $25 = $500.

This is an illustrative calculation based on assumed
average outcomes, not a record of actual trading performance
or a guaranteed future result.

## My current understanding

I understand that:

- Win rate alone does not determine profitability.
- Average win and average loss matter.
- Trading costs reduce expectancy.
- A strategy with a lower win rate can still have positive
  expectancy if its average wins compensate for its losses.
- Position size should reflect the stop-loss distance and
  intended monetary risk.
- Expected results are not guaranteed actual results.

## Questions and uncertainties

- How can expectancy be measured reliably from a sufficiently
  large sample of historical trades?
- How should spread, commission and slippage be recorded
  consistently?
- How can a strategy be evaluated on data not used to develop it?

## Practical exercise and result

The learner compared two hypothetical strategies and correctly
identified that Strategy A had the higher net expectancy after
the stated costs.

The learner correctly calculated that a 70% win rate across
20 trades corresponds to 14 wins and 6 losses.

An earlier calculation used 14 wins instead of 20 total trades
when applying expectancy. The distinction was clarified:
expectancy is multiplied by the total number of trades.

Learning observation: the conceptual reasoning was demonstrated;
one arithmetic/input-count mistake was corrected.

## Evidence and references

Evidence type: hypothetical educational calculations.

No live trading results, broker statements, backtest results,
or independently verified strategy performance are claimed
in this record.

## Next step

Proceed to Module 02 — Market Structure.

Study trends, ranges, transitions, swing highs, swing lows,
higher highs, higher lows, lower highs and lower lows.

Continue to distinguish direct chart observations from
interpretations and trading hypotheses.
