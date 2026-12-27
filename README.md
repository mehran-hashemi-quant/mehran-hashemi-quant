# Mehran Hashemi

**Quantitative research and trading systems for gold.** I test trading ideas until they break, and I build software that keeps working
when the broker does not.

About five years of work on trading strategies, the last three on rule-based methods of my own. Documented research since October 2026.

### Start here

| Question | Repository | What you will see |
|---|---|---|
| Is a good backtest real, or just the luckiest of many tries? | [**backtest-luck-test**](https://github.com/mehran-hashemi-quant/backtest-luck-test) | Statistics in Python. With no edge, the best of 200 ideas looks real 99.8% of the time. The corrected test is fooled 3.8% of the time |
| What if you send an order and get no answer? | [**lost-reply-lab**](https://github.com/mehran-hashemi-quant/lost-reply-lab) | Fault-tolerant execution. 20,000 orders on a broker that breaks on purpose: a simple client overfills 2,346 of them, the safe one none |
| What did 72 studies on gold show? | [**gold-research-notes**](https://github.com/mehran-hashemi-quant/gold-research-notes) | What I tested, what I rejected and why, with one study you can run on public data |

### The work behind it

| Area | What was done |
|---|---|
| Data | 99.1 million exchange trades and 37.5 million broker quotes, each file checked |
| Search | 14,000+ engine versions: only 3 were profitable in both halves of the data. In a separate study, 15,660 hypotheses: none accepted |
| Simulator | C++ engine, 340 of 340 deals matched with MetaTrader 5 on ten weeks of ticks |
| Execution | 98 of 98 demo entries found in the backtest. 1,287 lost replies in a simulated run, 0 duplicate orders |

My trading system for gold runs on a **demo** account. Its rules and settings are private, so the public repositories hold clean,
separate code. I am happy to explain more in an interview.

**Tools:** Python · C++ · MQL5 · statistics · tick data · fault testing · AI-assisted development with independent checks

📍 Muscat, Oman · [LinkedIn](https://www.linkedin.com/in/mehran-hashemi-algo) · hashemimehran67@gmail.com
