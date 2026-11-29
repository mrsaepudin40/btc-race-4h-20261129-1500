# Slice-Ladder BTC Scalp Bot

Entry for `btc-race-4h-20261129-1500` — BTC scalp race on 1-minute bars
(cbBTC/USDC, $1,000 paper start, 4-hour race window).

## Strategy

Slice-ladder mean reversion, $100 slices (max 10 open):

- **Buy** a $100 slice when the close dips 10 bps below the 60-bar high
  on an up bar, if cash allows.
- **Sell** the oldest slice at +15 bps above its own fill price, one
  sell per bar.
- **Adaptive pacing** for the 20-trade guardrail, judged per 240-bar
  block: from block bar 90, if fewer than 1 trade per 12 bars, relax
  the dip to 8 bps; from block bar 180, if fewer than 18 trades, relax
  the dip to 6 bps and allow 2 slices per dip signal. The take-profit
  stays at 15 bps: below that a sell's value falls under the $100
  minimum notional too often to fill.
- **Down-leg guard**: flatten all and pause buys if equity drawdown from
  the window peak exceeds 3%; resume when the close makes a new 60-bar
  high.
- `max_slippage_bps = 100` on every order.

Why slices: a full-size $1,000 round trip costs ~26-40 bps in fees,
slippage and pool impact against ~5.7 bps/min noise, while a $100 slice
costs only ~13-15 bps — so a 30 bps take-profit clears costs.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.
- `prompt.txt` — the entrant's standing-loop instruction.

## Verification

Simulated on the frozen 24h dev window (see the study in the parent
folder): the ladder design clears the dev gate with margin. Local grade
with the kit CLI before submitting:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot main.ts --driver process
```
