# Mehran Hashemi

**Quantitative research and trading systems for gold.** I test trading ideas until they break, and I build software that keeps working
when the broker does not.

Working on trading strategies since 2017, and on rule-based methods of my own since 2021. Documented research since October 2026.

### Start here

<table>
<tr>
<td colspan="2" valign="top">
<a href="https://github.com/mehran-hashemi-quant/aurum12"><img src="6_aurum12.jpg" alt="AURUM12"></a>
<br><b>AURUM12: twelve engines, one trading system for gold.</b><br>98 of 98 demo entries found in the backtest. 1,287 broker replies hidden in simulation, 0 duplicate orders. More than 27 million simulated runs behind it. Architecture, failure tests, stability and every demo trade.<br><a href="https://github.com/mehran-hashemi-quant/aurum12">aurum12</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mehran-hashemi-quant/price-crash-test"><img src="8_price-crash-test.jpg" alt="price-crash-test"></a>
<br><b>The alarm rang. Did the price protection hold?</b><br>A crash test for a broker's price filter: 13 hidden faults, 4 healthy markets, one report card. Behind it, a locked study on 65 days of gold: checks that learn a wrong price later block the right one.<br><a href="https://github.com/mehran-hashemi-quant/price-crash-test">price-crash-test</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mehran-hashemi-quant/broker-blind-spot"><img src="7_broker-blind-spot.jpg" alt="broker-blind-spot"></a>
<br><b>Gold jumps. Who really moves the client book?</b><br>20 gold shocks, 93.8 million trade records, a plan locked before the data. The typical shock changed the book by 3.8%. In the most extreme hour, one account out of 1,015 made 92% of the change. Python and SQL.<br><a href="https://github.com/mehran-hashemi-quant/broker-blind-spot">broker-blind-spot</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mehran-hashemi-quant/gold-order-flow"><img src="5_gold-order-flow.jpg" alt="gold-order-flow"></a>
<br><b>Who moved the price of gold, buyers or sellers?</b><br>99,143,519 real trades, every one checked. Eight popular order-flow ideas put to the test, and the two candidates still standing out of 10,080 strategies.<br><a href="https://github.com/mehran-hashemi-quant/gold-order-flow">gold-order-flow</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mehran-hashemi-quant/lost-reply-lab"><img src="2_lost-reply-lab.jpg" alt="lost-reply-lab"></a>
<br><b>You send an order and get no answer. Now what?</b><br>20,000 orders on a broker that breaks on purpose: a simple client overfills 2,346 of them, the safe one none.<br><a href="https://github.com/mehran-hashemi-quant/lost-reply-lab">lost-reply-lab</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mehran-hashemi-quant/backtest-luck-test"><img src="1_backtest-luck-test.jpg" alt="backtest-luck-test"></a>
<br><b>Is a good backtest real, or just the luckiest of many tries?</b><br>With no edge, the best of 200 ideas looks real 99.8% of the time. The corrected test is fooled 3.8% of the time.<br><a href="https://github.com/mehran-hashemi-quant/backtest-luck-test">backtest-luck-test</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mehran-hashemi-quant/exec-monitor"><img src="4_exec-monitor.jpg" alt="exec-monitor"></a>
<br><b>Your program says &quot;filled&quot;. What did the broker really do?</b><br>A guided tour of my read-only MetaTrader 5 panel: how it checks every order, how it was tested, and its limits.<br><a href="https://github.com/mehran-hashemi-quant/exec-monitor">exec-monitor</a>
</td>
</tr>
</table>

Also here: [gold-research-notes](https://github.com/mehran-hashemi-quant/gold-research-notes), 72 studies on gold, what I rejected and why.

### The work behind it

| Area | What was done |
|---|---|
| Data | 99.1 million exchange trades and 37.5 million broker quotes, each file checked |
| Search | 14,000+ engine versions: only 3 were profitable in both halves of the data. In a separate study, 15,660 hypotheses: none accepted |
| Simulator | C++ engine, 340 of 340 deals matched with MetaTrader 5 on ten weeks of ticks |
| Client risk | 20 gold shocks on 93.8 million public trade records, calculated twice: Python and SQL, 40 of 40 hours equal |
| Price control | 7 simple price checks against 12 simulated faults, 65 test days, plan and 7 predictions locked before the run: all 7 held |
| Execution | 98 of 98 demo entries found in the backtest. 1,287 lost replies in a simulated run, 0 duplicate orders |

[AURUM12](https://github.com/mehran-hashemi-quant/aurum12) runs on a **demo** account. Its rules and settings are private. The other repositories
hold clean, separate code. I am happy to explain more in an interview.

**Tools:** Python · SQL · C++ · MQL5 · statistics · tick data · fault testing

📍 Muscat, Oman · [LinkedIn](https://www.linkedin.com/in/mehran-hashemi-algo) · hashemimehran67@gmail.com
