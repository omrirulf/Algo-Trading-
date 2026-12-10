# Daily report

**10 Dec 2026, 17:04 Israel time (15:04 UTC)** · 80 names checked · 0 traded · 60 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 12 | 4 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 7 | 34 |
| Commodities | 9 | 0 | 1 | 8 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +0.74R, following the price. Stop-loss raised 699.25 → 703.44. |
| India (INDA) · Sector or country | **Stop raised.** At +0.10R, following the price. Stop-loss raised 53.93 → 53.73. |
| Nvidia (NVDA) · Company | **Stop raised.** At -0.08R, following the price. Stop-loss raised 153.52 → 152.62. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +1.45R, following the price. Stop-loss raised 106.92 → 106.95. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.72R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** +0.00R, holding 2 shares. Stop-loss 1223.31. |
| Caterpillar (CAT) · Company | **Holding.** -0.15R, holding 1 shares. Stop-loss 542.28. |
| Canada (EWC) · Sector or country | **Holding.** +0.47R, holding 119 shares. Stop-loss 57.36. |
| Japan (EWJ) · Sector or country | **Holding.** -0.02R, holding 76 shares. Stop-loss 87.99. |
| Spain (EWP) · Sector or country | **Holding.** -0.22R, holding 120 shares. Stop-loss 55.77. |
| HDFC Bank (HDB) · Company | **Holding.** +4.46R, holding 51 shares. Stop-loss 27.44. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.72R, holding 97 shares. Stop-loss 70.73. |
| Eli Lilly (LLY) · Company | **Holding.** +0.11R, holding 3 shares. Stop-loss 1367.29. |
| Microsoft (MSFT) · Company | **Holding.** +0.28R, holding 10 shares. Stop-loss 484.11. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.54R, holding 5 shares. Stop-loss 39.99. |
| Procter & Gamble (PG) · Company | **Holding.** +2.28R, holding 2 shares. Stop-loss 171.94. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.27R, holding 1 shares. Stop-loss 193.52. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** -0.35R, holding 1 shares. Stop-loss 37.59. |
| Oil (USO) · Commodity | **Holding.** +0.02R, holding 28 shares. Stop-loss 145.06. |
| Exxon Mobil (XOM) · Company | **Holding.** +0.09R, holding 30 shares. Stop-loss 157.13. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML: Buy But Its Biggest Threat Is Not China, It's Washington](https://seekingalpha.com/article/4976690-asml-buy-but-its-biggest-threat-is-not-china-its-washington)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  The bull case for ASML: Q3 productivity upgrades lifted gross margin to 57.5%, while proposed export controls threaten China sales and installed-base...
- [ASML Dec 2026 1605.000 call (ASML261211C01605000) Interactive Stock Chart](https://finance.yahoo.com/quote/ASML261211C01605000/chart/)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1605.000 call (ASML261211C01605000), analyze all the data with a huge range of indicators.
- [ASML vs. INTC: Which Semiconductor Stock Holds More Promise?](https://www.google.com/goto?url=CAESzAEBxCJF1wJynNFXbBMd6W8gb-cgWsFt0EWo0V89BlR-oVxQXjNzDSdGC626Rpzr6Ojh626shUr5tWkd-EfYxHRHrSyeTzPdV-Am2TeC58nvSNvrGfJTinhoFjC6brPSRsOZiMwDDcFrKGuU9VahWCKWDM64swnJ9dq22s5SC_RgClNZXKBZmDiQgqkjTziUvRf6sfABT7c_X6LOX9bu85WbueMNwV_lD9hG66SpilHbCvS41uU6dYxpVp9TG5NoKRuqL622HB5HGxcNYds&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>The Globe and Mail, 11 hours ago</sub>  
  ASML Holding N.V.ASML and Intel CorporationINTC are key players in the semiconductor manufacturing ecosystem and are positioned to capitalize on growing...
- [ASML Dec 2026 1600.000 call (ASML261211C01600000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdgHEIkXXrxnin8QODAUYciInJVS86Mcwf98qBQzGfNfPwvhh_j9d2br600KOB4lsZQyGLTC522NwZhklRE4lFgeOi7tfmboJt9MKpF9gDth8kiv7zrjFZmyCQbfUZom02EwFv6NS-Gwz0Ugc1MA_KJXbuxXTftU&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1600.000 call (ASML261211C01600000), analyze all the data with a huge range of indicators.
- [Can ASML Capitalize on Growing Demand in the Global Smartphone Market?](https://www.google.com/goto?url=CAES2QEBxCJF1z6gDNM01n1TBYgnG7LUokuZSh2RZaSrZRwPmTl2R-c4vcno6MiSFd3XTU5eTdxyO8NWs_6eXANltXoEWXBv2VWV8XeooNDovn8YuOCO-civRXjyeGFHy9v2yoT2Ci1Ml1uAVtoG8D2iqJab2iEuonf7oxqSi2bMze7EPfR9KnjGUFyA0mqTfsDInjWkCKj20ml7wlds0jMD64NaC5Y27urKiH7d5Wg-DRWqf6V88b7wHV7Yx07fYY5pf0oxTFbqdyjhBLfiPZXU_7oEYoG0mNUJBgcy&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>The Globe and Mail, 10 hours ago</sub>  
  Detailed price information for ASML Holding NV (ASML-Q) from The Globe and Mail including charting and trades.
- [The Zacks Analyst Blog Highlights ASML, AbbVie, Tencent, Canterbury Park and Autoscope](https://www.google.com/goto?url=CAESnwEBxCJF1_Pz4jymTuUOqandu4QZEEaNbpWR8an0MXgTFYbInmNkpCmoLvNtw0qmnj5vOqrhtyuJDmUM8Th9eCg_K87YXpqPXMUEDsRSDgLZpfDnQ8pO2mpAL8RH0JoIX45r492AoNPdPhD5_21nsEYpHELCMlBY4Bp07gTGZEPX7cWM2tbqNN8yX-5R1Z-reH9Fe9g0oecPRxFUFEuFTow&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  Chicago, IL – December 10, 2026 – Zacks.com announces the list of stocks featured in the Analyst Blog. Every day the Zacks Equity Research analysts discuss...
- [Top Research Reports for ASML, AbbVie & Tencent](https://www.google.com/goto?url=CAESnQEBxCJF19reEbC3TVXXwA7KTR3Xq67WVwwFmAMyj2J86RQTwLz72-FyzNFU5_tXxma4eo4wTwkNwZmg48qR_vh6xv6XLZ0AMRbzJe1xyICQ8kMuBTXTEWhmb8eiWW1iDleeSrzYWNo18iXc3JwoVcagR6EhNHts1nih-3ckbcPzPW2_JVL9Tc4I6tJcqMt_16u492nIy70JbwiO-xfe&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  New research reports on ASML, AbbVie and Tencent highlight AI-driven demand, promising drug portfolios and profitability challenges shaping their growth...
- [ASML Dec 2026 1755.000 call (ASML261211C01755000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXY8BAU3z9s21kUw1aC5RrSRYiwXUgl6coGuo_mBskOMCtWU41vxjyVavir_mUwu29PhRMrl50DtCMflSPPGu2H6KD7KWdwqMYRWcPaWdeXADuCq5NEejemgOlrlFJlAkRBeQiBLZfCNjvMSkpB8URilqtBoM&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1755.000 call (ASML261211C01755000), analyze all the data with a huge range of indicators.
- [ASML Dec 2026 1260.000 put (ASML261211P01260000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX3N9yvRVIoJh22RJxACY1eFd1zfvhsHjOststp47ulUJWkd-XotPqrzCIC9dIgV4fIjt7jV2atJicGdDmbx4TTc7UL1Hnv9MeWhSHcmjcsO6SG8QPd8TCYD8zlGdY51Xzxy0HvNwqAdh6g8yMhyI&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest ASML Dec 2026 1260.000 put (ASML261211P01260000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML261224C00800000 Interactive Stock Chart | ASML Dec 2026 800.000 call Stock](https://www.google.com/goto?url=CAESbwHEIkXXlTWNXfTip3-8l7946FIiPEJiaQ9Ev70R8ot5JZMSv1K8utDT6CPzxOUwXdi-kFjte0rd3eSpHyxJk8LqyMJcM9KvxcMwsPHcLdewVyoJ77DHXIBessUPYCHbJfrFrczvidz23Udo22Ou7A&gsessionid=s3NwPGxYR3IS-9GtzCyDpuTbdUYb21f1rYsrcKx1AUHSo_gbEIIffA)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,305.29 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 1,353.90 (-3.6%), 50d 1,526.98 (-14.5%), 200d 1,593.73 (-18.1%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -57.143 vs signal -64.834 (histogram 7.691)
Returns: 1d -0.3% | 5d -4.6% | 1m -13.4% | 3m -23.1%
52-week range: 1,015.43 - 1,989.44 (now 29.8% of the way up)
Volatility: ATR(14) 57.32 (4.4% of price) | annualised 20d 55.2%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 503.00B
Valuation: trailing P/E 32.21 | forward P/E 20.39 | P/B 1,120.61 | PEG n/a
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
Price target: mean 2,068.25 (+58.5% vs last close), range 836.37 - 2,842.31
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

- [Steyr Motors AG (4X0.HA) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/4X0.HA/chart/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Interactive Chart for Steyr Motors AG (4X0.HA), analyze all the data with a huge range of indicators.
- [Red Cat Disappointed Investors. Here’s Why It’s Still Worth Watching.](https://news.clearancejobs.com/2026/12/09/red-cat-disappointed-investors-heres-why-its-still-worth-watching/)  
  <sub>Clearance Jobs, 21 hours ago</sub>  
  After a setback in a U.S. drone competition, Red Cat is looking to unmanned boats and demand from Ukraine for growth.
- [CAT Dec 2026 955.000 put (CAT261211P00955000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX6VZQY56V7OQLtakGvKNtIKvZRFWgLYQ6oftlXXH7ITo1ID8Njy8FsMsw6hggmEdwwonhtZCLEtlY5qeM04iYypomc2Q-iOoyDD042tDPkTLorPvMYmibtppkrC9eIuUOR1TpLZ-c2NzeLumsKyIeleufmQ&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Interactive chart for CAT Dec 2026 955.000 put (CAT261211P00955000) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 557.500 put (CAT261211P00557500) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXPaOXBFQnFc-TCkfQphvbKyI80QBPKKFx1xNYDo3WeNNVyum108LkMbbTSZQ4apkkEBOh3zy4gC9WONUCM85hl8X9mZ-aSOM0iarejgwqqM1kJHdDmxydjY-raFWCF6jLMezdyusZ2tUSG2Eq1cv_gA831w&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for CAT Dec 2026 557.500 put (CAT261211P00557500) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 557.500 put (CAT261211P00557500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXD8kLxan5jNZ7i8q8QoS3-Nh3lpZJuX8AlT9DTAW4f_jJoksNCZn4JBBi-jlTaTuccpE9325cXy-GgE7ZV67G54N0I6hwNkzd6PdxOJeR7uoWk9d6_EI_zcoqirrwlnVXyS550mavdR_SfuRRIg&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest CAT Dec 2026 557.500 put (CAT261211P00557500) stock quote, history, news and other vital information to help you with your stock trading and...
- [CAT Dec 2026 515.000 put (CAT261218P00515000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXjPl1Meb_z2lt0FfediDr0GItT2beqwkz6vIZ7f9zucxE4qXNHKCDEEkc-ajV3bRx8HGMS1mxePdIbTbqYMwaYJ72rhc3AQi_AR-nZCillVmfNsXxXvdbXbuyBYd0r4tWDmyh_HL2LIGFvYi2DTFztmlllA&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 515.000 put (CAT261218P00515000), analyze all the data with a huge range of indicators.
- [CAT Sep 2027 370.000 call (CAT270917C00370000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXEg-ViyIMVcknRTu6Jnn-d_0janj94EzWa1ojjtNUDH62QshgT9NzkrE-qlSiDbArwF5PKWcedKVu6UNoS2Rxum0hkIXTr71FNyg9gQT_vSUllFIBD4uFQR6Q0aPKa6rUpYweXy95NTgm-4cKYA&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest CAT Sep 2027 370.000 call (CAT270917C00370000) stock quote, history, news and other vital information to help you with your stock trading...
- [CAT Dec 2026 790.000 put (CAT261211P00790000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXWUKl-ccB63UvWQ240C_tXWvXDE2a3-hePULvVdhUPYFQlfh9qs_PqvtzS6EJ1e--LXjAdvfThgMPe31-DTGO6Q_EgA4F8aDF7KSuZcnrY_6VR1NoVMJq2maDENNLb3VawUsp9BLRYmSmwzqZOg&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Find the latest CAT Dec 2026 790.000 put (CAT261211P00790000) stock quote, history, news and other vital information to help you with your stock trading and...
- [CAT Dec 2026 785.000 call (CAT261211C00785000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXGaFGYebyBPCVRhogoij2O_4jhjop57mN8NfQjZFJCRgHSgRvzK0t7gP2PJakR0azjGYhAGEYUFG4QEHEMIPc-yqiQm91UIzEse15nSJn9o3bitMI88u8tgLosHM6GekqhXT9lssIhQhmCB1vo8n-0qzkDQ&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 785.000 call (CAT261211C00785000), analyze all the data with a huge range of indicators.
- [CAT Dec 2026 532.500 put (CAT261218P00532500) interactive stock chart – Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXPsgNgGZNInWTNkJghsb7_mRmtYwGad16KesRHR5mczFrv5RKhgypjKlGI3OXTXf7HMmCmQG731dKo1UOgs8typK3CJUgR385Gpj717zmOAZn6blJ_F2mN6kcnjmxE3Agph5DvDzt67Z-AVSK0SIHwcIHDg&gsessionid=htNuMqzqYEQMFxXRePR8Y2CVMJEa2A-bDiaO133GTFg_7qSUDmgsJg)  
  <sub>Yahoo Finance Singapore, 11 hours ago</sub>  
  Interactive chart for CAT Dec 2026 532.500 put (CAT261218P00532500) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 551.06 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 566.52 (-2.7%), 50d 652.19 (-15.5%), 200d 791.72 (-30.4%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -19.794 vs signal -26.105 (histogram 6.311)
Returns: 1d -4.1% | 5d -7.6% | 1m -5.7% | 3m -32.7%
52-week range: 510.45 - 1,064.90 (now 7.3% of the way up)
Volatility: ATR(14) 24.71 (4.5% of price) | annualised 20d 49.7%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 252.16B
Valuation: trailing P/E 21.19 | forward P/E 17.13 | P/B 11.74 | PEG n/a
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
Price target: mean 802.84 (+45.7% vs last close), range 575.00 - 1,027.00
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

- [ESLT Dec 2026 680.000 put (ESLT261218P00680000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ESLT261218P00680000/)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest ESLT Dec 2026 680.000 put (ESLT261218P00680000) stock quote, history, news and other vital information to help you with your stock trading...
- [ESLT Dec 2026 810.000 put (ESLT261218P00810000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/ESLT261218P00810000/chart/)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Interactive Chart for ESLT Dec 2026 810.000 put (ESLT261218P00810000), analyze all the data with a huge range of indicators.
- [Israel stocks lower at close of trade; TA 35 down 0.83%](https://www.google.com/goto?url=CAESqAEBxCJF11BXExaEXsIrmu3Ztm5UTKMl_g-Lhf1igdeJtFRmp5bY-aZtrovdkjzonPeUJ-c1DWgnBcZg5p4ssa3bG1DyJqKXneh3i3a-OXLKTOd5Uj2I_gIikn_jidwaBv3ZGIGKoTKz0vsKv1wxctzeIGHAJe78dkgxilcKfqZMn_5MANJd7gygncW6gWCzWYfLg0yyz_hbyeuqZ0IEBqHT_Zhxn0x0azA&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>Investing.com, 23 hours ago</sub>  
  Investing.com – Israel stocks were lower after the close on Wednesday, as losses in the Banking, Financials and Insurance sectors led shares lower.
- [Bitcoin (BTC) Price Today | Quotes & News](https://www.google.com/goto?url=CAES_AEBxCJF13VQJlJ873YqzotmFULaiNpdB9QtNgorPSBRKHfeZE5Jtr8LDPXdtr0D-qb1CvENRGuaKeNDpaibSl6DhKecPKmasOdVlZf7ArHM9KlDOwrrFS5lPe1yI3dYpy96zd0hm-LqIzQuwb-pH3C5DRT0onLuvwskN-DAfb8az3BUmFbDR_VAnnnCN18_31RIVWKeLWwfQLD7KgCvXNYrtIH57FnRjV0MOL78hgLZh21BN4D_2h04pIC-4ouI7zE9_JiZ5MSoJiqMTE8OiqR7T5HcmtPj1KeUtZO-6ta8QZvFrlMdoBkJ1Lpu8zkMtvDqSDGoECYrl6ssKbU&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>Moomoo, 21 hours ago</sub>  
  Stay updated on Bitcoin (BTC) prices, history, and market news with the moomoo crypto trading platform for informed investing decisions.
- [Can NextVision Stabilized Systems (TASE:NXSN) Justify Its Valuation As New Orders Run Through 2027?](https://www.google.com/goto?url=CAESowEBxCJF12UGczBV03yTX76SHzWLXu2FQDPoRcLRU5r81_zfhKNmOGsxgTPf6-ux3jK-RUdp3L7K1wj4F_cMiJ65SB3TfPYvoezIAKP5lwUFBbPx48my75AIp9hhex01EAbTdVPH2YIwgR3j4oJySf2_WnDaRaUe_-3iDzMQy3kFQzuG1geYosEjcKBWydPdNKDUK-DVebV6SCKka8c59wZTJ280&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  NextVision Stabilized Systems (TASE:NXSN) has reported two sizeable December orders from unaffiliated customers, together worth about US$83.5 million for...
- [Wed: TASE lower as haredim join coalition](https://www.google.com/goto?url=CAESkQEBxCJF19qSb_Rg6rBigvt_7F1aoc3M9JujJBOpeBktDeg4f3B53Y4pkQw9XTlDkSnnnayfKq9ze4s-JCmF7jMqykk245OQXLD7f0wM5ZgcNQuEhAFyboZ1FnQ6Ub1E8TukcYc6rBqcMMhvKqgMyO1KD132dLUSEssc5KE0aFpkp3-PkhxD39lNvhDe2o0nFWIG&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>Globes - Israel Business News, 22 hours ago</sub>  
  The Tel Aviv Stock Exchange fell today as the haredim joined the government coalition. The Tel Aviv 35 Index fell 0.83% to 4,119.17 points, the Tel Aviv 125...
- [Moog Inc (MO7A.HA) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXWVRvePetMSiDXk6eI1efIpv6Y9ryHhM2SAtRVO2AuDn4mGdkanmO5v9aAUWG6rmmYFpYPvdcT55lN0hl_GWn8OtI6gX6mmnbOao3o0kJU23J_3xagGQpcb-Tpo1fpWQdW6vlpNkQyh5ILN2Bqw&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  Find the latest Moog Inc (MO7A.HA) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Elbit Systems stock: UK drone-engine subsidiary sold](https://www.google.com/goto?url=CAESrQEBxCJF19G5UaBS5C1ZCOAYLFVdBxQWmHp1uxF4gcDjccdaQ-DOwePErrGhKMq0ha3bamIGfenfD9Zw2Vp3eXieL6jXm5fV0_6e6aeycdBdcGLvoEDGYFAklV1bxA9mcIMLAF9NlIyX23vu1_cVmjETVyodkji2vCMIMbIfO0XdEgUV_OQuQ4FQomUnWGBi2grxFIq07-hVuvyh5r5gZy2p1D6ca6xWCsScT1U7KQ&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>ad-hoc-news.de, 22 hours ago</sub>  
  Elbit Systems stock is in focus after its UK subsidiary UAV Engines was sold to Breal Group. The buyer says the business is no longer linked to Elbit.
- [Elbit Systems Wins $150M Contracts — CEO Sees Role In Shaping Future Of Battlefield Connectivity](https://www.google.com/goto?url=CAES2gEBxCJF1_Uat9lVU1Emx_pW6WhLjKsF3DvC7k-yA02LRIbEoTIUDX6JYbuEWLj9zmnNVKdxKG2vbyEHvEFldAM-ddl2qwyrADj_Ey1sP9HUTBA8q4POWSyYCwfFkcvi5AVTfASJz0QMiwf7NdmjJBeVH-2fcK6KAGubNP60W-jZlCCpGxhe9SOp2zJsPe6oJi8NrFVGYQzebxOFGu2GnDbqYbWg1apg4_pBv9R6epuLPZczERyP2DPMDeTjkjeWLKRp3_WqwYgspYunW7FWiddkUAslnTjGpxVuww&gsessionid=Pgp-5e-SS3AmBH9LhPJDs4mx2bjtAEnGSKKOGjwBT9OxX0Tb97sicA)  
  <sub>Stocktwits, 13 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) announced on Tuesday that it had secured contracts worth around $150 million from an undisclosed international customer to supply...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 748.77 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 705.23 (+6.2%), 50d 715.80 (+4.6%), 200d 785.55 (-4.7%); 50d below 200d
Momentum: RSI(14) 57.8 | MACD 7.066 vs signal -0.938 (histogram 8.004)
Returns: 1d -0.7% | 5d +1.9% | 1m +1.2% | 3m +2.9%
52-week range: 500.73 - 1,014.33 (now 48.3% of the way up)
Volatility: ATR(14) 21.68 (2.9% of price) | annualised 20d 41.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 35.10B
Valuation: trailing P/E 51.39 | forward P/E 36.76 | P/B 7.68 | PEG n/a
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
Price target: mean 837.33 (+11.8% vs last close), range 739.00 - 935.00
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
  Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis · IBD STAFF · Updated 12:23 PM ET 12/09/2026. Alphabet Cl A (GOOGL).
- [Prediction: This Will Be Alphabet's Stock Price by the End of 2027](https://finance.yahoo.com/markets/stocks/articles/prediction-alphabets-stock-price-end-195602704.html)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Alphabet (NASDAQ:GOOG) (NASDAQ:GOOGL) shareholders haven't had a great 2026. The stock is down nearly 10% for the year, even as the S&P 500 (SNPINDEX:^GSPC)...
- [Google Search Stock Charts With Links To AI Generated Financial Research](https://www.google.com/goto?url=CAESjAEBxCJF153VGNT7zRAyeEmWzTIaZY319vqGgp6gWYdlJH7lQN8s93y8UDIQxBkXB3KpPWBMaZmvi8qezQFOK1_a8-qG_qKQPEbeqBEPMByrn7K8YdGRKXIrkTpYYH72y5AEruOj4vSihH-63fJkVizI5EtZFpsIgtY4cueYTuK_L1nl4uqOwslBF3IcZA&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>Search Engine Roundtable, 2 hours ago</sub>  
  Google Search is testing adding links from the stock charts to Google Finance's AI-generated research assistant. Google added a pill-like query expansion...
- [Prediction: This Will Be Alphabet's Stock Price at the End of 2027](https://www.google.com/goto?url=CAESpwEBxCJF19kE7rCcEMReuvkVa8mD2f34ANV5UixQmndLjTErz2b0NEsqvaCT6_GjoND6TCiRC5eagf2LDoG3MDKEp4PuJtBg9Dw2uR0gooprWmexwk4iJnVYudYUhq28vk1z0pnkYmM_cIg9CKZ01qYZzM1VMxvRFsH0wIVn8FL8uKsBkJ4yhHMrlpn0qcSmSQMapTRCyLmgZWmxLHp4mtdhlCTyTn5GfQ&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>The Motley Fool, 21 hours ago</sub>  
  Alphabet's (GOOG -0.53%) (GOOGL -0.71%) stock closed at a record high of $401.81 per share on May 13. But as of this writing, it trades at about $283.
- [Google Stock (GOOGL) Falls 0.7% to $282.54 (Dec 9)](https://www.google.com/goto?url=CAESiAEBxCJF174aIvXMABSYcJ7qYjhgkZik28JffcPiNjDSGZzsnW0grRJMFEnX12OG8_C8gpddv6tnCrXQboUxK4ZG5nRtcPkh1oY6qoSx4S5ax9_efenRqjlkudCON6oFM26wPp_eDOaV3RJL88OUrWl5b86qspvQQKgSY91ECBJawVIBA7r8aBtS&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>Gotrade, 11 hours ago</sub>  
  Alphabet (GOOGL) fell 0.71% to $282.54 on Dec 9 as financial media cited AI spending worries, while Google began a global Gemini agent rollout.
- [Is Alphabet Inc. (GOOGL) One of the Best AI Investments to Buy for 2027?](https://www.google.com/goto?url=CAESlwEBxCJF12fVCtRylUt-EUZSkc_yCyeO3dlQSAtSmD7rZI9YCfKlNiv5WtxjcsLPmcH7AHV4RmaFlnMEV7aVt5DIbzG7IUhxh-EyHR18XNsPA8r5-bvk030lho2W0Fh1ALZFMYcHFuczVEqhVGPPQESa_qrl78hvmrXDWMGEa2fwfU8GWa2yT1ozLVDph3ISfQnb3DW1_SyX&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  Alphabet Inc. (NASDAQ:GOOGL) is placed seventh on our list of What Is Billionaire Richard Chilton Buying? His 10 Biggest Stock Holdings.
- [Google Quantum Computing Push Advances With MIT Deal. IBM On Deck.](https://www.google.com/goto?url=CAESmwEBxCJF1xC4H_TYnfT_sNzpQ4A0mUlS91M7bAQENldPL1awAHsq7WAf1650G7UaY7lb4fa6xU_QIJy0YI_03HTQkDjD-L_OYVY30VJv2OIYUjb-fQcG2gOJXPPbPZT1j7bXS9bhcba_fOnwADQg0RuP9LuV6KpT5WISCR9SXEnnba8pX5GdcLMKO6qIVR24Q7x1ka2OwOdV3IV1IA&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>Investor's Business Daily, 22 hours ago</sub>  
  MIT will install a Google quantum computer in a lab in 2027. Quantum computing has been viewed as a catalyst for Google stock.
- [GOOGL Dec 2026 205.000 call (GOOGL261211C00205000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESdAHEIkXXAYJW-XDHP3_n4YckcadlIgqW7_OaZlp39o_vcrU35FELWzAwI29KYrF9om6Lbju-rXdDboRHyViqAu-gNuTIL8VZ5Y1nF3gsT9fxMJi8OlqiuK_UW_XePL42rl3nRlUe3VUUg593QM2Nz4KS7Lw7&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest GOOGL Dec 2026 205.000 call (GOOGL261211C00205000) stock quote, history, news and other vital information to help you with your stock...
- [GOOGL Dec 2026 252.500 put (GOOGL261211P00252500) stock price, news, quote and history](https://www.google.com/goto?url=CAESdAHEIkXX285WV9jlvs1b9ZsajSrn0l7ihmtlelXFxsMGYhP6F3kzpP0T2knV6gnp_lZzFgcfTMTFSx4CUpzdkrcGtfcxZGQ4MCWd0sl7D2Q-aORpPr3eRRfREQhAdGXLgLnQiqUTe5cm3WN3WIQpIPZfHpwc&gsessionid=W2LMpp93YeF4BHzaGT64Ih1Pi0A4WyqVFYFwPRHQ5iNt8oPlOvY6Bw)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest GOOGL Dec 2026 252.500 put (GOOGL261211P00252500) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 281.74 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 284.42 (-0.9%), 50d 306.65 (-8.1%), 200d 335.27 (-16.0%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -4.688 vs signal -6.256 (histogram 1.568)
Returns: 1d -0.3% | 5d -3.4% | 1m -2.0% | 3m -16.8%
52-week range: 265.29 - 402.62 (now 12.0% of the way up)
Volatility: ATR(14) 9.87 (3.5% of price) | annualised 20d 46.0%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.46T
Valuation: trailing P/E 14.88 | forward P/E 18.29 | P/B 5.25 | PEG n/a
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
Price target: mean 392.67 (+39.4% vs last close), range 300.00 - 500.00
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

- [HDFC Bank (HDB) Just Flashed Golden Cross Signal: Do You Buy?](https://www.zacks.com/stock/news/3043933/hdfc-bank-hdb-just-flashed-golden-cross-signal-do-you-buy)  
  <sub>Zacks Investment Research, 38 minutes ago</sub>  
  Good things could be on the horizon when a stock experiences a golden cross event. How should investors react?
- [HDFC Bank Limited Announces Postal Ballot for Re-appointment of Directors](https://www.nasdaq.com/articles/hdfc-bank-limited-announces-postal-ballot-re-appointment-directors)  
  <sub>Nasdaq, 2 hours ago</sub>  
  HDFC Bank Limited is seeking approval from its members for resolutions by means of electronic voting, in compliance with circulars issued by the Ministry of...
- [Online voting on two HDFC Bank (HDB) director reappointments runs Dec. 10, 2026, to Jan. 8, 2027.](https://www.google.com/goto?url=CAESqAEBxCJF1_jKCrsxvBOnP1M6W7DE-TYYlJ4eX-s7JoP3lI0jGm91birrhHyb24IQq5KeHfZrmSTx3Xz0zIQI4qMksi9LNmJ7JpNIXW_WafWzC1obFOOBV4ufb-7jjl-eXmTH0IW3J5ODxe7SSQefdb0ZxfWkLvW931C0cWgPTe2lM6i_bjoKyUY95n4eM0gq3AWSJ0D9LS1KPlWMvGy0s-I4wGUxGIohWbo&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>StockTitan, 4 hours ago</sub>  
  The Reserve Bank of India approved Rangan's pay and other terms. His reappointment is an ordinary resolution; Bhanwala's is a special resolution.
- [HDB: SEC Form 6-K filed by HDFC Bank Limited](https://www.google.com/goto?url=CAESigEBxCJF1_xAN3l9uWCrIoGEicqlJWhMsla_5_t3xMvPiY-xq8vxnDHRHS8svXLUy5UxKnOsSJiJaJl6dSkdkEJvQWrGqtXkW3Er-oS4O6bK0kWv20UYkg5V92OVdiji3aImQG38FPCDRlKFZkfO-_VE4AMHva7eY4cOfKQ45flikEVh8t3jaLaz40Y&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>Quantisnow, 4 hours ago</sub>  
  Exhibit 99. December 9, 2026. New York Stock Exchange. 11, Wall Street,. New York,. NY 10005. USA. Dear Sir,. Sub: Notice of Postal Ballot.
- [Vingroup stocks lead market rally as Pham Nhat Vuong gains nearly $1 billion](https://www.google.com/goto?url=CAESrQEBxCJF11A1hnYwrWnUh1KQhkaqTaFLbxTG8yv9HxSZfM9NlnReMCLkl67iAQdTR9UMe2UM6fHAo8G7Gzq8vz_3kqDSG3WWJmG4CCuU9ctepaOPuzrZmUgNNg8k2JZK-sxf442TYuRbNYEfj_hkEm3OnpkMiKP3kKS1i4Mks5OkTdusldee6CHUaP5LybzzPJXUasjoMfHbC7vF5hFL9N2_B2mxPmos3B95qbFLJQ&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>Báo VietNamNet, 8 hours ago</sub>  
  Vietnam's benchmark VN-Index surged 29.02 points on December 9, led by Vingroup stocks, while billionaire Pham Nhat Vuong's fortune rose by nearly $1...
- [HDB Financial Services allots ₹1,326.02 crore NCDs via private placement](https://www.google.com/goto?url=CAESsgEBxCJF17rNgB0_cAaivcUzvrzsZMfMd_h5b6Qgs2HwKk0WWn95uTqj2f3bhzGhKOtgnHKwlUy07LOIWEZlQeCwl40MuPrnHkBL5KrteBUT05s3JEAra7JfhUvp4FLF9tdiTKkQZVV-6BtJYecL-LppdWRVB2_dodVD-1Di_R56DI4YKLHVdEN0G4btNoAV7gZySgLgE3V-TQPQ95W41DTaWWr2u-enxiVMNw_sptc4aj4X&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>scanx.trade, 5 hours ago</sub>  
  HDB Financial Services allotted 1,32700 NCDs worth ₹1326.02 crore on December 10, 2026. Fresh issuance of 1,18200 NCDs worth ₹1182.03 crore carries an...
- [VinGroup stocks lead the rally, billionaire Pham Nhat Vuong adds nearly $1 billion to his fortune.](https://www.google.com/goto?url=CAESlwEBxCJF1yDFuywLu5EaV7Fo5rdQAHarZQm6ttFz2YGvHsmonrQOAmVGNJvaWtXAgoZoPfASVh5qQgZumKP1NBajw2zGyRCYiTq9oMeOQp-MG3feJypVk6QVjaWn-P32-Sz-aBWZyKWduOAmcrMBfeLd596jAkOyvXPlXUbomRdB7-NRlK9EbUbx1X_VAIy9k1Gz7RZwIxab&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>Vietnam.vn, 7 hours ago</sub>  
  The VN-Index rose 29.02 points on December 9th, with Vingroup stocks playing a leading role. Billionaire Pham Nhat Vuong's wealth increased by nearly $1...
- [Guide To HDB’s Home Improvement Programme (HIP)](https://www.google.com/goto?url=CAESgQEBxCJF19YphrhlRO-9lHw0upE4UDwRoNS8SdsoElFKXE-_TtfbHfgZX0t1qATtdc3vhtQTGwwL2A8TroJhom_iUaXaDlfrzoaAp_cHlyRi40LxKzyRSC6G8eggd_0AhpTeAtsf8vtmcumE2AbNu0Glb332xKp1K2YziY7dJ65lZN4&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>DollarsAndSense.sg, 2 hours ago</sub>  
  The Home Improvement Programme (HIP) is an upgrading programme for all HDB flats. Currently, HDB flats that are built up to 1997 are eligible.
- [Vingroup shares rally, adding $1.5 billion to Pham Nhat Vuong's fortune](https://www.google.com/goto?url=CAESpwEBxCJF1-dbCPZc6QY0M6oAGFpaePztS_gFbGq6LTXmbnceTFobsarm5IODWTu6qiqpzWi36zH5f8svZa0_UQLf4CnXvIYQlvS6fgoPKyhq99DZLDCUDsqlfngkX6qhVAWYcHnuxd6FIMHNF8kqTjy6_vnzplQYuEmF7L4uOXBrkmlW3tGFGp1NxTKEORcfcTRAF_y6J3IZxkQK8EdGjQh2A7hxvNHV8A&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>Báo VietNamNet, 17 hours ago</sub>  
  Foreign investors stepped up purchases of Vingroup shares despite selling pressure across Vietnam's stock market, lifting billionaire Pham Nhat Vuong's net...
- [VN-Index edged higher at the end of trading on December 10th amidst sluggish trading volume.](https://www.google.com/goto?url=CAESkAEBxCJF1xXIsWSshsUGcnz2M_IHoyPc9opsk_dnvt2_H_7M1buFrpzQATT6CjNvDXRGuNy6Dvo5kMakRntI-BezRf0V_2T-okDPiT0Bgqk3Nx08frosFgu3PCSfW8lnQUVO0yMmrZLW5vgGtw43j0WoXGuTJHKvgZx0xttd24xUFkawwkuI2GcSatA8HeNudhs&gsessionid=ect-vaRa7lp5tEqEeHKijCJAuDIcyC6S2R5vBAO6wSZUzzzpSMp7nQ)  
  <sub>Vietnam.vn, 5 hours ago</sub>  
  On December 10th, the VN-Index fluctuated around the reference level amidst declining liquidity. Positive performance in the technology, energy,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.08 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 27.56 (+1.9%), 50d 24.85 (+13.0%), 200d 24.95 (+12.6%); 50d below 200d
Momentum: RSI(14) 62.9 | MACD 1.053 vs signal 1.164 (histogram -0.111)
Returns: 1d -1.0% | 5d +0.4% | 1m +8.1% | 3m +20.3%
52-week range: 21.36 - 36.54 (now 44.3% of the way up)
Volatility: ATR(14) 0.62 (2.2% of price) | annualised 20d 25.6%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 144.42B
Valuation: trailing P/E 18.23 | forward P/E 19.52 | P/B 11.17 | PEG n/a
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
Price target: mean 31.80 (+13.2% vs last close), range 26.20 - 36.00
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

- [New York City’s Amazon Bill Doesn’t Stop J.P. Morgan From Saying It’s Time to Sell UPS Stock](https://www.barrons.com/articles/ups-stock-sell-amazon-new-york-9ef42983)  
  <sub>Barron's, 1 hour ago</sub>  
  J.P. Morgan analyst Brian Ossenbeck downgrades UPS stock to Sell from Hold.
- [How much JPM stock does JPMorganChase CEO Jamie Dimon actually own?](https://www.thestreet.com/personalities/how-much-jpmorganchase-jpm-stock-does-jamie-dimon-own)  
  <sub>TheStreet, 30 minutes ago</sub>  
  From the Financial Crisis to the AI boom, Jamie Dimon has built an extraordinary personal fortune through his leadership of JPMorganChase,...
- [JPM270122C00305000 Interactive Stock Chart | JPM Jan 2027 305.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXXbQI3K-F25qxJ2d1TOb6wr15DDGHL-HgtXeqLviMDUp2dzURPa9va_FhUN1VVVxJo65RcfNh_Mr6EDJ3HcjBOviYtTIsasKVKEkBJEyWINpmkfKo8xyNPVj9I9M_vpCJ6yZJiXgH5qS82&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>Yahoo Finance, 7 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Chipotle stock soars as J.P. Morgan and Mizuho hike price targets](https://www.google.com/goto?url=CAESuAEBxCJF17n70Q-0cpGo8ujeXnTdndQooOYi5vRsNTe2_FhBZu1m_LYyDJ0RXP0pdkBTa4Wmex1qwgKKI2RrGeiOiYkKUVKaYIchTUHvtgQiyDRzipdYlVLt6W_cJ8PvfXstxTi3aPmQCbj8vYjbuQC6N3CdbMct-nPE8BYo1iZ_zJ1oZ6BCSUb70ir_XC_mNL3RgjvS_lYn-M4WCZnh80O910DecqpCxO-fgINXBOxJmHKmrSC2oBzl&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>TradingView, 2 hours ago</sub>  
  Chipotle Mexican Grill NYSE:CMG shares jumped nearly 7% in Wednesday trading, extending a rally to more than 48% above October lows as analysts raised price...
- [JPMorgan (JPM) Unveils Plans for Massive London Headquarters](https://www.google.com/goto?url=CAESnQEBxCJF16LiKaAGIynxOAKOctcqtK_pLhn2laHY3y4VjaAWz4BlL8q8EqWX0zYv3PKNtnaZqlC6N0gEqIx1VgpMCtTzwKBQ7APMblr8KagzpvPagI55TQYeiG6vXa24Ph4pkktlXQKkyQpn-S5nagOvEfqaDQemzEollJD8NFDs0ak3xd-sRIDGsMlxDfkq67raqJ9fPjDru0wk7gnN&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>GuruFocus, 2 hours ago</sub>  
  JPMorgan Chase (JPM) submitted planning documents for a new London headquarters in Canary Wharf, a project the bank says could be its larg.
- [Could JPMorgan Actually Climb 24%? Or Is Wells Fargo’s Mike Mayo Asking Too Much?](https://www.google.com/goto?url=CAESowEBxCJF12S00EvGI5B1OeXBDQqkNF34VrxciAonl6kCcgvAU3IfZyAhKUKk2vvJyXj3jVMTxmFIs3MhnUiD38_BDlk-w54rII9tzXRDcsWezY-KZmxXbWmFgz3ZdL53iuCLE6zmqRiV4AiumXiNBIvcC74wp-2CKmtAbA5tx36okKJYEUnkvQ0T8pcLFdxXj99BLkx8x7-jHkS6YEOA9b7eZz-p&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>TIKR.com, 22 hours ago</sub>  
  JPMorgan Chase (JPM) could climb approximately 24% to Wells Fargo (WFC) analyst Mike Mayo's $385 price target, despite his decision to lower it from $390 on...
- [PHLX Semiconductor Index(.SOX) Stock Price Today | Quotes & News](https://www.google.com/goto?url=CAES_QEBxCJF19NBW06wzA9qJyq9AluDmz5h4pcMuDkV661VIk7Fjml4JzOmr2fOezf0C-VNN8yryK8NBocLbHy-pZSjo2u25lVVN6SkcHH0jqNtum_KzdTHl7MLE7TBNebViNspkUNWC8EsYbTQr4Rjgu7BGkyCftUlspDfxbwoSnsUH7UU_KDRKhefG4VAqpMIAnq5vqdhU7wSl6zNrQKNxbQpZ3cjX1vFjDes5RsP8FPfTvqGEPQA-g3-9HiKzoq2wlvJ2vd9b8tVvuk564FzF5vm7buuW8jAjXyuIBW9Y652n2pBSM8Zv1xhd0asTbcETpC5DH41XototHs_bRzL&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>Moomoo, 15 hours ago</sub>  
  Track the latest PHLX Semiconductor Index(.SOX) stock price, quotes, financial information, news and analyst rating on moomoo App for your stock trading and...
- [Antero Resources upgraded by J.P. Morgan as natural gas stocks offer 2027 upside (AR:NYSE)](https://www.google.com/goto?url=CAESsQEBxCJF16SGI2A8aUcSlklQdgGiVfZ-81MPo_hX0BGslwh84BtBu8DHoavOgsbBT-aui0D4VxnX3ilYfU6n7dt-cGMECpDcEQk-gvzVY6SqNNeoOfNOKfL6StWAwlbreDSRylL9uQ6uajp42NN_hotIv-fFAv6fSBf0nggS9FLiKJtgVHORXvmJqPZ5SDegJc-cRehSO38z7XjYUNBEGJ6h8Y1IGBKy5EMbDdqQuvUA-j4&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  J.P. Morgan upgrades Antero Resources to Overweight on 2027 gas upside, while cutting its December 2027 price target to $45 from $51.
- [JPM: SEC Form FWP filed by JP Morgan Chase & Co.](https://www.google.com/goto?url=CAESiwEBxCJF1yOc1jUOkDQ_PHvWb50NP2PDMaoDvc0cv63HZirEZ584mRyizTTr7j9tmRFbc6KuBjP-7kMUELEwHWfuOB2xgj2pu0QJ2oTl22ScGJ4ozbxpg-TApvVq7hB3MYQ1OYRoyxKeGufA4OrAqoAubVqu64-izS8aKDkVMka27m9jwMcOmiIbEaNN&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>Quantisnow, 18 hours ago</sub>  
  JPMorgan Chase Financial Company LLC, guaranteed by JPMorgan Chase & Co., filed a fact sheet for a 2.5-year structured note linked to the worst performer of...
- [JPMorgan Chase (JPM) Could Be 16% Below Fair Value On Fortress Balance Sheet View](https://www.google.com/goto?url=CAESugEBxCJF16INekR0a2oxbA2YhzRe81iY1-Z5JREBYoMs25pLh6jZoixgNPXZvEG-_g5kDUULAYRJp5-scyK99k8hBUNx6SJLpUzuPdwrKpTSou_DQQXH1F6w_FC8ZZ1X1_fFyxVyLcgLVzl4hdfz1fLgqox4CGFCefRpADTtjAEcIP_CiKhL-KBJhnazL-ZjWyXA9vcydmUOYKFxmPr8l5zzLnSGreiFB0iuOFLp8v1oJbKfy48MkJBXOsU&gsessionid=HX6h7-Q2bWpJYrZpB1XULvWkQeJFXri-BwKH8IVPJZM1_CvDWdsbuQ)  
  <sub>Simply Wall St, 17 hours ago</sub>  
  JPMorgan Chase (JPM) has been especially active in the bond market recently, issuing a series of callable fixed and variable rate notes across different...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 314.72 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 322.47 (-2.4%), 50d 330.82 (-4.9%), 200d 325.82 (-3.4%); 50d above 200d
Momentum: RSI(14) 39.2 | MACD -5.584 vs signal -5.057 (histogram -0.527)
Returns: 1d +0.6% | 5d -1.9% | 1m -8.0% | 3m -11.7%
52-week range: 282.84 - 365.18 (now 38.7% of the way up)
Volatility: ATR(14) 7.22 (2.3% of price) | annualised 20d 21.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 835.08B
Valuation: trailing P/E 13.14 | forward P/E 12.25 | P/B 2.38 | PEG n/a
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
Price target: mean 372.92 (+18.5% vs last close), range 312.00 - 425.00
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

<details><summary><b>News</b> — score n/a</summary>

- [Eli Lilly Has a New Weapon in the Weight-Loss Market. Wall Street’s Bull Case Points to $1,750 for LLY Stock.](https://www.barchart.com/story/news/9223468/eli-lilly-has-a-new-weapon-in-the-weight-loss-market-wall-streets-bull-case-points-to-1-750-for-lly-stock)  
  <sub>Barchart.com, 2 hours ago</sub>  
  The weight-loss drug market is becoming one of healthcare's biggest opportunities, and Eli Lilly (LLY) is determined to stay ahead of the competition.
- [LLY Dec 2026 990.000 call (LLY261224C00990000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/LLY261224C00990000/)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest LLY Dec 2026 990.000 call (LLY261224C00990000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY vs. JNJ: Which Healthcare Giant is Worth Buying in 2027?](https://www.google.com/goto?url=CAESzAEBxCJF17Kbk3qlIy5v4n28QgBXj12IRCheQcWStK_z2fBm9uJI6DQn4HgbH1Sm9P4kzx8KIqLeXojS_JDIsLpcGQj6mZpZvFvEZA7WfvK-XTq094pQ14FnE0ZfRt9TSavPOE7rUBkEq_yHYkx3qDwAcEqQ4FxFdDGp6ReRtjmuwyJHoUoS-RNuLUL9PKa3HhVZ7p_Man2BJfsUuLR4trIco5RmuLG-9BaQNV3Yz1bA0fvZxetuCgKxGkJINGkV649Y7FeuiLElDhKL2jA&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>The Globe and Mail, 12 hours ago</sub>  
  The healthcare sector offers investors a combination of defensive characteristics and long-term growth opportunities. However, Eli Lilly and CompanyLLY and...
- [ADBE Stock Drops 8% After-Hours As Sales Outlook Lags Expectations Amid Rising AI Rivals; Customers Want ‘Best Of Both Worlds,’ CEO Says](https://www.google.com/goto?url=CAES_QEBxCJF18YoU0Eu9wV-xkY3JAsbbPrNm7vjG7_VeK_-u8Mk_ZMrKLamtnFBjQezGQ4VfXwXJHPtoYpcQGS-2AlD1JLk3SWkUSj2n66pnhFGJbxg-18dL9WKXKRiu9mByIj_FnpexkkschJbE75BpZLcaFB78-l2IRm_iMB0Kj5aCBz-zGgZJbCdYqHL1CB8O1SKPCdd2rdSifR8WcSm0a7HqoUChL-8dBBkQRUfcv5xZa4nvQDwqwYxmnKj3eMgMpJfYX_cAc2WIf2i_mi6rk3RjSzo7FL_kbhXY4tFSJ9Pu7h6_s5HaOZnrNHp1lg4gsCArd7iB4jE4y98sGbg&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>TradingView, 16 hours ago</sub>  
  Adobe (ADBE) share price dropped 8% after-hours after its 2027 sales outlook failed to match investor expectations amid rising competition from newer...
- [LLY Jan 2027 1280.000 put (LLY270108P01280000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXDV-eA6Bn5eUcdUfOE9krNsBkqcu_DLEytBXwzG3kdAgfCsYhkofiunZCFFpb5w4xC81y4LDw7kUsU4FR3CWbzpOGngSQgQztJhu-SmxdDeUFmlTGq_z7jRlox1GzXnJxIM_UfQTrFWg9KttIQA&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Find the latest LLY Jan 2027 1280.000 put (LLY270108P01280000) stock quote, history, news and other vital information to help you with your stock trading...
- [AVGO Stock Gains After-Hours: Broadcom Tops Q4 Estimates As AI Silicon Surge Fuels Record Quarter](https://www.google.com/goto?url=CAES2gEBxCJF17YOXF2QiwuQScM0YIvgMOdivOgRsdDrcJcx_ne-iekacxSXLsn8gfDJ9OzoM_2EordumQusAdVw2QdLryTybCViUGHW-JpuT5nOKUi1lIskEpn0qWsHqhAzNMoWpTXroO8KeVYvlOgNJFg3mFM8W-8aC5gBHMntkDu2Tk_n1nwWK3eQi5o9lNDoqRkemaQhCgjbh779AWTp0hjKBy7t2bMxS8TjfJl0-iicCiUiFnKFgU8ALhe5VDfIaM6LVeXajuK9at0UlNOqXi-X9Ruudncilr8lCA&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>TradingView, 15 hours ago</sub>  
  Broadcom Inc. (AVGO) share price gained about 4% after-hours on Wednesday after the semiconductor stock projected first-quarter sales above Wall Street...
- [LLY Dec 2026 985.000 put (LLY261211P00985000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXZMHNQE6gA1l9XUfBVIMdPrlfLS8DtMx4-3FXhn8nYW8d9CX6XLrhARZTJ9kb6NbXuxVgY9js4vmRRwnQo882CXzMicdNTRgb4hDvqGBt2npq--mcIUWAH0iAs8xokFzTZijvGqcyJUtrKBd14Q&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest LLY Dec 2026 985.000 put (LLY261211P00985000) stock quote, history, news and other vital information to help you with your stock trading and...
- [LLY Dec 2026 1150.000 call (LLY261224C01150000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXUxIey-PXrmBXtr3nqIsx55Zr7Sf1D93Wn8EjrpJuIInNR8o-gK9WOHUzbk1u0PMlFKTMcY8LssWdnV8EeifsmmS-qaUgOfVhzAbBIrl2Pud1hcWH35DXaysjP_bME3i45JNM7vKXm-k5m3nJsQ&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>Yahoo Finance Australia, 12 hours ago</sub>  
  Find the latest LLY Dec 2026 1150.000 call (LLY261224C01150000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Dec 2026 1405.000 put (LLY261211P01405000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXX8RJ-7ZihuPwBpm-cJjeaayUE6xjhSJUgJvoyzSbv9Pxf5BG_1vqyZR7aFr5lhGDP5IusFiB9e-AJAPses1CZSnRxGqzg8nhbLkw-fa1UObBs7z99FRzz56JPF9p0u4b2jC0BGhX_6iOgqTQL20F3COj88A&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Interactive Chart for LLY Dec 2026 1405.000 put (LLY261211P01405000), analyze all the data with a huge range of indicators.
- [Eli Lilly and Company (LLY) Stock forecasts](https://www.google.com/goto?url=CAESkwEBxCJF10m95onDFN6ZjKVQk5iI1aIQVweBq69OHnltNyxySQOdzk1RCgW9Z-rV3-I8WZTyDkCseSo45W57P-VKWO3JcIFYyZGUcVaUS19rtw2Wx6NqxwOmg9B-a0UPBurr5Sec8fiQVmmvzjCJ4D_NcbvSCdmAmK_k_7IQ5qIqyRx0Dk8irGsi3yEQs7WSPzp3ZSA&gsessionid=8tj5GqMOmkPdTsFVb7YyzYG5zvHoyAno7Gp33upeFo2hU-FKKcN1Vw)  
  <sub>Yahoo Finance Australia, 13 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,394.83 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 1,400.39 (-0.4%), 50d 1,329.19 (+4.9%), 200d 1,141.74 (+22.2%); 50d above 200d
Momentum: RSI(14) 52.6 | MACD 18.772 vs signal 22.983 (histogram -4.211)
Returns: 1d -0.9% | 5d +0.3% | 1m -2.6% | 3m +25.0%
52-week range: 851.21 - 1,443.50 (now 91.8% of the way up)
Volatility: ATR(14) 37.76 (2.7% of price) | annualised 20d 24.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.24T
Valuation: trailing P/E 45.79 | forward P/E 27.38 | P/B 30.87 | PEG n/a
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
Price target: mean 1,509.59 (+8.2% vs last close), range 940.00 - 1,750.00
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

- [MercadoLibre, Inc. (MELI) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/MELI/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  MercadoLibre, Inc. (MELI) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through...
- [How Investors May Respond To MercadoLibre (MELI) Brazil Revenue Tax Risk](https://simplywall.st/stocks/us/retail/nasdaq-meli/mercadolibre/news/how-investors-may-respond-to-mercadolibre-meli-brazil-revenu/amp)  
  <sub>Simply Wall St, 4 hours ago</sub>  
  MercadoLibre recently warned that a proposed 5% tax on technology firms' gross revenue in Brazil could prompt a review of its 2027 capital expenditure and...
- [MELI Dec 2026 1670.000 call (MELI261211C01670000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX24-jwybrx_JrpbR29zqQhGSug90FDBjScZy-9yhWz7JiYe4vZqDPSzl3e5nrGNdYA8n0AMLgJyws_jmheacQYxy7LfI3wFZ98zLdEkXCsH3sRkhQOVCSWr2t0yzhyajZq22hn5GqPAW6hZM7gg&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest MELI Dec 2026 1670.000 call (MELI261211C01670000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1400.000 put (MELI261224P01400000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdQHEIkXXtw1nzmn7M8DBJLDGTxTGdpvz6FNig6t5PuiaAjCYtZPo3wNQq4fIoU4tK1-9NNGUjge8KdVp4wz4X7L4w8WVL1G6PEhOcWTLosYLKRo6-mdJ-rlsW8fYl_mCLquxCAryHc3d3O_5HFXKYYKxlrAZUA&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  Interactive Chart for MELI Dec 2026 1400.000 put (MELI261224P01400000), analyze all the data with a huge range of indicators.
- [Latam FX ticks higher heading into Fed, Brazil rate decisions](https://www.google.com/goto?url=CAESrAEBxCJF13ePJw5W2YGU6d7WphzT7yY8muxF6mi9o_5b_Fisc6P6rDsjyEQG86lgOGNi6qnecaZfBTi6eDNrMqtp3so13gGL8-AJaYc77B60n11Dh2KtSD9xeFYMRr-mBY9JByGgOTYbHbX-Un0bBSyEPd4P8VJih5cWSAxj1GgnnUFZ5tX-kvVi42ZE8InnJjKf1PB1XmIIlURNag_GoQOfmS-QTEFsBn7tvJ3v&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>marketscreener.com, 23 hours ago</sub>  
  Brazil central bank seen holding rates at 13.75% - Mexico inflation rises, supporting further Banxico rate cuts - IDB approves $2.87 billion Venezuela...
- [How Brazil Digital Tax Could Impact MercadoLibre Stock Investors](https://www.google.com/goto?url=CAESmwEBxCJF14n4ifoT26tZTJy92wshoBxqHtiN20-CjanjB5iqHvXfbIhl1SlXO9lIzmUslaWrtkUXWe27MGRC-ndM9xFhP2K0tozSqNAAEsw8ybIjS00b9rt3gVD9pYFJpM9WqjK0VxywEjfZEsW6y2T2IjMA7d8ae7hKP-NxR-u-tNtZ8lWOctT-9OD2d9a4-fNJNcO0UQmE7o9urg&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  MercadoLibre recently warned that a proposed 5% tax on technology firms' gross revenue in Brazil could force a review of its 2027 capital spending and...
- [MELI Jan 2027 1390.000 put (MELI270108P01390000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXG879WVyab62ryKsUqkR9YotxhmroHcho5jmwxxmazp1X1J8o6TsnbblYizKe1v5OT6eBCBDoepni4S1OSAgIpUyqUornVqpR77nmiu31MSBIXzD8n7QVfe0mnRxI0QYDuSufqVUEfo9lsKoi_0zXmo7mwQ&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Interactive Chart for MELI Jan 2027 1390.000 put (MELI270108P01390000), analyze all the data with a huge range of indicators.
- [MELI Dec 2026 1385.000 put (MELI261211P01385000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXX_gSt4GTPmYZpaPyzF-ssxc4L6SWJPABtTy7HdjdmMTdDu-AiBQ3HHHaSWqcWG8K5imnvjAHEaOJxI2HT7kwUpdwutXk5uzwdcnbiEQUYROvoeANcv4paY3cp5jznBA4DRGNieqGVD3gqnuGRC-QuZIeWLg&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Interactive Chart for MELI Dec 2026 1385.000 put (MELI261211P01385000), analyze all the data with a huge range of indicators.
- [MercadoLibre Trades at 33x Forward Earnings. Is It a Buy Before 2027?](https://www.google.com/goto?url=CAESwgEBxCJF13c0s1llU28HEHkQUpD3MGnJsAytMTzynSrO2OZHnZcOE2_LstBFOhvmzPI3h5d6O0k29fV3WhB0vOO2xUbhnBLcWvUNKmzf1_s-xffgviSnfF3ddvUhZdaCoJUqY4IQY4jMAVXE0ZdYiXaDPhcRNVYUGChuFltAA4GrRFX8mbO6VGicFs7q0k1Yj9ef0CztelhKyOPZmINPoh54tbMUgZyH8nE-0xatr1IM0BKHszNuelyHKkPFk4Ha4F49CA&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>TIKR.com, 19 hours ago</sub>  
  MercadoLibre trades at 33x forward earnings, below its 1-, 3- and 5-year averages of 40x, 45x and 60x. The stock isn't a buy before 2027 yet.
- [MELI Dec 2026 1840.000 put (MELI261218P01840000) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESfgHEIkXXST-BLE4kjHkO1_82fvcjwfjctslIj64xRm8LCBvlHg1T-DAJtzBVeX4C_4pWyASIynUDPYROM-MnIKZrYW0C2zy5FHTOjpcgMNFuBvvdRu1G-ZFbZLAs3gszJsyhFsGSO2JZn5oNO0EomDUbeYy5nSTvMebvaF1LSA&gsessionid=VppGDvzsioC0oqpx9Y-if-ht-Y9ByyVCe_YzULYGjvxH9kMR4KkgTw)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  MELI Dec 2026 1840.000 put (MELI261218P01840000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,453.00 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 1,466.45 (-0.9%), 50d 1,630.35 (-10.9%), 200d 1,735.18 (-16.3%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -37.693 vs signal -47.200 (histogram 9.507)
Returns: 1d -0.6% | 5d -2.9% | 1m -2.5% | 3m -23.4%
52-week range: 1,355.00 - 2,295.00 (now 10.4% of the way up)
Volatility: ATR(14) 55.12 (3.8% of price) | annualised 20d 36.3%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 73.66B
Valuation: trailing P/E 38.65 | forward P/E 27.43 | P/B 8.98 | PEG n/a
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
Price target: mean 2,129.68 (+46.6% vs last close), range 1,600.00 - 2,700.00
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
Distinct insiders: 0 buying, 0 selling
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

- [Microsoft (MSFT) Stock Dips While Market Gains: Key Facts](https://finance.yahoo.com/markets/stocks/articles/microsoft-msft-stock-dips-while-214505207.html)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  Microsoft (MSFT) closed the most recent trading day at $457.89, moving -3.98% from the previous trading session. The stock trailed the S&P 500,...
- [Microsoft Stock Falls Wednesday: What's Going On?](https://www.benzinga.com/trading-ideas/movers/26/12/63998746/microsoft-stock-falls-wednesday-whats-going-on)  
  <sub>Benzinga, 23 hours ago</sub>  
  Microsoft Corp. (NASDAQ:MSFT) shares are falling Wednesday. A report said U.S. officials are examining the role of major cloud providers in giving Chinese...
- [Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)](https://www.google.com/goto?url=CAESlwEBxCJF11uDNJLVFpi3A1R9MGAlrlLn0H-pxqsnVVQ94WbhU-kndKRFhtAybvtuNDDOiPgYUA-LgYpEqMF3VQKau2F5mzZN-6dKjOmNd9OJIx7GkwBGKNH-L1pbMpCtx4bns0AMrC39H3FlbLdRtfm4unTU9kC2Oph7fm-sT7wk8VEpb8sXnvN0l6xYa6Ipjc4HA4hJUW5L&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Microsoft (MSFT) shares fell 3.7% in late morning trading on Wednesday after Cleveland Research said it sees issues with Copilot and Microsoft 365.
- [Why Is Microsoft (NASDAQ:MSFT) Stock Falling Today? Shares Drop Over 4% Amid China AI Access Concerns](https://www.google.com/goto?url=CAEShAEBxCJF18TILdkFQ3HYh39Lheel2jLncuggTO4A5jEo3oB6vIUQioUCZ-5ONKiYLHgCLOi6NuJ87z3OpfXi1EGxsf6sZ0hZcHniMbkRkV4RJJlTeDIsaO25_xoU0Z1frRPAn9fG035_ldLkrRGGwN6kTI2L9JsB_mqC_r9tAqXDZsfL7s8&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Stocks Down Under, 18 hours ago</sub>  
  Microsoft (MSFT) stock falls 4.37% amid reported US scrutiny of China's AI cloud access. Explore the latest sell-off, Azure growth and investor outlook.
- [MSFT Dec 2026 452.500 put (MSFT261211P00452500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXc-uzP0VWTQuayb4BWSPRVJlvmA34O8isbZbbAUudC1MzX6AxnpGcoibvh69IvWwtuBGySzM6BPDa_-ywaLFh0gXv_HuU4TseYh8mddKXdFTfDyQujTa5Q4q29EwV7nVVgdhhvJAwa6YpcEIWKQ&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest MSFT Dec 2026 452.500 put (MSFT261211P00452500) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 500.000 call (MSFT261214C00500000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX-VZCBtcmV79qdE3_5Y7IUyoTOa6ALnihW_U7x42PY1akFwDBPmE_3UTFc2p-kw_39IIokRQWCE5Ws1S2YeolxwiMX6Rihwidkyczcg9S0ocUdpq66uTZ-K-8emgOzi_hJ-4zP2d6BwYZefLPlQ&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest MSFT Dec 2026 500.000 call (MSFT261214C00500000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 515.000 put (MSFT261214P00515000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXokUMKqHYtQMlFgmY1mrVr6cbN3AHxJNNkd-UsSK1roD15OzWIc4j-0bDerIG2xmhjhggE-w2VbfqkLamIEHp5-IMMhJ2awcLwwW99Ppd7NbMln9aEyN-OZStTSX_GKpDX2rcswOoyHZc7Ytdzg&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest MSFT Dec 2026 515.000 put (MSFT261214P00515000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 520.000 put (MSFT261214P00520000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXDUr96FYE_69oyBgEEjxHf7-JBh6mBCsSN0SUeZTH8S7cbk24tYSoIrvLXNhFAR36N9lkv0pa1QABrqfFqhhh2XpMtjtHJgCb8uKPIbU0nnseQIzf_f1RgLFEdR1Aqmz59HXrOOgQVSwdOTg0Sw&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest MSFT Dec 2026 520.000 put (MSFT261214P00520000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 520.000 call (MSFT261214C00520000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX1m-XM_qhTuG4rNd45Rd9HxwMm_RT0fhUCgMJPTPF8KdgBp9WfAIc2lK2qI5POTv17TOHbIXZ3mdaCK86vgZar_ycVrpaRpASkUBQCgDktQE7m9_jn85VvBecQIh1Fz4j-CbhbW-wQYzWMVCuaQ&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Dec 2026 520.000 call (MSFT261214C00520000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 515.000 call (MSFT261214C00515000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXsEQR9xb129_Kc2QsoOEAJdViUwlmuHspztgaW10ZbIJ3SBcM7XQijsvflxlH-nlkOca5UsGBXN3qgtVAlRwsxlZj63WpWW_Y5wko2CKenva1YMlBZvuWRLyRLxw5av0kap-S0RtjcS3QHvExYQ&gsessionid=GHIlP-xIgZtQNXAT8Wr_CFvJy2k3YJcJKPUXIe6MLN_ZrOZoMMqaNw)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Dec 2026 515.000 call (MSFT261214C00515000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 462.54 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 487.29 (-5.1%), 50d 512.91 (-9.8%), 200d 448.54 (+3.1%); 50d above 200d
Momentum: RSI(14) 38.6 | MACD -15.498 vs signal -13.310 (histogram -2.188)
Returns: 1d +1.0% | 5d -1.0% | 1m -13.2% | 3m -6.7%
52-week range: 352.83 - 555.80 (now 54.1% of the way up)
Volatility: ATR(14) 15.65 (3.4% of price) | annualised 20d 32.1%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.43T
Valuation: trailing P/E 24.14 | forward P/E 19.09 | P/B 7.30 | PEG n/a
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
Price target: mean 636.55 (+37.6% vs last close), range 440.00 - 870.00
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

- [Dow Jones Futures Fall After Nvidia 10-Q Filing, Strong Broadcom Earnings; CPI Inflation Due](https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-nvidia-10-q-filing-broadcom-earnings-fed-rate-hikes/)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures: The Fed signaled more rate hikes but stocks erased losses. Nvidia filed its 10-Q and Broadcom earnings beat. CPI inflation looms.
- [Why Nvidia Stock’s 10-Q Relief Rally Is Already Fading](https://www.barrons.com/articles/nvidia-stock-trading-today-10q-24a40de6)  
  <sub>Barron's, 4 hours ago</sub>  
  Nvidia stock edges higher. The chip maker finally filed its quarterly report late Wednesday, but shares are barely benefiting.
- [Nvidia: 10-Q Filing Overcomes One of Many Steps Needed to Resolve the Company's Turmoil](https://www.google.com/goto?url=CAESsgEBxCJF157rT8-DLgWS4EkUDzrtWNiU1zY3Wn-rYn2dUfQvHoehsIAI93Hgb7KnaVnvTJNoLbqsQjbO3OcnpZgPCHaXxRg8HPgPVkqNNx2kPR64wG7Asf05UCGzmu6r-_r31-eOF5KVzwxSGnXZul5WAWtqpWOXDr2u6hj5Coe6PTrEu9PsKkzeTDt7Cs5MxUIGf1K41ZJXeg3xgec1D482zJquZVOG_PPQdLqNWCCADgQ8&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>Morningstar, 12 hours ago</sub>  
  We think Nvidia stock is attractive for investors willing to ride out the investigations and turmoil still ahead.
- [What's Going On With NVIDIA Stock Thursday?](https://www.google.com/goto?url=CAESmwEBxCJF1yMKvmgH_EbANzuQ6U9nRSxCXaiswUQv-uu6KbRN65e_9M8ArbtUMoyF64ym7S_hGJZkR1OXd49HxQ6CGDaJYRG1ZQ-7x5pgtTGUUfa-477s-N53Z0ljJE4FyAVBfOP-tXRdP_t2ufRACp4C_cJyTEBypC64rIWYPFOHdfmTv8AMljr75LBJJONIXr3E3tAsNH5huMR6dA&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>Benzinga, 2 hours ago</sub>  
  NVIDIA's delayed 10-Q eases worst-case fears, but export violation risks and Asian revenue questions linger for NVDA.
- [Nvidia just put a giant warning label on its own stock](https://www.google.com/goto?url=CAESqgEBxCJF1-GpBsqg_vcIlRNxTjuYksC9nm3rNUpy8Az-4DgsfkNGqdfie5GLB_RRGYAAFXb98U7JA6TnL0D9DNDUXU9prHuyWtm_41_ss62nMVim4mGfq8eKl8hkfCL0qAkZr1A5otXGw96WnMfXnWAJjYjtrLKHEHERuYPm8mPvF6K_OAmSYM76RDCm9rgXo2P38Cds7zmzxNiRdKJVFb7V57AZFlFutETMtg&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Nvidia (NVDA) bulls may want to read the new fine print. Stifel analyst Ruben Roy has a message for investors after Nvidia dropped its delayed 10-Q late...
- [Nvidia says in delayed 10-Q that SEC, DOJ and Commerce are investigating matters related to Megaspeed and others](https://www.google.com/goto?url=CAESkwEBxCJF1zX554j-rt0-uyPmkWCj_CP9SP4ZBkuyeLHqeApf8SZczOpFQ0WvqZi8WWDJoWY5DBpLNoetgXUKA4RAbcukzleqmYzugpgQi8nKJ--wgmb0ZVSV1eRd9WJB_TaGoCRtdnWyplRgsHZhh-vWNFAP19zl6C93OXRdl6rqCOQZCJMKmI0w9mZkhOlglOU4Ffs&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>CNBC, 17 hours ago</sub>  
  The Nvidia finance team was working overnight to meet the filing deadline, according to a person familiar with the matter.
- [Here's What $5,000 Invested in Nvidia Could Be Worth by the End of 2027](https://www.google.com/goto?url=CAESkgEBxCJF11-U5jT3RDVipRsSOVQOTyjsxYmZ8bp2G24v8asIHkZR_ZnHaGa8Xx49YiXVz8TfBGVh_L2W42rZ8-O3_jI50vPO6qambBh0zgC4Lw9Zv0gOkDhiZ8B0Qyq6TGM2jObxWIc5HSdVsx7YAJ_jcyVgzITqU4HkVluGLRl2oOzAk9vANXdZz5kKsTWo0eRowA&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>Nasdaq, 11 hours ago</sub>  
  Nvidia (NASDAQ:NVDA) is one of the most successful technology companies of this generation. And if you bought $5,000 worth of the stock a decade ago,...
- [Nvidia shares muted after delayed 10-Q filing warns of "material" fines](https://www.google.com/goto?url=CAEStwEBxCJF15rMylkhsJ5O8lOl74m3VrBpy6xzlpjtc4GYLFMjMpAUrvniryT2YdxovWkUAyyR5H3jZFfowj4IHh3Ae1hQiENMf-g-Am5_ny9dvENpnsKRu8ItfsSy3ken1qkFN3_sCKd_X6EFO2zAZbaG-CWGnmehoZ3786D7XiI1eVreL13Lf7ZXWvNfl7mzvhvK4MsHoRFn_H2a_Qy5c2aI5avhov5tVAUoHcSsPfq8mrX7D77C6V8&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>Investing.com, 5 hours ago</sub>  
  Investing.com - Nvidia (NASDAQ: NVDA) shares oscillated around the flatline in premarket trading on Thursday, after the chip giant disclosed potential...
- [Nvidia warns of stock volatility and investor lawsuits as it finally files its 10-Q](https://www.google.com/goto?url=CAESuQEBxCJF12_0lUIhXGEeY4pXgEs8VoMTc2vdXbeEcRY0716uv8cUWdavjCeZKzrRjdZPHAvPfp2QRS0KwUSoQXGUe0iE1MK0En_GIsFpaUO1tsAn7mnRF01CrcQirLWVi1PJO0H1QHRicp69tNZRxBVoG0hFDdIAWz8mZU3rpUZomHqX91Rjb9vaZf1HUUcfwVvl985R1v-e3U-tvKNcW5iVTA52x--ymbIHHAZTOQgt-1Esx7Yvyot8kw&gsessionid=4wqCw6LnaCnZ0SyLkv5OEZyGoaNsYjc-7xJRuwHn6N89yVbiKRcyQg)  
  <sub>MarketWatch, 14 hours ago</sub>  
  Nvidia CEO Jensen Huang has already testified twice before Congress this month, and is set to return for more closed-door questioning this week.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 132.15 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 147.97 (-10.7%), 50d 187.04 (-29.3%), 200d 200.55 (-34.1%); 50d below 200d
Momentum: RSI(14) 33.5 | MACD -14.661 vs signal -14.668 (histogram 0.008)
Returns: 1d -0.5% | 5d -12.2% | 1m -21.8% | 3m -39.5%
52-week range: 125.53 - 239.24 (now 5.8% of the way up)
Volatility: ATR(14) 10.11 (7.6% of price) | annualised 20d 136.0%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.19T
Valuation: trailing P/E 13.88 | forward P/E 7.94 | P/B 11.95 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.3% | free cash flow 99.24B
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
Price target: mean 235.63 (+78.3% vs last close), range 130.00 - 369.00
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
Last 180 days: bought 2,305,743 shares in 17 transaction(s) | sold 5,212,639 shares in 8
Net: -2,906,896 shares (-0.3% of insider holdings) | insiders hold 972,918,080 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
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

- [NVO Dec 2026 41.500 call (NVO261211C00041500) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/NVO261211C00041500/)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest NVO Dec 2026 41.500 call (NVO261211C00041500) stock quote, history, news and other vital information to help you with your stock trading and...
- [Pending Blood Disorder Trial Data Puts Novo Nordisk (NYSE: NVO) ETF Exposure In Focus](https://www.foreignpolicyjournal.com/2026/12/09/pending-blood-disorder-trial-data-puts-novo-nordisk-nyse-nvo-etf-exposure-in-focus/)  
  <sub>Foreign Policy Journal, 15 hours ago</sub>  
  Upcoming clinical readouts for Novo Nordisk's sickle cell disease and hemophilia A pipeline have investors reconsidering how much direct single-stock...
- [Viking Therapeutics gains amid AbbVie takeover speculation](https://www.google.com/goto?url=CAESmwEBxCJF1z0OLudmaR9SRUH5xvnmJzFUg3JkKV2FzappuPMIU1gNOY6QW6o3JFrQLSeTsiIfkIg024h19iHAzMtSbdJ2PXFzPDAR4nzu-mTBcQuI9yeBob8Q7rRUkNCCKT5OZkIiz-disUeJ-emRuhu_gM181fUxDHs-B-CoFETgRRTI8K76AObyGqPML87WJ0KrmevGqytJuUvQqw&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Viking Therapeutics rises 7.2% amid takeover speculation after Flightrac's X post says AbbVie visited San Diego three times in the past month.
- [NVO261211C00043500 Interactive Stock Chart | NVO Dec 2026 43.500 call Stock](https://www.google.com/goto?url=CAESbQHEIkXXr5lbEh6-YcM07OTkD1qMVhAIvlw1Lt256ARWZgIaD-OEIj5RXZuA9ZxxgpByfg49T_eegqJ9a8_oQb5OUy8WGPCGkUhzmUW7Aj2cBhHdmU1E8_1TiW1MlkIJLlc3570I-WBbHXbF81c&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Eli Lilly Is Near a Record High. Novo Nordisk Is Down 70%. Here's My Honest Take on Both](https://www.google.com/goto?url=CAESkgEBxCJF1xG71Ytwr5OBLpqv0DCKMaoP9EsB2-Y8AlInoNh9wu9LhTUNk_5j3cCI-cbtMEyK0goCd6HvZ_uvwo4H9DNHTFlhdClFYGvHIqbq8QRpGhA04TtErU7T9-immNE_Y4JFwwb_ulBkA-iaZsQFZWLPLVX42OgegBVu1UKH38ViWIKxMq9cth3YqFhU1ESjvA&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  GLP-1 weight-loss drugs have been a game changer for patients who have struggled with obesity and a host of other related ailments.
- [Viking Therapeutics, Inc. (VKTX) Latest Stock News & Headlines - Yahoo Finance](https://www.google.com/goto?url=CAESaAHEIkXXnHOq1RRcdjCBWAU5aAdMl2Lle4PON-n-xI0SYu6S5LcVae4rZiIygorCWj4aIhneh4i3s8owOYOmzy9vhu0b5TrfL00wA3uqYQJDh8J3bA6ejYshJQoOCO0-f5mysmtZvbl5&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Get the latest Viking Therapeutics, Inc. (VKTX) stock news and headlines to help you in your trading and investing decisions.
- [VKTX Stock Clocks Best Day In Over Two Months On Unconfirmed AbbVie Buyout Speculation](https://www.google.com/goto?url=CAESzwEBxCJF185uQGSRuqjewzHP39Wk_qCPg_DYw8k-cr_tTZu6bqg09gP1z_Q0EKoYaAii6a7jO_ZlCZIhjXfcu_j-oXv20sZrZZ-ZcL7UQxD1QVUOvjxz4-4gRG10mS3e1l51fQYB4OHWzcfPf9r8I5vH93P38GvgApwMBEae_ICFCX6EQ6cohC0rVfRuGw5-GH51USMUnOdVObAhUepB7UJUI_uMhEUZ__YN3hZswg5i2WfWYxYeRENlczw4fSW5furZbvnfvbqG4-kmvFt61zY&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>TradingView, 15 hours ago</sub>  
  Shares of Viking Therapeutics (VKTX) jumped 13% on Wednesday, clocking its best day since late September, on speculation of a buyout from AbbVie (ABBV).
- [Biotech Stocks To Watch And Pharma Industry News](https://www.google.com/goto?url=CAESrwEBxCJF1y3cT6gnccTpjuzXPH2T9_WLLU6r0qjNGebHay1qdnmnSm6oPGDXAMgf4foEe96vr0fog1SsMH3zShewaTM1Cf5fZtQSGEP2zGNd8cRlVIJtuyRJvjdmmcR_VInD6DG4y3oEDwl5LcfiPFBJFNidmXWBUUFf3S6S7hnxX9Bvf5SKfbwAnQrteeEqqa9Bjsyb5AE5rRzgfzpD_bM_nurnhIQmIUh3jcGeinDT&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>Investor's Business Daily, 22 hours ago</sub>  
  Bookmark this page for the latest news and stock analysis for Eli Lilly (LLY), Novo Nordisk (NVO), Merck (MRK), Johnson & Johnson (JNJ), Pfizer (PFE) and...
- [Eli Lilly vs. Novo Nordisk: Market Dynamics](https://www.google.com/goto?url=CAEShgEBxCJF1wZ4KsgRKdWDyUfi9x6OxUjUhjP6M5c21IeW494KTVDuYiYkHkcVorCum0bNnRaZwuJuuiFhZZRnCxCuddRoV9_8byCDktB46SrxbTJoBMdNokESQBfyLg-lKtlBmHHgb-WVrPNmrZEXOZ3o-1nZ2bOV03n5nxuX47vOPYdOFC7Thg&gsessionid=jCwrl3ZisrWTUc4hKOT9ZTBtF0ZbCJS_0QMYh9R04p1qdZUZ2oz59g)  
  <sub>Intellectia AI, 20 hours ago</sub>  
  Market Leadership**: Eli Lilly leads the GLP-1 weight-loss drug market, with these products accounting for approximately two-thirds of its revenue...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.63 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 40.65 (+2.4%), 50d 39.75 (+4.7%), 200d 42.52 (-2.1%); 50d below 200d
Momentum: RSI(14) 57.0 | MACD 0.345 vs signal 0.260 (histogram 0.086)
Returns: 1d +0.3% | 5d +0.1% | 1m +2.3% | 3m -3.3%
52-week range: 35.29 - 63.98 (now 22.1% of the way up)
Volatility: ATR(14) 0.97 (2.3% of price) | annualised 20d 28.7%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 183.35B
Valuation: trailing P/E 10.54 | forward P/E 11.85 | P/B 5.61 | PEG n/a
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
Price target: mean 44.48 (+6.8% vs last close), range 38.77 - 63.01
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

- [Procter & Gamble (PG): Pricing Power Is Intact, but Margins Are Under Pressure](https://finance.yahoo.com/markets/stocks/articles/procter-gamble-pg-pricing-power-130849659.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  We recently published the list, 10 Best Wide Moat Stocks to Buy for 2027, and Procter & Gamble ranked 9th. Despite a late-month recovery, the S&P 500 and...
- [Why P&G Holders Should Think Differently Now?](https://www.trefis.com/stock/pg/articles/633559/why-p-g-holders-should-think-differently-now/2026-12-10)  
  <sub>Trefis, 2 hours ago</sub>  
  Owning Procter & Gamble stock today means paying more than 25 times its earnings over the past year, against about 22 times for the S&P 500 as a whole.
- [After receiving 212 stock units, Procter & Gamble (PG) director McCarthy reported holding 19,676 shares directly.](https://www.google.com/goto?url=CAESqQEBxCJF193VI0kjPTGR6aSJFZpjIds1plnMxTQCz-3WBL3EE-1o0QE5mVV5xnXjwvt9yLhGg8xm1sWRwRvSYDw0aXUnvnDOvVJ8iw9odOLWOa7S-sJxgW71XJaCaSlXBH2D5r0Ebd8PrUADCv3y81EfOMknox6I-0jjYC2ri6ZNxwSRaaRZyYr_JOa6JwhrUS6iUHJe3jzMRRtEflUvbnKy7pafjRioBfay&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>StockTitan, 25 minutes ago</sub>  
  The Dec. 8 award was made under the 2025 Stock and Incentive Compensation Plan. McCarthy's reported holdings include dividend equivalents granted as stock...
- [KMB Stock Up 9% in 3 Months: How to Play It Ahead of 2027?](https://www.google.com/goto?url=CAESqwEBxCJF1yZKIlG7wmLxuhg9B0jMf-dr-EZ2RyQMiNhV_6Ei-n7wFUrahR8f2jRcYae9tgv-5i9GgiAYZEqZUZ5UVJjdohzO9i-_sFBOD4FKnMKTdGjOK6f_0bEDUuIusnaP5p6KkIQd-YBoqh6i5wyB69JLteMOWc5CSBO78z15Cmk0_6JEQQxQkJIS-7eeP5zjVDWmSZOX9Cwb5iaUtKf1ysnNgCOQGI0BOUM&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>TradingView, 3 hours ago</sub>  
  Kimberly-Clark Corporation KMB has gained 9% over the past three months, drawing investor attention to its ongoing business transformation, innovation-led...
- [PG vs. CL: Which Consumer Staples Stock Has the Competitive Edge?](https://www.google.com/goto?url=CAESlgEBxCJF1wNHwy5wQPaJyvll1SnipaYdLSibymzu-2dzRDXOi--i2bB69KuaZNdupTgAE-iBm6SEN4oUaO-iFc90t2McDe_svwv2ZCJe9VP_IdYO1fhtB_mkjWA-luAE17PvgyP01qPgxq2YHhfer7w1YbFzFCPapruqc03K6-C2lLXGV4e6e-PfHwoyo2sey2zhUPiWffs&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>Nasdaq, 24 hours ago</sub>  
  Procter & Gamble boasts stronger stock momentum and a diversified portfolio, while Colgate-Palmolive offers better growth prospects and a valuation edge.
- [Procter & Gamble (PG) director Jimenez reported 39,404 direct holdings after receiving 269 stock units.](https://www.google.com/goto?url=CAESqQEBxCJF10jzi3bS5UYc1DfSWj5jtH2UrDtdTlK6uUzs7-U9t1ypeKEZQ9HeiiosZE1SjzpXz8fioWU7DYG9z9UYSqqtJtnKi-W843q7tb8vOUELqNI0yGwsPxd_nf5efHZCvQqR6r5PRbKSqRdz46mmLy4mz0cgAAy-li5iGyhv8wCETkPaT5sQDw0p7mCGKF_cviSVFe59pDNbX4Yr7rHaRU5GBpziNqJu&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>StockTitan, 28 minutes ago</sub>  
  Reported direct holdings include dividend equivalents granted as restricted stock units. Jimenez received the award on Dec. 8 under the 2025 compensation...
- [Clorox Co. stock outperforms competitors on strong trading day](https://www.google.com/goto?url=CAESyAEBxCJF1zIOfSXlzeKQ8pFx7aPrmCtSAHrFEfCMyDyp9GWgj6M0X0GQ_6ai9jgvpKDVy5sID1IHRbtDqLPHzNhvFuA_jD7Na0Lo3MK1IIpct1f_Gvk_wc2jEdfA5SdNBuAhOyqSFdb74AhS9YUCwoHCci8cyCK38PKATMJyDrEzxJBYnXk_HktikWy7Ootnxj2mdN6sptU-2-BkEyUSJGCbMJdc1-LCVLfjlj1ZNkRau2kI7r2rIA1Rimm0vyDA_muvG9EHA79Sdg&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>MarketWatch, 17 hours ago</sub>  
  Shares of Clorox Co. CLX. +1.37%. rallied 1.37% to $114.94 Wednesday, on what proved to be an all-around mixed trading session for the stock market,...
- [Clorox upgraded by Goldman with a new price target](https://www.google.com/goto?url=CAESmQEBxCJF13kan_ZGR1_CvbCloOfFxA3Hf6QIMPH4WbUa-acU84uq7eycYhpP4OCnxyxpK1yETBJfpXcESG0wsRGPu9zCtxTNDMv1TCbKVkm8aXBSzdBlkEUlMz86kXhWOFFr73uYarFlycBPflGON7zLYZD7zWpIdoT0teqzGXQ9S_QuuCRZRow9sj63uPvlXDTur5q-4LbNo24&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>Quantisnow, 2 hours ago</sub>  
  Goldman upgraded Clorox from Sell to Neutral and set a new price target of $102.00 Real-time CLX news, filings and analyst ratings on Quantisnow.
- [PG Dec 2026 155.000 put (PG261211P00155000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXaUoe9dy2oUyopqlq5NWYRMGkQIQIJW87LaiNnXgRE-ukdqCxT4E1jp2IqsMJd36IamqzCSjJDj701_s8FKGE0L8MznMJqX7ddImYmR72gLvYJREyLFf7KP2yIl8odc8y11Q7QcILEU3nDHQx6JDombin&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Interactive Chart for PG Dec 2026 155.000 put (PG261211P00155000), analyze all the data with a huge range of indicators.
- [Procter & Gamble (NYSE: PG) Consolidates Near Recent Highs at $175.77: Can Bullish Momentum Drive the Stock Toward $180?](https://www.google.com/goto?url=CAESzQEBxCJF1xbLuFtnnLfVHs7li1YprhfX5rnJOOtoRKBjlpDdwNTMulSpw_HBh7j8bGoH4rWcG9qU9isDoZKv3Nl09YNmHBaU8FvXp3pdxfA-R2ASyO51TdWXcyeVZx0XsMkVSm9qUNm4mYf3wXZE99fcjSVbvhJ58gfPurejLXqOnYEBLbWcZjxwvmcHwLz2fDfjB8xhIRjft60cyIOC9OU7qmbX7GsOkzFqMDdRamSvhikwOTnJ53b7aX_QiVrGphmxqiQnjFZEjhVY4JhI&gsessionid=vHbnz1bWIp8cJXs-S0MZGDytT2Kglv6v4rDup6oNbFOLAmNis6bErg)  
  <sub>kalkine.com, 15 hours ago</sub>  
  Procter & Gamble (NYSE: PG) Consolidates Near Recent Highs at $175.77: Can Bullish Momentum Drive the Stock Toward $180?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 175.35 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 172.72 (+1.5%), 50d 163.93 (+7.0%), 200d 151.15 (+16.0%); 50d above 200d
Momentum: RSI(14) 64.4 | MACD 3.477 vs signal 3.640 (histogram -0.163)
Returns: 1d -0.7% | 5d +0.1% | 1m +4.0% | 3m +20.7%
52-week range: 138.04 - 177.08 (now 95.6% of the way up)
Volatility: ATR(14) 2.60 (1.5% of price) | annualised 20d 13.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 406.42B
Valuation: trailing P/E 26.49 | forward P/E 23.56 | P/B 7.48 | PEG n/a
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
Price target: mean 178.57 (+1.8% vs last close), range 151.00 - 197.00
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

- [BCE Inc. (BCE.TO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/BCE.TO/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest BCE Inc. (BCE.TO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [RY Dec 2026 155.000 put (RY261218P00155000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/RY261218P00155000/chart/)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Interactive Chart for RY Dec 2026 155.000 put (RY261218P00155000), analyze all the data with a huge range of indicators.
- [This analyst just raised his price target on RBC](https://www.google.com/goto?url=CAESkwEBxCJF1y7z15dKsWR6qjZSR1U7XnNQvpZMy0yMVOtkGB1mtkgf5NHcSBMshPqzOLooNvJzrUDzeYlCa5GslwQbu7A9HjNzFExSbD-vN3RFEdpDNRKHnreFF2HXe6aWC636MpUPlbE2p6m_pfe85RvJKIW7_H9r9sF0WX_pAhDNoNhpI1qOucsQG6wnfRsxJW06LZE&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>Cantech Letter, 19 hours ago</sub>  
  Royal Bank of Canada's (Royal Bank of Canada Stock Quote, Chart, News, Analysts, Financials TSX:RY) strong credit performance and outlook for higher returns...
- [VFV vs. RY Stock: Where Should Your Next $5,000 Go?](https://www.google.com/goto?url=CAESigEBxCJF19O0rZvGjKbfG84A2hSRjDT8gIq-8zEdMYdwiDrLoHgkQdbEGhqj7Iw1_gEVD53YC4G6y2JCXo2Bh9ENKVzWul9orFT8pIDsT5J_PYcQzb1At5V15Twt-WiQP-jZCVgDw_KXGlnNaRYcaiuG89XhtlmihZoGp6ZK3Q1kCPtb_tOZQhedbeM&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>The Motley Fool Canada, 22 hours ago</sub>  
  How much of your financial future already depends on Canadian banks? If your mortgage is with one, your savings are sitting in another and your investments...
- [How To Trade (RY) (RY:CA)](https://www.google.com/goto?url=CAEShQEBxCJF12lN5PZq0Jy8TMsyhxvMRPtEeM8dA6JQA4tFwrq9FKOPkbHqCxp3s2yQxfEeB6UsgZxrfjbc_F0TnxHQxWjtrloCKECsjcWm-TOURZg4oiTKfYJaLAYZpxvdTbkd_CLkxMzo1cOeyVRFkm5wmj6RPwMFkl7m-rBwdLPYlo-pZzpU&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>Stock Traders Daily, 21 hours ago</sub>  
  Why Investors in Royal Bank of Canada RY Consider Price Action to be a Tell.
- [RBC Royal Bank announces change to prime rate](https://www.google.com/goto?url=CAESlAEBxCJF13qaSlzPsLzJR3JdJszr_wuNnwv9nYxl8ziX4cW_NjZrvAhnxRxKEeLP0emNcKPFfOSfG8DPL1vHTbWgTjhTrQWowT5fHS365e6vlbv1Wy2zrx57dKUSBEwlMi47NTrd-5s1AXURjYli6LFCwvvy0VkGgzSQLyjkw-AFI8MPD-Fml7vaVQ0qumWqh2CX-CmB&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>Quantisnow, 19 hours ago</sub>  
  TORONTO, Dec. 9, 2026 /CNW/ -- RBC Royal Bank is increasing its prime rate by 25 basis points from 4.70 per cent to 4.95 per cent, effective December 10...
- [Royal Bank of Canada (RY) Raises Prime Rate 25 Basis Points to 4.95%](https://www.google.com/goto?url=CAESuwEBxCJF15jsd1YgCQYJpyFfrLrRLbPC0O3L3YufKvJfGK3_o40hGc5miZF_2I-MeiDVvvcZw-vWfL7FjSc6b4TApdnlHy7nju4f0St8M-z3btjlPVopAKXQHnuvp5fXYrYf2jZS9YvhThT3c5CdMa1jvNW88qbEDfgCOlWC-NtNA3D9jA0DpL3wWe5Z8qhhzi6AXnU2ocoYXdX9TVg55UX-ymtNs9mo1dMpE4CxsO4_OZ3hNAe2bWQz_oKm&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>TradingView, 19 hours ago</sub>  
  RBC Royal Bank is increasing its prime rate by 25 basis points, from 4.70% to 4.95%, effective December 10, 2026.Material DetailsContext by AI AnalystThis...
- [Royal Bank of Canada (TSX:RY) Lifts Dividend 7% to $1.89 as Fiscal 2026 Net Income Climbs 13% to $23.1 Billion](https://www.google.com/goto?url=CAESwgEBxCJF1_Cpyv5d7wNw-KwAkp4OAtInu9G35I50UG6nmPWNzqLVIRKePR3NyDAwINDxHHtlqKi3Q9ECYXWJuLDBrfrHQqi0KaVZXaz7ZdqMOAJBlTtetDd9BH_ROgwW4TwXeA5O9rlLWXUb8asmos_yHFxBipEg41bS81HO3UeSCS0tm3vmjKiLhFjJisCurOLlANpemnv_md07opNzO0VjaFIs-g2zvBQegVRKp0KHLYP0lgqE2UpMXR04kyxl2fQxBQ&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>kalkine.ca, 5 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Why Micron Stock Suddenly Popped Today](https://www.google.com/goto?url=CAEStwEBxCJF16fRHo3kdNxXVRotND9S97USglrm033MGUk4DtrryX83oDllG5dthV6r6eN5FfVKeRgRG6PFZEkUfGiPW_8Cl2oAScESQNq3pnPBVkELQsTqlQqn_hfZFVYZDpsy-_BlOKg2N3cS6Z0aLneYN98WpWxltMQEA5Nfa3fu2BitNZ5TtbyvTEcMX3HpDhWUgjrdlRyug3L-j7n30oPaZBHKwxPCEaswdkh9zM6-vrCxryOvk5I&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>The Globe and Mail, 23 hours ago</sub>  
  Detailed price information for Royal Bank of Canada (RY-T) from The Globe and Mail including charting and trades.
- [How Much Would You Need in TD Bank Stock to Earn $6,000 a Year in Passive Income?](https://www.google.com/goto?url=CAEShAEBxCJF19YN2yQUTmpWa-_ZUDL8SXgymlHCXhj531-Fbe6CnY9Z0dVXlY7_6JKQMS2UWXyzk42MBd88_ig2NdWzWsbD9bgL5URRbeWagkLQdZMio9OsTkucmfG4_13PG7y2SM8KSVTNbaOn1En6TCIx7O5wsTsADW9s64PBz12PJZwf4R8&gsessionid=V2_7tF8sZVxV3U7uSN8sLjRcEdpGvNeITVVVS_UHJy5TeRYzJqJ5eQ)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  It will take more to generate $6000 in passive income with TD Bank stock in 2027 than it did last year. Discover three hybrid TD stock series that could...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 187.35 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 190.46 (-1.6%), 50d 195.87 (-4.4%), 200d 192.64 (-2.7%); 50d above 200d
Momentum: RSI(14) 40.4 | MACD -3.015 vs signal -3.168 (histogram 0.153)
Returns: 1d +0.0% | 5d -0.1% | 1m -7.4% | 3m -9.0%
52-week range: 157.85 - 217.87 (now 49.2% of the way up)
Volatility: ATR(14) 3.74 (2.0% of price) | annualised 20d 21.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 257.77B
Valuation: trailing P/E 16.38 | forward P/E 13.45 | P/B 2.72 | PEG n/a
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
Price target: mean 204.78 (+9.3% vs last close), range 183.78 - 221.84
Recent rating changes:
  - 2025-08-29 Argus Research: main, Buy -> Buy
  - 2024-12-05 BMO Capital: main, Outperform -> Outperform
  - 2024-08-29 BMO Capital: main, Outperform -> Outperform
  - 2024-06-06 Argus Research: main, Buy -> Buy
  - 2024-04-05 BMO Capital: up, Market Perform -> Outperform
  - 2023-12-18 B of A Securities: up, Neutral -> Buy
Institutional ownership: 50.1%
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

- [Aurinia Pharmaceuticals(AUPH) Stock Price Today | Quotes & News](https://www.moomoo.com/stock/AUPH-US?chain_id=Name1K9-3FXPhg.1lhei40&global_content=%7B%22promote_id%22%3A13764,%22sub_promote_id%22%3A57,%22f%22%3A%22www.moomoo.com%2Fstock%2FCQT-AU%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest Aurinia Pharmaceuticals(AUPH) stock price, quotes, financial information, news and analyst rating on moomoo App for your stock trading and...
- [The biggest job market stories of the year](https://www.biospace.com/job-trends/the-biggest-job-market-stories-of-the-year)  
  <sub>BioSpace, 10 hours ago</sub>  
  A recap of the trends that characterized the job market in 2026, including layoffs, underemployment and the H-1B visa fee's impact on hiring.
- [Teva EVP, U.S. Commercial Sold Shares Worth Over $1.3M](https://www.google.com/goto?url=CAESrQEBxCJF16plrGzSV6zvRozbntg4W3A_Q60Z3PBG1VbjjeOFi9IGdTJiFgw3A3oczXCAOdPJaxpcNxTCKhbnpKFbWSQQ_NCGPr57gKe-Kk6Cfsd7YyiqMCo_d2YIlTUP29VU5ux9HrHOEbg32ar_FLHtA22x3ASQ2obhxUHlgbSau8f1-piqfsqb0-jbnyv4sN8CAKTPI8V5ImownPsaBvoU94Pul7DDcTpQunr_ng&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>TradingView, 18 hours ago</sub>  
  Christine Fox, EVP, U.S. Commercial, sold 5574 ordinary shares on Dec. 7, 2026, at $40.1023 per share and 29689 ordinary shares on Dec.
- [BX Liq (BTAIQ) Stock Price, News & Analysis](https://www.google.com/goto?url=CAESZgHEIkXXrhPMK9ZuT4cbDPRdmhXSClB2CWpA3RMi2cQdvA_JYqgn7SZOK1euzlIvaru6vnpYweAsHOXlC5DFeI5HRUMMqm9SxIeYsNsh7M2UKluKZcTHNsqnE3C1rQI1BDuISaBdSQ&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>StockTitan, 7 hours ago</sub>  
  Get BTAIQ stock price & share price, chart, and complete overview. Includes news, SEC filings, earnings dates, insider trades, and key financials.
- [Teva Pharmaceutical Industries (TEVA) Plans Kfar Saba R And D Closure And 150 Layoffs](https://www.google.com/goto?url=CAES3gEBxCJF121ENyPdKY6opWfy3UoZUSmAIqaxwIugVLUenQBujV5dnlZ9mwLqyqClS0Rj1cmRT4MsY3A_4FFNezUGcVswbM7Z940S9HuogC6yaKNbEdzrhSuCIkd5Ci-33E_dXpr7ed8_1MG79fTbghnvykOW3g3gcOPQqh8_ajCefvrdqwpx20hYIOjmw5-wHFVcKrgg-89H-WxXQufRkV70M616EgnUgBMr5DVm7i351Azdo6Owp1KSPyn2ZiE5yCkcuqGqD8d4pxeE1gxfLkvmYk_7u8oUhUuQE-m60_g&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  Teva Pharmaceutical Industries (NYSE:TEVA) plans to shut its Kfar Saba generic R&D center, with around 150 roles at risk. Union representatives at the site...
- [Medincell: Uzedy royalties up 68%, revenue down 13% in the first half](https://www.google.com/goto?url=CAESuAEBxCJF12Hbhw0dUaYdD7r9qN6Qk_RCP03bid2q-nfLpyTi11PV-uDKq3LjiFb3sRxSSePBlfvuJzgmyB8EMRU5617TjWoeaidPiwbm7HzRyqDvtfkglHVvDcMurWF2495iRwpLXoncdLAl41qSV9ABa7rDYHxRE4ur66qlrydb546EMKfn4FZHOkUfoaNI0qim-V4D4M2sj9GB3h3dzyzIlULSz6MHmc7FueEdFtTPcbK9EjNORHx2&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>Idéal Investisseur, 6 hours ago</sub>  
  On December 9, 2026, Medincell published its results for the first half of fiscal year 2026-2027, which ended on September 30. Commercial royalties received...
- [Medincell Enters a New Era of Royalty-Driven Growth as UZEDY](https://www.google.com/goto?url=CAES6AEBxCJF1wF7OC2lhgI0J6OkY6APRXnN5--_onrohAlmiXUG88m9w83sEbkUyRjN2LESHtc52z6nuJUcoW1o71hmEzm_xu9t6fP4Z5uRZEa8LGznFa16UoBHv0KxWmDGPcioPlxHqb-fs5f9FuviArtLBmTOpuD1cYSwsmU_Y0L3KKQcD-KvlfC7X7fNSFN5frsKh0v6tjNLUj-9PW0R4lyfI8QBrbQemOPaftsuILgOa3gP45n_dO1RZZ18FNxFrNlVyS3sd7ZgSgEUWvyIVx-R0-ZPwgDUlhnQeWkgyjvKvWkyVvcBq9ny&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>Business Wire, 22 hours ago</sub>  
  Regulatory News: Medincell (Euronext Paris: MEDCL): Financial Highlights Commercial royalties increased by 68% year-over-year (YoY) to €7.1 million from...
- [Daimler fa il bilancio di oltre 750.000 km percorsi dai suoi camion a idrogeno e si prepara a mettere su strada 100 mezzi di nuova generazione](https://www.google.com/goto?url=CAES_QEBxCJF1-0ObO5BxU4wOVenN0_mCEOqm5G-RKkCsj11v6qYVBZCD_c14a3Gmh2qw82b_gNJEMD4M9KI4Tz6W4QJEFGgTpqYjU_CUIHvdvfFJ-yQ8U_pSsGHD7RMnAol18XYp0erF6zIR3Tmy0yiGzm0c-RScKgGW4enF4E0qeyLvx9Q6dPLpDAjkFhkdrMRI6uxD5naPjrEsGCa6jz5Xbs_cCyd02hqaTwNrYnAkFG6u-U4mG_5znocKgJi_C3F6Un8jlx9OQJtng1EeuQBPIuC8u-TNXtZTb7tt0snSvS5opJlsPupzfFx5hhpPwxaWKByhJ69rKO4XyhQaGTb&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>HydroNews, 23 hours ago</sub>  
  Having confirmed at the end of November that it had opted for liquefied hydrogen including for its new fuel-cell lorry, the Mercedes-Benz NextGenH2 Truck:...
- [Medincell H1FY27 Results: Royalties up 68% to €7.1 million, net loss narrows](https://www.google.com/goto?url=CAESugEBxCJF1_I2MC2qmyzL3RBMRt3-s0C6g4muZXNqk3YxUfP-ypkxJgvaNWbDoM-cgsNXWG24ObG61Nu1v6qekcBzS6aYj4aVsnekzmtmc2EK5uSD8V_7QMa9WhITj1Vj15yjvu42SlgfZJobpO37TpmzAKzIrEjK4ii2Dr3gnPvOKQoT1ktWwOocP_n5MbzbQJ8cUpJGdiaqzq7enGlR7xgj_PupRKF1meZDOnLPnTv7l8Pn0rngVF2hhxs&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>scanx.trade, 22 hours ago</sub>  
  Commercial royalties rose 68% YoY to €7.1 million driven by UZEDY sales. Net loss narrowed 10% YoY to €14.4 million despite lower service revenue.
- [Teva Pharmaceutical (TEVA) Insider Sale: EVP, U.S. Commercial Christine Fox Sells 35,263 Shares](https://www.google.com/goto?url=CAESuwEBxCJF11_llntJpasvlZoQC2W8iFYJvnv17lkGP3CeaGYUKquhgO0UDCa4_65c74lCueixQkU7uou-mVec55UA95-Vyhk4I4IBozZW_14jdj8pDlItjs25QR4sC8oSQgVxelIEbCKRsdLo1pvKI71NIJhDEWmKsr5Nb86aqHsXRt1YiEnWXIoZrfHidtZDd7qb6-lyZMqM2ygmROCSCbEayO4ShoTVD4H24svExKbt8bZ84s-JTyA_-W79&gsessionid=0Red54CGOGgQWfhYzPl7q6CBopFZxyet_EwbnC-rBs6fJ9RpQqUdWg)  
  <sub>GuruFocus, 16 hours ago</sub>  
  Christine Fox, EVP, U.S. Commercial at Teva Pharmaceutical Industries Ltd (TEVA), sold 35263 shares of the company on 2026-12-08, according to a SEC…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.28 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 40.39 (-5.2%), 50d 40.69 (-5.9%), 200d 35.60 (+7.5%); 50d above 200d
Momentum: RSI(14) 38.8 | MACD -0.618 vs signal -0.382 (histogram -0.236)
Returns: 1d -0.4% | 5d -3.6% | 1m -9.7% | 3m +3.2%
52-week range: 28.35 - 44.50 (now 61.5% of the way up)
Volatility: ATR(14) 1.31 (3.4% of price) | annualised 20d 41.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 44.67B
Valuation: trailing P/E 89.02 | forward P/E 12.23 | P/B 5.60 | PEG n/a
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
Price target: mean 50.47 (+31.9% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 75.0%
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

- [MicroVision Ships Record Volume of IRIS(TM) Sensors, Driving All-Time High Annual Revenue, and Strengthening Working Capital](https://www.tradingview.com/news/acceswire:b12f3df55094b:0-microvision-ships-record-volume-of-iris-tm-sensors-driving-all-time-high-annual-revenue-and-strengthening-working-capital/)  
  <sub>TradingView, 25 minutes ago</sub>  
  Highest monthly shipment volume in company history supports multiple active customer programs across an unprecedented range of industries,...
- [A planned drug-tracking network aims to help pharmacies and wholesalers meet federal tracing rules.](https://www.stocktitan.net/news/APUS/data-meds-ai-enters-into-blockchain-infrastructure-partnership-with-rmtcbjmef4ux.html)  
  <sub>StockTitan, 4 hours ago</sub>  
  DataMeds AI (MEDS) entered a blockchain infrastructure partnership with MindWave Innovations to establish MEDSChain, formerly known as PharmacyChain.
- [EVs account for more than 5% of auto sales in Japan for the first time (TM:NYSE)](https://www.google.com/goto?url=CAESpwEBxCJF16o1kF8fNUm7fH54o0--T7Dmo4ghueuxOvQV_GfcG27t-CMyaL3mYnmhtrlXg7aX1kcunAmaJGibk19zBObz6shkC8xuLQhh1U9vD_Ndb1_QoXc2EfBZLTS-t1w2kiDPxq2gGpeOE3rk6CSMZ2Z7xqdQPTa7ZCC-sOBCq_3CtAolAl3WJFMfpoTSZ52N8AGZCDU2Bto-ET86A1a4BlkBOyQMrg&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Japan EV sales topped 5% of the new-car market for the first time in November, with 16344 sold as subsidy funds ran out ahead of planned 2027 cuts.
- [Form 4 KIDOZ INC.: Tryon M. Williams (Director, 10% Owner, Chairman) For: 9 December](https://www.google.com/goto?url=CAESxQEBxCJF15X4qCvj8MXWSY743w6eJLlnztbaUnM7gROxVg2SoHpF-xqs4rmbceApWUXPv2pog2DYHqmoEpdnju_Vaa-iLK5A5MfKv5RW46E_j9ISxIxElcHo2S8sIl9oUmFAbRg9NCEVbcfwgUhhrftEmyn41LraJQyQ8qh9BvnUTn0JY4AYn7LaZYn_eusL4GxPk6mE7Q03BH1G1UO0SMzhazS2DywBT875IQwIdvsoxXNltZrcT6CCRFPJPAisAqe2OagNrw&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>Investing.com Canada, 7 hours ago</sub>  
  FORM 4, UNITED STATES SECURITIES AND EXCHANGE COMMISSION Washington, D.C. 20549. STATEMENT OF CHANGES IN BENEFICIAL OWNERSHIP
- [Greenwich LifeSciences, Inc. (GLSI) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZAHEIkXXHAIjRHDhBgpO7cwYwDP-x2nKupUaPrwVrZ4GaCoHhOFIbH9NAhyOCQDBEvxCcCq_1UD4ngRupyLyjRmc6TnGHqvfYciWqchW8XldlZKSHRja-zvSmUH6yCL_iu4Ycos&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest Greenwich LifeSciences, Inc. (GLSI) stock quote, history, news and other vital information to help you with your stock trading and...
- [(HBND) Risk-Controlled Trading Report (HBND:CA)](https://www.google.com/goto?url=CAESmQEBxCJF19EWzAGHz2C5ipwq0B8l3nWf9KOJd718MGmfSqM5k4Fa0zSLksN0uopkMuKeJuhlaGe65ymA9arod7kmPmOz1apo0_Ot32ueMUaB4hpfGbWXSsFQ8C_vwVW6nOdOiDnnRzNij3xUCU_qk4kQwkCwXgX6R-UHOv3TuWqD6BUS0-h-bmm8VmI3sgxWi_LmmwixK--wGpU&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>Stock Traders Daily, 10 hours ago</sub>  
  Risk-Controlled Trading Report for Hamilton U.S. Bond YIELD MAXIMIZER TM ETF (HBND) with Key Buy and Sell Indicators.
- [A customer's power complaint can take up to four site visits to trace. Tantalus' new system streams grid data in real time.](https://www.google.com/goto?url=CAEStwEBxCJF18eE-yKYMQSB9pMCEA3yts6SRLTs5UqATvXcarTlSiLaK0_1U9OqInctccv00tgFYGfdJg50oY5GJAbgjPUnhGv9TTPtlNSgzBmtuFwu6CwE5EZcAmQ_Cip-S-X3r6GONWSOHM78I9LssdiCUHNt0xNZCgCFrhJq9POvioHR1p7nbXRNfgT2GK_OWwoLkjyS5NxN7T5hamnxRkb3Zg5Zjt1JU5WFatUR5_g_E-jqOuP-B2o&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>StockTitan, 3 hours ago</sub>  
  Tantalus Systems (TGMPF) announced that TRUGrid Awareness is now available to utilities for real-time monitoring of power quality and voltage on...
- [Sensex Today Plunges 672 Points | Nifty Below 25,750 | 3 Reasons Why Indian Share Market Is Falling](https://www.google.com/goto?url=CAESpQIBxCJF14y61KS6PT01u1S_v9wS0kb5f9vtFhX1edDqMcj66jGaj6ujhoAALvEiA5irpTAbeO5DCOrFqy5sk5g06e-IE_KLf4uAxEvQTqaVQSrSNQ4DJPWpT_29b-kRBgI4uNy6lZfu4l1kZR02BDgrVUqXmxFllm5Y5aNJX1S33MMCoueUWxd5EOPMWV68M5GhCpOejF8rT9bmyE9djHFoOSLzz7Zxhi-dcPr8RFZ6Y8DMbFpSc57z7WUF9mkBQIUgIYoljVMtupsJqeL0f9z6uhy0cUtE3h5Ouj6Acrnjj02Y_9vFS9Bs5fBX-z4DE618InJlK5hLnOGUAAo6paY4VUBVjzdBjmITSmnAWD0eiOPOptxmIGaOROkBNeyVgPTobSM06Q&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The Indian stock market slipped into the deep red on Thursday, with Sensex and Nifty dropping up to 0.9% as US Federal Reserve's signal to increase rates...
- [(HMAX) Technical Data (HMAX:CA)](https://www.google.com/goto?url=CAESiQEBxCJF1-Py1vsNpZqnUgbFlPPXg35JmCoJHtGJkgLwnEOS1zJQZdkl8x0f7pDzdCNRCIOadNZlViwgp-LWK_x0Apf_-SeJSAKKSkrWkxIlo5JtxzQf3JMiRuSF3i8gA8hd88s_YczCgNtG5QZIxsilGMySspLrHOlh8C0X28cntraJdtFknaOksA&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>Stock Traders Daily, 9 hours ago</sub>  
  Changes to the Price of Hamilton Canadian Financials YIELD MAXIMIZER TM ETF HMAX Influence Investor Perception.
- [Cover Story: DNB set for next phase](https://www.google.com/goto?url=CAESkAEBxCJF14Vu8zuSfQCNU5_bwjjwzjrMG5FE1XkWGS6plhX5vl93OL1kEsQMntl5ix3ZaeTBGZjrbLQyBX_r3LVsP9OP3yrZBtK-HUhdH39p5QB9xt6IkKJI1JOOUrVxIglepJ1vrfMtjq_oZL8UK3HlsL3GsYzZ_pfGF-HB9AM1Z8GgidUA7bJFhXQRCeX3-fk&gsessionid=hYDpXp5wl5L77i7vH5gwDKDLKlJbFhJcWQsj1dEUgGjo9CNoLoLjJw)  
  <sub>KLSE Screener, 9 hours ago</sub>  
  FIVE years since launching Malaysia's first 5G network, Digital Nasional Bhd (DNB) is ramping up network capacity after securing RM5.2 billion in funding,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 208.12 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 212.18 (-1.9%), 50d 202.23 (+2.9%), 200d 195.43 (+6.5%); 50d above 200d
Momentum: RSI(14) 47.9 | MACD 2.089 vs signal 3.252 (histogram -1.163)
Returns: 1d -0.4% | 5d -1.9% | 1m -3.1% | 3m +5.0%
52-week range: 166.50 - 248.29 (now 50.9% of the way up)
Volatility: ATR(14) 3.92 (1.9% of price) | annualised 20d 22.7%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 244.24B
Valuation: trailing P/E 9.60 | forward P/E 13.19 | P/B 16.56 | PEG n/a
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
Price target: mean 238.08 (+14.4% vs last close), range 230.00 - 253.00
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

- [ExxonMobil's Roraima Block Faces Uncertainty Amid Guyana-Venezuela Dispute](https://www.benzinga.com/markets/large-cap/26/12/64030675/exxonmobils-roraima-block-faces-uncertainty-amid-guyana-venezuela-dispute)  
  <sub>Benzinga, 11 minutes ago</sub>  
  Venezuela warned that oil and gas exploration in disputed maritime areas would violate its international rights, rejecting Guyana's announcement that...
- [Prediction: Here’s What ExxonMobil Stock Will Look Like in 5 Years](https://finance.yahoo.com/energy/articles/prediction-exxonmobil-stock-look-5-165002420.html)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Owning energy stocks can be tough. That's because the biggest factor determining their value is the price of oil -- and good luck forecasting that.
- [Bessent: Iran Will Lose “All Oil Income” by Month’s End. Crude Fell Anyway. Bad Sign for Exxon](https://www.google.com/goto?url=CAESrQEBxCJF16VXZ8Dx5D76PH_yetUDX0PSD1fVdgq9DX7pNVb29dGnatrbf7XdOSMdGPQaXeEHsJjQto4njCfP9QU-oQk_n8F-4REDr7cWcTrtuLIwUSoLdzksoMFNFgs4Cj6jzzz9aWy7XIwMuguWEwlEjF2oHKnw73ddWR43XOtDD27JfMxOBGEaECUOhkqRZlMrx6KFFZZp-b9x33NMwpajZLES0ZaOA9EgFU8-uQ&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>TIKR.com, 38 minutes ago</sub>  
  Bessent says Iran will lose all oil income, yet crude fell 2%. Here's why a 2027 surplus is a bad sign for ExxonMobil, Chevron and Occidental.
- [Fund Update: New $34.6M $XOM stock position opened by World Investment Advisors](https://www.google.com/goto?url=CAESsQEBxCJF11nxSXhXLypmJzj53JJT2qUORkw5-e4Uvr8tCUmu_cI0EAdKFJYLT2b1gBgL7Pq8lgreqInz1PafAr-oQz_B2Fx83rysZul2BKBtMzwyNrRsacqI8TsSthA51xWWskodAYFABza4OAHBTOGYOumtG_G_z25mmkKvRzvgGMin4bJ9ZuprUONJN3xECjpaX-4Sy9E2rQE9mVn_qZ8rXFroeLtvVI-678m5G6E2CFE&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>Quiver Quantitative, 19 hours ago</sub>  
  World Investment Advisors has opened a new $34.6M position in $XOM, per a new SEC 13F filing. This d.
- [Xometry: A Strengthening Business With A Demanding Valuation](https://www.google.com/goto?url=CAESmwEBxCJF11rYQxWNA3dAC4ffpU88MSBw9-Q1jL-ximqKxLw2y2pFoe8yRhqVnVnbObupbBjr0IZa5ARaPGAdLK7ALjUTXZ43_yrA42zrK0LEfdl3npdQR8uoi4lFd39hlMWCSXc25dZhINHtpXIGL-waABi9vK20L9jPQKS8xk7knixxVC6BS3YFOGvq3Z5cbUNYuVc4q9wiBtc5bQ&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>Seeking Alpha, 11 hours ago</sub>  
  Xometry continues to deliver strong growth, although tougher comparables and a potential stabilization of manufacturing demand tailwinds could lead to a...
- [ConocoPhillips Stock Rallies 41% in a Year: Is It Time to Buy?](https://www.google.com/goto?url=CAESywEBxCJF1y6dtfwVLFeX7Vx50antLWzHF5_oZm0LEtqKVxo1E2pkxzZyBVZXsmimGPLVVIzpmNvBnqBKlM_wxgNfp4va5rM-QMPsYxsdDFTmciTs46iFboUrAz8r3VHNQFUsAiQ09C4VcIh8OZ5gnAk8jTSCd1MqSANVX00N7xI_0DBjj6CnnmIeRu8UMeTxU36_Rsz5Y6vmbqRTi43_iujRBa_NN3aZwt3fh_UZFmNm76boSwORBbs9RoI9YmiXWOT21I8Q2aiJtI_bKA&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>The Globe and Mail, 22 hours ago</sub>  
  Detailed price information for Exxonmobil Holdings Corp (XOM-N) from The Globe and Mail including charting and trades.
- [YieldMax XOM Option Income Strategy ETF declares $0.0491 dividend](https://www.google.com/goto?url=CAESugEBxCJF19dhiIrVa7Kpf09_U9gOQhNmdo5m2qltHeMWrudeBLggugVxd9TZEiKdpM7-5uRLjjcNbRvuHOQxWjywmwR3ymz_hTEbKFhE3zsX944Y_3X3kqhAjPfgWvMVDfPV7W0tXbBkcrwZ-nWdZLri4VfIeVPGlfGF8q4WLrBH3auIPvMnd5b_16ITdZMejejk7K0vm4QZN0127ePZOLOpQrGEtn_6lG1CjDf_JcQAH3IvYrNYuhybLqs&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [XOM Dec 2026 175.000 call (XOM261224C00175000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXdLAX4HWGijBR9rgkbGtPEriMo5EhpQ-ERkcG24h5uu8PMl1PcvjTLCYLaIy8lcZDcmUR9nrhOXyEdOcxkgfoJYbapH4dlXKIMW8WLqChqn9nOhTQ3MvLPIk18yi2SFw0p49snCXR8qwsySZ899JLFoJC&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for XOM Dec 2026 175.000 call (XOM261224C00175000) – analyse all of the data with a huge range of indicators.
- [ExxonMobil Holdings Short Interest Falls From October Peak](https://www.google.com/goto?url=CAEStwEBxCJF15Jx3oAX8-vI8BM7WdNFTMbu42W8zvtD1DOLJoqR_DpDlmSs-V0mgOUraCXQ7-XMi3tNpD3UVzNhxKWPVdhoz_N7jBwqwxc1iyOUdNWPLGs2k0O8Q_fFpsewM-wtkA0s7VRPuVu1S7nddxJvjBlkpcBVpFd6ZrZ6PjI8k19nluqx5TKqrm2qL2PCoGtvmm8NGROiZPRnymVptGYjcKsH8O6GgIBWttIX5csSQan6cV4JnyM&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>Benzinga, 23 hours ago</sub>  
  ExxonMobil Holdings Corp. (NYSE:XOM) short sellers pulled back from their positions ahead of the company's Q3 2026 results.Short interest fell 6.40% to...
- [ExxonMobil Weighs Cepu Block Exit as Pertamina Eyes its Stake](https://www.google.com/goto?url=CAES5AEBxCJF1xSKxLDHiWaP5UGN1gyUhTnkskFg88TPrcn8Wvds8xSHvVb73E8yQ6-HkI3V-rHezi0bNnzoLpyM08UkwwmnIih8t03zt0WcYXh-UfE-vmWRBKq7b2pkv83f5VtvojvA66DfQgtLOkvmSc5DjVU5Dzygxb6lWklAgYnG402aV5hhngET9SvtCPGgKhasSndCrHlU75RagNOd7eXLJzj-lJ8MnQr2uD2HPb3D3qaz7Tk7n7P0_MairUiHlNdg8VGNhDiDbBvoYJLeBdsNJPlIRLRkbQ3rjtOMH1v1mXjGshQ&gsessionid=a4m-A1PMjEDvhC7A9JdAc6KCbXH0Tf2GS92Kd63DNf7siArYceEm8Q)  
  <sub>Zacks Investment Research, 23 hours ago</sub>  
  XOM weighs selling its 45% stake in Indonesia's Cepu block amid declining oil production and Pertamina's interest in acquiring the asset.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.02 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 162.44 (+0.4%), 50d 169.00 (-3.5%), 200d 157.57 (+3.5%); 50d above 200d
Momentum: RSI(14) 46.6 | MACD -1.742 vs signal -2.358 (histogram 0.616)
Returns: 1d -0.2% | 5d +1.0% | 1m -0.9% | 3m -1.8%
52-week range: 114.68 - 187.25 (now 66.6% of the way up)
Volatility: ATR(14) 3.21 (2.0% of price) | annualised 20d 21.4%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 664.99B
Valuation: trailing P/E 16.65 | forward P/E 13.19 | P/B 2.50 | PEG n/a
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
Price target: mean 184.50 (+13.2% vs last close), range 162.00 - 213.00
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

- [Grant approved for conservation of 320-acre parcel in Amsterdam-Churchill area](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abc38f431457ea4e341228d2d2cd9&url=https%3a%2f%2fwww.bozemandailychronicle.com%2fnews%2fbig-sky%2fgrant-approved-for-conservation-of-320-acre-parcel-in-amsterdam-churchill-area%2farticle_b520c9ab-1914-5316-9dba-185b2479e326.html&c=16076793203729735641&mkt=en-us)  
  <sub>Bozeman Daily Chronicle, 30h ago</sub>  
  County officials have approved $288,000 from the Gallatin County Open Lands Fund to secure a conservation easement for 320 acres of agricultural land west of Amsterdam on the Madison plateau.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.30 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 26.39 (-0.4%), 50d 27.11 (-3.0%), 200d 27.45 (-4.2%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -0.160 vs signal -0.205 (histogram 0.044)
Returns: 1d -0.1% | 5d -1.1% | 1m +0.2% | 3m -9.1%
52-week range: 25.44 - 29.49 (now 21.2% of the way up)
Volatility: ATR(14) 0.22 (0.8% of price) | annualised 20d 10.8%
Volume: 0.04x the 20-day average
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
Shares outstanding: 27.60M | fund size: 725.88M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Fed Raises Rates: Reconsider The 60/40 Portfolio, But With A Twist (NASDAQ:SPY)](https://seekingalpha.com/article/4976432-fed-raises-rates-reconsider-the-6040-portfolio-but-with-twist)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  60/40 portfolios could benefit from 10-year yields near 5%, while gold, commodities, and managed futures help diversify stock-bond risk.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.60 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 29.75 (-0.5%), 50d 31.59 (-6.3%), 200d 30.09 (-1.6%); 50d above 200d
Momentum: RSI(14) 39.2 | MACD -0.527 vs signal -0.641 (histogram 0.114)
Returns: 1d -0.4% | 5d -1.2% | 1m -3.8% | 3m -10.7%
52-week range: 22.36 - 34.10 (now 61.7% of the way up)
Volatility: ATR(14) 0.41 (1.4% of price) | annualised 20d 15.8%
Volume: 0.05x the 20-day average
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
US inventories, week ending 2026-12-04 (published the following Wednesday)
  Crude oil: 424.6 million barrels, +2.4 on the week (a build), 56% percentile over 52 weeks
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
Share count change: 1 week: -17.5% (-343.16M) over 8d | 1 month: -11.7% (-212.88M) over 33d
Shares outstanding: 54.46M | fund size: 1.61B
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.34 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 90.46 (-0.1%), 50d 91.07 (-0.8%), 200d 94.12 (-4.0%); 50d below 200d
Momentum: RSI(14) 45.4 | MACD -0.360 vs signal -0.389 (histogram 0.030)
Returns: 1d -0.1% | 5d +0.7% | 1m -1.8% | 3m -3.2%
52-week range: 89.72 - 97.74 (now 7.7% of the way up)
Volatility: ATR(14) 0.45 (0.5% of price) | annualised 20d 7.2%
Volume: 0.04x the 20-day average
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
Three-year record: +6.7% a year | beta to the market 1.02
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
Share count change: 1 week: -1.0% (-135.78M) over 7d | 1 month: +1.1% (152.43M) over 30d
Shares outstanding: 149.30M | fund size: 13.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [U.S. Treasury Yields Choppy After Fed Rate Hike](https://www.moomoo.com/news/post/1007153834/us-treasury-yields-choppy-after-fed-rate-hike)  
  <sub>Moomoo, 18 hours ago</sub>  
  ByEmese Bartha and Paulo Trevisani U.S. Treasury yields rose briefly before turning lower again after the Federal Reserve raised interest rates as expected...
- [Analysis: BlackRock Wants to ETF-ify Private Assets, But At What Price?](https://www.google.com/goto?url=CAESmwEBxCJF156c0zvl-MZeDdjvimuuGZhCP3G_Iiq6nz4ztuLs9afZutCIcMQN8XJ4ad4KaDuwYsuJDnNwPZ9pCG_zvj4py2jOqw3E85paxCCrFFYZsm4-FlFCX-MSHYMYNEnsoQXKY2tlnVEQnNrAR4JgzAA8rXbyigldKUGRntn2UPjQ4r_c5YliSaC49NUTrlfsZ93udhSlvggR1w&gsessionid=1Bwkj1TGNfAd4F1ogT_MpcvZwjR3MJTE79Fkwz4__PGiWN6uYYjNiw)  
  <sub>AdvisorHub, 23 hours ago</sub>  
  BlackRock's proposed exchange-traded interval funds are viewed as adding liquidity and pricing transparency, but investors still face tradeoffs.
- [Yields slide across the curve as the Fed hikes rates](https://www.google.com/goto?url=CAESlQEBxCJF15CBdH7CYpMTCZTrhJjjE5Jiv8BsoABg-k9DB-W61uL0nRJPP4fS_mA5yU0MzmGBBtLB4zzrULV3-d9zKJx2AtM270amc33EUtdKef-mogXH6T4QBItifpTCoDqNvjiTpM_IAeX5jOOvCK8FvefcDYnaa2mQT-c4HZhjDNsy79XhKmpvkgFe_8OyQCbd86JUkA&gsessionid=1Bwkj1TGNfAd4F1ogT_MpcvZwjR3MJTE79Fkwz4__PGiWN6uYYjNiw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  U.S. Treasury yields moved lower across the curve on Wednesday afternoon as investors digested the Federal Reserve's widely anticipated decision to raise...
- [Fed signals two more rate hikes: 5 money moves to consider before 2027](https://www.google.com/goto?url=CAESpwEBxCJF17Ybe71OcXNaQhsDzMOER4a1svwiAj8VR_hdEP7fiayKu5cVpsRqsZKumMTduHLftDb2XFArEzDthQv2ImVNG_S9aLtJgwd4DcGoRUncX9N4cbTm5d1kqcpOO0HcFdA1aPrqK4zHQa9H76i6C9S86zAsoF0W4opFT78BZLwl3PjHFJRIF9M5t5j9lsnIm-6ZrhCWTsJ1BPuKjfco7VfeRAqO1Q&gsessionid=1Bwkj1TGNfAd4F1ogT_MpcvZwjR3MJTE79Fkwz4__PGiWN6uYYjNiw)  
  <sub>Invezz, 6 hours ago</sub>  
  The Fed has raised interest rates again. Here are five money moves to manage debt, boost savings and protect your finances in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.33 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 76.49 (-0.2%), 50d 76.89 (-0.7%), 200d 78.94 (-3.3%); 50d below 200d
Momentum: RSI(14) 40.8 | MACD -0.229 vs signal -0.239 (histogram 0.011)
Returns: 1d -0.0% | 5d +0.0% | 1m -1.1% | 3m -2.9%
52-week range: 76.16 - 81.18 (now 3.4% of the way up)
Volatility: ATR(14) 0.25 (0.3% of price) | annualised 20d 3.2%
Volume: 0.14x the 20-day average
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
Direction: money going out (1 month)
Share count change: 1 week: -1.2% (-216.04M) over 8d | 1 month: -0.7% (-123.12M) over 33d
Shares outstanding: 228.24M | fund size: 17.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Fed Raises Rates: Reconsider The 60/40 Portfolio, But With A Twist (NASDAQ:SPY)](https://seekingalpha.com/article/4976432-fed-raises-rates-reconsider-the-6040-portfolio-but-with-twist)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  60/40 portfolios could benefit from 10-year yields near 5%, while gold, commodities, and managed futures help diversify stock-bond risk.
- [November CPI Preview: The Fed Just Hiked. A Hot Print Could Make It Worse](https://www.moomoo.com/community/feed/november-cpi-preview-the-fed-just-hiked-a-hot-print-117759705546758?chain_id=Name1K9-3FXPhg.1lhk1t0&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A107%2C%22f%22%3A%22www.moomoo.com%2Fetfs%2FSPXU-US%22%7D)  
  <sub>Moomoo, 12 hours ago</sub>  
  November CPI lands Thursday, December 10, at 8:30 a.m. ET, less than 24 hours after the Fed raised rates by 25 basis points to 4.00%–4.25%. The new pr...
- [The Yield Curve Is the Flattest Since 2024. Here’s Why Bank Stocks Should Care](https://www.google.com/goto?url=CAESswEBxCJF13IV6U6DS0vMk9zVscmamZog2yTfEJuP18Iw5wAWbJiU7DfloI0t8sGmnZR_QIXlYBySD7lLJxgAsJRf3j2CEWtVc3Kea6j4BEI7yFcqknU9PkJrcWU-rNwzhSPy6LJrJyMUk4WCLbjiGetW5-n1-n9JjiNiyfOC29usUn_VJx-ac35UFQNAvwcZcaD-FZeVa3eUO2stTin_I81N6h3rJvWdPzHhH09nBEwHZbqmRQ&gsessionid=HnSuz2i5SjUTyhIRMnDOBl9O8u-_6JeTnb_1WGeyxFRdF4PQeLIspg)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  The gap between the 10-year and 2-year Treasury yields closed at 0.18 percentage points on December 8, 2026, down from 0.22 points on December 7.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.13 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 90.95 (+0.2%), 50d 90.67 (+0.5%), 200d 93.13 (-2.1%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD 0.023 vs signal 0.042 (histogram -0.019)
Returns: 1d -0.1% | 5d +0.8% | 1m +0.1% | 3m +0.1%
52-week range: 88.92 - 97.99 (now 24.4% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 7.4%
Volume: 0.09x the 20-day average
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
Three-year record: +2.7% a year | beta to the market 1.20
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
Share count change: 1 week: +5.6% (2.42B) over 8d | 1 month: +6.0% (2.59B) over 33d
Shares outstanding: 501.67M | fund size: 45.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should Invesco S&P SmallCap 600 Revenue ETF (RWJ) Be on Your Investing Radar?](https://finance.yahoo.com/markets/stocks/articles/invesco-p-smallcap-600-revenue-102002946.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Looking for broad exposure to the Small Cap Blend segment of the US equity market? You should consider the Invesco S&P SmallCap 600 Revenue ETF (RWJ),...
- [Can Small Caps Keep Their Edge After the Russell 2000 Gained 0.7% to 2,734.86 on Fed Day for iShares Russell 2000 ETF (NYSEARCA:IWM)?](https://kalkine.ca/by-topic/mutual-funds-etfs/can-small-caps-keep-their-edge-after-the-russell-2000-gained-07-to-273486-on-fed-day-for-ishares-russell-2000-etf-nysearcaiwm)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Can Small Caps Keep Their Edge After the Russell 2000 Gained 0.7% to 2734.86 on Fed Day for iShares Russell 2000 ETF (NYSEARCA:IWM)?
- [Top 5 Rate-Linked Funds Under Strain After the Fed Hike: Which Carries the Heaviest Load, SPDR S&P 500 ETF (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ), SPDR S&P Regional Banking ETF (NYSEARCA:KRE), iShares Russell 2000 ETF (NYS](https://www.google.com/goto?url=CAES3wIBxCJF10ft_f5lEYTKw4mwEaxEuz8WcrLpus5fH-O-3JpFA2hqFyEdlTaXRixbGYXlvR_Hj8BJGcH1lhDGs6Djth0sjfbrMr5eP8YgluO6FIMIqvlJTF1jQDrDqaA7ltGQAzcr4EZhzi6EPc7J6M4zQFVImNElE83YbkMsx6977RfrUsj9BaKjBzr8BABgsK5KlbQwBfCNkz1F-MH7evndyRrahFiZPEC502d_545eEqKc5ABxIuTYLYTQ-cZpwmzaKRCF4v3pnTdWFN69JzVSk4T7vlTLBmEsTFj8R9Dz9Ejps7EVvvUy3odQDipDUOoc0N38wjURz-CjBLptBdjch7m_-wsd5E7o54ws6q0vJH7PZCII7ADnhAlM-DBWrQ0fv5kqf4nVCN_7LhKZIg-fgsTLtLKQumIykbJ3nGbzX1RQaZJpJnVMGqbnDRshY9a6N6cr_BX5KA-yxuBR1Q0&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>Kalkine, 2 hours ago</sub>  
  Top 5 Rate-Linked Funds Under Strain After the Fed Hike: Which Carries the Heaviest Load, SPDR S&P 500 ETF (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ),...
- [Options Whale Alert: $8.87M Bearish Call Spread Opened on $IWM](https://www.google.com/goto?url=CAESngEBxCJF1xBzALkStQ1k9UWO-wHumy1znu_GmsSaheCyX2Fxm0BItYihUFS7FIEx89CGKakqz6uDImd0H4ejF0QdqYxhyZprAYIFIHnNBctB4Sq9Em65akCqm64y3huJuCVr59yhcnEPa6DJMw5iPH4ISR9yd3639l0wVak1v52-4NT4Y_XchYF1juu71lXdKJgsQbWDbSrj-c21763rxA&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>Moomoo, 15 hours ago</sub>  
  iSharesRussell 2000 ETF(IWM.US)$ closed up 0.72% at $272.44. A trader sold 4000 Dec 15, 2028 $270.00 calls and bought 4000 Dec 15, 2028 $320.00 calls to op.
- [IWM 261210 286.00P (IWM261210P286000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbQHEIkXXyWelEXaDwnEO2ODC40qAHVlPpfeaTdOKQKsd5Rc2mU29K0WfOP8roiCykJtINKj5U2Dc2H-gRI-uqhW0L61UC4bC8IA84kbcygkHV565H8CExaD09aXLmIoiNgjE59IqYj9Eyeg7bFY&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>Moomoo, 18 hours ago</sub>  
  Stock Market · Options Market · Futures Market · ETF Market · Forex Market. Technical Tools. Stock Screener · Heat Map · Earnings Calendar...
- [IWM 261209 263.00C (IWM261209C263000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbQHEIkXX4E4Skk_fGEdfzynr-QNc0c7e3aJWlYJMHdyJXh8_VaJJl6Ze9lNMP6CA6RV8v7SUqa8v-ZUxBRbEvweG3UvMMTWNPg2SuJGGR6PqtLCW9Y6zTAvrXlCD4fm1j4DQx7WDYhUxej82wH0&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>Moomoo, 24 hours ago</sub>  
  Stock Market · Options Market · Futures Market · ETF Market · Forex Market. Technical Tools. Stock Screener · Heat Map · Earnings Calendar...
- [Stock Market Today: The Fed, Inflation, NVIDIA, and Jensen Huang Set to Make For a Volatile Morning](https://www.google.com/goto?url=CAES8AEBxCJF1xOyVkfi6Dxhgn6FfLURbddJ4SCzrbHSz81uZ38IFfOngvv93cZZyQLweS9NUoJYYz_m4zKl9p4RvSmdRHAbd93zN5H0Rhbe66U-w6w69D0RwcWGKfMjD_LRraVzkaxkVydPuiksRiCgfSOvp-a9P8vEXoEBX56vBZJNbJ50DkIcpxW-4-o7R9tRPdfqQbtkhSJxn1qrfu0qQomf-Z4cgwaNsaQOi27jdztMk-AQDFdMzMcFvqcaH2CrtbmMpIF8myLsLFzl1Q6v0p_hqB252O7gLaIb3So79BRjgi0ph_zEFUD3oS8zBjQhpng&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>The Globe and Mail, 58 minutes ago</sub>  
  Detailed price information for Nvidia Corp (NVDA-Q) from The Globe and Mail including charting and trades.
- [2027 Market Outlook: What Happens To The S&P 500 After The Market Shift Nobody Is Talking About](https://www.google.com/goto?url=CAESuAEBxCJF15WOJj1Wf4kk-DJiq7C4LuUDbJHrwpqiECeIQcjj3sNCAdU7NdyYhvaSTYJUsqZ5WXAzoR3d9aKXx3PuBAVJdOxDIaT4F_7TMzmJxEQ2dOD4NPkILrddJHcEAPQKmvAzjA-gNCrsuBjRHuvXsXj70S63c9apvb_9y7okOo_o7JVpF65ECA5F8nLD7d3jjuNF15ASFF3P5PhN-wmx-_yLOIH-J1w7DccDEaIaC4U1tYYrJOTe&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  S&P 500 outlook weighs AI spending and data center restrictions against sector rotation, with the Magnificent Seven at 29.71% of the index.
- [How to Invest in Fundstrat Granny Shots US Large Cap ETF (GRNY)](https://www.google.com/goto?url=CAEShwEBxCJF104DbTl8f67AuirepWvLSX1F0Fg9SMOTm8kVCjXXw_ukn9xScXCyC_ZXBZZMyY_lsEcNVRLIQbE1ru4C0v7GBAKMMzX9J3kigVP-w3dnzx1k7MkT7WIxWMuLWt3wxd3v5XiDd7eq-XNEksAxLcLO7zM47Lw6iFUj0UJBeww_ieIuCz8&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>The Motley Fool, 20 hours ago</sub>  
  The Fundstrat Granny Shots US Large Cap ETF (GRNY +1.06%) is Tom Lee's flagship exchange-traded fund (ETF), built around the market strategy that has...
- [Stock Market Today: Dow, S&P 500, and Nasdaq in Focus at the Opening Bell](https://www.google.com/goto?url=CAESrgEBxCJF1wVq9UlWFo6MPln2NG-J4mFMo2JhkvDeWnDW-q__ly2sb-FPM8yuSKoDMq4nLYvm_CoY8j8X1JYSF60WqSvNQMrtMwM8HJ1pVmBe8inAGR4NcN2_2_cVNGHMlh83dSmeZenDKW10W3V1wwI2A5Qw4weXOk5OW2gLuL4f_Uyiz9uUtGPJJKjGxhBbDXMwTloTV7bnamrjA6AKhIbPw9KthyqHW66Bewvv9eA&gsessionid=BrRkfYkQdnlEO3pHZJG_HfAKqB2LFLia1kTnyxC-ycFtlDpLb9jaog)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  NVIDIA (NVDA) climbs about 2% premarket even after a 29% monthly slide, as its delayed 10-Q comes due on Fed decision day. SPY and QQQ slip 0.2% and 0.4%...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 269.76 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 271.36 (-0.6%), 50d 275.39 (-2.0%), 200d 280.11 (-3.7%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -1.105 vs signal -1.344 (histogram 0.240)
Returns: 1d -1.0% | 5d -2.5% | 1m -3.9% | 3m -6.6%
52-week range: 239.61 - 305.09 (now 46.0% of the way up)
Volatility: ATR(14) 4.78 (1.8% of price) | annualised 20d 23.4%
Volume: 0.15x the 20-day average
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
Three-year record: +14.4% a year | beta to the market 1.28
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
Weighted price target: +11.6% above the current prices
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
Shares outstanding: 281.05M | fund size: 75.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Yields slide across the curve as the Fed hikes rates](https://seekingalpha.com/news/4680924-yields-slide-across-the-curve-as-the-fed-hikes-rates)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  U.S. Treasury yields moved lower across the curve on Wednesday afternoon as investors digested the Federal Reserve's widely anticipated decision to raise...
- [Saba Capital Management, L.P. Adds Eaton Vance Senior Income Trust (EVF) Stake -- Shares Look 100% Overvalued on GF Value](https://www.gurufocus.com/news/9249195/saba-capital-management-lp-adds-eaton-vance-senior-income-trust-evf-stake-shares-look-100-overvalued-on-gf-value)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A $4.77 Million Add in the Closed-End Fund Saba Capital Management, L.P. (Trades, Portfolio) expanded its position in Eaton Vance Senior Income Trust…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.62 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 103.35 (+0.3%), 50d 103.37 (+0.2%), 200d 106.66 (-2.8%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD -0.069 vs signal -0.084 (histogram 0.015)
Returns: 1d -0.0% | 5d +0.6% | 1m -0.2% | 3m -0.7%
52-week range: 101.83 - 111.72 (now 18.1% of the way up)
Volatility: ATR(14) 0.49 (0.5% of price) | annualised 20d 6.4%
Volume: 0.10x the 20-day average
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
Three-year record: +3.3% a year | beta to the market 1.23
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
Share count change: 1 week: +5.6% (1.78B) over 8d | 1 month: +6.1% (1.95B) over 33d
Shares outstanding: 324.89M | fund size: 33.67B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [When a $5,000 Stock Grows Into 30% of Your Portfolio at 68, These 3 ETFs Rebalance Around It Without Buying More of It](https://finance.yahoo.com/markets/stocks/articles/5-000-stock-grows-30-113319268.html)  
  <sub>3 hours ago</sub>  
  RSP gives every S&P 500 giant roughly the same small slice, while IJH skips large companies, so new money doesn't pile into your winner..
- [Here Are My Top ETFs to Buy in 2027 and Hold for Decades](https://www.google.com/goto?url=CAESiQEBxCJF12-xvKWBCGctRZVb0TTGqksT2MoTbySM6Fl-IfiichAgQ6fXoStLDksH89p5YN3I0IhRqllEVEpof1tt-Bv-BNJrWG8Qbowh4pf2i8etW37TkESf6VxaYQmyviyZb-udtM5FjPZCkkV5big16J2mozP2EKKueWyKn04myZVeihGcQtvPMw&gsessionid=gmT4t6fbr3o-mW6_WWZ7ttXKWZ6XBGLXIeujtCUGqjkmse399v9iig)  
  <sub>16 hours ago</sub>  
  The Invesco S&P 500 Equal Weight ETF holds the same companies as the S&P 500 but gives each about the same weight. The Schwab U.S. Dividend Equity ETF....
- [The Fed Raises Rates: Reconsider The 60/40 Portfolio, But With A Twist (NASDAQ:SPY)](https://www.google.com/goto?url=CAESoQEBxCJF17OPzBvJD8hKUDkrs53PJPhZR25Y2KW4bOJNeM-xRa_GOrDPB4GSm5enOBfba4gHDS14RI0JPJA8qovoxPLI8fjXrllFBOQCVI5BJotPrQHWyavcb48L6ChrbXntktiepMlQDwggvOs6yNEDx6L8FZn4aeu2Vy5dUBsv44hj4VYsMjEaPmyfuxbkfmhC2PcwsVdSJN_oqZX4aMySYQ&gsessionid=gmT4t6fbr3o-mW6_WWZ7ttXKWZ6XBGLXIeujtCUGqjkmse399v9iig)  
  <sub>18 hours ago</sub>  
  60/40 portfolios could benefit from 10-year yields near 5%, while gold, commodities, and managed futures help diversify stock-bond risk..
- [Should Invesco S&P SmallCap 600 Revenue ETF (RWJ) Be on Your Investing Radar?](https://www.google.com/goto?url=CAESmgEBxCJF1xml1UlgGcD10mbSTRpDTuHzspsiNMTHSxoyMwRZ_w7bgDmIjDdEWNxEdzK9FzyWdDModoJ2KqgLCLhnvSN-1Xi6cf894cmSuSUISZFqG3-4ui1fBbss1A7juiy5G9Q9LMTWn10NNrOZaHwBfwLsr7zWRkOuujEppabPmw8dShWCKMAcfXhvu7blqdxRKitWPpFuaAVN&gsessionid=gmT4t6fbr3o-mW6_WWZ7ttXKWZ6XBGLXIeujtCUGqjkmse399v9iig)  
  <sub>4 hours ago</sub>  
  Looking for broad exposure to the Small Cap Blend segment of the US equity market? You should consider the Invesco S&P SmallCap 600 Revenue ETF (RWJ),....
- [DoubleLine’s Gundlach Warns of Credit Deterioration as Fed Signals More Rate Hikes](https://www.google.com/goto?url=CAESzQEBxCJF1_65SKj9W7SWWSed3xbaGZ8nBSjUk1hCZthsetjImXNDf1TcHaLLb7AA_Cp32v2xMZzKY1b32SpRLSygwLXLmbD2VOuTxRQ9Jdt0EpSCfy4I-sx2--p5YCgVk-gq4wrfKeBjMLBYjRrH9gWgp5ar1jff53mAMm2fXA6UuJpS85euY5uUBPI1f7uIA_TR4XBidFeJ24O_39Gon1eOnJTAQk_OTmTsuagLIw5IhoutZHnJLIAz7xiolF6Sf7VR_wiZWouwY2-b556B&gsessionid=gmT4t6fbr3o-mW6_WWZ7ttXKWZ6XBGLXIeujtCUGqjkmse399v9iig)  
  <sub>17 hours ago</sub>  
  According to CNBC, DoubleLine CEO Jeffrey Gundlach said widening bank loan spreads showed classic signs of credit deterioration, with spreads well over 1000....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 216.49 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 216.90 (-0.2%), 50d 216.29 (+0.1%), 200d 210.18 (+3.0%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD 0.350 vs signal 0.322 (histogram 0.028)
Returns: 1d -0.8% | 5d -1.6% | 1m -2.0% | 3m +0.8%
52-week range: 188.07 - 223.33 (now 80.6% of the way up)
Volatility: ATR(14) 2.92 (1.3% of price) | annualised 20d 17.0%
Volume: 0.08x the 20-day average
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
Three-year record: +14.9% a year | beta to the market 0.75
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
Weighted price target: -6.3% above the current prices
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
Share count change: 1 week: +3.1% (3.07B) over 8d | 1 month: +2.7% (2.68B) over 33d
Shares outstanding: 476.51M | fund size: 103.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [XRP ETFs Are on Track for Their Worst Month Ever After a Brutal December Slide](https://beincrypto.com/xrp-etfs-worst-month-record-outflows/)  
  <sub>BeInCrypto, 4 hours ago</sub>  
  XRP ETFs are heading for their worst month on record as XRP sinks 26%. Bitcoin and Ethereum funds also see outflows.
- [November CPI Preview: The Fed Just Hiked. A Hot Print Could Make It Worse](https://www.google.com/goto?url=CAESwwIBxCJF1_tCbvRgxE0-8YYUMV9BkhHpjWkLskErERFgQ7T2pZQC31gM-qXp-ohvQnEISL5AXDeG9eBGn_2fpzgAWWZ3y6TDjHm3do2URAIginr9Rwkt53PfKcoNGDFCT8MsAHrpRWBtNM-WdI-SXXjIyaxekVCjSGN6-o8lEvOJXSWkQy5_PqgtHOlLsdjKV2xOb4R2Xyvv-Y5kc7-0NhqSJic3Rk8fC0Q1fuTzn35m7T4MaC_l4UPmFf2n8bd0Md2KlZpZS6UxU89u_nyNHTea7vJ9auEbBzPzTStCnX7gXqeB2BvhlhUEyqHZPzRfjW1ou080Tj5QAhI3FkJGOGZJO_2qmP7kYIvszkiM9QZuTO6pmypIQPiitDpWwG3zvyCKbN27PDQ-ufprdqITgMHDHMvnEXI_x3MHPvzPjo9BrNmb8Q&gsessionid=mZ3IZpBAMORT8IpeZCWkj9ZFlLHptoUGpWG19yNqR6fsOnZJFjpDkg)  
  <sub>Moomoo, 12 hours ago</sub>  
  November CPI lands Thursday, December 10, at 8:30 a.m. ET, less than 24 hours after the Fed raised rates by 25 basis points to 4.00%–4.25%. The new pr...
- ["Trading Turds": Charlie Munger Was Never Shy About Bashing Bitcoin, Calling It "Noxious Poison." Will The Latest Fed Hike Prove Munger Right With BTC Already About 60% Below Its Record?](https://www.google.com/goto?url=CAESmgIBxCJF1_ep2eV1I4WqQYTgAsJhun0GHhnm6DbJYU63DFNwnWX6MoeJih1VB7AZAuCf2ami27vIQGoOvB1k18YLatlgJVSeIFKxbO8XOhwLDQ_ymXfYKvl4wqnhu5IXJeFKmbBuzAsqS3RUMukb1HOX85DAQOZEi0z76uA6RZFqARJ4itxeQM2g1P2TzlaYu7NFdNqlePwmNdgbbB0DOtxSKG_Jd2qnPHEy3isENHIV46wkcEfZMki_2ycB0VY9PHfGu3ViP5x0cq5Z-Mk8_huykzgn2o49M2jYaOFRGvXWUwE_q6QmvSf0O6-R9g1Eu6VulMfQ1-9f3Gntno6j5F2ktwbKacSfyOlXghTLfrnWuzXLCUEw_XXjSAo&gsessionid=mZ3IZpBAMORT8IpeZCWkj9ZFlLHptoUGpWG19yNqR6fsOnZJFjpDkg)  
  <sub>24/7 Wall St., 5 hours ago</sub>  
  For most of the past decade, Wall Street had an easy comeback to Charlie Munger's insults about bitcoin: the price chart. Bitcoin (CRYPTO:BTC) set a record...
- [Fed signals two more rate hikes: 5 money moves to consider before 2027](https://www.google.com/goto?url=CAESqAEBxCJF19iamsI_SXE8WxeM6Viir1Hxnn53LBXAMJyZvuH-_QT543GWtMr1AxJP-ih-mBwUahZiQIFuhRrp8dPhwC1Do4ucyobpc0rxYNvKrLGe5EW_BzfV_xyrKX3cq_t9RE3oS-NGozB8wRO8Iz5owZWrEpB9gBQtoEabzBHp5R4qLYK_UZWXQQUMZst5jJzfFPo_hvVGhvpw7I51O1XBP2mF88NZ6qY&gsessionid=mZ3IZpBAMORT8IpeZCWkj9ZFlLHptoUGpWG19yNqR6fsOnZJFjpDkg)  
  <sub>Invezz, 6 hours ago</sub>  
  The Fed has raised interest rates again. Here are five money moves to manage debt, boost savings and protect your finances in 2027.
- [A Couple With $750,000 Will Split It Into Three Buckets: Cash, Bonds and Dividend Payers. Here's the Monthly Paycheck Each Bucket Delivers](https://www.google.com/goto?url=CAES9AEBxCJF17KmKS44sZ0_KOFJwuBDUawHnss8pzqPvb8_U3ZDlDaEr03t7_ASDEPDzHbrj0cEHvIeMrBMx67LyUcyKgwtdTr6N6juYvuWVzYWyRHlDudzFcZBPQD05gsaKHsnEmCnONHxN9DKFVEG3l78mHE1M2Y19x4OFAKXgWgnmXUQXFQAz4sH8iTgnHMTBgcdWSfLwc5DdH5nwPf0MpBOMlZki4szEoL9zo2tr1iA9ymhhw9LvkP_s0muWjIGFLg6bpEgKYK6oUJigoX2sJF5xyzQqiQIlKtq8HCQZFUHPSbiuKcDf_xr2M-xbfOg7tKjj-L6&gsessionid=mZ3IZpBAMORT8IpeZCWkj9ZFlLHptoUGpWG19yNqR6fsOnZJFjpDkg)  
  <sub>24/7 Wall St., 24 hours ago</sub>  
  A $750,000 portfolio split into cash, bonds and dividend stocks throws off about $2,000 a month, giving each slice of money one job.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.24 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 81.34 (-0.1%), 50d 81.35 (-0.1%), 200d 81.90 (-0.8%); 50d below 200d
Momentum: RSI(14) 44.6 | MACD -0.048 vs signal -0.029 (histogram -0.019)
Returns: 1d -0.1% | 5d +0.2% | 1m -0.1% | 3m -0.2%
52-week range: 81.05 - 83.18 (now 8.8% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.4%
Volume: 0.24x the 20-day average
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
Share count change: 1 week: -1.1% (-303.96M) over 8d | 1 month: -0.9% (-258.83M) over 33d
Shares outstanding: 332.89M | fund size: 27.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [India Gold ETF Flows at 10-Month High as Price Rout Lures Buyers](https://www.bloomberg.com/news/articles/2026-12-10/india-gold-etf-flows-at-10-month-high-as-price-rout-lures-buyers?srnd=homepage-americas)  
  <sub>Bloomberg.com, 7 hours ago</sub>  
  Indian investors ramped up purchases of gold-backed exchange-traded funds in November to the highest level in 10 months as a drop in global prices lured...
- [Divisia M4 Inflation Warning Hits 11 Months as TIPS Yields Climb - iShares TIPS Bond ETF (ARCA:TIP), iSha](https://www.benzinga.com/news/26/12/64019825/inflation-warning-lights-have-been-flashing-for-11-straight-months-heres-how-to-hedge)  
  <sub>Benzinga, 17 hours ago</sub>  
  Divisia M4 inflation signals flash for 11 months. See how Steve Hanke, Robin Brooks, and TIPS ETFs frame the rate and inflation risks.
- [CoreWeave and Nebius Stocks Are Falling on Nvidia’s New Warning. Who Still Owns These Neocloud Players?](https://www.google.com/goto?url=CAESvwEBxCJF1wruj1Y9rzlk0-8vyhIh1ST5-ts5o-r-2djURc2ehw7WrEDr7eqq4tN759csGFu_7ICKPHHjAoTueOYp4pRiqxWiiy9SDGxIKOvvN8IDV19KL-gw44xRWcif-HRLWZr4Z7ztZO14CrvSknMqC4DOTgiM3BaBi_u-stjWrcc1YMOd0bXmbpO75APPT9HgkIHjDSiOvnA2ehEaBEYISrzp0owkiPll0C1z88tsFDfmU1JSuo46yDECTpXHDQ&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 3 hours ago</sub>  
  Shares of neocloud companies CoreWeave ($CRWV) and Nebius ($NBIS) fell in Thursday's pre-market trading after Nvidia ($NVDA) flagged funding and...
- [Ethereum ETF Feels the Chill as FETH Loses $6.17 Million](https://www.google.com/goto?url=CAESogEBxCJF1zlRPMwUOsIVLzi_-72Hno_Od64uL95Q6UszPIVof1jGbZAolG08NM0-FWHtKTKxgqHcn0G4fEPG6u2q8X03vwBZt9spvboSZ--_QnsXVhIbBGQ-pii65N1W_HudFCSMFWFXvqHB-UAMCJPpwLc3tOT8yNOjW0SwCtRhggxhDP-LAHqK9ifP4er9MH0lWs_HejkXh_wMXzt4meY-cvk&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 5 hours ago</sub>  
  Fidelity Ethereum Fund ETF's FETH recorded a $6.17 million outflow on December 8, 2026, equal to 0.74% of its $831.10 million in assets under management.
- [3 Penny Stocks to Watch Today, December 10](https://www.google.com/goto?url=CAESiwEBxCJF1zhtbqeK2UmTezy0e9i5GuRfSIznbPFCVOC9ini-RwmUgQyrt7jBacdZpJux0CG6inDKHBuOagV8QogtJzIxC7XuKqYVtnb1DXeJuPRRN32C_lp49c9jHYFbi7v2S-twts0ifQKF_4Ia_MOnrCezfeM3tPaGGiNfcjg3OFGu2pWQntT9flM7&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 1 hour ago</sub>  
  Farmmi ($FAMI), XChange TEC.INC. ($XHG), and Mobix Labs ($MOBX) are among the penny stocks to watch on December 10 according to TipRanks' Penny Stock...
- [Stock Futures Under Pressure as Investors Digest November CPI Data](https://www.google.com/goto?url=CAESnAEBxCJF12DmWNGp_KoJedSSaxHPeMIjPF9Tt5za1GNOcAcBTQXmLa-Ni-4QHOCFyi_dvJrf3pHajqOwJ_tyJnm9RM5w9-NedcS3KH1bkXH-Cknf95vuW8nFfbC-8DJjskgrBtouvDXzfge5mlyDtv_XbL2oLQy5KXAkARFwIOIxjLhi2SYkJr3IcatgqYqwYQW5ZrRUBW7eVpUh1eA&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 1 hour ago</sub>  
  U.S. stock futures were under pressure on Thursday morning as investors digested November's Consumer Price Index (CPI) report. According to the Bureau of...
- [Blue Owl Capital Stock Dips 3% on a Failed Data Center Sale](https://www.google.com/goto?url=CAESlAEBxCJF1-muit7853OJtHvBisx2ypzf54FXQZDxK001U8OKDMlDZIVPaMNWEIXzIxI40NspGbDp79YoeFY2SsgcYcC2kP_2rLCqFJIR_wYWRjEf6Jgogts3BP7qyqA3AocskBMk7U0IbeBonEPrIDkE_H-h303Nko1DDU7bB7iXg8HMh1XKvAAPq1Mv_VOpxeZ7bOr1&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 38 minutes ago</sub>  
  Blue Owl Capital stock was down over 2% on Thursday alongside a data center sale update.
- [Target Stock (TGT) Falls as Top Analyst Downgrades to Sell — Here’s Why](https://www.google.com/goto?url=CAESnAEBxCJF11bTKqmhYdKohEvWXfVF9fAM1j5FJKQHVxRDNiaCXKVz2I6WhwFJcPBejdRbxUZOkypXxIEq8tejV7ff7obRWN7EBKm8UrEeesrat3gfCURCtH4rj810ozzt4Lf6y0saU2tB5QkGIzp_Yvvw208LlLwuuhTCBlEiUPdpJI3yqVtf_3faXsUhwmehBX4wViSxptyqUIKPubc&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 1 hour ago</sub>  
  Shares of U.S. retailer Target ($TGT) fell 3% to about $166 during Thursday's pre-market session. This came after four-star Goldman Sachs analyst Kate...
- [These 3 ETFs Have More Than 15% Upside, Says the AI Analyst](https://www.google.com/goto?url=CAESkwEBxCJF1_nW9Injd6O0fnjc-Xw9rlbTNJ8OA-ObmFw8Z-Z-GhN8NRB8IjJcDUXdcMSnQR3iVSd8BnEEHY6y0WNcSzkHRFz8g6akqwrEieiEbr32OBkYGMySBM9BaY-znIhAOkbFAIxO--S0f1KNy9lxx8srePFb4190uyzXHQZ0RYqFCpGd_3ow8NhBIEfxcbvmZ-o&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 11 hours ago</sub>  
  TipRanks' ETF AI Analyst sees more than 15% upside potential in Vanguard Russell 1000 Growth ETF ($VONG), Invesco S&P 500 High Beta ETF ($SPHB),...
- [Michael Burry Buys the Dip in Adobe Stock – May Add More as Shares Fall](https://www.google.com/goto?url=CAESnwEBxCJF1y2Kd48dUaEM0AcHunjD8N64UbBPbmAKFZ2PK3XvEoP3AKumIvE5xthsJRYzELG0y4S40c25ghGDZVspVYdEcMKy00eHeoqzJbQTrEjVGzcpnu2CleVjTbqtfUw_mCjQVkrhQgA0Uss-M7SFX9fBZ3wbDMpHyE-SVl5WqctjM8v4u8TUs4yFO17mMQvJZrZ647H8c6Xl0ju25c0&gsessionid=jUqfGw_LK-hEoXGzP7XGl9K9aMACqJWbKWYP0G_hciEoRTPuxgO0MQ)  
  <sub>TipRanks, 3 hours ago</sub>  
  Michael Burry, the investor known for predicting the 2008 housing market crash, has increased his stake in Adobe ($ADBE), making the software maker one of...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.73 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 104.87 (-0.1%), 50d 105.21 (-0.5%), 200d 108.09 (-3.1%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.281 vs signal -0.249 (histogram -0.032)
Returns: 1d -0.0% | 5d +0.8% | 1m -0.5% | 3m -1.0%
52-week range: 103.90 - 111.88 (now 10.4% of the way up)
Volatility: ATR(14) 0.39 (0.4% of price) | annualised 20d 6.2%
Volume: 0.05x the 20-day average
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
Three-year record: +3.1% a year | beta to the market 0.78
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
Share count change: 1 week: -1.2% (-171.08M) over 8d | 1 month: -0.6% (-87.87M) over 33d
Shares outstanding: 137.09M | fund size: 14.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  iShares 20+ Year Treasury Bond ETF (TLT) · 1.59% · -1.04% · -4.76% · -7.73% · -7.75% · -45.37% · -0.83%.
- [Reflections on Long-Duration Treasurys](https://etfdb.com/etf-strategist-channel/reflections-long-duration-treasurys/)  
  <sub>ETF Database, 18 hours ago</sub>  
  Long-duration Treasurys have had a difficult year in 2026, mostly because of concerns surrounding the Iran War.
- [Bond Market Reacts to Fed’s ‘Hawkish Hike’](https://www.google.com/goto?url=CAESjgEBxCJF16t9T62A7LmZjnO5ot7itBURDPCf6WVV2HYJZla_YtsoF9ZgXuYYbEeWGyklTWI6dzrZry9RgpeM7KXkJZv8Ihgo6aKLpY2uN9T6IVYB4JsoZudXq_pPi61n851WFie7HVFTDmFwEoYqr2wQxqCltlTGyLWClY025GXS5vlGXdeM7iymdABa114g&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>RealMoney Pro, 17 hours ago</sub>  
  The Fed was more hawkish than expected, and the most interesting reaction didn't come from stocks.
- [The Yield Curve Is the Flattest Since 2024. Here’s Why Bank Stocks Should Care](https://www.google.com/goto?url=CAESswEBxCJF16WL1D70ktPf_UgHr0l-kCwMUr2O-83ZOrtX3LNS2aG_d2eFqbN5U8TtDH9Aa77_kNVD4N7qCW5CPwTFQxM4WaVJVduq5bA-TguPM_CYeeuc4VociQbjxwVXHBpT4itvvE_54wFxEdnW46noN4hqOh4EOPKygw9LJuAiaR8TDoyRWr45OdTWX7poIZkI2fLcZAcWMvRt3JvFxsFlQZiBCDP_CGpjfVEopaM2dir58A&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  The gap between the 10-year and 2-year Treasury yields closed at 0.18 percentage points on December 8, 2026, down from 0.22 points on December 7.
- [Trump Says Fed ‘Doing Everything Possible To Kill’ American Economy After Central Bank Hikes Rates — Morningstar Sees A Cut In 2027](https://www.google.com/goto?url=CAES9wEBxCJF1w9-SagFXGNoEuoItcg8jUdSviMMN5dthpyR1Jnb-S8X3To4EEE_Kkz7XHs6bDpvKn_jRdqp7KkGsUk879aOHv2dCEbJQDTn5qEcJqHlz3_23BHFzku73AMn_sSc6oJhN2NNIjOHTW7MY5kMitIM5Qtu7891iahkUdpOq4kgSJ3J3CinKqFWsQZYZcqtKeKeohX7k3Kj-WRn34lfkdbAMn1Qlh4RTHq58MlGZO5CvvmOnS-u-OlIpWVkn1YzPuVI_RU-3x3AlQHHf68bj0bcMUOKHmQAgQ7a1zOX_A0nON3_w3P42ZBliZThPM6hXAyk-Au1&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>TradingView, 12 hours ago</sub>  
  U.S. President Donald Trump pushed back on the Federal Reserve's decision to hike benchmark interest rates by 25 basis points on Thursday, accusing the...
- [iShares 20+ Year Treasury Bond Buywrite Strategy ETF (TLTW) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXVfy0b1jhBvI_H-SULNA2EHgdGfjA88fq-Jeu-IWtaR_eGjw09X8DD4KcpHXKQoAS3ovfFYBAu77FIb3QlvTMV7cZlTUp49pA7yyxH5UUu-25sylqK91wwIWYPWugdw&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond Buywrite Strategy ETF (TLTW) stock quote, history, news and other vital information to help you with your...
- [Fed Should Favor ‘Hawkish Hold,’ Apollo Economist Says — Natixis Sees Greater Chance Of ‘One-And-Done’ Hike](https://www.google.com/goto?url=CAES3QEBxCJF132Bjqyl_G3bxOoyR00aRNm164jgZthj3IG0X7R-HB-MhgZDjZGlpWokW3o_PkCrnC2OJ6b-pN9WZsuuPRmaJlNp9DQa5w8l2CnUETBhrvXQ_i0aDd_lfWe50dOYqGZ2tPthTEqTaGdGehd-tkD-ZsRwFVQrzbITZwNW6tV5omlQF4NTwMb4Z5TLJsaSyhyCDfHLdN_6AzL5yzlbq1UpD0SQUE1MzcKSJ00o3NRuaduDSZKWezPvc21fyDvf2SlMEyC-M2jjRyPa0LD5PoW-K1kL-zxiEoOO9g&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>TradingView, 22 hours ago</sub>  
  Natixis' Hodge expects few further hikes, betting inflation will move closer to the Fed's 2% target in 2027. Goldman's John Flood said the S&P 500 could...
- [November CPI Preview: The Fed Just Hiked. A Hot Print Could Make It Worse](https://www.google.com/goto?url=CAESwgIBxCJF192xwhljBHOAteGzn9Db3_lnGLBvIE6DPyK4dlpZtCopCGHI4z7LuWxKZjXsqQ2vRy8vpMyQPOCwQL3mCP6I6WGyeUCMZXozlJT2p_th7Q7Ygs3WA6ytcoE031Vbf6D7fClHnu49GdEaFJvzAbfNGmrDe3hF7CeG7IZrBzYFZQPNuKTR_I6Sho6PoUSQnSb-LhwkC_dv06p3-_2lQgS5_ttDaUbcwUDtZZf40qX77YsoxukI88FN2gyH9apziOz8tC09f031_sL3-fArG1Vfh7x8ZXlTX22HoVFe-J2UkK3Oxy8g6ux8eoChR0WkzdrWUI99TJxXds_421f2BOieh2kRDWvr-S7nZQPQKZp_hqV4LgrA8Cc9dtIFy8sVsI5es5CyA45lrytmm93KOuGcFvQTFyLTJQEIoG81mBx9&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>Moomoo, 12 hours ago</sub>  
  November CPI lands Thursday, December 10, at 8:30 a.m. ET, less than 24 hours after the Fed raised rates by 25 basis points to 4.00%–4.25%. The new pr...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXj3oCANUFyedrqWi_qZWmxJdB1IAjVtZ896JIoOdeYVJNgvuTXwlMxnQR_YFc-gTwo0j4DNrwAVVR6f9_BolhMZH3T18jVszia2pxALhVqipKcy_XBn-K&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Yields slide across the curve as the Fed hikes rates](https://www.google.com/goto?url=CAESlQEBxCJF178QpxeSOYFtFChSSERRSMWpxonFsDnUjcyzr14IiGaj-WzgpSmciJSdBfxcqn1WZldLVrkBKCC1JgvBne_LLbO0C8uQh8KohkN13UTzvAFR-5D4X41YbU5vIJUm-JprNooF_ZS-G68QwIQs4YCl7ZuSaMNEbDrqryrmA4WebpCXDwfbSRJOTt10zEQd_CcseQ&gsessionid=YSSLXYMjFoXfIoFIozNvlbDlAWknaulVWJLoo0-oenxdMqSZ3GNU9A)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  U.S. Treasury yields moved lower across the curve on Wednesday afternoon as investors digested the Federal Reserve's widely anticipated decision to raise...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.01 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 80.57 (+0.6%), 50d 80.24 (+1.0%), 200d 83.59 (-3.1%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD 0.015 vs signal 0.020 (histogram -0.004)
Returns: 1d -0.1% | 5d +1.4% | 1m +0.2% | 3m +0.2%
52-week range: 77.11 - 90.82 (now 28.5% of the way up)
Volatility: ATR(14) 0.76 (0.9% of price) | annualised 20d 13.1%
Volume: 0.14x the 20-day average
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
Three-year record: -1.1% a year | beta to the market 2.28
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
Shares outstanding: 109.70M | fund size: 8.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.12 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 29.76 (+1.2%), 50d 29.31 (+2.8%), 200d 28.29 (+6.5%); 50d above 200d
Momentum: RSI(14) 72.8 | MACD 0.229 vs signal 0.225 (histogram 0.004)
Returns: 1d +0.7% | 5d +0.3% | 1m +3.3% | 3m +7.3%
52-week range: 26.47 - 30.12 (now 100.0% of the way up)
Volatility: ATR(14) 0.13 (0.4% of price) | annualised 20d 4.5%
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
Share count change: 1 week: +0.9% (4.25M) over 7d | 1 month: -1.8% (-8.73M) over 30d
Shares outstanding: 16.23M | fund size: 488.91M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [欧洲ETF-Vanguard MSCI收涨0.18%，成交额2.86亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abb2e18614aa0bff4a08f98b3f949&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-10%2fdoc-inkcqveu9767046.shtml&c=13082548877508543655&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月10日，欧洲ETF-Vanguard MSCI（VGK）收涨0.18%，报86.93美元，成交额2.86亿美元，市值296.48亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 85.84 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 86.14 (-0.4%), 50d 86.77 (-1.1%), 200d 87.69 (-2.1%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.246 vs signal -0.387 (histogram 0.141)
Returns: 1d -1.3% | 5d -0.7% | 1m -4.2% | 3m -4.6%
52-week range: 79.18 - 93.19 (now 47.5% of the way up)
Volatility: ATR(14) 1.07 (1.2% of price) | annualised 20d 17.1%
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
Weighted price target: +28.8% above the current prices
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
Share count change: 1 week: -3.5% (-1.29B) over 8d | 1 month: -0.1% (-48.47M) over 33d
Shares outstanding: 419.70M | fund size: 36.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Emerging Markets Stock Index Fund ETF (VWO) Stock Price Today: $53.89](https://pluang.com/en/asset/usstock/VWO/10766)  
  <sub>Pluang, 4 hours ago</sub>  
  Key Stats ... Track Vanguard Emerging Markets Stock Index Fund ETF (VWO) stock price today on Pluang, updated in real time with live charts and market data. Over...
- [ETFs Investing in Grupo Cibest S.A. Unsponsored ADR Pfd Stocks](https://www.tradingview.com/symbols/DUS-7O3/etfs/)  
  <sub>TradingView, 23 hours ago</sub>  
  Explore funds investing in 7O3 in a single list with price, expense ratio, and more stats for an in-depth analysis of new opportunities.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.78 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 54.12 (-0.6%), 50d 56.28 (-4.4%), 200d 57.96 (-7.2%); 50d below 200d
Momentum: RSI(14) 44.3 | MACD -0.583 vs signal -0.718 (histogram 0.135)
Returns: 1d -0.7% | 5d -2.4% | 1m -4.8% | 3m -10.9%
52-week range: 50.62 - 61.44 (now 29.2% of the way up)
Volatility: ATR(14) 0.99 (1.8% of price) | annualised 20d 32.5%
Volume: 0.07x the 20-day average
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
Three-year record: +13.4% a year | beta to the market 0.77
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
Weighted price target: +63.3% above the current prices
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
Shares outstanding: 1.42B | fund size: 76.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Avoiding Lag: Real-Time Signals in (ARGT) Movement](https://news.stocktradersdaily.com/news_release/52/Avoiding_Lag:_Real-Time_Signals_in_ARGT_Movement_120926034201_1796848921.html)  
  <sub>Stock Traders Daily, 23 hours ago</sub>  
  Price-action only: Global X Msci Argentina Etf (ARGT) movements set the tone for institutional models. Avoiding Lag: Real-Time Signals in (ARGT) Movement.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 68.15 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 69.20 (-1.5%), 50d 77.72 (-12.3%), 200d 88.63 (-23.1%); 50d below 200d
Momentum: RSI(14) 36.7 | MACD -2.422 vs signal -3.005 (histogram 0.583)
Returns: 1d -1.5% | 5d -1.3% | 1m -7.5% | 3m -28.6%
52-week range: 64.56 - 102.94 (now 9.4% of the way up)
Volatility: ATR(14) 2.02 (3.0% of price) | annualised 20d 35.8%
Volume: 0.03x the 20-day average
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
Three-year record: +12.0% a year | beta to the market 0.13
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
Weighted price target: +71.4% above the current prices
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
Share count change: 1 week: -12.6% (-75.30M) over 7d | 1 month: -8.9% (-50.70M) over 30d
Shares outstanding: 7.64M | fund size: 520.93M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.80 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 109.60 (+2.0%), 50d 114.57 (-2.4%), 200d 121.79 (-8.2%); 50d below 200d
Momentum: RSI(14) 49.9 | MACD -0.400 vs signal -1.260 (histogram 0.860)
Returns: 1d -0.5% | 5d -2.8% | 1m -2.6% | 3m -9.6%
52-week range: 101.51 - 137.69 (now 28.4% of the way up)
Volatility: ATR(14) 2.61 (2.3% of price) | annualised 20d 36.4%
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
Three-year record: +28.9% a year | beta to the market 0.90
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
Weighted price target: +23.1% above the current prices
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
Shares outstanding: 2.55M | fund size: 285.09M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abf115fe84dfd95e9bb7eac0d4347&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dEPOL%3aPCQ%3aUSD&c=17129169269194685529&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the MSCI Poland IMI 25/50 Index. The fund generally will invest at least 80% of its assets in the component securities of the index and in ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.13 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 41.82 (-4.0%), 50d 43.01 (-6.7%), 200d 41.02 (-2.2%); 50d above 200d
Momentum: RSI(14) 37.6 | MACD -0.614 vs signal -0.587 (histogram -0.027)
Returns: 1d -2.7% | 5d -3.4% | 1m -8.3% | 3m -11.9%
52-week range: 34.27 - 45.76 (now 51.0% of the way up)
Volatility: ATR(14) 0.84 (2.1% of price) | annualised 20d 31.9%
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
Three-year record: +28.5% a year | beta to the market 0.89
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
Weighted price target: +13.8% above the current prices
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
Share count change: 1 week: +26.0% (255.62M) over 7d | 1 month: +28.6% (275.54M) over 30d
Shares outstanding: 30.87M | fund size: 1.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Ma vs Ewald | Prediction Markets](https://www.coinbase.com/predictions/event/KXITFWMATCH-26DEC10MAXEWA?marketTicker=KXITFWMATCH-26DEC10MAXEWA-EWA-KALSHI)  
  <sub>Coinbase, 19 hours ago</sub>  
  Live odds for “Ma vs Ewald”: Connie Ma leads at 57%. Trade on the future with Coinbase Predictions.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.06 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 28.12 (-0.2%), 50d 28.64 (-2.0%), 200d 28.92 (-3.0%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -0.095 vs signal -0.170 (histogram 0.075)
Returns: 1d -1.4% | 5d -2.2% | 1m -4.6% | 3m -4.1%
52-week range: 25.58 - 30.43 (now 51.1% of the way up)
Volatility: ATR(14) 0.38 (1.3% of price) | annualised 20d 19.2%
Volume: 0.16x the 20-day average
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
Weighted price target: -9.9% above the current prices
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
Share count change: 1 week: -3.7% (-46.66M) over 8d | 1 month: +0.7% (8.75M) over 33d
Shares outstanding: 43.06M | fund size: 1.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.25 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 58.00 (+0.4%), 50d 59.28 (-1.7%), 200d 58.72 (-0.8%); 50d above 200d
Momentum: RSI(14) 47.3 | MACD -0.252 vs signal -0.458 (histogram 0.207)
Returns: 1d -1.1% | 5d -0.6% | 1m -3.4% | 3m -3.8%
52-week range: 52.81 - 62.64 (now 55.3% of the way up)
Volatility: ATR(14) 0.86 (1.5% of price) | annualised 20d 20.3%
Volume: 0.04x the 20-day average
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
Weighted price target: +10.9% above the current prices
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
Share count change: 1 week: -1.4% (-110.80M) over 8d | 1 month: +2.6% (192.83M) over 33d
Shares outstanding: 129.28M | fund size: 7.53B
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.92 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 51.13 (-0.4%), 50d 51.25 (-0.6%), 200d 51.33 (-0.8%); 50d below 200d
Momentum: RSI(14) 46.4 | MACD 0.005 vs signal -0.077 (histogram 0.082)
Returns: 1d -2.1% | 5d -1.1% | 1m -4.5% | 3m -1.9%
52-week range: 46.79 - 54.72 (now 52.1% of the way up)
Volatility: ATR(14) 0.76 (1.5% of price) | annualised 20d 21.6%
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
Weighted price target: +5.9% above the current prices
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
Share count change: 1 week: +28.2% (309.04M) over 8d | 1 month: +32.1% (342.11M) over 33d
Shares outstanding: 27.63M | fund size: 1.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [European stocks slip as hawkish Fed signals weigh on sentiment; Germany inflation eases (EUR:USD:)](https://seekingalpha.com/news/4681068-european-stocks-slip-as-hawkish-fed-signals-weigh-on-sentiment-germany-inflation-eases)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  European stocks rise, with London up 0.52%, Germany's DAX up 0.61% and France's CAC up 0.30%; the U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.51 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 40.82 (-0.8%), 50d 41.33 (-2.0%), 200d 41.91 (-3.3%); 50d below 200d
Momentum: RSI(14) 44.3 | MACD -0.282 vs signal -0.346 (histogram 0.064)
Returns: 1d -1.2% | 5d -0.1% | 1m -5.7% | 3m -5.5%
52-week range: 38.08 - 44.59 (now 37.3% of the way up)
Volatility: ATR(14) 0.57 (1.4% of price) | annualised 20d 18.4%
Volume: 0.06x the 20-day average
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
Three-year record: +14.4% a year | beta to the market 0.90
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
Ratings by weight: buy 76.0% | hold 24.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.5% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.22B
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.04 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 56.00 (+0.1%), 50d 56.41 (-0.7%), 200d 58.21 (-3.7%); 50d below 200d
Momentum: RSI(14) 48.6 | MACD -0.238 vs signal -0.367 (histogram 0.129)
Returns: 1d -1.1% | 5d +0.6% | 1m -5.5% | 3m -9.6%
52-week range: 50.70 - 63.35 (now 42.2% of the way up)
Volatility: ATR(14) 0.86 (1.5% of price) | annualised 20d 20.2%
Volume: 0.05x the 20-day average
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
Three-year record: +23.0% a year | beta to the market 0.89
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
Weighted price target: +18.4% above the current prices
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
Share count change: 1 week: -14.2% (-171.15M) over 8d | 1 month: -11.3% (-132.03M) over 33d
Shares outstanding: 18.47M | fund size: 1.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Asian markets rise as investors shrug off Fed concerns (EWJ:NYSEARCA)](https://seekingalpha.com/news/4681035-asian-markets-rise-as-investors-shrug-off-fed-concerns)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets traded mostly higher on Thursday, led by gains in South Korea, Taiwan and Japan, as technology stocks advanced following the Federal...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.47 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 89.18 (+0.3%), 50d 92.60 (-3.4%), 200d 91.96 (-2.7%); 50d above 200d
Momentum: RSI(14) 46.6 | MACD -0.539 vs signal -0.890 (histogram 0.351)
Returns: 1d -0.7% | 5d -2.6% | 1m -1.0% | 3m -9.2%
52-week range: 79.74 - 99.32 (now 49.7% of the way up)
Volatility: ATR(14) 1.53 (1.7% of price) | annualised 20d 26.8%
Volume: 0.08x the 20-day average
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
Three-year record: +15.9% a year | beta to the market 0.88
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
Weighted price target: +18.6% above the current prices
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
Share count change: 1 week: +0.3% (58.46M) over 8d | 1 month: -1.6% (-389.22M) over 33d
Shares outstanding: 260.25M | fund size: 23.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Switzerland Withholds 35% on EWL's Swiss Dividends. Even at the 15% Treaty Rate, IRA Holders Get No Credit](https://247wallst.com/investing/etf/2026/12/09/switzerland-withholds-35-on-ewls-swiss-dividends-even-at-the-15-treaty-rate-ira-holders-get-no-credit/)  
  <sub>24/7 Wall St., 13 hours ago</sub>  
  Every June, Swiss dividends flow toward holders of the iShares MSCI Switzerland ETF (NYSEARCA:EWL), and Switzerland takes its cut first.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.21 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 63.56 (-2.1%), 50d 62.91 (-1.1%), 200d 61.99 (+0.4%); 50d above 200d
Momentum: RSI(14) 40.5 | MACD -0.078 vs signal 0.076 (histogram -0.154)
Returns: 1d -1.8% | 5d -2.3% | 1m -5.2% | 3m +3.2%
52-week range: 56.31 - 66.56 (now 57.6% of the way up)
Volatility: ATR(14) 0.77 (1.2% of price) | annualised 20d 14.5%
Volume: 0.09x the 20-day average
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
Three-year record: +13.6% a year | beta to the market 0.79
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
Weighted price target: +2.5% above the current prices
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
Shares outstanding: 28.62M | fund size: 1.78B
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.73 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 61.46 (-1.2%), 50d 63.84 (-4.9%), 200d 65.05 (-6.6%); 50d below 200d
Momentum: RSI(14) 41.4 | MACD -0.818 vs signal -0.988 (histogram 0.170)
Returns: 1d -1.1% | 5d -1.5% | 1m -7.3% | 3m -10.5%
52-week range: 55.33 - 71.61 (now 33.2% of the way up)
Volatility: ATR(14) 1.01 (1.7% of price) | annualised 20d 27.1%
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
Three-year record: +16.2% a year | beta to the market 1.11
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
Weighted price target: +57.3% above the current prices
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
Shares outstanding: 5.55M | fund size: 337.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.70 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 57.45 (-1.3%), 50d 57.82 (-1.9%), 200d 58.19 (-2.6%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.283 vs signal -0.316 (histogram 0.033)
Returns: 1d -1.4% | 5d -1.0% | 1m -6.0% | 3m -8.8%
52-week range: 51.63 - 63.23 (now 43.7% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 18.6%
Volume: 0.07x the 20-day average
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
Weighted price target: +12.1% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 86.57 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 88.48 (-2.2%), 50d 99.11 (-12.7%), 200d 96.09 (-9.9%); 50d above 200d
Momentum: RSI(14) 44.2 | MACD -2.891 vs signal -3.430 (histogram 0.539)
Returns: 1d -1.5% | 5d -7.7% | 1m -8.6% | 3m -21.9%
52-week range: 60.03 - 118.00 (now 45.8% of the way up)
Volatility: ATR(14) 4.44 (5.1% of price) | annualised 20d 94.2%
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
Three-year record: +29.2% a year | beta to the market 1.42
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
Weighted price target: +64.5% above the current prices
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
Share count change: 1 week: -16.4% (-1.71B) over 8d | 1 month: -20.7% (-2.28B) over 33d
Shares outstanding: 100.64M | fund size: 8.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error captcha or protection page found) (Bing's feed, direct: 1 headline(s), none naming EWT)

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.39 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 46.89 (+1.1%), 50d 47.13 (+0.5%), 200d 47.05 (+0.7%); 50d above 200d
Momentum: RSI(14) 52.0 | MACD 0.129 vs signal -0.034 (histogram 0.163)
Returns: 1d -1.4% | 5d +0.0% | 1m -1.2% | 3m -1.1%
52-week range: 42.73 - 49.39 (now 70.0% of the way up)
Volatility: ATR(14) 0.59 (1.2% of price) | annualised 20d 17.0%
Volume: 0.08x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.8% above the current prices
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
Share count change: 1 week: -5.7% (-217.21M) over 8d | 1 month: -3.2% (-117.68M) over 33d
Shares outstanding: 75.59M | fund size: 3.58B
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.50 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 73.65 (-2.9%), 50d 74.10 (-3.5%), 200d 75.64 (-5.5%); 50d below 200d
Momentum: RSI(14) 38.4 | MACD -0.762 vs signal -0.572 (histogram -0.190)
Returns: 1d -1.7% | 5d -2.1% | 1m -7.7% | 3m -5.1%
52-week range: 67.45 - 81.23 (now 29.4% of the way up)
Volatility: ATR(14) 1.41 (2.0% of price) | annualised 20d 21.2%
Volume: 0.09x the 20-day average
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
Three-year record: +7.8% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.91 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.6% above the current prices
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
Shares outstanding: 18.90M | fund size: 1.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Can Small Caps Keep Their Edge After the Russell 2000 Gained 0.7% to 2,734.86 on Fed Day for iShares Russell 2000 ETF (NYSEARCA:IWM)?](https://kalkine.ca/by-topic/mutual-funds-etfs/can-small-caps-keep-their-edge-after-the-russell-2000-gained-07-to-273486-on-fed-day-for-ishares-russell-2000-etf-nysearcaiwm)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Can Small Caps Keep Their Edge After the Russell 2000 Gained 0.7% to 2734.86 on Fed Day for iShares Russell 2000 ETF (NYSEARCA:IWM)?
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 2 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Asian markets rise as investors shrug off Fed concerns (EWJ:NYSEARCA)](https://www.google.com/goto?url=CAESmAEBxCJF16NVRM4Ynw5NWDjAAhrlyS8sOYK_lzKdkjbcKv3Gsy9oCEI6ivRZOHoinbjNAnNk6oYxwngb3_kVXt8U6xOJZQdW9w1P9c2HvfXNcAkuapU79oRSSg24rESa426hhPRD1gbfJVOfNS5vcc9zFL283OhJ73TIE7CuqOKa9W6k4uB_h4xKXfr3i2KNaTLF-mAH6LCmwg&gsessionid=Jl-BL8P2yl8bnfdyYj4OE2ztBt7WduMxD9gzW9jTn_RSz8LL-PKVhA)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets traded mostly higher on Thursday, led by gains in South Korea, Taiwan and Japan, as technology stocks advanced following the Federal...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 148.98 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 141.10 (+5.6%), 50d 152.67 (-2.4%), 200d 164.93 (-9.7%); 50d below 200d
Momentum: RSI(14) 52.3 | MACD -0.219 vs signal -2.421 (histogram 2.202)
Returns: 1d -1.2% | 5d -4.0% | 1m +7.0% | 3m -21.1%
52-week range: 88.58 - 219.20 (now 46.2% of the way up)
Volatility: ATR(14) 6.58 (4.4% of price) | annualised 20d 68.9%
Volume: 0.16x the 20-day average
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
Three-year record: +36.3% a year | beta to the market 2.70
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
Share count change: 1 week: -6.5% (-1.48B) over 8d | 1 month: -14.0% (-3.47B) over 33d
Shares outstanding: 143.64M | fund size: 21.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [High-Yield Prospects: December 9 Edition](https://etfdb.com/news/2026/12/09/high-yield-prospects-dec-9-edit/)  
  <sub>ETF Database, 14 hours ago</sub>  
  Here is a look at ETFs that currently offer attractive income opportunities. The high-yield candidates included in this list meet three sets of criteria.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.40 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 30.99 (-1.9%), 50d 35.17 (-13.6%), 200d 36.35 (-16.4%); 50d below 200d
Momentum: RSI(14) 40.1 | MACD -0.858 vs signal -1.072 (histogram 0.214)
Returns: 1d -2.5% | 5d -3.1% | 1m -5.5% | 3m -20.4%
52-week range: 28.54 - 43.54 (now 12.4% of the way up)
Volatility: ATR(14) 1.00 (3.3% of price) | annualised 20d 48.7%
Volume: 0.11x the 20-day average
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
Three-year record: +2.6% a year | beta to the market 0.76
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
Weighted price target: +34.4% above the current prices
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.17 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 60.98 (+0.3%), 50d 63.04 (-3.0%), 200d 66.69 (-8.3%); 50d below 200d
Momentum: RSI(14) 46.7 | MACD -0.567 vs signal -0.898 (histogram 0.331)
Returns: 1d -2.7% | 5d -0.1% | 1m -9.8% | 3m -12.7%
52-week range: 56.26 - 81.60 (now 19.4% of the way up)
Volatility: ATR(14) 1.47 (2.4% of price) | annualised 20d 37.9%
Volume: 0.23x the 20-day average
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
Three-year record: +23.0% a year | beta to the market 1.15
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
Weighted price target: +28.3% above the current prices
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
Shares outstanding: 7.90M | fund size: 483.24M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VanEck Gold Miners ETF](https://ca.finance.yahoo.com/quote/GDX/options/?date=1797379200&straddle=false&type=all)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  View the basic GDX option chain and compare options of VanEck Gold Miners ETF on Yahoo Finance.
- [Global X Gold Explorers ETF (GOEX) Stock Price | Quotes & News](https://www.moomoo.com/stock/GOEX-US?chain_id=Name1K9-3FXPhg.1lhkn00&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A107%2C%22f%22%3A%22www.moomoo.com%2Fetfs%2FGDXJ-US%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest Global X Gold Explorers ETF (GOEX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [GDXJ Stock Price, Quote & News](https://www.google.com/goto?url=CAESXgHEIkXXtKITxh89aPUVSwnub_9Uwb_rSNukVvsQJpGbRFN_Hnu_3o9ABaiuugXzc2cuPQSMrpazi4twkocwVoiRXVXDOFUhgu9h5z5mk50eqajmy4wzQ_zV1LNXJNY&gsessionid=goaNX9_I64HEInDtLLcFBluQ-PuKfoCeeAHq_iNnyeR_VUS7PxQvPQ)  
  <sub>Syfe, 18 hours ago</sub>  
  Overview. VanEck Junior Gold Miners ETF (GDXJ) is trading at US$100.11, up 1.82% today as of Dec 9, 15:42 EST. The company has a market capitalisation of US...
- [Which ETFs Best Capture China’s Gold Buying Without Just Chasing Bullion?](https://www.google.com/goto?url=CAESnQEBxCJF1wLRzhqzpyu4XjO6gOAS2Hn0VuVaBIpoAJlrj3fbhVLvq4bKa1YtbQDKrgUBg2eQSXfE7aXoVQBhZYBpz1rbi2HPfZSNL9WmT5mc0SimD9KrS6TCzEb-Hj6rFWsl7YH-hXW60YsDlaj32MRrbe3hJynmoaXw8axTKEJVx0aYAd8tHOuQ0bWzg6IvYptM4vT3DuTKP-2lvhRI&gsessionid=goaNX9_I64HEInDtLLcFBluQ-PuKfoCeeAHq_iNnyeR_VUS7PxQvPQ)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  You shop for metals and mining exposure and a row of tickers looks interchangeable. Pick one without checking what it owns and you can end up with a very...
- [T. Rowe Price Blue Chip Growth ETF (TCHP) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESbwHEIkXXl5JCCHyINAcKMpmHaosRChD-j47dUru87RzsazfP09o0vpxk83KlbH2p_JYxlhOdKT9PEYgLh9spcx22V8sdYCNDsIX3Lu_PLj7MqRi_rQkOn2Wxe6sSY4cvXnTBbsblNiTWboXwarGCFQ&gsessionid=goaNX9_I64HEInDtLLcFBluQ-PuKfoCeeAHq_iNnyeR_VUS7PxQvPQ)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  T. Rowe Price Blue Chip Growth ETF (TCHP) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [iShares MSCI All Country Asia ex Japan ETF (AAXJ) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESbwHEIkXXiB1qwr5JY6S8CqoNNuBHa9Y1gUvcPZv4uQMeWv1wxjZyneXNLO92Isums_AeaUtIrHjJwihM-ijO9o124gyPclSjkS6R7Nx5cvjNS1GR7Rz0e1PW86FYXqJ-Q2a2zRRf61CObwblwsCEJQ&gsessionid=goaNX9_I64HEInDtLLcFBluQ-PuKfoCeeAHq_iNnyeR_VUS7PxQvPQ)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  iShares MSCI All Country Asia ex Japan ETF (AAXJ). 101.83 +1.02 (+1.01%). At close: 4:00:01 p.m. EST. Historical Seasonality. Average monthly price return,...
- [Vanguard S&P 500 UCITS ETF (VUSAD.XC) stock price, news, quote and history](https://www.google.com/goto?url=CAESZwHEIkXXdI5OPCXGCFYIHa2BpZGykZ425vbVzyXG7i4UgI_Zpl7DB4qckcDu9LR16biEc0bgc9DUb_nxeAmDLTm-rdvxbhQJAztT80-Tt4ecE7xjTxBfnH5_pVinhCS1mxq6LI0inyU&gsessionid=goaNX9_I64HEInDtLLcFBluQ-PuKfoCeeAHq_iNnyeR_VUS7PxQvPQ)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  Find the latest Vanguard S&P 500 UCITS ETF (VUSAD.XC) stock quote, history, news and other vital information to help you with your stock trading and...
- [Fortinet, Inc. (FTNT.TO) Options Chain - Yahoo Finance](https://www.google.com/goto?url=CAESbgHEIkXXkdN4w2xVeWu-mEUFHGl8X2vEYv2aR3A2DVYAoBj6-FYcVTEob4Gij0MFddhBcyuOHfTSz7RgN2Y3JbgnXvP4DSnIpGqR8GZX_FvNVNzEGWvCA2bw8f0gooevSDZjEPPF1-mUBKAzUiA4&gsessionid=goaNX9_I64HEInDtLLcFBluQ-PuKfoCeeAHq_iNnyeR_VUS7PxQvPQ)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  View the basic FTNT.TO option chain and compare options of Fortinet, Inc. on Yahoo Finance.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.84 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 78.14 (+3.4%), 50d 82.28 (-1.8%), 200d 87.40 (-7.5%); 50d below 200d
Momentum: RSI(14) 50.6 | MACD -0.054 vs signal -1.055 (histogram 1.000)
Returns: 1d -4.1% | 5d -0.3% | 1m -6.5% | 3m -16.7%
52-week range: 68.40 - 115.84 (now 26.2% of the way up)
Volatility: ATR(14) 3.36 (4.2% of price) | annualised 20d 58.0%
Volume: 0.23x the 20-day average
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
Three-year record: +41.7% a year | beta to the market 0.94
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.66 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.9% above the current prices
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
Share count change: 1 week: -1.3% (-326.29M) over 7d | 1 month: +10.2% (2.26B) over 30d
Shares outstanding: 300.57M | fund size: 24.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares North American Tech-Software ETF (IGV) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/IGV/)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  iShares North American Tech-Software ETF (IGV) · 0.83% · 2.38% · 8.91% · -5.38% · -7.47% · 23.53% · 897.34%. Key events. Baseline. Advanced...
- [Software: Separating The Wheat From The Chaff In 2027](https://seekingalpha.com/article/4976730-software-separating-the-wheat-from-the-chaff-in-2027)  
  <sub>Seeking Alpha, 11 minutes ago</sub>  
  Software stocks split in 2027: cyberattack risks bolster cybersecurity demand, while Adobe ARR growth is expected to slow from 9.5% to 3%.
- [Is Now the Right Time to Invest in Software ETFs Ahead of 2027?](https://www.google.com/goto?url=CAESzwEBxCJF11sOXZBPKMwITF48d88iZCgZpPvufh4F0sbWdVpUdmS5K5xrQaacs1zJ3dyOofb3PDXdfow2YHjD1K8O7JMN4_6W1by9TFBDC3cGwe5vOYdI_Q5HKCVNISlmM0AKPY0jtmpdi0LKLXi8Sl9o2ej8H3Ygekozb8RVaQaNSHKPsH3WMvzgQdZC-dgeMP-P9hYLXv-pKUfNxHmg3op9nzTiTxmIUHA1ppOmVSOJG9QeAWM7FupWNnJtTpT6k246C_t_wdroEBO-WkSW0EI&gsessionid=78PZSNaKH7bTWeyN3UtQ1Iet-LLnE7f1HS2Vw-RL8XtRCSQg7CLMAw)  
  <sub>The Globe and Mail, 24 hours ago</sub>  
  Detailed price information for Palo Alto Networks (PANW-Q) from The Globe and Mail including charting and trades.
- [AI-driven attacks disrupt unemployment systems in at least 17 states, AP reports (AIQ:NASDAQ)](https://www.google.com/goto?url=CAESsAEBxCJF103uP0B64qlmLUbKWClwG6LmQzfXbZAV7pY95h5WH3EtqwezltHuwmNIQF3LG25Og1vpdapoTl3il0xJUx1_XJuVli_kU1OQRX0kRuwW6JZpi2_d8Ja4iZqrZf4GNH-TSRBpUbTG4Ka91uZMNKq1nKD42Byzdq2tVPr3bxa4NR2ehldBI00ZylRbaRKFhVELwa93zeHR_xH_7Oheg_wTezGAwcGtuniHQi8eUg&gsessionid=78PZSNaKH7bTWeyN3UtQ1Iet-LLnE7f1HS2Vw-RL8XtRCSQg7CLMAw)  
  <sub>Seeking Alpha, 8 hours ago</sub>  
  Artificial intelligence attacks hit at least 17 states' unemployment systems over the last six days, causing at least seven to take their portals offline,...
- [ETFs Bought $88.9 Million of Palantir (PLTR) on Tuesday](https://www.google.com/goto?url=CAESlQEBxCJF1_Gn1cOK304epRd4_3dsEWIxmdTv_eAnY2JeqZBU1bFqptaXdTERfVbmNocey30VheySqG-oqPUHvxdqRCvsaoCWIYtiNZXdsaQJjhn5TMnLGmUtvyHY_f3iEwlliFdzTohM-EnvNwMDixUhcci3jkfkBHfRLs9FRGxrkx4ZFl3oSkV2pokqUgcFjn2gHSlI8w&gsessionid=78PZSNaKH7bTWeyN3UtQ1Iet-LLnE7f1HS2Vw-RL8XtRCSQg7CLMAw)  
  <sub>GuruFocus, 4 hours ago</sub>  
  In Tuesday's session, 36 ETFs were buying Palantir (PLTR) shares versus 16 selling, producing a net inflow of $88.9 million. ETF activity reversed the…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 101.58 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 98.58 (+3.0%), 50d 103.67 (-2.0%), 200d 95.57 (+6.3%); 50d above 200d
Momentum: RSI(14) 52.4 | MACD -0.324 vs signal -1.143 (histogram 0.819)
Returns: 1d +0.3% | 5d -0.7% | 1m +1.2% | 3m +0.1%
52-week range: 74.67 - 112.67 (now 70.8% of the way up)
Volatility: ATR(14) 3.06 (3.0% of price) | annualised 20d 35.1%
Volume: 0.04x the 20-day average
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
Three-year record: +9.2% a year | beta to the market 1.15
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 12.50M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [India Gold ETF Flows at 10-Month High as Price Rout Lures Buyers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe7d51ae48db9f5fc96817f2c503&url=https%3a%2f%2fwww.bloomberg.com%2fnews%2farticles%2f2026-12-10%2findia-gold-etf-flows-at-10-month-high-as-price-rout-lures-buyers&c=5408884594547766647&mkt=en-us)  
  <sub>Bloomberg, 15h ago</sub>  
  Indian investors ramped up purchases of gold-backed exchange-traded funds in November to the highest level in 10 months as a drop in global prices lured buyers.
- [Nippon, ICICI account for 71% of India's gold ETF net inflows in November as investors buy the dip](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe7d51ae48db9f5fc96817f2c503&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2finvestment%2fnippon-icici-account-for-71-of-india-s-gold-etf-net-inflows-in-november-as-investors-buy-the-dip%2far-AA2jeiIL&c=16800772116744252581&mkt=en-us)  
  <sub>Business Today on MSN, 24h ago</sub>  
  According to the World Gold Council's (WGC) latest Gold ETF Commentary, Indian gold ETFs attracted $1 billion in November, marking their sixth consecutive month of inflows and the strongest monthly ...
- [Gold ETF: Investments in India in November surge past $1 bn as yellow metal prices decline](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe7d51ae48db9f5fc96817f2c503&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fgold-etf-investments-in-india-in-november-surge-past-1-bn-as-yellow-metal-prices-decline%2far-AA2jfjlz&c=18206664958880990399&mkt=en-us)  
  <sub>News9Live on MSN, 18h ago</sub>  
  Gold ETF Inflows: Gold prices in global markets have fallen more than 30 percent from their all-time highs. This fall in prices has attracted investors who buy at low prices. Expectations of good ...
- [Gold Rate Today In Chennai: December 10, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe7d51ae48db9f5fc96817f2c503&url=https%3a%2f%2fwww.forbes.com%2fadvisor%2fin%2finvesting%2fgold%2fgold-rate-in-india%2fchennai%2f&c=11284902229533352515&mkt=en-us)  
  <sub>Forbes, 13h ago</sub>  
  The price of gold across Indian cities and states differ. Forbes Advisor has put together the gold price of one and 10 grams of 24-Carat and 22-Carat pure gold in Chennai today, as of 9:35 am. Gold Ra ...
- [Gold ETFs In India Attract $1 Billion Inflows In November On Dip Buying, Festive Demand](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe7d51ae48db9f5fc96817f2c503&url=https%3a%2f%2fwww.outlookmoney.com%2finvest%2fgold-etf-india-inflows-november-2026-dip-buying-festive-demand&c=5944733340804483144&mkt=en-us)  
  <sub>Outlook Money, 31h ago</sub>  
  Indian gold ETFs attracted $1 billion in November, their highest monthly inflows since January, as dip buying and festive demand boosted investments.
- [Mutual Fund Industry Hits Historic ₹88.89 Lakh Crore Milestone, Investors Rush Towards Gold & Silver ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe7d51ae48db9f5fc96817f2c503&url=https%3a%2f%2fwww.freepressjournal.in%2fbusiness%2fmutual-fund-industry-hits-historic-8889-lakh-crore-milestone-investors-rush-towards-gold-silver-etfs&c=5384016059640680348&mkt=en-us)  
  <sub>Free Press Journal, 17h ago</sub>  
  India's mutual fund AUM hit a record ₹88.89 lakh crore in November, as gold and silver ETFs attracted ₹18,355 crore despite heavy withdrawals from debt-oriented mutual fund schemes.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.56 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 52.49 (+0.1%), 50d 49.69 (+5.8%), 200d 49.07 (+7.1%); 50d above 200d
Momentum: RSI(14) 57.8 | MACD 0.852 vs signal 1.009 (histogram -0.157)
Returns: 1d -1.0% | 5d +0.1% | 1m +1.6% | 3m +8.2%
52-week range: 45.42 - 54.56 (now 78.1% of the way up)
Volatility: ATR(14) 0.56 (1.1% of price) | annualised 20d 13.9%
Volume: 0.12x the 20-day average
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
Three-year record: +4.3% a year | beta to the market 0.45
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.49 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.1% above the current prices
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
Share count change: 1 week: +29.2% (1.70B) over 7d | 1 month: +25.0% (1.50B) over 30d
Shares outstanding: 142.96M | fund size: 7.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Is State Street SPDR S&P Aerospace & Defense ETF (XAR) a Strong ETF Right Now?](https://finance.yahoo.com/markets/stocks/articles/state-street-spdr-p-aerospace-102003453.html)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Launched on 09/28/2011, the State Street SPDR S&P Aerospace & Defense ETF (XAR) is a smart beta exchange traded fund offering broad exposure to the...
- [RTX Corp (RTX) Stock Forum and Discussion](https://www.moomoo.com/stock/RTX-US/community?chain_id=Name1K9-3FXPhg.1kvfoc0&global_content=%7B%22promote_id%22%3A13764,%22sub_promote_id%22%3A107,%22f%22%3A%22www.moomoo.com%2Fetfs%2FIWR-US%22%7D)  
  <sub>Moomoo, 8 hours ago</sub>  
  Find the latest RTX Corp (RTX)stock discussion in moomoo's forum, a popular stock community. Get stock reviews, comments and analysis from experts and other...
- [Boeing Plans 2,500 Job Cuts Amid 737 MAX Production Struggles: Report](https://www.google.com/goto?url=CAESuAEBxCJF11VqiyNQm292Sup1VVezimNSQH4O5gvejy1ydJLICgI63pCLUDi2cReQvcg92isd-kTJ17XwA6_F1LpBuxWFyNISG7HMpyU8SbMuLTh5b9KJLMXzFzu6PUyB79URExRdxeiokUIuANOd-VkFnLmrrUwGSpNByfOlCK6wgwNVa_ahw8-aSglVgUgpfZ2hdg-tsB8W7C-dkHBGY_QTPJk9h-IZXTz4ZnaZlAOMHLIqFAER_ukG&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Benzinga, 23 hours ago</sub>  
  Boeing reportedly plans to cut approximately 2500 Commercial Airplanes jobs, or 5% of its workforce, through layoffs and attrition.
- [Boeing to Issue Layoff Notices for 2,500 Commercial Airplanes Jobs as 737 MAX Output Lags](https://www.google.com/goto?url=CAESfgHEIkXXV1rshQiZ9GYUdXL2NubqMgv8j5lFI8rIPSVqPtt0OWlrYQeGO0xiwULY4L17R3kBxEqZ8TTkP5ChZc_fHUpI6Sb3-2UrGbRYdaxLS2nPRp2Q17jBYrbzOlJdhKowsAMt0j28G3lRyZtyNICPeDPlyRemZvD2HLcb_Q&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>BigGo Finance, 22 hours ago</sub>  
  Boeing is issuing layoff notices as part of a plan to cut about 5% of its Commercial Airplanes workforce, roughly 2500 jobs, through layoffs and…
- [FT Vest MSFT & Target Income ETF (XVMS) options chain – Yahoo Finance](https://www.google.com/goto?url=CAESawHEIkXXWzspYOxIWJM3TKxcpN9l91tIiKVa9AUo8HvUMVehr43EZLhrkNRFiVYbdnQa6puS--LPZ42X4RDIrgH5XwF2LaqjF_Q5LkqHokHOzldst6fweAQgz3S_hIEVJ0Y9Fl0YZDtmpFka&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Yahoo Finance Singapore, 19 hours ago</sub>  
  View the basic XVMS option chain and compare options of FT Vest MSFT & Target Income ETF on Yahoo Finance.
- [InvescoMI Nikkei 400 ETF R (SC09.DU) Seasonal returns chart - Yahoo Finance](https://www.google.com/goto?url=CAEScgHEIkXXHqwnpZQAY5IQW0qVb1HqNEydEbb_NYeMa7ZTuEmtGyzJ1lptD3ZoXxGdkB9dzT5NWpZhk1cMnkhBzsP_A8vY1TCrSWV6rQ0H-Xs4vp7zEsLb8yc7uqj12KX7RPWAPOKe4HY6cGPGPvXznhD1vw&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Yahoo Finance Singapore, 21 hours ago</sub>  
  InvescoMI Nikkei 400 ETF R (SC09.DU) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [VanEck Circular Economy UCITS ETF A USD Acc (REUS.MI) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXUrMG5YqD7ZDKZN05JWVVc-oew4ODwdTZrlb55hr99iRmq1Pr5TtZvS3Dsl3ofBvKxdCIZV4jIciiDyo2AhYV9CM1liABmwTkddDZUgEzSTr4xPOWDzBwR9alIy-MlhWaO5XzQEo44uUVnKC0VA&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  VanEck Circular Economy UCITS ETF A USD Acc (REUS.MI). 25.84 +0.15 (+0.58%). At close: 5:35:18 pm GMT+1. Historical seasonality.
- [SPDR Series Trust - SPDR Global Dow ETF (4JZH.HM) company profile and facts](https://www.google.com/goto?url=CAESbgHEIkXXNgPwBWk5cDslJ9FnUE-XlOVqkfDEzPCsJUD76kzWYQzpo12FbHkAT1Df_ujglniqTf5_Tln1Bf_PcsWWFLN946kVcE50G8lLPx4mnCzjWPgXii6cJnXaplHl7aLtSRyNT3qPM6dXk9lt&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  See the company profile for SPDR Series Trust - SPDR Global Dow ETF (4JZH.HM), including business summary, industry/sector information, number of employees,...
- [iShares Core MSCI Europe UCITS ETF EUR (Dist) (IMEU.MI) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXnIM0-XlqhW0HrU_O10aYVlE2xTublSeSSwkGoKD5Io4UQeoJTnMnuUsINoD7_dKOlWYiE8gvmbwTj14SXB5F-g0WmAFU-0j3bqEm8cC8eX7CSlpmUOzxMuVcYEBsSPZLZWmvrkDvK_wjy5XQlQ&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  iShares Core MSCI Europe UCITS ETF EUR (Dist) (IMEU.MI) seasonal returns chart provides the mean and median returns by month to inform your investment...
- [WisdomTree India Hedged Equity Fund ETF (INDH) Seasonal returns chart](https://www.google.com/goto?url=CAESbwHEIkXXr1ehrwBPKSfJq6VpRef7buqnhqJbfAz6WHCtVOKMHnQSAM6qS_69VwzcBOX0m10LaT2Tw1078_9X4RGJKjJTQFBai-FJ9-gV3BtS6Eool3iWLR3-sQw1z4s-78uV3v9dsc3G2Wf_dWrWQA&gsessionid=W7ewJ3mhuO36T9lRQ3Wr3lMnxGp948VVHoqW9m3QFfS5dv7RpkPO7w)  
  <sub>Yahoo Finance Australia, 20 hours ago</sub>  
  WisdomTree India Hedged Equity Fund ETF (INDH) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.07 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 70.83 (+3.2%), 50d 70.03 (+4.3%), 200d 75.21 (-2.8%); 50d below 200d
Momentum: RSI(14) 57.1 | MACD 0.849 vs signal 0.497 (histogram 0.352)
Returns: 1d -1.3% | 5d -0.9% | 1m +1.0% | 3m +0.1%
52-week range: 66.17 - 84.41 (now 37.8% of the way up)
Volatility: ATR(14) 1.62 (2.2% of price) | annualised 20d 27.4%
Volume: 0.10x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.70 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.3% above the current prices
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
Share count change: 1 week: -4.9% (-603.07M) over 7d | 1 month: -9.0% (-1.16B) over 30d
Shares outstanding: 161.28M | fund size: 11.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Uber News Could Make Owning It Through ETFs Make Sense](https://simplywall.st/stocks/us/transportation/nyse-uber/uber-technologies/news/why-uber-news-could-make-owning-it-through-etfs-make-sense)  
  <sub>Simply Wall St, 22 hours ago</sub>  
  If you like Uber Technologies for its reach in rides and deliveries but hold it directly, you are tying your results to its own ups and downs.
- [3 ETFs That Give You Uber In Very Different Doses](https://finance.yahoo.com/markets/stocks/articles/3-etfs-uber-very-different-141322447.html)  
  <sub>Yahoo Finance, 40 minutes ago</sub>  
  You can own Uber Technologies directly, or you can hold it inside a fund and spread the company specific swings across other holdings. With a single stock,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.10 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 82.21 (-2.6%), 50d 81.52 (-1.7%), 200d 82.14 (-2.5%); 50d below 200d
Momentum: RSI(14) 41.8 | MACD -0.083 vs signal 0.176 (histogram -0.259)
Returns: 1d -1.4% | 5d -5.1% | 1m -4.4% | 3m -2.5%
52-week range: 72.18 - 90.01 (now 44.4% of the way up)
Volatility: ATR(14) 1.62 (2.0% of price) | annualised 20d 22.1%
Volume: 0.06x the 20-day average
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
Three-year record: +9.7% a year | beta to the market 1.13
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
Weighted price target: +24.6% above the current prices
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
Share count change: 1 week: +1.5% (28.52M) over 8d | 1 month: +1.0% (18.76M) over 33d
Shares outstanding: 24.67M | fund size: 1.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Can SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Recover After Regional Bank Funds Touched Session Lows on a Fed Rate Hike to 4.00% to 4.25%?](https://kalkine.ca/news/financial/can-spdr-sp-regional-banking-etf-nysearcakre-recover-after-regional-bank-funds-touched-session-lows-on-a-fed-rate-hike-to-400-to-425)  
  <sub>kalkine.ca, 2 hours ago</sub>  
  Can SPDR S&P Regional Banking ETF (NYSEARCA:KRE) Recover After Regional Bank Funds Touched Session Lows on a Fed Rate Hike to 4.00% to 4.25%?
- [Are Rising Funding Costs Set to Weigh on SPDR S&P Regional Banking ETF (NYSEARCA:KRE) After the Fed Lifted Rates to 4.00% to 4.25%?](https://kalkine.com.au/news/financial/are-rising-funding-costs-set-to-weigh-on-spdr-sp-regional-banking-etf-nysearcakre-after-the-fed-lifted-rates-to-400-to-425)  
  <sub>Kalkine, 2 hours ago</sub>  
  Are Rising Funding Costs Set to Weigh on SPDR S&P Regional Banking ETF (NYSEARCA:KRE) After the Fed Lifted Rates to 4.00% to 4.25%?
- [Regional Bank Stocks Just Fell 7 Days in a Row Heading Into the Fed Decision](https://www.google.com/goto?url=CAESmwEBxCJF18U26doigcUdaACCKku6dTVx-NDkyXRhc5cwugxJ0ifQiS1s3vmMfGvtaUk-0ohzY2i_y9OFzfyfFhFDhhHcyOs8RrGyAKQsAkLtLgRe3z68YhMLIfBnh_mPLYWWjA5npQSLu9XsPtesI4z6iWgxwOqzcTW8cY9wIu7Vg2k4o1hQ9VpGJNQ6kS9H4brreV3F2OZfSaqqhg&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  KRE slid seven straight sessions, down 7% since November 27, as a flat yield curve and an expected Fed hike squeeze bank margins.
- [Daily ETF Flows: Regional Banking ETF Makes the Cut](https://www.google.com/goto?url=CAESlwEBxCJF1zj64aUCYXXummP0ofRA0KMDR6ERsI_06-50ZiSzQCCMotQKzE5PEYrwg78lTkFzfP1v0XMgoZPkXJvr-ny_6NPqgULz73xzDuM3zVjNYOdbd74Dp9UabNgQtDqDKyC2Dnz_DkIR8-ZgVTZJU-glswfhv-KyOnb-FoBKuWZvgSUjJeeYY1oWi35kAs2bgBEKw3AA&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>ETF.com, 20 hours ago</sub>  
  Here are the daily ETF fund flows for December 8, 2026.
- [Top 5 Fed Week Bank Stories Weighed by Earnings Momentum: Which Is Strongest Among Customers Bancorp (NYSE:CUBI), SPDR S&P Regional Banking ETF (NYSEARCA:KRE), Bank of America (NYSE:BAC), JPMorgan Chase (NYSE:JPM) and Nu Holdi](https://www.google.com/goto?url=CAESvgIBxCJF161njDfg_1hwXx-fSOwUD-FFsM5vnbWDSKK-9lb24pBAKhMgnXn0O5EYyK245F5-ngdKKJPHSOEUE9z8ePsy60fjGjyoKPkgyTfDhDLcXQZyNhRlAHqeYInlqcKwAWSDzw79s5hUHf1ZGNlz3C1ZcCeG_W9daSgGX1A9KxB6qBzcWBLTXafCH1UHEA44RZxvYWFrVaVDCCipYNU_ZGih11_ld7IiCIGJsX6MFYyD6ZeIEXZsXRY_yTWZzbh7mSbAXDpQnaosYOiVd6wUP_EjQw4OWd9mPRAr6PaTpPs3ayL3JIAVquHSDMQe4qIFeB4tvxuBxgEdoqT09gYi4vSFH8aYtkijK8K5dj1wkn6RY8bXlL0V1j1HgZfac7Lr4o3Zznpd7_m_BNBm9OJlxf01L0ASZL9Za0_tes4&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>Kalkine, 2 hours ago</sub>  
  Top 5 Fed Week Bank Stories Weighed by Earnings Momentum: Which Is Strongest Among Customers Bancorp (NYSE:CUBI), SPDR S&P Regional Banking ETF...
- [The Yield Curve Is the Flattest Since 2024. Here’s Why Bank Stocks Should Care](https://www.google.com/goto?url=CAEStAEBxCJF14rai8BLA_cyhb1WjIp-r_dIMV1nBl9uFrGgrqsqQ4M7Ea013s1uc0JwHiwER6IUbkH4saWvw_TeG1B5yZynr1bNiOV-IWre8pbBPPJPDNcXhH6vC1hGnDcSSWw85aKCRaSJt-e9o0jYfl30KwheE3kFO0ehi4sCEqKMY9nSL8CoJPF_dCVerArf87Wa-qxGm00jfC1DQs8Sl6vlTKOWpKkA4vwTf0Qo9Ap3NqDJ7cw&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  The gap between the 10-year and 2-year Treasury yields closed at 0.18 percentage points on December 8, 2026, down from 0.22 points on December 7.
- [Top 5 Rate-Linked Funds Under Strain After the Fed Hike: Which Carries the Heaviest Load, SPDR S&P 500 ETF (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ), SPDR S&P Regional Banking ETF (NYSEARCA:KRE), iShares Russell 2000 ETF (NYS](https://www.google.com/goto?url=CAES4AIBxCJF180PjOR8ikRCOKRpP1vq20ovBJAcQYumgWtshvkOWxHTuI1gKHOaJHDTK1jXRZDdnerBLu13r0cO0FbeFOO0UNZyVF6szxXZkxQiPbqmrT7jkclKAljMVHrfgkb-7U5RSi1oRF2T3vlQD_v4c0s9bqlGPTCSh2-s0gK-nAuMpt7Uk0MC7VtnPUPE5364ojHh8m0vtADjWwjMHQmkI3nDzE-y1E0R_asLbfu4e1Z67mk6QhIEL_DHWUBuIvE6Whg0V26y3UNyU4DsqyE9zKzzL6_0yqBZdIhv4hCCudM7IGuBwt6oX9HlUWjL56H4_7EquqFW1iW4L3DAXmCICx2yCFnPlNixcF5FYGQSLeKqA7pSRQtRZzkVCKuzGsNkYcdqpcwrQZauuGLOi0hVFDN3GUc36BCw0fa-RaQeAELY1KWcfvjXe9pXaek17oXsupfYOw2KT1iEU8sZ5TJu&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>Kalkine, 2 hours ago</sub>  
  Top 5 Rate-Linked Funds Under Strain After the Fed Hike: Which Carries the Heaviest Load, SPDR S&P 500 ETF (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ),...
- [Mulvihill Canadian Bank ETF (TSX:MBNK) Declares Five-Cent Monthly Distribution Payable in January](https://www.google.com/goto?url=CAESvQEBxCJF180LpDq3qsh-JDLFqYrXmbd02tQCjEjwCE_E2tVklICtyRh5w8Og5tfePL_FaNBpOeZr0H3tfCpxKBTSajZrEFjCkLy78vQHe01cubDryKnNce_RfkSSXWm9BPFG2Z7T-yEhTZSruqvaVzju8du6wn8C2l1DaSPWRUj2uNpjCtcM-E4k_nbUrgn0wDE7JfZOtPZLD_c7WLj2HXDUU0nBE_nWHmfIELzimPO9cBAUjvyWLuTrjT6a36g&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>kalkine.ca, 5 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Vanguard Australian Shares Index ETF (ASX:VAS): What Does Its December Asset Valuation Reveal?](https://www.google.com/goto?url=CAESuwEBxCJF10m2dlfQ3LsMADHI2oFYrl1ppPeu2oNdUzheebWej5i1Xt0pTIAisEFOoIGDwlRXbMxoGUXBwSRDG4E3mU5FQwABfk9zTJgnOatPR2UyNv7ERkIfOsgzPJ3FCUlYLeacI3WHhA6O5v_3GVJiMmZSt3mWtzInbbG57wfAcJy2lLED_i3BCJyMz8FBVnhk_wvZlMvhZL_-zJyVDu27TEdYuUaYSh4j1TX2A-sB5og_WmNiK1WQEAUd&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>Kalkine, 9 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [iShares Global 100 ETF (ASX:IOO): What the December Portfolio Valuation Reveals](https://www.google.com/goto?url=CAESrQEBxCJF17hrSlmsd9a0VVB8JASU9d65GPczJu1iiJnGStgqNHn29_7vNZzXxIcv0o9hHbyRGVhle-Ztm8Pm2j7Tfbb2MhesZN_tKnuShBmgPDiDvISeXUr3ULt7X15ASR2XlDLY5B3BQKuD05rh6zexcZPjLPJ4xoMVpAMB59ieA2U8j_H5OBK1_PYhZusSTpBXhmWn-Ee9fLKggwgmpRT4cCEGNKb3p6q94if7KA&gsessionid=ZYsRm6OMkTHuszw53yo5tqTJXpaTFHWYsJUPc6pSy20Jj32CLpyx2Q)  
  <sub>Kalkine, 9 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 64.87 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 68.89 (-5.8%), 50d 70.31 (-7.7%), 200d 70.98 (-8.6%); 50d below 200d
Momentum: RSI(14) 25.1 | MACD -1.642 vs signal -1.167 (histogram -0.475)
Returns: 1d -0.4% | 5d -3.2% | 1m -11.2% | 3m -12.2%
52-week range: 62.62 - 77.93 (now 14.7% of the way up)
Volatility: ATR(14) 1.40 (2.2% of price) | annualised 20d 15.1%
Volume: 0.17x the 20-day average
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
Three-year record: +13.2% a year | beta to the market 0.90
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
Weighted price target: +28.6% above the current prices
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
Share count change: 1 week: +5.2% (197.27M) over 7d | 1 month: +10.3% (370.70M) over 30d
Shares outstanding: 61.19M | fund size: 3.97B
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 35.22 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 35.45 (-0.6%), 50d 35.30 (-0.2%), 200d 37.45 (-5.9%); 50d below 200d
Momentum: RSI(14) 46.1 | MACD 0.019 vs signal 0.010 (histogram 0.009)
Returns: 1d -0.4% | 5d -1.6% | 1m -1.0% | 3m -7.8%
52-week range: 33.69 - 40.63 (now 22.0% of the way up)
Volatility: ATR(14) 0.29 (0.8% of price) | annualised 20d 9.3%
Volume: 0.28x the 20-day average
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
Share count change: 1 week: -0.1% (-414.60K) over 7d | 1 month: -0.7% (-3.97M) over 30d
Shares outstanding: 15.69M | fund size: 552.68M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI China ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe548c3d47f7aa4aa50e181bf3ad&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-china-etf-us46429b6719&c=5185012645493607191&mkt=en-us)  
  <sub>Insider, 26h ago</sub>  
  Live iShares MSCI China ETF price, chart, historical prices and fund holdings from Markets Insider.
- [China's auto downturn persists despite record NEV sales](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe548c3d47f7aa4aa50e181bf3ad&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4681069-chinas-auto-downturn-persists-despite-record-nev-sales&c=6472651241881040100&mkt=en-us)  
  <sub>Seeking Alpha, 15h ago</sub>  
  China's total vehicle sales fell 9.9% Y/Y to 3.09M units in November 2026, extending the decline to a 12th consecutive month and marking the steepest annual drop since February, ...
- [中国ETF-iShares MSCI开盘下跌0.11%，报47.21美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe548c3d47f7aa4aa50e181bf3ad&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-09%2fdoc-inkcqeia9989742.shtml&c=12083856989473452795&mkt=en-us)  
  <sub>新浪网, 24h ago</sub>  
  中国ETF-iShares MSCI（MCHI）周三美股开盘下跌0.11%，报47.21美元。中国ETF-iShares MSCI当前市值约为53.64亿美元。 此前一个交易日，中国ETF-iShares MSCI收盘上涨0.57%，报47.26美元。过去5个交易日，中国ETF ...
- [中国ETF-iShares MSCI收跌0.15%，成交额1.09亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abe548c3d47f7aa4aa50e181bf3ad&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-10%2fdoc-inkcqvew6555945.shtml&c=16447323699234430764&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月10日，中国ETF-iShares MSCI（MCHI）收跌0.15%，报47.19美元，成交额1.09亿美元，市值53.51亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.18 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 47.56 (-0.8%), 50d 49.52 (-4.7%), 200d 53.88 (-12.4%); 50d below 200d
Momentum: RSI(14) 41.0 | MACD -0.761 vs signal -0.859 (histogram 0.098)
Returns: 1d -0.0% | 5d +0.2% | 1m -7.7% | 3m -10.9%
52-week range: 46.02 - 64.26 (now 6.4% of the way up)
Volatility: ATR(14) 0.66 (1.4% of price) | annualised 20d 21.3%
Volume: 0.24x the 20-day average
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
Weighted price target: +64.9% above the current prices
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
Share count change: 1 week: -0.1% (-6.27M) over 7d | 1 month: +8.4% (418.41M) over 30d
Shares outstanding: 114.64M | fund size: 5.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VanEck Semiconductor ETF (SMH) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/SMH/)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  VanEck Semiconductor ETF (SMH) · -4.32% · -6.08% · -26.27% · 19.94% · 18.24% · 178.27% · 793.87%. Key events. Baseline. Advanced chart. Loading chart...
- [3 ETFs That Hold Texas Instruments In Surprisingly Different Ways](https://simplywall.st/stocks/us/semiconductors/nasdaq-txn/texas-instruments/news/3-etfs-that-hold-texas-instruments-in-surprisingly-different)  
  <sub>Simply Wall St, 41 minutes ago</sub>  
  You can own Texas Instruments directly, or let a fund hold it for you alongside other businesses, and each route leaves you carrying something different.
- [Should You Invest in the Invesco Semiconductors ETF (PSI)?](https://www.google.com/goto?url=CAESoQEBxCJF1zNhtocHaVeCjP3WgbJGNi1R9mKX_ivkgbq003kh-DKR6VbihxOKxKFnrm24xvtVoVXUf8CHZQYcHbiw6NCHVXDroVH8h2lfexhd2wRo3UM4zKW1gH5DbQ201ztwi569eb_e21_vabzh3iGlOpHO1-B91Lu2MjmYhzUAfUos9bTivyhbrZY2vvhs9iE6cD6znZvfPhnVpoy_d36oMw&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Looking for broad exposure to the Technology - Semiconductors segment of the equity market? You should consider the Invesco Semiconductors ETF (PSI),...
- [What is inside the ETF that the FBI Director bet big on?](https://www.google.com/goto?url=CAESrwEBxCJF1zSVyBxe_TS_o1iM9GQ3Q-TZEHmPeKYmxra_tqaaG_8JN0GRtodoyLTvgaD76HPwoI9mYq1jf4ki2193nybOSdnW_bJvOSWcPOAT3E-LJSpoTtTxkSgSc-0zr--fptC2DR-_swsbbN3swo4JfQ7n5RersJZGJ24VsleIxh_78Gmk7e-iCCXZrnSXupFz0kf_607MaYE5x6XJD7rJk_fw53MB0h3_cTUqqq2e&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Investing.com UK, 27 minutes ago</sub>  
  Investing.com -- The disclosure shows a $100,001–$250,000 purchase of Direxion Daily Semiconductor Bull 3X (SOXL) on April 9, 2025.
- [DeepSeek Reportedly Targets $250B Valuation For Shanghai IPO — Nearly Triple Its October Valuation](https://www.google.com/goto?url=CAES2AEBxCJF16sx_i8Z4C8j6AUmU8iWOBFmexIGo9E-MUIS2WfOrUECq7xK-pJ74XooqomQ_QsBD1H6B6gv5sfoLZ5DEF_e4v1k3_dHfAfhEYE-Z8cDpriO6yFVKNNKD0zx78ZpFw1CRX1gLkFHQ8lsbf4yUugMbRj-DWhyhCkXv6SFRj72JDHDU6mHJDiXdtKeoNZ11d-o8pDKi_mDcMKwVCTdS15o3lP6M6Y7oNtFbQqUEVB_kHlTFCEcbl0BOX66tkOEBjwiEQUdUUX35wA8gdmwWLQXhsvOmAo&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>TradingView, 3 hours ago</sub>  
  Chinese artificial intelligence startup DeepSeek is reportedly targeting a $250 billion valuation for its planned initial public offering (IPO) in Shanghai,...
- [The Fed Raises Rates: Reconsider The 60/40 Portfolio, But With A Twist (NASDAQ:SPY)](https://www.google.com/goto?url=CAESoQEBxCJF1663WXFvJIjHzS9PlJ5-ffx7U14dzrmDUDW1syNnqghagaeMyEaNdaNURQ2pNNJZ2MG2GXEa1JTyqJjudOXTf-iOUHqSaureZTgwhjbqLruC83wWEwy7CtH_6gaFf5Y76LvAenXKygcWyxrOkgCiW9vNS_aIR4sM840dx5CXtQu-AsvhHgReEmGL81cf22H53L8ayUgL1Fz5z2lodQ&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  60/40 portfolios could benefit from 10-year yields near 5%, while gold, commodities, and managed futures help diversify stock-bond risk.
- [ARK Inv.UCITS-A.Gen.Rev.U.ETF R (AAKG.HM) Seasonal returns chart - Yahoo Finance](https://www.google.com/goto?url=CAEScgHEIkXXhqEd0RJbKn5x31vD7G3LqRHnZ27zmUyNL0wYuALfO8Ydb00iclZ_yOOFXCJKAEovEBlZfUujWJdoOIr8ZRstMtKtIyegS47LjvkdmLNeY5SReM5Y_EYkrRilfQyEMUxcSAeZCxGWj1XnN8uljw&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Yahoo Finance Singapore, 12 hours ago</sub>  
  ARK Inv.UCITS-A.Gen.Rev.U.ETF R (AAKG.HM) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Harvest Star Chip Etf (3559.HK) Company Profile & Facts - Yahoo Finance](https://www.google.com/goto?url=CAESbgHEIkXXarPinHRe8OufGBO6prUHJAfFkTcHyqGz4SrDp4we3qZ1e3OBjOihkiF33aBOsDFM8L1n5H-KSsYoCDZ7w5p2Il2QlmBV8vAPiJWa62f4Vq32TdoYQ14KPl3OxK-9ShxUVi9R0DD9QKtS&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Profile data is currently not available for 3559.HK. Related Tickers. BLOK Amplify Blockchain Technology ETF. 45.44 +4.10%. SOXX iShares Semiconductor ETF.
- [What's Going On With TSMC Stock Thursday? - Taiwan Semiconductor (NYSE:TSM)](https://www.google.com/goto?url=CAESsgEBxCJF189Sk3SJCDAYVwO5z2dBhlHjJohsNV1wNcxscaQ4wF_OITlGMa7GMr-AX7uv8XhbJf3YRocTT3GLcvWfKLQs9gXQ0027B8jrxBH3-tU-dteJY5IffEdZ4BDq9PJxDkHBeiLMAE0JNjoPwp5TvMtdQW9akwkqTCxLQyPu8Bt__Nmls9eIBaONepG-rKRG6BxMlUQLa1VNGCEq5Lv-o_RRrbnjZIUA0Z2M9WMKfj4f&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Benzinga, 5 hours ago</sub>  
  TSMC stock dips premarket as November revenue jumps 63.5% YoY but slips 4.3% from October amid AI spending worries.
- [InvescoMI Nikkei 400 ETF R (SC09.DU) Seasonal returns chart - Yahoo Finance](https://www.google.com/goto?url=CAEScgHEIkXXUYe1H8iBgV87dgUvyHbTKjQhWSU1Y1ATpNp_MDHJAkAHd2rbN7xFJfjKqW8wcsQRzA4p4y1JcofcC3SJ1GX7eAaA5eumP3aZ1SL1sqkv-RO5ddVVkc5UUPJ7oF7NkGcsGFDv44x9OplTQNlW4g&gsessionid=QmxX6QxHxLr6GXScZIHz6Dhfj3ff3SLJvs3i7e0PFfIwQScuKdx_mA)  
  <sub>Yahoo Finance Singapore, 21 hours ago</sub>  
  InvescoMI Nikkei 400 ETF R (SC09.DU) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 436.28 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 448.35 (-2.7%), 50d 510.68 (-14.6%), 200d 527.19 (-17.2%); 50d below 200d
Momentum: RSI(14) 43.2 | MACD -19.696 vs signal -22.095 (histogram 2.399)
Returns: 1d +0.1% | 5d -7.0% | 1m -9.8% | 3m -23.3%
52-week range: 339.24 - 668.91 (now 29.4% of the way up)
Volatility: ATR(14) 24.09 (5.5% of price) | annualised 20d 84.8%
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
Three-year record: +38.2% a year | beta to the market 2.32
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
Direction: money going out (1 month)
Share count change: 1 week: -4.0% (-2.58B) over 8d | 1 month: -4.5% (-2.95B) over 33d
Shares outstanding: 142.15M | fund size: 62.02B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [TUR: The Value Card Looks Bright, But Not Worth The Risks (NASDAQ:TUR)](https://seekingalpha.com/article/4976625-tur-the-value-card-looks-bright-but-not-worth-the-risks)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  The bear case on iShares MSCI Turkey ETF: 6.4x earnings and 0.6x book contrast with 3% Q3 GDP growth, steep inflation and weak manufacturing signals.
- [VanEck Emerging Markets High Yield Bond UCITS ETF A USD (HY3M.DE) Seasonal Returns Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/HY3M.DE/seasonality/)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  VanEck Emerging Markets High Yield Bond UCITS ETF A USD (HY3M.DE) seasonal returns chart provides the mean and median returns by month to inform your...
- [Vanguard USD Corporate Bond UCITS ETF EUR Hedged Accumulation (VDCE.MI)](https://www.google.com/goto?url=CAEScwHEIkXXbhRPi1vN_U9Wfq1D2w05jtRg1KTSSSzjMky714LHVksmdcJ20x1kFpE45U35ErIica3lrFIzhbnZojuv7p-rHGRGkAN75H8AL985D6kpRePO0FPDo5CfSGEhUEmzteHN6copz4lfeeTqAoCcbbA&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo Finance Singapore, 20 hours ago</sub>  
  Vanguard USD Corporate Bond UCITS ETF EUR Hedged Accumulation (VDCE.MI) seasonal returns chart provides the mean and median returns by month to inform your...
- [DWS Euro Bond (DZ7X.F) Seasonal returns chart - Yahoo Finance](https://www.google.com/goto?url=CAEScgHEIkXXlGIaHp8CK55SIq9dJGEDZpz8_SJFVszci-i5csIpbj5hnKVA27p8fwdxDi_8BMMM_OO6crxNTcp0-eLpkmPlPm8NhtTbTiE0Lyn_4eWZxCmwcYN1297ldOpKbpYpVdR9E5fhjH5sE-rPDfewkA&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo Finance Singapore, 19 hours ago</sub>  
  DWS Euro Bond (DZ7X.F) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [iShares US Equity Enhanced Active UCITS ETF USD (Acc) (USEE.L) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXJGQpONkbnF2O-oUiK1PtAuZMbeSNyoY35VX4_YMfnVwB-30PlbQndxzqaH6qrU0QR31mqUp-7hSH2bmOhs7AsQUSkcA_3RV4qm4c889UdMx3zs6_30w0PxMSnw9c74QdnOYW7odlY8GrfYBjgA&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  iShares US Equity Enhanced Active UCITS ETF USD (Acc) (USEE.L). 5.36 +0.02 (+0.40%). At close: 2:49:16 pm GMT. Historical seasonality.
- [InvescoMI Nikkei 400 ETF R (SC09.DU) Seasonal returns chart - Yahoo Finance](https://www.google.com/goto?url=CAEScwHEIkXXx8LzLA0ltaspYsZzhn8gmbYVq3ny0R7_DfmulzuMM3FLD4wmYL_z-LfuDOy_1MJK2NiceHdynTH4IXMcKzpm9m8aLFv0PGN61M5q0QVvvPkZfHBDF_th85_szjDHY50wNPERl27sF7BrLcATqwk&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo Finance Singapore, 21 hours ago</sub>  
  InvescoMI Nikkei 400 ETF R (SC09.DU) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Glbl X-Glbl X URANIUM ETF R (URNU.HM) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAEScwHEIkXXV8KqfRvAWyfL8IX0E0FuTLJhjE2pdaYnr4yxrx-Mvn3YRgmDifFSJ1Au5sHuC_s5jUmJPnYtCSyhBsnY03bxQMcdfrxXRfaUNrNHJNZXbmJ7wPzihH7AgDXrMuQDaQP3QCye0EEIpzkyahFjbTg&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Glbl X-Glbl X URANIUM ETF R (URNU.HM) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Xtr.II-ESG Euroz.Gov.Bd ETF R (XZEB.MU) Seasonal returns chart - Yahoo Finance](https://www.google.com/goto?url=CAEScwHEIkXXtbJb0b6aCSiifW6S-SjSgmj_Gp-dSGamtmYPv2DkmcglrOLuJgq-Red3tWW00uF_BqP0ge_Z1MVR3b1kqNG40wXR4J3xGG4xzVME_arLz44ESNyzwoYk3UqJDPPdGWZ-90vckVYWOTfJN_Du8QQ&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo Finance Singapore, 22 hours ago</sub>  
  Xtr.II-ESG Euroz.Gov.Bd ETF R (XZEB.MU) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Nh-Amundi Hanaro Capex ETF (454320.KS) Seasonal returns chart](https://www.google.com/goto?url=CAESdQHEIkXXaLngKdl9Xz4k8z54peuj1y0kn0bXgy17ozfYReuKYW5nrwK3Mo2sjBvZB9oxF7Jl7e3wQQoZnd2P34JfksDG-nKKJ6AWp9_X5qXU3q7hGpsALSR7I_71d5EVyZOojurdJxT15uvwhLkFeuKjSEczYQ&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo Finance Australia, 21 hours ago</sub>  
  Nh-Amundi Hanaro Capex ETF (454320.KS) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [iShares USD TIPS UCITS ETF (TPSAA.XD)](https://www.google.com/goto?url=CAEScAHEIkXXqAfW_5fCD2B3UY_qm9gGHxueIKjMrLbAu80Si3yIVi6Qa8gsX0yDhwTtMPD4ALztzKA5dYfLw8LTXiwsSbY3Bd6QBUSi_ozzDRnGyWpEB3rY3VWLsEmyFWJid-37OJ9jFFwqkV_hRhks7i0&gsessionid=Lwfj-tcDx2Yk2ogli6V1QQMv9laMR6CXz3_kSm8skyJOj8yVkqYpHw)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  View the basic TPSAA.XD option chain and compare options of iShares USD TIPS UCITS ETF on Yahoo Finance.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.15 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 30.03 (-2.9%), 50d 31.37 (-7.1%), 200d 37.55 (-22.4%); 50d below 200d
Momentum: RSI(14) 39.8 | MACD -0.785 vs signal -0.802 (histogram 0.017)
Returns: 1d +0.2% | 5d -0.5% | 1m -8.2% | 3m -27.9%
52-week range: 28.60 - 43.74 (now 3.6% of the way up)
Volatility: ATR(14) 0.55 (1.9% of price) | annualised 20d 23.9%
Volume: 0.21x the 20-day average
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
Three-year record: -4.4% a year | beta to the market 0.59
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
Weighted price target: +38.6% above the current prices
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
Shares outstanding: 15.65M | fund size: 456.12M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Split $1 Million Across These 3 REIT ETFs and Collect an Average of $2,680 a Month](https://247wallst.com/investing/etf/2026/12/10/split-1-million-across-these-3-reit-etfs-and-collect-an-average-of-2680-a-month/)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  REIT funds finally beat the S&P 500 this year, but a five-year look reveals a gap that should give income seekers pause. Even the paychecks arrive in...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.62 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 95.38 (+0.3%), 50d 93.73 (+2.0%), 200d 95.08 (+0.6%); 50d below 200d
Momentum: RSI(14) 52.3 | MACD 0.458 vs signal 0.467 (histogram -0.009)
Returns: 1d -0.7% | 5d -0.1% | 1m -1.5% | 3m +0.9%
52-week range: 87.00 - 100.95 (now 61.8% of the way up)
Volatility: ATR(14) 1.27 (1.3% of price) | annualised 20d 13.6%
Volume: 0.06x the 20-day average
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
Weighted price target: +14.4% above the current prices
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
Share count change: 1 week: +0.4% (303.20M) over 8d | 1 month: +3.6% (2.45B) over 33d
Shares outstanding: 733.16M | fund size: 70.10B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Options Whale Alert: $406K Bullish Long Call Opened on $XBI](https://www.moomoo.com/news/post/1007165124/options-whale-alert-406k-bullish-long-call-opened-on-xbi)  
  <sub>Moomoo, 16 hours ago</sub>  
  SPDRS&P Biotech ETF(XBI.US)$ closed up 1.87% at $160.52. A trader bought 1289 Jun 17, 2027 $210.00 calls to open a Long Call. The position carries a net...
- [VKTX Stock Rallies On AbbVie Buzz — But 9 Biotech Takeover Bets In 2026 Show Why Investors Should Be Careful](https://finance.yahoo.com/healthcare/articles/vktx-stock-rallies-abbvie-buzz-035558749.html)  
  <sub>Yahoo Finance, 11 hours ago</sub>  
  Biotech deals hit a record $213 billion this year. Seven of nine U.S.-listed biotech targets reviewed by Stocktwits gained after takeover reports, but only...
- [MBX Biosciences Price Forecast — MBX ($73.08) $80 Upside Target on 10.6% Monthly GLP-1 Weight Loss](https://www.google.com/goto?url=CAESxQEBxCJF18KeRcMopQAobx7pXF2bKqF8WBTEnKJuXMhjDFdrli1Y5yH1h0zUlM7MLTf7-CI4FWYdaKgO-lOWH28rPjPayYgaagWWWbLbcZqkRTXfIKiB0ykOTPtfiMFvoZMyv5dfaidNtq1kiDf1ubLlMbVkHEs1lO46dqpPgiWdOvEwEVSdePo_M6ce9QygzWtK_HV4JIiC1vYKJ-T4DCL2H6UCyJWJj9qmO0JNBMUu7Yh4o3eYkeoaekf_lhTOo3cxHr1QVg&gsessionid=XC5JD8Bnd51TcNc9pi4lD--wStQZGYWVm7BfpfDAyndlfF6XI5wxsg)  
  <sub>TradingNEWS, 21 hours ago</sub>  
  Trading News MBX Biosciences holds $73.08 after a 49.2% opening gap as monthly MBX 4291 cut weight 10.6% in 12 weeks; a close above $72.64 opens the $80 up.
- [Nasdaq, Dow, S&P 500 Futures Slip As Fed Delivers Rate Hike, CPI Looms — RIVN, ADBE, NOW, AVGO Stocks In Focus](https://www.google.com/goto?url=CAESwwEBxCJF13G7_1D0jb6-ptcR_5zcLVjXaGwYo3P8XyPJO1PrLEAUK16YTemKmkMkI-EOkj-32kkGxHE3PGdEmUG0IHxDt7l8TbdIQbm0D6yrz6eZKavmjuN6Wb27doQl9jXJSE3nvSyLFQbdEOGJt3LorVg-zH7zaBq14l-_Uw_nERouwsHcPUlHncAIbUtOr3pDualMP-6fYvvFtQX-jDFXDpww7mf8I98SZtdht4QWoXuYO4YiRcoES__BHoNiNgFWKc4&gsessionid=XC5JD8Bnd51TcNc9pi4lD--wStQZGYWVm7BfpfDAyndlfF6XI5wxsg)  
  <sub>Stocktwits, 5 hours ago</sub>  
  The Federal Open Market Committee (FOMC) unanimously voted 12–0 to hike benchmark interest rates by 25 basis points, citing elevated inflation and a strong...
- [Director Thomas Kuendig Buys 25,000 Shares of XBiotech (XBIT)](https://www.google.com/goto?url=CAESnAEBxCJF16iuAtJ_QnKbTBkkJxOobasSZY3lzvMd-wZaaANW1MJtfeqN6v8LpxHOWWLlnLYgvbNqnPxaKxjxejva0scfFtu4hdNFEsRn7k9rvzeYN8fOzcn8do_2ju65L-YhRvjUB11Q7eiuG7JL-UVj3M8eg_uBRBWZriYDMxJMesytOmgzoTx6SqCyBBrJ0hEKmZLKgXCpq6vP8IE&gsessionid=XC5JD8Bnd51TcNc9pi4lD--wStQZGYWVm7BfpfDAyndlfF6XI5wxsg)  
  <sub>GuruFocus, 21 hours ago</sub>  
  In a Form 4 filing with the U.S. Securities and Exchange Commission, XBiotech Inc XBIT director Thomas Kuendig disclosed the purchase of 25,000 shares of...
- [SLS Stock Snaps 2-Day Losing Streak: Short Interest Hit 2026 Low After Sellas’ Leukemia Vaccine Trial Win](https://www.google.com/goto?url=CAESvwEBxCJF1xmQbHlYD0kCBYI9dX3yC21lsNPP_q-GENJZcgm8C6FI5hR0cvVofho0DwyFR9Tyyscxwin0Lbv6633wZYuYxQr9v8S58ygnEUv1K8jyQMtyMULOw3rNMJi2QjLnU_GBb00zU2r56fWN0b5LNAoZPEWhzKZTJrngJaKAG_dS2d6qANncKMAmze-h8RemfGvVqPwSIPNuRECtCZFHrGI-hVVlnPwjCyp5vwS7b9g5llb5SWL5YaSjVNtktg&gsessionid=XC5JD8Bnd51TcNc9pi4lD--wStQZGYWVm7BfpfDAyndlfF6XI5wxsg)  
  <sub>Stocktwits, 4 hours ago</sub>  
  Nearly 19% of Sellas' publicly tradable shares remained sold short at the end of November.
- [Madrigal’s MASH Drug Shows Improvements In Liver Health Across 4 Studies, Days After Company Disclosed $1.1B Rezdiffra Sales](https://www.google.com/goto?url=CAESwgEBxCJF15RcXx5F2IEOJvdpd8YCGqO4Dbix-t2IwZszlfVJQfotV-oYXprSkPobdGfzVdrqouOiB9ElAtymttN62LoHibbggTsqM-E2Ytcjr6WdPI1JQf5k2yw2VMWg3VHCQwNUWPD9lRmcG9dmOqCJJzNXCROl44mnwcZQUQI2V2LSDKV9Byx5g6qefC9Bau3zVpHkNqs50yPKbiQhMXFVXrz1j8aBP391kM6Ia0OxV6b6P7uUKUL4g4wametr3CbGJw&gsessionid=XC5JD8Bnd51TcNc9pi4lD--wStQZGYWVm7BfpfDAyndlfF6XI5wxsg)  
  <sub>Stocktwits, 15 hours ago</sub>  
  Across four studies, 37% to 55% of patients experienced at least a 25% improvement in liver stiffness after about one year of treatment.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.58 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 154.68 (+2.5%), 50d 153.37 (+3.4%), 200d 145.63 (+8.9%); 50d above 200d
Momentum: RSI(14) 53.3 | MACD 2.379 vs signal 1.941 (histogram 0.438)
Returns: 1d -1.2% | 5d -3.7% | 1m +2.3% | 3m +1.5%
52-week range: 118.78 - 169.55 (now 78.4% of the way up)
Volatility: ATR(14) 4.54 (2.9% of price) | annualised 20d 39.8%
Volume: 0.17x the 20-day average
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
Three-year record: +26.0% a year | beta to the market 0.87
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
Weighted price target: -6.7% above the current prices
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
Share count change: 1 week: +1.2% (131.80M) over 7d | 1 month: -3.8% (-436.65M) over 30d
Shares outstanding: 68.94M | fund size: 10.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Jim Cramer Says the Fed’s Rate Hike Is “Not Going to Work”](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abd637977418885fbd43783c2d004&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f09%2fjim-cramer-says-the-feds-rate-hike-is-not-going-to-work%2f&c=1878306751145053625&mkt=en-us)  
  <sub>24/7 Wall St., 30h ago</sub>  
  Wall Street expects the Fed to hike again Wednesday, but Jim Cramer says tariffs and Iran war oil costs sit beyond its reach. Homebuilders already feel the squeeze, and one big name just posted a ...
- [房屋建筑商指数ETF-SPDR收涨2.64%，成交额2.78亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abd637977418885fbd43783c2d004&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-10%2fdoc-inkcqvew6569286.shtml&c=9464323048646427699&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月10日，房屋建筑商指数ETF-SPDR（XHB）收涨2.64%，报103.7美元，成交额2.78亿美元，市值15.3亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 101.57 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 101.48 (+0.1%), 50d 99.75 (+1.8%), 200d 103.33 (-1.7%); 50d below 200d
Momentum: RSI(14) 50.1 | MACD 0.549 vs signal 0.622 (histogram -0.073)
Returns: 1d -2.0% | 5d -1.4% | 1m -1.5% | 3m +3.2%
52-week range: 92.84 - 121.36 (now 30.6% of the way up)
Volatility: ATR(14) 2.55 (2.5% of price) | annualised 20d 27.4%
Volume: 0.07x the 20-day average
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
Three-year record: +5.4% a year | beta to the market 1.24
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
Weighted price target: +3.1% above the current prices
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
Share count change: 1 week: -4.2% (-68.52M) over 7d | 1 month: -4.0% (-64.80M) over 30d
Shares outstanding: 15.31M | fund size: 1.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB/)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  State Street Materials Select Sector SPDR ETF (XLB) · 0.41% · -2.21% · 1.97% · 14.16% · 19.31% · 17.98% · 398.24%. Key Events. Baseline. Advanced Chart.
- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 1 hour ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [(XLB) Trading Performance and Risk Management (XLB:CA)](https://www.google.com/goto?url=CAESoQEBxCJF14hYvrbdhnybVQhJgTSQM4a7aew_mVFbAbJZaXK_zn8UUfh3k08ifo3tC-P8y6iYL8MND8bcWeqm5oBWxks4FE6zdqupPo0nrlc938i-mssts28OD_sfpk2Hnkpla_1BnaydHS_veOHEPOtxZS1LMY1mpXxwGEDhUolOmFrDmTSPw3ePS9ZGmj_mPExx0GgjHsTyq1OUPWUhBF5FlQ&gsessionid=YzoRBoNlG7mChUHg-YboU8V0_ZPutp_IKner1neb7Xx526OrACnKcQ)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Trading Performance Report for iShares Core Canadian Long Term Bond Index ETF (XLB) with Risk Management Strategies.
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXXHnui95QXA3xu6dXXFQsvgtU957LTq-Wk_PPmeCQAym6NjetJe8YpbHoWct2TbKVhLUsA1xl5AuTIRk13KFQws_QXFzES2ZNRjsaqQa1vJh28dP2h8uCNZVxDH2yaQ&gsessionid=YzoRBoNlG7mChUHg-YboU8V0_ZPutp_IKner1neb7Xx526OrACnKcQ)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.92 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 51.20 (-0.5%), 50d 51.17 (-0.5%), 200d 51.14 (-0.4%); 50d above 200d
Momentum: RSI(14) 46.8 | MACD 0.036 vs signal 0.035 (histogram 0.002)
Returns: 1d -1.7% | 5d -2.4% | 1m -3.6% | 3m -0.0%
52-week range: 44.24 - 53.90 (now 69.2% of the way up)
Volatility: ATR(14) 0.99 (1.9% of price) | annualised 20d 24.0%
Volume: 0.17x the 20-day average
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
Three-year record: +9.7% a year | beta to the market 0.72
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.63 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.9% above the current prices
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
Shares outstanding: 71.92M | fund size: 3.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [A 12-Day Winning Streak Has TKO Stock Up 20%](https://www.trefis.com/stock/tko/articles/632684/a-12-day-winning-streak-has-tko-stock-up-20/2026-12-10)  
  <sub>Trefis, 5 hours ago</sub>  
  Shares of TKO have closed higher in each of the last 12 sessions, a cumulative gain of 19.8%. That added about $2.6 billion to the company's market value,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.87 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 107.49 (+4.1%), 50d 107.56 (+4.0%), 200d 111.56 (+0.3%); 50d below 200d
Momentum: RSI(14) 60.9 | MACD 1.274 vs signal 0.606 (histogram 0.668)
Returns: 1d +0.5% | 5d +3.0% | 1m +3.8% | 3m -0.6%
52-week range: 99.90 - 120.08 (now 59.3% of the way up)
Volatility: ATR(14) 2.34 (2.1% of price) | annualised 20d 26.7%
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
Direction: money going out (1 month)
Share count change: 1 week: +4.1% (878.69M) over 7d | 1 month: -1.6% (-377.46M) over 30d
Shares outstanding: 201.29M | fund size: 22.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 1 hour ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [Blast at Russian nuclear research center kills 6, including military scientists (XLE:NYSEARCA)](https://seekingalpha.com/news/4681172-blast-at-russian-nuclear-research-center-kills-6-including-military-scientists)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Reuters reports six employees died in a Dec. 3 blast at Russia's Sarov nuclear center, including two military-project scientists, above officials' toll of.
- [Oil ETF Split: Investors Pull $270M From USO While XLE Draws Fresh Cash Despite Price Slump](https://www.google.com/goto?url=CAESfwHEIkXXllpPG33g48Ff-zhkxD3XssGYyankUN5mvDkqGCGkjRYIhj3dZQlwAS_Px93Xg00Df_zhJ6EJ0Gb2XygotQW0Of05MCdZplYcHeUPB1GgbJLXK8kubN-K0xY0jv84D_lU_Tsb-_FGQKX9-palnkcrX9rc5vMIQ1-UJG0&gsessionid=nv229iXm87bMR24KLI5LUeBLjZwqJ74j_Zz9rgAnWvrQLdmvC2YdMg)  
  <sub>BigGo Finance, 24 hours ago</sub>  
  Brent and WTI extended losses to a third session despite tanker attacks near the UAE and Strait of Hormuz shipping risks, with Brent settling at…
- [Energy ETFs to Watch as Qatar Loses $20B in Hormuz War](https://www.google.com/goto?url=CAESmgEBxCJF18TFVjaiRjhut-9qaPWK19HG4vxAwyqdVJkBCDTYwZktrmmozPqNZYGaLjg6lVd3ZlrL7dpBxKbF-YHOB3FmxQenyP0Jgb_3K3HUxB7CiElQGiCgtY69OWDK8Aqp3LZx9AKVEBuv0ABZQ7gG5uT1uBOqRGPaUp0-8ibHUTwuDfKI4C5Q6yGYqyonT5PmwFRA6Iptd8oj&gsessionid=nv229iXm87bMR24KLI5LUeBLjZwqJ74j_Zz9rgAnWvrQLdmvC2YdMg)  
  <sub>Zacks Investment Research, 24 hours ago</sub>  
  Qatar's $20 billion energy loss could reshape US energy investment flows, putting ExxonMobil and Qatar-linked energy ETFs in focus.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.51 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 62.35 (+0.2%), 50d 64.46 (-3.0%), 200d 60.24 (+3.8%); 50d above 200d
Momentum: RSI(14) 46.9 | MACD -0.418 vs signal -0.637 (histogram 0.219)
Returns: 1d -0.5% | 5d -0.5% | 1m +0.5% | 3m -4.0%
52-week range: 43.81 - 70.02 (now 71.3% of the way up)
Volatility: ATR(14) 1.22 (1.9% of price) | annualised 20d 19.6%
Volume: 0.12x the 20-day average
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
Three-year record: +18.8% a year | beta to the market -0.04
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
Weighted price target: +14.5% above the current prices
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
Shares outstanding: 186.42M | fund size: 11.65B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Financials: Easing Financial Conditions In 2027 Would Not Translate Into High Returns](https://seekingalpha.com/article/4976393-financials-easing-financial-conditions-in-2027-would-not-translate-into-high-returns?source=feed_tag_etf_analysis)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  This bear case on financial stocks shows that after a disappointing year, banks historically lag at inflection points, even as conditions may ease in 2027.
- [Daily ETF Flows: Regional Banking ETF Makes the Cut](https://finance.yahoo.com/markets/options/articles/daily-etf-flows-regional-banking-234240830.html)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  Top 10 Creations (All ETFs). Ticker. Name. Net Flows ($, mm). AUM ($, mm). AUM % Change. DFAC · U.S. Core Equity 2 Portfolio: ETF Class Shares. 7,248.88.
- [Webcast: Accessing Rare Earths: The Critical Materials Shaping the Next Era of Global Growth | ETF Trends](https://www.google.com/goto?url=CAES5gEBxCJF1135e8ePVnQANp9YdJaqQCsVEfe4E2cHlRxH3eM0r7HmIOvcaFlWZDoj8HwNBtnJgu8-kyk88MTAjwLoQeKxbMf9-qDAB62hxLeXJIfnoCHgFVHqoSQZ1YWsgk1idcYxclc0uOQpS2Zw0wng4sjhE8m1FsRGwKh_0n7tj3lEyT1DXrywS5U5Q9CnYXXuslDBTvjIAhnxObTUK-OiUQzzIFrVrVC-eKb-8Mlc23WAeGui1Om9LgsI0Z-9NDBBJVA7DfxXb-8sHXNL6T2X43LfPAFreFtAZfXaVzoE1d4Mo38iXA&gsessionid=oCq0G2AXt-bjXxq-A0E8rllsDYXMtj2bz6iFnym22UpEEC83118G_A)  
  <sub>Advisor Perspectives, 17 hours ago</sub>  
  Rare earth elements are essential to the technologies powering modern economies, but the global supply chains supporting them are anything but simple.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.91 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 56.64 (-1.3%), 50d 56.20 (-0.5%), 200d 54.28 (+3.0%); 50d above 200d
Momentum: RSI(14) 44.5 | MACD -0.114 vs signal -0.010 (histogram -0.104)
Returns: 1d -0.5% | 5d -1.2% | 1m -4.1% | 3m -2.3%
52-week range: 47.81 - 59.20 (now 71.1% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 16.3%
Volume: 0.16x the 20-day average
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
Three-year record: +17.8% a year | beta to the market 0.57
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
Weighted price target: +9.8% above the current prices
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
Shares outstanding: 883.44M | fund size: 49.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://au.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  State Street Industrial Select Sector SPDR ETF (XLI) · -1.35% · -0.18% · -4.00% · 8.68% · 10.00% · 60.67% · 626.54%. Key events. Baseline.
- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 1 hour ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [2027 Market Outlook: What Happens To The S&P 500 After The Market Shift Nobody Is Talking About](https://www.google.com/goto?url=CAESuQEBxCJF1ynF2zb-wTFhE5Tup8K-txl0aE2dOK94iW7OvwLFAWkxxwtJpKoMugLNswlVzn-gFd2qN0RPt_DjCXJV31dJ1BS83W1anQ-0x9f0sDoUn6R35sWsi2msOZpHIT7dUin9NdU0mXg6NwUc1u51QVCptOnEC5Ladnd4N6ZrmYlUARcHejfLZ9xAhLIHBDVCyaT3tozgpZ1wi8mLvVLX3dOZtQ6cZemfKiKXXt2_ofXTJdG7NuFm5w&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  S&P 500 outlook weighs AI spending and data center restrictions against sector rotation, with the Magnificent Seven at 29.71% of the index.
- [Cyclicals Lead Sectors Wednesday As Defensives Trail](https://www.google.com/goto?url=CAESqQEBxCJF1-bGDGrra4dqa3Dqr1xjEYCMSghMT3XL9DhksmgCslpEDLNeaD7fvOiCqSCb3RQ_kcPLuMpDXvQmt7MTl6MvypPw0VkwJV7jt3Xslicm4h9g7XG9RjN5KvMN5opqbZtgeXY3v21Wd_nnKw3LEBV5fcX9-okJc4_lCPejB-q-jy8LInhz2em6cLfcPiM2Gv1NmoJyoEsnJ61nlQHo-wSdmtcU_aQi&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Benzinga, 23 hours ago</sub>  
  Six sectors are higher and five are lower in Wednesday's regular session, with cyclical sectors holding two of the top three positions.
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXfuNIPCJMWrH042ecsMv-wtbP5bJecNJZhiDlkAPxt89h1ET3DTX1Qi7brkpZsVzFJH1UUnV7fYveLRRaiKbbiZ4_pve6R5KemEP4gWlnDZpgqafA4R87JW0-N34wgA&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [GE Vernova Inks Gas Turbine Deals in Japan and Canada, Expands Global Power Footprint](https://www.google.com/goto?url=CAESzQEBxCJF11oUCJNQWgxUxkthDHX8VBB-7KuveMF4f28IZ8gwhEPWz4pAOhYxo7xezyrIJfYpU_DhkfaI-djI5RUdCOzpG2hi1ObBv-dCUJm_zityiyguR8wbk0DFztwTOOzl2Riyl-BkQRHpiicpkU-8UQZq0j1YZ1lPafFouzmrkEdwh04AmRnl-OlyhaYCDkkNjQGhiV0R9dRLyTYNz7anzOmSPTtzKrYfUhfOzDEQ-59mZhaYEJvbNoOOJdI3iKE58jnb_hZ6bDvnEWp0&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Benzinga, 23 hours ago</sub>  
  GE Vernova stock faces analyst downgrades despite new turbine deals in Japan and Canada and a $250 billion backlog target.
- [iShares North American Tech-Software ETF (IGV) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXoeFrtmX4lVMsZ16eKOgE-qWZddWR6X3lrDjovFyPDFkFIDC82xMJ58tBRRcP_tUAFgObumNcgqoCiFopAPCh6jWo0EtwyMpClNzjn7e-Fj3A6B9fbEkDJBi_6mQbIA&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest iShares North American Tech-Software ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [Webcast: Accessing Rare Earths: The Critical Materials Shaping the Next Era of Global Growth | ETF Trends](https://www.google.com/goto?url=CAES5wEBxCJF14IY1I7MlXiuaT4_8dCFdKYlUjiEruoDJVocZpOSCX0GQgGqead9OE6bVnKVc4NRkNjliX3ALJqrtL4oEtrYDEt8kloJTdPBjM0YClMT-jtsxSYLEg_GeO6uXmspZ5CuXTBp4NHxkkha4-8rPKxQNvqW3VApbltSKTNXvdpZjuQ_1144maQ1Dj7uKXEtZrkawYiRK50ouB5X3MhMpCyP0U_yx_FRr4T7EzgH0QkztfFHRHUW4YTaEJ6l2N6091DM2aZaVmDvovVhWX0HNqynWSiVyRJmp7m3lWnV5VhelrOat0c&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Advisor Perspectives, 17 hours ago</sub>  
  Rare earth elements are essential to the technologies powering modern economies, but the global supply chains supporting them are anything but simple.
- [Software: Separating The Wheat From The Chaff In 2027](https://www.google.com/goto?url=CAESmQEBxCJF179lamc_zTzhn9AdL61g1lvEgFtRtcxXN48FKO9p4o9hur2cMn8ph5kGMf01p9XRToPEqCJXNrElOgv8wDi3q1mjvMquv-M_cxndH6wFA0lmAz5lA2zNK_OeRqC8vn9L4e2mxBpyarLUQisb9INBOB7eGO5DbhjQyO7QU3X84uObvxcjzeLMs4UyS20QFEaayD5fG4o&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Seeking Alpha, 11 minutes ago</sub>  
  Software stocks split in 2027: cyberattack risks bolster cybersecurity demand, while Adobe ARR growth is expected to slow from 9.5% to 3%.
- [BMO: SEC Form FWP filed by Bank Of Montreal](https://www.google.com/goto?url=CAESjQEBxCJF1y4xPj1FBS7KxGzRMKDcMxqa6-qf_QMGvb0qB4ui7NpCt-gZAaiARYYn7yEWqu_wZwUdgKy5nABA0EjTZNOvv4jLTBGzvyTtJ1WsXlHEXSc13_pSuf9otpGpPOpTyjNqvDA1T8lDXN68gxY8DKPrqjS7dvIunYlb87DnJBMH5jy_JaIksG-zkig&gsessionid=ytK45uA6_4NvgoB86XLR9WTb2dIdo4Ii2nNazULCl17hcMb7oZnoWA)  
  <sub>Quantisnow, 16 hours ago</sub>  
  BMO issues $1,000 principal autocallable buffer notes due June 16, 2028, tied to three State Street sector ETFs, with a 15% buffer.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 166.05 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 166.14 (-0.0%), 50d 167.35 (-0.8%), 200d 172.81 (-3.9%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD 0.258 vs signal -0.007 (histogram 0.265)
Returns: 1d -1.5% | 5d -3.6% | 1m -1.6% | 3m -3.7%
52-week range: 153.53 - 186.51 (now 38.0% of the way up)
Volatility: ATR(14) 3.24 (2.0% of price) | annualised 20d 26.0%
Volume: 0.21x the 20-day average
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
Three-year record: +16.9% a year | beta to the market 0.97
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
Weighted price target: +26.0% above the current prices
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
Shares outstanding: 136.63M | fund size: 22.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 1 hour ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [2027 Market Outlook: What Happens To The S&P 500 After The Market Shift Nobody Is Talking About](https://seekingalpha.com/article/4976421-2027-market-outlook-what-happens-to-sp500-after-market-shift-nobody-is-talking-about)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  S&P 500 outlook weighs AI spending and data center restrictions against sector rotation, with the Magnificent Seven at 29.71% of the index.
- [High-Yield Prospects: December 9 Edition](https://www.google.com/goto?url=CAESfgHEIkXXWdGIxmkn3ZGSAABlmYjHHmHQYOFHDUdG1FRTXmwBD_RlQRJVNwcaS8GpI0Ctq01hOxrhU9cqxzO6obS5Ja4LNvK7IwndgEGKECIKPe3xgBTQDaeArO23OG2_Dn-5vae13a6wbUSreR3BDYMKu5KmMe9kNqQ4LikPkQ&gsessionid=4pQDo_IPWYHyZ67kusc_BY312jViZlfiDptAe4IjzTiFzxpIiE2w5Q)  
  <sub>ETF Database, 14 hours ago</sub>  
  Here is a look at ETFs that currently offer attractive income opportunities. The high-yield candidates included in this list meet three sets of criteria.
- [Why Is Nebius Stock Surging Wednesday?](https://www.google.com/goto?url=CAESoAEBxCJF19mITFm3nZIbtPdkjzpdK5tcJghATRps7XjF2Ov_2RzBqlRf6cwArPX3lg432HGzBpinNG-3f3oPFBqynncJN0VAPv2_C8UmVmdjQ_6M0Vr5l_sBYAyVfP7tzWzDXjps8KP4pvoSDOKqSXfi4raS65JO-CCIoUoB8pP8FZFGfQX2USZxwMnKCBVzJo0Xm17otVDEHTHwScAHkZi2&gsessionid=4pQDo_IPWYHyZ67kusc_BY312jViZlfiDptAe4IjzTiFzxpIiE2w5Q)  
  <sub>Benzinga, 22 hours ago</sub>  
  Nebius stock rose nearly 5% as Canaccord initiated coverage with a Buy rating and $190 target after Monday's 17% AI sell-off.
- [Software: Separating The Wheat From The Chaff In 2027](https://www.google.com/goto?url=CAESmQEBxCJF1-xNU6NR9iPIr2_zJwfKJqsM_ekABPtY_yjkhG3JKSMTcEBXlF31eNTuJFZeoTMNYZSzbzEGLWjxLxTKVw6l7-BUvWfiAmPYenSKcznXdW9DIQbSws9XjvzmsvuXhs4PG3cPm3rlN1gGthXPbKfnL18pKiuqqmqwVsThR-iwHVspZQWt16h2vrZmLCKcEEHroUuvQcc&gsessionid=4pQDo_IPWYHyZ67kusc_BY312jViZlfiDptAe4IjzTiFzxpIiE2w5Q)  
  <sub>Seeking Alpha, 10 minutes ago</sub>  
  Software stocks split in 2027: cyberattack risks bolster cybersecurity demand, while Adobe ARR growth is expected to slow from 9.5% to 3%.
- [Biggest tail risk for the economy in 2027? ‘A tech accident,’ says Allianz’s Mohamed El-Erian](https://www.google.com/goto?url=CAESuwEBxCJF11IxCrDwwpqofkK3FCHgbghGV894jsbh9dkQI4BKPacnE7FdoSfhlgoWS6amf9ZfF_LK_H8ro-og7GWzWctpygQ8GG8TxNhPI5Ph0DdpY1NItAGRxyihUBZx9B8ybcJt5uvxVDbc6tCibZlfre92lAmni9ntW-t93Rt5BNqFSBX3R43B24MqpJfYyEqw6JfT1WM9SUf8Hb-TroecwUjSbD_5SWQPvwDFqRyf4dE1QsAAOslF7WoB&gsessionid=4pQDo_IPWYHyZ67kusc_BY312jViZlfiDptAe4IjzTiFzxpIiE2w5Q)  
  <sub>Seeking Alpha, 28 minutes ago</sub>  
  Mohamed El-Erian says a tech accident involving cyberattacks, AI failures or tighter financing is a 2027 tail risk markets are not pricing in.
- [Healthcare ETFs Outperform the S&P 500 as Tech Stocks Slide](https://www.google.com/goto?url=CAESgwEBxCJF11ViUY35TnkmlFiRG0eX8pOmRfBmML2yJCqRFo6D3JpFK1mDVhSVEo46wRYjFH6K69-BxiFqgZMat47KmSJ-L5Sy_R0QFluAeYil7rub8tV0xIWpvlnVp9yWzintQWF_c0rXn_rVmQ5rUelIKSNSjpg5N9SM8gY1HDNKFWHC6A&gsessionid=4pQDo_IPWYHyZ67kusc_BY312jViZlfiDptAe4IjzTiFzxpIiE2w5Q)  
  <sub>www.suaralandak.co.id, 18 hours ago</sub>  
  Healthcare ETFs gained up to 32% in 2026, outperforming the S&P 500 as technology and AI stocks faced renewed volatility.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 161.68 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 161.98 (-0.2%), 50d 176.46 (-8.4%), 200d 172.61 (-6.3%); 50d above 200d
Momentum: RSI(14) 45.4 | MACD -3.921 vs signal -4.836 (histogram 0.915)
Returns: 1d +0.5% | 5d -3.2% | 1m -4.3% | 3m -13.8%
52-week range: 127.50 - 202.00 (now 45.9% of the way up)
Volatility: ATR(14) 5.53 (3.4% of price) | annualised 20d 51.8%
Volume: 0.13x the 20-day average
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
Three-year record: +20.3% a year | beta to the market 1.64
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
Weighted price target: +36.7% above the current prices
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
Share count change: 1 week: -5.8% (-6.89B) over 8d | 1 month: -5.7% (-6.69B) over 33d
Shares outstanding: 689.81M | fund size: 111.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Sector ETF Flows Whipsaw During Volatile November](https://etfdb.com/sector-investing-content-hub/sector-etf-flows-whipsaw-during-volatile-november/)  
  <sub>ETF Database, 1 hour ago</sub>  
  Sector ETF flows swung in a volatile November, as tech and staples gained while energy and industrials saw outflows.
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://au.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...
- [Encryption Fears Treat Crypto and Bank Stocks Very Differently](https://www.google.com/goto?url=CAESpQEBxCJF15XAmzOCcwttZJazG5yTwvzAC-ehu3P60WqjaWKFJKd5TBl8O2L_VleHh2eNHLfTaft1c_Htj5KGbfzqKxrD3HOMBXX3YZ3lk4rAGeRo4kYNDZk3slbxdOVMNOCzMmHPe2rjOuACBEufyBQQOcHe-M9HzWIEdOlH-1yVo2TrhW-ILajXmwtOzx49YrKP0qRc17m2IssLgDtmRjfhNgXqAek&gsessionid=Ky7SONtVqAjVdZAR_ovS7kT-WWKtQcsdXRdN2QQyCqMSvQByg7-kNw)  
  <sub>Investing.com UK, 24 hours ago</sub>  
  Market Analysis by Lance Roberts covering: State Street® Consumer Staples Select Sector SPDR® ETF, State Street® Health Care Select Sector SPDR® ETF,...
- [Webcast: Accessing Rare Earths: The Critical Materials Shaping the Next Era of Global Growth | ETF Trends](https://www.google.com/goto?url=CAES5gEBxCJF1y4uMI_3DMVbNP6DmjAEZ3gLuLwx-mfigz0FoAIPfGjiPiSItOnU8Ri6eQ5AQQl30kgx0Vn6I-zbgtqsPJmLuiunkaTqhpROXkfYQdxCHeUHndXwJhYPol3rwab1HT8E_nckJWeT-MgoPdEvJ9KwNMQDJ6S53Iw9IMOg-ehHx3eZ04WaeJ-BByrEHRja_hh_oFsDAz4D0aEGs0w35GJabgzZ4Z9wd-4PMlBzagUD8fHFzF3dEAoc_huvxc4w8Yt4E02KEyn2N6451dORN60OuyqSaXUEgYc5B4rs4JYAKcoV0g&gsessionid=Ky7SONtVqAjVdZAR_ovS7kT-WWKtQcsdXRdN2QQyCqMSvQByg7-kNw)  
  <sub>Advisor Perspectives, 17 hours ago</sub>  
  Rare earth elements are essential to the technologies powering modern economies, but the global supply chains supporting them are anything but simple.
- [Sector Update: Consumer Stocks Decline Late Afternoon](https://www.google.com/goto?url=CAESmwEBxCJF1-UFvjLGWK43uNiXcBrsmhZFDFtAlRIfFEtWmhVS-UAmtd1DG_2223GTsoNiiG20Vhhsd2uzRQ-t9z6aURk7We0UQXVUANd7swM-WUjnqOB0EOlFHQ_CzvmQ87Yg9B5mJtzG2E9LYbHVYJLtrKsMVPvtytc66I_Nta4rJFkh6D28WcoY1fwILVNc14XCI7Mzxm5_Q4iOFQ&gsessionid=Ky7SONtVqAjVdZAR_ovS7kT-WWKtQcsdXRdN2QQyCqMSvQByg7-kNw)  
  <sub>Moomoo, 17 hours ago</sub>  
  Consumerstocks fell late Wednesday afternoon with the State Street Consumer Staples Select Sector SPDR ETF (XLP) dropping 0.7% and the State Street Consumer...
- [XLP Dec 2026 98.000 call (XLP261211C00098000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXSHLhGx2SFnCeGkKKHYDYhKBAIatgAQqC1SemasLogkwQZmlTUOyWoEfrtEFmwKwgGfHFWys4u066LPrESWiEumXRKIA-Gd09_DmuTmK2l0c7ndkjaud6wiYtH3Wjo7XtsPVXe4bQbNT51Uzy&gsessionid=Ky7SONtVqAjVdZAR_ovS7kT-WWKtQcsdXRdN2QQyCqMSvQByg7-kNw)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  Find the latest XLP Dec 2026 98.000 call (XLP261211C00098000) stock quote, history, news and other vital information to help you with your stock trading and...
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXRxgmDyxqiWJ9sA_MWln3aGkz0nn6mq5bn6MTkbsneNhicmynX_RPtexoTxRc0r2bJMf2Q2xBvaAcjIBlZYroqS-1u-0clrDD-GrLjOp2WdaYkh8qWAiObY34J_U9&gsessionid=Ky7SONtVqAjVdZAR_ovS7kT-WWKtQcsdXRdN2QQyCqMSvQByg7-kNw)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Healthcare ETFs Outperform the S&P 500 as Tech Stocks Slide](https://www.google.com/goto?url=CAESggEBxCJF1-Zf6aDJ0h9VXqm7nW831N0wP2-qG4P5oQjfEoTSnTu0XhloQNHMcD9fJwsT4dtzWfEzdQBzbCYOKDjXQRlq7kKB2lDuYOtzBMFJdgDz6FpA0MENQe04SzPGCX1G4T6me8XqqXP6cwiUnIiL6HYIKJVLWTtGsuyaSPSZ850C&gsessionid=Ky7SONtVqAjVdZAR_ovS7kT-WWKtQcsdXRdN2QQyCqMSvQByg7-kNw)  
  <sub>www.suaralandak.co.id, 18 hours ago</sub>  
  Healthcare ETFs gained up to 32% in 2026, outperforming the S&P 500 as technology and AI stocks faced renewed volatility.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.28 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 91.50 (-1.3%), 50d 88.75 (+1.7%), 200d 85.24 (+5.9%); 50d above 200d
Momentum: RSI(14) 47.6 | MACD 0.635 vs signal 0.910 (histogram -0.274)
Returns: 1d -1.2% | 5d -1.5% | 1m -0.8% | 3m +8.3%
52-week range: 76.62 - 92.68 (now 85.1% of the way up)
Volatility: ATR(14) 1.40 (1.5% of price) | annualised 20d 15.2%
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
Three-year record: +12.5% a year | beta to the market 0.35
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
Weighted price target: +6.6% above the current prices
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

- [2027 Market Outlook: What Happens To The S&P 500 After The Market Shift Nobody Is Talking About](https://seekingalpha.com/article/4976421-2027-market-outlook-what-happens-to-sp500-after-market-shift-nobody-is-talking-about)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  S&P 500 outlook weighs AI spending and data center restrictions against sector rotation, with the Magnificent Seven at 29.71% of the index.
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB/)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Webcast: Accessing Rare Earths: The Critical Materials Shaping the Next Era of Global Growth | ETF Trends](https://www.google.com/goto?url=CAES5gEBxCJF1yYkg1M0o-eRCGnTSx0riPna0jECqJAkqP-dBU7bJWKQfVxlOwlNQBgXrQorlDKoBqg6G1fz8HvL1HVCc2DNZjNwWjYJKSWm6lD3bBEJLySejfx7yfBPVPii8qHm1UOiJvnZFNiYxB6RGtt9rfJi_-KV7flOpsH8lwSNfXZJEoWDN25iUjTtWjYFKGJp62ZS5bRhCYsxmaGObFJVpg2WDZoyIg3qHew2PJemymHtFAnrRZQDcsnaoF_Ba3iRPPYMkP-zrs30JJjKYR4Rlex7C-yVVm4W_YsGISd_sKtNTQJcUA&gsessionid=2wjdVcWZaLGPt_QPVU811ulbDH4Pou6tml3wZUIEbQFJcryaR2Z3Ww)  
  <sub>Advisor Perspectives, 17 hours ago</sub>  
  Rare earth elements are essential to the technologies powering modern economies, but the global supply chains supporting them are anything but simple.
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXdU760osWtbbYzQY1akh6dpYwKjCVtkWkZyrI5sbIYQEZrSghon0pR3m1DIEM15hQTSf09GKbJyeOodZj26g_4wmXN8ucjcKfZViYgWNpX63b6LpjP-RPw0_PDQ-h&gsessionid=2wjdVcWZaLGPt_QPVU811ulbDH4Pou6tml3wZUIEbQFJcryaR2Z3Ww)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...
- [ETFs Are Net Sellers of NextEra Energy (NEE) on Dec. 8](https://www.google.com/goto?url=CAESlQEBxCJF1-pPKjfn6dDpYMoAf1pDBQuTyXrIblPNKwSZfXVfapGYvYrIQfr-xz6mEFRLGSNtfwVhfPKVYlm6SQWkDKT1hfMVK4WHRPqZGMYwCsJg7lRZESzLO7_kIURy0XPC5mGncJohSyxv25v-MCj-YRYOW7sTKzgkbOW393XKV6AjVkgN2yEmYH8tJsxFxQRXz30pYA&gsessionid=2wjdVcWZaLGPt_QPVU811ulbDH4Pou6tml3wZUIEbQFJcryaR2Z3Ww)  
  <sub>GuruFocus, 3 hours ago</sub>  
  In Tuesday's session, 30 ETFs were buying NextEra Energy (NEE) versus 15 selling, yet the net dollar value came out negative at $37.6 million, meaning…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.38 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 43.73 (-0.8%), 50d 42.83 (+1.3%), 200d 44.22 (-1.9%); 50d below 200d
Momentum: RSI(14) 47.8 | MACD 0.245 vs signal 0.330 (histogram -0.084)
Returns: 1d -0.8% | 5d -2.8% | 1m -0.8% | 3m +2.3%
52-week range: 39.25 - 47.73 (now 48.8% of the way up)
Volatility: ATR(14) 0.57 (1.3% of price) | annualised 20d 12.8%
Volume: 0.11x the 20-day average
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
Weighted price target: +13.7% above the current prices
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
Shares outstanding: 163.27M | fund size: 7.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Encryption Fears Treat Crypto and Bank Stocks Very Differently](https://uk.investing.com/analysis/encryption-fears-treat-crypto-and-bank-stocks-very-differently-200630038)  
  <sub>Investing.com UK, 24 hours ago</sub>  
  Market Analysis by Lance Roberts covering: State Street® Consumer Staples Select Sector SPDR® ETF, State Street® Health Care Select Sector SPDR® ETF,...
- [Healthcare ETFs Outperform the S&P 500 as Tech Stocks Slide](https://www.suaralandak.co.id/en/healthcare-etfs-outperform-market-2026)  
  <sub>www.suaralandak.co.id, 18 hours ago</sub>  
  Healthcare ETFs gained up to 32% in 2026, outperforming the S&P 500 as technology and AI stocks faced renewed volatility.
- [Big Pharma Wrote to the US Treasury About China Biotech Curbs. Here is What They are Worried About.](https://www.google.com/goto?url=CAESqAEBxCJF19jR5fLyq4w5QN7hh6kGGnFuhqM8T-FqbeM3uUqQDeakMpary2NPE9MTycyTPDiCYcWlsnBBzpQMGic0bEH47mhH-UCUlojmSlHzKCmbA-jByGknpl42lp3NOU4Pr82X5GXPAXzlo6bAZRQBamZo4ypE8xbPRJ41OWGsNaLyoQ4egAmZ-9Ce2zu5jQd5CaUAMs83yzns-Eltp3525tcksr1xsfc&gsessionid=ZG5Ty6pNrsX4x2fCJdEpG8Zhkx0nsGRIoOFG2gngljXFZxKhwir63Q)  
  <sub>Moomoo, 22 hours ago</sub>  
  Pfizer ($PFE), J&J ($JNJ), Bristol Myers ($BMY) and Novartis ($NVS) all wrote to the US Treasury about its China biotech curbs. The rules are supposed...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 181.74 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 183.48 (-0.9%), 50d 180.20 (+0.9%), 200d 162.58 (+11.8%); 50d above 200d
Momentum: RSI(14) 47.7 | MACD 0.632 vs signal 0.917 (histogram -0.285)
Returns: 1d -1.1% | 5d -0.4% | 1m -3.8% | 3m +9.9%
52-week range: 142.84 - 189.66 (now 83.1% of the way up)
Volatility: ATR(14) 3.18 (1.8% of price) | annualised 20d 20.5%
Volume: 0.08x the 20-day average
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
Three-year record: +13.8% a year | beta to the market 0.39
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
Weighted price target: +12.0% above the current prices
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
Share count change: 1 week: -4.5% (-2.18B) over 8d | 1 month: -3.7% (-1.77B) over 33d
Shares outstanding: 255.80M | fund size: 46.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Fed signals two more rate hikes: 5 money moves to consider before 2027](https://invezz.com/uk/news/2026/12/10/fed-signals-two-more-rate-hikes-5-money-moves-to-consider-before-2027/)  
  <sub>Invezz, 6 hours ago</sub>  
  The Fed has raised interest rates again. Here are five money moves to manage debt, boost savings and protect your finances in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.44 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 118.34 (-1.6%), 50d 116.24 (+0.2%), 200d 115.47 (+0.8%); 50d above 200d
Momentum: RSI(14) 45.5 | MACD 0.263 vs signal 0.722 (histogram -0.459)
Returns: 1d -0.2% | 5d -3.6% | 1m -3.8% | 3m +3.1%
52-week range: 105.66 - 124.52 (now 57.2% of the way up)
Volatility: ATR(14) 2.28 (2.0% of price) | annualised 20d 25.7%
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
Three-year record: +11.5% a year | beta to the market 0.97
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
Weighted price target: +18.4% above the current prices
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
Share count change: 1 week: +5.7% (1.24B) over 8d | 1 month: +3.4% (748.44M) over 33d
Shares outstanding: 196.79M | fund size: 22.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [El Niño Leaves Uncertainty Hanging Over Soft Commodities](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abf5d73fd47348aef35975f396a79&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4976685-el-nino-leaves-uncertainty-hanging-soft-commodities&c=8638828569630070116&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  The sugar market has had a volatile year with front-month No.11 futures trading in a range of USc7.80/lb so far this year.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.71 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 10.85 (-1.3%), 50d 11.41 (-6.2%), 200d 10.44 (+2.6%); 50d above 200d
Momentum: RSI(14) 42.2 | MACD -0.146 vs signal -0.151 (histogram 0.005)
Returns: 1d +0.0% | 5d -2.3% | 1m -2.1% | 3m -7.0%
52-week range: 9.02 - 12.47 (now 49.0% of the way up)
Volatility: ATR(14) 0.19 (1.8% of price) | annualised 20d 31.4%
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
Cost of holding this fund instead of sugar itself: -7.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -7.0%, commodity -3.0%, gap -4.1% | 6 months: fund +13.5%, commodity +27.7%, gap -14.2% | 12 months: fund +12.6%, commodity +20.0%, gap -7.4%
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
Share count change: 1 week: -30.9% (-17.63M) over 7d | 1 month: -31.1% (-17.77M) over 30d
Shares outstanding: 3.68M | fund size: 39.43M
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.13 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 17.21 (-0.5%), 50d 17.67 (-3.0%), 200d 18.15 (-5.6%); 50d below 200d
Momentum: RSI(14) 42.8 | MACD -0.099 vs signal -0.132 (histogram 0.034)
Returns: 1d -0.5% | 5d -2.4% | 1m -1.3% | 3m -14.0%
52-week range: 16.47 - 20.29 (now 17.3% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 16.1%
Volume: 0.33x the 20-day average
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
Cost of holding this fund instead of corn itself: -7.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -14.0%, commodity -11.5%, gap -2.5% | 6 months: fund +2.5%, commodity +9.7%, gap -7.3% | 12 months: fund -4.6%, commodity +2.5%, gap -7.1%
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
Share count change: 1 week: +27.4% (28.93M) over 7d | 1 month: +25.9% (27.70M) over 30d
Shares outstanding: 7.85M | fund size: 134.45M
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
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.10 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 33.94 (-2.5%), 50d 37.15 (-10.9%), 200d 37.75 (-12.3%); 50d below 200d
Momentum: RSI(14) 36.3 | MACD -1.158 vs signal -1.325 (histogram 0.168)
Returns: 1d -2.0% | 5d -2.0% | 1m -12.3% | 3m -15.5%
52-week range: 32.35 - 41.43 (now 8.3% of the way up)
Volatility: ATR(14) 0.72 (2.2% of price) | annualised 20d 31.5%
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
Cost of holding this fund instead of copper itself: -5.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.5%, commodity -13.2%, gap -2.3% | 6 months: fund -15.0%, commodity -10.3%, gap -4.7% | 12 months: fund +1.4%, commodity +7.1%, gap -5.8%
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
Share count change: 1 week: -26.7% (-176.94M) over 7d | 1 month: -17.0% (-99.43M) over 30d
Shares outstanding: 14.66M | fund size: 485.19M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [KTAM Gold ETF Tracker (GLD.BK) balance sheet](https://au.finance.yahoo.com/quote/GLD.BK/balance-sheet/)  
  <sub>Yahoo Finance Australia, 18 hours ago</sub>  
  Get the annual and quarterly balance sheets for KTAM Gold ETF Tracker (GLD.BK) including details of assets, liabilities and shareholders' equity.
- [How to Invest in SPDR Gold MiniShares Trust (GLDM)](https://www.fool.com/investing/how-to-invest/etfs/how-to-invest-in-gldm-etf/)  
  <sub>The Motley Fool, 14 hours ago</sub>  
  The SPDR Gold MiniShares Trust (GLDM +2.31%) is part of a growing trend in the exchange-traded fund (ETF) universe, where fund managers release lower-priced...
- [Gold Recovery To Build Through 2027](https://www.google.com/goto?url=CAESnQEBxCJF13zHYEZSsyTSW1m1hY7tV60XhpaaqIRqbjqbgVoxEaDLx7pOWZEkKV-HABnmM2GZEghkVM9VVduXHvhYBEF855noteN2J_QpNhnDNNyQUU3eOnQc4O1gwgC3bIdQ9mGYfyISawuPnQoAD_syZ6kXMQMC7uJxRnNR8nS0dkhRc5DohVZZX69QhwnqgbXqLftImewRkC2JTSag&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Gold should consolidate early in 2027, as a likely Fed rate hike in January and elevated real yields cap the upside.
- [Top 5 Rate-Linked Funds Under Strain After the Fed Hike: Which Carries the Heaviest Load, SPDR S&P 500 ETF (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ), SPDR S&P Regional Banking ETF (NYSEARCA:KRE), iShares Russell 2000 ETF (NYS](https://www.google.com/goto?url=CAES3wIBxCJF18svO58ry68MBI3WlVf8jF1_bVc8lKnysseYFP93IV8sdgDFYrKzO4RQPoLFBuGQyrofGJhD2J6QosYpbtxrTtLaE4GMurnQ8oYxPo3KxZxHm7yqN0VLES2o_iXxiTPEwJyOcHftRcYFHrZWDnhe0m4aWTfGntn-EALFgOB577d1lUffiWr63KXt6_kdiEo5fCHFLNbxZhFjO5_9K7dZ9BJ_YCXaoNyhtfvBKf2MjxNM0SQr8yiTyx1xipK6ho-ENKMi1m4VafM4b-O51kYRZOXbIXecGTro7cspDtd1mBv7dMuKPgMPsPOW740HWARBIk5MQjLrFTwnjhC-Kd0LcMA-mczPNTPUpRYMPQ0-YItVQfYV3ZQ1CZL0JFQyk3BLy9KJKzunSjvSOcWG5Q5LAnMuEzTbTfWE3RGbbpzo5SVHdV3B7tRYOxKyg8OvElV9Ub4kip41UX-q57w&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>Kalkine, 2 hours ago</sub>  
  Top 5 Rate-Linked Funds Under Strain After the Fed Hike: Which Carries the Heaviest Load, SPDR S&P 500 ETF (NYSEARCA:SPY), Invesco QQQ Trust (NASDAQ:QQQ),...
- [GLD NTA 09-12-2026 $3.66958](https://www.google.com/goto?url=CAESgQEBxCJF1wKpCpPIjhWlILMWg2fQFY7GGj1bjvmQw5BYYYBPi0BSndTwGd0Wmpz2dpTQ28A0tl0Adr8sqCC709IbTRRoYB2cU-KJe_L2a5A9FX2Hb3UM-Kv0zuN9D5rrJIsq6i_9stZzTmKcKCvnjHZV5SgP8bSLDdIqjkAOi_lb-NQ&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>BusinessDesk, 17 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 09-12-2026 $3.66958. Financial updates and company disclosures on BusinessDesk.
- [GLD Dec 2026 420.000 call (GLD261214C00420000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXPODXPsWk_-HfH7t1-awM0HOKKW4pFR3wPqiWVgT_BBQia4K6QWaVIDLGLRJs2sgbesVp2HaMPJpyqZdfm_OTFUDNVe-RBsYzxPjnyW6oFFOhFniiATrq-NrQ7ErxnMzAuJIy94TxcYHfDH4d4i-f8or9&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for GLD Dec 2026 420.000 call (GLD261214C00420000), analyze all the data with a huge range of indicators.
- [Gold drops below $3,500/oz to lowest since Sept 2025](https://www.google.com/goto?url=CAESugEBxCJF16mDGE0FQnXa3F5khLRxjHHpdGSWtV3sgUEtcZf16a-CZTHKLGq6muLJ8hWZWJ0iRp2K7eFMtnqHcYBUj0YnA9SZ7gla2FV4VnhB8nOlM4t_-HkbbbJqeXFLwuX4G6FO0c_0zbV0754B3MEgJ_dgYBY27e6Pwhv-9dx2dmxCMhrhlu6s-oP-zbpEY97F_A8y7qB6XLGRSy9FubhZmjVHSIXtogrpCChtNuF3Wb4mR4oWu7U3g2U&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>scanx.trade, 7 hours ago</sub>  
  Gold falls below $3500 per ounce, hitting its lowest level since September 2025. Metal is down more than 36% from its all-time high of $5615.
- [Gold ETF Flows: November 2026](https://www.google.com/goto?url=CAESgAEBxCJF1yFHoTmlmG8bjKQVS4-Hwxgip5HNuvcXWEmxDMnT8-6L66hSChF5dX5WE_HRM7rPqsFe6injcBPANtbGhQICVNtr-XHPL70F4DK6kMpE7acANeQK1Iybe1W5Vah6h8z3eXvrqvdyi4vbKbmnXxO3HJ3rEBs6i3QvaGiBmQ&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  November snapped global gold ETFs' four-month inflow streak, with outflows mainly from North America and Europe.
- [The Fed Raises Rates: Reconsider The 60/40 Portfolio, But With A Twist (NASDAQ:SPY)](https://www.google.com/goto?url=CAESoQEBxCJF13Rj8ZAQsyLkH_GydcQ2UtI3DoVQd7c0HHNsM_aKXi0GU8VFQAxoOmttMTcLnaY7a_Ccv_-aOpbzaI2d0PKQyEkbu9qLkDNMhmvLsKdCf5JO9p_wE1WQ-PZROuFr_whyvbhATfG2A8I9cdCW7CeD_GQCZzPqkXEh5W7rp_IO-rsZLJAB-znbFOlyNgzBqNgkqel7BpF8JZ8dlOmKQg&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  60/40 portfolios could benefit from 10-year yields near 5%, while gold, commodities, and managed futures help diversify stock-bond risk.
- [2027 Outlook: Market Crash, QE And S&P 500 At 10,000 (SPY)](https://www.google.com/goto?url=CAESkwEBxCJF1x8m_UBE1phOmFz0SgqCK7WfPFlHOsWvbzQl3sHDtHe7mXbzV-M_YzdJpepZ3vXWlDOZciP4xNl3PwmhuNWk6nUr02PXTxAExrzWx_FPmwPKS-DD8MQ5EK2rgCo04g6ySdUFUzmBk1jluoMkkSnvKkqdAY9BTOTS6K9cyZRBCgPdfD_xqHmVw83Oocolwjs&gsessionid=7NVYhgx7Uj7OzDqvolZYYoTXwcrVf_WJ4yIicVsJhy9FUAiEw0I9iA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  S&P 500 faces a bearish 2027 start on Fed overtightening. Keep dry powder in short-term T-bills, consider long Treasuries as a hedge, and buy the washout...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 343.59 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 340.53 (+0.9%), 50d 360.88 (-4.8%), 200d 397.65 (-13.6%); 50d below 200d
Momentum: RSI(14) 46.6 | MACD -4.743 vs signal -7.616 (histogram 2.873)
Returns: 1d -2.6% | 5d +0.2% | 1m -7.0% | 3m -13.8%
52-week range: 322.87 - 495.90 (now 12.0% of the way up)
Volatility: ATR(14) 7.76 (2.3% of price) | annualised 20d 31.6%
Volume: 0.20x the 20-day average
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
Cost of holding this fund instead of gold itself: -1.1% a year -- a steady drag
Measured: 3 months: fund -13.8%, commodity -13.8%, gap -0.1% | 6 months: fund -11.1%, commodity -7.6%, gap -3.5% | 12 months: fund -11.3%, commodity -10.2%, gap -1.1%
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
Shares outstanding: 260.30M | fund size: 89.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.23 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 40.48 (-0.6%), 50d 46.38 (-13.2%), 200d 58.88 (-31.7%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -1.536 vs signal -2.168 (histogram 0.632)
Returns: 1d -5.4% | 5d -3.1% | 1m -13.4% | 3m -30.8%
52-week range: 36.84 - 105.60 (now 4.9% of the way up)
Volatility: ATR(14) 1.72 (4.3% of price) | annualised 20d 59.3%
Volume: 0.32x the 20-day average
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
Measured: 3 months: fund -30.8%, commodity -29.5%, gap -1.3% | 6 months: fund -33.8%, commodity -28.8%, gap -5.1% | 12 months: fund -27.1%, commodity -24.4%, gap -2.7%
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
Share count change: 1 week: -16.5% (-4.25B) over 8d | 1 month: +1.0% (204.11M) over 33d
Shares outstanding: 533.43M | fund size: 21.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error captcha or protection page found) (Bing's feed, direct: 10 headline(s), none naming SLV)

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.62 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 26.10 (+2.0%), 50d 26.38 (+0.9%), 200d 25.55 (+4.2%); 50d above 200d
Momentum: RSI(14) 58.5 | MACD 0.081 vs signal 0.002 (histogram 0.079)
Returns: 1d +0.7% | 5d +1.3% | 1m +2.7% | 3m -3.2%
52-week range: 21.71 - 28.14 (now 76.4% of the way up)
Volatility: ATR(14) 0.28 (1.0% of price) | annualised 20d 13.6%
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
Cost of holding this fund instead of soybeans itself: -0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -3.2%, commodity -0.3%, gap -2.9% | 6 months: fund +10.4%, commodity +14.5%, gap -4.2% | 12 months: fund +17.1%, commodity +17.5%, gap -0.3%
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
Share count change: 1 week: -3.2% (-1.27M) over 7d | 1 month: -7.7% (-3.16M) over 30d
Shares outstanding: 1.43M | fund size: 38.04M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Peter Brandt: Gold resistance at 360; Nat Gas industry makes shorting UNG a game](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abf45fde1454f8823de31b46d2b8f&url=https%3a%2f%2ftradersunion.com%2fnews%2fmarket-voices%2fshow%2f4639307-gold-resistance-nat-gas-ung%2f&c=8323724450725077178&mkt=en-us)  
  <sub>tradersunion, 23h ago</sub>  
  Peter Brandt sees gold resistance at 360 and may consider ETF shorts, especially UNG; career futures traders call Nat Gas Widow Makers.
- [Natural Gas Isn't a 15-Minute Trade. It's a Bottleneck Trade.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abf45fde1454f8823de31b46d2b8f&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-is-not-a-15-minute-trade-its-a-bottleneck-trade-2612%2f&c=13110776753636227766&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  Natural gas is a bottleneck trade: Henry Hub at $3.64/MMBtu versus TTF near $24.77, a ~$21 spread capped by U.S. LNG export capacity. U.S. storage was 3,834 Bcf, 2.6% above the five-year average; EIA ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.98 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 10.15 (+8.1%), 50d 10.14 (+8.2%), 200d 10.80 (+1.6%); 50d below 200d
Momentum: RSI(14) 60.7 | MACD 0.085 vs signal 0.009 (histogram 0.076)
Returns: 1d +5.9% | 5d +6.5% | 1m +5.3% | 3m +7.9%
52-week range: 9.00 - 16.90 (now 25.0% of the way up)
Volatility: ATR(14) 0.45 (4.1% of price) | annualised 20d 59.9%
Volume: 0.37x the 20-day average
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
Cost of holding this fund instead of natural gas itself: -7.5% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +7.9%, commodity +37.9%, gap -30.0% | 6 months: fund -1.7%, commodity +26.5%, gap -28.2% | 12 months: fund -22.2%, commodity -14.6%, gap -7.5%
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
Share count change: 1 week: -15.1% (-87.83M) over 8d | 1 month: -17.1% (-101.71M) over 33d
Shares outstanding: 45.04M | fund size: 494.30M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [‘Iran Can Get None of Their Energy to Market’: Marco Rubio Defends Trump’s Iran Strategy, Pushes For $1.5](https://www.benzinga.com/news/politics/26/12/64022730/iran-can-get-none-of-their-energy-to-market-marco-rubio-defends-trumps-iran-strategy-pushes-for-1-5-trillion-pentagon-funding)  
  <sub>Benzinga, 8 hours ago</sub>  
  Secretary of State Marco Rubio defended the President Donald Trump administration's Iran war stance, saying that U.S. tactics, including sanctions and its...
- [Top 3 Offshore Signals Weighed for Australian Readers: Which Matters Most This Week, United States Oil Fund (NYSEARCA:USO), Invesco CurrencyShares Japanese Yen Trust (NYSEARCA:FXY) or Invesco CurrencyShares Swiss Franc Trust (NYSEARCA:F](https://kalkine.com.au/news/economic-news/top-3-offshore-signals-weighed-for-australian-readers-which-matters-most-this-week-united-states-oil-fund-nysearcauso-invesco-currencyshares-japanese-yen-trust-nysearcafxy-or-invesco-currencyshares-swiss-franc-trust-nysearcafxf)  
  <sub>Kalkine, 2 hours ago</sub>  
  Top 3 Offshore Signals Weighed for Australian Readers: Which Matters Most This Week, United States Oil Fund (NYSEARCA:USO), Invesco CurrencyShares Japanese...
- [Why is Salesforce stock falling on Wednesday?](https://www.google.com/goto?url=CAESnwEBxCJF147vPRyGBTGQAkpy7jTw--DKPNZOOpt7K8VeYtmf4o6IKljbtMeJ7ebCXT9495X6qy0NNE0XG-CNLHt-FZfnYScJ4UVM_eQr8WvuQkx1LusK0s1pg_tfRPTQYNzj75N5TgeGRqDED9R7u-HwZQCqKwUmU__55otv7wUTKwIbLYC0SsGaGDqY5IL4BUUgQ1SgbYLyzdr59tL8rIg&gsessionid=F2Lpetcl_gICHUW8FAcdHBC3c-DrxRsVTuTy1xtTyHlfa1fPp7p6RA)  
  <sub>MSN, 19 hours ago</sub>  
  Salesforce Inc. (NYSE:CRM) stock is trading lower on Wednesday, as investors reassess the software maker's growth outlook following a report of steep...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 137.92 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 139.26 (-1.0%), 50d 148.35 (-7.0%), 200d 133.07 (+3.6%); 50d above 200d
Momentum: RSI(14) 44.1 | MACD -2.918 vs signal -3.225 (histogram 0.307)
Returns: 1d +0.5% | 5d -1.6% | 1m -2.5% | 3m -11.0%
52-week range: 66.17 - 169.53 (now 69.4% of the way up)
Volatility: ATR(14) 4.27 (3.1% of price) | annualised 20d 39.1%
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
Share count change: 1 week: -1.4% (-27.09M) over 8d | 1 month: +6.6% (118.90M) over 33d
Shares outstanding: 14.00M | fund size: 1.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Software: Separating The Wheat From The Chaff In 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abf53475842bab44c199ff0c9fe0d&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4976730-software-separating-the-wheat-from-the-chaff-in-2027&c=179419568320424339&mkt=en-us)  
  <sub>Seeking Alpha, 8h ago</sub>  
  Software stocks split in 2027: cyberattack risks bolster cybersecurity demand, while Adobe ARR growth is expected to slow from 9.5% to 3%.
- [GrainCorp Grain Receivals Total 5.9 Million Tonnes as of Dec. 10](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1abf53475842bab44c199ff0c9fe0d&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fgraincorp-grain-receivals-total-5-9-million-tonnes-as-of-dec-10-ce7850dbdc8ef020&c=11511095389204643403&mkt=en-us)  
  <sub>MarketScreener, 21h ago</sub>  
  GrainCorp Limited is engaged in the integrated grain and edible oils business with a presence in grain storage and handling business in East Coast Australia (ECA) and is an edible ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.25% (+0.03 on the week) | 5-year 4.82% (-0.10 on the week) | 10-year 4.97% (-0.11 on the week) | 30-year 5.32% (-0.09 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 105.21 (+0.17 on the week)
Volatility (VIX): 22.05 (+3.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 193k (2026-12-05)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.83% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.84 (bar of 2026-12-10), from 502 daily bars
Trend: vs 20d SMA 21.38 (-2.5%), 50d 22.52 (-7.5%), 200d 23.63 (-11.8%); 50d below 200d
Momentum: RSI(14) 35.4 | MACD -0.432 vs signal -0.444 (histogram 0.013)
Returns: 1d +1.1% | 5d -2.8% | 1m -4.1% | 3m -20.6%
52-week range: 19.88 - 28.00 (now 11.8% of the way up)
Volatility: ATR(14) 0.37 (1.8% of price) | annualised 20d 22.5%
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
Cost of holding this fund instead of wheat itself: -5.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -20.6%, commodity -19.0%, gap -1.7% | 6 months: fund -7.1%, commodity -2.3%, gap -4.7% | 12 months: fund +0.9%, commodity +6.9%, gap -5.9%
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
Share count change: 1 week: -8.1% (-18.49M) over 7d | 1 month: -7.1% (-16.03M) over 30d
Shares outstanding: 10.02M | fund size: 208.78M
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

