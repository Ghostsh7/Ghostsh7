# Power Session Pulse [POT] — Trading Plan

A complete playbook for trading the Power Signal Engine, by hand or automated.
The strategy is a **reversion-at-exhaustion** model: it fades over-extended moves
*in the direction of the higher-timeframe trend*, then manages risk with scaled
exits, breakeven and a trailing stop.

> **Reality check.** This is a probabilistic edge, not a money printer. No setting
> gives 100% accuracy. Profit comes from **risk/reward and discipline**, not from
> win rate. Forward-test on demo before risking real capital.

---

## 1. Files

| File | Use |
|---|---|
| `PowerSessionPulse.pine` | Full indicator + visuals (ribbon, zones, VP, dashboard). Put on the chart you watch. |
| `PowerSessionPulse_Strategy.pine` | Lean strategy for the **Strategy Tester** and **bots**. Use this to backtest and automate. |

---

## 2. The setup (what the engine is looking for)

A valid signal requires **all** of:

1. **Extension** — price stretches beyond the volatility band (`EMA ± ATR×`). The market is over-stretched.
2. **ASSR reversal** — a rejection candle prints back into value (bullish close above the prior high / bearish close below the prior low).
3. **Confidence score ≥ threshold** — a 0–100 read of how clean the reversal is.
4. **Confluence** — enough confirmations agree (RSI extreme · volume surge · HTF alignment · momentum divergence).
5. **HTF alignment** (default on) — only buy dips in an up-trend, only sell rallies in a down-trend.

If any pillar is missing, **there is no trade.** Patience is the edge.

---

## 3. Entry rules

- **Long:** oversold extension + bullish rejection + HTF up + score/confluence pass → enter at bar close.
- **Short:** overbought extension + bearish rejection + HTF down + score/confluence pass → enter at bar close.
- **Never** enter mid-bar on an unconfirmed signal. `Confirm on bar close` stays ON.
- One position at a time (`pyramiding = 0`). No averaging into losers.

---

## 4. Exit rules (built in)

| Level | Action |
|---|---|
| **TP1** (1R) | Take 40% off. Stop moves to **breakeven**. |
| **TP2** (2R) | Take another 40%. Runner trails by ATR. |
| **TP3** (3R) | Final 20% target. |
| **Stop** | Initial = beyond the reversal swing (ATR-padded). Never widen it. |

This converts a winner into a risk-free trade after TP1 — the core of professional trade management.

---

## 5. Risk management (non-negotiable)

- **Risk per trade:** 0.5–1% of equity (`Risk % per trade` model sizes this automatically).
- **Daily loss limit:** set `Max daily loss %` to 3–5%. Once hit, the strategy flattens and stops for the day.
- **Max trades/day:** 3–5 for intraday. Over-trading kills accounts.
- **Never** move a stop away from price. Never remove a stop. Never revenge-trade.

A 50% win rate at 1:2.5 average R is highly profitable. Protect the downside and the math works.

---

## 6. Markets, timeframes & sessions

| Style | Timeframe | HTF | Best markets |
|---|---|---|---|
| Scalping | 1m–5m | 15–60 | Gold (XAUUSD), Nasdaq/S&P, BTC, EURUSD |
| **Intraday** ✅ | 5m–15m | 60 (1H) | Gold, indices, major FX, BTC/ETH |
| Swing | 1H–4H | D | Indices, FX, large-cap crypto |

- Trade the **London** and **New York** sessions / overlap for liquidity. Avoid dead Asian-hours chop on FX (use the session filter).
- Avoid the minutes around high-impact news (CPI, FOMC, NFP). The model fades extensions — news creates extensions that *don't* revert.

---

## 7. How to backtest properly

1. Load `PowerSessionPulse_Strategy.pine`, set your symbol + timeframe + matching Trading Style.
2. In **Properties**: real account size, order size handled by the risk model, commission/slippage realistic for your broker.
3. Test **at least 6–12 months** (more for higher TFs). A handful of trades proves nothing.
4. Read the dashboard / Strategy Tester:
   - **Profit Factor > 1.3** = a real edge. Below 1 = no edge.
   - **Max Drawdown** = can you stomach it? Size so you can.
   - **# of trades > 50** for statistical meaning.
5. Tune **one variable at a time** (Min Score → ATR stop → confluences). If a filter doesn't raise Profit Factor, turn it off. More filters ≠ better.

---

## 8. Automation (bots / prop copiers)

- Turn on **JSON alerts (bot-ready)**. Each signal emits:
  ```json
  {"action":"buy","symbol":"XAUUSD","tf":"15","price":2345.6,"sl":2342.1,"tp1":2349.1,"tp2":2352.6,"tp3":2356.1,"qty":0.42,"score":83}
  ```
- Create the alert on the **strategy**, condition **"Any alert() function call"**, point the webhook at your executor.
- Keep `Confirm on bar close` ON so the webhook fires on closed bars only — no repaint, no double-fills.
- Always reconcile bot fills against the chart for the first week. Trust, but verify.

---

## 9. Do / Don't

**Do**
- Wait for the full setup. Trade with the HTF trend. Risk a fixed small %.
- Let TP1 de-risk the trade, then let the runner work.
- Keep a journal; review weekly.

**Don't**
- Chase signals you missed. Widen stops. Add to losers.
- Trade through major news. Flip Trading Style without re-testing.
- Believe any "100% win-rate" claim — including a flattering backtest you over-fit.

---

## 10. Suggested starting presets

**Intraday (balanced)** — Style `Intraday`, Min Score `75`, HTF `60` on, Confluences `2`, Risk `1%`, Daily loss `4%`, Max trades `5`, RR `1/2/3`, breakeven + trail on.

**Scalping (active)** — Style `Scalping`, Min Score `70`, HTF `15`, Confluences `1`, Risk `0.5%`, Max trades `8`, RR `1/1.5/2.5`.

**Swing (selective)** — Style `Swing`, Min Score `80`, HTF `D`, High-Accuracy preset ON, Risk `1%`, RR `1/2/4`, block choppy regime ON.

Start here, then let *your* backtest on *your* instrument have the final word.
