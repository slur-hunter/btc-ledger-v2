# STRATEGY.md — BTC Ledger bot v2

## The edge, in one sentence

Fifteen-minute crypto returns are mean-reverting noise (lag-1 autocorrelation −0.13
to −0.16 on the practice window), but multi-hour trends persist (ETH/SOL/RAY rose
7–10% vs BTC over the 3-day practice window), so the bot only trades on a confirmed
12-hour trend, rides it with a loose exit, and caps drawdown — because the score is
final BTC × (1 − worst drawdown), a 20% gain with a 15% drawdown scores worse
(1.02) than an 8% gain with a 2% drawdown (1.06).

## Rules (all deterministic, no randomness, no look-ahead)

Per asset (ETH, SOL, RAY), independently, on each 15-minute candle close:

- **Entry.** Buy when the 48-candle (12h) return exceeds **+2%**: **25%** of total
  holdings. At most one open position per asset. After a sell, wait 2 steps
  (30 min) before re-buying that asset.
- **Exit — trend reversal.** Sell 100% when the 48-candle return falls below **−2%**.
- **Portfolio drawdown guard.** If total holdings fall **5%** below their running
  peak, sell every position and stay flat for 12 steps, then reset the peak to
  current equity and resume. Recovery is by time, not by price: once flat, equity
  is constant (all BTC), so a price-based recovery could never clear.
- **Sizing.** Orders are a whole percent (20–100) of total holdings, filled at the
  next candle's open with a 0.3% fee. The bot mirrors the replay ledger exactly
  (BTC balance, positions, pending fills) so its size and guard use its true
  balances.

## What it does not do

- No 1-candle momentum (the kit's momentum baseline loses 38% on the practice
  window: 440 trades, 0.232 BTC of fees, 21.20% drawdown).
- No mean-reversion scalping: the predictable 15-minute component (~0.05% per
  trade) is far below the 0.6% round-trip fee.
- No trailing stop, no boost, no scale-in: a parameter sweep found all three
  inert or harmful (see below). Maximum exposure is 75% across the three assets,
  never more than the BTC balance allows.
- No leverage, no shorting, no martingale.

## Why v2, and why 25% (not 30%)

v1 (commit 66ffff60) scored 1.015030 on practice (final 1.033207, drawdown 1.76%,
9 trades) and sits at live rank 1768/2159 in the dev phase. It entered at the right
time but exited too early: its −0.8% reversal exit plus a 3% trailing stop sold
into the rally's normal pullbacks, catching only +3.3% of a +10% rally. The rally
itself is a sharp breakout — flat for 9 hours, then +2% in 2 steps, then a steady
climb with ~1.7% pullbacks — so the exit, not the entry, was the binding constraint.

A parameter sweep (exact simulator, integer-thousandths trends using the same
arithmetic as this bot, judged on full + reversed + detrended + halves + 2× fees)
found the exit is what matters: loosening it from −0.8% to −2% lifts the practice
score to 1.0281 at 25% size. A bigger 30% size scores higher on practice (1.0338)
but **fails the friction bar** — its worst 2×-fee regime score is 0.9663, below
the 0.97 gate — so 30% was rejected. The gate, not the headline score, picks the
parameters. The trailing stop, the boost (40% at +4%) and a scale-in were all
inert in the sweep (the scale-in never fires: three 25% entries already use 75%
of holdings) and are not in this bot.

## Practice-window results (official grader, `grade-local --driver process`)

- **Score 1.028133 BTC** (final 1.043816 BTC, worst drawdown 1.5024%, 5 trades,
  0 rejected, fees 0.006131 BTC). Deterministic: both runs reproduced byte for
  byte. The exact simulator reproduces this score, final, drawdown and trade
  count byte-for-byte, so the sweep numbers below are the grader's numbers.
- v1 for comparison: score 1.015030, final 1.033207, drawdown 1.76%, 9 trades,
  fees 0.010010 BTC. v2 is +0.013103 on score, +0.010609 on final, with a LOWER
  drawdown (1.50% vs 1.76%) and lower fees.
- Baselines on the same window: momentum 0.620892 BTC (440 trades, 21.20%
  drawdown); equal-weight buy-and-hold (33% each) 1.0809 BTC final, 2.45%
  drawdown, 3 trades; hold 1.000000 BTC (0 trades, takes no prize).
- Stress tests (exact simulator): reversed window (synthetic downtrend) 0.9767;
  detrended window (flat market) 0.9848; first half 0.9923, second half 1.0326;
  doubled fees (0.6% per trade) 1.0219 / 0.9718 / 0.9739 (full / reversed /
  detrended). Worst case across regimes at 1× fees: 0.9767. Worst case at 2×
  fees: 0.9718. Every regime and every half is ≥ 0.97× hold, at 1× and 2× fees.
- The bot's 5 trades: one false RAY breakout on day 1 (bought step 72, sold step
  174, −1.72% on the position, −0.43% on equity — cheap, and the capital was
  free before the real rally), then RAY/ETH/SOL buys at steps 231/232/240 on the
  day-3 breakout, held to the end.

## Honest limits (read before judging it)

- **No independent alpha vs buy-and-hold.** A residual-edge analysis against an
  equal-weight buy-and-hold baseline finds alpha ≈ 0 (t-stat +0.19 in-sample,
  +1.44 across three regimes), R² 0.47–0.69: this bot is defensive beta, not
  alpha. Its value is drawdown control (1.50% vs momentum 21.20%), not return
  prediction, and the competition score rewards exactly that (score = final BTC
  × (1 − drawdown)). If the final window is a smooth uptrend, a plain
  buy-and-hold scores higher (1.0809 on practice); if it is flat or down, this
  bot scores higher (0.9848 / 0.9767 vs 0.90–0.92 / 0.79–0.84 across the three
  single-asset buy-and-holds).
- **Tiny sample.** 5 trades on the practice window, 1 completed round trip
  (a loss, −1.72%). A stock-market backtest tool rates this NOT_EVALUABLE
  (needs 30+ trades over 5+ years) — a standard no 3-day replay can meet, and
  closed-trade expectancy on 1 round trip is not a profitability metric when
  the profit sits in positions held to the end. Confidence comes from the
  regime stress tests, the doubled-fee test, and the train/holdout split, not
  from trade count. Verdict on the adapted gate: ADAPTED-PASS-THIN-SAMPLE.
- **Parameters sit on a plateau, not a peak — except the lookback.** Neighbours
  of the chosen parameters (size 20–25%, entry 2–3%, exit −2%/−3%) all score
  1.019–1.028 full and ≥ 0.97 worst-case at 1× and 2× fees. But the 12-hour
  lookback itself is structural, not a plateau neighbour: a 6-hour lookback
  (L=24) collapses the reversed-window score to 0.9255. The 12h filter is what
  keeps the bot out of dead-cat bounces in a downtrend; that is a load-bearing
  design choice, stated plainly.
- **Thin margin on the friction bar.** The worst 2×-fee regime score (0.9718)
  clears the 0.97 bar by only 0.0018. The bar itself is provisional (calibrated
  on n = 1). If the final window is harsher than the practice regimes, this
  margin can vanish — it is a robustness signal, not a guarantee.
- **The final window (11–14 Dec) is a different 3 days.** The practice window
  is the only data that exists; nothing here predicts the final regime.
