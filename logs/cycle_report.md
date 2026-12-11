# Daily report

**11 Dec 2026, 17:03 Israel time (15:03 UTC)** · 80 names checked · 0 traded · 67 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 8 | 8 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 4 | 37 |
| Commodities | 9 | 0 | 1 | 8 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Elbit Systems (ESLT) · Company | **Sold part.** Sold 2 of 7 shares at +1.01R, 5 still held. Stop-loss raised 703.44 → 719.88. |
| Microsoft (MSFT) · Company | **Sold part.** Sold 3 of 10 shares at +1.02R, 7 still held. Stop-loss raised 484.11 → 470.84. |
| HDFC Bank (HDB) · Company | **Stop raised.** At +5.17R, following the price. Stop-loss raised 27.44 → 27.46. |
| Nvidia (NVDA) · Company | **Stop raised.** At +0.25R, following the price. Stop-loss raised 152.62 → 144.59. |
| Royal Bank of Canada (RY) · Company | **Stop raised.** At +0.95R, following the price. Stop-loss raised 193.52 → 189.15. |
| Oil (USO) · Commodity | **Stop raised.** At +0.97R, following the price. Stop-loss raised 145.06 → 137.92. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.63R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** -0.28R, holding 2 shares. Stop-loss 1223.31. |
| India (INDA) · Sector or country | **Holding.** -0.43R, holding 2 shares. Stop-loss 53.73. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.76R, holding 97 shares. Stop-loss 70.73. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.23R, holding 5 shares. Stop-loss 39.99. |
| Procter & Gamble (PG) · Company | **Holding.** +2.11R, holding 2 shares. Stop-loss 171.94. |
| US media and communication (XLC) · Sector or country | **Holding.** +1.12R, holding 44 shares. Stop-loss 106.95. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Why is ASML stock sliding today?](https://www.investing.com/news/stock-market-news/why-is-asml-stock-sliding-today-93CH-5081415)  
  <sub>Investing.com, 5 hours ago</sub>  
  Investing.com -- ASML Holding NV shares fell 3.1% to trade at €1,148.4 during Friday's session, pulled lower by a convergence of geopolitical...
- [ASML vs. Dell Technologies: Which Tech Stock Is a Better Buy for 2027?](https://www.nasdaq.com/articles/asml-vs-dell-technologies-which-tech-stock-better-buy-2027)  
  <sub>Nasdaq, 17 hours ago</sub>  
  ASML builds the lithography systems chipmakers worldwide rely on, with a net margin of about 34.1% over the past 12 months. Dell Technologies grew revenue...
- [ASML (ASML) Registers a Bigger Fall Than the Market: Important Facts to Note](https://www.google.com/goto?url=CAESmwEBxCJF149IJ0Ytv7HxWQnvvp8e-T_sn7rlh6zgPUfFFWWb3Coo0traOjTpQEJOAeFJyx7J5vE_7CrnY_2a8e7xH_QEkIabdX3hrWyBAz6CWplhlkWKUjoDcM3NgObKruQEbwetOUo9rYc-YCKGraDg3EdgdUqc6RXm4wXL7K4gngURVrFaN47TdR_btFsi46GSq1gFRL2jaxOyuw&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  ASML (ASML) closed the most recent trading day at $1,246.35, moving -4.8% from the previous trading session. The stock's performance was behind the S&P...
- [ASML Jan 2027 1365.000 call (ASML270108C01365000) Stock Historical Prices & Data - Yahoo Finance](https://www.google.com/goto?url=CAESegHEIkXXkYEl1VoSk0hqDF70CdvVXb2ENaHINp-Nco8umWg5cYrJeMUgVzCQuMrJLh-6s39Gpi40I2Blv1s4ONufXTgP-aVi9ib28yY44XewOxZEMz5HaywIh6SNcH-zcgpsz_GBseKBAso3mO6uTH7RYMld-6xaEFgN&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Discover historical prices for ASML270108C01365000 stock on Yahoo Finance. View daily, weekly or monthly format back to when ASML Jan 2027 1365.000 call...
- [Can ASML Holding (ENXTAM:ASML) Stay Pricey If China Curbs Bite?](https://www.google.com/goto?url=CAESyAEBxCJF12R4B4REc3H4wtskpAdoo9O637IklD8MnxLaViT6eKJX5m2LTdoe_U4I2bKDb3qmfuvDIaqDPNBFywp7QNPK275Kt_utJchKBvq8sCAScjzAJjteXy9kEWIiQFfEY7-n0jRUqTjmVj3hvbySk16ijsmOsl4dWQsqcGTscVCLHeoyna5DTQ68GjA_t_u--Ibh0yndmOr_-X7wYDL7iDSbUy9zmgb7DH1UM0esvpIcMp2YT_LyvTN-HhckBEmw3TtctxBOTQ&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>Simply Wall St, 13 hours ago</sub>  
  ASML Holding has delivered a powerful multi year run in the share price, and recent volatility around export controls and AI related demand has sharpened...
- [Samsung, SK hynix and ASML Head the List at Vanguard FTSE Developed All Cap ex North America Index ETF (TSX:VIU)](https://www.google.com/goto?url=CAES1gEBxCJF14DOGP6RCFhE-J4e-uQbtdOUwzE2QgAahc5-ymxKv5jT5cBAKfgcp7gX-m3MGylI2j5lRsoRSPe1CIuTQ4kHLoCtzv_fgcD4RbL5zVmsIxAHVerBabwISRJxBJxpty5uk-keP7nXOgPzz50ummVsy98BWd87q4Rfy_7O9Mrxj03fp2E1ExFOqcngB4ceOYXygOoYUenOyrY9ymaqq0vMpCjQ2tWwQ9sJw8t5rZB5hxVBOfChJpio4nEu4XcMBxTqrTWzfVRiTEkEN_sx210c95PX&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>kalkine.ca, 5 hours ago</sub>  
  Samsung, SK hynix and ASML Head the List at Vanguard FTSE Developed All Cap ex North America Index ETF (TSX:VIU)
- [ASML Holding NV Stock (ASML) Moved Down by 3.62% on Dec 10: Facts Behind the Movement](https://www.google.com/goto?url=CAESjgEBxCJF1_AZS_sjquX45sr2KLgxwk5r97Io10gE2ImPALoZr27s9e8M_MoOG2W4DTdN5mAnN7z3rVraXlpwglsRyyKeOc2jUDMRmPE22GXgViqu1dehSF0erPTE_yiA1egiUstNOcs5ltV1NWmEn1yWKdeZ3BUz97XIGCKhyveHN06-cZSDTvRWMP2Ufrzn&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>TradingKey, 20 hours ago</sub>  
  ASML shares fell due to semiconductor capital expenditure uncertainty and export restrictions. Technical indicators show ASML in neutral condition with an...
- [ASML Dec 2026 1070.000 call (ASML261211C01070000) stock historical prices and data](https://www.google.com/goto?url=CAESegHEIkXXZwS2CagAIxwHGMslBcnpsMRsRlo-KtiZdazZTwoalNqp4I_SqaKurvSi-RtfayuMuxy6MuElm7nCBYxJ4cbVHZ_Q3mW7nBGjCaIWDknnj84eXPekf1XMd4-gOYTttOqh5tqQXADz6UDUW29oa6C_vMQ3MGvR&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Discover historical prices for ASML261211C01070000 stock on Yahoo Finance. View daily, weekly or monthly formats back to when ASML Dec 2026 1070.000 call...
- [ASML Dec 2026 1250.000 call (ASML261211C01250000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdQHEIkXXbo0TYK-H7lD9zfh78xXgLGqGzKXcVL3aT4GNqFk2RrLTng-9krGidDtjACAqwvdkeQF2684sqJaT7U2_ja0nfCE9lHhufT9dLh5atvwEzlClW_F0WLCub6OtKUik21qqPtsL8GNBGw9X-UdICciBFg&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1250.000 call (ASML261211C01250000), analyze all the data with a huge range of indicators.
- [ASML Dec 2026 1020.000 call (ASML261211C01020000) stock historical prices and data](https://www.google.com/goto?url=CAESegHEIkXXkBtsM0e0Y8u3Tq7uO9O07n3_YT1XLjz-pLz3Kag42Ukxs5om3fTi3NJ-spUKdKcS_hcj22XSxuHB_Yn3kJnw7pwQqDLkFfy96spNwswrrB_3En3lLTChrnpH6HoVzIJYvCfF-pDJHjIY3-Ek4hMsnuwwpLK6&gsessionid=ZQWApGSmYz2u9gfB4m_Pr6-_SOL5fYkkt5auSqU-quDVz0ZUENrYCQ)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Discover historical prices for ASML261211C01020000 stock on Yahoo Finance. View daily, weekly or monthly formats back to when ASML Dec 2026 1020.000 call...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,265.31 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 1,339.39 (-5.5%), 50d 1,514.95 (-16.5%), 200d 1,592.45 (-20.5%); 50d below 200d
Momentum: RSI(14) 37.5 | MACD -62.093 vs signal -65.029 (histogram 2.937)
Returns: 1d +1.5% | 5d -4.4% | 1m -17.5% | 3m -19.7%
52-week range: 1,015.43 - 1,989.44 (now 25.7% of the way up)
Volatility: ATR(14) 58.20 (4.6% of price) | annualised 20d 57.3%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 487.67B
Valuation: trailing P/E 31.23 | forward P/E 19.77 | P/B 1,086.46 | PEG n/a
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
Price target: mean 2,067.10 (+63.4% vs last close), range 835.92 - 2,840.16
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

- [Caterpillar Stock Falls Nearly 8% On An AI Pause. Its Power Line Is Nearly 17% Of Sales.](https://www.trefis.com/stock/cat/articles/633765/caterpillar-stock-falls-6-on-an-ai-pause-its-power-line-is-17-of-sales/2026-12-11)  
  <sub>Trefis, 7 hours ago</sub>  
  For questions about this article or underlying research, email help@trefis.com. Big story: AI Sales Jump 245%. Is Broadcom's Drop Overdone?
- [Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears](https://www.bloomberg.com/news/articles/2026-12-10/caterpillar-shares-drop-as-nscale-pause-raises-ai-trade-fears)  
  <sub>Bloomberg, 17 hours ago</sub>  
  Caterpillar Inc. shares tumbled Thursday after a data center developer paused construction on a West Virginia project, raising fresh doubts about the...
- [CAT stock falls amid analyst scrutiny on AI data center growth](https://www.google.com/goto?url=CAESsAEBxCJF16-nQ3n5fy29qG1Vz72TzqshPrBvYYZWUIes6RYjuh03B_i3SYZi48H2wy0mPpG1MzTZmWcNuK2sMqr_c2TEAeTvc3wEKnD6DPEYiMl8IKgGuUKghsp9rNHuBHbcz7RDl8LHFDxo7pqHUDWN3uLRNNaCuykqJ_kFA4bvAWHm6wzkWpgLnaCYaa3FXxGFxAkBeYYNIUShLa5Qng7JYw0fHOwlXI3AtyZ-CzkFXg&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>StreetInsider, 24 hours ago</sub>  
  Caterpillar shares fell 4.6% in morning trading Thursday, with the stock changing hands at $548.50, as two separate analyst notes raised questions about how...
- [Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns](https://www.google.com/goto?url=CAEShgEBxCJF10VskydRwGAHhkCrG0QsjfB7Sf_I__KKbGFlm01P3UrVUMXu55QJcdldLm8Lb6F1Vyn_-9c24BVHfIRUIPQuEru1ECIu76Wdx4qWuCsvzqyvuos3Z_Yt5jUFzP6wF3mYyBdjxvs44bL9pfgbu2nPCVvgnakyMGdVDi2NwEU9gHKmJA&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>Stocks Down Under, 16 hours ago</sub>  
  Caterpillar (CAT) stock falls 7.8% as a data centre delay raises concerns over a US$45 billion Anthropic deal and future AI infrastructure spending.
- [CAT Stock In Focus: Wells Fargo Flags Monarch Project Financing Risks, Barclays Sees Potential Backlog Impact](https://www.google.com/goto?url=CAES5QEBxCJF16g6VQ54xDhNCHWGcdmrTfcUps0VUKhHAqn3znVUl5CWVdQfoOhT9N4dh8n-NtFRsvMflpecarw9LCFKCdZEyy4GaFzpdi5T94Xb1AUI1Kv53YQZIgDEx0ElPRMkcnnXsDdoU_-w45o2qn6MklLgrMQd6k_GJp1NQMR0I4bAQkfZOcxE3TzXrHmnfGDlSRDzLRNTx6dEEAIOyS7-HKxrRDMbeTWoA_jKoJiWU7_4TygJpgJXSX9sOnqXXzRTWAa3iYedZ6VEeWJUcBa40yYL0DWYusexXDhu7KdEeMpvje2U&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>TradingView, 21 hours ago</sub>  
  Caterpillar Inc. (CAT) shares drew investor attention on Thursday after Wells Fargo flagged financing-related execution risks at Nscale's Monarch Compute...
- [Caterpillar’s stock weighs down the Dow and shows that AI pressures extend far beyond tech](https://www.google.com/goto?url=CAESxQEBxCJF1xy5QqC4D69DbYacbPmhHG9Vv4UbiEfHIsKB9dcoJBOvqdIKVFzuQDSYAAf_hUKLlGr-CDJ9419wJ6m3ZVqqKOC2f0FkG1bT94tDMMzSliIMxWv_-0bi9Fs-Xr0UK8a4cX1cyv8CrJM3PxJR7hE6OY8L73X73izyb576dGfefui8fDfkR3cXA1xtgFHqRLPrm0jIEtLAAFtVPq78G8x1mmAQjSu1rwnltkx3vLS3dB_cTtT-cd9DjIGPj1EQ2JbYVw&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>MarketWatch, 17 hours ago</sub>  
  A pause in the construction a $44.6 billion data center in West Virginia, caused by financing delays, hit Caterpillar's stock hard on Thursday.
- [Caterpillar stock slides after data center developer halted construction on financing woes](https://www.google.com/goto?url=CAEShgEBxCJF11k81DnWi3P5gifMuHgboJrpjqULp95sBpYE7cPVkqhXQDKF9YMKU68I6R-_dZkyIl8a-VCGnmxjR1XtAC5tcb7NzB5IfKAU001uNCUljBNY_qtBOFO3zOtYom75Snhw_7vGfM_xafy599Z-0Z3MoXejAIgaqF16RX_x0Ez6SwHW3A&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>Quartz, 20 hours ago</sub>  
  Caterpillar $CAT stock slid by up to 6.8% during Thursday trading after Nscale paused construction at its Monarch Compute Campus in West Virginia,...
- [Why Caterpillar stock is falling today](https://www.google.com/goto?url=CAESnQEBxCJF1yrl8GDIB60L4zJef-t_6xehVFt2CTQ7VMtHhz6dMjCfuW7pNUsDpDgPSsWKMKNY8mh83ZITYyOMHh5EviJaCjy0-e8-OrHMqXZeY3kNIzMa2tpyi8CzeuyIjAW_bi1TePuhrvMUskI-M_wNBdTVLvEijP_g8W9-dSy8P9BKtCmRTVnRgnd9RjpenlYmTGmpN1nRfvezeG6Q&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>StockStory, 6 hours ago</sub>  
  What happened? Shares of construction equipment company Caterpillar (NYSE:CAT) fell 7.3% in the afternoon session after Nscale paused work on a West...
- [Nscale’s Data-Center Pause Spreads the AI Pain](https://www.google.com/goto?url=CAESmQEBxCJF1xf8aISsufl0fbevTrqEXcXlJJUdWQqVfM7OWjjty2JNfZiQxpDl54fYQWK742nkraAkqJnVmAa877za8cUZFZChVStmtiWrgOoz7W2HPwEVKI8WDSgSmVLl0Eepe1tNsCisGwlRQNgrHmR1Jjfk_STfX8-J4YoRuLkM6hM218ih6tHhtE4MTDZj1IF4QGphj_pbDgs&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>Barron's, 16 hours ago</sub>  
  Nscale put a data-center project on hold, and companies in construction, machinery, energy, and even aerospace were caught in the fallout.
- [Caterpillar (CAT) Pulled back Amid AI Infrastructure Pacing Scrutiny](https://www.google.com/goto?url=CAESnQEBxCJF17vYA30ujG7Gyjj9PGz1M2v2xfEBOWhG8o_PNYptL9uArWdbzgcUKD67fnRasDRnN03h_2dyZ4GkD6sRYQPIyV9Pc2dchvPiB92ILhZXe39ad3uBBiz_WqLwNXdF1FdE4srjPPhop-Ad3WlKRAWLj2Tp-eqmALbxcSmA_sHcTLdo_TzPFtApK7KIQo6ElLGHBX33t9PNMLBr&gsessionid=BfnkpKdEuN-SHlsaZNKH3nYMb1iT-KLO6dSBu0ozEM7VCJ8RSetw3w)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  Aristotle Capital Management, LLC, an investment management company, released its “Value Equity Strategy” fourth-quarter 2025 investor letter.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 531.10 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 561.77 (-5.5%), 50d 645.86 (-17.8%), 200d 790.50 (-32.8%); 50d below 200d
Momentum: RSI(14) 36.2 | MACD -22.691 vs signal -25.688 (histogram 2.997)
Returns: 1d +0.2% | 5d -9.4% | 1m -11.7% | 3m -32.3%
52-week range: 510.45 - 1,064.90 (now 3.7% of the way up)
Volatility: ATR(14) 24.69 (4.6% of price) | annualised 20d 54.6%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 243.03B
Valuation: trailing P/E 20.84 | forward P/E 16.52 | P/B 11.31 | PEG n/a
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
Consensus: buy (mean 1.93 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 2 strong buy, 15 buy, 10 hold, 1 sell, 0 strong sell
Price target: mean 802.84 (+51.2% vs last close), range 575.00 - 1,027.00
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

- [Elbit Systems Ltd. (ESLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 3.87% · 2.98% · -6.93% · 31.64% · 52.22% · 378.05% · 18,955.00%. Key Events. Baseline. Advanced Chart. Loading chart for...
- [(ESLT) Price Dynamics and Execution-Aware Positioning](https://news.stocktradersdaily.com/news_release/132/ESLT_Price_Dynamics_and_Execution-Aware_Positioning_121026062201_1796944921.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Elbit Systems Ltd. (ESLT) movements set the tone for institutional models. (ESLT) Price Dynamics and Execution-Aware Positioning.
- [Sibanye Stillwater (SBSW) Stock Plunges in Thursday Rout](https://www.google.com/goto?url=CAESoQEBxCJF10YaWBKBb9ab1T97iJyJmizFNkbdxPVrUTCQSLZkWgu0T3D8OZfcMjD7t7pyLiv6vUGpS-3yMZSKqoBB1QggXWu0OBUoOMQ2ceW5OMGUv-Gj0QhywCgczTOrDJsoMwMHx_3jTkE_N5UL6iuqRUlNIjDaJoQv5PrswoWOLkPQqoEqHfAesvLhTcsc1TKFPVGiroDk06Nt-EDiy_MT3g&gsessionid=H_CiaYf1TDTlIL8-TdzzqdU7GtfPSwVlWAVd8RVUUergckuT-a6egQ)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  Sibanye Stillwater Ltd. (NYSE:SBSW) is one of the 10 Stocks Bearing the Brunt of Wall Street's Sell-Off. Sibanye Stillwater dropped its share price by 11.32...
- [Thu: Ormat continues slide](https://www.google.com/goto?url=CAESggEBxCJF14b8JJjV7L4NVnrdF6TobAVeNrx6OHTXEP3W5AqqwXm8Z0B13d3feZtL7JjgBo27II1ECO3QBTbKu88SP57BEzabVxfYpi_IArojXv1w4UfvOCfoRbofW4DKit3zh9YniMKFNtDKly9hmaCieSHLtAUYCY_U2nGT7qIepBfl&gsessionid=H_CiaYf1TDTlIL8-TdzzqdU7GtfPSwVlWAVd8RVUUergckuT-a6egQ)  
  <sub>Globes - Israel Business News, 22 hours ago</sub>  
  As the market fell today, Ormat continued to decline after announcing a stock offering earlier this week, which raised concerns among investors about...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 762.43 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 707.87 (+7.7%), 50d 717.41 (+6.3%), 200d 785.60 (-2.9%); 50d below 200d
Momentum: RSI(14) 60.8 | MACD 10.419 vs signal 1.505 (histogram 8.914)
Returns: 1d +0.0% | 5d +3.9% | 1m +5.1% | 3m +5.2%
52-week range: 510.57 - 1,014.33 (now 50.0% of the way up)
Volatility: ATR(14) 21.28 (2.8% of price) | annualised 20d 41.4%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 35.74B
Valuation: trailing P/E 52.33 | forward P/E 37.43 | P/B 7.82 | PEG n/a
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
Price target: mean 837.33 (+9.8% vs last close), range 739.00 - 935.00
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

- [Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis](https://www.investors.com/news/technology/alphabet-googl-stock-quotes-company-news-google-stock-chart-analysis/)  
  <sub>Investor's Business Daily, 21 hours ago</sub>  
  Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis · IBD Staff · Updated 12:28 PM ET 12/10/2026. Alphabet Cl A (GOOGL).
- [Is Alphabet (GOOGL) Fully Valued After Its MIT Quantum Deal And Gemini Push?](https://finance.yahoo.com/markets/stocks/articles/alphabet-googl-fully-valued-mit-191008279.html)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  Alphabet (GOOGL) has moved its quantum ambitions into paying-customer territory by signing a multiyear deal to install and run an on-site quantum computer...
- [5. Why Google’s First Commercial Quantum Deal Won’t Move Alphabet Stock](https://www.google.com/goto?url=CAEShgEBxCJF1_c1gft7nd2ENmTcu4Ygs8ld6DF7bDYUP0VUPG5Wc0kcJG11sOEYBS4QfmTWiyGXdd9lxpFXcin3jnEQf-8kJvKnkswtP56m2EtkDvU_rbxh0fatZyaIFANgLrfp3D69E36qj3iEAhOfMBjRkQElKBQVI9sbMzGg10RqcrGuQ6_X-Q&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>Barron's, 23 hours ago</sub>  
  For years, Google's quantum computing effort operated quietly behind closed doors, largely confined to the tech giant's own laboratories.
- [Warren Buffett's Successor, Greg Abel, Has 61% of Berkshire Hathaway's $355 Billion Portfolio Invested in 5 Time-Tested Stocks](https://www.google.com/goto?url=CAESigIBxCJF14GOoAsUkinBzJOacyh8DfGxnG9pR5sqbBD03zM5i7pXjAEDZuRQb_E-kwBh5q9i_1bqrIbTY1ztc2nD89lsXOLq9aXrqYnyhvgixPQ0jZHvjbSvgOEVfRTWKhtj61Z6kHa7-Qv6lXDdnLqmvMpqYYwcag4XFbXNOYc3ZFHwH2MJFUjyBDMsZFca357rse-vSqRSKYxlB0LsVLXD_vRSUzLs2_trt4lYiENPY8dlnb4vc8sRsoDonwBYZ86ctv8rkURbUXbaBv_m9E1sPNiK3W7KyKsUIb4zkeTT-oxLJrP4ZKFnvIlD47jBDi10C19TEv7ke7ksBHvfDRWCDW6q-im4UrxjNA&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [Meta Stock Down with European Legal Setbacks, New Google Smart Glasses Threat](https://www.google.com/goto?url=CAESvQEBxCJF13GMms5G0deZm2yccmhvjRk0u4gRligtT2lp-PB01Jbx-YZ3tvv1Mfme15LeqndnRF6ak2DSZ2R9GiYqWp1Z5yIdvLSGbdHFLX-uHi8ZqXTnch1Vkvshe0LdrwnVK3eluqCBTcFhng7o6CeFriJxA9VsxZgim7Ym07pIaQsQCnWB8kNxoThhgTwl819fSjTkjkJgBTnKtAmAQgM2xkY8Wp1ImMhIvI6MFH46ZNc-txaoe4WufnrDkEE&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>Benzinga, 21 hours ago</sub>  
  Meta stock is down Thursday during a broader market sell-off, EU court setbacks, and new Google-Samsung smart glasses competition. Here is what to know.
- [Alphabet (GOOGL) Falls More Steeply Than Broader Market: What Investors Need to Know](https://www.google.com/goto?url=CAESnQEBxCJF16QBBOxvXHVhjttzhDTm8O3_3rcz74iKgY1fgetzcLuLfpCwJh7XDTIVXeRWxq0x-lLOqfLM4aJCDqI3lQ2wuHGYgEblDI9ITJZ3QUVkegmiJc-nG3cqyehB3_ZQ_2DycshrdprDSvXIoQBlCshLTQIs8H9AkVg94Kfpl96mWHHtAB4LQD1irULS8S2R10RIN9PoxLePqa5Q&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  In the closing of the recent trading day, Alphabet (GOOGL) stood at $271.98, denoting a -3.74% move from the preceding trading day.
- [Alphabet (GOOGL) Faces Employee Backlash Over Its AI Weapons Policy](https://www.google.com/goto?url=CAESuAEBxCJF19yKd4wO8j9vE4Pz-bENKhQJivIYHm48jH4fTHbGozdgQrdBF0LZytpyROheZ8rPW6rmuBrqXoJtKVTg__Pa_EfwurW3dTe3TL8ojRX1wV8tkmrMcQXTlkYHva5bbSH-CGO8bXq3paE5K_gquArM_C_LFCzyV_cImSt2BhwqXjYgp9Wfe1MduDCR3_m91y3V5_wubZw3Pb2znJLwWsaT8hSQ3StJezJmwDvRFhiJdbzw-IQW&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  Alphabet (NasdaqGS:GOOGL) is facing internal criticism after a senior Google engineer resigned over changes to its AI weapons policy.
- [Analysts Bullish on Alphabet but GOOG Stock Risks Main Support as SEC Tokenization Concerns Emerge](https://www.google.com/goto?url=CAESyQEBxCJF12HD8IGBuYMjS7UdENMDNXPyze4bJgJPi0djALjt_-4XqHjS4VuAhLTdK3RUUN-pALyt6SbatM8zWn_PbxV80XhnJm0CM33irj4xZiPPrjyMwYVxYAJqAJ3UEVDwGNpWXUrMI9r1Y8g-40zFq9jQF68EyBiLLbv2m6UCC7GD1n5PTBFjGpR0AQ-cQ9BlwyKmkUzeFh6Lw9v0vAO0a53KKtrbgh470ww5Y-jbGU9IaOfD4qUa3QDlKxs87vXY8gRoBtSsiuI&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>FXLeaders, 10 hours ago</sub>  
  Alphabet stock GOOGL retreated below $270 after failing twice to hold above $300, as hawkish Fed projections, rising infrastructure costs and concerns about...
- [Anthropic IPO: Impact on Amazon, Google & Nvidia Stocks](https://www.google.com/goto?url=CAESnwEBxCJF19j_Dx092d6AKgyiLKWiEvs5HORqRmJK_FRAXmccy7JuMC_UxJ4rGDajV098RQqvqjy6sRySb7AqxY9wCgcf8MhD38WBeOSQhpi67_-AeXzCGyMvz321CXpx4zbBLAqF1lzXJVob7V2G7h28Skrw4QtXUOZUZGhZWLAgjXTK_9RznJd43wTFgZZCTWrDgKoWf8hnvviuT2zeZQY&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>www.equiti.com, 23 hours ago</sub>  
  How does the Anthropic IPO affect Amazon stock? Amazon's Anthropic investment could be worth approximately $272 billion at the proposed IPO price of $78 per...
- [Alphabet Inc. (GOOG) Dips More Than Broader Market: What You Should Know](https://www.google.com/goto?url=CAESlwEBxCJF14oSOhwx2Y_vaO24GLf4yPbaKKYBJq2pNcIUanw_sDGN07HF2PUmhZF00rm6qHkGlJ7uNN5rjjoFwvoVxOw0cT51jIHkOpGgOzR5Gsi-x0WNlyKd6kGGwEmQPitxI7DVzsZ3PZrac3967UcoAcuTCB_FUGDNtWylH3AOLBnkT0uObLITb0ZRXsWWJGABXVpjuIa1&gsessionid=zwawWWwIFBvLx42pmgeKPO_l1FGRSkZDBQ7INI95INRHLFNr-g1hmQ)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  In the latest close session, Alphabet Inc. (GOOG) was down 3.64% at $268.46. The stock fell short of the S&P 500, which registered a loss of 2.91% for the...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 266.36 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 282.32 (-5.7%), 50d 305.02 (-12.7%), 200d 335.02 (-20.5%); 50d below 200d
Momentum: RSI(14) 36.0 | MACD -6.459 vs signal -6.422 (histogram -0.037)
Returns: 1d -2.1% | 5d -6.7% | 1m -9.2% | 3m -23.8%
52-week range: 265.29 - 402.62 (now 0.8% of the way up)
Volatility: ATR(14) 10.07 (3.8% of price) | annualised 20d 47.4%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.27T
Valuation: trailing P/E 14.06 | forward P/E 17.29 | P/B 4.97 | PEG n/a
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
Consensus: strong_buy (mean 1.42 on a 1=strong buy to 5=strong sell scale, 55 analysts)
Ratings: 11 strong buy, 42 buy, 7 hold, 0 sell, 0 strong sell
Price target: mean 392.16 (+47.2% vs last close), range 300.00 - 500.00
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

- [HDFC Bank Limited (HDB) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/HDB/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  HDFC Bank Limited (HDB) · -3.11% · 6.77% · 19.57% · -23.87% · -21.68% · -15.09% · 3,726.21%. Key events. Baseline. Advanced chart. Loading...
- [HDBank plans to increase its capital by nearly VND 9,800 billion; 5 foreign funds are about to acquire 5.47% of its shares.](https://www.vietnam.vn/en/hdbank-len-ke-hoach-tang-von-gan-9-800-ty-dong-5-quy-ngoai-sap-nam-5-47-von)  
  <sub>Vietnam.vn, 4 hours ago</sub>  
  HDBank plans to issue nearly 977 million shares through the conversion of $165 million in bonds and a private placement, expected to raise its charter...
- [HDB Financial Services Allots 132,700 NCDs in Private Placement](https://www.google.com/goto?url=CAESrQEBxCJF11Dw1PtweV-6ocSD68DtufrLHPTqQ8p9-5Wv3WjDNywMJrn7sWEiATqHRplHNN_0YqUeKmdGBxFRKFxI1WoVISSofDv6M2a3iEcAeXfjLqNSy7jI3ycnTm7Q3cy-5vhJa5f-z9cgWZbRmdMUs4ewXh4_tA40cWYhxADMVQ3gI0NWs1g14uaFr819JcGPW2uRLkkBFBa9WFgIiaSl3H_vcFHhdt7c91HODQ&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>TipRanks, 15 hours ago</sub>  
  The latest announcement is out from HDB Financial Services Limited ( ($IN:HDBFS) ). HDB Financial Services allotted 132700 secured redeemable...
- [SEC Filings for Dec 10, 2026 - 10-K, 10-Q, 8-K Forms](https://www.google.com/goto?url=CAESdAHEIkXXl2K9X8fAJhCzcouk_q5x4tvz2RSseHhfCAjeaLC9Ft21ZZqek009968YF4-N3-RUdG04hA3x3aAIDbMTmOQnsemWU9AI1rlYTaKz_Ee8oxFf9kE084cIslKrLVQCezh8c7zXA7QNeD-QcXy99HyL&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>StockTitan, 17 hours ago</sub>  
  SEC filings for December 10, 2026 including 10-K annual reports, 10-Q quarterly reports, 8-K material events, and Form 4 insider trades.
- [Can Fibe IPO deliver long-term growth for high-risk investors?](https://www.google.com/goto?url=CAESwQEBxCJF13aZDVw2iQIUE5RgFx25taoMS3QfJ4B4AK1WZ9oCRc3u3_dwgouFv42hMyYYf-BQzCuuTwN2FJm-6XtsDveflmHVPhtKs9HcawICEl4U50EW4OK5WTM_8t1CKA14MYCSwOrHgu8wa9d24utFKNeAzcAKSTqNiiZ076EaGZWPRk_4jD-Mbe9XZt6G4wR-ZwYsnNJ8x1IbZFsNCSwvDzj6DlPsKbXHrGLozz0Xg0FuUdZAV8-HdJUU6dY_ECap&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>The Economic Times, 14 hours ago</sub>  
  Social Worth Technologies reported significant growth in revenue and profit through its Fibe digital lending platform. The company focuses on small-ticket...
- [From labs to HDB estates: Five things to know about Punggol’s Robot Precinct](https://www.google.com/goto?url=CAESpgEBxCJF1ygVgTZ8C5MtFpQ3o6JUtyFXJcl_iiSMUEa9Ny1tFNbj-SzLB47CYqIaY3qnoP_GVg2W4IIMTcwwdKnDn6M7-KgodCy4ueKThQ1D0Q5HdoCaLye7IaF8qitnK-scbDEQHt02VHhbuZ5GzvUt_DzZnDQG0lJJFVyWm3weVe4bPJIXtJKaWoaMf0v63fzhIGG875n7dMaiT4TeUcvMN6lwTVMc&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>联合早报, 10 hours ago</sub>  
  Can robots share lifts with people, navigate crowded corridors and move safely around children and older people? These seemingly simple questions highlight...
- [24-year-old woman found dead in Canberra flat just months after moving in, Singapore News](https://www.google.com/goto?url=CAESlwEBxCJF12NdmcMRWKoBNeDCCzwjsS2UPwJHju5QDi4lFi7OVKhO7SgBecbKnoHq_gQQef5b2Hc7Pib--ftedl3BOTqiD-7WImbrxhtlwZaeJ6LXAIHnDXg-nkpAdKgX_Xa-O3c50WRhNVi0BRGoRVMSs8HuFfr2Q62o39-Bvk49clskRKhy0pVOZqBh1ZxM5l4M3ejb-XJ6&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>AsiaOne.com, 15 hours ago</sub>  
  A 24-year-old woman was found dead in her rental flat in Canberra after neighbours had not seen her for nearly a week.In response to AsiaOne's queries,...
- [PNJ shares unexpectedly surged to the ceiling price amid pressure from diamond liquidity.](https://www.google.com/goto?url=CAESlgEBxCJF1xovA2Xpo_iZEQdAdJwtV4yKoUudUyYNvJrAt9FnhZdwJEPwRDo-LUMZqlrU7I2x8NVgA9BsEfH_YRIyQiv5kCpzV3oN2fkvAnXNoKe4SjpACR9zV09V8B9Y_Mq_ppLuDeoJW6IXl3PG3x69Ip6NVAem3KTU2shYAkn4cKLBSb4jjFe06aGXW_qG434lODFc0IM&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>Vietnam.vn, 3 hours ago</sub>  
  (Dan Tri Newspaper) - In today's session, capital continued to flow into many mid- and small-cap stocks. Notably, PNJ rose to its maximum limit,...
- [Guide To HDB’s Home Improvement Programme (HIP)](https://www.google.com/goto?url=CAESgAEBxCJF11Igw9jkJrck4chJBjmO3nixapx_0KfjkWIJMH5DUEJB5oqiUK3t1WRG6hlyIBx0Y3hdhyBgGzXM3TaqwBfNGompQs8WKsiSgqGzPxyhAgUnq5LPPjw4cnkV-9PufowHqdvYOUuOYVCOJWGM1SwsR7nljtqnFZeaVIJZcw&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>DollarsAndSense.sg, 20 hours ago</sub>  
  The Home Improvement Programme (HIP) is an upgrading programme for all HDB flats. Currently, HDB flats that are built up to 1997 are eligible.
- [HDFC Bank stock targets 16-18 lakh new credit cards over four months](https://www.google.com/goto?url=CAESvwEBxCJF18JmkGqenKfBmMFJF7DRTgTMd3s3OiFfHCN-ya6ABlFNrrT6A_NiZ0o2vjztcJ4LiX51r3Mw1dA-pN7LTu9wmZKEgniLoJ4OWyuTC6i7RWYSaOib2pAksY8OAMcYEDSx56gZI_7Y_QM_eBl6iHWhIBLWLEjWKleKXknqbLP0DZ1sydFpZR2JqioJKLj0wKH7MSOROFHsktx_6nX-l25LoOET5zIU5Di9WG9iLyVt0Y0YCsowu_Ix1sg-yg&gsessionid=ent_uJVGZPk0dA6mt1mukBkBRvi8P0q3yZzUWjl26WKEqNAyY8oXUw)  
  <sub>ad-hoc-news.de, 12 minutes ago</sub>  
  HDFC Bank stock is set to maintain its recent card-issuance pace. The plan keeps payments growth in focus for investors.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.86 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 27.70 (+4.2%), 50d 24.96 (+15.6%), 200d 24.93 (+15.8%); 50d above 200d
Momentum: RSI(14) 66.6 | MACD 1.019 vs signal 1.131 (histogram -0.111)
Returns: 1d +4.0% | 5d +0.8% | 1m +10.9% | 3m +26.1%
52-week range: 21.36 - 36.54 (now 49.4% of the way up)
Volatility: ATR(14) 0.67 (2.3% of price) | annualised 20d 29.2%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 148.48B
Valuation: trailing P/E 18.62 | forward P/E 20.07 | P/B 11.49 | PEG n/a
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
Price target: mean 31.80 (+10.2% vs last close), range 26.20 - 36.00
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

- [JPMorgan Chase: Preferred Yields Now Rival Common Stock Earnings Yields](https://seekingalpha.com/article/4976955-jpmorgan-chase-preferred-yields-now-rival-common-stock-earnings-yields)  
  <sub>Seeking Alpha, 12 hours ago</sub>  
  The bull case for JPMorgan Chase preferreds: Series MM yields nearly 7% at a roughly 40% discount to par, with JPM's 13.9% CET1 ratio.
- [JPM Dec 2026 307.500 put (JPM261224P00307500) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/JPM261224P00307500/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest JPM Dec 2026 307.500 put (JPM261224P00307500) stock quote, history, news and other vital information to help you with your stock trading and...
- [JPM: SEC Form FWP filed by JP Morgan Chase & Co.](https://www.google.com/goto?url=CAESiwEBxCJF1zC_HGb4T5I16VCTqr8AntV0d8XiuxNjnRmeqEX9G-aFN4y_xEJAueD8QNbByhjxLaLOM6xigdKL1d2Ju2kpPOcELBxYSiLAKO5LfB_Gm0e8NKtfZDizDekgRsSx11lSMxZpY_iHVk3COdczRnCDqgBoOJ5SsRjm7ILgY5LKDHqdoJZSrGsr&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>Quantisnow, 10 minutes ago</sub>  
  Market Linked Securities — Leveraged Upside Participation to a Cap and Fixed Percentage Buffered Downside. Principal at Risk Securities Linked to the S&P...
- [JPM Says Inflation Erodes Value of Life Insurers, Favors Resilient Insurance Stocks Such as AIA](https://www.google.com/goto?url=CAES1AEBxCJF15jhoJ11czDF7UezMMXC3AZ0HmYsjikbbUPN-Cow6ekgEPaQaWiZ0wGMFmnhkghaNnvLTDhOsgQ-MaHGxVgiXhrUvOlFVy8jVg1bQg3YFNsIL3JoGdsj3xSaXTJxZBk7Rg6DZ--1s3G8tUcsEjlHo9v9Vx1rtlEakKGMkNR-gkXcfB5wnjytddB4MqVVcoL9yZtLCN-1aKDgYjpLW3LrngE4_hAI3I47LAJavxSNLr0uJpIpDahjNs8_OJ9XccK9WE5Jcu4Q19EAnLyXzkJhBg&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>TradingView, 4 hours ago</sub>  
  Inflation deserves attention alongside rising bond yields, as higher expenses and claim payouts may erode embedded value (EV), contractual service margin...
- [New York City’s Amazon Bill Doesn’t Stop J.P. Morgan From Saying It’s Time to Sell UPS Stock](https://www.google.com/goto?url=CAEShAEBxCJF19DW9t64hkv7wTfNIG-l5UQ2-p10QMzqNLiYdbFlZsCywfiBi17AFBFo1LfZqHBZjRVBkAkHoaP-Mi7rVr9Z0hgEmZqb3vyhw_MUx54fqwbvp18WqZTDcBMolbiaA_9DyowH3fkrVnu6CUL9QJJhPlc4T6XqZ01_J0NUtfR0rNk&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>Barron's, 24 hours ago</sub>  
  J.P. Morgan analyst Brian Ossenbeck downgrades UPS stock to Sell from Hold. UPS stock was taking a hit.
- [JPMorgan Chase & Co. (NYSE:JPM) Stock Price Down 3.1% - Here's What Happened](https://www.google.com/goto?url=CAESugEBxCJF14u9CKV85lstf-qUluz18i0Y9qvaxwJMc_g2kArwMeBiPxpDksKUB7RtNgqX_7GiK9f99WdBY_duS8d7HbF18QzTu1Jlt_UcinO_-jpJm0RbT2MVeLA_sO6mf9UqeqrubKxFeGXGdz8odovce_BlDIoTCZYVvgs_St8ZL3ldWzJ5EDmrFHv99OGQok5NBtkrfKDIEOSZnRQA3sR4RJFGznWfymPBSJZb6IzksZj_GQtIn3J0G0A&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>MarketBeat, 16 hours ago</sub>  
  JPMorgan Chase & Co. (NYSE:JPM) Shares Down 3.1% - Should You Sell?
- [JPM Jan 2027 240.000 put (JPM270122P00240000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXc4VClneXjwHacCJBDG4zYKgr83Qw0YxW4bM6I8lmKGo0MIdkdysSH9Tyfq0IE7HyC4y8kTrGtIWtzrUl5m7hXmOmHx-91nIhiThpmfZTn2xnRpt1zgk7O2rWMzZhNvvn0Ut4ynjx9jF7GWp1kQ&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest JPM Jan 2027 240.000 put (JPM270122P00240000) stock quote, history, news and other vital information to help you with your stock trading and...
- [JPMorgan Chase & Co Stock (JPM) Closed Down by 3.04% on Dec 10: Drivers Behind the Movement](https://www.google.com/goto?url=CAESjgEBxCJF1-jnoVKvxka55tlflOfg62N0dTp_anTv53kJ_mz7N6naM3sE0ydMa-N7K6xFEOfnswxk-OJVzllRnAntGvJNy5EpNde5xRAQ2pCfU7j7Pf_f5ERRnXDLALCmvSzZL6GKn3E25oiExePvBPj58xbSy55AW6GiXxAGGNawkPSKBnAZOY6zt7rlw_BZ&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>TradingKey, 17 hours ago</sub>  
  JPMorgan shares declined amid banking sector weakness and Treasury yield curve shifts.Credit loss reserves and regulatory compliance standards continue to...
- [JPM: SEC Form 424B3 filed by JP Morgan Chase & Co.](https://www.google.com/goto?url=CAESkQEBxCJF1_igMaYi1f4o_a_2ItTGX9c7eanCvRTcPxJkvsO84005t4urNlPChgCmCwexCKBkfJ7kHNRp9ysSQhzHHqPsLc-eFonrJeBeAMPuWwDTMMV1nRfQbrVz-Q-cWKVp2YDz43LuMOeEXcyPvHX0ZBOLFPiOe-UxZ-6RufTDFelIxslJ0l-KiG4yXAyu_Lkg&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>Quantisnow, 14 minutes ago</sub>  
  Quantisnow app users had this at 9:20:09 AM ET, 34 seconds after it was published. Follow JPM in the app and its next filing or release is on your phone...
- [JPMorgan and Wall Street Get Capital Relief](https://www.google.com/goto?url=CAESowEBxCJF15kDxLVpm2iJ-S61qn6myYi2NOK7WzNsM8etGQd9v9PYvhjRYCYR_f00pAUC9rxm7YmnAVIOK9GJBZllUfF5iSbHAuXDkzfPdTUBsv7_tcPBsEzyOPLx86OWz1xm2FRxeJ_iPr6HPdMNHB1LTGOOEr4b4Iq_wK1qs0zgFKCRJjj0RNy0iTtzKTFhzY5Y6bN2zhwFw8dPJma3TpcS82-6&gsessionid=3FFdCRGcR0gkN0aJ2GMgnZGVoG7VJ_EhLllo0Snh0QoZMdGnZoGI0A)  
  <sub>TradingView, 2 hours ago</sub>  
  JPMorgan Chase (JPM, Financials) and other major U.S. lenders will face lower capital requirements after the Federal Reserve approved two changes to banking...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 303.25 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 319.92 (-5.2%), 50d 329.99 (-8.1%), 200d 325.75 (-6.9%); 50d above 200d
Momentum: RSI(14) 30.3 | MACD -7.087 vs signal -5.610 (histogram -1.477)
Returns: 1d +0.0% | 5d -4.6% | 1m -11.7% | 3m -13.4%
52-week range: 282.84 - 365.18 (now 24.8% of the way up)
Volatility: ATR(14) 7.32 (2.4% of price) | annualised 20d 23.3%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 805.31B
Valuation: trailing P/E 12.72 | forward P/E 11.81 | P/B 2.29 | PEG n/a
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
Price target: mean 372.92 (+23.0% vs last close), range 312.00 - 425.00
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

- [Eli Lilly (LLY) Stock Moves -2.68%: What You Should Know](https://finance.yahoo.com/markets/stocks/articles/eli-lilly-lly-stock-moves-214502369.html)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  Eli Lilly (LLY) closed the most recent trading day at $1, moving 2.68% from the previous trading session.
- [Eli Lilly Is Worth More Than $1.2 Trillion. Could Buying It Today Still Set You Up for Life?](https://www.nasdaq.com/articles/eli-lilly-worth-more-12-trillion-could-buying-it-today-still-set-you-life)  
  <sub>Nasdaq, 4 hours ago</sub>  
  Buying Eli Lilly (NYSE:LLY) today probably won't set any investor up for life by itself, because the company is enormous, with a market cap of $1.2 trillion...
- [Eli Lilly (LLY) Captivating Investor Interest With Interesting Prospects for the Coming Year](https://www.google.com/goto?url=CAESngEBxCJF18U1f3XO-dbKVGRNHA6WamoUTkZxlj2338aJm4Jdnx_1cqkmmFVgriYUiINkvGm3werRegK6uz30_4Mr56JZL5s-MrKE8UiW-pFwi-n2XJcJcASM8gu08_uDVQ_o5llEjMwcldyTnQ8KAq-V7iSClO1jZrkelmSE-W1kFoPn0Ndm8PSHivBQriZiEia7_8Kj1Ggte08sq-ba3g&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  We just published the list of the 15 Biggest Companies in the World by Market Cap Heading into 2027 and Eli Lilly and Co. (NYSE:LLY) ranked 12th on this...
- [What Eli Lilly Holders Saw Early](https://www.google.com/goto?url=CAESqwEBxCJF1zDCALd-C0EZl9mqCz4ss1wEhJZdn3CjFXIIy5s6A8Kmr1OamZs3U6Lmc-kQqRGSUCFOmd0gRp9SOWVxyNlmBkwfLQtDYS8lE9mcK_uIz_Q75U9bvDNc9x1GPhh_fhnxrUdlyIGeXFMPsSApTAM5FvlQLxRusknKZbYo7FiKXFlbkCPA-hJgZS07TPYRgYcQ3mK2YHkxJg2OmPnU5fe-tXcHKkzs4vI&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Simply Wall St, 11 hours ago</sub>  
  If Eli Lilly was on your watchlist rather than in your portfolio, the return may sting. For Eli Lilly shareholders, the return over the past year was 36.5%,...
- [Three Forces Pulling Eli Lilly (NYSE:LLY) Lower Days After Its Retatrutide Win](https://www.google.com/goto?url=CAESqgEBxCJF18LvuZcSVloc5D08gjRPc70ESRlea0w_7fqq9ycHmHnle_9Q0BszDIgEmXSAykKx1w3FceP1zaXbJw2-WyBaHE_SgzAgfEzbtJJnQXK0sOXVNfOAFrO1G-mB3Dhjzn_AjnCY31PgmDHs7al5YXKu-wkkMtPLLsiYe8BtCDLsZ3rR-u8PF-e6XGHGvapYbAq5hMWdMQf-ncaLzqG4ZFyAzMYUSZFurw&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>kalkine.com, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Eli Lilly Short Interest Climbs For Third Straight Report](https://www.google.com/goto?url=CAEStgEBxCJF158qj-d3YiulqPeWTPSp3BkFEUFmR2SWfub3GdXceHJUI_ipboJySsQs42ezW0daIpUVORG4f-q7ZhsYFl88mfs7N0TT0LiO01bwf4meCJGaQQKRHm2Ma_fAUiKNKoNE4b9GQWbRIkGhKRB2Na5wIWDb6HWMah9GT2T_zDpSNLDcI4fPMNYlAgxgoT0Sz3hn7TTRJTjnNln5ERtlvZVJ4jLbDrojCJbr3_TpTATLH_Ipbg&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Benzinga, 23 hours ago</sub>  
  Eli Lilly and Co. (NYSE:LLY) saw short sellers add to their positions.Short interest rose 7.30% to 7.91 million shares as of the Nov.
- [LLY Jul 2027 980.000 put (LLY270716P00980000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXsuNGp_Yme3oUlZPzCO6F3xqYydJxMwJDcMc9M0veZIdkhoHaheL4xrQXiFOdvJTvCJcKgQ1Zg4KFLvlB_47wHv--uZ0ABmguu1l4Y0kiYpKMiRsw3VV7iod80kNnDI9gKE66DDxsgwiDtDZU&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Find the latest LLY Jul 2027 980.000 put (LLY270716P00980000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Eli Lilly (NYSE:LLY) Beats Its Own Blockbuster As Retatrutide Outshines Zepbound](https://www.google.com/goto?url=CAEStgEBxCJF15NiFpwhey7ycK5y9y2HDwVEabj8FVNORwe0QRYodImnBxpJJ_urVkX93uijXyE4t0GVL6gydcgXcWnJC9aaUNlNGNyzZk5AtkQspCDSkgf79Ae5JLxEAOLBOuwrNvDVM6WBU_Aw-JRIKQnkspWOcXDtvRUAjfqveE5WFp8-tsNCjPXXkMn3-qVye5yLWdT15RNdmRsuClq91husNjJMDLIH4qfxQBwkAA_ZBUHCgi-W0g&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Kalkine Media, 19 hours ago</sub>  
  Highlights. Retatrutide beat Zepbound on weight loss. Lilly raised its quarterly dividend. A large new stock retirement plan was approved.
- [LLY Dec 2026 1280.000 call (LLY261211C01280000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXtV5xPPfgkfL9F3y2Kh_sstRBWaXtQwULC0vN9A7oLHu3bvG-3yIL3y8_4taQCNfRSz-bds0HqhZVty8x53gFaw6zCBCsQnTgomXX9baBVAiFWnGsqvitOgp5CPGS0syqMN8rhAFIK8_dbfK91W9crxHR&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Interactive chart for LLY Dec 2026 1280.000 call (LLY261211C01280000) – analyse all of the data with a huge range of indicators.
- [LLY Jan 2027 1145.000 put (LLY270108P01145000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXt31mtqTBQtZ5Y9bsndR-LH56aaQGQmwfzKgZEQkmTx6UQhhEbIfg8VvlKlpZkFoh1saJ-fD2hbyyQ5DYaSxdLnCwHKOkvigFNoe_u5QaAjnGDNkwsJB9xggR12Pfsee82VVSV6sA7XeSZMC4&gsessionid=Uy4IrvZ-dgCoh8lBBT4YiqdVwI-faRI6UUPkULqoBHXP5iHqcd1r5A)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest LLY Jan 2027 1145.000 put (LLY270108P01145000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,374.53 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 1,396.51 (-1.6%), 50d 1,333.18 (+3.1%), 200d 1,143.38 (+20.2%); 50d above 200d
Momentum: RSI(14) 48.7 | MACD 13.547 vs signal 20.778 (histogram -7.232)
Returns: 1d +0.3% | 5d -3.5% | 1m -4.4% | 3m +20.8%
52-week range: 851.21 - 1,443.50 (now 88.4% of the way up)
Volatility: ATR(14) 38.08 (2.8% of price) | annualised 20d 25.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.22T
Valuation: trailing P/E 44.61 | forward P/E 26.98 | P/B 30.42 | PEG n/a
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
Price target: mean 1,509.59 (+9.8% vs last close), range 940.00 - 1,750.00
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
Last 180 days: bought 40,763 shares in 44 transaction(s) | sold 294,887 shares in 7
Net: -254,124 shares (-12.8% of insider holdings) | insiders hold 1,728,045 shares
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

- [MELI Stock Trades at a Premium: Is Now a Good Time to Invest?](https://www.zacks.com/stock/news/3044653/meli-stock-trades-at-a-premium-is-now-a-good-time-to-invest)  
  <sub>Zacks Investment Research, 41 minutes ago</sub>  
  MercadoLibre's premium valuation reflects strong growth prospects, but margin pressures, downward earnings revisions and weak stock performance warrant...
- [MercadoLibre Stock: A Director Just Made the Biggest Insider Buy on Record](https://247wallst.com/investing/2026/12/11/mercadolibre-stock-a-director-just-made-the-biggest-insider-buy-on-record/)  
  <sub>24/7 Wall St., 37 minutes ago</sub>  
  MercadoLibre (NASDAQ:MELI | MELI Price Prediction) director Richard A. Sanders spent $5,027,851 of his own money on 3,500 shares on Tuesday, Dec. 8.
- [MercadoLibre (MELI) director Sanders bought 3,500 shares for $5.03M at an average $1,436.53](https://www.google.com/goto?url=CAESpAEBxCJF1ww_9ILp9uft3T4SBxRsudv_A9aD2AEiopQN-Z8M9abQYM8YMxmuJHP63eLn_5AzNjk3CSPkAko-A8wo8q-gYKda67kTk3dwKCdyShUnTJLPtWQXfVCjQYHdDbiqob2aIYxqPu-IEaQIUFKuaE0QJIZMGslNXumcoH0nxArEG_MO54G7ef4sS1Z3ivwwpe8y3Q6-HsqAwh333clV4OR4iA&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>Quantisnow, 13 hours ago</sub>  
  Richard A Sanders (director at MercadoLibre Inc., MELI) reported that they bought 3500 shares for $5.03M at an average $1436.53 on Dec 8, 2026.
- [MELI Mar 2027 1880.000 put (MELI270319P01880000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXzaTEfjG3JusziFA0mMjAUqv-Jfl1NKTk6wTVEv9ztoX3umq6Jgk19JIw-iEbmD7Ru3stFGjGQUntGNqVzvV376h4nRLRDAv2fUnrcyLMk2WferGAvORGp52n1py2EXSE3iK9dN-Eyr_HcMH4Dw&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest MELI Mar 2027 1880.000 put (MELI270319P01880000) stock quote, history, news and other vital information to help you with your stock trading...
- [A MercadoLibre (MELI) Director Grew Their Stake 8 Fold. At What Price?](https://www.google.com/goto?url=CAESvQEBxCJF10V5ru_bxOtiKw69wbSjv7KFf7Qa2vRX6gdw93oNT3l1wXZEmbXP9mXzTzT4cgKGl1TWsBoNRRdhdrniUh4j_7HIcF8a79XcdI3faCfDtcEqxDxtOHw4Qd6k1bd2SlfqVGI4TLgxuiHWuS9VImO0fPPExR-cCdSmvWbNtXYUIOTk_Hb-C7RB8Eq_A4mvL53aXur7tqrazLdvcwPdgg2hk6DJU-fVDFZaDdlxQzJ7z31z5X3vzH2bfZg&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>Simply Wall St, 32 minutes ago</sub>  
  MercadoLibre (NasdaqGS:MELI) caught the eye when Independent Director Richard Sanders bought $5.0m of shares on December 8, 2026.
- [MercadoLibre Director Sanders Buys 3,500 Shares](https://www.google.com/goto?url=CAESqQEBxCJF1_cy1f6fJQsbSIVe-LJpBZzZ1yCG9EAUQSVY2TBb49-hfMfqvpfwUk4FPOXrWOsNyqlTKblE635yM7tCwaJPTnPqVYjy_N0LlBnSotFNSz3oW-u-0WhLOmFCILtInIJrimupiSx3_hbrCHGPx6FqSjE1yaxjNnzoWxWHYuLjk9Nc-ORiNEuJO14RVxCs9DkMWU0997DHHse3JtQfur_bAQmWel3B&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>StockTitan, 15 hours ago</sub>  
  Richard A. Sanders bought 3152 common shares at $1437.05 and 348 at $1431.81 per share on Dec. 8, 2026. No Rule 10b5-1 plan was reported.
- [MercadoLibre Plummets 30% in 2026: Here's Why One Canadian Bank Predicts 60% Gains Moving Forward](https://www.google.com/goto?url=CAESxQEBxCJF15gNAibH-w60RvkkapcqL3x3Fd1hobBkmellniTiPcDqiX87w7NG-40vQ9TZp4IzeiApqxPx5_Y-aWX8i8NhiqR6dl97kxDT5zmg-SCTxArrb12Qd_VwTT8f95qSJWrAoTdDTt520bTGtjdqz_8szKRBNQB2c74gC3C_bajb9IAU9gCwnZzW-ST8VzoA_RFlssVFzweS6vxcqheZd9h_z3y0ZLTcJu7LH_nTj5uybiQlEeG6f4Om3dXp4yWjy1oFKA&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  MercadoLibre has dropped about 30% this year as deliberate spending on shipping and credit cards crushed margins, even as Wall Street sees 50% upside.
- [MercadoLibre Director Purchased Shares Worth Over $5M](https://www.google.com/goto?url=CAESrQEBxCJF1_wNT30rH54QT22eiCgZrvT4rfU4ZaUNOL8y3X1j1-74grSE-lVxloYwH-6_M0P4I0CjgKI2uhSbMZJIUCtu491qC0K_bhIrWpJ284fQvTsEria5i-ECXKZoUykaz24uM8Vxh-Inbt0xfXvbw1blxKe1rge0O9gC9mIqIo2tCY9Ueu9nac-C1YwfOtuPuM8LFU3NQUliN7XAi3LeFzXdWJl8XMrBs9qz5w&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>TradingView, 15 hours ago</sub>  
  Richard A. Sanders, Director, purchased 3500 MercadoLibre common shares in two transactions on December 8, 2026, at a weighted average price of $1436.53 per...
- [LatAm growth stocks get cheap one clause at a time, MELI in December](https://www.google.com/goto?url=CAESpwEBxCJF19buZ4Hldw03c8Q-FjL0Wdca_FMGI1WAkHBl2vDNZIGFHhEvTKWxjvBVG01RRb9miJC7s0BJrjt-wZ0iztPP2dleoJzgM_zUXkX6-Nhv8usylGj1pVCmPP-mvvhtAyxdso20Olj8Wbq6OWs7PS4dseQKYDY5YRU9KFbbWiPkbM6QuGmabv29pQqpUTufdYqhy4Hu_hmYdi4cyyBaiBtZkmQEaA&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>Quantisnow, 2 hours ago</sub>  
  News take by Diego Fuentes on the Quantisnow analyst desk.
- [MELI Dec 2026 1485.000 put (MELI261211P01485000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXvMQkHp0UxZnxpiHbf0jw0f8fVMQEcxXQDnOuuUg6PYiq59n0OPKm31SDMr_IxBIHEe5EW7C0DQtbupalCAqxArPFHkqF-bOCf6uLEIHAUoxE6TT8AJMuSbPQBNu1n8W-0ke-IZoTe99YC-Z8nw&gsessionid=zutfUekk_fBsN9GyPElNtPy1sf3Pw8jPzO-fHeqcD94bymGuYMEjhQ)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Find the latest MELI Dec 2026 1485.000 put (MELI261211P01485000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,460.50 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 1,464.08 (-0.2%), 50d 1,625.20 (-10.1%), 200d 1,733.62 (-15.8%); 50d below 200d
Momentum: RSI(14) 43.0 | MACD -38.511 vs signal -45.883 (histogram 7.372)
Returns: 1d +2.9% | 5d -1.3% | 1m -3.4% | 3m -23.1%
52-week range: 1,355.00 - 2,295.00 (now 11.2% of the way up)
Volatility: ATR(14) 54.84 (3.8% of price) | annualised 20d 38.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 74.04B
Valuation: trailing P/E 38.85 | forward P/E 27.57 | P/B 9.03 | PEG n/a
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
Price target: mean 2,129.68 (+45.8% vs last close), range 1,600.00 - 2,700.00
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
Net: +0 shares | insiders hold 3,535,594 shares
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

- [MSFT Stock Has the Most at Stake as OpenAI’s Sales Stall. Sam Altman Warned ‘Someone Is Going to Lose a Phenomenal Amount of Money’ on AI.](https://www.barchart.com/story/news/9234523/msft-stock-has-the-most-at-stake-as-openais-sales-stall-sam-altman-warned-someone-is-going-to-lose-a-phenomenal-amount-of-money-on-ai)  
  <sub>Barchart.com, 17 hours ago</sub>  
  Altman warned that investors were overexcited about AI, and OpenAI's stalled revenue now puts Microsoft stock at risk, though Anthropic gives it a backup.
- [MSFT Stock Alert: Microsoft Scrambles to Fix Actively Exploited Server Vulnerability](https://www.tradingview.com/news/gurufocus:df6167945094b:0-msft-stock-alert-microsoft-scrambles-to-fix-actively-exploited-server-vulnerability/)  
  <sub>TradingView, 4 hours ago</sub>  
  Microsoft NASDAQ:MSFT issued an unscheduled update for a newly exploited weakness in its Internet Information Services (IIS) platform, while a separate flaw...
- [4 stocks to watch on Friday: ANT, MSFT, TSM, and COST (SP500:)](https://www.google.com/goto?url=CAESkwEBxCJF10JuazAxieCOUZ7IFDWL0G3q0bVS_OQHGhmx7eSvpwzB9dCZSg0ufx4MxOtUKUpZrWA56zACrqNSOPGdMOt98-mm5R6yqL78odYQP8itM-ZpM25bwWQn3BlFWv3y5sKzuaudrjR7ur_myR400SAJHtEn3OwgiKN83o1klcxLAx3eaSurxedyj9yDYmfGJag&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>Seeking Alpha, 53 minutes ago</sub>  
  Stock index futures turned higher after initially trading lower on Friday as investors continued to weigh persistent inflation concerns following the latest...
- [Microsoft Paid $27B for LinkedIn; in MSFT Stock, $195B Now](https://www.google.com/goto?url=CAESjgEBxCJF10PIw9cY2yztKEvVBmHeTAaRzhQIgI-CP6IJtMMjUAX_40tfjbX6jVQkYylNoja_9ccFFxTwsKQf1MnD3oYWLhS4OLAcvxMhXMexmx-nOAyy7-peT99uJxfMv4HuSx7lDwO2an67Gm_CyJ3z95fwJJKhdnVgWKe72-GVQszwglHdrH5dudX8iR9R&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>FourWeekMBA, 6 hours ago</sub>
- [MSFT Aug 2027 310.000 put (MSFT270820P00310000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXMOwH8ANqAi7Qqi7K4h4bnYrULQiH5eTWaIB2G7fq3uPjl1xdO0CyRgPKOnJUB2tpQZoDfJujKGVSfS2SO2WwBBJ50hBg9Lm-jx2aSUtPYSwNPwHt5P6eZv08GI5_nmF5heB1E8FYTGvNmXKZ79TS9Qhu0VE&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for MSFT Aug 2027 310.000 put (MSFT270820P00310000) – analyse all of the data with a huge range of indicators.
- [Microsoft’s Profits Grew 32% Last Quarter, but Its Stock Is Up Just 1.6% Over the Past Year](https://www.google.com/goto?url=CAES6AEBxCJF18rLXJ9frtifVyx94cPQAFyg8JNLisZgIsbHX_FLXUYbqLFOWI_h8_oUKxVAxRc524v1pLoakxug6ASw9Uv-FBPPP0XAnAK9siBiyWN3WjhCcNS0hM2XNzY6WjxSa5fFeDepp_bq-qXptOTCGwg-H7tpwRXT-beLShd9iO05BEqnoGtGQTZlSVCq6lYFDloBPw2gv3GxwMeQ-j3rkHo4EgqBEZSGHxbqg6B_sZ6bDrknDzfTpfdKtF_dJUOyDcfADXjwi7HWKFVjMhICdY8lRzt98ZvtPQuQvWth_WbNsOMbeSiA&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Microsoft Corp (MSFT-Q) from The Globe and Mail including charting and trades.
- [I'm 58, Took Microsoft's Buyout and Retire Dec. 31 With $400,000 of Company Stock in My 401(k). Should I Roll It Into an IRA?](https://www.google.com/goto?url=CAES3AEBxCJF1w004bwepY3uenX6Ubr4l_7r_2nXszGldz01ucV3fhPG6WWAa9VQmVcQAUxKVvNKp5eAP8kIKibf4josRueDkisWCp8J4-3p4_N5tWbeQRHQSUttKU9JEVilYYN3IjJGaOxzdu6Cvu9nGSRt8ngzKL5YyUYpQGU0rvD2sryAVg-3Dvhekd-_5qmgheo4khUuy3Wh-dOZ07Da6Pef3mOUZGDOoNWX6CUgWEBRUhzVh1cfXGEpfxV6Dr2VzZUnHmaK9KG1oLnICOEGuNsgf9xYnOyslMjmqP3R&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>24/7 Wall St., 18 hours ago</sub>  
  Microsoft's 401(k) held more than $5 billion of Microsoft stock at the end of 2025. The plan froze new contributions into the stock in January 2016,...
- [Microsoft: Separating AI Fears From Fundamentals (NASDAQ:MSFT)](https://www.google.com/goto?url=CAESlAEBxCJF1-Cvp8GcvOfhCiYbrJaSa8tjDhSSTylZx-gjsVvhwIFulKEXub5mFrJSEwCDjmKpplSwSkCt9LQRhNBt7pSpfJCYcuJPQK21LgLZomkcwbcFUsAO7SG72lV_2XPDrBSHQR9bs8y_3huVaIt7h1qQOHby7W3H-ZCESvufBIIlvkYYAtlx_zI8blDh9-e1opY6&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Microsoft continues to perform very well operationally, despite growing investor concerns around the economics of AI. MSFT's Q1 FY27 revenue grew 19%,...
- [Congressman Sold Nvidia Stock the Day Jensen Huang Resigned, May Have Lost 30%](https://www.google.com/goto?url=CAESvwEBxCJF12QFeNdnyxUUxfCQifjOdHWOQ5v4SWLNa8Oi0sXO6DRmlDmaYoDfMPkT9bVjzbLt_492qHHJchUcZMjQhEhLaOiFJLQHLTsMJr7HtnZ5H_LP3ifA3232wIWY7rm50441B-EyCL3mDl69fKBdJHU29yi9HkxhbKeOpX_qx-A5wYOCr62v_Hy6x_-rJxj9CHYQ6g0skJ0X1EnUxrDIZz2GqU_LldIBx21UTDhEmWP_QWvvCajuWmjFlKmbWQ&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>Benzinga, 14 hours ago</sub>  
  One member of Congress sold Nvidia stock the day Jensen Huang resigned from the company. Here's a look at the trade.
- [MSFT Dec 2026 480.000 put (MSFT261216P00480000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXqxQFn2UEcCqOLUC7nF08EMNqJTPeMcBdHuhllH3hik3eScT-mXQnFRMGtsJe3PsGqTsC5XWJUQRQ1Dr422SvpM6bNwR9e3yUnHKLXHHQRM4oYHerRRPFGib5o2Hg75P0nNjOY8KncNpOJAs-wac&gsessionid=5Mhslxlf3r2BQO6daMtiEnWu6Gw50u-hAD2SEnMFzYEN0IwNDKxbTQ)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest MSFT Dec 2026 480.000 put (MSFT261216P00480000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 439.17 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 482.05 (-8.9%), 50d 511.02 (-14.1%), 200d 448.62 (-2.1%); 50d above 200d
Momentum: RSI(14) 31.6 | MACD -18.408 vs signal -14.597 (histogram -3.811)
Returns: 1d -0.6% | 5d -2.4% | 1m -15.7% | 3m -13.1%
52-week range: 352.83 - 555.80 (now 42.5% of the way up)
Volatility: ATR(14) 15.82 (3.6% of price) | annualised 20d 32.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.26T
Valuation: trailing P/E 22.92 | forward P/E 18.13 | P/B 6.93 | PEG n/a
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
Price target: mean 636.55 (+44.9% vs last close), range 440.00 - 870.00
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
Last 180 days: bought 518,297 shares in 16 transaction(s) | sold 242,692 shares in 9
Net: +275,605 shares (+3.3% of insider holdings) | insiders hold 8,614,385 shares
Distinct insiders: 0 buying, 4 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-10 NUMOTO TAKESHI (Officer): 5,000 shares, 2.65M
  - 2026-11-09 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-10-13 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-09-14 HOOD AMY E (Chief Financial Officer): 41,674 shares, 20.76M
(15 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Prediction: Nvidia Stock Will Do This in the First Half of 2027](https://www.nasdaq.com/articles/prediction-nvidia-stock-will-do-first-half-2027)  
  <sub>Nasdaq, 3 hours ago</sub>  
  The last month has been an absolute roller coaster for Nvidia (NASDAQ:NVDA) investors. On Nov. 11, co-founder Jensen Huang resigned as chief executive...
- [What's Going On With NVIDIA Stock Friday?](https://www.benzinga.com/trading-ideas/movers/26/12/64069216/whats-going-on-with-nvidia-stock-friday-9)  
  <sub>Benzinga, 1 hour ago</sub>  
  NVIDIA shares rebound near a 52-week low as export probes, customer financing risks and bearish technicals weigh on the stock.
- [Nvidia Stock Has Almost Erased Its Huang Bump. What Happens Next.](https://www.google.com/goto?url=CAESfQHEIkXX8KD0qjqesw7KaubxHyG5X3WtHZ3xDTPUo1QXddRgX3DwyAW_tQxMQGpXj06Mr02RH14FrNu8tvVByKboplga6OicaSdJi_6KEyWVzsQnNUkI-D3CJsGeIMDeC61DobvB9EI3PrFa_wLjnGqlj00e7ZKRGCoKlSxI&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>Barron's, 1 hour ago</sub>  
  stock briefly fell below where it traded before his reinstatement as CEO of the chip maker but that doesn't mean all hope of a turnaround is gone.
- [Cathie Wood Sells Nvidia and Palantir, Keeps Buying Kratos, a Drone Stock Down 75%](https://www.google.com/goto?url=CAEStgEBxCJF13K2naA2cmgPPZiKNIg2G6MVJFTGG5kHncjiNlVHbqt5mg2nO0WWtPM8Vf7mGrL7sVBWQp_hVtNl6WhDIstFRnk9m5ajohLE-Egh268vyDRvgUlmp3CyHBG_xyogALcYeFgtvlqt1kSef-xWQSC_ImiQUr-ONNU0Sd-js3Mp5gMzwG3jnx9Bs19G2exZyhTgpglpvRSHwiHKKCqrVD4ONGRmVIzgKy1FbViQbupy5ubnUA&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  Cathie Wood's ARK bought about $5 million of Kratos (KTOS) over three days, even as the stock sits 75% below its January high. Other ARK funds sold Nvidia...
- [Wall Street Takes a Hit as AI Funding Fears, Fed Hike Rattle Market](https://www.google.com/goto?url=CAESqgEBxCJF1wPQ1DqSWXfixKk2-uVPJkVwMEo3XIM7LqdkSdlEMf0GnzVZ0walek5V0fXuOMSTVhf3lp0sB4GbfNPr3RM7rbXKBeHuqIuPhv8EwNjO4TArbgrvV3c-LfvdoCVz0T3kxhAbXSSSJrnlntIDEHDBtRa_U2x8KQuBwYQLoXwKGINtZES9ZnOLlsgfWFvnBLQDeVmu0EvBGX0mFRfuEJxhqZpKsK2_Rg&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>Bloomberg.com, 4 hours ago</sub>  
  Wall Street had another rough day, and AI — as usual — was to blame. Stocks tumbled as the most recent wave of bubble fears continue to gather strength.
- [Stock Market Today: Nasdaq Drops; Nvidia Slumps After CEO's Exit With Earnings Report On Tap](https://www.google.com/goto?url=CAESpwEBxCJF135kKqk6tnYj5920MUzDFdzp99mJv42PpEfi8zKytg3CnFjqazf_HvyQGnn3upnPDHtFaQQYGTP7Kl2LlQ6uYbRNs_RR092q1MnShJ4CW9xn1-Rqa0GzwChV5nhv7mWl7vvbbvC508cT_K6RKXLUDUhCxbdWZCK-Ef6wiTBNPPrBYFlDk6lzCrj6E9Db0Rh2-WBnI5Y5hKFG7NCq3-HEqFgMdA&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>Investor's Business Daily, 8 hours ago</sub>  
  Major indexes finished in the red Thursday as investors looked toward earnings from Nvidia (NVDA) next week. Oil prices headed higher after the latest...
- [Nvidia Stock Is Down 47% From Its High. History Suggests a $5,000 Investment Now Will Be Worth This Much by 2028.](https://www.google.com/goto?url=CAESlQEBxCJF13jkJUcBRdG5pJDKp8GHuQ71m0IG8dquOsvb_u6rZupTGXnZbNhDRUpP7V2DkHSsu5hfS96BVtPlUfLva0H6D2QgxtswkBXvzXPFTikFBKwAJ4Tuyv19xpYhfNHsagfyqJLbIJEY46P858r37oeDmKRbPY1lqaGAzEp1hd-B46nI-s3cXduM0Z9PZaBGCmbowg&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>Yahoo Finance, 7 hours ago</sub>  
  Nvidia (NASDAQ:NVDA) shares rocketed higher the day the board reinstated Jensen Huang as CEO, but the stock was unable to sustain that gain.
- [What Happens to Nvidia Stock if Jensen Huang Leaves for Good?](https://www.google.com/goto?url=CAESogEBxCJF1xEDWZ5ir9TlsuV5duzr6yQSRvhybfZKfQzuJvq-OynN0oeMTVBUF12w_2-2d7iRicDqwAVQY69TvfqMoQNRaxDqSnzk2mgQsmHouKIFlViktZQAyBLE_T6yMRPity9to_8RTqiMmrp2KOFLGjDyVKk1SLAb-HJ2Lgzog2BBSbdkyl8nhJNa6lno1Py4-VWHz_sb1yrvXBlWZrZfpP0&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>The Motley Fool, 4 hours ago</sub>  
  Nvidia's (NVDA -5.46%) board said on Nov. 12 that CEO Jensen Huang had resigned, then reinstated him on Nov. 23. With a board investigation still open and a...
- [Nvidia Stock Falls Anew After Disclosure Of Risks](https://www.google.com/goto?url=CAESlwEBxCJF18hBmgeIhZGVItS70DyXftJV452qRchW_x9r5huOq7mW2WeZ3uR4KtAOdOkVtbczxR0RdeBUVySutPIPIj9ArVijeGpeqz7-FmRyUeYdVpi_6t6B_DMBVdFuna8IOLXE3keKN9i7r6HF1WYmtAG3Hbx4TsA5P2065Y5CBfOfQqC3cBuI24o6Vgdo4fXN7qbfZdYy&gsessionid=NVCqEJBjjFxIhkQ7HN9HIhDDxTHhnn7FK5iA8Da0nWGxOukO-bQn9Q)  
  <sub>Investor's Business Daily, 17 hours ago</sub>  
  Nvidia (NVDA) stock remains in the doghouse despite the filing of a delayed financial report that made no changes to the company's reported fiscal...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 124.83 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 145.57 (-14.2%), 50d 184.78 (-32.4%), 200d 200.22 (-37.7%); 50d below 200d
Momentum: RSI(14) 30.8 | MACD -15.384 vs signal -14.895 (histogram -0.489)
Returns: 1d -0.6% | 5d -10.1% | 1m -28.1% | 3m -40.8%
52-week range: 124.83 - 239.24 (now 0.0% of the way up)
Volatility: ATR(14) 9.88 (7.9% of price) | annualised 20d 136.4%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.00T
Valuation: trailing P/E 13.41 | forward P/E 7.50 | P/B 11.27 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.5% | free cash flow 98.34B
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
Consensus: buy (mean 1.66 on a 1=strong buy to 5=strong sell scale, 59 analysts)
Ratings: 11 strong buy, 40 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 232.60 (+86.3% vs last close), range 130.00 - 350.00
Recent rating changes:
  - 2026-11-12 Melius Research: down, Buy -> Hold
  - 2026-11-12 DA Davidson: main, Buy -> Buy
  - 2026-11-12 Craig-Hallum: down, Buy -> Hold
  - 2026-11-12 B of A Securities: main, Buy -> Buy
  - 2026-11-12 BMO Capital: main, Outperform -> Outperform
  - 2026-11-12 Baird: reit, Neutral -> Neutral
Institutional ownership: 71.9%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.4%), State Street Corporation (4.2%), FMR, LLC (3.9%), Geode Capital Management, LLC (2.5%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 2,636,134 shares in 19 transaction(s) | sold 5,212,639 shares in 8
Net: -2,576,505 shares (-0.3% of insider holdings) | insiders hold 972,720,000 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
(19 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Novo Nordisk (NVO) Stock Moves -2.18%: What You Should Know](https://finance.yahoo.com/markets/stocks/articles/novo-nordisk-nvo-stock-moves-214503615.html)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  In the most recent trading session, Novo Nordisk (NVO) closed at $40.61, indicating a -2.18% shift from the previous trading day.
- [Novo signs $260M deal with U.K. to expand obesity and diabetes studies](https://seekingalpha.com/news/4681589-novo-signs-260m-uk-deal-expand-clinical-studies)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Novo Nordisk (NVO) agrees to invest $260.2M in U.K. obesity and diabetes trials, targeting 10% British enrollment by the decade's end, up from 3.5%.
- [Novo Nordisk (NYSE: NVO) Commands 71.7% Of U.S. Oral Obesity Market Even As Stock Languishes Near Multi-Year Lows](https://www.google.com/goto?url=CAES2gEBxCJF123xbWFQL5kL9r9x4ezem0C9j4x40Vbmfg4gYYzCxBxt4Imc51tyZA1HXIK1DHHYsY6Z93rtUEoj7QAeA2kG_uaswo8LONEGCWDvN1UwjsKX51XsfekivsR7yOw-7sYMBnwgrdt71t66yLAbbqu1Bmem5-P8putqfBQa6QYpx8At9XBqD_qIxPu08ib6lUgZbZGTCxVHGlyAJWHQhD4M6fZ3evG3esAaETG5NEzFGZptyy7wKqylgS7kVAZVTNwtvItV5WAtecxjq_60Hm93V9l7k4JyEQ&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>Foreign Policy Journal, 18 hours ago</sub>  
  Despite one of the steepest declines among large-cap pharmaceutical stocks, Novo Nordisk (NYSE: NVO) is quietly building a commanding lead in the emerging.
- [(NVO) Investment Analysis (NVO:CA)](https://www.google.com/goto?url=CAESjQEBxCJF1xWanURQ-ndIZv2FU6RVWRgZHR32Ur-TNdBIPf_OSZYtQ1JQqYnVlwy-EIONFaznZSr0EH6SqsqJLYhzBa1PpmSAcuL5W8PuL2Rqt7qXik-NjSP3YoOtAzHLSvxNYL2Tcl4HuGUt1OPib4VHaengxUkfsYrE9hWG-abrpBS-9V2Ytv8l51EnyqA&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>Stock Traders Daily, 9 hours ago</sub>  
  Sometimes Stocks Move Fast, and Novo Resources Corp. NVO is no Exception.
- [Novo's 2027 Outlook: What Should Investors Expect From the Stock?](https://www.google.com/goto?url=CAESowEBxCJF1ymFzEP_l7hkdH19JE5Hckfx5Oo-HIM985uwNpeYlius0JjG0Zng-4nbale3ksEnrfvzDKElcyGM21qv-HRVhoHPKC1CdmOlDK2H3Z90y3mhsAYm9raCuXfpWFj5q71KFqcy9g0SGASLbVu_6wqmi1hEH-eQ2ZANE8SXUg2An8M1n6G7ZTntAWJ775AAEDzCVlU0tyfA4fJSEC8RH6FL&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>Zacks Investment Research, 23 hours ago</sub>  
  NVO faces pricing pressure and intensifying competition in 2027, raising doubts about whether new launches can deliver a sustained growth recovery.
- [Novo Nordisk (NVO) Eyes New Use for Its Weight-Loss Drug in Federal Trial](https://www.google.com/goto?url=CAESoQEBxCJF17rz6Fyqgsxy3Y6VPY53Abb0N5kGWutxHjSMuT2uLDyt6TTxKyBAQxq9k5LaBwZ6haoEV6uWclpQcsd7af-vG0biJhqU8e1dSu6tv5aZxN5SnryRldEK8Gcl_t65F-zHo8MghnqLvi6VD9IKu2jd0VS_9wqhJbnaAcuu-rh-BfsTCI9_yBAKkL1g433-yJDpuONwo2TuxbitHPyiWw&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>TipRanks, 18 hours ago</sub>  
  Danish drug giant Novo Nordisk ($NVO) announced on Thursday that the active ingredient in its weight-loss drug Wegovy will be studied as a treatment for...
- [Novo, NIH join hands to study GLP-1 potential in long COVID](https://www.google.com/goto?url=CAESjwEBxCJF1zbSncaedyTezxp1q1kq58t09RO6OyvxjUEA7y5x_VpLxzF9TliaY_yroRmYhRkawFNt-jaDo2J_fWewIQeUF-ulppYOyISfTVXxPVqMLjZA3ILmI-Um5ejmLu6hico3NmwtSwHjoxzF6s75mNlnK4ZFhcBaB5VkfKVMga4vp7HXDRwtsrGHircXqA&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Novo Nordisk (NVO) collaborates with the National Institutes of Health to study the potential of its GLP-1 therapy, semaglutide, in long COVID.
- [NVO Dec 2026 41.500 call (NVO261211C00041500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXczDv1uSeDbN3ILPuyiVfJ1JjcFazKZ2XLD8Ra4zM5Km7Ks-SjI3c1HSInke4-XMg00lf1kfo_vPG6MopbCPsUfKZuDgJxIy0WGCH1rMqwndnUv75HghWiGST9hL90kfq7V2OCh4xr_dm9jSJHe9RSvzQTQ&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Interactive Chart for NVO Dec 2026 41.500 call (NVO261211C00041500), analyze all the data with a huge range of indicators.
- [Eli Lilly’s Next Weight Loss Drug Could Make Novo Nordisk’s Comeback Even Harder](https://www.google.com/goto?url=CAESrwEBxCJF14XM7QIO7hJdnkYi_kD5m4bPOQJMJkUlgCit9qQsBiiXBa3q-s3a80PhCuFydJe5JsHzrur6hSai4PlEKqQaVd1XliP4y6xiYYxp67CEfbar9xH-iEWzEr_MuYas1oIc75miVUJymv_4yZpEewrEqVqgNuReMPPUozuTDqoV8S9lPbfUuGUjufLEqO2hbDqPG7MjMbgxcP2NkTjC_NSXgB1JATq8g4ZScLHo&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>MarketBeat, 21 hours ago</sub>  
  Eli Lilly and Company NYSE: LLY has clearly become the leader in the weight loss and diabetes drug market. Amid this, Eli Lilly shares have experienced...
- [Johnson & Johnson vs. Novo Nordisk: Which Healthcare Stock Is a Better Buy for 2027?](https://www.google.com/goto?url=CAESogEBxCJF15Kf3ZKoxq7fNgz7uPnpKz6Bp2FHfElixZBY_q0EQQ_AftwtvwzX4ZFSCrjllUum4SRxqqXarnNDdk60uvkmeOQhMK3EamwGIcGqB3lMRtNXhuV1Tm9OA2sCQS6wdVpb2Bu0kam5TVvJPo7K7187hGEJno9cV03bKjIhMQrbfEyYdygRXSIVoJJCaH3I-QlxlbqLyNpZPUdPkvqWu7Y&gsessionid=D2tWeACqqNilo5T0VPFU0B-Wl_nQMjfOV-6vgR8BAHIHCrgfLRvnQA)  
  <sub>Nasdaq, 22 hours ago</sub>  
  Key PointsJohnson & Johnson pairs a broad drug portfolio with a large medtech business and generated about $19.7 billion in free cash flow in its latest...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.14 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 40.62 (+1.3%), 50d 39.81 (+3.3%), 200d 42.53 (-3.3%); 50d below 200d
Momentum: RSI(14) 53.4 | MACD 0.264 vs signal 0.247 (histogram 0.017)
Returns: 1d +1.4% | 5d -0.2% | 1m +0.1% | 3m -5.3%
52-week range: 35.29 - 63.98 (now 20.4% of the way up)
Volatility: ATR(14) 1.03 (2.5% of price) | annualised 20d 30.1%
Volume: 0.17x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 181.18B
Valuation: trailing P/E 10.42 | forward P/E 11.71 | P/B 5.54 | PEG n/a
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
Price target: mean 44.86 (+9.0% vs last close), range 38.76 - 62.98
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

- [Procter & Gamble (PG) Stock Moves -1.59%: What You Should Know](https://sg.finance.yahoo.com/news/procter-gamble-pg-stock-moves-215005006.html)  
  <sub>Yahoo Finance Singapore, 17 hours ago</sub>  
  Procter & Gamble (PG) reached $173.73 at the closing of the latest trading day, reflecting a -1.59% change compared to its last close.
- [NBA Fantasy: Week 8 stock risers in category leagues](https://www.nba.com/news/nba-fantasy-week-8-stock-risers-in-category-leagues)  
  <sub>NBA.com, 21 hours ago</sub>  
  Which players have increased in value in fantasy basketball category leagues through the first eight weeks of the NBA season.
- [SCHD vs. DGRO: Which of America’s Favorite Dividend ETFs Is the Better Buy for 2027?](https://www.google.com/goto?url=CAESvAEBxCJF156-fmlErBXnZ1Jt74VDReBQKIRFrb-XwUkSrNoe6F_conJPRPnllgu2bniuISRwOu7_bGKbWk1VZHJx2s1P4Wf4FDCfQzxaS6fnX2iEtOAzR7qPEPkkXa5iyKBOWtid981YlVLl-N0mg3p7H462X63zYfYBJ6pWa4yZKpjpUW4-DTG4Z29DmCQ49KVOP8YV8g98f0gotQxddCNZAmBAVN8dWocOdVg-HSEW9QdHXNnaMtKQl6yT8g&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>24/7 Wall St., 41 minutes ago</sub>  
  Both ETFs pay quarterly and both cost very little. Choosing the winner comes down to one question: Do you need income today, or can you let the payout grow?
- [Is Kroger Stock Outperforming the Dow?](https://www.google.com/goto?url=CAESjAEBxCJF19mtqEb1WROxRNJrZrDC_xPgak6pwpxpYqpUGFvEmZ6XvKfTg1Fa9sMcLDbAflbnI3HQRqLgS2M2HrU514FaVZUBvCytgNVT1ij9IR3nQpj5GiuoH_LDPzZ6dnkX6Zf9iCqKJ3d056o85cXGThq2zdJo0EMeE7hXORJeI97Dbegd2-NoX8PpLg&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>Barchart.com, 3 hours ago</sub>  
  Although Kroger has outpaced the Dow over the past year, analysts remain cautiously optimistic about the stock's prospects.
- [Procter & Gamble Company (PG) Stock Chart](https://www.google.com/goto?url=CAESYAHEIkXX_VOtxB7j0UE4i32k2-TMzAAHKKKApd1h3ahJ3XH79RCo_UtAA_-GfGpI4Pxmuwv2vt9foKByEjXK75IlQe_luBhQ57KelHX9e6I32dM1-XIGiaFwENb8WeEWiw&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>StockTitan, 16 hours ago</sub>  
  Procter & Gamble (PG) stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [Grizzlies PG Ty Jerome (hamstring) out at least 3 more weeks](https://www.google.com/goto?url=CAESogEBxCJF15cdPqD5gj4Td3r9tcUJs4Axmgh0F7F9blDc6CF3dlITz3OWUWmG573xLIHgIFp1e7NmWkpiljv5JO18xu7Y38Faaxuo_9IMBs871hAlPpSBnfuQbxvj4DU3ej5j1QG8bKMgi4YlCtfVeksyu5ndS85d8t8KZ8vqtIvRD_Rllz6yweB7L9PmgB3rXRhA8H8atcLWdfp_vDMazTSdI4w&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>Reuters, 13 hours ago</sub>  
  The Memphis Grizzlies announced Thursday that point guard and leading scorer Ty Jerome has a moderate right ​hamstring strain and will be reevaluated in...
- [PG&E Sets Dates for Quarterly Stock Dividends](https://www.google.com/goto?url=CAESpwEBxCJF18hbH88HXzm59sR8a_u1DDHaG4gkOL5IotXcl7ZJb0Hlbm275jWxsO-1pPO_8kBqe4E1uEkDbnYaOsquSfFM1bEMt3JBdHvZKJxzR4Csxk9E1gJP-9vt5ooToxs715VbgGy7EMAabbJPa6azPNUIDAmXfCGYWgUP9vv_HoTwR1ikJ9BgL9yA0rQmSZhKS_SfYraX5SdMIHR9kOYE6HYSED5FZw&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>StreetInsider, 3 hours ago</sub>  
  OAKLAND, Calif. , Dec. 11, 2026 /PRNewswire/ -- PG&E Corporation (NYSE: PCG) declared its fourth quarter 2026 regular cash dividend of $0.075 per share on...
- [Procter & Gamble stock backed by TD Cowen on U.S. retail momentum](https://www.google.com/goto?url=CAEStgEBxCJF168zYY0S3Krpwo0IPAz1p2ai0D70Oyq5wV07rZmwfdWDFbsfHk_oRhcohP1nWjkZkBNV9n6S1K1DH4n5NR9bUM78emwjvMfB4HUpcLdcupILFKfCXhdtikbYZyk4lyVQ7QxhzBvrVstLmJX6-IGH34rovZpIMwSvwou4lmUMeBp5Le0WlJBSgUK2voY_e0d0-0mFGj4c9yx3Mq7Vm_koQqHv4BB0BpKQcg14Qd28nt0MYw&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>Investing.com UK, 4 minutes ago</sub>  
  Investing.com - TD Cowen reiterated a Buy rating and a $193.00 price target on Procter & Gamble (NYSE:PG) on Friday, citing strong momentum in the U.S....
- [Why this $47-billion quant manager likes Caterpillar and P&G](https://www.google.com/goto?url=CAESxQEBxCJF171tkMLsrFRumBxTwXSgnWbf81YcA9rRL-DjlggJC065I07OfYcJs2dfA6EcMqJfyNeikqWTddNtKM7chc2X0KruyR0nBXF91G-KVnjJBf9rROQq-KPdsSf5NG8fNkaRAl7v8R5MmiChvlFDp_f_ABMKeBKYPzzZQnsOakqsXXdnRWG6qtdL_hzJsy0ThH4RRN8z_WcQ_8wi4KxXW3CaNAiRwpbrtFFiKtfmYEpMHAweQGBULStABvC6yTHOSkz9pg&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  'I'm cautiously optimistic, but not an out-and-out bull,' Arup Datta of Mackenzie Investments says of his market outlook.
- [PG&E Corp. stock outperforms competitors despite losses on the day](https://www.google.com/goto?url=CAESuAEBxCJF10vUz-mw_tZG3w-QNwdGSWqs17bdn-SaTah_kIiDb4ZwN3dJhvG1Kan0PEnjC7yQhVxjINU6bLUgK7bUfAqqjdSfzz2gFj8_5JVlAchKNOGG0_RFIDXURdB0AfvRhqHMY1BfPB5MRBH0FhK1wz5ULw5uPte5-poGou0VwqmYAeHdrFxYWYbby0Fp5znmJ05frA6E5_sOGREeifsxlgdxERPibPwfugxmTzGticjux6hh_pqc&gsessionid=g3dHCZfa85GnRlOkF0kKEoP-ScHoSOJ82qV_mvFRBk4d9N-ooklmeA)  
  <sub>MarketWatch, 17 hours ago</sub>  
  Shares of PG&E Corp. PCG. +0.21%. slid 2.30% to $14.00 Thursday, on what proved to be an all-around grim trading session for the stock market, with the S&P...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 175.08 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 172.99 (+1.2%), 50d 164.52 (+6.4%), 200d 151.20 (+15.8%); 50d above 200d
Momentum: RSI(14) 61.8 | MACD 3.174 vs signal 3.526 (histogram -0.353)
Returns: 1d +0.8% | 5d -0.5% | 1m +4.4% | 3m +19.8%
52-week range: 138.04 - 177.08 (now 94.9% of the way up)
Volatility: ATR(14) 2.65 (1.5% of price) | annualised 20d 15.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 405.80B
Valuation: trailing P/E 26.45 | forward P/E 23.53 | P/B 7.47 | PEG n/a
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
Price target: mean 178.57 (+2.0% vs last close), range 151.00 - 197.00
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
Net: +87,704 shares (+3.2% of insider holdings) | insiders hold 2,804,517 shares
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

- [Wells Fargo assumes coverage of five Canadian banks (RY:NYSE)](https://seekingalpha.com/news/4681595-wells-fargo-assumes-coverage-of-five-canadian-banks)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Wells Fargo initiated coverage of five Canadian banks as part of its North American coverage expansion. Here is a look: Royal Bank of Canada (RY:CA)...
- [RY Dec 2026 190.000 call (RY261218C00190000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/RY261218C00190000/)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest RY Dec 2026 190.000 call (RY261218C00190000) stock quote, history, news and other vital information to help you with your stock trading and...
- [symbol__ Stock Quote Price and Forecast](https://www.google.com/goto?url=CAESYQHEIkXXdewACE0i3Pob1KCBPIj-rXF82cmPBV-fLgJoapVDdx4KWoR63JbOFqPD6NjKEskdoivuGVStwFjVDI9uMuDxR0HcH5nUqOXql5gywT0epjFvRW_mES0Ws4FY5IE&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>CNN, 4 hours ago</sub>  
  View Canadian Imperial Bank of Commerce CM stock quote prices, financial information, real-time forecasts, and company news from CNN.
- [Royal Bank of Canada Stock (RY) Closed Down by 3.28% on Dec 10: What Investors Need To Know](https://www.google.com/goto?url=CAESjQEBxCJF10QVFRUYGTeXrhI3td0YsOpP6TZISxAFl1K252M9P4rS1FkUusS6ePSRufso7Jg_hqTD6MTT1su4s6e4AAnxlwtVpwE2y6dX9wWndFkcDa4C0mOhAa-W7jTbaSe-CIL0DqhrNJqIsvz3mJzIwP1DP6-aAu4jkdWzmET-GfEXrQOzjoZ05ZGaXv8&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>TradingKey, 17 hours ago</sub>  
  Royal Bank of Canada shares declined due to credit concerns and margin headwinds.Central bank monetary easing compressed net interest margins and pressured...
- [Broadcom Stock Just Took a 15% Price Target Cut After Earnings, but One Analyst Still Sees 50% Upside. Is It a Buy?](https://www.google.com/goto?url=CAESgAIBxCJF19HKvtCni6yA67IxGEkoLHCBVR17GkCytLHMpAqgX4Ym7f_ZOs5giwMrd_89h2KpN-IGRMPGBE-3UHIihTmw-JgCUtURG41uNC-QOP_-Qp8teDrdg56rMoE-R46aauWw0YVysA-xqZPN5xgqhXyWcV9mMIEnieBoO6otJfgRl8V3TRk204DbUypBTNFz2gcEy6ZPP6aobRG9G36ncYOzDy96ic3PKlghyJ6O97XIm63usLd-_vTiRZaCoOjbEJWg6PZ1zWbYJ0ggyYukcF15usjLWs92xj25mkVOLXwj3-ihDSRKo_nqi1cBHekqsnIqylsmVBPwzzB6-GLq&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>The Globe and Mail, 20 hours ago</sub>  
  Detailed price information for Royal Bank of Canada (RY-N) from The Globe and Mail including charting and trades.
- [Royal Bank Of Canada (TSX:RY) Dropped, What Is Behind The Latest Attention?](https://www.google.com/goto?url=CAESxwEBxCJF18V7sYoihIHPapcRX9D0fFjm_PEw8YrSf0UBFxXB8ufchq8SuI_Y-INQrmxO3u24tOzvh_fpzYBltGxHr2bL4SYwR7f4qoT85aiGGTS5ZeXE0VMMRNTMo2IDl4ZT__54sVeeo4wUH52vTrZKLC3re2KVwEHZTyVJp70RJCdbtyJrFv9T7f0oqoKDlY1ft-OWcj_tgYsbWIE8C2SuWyfGViBp0WzPxH8E-yTethS2FUTs6FDWfcBhJvM1Ygjky4_pVo1V&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>Simply Wall St, 13 hours ago</sub>  
  Royal Bank of Canada (TSX:RY) has raised its prime rate by 25 basis points to 4.95% following fresh quarterly and full year results, recent bond issuance...
- [Royal Bank of Canada stock drops more than 2% after persistent pressure below key moving averages](https://www.google.com/goto?url=CAESigEBxCJF1_NsivPwsl_nBKouSqfeOjI7hOTV-frl03G0WvSjdp91DLgZIN7YJ-2oRhHTcUsl-yL-2-yt5AUaNR_DIPiXxQcrSux-WUwv2Otyeit0RAi7ijs4soyRPNz5kJV5EHlq2xYTG2H-Z8oChfvECwdmdwIr2rLxdMW8zGNVsNc-kFArTzjeoPg&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>Traders Union, 18 hours ago</sub>  
  Royal Bank of Canada (RY) fell 2.01% to C$262.45 in the session, remaining under pressure as the price stayed below both its 50-day and 200-day simple...
- [Dividend Announcements: November 28 - December 4, 2026](https://www.google.com/goto?url=CAESlwEBxCJF1x-UvgwJ71GKlCBZFK-emGAxPsSXKrLutttAkqV8w5Rdl2Cbx56MMzDy1zXrUkcOjl0cs-d5cjSDH_5Z6itYUyT1hHLHRzMbNMWmSX_vjaN6ngr_0eKTMMkH3XRFFvH5yGG8LmWdy09UfDwHzNrOuHZSOPk_i5LJfMNkUg5-S1bDiQeuZJmB8Rj9DXkRdys-XQcl&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  I monitor dividend announcements across 1,200+ stocks, focusing on dividend growth streaks, safety, and valuation to identify conviction opportunities.
- [RY Dec 2026 230.000 call (RY261218C00230000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXSbUD243AloksyRAx9TlVpoEBO2k2Zfj50o-0AkPWH_wg0SVCx1HyoXRXYUXYKYg0FJ6t9Cy1f023lcyJjUIDjoE5AlGAVeJtiZv9gubQyubzdkhEtaD4FeaNVwZVhxU7shoJhuTYhjo6vhs1&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest RY Dec 2026 230.000 call (RY261218C00230000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Royal Bank of Canada (TSX:RY) Raises Its Quarterly Dividend After Record Profit](https://www.google.com/goto?url=CAEStQEBxCJF14v18uYL0bmcgMemtEu_ZtQAxjWy0Nj9i12BgG0qX3ETS0jCCjUW3EZKhil365Isbs2iq-KPR5m8M6bttlHOLUBdEU4jS5hbsR12kuhGw6fKcm9CwqFvAolDhQ3vFKWmS3MjLkmx8kODpGn8t556r4f-Mta7rUxThap9wa22Ps6RuYyV216VLCCWw2Fwn44CFUA35uiRMdfdA8IvFpP4SfnH7kUnSU3LEZVxX1nyBv7v&gsessionid=8ChJJBtiwcqtDEvVWpJ01PC8PGa2h91DddbXTkcjoNEsNCWV7VZjVA)  
  <sub>Kalkine Media, 17 hours ago</sub>  
  Royal Bank of Canada is Canada's largest bank by market value. Key details on the company and related Canadian market context.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 181.40 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 189.09 (-4.1%), 50d 195.47 (-7.2%), 200d 192.67 (-5.8%); 50d above 200d
Momentum: RSI(14) 33.3 | MACD -3.775 vs signal -3.368 (histogram -0.407)
Returns: 1d +0.1% | 5d -4.3% | 1m -10.9% | 3m -11.6%
52-week range: 157.85 - 217.87 (now 39.2% of the way up)
Volatility: ATR(14) 3.84 (2.1% of price) | annualised 20d 23.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 249.59B
Valuation: trailing P/E 15.86 | forward P/E 13.02 | P/B 2.63 | PEG n/a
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
Price target: mean 204.68 (+12.8% vs last close), range 183.69 - 221.73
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

- [Teva Pharmaceutical Industries (TEVA) Stock Chart](https://www.stocktitan.net/charts/TEVA/)  
  <sub>StockTitan, 4 hours ago</sub>  
  TEVA stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [Teva: 3 Key Takeaways for Long-Term Investors](https://finance.yahoo.com/markets/stocks/articles/teva-3-key-takeaways-long-235002858.html)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  On its third-quarter 2026 earnings call, held on Nov. 3, 2026, Teva (NYSE:TEVA) announced that its transition toward specialized biopharmaceuticals--drugs...
- [Deckers Outdoor Corporation (DECK) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZAHEIkXXt9MBWrwx9gNT-flIESe-5ynBdF7RxAp05uCQMm1LSb-giZO6X_cLesAzrX9etir2xr9DCqU7-KPs9SnBAqRsPx5JwfVeoU6OdlsS_DZa3P41dPFvCdQTXzuxKcCmx20&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest Deckers Outdoor Corporation (DECK) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [AMRX vs CRMD stock comparison - side by side](https://www.google.com/goto?url=CAESawHEIkXXsDkRM23v7arhqB34_waFNKz-_u5MIum7y5ntJcjBLSsKFWuGGnuQEiXn-FpdHWiVg_Fz5rMPPMpOxykPPCo1dQvcmvq3AhzMVrqM18qvotszpvltEQT7HfggQmFT04TVyhg4MVH_&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>Quantisnow, 4 hours ago</sub>  
  Compare AMRX and CRMD side by side: market cap, price performance, sector, SEC filings, analyst ratings and insider activity.
- [IXUS, TEVA, NU, PDD: Large Inflows Detected at ETF](https://www.google.com/goto?url=CAEShwEBxCJF15LvwH56S_nurLxckcPPUXUH7f3jfURkcqojFSKEBjG-nKIzlNWEsq48rA9Pe5jpY6A7HW5geuRazUZcoj8Pt-mhL26XeY6_QOwirqFs2ZcGGccQHs0r1qitXGXAgSkRY8S88PrFLee7m5TRzUver8SK-Q2TtU2dVkfdbVmF2zJFkYQ&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the iShares Core MSCI Total...
- [Thu: Ormat continues slide](https://www.google.com/goto?url=CAESgwEBxCJF17_owAWBdo2w5GSNadEDZJBJHrfiJumFfykn4MD6XK8G3sv7QLbdURvmaDiELo7Dqk0sBxvcR0_siJDLhev4PT9FBC5NfuppZRSJS7CDtr8vyr499wcYn11FWvJ4aiPTndxEcnz3b_Yo8Xz51u0ougeeAInbHBgziFbxcaI7PA&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>Globes - Israel Business News, 22 hours ago</sub>  
  As the market fell today, Ormat continued to decline after announcing a stock offering earlier this week, which raised concerns among investors about...
- [Acetazolamide Market Size, Share & Forecast 2036](https://www.google.com/goto?url=CAESbgHEIkXXhq5RUStfzUI30q2kBxt9M4QcAqRI5jlPysapftapHxiND_Sj5pMBoTxTLA94x15VMGbKNd4woA7ECImRq0lBFEra_9QqahlhY6AGvNGrpizvOPjmc5xX_glAQxB_RxHL64Gf2dGxMsrx&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>Fact.MR, 20 hours ago</sub>  
  Acetazolamide market is projected to grow from USD 260.0 million in 2026 to USD 403.8 million by 2036 at a 4.5% CAGR, led by Sun Pharmaceutical Industries...
- [BX Liq (BTAIQ) Stock Price, News & Analysis](https://www.google.com/goto?url=CAESZgHEIkXXaULndnZvozTwoK4QZ1FlJnIY0azbsM0VXdK2gA6m_V8K5cPtAu5dfUPqAChhsJsPBRXqrymUv61-Ov37YAgad45VyzoWPtStGxTfmTepR1vEJnEes5HPsx-o26LKjyzgQQ&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>StockTitan, 11 hours ago</sub>  
  Get BTAIQ stock price & share price, chart, and complete overview. Includes news, SEC filings, earnings dates, insider trades, and key financials.
- [BX Liquidation named in Nasdaq stock removal notice | BTAIQ SEC Filing - Form 25-NSE](https://www.google.com/goto?url=CAESpgEBxCJF1xz6SNiNRFLAbd8nPxzSVEp6iPp63f7cUi6ZUA1ZrtqT5cprJwGJWIrK03_qYuSifBZihGxnxCnE_SgywnZcZ-xtrj0SDnku8yY5CgQVu4AxVWW0-vi37fBSiebcFx6DC3t1hRkc83G7o5KnWcWNPec7idIWX-8GwDy44C1zjF2Lski3gRB7Xe3QEyNk2N86ikSiqoeq25t6-UBknQGPvqh4&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>StockTitan, 19 hours ago</sub>  
  The notice covers removal from listing and/or withdrawal of Section 12(b) registration. The filing record identifies BioXcel Therapeutics as the issuer.
- [Teva Pharmaceutical Industries Ltd (TEVA) Shares Fall 3.1% -- What GF Score of 59 Tells Investors](https://www.google.com/goto?url=CAESvgEBxCJF1-dSTfKlkFbZna-hwvOvgmZXT_VNEALzGNAQ7p1OOoRMu9IvbqZstmOP7th5ieimkNzasH8GivKCSdsOImKqd8Mp_FYajWS4u2pzG0njLjDzmzShwPkGam0_mD3Kdql8UdxszR6hxk5wXaJ-Q40pQ89PtAAPfGwbx1pmlsQjdUq6gPystfyHhYRJnT-A_xNj-GwnLvcnEgYeosyDHuizUt1AvSJ4GY6T9oOduG1M2h2pikvWh4ae7MLD&gsessionid=u46znDcAHRLhM46x6COGO1l6PsplXqRiFT_GY20FWjcKUa0YSeYogg)  
  <sub>GuruFocus, 15 hours ago</sub>  
  Teva Pharmaceutical Industries Ltd (TEVA) shares fell 3.1% to $37.22, extending a 1-week decline of 6.3% and a 1-month decline of 12.2%. T.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.13 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 40.02 (-7.2%), 50d 40.63 (-8.6%), 200d 35.61 (+4.3%); 50d above 200d
Momentum: RSI(14) 34.4 | MACD -0.828 vs signal -0.485 (histogram -0.343)
Returns: 1d -0.2% | 5d -8.0% | 1m -14.1% | 3m -4.1%
52-week range: 28.35 - 44.50 (now 54.4% of the way up)
Volatility: ATR(14) 1.34 (3.6% of price) | annualised 20d 41.9%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 43.33B
Valuation: trailing P/E 86.36 | forward P/E 11.86 | P/B 5.43 | PEG n/a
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
Price target: mean 50.47 (+35.9% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 75.1%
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

- [Bimergen Energy and Avalon Advanced Materials Interviews to Air Nationally on the RedChip Small Stocks, Big Money(TM) Show on Bloomberg TV](https://www.newspressnow.com/news/national_news/business/bimergen-energy-and-avalon-advanced-materials-interviews-to-air-nationally-on-the-redchip-small-stocks/article_44dc5476-73f6-536a-b449-d7b63a6ed417.html)  
  <sub>News-Press NOW, 41 minutes ago</sub>  
  ORLANDO, FL / ACCESS Newswire / December 11, 2026 / RedChip Companies will air interviews with Bimergen Energy (NYSE American:BESS) and Avalon Advanced...
- [Bimergen Energy and Avalon Get TV Interviews Dec. 12](https://www.stocktitan.net/news/BESS/bimergen-energy-and-avalon-advanced-materials-interviews-to-air-ofm087i22hzv.html)  
  <sub>StockTitan, 43 minutes ago</sub>  
  RedChip's sponsored Bloomberg TV show airs at 7 p.m. ET, covering Bimergen's 33 battery storage projects and Avalon's proposed lithium refinery.
- [LASE Corp. (LASE) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXwXEYNW5fycVDac-Xtpf6ZPqU9MCbEbYsoyc6SdeNQVc51avlgSUq8X2-Sc-ry_bsMZTGJqZXTusUWi9kV0rN2m0dHOq60BzRaZ0MLc-VtqIRWWAjWMMNUpfMPbyaWg&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest LASE Corp. (LASE) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [(AMAX) Investment Strategy and Analysis (AMAX:CA)](https://www.google.com/goto?url=CAESmgEBxCJF17lXiL_3WPMn4OOMzYR5SwNQNVvfxw5CCOtfDCI-so9m2EXnqTD-_xgq7cwVIxWr2yCxDh6Onb4PRiVYvQuSo3UtDt_RMU000TGg6Li-u9zTon_8qt8bvV3yrFc_QpE9_zLcKctSFV0TUpEGFSdZ1RMkQ3CwiXyaJbkvo_Gaq473a288_s3r7TRNmhwuuWEIEkMDNLnn&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>Stock Traders Daily, 3 hours ago</sub>  
  Investment Strategy and Analysis for Hamilton Gold Producer YIELD MAXIMIZER TM ETF (AMAX) with Buy/Sell Signals.
- [Foremost Clean Energy and Anixa Biosciences Interviews to Air Nationally on the RedChip Small Stocks, Big Money(TM) Show on CNBC](https://www.google.com/goto?url=CAES0gEBxCJF1-dcl24cEcqRqRIvEx_szInRfSceYNbgBB-QXj_tzZmRMU1ETyuQsH79QGTrdsdLb7ctmLHbjXkmUEJOPRSbPS3IpXddQb9WjjittSWJ-T6Q3zk320961RJ5DVmWjylLGS_gk2KZ1XSFGjH7dgkJTQOzi8xuDNW4ez0C3HMeoWztJ-ubqnvVpnzbt5fSHJcbSdjxgnrrtj7Wi1CrG3ognBy2PRcbzVpEw2vEcufhG6W0thZwwLNopRwWeeGtLlUl0FWL9rnLoV7XnAjeTHo&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>www.newswire.com, 6 hours ago</sub>  
  RedChip Companies will air interviews with Foremost Clean Energy Ltd. (NASDAQ:FMST)(CSE:FAT) and Anixa Biosciences, Inc. (Nasdaq:ANIX) on the RedChip Small.
- [New Balance 790 Herren Khaki - Audi reveals all electric Q6 e tron SUV its first next generation EV](https://www.google.com/goto?url=CAESYwHEIkXXUPaxBj-xQjCz_dcqEY6YiM9S9saBJDg5iXE82uC2i00qUFKFmsCqes8cMp0urRg3Ya1sfU0-hDEUqAvntZvqS6mkt5szSesSwMX3gWj73ZtZ6ZjFpKgTq12a-zmXog&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>tmnotizie.com, 6 hours ago</sub>  
  Shop New Balance 790 Herren Khaki, #9181360, Audi reveals all electric Q6 e tron SUV its first next generation EV, New jersey state usa on Stock Vector...
- [Ocular Therapeutix Grants Equity Awards to 12 New Hires](https://www.google.com/goto?url=CAEStgEBxCJF17GcxqibE0v3R0FmWvow8LN3FPZjClOUa_G_p4nQcm0FOth6cCZW3sYFOIbQao6jmz8210jVpxUbzq62VS_Sdrx-jXdlLrC26Gs_w-qdirtEB33vKMf2Q8ukbVvGrT2EfeRBwGXBXjJQFBJAsE3meKhdMWO3v5ndZBJpbuxZvhStuRbA0js2efqh9mgPhc_l6Jp08lTtfO_oy1wevMrWERcrsKEAJnrBttmfFboFeaMcBA&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>StockTitan, 3 hours ago</sub>  
  The Dec. 7 inducement grants include options to buy up to 90100 shares at $5.76 per share and restricted stock units representing 29700 shares.
- [(SWIN) Daily Stock Insights (SWIN:CA)](https://www.google.com/goto?url=CAESjgEBxCJF1xVypixbeMiAAYV11Clqfr_g0SFFn4xFYkUNolZJ0oWXmaQpA8AX_q80RljQuf8NXvo0aT4zIHKUJBnHIlawuIsBG7VbdH0DG9A9qNEjnxf7U_XOToiaIeQ7HRbr8jdHU6BXCtvm7vNFj1tT54sioXHw_oP2b5R9IgtcFr7Hv1Z3kNXwUDjHvmLa&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>Stock Traders Daily, 16 hours ago</sub>  
  Daily Stock Insights for HAMILTON CHAMPIONS TM Enhanced U.S. Dividend ETF (SWIN) Featuring Buy and Sell Signals.
- [Fat Tyre Electric Bicycle - Fat Man Stock Photos Images and Backgrounds for Free Download](https://www.google.com/goto?url=CAESYwHEIkXXFFv-Vg3oAb0w6aYeYCL7vA5DBxL3DfHlKzhwNwg9sJNRQZdBMYrHk55CsIAgYEoe2zadYaiQ40v0lixsFyvBxwoSTKxa0FAeilDpFwT0bUBZMxP6cUvFY0gJ-52acw&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>tmnotizie.com, 6 hours ago</sub>  
  Top Fat Tyre Electric Bicycle, #9231360, Fat Man Stock Photos Images and Backgrounds for Free Download, Obese People Eating Fast Food Diet Failure Of Fat...
- [MindWave Innovations Launches MindChain Public Testnet](https://www.google.com/goto?url=CAEStgEBxCJF11Q6fOz0gyTRH7RzkGiiGmpKjjPX4L5hAERNriXRIqRuaN-akrXQ21sLdJ-0r340h4qtusXwJWLzaYhadVZz5ZgnN0178Dp4Af0LwJ8dzQEzsq-ISge0tMP0zXExms1mbt_U9hnemoQbZu3AGD3XMWu2m81n9bBCM9_9Af3UQGPk3KFUNiRWw0MpMZyxFy-hNOnu7Opu6xKOOjuXs7uCit49Se1oJV5VZojIeZYiOY0i4w&gsessionid=pmQ87Z3_XAEf8V4B1cTBdh_kgnuEG8i9lYzLQ4d2Y0TGRov_qiTqMg)  
  <sub>StockTitan, 4 hours ago</sub>  
  The 60-day test will gather feedback from developers and validators while security audits wrap up. A mainnet launch date is expected in a later release.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 210.96 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 212.16 (-0.6%), 50d 202.75 (+4.0%), 200d 195.27 (+8.0%); 50d above 200d
Momentum: RSI(14) 52.0 | MACD 1.773 vs signal 2.936 (histogram -1.164)
Returns: 1d +2.1% | 5d -2.9% | 1m -1.0% | 3m +6.8%
52-week range: 166.50 - 248.29 (now 54.4% of the way up)
Volatility: ATR(14) 4.06 (1.9% of price) | annualised 20d 23.7%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 247.58B
Valuation: trailing P/E 9.62 | forward P/E 13.37 | P/B 16.79 | PEG n/a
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
Price target: mean 238.08 (+12.9% vs last close), range 230.00 - 253.00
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

- [Exxon Mobil Holdings (XOM) Stock Moves -1.50%: What You Should Know](https://finance.yahoo.com/markets/stocks/articles/exxon-mobil-holdings-xom-stock-214505303.html)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  Exxon Mobil Holdings (XOM) closed the most recent trading day at $160.87, moving -1.5% from the previous trading session. The stock outperformed the S&P 500...
- [Chevron and Exxon Stocks Fall as Oil Prices Sink. 2 Reasons Why.](https://www.barrons.com/articles/chevron-stock-exxon-oil-prices-e29904c6)  
  <sub>Barron's, 2 hours ago</sub>  
  Chevron and Exxon stocks drop as developments in the U.S. and Israel drag down oil prices—and energy stocks.
- [Exxon vs. Bank of America: Which Dividend Stock Pays You More in 10 Years?](https://www.google.com/goto?url=CAESzwEBxCJF155D_z-UVUgqCQ1M4-w_N6ypzsMaQH8BIerYb9GcMbgraqa_9YvdSSjTURuTSrMzpd5RE6PfISCwrZbsMbBgJrKRItu5PeHgNCZcM7BdcPv_am0iloMyXIRrZNbpfzY5cuU15hfKzOMvsoxiwgtpRz16z2SGQrOEDlVXlgEe_GXboROkrhpEdAcVZiuvNUSAY8sUaSvLB8uzSY8YXxkJnpZKbHKb_ZtwJu6nQAGqT4Jn6f2amEZ-31CBBGsLNDh8wDo6sOR_wOo5TiU&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>TIKR.com, 2 hours ago</sub>  
  Bank of America yields 2.8% and ExxonMobil 2.7%, after dividend raises of 14% in July and 3.9% in October. Bank of America's dividend grew 8% a year from...
- [BP Stock Trades at a Discount: A Buying Opportunity or a Value Trap?](https://www.google.com/goto?url=CAES1QEBxCJF1wb86u8IrhpDIJ63H-jZhAIMrUrhsU4bydM2s8O_UEMJrKIGaPNCNEE6PflHU7fQrP4i_VILgewySP_nFB8d6YSfL6AQLVLQAuP99e4Xxmf_KPojmjINIaiG_iCt4VQeNUEM-V-kOfM2qE2c3SyxISSSnvvGepp3nvCyuleYhsbvNXtzXRywyo5pVIDqFrVR24R15Y0CN_u1GUzzGsg_45XVzsQ2l0SjHm_Vh50pb8gIX-DdWE8GvSOKNU66-pyXZXxYvZbTZQ3WkxwOqzIOizA&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>The Globe and Mail, 11 hours ago</sub>  
  Detailed price information for Exxonmobil Holdings Corp (XOM-N) from The Globe and Mail including charting and trades.
- [Exxon Plans to Spend Up to $30 Billion in 2027 and Still Buy Back $20 Billion in Shares. Can the Cash Cover Both?](https://www.google.com/goto?url=CAESuwEBxCJF10xBVaOul_RTashNZsKIhwUAcKXSceNSEegCkMnnZXtOCZ4pgGPUU1hpqKmOvesT75jNyz6BnKRCMaoTLKWgULCuE6-7k3xG7GYep-YaF9PmU0CZlNAG02hbAIs3pqh1O4FwBcuRZuUsWZlG8qwQWcFcQ6-ZU8UbdOfOI-2SLywTJ2HwA-bfH_HHm8XOqCt8D9L_Kqmz_zlpS3aCML0crAFL4gJGL0VvR4lYBAM_XVgJAqyaAAKY&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>The Motley Fool, 18 hours ago</sub>  
  ExxonMobil (XOM -1.41%) plans to spend up to $30 billion on capital expenditures in 2027 while maintaining an annual share repurchase program of $20 billion...
- [ExxonMobil (NYSE:XOM) Stock Falls 1.5% - What's Next?](https://www.google.com/goto?url=CAESpQEBxCJF17yau4stSyZVzgNDaE55OsP0wtIKWuHnP8BflUHVmF22yh6_sRg0XDRMpdo1hGH1EDi_U3B9MdOCE3u1_CVwEoTNNjFpv4EIj_2bSNxtT8YRB41m82tGIU4HQRRvx77dAvvOJGlfFlzJwZhN3a90Ui7dzvtip84nNvzkuMPU9J_R8pDXWOf2CM8uuh3wp6VlvwZWvb5U9mf-qn6dVv83ih0&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>MarketBeat, 16 hours ago</sub>  
  ExxonMobil (NYSE:XOM) Shares Down 1.5% - Time to Sell?
- [ExxonMobil Holdings Corp. stock underperforms Thursday when compared to competitors](https://www.google.com/goto?url=CAES3QEBxCJF1xlruZB0PI8F8dGAcq0nSyeyY92PD99rCCdWrS1sgkCdIeAdLiW-yPa4ivL4-z_FCgXvCV2Zd1xKrKwGPm1Mn5Uc9Lz9UDAAElyX9gFHgxIjsYyM2XzaOqiAAv5Qr-2C21GBVZuS9hoMNJeio4KU1M1GSxLonUieDxkei0DB20wqk5itIhI-qNRd0E2kIs2CTGPmd5ZLYkuHX7ZW9mV0exe336bYXILvRS9VfhmPDhtNurTXCGSd4bPl_M8LsIN5lxCNihiDiaGtA4yHKSj7MxR64xM407dSLw&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>MarketWatch, 17 hours ago</sub>  
  slipped 1.41% to $161.01 Thursday, on what proved to be an all-around rough trading session for the stock market, with the S&P 500 Index.
- [XOM Jul 2027 115.000 put (XOM270716P00115000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXuCdcH1ZCIFaM3L6pk3SShj7KgQ4WUTf4rhR3qjlffLI5NktlJKyimUsnTbRGgusPj_yboXubc_dnelawSZoWpufgT85_KqHVitz9O40hDdtiDSqx1GBkgSOlTZjAyjrs5MPV0rTtJHGYiOORXw&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest XOM Jul 2027 115.000 put (XOM270716P00115000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Energy Stocks And Industry News: Oil, Gas, Solar, Coal And Nuclear Energy](https://www.google.com/goto?url=CAESxQEBxCJF18CtUqp-OQ4JkQd1-dDccf3GOOgaJPCTdaABevp7r1LMKa_afWNjZ3Rt6SvUXFl84j-Iy8GjXyPLIo7_7tKafDc8gIDSwIFKQQuNqn7WrFMdSVkSMGUextQNRg0sq_fJG59vSbcWh7ScZb1y5TYIxj1JGFUGmSgeH4OvusnzVHluObIygfDl9pvW5bMkL_M6K0xE_R33WtkUzsnlKIiVwNxa-7hiLDzYiDFVjAsw34YsTJyzDt7veJ23CPcPTdsXCw&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>Investor's Business Daily, 21 hours ago</sub>  
  Track the latest news, trends and analysis on oil stocks and energy industry news.
- [Forget Exxon and Chevron. This Group of Energy Stocks is Crushing Them.](https://www.google.com/goto?url=CAESrAEBxCJF17as_NitLcNAmjDktuX4o2Undry09iQv651z39aHWtDStXHmLuTBxHjl7S2UKwsgqWtF22A926FgFxTo5F6nU7QuOXYW43k-Y9roT54_GeakvFM8u0YT__xFfeWvfTXK7bgFDr4bq4aUAVXby7uTPepnyFQg-gFD01GmISsGhggNIGBEEwLFSv4dDxL6mklc5whOPCRYvCCkSh6X90uFnEBXpM4tUCRQ&gsessionid=_9x-lnSjVaye-4sDE87vRAMlrwvduGMelzvNNOFAyD2S8IjCJ2SWNQ)  
  <sub>The Motley Fool, 20 hours ago</sub>  
  Refiner stocks have far outperformed the oil majors this year due to a lack of refining capacity.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 153.81 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 161.55 (-4.8%), 50d 168.75 (-8.9%), 200d 157.58 (-2.4%); 50d above 200d
Momentum: RSI(14) 31.9 | MACD -2.431 vs signal -2.398 (histogram -0.033)
Returns: 1d -4.5% | 5d -5.2% | 1m -7.7% | 3m -6.8%
52-week range: 114.68 - 187.25 (now 53.9% of the way up)
Volatility: ATR(14) 3.73 (2.4% of price) | annualised 20d 25.4%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 627.43B
Valuation: trailing P/E 15.78 | forward P/E 12.42 | P/B 2.36 | PEG n/a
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
Price target: mean 184.50 (+20.0% vs last close), range 162.00 - 213.00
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.24 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 26.39 (-0.6%), 50d 27.07 (-3.1%), 200d 27.45 (-4.4%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -0.164 vs signal -0.197 (histogram 0.033)
Returns: 1d -0.2% | 5d -0.9% | 1m -0.5% | 3m -9.4%
52-week range: 25.44 - 29.49 (now 19.8% of the way up)
Volatility: ATR(14) 0.22 (0.8% of price) | annualised 20d 10.8%
Volume: 0.05x the 20-day average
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
Three-year record: +10.8% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 27.60M | fund size: 724.22M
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.73 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 29.63 (-3.0%), 50d 31.51 (-8.8%), 200d 30.10 (-4.6%); 50d above 200d
Momentum: RSI(14) 31.1 | MACD -0.587 vs signal -0.634 (histogram 0.047)
Returns: 1d -2.0% | 5d -3.5% | 1m -6.8% | 3m -13.3%
52-week range: 22.36 - 34.10 (now 54.3% of the way up)
Volatility: ATR(14) 0.44 (1.5% of price) | annualised 20d 17.3%
Volume: 0.12x the 20-day average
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
Three-year record: +13.8% a year | beta to the market 1.09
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
Share count change: 1 week: -17.7% (-335.15M) over 9d | 1 month: -13.3% (-240.17M) over 30d
Shares outstanding: 54.39M | fund size: 1.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Discipline and Rules-Based Execution in EMB Response](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0d6ad916446988e93f5578c62e8e&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f12%2fDiscipline_and_Rules-Based_Execution_in_EMB_Response_121026042201_1796937721.html&c=16135147479879505756&mkt=en-us)  
  <sub>Stock Traders Daily, 25h ago</sub>  
  Ishares J.p. Morgan Usd Emerging Markets Bond Etf (EMB) movements set the tone for institutional models. Discipline and Rules-Based Execution in EMB Response ...
- [志宏物流、盛德鑫泰、壹心医疗……钟楼一批项目有新进展！](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0d6ad916446988e93f5578c62e8e&url=https%3a%2f%2ffinance.sina.com.cn%2fwm%2f2026-12-11%2fdoc-inkctvir4996048.shtml&c=17970946964941883886&mkt=en-us)  
  <sub>新浪财经, 9h ago</sub>  
  龙头领跑之外，一批细分领域科创项目加速成长。谋行科技紧凑型EMB系统研发与软件服务平台项目厂房改造、设备定制有序推进。企业核心团队拥有数十年汽车制动研发经验，实现EMB软硬件全栈自研，摆脱国外技术方案依赖。项目总投资2000万元，立足本地供应链资源实现零部件本地化采购，瞄准无人物流车、电动两轮车、A00级微型轿车等差异化赛道，达产后可形成年产10万套紧凑型电子机械制动系统供应能力，预计年销售收入约 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.18 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 90.39 (-0.2%), 50d 91.07 (-1.0%), 200d 94.09 (-4.2%); 50d below 200d
Momentum: RSI(14) 43.8 | MACD -0.357 vs signal -0.385 (histogram 0.029)
Returns: 1d +0.0% | 5d +0.1% | 1m -2.1% | 3m -3.3%
52-week range: 89.72 - 97.74 (now 5.7% of the way up)
Volatility: ATR(14) 0.44 (0.5% of price) | annualised 20d 6.8%
Volume: 0.13x the 20-day average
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
Three-year record: +6.9% a year | beta to the market 1.02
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
Share count change: 1 week: -1.4% (-186.63M) over 7d | 1 month: +1.3% (173.92M) over 30d
Shares outstanding: 148.99M | fund size: 13.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ High Yield Corporate Bond ETF (HYG)](https://ca.finance.yahoo.com/quote/HYG/options/?date=1798675200&straddle=true)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  View the basic HYG option chain and compare options of iShares iBoxx $ High Yield Corporate Bond ETF on Yahoo Finance.
- [Wells Fargo Investment Institute lowers equity price targets across the board](https://seekingalpha.com/news/4681346-wells-fargo-investment-institute-lowers-equity-price-targets-across-the-board)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Wells Fargo Investment Institute cuts targets, downgrading Materials and Consumer Discretionary, with the top 10 S&P 500 stocks near 40% of market cap.
- [Did the Fed Just Go Too Far in Hiking Rates? Cracks in AI Debt and Riskier Credit Say So.](https://www.google.com/goto?url=CAESkQEBxCJF17ywTMaEPgP6bNEV_pfLDb6G5QU37W_S8kbuDsc7BWhP7AWU4Wq9EsVo5b1tSX6PpZtWt9V7sFhLdAEYqxw5pCBfRfEAxzfzi8b4g-16nQxX4rjb6XykIAwXYZzw7ZetMtnlGkc41XdZExrAP16f_GFCdwVFeG9g6JW2MILiJz3Mg0trjgtHY6j6__36&gsessionid=CNWtkPvweLjYZo2rM1uOHh_hAK98wRYdeRed9Js7QmV30E4GIS0hkQ)  
  <sub>富途牛牛, 17 hours ago</sub>  
  ByJoy Wiltermuth and Isabel Wang Wall Street just logged its ugliest day more than a month. A hawkish Fed is starting to choke off AI's debt lifeline.
- [Vanguard sees room for fewer 2027 rate hikes than the Fed projects](https://www.google.com/goto?url=CAES5QEBxCJF1ygrDdK9p6HjiDwf4MU4l1ls9ZoWgOQxwlzQUjk3-FRKAje5DANYDTWQjoWI5C0UMXT52MIwPLyFi_ht45-lpObeaAw2qRIxiCJMMaOVfFrLPL2pwiwfVHU5xu8fzvS3BiPHlUGd1zWeFdeI18Klt_-pvREY_gAE7khUcTd6oGHXopVug8ZsWODQn1-0ncXKAjbj3UJ102QcGPzasXFgA28NbP25wq3nUsg3GsiF7sBgDgsByiEwtFNZqx7FnDYg2nnbgudAj4KWqws_bYExKblX4oyNmZ21LtCynMsrnVx6&gsessionid=CNWtkPvweLjYZo2rM1uOHh_hAK98wRYdeRed9Js7QmV30E4GIS0hkQ)  
  <sub>Seeking Alpha, 23 minutes ago</sub>  
  Vanguard indicated that the Federal Reserve may ultimately deliver fewer interest-rate increases in 2027 than its latest projections imply. Learn more here.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.03 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 76.42 (-0.5%), 50d 76.87 (-1.1%), 200d 78.91 (-3.7%); 50d below 200d
Momentum: RSI(14) 36.1 | MACD -0.264 vs signal -0.249 (histogram -0.015)
Returns: 1d +0.1% | 5d -0.4% | 1m -1.7% | 3m -3.2%
52-week range: 75.95 - 81.18 (now 1.4% of the way up)
Volatility: ATR(14) 0.26 (0.3% of price) | annualised 20d 3.3%
Volume: 0.05x the 20-day average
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
Three-year record: +6.3% a year | beta to the market 0.58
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
Direction: flat (1 month)
Share count change: 1 week: -1.3% (-219.85M) over 9d | 1 month: -0.3% (-60.49M) over 30d
Shares outstanding: 228.18M | fund size: 17.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Can 60/40 Asset Allocation Protect Your Portfolio From Heavy Losses?](https://www.moomoo.com/community/feed/how-can-60-40-asset-allocation-protect-your-portfolio-from-117767415529478)  
  <sub>Moomoo, 3 hours ago</sub>  
  From January 4, 2010 to December 10, 2026, a portfolio invested entirely in $SPDR S&P 500 ETF (SPY.US)$ returned 13.32% annualized, with 17.13% annualized...
- [Vanguard sees room for fewer 2027 rate hikes than the Fed projects](https://seekingalpha.com/news/4681643-vanguard-sees-room-for-fewer-2027-rate-hikes-than-the-fed-projects?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 21 minutes ago</sub>  
  Vanguard indicated that the Federal Reserve may ultimately deliver fewer interest-rate increases in 2027 than its latest projections imply. Learn more here.
- [The Bond Rally Faces a Reality Check](https://www.google.com/goto?url=CAESjQEBxCJF1xgDgwK5wOjkTx4dpieBiLw2RKnfQjxblCYaAHVkdMMpo_PtUvLUVdPqYHHVMkZkUnTN0MHr5srEyOulqQAasL1XMpsU--Xzi2kCNonlt75Oi7P9zokaGT9yM7O1O3EWBwrXhiwM-NwqmAPc3oGPUO9t-cVrAqpt9ya_z1C2uSTY14M3i_Hf9Ac&gsessionid=iBM5zFEngvqBZgOIB1V4mUToCio60vJzHddvWYAUDWUC9g4Ne48b-g)  
  <sub>Investing.com, 22 hours ago</sub>  
  Market Analysis by James Picerno covering: Vanguard Total Bond Market Index Fund ETF Shares, iShares 1-3 Year Treasury Bond ETF, iShares 7-10 Year Treasury...
- [Wells Fargo Investment Institute lowers equity price targets across the board](https://www.google.com/goto?url=CAESrwEBxCJF1wa026ueiBaIG5Hi7vjNjf7dmMBT0QruhpSIm1quQR-hzX7TQvBS1Eno-5ZbCd7k3fv9PcAwidQ3Ipk6-hqkxpZViac0u3h-irkxsZHkOqj8TKb9RRgeE4Ly8mxK8dPEvzoaNSig1VObEKKg8vQftyn_9PUUWJ940RD5_kDty2QO2K7eWTWn4eHFPFbHDKP_eHQSF9OLTGmlq2VsCpkQxUdvPksW3xaBpf2c&gsessionid=iBM5zFEngvqBZgOIB1V4mUToCio60vJzHddvWYAUDWUC9g4Ne48b-g)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Wells Fargo Investment Institute cuts targets, downgrading Materials and Consumer Discretionary, with the top 10 S&P 500 stocks near 40% of market cap.
- [Moving Averages of the Ivy Portfolio and S&P 500: November 2026](https://www.google.com/goto?url=CAESuAEBxCJF108pyRKbrUuo91yOJ_aj-8C2hEKSFYhzVxNnJz1rs5D77GUZWzFjueQi5xg66PiA5gcWD_gttUMwNz1QIPY7rmXlxxC4um_YryqNkG340zTYwtcoLCZGk-6wLpMXJB1Q3yM_Mlq4-JEDPAxr-iAb2W5Gn-jW3QRknbHCJaQNJNfEdUiux2W2Ei23bTNU_G9H3H4NEw4KXnys3-o_kZfXQgNoXsnzkYfONQkzG_KJJTRyGH7W&gsessionid=iBM5zFEngvqBZgOIB1V4mUToCio60vJzHddvWYAUDWUC9g4Ne48b-g)  
  <sub>Advisor Perspectives, 20 hours ago</sub>  
  Valid until the market close on December 31, 2026 This article provides an update on the monthly moving averages we track for the S&P 500 and the Ivy...
- [iS.V-iShs iBds Dec 37 T.C.ETF R (I37B.DU) Seasonal returns chart](https://www.google.com/goto?url=CAEScwHEIkXX1yVzuXIeS_3ykKOkTmrwGjGerMp8x_EoOQGN6-Zya_ndiRARaWKseH1UuMW-Mrj3jbsUcQEle8vCblR0eBOspk1k4L4WDWYUTsuCuzqXmL4oPfyXrnvCuqJWKv0PLwkIWq2ESs92mPxC9741lsM&gsessionid=iBM5zFEngvqBZgOIB1V4mUToCio60vJzHddvWYAUDWUC9g4Ne48b-g)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  iS.V-iShs iBds Dec 37 T.C.ETF R (I37B.DU) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [IEF Dec 2026 107.000 call (IEF261218C00107000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX0TMTroNrorVapGWeM6_Mx2ZSnXnMcaSmMl9A4tMF2vavKQAMWmRWq_WyuLQgPKQJzfpbHz2dYyMX9SYWAg3DPGCbN35s5Q_BVVn_Lkh5H540xBz8Pex6WXKGBpVdhQVmMW1nKHjq-eWO9SxweA&gsessionid=iBM5zFEngvqBZgOIB1V4mUToCio60vJzHddvWYAUDWUC9g4Ne48b-g)  
  <sub>Yahoo Finance UK, 18 hours ago</sub>  
  Find the latest IEF Dec 2026 107.000 call (IEF261218C00107000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.83 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 91.06 (+0.9%), 50d 90.73 (+1.2%), 200d 93.10 (-1.4%); 50d below 200d
Momentum: RSI(14) 60.0 | MACD 0.110 vs signal 0.061 (histogram 0.049)
Returns: 1d +0.3% | 5d +1.1% | 1m +1.0% | 3m +1.0%
52-week range: 88.92 - 97.99 (now 32.1% of the way up)
Volatility: ATR(14) 0.48 (0.5% of price) | annualised 20d 6.8%
Volume: 0.10x the 20-day average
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
Three-year record: +2.8% a year | beta to the market 1.20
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
Share count change: 1 week: +5.2% (2.25B) over 9d | 1 month: +5.3% (2.32B) over 30d
Shares outstanding: 499.64M | fund size: 45.88B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Midcap vs. smallcap ETF outlook: IJH, VO, IJR, IWM and VB compared](https://sg.finance.yahoo.com/news/midcap-vs-smallcap-etf-outlook-205454124.html)  
  <sub>Yahoo Finance Singapore, 18 hours ago</sub>  
  Investing.com -- Mid and small caps are falling together on Dec 10, 2026. IJH is −2.70%, IJR −2.82%, IWM −2.75%, VO −2.76% and VB −2.75%,...
- [What ETF Investors Are Buying and Selling This Year](https://www.google.com/goto?url=CAESsAEBxCJF18ozpDPcpjSEC4QxYXEqRZ0FqrTe8t4ChQOLgsV3RvJ-XnfHPq9uHllxOADS7mYfi3OcW3pH5tdT8rc94WoWEPS9tKYgoxTTfq1lPAE8TQEUf3NpFQIt_7dGHgdNGvztBdVueyolG4zWnbtMmpF1KLQhJzsDBaDieDFzdOY3afylhbZUE4bCGzu_mBcch-o_Kul4GvtXvXPai9Dhfn5B3VJ_9kVkiqWFigqn9Q&gsessionid=LwZcvcMX7cAtbSQ8byixoUQBFgygr1oFgNKguypWwhQQX92glViwlw)  
  <sub>Bloomberg, 22 hours ago</sub>  
  Investors use ETFs to put money to work, hedge their bets or simply stay in the game.
- [Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ), iShares MSCI Brazil Small-Cap ETF (EWZS), iShares MSCI Taiwan ETF (EWT), iShares MSCI Japan](https://www.google.com/goto?url=CAESiwEBxCJF1wZ9nmD3UTzXQuSu20dFb-TvhPGk7p644whznRm1bTTdpWVhLKti_cX3Mw7DZonpsEgz3ylr_mPVbBtUjZstPoVvBua7XBgjhMkcAy4NouS45gPchB-QBZ5-QH51HvHizSpUgXBOr_wTa94leTWiwWKnPmm3FgmYieH_RkD9N0rC23Ym0JGS&gsessionid=LwZcvcMX7cAtbSQ8byixoUQBFgygr1oFgNKguypWwhQQX92glViwlw)  
  <sub>Binance, 6 hours ago</sub>  
  Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ),...
- [Why is iShares Russell 2000 ETF sliding today? By Investing.com](https://www.google.com/goto?url=CAESpQEBxCJF1-fRzC79ZskzrV67vTXtSxdU11iiJpmQ8m_i6BENuk_tRqpXNN-VbnPbztr7PFkw0PqKwEf3nLiPNnf5aaLCWeybdTLgj1MeTAuEfZxSZKL8qQkPyzgHxe9n-Np5e46pYPv7J7KyHnBcZAPKvyG0DzOZRVq6UDML4Ao1o9UUoJNyPSRErrjNIOWqXi7Mm-RD7O7tLEnL2-d8qI33rapH-1w&gsessionid=LwZcvcMX7cAtbSQ8byixoUQBFgygr1oFgNKguypWwhQQX92glViwlw)  
  <sub>Investing.com Nigeria, 19 hours ago</sub>  
  Investing.com -- The iShares Russell 2000 ETF fell 2.7% in afternoon trading to reach $265.06, as this morning's November Consumer Price Index report...
- [The Fed Just Hit Peak Hawk (NASDAQ:SHY)](https://www.google.com/goto?url=CAESnQEBxCJF19S4O2GbXbIbCZNM1Sb4GPa0ro0EnU3UvA80Bp4Rkcvaq_2TP3_hAj-b54dUnI75fYvS0aeeZPZbbgULQtJQwp3hsBLOjy9xr1XYB_u95p1TYbWLZZQLWAqAGZ3QOr2655hWkXk_lFlr-My25MmltISehjWhcUraRzLg-yi_nVH2BmxM0qqzaEmf3sv4HvAmEQUuX0BrIRW2&gsessionid=LwZcvcMX7cAtbSQ8byixoUQBFgygr1oFgNKguypWwhQQX92glViwlw)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  The Fed's 4%-4.25% rate and two projected 2027 hikes were priced in; weakening data could mean fewer hikes despite a 2027 core PCE forecast of 2.7%.
- [Corning Falls 7% as Broader Market Sell-Off Hits Major Index ETFs](https://www.google.com/goto?url=CAESaQHEIkXX3jvmjaqnaTeVhNGBmezufMw6pdiEfkaJpfh2ys_6S7NBJmJkKvEhbH8489rI_nC5TThtt6lz8a-h5309-Jg1RGSBD_gn8Xi07ETzxt_pjKbjjlef4f-b_YHSwz4_ATqLKF_j7A&gsessionid=LwZcvcMX7cAtbSQ8byixoUQBFgygr1oFgNKguypWwhQQX92glViwlw)  
  <sub>www.tokenpost.com, 20 hours ago</sub>  
  Corning Incorporated traded at $100.49 at 1:13 p.m. ET Thursday, down $8.02 on the day. SPY, DIA, QQQ and IWM each fell more than 2%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 263.60 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 270.34 (-2.5%), 50d 274.97 (-4.1%), 200d 280.07 (-5.9%); 50d below 200d
Momentum: RSI(14) 38.7 | MACD -2.060 vs signal -1.559 (histogram -0.501)
Returns: 1d -0.2% | 5d -4.4% | 1m -6.9% | 3m -8.4%
52-week range: 239.61 - 305.09 (now 36.6% of the way up)
Volatility: ATR(14) 4.87 (1.8% of price) | annualised 20d 24.9%
Volume: 0.12x the 20-day average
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
Three-year record: +14.7% a year | beta to the market 1.28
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
Weighted price target: +13.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 281.05M | fund size: 74.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0d231f44426895f626ff1f9de104&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 24h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0d231f44426895f626ff1f9de104&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aBTQ%3aUSD&c=13194969716121565077&mkt=en-us)  
  <sub>FT Markets, 28h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [债券指数ETF-iShares iBoxx投资级公司债收涨0.09%，成交额25.12亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0d231f44426895f626ff1f9de104&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-11%2fdoc-inkcsyct3500752.shtml&c=14729475645960876172&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月11日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收涨0.09%，报103.75美元，成交额25.12亿美元，市值342.58亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.93 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 103.40 (+0.5%), 50d 103.41 (+0.5%), 200d 106.62 (-2.5%); 50d below 200d
Momentum: RSI(14) 55.8 | MACD -0.016 vs signal -0.068 (histogram 0.052)
Returns: 1d +0.2% | 5d +0.7% | 1m -0.0% | 3m -0.4%
52-week range: 101.83 - 111.72 (now 21.2% of the way up)
Volatility: ATR(14) 0.50 (0.5% of price) | annualised 20d 5.6%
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
Three-year record: +3.4% a year | beta to the market 1.23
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
Share count change: 1 week: +5.1% (1.64B) over 9d | 1 month: +5.8% (1.84B) over 30d
Shares outstanding: 323.52M | fund size: 33.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Prediction: This S&P 500 ETF Will Outperform the S&P 500 Over the Next Decade. Here's Why.](https://www.nasdaq.com/articles/prediction-sp-500-etf-will-outperform-sp-500-over-next-decade-heres-why)  
  <sub>Nasdaq, 5 hours ago</sub>  
  Key PointsThe Invesco S&P 500 Equal Weight ETF holds the same companies as the S&P 500 but gives each roughly equal weight.
- [Should You Invest in the Invesco S&P 500 Equal Weight Financials ETF (RSPF)?](https://finance.yahoo.com/markets/stocks/articles/invest-invesco-p-500-equal-102002200.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  If you're interested in broad exposure to the Financials - Broad segment of the equity market, look no further than the Invesco S&P 500 Equal Weight...
- [QQQE: Diversification At A Premium](https://www.google.com/goto?url=CAEShQEBxCJF12K6ko0-ep3AkpN4ftOLP8pfCdJZzrvufFfZbzZcVaOuXUMnuQz4deplC6oTdx7wrd17EHq_SGtS8JqUWUbZa-XKHC5X5na0eCNRGJQJxv-pc4k8qYqLoOvv9UfbsxBd4Sh6N5xuJIDXGrNKK7GIhUcOfdnZgbSwlq4QKsIHkmmf&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Seeking Alpha, 7 hours ago</sub>  
  Direxion NASDAQ-100 Equal Weighted Index ETF offers diversified Nasdaq exposure, but valuation and sector exposure weaken the case for sustained...
- [Daily Market Internals Report - Thursday, December 10, 2026](https://www.google.com/goto?url=CAESUgHEIkXXqAGY_D7GBK7ZUAR6mSAo7gAz3AbXJYOtE09hJiLFhYKZ0AQ0vZdV9u2Et6uRHjTo6nq0A-BcqL8fsOINLyKAL02jM9l4XREVv3lsNLY&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Howl.Link, 12 hours ago</sub>  
  Breadth broke down hard on Dec 10: only 593 stocks advanced against 3844 decliners (net −3251), % above the 10-day MA fell to 18.5% and Cumulative NH−NL...
- [NVR, Inc. (NVR) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXpUe2y5E08aeAPzMf81KQUxa6D6RIeJW7r5_4gbIMFcmOIaSxsWZYkr9a_5HZPS4KAodJGdxWancUDEiVpcK0aO0RKl-FmU18kCnsLCyptgDBl7ud-cmtznhYU70l&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest NVR, Inc. (NVR) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [NVR, Inc. (NVR) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXCBPPrpEiWyb17cG8_s4ZSkQIn2_iQ0Pne8vjGs98gq4fPVD_DB6h9mwXsvZ9ypQo8BcjLfB7PVfBzDTh5fmxSGKKzaqwH36mw_yHYr5fb2aKslQrYHhRJQlTDzYc&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Yahoo Finance Singapore, 24 hours ago</sub>  
  Find the latest NVR, Inc. (NVR) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Futures Waver After Market Sell-Off; What To Do Now](https://www.google.com/goto?url=CAESrQEBxCJF11LsgsGX2iudZyEDl7KaAgu7GEBUEh7VaEhIsYzqgxvUXv4A1aq0gKhJkDqoqRvuBJ1sWMXMKuEL346LCksaOCzHX_ab2tkpaaswIcLLgOoOvlz7EMWeJ2kaMVGvW7vXTOCAh7d90sh27ERKR4c5qFhp4mU_TcrTrHmN_EIJ25Jou_vW5oxtLmFC02Cri8Sa5X5JQd1kBK5Ni1rFAV4ZIEvA-mJgpsc7Iw&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures: The stock market dived, flashing bearish signals in a day two Fed reaction. Nvidia neared lows while recent buys faltered.
- [US Options](https://www.google.com/goto?url=CAESjgIBxCJF137HHHdwfcVj5d0_5Yf-VWnIFB_2O5fpsMGEbbIRxafae2-8uSIdKxgdvngSnNbbsHq2uqpRDvBE2oTtXVhMxXNYsNNg8ogm2RG5VTXLRz-OZxZ0lS7PhK_TOp1uETTX69vqq3hrlSxpNZXLNRRNjwfXauVFRcwE4n-uD-AJ7VwNcygk3T-SU8nneiPHQyjbeUwdVCqMMDDPitexjSDnUf4_sGUnzQOdHOLU_mkrgMrr21i69AGPqvEqqshNy4tMEhHCHgx8QThFNSr5DeTTeievAOZl0Q9LG-8TF5vVeu4yySRYMgco_l2h5zrVPyOg9Il91ClYRJA0a5_q5omXnxDvNVOIKMVKpOU&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Moomoo, 17 hours ago</sub>  
  Total VolumeTotal OIOIMarket ValueOI IncreaseOI Decrease. Stocks. StocksIndex. Name/Symbol. Volume. Open Interest. Price. % Chg. Watchlist. Paper Trade.
- [Nvidia's pain has been smart beta's gain. These funds are flying](https://www.google.com/goto?url=CAESpQEBxCJF1ziFA3vRjh1muVao449271r-xS92lzIwTAglEtch4HmYaS6mhZHB2XJLBboMww0oVpDpgd9gTMb6mYwdYTqhTbVHuOMkejVHmEopAOdAm4dsqQWyA5yfqfS945jFxrvWCqIDPKWKFzIYN7B8MmkSfeIv2lU2AavraCE2RUKCh7XzqHYmXBVUyIPzpOaykxQlQO0bZpHJaaS7fgzOGI2LkvI&gsessionid=Lrklpz-u6N94Z2VyXtMSlntd3ogGbcAaTKoBwxrP_tGV2f-Xume19w)  
  <sub>Citywire, 18 hours ago</sub>  
  Many strategic beta funds narrowed Nvidia exposure, which has been a boon in 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 212.93 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 216.29 (-1.6%), 50d 216.28 (-1.6%), 200d 210.20 (+1.3%); 50d above 200d
Momentum: RSI(14) 41.8 | MACD -0.313 vs signal 0.141 (histogram -0.454)
Returns: 1d +0.3% | 5d -3.1% | 1m -4.4% | 3m -1.0%
52-week range: 188.07 - 223.33 (now 70.5% of the way up)
Volatility: ATR(14) 3.05 (1.4% of price) | annualised 20d 19.2%
Volume: 0.06x the 20-day average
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
Weighted price target: -5.1% above the current prices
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
Share count change: 1 week: +2.9% (2.83B) over 9d | 1 month: +4.4% (4.24B) over 30d
Shares outstanding: 475.61M | fund size: 101.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard sees room for fewer 2027 rate hikes than the Fed projects](https://seekingalpha.com/news/4681643-vanguard-sees-room-for-fewer-2027-rate-hikes-than-the-fed-projects?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 21 minutes ago</sub>  
  Vanguard indicated that the Federal Reserve may ultimately deliver fewer interest-rate increases in 2027 than its latest projections imply. Learn more here.
- [XRP ETFs Are on Track for Their Worst Month Ever After a Brutal December Slide](https://beincrypto.com/xrp-etfs-worst-month-record-outflows/)  
  <sub>BeInCrypto, 9 hours ago</sub>  
  XRP ETFs are heading for their worst month on record as XRP sinks 26%. Bitcoin and Ethereum funds also see outflows.
- [The Bond Rally Faces a Reality Check](https://www.google.com/goto?url=CAESjAEBxCJF1-6LS07QTK_43-xG_Q8Wgh2JMqUteSHtGuTYr-jBlct12vlkXL8m_f2jRjdrvuiUFUiDYeCJFbIoHGkNORrmrtAyIqYqkTSG7Ur7VmrjDF3OrCkUdopiw4ZdSRnL41-EpvbIOnPeltagIargsqA7A82-yIV8BZCuU86TR7snUrO3DwCexLlE8g&gsessionid=oZVJHfr3lQyHYLXazqdWbf2lYTrk7riUuO7f1ODtcGTVxXuNYp2mNA)  
  <sub>Investing.com, 22 hours ago</sub>  
  Market Analysis by James Picerno covering: Vanguard Total Bond Market Index Fund ETF Shares, iShares 1-3 Year Treasury Bond ETF, iShares 7-10 Year Treasury...
- [The Fed Just Hit Peak Hawk (NASDAQ:SHY)](https://www.google.com/goto?url=CAESnQEBxCJF16ZrLoQbRoT4DElnADqB2c7CJChhlTN7FVjghqP3xT-6ZxrYaqRSaN1t13w66wpXMSC_iy4IfvL2qvJMlbQoA0AnBggprSYIgkJmOWWNY9ShUdAQVxtE-6HQ1FoSi6oXWXVMTwRd57SShGFOZe21ScEVATcSjtCVN-CBuYTseuWFstMAbHmgPx4iZgfrcNNmzJ8c_1YEOaLT&gsessionid=oZVJHfr3lQyHYLXazqdWbf2lYTrk7riUuO7f1ODtcGTVxXuNYp2mNA)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  The Fed's 4%-4.25% rate and two projected 2027 hikes were priced in; weakening data could mean fewer hikes despite a 2027 core PCE forecast of 2.7%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.44 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 81.35 (+0.1%), 50d 81.35 (+0.1%), 200d 81.89 (-0.6%); 50d below 200d
Momentum: RSI(14) 54.2 | MACD -0.028 vs signal -0.028 (histogram 0.000)
Returns: 1d +0.1% | 5d +0.2% | 1m +0.2% | 3m +0.1%
52-week range: 81.05 - 83.18 (now 18.3% of the way up)
Volatility: ATR(14) 0.13 (0.2% of price) | annualised 20d 2.3%
Volume: 0.10x the 20-day average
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
Three-year record: +3.8% a year | beta to the market 0.27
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
Share count change: 1 week: -1.2% (-322.74M) over 9d | 1 month: -1.1% (-306.07M) over 30d
Shares outstanding: 332.67M | fund size: 27.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [A Guide to Hedging in the Age of AI Anxiety](https://www.bloomberg.com/news/articles/2026-12-11/how-to-hedge-your-portfolio-against-ai-selloff?srnd=phx-finance)  
  <sub>Bloomberg, 3 hours ago</sub>  
  What actually works when stocks sell off? Beyond bonds, an obscure “anti-beta” ETF offers an intriguing alternative.
- [F/M LONG-TERM TREASURY INFLATION-PROTECTED SECURITY (TIPS) ETF - USD](https://www.marketscreener.com/quote/etf/F-M-LONG-TERM-TREASURY-IN-218529802/graphics-historical/)  
  <sub>www.marketscreener.com, 3 hours ago</sub>  
  Find the static price graph for F/m Long-Term Treasury Inflation-Protected Security (TIPS) ETF - USD (RTHY) on MarketScreener. Price in Delayed Quote.
- [$500,000 in TIPS Funds Could Cost You $5,900 a Year in Taxes Outside a Roth IRA](https://www.google.com/goto?url=CAESlQEBxCJF1xTufy1j-ecf6wb-0-HQgkv-YDuB_GzOpKzY4mVOKi7mGw0qU2NGy2xI5tHCv5u9uvQrB-2ZvqDQA7tnQKaTjRM8a9B0kPnJ_QlqySANH8MBDUSV8-qH7qzX6RQ3PxjcYN5l4gVmbi2MIOCXHkWxGiXCFTaY8tcXPw8BdDF6WEsgw4wiFuaLl0xYKRuYa2pyDg&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  TIP and SCHP distributions count as ordinary income, including phantom inflation accruals, so holding them in a Roth IRA erases the tax bill.
- [Dividend Aristocrats Raise Payouts Every Year – Buy the Whole List in One Fund](https://www.google.com/goto?url=CAESbgHEIkXXThYaBBoGATGf7ybbqmekRy1y_GamwMLp4IVAQl83FQth5BzPLDwA0c7jV18OnM5XZwtjNL9wUX5nAZ9QqbbvDiqOk-_147GGXEdLgyP0bc-sce9LlO4YQ2pfVEfVVUTc8G5TZxONbrcw&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>Money Crashers, 12 hours ago</sub>  
  The S&P 500 Dividend Aristocrats are S&P 500 companies with at least 25 straight years of dividend increases. Own all of them through one fund that tracks...
- [Bill Ackman Sounds Recession Alarm, Says Fed’s Latest Rate Hike Could Push US Economy Over the Edge](https://www.google.com/goto?url=CAES2wEBxCJF11G_yvqE2yimFqrhC6JQ0RpchnWmmdk44trDjJZ-vbYH_RbvirFbISiQzCtjYAMIkKOe_hWQeOUdsng94CUBdCbReqgooCttFoxeehswNcOtPnapxVa5C8YCrEiv2gD0d2oNyZiMXTjXtArvGSdro7QNntFqPg1glhHrA06a47fMdHt1OrzIrJ6aykqrwTVK2_fN_dSOAHbxxjKqUiL7ennOqT-EOwmeJ6QNfJU_XRz94lSCCFE9lv9BwuQJfB2b-hp1Y_DFJmEq_0BLZZD_--F4Ze9rCOM&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>Benzinga, 7 hours ago</sub>  
  Bill Ackman says the market views the Fed's rate hike to 4%–4.25% as a "policy mistake" that will tip the U.S. economy into a recession.
- [ADX Lists Its First Bitcoin and Ethereum ETFs Through Grayscale Cross-Listings](https://www.google.com/goto?url=CAESpAEBxCJF1-2d2SXaS_38RgMJh_Tm0-wNsihcLBk9H-9ZrgxQZXaZ2Bqt5_g1OGhpLHchRatl2WewLd5MVOuqDWczh4z_An5pXzvVV5IFNVz0LhmkUdGCz-nhXxBN9vH_bChQCf730kCK8C-B-Yl1-z6TOwk5Yi_eMav-r_iCo1yXmDXM_63RiZmpQpBP3Ag34hQyVRye6dDSoqM3OtwQFcmL1VOJ7g&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>أراجيك - Arageek, 2 hours ago</sub>  
  Abu Dhabi Securities Exchange cross-lists Grayscale's Bitcoin and Ethereum Staking ETFs, its first digital asset funds, taking its ETF line-up to 30.
- [3 ETFs That Can Deliver Double-Digit Returns, According to the AI Analyst](https://www.google.com/goto?url=CAESoQEBxCJF184tZSkIL0sw__1EiXiuYXIsWicNp9nBm_AgMhHX_S4QBaCE0g9B4BNtyfFeWPk71Tc0u5SsuTBg6GJb45shC52B39KSyLx4VZlQz0slOo85AopoZ0S8qYu6oBeQwZIpWeTQDVbP_ge1e9CrybzJGqqM960XE9uv3cnOfRf11JdfxM1tAHE6sZqyTVcWTGx8p6Vocwv1nvL6GWnHVg&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>TipRanks, 4 hours ago</sub>  
  TipRanks' ETF AI Analyst expects NEOS Nasdaq 100 High Income ETF ($QQQI), Vanguard Mega Cap ETF ($MGC), and FT Vest Dow Jones Internet & Target Income ETF...
- [Wells Fargo Investment Institute lowers equity price targets across the board](https://www.google.com/goto?url=CAESrgEBxCJF10blk8zs7JXCUHcPEVUtAeT4YVDzr-fWfbIrQMaAuqbceDvjNDHUhJYHw_2lVYMnSVbudvY2_66MP5t6PHACasma2dgsEBFIafgLiQ1EtrxwNVqdB0x0iYoBIm69Cx4KFxb9lBkOd3h03vzVY4_HR8hDIrSD-8mt6J1uq49PWmQ2WOGfq2Jb_RaHftA9G8TeQMBBBpehR2vgGN1THVmCXia99rqFBHVBnAI&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Wells Fargo Investment Institute cuts targets, downgrading Materials and Consumer Discretionary, with the top 10 S&P 500 stocks near 40% of market cap.
- [What ETF Investors Are Buying and Selling This Year](https://www.google.com/goto?url=CAESyAEBxCJF1_erdasb_jBeftF7D5d5xbJfOAI44KkoErfyvLlqyZrLJC7VYqzrqcJho9lsPfokQJffqByQ9UexbibF_Dt_k0olw_dSfrAoWBGQxzCaL6SmH838w9Rmng_pp4SJeKYMLi8mOnNwcMcyfFWW9Pmx30yqglKl2siDYMSYL1qh_BJA0r3a6hoZpcqPwJp31UBGB9Si26JuCDG8tsTP7pgC2CQtS3jRdiMHf9eAN62CUNdXXA2lrpCS7ixxIIKaLFSbJMU2bQ&gsessionid=mi4EvuNmtVdjS2UUoiC-rKr3uWOG8-gilAsfkd6_wy0H5KZL7GRYeQ)  
  <sub>Bloomberg.com, 22 hours ago</sub>  
  Investors use ETFs to put money to work, hedge their bets or simply stay in the game.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 105.06 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 104.89 (+0.2%), 50d 105.23 (-0.2%), 200d 108.06 (-2.8%); 50d below 200d
Momentum: RSI(14) 50.6 | MACD -0.218 vs signal -0.240 (histogram 0.022)
Returns: 1d +0.1% | 5d +0.8% | 1m -0.2% | 3m -0.7%
52-week range: 103.90 - 111.88 (now 14.5% of the way up)
Volatility: ATR(14) 0.40 (0.4% of price) | annualised 20d 6.1%
Volume: 0.06x the 20-day average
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
Three-year record: +3.2% a year | beta to the market 0.78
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
Share count change: 1 week: -1.5% (-219.15M) over 9d | 1 month: -1.1% (-163.54M) over 30d
Shares outstanding: 136.64M | fund size: 14.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price | Quotes & News](https://www.moomoo.com/etfs/TLT-US?chain_id=Name1K9-3FXPhg.1lfcko0&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A57%2C%22f%22%3A%22www.moomoo.com%2Fstock%2FCOP-US%2Fcommunity%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest iShares 20+ Year Treasury Bond ETF (TLT) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading...
- [A Guide to Hedging in the Age of AI Anxiety](https://www.bloomberg.com/news/articles/2026-12-11/how-to-hedge-your-portfolio-against-ai-selloff)  
  <sub>Bloomberg, 3 hours ago</sub>  
  What actually works when stocks sell off? Beyond bonds, an obscure “anti-beta” ETF offers an intriguing alternative.
- [The Worry Has Shifted From Rates to Growth](https://www.google.com/goto?url=CAESkQEBxCJF14kY1XaSDQA4PVXmbeziVBQ2glmeC0x3Xq_T_GlGHEPkkwr6uidVJRXuBVEbuQ9LCpx7IHqF7MeFcQv5D_9rct6AnA3lSpz8nNrrgJLuQffE_4KpIycjW95sjXoKunoTJN5u2V6y7936j6zMc10c793q_wabOcTm1cOcbArNAziBzO3njcD-YKR5hN8U&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>RealMoney Pro, 22 hours ago</sub>  
  Market action is poor Thursday as investors continue to sort out the surprisingly hawkish Fed. Breadth is running at a pathetic 20% positive, and both the...
- [8 Fed Officials Now See 3 More Rate Hikes in 2027, the New Dot Plot Shows](https://www.google.com/goto?url=CAESrwEBxCJF13tFY9Ybo0kEYuRojBGFYzmmihb0oMHkddOd8m8EzQ1DdZ8wIAilIdFTNMy_5_eDHQtICpr13pAznTDK5YFuZXLbjMoIeDscnA9D3-zNlk52xeC4BZFZ3H7oYLJRawiY4py1Kmni6FRJPdzexkTF7sPmX_pYC_O8fxtSpLeeYxPIhTb0dj9EWtPuRzYug8Ih6YylI9hqZKisAElASOihfgRsXYQm0OlXg9pk&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  On December 9, 2026, 17 of 18 Federal Reserve officials who filed projections said they expect at least two more rate hikes in 2027, and 8 of them expect...
- [Vanguard sees room for fewer 2027 rate hikes than the Fed projects](https://www.google.com/goto?url=CAES5QEBxCJF15KofpQh_yDw1jIuhciFoYo46ivFazRmBmadmFcU_7s64NQv9cUVggabmyGkIQBbFQHHub4_PyXvU6ZvYmIP8uuDUQNXMsp3lyDeNldW-1lL36J6MEtieuk9HnZP803kIKlSXJKiTbkijp4AoX5BnEGxjbFVrw9Yyq8dmvNS5EEOhnBGvXnl6VxwrztuFkKbCXLWxx-4HCN5FddHlqAygT6AuNHsVASSCSI_1VkLkZHKr8YkGDHGAeKgQwdR4a_bQe0sll6BgZWZ6YvE95HYQ0GiHirsvzB56H5BbQj95Aj2&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>Seeking Alpha, 22 minutes ago</sub>  
  Vanguard indicated that the Federal Reserve may ultimately deliver fewer interest-rate increases in 2027 than its latest projections imply. Learn more here.
- [How Can 60/40 Asset Allocation Protect Your Portfolio From Heavy Losses?](https://www.google.com/goto?url=CAESqwEBxCJF1_MO4U_NVbNCLdwZbIuMBgVsFPfoFGH5YB1-v4xC2WEv3tpsHhq6iDFtx0EvAREWhD7uNa7XqR96pngNbdar7Di3d65Pr_P6dM4IToNXk9e9pbERGJHoOPf711EKgl-bAq1CnTmEVMdGomHH4nQyhD3z-OtJntuHoduTA1OhZT1MmjEBp6ChuOpR1DhYCcDOwP4MutC2UcKJufVX_dAKapiJD1iWWx8&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>Moomoo, 3 hours ago</sub>  
  From January 4, 2010 to December 10, 2026, a portfolio invested entirely in $SPDR S&P 500 ETF (SPY.US)$ returned 13.32% annualized, with 17.13% annualized...
- [Fear of a Fed Mistake Slams Market With Broad Selling](https://www.google.com/goto?url=CAESogEBxCJF1ygRzMwZD4oUMUp_HmCHUuIK9Y8FR3iCmsG0qdDyMgHHsw2z9rHcorY3MUI54AAJOGc1C0BCBNylmR-M7AfwqZJNWAfFYtzqfzwwMIBa3py_XSgGvf2yUCPTnWUGwqmTBUPsjcr0wlHSUbitsw1H_QmLbstBmCoEDNAw-2AkG04qZOHcMqgsDnm63eufwwyY0lBxu15vJHfaw5aBKcE&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>RealMoney Pro, 17 hours ago</sub>  
  It was the broadest selling we have seen in a while, and it had little to do with rising rates.
- [Options Whale Alert: $138K Bearish Long Put Opened on $TLT](https://www.google.com/goto?url=CAESngEBxCJF18jQM__Gtg2nxVu4jDzfc6yYsADsZ4TvCd3pdBwPZ4n4S3xI00t59HANiqdZVckppDTGPWHU_G_3IYPrZ5eVZE8zZNNZypT50glPOyZpbGbZVnJWCiln-Xc0ZCZUsWWhgHDrulC4rGVf8DCkKI13zyQe3JtDr3Tj0MLBFXa3cb6nGDU4NaBGf7HPurUSOqhu2ytQEYdc0-ZSgQ&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>Moomoo, 16 hours ago</sub>  
  iShares20+ Year Treasury Bond ETF(TLT.US)$ closed up 0.59% at $81.55. A trader bought 13815 Dec 11, 2026 $80.50 puts to open a Long Put.
- [TLT 261211 90.00P (TLT261211P90000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbAHEIkXXC4TCMlOB7FvyVyIC2oMG_ipm1MK035_BDl75CdqYYHGcY_PzMZJvmj2EaS-HCgvzrJ1iMsMP3mntS4vNzLyPvcwjcVbZd3VrcEKwTnb0rjV_XMHlFQQLda-zAAmeia6qJ7PsTVR_IQ&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>Moomoo, 21 hours ago</sub>  
  Track real-time TLT 261211 90.00P (TLT261211P90000) stock options chain data and pricing information and news on moomoo App for your options trading and...
- [TLT 270219 78.00P (TLT270219P78000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbAHEIkXXh7tiS-dMu3UFGeeeWnvTNMbErB87QLTlh2FEkeTtYvhV43-Do4vGfu_sDZPPYGSXnj2tsj0pBAhWBgZ52DknteWv0gduD5woi5T9dKLi7S-bTolt1asgX89eLzuWpWrLAtcGd2d_Pw&gsessionid=KA-xAGeyvY8d4gl7of27kxjFp1sWghqOSwSfi-Re63Qa986ZXy67Cw)  
  <sub>Moomoo, 24 hours ago</sub>  
  Track real-time TLT 270219 78.00P (TLT270219P78000) stock options chain data and pricing information and news on moomoo App for your options trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.84 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 80.70 (+1.4%), 50d 80.33 (+1.9%), 200d 83.55 (-2.1%); 50d below 200d
Momentum: RSI(14) 58.7 | MACD 0.137 vs signal 0.050 (histogram 0.087)
Returns: 1d +0.3% | 5d +1.6% | 1m +1.1% | 3m +1.1%
52-week range: 77.11 - 90.82 (now 34.5% of the way up)
Volatility: ATR(14) 0.77 (0.9% of price) | annualised 20d 12.0%
Volume: 0.10x the 20-day average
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
Three-year record: -0.8% a year | beta to the market 2.28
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 109.70M | fund size: 8.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Stocks, gold and bitcoin fall together as dollar and bonds rise](https://www.quantisnow.com/reports/2026-12-10/post-market)  
  <sub>Quantisnow, 14 hours ago</sub>  
  The dollar (UUP) rose 1.15% and Treasuries (TLT) gained 0.58% as yields fell. Gold (GLD) lost 4.12%, bitcoin (IBIT) 5.71%, and the volatility ETF (VIXY)...
- [Chart Of The Day: DXY Hits Another High - Will It Ever Stop?](https://seekingalpha.com/article/4977017-chart-of-the-day-dxy-hits-another-high-will-it-ever-stop)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  The Fed hiked interest rates and talked tough about 2027. Consumer inflation data eased but not enough. That was all it took to drive the dollar to a...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.15 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 29.81 (+1.1%), 50d 29.34 (+2.8%), 200d 28.30 (+6.5%); 50d above 200d
Momentum: RSI(14) 68.9 | MACD 0.242 vs signal 0.230 (histogram 0.011)
Returns: 1d -0.4% | 5d +0.5% | 1m +2.7% | 3m +7.0%
52-week range: 26.47 - 30.27 (now 96.8% of the way up)
Volatility: ATR(14) 0.14 (0.5% of price) | annualised 20d 5.8%
Volume: 0.11x the 20-day average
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
Three-year record: +5.3% a year | beta to the market -13.21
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
Share count change: 1 week: +1.0% (5.06M) over 7d | 1 month: -2.3% (-11.50M) over 30d
Shares outstanding: 16.24M | fund size: 489.64M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Europe ETF VGK Outlook: What Investors Should Watch After Record Flows](https://kalkine.co.uk/education/funds-management/vanguard-europe-etf-vgk-outlook-what-investors-should-watch-after-record-flows)  
  <sub>kalkine.co.uk, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [The Eurozone Economy Has Entered A Soft Patch](https://seekingalpha.com/article/4976734-eurozone-economy-entered-soft-patch)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The eurozone economy is losing momentum, but an expected easing in energy prices could help growth pick up in the second half of 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.04 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 85.82 (-2.1%), 50d 86.71 (-3.1%), 200d 87.65 (-4.1%); 50d below 200d
Momentum: RSI(14) 38.6 | MACD -0.510 vs signal -0.433 (histogram -0.077)
Returns: 1d -0.1% | 5d -2.6% | 1m -6.1% | 3m -5.8%
52-week range: 79.18 - 93.19 (now 34.7% of the way up)
Volatility: ATR(14) 1.11 (1.3% of price) | annualised 20d 19.8%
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
Three-year record: +15.2% a year | beta to the market 0.85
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
Weighted price target: +32.7% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: -3.8% (-1.38B) over 9d | 1 month: +1.2% (431.01M) over 30d
Shares outstanding: 418.40M | fund size: 35.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VTI and VXUS holdings compared: building a low-cost global portfolio](https://finance.yahoo.com/markets/stocks/articles/vti-vxus-holdings-compared-building-205510887.html)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  Investing.com -- There is no single best mix of ETFs for passive investors. The most defensible passive setup is a 2–4 ETF core that covers global stocks...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.80 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 53.89 (-2.0%), 50d 56.13 (-5.9%), 200d 57.93 (-8.8%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -0.715 vs signal -0.731 (histogram 0.016)
Returns: 1d +0.2% | 5d -2.7% | 1m -7.7% | 3m -11.4%
52-week range: 50.62 - 61.44 (now 20.1% of the way up)
Volatility: ATR(14) 1.00 (1.9% of price) | annualised 20d 33.5%
Volume: 0.04x the 20-day average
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
Three-year record: +13.6% a year | beta to the market 0.77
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
Weighted price target: +70.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 1.42B | fund size: 74.88B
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 68.20 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 68.98 (-1.1%), 50d 77.40 (-11.9%), 200d 88.51 (-22.9%); 50d below 200d
Momentum: RSI(14) 36.8 | MACD -2.320 vs signal -2.867 (histogram 0.547)
Returns: 1d -0.1% | 5d -1.5% | 1m -7.7% | 3m -28.5%
52-week range: 64.56 - 102.94 (now 9.5% of the way up)
Volatility: ATR(14) 1.95 (2.9% of price) | annualised 20d 35.4%
Volume: 0.13x the 20-day average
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
Three-year record: +12.3% a year | beta to the market 0.13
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
Weighted price target: +71.1% above the current prices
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
Share count change: 1 week: -14.3% (-86.03M) over 7d | 1 month: -8.4% (-47.08M) over 30d
Shares outstanding: 7.56M | fund size: 515.39M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gadi Eisenkot to succeed Netanyahu as Israel’s prime minister (EIS:NYSEARCA)](https://seekingalpha.com/news/4681466-gadi-eisenkot-to-succeed-netanyahu-as-israels-prime-minister)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  Gadi Eisenkot wins Knesset confidence vote 58-50 to replace Benjamin Netanyahu, with Arab lawmakers and ultra-Orthodox support but no Jewish majority.
- [How (EIS) Movements Inform Risk Allocation Models](https://news.stocktradersdaily.com/news_release/134/How_EIS_Movements_Inform_Risk_Allocation_Models_121026040002_1796936402.html)  
  <sub>Stock Traders Daily, 23 hours ago</sub>  
  Price-action only: Ishares Msci Israel Etf (EIS) movements set the tone for institutional models. How (EIS) Movements Inform Risk Allocation Models.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 110.57 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 109.30 (+1.2%), 50d 114.31 (-3.3%), 200d 121.73 (-9.2%); 50d below 200d
Momentum: RSI(14) 48.1 | MACD -0.587 vs signal -1.157 (histogram 0.570)
Returns: 1d +1.2% | 5d -2.4% | 1m -4.1% | 3m -10.1%
52-week range: 101.51 - 137.69 (now 25.0% of the way up)
Volatility: ATR(14) 2.68 (2.4% of price) | annualised 20d 37.7%
Volume: 0.06x the 20-day average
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
Three-year record: +28.4% a year | beta to the market 0.90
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
Weighted price target: +21.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 2.55M | fund size: 281.95M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Price-Driven Insight from (EPOL) for Rule-Based Strategy](https://news.stocktradersdaily.com/news_release/9/Price-Driven_Insight_from_EPOL_for_Rule-Based_Strategy_121026052802_1796941682.html)  
  <sub>Stock Traders Daily, 22 hours ago</sub>  
  Price-action only: Ishares Msci Poland Etf (EPOL) movements set the tone for institutional models. Price-Driven Insight from (EPOL) for Rule-Based Strategy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.31 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 41.55 (-5.4%), 50d 42.92 (-8.4%), 200d 41.02 (-4.2%); 50d above 200d
Momentum: RSI(14) 34.3 | MACD -0.783 vs signal -0.636 (histogram -0.147)
Returns: 1d -0.1% | 5d -5.1% | 1m -9.9% | 3m -12.9%
52-week range: 34.27 - 45.76 (now 43.9% of the way up)
Volatility: ATR(14) 0.85 (2.2% of price) | annualised 20d 34.0%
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
Three-year record: +28.4% a year | beta to the market 0.89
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
Weighted price target: +17.3% above the current prices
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
Share count change: 1 week: +25.9% (248.99M) over 7d | 1 month: +30.6% (283.33M) over 30d
Shares outstanding: 30.74M | fund size: 1.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Australia Keeps Interest Rates at 18-Year High: ETFs in Focus](https://www.zacks.com/stock/news/3043999/australia-keeps-interest-rates-at-18-year-high-etfs-in-focus)  
  <sub>Zacks Investment Research, 24 hours ago</sub>  
  RBA's 4.85% rate hold signals a possible pause after five rate hikes in 2026. EWA and FLAU could benefit from stable rates and improving Australian equity...
- [U.S. Dollar ETF (USDU) Hits New 52-Week High](https://www.newsbreak.com/zacks-investment-research-321723880/5058266818173-u-s-dollar-etf-usdu-hits-new-52-week-high)  
  <sub>NewsBreak: Local News & Alerts, 3 hours ago</sub>  
  For investors seeking momentum, WisdomTree Bloomberg U.S. Dollar Bullish ETFUSDU is probably on the radar. The fund just hit a 52-week high and has risen...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.29 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 28.00 (-2.5%), 50d 28.62 (-4.6%), 200d 28.90 (-5.6%); 50d below 200d
Momentum: RSI(14) 35.9 | MACD -0.200 vs signal -0.182 (histogram -0.018)
Returns: 1d -1.0% | 5d -4.8% | 1m -7.2% | 3m -6.1%
52-week range: 25.58 - 30.43 (now 35.3% of the way up)
Volatility: ATR(14) 0.40 (1.5% of price) | annualised 20d 21.6%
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
Three-year record: +11.4% a year | beta to the market 0.96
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
Weighted price target: -6.4% above the current prices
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
Share count change: 1 week: -3.8% (-46.08M) over 9d | 1 month: +2.1% (23.93M) over 30d
Shares outstanding: 43.03M | fund size: 1.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Ishares Msci Canada Etf (EWC) Affects Rotational Strategy Timing](https://news.stocktradersdaily.com/news_release/78/How_Ishares_Msci_Canada_Etf_EWC_Affects_Rotational_Strategy_Timing_121026072002_1796948402.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Ishares Msci Canada Etf (EWC) movements set the tone for institutional models. How Ishares Msci Canada Etf (EWC) Affects Rotational...
- [India, Canada advance trade talks as Modi makes first visit since 2015 (EWC:NYSEARCA)](https://seekingalpha.com/news/4681472-india-canada-advance-trade-talks-as-modi-makes-first-visit-since-2015)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Indian Prime Minister Narendra Modi is visiting Canada on December 11–12 for talks with Prime Minister Mark Carney, with the two countries seeking to...
- [Bank Of Canada Raises Key Rate To 2.75%: What's Next?](https://www.google.com/goto?url=CAESnAEBxCJF12NUnLIS67aLw7s-zKLaXK_8VeXo5dq0xvmqCGnfYG2YVf9b7bA2ZjDhsIzCbCRHH_OoJ97w0g5F4SQebgzIdxKgTs1Ta1SrMLK4DIp_mkla-slGY0cKGll1UXo3OaA5ZMvCcn37rC3JZnYtLdwJrppH2QTyPAy50NePDKcb1xW1O6S2igI-loSXt005-p65sWZ-THktEWM&gsessionid=t0QE936ZiBnC1wuvBI6nhwajbPJ1CJBshKuzKNbRpJqHVObqMFHs9Q)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  BoC raised interest rates by 25 bps for a second consecutive time, citing a resilient economy and persistent inflation pressures. TD Bank Group's James...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.72 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 57.77 (-1.8%), 50d 59.23 (-4.2%), 200d 58.71 (-3.4%); 50d above 200d
Momentum: RSI(14) 39.1 | MACD -0.433 vs signal -0.468 (histogram 0.035)
Returns: 1d -0.7% | 5d -3.6% | 1m -6.2% | 3m -6.2%
52-week range: 52.81 - 62.64 (now 39.8% of the way up)
Volatility: ATR(14) 0.91 (1.6% of price) | annualised 20d 22.6%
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
Three-year record: +21.1% a year | beta to the market 0.71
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
Weighted price target: +14.4% above the current prices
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
Share count change: 1 week: -1.8% (-130.91M) over 9d | 1 month: +3.7% (260.72M) over 30d
Shares outstanding: 128.88M | fund size: 7.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Technical Reactions to EWD Trends in Macro Strategies](https://news.stocktradersdaily.com/news_release/81/Technical_Reactions_to_EWD_Trends_in_Macro_Strategies_121026072202_1796948522.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Ishares Msci Sweden Etf (EWD) movements set the tone for institutional models. Technical Reactions to EWD Trends in Macro Strategies.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.04 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 50.96 (-1.8%), 50d 51.25 (-2.4%), 200d 51.31 (-2.5%); 50d below 200d
Momentum: RSI(14) 41.0 | MACD -0.148 vs signal -0.101 (histogram -0.047)
Returns: 1d -0.3% | 5d -2.4% | 1m -6.0% | 3m -2.9%
52-week range: 46.79 - 54.72 (now 41.0% of the way up)
Volatility: ATR(14) 0.77 (1.5% of price) | annualised 20d 23.5%
Volume: 0.08x the 20-day average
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
Three-year record: +15.3% a year | beta to the market 1.10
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
Weighted price target: +6.8% above the current prices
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
Share count change: 1 week: +28.0% (301.92M) over 9d | 1 month: +33.6% (347.38M) over 30d
Shares outstanding: 27.59M | fund size: 1.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [(EWG) Risk Channels and Responsive Allocation](https://news.stocktradersdaily.com/news_release/89/EWG_Risk_Channels_and_Responsive_Allocation_121026072401_1796948641.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Ishares Msci Germany Etf (EWG) movements set the tone for institutional models. (EWG) Risk Channels and Responsive Allocation.
- [Europe's STOXX slides nearly 2% as AI funding worries hit equities (EUR:USD:)](https://seekingalpha.com/news/4681065-europe-markets-under-pressure-as-ai-funding-worries-hit-equities)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  London (UKX) -1.72%, extending its weekly decline to nearly 3%. UK GDP misses forecasts as services output declines. S.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.33 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 40.60 (-3.1%), 50d 41.28 (-4.7%), 200d 41.88 (-6.1%); 50d below 200d
Momentum: RSI(14) 35.4 | MACD -0.429 vs signal -0.374 (histogram -0.055)
Returns: 1d -0.6% | 5d -3.0% | 1m -8.6% | 3m -7.9%
52-week range: 38.08 - 44.59 (now 19.2% of the way up)
Volatility: ATR(14) 0.61 (1.5% of price) | annualised 20d 21.5%
Volume: 0.05x the 20-day average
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
Ratings by weight: buy 76.0% | hold 24.0% | sell 0.0% (mean 2.02 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 79.50M | fund size: 3.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Italy's Industry Struggles To Break Out Of The Slow Lane](https://seekingalpha.com/article/4977030-italy-industry-struggles-to-break-out-of-slow-lane)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Italian industrial production increased for the second consecutive month in October, offering tentative signs of stabilisation.
- [Discipline and Rules-Based Execution in EWI Response](https://news.stocktradersdaily.com/news_release/90/Discipline_and_Rules-Based_Execution_in_EWI_Response_121026072601_1796948761.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Ishares Msci Italy Etf (EWI) movements set the tone for institutional models. Discipline and Rules-Based Execution in EWI Response.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.36 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 55.74 (-2.5%), 50d 56.33 (-3.5%), 200d 58.19 (-6.6%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -0.428 vs signal -0.395 (histogram -0.033)
Returns: 1d -0.8% | 5d -1.9% | 1m -7.2% | 3m -10.8%
52-week range: 50.70 - 63.35 (now 28.9% of the way up)
Volatility: ATR(14) 0.90 (1.7% of price) | annualised 20d 22.9%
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
Three-year record: +23.4% a year | beta to the market 0.89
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
Ratings by weight: buy 91.6% | hold 8.4% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.7% above the current prices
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
Share count change: 1 week: -15.2% (-177.55M) over 9d | 1 month: -9.5% (-104.40M) over 30d
Shares outstanding: 18.26M | fund size: 992.66M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ), iShares MSCI Brazil Small-Cap ETF (EWZS), iShares MSCI Taiwan ETF (EWT), iShares MSCI Japan](https://www.binance.com/en/support/announcement/6aa342d0fc094247b161cb8624824485)  
  <sub>Binance, 6 hours ago</sub>  
  Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ),...
- [iShares Japan ETF EWJ Outlook: What Investors Should Watch as the Yen Moves](https://kalkine.co.uk/education/funds-management/ishares-japan-etf-ewj-outlook-what-investors-should-watch-as-the-yen-moves)  
  <sub>kalkine.co.uk, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [(EWJ) and the Role of Price-Sensitive Allocations](https://www.google.com/goto?url=CAESugEBxCJF14yKjFHzUgr6eSEkTiro-QB4-SafKU-P9gP9PVwNRWnWY9BRE9518DAK95Ikbl8yUHc-hsvXdh2p1kMlGuJ_p1Ddiss2AC88HMlfgkZLk3jbTrKjQ1g4_7VIl37G63zkHIWcbjx23794f5is_9YYjq3yInp2e0uvWmKXPAe8iudSYVv1eL3OqiYPjDFR6sspA76AjKFr5GUv7xlL8ox495taTo8vcb5UxPqBfcFw6iCTxrKyF34&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci Japan Etf (EWJ) movements set the tone for institutional models. (EWJ) and the Role of Price-Sensitive Allocations.
- [Asia markets tumble on Wall Street tech selloff; KOSPI plunges nearly 5%](https://www.google.com/goto?url=CAESpwEBxCJF14GCSH2OAddwRGEYdZJQpSEwNCAiQlOt-1MUhLZcdFOxqp68o27_5tkAy_0Wis5GuLeByZneWJlsg4Wj4Yn--pxqe12bQSpMctMHHKf6e_NGVzjrIYaVM6LBNbDzjZCLI-4LUKiqfk4P8aGB25qNoG0F2yHJzKYa33UvCqSnYx7hGT5VCXqtLgf96w3uff7-y6oR7N9-ENmSP8mFD7JoGhfSMg&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asia equity markets traded sharply lower on Friday, tracking an overnight technology-led selloff on Wall Street, even as U.S. President Donald Trump...
- [Passport Portfolio: US Markets Tumble Amid Tech Selloff, Asian Stocks Trail Wall Street Losses](https://www.google.com/goto?url=CAES1QEBxCJF1zNdXTUxkWwkNctCJFHeREg_6ACZjVsR1kQ2m6RY2U5gvPwGn5Eg8D5wATca9j0oIYS4t9brYfhXDAxOHo-saSB6HvEnlN7I4rgPr8GnoGvs9IWD16_9SEyKUG14y2o5ES2bWKHOTYBH8o6_TeXlSZQylNxp26BhAaH4blKesMYUofdN3FeyO8dHjUCMrR-f6FvMTN7iEy2P8CsyCVtIG26CAiAeR7ovdo9XLMWaBvN9MRcBuBSYSxOKMuTdrtXBnFKqTs5ZiEdtOQ42m4Aer9c&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>TradingView, 9 hours ago</sub>  
  U.S. stock markets tumbled sharply this week as investor concerns about the artificial intelligence buildout and interest rates pressured stocks even as...
- [iShares Emerging Markets ETF EEM Outlook: What Investors Should Watch Next](https://www.google.com/goto?url=CAEStQEBxCJF12eFUswOY1EabV2YJIR0obkDmR-Cf16d-4IxgjV6s4DY7TRlbfD7UCnKvkQDKWUyV8v_hXXuarFZj1KipEJRtNzFkp_GLBjBfZu5Id4DMmXNaNcLs7oiPzldX1SP-jSS74LxTiWw07UtcSaJ6-yiYfrXU4Fe4hyt1AQPDHLHkF5s0WYzPvvSAmStybgLAB68NmH5oGQJfRh4b2IH7ig3ZoyH29zqlAxH0XiT3qpC5inP&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>kalkine.co.uk, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Binance Plans Dividend Reinvestment for 12 bStocks Securities](https://www.google.com/goto?url=CAESaAHEIkXXrnrPUAEYKEm7uc9KnKdM77F9ix_d0kFAsb6-vL5plbg6MAr236n61q3pzkvHjMtvoHF7lhF23BjbdndSf-eQZRFG7aTtjv-KYqFbzrVslxWEkfGXFSM-i1mpJuThp6wyRU95&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  Net cash dividends will be reinvested after withholding taxes and fees, with holdings snapshots scheduled in batches from Dec. 14 through Dec. 18, 2026.
- [SPDR Global ETF ACWD Outlook: What Investors Should Watch Across World Markets](https://www.google.com/goto?url=CAESuQEBxCJF1y1SBVb8OPKGQryUMn30nTn42XlOmWrR00Dgog1IwMIgeHsUFLZVoGolnnFLi6eBOmTGGMU-mZE3hxP9kSSMghU1Nv38AAu-4R9Ur6_YX8iKuTWfry6Ao7DHrr9WcE-ZR2eGEuYyOjg6biMgQ_oAaNwUbLmW7X7e6hegu2zT5RDqAlvsEwBdO_SvF0t6_Ar-tM9EaoHrFvbkA6VLVDLkFXBdlsmwzQzoQaU_4wLVO8qJxALLWQ&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>kalkine.co.uk, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [iShares Nasdaq 100 ETF Outlook: What CNX1 Investors Should Watch Next](https://www.google.com/goto?url=CAESsAEBxCJF123cPKRx1wZhvDhtMXX__sEOeDseoG3-VmJWYKlP6cmqXwtGHV0PEdebK1w7Urg0DmeznG8AAqLfcjTmuTQV-JZJTx_V2yfUKHaydMPI47qdXv0pOVu-f5DJ_nmwqF8hJEpzfpOgLk34v0zBn2_7e4V45QmXmEcruWo4n4XZbc2412TP43c02jt-5WWxz_Jd7nH9to7Tr_Sg4JPLfFkmZOzwTdrnNrVBmMCRCw&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>kalkine.co.uk, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Binance to Support Dividend Payouts on 12 bStocks Tokenized Securities](https://www.google.com/goto?url=CAESiAEBxCJF1yRwT31N8N8XLDG_eX47kK_2Bkg1H3UPNxYTkCcwsjiB99awCmZYRBFcpbbRTB-tkz5OJuPjGz-IVjy6lsGjNZvEmxOM1AoY1OCW3poBqqvz074q_Y-ntuBsZCwZCkdv5r5tbiNjIn-WJ5U9jBpUiGfrFfLhHJQiOUEI335xcvzCETJY&gsessionid=jR1eHTCmVPCOiMusWmCxAvZ2fh1Y4CFmcGCjcn1N7zEbT8QkccVrbg)  
  <sub>Wisevoter, 5 hours ago</sub>  
  Net dividends will be reinvested in the underlying securities, with holdings snapshots taken December 14 through December 18, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 86.84 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 88.83 (-2.2%), 50d 92.34 (-6.0%), 200d 91.92 (-5.5%); 50d above 200d
Momentum: RSI(14) 39.3 | MACD -0.879 vs signal -0.918 (histogram 0.039)
Returns: 1d -0.3% | 5d -4.3% | 1m -5.7% | 3m -11.0%
52-week range: 79.74 - 99.32 (now 36.3% of the way up)
Volatility: ATR(14) 1.59 (1.8% of price) | annualised 20d 29.0%
Volume: 0.07x the 20-day average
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
Three-year record: +16.1% a year | beta to the market 0.88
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
Weighted price target: +23.1% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: -0.2% (-54.45M) over 9d | 1 month: +1.3% (290.69M) over 30d
Shares outstanding: 258.97M | fund size: 22.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Roche Could Make Sense Through ETFs After Its MS Drug News](https://finance.yahoo.com/healthcare/articles/why-roche-could-sense-etfs-130936636.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  You might really like Roche Holding for its drug pipeline and diagnostics work, but owning a single stock means carrying its company specific issues by...
- [Behavioral Patterns of EWL and Institutional Flows](https://news.stocktradersdaily.com/news_release/132/Behavioral_Patterns_of_EWL_and_Institutional_Flows_121026073402_1796949242.html)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci Switzerland Etf (EWL) movements set the tone for institutional models. Behavioral Patterns of EWL and Institutional Flows.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.54 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 63.35 (-2.9%), 50d 62.95 (-2.2%), 200d 61.97 (-0.7%); 50d above 200d
Momentum: RSI(14) 37.7 | MACD -0.273 vs signal -0.005 (histogram -0.268)
Returns: 1d +0.3% | 5d -3.2% | 1m -5.2% | 3m +1.7%
52-week range: 56.31 - 66.56 (now 51.0% of the way up)
Volatility: ATR(14) 0.80 (1.3% of price) | annualised 20d 17.1%
Volume: 0.11x the 20-day average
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
Three-year record: +13.4% a year | beta to the market 0.79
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
Ratings by weight: buy 65.9% | hold 34.1% | sell 0.0% (mean 2.50 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 28.62M | fund size: 1.76B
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.21 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 61.10 (-3.1%), 50d 63.66 (-7.0%), 200d 65.02 (-8.9%); 50d below 200d
Momentum: RSI(14) 35.5 | MACD -1.021 vs signal -1.015 (histogram -0.006)
Returns: 1d +0.0% | 5d -3.2% | 1m -10.6% | 3m -11.0%
52-week range: 55.33 - 71.61 (now 23.8% of the way up)
Volatility: ATR(14) 1.05 (1.8% of price) | annualised 20d 28.9%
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
Three-year record: +16.0% a year | beta to the market 1.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.62 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +60.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 5.55M | fund size: 328.62M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Liquidity Mapping Around (EWP) Price Events](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0f4e4f7f46f4bbf4ee8712c0a1a2&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f141%2fLiquidity_Mapping_Around_EWP_Price_Events_121026074001_1796949601.html&c=6769298193664354440&mkt=en-us)  
  <sub>Stock Traders Daily, 22h ago</sub>  
  Ishares Msci Spain Etf (EWP) movements set the tone for institutional models. Liquidity Mapping Around (EWP) Price Events ...
- [西班牙ETF-iShares MSCI收跌3.22%，成交额5149.07万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1c0f4e4f7f46f4bbf4ee8712c0a1a2&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-11%2fdoc-inkctemx5037466.shtml&c=16958804072154554786&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月11日，西班牙ETF-iShares MSCI（EWP）收跌3.22%，报55.68美元，成交额5149.07万美元，市值20亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.24 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 57.18 (-3.4%), 50d 57.75 (-4.3%), 200d 58.17 (-5.0%); 50d below 200d
Momentum: RSI(14) 36.5 | MACD -0.488 vs signal -0.363 (histogram -0.125)
Returns: 1d -0.8% | 5d -3.0% | 1m -7.8% | 3m -9.4%
52-week range: 51.63 - 63.23 (now 31.2% of the way up)
Volatility: ATR(14) 0.93 (1.7% of price) | annualised 20d 21.1%
Volume: 0.02x the 20-day average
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
Three-year record: +27.2% a year | beta to the market 0.80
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
Weighted price target: +15.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 37.35M | fund size: 2.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Price-Driven Insight from (EWT) for Rule-Based Strategy](https://news.stocktradersdaily.com/news_release/151/Price-Driven_Insight_from_EWT_for_Rule-Based_Strategy_121026074602_1796949962.html)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci Taiwan Etf (EWT) movements set the tone for institutional models. Price-Driven Insight from (EWT) for Rule-Based Strategy.
- [Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ), iShares MSCI Brazil Small-Cap ETF (EWZS), iShares MSCI Taiwan ETF (EWT), iShares MSCI Japan](https://www.binance.com/en/support/announcement/6aa342d0fc094247b161cb8624824485)  
  <sub>Binance, 6 hours ago</sub>  
  Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ),...
- [Binance Plans Dividend Reinvestment for 12 bStocks Securities](https://www.google.com/goto?url=CAESaAHEIkXXkBeDPk_4B-Xu9KjNLG5mP0F9H371aMQ-aZw0gT3V63_KuQUJ6qyZzcW97-TzVPRAvyhURxnfLBD8q-xQyy7v_ZYtb5SMipor4aqcW5EdY5yy5JlzSnky3D36ao59NgygM9_a&gsessionid=4bFtr-Iz2F0mMKjU4Y327eBky-TnYVosMf4Q6VLXLyivuMITaX_CUA)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  Net cash dividends will be reinvested after withholding taxes and fees, with holdings snapshots scheduled in batches from Dec. 14 through Dec. 18, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.19 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 87.51 (-7.2%), 50d 98.41 (-17.5%), 200d 96.10 (-15.5%); 50d above 200d
Momentum: RSI(14) 39.4 | MACD -3.457 vs signal -3.478 (histogram 0.022)
Returns: 1d -2.4% | 5d -9.6% | 1m -19.0% | 3m -24.3%
52-week range: 60.03 - 118.00 (now 36.5% of the way up)
Volatility: ATR(14) 4.45 (5.5% of price) | annualised 20d 95.5%
Volume: 0.14x the 20-day average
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
Three-year record: +30.1% a year | beta to the market 1.42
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
Weighted price target: +74.8% above the current prices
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
Share count change: 1 week: -17.8% (-1.74B) over 9d | 1 month: -14.4% (-1.36B) over 30d
Shares outstanding: 98.98M | fund size: 8.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How (EWU) Movements Inform Risk Allocation Models](https://news.stocktradersdaily.com/news_release/8/How_EWU_Movements_Inform_Risk_Allocation_Models_121026075002_1796950202.html)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci United Kingdom Etf (EWU) movements set the tone for institutional models. How (EWU) Movements Inform Risk Allocation Models.
- [Europe's STOXX slides nearly 2% as AI funding worries hit equities (EUR:USD:)](https://seekingalpha.com/news/4681065-europe-markets-under-pressure-as-ai-funding-worries-hit-equities)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  London (UKX) -1.72%, extending its weekly decline to nearly 3%. UK GDP misses forecasts as services output declines. S.
- [U.K. Economy Stagnates In October After Remarkable Growth In 2026](https://www.google.com/goto?url=CAESowEBxCJF1wcMOPgwg8zzp5iwRG-WM0jIUhA4iWHDxj0gjmw4m3_Vtn_oqDvebDXB3Vrt0NknSStJiv7E4F3Yh1GEfUwjoW9fgQWQg-HJKLN7Gjsa5e6IP54iVRW8tDo1N35UFKvJlkuTvt5SbLIr_8WXcOxCUccnxKNbg11QDmeAoqvEqfUZXZPbm_SJXfetXrcFE-dD60EH1cAEkiK4cD-Uhm2W&gsessionid=he3JX-kW34esq4Agx9q6dWERGBCo6_ZlLI-Usir0V0NTtnny-4EPEg)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  The UK economy has had a remarkable run this year, notwithstanding the fact that output was flat in October.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.33 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 46.78 (-1.0%), 50d 47.13 (-1.7%), 200d 47.03 (-1.5%); 50d above 200d
Momentum: RSI(14) 43.4 | MACD -0.003 vs signal -0.037 (histogram 0.034)
Returns: 1d -0.7% | 5d -2.8% | 1m -3.1% | 3m -3.3%
52-week range: 42.73 - 49.39 (now 54.1% of the way up)
Volatility: ATR(14) 0.62 (1.3% of price) | annualised 20d 19.3%
Volume: 0.10x the 20-day average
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
Three-year record: +18.3% a year | beta to the market 0.68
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
Weighted price target: +19.2% above the current prices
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
Share count change: 1 week: -6.0% (-223.57M) over 9d | 1 month: -2.6% (-92.41M) over 30d
Shares outstanding: 75.34M | fund size: 3.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [(EWW) Price Dynamics and Execution-Aware Positioning](https://news.stocktradersdaily.com/news_release/10/EWW_Price_Dynamics_and_Execution-Aware_Positioning_121026075402_1796950442.html)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci Mexico Etf (EWW) movements set the tone for institutional models. (EWW) Price Dynamics and Execution-Aware Positioning.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.21 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 73.21 (-4.1%), 50d 74.08 (-5.2%), 200d 75.58 (-7.1%); 50d below 200d
Momentum: RSI(14) 34.6 | MACD -1.006 vs signal -0.678 (histogram -0.329)
Returns: 1d +0.3% | 5d -3.3% | 1m -9.7% | 3m -6.2%
52-week range: 67.45 - 81.23 (now 20.0% of the way up)
Volatility: ATR(14) 1.45 (2.1% of price) | annualised 20d 24.0%
Volume: 0.04x the 20-day average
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
Three-year record: +8.2% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.01 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 18.90M | fund size: 1.33B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ), iShares MSCI Brazil Small-Cap ETF (EWZS), iShares MSCI Taiwan ETF (EWT), iShares MSCI Japan](https://www.binance.com/en/support/announcement/6aa342d0fc094247b161cb8624824485)  
  <sub>Binance, 6 hours ago</sub>  
  Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ),...
- [South Korea ETF EWY Outlook: What Investors Should Watch in the Chip Cycle](https://kalkine.co.uk/education/funds-management/south-korea-etf-ewy-outlook-what-investors-should-watch-in-the-chip-cycle)  
  <sub>kalkine.co.uk, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Options Whale Alert: $1.55M Bullish Short Put Opened on $EWY](https://www.google.com/goto?url=CAESmwEBxCJF13Hs9GJT_HIiHvmfQ7Ka9g6RVpZTNv86CgfgFhjltJS_2zjl6p6TzcOqSgC4UfuGIRtGDaa9hST01twp9MW_s5s3cLf7EFcJDxU_bseQR-62D_gdj1-RwalzjM3IRhJ46IP-xM85QBRh5UXmgsyc8QPbfLFTlh4b4GV1hgJ95zIp4C7koabZLXjekJvMmC8TK0z46u1G_A&gsessionid=UhndQ2GPHkd6Zutbcg5OxxxPvLzqx6xgrUsIDkTSz5LRq8VhXI7HZg)  
  <sub>富途牛牛, 14 hours ago</sub>  
  iSharesMSCI South Korea ETF(EWY.US)$ closed down 5.26% at $142.93. A trader sold 303 Jan 8, 2027 $190.00 puts to open a Short Put.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 141.24 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 140.59 (+0.5%), 50d 151.65 (-6.9%), 200d 164.85 (-14.3%); 50d below 200d
Momentum: RSI(14) 46.8 | MACD -0.931 vs signal -2.200 (histogram 1.269)
Returns: 1d -1.2% | 5d -4.6% | 1m -4.4% | 3m -19.8%
52-week range: 88.58 - 219.20 (now 40.3% of the way up)
Volatility: ATR(14) 6.59 (4.7% of price) | annualised 20d 71.3%
Volume: 0.17x the 20-day average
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
Three-year record: +37.7% a year | beta to the market 2.70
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
Share count change: 1 week: -7.1% (-1.54B) over 9d | 1 month: -8.7% (-1.92B) over 30d
Shares outstanding: 142.63M | fund size: 20.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ), iShares MSCI Brazil Small-Cap ETF (EWZS), iShares MSCI Taiwan ETF (EWT), iShares MSCI Japan](https://www.binance.com/en/support/announcement/6aa342d0fc094247b161cb8624824485)  
  <sub>Binance, 6 hours ago</sub>  
  Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ),...
- [Trading Systems Reacting to (EWZ) Volatility](https://news.stocktradersdaily.com/news_release/12/Trading_Systems_Reacting_to_EWZ_Volatility_121026075801_1796950682.html)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci Brazil Etf (EWZ) movements set the tone for institutional models. Trading Systems Reacting to (EWZ) Volatility.
- [Binance Plans Dividend Reinvestment for 12 bStocks Securities](https://www.google.com/goto?url=CAESaAHEIkXX_n0ErJa_aDF1mWMnTNnVoaHx0KUT4jlZ8fpSssBTT2Sd1GWNB_1OSG4VSpUa1ibf2wQ-ZNSohzyvAbFfFTj8o2U_k0ZTdgXf9Mj3oIlmHV9AAzWVcJiRVHNj8WzXD6m3-yrH&gsessionid=jLpoF71VmBHhgwzusnpZrsVAl-Dot7LMIi8wSuy0QPutz2hL7odSXQ)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  Net cash dividends will be reinvested after withholding taxes and fees, with holdings snapshots scheduled in batches from Dec. 14 through Dec. 18, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.40 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 30.91 (-1.6%), 50d 35.03 (-13.2%), 200d 36.31 (-16.3%); 50d below 200d
Momentum: RSI(14) 40.7 | MACD -0.869 vs signal -1.034 (histogram 0.165)
Returns: 1d +0.8% | 5d -2.4% | 1m -6.3% | 3m -19.4%
52-week range: 28.54 - 43.54 (now 12.4% of the way up)
Volatility: ATR(14) 0.97 (3.2% of price) | annualised 20d 49.0%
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
Three-year record: +3.1% a year | beta to the market 0.76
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
Weighted price target: +35.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 200.55M | fund size: 6.10B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Trading the Move, Not the Narrative: (EZA) Edition](https://news.stocktradersdaily.com/news_release/24/Trading_the_Move,_Not_the_Narrative:_EZA_Edition_121026081601_1796951761.html)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Ishares Msci South Africa Etf (EZA) movements set the tone for institutional models. Trading the Move, Not the Narrative: (EZA) Edition.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.52 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 60.66 (-0.2%), 50d 62.97 (-3.9%), 200d 66.58 (-9.1%); 50d below 200d
Momentum: RSI(14) 45.3 | MACD -0.681 vs signal -0.872 (histogram 0.191)
Returns: 1d +1.3% | 5d -1.6% | 1m -9.5% | 3m -11.6%
52-week range: 56.26 - 81.60 (now 16.8% of the way up)
Volatility: ATR(14) 1.56 (2.6% of price) | annualised 20d 40.4%
Volume: 0.09x the 20-day average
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
Three-year record: +23.7% a year | beta to the market 1.15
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
Weighted price target: +28.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 7.90M | fund size: 478.11M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Metal or Miners? Why Gold Stocks Have Outrun the Gold They Dig Up](https://247wallst.com/personal-finance/2026/12/10/metal-or-miners-why-gold-stocks-have-outrun-the-gold-they-dig-up/)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  If you're near retirement and thinking about adding gold to a 401(k) or IRA, you have two basic choices: own physical gold or own the companies that mine it...
- [Global X Gold Explorers ETF (GOEX) Stock Price | Quotes & News](https://www.moomoo.com/stock/GOEX-US?chain_id=Name1K9-3FXPhg.1lhmf80&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A107%2C%22f%22%3A%22www.moomoo.com%2Fetfs%2FGDXJ-US%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest Global X Gold Explorers ETF (GOEX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Silver Price Today, Silver ETF SLV Falls 7.62%](https://www.google.com/goto?url=CAESfQHEIkXXU3tLXqVAFwqPDLKbuXtNYtnUnwgMUZsqivPccc6QisxXEc4wVEu1wRnEOZptlGDQ1J45S-RNhNfC80HA0NgU0_kccgfi5RlbM5ReBeBw_ILR5ESgy4sDVsNNObbiwZV7WjXk1j4s-Rr1_nDFYZOEoRTEHVoA7flx&gsessionid=nVjDjcbsmjXHKPk_lPh_qOWHAvajBr5li6azmqLFMuF1hAxTbqjXLg)  
  <sub>Gotrade, 11 hours ago</sub>  
  Silver price today: the silver ETF SLV fell 7.62% to $39.27 and the gold ETF GLD fell 4.13% on Dec 10, 2026, a day after the Fed raised rates.
- [VanEck Gold Miners ETF (GDX) Stock Price & News](https://www.google.com/goto?url=CAESXQHEIkXXjLlLEPgo7oicXEGaeG-mQ8AbKniXzLuZdGmWNX4M55PQhf9JI7uYK85TPDiwV-R9EuYvBiNPAjbE9LO3evLm-WB9qmPyY5s50hIswdFTrTMVcGEAaE4MTQ&gsessionid=nVjDjcbsmjXHKPk_lPh_qOWHAvajBr5li6azmqLFMuF1hAxTbqjXLg)  
  <sub>Syfe, 19 hours ago</sub>  
  Get the latest VanEck Gold Miners ETF (GDX) stock price, key stats and news. Track & Trade GDX with $0 commission on Syfe.
- [Texas shifts nearly $500M of rainy day funds into physical gold - report](https://www.google.com/goto?url=CAESqAEBxCJF10X-NUrc4ADbsvrMsqIAgRJjVgBvI2JbWlo49UhFh3zazNOdyTLFEUCtz9RVLIyuure8O-q1p8ehyejtXYdk_F4cZ2KWYo5z2yzoqNlZWWAxQm14O9fetf5XDAJoIsjuPCbcCyaW8V4MS7Xt8YGb5DW91kUOX0uZ1wwwuKdWE5YLyvlHTEvnurqXnNP-yamkUbFjcGFJEy1Ui9zUmxtsgjIkyK8&gsessionid=nVjDjcbsmjXHKPk_lPh_qOWHAvajBr5li6azmqLFMuF1hAxTbqjXLg)  
  <sub>Seeking Alpha, 8 hours ago</sub>  
  Texas has purchased nearly $500M in physical gold using its Economic Stabilization Fund, commonly known as the rainy day fund, as the state seeks to...
- [Options Whale Alert: $3.95M Bearish Long Put Opened on $GDX](https://www.google.com/goto?url=CAESmwEBxCJF1xtSPZjwmamjc8_hiBI2yc3dX5wFmOhvm_clnwiuWOVs_4I65CM4L80q0eSMOjqj75kekxsJVQWTPvOlFEzrLvGyv_Wd_baHzviAZhuLFrM6XT8d9JdcyOLC0Wgamdfd5briMQnt3wgf-JqRh14jPGZJ1H8SA3PvxyBpNe94koefy08GOu9wf5KjnYbrDewVXo7AmVoXGQ&gsessionid=nVjDjcbsmjXHKPk_lPh_qOWHAvajBr5li6azmqLFMuF1hAxTbqjXLg)  
  <sub>Moomoo, 10 hours ago</sub>  
  VanEckGold Miners Equity ETF(GDX.US)$ closed down 6.86% at $78.49. A trader bought 2500 Dec 17, 2027 $85.00 puts to open a Long Put. The position carries a.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.41 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 77.86 (+0.7%), 50d 82.07 (-4.5%), 200d 87.22 (-10.1%); 50d below 200d
Momentum: RSI(14) 46.9 | MACD -0.353 vs signal -0.944 (histogram 0.591)
Returns: 1d -0.1% | 5d -5.4% | 1m -8.0% | 3m -16.7%
52-week range: 68.40 - 115.84 (now 21.1% of the way up)
Volatility: ATR(14) 3.40 (4.3% of price) | annualised 20d 59.7%
Volume: 0.13x the 20-day average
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
Three-year record: +43.3% a year | beta to the market 0.94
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
Weighted price target: +23.0% above the current prices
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
Share count change: 1 week: -2.3% (-548.55M) over 7d | 1 month: +12.2% (2.50B) over 30d
Shares outstanding: 292.93M | fund size: 22.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ), iShares MSCI Brazil Small-Cap ETF (EWZS), iShares MSCI Taiwan ETF (EWT), iShares MSCI Japan](https://www.binance.com/en/support/announcement/6aa342d0fc094247b161cb8624824485)  
  <sub>Binance, 6 hours ago</sub>  
  Binance Will Support the Cash Dividend Distribution of Meta Platforms, Inc. (META), iShares MSCI South Korea ETF (EWY), iShares MSCI Brazil ETF (EWZ),...
- [Adobe Stock Falls Despite AI Revenue Surge: Why Michael Burry Is Buying - iShares Expanded Tech-Software](https://www.benzinga.com/etfs/sector-etfs/26/12/64049481/adobe-stock-slumps-despite-ai-revenue-surge-michael-burry-sees-an-opportunity)  
  <sub>Benzinga, 21 hours ago</sub>  
  Michael Burry adds to Adobe despite AI disruption fears as weak growth guidance pressures shares, putting software ETFs like IGV in focus.
- [Palantir Partners with Thinking Machines Lab to Advance Enterprise AI](https://www.google.com/goto?url=CAESugEBxCJF1wODS5SBD6rM_ceNf_oo20gj7N5S_BRQcR7Oydi-3EyUzeE0hB6YXERnYDt3bsgVFunCEf8pvAlug6OKK0qwQrbD4wUYirtuXAZCHpFVl1eWmetfSZrGFkMYkBc9oZwqG0wGS--Fkz3xe8Yz8Ajwl4M-M-u3oode_W92N4y2p9ua6QOoNiIr3_xFyw8bMiBSQZvNVXrxA53PMfPlRJR5hxvcK4PXjQsK0irhlMd8a3jOzJdkK9w&gsessionid=GfV9U8yRRSv4Tfph7-9iYE4oY3ZdjCt8ll3DDueRHAOmmiB1xw-qtQ)  
  <sub>Benzinga, 20 hours ago</sub>  
  Palantir partners with Thinking Machines Lab to bring customizable AI models to AIP customers, retaining ownership of data and fine-tuned models.
- [Binance Plans Dividend Reinvestment for 12 bStocks Securities](https://www.google.com/goto?url=CAESaAHEIkXXa8LfxNXL3UXHcNcV-KYgDxLjMyqlWmleFai2svNa3l1M5-5nMUH5WU3BbdKxxOdB249aMiR9WXUj10CR735AjksjEvc3xSx50oyHivjVNEWnGKRjOpfvhdwQFOQ_Umlsz-pw&gsessionid=GfV9U8yRRSv4Tfph7-9iYE4oY3ZdjCt8ll3DDueRHAOmmiB1xw-qtQ)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  Net cash dividends will be reinvested after withholding taxes and fees, with holdings snapshots scheduled in batches from Dec. 14 through Dec. 18, 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 97.41 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 98.19 (-0.8%), 50d 103.38 (-5.8%), 200d 95.62 (+1.9%); 50d above 200d
Momentum: RSI(14) 44.3 | MACD -0.756 vs signal -1.115 (histogram 0.359)
Returns: 1d -0.3% | 5d -3.5% | 1m -4.7% | 3m -8.7%
52-week range: 74.67 - 112.67 (now 59.8% of the way up)
Volatility: ATR(14) 3.09 (3.2% of price) | annualised 20d 37.0%
Volume: 0.11x the 20-day average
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
Three-year record: +8.7% a year | beta to the market 1.15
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
Weighted price target: +35.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 12.50M | fund size: 1.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI India ETF (INDA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/INDA/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  iShares MSCI India ETF (INDA) · -0.13% · 1.41% · 10.89% · -2.96% · -1.71% · 8.10% · 96.29%. Key Events. Baseline. Advanced Chart. Loading...
- [India, Canada advance trade talks as Modi makes first visit since 2015 (EWC:NYSEARCA)](https://seekingalpha.com/news/4681472-india-canada-advance-trade-talks-as-modi-makes-first-visit-since-2015)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Indian Prime Minister Narendra Modi is visiting Canada on December 11–12 for talks with Prime Minister Mark Carney, with the two countries seeking to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.28 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 52.57 (+1.3%), 50d 49.82 (+6.9%), 200d 49.07 (+8.6%); 50d above 200d
Momentum: RSI(14) 62.8 | MACD 0.830 vs signal 0.972 (histogram -0.142)
Returns: 1d +1.6% | 5d +1.3% | 1m +3.3% | 3m +10.0%
52-week range: 45.42 - 54.56 (now 86.0% of the way up)
Volatility: ATR(14) 0.59 (1.1% of price) | annualised 20d 15.0%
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
Three-year record: +4.2% a year | beta to the market 0.45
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.42 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.2% above the current prices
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
Share count change: 1 week: +29.4% (1.74B) over 7d | 1 month: +25.9% (1.57B) over 30d
Shares outstanding: 143.29M | fund size: 7.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [China’s expanding space arsenal raises stakes for defense investors (PPA:NYSEARCA)](https://seekingalpha.com/news/4681415-china-s-expanding-space-arsenal-raises-stakes-for-defense-investors)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  China is broadening its ability to disrupt or destroy American satellites, potentially threatening communications, surveillance and military targeting,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.11 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 70.86 (+3.2%), 50d 70.09 (+4.3%), 200d 75.17 (-2.7%); 50d below 200d
Momentum: RSI(14) 56.7 | MACD 0.827 vs signal 0.554 (histogram 0.272)
Returns: 1d +1.0% | 5d -0.1% | 1m -0.2% | 3m +1.2%
52-week range: 66.17 - 84.41 (now 38.1% of the way up)
Volatility: ATR(14) 1.60 (2.2% of price) | annualised 20d 27.3%
Volume: 0.06x the 20-day average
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
Three-year record: +22.9% a year | beta to the market 0.99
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.70 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.6% above the current prices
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
Share count change: 1 week: -6.0% (-740.74M) over 7d | 1 month: -7.4% (-919.44M) over 30d
Shares outstanding: 158.01M | fund size: 11.55B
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.03 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 81.91 (-3.5%), 50d 81.49 (-3.0%), 200d 82.11 (-3.8%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -0.407 vs signal 0.040 (histogram -0.447)
Returns: 1d +0.6% | 5d -5.8% | 1m -6.5% | 3m -4.4%
52-week range: 72.18 - 90.01 (now 38.4% of the way up)
Volatility: ATR(14) 1.66 (2.1% of price) | annualised 20d 24.3%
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
Three-year record: +9.8% a year | beta to the market 1.13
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.79 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.8% above the current prices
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
Share count change: 1 week: +1.3% (25.03M) over 9d | 1 month: +2.8% (53.84M) over 30d
Shares outstanding: 24.63M | fund size: 1.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [US Options](https://www.moomoo.com/quote/options-us/total-volume/stock?chain_id=Name1K9-3FXPhg.1lf2380&global_content=%7B%22promote_id%22%3A13764,%22sub_promote_id%22%3A107,%22f%22%3A%22www.moomoo.com%2Fetfs%2FKRE-US%22%7D)  
  <sub>Moomoo, 19 hours ago</sub>  
  Featured Tech Stocks represent leading technology companies with strong market presence, influential in their industries, and notable for robust innovation...
- [Fed board approves new rules that lower banks' capital requirements (JPM:NYSE)](https://seekingalpha.com/news/4681283-fed-board-approves-new-rules-that-lower-banks-capital-requirements)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The Fed approves capital rules effective Jan. 1, 2028, cutting requirements 4.1% for the biggest U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.77 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 68.35 (-8.2%), 50d 70.15 (-10.5%), 200d 70.93 (-11.5%); 50d below 200d
Momentum: RSI(14) 20.1 | MACD -1.943 vs signal -1.337 (histogram -0.606)
Returns: 1d -1.5% | 5d -6.0% | 1m -14.0% | 3m -15.3%
52-week range: 62.62 - 77.93 (now 1.0% of the way up)
Volatility: ATR(14) 1.44 (2.3% of price) | annualised 20d 16.4%
Volume: 0.36x the 20-day average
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
Three-year record: +13.0% a year | beta to the market 0.90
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
Weighted price target: +32.6% above the current prices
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
Share count change: 1 week: +5.4% (196.63M) over 7d | 1 month: +13.0% (444.36M) over 30d
Shares outstanding: 61.67M | fund size: 3.87B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Squeezed by war and liquidity constraints, Saudi Arabia's $1 trillion investment pledge to the US risks becoming an empty promise.](https://news.futunn.com/en/post/1007157614/squeezed-by-war-and-liquidity-constraints-saudi-arabia-s-1)  
  <sub>富途牛牛, 4 hours ago</sub>  
  Saudi Arabia's $1 trillion investment pledge to the United States is now under pressure to be fulfilled. With project progress falling short of expectations...
- [ADX Lists Its First Bitcoin and Ethereum ETFs Through Grayscale Cross-Listings](https://www.arageek.com/en/adx-lists-its-first-bitcoin-and-ethereum-etfs-through-grayscale-cross-listings)  
  <sub>أراجيك - Arageek, 2 hours ago</sub>  
  Abu Dhabi Securities Exchange cross-lists Grayscale's Bitcoin and Ethereum Staking ETFs, its first digital asset funds, taking its ETF line-up to 30.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 35.15 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 35.40 (-0.7%), 50d 35.28 (-0.4%), 200d 37.44 (-6.1%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -0.009 vs signal 0.005 (histogram -0.014)
Returns: 1d +0.1% | 5d -1.5% | 1m -2.5% | 3m -7.0%
52-week range: 33.69 - 40.63 (now 21.0% of the way up)
Volatility: ATR(14) 0.29 (0.8% of price) | annualised 20d 9.3%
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
Three-year record: -1.1% a year | beta to the market 0.11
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
Direction: flat (1 month)
Share count change: 1 week: +1.2% (6.84M) over 7d | 1 month: +0.2% (1.22M) over 30d
Shares outstanding: 15.80M | fund size: 555.23M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [MCHI 261120 50.00P (MCHI261120P50000) Stock Options Chain | Quotes & News](https://www.moomoo.com/options/MCHI261120P50000-US?chain_id=Name1K9-3FXPhg.1ldnt80&global_content=%7B%22promote_id%22%3A13764,%22sub_promote_id%22%3A57,%22f%22%3A%22www.moomoo.com%2Fstock%2FQH-US%2Fearnings%22%7D)  
  <sub>Moomoo, 23 hours ago</sub>  
  MCHI: Could Chinese Stocks Benefit from Economic Stimulus and a Recovery in Consumer Demand? China remains one of the world's largest economies,...
- [iShares MSCI India ETF (INDA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/INDA/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest iShares MSCI India ETF (INDA) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Passport Portfolio: US Markets Tumble Amid Tech Selloff, Asian Stocks Trail Wall Street Losses](https://www.google.com/goto?url=CAES1gEBxCJF1ySPN9fexvVjleeRlku8YZMUpmoAVtN1KzFhtDceeRGkgrYMvu67isOrudCFJEmpdLyrRf2WPVIj1aiyvcs-7heVuJZII6hk54T5KT0hPanzMHGNPNIGYx1euC6Ic8cOuvkBz4I-aUoaQeJsLGHfLWZCDQA9V-1RGBUQzqNMRjxT5cXvxU6Hnc73nol3nVma36sYhvz_K6sCZk3rAYuJdP7ILinGj3qU3Ut8ETwL5yg8CHXvV1UGPuyBpfpfbnc8Xd9-283vwoLCwZhEmP9jgNoA&gsessionid=Pi1-4zLRpsQrh4msacsHWuqPyDVSM-TremHRUs8NrcAOo0ISdr74nw)  
  <sub>TradingView, 10 hours ago</sub>  
  U.S. stock markets tumbled sharply this week as investor concerns about the artificial intelligence buildout and interest rates pressured stocks even as...
- [SPY, QQQ, DIA Fall Amid Tech Decline This Week As Chinese Stocks Hold Up Among Asian Peers](https://www.google.com/goto?url=CAESrgEBxCJF114pS_XQaJpFGEcCAvUUYr_0BVM65fXAEIYJGZehZMVSWsB5BYjadomN-ifYH3JzdpvGAmiRQ3cEIIpMW4OjBtbSwixrGcvwSF1zZVOobbM1MWqRFLAUNAK_PxCB2ahBLufERBcCiYy8bTlFfrxVADWfNptBJNSGfAm1rOXlovyJzJQpB0RICpQ1cIPs_o9bhq8jvTyDk_zOYc4El26SofmBolRijNMmUd0&gsessionid=Pi1-4zLRpsQrh4msacsHWuqPyDVSM-TremHRUs8NrcAOo0ISdr74nw)  
  <sub>Stocktwits, 4 hours ago</sub>  
  All three U.S. benchmark indexes are on track to close the week lower, with the Invesco QQQ Trust (QQQ), the SPDR S&P 500 ETF (SPY) and the SPDR Dow Jones...
- [Anthropic CEO Backs Merging AI Companies: Former FTC Commissioner Calls It A Bad Idea, Says ‘Last Thing We Need Is Further Concentration Of Power’](https://www.google.com/goto?url=CAESiwIBxCJF17aPsm0W19ApAFgLb-jkqnfkCBDJ0Td7sli1UcazjK4j34RsHg7UCnV_haOkcgynhshbpVDvdvE-9A4-waO4el0f7CwhqHFwCcqf3_xieBRndP54y08BoZvJ-VbhgdySpsVceKIb11Vdc75UInUeffCCWKGQP2gkcsugkjKrBOSwOSlelOyNNuTJVuZDQhl8hc6oAU_P9xNrQPjA3eFm96yxGmlp5ltvNR-j7ZaEvbTlKnQLOqpvMYWM6erU4rF16sUo14aaJQ5DpisCKTvRQdOc6fxPDTyQ-r5OVcMRC-22oo64TOlsFALtUX0lR5jeybl0NdQlVfFHFOc3P4P7V8EyzHdIwwM&gsessionid=Pi1-4zLRpsQrh4msacsHWuqPyDVSM-TremHRUs8NrcAOo0ISdr74nw)  
  <sub>Stocktwits, 9 hours ago</sub>  
  Dario Amodei said merging AI companies can be explored in future. The idea was reportedly floated by OpenAI CEO Sam Altman earlier.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.27 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 47.41 (-0.3%), 50d 49.41 (-4.3%), 200d 53.81 (-12.2%); 50d below 200d
Momentum: RSI(14) 43.5 | MACD -0.744 vs signal -0.843 (histogram 0.099)
Returns: 1d +1.3% | 5d +1.5% | 1m -6.7% | 3m -11.3%
52-week range: 46.02 - 64.26 (now 6.9% of the way up)
Volatility: ATR(14) 0.71 (1.5% of price) | annualised 20d 21.6%
Volume: 0.15x the 20-day average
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
Three-year record: +8.0% a year | beta to the market 0.51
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
Weighted price target: +65.9% above the current prices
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
Share count change: 1 week: -0.3% (-16.84M) over 7d | 1 month: +8.0% (401.14M) over 30d
Shares outstanding: 114.74M | fund size: 5.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [AI Stock Selloff Sends Semiconductor ETF SMH Crashing 32% Since October — But This Fund Manager Sees ‘One of the Best Buying Opportunities’](https://www.tradingview.com/news/benzinga:602912785094b:0-ai-stock-selloff-sends-semiconductor-etf-smh-crashing-32-since-october-but-this-fund-manager-sees-one-of-the-best-buying-opportunities/)  
  <sub>TradingView, 6 hours ago</sub>  
  The SPDR S&P 500 ETF Trust (NYSE:SPY) has fallen nearly 10%, while the VanEck Semiconductor ETF NASDAQ:SMH has dropped about 32% since an October I/O Fund...
- [AI Stock Selloff Sends Semiconductor ETF SMH Crashing 32% Since October — But This Fund Manager Sees ‘One](https://www.benzinga.com/analyst-stock-ratings/analyst-color/26/12/64065581/ai-stock-selloff-sends-semiconductor-etf-smh-crashing-32-since-october-but-this-fund-manager-sees-one-of-the-best-buying-opportunities)  
  <sub>Benzinga, 6 hours ago</sub>  
  The SPDR S&P 500 ETF Trust (NYSE:SPY) has fallen nearly 10%, while the VanEck Semiconductor ETF (NASDAQ:SMH) has dropped about 32% since an October I/O Fund...
- [Primer: VanEck Vectors Semiconductor (SMH US) - Dec 2026](https://www.google.com/goto?url=CAESsgEBxCJF16EAT3JsY5Ln78lxENcxtulnRjan7gEdx7K4daa-y7SGi7odXcbhzeasa1YbGG00MEI9K8Ermc6ffLw04h1x9UNhWeSA0cf1xDPmGVoJvr_yZm7I9d8Hi4gJG24PxvA-PpWvucpMOtOwT6LMROru1MjlCE_LqlNnHVJTDLR8U4oq22tpIOKhr5vs4GvkLAKEjqzq055HDA_AaYCt-z06zqIsXRRSZkRzT4DgxsNJ&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Smartkarma, 11 hours ago</sub>  
  Pure-Play Exposure to Semiconductor Mega-Trends: VanEck Semiconductor ETF (SMH US) provides institutional investors with targeted, high-conviction exposure.
- [Options Whale Alert: $65.95M Bearish Long Put Opened on $SMH](https://www.google.com/goto?url=CAESnQEBxCJF13A1hn3Q8NLccGAcaKWqdeuIhpy7InERJWArIogINAmHT4padfBwWaGaLw5YNymunpVnuy8hqShYMVCo2wOxPd2izQzgWC5_cYrUPWNgpQmCVLJbO7zzAZgytGC0kJuP2XhWw07y1cs3sJ1d7ocVeIIoJXuAj7p3EjYJhBUJro0fYh3BjqivSjZGo78aeEgPguH0noIPiwA-&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Moomoo, 16 hours ago</sub>  
  VanEckSemiconductor ETF(SMH.US)$ closed down 5.11% at $413.49. A trader bought 5000 Dec 18, 2026 $550.00 puts to open a Long Put.
- [Big Challenges For The Semiconductor Industry In 2027 (NASDAQ:SMH)](https://www.google.com/goto?url=CAESlgEBxCJF1_cpcNuwFQHG6K1pLpF5uEExGwHRwNhHebs15Q076XT1R4Q6Q04x-805CrNHA3aJb-UtgmyxAVV7wN8EWNJJdpdyj-iDAEG1wojGp53PGDQnFmZ7Htw5I71YH9rizjzxFdexNK8WHu_DHF6R0kIWLYOJbi6VONYVwk8942NUDpBeSHXLjDhTRabXsk-oDVykUrQ&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  The bear case for semiconductors: sales rose 123% in January–September 2026, setting tough 2027 comparisons amid AI spending and regulatory risks.
- [La caída de las acciones de semiconductores en 2026, según VanEck](https://www.google.com/goto?url=CAESpQEBxCJF18O7jDVsPNhlWR-HH-KDBmQkLFKAxthfryO9i-RcCgjojGzCcQaMGXjA9FkQYHf2GmQxIQ3dBuLyAmNfYCF9jwDF_hlRrZ24mkX5Kdh3F8N0VDaunKvEgT757aPaKK3J8TPnnmuqnQxuovu73wSaGwDmNZ8F1ub1SOA0Xrd8h5Wxoq5YfsYPZPoJ1MwpXaMWscJgWjiQjyuUSM0xSEJfwNs&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Funds Society, 22 hours ago</sub>  
  Las acciones de semiconductores atraviesan un período de fuerte volatilidad, pero considero que la corrección actual debe analizarse con una perspectiva más...
- [Direxion Daily Semiconductor Bull 3X Shares (SOXL) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZAHEIkXXD1SAy6JPIY0s1TudqI1jSQ2rqBzuYOPhec15sVewP2nLNyyCxPtAU-RISNA7lAy3txwJroHKrja1Gx3EqVNnwJgNrFsNFrm7PzZaQTES-xE7hlxrxbu61x_XQK3rUXo&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Find the latest Direxion Daily Semiconductor Bull 3X Shares (SOXL) stock quote, history, news and other vital information to help you with your stock...
- [Fear of a Fed Mistake Slams Market With Broad Selling](https://www.google.com/goto?url=CAESowEBxCJF1yENumtq0du9ZPjGDFJbjjK2Wm5CAGG62QYqK0ifuruC14O0NsCMO6XZZ_a7waZ5-_Cb0lAt4YLGRJOLtSR27eJIxaFQAb_gGQrfHnrQPZW0uO7I7n7v9tw4vAoaNZrbM6DfRrRswobArXVtY2kkAobfy-h12E2KCRusYwk_ygUHvARrDzuPujuzgg2LTEigsYXqCezJ7I9xs3zHGuu-&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>RealMoney Pro, 17 hours ago</sub>  
  It was the broadest selling we have seen in a while, and it had little to do with rising rates.
- [Nvidia's 10-Q Points To New Chip Leaders In 2027 (NASDAQ:SOXX)](https://www.google.com/goto?url=CAESkwEBxCJF1_-abYP5v3AiWHmFAnTppTsGyqVUCvldD49lj5reIBypiCDbEKBzzueunojGX4dPyStN3HwUEIKW-NGvIgRlBCzJw6OKIEsNFdQn2enfgp3HiN2_EagFtsrP09F3tpX9CU6xU2NxuFSnf_jnJORjuKpeNsCpy9GtjLSSLb3mZEwsiwnCPRz3n1W3tJTyKeQ&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The bull case for semiconductors: AI spending shifts to lower-cost custom chips, with shipments expected to ramp in 2027 amid financing risks.
- [S&P 500: The Fed Error And Nvidia Aftershocks Trigger Another Mini-Crash](https://www.google.com/goto?url=CAESpgEBxCJF1-x4xeaNGsqbxNmP5LIljSwM6CcbXzaYEaYdCfhJapCNcctlhOvkqj_er3h_YplZmj6ly1JrBnZmMJLH7Qr4N3vqduYiGokQ29j0ELh4wQRAQR2mBYl5fXHTCEp5ZAJiHFHYrp5EJfPjxvTm1-GdVRIyPjU8JsFyWtSqHI3pLSiq-5BSDw69PGLbGSINiuKoAvPE2mvv1UwB6vEIRKIDgF5D&gsessionid=WWP-WnWcdEFrDm97eDKAdnMdTdh2F5KKXU0IAh5-CqrXcKGtUu8ZTw)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The S&P500 is approaching the November 20th lows with the S&P VIX Index at a lower level, and this points to another bounce.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 419.09 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 443.08 (-5.4%), 50d 506.25 (-17.2%), 200d 527.11 (-20.5%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -21.526 vs signal -22.272 (histogram 0.747)
Returns: 1d +1.4% | 5d -4.9% | 1m -17.3% | 3m -22.6%
52-week range: 339.24 - 668.91 (now 24.2% of the way up)
Volatility: ATR(14) 23.78 (5.7% of price) | annualised 20d 86.6%
Volume: 0.09x the 20-day average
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
Three-year record: +39.6% a year | beta to the market 2.32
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.59 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +67.7% above the current prices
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
Share count change: 1 week: -6.8% (-4.25B) over 9d | 1 month: +1.1% (656.91M) over 30d
Shares outstanding: 137.93M | fund size: 57.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Developed Europe (VERGL.XC) Seasonal returns chart](https://uk.finance.yahoo.com/quote/VERGL.XC/seasonality/)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Vanguard FTSE Developed Europe (VERGL.XC) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.76 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 29.85 (-3.6%), 50d 31.25 (-8.0%), 200d 37.49 (-23.3%); 50d below 200d
Momentum: RSI(14) 37.2 | MACD -0.798 vs signal -0.805 (histogram 0.007)
Returns: 1d -0.2% | 5d -1.4% | 1m -9.8% | 3m -27.7%
52-week range: 28.60 - 43.74 (now 1.1% of the way up)
Volatility: ATR(14) 0.54 (1.9% of price) | annualised 20d 23.6%
Volume: 0.01x the 20-day average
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
Three-year record: -3.9% a year | beta to the market 0.59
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.52 on a 1=strong buy to 5=strong sell scale)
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 15.65M | fund size: 450.17M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate Index Fund ETF Shares (VNQ) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/VNQ/)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Vanguard Real Estate Index Fund ETF Shares (VNQ) · -1.35% · -2.95% · -3.33% · 5.84% · 6.28% · -14.48% · 89.43%. Key Events.
- [Moving Averages of the Ivy Portfolio and S&P 500: November 2026](https://www.advisorperspectives.com/dshort/updates/2026/12/10/moving-averages-of-the-ivy-portfolio-and-s-p-500-november-2026)  
  <sub>Advisor Perspectives, 20 hours ago</sub>  
  Valid until the market close on December 31, 2026 This article provides an update on the monthly moving averages we track for the S&P 500 and the Ivy...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.92 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 95.24 (-0.3%), 50d 93.82 (+1.2%), 200d 95.07 (-0.2%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD 0.289 vs signal 0.416 (histogram -0.128)
Returns: 1d +0.5% | 5d -1.8% | 1m -2.2% | 3m +0.6%
52-week range: 87.00 - 100.95 (now 56.8% of the way up)
Volatility: ATR(14) 1.31 (1.4% of price) | annualised 20d 15.1%
Volume: 0.11x the 20-day average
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
Three-year record: +9.0% a year | beta to the market 0.78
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
Weighted price target: +15.9% above the current prices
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
Share count change: 1 week: +0.1% (84.10M) over 9d | 1 month: +2.3% (1.59B) over 30d
Shares outstanding: 730.88M | fund size: 69.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Biotech Could Be the Next Big AI Trade in 2027: An ETF Perspective](https://finance.yahoo.com/healthcare/articles/why-biotech-could-next-big-163400520.html)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Biotech's AI-driven drug development and rising M&A activity could fuel growth in 2027. Explore four ETFs offering diversified exposure.
- [Biotech Stocks Need A Shot In The Arm After Brutal July: Could AstraZeneca-Bristol Myers Megadeal Be The Cure?](https://stocktwits.com/news-articles/markets/equity/biotech-stocks-brutal-july-astrazeneca-bristol-myers-megadeal-cure/cZoRxFHRJ5V)  
  <sub>Stocktwits, 15 hours ago</sub>  
  A potential AstraZeneca-Bristol Myers deal worth $400 billion would create one of the world's largest drugmakers and combine major cancer franchises.
- [SLS Stock Snaps 2-Day Losing Streak: Short Interest Hit 2026 Low After Sellas’ Leukemia Vaccine Trial Win](https://www.google.com/goto?url=CAESvwEBxCJF10PFMxpgANJUF02ocuoHOfcEA4hpwqkz3g_XZYNk-KeQkdXds8ftZWrEELthT31CIh1L9miaOa1X_BKlWG_dVUgs6YusMlGDhIKPyZ2l3BBK84DmZ-t2RUhgNNgAuxXggwXKA7XF5EwvcSQczoOWJmx3URh01Tv7QyU7tn93CEw9NHO8KgLZxaIIn17ixAj4FV7k_PEOUw4yIBhAfSY7A7qDvWbFZJoITLQ6pp0Oc-FS0osk2KlReQg7Hg&gsessionid=L-FbNcwERvvKa8FYBqv8WQ7YfqjvoyEK4ZGlQGSM8e1sWE5dVVBttQ)  
  <sub>Stocktwits, 3 hours ago</sub>  
  Nearly 19% of Sellas' publicly tradable shares remained sold short at the end of November.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 157.00 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 154.87 (+1.4%), 50d 153.38 (+2.4%), 200d 145.77 (+7.7%); 50d above 200d
Momentum: RSI(14) 51.1 | MACD 1.931 vs signal 1.912 (histogram 0.018)
Returns: 1d +0.3% | 5d -4.6% | 1m +0.4% | 3m -0.4%
52-week range: 118.78 - 169.55 (now 75.3% of the way up)
Volatility: ATR(14) 4.38 (2.8% of price) | annualised 20d 38.7%
Volume: 0.05x the 20-day average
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
Three-year record: +26.7% a year | beta to the market 0.87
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
Weighted price target: -5.0% above the current prices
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
Share count change: 1 week: +1.8% (185.37M) over 7d | 1 month: -2.8% (-301.35M) over 30d
Shares outstanding: 67.69M | fund size: 10.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF (XHB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XHB/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  State Street SPDR S&P Homebuilders ETF (XHB) · -3.16% · -3.29% · -3.58% · -3.09% · -7.53% · 15.66% · 117.81%. Key Events.
- [Citi Upgrades Major Homebuilder, Wells Fargo Lifts Target Despite Hawkish Fed](https://www.benzinga.com/analyst-stock-ratings/upgrades/26/12/64068603/citi-upgrades-major-homebuilder-wells-fargo-lifts-target-despite-hawkish-fed)  
  <sub>Benzinga, 2 hours ago</sub>  
  Citi analyst Anthony Pettinari upgraded homebuilder PulteGroup, a contrarian call after the Fed raised rates by 25 basis points.
- [Long-term mortgage rates remain in narrow range, likely to stay above 7% in 2027 (XLRE:NYSEARCA)](https://www.google.com/goto?url=CAESrQEBxCJF14wbdM7EcV_x-KWnsemY2lRIkzHbX8mlNkoY7Btk_KJWcdWy0NQuLDteSmYMQrEv6CRmsSfppdWaMYNdeyOOSysepciUpMFW6wosXDlJYhsrbJ3yWpUN36nRS4YmytS0DSb5_72bFMWryTjOI2hIbbnLyQTMed948mBv7IMNNpKhyMTIijJKG0ML-BEnj-9HSPMr_HZ65I5f__7-jsXe2xjC65i05BtjUw&gsessionid=ZTcPQtnBlePmDYVhD10b1eD3A9x1TGT1esdv2ZY946cOjgdimQRfYQ)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  30-year fixed-rate mortgages averaged 7.23% as of December 10, up from 7.21% last week and 6.22% in the same period a year ago, according to the Freddie Mac...
- [GS: Goldman sets up buffered autocallable note on homebuilders ETF](https://www.google.com/goto?url=CAESkwEBxCJF15BzlzAQnaWksQTXr5F_GIYf3wzskqa0RVUi71HL-SyAAxQnvR62gHEc3pJDAX9eNP1LrSqdFxXXGbxIIpw1hDLwZq-IT-TFxvzWGYVAv5_mUbd6L7azxitdoC0oNO-CX00Oiz8j2c7lDMg9ctVVUE6NestgHycuRK5SHpyBKE9h4COGHyXA1C-uwL-pCNo&gsessionid=ZTcPQtnBlePmDYVhD10b1eD3A9x1TGT1esdv2ZY946cOjgdimQRfYQ)  
  <sub>Quantisnow, 20 hours ago</sub>  
  Goldman Sachs unit GS Finance Corp. is offering principal-at-risk notes due January 4, 2030, tied to the State Street SPDR S&P Homebuilders ETF (XHB).

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 101.42 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 101.39 (+0.0%), 50d 99.81 (+1.6%), 200d 103.25 (-1.8%); 50d below 200d
Momentum: RSI(14) 50.0 | MACD 0.341 vs signal 0.543 (histogram -0.202)
Returns: 1d +1.6% | 5d -1.5% | 1m -1.6% | 3m +3.2%
52-week range: 92.84 - 121.36 (now 30.1% of the way up)
Volatility: ATR(14) 2.63 (2.6% of price) | annualised 20d 29.7%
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
Three-year record: +6.3% a year | beta to the market 1.24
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
Weighted price target: +3.4% above the current prices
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
Share count change: 1 week: -6.5% (-104.63M) over 7d | 1 month: -3.1% (-48.81M) over 30d
Shares outstanding: 14.92M | fund size: 1.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB/)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  State Street Materials Select Sector SPDR ETF (XLB) · -4.69% · -5.87% · 0.30% · 9.70% · 12.45% · 12.68% · 378.80%. Key Events. Baseline. Advanced...
- [XLB, ECL, VMC, APD: Large Inflows Detected at ETF](https://www.nasdaq.com/articles/xlb-ecl-vmc-apd-large-inflows-detected-etf)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the State Street Materials...
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXX9WogilpRxubWNUr10SIgXZigEXqhwA8xtYbH8NVj20_Z0btoF6LsaM8aYesWVnAkd1Gu-PmCWu2RszZnKqt22qjmQrD8ETEtpIt8O71t6VweHrWuduuoeA321FYr&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  State Street Consumer Discretionary Select Sector SPDR ETF (XLY) · -5.31% · -5.53% · 0.77% · -4.23% · -4.47% · 11.58% · 803.59%. Key...
- [Sector ETF Flows Whipsaw During Volatile November](https://www.google.com/goto?url=CAESnAEBxCJF11tVR2fNEsFo5MHieqXzKWCoaq5XhilHR-niLBcSTRk2t4aeg-C5HNVCQcc-5jU1j3VYgoS48xEkQ05LGCSeDCFCMArcK9FfmYTLSdRY5VLL_xMfhQAFGZhK84mDpQW8dzb9SKzaajt4WdqQVF3aHDFZQqpA6JAsSH6iw7kP4y0JkIqDghWZQ5zhvls33AzjeT1HE24W9-k&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>ETF Database, 23 hours ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [Consumer stocks diverge as premium brands struggle and staples gain favor (XLY:NYSEARCA)](https://www.google.com/goto?url=CAESqgEBxCJF16iQuJKdefytnGpSP4w1KfX8AKTjbbfrcfmL4r-1RhTpjuvASh3ZHXHXknDV7GDm0QH0WLLSi4svqGTKKNq9D0pP_F6VM849MUEj2uNO4yWFWnsdjjRZuTNlnS8twod2BwLEczJpBTWWDq7rgFmDv4JiIcWeVdT-vJCSefUiig_7p38h1XpjSzM8JKIcUSTRzUArSejJM7VoSvnBNp3mB90662VuwQ&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  U.S. consumer stocks split: Birkenstock forecasts fiscal 2027 constant-currency growth of 5%-6%, while staples ETF XLP gains 14% since October.
- [Materials Slide as Dollar Spikes - Materials Roundup](https://www.google.com/goto?url=CAESmQEBxCJF12E3rZLIGcoCOb1f6EhzRVlMtioLi9p08ROzVHF3uM4obBO8Luu8Xo3t_HnruLsvByqYyHxIvPdnB4i1J9irXr5r8PjP4wb82KpExfn6WS487VD7cunqJjwRBGxic4L5SJOKPN3632qLi_F0nx91muMHaJKfmBzwwtwWfSenx6qe3fz8qHFDtEOBO3s6dnr9e6Flth8&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Moomoo, 17 hours ago</sub>  
  Producersof metals, grains and other raw materials plunged as the U.S. dollar spiked in the wake of strong inflation data. The U.S. Consumer Price index...
- [XLY January 2027 Options Begin Trading](https://www.google.com/goto?url=CAESgQEBxCJF1_ZHwcvMJdfhsNIHscYgPAS0eCCBeSayqLBEled-IaawQa0CtzkJxw043GlVOJYoepPH79nFHgvDmQjfaXPB2zuctPZZOBnQgnXC2LtiPgkLgnp0tpdPmrPKNNsCHSvEzR8Tz3gxBqbvtnpYvVc1MpudUhyiF9SmWcOtKm8&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Consumer Discretionary Select Sector SPDR ETF (Symbol: XLY) saw new options become available today,...
- [Uranium Royalty retreats 9%, below prior 52-week low amid weaker materials and small caps](https://www.google.com/goto?url=CAESvAEBxCJF18kmg-8x8LgSmWnOtgg6hWcPf4ziJCKqP-sOxIvFIYPZawzPUTCD-n0pPI2KNKbacXqlMlqxiw3msCIf0efoAg-9BqyPGClr9c0yGIJhXz9K4mdbgJ9MBMWRUKWFqZtI6dXppxYYc8zL8j1ppqCcwqslM3lSRZVrjWnI6qlm9dwJDHhaLdo6AztEeDpnTC3AZFtATsxMngahYXX-d_YLTBONTG52NGBeZ8_-fKo-bPsKEXrtJ2TtaA&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Uranium Royalty shares fall 9% to $2.02, below the prior 52-week low of $2.07, as materials and small-cap ETFs also decline.
- [Sibanye Stillwater loses 9% as precious metals peers sell off (SBSW:NYSE)](https://www.google.com/goto?url=CAESpQEBxCJF1_eLylsJRHPWXilGxUav5IjQ4MyopOtjf1tO23CLw7YupXDLaO8f_FwV3E-0ZkUEtYfb1eZSUrz9Jo38j5svURcDBn9wcTkleVsuEHunHHxyEUPtc5c9I5sXy1jkvtbd86WaXFglkrxNQ_cBVuPYS7-BH4fszLwtPkiUOaGvecpREAtbeXiVUeClWVLJI0jyWrl1cE9xsXttqxEjzgqvpgI&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Sibanye Stillwater shares fall 9% to $8.20 as precious-metals peers lose 4%-6% and materials ETF XLB drops almost 3%.
- [Harmony Gold Mining retreats nearly 7% amid weakness in precious-metal miners (HMY:NYSE)](https://www.google.com/goto?url=CAESrgEBxCJF12iY-4mah5-nuZgCIQNLCGmkW8gv7-91DAcN_kH-y0Kra4yJu0q3rPtOOMbWlFN_djTFsDh7Q3QUF4VLcPxc7zdJ71ydDqmc7T6rdfN6hMuKqSvX1A1cw85-Ok-saoXyjCO8aRU1cvoDmY19U6YCIk4RCF8rSDrEz6wqkl5NuORlx6uUQ5iBU3xDipvOcHmFUSFOmndE1ejBreQ2x-cFg5NhyDFrCyRUISM&gsessionid=RTEju_C88hRnMmHzLUXG9CVQmo3dh3gKeW_uh-at74q52lWz6PPTkA)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Harmony Gold Mining shares fall 7% to $14.37 amid weakness in precious-metals miners, while the Materials sector ETF XLB drops almost 3%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.17 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 51.03 (-1.7%), 50d 51.18 (-2.0%), 200d 51.12 (-1.9%); 50d above 200d
Momentum: RSI(14) 43.8 | MACD -0.143 vs signal -0.016 (histogram -0.127)
Returns: 1d +0.8% | 5d -4.6% | 1m -5.4% | 3m -0.6%
52-week range: 45.00 - 53.90 (now 58.0% of the way up)
Volatility: ATR(14) 1.03 (2.1% of price) | annualised 20d 27.0%
Volume: 0.31x the 20-day average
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
Three-year record: +10.2% a year | beta to the market 0.72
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.64 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 71.92M | fund size: 3.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Lumen Technologies sheds 9% amid broader market pullback (LUMN:NASDAQ)](https://seekingalpha.com/news/4681318-lumen-technologies-sheds-9-amid-broader-market-pullback)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Lumen Technologies shares fall 9% to $4.23 as major market ETFs lose 2%-3% and communication services ETF XLC drops almost 2%.
- [All 11 S&P 500 sectors fall as materials lag and utilities lead](https://scanx.trade/stock-market-news/global/all-11-s-p-500-sectors-fall-materials-lag-utilities-lead/58464770)  
  <sub>scanx.trade, 10 hours ago</sub>  
  All 11 S&P 500 sectors declined in Thursday's trading session. Materials sector fell 2.53%, marking the steepest decline among all sectors.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 109.96 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 107.50 (+2.3%), 50d 107.51 (+2.3%), 200d 111.51 (-1.4%); 50d below 200d
Momentum: RSI(14) 55.4 | MACD 1.083 vs signal 0.671 (histogram 0.411)
Returns: 1d +0.4% | 5d +1.8% | 1m +1.3% | 3m -4.4%
52-week range: 99.90 - 120.08 (now 49.9% of the way up)
Volatility: ATR(14) 2.36 (2.1% of price) | annualised 20d 27.2%
Volume: 0.14x the 20-day average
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
Three-year record: +17.8% a year | beta to the market 0.80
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
Weighted price target: +28.8% above the current prices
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
Share count change: 1 week: +4.1% (883.28M) over 7d | 1 month: +1.1% (249.94M) over 30d
Shares outstanding: 202.10M | fund size: 22.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [America's Greatest Opportunities: Weatherford's Breakout Showed Impeccable Timing; Here's Why](https://www.investors.com/research/americas-greatest-opportunities-weatherford-wfrd-stock-breakout-timing/?src=A00220)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  When the stock of Weatherford International broke out of a base after a long, deep correction, the timing was excellent.
- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 23 hours ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [EDF approves $79B plan to build six nuclear reactors in France](https://www.google.com/goto?url=CAESnwEBxCJF11cfUheA0mVmiVncGcOt3bC9BgAOt7m5jWmKDbwZvea8vifHddFwKkOBUJE-_CrP5xIGUEUnUVPOVqHB-1AcoaLgD8T5foXhuCsVhr44eea94yr9ovC7oOI5shcFYUFxBZaMpoXOkAThaFuht3KVu7qNR_a4Doyhr6CjHQtgqA1C3sQ2h_3dpzhuSJ1Z7fdqePMZHcSbV3YY4Sw&gsessionid=BLRvU4_E2Tx7irieWlTBTk-4tifBBrB-HIDwu1PVK5hq8gibMzh6PQ)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  EDF approves six EPR2 reactors in France, with an estimated $79 billion first-phase cost and 40-year power contracts near €100/MWh.
- [XLE January 2027 Options Begin Trading](https://www.google.com/goto?url=CAEShAEBxCJF1744K3hB2ppLChNipEMiCXZVCu-XJy45vDlUjudr-61ssDuptRdIwv2jw7pYuEWWRO4FqPaS5-b6gavzPmCZzlBcWnE3d8TdtXRhNVa4CdyAqCSdLkAtAIM7VviVgD2bxMdEvWjcBSOCqcHhNdKacvzKAWAgELZ0pZ-YsiAF77c&gsessionid=BLRvU4_E2Tx7irieWlTBTk-4tifBBrB-HIDwu1PVK5hq8gibMzh6PQ)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Energy Select Sector SPDR ETF (Symbol: XLE) saw new options begin trading today, for the January 2027...
- [Top ETF Losers: ETFs posting the largest losses today - Yahoo Finance](https://www.google.com/goto?url=CAESbQHEIkXXx76c3eqa92FYfAU7Cb89KgD_ARCsSR4bo2CgAt7fbjI4JhALSPdjjO3ylmq4MrmWbZgvFE5x-fKdpqnCAEcKuvkygVq1EwdLBkTtyP5CQTTXMPFaGxTCHXuFJ8ggU9U2dwLgfJEQwvk&gsessionid=BLRvU4_E2Tx7irieWlTBTk-4tifBBrB-HIDwu1PVK5hq8gibMzh6PQ)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Yahoo Finance's list of top losing ETFs, includes share price changes, trading volume, intraday highs and lows, and day charts for ETFs posting the largest...
- [ETFs Bought $31.0 Million of ConocoPhillips (COP) on Wednesday](https://www.google.com/goto?url=CAESnQEBxCJF1-KXOjpCTdDW2P_ZAhHpwREZBgMDAK_H1qM7u1r8VBDTEjlyhYUJYvLLxMO_jnMeo8Z9vQKWU6PUIR3xciu81tWpoCT8sF2uPpZsYqvEl0I-Wc48-75BK_whLSwEEmEb-rk-4QvXtPiNJGUJfZQkvy5KNIuClLlnzmNQbxvhi0Xv_h7n4ErGpgUxEcVFjhtzNu6Jb1hs5KsF&gsessionid=BLRvU4_E2Tx7irieWlTBTk-4tifBBrB-HIDwu1PVK5hq8gibMzh6PQ)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETF flows into ConocoPhillips (COP) totaled $31.0 million on Wednesday, as 42 ETFs bought the stock and 14 sold it. The buying followed a mixed stretch…
- [Futures Waver After Market Sell-Off; What To Do Now](https://www.google.com/goto?url=CAESrgEBxCJF11Kg5Pqsg_cZwl2RrB7812ZTW-1dEIoXxGoaMGF8VpqEWFBU5bIp9C8h7GZaF6BsWRvS09VtpSOmfnAsIrHH8cbxwxcP2-ZXgl9l5RxjGhWKpktYpAsYeEFALI7Z-btuk3fWJROiC6wATSBpgJbckCvgoCaa62uCS8MAJcVHb-Y6ncP6HpUYVO0sR1RT37VAoKlEb_uwXybQAyLCinlp2QSKf5ZIS2XPsaM&gsessionid=BLRvU4_E2Tx7irieWlTBTk-4tifBBrB-HIDwu1PVK5hq8gibMzh6PQ)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures: The stock market dived, flashing bearish signals in a day two Fed reaction. Nvidia neared lows while recent buys faltered.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.13 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 62.06 (-4.7%), 50d 64.38 (-8.1%), 200d 60.25 (-1.9%); 50d above 200d
Momentum: RSI(14) 33.1 | MACD -0.704 vs signal -0.660 (histogram -0.044)
Returns: 1d -4.3% | 5d -6.0% | 1m -6.7% | 3m -8.4%
52-week range: 43.81 - 70.02 (now 58.5% of the way up)
Volatility: ATR(14) 1.38 (2.3% of price) | annualised 20d 24.2%
Volume: 0.42x the 20-day average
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
Three-year record: +18.9% a year | beta to the market -0.04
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.09 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 186.42M | fund size: 11.02B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SOFI Stock On Track To Post 2nd Week Of Decline – Here’s Why This Analyst Softened Its Bearish Stance](https://www.tradingview.com/news/stocktwits:8075b89e2094b:0-sofi-stock-on-track-to-post-2nd-week-of-decline-here-s-why-this-analyst-softened-its-bearish-stance/)  
  <sub>TradingView, 11 hours ago</sub>  
  Shares of SoFi Technologies Inc. (SOFI) fell about 5% at close on Thursday, putting it on track for a second straight week of losses, as the Federal...
- [The U.S. Treasury yield curve is flattening at an accelerated pace! Could recession risks make a comeback?](https://news.futunn.com/en/post/1007108648/the-us-treasury-yield-curve-is-flattening-at-an-accelerated)  
  <sub>富途牛牛, 12 hours ago</sub>  
  Theflattening of the U.S. Treasury yield curve is altering market perceptions of financial conditions. Analysts note that if the curve inverts, bank stocks,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.48 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 56.39 (-3.4%), 50d 56.19 (-3.1%), 200d 54.29 (+0.4%); 50d above 200d
Momentum: RSI(14) 36.2 | MACD -0.338 vs signal -0.091 (histogram -0.247)
Returns: 1d -0.3% | 5d -3.5% | 1m -7.1% | 3m -4.5%
52-week range: 47.81 - 59.20 (now 58.6% of the way up)
Volatility: ATR(14) 0.92 (1.7% of price) | annualised 20d 18.5%
Volume: 0.18x the 20-day average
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
Three-year record: +17.7% a year | beta to the market 0.57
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
Weighted price target: +12.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 883.44M | fund size: 48.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Industrial Select Sector SPDR ETF (XLI) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  State Street Industrial Select Sector SPDR ETF (XLI) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM...
- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 23 hours ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [Tech selloff is nearing its end with opportunities within next 12 months – Fundstrat’s Tom Lee](https://www.google.com/goto?url=CAESvwEBxCJF16y-h96SVM8ho0dxlR5qUZ511CRQuUyMt-lFTaVbU6vbd2tL3_0mCrvN7ZyIuzlcc-GiHpEj84_w-JEUJqYZlXg8asTwrNQ2f8qj2iMJ_4H6p-ScOEhbxf7pPBQC0pcq9okkLVMzXCbWzvZ9dYRY5w73t2wUMuPjMX4gqkEDip7luE1BfK3MS7jeFmZLr-uLoMboWrcpGXEF_eDHrk_5whyxb285o2pI2XfXuePRRXQT-fT1R2lBW0793A&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Seeking Alpha, 36 minutes ago</sub>  
  Fundstrat's Tom Lee argues that the current market sell-off in technology stocks (XLK) is nearing its end, presenting a compelling buying opportunity for...
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXUegJeY18GtZlGWGocdw9az58hq5a851qChGSGEHNm1hpAr0YsDG8muExstn7aAFlnKu-Kt3rY9KFQPOhFAemKg46LiQSCNvcXZ-0L2vOTaeEl3ptUd8DufGAkeDprg&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock quote, history, news and other vital information to help you with...
- [Which ETFs Give You Caterpillar As Data Center Demand Builds?](https://www.google.com/goto?url=CAESqAEBxCJF13sPjX5FXvEH6qZiYjAk5tSE3VzaI8fqnRNY4K62DH_kUq8saKPNacMe0DvCC93ADwULoTdouBw9oRHgYY05ELFnpK9a1olDF82HhBGodo0kF8rnWTh9HN5nA8t1fDOcIxKzu-wBQzMSfhvWDvYpOWMeCGyMlKdZsZ_JfUq0o91GvnxzNPF-DGGc1mKIzlRyENUOo6Fihj34Rw8u2h54FrwE7Us&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Simply Wall St, 20 hours ago</sub>  
  You might like Caterpillar for its construction and mining reach, but owning the stock outright means living with its company specific risks.
- [Caterpillar Stock Falls As Nscale Pauses Construction at AI Data Center Project](https://www.google.com/goto?url=CAESyQEBxCJF18la7GwSdn2lzrNNY8AkrojoIUkn4aIM9GU5fhW8FzxqnYVxfoFAg4ct36Y3VBYo31l3244lSCadS-dANh0ty7lqL_6bzRAboroY6uUd-gImLMQaszwjqyEhHE8waoUUNXQdQ4rmewJTO_fDKVro-m6fxt0LL4KiJ1k-LyIovdNL2p8Hk0dXsUdpOshjIRmjMwsRyOsJ8tyfpVGSElh22h9-y4XYm1IytIh3dPQSx_e_FdMooe27ZBJ-fpB7Dx-IBwndFAA&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Benzinga, 23 hours ago</sub>  
  Caterpillar shares fall as Nscale pauses construction at its West Virginia AI data center while seeking financing for the Anthropic-linked project.
- [3 ETFs For Caterpillar As The Construction Boom Takes Shape](https://www.google.com/goto?url=CAESoQEBxCJF10VrD8liih_-cgN9kLEHadVd2vOOJrTRhmGEa7GSQioST6YOAAfeD3qFEx9tC9O4iaW86M7kpYAPa-6QQ_j_0kKvTGjeGOatOTEnhjdKs_BYN_XUaD6SEnqDmB--3YC3BYZZoRH-GHp6EwICw8hU6LuptAYLbE4KE97t62-aVZ94OJrW667nyihOqV0S_S543SlBPdUrvfeK5qrsMQ&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  You could own Caterpillar directly, or own it inside a fund and let your stake ride alongside dozens of other businesses. Holding a single stock means you...
- [Powell Industries retreats 8% amid broad market pullback (POWL:NASDAQ)](https://www.google.com/goto?url=CAESmQEBxCJF151J5zXU8CXSBzOeld6_s2X98-mzimN2tGoUs_iv9PbNA8N9ioKrRwGUDdNG06dpo9AcCgHEIAooApUt8xJn2463tWFBCfoudEfi9cXzcy-atgIwZ4El4ohou84F0JLJodWOjEtIKOjT9YmD7socdGfQPnK0qfAHJcRcJ3mMqahFYygzcLH8CwojvaeeELp1JcHkGlM&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Powell Industries shares fall nearly 9% to $152.91 amid a broad market pullback, as the SPY drops 1.5% and industrials ETF XLI loses 2.5%.
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXtcB7Ki7Z-aljTk--2ZgUwU59TGLODYA2FShAXc_J6khmzjGBvhdCKT0rYxB4WrCPXRZEDjj7yLPNTfjG8dSKJuB8E2UmL1QAXK9q0T5F1yOSGV5rgKGdbVDzXy51BQ&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Symbotic retreats nearly 7% amid broad market pullback (SYM:NASDAQ)](https://www.google.com/goto?url=CAESlwEBxCJF191n32Y07I8wj9e9KVH8LWe5tv55ZGkO2FTgkINzalAZMFl82H-huKTorgik634uIiY_d_B9G45Zj2hWxuyv8wRf_zXxoTqixcBG_wds4YyeA9PhGNvvt7y5kF94zEBHk9P37Cxwblg6o82PXw_EHFEHk71RM6ed06UrZJG3-70JW9lbB8lF5SuUmrG5ZEnJRAcs&gsessionid=gtHnx4l-fsErA6hFtSbqoDHQ9J4qgcd4IdGtp6C77HbCLQZPvrr1Xg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Symbotic shares fall 8% to $32.69 amid a broad market pullback, with SPY, QQQ, DIA and IWM down more than 1% and XLI off over 2%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.33 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 165.65 (-1.4%), 50d 167.17 (-2.3%), 200d 172.73 (-5.4%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -0.304 vs signal -0.113 (histogram -0.192)
Returns: 1d +0.5% | 5d -4.3% | 1m -4.5% | 3m -3.9%
52-week range: 153.53 - 186.51 (now 29.7% of the way up)
Volatility: ATR(14) 3.33 (2.0% of price) | annualised 20d 28.5%
Volume: 0.12x the 20-day average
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
Three-year record: +17.3% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.72 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 136.63M | fund size: 22.32B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Tech selloff is nearing its end with opportunities within next 12 months – Fundstrat’s Tom Lee](https://seekingalpha.com/news/4681637-tech-selloff-is-nearing-its-end-with-opportunities-within-next-12-months-fundstrat-s-tom-lee)  
  <sub>Seeking Alpha, 35 minutes ago</sub>  
  Fundstrat's Tom Lee argues that the current market sell-off in technology stocks (XLK) is nearing its end, presenting a compelling buying opportunity for...
- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 23 hours ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [Xtr.-Wld Green Tech Inno.U.ETFA (GTIL.DU)](https://www.google.com/goto?url=CAESbAHEIkXXOYAQkJc9F-fP24cBxb0BjW6UDACwtQMLs_o58HePkTGm-EQbMr0PcaC2QC960jy0nV7eWls-jYSx1rxS-EonDwNoJLT2a3lvBNPqUG8UR7UfywfJLGHbN6C2xReDdYJNmov4F8BGnQ&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  View Historical Risk Statistics for Xtr.-Wld Green Tech Inno.U.ETFA (GTIL.DU).
- [Intel falls 7% as broader market and chip peers decline (INTC:NASDAQ)](https://www.google.com/goto?url=CAESmAEBxCJF10AbCWm0ghktunXi9giD9TgqFpFXe38T3sNFaEpzA6tHHe0kT8MsEnIKdG8Lms5uf3pXqtYWwHYkkSgaIzLZl7vNZWMRwkdmxqcPjA6BCr8bCYJPG1qZv-ZEx_BUXoQpcOCj2o6F4o5TJnJMvEuwIb2Y4rxVehYdeDXzjE12ya5Bhix8LuIruYl97SIaLK6iX2FTMg&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  Intel shares fell 7.4% to $53.28 in the session, as SPY declined almost 3%, XLK just over 4%, AMD nearly 7% and Nvidia just over 5%.
- [Applied Digital slides 7% amid broader market weakness (APLD:NASDAQ)](https://www.google.com/goto?url=CAESnwEBxCJF18dGxUNg5t-QQE68qC6B817nna33-Mp5zx5gZqwuwV5GF_GDR0WWEQSHWo1dBIZC7A6yAV8GWmSDh6iHl_NlGNmfoCUVbRXJbsOjXmG3QCv9XjzxvaAWYYhHPojM7ctRXUE05_0cppkjq3xg2GYNpcSwxoSCP6Hc3PlIzgWpidsJIJ1qiFvtQzeEROKWzGHSR8Mdj_VBVkevdJI&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Applied Digital falls 7% to $12.13 as SPY and QQQ each drop just over 2%, XLK falls almost 3%, and CRWV and Dell also decline.
- [Corning slides 7% amid broad market sell-off (GLW:NYSE)](https://www.google.com/goto?url=CAESlQEBxCJF17nKRt6dIszc0GT70aISMm0HlSfmjWCe4Q_m6iENXuDwfrZapB8MLpTd_nDOyaNJkUjiCWiDbPJq-cuHCcPCZvC68qjH1VGLsg7gqZLTtpn41p_7P3UkLZ-1IqgzmPkXE6hSKuCpCnVGiGc1MqUwGGWrSFUd_dpzmxxs-AUgjv0QWi61K_rHdkYZ4xQAlBJJww&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Materials-science company Corning (GLW) declined 7% on Thursday as the broader market sold off sharply. The stock traded at $100.49, down $8.02 on the day.
- [Nasdaq, Dow, S&P 500 Futures Extend Selloff Despite Cooler Inflation, Nvidia-Led Tech Rout Deepens — Trump Slams Fed’s ‘INSANE’ Rate Policy](https://www.google.com/goto?url=CAES_gEBxCJF12SC4ZtVJ7_sQ1mH5X51MkiKG2GfCYz263_Cda6TS8SB5r65FrLLNuQoP_j1c5Z6op4B4-g5utgq0AgQjivZk8iuB0H4EYZG_HxhBPm4MydY6Nx6TOECSbmpUsGV0YBVCKPUDpLW8qNRWyyjBs6G5zk11UGk8eGSL7S9_GhpM_2JgS09Z9P0YwkCmZcXAFFBTK85B-Abi52Osn1pRPV1KYwVGhIwkrAOews1mVqmfkBrLsiXXyeDEWjZ1tbEqT9hMLOKnPWpqBrDEOZvoGqPmasoF9rcjNJ51p4vvtdhKqcehTrCcF7k3EKO6PPPoqosd7j8xd0o0pl8Hw&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>TradingView, 12 hours ago</sub>  
  U.S. stock futures declined once again late Thursday despite a softer November inflation reading after the Federal Reserve hiked benchmark interest rates by...
- [Form 4 VanEck Semiconductor ETF For: 10 December By Investing.com](https://www.google.com/goto?url=CAESqAEBxCJF16_RZsBAQVUfwvq2N7fv7NWqrdaKgE9CdDKzYcbEduimnlISD2LljJec1dNNp7ANUYFzmg-veeEY8HUhgpRdGMKNLOSDwaQ9ayzZhAUhy8yIK0pqfLU7QaIMIZZG32JTQNyJ8ttwg7oPePvPKdN_lf560s2U2njyVtqxm8aiW14PsdNdxyetYMWKMRIvokTbecPk9Us8lsTclalU79PfP4D-PMQ&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>Investing.com India, 20 hours ago</sub>  
  Filed Pursuant to Rule 424(b)(2). Registration No. 333-277211. December 8, 2026. PRICING SUPPLEMENT. (To Prospectus dated February 21, 2024,.
- [Teradyne slides 8% amid broad market weakness (TER:NASDAQ)](https://www.google.com/goto?url=CAESjgEBxCJF1_RHjeDTaQqvBACsgi4LLSIt497aChAszIJYO0Eel19y7N-WW-bZjPvaOcO4jdq7XMKvPSVAFupHY1y1lXq9-J4Bh2a_zTkVp3AdX5t_qLnOnQwjQ6x3D757L6vsS3Wp3cO5AKXJW_F8rGNdgyq9o63js3zHEbO1rztVfB7r4Aj-MG_6hnuqSu4d&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  Automated test equipment provider Teradyne (TER) declined more than 7% on Thursday. The stock closed at $211.44, down $17.22 on the day.
- [Teradyne Shares Fall More Than 7% as U.S. Markets Weaken](https://www.google.com/goto?url=CAESagHEIkXXWggCxW64i-0pjkH-h00qM4SvSnsD3Y-gCFYRkg3Hq6nCFjpGzv1Lyg-fB6XuBl_XF2AI5sqHMpsUv_dbCIQWoAUmtkraf0FOaHdd1ZDYE7NACQ28yvvkMgnj4WYiQqtxGpp0RIM&gsessionid=VEhOTWrM73dQ5_PzQ3_tUx_jRKO7jxcEZacQprOwJ5ZWs6xb-A7dSg)  
  <sub>www.tokenpost.com, 17 hours ago</sub>  
  The stock lost $17.22 to close at $211.44 on Dec. 10, while SPY fell almost 3% and XLK fell just over 3%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 154.75 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 160.66 (-3.7%), 50d 175.45 (-11.8%), 200d 172.64 (-10.4%); 50d above 200d
Momentum: RSI(14) 39.7 | MACD -4.644 vs signal -4.893 (histogram 0.249)
Returns: 1d +0.4% | 5d -3.8% | 1m -11.2% | 3m -16.0%
52-week range: 127.50 - 202.00 (now 36.6% of the way up)
Volatility: ATR(14) 5.57 (3.6% of price) | annualised 20d 53.5%
Volume: 0.15x the 20-day average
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
Three-year record: +20.7% a year | beta to the market 1.64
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
Weighted price target: +42.0% above the current prices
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
Share count change: 1 week: -6.6% (-7.43B) over 9d | 1 month: -1.5% (-1.57B) over 30d
Shares outstanding: 684.40M | fund size: 105.91B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [If a Bear Market Arrives in 2027, History Says This ETF Is Built to Survive It](https://www.nasdaq.com/articles/if-bear-market-arrives-2027-history-says-etf-built-survive-it)  
  <sub>2 hours ago</sub>  
  Key PointsThe State Street Consumer Staples Select Sector SPDR ETF is a mouthful, but it is good eatinʻ during a market downturn..
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXZ00jy6z3pDeIh1d1nReRV3XdEpaNOVnCwZ2BjTUtf6bGKlUrYUx9X8IJ_5a1MVxyzgPsu7OjoKBD-MOuwKl1yvFEjIVSpkkNLsm1kIs10QZXj7h0ViaMpvpfy_AN&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>3 hours ago</sub>  
  State Street Consumer Discretionary Select Sector SPDR ETF (XLY) · -5.31% · -5.53% · 0.77% · -4.23% · -4.47% · 11.58% · 803.59%. Key....
- [MicroSectors -3× Short Consumer Staples (XLP) ETNs - USD - Chart Delayed Quote | ETF | XLPD | US06367V8404](https://www.google.com/goto?url=CAESnAEBxCJF14RY2Z5jreZCT3xRuVTqwIy9lVdsJF5YfPN4Ty7BpCu7wi56S8-X61YVtjhQ6WHsGI5aeUELBm1q-6kHNqRCKxO9mdxqam2-4fh-esaOSl8nblQrvSg8oludpVws5AIGYFWaAfGQVYF939Zaditm9sei4mXfElB6JIXu9COO4SC2KdC2cG_k2OhCooZtQsIHGu7SvdwD0c8&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>4 hours ago</sub>  
  Find the static price graph for MicroSectors -3× Short Consumer Staples (XLP) ETNs - USD (XLPD) on MarketScreener. Price in Delayed Quote..
- [Sector ETF Flows Whipsaw During Volatile November](https://www.google.com/goto?url=CAESnAEBxCJF182rILngH1xAAzQQKxyiwwTIfFXPT3bmhaRkynllMLk0WU_Y_w5IkkffMugYh-wIzN9C5o93HNlA4heoPq1l97Y98Lfvj5bIV7cpr-kYNlRxQ8pOtS0NR27pcqP8n9ZSYdcQaR2m0kqGYiDJNiAwmKhudIWHPTMmGl28nU7S6sJ_osbhSFHZ7F8S3c1p0I-ynKSJcunm-AU&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>23 hours ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows..
- [Costco tops sales estimates amid the recent 'stocking up' trend (COST:NASDAQ)](https://www.google.com/goto?url=CAESngEBxCJF11DhRpmBOMu7B0B2slt-qmDW8cNxsGpKV79L4mW7oU04TqvSs0XVUhrSRuFmdajcIpNYcJAjGhQlQ3nRbOrN5akKJQ8d3ZEtx39_X6Efk4kX84DjkUw1FzX-Ks_vTdHHUcMifhEvjGeNXnlUdMQt7YOKmWQmLnkSwDqBcVySRiPwUVSuFXeo5w6XLxjnPmD9r3P9tlyG7ROkhQ&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>18 hours ago</sub>  
  Costco's fiscal Q1 comparable sales rose 11%, topping the 10.8% estimate, while digital-enabled sales grew 19.6% and net income reached $2.51B..
- [The State Street Consumer Staples ETF outperfor...](https://www.google.com/goto?url=CAESiwEBxCJF15SHgbUcP0DaIlZUmnc1Mref845FhvuVEe9Q4oosENiviZwx6P7Ct9s9fpT_CP9Obp6JqAF56lWvtxUf1qsdJEaQrpgokBtTgvhNlzk9NcfAQOB1s3xey6x0OTolP0XP4zj1tHqFx1MRx_rfjsaX3yg3isoOHEpCbxt72wbTctNzhng58ilA&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>2 hours ago</sub>  
  The article says the State Street Consumer Staples Select Sector SPDR ETF outperformed the S&P 500 in each of four bear markets: 2000–2002, 2007–2009,....
- [Consumer stocks diverge as premium brands struggle and staples gain favor](https://www.google.com/goto?url=CAESxAEBxCJF17I6bawLTwKeD4-lLz1ggJIFksU73h6caq9ibbUBFyriYIQjUOrrVYORW8VZAW-mXqdRvrFcA9tt2vjErh5j2kC0eo8lybKR1oMyPGQngK_DI2iA4TgUtrfsLFEuQ12qoKnO0z9RH4hlJMls0gzT1xz_z2teENTgdiIMVeUt3MDniiy6lMMGxfLb3ELb-6qra6np-0Kkb_r8qDxmPrq2FPbLNB4FxRBCaxGMzks58T-8B3PfVIysVpMWIjlJQcju&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>22 hours ago</sub>  
  U.S. consumer stocks are showing increasingly divergent trends, with weakness in premium apparel and footwear brands contrasting with strength in more....
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXiPh4ykDQO884BOsoYuCdM7YO4kQP4ZMQgtm8CBV5DmNknczczJBvV6DKpM93dQvv0eLIXEHQfAay82Smeqr6UWKL58jYpdRBzmWEmVFjg-IY3LA_Ew5I7mK4kzVt&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock....
- [XLY January 2027 Options Begin Trading](https://www.google.com/goto?url=CAESgQEBxCJF1yB3zRGXJWGCjLK8K9-QQaMSBa1RoW9khv-VS1YrLPZKYTUydDZ0OzaKacF63S78mnm3MFqAXRkbUtKM-M53gBIli0wUu7XHDpZAz7PUye2ZGHChAktqJuTUh6-DPjmTJ7VKMHNKKGcKgvwfXRyge5X9rWSUlu5KkVHGnXU&gsessionid=bEICC8c5lHhX2DW0cm6rxabaK2i8Yhu0SmMfRGTfDjS78xVAAI_i0Q)  
  <sub>23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Consumer Discretionary Select Sector SPDR ETF (Symbol: XLY) saw new options become available today,....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.25 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 91.44 (-1.3%), 50d 88.94 (+1.5%), 200d 85.24 (+5.9%); 50d above 200d
Momentum: RSI(14) 47.7 | MACD 0.469 vs signal 0.817 (histogram -0.348)
Returns: 1d +0.4% | 5d -2.6% | 1m -1.3% | 3m +6.9%
52-week range: 76.62 - 92.68 (now 84.8% of the way up)
Volatility: ATR(14) 1.39 (1.5% of price) | annualised 20d 15.7%
Volume: 0.14x the 20-day average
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
Three-year record: +12.2% a year | beta to the market 0.35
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.81 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 210.17M | fund size: 18.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Interesting XLU Put And Call Options For January 2027](https://www.nasdaq.com/articles/interesting-xlu-put-and-call-options-january-2027)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Utilities Select Sector SPDR ETF (Symbol: XLU) saw new options begin trading today, for the January...
- [11 Of 11 Sectors Fall In Thursday Trading As Defensives Lead](https://www.benzinga.com/etfs/sector-etfs/26/12/64040255/11-of-11-sectors-fall-in-thursday-trading-as-defensives-lead)  
  <sub>Benzinga, 23 hours ago</sub>  
  All 11 sectors are lower in Thursday's regular session, with defensive and growth sectors split across the top three positions. The leaders are separated...
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXSHuaCZUXKB2hz9tYzWBpoarVI3bC4qMEno4PiL3mGsJV9X9fwqWPNEkXoPjjwZptEIDgZMnOqUL8bhOjI7fd7owXyGEkZt7v8ZLaZKrwGxm9zUzeFtvzZvMaGE75&gsessionid=m6sDpVJzVvWg0DtFauGcD7vkO9WpNEd_05F4l0rzh6g_l1rRBfEEKQ)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock quote, history, news and other vital information to help you with...
- [2 Closed-End Funds Looking Like Long-Term Opportunities](https://www.google.com/goto?url=CAESmAEBxCJF11TVa-SJgK6vQxZkktN5AauypB08Jtz8b1yOrKjZ1QfB3a9Ju73bfo0b8q8Ty9OVHElUar4p8HlFeeoagtmJIPNB74Hp-8TlXIaZasuxW1_rhEKx1kq_1TIHVSr1MDhbchltbElX0HGVBJ22FxwRec16b3hbakJZa_G-dHlW5ySq9dy3bowj-rf8gp7o5br7VfOR9Q&gsessionid=m6sDpVJzVvWg0DtFauGcD7vkO9WpNEd_05F4l0rzh6g_l1rRBfEEKQ)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  The tech and AI sell-off has started to produce more attractive opportunities for investors looking to enter into that space.
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXeMoI0ChP1a8EVcw7WqF-4b3ukFlDMT_N9aPzXLKI921ed5mUklW1T3cdnzHWjRpu_70v5L5NUs3IUaVQLzxlx8xmSp_nnOqiHnzVIhOs65ri2_egRh8Kc44rQoNu&gsessionid=m6sDpVJzVvWg0DtFauGcD7vkO9WpNEd_05F4l0rzh6g_l1rRBfEEKQ)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Form 4 VanEck Semiconductor ETF For: 10 December By Investing.com](https://www.google.com/goto?url=CAESpwEBxCJF11O2Qc_w0mQqD2P3vpfoQA3JXvxNV6eiE8dOtGHDuK9VHa2U-sa1txm51Ut5Ua5m3u-nojk5b5JFyygslFskQKvIQ1go0eJ3NlURhZK1hOaGs3H6iyQrHRVnjlaODuozgLjOnIV73uELQ0OHulnN98hWxFsunGtIagTdEdPXtMwqQbqKvbZLJ4MViZwUQOKuD3xLJAu9bHNN2--Rv99w7BygOA&gsessionid=m6sDpVJzVvWg0DtFauGcD7vkO9WpNEd_05F4l0rzh6g_l1rRBfEEKQ)  
  <sub>Investing.com Canada, 19 hours ago</sub>  
  Filed Pursuant to Rule 424(b)(2). Registration No. 333-277211. December 8, 2026. PRICING SUPPLEMENT. (To Prospectus dated February 21, 2024,.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 42.70 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 43.65 (-2.2%), 50d 42.88 (-0.4%), 200d 44.20 (-3.4%); 50d below 200d
Momentum: RSI(14) 40.7 | MACD 0.108 vs signal 0.279 (histogram -0.171)
Returns: 1d -0.4% | 5d -3.8% | 1m -2.6% | 3m +2.1%
52-week range: 39.25 - 47.73 (now 40.7% of the way up)
Volatility: ATR(14) 0.60 (1.4% of price) | annualised 20d 14.3%
Volume: 0.18x the 20-day average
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
Three-year record: +14.7% a year | beta to the market 0.31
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
Weighted price target: +15.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 163.27M | fund size: 6.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Form 4 iShares Russell 1000 Growth ETF For: 11 December By Investing.com](https://ca.investing.com/news/stock-market-news/form-4-ishares-russell-1000-growth-etf-for-11-december-93CH-5008954)  
  <sub>Investing.com Canada, 4 hours ago</sub>  
  •The Buffered Digital Return Notes Linked to the Least Performing of the S&P 500 <sup>®</sup> Index, the State Street <sup>®</sup> Health Care Select Sector SPDR <sup>®</sup> ETF and the...
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/XLY/)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock quote, history, news and other vital information to help you with...
- [Why America's Safest Investments Could Ruin Your Retirement](https://www.google.com/goto?url=CAEStQEBxCJF1zozEk3MM3f5J0YzkgDgXS7wDHdBmzhZWIBf9tkI0_fBuIJis1yC2_vwuycvFza3mhiPUMtVfeXAboIgkPQrtSREkkYqvc12lGkbVCv2aGFjIwtcztEp8mzqtaijx-DjZ-8BSWarO3DZSd0fjuNCOq_glsJS9tx77bJ_xKH90NUPOg0_Z-3Ixg7NC2lBabQ0wATZAV6gJ7iZpfWRXLQTs8ESGHAKtTNcXS7FhaMvUm6c&gsessionid=lQuhq1vH3vqFQDtN_aSpDJD27roYR0148Zrtmxo2g9T-EelAwJgEkA)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Rising Treasury yields are luring retirees into what I believe is one of the most dangerous retirement investing traps. Even seemingly modest inflation...
- [Pfizer Stock in Focus After Analyst Upgrade: What’s Happening?](https://www.google.com/goto?url=CAESswEBxCJF12MO95ij3fcwLyBVS2NOWs6nm5nhlGqrIe9JaTfCrODqX6X5KS_eiPrmkmOhuxL7v7dLJc4zvW0cwcTdEr9izdJkyffHMnnovscKNSvewGVJJzRtJRRlUSAJ4Qnaf1k-EqFKs8K03rT0PULl4YqN6j5oIgIq0GtNm-R3Wedud4nZo5XGqFz5e36nSWnxWQ-ktNE8zXD2nOweN3PK8mDzcZS1ZskvZsqwfW5zvbEGvw&gsessionid=lQuhq1vH3vqFQDtN_aSpDJD27roYR0148Zrtmxo2g9T-EelAwJgEkA)  
  <sub>Benzinga, 21 hours ago</sub>  
  Pfizer shares edged higher Thursday after HSBC upgraded the stock to Buy from Hold and raised its price target amid health care sector weakness.
- [Options Whale Alert: $424K Bearish Long Put Opened on $XLV](https://www.google.com/goto?url=CAESnQEBxCJF1z-NtWjNaWoVB1A44MLzbifYfEI13A5_zBJ4kyIEZfBFduvXxrgkUvur-C_D8F6yZVtH8OMPTbPPvlg7vTAdvywKv-KKaDEZNyC67j-c-k1_7P1RmPdBT_gX8YbJ-H0CZ-pMee9v0mi3neGRngPII3Vc_748DV9Q95e3VxzDnjq9R1N1T8mS-h1JsB7ff9QXYEiDW16MRRmk&gsessionid=lQuhq1vH3vqFQDtN_aSpDJD27roYR0148Zrtmxo2g9T-EelAwJgEkA)  
  <sub>富途牛牛, 16 hours ago</sub>  
  TheHealth Care Select Sector SPDR® Fund(XLV.US)$ closed down 2.27% at $179.64. A trader bought 1087 Jan 15, 2027 $181.00 puts to open a Long Put.
- [State Street Industrial Select Sector SPDR ETF (XLI) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXnJXJJUcki_5nOFESJnd4Fn23jeNp5-FxViMJ_6YdnkOpg3ZbQGCBRLYV6dLn9zCCL-Itzq-t7L_7WOa4S4YcKVHQyHFzvi5GYyGU_GSxrHKTkQvR67xFwHU2Wm7_&gsessionid=lQuhq1vH3vqFQDtN_aSpDJD27roYR0148Zrtmxo2g9T-EelAwJgEkA)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 180.32 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 183.00 (-1.5%), 50d 180.44 (-0.1%), 200d 162.68 (+10.8%); 50d above 200d
Momentum: RSI(14) 45.4 | MACD 0.201 vs signal 0.747 (histogram -0.546)
Returns: 1d +0.4% | 5d -2.7% | 1m -4.6% | 3m +7.5%
52-week range: 142.84 - 189.66 (now 80.1% of the way up)
Volatility: ATR(14) 3.16 (1.7% of price) | annualised 20d 21.6%
Volume: 0.11x the 20-day average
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
Three-year record: +13.5% a year | beta to the market 0.39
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
Weighted price target: +13.1% above the current prices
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
Share count change: 1 week: -3.8% (-1.83B) over 9d | 1 month: -1.2% (-549.26M) over 30d
Shares outstanding: 257.66M | fund size: 46.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/XLY/)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  State Street Consumer Discretionary Select Sector SPDR ETF (XLY) · -5.31% · -5.53% · 0.77% · -4.23% · -4.47% · 11.58% · 803.59%. Key...
- [Retail sales rose 3.4% in November per NRF, led by demand for electronics (XRT:NYSEARCA)](https://seekingalpha.com/news/4681647-retail-sales-rose-3_4-percent-in-november-per-nrf-led-by-demand-for-electronics)  
  <sub>Seeking Alpha, 31 minutes ago</sub>  
  November retail sales rose 3.4% year over year to $563 billion, with electronics and appliances up 7.6%, according to the CNBC/NRF Retail Monitor.
- [XLY January 2027 Options Begin Trading](https://www.google.com/goto?url=CAESggEBxCJF13OYQ8aHaNgAakZ3cmXcRhnyjUWRc29fE3us_8VGcOItPTrenO3UnUlleUMRsxf1rZxfXEjnDziRtDBndxk6eINNvtCTXqMnRzboS5b7JjfYT7we20ibP6pc4pmEwftSEajKrs5ZzZ9kxnWk9OsYXDq-b4Gudga7lWIXIEiH&gsessionid=7_svWSjBEKV2H8y7bmBaawHRZKfKpCkhY-jBesyvZ7XgGKG-VqAgvw)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Consumer Discretionary Select Sector SPDR ETF (Symbol: XLY) saw new options become available today,...
- [Consumer stocks diverge as premium brands struggle and staples gain favor (XLY:NYSEARCA)](https://www.google.com/goto?url=CAESqwEBxCJF19KzOGOpVqSROYXZvvSsVBoQUpQvhcZt37EM9tW7Q9vO3jsxMghvyCiDOfCnTXXJcnLycI0JYKpEozs_aYtuX71sdVdO2u4KDUD3EZKKIFbN0WDPix4kMc2SlodtQ_PkrajIQkjqt47PNP-FcueDG1BXQRLTgRfbf2dwh1Jg_VPMSsGaxR8nj-uzuLPNu4ZBhvu-OexDBK94nVXwI6cAix5mnkAGb_0&gsessionid=7_svWSjBEKV2H8y7bmBaawHRZKfKpCkhY-jBesyvZ7XgGKG-VqAgvw)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  U.S. consumer stocks split: Birkenstock forecasts fiscal 2027 constant-currency growth of 5%-6%, while staples ETF XLP gains 14% since October.
- [What's Going On With Amazon Stock Thursday?](https://www.google.com/goto?url=CAESnAEBxCJF12qm8xyvses-agZcfUnHdvc7eIecgViomt_DBCiIgPuLNxvs1xEgI84u_BXpCvuyNOYfKPwwyGlHrEfIHlHwDhFAXqX0mrITC2xw5nD-miRC6tNQGlQOfKCzBP2-ZKAhdqhMgYLfWJKK4UFatvY5pA_oN_Z6L_g4bEwGLJUT21pJUumXM3OaI9Pxtje-AUYDX26J_D8wSXs&gsessionid=7_svWSjBEKV2H8y7bmBaawHRZKfKpCkhY-jBesyvZ7XgGKG-VqAgvw)  
  <sub>Benzinga, 22 hours ago</sub>  
  Amazon stock drops 2% in a broad sell-off as it plans AI-powered Alexa mobile devices for 2027. See key AMZN technical levels.
- [Whirlpool slides over 7% amid weak market session (WHR:NYSE)](https://www.google.com/goto?url=CAESkgEBxCJF1-0_mlzN5kao3QvOSNJ7MvrAsLCGu2wwKP1eJtEJbGsmpNnMIQLhejIvJxU0C2FjjMe0vGDQqgNrwt45q3SaOzcKHmTgBKnD4BiRUJJQuNhEGeVz6QpdadPN3Pq3kZSWQTXexrCrjaIJhXa0d0GRpIBIfOUjXd85kbeOHfX1wmR1qfmhF6opcBOnrq7aYQ&gsessionid=7_svWSjBEKV2H8y7bmBaawHRZKfKpCkhY-jBesyvZ7XgGKG-VqAgvw)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Whirlpool shares fall 7.3% to $21.01, below the $21.51 52-week low, extending a five-day decline as major market ETFs drop more than 1%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 115.56 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 117.99 (-2.1%), 50d 116.33 (-0.7%), 200d 115.45 (+0.1%); 50d above 200d
Momentum: RSI(14) 44.3 | MACD -0.094 vs signal 0.532 (histogram -0.626)
Returns: 1d +1.0% | 5d -3.7% | 1m -4.5% | 3m +2.4%
52-week range: 105.66 - 124.52 (now 52.5% of the way up)
Volatility: ATR(14) 2.34 (2.0% of price) | annualised 20d 26.9%
Volume: 0.14x the 20-day average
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
Three-year record: +11.4% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.8% above the current prices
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
Share count change: 1 week: +6.2% (1.33B) over 9d | 1 month: +6.8% (1.45B) over 30d
Shares outstanding: 197.69M | fund size: 22.84B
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.69 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 10.83 (-1.3%), 50d 11.40 (-6.2%), 200d 10.45 (+2.3%); 50d above 200d
Momentum: RSI(14) 42.6 | MACD -0.153 vs signal -0.153 (histogram -0.000)
Returns: 1d +0.8% | 5d -2.2% | 1m -4.1% | 3m -6.6%
52-week range: 9.02 - 12.47 (now 48.4% of the way up)
Volatility: ATR(14) 0.19 (1.8% of price) | annualised 20d 31.5%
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
Cost of holding this fund instead of sugar itself: -7.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.6%, commodity -3.0%, gap -3.7% | 6 months: fund +13.8%, commodity +28.6%, gap -14.8% | 12 months: fund +11.1%, commodity +18.2%, gap -7.1%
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
Share count change: 1 week: -31.9% (-18.36M) over 7d | 1 month: -31.6% (-18.11M) over 30d
Shares outstanding: 3.66M | fund size: 39.12M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [USDA cuts corn export view and lifts stocks above forecasts](https://www.tipranks.com/news/the-fly-commod/usda-cuts-corn-export-view-and-lifts-stocks-above-forecasts)  
  <sub>TipRanks, 22 hours ago</sub>  
  The U.S. Department of Agriculture lowered its 2026/27 estimate of U.S. corn shipments abroad by 100 million bushels to 3.175B in its monthly supply and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.94 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 17.19 (-1.5%), 50d 17.62 (-3.9%), 200d 18.15 (-6.7%); 50d below 200d
Momentum: RSI(14) 39.2 | MACD -0.131 vs signal -0.135 (histogram 0.004)
Returns: 1d +0.2% | 5d -2.5% | 1m -2.5% | 3m -15.4%
52-week range: 16.47 - 20.29 (now 12.3% of the way up)
Volatility: ATR(14) 0.23 (1.4% of price) | annualised 20d 16.2%
Volume: 0.06x the 20-day average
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
Cost of holding this fund instead of corn itself: -8.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.4%, commodity -12.5%, gap -2.9% | 6 months: fund +0.8%, commodity +8.5%, gap -7.7% | 12 months: fund -5.0%, commodity +3.0%, gap -8.0%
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
Share count change: 1 week: +28.3% (29.19M) over 7d | 1 month: +24.8% (26.37M) over 30d
Shares outstanding: 7.82M | fund size: 132.53M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Commodities: Supply Outlook Weighs On Oil Prices](https://seekingalpha.com/article/4977033-commodities-supply-outlook-weighs-on-oil-prices)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  US natural gas prices continued to rise, reaching their highest level since late January amid colder weather forecasts and strong LNG export demand.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.34 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 33.68 (-4.0%), 50d 37.00 (-12.6%), 200d 37.73 (-14.3%); 50d below 200d
Momentum: RSI(14) 32.6 | MACD -1.195 vs signal -1.304 (histogram 0.109)
Returns: 1d -1.2% | 5d -3.6% | 1m -14.3% | 3m -15.5%
52-week range: 32.34 - 41.43 (now 0.0% of the way up)
Volatility: ATR(14) 0.73 (2.3% of price) | annualised 20d 32.3%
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
Cost of holding this fund instead of copper itself: -5.7% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.5%, commodity -13.7%, gap -1.7% | 6 months: fund -18.2%, commodity -15.1%, gap -3.1% | 12 months: fund -2.2%, commodity +3.5%, gap -5.7%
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
Share count change: 1 week: -26.7% (-169.86M) over 7d | 1 month: -16.7% (-93.81M) over 30d
Shares outstanding: 14.45M | fund size: 467.46M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [If Gold Glitters in 2027, Get to Know This ETF](https://etfdb.com/leveraged-inverse-content-hub/if-gold-glitters-2027-get-know-ugld-etf/)  
  <sub>ETF Database, 56 minutes ago</sub>  
  When the curtains fall on the year 2026, the precious metal gold will rank as one of the year's most disappointing assets.
- [Buy GLD At $338, Or Wait For The Dollar?](https://www.trefis.com/stock/gld/articles/634101/buy-gld-at-338-or-wait-for-the-dollar/2026-12-11)  
  <sub>Trefis, 3 hours ago</sub>  
  Today's big story: Why Love The Yo-Yo Economy? If you've been waiting for a better price to buy gold, you have one. SPDR Gold Shares (GLD) has fallen nearly...
- [Karen Finerman Says the Case for Owning Gold May Be Stronger Than Ever Despite a 4% Selloff](https://www.google.com/goto?url=CAESwgEBxCJF15XHhE4qvwU27DXUMxdLVm-EzJj4vIFXlxLt1TcqtOOuVgBYQ1kfSEUG8C7McvOwjUSjFEp6iu2dZwYSIOeuFFv9bMx3TNLA1fQtRmZIIcq6FFAs2SSAVhgJmNHuJbaVSs_D9d87F7POYr_fcRU-5IQhWujGGVXbiIatzEm6kFLZwnMdmb4tgw0GIFkOxSM0-e5jQKBb6Hc9QUPEPMJ5IZpXqT8jdp276dxGxAJfwdakChXmfUrhh1Gozj_KsA&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>24/7 Wall St., 13 minutes ago</sub>  
  Karen Finerman says "The reasons to own gold are still there, maybe more so than ever," even as GLD sinks 4% in one day. Rising rates hammered gold: the...
- [GLD Price Forecast — AMEX:GLD ($345) $362 Upside Target on 1,032.72 Tonne Holdings and Fed-Day Gold Reversal](https://www.google.com/goto?url=CAESzwEBxCJF18Uf4LZa9AtzGaTEPiw0kPlREcbijGCn6E1aZGWX-6SxSSILroNZt4iCL4OqcGWTWs8F9kSAbJ3j41VFLQaIBbw65z7PnjsOkaTNX5DhL2_bH0PUdcPb9JDmx2sw6Wyr77H31bIYUy7oSD7NJxAVds-UYngFCfFbGI_p-uVrRX9Q1VX9hCO7PRGsXBWWxyg0iFMl4nKlPdmo2DMvaTYezOuyMnI1hF-n18JaGcriLlWb8BxNyttJrY1akPM5E4aTMw_2WBf3MoTdAgM&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>TradingNEWS, 17 hours ago</sub>  
  Trading News GLD slipped toward $345 after a 2.35% Fed-day rip to $352.71 as gold fell to $3770 on CPI, but holdings rising to 1032.72 tonnes and a $3,73...
- [Gold Outlook 2027: Navigating The Bends](https://www.google.com/goto?url=CAEShgEBxCJF13aRk6RWTegGQ5ofyuN3641WvKHtYbFZGx82z9xJvemRTld8Fapo1zKkAY7OHdvQLsN-qMIQnwD4W4RyUDSCOjunmsSn2ztvi7zsoypLJ6i1422qRkdRMEYT5_qwh_YEhi8bkaso8Zuf25FfxU09s7hCBTIfeCUyYMuNNnFNf8FuXQ&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Looking ahead, gold's performance in 2027 will largely depend on how the global macroeconomic environment evolves.
- [Gold mining shares fall nearly 7% as gold drops 4% and silver 8% on Fed rate-hike outlook](https://www.google.com/goto?url=CAESUgHEIkXXbJZmsv0f1zdHNY5xBLTkMXMBnjjPnA92RT_v8qN87T59L4bMGpdXXh8O0K4rJhH8A3me38Tp-qr32yIDahpbiNrfHY0l-r-i-zJP4sg&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>Howl.Link, 5 hours ago</sub>  
  Spot gold fell 3.9% to about US$3682 an ounce on December 10 and spot silver fell 8.0% to about US$43.14, as a stronger dollar and a sell-off in US equities...
- [Silver Price Today, Silver ETF SLV Falls 7.62%](https://www.google.com/goto?url=CAESfQHEIkXXvTRgDgE9z4UN6WkuHfYq2CoJkouw1Z-mRPoywUY84REw73AI6Mpo8UpSVFKA6h4g3n5oQUS6fTjBap2N8rTx-siqRg5f40YFD-NK3NXcuGde8hFwJLrkWUTy9FMrbBEcqcRAnMfj7CJ9xXVlNK2pG9qKTxTK9mCC&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>Gotrade, 11 hours ago</sub>  
  Silver price today: the silver ETF SLV fell 7.62% to $39.27 and the gold ETF GLD fell 4.13% on Dec 10, 2026, a day after the Fed raised rates.
- [Your Gold ETF Has a Tax Surprise Most Retirees Don’t See Coming](https://www.google.com/goto?url=CAESmwEBxCJF1zc-0y3s_zoqPfZpajw5qszXmQE_hdq766ZNPnPgWncgmZ2-RwYtLhh4Pim8dy-mpf7BHFkjzvRn_S-9fDvbkVQsKoO0pIry80p0YQ64YYMjN2uKX9NPr6-UtIs4qO7uHHdyxn4_O1cHPraijS6b66UmajHPHfRIXYTiOWOGpSxn1H9r94Mpe8ps2QRSxIYkMU9fYCAPfQ&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  GLD gains get taxed as collectibles at up to 28%, not the lower stock rates most retirees expect when selling gold ETF shares.
- [GLD NTA 10-12-2026 $3.73206](https://www.google.com/goto?url=CAESgQEBxCJF11okvd4yxF34-_s_jacUqwG5SHN9YCzVL-B-aad8uhY5AuxBJdJIXcnrk1ZjtBMzKAX1DXjyKurhsXYMvvejk1qfg532qE6pwQigQQnXNqB8RnBoZDIihW74cojzAh8JM-xeIY44j3xcEbK-8whSgqbDXWT0b1uWx9ufBLA&gsessionid=iPDnjihVdNwElE2WIsHi-fBcH2267dyskWSdbzOjqkvRlc-5ZcvVOA)  
  <sub>BusinessDesk, 17 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 10-12-2026 $3.73206. Financial updates and company disclosures on BusinessDesk.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 337.94 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 339.41 (-0.4%), 50d 359.88 (-6.1%), 200d 396.93 (-14.9%); 50d below 200d
Momentum: RSI(14) 43.3 | MACD -5.142 vs signal -7.190 (histogram 2.048)
Returns: 1d -0.1% | 5d -2.6% | 1m -7.5% | 3m -14.0%
52-week range: 322.87 - 495.90 (now 8.7% of the way up)
Volatility: ATR(14) 7.83 (2.3% of price) | annualised 20d 32.2%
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
Cost of holding this fund instead of gold itself: -1.4% a year -- a steady drag
Measured: 3 months: fund -14.0%, commodity -14.3%, gap +0.3% | 6 months: fund -12.6%, commodity -12.0%, gap -0.5% | 12 months: fund -13.1%, commodity -11.7%, gap -1.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 260.30M | fund size: 87.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Does Holding SLV Beside Stocks Lower Your Risk?](https://www.trefis.com/stock/slv/articles/634275/does-holding-the-slv-etf-beside-stocks-lower-your-risk/2026-12-11)  
  <sub>Trefis, 1 hour ago</sub>  
  Today's big story: Why Love The Yo-Yo Economy? The iShares Silver Trust (SLV), a fund that holds silver itself, is now about 63% below its January record.
- [Silver Price Today, Silver ETF SLV Falls 7.62%](https://www.heygotrade.com/en/news/silver-price-today-dec-10-2026/)  
  <sub>Gotrade, 11 hours ago</sub>  
  Silver price today: the silver ETF SLV fell 7.62% to $39.27 and the gold ETF GLD fell 4.13% on Dec 10, 2026, a day after the Fed raised rates.
- [SLVK - 3x Silver ETF Stock Price and Quote](https://www.google.com/goto?url=CAESWgHEIkXXpUrJmBw8GpxX9nSEL90NmJ6LHKEdyObuqOHZq45oHu3ZzhgmVEJgKOSGdYYDrGSd4Yo2Tp6RH67ePrIp20Y7ZoNCDjI-ysguugvGTQqMuCLS0gEzbQ&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>Finviz, 13 hours ago</sub>  
  SLVK - 3x Silver ETF - Stock screener for investors and traders, financial visualizations.
- [SilverBeES Falls Over 4% to ₹141.83 as Silver Prices Extend Losses. Check Reasons Behind the Fall](https://www.google.com/goto?url=CAESzgEBxCJF1-NtveKqfM4yfketrpFVUrXYkUSldme5Um970OA3NeIR1aQUHnMdRfmQ6Dvq2VO9bOoz0DVGRg483U5Q3bGQwsj7FRORBi5si4n28AeiQRxdLnb9mrHlynta3e2ey0GAhCc7QrX1WbUyONjbHNrZPIyUh69sr_3qAowPmYP_js66smOI-UHF4mhcMVM3akPgjD7wHPu9pbWGNzl97F0LYSdKD81K55hw8-H2-06XHbHQ2ZwJ0q5DLQzydsUruEtPX-wxuCjUerpp2A&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>Kotak Neo, 7 hours ago</sub>  
  SilverBeES comes under pressure after international silver prices register their biggest single-day fall since May. Check the reasons behind the decline and...
- [The ‘Precious’ Metals That Trade More Like Factory Stocks Than Safe Havens](https://www.google.com/goto?url=CAEStgEBxCJF13PHCcG0zokJVKxonuVRqrXlMDcEWhbDpDxrzO_RbQi7oyL06TdW0C4dycWdLCVLg67F9FfXzDCDnPCgB3RcHzuES_K8gHWXIsDHdUlPhDF8V5pfTTc5Tu-Jdd8COiZMs5zYW_ED9lVFZ7qmleG7ok6yIP22ec0lTj0LrrKo5huKa_50wFaQBC1vHAtx21hqczd14i0A0qWPbRaHkK2rwjOM7TUW2QKd-QV3fMJLL-1yoQ&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  Many people who own gold, silver, platinum or palladium as a hedge treat all four as one asset class. This year, physical-metal funds tracking these metals...
- [Silver ETFs plunge over 4%, gold ETFs fall nearly 3% as bullion prices slide amid US Fed rate hike fears](https://www.google.com/goto?url=CAES4AEBxCJF17mSPjOA5P55juX-1dcuB1WfRtAgUqdsgIPUsiNGS9N9iZEReRYtUDlnRrgPeiV3L10zFZPlaL_K43Tix1Z7CR6_RHi8jY6h63jnRs2VlVT0d_I0UKHq7CBX5xk2ygVn6op4tOmncQfRmDG3QmNupoBURTSDI3LIoma235pLLo3sw4DB4DPCH2tpki4mqinkSWn9uCmJZvhxGFZUo3Wk-o4BVnbHvzO451mc8qY9jH_pSdqRMH-dE45954r43oGgzr-XrZKgLgYclPBt-MeTHDSDpf-Bf8sL6JfXSQ&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>TradingView, 10 hours ago</sub>  
  Gold and silver exchange-traded funds (ETFs) witnessed sharp selling pressure on Friday, tracking losses in international precious metal prices amid a...
- [If Silver Gets Back to Its January High, Here's What a $5,000 Investment Today Would Be Worth](https://www.google.com/goto?url=CAESgwEBxCJF19ebknjDSzfYgvx6wS5jihe33XtXYiFE0FeH0-4Xgxx3lJTojlP1kGVwKb56rZF6HCswf9v-up-IECEwsSf34X6UuGYwVII7H0Neg3d3ndVpddF5J2yVk1RNKLUxHcG2RGgZtjyj2o19mL8XmZcBBE_7i72CpD91NbE0Pdof7w&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>AOL.de, 9 hours ago</sub>  
  The price of silver reached an all-time high of $121.67 per troy ounce on Jan. 29, 2026. Today, it trades at about $43 -- so a $5,000 investment at its peak...
- [Investors pour over Rs 18,000 crore into gold, silver ETFs in November. What's driving the rush towards pr](https://www.google.com/goto?url=CAES8QEBxCJF1wX5ZlbLXfw2OJd9zfu1A_x0tIfsCbb6y9gHDEol_7btEx46oIWmmRxPkgpQw8WtOB2VRkiWnkARTYgP6xxuDKeuyBSIt6rKVEkLenS5q_aZXaapc5EzBlhmwaHwV2aHHDvzO614qNBjJGthLvQ6mqdTF5b0LTzp206k67h5sNDp1SXh44uThDVR2WEKWTj4XmC1gOy8ak2sUUdMeuk4bBoK67zBdxrZL_H4_RioOslbsktpAJoQMFcJIR_vfhtJ05ARxTiP2vaUDteFEboVgXFHGvDBm9i7-lAr60qcSxQTUbL7_4OM6XmJRKL0&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>The Economic Times, 9 hours ago</sub>  
  Investors poured a record Rs 18355 crore into gold and silver ETFs in November 2026, nearly three times the inflows recorded in October. Gold ETFs attracted...
- [Gold & Silver ETFs Decline Sharply; IT, Defence Weak](https://www.google.com/goto?url=CAESpwEBxCJF12hncp9AAZzAA-3NkHZEgj8ZISdqVmp2HQZAkO8lrYTMP65k5RWNo49EVadXHHBEvp_l2GAMdwzlTGQ5U5yqHXlSTxfXn7Fm5x80vIk2lryWpIFlifdbusEuByJEYtLOG0fj_diqcpa7cfhK14EYkG3MnJlMRL8qy4DhVshbUrAuKUgxsN-uRTgOC5p2IrF8jY-atZ1k4F4LPXuk2_7_Z9lLUQ&gsessionid=hz6O_1fCgR_vuCtF_VRQT5ahjP05vqEXpsQZFdLHv0136tSxDHci5w)  
  <sub>HDFC Sky, 8 hours ago</sub>  
  Mumbai, Dec 11: Gold and silver exchange-traded funds (ETFs) fell in trade on Friday, with all 26 gold funds and all 20 silver funds lower.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.63 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 40.10 (-3.7%), 50d 46.03 (-16.1%), 200d 58.66 (-34.2%); 50d below 200d
Momentum: RSI(14) 38.8 | MACD -1.655 vs signal -2.078 (histogram 0.423)
Returns: 1d -1.6% | 5d -7.4% | 1m -17.2% | 3m -32.0%
52-week range: 36.84 - 105.60 (now 2.6% of the way up)
Volatility: ATR(14) 1.71 (4.4% of price) | annualised 20d 61.5%
Volume: 0.22x the 20-day average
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
Cost of holding this fund instead of silver itself: -2.7% a year -- a steady drag
Measured: 3 months: fund -32.0%, commodity -32.0%, gap -0.1% | 6 months: fund -37.0%, commodity -36.3%, gap -0.7% | 12 months: fund -31.1%, commodity -28.4%, gap -2.7%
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
Share count change: 1 week: -15.7% (-3.87B) over 9d | 1 month: +1.6% (329.15M) over 30d
Shares outstanding: 538.87M | fund size: 20.82B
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.37 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 26.12 (+1.0%), 50d 26.36 (+0.0%), 200d 25.56 (+3.2%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD 0.072 vs signal 0.014 (histogram 0.058)
Returns: 1d -0.5% | 5d +0.2% | 1m +1.6% | 3m -4.8%
52-week range: 21.71 - 28.14 (now 72.5% of the way up)
Volatility: ATR(14) 0.26 (1.0% of price) | annualised 20d 13.1%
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
Cost of holding this fund instead of soybeans itself: -1.3% a year -- a steady drag
Measured: 3 months: fund -4.8%, commodity -0.6%, gap -4.2% | 6 months: fund +9.3%, commodity +14.7%, gap -5.4% | 12 months: fund +15.8%, commodity +17.1%, gap -1.3%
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
Share count change: 1 week: -3.2% (-1.26M) over 7d | 1 month: -8.3% (-3.39M) over 30d
Shares outstanding: 1.42M | fund size: 37.57M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Commodities: Supply Outlook Weighs On Oil Prices](https://seekingalpha.com/article/4977033-commodities-supply-outlook-weighs-on-oil-prices)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  US natural gas prices continued to rise, reaching their highest level since late January amid colder weather forecasts and strong LNG export demand.
- [Oil Falls As Market Focuses On Surplus Expectations](https://seekingalpha.com/article/4976799-oil-falls-as-market-focuses-on-surplus-expectations)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  We expect energy prices to fall in 2027 on the back of recovering supply, but there is still a significant amount of uncertainty over how the situation in...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 11.28 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 10.21 (+10.5%), 50d 10.17 (+10.9%), 200d 10.80 (+4.5%); 50d below 200d
Momentum: RSI(14) 63.1 | MACD 0.185 vs signal 0.049 (histogram 0.137)
Returns: 1d -0.3% | 5d +12.8% | 1m +10.4% | 3m +9.2%
52-week range: 9.00 - 16.90 (now 28.9% of the way up)
Volatility: ATR(14) 0.44 (3.9% of price) | annualised 20d 64.4%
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
Cost of holding this fund instead of natural gas itself: -8.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +9.2%, commodity +39.1%, gap -29.9% | 6 months: fund -0.6%, commodity +29.1%, gap -29.7% | 12 months: fund -20.9%, commodity -12.3%, gap -8.6%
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
Share count change: 1 week: -16.0% (-96.03M) over 9d | 1 month: -10.4% (-58.55M) over 30d
Shares outstanding: 44.53M | fund size: 502.28M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Commodities: Supply Outlook Weighs On Oil Prices](https://seekingalpha.com/article/4977033-commodities-supply-outlook-weighs-on-oil-prices)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  US natural gas prices continued to rise, reaching their highest level since late January amid colder weather forecasts and strong LNG export demand.
- [Sen. Rand Paul Blasts Trump’s Iran War and Tariffs as Americans Face Higher Gas and Consumer Prices: ‘We](https://www.benzinga.com/news/politics/26/12/64066038/sen-rand-paul-blasts-trumps-iran-war-and-tariffs-as-americans-face-higher-gas-and-consumer-prices-we-should-end-both)  
  <sub>Benzinga, 5 hours ago</sub>  
  Rand Paul says Trump's Iran war and tariffs are raising prices, while questioning the campaign's success and broader economic harm.
- [Oil Falls As Market Focuses On Surplus Expectations](https://www.google.com/goto?url=CAESlwEBxCJF16vOMb8zR5FmrN1RoBkXNwwXS5E5Q7Fpsq-_53xIVCXOO7OM27RcZz0f0S4Zr2xzHoWKbJvqbn_ggvGbIbU3QAWYT1IoVh1SrItsixdO4UQa6Se0QBf-fhQVsNUFz1UIEhVzyT0Y7YEWQcnj00ul_0jxlZkGFOp9rCQv6h_Q7YXG0R5JPKfel1OKLMthCTxRzNVK&gsessionid=gJLutx8-J678gLazTLrZzdpw-wWJaSv6pqAPBOSMUdB79Z3e-k3BwQ)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  We expect energy prices to fall in 2027 on the back of recovering supply, but there is still a significant amount of uncertainty over how the situation in...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 127.36 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 138.25 (-7.9%), 50d 147.87 (-13.9%), 200d 133.30 (-4.5%); 50d above 200d
Momentum: RSI(14) 33.3 | MACD -3.720 vs signal -3.344 (histogram -0.376)
Returns: 1d -6.6% | 5d -8.1% | 1m -10.0% | 3m -18.7%
52-week range: 66.17 - 169.53 (now 59.2% of the way up)
Volatility: ATR(14) 4.67 (3.7% of price) | annualised 20d 43.1%
Volume: 0.76x the 20-day average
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
Share count change: 1 week: -1.1% (-19.88M) over 9d | 1 month: +2.7% (46.51M) over 30d
Shares outstanding: 14.04M | fund size: 1.79B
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
US Treasury yields: 3-month 4.23% (+0.01 on the week) | 5-year 4.71% (-0.15 on the week) | 10-year 4.88% (-0.14 on the week) | 30-year 5.27% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.64 points -- upward sloping (normal)
US dollar index: 105.33 (+0.43 on the week)
Volatility (VIX): 26.06 (+4.4 on the week) -- stressed
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.57 (bar of 2026-12-11), from 502 daily bars
Trend: vs 20d SMA 21.32 (-3.5%), 50d 22.44 (-8.3%), 200d 23.62 (-12.9%); 50d below 200d
Momentum: RSI(14) 29.8 | MACD -0.462 vs signal -0.451 (histogram -0.012)
Returns: 1d -0.3% | 5d -3.1% | 1m -7.3% | 3m -21.4%
52-week range: 19.88 - 28.00 (now 8.5% of the way up)
Volatility: ATR(14) 0.36 (1.7% of price) | annualised 20d 20.0%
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
Cost of holding this fund instead of wheat itself: -6.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -21.4%, commodity -20.1%, gap -1.3% | 6 months: fund -7.9%, commodity -3.3%, gap -4.6% | 12 months: fund +0.3%, commodity +6.4%, gap -6.1%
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
Share count change: 1 week: -5.8% (-12.97M) over 7d | 1 month: -5.5% (-12.37M) over 30d
Shares outstanding: 10.24M | fund size: 210.60M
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

