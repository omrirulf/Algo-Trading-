# Daily report

**14 Dec 2026, 16:55 Israel time (14:55 UTC)** · 80 names checked · 0 traded · 67 with a problem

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
| Elbit Systems (ESLT) · Company | **Stop raised.** At +1.91R, following the price. Stop-loss raised 719.88 → 768.07. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.61R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** +0.02R, holding 2 shares. Stop-loss 1223.31. |
| HDFC Bank (HDB) · Company | **Holding.** +5.10R, holding 51 shares. Stop-loss 27.46. |
| India (INDA) · Sector or country | **Holding.** -0.45R, holding 2 shares. Stop-loss 53.73. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.72R, holding 97 shares. Stop-loss 70.73. |
| Microsoft (MSFT) · Company | **Holding.** +0.94R, holding 7 shares. Stop-loss 470.84. |
| Nvidia (NVDA) · Company | **Holding.** +0.07R, holding 1 shares. Stop-loss 144.59. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.05R, holding 5 shares. Stop-loss 39.99. |
| Procter & Gamble (PG) · Company | **Holding.** +1.84R, holding 2 shares. Stop-loss 171.94. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.87R, holding 1 shares. Stop-loss 189.15. |
| Oil (USO) · Commodity | **Holding.** +0.77R, holding 28 shares. Stop-loss 137.92. |
| US media and communication (XLC) · Sector or country | **Holding.** +1.41R, holding 44 shares. Stop-loss 106.95. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Holding N.V. (ASML) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ASML/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  ASML Holding N.V. (ASML) · -1.53% · -12.18% · -29.54% · 22.48% · 21.49% · 71.77% · 53,825.05%. Key Events. Baseline. Advanced Chart. Loading chart...
- [An Adventurous ETF for a Heartbeat of the Semiconductor Industry](https://etfdb.com/leveraged-inverse-content-hub/adventurous-etf-heartbeat-semiconductor-industry/)  
  <sub>ETF Database, 37 minutes ago</sub>  
  Regarding production of lithography systems for manufacturing semiconductors, ASML Holding NV (ASML) is the undisputed king.
- [ASML stock price target cut to €2,039 by BofA on lower WFE outlook](https://www.google.com/goto?url=CAEStwEBxCJF11HSCap5zVt2sb_YGA1KKW986jNor1LLqU_BwdLLar8nutDKilNs3HloLT7tu0_-OCJhxcFexv5XMwXjA1gAfpgjZaT9tBVuwChJkYyRAQ7CNrBboU6ZFTcQFDdeCIgnvmm4BXB0IxXpTWc1JK54Uarb0vA83ct1MSpjxDJRkXRUW1MiYUnZBOFZ_eFUzBAw5EIlpxgXHDnhT6YeFDTYhN7Q7bcKglASjLnd_fkjQ7Y9N24&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>Investing.com, 2 hours ago</sub>  
  Investing.com - BofA Securities lowered its price target on ASML Holding NV (NASDAQ:ASML) to €2,039 from €2,507 on Monday, while maintaining a Buy rating on...
- [ASML vs. Qualcomm: As AI Bubble Fears Grow, Which Semiconductor Giant Is the Smarter Buy for 2027?](https://www.google.com/goto?url=CAESqwEBxCJF1zg_7P7oar6fUW03IwOA5CMhJNqyntPrf-cVrb0Wl0KItc-j55xTns-mKJR13EnLIeLyq8wQ6CDkdtDVruFV1KJgT0F-eWLzPAnKK-BA9i3wxxxcEt7MeZpiwRmvpjDhB6mrL8tajR-jTrwpPIIqHkj3gkX0L0UAvSKKXpdHg5jm2VwbvDtaLifiv12NoWR8sCgmbrbLCrpwUhdXYTxLDbJGXIjPVVU&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>Nasdaq, 4 hours ago</sub>  
  ASML's revenue grew approximately 22.5% over the past year, supported by strong demand for the advanced chipmaking equipment.
- [ASML Holding N.V. (ASML) Repurchased 440,452 Shares for €528.2M](https://www.google.com/goto?url=CAEStAEBxCJF1_W42WaMCvodSEknmLn1JuyFAp26-il5SpTFdeOxdE_QdkJ4YU-MCl-O-f6vt-mrnvDZXn_0L7KUOgoivf4IKaWr64F7BlYKFXtDvq_TFRs1beBQivLSqVlCbAXtaKuhrV2IcyUAd9hOZx_HTr5Ahjn6X8QF2wIM0OwSrlw4IqrOEafHszi2NdzPdczeihPGqprB3qRnWS0pilNAWgMutNFLBySVSeN5xw5LLtjukuc&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>TradingView, 2 hours ago</sub>  
  ASML Holding N.V. repurchased 440452 shares from Dec. 7–11, 2026, for €528.2M in total. This is a regular update under its buyback program announced Jan.
- [ASML reports transactions under its current share buyback program](https://www.google.com/goto?url=CAESowEBxCJF15Bv8x73PnV3t-YZ6g9yEQ1Y2k7erJ_SK5egthc7M0I4gu1t9s3rdLecoXZd-eR-V24UZXb-AM8m0GgbkPW7zniCgjTkLPE-6SZ6Pv7NVNG-am8ADRL6wTDzC10ITJbZ7A8Rz_owlBJxX3mXywVBs0gUB_a8SOvoaIGBs_onC1SmQY-NFFdz0B3B4Uz00aOaQWk3KmOYYI960Yq82Y59&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  ASML reports transactions under its current share buyback program VELDHOVEN, the Netherlands – ASML Holding N.V. (ASML) reports the following transactions,...
- [ASML Supplier Sindhauser Materials Removed From China Sanctions List](https://www.google.com/goto?url=CAEStAEBxCJF11nSFQ_-TRd_DeZVt77HW5-RUNZ8sdn3exc66GHnkuTQv0uSbLKjifQ5BXPt0i7tG9cHErspBz5LI_kZJZ_jXdWRw7CHlLjUD6ejzSZs4z1kdMbCo2Yuhh79bcU72iaXlr60Xcg7EC2n_KqzaH2eavu3f906Iu_-3EimuHU7QfyGvkLg-alXmaQlZtnU0xsmLuqokQSVcm1WSBVzslFzPuuOAW_iX8AssdPkDV_zcVU&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>marketscreener.com, 4 hours ago</sub>  
  ASML supplier Sindhauser Materials has been removed from the list of companies subject to Chinese export controls, the regulator said Monday.
- [European markets mixed ahead of ECB's policy decision (EUR:USD)](https://www.google.com/goto?url=CAESlQEBxCJF12GUh1nGuYlKNVqMe7eF37giffsXxxeR5QcNkihe-J9KBd6qliLf6SUACfT7Wz69hUZuinh-Ei3T9QCckbAIDhhqvmViwrG7M9wme5bFsBSyFt0KJ55CAHTxDbwbIzatinbtqTd6woGqYASGzB0AbIQgRWOdVNtZGzWNghfnfLpkn-3E7unqOX75MhuSTlM46g&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  European stocks fall, with the Stoxx 600 down 1.96% to 634.9, Germany's DAX off 2.45% and London down 1.72%; UK and German yields ease.
- [ASML repurchased 440,452 shares for about €528....](https://www.google.com/goto?url=CAESigEBxCJF11e5z56WZS-tgJEk81BKXhKfAW7RMXzA0jnJpg1Gi5TTrUGKuAepzOQS2K9Mbu108oRca9g79llDyPQJkZ9VbAZIaCJ-wXRjuLwbToqt4Rupl6us923Yv87lAS1iWCZEVCKNbtoY8dzndMkbsKRxRc2oo1OIovdP9bXrDNTg3uE3Exaz36w&gsessionid=SvQKmwA5HqtC1ZJ3TMuA-fyGI25Hye0e2GevdVNVW2mIsuaawiGM6Q)  
  <sub>Pluang, 1 hour ago</sub>  
  ASML reported repurchasing 440452 shares under its current buyback program from Dec. 7 to 11, 2026, for a total value of €528243024.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,310.60 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 1,332.55 (-1.6%), 50d 1,504.78 (-12.9%), 200d 1,591.99 (-17.7%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -55.064 vs signal -62.426 (histogram 7.362)
Returns: 1d -0.2% | 5d -1.7% | 1m -12.5% | 3m -17.6%
52-week range: 1,015.43 - 1,989.44 (now 30.3% of the way up)
Volatility: ATR(14) 57.50 (4.4% of price) | annualised 20d 60.8%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 505.09B
Valuation: trailing P/E 32.34 | forward P/E 20.47 | P/B 1,125.25 | PEG n/a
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
Price target: mean 2,016.15 (+53.8% vs last close), range 832.05 - 2,848.16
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

- [Caterpillar Has Been “Cut in Half Almost Exactly” From Its High, per Mike Santoli. Is the AI Power Trade Over?](https://www.tikr.com/blog/caterpillar-has-been-cut-in-half-almost-exactly-from-its-high-per-mike-santoli-is-the-ai-power-trade-over)  
  <sub>TIKR.com, 9 hours ago</sub>  
  Caterpillar fell 8% on Dec. 10 and closed at about half its June 30 record as worries about debt-funded AI data centers hit industrials. Its forward P/E has...
- [CAT Jan 2027 595.000 call (CAT270122C00595000) interactive stock chart](https://uk.finance.yahoo.com/quote/CAT270122C00595000/chart/)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>
- [Caterpillar stock weekly forecast: Sharp pullback brings nearest support into play below $530](https://www.google.com/goto?url=CAESlgEBxCJF16YEc2ijUf6YMjJK3WsxRjP-TzNT8Njo6LD4P2AwuRhvyaQov2_UCrdWBiB71pXfOtIT9Y16yVXodim0Dm2AHYWgzcnO3d9i3La8EtcKdgvdHG2DAHJeF9bjIkMA6Mhg009GOfCQYxlfAgABF_D4mzgeaGc7vA6IKMCgpu2KIAsTWRGlQhLZNjGfUXTsnmtzd5s&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>Traders Union, 23 minutes ago</sub>  
  Shares of Caterpillar Inc. (CAT) are trading near $530 after tumbling more than 9% over the week, marking a sharp and extended pullback.
- [Shareholders who lost money in shares of Red Cat Holdings, Inc. (NASDAQ : RCAT) should contact Wolf Haldenstein](https://www.google.com/goto?url=CAES3gEBxCJF18LBaSgX73frzZYa8WVZxf0CoXPPy2fwKS8kHix0svpIASWFOsh9Lg7QooZ3CEkoD84qDKA5oNLmyReRvUH7qzssHfva3YFioKfDjBggFqq5iDIh2w8BO-s6T7v0BwF45rn7J2oxsUrxoyKcLJJcCWTLU-Vnnktt9Q_IabuqrAIz4XrWlOf3a9yQbSyxr3d5ErBF_BDaNuc3GSQCnVwKzgFcU4Ud46ENgyBBTZEuG4Gn05QIzrhqOtXWSFuMEq9TqK2d53HbndVyCOuPE6Q3tK3aEkBi8ibgDXY&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>PR Newswire, 1 hour ago</sub>  
  PRNewswire/ -- Wolf Haldenstein Adler Freeman & Herz LLP ("Wolf Haldenstein"), a nationally recognized securities litigation law firm, announces that a...
- [Red Cat Holdings, Inc. (NASDAQ: RCAT) Investors: Class](https://www.google.com/goto?url=CAESlwIBxCJF14slzyK0p9OMPxM759SyPXgdcKZOwZHUSJBFbkQ5Lp20uFRdqLPIxWFgDBiOVYVVY_1IGNLr1DGK4q9G9tlOSGTn09kVZ0p0-F-G0iZfzVgexXiRietn2cXrWMBkc4FA6TfyNkQkHnaByGLX7vD1Id45LyFQsTYO0qjjAKo4sr-d2u-Y0w0vlPMjm8lqkJ_TVYiBrp-58RYEaU1GYZAi6oj71DObnbEwOW0pIpDVO_T2fGtcDCTmPKJW9aW76BlV6ahrTv0TrI5mOoiJk-uw8TGf7D8SQ-2eCc9-pMlMRj-ng8SXx4gv4tUw7vJ11oBdEST-nLoK4P9hKSLkd4yjruS-g_WXSCJT0-hEqCvPB1IF3Vw&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>GlobeNewswire, 3 hours ago</sub>  
  New class action for Red Cat (RCAT) urges investors to seek recovery for alleged securities fraud violations – lead plaintiff deadline of 2/5/2027...
- [4 Industrial Dividend Stocks for the Week Ahead](https://www.google.com/goto?url=CAESlgEBxCJF15Fssr1WH8jtt9bijACdNO1kw2l-RE9iwSZZJyR54h0pLGkOeVIi5q5l5fPtIxJ8cJEb6Pd-2U1Gube5J6uqG-n8IVnHm-3Pd4ieXH7PZJMPGx42p_7ZcYuFkE9e0GnD85v7dTjF2q_7F7WmGssCFDa0D55hc_6EiWcE_HmrAs8NeH4yOTCnA_OmPKJFtNWObDs&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  General Dynamics, Union Pacific, Fastenal and Caterpillar all fund their dividends from free cash flow, with payout ratios between 25% and 78%.
- [How Data Center Pause At Caterpillar (CAT) Has Changed Its Investment Story](https://www.google.com/goto?url=CAESwAEBxCJF126gz29LMuzrZc4WTTlcbThBer3ohcZmlgO3yPM1EouarhmGXPf-fOMOKxFw5N7LB1Aqb0ze9BObP1axQAGHClR-ilcGD6as0CwWvsuHd--2V_zI7DDsjzGcmPlcP_-mVhq74m3sDcozfp32ZQ6zZxd-jJOdQCud4dWds4ZM67CFysc1Lan2xxbW7qBLO_cBgAX9NSQXi_NZr7KNaFzmrjkfvAkLmjiV7KfrlrehTBS0Mi3H1hDHKrlS5U0&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>Simply Wall St, 14 hours ago</sub>  
  Caterpillar faces uncertainty after work paused on Nscale's Monarch data center campus, which involved a large generator order that could reach into the...
- [Economic Week Ahead: PPI, Retail Sales and Global Rate Decisions in Focus](https://www.google.com/goto?url=CAESqwEBxCJF1_WEBPwXlpi3uCt2uKEyCy41VH8MEnpI8qs7Yt-gD5oRL6QglcfdpyFwWof5xPQjila2esMMi-26T5sgc2iqW9hJZjW_yElrydYwzMp2BaAT3VpwATr9tvyZhl7xkQZGrvkIveCBSOAsnQZIKjjvGOHOuIqx0RpemjKKcZNLq-hXz0ZWVDCBU2B7VuZeruy0d5_Vc9fGQP3pbWhaVs4FHmEa9epJL1I&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>Investing.com Nigeria, 7 hours ago</sub>  
  Market Analysis by Ed Yardeni covering: Nasdaq 100, S&P 500, Caterpillar Inc, Oracle Corporation. Read Ed Yardeni's Market Analysis on Investing.com NG.
- [SOLV Energy Hires Former Caterpillar Group CIO as CIO](https://www.google.com/goto?url=CAESqgEBxCJF1-DSmIZli0YYf11_it4Mh3Dphj60ZHaHCyjiANIoc33Q2SqCTfUJ395pyTL4qTDrBH7WEp_xoNDUFJxNM-N_LE1UNx-W3aFAwVsKo42NhM89oIw2UxWHyR0Rtc6HrGr2HZE9b-tcydGnjlgK21V4parlm4D9XpMLCeXXwYumB80TYJTJX6_jJOjrR4AUguGavIVEOLsbtxupNWtl6DECDbX8Fh4peQ&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>StockTitan, 2 hours ago</sub>  
  Charlotte “Chatty” Bialeschki will lead cybersecurity, enterprise technology and data infrastructure and work alongside CTO Eric Valleton.
- [S&P 500 Stock in Focus: Caterpillar (NYSE:CAT) Funds Georgia Workforce Training](https://www.google.com/goto?url=CAESswEBxCJF1z5RnbI5Rgkelmr6AweSeGLeihwFWG6Xlazm8PZ-pIhh76WDGew-_rJGc7dfPhkpdLvzZO3dgLaNrVcYQ4VZkzEUAhK0VhQEkWc559jYQOhdKek631qu44UW4vq4HUSyvh4nvkWAykZS5KcyzIs7VYvU0G1kjkpwy-pnvZlLx9hMRoiqdjsxTc4j-OXo6bNPKBj3GHXXeCQbss7sqQ-FzmFW_vOIUqyYnXPs0I2mxQ&gsessionid=fTuW9nU1vrET4keF0-e8zOgIwP6udxOD7uILWUgB8DWwcaaYEBRpQw)  
  <sub>Kalkine Media, 10 hours ago</sub>  
  Caterpillar commits fresh funding to train Georgia manufacturing workers as a record order backlog and surging data center power demand stretch its...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 536.92 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 558.55 (-3.9%), 50d 639.67 (-16.1%), 200d 789.47 (-32.0%); 50d below 200d
Momentum: RSI(14) 38.1 | MACD -23.002 vs signal -25.165 (histogram 2.163)
Returns: 1d +1.3% | 5d -4.7% | 1m -11.3% | 3m -31.5%
52-week range: 510.45 - 1,064.90 (now 4.8% of the way up)
Volatility: ATR(14) 23.73 (4.4% of price) | annualised 20d 55.0%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 245.69B
Valuation: trailing P/E 21.07 | forward P/E 16.70 | P/B 11.44 | PEG n/a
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
Price target: mean 798.22 (+48.7% vs last close), range 575.00 - 1,027.00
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

- [Why Is Elbit Systems Stock Soaring Monday? - Elbit Systems (NASDAQ:ESLT)](https://www.benzinga.com/trading-ideas/movers/26/12/64110063/elbit-systems-scores-500-million-defense-contract-from-israel)  
  <sub>Benzinga, 3 hours ago</sub>  
  Elbit Systems Ltd. (NASDAQ:ESLT) stock is trading higher Monday after the Israeli defense technology company secured an approximately $500 million contract...
- [Elbit Systems Scores $500 Million Defense Contract From Israel](https://www.tradingview.com/news/benzinga:d9be54f59094b:0-elbit-systems-scores-500-million-defense-contract-from-israel/)  
  <sub>TradingView, 3 hours ago</sub>  
  Elbit Systems Ltd. NASDAQ:ESLT stock is trading higher Monday after the Israeli defense technology company secured an approximately $500 million contract...
- [Elbit Systems Wins About $500M Israel Defense Contract](https://www.google.com/goto?url=CAESsQEBxCJF152WfS4RXkRQYcj1yHJtQeU_Rw_wX4gW1YAqW-s82kG3LR9EgixpXPbYcbvFrccTH3Nr63jGiHDqasJ2Iw9eeG7vPLziH5LeZjtqre6cXpbMyw0kl6T6HVeJjag0DV8BkVw1kPEx2adfa3av9R-fM8PHwITEKrnYg-TuzLwPLAelEJGmn5qzNvcjYV6zqH3f-IK8ZFYbINlkoIaPe59a5g_yh4dvRhJNPfd-5oQ&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>StockTitan, 8 hours ago</sub>  
  The Israel Ministry of Defense awarded the four-year contract for advanced defense systems. Elbit reported a $33.0 billion order backlog as of Sept.
- [Elbit : Awarded Approximately $500 Million Contract by the Israel MOD to Supply Advanced Defense System](https://www.google.com/goto?url=CAESrAIBxCJF13BUyEo_i05AiIJzH4jf_0HOk1XGraTaxhJrjNO-2VXMGAF7--fkGAvQTiE0Chrx2jzPyf9PdWfE6QMvZx6VFNjVmYVUFs1-N2L510DWoTdWA8ZfZhz241ccT1R79QPmQ2cA5-suTklA0XfjHkvnQSFG1KeWs-bpF5cWfSKFzesGFG0ogsy6gZNEYqUJHu7yKyg474uEnNNhAl59es60hBQKBQR4YYhp-Uhrg6BgKJiMkjSIJNXNL1kg79VJcxYN-HHURaltq6lzXVUPwYzt1IMKvrqNd2vjyOBg6AjGLH9W5he4Yk91E6HOHhf3olLJs5d046NP96dIhTXANKal7o5stl6iZAA2BIt3tw4OWlF8BtfTDnZwmjqzYGHyeqp4xxdtzmt4dVI&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>www.marketscreener.com, 8 hours ago</sub>  
  אלביט מערכות בעמ ELBIT SYSTEMS LTD Corporation no: 520043027 -December 14, 2026 at 01:51 am EST - MarketScreener.
- [Elbit Systems Awarded $500 Million Israeli Defense Contract](https://www.google.com/goto?url=CAESqgEBxCJF18T3aJTLp4sc2M_cNeSWkqMGQ7de2GUwNNw3qDfZ-ySPkWCwwi-eTydScq8NMMtzYuC8Cr4qtVOfMLdzw2aO5eHgSSMoXo7qysaxSyGl7_gwLh8a4jHLPpOHAGIAMttR840Bin6W3SZNsntUhuBg_je5_AJY5P3049w5QMtu4JWSuKyMOCenZeNyf1kkh1UX5Bg5h3CKdDNNqt7oTq6IE0vODwO3rg&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>marketscreener.com, 6 hours ago</sub>  
  Elbit Systems has been awarded an approximately $500 million contract by the Israel Ministry of Defense for the supply of defense offerings,...
- [Biggest stock movers Monday: ANT, RYTM, and more](https://www.google.com/goto?url=CAESjgEBxCJF1_-BDUnxxKhDRtKEMCvPdEYhyXYSRWFP3iY9Gl0YUJjtwPboWKi_bcNzq9XKGrs4EJFwvigQarGpeAqT6_EjNYmtaW7nQ6xk1CHLTUTDox9KrzBFUiWZjKWXJfCyDvuUq-Ilq6uxZofL5fPhWiv04mrOXwk1BiAvjiA91E1lPmVcXMSOQxRvZ3X-&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Monday stock movers: Elbit gains on a $500M defense contract, Rhythm rises on reported $10.5B+ AstraZeneca talks, and Vanda falls after an FDA setback.
- [Stock Market News for Dec 14, 2026](https://www.google.com/goto?url=CAESZgHEIkXXvFtQ9W1-BSi9tW0vHtXnhPtrhv01SKW1ChjOOxrSSFq4d4lMQNoXEXvMHOkFFhDWBafNO3kUc0AmupiGB2uAzKFWiTmm9KQkVucMLGQoIYhUxdE8nDm6CPA-aITATKLwjQ&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>StockTitan, 3 hours ago</sub>  
  Stock market news for December 14, 2026. Press releases, financial news, and business developments from public companies with AI sentiment analysis.
- [Elbit Systems stock wins $500 million Israel defense contract](https://www.google.com/goto?url=CAEStgEBxCJF1_RFJLF4In1vXqd25p_WwRKdFxfhqQsVT773Kcqq6TiQgKYrq_IkhtJLR0s_TwUU6Oql0MyAZgJOKmlmR1xtC_2KWNglh3CoJ4T6X-_d795AuQ_oi_bI7QqU-eQ1LR-ea6Y8FTRyjUvER-Ad31Ppz0C7wdSa_cOZcNDnU0Vd-ookcJjGYGuTwwKpXqAcknH75dSOj223-5wqApAl7bVSmf5FET7V68Ve946Nzdlxcx41yA&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>ad-hoc-news.de, 5 hours ago</sub>  
  Elbit Systems stock secured a defense award from Israel's Ministry of Defense. The work is scheduled across four years.
- [Elbit Systems (ESLT) Wins $500M Israel Defense Ministry Contract](https://www.google.com/goto?url=CAESnwEBxCJF155R-HKcZyYEa8wB5T7OKynDYY_eLlRAhr4tXdNnbFL-ru2Dx_QsEgVXw_yw7ZVBPPiKk6nM2hXxfGl-f8E_8UqvKZWuOy7X1WV3fyDEo2av5GjlqLMvVT_tCE7U5wvx0TCCwUVPDHU-aKTxIw0t8ZoVVrLsUDh39mB6PN2yQ77Yy1v3uRoSjd0lzAgdmRV6qT6YfEAmwqyoy9M&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>GuruFocus, 4 hours ago</sub>  
  Elbit Systems (ESLT) announced a contract worth approximately $500 million from Israel's Ministry of Defense. Our GF Valueâ„¢ model rates.
- [Elbit Systems (ESLT) Wins ~$500M Israel Defense Ministry Contract](https://www.google.com/goto?url=CAESnwEBxCJF10amLYAqzvhU_ImDxgAx8LS3qz_PH7LGOTmKzSjphOjupt8cENHkRe7NLgHRVIdZSt-iHkNNUN681KC3nHGYAT3J0Wy6-3wJW-dz21M_6pf3sfLwJk02oLfYKaGwruJXxkvU0f84h5jnvqFlMIRlGGvkoeJ2EZTb2fHgLXSIKzMdlyTkhYRl0wzyWBBJoxpXutR7U5DeFPTDaOI&gsessionid=VrGQj8C_nc1nz8gDUYUsdzpLRc2QzKS-qNHPTqIVisQURmCVPl4xrQ)  
  <sub>GuruFocus, 4 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) announced a deal worth roughly $500 million from the Israel Ministry of Defense (IMOD) to provide advanced defen.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 816.09 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 714.80 (+14.2%), 50d 720.39 (+13.3%), 200d 785.98 (+3.8%); 50d below 200d
Momentum: RSI(14) 69.1 | MACD 18.159 vs signal 5.207 (histogram 12.952)
Returns: 1d +3.1% | 5d +13.3% | 1m +12.9% | 3m +11.5%
52-week range: 513.27 - 1,014.33 (now 60.4% of the way up)
Volatility: ATR(14) 24.01 (2.9% of price) | annualised 20d 42.9%
Volume: 0.22x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 38.26B
Valuation: trailing P/E 56.01 | forward P/E 40.06 | P/B 8.37 | PEG n/a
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
Price target: mean 837.33 (+2.6% vs last close), range 739.00 - 935.00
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

- [A More Conservative Way to Buy Alphabet (GOOGL) Stock with a 7.7% Yield](https://www.cabotwealth.com/daily/tech-stocks/buy-alphabet-googl-stock-7-7-yield)  
  <sub>Cabot Wealth Network, 10 hours ago</sub>  
  Alphabet (GOOGL) stock is down more than 30% from its highs, but its preferred shares offer a more conservative (and higher-yielding) way to play a...
- [Cerebras Systems Inc (CBRS: NASDAQ) Stock Price & News](https://www.google.com/finance/quote/CBRS:NASDAQ)  
  <sub>Google, 2 hours ago</sub>  
  Get real-time stock quotes, news, financial details, and analytics for Cerebras Systems Inc (CBRS: NASDAQ) from Google Finance.
- [Alphabet: Priced As If The AI Build Will Pay Like Search (GOOGL)](https://www.google.com/goto?url=CAESnAEBxCJF1021plvoiTgURtiJ5fzGXMbrBSCL5DGwLXip2FbWeblUqf_HhZG4lU3GS4sf9pPNAm-cFux2v2Gmrnbb7_3B4338DsIlACLZxV6DOcEkD76hH4p-VuFHzaM6UUn1h_e0nv0AJVDwsHSE7WEPWUrAQuXsdKr2UQTGBZe0D_SabxRi05RxivI4DQMzrzsFSwFJSR1R03hmyBI&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  The bear case on Alphabet's AI spending: $924.4 billion in supplier commitments weigh on returns, with free cash flow expected to stay negative until 2029.
- [Google Reportedly Keeps Next-Gen AI Chips In-House — Cathie Wood Says AI Agents Put Google Search In Harm’s Way](https://www.google.com/goto?url=CAESnAEBxCJF184-a1qosOZaHPush9gtDfDwT3WF03YsOIoGyw7eHTtjxWsMyW-5Z1bZDGVGRO2It3vlA4YYlma8BDqwaZOEjOAdCT5fC-v-owhqX9l3taZWLo8iy2AmPWuYZq0NvLJFBCWww46XgicmS3c1srvcetqZf6N1tE6wjr0cmtIIWlbKewEHFV5VbF6HTW3OhSoPPJoWEQ8GUMI&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  Google plans to reserve its next-generation TPU V9 AI chips for internal use.
- [In 1998, Jeff Bezos Wrote A $250,000 Check To Two Stanford Students. Their Names Were Larry Page And Sergey Brin. By 2004, Bezos' Google Stock Was Worth $280 Million](https://www.google.com/goto?url=CAEShgIBxCJF1658Rlg0SgBrnlmXqdSdVdNvNxdi-YoOK6d-6xJ1tUYUdvDF4F6RJ4XP_9y-eP_FHsYsaL_Zzb0ZF-KSot1BMQ6_slOacKzn3Xvl9whHiyDeg0Dgs8ZkxyCNGMOay8zzs_LVmIXnypXf2DwMxzc9YGba_tnqbaGgjYyHwYPbcQKmYmD-X0vYensLTOm1QOeHlyomE0RbPOknddby4R2bYQAk8GUXvrkYYwWw8UrG1BRaEskFoDzc1gXK8xYa4YfYsyAPpOVCuLXL_ACUfbcpJe_zRhAKsxVi1vF_nBCckwN39HcT72rvTfLWCDgc8v1rf9RpqMk_ubT-RRZKIKhk_FKb&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>24/7 Wall St., 5 hours ago</sub>  
  Jeff Bezos' $250,000 bet turned 3.3 million shares into about $280 million by Google's 2004 IPO, years before public investors could buy GOOGL.
- [Google Stock Is a Magnificent 7 Laggard. Here’s Why JPMorgan Is Staying Bullish into 2027](https://www.google.com/goto?url=CAESsQEBxCJF1z3uXTstrdI8EZSxOU6qIcskckbilTq_a_gj7RTmtOoY-ibyxRRXjjABjaBMkzBdUwWELyHG7gsHif09g8IamtNQ0JC6pb_arELdCJlOuur6nEjuCngJDPhDX07Dg2K0WmknQFs7qaKfe9c3QrRu-0AhOg7RSxLpTaWQEcX2o1KIRharZJtf07x800ikKm71K7KGXLzy5cuTo8kdBOhogXvwS-3Q6gSQkUNzhOA&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>TipRanks, 5 hours ago</sub>  
  Shares of Google's parent, Alphabet ($GOOGL), are down about 14% since the start of the year. That makes the search-and-cloud services giant the third-worst...
- [GOOGL261211P00292500 Interactive Stock Chart | GOOGL Dec 2026 292.500 put Stock](https://www.google.com/goto?url=CAEScAHEIkXXR1Qjg6LWaHcHS9tqyUT0wyzfCJQcJMaihNwxInbMUL1H6RbEbyuZB4UXJbJZ-QyxKagmKcrsytkYZ8HXhfEqlC0g4s20geR1MbMXvmykyirzj6rkKKOTj4yy07_TWQjseifaQYtrNcr3Kx4&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [DBS Group Holdings Ltd (D05: SGX) Stock price and news – Google Finance](https://www.google.com/finance/quote/D05:SGX?hl=en-SG)  
  <sub>Google, 5 hours ago</sub>  
  Get real-time stock quotes, news, financial details, and analytics for DBS Group Holdings Ltd (D05: SGX) from Google Finance.
- [2 Exceptional Growth Stocks to Buy in December and Hold for 20 Years](https://www.google.com/goto?url=CAES1wEBxCJF1zIedoqe_I5fpdpzfDNhBxXtz8GDkL-Ab6kET_Fj3mh1imbx2t1Zb2fcdJ6Dl9eLhaP6ymVt182YbY5-CVW_UGcihbvEkADO81YRbo-98OHuJeH_Z2aEglcYSFyrgmwleiEXxvwuhzn9dyUQ4HS1ss_bnv-38GPm4vqeftb5ix--izDqw0SB7OH3CkKL-9eB2WYnxoilxAgNUmmAjk90jc3mj612wg01rIWt-KFCyRfDPvYzmPU-ya8JZ5ZiL9kP4wQEdXu3N95lNaZKsFdYMe6j6g&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>The Globe and Mail, 3 hours ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [Tesla Stock Is Below $350 as Elon Musk Makes a Big New Robotaxi Claim About AI4 Cars](https://www.google.com/goto?url=CAESuwEBxCJF1z4wHEyHMAQWFv98b31CKyw6Cf6c30Ihe8o_mzJwKKATMMQ2q5BU4Khk-cr_KVU_i7KQKVCmfmSVPcG-gnZchD0zH59KPlFpdGfIe2TAd9oResNWA1O6thJplXPfvMxlN2tvi8IPYdaBdZXbYDBpm01GsoO8jXRHcnaXEtyML1mbwjnaviGcSX2Pg-GEf9B-yDkx9E1mYLBND3_I0YQS9cYubOb5Ilgptdiqva37c3QxdsP4aSoC&gsessionid=payDPT1NmFgwQS8vW5KVhup2PPxOOdEXveqSSJ8tXJ6Q0gmgArdSGg)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  Tesla (TSLA) slid 15% in five sessions to $349 as Elon Musk claimed every AI4 car can be a Robotaxi. Capable hardware still needs software validation,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 274.17 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 281.36 (-2.6%), 50d 303.68 (-9.7%), 200d 334.84 (-18.1%); 50d below 200d
Momentum: RSI(14) 41.2 | MACD -6.386 vs signal -6.383 (histogram -0.003)
Returns: 1d +2.0% | 5d -4.7% | 1m -8.2% | 3m -20.5%
52-week range: 265.29 - 402.62 (now 6.5% of the way up)
Volatility: ATR(14) 10.03 (3.7% of price) | annualised 20d 47.9%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.37T
Valuation: trailing P/E 14.32 | forward P/E 17.79 | P/B 5.11 | PEG n/a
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
Price target: mean 392.16 (+43.0% vs last close), range 300.00 - 500.00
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

- [Earnings Calendar for:](https://finance.yahoo.com/calendar/earnings?from=2026-12-30&to=2027-01-28&day=2027-01-16)  
  <sub>Yahoo Finance, 11 hours ago</sub>  
  Find earnings, economic, stock splits and IPO calendars to track upcoming financial events from Yahoo Finance.
- [HDBank is seeking shareholder approval to increase its charter capital to nearly VND 74,837 billion.](https://www.vietnam.vn/en/hdbank-xin-y-kien-co-dong-tang-von-dieu-le-len-gan-74-837-ty-dong)  
  <sub>Vietnam.vn, 5 hours ago</sub>  
  HDBank is presenting to shareholders a plan to increase capital by up to VND 9,768 billion through bond conversion and private placement, with the expected...
- [HDB Dec 2026 25.000 put (HDB261218P00025000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXjoETDdNJDSN2J8FvUPOmQd7--TycmhbwYIxru0EBtXEqpytqZQxGV9iyIE3s9tLuwVJJCk7DIo9oHcE_X6RAMEiIPgF0vHQwZ6Lvn8UTjLE8Hi6ecq8KEi77YZ2840pELSWOpsHZ_5TT37mdVR5zMnHxEg&gsessionid=-HZCfzX2duRdAaUp4ht-Sa5imFj8twnt4Aj8WI1QjObpo803ePUAuQ)  
  <sub>Yahoo Finance Australia, 21 hours ago</sub>  
  Interactive chart for HDB Dec 2026 25.000 put (HDB261218P00025000) – analyse all of the data with a huge range of indicators.
- [Stock market session on December 14th: Blue-chips lose momentum, VN-Index struggles to maintain positive gains.](https://www.google.com/goto?url=CAESngEBxCJF11Cj7g_GiDDppiJWperOAcRarXHIP67Xls9SCGMyGlMadTidT1aoD0lbBOFP1N1wFgqM2QX_h0yPT8jFqDHyWcrSlu1-PtGnjqQt1vngV9-uV3N0OpgMTgGC5_J0BxWjwiDh2_AM7a54WbucKsjXPkVYawc9ybYX0VHscHZ3IlxDneAWONECml0BlPBN22oYKQJvsOTCTkDEag&gsessionid=-HZCfzX2duRdAaUp4ht-Sa5imFj8twnt4Aj8WI1QjObpo803ePUAuQ)  
  <sub>Vietnam.vn, 3 hours ago</sub>  
  Cash flow showed no signs of improvement, and demand was not strong enough to sustain the upward momentum, causing the index to lose most of its gains and...
- [HDFC Bank stock starts leadership review under CEO Anup Bagchi](https://www.google.com/goto?url=CAESuQEBxCJF1-15Sku-mbSn7oiGhYclqEsohGz9B7WZjI1vXLttEACWY4p96vEO0lWLUiTc0YFYAsSbGFeXe5zxxn4qTyuk-BGwwTGE8FsiWA7VoNRvKz-CSp9_P_WhH122rXreC-4p3W81vOG4HWun1mwXoR4bqLxQuP4zPy3dYZEKrUsKj5VfbBbvat2OXAh6UX8zagFXLhYt9jRIm38W9PdBLn9t0Ll4dAg2GROAKsi1cJQ6voIceF2lsw&gsessionid=-HZCfzX2duRdAaUp4ht-Sa5imFj8twnt4Aj8WI1QjObpo803ePUAuQ)  
  <sub>ad-hoc-news.de, 6 hours ago</sub>  
  HDFC Bank stock is entering a management reset under Anup Bagchi. The review covers senior leaders, branches, deposits and work culture.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.72 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 27.83 (+3.2%), 50d 25.08 (+14.5%), 200d 24.91 (+15.3%); 50d above 200d
Momentum: RSI(14) 65.8 | MACD 0.975 vs signal 1.096 (histogram -0.121)
Returns: 1d +0.4% | 5d +0.8% | 1m +11.7% | 3m +27.2%
52-week range: 21.36 - 36.54 (now 48.5% of the way up)
Volatility: ATR(14) 0.65 (2.3% of price) | annualised 20d 27.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 147.74B
Valuation: trailing P/E 18.53 | forward P/E 19.97 | P/B 11.43 | PEG n/a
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
Price target: mean 31.80 (+10.7% vs last close), range 26.20 - 36.00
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

- [Fed's Capital Relief: 5 Bank Stocks Worth Watching for 2027](https://finance.yahoo.com/markets/stocks/articles/feds-capital-relief-5-bank-123700152.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  The Fed's capital relief is likely to benefit Goldman, JPMorgan, Citigroup, PNC and Regions, but which banks stand to gain most when rules take effect in...
- [A divided world checks into Doral for the G20 summit](https://seekingalpha.com/news/4681990-a-divided-world-checks-into-doral-for-the-g20-summit)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The G20 summit in Miami draws delegations representing 85% of the global economy, but trade and geopolitical rifts may prevent a joint communiqué.
- [ETFs Are Net Sellers of JPMorgan Chase (JPM) on Thursday](https://www.google.com/goto?url=CAESmAEBxCJF1xWiCa4j5KVuUPu21sNQ1MZNC8pYyqH99b_1jP4RJTVulLlAZXzI-BE_bq74BMPGoiZPlYcPhEsnuBkZw9GjZLiQIVplyuFl2I2XyX1rSQQA4Ocdddy3elmpUfryZW8MC_eE9k1ixXBg4u49qkkuasyIiE69drALBbHRregKDIRXxgDo2mhqUYFtTh4Zlom8RfSjHQ&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETF flows have been net negative for JPMorgan Chase (JPM) for four straight days, and the streak continued on Thursday with $168.5 million in net selling…
- [JPMorgan Garners $21.8B in Germany Deposits: Will Growth Continue?](https://www.google.com/goto?url=CAESogEBxCJF1x3PEXsbSYCjo9LALEQwz1UasXOFqz2AMbDKxfX5DFzSYz7wgQInySP76uEhtTKVwf5IVFLG6xRM-M1TmTd1tQXW8tFbJblCLQAxUyaQ5sbzySXrR4kf3UF5xK0ZqHWdU28XHp-XntNakDTIFE3b92zSEYB1WXOs7DdmpROygpKQ8Hq6YFf3UE4IIOs0MfPH4BnlDtAlhxT111BQDbA&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>Zacks Investment Research, 40 minutes ago</sub>  
  JPM has attracted 400000 customers and $21.8 billion in Germany deposits since launching Chase in May 2026. Can it sustain this growth?
- [Arista Networks, Coherent added to JP Morgan's Analyst Focus List](https://www.google.com/goto?url=CAESugEBxCJF1wTyT-MVW1CQGA9B7JRQEPRZirlRiSCEvdhwghFKqKc9_Nv7UOwyYoUTbyDnzPsUqXn7KMjSy6Ht4apcC-pjZXMRTAOM2rpVgZMmRGg_lGkNbojoQD9LIqw2GY8s1pzHBwihElc1BRzgAYmeT7IukxGByeyPBI47VS_gC1dMSdZC64EeEVmIkB4s6_bkl398lRHxPwXEGsx7Fj_Yay_fW3s5Mq85wqqU2h9Tm6dt-AR-3kWeyoo&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>TradingView, 53 minutes ago</sub>  
  Arista Networks NYSE:ANET and Coherent NYSE:COHR were added to J.P. Morgan's Analyst Focus List on Monday, as the investment firm sees some opportunities in...
- [JPMorgan Chase (JPM) Adds Paul Ryan To Board And Risk Committee](https://www.google.com/goto?url=CAESugEBxCJF15DgYp7e5IDNVqtmuovHvB1DORJDRIxifqD8vmB_LLXxfjARrgGI0_p3zcdwDW6mkxwN_0o8_CtzdMqWVvuD3CBzPSCf3xtIyQkNqTb1qfxUYF3wKr2qBo6eeVLlBb8R0Jx22c8Kg1qsWINdgDjgUPuCKetfW-viKwzV-Xvf8e9nhrd4-kZWwfyOsEE8efyWNTjHXDzLgAaUDhff-rYnMLTvxNLqarxKDmpWAvhhKGsdIfdZWNE&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>Simply Wall St, 9 hours ago</sub>  
  JPMorgan Chase (NYSE:JPM) has appointed former U.S. House Speaker Paul Ryan to its board of directors. Ryan will serve on the bank's Risk Committee,...
- [JPMorgan Is Down More Than 10% From Its August High, but $1,000 From Five Years Ago Is Worth More Than $2,000](https://www.google.com/goto?url=CAES9wEBxCJF18SAl1fRP7D1v5wokND-MMzYfrwN90EdlkvCOp6-J1VH25cPSuOcPv8Iow_wADEV3Wf7qP0gaL4qURqsofotwAC0HaZwfmpp3I6ChQabR_15ZM1hSA5HmCN-n7Ka5HoTJMbNsu8kmG-1RSwt1I1nNrT0rMvZ59GdNcsMqnCLA_w6UyYOtZBYO96qz4yam35ub34P-xEccFQhpRGqC_07ldVzmqM0LxMYUVSrSvID-soxLUf-Op4ilZj04eaCI8pk9yE5HEedF5R4bwJoOdElQ-Xh8d531qe9Hn8A5tfsa-qgq58ilK3N4oYyEMMUSsclzmI_&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>The Globe and Mail, 17 hours ago</sub>  
  Detailed price information for JP Morgan Chase & Company (JPM-N) from The Globe and Mail including charting and trades.
- [JPM: Central Economic Work Conference Largely Meets Expectations, Recommends Overweight High-Quality High-Dividend Chinese Banks](https://www.google.com/goto?url=CAESigEBxCJF18BlX_L5SmDLzNHK8BIueYTZ2SakkRBt6MD0eYFM3q7Yd6JLoXOYBZK4if3-x1Cey9_8WfZ6-8Hpti9RcFxmKlx1vMQQbRQhl5JpTltQrYsIFXUC46cl9RAMfFBRwy4NXuFT4ixddegRkZ9UK9zzsKVekTrZHMpfl_BLu8l5H2AcCSQa_5w&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>AAstocks, 10 hours ago</sub>  
  JPMorgan said in a research report that the statement from the recently held Central Economic Work Conference largely met expectations, recommending i...
- [Top 3 Dividend Stocks To Watch In December 2026](https://www.google.com/goto?url=CAESlwEBxCJF1_tlDAM6BsdW0wG_-lhLX1qWJiy8gprSJEnis0mjIGL7WYZM9J0r_ceI2JNDrz_OiW_S9xq9okYrH-jeHVb7ce_3uRiG6TU9yFS76bg2r6htAW3sg97-Mt8V11hxvR3QE9rCdUzCsg48Mjb5sBBTRR4J6tpX4PMIydA-Tc_jym9x0G_85XD6i94Ixdo0PoI66_so&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  Central banks in Europe, Japan and the UK are preparing more interest rate hikes, which keeps pressure on growth stocks and makes reliable cash payouts look...
- [JPM DCF Analysis: Intrinsic Value $494 vs Price $303](https://www.google.com/goto?url=CAESkwEBxCJF1xAE_1GM1JWNMBXbSocIqkUzPfVwniiA_Ynpfnl8f1VOzh-Klb0alb2BUFLJqJe0k4ZR_jjIHYW6pQbbX5mfNPdFFnzNgWwhf-8SDp_CvOfmJmfAvk9rcAFcCkSx1dhC8NcJGnOHkl-rhy7yMhytB7ls7A99CItY9nSryuE2vvo4-b69_P3DAJ6Tvmg8H7U&gsessionid=sHnph0HKyXymwyEbO-JZsP0iPiPdLYOPa81iAg1nKjok5uS5a1oAjw)  
  <sub>GuruFocus, 2 hours ago</sub>  
  JPMorgan Chase & Co (JPM) trades at $302.90 after a difficult stretch: the stock is down 4.7% over the past week, 11.8% over the past mont.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 301.34 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 317.66 (-5.1%), 50d 329.36 (-8.5%), 200d 325.75 (-7.5%); 50d above 200d
Momentum: RSI(14) 29.1 | MACD -7.637 vs signal -6.020 (histogram -1.617)
Returns: 1d -0.5% | 5d -4.3% | 1m -12.1% | 3m -14.5%
52-week range: 282.84 - 365.18 (now 22.5% of the way up)
Volatility: ATR(14) 7.26 (2.4% of price) | annualised 20d 22.5%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 800.24B
Valuation: trailing P/E 12.64 | forward P/E 11.74 | P/B 2.28 | PEG n/a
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
Price target: mean 372.92 (+23.8% vs last close), range 312.00 - 425.00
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

- [Eli Lilly (LLY) Stock May Be 21% Undervalued Following Obesity Trial Results](https://finance.yahoo.com/markets/stocks/articles/eli-lilly-lly-stock-may-130906593.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Eli Lilly has delivered exceptional returns over the past few years, and fresh data on its obesity and diabetes pipeline keeps expectations high.
- [Is Eli Lilly Stock’s Winning Streak Skill Or Luck?](https://www.trefis.com/stock/lly/articles/634556/is-eli-lilly-stock-s-winning-streak-skill-or-luck/2026-12-14)  
  <sub>Trefis, 7 hours ago</sub>  
  Eli Lilly, the maker of the diabetes and weight-loss drugs Mounjaro and Zepbound, has beaten the S&P 500 in each of the last five years.
- [Eli Lilly vs. Novo Nordisk: Which Obesity Stock Has the Edge in 2027?](https://www.google.com/goto?url=CAEStQEBxCJF1x_0CDQj8q2qxVJHvKzwImawnA8F5dkjH-TM0n77X7obGNrv-pmRFN36fCCYA_-yZ4fcXsEUKQoMVN9oNXqDUl8I84W7IcYqLiX0IV0QQ9Bm_uYKnr9traY00mlN6O0BysrhidkDFSrurwoUMPUSdz68Wglg5eXCAAV40z7aTmxVPUeoXrguEx2zweCBi8co8sOZVAOBNFEtuBZD6kDwwceDIfFZeJETMsIsLZppA5dR&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>TradingView, 3 hours ago</sub>  
  Novo Nordisk NVO and Eli Lilly LLY lead the diabetes and obesity market, driven by their blockbuster GLP-1 therapies. Lilly's Zepbound and Novo Nordisk's...
- [Viking Therapeutics Looks Pricey Without An AbbVie Buyout (NASDAQ:VKTX)](https://www.google.com/goto?url=CAESoAEBxCJF14IHXighdbx6Zy7WpwLR5aNdhoiJuvgN3EB4Sjfy9lHSwP_9z3h1ro55DU4hD9f92UM_koGNQORHWY7zJgIPA8zM_hdp02jMWPamMU2rf5RlV9z_veJkk5q-fqsviLmxj0Hb4uRgOVl3fmAjb5w2R7_otoqKLZmMw_mIoZUNtorr9BpVoZP_tGHjOgmHY-RPWp3PsB_HweCMk1GR&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Viking Therapeutics' valuation without an AbbVie buyout is weighed against VK2735 monthly maintenance results from 11 patients over 12 weeks.
- [Healthcare Stocks Are Crushing the Market in 2026. History Says December Could Bring More Gains](https://www.google.com/goto?url=CAES8AEBxCJF14sA1WfjROtlIjNstUqbKApdOU3ygRL7C9J_4lm5isphgsRVqhMYMNzxgTkO-4adzXiV0lX4fYkJ_a7Dhtk2KDTVc49uISeThO53yIFpkakchsIuiX2RJPl3s3vBO_MhPny8410SF8Hq9VQ-7Orzsxu9c3K37Y9st_0e6ftKJEgsfUofeCMk2VG2H7SHaUkDIY_TpfanuRw_v2IrJQKVW1qqE01DuCVoeSzBIegMvyfMTsqitkK4qICyVtOOwFc1y9-iyxGBsTFUwQ6-Jf7Do_EsoXlTvTK4VYDQCYOK8IpAmje8IFUjNUncuIw&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Detailed price information for Eli Lilly and Company (LLY-N) from The Globe and Mail including charting and trades.
- [LLY Jan 2029 620.000 put (LLY290119P00620000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXkVmlxyXahYBOrDvs74FIDzOGhHuB4kNlkg47d9rgsGSucucOhcfXaovwv7QCpgn32rrnW3Q1VKKPfOgzEezTT3hq5V7EzJ7la8CVHgvOGClG4ccY258-Ob0yQwMYl0t8EXDDBH1E9AgatlZ9&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest LLY Jan 2029 620.000 put (LLY290119P00620000) stock quote, history, news and other vital information to help you with your stock trading and...
- [One Under-the-Radar Micro-Cap Could Emerge as an Unexpected Winner of the Longevity Boom (NASDAQ: LFWD)](https://www.google.com/goto?url=CAESuAEBxCJF1x6M8RIJixBHvhIWdXOqCH_SgR_ye71Z8jMhhm7oYJ-YluM6Gn2HaYH2TInmdYOWWO1LPJ6LS8t61e9KP_t6lKJ4aTha4wxxFLbfztEpS5EWGi5ag34LnA0BMe4lJYvru1Hqd-nhwvoT8-PzI47VHo3WCC4DJwhIDiMLPXc_QM_NNAkv8iETrxNQ5eqm8JqZ44qaK4uVHdeStIt4rZMqz5HEG4dwtRD3ag9c6rlhr-hwEZWw&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>Benzinga, 1 hour ago</sub>  
  WSW, NY, December 14th, 2026, FinanceWireGLP-1 weight-loss drugs turned Eli Lilly (NYSE:LLY) into the first $1 trillion drugmaker in November 2025.
- [S&P 500 Stock in Focus: Eli Lilly (NYSE:LLY) Extends Foundayo Pill Into Diabetes Care](https://www.google.com/goto?url=CAESuQEBxCJF1_URl6XFdUDaMfk5zm5WNxmTL3zABqO11q1ZolzghosGWYpBeAbmM4jMY9-PgFeIm1OH7DrVHVSAEz3pkd3Z7VrEuQHYiAOrNtmvSsLcFUVsAjWkvdUxh0dh3OJm552CgHswGFNTfVey6EJV-6nMjRolR4lQlnOc37RGIFxsXEaH0o0qQe2-5GpO3yvO5aKklK3rzWMW6I7o25vDJyyIFUto6D0-JDF8haehHq5j9pUNhhRruA&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>Kalkine Media, 10 hours ago</sub>  
  The ACHIEVE program included a head-to-head win over oral semaglutide and a cardiovascular safety study versus insulin glargine.
- [Defensive stock rally hinges on earnings outlook and AI sentiment: Goldman Sachs (NVDA)](https://www.google.com/goto?url=CAESsAEBxCJF14nE3jMqf9-JVwDBEJXytefRBvy61bo6Z1hhImhrbbQABgPMpd9jiRov47_QXEr3ZDLcymhDug00IB2IyikXSWA5zuSyu2jHtH3ZZ1DWJ7chEEQMTN5GUZYw2TTDVygWncjUuXOQILFPGyOyqL3Dc1g2cRc_6uV7zNznEOjWJ61de0eqZ3yTrm5X1KVo4HKFcrnrnTq5wKdFaP_GxGna3BMEqh9mxL2-rPl1WA&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Goldman Sachs says earnings revisions pose a bigger risk to defensive stocks than valuations; consumer staples trade at 23x projected earnings.
- [LLY Jan 2027 1210.000 call (LLY270108C01210000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXjtPluzrMHQYnCyUlQJLyClFKuxIHXI8BzxK7KEnUvrF-AjR8TEcejfVLKeZSn0YVZzsXZTshv_uw3M-u1iRBSNF3--o6jtxdQF697UWdSEE73RD6tM02sHoEDZPAmiiC7MmH7LjfyIrlr0HCkRRwQhyx&gsessionid=ge8LrxhQ04ctxFSS9g5ZnPMENlZfh9wLxF5TYllmpBnXjF9f7bd-Xw)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Interactive Chart for LLY Jan 2027 1210.000 call (LLY270108C01210000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,363.27 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 1,392.51 (-2.1%), 50d 1,337.60 (+1.9%), 200d 1,144.94 (+19.1%); 50d above 200d
Momentum: RSI(14) 46.6 | MACD 9.974 vs signal 18.622 (histogram -8.648)
Returns: 1d -0.8% | 5d -4.6% | 1m -4.5% | 3m +20.0%
52-week range: 851.21 - 1,443.50 (now 86.5% of the way up)
Volatility: ATR(14) 37.44 (2.7% of price) | annualised 20d 25.4%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.21T
Valuation: trailing P/E 44.25 | forward P/E 26.76 | P/B 30.17 | PEG n/a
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
Price target: mean 1,509.59 (+10.7% vs last close), range 940.00 - 1,750.00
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

- [MELI Jan 2027 1540.000 put (MELI270108P01540000) interactive stock chart](https://uk.finance.yahoo.com/quote/MELI270108P01540000/chart/)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for MELI Jan 2027 1540.000 put (MELI270108P01540000) – analyse all of the data with a huge range of indicators.
- [2 Exceptional Growth Stocks to Buy in December and Hold for 20 Years](https://www.aol.com/articles/2-exceptional-growth-stocks-buy-120102000.html)  
  <sub>AOL.com, 3 hours ago</sub>  
  Alphabet can profit as artificial intelligence (AI) changes how people search and get things done. MercadoLibre's buyers shop far less often than shoppers...
- [MercadoLibre, Inc. (NASDAQ:MELI) Stock Has Average Price Target of $2,160.59](https://www.google.com/goto?url=CAESwQEBxCJF1wW6O-nMNu56MysK_ajJoxd4p9ntKA2LWyl5zaHxWz5XGByYXrXyRJMTV9F4LkaS6Dvvjwv-vIhglD5q1Pb3ZPDv8npCmg461mpq4bpsNv45433oqfC4j6Ab4gGR8phB54CZhhgijGUrh8gRwV6LBiIFXX-fgjx71o0C0A_L32Cr4hCt6syeWy4maOoUX38Ivl303ru5jTSwTGMaEYZ85B6P6ibn_0g9UcIlQLjKL9c4hbwPCnyNXi4wc6xA&gsessionid=tuOtaHWgyevXRgAHE44t0_44v9cq3HbCVcVEJMWnYCsI3JG-wYmLMg)  
  <sub>MarketBeat, 7 hours ago</sub>  
  MercadoLibre, Inc. (NASDAQ:MELI - Get Free Report) has been given a consensus rating of "Moderate Buy" by the seventeen brokerages that are presently...
- [MELI Dec 2026 1860.000 put (MELI261218P01860000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX0lH0rIlV5AQBQGNeXdrqIF7nNdHcc8KiAXNMJnS5dTrmr7DMt9TOLhRDRXvsgKv1JiSW7kPFgDJBya-bBtqllAInMx0xxZ0pS7gQhtSvQNZPdkLN_Bhjeso4QByvddSq-LaK35iv5ppGDtN3hrgJ_L3qYQ&gsessionid=tuOtaHWgyevXRgAHE44t0_44v9cq3HbCVcVEJMWnYCsI3JG-wYmLMg)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1860.000 put (MELI261218P01860000) – analyse all of the data with a huge range of indicators.
- [MELI Jan 2027 1800.000 call (MELI270108C01800000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX20-NHBPzDBSvGWM0iql2YtKj3_aKtaE02KroCyqpBD97n0V-KKQPFuB7-EWTS3yBSk7LIDm1H7rtUCLVtxb5Y5bhDlM6zWv9XlvuBGMpwR0MNHjmmMxk6-uavdsnoqo0d5pngUMGZFuKSDI_mg&gsessionid=tuOtaHWgyevXRgAHE44t0_44v9cq3HbCVcVEJMWnYCsI3JG-wYmLMg)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  Find the latest MELI Jan 2027 1800.000 call (MELI270108C01800000) stock quote, history, news and other vital information to help you with your stock trading...
- [MercadoLibre stock: Matías Spagui confirmed as Chile country lead](https://www.google.com/goto?url=CAESugEBxCJF19EgEeVKBTTua7-u_-qRLzFduRV1KIJTPgBIn58kyFUpCjUEF4CaVSfbiLVPaiYK1lLiBzkpkH7Z60vT_Rib4_Wr6a1olDA8-tZNytoiIv6gnvphtRcUQxRzxyHHHl2Dd85j_8Jntv-mXzDNghMA3GNSqVULqBuxRPchiaYfxeoULknv5Keta3G2AYwD87HQ_MBX0d1EIC47jmDby9Y_9g1EjpTGtQ-FrAqaIrrRRTGisP7-0mI&gsessionid=tuOtaHWgyevXRgAHE44t0_44v9cq3HbCVcVEJMWnYCsI3JG-wYmLMg)  
  <sub>ad-hoc-news.de, 2 hours ago</sub>  
  MercadoLibre stock gets new Chile leadership as Matías Spagui takes a regional Mercado Pago mandate. Marketplace operations remain separate.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,434.56 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 1,461.02 (-1.8%), 50d 1,619.87 (-11.4%), 200d 1,731.98 (-17.2%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -38.981 vs signal -44.557 (histogram 5.576)
Returns: 1d -1.5% | 5d -2.2% | 1m -2.7% | 3m -21.6%
52-week range: 1,355.00 - 2,295.00 (now 8.5% of the way up)
Volatility: ATR(14) 55.37 (3.9% of price) | annualised 20d 38.0%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 72.78B
Valuation: trailing P/E 38.19 | forward P/E 27.10 | P/B 8.88 | PEG n/a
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
Price target: mean 2,129.68 (+48.5% vs last close), range 1,600.00 - 2,700.00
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

- [Is Microsoft Stock At $440 Worth The AI Wait?](https://www.trefis.com/stock/msft/articles/634564/is-microsoft-stock-at-440-worth-the-ai-wait/2026-12-14)  
  <sub>Trefis, 7 hours ago</sub>  
  If you own Microsoft or are thinking about buying it, the stock's fall comes back to the question every company spending on artificial intelligence now...
- [Microsoft: 18x Earnings Is Absurd (NASDAQ:MSFT)](https://seekingalpha.com/article/4977595-microsoft-18x-earnings-is-absurd)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Bull case for Microsoft Corporation: the OpenAI-driven selloff leaves shares at 22x expected fiscal 2027 earnings, while Anthropic's Azure minimum is $47.2...
- [MSFT Stock Price: Microsoft Azure Outage Disrupts Global Cloud Services As Recovery Efforts Continue](https://www.google.com/goto?url=CAESzQEBxCJF1-vPQr5rj_G8winmq6u0dNfqbYI_DmW1l0G1ex7RjJ5tJkn3acZQtli8rBZmDQNQBjlMJ36jTJ7-VnGdSm1zuBCZib5LuAd0w_6yJBgR9dwAD4Vd3RNnAC4Ax3lE2CgP9MM6ouIfPrDakpcaunTASIlOODTKiQCag7xZgiHxC2dKgGhXnbjqkk3gpMyo1xuzWIgJCI1xLPQOB12SpVMYT4cWFwvvqW3vFas_len1TePSdchToX9wb_hd4FbfF2IiT99qu90jdIJ7&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>Kotak Neo, 8 hours ago</sub>  
  Microsoft Azure faces a global service disruption after server-management software failures affect storage infrastructure, with recovery efforts continuing...
- [Steve Ballmer Borrowed to Buy $46 Million of Microsoft Stock at 33 After a 27% Fall in 1989. Those Shares Would Be Worth About $60 Billion Today, and Microsoft Just Fell 21% From Its Record](https://www.google.com/goto?url=CAESmQEBxCJF1yYxyIzDwGYO4-TyCY6Cm5mWwJEsoS_fQFWQjlORTcdWqKy-U4NZVO64sZnac78Y97FRitfYlA_fzoUpmpQxrNeXzj6PEKpUiOLS7mEfSsI2EYLcxtys5dOFfbutL3W5DqfA_sqheK0v9cY_PF4TB0Hnt4P_SRDpHtLOLJXU7iB7DcHHpeviwihyXd7muslazP1seU4&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  Steve Ballmer bought 945000 Microsoft shares on margin in 1989, when he was 33 and the stock had lost 27% in a month. They would be worth about $60 billion...
- [“We Are Currently in a Bubble,” Says Former SEC Chair Gary Gensler. Microsoft’s Stock Is More at Risk Than Its Business](https://www.google.com/goto?url=CAES1QEBxCJF18uTngU8aZHl5AGcZ7wZkF18RmrM6d2IxIrcfudyjZ8yJBDRothS5lXvSV3d5xQgj6iPDZPo75RK3e4m34hd565fLIZffm8hCFQ5rg8jgpN09NhTUUkt9U3pa9xEfFI52j2Sy9jDWtWtBEs5u_J7OT1oVhJ0tNl-DsdXi508pAQlAZDKD5TyyPNUqkyBctIh6tNCno3mdBE1kMv9TOBeAwmPWMUNkqY0notlr0VvE7SDWsMfUMjiaUk9J-99Rveou3efOPe35qPgmsd167guXLw&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>TIKR.com, 19 hours ago</sub>  
  Former SEC Chair Gary Gensler says the market is in an AI bubble, and that Microsoft, Alphabet and Meta may hold up as businesses even if their stocks don't...
- [NVDA, MSFT, ORCL: Fed’s Kashkari Dismisses “AI Bubble” Fears. Which AI Stock Has the Most Upside?](https://www.google.com/goto?url=CAESsgEBxCJF15qNu74RmdGEBvED7E6Ur54NoTUDM8XwKQ4YuYyhp57eWkFLGKsC3zXrqOEdUhA7qOjQc-g_2ZNdz3AwDK4TWT04SuC02MVNZp9mDDkUttr80AuY15oTYOrPSR9GkktDcoPRoL_1tckQh6Hro8luoikoOXtQ3jrMFzoFvay2QBx6EJt-JycwAVhHQaMQvyrhQojyqp3vSE_viutEu3Se4a5dfias4HPtEt00HOUF&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>TipRanks, 8 hours ago</sub>  
  Major AI stocks, including Microsoft ($MSFT), Nvidia ($NVDA), and Oracle ($ORCL), have seen sharp pullbacks in recent weeks as AI bubble fears weighed on...
- [Microsoft Paid $150M for Apple Stock; in MSFT, $3.68B Now](https://www.google.com/goto?url=CAESjAEBxCJF17OpEt2m0oKWnTEMycrgFohONgWnLphCQ2aHP0pd7I0rXMz_l3T9jC8TbzQY1dIBQ-mSDbwzpzpdrC2BiNrtvpqltfhDBMAhLK2Lw5Kq3lXsrv7G3bnN__wu1vIrIx9VTOp8S3iDIo3iupuIar_8LvpxzcgNd3wXgQOP40jvrKo0tkUNGXc_uA&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>FourWeekMBA, 17 hours ago</sub>
- [Microsoft Fixes Azure Outage That Disrupted Instagram, WhatsApp And Flights In India](https://www.google.com/goto?url=CAESngEBxCJF1-TzF9VGbmIC75G18LJgx__iYWecGOnLHEaUlDuRLdKcInd3aRTY9i81AydhGhVLCbI7Wz6u_COxDBXWwzDQro1gpZVHXM_whSzjCDkhT-HJofU_nu8jEKnqKBfENaxyVejo7y6_kmostQ4jwGWjCOF3jtEl_b23ixqofgvnZP3XHCPuV-9d59xI0DyeauRnrhEKx98vHN8tTg&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Microsoft Corp. (MSFT) has resolved an issue with its Azure cloud computing platform that affected several Meta Platforms services, including Instagram and...
- [Microsoft’s Brad Smith urges Congress to accelerate AI regulation amid threats (MSFT)](https://www.google.com/goto?url=CAESrwEBxCJF19BOOHSXXD4O9x-6fYVgEpj3aBTr4ELkbBoaluup0NfSq1uESq5IQz5BqE2h6yMG7CdfbrvE_Q6wXLGh5aAKnSWTVFT_2QFobj9dj36jcbiOAeCME8yHDuF-9jf1bSSsvqfR8zVgFl3vo9g8_vJmBdrS_AI0uMnNhy3KA0LdLPRN0LYt_35YHZog3OjXPN_rxdfogiZRaXju0ettK0i0M1wLwRSFvZ3g-7fc&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Microsoft (MSFT) President Brad Smith on Sunday called on the incoming Democratic-led Congress to accelerate efforts to regulate artificial intelligence,...
- [MSFT Dec 2026 330.000 put (MSFT261214P00330000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXdTW1ZY92n-WHEOnbMRdYkhUWy1e1tjy927o6zgjlE9zGVK54oTQsmdZDlqvYsOlT7gzlqnYseXd8jbPziVJZ0YKJcUBdudgsjPO2OAscIpWZkyr5xM14HaYSEIZr-2V5GF1-W-wbBzgnLNlAKg&gsessionid=-YSsBeTlBCucQruUnFKOOS3NB1IVacVo1hX9GzRH9gSt95NKUYNU4Q)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Find the latest MSFT Dec 2026 330.000 put (MSFT261214P00330000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 441.19 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 477.96 (-7.7%), 50d 509.51 (-13.4%), 200d 448.87 (-1.7%); 50d above 200d
Momentum: RSI(14) 32.5 | MACD -18.962 vs signal -15.460 (histogram -3.502)
Returns: 1d +0.3% | 5d -3.8% | 1m -15.6% | 3m -11.3%
52-week range: 352.83 - 555.80 (now 43.5% of the way up)
Volatility: ATR(14) 15.15 (3.4% of price) | annualised 20d 33.0%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.28T
Valuation: trailing P/E 23.04 | forward P/E 18.24 | P/B 6.97 | PEG n/a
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
Price target: mean 636.55 (+44.3% vs last close), range 440.00 - 870.00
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
Net: +280,105 shares (+3.3% of insider holdings) | insiders hold 8,614,385 shares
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

- [NVDA Stock Price Targets Cut By Evercore, BofA Amid Neocloud Funding Concerns, Rising Scrutiny](https://finance.yahoo.com/markets/stocks/articles/nvda-stock-price-targets-cut-130409433.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Evercore ISI cut its Nvidia price target to $151 from $184 but kept an 'In Line' rating.
- [Prediction: This Will Be the World's Largest Company By Year-End 2027 (Hint: It's Not Apple or Nvidia)](https://www.nasdaq.com/articles/prediction-will-be-worlds-largest-company-year-end-2027-hint-its-not-apple-or-nvidia)  
  <sub>Nasdaq, 3 hours ago</sub>  
  Key PointsAlphabet's chip business is an underappreciated secret weapon that will power growth next year and beyond.
- [Nvidia Stock’s Next Big Catalyst Is in Washington, Not Wall Street](https://www.google.com/goto?url=CAESigEBxCJF113FtBYjviNjdT2OB-1LBy8k2dJG_mFaOOccFWLfeob4yckvCI2vJZ8T84NRWF3sjgVWzD0nbz01eqGwpCQ96mB-Kc_USIUIcox27OgAd0sN4LJV4z4aAl5YJny6_loddqXHw0SAdTAQnF9_sEYFH-Fw0dfW-WtBVZ4RIzPL1n1mwrl8g6A&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>Barron's, 1 hour ago</sub>  
  Nvidia stock has steadied but testimony by Commerce Secretary Howard Lutnick represents a new test.
- [NVIDIA Stock Is Gaining Monday: What's Going On? - NVIDIA (NASDAQ:NVDA)](https://www.google.com/goto?url=CAEStwEBxCJF16ZTa6IKNCPcMJLOzpMMHVFl3YkqYXTKLpfxby-54yaUXgLGqhOywfk8VawmZUb6x5LQedisdVc9z0qco2WkdrIMyHHfV6PH1CBVryYar0MNszDp9BWe_v7f19cDHurQua-ZBL7XCr_2gBeYcKM8gvfR3Jk437vRf0jqHdrCxk5Sb3oB_CMYaMI11RcmeIXwVmut9Iy9fmwQcZrbePIlkk-3zFNcceh1eV1GB-k0moSDShE&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>Benzinga, 2 hours ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock edged higher in Monday's premarket trading as U.S. stock futures advanced, while industry observers raised concerns about...
- [Bill Ackman is steering clear of Nvidia’s stock — and says these three tech giants are much easier to bet on](https://www.google.com/goto?url=CAES0QEBxCJF1z_jIe6K1gOveU_czxY7zuuIGoNaCixA_Q8O0CecQtwMTxXzzl9fFYBH7_TUUUSg6CxTQ4Jrc7VmYSL3I77Qt9vV6wbQeu5M6CyFf-WBg1thVIEo28YWMA5_FfeQKmKSclnngx54ZPES5pSvmrVTpoY9UHqESaiGB8cePTdbyP0aU_F9-6qtURsDykgqYHxIdaGKdL3VweD-YkvK2-Q2K4DJO5VDwnZps_3wuDgfN_GbyQmWGta2QyhiG7uWic0ERfITeJB4K1dzx813Qw&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>MarketWatch, 3 hours ago</sub>  
  The billionaire hedge-fund manager said predicting Nvidia's gross margin over the next five years is likely to become challenging.
- [Nvidia Paid $21.2B for 10 Deals; in NVDA Stock, $451B Now](https://www.google.com/goto?url=CAESjQEBxCJF198CCNcd3HgRbZVxsZV7DSxHuJuUrQrKmaNmKoLljrDy3xR4x33wUpNU8OX7arzUxiTuY-mBUskcqa5Pleb6qy8frOsgVR7bMbPSyRlOs3bJsSAVQLzYI3XN1ogY750lEU6a9xFiN6TGzuKK-HTcgBtZBdT1Rz0UN6PY8bkWUKULrSe80QSALP4&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>FourWeekMBA, 3 hours ago</sub>
- [Nvidia investors may be walking into a dangerous trap](https://www.google.com/goto?url=CAESsQEBxCJF17qkRymqGve23Y42s3mIywaBWmiQt8vCpHavlVto1LwGOrPLWeZSnfLSaEyuWGGp9A8nJjkfbcurOZRejqM3ME2iKRmD2jVyNuDUUXjnFMcZHeL0tIjfAu44g3KQEtCp0ShjLKn524FSNkOrJsvPV5r3m68WaLWuTv87fbFYnJPI1cWTuAzPBqpsBHdJFgBtKqB3jd67xu0pd_Ixdq5Z2rG9w1Zh0xCPkE_CVpw&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>Yahoo Finance, 1 hour ago</sub>  
  Keeping it real on two AI stock titans. A friend asked me this week whether I'd rather own Nvidia (NVDA) or Broadcom (AVGO) in the beat-up AI trade space.
- [Did The Market Read Nvidia Stock Right?](https://www.google.com/goto?url=CAESnwEBxCJF1_B8QjDIUrlTfkrS_tTgRh_gNsaeXL_HYvdlm2X6aVMV21d8ALgneloJHTl8JMQBa5JMuZL7HomESSKuofnEfyhqQrNa_6jqZJoIwyEf95VfvlRdjIv8ThhRzTOFgjF8eQof04D0QqBkhG7hC_6DlV6BMHGkTMSmGf5tP_Ni8dQqeEy3iD9oy3gXzeH8fh3k3E1HhUQx7Cr3SUg&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>Trefis, 8 hours ago</sub>  
  Nvidia stock lost more than 40% over the 64 trading days since mid-September, while the S&P 500 fell about 7%. In those weeks, Nvidia's board announced on...
- [Is Nvidia Stock a Once-in-a-Decade Buying Opportunity Heading Into 2027?](https://www.google.com/goto?url=CAESlAEBxCJF10T5DUyJlJHH6XNnaMPHbx2G1m2rUx4QtDe0OvSX0zyaEU6X4Y1o4LCPprN0DllaFcrm9Jc0-NPx0jl7Umhb62ji1JqOROiuVqeTScrYnIeQOvOYL3Kg2bxIlG1eThJsCKso8sXPNBCoB6w5KFWFRFej5ccEBr71yur1hu_NvlDLr-yw4LK_DQcAvPuzRfhu&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>Nasdaq, 4 hours ago</sub>  
  Nvidia (NASDAQ:NVDA) is down 45% from all-time highs set in early October. The artificial intelligence (AI) computer chip giant has erased nearly $3...
- [Nvidia Stock Forecast: Can NVDA Recover After Losing 8% in a Single Week?](https://www.google.com/goto?url=CAESngEBxCJF14MNhPg4wUO8ScgBxn2WLYa4SIIL2acvswYCicz-wIjYqeX2Q5j_wMvm7vmI_u7NqCiU3BnbVYlXGAb9UpmwjQIpeNPeiS9nT94FuC-092Er-tFUIOB5Cor2ATJnAJ61nbSukqBoQtu-NTZRiAbGVnKmI90W-d0hstTAxQnjkFyrWKcmJFATHQb88SllZAJ6m1ChEt8JFgHBoQ&gsessionid=nD19n50nO9mMfWR7yeQmNNKc6dLIQkfVrC6YGZhc-RyElI81x-_d-Q)  
  <sub>Coinpaper, 1 hour ago</sub>  
  Nvidia stock falls 8.13% in a week despite record quarterly revenue. Explore NVDA's recovery prospects, regulatory risks and key price targets.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 129.18 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 144.02 (-10.3%), 50d 182.74 (-29.3%), 200d 199.99 (-35.4%); 50d below 200d
Momentum: RSI(14) 34.0 | MACD -14.851 vs signal -14.852 (histogram 0.001)
Returns: 1d +1.3% | 5d -1.3% | 1m -22.3% | 3m -39.1%
52-week range: 125.53 - 239.24 (now 3.2% of the way up)
Volatility: ATR(14) 9.57 (7.4% of price) | annualised 20d 136.9%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.10T
Valuation: trailing P/E 13.88 | forward P/E 7.76 | P/B 11.66 | PEG n/a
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
Consensus: buy (mean 1.66 on a 1=strong buy to 5=strong sell scale, 58 analysts)
Ratings: 11 strong buy, 40 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 232.59 (+80.1% vs last close), range 135.00 - 350.00
Recent rating changes:
  - 2026-11-12 Melius Research: down, Buy -> Hold
  - 2026-11-12 DA Davidson: main, Buy -> Buy
  - 2026-11-12 Craig-Hallum: down, Buy -> Hold
  - 2026-11-12 B of A Securities: main, Buy -> Buy
  - 2026-11-12 BMO Capital: main, Outperform -> Outperform
  - 2026-11-12 Baird: reit, Neutral -> Neutral
Institutional ownership: 71.9%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.4%), State Street Corporation (4.3%), FMR, LLC (3.9%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 2,636,134 shares in 19 transaction(s) | sold 5,212,639 shares in 8
Net: -2,576,505 shares (-0.3% of insider holdings) | insiders hold 973,440,064 shares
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

<details><summary><b>News</b> — score n/a</summary>

- [Eli Lilly vs. Novo Nordisk: Which Obesity Stock Has the Edge in 2027?](https://www.theglobeandmail.com/investing/markets/stocks/NVO/pressreleases/9273062/eli-lilly-vs-novo-nordisk-which-obesity-stock-has-the-edge-in-2027/)  
  <sub>The Globe and Mail, 38 minutes ago</sub>  
  Detailed price information for Novo Nordisk A/S ADR (NVO-N) from The Globe and Mail including charting and trades.
- [NVO Jan 2027 42.000 call (NVO270122C00042000) interactive stock chart](https://au.finance.yahoo.com/quote/NVO270122C00042000/chart/)  
  <sub>Yahoo Finance Australia, 4 hours ago</sub>  
  Interactive chart for NVO Jan 2027 42.000 call (NVO270122C00042000) – analyse all of the data with a huge range of indicators.
- [(NVO) Stock Market Analysis (NVO:CA)](https://www.google.com/goto?url=CAESjwEBxCJF133YPSkumfE8V4BCE7Dan2YRdi4nbPJd9Gf1s5ADL4MDiD-2R6xk71uwuAWgWB3_6q4z_JQXdTQKzRKaeu0wgqn8_TNoQt8c0cKMBMc6uD7AlSWgQZY1s30jqSfw7rQn5UWXSeweyhp_j40hpjq-QB8l7WYMsN_k3CXvjhlqT5qEtbilk7AqaeSIsg&gsessionid=BTY0EvVA5nbcT4SN4tqnddiAYfBSucgOp6H3Lyfz-371cb-RIiMCBg)  
  <sub>Stock Traders Daily, 13 hours ago</sub>  
  Stock Market Analysis for Novo Resources Corp. (NVO) Highlighting Key Trading Opportunities.
- [NYSE Composite Stock in Focus: Novo Nordisk (NYSE:NVO) Wins an FDA Nod for Its Pill](https://www.google.com/goto?url=CAESuQEBxCJF17iNcJMSnIevBMjxHw07SwcOBALSygr48mznijfp5k6hB426zlI7bk2GfHc8NplhWXj8iNsBDpMFkK4jIzs5mnHpnJOVkBKS61YM12jew_i8T77UsUcuEjwj_cOAqgjzzU2qpf2ZWTVuoUydBSybE6fLt-w8LXtsuW6asav64ArTUueoauWOzTnHjQSIyh4yto8W9gTNd1p4ruh0aJ_aes-st6DO4CP2aihqAZV0Wsco7aIpWA&gsessionid=BTY0EvVA5nbcT4SN4tqnddiAYfBSucgOp6H3Lyfz-371cb-RIiMCBg)  
  <sub>Kalkine Media, 9 hours ago</sub>  
  Rival oral therapies, Medicare pricing changes and a Federal Reserve rate increase frame the outlook for the US-listed shares.
- [NVO Dec 2026 44.500 put (NVO261218P00044500) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXt2AxqwMTmnxvj8LxbWjjRwVSvhukEujYr2yqazqnTWntopqWkIDcbfyyzvbPiJYmyXr5FOfF64ImiqF-SRKAuBnxSkPxp7xGviEkeN1-d38tXYTf16rstAy-VHHxvlxK_0m-n8daSK-3gkA9J51TfvJ5ww&gsessionid=BTY0EvVA5nbcT4SN4tqnddiAYfBSucgOp6H3Lyfz-371cb-RIiMCBg)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  Interactive chart for NVO Dec 2026 44.500 put (NVO261218P00044500) – analyse all of the data with a huge range of indicators.
- [Novo Nordisk A/S - Share Repurchase Programme](https://www.google.com/goto?url=CAESkwEBxCJF1xoxo8xDEcXgAqNddUPzoO7A2DChBE8dgayxqbiG1ZOd3juWFSuqcBmwL6Vti3lxVd-OXYjagSVt1sgcJrejj0Tj023lWD75yjUPOId0-vRh0x5S2faPBSHMGiEqd-C_JXappo3WOqByQ2rdhGWp0denyVhBqyH5YcGlsZqjR60jP2QkBFUqFFLt6xQNY_0&gsessionid=BTY0EvVA5nbcT4SN4tqnddiAYfBSucgOp6H3Lyfz-371cb-RIiMCBg)  
  <sub>Moomoo, 3 hours ago</sub>  
  NovoNordisk A/S – Share repurchase programme Bagsværd, Denmark, 14 December 2026 – On 6 May 2026, Novo Nordisk initiated a share repurchase programme in...
- [Is NVO Undervalued? DCF Says Worth $99](https://www.google.com/goto?url=CAEShwEBxCJF18SQBDj3Dyeok6qYKAGAti8XvkjCQJ2ug-H7AKAbFItcpCA2VtCe416D30VNFoAIjVyfY7g7MaBhHRdHcDldcCYS4muanJDrbz70WRsVNmwPl7N7FgNZDbe2nI6eZQVAixZpIaN_swH_IexLaQKIAQ9j_kRQDzvU-YRvLYBJK-GNU6E&gsessionid=BTY0EvVA5nbcT4SN4tqnddiAYfBSucgOp6H3Lyfz-371cb-RIiMCBg)  
  <sub>GuruFocus, 2 hours ago</sub>  
  Our discount cash flow (DCF) analysis of Novo Nordisk AS (NVO) points to an undervalued stock, with every valuation model in our toolkit l.
- [SLS, PFE And NVO Face A Big Week After Biotech Selloff — 2 FDA Verdicts And Fresh Cancer Data In Focus](https://www.google.com/goto?url=CAESzQEBxCJF168DfN-y1QASFYkcF9XmY9hpoaV3JEvD3C6C4heWVfbcYJIgPAhSc9_2Hu9ShMWyd2okpf1HQ7tn19Bq2GDCPoMsk645v7rvo79A6Ng7jfn1pXVQm6W5EIZTn2HDQbgyyC1-yzMycNu-ah1DasDatSJUNXMZ9sa9lQqlljR6jzEnHkY9uF_kWy_REKDrj7ROJxJIw_0Rg89eiGXPXGLHq3X6RgriPyycbP_WkOXQHQeV9quhnCs5ghPFh1sYNBamxSt9YueYjAFT&gsessionid=BTY0EvVA5nbcT4SN4tqnddiAYfBSucgOp6H3Lyfz-371cb-RIiMCBg)  
  <sub>Stocktwits, 48 minutes ago</sub>  
  Biotech stocks underperformed the broader market last week, with XBI falling nearly 5% and IBB losing 4.3%. Sellas will present Phase 2 findings showing...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.67 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 40.55 (+0.3%), 50d 39.87 (+2.0%), 200d 42.54 (-4.4%); 50d below 200d
Momentum: RSI(14) 50.6 | MACD 0.198 vs signal 0.231 (histogram -0.033)
Returns: 1d +0.0% | 5d -0.6% | 1m +0.1% | 3m -4.4%
52-week range: 35.29 - 63.98 (now 18.8% of the way up)
Volatility: ATR(14) 0.98 (2.4% of price) | annualised 20d 28.3%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 179.13B
Valuation: trailing P/E 10.30 | forward P/E 11.58 | P/B 5.48 | PEG n/a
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
Price target: mean 44.67 (+9.8% vs last close), range 38.57 - 62.68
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

- [Procter & Gamble Hit a 52-Week High in December. Is It Still a Buy?](https://finance.yahoo.com/markets/stocks/articles/procter-gamble-hit-52-week-172001017.html)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Procter & Gamble's (NYSE:PG) stock closed at a 52-week high of $177.08 on Dec. 8. It's pulled back to about $173, but it's still up 21% for the year.
- [S&P 500 Stock in Focus: P&G (NYSE:PG) CFO Points to Widening Share Growth](https://www.google.com/goto?url=CAESqgEBxCJF15Jy_ZhwGQzL5H3Fh12EgSj_pWMQG4qhANwA2-2yx9B2NSCjp-ItfX432etm9U77BFK7LTAo_gMHv3KtX1q1_NoC98_Nu5nVmkK6SiewWBYxsEebtABB03qXFK-qmI1bLe6KvqoH2T4GYhmjtz5Z0aOpNoSLUGvt4RFoD1MqJDmyR1zSOOg51iOpQhz18NGyP5CuxB31rAGSKcDIspNABstOdz7RyA&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>Kalkine Media, 9 hours ago</sub>  
  Procter & Gamble (NYSE:PG) issued the update reviewed in this article According to a live headline summary of the session published by the market news...
- [A 58-Year-Old Will Buy Dividend Growth Stocks Now for Income at 67. Here's What $300,000 Could Pay a Month by Then If the Raises Keep Coming](https://www.google.com/goto?url=CAES9wEBxCJF1zx6s_erxRDRL5g0SWBOYt0MCgc-hkTXcsbRDkOXfz5Pvr0EZijSy1xwsqQDcFW4IPJma4mMZ8UFkI--p9DGweCIW8rcx9ZAmfLoBTsJlEoRlmNTPiFgIsOjEyC2Q8-RlpRcxZ874zpmJyBnUclo2QG8h2Pk_gaT4_Se8hTjkWGUfn72Kf5BLIlqWFpuugIQPRPCbu-PmiKf5lUpto6wc9aRjOZVrCogcHwIsJBUITB62qEh512vIggqqQ6ezqrvIGK8oH9oKG94ADXOV79TlinZBkRsqi2dbHrAAnEvm52tYy7vhYLgRtpEpjY2YZFU1c14&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  Splitting $300,000 across six dividend growers like PEP and MCD yields about 3% today, paying roughly $700 a month. If raises continue for nine years,...
- [Adobe Stock (ADBE) Looks Like a Value Buy After Its Latest Earnings](https://www.google.com/goto?url=CAES0QEBxCJF1ysrLkVXBvD1SYyF67snDFy45ZYF2ZyDs8A7Rdgnknu5scZ_gmX9NcJsnMMqaw5kj9x6poKA4cfXziF7rQAbNcfKztoJvxTCid9NMPmDSzfcGFdCKY54Y_55XFafmE5SjtA0AZ_UV3-3aMXsk7z9Rq1szPkZGsLTbkQ_pRE9FbzN3MsNdRiBAMWPeLRTrTpncdZYhX-3QN2hLnirES9uXTh5rKA58RtI2m6IECuiYyh8I9a-6-PubIQS3NEEJfB9MwXupvoJIl1MuOyzIg&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>TipRanks, 2 hours ago</sub>  
  Adobe ($ADBE) stock appears to be a value buy after its post-earnings sell-off, in my view. The creative software giant reported its fourth-quarter earnings...
- [The 'Cloud 9' havens where investors are hiding from AI risk - BofA](https://www.google.com/goto?url=CAESoAEBxCJF1xjCePCb007Hr1-8a3cd0DKtwZD2xnJu-VWcGNgVqkRD66_sx2DHsHNfjNtNJwVIrzhMe-oo3T5BzxrqXAd9ugVJ8rFIHWQ2F2NhEaRygVnvux2qcE0qYlO6oYeMoOl0CbFjBiUwiCwzFCMvwexP3Ph_9h-KRk8uZV-XnF4SpmpKy7kBfCBr_d74icpKcvFEchx4MceDFbOpaCJf&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  BofA says these Cloud 9 havens rose 19% since early October, versus a 9% S&P 500 drop amid AI fears.
- [Procter & Gamble (PG) Is Reworking Ads With Brand OS For AI Recommendations](https://www.google.com/goto?url=CAESvgEBxCJF16hrHVawEW3KwWGNASjA6l8_cEIHSX2i1DaJzA-EaMjbw2c5SgFqFe9GzyILi51iS7bsAeN8ILF-lKGz5SinhaWHpxaLi2Fi0eDLwy3X2M-jfM2Zwi3i7RegU42_0bGuSlEHgam5rPzxliJg_FRIlA-BQIDF0NbJqNGmtiRbq_FJqknYx2fFW56fJKtbvmP8A_xiGSHZO11VKTEQQLPhriMk-m-qb_lFneWt-hVGeA3CWIJRkCtSVMax&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>Simply Wall St, 13 hours ago</sub>  
  Procter & Gamble (NYSE:PG) is rolling out a proprietary AI operating system called Brand OS to reshape its global advertising model. Brand OS is designed to...
- [PG Dec 2026 162.500 put (PG261218P00162500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScAHEIkXXrhIjsjV5RbvtTdvM3xIjieq-Q2j_XG0YcZWPlAf0lE2fTcmyBQOjvp8EvqLPKZM4hj8-u2IUPVMFjBgTL9_yXjvPzoqbc79r0pr1Q-PdoOBuC-NMdadmF6llMM159-c-wPOYECS-CMaC-98&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest PG Dec 2026 162.500 put (PG261218P00162500) stock quote, history, news and other vital information to help you with your stock trading and...
- [BofA's Hartnett Warns: The "Cloud 9" Trade as a Refuge from…](https://www.google.com/goto?url=CAESYwHEIkXXpEIIRanzJgpEb-KrhWny5D13-pi0YKbCFRn35XP4g1Y_uSOlL8ox35qTFLktHYQtqLiumqDV7a6hP-7DBNb8IriLuCCsrrjySMidmmzKWjhlnSE6whM_stSxpvN3vQ&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>Longbridge, 7 hours ago</sub>  
  Bank of America strategist Michael Hartnett warns that the "Cloud 9" safe-haven portfolio, which has attracted significant capital inflows and includes...
- [Form 4 Procter & Gamble: Robert Jones Portman (Director) For: 8 September](https://www.google.com/goto?url=CAESvQEBxCJF18tpEoHNimEr75p3q-phfro_-bcDnfG-kIR1QPdq0MvNdeLMFAS0faE3TQ4vMIt6tnaqGsiJbUly0V02smsM5B_3vKSx0VZxLwnMh-hLyC8Qt5_HGEszefSGhkYC-rdGpI4JKWCpudzmJBEPI2mlzcjKj8hcau3e0NB7cDJHA5HvQU_2C5I8OveGlg2_3J3HDZorb6jNz0MviP4ZUi4QLXON5t1I9bAEawnnSsZ1lrUZHakueYpWD4A&gsessionid=Y-GQD0TY6ImW-8VRgjk7oaPVdlZeq6Aa0zuymOHVoHkbfcwTTuZNvw)  
  <sub>Investing.com Canada, 14 hours ago</sub>  
  FORM 4, UNITED STATES SECURITIES AND EXCHANGE COMMISSION Washington, D.C. 20549. STATEMENT OF CHANGES IN BENEFICIAL OWNERSHIP

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 172.68 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 173.03 (-0.2%), 50d 165.03 (+4.6%), 200d 151.21 (+14.2%); 50d above 200d
Momentum: RSI(14) 55.6 | MACD 2.686 vs signal 3.332 (histogram -0.647)
Returns: 1d -0.2% | 5d -2.3% | 1m +2.8% | 3m +17.7%
52-week range: 138.04 - 177.08 (now 88.7% of the way up)
Volatility: ATR(14) 2.64 (1.5% of price) | annualised 20d 14.7%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 400.19B
Valuation: trailing P/E 26.00 | forward P/E 23.20 | P/B 7.36 | PEG n/a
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
Price target: mean 178.57 (+3.4% vs last close), range 151.00 - 197.00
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

- [Royal Bank of Canada (RY-PS.TO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/RY-PS.TO/)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Royal Bank of Canada (RY-PS.TO) · -0.82% · -3.18% · -4.36% · -6.10% · -6.48% · -0.36% · 2.85%.
- [RY DCF Analysis: Intrinsic Value $176 vs Price $182](https://www.gurufocus.com/news/9254593/ry-dcf-analysis-intrinsic-value-176-vs-price-182)  
  <sub>GuruFocus, 2 hours ago</sub>  
  Our DCF analysis of Royal Bank of Canada (RY) returns a split verdict. The stock trades at $182.21 after a 3.9% decline over the past week.
- [Weekly Recap: RBC raises prime rate 25 basis points and publishes covered bond prospectus](https://www.google.com/goto?url=CAES0gEBxCJF14A1piI8eMOo1DFZxQTmBFJvt3bAzDT9LxAQaeovHLeV8uaJHT9RF6GUraAR2IYfdY5U8FGDPI8uoriYB1vIBt_Urv3dayY_qLoQwdbSObybB0mSAUivkxk8TaGyxI2QKMdngd89JNfmdyhzqmzTV_WR4f3zTZHWmyUMkK2Cd-FTHY1rg3_NjhHmUGWAXTS8RSvgtvOQ4wv-kkgF7pEAATDuMI346dzXGHEaJDQ3K4KXeyVfWIUixQ3DzQVxzzIQs26pbh1e0DnrXgkU-bo&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>TradingView, 4 hours ago</sub>  
  Royal Bank of Canada (TSX:RY) raised its prime rate by 25 basis points, from 4.70% to 4.95%, effective December 10, 2026, and published a second...
- [Royal Bank of Canada (TSX:RY) Lifts Its Dividend: How Far Do Analysts See the Shares Running?](https://www.google.com/goto?url=CAESswEBxCJF1zWj05ZT1FKvoMpoz1q1Qz_kMpGP6wdB27jnVEhcLZHRspYPysIlKWBtLA9bQh2HJZHD11QHYhsfBjV_tmLvC0iUN7H261q2ZVhwP46joEDGDqlGsS4SUXJvQojNTbqmQw8LkkJtCgijCsC3f0muUZghOBX_pHb83lRCdOEK0h4oTTvEazeFrY1QKSYi4gGmzQoMRAqq36wGog9Fp_7BFyzKqAPKVIiTpb3GTGHSig&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Royal Bank of Canada (TSX:RY) Lifts Its Dividend: How Far Do Analysts See the Shares Running?
- [Bank of Montreal (BMO) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXagtrnDs08hN_-f1xMBkDMyEznMJkeAKpv0623Ll1i-aSb2paE8HD6XNoIZWhLHo23Vl5NSlY2yxVcsRmUxK1O1E7bKANL8Rkkp9MNHF4gnTeHhT5b8nbDJPf3iGt&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>Yahoo Finance Australia, 4 hours ago</sub>  
  Find the latest Bank of Montreal (BMO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Royal Bank of Canada (TSX:RY) Raises Prime Rate to 4.95% After Bank of Canada Hike](https://www.google.com/goto?url=CAESqgEBxCJF16sQjyfvPYEnckrYwbskfM3kDH5HShPP3zZ6yMXVUt9OHxFki_Q9AIes6GaGImNT9SsZM60cKC8TAoDbF88EclU-piq8KmuNOQFCD3n_Ms2_Tv6yxKnY6mlPfWt7bGY3QuNxjmhEqCWAePoHmAGj45RK4yAa-8-bjEXBFe-0WB_lJ6YlL1ZCeM6zd2BxCQIn4nvamZFSZZtW5cah_IVHmVWZ93VXHQ&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [RY6591319 Bond Yield and Price — FINRA:RY6591319](https://www.google.com/goto?url=CAESbwHEIkXXnv5wHPLCVUD4SJPI88xUYF-CAQm-N2dlEU5DrBYn4qK6j_ia39_moz721aYkvDomu1-zJ8syHSbyTNwjC5Zw03hRaegw5UCRWjxDniw50RP_MtAN8_kp4yiNSiOyUT402gP15_Af3J5aYQ&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>TradingView, 20 hours ago</sub>  
  Track Royal Bank of Canada 5.498% 14-DEC-2029 corporate bond price and yield with the live chart. Explore RY6591319 coupon and redemption analysis and bond...
- [Rayonier Inc. (RYN) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXLPQ-qO3PGSoXVCTZmyHDWFjwmw3xz5fOd_8fMzHZnKJ3Qxcvv8uejon4ZCmACNHBoQ_hhKWIQ59s0guNN6TIg-w9BSgF4THWeCeNl0h6a5zW2T6qOTJSBqhGReB9&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Find the latest Rayonier Inc. (RYN) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Why TSX:DOO rebounded on the S&P/TSX Composite: consumer stocks rallied a day after a steep sell-off](https://www.google.com/goto?url=CAESvAEBxCJF15xgdkgTLIfOC5UR2IjHe9bR1vIzGCYN2TWnZ03fdfGytENxIFFlb1YLvXSRU_x-3JyTbFrjLqifzPq9zI7uLADtv_FWQ0UzH6RhQVr-41kj-UrJUtlmfeCwj_QCAS5JBqVHC9O60hs4-BC_sG_5kbY5IezuxZdljZYbw3brOd7kuVEA6jC3tU-bhMA3cG6QJG-SZ8ul7giMU3e7JAmoILHJSNm_x_MP3b9SOTa4PYXZGRsknMRGmQ&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [SAVVYLONG 2X RBC RY EQUITY-LINK (RBCU.NE) Performance History](https://www.google.com/goto?url=CAEScgHEIkXXbMyB8za7xTQTprOm0ZCoaL0rZEBIcTnpngYKiSZ6CcBM46GejGNZpxGkxpS19G5A6QkJEqLb1PUvf3QLLKOsqd0LPhlokHPUVM_PeBcWX9jP5w3seTzlbwuGdlMngdpiRJCCdIwsqDcsz6QeSg&gsessionid=INYSKOAZoVFpz4jFJaEQtOXFuTOOwKEiwkh6Ci_K7_1K4yKHYRaWjw)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Cboe CA - Delayed Quote • CAD. SAVVYLONG 2X RBC RY EQUITY-LINK (RBCU.NE). 31.64 0.00 (0.00%). At close: December 3 at 10:21:03 a.m. EST...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 181.90 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 188.11 (-3.3%), 50d 195.21 (-6.8%), 200d 192.74 (-5.6%); 50d above 200d
Momentum: RSI(14) 34.6 | MACD -3.851 vs signal -3.454 (histogram -0.396)
Returns: 1d -0.2% | 5d -3.3% | 1m -10.2% | 3m -10.9%
52-week range: 157.85 - 217.87 (now 40.1% of the way up)
Volatility: ATR(14) 3.72 (2.0% of price) | annualised 20d 23.9%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 250.28B
Valuation: trailing P/E 15.90 | forward P/E 14.28 | P/B 2.64 | PEG n/a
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
Price target: mean 203.93 (+12.1% vs last close), range 183.02 - 220.92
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

- [How Well Is J&J Positioned to Manage Its Biggest Headwinds?](https://www.nasdaq.com/articles/how-well-jj-positioned-manage-its-biggest-headwinds)  
  <sub>Nasdaq, 3 hours ago</sub>  
  Newer drugs are helping JNJ weather Stelara's decline, but a MedTech slowdown and a proposed $5.5 billion talc settlement loom over its 2027 outlook.
- [Neurocrine Biosciences: The Market May Be Underestimating Its Potential (NASDAQ:NBIX)](https://seekingalpha.com/article/4977623-neurocrine-biosciences-market-may-be-underestimating-its-potential)  
  <sub>Seeking Alpha, 41 minutes ago</sub>  
  The bull case for Neurocrine Biosciences, Inc.: Ingrezza generated $801.5 million in Q3 revenue, up 18.4% YOY, with generic entry deferred until March '38.
- [Teva Pharmaceutical Industries Limited(NYSE:TEVA) added to Russell Midcap Value Benchmark](https://www.google.com/goto?url=CAESygEBxCJF1_NdDlcwKU5tPC9DOclhiVmiD99WcWGSZSqEa-qU0sK0Tm7e2gv_Ot54xtfqaSVp_XT-o0JR7Ko01tCU8zr6tyMgtmRi-z5AFjQS5ZIpBVt_G1f9XSaZN6ZLct0RccqoWy3uAD7oZvCAkVz0Vlrs7WPktR89gi9G8PRM0lVsFCCdgZBZ-UuODx-HmoRiwDSLmBo0MWiidW4kI4GqsLciNVyZ11LWjrl40r1qODtkACWBB5OisyCTbtSc4beBYzwAMeSRJJte&gsessionid=ML7u07OcuVZVDG_j81lF_bP084fnCYeS1EbfkCbEzWHFvsZGajD_hA)  
  <sub>www.marketscreener.com, 4 hours ago</sub>  
  Teva Pharmaceutical Industries Limited(NYSE:TEVA) added to Russell Midcap Value Benchmark. Published on 12/14/2026 at 05:13 am EST. S&P Capital IQ.
- [Teva Pharmaceutical Industries Limited(NYSE: TEVA) added to Russell 3000 Index](https://www.google.com/goto?url=CAESvgEBxCJF1zsdo3Am-qZ1138Y4YJjlH-B0P6iao9oLKsZ4cBqdm0rL5h_GnhDOJgRzAh5pzIFJJUudNC0Iy7Mz9Vw2wGGO67FtMpV7vjH7kiY6Lzf0E35WMD2hvgeJl3-BIRnVbDj_nWNSxNRhfJIfy-uaJGlWQMoZvUGVPJJT3UlsJKsD4BaS9dF75vPxG8bsUMpdih7jYrA9zgR8brRp9x2USVH8Zt4e7W6AfOlumK-pWK0MgqJ-fFrvr85gEH7&gsessionid=ML7u07OcuVZVDG_j81lF_bP084fnCYeS1EbfkCbEzWHFvsZGajD_hA)  
  <sub>marketscreener.com, 7 hours ago</sub>  
  Teva Pharmaceutical Industries Limited added to Russell 3000 Index -December 14, 2026 at 02:21 am EST - MarketScreener.
- [TEVA Price Today: Teva Pharmaceutical Industries Limited Stock Price, Quote & Chart](https://www.google.com/goto?url=CAESYQHEIkXXxzGYm4eIGpn7mnXop6ip8rrAtDEeo6CbTShpHhS38LXw-Vt_iK0QZprpr7AvbgnG0r-SCF406kWzritiSMyp03gybwUggJn-SkI9sIPlA_zDqYchGqENxwNoCx4&gsessionid=ML7u07OcuVZVDG_j81lF_bP084fnCYeS1EbfkCbEzWHFvsZGajD_hA)  
  <sub>www.mexc.co, 22 hours ago</sub>  
  The live TEVA price today is 37.24 USD. Track TEVA on MEXC with live chart, daily moves, key stats and essential info on trading the stock.
- [Teva Pharmaceutical Industries stock added to Russell 3000 Index](https://www.google.com/goto?url=CAESuwEBxCJF1xuty-mHR9IMDPwQNdAasHQhH1W9SKJvNJJJXo88VzHpUfB6kjRg0tMQGqCUJkS8oB2yJyZQwmIingD2VBlcp0_NkkkWr0mPYmyIQPRlssqu7s1-9KLlajeEdoNKBNjvTEAFxrM9Yb3ZbkyZDHyATzgueq6K9vSCHzxz5XGaEHHsmXNa9U1fwHYWGktQjjXxozqkdKTharkhU1jAI9VJFUlKy8vNlTkUa_AX5s9IIRC8Js2ZaMy6&gsessionid=ML7u07OcuVZVDG_j81lF_bP084fnCYeS1EbfkCbEzWHFvsZGajD_hA)  
  <sub>ad-hoc-news.de, 5 hours ago</sub>  
  Teva Pharmaceutical Industries stock joined the Russell 3000 Index on Monday. The change adds a benchmark-related milestone for the Israeli drugmaker.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.11 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 39.70 (-4.0%), 50d 40.60 (-6.1%), 200d 35.63 (+6.9%); 50d above 200d
Momentum: RSI(14) 40.7 | MACD -0.833 vs signal -0.553 (histogram -0.279)
Returns: 1d +2.3% | 5d -2.5% | 1m -12.7% | 3m -2.9%
52-week range: 28.35 - 44.50 (now 60.4% of the way up)
Volatility: ATR(14) 1.36 (3.6% of price) | annualised 20d 42.3%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 44.47B
Valuation: trailing P/E 88.63 | forward P/E 12.19 | P/B 5.57 | PEG n/a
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
Price target: mean 50.47 (+32.4% vs last close), range 42.12 - 57.00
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

- [Pluri’s Cellav Signs Israeli Skincare Deal With Eldan](https://www.stocktitan.net/news/PLUR/pluri-s-subsidiary-cellav-tm-signs-agreement-with-neopharm-group-s-iwrm52vef335.html)  
  <sub>StockTitan, 2 hours ago</sub>  
  Both products are registered as cosmetics in Israel. Eldan will distribute Regenativo+™ for clinic use and EX24™ as an at-home kit.
- [Ferrari downgraded by Barclays](https://quantisnow.com/insight/ferrari-downgraded-by-barclays-6826881)  
  <sub>Quantisnow, 2 hours ago</sub>  
  Barclays downgraded Ferrari from Overweight to Equal Weight Real-time RACE news, filings and analyst ratings on Quantisnow.
- [AEye’s Apollo™ Lidar Plant Passes Customer Inspection](https://www.google.com/goto?url=CAEStQEBxCJF1-VZtA8SHy4qlbgYdtC6Yc26-rJAfFTFa3mr8arDfOZtcNw7JkSVXYZs6C7Zaxro1P1G4X0xeHx52vopZa8XWTX5QCDMObNSznPERyFNq1nNHGRgNXl8dSHQ6k1JLamwHj_2Y90ZYshhU_5xxY2eZOia12NDe09tZJceHMbTGez6rGFiuEhbTgjinP-jPSLaCXgTM585a4QLlkVDYenQxsQk98RHp3JZDWACRO7NOuNG&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>StockTitan, 3 hours ago</sub>  
  The on-site review in Guadalajara, Mexico, covered manufacturing, quality controls and testing as AEye prepares for volume supply in North America.
- [Stellantis downgraded by RBC Capital Mkts](https://www.google.com/goto?url=CAESjwEBxCJF19__wLh0rhK-LWpNW3HbCXLvU1cEx1RIcm4N3lZc5wo_00z-NmAw3pdLGoZiIvMmDEjvTXaRU9RVAeLo4yudWmymYxQkwqbllZmO-j493AbFNK5Lug4hxWkt1uYIF7iljwH2qZPtQ84Js8TQYmmPIHReNBj9Uh6nQiBMonGQpYqLwrv17OdUHEbafw&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>Quantisnow, 2 hours ago</sub>  
  RBC Capital Mkts downgraded Stellantis from Sector Perform to Underperform Real-time STLA news, filings and analyst ratings on Quantisnow.
- [TM Acer Fund (0P00002547.L) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXVEmx-W6S21e9r6espIs3xsJRuZ5I8ygEaSO1wcr3r1nqN1EVS6LLxaZQe1HLKFgurN2rvZ_OaOMi0Laex1nTAETWUMuQrQ9Aggl6tGYgGM5s44NPV-FTRPauA5IyqDPeYcXhyGsNWhNLqqUhkL0WGbbo&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  TM Acer Fund (0P00002547.L) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [(SWIN) Comprehensive Trading Strategy Report (SWIN:CA)](https://www.google.com/goto?url=CAESnwEBxCJF12vcjybs2DAu1j02GL1uyB6ILl0MB-UQakJ3Gv-nHgsq7ZFDp6rowuuxzxkmhdHPtJzCaeC6tjRanTf12PtvMP-3bIfi-YSChyxv0ZZcK2ZPsOz-4nRjOx_0JRl4CxzkKktjmCv9eXWnMksAZ6TI45tl1BV24dC_0gPTyj1BWUesCeNeQvkY_1sy35hx37nKW4gcLhQco6eK3Jo&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Comprehensive Trading Strategy Report for HAMILTON CHAMPIONS TM Enhanced U.S. Dividend ETF (SWIN) Featuring Buy and Sell Signals.
- [Virtuix Holdings (VTIX) CFO McGinnis bought 20,000 shares for $7,000 at $0.35](https://www.google.com/goto?url=CAESowEBxCJF1xwbp48ImGxOdy-YpCPSkJqQw3iNhOeRjj2g-rF40Krnxl7NU-jLy9ZqIV1R90KNwgxRsq0syd5EUYvioOiLXPnm2uoUP2i2XEN8vUIJ-Mm7EP6IFZHhvR-dEzbioduS9xhf3cj2cnMruD1ocPFT1z5ca6tOSW6z3TRRKiKXcKvO87EadB7k0QcGcLKDBaM_GdtaXL0flGxGG_GnOVvB&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>Quantisnow, 1 hour ago</sub>  
  Thomas Lynn McGinnis (Chief Financial Officer at Virtuix Holdings Inc., VTIX) reported that they bought 20000 shares for $7000 at $0.35 on Dec 11, 2026.
- [OmniAb Highlights OmniTides™ at the 2026 Antibody Engineering & Therapeutics Conference](https://www.google.com/goto?url=CAESswEBxCJF15lhn0nOjhBj11XXOvOFapV3XQiJgak2nLJ4i-P_qMs_ycmTWGj0_sxQ7ETT4Gnwe4L71XZcKOLUwZoeP0jN0aRxOQ__L7AX0sB8w4YnMC6GGDSrbX_1K66QYW1DWwmaAV6kzNUnGDWilt7QaHAgUsTRDSYEAuxXYYypzWprZAwRg-dspYd7dwUOIXL8fO6bujZ1hjjQ1px-y517h6hVr4LmqCbKkSWshFQmtknVRA&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>StockTitan, 2 hours ago</sub>  
  OmniAb, Inc. (NASDAQ: OABI), a provider of cutting-edge discovery research technology to enable the discovery of next-generation therapeutics, today...
- [When the Price of (CWIN) Talks, People Listen (CWIN:CA)](https://www.google.com/goto?url=CAESoAEBxCJF1yN4JvRFDw_e8It6vRhCHV4jCbMN9Q_dt72P2Ii-FawxnimnljDSSC2lbluXdg5bo5ZtHUOQZjquJlYEyMvWLXAoxSNGzA9VKisS4eF3UqLFoNlJmv_rlcH7X0FeFAvZRsHx8OuoneGtMeLwtX8gHrZDBfwZNR7MZsiz8vmBStZXM2A7pVzexjtqS27IByvEh5FYR4lfYNNaqH1v&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  When the Price of HAMILTON CHAMPIONS TM Enhanced Canadian Dividend ETF CWIN Talks, People Listen.
- [First Phosphate Insiders Buy 156,200 Shares on Open Market](https://www.google.com/goto?url=CAEStgEBxCJF18GOhTrjyzbAhz73dA5Wq4AgvWklX_uLhWvYifpxHpBFXC-X1RZMQfKmmBcEgDibE0k-ug88Jk6C5o5TvQyS5KVWmCO_BZ88hGz1apGYCGr4-YtQIEMf0ya_4FzCfGaFuxjXyqCW-8bPS7z3ndaNp--Apl1eT37xZ8wC83daVB2BAN54KvVIJJmlwDWleKyN0Y4uB4jGZvZwegHPT9MDIhWIgQBu4oUkzAiqoXCiqw0ZfQ&gsessionid=aLicRXexI_E61Y6FgEx1DdUU2BciHsrJocc2zOsuvvR1RtEZnOLeMQ)  
  <sub>StockTitan, 3 hours ago</sub>  
  The CEO, CFO and every director bought shares on Dec. 11 at an average of $1.37 each. Directors and insiders now own or control 19.6% of common shares.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 211.51 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 212.04 (-0.2%), 50d 203.32 (+4.0%), 200d 195.11 (+8.4%); 50d above 200d
Momentum: RSI(14) 52.9 | MACD 1.551 vs signal 2.640 (histogram -1.089)
Returns: 1d +1.0% | 5d -2.4% | 1m +0.9% | 3m +8.2%
52-week range: 166.50 - 248.29 (now 55.0% of the way up)
Volatility: ATR(14) 3.96 (1.9% of price) | annualised 20d 22.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 248.17B
Valuation: trailing P/E 9.65 | forward P/E 13.40 | P/B 16.83 | PEG n/a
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
Price target: mean 238.08 (+12.6% vs last close), range 230.00 - 253.00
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

- [Is ExxonMobil Stock’s Dividend Safe After Oil’s Drop?](https://www.trefis.com/stock/xom/articles/634557/is-exxonmobil-stock-s-dividend-safe-after-oil-s-drop/2026-12-14)  
  <sub>Trefis, 7 hours ago</sub>  
  Exxon Mobil stock fell about 5% on Friday, Dec 11, to $152.54. On the same day, a fund that tracks oil futures dropped about 5.5%. Exxon's shares follow oil...
- [XOM, CVX, COP Stocks Recover Overnight After Crude’s Sharp Weekly Drop: This Analyst Trims Targets But Keeps Buy Ratings](https://finance.yahoo.com/markets/stocks/articles/xom-cvx-cop-stocks-recover-014648141.html)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  On Friday, Morgan Stanley lowered the price targets on Exxon Mobil, Chevron and ConocoPhillips, saying it expects Gulf supply to recover and inventories to...
- [Stock Market Outlook For 2027— What Investors Can Expect In The First 6 Months](https://www.google.com/goto?url=CAESsQEBxCJF1-595ONU7kKbyO1L9MkKyEsWRr40WSqTwgwnhe4YnmcXM70Msp2afFt5lFitT-KAU6PejeEEEdPToNqFGskaUCiUKCELte_IA1fe915Ser-Y5uX-1QnsJjS0E0GR8KOzpDom3W5APHcjEi_X_P8sOPrtUQEtC4D2EvPPQZxial024AOswDlKn8MzL8OsI5EkP3fJob7BfTDw3HEepAtBwXcPxN5lOi1AYioqx-8&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>Forbes, 3 hours ago</sub>  
  What will drive Wall Street in early 2027? Explore institutional forecasts, Fed rate paths, AI spending shifts, and portfolio strategies for the first 6...
- [Oil Prices Are Falling, But Morgan Stanley Still Sees Upside In These 3 Energy Stocks](https://www.google.com/goto?url=CAES8gEBxCJF13ZADCmiavXpciALIHN6wRFzj_KEpKzd-CAbtovkD7Ft7cSoWWEZFVgh4A1CqYk_WQTd6zRpqubfFo9l8KXahhWzPVbkA4_nlWUnPIkVKjUNaL2zZTg_QYEfTWKNqQ9A2pjom6rZydaFixUSCEddg35paKafIdn7WHWpnLHLAilopbA2S1ljI-8-DeKirjJD7tjmHBd9rmKGzUDQvaua6NV5ndgjpMCqmwT6dakP82W0V2Jxcdqcu_uDuJdr8GYGLKig_nzi8iYlXh9Sn55oPxub6BCIUwVoyjX9VcloklKL4aHabCo0U0NYsmMQig&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>Stocktwits, 13 hours ago</sub>  
  On Friday, Morgan Stanley lowered the price targets on Exxon Mobil, Chevron and ConocoPhillips, saying it expects Gulf supply to recover and inventories to...
- [Petronas faces commercial test to revive Vietnam project after Exxon exit](https://www.google.com/goto?url=CAEStgEBxCJF18ER7lv-gRtcioDyh3iD4W_Wh9NN_YwMuWK3THXxm0lxTQVmlxpym2Lj4c5XJw95AMkTgHcy3o_9Hsq_xj_c7veXpDoWFsxIBKRRFi2YAipjCpNY8nZpbXuuDGr9INpJaA7Jv0dm5HQ0X-H8XYP5JgXdTNTCNFDpPu6A7usy3jEDtQfSaS2J-hHiSURID3sS1tSj_iE-o04HHgmktWPt5UXC9xkj_hldQ_616HdRloCC_g&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>Reuters, 7 hours ago</sub>  
  Petronas has taken over Vietnam's largest gas field, sharply improving prospects for production to start as soon as ​early next decade, but the firm still...
- [Oil Collapses, Airlines Soar (UAL) and Chips Bounce Back (AVGO), But Wall Street Still Books Its Second-Worst Week of 2026](https://www.google.com/goto?url=CAESsAEBxCJF1-pcF_0KMR7bJjmmDBknrC-5wD-UIpacs1N42Q8doJa71OyvMMblicQAvIgQD-Btfxbe7ukDoliJUJG29HeTf65CaZJ7Ja_HNjD9WxWuARAAURTUqu5EfHTu7Gd-DApwx29Y-2EA2yVBEFZeqMqw46ZCbao2pmtfMB4BDWB2NfuLZYxrp0C7itHnDVCGxFnxooR_K_SzlMhUdLc2IEkEQ6hAamuOyHKPQ958bQ&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>ChartMill, 3 hours ago</sub>  
  US stocks found their footing on Friday as a 7% drop in oil sent airline stocks up 10% and chipmakers rebounded. Still, the S&P 500 lost 3.2% for the week.
- [ExxonMobil (XOM) Plans $45B in LNG Projects to Diversify Global Supply](https://www.google.com/goto?url=CAESpgEBxCJF1_p-nubfO4Z--GllK1hRc1LzFJwl1EmaX7kfn6mrHMqYw9BL-fKNlO9JGVbMHhZkJoFFaqrNiXMPBh3V07uIbsDmXtvQFhcCeVlYEvgUTtpF7LRbg3hwwEuZuFiGNcKx-2j7bToWp5FIO6oiM9XlGTVSMaKzWeOGunlsTniGT8Tgpp4TzUB5zqlPEPspumNy6_jD6ncBWpQv1hZfc_SBaczo&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>GuruFocus, 7 hours ago</sub>  
  Reports emerged that ExxonMobil (NYSE: XOM) is preparing to approve two major liquefied natural gas (LNG) projects in Mozambique and Papua.
- [Houston Manufacturers in Xometry’s Partner Network Grow Job Value Over 160% as Region’s Manufacturing Base Broadens](https://www.google.com/goto?url=CAESqgIBxCJF14PXjV3N4W957JDJaJ9T6IV_Xhm2rPCfbHkM1RmyYV7yV9sQ2tpYzrSsYjE5_xD3JUshcfrbJs6bJYe5WIxuG36ohd_Gu_nf1dTGkLWW1-lUwQHcduzng9RwnML4_TBSye1WXmliPVjEfgPPS3bUKaNi9OXS9idLUy6Quf5tOKPyCyZQv6DxgRUVMPaejt8RW2bSDFXlT3nKIDX22dawpOyAg2jPFkAK1q257s2AkRcSx6tvI5hf8TDf0f3hfBgtDrTQQ8On2PY-AeMyv2tdW6FJYHfw6H-MKpuutOgycMmJshejRS6Y5J5WXzvQtFqh8Rj78WNhi0q97HJy05sQ-9Ui_8__BVeZk9vQKsskqoghC2BAFsS3f_-RcI4C0UPJUSuuUQRe&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>www.marketscreener.com, 36 minutes ago</sub>  
  Houston Manufacturers in Xometry's Partner Network Grow Job Value Over 160% as Region's Manufacturing Base Broadens. Published on 12/14/2026 at 09:06 am EST.
- [Exxon (XOM) Stock Could Be 36% Undervalued Despite Iraq Expansion Talks](https://www.google.com/goto?url=CAESwgEBxCJF1zK8S44p-mcJK-y40joqA_CZvmL6HjsEUaZQG8xa_teMVxFsQGY83YlxoEl4JUBnno4LYZEag1MnN3nfSBvNmANJEkFGqeFKCwKwMk99SZpsvlJTqGEZfPWuWdVKVpWo7mjl7l5h8gPhOB_uXecxP-I7CIkfECZKH4BU_SCA8nOn1mD5bkZVQqvOotRc6Z8AQxNdX-pVEIS5RMmoLFs2xeiMov7x1hpnEVxOXTp6aq31_tRkUh85SmKMlLBqfA&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  ExxonMobil Holdings has delivered a powerful multi year share price run, yet the recent pullback leaves a clear question for you as an investor.
- [ExxonMobil Eyes $45 Billion Expansion in Bid to Become a Global LNG Giant](https://www.google.com/goto?url=CAES2QEBxCJF1zyJvNNIQOIRRJmxcmw7aglYNvtWOftUukarpIqxBfldsDgCLZv7zG73Lf9Sw_WvBAizBvzxT90bZnu4-y4vh7TrrItxs1NpdDX-LBjm_othNGqANHzfWvKRrnM83_TlzvQe_tCOuXQ6nr7BZf-NPNW6D6gmDqZ1yDdogbOL5JgCKle5g6rn71XDyRU2gCN6fIKImTs3JFoOLkbuy3uEuZ4t8iVy89dtFt6XI6qa74TLMOAfjpnXsCQz8izO1Igg7L2jR6GSEybxw8HF7mPRSMW16-I5&gsessionid=1HjhrSYBiwPAZOBOiycNssY_xdITpOtypTWxML497Bui4ZMYL-P3hQ)  
  <sub>The Globe and Mail, 3 hours ago</sub>  
  Exxon and the partners in the development of LNG projects plan to approve the Rovuma LNG export project in Mozambique, with an investment of $30 billion,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 153.18 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 160.61 (-4.6%), 50d 168.51 (-9.1%), 200d 157.58 (-2.8%); 50d above 200d
Momentum: RSI(14) 32.1 | MACD -2.946 vs signal -2.524 (histogram -0.422)
Returns: 1d +0.4% | 5d -5.5% | 1m -9.8% | 3m -9.5%
52-week range: 114.68 - 187.25 (now 53.1% of the way up)
Volatility: ATR(14) 3.59 (2.3% of price) | annualised 20d 27.1%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 624.86B
Valuation: trailing P/E 15.76 | forward P/E 12.46 | P/B 2.35 | PEG n/a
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
Price target: mean 184.27 (+20.3% vs last close), range 162.00 - 213.00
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.23 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 26.36 (-0.5%), 50d 27.03 (-3.0%), 200d 27.45 (-4.4%); 50d below 200d
Momentum: RSI(14) 41.1 | MACD -0.176 vs signal -0.195 (histogram 0.019)
Returns: 1d +0.7% | 5d -0.8% | 1m -0.3% | 3m -9.2%
52-week range: 25.44 - 29.49 (now 19.5% of the way up)
Volatility: ATR(14) 0.22 (0.8% of price) | annualised 20d 10.8%
Volume: 0.02x the 20-day average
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
Three-year record: +10.6% a year | beta to the market 0.35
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
Shares outstanding: 27.60M | fund size: 723.95M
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.78 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 29.53 (-2.5%), 50d 31.43 (-8.4%), 200d 30.12 (-4.5%); 50d above 200d
Momentum: RSI(14) 32.0 | MACD -0.605 vs signal -0.628 (histogram 0.023)
Returns: 1d +0.2% | 5d -2.2% | 1m -6.9% | 3m -14.5%
52-week range: 22.36 - 34.10 (now 54.7% of the way up)
Volatility: ATR(14) 0.42 (1.5% of price) | annualised 20d 17.4%
Volume: 0.08x the 20-day average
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
Three-year record: +12.7% a year | beta to the market 1.09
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
Share count change: 1 week: -17.2% (-327.76M) over 10d | 1 month: -13.7% (-250.28M) over 30d
Shares outstanding: 54.66M | fund size: 1.57B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.20 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 90.34 (-0.2%), 50d 91.07 (-1.0%), 200d 94.05 (-4.1%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -0.342 vs signal -0.378 (histogram 0.036)
Returns: 1d +0.1% | 5d +0.3% | 1m -1.2% | 3m -3.0%
52-week range: 89.72 - 97.74 (now 6.0% of the way up)
Volatility: ATR(14) 0.43 (0.5% of price) | annualised 20d 6.8%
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
Three-year record: +6.8% a year | beta to the market 1.02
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
Share count change: 1 week: -0.6% (-76.00M) over 7d | 1 month: +0.9% (123.65M) over 30d
Shares outstanding: 148.97M | fund size: 13.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why is CoreWeave being kicked out of the Nasdaq 100 after just six months?](https://invezz.com/ng/news/2026/12/14/why-is-coreweave-being-kicked-out-of-the-nasdaq-100-after-just-six-months/)  
  <sub>Invezz, 6 hours ago</sub>  
  CoreWeave is being removed from the Nasdaq 100 after a 63% stock plunge, raising concerns over forced selling and mounting debt.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.15 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 76.39 (-0.3%), 50d 76.86 (-0.9%), 200d 78.89 (-3.5%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -0.249 vs signal -0.248 (histogram -0.001)
Returns: 1d +0.0% | 5d -0.0% | 1m -1.1% | 3m -2.8%
52-week range: 75.95 - 81.18 (now 3.8% of the way up)
Volatility: ATR(14) 0.26 (0.3% of price) | annualised 20d 3.5%
Volume: 0.04x the 20-day average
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
Share count change: 1 week: -1.0% (-183.11M) over 10d | 1 month: -0.5% (-92.24M) over 30d
Shares outstanding: 228.66M | fund size: 17.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.75 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 91.14 (+0.7%), 50d 90.78 (+1.1%), 200d 93.07 (-1.4%); 50d below 200d
Momentum: RSI(14) 59.1 | MACD 0.139 vs signal 0.075 (histogram 0.064)
Returns: 1d +0.0% | 5d +0.9% | 1m +1.7% | 3m +1.0%
52-week range: 88.92 - 97.99 (now 31.1% of the way up)
Volatility: ATR(14) 0.47 (0.5% of price) | annualised 20d 6.7%
Volume: 0.05x the 20-day average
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
Three-year record: +3.0% a year | beta to the market 1.20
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
Share count change: 1 week: +4.9% (2.12B) over 10d | 1 month: +4.2% (1.83B) over 30d
Shares outstanding: 498.23M | fund size: 45.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Russell 2000 Today: What Small-Cap Investors Need to Know Before the Opening Bell](https://finance.yahoo.com/markets/stocks/articles/russell-2000-today-small-cap-141756977.html)  
  <sub>Yahoo Finance, 25 minutes ago</sub>  
  IWM slid 4% last week after the Fed's rate hike, but it still leads the S&P 500 proxy this year, up 8% versus 4%. Oracle reports after today's close,...
- [The S&P 500 Outlook 2027: Recessionary Bear Market With The AI Bubble Burst (SPY)](https://www.google.com/goto?url=CAESpAEBxCJF1653zsq6xcFTWFjjbieZgf6n38RqBMr4ocvS50Lsc-DH887M-Gm10J2DEUDRluHFYKAP7K6IoSfPFU5E00J79zUhw2isLDIbfHVVOj6PDOToCXbeGOb5qOi-hkHrzgKb3V3FGZ3ogyGl_w3FNzn-AEA7X8_DpeLKFLUbZMxF71KYii-girfdQxb2Af1ccUvKrw9YoxjV-8Szdtk7nF5JMQ&gsessionid=n-_vAnny9t2r5Fo5zy9veVKMe2mA-3meMQHtTk0HgsFgITj5wSYFzw)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  The bear case on the S&P 500: a recessionary bear market is underway, with the 10-year/2-year yield curve near inversion and AI stocks falling; Fed easing.
- [Oil Collapses, Airlines Soar (UAL) and Chips Bounce Back (AVGO), But Wall Street Still Books Its Second-Worst Week of 2026](https://www.google.com/goto?url=CAESrwEBxCJF11X_LHjypkBljtvzcgfkGyS7mW1uJj3xABkKbQTawp2F_-KfKm37JcXg4uaQcduFHHhKS_mlCsu5T3RD-WGkD7tfmjF_QLNsF-ORZa6zgTg4OxYrhqoRLdUT6NJOrAbfiVTtg-AXGvdmOAPK9okJgO5KmYFc0pcXjlnUHRrcCTkuK7QG-O72hqNpRPb5dHufiU2BBRCIiMNU4XyobH5fXgydxogkz7Ok4_MB&gsessionid=n-_vAnny9t2r5Fo5zy9veVKMe2mA-3meMQHtTk0HgsFgITj5wSYFzw)  
  <sub>ChartMill, 3 hours ago</sub>  
  US stocks found their footing on Friday as a 7% drop in oil sent airline stocks up 10% and chipmakers rebounded. Still, the S&P 500 lost 3.2% for the week.
- [Buckle Up For 2027, It Will Be A Strong Year For Investors (SP500)](https://www.google.com/goto?url=CAESsAEBxCJF1_KIjuw8ovQapZepghqGM4hvNLGGJR5ZCX-IgdqLu9hDOdhYJ1nn5PUHrGGnYB8iVyDjWvpuXSi4Oi3UbVCFhMox5CuQxJH7x_hHGtPfJwqttEJNqhkXsXfuGpsrv1BgZN_smsLvSnoYM51BZaydKNUnazxwMXAVhd8xDlap8O_kq1gl3H78P2tdRB9wD7CYAZ-qhau37AF-UR62I4hF0rngW4U46modbhjdaQ&gsessionid=n-_vAnny9t2r5Fo5zy9veVKMe2mA-3meMQHtTk0HgsFgITj5wSYFzw)  
  <sub>Seeking Alpha, 13 minutes ago</sub>  
  The bull case for 2027: S&P 500 EPS is projected to grow 16.3%, with a 16.5x forward P/E below historical averages; AI capex cuts pose risk.
- [Binance Wallet Prediction Markets: Scheduled Integration Upgrade on 2026-12-14](https://www.google.com/goto?url=CAESiwEBxCJF13-axlPSxs_XQlgXTL0eJxQR_sdZ3mQdW0qtwfPUdiB9el7QQRDX5JCSVNiJId5AVPVLSzWbfQdadr987E1ZEuPyn2zVtA9fy5vvmPj6xz2yL5BNmR2ornqZx6gqgA4zBtmSg2dNh2Z1sJM2FpLUhFW2ySgRG-F1QFsT5VDqgQ7eh376wNjx&gsessionid=n-_vAnny9t2r5Fo5zy9veVKMe2mA-3meMQHtTk0HgsFgITj5wSYFzw)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. Fellow Binancians,.
- [For the third time in 32 years, a Fed rate hike and falling prices coincided in the same week. What exactly is the mark…](https://www.google.com/goto?url=CAEShAEBxCJF1xfgUHgUWYouG3yUfgS8IgDbkP9owVs2liv-f2hW_mn2xm9Gzi1GAUpse5Wc38H1bG34kHQt7432ETyEu5TGhPtd1ewqB8b4AdA2HOwqbAXgQgvsOGYSk_uukWRYZOBmx19mHuug5-ed59UXzoY3CVP3M9WL4BOCUei1cdaXUKc&gsessionid=n-_vAnny9t2r5Fo5zy9veVKMe2mA-3meMQHtTk0HgsFgITj5wSYFzw)  
  <sub>深潮TechFlow, 13 hours ago</sub>  
  Interest rate futures continue to bet on tightening, but U.S. Treasury yields and U.S. stocks have already priced in the risk of an economic slowdown.
- [The S&P 500 Looks Cheap At 7,066. Can Its Earnings Turn Into Cash? (SP500)](https://www.google.com/goto?url=CAESugEBxCJF13tQwQ7thaLSgvmO1qP_iIrsg3jQa6uAMkLqEbgZsWBjdLuNr9gD18wOVZm5uL4ONpcAssbHV6RIrBaw1zyUpzRhYLxy5cj1etSLX-ITsttgO0caND3jq_ad7Wn5tgsXongeygJDmCm8Xme_Gxfey-zeWTIu34UQoFK91uciSz1DEGeQOZ3wkjXV80ENwkihpBh6TYYyvKF_aJAelHd6ThuUd5bI_SG6tvZxwNbN2aVW3ZNeV3Y&gsessionid=n-_vAnny9t2r5Fo5zy9veVKMe2mA-3meMQHtTk0HgsFgITj5wSYFzw)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  I would buy SPY: revised S&P 500 fair value is 7960, roughly 13% above the 7066 close.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 265.47 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 269.71 (-1.6%), 50d 274.64 (-3.3%), 200d 280.09 (-5.2%); 50d below 200d
Momentum: RSI(14) 41.7 | MACD -2.306 vs signal -1.713 (histogram -0.593)
Returns: 1d +0.8% | 5d -2.2% | 1m -4.7% | 3m -6.9%
52-week range: 239.61 - 305.09 (now 39.5% of the way up)
Volatility: ATR(14) 4.88 (1.8% of price) | annualised 20d 25.2%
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
Three-year record: +13.3% a year | beta to the market 1.28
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
Weighted price target: +13.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 281.05M | fund size: 74.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2000b9d3d94f389c195695f4864ac1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.97 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 103.45 (+0.5%), 50d 103.45 (+0.5%), 200d 106.58 (-2.5%); 50d below 200d
Momentum: RSI(14) 56.4 | MACD 0.012 vs signal -0.054 (histogram 0.066)
Returns: 1d +0.2% | 5d +0.7% | 1m +0.9% | 3m -0.3%
52-week range: 101.83 - 111.72 (now 21.6% of the way up)
Volatility: ATR(14) 0.49 (0.5% of price) | annualised 20d 5.5%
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
Three-year record: +3.5% a year | beta to the market 1.23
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
Share count change: 1 week: +5.0% (1.60B) over 10d | 1 month: +4.8% (1.53B) over 30d
Shares outstanding: 323.09M | fund size: 33.59B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Can Save The S&P 500? The Answer May Surprise You (Technical Analysis) (SP500)](https://seekingalpha.com/article/4977409-what-can-save-the-s-and-p500-the-answer-may-surprise-you-technical-analysis)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  The bull case for the S&P 500: after a 3.16% weekly drop, weekly and daily selling-exhaustion signals are due next week as it approaches November's low.
- [Dow Jones Futures Rise, Anthropic Falls On OpenAI, IPO Lockup Expiry. Oracle, Micron Earnings Ahead.](https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-anthropic-meta-oracle-micron-earnings/)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures rise but the market is struggling. Anthropic fell back into a buy zone early Monday on news. Oracle, Micron earnings loom.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 212.55 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 215.81 (-1.5%), 50d 216.32 (-1.7%), 200d 210.23 (+1.1%); 50d above 200d
Momentum: RSI(14) 41.3 | MACD -0.656 vs signal -0.032 (histogram -0.625)
Returns: 1d +0.3% | 5d -2.4% | 1m -3.7% | 3m -0.7%
52-week range: 188.07 - 223.33 (now 69.4% of the way up)
Volatility: ATR(14) 3.03 (1.4% of price) | annualised 20d 19.2%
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
Three-year record: +13.5% a year | beta to the market 0.75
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
Weighted price target: -4.9% above the current prices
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
Share count change: 1 week: +5.8% (5.69B) over 10d | 1 month: +7.3% (7.08B) over 30d
Shares outstanding: 489.08M | fund size: 103.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.39 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 81.36 (+0.0%), 50d 81.36 (+0.0%), 200d 81.88 (-0.6%); 50d below 200d
Momentum: RSI(14) 51.6 | MACD -0.021 vs signal -0.027 (histogram 0.005)
Returns: 1d -0.1% | 5d +0.2% | 1m +0.3% | 3m +0.1%
52-week range: 81.05 - 83.18 (now 15.8% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.4%
Volume: 0.17x the 20-day average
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
Share count change: 1 week: -1.2% (-338.43M) over 10d | 1 month: -1.5% (-401.15M) over 30d
Shares outstanding: 332.47M | fund size: 27.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Most Biotech Stocks Are Bets on Drug Trials – Own Them Through a Fund](https://www.moneycrashers.com/biotech-stock-fund/)  
  <sub>Money Crashers, 19 hours ago</sub>  
  Most public drug and biotech companies have no product on the market, and most drugs in trials fail. Find out how to own the industry through a fund...
- [JPMorgan Picks Its ‘Top 3 Magnificent Seven Stocks’ to Buy for 2027](https://www.tipranks.com/news/jpmorgan-names-its-3-best-stocks-to-buy)  
  <sub>TipRanks, 1 hour ago</sub>  
  JPMorgan has named three Magnificent Seven stocks as its 'Best Ideas for 2027,' pointing to their growth outlook as artificial intelligence (AI) spending...
- [TrendSpider Review – Automated Chart Analysis Worth It for Swing & Day Traders](https://www.google.com/goto?url=CAESbQHEIkXXm4J80TheVPgx_1ijOjuIJMRahQCWr1rDmGNKNQ3B5QU3BTvE9IQqSbkZImZ77vLiA7AoETobF3d7dbIcssJHxqJcw9cHmfnbBrFzDa5AekGQphxXt2tG_umt_6IhxtwIUtNf1E-nr18&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>Money Crashers, 17 hours ago</sub>  
  TrendSpider draws trendlines, spots chart patterns, and tests trading rules on past prices, from $82 a month. Find out which plan fits the way you trade.
- [Walmart Stock (WMT) Flattens as Overseas Retail Fashion Business Faces $535M Fine](https://www.google.com/goto?url=CAESqAEBxCJF17_n0WmVHmzbouLRQZaGJO_HSR8iu6b3xyw3B0MeOazWjto1fJPQQ_S6JQOYNPZUSD3TI2mCqC5t30Fo9kkp1w36S8jTTX-xKmHNiL5J3XYk_606cSOJhEUvevaly6hY8lvo-TAiEovDueL9HbcTxF9JayNNU15y6K5pmZDMvFocF9e67U8r3ACVKNjoULUV0yx7FQ57xCxKa98Q071I-QZmTlE&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 2 hours ago</sub>  
  Shares in retail giant Walmart ($WMT) were flat in pre-market trading today amid reports that its Indian retail fashion website Myntra could be fined...
- [Bristol Myers Squibb Stock (BMY) Plunges after Stroke Drug Trial Falls Short](https://www.google.com/goto?url=CAESpAEBxCJF1-YLx3MXombv9v0W8lgZ5uKnG33WGd2hrfyyG7_6LZqjmXXgx7-X8bNSWVROc8LCUxBLhpg3iFhYH9rs5v6kJinnLp4V1kX1t4hqXWLwHXdJLRI2OtBeljfhZuwRid0Q0SUjQzAu4fFFiNM4uQWVI-ZdNMdnxfh9J6gEkHhadeViqzLyX_8yeDkzqxTKL_APnsNgoaLqHkbzLhkL9hXGLg&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 14 minutes ago</sub>  
  Shares in drug giant Bristol Myers Squibb ($BMY) were down 7% in pre-market trading today as it revealed disappointing results from a trial into a new...
- [Why Is Penny Stock SeaStar Medical (ICU) Up Today?](https://www.google.com/goto?url=CAESiQEBxCJF1xwjefop0IaRn-uPqhnuldOAJwEH3fG4R4RMP70ToPxnCKMmq4WSoumCRyUfxqhSHx97kshtX4dk_X3RJ3sbZ3gxgWIZKm13iMqi5H3eb7uxjTSDx1p5gpu-tw_MENMaNzKGs949zbdXdH2yTcyGUE9ygfmu_U14ZaGaye3LGkazXNjBvQ&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 25 minutes ago</sub>  
  SeaStar Medical stock rallied over 37% on Monday following an update from the FDA.
- [Cathie Wood Sells Shopify During 10% Rally as Four-Day X-Energy Nuclear Buying Tops 1 Million Shares](https://www.google.com/goto?url=CAESvgEBxCJF17kBZP3QeAgsTE_Z02fcoBrUeFjwsl-k92LUD6ISK99Nhj-eeR9y28GiPJxo7FqCO0HuNANXUoC8FTQURb55YwuoX1ZC9UzevtriAFT2apc-3Drv1AWwZwaZ5mPjEvVYpodqxQ8UIJ0Ec8LZmySv8vXbu43z9XnDVZkNkygyjQp-pY2tGEj6NbNZ8gCEREB4pvJ6Gy3ZXOSaHI2fSZzHektXsYx6mfr_6HOwpxCabyGhf1PjZmrtJyk_&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 2 hours ago</sub>  
  Cathie Wood's ARK Invest trimmed its stake in Shopify ($SHOP) during a 10.31% rally on Friday while extending a buying streak in nuclear reactor developer...
- [SoundHound AI Stock Forecast: How Much Upside Do Analysts See After a 74% YTD Decline?](https://www.google.com/goto?url=CAESrQEBxCJF11F1tjU1X10BkcpF53Fzrs63ZXBF5TV-dM3ZssKzjsq7QUWsLsR73oYnEqXw_r41gGqFgwD_ELN5qKY30vbN-vzPqtRyF-i_6Y3F4D1cTvmut7mmNInQIEZ3TkHom_jK-CVFdMVzkkl382hBs2HKnuWzssfuKsDitHMDefMEYS8508WiO1ZlByvIBGXpPRbDi_hP0yCc8ipmVuoScZrmO9_heqqjBEUYwA&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 17 minutes ago</sub>  
  Voice AI company SoundHound AI ($SOUN) stock has fallen 74% year-to-date and now trades at $2.59. The stock started 2026 at $11.75, up 10.85% from January 2...
- [Nvidia vs. Anthropic: BofA Sees 40%+ Upside in One Stock, but Warns of Hurdles Ahead](https://www.google.com/goto?url=CAESqQEBxCJF1-vKJPohc00fE4u2rBkuIKZLUppkP6FVSJsl08qcWxE9_rY_eTmnKrFA_WUzYxcEfAqro3vxHdKwkGVxF9zUa5hEv311_UXUXhS-Ljmva6ODLMQj6tu85BMXc228XDiIeF76SIVs93o75S-ZmFLiRHaw6ikc1xNYb8XHmYpBHLtrROnAcibhrHRqCR2Q6ffB8YV5CNT0os1deKCuRR9cRlZjgqOf&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 2 hours ago</sub>  
  Bank of America sees greater upside in Nvidia ($NVDA) than Anthropic ($ANT). The bank reiterated its Buy rating on Nvidia but cut its price target to $180...
- [Broadcom Stock (AVGO) Gives U.S. Chess Champion a Lift After Q4 Results](https://www.google.com/goto?url=CAESngEBxCJF183TSpAaA0lSUc7Fjg4YUDn_NyJGB_XJsQ2-jnNENm581Q-nHuIOT62UfJxn4p7zzy_L7MaumaLm6wr4caacHqiagrR9928QKeJ31iZYkDgvSpbqOhVm6QgW-6q5Q88sHrrp6u4oDt8GL3Kv4Jh12Jr-ihej4dTvh-MsiKV9lJBj9Nx4BdiKlOWMaBoEExJO5HUPyFbuRaUaew&gsessionid=z1huAHn0JgWssyAtXGgi5n03GX6E91bwVLqc9rK6o9wsYwpoSg18vw)  
  <sub>TipRanks, 1 hour ago</sub>  
  Chip maker Broadcom ($AVGO) helped Hikaru Nakamura's TipRanks investment portfolio perform better against the S&P 500 last week.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 105.00 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 104.90 (+0.1%), 50d 105.24 (-0.2%), 200d 108.02 (-2.8%); 50d below 200d
Momentum: RSI(14) 50.0 | MACD -0.194 vs signal -0.233 (histogram 0.039)
Returns: 1d +0.1% | 5d +0.6% | 1m +0.2% | 3m -0.7%
52-week range: 103.90 - 111.88 (now 13.8% of the way up)
Volatility: ATR(14) 0.39 (0.4% of price) | annualised 20d 6.1%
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
Three-year record: +3.3% a year | beta to the market 0.78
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
Share count change: 1 week: -1.8% (-256.63M) over 10d | 1 month: -2.1% (-308.54M) over 30d
Shares outstanding: 136.28M | fund size: 14.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Fed’s Kashkari Says Inflation Is “Still Way Too High” and More Rate Hikes Are Likely in 2027](https://247wallst.com/investing/2026/12/14/feds-kashkari-says-inflation-is-still-way-too-high-and-more-rate-hikes-are-likely-in-2027/)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  Minneapolis Fed President Neel Kashkari told CBS's Face the Nation on Sunday, Dec. 13, that “the bottom line is inflation is still way too high,” and added...
- [SPY, QQQ, TLT In Focus: Bond Markets Signal Potential Fed Pivot Even As Kashkari Sticks To Hawkish Stance](https://stocktwits.com/news-articles/markets/equity/gary-black-fed-rate-cuts-neel-kashkari-inflation-treasury-yields/cN5vWTLR9Cc)  
  <sub>Stocktwits, 13 hours ago</sub>  
  In a post on X on Sunday, The Future Fund's Gary Black said that slowing economic growth and fading inflation pressures could prompt the Federal Reserve to...
- [The "Backup Plan" I'm Keeping for 2027](https://www.google.com/goto?url=CAESlQEBxCJF10wcQSqZ8LFcEHqMxySFFj_pN1ndjSmp0Mruk0cG0tVFV7wOTVIES2CzSygWZWbc-I2Drt3ZheKEaEAqxGF8q8M1MGdNPWAQbUnW0P3Ysz3oYL7kAyn3ErOY90zPpPZhuifT2M9hoH2Z6oDUkTjMJtv4GHfHUPXUj9AsAvBmuW6h5W_rBOINxef-fxNxHBU02Q&gsessionid=spF4QWRIV2iVeR6kydBQO0gIToktaM3MM0Iy38-EhFanWFIz35bwqg)  
  <sub>Moomoo, 5 hours ago</sub>  
  My 2026 Takeaway: My biggest lesson this year comes down to one line: don't borrow money to invest, and don't use margin leverage. That way, at least ...
- [TLT Jan 2027 83.000 call (TLT270108C00083000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXCfaUQMJkgWPJDuWSri4riYJVGrcd27seGrm4rkiaRgIRsKjxu03vdMOfsdmgASAdcX75C5cxy4JdYG8abt7sHjobDL_8USsEOVaB7rqlZBZxmTnPmDLVWx4QlGhVy-HKmETGhO9jbMtCujKKMzP_V0Ja&gsessionid=spF4QWRIV2iVeR6kydBQO0gIToktaM3MM0Iy38-EhFanWFIz35bwqg)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Interactive Chart for TLT Jan 2027 83.000 call (TLT270108C00083000), analyze all the data with a huge range of indicators.
- [Dow, S&P 500, Nasdaq Futures Climb Overnight After Weekly Loss, Markets Await Key Inflation Data — VKTX, PFG, CCMP, ARM, FLUT Stocks In Focus](https://www.google.com/goto?url=CAEShAIBxCJF18F4KLLniasDlor-aaGBBOZ4Gicx3RtsOyFJU3gXzXh1mcZITY-qMtqnX9_lP-rLX3GsWdWy5bFBgLSUK1i8NvotdUNpyoFCvAjQ0VZMJFb1ZhsXMXq2refsMf5U1tRPt3OpZVnVNaqOl7Jw6I8GTIGRDQkKPVHCCToCmmaWU9wNrZTxVu_z8Jqx5QhO0lNPQ2Lxy_FNgtCV_jX3BSOhTReIdL96nOGzD_2YxLAPVFjKTcSdPqA7Hexv5m-mhn8SzmGpcCiNnwtKGH6jjIduPRSUsePKJr4nmftLfoZROwrwq8sHah2Hn84qA540zgCJwy2QX4INVGTkoFEB5SavsA&gsessionid=spF4QWRIV2iVeR6kydBQO0gIToktaM3MM0Iy38-EhFanWFIz35bwqg)  
  <sub>Stocktwits, 11 hours ago</sub>  
  U.S. benchmark indexes ended last week lower amid market pressures including a tech selloff and a hike in benchmark interest rates.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.89 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 80.83 (+1.3%), 50d 80.42 (+1.8%), 200d 83.50 (-1.9%); 50d below 200d
Momentum: RSI(14) 59.1 | MACD 0.198 vs signal 0.079 (histogram 0.119)
Returns: 1d +0.1% | 5d +1.6% | 1m +2.7% | 3m +1.5%
52-week range: 77.11 - 90.82 (now 34.9% of the way up)
Volatility: ATR(14) 0.76 (0.9% of price) | annualised 20d 11.9%
Volume: 0.09x the 20-day average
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
Three-year record: -0.4% a year | beta to the market 2.28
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 109.70M | fund size: 8.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold Prices Today: What Investors Need to Know About Gold’s Latest Move](https://247wallst.com/investing/2026/12/14/gold-prices-today-what-investors-need-to-know-about-golds-latest-move-2/)  
  <sub>24/7 Wall St., 12 minutes ago</sub>  
  Gold futures are pointing lower Monday morning. Spot gold has slipped to about $3,701 an ounce, down roughly $37, or about 1%, from the prior session.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.28 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 29.85 (+1.4%), 50d 29.37 (+3.1%), 200d 28.32 (+6.9%); 50d above 200d
Momentum: RSI(14) 72.5 | MACD 0.252 vs signal 0.235 (histogram 0.017)
Returns: 1d +0.4% | 5d +1.2% | 1m +2.9% | 3m +7.3%
52-week range: 26.47 - 30.28 (now 100.0% of the way up)
Volatility: ATR(14) 0.14 (0.5% of price) | annualised 20d 5.8%
Volume: 0.14x the 20-day average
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
Three-year record: +5.6% a year | beta to the market -13.21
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
Share count change: 1 week: -0.7% (-3.41M) over 7d | 1 month: -2.6% (-13.16M) over 30d
Shares outstanding: 16.08M | fund size: 487.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Looking Beyond Wall Street: 3 ETFs for a Potential European Stock Rebound](https://finance.yahoo.com/markets/world-indices/articles/looking-beyond-wall-street-3-154500069.html)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  As European stocks rally, VGK, EWG, and HEDJ offer U.S. investors distinct ways to gain European exposure, differing in cost, holdings, dividend yield,...
- [Serbia investigating deadly blast at explosives factory; sabotage not ruled out](https://seekingalpha.com/news/4681989-serbia-investigating-deadly-blast-at-explosives-factory?source=generic_rss)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Serbia investigates a deadly blast at Prva Iskra-Namenska's explosives factory that killed 14 and injured more than 1700; authorities have not ruled out...
- [(VGK) Movement Within Algorithmic Entry Frameworks](https://www.google.com/goto?url=CAESvgEBxCJF166d2VMkGEhMWT5iUFyx1_4ppRULLClRCeB1PrlPSB7ClZFJ9kYouFRUE4EBWTvETfG_AzcrqiDW-8nk7p-sUMST9Xs0yHJC0ou1TKNYQu6Vhxl_WAje01EY9tP2e82A03-QYvdJoajAT9zrOrJMds0Hpexy8oNv7JZ9JBsyXBoL0BCITFR6mOgAmUh3ofSttWWtlbMlqbImClEhem2OLqS1QWsbC-iHHUwGsA0yJPADEpR3cGFePYK2&gsessionid=PO3iPnxLY5pEDaMiNlSSkOcP5xm8UqCTB6hbh9BvGabL0dHqifZYcQ)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Price-action only: Vanguard Ftse Europe Etf (VGK) movements set the tone for institutional models. (VGK) Movement Within Algorithmic Entry Frameworks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.15 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 85.58 (-1.7%), 50d 86.67 (-2.9%), 200d 87.62 (-4.0%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -0.591 vs signal -0.463 (histogram -0.128)
Returns: 1d +0.0% | 5d -3.1% | 1m -5.3% | 3m -5.4%
52-week range: 79.18 - 93.19 (now 35.5% of the way up)
Volatility: ATR(14) 1.09 (1.3% of price) | annualised 20d 19.8%
Volume: 0.03x the 20-day average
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
Three-year record: +13.9% a year | beta to the market 0.85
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
Weighted price target: +30.2% above the current prices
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
Share count change: 1 week: -0.7% (-257.29M) over 10d | 1 month: +4.1% (1.43B) over 30d
Shares outstanding: 431.73M | fund size: 36.33B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [(VWO) Movement Within Algorithmic Entry Frameworks](https://news.stocktradersdaily.com/news_release/40/VWO_Movement_Within_Algorithmic_Entry_Frameworks_121326105002_1797220202.html)  
  <sub>Stock Traders Daily, 16 hours ago</sub>  
  Price-action only: Vanguard Ftse Emerging Markets Etf (VWO) movements set the tone for institutional models. (VWO) Movement Within Algorithmic Entry...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.08 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 53.73 (-1.2%), 50d 56.01 (-5.2%), 200d 57.90 (-8.3%); 50d below 200d
Momentum: RSI(14) 42.1 | MACD -0.704 vs signal -0.722 (histogram 0.019)
Returns: 1d +0.0% | 5d -0.7% | 1m -5.9% | 3m -10.4%
52-week range: 50.62 - 61.44 (now 22.8% of the way up)
Volatility: ATR(14) 0.96 (1.8% of price) | annualised 20d 33.6%
Volume: 0.03x the 20-day average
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
Three-year record: +12.6% a year | beta to the market 0.77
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
Weighted price target: +67.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 1.42B | fund size: 75.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF (ARGT) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/ARGT/)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  Global X MSCI Argentina ETF (ARGT) · -0.39% · -6.62% · -29.59% · -24.54% · -24.29% · 130.24% · 127.66%. Key events. Baseline.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.47 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 68.81 (+1.0%), 50d 77.11 (-9.9%), 200d 88.41 (-21.4%); 50d below 200d
Momentum: RSI(14) 42.2 | MACD -2.071 vs signal -2.698 (histogram 0.627)
Returns: 1d +0.7% | 5d +1.2% | 1m -4.3% | 3m -26.5%
52-week range: 64.56 - 102.94 (now 12.8% of the way up)
Volatility: ATR(14) 1.89 (2.7% of price) | annualised 20d 35.3%
Volume: 0.11x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.61 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +67.4% above the current prices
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
Share count change: 1 week: +0.9% (4.85M) over 7d | 1 month: -9.1% (-53.23M) over 30d
Shares outstanding: 7.67M | fund size: 532.61M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Israel’s Eisenkot seeks reset in EU relations, urges removal of sanctions proposals (EUAD)](https://seekingalpha.com/news/4681940-israel-s-eisenkot-seeks-reset-in-eu-relations-urges-removal-of-sanctions-proposals)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Israel's Gadi Eisenkot asks the EU to drop proposed sanctions in talks with Ursula von der Leyen, as his government plans to reopen its Ireland embassy.
- [The Amateur Investor: Stocks your liberal friends will hate, Part 2](https://torontosun.com/business/the-amateur-investor-stocks-your-liberal-friends-will-hate-part-2)  
  <sub>Toronto Sun, 23 hours ago</sub>  
  Horrify your progressive relatives and friends over the holidays with these lucrative stock picks. Find out more.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 112.55 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 109.34 (+2.9%), 50d 114.12 (-1.4%), 200d 121.70 (-7.5%); 50d below 200d
Momentum: RSI(14) 51.5 | MACD -0.372 vs signal -0.992 (histogram 0.619)
Returns: 1d +1.2% | 5d +1.5% | 1m -1.3% | 3m -8.2%
52-week range: 101.51 - 137.69 (now 30.5% of the way up)
Volatility: ATR(14) 2.68 (2.4% of price) | annualised 20d 38.0%
Volume: 0.11x the 20-day average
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
Three-year record: +28.5% a year | beta to the market 0.90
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
Weighted price target: +18.1% above the current prices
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
Shares outstanding: 2.55M | fund size: 287.00M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Greece ETF (GREK) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/GREK/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest Global X MSCI Greece ETF (GREK) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.74 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 41.34 (-3.9%), 50d 42.86 (-7.3%), 200d 41.03 (-3.1%); 50d above 200d
Momentum: RSI(14) 37.4 | MACD -0.814 vs signal -0.670 (histogram -0.145)
Returns: 1d +0.7% | 5d -5.6% | 1m -9.6% | 3m -11.4%
52-week range: 34.27 - 45.76 (now 47.6% of the way up)
Volatility: ATR(14) 0.82 (2.1% of price) | annualised 20d 34.2%
Volume: 0.06x the 20-day average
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
Three-year record: +26.5% a year | beta to the market 0.89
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
Weighted price target: +15.4% above the current prices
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
Share count change: 1 week: +4.8% (58.01M) over 7d | 1 month: +36.5% (341.04M) over 30d
Shares outstanding: 32.10M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.03 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 27.90 (-3.1%), 50d 28.60 (-5.5%), 200d 28.88 (-6.4%); 50d below 200d
Momentum: RSI(14) 33.4 | MACD -0.263 vs signal -0.197 (histogram -0.066)
Returns: 1d -1.3% | 5d -5.6% | 1m -7.4% | 3m -6.4%
52-week range: 25.58 - 30.43 (now 30.0% of the way up)
Volatility: ATR(14) 0.40 (1.5% of price) | annualised 20d 21.7%
Volume: 0.07x the 20-day average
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
Three-year record: +10.0% a year | beta to the market 0.96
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
Share count change: 1 week: -0.9% (-11.04M) over 10d | 1 month: +4.4% (50.26M) over 30d
Shares outstanding: 44.31M | fund size: 1.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Canada, India finalize landmark trade deal with tariff cuts and market access](https://seekingalpha.com/news/4681988-canada-india-finalize-landmark-trade-deal-with-tariff-cuts-and-market-access)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Canada and India finalize a CEPA that would cut barriers on over 95% of trade and is expected to support a C$70B bilateral trade goal by 2030.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.83 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 57.62 (-1.4%), 50d 59.20 (-4.0%), 200d 58.70 (-3.2%); 50d above 200d
Momentum: RSI(14) 39.5 | MACD -0.473 vs signal -0.466 (histogram -0.008)
Returns: 1d -0.3% | 5d -2.8% | 1m -5.5% | 3m -5.7%
52-week range: 52.81 - 62.64 (now 40.9% of the way up)
Volatility: ATR(14) 0.88 (1.5% of price) | annualised 20d 22.5%
Volume: 0.02x the 20-day average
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
Three-year record: +19.7% a year | beta to the market 0.71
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
Weighted price target: +12.0% above the current prices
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
Share count change: 1 week: +1.3% (100.47M) over 10d | 1 month: +5.8% (411.23M) over 30d
Shares outstanding: 132.95M | fund size: 7.56B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.04 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 50.83 (-1.6%), 50d 51.25 (-2.4%), 200d 51.28 (-2.4%); 50d below 200d
Momentum: RSI(14) 41.0 | MACD -0.220 vs signal -0.125 (histogram -0.095)
Returns: 1d +0.0% | 5d -3.4% | 1m -4.9% | 3m -2.4%
52-week range: 46.79 - 54.72 (now 41.0% of the way up)
Volatility: ATR(14) 0.74 (1.5% of price) | annualised 20d 23.5%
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
Three-year record: +13.5% a year | beta to the market 1.10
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
Weighted price target: +6.5% above the current prices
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
Share count change: 1 week: +32.8% (353.32M) over 10d | 1 month: +38.1% (395.38M) over 30d
Shares outstanding: 28.62M | fund size: 1.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Looking Beyond Wall Street: 3 ETFs for a Potential European Stock Rebound](https://www.marketbeat.com/articles/looking-beyond-wall-street-3-etfs-for-a-potential-european-stock-rebound/)  
  <sub>MarketBeat, 23 hours ago</sub>  
  As European stocks rally, VGK, EWG, and HEDJ offer U.S. investors distinct ways to gain European exposure, differing in cost, holdings, dividend yield,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.58 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 40.43 (-2.1%), 50d 41.24 (-4.0%), 200d 41.86 (-5.5%); 50d below 200d
Momentum: RSI(14) 38.0 | MACD -0.457 vs signal -0.390 (histogram -0.067)
Returns: 1d +0.4% | 5d -3.1% | 1m -7.6% | 3m -6.9%
52-week range: 38.08 - 44.59 (now 23.0% of the way up)
Volatility: ATR(14) 0.59 (1.5% of price) | annualised 20d 21.6%
Volume: 0.03x the 20-day average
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
Three-year record: +13.0% a year | beta to the market 0.90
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
Weighted price target: +23.7% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Greece ETF (GREK) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/GREK/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest Global X MSCI Greece ETF (GREK) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.72 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 55.57 (-1.5%), 50d 56.28 (-2.8%), 200d 58.17 (-5.9%); 50d below 200d
Momentum: RSI(14) 42.5 | MACD -0.454 vs signal -0.404 (histogram -0.049)
Returns: 1d +0.4% | 5d -2.2% | 1m -6.1% | 3m -9.9%
52-week range: 50.70 - 63.35 (now 31.8% of the way up)
Volatility: ATR(14) 0.86 (1.6% of price) | annualised 20d 23.0%
Volume: 3.33x the 20-day average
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
Three-year record: +21.8% a year | beta to the market 0.89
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
Weighted price target: +21.2% above the current prices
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
Share count change: 1 week: -12.2% (-143.76M) over 10d | 1 month: -6.4% (-70.16M) over 30d
Shares outstanding: 18.90M | fund size: 1.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Asian stocks rebound on tech recovery and lower oil ahead of Trump–Xi meeting](https://seekingalpha.com/news/4681962-asian-stocks-rebound-on-tech-recovery-and-lower-oil-ahead-of-trumpxi-meeting)  
  <sub>Seeking Alpha, 8 hours ago</sub>  
  Asian markets mostly rose on Monday as a rebound in tech stocks and lower crude oil prices offset worries over interest rates and AI valuations,...
- [Binance Wallet Prediction Markets: Scheduled Integration Upgrade on 2026-12-14](https://www.binance.com/en/support/announcement/19175c901b7049cb910a06f9865f6f72)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. Fellow Binancians,.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 87.41 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 88.63 (-1.4%), 50d 92.11 (-5.1%), 200d 91.90 (-4.9%); 50d above 200d
Momentum: RSI(14) 41.1 | MACD -0.918 vs signal -0.913 (histogram -0.005)
Returns: 1d +0.2% | 5d -2.3% | 1m -4.4% | 3m -9.8%
52-week range: 79.74 - 99.32 (now 39.2% of the way up)
Volatility: ATR(14) 1.54 (1.8% of price) | annualised 20d 29.0%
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
Three-year record: +14.7% a year | beta to the market 0.88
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.64 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.2% above the current prices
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
Share count change: 1 week: +3.0% (676.25M) over 10d | 1 month: +3.2% (716.13M) over 30d
Shares outstanding: 267.33M | fund size: 23.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.49 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 63.19 (-2.7%), 50d 62.99 (-2.4%), 200d 61.95 (-0.7%); 50d above 200d
Momentum: RSI(14) 37.6 | MACD -0.370 vs signal -0.077 (histogram -0.293)
Returns: 1d -0.1% | 5d -3.6% | 1m -5.2% | 3m +2.1%
52-week range: 56.31 - 66.56 (now 50.6% of the way up)
Volatility: ATR(14) 0.77 (1.3% of price) | annualised 20d 17.2%
Volume: 0.04x the 20-day average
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
Three-year record: +12.2% a year | beta to the market 0.79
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
Weighted price target: +4.4% above the current prices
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.19 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 60.90 (-1.2%), 50d 63.52 (-5.2%), 200d 65.01 (-7.4%); 50d below 200d
Momentum: RSI(14) 41.5 | MACD -0.957 vs signal -0.995 (histogram 0.039)
Returns: 1d +0.7% | 5d -2.1% | 1m -7.3% | 3m -9.2%
52-week range: 55.33 - 71.61 (now 29.9% of the way up)
Volatility: ATR(14) 1.05 (1.7% of price) | annualised 20d 29.6%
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
Three-year record: +14.8% a year | beta to the market 1.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +55.0% above the current prices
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
Shares outstanding: 5.55M | fund size: 334.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Greece ETF (GREK) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/GREK/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest Global X MSCI Greece ETF (GREK) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.52 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 56.98 (-2.6%), 50d 57.70 (-3.8%), 200d 58.16 (-4.5%); 50d below 200d
Momentum: RSI(14) 38.2 | MACD -0.548 vs signal -0.398 (histogram -0.150)
Returns: 1d +0.2% | 5d -3.6% | 1m -6.9% | 3m -9.1%
52-week range: 51.63 - 63.23 (now 33.5% of the way up)
Volatility: ATR(14) 0.88 (1.6% of price) | annualised 20d 21.0%
Volume: 0.03x the 20-day average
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
Three-year record: +25.9% a year | beta to the market 0.80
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
Weighted price target: +14.7% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Binance Will Support the Capital Gains Distribution of iShares MSCI South Korea ETF (EWY), iShares MSCI Taiwan ETF (EWT), iShares Future AI & Tech ETF (ARTY) via bStocks](https://www.binance.com/en/support/announcement/detail/2f624db7b7af45299cc9701ff3697719)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. bStocks are offered through an Approved...
- [Binance Wallet Prediction Markets: Scheduled Integration Upgrade on 2026-12-14](https://www.binance.com/en/support/announcement/19175c901b7049cb910a06f9865f6f72)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. Fellow Binancians,.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 82.98 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 86.85 (-4.5%), 50d 97.77 (-15.1%), 200d 96.14 (-13.7%); 50d above 200d
Momentum: RSI(14) 41.2 | MACD -3.433 vs signal -3.454 (histogram 0.021)
Returns: 1d +0.7% | 5d -2.2% | 1m -14.7% | 3m -22.2%
52-week range: 60.03 - 118.00 (now 39.6% of the way up)
Volatility: ATR(14) 4.24 (5.1% of price) | annualised 20d 95.4%
Volume: 0.23x the 20-day average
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
Three-year record: +27.1% a year | beta to the market 1.42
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
Weighted price target: +72.8% above the current prices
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
Share count change: 1 week: -13.2% (-1.32B) over 10d | 1 month: -9.8% (-943.59M) over 30d
Shares outstanding: 104.51M | fund size: 8.67B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 Calls For The Bank of England's December Meeting](https://seekingalpha.com/article/4977621-3-calls-bank-england-december-meeting)  
  <sub>Seeking Alpha, 51 minutes ago</sub>  
  That every member voted for a rate hike in November surprised many, but this time the committee is likely more divided.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.31 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 46.70 (-0.8%), 50d 47.13 (-1.7%), 200d 47.02 (-1.5%); 50d above 200d
Momentum: RSI(14) 43.3 | MACD -0.064 vs signal -0.042 (histogram -0.021)
Returns: 1d -0.0% | 5d -3.0% | 1m -3.0% | 3m -3.1%
52-week range: 42.73 - 49.39 (now 53.8% of the way up)
Volatility: ATR(14) 0.60 (1.3% of price) | annualised 20d 19.2%
Volume: 0.06x the 20-day average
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
Three-year record: +16.9% a year | beta to the market 0.68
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
Weighted price target: +19.0% above the current prices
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
Share count change: 1 week: -3.6% (-133.22M) over 10d | 1 month: -1.0% (-37.67M) over 30d
Shares outstanding: 77.29M | fund size: 3.58B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 70.20 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 72.86 (-3.7%), 50d 74.06 (-5.2%), 200d 75.53 (-7.1%); 50d below 200d
Momentum: RSI(14) 34.6 | MACD -1.094 vs signal -0.761 (histogram -0.333)
Returns: 1d -0.1% | 5d -2.6% | 1m -9.6% | 3m -5.2%
52-week range: 67.45 - 81.23 (now 20.0% of the way up)
Volatility: ATR(14) 1.40 (2.0% of price) | annualised 20d 24.1%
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
Three-year record: +6.9% a year | beta to the market 0.86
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
Weighted price target: +18.6% above the current prices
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

- [1 BTC to EWY - Bitcoin to iShares MSCI South Korea ETF - B Live Exchange Rate](https://www.bleap.finance/converter/btc-to-ishares-msci-south-korea-etf-b)  
  <sub>Bleap, 2 hours ago</sub>  
  Check the live rate for 1 BTC to EWY. Convert Bitcoin to iShares MSCI South Korea ETF - B with Bleap, see how much EWY you'll get, and trade with zero fees...
- [Binance Will Support the Capital Gains Distribution of iShares MSCI South Korea ETF (EWY), iShares MSCI Taiwan ETF (EWT), iShares Future AI & Tech ETF (ARTY) via bStocks](https://www.binance.com/en/support/announcement/detail/2f624db7b7af45299cc9701ff3697719)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. bStocks are offered through an Approved...
- [The Kospi Is Down 44%, and South Korea’s President Is Pitching It on CNBC](https://www.google.com/goto?url=CAES0QEBxCJF19_r1JH_PzLRPX3hz0mKo0Ng79Ex4fSedwXWohlS7_t1jAaEFcioscfBd_S2CzFElFWSmrZ981o_GEBLoGu6ERLCcLhplnvlzLVNLcOjFrQY1JGVfOzdnjucxTMReCl9r3KQ_6ibXCFLWijTK4KdxwHJFwPskPmHYGA53-CLzMb-vn4KhPU5mJC5urA2_VjcltgnAc1KKZRMfeAwlJvYltfs_IEOS0bcuPLZiCFDUvqcziV7EDsydQY5ywyXweW_Kgn_OirW8N6HiJg-VA&gsessionid=Iq9tBQ2ufTOUaakvApq6JCZ0BkvACchs0y7Ffu2r587zvvtEJVSizg)  
  <sub>24/7 Wall St., 3 hours ago</sub>  
  South Korean President Lee Jae Myung told CNBC that “now may be the cheapest time to buy” Korean stocks. Lisa Kim recorded the interview on Dec.
- [On-chain stock futures: South Korea ETF trades 3.96% below cash close](https://www.google.com/goto?url=CAESaQHEIkXXGoWzeQmmKkJ-zPollA7wUoZ12U1X4s12rJMqD1l4VABjzUl8h_9afp2D4XUiPr68YxhzTjyAnMqwExQODsM3tWJX80ovaLXEmMZRUo8FmxuIIO2uRvq1LuobJd933eLtKKzdKg&gsessionid=Iq9tBQ2ufTOUaakvApq6JCZ0BkvACchs0y7Ffu2r587zvvtEJVSizg)  
  <sub>www.tokenpost.com, 3 hours ago</sub>  
  The South Korea ETF contract traded 3.96% below its last cash close as U.S. markets remained shut. Nasdaq 100 led 24-hour volume on Hyperliquid's xyz...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 143.96 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 140.70 (+2.3%), 50d 150.71 (-4.5%), 200d 164.82 (-12.7%); 50d below 200d
Momentum: RSI(14) 48.9 | MACD -0.813 vs signal -1.908 (histogram 1.095)
Returns: 1d +1.1% | 5d -0.1% | 1m -1.0% | 3m -18.4%
52-week range: 88.58 - 219.20 (now 42.4% of the way up)
Volatility: ATR(14) 6.35 (4.4% of price) | annualised 20d 71.0%
Volume: 0.14x the 20-day average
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
Three-year record: +34.6% a year | beta to the market 2.70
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
Share count change: 1 week: -3.4% (-755.83M) over 10d | 1 month: -7.1% (-1.64B) over 30d
Shares outstanding: 148.30M | fund size: 21.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EPU: Copper Hits Twice, Directly And Through The Sol (NYSEARCA:EPU)](https://seekingalpha.com/article/4977466-epu-copper-hits-twice-directly-and-through-the-sol)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  iShares MSCI Peru and Global Exposure ETF (EPU) offers rare pure-play Peru exposure, but copper sensitivity and above-average valuation argue against buying...
- [Binance Wallet Prediction Markets: Scheduled Integration Upgrade on 2026-12-14](https://www.binance.com/en/support/announcement/19175c901b7049cb910a06f9865f6f72)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. Fellow Binancians,.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.02 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 30.79 (-2.5%), 50d 34.86 (-13.9%), 200d 36.26 (-17.2%); 50d below 200d
Momentum: RSI(14) 38.6 | MACD -0.894 vs signal -1.009 (histogram 0.114)
Returns: 1d -0.7% | 5d -3.2% | 1m -5.5% | 3m -20.5%
52-week range: 28.54 - 43.54 (now 9.9% of the way up)
Volatility: ATR(14) 0.94 (3.1% of price) | annualised 20d 48.5%
Volume: 0.12x the 20-day average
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
Three-year record: +2.2% a year | beta to the market 0.76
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
Weighted price target: +36.8% above the current prices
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
Shares outstanding: 200.55M | fund size: 6.02B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [JPMorgan ETFs (Ireland) ICAV - Japan Research Enhanced Index Equity Active UCITS ETF USD (acc) (JREJ.F)](https://au.finance.yahoo.com/quote/JREJ.F/seasonality/)  
  <sub>Yahoo Finance Australia, 20 hours ago</sub>  
  JPMorgan ETFs (Ireland) ICAV - Japan Research Enhanced Index Equity Active UCITS ETF USD (acc) (JREJ.F) seasonal returns chart provides the mean and median...
- [Global X MSCI Greece ETF (GREK) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/GREK/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest Global X MSCI Greece ETF (GREK) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [iShares MSCI EMU Screened UCITS ETF EUR (Acc) (SLMA.SW) holdings](https://www.google.com/goto?url=CAEScAHEIkXXq97KrJq7_OcMMc_-PtJEDzILBaUzKVyYQQI4_H8SXbazsHOWpl7ezkI2P7hJmKm5SvkFPZrWpYR-tkbyhPwxeJKFfrTybu5hXctePpnZ-lbb7L3WHDQ-N5cJZ3vlbK0dAlRS8aquXs7LfKI&gsessionid=CSr1d4zItA61tRJhc7O-Yfiwv5v4kWLysbh8Y1K6bpVVs9oWZb-6rg)  
  <sub>Yahoo Finance Australia, 13 hours ago</sub>  
  Category, --. Fund family, BlackRock Asset Management Ireland - ETF. Net assets, 2.09B. YTD daily total return, --. Yield, 0.00%.
- [UBS Factor MSCI USA Prime Value Screened UCITS ETF hEUR acc (UPVLE.SW) Seasonal returns chart](https://www.google.com/goto?url=CAESdAHEIkXXNNE4yq4C0FyFOHAasEJz51IdeLckWCuyKtpuChOUk1lRgpXlfZEzH6jAW6vGbRWgFtKgzilmN-VYTDBNRvyyTXJAwlAl9qHHz9oy0bkOwTc0s1sVvA5fU8jxTxOrNPGYKM2KwYaJy0jF6EqW0eyU&gsessionid=CSr1d4zItA61tRJhc7O-Yfiwv5v4kWLysbh8Y1K6bpVVs9oWZb-6rg)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  UBS Factor MSCI USA Prime Value Screened UCITS ETF hEUR acc (UPVLE.SW) seasonal returns chart provides the mean and median returns by month to inform your...
- [POWSHS GLOB WAT EUR (3567581.IR) Seasonal returns chart](https://www.google.com/goto?url=CAESdgHEIkXX-nBZFnt2PUsCyufckgGU8aKipx7lG-XVSPusDqnk7K5k4_DkYXln-tEzueXb4CoPzqCuoZswDMoq4mSXwshoArryHbHlczEVesTgRcsvaNDTpN36ndcklgVBSH7JIVFyHc6XF8wbRSLWRiTbieQnW0A&gsessionid=CSr1d4zItA61tRJhc7O-Yfiwv5v4kWLysbh8Y1K6bpVVs9oWZb-6rg)  
  <sub>Yahoo Finance Australia, 12 hours ago</sub>  
  Seasonality data is currently unavailable for 3567581.IR. Related tickers. SOXX iShares Semiconductor ETF. 133.81 +4.36%.
- [UBS Core BBG US Treasury 1-3 UCITS ETF USD dis (UEFF.F) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXz_iH1OUCNKGEQ1eM2B0zdd-WTThor9nBSqurErVrJErUTc_6A5og6PwDBdTSTStVpyOd4ix9OBEJiXpXn_UAE293EQknc7ZZnYJeRqTh1MOxfuc9OaTKfMRzQUoNEA_j5J-GLM8n9JnlqUm0PQ&gsessionid=CSr1d4zItA61tRJhc7O-Yfiwv5v4kWLysbh8Y1K6bpVVs9oWZb-6rg)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  UBS Core BBG US Treasury 1-3 UCITS ETF USD dis (UEFF.F). 22.14 -0.04 (-0.19%). At close: 30 June at 3:11:24 pm GMT+2...
- [Amova-StraitsTrading Asia ex Japan REIT Index ETF (CFA.SI) stock price, news, quote and history](https://www.google.com/goto?url=CAESZgHEIkXXqUbMUKmZV8wddobvmkmi-z3i21voYRAxics43e6SAVeMEyhNPPoddMSDejNCNzBwbQ4zzmvXab0Oi-9SjmfxTzYkMR0TEw_7DCE-XQshUWTzSyFvL4NBsB7tSxvW34DBsQ&gsessionid=CSr1d4zItA61tRJhc7O-Yfiwv5v4kWLysbh8Y1K6bpVVs9oWZb-6rg)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  Find the latest Amova-StraitsTrading Asia ex Japan REIT Index ETF (CFA.SI) stock quote, history, news and other vital information to help you with your...
- [BetaShares S&P/ASX Australian Technology ETF (ATEC.AX) stock price, news, quote and history](https://www.google.com/goto?url=CAESZwHEIkXXCwzqS3ibUyfR96MPldeUTbcoQtgMjMv_3rVauJNeZ4t2dkZRniMLehxUMugalZ2XvVdmf1llMCS_v3C1Idkvc-FVuu09d0Vvf59OXTERZfEPnQPiOTol0-XtPQDF2MCdt0U&gsessionid=CSr1d4zItA61tRJhc7O-Yfiwv5v4kWLysbh8Y1K6bpVVs9oWZb-6rg)  
  <sub>Yahoo Finance Australia, 13 hours ago</sub>  
  Find the latest BetaShares S&P/ASX Australian Technology ETF (ATEC.AX) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.62 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 60.42 (-1.3%), 50d 62.90 (-5.2%), 200d 66.47 (-10.3%); 50d below 200d
Momentum: RSI(14) 42.5 | MACD -0.742 vs signal -0.845 (histogram 0.104)
Returns: 1d -1.6% | 5d -3.1% | 1m -8.8% | 3m -13.5%
52-week range: 56.26 - 81.60 (now 13.2% of the way up)
Volatility: ATR(14) 1.52 (2.6% of price) | annualised 20d 40.6%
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
Three-year record: +22.1% a year | beta to the market 1.15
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
Weighted price target: +30.3% above the current prices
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
Shares outstanding: 7.90M | fund size: 470.97M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What Does the VanEck Gold Miners ETF's Listed 17.28% Distribution Yield Mean for Investors (ASX:GDX)?](https://kalkine.com.au/news/dividend-stocks/what-does-the-vaneck-gold-miners-etfs-listed-1728-distribution-yield-mean-for-investors-asxgdx)  
  <sub>Kalkine, 3 hours ago</sub>  
  What Does the VanEck Gold Miners ETF's Listed 17.28% Distribution Yield Mean for Investors (ASX:GDX)?
- [Gold ETF vs Gold Mining Stocks: What Drives Returns?](https://www.markets.com/education-centre/gold-etf-vs-gold-mining-stocks)  
  <sub>Markets.com, 23 hours ago</sub>  
  Compare gold ETFs, gold mining stocks and physical gold. See how they performed in 2026 and what drives their returns, costs and risks.
- [VanEck Gold Miners ETF (ASX:GDX): ASX Listed Gold Miners Fund Absorbs Bullion's Retreat](https://www.google.com/goto?url=CAEStAEBxCJF15xpxX6PqC59lsyJwge0obOZovSxXAtS5VUE3bdv5Hn7yFVKN-_PFAdpZ-d54bw2UYzxakCnNmxrS7DBupzn0n8mbXee5HGb6bANx3uygQqQS6kkPFDMsC32VoaATlJs1qpqI1gZCbkW_bxfmLs6B9E5z2vm4s7OJ9Q8uNG3a1P1IvYzqL29HstGExTMfJ7CwiyTgNe9OQMynsXxGJWLTJ3RL0rcZSO-wQtz8av0uzk&gsessionid=BdO05QQDET_2jEu-ITytDVFcFuoOwO5nPx5B9g3uo2kt62CrgsfQEQ)  
  <sub>Kalkine Media, 13 hours ago</sub>  
  VanEck Gold Miners ETF (ASX:GDX) is in focus after gold producers led Friday's retreat on a stronger US dollar and rate bets.
- [Are These 3 Gold and Silver Mining ETFs Worth Buying After the 2026 Sell-Off?](https://www.google.com/goto?url=CAESmgEBxCJF1_BR3hqTWaVGIBxXGXxgA2OmkmHfYejUHecIz8L5NvJu5ABsiUSgXtEvcwZGCA73IUc4ca1gAs67LNWNWT0RIUtXGkN-9HDy3ddw5cRd6l82vraYv8hbe1r2iSvwY5YMoYcawtovlzRh9e5kOHp4S0o23ye6S3o7CoacpMQ3_5cBlw2KtoARkWlwBWOudC_GcX3gRdT2&gsessionid=BdO05QQDET_2jEu-ITytDVFcFuoOwO5nPx5B9g3uo2kt62CrgsfQEQ)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Amid Fed rate moves and a tough year for gold and silver prices, GDX, GDXJ, and SIL offer mining-stock ETF options with differing concentration and risk...
- [Gold Prices Today: What Investors Need to Know About Gold’s Latest Move](https://www.google.com/goto?url=CAESrgEBxCJF1w1xftjccnt31mwoxM9vxcr_fQKamGnDDNYrwoae4OoG8OtAfyQ1hUC99ggFcihhqiLPPKmpRpLG1VsuL2wd6jCMRIxvlxjLXkOnG_6W2vSPq7dZbdNg4guih3STi076FgnLRoIpY-yqsYxG_8o5aRPTuovdl2Y5xlxKpjS02QHNU0hNvkPL2G8cc3xG8GDyUypRigZI_3Y_XOR7sHLQc06avwZuN8GXAcg&gsessionid=BdO05QQDET_2jEu-ITytDVFcFuoOwO5nPx5B9g3uo2kt62CrgsfQEQ)  
  <sub>24/7 Wall St., 16 minutes ago</sub>  
  Gold futures are pointing lower Monday morning. Spot gold has slipped to about $3,701 an ounce, down roughly $37, or about 1%, from the prior session.
- [Precious Metals Royalty And Streaming Companies - November 2026 Report](https://www.google.com/goto?url=CAESqAEBxCJF15qduCxJSXg85fFS5E3r_t3O8EDWviIC8hK5UBTBwERlx9DrjeRYk2gN7OH929sfOXomnZZlNJXJtsPlaoE7zDL_WNhLFMHAu_uoZ4s3VPGzJBm8XVEG91OQtRiyoDE3kiSfVlsmgH5Vha80QgseVNX-S2rms2r6Em0x1BGIAXTeigV8zyTQiw09Efly_-KRL3WTN2UlDtDxz_c_WLgBNdOZ-7s&gsessionid=BdO05QQDET_2jEu-ITytDVFcFuoOwO5nPx5B9g3uo2kt62CrgsfQEQ)  
  <sub>Seeking Alpha, 13 hours ago</sub>  
  The Precious Metals R&S Index increased by 12.14% in November, and the Precious Metals R&S Equally Weighted Index declined by 2.52%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 77.16 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 77.65 (-0.6%), 50d 81.86 (-5.8%), 200d 87.02 (-11.3%); 50d below 200d
Momentum: RSI(14) 45.0 | MACD -0.509 vs signal -0.851 (histogram 0.343)
Returns: 1d -2.2% | 5d -6.1% | 1m -5.7% | 3m -18.0%
52-week range: 68.40 - 115.84 (now 18.5% of the way up)
Volatility: ATR(14) 3.36 (4.4% of price) | annualised 20d 60.2%
Volume: 0.07x the 20-day average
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
Three-year record: +40.3% a year | beta to the market 0.94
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
Weighted price target: +25.3% above the current prices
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
Share count change: 1 week: +3.1% (723.60M) over 7d | 1 month: +13.7% (2.91B) over 30d
Shares outstanding: 311.91M | fund size: 24.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Oracle, Micron And Anthropic Test AI Stocks This Week (IGV)](https://seekingalpha.com/article/4977582-oracle-micron-and-anthropic-test-ai-stocks-this-week)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  I would hold core AI positions but defer new purchases until after December 18, as Anthropic, PBC (ANT) unlocks threaten to overwhelm index buying.
- [What's Going On With Oracle Stock Monday?](https://www.benzinga.com/markets/tech/26/12/64113396/whats-going-on-with-oracle-stock-monday-5)  
  <sub>Benzinga, 1 hour ago</sub>  
  Oracle stock faces a crucial earnings test as mounting debt, AI spending and OpenAI exposure fuel investor concerns.
- [Oracle, Micron Results, Anthropic IPO Lockup Expiry To Keep Tech Investors Busy As Holidays Approach](https://www.google.com/goto?url=CAESnwEBxCJF12krM97k76OA9G15HSMzVXVtoRgcJW_qDT1XtAtEiN_XQcDCdK_pb8IocgM3snsqPZkiPy-80PEhcCO211kAdCOMMvylOOk2hUfAxpPz0if2DIbAx41hHds6IfgratW_wauiQ2Cjz3E8M6G78WI2egTWFdumsvjLKLkowyqGDhUY8UOlsNG7K6v7rEQB939398-S-JbijBo4S6Y&gsessionid=agWuJhen9Fiv5JZRLyadXFMVXJAiv7Ao6ZpNzU-H_6D312UCcOhtuQ)  
  <sub>Yahoo Finance, 7 hours ago</sub>  
  Analysts expect Oracle to report a 33% rise in Q2 sales; commentary around the OpenAI contract will be closely watched. They expect Micron's Q1 revenue to...
- [Binance Wallet Prediction Markets: Scheduled Integration Upgrade on 2026-12-14](https://www.google.com/goto?url=CAESiwEBxCJF1-KRp4Q5AVaSojwt841vxIfJH2GndvWdVH85w2VFMSwc5UGX30f9JBdpnzU5N3U9BANrn1WS9HLvxUkhLDXnhhWF2sXcx4-LRdjQGuD7AunRr-rJDjORY6gtVgNhYgOei0p6h3EEXzlaH7VRMAaVWv7zVgIBr_pvtzFi8IXA_bexzSFnoAuj&gsessionid=agWuJhen9Fiv5JZRLyadXFMVXJAiv7Ao6ZpNzU-H_6D312UCcOhtuQ)  
  <sub>Binance, 12 hours ago</sub>  
  This is a general announcement. Products and services referred to here may not be available in your region. Fellow Binancians,.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 99.09 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 98.06 (+1.0%), 50d 103.18 (-4.0%), 200d 95.71 (+3.5%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD -0.731 vs signal -1.042 (histogram 0.311)
Returns: 1d +2.1% | 5d +0.3% | 1m -2.3% | 3m -6.1%
52-week range: 74.67 - 112.67 (now 64.3% of the way up)
Volatility: ATR(14) 3.16 (3.2% of price) | annualised 20d 37.9%
Volume: 0.61x the 20-day average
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
Three-year record: +6.9% a year | beta to the market 1.15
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
Weighted price target: +31.5% above the current prices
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
Shares outstanding: 12.50M | fund size: 1.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Canada, India finalize landmark trade deal with tariff cuts and market access](https://seekingalpha.com/news/4681988-canada-india-finalize-landmark-trade-deal-with-tariff-cuts-and-market-access)  
  <sub>4 hours ago</sub>  
  Canada and India finalize a CEPA that would cut barriers on over 95% of trade and is expected to support a C$70B bilateral trade goal by 2030..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.33 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 52.67 (+1.2%), 50d 49.96 (+6.7%), 200d 49.08 (+8.7%); 50d above 200d
Momentum: RSI(14) 63.0 | MACD 0.815 vs signal 0.941 (histogram -0.126)
Returns: 1d +0.0% | 5d +0.7% | 1m +3.4% | 3m +12.1%
52-week range: 45.42 - 54.56 (now 86.5% of the way up)
Volatility: ATR(14) 0.57 (1.1% of price) | annualised 20d 15.1%
Volume: 0.09x the 20-day average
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
Three-year record: +4.1% a year | beta to the market 0.45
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
Share count change: 1 week: +0.3% (19.43M) over 7d | 1 month: +28.2% (1.71B) over 30d
Shares outstanding: 145.44M | fund size: 7.76B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Serbia investigating deadly blast at explosives factory; sabotage not ruled out](https://seekingalpha.com/news/4681989-serbia-investigating-deadly-blast-at-explosives-factory?source=generic_rss)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Serbia investigates a deadly blast at Prva Iskra-Namenska's explosives factory that killed 14 and injured more than 1700; authorities have not ruled out...
- [What's Going On With Boeing Stock Monday? - GE Aerospace (NYSE:GE), Boeing (NYSE:BA)](https://www.benzinga.com/markets/large-cap/26/12/64108361/boeings-777x-hits-new-snag-as-ge-engine-seal-fix-fails-validation)  
  <sub>Benzinga, 5 hours ago</sub>  
  GE's 777X engine seal fix fails validation testing, adding risk to Boeing's 2027 delivery timeline and cash flow outlook.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.84 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 70.94 (+2.7%), 50d 70.17 (+3.8%), 200d 75.13 (-3.0%); 50d below 200d
Momentum: RSI(14) 55.4 | MACD 0.834 vs signal 0.613 (histogram 0.221)
Returns: 1d -0.7% | 5d +1.3% | 1m +1.6% | 3m +2.1%
52-week range: 66.17 - 84.41 (now 36.6% of the way up)
Volatility: ATR(14) 1.57 (2.2% of price) | annualised 20d 27.5%
Volume: 0.05x the 20-day average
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
Three-year record: +22.1% a year | beta to the market 0.99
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
Weighted price target: +16.0% above the current prices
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
Share count change: 1 week: +1.9% (218.87M) over 7d | 1 month: -4.3% (-533.86M) over 30d
Shares outstanding: 161.52M | fund size: 11.77B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.94 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 81.76 (-2.2%), 50d 81.50 (-1.9%), 200d 82.11 (-2.6%); 50d below 200d
Momentum: RSI(14) 43.2 | MACD -0.439 vs signal -0.045 (histogram -0.394)
Returns: 1d +0.1% | 5d -2.8% | 1m -4.3% | 3m -2.3%
52-week range: 72.18 - 90.01 (now 43.5% of the way up)
Volatility: ATR(14) 1.68 (2.1% of price) | annualised 20d 25.0%
Volume: 0.03x the 20-day average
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
Three-year record: +8.8% a year | beta to the market 1.13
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
Weighted price target: +25.4% above the current prices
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
Share count change: 1 week: +4.7% (90.39M) over 10d | 1 month: +6.4% (121.51M) over 30d
Shares outstanding: 25.44M | fund size: 2.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Banks Are on a Record Losing Streak. Here’s What That’s Meant for the S&P 500](https://pro.thestreet.com/trade-ideas/banks-are-on-a-record-losing-streak-heres-what-thats-meant-for-the-sp-500)  
  <sub>RealMoney Pro, 2 hours ago</sub>  
  As mentioned in Friday's evening update, regional banks ended last week on a 10-day losing streak, the longest since the SPDR S&P Regional Banking ETF (KRE)...
- [US bank stock ETFs fall 10 sessions in a row, their longest losing streak](https://mlq.ai/news/us-bank-stock-etfs-fall-10-sessions-in-a-row-their-longest-losing-streak/)  
  <sub>MLQ.ai, 17 hours ago</sub>  
  The State Street SPDR S&P Bank ETF (KBE) closed lower for a 10th straight session on Friday, Dec. 11, at $57.79, down from $64.57 on Nov.
- [US Bank Stocks Slide Into a Bear Market as Investors Dump the KBWB ETF](https://www.google.com/goto?url=CAESuwEBxCJF10crYH4ArNoBm9CnmxaJaQ8lprvVCwOl-seApo7mRihWsNk0kobw-YzipCVbbZE21zOWa3DAqM_gQRU9kRrs-2KP1DWuW_rIhP9AhcX9ar94-y_xPaFIn3yd6f_Y2idWtRHUM-xG090B7e3D8cpqkCqDRk0imDV4tQ24r8pU-E8gs6YQp7Z7C8RjCY3oMDdMx3B1PtV5t44IOmDdbfLbwEt4d2JtJeT3xIAzUT-69ws0cuz96ruL&gsessionid=RWYirpUNgjDrjYJA0r_tvH1JRTcogJ75TTCQCuTZDSNrHMLBOYXspQ)  
  <sub>Benzinga, 23 hours ago</sub>  
  Top US bank stocks have dropped into a bear market as investors have continued dumping the KBWB ETF, which tracks the biggest names in the industry.
- [US bank stocks enter bear market as KBWB ETF falls 22.46% from peak](https://www.google.com/goto?url=CAESrAEBxCJF18zMGxzPyHPD2kWsdLaVNQej_V5z46gnvcH8iMeJ3eZvqTjRQlEHNNlG73NlKlzyAC9B9V9mGHmhmAVidLlTm4pgnzobXIwHiHoJr9-7wqnl3WtLxnoM4CkkWcI4-NSz193w4-zLckLk95BHUS07_WHHDhwaIr1AvUOCwyiXpLjUUvWY94BBNU8jq7-FWZ5hFOUcieAXtfBceyYlqZbj6VqbpcvJVSF0&gsessionid=RWYirpUNgjDrjYJA0r_tvH1JRTcogJ75TTCQCuTZDSNrHMLBOYXspQ)  
  <sub>scanx.trade, 10 hours ago</sub>  
  Invesco KBW Bank ETF fell to $77.90, down 22.46% from its yearly high. Outflows from KBWB exceeded $381.49 million, the highest in years.
- [Lloyds share price is in a bear market: why it has crashed and what next](https://www.google.com/goto?url=CAESvQEBxCJF1wu2o6hSRs4ObDORGoUAr8Z16rBO_5QDrEJQTJYco8hlfpQpKUzRUZ_hxFZbg2nRMC3D44nIcYmfdWFoCgD55owLPsYc5or-kY5ZP1gpe2XNowb_8vY-tg5ANE8n8WSOJoiPlZitG8JZMxn8GFYbYKq_fBozeFjTtg1boFXr7QBc8LPvH56RqC7UcI3awJEnlDL-7MMZT_BHD_2aoqRykezjnJrhvsR7cenFHx5OQ4ZhnfAaDtbY3DY&gsessionid=RWYirpUNgjDrjYJA0r_tvH1JRTcogJ75TTCQCuTZDSNrHMLBOYXspQ)  
  <sub>TradingView, 5 hours ago</sub>  
  Lloyds share price has plunged this month and is now hovering at its lowest level since March this year. It has moved into a bear market after falling by...
- [Fed Rate Hike to 4.25%, What It Means for Stocks](https://www.google.com/goto?url=CAEShwEBxCJF13LLsHQJhh8zbj3VWQeC2o8oU1azVfOaU3znddQlVfzwmAld2PFMVsWvO8v2y6PmbOcXcM7Lctuj2k40XsWeSdLXCHSt2RkgAnLCi24nn2Xs9MCHIWfavou3sv8VqZyhYGEADuc9nQR8J9nq6UYfMBZ13OX3Tdw9p0mQijOtMEiLOf8&gsessionid=RWYirpUNgjDrjYJA0r_tvH1JRTcogJ75TTCQCuTZDSNrHMLBOYXspQ)  
  <sub>Gotrade, 10 hours ago</sub>  
  The Fed lifted rates to 4.00%-4.25% in a 12-0 vote, and officials see 4.6% by end-2027. What it means for stocks as the ECB, BOE and BOJ decide this week.
- [US Bank Stocks Enter Bear Market Amid AI and Real Estate Concerns](https://www.google.com/goto?url=CAESnwEBxCJF1ycG5YuirwW-1-LLfXXrzqJ4wGbk_X7UxynOX8TPgeAFQYw1XukBz61RspTwKR30sKwn8niey5efzbQasRNM05qhYsUiYv3rD8BHmK_mDiZ4svIlVnbjGGSZZr7x65fmpsSVRzmmSqvgvzzF1KnpAx9c0nzmZKxMNSQU8gbFl88rLecXUbA4JRxuZ1TrvYShkXzMJWlnDwTCQGQ&gsessionid=RWYirpUNgjDrjYJA0r_tvH1JRTcogJ75TTCQCuTZDSNrHMLBOYXspQ)  
  <sub>KuCoin, 22 hours ago</sub>  
  US bank stocks have entered a bear market following sharp declines in recent weeks amid growing concerns about artificial intelligence and real estate.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 63.10 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 67.85 (-7.0%), 50d 69.99 (-9.8%), 200d 70.91 (-11.0%); 50d below 200d
Momentum: RSI(14) 24.1 | MACD -2.074 vs signal -1.487 (histogram -0.587)
Returns: 1d +0.9% | 5d -4.0% | 1m -13.0% | 3m -14.8%
52-week range: 62.54 - 77.93 (now 3.7% of the way up)
Volatility: ATR(14) 1.40 (2.2% of price) | annualised 20d 17.3%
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
Three-year record: +11.5% a year | beta to the market 0.90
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
Weighted price target: +32.1% above the current prices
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
Share count change: 1 week: +5.2% (196.67M) over 7d | 1 month: +15.0% (517.29M) over 30d
Shares outstanding: 63.00M | fund size: 3.98B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 34.84 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 35.34 (-1.4%), 50d 35.25 (-1.2%), 200d 37.42 (-6.9%); 50d below 200d
Momentum: RSI(14) 39.6 | MACD -0.048 vs signal -0.005 (histogram -0.043)
Returns: 1d -0.9% | 5d -2.0% | 1m -3.6% | 3m -6.9%
52-week range: 33.69 - 40.63 (now 16.6% of the way up)
Volatility: ATR(14) 0.30 (0.8% of price) | annualised 20d 9.7%
Volume: 0.09x the 20-day average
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
Three-year record: -1.8% a year | beta to the market 0.11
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
Weighted price target: +19.0% above the current prices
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
Share count change: 1 week: +1.3% (6.82M) over 7d | 1 month: +0.8% (4.15M) over 30d
Shares outstanding: 15.80M | fund size: 550.47M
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.26 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 47.30 (-0.1%), 50d 49.34 (-4.2%), 200d 53.76 (-12.1%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.680 vs signal -0.808 (histogram 0.128)
Returns: 1d -0.3% | 5d +0.6% | 1m -5.0% | 3m -10.7%
52-week range: 46.02 - 64.26 (now 6.8% of the way up)
Volatility: ATR(14) 0.68 (1.4% of price) | annualised 20d 21.9%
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
Three-year record: +7.9% a year | beta to the market 0.51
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
Weighted price target: +63.5% above the current prices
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
Share count change: 1 week: +1.3% (72.87M) over 7d | 1 month: +8.5% (429.26M) over 30d
Shares outstanding: 116.36M | fund size: 5.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IGV/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [Oracle, Micron And Anthropic Test AI Stocks This Week (IGV)](https://seekingalpha.com/article/4977582-oracle-micron-and-anthropic-test-ai-stocks-this-week)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  I would hold core AI positions but defer new purchases until after December 18, as Anthropic, PBC (ANT) unlocks threaten to overwhelm index buying.
- [AI Stocks Seek A Santa Rally, Bitcoin Tries To Stay In The Green, Anthropic Faces 303M Share Unlock: 3 Charts To Watch This Week](https://www.google.com/goto?url=CAES9wEBxCJF1_RAotJVyGnt210VITVq2fK7LPVYng7SbwztEzoe6y8bKuanRtDE5AORWyG3_iwy7vWWxYM0hRQNbeqbRoqnFb4WeZTwLLM4lWWQaRgouiFwvTWYt80b6uy7kx37Ej7sFaprqEzRMUf3kVEw6iVT5dp-wnC4GWXCpTTN8me4LXBwvn-V2EYD_BBcKnPzRnDbRI6c4iPDGNeCHebHvTI-naEl9_zNUJ1cADJutCTWaJaCIQL1_XXK2-OYroG4-LVSq3UOwwelbvqANaFMdI9Q4uRNJWmGyMFvwB4hSzf23rNQbQneTW0rLqzzNvFGiuJGNlsf&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>TradingView, 3 hours ago</sub>  
  The final full trading week before the holidays brings fresh tests for a market hoping for a Santa Claus rally after a bruising selloff in AI stocks.
- [We Warned You About the S&P 500 Selloff. Here’s What the Data Says About 2027](https://www.google.com/goto?url=CAESdQHEIkXXUDVUyMBlnrsQC8dbakFBW9nqjeRbnStjvz9kSoD7kHXNTPGNmPdrnVKAiBt2whbZf2hxU7H4nDk0n0JuzhcjSGrogHPNt9DvOCD-EzugkDW-RdYms1QFQPGuq9TO4h1rHpAFpVdrEdAO9EcbQMNaqA&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>I/O Fund, 22 hours ago</sub>  
  The S&P 500 selloff may be a correction, not the end of the AI bull market. See why economic data and market trends point to potential upside in 2027.
- [BMO COVERED CALL US BANKS ETF (ZWK-T.NE) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdAHEIkXXKGKjIPauInnTgdCdWI89qIZnasAxt7jg9INFS3Ga7i0ff0F2JTjGFhg-Cpdw_teIoi-jceUGQeoTRfSpgF_gKK3vI-50R0tdv7bj0WXe0Wl91YE9G8-CC0lxBZX7E3BX94AWONj57gPjbg3xxAPz&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Seasonality data is currently not available for ZWK-T.NE. Related Tickers. SOXX iShares Semiconductor ETF. 133.69 +4.36%.
- [These 4 Chip Stocks Are Now Undervalued After the AI Crash.](https://www.google.com/goto?url=CAESjAEBxCJF11d3vCX37AmTqM8zefIslhAXaiTg9NTlllcyR3LzMaVI_IqrFbqUU9c0Vhyz9yCzHzhJ7CHvCG071q6tin_sJ10wsZ0LkO9hFYkL9EQzGauWfTDH2BY0zNPNMPxTBCuUBdpaR_ajvKX-0X4UCCGCxQIhmTZjONePALuameM0tvxjZsdr3e0mFA&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>Dr Wealth, 10 hours ago</sub>  
  Most chip stocks still aren't cheap after the crash, but four now trade below our fair range. See which ones, and the one we'd pick.
- [S&P 500 Could Rally Again In 2027 Despite AI Bubble Fears: 3 Signals This Fund Is Watching](https://www.google.com/goto?url=CAES0wEBxCJF17en_3YL_d0XJ8iV3vcNzDqy8HUmJhFFGW627dWqRvohDhU5uZj5XiA7kZjbX-iR4QzFXN775rnoSJ95-6nZrDr4aEDTf9SNKk2HC_WpiVgTqsf6TzeUd2JJMZqw-2HM-pbrcj-hq3gMdEQYji216BE4BtLy9x1pRX5NvEydDV5Vpj4bdzTUr0KkahdbMM2IBgj1v8rXqYC_uhplxNzmQK99hWdh7_86UQKY6VvH2jOK3yiC8eShhv_E4sjbbCgjznVa4uX_bFHJ7tf6OCDz&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>TradingView, 9 hours ago</sub>  
  Even as the recent selloff in artificial intelligence names has fueled concerns that the AI bubble has finally burst, I/O Fund, a technology stock research...
- [UBS Core BBG US Liquid Corp UCITS ETF hEUR acc (CBUSE.SW) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdAHEIkXX1qD178BWObkGSOBWkK4bMGFHQP26ayXkuQRydjAX1w1SCpSLn4Lp3zz1UVfl5H_ys7coLZMKsQLnJVOTA0p57gI70blr24tMjQ0J0jGaokdRN1sjj8kau90fUSnXvfnPqrF8rRYf1xC7lTQOQLA_&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  UBS Core BBG US Liquid Corp UCITS ETF hEUR acc (CBUSE.SW) seasonal returns chart provides the mean and median returns by month to inform your investment...
- [RBC US LARGE CAP EQUITY ETF (RUSA.NE) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAEScwHEIkXXfv6Yy_5KgOTDgMxq1FEX-SJZcSZq9ctc3Ma46PP6zIBynwH1oWlxd5zGVaTCThoFVqHGWQlrUYDmmc9bbBz0Xbu2E6C8nQPcgPr03kWoo5R4eHLvvcYnN1OyaOgQGU6C97L8J-itnCGjt6tA3-k&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Seasonality data is currently not available for RUSA.NE. Related Tickers. SOXX iShares Semiconductor ETF. 133.75 +4.36%.
- [SCHG Missed The Real Growth Even At The AI Peak - Here Is Why It Is Harder Now](https://www.google.com/goto?url=CAES3AEBxCJF1_4PA4Pu0ytpUjROMOI7TZ0A-GhbvADGlesYvB8D8wrYQrmTmhupvAbNOvImNThm55uDNMWxOXQ8_5iuaQBz44VaaXTEaTnl1EyHJnz9E9ZbTV9Xc8y6cIWG51RGtpK-5bTkLelDh_RUSXyjUqaS5RcEkCEs0NlvEEZti_uZtIHWbuMR94oG_xwzooybxNZqLx8vDco6JfHKnCXEHGr0T0xdNJAAbpwcRJ3Q-ghe5YtggugfVKah7-Ys146udMbuOAhAfwXBZNK7tpxixuFH-GlyAzjsVQNS&gsessionid=ymRbiwVjDIU9MXv0wj1yaXPe38nCWEHFH5VfeOY2O6hd5zZfq9XdBg)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  I maintain a Hold on the Schwab US Large Cap Growth ETF (SCHG): the pullback has not created a compelling fresh-entry opportunity.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 435.17 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 440.90 (-1.3%), 50d 502.50 (-13.4%), 200d 527.30 (-17.5%); 50d below 200d
Momentum: RSI(14) 44.6 | MACD -19.517 vs signal -21.620 (histogram 2.103)
Returns: 1d +1.9% | 5d +2.8% | 1m -13.3% | 3m -19.7%
52-week range: 339.24 - 668.91 (now 29.1% of the way up)
Volatility: ATR(14) 23.53 (5.4% of price) | annualised 20d 87.4%
Volume: 0.06x the 20-day average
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
Three-year record: +37.5% a year | beta to the market 2.32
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
Weighted price target: +62.0% above the current prices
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
Share count change: 1 week: -1.8% (-1.18B) over 10d | 1 month: +5.8% (3.49B) over 30d
Shares outstanding: 145.34M | fund size: 63.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Greece ETF (GREK) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/GREK/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest Global X MSCI Greece ETF (GREK) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [How (TUR) Movements Inform Risk Allocation Models](https://news.stocktradersdaily.com/news_release/17/How_TUR_Movements_Inform_Risk_Allocation_Models_121326031802_1797193082.html)  
  <sub>Stock Traders Daily, 24 hours ago</sub>  
  Price-action only: Ishares Msci Turkey Etf (TUR) movements set the tone for institutional models. How (TUR) Movements Inform Risk Allocation Models.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.14 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 29.70 (-1.9%), 50d 31.15 (-6.5%), 200d 37.43 (-22.1%); 50d below 200d
Momentum: RSI(14) 41.1 | MACD -0.738 vs signal -0.790 (histogram 0.052)
Returns: 1d +0.7% | 5d +1.6% | 1m -9.1% | 3m -24.8%
52-week range: 28.60 - 43.74 (now 3.6% of the way up)
Volatility: ATR(14) 0.53 (1.8% of price) | annualised 20d 24.0%
Volume: 0.13x the 20-day average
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
Three-year record: -3.3% a year | beta to the market 0.59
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.51 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +38.3% above the current prices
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
Shares outstanding: 15.65M | fund size: 456.04M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Very Bad News For REITs: Why I'm Buying More Anyway](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2001d97e434984afa290ae09ae24be&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4977552-very-bad-news-for-reits-why-im-buying-more-anyway&c=4000545471434640222&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  The Fed's latest rate hikes have triggered another selloff in REITs. Long-term disinflationary forces could eventually push interest rates much lower.
- [(VNQ) Risk Channels and Responsive Allocation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2001d97e434984afa290ae09ae24be&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f1%2fVNQ_Risk_Channels_and_Responsive_Allocation_121326090001_1797213601.html&c=12185528491335191464&mkt=en-us)  
  <sub>Stock Traders Daily, 21h ago</sub>  
  Vanguard Real Estate Index Fund Etf (VNQ) movements set the tone for institutional models. (VNQ) Risk Channels and Responsive Allocation ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.53 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 95.19 (+0.4%), 50d 93.94 (+1.7%), 200d 95.07 (+0.5%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD 0.272 vs signal 0.387 (histogram -0.115)
Returns: 1d +0.7% | 5d -0.7% | 1m -0.9% | 3m +1.5%
52-week range: 87.00 - 100.95 (now 61.1% of the way up)
Volatility: ATR(14) 1.33 (1.4% of price) | annualised 20d 15.3%
Volume: 0.08x the 20-day average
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
Three-year record: +8.4% a year | beta to the market 0.78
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
Weighted price target: +14.9% above the current prices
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
Share count change: 1 week: +2.1% (1.43B) over 10d | 1 month: +4.1% (2.82B) over 30d
Shares outstanding: 744.96M | fund size: 71.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sellas’ Second Leukemia Bet And Pfizer’s 2027 Outlook Lead This Week’s Biotech Watchlist As 2 FDA Deadlines Loom](https://www.tradingview.com/news/stocktwits:8b59b9ff7094b:0-sellas-second-leukemia-bet-and-pfizer-s-2027-outlook-lead-this-week-s-biotech-watchlist-as-2-fda-deadlines-loom/)  
  <sub>TradingView, 13 hours ago</sub>  
  Biotech stocks enter the week bruised by a nearly 5% slide in the SPDR S&P Biotech ETF (XBI), with investors turning to Pfizer's 2027 outlook,...
- [Most Biotech Stocks Are Bets on Drug Trials – Own Them Through a Fund](https://www.moneycrashers.com/biotech-stock-fund/)  
  <sub>Money Crashers, 19 hours ago</sub>  
  Most public drug and biotech companies have no product on the market, and most drugs in trials fail. Find out how to own the industry through a fund...
- [The Week Ahead: 14th - 18th December 2026](https://www.google.com/goto?url=CAESUgHEIkXXPXkuXVOL29QQUrpnjj7HVMsRbvfLXGj19tMWkYyxsi1N1-PsV1RoqUzsZV49-mHpmKIDRTPCSpUnYlHyf33Czxun3TFrJ6zTInDQrvk&gsessionid=ID1ivsjEGQ--uy5MlZ1KqU3PiSo2DIhpGbMpWCU_3GPvoxf7s0UgPg)  
  <sub>Howl.Link, 15 hours ago</sub>  
  Market Cycle: Bounce since 30th November (10 sessions) · Correction, −15.7% from the high. Market Monitor: T2108 24.7 · 5-day ratio 0.54 · 10-day ratio...
- [SLS, PFE And NVO Face A Big Week After Biotech Selloff — 2 FDA Verdicts And Fresh Cancer Data In Focus](https://www.google.com/goto?url=CAESzAEBxCJF13AhaoFfQO0-w5vkejY6aez8MFklbiLevjfspytURF17EdVjZmaQhmudyxpKd27nsr86VnfJXjqd4S9anq2N83I1iUi7FOS3Dr7nhDFNnK4pbJO3xkFx4wy7nxkKSsqB8t5tsJgIJgJX1zMraf622SxkTHzUTIR90XPrYoiJGSXA8MBV_AoBk4OS73_V-JJOoAZoowyvJwsfSpGF26weixOLPtSdMu3xIDhXCr28kLrT3DSFHMvLR_3ss9FrDBnnwLfd0UL8xtY&gsessionid=ID1ivsjEGQ--uy5MlZ1KqU3PiSo2DIhpGbMpWCU_3GPvoxf7s0UgPg)  
  <sub>Stocktwits, 53 minutes ago</sub>  
  Biotech stocks underperformed the broader market last week, with XBI falling nearly 5% and IBB losing 4.3%. Sellas will present Phase 2 findings showing...
- [Microsoft Says Azure Services Are Recovering After Storage Bug, Rules Out Cyberattack](https://www.google.com/goto?url=CAES0AEBxCJF16yf269fdzJi4YP7ozZxYysmhsCtXgfYZCQHyoA9VzNDbuPwz93eROUqkXM7Gdr77lPQ9dkUSqCyBZ9zmGZ7PbSf0aKBg5KXa9oTj2V9WVclPfcgmD86kyEJ6wR1lQO7O9ESnjW3TuEGx-TbSjS6M5TpbbRixndXD5uy-biGp9xWwRkUi-DnVFdCKwybtAuCHBaPYdaOIfAk_vLjnrAvSJDEzzoZRqBK1sY7X8ja5yf28zzXZ973HgiLQwBc6We1UyHrl971H6WbeAPf&gsessionid=ID1ivsjEGQ--uy5MlZ1KqU3PiSo2DIhpGbMpWCU_3GPvoxf7s0UgPg)  
  <sub>Stocktwits, 39 minutes ago</sub>  
  India's IndiGo airline reportedly canceled about 250 flights on Monday due to the Azure issue.
- [SPY, QQQ, TLT In Focus: Bond Markets Signal Potential Fed Pivot Even As Kashkari Sticks To Hawkish Stance](https://www.google.com/goto?url=CAESvAEBxCJF148Izd7_jJk6dCUrCSfeNJliOb2ZtbJyVIy7qRPKcQdbUVpM9QpwxERJQa-EGD33yRuUr2qj24BBSP0PlhQgS69qQXY_GduArM9ICJkEL_BVfanHesH7wAZ9173hp1CavGdlUipKoH8L1U_OKL5JcP6z2R_2MeEaHe-JW5c-niAnsSsxc9my9vxlSG59pLl6K2UvsnqtFJu7v93JMLOQaQHqxE0DckCkQN2Vj-wjaQKfLq82CFsPow&gsessionid=ID1ivsjEGQ--uy5MlZ1KqU3PiSo2DIhpGbMpWCU_3GPvoxf7s0UgPg)  
  <sub>Stocktwits, 13 hours ago</sub>  
  In a post on X on Sunday, The Future Fund's Gary Black said that slowing economic growth and fading inflation pressures could prompt the Federal Reserve to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.09 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 155.21 (+1.9%), 50d 153.44 (+3.0%), 200d 145.92 (+8.3%); 50d above 200d
Momentum: RSI(14) 52.7 | MACD 1.734 vs signal 1.868 (histogram -0.134)
Returns: 1d +1.1% | 5d -2.2% | 1m +4.6% | 3m +2.6%
52-week range: 118.78 - 169.55 (now 77.4% of the way up)
Volatility: ATR(14) 4.39 (2.8% of price) | annualised 20d 38.8%
Volume: 0.09x the 20-day average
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
Three-year record: +25.9% a year | beta to the market 0.87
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
Ratings by weight: buy 44.4% | hold 55.6% | sell 0.0% (mean 2.35 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -3.3% above the current prices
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
Share count change: 1 week: +5.1% (534.18M) over 7d | 1 month: -1.5% (-163.48M) over 30d
Shares outstanding: 69.42M | fund size: 10.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Behavioral Patterns of XHB and Institutional Flows](https://news.stocktradersdaily.com/news_release/151/Behavioral_Patterns_of_XHB_and_Institutional_Flows_121426014601_1797230761.html)  
  <sub>Stock Traders Daily, 13 hours ago</sub>  
  Price-action only: Spdr Homebuilders Etf (XHB) movements set the tone for institutional models. Behavioral Patterns of XHB and Institutional Flows.
- [Dow Jones Futures Rise, Anthropic Falls On OpenAI, IPO Lockup Expiry. Oracle, Micron Earnings Ahead.](https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-anthropic-meta-oracle-micron-earnings/)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures rise but the market is struggling. Anthropic fell back into a buy zone early Monday on news. Oracle, Micron earnings loom.
- [How the (XHB) price action is used to our Advantage (XHB:CA)](https://www.google.com/goto?url=CAESpwEBxCJF1xI6O-Qt3MctF1K1hg-iBLDCT4v1BWlLDXBeewJCz-Nu7d9ATEa2kr1XWdKX9zAX8oRUJr2g39Pitwjr-6UuY-jV6cNEmrg8ec0bBvVoYa-9meYBOtw5vm6vV11gHGw35CNpwCnus5FG7gmEdHGkNtaWwYEfXkH2DYX6BUCJqnHCNuoW43g48wiGVjDZafI4CHIssydH-12jWYPgIRWw9vEXZQ&gsessionid=a6jo9SOS9V7C7FlGw6avcZBfTRs_FW_pSRUZiIGFR0tSS8qTL-ZVCw)  
  <sub>Stock Traders Daily, 3 hours ago</sub>  
  How the price action of iShares Canadian HYBrid Corporate Bond Index ETF XHB is used to our Advantage.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 100.53 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 101.28 (-0.7%), 50d 99.87 (+0.7%), 200d 103.17 (-2.6%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD 0.169 vs signal 0.458 (histogram -0.290)
Returns: 1d -0.1% | 5d -1.6% | 1m -0.8% | 3m +2.8%
52-week range: 92.84 - 121.36 (now 27.0% of the way up)
Volatility: ATR(14) 2.61 (2.6% of price) | annualised 20d 29.2%
Volume: 0.03x the 20-day average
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
Three-year record: +5.2% a year | beta to the market 1.24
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
Weighted price target: +3.7% above the current prices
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
Share count change: 1 week: +3.2% (48.08M) over 7d | 1 month: -2.0% (-31.69M) over 30d
Shares outstanding: 15.49M | fund size: 1.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Year-end stock picks: 8 materials companies with B+ or better valuation grades (XLB)](https://seekingalpha.com/news/4682043-year-end-stock-picks-8-materials-companies-with-b-or-better-valuation-grades?source=generic_rss)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Eight materials stocks earn B+ or better Seeking Alpha Quant valuation grades, led by Century Aluminum and LyondellBasell Industries at A.
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLC/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [Retail Therapy: Consumer ETFs Sink, But SFIX, CHWY, CHTR Find Buyers— RH, WOOF, BIRK Stocks Drag](https://www.google.com/goto?url=CAES0gEBxCJF11M_RYksL0aXYI2aAxRollbEE6LSdAxqAWB9SoZHurPsjdoBcvhYPj7y34JUdaXzij_-URlvuFpTqDYu9MGEHdwov8k13hZO7oHgHlL5kldHIsSiIO7n4IpbfBqLe1hj12c7Wz-xWyzeKxJrqT5xVYy69B-rSCmKLkr5rFexvF-LpuEiXBFPmma0rex6MjA2gcyKrmzA9Q3Bhkab3CSFtI99vLcN0SxX_CNFM4wuSYgbgW68qAzxi-CX_BhxljuZnkUxkrJq2mZwgn8MiFk&gsessionid=zli01Q-ntKUct1_OznovwAAOkY0FWyVm93pOSDMywJfU_Sk0DyLnkw)  
  <sub>TradingView, 6 hours ago</sub>  
  Stitch Fix Inc. (SFIX), Chewy (CHWY) and Charter Communications (CHTR) bucked a bruising market week, while RH (RH), Petco Health and Wellness (WOOF) and...
- [Most undervalued consumer discretionary stocks to watch before year-end (XLY)](https://www.google.com/goto?url=CAESqAEBxCJF1y21mtajRiFPydJiRHZGCjejDOH9_P7sPt8mQ6gz4WoBtoP-ydA7SyNfnlroYwacVbYj-nD5IQQ5rthujK9qo7Ee11n4rletmZJnv7pUrjMdf2soyMj3BAQwH9JEDlku5E-KpkGBpzrgnXkl6QEYDtcIXfoXzyDDs1ikrWE2xQaB2oiQtsHRzNZbYColn0FriRDY3GmV8nnW1jRAGLx8QmPhXBM&gsessionid=zli01Q-ntKUct1_OznovwAAOkY0FWyVm93pOSDMywJfU_Sk0DyLnkw)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Seven consumer discretionary stocks earn A- or better valuation grades from Seeking Alpha's Quant system, led by Callaway Golf and Lear at A.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.83 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 50.90 (-2.1%), 50d 51.20 (-2.7%), 200d 51.10 (-2.5%); 50d above 200d
Momentum: RSI(14) 41.8 | MACD -0.254 vs signal -0.068 (histogram -0.187)
Returns: 1d -0.1% | 5d -3.7% | 1m -4.8% | 3m -1.8%
52-week range: 45.00 - 53.90 (now 54.3% of the way up)
Volatility: ATR(14) 1.00 (2.0% of price) | annualised 20d 26.8%
Volume: 0.15x the 20-day average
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
Three-year record: +8.6% a year | beta to the market 0.72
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.70 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.2% above the current prices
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
Shares outstanding: 71.92M | fund size: 3.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLC/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  State Street Communication Services Select Sector SPDR ETF (XLC) · 2.73% · 2.99% · -1.02% · -6.18% · -5.20% · 44.69% · 123.30%. Key Events.
- [XLC ETF Owners: What Followed Past Days Like Today?](https://www.trefis.com/stock/xlc/articles/634711/xlc-etf-owners-what-followed-past-days-like-today/2026-12-14)  
  <sub>Trefis, 27 minutes ago</sub>  
  The State Street Communication Services Select Sector SPDR ETF (XLC) holds the companies behind search, social media, entertainment and phone networks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.41 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 107.68 (+3.5%), 50d 107.55 (+3.6%), 200d 111.48 (-0.1%); 50d below 200d
Momentum: RSI(14) 58.6 | MACD 1.245 vs signal 0.799 (histogram 0.446)
Returns: 1d +0.4% | 5d +1.4% | 1m +3.6% | 3m -2.3%
52-week range: 99.90 - 120.08 (now 57.0% of the way up)
Volatility: ATR(14) 2.33 (2.1% of price) | annualised 20d 27.3%
Volume: 0.12x the 20-day average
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
Three-year record: +18.0% a year | beta to the market 0.80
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
Weighted price target: +25.5% above the current prices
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
Share count change: 1 week: -0.8% (-185.74M) over 7d | 1 month: +3.2% (715.47M) over 30d
Shares outstanding: 205.49M | fund size: 22.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Most undervalued energy stocks to watch before year-end (XLE)](https://seekingalpha.com/news/4682040-most-undervalued-energy-stocks-to-watch-before-year-end)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Seeking Alpha's Quant system gives 11 energy stocks valuation grades of A- or higher, led by PBF Energy at A+ ahead of year-end.
- [Which ETFs Give You ExxonMobil Beyond Its LNG Bet?](https://simplywall.st/etfs/us/nysearca-hdv/news/which-etfs-give-you-exxonmobil-beyond-its-lng-bet)  
  <sub>Simply Wall St, 35 minutes ago</sub>  
  You can own ExxonMobil Holdings directly or hold it inside a fund that also owns other businesses. Owning only ExxonMobil means living with its specific...
- [Dow Jones Futures Rise, Anthropic Falls On OpenAI, IPO Lockup Expiry. Oracle, Micron Earnings Ahead.](https://www.google.com/goto?url=CAESrQEBxCJF1yWybSNvwZf-cU1aoZFknX8eYkBT30XeQmOwV10PxN5zL4fxbrNZJAsIrkVu6dqu8Kb0aPKYYBuk1mwm-eKpE8kSWaXt27d-nzSwe0ZLPB_JBjnF0L1Uzsz0SxT1sUsODTYms8e--wJumJBVoDetyPBs9eOEysdFW4C_c6nNyK-C-UnkpuIApjOA1IGimDjLIKIi1xJAvkn8LV0HAQgOgKdPCUrc90s5TQ&gsessionid=-8YBNkGbxKSbBvkIGfR1I9kgVj13WXW_1ugtP9OZHBiZ6z2UWpz3kA)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures rise but the market is struggling. Anthropic fell back into a buy zone early Monday on news. Oracle, Micron earnings loom.
- [ETFs Are Net Sellers of Chevron (CVX) on Thursday](https://www.google.com/goto?url=CAESkQEBxCJF19TqfpsFkewquHlYy9Lxx0hhvzfyxF6a3oS2c23Lb_g8i9-6E0pXgwAFizEj42TKoszqQlsCGDmzaBPN4bRNm8cvB5KVhxrhUXp108Gfk1VzjdsGhLKZwUk-b-tzVJMwF7UAwkl7mZBTErnZNvJlHKMA5S660AAFviMlEzKpNQDFc2odhcAO0EvI14Hf&gsessionid=-8YBNkGbxKSbBvkIGfR1I9kgVj13WXW_1ugtP9OZHBiZ6z2UWpz3kA)  
  <sub>GuruFocus, 3 hours ago</sub>  
  IVV led the move, as ETF activity produced $140.3 million in net selling of Chevron (CVX) in Thursday's session. More funds traded the other way, with 39…
- [ETFs Are Net Sellers of Exxon Mobil (XOM) on Dec. 10](https://www.google.com/goto?url=CAESkwEBxCJF13eQgE-JHimosw7VR_rNDAo4j6iZ9_dLNlXRUVqq75mwbjy-vs-6_N_jlw8r6LSjOVUU5-FzDjOG4Y-rtDaW3lQvnw3EU5tNWVfdQCIGnL0Ky5-w8jbfoS4l7sSYm71jwoFlilXvG20DeGH8c6UifOUzh19AjUZwZ016g068vn_edb0ReohtIv8WP07UnZ0&gsessionid=-8YBNkGbxKSbBvkIGfR1I9kgVj13WXW_1ugtP9OZHBiZ6z2UWpz3kA)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETFs sold a net $146.6 million of Exxon Mobil (XOM) on Thursday, Dec. 10, according to ETF activity data. More funds traded the other way, with 48 ETFs…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.02 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 61.75 (-4.4%), 50d 64.30 (-8.2%), 200d 60.27 (-2.1%); 50d above 200d
Momentum: RSI(14) 33.5 | MACD -0.904 vs signal -0.712 (histogram -0.192)
Returns: 1d +0.3% | 5d -5.6% | 1m -8.3% | 3m -10.5%
52-week range: 43.81 - 70.02 (now 58.0% of the way up)
Volatility: ATR(14) 1.33 (2.3% of price) | annualised 20d 25.0%
Volume: 0.20x the 20-day average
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
Three-year record: +16.2% a year | beta to the market -0.04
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
Weighted price target: +21.1% above the current prices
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
Shares outstanding: 186.42M | fund size: 11.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VOO inflows surge as Barclays, UBS, Goldman, Citi issue 2027 S&P 500 forecasts](https://invezz.com/ie/news/2026/12/14/voo-inflows-surge-as-barclays-ubs-goldman-citi-issue-2027-sandampp-500-forecasts/)  
  <sub>Invezz, 2 hours ago</sub>  
  The Vanguard S&P 500 ETF (VOO) has retreated in the past few weeks and is approaching the correction zone.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.46 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 56.17 (-3.1%), 50d 56.21 (-3.1%), 200d 54.30 (+0.3%); 50d above 200d
Momentum: RSI(14) 36.7 | MACD -0.445 vs signal -0.164 (histogram -0.281)
Returns: 1d +0.3% | 5d -3.2% | 1m -6.5% | 3m -4.2%
52-week range: 47.81 - 59.20 (now 58.3% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 18.2%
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
Three-year record: +16.1% a year | beta to the market 0.57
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
Shares outstanding: 883.44M | fund size: 48.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Time to play some offense on the way to S&P 8,500 - HSBC](https://seekingalpha.com/news/4682154-time-to-play-some-offense-on-the-way-to-s-and-p-8500-hsbc)  
  <sub>Seeking Alpha, 13 minutes ago</sub>  
  HSBC sees the S&P 500 reaching 8500 by year-end 2027, with 16% earnings growth and $425 EPS supporting its outlook for cyclicals.
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLC/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [American Airlines and Allegiant top list of undervalued industrials stocks at year end (XLI)](https://www.google.com/goto?url=CAEStwEBxCJF10IeBClRzc874jj1nt1DeB0lbbj4Aq5ZM8vpfvw07LvsLrgaNi5RxvcJXPrHJKIG27iK3DmMeUvMMAbTX4eh4kmFFyy_Y2LXikfcHKWRwWhReNLNuuH9cZQkaLkI33tQvbX44Gn1poz27Bf-L_OfIYQLkeg_aR-y9hQpfel55l8pq6KYFih6tiCyYni1XLom81JoiYETtfWn5NgoPVYg8bKttGjKRjk6PgVpyJAiUkGnkic&gsessionid=pl6uUMUkkbZX3qgzZUFYWZMjXFSQNtU-q_MUcN8xwpv47w0U0xED_Q)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Seeking Alpha's Quant system gives American Airlines and Allegiant A+ valuation grades, leading 11 industrials stocks rated A- or higher.
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXX-tFiM7D-yjYM9a-X3yOONe9peEJyTXZin9rzrhKC82MKJz6yXJnKR6XNLyvivllcSE-1RwRMeRKl4Qx5Tg4AbMtYYZ-b7uJbt6zluiK5A_tqytfENl-cC6FyDrRY&gsessionid=pl6uUMUkkbZX3qgzZUFYWZMjXFSQNtU-q_MUcN8xwpv47w0U0xED_Q)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [The S&P 500 Outlook 2027: Recessionary Bear Market With The AI Bubble Burst (SPY)](https://www.google.com/goto?url=CAESpAEBxCJF1w76TbJRBt7dblZ9AMvvEwUPL2gcA2wlNu3BEjYVzv8ZERDB7ZD--eVi8I3PmHD2quI1QnGXDxzLFhkXpvaWp-pIWZpsWvWpzBqa7Gg6yEcvhU1c4sF2LF2hhVerdbq8F858_x9BmFS109KfusBmF105D4unrqo7gXY7LCpE3CoYDQfq8O7PFtHXbLF1Yt6h_0VO1uEthCjKzqhP-YAyqA&gsessionid=pl6uUMUkkbZX3qgzZUFYWZMjXFSQNtU-q_MUcN8xwpv47w0U0xED_Q)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  The bear case on the S&P 500: a recessionary bear market is underway, with the 10-year/2-year yield curve near inversion and AI stocks falling; Fed easing.
- [Equifax Stock: Is EFX Underperforming the Industrial Sector?](https://www.google.com/goto?url=CAESqAEBxCJF1ziAifF-quDg8pdtcookTYQs-tFQNfdXcC_1JCGIkhmWQF-aSkZyXNDon4m6X20ZlgbqYHWlFcuSPljJJ2u4e995-6wbk-gUOM7KJyt537RVUGolI_sbXOHkzQk-syeRePAweH-f9bGTzJZWlaCDtcHRh2liP0V8qs4l-F-1AbbsbDKiJn85LP8om8Gn0FerNeZtcYnqRBzk4pY-nksU10xYyMI&gsessionid=pl6uUMUkkbZX3qgzZUFYWZMjXFSQNtU-q_MUcN8xwpv47w0U0xED_Q)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  Equifax' shares are trailing the industrial sector, weighed down by mortgage market weakness. However, analysts remain cautiously optimistic.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.93 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 165.42 (-0.9%), 50d 167.05 (-1.9%), 200d 172.66 (-5.1%); 50d below 200d
Momentum: RSI(14) 45.4 | MACD -0.457 vs signal -0.179 (histogram -0.278)
Returns: 1d +0.2% | 5d -1.8% | 1m -3.3% | 3m -2.9%
52-week range: 153.53 - 186.51 (now 31.5% of the way up)
Volatility: ATR(14) 3.22 (2.0% of price) | annualised 20d 28.5%
Volume: 0.17x the 20-day average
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
Three-year record: +15.7% a year | beta to the market 0.97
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
Weighted price target: +26.8% above the current prices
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
Shares outstanding: 136.63M | fund size: 22.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Time to play some offense on the way to S&P 8,500 - HSBC](https://seekingalpha.com/news/4682154-time-to-play-some-offense-on-the-way-to-s-and-p-8500-hsbc)  
  <sub>Seeking Alpha, 11 minutes ago</sub>  
  HSBC sees the S&P 500 reaching 8500 by year-end 2027, with 16% earnings growth and $425 EPS supporting its outlook for cyclicals.
- [This Technology Stock Has Been A Big Winner In 2026 Even As The Sector Struggles To Keep Up](https://www.tradingview.com/news/stocktwits:cc697d137094b:0-this-technology-stock-has-been-a-big-winner-in-2026-even-as-the-sector-struggles-to-keep-up/?mobileapp_new=true)  
  <sub>TradingView, 10 hours ago</sub>  
  Apple's capital-light AI strategy seems to be appealing to markets even as rivals increase their capex spending. Meanwhile, growing demand for its iPhone...
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX4GZ-h-7h0c4J2tEqrm7PKvWtjv_Qo2P8NupGv7kYAfi6HVA-rmnGI7LXgj46U08OlnyaMyz1cZLxb4uCHMzI-7elgU3wXVWKUsGAByM33PCg9f8bsjUvhy3RksOYGQ&gsessionid=V-pfxJiKYbxmvoXrFP_cFuFRgcWJkNPKh83-XWuHQIX5fmo32mL5mg)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.82 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 160.15 (-0.8%), 50d 174.66 (-9.1%), 200d 172.75 (-8.1%); 50d above 200d
Momentum: RSI(14) 44.3 | MACD -4.283 vs signal -4.754 (histogram 0.471)
Returns: 1d +1.8% | 5d +1.0% | 1m -8.6% | 3m -13.6%
52-week range: 127.50 - 202.00 (now 42.0% of the way up)
Volatility: ATR(14) 5.55 (3.5% of price) | annualised 20d 54.0%
Volume: 0.08x the 20-day average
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
Three-year record: +19.1% a year | beta to the market 1.64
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
Direction: money coming in (1 month)
Share count change: 1 week: -2.6% (-3.01B) over 10d | 1 month: +1.6% (1.75B) over 30d
Shares outstanding: 713.48M | fund size: 113.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Using ETFs as a Sentiment Barometer: Todd Sohn](https://etfdb.com/equity-etf-content-hub/using-etfs-sentiment-barometer-todd-sohn/)  
  <sub>ETF Database, 44 minutes ago</sub>  
  Baird Strategas ETF Strategist Todd Sohn and I recently unpacked how investors were using ETFs to navigate late-2026 market turbulence.
- [Most undervalued consumer staples stocks to watch before year-end (XLP)](https://seekingalpha.com/news/4682121-most-undervalued-consumer-staples-stocks-to-watch-before-year-end)  
  <sub>Seeking Alpha, 56 minutes ago</sub>  
  Consumer staples stocks: Seeking Alpha's Quant system gives 11 companies A- or higher valuation grades, led by Albertsons and Darling Ingredients at A+.
- [Consumer Defensive Stocks Are Soaring. Is It Time to Invest?](https://www.google.com/goto?url=CAESkAEBxCJF11sBRLcD-mFTUCDI1y3xJv9NU3F8UeuoieIPLwa2t7oq_EZY7EX1LUbjyrk0dvyNrdH3Z2PswlhLfEEZy3ABsJ6185U7ZAEe420RXYy6sM5uazw2tCj4DsQT5zFCN2LOJoM3sUu9CSWNl2Ip3EZd8OtVPaicGk6fTcSG71FBkuX9UBs1SoiUeRXk30c&gsessionid=E38iU0uBmjYtr_Lg4sAdyq1j3eIwnxHZ8fJItBxAuAi3ameRZNsTEQ)  
  <sub>Nasdaq, 15 hours ago</sub>  
  Key Points. Investors are rotating out of volatile tech and AI stocks into consumer staples. Investors may also be preparing their portfolios for an...
- [Retail Therapy: Consumer ETFs Sink, But SFIX, CHWY, CHTR Find Buyers— RH, WOOF, BIRK Stocks Drag](https://www.google.com/goto?url=CAES0gEBxCJF1wAEUJ_WPTOy-HIojjIKSUMEkJO1Cu6ZqA1JxfOZWYfRIq5-8yVcCGZOEpLbQuEnjZrASVIOrgp2kZ3xDVREfGrkDjo4MUrdK48jxYbq-cG9LFML1UYV9e6Ac3XuOat68BQtsf1r6lyIOHQXf2z7nZDJFZOt7yX6tnocDtQVncAvmlcYJ8sOLTk6UOgCfrOL1lkyAdzG349Ikam5nNWg9rXdIguGB2XEgwprkDkD2cLkC0jMg9OjaIMqZG7kV1zpez8QImm--pi4q0fsXzI&gsessionid=E38iU0uBmjYtr_Lg4sAdyq1j3eIwnxHZ8fJItBxAuAi3ameRZNsTEQ)  
  <sub>TradingView, 6 hours ago</sub>  
  Stitch Fix Inc. (SFIX), Chewy (CHWY) and Charter Communications (CHTR) bucked a bruising market week, while RH (RH), Petco Health and Wellness (WOOF) and...
- [Most undervalued consumer discretionary stocks to watch before year-end (XLY)](https://www.google.com/goto?url=CAESqQEBxCJF19kt8qsRdb-QixYJtzmK0XTsVJjgMvqg5vDnJdNCLeGNmUQmfppue2mQQ2hU0X45b0In-A9hNj-B6eUMn2oh2tXjNv8jNkunJET0CE_WA_xRKXwfJvz-TjQN7JnhUbeIawfKzMUBv-3JLU6l290PcNCzNwSMs3R2d4VGsNEM6OydRvK8WCK81wrvqJjI4PdWe59psMni5lffQJHvIiBnW8ll4AVD&gsessionid=E38iU0uBmjYtr_Lg4sAdyq1j3eIwnxHZ8fJItBxAuAi3ameRZNsTEQ)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Seven consumer discretionary stocks earn A- or better valuation grades from Seeking Alpha's Quant system, led by Callaway Golf and Lear at A.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.04 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 91.23 (-2.4%), 50d 89.09 (-0.1%), 200d 85.23 (+4.5%); 50d above 200d
Momentum: RSI(14) 42.3 | MACD 0.201 vs signal 0.681 (histogram -0.480)
Returns: 1d -0.3% | 5d -3.7% | 1m -2.2% | 3m +6.3%
52-week range: 76.62 - 92.68 (now 77.3% of the way up)
Volatility: ATR(14) 1.42 (1.6% of price) | annualised 20d 14.7%
Volume: 0.13x the 20-day average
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
Three-year record: +11.0% a year | beta to the market 0.35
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
Weighted price target: +9.2% above the current prices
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
Shares outstanding: 210.17M | fund size: 18.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Pick Utility Stocks by Regulators, Debt & Payout Ratio – or Buy a Utilities Fund](https://www.moneycrashers.com/choose-utility-stocks/)  
  <sub>Money Crashers, 24 hours ago</sub>  
  Pick utility stocks by regulators, debt & payout ratio instead of the yield, or own dozens of them in one low-cost fund. Find out what to check before you...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.97 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 43.51 (-3.5%), 50d 42.91 (-2.2%), 200d 44.16 (-5.0%); 50d below 200d
Momentum: RSI(14) 35.9 | MACD -0.083 vs signal 0.195 (histogram -0.278)
Returns: 1d +0.4% | 5d -4.9% | 1m -4.2% | 3m +1.6%
52-week range: 39.25 - 47.73 (now 32.1% of the way up)
Volatility: ATR(14) 0.64 (1.5% of price) | annualised 20d 16.5%
Volume: 0.22x the 20-day average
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
Three-year record: +12.7% a year | beta to the market 0.31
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
Weighted price target: +17.1% above the current prices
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
Shares outstanding: 163.27M | fund size: 6.85B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sellas’ Second Leukemia Bet And Pfizer’s 2027 Outlook Lead This Week’s Biotech Watchlist As 2 FDA Deadlines Loom](https://www.tradingview.com/news/stocktwits:8b59b9ff7094b:0-sellas-second-leukemia-bet-and-pfizer-s-2027-outlook-lead-this-week-s-biotech-watchlist-as-2-fda-deadlines-loom/)  
  <sub>TradingView, 13 hours ago</sub>  
  Biotech stocks enter the week bruised by a nearly 5% slide in the SPDR S&P Biotech ETF (XBI), with investors turning to Pfizer's 2027 outlook,...
- [SLS, PFE And NVO Face A Big Week After Biotech Selloff — 2 FDA Verdicts And Fresh Cancer Data In Focus](https://stocktwits.com/news-articles/markets/equity/sellas-second-leukemia-bet-pfizer-2027-outlook-biotech-watchlist-2-fda-deadlines/cN5vg6bR9CT)  
  <sub>Stocktwits, 52 minutes ago</sub>  
  Pfizer will outline its 2027 financial outlook on Tuesday as fresh trial data support earlier use of its blood cancer drug Elrexfio.
- [ETFs Are Net Sellers of Eli Lilly (LLY) on Thursday](https://www.google.com/goto?url=CAESlAEBxCJF1-pIHyAcyoPdykiE2Z1Ui-3Tpnu_vEC1P-nOs47d8_qpYhM_ZlqP0mcAXxbIPT4EeU8T7ShfU8Mmj86es6ktnMfJGE8wIFFQE4jfx6uyKRJ1RH5dKUHY88Z2nx6CWLbwEA7qKPhNvHnYQryVUt5-YzKbjtNiF2UjH6kleAQHLtM5ljZuZK9rV9EODG3VlRh-&gsessionid=8uHLnfwKED24Dh3j-Y1h6IHJ4cq0AqogDuXTw1gtCVwaPf6jJjofoQ)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETF flows have been net negative for Eli Lilly (LLY) for four straight days, and on Thursday, Dec. 10 the funds sold $187.3 million worth of the stock…
- [Microsoft Says Azure Services Are Recovering After Storage Bug, Rules Out Cyberattack](https://www.google.com/goto?url=CAES0QEBxCJF1_OPDf-w3vOSSgqTvzbDbCWEBbrP_dpuJzvKEzbtCl6BHcP2sKKmpo6QsaWoGmUetvzUEQN-hbGpByTflKElpa7bU2HAZAbh1yS8oWIBB2m24YHfe5-rw_mLWdO5VYF_JKxlKBUD_ByomiSz5f_Okn7oy3Pf2LXqAbS9n6wqSVsLc-YRFLXpVk8yTXrd8UW_RkBksVsDcQ81wYYCdE-kQOdxEY0ap_vG5O2yoXcIy2JSIB4ruRM0j37IXuEgsrOfVC6Rypyq-ghR9PFdmg&gsessionid=8uHLnfwKED24Dh3j-Y1h6IHJ4cq0AqogDuXTw1gtCVwaPf6jJjofoQ)  
  <sub>Stocktwits, 39 minutes ago</sub>  
  India's IndiGo airline reportedly canceled about 250 flights on Monday due to the Azure issue.
- [SPY, QQQ, TLT In Focus: Bond Markets Signal Potential Fed Pivot Even As Kashkari Sticks To Hawkish Stance](https://www.google.com/goto?url=CAESvQEBxCJF1xKoGSxBwV7PhQoW8w9pajPVwa9faMwsk9pv3-ur9LkwyAOAY11fGDo1yoiQStPu7vXzfbIA5FFoXtQ5e-OyrJqIgmWi80baQRHr1OSv_yrCpgVB1Rz_rckcFHtyisdOOFlePanQz2MvkyTdF0HS8h9CBxobtvygaCYf-rVoBU9kdtKYPgNeXGOJ6MosaBCAoiU_GmKOQnVjDlqVwF8cEqD1GJBBSmRZltcOZCGuanV8OgJvbUbMUvo&gsessionid=8uHLnfwKED24Dh3j-Y1h6IHJ4cq0AqogDuXTw1gtCVwaPf6jJjofoQ)  
  <sub>Stocktwits, 13 hours ago</sub>  
  In a post on X on Sunday, The Future Fund's Gary Black said that slowing economic growth and fading inflation pressures could prompt the Federal Reserve to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 178.07 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 182.41 (-2.4%), 50d 180.66 (-1.4%), 200d 162.77 (+9.4%); 50d above 200d
Momentum: RSI(14) 41.0 | MACD -0.240 vs signal 0.538 (histogram -0.779)
Returns: 1d -0.8% | 5d -3.9% | 1m -5.2% | 3m +6.2%
52-week range: 142.84 - 189.66 (now 75.2% of the way up)
Volatility: ATR(14) 3.13 (1.8% of price) | annualised 20d 21.4%
Volume: 0.13x the 20-day average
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
Three-year record: +12.4% a year | beta to the market 0.39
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
Weighted price target: +15.1% above the current prices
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
Share count change: 1 week: -1.6% (-744.51M) over 10d | 1 month: +1.4% (643.49M) over 30d
Shares outstanding: 263.61M | fund size: 46.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Most undervalued consumer discretionary stocks to watch before year-end (XLY)](https://seekingalpha.com/news/4682055-most-undervalued-consumer-discretionary-stocks-to-watch-before-year-end)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Seven consumer discretionary stocks earn A- or better valuation grades from Seeking Alpha's Quant system, led by Callaway Golf and Lear at A.
- [Retail Therapy: Consumer ETFs Sink, But SFIX, CHWY, CHTR Find Buyers— RH, WOOF, BIRK Stocks Drag](https://finance.yahoo.com/markets/stocks/articles/retail-therapy-consumer-etfs-sink-090912321.html)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  XLP fell 3.6%, and XLY lost 3.9%, both declining for a second straight week. Stitch Fix, Chewy and Charter posted double-digit weekly gains.
- [Time to play some offense on the way to S&P 8,500 - HSBC](https://www.google.com/goto?url=CAESmgEBxCJF13yNPpxYCwV71J94ujVQjrddYOR-dpT9xumGFHDDlZjVpJ5JwbDq-oQo9QTsBnSaXyj1gEJn3XzV62NSlZt4SaWM8GuXbl2kXWVvYIvo15LDRa5HXpiNLfD52mFAqDmTB4HRorkP_A4cPX1AWWHDs42IZ-FUU3TDlpC-wroLZY5qEdvfVQzQVtgPmAV0PlE5N_82VgzC&gsessionid=Jn4egvkgjWHEsSPsxC57xOO1wUcyEp8OKkEd0KEkYxiE3s-_4hXy-Q)  
  <sub>Seeking Alpha, 13 minutes ago</sub>  
  HSBC sees the S&P 500 reaching 8500 by year-end 2027, with 16% earnings growth and $425 EPS supporting its outlook for cyclicals.
- [State Street Communication Services Select Sector SPDR ETF (XLC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXX8WKblitzl8QgUwAtHxumzXaWOpUtXkey5fQusAa9o8T0gBNr8RrxNVPWHM1hMH7yzvw1FKB0ZGxc2DxuW5QUKfPubQV4StASoPzxOH0xtD_Gltm46Gmib6yh4Aw&gsessionid=Jn4egvkgjWHEsSPsxC57xOO1wUcyEp8OKkEd0KEkYxiE3s-_4hXy-Q)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest State Street Communication Services Select Sector SPDR ETF (XLC) stock quote, history, news and other vital information to help you with...
- [Bitcoin Buyers Step In, ETF Inflows Return After 6-Week Drought: Is The Worst Over?](https://www.google.com/goto?url=CAES1AEBxCJF1yJSWdjkgQ6kOHHB12pk99CM_vikZyxvQqNZHLYPT1glc6sShDkMQvmTwt7qgtiL5XbnSD_Z1SvV7vQZ-yQ2F46zqePnQ0faSfrZP6fBvpPiKBVqpMlYucfDzVZbKvQMqHNlZM758Ilj08S-n7_v7ES9ejjzFNOh4NtXin3uG3vwJC_bO4bhCsD7ZBUCWaWh3JrCHb5bXMrCYIUiNCFP-wHBAAfQ6zNqnP3ngKGGAigq3uNt70aYguW2HS16I4FuoXUVG0n0o8rNngXCeqqCzw&gsessionid=Jn4egvkgjWHEsSPsxC57xOO1wUcyEp8OKkEd0KEkYxiE3s-_4hXy-Q)  
  <sub>Stocktwits, 5 hours ago</sub>  
  Bitcoin (BTC) pulled back toward $47000 as new data suggested panic over its recent crash is subsiding, but one analyst cautioned that any recovery will be...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.52 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 117.80 (-1.1%), 50d 116.46 (+0.1%), 200d 115.44 (+0.9%); 50d above 200d
Momentum: RSI(14) 47.2 | MACD -0.183 vs signal 0.385 (histogram -0.568)
Returns: 1d +1.1% | 5d -0.7% | 1m -3.3% | 3m +5.1%
52-week range: 105.66 - 124.52 (now 57.6% of the way up)
Volatility: ATR(14) 2.30 (2.0% of price) | annualised 20d 27.2%
Volume: 0.20x the 20-day average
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
Three-year record: +10.8% a year | beta to the market 0.97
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
Weighted price target: +17.6% above the current prices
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
Share count change: 1 week: +8.4% (1.83B) over 10d | 1 month: +9.1% (1.96B) over 30d
Shares outstanding: 201.83M | fund size: 23.52B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.83 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 10.81 (+0.2%), 50d 11.37 (-4.8%), 200d 10.46 (+3.5%); 50d above 200d
Momentum: RSI(14) 46.8 | MACD -0.144 vs signal -0.152 (histogram 0.008)
Returns: 1d +2.0% | 5d +1.4% | 1m -1.7% | 3m -4.9%
52-week range: 9.02 - 12.47 (now 52.4% of the way up)
Volatility: ATR(14) 0.19 (1.8% of price) | annualised 20d 31.9%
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
Cost of holding this fund instead of sugar itself: -8.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -4.9%, commodity +0.1%, gap -4.9% | 6 months: fund +16.2%, commodity +31.2%, gap -15.0% | 12 months: fund +12.3%, commodity +20.9%, gap -8.6%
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
Share count change: 1 week: +3.7% (1.45M) over 7d | 1 month: -31.1% (-18.15M) over 30d
Shares outstanding: 3.71M | fund size: 40.13M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.89 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 17.18 (-1.7%), 50d 17.58 (-4.0%), 200d 18.14 (-6.9%); 50d below 200d
Momentum: RSI(14) 37.9 | MACD -0.150 vs signal -0.139 (histogram -0.011)
Returns: 1d +0.1% | 5d -2.5% | 1m -1.2% | 3m -15.7%
52-week range: 16.47 - 20.29 (now 10.9% of the way up)
Volatility: ATR(14) 0.23 (1.4% of price) | annualised 20d 16.1%
Volume: 0.15x the 20-day average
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
Cost of holding this fund instead of corn itself: -8.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.7%, commodity -16.8%, gap +1.0% | 6 months: fund +0.1%, commodity +7.3%, gap -7.2% | 12 months: fund -5.7%, commodity +2.5%, gap -8.1%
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
Share count change: 1 week: +3.5% (4.57M) over 7d | 1 month: +29.1% (30.24M) over 30d
Shares outstanding: 7.94M | fund size: 134.15M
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.94 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 33.46 (-4.5%), 50d 36.85 (-13.3%), 200d 37.70 (-15.3%); 50d below 200d
Momentum: RSI(14) 30.7 | MACD -1.211 vs signal -1.283 (histogram 0.072)
Returns: 1d -1.7% | 5d -3.5% | 1m -14.2% | 3m -17.4%
52-week range: 31.94 - 41.43 (now 0.0% of the way up)
Volatility: ATR(14) 0.73 (2.3% of price) | annualised 20d 32.1%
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
Cost of holding this fund instead of copper itself: -4.0% a year -- a steady drag
Measured: 3 months: fund -17.4%, commodity -15.6%, gap -1.8% | 6 months: fund -19.4%, commodity -17.1%, gap -2.4% | 12 months: fund -5.0%, commodity -1.0%, gap -4.0%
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
Share count change: 1 week: +2.5% (11.59M) over 7d | 1 month: -16.6% (-93.60M) over 30d
Shares outstanding: 14.73M | fund size: 470.42M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you add gold to your portfolio in 2027?](https://www.cnbc.com/2026/12/14/should-you-invest-in-gold-in-2027.html)  
  <sub>CNBC, 55 minutes ago</sub>  
  Gold has not a year this bad since 2013, with the precious metal losing 14% of its value year-to-date despite the equity and bond market stress.
- [My 3 Boldest Predictions For Dividend Stocks In 2027](https://seekingalpha.com/article/4977640-my-3-boldest-predictions-for-dividend-stocks-in-2027)  
  <sub>Seeking Alpha, 24 minutes ago</sub>  
  Three of the market's most unloved dividend-paying sectors could be among its biggest winners in 2027. I believe Mr. Market is dramatically overestimating...
- [Gold Prices Today: What Investors Need to Know About Gold’s Latest Move](https://www.google.com/goto?url=CAESrwEBxCJF10Kz5VE2FV_J1LPpX72fvT2Qve_xFoaToKpzJNCuRVzVHXOI_L7n676hI3p9t4eB9yOXcxzpHLJVfm_ZuXBRXISruiykDbvnA7qiRd2UTGRxIpqgTAVL2KS9Hhtnldk4fbDe9XdQxEkW8OexPLfAjrMpsEn2L2kKcSFqNkq2-WSQAi-AXqRBIicaczafAvOrgopaNfLc75RDJk3tSMbZsmOZ_zkmspsUwJg5&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>24/7 Wall St., 21 minutes ago</sub>  
  Gold futures are pointing lower Monday morning. Spot gold has slipped to about $3,701 an ounce, down roughly $37, or about 1%, from the prior session.
- [Silver: Far From Bottom, Don't Be Bull Trapped (SLV)](https://www.google.com/goto?url=CAESkAEBxCJF1_lDTEjnGyZNTyl4Q46fMka6CX1TnEaOO3VabvgG-DWhkJIH9iAUwapREtN1qvaupvIDMz1FPa7MAMOT951auoc5X2a1KqPPKYmo6kHU0F110eWBIBrAGqK9fPszyM0dfd1rc3XtWACLbScVJpQ6Y5FiKjXV_j_DeAhF1MdtA6-QZMPpHNhwe5TzOAs&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  I remain bearish on silver at $44/oz, with an eventual bear-market target around $20/oz.
- [Smartshares GLD ETF Announces NTA of $3.62249 as of December 11, 2026](https://www.google.com/goto?url=CAESrQEBxCJF1whR0Rxk--ZF5Xbd-iNLveTpnpIiRoIXs9uI8d5ZBAipwP2F8mQA5F03KFscKVQCQuvmjtOmMVzgUx4doHXy8KskgNiv5ZciXv2BH4iwh9ltKa7fokzW1O_qT7KBIK4VKN4Rwom88fh8-MVLvIsp6m_Iy6-GFzH_ikN9xXsogJ3Z0ik9-t5XsYjg3vPxrLbBT7BA7YuzQgpAhlyIvvnyB5qCe5Wpoqk2aQ&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Kalkine Media, 18 hours ago</sub>  
  Smartshares Limited NZX:GLD Smart Gold ETF (NZX:GLD) has reported a Net Tangible Asset (NTA) value of $3.62249 per unit for its GLD Exchange Traded Fund,...
- [Gold ETF vs Gold Mining Stocks: What Drives Returns?](https://www.google.com/goto?url=CAESgwEBxCJF138LaonhekU3pb64anQFiAegKpLh6JWE-DHzvqaS8WSma85nS-mP3BWUFlIcih2tsVTnTZKjilz_Lx3yJmgw9WzKeWchD7qrrAceZnLDjy-QVEZZ4eW4XHm2YVuPBj_neU3E0Y8-KwnFja1Ev_iMVzB7VhLTRpwJ5sDZZ0K1uQ&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Markets.com, 23 hours ago</sub>  
  Compare gold ETFs, gold mining stocks and physical gold. See how they performed in 2026 and what drives their returns, costs and risks.
- [Precious Metals Royalty And Streaming Companies - November 2026 Report](https://www.google.com/goto?url=CAESqQEBxCJF17c714WLq0ncxSqYS5EbjO1DbtLx62UMNacufyS5K-YBn5yuy98Ih4gBks7yFo-WfumUktKZW4QdhjbMerhZi5eb9OxjWkK598zzgBVWNkCP9Oy-x2NQhqmQmmOe4Ex0ja0QIPxOe-F0-lcICd91-kX6j6ELwJ57Rb1s-SUMMtnIS6pRkBVgRbi1KazUSJEtDaNitFMABbnz7SWGFMMKlTDiGZO9&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Seeking Alpha, 13 hours ago</sub>  
  The Precious Metals R&S Index increased by 12.14% in November, and the Precious Metals R&S Equally Weighted Index declined by 2.52%.
- [Gold's Worst Year in a Decade: 5 Likely Recovery Drivers for 2027](https://www.google.com/goto?url=CAESpAEBxCJF16XqEvuUHB4ggAANiql5bfMaI5PmuBHPykWPLRJDFAzswrxYAVV0lilHe_I8ZjTsRuoc79MA3RWtIUC0VeHEKz6hVTlo_tbAfNK_CmfHysiEOM_3wV9bBRjcKa66lcE5X4to14j1fwra3vS0ywGU5aHoMQAZ56IVCAmIGC_7p1BKLkI92Ryvzjk_r4AWx82FhDYaAasxX4-acVXMhPSdnQ&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Zacks Investment Research, 1 minute ago</sub>  
  Gold is heading for its worst year in a decade. Can five key factors, including a weaker dollar and central bank buying, fuel a 2027 recovery?
- [GLD Jan 2027 309.000 call (GLD270122C00309000) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESfgHEIkXXOaZjfcgIfb3Qd4ZMeHw4Gl43CYC7I0Eq7PPoSBkdnTH0nxhwuCRhLJIsxvBW0RZMIev4OwThpzFct47GDpxeiIxOCUtRsWQICl4t-2NoWJVxMul0SUqeg-JdYKjhwnOt8qk3awYTjdPZPIjYtUIeu-0KBBTzqfyHUQ&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  GLD Jan 2027 309.000 call (GLD270122C00309000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [GLD May 2027 360.000 call (GLD270521C00360000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXXpHGPGLHqztOWyqVYxCd7pDa7WpgY8ciCNxtennrjKb6H5BhTLEzKHjXP1lTsh6XwDWQHHqRljCgysBDs0EMzgxGBKI4u9U2bS1jk_auBrHYFBxPXzoUa5EC8qVzKSTG-A5W5Rha7-4u_WkQNg&gsessionid=4HJsOccHv0xLv9GsJn8pqZCT5qbdFBHIpzJPwu5CPKXgPKwMAvFJlQ)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Find the latest GLD May 2027 360.000 call (GLD270521C00360000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 337.42 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 338.65 (-0.4%), 50d 359.08 (-6.0%), 200d 396.21 (-14.8%); 50d below 200d
Momentum: RSI(14) 43.3 | MACD -4.922 vs signal -6.700 (histogram 1.779)
Returns: 1d -1.0% | 5d -2.6% | 1m -4.9% | 3m -14.4%
52-week range: 322.87 - 495.90 (now 8.4% of the way up)
Volatility: ATR(14) 7.56 (2.2% of price) | annualised 20d 32.5%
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
Cost of holding this fund instead of gold itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -14.4%, commodity -14.2%, gap -0.2% | 6 months: fund -14.9%, commodity -14.6%, gap -0.3% | 12 months: fund -14.2%, commodity -13.8%, gap -0.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 260.30M | fund size: 87.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Silver: Far From Bottom, Don't Be Bull Trapped (SLV)](https://seekingalpha.com/article/4977603-silver-far-from-bottom-dont-be-bull-trapped)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  I remain bearish on silver at $44/oz, with an eventual bear-market target around $20/oz.
- [Are These 3 Gold and Silver Mining ETFs Worth Buying After the 2026 Sell-Off?](https://finance.yahoo.com/markets/commodities/articles/3-gold-silver-mining-etfs-145500655.html)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Amid Fed rate moves and a tough year for gold and silver prices, GDX, GDXJ, and SIL offer mining-stock ETF options with differing concentration and risk...
- [Silver Rate Today 14 Dec 2026 - Live Silver Prices Per 10gm & kg](https://www.google.com/goto?url=CAESYgHEIkXXMv6KNMJh7vw0e_8ofrWkPgnQZwV7IVXFYLGrrd6q9DjjC_S_temv_UfPedgl79nTAl-_OrF70-y952Can-890UcXRRp18h2N59D_WX3JxtAcTMwX41ZS2pjr51Gh&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>Kotak Neo, 4 hours ago</sub>  
  Today's benchmark silver rate in India is ₹1,85,900 per kilogram. Track daily silver price trends and historical rates to stay updated before buying or...
- [Pan American Silver: Juanicipio Shines, But Gold Headwinds Keep Shares Fairly Valued](https://www.google.com/goto?url=CAEStwEBxCJF1zeBLWmFGJ6hFE1BjqelF-tCPCyJE0CfNuLPx9XF_gYkdF5BWt5h2FxERJuNmBMo5h5iJUaDFZeIrLtKVlODufCg37ig094rbvVIr59EWrbJinIdmsxtk0Jqxbda6w57-Ms7Yep0m7d62ibvI8GLV85Hm5FK-ue5FEMOet5Pt92SV_RpmIlcXLV8kjI2HH4uYF9ZjDN3Q_6sgOo010j1cpl2nEgqNIcVssXKyGBfG64JIPo&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  Pan American Silver's Juanicipio benefits are maturing, while silver growth slows and 2027 gold production is projected to weaken.
- [JPMorgan 2-Year SLV Buffered PLUS Priced December 2026](https://www.google.com/goto?url=CAESmQEBxCJF1whnJ9AWV_wqRKfdUe-PNm8H4-zzqq3wYeAYt2UJJtR55UpGZSWGjLS374f3cwLtxEp4K5MQDJUABr8ytsjICdNYyU2IoQ8tSXeihNG90uXKdKzXvRRsuyHl8NMN7Nj6Nt2JjvWYhqgDkmqlM-gK7qKnVTqAAnS-UEVPf1WaacQiZDyuexjMJokaaoOsueoB_coKZNs&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>kalkine.com, 4 hours ago</sub>  
  Underlying: The product is linked to the iShares Silver Trust (Bloomberg ticker: SLV UP Equity), with a stated principal amount of $1,000 per Buffered PLUS...
- [Silver Rate Today in Thane (14 Dec 2026)](https://www.google.com/goto?url=CAESfQHEIkXXz5F4yo5WR9Gg_IW2n_FOFgpK-0U9FIjnaWqG-QIBznvlQoIGbHxJ79-9lxbmbCWZj_EL7_QM46eGhHrB-40oIXHxLmDLr0Wq5ef5rQJm-ffsLz5hGx9pOyBBQQ_jQp0P6cuR9wjJCIcSh6z6QvtiIHVb1zJ4Yi4j&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>Kotak Neo, 7 hours ago</sub>  
  Today's silver price in Thane is ₹1,85,900/kg or ₹1,859/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [My 3 Boldest Predictions For Dividend Stocks In 2027](https://www.google.com/goto?url=CAESmQEBxCJF1_hQ1lxAvUQ6tiV9nAknmxAXTO1eQgQBEr1CNf5RH-yiWkblaJdJgqGrFeOzCaYPXaIEZJ0LIp-um_RokMyL565IJfPfCfC0LuCN_J8jeAe_TrPFDPXtiA0o97LMAO6arcrolA18Hb2xrd02uX_nV46xSb9F1uI57g9RdyVqP6mjgURgO3WElwdO6PTzxxr6PBammRM&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>Seeking Alpha, 24 minutes ago</sub>  
  Three of the market's most unloved dividend-paying sectors could be among its biggest winners in 2027. I believe Mr. Market is dramatically overestimating...
- [Precious Metals Royalty And Streaming Companies - November 2026 Report](https://www.google.com/goto?url=CAESqQEBxCJF1863Hv3op5Tb0l3iWJN1SfcUlMulTQ0DjbQI9mDJlrepAyMFKCMMC6PrHAsK6puGFwrfMg80VnLPiRDVGE3Np12OA-W5wROJvokCJloHt0layl_Qksit6GxppUTdaAH_Hq8HG3IwyUmLwKs7fmE_8swJ1rPi_kLxRLDrYuCpvOyr2KzcuOd3fkpfj7cBOH3eYPNCNbrw1wxenzwX-jYAGVqV4aue&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>Seeking Alpha, 13 hours ago</sub>  
  The Precious Metals R&S Index increased by 12.14% in November, and the Precious Metals R&S Equally Weighted Index declined by 2.52%.
- [Silver price today: Silver falls, according to FXStreet data](https://www.google.com/goto?url=CAESuwEBxCJF1yKCSUP1Z0di7KxjNxH0MNNs7HuiYOHz3_ViUs5abzPtPXWO5-ySLwVujSGbGZ7jfPhOwfh8NFSK5mUBIfal-0w1x5cNW4cLr9dSMejENzDbRLP3guux8U8fUmpnxuRellF7dQZ6AkR7vWz_qAvnPD_iaWkgUbKUzye_6VC7ROBEB_zz7j35lokuKw3SZr0-j7l1U0Efn4P8cH0LCweW7rMlvCKp0StUY72C_zU-m1o8WZoSNFXG&gsessionid=N8LsNxMJZWPZNAA3e9_o3cJqXs6iVNl-XxzcwQ9bACRXD8c1TU0UZg)  
  <sub>www.tmgm.com, 5 hours ago</sub>  
  Silver prices (XAG/USD) fell on Monday, according to FXStreet data. Silver trades at $42.93 per troy ounce, down 1.56% from the $43.61 it cost on Friday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.46 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 39.85 (-3.5%), 50d 45.72 (-15.9%), 200d 58.43 (-34.2%); 50d below 200d
Momentum: RSI(14) 38.3 | MACD -1.641 vs signal -1.982 (histogram 0.341)
Returns: 1d -2.2% | 5d -6.0% | 1m -14.8% | 3m -33.2%
52-week range: 36.84 - 105.60 (now 2.3% of the way up)
Volatility: ATR(14) 1.68 (4.4% of price) | annualised 20d 61.5%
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

```text
Cost of holding this fund instead of silver itself: -0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -33.2%, commodity -32.2%, gap -1.0% | 6 months: fund -39.4%, commodity -38.8%, gap -0.6% | 12 months: fund -33.3%, commodity -32.9%, gap -0.3%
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
Direction: flat (1 month)
Share count change: 1 week: -16.2% (-3.98B) over 10d | 1 month: +0.3% (69.75M) over 30d
Shares outstanding: 535.62M | fund size: 20.60B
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
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.20 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 26.13 (+0.3%), 50d 26.34 (-0.5%), 200d 25.57 (+2.4%); 50d above 200d
Momentum: RSI(14) 49.3 | MACD 0.056 vs signal 0.022 (histogram 0.034)
Returns: 1d -0.5% | 5d -0.1% | 1m +1.9% | 3m -6.3%
52-week range: 21.71 - 28.14 (now 69.8% of the way up)
Volatility: ATR(14) 0.26 (1.0% of price) | annualised 20d 13.0%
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
Cost of holding this fund instead of soybeans itself: -0.8% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -6.3%, commodity -4.1%, gap -2.2% | 6 months: fund +8.5%, commodity +13.0%, gap -4.5% | 12 months: fund +14.8%, commodity +15.7%, gap -0.8%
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
Share count change: 1 week: +0.0% (2.39K) over 7d | 1 month: -6.0% (-2.37M) over 30d
Shares outstanding: 1.42M | fund size: 37.24M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.88 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 10.24 (+6.2%), 50d 10.18 (+6.8%), 200d 10.79 (+0.7%); 50d below 200d
Momentum: RSI(14) 57.4 | MACD 0.207 vs signal 0.080 (histogram 0.127)
Returns: 1d -3.4% | 5d +10.9% | 1m +4.0% | 3m +3.2%
52-week range: 9.00 - 16.90 (now 23.7% of the way up)
Volatility: ATR(14) 0.46 (4.2% of price) | annualised 20d 64.8%
Volume: 0.12x the 20-day average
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
Cost of holding this fund instead of natural gas itself: -8.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +3.2%, commodity +32.6%, gap -29.4% | 6 months: fund -4.9%, commodity +23.0%, gap -27.8% | 12 months: fund -16.9%, commodity -8.5%, gap -8.3%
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
Share count change: 1 week: -22.9% (-132.31M) over 10d | 1 month: -15.8% (-83.35M) over 30d
Shares outstanding: 40.88M | fund size: 444.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 130.50 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 137.57 (-5.1%), 50d 147.56 (-11.6%), 200d 133.56 (-2.3%); 50d above 200d
Momentum: RSI(14) 37.1 | MACD -3.864 vs signal -3.429 (histogram -0.435)
Returns: 1d +1.3% | 5d -3.7% | 1m -10.7% | 3m -19.4%
52-week range: 66.17 - 169.53 (now 62.2% of the way up)
Volatility: ATR(14) 4.52 (3.5% of price) | annualised 20d 41.8%
Volume: 0.24x the 20-day average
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
Share count change: 1 week: -1.2% (-22.55M) over 10d | 1 month: +1.6% (28.17M) over 30d
Shares outstanding: 14.02M | fund size: 1.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.02 on the week) | 5-year 4.72% (-0.12 on the week) | 10-year 4.87% (-0.13 on the week) | 30-year 5.25% (-0.11 on the week)
Yield curve, 10-year minus 3-month: +0.62 points -- upward sloping (normal)
US dollar index: 105.76 (+1.12 on the week)
Volatility (VIX): 23.24 (-0.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.78% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.35 (bar of 2026-12-14), from 500 daily bars
Trend: vs 20d SMA 21.23 (-4.2%), 50d 22.34 (-8.9%), 200d 23.61 (-13.8%); 50d below 200d
Momentum: RSI(14) 27.5 | MACD -0.495 vs signal -0.462 (histogram -0.034)
Returns: 1d -0.3% | 5d -3.3% | 1m -5.7% | 3m -22.7%
52-week range: 19.88 - 28.00 (now 5.8% of the way up)
Volatility: ATR(14) 0.35 (1.7% of price) | annualised 20d 19.3%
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
Cost of holding this fund instead of wheat itself: -6.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -22.7%, commodity -22.9%, gap +0.2% | 6 months: fund -9.7%, commodity -4.8%, gap -4.9% | 12 months: fund -1.5%, commodity +5.1%, gap -6.6%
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
Share count change: 1 week: +3.8% (7.65M) over 7d | 1 month: -5.2% (-11.31M) over 30d
Shares outstanding: 10.21M | fund size: 207.75M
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

