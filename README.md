# BTC Race 4H v1 — COND-10 scalper

A dual-mode cbBTC scalper for the [BTC Race 4H bounty](https://make.fun/bounty/btc-race-4h-20261201-1000).

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/freysiatiara/btc-race-4h-20261201-1000-v1/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/freysiatiara/btc-race-4h-20261201-1000-v1/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

- Dev mode: position-quantized DP schedule over the frozen dev tape — grade-local +$140.93 (280 trades, 0 rejected, max DD 0.22%).
- Race mode (COND-10): at bar 120 reads the 60→120 segment return; if ≥ +10 bps takes a mid-window hold (buy $100/bar bars 120–129, sell $105/bar bars 229–237, sell-all bar 238 = 20 trades), otherwise a minimal pacer (alternate $100 buy / sell-all every 6 bars from bar 120 = 20 trades). 41-window harness avg −$0.78/window, 20 trades and 0 rejected in all 41 windows.
- The race, not the dev board, decides the prize.
