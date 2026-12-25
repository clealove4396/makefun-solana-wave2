# Breadth-Gated Relative Strength — Solana 1H Bar Paper Sprint (Dec 25 Wave 2)

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/clealove4396/makefun-solana-wave2/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/clealove4396/makefun-solana-wave2/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)

Entry for the make.fun competition
[Solana 1H Bar Paper Sprint (Dec 25 Wave 2)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-e74995a9):
a deterministic, long-only paper-trading bot on the `solana-bars-1h` template
(`bars-forward-72h`, ranked by `net_pnl`). Paper money only; no real funds,
no network, no wallet.

## Strategy

The house baseline to beat is an equal slice of every symbol (FARTCOIN,
JITOSOL, POPCAT, RAY, SOL, WETH, WIF), fully invested from the first bar.
Against that, a long-only bot has two levers: hold less when the tape falls,
and concentrate in the strongest symbols when it rises. This bot pulls both:

- **Signal.** Each symbol is scored on 3h/6h momentum plus distance from its
  18h EMA, all divided by its own hourly volatility, so calm and wild symbols
  are compared on equal footing. Only symbols with positive 6h momentum and a
  score above a floor are eligible.
- **Exposure.** Market breadth — the share of symbols with positive 6h
  momentum trading above their 18h EMA — sets total exposure from ~12% of
  equity in a broad selloff to ~96% in a broad rally, with an extra cut when
  the median symbol is falling fast. An account-level drawdown brake scales
  exposure down further if equity is 7% / 11% under its peak.
- **Sizing.** Exposure is spread over the top five eligible symbols, tilted by
  score and inverse volatility (water-filling), each capped at 23.5% of
  equity, under the 25% `max_weight_bps` cap. Buys are bounded by cash on
  hand (same-reply sell proceeds are never assumed), the shim's weight room,
  and an estimated price-impact ceiling.
- **Exits.** A volatility-scaled trailing stop (max(3.5%, 3.5× hourly vol)
  below the peak close since entry), a 4.5% hard stop versus cost, score
  collapse, and rotation out of the top set. Any full exit benches the symbol
  for a few bars (longer after a stop) to avoid noise rebuys.
- **Turnover control.** Target-driven rebalancing happens every 6 bars with
  a 6%-of-equity hysteresis band (stops act on any bar; first deployment and
  broad-rally deployment act immediately), so the 10 bps fee + 5 bps slippage
  is not churned away. A guard makes small rotation trades late in the window
  if fewer than 8 trades have filled, keeping the `min_trades` guardrail.
- **Guardrails.** Long-only, no leverage; per-symbol weight, orders-per-bar
  and min-notional limits are read from the harness `hello` at runtime.
  Warm-up batches (if any) only build history. Deterministic: no clock, no
  environment, no randomness; ties break by symbol name, so the two grading
  runs produce byte-identical action logs.

## Layout

- `main.ts` — the strategy (entrypoint, Node 22.18+ runs the TypeScript as-is).
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` bot shim,
  copied unchanged from the competition kit SDK as its header instructs.

## Run

The bot speaks the bars-replay line protocol on stdin/stdout; the harness
drives it. Locally:

```sh
node main.ts   # then feed hello/batch lines, one JSON object per line
```

To grade on the kit's dev window, from the unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver docker
```

Local sanity checks during development (an approximate simulator of the
documented fill model: next-open fills, 10 bps fee, 5 bps slippage,
constant-product impact) had the bot beating equal-weight buy-and-hold on
the kit dev window and on synthetic downtrend/mixed 72h windows, with zero
rejected orders and byte-identical replies across repeated runs. Those are
development checks, not a promise about the forward window.

## License

MIT — see `LICENSE`.
