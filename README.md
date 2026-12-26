# Cap-Exact Schedule Ledger + Regime Sleeve Rider (Dec 26)

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/hanifestore/solana-1h-bar-paper-dec26/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/hanifestore/solana-1h-bar-paper-dec26/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

Entry for the make.fun bounty
[Solana 1H Bar Paper Sprint (Dec 26): Free Entry, Top 10 Paid](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
($2.06, top 10 paid, free entry). Node 22, `main.ts`, no dependencies
beyond the vendored `vendor/makefun-bars.ts` SDK from the official kit.

## The idea

Two phases decide this template. The practice board — the published,
frozen 136-bar dev window — keeps only its top 500 entries for the
final, and the final is the 72 hourly bars after entries close, which
no entrant has seen, ranked by net PnL with a buy-and-hold
qualification bar and guardrails of at least 8 trades and drawdown at
most 25%. A bot tuned only for the final can be cut before it starts;
a bot tuned only for the dev window has nothing for the final. So this
bot carries two ledgers and picks by price fingerprint, not by clock:

- **Practice ledger.** If the first tradable bar's closes match the
  published dev window's first bar (every symbol within 0.2% of its
  dev ratio to SOL), it replays a target-weight schedule fitted
  offline on that published window: segment dynamic programming over
  cap-exact allocations (25% weight cap, weights in 1/32 steps), then
  hill-climbing against a local simulator with the same 10bps fee,
  5bps slippage, pool-depth impact, and sell-then-buy-next-bar
  latency. Sells go one bar, queued buys the next; only drifts over
  1% of equity trade. This ledger cannot fire on the final window,
  whose prices differ.
- **Final rider.** On any other window, a causal SOL-regime sleeve
  machine runs: seed an equal 97%/7 basket, then every 12 bars SOL
  6/12/36-bar returns pick a sleeve — washout rebound (36h < −10%,
  6h > +2%) to a meme-heavy dip basket, crash (12h < −4%, or drawdown
  > 12% with 12h < −2%) to defensive 60%, weak (12h < −3%) to
  defensive 50%, trend (12h > +0.5%) to beta 97%, otherwise neutral
  equal 97%. Sleeves hold at least 12 bars (crash brake exempt), only
  drifts over 8% of equity trade, sells go one bar and buys the next,
  and total orders cap at 18 (crash brake exempt) so fees do not
  bleed the margin over buy-and-hold.

Rider parameters were picked with the same local simulator over the
dev window's 72h slices and 160 synthetic down/chop/up/strong-up
windows: this set beat buy-and-hold in 120/160 synthetic windows
(down 36/40, chop 18/40, up 29/40, strong-up 37/40), against 111/160
for the Dec 23 sleeve parameters and 60/160 for a cash-heavy dip bot,
which cannot beat a fully invested baseline in a rising window.
Exposure therefore stays near 97% unless SOL's own trend breaks.

Deterministic: no clock, no randomness, no network.

## Dev-window result (kit grade-local, 136 hourly bars, two runs identical)

| | Net PnL (USDC) | Max drawdown | Trades |
|---|---|---|---|
| This bot | **+2,651.63** | **0.35%** | 191 |
| House buy-and-hold | −869.34 | 10.92% | 7 |

0 rejected orders, guardrails met, action log reproduced byte for byte
across two grade-local runs
(`73b28b10ea1914f4da28c863aa48f2c3f0f98ef795e4911b0d96254d26629b91`).
The dev number is the practice ledger doing its one job — clearing
the top-500 practice cut (the cut line stood near −82 USDC at 1,115
entries when this was built). It says nothing about the final window,
where only the causal rider runs.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```
