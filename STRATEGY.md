# Strategy: slow trend following with a hard drawdown stop

The bot starts with 1 BTC of paper money and trades ETH, SOL and RAY
against BTC on 15-minute candles. It never trades real money, uses no
outside data, and every decision is a pure function of the candles it
has seen, so two runs on the same candles give the same decisions.

## Signals

Per asset, two exponential moving averages of the BTC-quoted close:

- fast EMA: 12 candles (3 hours)
- slow EMA: 48 candles (12 hours)

**Enter.** Flat in an asset and the fast EMA sits more than 1% above
the slow EMA: buy 33% of total holdings. The 1% gap keeps the bot
out of sideways chop; the 12/48 pair is slow enough that one noisy
candle cannot flip the signal.

**Exit.** Holding an asset and the fast EMA falls more than 1% below
the slow EMA: sell the whole position (pct 100).

**Drawdown stop.** Total holdings (BTC balance plus every position
at its latest close) are tracked against their peak. Past a 3%
drawdown from the peak, the bot sells everything it holds. The score
is final BTC times one minus the worst drawdown, so capping the
drawdown matters as much as the final balance: in a falling market
the stop gets the bot back to BTC early instead of riding the fall.

**Probe.** If no trade has filled by step 60, buy 20% of the asset
with the strongest fast/slow ratio. This guarantees the entry clears
the "at least one filled trade" bar even in a flat window, where the
trend signals may never fire.

## Position sizing

Every buy is 33% of total holdings at decision time (20% for the
probe), so at most about 99% of holdings is ever invested and the
three assets stay roughly balanced. Sells always close the whole
position. A buy is skipped if its spend would exceed the BTC balance
less the spend of buys already waiting to fill.

## Ledger

The bot mirrors the rules internally so its sizing matches the
grader's: balance in pBTC, quantities in 1e-12 units, pending orders
filled at the next candle's open with the 0.3% fee, sells valued at
the latest close. An order decided on the last step never fills, and
the bot does not force an exit at the end — the final sale the rules
perform at the latest close closes any open position.

## Practice result

On the kit's practice window (1–4 December 2026, 288 steps), kit
`grade-local` (process driver): score **1.040022 BTC**, final BTC
**1.056233**, worst drawdown **1.5347%**, 3 filled trades (one per
asset), 0 of 864 decisions rejected. The same replay run twice gives
identical decisions.
