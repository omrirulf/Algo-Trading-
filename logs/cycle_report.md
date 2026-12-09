# Daily report

**09 Dec 2026, 17:05 Israel time (15:05 UTC)** · 80 names checked · 0 traded · 58 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 12 | 4 |
| Whole-market funds | 14 | 0 | 1 | 13 |
| Sector and country funds | 41 | 0 | 7 | 34 |
| Commodities | 9 | 0 | 2 | 7 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +0.68R, following the price. Stop-loss raised 694.12 → 699.25. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +1.44R, following the price. Stop-loss raised 106.48 → 106.92. |
| Exxon Mobil (XOM) · Company | **Stop raised.** At +0.18R, following the price. Stop-loss raised 156.60 → 157.13. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.50R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** +0.03R, holding 2 shares. Stop-loss 1223.31. |
| Caterpillar (CAT) · Company | **Holding.** +0.11R, holding 1 shares. Stop-loss 542.28. |
| Canada (EWC) · Sector or country | **Holding.** +0.79R, holding 119 shares. Stop-loss 57.36. |
| Japan (EWJ) · Sector or country | **Holding.** -0.02R, holding 76 shares. Stop-loss 87.99. |
| Spain (EWP) · Sector or country | **Holding.** +0.16R, holding 120 shares. Stop-loss 55.77. |
| HDFC Bank (HDB) · Company | **Holding.** +4.90R, holding 51 shares. Stop-loss 27.44. |
| US government bonds, 7-10 years (IEF) · Index fund | **Holding.** -0.63R, holding 108 shares. Stop-loss 91.43. |
| India (INDA) · Sector or country | **Holding.** -0.35R, holding 2 shares. Stop-loss 53.93. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.82R, holding 97 shares. Stop-loss 70.73. |
| Eli Lilly (LLY) · Company | **Holding.** +0.26R, holding 3 shares. Stop-loss 1367.29. |
| Microsoft (MSFT) · Company | **Holding.** +0.16R, holding 10 shares. Stop-loss 484.11. |
| Nvidia (NVDA) · Company | **Holding.** -0.10R, holding 1 shares. Stop-loss 153.52. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.24R, holding 5 shares. Stop-loss 39.99. |
| Procter & Gamble (PG) · Company | **Holding.** +2.40R, holding 2 shares. Stop-loss 171.94. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.01R, holding 1 shares. Stop-loss 193.52. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** -0.17R, holding 1 shares. Stop-loss 37.59. |
| Natural gas (UNG) · Commodity | **Holding.** -0.49R, holding 401 shares. Stop-loss 10.42. |
| Oil (USO) · Commodity | **Holding.** -0.03R, holding 28 shares. Stop-loss 145.06. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Stock And 2 Chip Equipment Picks As US Export Rules Tighten](https://finance.yahoo.com/technology/articles/asml-stock-2-chip-equipment-061649786.html)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  Washington is quietly redrawing the map for advanced chips, and the latest US defense bill puts semiconductor equipment makers in the spotlight.
- [Nvidia, Broadcom, ASML, AeroVironment, GameStop, and More Stocks That Explain Today’s Market](https://www.barrons.com/articles/stock-movers-2ef8674b)  
  <sub>Barron's, 24 minutes ago</sub>  
  Stock futures slipped Wednesday as investors turned cautious ahead of the Federal Reserve's interest-rate decision and the release of Broadcom's...
- [ASML Layoffs Alert: How to Play ASML Stock as the Company Cuts Fewer Jobs Than Initially Planned](https://www.google.com/goto?url=CAESyAEBxCJF1zaGpYDntJx4ut1DAIsgNaGrlgUEyO6-BmYeBZ8JlhYi49dfs1hOZdChBuXehyE6nYyXN7SsZWGWx5bxoQZfSTgDXIPtrlQGBB6RDnitcgqYvlMUNJigS-WZ3ZydgafwYnxBYa2dWiwHaVk8Gu0bvfgh8vaEWREOa2HEs24HRfuRxVAvC3H2vMRAAQf3PYLsSzhcdJBZU0n3KTzRB4GOgkv6H8Qx3en-6jxCEPAvlaN-DXUdLzUNGnJglr47LTv7Lf8W2Q&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>Barchart.com, 18 hours ago</sub>  
  ASML Holding (ASML) stock is in focus after the semiconductor equipment specialist recently said it is now considering eliminating about 441 roles in its...
- [ASML Is Down Nearly 20% Over 6 Months: This Massive Bank Says It Will Double in 12 Months](https://www.google.com/goto?url=CAESwAEBxCJF1zfEPrWUNLgBO5-ZGjf7NmctMWcbaENzRIl_cLGrn-2ZO3c7krZwm5Rzb6c78bqv2Pcf8qDiSXrBe_QHcjK0fYuAOal0t9q3or1l3J_c5UzVY7FDnol_8d9Bq6UPdmQeBddJcIYyGPn4KxIRe3mSgB3cc2skF5DGoFA4X-sgmKKeD-prNE-3x9m7X81Hi2nj8XXc1H2OpmzeO4TMnakkB7mEbvBChkYmeNPSeAHnuDCDTa-EVac3d5VjUnI&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>24/7 Wall St., 57 minutes ago</sub>  
  ASML (NASDAQ:ASML | ASML Price Prediction) currently trades at $1,329.57. Wall Street's average price target of $2,077.25 suggests 56.2% upside.
- [ASML Stock Falls as Firm Warns of ‘Potential Unintended Consequences’ of U.S. Chip Curbs](https://www.google.com/goto?url=CAESrwEBxCJF16drzJhjD8WObB78EjuMr_CgqWUqUmUIUq3GTMjOHc_QWa-SRr51dIN5DWbxhqm3CaSTxQtHOwf767cnwY9eIGfp5UogjemNrUBe_ZveXUQ_ufRQ4MOeVObdSCNd5p1UMxa6EiZdA5TX1aaJ7AeAO01SfOQTBXC-Q7p_bQOVCqo-tJ28rEW7Y2z0lywUb-jfJXO9a96vbXPrqBXY6LyISfa_VWVAJNYL538U&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>TipRanks, 13 minutes ago</sub>  
  Shares of Dutch chipmaking equipment giant ASML Holding ($ASML) fell 2% to about $1304 early Wednesday. This came after the company warned in a statement...
- [Lam Research Plunges 41% in Six Months: Buy, Sell or Hold the Stock?](https://www.google.com/goto?url=CAEStAEBxCJF16gcv6k8KKLgW69qZOvikUHBEvXNcMxDJkjuLxOy-TkGYdn7nrdrajWnBYEJJu1gnpLI3bcTeBHXG18lULHhm0xqeKEoxT1vS5P3Cdv_ZyqBJpKLmUMtEq5Et8qEGZ8OeWtF09ELg6ZTgYAaNC9mt8hJoflOiXKc8RoLFLIdZlMuOOv8tFMPsUdZFg3Mo5RzXtR9xVsex2urfOfqY26ygpERNlKlz70iEPebg9JrZws&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>TradingView, 3 hours ago</sub>  
  Lam Research Corporation LRCX shares have fallen 41.2% over the past six months, even as the company delivered record quarterly revenues and profits.
- [ASML Holding(ASML) Stock Price Today | Quotes & News](https://www.google.com/goto?url=CAESiQIBxCJF15F5PsosS1_4rXnanayuqA57SWhScINmw9QGLXmO5SZ35w40sOkJNn8BZ2GSke9v-ys2LuftV7bXqrUlwQ1O7JfLHQRuOs2rxFVGcXuOnBTdk-xqOQfxkqTywCZMjpADbZBOCEXVZZnevxPgfZVXRcqAxBd5ev999SFQ8uMFh339tfnF9tOuAcHyyoI133uc5Fae8l4UWznwoprqwHkbIJsfVuPQi0SXQ4IAo1TkNiJaSNwwfBQi66Ixhvkggg5T1xq1Afu0HLddnhr4ckvikBJS8C7TEWLFQ8uKvLye5BSevHaVYpQ17M_myRqEmwzmuKc_qMeImWXjVPVKA_mM42wrr0BN&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>Moomoo, 24 hours ago</sub>  
  Track the latest ASML Holding(ASML) stock price, quotes, financial information, news and analyst rating on moomoo App for your stock trading and investing...
- [Major Chip Stock Sounds Alarm on Looming U.S. Export Controls](https://www.google.com/goto?url=CAESjgEBxCJF1xF0KmhbM_loEIKm2jrbS8H-lnHpYknwk4TSLb6Bbhdfe6RT2VrQPdqMbpfd5xZkRsSFkUlawFLhpU3-rdOe0ieLlCCrLX8kmiM7tvTOwhMA_W44QYP1iJQpUfcmQpL_FwpRe2zv8FhsmUf-hxtDkEbaapKSEhJJQTYI2xX44LgManCSfBA8S3yQ&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>Barron's, 46 minutes ago</sub>  
  Existing US and Dutch export restrictions block ASML from selling its most high-tech machines to China but the MATCH Act would also cover some older...
- [ASML warns on US bill that could curb its China sales By Reuters](https://www.google.com/goto?url=CAESqgEBxCJF136HggNDhBQmGFUb_6ib6FE8mQcQjG11eVesaWkqjNGQfDQ3MAsCjwjV8Bau0Tz9niuiZLYyQJJnGbOxgzjRUumKZ0RM3d-pl-NlopT3XfIk4N_2eRyfM3f4-bsPH8OEBss2IZJq6scZ8Qdmmb6FfP9BT7PL-c6U2L3luQ5CEFT5lNxJB9WZdeWAnfRZJ3XXtkS9PPhylufieEZ1HvOiAysH7w56Lg&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>Investing.com, 1 hour ago</sub>  
  AMSTERDAM, Dec 9 (Reuters) - Dutch computer chip equipment maker ASML warned on Wednesday of the "unintended consequences" of a bill under consideration by...
- [ASML Dec 2026 1490.000 call (ASML261211C01490000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXj3FafERLs9SueQhFPRORtp0eg-q3CGHEVV23u2y3OLvdAriwlB32bD5vALee29A2UYwx0yk55_WUe4Lk24gq0LjYhKqKzDtbT183rEERyvOj3Tc69mzyYwV6o1FS9GIjfIRdVV8XAvBaXQuxUs3De1aDcF4&gsessionid=95Ea7qZJ3aBtf3QWHy6s-BvUAuEt36LZkQU9_PProD2M2NWoeQP42Q)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1490.000 call (ASML261211C01490000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,311.50 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 1,365.47 (-4.0%), 50d 1,537.16 (-14.7%), 200d 1,594.85 (-17.8%); 50d below 200d
Momentum: RSI(14) 40.0 | MACD -58.466 vs signal -66.720 (histogram 8.254)
Returns: 1d -1.4% | 5d +0.0% | 1m -13.3% | 3m -22.3%
52-week range: 1,015.43 - 1,989.44 (now 30.4% of the way up)
Volatility: ATR(14) 58.89 (4.5% of price) | annualised 20d 55.8%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 505.48B
Valuation: trailing P/E 32.37 | forward P/E 20.49 | P/B 1,126.12 | PEG n/a
Profitability: profit margin 34.1% | operating margin 38.6% | ROE 65.6%
Growth (YoY): revenue +55.2% | earnings +135.9%
Balance sheet: debt/equity 8.9% | free cash flow 10.37B
Risk: beta 1.37 | short interest 0.4% of float
Next earnings: 2027-01-27
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 missed
  2026-09-30 beat by 17% | 2026-06-30 beat by 9% | 2026-03-31 beat by 7% | 2025-12-31 missed by 5%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: strong_buy (mean 1.37 on a 1=strong buy to 5=strong sell scale, 16 analysts)
Ratings: 7 strong buy, 31 buy, 2 hold, 1 sell, 0 strong sell
Price target: mean 2,082.45 (+58.8% vs last close), range 842.10 - 2,862.11
Recent rating changes:
  - 2026-10-15 JP Morgan: main, Overweight -> Overweight
  - 2026-07-16 JP Morgan: main, Overweight -> Overweight
  - 2026-07-16 Wells Fargo: main, Overweight -> Overweight
  - 2026-07-16 RBC Capital: main, Outperform -> Outperform
  - 2026-07-14 RBC Capital: main, Outperform -> Outperform
  - 2026-07-06 Bernstein: main, Outperform -> Outperform
Institutional ownership: 20.0%
Largest holders: FMR, LLC (1.5%), Fisher Asset Management, LLC (1.2%), Capital World Investors (0.9%), Invesco Ltd. (0.7%), State Farm Mutual Automobile Insurance Co (0.7%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 1,915,500 shares
Distinct insiders: 0 buying, 0 selling
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Caterpillar (CAT) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Caterpillar Inc. (CAT) stock price, news, quote and history](https://au.finance.yahoo.com/quote/CAT/)  
  <sub>Yahoo Finance Australia, 4 hours ago</sub>  
  35,021.03% · Previous close 563.69 · Open 568.91 · Bid -- · Ask -- · Day's range 552.57 - 569.40 · 52-week range 508.11 - 1,073.46 · Volume 2,549,132 · Avg.
- [Caterpillar (CAT) Stock Chart & Technical Analysis](https://www.stocktitan.net/charts/CAT/)  
  <sub>Stock Titan, 17 hours ago</sub>  
  Caterpillar (CAT) stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [CAT,TPR,DELL,ODFL | Stock Prices | Quote Comparison - Yahoo Finance](https://www.google.com/goto?url=CAEScQHEIkXXCye3MNWSVfk0Wjk1cX9Ecu2-ZHePa2mPEZuTmtrAEn6yCXkS5ehLNkvLFMz5Np65C-vwEJ99EPgp0iUv_8YiGpGx1kdEXioqt8jsxRkJhaN-m3pMbQ9MH9yieNXT9fZJc49kkeGbZHUUhmKR&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  View and compare CAT,TPR,DELL,ODFL on Yahoo Finance.
- [CAT Sep 2027 490.000 call (CAT270917C00490000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXT8WIJpE2zNcUoAhXdsnb8N5aqo28KdeovFnb41gqaYJFDltT7v7OIQwIUPr5mfVVW0KW9mVldeHEes6oY7LNZPkWQwjHo3Ia33PbQyYGbou69z_wyk-eaW_k9LYBlvIGGBojph82Mc-7-l8O&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest CAT Sep 2027 490.000 call (CAT270917C00490000) stock quote, history, news and other vital information to help you with your stock trading...
- [Manufacturing made up 46% of Georgia's new jobs announced in 2025. Caterpillar will fund worker training.](https://www.google.com/goto?url=CAESnwEBxCJF1_AX5pXJjURwrIHfew8b4wiuWTzcDn0HNoXjH4QOE6bsKS8cuT5mTPMgbLpNYl_r1X5VVyLRfe04K_GUjxK1Ol4whqGQdFsz_kj9ox23rbWSeWEswsbWbnmL7qBKvVwjfjSwracuhmSKoTXAx0qRTnkER1N4hvz1_CnV42N702Egr0Gt-rnJWpbEBKEMSN0DkFIxyH0gUNE1W1s&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Stock Titan, 23 hours ago</sub>  
  Georgia is the seventh allocation in Caterpillar's five-year, $100 million initiative; technical colleges and career academies will help train workers.
- [Caterpillar (CAT) Could Be 31% Undervalued After Recent Selloff](https://www.google.com/goto?url=CAESoAEBxCJF1y4VlmyI7nVaJpfBxygK5wUa_GuypgkoRlJzQSPIxjCN4ZKDhLPQVvvEiRXU_zbEdyUuAaxjSDWScaq7NZlnRtf3LZgJccqchaJcYzcR3IhSgn32jPQg3oGeQo6AuFvt5jFJXKA-NpGeadG_hSswSKvGq2UKl5fgfTgGHWHyKKd2_WDTmFQJLZW9lTWmqFZVinLFgv0lLy2DX5Xj&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Caterpillar stock reaction after workforce initiative and recent selloff Caterpillar (CAT) has been pulled in two directions lately.
- [TPR,CAT,DELL,ODFL | Stock Prices | Quote Comparison - Yahoo Finance](https://www.google.com/goto?url=CAEScQHEIkXXIA1F_SIOaad6qB0ItCCHJlLkD38oIeZkYM-DAzk-SBc6hBOH-EoZoHspVr9vsoSaZcB4pZw75mBqHGTBbPTFnM5w65JF8SPQtwfmJF5n25gT1kcn8A9js0CWELDKyfUIyO6tRQOIKRsOxTfL&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  View and compare TPR,CAT,DELL,ODFL on Yahoo Finance.
- [CAT Sep 2027 410.000 call (CAT270917C00410000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXVCC6A4cKo1TOue_f1i_bZYINia8PvnwW6bwBtDEzRTpnoONg3aGKG4lxTG-StGWqAK-y7jlEP23bIj3mL321_23I-rbF4CoOpLkMT7u6GNxBlMJ9BxeNCnu4mQzEm58F9jx6FadhYHcZA_7u&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo Finance Australia, 7 hours ago</sub>  
  Find the latest CAT Sep 2027 410.000 call (CAT270917C00410000) stock quote, history, news and other vital information to help you with your stock trading...
- [CAT Dec 2026 592.500 call (CAT261211C00592500) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXpZ6V7p_DubMrI_6EbGXkRhf01wQlEdEAsF-9RWtted4haLCKqrnad0Es1p4TgD2MVIdcl9apSmbtlNq3RByhcWdDOXaeJYwvKUmPztmUDa_DwySg2fDVVwuu5zht52Govu0nHNVdCZazJ4t57Rw-QOST&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Interactive chart for CAT Dec 2026 592.500 call (CAT261211C00592500) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 495.000 put (CAT261211P00495000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXX-eZpcZBnqbO4M-a5Li9ZGPV0TnvzZdDXa4WInCzMroYh6qOK6O4d-9aBYZEbsQGrH8xprz3vJ872rdssDpxaMlerDkmY9x19ZdIEvXIpamcAHQGHmT3zPM0gujyHmtW-UuKlcn4buPgfYGcCXZxt66KT&gsessionid=IfuCiJrisKjpo3eBFmEztkXfJAFXMtxv8nF56x94lM6YUO-YttKXxg)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 495.000 put (CAT261211P00495000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 569.33 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 568.77 (+0.1%), 50d 657.27 (-13.4%), 200d 792.77 (-28.2%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD -19.922 vs signal -27.771 (histogram 7.848)
Returns: 1d +1.1% | 5d -2.9% | 1m -4.9% | 3m -29.3%
52-week range: 510.45 - 1,064.90 (now 10.6% of the way up)
Volatility: ATR(14) 24.07 (4.2% of price) | annualised 20d 48.5%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 260.52B
Valuation: trailing P/E 22.35 | forward P/E 17.70 | P/B 12.13 | PEG n/a
Profitability: profit margin 15.2% | operating margin 18.8% | ROE 56.1%
Growth (YoY): revenue +17.3% | earnings +46.1%
Balance sheet: debt/equity 210.4% | free cash flow 3.97B
Risk: beta 1.65 | short interest 2.5% of float
Next earnings: 2027-02-02
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 in line
  2026-09-30 in line | 2026-06-30 beat by 31% | 2026-03-31 beat by 19% | 2025-12-31 beat by 9%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 1.97 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 2 strong buy, 15 buy, 11 hold, 1 sell, 0 strong sell
Price target: mean 807.26 (+41.8% vs last close), range 575.00 - 1,027.00
Recent rating changes:
  - 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - 2026-11-02 Freedom Broker: main, Buy -> Buy
  - 2026-11-02 DA Davidson: main, Neutral -> Neutral
  - 2026-10-30 JP Morgan: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
  - 2026-10-30 Wells Fargo: main, Overweight -> Overweight
Institutional ownership: 74.5%
Largest holders: Blackrock Inc. (8.2%), State Street Corporation (7.5%), Vanguard Capital Management LLC (6.6%), State Farm Mutual Automobile Insurance Co (3.1%), Vanguard Portfolio Management LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 47,091 shares in 10 transaction(s) | sold 32,401 shares in 1
Net: +14,690 shares (+1.3% of insider holdings) | insiders hold 1,130,257 shares
Distinct insiders: 1 buying, 1 selling
Open-market purchases — insiders spending their own money:
  - 2026-11-02 FISH JAMES C JR (Director): 1,000 shares, 620.39K
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-08-28 CREED JOSEPH E (Chief Executive Officer): 32,401 shares, 26.21M
(1 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Elbit Systems (ESLT) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Elbit Systems Ltd. (ESLT) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  18,385.25% · Previous close 720.23 · Open 736.11 · Bid 729.80 x 100 · Ask 737.98 x 100 · Day's range 730.57 - 739.41 · 52-week range 497.40 - 1,016.06 · Volume...
- [Elbit Wins $150M Tactical Communications Deal](https://www.briefs.co/news/elbit-systems-wins-approximately-150-million-in-tactical-com/)  
  <sub>Briefs Finance, 17 hours ago</sub>  
  Elbit Systems awarded ~$150M in five-year contracts to supply E-LynX radios and next-gen HCLOS SDR systems; boosts backlog amid strong quarterly revenue.
- [Elbit Systems Shares Rise After Signing $150 Million of Radio Systems Contracts With International Customer](https://www.google.com/goto?url=CAES1AEBxCJF1ziXqzHrM5srEN_u7-ZAoo778W3kYYbaCKgXleSL31q1lNSnAcyedKt2grW-xk3wE0eTqNhGk7G6ixfEsfwNadlravX2ABySevY4e3NgwhhlG-80-RPhq_VrYZuVPYHXXvgQERhppVVt-DWY4KKSRtuom18X7AsEeAaaKDGkkYY24m3AfohFahA8u9eoIeuhzMfVtFw2c5iwZYOTPYL4FEiH6q4uuRSKy_gyg1ax1f1qvi5ZNfVBOxAy_9-s3TN-LQRJp6hq_SsTRvAmfkibAg&gsessionid=2sn_zs40sF2EC8YNeVk-dwyDvPNbhv5nLe8L5t6B3Nv_x7oaCWnalw)  
  <sub>marketscreener.com, 19 hours ago</sub>  
  Elbit Systems shares rose 2.3% on Tuesday after the company said it signed $150 million of contracts to supply advanced tactical communications tools to an...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 745.45 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 703.64 (+5.9%), 50d 714.30 (+4.4%), 200d 785.54 (-5.1%); 50d below 200d
Momentum: RSI(14) 57.6 | MACD 4.452 vs signal -3.075 (histogram 7.526)
Returns: 1d +0.8% | 5d +4.0% | 1m +3.3% | 3m +3.0%
52-week range: 500.73 - 1,014.33 (now 47.6% of the way up)
Volatility: ATR(14) 22.02 (3.0% of price) | annualised 20d 41.6%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 34.95B
Valuation: trailing P/E 51.16 | forward P/E 36.59 | P/B 7.64 | PEG n/a
Profitability: profit margin 7.7% | operating margin 9.7% | ROE 15.8%
Growth (YoY): revenue +17.2% | earnings +32.1%
Balance sheet: debt/equity 22.6% | free cash flow 362.77M
Risk: beta -0.38 | short interest 0.9% of float
Next earnings: 2027-03-23
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 4 beats
  2026-09-30 beat by 9% | 2026-06-30 beat by 10% | 2026-03-31 beat by 16% | 2025-12-31 beat by 16%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: none (mean n/a on a 1=strong buy to 5=strong sell scale, 6 analysts)
Ratings: 0 strong buy, 1 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 837.33 (+12.3% vs last close), range 739.00 - 935.00
Recent rating changes:
  - 2026-10-05 Jefferies: main, Hold -> Hold
  - 2026-08-19 JP Morgan: main, Neutral -> Neutral
  - 2026-06-24 Jefferies: main, Hold -> Hold
  - 2026-05-27 Jefferies: main, Hold -> Hold
  - 2026-05-27 JP Morgan: main, Neutral -> Neutral
  - 2026-04-13 JP Morgan: main, Neutral -> Neutral
Institutional ownership: 26.6%
Largest holders: Clal Insurance Enterprises Holdings Ltd (3.5%), Vanguard Capital Management LLC (1.6%), Van Eck Associates Corporation (1.2%), Y.D. More Investments Ltd (1.1%), Altshuler Shaham Ltd (1.1%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 19,307,370 shares
Distinct insiders: 0 buying, 0 selling
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Alphabet (Google) (GOOGL) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Quantum Computing Stocks: MIT To Install First Google On-Premise System](https://www.investors.com/news/technology/google-stock-mit-quantum-computing-research-lab-2027/)  
  <sub>Investor's Business Daily, 1 hour ago</sub>  
  MIT will install a Google quantum computer in a lab in 2027. Quantum computing has been viewed as a catalyst for Google stock.
- [Warren Buffett Admitted He Missed Out on Investing in Google Early. Alphabet Is Now Berkshire Hathaway's Fourth-Biggest Stock Holding.](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-admitted-missed-investing-100502621.html)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Alphabet stock is down now, but there are reasons to suspect it will rebound.
- [Where Does Your Gemini Question Go?](https://www.google.com/goto?url=CAESmwEBxCJF15WF8dGeR0pfMl-5zsJ2TyLkz6momy_T2jWPZhJIVWvSTOvGBXx7B2i4CI4MISpdSxh2YdJifiX7Bg8g-KbxV8MApdbO4V6JJ0NKLrIKAeBcma-iWDzFGznFrE-j4a9FHB7ZbI94F8-RO7sMoo8nYwZQgD3g98jXFDAwfmYAw5MvckCghpXYx4a_N6avb4rqjI28xt-lMQ&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Trefis, 5 hours ago</sub>  
  Today's big story: Fed Hike, Shutdown Risk: Last Time, Stocks Fell 8% A question to Gemini makes the same trip as a question to Claude.
- [Forget Search; Google's AI Supremacy Seems Inevitable](https://www.google.com/goto?url=CAESlwEBxCJF12SxXN6Bn6O9k3UK7RSVl6KCDgF56PdkOjyxI3cxXBEK5KE_M9EmAhpSP8yUlxoF-iGTp3vasvVobr67xQ-_Pj9I-GKcZBUNrkpfKzacfhmiZU5DuQDcRg6oWP0URnix9oqmn91bmRwRrhBcRTjEYb7K_ZssaDm29j-_2AqXtp8bG6ODWFD1EmZBFqMcaqxzBOaE&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  Alphabet remains a 'Strong Buy': its integrated chips, models, cloud, and distribution support long-term AI leadership. Keep accumulating on dips. GOOGL...
- [Google Cloud Doubled, the Stock Fell. Is Alphabet (GOOGL) a 2027 Buy-and-Hold?](https://www.google.com/goto?url=CAESmwEBxCJF14Z_tsUf4f_iNh8Zvmjjk1IDxYIa3beHEsOx3G8BBodXh8FMG-VG3XZ9DCuOwKPzUsYa0Hkr38mwZ-wSIUPHVHwsf0MBSp6rcPH7K6hBgvCq5GhY57VCQwzB81Y2ZfKmNAXnpATHoypR-d-QBXKgPEqnjwJ7ckFOhW1lEmEqoi4g6robwvIxsY5D6MPLYmcd5EIbqGr2lg&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  Alphabet Inc. (NASDAQ:GOOGL) holds the 8th spot on our list of the 10 Best Stocks to Buy and Hold For 2027. The last few months of 2026 were a reminder that...
- [GOOGL Jun 2027 295.000 call (GOOGL270617C00295000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXAU68-s6lngQAJPv6UY-724qoYs_fzGvXpTEjpHvoMUS7y3WWUQcC7o9bj6OOqqEwJdtm0basUpxb_k1OeD-SwmDs3QwRp312jiud-DYHIi6Qrx3DaU5KQSQlNJsLkornV078uGsP8d6jCUyWgH4&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest GOOGL Jun 2027 295.000 call (GOOGL270617C00295000) stock quote, history, news and other vital information to help you with your stock...
- [Alphabet: Easily My 2027 Top Pick, This Valuation Won't Last (NASDAQ:GOOG)](https://www.google.com/goto?url=CAESnQEBxCJF13tYCVMgvQC6n7ryMo-8V2ypscUzf7bs1EMNoXY2JxXhj57GoYWCKk2hwDpLiA88KU-xOqCsgT9XDCsE8fJXQsBw55hVQspEfVI34nbbtz-vSonQBc0p1SwIkkSadwdmHBk7V8Tyipy__BDiRgU0Pw3UfLhWADpK4MLLEFo8FDxjDZr9neOgYhZJtJNSZFfEk9PiFltgRVOf&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  I reiterate a Strong Buy on Alphabet Inc., my top pick for 2027, with over 20% annual returns expected over the next decade. At $288, GOOGL trades at 18...
- [Why Jim Cramer Bought Alphabet Back and What Fueled Google Cloud’s Surge](https://www.google.com/goto?url=CAESmgEBxCJF1ySdaTS-gT54I36sc3A4hT4uryym2zr3H7GIjhChj3GBK2WlDC2i1acGwpNh0rxf23-8b43u81_VwQpq4sG8XPq4tnN9DkpZPj3t7Lq7_qvBeMUyuJeaABYczt-aBh6y_w1pISlaY_xyJtt1UBrClbIeBVyVWC1n-RAqQCDyZ_XSmchrQRPtkUy_xLse9W6PuYbm_082&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  We just published the list of 10 Stocks Jim Cramer Couldn't Stop Talking About This Year, and Alphabet Inc. (NASDAQ:GOOGL) ranked 10th on this list.
- [GOOGL Dec 2026 275.000 call (GOOGL261209C00275000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXQwtQ47zyFGHTQKTAiEcJjRAltDCXoeT69S32yO0CmjqChTH90NWmo4cnDIVCJAo76McRz7ulTp6pF0eI257hI94PkkMTdrvJJiGccRjtQHbem9VpsQX7vZqKDYbuGOsFdtcswnWHQ-m_LXMX_AY&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest GOOGL Dec 2026 275.000 call (GOOGL261209C00275000) stock quote, history, news and other vital information to help you with your stock...
- [GOOGL261207C00262500 Interactive Stock Chart | GOOGL Dec 2026 262.500 call Stock](https://www.google.com/goto?url=CAESbwHEIkXX3PxNcbPcHd4jg6cBUJ1Ts3KlOTEK-RPAYQ9ErZih7dkaO6KDqKOwk4Il-Imqy9Tyv3ndclS_3HF5p_2h578--gNj2nTVbLTETqX-B8aczccDwWReHMaofRKkmsXobyqeLX67zvNo3dCVlw&gsessionid=hMeAbuXpUPvkfGkSTCwOecOgU4E7isIHD_mdmMhWQrbPAd0Yx8Ihpg)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 283.92 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 285.08 (-0.4%), 50d 307.93 (-7.8%), 200d 335.43 (-15.4%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -4.585 vs signal -6.626 (histogram 2.042)
Returns: 1d -0.2% | 5d -2.6% | 1m -1.5% | 3m -14.6%
52-week range: 265.29 - 402.62 (now 13.6% of the way up)
Volatility: ATR(14) 9.89 (3.5% of price) | annualised 20d 46.6%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.49T
Valuation: trailing P/E 14.99 | forward P/E 18.43 | P/B 5.29 | PEG n/a
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -26.2%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.20 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 14% | 2026-06-30 missed by 4% | 2026-03-31 missed by 3% | 2025-12-31 beat by 4%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: strong_buy (mean 1.42 on a 1=strong buy to 5=strong sell scale, 55 analysts)
Ratings: 11 strong buy, 42 buy, 7 hold, 0 sell, 0 strong sell
Price target: mean 392.67 (+38.3% vs last close), range 300.00 - 500.00
Recent rating changes:
  - 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
  - 2026-10-30 Wells Fargo: main, Overweight -> Overweight
  - 2026-10-29 Bernstein: main, Market Perform -> Market Perform
  - 2026-10-29 RBC Capital: main, Outperform -> Outperform
  - 2026-10-29 UBS: main, Neutral -> Neutral
Institutional ownership: 80.8%
Largest holders: Blackrock Inc. (7.8%), Vanguard Capital Management LLC (6.5%), FMR, LLC (4.2%), State Street Corporation (4.1%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 202,850,992 shares
Distinct insiders: 0 buying, 0 selling
(4 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### HDFC Bank (HDB) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [HDFC Bank Limited (HDB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/HDB/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  HDFC Bank Limited (HDB) · 0.42% · 13.76% · 24.29% · -21.51% · -18.66% · -15.22% · 3,844.83%. Key Events. Baseline. Advanced Chart. Loading chart...
- [HDFC Bank Limited (HDB) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/HDB/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  HDFC Bank Limited (HDB) · 0.42% · 13.76% · 24.29% · -21.51% · -18.66% · -15.22% · 3,844.83%. Key events. Baseline. Advanced chart. Loading chart...
- [VN-Index surges nearly 30 points, with real estate stocks leading the market.](https://www.google.com/goto?url=CAESlwEBxCJF16ns6VZg5mqgMUMZYu3AFduYWFv3Nj-WBakc0agmRNEvT8glco_xWx2pFKz47zNQPBov5qgrjZvFE5vTq0wxy_Im1ueR6GpvEXpeZvR4e5vYpKtqHs_15sf4tS02u4mFqKozC3bJ-sJfqOMloLRe00m0Gpk0JbX0dvQCadntmifiENwsIbBL96qlhKEtdHkJQ6uT&gsessionid=wr6bvbndOTdG7liLJD30xrfNao_n7f6EarcmOe_JxtDpnV9TzxtMhA)  
  <sub>Vietnam.vn, 2 hours ago</sub>  
  The stock market closed the trading session on December 9th in positive territory as strong buying pressure increased in the afternoon, helping the VN-Index...
- [Woman stands on 10th-floor HDB ledge, climbs down to ninth floor](https://www.google.com/goto?url=CAESoAEBxCJF13tNA-A4xQiEjzX1QPSX6O86px9Ig-tAw3PU1bIUFsHZ2HzfbxhfXk26jVURC2DHKZY-74sh9V8ENQc33wcEm5zG0M16K0LK7Qlgjsgo9EwX988qRSKn5o0xgLm3HiheiHmAovXm53jgE3rhx4hZbNFcHZ9W9a7bH0i81peOeaarjXUxadh9OFF1dPkZsmyDew3BL1oOvBQNfmRB&gsessionid=wr6bvbndOTdG7liLJD30xrfNao_n7f6EarcmOe_JxtDpnV9TzxtMhA)  
  <sub>联合早报, 6 hours ago</sub>  
  A 20-year-old woman stood precariously on a ledge outside a 10th-floor HDB corridor before climbing down to the ninth floor without safety equipment.
- [Rare black bird flies into Kembangan HDB flat, refuses to leave: 'Once in a lifetime incident', Singapore News](https://www.google.com/goto?url=CAESgwEBxCJF13d05iL4xrc8VyfUxgZy2iDWhAPyUt8ROKwtCCw7f6OuWpdLWSUCEvmT3xSonJ_YL2J7IT3Ca4dvawTiMEC6K2WU4Ig2ybBCNpFzyAEKDHOk-34m-6oQwrJiptUqiUZDwk89pdlcaokKhOQc34_UnX_HVYmoVWceoC4h4mgfmw&gsessionid=wr6bvbndOTdG7liLJD30xrfNao_n7f6EarcmOe_JxtDpnV9TzxtMhA)  
  <sub>AsiaOne.com, 14 hours ago</sub>  
  A Kembangan HDB resident had an uninvited guest in his home — perhaps one that was more exhausted than it was afraid of people.A rare bird flew into the...
- [Large bird, possibly frightened, flies into HDB flat; resident uses laundry pole to coax it out](https://www.google.com/goto?url=CAESvAEBxCJF15uuYeDz1u1s7UEbN6oyq7AFxq7DDHcISLPH5cEea-CUXh8kwsXy6GL1i0lWzDXg5OEvpzzkNmkgo_Y9_rLY8-Oq8Kg1bqcZIG-OljBnLn5UX9K-MZvJzwCoiHFnMlZBkkpDNrKzXjEnPWGOJq-VZvualb9_tkySKIldSpSfuOy2iUS0947RI__X8DIeoTKttRVaO-YCkd0gTBsWfvkSIiZDyUIk6mQToA17VEf8GrSYTHNORyleTg&gsessionid=wr6bvbndOTdG7liLJD30xrfNao_n7f6EarcmOe_JxtDpnV9TzxtMhA)  
  <sub>联合早报, 7 hours ago</sub>  
  An unexpected visitor flew through a window into a home and stayed in a corner for about 30 minutes. The resident took out a laundry pole and gently touched...
- [11 men arrested in raids on open gambling at markets and HDB blocks in Serangoon and Hougang](https://www.google.com/goto?url=CAEStwEBxCJF1_KY3Kc5Br3ltHH1_n9ElGXDD3fhe1w9h_1E-2kMkUamPCLfV84D0KRyzS02bAVL9qnlCVkkKuJjdlJ-uxo1-1-0v5metfm97gue0gWsSX9kKzC-kSnrWDzvQqgZoFxrLu-KrGI5LrwmyXURN6a8AAelCZytqBKa2Ichj0kc7IGASj0GMq9bFMjSLl32AgigPo3sXSmXA3hdA6mEaK83Ds7hd3BVSzWD6n6DXQZ8tERhFmI&gsessionid=wr6bvbndOTdG7liLJD30xrfNao_n7f6EarcmOe_JxtDpnV9TzxtMhA)  
  <sub>联合早报, 2 hours ago</sub>  
  People playing cards at small tables in markets or gathering to place bets at HDB void decks may look like they are enjoying a neighbourhood pastime — but...
- [Can InCred Holdings IPO deliver long-term growth for high-risk investors?](https://www.google.com/goto?url=CAES0AEBxCJF1xMMD_9NuX0OPcG0DVYwfg83SmuDCjR8UBnQ7kEK9hChFH1gG5w6Rsf-ApeE6S_NmJQZZpAT7w_pgZ8heHfdsmhcEvPcPvcwVowVveJm3aSHwmKMbtL1F8m5DUspu2jYK60P_OjlY2rRhwH-Eb6izvM_Nlq03V-VylAUFPBrpj4Wfs3DjjV6H0dwfmd1nY5l3DhymyZ_p1zgXZDvGnZhB436GHLNTQHFyb2pGgQ-c7_7qkiDsdVUJQkeD3IJNKMyU_9iOBSDMBKGFRzw&gsessionid=wr6bvbndOTdG7liLJD30xrfNao_n7f6EarcmOe_JxtDpnV9TzxtMhA)  
  <sub>The Economic Times, 14 hours ago</sub>  
  InCred Holdings aims to capitalize on increasing credit demand by expanding its customer base and raising funds. The company plans to strengthen its capital...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.52 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 27.46 (+3.9%), 50d 24.74 (+15.3%), 200d 24.97 (+14.2%); 50d below 200d
Momentum: RSI(14) 69.1 | MACD 1.144 vs signal 1.194 (histogram -0.050)
Returns: 1d -0.3% | 5d +0.1% | 1m +10.5% | 3m +30.6%
52-week range: 21.36 - 36.54 (now 47.2% of the way up)
Volatility: ATR(14) 0.61 (2.1% of price) | annualised 20d 24.8%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 146.73B
Valuation: trailing P/E 18.28 | forward P/E 19.84 | P/B 11.35 | PEG n/a
Profitability: profit margin 26.5% | operating margin 36.6% | ROE 11.0%
Growth (YoY): revenue +80.8% | earnings +21.3%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 0.34 | short interest 0.9% of float
Next earnings: 2027-01-16
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 1 beat, 2 in line, 1 missed
  2026-09-30 missed by 2% | 2026-06-30 in line | 2026-03-31 in line | 2025-12-31 beat by 61%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 1.75 on a 1=strong buy to 5=strong sell scale, 4 analysts)
Ratings: 1 strong buy, 2 buy, 1 hold, 0 sell, 0 strong sell
Price target: mean 31.80 (+11.5% vs last close), range 26.20 - 36.00
Recent rating changes:
  - 2024-07-22 JP Morgan: down, Overweight -> Neutral
  - 2019-09-09 Bernstein: down, Outperform -> Market Perform
  - 2019-06-11 Nomura: down, Buy -> Neutral
  - 2017-03-21 Morgan Stanley: down, Overweight -> Equal-Weight
  - 2016-09-14 Goldman Sachs: main, ? -> Buy
  - 2015-03-11 Societe Generale: init, ? -> Buy
Institutional ownership: 14.1%
Largest holders: Morgan Stanley (1.1%), Royal Bank of Canada (0.8%), JPMORGAN CHASE & CO (0.7%), Temasek Holdings (Private) Ltd (0.4%), Invesco Ltd. (0.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 0 shares
Distinct insiders: 0 buying, 0 selling
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### JPMorgan Chase (JPM) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [JPM Sep 2027 320.000 put (JPM270917P00320000) interactive stock chart](https://uk.finance.yahoo.com/quote/JPM270917P00320000/chart/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Interactive chart for JPM Sep 2027 320.000 put (JPM270917P00320000) – analyse all of the data with a huge range of indicators.
- [JP Morgan Chase & (JPM): JPMorgan prices $3B subordinated notes due 2037 at 6.216%](https://www.quantisnow.com/insight/sec-form-fwp-filed-by-jp-morgan-chase-co-6822117)  
  <sub>Quantisnow, 12 minutes ago</sub>  
  JPMorgan Chase & Co. is selling $3 billion of fixed-to-floating rate subordinated notes maturing December 15, 2037.
- [JPM stays Underweight on NVIDIA bonds as 10-Q deadline nears, sees months of scrutiny](https://www.google.com/goto?url=CAESsQEBxCJF17DaH5BwCqiM3_VsDtkcmgKshRkyFSxlnosxD1P4fyPztK5Br9HV3XUUN8dWBjn1BtGmyHVoZNoVU-J31XeWQgFX9GjAyEbPR_64SVjjdFUxW4cKQqrG-zMIlHWpdTnnCnQ2RISaj3OBIqPP73jggEO0i-KvYlWxNxKlmdhdkVJonauxIEr-OBypvk9iQzLDwaHcC4AbU2AacTPkubWhPs4BbDrr3ygWSlsCSZ8&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>investingLive, 15 hours ago</sub>  
  J.P. Morgan keeps an Underweight on NVIDIA bonds, saying spreads don't pay for months of scrutiny after control weaknesses and an export-control probe. A…
- [Key facts: JPMorgan sees no leak evidence; $1.65 dividend; target cut](https://www.google.com/goto?url=CAESugEBxCJF14Ll4quIY_O1HimmZ1uIB9k09uBxXiN71825KfpuLLKZw78gb6WCalqUc1-Fo7DAPGydaYfuAOhLp6YABLtcLEScBoarbED5GCauDuhVfysuzKt-j6uyNW6PyK5uVJHeSa5K9787RAn84A5HgV_YgbIsnPa_IUkWme_J55R0bg5FuaNmYEXLJIDsIBZat3mcidqh2iOOxuUimy0WZzO40JvaKFHEnZ1CR6ivd6W13cNZGrDnkC4&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>TradingView, 7 hours ago</sub>  
  JPMorgan Chase said it found no evidence of alleged company or customer data leaks on the dark web. Shares fell as much as 3% to $305.38 Tuesday,...
- [JPMorgan Stock Falls As Bank Addresses Dark-Web Data Leak Claims](https://www.google.com/goto?url=CAESuAEBxCJF18H7ula1EJuD6XMIHHgw61iovI3gKUFcw5Sxl6WxmoOORsX0D6FkZCru89qMPFGwnawnY6zZOJCL-aBtQ42idNYJ37-YuGcLvPjHgNJjPGR01D17Wez0fNfHDdnVyZzmTTdY2jszTrd5pKtuzll-CEv06dWNsJHfZmm1jZkSIu5koGf_zpHuMbbzwdrx2gNJPUe7SDMiwRaUy4h25lDvDzcDT1xL-SJpwEBQMlSf9Ju_3WA0&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>Benzinga, 20 hours ago</sub>  
  JPMorgan Chase & Co. (NYSE: JPM) shares are falling Tuesday after the bank addressed claims circulating on X about an alleged data leak.
- [A quarterly dividend is declared for JPMorganChase common shareholders.](https://www.google.com/goto?url=CAESlgEBxCJF10JWi97CrPZQECtQN0z14zNwDzfiwSr3Qw4E-yXk1gL3eK4iGGxnu0EmcNvtsdUUG6HFVVc82DsSe7cyc6uHVGkya16GYf5gcgdmcjeSPaHewic9NiJK57u3DbglAgFRH4V1_tmw_LgbxltBMUFYO3EOtSuKV1FAAR3YXllGm9Ha8HipFCYtU-Zak3Fqk1r40NM&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>Stock Titan, 17 hours ago</sub>  
  Article. NEW YORK --(BUSINESS WIRE)-- JPMorgan Chase & Co. (NYSE: JPM) (“JPMorganChase” or the “Firm”) declared a quarterly dividend on the outstanding...
- [JPMorgan Chase Stock (JPM) Falls on Reports of Data Leak](https://www.google.com/goto?url=CAESjwEBxCJF12PB4VSbGLNm-PeQaExynpx6dOsmtL93A9bWN702B609BLgkpVNs4f4Tul8yhBrOJbssQFKKBnKW0sJXzA1etKC5CsVy4tbWwqBu61rNUF827xciH8lTLf6PXiCXRehoKA63k5p13IH3k5Za27PhSHJdNowD6YTxtzC5i3hMUxQMDYvPLYp54Z-ACA&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>TipRanks, 21 hours ago</sub>  
  JPMorgan Chase's (JPM) stock is falling as the largest U.S. bank denies reports that it has suffered a major data leak. Shares of JPM are down 2% after...
- [JPMorgan Stock Has Stalled While the Bank Keeps Winning. Buy, Sell or Hold?](https://www.google.com/goto?url=CAESrwEBxCJF12e_9Jqy3i1_H784aqPDie06oWfzzGjlA4F2cZXoqmnUYOmBXoOwxleWnuBzLfHnwdvWQXV-uUsArC5eGqexenluBdKNVyWyaLGCy-pZZSMQDWKXVeO5FxkwkNC-FWSYPHZf7TQ3bwbrPhXN559JlawF-IM46QmXCI4fXErcQCKKnX-cjtc7O5K9roBhsB6HXxtzUWbqO-hiWK71znMPimBa8ub61cIezkAb&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  JPMorgan trades at 12 times forward earnings despite record results, including $15 billion in quarterly net income and a 49% jump in equities revenue.
- [JPMorgan To Go Ex-Dividend On January 6th, 2027 With 1.65 USD Dividend Per Share](https://www.google.com/goto?url=CAESmgEBxCJF10Ccnr-zuKGID7GlR7fQ7BmrgofkN_040pR3utjfNVIOdhEtIbv6ze5uZEa4ZIow573svnh33bGhaTOdnEMc_CfTT7hAtcYHXcHh2TugDFOvu-D09TEDh_A41RCKZzyK9zfxZX0OLui_ZQ0e3h02J9P0sNvdA8dtTdCqwIdCTyZlQvCxQmyUtpdP0jjKKFOhvX5Q8jcy&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>Moomoo, 14 hours ago</sub>  
  December8th (Eastern Time) - $JPMorgan(JPM.US)$ is trading ex-dividend on January 6th, 2027.Shareholders of record on January 6th, 2027 will receive 1.65...
- [JPM Dec 2026 490.000 put (JPM261218P00490000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXDb-2yFHDggWI_mElLHxFRyBqcSEfsWmiRJTrfHpMcM6PtrRM2UwgisxE0zuC0KAHQW1IMAEerkVNLmDZBmteZXDnSvBDmKYG2OIYaRPQ1pJQwg-EcdQm5uOd_3f2guo1upKQ91GOOG4koMMW&gsessionid=a2zOgbxeVYq2Ar96TDoTqAoiaukje9SwN4x9lbh1dtPAlWhb13c7BA)  
  <sub>Yahoo Finance Australia, 7 hours ago</sub>  
  Find the latest JPM Dec 2026 490.000 put (JPM261218P00490000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 312.05 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 323.88 (-3.7%), 50d 331.13 (-5.8%), 200d 325.76 (-4.2%); 50d above 200d
Momentum: RSI(14) 35.7 | MACD -5.710 vs signal -4.935 (histogram -0.775)
Returns: 1d +0.2% | 5d -4.0% | 1m -8.8% | 3m -11.7%
52-week range: 282.84 - 365.18 (now 35.5% of the way up)
Volatility: ATR(14) 7.04 (2.3% of price) | annualised 20d 21.5%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 828.68B
Valuation: trailing P/E 13.23 | forward P/E 12.16 | P/B 2.36 | PEG n/a
Profitability: profit margin 34.6% | operating margin 44.8% | ROE 18.0%
Growth (YoY): revenue +10.2% | earnings +9.9%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 1.03 | short interest 0.9% of float
Next earnings: 2027-01-14
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 missed
  2026-09-30 missed by 7% | 2026-06-30 beat by 4% | 2026-03-31 beat by 8% | 2025-12-31 beat by 3%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 24 analysts)
Ratings: 5 strong buy, 11 buy, 11 hold, 0 sell, 0 strong sell
Price target: mean 372.92 (+19.5% vs last close), range 312.00 - 425.00
Recent rating changes:
  - 2026-11-02 UBS: main, Buy -> Buy
  - 2026-10-15 Citigroup: main, Neutral -> Neutral
  - 2026-10-14 Truist Securities: main, Hold -> Hold
  - 2026-10-14 Barclays: main, Overweight -> Overweight
  - 2026-10-14 RBC Capital: reit, Outperform -> Outperform
  - 2026-10-14 Morgan Stanley: main, Equal-Weight -> Equal-Weight
Institutional ownership: 75.5%
Largest holders: Blackrock Inc. (7.7%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.7%), Vanguard Portfolio Management LLC (2.7%), Morgan Stanley (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 1,583 shares in 6 transaction(s) | sold 10,467 shares in 3
Net: -8,884 shares (-0.1% of insider holdings) | insiders hold 11,180,116 shares
Distinct insiders: 0 buying, 2 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-09-10 LEOPOLD ROBIN (Officer): 2,500 shares, 882.03K
  - 2026-08-11 LEOPOLD ROBIN (Officer): 2,500 shares, 903.52K
  - 2026-06-22 FRIEDMAN STACEY R. (General Counsel): 5,467 shares, 1.81M
(6 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Eli Lilly (LLY) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [LLY vs. JNJ: Which Healthcare Giant is Worth Buying in 2027?](https://finance.yahoo.com/healthcare/articles/lly-vs-jnj-healthcare-giant-111700827.html)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  The healthcare sector offers investors a combination of defensive characteristics and long-term growth opportunities. However, Eli Lilly and Company LLY and...
- [Is Lilly Stock Paying You Enough For The Swings?](https://www.trefis.com/stock/lly/articles/632410/is-lilly-stock-paying-you-enough-for-the-swings/2026-12-09)  
  <sub>Trefis, 4 hours ago</sub>  
  If you own Eli Lilly, the maker of the weight-loss and diabetes drugs Zepbound and Mounjaro, you probably hold it next to funds that follow the stock market...
- [LLY Targets 4 New Obesity Drug Launches by 2030 to Extend Its Lead](https://www.google.com/goto?url=CAESpgEBxCJF19pvRUSaM3wKZr8Jm0JPaUIy75U97XdT46LA3Vfgt4ng107qlHU32ZoZSPG9U5g1QQFUIgdYTq0IzNeogMwk14kQCtBB3plkxbJU8l7X-jNMxUQrbkkplliKEBHk0cWk_Uvfh2fXVeQ0-eayPJPQsMQ0EPdqCykjeB2hrjQKpPf9zuBuUFo7HQ10Z_dHOa0K1-OyI6nCmFE4fu3tP_B_0uwY&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Zacks Investment Research, 3 hours ago</sub>  
  Eli Lilly eyes up to four new obesity drug launches by 2030, betting on a diverse pipeline and wider patient access to sustain its market lead.
- [Rep. Harriet Hageman Buys Eli Lilly and Stock, Buying Up To $15,000 Of LLY](https://www.google.com/goto?url=CAEStwEBxCJF18DafEes0GqEOp-bjU06Q-2Dy8T_3v7NmshR67XfgyH1LpN6sMhbf0fEz7pu61GcBUGajpeAiQiE3-VNt-9-sDHH4lDk8nl1FLXA3YXwB-NqD_ocZb0qfgLutLaJYF6DnSYJ_Wos1W1YtPFItoCBHVDMD6aYn8cKW7MuaBXcGHAmVI92FdfLvnEdJDIoPn8kDxXCX88ktlPjSk4F3btVY4cbpH3zm6R7-CbP54iifESRHag&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Benzinga, 22 hours ago</sub>  
  Rep. Harriet Hageman, R-Wyo., bought $1001 – $15000 of Eli Lilly and Co. (NYSE:LLY) on Nov. 17. The disclosure was filed Thursday, with a 16-day reporting...
- [LLY Dec 2026 860.000 put (LLY261204P00860000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXcuB05E4oQuGk07QbX4TBITa-dicxCni_oLUcHdwoxP7L5GYsc-6ksI4PEKEo4LjBJheKgvSv4cJj9boL_TjHDpGyVA_hEMsKpxhx7JKpBknbPc_1kp1nBW8EQeRWkC5PUV5EQWMUwTAty-Iq8q4wV3pu&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Interactive chart for LLY Dec 2026 860.000 put (LLY261204P00860000) – analyse all of the data with a huge range of indicators.
- [LLY Jun 2027 1300.000 put (LLY270617P01300000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXzi8M3PkQCUTKW8LZhbwY425qyft7wjWJEEsLpYowlu134wDkUtjUZSXlp11qRyfJhjcHpb127TyYzCpPn2po8ZilVOADvaY2Yw69KU0ocvd3rgbyavhuo-Q2J4j98kDUQyiPVMMTN1omB1jy9Isitb_1&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Interactive chart for LLY Jun 2027 1300.000 put (LLY270617P01300000) – analyse all of the data with a huge range of indicators.
- [LLY Dec 2026 975.000 put (LLY261211P00975000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXaPN9p8Niyf83fIQNBjhpiCXRA_lAJ8OubTlp70aErPxDGbcahE0DKobTz6KLj1qCvJ2qVWaxFy4bStACnJwNc4EFcHw1US3tH88jWQD8-j43EvAfvo8khrZYtmAUTW-zQVXdo8kiWJNHl9eWRNRFPWND&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Yahoo Finance Australia, 2 hours ago</sub>  
  Interactive chart for LLY Dec 2026 975.000 put (LLY261211P00975000) – analyse all of the data with a huge range of indicators.
- [LLY Dec 2026 1250.000 put (LLY261224P01250000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXMEKOPWjZtmaWwyC3BHZqWZdUjEU8JF4Eh1ec2GFbCINA3tZMn6hzNvr-rdgD_eT5ehr35RNSDCGgoK2XwVV6mklz9weHUAZNwSdwMSxt6Ekc5GD8edWaQ0MLt3HeZH6U8veySPlHjF4AWQ68&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest LLY Dec 2026 1250.000 put (LLY261224P01250000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Jun 2028 1580.000 call (LLY280616C01580000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXukM4tjNYhrNa_s3DzbR3U61b50UJ0s2kYzAaIVKIU4f59uA1Ex3wZHj_AKYnDg-RxFKK6R9fswkkH1o2qsGst1nZYMwtuC9b9-nfKxYrLoV_aNJYSn5zlXeflyyovqvqIldPrpwh2IYOSQ94rXnn_Cdw&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for LLY Jun 2028 1580.000 call (LLY280616C01580000) – analyse all of the data with a huge range of indicators.
- [LLY Dec 2026 1405.000 put (LLY261211P01405000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXQDIXv1aOyEkf-Gu19vNOe7Jdhe3liUJ1NJ6-THf-ZgK3SJNQuSiUcp-Syf6MWdK9jpo-w1uycAxNKgyw6sRvRD8Gv8bwcB7jaIylTLNkv277Z3xU5hrdWhY6ZgDCdSWWCdPO99ESaTmVl9tm&gsessionid=08g6X9I0g7PCH3vzbsyQfSxXoNbRIJT0UHYIsNyJcQo6KzrdcgQXgQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest LLY Dec 2026 1405.000 put (LLY261211P01405000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,417.41 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 1,403.00 (+1.0%), 50d 1,324.62 (+7.0%), 200d 1,139.96 (+24.3%); 50d above 200d
Momentum: RSI(14) 57.6 | MACD 21.923 vs signal 24.190 (histogram -2.267)
Returns: 1d -0.5% | 5d +0.5% | 1m +0.4% | 3m +26.2%
52-week range: 851.21 - 1,443.50 (now 95.6% of the way up)
Volatility: ATR(14) 38.61 (2.7% of price) | annualised 20d 23.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.26T
Valuation: trailing P/E 46.15 | forward P/E 27.82 | P/B 31.37 | PEG n/a
Profitability: profit margin 31.9% | operating margin 51.3% | ROE 86.0%
Growth (YoY): revenue +38.6% | earnings +16.3%
Balance sheet: debt/equity 122.9% | free cash flow 9.34B
Risk: beta 0.40 | short interest 0.8% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 4 beats
  2026-09-30 beat by 18% | 2026-06-30 beat by 38% | 2026-03-31 beat by 27% | 2025-12-31 beat by 12%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 1.62 on a 1=strong buy to 5=strong sell scale, 30 analysts)
Ratings: 5 strong buy, 21 buy, 4 hold, 1 sell, 1 strong sell
Price target: mean 1,509.59 (+6.5% vs last close), range 940.00 - 1,750.00
Recent rating changes:
  - 2026-11-09 Jefferies: main, Buy -> Buy
  - 2026-11-02 Cantor Fitzgerald: main, Overweight -> Overweight
  - 2026-10-31 UBS: main, Buy -> Buy
  - 2026-10-30 JP Morgan: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
  - 2026-10-30 Scotiabank: main, Sector Outperform -> Sector Outperform
Institutional ownership: 85.7%
Largest holders: Lilly Endowment, Inc (9.6%), Blackrock Inc. (7.2%), Vanguard Capital Management LLC (5.7%), PNC Financial Services Group, Inc. (5.5%), State Street Corporation (3.9%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 40,763 shares in 44 transaction(s) | sold 297,387 shares in 8
Net: -256,624 shares (-12.9% of insider holdings) | insiders hold 1,728,045 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-02 HAKIM ANAT (General Counsel): 5,000 shares, 7.01M
  - 2026-08-17 JONSSON PATRIK (Officer): 6,500 shares, 7.64M
  - 2026-08-10 ZAKROWSKI DONALD A (Officer): 2,000 shares, 2.37M
  - 2026-08-07 HAKIM ANAT (General Counsel): 5,000 shares, 5.95M
(44 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### MercadoLibre (MELI) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [MercadoLibre (MELI) Stock Has Made Investors Rich Before. Could It Do It Again?](https://www.nasdaq.com/articles/mercadolibre-meli-stock-has-made-investors-rich-could-it-do-it-again)  
  <sub>Nasdaq, 23 hours ago</sub>  
  MercadoLibre (NASDAQ:MELI) has made many investors rich -- and it has given me some great gains, too. Here's a look at whether it might make you rich(er),...
- [MELI Jan 2027 780.000 put (MELI270108P00780000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX1-tS-fWhLkPApmVoE_67qNuOq_HxgBsPJv8gqI6N88SrgwiFJjBeIK04TRt0y0uscDj7QIdz9bUwpiqSIJt64Iu4RNxiQc2QByq6O88B2qE0jqDfJU79iV9yfH-38fLIBWg5kLrQdIFjsBzox5D6mmsxUg&gsessionid=VTiY0i-QGRMKLNtdLX3l4y5XV44oWl40VQ76aQB1EdlccjBqBSG2IA)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>
- [MELI Dec 2026 2120.000 call (MELI261211C02120000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXR7ZhmDVd_Lnho43yU6whWzppZ_rXO3PcfuYJeDxbDOgemS3agFB9XzbXlCjpM8mvptqv2nLZHp47iAn73ZafxPnbFXBFHg-24Qlnc01etH5asj83M3PJWR56oeiDWZZK-CiAO2VUoDQnnyWHCA&gsessionid=VTiY0i-QGRMKLNtdLX3l4y5XV44oWl40VQ76aQB1EdlccjBqBSG2IA)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>
- [MELI Dec 2026 1640.000 put (MELI261231P01640000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXl_gH3SRz2295MKv3H-_nqo66IgBMNsBcGrSsD2BSAiUgPL5mOrngQ_inlRpHTdTECsLCsg_TaAs8xCnsuB0xfxdv_rVfWbrfnrV6s5mvL6Xp6qKaBlIbFEXFOat5w58Rmv5cZ4D0E2UhaYFA9Lg3ZTIdOA&gsessionid=VTiY0i-QGRMKLNtdLX3l4y5XV44oWl40VQ76aQB1EdlccjBqBSG2IA)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>
- [MELI Dec 2026 1435.000 put (MELI261211P01435000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX96vnWZF6R9GgpkKQ5R6-UC69Y6O30ZuR6jwcz3CfTMzh-0d5QHLmwuH9L4A8OQK-iBzxjhSfmejUnPrCyoEuMmyGmDvwCy3pjPs3Po4zbxQi6ARbkj0ImJkcpCV5WI6xVKpZP3oXcd_v0uVUCg&gsessionid=VTiY0i-QGRMKLNtdLX3l4y5XV44oWl40VQ76aQB1EdlccjBqBSG2IA)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>
- [MELI Dec 2026 1280.000 put (MELI261211P01280000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXjgeofSK-CGr4y_5mlgCo3zIPytaRXecY7VwxBNg-HAGci9nhIhK4J22XyMNoKUAWR7YS78sm7oydqCjQlvsys3L1f6hxTI--qcDHUsDk7zEcqhbgmWXy3O7c3qaIqEeK45KPbG0uJjN4KE3o3A&gsessionid=VTiY0i-QGRMKLNtdLX3l4y5XV44oWl40VQ76aQB1EdlccjBqBSG2IA)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>
- [MELI261211C01940000 Interactive Stock Chart | MELI Dec 2026 1940.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXXNeKjHot3dBulze3Q1ui-lbLK9QrZWXo54fcw4hu5J43GMN1F11t7MZTfv1BSApC1ELl8n5zjXt8dqdnFhMMbG5BZL6LjCoguPN1k4D3mkZaPPMvEO_0kGNN47boNNVYFZPe8hA8Dbhzv&gsessionid=VTiY0i-QGRMKLNtdLX3l4y5XV44oWl40VQ76aQB1EdlccjBqBSG2IA)  
  <sub>Yahoo Finance, 10 hours ago</sub>

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,487.67 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 1,470.69 (+1.2%), 50d 1,636.37 (-9.1%), 200d 1,736.89 (-14.3%); 50d below 200d
Momentum: RSI(14) 44.3 | MACD -35.884 vs signal -49.167 (histogram 13.283)
Returns: 1d +0.6% | 5d -2.4% | 1m -2.9% | 3m -22.0%
52-week range: 1,355.00 - 2,295.00 (now 14.1% of the way up)
Volatility: ATR(14) 53.07 (3.6% of price) | annualised 20d 36.6%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 75.42B
Valuation: trailing P/E 39.58 | forward P/E 28.09 | P/B 9.20 | PEG n/a
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
Next earnings: 2027-02-25
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 8% | 2026-06-30 beat by 4% | 2026-03-31 missed by 7% | 2025-12-31 missed by 6%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,129.68 (+43.2% vs last close), range 1,600.00 - 2,700.00
Recent rating changes:
  - 2026-11-11 UBS: main, Neutral -> Neutral
  - 2026-11-09 JP Morgan: main, Neutral -> Neutral
  - 2026-11-05 Scotiabank: main, Sector Outperform -> Sector Outperform
  - 2026-11-05 StoneX: main, Buy -> Buy
  - 2026-11-05 Cantor Fitzgerald: main, Overweight -> Overweight
  - 2026-11-05 BTIG: main, Buy -> Buy
Institutional ownership: 81.3%
Largest holders: Capital Research Global Investors (6.0%), BAILLIE GIFFORD & CO (5.8%), Capital International Investors (3.9%), Capital World Investors (3.7%), Morgan Stanley (3.1%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 3,535,594 shares
Distinct insiders: 0 buying, 0 selling
(3 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Microsoft (MSFT) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [MSFT Stock: Earn 8.1% Annualized, Or Buy In 30% Lower](https://www.trefis.com/data/companies/MSFT/no-login-required/OpCnDBSI/MSFT-Stock-Earn-8-1-Annualized-Or-Buy-In-30-Lower)  
  <sub>Trefis, 5 hours ago</sub>  
  Selling a cash-secured put allows you to pocket an attractive payout up front that you keep no matter what, while securing an opportunity to buy shares at a...
- [Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)](https://www.heygotrade.com/en/news/microsoft-msft-stock-news-december-9-2026/)  
  <sub>Gotrade, 12 hours ago</sub>  
  Microsoft (MSFT) closed at $476.88 on Dec 8, up 3.99%, after the company asked Congress to pass AI safety legislation in the first half of 2027.
- [Microsoft Pays Its Next Dividend on Dec. 10. Here's What $10,000 in the Stock Pays a Year.](https://www.google.com/goto?url=CAESwAEBxCJF16hNz2KIepSest7oBALPQqs6LQwnOSMhCxCI4l-WpsjQ_0t6ySsn8jI4tOX-uF-Q8lllcKS6fi1X0tXtQN3IvWRfdy69oy6RMt9jGw8QuA2KRq9yf9880q6_j3QtT-Uhia2NECCG9D460jye_LZyTPQ0iyDf6MRke6SU7Nf3ezNs3EfVP3BQkpAQbTUaLAqeqIwLI5UlW3A_oVTfSmGS9D0MiYDdwm6bklwNdFJxQrgCORLzgzEM9Lf9j7c&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>The Motley Fool, 18 hours ago</sub>  
  Microsoft (MSFT +3.99%) will pay its shareholders $0.98 a share on Thursday, Dec. 10. It's the first payment since the board raised the quarterly dividend...
- [Microsoft Stock Jumps: What's Happening?](https://www.google.com/goto?url=CAESnQEBxCJF1w6dmPC6cLnpMnCS5VE4hY80PU2WYP1tw0CG12bJyOhuFJLsQNwrDqTEkkWdVY03eeWsyng18r_Cxk-_C-lHperB5fxk7A-W3RXWclTYtrPYvsfZBxyHjyIzeCHrhbtjoER2UCBbjxI45UVJi8NOY1NbeeW2NqwMmxhD3sjUpAWEtXI3En25x75_1s9ba6ZBadjtsETYJbPQ&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>Benzinga, 22 hours ago</sub>  
  Microsoft shares rise Tuesday as the company calls for bipartisan AI safety legislation and Tigress Financial raises its price target.
- [Microsoft: The Five-Year Assumption Behind Its 19x Earnings Multiple (NASDAQ:MSFT)](https://www.google.com/goto?url=CAESpwEBxCJF18yiR43qilWhyW1O4KPnjwW1fEIga3oKObzyh6iwYC_lMs3Q6q6erLaIAl38QXZx-1opuICBnYV5MidsfCT3x1Mq8X9cQqZWT-FzkH30HanpEmUTnrFRDFS1wIwUNS8sOF8GNQJOmSr62ef1Xp8xRdC2ATubGzdBPxok55Dl2F3uzkKdGD98ZOz-ZFz32u_O94NxlsG-HnMKtr2a_mXqbVD4Lw&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  Microsoft's (MSFT) 18.9x FY28 earnings multiple assumes a five-year compute replacement cycle, alongside 48.2% Azure growth and a 1.29% owner cash flow...
- [MSFT Dec 2026 455.000 put (MSFT261209P00455000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXMtckW1zvikKHZAnRFPPhNLz-D-FJYXoTGJWn6s8XpQIK2TOp9sodxnt9zik3L7dGh5-lXb45e0rz5H5TzVZstPe7IvADC-X1_B-oU_EHr58rE2W7hqhOyWY7QBHz5a1HqKDxIY8NN4NrVxUGww&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest MSFT Dec 2026 455.000 put (MSFT261209P00455000) stock quote, history, news and other vital information to help you with your stock trading...
- [Microsoft (MSFT) Stock Chart & Technical Analysis](https://www.google.com/goto?url=CAESYgHEIkXXn1U15TAY4kt6vSfOPpzhv5cb-B8nWl9QSSZmGW44Jd_CxwmotzLMWr_2XY13QP2i2OiNpNbdybYCEWE8S3LhQgFZJOSOeiuG-bxhJ68MPIR0csG9YL8JwV0P4-yT&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>Stock Titan, 6 hours ago</sub>  
  Microsoft (MSFT) stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [Microsoft Stock Jumps After the US Open: A 5-Point Proposal from Brad Smith Says Why](https://www.google.com/goto?url=CAESeAHEIkXX4D98pZMpex0BiWL4r_kCLpbrb7fqDP8oh-Ubvcls4PAke9nZlXHzAXFxHYvaJBd7xhBNkCOk3uUr2lJHRqXDkrFdtmRvnGztnVMm0Ufw_YJkc3nSgS2qvfcw3AZnW6m7CWQJF31Yw33E52EKFdklrh36vA&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>BeInCrypto, 12 hours ago</sub>  
  Microsoft (MSFT) stock jumped 3.55% to $474.85 by 9:51 a.m. ET, 21 minutes after Tuesday's US open. The same morning, President Brad Smith asked Congress to...
- [MSFT Dec 2026 460.000 call (MSFT261214C00460000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXzLHkFLccQUGDU64Vzm4dHK4ifFAWbBg_pf96ILjJDysovXRJQXVW3ZjrF1h_xXl5hcNOAFIIoNnLnknQ0Fj0u8a2PN8xDsiXYGqXaVwC6dn_33Mzp-eQKpglXwoIis7I10NM82frTqL0Tp0dEA&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>Yahoo Finance Australia, 4 hours ago</sub>  
  Find the latest MSFT Dec 2026 460.000 call (MSFT261214C00460000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 425.000 call (MSFT261207C00425000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXwTC04gBjHXztDjMXyw9xMctFOJ4DT1_V8YCzeR6iEmFLiyxYWFtLBgyIpXqlM_3UAbc0Ww9oZ6-R9Ypn8q0Ts-Qr1dnO7hxiRwf78QRpTePWFsUU4V4wfEjH0fLIg5IR_1U6jlmSo-7yjyfyTw&gsessionid=kzIGgwJac4BIndbDcVXqhzt3usLjpp8-dUrjiUnXFfjBul2EHcG79w)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest MSFT Dec 2026 425.000 call (MSFT261207C00425000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 465.93 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 490.62 (-5.0%), 50d 514.08 (-9.4%), 200d 448.27 (+3.9%); 50d above 200d
Momentum: RSI(14) 38.7 | MACD -14.943 vs signal -12.635 (histogram -2.308)
Returns: 1d -2.3% | 5d -2.2% | 1m -14.5% | 3m -5.4%
52-week range: 352.83 - 555.80 (now 55.7% of the way up)
Volatility: ATR(14) 15.36 (3.3% of price) | annualised 20d 30.3%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.46T
Valuation: trailing P/E 24.32 | forward P/E 19.23 | P/B 7.35 | PEG n/a
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.06 | short interest 0.9% of float
Next earnings: 2027-01-27
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 in line
  2026-09-30 in line | 2026-06-30 beat by 10% | 2026-03-31 beat by 3% | 2025-12-31 beat by 3%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: strong_buy (mean 1.34 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 14 strong buy, 41 buy, 3 hold, 0 sell, 0 strong sell
Price target: mean 636.55 (+36.6% vs last close), range 440.00 - 870.00
Recent rating changes:
  - 2026-10-29 Bernstein: main, Outperform -> Outperform
  - 2026-10-29 RBC Capital: reit, Outperform -> Outperform
  - 2026-10-29 Citigroup: main, Buy -> Buy
  - 2026-10-29 DA Davidson: main, Buy -> Buy
  - 2026-10-29 TD Cowen: main, Buy -> Buy
  - 2026-10-29 Scotiabank: main, Sector Outperform -> Sector Outperform
Institutional ownership: 76.9%
Largest holders: Blackrock Inc. (8.2%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.3%), FMR, LLC (2.7%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 518,622 shares in 19 transaction(s) | sold 245,192 shares in 10
Net: +273,430 shares (+3.3% of insider holdings) | insiders hold 8,614,385 shares
Distinct insiders: 0 buying, 4 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-10 NUMOTO TAKESHI (Officer): 5,000 shares, 2.65M
  - 2026-11-09 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-10-13 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-09-14 HOOD AMY E (Chief Financial Officer): 41,674 shares, 20.76M
(14 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Nvidia (NVDA) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [NVIDIA Stock Is Falling Wednesday: What's Going On?](https://www.benzinga.com/markets/tech/26/12/63984748/nvidia-stock-is-falling-tuesday-whats-going-on)  
  <sub>Benzinga, 3 hours ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock fell more than 1% in Wednesday's premarket trading as investors assessed fresh allegations involving semiconductor exports...
- [Nvidia Stock: Hold Your Nose and Wait.](https://www.barrons.com/articles/nvidia-stock-hold-your-nose-and-wait-761199d5)  
  <sub>Barron's, 5 hours ago</sub>  
  The stock is down, but there are reasons to maintain hope. For now.
- [Nvidia stock finally breaks higher. Here's why this recovery looks different](https://www.google.com/goto?url=CAESqQEBxCJF11y7vhcxbVTm47_TrzylW1u3Oqk0M1wTvmZcqdKvodD_J8HNt2LBPvM5Byt_LtSJOR14psRhCmYWE7HzzzdCEOGJpm0SuySiIudgSyzamBIRSChUlnK5eTztkKvuw6PQp02Cx5kJOomfAMtO5HIKoYE1V8WrV4rHfOiwNeMIi4OSZVf4DvuxrA0PXje3_fipxv0FfsFzlodYY9TF2MuUGCGyIdGp&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>investingLive, 1 hour ago</sub>  
  Nvidia stock is outperforming the Nasdaq as buying pressure strengthens. Explore NVDA's recovery potential, key support levels and price targets up to...
- [A Historically Bad Month For Nvidia. It Was The Most Bought Stock.](https://www.google.com/goto?url=CAESlAEBxCJF1yIkuKXAIO_3G8aZeVPMnT6yJ_RnAOaVGqT-ICtBtQq5_khHbkYrcX2Ah3jffo2vGZXgKzFZuI1kyUvHLb6Hvobb0117-8r4kNcWvb4cHuoIDesXnlVa1gzh4bhNPn7tuh4a4DedChZMb9vM4W6FaVlP_0njStHbwvapxiidw0YAnDH0dr1wjIa1MYsmi51-&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>Investor's Business Daily, 15 hours ago</sub>  
  Investors dumped the largest technology stocks in November, Schwab data showed. But they "bought the dip" in Nvidia stock.
- [Nvidia Stock Price Forecast — What Top Analysts Expect After 21% Slide in NVDA Shares](https://www.google.com/goto?url=CAESnAEBxCJF19ZKHq8K6nfXg5PruoLyAqHBW4c8y9SvD9HpE5gPkeHnMLft2FuqAV-xlsv-4zjsHi2UWei3fNhUcFanIiJlRc63KoTVty4oEg9KAkYTnI75OItngcyg7Xa2hEN5EMTSB-OfyICZoe02baHtYPtAlNmDWM2IDjT3W1WzV5mUxTRlSfrmkOGTiRi6PTbqKbHLS8XtP_c0xWY&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  Nvidia (NVDA) stock has fallen more than 21% since November 12, when CEO Jensen Huang initially stepped down amid the Megaspeed controversy, and has tumbled...
- [Prediction: This Is What Nvidia Stock Will Do Over the Next 5 Years Based on Its $390 Billion in Supply Commitments](https://www.google.com/goto?url=CAESrwEBxCJF1-llI9Y-t7Rb2U-lqwbZLTv_LirlgyYEkbShsezgfk8_uGSub6B2CJ4zTD0-u75Nm7sN1iKtx_DRY3pmcKuWEtdQySWG_ja0_Ogg5Z8y-prm-gvW2eY2vcaEaZNfonJGfgskmp1XCwo8I_CoT1F5TzCVDLPJz67LZxh4rzt0Y3r8tPghfeK7nzyw8GoTlo9vcpzg9bS2TPKgOpPjSr6yo2JfFJBa6S0QTuY-&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>Nasdaq, 19 hours ago</sub>  
  Key Points. Nvidia's commitments to purchase high bandwidth memory chips indicate it's on course for strong sales growth. The stock has the potential to...
- [Is Nvidia a Buy at $130 With Jensen Huang Back? Here's My Honest Take](https://www.google.com/goto?url=CAESrQEBxCJF17Qb_TkCd0PSwNPvkNu5PJlOOxjRSN_kGx2TsNGaQujvEfOO_V-OucJ5hwZKyrd5CfThjHz3wXXM90oZ0_H7DftO8QowYS2urreHyV1k4G3e0iDqc_pHnPhlxEko1_ZRkP5XsVcFJEnVx6r-n8HgHPmlTow3Max8dgtkaD952vA45JNrEsctnIzAT_K4YyXZyLHptnENlg6oZxkkNGDHriGYPUnHLBYaUQ&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>The Motley Fool, 15 hours ago</sub>  
  Over the past few years, investors looking for a surefire way to bet on the artificial intelligence (AI) revolution knew they could turn to one stock:...
- [Nvidia (NVDA) Stock Price & Dec. 9 Delayed 10-Q Filing](https://www.google.com/goto?url=CAESggEBxCJF1_jMgficNgaVtQASrfBv3y6fhSAXnCNF6kMW0UMLBkAUa-K7xYJZRbjzgNIt00efjYfRUKJi3QfklOstWbrgogRnrX5eWlK5tcAuc4U6JKqWcX24dtFwhGTWwkKpJBgiXVXOvTXB-ftDfGzVWDqUDH1N1qWX2xu9SKHkrVH0&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>theoptimist.news, 6 hours ago</sub>  
  Check Nvidia (NVDA) stock price ($129.86) ahead of today's Dec. 9 SEC 10-Q deadline: material weaknesses, UBS & Argus price targets, and 2027 forecast.
- [Nvidia's 10-Q Deadline Is Today: Will NVDA Stock Hold $125.87?](https://www.google.com/goto?url=CAESywEBxCJF18o7rx3NOniZ4quzNvc7C43bx38iMqB2aNzKR7YDUJL9KxWWhKVbCDl6izYn23lnrvaOGCikW2aJK78jdxhhSuQpiMck2aZ2NqOMVC1zI5RKuw761AFZTGowYteLy326wZoNs7Irp3DGGUzF24WEZ_F5-w3AgmLWJ3CwwdzVgW6dEpVYf1szeBAkznhK-6x2OrieTrxF3lOgtaZptuX184fuerbVSgz2UTIM3XZ2aYW2U2GpMpnc-ESATub2WBnvhAzSZtAZrQ&gsessionid=pmMmv9lslhjGuU756A29VevrMJ7kWbCeNtA7AcnLhathhOsuR_1Vuw)  
  <sub>TradingKey, 2 hours ago</sub>  
  Nvidia's extended 10-Q deadline is today, the same day as the Fed. NVDA sits 3% above $125.87 support after five straight losses. What to watch.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 132.57 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 150.03 (-11.6%), 50d 188.95 (-29.8%), 200d 200.87 (-34.0%); 50d below 200d
Momentum: RSI(14) 33.5 | MACD -14.806 vs signal -14.674 (histogram -0.131)
Returns: 1d +2.1% | 5d -12.6% | 1m -25.8% | 3m -39.3%
52-week range: 125.53 - 239.24 (now 6.2% of the way up)
Volatility: ATR(14) 10.62 (8.0% of price) | annualised 20d 136.6%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.20T
Valuation: trailing P/E 14.35 | forward P/E 7.99 | P/B 11.99 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.3% | free cash flow 99.24B
Risk: beta 2.32 | short interest 1.3% of float
Next earnings: 2027-02-24
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 4 beats
  2026-12-31 beat by 6% | 2026-09-30 beat by 4% | 2026-06-30 beat by 4% | 2026-03-31 beat by 4%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 1.67 on a 1=strong buy to 5=strong sell scale, 58 analysts)
Ratings: 11 strong buy, 39 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 236.59 (+78.5% vs last close), range 130.00 - 369.00
Recent rating changes:
  - 2026-11-12 Melius Research: down, Buy -> Hold
  - 2026-11-12 DA Davidson: main, Buy -> Buy
  - 2026-11-12 Craig-Hallum: down, Buy -> Hold
  - 2026-11-12 B of A Securities: main, Buy -> Buy
  - 2026-11-12 BMO Capital: main, Outperform -> Outperform
  - 2026-11-12 Baird: reit, Neutral -> Neutral
Institutional ownership: 71.6%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.4%), State Street Corporation (4.2%), FMR, LLC (3.9%), Geode Capital Management, LLC (2.5%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 2,305,743 shares in 17 transaction(s) | sold 5,212,200 shares in 7
Net: -2,906,457 shares (-0.3% of insider holdings) | insiders hold 972,918,080 shares
Distinct insiders: 0 buying, 2 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
  - 2026-09-04 STEVENS MARK A (Director): 1,022,239 shares, 235.64M
(16 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Novo Nordisk (NVO) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [NVO Stock Quote Price and Forecast](https://www.cnn.com/markets/stocks/NVO)  
  <sub>CNN, 4 hours ago</sub>  
  Novo Nordisk A/S Sponsored ADR Class B ... NVO is trading near the bottom of its 52-week range and below its 200-day simple moving average. Price change. The...
- [Novo (NVO) Close to 52-Week Low. Can the Wegovy Pill Make It a 2027 Winner?](https://finance.yahoo.com/markets/stocks/articles/novo-nvo-close-52-week-180642998.html)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Novo Nordisk A/S (NYSE:NVO) took the 6th spot on our list of the 10 Best Stocks to Buy and Hold For 2027. The last few months of 2026 were a reminder that...
- [NVO Dec 2026 34.000 put (NVO261211P00034000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXSqagX27aWaT75OeWOb6A-8LaPcx60yGxXisumcRCnn9IuYZ9RMuquELcDVu3LRQPhR3oW4qNVslg-EYfPxi4Bm63eDbfNdLJIRWtnUh9G2Cr3Cqvdee75FARklMf2hVQElAJEYsriCjuiFb3&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest NVO Dec 2026 34.000 put (NVO261211P00034000) stock quote, history, news and other vital information to help you with your stock trading and...
- [What Might Wegovy's 16.5% to 22.6% Weight Reduction Across Menopause Phases Signal for Novo Nordisk (NYSE:NVO)?](https://www.google.com/goto?url=CAESxQEBxCJF101muhDuSiCyKT9VHEHBwtJtGE9AAy5CFge7wxu3SmR1G-kRRsY8TjWH6rrVhbX0383670LlahiGRmdv0SnrNB6gd8wC0ztJGTg_yG_wQeK4JRFvqNATY8oBztZARzwyq8GCBlLDaGX9f65erTfzmmtCC6_BC2dzNOL8S-PtQ0yWEs4pJ9TPJSnfKeQkJc51VFFlSno-VWr8Z4rQYntVA7WDXvWcE-MjumrAO43fq94zeM-RAi5mvi7VaKw_yYjoNw&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  What Might Wegovy's 16.5% to 22.6% Weight Reduction Across Menopause Phases Signal for Novo Nordisk (NYSE:NVO)?
- [NVO Dec 2026 38.500 put (NVO261211P00038500) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXX3txO5BnBsPpn-hwf7dZ1ywM5TRRhrMlCiPexfw_D7LNFgKw7s8LzycCf1waSM-8loF1D2Yghd4VidWsxPk-p9YTg9V3H4JXbmPfqle5SmPiV1oR8H3aaQAVgoELDLX2CSxVmUwPp7YdH9epINR8RDEb5&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Interactive chart for NVO Dec 2026 38.500 put (NVO261211P00038500) – analyse all of the data with a huge range of indicators.
- [NVO261211P00041500 Interactive Stock Chart | NVO Dec 2026 41.500 put Stock](https://www.google.com/goto?url=CAESbQHEIkXXRQQry_MIlJYF-GQ0oPANem2re6UTnXifPOov1wNjgAt0fk4Qlex4maoo9TRjB4GxEGayvADaf3ayPmA5mHi3CSQpQ_x-RoCyhoaBmDgFNXBeefLJl8LopRQaUBQ3kQ1WOf4PJBC72PU&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [NVO Dec 2026 44.500 call (NVO261211C00044500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXPpoAzD410ggU2ANURsSIlpBOQvikp-Nvpb0Kz4WNSBBRB00igelFAl0GRaVcE1yI0s5FCSQQQIbu8gx6IKeBDBX-0NsP3agLhvR51LDfnw8xz8JI288VAQbfBnTzRmACfTF9DOF8VqdTieX1kY-XVEsr&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Interactive Chart for NVO Dec 2026 44.500 call (NVO261211C00044500), analyze all the data with a huge range of indicators.
- [Nasdaq Futures Tread Water After Monday Rout: MU, NVTS, NVO, KOD, SMMT, ASTS Stocks In Focus](https://www.google.com/goto?url=CAESzwEBxCJF16E-z4V1egnxU_zeFnvJQeP_PmcldkKChMmbRY2CCBvCKaf72rGmI2PuOaru3OEWDCQQEjrVrABjqy-tECuDfwHrENwpmvY3XmSYRmURaso3a0TXk2H6WFxmUC0B2jZSi8-uYxstfWLKHd458kNcKwbJFM7_0ShDVMD9o8xsOYFKZb9R0yP1WRrDfLEZhc8em53JW1wZAbNN53YX8ttmZzt_FrTFpn05SxfNKUTcknFEklWBU6rCWBaK7Dz7xvUhu9ixXnXbeNKo-Ss&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>Stocktwits, 14 hours ago</sub>  
  Nasdaq Futures Tread Water After Monday Rout: MU, NVTS, NVO, KOD, SMMT, ASTS Stocks In Focus. On Stocktwits, retail sentiment toward SPY and QQQ stayed 'bullish...
- [US Department Of State Signs $24.3B Deal With Saudi Arabia To Sell F-35 Fighter Jets, But LMT Stock Slips](https://www.google.com/goto?url=CAESqAEBxCJF11OwYpIC1s_WQ8ZSM5Dvk4CeKopwPnmfztDLLatruk504iaww4_ob8uuFFq1GGfacfWBFlST5SaE-zA2BUVg3HfV6URT-s5YsXa8LufUMDql74_P5PJDDerOMJp4YCo10AOSBb-Bz6UqTwOyZWJjmbAewgLHQ090o--p21xyKssqXJrolAd9wVpYhE09IC3j83Sg3eSVqKbsVv4o2bweAA-RoJM&gsessionid=SRtUb_TB38XSy86fXztSnnPkHaKoUg69eVJIeUSRUzKxidgCGul_cA)  
  <sub>Stocktwits, 14 hours ago</sub>  
  The U.S. State Department has formally notified Congress of its intent to sell up to 48 F-35 stealth fighters to Saudi Arabia.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.17 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 40.60 (+1.4%), 50d 39.67 (+3.8%), 200d 42.50 (-3.1%); 50d below 200d
Momentum: RSI(14) 54.4 | MACD 0.283 vs signal 0.233 (histogram 0.050)
Returns: 1d +1.1% | 5d -0.1% | 1m -0.5% | 3m -6.5%
52-week range: 35.29 - 63.98 (now 20.5% of the way up)
Volatility: ATR(14) 0.98 (2.4% of price) | annualised 20d 28.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 181.31B
Valuation: trailing P/E 10.42 | forward P/E 11.72 | P/B 5.55 | PEG n/a
Profitability: profit margin 33.9% | operating margin 50.8% | ROE 58.4%
Growth (YoY): revenue +5.6% | earnings -15.8%
Balance sheet: debt/equity 61.7% | free cash flow 32.75B
Risk: beta 0.34 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 1 beat, 1 in line, 2 missed
  2026-09-30 missed by 22% | 2026-06-30 missed by 6% | 2026-03-31 beat by 23% | 2025-12-31 in line
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: hold (mean 2.86 on a 1=strong buy to 5=strong sell scale, 13 analysts)
Ratings: 1 strong buy, 2 buy, 9 hold, 1 sell, 1 strong sell
Price target: mean 44.80 (+8.8% vs last close), range 39.05 - 63.46
Recent rating changes:
  - 2026-10-12 BMO Capital: main, Market Perform -> Market Perform
  - 2026-09-11 Morgan Stanley: down, Equal-Weight -> Underweight
  - 2026-03-02 Goldman Sachs: down, Buy -> Neutral
  - 2026-02-24 JP Morgan: down, Overweight -> Neutral
  - 2026-01-09 CICC: init, ? -> Outperform
  - 2025-12-08 Argus Research: down, Buy -> Hold
Institutional ownership: 10.2%
Largest holders: Dodge & Cox Inc. (0.6%), LOOMIS SAYLES & CO L P (0.5%), Arrowstreet Capital, Limited Partnership (0.5%), Two Sigma Investments, LP (0.4%), Franklin Templeton, Inc. (0.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 132,277 shares
Distinct insiders: 0 buying, 0 selling
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Procter & Gamble (PG) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Is Procter & Gamble’s 2026 Rally Built on Hype or Real Transformation?](https://247wallst.com/investing/2026/12/09/is-procter-gambles-2026-rally-built-on-hype-or-real-transformation/)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  Procter & Gamble stock jumped 27% in 2026 while earnings barely moved, leaving shares at 27x trailing earnings for nearly identical profits.
- [PG&E Corporation (PCG) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/PCG/)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Find the latest PG&E Corporation (PCG) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Can Innovation Help Procter & Gamble Navigate Slower Category Growth?](https://www.google.com/goto?url=CAEStgEBxCJF13wt4mefxEaN9uN53QMxx6xqoDzU94OtLL4EKrMTCJMaAWekDK7hr8k1d9l0pQwKDDcJvFwNtwuCGVyq1NgZQUSRUwE94xkVfj2gzr7krjlPaoHlxzHX1PpzGGZxXSWbnkwK2S8DdvozlRCHeWY0Qq1BPcbmTwwj0VpzsnvUKLMn1ljlc8Etu4CqXeX8T4LDYWOrzv2Ahgt0lQ6vcfJt1TOgiQcN48dYhJVjZ_XJIuyTmg&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>TradingView, 21 hours ago</sub>  
  The Procter & Gamble Company PG is strengthening its innovation-led growth strategy to navigate muted consumer demand, intensifying competition and rising...
- [Clorox upgraded by Barclays with a new price target](https://www.google.com/goto?url=CAESmgEBxCJF11SXB0qqwoNqtBYLiuYSvL3JZ9aTCjUigOCrwXkuzDnxhW2ghD78vjEXXlSr8o7dzgjQ-6DzNPk9O2ZX9eywtAsIrWpv9WXd-OE5lXbNhfTkEEs_CEb3Y1aee04P1bLllV8UhSBGb0gJb2lIEKuAQN-5ySOAPM1FIXpKJMOSVEfl4GvOKG8NGuG0zs6TnvTQpQQ8UUk2&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>Quantisnow, 2 hours ago</sub>  
  Barclays upgraded Clorox from Underweight to Equal Weight and set a new price target of $112.00 Real-time CLX news, filings and analyst ratings on...
- [Dixon, Amber, PGEL, Nifty Consumer Durables index eye breakout: Systematix](https://www.google.com/goto?url=CAES0QEBxCJF16Feif-d7EGSkPlVF11b-OtY6hWo1OnfhHjWXfl7SUFOi7m4meo64KshuY6Cl-5u_4tu6nK1djW0xcKfAwMR2qWcKMV4anyCFzPT0N3ygYi9Br_Lwe3asXJJ_QlvD6o-KI9A8ylReeWNx_b9v9vKUIHYf9efvbfov4Lu6TpDhrJRJvHs-s1x__Ifz123UhWx7Jlp7BHKu7lFVJVkJfaXEv87lp6w6A0BaFC3wusEv1Vw2a7hOCDfEROjY3X2VGDHThS1m7CWmW6SIkMbGQ&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>Business Standard, 9 hours ago</sub>  
  Nifty Consumer Durables index today eyes a larger base breakout at 40500, above which it can rally towards 43000 followed by its summit at 44426,...
- [Kimberly-Clark Eyes Double-Digit EPS Growth in 2028: Can It Deliver?](https://www.google.com/goto?url=CAES0gEBxCJF154ylJ9k48RZR9Y-3Y6YjYecruh6m_XbIpNcruDLaRjUAt8fjLcWPD30dbmfadP0g1WozhPsq0nvWOVPgzoiAxTckTk3yc124pr4d17X-EPwAGVSmiVBq_FkVW1vQTYihl3NoxBJQYikNEuPxoXyTx2Eu7gORzNyq9SlJpkAzEnu4KW9ie__goQZF7M00iHNs2Npq7htBmxp0xxDSSNhOcvRMpcVTgHL5SB-YNbXQK0v0uSyed1h2HUdULl_mpLaRdkRRSuVMr4Lx8uIQ8U&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>The Globe and Mail, 22 hours ago</sub>  
  Detailed price information for Procter & Gamble (PG-N) from The Globe and Mail including charting and trades.
- [P&G shares rose 27.4% in 2026 as earnings barel...](https://www.google.com/goto?url=CAESlAEBxCJF16iNx6egS-1TW_4xBVcbH4L8mSZ-3V-DQNpg4jAUrr_uw13mMOxFsAw-pItg0gRpToxq3GCpXmy_rRGqcg0p-T882eaqne_KlXUBj880WYrO7r94PpSjxvGJdvirUqM5xApGCrhebY0BYD97gaOkhuaUvV3GCdrExTYis-ALnNravUlrNZcY5Ryvj23vswn1&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>Pluang, 1 hour ago</sub>  
  Procter & Gamble shares were up 27.4% year to date in 2026, versus 5.7% for the S&P 500, while EPS for the quarter ended September 30 was $2.00,...
- [Fortis Inc. (FTS-PG.TO) Seasonal Returns Chart](https://www.google.com/goto?url=CAEScgHEIkXXJqmIg0gzKUoSuNDqUpaFvg-K2p7PINaA0cAXqLEJ25aKJT8QDn9PRPxqA7qyqmYApySZ7bTBZSeRs7MTfQpg4dwSoqzhCioqO3L6cp35moOdwp9z860peiRChdZvsrmzTYbyyRQDjq2Cvpzwtg&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Fortis Inc. (FTS-PG.TO). 24.80 -0.15 (-0.60%). As of 1:49:52 PM EST. Market Open. Historical Seasonality. Average monthly price return, 2016 - 2026.
- [3 Elite Dividend Stocks That Kept Paying You Through the Worst Market Crash in Decades](https://www.google.com/goto?url=CAESvwEBxCJF15WAuGzr4PkmsdwEynA-0WDikaQk2DadShGGgKKFOYJjV0DqXo3qmkQznlpxaw4XQ4ddE4prlBNElqOkOKHO_kD3oMyCYsPskIvjHqKK86wfv0_sjim3d5_NxxDzab3lkaQIYjHkQ2NY2TrbYx4S6AVh4Akvumb_Y-tuaPxDEXSRRVfM587qtVerHd9UqdzFyBAH92hBFiIbULPFzO8f8bGnpnk31DxmbULedi8ISNv8-sz7lpdNi0NumQ&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>24/7 Wall St., 18 hours ago</sub>  
  If you were living on dividends in 2008, you remember which payouts vanished. Bank, insurer, and industrial checks shrank or stopped right when retirees...
- [Swara Baby Products shares make muted debut, list nearly flat at IPO price](https://www.google.com/goto?url=CAESyQEBxCJF11HviKF-P8IEFXSivJLxOHSMpcwSisFje49CpPmrtYuHdZGt8ZLKNUtUoDSBcQHaWQOiFDbGKj-wM7HQKFt00ihnjbtyTNDJ_Mga0q1V-mzbcQJey0uxiV0wQVdlgaZ6cfC0v_bAyHUnl_tnPan9VwvhFaAUc7Okhj4-tfarK2wBoedBV6OGN_LS7GkcpluBYCtzztUkPR0uLHyHg8HacU3QSeNTDm0BDszFXxG7jzrxPwck_glm3ktFi5jogBZPGSq-DPs&gsessionid=IUsa4fQrLwxPSIWRCps1Vz2hnBYzp4QPG_CW_R9epRYQN3Vfr2dp3g)  
  <sub>Business Standard, 10 hours ago</sub>  
  Swara Baby made its NSE debut at ₹112.10 apiece, up 0.9 per cent. And on BSE, the stock listed flat, at par with the IPO price band.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.68 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 172.34 (+2.5%), 50d 163.33 (+8.2%), 200d 151.09 (+16.9%); 50d above 200d
Momentum: RSI(14) 69.7 | MACD 3.671 vs signal 3.683 (histogram -0.013)
Returns: 1d -0.2% | 5d +1.4% | 1m +5.0% | 3m +23.6%
52-week range: 138.04 - 177.08 (now 99.0% of the way up)
Volatility: ATR(14) 2.63 (1.5% of price) | annualised 20d 13.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 409.52B
Valuation: trailing P/E 26.57 | forward P/E 23.74 | P/B 7.53 | PEG n/a
Profitability: profit margin 18.2% | operating margin 24.9% | ROE 29.6%
Growth (YoY): revenue +4.0% | earnings +0.8%
Balance sheet: debt/equity 70.3% | free cash flow 12.65B
Risk: beta 0.33 | short interest 1.2% of float
Next earnings: 2027-01-22
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 in line
  2026-09-30 beat by 3% | 2026-06-30 in line | 2026-03-31 in line | 2025-12-31 in line
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 2.04 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 5 strong buy, 10 buy, 9 hold, 0 sell, 1 strong sell
Price target: mean 178.57 (+1.1% vs last close), range 151.00 - 197.00
Recent rating changes:
  - 2026-10-26 Barclays: main, Equal-Weight -> Equal-Weight
  - 2026-10-26 Piper Sandler: main, Neutral -> Neutral
  - 2026-10-23 Freedom Broker: up, Hold -> Buy
  - 2026-10-23 UBS: main, Buy -> Buy
  - 2026-10-23 Citigroup: main, Buy -> Buy
  - 2026-10-23 BNP Paribas: main, Outperform -> Outperform
Institutional ownership: 72.2%
Largest holders: Blackrock Inc. (8.4%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.4%), Geode Capital Management, LLC (2.9%), Vanguard Portfolio Management LLC (2.8%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 322,138 shares in 48 transaction(s) | sold 233,622 shares in 27
Net: +88,516 shares (+3.2% of insider holdings) | insiders hold 2,804,517 shares
Distinct insiders: 0 buying, 10 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-12 ABD EL HAK HESHAM (Officer): 2,250 shares, 379.06K
  - 2026-11-05 SCHULTEN ANDRE (Chief Financial Officer): 30,677 shares, 5.18M
  - 2026-11-04 SCHULTEN ANDRE (Chief Financial Officer): 33,624 shares, 5.55M
  - 2026-11-03 JANZARUK MATTHEW W. (Officer and Director): 9,479 shares, 1.55M
(40 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Royal Bank of Canada (RY) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [RY Dec 2026 165.000 put (RY261218P00165000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/RY261218P00165000/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest RY Dec 2026 165.000 put (RY261218P00165000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Royal Bank Of Canada (RY) Receives a Buy from Scotiabank](https://www.theglobeandmail.com/investing/markets/markets-news/Tipranks/9198607/royal-bank-of-canada-ry-receives-a-buy-from-scotiabank/)  
  <sub>The Globe and Mail, 11 hours ago</sub>  
  In a report released yesterday, Mike Rizvanovic from Scotiabank maintained a Buy rating on Royal Bank Of Canada, with a price target of C$312.00.
- [A $164 Billion Fund Bought These 3 Dividend Stocks Last Quarter](https://www.google.com/goto?url=CAESxQEBxCJF1_7B4jwvbQDUcsjmnhoowRUys95xI3VgB6oP16jP1rpHkI0HknbaWDiTS8uOPnko3F6dAPmdYG5SLs90jtgqHUPJ3O_Mq9W8al8Uw_EIs_Vf1bBZftbC9C4z5iE2I0Zy4btU6xYkmZ9SDnK0L7CEGyKFQv_k0Aq6KKg-Bg6U3fkAgpM_3uVlu9H9SkYDIPuKXsRHMsRdzZFS4Zh7JIA7Zs7JWUWB4ZmXiIO7aXgGbM0sfBmGH6moTPGZY2OD6GCI0A&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>TIKR.com, 22 hours ago</sub>  
  GQG Partners, which manages $163.86 billion, added to Royal Bank of Canada and State Street and opened a new position in Canadian National Railway in the...
- [Royal Bank of Canada stock consolidates as buyers support price near the 200-day moving average](https://www.google.com/goto?url=CAESiAEBxCJF17GpjNLrPhTkn6_k1i0twx9otMMvRozvJIjTfXvHnL-3PmtPh70QYTaUaB4m1wZdlbvly_5fLcMpohyxA9_lw30ogHO1zZj0e3l1zrZdFuvoSFHpTGUVZdMDVdV4_3izsZAQq14XnTY0CcoHNxS8ckNQ_CO75zf4nlFG0TsdzWvIR9Ix&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>Traders Union, 9 minutes ago</sub>  
  Royal Bank of Canada stock trades at C$269.02 today, down 0.35%. Shares remain above medium- and long-term averages.
- [RBC Goes Commission-Free: What Does This Mean for RY’s Investment Case?](https://www.google.com/goto?url=CAESoAEBxCJF15L3FvysvOVmvBPuXy3hci0qvsNGM35i_il7G6zB2grVq2mJ6S8vqWWAhiL_fnPwNyjNIGXr1aLLRwjvPuFfaiJ52E0OpXLAaXP8jduXH9J8hjFCnNeBFMKekZMaqEqQ07VVYgWrLBJcaXg2kwQ13FWqHXglYNLSECD5HF8r0FelhYG6JBK3AHd2sshE33_ZOOGOiYLUl_tzL1_p&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>NAI500, 13 hours ago</sub>  
  Royal Bank of Canada (TSX: RY) is eliminating trading commissions on its GoSmart self-directed investing platform for Canadian and U.S. stocks and...
- [Why Did Royal Bank of Canada (TSX:RY) Rise 0.709% on December 8, 2026?](https://www.google.com/goto?url=CAESnAEBxCJF15-r2bATBaAVVNBmIR4Zl9b1jf6WTOkAvL7j3JAun9aTTCCPNxsY93HMPghgUl6vYq0gHdty0OyPNkmj7mmSA5wOV6f6Bg9zVmopTN7NwUNogbqDxKvlpaxX02r9diC97YkQynwLgliqx-c6Z8fXNXql_f7FimiAL24rxvnaglWm0xUFLYyPWWD-GmA6Vu2_f0qvxZ0miuM&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>kalkine.ca, 31 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [RY Dec 2026 165.000 put (RY261218P00165000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScAHEIkXXPj0e1WliVpcpfDC5rFljH90DiWuUgi8YqspIP_IITgD_OYFmUj2HTUFetSYosHSDx3zAfxIFI_bSjuyvKXuCoyCc9jSTy_QoEgTiH6QTJGft33bdE4Xhf5F8faEPTIX2kRAwxXpcAoam0W4&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>Yahoo Finance Australia, 16 hours ago</sub>  
  Find the latest RY Dec 2026 165.000 put (RY261218P00165000) stock quote, history, news and other vital information to help you with your stock trading and...
- [RY Jul 2027 140.000 put (RY270716P00140000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScAHEIkXX9kM1y8H8ODYgJsvoGJCV7nhbZ1E0_o8FU8IwDYlxpDjT6PYvvGx1Zc1QazFgkM3NQc3ExEUz1QCKrjrixALXaFfWSbimk8UAvFU_NkRKxDcians_xY_rz2QkCEqigS61SEqs8PmS_phlL7E&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest RY Jul 2027 140.000 put (RY270716P00140000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Royal Bank of Canada (RY): Large-cap Value Stock in Focus on the S&P/TSX Composite Index — Rates, Credit Quality and Earnings Momentum](https://www.google.com/goto?url=CAES3AEBxCJF16iED107f0aH1GN0c30_19ZKbaC1A3hPkb-yAVm52GRuRsJj0SwYNrMmbsUP9kfJ5W3dtxqdNk2MJXQvsBFtxUlDLlwGzytvjBo-dhB8Ch3DcVVy4Q7Gq_S2IdJfWO0df26ICBbVl9UDPsj97tgmnIOGj-UeVb9tS6sG-VUt8zpgwoKEfHrQ2ZQAxN-ETyXFfuXPhgM1cMsIJDZ8IUvVXDFqmomZlBaMjtiO29qlBSypKsAf7_2OXJrIhT7K97JdHYpmH_shJmih06oLBOeYlGZBmRlQwCzf&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>kalkine.ca, 23 hours ago</sub>  
  Royal Bank of Canada (RY): Large-cap Value Stock in Focus on the S&P/TSX Composite Index — Rates, Credit Quality and Earnings Momentum.
- [TSX Faces a Breadth Test Ahead of the Bank of Canada Rate Decision](https://www.google.com/goto?url=CAES0gEBxCJF13QuJDPaTlH2HI7COzvslr0e_RTsWfpY9NE7BlxLrPcfctvPbJnh9A-q0wZ_NqUU9ynqPkflit3DwEWTz0iDc9jWh9NpC9OkdW9FNNrF3tq3vYIRqQ0D9IrdI6QuC8nFHlhCZ9iMZh-KAkY2AJyTXMmkVAIGQhSPGNYqje2hdDauSLr3ZNdXpB1N_teualqKfZlhiWeizviuLBcVOKwrU_qxmX2j8HaCD_B3DDfoPUWjdR4-ysXY9k5XR7N2Vpdc1E9DT2YMmQIJsmzdyu8&gsessionid=AcLKmqouZqqj1I1fjEmGcXhq6QLqvNxO3tDsxbbDLACpC9TRaXyeEA)  
  <sub>The Globe and Mail, 20 hours ago</sub>  
  Detailed price information for Canadian Natural Resources (CNQ-N) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 188.42 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 191.32 (-1.5%), 50d 196.08 (-3.9%), 200d 192.58 (-2.2%); 50d above 200d
Momentum: RSI(14) 41.9 | MACD -3.005 vs signal -3.189 (histogram 0.184)
Returns: 1d -0.6% | 5d +0.0% | 1m -7.7% | 3m -8.5%
52-week range: 157.85 - 217.87 (now 50.9% of the way up)
Volatility: ATR(14) 3.64 (1.9% of price) | annualised 20d 21.4%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 259.24B
Valuation: trailing P/E 16.47 | forward P/E 13.53 | P/B 2.74 | PEG n/a
Profitability: profit margin 33.8% | operating margin 45.7% | ROE 16.2%
Growth (YoY): revenue +7.0% | earnings +8.5%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 0.93 | short interest n/a of float
Next earnings: 2027-02-25
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 in line
  2026-12-31 in line | 2026-09-30 in line | 2026-06-30 in line | 2026-03-31 beat by 3%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 2.07 on a 1=strong buy to 5=strong sell scale, 3 analysts)
Ratings: 4 strong buy, 5 buy, 4 hold, 0 sell, 1 strong sell
Price target: mean 206.66 (+9.7% vs last close), range 185.47 - 223.88
Recent rating changes:
  - 2025-08-29 Argus Research: main, Buy -> Buy
  - 2024-12-05 BMO Capital: main, Outperform -> Outperform
  - 2024-08-29 BMO Capital: main, Outperform -> Outperform
  - 2024-06-06 Argus Research: main, Buy -> Buy
  - 2024-04-05 BMO Capital: up, Market Perform -> Outperform
  - 2023-12-18 B of A Securities: up, Neutral -> Buy
Institutional ownership: 50.0%
Largest holders: Royal Bank of Canada (4.8%), Bank of Montreal /CAN/ (4.2%), Vanguard Capital Management LLC (3.1%), TD Asset Management, Inc (1.6%), NORGES BANK (1.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 536,595 shares
Distinct insiders: 1 buying, 0 selling
Open-market purchases — insiders spending their own money:
  - 2026-10-30 Royal Bank of Canada (Issuer): 308 shares, 62.87K
  - 2026-10-30 Royal Bank of Canada (Issuer): 177 shares, 36.30K
  - 2026-10-30 Royal Bank of Canada (Issuer): 118 shares, 24.13K
  - 2026-10-30 Royal Bank of Canada (Issuer): 142 shares, 29.14K
(93 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Teva Pharmaceutical (TEVA) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Teva Pharmaceutical Industries (TEVA) Stock Chart](https://www.stocktitan.net/charts/TEVA/)  
  <sub>Stock Titan, 8 hours ago</sub>  
  TEVA stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [TEVA Dec 2026 46.000 put (TEVA261218P00046000) interactive stock chart](https://uk.finance.yahoo.com/quote/TEVA261218P00046000/chart/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Interactive chart for TEVA Dec 2026 46.000 put (TEVA261218P00046000) – analyse all of the data with a huge range of indicators.
- [Teva to Host Conference Call to Discuss Fourth Quarter and Full...](https://www.google.com/goto?url=CAESoAEBxCJF18CexeCPPazjCslOuy37Ak76LTg3n23vdDAuvznt4fL1j3AcsggqHxrL0jM5lR2AfnO7otEF9XBGXxorZmnBnFSDTHZOzRpxjbv3UTU3oYuUSeBTfjltRhLz9n5dgzWj8CClIIDl2bYmvNKUgfngZjuyXeoEjx17di1vIPbpQjQ077wxtMn0NhrgsCPoO0adp8agseuTwsZtCLK2&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Quantisnow, 11 hours ago</sub>  
  TEL AVIV, Israel and PARSIPPANY, N.J., Dec. 08, 2026 (GLOBE NEWSWIRE) -- Teva Pharmaceutical Industries Ltd.
- [Teva Pharmaceutical Industries to Announce Fourth Quarter and Full-Year 2026 Financial Results on January 27, 2027](https://www.google.com/goto?url=CAES0QEBxCJF1yJXPMD-vRTNNUmIzTuxHMPMs_zjk_viOmrho6h4CLFaGnXx3OO57OkJP_Ugf11RWoWbp0DSymhCkACFe6xBflj1cBEGdhCJN-H2QquK2ROYSybp6HZ7WsmKHTf2vKbNISLRzVooJaMqOCmOPuVRYmI-u4b1HJpbje6_sIu62NwYDpszHO5jYHnm4-RFuZCIsX5GnPab-FdgCYBkodhzGV2KC3iQEQ2wTvrJrubJ7hTxbBkbxkVBaNJRpI0LJoQ4Tg977oS3oemjzBMVAQ&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Quiver Quantitative, 17 hours ago</sub>  
  Teva Pharmaceutical Industries will announce Q4 and FY 2026 financial results on January 27, 2027, f.
- [Teva Releases Q4 2026 Aide Memoire](https://www.google.com/goto?url=CAESkgEBxCJF119ObNp2Zpi9z1mZiK0rgiQ6Wo2BP4BNNWtTv6LewUEBForOlmF0GFAPHzVch8Hw6jLoMGF7bhnfRO4ENKRT63oSB4jc6ats-4qad8iFo0rvNfij6Mvuq1uaFKYDetCLDWtKN6KaWWKiZyWQ1NFoKivStKdJjm3YMjmGt9mZAUoXOt9wgsSA4ll-VFytXQ&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  TEL AVIV, Israel and PARSIPPANY, N.J., Dec. 08, 2026 (GLOBE NEWSWIRE) -- Teva Pharmaceutical Industries Ltd. (NYSE and TASE: TEVA) announced today that its...
- [Teva Officer Christine Fox Announces Intent to Sell 35,263 Shares Worth $1.38 Million](https://www.google.com/goto?url=CAESvQEBxCJF11u6RYWw17ep0khFRWaC9Fn3aY4hg8Fm6j_L9LiHcapykvXRbF6ZBAUH8x71ZWdrVrWKaO7st32v1FedQwS2m56Vvmqfr1SfajaykiXH9uUiqMT2PXgkFIQ7entpa9S131GsTknxE9W1Ejgcfi8psdps_YbfSdtsbYTrE--IYvhz8KEgnGeYDe-ARpzhST3RNB3SWvMdEBYQ4E-IXrOYhMqld5rNEkFkSr5spdJ0hstO6NtB7K6MbiM&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Kalkine Media, 17 hours ago</sub>  
  Key Highlights. Sale size proposed: 35,263 shares of Teva common stock with a total market value of $1,383,182.34 as per the filing.
- [TEVA261211C00020000 Interactive Stock Chart | TEVA Dec 2026 20.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXXpLJvC29HK-nqm0Pf87Ijy9KKAujPpzOHwkIKlQ5TcKMLGu7Gvm6Fk9lJwrDh_h10Kv-RPh52Lzkt8JOkURl0UPhR4xAwQESLMBFT7w4kzR0UaHa0S_AA4AlgHKsq2eHUnWzdkcW0fSbY&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [TEVA Dec 2026 33.000 put (TEVA261211P00033000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXryJwpZnIXFw3XN9EW14W1gqwuwHTQScHOLtgZbwth-PwIRxFtxGRcGYQNYG4fIlmvcd2BpEpyL3ovCI8IrVHjSGbVYK6JDs-NUBQlEyIc62bf215ukVACVsDLIVBSw0LTmEf4GRfr-JeKo4N8XDWodDYSQ&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Yahoo Finance UK, 20 hours ago</sub>  
  Interactive chart for TEVA Dec 2026 33.000 put (TEVA261211P00033000) – analyse all of the data with a huge range of indicators.
- [A proposed sale by Teva (TEVA) officer Christine Fox follows her 28,229-share sale in November.](https://www.google.com/goto?url=CAESqgEBxCJF15ZDCD7u84zEjGVqmZ16iGAIxOxg9Ar3xzidirL7ElVguOU5TVbxUMYua1DkbInJ8eld0-8kg0vsn1w2nAvyBTvh8PbCbd2aHFEjh6bBCqYs-K5hqyz8tfeC5CofILcsWecKXg3od9TkptNpiQuCRXQSYoxPCUV40oc4ypWmBLU-wDLz7z6VEDqZhYE_gE-uSYgBh8fH_yQD4xIrDi6r8EtoC6imig&gsessionid=8JCsVx1y8QKUDyTYE0s2bvvqZz6w_NMhyehEamSHdlyJV1UvrHQJPA)  
  <sub>Stock Titan, 18 hours ago</sub>  
  Fox acquired 35263 shares when a stock award vested on Nov. 20, the same day as her earlier sale. The proposed sale date is around Dec. 8, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.86 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 40.66 (-4.4%), 50d 40.73 (-4.6%), 200d 35.58 (+9.2%); 50d above 200d
Momentum: RSI(14) 41.3 | MACD -0.507 vs signal -0.316 (histogram -0.190)
Returns: 1d -1.2% | 5d -3.0% | 1m -9.6% | 3m +6.9%
52-week range: 28.35 - 44.50 (now 65.1% of the way up)
Volatility: ATR(14) 1.35 (3.5% of price) | annualised 20d 41.9%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 45.34B
Valuation: trailing P/E 90.37 | forward P/E 12.41 | P/B 5.68 | PEG n/a
Profitability: profit margin 2.9% | operating margin 19.8% | ROE 6.7%
Growth (YoY): revenue -1.9% | earnings -46.0%
Balance sheet: debt/equity 212.9% | free cash flow 1.49B
Risk: beta 0.86 | short interest 2.3% of float
Next earnings: 2027-01-27
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 missed
  2026-09-30 beat by 15% | 2026-06-30 missed by 92% | 2026-03-31 beat by 9% | 2025-12-31 beat by 39%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 1.56 on a 1=strong buy to 5=strong sell scale, 15 analysts)
Ratings: 5 strong buy, 9 buy, 2 hold, 0 sell, 0 strong sell
Price target: mean 50.47 (+29.9% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 74.7%
Largest holders: Blackrock Inc. (5.4%), Phoenix Financial Ltd. (3.6%), WCM Investment Management, LLC (3.6%), Clal Insurance Enterprises Holdings Ltd (3.6%), Migdal Insurance & Financial Holdings Ltd. (3.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 5,204,047 shares
Distinct insiders: 0 buying, 9 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-20 FOX CHRISTINE (Officer): 28,229 shares, 1.10M
  - 2026-11-12 SABAG MARK (Officer): 44,710 shares, 1.97M
  - 2026-11-11 DANIELL RICHARD (Officer): 45,003 shares, 1.93M
  - 2026-11-10 FRANCIS RICHARD D (Chief Executive Officer): 250,000 shares, 10.56M
(9 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Toyota (TM) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [LASE Corp. (LASE) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/LASE/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest LASE Corp. (LASE) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [An iPhone AI task could move to a Mac and return with results](https://www.stocktitan.net/news/RLAIF/railtown-ai-announces-the-agent-continuity-kit-tm-to-enable-cross-xg4i01eme7bo.html)  
  <sub>Stock Titan, 3 hours ago</sub>  
  Railtown AI (RLAIF) demonstrated the first version of its Agent Continuity Kit, designed to run AI tasks across authorized Apple devices.
- [Modexus Stock Gains On Samsung's $14.5 Bln Takeover To Expand AI Data Center Cooling](https://www.google.com/goto?url=CAEStwEBxCJF1yOb6WFS0U4O1fqAdrgYeHZycKmTQv6h_IDkJ3GIHDWoa7i-rMPIGuEbF7fM-Go9FqaHF-E3T_FQOqeFE2-NyH71oyqkb0N_Q6eVAPCnNBLlFFQI3V08d0WbZPNfa7IuKilmTfe8-Ejf6HheP5r-4rPqOb0n03Ocrl2ZgySSL-BSkagmnfHemUrwwQObrI3IsBQ9Sf7XSy25jMOq2He9LEwcdrq0ZmGIlan0_QCmKJV5hak&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>RTTNews, 3 hours ago</sub>  
  Shares of Modexus Solutions Inc. were jumping around 24 percent in the pre-market activity on the NYSE after the AI Data Center Cooling services firm on...
- [(EMAX) Market Performance Analysis (EMAX:CA)](https://www.google.com/goto?url=CAESlQEBxCJF19CFpqrVRQFGFLB8A63FP4NzAuu0OOY3pM2AoVbPJ0OmoK8uYWk6FimOq-0bsZgya2ttdhfQ5BFEkC13_SoBM8aNktQobkKtp6Y6TQrfAktcmbhECZb0AHzuYTEp5unOz0dERI-yHWL9QXPHT-LmtMoa_vIkbBL5C5fdQYmGwgr7vKvwqkiyHI7hLl_IK1zFtA&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>Stock Traders Daily, 2 hours ago</sub>  
  In-depth Market Performance Analysis for Hamilton Energy YIELD MAXIMIZER TM ETF (EMAX) with Strategic Buy and Sell Indicators.
- [Samsung Electronics To Acquire Modexus Solutions, Expanding AI Data Center Cooling Solutions for Future Growth](https://www.google.com/goto?url=CAESyQEBxCJF1zNx14WD_cSV6HyOdUjtLXq9JBcBx_U8MEXTmlJahC2gSjFpZJYpCKwSLBXQfKbVHe3DQqRNf-NffZBm2-kcbgz9_6i2XVwAJ96P5cpXf7UDArlEUdypHj8mPsa18PsM69AO5jPsy-F52h3JQjDEMHkCMuKlIX_fmHQjq5LJy0zAd4pr4wOcvdPAEfHjbhK_6OfBXJgcTHKgD1e8o_YDt1YlN4R3k-rDR-b5e-RQIT7dpW7dxT9Rkz_voqlVLforyjhahqA&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>samsung.com, 16 hours ago</sub>  
  Samsung to acquire 100% in Modexus, a leading data center cooling systems company, for USD.
- [Toyota buyback tender draws 274.7M shares for 108.75M-share slot](https://www.google.com/goto?url=CAESjgEBxCJF18nDUbekXlumlrMehE20XqPY9ddVwfL3Mk9AxK5CNmA5vOo98MME8vD_ldDJ2dvOs6heg0Sf3V2rhoGfJqmpewAli93yrEgvAXZLnpmxftablWps9qI3obQf0H97xuiyXegH2echpweebgZLSAXzPBq2jgQ8WQWx9VbCGAvBJHeJjq9Y7zSmwWRu&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>MLQ.ai, 20 hours ago</sub>  
  Toyota Motor said its tender offer for its own shares closed on Dec. 7 with 274675798 shares tendered against 108750741 sought, so it will buy 108750800 …
- [Anixa Biosciences, Inc. (ANIX) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXrTC3DVB-M82wxN_oi5SBICFBLTIkxZ7SXIax-POxkcUtIWQ475y6Q3F-UPWnnWZvj-mtub0YIIWW3arq4NiHCfbObUb3g6_WcG5UJJ6KYU3iRjyYRthXGfatp-RHZA&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest Anixa Biosciences, Inc. (ANIX) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Sensex Today Ends 105 Points Higher | Nifty Above 25,950 | Quick Heal Technologies Up 15%](https://www.google.com/goto?url=CAESowIBxCJF1-MeiqSoUNoTMAF4sucnVXqTmI_BiMOUfO3rh2FIHl0fURyhfDQjODfmN5_FZqoSuJlueqRYtILj6HFq5NdCibUgOaclBVV9IJ_RYh8n0WcLt3nBWK2Io84gXgLwdFH7xenVEhxwwlqoUN5g48-T2kAAMgt3S4oGyivwnWCv_AYumxEm8jL8-zdBIoA3YAc4l_oh0z1FYl-833dDH7UVLflBqi9m1HsfH1sXmUwOVB3k9u8ReQxmd1RVJt4x7pPrWijRlcFlpDFX8GtrtiPZok-uLdsfOusn_yZ78tyuhOESHLywzc0RDzocXxU-cTG5TxoOmyUE5wLLiGFbz_AuHsF8K2Lbtk74ZDW25-4Oc1a8PYNGa4RFeD9QDlj8xgk&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The BSE Sensex ends 105 points higher, while Nifty ended 28 points higher, up at 25963.
- [How the (LMAX) price action is used to our Advantage (LMAX:CA)](https://www.google.com/goto?url=CAESpwEBxCJF10WEiABZ-mOzMvlxrlHVyQC71qxVt8vzfuET6OV-2Tw6iCwZFW7_8GcHeWBwyuKLM6kkPzNooMdFHuCrrmATN8neFvIVLWsybT7T_Nl8pHO1aplIDkG68EcFiYhsnrHFfXu6rCbY6ck7eE41UFEbLZJq6O3lAkftfxcGSNETz5qubruIPcaHfNKFE6qUFgYHN3WArNkqOGQFHiTRkl1ankzQGA&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>Stock Traders Daily, 4 hours ago</sub>  
  How the price action of Hamilton Healthcare YIELD MAXIMIZER TM ETF LMAX is used to our Advantage.
- [74% of patients showed an immune response to an experimental breast cancer vaccine](https://www.google.com/goto?url=CAESsQEBxCJF16OoMdgq5uw-PWJGKJ39wi79R0U43lyZk1wN50UuPT_vhp74lc1aVyJ79dXzw5MOtf26YQTO9aLRH7opyY9spiTp5PDDIHWv5kvkcE0zkk66CnYiD1DE3dQ6jC6DCSgZ_wthwFedMwXJJIDNKH_MBx-P1ZZ2QBi8vTykZ7Bl0zc824fojCQ2eFKwImaZp4G1-lWad6VaFZAtIuDHqcZXp-bbvXEDwXOqc-iK8xs&gsessionid=xrRs0jODcLwNCIfd069ZLOCWphFS6sxwj45v1gC3x96ddpEWlpwqfg)  
  <sub>Stock Titan, 20 hours ago</sub>  
  The 35-person trial will inform Phase 2; the first study is planned in the neoadjuvant setting, comparing standard care with standard care plus the vaccine.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 209.56 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 212.45 (-1.4%), 50d 201.74 (+3.9%), 200d 195.60 (+7.1%); 50d above 200d
Momentum: RSI(14) 49.9 | MACD 2.675 vs signal 3.551 (histogram -0.876)
Returns: 1d -0.9% | 5d -1.2% | 1m -4.1% | 3m +8.9%
52-week range: 166.50 - 248.29 (now 52.6% of the way up)
Volatility: ATR(14) 4.05 (1.9% of price) | annualised 20d 22.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 245.94B
Valuation: trailing P/E 9.80 | forward P/E 13.28 | P/B 16.68 | PEG n/a
Profitability: profit margin 8.1% | operating margin 7.5% | ROE 11.6%
Growth (YoY): revenue +8.6% | earnings -10.1%
Balance sheet: debt/equity 112.8% | free cash flow -3.04T
Risk: beta 0.34 | short interest 0.1% of float
Next earnings: 2027-02-04
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 in line
  2026-09-30 in line | 2026-06-30 beat by 44% | 2026-03-31 beat by 12% | 2025-12-31 beat by 27%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: none (mean n/a on a 1=strong buy to 5=strong sell scale, 4 analysts)
Ratings: 1 strong buy, 1 buy, 2 hold, 0 sell, 0 strong sell
Price target: mean 238.08 (+13.6% vs last close), range 230.00 - 253.00
Recent rating changes:
  - 2026-11-12 Freedom Broker: down, Buy -> Hold
  - 2025-11-07 Freedom Broker: down, Buy -> Hold
  - 2025-02-04 Macquarie: up, Neutral -> Outperform
  - 2024-06-14 Erste Group: down, Buy -> Hold
  - 2023-07-11 Morgan Stanley: down, Overweight -> Equal-Weight
  - 2022-10-06 UBS: down, Buy -> Neutral
Institutional ownership: 2.3%
Largest holders: Fisher Asset Management, LLC (0.5%), Morgan Stanley (0.2%), FMR, LLC (0.1%), Goldman Sachs Group Inc (0.1%), Bank of America Corporation (0.1%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 1,130,711 shares
Distinct insiders: 0 buying, 0 selling
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Exxon Mobil (XOM) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ExxonMobil Looks Cheap. Is It A Real Bargain?](https://www.trefis.com/stock/xom/articles/632325/exxonmobil-looks-cheap-is-it-a-real-bargain/2026-12-09)  
  <sub>Trefis, 5 hours ago</sub>  
  Exxon Mobil stock trades at about 16 times its earnings over the past year, against about 22 times for the middle company in the S&P 500.
- [Jefferies Reaffirms Their Buy Rating on Exxon Mobil (XOM)](https://www.theglobeandmail.com/investing/markets/stocks/XOM/pressreleases/9204167/jefferies-reaffirms-their-buy-rating-on-exxon-mobil-xom/)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  Jefferies analyst Lloyd Byrne maintained a Buy rating on Exxon Mobil yesterday and set a price target of $201.00. The company's shares closed yesterday at...
- [XOM Dec 2026 90.000 put (XOM261224P00090000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXQCarg8bTm97P2t7B6HNHQuReweC4x4BI4iUBiBMxUqwixD12An_0pInNmhH7hmMmmqv5bGkkYeBpejX0VsX7pL47m6o0smiJtobYAgVBo_jBxOsx_RcKYTn2_2l5TGtmrqkYdtGt2keOkm4B8g&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest XOM Dec 2026 90.000 put (XOM261224P00090000) stock quote, history, news and other vital information to help you with your stock trading and...
- [The Dividend Payers That Kept Paying Through 2008 and 2020: What $500,000 in Them Pays a Month Today](https://www.google.com/goto?url=CAES0QEBxCJF14p6Sy4ZtRogddiMJPS-kFr4iQXN6AXvpQc1ndp1Cn8am7EP8oeY0LeC4DnYI5dpQhIeZ4eZETRXi7q9aV9UJ2Rs9t5dT-fFn4MD3e004sV-Stx1b-uGeIQatw2lcAoQdXneL0lNfu23ViGsALybUxA8sDZpK4ipIvl27OlMjN674KisIml8wiE8sxWzpMfPH6ydG2tS4b1eCE-ONm9M6ACPwE3MTjtvq11dp8NLgNWnJKbCpc5uVDMJwFccO7o185fslunS8yP_nN9gBA&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  An equal-weight $500,000 stake in JNJ, PG, KO, PEP, MCD and XOM pays about $1,100 a month, a 3% blended yield. All six paid every quarter through 2008 and...
- [Exxon Mobil Takes Over Roraima Block Off Guyana](https://www.google.com/goto?url=CAESoAEBxCJF11IOnYGtG_gcRdVFbKFpWRmY-q55OctrgWxi6qkuEgMyALspqjYTmKYQ7flE6df8ApEtGPLNmXFWSWkbcptHYu4NGZzxBIWedyx8LUiU5mW_U4BQ3tVR9KqFwejg8ythkvgRAe40_eulWqbIOfs8U_mtOnavDmNTl3ILos5FNmvZaDoUIER47n_w98wnWmI6oGA_NNctoOmVrkje&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>marketscreener.com, 15 hours ago</sub>  
  Exxon Mobil will operate Guyana's offshore Roraima Block through a joint venture with Occidental Petroleum , Bloomberg reported Tuesday.
- [XOM261204P00152500 Interactive Stock Chart | XOM Dec 2026 152.500 put Stock](https://www.google.com/goto?url=CAESbgHEIkXX1PDmea_nFhvaHFSCs5V8MuGbZG_a2BMW-TAm1CYy4aE5Wavcq7aZT-_WewwAE6cU6zdaFulgyGs2caVVjr9D40hJiyH-R9ZPBsfM9CSpSxBb3U0pj9kiumEX_mj2AZvFCIUXY3ptFD4r&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Energy Stocks And Industry News: Oil, Gas, Solar, Coal And Nuclear Energy](https://www.google.com/goto?url=CAESxQEBxCJF17uJmbqwVdC4Tys7rKhbuVotaif5-8ALAmGZlh8mT5oqzRnIfYOo9HQ0UHfWfsPf9OgV-3oRVwQovnGRCvxsm8t2cDvEg86HZm3ddVouJzAqGzAHaz1RjvSy8xmWN_gplA5yEdOxCAXXAd1OxjmOpJ7xFG08dy58FD4xj2C4lTn-hRrexF6Xcg-Dteo39tMsvusxu-Xhn6Uw8pOo0hwoousetwxR-k8Jr3saFpqNy94HTI_ke2H_F_S3Fvr8uc9Pbg&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>Investor's Business Daily, 22 hours ago</sub>  
  Track the latest news, trends and analysis on oil stocks and energy industry news.
- [Missed Out On ExxonMobil's Run? Here Is The Holders' Bet](https://www.google.com/goto?url=CAESugEBxCJF1_BUBvreI8NYKxG7lOkwTnmabeOtbHwo_Mn4v0sp_hRg7UDordVVD22L3MoVmef-9D7MW53SsYUE8tRZIfjbuCnR9d7-jWSjnTrKDnO8aJRily8uiEiUtFCuK2RypM9EXVMzJdKR8ThpU1Zne7fEL-tXiOtP0u1p8XmQAVKm2LGqnz_cPkV4-jYzkijNvBC4buKSu_Ud-0epkkGJtNVfRJaoiDhVpMmAP2A-Tir6GMDVsAhkZ0s&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>Simply Wall St, 15 hours ago</sub>  
  If ExxonMobil sat on your watchlist instead of in your account, the past year likely feels expensive. Holding ExxonMobil over the past year would have...
- [ExxonMobil Corporation (XOM) - What Are Analysts Saying About This Stock?](https://www.google.com/goto?url=CAESwQEBxCJF1_YgGjD4lR9_qgoCSWiA_zvPl3F7s_sMoaZRmtz7nU14PrvdQQOH2bKgt9G8VoLTDWhSFh2cMqeYJs6ksBoWUeevaQT_xYtUAK71E8A5aUtmoMu1yLvLIMcRikzQp_FGNt46r4URhpQzIMg2of_Gfo-6NZijc8jnRciE_AlOnO12Eoou77p6UGEEmvnC-L1YiUFFnQCqZXvrOMhX_fZWbXOiPe6eOCWb-X_8INRA8a3hBnCXjBXMVuW0vGjj&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>MarketBeat, 5 hours ago</sub>  
  Shares of ExxonMobil Corporation (NYSE:XOM - Get Free Report) have earned a consensus rating of "Hold" from the twenty-seven brokerages that are presently...
- [3 Elite Dividend Stocks That Kept Paying You Through the Worst Market Crash in Decades](https://www.google.com/goto?url=CAESvwEBxCJF15GU8fj7WhTKRC3f8pebC76qi3fhXwIEZkd_bHBQrnYf9kKeirFY3dwfDF65YCVfX_jzHBvuk18AN0uT6bNo921rarvCSjw_HInecw3UM53NmjZhD9qVPqtf-NuTByTcn48hkIaZk5vI0XY-wq40kWDnHDat4hzHyDFQIU34Kn1q9NMhTc10pb-8BcA-l6RycQPJreciym1MfOroRr8eOJEDLjopULHZfEjjw1Ci7vRcS0n3UaRDjdU_lw&gsessionid=u8EyBi3W_euM5jRprfiPflDeKsSOWeKZXI8HIlhgFeGMgeSFutgR8w)  
  <sub>24/7 Wall St., 18 hours ago</sub>  
  If you were living on dividends in 2008, you remember which payouts vanished. Bank, insurer, and industrial checks shrank or stopped right when retirees...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.93 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 162.66 (+0.8%), 50d 169.00 (-3.0%), 200d 157.50 (+4.1%); 50d above 200d
Momentum: RSI(14) 48.6 | MACD -1.884 vs signal -2.502 (histogram 0.618)
Returns: 1d +0.7% | 5d +0.5% | 1m -0.5% | 3m -0.8%
52-week range: 114.68 - 187.25 (now 67.9% of the way up)
Volatility: ATR(14) 3.31 (2.0% of price) | annualised 20d 22.1%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 668.71B
Valuation: trailing P/E 16.80 | forward P/E 13.13 | P/B 2.52 | PEG n/a
Profitability: profit margin 10.5% | operating margin 12.9% | ROE 15.5%
Growth (YoY): revenue +32.6% | earnings +111.4%
Balance sheet: debt/equity 12.6% | free cash flow 28.32B
Risk: beta 0.19 | short interest 1.2% of float
Next earnings: 2027-01-29
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 2 beats, 2 in line
  2026-09-30 beat by 3% | 2026-06-30 in line | 2026-03-31 beat by 14% | 2025-12-31 in line
```

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

```text
Consensus: buy (mean 2.42 on a 1=strong buy to 5=strong sell scale, 22 analysts)
Ratings: 3 strong buy, 6 buy, 17 hold, 0 sell, 0 strong sell
Price target: mean 184.50 (+12.5% vs last close), range 162.00 - 213.00
Recent rating changes:
  - 2026-11-12 Bernstein: main, Outperform -> Outperform
  - 2026-11-07 Freedom Broker: main, Hold -> Hold
  - 2026-11-04 Citigroup: main, Neutral -> Neutral
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-02 UBS: main, Buy -> Buy
  - 2026-11-02 Morgan Stanley: main, Overweight -> Overweight
Institutional ownership: 67.7%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.6%), State Street Corporation (5.2%), FMR, LLC (3.6%), Vanguard Portfolio Management LLC (2.9%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 11,634,051 shares in 260 transaction(s) | sold 3,904,152 shares in 49
Net: +7,729,899 shares (-281.3% of insider holdings) | insiders hold 4,976,651 shares
Distinct insiders: 0 buying, 0 selling
(9 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

## Whole-market funds

### Farm goods basket (DBA) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [(DBA) Price Dynamics and Execution-Aware Positioning](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196a7cf33b44a4b710a3ef7b2e547b&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f15%2fDBA_Price_Dynamics_and_Execution-Aware_Positioning_120826065002_1796773802.html&c=6197466154621609706&mkt=en-us)  
  <sub>Stock Traders Daily, 23h ago</sub>  
  Invesco Db Agriculture Fund (DBA) movements set the tone for institutional models. (DBA) Price Dynamics and Execution-Aware Positioning ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.33 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 26.40 (-0.3%), 50d 27.15 (-3.0%), 200d 27.45 (-4.1%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.160 vs signal -0.216 (histogram 0.055)
Returns: 1d +0.0% | 5d -1.1% | 1m +0.9% | 3m -10.2%
52-week range: 25.44 - 29.49 (now 22.0% of the way up)
Volatility: ATR(14) 0.22 (0.8% of price) | annualised 20d 10.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Commodities Focused
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +11.2% a year | beta to the market 0.35
Cost and size: expense ratio 0.85% | net assets 1.02B
What it is made of: Other 49.6%, Cash 47.9%, Bonds 2.5%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 40.1%, Invesco Short Term Treasury ETF 5.8%
Sector mix: Healthcare 16.8%, Industrials 15.2%, Financial services 13.7%, Consumer cyclical 11.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 2 largest holdings, 45.9% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX, TBLL
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 27.60M | fund size: 726.71M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.72 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 29.81 (-0.3%), 50d 31.65 (-6.1%), 200d 30.06 (-1.2%); 50d above 200d
Momentum: RSI(14) 40.4 | MACD -0.557 vs signal -0.670 (histogram 0.113)
Returns: 1d +0.6% | 5d -1.6% | 1m -4.1% | 3m -11.6%
52-week range: 22.36 - 34.10 (now 62.6% of the way up)
Volatility: ATR(14) 0.42 (1.4% of price) | annualised 20d 15.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Commodities Broad Basket
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +13.6% a year | beta to the market 1.09
Cost and size: expense ratio 0.85% | net assets 1.61B
What it is made of: Cash 48.8%, Other 48.4%, Bonds 2.8%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 37.9%, Invesco Short Term Treasury ETF 6.5%, Brent Crude Future Feb 27 6.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Natural gas: 3,834.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 3 largest holdings, 50.8% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX, TBLL, BRNJ27
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -17.2% (-337.85M) over 7d | 1 month: -11.3% (-207.09M) over 32d
Shares outstanding: 54.68M | fund size: 1.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.40 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 90.54 (-0.1%), 50d 91.08 (-0.7%), 200d 94.16 (-4.0%); 50d below 200d
Momentum: RSI(14) 46.0 | MACD -0.393 vs signal -0.397 (histogram 0.005)
Returns: 1d +0.3% | 5d +0.6% | 1m -2.3% | 3m -3.2%
52-week range: 89.72 - 97.74 (now 8.5% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 7.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Emerging Markets Bond
Yield: 5.4%
Credit quality: BBB 33.9%, BB 25.6%, B 19.2%, A 17.3% | US government debt 87.9%
Three-year record: +6.6% a year | beta to the market 1.02
Cost and size: expense ratio 0.39% | net assets 13.44B
What it is made of: Bonds 99.3%, Cash 0.7%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.2% (26.76M) over 7d | 1 month: +1.3% (178.36M) over 32d
Shares outstanding: 149.52M | fund size: 13.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Options Whale Alert: $1.62M Bearish Put Diagonal Spread Opened on $HYG](https://www.moomoo.com/news/post/1007035307/options-whale-alert-1-62m-bearish-put-diagonal-spread-opened)  
  <sub>Moomoo, 16 hours ago</sub>  
  IsharesIboxx $ High Yield Corporate Bond Etf(HYG.US)$ closed up 0.07% at $76.21. A trader sold 20000 Jun 17, 2027 $73.00 puts and bought 20000 Aug 20, 2027.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Why an 8.40% Junk Bond Yield Doesn’t Automatically Beat a 2% Dividend Yield](https://www.google.com/goto?url=CAESsAEBxCJF1yevynczytYqpyTebiFG7eSdX6XYjeX9525L-gLZ3PhXt31p9ioL1xHzLPtwJxkm371mFx77W0-w1Qmhjn3y5uyxONyFSbHTuKWr6hc9AGVDm0lYieT1f9SpU_hEdjtVPHHVmp5_Nst_xzH-cHNfzmQGaXsRxSngv7QZSFM4piConZmpu1GcHxuzYrg3e7wLiEajLJu-34-scgr9-aZ3SsQWqreJxUyPmxwENw&gsessionid=Z0-yzTpt2yWdFfqAnu02Qudi43tCGBGgtDSwjL4x6hvUFxdyG6QPVA)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Junk bonds pay the kind of income that catches a retiree's eye. The ICE BofA US High Yield Index carried an effective yield of 8.40% as of Dec.
- [Avoiding Lag: Real-Time Signals in (JNK) Movement](https://www.google.com/goto?url=CAESuwEBxCJF17PJwbrnWoErxweIOLaw5RXYFiXHFa7QlKqSisyYL0vALem4C8YQcWrzLoiQ4DkBK2GMFp4fyxwalzO4I8MoVqTYCtrysT3vJR3m78b6AY4yLz6okPAtXCw-S5Jc1t7lhXxZJdIKEknyMsmNZ4MpFesvCJJq4ABbIuEvKuUg4Pk_QZJFAnPMV_-FlKD6zC_acBVjxw0nI3w5cciWYnxnha3U5xtx2assa-dCjgmsODYfh2wGJtAV&gsessionid=Z0-yzTpt2yWdFfqAnu02Qudi43tCGBGgtDSwjL4x6hvUFxdyG6QPVA)  
  <sub>Stock Traders Daily, 15 hours ago</sub>  
  Price-action only: Spdr Bloomberg High Yield Bond Etf (JNK) movements set the tone for institutional models. Avoiding Lag: Real-Time Signals in (JNK)...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.36 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 76.54 (-0.2%), 50d 76.91 (-0.7%), 200d 78.96 (-3.3%); 50d below 200d
Momentum: RSI(14) 41.5 | MACD -0.240 vs signal -0.242 (histogram 0.002)
Returns: 1d +0.2% | 5d +0.0% | 1m -1.5% | 3m -2.9%
52-week range: 76.16 - 81.18 (now 3.9% of the way up)
Volatility: ATR(14) 0.26 (0.3% of price) | annualised 20d 3.4%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: High Yield Bond
Yield: 6.1%
Credit quality: BB 59.6%, B 32.1%, Below B 7.2%, BBB 0.8%
Three-year record: +6.2% a year | beta to the market 0.58
Cost and size: expense ratio 0.49% | net assets 17.38B
What it is made of: Bonds 99.0%, Cash 0.8%, Other 0.2%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.1% (-201.21M) over 7d | 1 month: -0.6% (-108.26M) over 32d
Shares outstanding: 228.43M | fund size: 17.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [December 23rd Options Now Available For iShares Trust - iShares 7-10 Year Treasury Bond ETF (IEF)](https://www.nasdaq.com/articles/december-23rd-options-now-available-ishares-trust-ishares-7-10-year-treasury-bond-etf-ief)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in iShares Trust - iShares 7-10 Year Treasury Bond ETF (Symbol: IEF) saw new options begin trading today, for the December 23rd expiration.
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Government bonds demonstrate their defensive value during the pullback in tech stocks! With the 10-year yield hovering around 5%, Fidelity has shifted to a long position in government bonds.](https://www.google.com/goto?url=CAESsQEBxCJF1xWcJoLsZxOogiyeL4mlEiui3Qt0SFju5KBq5PJPRKfsvuKLBF8YclHVScCJ1GAHA78NTkBnIuy8CVpA5E3qU2SM7RDUl7A9beQKuhzICtcY8WIUkE9bVtHpucHm06SWFMBH68_Bs7WJQlIh9yvNt4tBs9zSKfZ-e6t8Ibykcw8qrqZx3ETqeesGXma1hUEKhX0FF6_gBAKPkNkM7eliGvTyVEewgrFS58UXHGQ&gsessionid=aWu54WsqUbKApp5hRbuj9Xn0acgag3NvMKFp6K8o5xXHoqSZXFedOw)  
  <sub>Moomoo, 10 hours ago</sub>  
  MikeRiddell is bullish on government bonds, believing that debt markets are overly confident that the global economy will continue to grow and interest...
- [Apollo: The Fed is fighting the wrong battle](https://www.google.com/goto?url=CAESiQEBxCJF15R7K15ZmtilAmOxrz_SqEwMvgiUm_z2hs5jei8zCZZ3RVGyw_c0R5Xkq7xWAyLi6CwBn723KIn_6ObEPKI_DC5E7DrCe4doVQ9AmdTIhexVbwehtd381FnjflsxhJvKp3HYBeuWAjRP1lHajvpj6g6-86MIbD4zpnpE1Gx34qZiBvX7eg&gsessionid=aWu54WsqUbKApp5hRbuj9Xn0acgag3NvMKFp6K8o5xXHoqSZXFedOw)  
  <sub>Seeking Alpha, 25 minutes ago</sub>  
  Apollo's chief economist says the Fed should track signs AI investment may moderate by 2027, rather than focus on backward-looking inflation measures.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.10 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 90.94 (+0.2%), 50d 90.63 (+0.5%), 200d 93.16 (-2.2%); 50d below 200d
Momentum: RSI(14) 51.7 | MACD 0.002 vs signal 0.044 (histogram -0.043)
Returns: 1d +0.3% | 5d +0.8% | 1m -0.8% | 3m -0.1%
52-week range: 88.92 - 97.99 (now 24.0% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 7.3%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Long Government
Yield: 4.1%
Credit quality: AA 100.0% | US government debt 99.6%
Three-year record: +2.5% a year | beta to the market 1.20
Cost and size: expense ratio 0.15% | net assets 45.58B
What it is made of: Bonds 99.6%, Cash 0.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 39.5% of open interest (6,256,437 contracts)
Change on the week: -0.5% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +5.5% (2.36B) over 7d | 1 month: +5.9% (2.53B) over 32d
Shares outstanding: 501.07M | fund size: 45.65B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Stock market today: Dow, S&P 500, and Nasdaq in focus at the opening bell](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196984f9f145329f8786eb9dd5b71a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fstock-market-today-dow-s-p-500-and-nasdaq-in-focus-at-the-opening-bell%2far-AA2j78w1&c=17453832341838548736&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 31h ago</sub>  
  Quick ReadNVIDIA sank more than 5% on chip export worries, and Tesla slid after SpaceX merger talks collapsed, dragging the S&P 500 down 1%.QQQ leads the premarket bounce while IWM barely moves, ...
- [Cash burners like Lucid, Joby beware: A Fed hike could put speculative small caps on notice](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196984f9f145329f8786eb9dd5b71a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcash-burners-like-lucid-joby-beware-a-fed-hike-could-put-speculative-small-caps-on-notice%2far-AA2j7bJ3&c=499031655833166852&mkt=en-us)  
  <sub>Benzinga on MSN, 30h ago</sub>  
  The Federal Reserve concludes its final policy meeting of 2026 on Wednesday, with another rate hike threatening to put small-cap stocks under particular pressure. The September increase was the first ...
- [The 2% Week Behind Six 100% Trades](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196984f9f145329f8786eb9dd5b71a&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-2-percent-week-behind-six-100-percent-trades-2612%2f&c=7344959959567673621&mkt=en-us)  
  <sub>ainvest, 20h ago</sub>  
  A viral post claimed six trades returned 100%–200% on SPY, QQQ and IWM in a week when the ETFs moved less than 1%.
- [Tuesday’s Charts – The Nasdaq Leads a Bounce, but the Russell 2000 and SOX Close at Two-Week Lows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196984f9f145329f8786eb9dd5b71a&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2ftuesdays-charts-the-nasdaq-leads-a-bounce-but-the-russell-2000-and-sox-close-at-two-week-lows&c=190252003593529453&mkt=en-us)  
  <sub>TheStreet Pro, 23h ago</sub>  
  The S&P 500 and Nasdaq bounced off Monday’s lows, while the Russell 2000 and SOX closed at their lowest since November 25. Copper’s 50-DMA crossed below its 200-DMA, and the 1-day VIX is pricing about ...
- [Los fondos cotizados en bolsa presentan resultados mixtos mientras las acciones estadounidenses suben después del mediodía.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196984f9f145329f8786eb9dd5b71a&url=https%3a%2f%2fes.finance.yahoo.com%2fnoticias%2ffondos-cotizados-bolsa-presentan-resultados-181658385.html&c=16254244982623877815&mkt=en-us)  
  <sub>Yahoo Finanzas, 28h ago</sub>  
  Indicadores generales del mercadoEl fondo cotizado en bolsa (ETF) IWM, que abarca el mercado general, cayó, mientras que IVV subió. El fondo Invesco QQQ Trust (QQQ), de alta liquidez, ganó un 0,7%.Los ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 272.42 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 272.02 (+0.1%), 50d 275.56 (-1.1%), 200d 280.09 (-2.7%); 50d below 200d
Momentum: RSI(14) 48.2 | MACD -0.940 vs signal -1.405 (histogram 0.464)
Returns: 1d +0.7% | 5d -1.6% | 1m -3.6% | 3m -5.3%
52-week range: 239.61 - 305.09 (now 50.1% of the way up)
Volatility: ATR(14) 4.71 (1.7% of price) | annualised 20d 23.6%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Small Blend
What it holds: P/E 14.35 | P/B 1.96 | P/S 1.19 | 3y earnings growth n/a
Yield: 1.0%
Three-year record: +14.8% a year | beta to the market 1.28
Cost and size: expense ratio 0.19% | net assets 76.07B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Glaukos Corp 0.5%, JFrog Ltd Ordinary Shares 0.4%, BrightSpring Health Services Inc 0.4%, Bright Horizon Energy Corp 0.4%, Kymera Therapeutics Inc Ordinary Shares 0.4%
Sector mix: Healthcare 21.9%, Financial services 18.1%, Technology 13.6%, Industrials 12.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 2.1% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.35 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.4% above the current prices
Holdings read: GKOS, FROG, BTSG, HZN, KYMR
Recent rating changes among them:
  - GKOS: 2026-10-29 HC Wainwright & Co.: main, Buy -> Buy
  - FROG: 2026-11-12 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - BTSG: 2026-11-03 Guggenheim: main, Buy -> Buy
  - HZN: 2026-09-21 B of A Securities: main, Buy -> Buy
  - KYMR: 2026-11-02 Barclays: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 6.9% of open interest (452,051 contracts)
Change on the week: -5.1% of open interest
Crowding: 88% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 281.05M | fund size: 76.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Saba Capital Management, L.P. Adds to Gabelli Ellsworth Growth & Income Fund Ltd (ECF) -- Shares Look 40% Undervalued on GF Value](https://www.gurufocus.com/news/9246328/saba-capital-management-lp-adds-to-gabelli-ellsworth-growth-income-fund-ltd-ecf-shares-look-40-undervalued-on-gf-value)  
  <sub>GuruFocus, 12 hours ago</sub>  
  Saba Capital Management, L.P. (Trades, Portfolio) has disclosed an incremental purchase of shares in Gabelli Ellsworth Growth & Income Fund Ltd (ECF), a…
- [Saba Capital Management, L.P. Trims PIMCO Dynamic Income Strategy Fund (PDX) Stake -- Shares Look 363% Overvalued on GF Value](https://www.gurufocus.com/news/9246325/saba-capital-management-lp-trims-pimco-dynamic-income-strategy-fund-pdx-stake-shares-look-363-overvalued-on-gf-value)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Modest Reduction in a Meaningful Position Saba Capital Management, L.P. (Trades, Portfolio) reported a reduction in its stake in PIMCO Dynamic Income…
- [Saba Capital Management, L.P. Adds to Mexico Fund Inc (MXF) Stake -- Shares Trade 35% Below GF Value](https://www.google.com/goto?url=CAESvwEBxCJF18ruQcEmjfthqfUUbrUR25VlWDkKmUOss8z4JRiO8nr4flwBtbVAwtgaj7wPXYBRGy7I1e4kaKGy5s0AbHnMAbMO0M6MB0wfEG8eHik0xge3gPOuj7wvlhyZ3rwTg7OGj-1YA13EIKNugQGMlvWnhBMzuvXYK1KcCIg7EaCftuBU8giU5wmIzHQQXd6ZZ6zqTZ8KptMDeQWFqHqYZfCOPMYVhJyk2q33RlJCzf3XNuQa4uzR_mJgnxN2Zw&gsessionid=Wd-CLFhGeW54E82ZZgn7yanAzpk2r-yA5vrJy-O6xrOOInasulFKew)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Modest but Telling Addition to the Position Saba Capital Management, L.P. (Trades, Portfolio) disclosed an incremental purchase of Mexico Fund Inc (MXF)…
- [Saba Capital Management, L.P. Adds to BNY Mellon Strategic Municipals, Inc. (LEO) -- Shares Look 24% Undervalued on GF Value](https://www.google.com/goto?url=CAES1QEBxCJF105rWJLhkowIuv3cvjC9zcyYpZuZ0wfxCbTG7sjNIfmp1wNf6mHm43By-1B7dssp0hY66K9Xsl0xTHzD1wY1awOJd1YJXwBKpCnXO84SVUYeDuyis33AlgVu6-qmvGzcjI1JZUVsFbt1ueN_VCI3QX9cfTItgwi13K0sjL87FfovkPTZKMbyenMasO7Ov5lOTRAiv6YrUfp4BxZOfMk_hn5q5M1rqzuohotaz9aNYARp3_ly0g3MSQGkS1R_nlqKMDl7KSj8eDMvfpVv9xzvtVw&gsessionid=Wd-CLFhGeW54E82ZZgn7yanAzpk2r-yA5vrJy-O6xrOOInasulFKew)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small but Telling Addition to a Closed-End Fund Position Saba Capital Management, L.P. (Trades, Portfolio) has disclosed a modest increase in its stake…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.50 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 103.36 (+0.1%), 50d 103.34 (+0.2%), 200d 106.70 (-3.0%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.107 vs signal -0.090 (histogram -0.018)
Returns: 1d +0.3% | 5d +0.6% | 1m -1.1% | 3m -0.8%
52-week range: 101.83 - 111.72 (now 16.8% of the way up)
Volatility: ATR(14) 0.49 (0.5% of price) | annualised 20d 6.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Corporate Bond
Yield: 4.8%
Credit quality: A 46.4%, BBB 40.8%, AA 11.7%, AAA 1.2%
Three-year record: +3.1% a year | beta to the market 1.23
Cost and size: expense ratio 0.14% | net assets 33.53B
What it is made of: Bonds 99.0%, Cash 1.0%, Convertible 0.0%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +5.6% (1.78B) over 7d | 1 month: +6.1% (1.94B) over 32d
Shares outstanding: 324.86M | fund size: 33.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Worried About the "Magnificent Seven" Heading Into 2027? These 3 ETFs Track the Market Without the Heavy Tech Exposure](https://www.nasdaq.com/articles/worried-about-magnificent-seven-heading-2027-these-3-etfs-track-market-without-heavy-tech)  
  <sub>20 hours ago</sub>  
  Key PointsThe ETFs listed here track the S&P 500, but do so without weighting the stocks based on their market caps..
- [Does a 0.90% Gain in the Nasdaq-100 ETF Signal a Narrow Rally When the Equal-Weight S&P 500 Fund Is Flat?](https://kalkine.ca/by-topic/mutual-funds-etfs/does-a-090-gain-in-the-nasdaq-100-etf-signal-a-narrow-rally-when-the-equal-weight-sp-500-fund-is-flat)  
  <sub>2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports..
- [Is the Session Narrow as the Nasdaq-100 ETF Adds 0.90% and Small Caps Fall 0.36%?](https://www.google.com/goto?url=CAEStQEBxCJF11WhM7qk54x78aW-lwrQY2zeB-qBxKNIj4NyoHAxtqvke4j-KK0Jjmy5j9MeA-A4O7eoHf9bOdRjtY9bT9o8sb70b_7Tn7nXmsHEKZbHcZ2Kie1akB9mutnfM2SgzXXRPw1QTVcFRB5XYDnvy3JQtfJF0eIi7XOSDJ2oxMxQdtwExJ_5BCOgGAOQYJFLdsF40pVnoUme_Y8dtr83yqIVCYJaGDzFbYdQb1bDz7kfYtGk&gsessionid=tDsX_SWTz6t4wwB4bm_zuTa8frx4ZQhCMAdofScCEfmzmFyAfQxHEA)  
  <sub>1 hour ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports..
- [Interactive Brokers Review: Is It Worth It For Canadians?](https://www.google.com/goto?url=CAEScQHEIkXXSXQpT-pFhqM3a3b8qkefEtrIof2m6e3LbL2OTs0Ns9ch-m25v6IbsNHx822voF3Gm8ao0GrPjiwxRcSc4GNM2xK6_3YsH0RW8hRON3sY19JUroaNoK2GYfiMq_RReDiz0Ty1N2VaJYVjXMSq&gsessionid=tDsX_SWTz6t4wwB4bm_zuTa8frx4ZQhCMAdofScCEfmzmFyAfQxHEA)  
  <sub>5 hours ago</sub>  
  Interactive Brokers (IBKR) Canada is a global trading platform for Canadian investors. It combines low fees with a powerful trading platform and....
- [Top 3 Index Funds Compared: Which Held Up Best in a Narrow December 8 Rally, Invesco QQQ Trust (NASDAQ:QQQ), Equal Weight or Small Caps?](https://www.google.com/goto?url=CAES6wEBxCJF1yzY1A_pQ3eG3qLBy_lM5RAVh8yFzknOJZh9J3TeEcrVjuriwDElcMiqHUlrlqhnzLeHh9Iuv4lb9nJ4XZJnDwjLfiLNBH-gn3I5oEr1uu6kN1RSpS7GRhTtv4JFP4nv071G-s0PI02ODtGWxA34F7U4OOnLfeaVkUzqmRPq_WGovHMz4OFh3oU0vwiZfRK8EBNurwCEwav17w6aVqXb8M4cfMn28JwE-sxnSkqWRrnHPo_HJmkNaEEAQ-UBWe8YrV7lgmyj3sa0bLBbKh4YYV5QDtcOM4GrMq_2DvKu7N04Zf7WvnmG&gsessionid=tDsX_SWTz6t4wwB4bm_zuTa8frx4ZQhCMAdofScCEfmzmFyAfQxHEA)  
  <sub>2 hours ago</sub>  
  Top 3 Index Funds Compared: Which Held Up Best in a Narrow December 8 Rally, Invesco QQQ Trust (NASDAQ:QQQ), Equal Weight or Small Caps?.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 218.90 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 217.24 (+0.8%), 50d 216.13 (+1.3%), 200d 210.12 (+4.2%); 50d above 200d
Momentum: RSI(14) 53.8 | MACD 0.546 vs signal 0.325 (histogram 0.220)
Returns: 1d +0.5% | 5d -0.3% | 1m -0.9% | 3m +2.7%
52-week range: 188.07 - 223.33 (now 87.4% of the way up)
Volatility: ATR(14) 2.81 (1.3% of price) | annualised 20d 17.2%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Large Blend
What it holds: P/E 20.31 | P/B 3.04 | P/S 1.88 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +15.0% a year | beta to the market 0.75
Cost and size: expense ratio 0.20% | net assets 103.81B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Moderna Inc 0.4%, PTC Inc 0.3%, IDEXX Laboratories Inc 0.3%, Accenture PLC Class A 0.3%, AppLovin Corp Ordinary Shares - Class A 0.3%
Sector mix: Technology 16.1%, Industrials 15.3%, Financial services 14.0%, Healthcare 13.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 1.5% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 55.1% | hold 44.9% | sell 0.0% (mean 2.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -7.6% above the current prices
Holdings read: MRNA, PTC, IDXX, ACN, APP
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - IDXX: 2026-11-03 Morgan Stanley: main, Overweight -> Overweight
  - ACN: 2026-10-26 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - APP: 2026-11-06 Wells Fargo: main, Equal-Weight -> Equal-Weight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 11.9% of open interest (2,093,279 contracts)
Change on the week: -1.2% of open interest
Crowding: 97% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +3.1% (3.16B) over 7d | 1 month: +2.7% (2.76B) over 32d
Shares outstanding: 476.73M | fund size: 104.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [U.S. in the grip of 'unsustainable fiscal situation,' outgoing CBO chief warns](https://seekingalpha.com/news/4680630-us-in-the-grip-of-unsustainable-fiscal-situation-outgoing-cbo-chief-warns)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  U.S. debt watchdog chief Phillip Swagel warns of a possible market shock, with national debt crossing $40T and public debt topping $33T, about 100% of GDP.
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Apollo: The Fed is fighting the wrong battle](https://www.google.com/goto?url=CAESiAEBxCJF100xIZgUfoBC8N2xYTXO2QFK2Oc09ARggL-bpk4iMcZi8DbiRRGrY9u_I3z_yI0cSppFQ8obz9Ueft-cNRRVIGcRPxZpqpbAdT2i0d2tF7fUqhw1-S6tqGdq5ljwsGU269EsY0mBzViSJi9mlrdAn7yTdJdygtzhNcCHm5m4klSENOfo&gsessionid=RED-EOvl13GNB2tNZu7C89i4n-Kw_0bZkHFiQE_DnxbO2V4EBoiMXg)  
  <sub>Seeking Alpha, 25 minutes ago</sub>  
  Apollo's chief economist says the Fed should track signs AI investment may moderate by 2027, rather than focus on backward-looking inflation measures.
- [Traders said to bet on higher interest rates into 2029](https://www.google.com/goto?url=CAESkQEBxCJF1z6XElionqKGmdANFwpMIKpnR02itIywJC2tPnojptkq43SAm837JQ9vxrnsG0cX1gBM8S2xdpTWCvOufUBmIKTxQ620fwjYBtYSwmM1FdHl9HvzaqOEi8vWPKefrdpNVTkF9qfprU5QvbHgyQdu5R1Hbk-BtbS14SKS61-3dV5rzowN39bv3LOtjE-P&gsessionid=RED-EOvl13GNB2tNZu7C89i4n-Kw_0bZkHFiQE_DnxbO2V4EBoiMXg)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Interest-rate futures imply Fed and Bank of England rates near 4.5% by mid-2029, with ECB near 3% and Bank of Japan at 2%, the FT reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.29 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 81.34 (-0.1%), 50d 81.35 (-0.1%), 200d 81.91 (-0.8%); 50d below 200d
Momentum: RSI(14) 46.7 | MACD -0.046 vs signal -0.024 (histogram -0.021)
Returns: 1d +0.1% | 5d +0.2% | 1m -0.4% | 3m -0.2%
52-week range: 81.05 - 83.18 (now 11.0% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.4%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Short Government
Yield: 3.6%
Credit quality: AA 100.0% | US government debt 99.4%
Three-year record: +3.7% a year | beta to the market 0.27
Cost and size: expense ratio 0.15% | net assets 27.04B
What it is made of: Bonds 99.4%, Cash 0.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 29.3% of open interest (4,014,936 contracts)
Change on the week: -1.9% of open interest
Crowding: 85% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.2% (-315.24M) over 7d | 1 month: -1.0% (-270.08M) over 32d
Shares outstanding: 332.75M | fund size: 27.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [U.S. in the grip of 'unsustainable fiscal situation,' outgoing CBO chief warns](https://seekingalpha.com/news/4680630-us-in-the-grip-of-unsustainable-fiscal-situation-outgoing-cbo-chief-warns)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  U.S. debt watchdog chief Phillip Swagel warns of a possible market shock, with national debt crossing $40T and public debt topping $33T, about 100% of GDP.
- [Government bonds demonstrate their defensive value during the pullback in tech stocks! With the 10-year yield hovering around 5%, Fidelity has shifted to a long position in government bonds.](https://www.moomoo.com/news/post/1007064579/government-bonds-demonstrate-their-defensive-value-during-the-pullback-in)  
  <sub>Moomoo, 10 hours ago</sub>  
  MikeRiddell is bullish on government bonds, believing that debt markets are overly confident that the global economy will continue to grow and interest...
- [David Swensen’s Portfolio – A Yale-Style Mix for Individuals in Six Index Funds](https://www.google.com/goto?url=CAEScgHEIkXX9CX9hV2Bdz1ze9h99zQXA_7JNcbcpHST3GnX3LXs8reYqgJgUZGTvmUbR8YVkrmSUdnmGv5BP-TpIF8F0q5QyjE4BHMORWVoIiBJz2tZgtKZkKcm8lhUhYHndRl_brrNtMRARs9QOsys5oL5bQ&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>Money Crashers, 17 hours ago</sub>  
  David Swensen's plan for individuals spreads money Yale-style across six index funds, from stocks to Treasuries. Find out how to build and rebalance it.
- [Cathie Wood’s ARK Invest Buys AMD, RKLB, and More; Offloads NVDA Shares](https://www.google.com/goto?url=CAESnQEBxCJF19x95g54wUwKvX8AjdnsHJiwZMwV7WgW9l7uJ4AwycMj-8DbyJw0lpjAL26IZByrEV5EXFHBlQUC5MDsUTZDW4SCGirouarmsByuSlHvMQaFyv9fKuzGPS_QDwvr9Ko9qL_AAlC6lVVkyuFR_g1zldBIXlkASRWLaTuzQzaugDsdmJYnUyHEYhfhHgOBGTrgoVo7jcv-AdUG&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>TipRanks, 2 hours ago</sub>  
  Cathie Wood's ARK Invest bought shares of Advanced Micro Devices ($AMD) and Rocket Lab ($RKLB) on Tuesday, December 8. The investment firm also bought...
- [Traders said to bet on higher interest rates into 2029](https://www.google.com/goto?url=CAESkgEBxCJF1w9v0XY79WOwrhYQ3h8nAX2h9coAUdu2w_TTZD0MpiEbKb58nSBOCj86QHZSqth8aZH_Y46EjM7cyiWBiBjlpjtamyYMdJCJjJqLba51XsuUsWRhRn2PQlbf7uVsZLb35_cCA9lBsBD4uOeWTCy3xgmmSJYRUqPt_57zPUtcuz1ELvUWqyWfQeUxG0nb3A&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Interest-rate futures imply Fed and Bank of England rates near 4.5% by mid-2029, with ECB near 3% and Bank of Japan at 2%, the FT reports.
- [The Gone Fishin’ Portfolio’s 10 Funds Include High-Yield Bonds & Gold Miners - Rebalance Yearly](https://www.google.com/goto?url=CAEScAHEIkXX5_8FWLYV97BCYr6C6PYyEH8hC7MmeQgF00ZlISScm3EaJPVu5WFpeLCA0pOEn76XEvmNvlQYBhm_W9o7VunfB00j4tqN9bZtZCVgvfGZ31xS_XwtbwnVs2bdI6sW3UZHr8PiCfRPnXuVjcY&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>Money Crashers, 15 hours ago</sub>  
  Alexander Green's Gone Fishin' Portfolio holds high-yield bonds & gold miners among its 10 funds. Learn how to build it yourself and rebalance it once a...
- [ASML Stock Falls as Firm Warns of ‘Potential Unintended Consequences’ of U.S. Chip Curbs](https://www.google.com/goto?url=CAESrwEBxCJF19u8RXQrqB_p2AUlIKkpKnCePC_G-vsxm-f-U5lhB6n93NsNxgItk5iM4hmE7Gq8fuAOf9PYSEBcmWvcSOTQ-p6b9MurLlmTSJoxYRSl-jxbYA3O9gvTBMHg-sMJVhix7-W0DngvMlDb8yzLSmFycu9fq96U1AGOCqENMwIsnZmmls748Vejdxh9jDL3f4cX92TILTfgYCZirBbZkAVG7evU1dVpXhBowBgu&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>TipRanks, 19 minutes ago</sub>  
  Shares of Dutch chipmaking equipment giant ASML Holding ($ASML) fell 2% to about $1304 early Wednesday. This came after the company warned in a statement...
- [Stock Futures Under Pressure as Investors Await Fed’s Interest Rate Decision](https://www.google.com/goto?url=CAESpQEBxCJF14nRx4c9N_lfByGIrwrPyToYiEIDBqvc9Bz4wl-RE1H3s1qumVE1mhnrL8xU5zIsQf7z_I08_z-oFH-EOfj6SSBMrCoQqXwpdQG0ex1GqXRxOCPLCObYvWp5fL086Lgr0a1lVofynoBEtDkJtNryNh_z-HrZltO5xPqPyWuhejIgl0ux2VykL2wCyjzmsodrJKbIXdoYZrO8OMHyBdWu_n8&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>TipRanks, 1 hour ago</sub>  
  U.S. stock futures edged lower on Wednesday morning ahead of the Federal Reserve's final interest rate decision of 2026. The central bank will announce its...
- [Oracle vs. Adobe — Which AI Stock Offers More Upside Ahead of Earnings, According to Analysts?](https://www.google.com/goto?url=CAESswEBxCJF1zmCQm3gpnytwLGQF9bOzrQJ0I-bt5XNUkksyH-vkaVqK1zrVjkRFpyX2OQDUBqzsPhijJJiFBWzZPtHdeUigV9-MqyrVYslEerVqNPkhEzU1_MJzIN5docOtIWxYvnI05v55RYvAvqCZYbX6dWSt-ec8OPhVdbqujTLfkdV5moZAT8ivp61NxBf-hd6mCvHBu2YbHg27O7Jd79607iXoDZLEeWMYDOCSUas4qjOvA&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>TipRanks, 6 minutes ago</sub>  
  Adobe ($ADBE) reports its fiscal fourth-quarter 2026 results today, December 9, after the market closes, while Oracle ($ORCL) follows with its fiscal...
- [Micron Stock Price Forecast — What Top Analysts See Ahead of December 17 Earnings](https://www.google.com/goto?url=CAESqQEBxCJF1z2MGiG3PUCG1KMOtOD3QkgwkCh0HN-JYQve8JsyFERes2DZpiAWgy752zCrfjQDV1kbvLQBsTeUyT9YCBGNVTxmmqo8dZTg0As3AABRvOl95dWDM7U-_v9JlA6Ev3YbkXa43kgG4Mf1YwMwjW5cQh1_go4Mbue431pLVD0SD8LjO4Sx5_9j0IugbYTds4TQ-xaFUjx4vDSZdhZMIDHyAdz87ia7&gsessionid=I416l7boW0yzm5ACOE7mqJtGtMIwNHGB1hO_ZXa4M3le80CFhN0Pdg)  
  <sub>TipRanks, 9 minutes ago</sub>  
  Micron ($MU) stock rose more than 2% at Wednesday's open. The stock is drawing close attention from Wall Street ahead of its fiscal first-quarter earnings...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.68 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 104.89 (-0.2%), 50d 105.19 (-0.5%), 200d 108.12 (-3.2%); 50d below 200d
Momentum: RSI(14) 45.2 | MACD -0.310 vs signal -0.242 (histogram -0.069)
Returns: 1d +0.3% | 5d +0.6% | 1m -1.3% | 3m -1.5%
52-week range: 103.90 - 111.88 (now 9.8% of the way up)
Volatility: ATR(14) 0.40 (0.4% of price) | annualised 20d 6.2%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Inflation-Protected Bond
Yield: 4.3%
Credit quality: AA 100.0% | US government debt 99.3%
Three-year record: +3.0% a year | beta to the market 0.78
Cost and size: expense ratio 0.18% | net assets 14.30B
What it is made of: Bonds 99.3%, Cash 0.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 39.5% of open interest (6,256,437 contracts)
Change on the week: -0.5% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.2% (-171.10M) over 7d | 1 month: -0.6% (-87.93M) over 32d
Shares outstanding: 137.09M | fund size: 14.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  iShares 20+ Year Treasury Bond ETF (TLT) · 0.63% · -1.88% · -5.01% · -8.51% · -8.84% · -46.77% · -1.68%.
- [Is iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) the Top 5 Fund With the Heaviest Fed Exposure Into December 9?](https://kalkine.ca/by-topic/mutual-funds-etfs/is-ishares-20-year-treasury-bond-etf-nysearcatlt-the-top-5-fund-with-the-heaviest-fed-exposure-into-december-9)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Is iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) the Top 5 Fund With the Heaviest Fed Exposure Into December 9?
- [With the Fed Meeting Near, Does iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) Stand Out as Most Exposed Among the Top 5 Funds?](https://www.google.com/goto?url=CAES5wEBxCJF13QJ627lEa3UvWyoeUNSRctPCoxllCvsTkQbjpYveUkbwO5VjaGvyUKbc59IFvoLWWhPcFQ1Q65hKYsZOgCfEpBfsyExxrewiqRsqrYR_RU8t7PQUqamF0iFkdy7qzOExbQ5V0uih04GLdVZJITMqmOXkuvbT8PnMWYFkQDW9dvyDzwZINAoDA0hFqc40Pq_HCRHFkYmWVbdsHp0WFrVAQM991rsbh9J1U6_XjPelHH_AJlO4LuQeCZ1sIKm_Fm3fTpAbhjZYL---jA5C2zNKc3znWLN8K-L3fi6DIcSiz89MiI&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>Kalkine, 1 hour ago</sub>  
  With the Fed Meeting Near, Does iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) Stand Out as Most Exposed Among the Top 5 Funds?
- [iShares 20+ Year Treasury Bond ETF (TLT) options chain](https://www.google.com/goto?url=CAESkwEBxCJF15P42kWp4e1ZNdOJP5QDR08DVqj-FGY2qK30mp5XAI666LVcFsTtX-zV5bpenZudIObscyJMsLedoeevLLRZBlP0sXHnc4TUjnuKxCerevXCijXCrzXy4w86kwDdztchQ61PxF-kd6UX1UK2Qly1GtO-5Q3QwIZacSfUyelS2vOIips-UDYll8qY_NQhKYc&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  View the basic TLT option chain and compare options of iShares 20+ Year Treasury Bond ETF on Yahoo Finance.
- [Behavioral Patterns of TLT and Institutional Flows](https://www.google.com/goto?url=CAESwAEBxCJF19PZ2DnwUjepmJ4EaMhAux4WMKwMUpe-VP8Dhs9woHnnFNE9W6efffIN1Q_o_dN3dPxbCnjf6ndsRc7VX2qvYwhCZ8OXUFebQwvj1q8NVwYAnDhvJpG2BxQ55svacAG1gaLu9CruP2L61zjy1SSKlASn9nKbtTcigiL39ES4GbByM83QvZz63Ti5Q4pSMwZq7r2DdVhp-Bu3cZmGIbyUda8rwfTjv-uAJo2RpdIEEkGM1rgTLfHk_zAXrtA&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>Stock Traders Daily, 7 hours ago</sub>  
  Price-action only: Ishares 20+ Year Treasury Bond Etf (TLT) movements set the tone for institutional models. Behavioral Patterns of TLT and Institutional...
- [Fed’s Final Rate Decision Of 2026: 25 Bps Rate Hike ‘Almost Certain’, Say Retail Traders In A Poll](https://www.google.com/goto?url=CAES6gEBxCJF10GTtsdWm_eCLGd084ExE76Ickl7NQ71PistXshPhxzIwoos1KRkCE-AXtXfO0hTESneBjk5pPDJ7Mt9QymMAkpigxsunOjpSxZpUPhKSorEaxE095TDxP5VaecsLjy_P-J8SNJs-kRkWIzqG3St_atf1nHHiRuqTOxekxw6igdYuEP1AtiPGNGhX2E-cjiKyK-sj4gk9E0kbtCLGpVnARGVG-pQbWM_uoJ1Cb7R49j5GIFcG2V37RNTxz6CkUyW6uPKs_LWVRiB3O6-id9JqOEwjQmEtMQI-D05WxKG-jlQQQSm_mY&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>TradingView, 13 hours ago</sub>  
  Meanwhile, 27% expect the central bank to hold interest rates steady, and 17% expect the Fed to hike by 50 bps. Data from the CME FedWatch tool puts the...
- [Which of the Top 3 Rate-Sensitive Names Faces the Heaviest Pressure While the 10-Year Holds Near 5%? iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT), Toll Brothers or AT&T?](https://www.google.com/goto?url=CAESjAIBxCJF16_UP1f3-1p-IXiZJSQKS6eYsZV_rkIP51zf9GxIQc7HgzE5NvdNmy2lNNBU81OAC0Ho9hZYxDWhhVXBD8xDTYOwncXtQOELuvAlGGPNv9b3W1Q7yNNNLidmEwnr1r07Lr5M4NkbHzUaDz7QRx55l7yyzNdISaVzwk4tVhhJJ1v5pGHo-eT0bbqGB2lDob3sA18_0IUqYsDkOLCNrE1KHahxF00hrF7rzPwwVjR1ALjuNDkuEnUh6KbaVBFvelL1Bey6WUJ_VJQLVzAvvxT59QuSDYm5ol0Qx04kAdThSeZFHPzQaxYYAn3bT9AdWKUTHLBYGzP-lZGhIvp91f09xLq5K-G3mjOB&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>Kalkine, 1 hour ago</sub>  
  Which of the Top 3 Rate-Sensitive Names Faces the Heaviest Pressure While the 10-Year Holds Near 5%? iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT),...
- [TLT December 23rd Options Begin Trading](https://www.google.com/goto?url=CAESgwEBxCJF178_S-14edAfJquofNLLHn--B0_isa7TqPHIL52fZqIhHyrAV2fRxnJZv0HcYqdmGbNhlpEXoCtKx26J-AGZXsWB8TMvBwtxgoHkMUqeGsnX1GozUVuDLcpbPu0iEBxlbC5cW_0SM5FKsGL3tYmQILJwc0Rgxq5fjkfZGZKspA&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in iShares Trust - iShares 20+ Year Treasury Bond ETF (Symbol: TLT) saw new options begin trading today, for the December 23rd expiration.
- [Top 3 Rate-Sensitive Names With the 10-Year Near 5%: Which Faces the Greatest Exposure, iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT), Toll Brothers or AT&T?](https://www.google.com/goto?url=CAES-gEBxCJF10RLC-SsONpATcxzSx01wVUnu6BQjGDd8k6gfFFc1cSRsbX3JVRLAse1zq8gmv6DwCzzRuAFVzKfFQyXtdW93HpLhFrVSuVKMVmzobABay0qfQ4K9J_Sjp1tV0Yx7YuNyovThLjYpLyfaNu0IbpM7pdRS1UXKMQS0mF7mSJn3fORr_x0UJ8TDBsYbHRTfAm4VJnh3IrrFqmOkIlXWSQZ5SXYc2boU2QQRNy82SDOdKA0K0zwVFGirTh0cau71me3-N-DAQW4WgafylVO1DsPW83S697QRzDRGWhBs1IV5LLVh6OIOBg3mtaIUr5EJc--m7-F0jeH&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Top 3 Rate-Sensitive Names With the 10-Year Near 5%: Which Faces the Greatest Exposure, iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT), Toll Brothers or...
- [Could a 25 Basis Point Fed Move Weigh Heavily on iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT)?](https://www.google.com/goto?url=CAESxwEBxCJF17v-y-Oiwwql2rpbkKaq66cOItck6sFhQAcrc1bAqVGRe3VYHET0t9Uh277mpf1MOzAXeePZQs4xPcawVapyLp9F9e3dHP5YQNozTzHg2C5ZGLs9f7lxEtKJkNgDSkQLOVpNNJUe5bpiWHh4LfgYT5aak3Xx-PtsR9z_mls0cQsmjMmAtQvjLmlqaX3XvsK2I1NUfC4Nf1ktomJaE0_I6e37F-_RILSMI16f2GTNhJxjsn2kWoa7NYFcPWyATxx-5Y54&gsessionid=SiI8ATNjEeg10TCS8JH5IMBLkni4klMHIKmxMiaGA-xWFgT4DBNSBQ)  
  <sub>Kalkine, 2 hours ago</sub>  
  Could a 25 Basis Point Fed Move Weigh Heavily on iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT)?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.75 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 80.55 (+0.2%), 50d 80.17 (+0.7%), 200d 83.63 (-3.4%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -0.040 vs signal 0.016 (histogram -0.055)
Returns: 1d +0.5% | 5d +1.2% | 1m -1.5% | 3m -0.0%
52-week range: 77.11 - 90.82 (now 26.5% of the way up)
Volatility: ATR(14) 0.76 (0.9% of price) | annualised 20d 12.9%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Long Government
Yield: 4.8%
Credit quality: AA 100.0% | US government debt 99.6%
Three-year record: -1.3% a year | beta to the market 2.28
Cost and size: expense ratio 0.15% | net assets 49.06B
What it is made of: Bonds 99.6%, Cash 0.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 35.5% of open interest (2,481,921 contracts)
Change on the week: -2.3% of open interest
Crowding: 37% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 109.70M | fund size: 8.86B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Dollar's Under-the-Radar Rally](https://www.etf.com/sections/features/dollars-under-radar-rally)  
  <sub>ETF.com, 15 hours ago</sub>  
  The U.S. dollar has erased its entire post-Liberation Day decline, and UUP is now outpacing both VOO and QQQ this year.
- [Can Wednesday's 25 Basis Point Fed Move Strengthen Invesco DB US Dollar Index Bullish Fund (NYSEARCA:UUP)?](https://kalkine.com.au/news/mutual-funds-etfs/can-wednesdays-25-basis-point-fed-move-strengthen-invesco-db-us-dollar-index-bullish-fund-nysearcauup)  
  <sub>Kalkine, 2 hours ago</sub>  
  Key Highlights. Largely anticipated for Wednesday, December 9, 2026, the Fed's 25 basis point step would move the policy band from 3.75% to 4.00% and then...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.91 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 29.73 (+0.6%), 50d 29.28 (+2.1%), 200d 28.27 (+5.8%); 50d above 200d
Momentum: RSI(14) 66.1 | MACD 0.222 vs signal 0.224 (histogram -0.002)
Returns: 1d -0.1% | 5d -0.2% | 1m +3.2% | 3m +6.7%
52-week range: 26.47 - 30.04 (now 96.4% of the way up)
Volatility: ATR(14) 0.11 (0.4% of price) | annualised 20d 4.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Trading--Miscellaneous
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 3.1%
Three-year record: +5.4% a year | beta to the market -13.21
Cost and size: expense ratio 0.75% | net assets 486.07M
What it is made of: Cash 100.0%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 49.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 1 largest holdings, 49.8% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 2.9% of open interest (52,686 contracts)
Change on the week: -1.9% of open interest
Crowding: 62% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.6% (3.09M) over 7d | 1 month: -2.4% (-11.94M) over 32d
Shares outstanding: 16.25M | fund size: 485.91M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 86.93 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 86.33 (+0.7%), 50d 86.79 (+0.2%), 200d 87.71 (-0.9%); 50d below 200d
Momentum: RSI(14) 51.9 | MACD -0.221 vs signal -0.422 (histogram 0.201)
Returns: 1d +0.2% | 5d +0.5% | 1m -3.4% | 3m -2.8%
52-week range: 79.18 - 93.19 (now 55.3% of the way up)
Volatility: ATR(14) 0.99 (1.1% of price) | annualised 20d 16.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Europe Stock
What it holds: P/E 16.72 | P/B 2.27 | P/S 1.51 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: +15.4% a year | beta to the market 0.85
Cost and size: expense ratio 0.06% | net assets 36.32B
What it is made of: Stocks 99.3%, Cash 0.5%, Other 0.2%
Largest holdings: ASML Holding NV 3.9%, Roche Holding AG Ordinary Shares new 2.2%, Shell PLC 2.0%, Novartis AG Registered Shares 1.9%, HSBC Holdings PLC 1.9%
Sector mix: Financial services 23.8%, Industrials 18.9%, Healthcare 13.5%, Technology 8.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.09 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.1% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 4.0% of open interest (517,972 contracts)
Change on the week: +1.9% of open interest
Crowding: 90% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: -3.6% (-1.36B) over 7d | 1 month: -0.3% (-99.61M) over 32d
Shares outstanding: 419.12M | fund size: 36.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.02 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 54.29 (-0.5%), 50d 56.39 (-4.2%), 200d 57.98 (-6.8%); 50d below 200d
Momentum: RSI(14) 45.4 | MACD -0.602 vs signal -0.754 (histogram 0.152)
Returns: 1d +0.3% | 5d -1.9% | 1m -4.6% | 3m -9.9%
52-week range: 50.62 - 61.44 (now 31.4% of the way up)
Volatility: ATR(14) 0.99 (1.8% of price) | annualised 20d 32.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Diversified Emerging Mkts
What it holds: P/E 13.83 | P/B 2.03 | P/S 1.69 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +12.9% a year | beta to the market 0.77
Cost and size: expense ratio 0.06% | net assets 153.36B
What it is made of: Stocks 95.4%, Cash 4.2%, Other 0.4%, Preferred 0.0%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 15.3%, Tencent Holdings Ltd 2.7%, Alibaba Group Holding Ltd Ordinary Shares 2.1%, MediaTek Inc 1.5%, China Construction Bank Corp Class H 1.0%
Sector mix: Technology 32.4%, Financial services 20.5%, Consumer cyclical 9.5%, Industrials 7.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 22.6% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +64.9% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 2.4% of open interest (1,127,153 contracts)
Change on the week: -0.8% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 1.42B | fund size: 76.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF (ARGT) stock price, news, quote and history](https://au.finance.yahoo.com/quote/ARGT/)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  Global X MSCI Argentina ETF (ARGT) · -2.95% · -6.80% · -25.27% · -24.89% · -25.00% · 123.50% · 126.60%. Key events. Baseline.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.96 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 69.52 (+0.6%), 50d 78.10 (-10.4%), 200d 88.75 (-21.2%); 50d below 200d
Momentum: RSI(14) 42.3 | MACD -2.445 vs signal -3.139 (histogram 0.695)
Returns: 1d +1.9% | 5d -0.4% | 1m -7.1% | 3m -27.8%
52-week range: 64.56 - 102.94 (now 14.1% of the way up)
Volatility: ATR(14) 2.03 (2.9% of price) | annualised 20d 36.3%
Volume: 0.25x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.40 | P/B 1.23 | P/S 0.87 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +12.1% a year | beta to the market 0.13
Cost and size: expense ratio 0.59% | net assets 525.06M
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: MercadoLibre Inc 23.6%, YPF SA ADR 8.3%, Vista Energy SAB de CV ADR 6.7%, Grupo Financiero Galicia SA ADR 5.4%, Pampa Energia SA ADR 4.8%
Sector mix: Consumer cyclical 30.6%, Energy 18.9%, Financial services 13.6%, Basic materials 10.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 49.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.51 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +67.1% above the current prices
Holdings read: MELI, YPF, VIST, GGAL, PAM
Recent rating changes among them:
  - MELI: 2026-11-11 UBS: main, Neutral -> Neutral
  - YPF: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - VIST: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - GGAL: 2026-10-13 UBS: main, Neutral -> Neutral
  - PAM: 2026-11-02 JP Morgan: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -12.2% (-74.54M) over 7d | 1 month: -8.5% (-49.53M) over 32d
Shares outstanding: 7.66M | fund size: 535.59M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Winter-Räumfahrzeug kippt auf vereister Straße um](https://www.n-tv.de/mediathek/videos/panorama/Streufahrzeug-in-Thueringen-Raeumfahrzeug-rutscht-auf-Eis-weg-und-kippt-um-id31625579.html)  
  <sub>n-tv.de, 7 hours ago</sub>  
  Schnee und Eis sorgen in Teilen Deutschlands für gefährliche Straßenverhältnisse. In Südthüringen verunglückt ein Streufahrzeug auf spiegelglatter Fahrbahn.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 112.36 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 109.77 (+2.4%), 50d 114.76 (-2.1%), 200d 121.83 (-7.8%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -0.475 vs signal -1.475 (histogram 1.000)
Returns: 1d -1.2% | 5d +0.6% | 1m -1.7% | 3m -8.0%
52-week range: 101.51 - 137.69 (now 30.0% of the way up)
Volatility: ATR(14) 2.66 (2.4% of price) | annualised 20d 36.4%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.72 | P/B 2.31 | P/S 2.31 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +28.0% a year | beta to the market 0.90
Cost and size: expense ratio 0.59% | net assets 773.35M
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Teva Pharmaceutical Industries Ltd 12.5%, Bank Leumi Le-Israel BM 8.8%, Bank Hapoalim BM 7.7%, Elbit Systems Ltd 5.4%, Tower Semiconductor Ltd 4.1%
Sector mix: Financial services 34.0%, Technology 17.4%, Healthcare 13.1%, Industrials 11.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 38.5% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.9% above the current prices
Holdings read: TEVA.TA, LUMI.TA, POLI.TA, ESLT.TA, TSEM.TA
Recent rating changes among them:
  - TEVA.TA: 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - ESLT.TA: 2026-10-05 Jefferies: main, Hold -> Hold
  - TSEM.TA: 2026-11-03 Wedbush: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 2.55M | fund size: 286.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF (EPOL) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EPOL/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  iShares MSCI Poland ETF (EPOL) · -1.78% · -3.55% · 4.72% · 17.38% · 23.42% · 94.95% · 66.01%. Key Events. Baseline. Advanced Chart. Loading chart...
- [Global X MSCI Argentina ETF (ARGT) stock price, news, quote and history](https://au.finance.yahoo.com/quote/ARGT/)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  Find the latest Global X MSCI Argentina ETF (ARGT) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.25 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 41.99 (-1.8%), 50d 43.10 (-4.3%), 200d 41.01 (+0.6%); 50d above 200d
Momentum: RSI(14) 43.4 | MACD -0.533 vs signal -0.580 (histogram 0.047)
Returns: 1d -0.0% | 5d -2.2% | 1m -5.8% | 3m -8.6%
52-week range: 34.25 - 45.76 (now 60.8% of the way up)
Volatility: ATR(14) 0.77 (1.9% of price) | annualised 20d 30.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 11.26 | P/B 1.98 | P/S 1.33 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +29.5% a year | beta to the market 0.89
Cost and size: expense ratio 0.59% | net assets 1.27B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: PKO Bank Polski SA 14.1%, Orlen SA 9.9%, Allegro.EU SA Ordinary Shares 8.1%, Bank Polska Kasa Opieki SA 5.8%, Powszechny Zaklad Ubezpieczen SA 5.0%
Sector mix: Financial services 41.2%, Consumer cyclical 18.4%, Energy 10.4%, Basic materials 7.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 42.8% of the fund by weight
Ratings by weight: buy 63.4% | hold 36.6% | sell 0.0% (mean 2.19 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.3% above the current prices
Holdings read: PKO.WA, PKN.WA, ALE.WA, PEO.WA, PZU.WA
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +20.3% (210.22M) over 7d | 1 month: +28.2% (273.71M) over 32d
Shares outstanding: 30.18M | fund size: 1.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Hong Kong ETF (EWH) stock price, news, quote and history](https://au.finance.yahoo.com/quote/EWH/)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Among SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) and iShares MSCI United Kingdom ETF (NYSEARCA:EWU), Which Top 3 Fund Faces the Toughest Macro Exam This Week?](https://kalkine.ca/by-topic/mutual-funds-etfs/among-spdr-sp-500-etf-trust-nysearcaspy-ishares-msci-australia-etf-nysearcaewa-and-ishares-msci-united-kingdom-etf-nysearcaewu-which-top-3-fund-faces-the-toughest-macro-exam-this-week)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Among SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) and iShares MSCI United Kingdom ETF (NYSEARCA:EWU), Which Top 3 Fund...
- [Avoiding Lag: Real-Time Signals in (EWA) Movement](https://www.google.com/goto?url=CAESuwEBxCJF15KkHKtm1q2Pm6a-QFs1ciqjr3NXOtyDho-m-ENdn6BRl84fi-qrRfD7daQeNOKozxgW-_n09r8rEQjXXNqAy88AcpPwwvIFaNOcJ7-SkDwuRFor1tSsSaVLoZzFCjH1td_Qn2fFd75YRNGtVp4UwsU-m5jsNhFE027mGkxJ6yUmRkCMiUIJe3SFJ-46o4ARlXpmYogAYun1SPtupcRvH6Kz_OIEdspS0QfGuD3TGFJlXAqJ3hWV&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>Stock Traders Daily, 18 hours ago</sub>  
  Price-action only: Ishares Msci Australia Etf (EWA) movements set the tone for institutional models. Avoiding Lag: Real-Time Signals in (EWA) Movement.
- [Which of the Top 3 Equity Funds Faces the Most Important Macro Test This Week: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) or iShares MSCI United Kingdom ETF (NYSEARCA:EWU)?](https://www.google.com/goto?url=CAESoAIBxCJF13E62i7epgUR-o2QMUbs8ljlEKPiltJSDf9fIhwjnI_nxLrpGcju_vJsW-lICjUXex5JK0B8K9c8WnvNPrKgvWeaGBTRB21rH4HrCDyoWvyBQvMmqYJrex7kG9sGG_VlYGyN4eDa_xXelTo9VqPEtmFegZWiV2VfJPHz2dRV5aEcUw2SQ7aWhnygDVz28sdeZC1FWgP5nq6vEk-Am-5WidwTtvFaMMG3tgl3WjMNrjabS5R3YfmNZ8-BED703lMJdIA_QFnqApgfAqLA9w9NywTnHDvrB3-fn51JNGfhcGAPurMmXd6LLBE3ouzP74gBTUZCqnt5aWved-Gq9UMs9PkbqusUdjdlozWfs8z5sv9EIEPjvmHB18CA-e0&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>kalkine.com, 21 hours ago</sub>  
  Which of the Top 3 Equity Funds Faces the Most Important Macro Test This Week: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF...
- [Which of the Top 3 ETFs Holds the Greatest Stake in Wednesday's Fed and Central Bank Calls: iShares MSCI Japan ETF (NYSEARCA:EWJ), SPDR S&P 500 ETF Trust (NYSEARCA:SPY) or Invesco CurrencyShares Canadian Dollar Trust (NYSEARCA:FXC)?](https://www.google.com/goto?url=CAESxQIBxCJF16ropfnw8fHxvQ7IAOjIP7auaqM47Dd_l1ChEqRB_wtEtJCnoSPHyI4sxGV6HC71i5zz8kA3u93jXy9UGqO9y9XPvS6m8iPYVM74k75WJtUt1LjDEqTqFVWAAHjFqZEZqc3-UrIKJW9bB4or97z6D1wzrqhMnuegIz8oMtCxbM2Z7zvVT1XqZiQUdHfFDF7jvy1Ha-vXz0-rxGImD3ZGQPkkzdr3pCXE6QIjGN4zehGbr1g8OBMLNCl2hgXJ7aKsfsybClUbOxIUIzSIMtNCx_-4sPp9-yd3ktg3u9X6OLOWHQRdlwbyFlUPvOxrHqJKa8IO7uUEjD2BjhQpwHWbyxp0dCIpYByYkEbzh74fDN5HbgATeNIO7h3JXpRp9AUUKqKNUL7LGtCNGpaXDMcVWwFvx0EQrE6qnehXjQrPXZH-&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Which of the Top 3 ETFs Holds the Greatest Stake in Wednesday's Fed and Central Bank Calls: iShares MSCI Japan ETF (NYSEARCA:EWJ), SPDR S&P 500 ETF Trust...
- [Inverse Tesla ETFs Including Tradr 2X Short TSLA Daily ETF (NASDAQ:TSLQ) Jump About 21% as Tesla Plunges](https://www.google.com/goto?url=CAESvwEBxCJF15QEVcG_oy_sCuhNtnMW-qObo7hksEMLjzE9xRneSxbBqO3XEKHwO6Iz_UvUgL4Ickdng9n6JzNt391BxJF8SGcwZXQWRL8Wyv-YtKH35L9nmy5JAOTJCxEUdPgnZSDupFFW4azkF0a-8Krarh3XpkyeKA6p2yBh9FS62Bb70Oemh6hsHlXGyAUC5LwiPAuEmnWljBNOXzM7pCaJDELdZshrjwSJqzsNa3AQYCBIRetUHjMWHMLM3VWRJg&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>kalkine.com, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Market Fear Index Climbs 7% to 23.3 Ahead of Fed Week: Implications for SPDR S&P 500 ETF Trust (NYSEARCA:SPY)](https://www.google.com/goto?url=CAES0QEBxCJF15iahbobn2psatMrQI585fEShH6DhPLneYVImZOHFSIbWNDLLrDlVDB25CeuAK5D7hBcalhGn0B_Ub7JKqJL5yLmYbch5RqwokOMptP4XnQfuBYaQ4nxDYUAtnmGjg2QYJoLyIHzVF9lOQVATATWYqaLKUBShfJMduYeXcUSdog01AMhUi5TQqwrKXKbWg0ZrhYw01wnMG-SM-rkQPFbHlxJJR6b81_Tu02SX_SMQDOlVFixAXGixiWoqQn8p6IGMlZlhlasSEuJiH-2UQ&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Tradr 2X Short TSLA Daily ETF (NASDAQ:TSLQ) and Other Inverse Tesla Funds Climb About 21% as Tesla Tumbles](https://www.google.com/goto?url=CAESzQEBxCJF12YJeLymnWt788OfFOO2EyWfHQWoujsru3ymoB5KABDADF3DLvFPwtPbS8DnUYzQ0FDPUIqj5DzduKkxUaqYuLEepQBKEDOfhEJzz5m4tfTPdYoprSJIy7dsboLXQB2ZscU5dWd-btdWTwTd36sQuosQgnSqp2hi7BTs9C-rnh4qbJRcBIaAJDci8r4l8ebGPFyPud2QHtYRgTM5sAoRJiTyaBtFQvIrauUGujtkc08SaDEuefVXG_gmzdXNfQWQuN4gH0EWCM5P&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [After Five Hikes This Year, Why Did the Reserve Bank of Australia Keep Rates at 4.85% (NYSEARCA:EWA)?](https://www.google.com/goto?url=CAESwQEBxCJF1wdGmDJy7pEtCP6aRf8Ej0PRhLAY8tYTnsfg6j5KBuAsoEsEOC2fFJ4xgH_9ACwz5OOPuZGYIZjwMMLX0cRGOjh_f5xrJ1GPoK3BQo1m2MMzNXCo3RRD_bIGEGbjSTjIHuVtW3xkV1RJVpkIMeTysvmVfJ8dVmClkrIHqqdmYc5wEJkfNDMau8j7ZTDk7QoLlI_dlURujD19bC_9edM7U9BvXeQSpLDFW2qtyOwJsEFIBT3CXSHxlsQbiZ8o&gsessionid=TVrT5GmH7LCFnsvIqutQ8b1rf1qbAj6jW8OqqEee-enuGW3NumcdYw)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.44 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 28.19 (+0.9%), 50d 28.65 (-0.7%), 200d 28.93 (-1.7%); 50d below 200d
Momentum: RSI(14) 50.1 | MACD -0.078 vs signal -0.189 (histogram 0.110)
Returns: 1d +0.0% | 5d -1.1% | 1m -4.1% | 3m -2.2%
52-week range: 25.58 - 30.43 (now 59.1% of the way up)
Volatility: ATR(14) 0.36 (1.3% of price) | annualised 20d 18.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 20.12 | P/B 2.82 | P/S 3.29 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: +11.8% a year | beta to the market 0.96
Cost and size: expense ratio 0.50% | net assets 1.22B
What it is made of: Stocks 99.4%, Cash 0.6%
Largest holdings: Commonwealth Bank of Australia 14.0%, BHP Group Ltd 13.9%, Westpac Banking Corp 6.1%, ANZ Group Holdings Ltd 5.8%, National Australia Bank Ltd 5.7%
Sector mix: Financial services 43.6%, Basic materials 23.0%, Consumer cyclical 6.8%, Healthcare 6.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 45.5% of the fund by weight
Ratings by weight: buy 0.0% | hold 55.9% | sell 44.1% (mean 3.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -10.0% above the current prices
Holdings read: CBA.AX, BHP.AX, WBC.AX, ANZ.AX, NAB.AX
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: -4.2% (-53.13M) over 7d | 1 month: +0.3% (3.04M) over 32d
Shares outstanding: 42.85M | fund size: 1.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.99 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 58.11 (+1.5%), 50d 59.29 (-0.5%), 200d 58.72 (+0.5%); 50d above 200d
Momentum: RSI(14) 52.4 | MACD -0.256 vs signal -0.509 (histogram 0.252)
Returns: 1d +0.4% | 5d +0.4% | 1m -3.3% | 3m -2.2%
52-week range: 52.81 - 62.64 (now 62.8% of the way up)
Volatility: ATR(14) 0.83 (1.4% of price) | annualised 20d 20.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.61 | P/B 2.70 | P/S 2.60 | 3y earnings growth n/a
Yield: 1.3%
Three-year record: +21.0% a year | beta to the market 0.71
Cost and size: expense ratio 0.50% | net assets 7.59B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Royal Bank of Canada 8.8%, The Toronto-Dominion Bank 6.4%, Shopify Inc Registered Shs -A- Subord Vtg 5.6%, Bank of Montreal 3.6%, Enbridge Inc 3.6%
Sector mix: Financial services 39.6%, Energy 17.3%, Basic materials 13.7%, Industrials 9.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 28.0% of the fund by weight
Ratings by weight: buy 87.0% | hold 13.0% | sell 0.0% (mean 2.17 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.8% above the current prices
Holdings read: RY, TD, SHOP, BMO.TO, ENB.TO
Recent rating changes among them:
  - RY: 2025-08-29 Argus Research: main, Buy -> Buy
  - TD: 2026-06-01 RBC Capital: main, Outperform -> Outperform
  - SHOP: 2026-11-05 Argus Research: reit, Buy -> Buy
  - BMO.TO: 2026-05-28 RBC Capital: main, Sector Perform -> Sector Perform
  - ENB.TO: 2026-08-03 RBC Capital: main, Outperform -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.0% (-80.29M) over 7d | 1 month: +3.1% (227.17M) over 32d
Shares outstanding: 129.82M | fund size: 7.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.02 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 51.25 (+1.5%), 50d 51.23 (+1.5%), 200d 51.35 (+1.3%); 50d below 200d
Momentum: RSI(14) 55.5 | MACD 0.052 vs signal -0.097 (histogram 0.149)
Returns: 1d -0.1% | 5d +1.3% | 1m -2.8% | 3m +0.9%
52-week range: 46.79 - 54.72 (now 66.0% of the way up)
Volatility: ATR(14) 0.70 (1.3% of price) | annualised 20d 20.4%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.08 | P/B 2.82 | P/S 2.95 | 3y earnings growth n/a
Yield: 3.5%
Three-year record: +15.2% a year | beta to the market 1.10
Cost and size: expense ratio 0.51% | net assets 1.43B
What it is made of: Stocks 99.3%, Cash 0.7%
Largest holdings: Spotify Technology SA 12.5%, Investor AB Class B 9.7%, Volvo AB Class B 6.8%, Atlas Copco AB Class A 6.4%, Assa Abloy AB Class B 5.1%
Sector mix: Industrials 44.2%, Financial services 24.9%, Communication services 15.3%, Technology 6.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 4 largest holdings, 30.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.90 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.1% above the current prices
Holdings read: SPOT, VOLV-B.ST, ATCO-A.ST, ASSA-B.ST
Recent rating changes among them:
  - SPOT: 2026-10-23 Morgan Stanley: main, Overweight -> Overweight
  - ASSA-B.ST: 2015-12-09 Barclays: main, ? -> Equal-Weight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +28.1% (315.66M) over 7d | 1 month: +32.1% (349.44M) over 32d
Shares outstanding: 27.63M | fund size: 1.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Are Thyssenkrupp's 11% Drop and Dürr's Selloff Weighing on European Shares and iShares MSCI Germany ETF (NYSEARCA:EWG)?](https://kalkine.ca/news/general-news/are-thyssenkrupps-11-drop-and-durrs-selloff-weighing-on-european-shares-and-ishares-msci-germany-etf-nysearcaewg)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Are Thyssenkrupp's 11% Drop and Dürr's Selloff Weighing on European Shares and iShares MSCI Germany ETF (NYSEARCA:EWG)?
- [What Might Thyssenkrupp's Slide and Dürr's Setback Mean for European Shares and the iShares MSCI Germany ETF (NYSEARCA:EWG)?](https://kalkine.com.au/news/general-news/what-might-thyssenkrupps-slide-and-durrs-setback-mean-for-european-shares-and-the-ishares-msci-germany-etf-nysearcaewg)  
  <sub>Kalkine, 3 hours ago</sub>  
  What Might Thyssenkrupp's Slide and Dürr's Setback Mean for European Shares and the iShares MSCI Germany ETF (NYSEARCA:EWG)?
- [iShares MSCI Hong Kong ETF (EWH) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXT7gp1jwVdV3ZcXf020Pedie4zArzLDYKkYZtcSsL5phlA8tdg0-YDDwiFJQnFAgAaaBqPBc-3je5mJlYYiCDlESSey0nv5siOf9Vp1Vgc_OcQD7vMmEpp460VffFXg&gsessionid=BIo12emRyewuHjogiTk1FMQFP18kd0Zd3vo-r8fYAGR2oDNKkrEUSg)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Which of the Top 3 Country Funds Hit by Recent Selling Carries the Biggest Exposure Before the Fed? South Korea ETF (NYSEARCA:EWY), Germany ETF or China Large-Cap ETF?](https://www.google.com/goto?url=CAESjAIBxCJF18ICXZklyvfl_iupAu6YcDQUZASpPm_G2tV8KkY_niOhYEwnNMtnUHsw_4ydKcZWWQwtyZ5cPNMuH2qXQiGIN7LVDb2a5U5BZnLF6LaYCqv9F1z3LvYmu4ez88NKLRPmVikLfa9Jq1RyJdXALOVNud1SS7Xq3tvj7A2buy_MW1QxnJZNM7WMxTdQ7-l6-AsUHbl7j5N6ZkXEcX5f0X_GxQOadntxVfmUp-hREEGAdRntKjORt2ErBJOfpABtYxUvKcQeA7hTqoFlZ6UCXaCiCMTeWaFzIK5SzRRgCboBzIVtjjgMcnrqXwLItW7ApgKiASKNctx_yB3JP2lrp8_vtbEmt90tbPB5&gsessionid=BIo12emRyewuHjogiTk1FMQFP18kd0Zd3vo-r8fYAGR2oDNKkrEUSg)  
  <sub>Kalkine, 1 hour ago</sub>  
  Which of the Top 3 Country Funds Hit by Recent Selling Carries the Biggest Exposure Before the Fed? South Korea ETF (NYSEARCA:EWY), Germany ETF or China...
- [Top 3 Country Funds Under Strain Before the Fed: Which Is Most Exposed, South Korea ETF (NYSEARCA:EWY), Germany ETF or China Large-Cap ETF?](https://www.google.com/goto?url=CAES7wEBxCJF1125GmJBSjBcsWGjxDI1YEBPpLRb0M-FUdqeBa2aHtsdJqrKzk8Sc3QYSQoQRnYTGQxnHI_rlfmoAE6y7L6GpMvdinJQT0Se6ZsqppILLMB40klo4W1vUZo9ZzZH_9_aNDYFDJroaJVilR2B-CUa-zooL7Bw8uiAugQSy0-RQ6YcSmHL1nULUos3jA9Uu_C0uQ1BSW-zHIBa5EsqGvBj5F4lz7PRQCgBV2PX5FC3gtmCawoZgHyF409sUB_EuaN5kT2n4m0lMLclMIkz8faDJNODKZndL5Jt6AEBls50xTavJRyUMq7PUDmOSA&gsessionid=BIo12emRyewuHjogiTk1FMQFP18kd0Zd3vo-r8fYAGR2oDNKkrEUSg)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Top 3 Country Funds Under Strain Before the Fed: Which Is Most Exposed, South Korea ETF (NYSEARCA:EWY), Germany ETF or China Large-Cap ETF?
- [Can US Equities Keep Their Rebound Going After the Nasdaq Rose 0.84%, and What Could It Signal for SPDR S&P 500 ETF Trust (NYSEARCA:SPY)?](https://www.google.com/goto?url=CAES4wEBxCJF14Ard8uhEsk_0-MnzMVPZSvquCCiU95HeZc_dH_ovGkodNtNNIj2EvAT3k99MtJf8SdU3gi4xTGoHgOWxaLSFH0rL2KlDLdu6rZ-UgN4uZATWAMM1yhelFbbQkxmGZXRKOzOIkCHVsXyRY-rYAG9XW7-9MY73S0qjjEWwgMYg92SAnSrfT2-7OQFOZR2CvAi3fhfFKR_COPO7JBfYrp7Em0q-qk-EmkPJjSNxeXdvGvOJvt2V_CK8cwxh1tqiB3XsaTn7W8WpmvB09XtowCj7fUUwO7EpQ-Jr6kCHMJyHA&gsessionid=BIo12emRyewuHjogiTk1FMQFP18kd0Zd3vo-r8fYAGR2oDNKkrEUSg)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Can US Equities Keep Their Rebound Going After the Nasdaq Rose 0.84%, and What Could It Signal for SPDR S&P 500 ETF Trust (NYSEARCA:SPY)?
- [Could Asia's Pullback Before the Fed Weigh on Kospi and Taiwan Stocks and iShares MSCI South Korea ETF (NYSEARCA:EWY)?](https://www.google.com/goto?url=CAES0wEBxCJF18mo3AQH1abfUfo6MiK-dFhiz34FE44IuL2g79aZQyztsDRuPk2Chkb30FfRgflhm5i_t39qSxHD595BEsNP8RdlI0qwjOBDp2rq5ZA7snvuPstuf5nGJJZjG4Lbn6aWdzbjgz2x_GAp32tMt0ZOS_Kyhas4-R2qT6VSyxK3mjplW4tvVdooVmUKrKxQnlpPy6kwLXXTGqmpuED3Zp18LRZx8Im-s3Xp7bzWWRrYQZQFZ4mAHHbY037beQt8__EW_hFAFoZWKlbm06bDqkua&gsessionid=BIo12emRyewuHjogiTk1FMQFP18kd0Zd3vo-r8fYAGR2oDNKkrEUSg)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Could Asia's Pullback Before the Fed Weigh on Kospi and Taiwan Stocks and iShares MSCI South Korea ETF (NYSEARCA:EWY)?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.10 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 40.95 (+0.4%), 50d 41.34 (-0.6%), 200d 41.93 (-2.0%); 50d below 200d
Momentum: RSI(14) 50.4 | MACD -0.278 vs signal -0.360 (histogram 0.083)
Returns: 1d +0.6% | 5d +1.4% | 1m -4.4% | 3m -3.6%
52-week range: 38.08 - 44.59 (now 46.3% of the way up)
Volatility: ATR(14) 0.54 (1.3% of price) | annualised 20d 18.2%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 17.99 | P/B 1.86 | P/S 1.22 | 3y earnings growth n/a
Yield: 2.1%
Three-year record: +14.5% a year | beta to the market 0.90
Cost and size: expense ratio 0.49% | net assets 2.10B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: SAP SE 11.5%, Siemens AG 11.0%, Allianz SE 10.5%, Siemens Energy AG Ordinary Shares 5.6%, Deutsche Telekom AG 5.2%
Sector mix: Industrials 26.2%, Financial services 24.5%, Technology 15.2%, Healthcare 8.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 43.8% of the fund by weight
Ratings by weight: buy 72.5% | hold 27.5% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.8% above the current prices
Holdings read: SAP.DE, SIE.DE, ALV.DE, ENR.DE, DTE.DE
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 79.50M | fund size: 3.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.58 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 56.12 (+0.8%), 50d 56.46 (+0.2%), 200d 58.22 (-2.8%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD -0.270 vs signal -0.400 (histogram 0.130)
Returns: 1d +0.8% | 5d +0.4% | 1m -4.5% | 3m -7.3%
52-week range: 50.70 - 63.35 (now 46.4% of the way up)
Volatility: ATR(14) 0.85 (1.5% of price) | annualised 20d 20.1%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.37 | P/B 1.71 | P/S 1.43 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +23.2% a year | beta to the market 0.89
Cost and size: expense ratio 0.50% | net assets 1.04B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: UniCredit SpA 19.6%, Intesa Sanpaolo 13.4%, Enel SpA 12.2%, Generali 4.5%, Eni SpA 4.4%
Sector mix: Financial services 53.2%, Utilities 18.7%, Industrials 12.0%, Consumer cyclical 7.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 54.1% of the fund by weight
Ratings by weight: buy 91.6% | hold 8.4% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.0% above the current prices
Holdings read: UCG.MI, ISP.MI, ENEL.MI, G.MI, ENI.MI
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -13.9% (-169.25M) over 7d | 1 month: -11.0% (-129.76M) over 32d
Shares outstanding: 18.54M | fund size: 1.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Which of the Top 3 ETFs Holds the Greatest Stake in Wednesday's Fed and Central Bank Calls: iShares MSCI Japan ETF (NYSEARCA:EWJ), SPDR S&P 500 ETF Trust (NYSEARCA:SPY) or Invesco CurrencyShares Canadian Dollar Trust (NYSEARCA:FXC)?](https://kalkine.ca/by-topic/mutual-funds-etfs/which-of-the-top-3-etfs-holds-the-greatest-stake-in-wednesdays-fed-and-central-bank-calls-ishares-msci-japan-etf-nysearcaewj-spdr-sp-500-etf-trust-nysearcaspy-or-invesco-currencyshares-canadian-dollar-trust-nysearcafxc)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Which of the Top 3 ETFs Holds the Greatest Stake in Wednesday's Fed and Central Bank Calls: iShares MSCI Japan ETF (NYSEARCA:EWJ), SPDR S&P 500 ETF Trust...
- [Which of the Top 3 ETFs Is Most Exposed to Fed Day and Wednesday's Wave of Central Bank Decisions: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), Invesco CurrencyShares Canadian Dollar Trust (NYSEARCA:FXC) or iShares MSCI Japan ETF (NYSEAR](https://kalkine.com/news/etfs/which-of-the-top-3-etfs-is-most-exposed-to-fed-day-and-wednesdays-wave-of-central-bank-decisions-spdr-sp-500-etf-trust-nysearcaspy-invesco-currencyshares-canadian-dollar-trust-nysearcafxc-or-ishares-msci-japan-etf-nysearcaewj)  
  <sub>kalkine.com, 21 hours ago</sub>  
  Which of the Top 3 ETFs Is Most Exposed to Fed Day and Wednesday's Wave of Central Bank Decisions: SPDR S&P 500 ETF Trust (NYSEARCA:SPY),...
- [Japan's Third Quarter Revision and a Steady 30-Year JGB Sale Buoy Regional Debt: Implications for iShares MSCI Japan ETF (NYSEARCA:EWJ)](https://www.google.com/goto?url=CAES5AEBxCJF13mKmEtRnd-WW2avNFBEyhBYXPfjTWxjo4m_u1_8mm-OpiQfOsHScsFEYS8-2ToNlkN4iq1IYz3BwbF_xSRoVbGkdq50t-q_LHz3HPHq5XRNKGigG818oXoDQaTSdFeB-cIhLmFLTp0FE5c4Ma9X5RPxWOTRHof0VN-qSt0X-2o_UDKFTK_IMyI2iLvvXCqo8B_viznmsGjdHUP4UVeVyY5XapO9DJTgictBRCqvOPdCaqpJdhJGiOdE_aLhihy0utDr4GAwU_zwd_4d1s8tVZiQeL4F1z-8vKjFDFQco1c&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Japan's Third Quarter Revision and a Steady 30-Year JGB Sale Buoy Regional Debt: Implications for iShares MSCI Japan ETF (NYSEARCA:EWJ)
- [Which of the Top 3 Equity Funds Faces the Most Important Macro Test This Week: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) or iShares MSCI United Kingdom ETF (NYSEARCA:EWU)?](https://www.google.com/goto?url=CAESnwIBxCJF1-omLsN2Mev2CzgDOUEndVy_xFCdZtGk_o8jAlD7b7fJaMMe6D4hNBD4WwHxN33oxDIInPOD5hohevYpbt65mcYS4j450rPuAJo7wOItRnwweCeN22SVft5zZO_fYy-B3UtC8y27i60vkD36Kgh9Z1PlzoOlyOSftw07HoE50mtyO-rWQSDqlD93hwjjVfbigS94xdPBNJEuPCtVhZx_YWjhxPjeTvhki2_qDhAriwq86T6aclUs7nEQJDg1IrfEAqhoFTJDAgfTdqqLJXQi2v2j7BIzxTVJDXohCGKFI2liW4xWfhakEobhfPwN0r74OOWCRNQUKHJNtvILKRI_E4u5GTJFSUgJgDq2yzcskLdl4ZZg28ILh-5ngA&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.com, 21 hours ago</sub>  
  Which of the Top 3 Equity Funds Faces the Most Important Macro Test This Week: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF...
- [Central Bank Week Showdown: Which of Four Funds, iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT), Invesco CurrencyShares Japanese Yen Trust (NYSEARCA:FXY), SPDR Gold Shares (NYSEARCA:GLD) and SPDR EURO STOXX 50 ETF (NYSEAR](https://www.google.com/goto?url=CAESzgIBxCJF17O_guwniev-DniJjEKuEvKM-F8U1u1_4LVsfseq0djD4H8I1vOTiYEytDi0EkLiZ0-cIFH_Bu0jVUco6xJy2-x7k0ph6L55CJxcnjCsuZ01UqJ7v0xQzaXW6W2U3DDVGAkmP0Y9jB0P1nBu0-o7rg56jd5IvlLWIhU5amZ3R3Pz9qTl0nH8eLImSnGgm_-KYr_Q_ntOsYh7jfouWMdHnRKLPlEAjRv-pihUzs6DL9q0ZbERlr-oqPRw8AfD8pxXf8BvxxUfvJqJD7vRv4UWr9QrecSsS9bJgtZi1ajZtWKhrQ8OCcdOcfcEYejXaxBjrJIPYMa8LE_Dosvzi9dtURyod4vPnIoZ_CelEHdoOfBySHyDHFBOGSZHS_ktp4yizsY087N_XAHSrWXqrniwcNW48JRfEZ0Km2E-_XAzlq9n6ald0BnI0GIn&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Central Bank Week Showdown: Which of Four Funds, iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT), Invesco CurrencyShares Japanese Yen Trust (NYSEARCA:FXY),...
- [Inverse Tesla ETFs Including Tradr 2X Short TSLA Daily ETF (NASDAQ:TSLQ) Jump About 21% as Tesla Plunges](https://www.google.com/goto?url=CAESvgEBxCJF14O3IBEpY4p0U5kTSjdAsIsv9P1YI3nrVeTHCoE9uCkEvP4C2kfiNI4zuRYlHui37lK1gKV001_jUp-z9C_8NBQt8JsMxtfAzFYl838XFmwt4TMmGqnGZbf8Urmr5t32OTKciPurtwc7gbzMa3zu1Hb-8I6t0F9eQSMc_mQiAU37m6hltVs8VfD70BNEeM32hkuJ5LDXUTeyXuHtIuJnF-TeSttDAU79B4R50hK-tv4CEXw0a_4xTY-m&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.com, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [After the November Slump, Which Fund Among SPDR EURO STOXX 50 ETF (NYSEARCA:FEZ), iShares China Large-Cap ETF (NYSEARCA:FXI) and Invesco QQQ Trust (NASDAQ:QQQ) Stands Strongest?](https://www.google.com/goto?url=CAESjwIBxCJF1zdHhPIeZZObdlr5FSZfamQqqWwRQooawjkcXcvNBn-FgMuF4Fl486y5v-_TT2vemEMDDv_bWqU-K9X9fsA6sF-W-vKkfRfqjtF6CXhsjG5lq4M6KLU_z4WCbDcl5B4SdUCSQvVFeGq_QCq3YbLIkUU7I7bkGXX8V6FOjueQG1jAO9BKKEzp9RqwQNIkDQfwTFilVhkn4ScuWEMSqXZtQbcYAoi9geRnJOqiJ3prJlgfqlJM7tPNm9yhquYohpjfEtKieTCI7D13BokQQtMBmCkszenAdp1GBZMNPZv0O6Emv9j6Uoyx5-0L4A8g4FIgLe1pTI5xn2IkZ_WAjDGblPF-s_1gH9zNporQ&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  After the November Slump, Which Fund Among SPDR EURO STOXX 50 ETF (NYSEARCA:FEZ), iShares China Large-Cap ETF (NYSEARCA:FXI) and Invesco QQQ Trust...
- [Among SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) and iShares MSCI United Kingdom ETF (NYSEARCA:EWU), Which Top 3 Fund Faces the Toughest Macro Exam This Week?](https://www.google.com/goto?url=CAESoQIBxCJF109xlG9poyMk-wTs6rRkHen88T9z3aIDiX8o1GxqW0skLBz43_23-qnmiz7tpK-nCCTPiBP4hXnD_E-W4uqHbSjiYt3Q7IFRU_0FVDwYFDeCRDfcumOI6ktk8X6nT37wwihGapNKsqpykAl5yE7aDYKWRGror_mTLGE8F7H-H_XcKm13Mp_gGHd7ZxTvATrwsBOR4_4awXnlMTThch1xiGWHPwsjhonaLVbWj3kYjS2b1dUMRsooZJVxENX-DMrvgHffVpLCELwcLSudbPkiFaMGe4Z-5R9iLMtblqutet5bLVA0SQzhbcCPJ20vNYVa-YrjaUgsbW39uiqGClCgX04hW3pZGL3S0sQYGXvzYgeeadDFnTD_I96wFJO7&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Among SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) and iShares MSCI United Kingdom ETF (NYSEARCA:EWU), Which Top 3 Fund...
- [Among the Top 3 Index and Bond Funds, Which Faces the Greatest Exposure Ahead of the Fed Decision: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ) or iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT)?](https://www.google.com/goto?url=CAEStwIBxCJF10fNEWy8_n-8SyhZ_JDqJ4xb8k4o1maHph6F1CVoFI8PxSPWQ05BLuHSCLK6mr23c0fscrsgGIPpH0b_qQchNJqS632Q3IOQU9bj5xx3UpBsu3r96zIoOpx8b7-WqJv4C2xsCZsYZRNuuSzd4scZ8Vw5RAdIzD-s8v0OMwJE2skuQ-ovS1qWiRBNI8MVp9qEo4g0tCZEgE9Z-RWsuPaj7wEJ5Jj06LzYLOHK7FczPhArK3v_NDYVCO5_20AuCU9KYbQf4nfIqFKKXNlTgGpC4pyVUevwwA8xZbsUrstzz6ss4KRINnczVh22uv12cmMgH5coXA-JKttO1zebufJW9W3oemHLK8lzgmWSgpAiwITiHh7UIIU0rgtPc4HNUaRF-btbrApqjJgPbKlk1uV1XLty5w&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Among the Top 3 Index and Bond Funds, Which Faces the Greatest Exposure Ahead of the Fed Decision: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), Invesco QQQ Trust...
- [Market Fear Index Climbs 7% to 23.3 Ahead of Fed Week: Implications for SPDR S&P 500 ETF Trust (NYSEARCA:SPY)](https://www.google.com/goto?url=CAES0AEBxCJF14vFtL2BiY2ITuWg7BizG12ZalJ8JYGn_KpqqEeSXaQ0cofjcVsx1VhEOx_nSGplm1kdNeUNUVF_lKH3sv3JBRL7mokpcbBg4hSQ5-Ea7mSpWsbBB0lCWqjCG4niog8cMvEVhzqQr39eioNlkGsHs9tSqjSA888BedKFxep0eUPjorIRlkuF3dIf-ILDVOGqq8FKyrM_vgkMZ-I2QkwgRxtFCXzdb9Wa3-HcP_hymlv8ONDyVFsKeQzgcrImDrJEZvVv9LM4ltms8ozt&gsessionid=x6bt0I1gv_tbf5tjPPH_qYxJVzwmLfEM1oikfCQ9dXL1fis68IFOZg)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.94 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 89.30 (+0.7%), 50d 92.75 (-3.0%), 200d 91.98 (-2.2%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD -0.564 vs signal -0.981 (histogram 0.417)
Returns: 1d +0.3% | 5d -1.4% | 1m -1.7% | 3m -6.7%
52-week range: 79.74 - 99.32 (now 52.1% of the way up)
Volatility: ATR(14) 1.53 (1.7% of price) | annualised 20d 27.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Japan Stock
What it holds: P/E 16.89 | P/B 1.87 | P/S 1.48 | 3y earnings growth n/a
Yield: 4.0%
Three-year record: +15.7% a year | beta to the market 0.88
Cost and size: expense ratio 0.49% | net assets 23.28B
What it is made of: Stocks 99.1%, Cash 0.9%
Largest holdings: Mitsubishi UFJ Financial Group Inc 4.4%, Toyota Motor Corp 4.1%, Sony Group Corp 3.3%, Hitachi Ltd 3.1%, Recruit Holdings Co Ltd 2.9%
Sector mix: Industrials 22.5%, Financial services 19.4%, Technology 19.4%, Consumer cyclical 13.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 17.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.63 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.5% above the current prices
Holdings read: 8306.T, 7203.T, 6758.T, 6501.T, 6098.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 4.9% of open interest (26,293 contracts)
Change on the week: -0.2% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.3% (73.20M) over 7d | 1 month: -1.6% (-376.84M) over 32d
Shares outstanding: 260.41M | fund size: 23.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Which ETFs Give You Nestlé After Its $80 Million Hack?](https://simplywall.st/etfs/us/nysearca-kxi/news/which-etfs-give-you-nestl-after-its-80-million-hack)  
  <sub>2 hours ago</sub>  
  If you like Nestlé for its brands and global reach, owning it directly means your results depend heavily on what happens to that single business..
- [Why Nestlé Fans May Prefer ETFs After The Hack Scare](https://finance.yahoo.com/markets/stocks/articles/why-nestl-fans-may-prefer-121349860.html)  
  <sub>3 hours ago</sub>  
  Owning Nestlé directly means your money moves with its specific problems. Simply Wall St highlights ongoing pressure on profits from higher ingredient costs....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 63.56 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 63.71 (-0.2%), 50d 62.85 (+1.1%), 200d 62.00 (+2.5%); 50d above 200d
Momentum: RSI(14) 49.8 | MACD 0.053 vs signal 0.118 (histogram -0.065)
Returns: 1d -0.1% | 5d -0.6% | 1m -3.3% | 3m +5.4%
52-week range: 56.31 - 66.56 (now 70.7% of the way up)
Volatility: ATR(14) 0.69 (1.1% of price) | annualised 20d 13.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 26.89 | P/B 4.56 | P/S 2.95 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +14.0% a year | beta to the market 0.79
Cost and size: expense ratio 0.50% | net assets 3.13B
What it is made of: Stocks 99.1%, Cash 0.9%
Largest holdings: Roche Holding AG Ordinary Shares new 14.9%, Novartis AG Registered Shares 12.1%, Nestle SA 11.6%, UBS Group AG Registered Shares 5.5%, Zurich Insurance Group AG 4.5%
Sector mix: Healthcare 39.5%, Financial services 18.6%, Consumer defensive 13.7%, Industrials 11.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 48.7% of the fund by weight
Ratings by weight: buy 65.9% | hold 34.1% | sell 0.0% (mean 2.49 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +1.4% above the current prices
Holdings read: ROP.SW, NOVN.SW, NESN.SW, UBSG.SW, ZURN.SW
Recent rating changes among them:
  - UBSG.SW: 2026-04-20 Barclays: up, Underweight -> Equal-Weight
  - ZURN.SW: 2016-09-20 Bankhaus Lampe: down, Hold -> Sell
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 28.62M | fund size: 1.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.00 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 61.72 (-1.2%), 50d 63.97 (-4.6%), 200d 65.06 (-6.2%); 50d below 200d
Momentum: RSI(14) 42.8 | MACD -0.856 vs signal -1.038 (histogram 0.181)
Returns: 1d -1.0% | 5d -0.3% | 1m -7.2% | 3m -9.7%
52-week range: 55.33 - 71.61 (now 34.8% of the way up)
Volatility: ATR(14) 1.00 (1.6% of price) | annualised 20d 27.6%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 17.65 | P/B 2.45 | P/S 1.75 | 3y earnings growth n/a
Yield: 4.7%
Three-year record: +16.3% a year | beta to the market 1.11
Cost and size: expense ratio 0.50% | net assets 692.91M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ASML Holding NV 22.0%, ING Groep NV 8.3%, Prosus NV Ordinary Shares - Class N 4.3%, Koninklijke Ahold Delhaize NV 3.7%, ASM International NV 3.4%
Sector mix: Technology 30.2%, Financial services 21.4%, Consumer defensive 12.6%, Industrials 11.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 41.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.63 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +57.1% above the current prices
Holdings read: ASML.AS, INGA.AS, PRX.AS, AD.AS, ASM.AS
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 5.55M | fund size: 338.55M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.56 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 57.62 (-0.1%), 50d 57.87 (-0.5%), 200d 58.20 (-1.1%); 50d below 200d
Momentum: RSI(14) 49.2 | MACD -0.243 vs signal -0.323 (histogram 0.081)
Returns: 1d +0.1% | 5d -0.4% | 1m -4.4% | 3m -6.3%
52-week range: 51.63 - 63.23 (now 51.1% of the way up)
Volatility: ATR(14) 0.84 (1.5% of price) | annualised 20d 18.2%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.16 | P/B 2.12 | P/S 1.62 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: +27.6% a year | beta to the market 0.80
Cost and size: expense ratio 0.50% | net assets 2.05B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Banco Santander SA 16.9%, Iberdrola SA 15.5%, Banco Bilbao Vizcaya Argentaria SA 12.8%, Amadeus IT Group SA 4.6%, Ferrovial NV 4.5%
Sector mix: Financial services 41.1%, Utilities 23.8%, Industrials 14.7%, Technology 6.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 54.3% of the fund by weight
Ratings by weight: buy 39.7% | hold 60.3% | sell 0.0% (mean 2.32 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.2% above the current prices
Holdings read: SAN.MC, IBE.MC, BBVA.MC, AMS.MC, FER
Recent rating changes among them:
  - SAN.MC: 2023-11-08 JP Morgan: main, Neutral -> Neutral
  - FER: 2026-11-04 Citigroup: up, Neutral -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 37.35M | fund size: 2.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Taiwan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196d2c6fc04ea4849e6998de617595&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-taiwan-etf-us46434g7723&c=16339008689548415216&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares MSCI Taiwan ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 87.04 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 89.12 (-2.3%), 50d 99.62 (-12.6%), 200d 96.04 (-9.4%); 50d above 200d
Momentum: RSI(14) 44.5 | MACD -3.006 vs signal -3.578 (histogram 0.572)
Returns: 1d +1.2% | 5d -4.6% | 1m -9.0% | 3m -20.1%
52-week range: 60.03 - 118.00 (now 46.6% of the way up)
Volatility: ATR(14) 4.50 (5.2% of price) | annualised 20d 96.5%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Greater China Region
What it holds: P/E 21.61 | P/B 3.56 | P/S 2.02 | 3y earnings growth n/a
Yield: 1.1%
Three-year record: +28.6% a year | beta to the market 1.42
Cost and size: expense ratio 0.59% | net assets 8.70B
What it is made of: Stocks 99.3%, Cash 0.7%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 23.0%, MediaTek Inc 6.9%, Hon Hai Precision Industry Co Ltd 3.5%, Delta Electronics Inc 2.9%, ASE Technology Holding Co Ltd 2.8%
Sector mix: Technology 74.0%, Financial services 15.3%, Industrials 3.0%, Consumer cyclical 2.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 39.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.33 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +66.2% above the current prices
Holdings read: 2330.TW, 2454.TW, 2317.TW, 2308.TW, 3711.TW
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -15.6% (-1.63B) over 7d | 1 month: -19.9% (-2.20B) over 32d
Shares outstanding: 101.62M | fund size: 8.85B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Among SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) and iShares MSCI United Kingdom ETF (NYSEARCA:EWU), Which Top 3 Fund Faces the Toughest Macro Exam This Week?](https://kalkine.ca/by-topic/mutual-funds-etfs/among-spdr-sp-500-etf-trust-nysearcaspy-ishares-msci-australia-etf-nysearcaewa-and-ishares-msci-united-kingdom-etf-nysearcaewu-which-top-3-fund-faces-the-toughest-macro-exam-this-week)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Among SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) and iShares MSCI United Kingdom ETF (NYSEARCA:EWU), Which Top 3 Fund...
- [Which of the Top 3 Equity Funds Faces the Most Important Macro Test This Week: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF (NYSEARCA:EWA) or iShares MSCI United Kingdom ETF (NYSEARCA:EWU)?](https://kalkine.com/news/etfs/which-of-the-top-3-equity-funds-faces-the-most-important-macro-test-this-week-spdr-sp-500-etf-trust-nysearcaspy-ishares-msci-australia-etf-nysearcaewa-or-ishares-msci-united-kingdom-etf-nysearcaewu)  
  <sub>kalkine.com, 21 hours ago</sub>  
  Which of the Top 3 Equity Funds Faces the Most Important Macro Test This Week: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares MSCI Australia ETF...
- [Central Bank Week Showdown: Which of Four Funds, iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT), Invesco CurrencyShares Japanese Yen Trust (NYSEARCA:FXY), SPDR Gold Shares (NYSEARCA:GLD) and SPDR EURO STOXX 50 ETF (NYSEAR](https://www.google.com/goto?url=CAESzwIBxCJF1ykFDiXxMudNKBKvv1lF4WNIU53X91RqSjlIl_pfakGvWZGUoLQ8Vvfh1uhpn3PlNHzHZmAKzRsXM0dU4h75Bu8X7LFPjio8P1fSfWeVfMXsulxnLw9x29t31v_VV6h7j_NdyxlkOsX1taYyD9aJgVL49DNmKp57Bx5s1KP4Kg5HNAkBrANooo-boFp8agrR_-kyK2BeAvUPAOA7_gluXHDJ9A2pnAbtypVIpg5H6sS_Zd2XzF6VnxVdFlGq0qGq-mSI09YuSG6suNNapdDBMMTNavb8vnVP5UeC2aDPSEaZpDbnKMwi0Jz5p75RS6jEWAP6UlezHzdaJkEfHlmPrvX7UnnoL-BkpdxZvH_ac16P4W9BDnNN7DRZ7fkqxy8xDhNn9-zYT4OqYGHXXvN812IN0n40Jb9Ip-L500_08M2PEtfVRSgni7vq4g&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Central Bank Week Showdown: Which of Four Funds, iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT), Invesco CurrencyShares Japanese Yen Trust (NYSEARCA:FXY),...
- [Inverse Tesla ETFs Including Tradr 2X Short TSLA Daily ETF (NASDAQ:TSLQ) Jump About 21% as Tesla Plunges](https://www.google.com/goto?url=CAESvwEBxCJF1wpxYISKBhBxxMcdwdXAtKe20Zimxvos-XyDY1bEoE39uEaPKWDHdOCEyhni5WA97Qw9XWcAgCCNeT5w3clcOSDQGe7E-RBmLr7Or_0NulMLq7KQlFAKCaMUhbgyuGMYYgbFG_nwoSKIFrfsbFcPUEm0DLT90MVa1yYOEwElosMBghIVJugV_i8WkzaKYuctgAfXb4tWBMrAJsl0EBNM5jz2k6t8wuk0Z90KxxguLj0XJOPyvzL74SZNaA&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.com, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Which of the Top 3 ETFs Holds the Greatest Stake in Wednesday's Fed and Central Bank Calls: iShares MSCI Japan ETF (NYSEARCA:EWJ), SPDR S&P 500 ETF Trust (NYSEARCA:SPY) or Invesco CurrencyShares Canadian Dollar Trust (NYSEARCA:FXC)?](https://www.google.com/goto?url=CAESxQIBxCJF16RqKvnXjgeFbHGlaYnidAhb4juKr39ymh1W26U1cLySXbK2rfXLoT_Gj54pg9oz9SKQI4h2Z1aVpfhGuFUvzGquB-M4K8Byf8xdfci8Shtjf4JCQ9Har9p8N7D54Bsxz0I9oEia0gOj603vgADAYiA3mNjV7Gt6tCBTGtaMHTRrRtKGKq7dNbgj_udhKeKCd0_Ty-iaNH_Vw8icejj5uQs-b-5D2uo1xbNgg06vdj3KoSVb_5OcGeVh7E0DUTVvsvtRhUfUA8tqlg8FYY7ruhavOpYv_WZH1JumZ3qwqO6zc7v95dkfub3H284up21gJ3tBhxYWCsrEH5S0wwlddHuWghcD-b-xVkEWU5Udd6dsLjq6YaZdOAQPAuk1YWux7Gt32f9WFat2LL3lM87Hc1igzpFNs-dabcAelI_UDdOI&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Which of the Top 3 ETFs Holds the Greatest Stake in Wednesday's Fed and Central Bank Calls: iShares MSCI Japan ETF (NYSEARCA:EWJ), SPDR S&P 500 ETF Trust...
- [Market Fear Index Climbs 7% to 23.3 Ahead of Fed Week: Implications for SPDR S&P 500 ETF Trust (NYSEARCA:SPY)](https://www.google.com/goto?url=CAES0QEBxCJF13SwqeYUBfiEdvRbyTDhLBhXNrwZS2eG9xWMAxgHEwPn1DaiC2IgeYHOvBIlHZio8_yEJl7fIiXAJXnrXMekGLm-4BR-WTdOCRsrHGnL22qJphYH4oxB7wSfgM6zP3GJe3ptg0A2i8dk_1_YNSUqmtLwdlI1IOAMPC3Bx7Cc0pMh3rss06QkwaazBbKVy5gZlKq5A9Jclx7OIP495xgsFUNH1v4eY_z52NzYaR14u5lDT01-g8kcKd-3Y2dnHPB5WTJHWyOi1PtZvovFzw&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Tradr 2X Short TSLA Daily ETF (NASDAQ:TSLQ) and Other Inverse Tesla Funds Climb About 21% as Tesla Tumbles](https://www.google.com/goto?url=CAESzQEBxCJF189d8fk6MUZv8jboqRtEtS5VaXBTRHRHw2ltO9n2XZVfZ8XeROZgCngWVfKwW_4s3IW6HrovniaJzOQIM3FmvbVbFkbthvlzLN5IueJiMhdb10brMxDGh4Cq_KGOVYyG02CBsRzSCGnGItmabk6XIxghPvGRa1G0FWQyDycOexWMu3C6Dr8vB4vLqYW733q3QQqL8_94TCh2BV7H6ahIcU7p8ElSU_tC0YTCnrIAEBtwKI6VZq4oyZp04wRLGtLV-aZGddV6BnwU&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Does History Suggest for Invesco QQQ Trust (NASDAQ:QQQ) After the Nasdaq Posted Its Roughest November Since 2008?](https://www.google.com/goto?url=CAES3QEBxCJF117EUzG1ReZ1zJMrVJGwF_bHLljnDKMqTOULvC5fwop9Q_xlu41jl811j8cHP0NC9mcFko4kA-3pz2aej-cNFUz-8b_35JRH82MuMc0i-Sw3Hx39hF25NicChc3YZX4DpA-4swlQLd-FeeNPcPWf49Jik7rgVVMKriek81-ZhQRKoKb_sdj0PsJpc5rmmUMn-xzyvprbCB6mfbQxwEdMxy8IdP3xfEevnHaNtVyxHssAcvlF7cfD2vEADXKBp9Hhb0NKTDWaIbjNhO8cHzYcAuOo4MPI0z8KMQ&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Where Did the FTSE 100 (NYSEARCA:EWU) Land at a Record 10,976.93 as Continental Stocks Declined?](https://www.google.com/goto?url=CAESuwEBxCJF1yTkVfdzSdBvj5tVTiV3abNkqi8NmqHH5HhRdiMe7Mz1147lh9_nx_oe9_v_l64vnJ0kxk70Pqg4kK4SnR5rXEbIwQaQb4Al4LmDW6pT1yktyZLjcH6C-NS0cgq_iMWHx-0s2a4QKzAayfjh8QjZLUIrN8eYzRKhGbnNdCsqIkREeVH2TuAdJ2gDY889JCBYRyO4sIlXViTApeXn5c8C8WDfy3JE0ax-r3BxVfDgEr-vQvxyKByR&gsessionid=sj0hMIRMKOxxrqtQQL5vmShNO9x-HUGkqPv3K_EMJfLegDZs7rcFvA)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.92 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 46.91 (+2.2%), 50d 47.11 (+1.7%), 200d 47.05 (+1.8%); 50d above 200d
Momentum: RSI(14) 57.9 | MACD 0.122 vs signal -0.077 (histogram 0.199)
Returns: 1d +0.2% | 5d +0.9% | 1m -0.8% | 3m +0.8%
52-week range: 42.73 - 49.39 (now 77.9% of the way up)
Volatility: ATR(14) 0.57 (1.2% of price) | annualised 20d 16.3%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 12.97 | P/B 2.27 | P/S 1.45 | 3y earnings growth n/a
Yield: 3.2%
Three-year record: +18.2% a year | beta to the market 0.68
Cost and size: expense ratio 0.50% | net assets 3.60B
What it is made of: Stocks 98.2%, Other 1.1%, Cash 0.6%
Largest holdings: HSBC Holdings PLC 9.2%, Shell PLC 9.0%, AstraZeneca PLC 8.9%, Rolls-Royce Holdings PLC 4.7%, Unilever PLC 4.6%
Sector mix: Financial services 23.3%, Consumer defensive 15.5%, Healthcare 14.2%, Industrials 13.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 36.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.05 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.2% above the current prices
Holdings read: HSBA.L, SHEL.L, AZN.L, RR.L, ULVR.L
Recent rating changes among them:
  - AZN.L: 2026-08-24 CICC: init, ? -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -5.6% (-215.90M) over 7d | 1 month: -3.1% (-115.26M) over 32d
Shares outstanding: 75.67M | fund size: 3.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.40 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 73.94 (-2.1%), 50d 74.08 (-2.3%), 200d 75.68 (-4.3%); 50d below 200d
Momentum: RSI(14) 41.8 | MACD -0.712 vs signal -0.530 (histogram -0.182)
Returns: 1d +0.6% | 5d -2.5% | 1m -6.7% | 3m -3.8%
52-week range: 67.45 - 81.23 (now 35.9% of the way up)
Volatility: ATR(14) 1.37 (1.9% of price) | annualised 20d 20.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 12.78 | P/B 2.06 | P/S 1.63 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +8.1% a year | beta to the market 0.86
Cost and size: expense ratio 0.50% | net assets 1.52B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Grupo Mexico SAB de CV Class B 13.0%, Grupo Financiero Banorte SAB de CV Class O 11.2%, Fomento Economico Mexicano SAB de CV Units Cons. Of 1 Shs-B- And 4 Shs-D- 9.3%, America Movil SAB de CV Ordinary Shares - Class B 8.1%, Cemex SAB de CV Cert Part Ord Repr 2 Shs-A- & 1 Shs-B- 4.7%
Sector mix: Consumer defensive 26.1%, Basic materials 22.5%, Financial services 18.1%, Industrials 13.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 46.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.0% above the current prices
Holdings read: GMEXICOB.MX, GFNORTEO.MX, FEMSAUBD.MX, AMXB.MX, CEMEXCPO.MX
Recent rating changes among them:
  - GMEXICOB.MX: 2018-11-12 Citigroup: down, Buy -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 18.90M | fund size: 1.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Which of the Top 3 Country Funds Hit by Recent Selling Carries the Biggest Exposure Before the Fed? South Korea ETF (NYSEARCA:EWY), Germany ETF or China Large-Cap ETF?](https://kalkine.com.au/news/mutual-funds-etfs/which-of-the-top-3-country-funds-hit-by-recent-selling-carries-the-biggest-exposure-before-the-fed-south-korea-etf-nysearcaewy-germany-etf-or-china-large-cap-etf)  
  <sub>Kalkine, 1 hour ago</sub>  
  Which of the Top 3 Country Funds Hit by Recent Selling Carries the Biggest Exposure Before the Fed? South Korea ETF (NYSEARCA:EWY), Germany ETF or China...
- [Top 3 Country Funds Under Strain Before the Fed: Which Is Most Exposed, South Korea ETF (NYSEARCA:EWY), Germany ETF or China Large-Cap ETF?](https://kalkine.ca/by-topic/mutual-funds-etfs/top-3-country-funds-under-strain-before-the-fed-which-is-most-exposed-south-korea-etf-nysearcaewy-germany-etf-or-china-large-cap-etf)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Top 3 Country Funds Under Strain Before the Fed: Which Is Most Exposed, South Korea ETF (NYSEARCA:EWY), Germany ETF or China Large-Cap ETF?
- [Why Are Asian Chip Stocks Sliding Before the Fed, and Is iShares MSCI South Korea ETF (NYSEARCA:EWY) Exposed?](https://www.google.com/goto?url=CAESzQEBxCJF1zcLjYO9p-oJn2OJcF3nfiqHuazGf8Bac4AF-tifqLrxkxC6YnT8TCQAsrIU8BNEI28PJhSn4n7fWsyFerFcOwaWmnzbKbhHRidKQ32GuxtaU39KfwBKJLB7B3kfOM_DMhWGmd0Q_4A6GfO5gb-IqrUqGRhgKll-sQdcpP00Z5WVUo6KdZi1jfFRL06iQM-9FV9tCyOcIiYm0O3ROFaQgj3deuEBPpsXxXiGw0UtIiZHwXe6wUJndn0pKb4E0ax0wqbMgRxGsHt1&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>Kalkine, 3 hours ago</sub>  
  Why Are Asian Chip Stocks Sliding Before the Fed, and Is iShares MSCI South Korea ETF (NYSEARCA:EWY) Exposed?
- [Could Asia's Pullback Before the Fed Weigh on Kospi and Taiwan Stocks and iShares MSCI South Korea ETF (NYSEARCA:EWY)?](https://www.google.com/goto?url=CAES0gEBxCJF1wXCWxrUK7DEVHkWS4EqLZrNA9z5PdpmRhwMvBUVkrYsFsMWkTyWYe4j-N0E3T8aWla8PMqzg4sLjEmCDqQ8EvU_gNIBNVX7EKfmmbzDfJRZu-1Kh4azdiBqINkhDE_rwGonDtykmssHbr3cGhsCiswcDQvA9rELH1tfObxwy14me8DmJbmnhCddxIaI-fYmyH05H5lSDNj0C-FEMhLXzqwTWsraOQZ4cLs4dao3i0rJH2sowzZtyiJZlmkiDfI-pcSm9hwmrp6FpyWBXXY&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Could Asia's Pullback Before the Fed Weigh on Kospi and Taiwan Stocks and iShares MSCI South Korea ETF (NYSEARCA:EWY)?
- [Which Asian Move on December 8 Looks Most Lasting Among These Four: Kioxia (OTC:KXIAY), iShares MSCI South Korea ETF (NYSEARCA:EWY), iShares China Large-Cap ETF (NYSEARCA:FXI) or SoftBank (OTC:SFTBY)?](https://www.google.com/goto?url=CAESmQIBxCJF10egzP_J1PIq1e7Fo1vKstf6rv_Q0tgx_KeFlRBXDP3Aclnn_oH6h18sAC--l1ZpgmUhtv9mVrPzeb1BJKtUYAXh-XsVTngA4glDie9xUO2q44mSJl2p4qPQlMRgmSsOy0i4pmXrI4DoK3LBnUrlnn43WxZpyP9i1Un0EDs0XlHexxHXE2iMk1jA7iXACQIQN5ofxIJ03l7Tq_T8d-C7MDSgMhg90ir952sltRVJaMeb4zBIkIVvgBlxGh2cLCWC9PvxRsUMboGWZ6BYICXKcPuWPG5LPhm7GlE0weLCH5_Xpy0cft47OsO_OwYERnPpjVqLgVAQJNSfxOnRXe7wBjyDs71rKJaBsdwbXChukxS5V2XICQ&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  Which Asian Move on December 8 Looks Most Lasting Among These Four: Kioxia (OTC:KXIAY), iShares MSCI South Korea ETF (NYSEARCA:EWY), iShares China Large-Cap...
- [Is the Session Narrow as the Nasdaq-100 ETF Adds 0.90% and Small Caps Fall 0.36%?](https://www.google.com/goto?url=CAEStQEBxCJF1zyNijoJhp47AS8mG7fKoWqYxBloBYK2bvNVlZWWjXXPG-hrEB9akafoklAcGawfEIak34rXGnXiIRjvb9ehtYwsVRoFMGBgRYQaFR0-ODrAUqdezrJ7b8y0ALzEH71CVu4LGoO6Mc7aZbDTlp8BnCh-b32C-jScSZ9w2LOd2jhB8kF1b7SPadzYuByZa8omOrec0TrKyHrNPUAWNCfShR_CR2OGmzCe1B607LQ6WnHO&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>Kalkine, 1 hour ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Why Have Regional Bank Stocks Slid Seven Sessions in a Row With Flagstar Leading, and How Did the SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Hold Up?](https://www.google.com/goto?url=CAES-wEBxCJF18yHhrxRM1pJgd2fooyB68zj9K6fL3btyi0Q9i99-XSOFVwq0YnttcDCWpEYa2rNsNiLwL9p-CJLg8koGK6G8TJYtcHpVexl69SbkCZUkJasyqbGLmWpVrRRLGUUfuaaISbIM_MjjjfVuOn_xhhPABrKWikN8lqYYoD4DtjiaINuL0e_fw6U2AZcMbn5TW_QJvD2MELfigqKVqUqZM9y6lwzKImC_HLzseyaDr-f5-P6XTvH74Dv-2ysMtKCZ57RfRXL3Onn7Y67cnQkJ39YjvdLgmdGnByz-dxHVx56-9IsACMV3ZTXD8C_cfikIl1ZjLsPApf09A&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Why Have Regional Bank Stocks Slid Seven Sessions in a Row With Flagstar Leading, and How Did the SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Hold Up?
- [Does a 0.90% Gain in the Nasdaq-100 ETF Signal a Narrow Rally When the Equal-Weight S&P 500 Fund Is Flat?](https://www.google.com/goto?url=CAESzwEBxCJF15Sq3CuNSAQTyMR1ErOb2P8vcPLIUK50QKfzbrPqgmZ7BSS3MSIuDU744KzfdolGnRe4Hp3XsKgpQNYaGMGbYYJsRyubORhFiCt72dSIXXf-MKLD5RriNDuXzMtE1QBbSD34LzRSCZlpGVUcXbMfI1hCFhTSAiT9NFJ4WAMcBW9U61ol7CYv-622n5njWF7vE2tC9nmM37p_CmpAOm3lqexgEWoltC3M6btxsmpvD_Cv7iehATe2GCSFmHvONiTPtycxlbghFChTLxk&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Among the Top 4 Funds and Stocks Linked to AI, Which Depends on the Trade Most: S&P 500 ETF (NYSEARCA:SPY), South Korea ETF, Alphabet or Apple?](https://www.google.com/goto?url=CAES8gEBxCJF13u_Xq7xLeuaRwiG61nWzvrgXQa9QqmAk4YQ9p10wC3mvu9lfjJrtiyO_4-gj0uRkST6PO6qkjxBadNUchKjrsF-j8RQaqMbZa1uX-jd4qKm9ic_9qMb7LpIiM4XL4wGbWYzL8_p0LuoM0lA2NjcM451y8YE7ARj3pX5PqBFm34M01AGJZiUqDosSfHycAgYhgmsWxlR3aNQYm5BXriTubNAdJ_USyL2c9fLSNFGu7wF-Df1xBciRQRB-zOKmDvxh6dq8BLf-Ym77TDk6e-eCAT3KmQiHD5S07JO4Rgdrigon72VdJHUVCmLe2kBTg&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  Among the Top 4 Funds and Stocks Linked to AI, Which Depends on the Trade Most: S&P 500 ETF (NYSEARCA:SPY), South Korea ETF, Alphabet or Apple?
- [Why Is the Kospi Up 2% at 5,328 as Seoul Plays Down a 25% US Tariff Threat for Korea (NYSEARCA:EWY)?](https://www.google.com/goto?url=CAESvwEBxCJF1zk6UOKvAZMdEUTn2Sxi_swgb1QZZOUfkHujnhzd-CyWn03L1Q22s9H5kZRvx0zQn5aDMVblXlVwOwcd2U5Qdiq-dVX2kJEksorPWiBnnxcfLHHI3RyloUxEzb3eR8EHDYGZgK4KKLGyYHfuVbqTyLuhP9_hTjO76ifkdObrfGRwME6rcSRPI0pa3Ksl9BhEQnHd0hTomcc6Qq0NLOklAOUWRagJxc12Pyax72v14Hg4IEMTpmg3Tt-9zQ&gsessionid=BRo4oRTn9OE9rRILES55HRfYXkW9DriDpibUrverKSUlTvwVSWsPXQ)  
  <sub>kalkine.ca, 22 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 149.35 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 140.96 (+5.9%), 50d 153.31 (-2.6%), 200d 164.92 (-9.4%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD -0.691 vs signal -2.995 (histogram 2.305)
Returns: 1d +1.9% | 5d +0.7% | 1m +5.1% | 3m -18.3%
52-week range: 88.58 - 219.20 (now 46.5% of the way up)
Volatility: ATR(14) 6.77 (4.5% of price) | annualised 20d 71.6%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 6.77 | P/B 1.40 | P/S 1.14 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +35.9% a year | beta to the market 2.70
Cost and size: expense ratio 0.59% | net assets 21.19B
What it is made of: Stocks 98.4%, Cash 1.6%
Largest holdings: SK hynix Inc 22.8%, Samsung Electronics Co Ltd 21.1%, SK Square 2.8%, KB Financial Group Inc 2.2%, Samsung Electro-Mechanics Co Ltd 2.2%
Sector mix: Technology 49.7%, Industrials 16.2%, Financial services 15.4%, Consumer cyclical 5.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 51.0% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: 000660.KQ, 005930.KQ, 402340.KQ, 105560.KQ, 009150.KQ
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -4.5% (-1.04B) over 7d | 1 month: -12.2% (-3.04B) over 32d
Shares outstanding: 146.59M | fund size: 21.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Which ETFs Give You Nu While Easing Its Single Stock Risks?](https://simplywall.st/etfs/us/nysearca-braz/news/which-etfs-give-you-nu-while-easing-its-single-stock-risks)  
  <sub>Simply Wall St, 22 hours ago</sub>  
  If you like Nu Holdings as a business, buying the stock directly means living with its specific issues on your own. Simply Wall St flags significant insider...
- [3 ETFs For Owning Nu As Its US Push Changes The Mix](https://finance.yahoo.com/markets/stocks/articles/3-etfs-owning-nu-us-171410819.html)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  You can own Nu Holdings outright or hold it inside a fund that spreads your money across many businesses. If you buy the single stock, you carry company...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.33 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 31.10 (+0.8%), 50d 35.31 (-11.3%), 200d 36.40 (-13.9%); 50d below 200d
Momentum: RSI(14) 44.8 | MACD -0.836 vs signal -1.123 (histogram 0.288)
Returns: 1d +2.1% | 5d -2.7% | 1m -3.9% | 3m -18.7%
52-week range: 28.54 - 43.54 (now 18.6% of the way up)
Volatility: ATR(14) 1.01 (3.2% of price) | annualised 20d 48.4%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 3.91 | P/B 0.59 | P/S 0.75 | 3y earnings growth n/a
Yield: 4.4%
Three-year record: +3.2% a year | beta to the market 0.76
Cost and size: expense ratio 0.59% | net assets 9.09B
What it is made of: Stocks 98.1%, Cash 1.6%, Preferred 0.3%
Largest holdings: Nu Holdings Ltd Ordinary Shares Class A 9.7%, Itau Unibanco Holding SA 8.7%, Vale SA 7.8%, Petroleo Brasileiro SA Petrobras 6.3%, B3 SA - Brasil Bolsa Balcao 3.6%
Sector mix: Financial services 35.3%, Energy 17.0%, Utilities 13.4%, Industrials 12.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 36.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.88 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.6% above the current prices
Holdings read: NU, ITUB4, VALE3.SA, PETR3.SA, B3SA3.SA
Recent rating changes among them:
  - NU: 2026-10-20 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 200.55M | fund size: 6.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.45 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 61.24 (+2.0%), 50d 63.09 (-1.0%), 200d 66.78 (-6.5%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD -0.622 vs signal -0.987 (histogram 0.365)
Returns: 1d +1.1% | 5d +2.2% | 1m -9.7% | 3m -10.2%
52-week range: 56.26 - 81.60 (now 24.4% of the way up)
Volatility: ATR(14) 1.37 (2.2% of price) | annualised 20d 36.7%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.24 | P/B 2.01 | P/S 1.67 | 3y earnings growth n/a
Yield: 8.3%
Three-year record: +22.2% a year | beta to the market 1.15
Cost and size: expense ratio 0.59% | net assets 437.24M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Anglogold Ashanti PLC 12.2%, Gold Fields Ltd 9.6%, Naspers Ltd Class N 8.1%, Firstrand Ltd 7.8%, MTN Group Ltd 6.8%
Sector mix: Basic materials 38.6%, Financial services 34.1%, Consumer cyclical 11.3%, Communication services 9.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 44.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.6% above the current prices
Holdings read: AU, GFI.JO, NPN.JO, FSR.JO, MTN.JO
Recent rating changes among them:
  - AU: 2026-10-30 JP Morgan: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 7.90M | fund size: 493.36M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Notable ETF Inflow Detected - GDX, AEM, B, FNV](https://www.nasdaq.com/articles/notable-etf-inflow-detected-gdx-aem-b-fnv)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the VanEck Gold Miners ETF...
- [Steel Duties Could Send Investors Beyond GDX Into 3 Funds](https://finance.yahoo.com/markets/commodities/articles/steel-duties-could-send-investors-211127253.html)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  How different can three metals themed funds really be if they all claim to give you miners and materials exposure? That is the question that matters when...
- [Gold Miners Held Their Gap: What Would Confirm the Rebound for AMEX:GDX by Pineify](https://www.google.com/goto?url=CAESpQEBxCJF1-Kq_hrokNrN1lgrazBC76H4IVhfWksE51WXwocFWEchKQm0eI-bjdPX45AMxxiSqvG8Dj31XxWeHH4_-et5cx-DpNiTwZ1EZqTK_-Zg73ZKG-mMFBhTvN27c0hnIX54jAn_Lp3zGmf8wbaMp8fvD74mzNHZb73rE8L1LaymiTZddKkEQnVklnzd6pH8vovRTbGZrrk7Nd1W-PpYH8Qvjyo&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>TradingView, 21 hours ago</sub>  
  Gold miners lost 26% between November 9 and November 25, and the rebound is now at the price where it has to prove itself. VanEck Gold Miners (AMEX:GDX) hit...
- [(GDX) Volatility Zones as Tactical Triggers](https://www.google.com/goto?url=CAEStQEBxCJF1wJ0rViSYX-x6LYP2RB9w-hgMBIvXbh91J2tH8fD5MD_ilT7pGh3vnt1s4AAaSUAp2m1OmIL_hWJtatC1mylXk-QAGI9CQHdzAGYKto9ZGD_Y7Dv8I-J_WDzMnG_Iziqm74eAxkp0FpdbqYPOU7En73f2l0QG_o9Z6RWfUzLbNILQWEiH2ErvQE0CN39WbNiAqNPhAgNDtaFhRItFK9DPy39fABxaW2-ZvSVHoSOiXkB&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Vaneck Gold Miners Etf (GDX) movements set the tone for institutional models. (GDX) Volatility Zones as Tactical Triggers.
- [GDXJ Stock Price, Quote & News](https://www.google.com/goto?url=CAESXwHEIkXXt-vH6sffdRitFDIHKc_sgbCaoWs4jdLXbngty9kVvddNjAWIA3kx0U4Naa_54WSqT7g8ZWrqM7B5NDD1oahhhr3DSKMAZASOcPcl4ISXrHttDXzCmMGWrCj9&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>Syfe, 19 hours ago</sub>  
  Overview. VanEck Junior Gold Miners ETF (GDXJ) is trading at US$98.62, down 0.71% today as of Dec 8, 15:06 EST. The company has a market capitalisation of US...
- [Liquidity Mapping Around (GDXJ) Price Events](https://www.google.com/goto?url=CAEStgEBxCJF1zKiv4QrRZTUSnZpBKADlUHs5AJn6RdwEzmmTSj2cFkKBmAOFvbPB8uIGuH7LWqmD78joT1IWDBB6utqCcP4aKGZAMp_58whAcsdsQpFQ_ho6RSBsazVk4uiTHKA47UvxibQmDi8C4F4Boqnfd3IXhAQPY_ylPsLKkjUFCsuwJjwAohH6_dBLH37jV-IQLuN4lN8mUCt0yrWu7htNok6T0S2OW-1MAA_SQCdFra82w_Sqg&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Vaneck Junior Gold Miners Etf (GDXJ) movements set the tone for institutional models. Liquidity Mapping Around (GDXJ) Price Events.
- [International Gold Prices Fall More Than 35% From Year's High; PBOC's "25th Straight Monthly Increase" Fails to Halt Technical Bear Market](https://www.google.com/goto?url=CAESfwHEIkXXPMQplqlg6qn51VpbW8bWQHlQ7wwJCFhof8coB8D51bJYxbz0F6u0b1aCPLatWj9rkjgleBFnYzB_LKkIz_nBo9FH1Nf6t9RKm8eAQRY8PkPOEtNz1XqEoamQEBKOJLk33zs61o9UhTP3HWzuBDhu1IvcjAYF1gzLKeQ&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>BigGo Finance, 15 hours ago</sub>  
  International gold prices have fallen more than 35% from their 2026 first-quarter peak of $5626 an ounce, touching a recent low of $3500 and…
- [YieldMax® ETFs Announces Weekly Distributions for Group 2 ETFs](https://www.google.com/goto?url=CAESwgEBxCJF1-1Z6L3UIp4rVpanC3a6ga7d-ySFaKDNP7WB493f1Q0QdS8mJngo_uFk8HRspZiHHb59xz0fcnskODdoDeaDgi6v6YHxpNyjd2fLtpX_YXjQCB4y7V0XLqZaprEtsoD5DACx42v4BjD2oWDns-gtnGHwR5j5Bx6jcKBD5X78cEV0DvKQENw4QwfuH1ITW88heX_kQlwtw0xqLuYrjC4w7iWuHikBUntXhRFPvDeuN3F0Uzznf0caiwlf8Fjrag&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>GlobeNewswire, 3 hours ago</sub>  
  CHICAGO and MILWAUKEE and NEW YORK, Dec. 09, 2026 (GLOBE NEWSWIRE) -- YieldMax<sup>®</sup> ETFs today announced distributions for the YieldMax Group 2 weekly pay ETFs.
- [Gold Miners Draw Inflows as Bullion Bleeds Ahead of Fed Decision](https://www.google.com/goto?url=CAESkwEBxCJF11PvA09xiK5sEHXFJILBURpXuPDdaelx36EpbNE8WvxbNWETBpewrYW27H7KZKqgGK3PTAfjuAi6kM6K6wSA6_4XnXGYPEXlZAxNAbn508XzwcYiIxTQm3d46RbjOXBvCxear1jRJCM79CcpTBzEXSl-3js0xNxFU7ekETueKiyJCg6xf2fV_4rtn8n8KCc&gsessionid=aqe19iuEXjqMGJytey1zODyUFLr2wny-nPRdNIpwnnvbryd5QI6Xzw)  
  <sub>Discovery Alert, 14 hours ago</sub>  
  Gold miners drew $543M into GDX while GLD lost $650M. See which low-cost producers and juniors could win as the Fed decision lands this week.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 82.78 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 78.29 (+5.7%), 50d 82.39 (+0.5%), 200d 87.55 (-5.4%); 50d below 200d
Momentum: RSI(14) 54.6 | MACD -0.223 vs signal -1.328 (histogram 1.105)
Returns: 1d +1.6% | 5d +4.0% | 1m -9.5% | 3m -13.8%
52-week range: 68.40 - 115.84 (now 30.3% of the way up)
Volatility: ATR(14) 3.18 (3.8% of price) | annualised 20d 55.3%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Equity Precious Metals
What it holds: P/E 12.30 | P/B 2.75 | P/S 4.06 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +41.1% a year | beta to the market 0.94
Cost and size: expense ratio 0.51% | net assets 24.55B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Agnico Eagle Mines Ltd 11.6%, Newmont Corp 11.4%, Barrick Mining Corp 7.9%, Franco-Nevada Corp 6.2%, Wheaton Precious Metals Corp 6.0%
Sector mix: Basic materials 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 43.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.4% above the current prices
Holdings read: AEM.TO, NEM, ABX.TO, FNV.TO, WPM.TO
Recent rating changes among them:
  - AEM.TO: 2026-11-02 Freedom Broker: up, Hold -> Buy
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - ABX.TO: 2026-11-10 JP Morgan: main, Overweight -> Overweight
  - FNV.TO: 2026-11-12 HC Wainwright & Co.: reit, Buy -> Buy
  - WPM.TO: 2026-10-08 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.2% (-544.84M) over 7d | 1 month: +7.6% (1.74B) over 32d
Shares outstanding: 298.41M | fund size: 24.70B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is Now the Right Time to Invest in Software ETFs Ahead of 2027?](https://finance.yahoo.com/markets/stocks/articles/now-time-invest-software-etfs-125000951.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Software ETFs rebound sharply as AI disruption fears ease, creating an opportunity to invest in established software leaders before 2027.
- [Software and Cyber Stocks Lead a Narrow Advance Ahead of the FOMC](https://realmoney.thestreet.com/market-commentary/software-and-cyber-stocks-lead-a-narrow-advance-ahead-of-the-fomc)  
  <sub>RealMoney Pro, 16 hours ago</sub>  
  Microsoft's best day in a month accounted for about 0.2 point of the S&P 500's 0.5% gain as software and cybersecurity stocks rallied,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.21 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 98.66 (+3.6%), 50d 103.79 (-1.5%), 200d 95.47 (+7.1%); 50d above 200d
Momentum: RSI(14) 53.8 | MACD -0.416 vs signal -1.332 (histogram 0.916)
Returns: 1d -0.4% | 5d +1.8% | 1m +0.7% | 3m +1.0%
52-week range: 74.67 - 112.67 (now 72.5% of the way up)
Volatility: ATR(14) 3.05 (3.0% of price) | annualised 20d 35.3%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Technology
What it holds: P/E 30.03 | P/B 6.47 | P/S 7.81 | 3y earnings growth n/a
Yield: 0.0%
Three-year record: +8.1% a year | beta to the market 1.15
Cost and size: expense ratio 0.38% | net assets 11.99B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Palo Alto Networks Inc 10.5%, Palantir Technologies Inc Ordinary Shares - Class A 8.6%, Microsoft Corp 8.6%, CrowdStrike Holdings Inc Class A 8.4%, Oracle Corp 6.7%
Sector mix: Technology 92.3%, Communication services 5.9%, Financial services 1.5%, Consumer cyclical 0.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 42.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +29.3% above the current prices
Holdings read: PANW, PLTR, MSFT, CRWD, ORCL
Recent rating changes among them:
  - PANW: 2026-11-12 Jefferies: main, Buy -> Buy
  - PLTR: 2026-11-04 Barclays: main, Overweight -> Overweight
  - MSFT: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - CRWD: 2026-11-09 Bernstein: main, Market Perform -> Market Perform
  - ORCL: 2026-11-02 Stephens & Co.: up, Equal-Weight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 12.50M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.22 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 52.45 (+1.5%), 50d 49.57 (+7.4%), 200d 49.07 (+8.5%); 50d above 200d
Momentum: RSI(14) 65.9 | MACD 0.945 vs signal 1.051 (histogram -0.106)
Returns: 1d -0.0% | 5d +0.8% | 1m +3.5% | 3m +10.6%
52-week range: 45.42 - 54.56 (now 85.4% of the way up)
Volatility: ATR(14) 0.54 (1.0% of price) | annualised 20d 13.2%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: India Equity
What it holds: P/E 22.83 | P/B 3.22 | P/S 2.69 | 3y earnings growth n/a
Yield: n/a
Three-year record: +4.0% a year | beta to the market 0.45
Cost and size: expense ratio 0.61% | net assets 7.60B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: HDFC Bank Ltd 7.0%, ICICI Bank Ltd 6.3%, Reliance Industries Ltd 5.6%, Bharti Airtel Ltd 4.2%, Infosys Ltd 2.5%
Sector mix: Financial services 31.1%, Consumer cyclical 12.2%, Industrials 9.7%, Technology 8.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 25.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.47 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.2% above the current prices
Holdings read: HDFCBANK.NS, ICICIBANK.NS, RELIANCE.NS, BHARTIARTL.NS, INFY.NS
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +31.7% (1.84B) over 7d | 1 month: +22.8% (1.42B) over 32d
Shares outstanding: 143.47M | fund size: 7.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Defense ETFs to Buy as Trump Urges on $1.5T US Military Budget](https://www.theglobeandmail.com/investing/markets/stocks/LMT/pressreleases/9188879/defense-etfs-to-buy-as-trump-urges-on-15t-us-military-budget/)  
  <sub>The Globe and Mail, 24 hours ago</sub>  
  Detailed price information for Lockheed Martin Corp (LMT-N) from The Globe and Mail including charting and trades.
- [Investors Exit Defense Stock Funds on Blue Wave ‘Sell Signal’](https://www.bloomberg.com/news/articles/2026-12-08/investors-exit-defense-stock-funds-on-blue-wave-sell-signal)  
  <sub>Bloomberg.com, 22 hours ago</sub>  
  Investors are pulling money from funds targeting defense stocks at a historic pace as a political shift in Washington is threatening to upend Pentagon...
- [AeroVironment stock is pumping after earnings, but will the gains hold?](https://www.google.com/goto?url=CAESpwEBxCJF1zWk35vgJKELW2E37Sb7zYzomvoMXAqRQTC9BNEWJmPCARpUSJNZJrT9lzd-VQ1IMMnuynxkTuXeEROYW0bcePP7ZEJeEymnKI4k_2MQnAmfvffqRKKrkYNdiGp5MS5RAPbqL4KWxOM4jdiByAkGXqFtNNhcCtwqY2bt_Pef_s5c_zuaXCEuE6IFT8_Qsc7YB4_pmjwpDequwTzEf5K2YT4odg&gsessionid=l7j1M1UOtsuYo5F58FFSyl652cfmQBUYWiiMnwAW5_RT74pu7JxxTQ)  
  <sub>Invezz, 1 hour ago</sub>  
  AeroVironment stock jumped sharply today, as investors cheered its recent earnings report, which showed that its revenue and backlog continued rising.
- [Investors Exit Defense Stock Funds on Blue Wave ‘Sell Signal’ - Bloomberg](https://www.google.com/goto?url=CAESUgHEIkXXKkVsAa5ALMNoAC0K-9VSNCCAK6AnDAweZG_K1D4WreRcu7HYh30OS_44_nm5GwRynEHx-Iak3TeEWidphC2cgr8rmqhyiWeFh24-wbM&gsessionid=l7j1M1UOtsuYo5F58FFSyl652cfmQBUYWiiMnwAW5_RT74pu7JxxTQ)  
  <sub>Howl.Link, 22 hours ago</sub>  
  Investors are pulling money from funds targeting defense stocks at a historic pace as a political shift in Washington is threatening to upend Pentagon...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.58 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 70.81 (+3.9%), 50d 69.94 (+5.2%), 200d 75.25 (-2.2%); 50d below 200d
Momentum: RSI(14) 59.9 | MACD 0.784 vs signal 0.402 (histogram 0.382)
Returns: 1d +1.5% | 5d +1.2% | 1m +2.7% | 3m +1.1%
52-week range: 66.17 - 84.41 (now 40.6% of the way up)
Volatility: ATR(14) 1.64 (2.2% of price) | annualised 20d 26.9%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Industrials
What it holds: P/E 29.26 | P/B 5.85 | P/S 2.97 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +22.0% a year | beta to the market 0.99
Cost and size: expense ratio 0.37% | net assets 11.69B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: GE Aerospace 21.6%, RTX Corp 16.8%, Boeing Co 6.7%, Lockheed Martin Corp 5.3%, Northrop Grumman Corp 5.0%
Sector mix: Industrials 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 55.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.71 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.0% above the current prices
Holdings read: GE, RTX, BA, LMT, NOC
Recent rating changes among them:
  - GE: 2026-10-21 UBS: main, Buy -> Buy
  - RTX: 2026-10-21 UBS: main, Neutral -> Neutral
  - BA: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - LMT: 2026-11-04 Guggenheim: init, ? -> Buy
  - NOC: 2026-10-27 Bernstein: main, Market Perform -> Market Perform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -5.3% (-668.22M) over 7d | 1 month: -9.4% (-1.25B) over 32d
Shares outstanding: 162.59M | fund size: 11.96B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.72 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 82.45 (-0.9%), 50d 81.50 (+0.3%), 200d 82.14 (-0.5%); 50d below 200d
Momentum: RSI(14) 47.8 | MACD 0.143 vs signal 0.249 (histogram -0.106)
Returns: 1d +0.8% | 5d -2.8% | 1m -2.4% | 3m -0.4%
52-week range: 72.18 - 90.01 (now 53.5% of the way up)
Volatility: ATR(14) 1.61 (2.0% of price) | annualised 20d 22.3%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Industrials
What it holds: P/E 22.16 | P/B 3.99 | P/S 1.36 | 3y earnings growth n/a
Yield: 0.9%
Three-year record: +10.1% a year | beta to the market 1.13
Cost and size: expense ratio 0.37% | net assets 2.00B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Union Pacific Corp 18.3%, Uber Technologies Inc 13.8%, CSX Corp 9.8%, United Parcel Service Inc Class B 5.1%, Delta Air Lines Inc 4.7%
Sector mix: Industrials 85.3%, Technology 14.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 51.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.7% above the current prices
Holdings read: UNP, UBER, CSX, UPS, DAL
Recent rating changes among them:
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
  - UBER: 2026-11-06 UBS: main, Buy -> Buy
  - CSX: 2026-10-27 Susquehanna: main, Positive -> Positive
  - UPS: 2026-10-28 UBS: main, Buy -> Buy
  - DAL: 2026-10-12 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.1% (1.07M) over 7d | 1 month: -0.4% (-8.88M) over 32d
Shares outstanding: 24.32M | fund size: 1.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Before the Fed Decision, Does SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Rank as the Top 5 Name Most Exposed to Rates?](https://kalkine.ca/news/economic-news/before-the-fed-decision-does-spdr-sp-regional-banking-etf-nysearcakre-rank-as-the-top-5-name-most-exposed-to-rates)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Before the Fed Decision, Does SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Rank as the Top 5 Name Most Exposed to Rates?
- [Why Could a 4.25% Fed Ceiling Cut Both Ways for SPDR S&P Regional Banking ETF (NYSEARCA:KRE)?](https://kalkine.com.au/news/mutual-funds-etfs/why-could-a-425-fed-ceiling-cut-both-ways-for-spdr-sp-regional-banking-etf-nysearcakre)  
  <sub>Kalkine, 3 hours ago</sub>  
  Why Could a 4.25% Fed Ceiling Cut Both Ways for SPDR S&P Regional Banking ETF (NYSEARCA:KRE)?
- [Why Have Regional Bank Stocks Slid Seven Sessions in a Row With Flagstar Leading, and How Did the SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Hold Up?](https://www.google.com/goto?url=CAES_AEBxCJF1-a2IzWpwba-Ga7NlIGfpCOvs0qFk4kcqiGexOoNuo15cRPC7OBiKHNWhOUxsxC-0NfHy5cgcQiXpUJge7oTg2N7PX6gR7FvAXXCJBW4AFlywQ6d6nhn5PM_ec1eqiIzr7w-l7jGryRpBi6Pg33Ab3NErgXyfXTJWHMUm_l5JnHbtUv2a1VrdENrImJvvFbEeU38To39c7wqtTCi_mKIHH6FTeg0TqmVgWcsstrufB3uL6w8cecV4cWdV5yT1LisSx2U_N7zcta-6Lxa3_-UOcSW-BEEdbZJbLFv1OAokbq66J3IeX2eIpMm8yfVxZQ5yqSMIcngdBo&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Why Have Regional Bank Stocks Slid Seven Sessions in a Row With Flagstar Leading, and How Did the SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Hold Up?
- [KRE, UCB, GBCI, NIC: Large Outflows Detected at ETF](https://www.google.com/goto?url=CAESiAEBxCJF17HW9delC4MgxKqlinp1pIXC0YgZPyCFgmWC-9b2eI9SohyTN81qeBGTzjzo85ApNdzMLDK1L5VFxRjTpM5sTi8ZPP-ADHnz2wRXmM8H3dZ69zgKD7Qs8H2KqHe484GivWXiiY99s_Nvne06MJMgjMGnjWXJSWXm1YONNlX-_LjGYZdt&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the State Street SPDR S&P...
- [Why Are Regional Banks Down Seven Sessions Running Under Flagstar's Lead, and Where Does the SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Stand?](https://www.google.com/goto?url=CAES9AEBxCJF12qi4I9AyJZbr_LkvKyVoYW5ixTUBWukg9nyZUCJDal1CdqFuPyBzlHQBwH82ylqtLLBQ3xcG7J77Fat5Od8q0_5ImyXzDYwMaCfqMQgUnOem0K6nwwANWFU05dkkHwvWvoRcFLP9gE1XWGGS10DH_FlohyHG-8VZhaVYdoFiB0A0qRVjSCFIN7pnmoU2crPPBAnA6Ax5SD4TLcCLKlxkMwbowb-1DpQuWO04J_nf-9a7Wyx39uOR1fxSurw_kTa7Py00Nd2Fzdn3DOh_KDfEjVN7JufNXghDPrej8lVX2aMVAZWva8YLn5i_SxrjHN4&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>Kalkine, 1 hour ago</sub>  
  Why Are Regional Banks Down Seven Sessions Running Under Flagstar's Lead, and Where Does the SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Stand?
- [Could Lifting the Fed Range to 4.25% Help or Hurt SPDR S&P Regional Banking ETF (NYSEARCA:KRE) and Its 167 Holdings?](https://www.google.com/goto?url=CAES2AEBxCJF15uZbQd1RT_vp8LtRCcaQpgEjhhbr-H5UiQ5eJSQzLgHGrzTtGgzw80Ds9EG7XIwJyIusgNZi1IxP5Jz5GH5jFU4ToYD0qaop2Ls7ROiadHpVW4hxhg0HpPqOYl9MxgMCE-i05fKG0f8eXDzDM8PVPJRxnZRJFE--dW4pCDp9JTncz2VDp40kxzQDGYJPpmU1BL1OrcnJhkiJ_PUGFz8PfGOKC5Dz3-ZX13src1TZ5GqGNpScNKVO0ugtAClJXgW0PBaHc2RUutMC4FYCBO0fqxlWFE&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Could Lifting the Fed Range to 4.25% Help or Hurt SPDR S&P Regional Banking ETF (NYSEARCA:KRE) and Its 167 Holdings?
- [Price-Driven Insight from (KRE) for Rule-Based Strategy](https://www.google.com/goto?url=CAESwgEBxCJF17KHwlKlcw2hLFXthb4b4m8P82_GTh_vkVMzopakDNtGQCiAgODCG1QCD9Bh9gvJ56jkr1iiibnbgIIFJID8SvevdCtv3e4QAFFjVYjZ6ZUfg80vmZKv9oFZi5Ox-ko5bkQQ5LAAlM1UqtEkfnyRWU3U6xFcnnFbXvQOHLKBtpovZn5QqyEIU9-Vmq1J7TODUvOTnFHL0bwtDkqIVa6TvgqePvtbGh_-PQfIvFYrvI0Z4sdiqMR5IHD1XzeHBw&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>Stock Traders Daily, 15 hours ago</sub>  
  Price-action only: Spdr S&p Regional Banking Etf (KRE) movements set the tone for institutional models. Price-Driven Insight from (KRE) for Rule-Based...
- [With the Fed Meeting Near, Does iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) Stand Out as Most Exposed Among the Top 5 Funds?](https://www.google.com/goto?url=CAES5wEBxCJF12wWaU6nSnOcjOvl4i5LGd8WGM1hjKpiGzP0r8HOGo5bfpq9tjhzMo_LXfMgi5I2u0UtTomgAzx0qqhAeDak1hVpIZnpGYVlhqQf1Cp_VpU8HcK-jK1_RxBMuFDo14cD83416Hjh6CZSAaxDn8FEhcjAdJ3IHAU4MW1xHeDHztRAxUp4Ce31hgXItUDbYfBxPenlp4Lcy9yWmYRXLtKcAIzhXxCDyL6gDoD10DqsIpQ-0fqbt70oIAqAZMBSu9Q2FKg2Hzz0qqxwlMqiINHW0e9SOFusS9A8y7g39c0tXwI5FTQ&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>Kalkine, 1 hour ago</sub>  
  With the Fed Meeting Near, Does iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) Stand Out as Most Exposed Among the Top 5 Funds?
- [How Much Could a Fed Rate Increase Move SPDR S&P 500 ETF Trust (NYSEARCA:SPY) on Decision Day?](https://www.google.com/goto?url=CAESwAEBxCJF13OQjgyb8nEYQ-7xFG-Ti_qfxH7GFTzYJ5O76dxv15DB48mSrfqzQ1fyvCpwjsQNV8NptecCg3LmYiWWozZQH---ZCXzZjU_DLTPNfA9eWgksf_L8SBMNKbHg8wN66J9yzdrc0UVesC7eJB6NqmeFfru6VKJQWShynFUbhgNi5ivUnQ7obS5Y_y7X6nihen0EIpnip31ol78RkLKDqCXEykLSIQ7M-ik_aDGLpScUwN04AjxVapIPmwI9Ow&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>Kalkine, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...
- [Is iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) the Top 5 Fund With the Heaviest Fed Exposure Into December 9?](https://www.google.com/goto?url=CAES2QEBxCJF1wnLSY2ve0TLL7TwnnJhBjo8PbsbIF59gNb512aOlUieT2e40wN_2Lou7-QlCbyz07olhxzmvti7GxC_0rINdm2qQyTOyKrqrL4V_YQ9FIKlVkx-l9xVtcK_jZ1kFL80b76gHuQFJdd1-Ck74x6P9_G7XelO4ENGwMUTIFZ8HudwV1fIcI2QQyHcH5QQRMYTIUyptnlmBLWQ3hHdwQ1Py4dJUxyQcLaEW0nJTOfWPu6H448InSf03axVNAvnMc0c_KidjPMDHJtM16-zmvSdBBnoDu_h&gsessionid=cTE4ds4VigxznwZe-sDNn_6fk6TmyYN8cm4ZGer0cRu9HwSD-AOk8w)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Is iShares 20+ Year Treasury Bond ETF (NYSEARCA:TLT) the Top 5 Fund With the Heaviest Fed Exposure Into December 9?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 65.88 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 69.33 (-5.0%), 50d 70.42 (-6.4%), 200d 71.00 (-7.2%); 50d below 200d
Momentum: RSI(14) 29.4 | MACD -1.478 vs signal -1.037 (histogram -0.441)
Returns: 1d +0.4% | 5d -3.8% | 1m -10.3% | 3m -10.7%
52-week range: 62.62 - 77.93 (now 21.3% of the way up)
Volatility: ATR(14) 1.36 (2.1% of price) | annualised 20d 15.5%
Volume: 0.20x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Financial
What it holds: P/E 11.75 | P/B 1.22 | P/S 3.48 | 3y earnings growth n/a
Yield: 2.3%
Three-year record: +13.7% a year | beta to the market 0.90
Cost and size: expense ratio 0.35% | net assets 4.01B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Valley National Bancorp 1.2%, United Community Banks Inc 1.2%, Eastern Bankshares Inc Ordinary Shares 1.2%, Glacier Bancorp Inc 1.2%, Bank OZK 1.2%
Sector mix: Financial services 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 5.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 67.1% | hold 32.9% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.9% above the current prices
Holdings read: VLY, UCB, EBC, GBCI, OZK
Recent rating changes among them:
  - VLY: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - UCB: 2026-10-21 Stephens & Co.: main, Overweight -> Overweight
  - EBC: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - GBCI: 2026-10-26 Piper Sandler: main, Overweight -> Overweight
  - OZK: 2026-10-30 Keefe, Bruyette & Woods: main, Market Perform -> Market Perform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +6.0% (226.65M) over 7d | 1 month: +10.4% (380.82M) over 32d
Shares outstanding: 61.14M | fund size: 4.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 35.41 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 35.49 (-0.2%), 50d 35.33 (+0.2%), 200d 37.46 (-5.5%); 50d below 200d
Momentum: RSI(14) 49.9 | MACD 0.044 vs signal 0.009 (histogram 0.036)
Returns: 1d -0.3% | 5d -0.8% | 1m -0.1% | 3m -7.4%
52-week range: 33.69 - 40.63 (now 24.8% of the way up)
Volatility: ATR(14) 0.29 (0.8% of price) | annualised 20d 10.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.75 | P/B 1.80 | P/S 2.80 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: -0.9% a year | beta to the market 0.11
Cost and size: expense ratio 0.75% | net assets 558.30M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Al Rajhi Bank 14.8%, Saudi Arabian Oil Co 13.2%, Saudi National Bank 9.0%, Saudi Arabian Mining Co 4.6%, Saudi Telecom Co 4.5%
Sector mix: Financial services 42.9%, Energy 13.7%, Basic materials 13.5%, Communication services 7.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 46.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.0% above the current prices
Holdings read: 1120.SR, 2222.SR, 1180.SR, 1211.SR, 7010.SR
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.5% (-2.83M) over 7d | 1 month: -1.2% (-6.59M) over 32d
Shares outstanding: 15.63M | fund size: 553.55M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI China A ETF (CNYA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/CNYA/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares MSCI China A ETF (CNYA) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.24 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 47.73 (-1.0%), 50d 49.62 (-4.8%), 200d 53.94 (-12.4%); 50d below 200d
Momentum: RSI(14) 41.4 | MACD -0.800 vs signal -0.883 (histogram 0.084)
Returns: 1d -0.1% | 5d -0.9% | 1m -8.3% | 3m -10.5%
52-week range: 46.02 - 64.26 (now 6.7% of the way up)
Volatility: ATR(14) 0.67 (1.4% of price) | annualised 20d 21.4%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Greater China Region
What it holds: P/E 11.07 | P/B 1.25 | P/S 1.25 | 3y earnings growth n/a
Yield: 2.3%
Three-year record: +7.4% a year | beta to the market 0.51
Cost and size: expense ratio 0.59% | net assets 5.41B
What it is made of: Stocks 99.6%, Cash 0.4%
Largest holdings: Tencent Holdings Ltd 12.7%, Alibaba Group Holding Ltd Ordinary Shares 8.9%, China Construction Bank Corp Class H 4.9%, Industrial And Commercial Bank Of China Ltd Class H 2.9%, Xiaomi Corp Class B 2.6%
Sector mix: Financial services 23.0%, Consumer cyclical 23.0%, Communication services 16.8%, Technology 10.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 32.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +70.8% above the current prices
Holdings read: 0700.HK, 9988.HK, 00939, 01398, 1810.HK
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.8% (41.21M) over 7d | 1 month: +8.5% (424.78M) over 32d
Shares outstanding: 115.36M | fund size: 5.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Tech stock sell-off: Here are the 2 best ETFs to buy on the dip](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196b3952ef4d049abb544582691d25&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2ftech-stock-sell-off-here-are-the-2-best-etfs-to-buy-on-the-dip%2far-AA2j7vhT&c=12750055945001766034&mkt=en-us)  
  <sub>The Motley Fool on MSN, 31h ago</sub>  
  A broad tech ETF and a chip-focused ETF offer different ways to invest after tech's recent slide. Here's how each one fits and what risks to weigh.
- [Jan van Eck discusses VanEck Semiconductor ETF outflows and NVIDIA's future](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196b3952ef4d049abb544582691d25&url=https%3a%2f%2fwww.fox.com%2fwatch%2fclip%2ffmc-uowjwuun16q3qvaq%2fjan-van-eck-discusses-vaneck-semiconductor-etf-outflows-and-nvidia-s-future&c=6776390782773681579&mkt=en-us)  
  <sub>fox, 25h ago</sub>  
  VanEck CEO Jan van Eck discusses the $3.5 billion outflows from the VanEck Semiconductor ETF (SMH), Jensen Huang's upcoming congressional testimony, and why the AI trade remains intact with companies ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 428.15 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 451.50 (-5.2%), 50d 513.99 (-16.7%), 200d 527.10 (-18.8%); 50d below 200d
Momentum: RSI(14) 41.1 | MACD -21.223 vs signal -22.817 (histogram 1.593)
Returns: 1d +1.2% | 5d -6.0% | 1m -12.2% | 3m -23.6%
52-week range: 339.24 - 668.91 (now 27.0% of the way up)
Volatility: ATR(14) 24.63 (5.8% of price) | annualised 20d 86.2%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Technology
What it holds: P/E 28.61 | P/B 9.58 | P/S 10.90 | 3y earnings growth n/a
Yield: 0.2%
Three-year record: +38.6% a year | beta to the market 2.32
Cost and size: expense ratio 0.35% | net assets 60.13B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: NVIDIA Corp 17.7%, Taiwan Semiconductor Manufacturing Co Ltd ADR 9.9%, Broadcom Inc 6.4%, Texas Instruments Inc 6.4%, Advanced Micro Devices Inc 5.3%
Sector mix: Technology 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 45.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.60 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +65.5% above the current prices
Holdings read: NVDA, TSM, AVGO, TXN, AMD
Recent rating changes among them:
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - TSM: 2026-11-04 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - TXN: 2026-10-22 Jefferies: main, Hold -> Hold
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -4.1% (-2.59B) over 7d | 1 month: -4.6% (-2.96B) over 32d
Shares outstanding: 142.01M | fund size: 60.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [BMO SIA Focused North American Equity Fund ETF Series (ZFN.TO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ZFN.TO/)  
  <sub>Yahoo! Finance Canada, 12 minutes ago</sub>  
  Find the latest BMO SIA Focused North American Equity Fund ETF Series (ZFN.TO) stock quote, history, news and other vital information to help you with your...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.09 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 30.17 (-3.6%), 50d 31.46 (-7.5%), 200d 37.61 (-22.7%); 50d below 200d
Momentum: RSI(14) 39.3 | MACD -0.823 vs signal -0.806 (histogram -0.017)
Returns: 1d +1.7% | 5d -2.3% | 1m -9.8% | 3m -27.8%
52-week range: 28.60 - 43.74 (now 3.2% of the way up)
Volatility: ATR(14) 0.57 (2.0% of price) | annualised 20d 24.0%
Volume: 0.33x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 9.50 | P/B 0.90 | P/S 0.47 | 3y earnings growth n/a
Yield: 2.8%
Three-year record: -4.6% a year | beta to the market 0.59
Cost and size: expense ratio 0.59% | net assets 158.80M
What it is made of: Stocks 100.3%, Cash -0.3%
Largest holdings: Aselsan Elektronik Sanayi Ve Ticaret AS 13.5%, Tupras-Turkiye Petrol Rafineleri AS 11.5%, Bim Birlesik Magazalar AS 10.4%, Koc Holding AS 4.9%, Turk Hava Yollari AO 4.6%
Sector mix: Industrials 32.8%, Consumer defensive 13.7%, Financial services 11.7%, Basic materials 11.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 44.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.49 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +37.0% above the current prices
Holdings read: ASELS.IS, TUPRS.IS, BIMAS.IS, KCHOL.IS, THYAO.IS
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 15.65M | fund size: 455.26M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Do 139 REIT Holdings in Vanguard Real Estate ETF (NYSEARCA:VNQ) Fare Against a Possible Fed Hike?](https://kalkine.ca/by-topic/mutual-funds-etfs/how-do-139-reit-holdings-in-vanguard-real-estate-etf-nysearcavnq-fare-against-a-possible-fed-hike)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  How Do 139 REIT Holdings in Vanguard Real Estate ETF (NYSEARCA:VNQ) Fare Against a Possible Fed Hike?
- [AI Data Centers Need Landlords. 2 ETFs Own Them, and One Yields 5.11%](https://247wallst.com/investing/etf/2026/12/08/ai-data-centers-need-landlords-2-etfs-own-them-and-one-yields-5-11/)  
  <sub>24/7 Wall St., 16 hours ago</sub>  
  Two ETFs collect rent from the buildings that power AI, yet their paths diverged sharply over five years. One pays a fat income check, the other quietly...
- [If I Could Only Retire With 1 ETF, MLP, REIT, And BDC](https://www.google.com/goto?url=CAESlwEBxCJF18STihBRtIOY9F8o8h37CnSyhkU2yUW8ftB0Y-vJ_f_USnG7jhmCoteOJUn06JhSgtgqG8OETsFdMhjyQGBwSQc3IuTjxfIsme3A5t6vFJtaLMWUnKH74HaovW4I9F3UT_cDNms8aGD0iTWjdl0ojJNa__QA0p73LtRZAukG5uc6DN0vFmWAZoWd5tkMVDj9B4_-&gsessionid=7k3UJAKcfGYDr79xVXeNkEBKmT-yi3ruaJqOEA4KnqX2zOUmoMYlOw)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  The bull case for a retirement income portfolio: a dividend-growth ETF's income shortfalls set against MLPs, REITs, and BDCs yielding 6% to 10.7%.
- [Why Does a 5.20% Broadcom Weight Matter for VanEck Semiconductor ETF (NASDAQ:SMH) Into December 9?](https://www.google.com/goto?url=CAESxwEBxCJF14YYn7saUZCLvyMcb3Dack3v4r8_gJqsFqcCNpB5V-Zi5wK2DNI565P6YzktV3T-hX1HTLY7jSzpF41tQjZL3Tx4cGgJ4ULc_ZFG6gIIqWX9G1i4VPgOXsaznwzR1ocQ8Omnt8w0Pcqrzivc5LbMF-IWTU76xT9z9lyKfFgtYU3D0DRYIaAGEGuj-00EI0QqEl5a5sQRZFV672UyyssSWg_1cq1sk-NFrbD30yHI0X-h0DwBnzjDRmkifHs0Vg03E3Mq&gsessionid=7k3UJAKcfGYDr79xVXeNkEBKmT-yi3ruaJqOEA4KnqX2zOUmoMYlOw)  
  <sub>Kalkine, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...
- [Could SPDR S&P 500 ETF Trust (NYSEARCA:SPY) Keep Its 5.5% 2026 Lead Through Wednesday's Fed Call?](https://www.google.com/goto?url=CAESxAEBxCJF15LvdGO7y3-S9LCPmlELCRVaVSBql4OyFfynNmSrWp48pJc-0UQUP9dKPMn8VsPblesk1GQ--zpaBhHD0LN35Av5gBuWjGnhoGKtySlSBEZe_uZs1OlowxiR_IX-9dpF160wTZiajNLtX25i_h6JqTPQ_zlMfFq57QTwyjhllVKCjA3wTf2A9iP21WYSTg3iISBPUNdPjlrlIzIlYV_KszD2deih1njKy10w9uBsXh9Dia7G1E4Gr_Nd4ong5fbA&gsessionid=7k3UJAKcfGYDr79xVXeNkEBKmT-yi3ruaJqOEA4KnqX2zOUmoMYlOw)  
  <sub>Kalkine, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Can 7.21% Mortgage Costs Test iShares U.S. Home Construction ETF (NYSEARCA:ITB) Before the Fed Meets?](https://www.google.com/goto?url=CAESyAEBxCJF19--DjE6TXeIDb25kLOJPVcdlgUP3sdEpwqf8pjtSzHS8OHAQ6EkF6f_olzXif0vzrm4tI_P4Okw5weALml5yrJCPPSI2b0RgmcidfosqiABb1len1ZW0i0lQzsYLHuEf5XcCgX68Em6q5tFB3c6zc-HU9YNdjkm0BuVr0p9JOZBsV41QD90zicCobRyVAmYNEpr9zjBTfYz4SmUnFVHAybxPh6WcrbSamhnc3BbeZUQa7JLgYbG7mzRY-cBU9rcUSh7fA&gsessionid=7k3UJAKcfGYDr79xVXeNkEBKmT-yi3ruaJqOEA4KnqX2zOUmoMYlOw)  
  <sub>Kalkine, 3 hours ago</sub>  
  Can 7.21% Mortgage Costs Test iShares U.S. Home Construction ETF (NYSEARCA:ITB) Before the Fed Meets?
- [Why Could a 4.25% Fed Ceiling Cut Both Ways for SPDR S&P Regional Banking ETF (NYSEARCA:KRE)?](https://www.google.com/goto?url=CAESwQEBxCJF1zeYqLToyVhg_b4LxPNCOPqYRnYfJdwP-ULLYJPFeQ6uT4jur5O883IfxSRMYu13ujgRyn0E9WPWRjJfOflN5S9nRnxf23PF-BhwAICANVIPog_lieQDihbKrXrWeOeM_6vYe_tAK1HTQfTCXjiAVLm8GkE-GmU_7OpUHV1lpGf-VYeORsH9Jf7MnmUf_mQcCqK_nAV1QK9ZeP9E4dDrFJ2Dk6mEi_2HTfGCxIaYZhobImCZgZ_ZHaLDdamt&gsessionid=7k3UJAKcfGYDr79xVXeNkEBKmT-yi3ruaJqOEA4KnqX2zOUmoMYlOw)  
  <sub>Kalkine, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...
- [Is a 7.24% Micron Slot Large Enough to Move the iShares Semiconductor ETF (NASDAQ:SOXX)?](https://www.google.com/goto?url=CAESvQEBxCJF1wxgq0D2cevYf1UJLkkH6P1hVSPmTUB_w0FomjlVIpOBIec6aSp2wyUiHNxqOz-Dd1IwL9JX2u9hzaiAma2CBdid9UB8T584g7gY8STZ23scAmON0DPN_wj4fGOQGF4MRWD0s9eDPRXK-Ug9dCKJ9A2AAOJKbCLp3D0c8pBfUizGPcqDjUpxUPZAHt8swWBDw-FctIXZNVbHaqLmwfiWvKDpsTYG96Y-U57CWFHSVxD6aOClfwvKVPE&gsessionid=7k3UJAKcfGYDr79xVXeNkEBKmT-yi3ruaJqOEA4KnqX2zOUmoMYlOw)  
  <sub>Kalkine, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 96.01 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 95.44 (+0.6%), 50d 93.61 (+2.6%), 200d 95.08 (+1.0%); 50d below 200d
Momentum: RSI(14) 54.9 | MACD 0.482 vs signal 0.465 (histogram 0.017)
Returns: 1d +0.1% | 5d +0.6% | 1m -1.3% | 3m +2.0%
52-week range: 87.00 - 100.95 (now 64.6% of the way up)
Volatility: ATR(14) 1.27 (1.3% of price) | annualised 20d 13.4%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Real Estate
What it holds: P/E 29.56 | P/B 2.43 | P/S 4.77 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +8.9% a year | beta to the market 0.78
Cost and size: expense ratio 0.13% | net assets 70.35B
What it is made of: Stocks 99.4%, Cash 0.3%, Other 0.3%
Largest holdings: Vanguard Real Estate II Index 14.6%, Welltower Inc 8.9%, Prologis Inc 6.5%, Equinix Inc 5.4%, American Tower Corp 4.8%
Sector mix: Real estate 99.5%, Communication services 0.4%, Energy 0.1%, Industrials 0.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 40.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.5% above the current prices
Holdings read: VRTPX, WELL, PLD, EQIX, AMT
Recent rating changes among them:
  - WELL: 2026-11-11 UBS: main, Buy -> Buy
  - PLD: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - EQIX: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - AMT: 2026-11-05 Argus Research: reit, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.2% (114.23M) over 7d | 1 month: +3.3% (2.27B) over 32d
Shares outstanding: 731.18M | fund size: 70.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ETFs Investing in Stoke Therapeutics, Inc. Stocks](https://www.tradingview.com/symbols/HAN-0GT/etfs/)  
  <sub>TradingView, 22 hours ago</sub>  
  Explore funds investing in 0GT in a single list with price, expense ratio, and more stats for an in-depth analysis of new opportunities.
- [Biotech Week Ahead: XLV Beats The Market — Here Are The Stocks, Readouts And Events To Watch Next](https://stocktwits.com/news-articles/markets/equity/biotech-week-ahead-xlv-beats-market-stocks-readouts-events-watch/cZMRPApRB4O)  
  <sub>Stocktwits, 14 hours ago</sub>  
  The Health Care Select Sector SPDR Fund (XLV) gained 1.8% last week, outperforming the broader market and biotech ETFs. Sellas Life Sciences (SLS) will...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 160.92 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 154.59 (+4.1%), 50d 153.36 (+4.9%), 200d 145.48 (+10.6%); 50d above 200d
Momentum: RSI(14) 56.7 | MACD 2.622 vs signal 1.838 (histogram 0.784)
Returns: 1d +2.1% | 5d -2.1% | 1m +2.6% | 3m +2.6%
52-week range: 118.78 - 169.55 (now 83.0% of the way up)
Volatility: ATR(14) 4.65 (2.9% of price) | annualised 20d 39.7%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Health
What it holds: P/E n/a | P/B 0.21 | P/S 0.13 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +26.4% a year | beta to the market 0.87
Cost and size: expense ratio 0.35% | net assets 10.86B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Moderna Inc 2.5%, Insmed Inc 1.9%, TG Therapeutics Inc 1.8%, Kymera Therapeutics Inc Ordinary Shares 1.8%, Biogen Inc 1.7%
Sector mix: Healthcare 99.6%, Financial services 0.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 9.7% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 54.6% | hold 45.4% | sell 0.0% (mean 2.21 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -7.6% above the current prices
Holdings read: MRNA, INSM, TGTX, KYMR, BIIB
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - INSM: 2026-11-02 Guggenheim: main, Buy -> Buy
  - TGTX: 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - KYMR: 2026-11-02 Barclays: main, Overweight -> Overweight
  - BIIB: 2026-11-09 Piper Sandler: reit, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.3% (-139.08M) over 7d | 1 month: -8.5% (-1.01B) over 32d
Shares outstanding: 67.25M | fund size: 10.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [BMO SIA Focused North American Equity Fund ETF Series (ZFN.TO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ZFN.TO/)  
  <sub>Yahoo! Finance Canada, 6 minutes ago</sub>  
  Find the latest BMO SIA Focused North American Equity Fund ETF Series (ZFN.TO) stock quote, history, news and other vital information to help you with your...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.16 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 101.52 (+1.6%), 50d 99.63 (+3.5%), 200d 103.39 (-0.2%); 50d below 200d
Momentum: RSI(14) 54.4 | MACD 0.606 vs signal 0.632 (histogram -0.026)
Returns: 1d +2.1% | 5d +0.8% | 1m -2.6% | 3m +6.4%
52-week range: 92.84 - 121.36 (now 36.2% of the way up)
Volatility: ATR(14) 2.54 (2.5% of price) | annualised 20d 25.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 19.87 | P/B 2.23 | P/S 1.33 | 3y earnings growth n/a
Yield: 1.1%
Three-year record: +6.2% a year | beta to the market 1.24
Cost and size: expense ratio 0.35% | net assets 1.55B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: SharkNinja Inc 4.3%, Cavco Industries Inc 4.1%, Allegion PLC 3.9%, Masco Corp 3.9%, Carlisle Companies Inc 3.8%
Sector mix: Consumer cyclical 60.6%, Industrials 34.5%, Basic materials 3.5%, Real estate 1.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 20.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.93 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +1.7% above the current prices
Holdings read: SN, CVCO, ALLE, MAS, CSL
Recent rating changes among them:
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
  - ALLE: 2026-11-03 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - MAS: 2026-11-05 Argus Research: main, Buy -> Buy
  - CSL: 2026-10-13 Baird: main, Outperform -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -4.6% (-75.07M) over 7d | 1 month: -3.6% (-57.85M) over 32d
Shares outstanding: 15.15M | fund size: 1.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB/)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  State Street Materials Select Sector SPDR ETF (XLB) · -1.10% · -1.58% · 2.34% · 12.75% · 17.59% · 15.88% · 392.08%. Key Events. Baseline. Advanced...
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.tradingview.com/news/seekingalpha:26f764e59094b:0-weekly-etfs-eight-of-11-sectors-record-inflows-bitcoin-leads-outflows/)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXKGvBo5dOIVR5RHDXB-uBdqyvsGpP9Sf7QEp6C41D7AxDRSXwa4mjchktvt48UxcMFs2xFjqeMUrJyaC6rga4igsKTBk8MCXa-9B2PHck5LOg6hehXFrPdob9dcOizQ&gsessionid=rtlNgIGtmALmuPwl8dhoFO7nhczp8l49DLtU8yVYiBKG-uyo4PXLog)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [O-I Glass retreats 7% amid weakness across materials and packaging names (OI:NYSE)](https://www.google.com/goto?url=CAESsQEBxCJF1yPT2SqjzYe-Dpj5gF53qi2DxtruriDgj1Z_4Zm7oUajcax8-y8gxRRarQkMfA8f_K-qzVQjT5RFTR22M8kawKF02-o3xHEVzwlXSevlxivUAO5k_gFgiicyVBUU3Npx49-j43upu_rbjY3FDHyyIG1ArKaktVeiRd_AVS1kPlQZkcivrLfSUDD4tHBfl_0P3_Kbw_DFzBsM2BA71Wxpds7ohYBzZRXSRX2DGZo&gsessionid=rtlNgIGtmALmuPwl8dhoFO7nhczp8l49DLtU8yVYiBKG-uyo4PXLog)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  O-I Glass falls 7% to $4.45 as the XLB materials ETF drops nearly 2% and peers GPK, GEF, SLGN, BALL and CCK also trade lower.
- [BMO SIA Focused North American Equity Fund ETF Series (ZFN.TO) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZgHEIkXX0yOb9S22Hfwik0XVYFfme5NTqQLKzhyujR8oZJw3G4cZtQf4zN2l87dMkUaFTP99J4BNARXPHNz-I5NHCXPF83CWM_4nEuVHipqGDmcI6NA_aHMcrUQPd-xEVR2EeTpqrw&gsessionid=rtlNgIGtmALmuPwl8dhoFO7nhczp8l49DLtU8yVYiBKG-uyo4PXLog)  
  <sub>Yahoo! Finance Canada, 6 minutes ago</sub>  
  Find the latest BMO SIA Focused North American Equity Fund ETF Series (ZFN.TO) stock quote, history, news and other vital information to help you with your...
- [O-I Glass (OI) Shares Slide 7% as Materials and Packaging Stocks Sell Off](https://www.google.com/goto?url=CAESqAEBxCJF1yY5idMYeDcETtjb1_j1Te0IPQ3pCOCvGEoNjqaQbr6MFYY3FMHAxdchWPGhiy_7rMCq0JHo7ck4C20rErSJWBNTiNoHxdg9iWJ9p-BlzS8yeZRchHk8U9coNYekhJ4_MFCZmoqao0YGPReLS6oZTGfv_HeSntTInvam5Q4s1UQfN0TBS3KQxYaiyW9yfBKUF1Gs0amKqIVQTiP8hcf-QS593mQ&gsessionid=rtlNgIGtmALmuPwl8dhoFO7nhczp8l49DLtU8yVYiBKG-uyo4PXLog)  
  <sub>GuruFocus, 22 hours ago</sub>  
  Shares of O-I Glass Inc. (NYSE: OI) fell 7% in late-morning trading, extending a steep year-to-date decline as weakness spread through mat.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.74 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 51.30 (+0.9%), 50d 51.13 (+1.2%), 200d 51.15 (+1.1%); 50d below 200d
Momentum: RSI(14) 51.7 | MACD 0.092 vs signal 0.034 (histogram 0.058)
Returns: 1d +1.2% | 5d +0.3% | 1m -2.3% | 3m +1.9%
52-week range: 43.39 - 53.90 (now 79.4% of the way up)
Volatility: ATR(14) 0.97 (1.9% of price) | annualised 20d 23.4%
Volume: 0.22x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Natural Resources
What it holds: P/E 23.49 | P/B 2.81 | P/S 1.81 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +10.3% a year | beta to the market 0.72
Cost and size: expense ratio 0.08% | net assets 8.00B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Linde PLC 13.5%, Newmont Corp 6.1%, Vulcan Materials Co 5.4%, Ecolab Inc 5.3%, Sherwin-Williams Co 5.2%
Sector mix: Basic materials 82.3%, Consumer cyclical 17.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 35.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.65 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.5% above the current prices
Holdings read: LIN, NEM, VMC, ECL, SHW
Recent rating changes among them:
  - LIN: 2026-10-31 UBS: main, Buy -> Buy
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - VMC: 2026-11-09 Stifel: main, Buy -> Buy
  - ECL: 2026-10-29 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - SHW: 2026-10-29 RBC Capital: main, Outperform -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 71.92M | fund size: 3.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLC/)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  State Street Communication Services Select Sector SPDR ETF (XLC) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS,...
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.tradingview.com/news/seekingalpha:26f764e59094b:0-weekly-etfs-eight-of-11-sectors-record-inflows-bitcoin-leads-outflows/)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [8 Of 11 Sectors Fall In Tuesday Trading As Growth Leads](https://www.google.com/goto?url=CAESrAEBxCJF10I_d6TPXkZRY1UO77mvPLl0wYkwVY1U1VDQT3YEMSxFHUDHyLd255sBzmoHf_ueiNb75XZVnHikRik1BwF07o-8xOGq8ooX6LRHrqPd0qeHDmlXWLyyjmRwvD9eU4sLVLpBRB87CgQv6BVjeNAG5xxH54XjMGgKJU4qWhpSjDvAWJoRN2j2q4ed18AkxfXv4p377muhz3U9CZqZBFFZs19vPh4D06Ym&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Benzinga, 23 hours ago</sub>  
  Three sectors are higher and eight are lower in Tuesday's regular session, with growth sectors holding the top positions. The leaders are separated rather...
- [PAPI: Great For Diversification And Could Have Tailwinds In 2027 (NYSEARCA:PAPI)](https://www.google.com/goto?url=CAESpAEBxCJF1zlgZmxtwzpAHXc2zpwxR9klQRtDot_VCdtCnvTRd4Uk9H8wdLmSiSDlni7-8DY_vYpyWQ7X0Rylc3MpifFpgVsok0j2rYnDmCEoiLnv1QNHu8Nq_aXj40kxHuOjnfF7vCuoRdc4sHoVIcWJVD9NwT0BniMuo5AM5VprCjbMfsJuIfHpvwVcZwrvjD3i_6m75mlzmMoFcJU3XO-lpmzUMw&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  The Parametric Equity Premium Income ETF offers a 7.30% yield, with shares up 9.85% over the past year. PAPI combines dividend-paying equities with index...
- [TKO Stock: 11 Straight Green Days, Up 19%](https://www.google.com/goto?url=CAESngEBxCJF117gbp1afTIhHwA73s_P8MT2W4LkqLVuhhTj2eMgaweNM1On416sb6j_AfYJfhlVQw95TjNeXtJeyj0lPXoDJmPv5pj5cVS29FhhDvrusc7MnHOd7gTPkYV7_NmZnEJPeU_HH6dUwOUMwedtTB_Qt5pquPm6B7o4ASzutIIjRs2AXfN-d-dGaXBitUtWeJDhe-yIJLFSUfaUaA&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Trefis, 7 hours ago</sub>  
  Shares of TKO have closed higher in each of the last 11 sessions, a cumulative gain of 18.6%. That added about $2.4 billion to the company's market value,...
- [BNP PARIBAS EASY - ECPI Global ESG Blue Economy UCITS ETF USD Capitalisation (BLUSD.PA)](https://www.google.com/goto?url=CAESdAHEIkXX7B9MCjnPB07iTl2qJ9eWa4JE63up1EM1cK_vm2uV3GhgyrGL4_80vm82_a7Jcol4VnGWbLYjrdGVFctgXXxcdjmxvikau_fhFXoBbNgZNSYo_rFbHgZrmOFKW4XY_uZv0GSWouTQKPqQPlG1Hewg&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Yahoo Finance UK, 19 hours ago</sub>  
  BNP PARIBAS EASY - ECPI Global ESG Blue Economy UCITS ETF USD Capitalisation (BLUSD.PA). 14.37 -0.06 (-0.41%). At close: 8 December at 9:04:07 CET...
- [AT&T CEO Acknowledges Weaker Q4 Fiber Growth, Expects Better Volumes After Pricing Changes — T Stock Slides](https://www.google.com/goto?url=CAES4gEBxCJF14JufS1pOOwbNo7XpGx-RIJnUD1bPzFIBFf1khpDvF-eEm2qyHLNi5FrQamyGVI_Bh6vajM7kCDTPfCY_Q7nffq2UYgTh16f2FTq9J4WD_9qdZtYdu5ZQbOkp9EtXGEADMMdBFM6MhD1ooNxHRCa6nabMVGew1K21KWwcI5S774exVobzp24ssDEDf71B7Rk-KV1k3bBgnlpQWSkWfaPGzVsoAFtYVTgnCvawT0iA4GSeKYEfwvbgdaopVi5LzBKPeFpqZk1y_DLJEhtyDF8JQqXEQWJT90toJ6cG3Jh&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>TradingView, 22 hours ago</sub>  
  AT&T (T) CEO John Stankey acknowledged softer fourth-quarter fiber customer additions at the UBS Global Media and Communications Conference on Tuesday,...
- [Xtr.IE-MSCI Adv.Robo.+HumanoidR (XG11.MU) performance history](https://www.google.com/goto?url=CAEScwHEIkXX1jL8StvLsTbQXBcZES2aqNI9ebfXqN9MGrvy74EFhmewK4W88CvwJ9Ng9vb_VkJaxOqYe_eWkKj1IjxKvuB9ClgX8mVv64FhpG-2-ZKSMNELumKPbjDarJJP7WcSXA1B4wZy6FxD6xvX9N1CBhw&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  Current and historical performance for Xtr.IE-MSCI Adv.Robo.+HumanoidR on Yahoo Finance.
- [iS.V-iShs iBds Dec 36 T.C.ETF R (36IB.HA) holdings](https://www.google.com/goto?url=CAEScAHEIkXXr1KxOd2Cc-LAF0t_lmCfHstiYmJeTQElKEC227yTdGaJuXKZ9QO6WaJ31c0tJG11eSFUT9r0yHPrU_QPvDD4Ord4jYx67Jf0XBOllQkn7xtFlXIgVR2KthlvuHdNL6TFICQoIkPSO_Esd4c&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  View top holdings and key holding information for iS.V-iShs iBds Dec 36 T.C.ETF R (36IB.HA).
- [Allianzim U.S. Equity 6 Month Buffer10 Mar/Sep ETF (SIXP) Seasonal returns chart](https://www.google.com/goto?url=CAEScAHEIkXXJUnb_qz_mDeSrTlgUQGE3nh22cLNo3O-L7Cjl1LhiB5GyJP4OenxcO7a70y2ZSFF8jCTMhA3uSJgf4nLhUpPI8XQoehXpqGXL-S4o9HCzXzFjt8No4eoOHEauHg8esXkR0_TUm73jVb9X3k&gsessionid=R-YvOPj4f7imgWYIdbuoUXrbhMGkaT3SB5Hgc782RV7lLCcslOaaRQ)  
  <sub>Yahoo Finance Australia, 21 hours ago</sub>  
  Cboe US - Nasdaq Real Time Price • USD. Allianzim U.S. Equity 6 Month Buffer10 Mar/Sep ETF (SIXP). 33.63 -0.02 (-0.04%). As of 8 December at 11:54:33 am...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.94 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 107.36 (+4.3%), 50d 107.55 (+4.1%), 200d 111.58 (+0.3%); 50d below 200d
Momentum: RSI(14) 61.5 | MACD 1.169 vs signal 0.448 (histogram 0.720)
Returns: 1d +0.2% | 5d +1.2% | 1m +4.3% | 3m +0.4%
52-week range: 99.90 - 120.08 (now 59.7% of the way up)
Volatility: ATR(14) 2.32 (2.1% of price) | annualised 20d 26.7%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Communications
What it holds: P/E 15.80 | P/B 3.22 | P/S 2.20 | 3y earnings growth n/a
Yield: 1.3%
Three-year record: +17.5% a year | beta to the market 0.80
Cost and size: expense ratio 0.08% | net assets 22.51B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Meta Platforms Inc Class A 20.5%, Alphabet Inc Class A 10.6%, Alphabet Inc Class C 8.5%, AppLovin Corp Ordinary Shares - Class A 6.3%, The Walt Disney Co 5.8%
Sector mix: Communication services 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 51.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.44 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.1% above the current prices
Holdings read: META, GOOGL, GOOG, APP, DIS
Recent rating changes among them:
  - META: 2026-10-22 UBS: main, Buy -> Buy
  - GOOGL: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - GOOG: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - APP: 2026-11-06 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - DIS: 2026-10-16 Citigroup: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +4.4% (965.19M) over 7d | 1 month: -0.3% (-80.42M) over 32d
Shares outstanding: 204.79M | fund size: 22.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Oil Tanker Attacks Force USO, XLE ETFs to Face Critical Test - United States Oil Fund (ARCA:USO)](https://www.benzinga.com/etfs/sector-etfs/26/12/63990807/oil-supply-shock-vs-surplus-uso-xle-etfs-face-a-critical-test-as-tanker-attacks-rattle-markets)  
  <sub>Benzinga, 19 minutes ago</sub>  
  USO outflows and XLE inflows reveal diverging investor bets as oil tanker attacks and a global crude surplus threaten the rally.
- [SLB Wins New Chevron Contracts to Expand Venezuela Drilling](https://www.benzinga.com/markets/large-cap/26/12/63969856/slb-wins-new-chevron-contracts-to-expand-venezuela-drilling)  
  <sub>Benzinga, 20 hours ago</sub>  
  SLB secured new and extended well construction contracts to support Chevron's planned drilling expansion across three major assets in Venezuela.
- [Dow Jones Futures Fall; Trump Makes This Demand With Fed Rate Hike Ahead](https://www.google.com/goto?url=CAESrwEBxCJF18bJFDuYJwr3dJ6OVmzmhjFdjZjggxxj7hPviSIcudj1tC0OvhjnpGzQXd-EzA8X1HIm57rF6jp4AzKSRpDF8zS4rH_b_LwAv-0gY1ogWsRG3BDfe0URZXgni-rek6_o11rz5bWC0VNCpygaiJ0IfUDGwpOcyrBOMeFQJ-af-I1XLQw10gYHMRueMemhMyxlXzCudawMmNda7oZ7x_Yf1qt9fll8Fd_OgzDV&gsessionid=SuPjSH7NZH_b30doXqAyaUqx7M7AYbw-yXzWbP3kLhjf6bF2jP72gw)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures: The stock market indexes face key support and resistance. A Fed rate hike and, probably, Nvidia's 10-Q filing are on tap.
- ['Iran has no oil on the water' - Bessent warns Tehran of economic collapse](https://www.google.com/goto?url=CAESlAEBxCJF1yLWWra-9l6s52wrYdruOzbEH4f8V6u7MEyeQlKtwdiFkY6VPOY0cO9qScn9RNDkkFERX-ZGWO14OmhfwWWonnFLbcKOjsMil1MzttgFNojaM90NH1Nc6_sl7yHDFsgCk5nQv63Boh4AeU28xZp4zLZNsRPqUCveNnZtJLcu3oQjOWrqqvX3GSKUXyUM1_f5&gsessionid=SuPjSH7NZH_b30doXqAyaUqx7M7AYbw-yXzWbP3kLhjf6bF2jP72gw)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  U.S. officials say Iran has no crude oil on the water after 100 days of Operation Economic Outcast; Washington sanctioned 22 entities and 11 individuals.
- [Stocks Bounce But Watch These Levels With Fed, Nvidia News Ahead](https://www.google.com/goto?url=CAES0gEBxCJF17sGnIC1Jq87oHtRW8r8er8e_hJv7KaZBFgph6wxmNGCwuPXNNgNU3OrLFVkbvEWzcafG8gfLCeumEeiWTa_rz54J0h8Z7v_m12J3u0f2-5bT0zCsP2x5WipnzFK17jqtb6QZmxorIPl1Gnbb-7vaSpZFQL0tie0tiYH1kVdy1NLwWU_2Ut2Aj6RX7owqVVNYnti7l_aD_xTJ2ZLREiTfofssh2bS9iZoTcaw6VlajczAF1Zc1_Biruswc0cLfAK9vXqxZxJmN0xONBIohI&gsessionid=SuPjSH7NZH_b30doXqAyaUqx7M7AYbw-yXzWbP3kLhjf6bF2jP72gw)  
  <sub>Investor's Business Daily, 18 hours ago</sub>  
  Dow Jones futures: The stock market indexes face key support and resistance. A Fed rate hike and, probably, Nvidia's 10-Q filing are on tap.
- [Chevron (CVX) Sees $30.9 Million in Net ETF Buying on Dec. 7](https://www.google.com/goto?url=CAESmQEBxCJF13KPwLWFnHsHV26f-ekiMHf9uQfrN7xO6A2Rq12u6b8SelnrzESwWy-KnENnMuSG0_EX001HeYUnMoV8mVo9F3s2I1I8yDHSulAUxOrbC48qcsqVM77QK6ZlgGs6UGWJlExFgEPL0n_WFtnbmqs1_btuSIeTo9J-qVrmV6M946fCJ8-fXxrMWwjCvTC2k728dU6K1KU&gsessionid=SuPjSH7NZH_b30doXqAyaUqx7M7AYbw-yXzWbP3kLhjf6bF2jP72gw)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETF activity drove $30.9 million in net buying of Chevron (CVX) in Monday's session, as 39 ETFs added shares against 16 that sold. The buying extended a…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 63.01 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 62.41 (+1.0%), 50d 64.45 (-2.2%), 200d 60.20 (+4.7%); 50d above 200d
Momentum: RSI(14) 49.7 | MACD -0.430 vs signal -0.689 (histogram 0.258)
Returns: 1d +0.6% | 5d -1.0% | 1m +1.7% | 3m -3.0%
52-week range: 43.81 - 70.02 (now 73.3% of the way up)
Volatility: ATR(14) 1.25 (2.0% of price) | annualised 20d 20.7%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Equity Energy
What it holds: P/E 13.71 | P/B 2.40 | P/S 1.58 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +19.1% a year | beta to the market -0.04
Cost and size: expense ratio 0.08% | net assets 39.19B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ExxonMobil Holdings Corp 23.6%, Chevron Corp 18.5%, ConocoPhillips 7.4%, Phillips 66 4.4%, Marathon Petroleum Corp 4.4%
Sector mix: Energy 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Petrol: 218.8 million barrels, +1.1 on the week (a build), 58% percentile over 52 weeks
  Diesel: 106.8 million barrels, +1.2 on the week (a build), 46% percentile over 52 weeks
  Natural gas: 3,834.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 58.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.09 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.9% above the current prices
Holdings read: XOM, CVX, COP, PSX, MPC
Recent rating changes among them:
  - XOM: 2026-11-12 Bernstein: main, Outperform -> Outperform
  - CVX: 2026-11-12 Bernstein: main, Market Perform -> Market Perform
  - COP: 2026-11-12 Bernstein: down, Outperform -> Market Perform
  - PSX: 2026-11-04 Citigroup: main, Neutral -> Neutral
  - MPC: 2026-11-05 Piper Sandler: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 186.42M | fund size: 11.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Dow Jones Futures Fall; Trump Makes This Demand With Fed Rate Hike Ahead](https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-stocks-bounce-fed-rate-hike-nvidia-10-q/)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures: The stock market indexes face key support and resistance. A Fed rate hike and, probably, Nvidia's 10-Q filing are on tap.
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.tradingview.com/news/seekingalpha:26f764e59094b:0-weekly-etfs-eight-of-11-sectors-record-inflows-bitcoin-leads-outflows/)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [Daniel Loeb Increases Ares Bet as Firm Maintains Strong Fundraising Outlook](https://www.google.com/goto?url=CAESwQEBxCJF1zgEDcUY2ZLlRiFUaPxh-1GkbSrTRkapzSS8TsUjoAb59fjCX6RdUlVDG25jz64mvhTzjOV5jz2LBsL1Z0ScdUNwBLz_PRoO66RIbd2kBbJZ3uFUZiEQQy2l6BiVC349WN7PsO38cwGpP7zMCMoRr6iiPVYjgu0c-Rlva0U8L8ysZ8lJPQpU2YhZDkG_DbLWzV6TW85Yp3I-DKk8Lpx1GvyDXJsVE7JdVv4mvqRxKcydbPqsRAtbboq5eUtw&gsessionid=olUUpQes8O9Jczv4clT5tKdK3RT6rcbP3JDuvs1S2uD2EJdBLxezBw)  
  <sub>Benzinga, 15 hours ago</sub>  
  Daniel Loeb's Third Point increased its Ares Management stake 209% in Q3, raising holdings to 1.16 million shares valued at approximately $135 million.
- [Stocks Bounce But Watch These Levels With Fed, Nvidia News Ahead](https://www.google.com/goto?url=CAES0gEBxCJF13WHDIZHa_bbzHTeQRXRleuw9CJzB3qScibvpoyjT4S_FgiR5L1CNTqDvKBLvH-BLW5vXFHCe1UFeaTBc8yGADxzEU1ViRk1QmLlvCN7WiVGRzYzR85VJna6GgLNj-x94boOlbqsux_bEGYtKlA3dkwIeekl1yTfbkX047oeBlYUKIOiR-tyu0eBSVFrNidvzHWL4fhyJruEs4FKKeQHQbJoml447Tpb_juz3CtCe2QfguCZ52RQftEQpk1eFXe9n6boZH77zY9KtsdvRkQ&gsessionid=olUUpQes8O9Jczv4clT5tKdK3RT6rcbP3JDuvs1S2uD2EJdBLxezBw)  
  <sub>Investor's Business Daily, 18 hours ago</sub>  
  Dow Jones futures: The stock market indexes face key support and resistance. A Fed rate hike and, probably, Nvidia's 10-Q filing are on tap.
- [ETFs Are Net Sellers of JPMorgan Chase (JPM) on Dec. 7](https://www.google.com/goto?url=CAESlQEBxCJF1_8WttFBTZgImZfFrgV26z33qN8EhXknEw7Uk-EPzxYHrIUa8L3ouMRfepMpUe6-kmWAXiuqkdtd4Ys8avKf7XYhZEZD3UF5NR4LfSRTb07K3u5NFzVbu88pqn2ag48NCa6gPtUe1ho_3rjYvu1j7SZVY0rsboDyq07ZwQRntXb157srLGtjqxWMbPqc3Vu0sA&gsessionid=olUUpQes8O9Jczv4clT5tKdK3RT6rcbP3JDuvs1S2uD2EJdBLxezBw)  
  <sub>GuruFocus, 3 hours ago</sub>  
  On Monday, 37 ETFs were buying JPMorgan Chase (JPM) versus 17 selling, but the sellers moved larger amounts, making ETFs net sellers by $63.3 million…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.76 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 56.81 (-0.1%), 50d 56.16 (+1.1%), 200d 54.26 (+4.6%); 50d above 200d
Momentum: RSI(14) 51.0 | MACD -0.024 vs signal 0.025 (histogram -0.050)
Returns: 1d +0.7% | 5d -0.8% | 1m -2.1% | 3m -0.2%
52-week range: 47.81 - 59.20 (now 78.6% of the way up)
Volatility: ATR(14) 0.88 (1.5% of price) | annualised 20d 16.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Financial
What it holds: P/E 16.15 | P/B 2.41 | P/S 3.40 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +17.9% a year | beta to the market 0.57
Cost and size: expense ratio 0.08% | net assets 53.62B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Berkshire Hathaway Inc Class B 13.3%, JPMorgan Chase & Co 10.7%, Visa Inc Class A 9.1%, Mastercard Inc Class A 6.7%, Bank of America Corp 3.9%
Sector mix: Financial services 98.1%, Technology 1.6%, Industrials 0.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 43.8% of the fund by weight
Ratings by weight: buy 69.5% | hold 30.5% | sell 0.0% (mean 2.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.7% above the current prices
Holdings read: BRK-B, JPM, V, MA, BAC
Recent rating changes among them:
  - BRK-B: 2026-10-22 UBS: main, Buy -> Buy
  - JPM: 2026-11-02 UBS: main, Buy -> Buy
  - V: 2026-11-11 Bernstein: main, Outperform -> Outperform
  - MA: 2026-11-11 Bernstein: main, Outperform -> Outperform
  - BAC: 2026-11-02 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 883.44M | fund size: 50.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Investors Looking to XLK for Broad Tech Exposure Should See This First](https://247wallst.com/investing/etf/2026/12/09/investors-looking-to-xlk-for-broad-tech-exposure-should-see-this-first/)  
  <sub>24/7 Wall St., 48 minutes ago</sub>  
  The XLK ETF looks like a diversified play on technology, but a handful of big tech stocks quietly run the show.
- [Should You Invest in the Invesco S&P 500 Equal Weight Industrials ETF (RSPN)?](https://finance.yahoo.com/markets/stocks/articles/invest-invesco-p-500-equal-102001201.html)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Designed to provide broad exposure to the Industrials - Broad segment of the equity market, the Invesco S&P 500 Equal Weight Industrials ETF (RSPN) is a...
- [India plans SAIL stake sale of up to $462M, CNBC-TV18 Reports (XLI:NYSEARCA)](https://www.google.com/goto?url=CAES3QEBxCJF14i5iQFzCyKDi6lB8pGT_sFRVhr1Bul_Ci4AmnuTCw6OYdCZKTd6_kW94VKiOAP5QO2rQvnOHW-WyTx-ZNlmgqJDultCqDZpuafaRHRgv7Ql1enwpAHzjmo4wZZt8BdrLBG81sdJFF_JQfDmoXvLAF8Py7vxXt7vRbOBPqZiLGkyrcjxEtiYeKoc_Tn6_J91etxLtmKHn0HkM8SkIA8C_krN5v8fxuJA-EoVxxPhlddf04qipUVd7UiMzTmJrZkzUbAYAo5g7WVnrUisKOsPrNKe9fLqTr7bVA&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>Seeking Alpha, 38 minutes ago</sub>  
  CNBC-TV18 reports India is preparing to sell up to 42.79 billion rupees of Steel Authority of India shares at a 148-rupee minimum price.
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.google.com/goto?url=CAESwQEBxCJF16zp2FOYLw7KINcEeNrBFfq0Pj_Y-uta_qsEkvEostNqTAQC3J9hp1muOg-2cfIK58RQ5vtcHBa9Fad7f9QgNER2H8p4JZIxntghZFECsKp_jaTbWP4RdQQiFeeGuJZ93pysQuwcTGhL9_wlss2NFPepGMbKbWhDIgCu6S2D9evksiCoiD_IlnwBrFfqTrFdg87zkWqvmlOKcjZQ7LQAbKlE9lI9bEFueL9smWWrfsE22NNB7omB_blX8XmL&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [Understanding Momentum Shifts in (XLK)](https://www.google.com/goto?url=CAESsAEBxCJF10_-WH2B69J1XvJSxKpDNahyJYuuxiTI5Oj0wCydnyMx1YRVpy0S6UMfNOPhZjMxJfNSDd7xwNZoPNcXD5sCrMCKUR8EylMNPY0nTYgFmfO8NiCJzxcL2lnobHwLCY72n5K80v5IrVJOPNhu1XXAPRYJH-kjqaHxyDlJDJPr3ygwBxI_6OeZgb6Ac0G5IGqFDlvUi1H8LOzMovczHyvDcRPbPhtko82EPBatrQ&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>Stock Traders Daily, 5 hours ago</sub>  
  Price-action only: Technology Select Sector Spdr Etf (XLK) movements set the tone for institutional models. Understanding Momentum Shifts in (XLK)
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXbLs06Dd3jTTqvVIpYV6kEzky9Dx9Ox7XULxX76My273WMX6Dq-ws6x3dmUO4lvCf1DlC1PjeFiD81Hj8D6ei6wwejex4sw3Ls3I-Y4jNGFonNNML8WTQWrznRcrcvQ&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [Cloudflare, Nebius Join Forces to Support Enterprise AI Growth](https://www.google.com/goto?url=CAEStgEBxCJF1_lDpzyMuO5YQe8bX7itJVxyDXjtCHkeEYdAT38Yp_S-_HlBL1Q9KuFV-vkwTtUC6hMWl_vOAWDzP80vE-EhEZM2-gi2PhBCFeQQPCFjE8hk75xB5QrLaub9d3u9f6FjbjXOiJ_rbmmnaJXFuQ0ERKb4QZKbu7TelRlK65Mmv0X6eaZqWNQu97nmPn_gHg53CysGl2wrBpSXgCHEunyMGNxHdaxtfvsit28GJBX2DKmIIw&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>Benzinga, 20 hours ago</sub>  
  Cloudflare and Nebius are partnering to help enterprises deploy and operate secure, reliable AI applications at scale using combined infrastructure and...
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXvIMsMKs88gpz5G6MWqjQtZdTHTr3UAKFNV_uwBcm9IcOTpknjg4WAiNnczAcDr5sXwmrI5SnKESuCci2opy4Dv61tEREKuCQROzi8RFbyeMz3xBSuBbY2GRnz7ffHQ&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Hub Group slides 8% to a new 52-week low (HUBG:NASDAQ)](https://www.google.com/goto?url=CAESkQEBxCJF1yszqQdnFeMxN4GkPeBO4_nXTkMpeonCG0LWU0rvFfrLlvPXk_-7PXu0MLchqk6cCJMVTWzjywpKzb0osKq6Pp_LIbNjiV3w8vzr6Xg5jiJr8iPkxmokqCdio9zl27osZHXxn8epXod8vTGoUGHTjpGVT7fwUANpU5KYkB7MGQDkhMYrg9Dw-mB1wdJG&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Hub Group shares fall 8% to $19.86, below their prior 52-week low of $20.52, while transportation peers slip 1% to 2%.
- [Hub Group (HUBG) Hits 52-Week Low at $19.86 as Transport Stocks Slide](https://www.google.com/goto?url=CAESowEBxCJF1zxB5B5HpDKfX6-H7FlbpNMj4favTUPYNeLnQc3s7GyJITYLWVNTFCeedx8EUZbJKkjkdOuIj_bCX9H6nnTwa7-dpZTIiMW_9OiLDcZzsJyrdI7QGZu_xHmv1icSbyP1p_ZAj7v3WQFFCkP8yEM-FIQyLDSSJEANhQy2ARQChk8ciLD1zOxsSyu0tqiQyN1602olDVonJeuopWemPmpF&gsessionid=1z31kcG-9ic1YpfPd-Q20LSztDUOwwkbbF2NGexjWjzjCV5AzBfd8g)  
  <sub>GuruFocus, 22 hours ago</sub>  
  Shares of logistics provider Hub Group (HUBG) fell roughly 8% in early trading to a fresh 52-week low of $19.86. For income-focused invest.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 168.24 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 166.37 (+1.1%), 50d 167.36 (+0.5%), 200d 172.86 (-2.7%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD 0.385 vs signal -0.079 (histogram 0.465)
Returns: 1d +0.9% | 5d -1.5% | 1m -0.4% | 3m -1.4%
52-week range: 153.26 - 186.51 (now 45.1% of the way up)
Volatility: ATR(14) 3.26 (1.9% of price) | annualised 20d 25.8%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Industrials
What it holds: P/E 26.34 | P/B 6.32 | P/S 2.85 | 3y earnings growth n/a
Yield: 1.1%
Three-year record: +17.0% a year | beta to the market 0.97
Cost and size: expense ratio 0.08% | net assets 30.36B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: GE Aerospace 6.5%, RTX Corp 5.1%, Caterpillar Inc 5.0%, GE Vernova Inc 3.9%, Union Pacific Corp 3.4%
Sector mix: Industrials 92.7%, Technology 6.7%, Basic materials 0.4%, Consumer cyclical 0.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 23.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.73 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.0% above the current prices
Holdings read: GE, RTX, CAT, GEV, UNP
Recent rating changes among them:
  - GE: 2026-10-21 UBS: main, Buy -> Buy
  - RTX: 2026-10-21 UBS: main, Neutral -> Neutral
  - CAT: 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - GEV: 2026-11-11 JP Morgan: main, Overweight -> Overweight
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 136.63M | fund size: 22.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Investors Looking to XLK for Broad Tech Exposure Should See This First](https://247wallst.com/investing/etf/2026/12/09/investors-looking-to-xlk-for-broad-tech-exposure-should-see-this-first/)  
  <sub>24/7 Wall St., 47 minutes ago</sub>  
  The XLK ETF looks like a diversified play on technology, but a handful of big tech stocks quietly run the show.
- [Understanding Momentum Shifts in (XLK)](https://news.stocktradersdaily.com/news_release/23/Understanding_Momentum_Shifts_in_XLK_120926092602_1796826362.html)  
  <sub>Stock Traders Daily, 5 hours ago</sub>  
  Price-action only: Technology Select Sector Spdr Etf (XLK) movements set the tone for institutional models. Understanding Momentum Shifts in (XLK)
- [iShares Expanded Tech-Software Sector ETF (IGV) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXX9SbAKGNC463jpeitjENWC2C_5NKSg4manNzji2NwKmGRgn_S_ld0vEXPO8WodXzYEhLkt4l8HRBMqVgn9FmURhqMuCCYah3zjDOT7MbSk8_wvxL7b3Am6ZPnjPjL&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Yahoo Finance Singapore, 8 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.google.com/goto?url=CAESwAEBxCJF17iP546fVmnqk5ajtJnxF7W3rog2uMLlpyUEP3MekVLWJROc2fJBZ6CGEL0k9aDC15ivx606-rEBfhkmxie9KBEpwIHG26twAXIaE4zMpT7d78EDhx0UCYjbRbgtSGpcATLHAZBfhGkidcXEhlB6RdST8HGE--assMYIrPqDYg92Ge-z_F4zI2izaq5uHOFJuwVAFaJV7OgsqpEF_e3C4p8smXXoukLMBeDUt03xp2WvwdhJHd2Dosipvs0&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [Cloudflare, Nebius Join Forces to Support Enterprise AI Growth](https://www.google.com/goto?url=CAEStQEBxCJF12kGvsPcqVRoZjwATQEYN81y03UKYT9iCvn73PRGTJ40idJ8jgSOQtLRDVjDs1NEK9t2Aur6SUWBoE3O6ECkA0-V8kqlkmYroJPlhaZPGwpVJ-I9GgXLUdSyulHRL0Dq8r2irFuFUgpLf-ewUnzASrTpj6bSkh1HljPidgyNiBcwIeF5zr6MtDy5fn1DS3K55yHfNnLXDzeSL09dwOdkATrjhr3jUuanCQg9QvRoKjjR&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Benzinga, 20 hours ago</sub>  
  Cloudflare and Nebius are partnering to help enterprises deploy and operate secure, reliable AI applications at scale using combined infrastructure and...
- [Snowflake climbs 8% alongside tech peers (SNOW:NYSE)](https://www.google.com/goto?url=CAESiAEBxCJF14Nu2vBrSxLyf7zRUWVuVPkxTjo3IBeDkclXHRUtMp-wYuYGf7qly9ZJAMYYLGj_zBkyfc9SqRFJ229V7kgveZ0sLv0jF-iaYX0mUxkt3xyOHeHGT1jVnh3yhcxZ39RJRNSaXcJ4fSaLBBrk0XHviPsfQAmozry8HbL24kJfKsFT4O6b&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Snowflake (SNOW) shares advanced 8% on Tuesday, moving higher alongside a rally across technology stocks. The stock traded at $306.34 in morning action,...
- [What's Going On With Credo Technology Stock Tuesday?](https://www.google.com/goto?url=CAESqgEBxCJF18E3CSatjUKSy9ZuZAhgAUIAW_FbBZw-52EcbJ13K9fnD7SwIzjrKHHDtUw2eW1PxrfCmc0Agae06NJoPdLA-S4RmiDrbNvPcdWrGwEUfIB1VwDPteya5Jj6B3UZ0xzqLP87Ln2b4-ukcBr8DezTDcmkKMgpNzgFJIbYWbw_A_k2GRHv6yacXuhbtyoeVTjZAtlYB-P7sBfKTin3RjVJh3B8tZKt-Q&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Benzinga, 20 hours ago</sub>  
  Credo stock falls nearly 5% after Marvell launches rival AI active electrical cables. See technicals and analyst targets.
- [Why Is Applied Digital Stock Falling Tuesday?](https://www.google.com/goto?url=CAESpgEBxCJF18SFfFlU30RNGym1PY9MLd0_BDX38LhAGePAQPL2wvg8GpNloSFq1CYmDKL2nhVnDKLaBDYbsVYubDObq4ZJnr2tttIwwLUg5jak3XIXWJ02FfgnHf7dnoevjVboqgEGIBAkXjGpYDxlQOBuj94NueUh7_9nQFsiQAQ84C5JAEbC5NLtANdyDYcqJ1TF3FvKknWWouchmIKFHgPhdnaiTwSI&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Benzinga, 20 hours ago</sub>  
  Applied Digital stock slips nearly 2% after unveiling a $1.49B debt offering to fund its 150MW Delta Forge 1 AI data center.
- [What's Going On With Intel Stock Tuesday?](https://www.google.com/goto?url=CAESmgEBxCJF19iu3SkHYFYVU6tDq5x-nzjpdSOIX8fg7LD2cgpSoIchdk9fixyyZNo0PDG5p2SdYPYMg0bucKl148hNIDnrX4L5rwsC1nGdH_-qd9URIDu5oFZTxDCPgzlcaHFnjYLt9jWVFBCEm8oKnSrSTCVQ9Vmxn8Hgquo01xLrQXz54Yimg39Q8dZ__qgy1pwFQpbzopmU_haI&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Benzinga, 21 hours ago</sub>  
  INTC trades below key moving averages despite improving MACD momentum. Here's what the technicals say ahead of earnings.
- [Why Is D-Wave Quantum Stock Falling on Tuesday?](https://www.google.com/goto?url=CAESqAEBxCJF1-8zvTBmzKwN0EDqhoatNFBuddBAZpNbiUAb667vDk_v1cZW7QdLzsDhYrfH7Vwnnek5s9TlwuBH8yhK2K6UUV6pPTbxTc9KiAV5Orle5doP7SJ88BBpkiKvV5u_-RyPZ8KovwvRUbgc_wAOEpgpT1KTfKBEzFUtfsgk9P5yZzgq9UkDACceel_T0h_NHngnH2DkDg1sUTvRYdTfRegHy1u_wHM&gsessionid=CabHVD7fpYnISoBB-11dV-hSJWwf0ED4jDL3S_P2CNIJ7pQQ8VYM1A)  
  <sub>Benzinga, 23 hours ago</sub>  
  D-Wave Quantum Inc. (NYSE: QBTS) stock fell on Tuesday amid profit-taking and small-cap weakness, despite announcing a deal to acquire Davidson...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 160.01 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 162.57 (-1.6%), 50d 177.12 (-9.7%), 200d 172.51 (-7.2%); 50d above 200d
Momentum: RSI(14) 43.5 | MACD -4.304 vs signal -5.078 (histogram 0.774)
Returns: 1d +0.3% | 5d -2.5% | 1m -6.4% | 3m -13.6%
52-week range: 127.50 - 202.00 (now 43.6% of the way up)
Volatility: ATR(14) 5.60 (3.5% of price) | annualised 20d 53.2%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Technology
What it holds: P/E 24.93 | P/B 9.29 | P/S 7.19 | 3y earnings growth n/a
Yield: 0.5%
Three-year record: +20.1% a year | beta to the market 1.64
Cost and size: expense ratio 0.08% | net assets 110.05B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Apple Inc 17.4%, NVIDIA Corp 12.4%, Microsoft Corp 12.2%, Broadcom Inc 5.2%, Advanced Micro Devices Inc 4.3%
Sector mix: Technology 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 51.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +38.7% above the current prices
Holdings read: AAPL, NVDA, MSFT, AVGO, AMD
Recent rating changes among them:
  - AAPL: 2026-11-11 China Renaissance: up, Hold -> Buy
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - MSFT: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -4.4% (-5.21B) over 7d | 1 month: -4.3% (-5.02B) over 32d
Shares outstanding: 699.83M | fund size: 111.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.tradingview.com/news/seekingalpha:26f764e59094b:0-weekly-etfs-eight-of-11-sectors-record-inflows-bitcoin-leads-outflows/)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [Encryption Fears Treat Crypto and Bank Stocks Very Differently](https://ca.investing.com/analysis/encryption-fears-treat-crypto-and-bank-stocks-very-differently-200629799)  
  <sub>Investing.com Canada, 5 hours ago</sub>  
  Market Analysis by Lance Roberts covering: State Street® Consumer Staples Select Sector SPDR® ETF, State Street® Health Care Select Sector SPDR® ETF,...
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXVzqgrolt0YbWV8YjAde_PZ4Mx-d49fAIlP6E-UAk0ywDZshRj2bjd_NQQvPbjLi6ClVsano_QmrlQRCfb7sWaHNrzErImbo2KfympVSpCTEi7O6SczR1diGrX06A&gsessionid=UobrH3WFmSuFmMSlIUdme3NH8v-1z8GHrd0WJ-L-ae1AyOSNP0l2yA)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Meet the Dividend Stock I'm Putting My Last $1,000 of 2026 Into](https://www.google.com/goto?url=CAES0QEBxCJF17aOR4EPkb4GeacvTPp6vevuM7wiWld71mph4nK0MDUo-Cy9t-lRDw6qeuJlD6MYWBEohFC4z4KXvI8LbxIK40sPnZ895sl5urDUIGGouqjdEvTwSC5QE2Dye4Ceki84HqSwYUvYgljQNNdC-k83Gv-xbEUdVayRDg5lYz_F1sxEE--zSIZL0T0Of8oW3P_EgXrAN1VCWHxMxNaT0OIuzXRnVHlxOxeZdoMvTGgIZW-AxhJ47mF33HVXCxF4x1ITF4nWh08ierir0_-RrQ&gsessionid=UobrH3WFmSuFmMSlIUdme3NH8v-1z8GHrd0WJ-L-ae1AyOSNP0l2yA)  
  <sub>The Globe and Mail, 16 hours ago</sub>  
  When Warren Buffett passed away last week, investors were reminded of much of the Oracle of Omaha's sage wisdom, including the point that it's incredibly...
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXGi-Klo68uaN3dqDYOEBoXA7kMx-N5Gf_-Xvqh7VFYTFPKnR1HM4DWB747uxtcb8BAPyNyV-YPw1C9LrgipNuDooNx4LgjGoKlT3i9cCjOIhNGaz-O2d0e96G0dD-&gsessionid=UobrH3WFmSuFmMSlIUdme3NH8v-1z8GHrd0WJ-L-ae1AyOSNP0l2yA)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [Biotech Week Ahead: XLV Beats The Market — Here Are The Stocks, Readouts And Events To Watch Next](https://www.google.com/goto?url=CAESvAEBxCJF17MgdJ2YFrUVJA1R1H9QXHj-XctTfHtdlvqcasSF7RhfMS9ireVguSY57y9JTBtNVlV1VpAOCw8g0oexYl29d5CvNtLgEbQchd2WlFJBO5Sz2DCVhPYzo5XUdijQd6I5HeJ8pyqp8vb9t7q9eqJq53Mns1Ko6BkP2owgRZ4VpLUIKOSTh6x_c-FuEJGJYbxujL3Xm1D9-yoY_HzORDPrAsAZV5XeWE-91s95xiOO6W0p9JA4Y0PhCA&gsessionid=UobrH3WFmSuFmMSlIUdme3NH8v-1z8GHrd0WJ-L-ae1AyOSNP0l2yA)  
  <sub>Stocktwits, 14 hours ago</sub>  
  The Health Care Select Sector SPDR Fund (XLV) gained 1.8% last week, outperforming the broader market and biotech ETFs. Sellas Life Sciences (SLS) will...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.73 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 91.58 (+0.2%), 50d 88.56 (+3.6%), 200d 85.23 (+7.6%); 50d above 200d
Momentum: RSI(14) 54.9 | MACD 0.833 vs signal 0.984 (histogram -0.151)
Returns: 1d -0.3% | 5d +0.1% | 1m +0.9% | 3m +10.4%
52-week range: 76.62 - 92.68 (now 94.1% of the way up)
Volatility: ATR(14) 1.35 (1.5% of price) | annualised 20d 14.5%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Consumer Defensive
What it holds: P/E 26.18 | P/B 4.97 | P/S 1.45 | 3y earnings growth n/a
Yield: 2.4%
Three-year record: +12.4% a year | beta to the market 0.35
Cost and size: expense ratio 0.08% | net assets 16.07B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Walmart Inc 11.5%, Costco Wholesale Corp 9.5%, Procter & Gamble Co 8.0%, Coca-Cola Co 7.4%, Philip Morris International Inc 5.7%
Sector mix: Consumer defensive 97.2%, Consumer cyclical 1.5%, Financial services 1.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 42.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.76 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +5.7% above the current prices
Holdings read: WMT, COST, PG, KO, PM
Recent rating changes among them:
  - WMT: 2026-11-12 BTIG: reit, Buy -> Buy
  - COST: 2026-11-11 Bernstein: main, Outperform -> Outperform
  - PG: 2026-10-26 Barclays: main, Equal-Weight -> Equal-Weight
  - KO: 2026-10-28 Freedom Broker: main, Hold -> Hold
  - PM: 2026-11-03 Stifel: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 210.17M | fund size: 19.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Precision Trading with Utilities Select Sector Spdr Etf (XLU) Risk Zones](https://news.stocktradersdaily.com/news_release/34/Precision_Trading_with_Utilities_Select_Sector_Spdr_Etf_XLU_Risk_Zones_120926093003_1796826603.html)  
  <sub>Stock Traders Daily, 5 hours ago</sub>  
  Price-action only: Utilities Select Sector Spdr Etf (XLU) movements set the tone for institutional models. Precision Trading with Utilities Select Sector...
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB/)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [HNDL: Diversified ETF With 7% Payout But Shrinking Price (Upgrade) (NASDAQ:HNDL)](https://www.google.com/goto?url=CAESqgEBxCJF1_p8vn_btGMXxVGLC5gLKhHiS2MQGtCxEW8ihjndInzwN_jyT-EZvn--f3vQnfaw9KneaNxb8tlxAZaMWZLpNdNTwp515Y_-oCKcaS_mljSFFKX6C5JfHT62BH7YkiXH8ZDVHAox0E1k0fGoZg2KNN0RZYbjNcUW9F2NJWrvIpbzeAOxJab3TR7cEfDYqJStrnch1FV5HEFztGGO5ShIXo3If4w5zw&gsessionid=5OMu7O2FTGcmWfeeugrkS7H9PBAZZdcjbIbewv4Dzc3tPTKfhIwong)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The Strategy Shares Nasdaq 7HANDL Index ETF is upgraded to a "Sell" as uncertainty favors diversified income.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.76 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 43.76 (+0.0%), 50d 42.75 (+2.4%), 200d 44.24 (-1.1%); 50d below 200d
Momentum: RSI(14) 52.7 | MACD 0.312 vs signal 0.352 (histogram -0.040)
Returns: 1d +0.1% | 5d -1.7% | 1m -0.1% | 3m +2.9%
52-week range: 39.25 - 47.73 (now 53.2% of the way up)
Volatility: ATR(14) 0.56 (1.3% of price) | annualised 20d 12.6%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Utilities
What it holds: P/E 18.12 | P/B 2.15 | P/S 2.68 | 3y earnings growth n/a
Yield: 2.8%
Three-year record: +15.0% a year | beta to the market 0.31
Cost and size: expense ratio 0.08% | net assets 23.27B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: NextEra Energy Inc 13.0%, Southern Co 8.0%, Duke Energy Corp 7.5%, Constellation Energy Corp 5.8%, American Electric Power Co Inc 5.1%
Sector mix: Utilities 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 39.3% of the fund by weight
Ratings by weight: buy 79.7% | hold 20.3% | sell 0.0% (mean 2.05 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.3% above the current prices
Holdings read: NEE, SO, DUK, CEG, AEP
Recent rating changes among them:
  - NEE: 2026-10-23 Barclays: main, Equal-Weight -> Equal-Weight
  - SO: 2026-10-22 HSBC: init, ? -> Buy
  - DUK: 2026-10-22 HSBC: init, ? -> Hold
  - CEG: 2026-10-30 Morgan Stanley: main, Overweight -> Overweight
  - AEP: 2026-11-02 Barclays: main, Equal-Weight -> Equal-Weight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 163.27M | fund size: 7.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.tradingview.com/news/seekingalpha:26f764e59094b:0-weekly-etfs-eight-of-11-sectors-record-inflows-bitcoin-leads-outflows/)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [Encryption Fears Treat Crypto and Bank Stocks Very Differently](https://ca.investing.com/analysis/encryption-fears-treat-crypto-and-bank-stocks-very-differently-200629799)  
  <sub>Investing.com Canada, 5 hours ago</sub>  
  Market Analysis by Lance Roberts covering: State Street® Consumer Staples Select Sector SPDR® ETF, State Street® Health Care Select Sector SPDR® ETF,...
- [Eli Lilly (LLY) Sees $50.0 Million in Net ETF Selling on Dec. 7](https://www.google.com/goto?url=CAESnQEBxCJF17hXhjcdrS7KoSYdhmIsZerlnGqC9doMMX1m2VEoX_e_4Nn5Xz-xgS5wzIWWNDeuxO1imibMgoEujBn1S_cnhxt-UwH1uGYN2gOsE-8OHfdbSb6RiHrgud7wlR2m2xfV4SwcoipF0lOMftO3du4lF-NC0Zd2LPdH5VcKYVPIDA4eU2GsWi2drAhdLn58xoEbEBSXecBkxHcS&gsessionid=7PF8zN00-uM-rWeswEcJPOHSMxtaQb4iHVvq_W-RfZi6v_CPZxnbWw)  
  <sub>GuruFocus, 3 hours ago</sub>  
  On Monday, 45 ETFs were buying Eli Lilly (LLY) shares versus 16 selling, yet ETF activity still produced $50.0 million in net selling because more funds…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 185.62 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 183.93 (+0.9%), 50d 179.97 (+3.1%), 200d 162.47 (+14.3%); 50d above 200d
Momentum: RSI(14) 56.1 | MACD 1.007 vs signal 1.017 (histogram -0.009)
Returns: 1d +0.3% | 5d +1.0% | 1m -1.4% | 3m +12.0%
52-week range: 142.84 - 189.66 (now 91.4% of the way up)
Volatility: ATR(14) 3.18 (1.7% of price) | annualised 20d 20.1%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Health
What it holds: P/E 31.36 | P/B 5.05 | P/S 1.77 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +13.9% a year | beta to the market 0.39
Cost and size: expense ratio 0.08% | net assets 47.36B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Eli Lilly and Co 16.8%, Johnson & Johnson 9.8%, AbbVie Inc 7.7%, Merck & Co Inc 5.3%, UnitedHealth Group Inc 4.8%
Sector mix: Healthcare 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 44.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.73 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.7% above the current prices
Holdings read: LLY, JNJ, ABBV, MRK, UNH
Recent rating changes among them:
  - LLY: 2026-11-09 Jefferies: main, Buy -> Buy
  - JNJ: 2026-10-16 Wells Fargo: main, Overweight -> Overweight
  - ABBV: 2026-11-02 UBS: main, Neutral -> Neutral
  - MRK: 2026-11-02 Freedom Broker: main, Hold -> Hold
  - UNH: 2026-10-27 Wells Fargo: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -4.6% (-2.28B) over 7d | 1 month: -3.8% (-1.86B) over 32d
Shares outstanding: 255.53M | fund size: 47.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VF Stock Extends A 7-Day Losing Streak To A 17% Loss](https://www.trefis.com/stock/vfc/articles/632310/vf-stock-extends-a-7-day-losing-streak-to-a-17-loss/2026-12-09)  
  <sub>Trefis, 7 hours ago</sub>  
  VF (VFC) stock is on a 7-day losing streak, down 16.5% since the run began. That erased about $1.5 billion from the company's market value, which now stands...
- [This Controversial Entertainment Giant Is IBD's Stock Of The Day](https://www.investors.com/research/ibd-stock-of-the-day/madison-square-garden-entertainment-stock-msge/)  
  <sub>Investor's Business Daily, 20 hours ago</sub>  
  Madison Square Garden Entertainment is up 58% so far this year. Here's where it could be heading — and why it's IBD's Stock Of The Day.
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.google.com/goto?url=CAESwAEBxCJF13F4o20-WB9WdZHHlqJ2wQVw9Z1P50da95tnOWdbMh_cYQLtolJhv_bdWmdMQuQc9-mtqXGHOjF6tfp9ZhrK4fPxQ5fe5OQF5l5enAWSZL31nVOFNPX_MeDFy6bmtyqvpHy9QgYF1tvviQR_3drDpo8wqEmJVy73gxg4NA5KSq9XYhe3bjOPGKqWbvqEXOo3yzRKOzOmiip4V84js15Ax9nE17dklpzLNvW-RL5dklbsiRUDitwKpThB7J4&gsessionid=VE-BReRJagY2aGvXIDig-fuhOnkez5znVkcs9wMF8XcYatmZvHbAcQ)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXfZj_kuOo7u8Trdj43hCYSYs_wYAGacKKWeePKPZWg8qrcMPavxcIZIXOo8K2oERczA9zdm9Q7OV_wdlQqMmzeOh5cdUJlTfPFNPCrBp8vgVE0nCcCCwF-PJ5O9pl&gsessionid=VE-BReRJagY2aGvXIDig-fuhOnkez5znVkcs9wMF8XcYatmZvHbAcQ)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXGToLhB0p3YJSYPcUuChFVdKkK7Hqy4JrfORkUiboszfBQTX2Samtc_uky4csDqFfY4P7TfoVdfuFhTHeuS_IdRUTJsxkovkbnyuCh6wPzE2uO9q-_mVG4pY628OB&gsessionid=VE-BReRJagY2aGvXIDig-fuhOnkez5znVkcs9wMF8XcYatmZvHbAcQ)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.49 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 118.61 (-0.9%), 50d 116.10 (+1.2%), 200d 115.47 (+1.7%); 50d above 200d
Momentum: RSI(14) 48.4 | MACD 0.522 vs signal 0.849 (histogram -0.327)
Returns: 1d +0.3% | 5d -3.2% | 1m -2.9% | 3m +4.9%
52-week range: 105.66 - 124.52 (now 62.7% of the way up)
Volatility: ATR(14) 2.26 (1.9% of price) | annualised 20d 25.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 25.16 | P/B 5.69 | P/S 2.53 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +11.7% a year | beta to the market 0.97
Cost and size: expense ratio 0.08% | net assets 23.08B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Amazon.com Inc 22.0%, Tesla Inc 18.7%, The Home Depot Inc 5.7%, McDonald's Corp 4.6%, TJX Companies Inc 3.9%
Sector mix: Consumer cyclical 98.8%, Technology 1.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 54.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.81 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.8% above the current prices
Holdings read: AMZN, TSLA, HD, MCD, TJX
Recent rating changes among them:
  - AMZN: 2026-11-03 Freedom Broker: main, Buy -> Buy
  - TSLA: 2026-11-05 GLJ Research: reit, Sell -> Sell
  - HD: 2026-11-10 Bernstein: main, Market Perform -> Market Perform
  - MCD: 2026-11-06 Argus Research: main, Buy -> Buy
  - TJX: 2026-11-10 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +5.7% (1.24B) over 7d | 1 month: +3.3% (743.04M) over 32d
Shares outstanding: 196.69M | fund size: 23.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.68 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 10.87 (-1.7%), 50d 11.42 (-6.5%), 200d 10.44 (+2.4%); 50d above 200d
Momentum: RSI(14) 41.4 | MACD -0.148 vs signal -0.153 (histogram 0.006)
Returns: 1d +0.4% | 5d -2.4% | 1m -2.8% | 3m -9.6%
52-week range: 9.02 - 12.47 (now 48.2% of the way up)
Volatility: ATR(14) 0.21 (1.9% of price) | annualised 20d 32.2%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of sugar itself: -8.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -9.6%, commodity -5.6%, gap -4.1% | 6 months: fund +12.9%, commodity +27.1%, gap -14.2% | 12 months: fund +11.0%, commodity +19.4%, gap -8.3%
A commodity fund holds futures, not sugar, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 14.4% of open interest (1,126,900 contracts)
Change on the week: +0.6% of open interest
Crowding: 78% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -29.7% (-16.52M) over 7d | 1 month: -30.4% (-17.09M) over 32d
Shares outstanding: 3.67M | fund size: 39.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 1 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [First Trust High Yield Opportunities 2027 Term Fund Board Approves Conversion into an ETF](https://www.nasdaq.com/articles/first-trust-high-yield-opportunities-2027-term-fund-board-approves-conversion-etf)  
  <sub>Nasdaq, 14 hours ago</sub>  
  First Trust Advisors L.P. announced that the Board of Trustees of First Trust High Yield Opportunities 2027 Term Fund approved the reorganization of FTHY...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.25 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 17.23 (+0.1%), 50d 17.71 (-2.6%), 200d 18.16 (-5.0%); 50d below 200d
Momentum: RSI(14) 45.7 | MACD -0.090 vs signal -0.140 (histogram 0.050)
Returns: 1d +0.5% | 5d -2.0% | 1m +0.5% | 3m -13.8%
52-week range: 16.47 - 20.29 (now 20.3% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 16.1%
Volume: 0.21x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of corn itself: -7.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -13.8%, commodity -11.5%, gap -2.3% | 6 months: fund +1.0%, commodity +8.6%, gap -7.6% | 12 months: fund -3.3%, commodity +4.3%, gap -7.6%
A commodity fund holds futures, not corn, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 4.7% of open interest (1,804,092 contracts)
Change on the week: -0.8% of open interest
Crowding: 12% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +25.4% (27.12M) over 7d | 1 month: +24.5% (26.41M) over 32d
Shares outstanding: 7.78M | fund size: 134.11M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.66 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 34.17 (-1.5%), 50d 37.28 (-9.7%), 200d 37.77 (-10.9%); 50d below 200d
Momentum: RSI(14) 39.2 | MACD -1.208 vs signal -1.369 (histogram 0.161)
Returns: 1d +1.6% | 5d +0.0% | 1m -12.4% | 3m -13.8%
52-week range: 32.35 - 41.43 (now 14.4% of the way up)
Volatility: ATR(14) 0.71 (2.1% of price) | annualised 20d 30.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of copper itself: -4.6% a year -- a steady drag
Measured: 3 months: fund -13.8%, commodity -12.2%, gap -1.6% | 6 months: fund -10.8%, commodity -9.1%, gap -1.7% | 12 months: fund +1.3%, commodity +5.9%, gap -4.6%
A commodity fund holds futures, not copper, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 6.4% of open interest (287,487 contracts)
Change on the week: -1.7% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -26.8% (-181.73M) over 7d | 1 month: -16.1% (-95.12M) over 32d
Shares outstanding: 14.75M | fund size: 496.41M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [KTAM Gold ETF Tracker (GLD.BK) recent insider transactions](https://uk.finance.yahoo.com/quote/GLD.BK/insider-transactions/)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Get the latest insider transactions for KTAM Gold ETF Tracker (GLD.BK). Find out the total of insider shares held, purchased and sold.
- [Is SPDR Gold Shares (NYSEARCA:GLD) Positioned to Handle a Fed Hike With Spot Gold Near USD 3,781?](https://kalkine.ca/by-topic/mutual-funds-etfs/is-spdr-gold-shares-nysearcagld-positioned-to-handle-a-fed-hike-with-spot-gold-near-usd-3781)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...
- [Options Whale Alert: $11.04M Bullish Short Put Opened on $GLD](https://www.google.com/goto?url=CAESnQEBxCJF12OZfvazAOrTjhLSBtEBmURm0rnvHtzQIrxUzSGJpRVrwbLq1v4WVDzFx0icCl0z_z6DSF5TK8FlRhNg55m_duogD5c1B9qKfFj4zV17bKW22q1Qj3ZQQjhDMVOt_LpEMmlWEbbZB8-H4w17YKDwnG0ljsyxS6ecoyjdUYQPl6m3YEjjb8iZ05KDEjomm4j_-4_JGqE8Y7IQ&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>Moomoo, 16 hours ago</sub>  
  SPDRGold ETF(GLD.US)$ closed down 0.51% at $344.61. A trader sold 1300 Dec 18, 2026 $430.00 puts to open a Short Put. The position carries a net credit of $
- [Gold vs Silver: What's the Better Buy for 2027?](https://www.google.com/goto?url=CAESvwEBxCJF1xhJU5u6aTyR89xnnq7rXoouYWretXrw-eIfAy6SQVoW7Matknry5HAOSyhbefso_JCC_IkN8QBOdGqsi-Z1NzuEbISAUSGVfJ72BDa-ASJv6AOdkQaD-UZ_xxyUHRm90N6PbnRRBR2F7nDCffN6i9HvJUymi0ut88e7kGWIlWQQHHA-ckhGAtZhU-DxJu_DcRSBXOmgvjBdcVWCxo_VyGwmH9bQ2Xg5Bx41xzxsxrrAE6pCT-AyCb6uhw&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Gold SPDR (GLD-A) from The Globe and Mail including charting and trades.
- [Gold price seen struggling for 3-6 more months amid Fed tightening, Metals Focus says (GLD:NYSEARCA)](https://www.google.com/goto?url=CAESugEBxCJF12IpS-NX6StTQj1M2b_vqwMlJkgMXNU9Bi2gmM1jgvUnEozG6xuiWKvSNvfiH1kzDEJAXSD3opik6k3xpsvcj5DKplBaxFaVfF0Y1hyUlaR4H4xVTddvD7LpRuGC2gKOwVRTGslMKcGPD2OpDd6CgNfLxOeSCXuEsCYcL5hdkWtgKZ7cHzBfTYca-JPVneOGqkqH0Hs-MNebOd8ShVBSucAgvbSoJjBKJFhzrAXahbetfTy4RQI&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold prices could struggle for another 3-6 months as investors contend with rising interest rates, elevated bond yields, and a stronger dollar,...
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.google.com/goto?url=CAESwAEBxCJF1zlWJrK73d9ynwQY906dfWlEh6z2z7AOTuJh2zvgcxnU19a6-Xw8flVmnu2yJkuIGbCx5VKmWSJ07okcoCaeD1_tqKqqcVy9EjrxH-UalJlhQA5pAljlZPuXcQabH650sN58iWoCgMaMYqSfE59x8c6htNdJOhTRV9CGeOMoXUJGUWLBtwnjfdFD3hJgVvE376ITp5E3_7pcUm-884SlA5f22pfFiNunBbjIrGns89ZRf5Qni9jjd1yB7S0&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [SPDR Gold Trust (GLD) Stock Price Today: $344.4](https://www.google.com/goto?url=CAESaAHEIkXXks6B5hfDQgtWrx9jqIv-vqeRSv-nOhyKMXsZUR-VB-LwfnAOo85IEIoibOxOcCDRTwchH4AqegM9gYqg6v9mCkfWsyNvo4GwSkuiAYgAePLjJTy5_sDSbLqVo5ldt5YVVoKW&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>Pluang, 18 hours ago</sub>  
  Track SPDR Gold Trust (GLD) stock price today on Pluang, updated in real time with live charts and market data. Over the past 52 weeks, SPDR Gold Trust has...
- [Why (GLD) Price Action Is Critical for Tactical Trading](https://www.google.com/goto?url=CAESwQEBxCJF178xSTK5BGIyp8m_EAZaYbwh-LnarRuD1KGaVAlSqMUHqVOyx0HrQYeghAOLBey6Vm5db5OWkuI0bN2TVRAD4rG89obTv4uoPMqHMWJ3DDty6YEXzawgHsBV8XEsKwXmFoGNV9-BMmPB0FL5Iy2tVOpyh2ptqm__ccJspOnN3w2ZyeNlpmJLUr6lODZU4mdnn6CSQvsLPmM_XR9lvMvqlDhOQAI60gVc5LT5AdhvwMJ5CBNNymH8eKFvcSUL&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Spdr Gold Shares Etf (GLD) movements set the tone for institutional models. Why (GLD) Price Action Is Critical for Tactical Trading.
- [Gold Miners Held Their Gap: What Would Confirm the Rebound for AMEX:GDX by Pineify](https://www.google.com/goto?url=CAESpAEBxCJF1y-N984NtwDerhXWr26TaffpXMYRJfSn7A8wq_1mTCcV0kv0T5wfx11nOO6NHK7BALMsOzOOuAQwTddqCGlRBmGayBflovfT7TtDjAOutZJECSa6_Hq9feh_Q50Jkd7m3J8BI-587MNI9MDgCtAvkN7UQ-4gseUpZYI1qzIOVzW_eJcoEABbl4bCrWaotOUF0FoShARigMTlC7ikmbNPTQ&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>TradingView, 21 hours ago</sub>  
  Gold miners lost 26% between November 9 and November 25, and the rebound is now at the price where it has to prove itself. VanEck Gold Miners (AMEX:GDX) hit...
- [Which of the Top 4 Central Bank Week Funds Is Most Exposed to the Fed, BoJ and ECB: iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT), Invesco CurrencyShares Japanese Yen Trust (NYSEARCA:FXY), SPDR Gold Shares (NYSEARCA:GLD) or SPDR](https://www.google.com/goto?url=CAES0AIBxCJF158jDmOnQEhBpoeFIn1m8ioOkYqYRB_TtHYWdPe14FPoPhBPvbhVhZC0WLkXxkIcnhOBfSlZHDT6Ok7bN2efdaYeF57OlQLvrvzR_rFdFVzF0l_pJ2EXWTfut9E3SHaTEzuy_r3ok4Vr1_vH31JGj4YgS6TpCXQ4unCev_4ayD7Vw11jgHPiaYpdSfBTOpKj6Hcnv8adALHGqyvBS-HVuj-3o9ianvJcitgQbyONGzQsstK9rWCTxkwkxHubGHOfG5u1cTzV-7yZhBLtL2RoEdHaI8gihBvkplocWFLG2rPuV1aZzaCtXg-zLIiTbAhyuHKTNcqIWHvSf2FetH9T2xMXgX_B8cVHplqq01C71rA-L8TG6YB8yFcCR2XBjKdTgVIlAdsei2CXGayOUPT58k0K-3h5kAcAPmcIRr-6pSN3dbAzwDpzTsmFTkA&gsessionid=oW20FMYRemaFDGSqKGl-sG56D3sOuxqtZ64fB9CHOIkd-K4OlEDc4Q)  
  <sub>kalkine.com, 21 hours ago</sub>  
  Which of the Top 4 Central Bank Week Funds Is Most Exposed to the Fed, BoJ and ECB: iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT), Invesco CurrencyShares...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 347.43 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 341.34 (+1.8%), 50d 361.52 (-3.9%), 200d 398.28 (-12.8%); 50d below 200d
Momentum: RSI(14) 49.3 | MACD -5.589 vs signal -8.418 (histogram 2.829)
Returns: 1d +0.8% | 5d +3.6% | 1m -8.5% | 3m -12.3%
52-week range: 322.87 - 495.90 (now 14.2% of the way up)
Volatility: ATR(14) 6.99 (2.0% of price) | annualised 20d 29.3%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of gold itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -12.3%, commodity -13.3%, gap +1.0% | 6 months: fund -7.2%, commodity -7.6%, gap +0.4% | 12 months: fund -9.9%, commodity -9.5%, gap -0.4%
A commodity fund holds futures, not gold, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 26.4% of open interest (349,733 contracts)
Change on the week: -0.8% of open interest
Crowding: 53% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 260.30M | fund size: 90.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold (XAUUSD) & Silver Price Forecast: Gold Holds $3,738 After $1.6bn ETF Outflow](https://www.fxempire.com/forecasts/article/gold-xauusd-silver-price-forecast-gold-holds-3738-after-1-6bn-etf-outflow-1650855)  
  <sub>FXEmpire, 8 hours ago</sub>  
  Gold (XAUUSD) and silver price forecast: gold holds the $3738 pivot after $1.6bn of ETF outflows, while silver sits on $44.58 before the Fed decision.
- [Weekly ETFs: Eight of 11 sectors record inflows; Bitcoin leads outflows](https://www.tradingview.com/news/seekingalpha:26f764e59094b:0-weekly-etfs-eight-of-11-sectors-record-inflows-bitcoin-leads-outflows/)  
  <sub>TradingView, 18 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw outflows of $2.90B for the week ended December 4, while its price performance...
- [Pan American Silver Corp. (PAAS) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX4jZsirLb8gvhDTpnI2hve61V53l4jJhNW5r6k7mnql-3jIk_dpkknIU6YMgLlM1UJqv7dRqxkjfyxTQ0DoD3_hS9PJ3_kX5UHY_Kll9Uv0XZr45lXqmDptYISqUNBQ&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Find the latest Pan American Silver Corp. (PAAS) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Silver Rate Today in Saran (09 Dec 2026)](https://www.google.com/goto?url=CAESfAHEIkXXd4Qpowp_Zqio9MmsytPCCJh0vYLDzwSthIfv5MEWuuxBQH-3PMlSUgU-aeUW9BWro_Ug9LfexDRU7RUMZYfK8fRrh3b9GWEzHlU5yulQ7PS88qCyuJ7r1QhqXyPyUkLc_EtinArEdy_lrrRH6Z1Sv5JO6yHW7e0&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>Kotak Neo, 6 hours ago</sub>  
  Today's silver price in Saran is ₹1,93,900/kg or ₹1,939/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [Silver Rate Today 09 Dec 2026 - Live Silver Prices Per 10gm & kg](https://www.google.com/goto?url=CAESYQHEIkXXPo_JJFQmae0le7hOSamPLmjxk8dZl-1LfdMsCk8SHS9x0OAh1WGMsG6mjyQkrhpHUAhDD321bmSMWTq2dXbLGvP7naQLOpJnzW-D4nAGcv1niyV-jWq8LLCetWo&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>Kotak Neo, 5 hours ago</sub>  
  Silver is an ideal investment option for people seeking an affordable entry into precious metals. To know more about their suitability, here's a quick look...
- [The Fed Could Raise Rates on Dec. 9. Here's What That Has Historically Meant for Silver.](https://www.google.com/goto?url=CAESvAEBxCJF16r1qHuun_ck-BgPyid9c2WymTnQvg11E1ffCj7kCZZgYXAfhEQSSXDC7P-C6irV2MwQ7KPfDY3meMzygjVPl5sW0_yV03xPfWnFzKAkvrOqwfmcnKmZE869f_ahqnj_9D-t1oF8vnJxxxjV70vJSZimqa5gFK0DA2QPTTvfh41vD-W6EX5RhDGyw1nsuXnwkP_VsVTtGrluXYMalXw4w38RtwzcOYZerRdvWrEH80kVx3QpyIBIEg&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>The Motley Fool, 20 hours ago</sub>  
  In September, the Federal Reserve raised its benchmark interest rates by 25 basis points to 3.75%-4.00%. That marked its first rate hike in three years.
- [Gold vs Silver: What's the Better Buy for 2027?](https://www.google.com/goto?url=CAESwAEBxCJF1--5nsGTqva-e3Zjrf7ZJh99GEtmoK8AZKuJrCMx5XHb1Zej6z8aBB1p4V-UrxsAResgBgrNgdxLs0kMRHzhKJo9-yB0tmtJNQ9h6ol84VuFLGfdikz4dBkvEIP2Valw2aeC7qA4Rr4SbWTiQgmzv1IRP-NgTs5ch6zdnVsicXU_uVvoN90gP4t4SI4DKnPEzQhfkHpHVJk5JB_KDJJNmtU5dUWzXwo_GonKcCIIpmC_V0tevfEtsmFVoPE&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Both the SPDR Gold Shares fund and the iShares Silver Trust have outperformed the S&P 500 over the past five years. Silver has been a more volatile...
- [Hecla Mining Company (HL) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYQHEIkXXkEncP7xuI-KPFZfR8sFAhe5PSeRKi_lwit8Fi7wvBMuQTBcg98mZdB_ixskyw3z75673GibUF09lP0DXkNM5i0n4wmWp8WBzzQUF3n9ixpZvMW6C7PFaK9E51ds&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest Hecla Mining Company (HL) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Commodity Outlook December 2026: Experts suggest buying gold and silver in parts as prices fall](https://www.google.com/goto?url=CAESxQEBxCJF11-wbWwkWBvzaSQac19_C6Q9KLaWUe1p3Pkyfu1gi-ORJTmr2U6H32YIqMaxeiohpFs0ju52vSvnvglfNkaLHU7XVw91V0KqAj-SXy2BcjzFXk0Ikk5HOPTItGKjNFVJjwXaRQZrT3ah89JHMlhj-uaTAlHXmWhbZ5saPlxQt8M5pUnHgYM9Of-F5Sqas4S95ja1-z8OOlGrNLNaGwyewpEdyLTk2iIKIadBTGMVomokMZC493TzkE6zUYqKJ26plg&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>Cafemutual, 12 hours ago</sub>  
  InCred Money's Vijay Kuppa and Quantum Mutual Fund's CIO Chirag Mehta, see the fall as a chance to buy but say the Fed's tone on December 9 will decide how...
- [Franco-Nevada announces $2.75B silver stream with Rio Tinto](https://www.google.com/goto?url=CAESpwEBxCJF16Gb0drKer96UT8p09zsN5jhmrZa343To_X3HL3h-ECHqWbM0Ft3XIRLZLRc93ACy6Ej08NYSxPAEbRwaLhMZgmm69QIDOyCiN2W6PT2fkGg6rhzUnTsGZ2qgTgZQ4cbR3PmYtriuwxwMHAmKy7NInlUAcQpDnE-4_qZm18BwYgeuURzXnNliV_X5ZkwqKySf2vNnDuKJEp-wtW8YwKVQ0C0eg&gsessionid=JAiymFMG2Dk2suMetDS0MfxQWe27R1yHK0-mg8bWgmbhwCYIRWA6ZA)  
  <sub>TipRanks, 16 hours ago</sub>  
  Franco-Nevada's (FNV) wholly-owned subsidiary, Franco-Nevada International Corporation or FNIC, has entered into a precious metals purchase agreement – the...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.57 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 40.75 (+2.0%), 50d 46.64 (-10.9%), 200d 59.07 (-29.6%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -1.676 vs signal -2.341 (histogram 0.665)
Returns: 1d +2.1% | 5d +3.3% | 1m -13.6% | 3m -27.7%
52-week range: 36.84 - 105.60 (now 6.9% of the way up)
Volatility: ATR(14) 1.58 (3.8% of price) | annualised 20d 54.7%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of silver itself: -1.2% a year -- a steady drag
Measured: 3 months: fund -27.7%, commodity -28.0%, gap +0.3% | 6 months: fund -27.9%, commodity -28.4%, gap +0.5% | 12 months: fund -21.1%, commodity -19.9%, gap -1.2%
A commodity fund holds futures, not silver, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 1.1% of open interest (107,794 contracts)
Change on the week: -0.3% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -16.1% (-4.29B) over 7d | 1 month: +1.5% (320.35M) over 32d
Shares outstanding: 536.06M | fund size: 22.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Laporan Keuangan Teucrium Soybean Fund (SOYB) Terbaru | Balance Sheet](https://ajaib.co.id/saham-amerika/aset/SOYB/keuangan/balance-sheet)  
  <sub>Ajaib, 20 hours ago</sub>  
  ETF komoditas yang memberikan eksposur terhadap harga kedelai melalui investasi pada kontrak berjangka kedelai. SummaryCorp.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.45 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 26.06 (+1.5%), 50d 26.40 (+0.2%), 200d 25.54 (+3.6%); 50d above 200d
Momentum: RSI(14) 55.5 | MACD 0.057 vs signal -0.018 (histogram 0.075)
Returns: 1d +0.6% | 5d -0.9% | 1m +4.9% | 3m -6.0%
52-week range: 21.71 - 28.14 (now 73.8% of the way up)
Volatility: ATR(14) 0.28 (1.1% of price) | annualised 20d 13.4%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of soybeans itself: -0.7% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -6.0%, commodity -3.2%, gap -2.7% | 6 months: fund +9.4%, commodity +13.4%, gap -4.0% | 12 months: fund +15.7%, commodity +16.4%, gap -0.7%
A commodity fund holds futures, not soybeans, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 14.6% of open interest (1,005,401 contracts)
Change on the week: +1.9% of open interest
Crowding: 40% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -3.4% (-1.34M) over 7d | 1 month: -7.4% (-3.04M) over 32d
Shares outstanding: 1.43M | fund size: 37.95M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ETF Daily | APPC Surges 23%; APPX Jumps 22%; VELL Plunges 38%; UNG Climbs 3%; Digital Advertising Names Lead](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b196e08b5b8406389f5c9c62d2be95b&url=https%3a%2f%2fwww.itiger.com%2fnews%2f1185410185&c=10207389866892531581&mkt=en-us)  
  <sub>itiger, 25h ago</sub>  
  ETF Daily | APPC Surges 23%; APPX Jumps 22%; VELL Plunges 38%; UNG Climbs 3%; Digital Advertising Names Lead. On Tiger Brokers' website to stay informed on market trends, price movements, and ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.23 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 10.11 (+1.3%), 50d 10.13 (+1.0%), 200d 10.80 (-5.2%); 50d below 200d
Momentum: RSI(14) 52.7 | MACD 0.003 vs signal -0.012 (histogram 0.015)
Returns: 1d +1.3% | 5d +3.7% | 1m +1.5% | 3m +0.4%
52-week range: 9.00 - 16.90 (now 15.6% of the way up)
Volatility: ATR(14) 0.42 (4.1% of price) | annualised 20d 56.1%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of natural gas itself: -6.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +0.4%, commodity +28.8%, gap -28.4% | 6 months: fund -11.3%, commodity +14.6%, gap -25.9% | 12 months: fund -32.1%, commodity -25.7%, gap -6.4%
A commodity fund holds futures, not natural gas, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Natural gas: 3,834.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 15.7% of open interest (1,596,726 contracts)
Change on the week: -0.4% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -11.9% (-64.66M) over 7d | 1 month: -14.0% (-77.61M) over 32d
Shares outstanding: 46.72M | fund size: 478.22M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Oil Tanker Attacks Force USO, XLE ETFs to Face Critical Test - United States Oil Fund (ARCA:USO)](https://www.benzinga.com/etfs/sector-etfs/26/12/63990807/oil-supply-shock-vs-surplus-uso-xle-etfs-face-a-critical-test-as-tanker-attacks-rattle-markets)  
  <sub>Benzinga, 34 minutes ago</sub>  
  USO outflows and XLE inflows reveal diverging investor bets as oil tanker attacks and a global crude surplus threaten the rally.
- [Iran's Islamic Republic Has Collected Oil Money Since 1979. Treasury Secretary Bessent Says It Ends By The End Of December, A First In 47 Years](https://247wallst.com/investing/2026/12/09/irans-islamic-republic-has-collected-oil-money-since-1979-treasury-secretary-bessent-says-it-ends-by-the-end-of-december-a-first-in-47-years/?tpid=1727701&tv=link&tc=in_content)  
  <sub>24/7 Wall St., 4 hours ago</sub>  
  On April 1, 1979, after a national referendum, Khomeini declared Iran an Islamic republic. Iran had exported crude for decades before then.
- [U.S. crude stockpiles rose 2.2M barrels last week, API says (USO:NYSEARCA)](https://www.google.com/goto?url=CAES2gEBxCJF1zddXl_fsoT_pzPlfvNGP9UaxewgAPqXD8Uvf6nMgz9_ilzS8-em_Ic1Lp2DdKCs9RXa-41aRgNxwxjNhO4IoAZdrBNLuyWy9o8HY0wQ-xIX-3fdeMrgZdPh1cU_0QE3JXQF-ziOteADk-xttpVC4ULosFakt-TWTIJl2WRIUn_JphaGbbQ9BJ3Ha4qS9WYmzWeWXoAAzPlIAGh1RQE88X_36zY55MhASq4b3xp-_SlblugCXdoLjtraD6edcEebzeSNn56HihpwMEcMr94OK4xuxecbAQ&gsessionid=w9nAUymgqg79J9nqbSG_iq4Mms7PHTXYaLeZAjCK3csOB6wDsndo1g)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The American Petroleum Institute reportedly shows a build of 2.2M barrels of oil in US commercial stockpiles for the week ending December 4,
- [Scott Bessent Says Trump’s Sanctions Have ‘Squeezed’ Iran Like Never Before: ‘We Don’t Have to Bomb Their](https://www.google.com/goto?url=CAES3wEBxCJF14y4Scp1C5AKZWmlwcgwuLwVEBtpE1zMvoejnVoUMyA8reo9DbRNCgxdRsk0PpVzdeBlS3bPJt4dtyPYapPdAtYBlaGPuffDB8h9vZVU4jvrod516CK1hVPcEsRcG5vmNr8mAMgaCqlWsK41QZ6vyy4GAkdK_Pk2tqNCxJDSME6Cvsw16Zy1LvlpyajxiEAtTgoCpaRm6j9pmLKZdehTtbL-1NjDmcia1vcGb5irYgZje7VZnU2lbvGKPaj_cjy5CBfaRp4QqyIsKdbYDaPEOgjecUfUkqOIk0kP&gsessionid=w9nAUymgqg79J9nqbSG_iq4Mms7PHTXYaLeZAjCK3csOB6wDsndo1g)  
  <sub>Benzinga, 8 hours ago</sub>  
  Treasury Secretary Scott Bessent touts U.S. sanctions and Iran blockade after 100 days, says Iranian GDP is down 25% YoY.
- [EIA sees global oil stocks rising, lowers forecast for 2027 U.S. retail gasoline prices](https://www.google.com/goto?url=CAEStgEBxCJF15sD1A-Vnf9OAAuxmxb9yBuAJV90hIXEVA8-68KmFeD_Xv7uv7gu0mAHbQElI7a-EESEBhU-YXnbgOuHB7eWFW3VqBhCTmLvmRwI_IaBdjobLmVWVP4rslS80vHMTiGdfMaAtG8hjYwbdVOsLa0fYouxg-TZU3oSlvxZv9HcTWXi9QS6ajB23HdqLrrHBoJk0imOTAQTvSG9tyBfzLF4laLuGwoUWQRGTy9OnePEhUYWOw&gsessionid=w9nAUymgqg79J9nqbSG_iq4Mms7PHTXYaLeZAjCK3csOB6wDsndo1g)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  The Energy Information Administration lowered its projection for US retail gasoline prices in 2027 to an average of $3.52/gal, while expecting Brent crude...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 138.53 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 139.50 (-0.7%), 50d 148.53 (-6.7%), 200d 132.79 (+4.3%); 50d above 200d
Momentum: RSI(14) 44.8 | MACD -2.947 vs signal -3.281 (histogram 0.334)
Returns: 1d +1.0% | 5d -4.8% | 1m -2.9% | 3m -12.5%
52-week range: 66.17 - 169.53 (now 70.0% of the way up)
Volatility: ATR(14) 4.42 (3.2% of price) | annualised 20d 39.3%
Volume: 0.17x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Petrol: 218.8 million barrels, +1.1 on the week (a build), 58% percentile over 52 weeks
  Diesel: 106.8 million barrels, +1.2 on the week (a build), 46% percentile over 52 weeks
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 0.6% of open interest (1,850,112 contracts)
Change on the week: -0.0% of open interest
Crowding: 20% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.4% (-8.54M) over 7d | 1 month: +7.6% (138.09M) over 32d
Shares outstanding: 14.14M | fund size: 1.96B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.81% (-0.11 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 104.59 (-0.25 on the week)
Volatility (VIX): 21.89 (+3.5 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.79 (bar of 2026-12-09), from 502 daily bars
Trend: vs 20d SMA 21.45 (-3.1%), 50d 22.60 (-8.0%), 200d 23.63 (-12.0%); 50d below 200d
Momentum: RSI(14) 31.9 | MACD -0.416 vs signal -0.445 (histogram 0.029)
Returns: 1d -1.4% | 5d -4.0% | 1m -4.0% | 3m -22.2%
52-week range: 19.88 - 28.00 (now 11.2% of the way up)
Volatility: ATR(14) 0.38 (1.8% of price) | annualised 20d 22.7%
Volume: 0.27x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

```text
Cost of holding this fund instead of wheat itself: -5.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -22.2%, commodity -21.5%, gap -0.7% | 6 months: fund -7.8%, commodity -3.3%, gap -4.4% | 12 months: fund +0.5%, commodity +6.0%, gap -5.4%
A commodity fund holds futures, not wheat, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

```text
Wheat rated good or excellent: 48% of the US crop (week 47 of 2026)
Direction over 2 weeks: not enough readings to say
Same week last year: 55% (-7 points)
A better crop means more supply, which reads bearish for the price, and a worse one bullish. The trend matters more than the level, and the market has already seen this: it is published on a schedule everyone trades.
```

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 17.4% of open interest (483,359 contracts)
Change on the week: -0.3% of open interest
Crowding: 15% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -8.5% (-19.33M) over 7d | 1 month: -6.5% (-14.37M) over 32d
Shares outstanding: 10.01M | fund size: 208.03M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 6 headline(s), none naming WEAT)

## Word list

Terms that appear above and have no simpler word:

- **Confidence** — How sure the model is, from 0.00 to 1.00. A trade needs 0.30 or more.
- **R** — The amount one trade risked when it was opened: the distance from the entry price to the stop-loss. +1R means the trade has earned that amount back; +3R means three times it.
- **Score** — How good or bad one kind of evidence looks, from -1.00 (bad) to +1.00 (good).
- **Moving average (SMA)** — The average price over the last N days. A price above it usually means an up trend.
- **RSI** — A 0-100 meter of how fast the price has moved lately. Over 70 means a lot of buying, under 30 a lot of selling.
- **MACD** — Compares a short and a long average to show whether a trend is getting stronger or weaker.
- **P/E** — Price divided by yearly profit per share. A high number means the share is expensive next to today's profit.
- **ATR** — The normal size of one day's price move. The system uses it to place the stop-loss.
- **Stop-loss** — An order that closes the position if the price moves too far the wrong way.
- **Insider** — A director or senior manager of the company. They have to report their own trades.
- **Index fund** — One fund that holds many shares at once, so it follows a whole market instead of one company.
- **Sector or country fund** — A fund that holds many companies, but all of them in one industry or one country. Safer than one company, riskier than a whole-market fund.
- **Positioning** — How much the big professional traders are betting on a commodity or bond, from the weekly US regulator report. High numbers mean the bet is crowded, which cuts both ways.
- **Fund flows** — Money going into or out of a fund. When more people want a fund, new shares are created; when they leave, shares are destroyed. So a rising share count means real money came in. It has already happened -- it is not a forecast.
- **Roll-up** — A fund does not get analyst ratings, but the companies it holds do. A roll-up adds those ratings up, weighted by how much of each company the fund owns. The "coverage" number says how much of the fund that actually covers.
- **Beta** — How hard a fund swings compared with the whole market. Beta 1.0 moves with the market, 2.0 swings twice as hard, 0.5 half as hard.
- **Yield curve** — The gap between what the government pays to borrow for three months and for ten years. Normally ten years costs more. When it costs less -- an "inverted" curve -- markets are expecting a slowdown.
- **VIX** — How nervous the market is about the next month. Under 15 is calm, over 25 is stressed.
- **Build and draw** — A build means more oil or gas went into storage than came out last week, so there is more supply around — usually bad for the price. A draw is the opposite.
- **Good or excellent** — The share of a US crop that government inspectors rate as healthy. A healthier crop means more grain, which usually pushes the price down.
- **Beat and miss** — A company beat if it earned more than analysts forecast, and missed if it earned less.
- **Cost of holding** — A commodity fund does not own the gold or the oil. It owns contracts that expire every month and must be replaced, and the replacement often costs more. That difference comes out of the fund's price every month, even when the commodity itself does not move. Funds that hold real metal in a vault avoid almost all of it.

