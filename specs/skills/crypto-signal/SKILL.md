---
name: crypto-signal
description: A buy, hold or sell signal for a crypto pair such as ETH or SOL, weighing trend, momentum, volatility, strength against Bitcoin and the news into a rating with an entry zone, a stop, a target and the reasons. Use it when the user asks whether to buy, hold or sell a coin, for a signal or a trade setup on one, or to check ETH and SOL.
metadata:
  group: Markets
---

A crypto signal weighs what one coin's trading says into Buy, Hold or Sell, with the levels that make it a plan: where to enter, where the idea is wrong (the stop), and where to take profit (the target). It is good when every input is shown with its reading, the rating follows from them by the rule below, and the reader can see what would change it. It is a rule-based read of past prices for study and paper trading, not financial advice, and the answer says so in one line.

Crypto Research gathers the evidence for each coin, briefed in one step with the pair as a crypto key (crypto:ETH-USD, crypto:SOL-USD) and crypto:BTC-USD as the benchmark; two coins are two briefs in the same step, working in parallel. Each brief asks for the quote, a year of daily bars, the indicators (SMA 50 and 200, RSI 14, MACD, ATR 14, Bollinger 20, ADX 14) with their latest crossings, returns over 7, 30 and 90 days, the 90-day drawdown, the 30-day correlation and relative return against BTC, the nearest support and resistance with the dates they held, and the last two weeks of news where a source has it.

Four inputs each score +1, 0 or -1, and each score is stated with the figure behind it:
- Trend: close above both the 50- and 200-day averages with the 50 above the 200 is +1; below both with the 50 below the 200 is -1; anything between is 0. ADX(14) under 20 says the market is ranging, and the trend score is then read as 0; over 25 it says the trend is real.
- Momentum: MACD above its signal with RSI between 50 and 70 is +1; MACD below its signal with RSI under 50 is -1; otherwise 0. RSI over 75 is stretched and turns a +1 into 0; RSI under 25 is washed out and turns a -1 into 0.
- Strength against BTC: a 30-day return more than 5 points above BTC's is +1, more than 5 points below is -1, otherwise 0.
- News: clearly positive coverage (an ETF inflow, an upgrade, a network launch) is +1, clearly negative (a hack, an outage, a regulatory action) is -1, mixed or none is 0.

A total of +2 or more is Buy, -2 or less is Sell, and anything between is Hold. A Buy with RSI over 75 or the close more than 2 ATR above the 20-day average is stretched: it is given as Hold, "wait for a pullback to the entry zone". Volatility does not change the rating but sizes the plan: a 30-day annualised volatility over 100% or a 90-day drawdown deeper than 40% is called high risk.

The plan rests on ATR so it fits each coin's swings. For a Buy, the entry zone runs from the nearest support (or the 20-day average) up to the current price; the stop sits 2 ATR below the bottom of the entry zone, or just under the nearest support if that is lower; the first target is the nearest resistance, or the entry plus twice the risk when that is further. For a Sell, the same levels are given for someone holding: where to exit, and the price that would turn the view (a daily close back above the 50-day average, say). For a Hold, the answer gives the level that would turn it into a Buy and the one that would turn it into a Sell. Each level is worked out through calc, with its distance from the price in percent and in ATRs, and the reward-to-risk ratio. A suggested paper size risks at most 1% of the account between entry and stop.

The answer leads with a table: coin, price and date, rating, score out of 4, entry zone, stop, target, reward-to-risk, and risk level. Below it, per coin, the four scores with the figures behind them, the levels with the dates they held, and what would change the rating. What was missing (news without a source, a 200-day average without enough bars) is named, and the score is read without it. record_decision keeps the rating when the user asks, so a later run can check it against how the price moved.
