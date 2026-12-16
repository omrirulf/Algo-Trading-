# Daily report

**16 Dec 2026, 17:00 Israel time (15:00 UTC)** · 80 names checked · 0 traded · 70 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 6 | 10 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 3 | 38 |
| Commodities | 9 | 0 | 1 | 8 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Argentina (ARGT) · Sector or country | **Stop raised.** At -0.26R, following the price. Stop-loss raised 66.91 → 66.93. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +1.99R, following the price. Stop-loss raised 768.37 → 774.80. |
| Microsoft (MSFT) · Company | **Stop raised.** At +1.60R, following the price. Stop-loss raised 463.12 → 451.52. |
| Royal Bank of Canada (RY) · Company | **Stop raised.** At +1.58R, following the price. Stop-loss raised 185.13 → 184.05. |
| ASML (ASML) · Company | **Holding.** +0.18R, holding 2 shares. Stop-loss 1223.31. |
| HDFC Bank (HDB) · Company | **Holding.** +4.88R, holding 51 shares. Stop-loss 27.66. |
| India (INDA) · Sector or country | **Holding.** -0.00R, holding 2 shares. Stop-loss 53.73. |
| Nvidia (NVDA) · Company | **Holding.** +0.32R, holding 1 shares. Stop-loss 141.22. |
| Oil (USO) · Commodity | **Holding.** +0.74R, holding 19 shares. Stop-loss 137.00. |
| US media and communication (XLC) · Sector or country | **Holding.** +0.75R, holding 44 shares. Stop-loss 106.95. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Holding (ENXTAM:ASML) Back In The Spotlight As Fair Value Debate Heats Up](https://finance.yahoo.com/markets/stocks/articles/asml-holding-enxtam-asml-back-051525262.html)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  ASML Holding (ENXTAM:ASML) is catching fresh attention after a string of sector calls from major banks and new colour on chipmakers ramping capital spending...
- [3 Monster Semiconductor Stocks to Buy Before the End of the Year -- Including ASML Holding](https://www.fool.com/investing/2026/12/15/monster-semiconductor-stocks-buy-before-20227-asml-avgo-marvell/)  
  <sub>The Motley Fool, 17 hours ago</sub>  
  If you're in the market for some monster stocks -- ones that have been phenomenal growers or that have the potential to be phenomenal growers -- I've got a...
- [ASML Holding NV (0QB8): New Buy Recommendation for This Technology Giant](https://www.google.com/goto?url=CAES0gEBxCJF13moGHsBO7mGxIamZZFAMDOLs7U4pZHuaf7HaresRpqvvVcE05eHSH0cVFOQoD_rAtsYpmtdFmgufRiWsCeZAL-Cg17uuPcmn7Zi0j-X2G0jpJtVswJOuwAWxLF9RyPr45xLZqbeaBYiAln9BJPuoCeMqxmY22-jgTojRwu1sy9nEIzcg-ih6jxwyzLqNq0a35JGD00KxhStLdpgmbEaW5vIcgHnun9aMSG0QSiVfRNzA2zg1zmvNyuRl7mffSRHefaZ3oR_vYvS3yQdLYY&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>The Globe and Mail, 3 hours ago</sub>  
  UBS analyst Francois Xavier Bouvignies maintained a Buy rating on ASML Holding NV today and set a price target of €1,800.00.
- [UBS Puts ASML High-NA at €9B a Year by 2030](https://www.google.com/goto?url=CAESkAEBxCJF18RLVRkTUP1rR87uCmm01OqXCD7wmhb7-53tWvZ3Y6REAqAkghUcVSfdq3S1FEq8hAB-8N1tQC9hfNEF0RMlHBf3y4cxDZrxdl2DxWfy5ehGbMIud_TLEG-2Kfd34H-9SQt0GhhFwLnlofXO1CaWxPuVHL2OI8UfOAKiVHTIJju4qZ0D-Rceuj2Uhok&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>shattered.io, 22 hours ago</sub>  
  UBS forecasts ASML High-NA EUV revenue reaching €9B a year by 2030. See the numbers behind the call, what drives demand, and what it means for ASML stock.
- [ASML, Marvell and Broadcom Draw Fresh Attention as AI Chip Valuations Look Attractive](https://www.google.com/goto?url=CAESfgHEIkXXilbPQ-gEMjuvYUMQTVZZLhLWtj83TY5LW4Xed_8lIys-RDUoWzUf3vWKB4sBzwPhjfV3-DlPw0dOAJe1lI1OufYwhwsSIlUI9WivUBfa-f9ayVWqJfMOaVkyube6T1rghUjzDqvuDYUC-WF8uX940b6MaatcuB_U6Q&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>BigGo Finance, 17 hours ago</sub>  
  ASML Holding, Marvell Technology and Broadcom are drawing investor attention for strong growth and forward price-to-earnings ratios below their…
- [ASML Jan 2027 1730.000 call (ASML270122C01730000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXibcs1ogU4V0X1mBEdZi_s0mNHBME5ixhm5KirPRhb2h1SAVQPB06G0mUVTTfcla7aLfEnx4DW4taqfnE8qlP0UxhdjrXtXK3bE0GlbVU0O26UgS-Io6CEkI-hew4y1m0IB0k1tZurTC7cYVdmQ&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest ASML Jan 2027 1730.000 call (ASML270122C01730000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Jan 2027 1210.000 put (ASML270108P01210000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXnYWdMiWHpyIQoOYLW1POZeN_mitdJQdragoqh4ReVjD_5IAvV4Ek7_a8FX0SRUoyB9dhSTcCW8wGNWtsLDVVUGjkzvb4s5WY4jBIBDqk2JRAAo77zSDvrMfGzGwVDicnhlgr3T6sCJqUq8VS5UDSH7gV-g&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Interactive Chart for ASML Jan 2027 1210.000 put (ASML270108P01210000), analyze all the data with a huge range of indicators.
- [ASML Jan 2029 2440.000 put (ASML290119P02440000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXR3ROauSIxnRz5TBj01-TX8ei-Cg7J-7yWbH5NgmOxxIE7aFBDHxqRHOqHiQCqIE6ZklJp0CRsyoRX5bW0yvcTpQr-GRIrLsw9xXZ_mxz2pXFQNvzSMb2EqnX8F6UopBHKjpfvgoJRXnr68qV7YEOOyck4w&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for ASML Jan 2029 2440.000 put (ASML290119P02440000), analyze all the data with a huge range of indicators.
- [ASML Dec 2027 1620.000 put (ASML271217P01620000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX_6A2JEgyV1pWYHpOF2Sddo1NVaRmW3OvUnlaVtYut_-_jNPsB0CdqFzioC4h0y2WS7Fl0L7Lpgu7gbJIMQexdDetMd38JKMFDoqLujG6HPzNCqm-yDSupR4fYJQa8VY7keQsqNVyD-iVvUyiPyCiWnr6QA&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for ASML Dec 2027 1620.000 put (ASML271217P01620000) – analyse all of the data with a huge range of indicators.
- [ASML Jun 2028 1960.000 put (ASML280616P01960000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXfUk0sBAPUyqxuPNH3eYBRXjxtB3HmNfKo0tnBVlxEIptr4016L3FXdMDnurXpOZyPtHxk7WfSz-NpctZ4AB0sdn_lBU6cZ-t366KhkodFTALO4F-NQRrt-4j7XvZl6GpGBjNC9Oy_io2tXrSKA&gsessionid=UabXaN_TcwYj4u_hLiuldvbYyjn8K1nESis8lCNKBcoReqErfW0hmw)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Find the latest ASML Jun 2028 1960.000 put (ASML280616P01960000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,332.39 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 1,321.33 (+0.8%), 50d 1,482.20 (-10.1%), 200d 1,590.89 (-16.2%); 50d below 200d
Momentum: RSI(14) 46.4 | MACD -51.319 vs signal -59.799 (histogram 8.480)
Returns: 1d +4.7% | 5d +1.8% | 1m -5.3% | 3m -18.2%
52-week range: 1,015.43 - 1,989.44 (now 32.5% of the way up)
Volatility: ATR(14) 59.35 (4.5% of price) | annualised 20d 60.9%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 513.53B
Valuation: trailing P/E 32.88 | forward P/E 20.81 | P/B 1,144.06 | PEG n/a
Profitability: profit margin 34.1% | operating margin 38.6% | ROE 65.6%
Growth (YoY): revenue +55.2% | earnings +135.9%
Balance sheet: debt/equity 8.9% | free cash flow 10.37B
Risk: beta 1.37 | short interest 0.5% of float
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
Price target: mean 1,973.34 (+48.1% vs last close), range 828.04 - 2,813.41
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is CAT Stock’s Drop A Bargain Or A Warning?](https://www.trefis.com/stock/cat/articles/635195/is-cat-stock-s-drop-a-bargain-or-a-warning/2026-12-16)  
  <sub>Trefis, 5 hours ago</sub>  
  Caterpillar (CAT) stock has lost about half its value since the end of June, and the past month has taken it down further. If you've been waiting for a...
- [Caterpillar has struggled recently. Barclays says its a buy heading into 2027](https://www.cnbc.com/2026/12/16/caterpillar-stock-barclays-upgrade.html)  
  <sub>CNBC, 2 hours ago</sub>  
  Caterpillar has struggled recently. Barclays says its a buy heading into 2027. Published Wed, Dec 16 20267:39 AM EST. thumbnail.
- [CAT Stock Gets Barclays Upgrade: Analyst Says ‘Lagging’ ISM, Price Cost Relief Will Carry 2027 Earnings](https://www.google.com/goto?url=CAES3QEBxCJF1zoRgLlO0-AlbIUmseauL7wHjeqv-pSby3s1iLz6eFwD5GtgC_0Qz2Ct9VBx8ikz6llIiyda65EYsSaHQbHEWZbUxsLav5XGIpAMs6NcwZR-YvcXWVVDUl9gl6RaDwJWiqZ4iCTj_0hiAVpq00OOG0Upx2n-XI-Po5N8dQGtRhSjV8aigPv-0Is9XWmRm03vvylTQuPvQdSSgsrFuuICZNYHIKw582TMsMtqjvRVBB-YNC3NlaXk39rNDypdRIJTdidtrKmPrA-SPmZDhKOEK_PzP-rty41PFg&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>TradingView, 3 hours ago</sub>  
  Caterpillar (CAT) received an upgrade from Barclays on Wednesday, with the firm pointing to replacement demand, infrastructure spending and AI-related...
- [CAT vs. ETN: Which heavy-machinery stock offers the better opportunity](https://www.google.com/goto?url=CAESvgEBxCJF18ejk8Chq7u-5-JUOJCDnzmditDb7ibdrzjXlHOsZfKei3gz6TqA9CxqpjqWDvT5Vk4B2UBoSKVj_WMGoubA-Qmv2uoHJNMrew3kGKU5J_-Feu05r415rcMgVew8HHlchP3hjt4tA44AR-jDVFOygeH5F9rLvf8BWWBKMPpm3_x3tgwxc4To8gazT6BAv5wcDgqMjcgo-mdE7w26lcEYxMVORzDOgEIHRKmMoEFASZz37dVpB9inxr_Y&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>Investing.com, 1 hour ago</sub>  
  Investing.com -- For a long-term holding, the strongest candidate is Caterpillar Inc (CAT). It combines scale, profitability, global diversification,...
- [Why is Caterpillar stock climbing today?](https://www.google.com/goto?url=CAESoQEBxCJF1y5Isi8a-C_gCnjh6nQdz2Y2T2l6JCA4s76UpjlYy5QzMfkH1PTy2qID73GhDuJesBImgsXtH1CrJzVI_m9_JynHizXrK497EofOk-raHKY3jGMbJapNkhW_1HGdNijEFOL1SlESMTtEW1KXmdtK-IgYc1keg-qEMPUPH1frvJwzNp49Znq57bW6fg2IawKa0TijcQ1gtIY1RG1AvA&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>Investing.com, 3 hours ago</sub>  
  Investing.com -- Caterpillar stock is rising 2.6% in pre-open trading after Barclays upgraded the shares from Equalweight to Overweight, shifting its stance...
- [Caterpillar Sinks 12% in a Month as Its Nscale Exposure “Could Be Billions,” per Barclays. Time to Load Up?](https://www.google.com/goto?url=CAESvQEBxCJF1wwDK9qxIekRWXpjGwc483UsTTHlrLFLs9Chtm734ySK6CymdS4WZByerh1JycT3ZRziSP_-3hluOF_0nQuGsXYsL_4P3zdWDOJ3c7eCsGGRiumPw6b5IqDExtX5Aei8sr8dvUJp7VjLmcdApBN0_movZg5tIBgBUcSfBuKW7la5g6ryZvQ_LXQX3BnIyusjF9fuewzcqeG0_PSfbm4tqFgkOcvn09D-IkkjYjjzoWKgQN9MPqB1LK8&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>TIKR.com, 2 hours ago</sub>  
  Caterpillar stock is down 12% in the past month. It fell with an AI-led market selloff that also hit GE Vernova, and again when Nscale paused a data-center...
- [Caterpillar vs. Komatsu: Which Heavy Equipment Stock is the Better Buy?](https://www.google.com/goto?url=CAESqQEBxCJF1yD9QqJDCZlLjlRI8ZEYTNH_b0Li0TBcbx6B7sweBVQHva_nu3IqTPAv3lSwRxIxjMXq0VG8yIGddaoAr1c91Z5CKdoXvLD8Jsk47ebL5p8TQ3vN2GW1uXhSczW51ZVBqX71gREBuqgGht_0gKm9EE8hPac32hfvmA4V6xRIhV6eGBxwRlhsSZLXl2lnMcLx1tw7FDFKuBibB5zPLIqz3FLVNWw7&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>Zacks Investment Research, 22 hours ago</sub>  
  CAT's stronger earnings outlook and record backlog give it an edge, while KMTUY trades at a lower valuation.
- [MSFT, GOOGL, CAT, MDLZ, BAC, SCHW: Analyst Says Wall Street Is Overlooking These 6 Discounted Blue-Chip Giants For 2027](https://www.google.com/goto?url=CAES6wEBxCJF13zCjS9EEDxDPQAh7DxfZ2vIrErrpKefu53i_T5MfyaCGcqkiXd90sL4BbpT9cxcGnRHPjpMxE5mEgfmDguk59_bQH7QJC3_DZlPH5OK4nDmCShDBLfuA2lLt7GSgs2noV6m1qWe0_Cu7lTVlXyBdZNE93iVHgZnvxLVUiVe7iwNGovHZWvSVEMULuBv76TjmIEb31oBoH-8itQntqP4IvsjM1S4gM-_JVHBPyWtCar-btg7_qOLU23-xaFR3_OyJfeih1QxCCufiJEuGh15CycgB4b-8nuVDuHMmOlXLgIuhd6UK3b1&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>TradingView, 9 hours ago</sub>  
  Morningstar expects resilient demand across infrastructure, mining, and power generation to boost Caterpillar. Morningstar sees a prime buying window even...
- [Caterpillar Inc. Maintains Quarterly Dividend on Common Stock, Payable February 19, 2027](https://www.google.com/goto?url=CAESxwEBxCJF172xTyXpBBE46v8Er5wSRE25MNEyb8t0yBhNcymUUaQ8jwdSOJju-AhvP27aZLiY2yqab17ZJuvyilBw2ba59eD-StmcWFy250I6HtTWbZhuMk_28FqPSYNh8Xaqp_BYF3Y7SQyhaaKlHFK2VRNDs4qFYALZSXikavErQ04tV7jto0dOGt4iGTpuG3taVdZ0i6egkVBO7-bEPf_utMIKiNhZx7OO_IqTiJ8sq8SUgoV99ZNhC6az28AEl5mc9x7DEFyo&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>marketscreener.com, 23 hours ago</sub>  
  The Board of Directors of Caterpillar Inc. voted to maintain the quarterly dividend of $1.63 per share of common stock, payable February 19, 2027,...
- [Barclays upgrades Caterpillar stock rating, cuts price target to $625](https://www.google.com/goto?url=CAESuwEBxCJF1412L-FBnchR8CAM2wvZMmT8G46Ef3ujqGISJq0f3gaTNntciq87IRMQ1aPFDcCNH06Rngm2jpedRTvMRN87zaHea5BzX66sCTYxSNSXNl2909U0Evqwq_TytI_NCm85dnTU2UpUV-PaD27IA-AZXmIrZN_UsqjE4ny4dlM4hylCZW1U2Kc621N-VTwhS2VRTM9jwsv1QuN_9YxeBvpvZt3eyEYQ7scAEONaityjMj0ZwLso11bf&gsessionid=QVq6Md-mUo_JGwVEC5rPL4zNx18kRzhfkPgNmZZFUbygPx1VciHXmQ)  
  <sub>Investing.com, 4 hours ago</sub>  
  Investing.com - Barclays upgraded Caterpillar (NYSE:CAT) stock Wednesday, shifting its rating from Equalweight to Overweight, while cutting its price target...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 551.85 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 555.27 (-0.6%), 50d 626.95 (-12.0%), 200d 787.48 (-29.9%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD -22.133 vs signal -24.401 (histogram 2.268)
Returns: 1d +4.4% | 5d -4.0% | 1m -3.3% | 3m -30.9%
52-week range: 510.45 - 1,064.90 (now 7.5% of the way up)
Volatility: ATR(14) 23.74 (4.3% of price) | annualised 20d 54.9%
Volume: 0.22x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 252.52B
Valuation: trailing P/E 21.81 | forward P/E 17.17 | P/B 11.75 | PEG n/a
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
Price target: mean 788.76 (+42.9% vs last close), range 575.00 - 1,013.00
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
Last 180 days: bought 45,403 shares in 2 transaction(s) | sold 32,401 shares in 1
Net: +13,002 shares (+1.2% of insider holdings) | insiders hold 1,130,257 shares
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

- [Elbit Systems Ltd. (ESLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 8.50% · 15.77% · 0.42% · 41.29% · 59.38% · 361.35% · 20,351.75%. Key Events. Baseline. Advanced Chart. Loading chart for ESLT.
- [Elbit Systems Ltd. (ESLT) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  20,351.75% · Previous close 800.39 · Open 811.90 · Bid 729.80 x 100 · Ask 737.98 x 100 · Day's range 811.74 - 828.37 · 52-week range 538.08 - 1,016.06 · Volume...
- [Nasdaq Composite Stock in Focus: Elbit Systems (NASDAQ:ESLT) Wins a Major Israel Ministry of Defense Award](https://www.google.com/goto?url=CAES0QEBxCJF11K7WI6rxkitjQSiCg8o3SzmA3fkW4YTNCf_0WCg0Ecqug6ohEa_TIJo-tlLN-EDMVmxVzNudwjATpDFpeYN_gBsbyPPn1Ww1jaSrVYmgrkOdb6wIJ8AWDjfmSDFE2AlSTjeQ1Aaw1TOiIFueZ39Tnl3IlTxffxM7AjDK4d6c_prbxPHiqccBRMiJy1D6OBqRjGdaX4PBvhWFi0FFgsdGM4F-k_fzDI29rmSlSe1mBSKp1JEuBT3Q16F1oXSOuHcWRz_-PCOVg72QWK8cA&gsessionid=2Mph_16fP0xagePv9UsIPxebhB4_9djW7iek4KpgUCZx-Z80fqwgXQ)  
  <sub>Kalkine Media, 11 hours ago</sub>  
  Elbit Systems has been awarded a contract worth a stated amount by the Israel Ministry of Defense to supply advanced defense systems several years.
- [ESLT Jun 2027 730.000 call (ESLT270617C00730000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXXTzkut6zAkGgSb3rMi3JtnMRk96BNumyyv1JVfBh4GQtuqhbwanMK1Otl17sZqGqxuKZu_fOrzPEdrzJO1XWMpsvBp1ykQSw_74Sbl31mVv4AuzQmC7iiR-yCvL7SwuLCDP8n7guHnbXvoW5ZjC_cYhyxvo&gsessionid=2Mph_16fP0xagePv9UsIPxebhB4_9djW7iek4KpgUCZx-Z80fqwgXQ)  
  <sub>Yahoo Finance Australia, 16 hours ago</sub>  
  Interactive chart for ESLT Jun 2027 730.000 call (ESLT270617C00730000) – analyse all of the data with a huge range of indicators.
- [Israel stocks lower at close of trade; TA 35 down 0.66%](https://www.google.com/goto?url=CAESqQEBxCJF1wDuooIDZTubSTfrdUPb-G9oU4wRmkg26KW9gL1fE1oCVhK1KhYFCyuDvtPKvO7vvGGM2hiYh1t0LFteleEKovH0rP1e9K_UjiNY5Z-qRrSwlFt9AvUlSpKLiHT--vNrX7Sa02G-kg-Gjx2UDvqqStUfcG745imMI5j5z8JTuXliKJsLLHmP7VNSe8ar8V3P-B3eJMxZesVRUm_czEMyxIEoLXsM&gsessionid=2Mph_16fP0xagePv9UsIPxebhB4_9djW7iek4KpgUCZx-Z80fqwgXQ)  
  <sub>Investing.com, 22 hours ago</sub>  
  Investing.com – Israel stocks were lower after the close on Tuesday, as losses in the Banking, Financials and Insurance sectors led shares lower.
- [ESLT Price Target Raised to $945 by Morgan Stanley](https://www.google.com/goto?url=CAESlAEBxCJF15HE-ys4cEZOEzkiHBdKu3e8tISJ1Mlt1ZWNf_0JtPE3_LE680haWudcZ_Qmo9Mx7WOAZsuV-9sGald73SDAZ_VxOLLJD4L1UOLIziuveCwL5CP9D9ZdLk3Dp4D1V6G0cftUYnQVQKl2ZW4llQQE5Ql89YeoWGOW6VT8JILouLifhFMllZkyMN7DCNqwYs5H&gsessionid=2Mph_16fP0xagePv9UsIPxebhB4_9djW7iek4KpgUCZx-Z80fqwgXQ)  
  <sub>GuruFocus, 2 hours ago</sub>  
  Morgan Stanley analyst Kristine Liwag raised her price target on Elbit Systems (ESLT) to $945.00 from $840.00, a 12.5% increase, while mai.
- [EquityStat Reveals the Top Stocks and Most Unpopular Stocks of 2026](https://www.google.com/goto?url=CAESmwEBxCJF1-UqCTvBcU5DrklojFwKSlHIRdbaD1QSiqr0sT0TMedCgJrXncan1z2yjT9TxKrE1nXUCmUwmOlIbX4199p3ZhoesfJ0PB21TC9pHPWnu5H9QnkN1z6mpB_VFmUYUp9DzcTLjfQ-mqfsmiBjGiJK_qwOkkYscgK_hsUPBm2R-Atih-XNvzEiGmbvJIqJPl_zG4YjoWVlNA&gsessionid=2Mph_16fP0xagePv9UsIPxebhB4_9djW7iek4KpgUCZx-Z80fqwgXQ)  
  <sub>openPR.com, 17 hours ago</sub>  
  What were the top stocks and most unpopular stocks of 2026? The top stocks were Micron (MU), Nvidia (NVDA), Dell (DELL), Marvell (MRVL), AMD (AMD),...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 817.96 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 725.75 (+12.7%), 50d 724.78 (+12.9%), 200d 785.82 (+4.1%); 50d below 200d
Momentum: RSI(14) 69.5 | MACD 24.650 vs signal 11.525 (histogram 13.125)
Returns: 1d -0.0% | 5d +8.5% | 1m +20.2% | 3m +9.3%
52-week range: 523.08 - 1,014.33 (now 60.0% of the way up)
Volatility: ATR(14) 23.04 (2.8% of price) | annualised 20d 34.6%
Volume: 0.20x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 38.35B
Valuation: trailing P/E 56.14 | forward P/E 40.15 | P/B 8.39 | PEG n/a
Profitability: profit margin 7.7% | operating margin 9.7% | ROE 15.8%
Growth (YoY): revenue +17.2% | earnings +32.1%
Balance sheet: debt/equity 22.6% | free cash flow 362.77M
Risk: beta -0.38 | short interest 0.7% of float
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
Price target: mean 854.83 (+4.5% vs last close), range 739.00 - 945.00
Recent rating changes:
  - 2026-10-05 Jefferies: main, Hold -> Hold
  - 2026-08-19 JP Morgan: main, Neutral -> Neutral
  - 2026-06-24 Jefferies: main, Hold -> Hold
  - 2026-05-27 Jefferies: main, Hold -> Hold
  - 2026-05-27 JP Morgan: main, Neutral -> Neutral
  - 2026-04-13 JP Morgan: main, Neutral -> Neutral
Institutional ownership: 26.5%
Largest holders: Clal Insurance Enterprises Holdings Ltd (3.5%), Vanguard Capital Management LLC (1.6%), Van Eck Associates Corporation (1.2%), Y.D. More Investments Ltd (1.1%), Altshuler Shaham Ltd (1.1%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 19,305,496 shares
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

- [Here is Wall Street’s Updated GOOGL Stock Price Target for 2027](https://coinpedia.org/news/here-is-wall-streets-updated-googl-stock-price-target-for-2027/)  
  <sub>Coinpedia, 12 hours ago</sub>  
  Wall Street analysts expect a bull market for GOOGL stock over the next 12 months towards the prior all-time high.
- [GOOG Stock $263: Fifth Loss, Lowest Close Since Oct 2025](https://financefeeds.com/alphabet-goog-stock-263-tuesday-fifth-loss-lowest-close-since-october-2025-bull-280-bear-259/)  
  <sub>FinanceFeeds, 13 hours ago</sub>  
  What is GOOG stock's price today? GOOG closed at $263.04 on Monday 14 December and traded at about $264.70 in premarket on Tuesday (Yahoo Finance). Regular...
- [Alphabet vs. Amazon: Which Is the Better AI Stock to Own for the Next 10 Years?](https://www.google.com/goto?url=CAESsgEBxCJF1-SfMXJCQ7qxfHdTAXhGupg9r74Ew5dVG_fsXVBkDL7f4xVn-tXPvfCmyloa_itqv3E8bQdMDYRw1gNdtMX5B9pxu6Yj4Tx_RpaetnSJg88ycm-RTescBMQm-wOdS9RxiQf55EDSDENNCPt4-GZ7vux9ZVlXJNIVeyOEbp_83EkK06DVdgLx2u-BTnmpKTvg78iW05HVjfGNwQcTiAfKSDAYEXIZ0iVmLukIaqIF&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>The Motley Fool, 5 hours ago</sub>  
  Alphabet (GOOG -1.57%) (GOOGL -1.51%) and Amazon (AMZN -0.95%) are two of the biggest spenders on AI infrastructure in the world. Between them, they are on...
- [Discovery Loop, founded by ex-Google exec, targeting $22B valuation: report (GOOG)](https://www.google.com/goto?url=CAES6AEBxCJF12sBLrn4VhGYr7hCEXFJSroUTfXDmWylA1xd_MH5U7g0P9mL8HhRzMpK6FmnE0Zuf_5NxrEHDwgstJP5ZV1jb9n3mXluh25p7l8tnR-WKXUeZPtC3cNKXxXTNryg8HRIKvm-r50R3R8hC-AdvSbE3df-cZrRI2D5TEBxk7gvc8vlDEVtXBgvPP-Qd_OoOSBzShnWhz6nXVjx70mjcq6UaPQs98TI-qXZweKevh341LkWCqsTDQAlgcZg1OtuHsQ9jCra5TRhVpfGxOAK-vnTy7tjXqjFtM-_Thsjo7zbyXpCR-09&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Discovery Loop, the new artificial intelligence startup co-founded by former Google (GOOG) (GOOGL) chief scientist Jeff Dean, is targeting a $22B valuation,...
- [Alphabet’s AI Chip Business Could Send GOOGL Stock Back Above $400](https://www.google.com/goto?url=CAES0AEBxCJF1_I-Mha5gGrV_1PCQICz1BqoPzdJVE5mkDlXAF9LOQk4_FBqNW0-ZsDS1466_Uo2sM9mXXI1guVU1WCVLLMaXIzuci7AoQaCc62tFaZVaRs8mmWp8fQKFHdHqdI-_xzwbWUtSdjkWD0jZrpvLgjgxWezOxH-k83GEC8cbWzyFJfLOp891zwHpPauTSJSKzvHh81qXXCpTQ6C4B0D0Y1DZqQ9JFbZH0X0wJue9rKJNH3hWgB_1IijoPuI972JucC9NskqQB-3V8HgU-Lt&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>TipRanks, 2 hours ago</sub>  
  Alphabet's ($GOOGL) artificial intelligence (AI) chip business could unlock a much bigger growth opportunity than investors currently appreciate.
- [Why does JPMorgan see 41% upside for Alphabet stock?](https://www.google.com/goto?url=CAESpgEBxCJF12S9xiRAgiI00cmODtMhn4y52I3Ne-amAoUg_xZLmayuudf-H2s2Wx1cZh-EFh29Xz4tB5JNND2v-DpTA48gn8T8zFqVO3vlbc6K1A8NRB0t-K-SvNOujZ5ehkYoD8R0NmitEQpM4EQh12MNycL1oGzp7RL6Sxr1CE_tP6Zz5rs6yh5-yAHnVnYg00yxgJYA_0-LFHiwaMLXSBXIPeJVTv0V&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>TradingView, 20 hours ago</sub>  
  Alphabet shares GOOGL came under pressure on Tuesday, falling around 0.8%, as investors weighed the growing threat artificial intelligence poses to Google...
- [GOOGL Dec 2026 455.000 call (GOOGL261211C00455000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXw9aX-sjK7vSooOuTZ3TWf4nVbuBg9U2AlXYwFxFV2YKWSRlCLhsThAhkKreBDJYptfMI9vckRZUfo1dSIJPs0Jp_pv2w1u1CK7RsNw6X_c-rUEurdFgoJkT-3kT44B4S1-V2Mc1AaeMHABCftDM&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest GOOGL Dec 2026 455.000 call (GOOGL261211C00455000) stock quote, history, news and other vital information to help you with your stock...
- [Alphabet Has 53 Buy Ratings and No Sells. So Why Is the Stock Down 15% This Year?](https://www.google.com/goto?url=CAEStQEBxCJF19Z8q70bs1ScLRZgvpGQttQ6PSNQlgLdqyxstYx8pvTd0PK36b3n-Jl226ko2wqKB8g8Ca9qKeMNR8k_ybGMbUo9hKVQ1P_rt8KBejW36Ewo5Tser-eVIWDqrB-nWL9V0EnpQPcLwdorsKQbuDo4IiXFmqf0WBubG705MZoZXdtcAILdESwtOX6FLEJTCQV-SP3l-REDMCNBMlnwV8Df_DnavXzwgZapSY0VTV-zwC3P&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  Wall Street is nearly united on Alphabet (NASDAQ:GOOG | GOOG Price Prediction). The stock carries 11 Strong Buy ratings, 43 Buy ratings, 7 Holds and no...
- [Four US states sue OpenAI, Anthropic, Google, and others to halt AI training: report (ANT)](https://www.google.com/goto?url=CAESsQEBxCJF1_K5v9uK80Mx_sF-GzeDm-2hf6DgG4tLfUi9V76f51NDJp9JiKAelOLFpH7dnDTJkAVhB6zeEBVc1lZPNN7GZBg-XusJPt_OyJm7QcRoojwglyYBrB689LUiBqsH_KElHlgD5Q1DyY9lxzasr5a131NyTqFuM7hr5NU_PBbHi5CDUWrBKqrdU4u4rwKdnj1Twkx3HBMwwH9p2VQStoWN5GjCKMIoFrOd7BqqMyA&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Four U.S. state attorneys general have sued major AI companies, including OpenAI (OPENAI), Anthropic (ANT), Google (GOOGL), and Meta (META), Axios reported,...
- [GOOGL Dec 2026 250.000 put (GOOGL261216P00250000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXcU1gc6hUWm5QAyjkHwBRtaNw5Ncd5Hv8QVIXfQAirQ2LW347ji7QP8gulGPb5qvdzWEnSFZ9_PlbPp0tCaNYNO4T11E0ZHubMGLMIJKpSNr2mj50DwpNVbRRHUREKjKao-05tVJDZa5CTkKKitk&gsessionid=f208cdkpRHnevfY9j3SWLivXQXaWbcCY5yn1I2C2O4bepPbSOokUAQ)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest GOOGL Dec 2026 250.000 put (GOOGL261216P00250000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 261.56 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 278.99 (-6.2%), 50d 300.13 (-12.9%), 200d 334.38 (-21.8%); 50d below 200d
Momentum: RSI(14) 33.6 | MACD -8.432 vs signal -7.097 (histogram -1.335)
Returns: 1d -0.4% | 5d -7.4% | 1m -7.8% | 3m -24.7%
52-week range: 261.56 - 402.62 (now 0.0% of the way up)
Volatility: ATR(14) 9.57 (3.7% of price) | annualised 20d 45.2%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.22T
Valuation: trailing P/E 13.66 | forward P/E 16.98 | P/B 4.88 | PEG n/a
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -26.2%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.20 | short interest 1.5% of float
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
Consensus: strong_buy (mean 1.41 on a 1=strong buy to 5=strong sell scale, 55 analysts)
Ratings: 11 strong buy, 43 buy, 7 hold, 0 sell, 0 strong sell
Price target: mean 392.34 (+50.0% vs last close), range 300.00 - 500.00
Recent rating changes:
  - 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
  - 2026-10-30 Wells Fargo: main, Overweight -> Overweight
  - 2026-10-29 Bernstein: main, Market Perform -> Market Perform
  - 2026-10-29 RBC Capital: main, Outperform -> Outperform
  - 2026-10-29 UBS: main, Neutral -> Neutral
Institutional ownership: 80.9%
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

- [HDFC Bank Limited Announces Appointment of Independent Directors](https://www.nasdaq.com/articles/hdfc-bank-limited-announces-appointment-independent-directors)  
  <sub>Nasdaq, 3 hours ago</sub>  
  HDFC Bank Limited announced that its Board of Directors, at its meeting held on December 15, 2026, considered and approved the appointments of Mr. Bharat...
- [HDB Dec 2026 25.000 put (HDB261218P00025000) interactive stock chart](https://uk.finance.yahoo.com/quote/HDB261218P00025000/chart/)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for HDB Dec 2026 25.000 put (HDB261218P00025000) – analyse all of the data with a huge range of indicators.
- [HDFC Bank Board Approves 3 Independent Director Appointments | HDB SEC Filing - Form 6-K](https://www.google.com/goto?url=CAESpwEBxCJF1y0ZzejvsH3YuCN5OJGeqJcbppKdofHeQSuCoVYB8TmYmESElWdf9HUG1JhOsAEBKyntp7wGLbGfOU8GBwyksgU-j7zV6AruxMrZuFSRDN5XOz9ZHGbzEWQuW6c7hoaR4LuEY_XdZPckrH0kUcd1o1HSAPz7FlJOpEpVsqPs9Wwtj9PHarGms4adZJfXyDBNqyDKVuW-4JgQ8oi8S5ZmK4qnNg&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>StockTitan, 4 hours ago</sub>  
  Bharat Anand, Anshula Kant and Shanti Lal Jain are set to begin four-year terms between December 2026 and March 2027, subject to shareholder approval.
- [Sennheiser HDB 630: Price, Battery Life, aptX Adaptive and What Is in the Box](https://www.google.com/goto?url=CAESgQEBxCJF19pKX0tQox0SeruVKWu5LYIUgXk9YKNiMwhLd44mvMHFIj3P0tIGf4s8PRc3Wg91rOSQWZS7u6JIxtxy0mwhNPaCtJ4apI3GqbARUw-C0BLddrTdVD-qYwdOdOFAR_f1fE605OxaUVZ2rRihILwlP5joWy_aHHGvlsCpH9w&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>stupidDOPE, 1 hour ago</sub>  
  The Sennheiser HDB 630 is on sale at $449.95 from Sennheiser, with 60-hour battery life, parametric EQ and the BTD 700 hi-res dongle included. Full specs.
- [HDFC Bank Grants 124,040 Options and 3,040 RSUs on Dec. 14](https://www.google.com/goto?url=CAESpgEBxCJF191M_52hP33mm2j94aaaq3xwmre24xX203pmP2jIrcfOoBAg4Qcb2g3qV3WRDnXf5rNqGTXge4Z9R2Mq4aMlYKReYEeWiKF4PY16LlVA4avcYFq_cbuH0lvlSv34uV1SOX7KZgoAO1Dv3gtGOLEFtHmvqKp-sBjtexfivECj0sRBMQzsyOxSzyUQUZaJ3YZUPMIpaY4ngJyNEUt1wL3K1SNS&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>TipRanks, 19 hours ago</sub>  
  Hdfc Bank ( ($HDB) ) just unveiled an update. On Dec. 14, 2026, HDFC Bank's Governance, Nomination and Remuneration Committee granted eligible employees...
- [HDFC Bank Limited (HDFCBANK.NS) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESagHEIkXX5Zo0CDEpltWh6pPWq6dM7ka31pH31yjwYyyS6cScnigS0ATZMcE5iSa9pgkEAt27nM3yupD5cmmSWiZ55coUhvDpPF-YWe1d4Bc7v0wVzpaSH0KyFnZ1oozmx-zP_8WxE7h4EdA&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest HDFC Bank Limited (HDFCBANK.NS) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [24-Yr-Old S'porean Besties Started Renting Together At 19 While Studying At NUS & SMU; Now Pay Up To S$3.5K A Month In Rent](https://www.google.com/goto?url=CAESlQEBxCJF14zKxKkAzx8HzkLofdlFYYxKp5VVsdqLT43WW71lnMeJNpfD_-kLImNLexIa81dcYoJEeSeaJA4SzKCxpO3CrHDjGWnU-QUWMqZ2VLQEYGhUu4yw-ls0yTEMdMSTdntIAu0CVWOtqIM8eks4pxUJui4vEAh5m2Aip813dJdQJ9NAmsxtPQalqsQS2_p2p1F4ZA&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>8 Days, 2 hours ago</sub>  
  Jasmine and Eqsha took on part-time jobs and gave tuition while studying at university to support themselves financially.
- [HDB Financial Services allots ₹7,000 crore NCDs on private placement basis](https://www.google.com/goto?url=CAESvgEBxCJF1zXc7xBiwhTN10EHjyr-is6xBiRHLfyTdsc4w4cir3Q5N9yvNAqtGTKsNqgjJEOnqtoUZ9zZ36Np2hl04CgkJtwuS0uWiAgFiv_HXsk58hHVcA1ZAaIr6HZReBOmrOMRIWFxu7CQ-YoXP2CmEquf9DerlqCgLc_5XdqLuWiQW-gk5VuFROI6K2rp9FpGEgTn5xKz6EG0BIC6ATtbpiPuUkShI8iRtEg2oU7_uc8vcZclzm7ff7tK0oGh&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>scanx.trade, 7 hours ago</sub>  
  HDB Financial Services allotted 70000 NCDs aggregating ₹7000 crore on December 16, 2026. Two tranches issued with tenors of 1826 days and 1118 days...
- [HDFC Bank vs PNB Share: Returns, P/E, ROE, Dividend and Q2 FY27](https://www.google.com/goto?url=CAESdQHEIkXX93nQv570NlnryqBuaIfd_nKayjAAWG7ocNsYya_MpcNeToS0Ru8WK-yDayuchm_ffjJDXdtfLLfKhOpC9XpJKvsb1GNBrKF6h8o9N77TD4jX0JPL1qAK17efedcHz3Y64K4XR0Nxb9zdV4ZMzw-mww&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>Univest, 10 hours ago</sub>  
  HDFC Bank vs PNB share compared on 1-year and 3-year returns, P/E, ROE, dividend, Q2 FY27 profit, growth and chart trend, to see which bank stock looks...
- [HDB Financial Services NCD Allotment December 2026](https://www.google.com/goto?url=CAEStQEBxCJF15GI2zI7ZA5sGF8DQE1ZmOjRjmIi1uiq6dWhK1IUORWuySsO0m6JHkb6wOysLwDMzGOfgLGsX6-YrnSlX14Ya_eYZ2rjOTxYqwtMrJi0J6n7d-MwqeyZwYAcY1c2wFYrGTE1sJxsiC3sHcQmuP5v53Mgs4uzKZ293EuYo8dt2lUqW3sI_va5nBskajzaHD6n9Tbvqm83PU76PwVDCtW3knurdEXTi_vjzEuQyRMUCpEu&gsessionid=jPTZ76lv8md4AXHvJTR6Iy4IVKT0JAQzO0inIgjH-g5EciPz6DmYjg)  
  <sub>Kalkine India, 8 hours ago</sub>  
  HDB Financial Services (NSE:HDBFS) allotted 70000 NCDs worth Rs 700 crore on 16 Dec 2026. Here is what the filing discloses for investors.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.55 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 28.07 (+1.7%), 50d 25.34 (+12.7%), 200d 24.89 (+14.7%); 50d above 200d
Momentum: RSI(14) 62.7 | MACD 0.902 vs signal 1.033 (histogram -0.131)
Returns: 1d -1.1% | 5d +0.6% | 1m +8.6% | 3m +26.0%
52-week range: 21.36 - 36.54 (now 47.3% of the way up)
Volatility: ATR(14) 0.63 (2.2% of price) | annualised 20d 28.0%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 146.86B
Valuation: trailing P/E 18.18 | forward P/E 19.85 | P/B 11.36 | PEG n/a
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
Price target: mean 31.80 (+11.4% vs last close), range 26.20 - 36.00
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

- [Netflix (NFLX) Stock Cheaper Than Disney: JPM Sees 38% Upside - Netflix (NASDAQ:NFLX)](https://www.benzinga.com/trading-ideas/long-ideas/26/12/64199678/netflix-stock-disney-jpmorgan-upside)  
  <sub>Benzinga, 1 hour ago</sub>  
  Netflix trades cheaper than Disney as JPMorgan sees 38% upside from NFL games, World Cup rights and subscription price hikes.
- [JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends](https://www.tradingview.com/news/tradingview:a7db03b3abcdb:0-jpmorgan-chase-co-jpm-declares-series-cc-preferred-stock-dividends/)  
  <sub>TradingView, 17 hours ago</sub>  
  JPMorgan Chase & Co. declared dividends on outstanding shares of its Series CC preferred stock. The release provides no dividend amount or payment dates.
- [JPM Dec 2026 210.000 put (JPM261224P00210000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXVnORllHnCXoNpRhgh8cpNh7a5gu_k0slUg851URHWTaH8sAwZuzHbe8b2iMC03CJweCb5yNa_9e8qDbrKOtmmafOLsRBuH6Awv2j5er5fLLIHvBzFDjZS-z1ZY8ihyOv25bVUg4Rns6eFSBZWkhb8lLWsQ&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Interactive Chart for JPM Dec 2026 210.000 put (JPM261224P00210000), analyze all the data with a huge range of indicators.
- [JP Morgan Chase & (JPM): 15-month S&P 500 buffered note with 125% upside cap](https://www.google.com/goto?url=CAESjwEBxCJF1zEnLzoKPngmcC82pKIzehTPl1RsEYO0X_0LqcxhHzW8iV2_ibtsdgH2TjGFVR5wycGP-n6ItbMaM2Jt_MP5eM3OkOaqmcRGVexbQjhBeRtqZWjaem0CRoWadsJ7v0TnpQFXNmE8GLFYyljQ38qYm0Fnfb5yTFlWboy3j_J9sKjdFgm3TQ1D4wWMlw&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>Quantisnow, 2 minutes ago</sub>  
  JPMorgan Financial files 15-month SPX Buffered PLUS note, 125% upside leverage, 5% buffer, max payout 116.85%, maturing April 5, 2028. Leverage factor: 125%.
- [What Does JPMorgan Chase (JPM) Face After Trump Added A Defamation Claim?](https://www.google.com/goto?url=CAESuwEBxCJF1_-PLwT2j1DAZSsylzD1fzLAqxObV3hLdbsRu-vJ8zK4FCSgGrv--uONXhOphWlkyf5H03zg6Nb_Hqxs0IRcfTVwifyIjftk2Moul5YseyaCqVxekQ_nXQiZZvxXWCSz3ItkPAxJVYLRXBAbcBXm_efwN5Fsxa-eFa64HdHTugWRaGwrPnKRBebngVSr4HdyGx7VMVCUmAu3NVbxK-_EoTc5DiTNuisv42O-kuiatsT5BoaeBGFn&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  JPMorgan Chase (NYSE:JPM) is facing an amended lawsuit from Donald Trump that now includes a defamation claim over account closures.
- [The Dow Plunged 3,000 Points in 4 Days. JPMorgan Warns the Fed Could Make It Worse. Here's What to Do Now.](https://www.google.com/goto?url=CAES-gEBxCJF1xapeet7zVbx5cu5K3pPEti3sbScrcAP9wRjRyHlGKbhLkwABxKR2EI8pm00ueSXWzltnerQCRx28QA4I1xY8Xx0mgZWqrMp29ztYl_d6HM6Mr4hQMt33hcNTp_Ar8n_5j0ihqUHrnHcW5PSJjBNquVjcqT2bv9n9JiW3CVewVVYWAASh-zyxsczXPABIBFjMsl1PaHNF9L6Gu6NZHgSTPXuU1xC4F4JQbTxluQeLWdWZlevOW3cSvBa6M2VLllkViaWUhWEzrmIaaKC-LhpDOYkj3u1CsojE66oL2hJeqxJjDK7RBRidViRUS9r0WmJAHjO2Ngr&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for JP Morgan Chase & Company (JPM-N) from The Globe and Mail including charting and trades.
- [BofA Securities Maintains JPMorgan(JPM.US) With Buy Rating](https://www.google.com/goto?url=CAESoAEBxCJF17zhCln_0Oy_BC6shrQl4n-jgrV171QlEXsk2eQ8dkh12D_JJbvAlY6vg4SQiWozVr4oZbIrQKOjUCSfblR6RPkhwkhVcOBXzC3xcImys99VvxnEtffYiwQA5ZAbQ_3g5F4d8TgG6zXV3eOHrlxVBAjJ5FoPhJKBdYe2YYt3jIlPn9VqeFYBiv87ncQ00jKPeVAJ5ghaWHAkvHWv&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>Moomoo, 21 hours ago</sub>  
  BofASecurities analyst Ebrahim Poonawala maintains $JPMorgan(JPM.US)$ with a buy rating.According to TipRanks data, the analyst has a success rate of 64.1%...
- [JPMorganChase Declares Preferred Stock Dividends](https://www.google.com/goto?url=CAESpQEBxCJF1wQNDZhk39JZvWgfG48tok9xgkJq0P6Ed0_Mvjr_Rk3_lsvhzvDs00BBGatsbn8BU5mWFOFHhGI0tIAaEhetNm7GGwv0TdPdPA-1ECOCCl8l5xnjVDwKuubQd54IW8jB06YWH4zVv6bIG8VBSnfrZLmqbRNCZhssVP27IFMCfPkFt_rwiq_Bfoe2o1OlNeEgUjNrAFNmynBsQW5uJ1nEozU&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>Business Wire, 17 hours ago</sub>  
  JPMorgan Chase & Co. (NYSE: JPM) (“JPMorganChase” or the “Firm”) has declared dividends on the outstanding shares of the Firm's Series CC preferred stock.
- [Wrapped JPMorgan Chase Tokenized Stock (xStock): Funding, Investors, Team and Key Events](https://www.google.com/goto?url=CAEShQEBxCJF100oATxj6DB4tNap36fy10LcEO6lcP60KzOIJacUjqv8X2bU-VekLZkRbpkUJjMoeZWLh3VKfHJhHHcPlui44DR-Ab_N_uxxENi-I8TuLEwkiXTDu5odzMtrwp_8O0w6SC7B0uJBzmaMm9oAOR9pj_MyCJSuEZQFRRJo039OCQqA&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>CryptoRank, 8 hours ago</sub>  
  Wrapped JPMorgan Chase Tokenized Stock (xStock) represents a share in an ERC-4626 vault holding JPMx. Depositing JPMx mints wJPMx.
- [Bank of America, seven other banks to pay $408M to US cities in muni bond case (BAC)](https://www.google.com/goto?url=CAESrgEBxCJF13TNYvIyVr47hjp4as5FAfh4ph6SnPNCHz2pCEyens_bRDgbDghve3-hLmzriEJ1Nu5DXjPkA5so7-Pl1oPgJEP_yqiwepWz_qe562KPoZ0rc3Jsc6PZCPRkVaxTXAlv-wRKKyWs_Jv-r7bkExSaHRXw6WkRJIsU285wego014kc4E-TMaWBldxJ6Dtwg8E_fdYAiEmPCRBxn5zg1Z9Z71Wn108r5hTU_CY&gsessionid=nGZ9hQ5iyVV_u7KeEkuE7fjpbWeKaWpUBjDuwyJJg4KfuQr49rB0Rw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Bank of America (BAC), Barclays (BCS), Citigroup (C), and five other banks agreed to pay a total of $408M to U.S. cities to settle a class-action suit over...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 289.50 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 312.88 (-7.5%), 50d 327.54 (-11.6%), 200d 325.63 (-11.1%); 50d above 200d
Momentum: RSI(14) 23.3 | MACD -10.076 vs signal -7.426 (histogram -2.650)
Returns: 1d -0.3% | 5d -7.4% | 1m -14.4% | 3m -17.1%
52-week range: 282.84 - 365.18 (now 8.1% of the way up)
Volatility: ATR(14) 7.28 (2.5% of price) | annualised 20d 22.4%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 768.80B
Valuation: trailing P/E 12.30 | forward P/E 11.29 | P/B 2.19 | PEG n/a
Profitability: profit margin 34.6% | operating margin 44.8% | ROE 18.0%
Growth (YoY): revenue +10.2% | earnings +9.9%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 1.03 | short interest 1.0% of float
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
Price target: mean 372.92 (+28.8% vs last close), range 312.00 - 425.00
Recent rating changes:
  - 2026-11-02 UBS: main, Buy -> Buy
  - 2026-10-15 Citigroup: main, Neutral -> Neutral
  - 2026-10-14 Truist Securities: main, Hold -> Hold
  - 2026-10-14 Barclays: main, Overweight -> Overweight
  - 2026-10-14 RBC Capital: reit, Outperform -> Outperform
  - 2026-10-14 Morgan Stanley: main, Equal-Weight -> Equal-Weight
Institutional ownership: 75.6%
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Is Everybody Paying A Premium For Lilly Stock?](https://www.trefis.com/stock/lly/articles/635245/why-is-everybody-paying-a-premium-for-lilly-stock/2026-12-16)  
  <sub>6 hours ago</sub>  
  Eli Lilly stock costs about 44 times what the company earned over the past year, while the S&P 500 costs about 21 times. When you pay that much,....
- [LLY Jan 2027 1315.000 call (LLY270108C01315000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/LLY270108C01315000/)  
  <sub>5 hours ago</sub>  
  Find the latest LLY Jan 2027 1315.000 call (LLY270108C01315000) stock quote, history, news and other vital information to help you with your stock trading....
- [LLY Jul 2027 1660.000 call (LLY270716C01660000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX3CuRBm13UvxZIx7-7qaCzbGMYddqYaDXEDEiI7KIfM84OE3REgri7Nj0BgwUfnDlkdEx08EXvv7pn9u-Tk0G8b-ghCOSb6fJlOQm0GiOL1WszxLVwXAdrlByQSmH4TDYSTH8CJaIOXqxtLPo&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>5 hours ago</sub>  
  Find the latest LLY Jul 2027 1660.000 call (LLY270716C01660000) stock quote, history, news and other vital information to help you with your stock trading....
- [LLY Dec 2026 1445.000 call (LLY261211C01445000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXxFzoMtUMzIFZs3ll1mKtc2j7ZQo8MAezgj698BVEovMtRzO702MqDQuPMm2jSwip3zjHYoEJydYwFv3zoawj0NZbXMYqsEc8m2-aHZxM3wHAowjFxNolZvylkjOH7bR74R_9Lxe2w-_qVrVQE3bOLpON&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>5 hours ago</sub>  
  Interactive chart for LLY Dec 2026 1445.000 call (LLY261211C01445000) – analyse all of the data with a huge range of indicators..
- [LLY Jan 2027 1020.000 put (LLY270108P01020000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXth3OMjhGtmbKA0--ny0VeQsRyXftdWWSqUH6aVhC_StRP49EoNR-ZHlKMdvkP9d1lUbNJ-Pe-Pw4PlAofLzCVbEfGjU_QIRQlPj0CzAJAua6-LrBWdLViz3X0VrgtDWJuIPjhcDi90dPXWPS&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>8 hours ago</sub>  
  Find the latest LLY Jan 2027 1020.000 put (LLY270108P01020000) stock quote, history, news and other vital information to help you with your stock trading....
- [LLY Dec 2026 1620.000 call (LLY261231C01620000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXX3GdTkZCcgy-8XpLgoE2nQX_ruLI5qNL0ULa-rsPY2MBiaxDeQinWqqavZJ02oyQ7R6qUvaMFBMsYxv7AZG5ckWExHDoQqxVmgn457tKZMwGkNY4kjxytKNHA1Sow7QfvfpNpIHQBK33Byp8jXlKmnDGp&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>9 hours ago</sub>  
  Interactive chart for LLY Dec 2026 1620.000 call (LLY261231C01620000) – analyse all of the data with a huge range of indicators..
- [LLY Jul 2027 1600.000 call (LLY270716C01600000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXbJs-boNTMEoBD3nKANeXS9rwhF9JMHgvXM-flJF28T6Eb5RsTsWzS_KtfgH39fn4ZkODJLmpFtSan2GxS1ZA0NuDibizUkDNsz4A322yuzXT5RN3kmeX2L2o3nrYeYhqi3fpie2Ln57OUvnt&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>10 hours ago</sub>  
  Find the latest LLY Jul 2027 1600.000 call (LLY270716C01600000) stock quote, history, news and other vital information to help you with your stock trading....
- [LLY Dec 2026 1410.000 call (LLY261218C01410000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXsOSSjFXta0z3xVxnjsMtgyjZ4HnJu_fPS6622lzpLUggSRU5bJYJwgV8FCKI-tOt7LBfoB7NzA1G_eQjQA7CdwlVaRnPIdZ93nkLqxbgOSz-MyjVsXd-6RcA41qudvSojsHLfvGG5NkDUiKz&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>15 hours ago</sub>  
  Find the latest LLY Dec 2026 1410.000 call (LLY261218C01410000) stock quote, history, news and other vital information to help you with your stock trading....
- [LLY Jan 2027 1325.000 put (LLY270122P01325000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXTB6fPncNap_yyOTFx53sw7trKoNgGHfc9XomccPNPXigN5YAJkRVdGvPwIDtdcsGEIASPLtA1GkzQQzr8X02ZVfqkCo2NG_HX8R1rZOHhYqNsTZgj6KvsuZ2ywVIZldnJPl-NH3yUyqvqd5M&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>13 hours ago</sub>  
  Find the latest LLY Jan 2027 1325.000 put (LLY270122P01325000) stock quote, history, news and other vital information to help you with your stock trading....
- [LLY Dec 2026 930.000 put (LLY261224P00930000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXfNKMKcrHrRXqS7ki6idtKnNH0O7i1CqZ9ZYxi7E1A8u2IGIevwiwXDXMxAUeSLk4ECrIO4TPBzCcpo3u4msJDKFRmvQv5z-q8XHjJyi-Y7hGkpKXl1CUXQhYgzJUI7PdMN0cc9LyycPG95iS&gsessionid=Il4AQGekBadJHvE6VkIU3ad9A4X_4LPvSwl5aWbmLgE5X8AzZxVi7A)  
  <sub>14 hours ago</sub>  
  Find the latest LLY Dec 2026 930.000 put (LLY261224P00930000) stock quote, history, news and other vital information to help you with your stock trading and....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,333.16 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 1,384.19 (-3.7%), 50d 1,345.20 (-0.9%), 200d 1,148.22 (+16.1%); 50d above 200d
Momentum: RSI(14) 41.1 | MACD 1.291 vs signal 13.102 (histogram -11.812)
Returns: 1d -1.1% | 5d -5.3% | 1m -6.9% | 3m +15.7%
52-week range: 851.21 - 1,443.50 (now 81.4% of the way up)
Volatility: ATR(14) 36.45 (2.7% of price) | annualised 20d 25.5%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.19T
Valuation: trailing P/E 43.78 | forward P/E 26.09 | P/B 29.50 | PEG n/a
Profitability: profit margin 31.9% | operating margin 51.3% | ROE 86.0%
Growth (YoY): revenue +38.6% | earnings +16.3%
Balance sheet: debt/equity 122.9% | free cash flow 9.34B
Risk: beta 0.40 | short interest 0.9% of float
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
Price target: mean 1,528.23 (+14.6% vs last close), range 960.00 - 1,795.00
Recent rating changes:
  - 2026-11-09 Jefferies: main, Buy -> Buy
  - 2026-11-02 Cantor Fitzgerald: main, Overweight -> Overweight
  - 2026-10-31 UBS: main, Buy -> Buy
  - 2026-10-30 JP Morgan: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
  - 2026-10-30 Scotiabank: main, Sector Outperform -> Sector Outperform
Institutional ownership: 85.8%
Largest holders: Lilly Endowment, Inc (9.6%), Blackrock Inc. (7.2%), Vanguard Capital Management LLC (5.7%), PNC Financial Services Group, Inc. (5.5%), State Street Corporation (3.9%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 40,739 shares in 41 transaction(s) | sold 294,887 shares in 7
Net: -254,148 shares (-12.8% of insider holdings) | insiders hold 1,728,045 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-02 HAKIM ANAT (General Counsel): 5,000 shares, 7.01M
  - 2026-08-17 JONSSON PATRIK (Officer): 6,500 shares, 7.64M
  - 2026-08-10 ZAKROWSKI DONALD A (Officer): 2,000 shares, 2.37M
  - 2026-08-07 HAKIM ANAT (General Counsel): 5,000 shares, 5.95M
(40 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [MELI Jan 2027 1320.000 put (MELI270115P01320000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/MELI270115P01320000/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest MELI Jan 2027 1320.000 put (MELI270115P01320000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1325.000 put (MELI261218P01325000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/MELI261218P01325000/)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Find the latest MELI Dec 2026 1325.000 put (MELI261218P01325000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Jan 2029 840.000 put (MELI290119P00840000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX9W1PVvbeLeYpNValxHC9Rw_YpU4YLgK6rigGem69TR24Se-aWNkdYQFLpMigoYHETAmEutuUNFMp_nfF78bszOCgKp3mUURnCnI0K7VKrmToM2ceQQ_cldQbwWus_ZH60XcRattW9RVu7Bzndw&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance Australia, 5 hours ago</sub>  
  Find the latest MELI Jan 2029 840.000 put (MELI290119P00840000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Jan 2027 1545.000 call (MELI270108C01545000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX3R7vlguSIpJmzr0w1ZARynGSHrCxE9VZkVI05X0a2Gy6emwOsxvBROypEGX7ZLeKPA-0llzD9TG5JqLBzjCGehW0SEjqyeFfJXosX_ZTHKozHLOS_ueWOxQifbOORMv-rGa9GcvnurKfXRl6aA&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest MELI Jan 2027 1545.000 call (MELI270108C01545000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1490.000 call (MELI261218C01490000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXVweosG0Y_FwyXJmvNdCZ56xsS421t8g2BuVFW0sVEyl44r1ZUXnvYByq1tNRdRbGyPJDjDgHP10NdYeSX0Xx5F1pqGo-YoWVkEph2NMz6CA-05l-lpuOIFtP8MfS9UP_MX0u0-ZI8iAijyu2mQ&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Find the latest MELI Dec 2026 1490.000 call (MELI261218C01490000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Jan 2027 1555.000 call (MELI270108C01555000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXsPh-t52PoSsjQWrlyOKHrrM3veKVzyUHB9K6PKckqFsgcSGIimgmKzhXFzhmKDPJGJSCmjMY-KqAW7EtIsvGf_kPvh5YYI2HHrjWO3f9OrbgaNPDkYLkSmVqEIy3akW3Ri0hEEFzrVdlYrvNrQ&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest MELI Jan 2027 1555.000 call (MELI270108C01555000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI261211P01255000 Interactive Stock Chart | MELI Dec 2026 1255.000 put Stock](https://www.google.com/goto?url=CAESbwHEIkXXm5N9cSstVFmOtHGaNLJdqW4Qf_iaPbH96qKt7ESGbRwYnq_-gbepg75ga6ZgWe4IfZFOkOBPVvEA72Qek9iX5KOwzDYEQIP1ndNZreNycp3bqctUVbmeMw3jJVWROMmp0vvv1of0BnUURA&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI Mar 2027 780.000 put (MELI270319P00780000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXaX8ZtD26s0yM6RFa8lFXwz1eTSrMEoy68HXzQ7lPmmm8-3JesRxm3fOw5h7VIFoh8xmZvAWTEfpXKyyremaYN5h3p89GgyoaRc8qfjE4XE_kP8GrumCkDamqpVn5QddLSbAwzDg2zn8yMkZk5A&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest MELI Mar 2027 780.000 put (MELI270319P00780000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1180.000 call (MELI261218C01180000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXSIeJT8FFzdBQ9yB_yEE_IPe34ww0-DcBMZ9DnLzwQuYf63uzJi1eXaMlafAnDZ07jwAUEuKu8_CB4TM2YgY3-cx7Z7Itfic7HjHgIZZ1x8xouidEI6x9WwECvbVQw-J2m003C9C_B2z0wiMxCx29gL8HXg&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1180.000 call (MELI261218C01180000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1280.000 call (MELI261218C01280000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX-ec8hZ6G6mQSg0wTeFotxftyo2CGawvVNmuJuc-uysvBQbKHdLrHRLLEbjGrYgWz2ginjp40E--qgya4zg90ebeNAiJxzetu6YyJxuR9ZENcY9OK0mD2eOW0kxvz6PFBbIG06fvJ29WSUwSLAw&gsessionid=iMgOyO_2wWwSSKfEhTSMOSlUWh2yC5nlX7mfShVzf7x0o5TNeVOgfQ)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest MELI Dec 2026 1280.000 call (MELI261218C01280000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,419.73 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 1,456.28 (-2.5%), 50d 1,601.58 (-11.4%), 200d 1,728.55 (-17.9%); 50d below 200d
Momentum: RSI(14) 40.3 | MACD -42.045 vs signal -43.825 (histogram 1.779)
Returns: 1d +1.8% | 5d -2.9% | 1m -2.9% | 3m -22.2%
52-week range: 1,355.00 - 2,295.00 (now 6.9% of the way up)
Volatility: ATR(14) 54.84 (3.9% of price) | annualised 20d 38.7%
Volume: 0.20x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 71.98B
Valuation: trailing P/E 37.77 | forward P/E 26.81 | P/B 8.78 | PEG n/a
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.7% of float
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
Price target: mean 2,129.68 (+50.0% vs last close), range 1,600.00 - 2,700.00
Recent rating changes:
  - 2026-11-11 UBS: main, Neutral -> Neutral
  - 2026-11-09 JP Morgan: main, Neutral -> Neutral
  - 2026-11-05 Scotiabank: main, Sector Outperform -> Sector Outperform
  - 2026-11-05 StoneX: main, Buy -> Buy
  - 2026-11-05 Cantor Fitzgerald: main, Overweight -> Overweight
  - 2026-11-05 BTIG: main, Buy -> Buy
Institutional ownership: 81.4%
Largest holders: Capital Research Global Investors (6.0%), BAILLIE GIFFORD & CO (5.8%), Capital International Investors (3.9%), Capital World Investors (3.7%), Morgan Stanley (3.1%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 3,539,143 shares
Distinct insiders: 1 buying, 0 selling
Open-market purchases — insiders spending their own money:
  - 2026-12-08 SANDERS RICHARD A (Director): 3,500 shares, 5.03M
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

- [Microsoft (MSFT) Stock Moves -1.30%: What You Should Know](https://www.nasdaq.com/articles/microsoft-msft-stock-moves-130-what-you-should-know)  
  <sub>Nasdaq, 17 hours ago</sub>  
  Microsoft (MSFT) closed at $422.62 in the latest trading session, marking a -1.3% move from the prior day. The stock outperformed the S&P 500,...
- [MSFT Stock: JPMorgan Adds Microsoft to Analyst Focus List With $625 Price Target](https://coinpedia.org/crypto-live-news/msft-stock-jpmorgan-adds-microsoft-to-analyst-focus-list-with-625-price-target/)  
  <sub>Coinpedia, 9 hours ago</sub>  
  JPMorgan has added Microsoft (MSFT) to its Analyst Focus List as a growth strategy pick, maintaining an Overweight rating and a $625 price target. The.
- [Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.](https://www.google.com/goto?url=CAES5AEBxCJF12ecNM-0dnyiyn6fQIcQVH-BgvCdH14zQ_wWQhUy4a8yQqoOoiL_d57DzQ2x_nLPwNfs34Fj7gI8iYpQr1xIt_wkGsdHZ_USatGbrwAxoJfi-G0_8A1xefP1OFbmBVVdehdFvey1gFbw2efy-qoGDP2AtY5augQC4VaHDdyWLFEuVuc0SYOXDE0ua5rOq2pju00KTSYtY_pg_aaBp7vAw-VkPUg2X28D4sUIQcn9PTNYBubsPXaTDFzCsjwCn0CoLL6bHGy6xp9DNYijTBlGziA2g7X9pmoZSfAXdUG8Zqs&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>The Motley Fool, 6 hours ago</sub>  
  This year's loss looks a lot more like 2010's than 2022's, and what followed those two years was very different.
- [Microsoft Stock At $422: Can Your Money Wait Years?](https://www.google.com/goto?url=CAESqAEBxCJF1xba7ez9pp8PvNNgRO1AtyCgvyX52mgp91dNFcpT4At8o76kXXGitKavSSyHAyII4okK7a0lj-p73qyJ9UKtrkk3KgrD9Jc4zJXCeON1QUA9YpquyAx3YGB5yhFp1Rk62qb0-IApD1ow-Ts9yngsF9h6vED_YJ98YOE9sWy6Q_EtBidpLxjcsJuQtK4elxnn4-OtqBTW1OsOivsISKdKiMf3XqU&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>Trefis, 5 hours ago</sub>  
  Will Microsoft stock recover? It has come back from every big fall so far, and most of those waits were over in months. But one of them lasted nearly 17...
- [JPMorgan adds Microsoft to favorite stocks list, saying it is cheap](https://www.google.com/goto?url=CAESoAEBxCJF1wj6FwQuxtMBvw-RHHwFXTw3o48lUJdcJ8EZUYOtONrpmJw7UZKXr6lCPXLMiN1q-QAXgd32k0t9xyCjZCvMwF65_bk0kdiPskjF8Zs-TnbCXVCC1Wdas86Wm6UcRsZwBU6wChllPCAnztBLvcnF7kJARSZFKD9NM_UJytp-8AlZItUBfWvrEFgsdiHwJ4tqBcTMiLSXpwK5iDg8&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>CNBC, 21 hours ago</sub>  
  Microsoft is looking cheap, so it may make a good addition to investors' portfolios, according to JPMorgan.
- [Microsoft (MSFT) Stock May Be 44% Undervalued On Cyberattack Fallout](https://www.google.com/goto?url=CAESvAEBxCJF1x-0xsdY0nvqKssWEvkp7AP6ZLUpMzinh-s9o7aUtGwUMcKmDNGJo1wEnQKd845PMAxftw80Qi4jRllOYhSac3d4j-nboKOVs24xFTRnACJ730fRnQNkQSUU8dZrhPL0PCeaIoAMyjhKqOYierm1KRXvoWbKnerEfmMmlGFFadpZGEkRRJACOGAsz9a0EVanfIrBkll0UzaYanjyYGGQLsnuHd640-bZr-2jBLFW8L0f0fyJ66o_Ww&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>Simply Wall St, 1 hour ago</sub>  
  Microsoft shares have pulled back over the past year, yet over a longer horizon investors are still sitting on sizeable gains, which raises a...
- [24% Microsoft Stock Crash Sparks a 2027 Bull Case as JPMorgan Sees AI Fears Overdone](https://www.google.com/goto?url=CAESmwEBxCJF19es4ThED139Ejfgma5sYGF10zE3XM_0tCehST_4qH4VhYumswWhKeA1k4HvaKPRrVIgmHbEl692AwMAl2WWFRKbERxXIwYA_ZXzY7OvhBvBTOIy37iZeYH0nkw3_nebi309ubSllBfkNF1sP8xZ7qZPmB81HfTlWkr73A8L86IY6TGT_uHHrOnAEv-64DvxtJr1wPc2_g&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  JPMorgan added Microsoft stock (MSFT) to its Analyst Focus List on Tuesday as a growth pick. The bank called the shares' 24% slide from their November...
- [Microsoft Stock Called Oversold After Service Outages](https://www.google.com/goto?url=CAESmwEBxCJF142oSCRCWXmtxxEjZ8AL4Yllf8fHRaBYuQAUwbn7iZhpAMXCxq7TOPSlXuE2jH8wUv1uGUV5UkEr1Td2zVH3-JmggcYsrUUVIm23XoxRxzMRof_W_czCFci89WQFB_8H_hHs3L3BnjAu0I9T9wkKprmkWYxa1sk0XXt0wGAUwDsuM1Qnfwd7mec6JimLhYAgMV3dcfdPTA&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>Investor's Business Daily, 17 hours ago</sub>  
  Investment bank JPMorgan believes the pullback in Microsoft (MSFT) stock after the software giant's recent service outages offers an attractive entry point.
- [MSFT Jan 2029 460.000 put (MSFT290119P00460000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXpuD-hFkiD6VAE-O-sewau766pOH6KS8CQqqQUc8WRnP8hG8kql8StzIcEx8QBA4H_sTzHejDzJlQRq7HNtGrivzeh2Vn4CSgc-6NMpbCGqN0BLZ86IAaM2APHvsqG3FDStbKSD0wbJ8FEq9S3wmSBPhMCQ&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Interactive chart for MSFT Jan 2029 460.000 put (MSFT290119P00460000) – analyse all of the data with a huge range of indicators.
- [JPMorgan Sets Microsoft Stock Price Target for 12 Months](https://www.google.com/goto?url=CAESjwEBxCJF1_-TkNndmaDzOq9lz8LuOy9eqeW9VyKyHStUc8uiVgRsJE-0ANgZEVo_ivxRMlP0ERMI8OVT_juGLtISjSqDLDmJiQLPe6X1q-w_pkzOQEvKGhKq3thfepr-LjleeAi2G7n44PFXJ8NPJjHzdsh0_PEtQ_ilul0Sojmq3l60K3RtTpS7yKFcq2H2Yg&gsessionid=lS3uaN-3q4g8_4U-4FMkwpp6nVvndujE2XCPcmY2mHP_v8R_UrAH9g)  
  <sub>Coinpedia, 14 hours ago</sub>  
  Even though Microsoft Corp. (NASDAQ: MSFT) stock has capitulated by more than 24% over the past 2 months, Arti Vula, a Wall Street analyst at JPMorgan Chase...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 421.48 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 468.28 (-10.0%), 50d 505.04 (-16.5%), 200d 449.01 (-6.1%); 50d above 200d
Momentum: RSI(14) 27.6 | MACD -22.558 vs signal -17.985 (histogram -4.573)
Returns: 1d -0.2% | 5d -8.0% | 1m -18.6% | 3m -15.3%
52-week range: 352.83 - 555.80 (now 33.8% of the way up)
Volatility: ATR(14) 15.05 (3.6% of price) | annualised 20d 33.1%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.13T
Valuation: trailing P/E 22.00 | forward P/E 17.41 | P/B 6.65 | PEG n/a
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.06 | short interest 1.1% of float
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
Price target: mean 634.70 (+50.6% vs last close), range 440.00 - 870.00
Recent rating changes:
  - 2026-10-29 Bernstein: main, Outperform -> Outperform
  - 2026-10-29 RBC Capital: reit, Outperform -> Outperform
  - 2026-10-29 Citigroup: main, Buy -> Buy
  - 2026-10-29 DA Davidson: main, Buy -> Buy
  - 2026-10-29 TD Cowen: main, Buy -> Buy
  - 2026-10-29 Scotiabank: main, Sector Outperform -> Sector Outperform
Institutional ownership: 77.0%
Largest holders: Blackrock Inc. (8.2%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.3%), FMR, LLC (2.7%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 518,297 shares in 16 transaction(s) | sold 238,192 shares in 8
Net: +280,105 shares (+3.4% of insider holdings) | insiders hold 8,614,385 shares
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

- [If Wall Street Is Right, Nvidia Stock Will Be Worth This Much in 2027](https://www.nasdaq.com/articles/if-wall-street-right-nvidia-stock-will-be-worth-much-2027)  
  <sub>Nasdaq, 1 hour ago</sub>  
  Nvidia (NASDAQ:NVDA) stock is down 32% year to date as the market continues to digest the turmoil related to CEO Jensen Huang and what it means for the...
- [NVDA Stock Drops To 20-Month Low: CEO Jensen Huang Reportedly Revealed More Affairs Than Previously Disclosed](https://finance.yahoo.com/markets/stocks/articles/nvda-stock-drops-20-month-021552072.html)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  Nvidia has lost about $1.6 trillion in market value since Huang first disclosed an extramarital affair in early November. President Donald Trump continued...
- [Five Reasons Why Nvidia (NVDA) Stock Price is Falling?](https://www.google.com/goto?url=CAESigEBxCJF12YxCrdm_bUT4kWjW9VGeculmKEQ9aGPy4ELVIWYv8A9Z3VekcFYKp0gG1jSU4QV0AE2ncmP0L0rFAh1cSbPD3Q26-1k7YRbesh7UyP8rf1hHMIzfMKITU0-uN9kxK6Aj4RFhgeGabcEEcXWOZ-GI-iOVgo00hYkJ7vn9meAqDk-eEf7x8g&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>Coinpedia, 3 hours ago</sub>  
  Nvidia stock price has fallen to a new 52-week low near $120 as concerns over AI spending, delayed customer payments and rising inflation weigh on.
- [Here are Wednesday's biggest analyst calls: Nvidia, Apple, Anthropic, SpaceX, GM, Caterpillar, P&G & more](https://www.google.com/goto?url=CAESjwEBxCJF16Y3e_9vrOL9sbltaX9AuC7pbQoGFoBxJP-5LT31uzHjja6d5VDSrvUL_d9pAKjqjani8WJr_Bjypk4fPbrKJQma19LRsy_fc7wyyAwENEGE9Sin6LcLt2u6tejmToS2ZCAMPxVERVZswpB72dazE8MvoA83OCkPcZ5dwVLBNQFIUdqs_fg0SbYZHg&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>CNBC, 56 minutes ago</sub>  
  Here are Wednesday's biggest calls on Wall Street.
- [What's Going On With NVIDIA Stock Wednesday?](https://www.google.com/goto?url=CAESnAEBxCJF17CILAt3XOv7W83C0eVREF6eAOaCyvBDEtVVwntBq1wh5NxjXAVZUFEUXSf_Xr7NqQSxebkLEcTTaAMEAfygyp9Ik43E2rNj9b6PTaO-4BlJY5WfyM-H-kZ2Py813vuNhHPn6sAprBKujkk3GWjZS4VODOdxor92KRdpLcMeYFYHGx53FRkuGjQSE3BXG1WUBNUgchoXk9w&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>Benzinga, 4 hours ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock climbed nearly 2% in Wednesday's premarket trading, recovering from a sharp selloff as Oracle's strong earnings helped...
- [Nvidia Stock: Hold Your Breath and Sell. The Stock Could Drop to $100.](https://www.google.com/goto?url=CAESjwEBxCJF1w2170kqqTt2wtiRlJHj2OjC3-v_467gg_tTnv9px6dFYk3heiBYF3HPOVQHTpXayMsTS38Mkc7-3dNOwqHNwYPsRiWI6HnU2OJfyVUTVw3VETixURWyNg30emqMBiaSBGkWvXVuHytY3pwemyntwkxExFVBHjDE35M5faKabkATs4fmS8zrFGHFqQ&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>Barron's, 10 hours ago</sub>  
  It's time to admit defeat—and our mistakes. We're closing out our recommendation to buy shares in the GPU giant. We will re-evaluate when the stock hits...
- [Nvidia Stock Is Down 33% in 2026. Is It a Buy Before the New Year?](https://www.google.com/goto?url=CAEShAEBxCJF10xLOO4ap6T0-Grxj-AtqOOBDcq78IlI4uHnWz-XElcULDd07zmemBItp0KwKiX817EqTDh-bgF8J7J5HdJ4mF8wR-CSwJ4EioKbYGdl8lalKlxATVVAK_g9F7JEK_ohZNQCKE0n4LRNzeUrazSULcuQMueHIJJEpDlrpfZ7q-c&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>Nasdaq, 36 minutes ago</sub>  
  Shares of Nvidia (NASDAQ:NVDA) climbed nearly 30% through early October, but a growing list of concerns has pushed the stock price down over the last two...
- [Nvidia Is Now Down More Than 50%. History Says This Is What Happens Next](https://www.google.com/goto?url=CAESkwEBxCJF12cFlr0Auws2dxkH1w4rbJ5xkQCXaKbV2-O59On_MYeYsOOwo532iqSKA9c-rrm8jkRN6Vhd6fsX6yJt_esTxPjlyTJw24JnFdYqGtLYaWB_FzF_ovtvk3FfxJsmsW5Vxbc8rjVaHZ0yMZSAG6Fglz_s7TZxf9D7CmdwvrAh8fs1TFGbW0srsJRzeMlRizY&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>Yahoo Finance, 7 hours ago</sub>  
  Things are going from bad to worse for Nvidia (NASDAQ:NVDA). The stock hit a new low on Tuesday, falling below $120 a share, and continued to slide in...
- [Nvidia stock halves from October peak: More pain ahead?](https://www.google.com/goto?url=CAESwwEBxCJF15cQSr7x3NCMZuZC6bwYoHNVkR7XYEmRXw-8zTlK2hrh-DJb2RC5LENq2HqNII-yMvbNlwtykyoeuCeA4sYQQ1GYVTYIv7aPtglYK7-eXbPLA8FrO86P0fxti_u2ifGR9q3QQruxrm687NPclwVLpZQDOP5xSlwTD2T0ejZgesgGuo52ZDJrEUJtDzQezOSJkDyI4GLg-pH7aczsg4w417hfsErmVFKzwZL4PEgk3XbvaKGWQtfbu-RcC8s6zAc&gsessionid=aaXAHrTksAMWw53ZBAF2HS4ZhQPzoJ2SotyOTDoyCL3gWyBFNZ8T6w)  
  <sub>TradingView, 4 hours ago</sub>  
  Nvidia's NASDAQ:NVDA stock has halved in value from its record high in a little over two months amid deepening scrutiny of its CEO Jensen Huang,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 123.06 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 140.28 (-12.3%), 50d 177.91 (-30.8%), 200d 199.37 (-38.3%); 50d below 200d
Momentum: RSI(14) 32.8 | MACD -15.302 vs signal -15.114 (histogram -0.188)
Returns: 1d +3.2% | 5d -7.3% | 1m -21.2% | 3m -43.9%
52-week range: 119.22 - 239.24 (now 3.2% of the way up)
Volatility: ATR(14) 9.07 (7.4% of price) | annualised 20d 137.6%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 2.95T
Valuation: trailing P/E 13.70 | forward P/E 7.40 | P/B 11.10 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.5% | free cash flow 77.34B
Risk: beta 2.32 | short interest 1.4% of float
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
Consensus: buy (mean 1.66 on a 1=strong buy to 5=strong sell scale, 58 analysts)
Ratings: 11 strong buy, 40 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 232.07 (+88.6% vs last close), range 135.00 - 350.00
Recent rating changes:
  - 2026-11-12 Melius Research: down, Buy -> Hold
  - 2026-11-12 DA Davidson: main, Buy -> Buy
  - 2026-11-12 Craig-Hallum: down, Buy -> Hold
  - 2026-11-12 B of A Securities: main, Buy -> Buy
  - 2026-11-12 BMO Capital: main, Outperform -> Outperform
  - 2026-11-12 Baird: reit, Neutral -> Neutral
Institutional ownership: 72.0%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.4%), State Street Corporation (4.3%), FMR, LLC (3.9%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 2,636,134 shares in 19 transaction(s) | sold 5,212,639 shares in 8
Net: -2,576,505 shares (-0.3% of insider holdings) | insiders hold 973,199,936 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
(18 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Novo Nordisk (NVO) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Novo Nordisk (CPSE:NOVO B) Stock Looks Like A Bargain As Shares Fell 56%](https://finance.yahoo.com/markets/stocks/articles/novo-nordisk-cpse-novo-b-232052849.html)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  Novo Nordisk has seen its share price slide in recent years, which naturally puts the spotlight on whether the current valuation still lines up with the...
- [NVO Jan 2029 52.500 call (NVO290119C00052500) interactive stock chart](https://uk.finance.yahoo.com/quote/NVO290119C00052500/chart/)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Interactive chart for NVO Jan 2029 52.500 call (NVO290119C00052500) – analyse all of the data with a huge range of indicators.
- [NVO Dec 2026 41.500 call (NVO261224C00041500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXbHfU2kbdzB24nKwOb6EDKbSEN49yBMVsSs3TfQRYMhYgf4Gw8jk0jgSn4CBi0cSyLnKyuw6apOH1ktxahZm0KKSsaxdVUNDlygdjJpV3ECFSMFKGCFFaNhwmWvyN_kJS8720DePweUQQO-KJ&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Find the latest NVO Dec 2026 41.500 call (NVO261224C00041500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Jan 2028 47.500 put (NVO280121P00047500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXFTRfjWmivGy1MRDZUT-u4JCtixvITKtQskXAybNgWPJD86uvTls0FYcKR-qVcSl_otAhNyfb-uvgPlQIaJwg7CQG-L3PtiQaKLs9L9bkUnvGpvg8lMwfbnVScJk683JAGDDRSvPL5TgL3bpQ&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest NVO Jan 2028 47.500 put (NVO280121P00047500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 41.500 call (NVO261218C00041500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXDQno-TC4d8MkPOrKaA5vreAQWJ-VgiGZw8s4a4_EFNowSDDc_lPEGz1LWiTk9kgKDNJYGQotwW7MMUupS5cMelCwdakD8GpJaTiyv554BjyDxQSXGrZIx181c26dIAYrOnMs1CpbX5bAXfC1&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest NVO Dec 2026 41.500 call (NVO261218C00041500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 42.500 call (NVO261224C00042500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXX7_qkvu478WP2eVIXp7-Im-l22iwOgjFvqQbIe2fLmZEQqXy_74ShdpPzFBGaSWGTOmeIZgzwW7lmr570GFlAc2D_coTHG0St2PDcjTLQZ_6S2ZpEVEVlBbWMB2WbpqvCVkVZZnk1riu3flqpgsAruKvc&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Interactive Chart for NVO Dec 2026 42.500 call (NVO261224C00042500), analyze all the data with a huge range of indicators.
- [NVO Dec 2026 40.500 call (NVO261224C00040500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX5XZc8_IAuBcZ7g9cDExPe96ilTzfLDoxEMSuptvIlV-fXIbXPWiufnPbYWyNZMtdW6V4ejB45RuEX_DO9Ptm8Yo5WN0oLFy4BKWPunqKnHkOQNoj2A86641Yl2qIr9O87x9qt_C7z98YiV1f&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo Finance Australia, 21 hours ago</sub>  
  Find the latest NVO Dec 2026 40.500 call (NVO261224C00040500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 40.500 put (NVO261224P00040500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX2KCBiQEMuQga9p1pNeWmOdhLPgyZfeD_a1q2LTHIGD5OmFPrmxjdnRH-96NjKw7Mm3IiGTjXzRtxYBLab0R0ePwm1Xht0tbkqm8ixxTJzeDLmH8tGiP55OkVAquTyVZ_krIr2OeRSOJfKZq2&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo Finance Australia, 21 hours ago</sub>  
  Find the latest NVO Dec 2026 40.500 put (NVO261224P00040500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 37.000 call (NVO261218C00037000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXU2rJ3qIL7mxv0HEnVfx8Vr2z__UdLU57QxxqfhmBCJm_YhxRtPpz7M_2f5Z2XHGWl2QDocQc9LqTDA8RkxuYQwYbboVRx50aXKoGmgSbsvxG9wAlD3YdpfNgU5GEMog6iCQZFnLdM83bpBRrIhWQG41b&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Interactive chart for NVO Dec 2026 37.000 call (NVO261218C00037000) – analyse all of the data with a huge range of indicators.
- [Wrapped Novo Nordisk Tokenized Stock (xStock): Funding, Investors, Team and Key Events](https://www.google.com/goto?url=CAESggEBxCJF16tGHOxlEV_Jfh8AlARWqL9alN30uyB9PVFSl-HC3H1Qk4cKznHLlxMad61NoTW2re89kZ6VAQlSyu7n2EkM7tj2uoLDyfyvVZdxW9QM_yp0CwCtCQFAR9h9raeqV1j3GpTqIW1UGVTBHda7Pj3CI9CCdvHjdadmrml542PO&gsessionid=yBsGKkT3PAwlryC9W9-qSAb00sFCiJKa_8rbqpyv3Di14BNwlqy9jw)  
  <sub>CryptoRank, 8 hours ago</sub>  
  Wrapped Novo Nordisk Tokenized Stock (xStock) represents a share in an ERC-4626 vault holding NVOx. Depositing NVOx mints wNVOx. When the xStock multiplier...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.73 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 40.35 (-1.5%), 50d 39.93 (-0.5%), 200d 42.57 (-6.7%); 50d below 200d
Momentum: RSI(14) 45.3 | MACD -0.025 vs signal 0.137 (histogram -0.163)
Returns: 1d -0.4% | 5d -4.3% | 1m -4.5% | 3m -8.0%
52-week range: 35.29 - 63.98 (now 15.5% of the way up)
Volatility: ATR(14) 1.00 (2.5% of price) | annualised 20d 29.3%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 174.93B
Valuation: trailing P/E 10.06 | forward P/E 11.31 | P/B 5.35 | PEG n/a
Profitability: profit margin 33.9% | operating margin 50.8% | ROE 58.4%
Growth (YoY): revenue +5.6% | earnings -15.8%
Balance sheet: debt/equity 61.7% | free cash flow 32.75B
Risk: beta 0.34 | short interest 1.2% of float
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
Price target: mean 44.59 (+12.2% vs last close), range 38.39 - 62.38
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Procter & Gamble named a top pick among HPC at Citi with topline, EPS growth to accelerate](https://seekingalpha.com/news/4683286-procter-gamble-named-a-top-pick-among-hpc-at-citi-with-topline-eps-growth-to-accelerate)  
  <sub>Seeking Alpha, 42 minutes ago</sub>  
  Procter & Gamble (PG) was named a top pick at Citi Research among its Home and Personal Care (HPC) coverage and assigned a street high price target of $205...
- [Should You Pick P&G Stock Over Its Rivals?](https://www.trefis.com/stock/pg/articles/635205/should-you-pick-p-g-stock-over-its-rivals/2026-12-16)  
  <sub>Trefis, 5 hours ago</sub>  
  Procter & Gamble is the most profitable company in its peer group, with a wider operating margin than any of its four rivals. Yet you pay less for each...
- [Procter & Gamble is a buy into 2027 as it embraces AI, Piper Sandler says](https://www.google.com/goto?url=CAESigEBxCJF12NWsPL98TgFDeogLKtQG2L6Fgsx3fMjFnMfOlkRgfGHSDDXd1WZ5PJlb3q_Yqn5ToH9Vlf565XWuISXwEmNjdlexMtODZgf2WPmgTBTqKAp0prplsafoMjTBTsEHvxSeh9Q5mr33MKyKvd7V_3dsZYONtEpajYe7Lt2xvEpERuMNvxb2Yg&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>CNBC, 3 hours ago</sub>  
  The Procter & Gamble company is poised to continue leveraging AI in 2027 to improve its revenue, which should benefit its stock, per Piper Sandler.
- [Citi raises Procter & Gamble stock target to a new Street-high, names top pick](https://www.google.com/goto?url=CAESxQEBxCJF177CHOYS-f_UGImii38b4QBS0UlL8fpCcBOgfTNvqMLxeC5HtpHo50SMgbLxoBKZw_YkWjetcSIyX5fzvLJkWc55hVM6y_aCL6o4Zo2grLVfFF1nJD4dV1heMRxY9fuJpRxWcFvk-_xfZBkqugQOacH61RwLQC_7Yex1zly3dgUsYoxWh69D7KFssAXCVkjvKWPjXdRA730EBmNSqDbeOYO01Kzh5AaP4Ak7Nu5y8e22vN0YddCiu_8wSGXLAldW9w&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>Investing.com, 2 hours ago</sub>  
  Investing.com - Citi raised its price target on Procter & Gamble (NYSE:PG) stock to $205 from $190, a new Street-high, and named it the firm's top overall...
- [Gain Therapeutics, Inc. Reports 12-Month Cerebrospinal Fluid Biomarker Data from Phase 1b Clinical Study of Rexaceract in Parkinson’s Disease](https://www.google.com/goto?url=CAESrQEBxCJF17FhyX9lI3c5yB5HZLcYfbM8bh47cDU1i_Jf6cUmSeCrtp_V1eYFgTIqbKZ5-cDbiNwE4xUjCgw8L-nvVuaHIsUnaSK-QrZKMa_yQOm4C1LkkWdWZinaet8mU7RprTr4-x6nE9ZKaRPlMnH1wLlWONoeGXpS-NX7SKa8uWw1yaVnpZfyfgrL-586nO3eSHrHlPJQ2ARK9OeHRNGGCJHbVaCoANTdOS1kcg&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>Nasdaq, 2 hours ago</sub>  
  On December 16, 2026, Gain Therapeutics, Inc. reported 12-month cerebrospinal fluid biomarker data from its Phase 1b clinical study of rexaceract in people...
- [New Analyst Forecast: $PG Given $194 Price Target](https://www.google.com/goto?url=CAESkwEBxCJF1_bNC62qf9QznjFcKpIW74kZkA7mpiHrpK6_ZeGejCgbIXmDAmjz2oodlfjmOGVVfEH23d9TPIvyAnMZpkzZWMsvfZPB5F8SLUQwcEcslZZrdVD_bC93kdss0HQsYcKC7VcpvayExi3g_qPMD98hXlHvDX2ifjIb8DaURzpiSnz9kHuTXSZAeOUSiF7jAm8&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>Quiver Quantitative, 2 hours ago</sub>  
  We just received data on a new analyst forecast for $PG. Michael Lavery from Piper Sandler set a pri.
- [Citi Raises PG Price Target to $205, Names It Top Consumer Pick](https://www.google.com/goto?url=CAESnwEBxCJF1-xZJaGySinYQE9k41oYjmSihatSbpUQ8GR9vTgeKz761dCedDl32QKFqGtVeAjKgRAY6OfN8ipMxfTE06z7Nmi_ypQpSVn48lPIl8lctq0A-bQli79AVywupVq259SDfyImq5Qb_Nza0xCvAKQ0uyAbA4TkJmFn3BUp1A4sKoTQq99Ghz8GrwJaLN-JfAVvRYIsg191I1B7h90&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>GuruFocus, 3 hours ago</sub>  
  Citi raised its price target on Procter & Gamble (PG) to $205 from $190, maintained a Buy rating, and named the stock its top overall sele.
- [PG261211P00175000 Interactive Stock Chart | PG Dec 2026 175.000 put Stock](https://www.google.com/goto?url=CAESbAHEIkXXXZgnaHPe0vbFiaPjYNsEduIkSi3ybwhB3UGtR4H7bCFZD9DxB-dwRxfFb7WOsnbN6wXHXmm4mHzFAR0EwvdSqvPPRK4rWTKdYInraNWd5LzOlFHjGNBk3YjekO6fDnMZTM-jbnbPrg&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [General Motors To Rally Around 30%? Here Are 10 Top Analyst Forecasts For Wednesday](https://www.google.com/goto?url=CAES2AEBxCJF14GQE54xj9wU9PtcuLtumPBKBfG8td4Z8-xUQXGbcGYcEzAIPbIfRyClHxoSiDhVn9kPK88QsryLDrBJRkKQ-9xCiif-AeTmym0M6HPHE5zrquXYprdfRs1wFaCHb7mcDmQzNIr3DSikeHel8vfoV-xThM5as1wUDg5-jccJtl6idB3e5oalWKr-FiOUaRppUGfGIqrRqRb1Sw8hetDzs3i46vbpAOc1o3UAkSFD12sWiIaT72nAGElJO0u9yDddadk35TSZuFBpMBT4TQgU0KZVYOY&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>Benzinga, 48 minutes ago</sub>  
  Top Wall Street analysts changed their outlook on these top names. For a complete view of all analyst rating changes, including upgrades and downgrades,...
- [Gain Therapeutics Reports 87.1% Median CSF GluSph Reduction at Day 360](https://www.google.com/goto?url=CAESvwEBxCJF1wEU2Ayc556MIrVIcGjagkrd_iRyiPg4x9bcAEkIMWysHZ76o-ypMHDGiDjgRW6HVu8Qj4GI6wxj4R-jVRtfX8hWAyeTrYNb_JB8djeYvF9nEUDA-x9xeG3Fv1EKEhfq9wNKPDnJJsBTJtyBZCs8jbaF3A5QVw52f-piYwYNLAEAgYEHcl3QRCHFyDYJ59VYyHE6h_yOLofBoPoKRWfy498dtOjDhe-W9bt1sWWl37H74Ps-1k9FBzQk-Q&gsessionid=qdxcAuk1zDbojUrNfg8ojmS0kPAVk9WD2DqSRJK-eTnbvNrpd4Ps4g)  
  <sub>TradingView, 3 hours ago</sub>  
  Gain Therapeutics reported an 87.1% median reduction in CSF GluSph at Day 360 among participants treated with rexaceract in its Parkinson's disease Phase 1b...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 171.88 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 172.98 (-0.6%), 50d 166.02 (+3.5%), 200d 151.32 (+13.6%); 50d above 200d
Momentum: RSI(14) 52.9 | MACD 2.033 vs signal 2.913 (histogram -0.880)
Returns: 1d +0.0% | 5d -2.6% | 1m -0.7% | 3m +16.5%
52-week range: 138.04 - 177.08 (now 86.7% of the way up)
Volatility: ATR(14) 2.57 (1.5% of price) | annualised 20d 12.9%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 398.38B
Valuation: trailing P/E 25.89 | forward P/E 23.10 | P/B 7.33 | PEG n/a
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
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 6 strong buy, 10 buy, 8 hold, 0 sell, 1 strong sell
Price target: mean 179.74 (+4.6% vs last close), range 151.00 - 197.00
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
Last 180 days: bought 321,326 shares in 44 transaction(s) | sold 233,622 shares in 27
Net: +87,704 shares (+3.2% of insider holdings) | insiders hold 2,827,695 shares
Distinct insiders: 0 buying, 10 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-12 ABD EL HAK HESHAM (Officer): 2,250 shares, 379.06K
  - 2026-11-05 SCHULTEN ANDRE (Chief Financial Officer): 30,677 shares, 5.18M
  - 2026-11-04 SCHULTEN ANDRE (Chief Financial Officer): 33,624 shares, 5.55M
  - 2026-11-03 JANZARUK MATTHEW W. (Officer and Director): 9,479 shares, 1.55M
(42 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Royal Bank of Canada stock falls Tuesday, underperforms market](https://www.marketwatch.com/data-news/royal-bank-of-canada-stock-falls-tuesday-underperforms-market-4173225e-f885609186b8)  
  <sub>MarketWatch, 17 hours ago</sub>  
  shed 0.54% to C$256.04 Tuesday, in what proved to be an all-around poor trading session for the Canadian market, with the S&P/TSX Composite Index.
- [RY Apr 2027 135.000 put (RY270416P00135000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/RY270416P00135000/)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest RY Apr 2027 135.000 put (RY270416P00135000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Barlow’s Research Roundup: CIBC analyst recommends defensive approach to bank stocks for 2027](https://www.google.com/goto?url=CAESzwEBxCJF16tP4sUIfxSnOjbi4KNZo_ErKoHULJ6hG41nGdrgl8Al6LB5kTmfM7XpCLmY-SbLsq2a7QoIZnkox79imczGYcdj6hnYWq3KrkL6mtUdtHBAjpTIOfhEreM-8LZxqIfDHDmyfYVJ7NXoLy613sCTNrARb-n6UleKs9Xrh3B63lrmUngzKnmpr6VzGM3v6bC5Ztgnp0BTmqjhIG1_Qca-fz2Tdai1gXiixBrdHJRwOVInx0a-2oeJogzSXIAMErlPoqUy_6dl42WlaP8&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  Daily roundup of research and analysis from The Globe and Mail's market strategist Scott Barlow. Bank stock top picks. CIBC analyst Paul Holden recommended...
- [RY: SEC Form FWP filed by Royal Bank Of Canada](https://www.google.com/goto?url=CAESjAEBxCJF1338pnUrMMRgsp9Wvc6ZVrPIlYfsZKCJt5xxlEmlMggEJpev3DdT6t_AJV0ID2BKiV1cFNZYSqZPqsrmtkDaWQQwZ1xk5XAYTbom_Xbnds6tMRwdOZ7mgQdyaGOXnP2suZ3S6wDQ_4lsE0kaIGWthSi5bt2dPCtYMSxEgSiVUmoKtAibKtvwEQ&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>Quantisnow, 14 hours ago</sub>  
  RBC files pricing terms for a $1,000 auto-callable note on the S&P 500, paying 111.44% if called in Jan 2028. Ask Ellis about this story.
- [Bank of America, seven other banks to pay $408M to US cities in muni bond case (BAC)](https://www.google.com/goto?url=CAESrQEBxCJF1-VCwPyingeIfu9LQsrbM_CDg4rIhDUlxy3XQ9cLQJnrNOzLRyCu7aVFtnJSqEAtrMdF6EPtiOlnGFcO-bnKXrV6EJ58jJv_yzgT6ILkoDO3XoMFm4B1DDQfBu48Iy5gHRBwc9dy9sNWowMBdqzerLkWjrhNDGm-WTGWRIRmb81yNNPCkspWigpY2jFp7tN3RTXtnu3fjb13TRqgT9wWUTwcraQOeZVySQ&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Bank of America (BAC), Barclays (BCS), Citigroup (C), and five other banks agreed to pay a total of $408M to U.S. cities to settle a class-action suit over...
- [Royal Bank of Canada (RY) Completes Yarra Acquisition; No Significant CET1 or Earnings Impact Expected](https://www.google.com/goto?url=CAES3QEBxCJF13bJAbMFq1y0ZFht5JF5S84cCAYnwJFzZPHlMhYgOOekbgiquaGKeqtE3g2hmmlcyZPqwzQ6ypaJGE0ypjNnNDgfYspN-7m5WNWI6FkzzjButFptxUHyeHyRMCbZ_BRDBUiti_vf3STF9D9d1vlY47VGEiX2_8hwTVaSuP4kw6cF_rAqfltdukUBEOda5_s6bclsdq7jA7Aa6_bXWVOFEVvLmhc9g801Ku_iuq4UJGlx_KH3apavoA6AXJFjyZMg0jzfx-Y-Bw4bbVlUFjuQRa_CHR7twXS7xg&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>TradingView, 13 hours ago</sub>  
  Royal Bank of Canada completed its acquisition of Yarra Capital Management Limited. The transaction is not expected to have a significant impact on RBC's...
- [Why Did Royal Bank of Canada (TSX:RY) Fall 0.536% on December 15, 2026?](https://www.google.com/goto?url=CAESnQEBxCJF18dF5VrUy1LedlHSoRsHa46F2eikszryZwdvoDpMf9urox5fzP1PZ9HSEyEOtKO7i8ItFn6iF-W-M5ni8M3R860KWW07thZa_mCjrTiKX0e-PlXjY3yqeQ1drB40MTVOGZSgFOo3qPmR--utxZ2DhTwEUoZq4XndpR00aC0K4xsuQDfui360aZt9GMYWejwyn1dxLR2pfbn9&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Royal Bank of Canada completes acquisition of Yarra Capital Management](https://www.google.com/goto?url=CAESrAEBxCJF17KWGLJHNOavdsywKqLKD_aLs4dysTTy-KuM8eaXqzZLfOA8PThSfHknQ6b2QmrYCLTzIhuFClgtmBBL5vSI-R0XoNwN_lWuOzpHO2sf7q3jLjKIHuyQ0bwOHicIC6TwiJ7vlRFyhlgv4jXcT6M6BilkUL29W_m0oejyCQwSHjPD8ymEH7yL8D-eR8N-eY6e5pYBiNbflTqXB16ULncF4Q3_OP96Xdap&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>Quantisnow, 13 hours ago</sub>  
  Deal expands RBC Global Asset Management's presence in Australia and the Asia-Pacific regionTORONTO, Dec.
- [RBC completes Yarra Capital Management acquisition in Australia By Investing.com](https://www.google.com/goto?url=CAEStwEBxCJF134BGCaaYm-aqoHOJ2qhPf4IPTC2bBydg840jiAUVHo8BpIf8DTR2tjIWrAYjhpB8JTnTZEmk8H0FmmDOmA3KIZ1tEnpI0n8Rnxe5dbjv_Tjsmt1IdhYbMSsjTuSJYF4UnxHsce0OfhjiJQXwD2STvKvc0Mr4ZwUQbYFPcJeSr7hJycAegZ508ukoO3Qw373ZzifZAb8MUnFLStPeXi_yRsoguBh0kslu2SAaUOsDufo_Es&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>Investing.com UK, 13 hours ago</sub>  
  TORONTO - Royal Bank of Canada (TSX:RY)(NYSE:RY) has completed its acquisition of Yarra Capital Management Limited, an active asset manager based in...
- [Noche Buena on a budget? Ninong Ry shares 10-dish menu for under P2,000](https://www.google.com/goto?url=CAESwAEBxCJF19VA7R0gfbpo3pvjmnVeDG6vqjIvPeoMoRIZ1yfuU8T9y7fFfDbBV3EvSFqRgV3dCmVyClhCl-Q4vxIUZnU4-EwwqGsSCc5oR1y1gE6vqKIQTlIasD1Lv_zOjfz9J3uEoCUkLa4V_WTLM6WYMUGxwzzLzU9HH_Eq54TFujodeEgwq81QG0_-SaI80AG0pC_SB2xBfCP7CKNG9Xe_Lc2Aow-5_s4Py7vChW3ZfQJ49Anhy3xIuKo0t0cJ1iA&gsessionid=cAbqrEb62X0ZB87goAm-rnVuDhjOAWRdBVyeo0O7ioDjq-U66b9Ndw)  
  <sub>GMA Network, 11 hours ago</sub>  
  It's Christmas time once again, and content creator and chef Ninong Ry is continuing his tradition of sharing recipes for a budget-friendly Noche Buena.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.85 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 185.83 (-4.8%), 50d 194.40 (-9.0%), 200d 192.82 (-8.3%); 50d above 200d
Momentum: RSI(14) 29.5 | MACD -4.774 vs signal -3.924 (histogram -0.850)
Returns: 1d -0.4% | 5d -5.6% | 1m -11.4% | 3m -13.1%
52-week range: 157.85 - 217.87 (now 31.6% of the way up)
Volatility: ATR(14) 3.75 (2.1% of price) | annualised 20d 24.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 243.32B
Valuation: trailing P/E 15.46 | forward P/E 13.88 | P/B 2.57 | PEG n/a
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
Earnings record, last 4 quarters: 1 beat, 2 in line, 1 missed
  2026-12-31 missed by 3% | 2026-09-30 in line | 2026-06-30 in line | 2026-03-31 beat by 3%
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
Consensus: buy (mean 1.93 on a 1=strong buy to 5=strong sell scale, 3 analysts)
Ratings: 4 strong buy, 6 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 203.50 (+15.1% vs last close), range 182.63 - 220.45
Recent rating changes:
  - 2025-08-29 Argus Research: main, Buy -> Buy
  - 2024-12-05 BMO Capital: main, Outperform -> Outperform
  - 2024-08-29 BMO Capital: main, Outperform -> Outperform
  - 2024-06-06 Argus Research: main, Buy -> Buy
  - 2024-04-05 BMO Capital: up, Market Perform -> Outperform
  - 2023-12-18 B of A Securities: up, Neutral -> Buy
Institutional ownership: 50.2%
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Teva Pharmaceutical Industries Limited (TEVA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TEVA/)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA) · -0.97% · -12.49% · 15.58% · 24.77% · 29.24% · 376.62% · 4,196.83%. Key Events. Baseline. Advanced Chart. Loading...
- [Is Teva Pharmaceutical Industries (TEVA) Cheap On Its Denosumab Biosimilar Launches?](https://simplywall.st/stocks/us/pharmaceuticals-biotech/nyse-teva/teva-pharmaceutical-industries/news/is-teva-pharmaceutical-industries-teva-cheap-on-its-denosuma)  
  <sub>Simply Wall St, 6 hours ago</sub>  
  How the denosumab launches fit into Teva Pharmaceutical Industries' stock story Teva Pharmaceutical Industries (TEVA) just broadened its U.S. biosimilars...
- [TEVA Dec 2026 39.500 put (TEVA261218P00039500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXX91IEEz-kBi7qjb4Jb3mn6EC6jqOyqvLDTT6OqEvXYcT6aWZBHKzirwzR12LcvSKikDNul5qfeBil1MQdomiH9CPEoHPl2wIzbZQC1EvzQ1upgHES9UYc6vpsK-CQTUBap1b-WMEvDs2cPLFUiDo&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest TEVA Dec 2026 39.500 put (TEVA261218P00039500) stock quote, history, news and other vital information to help you with your stock trading...
- [Teva Shares Rise on U.S. Commercial Launch of Two Denosumab Biosimilars](https://www.google.com/goto?url=CAEScAHEIkXXcCsbhXk7wRI03HwZsm8QDF0s8J2GIlnLEMMRKnX-NUQ0AbCX__62fUw4Ia-xAHW5HuiSpVBfovdM-XM2z2BkgSdnOPsZBRQhqrcYH53DwdWnEaP-rUSFZFUMeMBIiI6uxpGICjOYXuxb7O8&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>재경일보, 24 hours ago</sub>  
  Shares of Teva Pharmaceutical Industries gained 1.61% on Tuesday following the commercial rollout of interchangeable biosimilars PONLIMSI and DEGEVMA in...
- [3 Things Investors Should Know About MindWalk's Q2 Earnings](https://www.google.com/goto?url=CAESlgEBxCJF1-ZMejmuRywBCx73hvHrg4l6hzu5kMdO1hnMpjLpZZm3g74NO8gxv6aZIY7_X9J1CqAHi6KmHeJJ8iS_5JLlpb7s3uMAuSeLva9U-EPfrnkcxJdzmN3WIeTl28byug4Ul5YjGDxg1uG-OPFBflapcMC4c24MztM3-Pkelr-lprWikekwVGCE-SRSK1R6N9z9o_Q&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Nasdaq, 4 hours ago</sub>  
  Key PointsMindWalk cut C$4 million in fiscal 2028 expenses following commercial overspending.
- [TEVA Dec 2026 53.000 put (TEVA261218P00053000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXxEic-pBqbd8N_DLntj4X-21wMbjPqJqgbLx-EWRlrTX8uicMeNHFikWrdV9tktB7C7jFV_bnpBPDI9JSwN97dv52Ir4T1ZqLm83yjuBQEkYOJDl0aQUYt4Tf5ijETpmL1OznP0K7sB7VWhT9GfY&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest TEVA Dec 2026 53.000 put (TEVA261218P00053000) stock quote, history, news and other vital information to help you with your stock trading...
- [TEVA Dec 2026 36.500 put (TEVA261218P00036500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXEEx7w-lZHNRb1AvTQBwl5GtlPI_crKhN6B52bjYGUPbRlXFD2rFMtXRgaXH3BmNSrui8N2AtE1pZMxqILoWbvclq3fSkKQXBPTPtTgrlMajQLjlsDBUP85iZFbv20tScSX9cAJErAHkfZI4JezE&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest TEVA Dec 2026 36.500 put (TEVA261218P00036500) stock quote, history, news and other vital information to help you with your stock trading...
- [TEVA Dec 2026 41.500 call (TEVA261218C00041500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXMBfGrSVMG0oCObRRNARb_X24dGwU0yrxv2PPmVO2XdXdduLFPtyCelFDyQDSJPwSrtoTtsuYjFPQWGA10WJVoBr-9iRUTMfaEfxEISo8Vne40IL9CKfUNj3bIhDJ5BUyZ8T_FHxfa_HzFTZ84-6Zudn74iU&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for TEVA Dec 2026 41.500 call (TEVA261218C00041500), analyze all the data with a huge range of indicators.
- [Teva Pharmaceutical Industries Limited (TEVA) Options Chain - Yahoo Finance](https://www.google.com/goto?url=CAESlAEBxCJF19y86-2Km5BL0-MiKKZoZ1s-PzETLETasMO6qmF-wQsdnv1LX5KdxSUwDtQxe_D0RGFUnXo8PUJ9GOU6KexcGERv__qv0VDUYBH9mkl8wTR5LdXWQoL3FNf0ArOG2-1XBpRijjSqSxQNwQRDnmRPpVDkVnb2ClxrpNwr6ZHfrhRWt8QuegcJtYy7sdXS2YY7&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  View the basic TEVA option chain and compare options of Teva Pharmaceutical Industries Limited on Yahoo Finance.
- [TEVA Jun 2027 49.000 put (TEVA270617P00049000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXyV4Tn4lMw5xsfRWXEUcGVWPXydyB-wuzS7apQjLZ_W_Jm7Vq7uy141CdEoywTrDpLOecaTjJ1USUx-_bhzMloV_65iiX76zs_z1p1YvVLkDTGDHG9QosA3rVRKYxvYskeTGh1ahertXUTf9mUm59lrG7bjc&gsessionid=eMezuJbeogZvIl-OQhWIqqNFCR5_iY0MCIZ9pQhYYmmKhNfTmCeWBA)  
  <sub>Yahoo Finance Australia, 11 hours ago</sub>  
  Interactive chart for TEVA Jun 2027 49.000 put (TEVA270617P00049000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.00 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 39.36 (-0.9%), 50d 40.59 (-3.9%), 200d 35.70 (+9.2%); 50d above 200d
Momentum: RSI(14) 46.0 | MACD -0.680 vs signal -0.603 (histogram -0.077)
Returns: 1d +0.1% | 5d +1.5% | 1m -8.4% | 3m -0.5%
52-week range: 28.35 - 44.50 (now 65.9% of the way up)
Volatility: ATR(14) 1.28 (3.3% of price) | annualised 20d 41.8%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 45.50B
Valuation: trailing P/E 90.69 | forward P/E 12.48 | P/B 5.70 | PEG n/a
Profitability: profit margin 2.9% | operating margin 19.8% | ROE 6.7%
Growth (YoY): revenue -1.9% | earnings -46.0%
Balance sheet: debt/equity 212.9% | free cash flow 1.49B
Risk: beta 0.86 | short interest 2.5% of float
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
Price target: mean 50.54 (+29.6% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 75.3%
Largest holders: Blackrock Inc. (5.4%), Phoenix Financial Ltd. (3.6%), WCM Investment Management, LLC (3.6%), Clal Insurance Enterprises Holdings Ltd (3.6%), Migdal Insurance & Financial Holdings Ltd. (3.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 5,169,042 shares
Distinct insiders: 0 buying, 9 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-08 FOX CHRISTINE (Officer): 35,263 shares, 1.38M
  - 2026-11-20 FOX CHRISTINE (Officer): 28,229 shares, 1.10M
  - 2026-11-12 SABAG MARK (Officer): 44,710 shares, 1.97M
  - 2026-11-11 DANIELL RICHARD (Officer): 45,003 shares, 1.93M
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

- [STX DM TM I (03JQ.Z) charts, data and news](https://au.finance.yahoo.com/quote/03JQ.Z/)  
  <sub>Yahoo Finance Australia, 9 hours ago</sub>  
  Find the latest information on STX DM TM I (03JQ.Z) including data, charts, related news and more from Yahoo Finance.
- [Nauticus Robotics Explores Sale of Its Technology Business](https://www.stocktitan.net/news/KITT/nauticus-robotics-tm-announces-strategic-initiative-to-unlock-57wytqfa0wa9.html)  
  <sub>StockTitan, 38 minutes ago</sub>  
  The review includes Aquanaut and ToolKITT. No timetable is set; if a deal goes through, SeaTrepid would anchor the public company's offshore services.
- [(UMAX) Stock Evaluation Report (UMAX:CA)](https://www.google.com/goto?url=CAESkQEBxCJF16btBkLiYCjQQOKsYGWKayEbLUaZYukI5fm5fvwznpMfXZqSYMMjgCB0UUV4pSk1iepHadxcHwsuE66NRunTFkcFzgODYmke-qOD-CQlA-Zomam4rAUi3Z93K1xk0aYVmOwHfAuvCoapxTZsIIqwROCD5-mAqFeP2nDY2QvSJ9qkcIYwM6lHcdEJFnbs&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>Stock Traders Daily, 6 hours ago</sub>  
  Stock Evaluation Report for Hamilton Utilities YIELD MAXIMIZER TM ETF (UMAX) Including Buy/Sell Signals.
- [Joby Aviation Is Down 31% in a Month as Air Taxi Stocks Slide. What Will It Take to Get JOBY Stock Back to $5?](https://www.google.com/goto?url=CAES0gEBxCJF19maTq79BKmJhRKA4P4g5-wKxYLy5s62gWouxa0DhX7an-TtQkxOCpn2yPGXEpbRahJ2Zm-RC4kh8kNA0ApklkQdnAyqNm5T6fwYI-jHp0e-rtI0_Hm0QzGvIO22LOq8T-qAVcdTsPT4jS2jRrLhGa-raPipHGN26_Jm1CRyGD5IgBBgIHRJxOb38ip-Yhfzx-40ATPLQkjiP_Mj8ApC3auv0-iTGOHoIKS3qzOe9nu_zqcVd5nWs0smgK0z6ABZJRAi2aSHJeq0CGGM3J0&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  The selloff in air taxi stocks has pulled one of the sector's best-funded developers below a price it held in mid-November. Joby Aviation (NYSE:JOBY | JOBY...
- [Bimergen Energy Receives Conditional Approval for Texas Retail Electric Provider Certificate](https://www.google.com/goto?url=CAEStgEBxCJF1wmWovjOkwLvgXPWGpKgBn3X1FyN_WnmgO2aixlfSB210YeUEYLsAjQ36XfqrTo5iRCUWfasYLjZSTkeSvwIqucSyXfDPDs-mJdqiN1yDRX9j9s7sMd3pCGX08_NtUMXY-R2-lknN0ecud9Edfl29JN9Itdap5jv8Egbc7_PUM71pxU3G01XomMEbYUJxYUJn06lWssn0xP-Imq4CKuiJz9CzZNC4bIcFRRsThdjlNKT0g&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>Quantisnow, 3 hours ago</sub>  
  Advancing Expansion into Data Center and Large-Load Power Supply Markets Newport Beach, CA, Dec.
- [RedChip Announces On-Demand Access to Mission Critical Conference Presentations](https://www.google.com/goto?url=CAES0gEBxCJF196PQXR6Rexo9LW5gmsRxPAH0ifrnQWvCvvpuTtCHeNT64fLBB89YCzdWCwfRDu_HorD7nyysGNKdAu_U-AWAq-V5KSQOM68AfZk8jNbwdpXpEF_iYpMrQyAVUwda_3mPjaCeHZG2E_K04EFV-zThEU34Nb-iDd79nWltBRBNh96M3rcEC1y-a4vD3bGicqaRg0K78fJiHyOpz-SCaKtCgn6xN8asCqCekiLpNQn8c8blmYhy6zWWJlAwht5oFWJOCP3t75Rk73Asnjbd4w&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>www.newswire.com, 43 minutes ago</sub>  
  RedChip Companies, an industry leader in investor relations, media, and research for microcap and small-cap companies, today announced that on-demand...
- [ALCHEMY LABS INC (ALCH.NE) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESdQHEIkXXOyCBYSmTCg_s5nb_Bf8bp58LosIuD2ejDNCdzYVap10riOgxwFis5bVAmj97uMg0AcaosVJPOWm_ZYjc25naOMlDHCFqwv-GO3qCWdEpD34Ikj6zabZ1BfoN_mkBNouzcbQWSNTTz-RJvci2X7ZTBw&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Find the latest ALCHEMY LABS INC (ALCH.NE) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [MicroVision Lands First MOVIA Pro Lidar Volume Win](https://www.google.com/goto?url=CAESsgEBxCJF1zMRy-HjkwPNkRyd0bhmd1aWJzUv-b2CvDuaeBn-Jn0h31pAUoCS-YETlW8is8EYd-fuE3w2ENaPUX8MJQVlzwJHuZa94IlWy2gXrLgJa3FeBnBLZSF03NJBKHE-7d58igBLNUl4rFqNm2DWb7ao4PdHTuhZcRcprKVW6KquT9iu8QMphM2ECRM0ykPUGHd7tnW79O-XDPjuY6Xe3nT99UKnBrByni8TpuzYs3vk&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>StockTitan, 2 hours ago</sub>  
  A top 10 automaker selected MOVIA Pro sensors for its U.S. manufacturing and logistics site, where they will help vehicles move without drivers.
- [Sensex Today Tanks 923 Points | Nifty Below 25,700 | 4 Reasons Why Indian Share Markets Are Falling](https://www.google.com/goto?url=CAESpAIBxCJF15DBaUx3S4qPUE6toOKI-a_EsTKTQ_NE5hHnJiJHTUewSbeaMeIad7SSby2bzf1Jr5ZHKtBz7kOrz5Fel6duoyQpznEiAFojU0TJFE85FhPh7dLXdrpL_gmdkEXxN-gTrfrOwmG9qnq7I8VfQu-DdAxPGePyn7gljUAnu7FOCy5lQvtLDcBhMqUdKSbBVBrJ7xLe-KVxhsKqAmC_p1iLtLoYdxiCb70-6TcIEf7kFtUEc5e8HpuiJUGIU_JFM8h-ko0CpGe14vRppKFnMeoZqDb514RwMGpi4agmhoMjflTelWTsY9Ik_5cMY2qS25-kAwmcms3K1ygJFL7tdEG0bpygD6UDvoJ-nU_lV3xIcUWyjL_IKI0PBiQ6Ol0BJRZm&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The BSE Sensex ends 923 points lower, while Nifty ended 234 points lower, down at 25666.
- [Guardant Health announces partnership with Pheast Therapeutics](https://www.google.com/goto?url=CAESqwEBxCJF1wfdN2MAlYMUwBx5oAD7gD82koNA93E7ATHs80f_f0pr50QhWo-xmHvo_x2gneBdHHnqMaeJjsY96CvGFA7qtfPTirltadmh0Oqkueorh5vM7_JGW747OsyaYEYTn8kaWzLUiAMbCvtir3zrjiFPPpH5_o5KMhLYT4TUVzuMKdOmY7YjzjPggJx_hMwqcQq34pHs_UfvzKfSmw2D0rdJafJm5Yqd0Nk&gsessionid=0nC-lWLKG349s2hUTzJ_CzIeJ-3HT2QlxvgiOCkbbu8bmHdi3UhJaA)  
  <sub>TipRanks, 17 hours ago</sub>  
  Guardant Health (GH) announced a partnership with Pheast Therapeutics, a clinical-stage biotechnology company using the latest advances in cancer biology...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 202.93 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 211.22 (-3.9%), 50d 204.14 (-0.6%), 200d 194.78 (+4.2%); 50d above 200d
Momentum: RSI(14) 41.3 | MACD 0.452 vs signal 1.950 (histogram -1.498)
Returns: 1d -2.9% | 5d -2.9% | 1m -5.1% | 3m +4.7%
52-week range: 166.50 - 248.29 (now 44.5% of the way up)
Volatility: ATR(14) 4.15 (2.0% of price) | annualised 20d 24.5%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 238.10B
Valuation: trailing P/E 9.30 | forward P/E 12.86 | P/B 16.15 | PEG n/a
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
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 4 analysts)
Ratings: 2 strong buy, 1 buy, 1 hold, 0 sell, 0 strong sell
Price target: mean 238.08 (+17.3% vs last close), range 230.00 - 253.00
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Is ExxonMobil Stock So Cheap For Its Cash?](https://www.trefis.com/stock/xom/articles/635218/why-is-exxonmobil-stock-so-cheap-for-its-cash/2026-12-16)  
  <sub>Trefis, 4 hours ago</sub>  
  Exxon Mobil stock closed Tuesday more than a fifth below its October high. At that price, the free cash flow from the past year comes to about 7% of the...
- [ExxonMobil Holdings (NYSE:XOM) Stock Forecast & Analyst Predictions](https://simplywall.st/stocks/us/energy/nyse-xom/exxonmobil-holdings/future)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Discover ExxonMobil Holdings' earnings and revenue growth rates, forecasts, and the latest analyst predictions while comparing them to its industry peers.
- [ExxonMobil at $153 or Chevron at $198: Which Oil Dividend Giant Would I Buy First for 2027?](https://www.google.com/goto?url=CAES5wEBxCJF17ijRSkFHrtZARQjRH8r_qrpPug_XIhS9-L-6Tob6WLWxajQtCAs2ON5xD0h9IsLpGE6Y4reeefDCAw-pKDl-YB928vekEArMY5ynnDxEBKqrMzsn2dEhtnoUuvllo2KzbnSVlOZNd4ovAH4o0oDs5QtqxcN8xsNn3Wf8vVTWQYFfjdL1cGniOEH59z8wEAxc18GEOCGv-MLGytgGtWT_q8BT0cU-_D0kgGkWKbGe_0TSi41ITDtqY98K5Ue71DJfzZ4OhbjHjj_hbC0Jq7ZvokPFF_GVgUwpkaBItFkFD0o3CI&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  Detailed price information for Exxonmobil Holdings Corp (XOM-N) from The Globe and Mail including charting and trades.
- [Why Is ExxonMobil Stock Falling Tuesday?](https://www.google.com/goto?url=CAESnwEBxCJF12nBuAbqec--SeT7l3EmNtCk2Upc7FzwOHhvOmReVTYj4Xb-DthzbacTM6mRSAfLdD2vvMM8AQ36rYfPa6Ar1stbHYUpgQ07KxLp6KhPjl6GkLUcZS9dH1Y3E3qySozHJebrnQoTcwWPj93vFHfMjSj0zRv_YcUl5WO90qQEcnWXePZ3-ZdeJhlCZPzb41uLEW1bPr5cchIkdGw&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>Benzinga, 23 hours ago</sub>  
  ExxonMobil Holdings Corp. (NYSE:XOM) stock fell about 1% on Tuesday as crude oil prices sank to a four-month low amid growing concerns about a global supply...
- [Better Dividend Stock for Retirees: Qualcomm vs. Exxon](https://www.google.com/goto?url=CAESiQEBxCJF1xne4d6XsNIpqjtG4c-VpWaMUy2GFISAiuQ718ja4CYdWvb8xjmko404QKZ_q4-yn9YqzXNCT_iAdgBn88IStBzr5LcYpxrv-88X3nss9afn_bC6BHIMJ04GqnYOlL_MShY8TlydV7ouBylEBYGy_od5TeuWZX0SD1XK_3ydzto6ZF57FQ&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>TIKR.com, 3 hours ago</sub>  
  ExxonMobil raised its quarterly dividend 3.9% to $1.07 a share on Oct. 30, while Qualcomm's $0.92 quarterly dividend matches the rate it set earlier in...
- [XOM Jan 2027 145.000 put (XOM270108P00145000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX1AG_k85xsk3ci-kP-rspLldcaMqBBM8kW2q87mDr_TnOgoERSygoLmmkbplTK5SyPWFPAn7uCPvigb57fMh7XiZ84kXdSzyQMO0FiptiNIRfxpAjhY8fe9575pOskjztaDfiPtZt8L0jEO-b&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Find the latest XOM Jan 2027 145.000 put (XOM270108P00145000) stock quote, history, news and other vital information to help you with your stock trading and...
- [XOM Jul 2027 170.000 put (XOM270716P00170000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXuh7AXick5nwGL3LNH4SoNoSumw01XM03YUMezN6d2-eO-aNP8S7Gvc1Y9yGT5I17CZXBlUoADuWHQvXdRNdKzIKVxeZUHm13UwtlHtOYCUISLhiQmULdH3HzULj147WURtTcMB5ab30cE3iL&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest XOM Jul 2027 170.000 put (XOM270716P00170000) stock quote, history, news and other vital information to help you with your stock trading and...
- [XOM Jan 2027 180.000 call (XOM270108C00180000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXB5rs4wSM3bgl5sfYmyIAUORL69d36Czmv3Elfwpw2kUgdx0Ey3qMvNP2xb1coKXQDBFpVm9dr83ox0Smi3luTGmQUrOg06Pe3grgveCVALzvGukGHYaD9RMLo3QtaYPaPLSliTft7s7icxkB-3rURBXE&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Interactive chart for XOM Jan 2027 180.000 call (XOM270108C00180000) – analyse all of the data with a huge range of indicators.
- [XOM261218C00157500 Interactive Stock Chart | XOM Dec 2026 157.500 call Stock](https://www.google.com/goto?url=CAESbQHEIkXX3jO6oC6W35wwFF40trhwB9f2ISLX-9egb6XlZvBLCjkLXVkDFwhHxeKVDnX4jC462-nBbDDqeFg-u1zXyXP2t_kk5pUArUOfgyrENholDQ4PGghR4oLAlJKRl7esOYgghMdVWOsL8o8&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [XOM Feb 2027 105.000 put (XOM270219P00105000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXjyl3N9bGFAxFT_KzTRCD4fFwBd_LGg23ctICj_nFiIXpO0tyHjaT7P_efzV2Sc4jbQ_xTc9WxvOT2QPH5VRlT433Ssuze2y3WN8aa7y1CBAqOfXLul6P_fUQAxvl0qoaiaoG80MfXRDtY6WC&gsessionid=Xoj1QXkLrWqLgJPku0-bzsCG3QITdVcJMmurkXRDS2K99hRizbiKmw)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest XOM Feb 2027 105.000 put (XOM270219P00105000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 146.62 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 158.47 (-7.5%), 50d 167.77 (-12.6%), 200d 157.51 (-6.9%); 50d above 200d
Momentum: RSI(14) 24.9 | MACD -4.444 vs signal -3.145 (histogram -1.300)
Returns: 1d -0.0% | 5d -10.2% | 1m -12.1% | 3m -10.2%
52-week range: 114.68 - 187.25 (now 44.0% of the way up)
Volatility: ATR(14) 3.61 (2.5% of price) | annualised 20d 27.7%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 598.10B
Valuation: trailing P/E 15.08 | forward P/E 11.92 | P/B 2.25 | PEG n/a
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
Consensus: buy (mean 2.41 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 4 strong buy, 6 buy, 17 hold, 0 sell, 0 strong sell
Price target: mean 183.35 (+25.0% vs last close), range 162.00 - 213.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.88 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 26.31 (-1.7%), 50d 26.92 (-3.9%), 200d 27.45 (-5.7%); 50d below 200d
Momentum: RSI(14) 31.6 | MACD -0.218 vs signal -0.202 (histogram -0.016)
Returns: 1d -0.3% | 5d -1.7% | 1m -2.0% | 3m -9.0%
52-week range: 25.44 - 29.49 (now 10.7% of the way up)
Volatility: ATR(14) 0.21 (0.8% of price) | annualised 20d 10.5%
Volume: 0.68x the 20-day average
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
Three-year record: +10.3% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 714.15M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Choosing the right gold ETF: cost, liquidity, and structure compared](https://www.investing.com/news/stock-market-news/choosing-the-right-gold-etf-cost-liquidity-and-structure-compared-93CH-5088179)  
  <sub>Investing.com, 18 hours ago</sub>  
  Investing.com -- The physical gold ETFs below track the same metal, so their returns are nearly identical. Over the past year they are down about 15%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.55 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 29.34 (-2.7%), 50d 31.26 (-8.7%), 200d 30.15 (-5.3%); 50d above 200d
Momentum: RSI(14) 31.4 | MACD -0.665 vs signal -0.643 (histogram -0.022)
Returns: 1d +0.5% | 5d -4.0% | 1m -5.6% | 3m -13.6%
52-week range: 22.36 - 34.10 (now 52.7% of the way up)
Volatility: ATR(14) 0.41 (1.4% of price) | annualised 20d 16.9%
Volume: 0.04x the 20-day average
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
Three-year record: +11.9% a year | beta to the market 1.09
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
  Natural gas: 3,811.0 billion cubic feet, -23.0 on the week (a draw), 92% percentile over 52 weeks -- high for the time of year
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
Share count change: 1 week: +3.1% (48.12M) over 7d | 1 month: -10.4% (-187.33M) over 32d | 3 months: +3.9% (60.81M) over 90d
Shares outstanding: 56.37M | fund size: 1.61B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.00 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 90.26 (-0.3%), 50d 91.04 (-1.1%), 200d 93.98 (-4.2%); 50d below 200d
Momentum: RSI(14) 41.9 | MACD -0.331 vs signal -0.363 (histogram 0.032)
Returns: 1d -0.0% | 5d -0.5% | 1m -0.8% | 3m -3.9%
52-week range: 89.72 - 97.74 (now 3.6% of the way up)
Volatility: ATR(14) 0.39 (0.4% of price) | annualised 20d 6.6%
Volume: 0.03x the 20-day average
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
Three-year record: +5.8% a year | beta to the market 1.02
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
Share count change: 1 week: -0.3% (-37.40M) over 7d | 1 month: +0.5% (73.35M) over 32d | 3 months: -6.9% (-989.81M) over 90d
Shares outstanding: 149.10M | fund size: 13.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IShares IBoxx $ High Yield Corporate Bond ETF (HYG) ETF Price and Holdings](https://www.businessinsider.com/markets/etfs/ishares-iboxx-high-yield-corporate-bond-etf-us4642885135)  
  <sub>Business Insider, 12 hours ago</sub>  
  Markets ETFs. iShares iBoxx $ High Yield Corporate Bond ETF ETF, HYG. 76.07. Previous close · Dec 14, 2026. Latest News.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.00 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 76.32 (-0.4%), 50d 76.81 (-1.1%), 200d 78.85 (-3.6%); 50d below 200d
Momentum: RSI(14) 36.5 | MACD -0.251 vs signal -0.249 (histogram -0.001)
Returns: 1d -0.1% | 5d -0.4% | 1m -0.9% | 3m -3.5%
52-week range: 75.95 - 81.18 (now 1.0% of the way up)
Volatility: ATR(14) 0.25 (0.3% of price) | annualised 20d 3.3%
Volume: 0.13x the 20-day average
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
Three-year record: +5.5% a year | beta to the market 0.58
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
Share count change: 1 week: +0.1% (16.55M) over 7d | 1 month: -0.6% (-101.00M) over 32d | 3 months: +10.9% (1.71B) over 90d
Shares outstanding: 228.65M | fund size: 17.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IEF 270219 94.00C (IEF270219C94000) Stock Options Chain | Quotes & News](https://www.moomoo.com/options/IEF270219C94000-US)  
  <sub>Moomoo, 24 hours ago</sub>  
  Track real-time IEF 270219 94.00C (IEF270219C94000) stock options chain data and pricing information and news on moomoo App for your options trading and...
- [TreadFi News | China's 10-Year Yield Hits Record Low Near 1.5% as Bank of America Flags Recession Risk](https://www.binance.com/en/square/post/399512392537630)  
  <sub>Binance, 1 hour ago</sub>  
  China's 10-year government bond yield fell to a record low near 1.5% on December 16. That is 3.34 percentage points below the U.S. 10-year yield of 4.84%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.94 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 91.32 (+0.7%), 50d 90.91 (+1.1%), 200d 93.02 (-1.2%); 50d below 200d
Momentum: RSI(14) 59.7 | MACD 0.241 vs signal 0.134 (histogram 0.107)
Returns: 1d -0.2% | 5d +0.8% | 1m +1.9% | 3m +0.8%
52-week range: 88.92 - 97.99 (now 33.4% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 6.8%
Volume: 0.06x the 20-day average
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
Three-year record: +2.3% a year | beta to the market 1.20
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 41.5% of open interest (6,314,309 contracts)
Change on the week: -2.0% of open interest
Crowding: 13% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.1% (-524.94M) over 7d | 1 month: +2.6% (1.17B) over 32d | 3 months: +7.7% (3.25B) over 90d
Shares outstanding: 495.36M | fund size: 45.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Forget Big Tech, Small Caps May Be the Best Short of 2027](https://finance.yahoo.com/markets/stocks/articles/forget-big-tech-small-caps-232433468.html)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  As bad as the stock market looks overall, small caps look worse, making short bets on IWM look promising. Here's how to approach a trade like this.
- [iShares Russell 2000 ETF declares quarterly distribution of $1.0540](https://www.tradingview.com/news/seekingalpha:8d63d4c9b094b:0-ishares-russell-2000-etf-declares-quarterly-distribution-of-1-0540/)  
  <sub>TradingView, 20 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [Stocks Split As Hotter Core PPI Hits Cyclicals](https://www.google.com/goto?url=CAEShwEBxCJF12ur3l4bctxBBD3_1Qkz2GSgF3mPR2r-I1Nx_ZkACCenE2k1bW_pCi6hxieT2G5zNssIxltgLQM5NHXfLI7TxXRGJOpC0-oFZM2y7qsgJ7Bk8HGubhPJgCaUVehndv64If2pelT7bcPlnUeBnIC5qdmQ0l5ijumkzwsGhywVqW7zvts&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>Finimize, 20 hours ago</sub>  
  Energy, financials, and health care ETFs fell while tech and semiconductor funds rose, even as crypto slipped in midday Tuesday trading.
- [Innovator U.S. Small Cap Power Buffer ETF™ - January (BATS:KJAN) Price, Holdings, Fees & Analysis](https://www.google.com/goto?url=CAESYwHEIkXXomt4y9WfCv-wGk53bvPFRJ9a1KBHYEktrS_1hjIworXeyZprgrJIgQV9jCXZdyNZWWJGGzWx5HEsyd8Saxqr8cJmVSqQJ98pUMsm--KWfI4PDwr9Qm-cK9fyStlWBg&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  Research Innovator U.S. Small Cap Power Buffer ETF™ - January (BATS:KJAN): price, returns, top holdings, fees, dividend yield, sector and region...
- [Innovator U.S. Small Cap Power Buffer ETF™ - July (BATS:KJUL) Price, Holdings, Fees & Analysis](https://www.google.com/goto?url=CAESYwHEIkXXMmfSLWFPE5d60i6OKHLDEEWFsw2PJRFDJkdtCYTIrS3xgMA7Gow4Pf4Edps_K7MfRKYkr1C9nAnD8xwfTDjKxik5MypgCTx_nwSXd7mF26b2ChZETknnzF24-yJYoA&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  Research Innovator U.S. Small Cap Power Buffer ETF™ - July (BATS:KJUL): price, returns, top holdings, fees, dividend yield, sector and region...
- [Stock Market Today: Dow, S&P 500, and Nasdaq in Focus at the Opening Bell](https://www.google.com/goto?url=CAESrwEBxCJF1wL2a-pAyzmTjQ3kl7NFoyJ5TgX8e8HW9_TAeaPNMYAen2Gv4ebzmmEmOUHaT2aZZva8VxTs8cQmKz5XExj0ge4TjXKZPAJSp0ruzCUsIDEtUOthcvYbcrdgma0EKsZvqOXcS91Jzv3bfqDPGeQ2DrAWoq_zagfOr_AcJRC9aD3Dq8Dinsa9Pn2SETJ-Opi6k3ruu7foBWvxZBLVyMunKLChePwMS38Qje3I&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>24/7 Wall St., 45 minutes ago</sub>  
  NVIDIA (NASDAQ:NVDA) sank more than 3% to a new 2026 low, dragging the Dow down nearly 800 points and erasing its yearly gain. Futures rebound this morning,...
- [Should Global X Russell 2000 ETF (RSSL) Be on Your Investing Radar?](https://www.google.com/goto?url=CAESlgEBxCJF16VBZaybT9w2oIO64XXfhCCbbAnE4bC0H0t94rpMRdgkhPu4FJ7J3Uyulpd_GTMvMlANZ4JCQHu7pEHV1EUrjfCNIXdoIgYyBz9WNho36elCdIps6Mc083OhUHykJ11c-Bmax5snRVvdJyb2cJmgAjQoYdK7Pqp6s6gR9m19StHKk36BFh4kbfTNtlAY0VgqhT0&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Designed to provide broad exposure to the Small Cap Blend segment of the US equity market, the Global X Russell 2000 ETF (RSSL) is a passively managed...
- [U.S. PPI Falls, But Sticky Core Will Do Little To Placate The Hawks (DIA)](https://www.google.com/goto?url=CAESnQEBxCJF18Mpcaml56ApftRl0-m64wWGanx3NxnaA9Uv7FMVPrV05ze4HEDGzV2yjxGjbwdW6Q68IVeIq31mShsjUZvjgVNm60WNh8kNWcVOApXWvHWDLZEauhMbunBsI-tWXRd3C6tD42RUZRZxZNgabOHhphAQ77clS3w2NmUItpPldJi35S0yuuO0Z0jdz63C8G4_KEJ1JqRXgxp6&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  US headline producer prices fell sharply on the back of steep declines in food and energy prices, but core inflation remains sticky.
- [How to Buy Robo Global Robotics & Automation Index ETF (ROBO)](https://www.google.com/goto?url=CAESiAEBxCJF1_hp5tifnuM_O0qoLqdmcCcwCZqVPxE564DmNVspdTg_EEky6R4_zlnpQcLF_lROKPEeFkA3pzXYXo4xPK1qeCgshSTTrGn1piS8hV1i1QG4gck--rmpxYoxUxebPeiTkc9pOr0ltEuVKsygnqQ-DgvxOuH4VtTyGmrCIm8YQaWdUqUq&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>The Motley Fool, 22 hours ago</sub>  
  The ROBO ETF lets you invest in robotics and AI without choosing individual stocks. Learn more about investing in the ROBO ETF.
- [Stock Market Today: Oracle Dampens Stocks’ Inflation Fears Before the Opening Bell](https://www.google.com/goto?url=CAES4gEBxCJF1yCwvzp1fKXrHWi58oKfby8OhROg-fuDfowrrzOcQceQya1uV2i0Sz-kpAI0qpPIXtQ8zbN2okJtgjnzm0VqDsGGpnqbbBpmjq3wgwamYCkqruKeJ-HnGsXlkfCdwQAQqCSdnsxr-ZaOktQNPW6FMyQ4jHchFBu2hQZR-RIuGhaZ7gSmNR7mAcJ-Jqr1JDMBpXPwhLvCO5qvtSYK78L-_ytwyGCK0PBofc9hG7wT4Zm1NhYWODIU-DGDbrjlFqvpKQ2MX2VO64yT3oNHCsWyHNnHdqbkYEF7Wx99A2Qr&gsessionid=GxG5qvGyj0sgjE6dufZYcUMmiatyRU48-D5HMARdlN9UHw1-OQuXlw)  
  <sub>The Globe and Mail, 23 hours ago</sub>  
  Detailed price information for Oracle Corp (ORCL-N) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 256.73 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 268.05 (-4.2%), 50d 273.53 (-6.1%), 200d 280.02 (-8.3%); 50d below 200d
Momentum: RSI(14) 32.8 | MACD -3.993 vs signal -2.492 (histogram -1.501)
Returns: 1d +0.1% | 5d -5.8% | 1m -5.9% | 3m -10.1%
52-week range: 239.61 - 305.09 (now 26.1% of the way up)
Volatility: ATR(14) 4.80 (1.9% of price) | annualised 20d 24.7%
Volume: 0.09x the 20-day average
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
Three-year record: +10.7% a year | beta to the market 1.28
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.37 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.6% above the current prices
Holdings read: GKOS, FROG, BTSG, HZN, KYMR
Recent rating changes among them:
  - GKOS: 2026-10-29 HC Wainwright & Co.: main, Buy -> Buy
  - FROG: 2026-11-12 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - BTSG: 2026-11-03 Guggenheim: main, Buy -> Buy
  - HZN: 2026-10-15 Jefferies: init, ? -> Buy
  - KYMR: 2026-11-02 Barclays: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 6.7% of open interest (446,281 contracts)
Change on the week: +0.2% of open interest
Crowding: 90% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 72.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Saba Capital Management, L.P. Adds to Mexico Fund Inc (MXF) Stake -- Shares Trade 38% Below GF Value](https://www.gurufocus.com/news/9258341/saba-capital-management-lp-adds-to-mexico-fund-inc-mxf-stake-shares-trade-38-below-gf-value)  
  <sub>GuruFocus, 14 hours ago</sub>  
  Saba Capital Management, L.P. (Trades, Portfolio) has increased its position in Mexico Fund Inc (MXF), according to a recent regulatory filing. On…
- [Saba Capital Management, L.P. Adds 72,960 Shares of Japan Smaller Capitalization Fund Inc (JOF)](https://www.gurufocus.com/news/9258340/saba-capital-management-lp-adds-72960-shares-of-japan-smaller-capitalization-fund-inc-jof)  
  <sub>GuruFocus, 14 hours ago</sub>  
  Saba Capital Management, L.P. (Trades, Portfolio) has increased its stake in Japan Smaller Capitalization Fund Inc (JOF), a U.S.-listed closed-end…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.80 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 103.57 (+0.2%), 50d 103.53 (+0.3%), 200d 106.51 (-2.5%); 50d below 200d
Momentum: RSI(14) 53.0 | MACD 0.061 vs signal -0.014 (histogram 0.074)
Returns: 1d -0.3% | 5d +0.1% | 1m +1.0% | 3m -1.3%
52-week range: 101.83 - 111.72 (now 19.9% of the way up)
Volatility: ATR(14) 0.47 (0.5% of price) | annualised 20d 5.6%
Volume: 0.05x the 20-day average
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
Three-year record: +2.4% a year | beta to the market 1.23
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
Share count change: 1 week: -0.8% (-270.86M) over 7d | 1 month: +3.7% (1.20B) over 32d | 3 months: +4.9% (1.57B) over 90d
Shares outstanding: 322.25M | fund size: 33.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [This S&P 500 ETF Has an Underrated Buy-the-Dip Strategy That Most Investors Don't Know Exists](https://www.theglobeandmail.com/investing/markets/stocks/RSP-A/pressreleases/9303738/this-sp-500-etf-has-an-underrated-buy-the-dip-strategy-that-most-investors-don-t-know-exists/)  
  <sub>The Globe and Mail, 3 hours ago</sub>  
  Detailed price information for Invesco S&P 500 E.W. ETF (RSP-A) from The Globe and Mail including charting and trades.
- [What Happens When Brazil, Mexico, and Canada Form a Group to Oppose Trump Influence](https://www.tradingview.com/news/baystreet:a2b418a58094b:0-what-happens-when-brazil-mexico-and-canada-form-a-group-to-oppose-trump-influence/)  
  <sub>TradingView, 55 minutes ago</sub>  
  Bloomberg reported that Brazil (EWZ), Mexico (EWW), and Canada (EWC) are planning to form a group to discuss trade and organized crime issues.
- [Notable ETF Inflow Detected - RSP, PTC, MTD, OKTA](https://www.google.com/goto?url=CAEShwEBxCJF10m4hdsyIaQ0K2OKoohKY_GAZ4ga4PH5DeejKPMd_dq4ta-amlFgw0zkVEc5szHbBuZ9jbkBNbWVQmm63hI4qEc5ZGbdEYUoYqn_WYzmJ6t_9UjJfXzS0OTK6xdnuDz3bS11Dd-hmI5OzbcaTtNtdDoW3VGG7mZD_l88pjRVDxcbCfs&gsessionid=v85eD-cRX_7tZHlyH1Lr_y_sryqTmSjCFrSLCw4uCH6yDf6pazha6Q)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the Invesco S&P 500 Equal...
- [2 Closed-End Fund Buys In The Month Of November 2026](https://www.google.com/goto?url=CAESmAEBxCJF1-sAEwdOOzK25OMVp3Ji07fOT6n6bg-5w-HD8LnzKx1TY7gJOL7bYQLABlhUCgY9BqYRGrkYYPBjgk6W3vk1ChPqxGQQ30WKyNiUrjtYrLftz4mItZhuhU-NPl359J3nDRV2ToM7kP069tS3h5PhwY8UCmYu3fGPZlMt5fQrpfJMGOEL123qCujbQviTiBuYrsL5Sw&gsessionid=v85eD-cRX_7tZHlyH1Lr_y_sryqTmSjCFrSLCw4uCH6yDf6pazha6Q)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  I added to BlackRock Science and Technology Term Trust and Eaton Vance Enhanced Equity Income Fund II as technology valuations retreated.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 207.27 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 214.70 (-3.5%), 50d 216.10 (-4.1%), 200d 210.26 (-1.4%); 50d above 200d
Momentum: RSI(14) 32.6 | MACD -1.844 vs signal -0.638 (histogram -1.206)
Returns: 1d -0.1% | 5d -5.0% | 1m -5.3% | 3m -2.8%
52-week range: 188.07 - 223.33 (now 54.5% of the way up)
Volatility: ATR(14) 3.03 (1.5% of price) | annualised 20d 18.9%
Volume: 0.07x the 20-day average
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
Three-year record: +11.9% a year | beta to the market 0.75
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
Ratings by weight: buy 55.1% | hold 44.9% | sell 0.0% (mean 2.45 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -0.6% above the current prices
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
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 10.6% of open interest (2,156,509 contracts)
Change on the week: +1.3% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +3.6% (3.56B) over 7d | 1 month: +9.2% (8.66B) over 32d | 3 months: +5.3% (5.13B) over 90d
Shares outstanding: 493.90M | fund size: 102.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Trump Is Why The Fed Raised: 2027 Macro Playbook (NASDAQ:SHY)](https://seekingalpha.com/mp/1401-the-pragmatic-investor/articles/6372678-trump-is-why-the-fed-raised-2027-macro-playbook)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Last week the Fed did exactly what I expected, and exactly what Trump didn't want.It raised rates to 4% to 4.25% in a 12-0 vote, days after a White House.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.50 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 81.39 (+0.1%), 50d 81.38 (+0.2%), 200d 81.87 (-0.4%); 50d below 200d
Momentum: RSI(14) 57.2 | MACD 0.009 vs signal -0.015 (histogram 0.024)
Returns: 1d +0.0% | 5d +0.3% | 1m +0.3% | 3m +0.2%
52-week range: 81.05 - 83.18 (now 21.4% of the way up)
Volatility: ATR(14) 0.12 (0.1% of price) | annualised 20d 2.3%
Volume: 0.18x the 20-day average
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
Three-year record: +3.6% a year | beta to the market 0.27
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 28.3% of open interest (3,976,329 contracts)
Change on the week: +1.0% of open interest
Crowding: 92% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.2% (-63.00M) over 7d | 1 month: -1.8% (-505.75M) over 32d | 3 months: +4.2% (1.09B) over 90d
Shares outstanding: 331.98M | fund size: 27.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Half Your Retirement Income Is Already Gone](https://seekingalpha.com/article/4978112-half-your-retirement-income-is-already-gone)  
  <sub>Seeking Alpha, 30 minutes ago</sub>  
  Retirement income loses purchasing power: at 3% inflation, a fixed $47000 income buys only about $26000 worth after 20 years.
- [Taiwan's 00919 High-Dividend ETF Rebalances: 8 Additions, 8 Removals — 1.62 Million Beneficiaries Affected as Electronics Distributors and Memory Stocks Enter, CTBC Financial and EVA Airways Exit](https://finance.biggo.com/news/966c6f06-f1fb-43cc-aaa2-f0c8912992b1)  
  <sub>BigGo Finance, 4 hours ago</sub>  
  Taiwan's third-largest ETF by assets, the Capital TIP Taiwan Select High Dividend ETF (00919.TW), announced its latest constituent adjustment on…
- [Want Exposure to Micron Earnings Without Buying the Stock? This $8.57B ETF Makes MU Its Top Holding](https://www.google.com/goto?url=CAESuwEBxCJF1-XpoUKT3FtoZZz5ZqO-gnhfJCCl0o2nrEtKFZ9ng8X-44DO2tAVGq-fD-6Cyg2qTh328KhH-mdZlG_RwJ5J0x8mAFMH6einmSHXLC5BjDneIY4GoXzWGcWWQwxrdFe4myInuqo-WavNiPF_ILA1HkNgBKwQa4JLTX_1PgvPGM0DT8pBnh1f482gvI-UqlYSGD2Tdixtbht_ne7kKypn8UQwXN4qNEBUi0zmFOKz_teq7aUeTcH5&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>TipRanks, 55 minutes ago</sub>  
  Micron Technology ($MU) will report its fiscal first-quarter 2027 earnings after the market closes on Thursday, December 17. Investors looking for exposure...
- [iShares USD TIPS UCITS ETF (TPSAA.XC) risk](https://www.google.com/goto?url=CAESbQHEIkXXh5DbfdkqSWXCplXSW5QIYOoX8i_ruF46YhcyzLWsQtFKRi0R_WoB9cRjvaueQgGAWC6G4yNvtG1nw_CVGMVuPRP1lGa4Urp8wSHNp-aDb1ZSoRj67-6CjhSzcVLOpK8GoA33QOGClhk&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>Yahoo Finance Australia, 16 hours ago</sub>  
  View historical risk statistics for iShares USD TIPS UCITS ETF (TPSAA.XC).
- [A Retired Couple Wants Income That Keeps Up With Prices. Here's What $500,000 Split Between TIPS and Dividend Stocks Pays a Month](https://www.google.com/goto?url=CAES7QEBxCJF15Qe_b7z3XiGA6zJP4SZRLOPLpU4BlIj7v1L6breqzaYTcLuUT-PRbaVP5VsYPoQknJivGTLayrTKdsQP-bkOPZcHJLrqPEN6ZIoQsWXsWOUMq2BQagfAqr8wjr8v-ly3R3g1-JxZzi95_tFOpCeCJut0SWbwffLBnL_wj05VnK2OM2BKlBKBk-eelrcrh6Xywk3xld9QW6quO0sx2F585M3VRtzkKycN2FdN4SYJexscmwgtuHbX7em6fEqVl0peAAd-jw3HRlty_i_dEmbPQrHSwh4JuT-KDEAj8JNy7a0m9R-PQ1fI8g&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  With $500,000 to invest, your worry is simple: will your income keep up? You'll set last year's grocery receipts next to this year's, and the same cart will...
- [A Retired Couple Wants Income That Keeps Up With Prices. Here’s What $500,000 Split Between TIPS and Dividend Stocks Pays a Month](https://www.google.com/goto?url=CAESjgIBxCJF1wf7oPaiRGiGR_2BpqP3_4XOxGRN2G6YRgsZH7Jt1TTCc3fWci_P11rx1sO74Er8npKuH9Gcg2HVhGaZzmtReMtZKxMi47KsnMrc5tD2zhbbDZWy3duaCJjH29FsgCzlzf0dPvmxIFSaWVchulxQfY8Y4pwf8bzXwpT4UfO2M79k4h0w4Pf5rQ4Yg0WTtgAPWfyLhx6RDpLSkbTZQ6tJlIGYIOj31010O7nijENgpTJWT1gKZTX6C2AU_vxyaP3YNye5gi5JsKHVkvhxG1IL-tdadsSuzVAnzyRKFVm-MQ5ZwqjA_qEeOSGnMU9kUV08ZpkvP6TxsC025XNIl2b9liWaoAHPK5f6-pM&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>The Globe and Mail, 18 hours ago</sub>  
  With $500,000 to invest, your worry is simple: will your income keep up? You'll set last year's grocery receipts next to this year's, and the same cart will...
- [Darden Restaurants Reports Q2 Earnings This Week – Who Owns DRI Stock?](https://www.google.com/goto?url=CAESnQEBxCJF1wxHSkCpAJkRRhdj3ztyWAeXw01dJjQ88kiwJLaheMfepg-c3UdoybZpPQUKyiT-QlK1U3TUQaEN5i3h6rNc1KfYIiLJGTGF_2-EOXVLvrokzg0qMZwAAbuNH0eL2dxikVeOT8IL0_NcUBLVwbbNTeLNOPkrLl2KVyJQkRBI-41npU1QyolnTdFx6-_qsY1IUnJwEwB0-ff8&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>TipRanks, 3 hours ago</sub>  
  Darden Restaurants ($DRI) is set to report its fiscal second-quarter earnings this week on December 18. Wall Street analysts expect the company,...
- [Cyberattacks Are 2027’s Biggest Market Risk. Here Are 3 Strong Buy Cybersecurity Stocks Analysts Love](https://www.google.com/goto?url=CAESvgEBxCJF147Z7jnjyBrCc32yAYpNS5XKkyoGI1NMueZsJFsvetyn6JUEtbhAfcg7zAKLL8wWc-4tqpAh48c5kKhH8cQwXrHI_3lhqKi5mdZluiP4RLiDEfuRvlEa6b-uanF3atCLklA-hP89SnZhS_RvhLCVywXurESqREiMUgPXGv7gfhhLoEVi3mI9Cs7b6qPf6SSgNd5jYvQuc4qBok1tE10YcTJqCA7uJcn1vOWbpUJc8JVnfUkJ9G30lmtV&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>TipRanks, 25 minutes ago</sub>  
  Digital security breaches top Wall Street's worry list entering 2027 ahead of unexpected central bank rate hikes, French political unrest and rising...
- [UBS ETF – Bloomberg Barclays TIPS 10+ UCITS ETF (USD) A-dis EUR iNAV (DE000SLA7A14.SG)](https://www.google.com/goto?url=CAESdQHEIkXX857qL2LJjMfMAMcGkRUOCR1RV8I6C0zKBV3axQ9XZBLWj8veE29lUb0MM4IsBUb6MR8COMoD4H2z6ykfoFui_VvwJVKDh6KjIT6IEhW-OT2NBha5qsWrlJLfZr-Ao1YfZNk0vpceY7LmK_jl5Pgi9g&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  Interactive chart for UBS ETF – Bloomberg Barclays TIPS 10+ UCITS ETF (USD) A-dis EUR iNAV (DE000SLA7A14.SG) – analyse all of the data with a huge range of...
- [Honeywell’s (HON) Entire $6.45 Billion Quantinuum (QNT) Stake Registered for Potential Resale](https://www.google.com/goto?url=CAESsQEBxCJF177LWHzaQx0xwKNJoMzcX8hWt9BPAQWFcHCEKth8MFM2HdrgjXz3VeDmQT7ESk_y7P7HN2tVkhykmw2E9IKp8pc1Fjq22aB9Ka0NnjNUCojDN8axrcMkE_as3ePhz6zIDxnKSqyZvYo1hkaBFXfNSFua4CMjneR8i8cKUlXoesQ-o3NwgBK2d0gnYGFfewK6Fz276iQkIS4cR7G7scY4cQg6MrlnOYCHHic3QJE&gsessionid=4ki6xSDoRqPgJ6CIGalG9kqMQsqDzB4_GoKQOMmSXM8d_9Kn6vlEZA)  
  <sub>TipRanks, 2 hours ago</sub>  
  Just six months after Quantinuum's ($QNT) stock market debut, its largest shareholder, Honeywell International ($HON), has gained the flexibility to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.93 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 104.94 (-0.0%), 50d 105.28 (-0.3%), 200d 107.96 (-2.8%); 50d below 200d
Momentum: RSI(14) 48.6 | MACD -0.132 vs signal -0.198 (histogram 0.065)
Returns: 1d -0.1% | 5d +0.2% | 1m +0.3% | 3m -0.7%
52-week range: 103.90 - 111.88 (now 12.9% of the way up)
Volatility: ATR(14) 0.37 (0.3% of price) | annualised 20d 6.1%
Volume: 0.03x the 20-day average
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
Three-year record: +2.6% a year | beta to the market 0.78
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 41.5% of open interest (6,314,309 contracts)
Change on the week: -2.0% of open interest
Crowding: 13% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.8% (-108.39M) over 7d | 1 month: -2.7% (-402.81M) over 32d | 3 months: -4.1% (-611.86M) over 90d
Shares outstanding: 136.06M | fund size: 14.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Fed's Bowman will focus on energy prices, AI buildout in informing monetary policy (TLT)](https://seekingalpha.com/news/4683318-feds-bowman-will-focus-on-energy-prices-ai-buildout-in-informing-monetary-policy)  
  <sub>Seeking Alpha, 17 minutes ago</sub>  
  Federal Reserve Vice Chair for Supervision Michelle Bowman is focusing on two specific areas - energy prices and AI - to inform her monetary policy...
- [Treasuries Outperforming Stocks as S&P 500 Ratio Hits Lowest Since June](https://beincrypto.com/treasuries-outperforming-stocks-sp-500-ratio/)  
  <sub>BeInCrypto, 3 hours ago</sub>  
  Treasuries are outperforming stocks sharply, with the S&P 500 down 16.2% against long-dated bonds since Oct. 6. The Kobeissi Letter says the turn challenges...
- [December 30th Options Now Available For iShares Trust - iShares 20+ Year Treasury Bond ETF (TLT)](https://www.google.com/goto?url=CAESswEBxCJF133P0EpIkgCYJaCDmkHRJ99dvP3ZfwdKdivCmpj1BGj2LlZNYzT_fMgmKtjBLIBaSNwZ2riOl-sfzrSxAQHJ1Rs6Zj482zoOigiwlPS7YAG0kTu6ftGzkaJkYM8DCOc9Q7EO9ZLX0IjHTh3C5TWxQfS8ImCQJwbg1RmrJZ7jY-rtODvWlIQphmzsNQgCvssC9r2eXJq81WwVm35b2mHd-XCUYteJ-azRiJzl-vUvvA&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in iShares Trust - iShares 20+ Year Treasury Bond ETF (Symbol: TLT) saw new options begin trading today, for the December 30th expiration.
- [Battling The Trend In Bonds With The Leveraged TMF ETF In 2027 (NYSEARCA:TMF)](https://www.google.com/goto?url=CAESowEBxCJF1-p3tOQQjHpmqefIn8AvLlcQB9rUNKk48ycA8mMT2KHK21XEOlJj_QtJpcbmpfFcNKM93gq-ZYw14N8mc8Q6CrT1o-ERncWBErySY8dmc-9h_ZA91CssPTH18bBFuGbV8R6kaLu4a9r4RtJmXigmgwNjpmmwdha57cHGFvtRyXxpzM7cjbA4_oLXX9YAvDOK9QS80aYA_PsxNad8AK3T&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Direxion Daily 20+ Year Treasury Bull 3X ETF could magnify safe-haven rallies in long Treasuries, set against a bear market, inflation, rising debt,...
- [Innovator 20+ Year Treasury Bond 9 Buffer ETF™ - July (BATS:TBJL) Price, Holdings, Fees & Analysis](https://www.google.com/goto?url=CAESYwHEIkXXC2ljWZEzsGt5O2CjnyolhJ4Rxafe8wVOpny1Ces49IUAIgDREe6Oy_YpaxYmgV4m8o6TUcI8z6uuZMF8mSI0VB5rtquxFCMV-ji2pnTENYjXe3KMCNksobbXiPgRYA&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  Research Innovator 20+ Year Treasury Bond 9 Buffer ETF™ - July (BATS:TBJL): price, returns, top holdings, fees, dividend yield, sector and region...
- [Treasury Bond Diversification In This High Risk Environment (NYSEARCA:SPY)](https://www.google.com/goto?url=CAES1QEBxCJF14vBYKh98wVCc_f2S-nqCfz95jqmvxoDybfn8AQpCraSthSW5-pH5dzgpXt6wjPi2kvIHIzd8zM-ivYsqOR-hH7zYKvxXQCYx44gA8b1vIlgsWlnHPjlfPdGNCmb5iJ07GK3G2zJCVH--VdO3VGNv3d_qSRx7Yl4aTQWPEPBWhireMBl9xZXjJ7nZVR5S7_uU9CpUHoaIgNIBCZ66ojD4UnUhVA81YbCIM9rHuLExqDn2B_kPfmT97w1yoaMpaR7IWk8uyBhtlqRIlM6KG30cHA&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  The bull case for Treasury bonds: During COVID, Treasuries rose over 10% while the S&P 500 fell 31%; a 50-50 SPY-TLT portfolio lost at most 10%.
- [Innovator 20+ Year Treasury Bond 5 Floor ETF - Quarterly (BATS:TFJL) Price, Holdings, Fees & Analysis](https://www.google.com/goto?url=CAESYwHEIkXXypJfHkncYEbZYXJ1cECB_HtepGlomP9GjmYeHNrnTYHV-9bTez9hh--BV_fhHsycYZ8kviqMfTt_vid04nurrDoYjpkULJCTWgqoRPSkrZ6Yf57qTKBCrcgjmiy6LQ&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  Research Innovator 20+ Year Treasury Bond 5 Floor ETF - Quarterly (BATS:TFJL): price, returns, top holdings, fees, dividend yield, sector and region...
- [International Returns Not Helped By The Fed In 2026](https://www.google.com/goto?url=CAESlAEBxCJF14eOBkt8ETp71Rf6pZAHUkc2x21iFVys13-s8pQgZWT6oxYi2rZ7ZMhiSaxZRwbx0SyJ1_7cwQ9Q6yQzbc8FYHTZBnDM4ZJuxKvm_YLatTLb-_IfwnpQ9cgc11c6Nfb4CPzteKb2Mw5JDzqHllRuVA9X-UnpTmkcE6FYQtN0S81sgOU8AH2d6tMTm3daK2I-&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  YTD international returns are now all below the 1-year annualized returns, which was not the case before October '26.
- [Global Equities Sentiment ‘A Lot Worse’ Than BofA Global Fund Manager Survey Indicates, Says Roundhill Investments’ Drew Pettit](https://www.google.com/goto?url=CAES9QEBxCJF13SZKKGcYniDvFMGiAyLaxNsQkgYjyOZchgNDKnTNW3lKElaTJaa_buFLeNtPJoFsEyZ93r_P_VHMlhfcRgwc7keMSZoKkuswkUUHcIJBQvXsEq0A0O2Ph7_nzaQsNHiFqGBsO-L15hDBBz07Aexi3cfMNiNQ8JpcPuZrxVrXXNqKpHLCfuLBcFe14jyIAtSk7Dvc9l6s_FhczXaJ6JeZUOYHv81JuXoxppxf8-LgV2n2Hj2dvv7KdrNrhR7oE2GVOgfe2bGaErClrKCxKzwQ4JR2aPX1ESOoYQDEmtU5LIlynFByfDVoQ_vxKBwJgySzw&gsessionid=ji23XVJskj2bwCPJTZkXAFPwQq8zXDVpCOgwWKo07s2B51eZuXL98Q)  
  <sub>TradingView, 8 hours ago</sub>  
  The sentiment around global equities is much worse than market surveys indicate, Drew Pettit, Roundhill Investments chief investment strategist,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.74 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 81.10 (+0.8%), 50d 80.62 (+1.4%), 200d 83.43 (-2.0%); 50d below 200d
Momentum: RSI(14) 55.9 | MACD 0.318 vs signal 0.168 (histogram 0.150)
Returns: 1d -0.7% | 5d +0.8% | 1m +3.0% | 3m -0.0%
52-week range: 77.11 - 90.82 (now 33.8% of the way up)
Volatility: ATR(14) 0.74 (0.9% of price) | annualised 20d 12.4%
Volume: 0.13x the 20-day average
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
Three-year record: -1.9% a year | beta to the market 2.28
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
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 36.0% of open interest (2,471,167 contracts)
Change on the week: -0.5% of open interest
Crowding: 35% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EUR/USD Price Forecast — EURUSD (1.0743) 1.0900 Upside Target on ECB Hike to 2.75% and ZEW Miss](https://www.tradingnews.com/news/eur-usd-sinks-to-21-month-low-near-10728-as-ecb-275-hike-puts-10900-usd-in-play)  
  <sub>TradingNEWS, 21 hours ago</sub>  
  Trading News EUR/USD held 1.0743 after a 21-month low at 1.0728 as the ZEW fell to 24.0 and the dollar index topped 106, with an ECB hike to 2.75% aiming a.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.42 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 29.93 (+1.7%), 50d 29.42 (+3.4%), 200d 28.35 (+7.3%); 50d above 200d
Momentum: RSI(14) 74.2 | MACD 0.267 vs signal 0.245 (histogram 0.022)
Returns: 1d +0.5% | 5d +1.7% | 1m +2.9% | 3m +7.2%
52-week range: 26.47 - 30.42 (now 100.0% of the way up)
Volatility: ATR(14) 0.14 (0.5% of price) | annualised 20d 6.0%
Volume: 0.07x the 20-day average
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
Three-year record: +6.4% a year | beta to the market -13.21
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
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 7.1% of open interest (53,106 contracts)
Change on the week: -4.2% of open interest
Crowding: 55% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.3% (-6.20M) over 7d | 1 month: -2.2% (-11.09M) over 32d | 3 months: +51.1% (165.11M) over 90d
Shares outstanding: 16.04M | fund size: 488.07M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [December ECB Cheat Sheet: FX Concerns (Re-)Enter The Room](https://seekingalpha.com/article/4978073-december-ecb-cheat-sheet-fx-concerns-re-enter-room?source=feed_all_articles)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  A fully telegraphed 25bp hike on 17 December won't come with a dovish pivot, in our view.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.93 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 85.01 (-3.6%), 50d 86.49 (-5.3%), 200d 87.57 (-6.4%); 50d below 200d
Momentum: RSI(14) 31.2 | MACD -1.009 vs signal -0.639 (histogram -0.370)
Returns: 1d -0.7% | 5d -5.8% | 1m -6.9% | 3m -8.3%
52-week range: 79.18 - 93.19 (now 19.6% of the way up)
Volatility: ATR(14) 1.08 (1.3% of price) | annualised 20d 19.6%
Volume: 0.06x the 20-day average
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
Three-year record: +12.6% a year | beta to the market 0.85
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
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +31.4% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 4.1% of open interest (514,869 contracts)
Change on the week: +0.0% of open interest
Crowding: 90% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +4.0% (1.37B) over 7d | 1 month: +4.3% (1.46B) over 32d | 3 months: -0.6% (-199.17M) over 90d
Shares outstanding: 435.87M | fund size: 35.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [International Returns Not Helped By The Fed In 2026](https://seekingalpha.com/article/4978033-international-returns-not-helped-by-fed-in-2026)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  YTD international returns are now all below the 1-year annualized returns, which was not the case before October '26.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.33 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 53.45 (-2.1%), 50d 55.65 (-6.0%), 200d 57.86 (-9.6%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -0.861 vs signal -0.776 (histogram -0.085)
Returns: 1d +0.9% | 5d -3.4% | 1m -4.6% | 3m -12.7%
52-week range: 50.62 - 61.44 (now 15.8% of the way up)
Volatility: ATR(14) 0.94 (1.8% of price) | annualised 20d 32.9%
Volume: 0.14x the 20-day average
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
Three-year record: +11.4% a year | beta to the market 0.77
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
Weighted price target: +70.4% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 0.3% of open interest (1,107,675 contracts)
Change on the week: +2.8% of open interest
Crowding: 20% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 74.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.00 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 68.69 (+1.9%), 50d 76.31 (-8.3%), 200d 88.23 (-20.7%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -1.727 vs signal -2.388 (histogram 0.661)
Returns: 1d +0.6% | 5d +1.1% | 1m -0.8% | 3m -25.4%
52-week range: 64.56 - 102.94 (now 14.2% of the way up)
Volatility: ATR(14) 1.85 (2.6% of price) | annualised 20d 32.1%
Volume: 0.05x the 20-day average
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
Three-year record: +11.1% a year | beta to the market 0.13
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +66.0% above the current prices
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
Share count change: 1 week: -0.7% (-3.88M) over 7d | 1 month: -11.1% (-66.35M) over 32d | 3 months: -11.1% (-66.64M) over 90d
Shares outstanding: 7.60M | fund size: 532.06M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Star Gold 4Q 2026: EPS ($0.01) — 10-Q Summary](https://www.tradingview.com/news/tradingview:7ccd5a4d6a5e3:0-star-gold-4q-2026-eps-0-01-10-q-summary/)  
  <sub>TradingView, 21 hours ago</sub>  
  Star Gold reported no operating revenue in either period, while its net loss widened year over year as it advanced permitting for the Longstreet Property.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 109.87 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 109.30 (+0.5%), 50d 113.65 (-3.3%), 200d 121.55 (-9.6%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -0.592 vs signal -0.851 (histogram 0.260)
Returns: 1d +0.5% | 5d -2.2% | 1m +0.3% | 3m -12.4%
52-week range: 101.51 - 137.69 (now 23.1% of the way up)
Volatility: ATR(14) 2.54 (2.3% of price) | annualised 20d 37.4%
Volume: 0.10x the 20-day average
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
Three-year record: +27.4% a year | beta to the market 0.90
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
Weighted price target: +21.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 280.17M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Philippines ETF (EPHE) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EPHE/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest iShares MSCI Philippines ETF (EPHE) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.76 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 40.79 (-7.4%), 50d 42.62 (-11.4%), 200d 41.04 (-8.0%); 50d above 200d
Momentum: RSI(14) 28.6 | MACD -1.102 vs signal -0.805 (histogram -0.297)
Returns: 1d -1.7% | 5d -8.5% | 1m -13.7% | 3m -15.7%
52-week range: 34.27 - 45.76 (now 30.3% of the way up)
Volatility: ATR(14) 0.83 (2.2% of price) | annualised 20d 35.0%
Volume: 0.04x the 20-day average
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
Three-year record: +25.4% a year | beta to the market 0.89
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
Ratings by weight: buy 84.7% | hold 15.3% | sell 0.0% (mean 2.16 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.6% above the current prices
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
Share count change: 1 week: +6.1% (69.85M) over 7d | 1 month: +36.9% (326.04M) over 32d | 3 months: +69.5% (496.07M) over 90d
Shares outstanding: 32.03M | fund size: 1.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Australia ETF Sets $0.489032 Semiannual Distribution](https://www.tokenpost.com/news/investing/75852)  
  <sub>www.tokenpost.com, 22 hours ago</sub>  
  The iShares MSCI Australia ETF (EWA) declared a semiannual distribution of $0.489032 per share, with payment scheduled for Dec. 18, 2026. The fund set Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.39 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 27.62 (-8.1%), 50d 28.48 (-10.8%), 200d 28.84 (-12.0%); 50d below 200d
Momentum: RSI(14) 22.8 | MACD -0.563 vs signal -0.309 (histogram -0.255)
Returns: 1d -2.2% | 5d -10.8% | 1m -11.2% | 3m -12.8%
52-week range: 25.39 - 30.43 (now 0.0% of the way up)
Volatility: ATR(14) 0.46 (1.8% of price) | annualised 20d 24.5%
Volume: 0.08x the 20-day average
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
Three-year record: +7.3% a year | beta to the market 0.96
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
Ratings by weight: buy 30.6% | hold 25.3% | sell 44.1% (mean 3.43 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -1.9% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +6.7% (73.33M) over 7d | 1 month: +7.1% (76.68M) over 32d | 3 months: -0.3% (-3.93M) over 90d
Shares outstanding: 45.74M | fund size: 1.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Happens When Brazil, Mexico, and Canada Form a Group to Oppose Trump Influence](https://www.tradingview.com/news/baystreet:a2b418a58094b:0-what-happens-when-brazil-mexico-and-canada-form-a-group-to-oppose-trump-influence/)  
  <sub>TradingView, 1 hour ago</sub>  
  Bloomberg reported that Brazil (EWZ), Mexico (EWW), and Canada (EWC) are planning to form a group to discuss trade and organized crime issues.
- [iShares MSCI Canada ETF Sets $0.4515 Semiannual Distribution](https://www.tokenpost.com/news/investing/75855)  
  <sub>www.tokenpost.com, 22 hours ago</sub>  
  The fund set Dec. 15, 2026, as its record and ex-dividend date, with payment scheduled for Dec. 18. Its 30-day SEC yield was 1.35% as of Nov. 30.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.07 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 57.23 (-3.8%), 50d 59.04 (-6.7%), 200d 58.68 (-6.1%); 50d above 200d
Momentum: RSI(14) 31.7 | MACD -0.783 vs signal -0.563 (histogram -0.220)
Returns: 1d -1.0% | 5d -6.5% | 1m -7.1% | 3m -8.8%
52-week range: 52.81 - 62.64 (now 23.0% of the way up)
Volatility: ATR(14) 0.88 (1.6% of price) | annualised 20d 22.7%
Volume: 0.05x the 20-day average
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
Three-year record: +18.0% a year | beta to the market 0.71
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
Ratings by weight: buy 87.0% | hold 13.0% | sell 0.0% (mean 2.15 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.5% above the current prices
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
Share count change: 1 week: +3.8% (271.92M) over 7d | 1 month: +6.9% (478.12M) over 32d | 3 months: +19.0% (1.19B) over 90d
Shares outstanding: 134.76M | fund size: 7.42B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.70 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 50.43 (-5.4%), 50d 51.14 (-6.7%), 200d 51.23 (-6.9%); 50d below 200d
Momentum: RSI(14) 29.7 | MACD -0.646 vs signal -0.292 (histogram -0.355)
Returns: 1d -1.1% | 5d -8.3% | 1m -8.2% | 3m -7.5%
52-week range: 46.79 - 54.72 (now 11.5% of the way up)
Volatility: ATR(14) 0.79 (1.7% of price) | annualised 20d 24.3%
Volume: 0.06x the 20-day average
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
Three-year record: +11.5% a year | beta to the market 1.10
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.94 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.6% above the current prices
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
Share count change: 1 week: +5.0% (66.22M) over 7d | 1 month: +38.1% (381.50M) over 32d | 3 months: +97.1% (681.79M) over 90d
Shares outstanding: 29.01M | fund size: 1.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Germany's manufacturing PMI falls to six-month low in December (EWG)](https://seekingalpha.com/news/4683132-germany-manufacturing-pmi-falls-to-six-month-low-in-december)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  Germany's flash composite PMI fell to 53.1 in December, while the manufacturing new orders index signalled contraction for the first time in seven months.
- [European indexes retreat ahead of ECB policy decision (EUR:USD)](https://seekingalpha.com/news/4683134-european-stocks-retreat-ahead-of-ecb-policy-decision)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  European stocks: Stoxx 600 falls 1.96% to 634.9 as AI investment financing concerns spark a global sell-off; UK GDP misses forecasts.
- [France flash composite PMI falls to seven-month low in December (EWQ)](https://www.google.com/goto?url=CAESoQEBxCJF18UehHa3S0TmCLfj8QLFs24GOuw8eGwEEmvGeYTfawW2qnZ70WY7-qviLfvzqPPgLJyx7MkiK2MEWRjU_Be0Kydv2jjyXOhn4uFa8zZ39jXgdjL3Br7oqpuBsO3uOwyUJndWKK8-qU9s0bIakJjhtJwzOEdz-RQ-z0IFFOZGn37ratCeU-RBf3nDM5907dmimS1VvYI8gt6C74C9vg&gsessionid=5h2TZckOvgqDKPc5Cv-8cd3_s6ifw0p-VKTuLD9agj0l801vwUJMpQ)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  Flash France Composite PMI Output Index fell to 46.0 in December from 47.1 in November, marking a seven-month low.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.50 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 40.08 (-3.9%), 50d 41.13 (-6.4%), 200d 41.82 (-7.9%); 50d below 200d
Momentum: RSI(14) 30.1 | MACD -0.638 vs signal -0.471 (histogram -0.168)
Returns: 1d -0.9% | 5d -6.1% | 1m -9.0% | 3m -9.8%
52-week range: 38.08 - 44.59 (now 6.5% of the way up)
Volatility: ATR(14) 0.58 (1.5% of price) | annualised 20d 20.9%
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
Three-year record: +12.1% a year | beta to the market 0.90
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
Ratings by weight: buy 76.0% | hold 24.0% | sell 0.0% (mean 2.02 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 79.50M | fund size: 3.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Italy ETF declares semi-annual distribution of $0.8092](https://www.tradingview.com/news/seekingalpha:5bfb3fc74094b:0-ishares-msci-italy-etf-declares-semi-annual-distribution-of-0-8092/)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.22 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 55.08 (-5.2%), 50d 56.06 (-6.9%), 200d 58.15 (-10.2%); 50d below 200d
Momentum: RSI(14) 31.9 | MACD -0.828 vs signal -0.534 (histogram -0.294)
Returns: 1d -1.3% | 5d -7.9% | 1m -9.2% | 3m -14.6%
52-week range: 50.70 - 63.35 (now 12.0% of the way up)
Volatility: ATR(14) 0.91 (1.7% of price) | annualised 20d 24.0%
Volume: 0.04x the 20-day average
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
Three-year record: +20.8% a year | beta to the market 0.89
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
Ratings by weight: buy 91.6% | hold 8.4% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.1% above the current prices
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
Share count change: 1 week: +3.3% (31.52M) over 7d | 1 month: -6.7% (-71.63M) over 32d | 3 months: +2.7% (26.13M) over 90d
Shares outstanding: 19.14M | fund size: 999.44M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Does iShares MSCI Japan ETF (NYSEARCA:EWJ) Hold in Its Portfolio?](https://kalkine.com.au/news/mutual-funds-etfs/what-does-ishares-msci-japan-etf-nysearcaewj-hold-in-its-portfolio)  
  <sub>Kalkine, 7 minutes ago</sub>  
  What Does iShares MSCI Japan ETF (NYSEARCA:EWJ) Hold in Its Portfolio?
- [Japan’s trade gap widens as imports outpace exports (EWJ)](https://seekingalpha.com/news/4683107-japans-trade-gap-widens-as-imports-outpace-exports)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Japan's trade balance swung to a deficit of JPY 1216.6B in November 2026 from a surplus of JPY 261.2B a year earlier,
- [iShares MSCI Japan ETF declares semi-annual distribution of $0.3488](https://www.google.com/goto?url=CAESvgEBxCJF10AOPd2uSV5AjN3xmZn64m8LudO58k2Vq9quOcQM0vq7U_kDSSK01BSdvZAWbyVe1k8DUG7s_WXf9hyI05kdzZYqrQCIidl8SarGc91-D-f9i6LiDZR4uu_Y2I-pzmjCFRpDozCv9r9rgtROwTiUWWzHrZYuaJCH48v__mF4vXyHQso4DckndhEnhcbQt2eccs6qjDHsFwcmb3y-8iFmySY_I-6vHP0H25pEobrLoZP1DrmSQgKj50Dy&gsessionid=jLETT53KFG9vlAG1YFZhBAhLtBdAYwJE3G1K6gWNqoURZnSA3ZW7sQ)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [Asian indexes struggle as AI investment concerns rattle investors (EWJ)](https://www.google.com/goto?url=CAESowEBxCJF179IciUHzTgXKE21rfWKnsNr6sga8Kk_L7BG19IKDMTZZax8Mip0cLILX0ZVzVjX393NMTxSWfVXuM8g2ZodfCOHKlp2Lh3SMg7-Sg3Derx9zN2ZhHMgSIMuUZAo49dBjrOZUbXlF5sFSldqydMo0KuioGng4PY4My_SljLxH-9sOuNacmDagCrtYrHVTmXgVoOyxiqPc7DdwRRRLh2N&gsessionid=jLETT53KFG9vlAG1YFZhBAhLtBdAYwJE3G1K6gWNqoURZnSA3ZW7sQ)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian markets traded mostly lower on Wednesday, with South Korea outperforming regional peers. Sentiment remained cautious following overnight losses on...
- [iShares MSCI Japan ETF Declares $0.3488 Semiannual Distribution](https://www.google.com/goto?url=CAESagHEIkXXjYsRnsEJg1iNxdAaqOYBFWaU5QsPRSJIere8ZVTbpQb430gGit8HQuBFD4LwbqbsaDAfsRm9ZZRriwqQu4Fl4iON5lAKVZSoYXUNgliUBoIlHcEkFcx_3Id91Dpo_wXu73jOy8M&gsessionid=jLETT53KFG9vlAG1YFZhBAhLtBdAYwJE3G1K6gWNqoURZnSA3ZW7sQ)  
  <sub>www.tokenpost.com, 21 hours ago</sub>  
  EWJ set Dec. 15, 2026, as its record and ex-dividend date, with payment scheduled for Dec. 18, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.90 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 88.14 (-3.7%), 50d 91.52 (-7.2%), 200d 91.86 (-7.6%); 50d below 200d
Momentum: RSI(14) 34.5 | MACD -1.385 vs signal -1.067 (histogram -0.318)
Returns: 1d -0.1% | 5d -5.8% | 1m -5.5% | 3m -13.3%
52-week range: 79.74 - 99.32 (now 26.4% of the way up)
Volatility: ATR(14) 1.49 (1.8% of price) | annualised 20d 28.5%
Volume: 0.06x the 20-day average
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
Three-year record: +13.9% a year | beta to the market 0.88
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
Weighted price target: +24.1% above the current prices
Holdings read: 8306.T, 7203.T, 6758.T, 6501.T, 6098.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 5.7% of open interest (32,418 contracts)
Change on the week: -0.8% of open interest
Crowding: 8% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +3.7% (822.07M) over 7d | 1 month: +5.3% (1.16B) over 32d | 3 months: +15.6% (3.09B) over 90d
Shares outstanding: 270.09M | fund size: 22.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Which ETFs Give You ABB Without All Of Its Industrial Risk?](https://sg.finance.yahoo.com/news/etfs-abb-without-industrial-risk-131110655.html)  
  <sub>Yahoo Finance Singapore, 2 hours ago</sub>  
  You carry ABB's own business swings directly when you hold the stock by itself. Simply Wall St points out that long periods of weak demand in areas like car...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.11 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 62.76 (-4.2%), 50d 63.03 (-4.6%), 200d 61.92 (-2.9%); 50d above 200d
Momentum: RSI(14) 31.1 | MACD -0.691 vs signal -0.280 (histogram -0.411)
Returns: 1d -0.6% | 5d -5.1% | 1m -7.1% | 3m -0.4%
52-week range: 56.31 - 66.56 (now 37.1% of the way up)
Volatility: ATR(14) 0.76 (1.3% of price) | annualised 20d 17.2%
Volume: 0.14x the 20-day average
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
Three-year record: +11.1% a year | beta to the market 0.79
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
Ratings by weight: buy 65.9% | hold 34.1% | sell 0.0% (mean 2.44 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +6.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 28.62M | fund size: 1.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWN Breaks Below $61.97 Support](https://news.stocktradersdaily.com/news_release/38/Discipline_and_Rules-Based_Execution_in_EWN_Response_121626011002_1797401403.html)  
  <sub>Stock Traders Daily, 9 hours ago</sub>  
  EWN broke below long-term support at $61.97 on Nov 19; that level now acts as resistance. Bearish signals across all timeframes. Dec 15 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.04 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 60.48 (-2.4%), 50d 63.14 (-6.5%), 200d 64.99 (-9.2%); 50d below 200d
Momentum: RSI(14) 37.0 | MACD -1.124 vs signal -1.048 (histogram -0.076)
Returns: 1d +0.4% | 5d -3.9% | 1m -6.6% | 3m -11.5%
52-week range: 55.33 - 71.61 (now 22.8% of the way up)
Volatility: ATR(14) 1.01 (1.7% of price) | annualised 20d 28.2%
Volume: 0.03x the 20-day average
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
Three-year record: +12.9% a year | beta to the market 1.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.55 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +53.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 5.55M | fund size: 327.67M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Spain ETF declares semi-annual distribution of $0.7779](https://www.tradingview.com/news/seekingalpha:2f86990c0094b:0-ishares-msci-spain-etf-declares-semi-annual-distribution-of-0-7779/)  
  <sub>TradingView, 21 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [iShares MSCI Spain ETF Declares $0.7779 Semiannual Distribution](https://www.tokenpost.com/news/investing/75877)  
  <sub>www.tokenpost.com, 21 hours ago</sub>  
  The iShares MSCI Spain ETF (EWP) declared a semiannual distribution of $0.777859 per share, or $0.7779 rounded, giving investors a scheduled payment later...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.06 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 56.42 (-6.0%), 50d 57.48 (-7.7%), 200d 58.15 (-8.8%); 50d below 200d
Momentum: RSI(14) 27.9 | MACD -0.955 vs signal -0.573 (histogram -0.382)
Returns: 1d -1.5% | 5d -7.8% | 1m -10.3% | 3m -13.9%
52-week range: 51.63 - 63.23 (now 12.3% of the way up)
Volatility: ATR(14) 0.93 (1.7% of price) | annualised 20d 21.8%
Volume: 0.40x the 20-day average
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
Three-year record: +24.8% a year | beta to the market 0.80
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
Weighted price target: +18.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 37.35M | fund size: 1.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Is iShares MSCI Taiwan ETF (NYSEARCA:EWT) Positioned Across Taiwanese Stocks?](https://kalkine.com.au/news/mutual-funds-etfs/how-is-ishares-msci-taiwan-etf-nysearcaewt-positioned-across-taiwanese-stocks)  
  <sub>Kalkine, 10 minutes ago</sub>  
  How Is iShares MSCI Taiwan ETF (NYSEARCA:EWT) Positioned Across Taiwanese Stocks?
- [Taiwan stocks reverse early losses, TSMC shares rise on report of Stabilization Fund buying (TSM)](https://seekingalpha.com/news/4683119-taiwan-stocks-reverse-early-losses-tsmc-shares-rise-on-report-of-stabilization-fund-buying)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Taiwan's Taiex rebounds from a 3.5% loss to a 2.1% gain as traders cite possible stabilization-fund buying of Taiwan Semiconductor Manufacturing shares.
- [EEMA ETF's 17% Drop Largely Reflects a $15.60 Distribution](https://www.google.com/goto?url=CAESfwHEIkXX3MnVEAtVUbeGc0rtTi0yDXjltXyn95oFS7Z1vlYTmx92LBfggP5N_OmxQDWDIVsDGkY-2UiK1GWhBfQzKGi63JnqN51unatMkYwwl7EKEYTAweH-T1W2vfW3cME9bU5TVv8ycul-fg12u1_5kQiKiVoBviChX9ReA4M&gsessionid=PibUY0owN5FNsTmMO-xYvTWAGRyJ3CjtH3jEA8cXJZv7hUhBU3Romg)  
  <sub>EBC Financial Group, 13 hours ago</sub>  
  EEMA ETF fell 17% on its ex-distribution date. Discover how the $15.60 distribution explains most of the price decline and affects investor returns.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.92 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 85.00 (-13.0%), 50d 95.90 (-22.9%), 200d 96.12 (-23.1%); 50d below 200d
Momentum: RSI(14) 35.6 | MACD -5.003 vs signal -3.966 (histogram -1.037)
Returns: 1d +4.2% | 5d -15.9% | 1m -18.6% | 3m -33.2%
52-week range: 60.03 - 118.00 (now 24.0% of the way up)
Volatility: ATR(14) 4.66 (6.3% of price) | annualised 20d 102.9%
Volume: 0.13x the 20-day average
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
Three-year record: +25.1% a year | beta to the market 1.42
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
Weighted price target: +73.5% above the current prices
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
Share count change: 1 week: +6.7% (505.96M) over 7d | 1 month: -4.2% (-355.06M) over 32d | 3 months: -0.3% (-26.88M) over 90d
Shares outstanding: 108.47M | fund size: 8.02B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [UK flash composite PMI signals sharp slowdown in private sector growth in December (FXB)](https://seekingalpha.com/news/4683135-uk-flash-composite-pmi-signals-sharp-slowdown-in-private-sector-growth-in-december)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  UK flash composite PMI slips to 52.3 in November, a two-month low, as services falls to 52.0 while manufacturing output rises to a 27-month high of 54.2.
- [iShares MSCI United Kingdom ETF declares semi-annual distribution of $0.5313](https://www.tradingview.com/news/seekingalpha:5a543c126094b:0-ishares-msci-united-kingdom-etf-declares-semi-annual-distribution-of-0-5313/)  
  <sub>TradingView, 21 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [European indexes retreat ahead of ECB policy decision (EUR:USD)](https://www.google.com/goto?url=CAESlQEBxCJF1xSkcVBeKl079egJi_2EbY_anY_POtaB5dwgL9r_466PeCAduk0bROJq3bE-5_NHms1nA2TnRRc07Mi63vLOz0aXqBWEjUZ1RRb2OvNbadg56EUQH5_ISegOVTQwfffJRy43IEXNGEjrtrpIVOx5lMUHvw0HEtJl31ii0nmJoso65KuMgcqz-ZKxvv2vEXr20w&gsessionid=caR8uMUL1FA_nJr8yUSJCiK2-_AU1goQvn3qWDqv6VvmKwyVqu-rlg)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  European stocks: Stoxx 600 falls 1.96% to 634.9 as AI investment financing concerns spark a global sell-off; UK GDP misses forecasts.
- [Benign U.K. Inflation Data Suggests December Hike Will Be The Last](https://www.google.com/goto?url=CAESmAEBxCJF19jPiVhjk8qbUFNthnc3Qh23UP_AjbZ7zj0ZQBWQlhMW-uCP-61lxwh9z4JGWflYahPuHEcD1ksbzzYwKSaYBh-Zb3USGiyROqG_ZlAlZXyqlteLKFYY7Zc3u5gdMcuDkVGAXWjJFW0EjO1h8eLZUjivEp4xRFB2XiaXJTO-DeIDmJ6QjQ8geqIiVHLLM38AhpopkA&gsessionid=caR8uMUL1FA_nJr8yUSJCiK2-_AU1goQvn3qWDqv6VvmKwyVqu-rlg)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  There's still little evidence of second-round effects from the Iran war feeding through into UK inflation. We expect this month's rate hike to be the last.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.12 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 46.40 (-4.9%), 50d 47.05 (-6.2%), 200d 46.99 (-6.1%); 50d above 200d
Momentum: RSI(14) 30.6 | MACD -0.436 vs signal -0.160 (histogram -0.276)
Returns: 1d -1.3% | 5d -8.1% | 1m -7.3% | 3m -8.0%
52-week range: 42.73 - 49.39 (now 20.9% of the way up)
Volatility: ATR(14) 0.67 (1.5% of price) | annualised 20d 21.1%
Volume: 0.18x the 20-day average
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
Three-year record: +15.5% a year | beta to the market 0.68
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.1% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +3.9% (129.05M) over 7d | 1 month: +0.4% (12.77M) over 32d | 3 months: -0.4% (-15.19M) over 90d
Shares outstanding: 78.59M | fund size: 3.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Happens When Brazil, Mexico, and Canada Form a Group to Oppose Trump Influence](https://www.tradingview.com/news/baystreet:a2b418a58094b:0-what-happens-when-brazil-mexico-and-canada-form-a-group-to-oppose-trump-influence/)  
  <sub>TradingView, 1 hour ago</sub>  
  Bloomberg reported that Brazil (EWZ), Mexico (EWW), and Canada (EWC) are planning to form a group to discuss trade and organized crime issues.
- [iShares MSCI Mexico ETF declares semi-annual distribution of $1.1509](https://www.tradingview.com/news/seekingalpha:343e9e86d094b:0-ishares-msci-mexico-etf-declares-semi-annual-distribution-of-1-1509/)  
  <sub>TradingView, 21 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [iShares MSCI Mexico ETF Sets $1.1509 Semiannual Distribution](https://www.google.com/goto?url=CAESaQHEIkXXkOAU2eA-a0UMALrcdaDThKRvXA4OGZCLEgGMCvJ5Sr0vSKOuEvXrBtcYWGsc6eXMYJMOGMuFBXdLfrvAtdSj0cdSKeEQ4tcPYolK53EhBB_2sDP1dUdSjJwuUJONUdFASx8PdA&gsessionid=k6-uc9AaVh1TrhL_HMrsJkcDfMHwH_C4u9hZB4TpHXH5QbsW6Og9Pw)  
  <sub>www.tokenpost.com, 21 hours ago</sub>  
  The iShares MSCI Mexico ETF (EWW) declared a semiannual distribution of $1.150892 per share, rounded to $1.1509, with payment scheduled for Dec. 18, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 67.05 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 71.92 (-6.8%), 50d 73.85 (-9.2%), 200d 75.42 (-11.1%); 50d below 200d
Momentum: RSI(14) 25.9 | MACD -1.604 vs signal -1.033 (histogram -0.571)
Returns: 1d -1.3% | 5d -7.8% | 1m -12.3% | 3m -9.7%
52-week range: 67.05 - 81.23 (now 0.0% of the way up)
Volatility: ATR(14) 1.43 (2.1% of price) | annualised 20d 24.8%
Volume: 0.08x the 20-day average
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
Three-year record: +4.5% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.12 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 18.90M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Korea ETF trades at $119.78, down 14.12% intraday](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fen.cryptonomist.ch%2f2026%2f12%2f15%2fewy-ishares-msci-south-korea-etf-trading-11978%2f&c=12825870469097964864&mkt=en-us)  
  <sub>The Cryptonomist, 31h ago</sub>  
  The iShares MSCI South Korea ETF has a bearish daily setup, with price below its major exponential averages and lower Bollinger ...
- [South Korea's KOSPI Reclaims 5,000 Level Despite 9th Straight Day of Foreign Selling; End of SK Hynix Buyback Looms as Key Variable](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f83133f2c-65e7-4309-8989-9089cc286da4&c=9778340773992993990&mkt=en-us)  
  <sub>finance.biggo, 12h ago</sub>  
  South Korea's KOSPI plunged more than 2.5% early on Dec. 16, falling into the 4,800s before paring losses by late morning and climbing back ...
- [South Korea's KOSPI Wavers Near 5,000 as Money Rotates to KOSDAQ and Small Caps; Foreign Selling Pressure Eases](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f64435bbc-a1dc-4ecf-9552-b3952e11a5d8&c=16514043700165856011&mkt=en-us)  
  <sub>finance.biggo, 17h ago</sub>  
  From December 1 to 15, South Korea's KOSDAQ rose 0.54% while the KOSPI fell 4.04%, a clear show of relative strength. KOSDAQ average daily ...
- [Samsung, SK hynix Slide Over 2% in Premarket as KOSPI Tests 5,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fen.sedaily.com%2fmarket%2f2026%2f12%2f16%2fsamsung-sk-hynix-slide-over-2-percent-in-premarket-as-kospi&c=11302627938679526163&mkt=en-us)  
  <sub>en.sedaily, 14h ago</sub>  
  According to Nextrade, as of 8:04 a.m. on Dec. 16, Samsung Electronics traded at 169,600 won in the premarket, down 1.22% from the previous session and below the 170,000-won mark, while SK hynix fell ...
- [KOSPI Reclaims 5,000 Mark as Chip Stocks Rebound ... Up 1% [fn Afternoon Market]](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fen.fnnews.com%2fnews%2f202612161418409362&c=11543284036685660695&mkt=en-us)  
  <sub>en.fnnews.com, 8h ago</sub>  
  An electronic board displays the KOSPI in Hana Bank’s dealing room in Seoul’s Jung district on Dec. 16, as the index opened at 4,883.31, down 126.73 points (2.53%) from the previous trading day.
- [Foreigners Dump 228 Trillion Won This Year Alone... Will Selling Stop Once the '3 Trillion Won ETF Distribution' Is Over?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fen.fnnews.com%2fnews%2f202612161005499814&c=8705352361068103702&mkt=en-us)  
  <sub>en.fnnews.com, 13h ago</sub>  
  Photo: Yonhap News Agency [Financial News] South Korean stocks remained volatile on Dec. 16 as foreign investors continued selling KOSPI shares. Weakness in U.S. technology stocks and concerns about f ...
- [Foreign Investors Dump 10.5 Trillion Won in 8 Sessions, Leaving KOSPI Starved for Buyers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fen.sedaily.com%2feconomy%2f2026%2f12%2f16%2fforeign-investors-dump-105-trillion-won-in-8-sessions&c=3590805813701917596&mkt=en-us)  
  <sub>en.sedaily, 13h ago</sub>  
  Foreign investors net sold 10.54 trillion won over eight sessions as the KOSPI fell 2.36% to 5,010.04 and the yield curve inverted further.
- [Kospi breaks below 4,900 as Fed tightening fears mount; SK hynix tumbles over 4%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fbiz.heraldcorp.com%2farticle%2f10970832&c=7873255463495297113&mkt=en-us)  
  <sub>Herald Business, 13h ago</sub>  
  The Kospi fell below the 4,900 mark Wednesday, dropping 143.46 points, or 2.86 percent, to 4,866.58, as fears of additional US Federal Reserve rate hikes and we ...
- [Asian indexes struggle as AI investment concerns rattle investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a625238b42c5b3aed4636764e085&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683106-asian-indexes-struggle-as-ai-investment-concerns-rattle-investors&c=12466844185493174803&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  Asian markets traded mostly lower on Wednesday, with South Korea outperforming regional peers. Sentiment remained cautious following overnight losses on Wall Street ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 120.14 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 138.86 (-13.5%), 50d 147.85 (-18.7%), 200d 164.60 (-27.0%); 50d below 200d
Momentum: RSI(14) 35.0 | MACD -4.378 vs signal -2.626 (histogram -1.751)
Returns: 1d +0.7% | 5d -20.4% | 1m -12.0% | 3m -34.1%
52-week range: 88.58 - 219.20 (now 24.2% of the way up)
Volatility: ATR(14) 7.20 (6.0% of price) | annualised 20d 86.8%
Volume: 0.25x the 20-day average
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
Three-year record: +32.4% a year | beta to the market 2.70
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
Share count change: 1 week: +3.1% (548.88M) over 7d | 1 month: -1.3% (-229.95M) over 32d | 3 months: -2.6% (-492.68M) over 90d
Shares outstanding: 151.16M | fund size: 18.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Much Does iShares MSCI Brazil ETF (NYSEARCA:EWZ) Cost, and What Does It Hold?](https://kalkine.com.au/news/mutual-funds-etfs/how-much-does-ishares-msci-brazil-etf-nysearcaewz-cost-and-what-does-it-hold)  
  <sub>Kalkine, 9 minutes ago</sub>  
  How Much Does iShares MSCI Brazil ETF (NYSEARCA:EWZ) Cost, and What Does It Hold?
- [iShares MSCI Brazil ETF declares semi-annual distribution of $0.9690](https://www.tradingview.com/news/seekingalpha:7fe375dcb094b:0-ishares-msci-brazil-etf-declares-semi-annual-distribution-of-0-9690/)  
  <sub>TradingView, 21 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [What Happens When Brazil, Mexico, and Canada Form a Group to Oppose Trump Influence](https://www.google.com/goto?url=CAESyQEBxCJF1_sUrvA-r5C2VrQ28yuOQehxWIdj_LFIzgIHwGDP7u7oMBqxh9dWAD4Uc0J9A9BV9zr6ffpkdZTMlInm1lj8tqkrrYIcmIdKXSHDSz3Y_lKsBs04aZEaFlZ-ClWp5fasfDEfrREbvhUx75FiezSCOcBahPDq8CFy1hEu5OOIfY7GOS3rzjfeUGdf2mFH7qjIXYoBxBgeZbq95a4fkeqmDcuoUPuQFlEgSmTWc1SnBoqnE7uow_D7Wk1LdDrDzu29YlMa1KI&gsessionid=U39KF8cpXckLvrx6ljkVTyT971K3h1tOPE79bEFp18RFNxR5CwMfUA)  
  <sub>TradingView, 1 hour ago</sub>  
  Bloomberg reported that Brazil (EWZ), Mexico (EWW), and Canada (EWC) are planning to form a group to discuss trade and organized crime issues.
- [How Is iShares Core MSCI International Developed Markets ETF (NYSEARCA:IDEV) Positioned Across Developed Market Stocks Outside the US?](https://www.google.com/goto?url=CAES7AEBxCJF18J7F1jyNlg-BkYt-EziFBhWBgAvI1HdyrkBdk-yNfgMyais4p6fK3-ce4Eb6ZEewFpokGdY_0yj1Ibxov9DQJwfg2GpYWK27LAsy4KMF67imLBjJSPOfDjyqiTYrNeBlhXcO33BO3VG9oEfQzM8gGwL-1fANKc9P31p57vIOrnU_D-6hNj2c62Fa7x7S73HULZGAKAne5hhndWZ4qvJGx16hA8xP4-YMxBiAf0qTg5mkSicuKoHz1w9DVr5yqOmII68mCfECb9DVtcnQAr9qxXBaVlUzphuIZHCQXHbxtASTflmqpAhFg&gsessionid=U39KF8cpXckLvrx6ljkVTyT971K3h1tOPE79bEFp18RFNxR5CwMfUA)  
  <sub>Kalkine, 1 hour ago</sub>  
  How Is iShares Core MSCI International Developed Markets ETF (NYSEARCA:IDEV) Positioned Across Developed Market Stocks Outside the US?
- [What Does iShares International Select Dividend ETF (CBOE:IDV) Hold in Its Portfolio?](https://www.google.com/goto?url=CAESugEBxCJF1xrwEcwOLhRUO9izhh28e5tOfg9uCSUv524d9LIKbH0MKOOkd55AKg0kMoiv8YJ25n0UreyfyhIQ_TXbw2Zg3qN1v6HEJnZjeJ_ZI_SxZRR6jder3JYykKlni8giCsiugpK1uwnsq72zN3jzmgYRlHbGT6RVSNy2opjH3MYg3iod6qpM_e4r1BvrD1c1Pjtf7-9dnWiXnoTgB_V107xTFwgphoG4cEK2fQjmBOcPIHnHlefW73k&gsessionid=U39KF8cpXckLvrx6ljkVTyT971K3h1tOPE79bEFp18RFNxR5CwMfUA)  
  <sub>Kalkine, 1 hour ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Is iShares MSCI Eurozone ETF (CBOE:EZU) Positioned Across Eurozone Stocks?](https://www.google.com/goto?url=CAESswEBxCJF12_luvfZ4Ds0mZEP408esS0XlAiJI0Zmn5OuGxZHlvcw7Sm0hGvhsC-2geVAoniaJa8czvJf93BAlkGl7bohjsd46kdrFxwt908j4SnSM8amAawfQ-ZMjjmfmvSdP_elpSgp45RPhGCNOYC2tVUB6JL2UJbKrroBtkTkfD_s2O6ODIC33Ni9SHQKbGdAimjzH8ikdIDc7fiFDYZLC4QXAsUxt4GMUqKMqBL0pvFAfw&gsessionid=U39KF8cpXckLvrx6ljkVTyT971K3h1tOPE79bEFp18RFNxR5CwMfUA)  
  <sub>Kalkine, 1 hour ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [iShares MSCI Brazil ETF Declares $0.9690 Semiannual Distribution](https://www.google.com/goto?url=CAESaQHEIkXXOnEJ9HPpJ36bKe7Ra8S3aJ2rCrVKEOOjD8xz7m6tRVO1u0H41tSEGBZiQSqG_M1nr6F0A6qb89Abt4Su4ZGr_07c0h4j_oMB8fUnSZjX21wmnQVBtJNh2KGQduSPhOClGL7nVg&gsessionid=U39KF8cpXckLvrx6ljkVTyT971K3h1tOPE79bEFp18RFNxR5CwMfUA)  
  <sub>www.tokenpost.com, 21 hours ago</sub>  
  The iShares MSCI Brazil ETF (EWZ) declared a semiannual distribution of $0.968988 per share, or $0.9690 rounded, with payment scheduled for Dec. 18.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.61 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 30.55 (-6.3%), 50d 34.29 (-16.5%), 200d 36.17 (-20.9%); 50d below 200d
Momentum: RSI(14) 32.8 | MACD -1.085 vs signal -1.026 (histogram -0.059)
Returns: 1d -0.3% | 5d -8.2% | 1m -7.5% | 3m -24.2%
52-week range: 28.54 - 43.54 (now 0.5% of the way up)
Volatility: ATR(14) 0.91 (3.2% of price) | annualised 20d 48.3%
Volume: 0.07x the 20-day average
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
Three-year record: +0.5% a year | beta to the market 0.76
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.87 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +38.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 5.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Africa ETF (EZA.SN) Seasonal returns chart](https://uk.finance.yahoo.com/quote/EZA.SN/seasonality/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  iShares MSCI South Africa ETF (EZA.SN) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.00 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 59.92 (-3.2%), 50d 62.68 (-7.5%), 200d 66.28 (-12.5%); 50d below 200d
Momentum: RSI(14) 37.9 | MACD -1.020 vs signal -0.894 (histogram -0.126)
Returns: 1d -1.4% | 5d -7.7% | 1m -8.0% | 3m -15.6%
52-week range: 56.26 - 81.60 (now 6.9% of the way up)
Volatility: ATR(14) 1.47 (2.5% of price) | annualised 20d 40.7%
Volume: 0.11x the 20-day average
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
Three-year record: +18.3% a year | beta to the market 1.15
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.01 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 458.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Global X Silver Miners UCITS ETF USD Acc (SILV.L) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/SILV.L/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest Global X Silver Miners UCITS ETF USD Acc (SILV.L) stock quote, history, news and other vital information to help you with your stock trading...
- [Gold snaps three-session losing streak as investors go bargain hunting (GLD:NYSEARCA)](https://seekingalpha.com/news/4683079-gold-snaps-three-session-losing-streak-as-investors-go-bargain-hunting?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold futures gained after three straight daily declines, supported by bargain hunting and a weaker dollar despite the release of hotter-than-expected US...
- [Choosing the right gold ETF: cost, liquidity, and structure compared](https://www.google.com/goto?url=CAESugEBxCJF1_EYP6n0IXa1Yv58rx5uqYCPCRmN7IytCwsN07xUwEK7kcQHx4K1CSZI0edvpnXGufC5fZ4kw-Z8WRV8c4EJ9hZV2Q9FwX7ONhoAlgSMgHY9ANg7SJK31qLd7EwJxoJu9BNyDnls7MWuyty568rgpr_tEpZRJVM6bjgtrT3ukNoyOyYFQxaAch6IL6eomWQIXYJbC-hcRd53G0Z-SkxztZt4ACcXHc8cUNYZVixHmRJpmSheUc0&gsessionid=r8LuD-H6Pv0E4WUshJxl0zvjAO-r4MNATBM1m2dCs_LB0n2PTAOFAw)  
  <sub>Investing.com, 18 hours ago</sub>  
  Investing.com -- The physical gold ETFs below track the same metal, so their returns are nearly identical. Over the past year they are down about 15%.
- [Global X Gold Explorers ETF (GOEX) Stock Price | Quotes & News](https://www.google.com/goto?url=CAES_AEBxCJF1xjpBXhEDvxuyw-O3w4DYMrr40scsGhjh5dihjbEKn-tJw4Oos8Kp6GBN7EWIkfK6mx31QlkUBndwGA0YWeBheK9BBMney9cVYMfdzmVkLN4dPAahoLkjn8-d8ZdSD7ZUKhftf2dAGlkzRjh-X_YRvbFLLc0rGRoDqvz3lkMyRGSURMFDEpDQDgr4xooxAzL0Ur0xAVmNdYTAXmJjs9E9Sswj5Vfd_5mIBTr_8jSoR0lquWhzjm16JPKfkYZ4Nge6g0lrzdrVavfdL4UN-XebjLdmsrMtbnC_0FfFNY516evp49v4zhQLG0rEUTaYZyiop8pii86kCI&gsessionid=r8LuD-H6Pv0E4WUshJxl0zvjAO-r4MNATBM1m2dCs_LB0n2PTAOFAw)  
  <sub>Moomoo, 21 hours ago</sub>  
  Track the latest Global X Gold Explorers ETF (GOEX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Form 4 VanEck Gold Miners ETF For: 16 December By Investing.com](https://www.google.com/goto?url=CAESpQEBxCJF1-8BYg_Fiddx7ZP4Tw7SGkialIFpGYlecQC5b20Sosg6OketDaE-tX4bnL98rFYttd8wXLvLMJvLqsFTCrKZ7kWNdSeyefWYZKAaj9KqWvf-m7BghPLOvKw5vUG8A87zo-_dMERwDL-Rdzy2x1mt16xZml8Qv2j7ALgH3ho1d2Rb6OoZ7WyLRtfOvnAwm2QTutpZhYHBf2yqRH4h02J-eoc&gsessionid=r8LuD-H6Pv0E4WUshJxl0zvjAO-r4MNATBM1m2dCs_LB0n2PTAOFAw)  
  <sub>Investing.com India, 5 hours ago</sub>  
  The information in this preliminary pricing supplement is not complete and may be changed. We may not sell these Securities until the pricing supplement,...
- [GDX ASX News: ASX Listed VanEck Gold Miners ETF (ASX:GDX) Brings Portfolio Composition Into View](https://www.google.com/goto?url=CAESwAEBxCJF13JK60eaX1lA7EKUVudDaqIZw1pnn-mjJ3g8A9cTIfEI9Zr7mXvA_9ZRuBFm5RIpZwfWUEBaXtWIdmjvM_L6T6uvZWGPcmKuHgrO7OMg3Cuo65eNX8PznB6uagtmbbgZDYzL7gilffaywM5V-lpMxouXzph74xTLm62iegtL1aalGDAf5X36lQSOEU2YszTCrY-ZB2AuQR-cudXqcOKnmRu_f-EDI3Wq4mobMCt3hADDD34LKn235hdyMnM&gsessionid=r8LuD-H6Pv0E4WUshJxl0zvjAO-r4MNATBM1m2dCs_LB0n2PTAOFAw)  
  <sub>Kalkine Media, 11 hours ago</sub>  
  VanEck Gold Miners ETF (ASX:GDX) is in focus through the present gold-miner backdrop across global markets.
- [YieldMax® ETFs Announces Weekly Distributions for Group 2 ETFs](https://www.google.com/goto?url=CAESwQEBxCJF1xDGC0QcnaMjvVoFDx1qoNzI5BqEEIHQORJ6xJjPFyITQ3Z2zl-u-f-vcwNIeJhYWdWijD_ZEhkwBnyvSmUs7br34PpvwMz-HkmAjQQZcwnPSDEbQmN7TjwkrfYOubKdJvuL1RrUIdqOJTB-piwzmPSu3P6QTcyjiZFCfcVRVeIwixpxoThVMD7q_IHEnYZ8ekQWVz2F4_9ykEntdvLLuFyrv7ZwM97GRUaaFaukvWQabFV5peBF5PWw2XuK&gsessionid=r8LuD-H6Pv0E4WUshJxl0zvjAO-r4MNATBM1m2dCs_LB0n2PTAOFAw)  
  <sub>GlobeNewswire, 3 hours ago</sub>  
  CHICAGO and MILWAUKEE and NEW YORK, Dec. 16, 2026 (GLOBE NEWSWIRE) -- YieldMax® ETFs today announced distributions for the YieldMax® Group 2 weekly pay ETFs...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.69 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 77.22 (-3.3%), 50d 81.35 (-8.2%), 200d 86.67 (-13.8%); 50d below 200d
Momentum: RSI(14) 41.7 | MACD -1.055 vs signal -0.894 (histogram -0.161)
Returns: 1d -2.3% | 5d -11.4% | 1m -5.4% | 3m -22.1%
52-week range: 68.40 - 115.84 (now 13.3% of the way up)
Volatility: ATR(14) 3.22 (4.3% of price) | annualised 20d 60.6%
Volume: 0.10x the 20-day average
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
Three-year record: +35.9% a year | beta to the market 0.94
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
Weighted price target: +29.0% above the current prices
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
Share count change: 1 week: +8.3% (1.85B) over 7d | 1 month: +11.1% (2.42B) over 32d | 3 months: -0.0% (-8.69M) over 90d
Shares outstanding: 323.16M | fund size: 24.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IGV/)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  iShares Expanded Tech-Software Sector ETF (IGV) · -5.89% · -4.54% · 4.23% · -9.71% · -10.53% · 23.29% · 851.72%. Key Events.
- [Sell Cybersecurity Before The Market Does It For You (NASDAQ:CIBR)](https://seekingalpha.com/article/4978263-sell-cybersecurity-before-the-market-does-it-for-you)  
  <sub>Seeking Alpha, 50 minutes ago</sub>  
  The bear case on cybersecurity: valuations have surged as growth slows; selling costs pressure GAAP profits and acquisitions dilute shareholders.
- [Median Cyber Stock Up 74% in 2026; Software ETF IGV Down 9%](https://www.google.com/goto?url=CAESjwEBxCJF1zZgZxQ9KiAuOE4VQeSU2qUvPmoGWliSekNuF875nxykpNmbAQV6hLrGm2TkGwMNXP3GiC4v8sTFOWKQRM6i1BqB7Bj53gNzv3XtfBt-nrAmDoUK_836_QFWZ3zSy6k0uOJbmHYCLaAKS02EYsfMdvHyvD_tEwnbWHOmEXcDZ5Q357PHwNQvGZUpog&gsessionid=Lz9iKlIAoC6jvrsuSO7I1ulCzZZDdS075q3rumTbIAiEnjOdt9Kvpg)  
  <sub>FourWeekMBA, 17 hours ago</sub>
- [Oracle Stock Is Back in Focus: 4 ETFs Offer Exposure, But There's a Problem - Oracle (NYSE:ORCL)](https://www.google.com/goto?url=CAESzQEBxCJF19vetXAdXpAnyXUbMyYEhhy2p4lnkkdhSiMn81y9cdmbz_LyNk1eZMaDdV6penjtZgU1hzjHVCzjCKSwXfINwupLOiR7lyT_SZZCakMPivlJCw32zvka2yA85XuuczVSVTNidk5c0fISM4ZZH1rR5mOQvrSWO3Pb-79QRAduarOR6eutGOgj99wuGXsrpm8PjhPuZs81YLHz06bpGB0EoyTOQxcfeBaJUTt45e2XD_DmOL8xe2EA4x_PtULyTHDhQDD9O_SQlbT1&gsessionid=Lz9iKlIAoC6jvrsuSO7I1ulCzZZDdS075q3rumTbIAiEnjOdt9Kvpg)  
  <sub>Benzinga, 20 hours ago</sub>  
  Oracle stock's AI comeback puts four ETFs with 6%+ ORCL exposure in focus. But do their risks outweigh the opportunity?
- [Tom Lee Says Wall Street Is ‘Over-Correcting’ On Fed Rate Hike Fears — He Is Still ‘Buying The AI Dip’](https://www.google.com/goto?url=CAES2QEBxCJF19XxiqseGKYKImsU7mDYjj7K1PJhF3yL1dPek_5h3e8lMRQsQlhDXlWwA99ksq9zE7qQBNNTgyHQmxM4z8NmIyrUKnBNj8Gd2uOpDZLrqoGcbnk_7Zi4GtpRejIoVVDM5_gs9JKSI0XiaAC6o2H6bt8ZZeAlv567Tss8UINhlUb5LeCaTxNhya9xT3gg0dNt3lfWJCDEzYMK7SX04CrYn7KimnJaHz4jU8qgcNUFZmFoytc54zbQLf6Eh-3mmZj43O7rEw4gNOdwGAjNrWOPLu3aju9K&gsessionid=Lz9iKlIAoC6jvrsuSO7I1ulCzZZDdS075q3rumTbIAiEnjOdt9Kvpg)  
  <sub>TradingView, 6 hours ago</sub>  
  Fundstrat Head of Research Tom Lee is still buying the dip in AI stocks, saying that Wall Street has overreacted to the Federal Reserve's two interest rate...
- [iShares Expanded Tech-Software Sector ETF Tokenized bStocks](https://www.google.com/goto?url=CAESlQEBxCJF101a6qy5SXoc7WonsGsjjqrJsBn_1CcWz22F4O-3CkFWiR6bFuYkbuOvbipF3ek1F28atJFz3j7Rx88-QrmYiHjKshTToOAZloI9W7U09vWw87NIj6eF3Rw7ktDF3ks0qKhrhFdWPVgP_eKOep7Sn09ueNkWgy_ZlpWesVwbCgK3ADLAnvLPofbV1iFT-d4ybw&gsessionid=Lz9iKlIAoC6jvrsuSO7I1ulCzZZDdS075q3rumTbIAiEnjOdt9Kvpg)  
  <sub>CryptoSlate, 23 hours ago</sub>  
  iShares Expanded Tech-Software Sector ETF Tokenized bStocks price is $96.52 on Dec 15, 2026. Market cap $367.38K; 24h volume $84.22K.
- [OpenAI’s Skydive May Start Another SaaSpocalypse (NYSEARCA:DIA)](https://www.google.com/goto?url=CAESkwEBxCJF1zykMHW4HBD3_DLLzr2iZPqPgYw4AXUpmpvWJy71F-Qj36WOnFzO0CicnuoisUh_grZ0ob1W0x0YUa1hp2BSS2mXYitWQoqwqLHBGXVSc1FLy5UDcJy7pMsYuWz91LPCejsAENr5p7p9Xs7cKQnzB433gW_WP0uzPQXe2fBsQQofaK5yZIcuFyiSsGumxQ8&gsessionid=Lz9iKlIAoC6jvrsuSO7I1ulCzZZDdS075q3rumTbIAiEnjOdt9Kvpg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  OpenAI's Skydive poses a potentially deep, sustained threat to SaaS: agents using human licenses could compress seats and bypass API-based monetization.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 97.27 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 97.87 (-0.6%), 50d 102.58 (-5.2%), 200d 95.83 (+1.5%); 50d above 200d
Momentum: RSI(14) 45.0 | MACD -1.081 vs signal -1.086 (histogram 0.005)
Returns: 1d +0.7% | 5d -3.9% | 1m -1.7% | 3m -8.0%
52-week range: 74.67 - 112.67 (now 59.5% of the way up)
Volatility: ATR(14) 3.03 (3.1% of price) | annualised 20d 34.7%
Volume: 0.08x the 20-day average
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
Three-year record: +6.5% a year | beta to the market 1.15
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
Weighted price target: +29.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [What Do the Latest Portfolio Figures Show for iShares MSCI India ETF (CBOE:INDA)?](https://kalkine.com.au/news/mutual-funds-etfs/what-do-the-latest-portfolio-figures-show-for-ishares-msci-india-etf-cboeinda)  
  <sub>Kalkine, 60 minutes ago</sub>  
  What Do the Latest Portfolio Figures Show for iShares MSCI India ETF (CBOE:INDA)?
- [How Does iShares Morningstar Mid-Cap Growth ETF (NYSEARCA:IMCG) Build Its Exposure to US Mid-Cap Growth Stocks?](https://kalkine.com.au/news/mutual-funds-etfs/how-does-ishares-morningstar-mid-cap-growth-etf-nysearcaimcg-build-its-exposure-to-us-mid-cap-growth-stocks)  
  <sub>Kalkine, 7 minutes ago</sub>  
  How Does iShares Morningstar Mid-Cap Growth ETF (NYSEARCA:IMCG) Build Its Exposure to US Mid-Cap Growth Stocks?
- [How Is iShares Morningstar Mid-Cap Value ETF (NASDAQ:IMCV) Positioned Across US Mid-Cap Value Stocks?](https://www.google.com/goto?url=CAESywEBxCJF1_Iiayng20ziaMqBX-PBUH-3yqE0mKrhtarh_QwlpoU3tvdfBNZiU_FAaMigPYg7Yc5Cu9vN-xfOpkfOCD9sYLVFgHSYb7LLN4We6aUwrjtpQVTsJoGzMyX84zq4HGvdOX6BRtp3nxc6dRwjVas4P1LEd5fie-Oin74G7egtBJe4etSEPopj0xO_sjTEg9YEjKeatN9GXgHNafO_hHIhEelDnlp0cclKlsU9v3uRkWPXka6N6UpqVb9vClk9GUP8E0ttVST6oA&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 6 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [INDA Jan 2029 48.000 put (INDA290119P00048000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXmw6ImPGUjRfnKhzzzw1pA1UkS1iyw3Qla8RIPacrqHuo5UzYu627fEvEER1c_asKGqngLFCQtjg3SJiJkQcqn307_7A8_o7OtGH4_XTev0w9QICGJZ_mPwlli8ea2wd02F1kvJIktj5tKSYZcokCI2ZLfw&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Interactive Chart for INDA Jan 2029 48.000 put (INDA290119P00048000), analyze all the data with a huge range of indicators.
- [What Does iShares S&P Small-Cap 600 Growth ETF (NASDAQ:IJT) Hold as Its December Distribution Is Paid?](https://www.google.com/goto?url=CAESywEBxCJF1yUMpWiagUNB8SsHRUOQM8ZUtc0wewTXFbDlQ9OY052escv7PFXZiZV9sRynBArK3N1hsHMvlpO9T0z07sNRnM5TH9cKfQkKwGIx4eqXl0KlQN0SM9VZbQQkDP3id1AduVxv_Or_Tvy63pjXLBktlo7pW9-fjk22No_ZsOp1KacwAcGWg4o4kqx5Zq_29L2HatpH5neTjEfI4iBZCha-zLfnTx_XTtfTgNJe061zGxJC57uf2kd8I2QzLrtWciTTeg3yBRv1jw&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 7 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Is iShares Morningstar Small-Cap Growth ETF (NYSEARCA:ISCG) Positioned Across US Small-Cap Growth Stocks?](https://www.google.com/goto?url=CAES0wEBxCJF15lcWzIGYGLKhr-1j2eaX5t4cS_qcykxUwHvudZL2kGlqMdi3UVd5QsaVcI1KmJlxdoLUZjsxuTfbKZS3QEWQD0ZLiUaJ7dzL7hme1XIdt6HrnE4rU65H5nRWmIzR3c6O18u4ny6Y9yEzPmMi8hagzYN0RouWNfbzLYUw8kEF_QO60BKvZBlyxySIFoHlgc5A1qlaZKEysF2sJdVNnWEgFx53mX_1xfsjMYP4fFCuNWGXMU44FRum_DEGhLCiMUFMc85Gjd3uv_zuu9hzUnT&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 60 minutes ago</sub>  
  How Is iShares Morningstar Small-Cap Growth ETF (NYSEARCA:ISCG) Positioned Across US Small-Cap Growth Stocks?
- [What Does iShares ESG Aware MSCI EM ETF (NASDAQ:ESGE) Hold in Its Portfolio?](https://www.google.com/goto?url=CAESsQEBxCJF14CDZ-4fZe_AZc4IMoUrVzXoFIIBQEeVl1sGeV4NRJEKem_rUg3gReDHW_D563IZITMpi0gtywKRod5IUSwYVvV-Z0OrGGem8lTVlyrTI4l-JrwFy0nSf1ehUeY5rq4738i8ckkK2McZaL0onSyTf4qQPB4nC1d5eGU8eKKg3tFVuB6Kpg_WMLPsxniQyqG_yuvoC5Ip0KQX5jYDoqQKEzceTVsWP_8GBrGyiHE&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 9 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Does iShares Core S&P Total U.S. Stock Market ETF (NYSEARCA:ITOT) Hold as Its December Distribution Is Paid?](https://www.google.com/goto?url=CAES1AEBxCJF1wqnofC8bG2SyEcOsZ1NylCGbtknJafJ_aK39V9uLycQ22DbK-B6CZxLPCWGyGeeXOS8FMF1spOc9zFJ2dAKofeuJ_wUVyCwPPJBwdK-QhAIkDwNY0LwCL9EmDnseukQQHa03qSRUP7-zV-gNkAWrdezZNcfvH8S3Kwg1YEllInGvGflWWAqkrch8DS2pKTkChv-lv7dwxQJZZ6s8m1fd1rFA-0O-y2EzkntSO59Td7GSCtv3SS07mimpvN29XoIllYwPm4RsMLSTepUj9_Jeg&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 60 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Is iShares MSCI Taiwan ETF (NYSEARCA:EWT) Positioned Across Taiwanese Stocks?](https://www.google.com/goto?url=CAEStgEBxCJF11wGTp9P7jBcxZh50UBQotRepOfOUWZPjcXJweoymM4B3qz0TSKHFJhqozXi_5usKq8t2uBi4az6LWwpumkBZ6wGmnqEDP7tu7KNyyNOe-YKsOMyHO7ckCku5L80cKFqEw3eqmPrgeTics7XM2k7d-tFvRFctzq6X_EQ6U-8Zu11FoEh8opFqms_UfULdUWra_eJURUiLaBzR91wRDR4zsHnf77HZ-EJr9tcX2ksfNQo1Q&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 9 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Does the December 2026 Data Show for iShares Morningstar Value ETF (NYSEARCA:ILCV)?](https://www.google.com/goto?url=CAESvgEBxCJF1ywS9Cc15Cr0Vy5WHVPHwN-1NcThxdwMYGHRN2RhHZjzQsKAwdDPtQ6pyRLOrsN-c1mcVcxPpy9khWBA7ZcP674aPwm1y8hkrJ96i2-haVJJhiwNjDk8QAhQI7UPsRnCB1WzK7icJMVq1ro0QnX-mM2U_XFL62Q3TQiDGsuctb0PNESLofIeMxjcX5lRp2p_X05keZS-reja1DTOpVjMhwajega6jo39SOLu3GXsOK3Il-RwxQz6wh3P&gsessionid=L8zWxMFmL5TjwNyC820eD71r4Q0f-IOT2lLGU97GqNCSFpvu9ZfcOg)  
  <sub>Kalkine, 7 minutes ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.71 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 52.79 (-0.2%), 50d 50.21 (+5.0%), 200d 49.10 (+7.4%); 50d above 200d
Momentum: RSI(14) 56.0 | MACD 0.709 vs signal 0.869 (histogram -0.160)
Returns: 1d -1.0% | 5d -0.7% | 1m +2.2% | 3m +9.8%
52-week range: 45.42 - 54.56 (now 79.8% of the way up)
Volatility: ATR(14) 0.55 (1.0% of price) | annualised 20d 15.5%
Volume: 0.14x the 20-day average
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
Three-year record: +3.6% a year | beta to the market 0.45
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.41 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.3% above the current prices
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
Share count change: 1 week: -0.4% (-27.64M) over 7d | 1 month: +26.0% (1.56B) over 32d | 3 months: +2.9% (214.16M) over 90d
Shares outstanding: 142.94M | fund size: 7.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why General Electric Investors Could Look At ETFs Now](https://finance.yahoo.com/markets/stocks/articles/why-general-electric-investors-could-171105626.html)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Owning General Electric directly means you feel every bump tied to that single business. Simply Wall St flags issues such as significant insider selling...
- [iShares U.S. Aerospace & Defense ETF declares quarterly distribution of $0.1008](https://www.tradingview.com/news/seekingalpha:b0544e9f6094b:0-ishares-u-s-aerospace-defense-etf-declares-quarterly-distribution-of-0-1008/)  
  <sub>TradingView, 21 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [ITA Breaks Below $72.24 Support](https://www.google.com/goto?url=CAEStAEBxCJF1_kDh4Lwl3RY1i9UtfyqXcq22EQj7GDMj7202fWq5wQWx5b2HrFSKRwMmRfSTT_HycLG1kHj9Dv-WAMGPiXrJvpgt1G1mjxEnburBPBbxwa5_n8ucFcwX6x0kLZC_W6noRuAKWc7FLfWlQ_baWvWVQNrxSD_xleU1JVeVPEkV6fTni53EOr8VTm2vWfFQ0xpDS4VRXAMOD9KqTyWY9v5IaUvufbG38FYSpm-8mIUc9c&gsessionid=KhiS3wjPbIrjZLsWuxx3UJt5N1OtiOAv5u88Lu8Pmsd4UwU2HfrPWA)  
  <sub>Stock Traders Daily, 12 hours ago</sub>  
  ITA broke below long-term support at $72.24; that level now acts as resistance. Bearish signals across all timeframes. Dec 15 analysis.
- [3 ETFs That Hold General Electric Very Differently](https://www.google.com/goto?url=CAESnQEBxCJF13U3hGS9oWbppcpI8uIogYSxG62_NZN79ud5ku-hifDirsrrAwv2SYkBFh_XhZDlyElA7qa28aHhx9_p-nS7H751Ha9jllcBxg2J4UehU-eB2qqS_hWMaUGuqUpAlaryBwpWl9pP0nvObheqtGNNxMerVcIhnZ7jFrcfaP9OHlkReV9KyoxCiNggRrqZYUv8m0RhbcaaPk1J&gsessionid=KhiS3wjPbIrjZLsWuxx3UJt5N1OtiOAv5u88Lu8Pmsd4UwU2HfrPWA)  
  <sub>Simply Wall St, 21 hours ago</sub>  
  You can own General Electric directly or hold it inside a fund that also owns many other businesses. Holding a single stock means carrying that firm's...
- [Why India’s Trade Deal Could Split Aerospace And Defense ETFs](https://www.google.com/goto?url=CAESlgEBxCJF1-uUz4pcYPV2MnjxPV-qEMPIaYE0kcOFkzZ98cJWdbzbaq9cR43hgTtNlHtuM_Y5OiuGsIae4ANIj2Tt_429uMbEXlKBVK-D0xEr7ehuKHw0UsHS0Wte_LX-a6AV0NzNfei6NUhm9eUNEoPNce-3RgXPMARcUqRcZGe6ncQ7tBC6RMG__sQnYTi0tPv827-bp5k&gsessionid=KhiS3wjPbIrjZLsWuxx3UJt5N1OtiOAv5u88Lu8Pmsd4UwU2HfrPWA)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  You have a crowded shelf of aerospace and defense ETFs that look nearly identical from the tickers, yet the actual portfolios can pull your money toward...
- [Defense tech faces potential shakeout as venture capitalists reassess investments (PPA)](https://www.google.com/goto?url=CAES9AEBxCJF117molVFPK_RTwQPnCJBDO8pMKVA3PdkHFaMRbcw32oHFiii4VSKcXkmSrlUa2eumrez4kB9mVhEDW2ISisnbJ0DgtmHefTjE9LEJDl1i7CZhGYklCXPW5Nyyc55cEqr398_gX0sACGK7XeuSyBW5bkzzxNQCfyZ8YtIFtP5Qyv0AwlhwbCiG8CLgKa0goMCl9KZ7mOjFyfPHMUkqYPA0c3nWEDKjBVctc9SHpxUtl7DX0A-Scbv9lil-Rc9QVWKTdLY49rLva9QMfSeyKTxQ5_o3ziW_6G25Hsa09VnVdV7omrZu81YkW4jVp-wSfBC&gsessionid=KhiS3wjPbIrjZLsWuxx3UJt5N1OtiOAv5u88Lu8Pmsd4UwU2HfrPWA)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Defense tech could face 2027 consolidation and failures as investors reassess startups with small Pentagon contracts, Breaking Defense reports.
- [Beyond Big Tech: Investment Opportunities for 2027](https://www.google.com/goto?url=CAESwgEBxCJF1yJo7wPcRs-cLKffpOpZ08zvMYxdCCAjXRpZOW0SPcadIVQuqouGHJ4yqq7OYT2uUVEGeXFh8L0Y1-Aq9QS6UuLCDGpKFKY3_cmPHo9TkYgSPnHvQZKwCm2Oe9xUAFfV7LJAmwnpxCvLF07GkCrDj7B4sT0qkKSXj-cnBh7k-DijA56-olKNSIXLZTZIa5dBk1JNDm8BBbfdN3rMfdCh7SRZW6vQRM1zLHtC-FbFvFFthDJ0U2xfyDT-s0dFkg&gsessionid=KhiS3wjPbIrjZLsWuxx3UJt5N1OtiOAv5u88Lu8Pmsd4UwU2HfrPWA)  
  <sub>The Globe and Mail, 17 hours ago</sub>  
  In this episode of ETF Spotlight, I speak with Matt Bartolini, Global Head of Research Strategists at State Street Investment Management, about the market...
- [iShares U.S. Aerospace & Defense ETF Declares $0.1008 Distribution](https://www.google.com/goto?url=CAESaQHEIkXXIwZNUrxxrgdU_9-PgWx9L8bRrKFVUUDQhUZb3mQ_vDIfiDDv4gTksVznquh-vNa7Tvm4ouBu1Sd_lkFGPlLrBYvB2xzpGDy1qtO6Y1mDlc2SjTUz_J6DkQiZ3cd4foQ7e3nqkQ&gsessionid=KhiS3wjPbIrjZLsWuxx3UJt5N1OtiOAv5u88Lu8Pmsd4UwU2HfrPWA)  
  <sub>www.tokenpost.com, 20 hours ago</sub>  
  The iShares U.S. Aerospace & Defense ETF (ITA) declared a quarterly distribution of $0.1008, with payment scheduled for Dec. 18, 2026. The fund set Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.07 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 71.03 (-1.4%), 50d 70.22 (-0.2%), 200d 75.01 (-6.6%); 50d below 200d
Momentum: RSI(14) 45.5 | MACD 0.465 vs signal 0.593 (histogram -0.128)
Returns: 1d -1.6% | 5d -5.3% | 1m +0.5% | 3m -1.7%
52-week range: 66.17 - 84.41 (now 21.4% of the way up)
Volatility: ATR(14) 1.58 (2.3% of price) | annualised 20d 27.9%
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
Three-year record: +21.3% a year | beta to the market 0.99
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.72 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.7% above the current prices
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
Share count change: 1 week: -1.1% (-127.72M) over 7d | 1 month: -5.7% (-680.38M) over 32d | 3 months: +155.6% (6.86B) over 90d
Shares outstanding: 160.77M | fund size: 11.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Transportation Average ETF declares quarterly distribution of $0.1872](https://www.tradingview.com/news/seekingalpha:a1544dc2b094b:0-ishares-transportation-average-etf-declares-quarterly-distribution-of-0-1872/)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [Airline Stocks In 2027: The Lower Oil Price Trade Is Overrated (NYSEARCA:USO)](https://seekingalpha.com/article/4978069-airline-stocks-in-2027-lower-oil-price-trade-is-overrated)  
  <sub>Seeking Alpha, 40 minutes ago</sub>  
  WTI has fallen nearly 30% since late October, but easing geopolitical risk alone is a weak basis for a long-term airline investment thesis.
- [iShares U.S. Home Construction ETF (ITB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXImN89himSdFTtucJm4y-VhIP3X6IQVpkFp0YLmN1WlHFG7HHcDQORW4OueT5XjLOO3gD-1wyMCdhBYoouwVREufVt6vKgtHUxryF0l4ndIGksmQy7KMash7X3VqD3A&gsessionid=5eKAhP9K12-fqr1_RWmHOjQ9oBEYk61JO8NoQzolYuurTm6v74Sz3A)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest iShares U.S. Home Construction ETF (ITB) stock quote, history, news and other vital information to help you with your stock trading and...
- [iShares US Transportation ETF Declares $0.1872 Quarterly Distribution](https://www.google.com/goto?url=CAESagHEIkXX7rEo6uGVGpwNkVGdHb7-raYnxjZHkxnoSE3CK7wkTL9yBlfVrAuRCsGjtItF2RsSStIjTFDP_57mKgdarZ67h2yvCGrLL_XvubzaVS1W8SY5Cvh9kMj5TrISioqASPPtCWN_u7o&gsessionid=5eKAhP9K12-fqr1_RWmHOjQ9oBEYk61JO8NoQzolYuurTm6v74Sz3A)  
  <sub>www.tokenpost.com, 22 hours ago</sub>  
  The iShares US Transportation ETF (IYT) declared a quarterly distribution of $0.1872 per share, with payment scheduled for Dec. 18, 2026. The fund set Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.99 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 81.01 (-6.2%), 50d 81.34 (-6.6%), 200d 82.05 (-7.4%); 50d below 200d
Momentum: RSI(14) 32.9 | MACD -1.138 vs signal -0.407 (histogram -0.731)
Returns: 1d -0.9% | 5d -6.4% | 1m -9.5% | 3m -6.0%
52-week range: 72.18 - 90.01 (now 21.4% of the way up)
Volatility: ATR(14) 1.73 (2.3% of price) | annualised 20d 25.8%
Volume: 0.12x the 20-day average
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
Three-year record: +7.1% a year | beta to the market 1.13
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +31.7% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +4.6% (85.24M) over 7d | 1 month: +6.0% (109.66M) over 32d | 3 months: -4.7% (-94.35M) over 90d
Shares outstanding: 25.44M | fund size: 1.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Fulton Financial's Recent Correction Is Largely Market-Driven (NASDAQ:FULT)](https://seekingalpha.com/article/4978127-fulton-financial-recent-correction-is-largely-market-driven)  
  <sub>Seeking Alpha, 13 hours ago</sub>  
  Fulton Financial Corporation's correction looks market-driven, with an 8.9x 2026 P/E set against CRE risks and low-single-digit loan growth guidance.
- [Why Have Bank Shares Slid for a Record 12 Sessions as KRE Touches Its Lowest Since November 2025?](https://kalkine.ca/news/financial/why-have-bank-shares-slid-for-a-record-12-sessions-as-kre-touches-its-lowest-since-november-2025)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...
- [All 10 Largest US Banks Fall Into Bear Market as KBW Index Drops 24%](https://www.google.com/goto?url=CAESUgHEIkXXapooDvMIxU4MmriZFe8_6-2dF4rtjtBYmBTU-RGi6k-4CwiEkDdWWQEXNo4cdVNQTkqvOfKVQi0guwPMz6YWBgLcYplk446zoi7pTrw&gsessionid=rC_Ox43EOZVHlKUChKpdEXex1BOAbSVfGU_UDvlXc38kJMbbKRVxoA)  
  <sub>Howl.Link, 18 hours ago</sub>  
  JPMorgan fell 20.5% from its August high and U.S. Bancorp slid 22%, pulling all 10 of the largest US banks into bear market territory after eight had...
- [JPMorgan Cuts Its Target. Why the S&P 500 Could Have Further to Fall.](https://www.google.com/goto?url=CAESnwEBxCJF137GoSnCLfW9H_Ka8cNMaCHfk-vlMBGg6adbX6Ae-Iapv40V4-Zpz6K1ETu1gIUsMuKWqmjgQfndba6k3t3u4rrKtCR8Jfel3Vet1tDsKP1xOOQyk4l5vmkfvTdwSykUuYYW6A2SkjuC1BYE3-OYA1aNRm8QiVZm0ZZwyjPjxeH4MteMQC1TKRCEkW-Ll0SGwUiJw0msczfDfIc&gsessionid=rC_Ox43EOZVHlKUChKpdEXex1BOAbSVfGU_UDvlXc38kJMbbKRVxoA)  
  <sub>Moomoo, 9 hours ago</sub>  
  The $S&P 500 Index (.SPX.US)$ fell 1.30% to 6893.46 on December 15, closing below its November 20 level of 6910.39. It remains up only 0.70% for the...
- [Are Bank Shares Stuck in a Record 12-Day Slump as KRE Falls to Its Lowest Since November 2025?](https://www.google.com/goto?url=CAESvwEBxCJF1yhzOnQWHwN1Kzf886Xf9X6qeSJcasZyC17V_QjMa0GBcBBTIjFWgVzfaugjzhEaPjeJVeDDJ51M-ee5SP0M6jeekRT9_l19BrKIHaYoyC2QGMlPIBwClafWShMbTHr8Xc-ndphwl5tU6gM30hDssyj7VtI_Ii6aSUNRdp7DhbIkTMOV8WotIitBrZpHzKa1BKChCB9XWqJOWfKehbzeRVRAHU9FjZQMIJdtN2RydUKi9HEKBowUQj-KCg&gsessionid=rC_Ox43EOZVHlKUChKpdEXex1BOAbSVfGU_UDvlXc38kJMbbKRVxoA)  
  <sub>Kalkine, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports. Become a Kalkine member...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.99 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 66.63 (-10.0%), 50d 69.55 (-13.8%), 200d 70.83 (-15.3%); 50d below 200d
Momentum: RSI(14) 15.4 | MACD -2.662 vs signal -1.894 (histogram -0.768)
Returns: 1d -0.4% | 5d -7.9% | 1m -16.9% | 3m -17.5%
52-week range: 59.99 - 77.93 (now 0.0% of the way up)
Volatility: ATR(14) 1.42 (2.4% of price) | annualised 20d 16.8%
Volume: 0.12x the 20-day average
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
Three-year record: +7.4% a year | beta to the market 0.90
Cost and size: expense ratio 0.35% | net assets 4.01B
What it is made of: Stocks 99.8%, Cash 0.2%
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
Weighted price target: +40.2% above the current prices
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
Share count change: 1 week: +6.7% (247.46M) over 7d | 1 month: +18.1% (600.62M) over 32d | 3 months: +20.6% (668.69M) over 90d
Shares outstanding: 65.26M | fund size: 3.91B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.31 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 35.09 (-5.1%), 50d 35.12 (-5.2%), 200d 37.39 (-10.9%); 50d below 200d
Momentum: RSI(14) 24.0 | MACD -0.312 vs signal -0.098 (histogram -0.214)
Returns: 1d -0.8% | 5d -5.8% | 1m -7.0% | 3m -11.1%
52-week range: 33.31 - 40.63 (now 0.0% of the way up)
Volatility: ATR(14) 0.36 (1.1% of price) | annualised 20d 14.8%
Volume: 0.29x the 20-day average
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
Three-year record: -2.8% a year | beta to the market 0.11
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
Weighted price target: +20.9% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +2.5% (13.11M) over 7d | 1 month: +3.8% (19.50M) over 32d | 3 months: -4.9% (-27.47M) over 90d
Shares outstanding: 16.03M | fund size: 533.76M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 45.90 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 46.99 (-2.3%), 50d 49.08 (-6.5%), 200d 53.64 (-14.4%); 50d below 200d
Momentum: RSI(14) 35.7 | MACD -0.802 vs signal -0.805 (histogram 0.004)
Returns: 1d -0.0% | 5d -2.7% | 1m -6.4% | 3m -12.9%
52-week range: 45.90 - 64.26 (now 0.0% of the way up)
Volatility: ATR(14) 0.69 (1.5% of price) | annualised 20d 22.6%
Volume: 0.06x the 20-day average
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
Three-year record: +6.9% a year | beta to the market 0.51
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
Weighted price target: +67.7% above the current prices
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
Share count change: 1 week: +0.0% (2.10M) over 7d | 1 month: +4.8% (243.52M) over 32d | 3 months: -2.5% (-135.02M) over 90d
Shares outstanding: 115.41M | fund size: 5.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [BofA Says Chip Stocks Could Fall Another 10% to 15%](https://www.theglobeandmail.com/investing/markets/stocks/MU/pressreleases/9311031/bofa-says-chip-stocks-could-fall-another-10-to-15/)  
  <sub>The Globe and Mail, 29 minutes ago</sub>  
  Bank of America opened its 2027 semiconductor outlook on Dec. 15, 2026, with a warning. U.S. chip stocks could fall another 10% to 15% as earnings forecasts...
- [The Chip Fund That Made Early Retirees Rich Just Lost 37%, About What the S&P 500 Lost in All of 2008](https://247wallst.com/investing/2026/12/16/the-chip-fund-that-made-early-retirees-rich-just-lost-37-about-what-the-sp-500-lost-in-all-of-2008/)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  SMH sits 37% below its June high, nearly matching the S&P 500's 2008 loss in under six months despite a 179% five-year gain.
- [SMH December 30th Options Begin Trading](https://www.google.com/goto?url=CAESgwEBxCJF1z3KKXKb-O5F-fbke618H-chI64gSJlSS88Pa_5y0Ovjyn18G3faHocHXRH-4O-I3C48XCfbBQ-4Sf3pxQr2gupVvCCU1Lx37pzjJTRK-7Ix5B0Z3iduUVJkZ1s5LZPGq07fxKKGNii3GiQEmTAP8CfOszgwB_Rt29thEvz5BQ&gsessionid=5_la0_LVCmIlweS6_L9ariBUDDr5jMEjjkSfeSNOcH36ryUgur1eQg)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in VanEck ETF Trust - Semiconductor ETF (Symbol: SMH) saw new options begin trading today, for the December 30th expiration.
- [Nvidia Shares Edge Higher Overnight - Apple (NASDAQ:AAPL), Amazon.com (NASDAQ:AMZN)](https://www.google.com/goto?url=CAESrwEBxCJF1_T2l_aS96s8w-SYKKhVHc1A_A2v9KYQDkqZK_Xoj61phVt_nhXZEwZFAt1-rOSkD708FurBxHQnfg1nGI7fJYvQcHlzp7_--bJWksNUUHWbeDtJmcoKezxpdtbgM6glCIgYnajuLS1tlFItQt9kzL8AQBd-Pm4hYFY3jBvixF3i3MFtg8-O9CE0yoLjqW37neEpaSuFB-u_BJDegNINvm-AGNBfMvaA-j1J&gsessionid=5_la0_LVCmIlweS6_L9ariBUDDr5jMEjjkSfeSNOcH36ryUgur1eQg)  
  <sub>Benzinga, 9 hours ago</sub>  
  Nvidia shares edge higher in overnight trading as semiconductor ETFs rebound following a sharp regular-session decline.
- [Selling AI Because Of Democrat Tax Hikes Is Absurd (NASDAQ:QQQ)](https://www.google.com/goto?url=CAESlwEBxCJF10bgVKKTRhHTsljBiGv95j-7xr8j11zf-vaRr4SngTcGOS-PBVL2TUK-DCFjpflJ9x_Zuix_JBp45yYfaV6Cmv58wI27GpkjX5bxXheyr98yALuiPlH8lC3lEkykB8dAxlEwlpbw-3nqS-GxfNgxN1wY1l0uLOWrow9Zz4218Wgz2xNg4pv2rrO167TUKwIkqqhi&gsessionid=5_la0_LVCmIlweS6_L9ariBUDDr5jMEjjkSfeSNOcH36ryUgur1eQg)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  Broadcom and Vertiv can fund their own growth, while Oracle's substantial cash burn leaves it more vulnerable to rising financing costs.
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX7QkcVEy8oqIO3lk9A85eLa7HfZjm9wQsUJURL3ug0ffRBTuD_d09olEdapPk5Pn15vYH7s8M5aFQcwCnKcUmXUk0TPXy6EATnJWnAr91CCFL1X1_ewA_glBNCB0JBg&gsessionid=5_la0_LVCmIlweS6_L9ariBUDDr5jMEjjkSfeSNOcH36ryUgur1eQg)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [The Semiconductor Unwind Is Still Holding the Stock Market Hostage](https://www.google.com/goto?url=CAESpwEBxCJF19e_0WGyazgV59upuCxE5N11C017I7HTOKo7PGjmcBTjCUDPL1Vi_4bBRjgEcmZglhUHcq0x20_sqMhId2Z8_tqTvjzji1BJYf1ObMlT1ozD9T9zgcfaRz1EaYI-YtxfKeeJ5zAkAfJjrJOHt9aaw2eUcikDix14N6fyNxY-rVKBoQoT3A1sPlulu7mb42sOQHrQBgWWpiDbIswzJCgEMrWhVg&gsessionid=5_la0_LVCmIlweS6_L9ariBUDDr5jMEjjkSfeSNOcH36ryUgur1eQg)  
  <sub>Investing.com Nigeria, 19 hours ago</sub>  
  Market Analysis by Michael Kramer covering: S&P 500, CBOE Volatility Index, CBOE Vix Volatility, VanEck Semiconductor ETF. Read Michael Kramer's Market...
- [Vanguard Value ETF Leads S&P 500 With 15.6% Return in 2026](https://www.google.com/goto?url=CAESfwHEIkXX-RdGKnu5ziEsyKFlNhE04gZCN3cHgQa4PzfK2yulnDgohOhpXhOAHAR_9_mMo6x83AwR1NUMQz6mzWXK2X2BCTyDpB2BZKnvPrsMhsk346dWI-nwHTBQVUvBalDY34qakr1nhK-ikRAJchEF_aIZ2cV6xVAZQiG6mWo&gsessionid=5_la0_LVCmIlweS6_L9ariBUDDr5jMEjjkSfeSNOcH36ryUgur1eQg)  
  <sub>BeritaJejaring.co.id, 16 hours ago</sub>  
  Vanguard's Value ETF gained 15.6% through December 11, outperforming the S&P 500 and Growth ETF as investors reassess value stock valuations.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 426.18 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 435.57 (-2.2%), 50d 493.49 (-13.6%), 200d 527.39 (-19.2%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -20.233 vs signal -21.532 (histogram 1.300)
Returns: 1d +4.1% | 5d -2.2% | 1m -7.7% | 3m -24.0%
52-week range: 339.24 - 668.91 (now 26.4% of the way up)
Volatility: ATR(14) 23.37 (5.5% of price) | annualised 20d 87.3%
Volume: 0.12x the 20-day average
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
Three-year record: +34.4% a year | beta to the market 2.32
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +66.8% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +2.1% (1.27B) over 7d | 1 month: +9.6% (5.39B) over 32d | 3 months: +15.7% (8.36B) over 90d
Shares outstanding: 144.98M | fund size: 61.79B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SAVVYLONG 2X HOOD ETF (RBNU.NE) risk](https://uk.finance.yahoo.com/quote/RBNU.NE/risk/)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Cboe CA - Delayed Quote • CAD. SAVVYLONG 2X HOOD ETF (RBNU.NE). 10.90 -2.21 (-16.86%). At close: 11:59:32 GMT-5. Risk data is currently unavailable for RBNU...
- [iShs-Asia Pacific Div.U.ETF R (IQQX.HA) performance history](https://au.finance.yahoo.com/quote/IQQX.HA/performance/)  
  <sub>Yahoo Finance Australia, 10 hours ago</sub>  
  Current and historical performance for iShs-Asia Pacific Div.U.ETF R on Yahoo Finance.
- [FT Vest U.S. Equity Quarterly 20 Barrier ETF (SQBR) performance history](https://www.google.com/goto?url=CAEScAHEIkXXq7sHhHgHxWVejGoTmohl1ET8reE9E-_EoA6iRiUAREeFwiYf-Ei5EUocqnK4PKDMr9hZ0Jb-GHpbUymvS-GwvLLvXhtvD3FNTYjI6G1tf0y5YPsrJabUWfIMEMLyugfDL3MMhED9bFi_tbE&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  ETF summary. Under normal market conditions, the fund will invest substantially all of its assets in FLexible EXchange® Options that reference the price...
- [Global X Hang Seng High Dividend Yield ETF (3110.HK) stock price, news, quote and history](https://www.google.com/goto?url=CAESZwHEIkXX88tje2yg_dPUO8PUKh83d_7Y2GCL3-CRSSY2kTeptbig2mBU2r8ClaHM2dcYob0SSHGXD01EH3LM_2-h5N1FbmnnS_BIja_tU__TydG_t2jUZUjfTpYe0U-tbXyc5cPIYSM&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance Singapore, 23 hours ago</sub>  
  Find the latest Global X Hang Seng High Dividend Yield ETF (3110.HK) stock quote, history, news and other vital information to help you with your stock...
- [Purpose Canadian Financial Income ETF (BNC.TO) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXX_o0QAB95oyXhdVM02GH_tU-0G2FqbiB_EkKvh_AMFPG6ay5PoTetU7O3l0cA4utuxhscwSmXCOpVYlYAWZAMSZSgG_8V1fjwJsj47ygE2QFAbmDH76MdBtItIJVUWKzzHScsCaw4o3cFigUWVg&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Purpose Canadian Financial Income ETF (BNC.TO) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [WisdomTree Emerging Markets SmallCap Dividend UCITS ETF (WTED.F) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXnQRpu2w6IeZ-sgOZn36dV2bfdF822UAUoCm-EmztB42mao8tqZBhIUVCUfbsg0HOOff2oY9J1j4qRSB2b8apa5jpyQryg3Ofi-6pAPIodHUfQ-iEz-dFz-VzqpzgUvswP1dH9MOFY3wKv7tRuw&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  WisdomTree Emerging Markets SmallCap Dividend UCITS ETF (WTED.F) seasonal returns chart provides the mean and median returns by month to inform your...
- [Voya Core Bond ETF (VCOB) holdings](https://www.google.com/goto?url=CAESbQHEIkXXNIvojwpsxlA3rcZGLTy26s0ff2Xj47tGz3PA2BJXovkUhGy_9684xtNKrHR6TOvAku6b1KTnqG_8sVUzf34dnNxFYVJLCmJjkVCxs8LlrgFR7dBlW7u3aAa03nzEQPhHzIuGweEt_G0&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance Australia, 15 hours ago</sub>  
  ETF summary. The fund is an actively-managed exchange-traded fund (“ETF”) that seeks total return consisting of current income and capital appreciation.
- [iShares STOXX World Equity Multifactor UCITS ETF EUR Hedged (Acc) (0Y8Q.L) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXSdvvrIfje_I9OUkVuH806qVLFtBbvrMj51CeeTr3mbeD1atOmmeeHD9uYAlwj5xrmZqakKiCoHUFvpXQYm6Sd0Vn7IophPDyCkvQ0aZBtS7kzi7Fi1I5WK3h02xMlSayby-2uoh_3lJGT0dYUQ&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance Australia, 16 hours ago</sub>  
  iShares STOXX World Equity Multifactor UCITS ETF EUR Hedged (Acc) (0Y8Q.L). 11.40 -0.25 (-2.13%). At close: 14 December at 4:35:48 pm GMT...
- [Amundi US Treasury Bond Long Dated UCITS ETF GBP Hedged Dist (UH10.L) performance history](https://www.google.com/goto?url=CAEScgHEIkXX0EX2aE5zhws0NCBuGx_-LdHpxutAOruWQ2O_3AyMsHwVw0TrEEuvaKQwYA9AmaLdXP53tjitXtmYhKtdGGHhfCzT5BWXD9f0CUDkz0RsAZvDaGftHrHdlAGnf4rbTBHznrUP4nP4mzpc6ylSRw&gsessionid=e6r0Cbh8Up2BUUR8mUDdi1XvpC6TyHL9BYxjTZevaPBXF2Rk4n0k3A)  
  <sub>Yahoo Finance Australia, 14 hours ago</sub>  
  Category, --. Fund family, Amundi Luxembourg S.A.. Net assets, --. YTD daily total return, -2.29%. Yield, 3.50%. Legal type, Exchange Traded Fund...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.98 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 29.23 (-7.7%), 50d 30.85 (-12.6%), 200d 37.31 (-27.7%); 50d below 200d
Momentum: RSI(14) 27.9 | MACD -0.934 vs signal -0.828 (histogram -0.106)
Returns: 1d -1.8% | 5d -7.3% | 1m -16.0% | 3m -28.4%
52-week range: 26.98 - 43.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.60 (2.2% of price) | annualised 20d 29.1%
Volume: 0.34x the 20-day average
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
Three-year record: -3.5% a year | beta to the market 0.59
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.58 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +40.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 15.65M | fund size: 422.16M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate Index Fund ETF Shares (VNQ) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/VNQ/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Vanguard Real Estate Index Fund ETF Shares (VNQ) · -1.37% · -1.92% · -3.27% · 6.05% · 5.78% · -14.27% · 89.81%. Key Events.
- [Most undervalued real estate stocks to watch before year-end (VNQ)](https://seekingalpha.com/news/4683294-most-undervalued-real-estate-stocks-to-watch-before-year-end)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Seeking Alpha's Quant system rates seven real estate stocks A- or higher for valuation, with Millrose Properties leading at A+.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.06 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 95.04 (-1.0%), 50d 94.12 (-0.1%), 200d 95.05 (-1.0%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD 0.040 vs signal 0.271 (histogram -0.231)
Returns: 1d -0.6% | 5d -2.3% | 1m -2.3% | 3m +0.3%
52-week range: 87.00 - 100.95 (now 50.6% of the way up)
Volatility: ATR(14) 1.32 (1.4% of price) | annualised 20d 14.4%
Volume: 0.10x the 20-day average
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
Three-year record: +6.0% a year | beta to the market 0.78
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
Weighted price target: +14.7% above the current prices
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
Share count change: 1 week: +1.5% (1.00B) over 7d | 1 month: +3.0% (2.02B) over 32d | 3 months: -1.2% (-874.45M) over 90d
Shares outstanding: 741.82M | fund size: 69.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Beyond Big Tech: Investment Opportunities for 2027](https://www.tradingview.com/news/zacks:d5b8b06f9094b:0-beyond-big-tech-investment-opportunities-for-2027/)  
  <sub>TradingView, 19 hours ago</sub>  
  In this episode of ETF Spotlight, I speak with Matt Bartolini, Global Head of Research Strategists at State Street Investment Management, about the market...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 154.99 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 156.04 (-0.7%), 50d 153.45 (+1.0%), 200d 146.21 (+6.0%); 50d above 200d
Momentum: RSI(14) 48.2 | MACD 0.941 vs signal 1.557 (histogram -0.615)
Returns: 1d -0.0% | 5d -3.4% | 1m +6.2% | 3m -2.1%
52-week range: 118.78 - 169.55 (now 71.3% of the way up)
Volatility: ATR(14) 4.16 (2.7% of price) | annualised 20d 36.7%
Volume: 0.11x the 20-day average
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
Three-year record: +22.4% a year | beta to the market 0.87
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
Ratings by weight: buy 54.6% | hold 45.4% | sell 0.0% (mean 2.22 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +1.2% above the current prices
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
Share count change: 1 week: +3.7% (382.57M) over 7d | 1 month: -3.4% (-385.01M) over 32d | 3 months: -3.7% (-411.04M) over 90d
Shares outstanding: 69.72M | fund size: 10.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [A Record Housing Glut Is Taking Shape: Are ITB and XHB ETFs In Trouble? - iShares U.S. Home Construction](https://www.benzinga.com/etfs/sector-etfs/26/12/64182203/record-housing-glut-is-taking-shape-are-itb-xhb-etfs-in-trouble)  
  <sub>Benzinga, 19 hours ago</sub>  
  U.S. home sellers outnumber buyers by a record 72.6%. What does the housing slowdown mean for ITB and XHB homebuilder ETFs?
- [Record Housing Glut Is Taking Shape: Are ITB, XHB ETFs in Trouble?](https://www.tradingview.com/news/benzinga:e2acf7888094b:0-record-housing-glut-is-taking-shape-are-itb-xhb-etfs-in-trouble/)  
  <sub>TradingView, 19 hours ago</sub>  
  America's housing market is heavily tilting in favor of buyers right now, but that may not be good news for Wall Street's homebuilding stocks.
- [XHB Jan 2027 160.000 put (XHB270115P00160000) Seasonal returns chart](https://www.google.com/goto?url=CAESfQHEIkXXAsTdJYt5yUxVPlULVqE7wUm_c1ylsXeQ6tU4DeU7r6un7_FdwGdAMbjDRwuOqHYdnlzI0zzO6fkFf3bFqj_amaoaOhufizxFACyMB2Rlpy2cLzTx78F24bs7OuGX2hFpSH1PlIBks3K3pC4ng6LvxQVFrIGLLq6N&gsessionid=EUwIps0fEFhqKr3w0i3uDVwcAZypGbzvt1FkbzgTrO64Pi0QOY4oVA)  
  <sub>Yahoo Finance UK, 18 hours ago</sub>  
  XHB Jan 2027 160.000 put (XHB270115P00160000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Popping Sounds Continue](https://www.google.com/goto?url=CAESewHEIkXX23EIvQerUAd37NkZtixgI5sv8kpSYunHQXVQW1KTYztVwylfV9fVQqkq8Aa6Wh18dFdDk-0VIEzGRasuXUIT-MG9V7u1732_K9jjHi_A98CoH4fkEt4YweiMiR3VOaTNRLyPmxJn6YDidyBswfSGqx5cqmcsJA&gsessionid=EUwIps0fEFhqKr3w0i3uDVwcAZypGbzvt1FkbzgTrO64Pi0QOY4oVA)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  US home prices have quadrupled relative to income since 1975, helping to make the current US price bubble even worse than the last one that burst in 2007.
- [iShares U.S. Home Construction ETF (ITB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXX4YY6B6sb04RnBAwLk1Zj0nhPP9I302yj-fVvkc1gwdig1nRTm-mDwXII6KneEwGMheDDj-ldT5X_BLyAeoFPrLUEg9qIVaM03pfO9uRSsq1CYYCN_Halb5VaUitn&gsessionid=EUwIps0fEFhqKr3w0i3uDVwcAZypGbzvt1FkbzgTrO64Pi0QOY4oVA)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest iShares U.S. Home Construction ETF (ITB) stock quote, history, news and other vital information to help you with your stock trading and...
- [Kevin O’Leary Says the American Dream Is Shrinking: Could Rental ETFs Benefit?](https://www.google.com/goto?url=CAESwAEBxCJF10AsNYbS41eT6wgNN5kK5Z1M3xLm9gUDskq_Bt5k9dFoSNeilUVbuKkfMsCtyYyoyKY8unDYjNjaJDPlmSHZDesnSTjuVGyfupJ3GT31PNqqGmHJr2FVtPMEYYKeLys4lCx9N8Ld3j__J9GE4zL5EUQsjidRXEix_sOJrVnr1_6zYLGw_tR5cGnaEcALSLl8nKlBCtUw-pHRQd6wzI-lMS2kT0BqDo4LHhME0b4C1F2aWmOFClBXi30UVsI&gsessionid=EUwIps0fEFhqKr3w0i3uDVwcAZypGbzvt1FkbzgTrO64Pi0QOY4oVA)  
  <sub>Benzinga, 18 hours ago</sub>  
  With homebuyer payments nearly twice typical rents, rising rental demand bode well for rental ETFs as homeownership slips out of reach.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.99 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 100.70 (-5.7%), 50d 99.76 (-4.8%), 200d 102.99 (-7.8%); 50d below 200d
Momentum: RSI(14) 37.6 | MACD -0.831 vs signal 0.034 (histogram -0.865)
Returns: 1d -0.9% | 5d -8.4% | 1m -6.0% | 3m -2.1%
52-week range: 92.84 - 121.36 (now 7.5% of the way up)
Volatility: ATR(14) 2.66 (2.8% of price) | annualised 20d 30.8%
Volume: 0.04x the 20-day average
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
Three-year record: +1.7% a year | beta to the market 1.24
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
Ratings by weight: buy 75.7% | hold 24.3% | sell 0.0% (mean 1.95 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.8% above the current prices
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
Share count change: 1 week: +3.9% (56.32M) over 7d | 1 month: -2.2% (-34.10M) over 32d | 3 months: +16.1% (207.27M) over 90d
Shares outstanding: 15.74M | fund size: 1.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLY ETF: How Much Rides On Amazon And Tesla?](https://www.trefis.com/stock/xly/articles/635364/xly-etf-how-much-rides-on-amazon-and-tesla/2026-12-16)  
  <sub>Trefis, 4 hours ago</sub>  
  The State Street Consumer Discretionary Select Sector SPDR ETF (XLY) is down about 4% this year counting dividends. An S&P 500 fund, which holds the 500...
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) options chain](https://uk.finance.yahoo.com/quote/XLY/options/?date=1798675200&straddle=true)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  View the basic XLY option chain and compare options of State Street Consumer Discretionary Select Sector SPDR ETF on Yahoo Finance.
- [These 10 materials stocks are the sector's best performers heading into year-end (XLB)](https://www.google.com/goto?url=CAESsQEBxCJF17SSY5p5JB62D6JHpAZAPykdQLbJQbHeqmJZEUnYng3fDIjcRq_h7Ct512BgUj3U-9zSYl4OYabY4EL3NpK_eYZLLqVEbx9aTc6DXXcsNoDNxgRrAGoOk-YcRfd8_Zh4nsL2ufy3i1UUvUxUonLBKNRFGEmY_zd-fatS4EQjiU7wchoTPNUBzZFtUCUldxxM0Ep4dPcRHcONquyDzrmW9Xj0OytkfkmoAeBV1Us&gsessionid=D5tedQjvd2dnc9bMCh6IpPxUQg-sjNcMILqMzvOR_GMAiLM5NAATLw)  
  <sub>Seeking Alpha, 39 minutes ago</sub>  
  Materion leads 2026 materials stocks with a 59.33% year-to-date gain; Nucor follows at 47.69%, and Nucor and Reliance have Strong Buy Quant ratings.
- [(XLB) Financial Trading Report (XLB:CA)](https://www.google.com/goto?url=CAESkgEBxCJF10lq_6ArFgi1hzom7UwvPLU58qd2gdrpzmwJMl1mhgHFz4f95umz5fK0AFO13r8vFPQfXaK4vt3W7jxm3bz8N3HtaizJbNpOo1Ezabs9AYDVe5gCMzfJ7FXHrrtRiII2cIHfzIJr63DV5GK2FOF_ZxkODRIhmb3BLzmr2SnTz_ehA_NeNyvxuO5Y8BGLnQ&gsessionid=D5tedQjvd2dnc9bMCh6IpPxUQg-sjNcMILqMzvOR_GMAiLM5NAATLw)  
  <sub>Stock Traders Daily, 24 hours ago</sub>  
  Financial Trading Report for iShares Core Canadian Long Term Bond Index ETF (XLB) with Buy and Sell Indicators.
- [Nucor, Ecolab among large-cap materials stocks with strongest momentum grades (BALL)](https://www.google.com/goto?url=CAESrgEBxCJF17B_qekh_bFpnZqwEDWS3WR-KzD5wXsBl7bl1wztbnkji23hs1IXDU3XwsXfuySK0qDbtMyp1HmPFqA0DHh1f3_usDGVJkLbdkJUW0OyoCjbYQ6MLtFohtU1XO2hgTV_yDCAEnFOLCLQwKiCbQ1SYiEX3VfM6KhTyYIoI87Mmfw5Wr-9RPTv2CM_F-FEsLmhMBYXq2f4oNIFxJgrp1l_-f9G2yfxukLcLSI&gsessionid=D5tedQjvd2dnc9bMCh6IpPxUQg-sjNcMILqMzvOR_GMAiLM5NAATLw)  
  <sub>Seeking Alpha, 15 minutes ago</sub>  
  Nucor leads large-cap U.S. materials stocks with an A+ Momentum Grade and 47.69% YTD gain, and names Stephen Laxton CEO effective May 1, 2027.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF12dxYhoJZeNfn0nS67kUaz8REA38DCqvk0TTDHlcThBREVN8hzQlMcQPGS4uq1xqjDv7XOgqz_dLr-8vPtA9aQOGBEX4ODbRuFdmuLR_f3AYn9ylWL48xr_xCDT09y3v1TybttKPZmHdhafRvNG5Oasm2p7T_BQOzErWZIN9-amPRCZp&gsessionid=D5tedQjvd2dnc9bMCh6IpPxUQg-sjNcMILqMzvOR_GMAiLM5NAATLw)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  From Dec 4 to 11, 2026, 16 of the 17 ETFs used by ValuEngine as a proxy for some major indexes and sector groups declined. XLC was the only gainer,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.38 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 50.51 (-6.2%), 50d 51.10 (-7.3%), 200d 51.05 (-7.2%); 50d above 200d
Momentum: RSI(14) 32.0 | MACD -0.709 vs signal -0.274 (histogram -0.435)
Returns: 1d -1.3% | 5d -8.5% | 1m -7.9% | 3m -6.6%
52-week range: 45.00 - 53.90 (now 26.7% of the way up)
Volatility: ATR(14) 1.03 (2.2% of price) | annualised 20d 27.8%
Volume: 0.27x the 20-day average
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
Three-year record: +6.8% a year | beta to the market 0.72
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.71 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [RECS, XLC, BAC, VOX: ETF Inflow Alert](https://www.nasdaq.com/articles/recs-xlc-bac-vox-etf-inflow-alert)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the Columbia Research Enhanced...
- [ValuEngine Weekly Market Commentary](https://seekingalpha.com/article/4978041-valuengine-weekly-market-commentary)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  From Dec 4 to 11, 2026, 16 of the 17 ETFs used by ValuEngine as a proxy for some major indexes and sector groups declined. XLC was the only gainer,...
- [Meta Expands Muse AI Agent To India After EU Rollout — Targets Market With Over 500M WhatsApp Users](https://www.google.com/goto?url=CAES3wEBxCJF128-tAsJDEYwyKqTxdHkaQBp2_JogSvPpNkGyqnmKZbNC5F7T0TZ1NOURceg6ErC_qjUOQYq9dOcwTmPHr4lgEtJL4FW0l097tPUSBkEPB9eOC8NYuLxjKnrl2--_Mp4az_JmnxaxLhudElqqSvUyewxEsQQCXmVC68GXuSIw1vmaQDyLShHAqd6IQ8SuyxDcChZ7wgrtX6KcwNdds0CFfCF_D1SL6ymIBEjSe3irycCCoxpPuaD94RNftYXH_ARuoqPcV3VcYQq_j7TRLN4z3UGZRyn3dN7jQWJ&gsessionid=2yMP9IPX0XuG9vM3qs5oHAU7kgLiDPWUCBfLK6wgn75mW0qwS8xv3A)  
  <sub>Stocktwits, 3 hours ago</sub>  
  Meta Platforms (META) has expanded its personal AI agent Muse into India after rolling it out across the European Union earlier this month,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 107.88 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 107.75 (+0.1%), 50d 107.35 (+0.5%), 200d 111.37 (-3.1%); 50d below 200d
Momentum: RSI(14) 49.3 | MACD 0.709 vs signal 0.766 (histogram -0.057)
Returns: 1d -0.1% | 5d -3.1% | 1m +1.0% | 3m -4.0%
52-week range: 99.90 - 120.08 (now 39.5% of the way up)
Volatility: ATR(14) 2.33 (2.2% of price) | annualised 20d 27.1%
Volume: 0.09x the 20-day average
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
Three-year record: +16.5% a year | beta to the market 0.80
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
Weighted price target: +30.7% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +0.9% (208.64M) over 7d | 1 month: +3.7% (794.61M) over 32d | 3 months: +6.0% (1.26B) over 90d
Shares outstanding: 206.73M | fund size: 22.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [These 10 energy stocks are the sector's biggest winners heading into year-end (XLE)](https://seekingalpha.com/news/4683309-these-10-energy-stocks-are-the-sectors-biggest-winners-heading-into-year-end)  
  <sub>Seeking Alpha, 51 minutes ago</sub>  
  Energy stocks led by Marathon Petroleum, up 106.17% year to date, and Valero Energy, up 101%, outpace the S&P 500 Energy sector's 26.21% gain.
- [Stocks Split As Hotter Core PPI Hits Cyclicals](https://finimize.com/content/stocks-split-as-hotter-core-ppi-hits-cyclicals)  
  <sub>Finimize, 20 hours ago</sub>  
  Energy, financials, and health care ETFs fell while tech and semiconductor funds rose, even as crypto slipped in midday Tuesday trading.
- [Filling Up My 2027 Retirement Income Gas Tank With XLEI And MLPI (BATS:MLPI)](https://www.google.com/goto?url=CAESpQEBxCJF1y0prxMbgn38CT4UyYNH12zBiJpIas3xgV8Deg7a2g10XTNHKtkFM8F6PTQq7khy07LXolrrMExTUcyPydLnOaKL0iTVECIdVj7z4EQ_wf_Sw1kDdkBMy0H7azCljtk_N9r1z7UDK89KiHpGS4gNXY_Orq8cppVLqehmvoslaT6RmY6JbgFOz-WUejhrOaPzUBCIYt4JZ3KmhxxU1gssUZA&gsessionid=g__4xUEiZFzunfX-haTyPsj5Tv4gdaiBTmnVRiFuMv0FKZrael-nNg)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Buy the State Street Energy Select Sector SPDR Premium Income ETF and the NEOS MLP & Energy Infrastructure High Income ETF for complementary monthly income.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF1zZEZcWyyBHAYY3RLBSlLtB75c5tELyraFLPr8zKyo_B9XA_B9xNpc4jA-UhsHHijRCBT5RnD_J9tP1VLlCsNV5qop2IGOC7SmetRxWfPPMm2xmk-6MpTj1hwmtbKAJO-uOP1BgeFdeJZweJo3_Tno9WFcsZpmyFEasebxhn7RF73JGv&gsessionid=g__4xUEiZFzunfX-haTyPsj5Tv4gdaiBTmnVRiFuMv0FKZrael-nNg)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  From Dec 4 to 11, 2026, 16 of the 17 ETFs used by ValuEngine as a proxy for some major indexes and sector groups declined. XLC was the only gainer,...
- [Crude oil slides to four-month lows as global oversupply concerns outweigh Hormuz risks](https://www.google.com/goto?url=CAESuQEBxCJF11uDopuhL3ppYKTZY7RP4_iiMTo1mu1lyl6wwXSm54tPdJuZ2rYosueOtms0lFFnb_gTmYHnnAlyyrl8-G36LYoYfbpxPoNsA84wMa-4tNiMPIyzndu6ZbRQ1cUWCAEVF9w26ki43N1S49_DCsshhZlK_nQIfi1gOuR8CdGc7xQCSodqFfog3agBDmOa4V9XEvhIS8h6WmLx9cBAkWwTkJtSXyisTPVztv1n4wN2sBgWTBSktw&gsessionid=g__4xUEiZFzunfX-haTyPsj5Tv4gdaiBTmnVRiFuMv0FKZrael-nNg)  
  <sub>Seeking Alpha, 15 hours ago</sub>  
  Crude oil futures fell to their lowest levels since early August as evidence builds that oil continues to flow through the Strait of Hormuz despite Iranian...
- [Dow, S&P 500, Nasdaq Futures Climb Overnight After Steep Market Loss On Oil Plunge — SPY, NVDA, QQQ, ANT In Focus](https://www.google.com/goto?url=CAES5AEBxCJF1ybM0xHYRGqJT2oTyk-mmIMeI8F7tmVk0fP94EBK3L4jadKhciurFXKe3QjbKP4CkFuNgjgpLoPRChaLcJPVmXSEK5yPWpu8EOk47fHFQ-ouW19dChrSureY6O-SOPRt8R5BZWCEK3jfE-xvr-2WQ7EMB13oHOcuwHsnmYO--j51LrFmj8rMRGGwX9ZpyyziwpT1xW5jUqSfGgpYG1g3L9Cf_ZTOZSRth_Tbpsez7fPZnPIzyDx3c-RBZQQ6FXwM9QW7q7LaE05ZS4dKDUTh3NL5rhXZvjY9H2A12BkgEDw&gsessionid=g__4xUEiZFzunfX-haTyPsj5Tv4gdaiBTmnVRiFuMv0FKZrael-nNg)  
  <sub>TradingView, 10 hours ago</sub>  
  U.S. stock futures edged higher in overnight trading late Tuesday as markets rebounded after a steep losing session driven by a drop in oil prices.
- [Tankers returning to Hormuz oil transfer hubs despite attack risks - Bloomberg (CL1:COM:Commodity)](https://www.google.com/goto?url=CAESxAEBxCJF19DvdnzMEeI-hsCWKsBGOm9tQWB2lP11PKON3BxmOh_NG0Gqfb0v3z3p892BwNKNa3VQjgzUJWBNjjCV7CuUpaqhR4yoQP14vfTXOQvZDGb3LiPaD1qbG_wXoa5XrngtVp39iY2jrDp25q0uZQgDgmfI21PgjKEf_6c8lE-7BNY-iWY5PvapBm0VJSHFZJDtahk84ekCWNbCNE_-42udPB2KCnnFPdH2P0usf7yCVOtG7-aaFCYoxWV8Tu5Dm5Nb&gsessionid=g__4xUEiZFzunfX-haTyPsj5Tv4gdaiBTmnVRiFuMv0FKZrael-nNg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  At least four tankers head back to Gulf of Oman oil-transfer hubs despite attack risks, with two switching from Fujairah to Sohar, Bloomberg reports.
- [Midweek Oil Wrap: Brent Tumbles Below $85 On Supply Concerns, US Strategic Petroleum Reserve Hits 44-Year Low, Analyst Price Targets On Top Companies](https://www.google.com/goto?url=CAESjgIBxCJF1_y84v_5cNWaIffmiUFXRffd_cfkBJdqlqDy0acR_Lkdqg8c1I5QeyW-S7MsYKrFwp-N5CnJtFx7ZX5ZXZKFv2vEXzamPayRUDJAzDcOSLQJWmqVJKlW-rBltoTUJtLZkovMp_mPLv1c8jTf3wlyZEnfTmFVlyFb58-dpe3sNcH3cFJuLUjOvDQsN-Q-qmumnt3JPlx1yPZK2y5EhSukSGxkW4uNBwwy2ptJHTXUqll77xcNnhlwe6p2cdYfC5zplo_Oup5a_Mm9us3Y6qCSOscRupuO_Y3kqFljCX6sypAVAELctR1L7xSTjwbiET3UwvtOmQ7xAvqs9GPWHvx54e9Gy5a1uKVJ_og&gsessionid=g__4xUEiZFzunfX-haTyPsj5Tv4gdaiBTmnVRiFuMv0FKZrael-nNg)  
  <sub>Stocktwits, 9 hours ago</sub>  
  Brent crude, the global oil benchmark, settled down 1.9% to $83.17 a barrel on Tuesday, marking its lowest close in four months amid growing supply...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.00 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 61.05 (-6.6%), 50d 64.02 (-11.0%), 200d 60.27 (-5.4%); 50d above 200d
Momentum: RSI(14) 27.6 | MACD -1.441 vs signal -0.950 (histogram -0.491)
Returns: 1d +0.1% | 5d -9.3% | 1m -10.5% | 3m -11.6%
52-week range: 43.81 - 70.02 (now 50.3% of the way up)
Volatility: ATR(14) 1.32 (2.3% of price) | annualised 20d 25.2%
Volume: 0.15x the 20-day average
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
Three-year record: +14.8% a year | beta to the market -0.04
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
  Petrol: 223.2 million barrels, +4.4 on the week (a build), 63% percentile over 52 weeks
  Diesel: 112.7 million barrels, +5.9 on the week (a build), 67% percentile over 52 weeks
  Natural gas: 3,811.0 billion cubic feet, -23.0 on the week (a draw), 92% percentile over 52 weeks -- high for the time of year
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 10.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Noteworthy ETF Outflows: XLF, PGR, CME, COF](https://www.nasdaq.com/articles/noteworthy-etf-outflows-xlf-pgr-cme-cof)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the State Street Financial...
- [State Street Technology Select Sector SPDR ETF (XLK) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLK/)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  Find the latest State Street Technology Select Sector SPDR ETF (XLK) stock quote, history, news and other vital information to help you with your stock...
- [South Korean, U.S., and Japanese Bank Stocks Fall Together](https://www.google.com/goto?url=CAESkAEBxCJF16vR5oXVLUkoicIET9JqCRgCDYGM8FspU1n3YtaeuQg-FYTMd75Huyf3O5fRYzQiIWRqxSRuZPKWz33QXXihSo7ZUqkZxQnj6VIznHO0eh4d2q_bV5Xed6WaoXaZQopelgzVKH9wJTLKB9wftloT_CY2e-km-5X7xdH3LnD9XMxfrmuAkDlFXj3z3r0&gsessionid=NQ3q1GhROIW4x3_7JEHlGonFstUQT8G6su3LV2jIXuZBVdolnN3DJg)  
  <sub>조선일보, 15 hours ago</sub>  
  Bank stocks in South Korea, the United States, and Japan are all slumping in tandem. That has prompted analysis asking whether they are warning of an...
- [Cboe, Chime and Corpay lead mega-cap financial stocks with top momentum grades](https://www.google.com/goto?url=CAES7gEBxCJF16ULifjfammkMv2sCCFvH-jchDvnj3z70ARmWdXfzClwm0S9T8hVrYJh9v-_ZBQBWe8Wi1OwNM0hB_4bEHF3wPPN3mThM_TwyqH12XvM2CTHADIKKt-UamF3V5ydZrzLGqCOVMyhotvL_ceBSqicxi5qWdHoDwdUUiHZ0M3lGAS8lC_BovW3f_jfFUPPVMKB6_hvh6zK7vBF25T-5mIngfyhmbnX7dJm7nQod2ITQr8SZqJ2CxSlopBq8zCKfX7jLbmpXqEmna_bv2vix7U3k6eomnSDzOQdFfctL2Q1fm5mYjplWSvNpU3C&gsessionid=NQ3q1GhROIW4x3_7JEHlGonFstUQT8G6su3LV2jIXuZBVdolnN3DJg)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Mega-cap U.S. financial stocks post year-to-date gains; Cboe Global Markets leads at 46.36%, and all 10 listed firms earn A+ momentum grades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.56 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 55.64 (-5.5%), 50d 56.14 (-6.4%), 200d 54.31 (-3.2%); 50d above 200d
Momentum: RSI(14) 27.8 | MACD -0.850 vs signal -0.394 (histogram -0.456)
Returns: 1d -0.5% | 5d -6.5% | 1m -9.7% | 3m -5.9%
52-week range: 47.81 - 59.20 (now 41.7% of the way up)
Volatility: ATR(14) 0.89 (1.7% of price) | annualised 20d 17.9%
Volume: 0.09x the 20-day average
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
Three-year record: +14.4% a year | beta to the market 0.57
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
Weighted price target: +16.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 46.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [PRN: Industrials Dashboard For December (NASDAQ:PRN)](https://seekingalpha.com/article/4978077-prn-industrials-dashboard-for-december?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Invesco Dorsey Wright Industrials Momentum ETF is a reasonable option for long-term or tactical industrials exposure, with better value and historical...
- [State Street Technology Select Sector SPDR ETF (XLK) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLK/)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  State Street Technology Select Sector SPDR ETF (XLK) · -4.73% · -10.74% · -20.75% · 5.58% · 6.82% · 74.77% · 838.09%. Key events. Baseline.
- [Retirees Never Bought Palantir. Their Tech ETF Did, After Its 2,600% Run](https://www.google.com/goto?url=CAES1QEBxCJF18XhiyRJWkd9VdloOGHJRy_NZafeh7qKssfJoBMawx5oYWa3tIHwgl5y7EmbTzaJ5HlgCDqgvCB-vOHaJaAVsL-uZuYjlRPlqtEd7U2OwnnjqLYIAWPAgfTzpqU3RMkvDfZeLgLdXU969961mw_yl4cJMjEuUU8xWyBDELy46ivYpgiP8UDQGfItoNhaHHcHlXFK4SMTJSzLgt_CAxE55MPFLmFwQx71UTy6Nkpf3ZEpX2Z2zO5_7EMmln6rsLx7DMnECGX-T39fXPH53H2AR8U&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Palantir Technologies (NASDAQ:PLTR) is up about 2,661% since the end of 2022, and if you own the Technology Select Sector SPDR Fund (NYSEARCA:XLK),...
- [3 ETFs That Hold General Electric Very Differently](https://www.google.com/goto?url=CAESnQEBxCJF11QSbgISiQNLIjH5wUn3EZXrw3g4kBGoKYgpQCUibLiDCnK78nhTz-fR8y9DKaaJxRqOCPaPefYWzrES8uGdMzStehn4-izl1Lb2eI-ObhFVEQhDosgkl-2RvZUunlbhkp-lR4c0n9UkCZ2xnBXB9cNnOlEgwG37FJdOBektRWx_SWgupldYqCSpuJUFFsAUAGK-k53cCWNQ&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>Simply Wall St, 21 hours ago</sub>  
  You can own General Electric directly or hold it inside a fund that also owns many other businesses. Holding a single stock means carrying that firm's...
- [Why General Electric Investors Could Look At ETFs Now](https://www.google.com/goto?url=CAESoAEBxCJF1-BsVcnEwC7gOLwi6elozKg696YaQD4VcW7tiCAPaol9ZTPMIhCAgNQzlAy8eLuT4zgpBJsCU0Iphyw-Vo1w2RPCaR_KAxZ2cgHjO06a5t26DG5JRu7KX754W22JzMXtaUQLSHGPBm3EdVw30vdMCSr4qUix3wxvQYYYRN-xOzmLEdObg_N9is3nVo0DqBmoNVTi5axxge4J_XhV&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Owning General Electric directly means you feel every bump tied to that single business. Simply Wall St flags issues such as significant insider selling...
- [Empire State Manufacturing Survey: Activity Strengthens In December](https://www.google.com/goto?url=CAESpgEBxCJF12vu_iNpEppggXB2R6qj1qAMfV8ocsCGGqLkmuJQotHNPCobn1BBMn1uKv66b0fbLYaSa2J2zY27EsB0EvAzf-aYXZotEP2MB59mOKIXFia08AjVSXo8vLSb_r70mIUghapwPBz-zEHdctSC-X377bNkMgJhLI1i-Eu8HEze5jA8nTy0yoWiFxX49f-Cl6ifRI3VlV_m2nVu_659Rw2HPwMB&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>Seeking Alpha, 12 hours ago</sub>  
  The diffusion index for General Business Conditions remained in positive territory for a ninth straight month, jumping 8.1 points to 15.9.
- [The S&P 500 Fell 1.1% Monday. Here's What That Cost a Retiree With $500,000 in an Index Fund](https://www.google.com/goto?url=CAESwgEBxCJF1yDgdYH-3CWvlFeqSTD6v1lGlCeZw75B8OSkVYEn6bCnxP-kkYygmVEwX5judyPAJXJ9V9PnYjRdwLN358_94unZNSfn4NbT8oMyKSKEEBXdpQ7OLBaDknhNdlqJAzAPkJocvJuNfcUR3yeP9d9dVjoSU00MPKoKOkR-bjk1d1QoyioQdx98FKZXt-mGq3zl2A6yL8Z5D4nNKvtKrpXdGyJD_F2rP1CrEeCCYrPHNeqgueZXshGDy7E4ref2_g&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  A retiree with a hypothetical $500,000 in the SPDR S&P 500 ETF Trust (NYSEARCA:SPY) lost about $5,550 on Monday, December 14. That estimate comes from SPY's...
- [3 “Strong Buy” Technology ETFs with Double-Digit Upside After Recent Pullback](https://www.google.com/goto?url=CAESrAEBxCJF1zzh7Q6jGJ3mNVSqLs13ywbNdiMUanZCj_5jQQfPQf5p_vp-rR0chrPsvtnWCGlyEPTPfTlPscw8UMRji5h-St_Rh-QrqAMyfvTYqrzSmYYZfkLZWiA3MPlhTUk5OysugbDizU0HrcxY8piYOHQzcAOcs6WJQ2ztIaUQoFIkyBZ6oHxtwJTyppIBWXo2PF2Izaye7u1C0rJpZLtWgguY82VS_RD8AiBz&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>TipRanks, 12 hours ago</sub>  
  The Fidelity MSCI Information Technology Index ETF ($FTEC), Technology Select Sector SPDR Fund ($XLK), and Vanguard Information Technology ETF ($VGT) are...
- [Dover Corporation Stock: Is DOV Underperforming the Industrial Sector?](https://www.google.com/goto?url=CAESpwEBxCJF15DE_t-x-Qt2EJOXMPrgr0NDPn4WFlfzZFaCFuPpkn08jjVu2wplTatrAZ9vBHGC7UgXddOhddIoYDRXm7IuHMy_06JV_K1vSHeIoHEATtey2Ns3Xjt-KTxboJD6XBnMYkSIdVEbGfTWZ9JMcc0aInNOMbqMonU5qbH04UNM_AGVTkTWPagzrgfDFHOy3BiKt7x3NThf8uo3Y-puKeUjzTkIjA&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Downers Grove, Illinois-based Dover Corporation (DOV) provides equipment and components, consumable supplies, aftermarket parts, software and digital...
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXPh1HLVpzbnPcwSVhkXwOBAoIdlDcjTAQW1LSLw0oaHRH8xv9CH37A4GWk1NHcVTOWbS_dWT7KaDhiMj-8zmgp24-QlgGTi0RNJMFsurQQvAhdqsVb6F_zXeMAgJ3&gsessionid=JUG2sO1Vtecd1ernpY30dQe4Ffsfxe5Mnmz31cUVJHIxjrap1vrs_A)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.78 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 164.71 (-3.6%), 50d 166.54 (-4.7%), 200d 172.47 (-7.9%); 50d below 200d
Momentum: RSI(14) 37.9 | MACD -1.462 vs signal -0.597 (histogram -0.866)
Returns: 1d -0.3% | 5d -5.8% | 1m -4.2% | 3m -6.1%
52-week range: 153.53 - 186.51 (now 15.9% of the way up)
Volatility: ATR(14) 3.22 (2.0% of price) | annualised 20d 28.5%
Volume: 0.10x the 20-day average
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
Three-year record: +14.3% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 21.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 “Strong Buy” Technology ETFs with Double-Digit Upside After Recent Pullback](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a4e0224443d09eb93eee9de2c998&url=https%3a%2f%2fwww.tipranks.com%2fnews%2farticle%2f3-strong-buy-technology-etfs-with-double-digit-upside-after-recent-pullback&c=7881318476138028673&mkt=en-us)  
  <sub>TipRanks, 21h ago</sub>  
  The Fidelity MSCI Information Technology Index ETF (FTEC), Technology Select Sector SPDR Fund (XLK), and Vanguard Information Technology ETF (VGT) are three technology exchange-traded funds (ETFs) ...
- [The S&P 500 fell 1.1% Monday. Here’s what that cost a retiree with $500,000 in an index fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b22a4e0224443d09eb93eee9de2c998&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fthe-s-p-500-fell-1-1-monday-here-s-what-that-cost-a-retiree-with-500-000-in-an-index-fund%2far-AA2jCnfR&c=17544076644384123338&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 30h ago</sub>  
  Quick ReadA $500,000 SPY position lost about $5,550 Monday as NVIDIA tumbled 3% to a 52-week low.NVIDIA makes up about 5% of QQQ and 11% of XLK, so stacking these funds multiplies chip exposure across ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 154.88 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 158.81 (-2.5%), 50d 172.62 (-10.3%), 200d 172.87 (-10.4%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -4.791 vs signal -4.846 (histogram 0.055)
Returns: 1d +1.9% | 5d -3.7% | 1m -6.0% | 3m -17.6%
52-week range: 127.50 - 202.00 (now 36.8% of the way up)
Volatility: ATR(14) 5.47 (3.5% of price) | annualised 20d 53.3%
Volume: 0.06x the 20-day average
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
Three-year record: +17.8% a year | beta to the market 1.64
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
Weighted price target: +44.0% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +2.7% (2.88B) over 7d | 1 month: +5.2% (5.48B) over 32d | 3 months: +9.0% (9.19B) over 90d
Shares outstanding: 718.44M | fund size: 111.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLY ETF: How Much Rides On Amazon And Tesla?](https://www.trefis.com/stock/xly/articles/635364/xly-etf-how-much-rides-on-amazon-and-tesla/2026-12-16)  
  <sub>Trefis, 4 hours ago</sub>  
  The State Street Consumer Discretionary Select Sector SPDR ETF (XLY) is down about 4% this year counting dividends. An S&P 500 fund, which holds the 500...
- [3 Funds With Pharmaceutical Exposure As Generic Drug Tariffs Loom](https://simplywall.st/etfs/us/nysearca-xlv/news/3-funds-with-pharmaceutical-exposure-as-generic-drug-tariffs)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  How different can three funds tied to pharmaceuticals really be, and what does that mean for your portfolio? The tariff decision on imported generic drugs...
- [Altria: Big Yield, Fair Value, And Intense 2026 Alpha (Downgrade) (NYSE:MO)](https://www.google.com/goto?url=CAESuQEBxCJF16CHtX8F-IujiEM82ZuM68sviDnqqMW3W6KUKDLAtSV354YXYsGgN3V_eFgVHopuCUPTe4Qr5EJoJB_HFF71W2UQWM5zR089FquozcfhWifVS6gzA4Jb45Jlem03NHjUUKmJzjuFcm7Qh9IFh9ItRouDWQUU-wvP9J-RbyGXJf2nyI0MCFqEvupegIaWTEjLouyq4FYBge5nBw3NcjuqCdJYRy86IB9OyH1Ab9yuJ-PXoGk_3Q&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Altria Group stock moves to "Hold" from "Buy" as shares approach $74 fair value; trimming into year-end looks prudent.
- [Which 3 ETFs Change How Much UnitedHealth You Really Own?](https://www.google.com/goto?url=CAESmwEBxCJF12jwE66UfVumwf_QfemaKU9zpfuUEw46sTYesCcCMiOSTHcBZo8TRexYeLHicYcVotD78IPUCtqGPF5W8h06lxQDjuIDOTwXQ6bewt2fzG8OsEBthzdNwaNjNOQrzQAdcAgPdsZ2Fcx0neo_XYMm5ex6-IpSvHhgLb2B-fIMGWNcCHIgf_6YA1xkHdNF_kt0XVchX75QxA&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  If you like UnitedHealth Group but worry about holding just one stock, it helps to remember that you carry its specific problems on your own.
- [These 4 Inverse ETFs Could Be the Best to Buy for 2027 and Beyond](https://www.google.com/goto?url=CAESqAEBxCJF1_cDE4FpEtONJuFydOXz8Kh4JJ1r7tzrejZssXmnwOZt1QpYHRobDevwuBn0G8dmTJMfE9KQjtbtipnicUUjZjX-BNiywDr502K6h2sMy6i2xvkb0XOPvzxli72dVQYcLwXu24WSHcDAqdf7j-4l53n9yFaWLgMGjD3xoueLlsCcaIy5OEqMPQOBYkppmxsxYALAPoSmqLf2YlYY1vDZtIlGX5Y&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Barchart.com, 16 hours ago</sub>  
  To me, the most dramatic change for investors and traders this year is just how fast things move.
- [State Street Technology Select Sector SPDR ETF (XLK) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXVCyDEV3K9hSIhFONaALoryJijrljkynpsyMpUzJ30a9TmldPo4cHKbN8LDJtStGC9-j83C4zXoc-qYrM2SEmYDEExlLSWRjYOBFEkD7Qodw4QYB6xieUhkye1vb2&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Find the latest State Street Technology Select Sector SPDR ETF (XLK) stock quote, history, news and other vital information to help you with your stock...
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAEShwEBxCJF1_O-duQP_DU9rN1n5JKe0uvFCrmoHNqMl_lUisyen0mw_4n_iaXZ1H_lRmq7kMwBYKNsqQ72l_tRduQu0nL5B4Bbe5BiIwGe7u-ldy0esxwXwmh5wP6J5tpQ_3SNAgXFFa54vSSOrgejDm6HsmRHKmMK0NK-kKM9n72cjEoAFjYxAPI&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  From Dec 4 to 11, 2026, 16 of the 17 ETFs used by ValuEngine as a proxy for some major indexes and sector groups declined. XLC was the only gainer,...
- [Why UnitedHealth May Make More Sense Inside 3 ETFs](https://www.google.com/goto?url=CAESnQEBxCJF12f-eKWNUPj6lUQ0RFGRiFrHKPisMeJClkfAynraYIaaVifIxLxxrt2rNX0k_ieRZTpGfaltMWYBAdu9r_7SWFop1B8IEi3hVaT5ZxF3s7rMd2F4BX8jNKXa-Zjo1jtM3BGWK_0PN-5x1VDtIqKMLY-LXxICvidYyYj80sU_AMFYoQ_-K48mPp2L_OdowiV8AjUJnBj-O7oc&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Simply Wall St, 18 hours ago</sub>  
  You carry UnitedHealth Group's load directly when you own the stock outright. Simply Wall St flags that the business has a high level of debt,...
- [CareDx, Enliven Therapeutics lead mid-cap healthcare stocks with top momentum grades (XLV)](https://www.google.com/goto?url=CAESswEBxCJF12qaY8Q6laUQB9n3qiUADiF9MxNmS5zZMgp4eWo0sFDUgZTI2Guq_4wHvlzNbt7mVj0nMdfNpxzrKY5KVt1G-VRclJFq76F9_HooZ_2qsqCJsGg34Z1xYMceYdo43jD20gQtAgciY85NZI2qUHEUKOSJU97Ac0W4nXvqnssnG0vH1QKT1_4m8JI6OCJIRUTAiAHaotseX8F8-vSBdfMtyeu4wWugy9Yt1Pl3UsY7vQ&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Mid-cap U.S. healthcare stocks, including Korsana Biosciences (KRSA), Erasca (ERAS), and CareDx (CDNA) have exhibited strong momentum traits year to date,...
- [Buy These 3, Sell These 7 (NYSEARCA:XLV)](https://www.google.com/goto?url=CAESjgEBxCJF13_xOHUw_aIN0F6bmRD4mFzy_eyqQrqltpHhbTKlxX2o1BFHiPZp2LbALO0r8pbPPjLmRpRT-01jsnZFtW-qo9bjGVxNr2fXBpXzpI94VG6Un3fzoPFKQj-wFarQavMhn8fTlEDBx1Xi9dzEFSmQoL8wZTAIeZZMZgrQLRpoA1I6mYfcurWbXBDe&gsessionid=t6bmw4FoLBnZ7yn8s5cWpDj53sSd35m5MfU-Kb7fTZo9IGafwPe-gA)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  From the Just published: https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027 .alert followers have three ETFs to buy for...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 87.25 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 90.78 (-3.9%), 50d 89.34 (-2.3%), 200d 85.22 (+2.4%); 50d above 200d
Momentum: RSI(14) 35.5 | MACD -0.284 vs signal 0.373 (histogram -0.657)
Returns: 1d -0.7% | 5d -4.5% | 1m -5.8% | 3m +4.5%
52-week range: 76.62 - 92.68 (now 66.2% of the way up)
Volatility: ATR(14) 1.39 (1.6% of price) | annualised 20d 14.8%
Volume: 0.19x the 20-day average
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
Three-year record: +10.7% a year | beta to the market 0.35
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Most undervalued utilities stocks to watch before year-end (XLU)](https://seekingalpha.com/news/4682508-most-undervalued-utilities-stocks-to-watch-before-year-end?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The bull case for undervalued utilities stocks: Edison International, National Fuel Gas and Oklo Inc.
- [ValuEngine Weekly Market Commentary](https://seekingalpha.com/article/4978041-valuengine-weekly-market-commentary)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  From Dec 4 to 11, 2026, 16 of the 17 ETFs used by ValuEngine as a proxy for some major indexes and sector groups declined. XLC was the only gainer,...
- [WEC Energy Stock: Is WEC Outperforming the Utility Sector?](https://www.google.com/goto?url=CAESnwEBxCJF1y93U6JW_83EzGD2NKvtNH6ClP3VD3N2V-qq8MgHp02SRJwBvyI9Ygq5Eamo3CiJdhZnjo4xv5HlvoQEXc936jSWjeZzK6j-KDYyNf1xpZfS-8GBHtX2cu3bmuZXVR4C1Q7hLNInFT5B1vNS7N9k34zymq3-_OzfBYeXwpE_SWtFxSc1DhLCuTJVnKwL7SNOFILpSo2usFxA-4o&gsessionid=tblVdBGqxBjsEBkyTkC9YlhTrTfTtapZD1CNQ1pS3A4j8J1fRfxewA)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  With a market cap of $37.9 billion, WEC Energy Group, Inc. (WEC) is one of the largest U.S. electric generation, distribution, and natural gas delivery...
- [DTE Energy: Nearly 8% Yield With A Built-In Spread Cushion (NYSE:DTE)](https://www.google.com/goto?url=CAESowEBxCJF18EiQ52kpNrwsPuKXrydnt6-Ch3rAbuh14Ao6T3leXewteOHnSisKtfbBZlVAww3-qN5OlfY6vkbsSLLwIAD1RDlyTvBDZELl3cU9PNi_6sk7r9r3D-NWEEXCOd2Ktg4Phe0oYlNgkoTp3vDjduVTiS3QVw_1AMZ_rQJ1Ul6YnaC3AQCAr4AwBzQrJGXgZ6TBnzjIoqAYYp-obssqtIP&gsessionid=tblVdBGqxBjsEBkyTkC9YlhTrTfTtapZD1CNQ1pS3A4j8J1fRfxewA)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  DTE Energy Company is refocusing on regulated utilities, selling DTE Vantage for approximately $3 billion, and planning $44 billion in utility investment.
- [XLU Price Forecast — XLU ($42.17) $44.65 Upside Target on Yield Relief and Data-Center Demand](https://www.google.com/goto?url=CAESsgEBxCJF1wacL65-n_ligwIeA8yr8dtxZQhpWxsI3zaGoa0Uhh0PKCDK_hjhRbSXuS9SFy2jSxgWm5hg-ALAV9Bd6zr7rqyghMahFRAgjZ0QnNH6xvTGEgwn6JlinpgeJ_4q1VMQYiu_S6SSn7TYt4Xd92RBy5uu4V5uMO3eyq6XiY2I-C2TIAyOUQo6F5LfExOYOBdqGWBf8DVFOqZodEou4zZULndnN5Tlc8IIO_ufHKJP&gsessionid=tblVdBGqxBjsEBkyTkC9YlhTrTfTtapZD1CNQ1pS3A4j8J1fRfxewA)  
  <sub>TradingNEWS, 17 hours ago</sub>  
  XLU gained 0.81% to $42.15 Monday as the S&P 500 fell 1.15%, then traded at $42.17 premarket Tuesday. The 10-year Treasury at 4.859% pays 1.90 points more...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.74 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 43.32 (-3.6%), 50d 42.96 (-2.8%), 200d 44.11 (-5.4%); 50d below 200d
Momentum: RSI(14) 35.0 | MACD -0.262 vs signal 0.047 (histogram -0.309)
Returns: 1d -0.4% | 5d -4.5% | 1m -5.4% | 3m +0.1%
52-week range: 39.25 - 47.73 (now 29.4% of the way up)
Volatility: ATR(14) 0.63 (1.5% of price) | annualised 20d 16.0%
Volume: 0.09x the 20-day average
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
Three-year record: +12.3% a year | beta to the market 0.31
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
Ratings by weight: buy 79.7% | hold 20.3% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 6.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 Funds With Pharmaceutical Exposure As Generic Drug Tariffs Loom](https://simplywall.st/etfs/us/nysearca-xlv/news/3-funds-with-pharmaceutical-exposure-as-generic-drug-tariffs)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  How different can three funds tied to pharmaceuticals really be, and what does that mean for your portfolio? The tariff decision on imported generic drugs...
- [Why UnitedHealth May Make More Sense Inside 3 ETFs](https://simplywall.st/etfs/us/nysearca-ihf/news/why-unitedhealth-may-make-more-sense-inside-3-etfs)  
  <sub>Simply Wall St, 18 hours ago</sub>  
  You carry UnitedHealth Group's load directly when you own the stock outright. Simply Wall St flags that the business has a high level of debt,...
- [Which 3 ETFs Change How Much UnitedHealth You Really Own?](https://www.google.com/goto?url=CAESnAEBxCJF19C0Trbg6Jk6_a0ZqCjfH1WX6dCi9k3EWeJdkmgEPYpS46XoAzBXK9LhsY96zshv3FnAC6FzAJzT2f_ObtrMSWXhKCvtcaDufa0gQ5iEojp5nlJ_8TZCsYhVJz8_0SMzf-7jlI09bE_vSj-DVzFPx0_C0IZm8TMWTN-tsfiu4qpmid7h5MslghRzAdpUY5fwNcNmzN_evC8&gsessionid=4Qya7cklt7fyA4Cc3-1oAL1tohHku505i1r8Mtjbk1TjAg08NaLE0g)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  If you like UnitedHealth Group but worry about holding just one stock, it helps to remember that you carry its specific problems on your own.
- [CareDx, Enliven Therapeutics lead mid-cap healthcare stocks with top momentum grades (XLV)](https://www.google.com/goto?url=CAEStAEBxCJF1w8St0_7pvA0eA_qjZy_CnGuB_VY_JwnZSltjgfmOIlx_Ee4j8PLySxD1kLmBqsG02w2ohQXsHMoy9dp5rBEWGFSlMsI88n9Lt-BarKF9K5qYnTBJQO5PTXl8DC5zjA7o26GNljz5iB7S-pD3SalmYQd98h9ueSKMjKseNjz-B-UlVJBPKy2redKALlsJj87PwkW7ACKOY-audHeFG-th0QDSuS_8QkielVrm0Ng2R0&gsessionid=4Qya7cklt7fyA4Cc3-1oAL1tohHku505i1r8Mtjbk1TjAg08NaLE0g)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Mid-cap U.S. healthcare stocks, including Korsana Biosciences (KRSA), Erasca (ERAS), and CareDx (CDNA) have exhibited strong momentum traits year to date,...
- [UnitedHealth’s Medicare case dismissal puts three ETF exposures in focus](https://www.google.com/goto?url=CAESqgEBxCJF16Yv8-g_lBV0FrTLUJ59pFE5BZ4Za_iRs01KmCnfeo6OB3ypV2I9gKBj8Xizd6NFYpJQq5lmf0VXLaJfui_0ojmUOm3voBBBXoqF6QSQFESDNTIphQPZNuXBF1XFlXx5M0JPRQ-tSEiCmb4s0lPmPFtSJsprkTc5-JN05kPfTQ2omzQee90YhDR5J9fBrUGI0zrqme6tgbA1FxFVC_mUOs-iB0UprQ&gsessionid=4Qya7cklt7fyA4Cc3-1oAL1tohHku505i1r8Mtjbk1TjAg08NaLE0g)  
  <sub>JournalArta, 4 hours ago</sub>  
  A Medicare case dismissal puts UnitedHealth's ETF exposure in focus: IHF held 20.17%, while XLV and DIA held smaller stakes as of December 11.
- [Buy These 3, Sell These 7 (NYSEARCA:XLV)](https://www.google.com/goto?url=CAESjwEBxCJF14BjSBkQwFPTPGZ1rWTZuFFKo58wvM6okMrxrc_Uktg9jK6-JsefbfBNr2B4XSx0HO8tbhT_J63TKjmus5mOe0Ba4hLapqTHvtmDPv4cZ59WtOf-zIX6GvBx1NDaAfOqBxk4JwREZqaYbAQEjXuKbn1Lwhb3rB4vFqr9GCfr0cGZRzUJQOIDRwfeSg&gsessionid=4Qya7cklt7fyA4Cc3-1oAL1tohHku505i1r8Mtjbk1TjAg08NaLE0g)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  From the Just published: https://seekingalpha.com/article/4977617-my-etf-leader-and-laggard-predictions-for-2027 .alert followers have three ETFs to buy for...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 174.78 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 181.31 (-3.6%), 50d 180.99 (-3.4%), 200d 162.95 (+7.3%); 50d above 200d
Momentum: RSI(14) 35.7 | MACD -1.131 vs signal 0.012 (histogram -1.144)
Returns: 1d -0.6% | 5d -4.9% | 1m -7.0% | 3m +3.5%
52-week range: 142.84 - 189.66 (now 68.2% of the way up)
Volatility: ATR(14) 3.11 (1.8% of price) | annualised 20d 21.4%
Volume: 0.12x the 20-day average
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
Three-year record: +11.5% a year | beta to the market 0.39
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.72 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.6% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: +3.9% (1.74B) over 7d | 1 month: +1.5% (677.26M) over 32d | 3 months: +1.4% (637.69M) over 90d
Shares outstanding: 265.46M | fund size: 46.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLY ETF: How Much Rides On Amazon And Tesla?](https://www.trefis.com/stock/xly/articles/635364/xly-etf-how-much-rides-on-amazon-and-tesla/2026-12-16)  
  <sub>Trefis, 4 hours ago</sub>  
  The State Street Consumer Discretionary Select Sector SPDR ETF (XLY) is down about 4% this year counting dividends. An S&P 500 fund, which holds the 500...
- [Warby Parker drops 11% to reach new 52-week low (WRBY)](https://seekingalpha.com/news/4682981-warby-parker-drops-11-to-reach-new-52-week-low)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Warby Parker shares fell 11% amid consumer discretionary weakness; EYE, BBWI and ETSY also lost almost 8%, almost 4% and almost 4%.
- [State Street Technology Select Sector SPDR ETF (XLK) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXwInEnBmv-n5M8N7jYafpM_4M0KIaMDjUxw_XqCrlKE9EEDlyPCwLmBwdiR7cSTBFkWdoT2B34P_zmz1c_zg23ORgwndgWRTUnMnk0KgFiz59kFf3t-V9aoIFV4Se&gsessionid=0W2s4Px4SgovcT41KgMP3nw5fE722ff2c7d7YNlby7Zk897xBt0gwA)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Find the latest State Street Technology Select Sector SPDR ETF (XLK) stock quote, history, news and other vital information to help you with your stock...
- [ETFs Are Net Sellers of Tesla (TSLA) on Dec. 14](https://www.google.com/goto?url=CAESjgEBxCJF101HANm2LsowfKf-mZ---jQFQ6TsXVnlHn1EauXn3CHRAv5VsG5o0ATNZZhg8JvDl_NUWjEnVCJ1sL1p1G9EE23DxYrYgjX20-2PNk2nthMPO5N1QZ_USvygzwndP5EQTRkrx_brjDjVQVGBLM3kvIl-gNfsTexTIcIa1ulXCzYkM17REHictI7X&gsessionid=0W2s4Px4SgovcT41KgMP3nw5fE722ff2c7d7YNlby7Zk897xBt0gwA)  
  <sub>GuruFocus, 3 hours ago</sub>  
  IVV led the move, cutting its Tesla (TSLA) position by $42.1 million in Monday's session, when ETF activity produced a net $20.9 million of selling. More…
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAEShwEBxCJF1-kijnJjxF33uZdOQBXcTTc2nXiFv8vfmsf3ZHMU5I80r1DwZ0O_0JYr0Hj6dhTE7D1qJZT6WW6-OnRFbS789YC4i5FDPu7fGAnU7OqZGm7bSxiIBxb9CExNnsamt5pAGZ1vHX5z-szGiuE-YtGxmymh8p6UsugJFhim_QeupSwgel4&gsessionid=0W2s4Px4SgovcT41KgMP3nw5fE722ff2c7d7YNlby7Zk897xBt0gwA)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  From Dec 4 to 11, 2026, 16 of the 17 ETFs used by ValuEngine as a proxy for some major indexes and sector groups declined. XLC was the only gainer,...
- [Warby Parker (WRBY) Stock Falls 11% to 52-Week Low Amid Consumer Selloff](https://www.google.com/goto?url=CAESpgEBxCJF11wwUtDWityyrrTitZ0y_StkHtLyxLKae9XkDxz8-9YrYgM8KNJgurUCtfzs_qA3L9O1aTylfhIqZz96f6RrYk3r9p-QUxwtdxFU4UVIh9Poc1o-nPvc4lXPGKjEJei_dRvOI43ZN8G1vAVD_GnphRhPjMLAMdd1XmqEp6xdumzBRK_ToeEmAqjYGY4XxRhA_TV31QrD3WMn4WReGxJ46Mmv&gsessionid=0W2s4Px4SgovcT41KgMP3nw5fE722ff2c7d7YNlby7Zk897xBt0gwA)  
  <sub>GuruFocus, 17 hours ago</sub>  
  Warby Parker (WRBY) shares fell 11% to $19.93 in afternoon trading, marking a new 52-week low as weakness spread through consumer discreti.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 112.84 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 117.31 (-3.8%), 50d 116.52 (-3.2%), 200d 115.42 (-2.2%); 50d above 200d
Momentum: RSI(14) 37.8 | MACD -0.789 vs signal -0.007 (histogram -0.783)
Returns: 1d -0.7% | 5d -3.3% | 1m -4.5% | 3m +1.3%
52-week range: 105.66 - 124.52 (now 38.1% of the way up)
Volatility: ATR(14) 2.31 (2.0% of price) | annualised 20d 26.8%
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
Three-year record: +9.8% a year | beta to the market 0.97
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
Weighted price target: +20.3% above the current prices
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
Share count change: 1 week: +1.6% (364.85M) over 7d | 1 month: +7.5% (1.57B) over 32d | 3 months: -0.9% (-194.82M) over 90d
Shares outstanding: 199.92M | fund size: 22.56B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.57 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 10.76 (-1.8%), 50d 11.30 (-6.5%), 200d 10.47 (+1.0%); 50d above 200d
Momentum: RSI(14) 40.7 | MACD -0.163 vs signal -0.157 (histogram -0.006)
Returns: 1d +0.5% | 5d -1.3% | 1m -3.3% | 3m -4.6%
52-week range: 9.02 - 12.47 (now 44.9% of the way up)
Volatility: ATR(14) 0.19 (1.8% of price) | annualised 20d 31.0%
Volume: 0.14x the 20-day average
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
Cost of holding this fund instead of sugar itself: -8.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -4.6%, commodity +0.5%, gap -5.1% | 6 months: fund +11.3%, commodity +26.4%, gap -15.1% | 12 months: fund +9.0%, commodity +17.1%, gap -8.1%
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
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 12.4% of open interest (1,125,882 contracts)
Change on the week: -2.0% of open interest
Crowding: 75% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.3% (-120.88K) over 7d | 1 month: -31.5% (-17.75M) over 32d | 3 months: -27.8% (-14.89M) over 90d
Shares outstanding: 3.66M | fund size: 38.67M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Astrotech Corporation Director Robert McFarland Resigns](https://www.nasdaq.com/articles/astrotech-corporation-director-robert-mcfarland-resigns)  
  <sub>Nasdaq, 13 hours ago</sub>  
  On December 9, 2026, Robert McFarland notified Astrotech Corporation of his decision to resign from the Board of Directors, effective immediately.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.70 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 17.13 (-2.5%), 50d 17.49 (-4.5%), 200d 18.13 (-7.9%); 50d below 200d
Momentum: RSI(14) 33.8 | MACD -0.185 vs signal -0.153 (histogram -0.032)
Returns: 1d -0.5% | 5d -3.0% | 1m -2.9% | 3m -15.8%
52-week range: 16.47 - 20.29 (now 6.0% of the way up)
Volatility: ATR(14) 0.22 (1.3% of price) | annualised 20d 16.1%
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
Cost of holding this fund instead of corn itself: -6.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.8%, commodity -16.8%, gap +1.0% | 6 months: fund -2.6%, commodity +4.8%, gap -7.4% | 12 months: fund -5.7%, commodity +0.3%, gap -6.0%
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
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 6.3% of open interest (1,804,157 contracts)
Change on the week: -1.6% of open interest
Crowding: 3% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +2.9% (3.75M) over 7d | 1 month: +27.7% (28.96M) over 32d | 3 months: -3.1% (-4.33M) over 90d
Shares outstanding: 8.00M | fund size: 133.61M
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.61 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 32.99 (-4.2%), 50d 36.50 (-13.4%), 200d 37.66 (-16.1%); 50d below 200d
Momentum: RSI(14) 30.2 | MACD -1.285 vs signal -1.288 (histogram 0.003)
Returns: 1d +0.3% | 5d -6.4% | 1m -12.3% | 3m -20.3%
52-week range: 31.47 - 41.43 (now 1.4% of the way up)
Volatility: ATR(14) 0.73 (2.3% of price) | annualised 20d 33.3%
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
Cost of holding this fund instead of copper itself: -4.5% a year -- a steady drag
Measured: 3 months: fund -20.3%, commodity -19.0%, gap -1.3% | 6 months: fund -18.2%, commodity -17.7%, gap -0.5% | 12 months: fund -4.6%, commodity -0.1%, gap -4.5%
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
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 8.1% of open interest (288,583 contracts)
Change on the week: +1.7% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +4.4% (20.68M) over 7d | 1 month: -13.3% (-74.92M) over 32d | 3 months: -21.2% (-131.31M) over 90d
Shares outstanding: 15.40M | fund size: 486.90M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold snaps three-session losing streak as investors go bargain hunting (GLD:NYSEARCA)](https://seekingalpha.com/news/4683079-gold-snaps-three-session-losing-streak-as-investors-go-bargain-hunting?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold futures gained after three straight daily declines, supported by bargain hunting and a weaker dollar despite the release of hotter-than-expected US...
- [Smart Gold ETF (NZX: GLD) Share Price, GLD Stock News, GLD Share Price & Updates](https://kalkine.com.au/company/nzx-gld/)  
  <sub>Kalkine, 4 hours ago</sub>  
  Get the latest Smart Gold ETF (NZX: GLD) stock price, financials, earnings updates, charts, news, and in-depth analysis on Kalkine. Stay informed today.
- [At 61, She Put $200,000 Into Gold. Five Years Later, the 66-Year-Old Retiree Has About $409,000, About $89,000 More Than an S&P 500 Fund Made](https://www.google.com/goto?url=CAES8gEBxCJF1zMyN9JYHdZVyR3NyPx1Ra2_kaShf3OgcCH6XWsqT362e2g55Na_Yx7iwzQ4TCpZbodpBNibFD4P6Q4xm_AL1_ZIqO5Gt_qDlZ5rvPOhHl8jiRBTXCpilOYg2WzADlyqfeoPSGmYgTwoXqqB-ltFP1zZNt3Jx4gihDF2TntP-WxkSfOWiP4PMugw3NBcu2UrIyHO4g4NkxXpulTch2phQ_QOTgzhqnBgfZjaBeIst2OqC_tmWT1qO1Rj__FAfFbzHTZ4wGZZWaExYDE45Zan0ydUjXxUjgEc3ELxSWq6HCEwR5TLhB75GEUsaXF_eg&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>24/7 Wall St., 11 hours ago</sub>  
  $200,000 put into the largest gold fund on Dec. 10, 2021 grew to about $409,000 by the Dec. 11, 2026 close, about 15.4% a year.
- [GLD NTA 15-12-2026 $3.60298](https://www.google.com/goto?url=CAESggEBxCJF1yeIYo3uxemu7n6GAflHBeZ-KZ17PZju5sljYpO-SO50fK5hPJ_LzxUkTvHRdcoMoed3GcH2dR4Xs_8VypYm2KF2PaU6IklDpNNda2LGEws3RyGkJrH0JAtFwEqsIwgrnZBuhKGSjr4s6Kf6VsOqaXHwvRpZFQbqWT4j35xw&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>BusinessDesk, 13 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 15-12-2026 $3.60298. Financial updates and company disclosures on BusinessDesk.
- [Global X Gold Explorers ETF (GOEX) Stock Price | Quotes & News](https://www.google.com/goto?url=CAES_QEBxCJF13G3auE8XQLrV_ol-q1nSJd6cdkGeKvFOPIUkT-rCEjjvuYltNG3z2u44ZnhVRfU3QHpW7x7bCb_oAtfqKOazRQFgD2JtiDpqnjl7Tlfkr5hR_U0YMnWl3eFrmt_EmvBw4tKq5bH1gW35wtzg2tMTOO5J53ZcJQIPODq2S-qYmmqzdKg82NI5UfvZKVMcvlajgp2_eWxZsEEC-xPgzDxOOJFYm_m-gMmnC_GTqJKj7YiDYCOs9-MhSK6eUcThb3oPt9kZ4QCi2vyFEJNEaD4UReWMk5xmF5vsdOvEHkIJ380iWVB4MKy8bOYLeYMe5l2f0QCvkOV1hm6&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>Moomoo, 21 hours ago</sub>  
  Track the latest Global X Gold Explorers ETF (GOEX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [GLD Dec 2026 353.000 call (GLD261221C00353000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXvDjW7NLByvBmyaXHPFrsIBZWu5k0AFmg9DtkJJcSvJiaD2_w-W3RTE7_oVTs0sJuaaBo74KTsmMn9dAP4YEDN6qSEyol_g2ohrXz4u4bQEtDl_ij8_36uzX3n44CzGbQ_eR-pvZlhL7-dRH_zg&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Find the latest GLD Dec 2026 353.000 call (GLD261221C00353000) stock quote, history, news and other vital information to help you with your stock trading...
- [SPDR Gold ETF Options Spot-On: On December 2nd, 307.04K Contracts Were Traded, With 4.82 Million Open Interest](https://www.google.com/goto?url=CAESmAEBxCJF1_LpjlJcVIl451elZtBuZgkA4ITa1eDa_yYsiHVROmrlzofg5w6I3mvWVop39AWG2V5VJVVqPj3d-6OAc2BXId-8Qr7yXrf74a2gU4dK595pubUi5plzKCWMBSXp-TUx2dilwQz9fSEd6bWQTFL4wFl8PPRHyZE7RSNw1gmXDOb2DtfHtwP7YQxH_-iDKHloPF7a8A&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>富途牛牛, 21 hours ago</sub>  
  OnDecember 2nd ET, $SPDR Gold ETF(GLD.US)$ had active options trading, with a total trading volume of 307.04K options for the day, of which put options...
- [GLD Dec 2026 336.000 put (GLD261217P00336000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXof3AQlygNk8Q9-agmtZRlGRcjtxAy_cspXs9yFqovkK-0tlQZfmfpv17kujEwplrhT-egsEM9BCpW4Uz3owDFQzZAFDVBHh28haEcP3fNojKRuskV6z4xQb2vSUp-pH1Fsce1CPm2kasnrn3Nw&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>Yahoo Finance Singapore, 24 hours ago</sub>  
  Find the latest GLD Dec 2026 336.000 put (GLD261217P00336000) stock quote, history, news and other vital information to help you with your stock trading and...
- [China Gold Market Update: Strong Wholesale Demand In November](https://www.google.com/goto?url=CAESngEBxCJF1-afgIdcw-k86o4vB0in87cw2-ntOxBCCS4g9NrzNMEfjkBZzMCsUi1NiNFLp-6m93BqDV0sjm-G_ZhK1aNeDDZ2kUbLhn6oUwaYeUs-N1_83cBdrqZs3hQjxrDYxLGycMqCEciFQ8F8E56GfJCwxOIBE5_e-qDJbzLP-jiHSBSEQLeJmiWa3DxuNaJ9sXHlyjMx7KMMzJrBtQ&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  November outflows from Chinese gold ETFs snapped a four-month streak of inflows; mild outflows were seen in the first two weeks of December.
- [Want to bet against fund managers? BofA's contrarian trades](https://www.google.com/goto?url=CAESmwEBxCJF15X_mlG6EKacTaMC6ibEs-7nKWjYKU2Ds6aBaQocy_p76w_h99WD4Od0RyviWnsq7UFtDPx0kGtNJI-4zheyKL-qpV0sxi8CXU2gENgTHr8eMUJf4hAJpYEsL1b9jJ3pIcypCRUD3rhr8TWs0aan1Jg4JVQGjLeww65aHbTOXtUjYKGMUNErAmfjml7foSYtqikUsXIXng&gsessionid=x8A1-gfTo5TUgcVUSbEOlaR91c2ZSl8ZqMN5axANAB0uKAFKRJX2gA)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  BofA Securities' December trades include shorting the dollar and U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 333.77 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 336.92 (-0.9%), 50d 357.26 (-6.6%), 200d 394.78 (-15.5%); 50d below 200d
Momentum: RSI(14) 41.8 | MACD -5.058 vs signal -6.099 (histogram 1.041)
Returns: 1d -1.6% | 5d -5.4% | 1m -5.4% | 3m -16.2%
52-week range: 322.87 - 495.90 (now 6.3% of the way up)
Volatility: ATR(14) 7.52 (2.3% of price) | annualised 20d 33.5%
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
Cost of holding this fund instead of gold itself: -0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.2%, commodity -16.7%, gap +0.5% | 6 months: fund -14.1%, commodity -16.3%, gap +2.2% | 12 months: fund -15.7%, commodity -15.4%, gap -0.2%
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
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 28.0% of open interest (352,525 contracts)
Change on the week: +1.7% of open interest
Crowding: 65% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 86.88B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 Silver ETFs for 2027: How to Own the No. 2 Metal](https://www.barchart.com/story/news/9300226/3-silver-etfs-for-2027-how-to-own-the-no-2-metal)  
  <sub>Barchart.com, 16 hours ago</sub>  
  Owners of physical silver and silver exchange-traded funds (ETFs) are no doubt hoping 2027 goes much, much better than 2026. It wouldn't be difficult.
- [Global X Silver Miners ETF (NEW) (SIL) ETF Price and Holdings](https://www.businessinsider.com/markets/etfs/global-x-silver-miners-etf-us37954y8488)  
  <sub>Business Insider, 16 hours ago</sub>  
  Live Global X Silver Miners ETF (NEW) price, chart, historical prices and fund holdings from Markets Insider.
- [Which ETFs Give You First Majestic Silver After Its Proposed Deal?](https://www.google.com/goto?url=CAESpQEBxCJF1-chSruXyCJC9tFKEvbjM5FBxKsbAX20veoI6LHHehmB_O1DDBuF1hwSRlDiLYbzR3n1gvxR-hO0LPvtmJUhxTa8vConGaJgT1FtsTBSFCUmQJjJaz8RMbA3PLKwTCWS9ZfLgAWK_Et83ActlXYTgWyGpw9G9qhk8Pe_9LfiqDWZHUISEYhRyxvU6ch97qf520czPfGYLzopycs6irgHeRk&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  Owning First Majestic Silver directly means your results rest heavily on how its mines and spending plans play out. Simply Wall St flags that persistently...
- [Silver Rate Today 16 Dec 2026 - Live Silver Prices Per 10gm & kg](https://www.google.com/goto?url=CAESYgHEIkXXriQHgpEvWpT-mw__frZsMP6e8c_rtuQ9t_qdTMS-KudBKAUJdTPZo1w2OBDNhu88j7YfooA1o9FLBSMa8WRwxVU8gtqc_casD4VGKfTC4AC7dylfDWK-ljOZlrdP&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>Kotak Neo, 3 hours ago</sub>  
  Silver is an ideal investment option for people seeking an affordable entry into precious metals. To know more about their suitability, here's a quick look...
- [SLV Closed About 2% Below NAV. What the Gap Means for Silver Investors](https://www.google.com/goto?url=CAESlgEBxCJF1yYzc8bjH3ZcNZUe0A1VC-ODrsjuiySVc5TzzSjc8tpwgnbnaJPmT-_kZfv7DrnDwHe8wvmEVcgO-9iG7aAkINmyMk-BVQUe-0TYKG2VLzTHuLF9Y2z0O5wdyL1ZN9-MWovuSsY-ecvi7HQGXtrEmKsiY6BpDEB0O66M9WuHBYkJ-vZ4zOged3vB3rGWehyK8HA&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>GoldSilver, 22 hours ago</sub>  
  The iShares Silver Trust (SLV) closed at $37.75 per share on NYSE Arca on Monday, Dec. 14. Its reported net asset value, or NAV, was $38.51 per share.
- [How to Invest in Silver: 4 Top Stocks and 3 ETFs After U.S. Critical Mineral Designation](https://www.google.com/goto?url=CAESswEBxCJF17qE1n8icocv0SDC2H7czPyJUITKpBYqy27nqwigRc5TcqICof-5sbJF6w_M16lCb_dXlljUjq2gdiAVf3TgHS_SoewG7U6W_hxDVMH0ZHnqC5mlbM4sJzMYCwW1Ia29xhE69WpwWF3XQqluIyqbFYky9mXBhtsMd2bnAeEJgyC511FNpDDb3nM3R38kALvrwYZP6G2fuKd-9C67fQtw18lbQS7bAdEo4Ndn2f6i5g&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>NAI500, 15 hours ago</sub>  
  Silver has been added to the U.S. Geological Survey's 2025 critical minerals list, marking formal recognition of its strategic economic and national...
- [Silver Rate Today in Bangalore (16 Dec 2026)](https://www.google.com/goto?url=CAESgQEBxCJF19PUPPrh8oJbc5DAmH2QmhTadYQhazrcO3dFcx2ekOfkYRwi-kUqrLJaF-9KfyVD9SeISoB_WVPWEJCt2akt8DoSu12UYgveC2a7IxbhULDCXTUCBoWrOVtS10tYmdL3o1zaYW21QzkBy3PBTUFldm_rjf43DklHl7FNVXI&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>Kotak Neo, 3 hours ago</sub>  
  Today's silver price in Bangalore is ₹1,76,900/kg or ₹1,769/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [Global X Silver Miners ETF (SIL) Options Chain - Yahoo Finance](https://www.google.com/goto?url=CAESkwEBxCJF176hp-RDrbqPvuZdlN6uhWm_Bld0Dc8q3u2HwE7pthJxrHZyHUXkxwl9CaeVpwNIlYXaDLJYd9jkuyX2G20ZnSNhb6sCQ3fvqdz4aBYFcF4nGsP2nrP4wfDjoRErD5KrM0JW7p73D4NuM5qx1XkptQyVEy2UblS9ue9TOoaxwLZfGaPwBf22qmdZRKLo0P8&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  View the basic SIL option chain and compare options of Global X Silver Miners ETF on Yahoo Finance.
- [First Majestic Silver to buy Endeavour Silver in $2.6B all-stock deal (AG:NYSE)](https://www.google.com/goto?url=CAESpgEBxCJF1_V44BjxnFbL3OlPL70UVVwBw0UYQQkUd5JR2S1T9ls0Ncv4NzWXa33xwhZ1xL3Bvb4aTADq_dL4g1-yGrLMTqQ801JEyxMI79uuK4lMooH6SRBbDO79KEDDpWNFrO6_3KLA9npAUM6C6tFj3gg9zvdhSd7OM_vBL9AkOmdSzHWhe6dw8XlTjjSwvsztqnmZycCqzgwcBU3IvpdhJ_YudRJl&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  First Majestic to acquire Endeavour Silver in an all-stock deal valued at ~$2.6B, creating a leading primary silver producer with six producing silver mines...
- [Five Silver and Gold Investments to Purchase for a Likely Rebound](https://www.google.com/goto?url=CAESnAEBxCJF11RzX0EiAgYAiutJgSu0wTzL5DPyr4ulEFkEhcai0Da2H9uMSAKDcx5pmuDcLF3XDB0yfAoz_nXDV89IYeN4b-UKuvJL46Kbshq7lREjHM55r5lVQAi1-YHxH-iRyX0BXB4TCfbRq1GySCZc_8Gn67q5xytHvtJL40Efc11v5fATnQkFJyYPqlCC8bW_C444jl-XU61ap5s&gsessionid=Vtu-eayU0U0-iq0Q7SDITlbAk-xSnhTSPboQoKNA8qgsDOUWjuRtzA)  
  <sub>Stock Investor, 17 hours ago</sub>  
  Five silver and gold investments to purchase could be on the verge of profiting from a likely precious metals rebound. The gold and silver prices have.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.83 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 39.39 (-4.0%), 50d 45.02 (-16.0%), 200d 58.03 (-34.8%); 50d below 200d
Momentum: RSI(14) 38.0 | MACD -1.720 vs signal -1.890 (histogram 0.169)
Returns: 1d -1.9% | 5d -11.0% | 1m -10.8% | 3m -35.8%
52-week range: 36.84 - 105.60 (now 1.4% of the way up)
Volatility: ATR(14) 1.64 (4.3% of price) | annualised 20d 62.1%
Volume: 0.14x the 20-day average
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
Cost of holding this fund instead of silver itself: -1.9% a year -- a steady drag
Measured: 3 months: fund -35.8%, commodity -35.5%, gap -0.3% | 6 months: fund -37.6%, commodity -40.3%, gap +2.7% | 12 months: fund -34.9%, commodity -33.0%, gap -1.9%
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
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 3.0% of open interest (114,547 contracts)
Change on the week: -1.9% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +6.5% (1.32B) over 7d | 1 month: +7.9% (1.57B) over 32d | 3 months: -6.6% (-1.53B) over 90d
Shares outstanding: 570.91M | fund size: 21.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.03 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 26.14 (-0.4%), 50d 26.28 (-0.9%), 200d 25.60 (+1.7%); 50d above 200d
Momentum: RSI(14) 46.3 | MACD 0.003 vs signal 0.017 (histogram -0.014)
Returns: 1d +0.4% | 5d -1.6% | 1m +1.0% | 3m -6.9%
52-week range: 21.71 - 28.14 (now 67.2% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 13.2%
Volume: 0.09x the 20-day average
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
Cost of holding this fund instead of soybeans itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -6.9%, commodity -5.6%, gap -1.3% | 6 months: fund +6.5%, commodity +10.0%, gap -3.5% | 12 months: fund +15.8%, commodity +16.2%, gap -0.4%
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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net long 13.4% of open interest (998,929 contracts)
Change on the week: -1.2% of open interest
Crowding: 37% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.2% (74.77K) over 7d | 1 month: -5.8% (-2.32M) over 32d | 3 months: -14.3% (-6.24M) over 90d
Shares outstanding: 1.44M | fund size: 37.42M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Crude oil slides to four-month lows as global oversupply concerns outweigh Hormuz risks](https://seekingalpha.com/news/4683093-crude-oil-slides-to-four-month-lows-as-global-oversupply-concerns-outweigh-hormuz-risks)  
  <sub>Seeking Alpha, 15 hours ago</sub>  
  Crude oil futures fell to their lowest levels since early August as evidence builds that oil continues to flow through the Strait of Hormuz despite Iranian...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.97 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 10.35 (+6.0%), 50d 10.19 (+7.7%), 200d 10.78 (+1.8%); 50d below 200d
Momentum: RSI(14) 58.2 | MACD 0.246 vs signal 0.138 (histogram 0.107)
Returns: 1d +1.1% | 5d +5.9% | 1m +11.8% | 3m +6.2%
52-week range: 9.00 - 16.90 (now 25.0% of the way up)
Volatility: ATR(14) 0.44 (4.0% of price) | annualised 20d 62.7%
Volume: 0.08x the 20-day average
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
Cost of holding this fund instead of natural gas itself: -9.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +6.2%, commodity +35.4%, gap -29.2% | 6 months: fund -5.1%, commodity +24.9%, gap -30.1% | 12 months: fund -11.9%, commodity -2.1%, gap -9.9%
A commodity fund holds futures, not natural gas, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Natural gas: 3,811.0 billion cubic feet, -23.0 on the week (a draw), 92% percentile over 52 weeks -- high for the time of year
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 16.5% of open interest (1,563,022 contracts)
Change on the week: -0.8% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -11.8% (-60.33M) over 7d | 1 month: -14.2% (-74.67M) over 32d | 3 months: -25.9% (-158.10M) over 90d
Shares outstanding: 41.23M | fund size: 452.44M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Airline Stocks In 2027: The Lower Oil Price Trade Is Overrated (NYSEARCA:USO)](https://seekingalpha.com/article/4978069-airline-stocks-in-2027-lower-oil-price-trade-is-overrated)  
  <sub>Seeking Alpha, 47 minutes ago</sub>  
  WTI has fallen nearly 30% since late October, but easing geopolitical risk alone is a weak basis for a long-term airline investment thesis.
- [Crude Oil Prices Today: What’s Driving WTI and What Investors Should Watch Next](https://finance.yahoo.com/energy/articles/crude-oil-prices-today-driving-142006172.html)  
  <sub>Yahoo Finance, 37 minutes ago</sub>  
  USO bounced 2% premarket, but crude sits near four-month lows as traders price a swing from shortage to surplus. ConocoPhillips feels every price drop: Q4...
- [Energy Carries Commodity ETFs in 2026 as Precious Metals Crash](https://www.google.com/goto?url=CAESmgEBxCJF1_54JoscFhCRS6NQVv3ST5bYPKms1QjU9rRDMnE6YexzQPsj6FgKtA3PkEuoZmRC1OddiPywfevaeWW7vI78NmLDWb7jAUisMbpyq1425H1UDNefX8bOQXb2-lz_H8mzJv8AFoN1xY8VYK8W9Z-wUoK_DBrDfMOVDyYatVvVnX3As_vVAO-RmKCFtSCN8pBd2YGP3yhM&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>ETF.com, 21 hours ago</sub>  
  Oil and tanker funds dominate the year's top performers, while silver, palladium and gold ETFs give back last year's gains.
- [Iran Orders Military To Break US Naval Blockade, Security Chief Warns: Steps 'Already Underway'](https://www.google.com/goto?url=CAESzgEBxCJF1x1E73o8dXuWT1SGhvL20cC3cCtioYDPhtjzPhqf13iHVug9NBs6H_uI-7nrPcq9_QXqLDtUAk9oCU38Xe4ytQfDEBuI8KY7DPidjNMgcNaNpDM7ss_6bjxMi6f7MYe9obCUySteYXcMeBivLvh1EqqaMdZfaOfQpYq5fRLXQTwHmNLofi4AN_z9HUL6h6fRXwFBdAlk7IdYZlO5MKhsgYczzEGy_MK7anXVxQES8UW8tm8K1ZT-_0zttUNl1Orx0LpZ7go4fD0wRw&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>Benzinga, 9 hours ago</sub>  
  Iran vows to break the U.S. naval blockade as tensions rise; a ship is struck near Oman, while oil prices climb.
- [U.S. crude stockpiles fell 1.4M barrels last week, API says (USO:NYSEARCA)](https://www.google.com/goto?url=CAESmwEBxCJF10mfSg1INUjQDzB20ujtzanYRh3razS6tW7vEhvRc3mygds2VMsBvPQShxydCrGNnUghIgxxmc7tmKfl_aZzAiEFDpQrNYeY6kUai_pL7gy9eADCcA26EORnwT3BMGsVTjXPu2zcUCEV1PcxB5TEDyAB1KaaaLjzhvqs5Bv9b1C0n7m9w7ZLrNG7kQs2aSg6E1RDbmMa8g&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The American Petroleum Institute reportedly shows a surprise draw of 1.43M barrels of oil in US commercial stockpiles for the week ending December 11.
- [Midweek Oil Wrap: Brent Tumbles Below $85 On Supply Concerns, US Strategic Petroleum Reserve Hits 44-Year Low, Analyst Price Targets On Top Companies](https://www.google.com/goto?url=CAESjgIBxCJF1y1eaQykmO3USJ33yCVsbMeV-rbfbEDYXIeafUn4dr7HFNrFsSIbpUpRsBl3T0n4y6L96TMuJMmUE3UvHr3X3G81jM1gMmmVjtWIiDdweQP6qpeppYQYtWNtnFM4Ghq_FIlqibdQ9c4Y5yocVfWNQbuTGneBJiVLsBD2yR_CKucIXISfNpjzbtSI4aA5LbbiUi-T3u-OLk92uHWI3Kq8bfD_DJyDKNYfnWiToswfZDGhUqzXthoiI6VYO-uybHoKsx8rQpxQNIepiNtn7JAxyxHzWIpmuNIx1u9KXd33z7_WdkkcnMnk4X4odjVk5I4z6pCENqLdHL2mv5QnlgEElBP2Li3XTc9XOnE&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>Stocktwits, 9 hours ago</sub>  
  Brent crude, the global oil benchmark, settled down 1.9% to $83.17 a barrel on Tuesday, marking its lowest close in four months amid growing supply...
- [Crude oil slides to four-month lows as global oversupply concerns outweigh Hormuz risks](https://www.google.com/goto?url=CAESuQEBxCJF18QR8oiZdYPdZxUHNUVRhm9qAm-pdxfRER0WOdBhy6HWTrkIEe6tbtFEJ2tmXVhkuTugd8uREmiYT7sY_m8E6D49AnuaxconTjv7NUA9cETX3dM7T7pWW09JccjNFqudNtPkdzLigRqTZawumK2c0MlDwYzICGj9sr0v1t6v-zQ0_gPiaC99yM2EKPUxxl5OphVUTACXNTa3Hq-OCXJSRK2ECSrs6lTtM4vZh7zd1WUZfbJgKQ&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>Seeking Alpha, 15 hours ago</sub>  
  Crude oil futures fell to their lowest levels since early August as evidence builds that oil continues to flow through the Strait of Hormuz despite Iranian...
- [Gasoline Prices Down For 12th Straight Week](https://www.google.com/goto?url=CAESrAEBxCJF19QBQiDE2cGR5Q4_Ii94cqUBnY4Kf91qvtvZpz-svEqWYKcQsdtQYLiCj6Bj5E96IPYqbIxzFXSSmuEnM_OHSGj4YYT59EW2Z4GpV7Xr4pkDyBrmjlOnzM7bZTJltX_ukS1Nd3Op3V94ZDdjeXQX4yRz_Rvgz07HD6tS9Daa7Vjo5a4lhij421UwKfjuposJ7PVc9HNAVLM_iB5W17hZf9IS6-rgj8-g&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  As of December 14th, the national average for regular gasoline is $3.39 per gallon and premium is $4.42.
- [Tankers returning to Hormuz oil transfer hubs despite attack risks - Bloomberg (CL1:COM:Commodity)](https://www.google.com/goto?url=CAESxAEBxCJF19NRBYi5y-13XQDuuzFrYw1UuIt8zC_Ad-LnHXv3dcXky17Zi4l-Abym-xzsgwwLFy3DFC4LS2tjsJQKx1n4-dQ0HGcYOD_DbBuv8Xq625GI0A8Z4IO3eXFU5jWVCpLMXF4Ov8I6czcjh-N4AcAb5-aAyGhAFYvAetsgfshH1iWxfgcUXARX5L28RtfLN3EGKcmoMQmBTbqXOioiERtvzNIGt7Awhis3-zQhG9C2BNKFH1W_hS7CBHLE75zYoM1Y&gsessionid=ClrxyGLqfWGF-8BMfhyfZrooefIy6U31D2ABZDA7HX__3J6ByhkpZg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  At least four tankers head back to Gulf of Oman oil-transfer hubs despite attack risks, with two switching from Fujairah to Sohar, Bloomberg reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 130.36 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 136.40 (-4.4%), 50d 146.92 (-11.3%), 200d 133.95 (-2.7%); 50d above 200d
Momentum: RSI(14) 38.7 | MACD -4.354 vs signal -3.768 (histogram -0.586)
Returns: 1d +2.3% | 5d -5.0% | 1m -6.9% | 3m -16.1%
52-week range: 66.17 - 169.53 (now 62.1% of the way up)
Volatility: ATR(14) 4.36 (3.3% of price) | annualised 20d 41.0%
Volume: 0.14x the 20-day average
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
  Petrol: 223.2 million barrels, +4.4 on the week (a build), 63% percentile over 52 weeks
  Diesel: 112.7 million barrels, +5.9 on the week (a build), 67% percentile over 52 weeks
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 0.3% of open interest (1,859,819 contracts)
Change on the week: -1.0% of open interest
Crowding: 12% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +4.8% (89.30M) over 7d | 1 month: +10.9% (190.31M) over 32d | 3 months: +21.9% (347.56M) over 90d
Shares outstanding: 14.82M | fund size: 1.93B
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
US Treasury yields: 3-month 4.28% (+0.03 on the week) | 5-year 4.69% (-0.08 on the week) | 10-year 4.87% (-0.07 on the week) | 30-year 5.28% (-0.03 on the week)
Yield curve, 10-year minus 3-month: +0.59 points -- upward sloping (normal)
US dollar index: 106.26 (+1.61 on the week)
Volatility (VIX): 24.59 (+3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.72% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.14 (bar of 2026-12-16), from 502 daily bars
Trend: vs 20d SMA 21.08 (-4.4%), 50d 22.14 (-9.0%), 200d 23.59 (-14.6%); 50d below 200d
Momentum: RSI(14) 27.0 | MACD -0.528 vs signal -0.484 (histogram -0.044)
Returns: 1d -1.1% | 5d -2.3% | 1m -6.8% | 3m -23.2%
52-week range: 19.88 - 28.00 (now 3.2% of the way up)
Volatility: ATR(14) 0.35 (1.7% of price) | annualised 20d 18.1%
Volume: 0.07x the 20-day average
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
Cost of holding this fund instead of wheat itself: -7.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -23.2%, commodity -23.7%, gap +0.5% | 6 months: fund -13.2%, commodity -9.5%, gap -3.7% | 12 months: fund -0.5%, commodity +6.5%, gap -7.0%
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
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-12-08, published the following Friday)
Large speculators: net short 15.0% of open interest (512,442 contracts)
Change on the week: +2.4% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +4.1% (8.23M) over 7d | 1 month: -4.1% (-8.88M) over 32d | 3 months: -24.9% (-69.64M) over 90d
Shares outstanding: 10.41M | fund size: 209.75M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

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

