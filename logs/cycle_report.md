# Daily report

**30 Nov 2026, 17:31 Israel time (15:31 UTC)** · 80 names checked · 4 traded · 0 with a problem

**Answers with no explanation:** 11 of 62 (the model wrote only a label, like “NEUTRAL”, where its reason should be). Their main reasons are still shown.

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 2 | 14 | 0 |
| Whole-market funds | 14 | 0 | 14 | 0 |
| Sector and country funds | 41 | 3 | 38 | 0 |
| Commodities | 9 | 0 | 9 | 0 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| ASML (ASML) · Company | **Stop raised.** At +0.20R, following the price. Stop-loss raised 1160.18 → 1198.41. |
| Caterpillar (CAT) · Company | **Stop raised.** At +0.25R, following the price. Stop-loss raised 503.80 → 519.73. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At -0.12R, following the price. Stop-loss raised 640.17 → 643.56. |
| Spain (EWP) · Sector or country | **Stop raised.** At +0.00R, following the price. Stop-loss raised 55.17 → 55.22. |
| Brazil (EWZ) · Sector or country | **Stop raised.** At +0.03R, following the price. Stop-loss raised 30.80 → 31.02. |
| HDFC Bank (HDB) · Company | **Stop raised.** At +5.12R, following the price. Stop-loss raised 27.04 → 27.44. |
| Nvidia (NVDA) · Company | **Stop raised.** At +0.21R, following the price. Stop-loss raised 121.67 → 123.17. |
| Procter & Gamble (PG) · Company | **Stop raised.** At +1.88R, following the price. Stop-loss raised 166.99 → 167.51. |
| Teva Pharmaceutical (TEVA) · Company | **Stop raised.** At +0.26R, following the price. Stop-loss raised 36.84 → 37.16. |
| Natural gas (UNG) · Commodity | **Stop raised.** At +0.31R, following the price. Stop-loss raised 10.73 → 10.42. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +0.62R, following the price. Stop-loss raised 101.76 → 102.82. |
| US electricity and water (XLU) · Sector or country | **Stop raised.** At +0.00R, following the price. Stop-loss raised 42.44 → 42.49. |
| Exxon Mobil (XOM) · Company | **Stop raised.** At +0.08R, following the price. Stop-loss raised 153.50 → 155.11. |
| JPMorgan Chase (JPM) · Company | **Holding.** +0.06R, holding 15 shares. Stop-loss 327.63. |
| Eli Lilly (LLY) · Company | **Holding.** +0.00R, holding 3 shares. Stop-loss 1320.29. |
| Royal Bank of Canada (RY) · Company | **Holding.** -0.11R, holding 1 shares. Stop-loss 193.73. |
| Toyota (TM) · Company | **Holding.** -0.06R, holding 1 shares. Stop-loss 205.44. |
| Oil (USO) · Commodity | **Holding.** -0.13R, holding 28 shares. Stop-loss 148.83. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### Microsoft (MSFT) · Company — BULLISH, confidence 0.55

**Result:** REJECTED · no room for equity MSFT under its 5% cap or the sleeve budget limit: equity 98509.57, price 493.39, existing exposure 0.00, headroom 236.82

**In the model's own words:**

> Fundamentals and analyst consensus are strongly positive, insider net buying adds modest support, and earnings record shows consistent beats. Technicals are weak, and news offers no material catalyst, tempering conviction.

**Main reasons it gave:**
- Strong fundamentals: profit margin 41.2% and revenue growth 18.8% YoY
- Analyst consensus strong buy with mean price target +29% vs current price
- Insider net buying of 3.1% of holdings (257,656 shares)
- Technical weakness: price below 20‑day and 50‑day SMA, RSI 40.3, low volume (0.09× avg)
- Earnings record: 3 beats and 1 in‑line over last 4 quarters

<details><summary><b>News</b> — score +0.00</summary>

- [Microsoft Corporation (MSFT) Stock Forecasts](https://ca.finance.yahoo.com/research/reports/ARGUS_49015_StockPicks_1796046421000)  
  <sub>Yahoo! Finance Canada, 13 minutes ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MSFT Dec 2026 575.000 call (MSFT261231C00575000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/MSFT261231C00575000/)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest MSFT Dec 2026 575.000 call (MSFT261231C00575000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Nov 2026 512.500 call (MSFT261130C00512500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXxWU1O5dDNC0bRr1Nkhkbq18iV8qR5KTBDgQ5hpcqaG__CZUnwKnkNeHP6qG3zWqnXOjOWNhYSCmjBQWzwqFtie7oG37edTkPZaQP2f7icmy_6MwnyJPjF34bQ9e2OJn2dAiMVHrQS5RUwicyRA&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest MSFT Nov 2026 512.500 call (MSFT261130C00512500) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Nov 2026 470.000 call (MSFT261130C00470000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX6G8t8l9wpAfXHHHF4JgQo6HEEfbhA3Y-8Ji1z4eMT3dYB1H3ZCgynNOgD1fRh-dGza57acvI2B9Ffg3BLJERD4Cfxpc2e6Cyi7IorGA38feNribdVUuFb0Q_fa08fXKUuX2bFn9n-zeEx4fLDw&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Nov 2026 470.000 call (MSFT261130C00470000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 500.000 call (MSFT261202C00500000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXqGP1SG0MvT2KzH_SOpngs0jbyt30vvZplAjoO-LJeYKMumo91NJb2rqsShiXA3H9tYhYIN9sPAFHJOBf13Uq7nWVwSthueSHOhtETEewu2ZrvneUFdWLlbyxIBWq10qD4JLKLtMP7ILfJFANnw&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest MSFT Dec 2026 500.000 call (MSFT261202C00500000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT May 2027 280.000 put (MSFT270521P00280000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXk7B7JgWNPGV8mWKz41C_uvdZM986My7pdLWaBQ-UWl1xwvfU0zAGH697dHSvStPXwE4ijQQy-_9_ops0xaiSCDaoXFUS_RiEwY3VnssHLku2VUOfDWtkT7sUIxS2klpSVMnvgyIyVa1PmE3oqg&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest MSFT May 2027 280.000 put (MSFT270521P00280000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Nov 2026 435.000 put (MSFT261125P00435000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXyTWLmoA7k1MKBllSDRVb7VfI9yTbA5b_Ahi7HIAujNgMxG2TVp9HvP3UVQ_t7RcvXWhRjILIPLcTKWE6OBSQLDJ95LCRdUo_NrfAcQpn5QRjTAvhDxGI-1XthTnMvWFR-Z9mMgKCabq2btcSLZc-sz9mHA&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Interactive chart for MSFT Nov 2026 435.000 put (MSFT261125P00435000) – analyse all of the data with a huge range of indicators.
- [MSFT Jan 2027 480.000 call (MSFT270108C00480000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX5GnGMCBq3Wicyvpv0dnTY7zYyWkRth0fBnuJnGCasp3rKuganDj3t_iluJEMYSFJyJlbE1TDMgHFTzN9VpkHcCrPEmtS51y_hdXIQPEozmYy5pJ_QIgdMulzE3TxN9laSP4lR2MwPeHjA3CpzA&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance Singapore, 5 hours ago</sub>  
  Find the latest MSFT Jan 2027 480.000 call (MSFT270108C00480000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Jan 2027 570.000 call (MSFT270108C00570000) interactive stock chart – Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXLvZmWhUD9yh4zsIDj39mXtuKOg6I0wPS9TDb2WEqxlWlf3nRsTcFgOUE11NGQjrf4dR8-KSYEaoAE5v4w7HFH2OnXHj4OMIeM6fzk33_735ryEhpte9FzKIJaDPxDndfANrV-O9h6Jby9EVDtswQm2YlKg&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance Singapore, 4 hours ago</sub>  
  Interactive chart for MSFT Jan 2027 570.000 call (MSFT270108C00570000) – analyse all of the data with a huge range of indicators.
- [MSFT May 2027 405.000 call (MSFT270521C00405000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXZWySlUwl4MZdP4mLYcMkTwZaMeTUgy5HxKFFJcjKTG4GOC0Z_lFUwsomlkucLvMa154H020u6WkSWCixduF6uT8r09gauVDXEUIxOPqA-1d43tMVxRcLLGLziPTRtBKNxaFApxjyfKtIlHaQNw&gsessionid=5bkzhnL1WXdMUr0SlW8meRY_Taj2a37HLEZSredsuSYpI5bPxO9TKg)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Find the latest MSFT May 2027 405.000 call (MSFT270521C00405000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 492.65 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 513.81 (-4.1%), 50d 519.43 (-5.2%), 200d 445.78 (+10.5%); 50d above 200d
Momentum: RSI(14) 40.3 | MACD -9.092 vs signal -5.987 (histogram -3.104)
Returns: 1d -0.0% | 5d +1.7% | 1m -7.1% | 3m -2.9%
52-week range: 352.83 - 555.80 (now 68.9% of the way up)
Volatility: ATR(14) 15.67 (3.2% of price) | annualised 20d 38.8%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.66T
Valuation: trailing P/E 25.70 | forward P/E 20.33 | P/B 7.77 | PEG 1.43
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.04 | short interest 0.9% of float
Next earnings: 2027-01-27
```

</details>

<details><summary><b>What this fund holds</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.60</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 in line
  2026-09-30 in line | 2026-06-30 beat by 10% | 2026-03-31 beat by 3% | 2025-12-31 beat by 3%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

```text
Consensus: strong_buy (mean 1.34 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 14 strong buy, 41 buy, 3 hold, 0 sell, 0 strong sell
Price target: mean 637.36 (+29.4% vs last close), range 440.00 - 870.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

```text
Last 180 days: bought 518,348 shares in 17 transaction(s) | sold 260,692 shares in 11
Net: +257,656 shares (+3.1% of insider holdings) | insiders hold 8,614,385 shares
Distinct insiders: 0 buying, 4 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-10 NUMOTO TAKESHI (Officer): 5,000 shares, 2.65M
  - 2026-11-09 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-10-13 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-09-14 HOOD AMY E (Chief Financial Officer): 41,674 shares, 20.76M
(16 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

_Not available today._

</details>

### Novo Nordisk (NVO) · Company — BULLISH, confidence 0.45

**Result:** ACCEPTED · 5 shares · submitted buy 5 NVO @ ~40.60, stop 38.38

**In the model's own words:**

> Mild bullish tilt driven by a recent routine share buyback, modest technical upside (price above short‑term averages, positive MACD), low trailing P/E with strong ROE, analyst consensus near‑neutral with price target 11% above price, and no insider trading activity, indicating no red flags.

**Main reasons it gave:**
- Routine share buyback of 31.2M B shares for DKK 8.9B (SEC Form 6‑K)
- Price above 20‑day (40.47) and 50‑day (39.35) SMAs, RSI 52.7, MACD positive
- Trailing P/E 10.27, ROE 58.4%, profit margin 33.9%
- Consensus hold with mean price target $45.36 (+11.6%)
- No insider buys or sells in the past 180 days

<details><summary><b>News</b> — score +0.30</summary>

- [NVO: SEC Form 6-K filed by Novo Nordisk A/S](https://www.quantisnow.com/insight/sec-form-6-k-filed-by-novo-nordisk-as-6809107)  
  <sub>Quantisnow, 2 hours ago</sub>  
  Novo Nordisk bought back 31.2M B shares for DKK 8.9B since 6 May 2026, a routine buyback under the DKK 15B program. Free alerts on NVO.
- [NVO Dec 2026 37.000 put (NVO261224P00037000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/NVO261224P00037000/)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest NVO Dec 2026 37.000 put (NVO261224P00037000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2028 55.000 put (NVO281215P00055000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXnofo0kTjoHQhlqJqoFr0XDaCy8XEylm1N7ezAZXCaVqcjaRMiYYALjBUeX9BsBwUcrpFDnqxhC-wotvCbRwGbG0Kw-IoG39fkGzxJNCkvXSMVG8kHixXZ1oLE-Sf2LG2L0JJisIb4nGw2R_jvQ&gsessionid=Z1Ujg4ee9u5Unnt2k2RgZ1Z_3SgrnchpwoWZfC9GYCpyeWRgwmxrUw)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  Find the latest NVO Dec 2028 55.000 put (NVO281215P00055000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO261231C00050000 interactive stock chart | NVO Dec 2026 50.000 call stock](https://www.google.com/goto?url=CAEScQHEIkXXTWeZ8ZCIuFaDGFZTaw0gfy33uhlLru5isVJ7mO7EMP6G9w9hvzzSJvt_YhoCxhv7h0zy_mROT40nrN78J_uAnKLBHzuIeB1DBnCKcQP3whsvqnEPtxXgkFIli6jcpYvKiATsocJlSqNZfHDJ&gsessionid=Z1Ujg4ee9u5Unnt2k2RgZ1Z_3SgrnchpwoWZfC9GYCpyeWRgwmxrUw)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Novo Nordisk (NVO) Stock Price Prediction: Bullish structure holds, but selling pressure caps the rebound](https://www.google.com/goto?url=CAESowEBxCJF14FYa7scT6ZrwiUUNtIlM-JaebZ7vjHPwYaf9euWaTID7ujEjJjpE05-fjWTgduljdI2wRu91nQzuFzxdwCMxgdP360OsL0iEp9CGSLDb6gKMKOLqhUAG4J2xUKnU_o-j7l2ze_ilcwYEChLM72Rq3JHO2vi0mb-WOkd1Ioo-dl1aT1PIix6TdXo7D_2zTfHL7mn-Sx93uwKIXjSmFZ4&gsessionid=Z1Ujg4ee9u5Unnt2k2RgZ1Z_3SgrnchpwoWZfC9GYCpyeWRgwmxrUw)  
  <sub>Blockchain News, 4 hours ago</sub>  
  Novo Nordisk (NVO) is trading at $40.91 after a shallow 24-hour dip of 0.17%, with price still holding above its short- and medium-term moving-average...
- [Is NVO Undervalued? DCF Says Worth $99](https://www.google.com/goto?url=CAEShwEBxCJF150W9eks3mbxZtq8GJwvr6ddT-44yOsu2eIoqCFtF_HlokrG492wXswn5jCT7w9UuTioJwAisldrvn2K_L_NbiYtUB6Ryt-b4LhLcCXCXYEayXvcEvCofFT2-PqYK9msKyVePZNj3umIgXdbbGvUgBOPIKS0oJFx1UhE5T4fsFrCSZE&gsessionid=Z1Ujg4ee9u5Unnt2k2RgZ1Z_3SgrnchpwoWZfC9GYCpyeWRgwmxrUw)  
  <sub>GuruFocus, 2 hours ago</sub>  
  On November 30, 2026, we ran a discounted cash flow (DCF) analysis on Novo Nordisk AS (NVO), which trades at $41.07 with a market capitalization of $181315...
- [UnitedHealth Group (UNH) Stock Price Prediction: Near-term bounce effort faces overhead pressure](https://www.google.com/goto?url=CAESnQEBxCJF19F9uvFAqlE8x5VuNWAg4Njw0qk5o1KYKcdsFli3FO5JGn6fwY41ZKS45Fx1t-q5VOhavCykTEzs0AVYZy-UmLHsKXh0RlRcVpHQW6ghHLpoPNGQNVCxprKPuVYXq_COZS54uOaqoEqgNq3xzt_SJOSwRnsKtmDBIoC03htga33s8TAt-BWXzrdX2yJYXV0kT7_ZyG2OhUWZ&gsessionid=Z1Ujg4ee9u5Unnt2k2RgZ1Z_3SgrnchpwoWZfC9GYCpyeWRgwmxrUw)  
  <sub>Blockchain News, 4 hours ago</sub>  
  UnitedHealth Group (UNH) is changing hands at $352.04, up 0.33% on the session, after trading in a 24-hour range of $350.57 to $353.89. That keeps the stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score +0.10</summary>

```text
Last close 40.66 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 40.47 (+0.5%), 50d 39.35 (+3.3%), 200d 42.67 (-4.7%); 50d below 200d
Momentum: RSI(14) 52.7 | MACD 0.111 vs signal 0.064 (histogram 0.047)
Returns: 1d -1.0% | 5d +7.5% | 1m +3.9% | 3m -10.3%
52-week range: 35.29 - 63.98 (now 18.7% of the way up)
Volatility: ATR(14) 1.11 (2.7% of price) | annualised 20d 38.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.25</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 179.16B
Valuation: trailing P/E 10.27 | forward P/E 11.58 | P/B 5.48 | PEG 3.96
Profitability: profit margin 33.9% | operating margin 50.8% | ROE 58.4%
Growth (YoY): revenue +5.6% | earnings -15.8%
Balance sheet: debt/equity 61.7% | free cash flow 32.75B
Risk: beta 0.37 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.25</summary>

```text
Earnings record, last 4 quarters: 1 beat, 1 in line, 2 missed
  2026-09-30 missed by 22% | 2026-06-30 missed by 6% | 2026-03-31 beat by 23% | 2025-12-31 in line
```

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.15</summary>

```text
Consensus: hold (mean 2.85 on a 1=strong buy to 5=strong sell scale, 12 analysts)
Ratings: 0 strong buy, 2 buy, 10 hold, 1 sell, 0 strong sell
Price target: mean 45.36 (+11.6% vs last close), range 39.08 - 63.51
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 132,277 shares
Distinct insiders: 0 buying, 0 selling
```

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

_Not available today._

</details>

### Alphabet (Google) (GOOGL) · Company — NEUTRAL, confidence 0.35

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The inputs are mixed: earnings record is weak (1 beat, 3 misses, most recent miss 14%), technicals show price below longer‑term averages and very low volume, while fundamentals are solid on profitability and valuation but earnings are declining and free cash flow is negative. Analyst consensus is strongly bullish but likely already priced in. No material news catalyst appears. The conflicting signals lead to a neutral stance with low conviction.

**Main reasons it gave:**
- Recent earnings record: 1 beat, 3 missed (most recent quarter missed by 14%)
- Technicals: price below 50‑day and 200‑day SMA, volume at 0.12× 20‑day average
- Fundamentals: high profit margin (50%) and ROE (44%) but earnings down 25% YoY and negative free cash flow
- Analyst consensus strong buy with mean price target +39% vs last close
- News: no material ticker‑specific catalyst in the past 24 hours

<details><summary><b>News</b> — score +0.00</summary>

- [Is Now the Perfect Time to Buy Alphabet Stock? Here’s What History Says](https://www.fool.com/investing/2026/11/30/now-perfect-time-buy-alphabet-stock-what-history-says-goog/)  
  <sub>The Motley Fool, 5 hours ago</sub>  
  Alphabet (GOOG +0.54%) (GOOGL +0.68%) has gone through quite a cycle over the past year. In the Spring of 2025, some analysts and investors were convinced...
- [Amazon stock climbs as AWS takes on Microsoft and Google at work](https://www.tradingview.com/news/gurufocus:7848e3f19094b:0-amazon-stock-climbs-as-aws-takes-on-microsoft-and-google-at-work/)  
  <sub>TradingView, 3 hours ago</sub>  
  Amazon NASDAQ:AMZN shares climbed about 1.5% early Monday trading after its cloud unit added AI writing, spreadsheet and slide tools to a workplace suite...
- [Why Can’t Google, Microsoft And Amazon Slow Down?](https://www.google.com/goto?url=CAESqAEBxCJF19V-RmXOZmLF1E8ZG194Xuyt3cwGX-KWyySvUvbmF7S2UvDfuRiAcOzVCFftRAOyhMDJVWYZvgZmu4l-OkRMWWn59OQeOmzT3n5g40polP3kG_oKjlq79LGmUkSWcI6fhHXBW0vTFU022VEejjtXKAHnjLhPrOcvtmyib46FTKwXjL0BeU8oFQdF2dHfXvLpk-8mGg5BecW-mzuju7S2Rv-Bam4&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>Trefis, 9 hours ago</sub>  
  Today's big story: Will The Nasdaq Jump Before Dec 31? Google, Microsoft, Amazon and Meta spent more on capital spending from July to September than their...
- [3 Reasons to Buy and Hold Alphabet Stock Right Now](https://www.google.com/goto?url=CAESlwEBxCJF1xK65Gkk_1l3JdEZqFZAPO3Pgl-Z6iH9YsCTgx22aKUyRZqaIH4cM0czCc6yJjaAsZV37BiJLxGCKQd99TE5O0gO-kCS9581CoVWo944qQcNCNRwQZLARcTe5aogHwSv3yhhylMiJfcEUbLL3AqY7FjGs8ej3vpNPksLeqYcHM0GkH5aXKWH8ThWUAEnOyadLx6d&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  The recent artificial intelligence sell-off has affected many of the largest tech businesses, including Alphabet (NASDAQ:GOOG)(NASDAQ:GOOGL), which is down...
- [Reddit Continues To Decline In Google & Stock Price](https://www.google.com/goto?url=CAESfgHEIkXXlOzKL-KpedXtZEburXRKWFaNrXQtf9zcxKaP_37bm7zE-SMjg9EOmLmDO0tU5a13q3qjIzV6iJc_Fbb4bHqo0Yy0bUbNCFaeWo0eo_MRyTQGU7KI_adaSMlFqC5JZKz85DRpKI_TpD_MkjWn_mXKTiRuDmfLN0PfcA&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>Search Engine Roundtable, 2 hours ago</sub>  
  Reddit continues to decline in Google Search results, ranking for fewer and fewer queries and receiving fewer visits from Google Search.
- [Google May Rethink New Play Store Rules Where Devs Need to Share Their Address](https://www.google.com/goto?url=CAESqgEBxCJF16Xnl7-qFnJDQLf5z3U6KRaxgsjcG0eyQoHeK6K7TqhDDaA9K0AhrksO5hpIM-oWLFM8wC4zPiE7DGWLnOl8hcgpfGgIkVdVXIrkT5BEcQsgkHPkPiVJt8MVWMges7AobxPVY8AixnUCRptrEqKI4ClcGHAl06KoCtzYRh_TjtXKkIawDv3Ic6vRNC951RVHP4HBiX669SdMMF7UjNoAZhNfYPkcyA&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>PCMag Australia, 5 hours ago</sub>  
  The original plan meant smaller developers would have to share their phone numbers and addresses, even if they don't have a dedicated workplace.
- [Amazon’s AWS adds tools to Quick productivity software to rival Google, Microsoft By Reuters](https://www.google.com/goto?url=CAESxAEBxCJF11YL8o0kWbNLDCC0Hh22N0-ezcalT0TAacP48F5ctBaDCZO_LoprbZdH1crVVNOwH1EX5D9amVjLuEaCN1h7w_cr40QM0Ly03pIA75_gryog15UKz4aSvICJZhcaVKSeb3DnUbr9596oGdsZ1b6hUJ3UCJjgV9JrC8nJ9jJPvYWRniLTtStRFkblitz89bH-N9oEdi1khvFegz3oNjDg8egG94dzwrQ1Ltg3rJJQXIQtTTbzs0DXSskc5xVQcSnd&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>Investing.com, 6 hours ago</sub>  
  By Greg Bensinger. SAN FRANCISCO, Nov 30 (Reuters) - Amazon on Monday added new features to its Quick workplace productivity software service, putting it in...
- [Warren Buffett and His Successor, Greg Abel, Have Served Up an Impossible-to-Miss $175 Billion Warning for Wall Street](https://www.google.com/goto?url=CAEShQIBxCJF112ADhXHUrT08y9EtovPUVnfHKJIGWmSsqTCw9NqCV4zsGrqFd8B53ZmREXxKwtYzsOudHYOP-qDxdRAIRJrc-08MYJAS1rQCEb0sGJci_4WKcfiaNzstMfTwaZnmluGIeUqpnpi3NgAuh0IiXdPSBe7biWG7h2G4pMcaJBi7l5eNzszv4m3ZnLbDbr4RknKQg35fZQUX_oySPGqpVOIPUnv9h5HPWs3TS8NF1lUM1M7RrFKYq9EzrEZRasjT_h1MxGsPqVtYVqL3wHbG8ib7Qxh8FlwWTK7rmZTLejQhOLrgpmTdftbilxjYKxiJUBb66SpOt8MD35QWm3guQy4VGI&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [Google gives hope that Play Store developers won’t need to share addresses online](https://www.google.com/goto?url=CAESoQEBxCJF19uf3kL-UGOfiBL0L6E9HFetiNyfDXcBeBWaw89lyxd5oh3QxaAQo207YTZrnotTYDQnvVRZRl8qEroLe8cEZAjQn8HP_l6de9FK6-NsoxCPFtpT1bNxkrZcJDSkSPs0LYqFvOKzFceNb6bDR41BmGWgSwKxDCyDBFYqD4S7JardFY56R8dwIEv2gU0hrGBhj6_Lk8VtIz6LuadfWQ&gsessionid=TYjdJ3kqhyTwxE44RCC5OvsNps5HqKqDAVyxw2Me1xH7fD8NqsdzAg)  
  <sub>Android Authority, 9 hours ago</sub>  
  Google has told Android Authority that it's exploring ways to “minimize” what personal information developers have to publicly share.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 283.54 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 282.79 (+0.3%), 50d 315.47 (-10.1%), 200d 336.01 (-15.6%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD -10.592 vs signal -12.106 (histogram 1.514)
Returns: 1d +3.1% | 5d +6.9% | 1m -0.1% | 3m -16.4%
52-week range: 265.29 - 402.62 (now 13.3% of the way up)
Volatility: ATR(14) 11.47 (4.0% of price) | annualised 20d 39.9%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.49T
Valuation: trailing P/E 14.81 | forward P/E 18.54 | P/B 5.29 | PEG 0.94
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -25.3%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.23 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 14% | 2026-06-30 missed by 4% | 2026-03-31 missed by 3% | 2025-12-31 beat by 4%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

```text
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 53 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 395.02 (+39.3% vs last close), range 300.00 - 500.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 202,850,992 shares
Distinct insiders: 0 buying, 0 selling
(4 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

_Not available today._

</details>

### MercadoLibre (MELI) · Company — NEUTRAL, confidence 0.35

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fundamentals are mixed: the stock trades at a high trailing P/E (41.4) and carries a very high debt/equity ratio (197 %), which is bearish, but it shows strong revenue growth (+45 % YoY) and a high ROE (26 %). Technicals show a slight bullish bias versus the short‑term SMA but the price remains below the 50‑day and 200‑day averages and volume is unusually low (0.05× 20‑day average), dampening the technical case. Analyst coverage remains broadly bullish (Buy consensus, price target ~+40 % versus last close). A modest insider purchase (124 shares by an officer) adds a small positive signal. The recent news consists only of option‑chain listings with no material catalyst. Given these contradictory signals, a neutral stance with modest conviction is appropriate.

**Main reasons it gave:**
- Trailing P/E 41.36 (high valuation)
- Debt/equity 197.4% (very high leverage)
- Analyst consensus buy with mean price target +39.6% vs last close
- Technical volume 0.05× 20‑day average (thin trading)
- Insider purchase of 124 shares by officer

<details><summary><b>News</b> — score +0.00</summary>

- [MELI Dec 2026 1305.000 put (MELI261204P01305000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/MELI261204P01305000/)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest MELI Dec 2026 1305.000 put (MELI261204P01305000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2028 1660.000 put (MELI281215P01660000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/MELI281215P01660000/)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest MELI Dec 2028 1660.000 put (MELI281215P01660000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Jan 2027 1365.000 call (MELI270108C01365000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXmWMIbtuoiK75M-nyu4ZZ28UR4Nl_6Rwm_49TaB-zFmSt8TZaLrpWXCuOtxiGNXrz4W1qzkLjPvO7lTgGSSI4KWe5zcMfOGAdl8cS1p6_9U0lR8MCGy41wUaWJ4sghqepcyO4cDh9-ahHI7uRjw&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest MELI Jan 2027 1365.000 call (MELI270108C01365000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 2170.000 put (MELI261224P02170000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXTTv2iA3nWFSRduTLZFefhFvGFIP714nrBiHzkXRh1A0lo-OCg2Se8HbrGeESZhxahHAChJFU4rWU7JUXFFyDI-yDZQIhmHYH3EYTG2NnlhArObv5-ZNZ27vTsiONCop9MAyQpzTd2i1kq0ZkNg2w6Rf8VQ&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Interactive chart for MELI Dec 2026 2170.000 put (MELI261224P02170000) – analyse all of the data with a huge range of indicators.
- [MELI Jan 2027 1370.000 put (MELI270108P01370000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX1a5GZHsA9rE6wAUtu97GRX2_oYuWYiO3Fl28nUsKl7kOGPI7Uv9tEiRdxARtTpotrvMaRUqIIac9a_LO2g-OmCdBRo4bOm-4BwyASmgjBKyC6zS2Rts_-4_oJRYBGYb5D8Xguj3Uif5eMx1aJA&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest MELI Jan 2027 1370.000 put (MELI270108P01370000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Jan 2027 1120.000 put (MELI270108P01120000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXmeKvhkyZhNKkyB2Yu-R14n7BOq3SZIVTFOi8ZrJPR949bDXqzdULQsxv_dCEKD7Nov4Olpvih_3_oDuEZt351XCvB30Mlwa-mhUYezbQKAB-W4PpaEkTNvY9kaUlcBhqJONrWgNj9o7UqnkU6lsJpzGtZg&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for MELI Jan 2027 1120.000 put (MELI270108P01120000), analyze all the data with a huge range of indicators.
- [MELI Jan 2027 1425.000 put (MELI270108P01425000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXT4EHEWpU5jsMCmt2CNjipY7OivA92wU5xxnRCz1jxrMd06vUP_4A_Y0PdYi2KAtBAKp81qSCOiFppEPwlV6LYCtZIcU0cE0Pn2xs96PqA9r3KT_QExaginVVKN5yOY_2My251uX_w7Tb2Zlgk2H-fz_4FA&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Interactive chart for MELI Jan 2027 1425.000 put (MELI270108P01425000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1625.000 call (MELI261224C01625000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXED_Ic6RzDDyZX6jiqeg0TKdz8FnkbMrxe4x3veqgLCRva0rZnXlB84KbLXf8AuMv7ab-j5OyHkG3d8wGKO2sVpXKw6q7M0m9E3abv9Ed3_oHWo0ko2ID76SX2HjbLVYMklTtq9W0BGse3z12BA&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Find the latest MELI Dec 2026 1625.000 call (MELI261224C01625000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1625.000 call (MELI261224C01625000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXY-4m1An06rqbjxZUlZjbQ8c8-bv75EydnBR9Ds6ZZowGoislhTGsXIG3buAmHaW5qgDeLbGsCOXZGfdFZGX8455PrU0rHvvyLiZ2SLBMe3ZdAINgQSYubLti_85o__9sUPOxaM5j6YOyQbXtGGRqIEmToQ&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1625.000 call (MELI261224C01625000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1460.000 call (MELI261211C01460000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX7ZoupgtlO_MlKHoAy7816vPrG5Y_CfTbCCxfU0LYKvEMHyvTLTMZBQsjV0J5hcW0pVuepbaCT3h-JZTE1VZJpwoBxJUXNJ-BbaKEtwV8S8dFI_ssOsZPlGEZe6LqwKu9ULKiZRICaAZSmE6oTg&gsessionid=PGn5GYtiIHfK1sCy94KIS7mUMBnyISYHpbJGFSTfoX4k1kT8ABplng)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest MELI Dec 2026 1460.000 call (MELI261211C01460000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 1,542.00 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 1,503.54 (+2.6%), 50d 1,674.48 (-7.9%), 200d 1,753.23 (-12.0%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD -62.505 vs signal -81.310 (histogram 18.805)
Returns: 1d +0.6% | 5d +13.8% | 1m -7.1% | 3m -20.4%
52-week range: 1,355.00 - 2,295.00 (now 19.9% of the way up)
Volatility: ATR(14) 62.22 (4.0% of price) | annualised 20d 61.0%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.40</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 78.17B
Valuation: trailing P/E 41.36 | forward P/E 29.11 | P/B 9.53 | PEG 0.74
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
Next earnings: 2026-11-04
```

</details>

<details><summary><b>What this fund holds</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.40</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 8% | 2026-06-30 beat by 4% | 2026-03-31 missed by 7% | 2025-12-31 missed by 6%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,152.76 (+39.6% vs last close), range 1,600.00 - 2,700.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 3,535,594 shares
Distinct insiders: 1 buying, 0 selling
Open-market purchases — insiders spending their own money:
  - 2026-06-11 MELAMUD MARCELO (Officer): 124 shares, 200.00K
(4 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

_Not available today._

</details>

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML reports transactions under its current share buyback program](https://finance.yahoo.com/markets/stocks/articles/asml-reports-transactions-under-current-130000798.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  ASML reports transactions under its current share buyback program VELDHOVEN, the Netherlands – ASML Holding N.V. (ASML) reports the following transactions,...
- [ASML’s 2028 Sales Face 10% Cut Under Match Act, JPMorgan Says](https://www.bloomberg.com/news/articles/2026-11-30/asml-s-2028-sales-face-10-cut-under-match-act-jpmorgan-says)  
  <sub>Bloomberg.com, 2 hours ago</sub>  
  ASML Holding NV revenue in 2028 could be around 10% lower than projected if proposed US restrictions on exporting chipmaking equipment to China come into...
- [ASML can expect pressure on profits due to the MATCH Act](https://www.google.com/goto?url=CAESqwEBxCJF1zwdNGa873RH0yZt-dMXx4Ua4hGooYD3m72XbSUnOEpjbRLA9qlPIt7WGF8XZXJsrFIN86_1LgDtqB5WNbtkMLBtJLClsTs2x795O8if2if77X0qKfaWm-Y0mL9llbBeVmm2X3m9eHP-O9BxuHn-IFtkUgHPkYBZyhdomxtAXBrti4aGlMk_dKS-vpn9RSRlNDxfJ9mXAglGlrHXpgcZA_KSMJm4hSg&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>Techzine Global, 1 hour ago</sub>  
  ASML can expect earnings per share to decline by about 12 percent in 2028. This is due to the export restrictions the U.S. government plans to impose.
- [ASML takes advantage of memory crunch as EUV tools remain critical: JPM](https://www.google.com/goto?url=CAESpwEBxCJF1-X62Gj9XSEHM7deWWkqMnODSZF7HdsoykAs9sZroUADIiUHTy_0K-axSLJiPQ8K9kK7Kg9e-bu1fZNPmFHSCa0gVwHVc8Rs81VuZum6ScHWZSuk6i2eIFNWiInrop7V7AawKMY5qHXRIpIycUC2Yo9NfMKHh55DgvKC9CKJdsdF0rfCgpaQ4tC8SW2nO6G4gBnEehxPs9z8gd9_osA5yrunWg&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>Seeking Alpha, 37 minutes ago</sub>  
  J.P. Morgan names ASML its top European hardware pick, reiterating Overweight and a €2100 target as EUV shipments add capacity amid AI demand.
- [ASML stock rating reiterated by JPMorgan on MATCH Act impact, AI demand](https://www.google.com/goto?url=CAESvgEBxCJF12XUNm1dpcD30UdXE2qmBPvWno95ZDljqsU8Lf3uqOrIGQPAagPNi-BOE-OpRIDhzsWEsnDdwcvTLJ2o6jhGl8CiHbc_JNJFUHoys35XS9Kzr2tAOJe9kkvO0e0OJtoBIU_Y-vNkoHBdZeIeIA1h7scn9DCWieflv_b6ZGQmyidbuDs50svxCpdEynJGe_f8vwuG5TnKqFsjc875ulMlxcl1EWZZEudA9A_ANZ2sVF-7roP87b6bapho&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>Investing.com, 7 hours ago</sub>  
  Investing.com - JPMorgan reiterated its Overweight rating and €2,100 price target on ASML Holding NV (NASDAQ:ASML), citing limited earnings impact from...
- [Not the Obvious AI Names. 2 Chip Stocks I'd Buy and Hold Through 2030.](https://www.google.com/goto?url=CAESqQEBxCJF1ylCqrIyJhqgOnL9qZUDYgO1hMuZnkOVd92BnlL3xrqPO4amGh_bbZ7VEkIv_pHF3iFNxLszL14fvJWbdhsBKB0TehRZgUV5g5KLhgDJz0PIcXpzYHR-28q2xyN7Zm61WB26flcI1uabOK_GkYuLO1Grn3JX47fd9e0XvFdFo664Nf1Q1_Ofbm5F1uQ3Qni3jGGydb-GNCV3Rq2HUr-IS8e3nmxj&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>The Motley Fool, 2 hours ago</sub>  
  The companies designing AI chips may end up competing with each other, but these two supply all of them.
- [ASML: The Company's Monopoly Is Under Threat (NASDAQ:ASML)](https://www.google.com/goto?url=CAESpwEBxCJF1wLEtG86ymXAcNRrGjbuN2XjzK7GsuDhRQAra6bL3bpHG_en-i5Wjc6iskUepVoYSzWxhTqtTD04csiX_JWkAJIAlDOsdNH_tP4nPdnkO3OuiApttjPPNadCqfC87vbNXKdr1YkRtFiVUR3sllQw0xxc0Z7MLqnX3t2-bWNE0pviqRUBY2Gaxszab_a7eOrjCxoGBsAhrQPhJ6IH-vIeXh9qdw&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>Seeking Alpha, 46 minutes ago</sub>  
  Analyst rates ASML Holding a Sell: its $952.87-per-share model value leaves further downside possible as peak margins threaten its premium.
- [ASML's Cash Generation Strengthens, But is the Growth Sustainable?](https://www.google.com/goto?url=CAESlAEBxCJF1_GVuAxBMyprJ41akUyac-pX1y6HQ0aiAzLdsc1cweojkU8xBY1_JMz5a-VhMAMzOTpN-b7vgDyaE9puIMH_YZfKrPQXCzrlUvHuqU0wS-z1TD5jB70QfuJ9XTmb_ReBhPVdquz4-F3IspFEO2yhIeljfEPSizh8fS1boKhW1UxStskpRsWtmza4qoKXa2vM&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  ASML's operating cash flow surges to EUR11.8 billion, but heavy reliance on working-capital benefits raises questions about the sustainability of its cash...
- [ASML Jan 2029 1670.000 call (ASML290119C01670000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXfAi-m6m9r6LF5x_T7_lP5u-7pPQKL3IlyKpLFi0eHPE6JgGgwJ8EFzRQT2VS8VzrcTnlUsbQKE5NDiZPzHvw0Cyf-amxKk39SQlBN4weVQILMVgClgN5JEB2Sf91-a6ETgcTEowvF5C4J6nbn9j4WKvWuw&gsessionid=tLg5rJCEmg833_eV15gIdUu9Ru_SRdih3aHsUm99ZL3KUJHXiyTWUQ)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Interactive chart for ASML Jan 2029 1670.000 call (ASML290119C01670000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,338.09 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 1,419.91 (-5.8%), 50d 1,596.91 (-16.2%), 200d 1,599.44 (-16.3%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -78.125 vs signal -75.344 (histogram -2.781)
Returns: 1d +0.9% | 5d +5.7% | 1m -20.1% | 3m -21.1%
52-week range: 1,015.43 - 1,989.44 (now 33.1% of the way up)
Volatility: ATR(14) 69.13 (5.2% of price) | annualised 20d 70.2%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 515.72B
Valuation: trailing P/E 32.36 | forward P/E 20.92 | P/B 1,148.95 | PEG 0.73
Profitability: profit margin 34.1% | operating margin 38.6% | ROE 65.6%
Growth (YoY): revenue +55.2% | earnings +135.9%
Balance sheet: debt/equity 8.9% | free cash flow 10.37B
Risk: beta 1.33 | short interest 0.4% of float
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
Price target: mean 2,119.89 (+58.4% vs last close), range 842.65 - 2,843.99
Recent rating changes:
  - 2026-10-15 JP Morgan: main, Overweight -> Overweight
  - 2026-07-16 JP Morgan: main, Overweight -> Overweight
  - 2026-07-16 Wells Fargo: main, Overweight -> Overweight
  - 2026-07-16 RBC Capital: main, Outperform -> Outperform
  - 2026-07-14 RBC Capital: main, Outperform -> Outperform
  - 2026-07-06 Bernstein: main, Outperform -> Outperform
Institutional ownership: 19.9%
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

- [Caterpillar Stock: Is CAT Underperforming the Industrials Sector?](https://www.barchart.com/story/news/9054587/caterpillar-stock-is-cat-underperforming-the-industrials-sector)  
  <sub>Barchart.com, 2 hours ago</sub>  
  Caterpillar Inc. (CAT), headquartered in Irving, Texas, is a global manufacturer of construction and mining equipment, engines, industrial gas turbines,...
- [CAT Feb 2027 740.000 put (CAT270219P00740000) interactive stock chart](https://uk.finance.yahoo.com/quote/CAT270219P00740000/chart/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Interactive chart for CAT Feb 2027 740.000 put (CAT270219P00740000) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 705.000 call (CAT261204C00705000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXUgNAemeWoggWbOkkatP06EjiTRCFLbV_amBVivMc3rT895ZfxL9BQvHj53EulzTGJNs2wagNa8iFh-GMs6THj6dcEBmsfkz-VKHNxO3bPGdDoV680QsyDK3Sl9mzWBhFRTo16iDDKI54bxJF&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest CAT Dec 2026 705.000 call (CAT261204C00705000) stock quote, history, news and other vital information to help you with your stock trading...
- [Does Record Order Backlog Change The Bull Case For Caterpillar Stock (CAT)?](https://www.google.com/goto?url=CAESwAEBxCJF11XsuNKt3mSad1Kuc4v-W8NXxGVdsqAMfchKR5osl3piX5cTVRyHgnP52ZpFGd6sVpgpJifcf41widX4Kg-MoKNUEGhHnr3-0WXW1geUd409yYk4O3L0n-xco6LjJj_qk2mH98WaRCP2VPQrNPYIqy_5PSJLpRQnVqSLxy2BjbMK48cKNYXnst-DRQSI69V2C8YcnMKMFX-LDPB_kV_BbgwLtetLEsCaQ2RISoX7q09jAwNnJkfOPK84Q5c&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  Caterpillar made collision warning and mitigation technology standard on most new construction machines in 2027 and reported higher Q3 2026 adjusted...
- [CAT Dec 2026 515.000 call (CAT261224C00515000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXjTulBFIvGf_Eef1NmqLL_gN2yZ6XQdf1Ld0alI1DgiznR7WoXVcnnmBVguhLNNF_W3a2c2NzdQfv0-5eVn3aWmbOa1tOSaoiMlGr1Cu-Qv7TbcVALFszb4Gt4OmUvVTae2qXf1I7KpVP27YBF-Z4CfKF&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for CAT Dec 2026 515.000 call (CAT261224C00515000) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 530.000 put (CAT261231P00530000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXmpWt3yafk-hhcCCmzr9eblqoohYT5oiKf2R67fqUIlDlgNeInAexuKksro1bjO48KBjcQqbhCP_tvEacZOR4uT4oPDfVq0YErD_ZoFatieex0oW5Jn2KGzHrMLIKnQgr9L3QsUxSj0jBMbXYhXArtc1m&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for CAT Dec 2026 530.000 put (CAT261231P00530000) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 442.500 put (CAT261204P00442500) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXoEDhdec1FTRWhLB4ux8URW41G3MQzecbkxeEKA_SUGxAz7Niqa8De08H8C5WUhrIMUdfLfq2KX-j46uCz7avT5x9Zr72Hj4y33XnftP1EFkaIfRILWMHERW3RtBGOJLs9-FPjcVypr92lX3LMTVHUsog&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Interactive chart for CAT Dec 2026 442.500 put (CAT261204P00442500) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 945.000 call (CAT261204C00945000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXjbniTu1_elxXT6YlK1rb5LU5vN9LwS6Hj74B0BrynWnHgsW8g5TEBffh9e9CD2mvAnCgiVe3Y77-Q5J44PoX4exaQFtEIPAXmzRSwpJksEv4E6hq8HL55dqWDGAypZ0lSoW41xt05mCVCq3qa2l5h85d&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 945.000 call (CAT261204C00945000), analyze all the data with a huge range of indicators.
- [CAT Nov 2026 645.000 call (CAT261127C00645000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXxVvEjqgs-eKZDRG1qtInRJzVnScxl-YFlXDBOPReyfHsp1W6oHYuZe1Z_iUm2orypr0DH1-bpFmk0fgtcdw2jTxMiQrPQqzf8K1I6GiE_uK8OrEdAsrex9wOwb7wjTq0BuMvT1WKH2XTAoyWUuGPtT6K&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Interactive chart for CAT Nov 2026 645.000 call (CAT261127C00645000) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 562.500 put (CAT261204P00562500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX1EJsCWsH-_Fep1luOXq-dg_rfYQvRf9w7FcX6ha0FI86sXiB5JjfDaG0vpP-xQxND9vx0JTQJcN3Z7nmAYTrKWG976Ib4pM10qJUTDl4SMhZqyDSfH-jCO1ufgdwiG75iBMcrYfdnB99lXin&gsessionid=5pTAoi-ZyVr-MBkqeo0bt7GAIAx6OfemV7m9ox_xqgReHOROY1hb0w)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest CAT Dec 2026 562.500 put (CAT261204P00562500) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 576.13 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 572.44 (+0.6%), 50d 690.44 (-16.6%), 200d 799.19 (-27.9%); 50d below 200d
Momentum: RSI(14) 43.3 | MACD -38.277 vs signal -45.082 (histogram 6.804)
Returns: 1d +2.6% | 5d +12.9% | 1m -11.0% | 3m -27.8%
52-week range: 510.45 - 1,064.90 (now 11.8% of the way up)
Volatility: ATR(14) 28.40 (4.9% of price) | annualised 20d 60.7%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 263.63B
Valuation: trailing P/E 21.88 | forward P/E 17.90 | P/B 12.27 | PEG 0.96
Profitability: profit margin 15.2% | operating margin 18.8% | ROE 56.1%
Growth (YoY): revenue +17.3% | earnings +46.1%
Balance sheet: debt/equity 210.4% | free cash flow 3.97B
Risk: beta 1.64 | short interest 2.5% of float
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
Price target: mean 807.26 (+40.1% vs last close), range 575.00 - 1,027.00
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
(9 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Weekly Recap: Five-year TKMS contract and quantum technology R&D deal](https://www.tradingview.com/news/tradingview:c7a13c4ed25cc:0-weekly-recap-five-year-tkms-contract-and-quantum-technology-r-d-deal/)  
  <sub>TradingView, 4 hours ago</sub>  
  Elbit Systems Ltd (NASDAQ:ESLT) won a five-year contract from TKMS to supply Aqua Marine electronic warfare suites for Germany's F-128 frigates.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 695.26 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 698.23 (-0.4%), 50d 714.57 (-2.7%), 200d 785.22 (-11.5%); 50d below 200d
Momentum: RSI(14) 48.5 | MACD -14.221 vs signal -12.455 (histogram -1.766)
Returns: 1d +1.4% | 5d +6.0% | 1m -13.9% | 3m -0.8%
52-week range: 454.95 - 1,014.33 (now 43.0% of the way up)
Volatility: ATR(14) 25.85 (3.7% of price) | annualised 20d 62.7%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 32.59B
Valuation: trailing P/E 49.00 | forward P/E 34.13 | P/B 7.13 | PEG n/a
Profitability: profit margin 7.7% | operating margin 9.7% | ROE 15.8%
Growth (YoY): revenue +17.2% | earnings +32.1%
Balance sheet: debt/equity 22.6% | free cash flow 362.77M
Risk: beta -0.40 | short interest 0.9% of float
Next earnings: 2026-11-17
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
Consensus: hold (mean 2.67 on a 1=strong buy to 5=strong sell scale, 6 analysts)
Ratings: 0 strong buy, 1 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 837.33 (+20.4% vs last close), range 739.00 - 935.00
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
Net: +0 shares | insiders hold 19,308,776 shares
Distinct insiders: 0 buying, 0 selling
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

- [Malaysia's stock exchange targeting around $903b in total equity market cap by 2030, Money News](https://www.asiaone.com/money/malaysias-stock-exchange-targeting-around-903b-total-equity-market-cap-2030)  
  <sub>AsiaOne.com, 7 hours ago</sub>  
  KUALA LUMPUR — Malaysia's stock exchange operator said on Monday (Nov 30) it was aiming to raise the total capitalisation of the country's equity market to...
- [HDB Financial Services allots ₹3,000 crore NCDs at 8.61% coupon](https://scanx.trade/stock-market-news/debt-markets/hdb-financial-services-allots-ncds-worth-3-000-crore-8-6076/57570024)  
  <sub>scanx.trade, 6 hours ago</sub>  
  Allotted 30000 secured NCDs worth ₹3000 crore on private placement basis. Tranche 1: ₹100 crore at 8.6076% coupon, maturing January 4, 2032.
- [Foreign investors recorded record net selling, experts expect a reversal thanks to reforms and FDI.](https://www.google.com/goto?url=CAESoQEBxCJF17HO1XN3LRM3lBeknBb2YXr7W9IHNiq4uPlJd5YZmqj3PYKUShG23DmYCAJO8ezO-oABGcrtXOhQVgJqXUOCXUCorvsxU0g5IXTsnKZ1ie23p-CUDXtI7LEZ5hE0-Ry1eIfPm7iC3VWg_TSJbDkjWu1JTi4GlvOru3Lhv--Ml-TArqqf6prlexfrZnE1WBnjenHyJeT6qLpkDbkldQ&gsessionid=ja8rWNhIuLZgvyWQd0NFwKXXEDBEXCb35ApSlNlJO2KwyPJpaSX5QA)  
  <sub>Vietnam.vn, 12 hours ago</sub>  
  Foreign investors sold a net of nearly 9065 billion VND in the second half of November, bringing the net outflow from HoSE since the beginning of the year...
- [HDFC Bank Share Price - Live NSE: HDFCBANK Stock Price & Chart](https://www.google.com/goto?url=CAEScAHEIkXXWCLXn6mS2Uo7X1lNUWmawPixKal8oui8FfKN6Q65c1KSSX2ZtiTHL6NEGilomJ1u2wQHrbMIrVr2V_ZxZvyOY7qOdjkF9EgM0wKx6Z6Fft9UAPXH_NOtL9h6gcrSslG7RCzOmdEdSV_kS14&gsessionid=ja8rWNhIuLZgvyWQd0NFwKXXEDBEXCb35ApSlNlJO2KwyPJpaSX5QA)  
  <sub>Upstox, 6 hours ago</sub>  
  Get HDFC BANK LTD share price, market statistics, corporate action, fundamental and technical analysis at Upstox. Start investing in HDFCBANK today!
- [HDB Financial Services NCD Allotment: Rs 300 Crore Private Placement](https://www.google.com/goto?url=CAESwQEBxCJF11xVp-05GYAc9FRNHGWdNPjZZA5XKOpMo7jT5ncBn2T2JQ-AXJfP2B3VbEZ4Lq7V4JV1bDRBma3CKPrhIh7jfDmCV1UDjE-Sfbjx7bUGmUjwvX31GnvZCYgQLMqQsz7dtS-oUnchiN2F9KAA-roH9gjAdSFW-BHidY14yPmZuwHZpGOAat83EgwIhOy5hJpjtvKfIbwwyRfG5o_Xm-pWQvkF4yQ8rCTcxSmV1ja7E0oozGdAzA6mQQhlW5JG&gsessionid=ja8rWNhIuLZgvyWQd0NFwKXXEDBEXCb35ApSlNlJO2KwyPJpaSX5QA)  
  <sub>Kalkine India, 7 hours ago</sub>  
  HDB Financial Services (NSE:HDBFS) allotted 30000 NCDs worth Rs 300 crore on 30 Nov 2026. Learn the key terms, tenures, and what this means for investors.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.75 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 26.10 (+10.1%), 50d 23.97 (+19.9%), 200d 25.12 (+14.4%); 50d below 200d
Momentum: RSI(14) 81.4 | MACD 1.337 vs signal 1.107 (histogram 0.230)
Returns: 1d +0.8% | 5d +4.9% | 1m +31.9% | 3m +26.7%
52-week range: 21.36 - 36.82 (now 47.8% of the way up)
Volatility: ATR(14) 0.66 (2.3% of price) | annualised 20d 27.0%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 147.91B
Valuation: trailing P/E 18.43 | forward P/E 20.76 | P/B 11.45 | PEG n/a
Profitability: profit margin 26.5% | operating margin 36.6% | ROE 11.0%
Growth (YoY): revenue +80.8% | earnings +21.3%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 0.39 | short interest 0.9% of float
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
Price target: mean 31.05 (+8.0% vs last close), range 26.20 - 33.00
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

<details><summary><b>News</b> — score n/a</summary>

- [JPM Dec 2026 230.000 put (JPM261204P00230000) interactive stock chart](https://uk.finance.yahoo.com/quote/JPM261204P00230000/chart/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Interactive chart for JPM Dec 2026 230.000 put (JPM261204P00230000) – analyse all of the data with a huge range of indicators.
- [JPMorgan Shares Trade at a Premium: Is the Valuation Justified?](https://www.zacks.com/stock/news/3037111/jpmorgan-shares-trade-at-a-premium-is-the-valuation-justified)  
  <sub>Zacks Investment Research, 2 hours ago</sub>  
  JPM's superior profitability, diversified revenues and capital strength support its premium valuation, but rising costs and slowing earnings growth weigh.
- [New Analyst Forecast: $JPM Given $390 Price Target](https://www.google.com/goto?url=CAESlQEBxCJF13O36SCFcSmmUtnb9osY29UZe_-PBsHbe1_iN-sJqfyiErcKGSX_w_rtkRANkK9AEBP4XmDWuULvmpN1VauXAylK4zURJt8FyFqmvnzEna3zPhkcymjwaMeojrBWZlVwHffYPRurs5FC4U6aNCmMIbU_-5wmjdZ2JvWLv0SZlnsKFAYBcsg9oYvjMwQSgRDb-w&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Quiver Quantitative, 2 hours ago</sub>  
  We just received data on a new analyst forecast for $JPM. Harry Bartlett from Rothschild & Co set a.
- [JPMorgan Chase & Co. (NYSE:JPM) Stock Rated Buy in New Coverage at Rothschild & Co Redburn](https://www.google.com/goto?url=CAESzgEBxCJF1zNPu0PHSrU7eOgj4FJl2tpJ57Y8LcvIYF4Or109SOJa3WDsjd5VAOB5pEb88NcuFPT3WjlvAI01wexSWl72uJvLwaJFlIGbMsaajp2hQh1PfE-h7Fivb643sXGMdi2iBlv5wiLjGNr3QT3NQkOW0o1siVf_t2-8kj_0r0OeCCn7ICqICWEnbOc867HZB7yqZ9IGXaJH1BBC6m2xBUBpa4nGM1Ys2UC8ZTqZ5R9_fMk2iW2RQuSOjMn9MekrAyQYFlnJ6cZ2eN5GMA&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>MarketBeat, 2 hours ago</sub>  
  Rothschild & Co Redburn started coverage on shares of JPMorgan Chase & Co. in a research note on Monday. They issued a "buy" rating and a $390.00 price...
- [JPM Dec 2026 210.000 put (JPM261204P00210000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXy7OtWo46fhNz8qhdcbaHo8w-DFD3viGojU-KCRe954I9g3VxjhhgzhdR2R99O6jBw4L1LwVitA_DZqq8CAF8d9BbGefV-ByWkrOSx-fB6Rl0pp4tnifLbTPvPANsy1SrnNTby3MJk4K03u8E1bPuFXhBGQ&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Interactive chart for JPM Dec 2026 210.000 put (JPM261204P00210000) – analyse all of the data with a huge range of indicators.
- [JPM Dec 2026 337.500 put (JPM261204P00337500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXC3PjraFRQvBvPg1_c0SMSSkCI08TfCnqvYZkSw795TRuARBvGKxb95UuskUeO9J9LbnOByWvkXUJJnpJ7iHA9rM68TWqz-TsfjIe7FNq1CLIAjGWIGj0OU1nQi6_gD7rFbvbIY2sPAg-0ROpuQ&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Yahoo Finance Australia, 8 hours ago</sub>  
  Find the latest JPM Dec 2026 337.500 put (JPM261204P00337500) stock quote, history, news and other vital information to help you with your stock trading and...
- [JPM Dec 2026 240.000 put (JPM261211P00240000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXlIFTz0espOmtBXPTmVgC2Ch-0ZvwqDvVKy09yDjNNB4zvlXT-Xy_Uuup_H_5Jg86_hky6xx6n16gbhyN-z0mFDt_a0Bbmwu8j8vFD_s3RoLh7LKpMAZu9YYLJvLE0gE8OyiVKaXg1hfnzMS-dg&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest JPM Dec 2026 240.000 put (JPM261211P00240000) stock quote, history, news and other vital information to help you with your stock trading and...
- [JPM Feb 2027 245.000 put (JPM270219P00245000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXti5jS9Qut5HMW2XB7czhgl-KeSQsITRY94Hvju3FAFVlRQdpJByChSm_rM2FU-7dBgaWb7IyK8fc9-W934sQe8I8ZyLBkpBAVcmF1eKb5FUnzBvQJtQuMX2CWkjHivA8Z-Y2wUi4UZxswsahnqk_tZ9rjg&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Yahoo Finance Australia, 8 hours ago</sub>  
  Interactive chart for JPM Feb 2027 245.000 put (JPM270219P00245000) – analyse all of the data with a huge range of indicators.
- [JPM Dec 2026 435.000 call (JPM261211C00435000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXVwidhiuf3x78853SmMKVWaTbi3wAG8yUqB56g2t1c9L-ayG_LRI7nCjPLfmB1WPLCCumeBtRDosVJITgKfjmlOYTv6RHIMj9m6Q7JCyrAjTasoqCdS5w6kSnvfW2WFVcxieYXT5IUeDXC80vL9uwfLRD5g&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for JPM Dec 2026 435.000 call (JPM261211C00435000) – analyse all of the data with a huge range of indicators.
- [JPM Dec 2026 245.000 put (JPM261204P00245000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXH12oep4ejEZRZjc1j8dCIkuFRJht1u7uccwYDQCV_q-ZGchhUOHc2ljmsV3YclnIo2tYJqtjKeb4gsAB-H21Wu3b1yIEOrGZEQ6xUeEUCyEc2Wwjiv3TV88PGtYOfr-ePhK-mMN923afSb3HQw&gsessionid=2Va1NC9C4a8-Bj4QNDcMVoZrQEGF24Mr3vaU22aF1XOZeRgJWZ6XOQ)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest JPM Dec 2026 245.000 put (JPM261204P00245000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 325.50 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 332.05 (-2.0%), 50d 334.32 (-2.6%), 200d 325.31 (+0.1%); 50d above 200d
Momentum: RSI(14) 45.6 | MACD -5.158 vs signal -4.017 (histogram -1.141)
Returns: 1d +0.8% | 5d +4.8% | 1m -5.3% | 3m -8.6%
52-week range: 282.84 - 365.18 (now 51.8% of the way up)
Volatility: ATR(14) 7.67 (2.4% of price) | annualised 20d 31.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 864.40B
Valuation: trailing P/E 13.39 | forward P/E 12.73 | P/B 2.46 | PEG 1.32
Profitability: profit margin 34.6% | operating margin 44.8% | ROE 18.0%
Growth (YoY): revenue +10.2% | earnings +9.9%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 1.02 | short interest 0.9% of float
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
Consensus: buy (mean 2.04 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 5 strong buy, 10 buy, 11 hold, 0 sell, 0 strong sell
Price target: mean 373.65 (+14.8% vs last close), range 312.00 - 425.00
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

- [Is Eli Lilly (LLY) Undervalued After Its Recent Deal Spree?](https://finance.yahoo.com/markets/stocks/articles/eli-lilly-lly-undervalued-recent-120934044.html)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Eli Lilly has delivered a very large 5 year return, and with the stock recently closing at US$1392.38 the real question now is whether that price is...
- [Eli Lilly & Co (NYSE:LLY): Dividend Quality and Growth for Dividend Investors](https://www.chartmill.com/news/LLY/Chartmill-59302-Eli-Lilly-Co-NYSELLY-Dividend-Quality-and-Growth-for-Dividend-Investors)  
  <sub>ChartMill, 3 hours ago</sub>  
  Eli Lilly clears ChartMill's Best Dividend Stocks screen with strong dividend growth, high profitability and solid health, despite a low 0.75% yield.
- [LLY Jun 2027 2020.000 put (LLY270617P02020000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXd6E_QqtsfCHObfO9nu2uWsxXhPKZ5VLDOBS0Mzr6NXohWhUKvNgC6JP_vRW_Rd-Enh4PiRs_xOOZTYJjOGQV7rGyfo8FuHxT2qxNafuMDIwtKMZXyGYazgBZh0CJlndfRBa3BZ0HUQluZEIy&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest LLY Jun 2027 2020.000 put (LLY270617P02020000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Dec 2026 1190.000 put (LLY261224P01190000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXX0dHJmEhDx2GbcAvAQq_LQtDMxQ_SdaCYHndVNJ79i6-VJsD1gZHfFzQpmALpLnLNPpa3IzmR21Ql33X6FGkfLOCnqxN4_usKXuglt6_vklXmrYOcSeruegQyIjVBMDEHSMb9xTyrKfwb5-EvbWtk5XwI&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for LLY Dec 2026 1190.000 put (LLY261224P01190000) – analyse all of the data with a huge range of indicators.
- [LLY Dec 2026 1085.000 put (LLY261231P01085000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXMZ3aBHx4OP_d6MTdoKB5oQA5frIvVhNmzbK6aqD2gpOmB92gFCQqldFvxXtXPxQ66yQ9_teMPrk5Dc6diTB4Zf1KEbLn9Ro2Tz9CSjFVqpR7pjtxHlbdCu5ofQ5bw3nKQBvkHq3mKtw6FemS&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest LLY Dec 2026 1085.000 put (LLY261231P01085000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Mar 2027 2140.000 call (LLY270319C02140000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXX0JvQeEjvCcXJOBzGVJhkSDz4wK0TSORA6AkpjiTyWt-aBSJAkRQDNaBYTCexmlp36WJUuG1wZpaScHv9ADTjwdpn_Kc011E_YnsGqvSHtZHwHuE7ggcD8ZEFpZ6hmU0YOYcXERobeWng7iupM0islJ5J&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for LLY Mar 2027 2140.000 call (LLY270319C02140000) – analyse all of the data with a huge range of indicators.
- [LLY Jun 2028 2160.000 call (LLY280616C02160000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXvw4ljfx9RaKQU8WuRC2YWF3O2roczgpiWYt-x4-uVBulWXt5Vs_E_GooMltkAwOD-4rMowTPUh0_NGmgc43pyUKB0SqdF1hOH033WKrcT-l90ZP63hMScF88gYv_EKxM1sy8QgBNg7g1CZYvHkb7uFgJ&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for LLY Jun 2028 2160.000 call (LLY280616C02160000) – analyse all of the data with a huge range of indicators.
- [LLY261224C01295000 Interactive Stock Chart | LLY Dec 2026 1295.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXX8QARQ7Nm4jiC4oF-V0Pbe68dfhVeszNpWOaYtBIzG2hdNptj0W6OcGXg8vJ2_YWkQiH2X6gNjCgXWnEfS90u1qXsDxfGXdPIGSNz6l6wiXkrAc5LPamhqQtYPmjBzdZ1qPPQ-fsqx2g&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [LLY270617P01900000 Interactive Stock Chart | LLY Jun 2027 1900.000 put Stock](https://www.google.com/goto?url=CAESbQHEIkXX_G4Hy6B4L09gufXtoBr3ucbIlctPKcK1nMb92Cr1iw2OustL5_gaUtcuW9UrAP2WK62EM2YDmdAsrJ0b2WErcZgQvFIAlomJJ6GQ1ELSZtt9m-v4zmE7Y5bFrDNG8C8JBi5QBfoQmb4&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [LLY Jun 2027 1900.000 put (LLY270617P01900000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXVbR8NfyQW8OiC08yJoApdt_hnoily8dhv0HkKiBRPFYiD-B8W9Ci-rf3MRbEL279c9wp_fxKbXDXzlGcsK8ahxbwHGa97HBfMjMbwH8e5hcJBQv8riZz9CqTbTEJhhBIFgHbif4Ce4C13pW9&gsessionid=2l07tZV25zxnAJZ3ehjTIlMjvHrYCTRI3D1C8ljou5lis0PorfviQQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest LLY Jun 2027 1900.000 put (LLY270617P01900000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,392.72 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 1,399.36 (-0.5%), 50d 1,291.56 (+7.8%), 200d 1,126.74 (+23.6%); 50d above 200d
Momentum: RSI(14) 56.3 | MACD 24.137 vs signal 33.056 (histogram -8.919)
Returns: 1d +0.0% | 5d +3.4% | 1m +1.4% | 3m +20.4%
52-week range: 851.21 - 1,443.50 (now 91.4% of the way up)
Volatility: ATR(14) 39.94 (2.9% of price) | annualised 20d 28.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.24T
Valuation: trailing P/E 45.20 | forward P/E 27.27 | P/B 30.82 | PEG 1.25
Profitability: profit margin 31.9% | operating margin 51.3% | ROE 86.0%
Growth (YoY): revenue +38.6% | earnings +16.3%
Balance sheet: debt/equity 122.9% | free cash flow 9.34B
Risk: beta 0.39 | short interest 0.8% of float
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
Consensus: buy (mean 1.65 on a 1=strong buy to 5=strong sell scale, 29 analysts)
Ratings: 5 strong buy, 20 buy, 4 hold, 1 sell, 1 strong sell
Price target: mean 1,479.37 (+6.2% vs last close), range 940.00 - 1,700.00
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
Last 180 days: bought 39,858 shares in 43 transaction(s) | sold 297,387 shares in 8
Net: -257,529 shares (-13.0% of insider holdings) | insiders hold 1,728,045 shares
Distinct insiders: 0 buying, 4 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-02 HAKIM ANAT (General Counsel): 5,000 shares, 7.01M
  - 2026-08-17 JONSSON PATRIK (Officer): 6,500 shares, 7.64M
  - 2026-08-10 ZAKROWSKI DONALD A (Officer): 2,000 shares, 2.37M
  - 2026-08-07 HAKIM ANAT (General Counsel): 5,000 shares, 5.95M
(43 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Nvidia Gets Another Trump Boost. The Stock Falls.](https://www.barrons.com/articles/nvidia-stock-price-trump-huang-ab0adb26)  
  <sub>Barron's, 1 hour ago</sub>  
  Having the world's most powerful man as a fan is normally good news for a stock but it doesn't seem to be doing much for Nvidia · NVDA.
- [NVDA Stock: Cathie Wood Sees 25% Five-Year Returns, CEO Jensen Huang Faces Congress In High-Stakes AI Week](https://finance.yahoo.com/markets/stocks/articles/nvda-stock-cathie-wood-sees-043724803.html)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  Nvidia Corp. (NVDA) will face Congress this week to answer questions regarding its dealings with a suspected Chinese spy and whether company or national...
- [Nvidia Could Have a Record Year in 2027. That Doesn’t Mean NVDA Stock Will.](https://www.google.com/goto?url=CAESsAEBxCJF12tADERVL2Fr0hKSBypvJdPy7nrQFUtpnthi8IKAjExjcYzJJHqNBu1OytzPcPDWzFLW4F0jLQSWjrnF2r7g3iwcTX05JPeT00ARVj1PpD6xZ-UWvq_MAF-zQpYmFNI84XNIRBfubEY4o1Y4CGBnBShsnC1E7NO5MgSbiSBX2d4U_NmFibKvnCst1p6knixrtiXQtP-AP2-o6s1eNp7tq2lHc6DlKwsDcCn5sA&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>Barchart.com, 2 hours ago</sub>  
  It would be difficult to overstate Jensen Huang's importance to Nvidia (NVDA), so it wasn't much of a surprise that shares of the semiconductor company...
- [Why Nvidia's Stock Is Still Struggling Even After Jensen Huang's Return](https://www.google.com/goto?url=CAESrgEBxCJF1zMZRKSGlYwkmKWTk7dTx2RT4433ZjAD6lVk-4S8WsI_xBC4Yu4SbNNP7MtH0102g9XFxmh_4DZOvC0pZ7kYsf5G9ntaGPr3aSk7MPG5DOOXnVW2nQBbXfZUQIP5TKQG3akKEJImjv9yYvLmW-NKnlTuGm489C17nW5-Iz2mjWJoJrO9XZYG-9jMeF7LZlxDTwtZhaaRWNg0xEwSxBfTvGONyb7kZDTcUF4&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>The Motley Fool, 3 hours ago</sub>  
  Shares of Nvidia (NVDA +0.80%) spiked on the news of Jensen Huang's reinstatement as CEO last week. While it was a large single-day spike, with the stock...
- [Nvidia stock is dancing around $150. What should investors make of it?](https://www.google.com/goto?url=CAESoQEBxCJF11Fy7O2D4pO2Npi3y2e0DSpbZBpSxq-GexbpbDin7yH99Ib0wNdTKpZuFnWQ86ajXefvPPA-dG6pCVTAuNrlNUBNvt8WF5YC3jPTaOJAyBCFB00sFA0rQpZZBtM-JSWIjlWrbZ3EWlShtPCiAZ8AbTD8jeo76aN9oc2haEw8CjUdE_YoV7UiViZuoN0ylpy4oFMwFgTcA7_xNKWTNA&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>investingLive, 12 hours ago</sub>  
  Nvidia opened higher overnight before returning towards $150. An analysis of NVDA price action, Friday's buying activity and the longer-term AI spending...
- [Stocks rally in risk-heavy week, Nvidia back in spotlight](https://www.google.com/goto?url=CAESiQEBxCJF1y5fvIHhlPJ5UPk5FZb6H5wYdAjsEjazd0Pg3g3y0PcORmKe0jWcGgDEDOafLub6O70MgVFGoS8F05WE45BTwg406G1Je2m8aq4mpE5pyj3ENjoKRo6tvDgok_53ai9o9Omo_LMb5jRku24qWznWdgNjZZoe_0F40TeC4kDkSMhN4lvtEg&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>Reuters, 14 hours ago</sub>  
  Summary; Companies. MSCI All-World index up 0.5%, but heads for 3.5% November drop; Nvidia CEO Jensen Huang meets lawmakers on Tuesday before Senate Banking...
- [Nvidia Stock Edges Lower Ahead of Jensen Huang’s Congressional Hearings](https://www.google.com/goto?url=CAEStwEBxCJF16JEBdpbG0T21lFOtNt2hYJZ9jvob08IuFEf12OPudO0DXivqgsXoZD6ll7xqkzY_H0hJFKQf33oNh1GHhmXwkGdBFhqdlQDc4zSugzOvY3yxtw0K_oUi38LCoxSLw_TcgvZXky0dM6CU8kYWMrt2vRt6tMv8lrHghcDyEVWkJ-3RRbyIb-1Jwc-p3onqUUEhGkh9tkpm80k1-7outWZNVy-R0ayyrF-rdUhkztXCxDTz18&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>Benzinga, 1 hour ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock declined more than 2% in Monday's premarket trading as investors weighed congressional scrutiny, tightening U.S....
- [Nvidia: A 15x Forward PE Makes This Stock A No Brainer Despite The Noise (NASDAQ:NVDA)](https://www.google.com/goto?url=CAESnwEBxCJF1zREGb6Z49UyfLKYGlkFxwrHhtXv8DqKYrPuJUUlvAYRaVRG6et71GcVRbmbtDKG5wSNM1N1KjormELKw3k_bTITjYG-cOT7ZuWbFCpObXDpRqTKT7rnXOz-S4X2NcBE1H5zPD3dBQbzQSuJtE_CbPkCWufSegnAhroAncBmt1ErsTVTVcJo4a5bPrq3PXJ97wmViKSGanInKJw&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  NVIDIA Corporation is a Strong Buy: record results and an improved outlook contrast with a stock still well below its October highs. NVDA's Data Center...
- [Trump Says Losing Jensen Huang Would Be Like Taking Babe Ruth Off the Yankees](https://www.google.com/goto?url=CAEStQEBxCJF13nxa68xc4CzuDRImVhsBqVBPozTnDzroeYzQIWtonxD9XW7UCc7cf9n93Su7Y9aV3QVBDYKR7NrBti8ZuNFly2d6ZveAkYptrWf2LfApcJwNtzPcn0YQdu29kdO3r5nSlKfoTz4Z2da0dPGRDfJP6Q215EJjdkS-LdQnKWdqK_cC61gmsQTOXV0fjd0Craw_XabcrZUERDoWTwD1arACMY9yyPyPaJK5g2BTGQMKwp_&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  NVIDIA (NVDA) shares fell 26% in November, on pace for their worst month since April 2022, despite a 20% rebound in the holiday-shortened week.
- [Nvidia Soared on Monday, but Micron Could Outperform It in 2027](https://www.google.com/goto?url=CAES0AEBxCJF11tlMRj435M5MRTTCyyJ_Ca6yJ0hEJdmp5gbWCbTIf7m1bFbBTbH-jU2EZt2tQyXemlC_s6xwN8wYLBGBecqoVIOLYrwGWoYRQc2lcSL21Lq7KO1Xy_9uaFlCj1lTayUMj3yD_-fxmdEChl8iEYtJgRldTXoVZNpzN0OYZB4_HgqOe374fjUoZeNp7f0zBF1wr8j4ZOr4SUD2OKT8qdfz-tCYDfqNWWPsvVJmn1CWbk8xKNN9MLVlemoxtKxtWDWDC031yoh5mLOt0pY&gsessionid=aX2TkCR6OrdgqQOZ3RsO4Qi_8pO56aieX78KPVa6T3wBUH6VcuRzXg)  
  <sub>The Globe and Mail, 36 minutes ago</sub>  
  Nvidia (NASDAQ:NVDA) stock may have had an excellent day last Monday after CEO Jensen Huang was reinstated to his prior position. But going forward, I think...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 147.89 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 166.48 (-11.2%), 50d 200.79 (-26.3%), 200d 202.48 (-27.0%); 50d below 200d
Momentum: RSI(14) 37.2 | MACD -15.942 vs signal -16.203 (histogram 0.261)
Returns: 1d -1.7% | 5d +17.8% | 1m -30.8% | 3m -33.0%
52-week range: 125.53 - 239.24 (now 19.7% of the way up)
Volatility: ATR(14) 12.23 (8.3% of price) | annualised 20d 137.9%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.57T
Valuation: trailing P/E 15.76 | forward P/E 8.90 | P/B 13.37 | PEG 0.15
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.3% | free cash flow 99.24B
Risk: beta 2.25 | short interest 1.3% of float
Next earnings: 2026-11-17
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
Consensus: buy (mean 1.67 on a 1=strong buy to 5=strong sell scale, 59 analysts)
Ratings: 10 strong buy, 39 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 242.43 (+63.9% vs last close), range 130.00 - 425.00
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
Last 180 days: bought 2,613,243 shares in 18 transaction(s) | sold 6,227,700 shares in 9
Net: -3,614,457 shares (-0.4% of insider holdings) | insiders hold 972,918,080 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
  - 2026-09-04 STEVENS MARK A (Director): 1,022,239 shares, 235.64M
(18 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [P&G upgraded to Buy at TD Securities on stronger U.S. sales momentum (PG:NYSE)](https://seekingalpha.com/news/4677313-pg-upgraded-to-buy-at-td-securities-on-stronger-us-sales-momentum?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 35 minutes ago</sub>  
  TD Securities upgraded Procter & Gamble (PG) to Buy from Hold, raising its price target to $193 from $180, citing improving U.S. market share trends and...
- [This Procter & Gamble Analyst Turns Bullish; Here Are Top 5 Upgrades For Monday](https://www.benzinga.com/analyst-stock-ratings/upgrades/26/11/63696739/this-procter-here-are-top-5-upgrades-for-monday)  
  <sub>Benzinga, 2 hours ago</sub>  
  Analysts upgraded GMED, PG, SNY, TSLA and VSAT, raising price targets for GMED, PG, TSLA and VSAT.
- [PG&E (PCG) at Under 8 Times Its 2027 Earnings Outlook: Bargain or Wildfire Value Trap?](https://www.google.com/goto?url=CAESjQEBxCJF118pDt-wu6Q9gWdjqucLjuiuIvZKsp_zT-ctZzAcb9I0vKtJEK875iMv996iHEaIBWIC5yo_sDFgHRyotamEfjD6_orN_KuXfu8gvPa9iupP920oyMQLttnocNiYkwukPUInI7rQM_rt8EZMtIBnjoSNg7BY6btzA_3q4xCqdIv23nQGIE7kXfI&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  We recently published David Einhorn Stock Portfolio: Top 10 Stock Picks for 2027. PG&E Corporation (NYSE:PCG) ranked sixth on the list.
- [Wall Street Sees Another Rate Hike Coming: 3 Passive Income Dividend Stocks Built to Handle It](https://www.google.com/goto?url=CAESxgEBxCJF1-mVTB-2-ifJna7cd6HYLeZWySF0mQDPqamYevkNQOtRs7bjc0GTQ4ZgKHrZxTiiVaFhi1Cb0_vDDlJ8b6gfCMZcJga9G3Ivk4DPuR8-8bmPEuqmKsaDIUB0I_YcnLfRRBbr1zGsuYb9S6nn-9pjE9RaJMXBLLot7J1GKqID0IZWHkXiK49PgHZYfCZJfEUjzEAyn9NXzVu0tDTROHz9t78M1B7oClFiVifFC0Nj1qlF95GYzbefLwNai8qa_Yq77Lk&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  JPMorgan and Johnson & Johnson anchor rate-hike defense: JPMorgan pays out only 25% of earnings, while J&J's AAA credit shields it from rising borrowing...
- [Why is Procter & Gamble stock gaining today?](https://www.google.com/goto?url=CAESpAEBxCJF113HBy9UuEPLaiSczRugLZvCYwQ2dlUenzqm7l1Jb49u4fxdDYUSvqwL6h57foJgukn87cWBMQo_gM2SDEBPUpKlK1j-nzkTttWPuONLY_7okW4eeq8KGGQbftASOvD8NuGpMQZK6_HOu0tIQMbhah8vBFczoY3wIB-Y7LuLTqxk-JV9CPTJA7zMAzR2IvXKPcLj8nS9IAda-c7ShQVMhw&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>Investing.com, 4 hours ago</sub>  
  Investing.com -- Procter & Gamble stock edged 0.3% higher in pre-open trading after TD Cowen upgraded the consumer goods giant to Buy from Hold,...
- [Procter & Gamble upgraded by TD Cowen with a new price target](https://www.google.com/goto?url=CAESmwEBxCJF10AHE9YuUavsPkNNCpusqa_M4F7MVcpmSjfJJ4dqNYfAcCzi92ZBUF1lHTFem2ZTzucOCPS5EIU9TD9MhHzstQT8sNUUd8ZNBxfnYwJx6nMN3R_kcudNF9GTtCZMYQ9IQy1qf7XfEM14PUFpgeYSC5FbC3WCxJQlsztsQMu-tMRDDie1MWbC3ex_Mz2ghZarWWNTEoT2uw&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>Quantisnow, 2 hours ago</sub>  
  TD Cowen upgraded Procter & Gamble from Hold to Buy and set a new price target of $193.00 Real-time PG news, filings and analyst ratings on Quantisnow.
- [Can PG&E’s Record Operating Margin Last?](https://www.google.com/goto?url=CAESnwEBxCJF11d0g7DJ__5_IOrr_4Uz5pfg3KbrLt_kTY3E529ML3KFQbgX5_EQj8xbLHSswoHGpfmrFLk7R6Es8kULB_NBbWOHQ52qrvlkd34qqbJgmVCpl9iIWaHZttDzoGNVkjKl-ybi10SGOIZuvi5cHE1ChqHZoQtQOuY-M0XGiLLrM5512aB10CZ-cHiqA_W-iqeqJxgow1WPFChK4cA&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>Trefis, 2 hours ago</sub>  
  Today's big story: Will The Nasdaq Jump Before Dec 31? About 20 cents of every sales dollar is now left after running costs at PG&E Corporation.
- [Trail Blazers PG Ja Morant (hamstring) returns vs. Pelicans](https://www.google.com/goto?url=CAESpAEBxCJF1xTUrXcVzQhL2EVV6ALZOIQDFYeRISOiIzXdrLdtZQi0yyBfl4oM9rWkNF81lfO1z4Xx41aMyEkBk1nNO9XZL0EFV9s5-LK_2HtL6WcYjlQHVnaMw0rnrTmS2ZsEw-WJnTg-uaORLdrYZ46wbZdV1oQ-9x7APIN7qAMpois7Gk6bk_s-cOakv-evmzTWjNW41EvQRsKMP09jq-_JhBSztg&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>Reuters, 15 hours ago</sub>  
  Portland Trail Blazers point guard Ja Morant was in the ​starting lineup for Sunday's ‌game against the New Orleans Pelicans after missing the previous 15...
- [TD Cowen Upgrades Procter & Gamble to Buy, Price Target is $193](https://www.google.com/goto?url=CAESrAEBxCJF14-E22bnA9gbUCRBNZZ9BNvxF-qrvcH4g8Sxg9VB7HFxLJxUUPZDMLcYanIQvTkNwKJ9CyN6I4OJH-G8leOWUmxl9C1s9Ec6XTvVKqwCXdWoqS416HBswTPKjvThBmL_X6Mev80T2AYySO7jDcCCkYkDfbYwzhe1YXZia_PNLrAvw0EET1PE6Yr0wU2fR-kf5c6wdcjlA-UI5zIQw-Khvf8M4FOeAipz&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>www.marketscreener.com, 4 hours ago</sub>  
  Procter & Gamble has an average rating of overweight and mean price target of $177.90, according to analysts polled by FactSet. -November 30, 2026 at 05:35...
- [PG Dec 2026 167.500 put (PG261204P00167500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXLWD0H9wRXrtRJhLAfSCC_U14aI9NS5-uf_bfnB8b2yr0gYWq3jv27IjVTMX6C4I_F-HVTdE70g6W_wOo5pDi2WmxSFHcKrX6i2sX6vH_JF-hivP5IaSyIahEPA_j3Axn1UycArN1kuASTQqd&gsessionid=mqgYTBL3BUeyyxmBgGyZnpI2cANGDZnHKv29QTzZo8XrKDd3ZiTi9w)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Find the latest PG Dec 2026 167.500 put (PG261204P00167500) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 173.30 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 169.08 (+2.5%), 50d 159.40 (+8.7%), 200d 150.58 (+15.1%); 50d above 200d
Momentum: RSI(14) 66.5 | MACD 3.700 vs signal 3.850 (histogram -0.150)
Returns: 1d +0.3% | 5d +2.3% | 1m +7.9% | 3m +19.4%
52-week range: 138.04 - 173.30 (now 100.0% of the way up)
Volatility: ATR(14) 2.94 (1.7% of price) | annualised 20d 18.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 401.67B
Valuation: trailing P/E 26.14 | forward P/E 23.34 | P/B 7.39 | PEG 4.35
Profitability: profit margin 18.2% | operating margin 24.9% | ROE 29.6%
Growth (YoY): revenue +4.0% | earnings +0.8%
Balance sheet: debt/equity 70.3% | free cash flow 12.65B
Risk: beta 0.36 | short interest 1.2% of float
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
Consensus: buy (mean 2.12 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 5 strong buy, 9 buy, 10 hold, 0 sell, 1 strong sell
Price target: mean 176.70 (+2.0% vs last close), range 151.00 - 197.00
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
(46 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Will Royal Bank of Canada stock hold gains amid positive momentum above key averages?](https://tradersunion.com/news/stocks/show/4471975-royal-bank-of-canada-up/)  
  <sub>Traders Union, 4 minutes ago</sub>  
  Highlights. RBC Global Asset Management Inc. announced November 2026 cash distributions for unitholders of its ETF Series of RBC Funds.
- [Weekly Recap: RBC Q2 revenue growth and CIBC cuts target, keeps Neutral](https://www.tradingview.com/news/tradingview:2946f61b55e37:0-weekly-recap-rbc-q2-revenue-growth-and-cibc-cuts-target-keeps-neutral/)  
  <sub>TradingView, 4 hours ago</sub>  
  Royal Bank of Canada (TSX:RY) reported second-quarter revenue of C$18.3 billion, up 11% year over year, and net income of C$6 billion.
- [RBC Sees Canada's GDP Growth Slowing in September, Q3](https://www.google.com/goto?url=CAESpAEBxCJF15wt4bZMIvHiFj9HHz3oMTl5aAGinrF-mbNDoGuwtLPkxWfztRXIkLkLQluBGbHKYUj9vRRTYtsV9dKamOyabUFqpTsAZxplhxkbZTMK1FB2GKLvvSUgxrbtOhv_WCbj9R0B59srJODqIv2yZO-YCVPFLa9I35GEtKuSwjGu-wBA5r3JrBrklKRPNLPwq6opmV-ECySvDKxrF4DPkv4OVw&gsessionid=ippap4btFmCwFk7ugHeUd1zaErhfCoBAx9SkVLt7j6Ymi4-cUxhp0A)  
  <sub>marketscreener.com, 3 hours ago</sub>  
  RBC Economics said it expects Canadian real gross domestic product growth to have slowed sharply to 1.5% annualized in the third quarter, down from 3.3% in...
- [Why Royal Bank of Canada (TSX:RY) dropped on the S&P/TSX Composite: banks lagged on concern energy-driven inflation could persist](https://www.google.com/goto?url=CAES2QEBxCJF1wrrEzu_aIJptDEZgO7TI-lxt8uwGMfo-D3-bVfGz6bMPLL-TOjIOFSqsRT2z09dTSk9m444yW4dBjSsktL4kNzyr4buKKZX8pvCpmrgjHN2dO8iY9LmwkyQG_FZ7hDMafbwJRMf3GnP--AXPf_k8Qhdt5G8T0hgizuza-oB5O-wpp-7Tcx80wuv-6T4g-4dx1gbRAHYPo8O-q8WyILUGCDt5gIHd-1I0lH_uFFPVlgEL4hTzAG7zPkeFWEn0tjuZ5Y55dp6T6z14WtJ2uBDyLlzm44N&gsessionid=ippap4btFmCwFk7ugHeUd1zaErhfCoBAx9SkVLt7j6Ymi4-cUxhp0A)  
  <sub>kalkine.ca, 6 hours ago</sub>  
  Why Royal Bank of Canada (TSX:RY) dropped on the S&P/TSX Composite: banks lagged on concern energy-driven inflation could persist.
- [Five things to watch for in the Canadian business world in the coming week](https://www.google.com/goto?url=CAESswEBxCJF160kNjPkWQMyVEPJG4m7O3TxVDE0ZxI7utGxq0B5Ie1YjvlBDxapBiHwK9CDYt5Kjshvw1gE-i_qz34B0qMUbptRQ9njttSBzBu2jb_EyVseu2Gvf5wfieFf-aFpTkom-TEBsVuiMG1_Yv7sx_Hi9umI2Tj2omQsA67o5Qa5wovTYE--p-YEm-FoidZc7TYDhfaJ0B4UN6YqC83nimfJMLkrLKDsmCmUGgbqE1Fxxw&gsessionid=ippap4btFmCwFk7ugHeUd1zaErhfCoBAx9SkVLt7j6Ymi4-cUxhp0A)  
  <sub>CityNews Vancouver, 23 hours ago</sub>  
  By The Canadian Press. Posted November 29, 2026 8:00 am. Last Updated November 29, 2026 8:32 am. Five things to watch for in the Canadian business world in...
- [RY DCF Analysis: Intrinsic Value $162 vs Price $189](https://www.google.com/goto?url=CAESkgEBxCJF1xf0bacq_jMm0jm7BTkHEqxQzOUC0LdhchpVFGIKFFAbXLIqD8QqHbY1Akq5Wxq_MNb7dbhlXla7gXGPj75MTv6gh43ujOGBwTrFX3hERE9iPWJDw3gJEoNh39jiW6wdp-MZCcPRMTNu_Xxc7fNNQvKsqauB7DfgX6Q05oEUgCNYxvdIu7_cdKkcTdw0mQ&gsessionid=ippap4btFmCwFk7ugHeUd1zaErhfCoBAx9SkVLt7j6Ymi4-cUxhp0A)  
  <sub>GuruFocus, 2 hours ago</sub>  
  On November 30, 2026, we ran a discounted cash flow (DCF) analysis on Royal Bank of Canada (RY), which closed at $189.33 after a +3.2% gain over the past...
- [Royal Bank of Canada stock: Fiscal 2026 results due December 3](https://www.google.com/goto?url=CAEStwEBxCJF1_-kYpE248cIq0qtOF2Pou24Du7vEliUqRjpfDC15SOg-OoyiEDlVhpoTyHr3kS5TfRcwLtjr_i7qbIIDQJ3SqJYs_ht1NgUqbE2ChXhJH6RMMyeNWEZMU45ScSebVPAoMdi-rHvqaZ4s5SmxKnsHYovsCOaRCMxH9mj1Wc86CoklA3XXEVth1G2ahzsPuD9XhG9wFyUrJL2AMFV_o4XdFuyVPWwU-zzha2e-wg9qEWObec&gsessionid=ippap4btFmCwFk7ugHeUd1zaErhfCoBAx9SkVLt7j6Ymi4-cUxhp0A)  
  <sub>ad-hoc-news.de, 22 hours ago</sub>  
  Royal Bank of Canada stock enters a results week with investors focused on the bank's fiscal update. RBC's latest quarter delivered solid earnings and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 189.82 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 197.06 (-3.7%), 50d 198.02 (-4.1%), 200d 191.97 (-1.1%); 50d above 200d
Momentum: RSI(14) 39.3 | MACD -3.486 vs signal -2.515 (histogram -0.971)
Returns: 1d +0.3% | 5d +3.5% | 1m -7.9% | 3m -7.0%
52-week range: 152.89 - 217.87 (now 56.8% of the way up)
Volatility: ATR(14) 3.64 (1.9% of price) | annualised 20d 25.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 262.79B
Valuation: trailing P/E 16.59 | forward P/E 14.90 | P/B 2.76 | PEG 1.76
Profitability: profit margin 33.9% | operating margin 45.7% | ROE 16.2%
Growth (YoY): revenue +8.9% | earnings +12.8%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 0.92 | short interest n/a of float
Next earnings: 2026-12-03
```

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

```text
Earnings record, last 4 quarters: 2 beats, 2 in line
  2026-09-30 in line | 2026-06-30 in line | 2026-03-31 beat by 3% | 2026-03-31 beat by 3%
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
Consensus: buy (mean 2.21 on a 1=strong buy to 5=strong sell scale, 3 analysts)
Ratings: 4 strong buy, 4 buy, 5 hold, 0 sell, 1 strong sell
Price target: mean 207.28 (+9.2% vs last close), range 182.41 - 224.71
Recent rating changes:
  - 2025-08-29 Argus Research: main, Buy -> Buy
  - 2024-12-05 BMO Capital: main, Outperform -> Outperform
  - 2024-08-29 BMO Capital: main, Outperform -> Outperform
  - 2024-06-06 Argus Research: main, Buy -> Buy
  - 2024-04-05 BMO Capital: up, Market Perform -> Outperform
  - 2023-12-18 B of A Securities: up, Neutral -> Buy
Institutional ownership: 49.6%
Largest holders: Royal Bank of Canada (4.8%), Bank of Montreal /CAN/ (4.2%), Vanguard Capital Management LLC (3.1%), TD Asset Management, Inc (1.6%), NORGES BANK (1.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 539,927 shares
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

- [AstraZeneca: Q3 Results Show Sustained Progress In Its Vast Pipeline (NYSE:AZN)](https://seekingalpha.com/article/4972997-astrazeneca-q3-results-show-sustained-progress-in-its-vast-pipeline)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Analyst rates AstraZeneca PLC a Buy, calling its 18.12x forward non-GAAP P/E fair and expecting modest market outperformance with dividends.
- [TEVA Nov 2026 43.000 call (TEVA261127C00043000) interactive stock chart](https://uk.finance.yahoo.com/quote/TEVA261127C00043000/chart/)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for TEVA Nov 2026 43.000 call (TEVA261127C00043000) – analyse all of the data with a huge range of indicators.
- [Alkermes stock price target held at $57 by RBC ahead of key data readout](https://www.google.com/goto?url=CAESwQEBxCJF1_afyaKowPzl4zyo-sIm_BpM6A3_3r0hbZkCRV75z-_gNVOH0KBOqWbw06IILLqUqo9nPRIbY-Kw4_lpleiY5yrwJ2hZJ54iS62gaXs6kkrRc6952ZcRbMlgR4axD_-40URIsufQd16NfdVUVyw-4Ckx9vUGl0zLQU4hgrMojRea6g2gbar7D3rzyVBLg-C0Qfr9u-Yls9alKccclIP9XkIb3Z-LJ9RRu11W-NeKKA_7U4cyhjuT61pjU2Wi&gsessionid=oHuMHt9kBgJ_DtErNy3aobZpZja2aVCFL1hFbyMHT1uAz7A8FlANuw)  
  <sub>Investing.com India, 2 hours ago</sub>  
  Investing.com - RBC Capital reiterated an Outperform rating and $57.00 price target on Alkermes (NASDAQ:ALKS) ahead of an anticipated clinical data readout...
- [Ironwood: Maintaining 'Sell' Linzess Patent Issues And Apraglutide Risks (NASDAQ:IRWD)](https://www.google.com/goto?url=CAESwAEBxCJF1wr4A912UMayg_tl1GPk9Zd5A4InDFSk3tIbnjIYUh98jRQs0fuz1MkR11Y9PREyYDZjOZqMC6PthjryQehCIvItPAz_MMjagJZ_NxDUuSWuq6Nxxo4EKgqr93Ri9SJiTW9pemS5M-lwnv1qlcMgHKT6-cVxq5-GBDKcE3aCWT_hEy_QtqguHqY0ZvMd-c5lX3SgoRUemEowQ8t7y-bnoJnr2Ka31YOEIv4SAV6tjGropUxfXG7_aCrq7J8&gsessionid=oHuMHt9kBgJ_DtErNy3aobZpZja2aVCFL1hFbyMHT1uAz7A8FlANuw)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Analyst rates Ironwood Pharmaceuticals a Sell: 2026 LINZESS guidance of $1.20B-$1.25B faces generics; apraglutide approval may come in 2029 or later.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.81 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 41.52 (-4.1%), 50d 40.72 (-2.2%), 200d 35.39 (+12.5%); 50d above 200d
Momentum: RSI(14) 43.7 | MACD -0.285 vs signal 0.084 (histogram -0.369)
Returns: 1d -0.3% | 5d +1.5% | 1m -4.0% | 3m +10.4%
52-week range: 26.72 - 44.50 (now 73.6% of the way up)
Volatility: ATR(14) 1.39 (3.5% of price) | annualised 20d 42.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.45B
Valuation: trailing P/E 92.58 | forward P/E 12.72 | P/B 5.82 | PEG 0.95
Profitability: profit margin 2.9% | operating margin 19.8% | ROE 6.7%
Growth (YoY): revenue -1.9% | earnings -46.0%
Balance sheet: debt/equity 212.9% | free cash flow 1.49B
Risk: beta 0.84 | short interest 2.3% of float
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
Consensus: buy (mean 1.53 on a 1=strong buy to 5=strong sell scale, 14 analysts)
Ratings: 4 strong buy, 9 buy, 2 hold, 0 sell, 0 strong sell
Price target: mean 50.51 (+26.9% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 69.7%
Largest holders: Blackrock Inc. (5.4%), Phoenix Financial Ltd. (3.6%), WCM Investment Management, LLC (3.6%), Clal Insurance Enterprises Holdings Ltd (3.6%), Migdal Insurance & Financial Holdings Ltd. (3.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 43,476 shares in 3 transaction(s) | sold 29,021 shares in 4
Net: +14,455 shares (+0.3% of insider holdings) | insiders hold 5,682,446 shares
Distinct insiders: 0 buying, 11 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-20 FOX CHRISTINE (Officer): 28,229 shares, 1.10M
  - 2026-11-12 SABAG MARK (Officer): 44,710 shares, 1.97M
  - 2026-11-11 DANIELL RICHARD (Officer): 45,003 shares, 1.93M
  - 2026-11-10 FRANCIS RICHARD D (Chief Executive Officer): 250,000 shares, 10.56M
(17 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Toyota (TM) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [MustGrow Strengthens U.S. Commercial Team to Accelerate TerraSante(TM) Sales Growth](https://finance.yahoo.com/small-business/articles/mustgrow-strengthens-u-commercial-team-120000970.html)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Appointment of experienced commercial leader strengthens MustGrow's presence in the high-value fruit and vegetable markets of California and the Pacific...
- [(LMAX) Financial Trading Report (LMAX:CA)](https://news.stocktradersdaily.com/canada/lmax-financial-trading-report_20261130_5b651d)  
  <sub>Stock Traders Daily, 44 minutes ago</sub>  
  Financial Trading Report for Hamilton Healthcare YIELD MAXIMIZER TM ETF (LMAX) with Buy and Sell Indicators.
- [One headline could affect several prediction markets. ROLR Pulse plans to map the connections.](https://www.google.com/goto?url=CAEStwEBxCJF1-_ZozW8IjNe1yJeHJifDrCxV3HdIT4i5m1UJmJwAgAhudR9mmN_fCs2GNzRa8vrHBspqaI8Wz-AI_l9zP0nxKQMZGRPX06V63HCzfVGcElPHPRYq1LCgABDFp2s50TzXcG4MIh_h8TtOTgk5Uv9qVmv2V3CIEMJWOx9SlT0TmeAkTgs1tkFr7u3DViCgb_uLLOdwsjCrhtn0i2YwWR9k9_I7A43wYGESchIPYViqY6lR7c&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>Stock Titan, 1 hour ago</sub>  
  The desktop app runs on macOS, Windows and Linux; planned tools include paper trading, AI-assisted market briefs and side-by-side views of up to 24 markets.
- [Sensex Today Rallies 1,682 Points | Nifty Above 26,100 | 4 Reasons Why Indian Share Markets Are Rising](https://www.google.com/goto?url=CAESpwIBxCJF15e-XIThAoMlCj-XgKxIiRraHyyFEB29iZyOPmPQNYO5juS6CAABtsKX3mndja424Z6eQdAJtCYB6hYF03OQTrLegteVapY7aKwaRgIgz9TpE3BEb7kr3sNlK1JCbs-pyvUlvJqf7Mi7p1Hn5ldXv_8T2fVGoZsEdmjcCJzfJV1MnTcqJZosQhq31EduL_isyCsteTB2vk8uInifeG0lmhCLyIePyT22htEPpF0h7SfGif28Z2Eg30jT1tMhQ673cHyHOqMotZZ6pBTJve1LbLXOaFgV6RttYHUEY3f-Z3Tz8C36fvlGcBARIp6PNRmmu4daYrxV-AYVLl_zq8VliIjLWdV6E-7JoODbqfDBmtloF1ChWgM1OU00KK63E-mE4J4P&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The BSE Sensex ends 1682 points higher, while Nifty ended 543 points higher, up at 26150.
- [SCA Solutions’ IPO oversubscribed 2.67 times by Malaysian public](https://www.google.com/goto?url=CAESqwEBxCJF1xteOf31Rtj3DZI84TJ_UmSNnxXcFGb-WGEYqYhNOMFnADw5Ijk9yzuwY0gx0Q88ivi7qYwVi6x48bglLWava433MwQ04pZx1aXq2M_zN344O8qq9ldVTvy7dp2LKKCPcQgtJQaLQqCKMEplxU6_epzmn3yWspRsTbQr6BPXpAqPR2REjEYl0GLLgTyI1CgUC43jpvegdhf332V_BgiCZqAgyjni7dI&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>The Malaysian Reserve, 3 hours ago</sub>  
  THE Malaysian public portion of SCA Solutions Bhd's initial public offering (IPO) was oversubscribed 2.67 times ahead of its listing on Bursa Malaysia's ACE...
- [(HBND.U) Optimized Trading Opportunities (HBND.U:CA)](https://www.google.com/goto?url=CAESmwEBxCJF13nzGU1WWASE8oc5EaenTQd2sRdC9vOVSBW3K9noZu3CPYEbHQQ6fRmmzMNT6Oc-PAo318DSEcflonqrIjz06SmDcbh0bMna1_NSUww9QQVGfu_D3-5pLXu_PNG5q2PldDl88HyPnSGpwQQ2D0CMogcBQQFTGwKXCeSrqi1nj7BQVhth2itocdAaiyS_MWVfkP9BqkGXIg&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>Stock Traders Daily, 7 hours ago</sub>  
  Optimized Trading Opportunities for Hamilton U.S. Bond YIELD MAXIMIZER TM ETF (HBND.U) with Buy and Sell Indicators.
- [Today's Market: Sensex Today Rallies 700 Points | Nifty Above 25,800 | Realty Stocks Shine - Indian Stock Market News](https://www.google.com/goto?url=CAESwQEBxCJF11UUMmGr_Sp6h6bY79S2Nqqa96mSOf4rtmbJPGLQ2JHXmLK26_Y_XGThxFd1QRHCdz_-5zXS-oI7t36zYyBW_PjaA-zAh51FnufaDFpKC9pIVqO5ngDdNTcUzdoPH-P5Jy6LqJvJEXIlSRpQiopO3yjOrVUgMiK4ZK2AZPWX4te34LUs5YubeL8A133kybrIoRPBMXhlK9u2OxDIZvFnukM-wO5GZdit0zZneeHh3a8-vc4PWp2bmRDLQxDg&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>Equitymaster, 10 hours ago</sub>  
  Asian stocks built on a tech-led global rebound Monday as investors returned to the AI sector following last week's ructions. US stocks returned from the...
- [(QMAX) Strategic Market Analysis (QMAX:CA)](https://www.google.com/goto?url=CAESlAEBxCJF1_JmtEM0qYnP0-UQc7Mv1XecLUh8G40arYHY6q8uPYeAYTtaqdQEhbDMxH-EOcthTpHRiFZRmRC5Ror-MUA4ugLnxpJJN_Os-XlP0rcLs-UmSy7YtfgAGfIn4pkG1CLg_dLlOOjIipsJtdklGi9CLesHSPyDfkMKnJcTV9OEQAHGXvg5fbNOZIclwboPp8Se&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Strategic Market Analysis for Hamilton Technology YIELD MAXIMIZER TM ETF (QMAX) with Trading Signals.
- [Indian Stock Market News, Equity Market and Sensex Today in India](https://www.google.com/goto?url=CAEShAIBxCJF13ptGBcfzDx8Q54EF9THi4Jms-SspxCRFQjAWFtomGxChUAhqlmHZy3utG_BUVkPWexz0q_4bLP73ozWG-G0FeLZLljv96ofUr_KbIohE7Rgzw7yfXqLXPTvQpZUfUrTR2MMQJTZ-sFYxVtdOpFAWFhr3noj43PJnNORuj7tnryI38hHaqdIQD7QVCxoI-Ncj8DDj8zQxYiAGadpW8VFPT4UP1PGA-OZvBQH194i7OP5xPrhoi163sKZLd1YcXeLPoZvWnSHx3lFPwAvt5oj7Na8YlOKJ5VTVXpKNAzTFAaIJddwxICT2kCN6ScB3-Na0RbDDtliaGZmpTogAU9IfQ&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>Equitymaster, 14 hours ago</sub>  
  Top cues to track in today's stock market session.
- [Asia Stocks: Research Stocks from Asia Stock Market](https://www.google.com/goto?url=CAESgwEBxCJF1-35_6G90JCo1dyMc11EFG40olHdx_Aa1IJCkYbqDyrdZs__fac81bsVUVu9plOmzqNxI85uYrIn3fDVbPDVIP1p7sA3-hMu-KOFX4PO07Kgs1g5ZELXl4hipoDUOIerq6_UDZQVGj4QmR4RSG4aXcyU7koKLFPnJohH8c-iYA&gsessionid=5ecwTZHNqI43k0IQty8CtvtFpdV0VVbAziJ-Phg8j7_TUptIDcDZ8A)  
  <sub>GuruFocus, 20 hours ago</sub>  
  Research Asia stocks and get the latest stock prices, trading info and more. Join over 1M investors who trust in GuruFocus today!

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 213.13 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 210.63 (+1.2%), 50d 198.44 (+7.4%), 200d 196.62 (+8.4%); 50d above 200d
Momentum: RSI(14) 58.0 | MACD 4.133 vs signal 4.551 (histogram -0.418)
Returns: 1d -0.9% | 5d +2.7% | 1m +8.4% | 3m +8.4%
52-week range: 166.50 - 248.29 (now 57.0% of the way up)
Volatility: ATR(14) 4.30 (2.0% of price) | annualised 20d 40.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 250.14B
Valuation: trailing P/E 9.75 | forward P/E 13.51 | P/B 16.96 | PEG 19.39
Profitability: profit margin 8.1% | operating margin 7.5% | ROE 11.6%
Growth (YoY): revenue +8.6% | earnings -10.1%
Balance sheet: debt/equity 112.8% | free cash flow -3.04T
Risk: beta 0.38 | short interest 0.1% of float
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
Price target: mean 238.08 (+11.7% vs last close), range 230.00 - 253.00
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

- [XOM Dec 2026 143.000 put (XOM261211P00143000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XOM261211P00143000/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest XOM Dec 2026 143.000 put (XOM261211P00143000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Xometry (NASDAQ:XMTR) Passes Minervini Trend Template With High-Growth Momentum](https://www.chartmill.com/news/XMTR/Chartmill-59299-Xometry-NASDAQXMTR-Passes-Minervini-Trend-Template-With-High-Growth-Momentum)  
  <sub>ChartMill, 3 hours ago</sub>  
  The Mark Minervini Trend Template is a technical checklist designed to isolate stocks already in confirmed Stage 2 uptrends, and pairing it with a...
- [The Zacks Analyst Blog Highlights BP, Exxon Mobil and ConocoPhillips](https://www.google.com/goto?url=CAESpwEBxCJF1715H_1t1r_7dKQPgccFUw0RF54eWuP59ysTGSQoNfdsDpIW3XkqWztnH7t-8Ypm0UiXuWLnTu37XG2oys3J3DCC3Ow0QxK0e_zoN7nfviLsiq8wxwRZOL1VhRzdqkfMOBhKbxXn8tLJcGEURVUO2zWBBNJfen7VStEoxdaDx72qzNMcZLHTfCt5yvtfCDE_Bhf1uidvdg5efyZf8f2KKodufw&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>Zacks Investment Research, 4 hours ago</sub>  
  Chicago, IL – November 30, 2026 – Zacks.com announces the list of stocks featured in the Analyst Blog. Every day the Zacks Equity Research analysts discuss...
- [BNP Paribas Adjusts Price Target on Exxon Mobil to $165 From $160](https://www.google.com/goto?url=CAESrwEBxCJF19D6ckqwThBBGj-gAZ5pLUhux0N_J0GNro8PAqL6kGawtv2y5Yo0ZoHxlR7XALqkdCoJJRDoz8821gUPxhAwfoDPL3lZkFMtSDumdCIHZpeY63akoU3nFucx6IM2sWvw8l6WDOSQT_vwzNCL1HUk0pd5lxfIyY7lT5sMz7TbUms1gmcDszNBLargFgKTBAwu2Q_kaT4qYZcdJWyK4-ithcH-FVbYhhTpPXW6&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>marketscreener.com, 4 hours ago</sub>  
  Exxon Mobil has an average rating of hold and mean price target of $184.25, according to analysts polled by FactSet. -November 30, 2026 at 05:44 am EST...
- [XOM Dec 2026 143.000 put (XOM261211P00143000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXMUxTbfYWCbEQjjS2kaI2oMfM0vybCLHeiJhcuPnCGnNhdMZ41PJqK002EFG4Jy9A0AI_-QTihlFrQagcEhsQMEPoZRCRaRKCmxTswABoIlv_T-CijwtoRHAMRJMHu40YgGYN8yxHQhL4xkkGtVomuTRR&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Interactive Chart for XOM Dec 2026 143.000 put (XOM261211P00143000), analyze all the data with a huge range of indicators.
- [Trump’s Team Urged Iraq and Venezuela to Weigh Quitting OPEC. Exxon and Chevron Face “Really Bullish Crude Volatility”](https://www.google.com/goto?url=CAES1QEBxCJF17kcLErZTb8nXj-QOvHir9nXQ1dIfK9hK6R_vMoTTH4kMJzWggxgrnoJz8WQ2DUssakO3Cd8CQW85rRJFKpojXoDl6c-9KabNBcS0NY1uDhuqKzz2znJR-W0tmyFFysNmlTtlgtt0QD-ev2wVj3VL-CM8MJ2jRDSIn3X1SeG93ckgGYBmpzzUxQHMYH4ZxnWJOL3yy1CC9NqHx5qYF3zzSEPH0zAespmZleU_52t2N5o1PBj9HV_MP7H15QIegIK9Ptum2ZZInoVHFiPkxzMMoU&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>TIKR.com, 3 hours ago</sub>  
  Reuters reported that the Trump administration encouraged Iraq and Venezuela to consider leaving OPEC this year. Oil analyst Rory Johnston says an OPEC...
- [ExxonMobil Holdings Corporation (XON0.F) interactive stock chart](https://www.google.com/goto?url=CAESawHEIkXXMTBOk75LGBpqkfyoVyHWYv_oT022JTK56MYxRjx1sPHsGLpDECxrvoie1mWI6yR91fNrsWDYC7ZDVoFb310wWVcjUpRgkauP8hSF1-RFhyJ0_ygNw5oncBviCxxtPLrS2Rc_0GbP&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for ExxonMobil Holdings Corporation (XON0.F) – analyse all of the data with a huge range of indicators.
- [How Many Shares of Chevron or Exxon Pay $1,000 a Month in Dividends?](https://www.google.com/goto?url=CAESlgEBxCJF1xc1Ub_ae-djCRHep3yxQxD5aWH2kq7AbDaellETQ7NZ6QxZ0Q-ReHAtkjrCV9ZdNtYw35yf4_Haw57jSmmqem2ES0cMvvaW1ixDJMUb0bHbbJcBguFJrQo_DFEUdiiyBQip0v_ho7TuvwHekNBallppkFp3yVNheAmCUnum1gNw1m4uX5FgSh9q_r9xKSf7dZA&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>TIKR.com, 16 hours ago</sub>  
  At today's prices, $1,000 a month in dividends takes 1,686 Chevron shares, about $358,200, or 2,804 ExxonMobil shares, about $449,100.
- [Best Oil Stocks To Add to Your Watchlist - November 29th](https://www.google.com/goto?url=CAESrAEBxCJF16bkXhIzRVrgQ01YpdrNdB5u2__8pKWpq48n_IHkQVUvag-8eMU7_wGwd9RhOAcub7wn0d0m4SUzE-NiCnXzegM2m6aerGWRZ3xBLJH7qsP5Y30gKYdgbEXdCXLRt0gLtzYR0FrWLPmopSKZfzdQUBT1YvUrOKiwcmDXeaG_lZESIloo1-7aTj5X1FKPW3Of4qLDJ25fM0xwdXyS_wzntg_ouiExDyfg&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>MarketBeat, 20 hours ago</sub>  
  ExxonMobil, Chevron, Marathon Petroleum, Phillips 66, ConocoPhillips, Petroleo Brasileiro S.A. - Petrobras, and Cheniere Energy are the seven Oil stocks to...
- [XOM Dec 2026 152.500 call (XOM261204C00152500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXBoJopbPEYw0n7-NA7k4Z5vcm-3Cys35gBfwes2jNIoq6WY2mGnTuYrV488b4UtZYXBNDdVgIc3cEJeCFhZiFNYaI_mjQ3LjRAP3moDuxvfWT-ALmJ2NOmA6dqZ2MqGe7OThWkI4H-W1w-hYk&gsessionid=PcYYD3-ojgqDTS1Gg244t6EfHp5Une_tfO8CT_JKmwVhZiFpbOMmKQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest XOM Dec 2026 152.500 call (XOM261204C00152500) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.02 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 165.19 (-1.3%), 50d 168.78 (-3.4%), 200d 157.04 (+3.8%); 50d above 200d
Momentum: RSI(14) 45.1 | MACD -3.414 vs signal -2.871 (histogram -0.543)
Returns: 1d +1.8% | 5d +1.9% | 1m -11.1% | 3m +1.3%
52-week range: 114.68 - 187.25 (now 66.6% of the way up)
Volatility: ATR(14) 3.86 (2.4% of price) | annualised 20d 31.1%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 664.98B
Valuation: trailing P/E 16.55 | forward P/E 13.06 | P/B 2.50 | PEG 1.24
Profitability: profit margin 10.5% | operating margin 12.9% | ROE 15.5%
Growth (YoY): revenue +32.6% | earnings +111.4%
Balance sheet: debt/equity 12.6% | free cash flow 28.32B
Risk: beta 0.14 | short interest 1.2% of float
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
Price target: mean 184.18 (+13.0% vs last close), range 160.00 - 213.00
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
Last 180 days: bought 11,629,051 shares in 259 transaction(s) | sold 3,904,152 shares in 49
Net: +7,724,899 shares (-283.8% of insider holdings) | insiders hold 5,017,444 shares
Distinct insiders: 0 buying, 0 selling
(8 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

## Whole-market funds

### US company bonds, riskier (HYG) · Index fund — NEUTRAL, confidence 0.20

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Macro conditions are unchanged with a modest rise in Treasury yields and a normal upward‑sloping curve, while the ETF’s price sits below short‑ and long‑term moving averages and RSI is slightly sub‑50, indicating mild bearish technical pressure. The fund’s high‑yield yield of 6.1% and stable credit mix show no fundamental shift, and week‑over‑week flows are flat, providing no directional conviction. With no material policy or data surprise, the overall view remains neutral.

**Main reasons it gave:**
- 10‑year Treasury yield rose 3 bps to 4.95% (week)
- HYG price below 20‑day, 50‑day and 200‑day SMAs
- RSI at 45.2 (slightly bearish)
- Flat share count: 0% change week‑over‑week

<details><summary><b>News</b> — score +0.00</summary>

- [HYG Dec 2026 75.000 put (HYG261231P00075000) Interactive Stock Chart](https://ca.finance.yahoo.com/quote/HYG261231P00075000/chart/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Interactive Chart for HYG Dec 2026 75.000 put (HYG261231P00075000), analyze all the data with a huge range of indicators.
- [Amplify ETFs Declares November Income Distributions for its Income ETFs](https://www.manilatimes.net/2026/11/30/tmt-newswire/globenewswire/amplify-etfs-declares-november-income-distributions-for-its-income-etfs/2480001/amp)  
  <sub>The Manila Times, 2 hours ago</sub>  
  CHICAGO, Nov. 30, 2026 (GLOBE NEWSWIRE) -- Amplify ETFs announces November income distributions for its income ETFs. ETF NameTickerAmountper Share...
- [The Fed's Next Hike Is Priced, The Dot Plot Is Not (OTCMKTS:TIPS)](https://www.google.com/goto?url=CAESlAEBxCJF1_EDnl110Tr3z7DaQRd4bzgfoEI2jEd7N8bPA9ESiMYOqwbI_NGRWHqjIyun3DFMTj75g6bA1-JX_sicnFAIOwvQVs2Gd3c9TKW2CbM0Y1Jy3uJV_voPGbA6nzzaDRcG6b9Y8uQ7j6J8YW2dhSN90QoR5UAqzdO8p-aqI_CF3O8twPVNRfdFaGqu9GK_8e3Q&gsessionid=1p0V6DIPoCcbgaKinKS0JCJZ_F_snAEJdlGGzR5Htsm9zyMvd7jZbw)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  I favor Treasury bills and inflation-protected Treasuries into the Dec. 9 Fed meeting, rating SGOV and TIP Buy.
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXX74USqbE_yPcPTQoYatOOMlI3HlVjH5pf3bUj2r2nJRR9q-fJ-PJiD7ZTT9cnRfISVMrmb7EdAIBzB_rRxBq1HLMbocSN1o2tjsBUWpjyfI3iSyGzK15o&gsessionid=1p0V6DIPoCcbgaKinKS0JCJZ_F_snAEJdlGGzR5Htsm9zyMvd7jZbw)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 76.72 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 76.88 (-0.2%), 50d 77.16 (-0.6%), 200d 79.12 (-3.0%); 50d below 200d
Momentum: RSI(14) 45.2 | MACD -0.220 vs signal -0.218 (histogram -0.002)
Returns: 1d +0.2% | 5d +0.5% | 1m -1.1% | 3m -3.9%
52-week range: 76.33 - 81.18 (now 8.1% of the way up)
Volatility: ATR(14) 0.29 (0.4% of price) | annualised 20d 5.1%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: High Yield Bond
Yield: 6.1%
Credit quality: BB 59.6%, B 32.1%, Below B 7.2%, BBB 0.8%
Three-year record: +6.8% a year | beta to the market 0.65
Cost and size: expense ratio 0.49% | net assets 17.71B
What it is made of: Bonds 99.3%, Cash 0.5%, Preferred 0.2%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 1.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 195.60M | fund size: 15.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Farm goods basket (DBA) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technicals neutral: price 26.73 above 20‑day SMA (26.35) but below 50‑day SMA (27.43), RSI 49.9, volume 0.05× 20‑day average
- Macro unchanged: Treasury yields up 0.04‑0.07% across curve, VIX 23.6 (-3.0 on week), no policy surprise
- Analyst view provides no rating or price target for holdings (45.5% weight)

<details><summary><b>News</b> — score +0.00</summary>

- [Town & Country Bank & Trust CO dba First Bankers Trust CO's Procter & Gamble Co(PG) Holding History](https://www.gurufocus.com/guru-portfolio/Town%20%26%20Country%20Bank%20%26%20Trust%20CO%20dba%20First%20Bankers%20Trust%20CO/PG)  
  <sub>GuruFocus, 18 hours ago</sub>  
  Procter & Gamble Co(PG) Buys and Sells Made by Town & Country Bank & Trust CO dba First Bankers Trust CO. Latest and Historical Data and Chart.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.73 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 26.35 (+1.4%), 50d 27.43 (-2.6%), 200d 27.43 (-2.5%); 50d above 200d
Momentum: RSI(14) 49.9 | MACD -0.257 vs signal -0.376 (histogram 0.119)
Returns: 1d -0.1% | 5d +2.2% | 1m -1.6% | 3m -8.8%
52-week range: 25.44 - 29.49 (now 31.9% of the way up)
Volatility: ATR(14) 0.24 (0.9% of price) | annualised 20d 11.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Commodities Focused
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +11.8% a year | beta to the market 0.37
Cost and size: expense ratio 0.85% | net assets 1.13B
What it is made of: Other 49.6%, Cash 47.9%, Bonds 2.5%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 40.2%, Invesco Short Term Treasury ETF 5.3%
Sector mix: Healthcare 16.8%, Industrials 15.2%, Financial services 13.7%, Consumer cyclical 11.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 2 largest holdings, 45.5% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX, TBLL
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 27.60M | fund size: 737.75M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Macro conditions are unchanged – Treasury yields are flat, the Fed target rate remains at 4.00% and there are no surprise data releases. No news items were found, and fund flows and analyst coverage are neutral. Technical indicators show the price marginally below short‑term moving averages and low volume, but no decisive breakout. Energy inventories and the EIA price outlook point to a bearish commodity price environment, which is offset by solid historical performance and a modest 2.2% yield. With no clear macro or technical catalyst, the overall stance is neutral.

**Main reasons it gave:**
- No news items found in past 24h
- Fed target unchanged at 4.00%; yields stable
- Price 2.6% below 20‑day SMA, RSI 33.1, volume 0.15× 20‑day avg
- Crude inventories up 1.1 M bbl (build); EIA forecasts WTI down ~13% over 6 mo
- Fund flows flat; analyst coverage neutral

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 29.66 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 30.45 (-2.6%), 50d 32.05 (-7.4%), 200d 29.87 (-0.7%); 50d above 200d
Momentum: RSI(14) 33.1 | MACD -0.867 vs signal -0.822 (histogram -0.045)
Returns: 1d +0.4% | 5d +1.2% | 1m -12.0% | 3m -5.2%
52-week range: 22.36 - 34.10 (now 62.2% of the way up)
Volatility: ATR(14) 0.46 (1.5% of price) | annualised 20d 20.8%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.30</summary>

```text
Fund type: Commodities Broad Basket
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +12.2% a year | beta to the market 1.04
Cost and size: expense ratio 0.85% | net assets 1.94B
What it is made of: Other 50.0%, Cash 45.2%, Bonds 2.7%, Stocks 2.1%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 41.8%, Brent Crude Future Jan 27 11.0%, Invesco Short Term Treasury ETF 5.8%, Mini Ibovespa Future Dec 26 2.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.30</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Crude oil: 418.9 million barrels, +1.1 on the week (a build), 29% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 4 largest holdings, 60.6% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX, BRNH27, TBLL, WINZ26
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 111.40M | fund size: 3.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro surprise: Treasury yields unchanged (+0.04 to +0.07) and Fed target unchanged
- Technical indicators near neutral: RSI 48.6, price below 20d/50d SMAs
- Fund flows show modest inflows: +0.2% week, +6.4% month
- Fund basics: yield 5.4% with mixed credit quality (BBB 33.9%, B 19.2%)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 91.11 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 91.26 (-0.2%), 50d 91.43 (-0.3%), 200d 94.43 (-3.5%); 50d below 200d
Momentum: RSI(14) 48.6 | MACD -0.288 vs signal -0.297 (histogram 0.010)
Returns: 1d -0.0% | 5d +1.3% | 1m -1.2% | 3m -3.9%
52-week range: 89.92 - 97.74 (now 15.3% of the way up)
Volatility: ATR(14) 0.50 (0.6% of price) | annualised 20d 7.9%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Emerging Markets Bond
Yield: 5.4%
Credit quality: BBB 33.9%, BB 25.6%, B 19.2%, A 17.3% | US government debt 87.8%
Three-year record: +7.7% a year | beta to the market 1.06
Cost and size: expense ratio 0.39% | net assets 13.57B
What it is made of: Bonds 99.2%, Cash 0.8%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.2% (25.52M) over 7d | 1 month: +6.4% (825.92M) over 30d
Shares outstanding: 150.28M | fund size: 13.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bearish insider sentiment (large speculators net short 39.7% of open interest) is offset by solid fundamentals (AA credit quality, 4.0% yield) and mixed technicals (price below 200‑day SMA indicating long‑term downtrend). Macro expectations of further rate hikes add bearish pressure, leading to a balanced view.

**Main reasons it gave:**
- Large speculators net short 39.7% of open interest (bearish sentiment)
- Fund basics: AA credit quality and 4.0% yield (solid fundamentals)
- Price below 200‑day SMA, indicating long‑term downtrend
- Market expects ~3 quarter‑point rate hikes over next two years (bearish for bonds)

<details><summary><b>News</b> — score +0.00</summary>

- [The Fed's Next Hike Is Priced, The Dot Plot Is Not (OTCMKTS:TIPS)](https://seekingalpha.com/article/4973051-the-feds-next-hike-is-priced-the-dot-plot-is-not)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  I favor Treasury bills and inflation-protected Treasuries into the Dec. 9 Fed meeting, rating SGOV and TIP Buy.
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXMWX8FpCjfQbkXAjvBehQJJeiL1cEets7CtbTh48OJIpjCqquinxFxjZCNnujbi-Qhnl_fov0IvtgybRcLXLNHHcG8F6uwlbmS4c_UD363RQPD_Ffl5TSHQ&gsessionid=h_RPipqxLYTIsJeyH-cmjGi002pnDB1DCtR6UMUt8LXXZHAc4vz8Dw)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [IEF Jun 2027 92.000 put (IEF270617P00092000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXk3-xCSJU44kqdscSPm6bB9qW1Sdlmg5caeH916jkz-46_1oHiywg7UwA8xDcp7oKmBCFICGpm2w0p0pmOb-awDNk7ZKVUa0GTY-ex7TGUppaZCE5Zlxxp1_U8stX0e3r697ANg5dbbNEGUX5_Q&gsessionid=h_RPipqxLYTIsJeyH-cmjGi002pnDB1DCtR6UMUt8LXXZHAc4vz8Dw)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Find the latest IEF Jun 2027 92.000 put (IEF270617P00092000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 91.48 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 91.22 (+0.3%), 50d 90.55 (+1.0%), 200d 93.39 (-2.0%); 50d below 200d
Momentum: RSI(14) 55.0 | MACD 0.222 vs signal 0.152 (histogram 0.070)
Returns: 1d -0.2% | 5d -0.2% | 1m +0.3% | 3m -1.4%
52-week range: 88.92 - 97.99 (now 28.2% of the way up)
Volatility: ATR(14) 0.48 (0.5% of price) | annualised 20d 6.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Long Government
Yield: 4.0%
Credit quality: AA 100.0% | US government debt 99.6%
Three-year record: +3.3% a year | beta to the market 1.17
Cost and size: expense ratio 0.15% | net assets 43.53B
What it is made of: Bonds 99.6%, Cash 0.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 39.7% of open interest (6,247,430 contracts)
Change on the week: -2.0% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 146.00M | fund size: 13.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst coverage thin (1.9% of fund) with strong buy rating and +12.5% price target
- CFTC net short 9.2% of open interest, up 0.9% week‑over‑week
- Macro data unchanged: yields marginally up, VIX down but still elevated, no policy surprise
- Technicals mixed: price above 20‑day SMA but below 50‑day and 200‑day SMA, 50‑day below 200‑day
- Fund basics moderate (P/E 16.3, 3‑yr return +16.6%/yr) with no new catalyst

<details><summary><b>News</b> — score +0.00</summary>

- [IWM Jan 2027 230.000 call (IWM270108C00230000) Seasonal Returns Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/IWM270108C00230000/seasonality/)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  IWM Jan 2027 230.000 call (IWM270108C00230000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXuPe0SNmbVN-hUWrm_d4u3QQtDlm_PEMs3ZZ9MIbeilHIDXo334TmAHffZ30jcDf7_zcSDRYZ1tWcXvH96dn5p4PcfZQ02UD5GK95OcHPPeHN3dadVII2bq4BC1FFVA&gsessionid=IFBAHM19zoRzzZZLpYX8-OthfhL4xBz8r0tJwHXYoNq8Cr9-imlFRw)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [How to Invest in Unusual Whales Subversive Democratic Trading ETF (NANC)](https://www.google.com/goto?url=CAESiAEBxCJF15k7fSPvkZld8RYDuIMIu8nEaQnNwmspurCpGuAnHK7xClk5F84bVxLImSA9IDVA5LjxmrNXsGQmwaSxIklFxhdOBe2x0IMjv96DNsWy6F-3A3-VyMY80TVScr8DGfVqoD8fIHNygbi7JsIoHiZQmqhu-4vgUz4YCraIGmUDEflPlDT_&gsessionid=IFBAHM19zoRzzZZLpYX8-OthfhL4xBz8r0tJwHXYoNq8Cr9-imlFRw)  
  <sub>The Motley Fool, 21 hours ago</sub>  
  The Unusual Whales Subversive Democratic Trading ETF (NANC +1.43%) is an exchange-traded fund (ETF) that invests in stocks bought and sold by Democratic...
- [Form 4 FT 13178 For: 29 November By Investing.com](https://www.google.com/goto?url=CAESmAEBxCJF11Cjr1GvT2sfEaHBIJxP_mkWgDMMq9tnn9USGiBmPu9ddOeUOINpCDL0wsJq9-j_l-tTGWhW6ES7CjU0lZaPZnFYogQemCLpMJZvQVxABgWyFq_r2A35pGDFkkHqwaWBpFsapV2Z7ioCmWzIYa-NoYdz4f3Z8gNyCWm6bUBR5BcxAI-a8_EcroeWO9-nuk5xnX-2Ng&gsessionid=IFBAHM19zoRzzZZLpYX8-OthfhL4xBz8r0tJwHXYoNq8Cr9-imlFRw)  
  <sub>Investing.com India, 12 hours ago</sub>  
  Registration No. 333-297413. 1940 Act No. 811-05903. SECURITIES AND EXCHANGE COMMISSION. Washington, D.C. 20549. Amendment No. 1 to Form S-6.
- [iShares Russell 2000 ETF (IWM) Price Prediction: Small-cap ETF holds above short-term support as momentum stays mixed](https://www.google.com/goto?url=CAESlgEBxCJF11I_2ezvCXe-2xZ10518EwM2REiYZblYf0EiPnwxgarjB9gvj-pJTmYOoC_9t6JKFTH1bazBPMzPxfc2a5TJPfOMhWcjV1bxdaipXuz6jZN7fc_quVEGMRASOgbNYKHKy0SsfSH65wiJWxUXT3VEqq2_-Xw_YiZlKLBr4NMhZ8qimq246sPtq16H9Ge-6Gxt7Xc&gsessionid=IFBAHM19zoRzzZZLpYX8-OthfhL4xBz8r0tJwHXYoNq8Cr9-imlFRw)  
  <sub>Blockchain News, 6 hours ago</sub>  
  iShares Russell 2000 ETF (IWM) is trading at $275.57, above its 7-day and 20-day moving averages but still below the 50-day average, leaving the near-term.
- [SanDisk (SNDK) Stock Price Prediction: Oversold bounce meets heavy resistance after earnings and split-driven rerating](https://www.google.com/goto?url=CAESpAEBxCJF14Q6ZcSn2Ev6GtwZQ3Br_GctwJavm-t8vuZk1DGfebCDqimLKoKfXtq6ecuCLHu1jZUyTROlibAun8A2t8qwpTuAzu_gpmD7lgB5v_ClKrabs-FupKlNgKe3IQA4x8dXLKsCK10pUpvUKqPMkq0I3oAxXSSP4cAeXNqHdZvJz0FYiBu-AV45rEJ5fk70GPJ56pX8guJI1JGf6pLZTB_iqg&gsessionid=IFBAHM19zoRzzZZLpYX8-OthfhL4xBz8r0tJwHXYoNq8Cr9-imlFRw)  
  <sub>Blockchain News, 6 hours ago</sub>  
  SanDisk (SNDK) is trading at $91.83 after a 6.54% 24-hour gain, but the tape still shows an oversold structure with RSI at 17.06 and momentum metrics deeply...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 274.47 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 273.64 (+0.3%), 50d 276.73 (-0.8%), 200d 279.71 (-1.9%); 50d below 200d
Momentum: RSI(14) 50.8 | MACD -2.550 vs signal -2.801 (histogram 0.252)
Returns: 1d +0.2% | 5d +7.0% | 1m -3.4% | 3m -6.6%
52-week range: 239.61 - 305.09 (now 53.2% of the way up)
Volatility: ATR(14) 5.51 (2.0% of price) | annualised 20d 31.2%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Small Blend
What it holds: P/E 16.28 | P/B 1.99 | P/S 1.23 | 3y earnings growth n/a
Yield: 1.0%
Three-year record: +16.6% a year | beta to the market 1.26
Cost and size: expense ratio 0.19% | net assets 75.49B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Glaukos Corp 0.5%, BrightSpring Health Services Inc 0.4%, JFrog Ltd Ordinary Shares 0.3%, Twist Bioscience Corp 0.3%, Moog Inc Class A 0.3%
Sector mix: Healthcare 21.0%, Financial services 18.2%, Technology 14.0%, Industrials 12.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 1.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.5% above the current prices
Holdings read: GKOS, BTSG, FROG, TWST, MOG-A
Recent rating changes among them:
  - GKOS: 2026-10-29 HC Wainwright & Co.: main, Buy -> Buy
  - BTSG: 2026-11-03 Guggenheim: main, Buy -> Buy
  - FROG: 2026-11-12 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - TWST: 2026-10-13 TD Cowen: main, Buy -> Buy
  - MOG-A: 2026-10-13 JP Morgan: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 9.2% of open interest (459,730 contracts)
Change on the week: +0.9% of open interest
Crowding: 83% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 281.05M | fund size: 77.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Treasury yields have risen modestly and the market is pricing additional Fed hikes, which pressures bond prices. LQD’s price remains below its 200‑day SMA, indicating a longer‑term downtrend, while short‑term momentum is neutral. Fund flows are flat, showing no new demand. The fund’s fundamentals (4.8% yield, strong credit quality) are stable. No major macro surprise or decisive technical break is evident, so a neutral stance is warranted.

**Main reasons it gave:**
- Treasury yields up modestly across the curve (+0.03 to +0.07 bp weekly)
- LQD price below its 200‑day SMA, showing longer‑term downtrend
- Fund flows flat over past month, indicating neutral demand
- Inflation at 3.7% and markets pricing three 0.25% Fed hikes

<details><summary><b>News</b> — score +0.00</summary>

- [Microsectors 3x Long Investment Grade Corporate Bond (LQD) ETNs (LQDU) risk](https://uk.finance.yahoo.com/quote/LQDU/risk/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  ETF summary. The index is a total return index that tracks the performance of the iShares® iBoxx $Investment Grade Corporate Bond ETF and is designed to...
- [Amplify ETFs Declares November Income Distributions for its Income ETFs](https://www.manilatimes.net/2026/11/30/tmt-newswire/globenewswire/amplify-etfs-declares-november-income-distributions-for-its-income-etfs/2480001/amp)  
  <sub>The Manila Times, 2 hours ago</sub>  
  CHICAGO, Nov. 30, 2026 (GLOBE NEWSWIRE) -- Amplify ETFs announces November income distributions for its income ETFs. ETF NameTickerAmountper Share...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 103.90 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 103.74 (+0.2%), 50d 103.40 (+0.5%), 200d 107.00 (-2.9%); 50d below 200d
Momentum: RSI(14) 52.7 | MACD 0.046 vs signal -0.016 (histogram 0.062)
Returns: 1d -0.1% | 5d +0.2% | 1m -0.3% | 3m -2.2%
52-week range: 101.83 - 111.86 (now 20.7% of the way up)
Volatility: ATR(14) 0.50 (0.5% of price) | annualised 20d 6.5%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Corporate Bond
Yield: 4.8%
Credit quality: A 46.4%, BBB 40.8%, AA 11.7%, AAA 1.2%
Three-year record: +4.1% a year | beta to the market 1.32
Cost and size: expense ratio 0.14% | net assets 32.00B
What it is made of: Bonds 99.2%, Cash 0.8%, Convertible 0.0%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 293.50M | fund size: 30.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, no decisive technical break, and mixed but modest signals from analysts, positioning, and fundamentals lead to a neutral view.

**Main reasons it gave:**
- Analyst coverage thin (1.4% weight) with 38.4% buy, 61.6% hold
- CFTC net short 11.2% of open interest, up 3.8% week over week
- Fundamentals: P/E 19.93, 3-year annualized return 16.1%, dividend yield 1.5%
- Macro: yields up modestly, VIX down to 23.6, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [RSP Has a Little-Known Sibling. EQWL Gives the S&P 100’s Giants Equal Weight](https://247wallst.com/investing/etf/2026/11/30/rsp-has-a-little-known-sibling-eqwl-gives-the-sp-100s-giants-equal-weight/)  
  <sub>24/7 Wall St., 3 hours ago</sub>  
  Invesco quietly runs a smaller sibling of the popular equal-weight S&P 500 fund, and it treats NVIDIA like any other blue chip. Its record against RSP and...
- [Invesco's EQWL ETF equally weights S&P 100 gian...](https://pluang.com/en/news-feed/rsp-dan-eqwl-etf-s-p-100-equal-weight-vs-s-p-500-equal-weight)  
  <sub>Pluang, 3 hours ago</sub>  
  The Invesco S&P 100 Equal Weight ETF (EQWL) applies equal weighting to the S&P 100 index, giving each large-cap stock an equal share, unlike typical...
- [MAPS Trading Systems joins the Iress UK Retail Service Provider network](https://www.google.com/goto?url=CAES0gEBxCJF10qW_g1tffAm8-seFVBqVPa8_3EBd-HcDQiDfAE8Lyb9JN-rmxH7o4RFEncYW1aDgHeAg9nMlZ2LbIsoJkQU3XlMFCFHDMqThOe8SiFspQc8lPnCV2J1Ya35zvrpx4tWQtb9qOC_qnVHeXcBHVf77i6vNF8__wwSvqK1zzaZ8p2HLEaPAv1TLNStW4cMQDoYg9Gn2CKQg4W48UDr5MtbICk1rEuPqt_FszQYDqNYhv0xKCDAPZpKAEfyEMD4xtMVuQC3S9Mje6fRLU4d_hE&gsessionid=r4kl0fi2o6MxKUEbI2V45s22MS_VDUdxOyRhFYa6NYvIOGLGaKvvmw)  
  <sub>The Manila Times, 7 hours ago</sub>  
  London, Nov. 30, 2026 (GLOBE NEWSWIRE) -- Iress has today announced that MAPS Trading Systems (UK) LLP ('MAPS”), a specialist exchange-traded product (ETP)...
- [SPGP: A GARP ETF With A 3-Year Lookback Problem](https://www.google.com/goto?url=CAESkwEBxCJF10SMySwUnViSDH9bqULWRiy2NUYh6b5-1BBNhLeHaTvPst898yQwXYiHXFNhf8Uhq4TEB04XEVk_w14v8HBIIkS2EHmGUmOSaDHye0KW_m5CKbXS6bHILsJs4Qlcwcno261paAkqXlSfU6Ia1b-J-MWTXHTSNEi6-UBAot2p-RTEzfeigyWT7CMvAMsQR2w&gsessionid=r4kl0fi2o6MxKUEbI2V45s22MS_VDUdxOyRhFYa6NYvIOGLGaKvvmw)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  The Invesco S&P 500 GARP ETF (SPGP) is a well-established GARP ETF with a 0.34% expense ratio and $2.13 billion in net assets.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 218.12 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 217.50 (+0.3%), 50d 215.04 (+1.4%), 200d 209.57 (+4.1%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD -0.262 vs signal -0.142 (histogram -0.120)
Returns: 1d -0.1% | 5d +5.1% | 1m -0.9% | 3m -0.6%
52-week range: 188.07 - 223.33 (now 85.2% of the way up)
Volatility: ATR(14) 3.34 (1.5% of price) | annualised 20d 22.6%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.05</summary>

```text
Fund type: Large Blend
What it holds: P/E 19.93 | P/B 2.93 | P/S 1.83 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +16.1% a year | beta to the market 0.80
Cost and size: expense ratio 0.20% | net assets 100.66B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Moderna Inc 0.3%, PTC Inc 0.3%, Accenture PLC Class A 0.3%, Gartner Inc 0.3%, Hasbro Inc 0.3%
Sector mix: Technology 16.9%, Industrials 15.1%, Financial services 13.9%, Healthcare 12.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.05</summary>

```text
Rolled up from the 5 largest holdings, 1.4% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 38.4% | hold 61.6% | sell 0.0% (mean 2.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -2.0% above the current prices
Holdings read: MRNA, PTC, ACN, IT, HAS
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - ACN: 2026-10-26 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - IT: 2026-11-06 Barclays: down, Equal-Weight -> Underweight
  - HAS: 2026-10-28 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 11.2% of open interest (2,096,958 contracts)
Change on the week: +3.8% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 155.55M | fund size: 33.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no macro surprise, technicals lack decisive breakout, and insider bearishness is moderate.

**Main reasons it gave:**
- Large speculators net short 28.8% of open interest, up 4.7% week, indicating bearish sentiment on short-term Treasuries
- Technical indicators show mixed signals: RSI 53.5, MACD slightly positive, but 50‑day SMA remains below 200‑day SMA, no decisive breakout
- Macro data: Treasury yields rose modestly across the curve, no policy surprise, VIX down but still elevated
- Fund flows flat over the past month, no net inflows or outflows

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 81.52 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 81.45 (+0.1%), 50d 81.34 (+0.2%), 200d 81.97 (-0.6%); 50d below 200d
Momentum: RSI(14) 53.5 | MACD 0.047 vs signal 0.025 (histogram 0.022)
Returns: 1d -0.1% | 5d -0.1% | 1m -0.1% | 3m -0.5%
52-week range: 81.05 - 83.18 (now 22.1% of the way up)
Volatility: ATR(14) 0.13 (0.2% of price) | annualised 20d 2.4%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Short Government
Yield: 3.6%
Credit quality: AA 100.0% | US government debt 99.8%
Three-year record: +3.9% a year | beta to the market 0.25
Cost and size: expense ratio 0.15% | net assets 27.44B
What it is made of: Bonds 99.8%, Cash 0.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 28.8% of open interest (4,467,824 contracts)
Change on the week: +4.7% of open interest
Crowding: 92% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 209.30M | fund size: 17.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals flat, positioning still net short with only a small reduction, fundamentals unchanged.

**Main reasons it gave:**
- US Treasury yields rose modestly (10‑yr +0.03% on the week)
- Inflation unchanged at 3.7% (no surprise)
- Technical trend flat: price near 20‑day SMA, below 200‑day SMA, low volume
- Large speculators net short 39.7% of OI, only -2% change week‑over‑week

<details><summary><b>News</b> — score +0.00</summary>

- [VTIP and STIP are under-appreciated (and reliable) bond ETFs – Treasury Inflation-Protected Securities](https://tipswatch.com/2026/11/30/vtip-and-stip-are-under-appreciated-and-reliable-bond-etfs/)  
  <sub>https://tipswatch.com/, 2 hours ago</sub>  
  By David Enna, Tipswatch.com I often note I am not a fan of most mutual funds and ETFs investing in Treasury Inflation-Protected Securities.
- [Taiwan's Capital TIP Customized High Dividend ETF (00919) Raises Payout to Record NT$1.25, Annualized Yield Tops 17%](https://finance.biggo.com/news/8947ea1f-dafa-4b3a-97d4-e5152372b31b)  
  <sub>BigGo Finance, 7 hours ago</sub>  
  Capital TIP Customized Taiwan Select High Dividend ETF (00919) announced its 15th preliminary distribution, estimating NT$1.25 per beneficiary unit —…
- [The Fed's Next Hike Is Priced, The Dot Plot Is Not (OTCMKTS:TIPS)](https://www.google.com/goto?url=CAESlQEBxCJF16rpe0WAlhH7qYK7bu4gvZxglZdby7Kb6Sp2O0X7tf0YA4XfHvOABtTdFFmXaPDFLY6PaFA3wLpOFY6ExCTRcFggWvAUkAb0v_ZWRhMxK4byHRCtR3_G9RVRphRgilM9JzsL-o-qpfKYGQqBr3MweYh4mwrgRb0ht3sW190FafifjEOcU1Jh_hDu5VCZ6wLbfQ&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  I favor Treasury bills and inflation-protected Treasuries into the Dec. 9 Fed meeting, rating SGOV and TIP Buy.
- [LU3454368989 ETF Price and Chart — LUXSE:LU3454368989](https://www.google.com/goto?url=CAEScwHEIkXXBSBAPoNe1zJd9bKA-bMVcnvHgo-Pdbf4QdTGBdgzrPXsm3J7r34R9AMI1G3cpwT0nB87G-3jz7qlqcjnCf5xrFvDtoQ3ihZ5fo5mo9-Sa6xZo1TKFhKeyQE4Cnr-ACL7v4zaFjz3OCoryjT3XUQ&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TradingView, 17 hours ago</sub>  
  Explore the Amundi Index Solutions SICAV - Amundi US TIPS Ultrashort -C Hedged Capitalisation chart. View LU3454368989 price history and holdings,...
- [U.S. Chess Champion Gives Thanks to Direxion’s TSXD ETF as It Cushions November Fall](https://www.google.com/goto?url=CAESrAEBxCJF1-WuETbTdbHWoSOpjH_ieKHNspXMf-63COBCGus8HvCsQOw2LqnFdx4b-uBFr2ndUvplorSP9LaQaW1oHueOYnlgCufLvjSpoYvNAUahxjZTt045LkgK1gIiMcTIrJrEl8mAMVpDsAVr6YwIg3j1pyP382SR-_WXKNN-ixu2Ey0T-8ju9zLWWU96NMsUBCwl7uPagT8aKe3wscXebcAasfSlikVsYJow&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TipRanks, 4 hours ago</sub>  
  U.S. chess champion Hikaru Nakamura will likely be given thanks to software provider AppLovin ($APP) and the Direxion Daily Semiconductors Top 5 Bear 2X ETF...
- [İş Yatırım Reports ISMDL ETF Market-Maker Transactions](https://www.google.com/goto?url=CAESqAEBxCJF18EoFRMr1KHMuMivCMyMEyiNkiDH8ocsGhhbqDlcLvWvJCd0BI_0QtJQyrDifhkxH3utCSL4Tvzd9FPmnJauFJ_cWdg6IopdVjZEvowcQjmQEDPul7GzlzX7XQH1DGmHb0JhgiNebqCimSNRgt6q01B3ANts7meD437ujshAaEtO09gJI717-Up1zHBeion5hB-AbsbHT7Iju_202b4uO8RuiGg&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TipRanks, 4 hours ago</sub>  
  Is Yatirim Menkul Degerler AS ( ($TR:ISMEN) ) just unveiled an update. İş Yatırım Menkul Değerler A.Ş. is the market maker for the ISMDL exchange-traded...
- [New Huo Discloses Details of GaoTeng Bitcoin ETF Seed Investment](https://www.google.com/goto?url=CAESsAEBxCJF1019s5u4LdhG82OlYM1M2ao2Dr-z0SG0exjVhy_K9jQNkQTIkQtg9jTGm38i3-DB1t6zspJasHMdCArhA3uWaLdeZyKlfwSrrtrT8zg45_PBfCK9FTp4W_zDkmbdfvashHxct_8ty17xCCNdqrhKz4SX9YPLkJ4mviP4AavfP1wqd20xq2oy-V5sTEOI23jQoM3_724Om06RmJwA_From4DUHDgYCayga9kfZQ&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TipRanks, 4 hours ago</sub>  
  New Huo Technology Holdings Limited ( ($HK:1611) ) has issued an update. New Huo Technology Holdings Limited, through its indirectly wholly owned subsidiary...
- [InvestSMART signs agreement to sell Intelligent Investor to TIP](https://www.google.com/goto?url=CAESrwEBxCJF1xS1Nv9tPiNzY3d8unjqPhBnMMxTVmHvS84YHKj-I0OyvrjneYxYDnmYtrSx8GHL_VK97sRRxsePFOCONV-eeCYZvb05uZzM2nxPIzY2lVbJQDK6lkWWZFfh3irfYQxrRX92WBBSmYWp5xqMMHx9QNe8vZ-HmCKQ9UUvPDCkjPrP1wy1XnsFNNkiaoXWgMmv7qdgz9NnvpbzqOKTV4y5Cex4SykUVAbU-82D&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TipRanks, 17 hours ago</sub>  
  Teaminvest Private Group Ltd ( ($AU:TIP) ) has shared an update. InvestSMART Group is an Australian digital wealth and advice platform providing low-fee...
- [Why SpaceX Stock Falls Today as Tesla Climbs — and Which Wall Street Prefers Amid Merger Talk](https://www.google.com/goto?url=CAEStQEBxCJF1zlTFlzyyHSkNYOaXkt_0VV1mX_mz16WdezXeQL-HQypC6RordUl1dYzpMGUfj76V4jit7kARcI1EwHpku4ruqbJS-GrXJFj32Gk03jg95e4pGQuGYtqEjdUdsaADvGbHWwd8G9RHwVQd_2FBdHeJmVFtw9o7fC21bxuzZ0VrHN-lX9T1Sru0w8_IBbmSaxwoCXteYgClekjlBkDZgPV5SjuHvUyBTE95FAEQ7SxFZ8L&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TipRanks, 19 minutes ago</sub>  
  Elon Musk's efforts to unite his two largest companies are receiving mixed reactions from investors on Monday. SpaceX (NASDAQ:SPCX) stock is falling about...
- [Endeavour Silver price target lowered to $11 from $14 at B. Riley](https://www.google.com/goto?url=CAESrAEBxCJF13Y-t8J9jWrAspcvEZ5DIdKOhOHNN09bXv548AaSHwTSHCssSjlnxXey6cQsnz4DD9SSxSNWb73humLX3nx_Q0St431-0A-Wjn0jLneSUP-mhFFw29s3KFFXqZbdHjCbBvZtTQiW1kcNVjNGfLVzhPKhkKSrVOeZPfH0uzish090UV1G8VmQ8IWIpqRZhzAwi-6pQ4_n3koyZYS_KljEjRFMqOfUNpfO&gsessionid=hQuFyrIXeDZrZGpM2j95sUoPVRSVyo2N9swWA9sj6WcrlMhbCLOCSw)  
  <sub>TipRanks, 1 hour ago</sub>  
  B. Riley lowered the firm's price target on Endeavour Silver (EXK) to $11 from $14 and keeps a Buy rating on the shares. Despite a sharp sell-off in gold...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 105.54 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 105.51 (+0.0%), 50d 105.25 (+0.3%), 200d 108.37 (-2.6%); 50d below 200d
Momentum: RSI(14) 50.7 | MACD -0.017 vs signal -0.058 (histogram 0.041)
Returns: 1d -0.1% | 5d -0.2% | 1m -0.9% | 3m -1.2%
52-week range: 103.98 - 111.88 (now 19.7% of the way up)
Volatility: ATR(14) 0.37 (0.3% of price) | annualised 20d 4.7%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Inflation-Protected Bond
Yield: 4.4%
Credit quality: AA 100.0% | US government debt 99.8%
Three-year record: +3.7% a year | beta to the market 0.73
Cost and size: expense ratio 0.18% | net assets 14.65B
What it is made of: Bonds 99.8%, Cash 0.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 39.7% of open interest (6,247,430 contracts)
Change on the week: -2.0% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 177.70M | fund size: 18.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; bearish positioning is offset by solid fundamentals and neutral technicals.

**Main reasons it gave:**
- Large speculators net short 35.5% of open interest (bearish positioning)
- Fund yield 4.8% and AA credit quality 100% (solid fundamentals)
- Price 81.18 above 20‑day SMA (81.01) and 50‑day SMA (80.12) but below 200‑day SMA (83.96)
- RSI 52.8 and MACD 0.235 above signal 0.166 (neutral momentum)

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  iShares 20+ Year Treasury Bond ETF (TLT) · 1.14% · -0.44% · -4.72% · -7.50% · -10.34% · -46.01% · -0.59%.
- [The Fed's Next Hike Is Priced, The Dot Plot Is Not (OTCMKTS:TIPS)](https://seekingalpha.com/article/4973051-the-feds-next-hike-is-priced-the-dot-plot-is-not)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  I favor Treasury bills and inflation-protected Treasuries into the Dec. 9 Fed meeting, rating SGOV and TIP Buy.
- [Dow, S&P 500, Nasdaq Futures Build On Thanksgiving Rally As Nvidia Hearing, Jobs Report Loom: TSLA, SPCX, MRK, JNJ, ABBV, MA Stocks In Focus](https://www.google.com/goto?url=CAES_AEBxCJF1xx-MYvetYslucKp17-86KPq81O6xmBzyrPpWDgeDUzJUvTYle1WOrYFb2ZMhqjBikDOFUmM2T8WgzyKOygwQjpVsw89DbTEp6XQgAcXfs78AISbelpMjYDH0iEHKVNOQ3KqxMBtj8MP3YIST0S18bxb0CJs-TwUa6xyOD-s7hoxTvF-FmLyPDHe34l35YfevDD2aSmIfyafEbXPtL4mlX26wNjfZUvyhAIzySD42Dj9ydDbdF7QB4IPFF_E4h9xJKhUYaaxxgWS-u53UeJzdlrJkCS61h8LlE7zvB0u0If7v9rQBo2ca6TouV4ro7FHAw9VmwUtS8A&gsessionid=WhsUuW9Jo-XVuAdm1YidQX4ZoochMO5PagCvUnfvz2lGhlDSm4msIQ)  
  <sub>TradingView, 13 hours ago</sub>  
  U.S. stock futures climbed late on Sunday as markets followed last week's gains ahead of key economic releases this week.Meanwhile, Nvidia Corp.
- [Amplify ETFs Declares November Income Distributions for its Income ETFs](https://www.google.com/goto?url=CAES0QEBxCJF16gKHWlpbxMtmUqWfXGBQGI93ijJlxIPsGn_1qcbTSo8bno4fbsXyd7-ZVF4O28Pkv4zmMd4mavYNmyZIsU6SKM-0xMO62ZjbvgW7SqCWCIyzHhRq4Ywv23H3BdPEaP7Q_0zzz-_yzIQD5HXJPAtm5xQEVQFnTwEVOySBqB7rtmxIi3lb5QrqGblXQuEiYcSIPWfbK9Z0O31kl6UWsQZNvr6YTrrPWllqdwVM88s91HWrdkVSEPOeg7obr7GTr_JC6_UkheBtSetkCf0yA&gsessionid=WhsUuW9Jo-XVuAdm1YidQX4ZoochMO5PagCvUnfvz2lGhlDSm4msIQ)  
  <sub>The Manila Times, 2 hours ago</sub>  
  CHICAGO, Nov. 30, 2026 (GLOBE NEWSWIRE) -- Amplify ETFs announces November income distributions for its income ETFs. ETF NameTickerAmountper Share...
- [Dec market outlook](https://www.google.com/goto?url=CAESgwEBxCJF1wom5mJhEq1PwDkFqd6PwBBs3swDrtz4SCo9vUSOEumb4Tp_-cKCwLZ_9fcP0lct1SIilIPAovZxrfG1AXSPgZx19fnpznhbWqU3mFNeVwfDZwrIafIAat9R8kZtI4LeGxJ8DmLM1GI7PPl9UaTwf3pHxtKzPluSPBezxzHO_Q&gsessionid=WhsUuW9Jo-XVuAdm1YidQX4ZoochMO5PagCvUnfvz2lGhlDSm4msIQ)  
  <sub>Moomoo, 15 hours ago</sub>  
  Wall Street just delivered one of its strongest weekly rallies in months. But here's the million-dollar question: Are we finally seeing a market recovery,...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXTz5nZxMXcJVdwhBtim7-yrT5x2XNsCgx2DqCLhl98MHzIhNFfygfQATxuiudncdKph6GbIAfY62Y4DDuwfgNJrPGGa7H5yp0OVOa7ZwL4Bx1HUQXBky3&gsessionid=WhsUuW9Jo-XVuAdm1YidQX4ZoochMO5PagCvUnfvz2lGhlDSm4msIQ)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [TLT Dec 2026 99.000 call (TLT261231C00099000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdwHEIkXX5HTbqT2vuq8HnPLx1Mi38a-JXQjlwen4w-iRIrxbc_yegFuWM_ZbSlRF_msZi6BEqm7KnIXxgVN856SIM5ymS5GotaYmWce-5UYt0MYBGkzf7RmjnKlMHlhCpR6Wr0iosrFhQtTjyYCn6t1duNJfddjk&gsessionid=WhsUuW9Jo-XVuAdm1YidQX4ZoochMO5PagCvUnfvz2lGhlDSm4msIQ)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Interactive Chart for TLT Dec 2026 99.000 call (TLT261231C00099000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 81.18 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 81.01 (+0.2%), 50d 80.12 (+1.3%), 200d 83.96 (-3.3%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD 0.235 vs signal 0.166 (histogram 0.069)
Returns: 1d -0.1% | 5d -0.3% | 1m -0.4% | 3m -1.6%
52-week range: 77.11 - 90.82 (now 29.7% of the way up)
Volatility: ATR(14) 0.78 (1.0% of price) | annualised 20d 11.8%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Long Government
Yield: 4.8%
Credit quality: AA 100.0% | US government debt 99.5%
Three-year record: +0.4% a year | beta to the market 2.30
Cost and size: expense ratio 0.15% | net assets 47.52B
What it is made of: Bonds 99.5%, Cash 0.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 35.5% of open interest (2,444,093 contracts)
Change on the week: -1.6% of open interest
Crowding: 35% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 109.70M | fund size: 8.91B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, no decisive technical breakout, and mixed but modest bullish signals (dollar index up, net short on USD futures decreasing, inflows) offset by overbought RSI and low volume. Overall stance remains neutral.

**Main reasons it gave:**
- US dollar index up 0.62% on the week
- CFTC data: net short on USD futures fell 7.8% week‑over‑week
- ETF share count rose 0.2% in the past week (inflows)
- Technical: price near 52‑week high, RSI 70.7 (overbought) but low volume

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.83 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 29.39 (+1.5%), 50d 29.10 (+2.5%), 200d 28.17 (+5.9%); 50d above 200d
Momentum: RSI(14) 70.7 | MACD 0.212 vs signal 0.192 (histogram 0.020)
Returns: 1d +0.4% | 5d +0.7% | 1m +2.7% | 3m +6.1%
52-week range: 26.47 - 29.83 (now 100.0% of the way up)
Volatility: ATR(14) 0.13 (0.4% of price) | annualised 20d 5.9%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Trading--Miscellaneous
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 3.2%
Three-year record: +5.4% a year | beta to the market -7.93
Cost and size: expense ratio 0.75% | net assets 481.36M
What it is made of: Cash 100.0%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 49.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 1 largest holdings, 49.5% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

```text
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 2.2% of open interest (55,775 contracts)
Change on the week: -7.8% of open interest
Crowding: 67% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.2% (982.04K) over 7d | 1 month: +9.8% (43.47M) over 30d
Shares outstanding: 16.27M | fund size: 485.29M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technicals show the price is below short‑ and long‑term averages and momentum indicators are bearish, while fundamentals remain solid with a moderate valuation and decent dividend yield. Analyst coverage is limited but strongly bullish on the small slice it covers, and positioning shows a modestly increasing net long, though it is crowded. Macro data show only modest changes with no surprises. The mixed signals lead to a neutral stance.

**Main reasons it gave:**
- Price at 85.49, below 20d SMA 87.12, 50d SMA 87.08, and 200d SMA 87.81
- RSI 44.9 and MACD -0.762, indicating bearish momentum
- Analyst consensus: 83.8% buy on 12% of fund, weighted price target +29.1% above current prices
- CFTC positioning: net long 4.3% of open interest, up 1.6% week‑over‑week, crowded long (92nd percentile)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 85.49 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 87.12 (-1.9%), 50d 87.08 (-1.8%), 200d 87.81 (-2.6%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -0.762 vs signal -0.538 (histogram -0.225)
Returns: 1d -0.5% | 5d +3.5% | 1m -3.0% | 3m -6.7%
52-week range: 79.18 - 93.19 (now 45.0% of the way up)
Volatility: ATR(14) 1.22 (1.4% of price) | annualised 20d 24.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Europe Stock
What it holds: P/E 16.72 | P/B 2.27 | P/S 1.51 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: +15.3% a year | beta to the market 0.88
Cost and size: expense ratio 0.06% | net assets 37.08B
What it is made of: Stocks 99.3%, Cash 0.5%, Other 0.2%
Largest holdings: ASML Holding NV 3.9%, Roche Holding AG Ordinary Shares new 2.2%, Shell PLC 2.0%, Novartis AG Registered Shares 1.9%, HSBC Holdings PLC 1.9%
Sector mix: Financial services 23.8%, Industrials 18.9%, Healthcare 13.5%, Technology 8.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.15</summary>

```text
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +29.1% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 4.3% of open interest (512,671 contracts)
Change on the week: +1.6% of open interest
Crowding: 92% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 282.09M | fund size: 24.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals near neutral, positioning shows no net short and a modest short‑exit, fundamentals are solid but not a catalyst.

**Main reasons it gave:**
- No macro or policy surprise this week (yields up modestly, inflation 3.7% in line with expectations)
- Technical indicators near neutral (RSI 49, price just above 20‑day SMA, MACD histogram positive but MACD still negative)
- Positioning shows net short 0% and a modest -2.2% change, indicating short exit but no strong directional bias
- Fundamentals show low valuation (P/E 13.8) and solid performance, but analyst coverage thin (22.6% of fund) and no catalyst

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 54.99 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 54.72 (+0.5%), 50d 57.19 (-3.8%), 200d 58.11 (-5.4%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -1.060 vs signal -1.156 (histogram 0.096)
Returns: 1d +1.7% | 5d +8.6% | 1m -2.8% | 3m -9.1%
52-week range: 50.62 - 61.44 (now 40.4% of the way up)
Volatility: ATR(14) 1.24 (2.2% of price) | annualised 20d 36.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Diversified Emerging Mkts
What it holds: P/E 13.83 | P/B 2.03 | P/S 1.69 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +13.3% a year | beta to the market 0.78
Cost and size: expense ratio 0.06% | net assets 153.78B
What it is made of: Stocks 95.4%, Cash 4.2%, Other 0.4%, Preferred 0.0%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 15.3%, Tencent Holdings Ltd 2.7%, Alibaba Group Holding Ltd Ordinary Shares 2.1%, MediaTek Inc 1.5%, China Construction Bank Corp Class H 1.0%
Sector mix: Technology 32.4%, Financial services 20.5%, Consumer cyclical 9.5%, Industrials 7.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 22.6% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +54.6% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 0.0% of open interest (1,102,805 contracts)
Change on the week: -2.2% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 1.42B | fund size: 77.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Japan (EWJ) · Sector or country — BULLISH, confidence 0.45

**Result:** ACCEPTED · 76 shares · submitted buy 76 EWJ @ ~89.73, stop 85.97

**In the model's own words:**

> Analyst coverage of the fund's top holdings is overwhelmingly bullish (100% buy, price target +26.8%), providing the strongest positive signal. CFTC data shows large speculators are modestly net long (3.6% of open interest) and increased their position by 1.4% this week, adding a modest bullish edge. Technicals are mixed: price sits just above the 20‑day SMA but remains below the 50‑day and 200‑day SMAs, RSI is near neutral, and volume is low, yielding a mild bearish technical bias. Fundamentals are solid with a reasonable valuation (P/E 15.14), a decent dividend yield (3.8%), and a low expense ratio (0.49%). Macro conditions show no surprise in rates or data releases, so no macro catalyst is present. The net effect is a bullish bias with moderate conviction.

**Main reasons it gave:**
- Analyst consensus: 100% buy on top holdings, weighted price target +26.8%
- CFTC data: large speculators net long 3.6% of open interest, up 1.4% week
- Technical indicators: price above 20‑day SMA but below 50‑day and 200‑day SMAs; RSI 48.7; volume 0.08× 20‑day average
- Fund fundamentals: P/E 15.14, dividend yield 3.8%, expense ratio 0.49%
- Macro: yields modestly up, dollar index +0.62% week, VIX 23.6 (moderate) – no surprise catalyst

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 89.98 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 89.49 (+0.5%), 50d 93.69 (-4.0%), 200d 92.02 (-2.2%); 50d above 200d
Momentum: RSI(14) 48.7 | MACD -1.699 vs signal -1.911 (histogram 0.212)
Returns: 1d +1.0% | 5d +7.9% | 1m -5.2% | 3m -6.2%
52-week range: 79.74 - 99.32 (now 52.3% of the way up)
Volatility: ATR(14) 1.88 (2.1% of price) | annualised 20d 37.2%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.15</summary>

```text
Fund type: Japan Stock
What it holds: P/E 15.14 | P/B 1.95 | P/S 1.31 | 3y earnings growth n/a
Yield: 3.8%
Three-year record: +15.8% a year | beta to the market 0.86
Cost and size: expense ratio 0.49% | net assets 23.40B
What it is made of: Stocks 99.2%, Cash 0.8%
Largest holdings: Mitsubishi UFJ Financial Group Inc 4.5%, Toyota Motor Corp 3.6%, Advantest Corp 3.1%, Recruit Holdings Co Ltd 3.1%, Sumitomo Mitsui Financial Group Inc 2.9%
Sector mix: Industrials 22.4%, Technology 20.6%, Financial services 19.1%, Consumer cyclical 12.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.55</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.55</summary>

```text
Rolled up from the 5 largest holdings, 17.2% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.66 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.8% above the current prices
Holdings read: 8306.T, 7203.T, 6857.T, 6098.T, 8316.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 3.6% of open interest (28,271 contracts)
Change on the week: +1.4% of open interest
Crowding: 40% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 227.85M | fund size: 20.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — BULLISH, confidence 0.40

**Result:** ACCEPTED · 97 shares · submitted buy 97 ITA @ ~70.47, stop 66.90

**In the model's own words:**

> The fund shows a moderate bullish tilt driven by a strong analyst consensus covering over half the fund with a 100% buy rating and a +17% price target, massive net inflows in the past month indicating strong demand, and a short‑term technical bias as price sits above the 20‑day and 50‑day moving averages. Fundamentals are neutral with high valuations, and macro conditions have not changed dramatically, leaving the overall view cautiously bullish.

**Main reasons it gave:**
- Analyst consensus: 100% buy across 54.8% of fund weight, weighted price target +17.2%
- Fund flows: share count surged +202% over the past month (≈$8.42B net inflow)
- Technical trend: price 1.0% above 20‑day SMA and 1.7% above 50‑day SMA
- Macro: yields rose modestly across curve; 10‑yr minus 3‑mo spread +0.78 points, VIX down 3 points to 23.6

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 70.82 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 70.09 (+1.0%), 50d 69.67 (+1.7%), 200d 75.50 (-6.2%); 50d below 200d
Momentum: RSI(14) 53.8 | MACD -0.244 vs signal -0.287 (histogram 0.044)
Returns: 1d +0.7% | 5d +7.0% | 1m -0.9% | 3m -7.0%
52-week range: 66.17 - 84.41 (now 25.5% of the way up)
Volatility: ATR(14) 1.78 (2.5% of price) | annualised 20d 33.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Industrials
What it holds: P/E 30.89 | P/B 5.67 | P/S 2.83 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +22.3% a year | beta to the market 1.03
Cost and size: expense ratio 0.37% | net assets 12.22B
What it is made of: Stocks 100.0%, Cash 0.1%
Largest holdings: GE Aerospace 20.0%, RTX Corp 17.2%, Boeing Co 6.8%, Lockheed Martin Corp 5.7%, Northrop Grumman Corp 5.1%
Sector mix: Industrials 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 54.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.2% above the current prices
Holdings read: GE, RTX, BA, LMT, NOC
Recent rating changes among them:
  - GE: 2026-10-21 UBS: main, Buy -> Buy
  - RTX: 2026-10-21 UBS: main, Neutral -> Neutral
  - BA: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - LMT: 2026-11-04 Guggenheim: init, ? -> Buy
  - NOC: 2026-10-27 Bernstein: main, Market Perform -> Market Perform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.85</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.85</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.85</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.7% (-91.05M) over 7d | 1 month: +202.0% (8.42B) over 30d
Shares outstanding: 177.79M | fund size: 12.59B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — BULLISH, confidence 0.30

**Result:** ACCEPTED · 119 shares · submitted buy 119 EWC @ ~57.50, stop 55.57

**In the model's own words:**

> Slightly bullish based on positive macro surprise and strong analyst view, tempered by weak technicals and flat flows.

**Main reasons it gave:**
- Canada Q3 GDP grew 2.2% vs 1.5% forecast (positive macro surprise)
- Analyst coverage of top holdings (29.5% weight) shows 87.2% buy rating and +12.9% price target
- Fund fundamentals: P/E 18.9, 3-year annualized return +21.1% per year
- Technical indicators: price below 20‑day SMA, RSI 43.9, MACD negative (weak momentum)
- Fund flows flat (0% change in share count)

<details><summary><b>News</b> — score +0.20</summary>

- [Canada's Q3 economic growth outpaces forecasts, GDP rises 2.2% (EWC:NYSEARCA)](https://seekingalpha.com/news/4677305-canadas-q3-economic-growth-outpaces-forecasts-gdp-rises-22?source=generic_rss)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Canada GDP grew at a 2.2% annualized rate in Q3 2026, above the 1.5% forecast.
- [ChartWatch ASX Scans: Bapcor, IDP Education, A2 Milk Company, Bravura Solutions, Global X Cybersecurity ETF](https://www.marketindex.com.au/news/chartwatch-asx-scans-bapcor-idp-education-a2-milk-company-bravura-solutions-global-x-cybersecurity-etf)  
  <sub>Market Index, 16 hours ago</sub>  
  In today's Scan Lists: Bapcor (BAP), Global X Cybersecurity ETF (BUGG), Bravura Solutions (BVS), Credit Corp Group (CCP), Energy World Corporation (EWC),...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.20</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 57.62 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 58.81 (-2.0%), 50d 59.44 (-3.1%), 200d 58.65 (-1.8%); 50d above 200d
Momentum: RSI(14) 43.9 | MACD -0.928 vs signal -0.779 (histogram -0.149)
Returns: 1d -0.3% | 5d +5.0% | 1m -6.4% | 3m -6.2%
52-week range: 52.14 - 62.64 (now 52.2% of the way up)
Volatility: ATR(14) 0.96 (1.7% of price) | annualised 20d 24.8%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.92 | P/B 2.74 | P/S 2.65 | 3y earnings growth n/a
Yield: 1.2%
Three-year record: +21.1% a year | beta to the market 0.73
Cost and size: expense ratio 0.50% | net assets 7.58B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Royal Bank of Canada 9.1%, The Toronto-Dominion Bank 6.7%, Shopify Inc Registered Shs -A- Subord Vtg 6.2%, Bank of Montreal 3.8%, Canadian Natural Resources Ltd 3.8%
Sector mix: Financial services 40.4%, Energy 18.5%, Basic materials 13.1%, Technology 9.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 29.5% of the fund by weight
Ratings by weight: buy 87.2% | hold 12.8% | sell 0.0% (mean 2.20 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.9% above the current prices
Holdings read: RY, TD, SHOP, BMO.TO, CNQ.TO
Recent rating changes among them:
  - RY: 2025-08-29 Argus Research: main, Buy -> Buy
  - TD: 2026-06-01 RBC Capital: main, Outperform -> Outperform
  - SHOP: 2026-11-05 Argus Research: reit, Buy -> Buy
  - BMO.TO: 2026-05-28 RBC Capital: main, Sector Perform -> Sector Perform
  - CNQ.TO: 2026-03-12 Goldman Sachs: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 94.80M | fund size: 5.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — NEUTRAL, confidence 0.20

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technicals show GDX trading below its 20‑day, 50‑day and 200‑day moving averages and a modestly bearish RSI, while momentum indicators are weak; fundamentals are slightly bearish given a low price near the 52‑week low and a macro backdrop of a stronger dollar and modestly higher yields that weigh on gold miners; analyst coverage is uniformly bullish with a 100% buy rating and a +23.6% price target, and fund flows indicate a modest net inflow over the past month despite a recent week of outflows, resulting in a balanced view and a neutral bias.

**Main reasons it gave:**
- Price below 20‑day SMA (78.14 vs 79.52) and also below 50‑day and 200‑day SMAs
- Analyst ratings: 100% buy, weighted price target +23.6% above current price
- Fund flows: 1‑month net share increase of +2.3% ($573M) despite 1‑week outflow of -2.4% ($614M)
- Macro: US dollar index up 0.62% on the week and 10‑year Treasury yield up 3 bps

<details><summary><b>News</b> — score +0.00</summary>

- [GDX Nov 2026 88.000 call (GDX261130C00088000) Seasonal Returns Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/GDX261130C00088000/seasonality/)  
  <sub>Yahoo! Finance Canada, 1 hour ago</sub>  
  GDX Nov 2026 88.000 call (GDX261130C00088000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Form 4 VanEck Gold Miners ETF For: 29 November By Investing.com](https://uk.investing.com/news/stock-market-news/form-4-vaneck-gold-miners-etf-for-29-november-93CH-5007490)  
  <sub>Investing.com UK, 21 hours ago</sub>  
  The information in this preliminary pricing supplement is not complete and may be changed. We may not sell these Notes until the pricing supplement,...
- [European ETF Market Wrap: Flows, Performance and Leaders | Week 48, 2026](https://www.google.com/goto?url=CAESoQEBxCJF11_mVjRKWk4u8JGGNqlPx84G7OuYF5LAARUDuAajblXSAuV6yVeTa-Xz7U5xotT7nKNQ9IMhHNyfOvno_zsYNB9RY117Bj4zXVIHF26q58zREX2ftWgJFgoS9bJuFPQiyOvcfBsq6MKadImGdobLzj57sAUNLPp81TIkCMiNaAB8-7r6FU9xREpx53XJo5q08QZxHS990-_zrKJtcg&gsessionid=TDCxX5kX-zp3VznInZa0ndgQ6wysYgpk_A-vOyvlXGmV5Y3cIJWMsQ)  
  <sub>ETF Express, 4 hours ago</sub>  
  Here's a recap of European ETF activity between November 23 and November 27, from our data partners, Trackinsight, covering flows and performance across...
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXYE0I2taV8HHGR7rrw4kudHQGMhurp0JXHg5vtu60lF61Z7zpkZ81199hd-Z8aNmg76Hf268fZUrCqb-qPIckBR-Ep91fX4T1tyVVpKshSQLv3IEhgXMkOUZMj9z8&gsessionid=TDCxX5kX-zp3VznInZa0ndgQ6wysYgpk_A-vOyvlXGmV5Y3cIJWMsQ)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Sprott Uranium Miners ETF (URNM) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXDblu1kjmqJJy3LD4p9BBdVMvOCNNp5RIxkIY21gy0QvGjZJjoWqnWxX5TJnPEqDeyorOvYXf-yxd9EXWyp9Q-la31eAf7lYCTNmUgWJYCyOlmHJ-xPq1NOqPMyoufg&gsessionid=TDCxX5kX-zp3VznInZa0ndgQ6wysYgpk_A-vOyvlXGmV5Y3cIJWMsQ)  
  <sub>Yahoo Finance Singapore, 9 hours ago</sub>  
  Find the latest Sprott Uranium Miners ETF (URNM) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Multi Units Luxembourg - Amundi STOXX Europe 600 Energy Screened UCITS ETF Inc (OIGS.F) Seasonal returns chart](https://www.google.com/goto?url=CAEScQHEIkXXmgLMRNpJYykbMpqV0Ax0qzG96h7H_eE37N7H-_9wlv2H3wmxps1sXHDHGAfhu843BiIfwx3A-2X8XBPirTbkXh9ubBDalkom5KClfSazurNCPNJlKlAO_ZP6Sy4hgdzzVTMcDKHaoiSU7dZ7&gsessionid=TDCxX5kX-zp3VznInZa0ndgQ6wysYgpk_A-vOyvlXGmV5Y3cIJWMsQ)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Multi Units Luxembourg - Amundi STOXX Europe 600 Energy Screened UCITS ETF Inc (OIGS.F) seasonal returns chart provides the mean and median returns by month...
- [iShares Edge MSCI Europe Momentum Factor UCITS ETF EUR (Acc) (CEMR.F) Seasonal returns chart](https://www.google.com/goto?url=CAEScQHEIkXXehMb5I3vMe6TLhDFGXhe1szoIFw7B_FDD1x9iZtbXyUnIGb8tIfr7BXwOESITxovmppfXNGma84STybXzXePIkTh0iAD3afq3OrLZtXVfcfdZis2uVczBNt9dgcAUFf1y6XcAiArC_KBxfSH&gsessionid=TDCxX5kX-zp3VznInZa0ndgQ6wysYgpk_A-vOyvlXGmV5Y3cIJWMsQ)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  iShares Edge MSCI Europe Momentum Factor UCITS ETF EUR (Acc) (CEMR.F). 9.18 +0.17 (+1.90%). At close: 30 June at 15:11:24 CEST...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 78.14 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 79.52 (-1.7%), 50d 83.99 (-7.0%), 200d 88.40 (-11.6%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -2.764 vs signal -2.826 (histogram 0.062)
Returns: 1d -1.3% | 5d +14.2% | 1m -3.9% | 3m -20.7%
52-week range: 68.40 - 115.84 (now 20.5% of the way up)
Volatility: ATR(14) 3.82 (4.9% of price) | annualised 20d 69.3%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Equity Precious Metals
What it holds: P/E 12.25 | P/B 2.71 | P/S 3.99 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +40.1% a year | beta to the market 0.98
Cost and size: expense ratio 0.51% | net assets 23.82B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Newmont Corp 11.6%, Agnico Eagle Mines Ltd 11.3%, Barrick Mining Corp 8.2%, Wheaton Precious Metals Corp 5.5%, Franco-Nevada Corp 5.5%
Sector mix: Basic materials 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 42.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.6% above the current prices
Holdings read: NEM, AEM.TO, ABX.TO, WPM.TO, FNV.TO
Recent rating changes among them:
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - AEM.TO: 2026-11-02 Freedom Broker: up, Hold -> Buy
  - ABX.TO: 2026-11-10 JP Morgan: main, Overweight -> Overweight
  - WPM.TO: 2026-10-08 UBS: main, Buy -> Buy
  - FNV.TO: 2026-11-12 HC Wainwright & Co.: reit, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.15</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.4% (-614.27M) over 7d | 1 month: +2.3% (573.37M) over 30d
Shares outstanding: 323.20M | fund size: 25.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — NEUTRAL, confidence 0.20

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows a bullish analyst consensus (+33.6% target) but recent sector news (AI‑stock sell‑off) and short‑term technical weakness (price below 20‑day and 50‑day SMAs) offset that upside. Macro conditions are unchanged and fund flows are flat, leaving the overall stance neutral with modest conviction.

**Main reasons it gave:**
- AI stocks sell‑off reported, indicating negative sentiment for tech‑software sector
- Price at $98.46 is below 20‑day SMA (98.69) and 50‑day SMA (104.56), showing short‑term bearish trend
- Analysts rate 42.2% of fund holdings as Buy with a weighted price target +33.6%
- Fund flows flat over the past month, implying no net demand shift

<details><summary><b>News</b> — score -0.15</summary>

- [AI Stocks Just Suffered a Brutal Sell-Off. These 4 ETFs Could Be Big Winners by 2030.](https://www.theglobeandmail.com/investing/markets/stocks/IGV-A/pressreleases/9050624/ai-stocks-just-suffered-a-brutal-sell-off-these-4-etfs-could-be-big-winners-by-2030/)  
  <sub>The Globe and Mail, 7 hours ago</sub>  
  Detailed price information for Ishares Expanded Tech-Software Sector ETF (IGV-A) from The Globe and Mail including charting and trades.
- [What Is Going on With Oracle Stock on Monday?](https://www.google.com/goto?url=CAESnwEBxCJF1xugyKFCcy_K0_iHqojwUOeWGsiKhsI9W8KCfKJ74u1G0XR3spGWhvyg8fjd7Un_NrERKJD7qAD9Fc41f09PJOILwu7QYlnVRwYoZi1GalD3HWa8_-SbycE3aBUAejSOSLL3zSBFHilN39e3GKORqOpoqelODYibNY8TSil9Z1bWACI8VTamaCPmboO351BbKq3Y70Z53Z7PG5E&gsessionid=c5zZXMbjE0rFdfT6v6ZbnMyuJgqxv-J7fA2RuVu2kvapGv6B6wggYg)  
  <sub>Benzinga, 44 minutes ago</sub>  
  Oracle stock gained more than 2% in Monday premarket trading as tech shares rebounded and Ariel Investments' Charlie Bobrinskoy called its valuation...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXh1ONgNGqE4YTfWUe4vF-TMtWiiEKeTkOiTnv90A4XZLepl64gSzJOQEeDoLShf2Cv3nDv7T1gmf8xEPkQvL_SRarN0-B63DQAIpqADla9VsV716M1tFrtg&gsessionid=c5zZXMbjE0rFdfT6v6ZbnMyuJgqxv-J7fA2RuVu2kvapGv6B6wggYg)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Jensen Huang’s Congress Hearings, Reports From Marvell And Salesforce To Keep AI Investors Busy This Week](https://www.google.com/goto?url=CAES4gEBxCJF17up4xw0J6Sy2Ni5rVEuuYJjXHr5JsoIDzR_2Kju7PtlBzHQwj2u2ppEC4h5oIM5CmMTFiKf_68WBEI8XurM_2OjX9yLiAq10ChJ4LORLiwOHC-mfATukh02NfJUhKPcFesSPGOWL9XEM-QDtvgOov04StcfB-6Y2Hx7DNX0IYSw4e5E5jUIsf_l9nYq9hrNTzcJADml_8AHyuhcn50A-NMj1AFJlmDH5GyBNBvvytZcejXkM1pYFHPtWFW8edy3irKLHFTFdpkXvFv3d8HmwWIx7DcxNkDHLrunILvH&gsessionid=c5zZXMbjE0rFdfT6v6ZbnMyuJgqxv-J7fA2RuVu2kvapGv6B6wggYg)  
  <sub>TradingView, 9 hours ago</sub>  
  Traders are entering a crucial week as Nvidia (NVDA) CEO Jensen Huang appears before Congress to answer questions about the company's links to a suspected...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.15</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 98.46 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 98.69 (-0.2%), 50d 104.56 (-5.8%), 200d 94.75 (+3.9%); 50d above 200d
Momentum: RSI(14) 46.2 | MACD -2.549 vs signal -2.676 (histogram 0.127)
Returns: 1d +1.0% | 5d +7.4% | 1m -8.8% | 3m -10.5%
52-week range: 74.67 - 112.67 (now 62.6% of the way up)
Volatility: ATR(14) 3.18 (3.2% of price) | annualised 20d 36.3%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Technology
What it holds: P/E 30.79 | P/B 7.22 | P/S 8.03 | 3y earnings growth n/a
Yield: 0.0%
Three-year record: +8.6% a year | beta to the market 1.25
Cost and size: expense ratio 0.38% | net assets 13.46B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Palo Alto Networks Inc 9.1%, Palantir Technologies Inc Ordinary Shares - Class A 9.0%, Microsoft Corp 8.8%, CrowdStrike Holdings Inc Class A 8.6%, Oracle Corp 6.7%
Sector mix: Technology 94.4%, Communication services 3.6%, Financial services 1.7%, Consumer cyclical 0.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 42.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +33.6% above the current prices
Holdings read: PANW, PLTR, MSFT, CRWD, ORCL
Recent rating changes among them:
  - PANW: 2026-11-12 Jefferies: main, Buy -> Buy
  - PLTR: 2026-11-04 Barclays: main, Overweight -> Overweight
  - MSFT: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - CRWD: 2026-11-09 Bernstein: main, Market Perform -> Market Perform
  - ORCL: 2026-11-02 Stephens & Co.: up, Equal-Weight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 12.50M | fund size: 1.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — NEUTRAL, confidence 0.10

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technicals show the price below the 20‑day, 50‑day and 200‑day SMAs, a negative MACD histogram and RSI under 50, indicating bearish momentum, while volume is far below average. Analyst coverage of the top holdings is tilted sell, with a median rating of 3.44 (near “sell”) and a weighted price‑target 6.5% below current levels, adding further downside bias. The fund’s fundamentals are modestly positive – a reasonable P/E of 20.4, a 2.9% dividend yield and a solid three‑year annualized return of 11.5% – which tempers the bearish technical and analyst signals. No fresh news and flat fund flows suggest no new demand pressure. With no macro surprise and mixed signals, the overall stance is neutral with low conviction.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs
- Analyst rating mean 3.44 (sell bias) and weighted price target -6.5%
- Flat fund flows: share count unchanged over the past week and month
- Fund fundamentals moderate: P/E 20.37, dividend yield 2.9%, three‑year return 11.5%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.35</summary>

```text
Last close 27.92 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 28.48 (-2.0%), 50d 28.65 (-2.6%), 200d 28.96 (-3.6%); 50d below 200d
Momentum: RSI(14) 44.1 | MACD -0.431 vs signal -0.346 (histogram -0.086)
Returns: 1d +0.1% | 5d +4.5% | 1m -5.8% | 3m -7.0%
52-week range: 25.58 - 30.43 (now 48.2% of the way up)
Volatility: ATR(14) 0.41 (1.5% of price) | annualised 20d 22.2%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Focused Region
What it holds: P/E 20.37 | P/B 2.63 | P/S 3.35 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: +11.5% a year | beta to the market 0.94
Cost and size: expense ratio 0.50% | net assets 1.25B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: BHP Group Ltd 14.3%, Commonwealth Bank of Australia 13.7%, National Australia Bank Ltd 6.3%, Westpac Banking Corp 6.2%, ANZ Group Holdings Ltd 6.0%
Sector mix: Financial services 43.9%, Basic materials 22.9%, Consumer cyclical 6.6%, Healthcare 6.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score -0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score -0.25</summary>

```text
Rolled up from the 5 largest holdings, 46.5% of the fund by weight
Ratings by weight: buy 0.0% | hold 57.4% | sell 42.6% (mean 3.44 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -6.5% above the current prices
Holdings read: BHP.AX, CBA.AX, NAB.AX, WBC.AX, ANZ.AX
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 63.60M | fund size: 1.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — NEUTRAL, confidence 0.10

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The XLK ETF shows mixed signals. Analyst coverage is overwhelmingly bullish (100% buy on more than half the fund weight with a +34% price target), but the fund’s valuation metrics (P/E 31.7, P/B 11.6, P/S 8.9) are high, suggesting overvaluation. Technicals show the price trading below its 20‑day and 50‑day SMAs, RSI below 50 and weak volume, indicating a modest bearish bias. Recent news is mildly positive (hedge funds returning to U.S. equities) and fund flows are flat, offering no clear directional pressure. With no macro surprise or decisive technical break, the overall stance remains neutral.

**Main reasons it gave:**
- Analyst coverage: 100% buy on 51.5% of fund weight, price target +34.2% above current price
- Fundamental valuations: P/E 31.66, P/B 11.55, P/S 8.87 indicate high valuation
- Technical trend: price below 20‑day SMA (-2.1%) and 50‑day SMA (-10.8%) with RSI 43.5 and low volume
- Fund flows: flat share count over the past week and month, implying no net demand
- Macro news: hedge funds resumed buying U.S. equities, hinting at modest sector optimism

<details><summary><b>News</b> — score +0.15</summary>

- [RSPT: A Lot Of SMH's Upside, A Fraction Of The Pain - Upgrade (NYSEARCA:RSPT)](https://seekingalpha.com/article/4972886-rspt-a-lot-of-smhs-upside-a-fraction-of-the-pain-upgrade?source=feed_tag_etf_analysis)  
  <sub>Seeking Alpha, 12 hours ago</sub>  
  Upgrade Invesco S&P 500 Equal Weight Technology ETF (RSPT) to Buy: its balanced exposure offers a measured way to accumulate AI and technology.
- [Hedge funds buy U.S. stocks for first time in four weeks](https://www.tradingview.com/news/seekingalpha:3748e6d78094b:0-hedge-funds-buy-u-s-stocks-for-first-time-in-four-weeks/)  
  <sub>TradingView, 58 minutes ago</sub>  
  Hedge funds returned to buying U.S. equities for the first time in four weeks during the week ended Nov. 26, with purchases concentrated in index and...
- [ChatGPT at 4: 10 Best-Performing Tech Stocks Since Launch - NVIDIA (NASDAQ:NVDA)](https://www.google.com/goto?url=CAESsQEBxCJF18az1zx-tKMjcCN0L1uVSVElv8soEgBIofjIDRfZpibFxpHwsJQG7ntZFNkjYPTUfugyPSxhLuigaAt5f-VLv05vV8vpfPyGtc_YjWJFCxL0gVjiMqfHSPRaWCt_qCHO74AWZCb38YfaHQ6KJ7MRowSeEkAg0uXG6OABLQAt_r-YNId6kteO1EpGQE7_zrn0tV0CwZvpIPK0vcInaSFuWGfQVKbPwnLkIlgBHhk&gsessionid=JEpyIPmx9LwwPcjkLX7LO9w8pg-v4SPr-7cCeuiHNLlouun6pYcUpw)  
  <sub>Benzinga, 1 hour ago</sub>  
  Nvidia ranks only seventh among the best performing tech stocks four years after ChatGPT's launch. See the countdown to a 2192% leader.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.15</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 162.15 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 165.58 (-2.1%), 50d 181.77 (-10.8%), 200d 171.74 (-5.6%); 50d above 200d
Momentum: RSI(14) 43.5 | MACD -6.603 vs signal -6.741 (histogram 0.138)
Returns: 1d +1.2% | 5d +8.8% | 1m -14.1% | 3m -13.1%
52-week range: 127.50 - 202.00 (now 46.5% of the way up)
Volatility: ATR(14) 6.57 (4.0% of price) | annualised 20d 60.0%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.30</summary>

```text
Fund type: Technology
What it holds: P/E 31.66 | P/B 11.55 | P/S 8.87 | 3y earnings growth n/a
Yield: 0.5%
Three-year record: +21.0% a year | beta to the market 1.56
Cost and size: expense ratio 0.08% | net assets 118.67B
What it is made of: Stocks 100.0%, Cash 0.1%
Largest holdings: Apple Inc 15.3%, NVIDIA Corp 15.1%, Microsoft Corp 11.8%, Broadcom Inc 4.7%, Advanced Micro Devices Inc 4.5%
Sector mix: Technology 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.75</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.75</summary>

```text
Rolled up from the 5 largest holdings, 51.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.68 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.2% above the current prices
Holdings read: AAPL, NVDA, MSFT, AVGO, AMD
Recent rating changes among them:
  - AAPL: 2026-11-11 China Renaissance: up, Hold -> Buy
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - MSFT: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 272.06M | fund size: 44.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — NEUTRAL, confidence 0.10

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> While recent consumer‑sector optimism and a strongly bullish analyst consensus on the fund’s top holdings suggest upside, the fund’s elevated valuations, mixed technical signals and flat fund flows temper the outlook; macro conditions remain unchanged, so a neutral stance is maintained.

**Main reasons it gave:**
- Hedge funds resumed buying U.S. equities for the first time in four weeks, indicating broader market demand
- Consumer ETFs posted a green week as consumer stocks rallied, supporting the sector exposure
- Technicals: price above 20‑day (+1.2%) and 50‑day (+4.4%) SMAs but 50‑day SMA below 200‑day SMA and MACD histogram negative, suggesting mixed trend
- Analyst consensus: 100% buy coverage for 54% of the fund, weighted price target +14.2% above current price

<details><summary><b>News</b> — score +0.30</summary>

- [Hedge funds buy U.S. stocks for first time in four weeks](https://www.tradingview.com/news/seekingalpha:3748e6d78094b:0-hedge-funds-buy-u-s-stocks-for-first-time-in-four-weeks/)  
  <sub>TradingView, 60 minutes ago</sub>  
  Hedge funds returned to buying U.S. equities for the first time in four weeks during the week ended Nov. 26, with purchases concentrated in index and...
- [Cyber Monday: AI agents to star on the year's biggest shopping day (XRT:NYSEARCA)](https://seekingalpha.com/news/4677136-cyber-monday-ai-agents-to-star-on-the-years-biggest-shopping-day)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Adobe expects Cyber Monday 2026 U.S. online sales to hit $15.1B, up 6.2%, its first $15B day; AI-referred retail traffic could rise 88%.
- [Consumer ETFs Wrapped Up A Green Week As ANF, KSS, DKS Lead Gains: URBN, BJ, MTN Lag](https://www.google.com/goto?url=CAESzAEBxCJF19a4pCrranMKr44qSfs_dkM-edLTwpKIEAHSokQOAPu3fV1o2W57wVtVq-VixmvxGrod0vmmHoUqiIYy_EYmuQ3sEQsf9SywelNxjq_x59OxUKwsI0Lq_mAQjykbKQk0GMsG2098n3cI_IXSHWFmHXpry6sf1ZHG65ZbkwN0KM5fZR0G3Qkxq0Fs8_yueLIH91VLQ8_o13iEKNBLNG44bO4HbfVefehPSwg5IBQo2zwE-YXRiRBZ7HEpvhk4YOP_9iKR9Pe46O0&gsessionid=_8Z2DGTFS3ieLe381073KoRhox_p0mWJNjethVuiWFU98bRQxhc3uQ)  
  <sub>Stocktwits, 6 hours ago</sub>  
  Consumer stocks rallied last week as the broader market saw a strong Thanksgiving week. Abercrombie & Fitch (ANF), Kohl's (KSS) and Dick's Sporting Goods...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.30</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.10</summary>

```text
Last close 119.96 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 118.57 (+1.2%), 50d 114.87 (+4.4%), 200d 115.37 (+4.0%); 50d below 200d
Momentum: RSI(14) 56.6 | MACD 0.770 vs signal 0.849 (histogram -0.080)
Returns: 1d -0.0% | 5d +6.7% | 1m +3.2% | 3m +2.9%
52-week range: 105.66 - 124.52 (now 75.8% of the way up)
Volatility: ATR(14) 2.69 (2.2% of price) | annualised 20d 34.7%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 24.15 | P/B 5.62 | P/S 2.30 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +13.4% a year | beta to the market 1.10
Cost and size: expense ratio 0.08% | net assets 22.40B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Amazon.com Inc 21.3%, Tesla Inc 18.8%, The Home Depot Inc 5.5%, McDonald's Corp 4.5%, TJX Companies Inc 4.1%
Sector mix: Consumer cyclical 98.8%, Technology 1.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.90</summary>

```text
Rolled up from the 5 largest holdings, 54.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.79 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.2% above the current prices
Holdings read: AMZN, TSLA, HD, MCD, TJX
Recent rating changes among them:
  - AMZN: 2026-11-03 Freedom Broker: main, Buy -> Buy
  - TSLA: 2026-11-05 GLJ Research: reit, Sell -> Sell
  - HD: 2026-11-10 Bernstein: main, Market Perform -> Market Perform
  - MCD: 2026-11-06 Argus Research: main, Buy -> Buy
  - TJX: 2026-11-10 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 120.25M | fund size: 14.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Argentina (ARGT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The ETF shows mixed signals: technicals are bearish with price below several moving averages and modest momentum, but fundamentals are relatively cheap and the fund has delivered solid 3‑year returns. Analysts covering about half of the holdings are uniformly bullish with a sizeable price target upside, while recent fund flows over the past month are net positive. Macro data and recent news show no surprise or clear directional catalyst, leading to a neutral overall stance.

**Main reasons it gave:**
- Price below 20‑day SMA (71.77) and 50‑day SMA (80.90) indicating downtrend
- Analyst coverage 51.1% of fund, 100% buy rating, weighted price target +65.7%
- 1‑month fund flow +6.2% (≈38.14 M shares) showing net inflow
- News article notes divergent sentiment and no clear price positioning

<details><summary><b>News</b> — score +0.00</summary>

- [Technical Reactions to ARGT Trends in Macro Strategies](https://news.stocktradersdaily.com/news_release/52/Technical_Reactions_to_ARGT_Trends_in_Macro_Strategies_112926060601_1795993561.html)  
  <sub>Stock Traders Daily, 21 hours ago</sub>  
  Key findings for Global X Msci Argentina Etf (NASDAQ: ARGT). Divergent Sentiment Readings Across Horizons Indicate Choppiness; No clear price positioning...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 70.93 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 71.77 (-1.2%), 50d 80.90 (-12.3%), 200d 89.57 (-20.8%); 50d below 200d
Momentum: RSI(14) 41.8 | MACD -3.911 vs signal -4.327 (histogram 0.416)
Returns: 1d +1.6% | 5d +9.9% | 1m -12.9% | 3m -25.0%
52-week range: 64.56 - 102.94 (now 16.6% of the way up)
Volatility: ATR(14) 2.36 (3.3% of price) | annualised 20d 41.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.90 | P/B 1.59 | P/S 1.22 | 3y earnings growth n/a
Yield: 1.3%
Three-year record: +12.8% a year | beta to the market 0.44
Cost and size: expense ratio 0.59% | net assets 620.12M
What it is made of: Stocks 100.0%, Cash 0.1%
Largest holdings: MercadoLibre Inc 22.2%, YPF SA ADR 10.6%, Vista Energy SAB de CV ADR 8.2%, Grupo Financiero Galicia SA ADR 5.4%, Pampa Energia SA ADR 4.8%
Sector mix: Consumer cyclical 28.3%, Energy 22.6%, Financial services 13.7%, Basic materials 10.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 51.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.55 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +65.7% above the current prices
Holdings read: MELI, YPF, VIST, GGAL, PAM
Recent rating changes among them:
  - MELI: 2026-11-11 UBS: main, Neutral -> Neutral
  - YPF: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - VIST: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - GGAL: 2026-10-13 UBS: main, Neutral -> Neutral
  - PAM: 2026-11-02 JP Morgan: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.2% (-7.64M) over 7d | 1 month: +6.2% (38.14M) over 30d
Shares outstanding: 9.20M | fund size: 652.60M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as macro environment is stable, technicals show no decisive break, fund flows are flat, and fundamentals are unchanged. Analyst view is bullish but only covers ~40% of the fund, so it does not outweigh the other neutral signals.

**Main reasons it gave:**
- Analyst coverage of top holdings (39.6% weight) shows 100% buy rating and +26.8% price target
- Fund flows flat over past month (0% change), indicating neutral demand
- Technical indicators: price below 20‑day, 50‑day, 200‑day SMAs; low volume; RSI 45.6; MACD slight positive but no decisive break
- Macro environment stable: yields modestly up, no policy surprise, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [EIS PB Bond Aggregate EUR Short Term I (0P00014Z4Y.F) Seasonal returns chart - Yahoo Finance](https://sg.finance.yahoo.com/quote/0P00014Z4Y.F/seasonality/)  
  <sub>Yahoo Finance Singapore, 4 hours ago</sub>  
  EIS PB Bond Aggregate EUR Short Term I (0P00014Z4Y.F). 551.29 -0.09 (-0.02%). As of 26 November at 10:00:00 pm GMT+1. Market open.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 108.85 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 109.56 (-0.6%), 50d 116.30 (-6.4%), 200d 122.16 (-10.9%); 50d below 200d
Momentum: RSI(14) 45.6 | MACD -3.156 vs signal -3.251 (histogram 0.095)
Returns: 1d +0.5% | 5d +7.2% | 1m -8.2% | 3m -11.4%
52-week range: 101.51 - 137.69 (now 20.3% of the way up)
Volatility: ATR(14) 2.64 (2.4% of price) | annualised 20d 39.8%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.09 | P/B 2.45 | P/S 2.45 | 3y earnings growth n/a
Yield: 1.6%
Three-year record: +27.6% a year | beta to the market 0.98
Cost and size: expense ratio 0.59% | net assets 838.23M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Teva Pharmaceutical Industries Ltd 12.6%, Bank Leumi Le-Israel BM 8.6%, Bank Hapoalim BM 7.8%, Elbit Systems Ltd 5.6%, Tower Semiconductor Ltd 5.1%
Sector mix: Financial services 34.6%, Technology 18.0%, Healthcare 13.1%, Industrials 10.8%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 39.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.8% above the current prices
Holdings read: TEVA.TA, LUMI.TA, POLI.TA, ESLT.TA, TSEM.TA
Recent rating changes among them:
  - TEVA.TA: 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - ESLT.TA: 2026-10-05 Jefferies: main, Hold -> Hold
  - TSEM.TA: 2026-11-03 Wedbush: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 2.55M | fund size: 277.56M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The macro backdrop shows no surprise in rates or data, keeping the overall market environment neutral. Fund fundamentals are modestly attractive (P/E 13.4, yield 3.4%) but not a strong catalyst. Analyst coverage is positive for roughly half the fund (57.7% buy, +14.9% price target) yet only covers 46.6% of assets, limiting its impact. Technicals show the price below short‑term moving averages, RSI at 40 and a negative MACD, indicating slight bearish momentum, while volume is thin. Large recent inflows (+35% share count month‑over‑month) suggest demand, but without a macro driver this behavioural signal alone does not outweigh the mixed technical and neutral macro signals. Consequently the overall view remains neutral.

**Main reasons it gave:**
- Fund flows: share count +35.2% over past month
- Analyst consensus: 57.7% buy, weighted price target +14.9%
- Technicals: price below 20‑day SMA, RSI 40, MACD negative
- Macro: Treasury yields stable, no policy or data surprise

<details><summary><b>News</b> — score +0.00</summary>

- [EDIENPOL시세 기록: EPOL과거 데이터 다운로드](https://www.coingecko.com/ko/%EC%BD%94%EC%9D%B8/edienpol/historical_data)  
  <sub>Coingecko, 15 hours ago</sub>  
  Coingecko에 상장된 이후 일일 시세, 시가총액 및 거래량을 포함한 완전한 EDIENPOL(EPOL) 과거 데이터를 확인하세요. CSV 및 XLS 형식으로 다운로드하세요.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 40.99 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 42.56 (-3.7%), 50d 43.55 (-5.9%), 200d 40.87 (+0.3%); 50d above 200d
Momentum: RSI(14) 40.0 | MACD -0.814 vs signal -0.596 (histogram -0.218)
Returns: 1d -0.1% | 5d +2.9% | 1m -8.3% | 3m -7.1%
52-week range: 33.44 - 45.76 (now 61.3% of the way up)
Volatility: ATR(14) 0.84 (2.1% of price) | annualised 20d 32.2%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.39 | P/B 2.08 | P/S 1.40 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +29.6% a year | beta to the market 0.85
Cost and size: expense ratio 0.59% | net assets 1.03B
What it is made of: Stocks 99.4%, Cash 0.6%
Largest holdings: PKO Bank Polski SA 15.0%, Orlen SA 12.8%, Bank Polska Kasa Opieki SA 7.0%, Powszechny Zaklad Ubezpieczen SA 6.1%, Allegro.EU SA Ordinary Shares 5.7%
Sector mix: Financial services 45.2%, Consumer cyclical 14.9%, Energy 13.2%, Basic materials 5.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 46.6% of the fund by weight
Ratings by weight: buy 57.7% | hold 42.3% | sell 0.0% (mean 2.19 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.9% above the current prices
Holdings read: PKO.WA, PKN.WA, PEO.WA, PZU.WA, ALE.WA
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.55</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.55</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.55</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +4.7% (47.49M) over 7d | 1 month: +35.2% (272.76M) over 30d
Shares outstanding: 25.58M | fund size: 1.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Fund is fundamentally fairly valued with a moderate 3.5% yield and no major macro surprises; technicals show price near moving averages, slight bearish MACD, and extremely low volume indicating weak momentum; analyst coverage is strongly bullish but only spans ~29% of assets; fund flows are flat, showing no shift in demand. With no clear macro catalyst or decisive technical breakout, a neutral stance is warranted.

**Main reasons it gave:**
- No macro surprise: Treasury yields flat and inflation 3.7% near target
- Technicals: price just below 20‑day SMA, MACD negative, volume 0.01× 20‑day avg
- Analyst consensus: 100% buy on 29% of fund weight with +10.2% price target
- Fund flows flat: share count unchanged over the past month

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 51.21 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 51.71 (-1.0%), 50d 51.20 (+0.0%), 200d 51.42 (-0.4%); 50d below 200d
Momentum: RSI(14) 49.8 | MACD -0.315 vs signal -0.198 (histogram -0.118)
Returns: 1d +0.0% | 5d +5.6% | 1m -1.6% | 3m -4.1%
52-week range: 46.79 - 54.72 (now 55.7% of the way up)
Volatility: ATR(14) 0.87 (1.7% of price) | annualised 20d 28.2%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.53 | P/B 2.82 | P/S 2.81 | 3y earnings growth n/a
Yield: 3.5%
Three-year record: +16.0% a year | beta to the market 1.18
Cost and size: expense ratio 0.51% | net assets 1.10B
What it is made of: Stocks 99.2%, Cash 0.8%
Largest holdings: Spotify Technology SA 11.4%, Investor AB Class B 9.9%, Volvo AB Class B 6.4%, Atlas Copco AB Class A 6.2%, Sandvik AB 4.9%
Sector mix: Industrials 44.1%, Financial services 25.0%, Communication services 15.2%, Technology 6.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 4 largest holdings, 29.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.2% above the current prices
Holdings read: SPOT, VOLV-B.ST, ATCO-A.ST, SAND.ST
Recent rating changes among them:
  - SPOT: 2026-10-23 Morgan Stanley: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 7.65M | fund size: 391.76M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no material macro catalyst or decisive technical break is present; bullish analyst view is offset by bearish technicals and flat fund flows.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs; RSI 41.6; volume 0.04× 20‑day average (bearish technicals)
- Analyst ratings: 78% buy, 0% sell; weighted price target +23.4% (bullish outlook)
- Fund flows flat: share count unchanged over week and month (neutral demand)
- Macro: Treasury yields up modestly, no policy surprise; VIX 23.6 (neutral environment)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 40.27 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 41.61 (-3.2%), 50d 41.55 (-3.1%), 200d 42.05 (-4.2%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -0.505 vs signal -0.311 (histogram -0.194)
Returns: 1d -0.6% | 5d +2.8% | 1m -5.0% | 3m -9.0%
52-week range: 38.08 - 44.59 (now 33.6% of the way up)
Volatility: ATR(14) 0.69 (1.7% of price) | annualised 20d 27.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 17.50 | P/B 1.87 | P/S 1.23 | 3y earnings growth n/a
Yield: 2.0%
Three-year record: +15.2% a year | beta to the market 0.95
Cost and size: expense ratio 0.49% | net assets 1.57B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: SAP SE 12.7%, Siemens AG 11.4%, Allianz SE 9.9%, Siemens Energy AG Ordinary Shares 5.8%, Deutsche Telekom AG 5.3%
Sector mix: Industrials 27.2%, Financial services 23.5%, Technology 16.9%, Healthcare 7.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 45.1% of the fund by weight
Ratings by weight: buy 78.0% | hold 22.0% | sell 0.0% (mean 1.99 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.4% above the current prices
Holdings read: SAP.DE, SIE.DE, ALV.DE, ENR.DE, DTE.DE
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 79.50M | fund size: 3.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; technicals are bearish, but no macro surprise and flat flows keep the view balanced.

**Main reasons it gave:**
- Price 55.34 below 20‑day SMA 56.71, 50‑day SMA 57.06, 200‑day SMA 58.23 (technical bearish)
- Share count unchanged (0.0% change over 1 week) indicating flat fund flows
- No macro surprise: yields modestly up, inflation 3.7% unchanged, unemployment 4.1% unchanged
- Analyst coverage: 90.8% buy, price target +20.6% above current

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 55.34 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 56.71 (-2.4%), 50d 57.06 (-3.0%), 200d 58.23 (-5.0%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -0.616 vs signal -0.448 (histogram -0.168)
Returns: 1d -0.8% | 5d +2.7% | 1m -1.9% | 3m -11.1%
52-week range: 50.70 - 63.35 (now 36.7% of the way up)
Volatility: ATR(14) 0.99 (1.8% of price) | annualised 20d 31.8%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.58 | P/B 1.75 | P/S 1.42 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +23.5% a year | beta to the market 0.92
Cost and size: expense ratio 0.50% | net assets 1.19B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: UniCredit SpA 16.4%, Intesa Sanpaolo 13.8%, Enel SpA 11.7%, Eni SpA 5.5%, Generali 4.8%
Sector mix: Financial services 50.9%, Utilities 18.2%, Industrials 11.9%, Consumer cyclical 8.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 52.1% of the fund by weight
Ratings by weight: buy 90.8% | hold 9.2% | sell 0.0% (mean 2.11 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.6% above the current prices
Holdings read: UCG.MI, ISP.MI, ENEL.MI, ENI.MI, G.MI
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 8.55M | fund size: 473.16M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Inflation 3.7% and unemployment 4.1% in line with expectations (no macro surprise)
- Price above 50‑day (62.42) and 200‑day (62.02) SMA, but below 20‑day SMA (64.30); RSI 48.5, MACD negative, volume 0.04× 20‑day average
- Fund flows flat: share count unchanged over 1 week and 1 month
- Analyst coverage: 64.8% buy, weighted price target +2.4% above current price

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.31 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 64.30 (-1.5%), 50d 62.42 (+1.4%), 200d 62.02 (+2.1%); 50d above 200d
Momentum: RSI(14) 48.5 | MACD 0.106 vs signal 0.305 (histogram -0.199)
Returns: 1d -1.1% | 5d +2.4% | 1m -1.3% | 3m +0.8%
52-week range: 56.31 - 66.56 (now 68.3% of the way up)
Volatility: ATR(14) 0.82 (1.3% of price) | annualised 20d 21.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 23.89 | P/B 4.18 | P/S 2.64 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +14.7% a year | beta to the market 0.82
Cost and size: expense ratio 0.50% | net assets 3.02B
What it is made of: Stocks 99.0%, Cash 1.0%
Largest holdings: Roche Holding AG Ordinary Shares new 15.0%, Novartis AG Registered Shares 12.9%, Nestle SA 11.4%, UBS Group AG Registered Shares 5.8%, Zurich Insurance Group AG 4.6%
Sector mix: Healthcare 40.1%, Financial services 19.2%, Consumer defensive 13.5%, Industrials 11.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 5 largest holdings, 49.6% of the fund by weight
Ratings by weight: buy 64.8% | hold 35.2% | sell 0.0% (mean 2.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +2.4% above the current prices
Holdings read: ROP.SW, NOVN.SW, NESN.SW, UBSG.SW, ZURN.SW
Recent rating changes among them:
  - UBSG.SW: 2026-04-20 Barclays: up, Underweight -> Equal-Weight
  - ZURN.SW: 2016-09-20 Bankhaus Lampe: down, Hold -> Sell
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 28.62M | fund size: 1.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, flat fund flows, technicals not decisive, analyst view limited to 42.3% of fund weight.

**Main reasons it gave:**
- Flat fund flows: 0% share count change over week and month
- No macro surprise: yields up modestly, inflation 3.7% unchanged, Fed target unchanged
- Technical indicators: price below 20d, 50d, 200d SMAs; low volume (0.02x 20‑day avg); RSI 41.4
- Analyst view bullish but covers only 42.3% of fund weight

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 60.96 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 62.86 (-3.0%), 50d 64.91 (-6.1%), 200d 65.11 (-6.4%); 50d below 200d
Momentum: RSI(14) 41.4 | MACD -1.367 vs signal -1.186 (histogram -0.181)
Returns: 1d +0.0% | 5d +4.5% | 1m -7.2% | 3m -10.8%
52-week range: 55.33 - 71.61 (now 34.6% of the way up)
Volatility: ATR(14) 1.31 (2.1% of price) | annualised 20d 33.6%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.38 | P/B 2.46 | P/S 1.73 | 3y earnings growth n/a
Yield: 4.4%
Three-year record: +16.3% a year | beta to the market 1.13
Cost and size: expense ratio 0.50% | net assets 597.52M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ASML Holding NV 21.9%, ING Groep NV 8.6%, Prosus NV Ordinary Shares - Class N 4.7%, ASM International NV 3.8%, Nebius Group NV Shs Class-A- 3.4%
Sector mix: Technology 30.4%, Financial services 21.1%, Consumer defensive 11.8%, Industrials 11.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 42.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +68.9% above the current prices
Holdings read: ASML.AS, INGA.AS, PRX.AS, ASM.AS, NBIS
Recent rating changes among them:
  - NBIS: 2026-11-04 Citigroup: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 5.55M | fund size: 338.33M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming EWN)

### Taiwan (EWT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, technical rally on low volume not decisive, analyst view bullish but limited coverage, fund flows flat.

**Main reasons it gave:**
- No macro surprise: inflation 3.7% near expectations, Fed target unchanged
- Technical rally on low volume, not decisive (1d +4.8% but volume 0.16x avg)
- Analyst view bullish (100% buy, +54% price target) but limited coverage (37.7% weight)
- Fund flows flat, indicating neutral demand

<details><summary><b>News</b> — score +0.00</summary>

- [EWT Jan 2029 85.000 call (EWT290119C00085000) Interactive Stock Chart](https://ca.finance.yahoo.com/quote/EWT290119C00085000/chart/)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Interactive Chart for EWT Jan 2029 85.000 call (EWT290119C00085000), analyze all the data with a huge range of indicators.
- [Nvidia Blackwell Servers Reach China, Raising Export-Control Risks](https://en.sedaily.com/society/2026/11/30/nvidia-blackwell-servers-reach-china-raising-export-control)  
  <sub>Seoul Economic Daily, 14 hours ago</sub>  
  □AI PRISM [CEO News] Rack Server Carrying 72 Restricted GPUs Found in Shanghai Memory Market Soars to $970 Billion as DRAM and NAND Prices Jump Taiwan...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 90.82 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 90.85 (-0.0%), 50d 103.07 (-11.9%), 200d 95.47 (-4.9%); 50d above 200d
Momentum: RSI(14) 47.1 | MACD -4.924 vs signal -5.237 (histogram 0.314)
Returns: 1d +4.8% | 5d +21.5% | 1m -14.3% | 3m -15.9%
52-week range: 60.03 - 118.00 (now 53.1% of the way up)
Volatility: ATR(14) 5.33 (5.9% of price) | annualised 20d 104.8%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Greater China Region
What it holds: P/E 27.29 | P/B 4.22 | P/S 2.50 | 3y earnings growth n/a
Yield: 1.0%
Three-year record: +30.0% a year | beta to the market 1.35
Cost and size: expense ratio 0.59% | net assets 11.05B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 22.3%, MediaTek Inc 6.1%, Hon Hai Precision Industry Co Ltd 3.4%, ASE Technology Holding Co Ltd 3.0%, Delta Electronics Inc 2.9%
Sector mix: Technology 71.4%, Financial services 16.3%, Basic materials 4.4%, Industrials 2.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 37.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.33 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +54.1% above the current prices
Holdings read: 2330.TW, 2454.TW, 2317.TW, 3711.TW, 2308.TW
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 85.00M | fund size: 7.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as there is no material macro surprise, technicals show a slight downtrend with low volume, and fund flows are flat. Analyst sentiment is bullish but only covers 36.9% of the fund, limiting its impact. Fundamentals are modestly positive but not decisive.

**Main reasons it gave:**
- Technical: price 1% below 20‑day, 50‑day, and 200‑day SMAs indicating slight downtrend
- Low trading volume (0.03× 20‑day average) suggests weak conviction
- Fund flows flat (0% share count change) indicating no net demand
- Analyst coverage only 36.9% of fund despite 100% buy rating, limiting impact
- Macro: no significant policy or data surprise; yields up modestly, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 46.60 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 47.05 (-1.0%), 50d 47.08 (-1.0%), 200d 47.06 (-1.0%); 50d above 200d
Momentum: RSI(14) 47.8 | MACD -0.366 vs signal -0.305 (histogram -0.061)
Returns: 1d -0.5% | 5d +4.2% | 1m -2.3% | 3m -3.7%
52-week range: 42.73 - 49.39 (now 58.1% of the way up)
Volatility: ATR(14) 0.66 (1.4% of price) | annualised 20d 24.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.62 | P/B 2.25 | P/S 1.41 | 3y earnings growth n/a
Yield: 3.1%
Three-year record: +17.6% a year | beta to the market 0.66
Cost and size: expense ratio 0.50% | net assets 3.73B
What it is made of: Stocks 98.5%, Other 1.0%, Cash 0.5%
Largest holdings: Shell PLC 9.9%, HSBC Holdings PLC 9.3%, AstraZeneca PLC 8.9%, Unilever PLC 4.4%, Rolls-Royce Holdings PLC 4.4%
Sector mix: Financial services 23.2%, Consumer defensive 15.3%, Energy 14.3%, Healthcare 13.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 5 largest holdings, 36.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.8% above the current prices
Holdings read: SHEL.L, HSBA.L, AZN.L, ULVR.L, RR.L
Recent rating changes among them:
  - AZN.L: 2026-08-24 CICC: init, ? -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 67.80M | fund size: 3.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: flat fund flows, bearish technicals, bullish analyst view limited to <50% of holdings, and macro unchanged.

**Main reasons it gave:**
- Fund flows flat: 0% change in share count over 1 week and 1 month
- Technical downtrend: price below 20‑day, 50‑day and 200‑day SMAs, RSI 44, MACD negative
- Analyst coverage: 100% buy rating on 47.5% of fund, price target +14.2% above current
- Macro: US dollar up 0.62% on the week, yields up modestly, no surprise data

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 73.36 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 75.20 (-2.4%), 50d 74.12 (-1.0%), 200d 75.95 (-3.4%); 50d below 200d
Momentum: RSI(14) 44.0 | MACD -0.528 vs signal -0.170 (histogram -0.358)
Returns: 1d -0.5% | 5d +1.6% | 1m -1.5% | 3m -4.4%
52-week range: 67.45 - 81.23 (now 42.9% of the way up)
Volatility: ATR(14) 1.58 (2.1% of price) | annualised 20d 23.3%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 12.23 | P/B 1.88 | P/S 1.40 | 3y earnings growth n/a
Yield: 3.3%
Three-year record: +9.8% a year | beta to the market 0.99
Cost and size: expense ratio 0.50% | net assets 1.56B
What it is made of: Stocks 99.3%, Cash 0.7%
Largest holdings: Grupo Mexico SAB de CV Class B 14.9%, Grupo Financiero Banorte SAB de CV Class O 11.2%, Fomento Economico Mexicano SAB de CV Units Cons. Of 1 Shs-B- And 4 Shs-D- 8.9%, America Movil SAB de CV Ordinary Shares - Class B 7.9%, Cemex SAB de CV Cert Part Ord Repr 2 Shs-A- & 1 Shs-B- 4.6%
Sector mix: Consumer defensive 25.1%, Basic materials 24.7%, Financial services 18.1%, Industrials 12.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 47.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.17 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.2% above the current prices
Holdings read: GMEXICOB.MX, GFNORTEO.MX, FEMSAUBD.MX, AMXB.MX, CEMEXCPO.MX
Recent rating changes among them:
  - GMEXICOB.MX: 2018-11-12 Citigroup: down, Buy -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 18.90M | fund size: 1.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Korean market stabilization fund deployed after 48% KOSPI collapse (policy intervention) but impact on EWY not yet evident
- EWY price above 20‑day SMA (+3%) but below 50‑day and 200‑day SMAs; low volume (0.22× 20‑day avg) indicating weak conviction
- Fund flows flat over 1‑week and 1‑month (0% change), suggesting no net demand
- US Treasury yields unchanged (+0.04% 3‑month, +0.07% 5‑year) and VIX down 3 points, no macro surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Seoul Throws Investors a Lifeline After KOSPI's 48% Meltdown](https://www.benzinga.com/markets/emerging-markets/26/11/63698991/korea-stock-market-stabilization-fund-sk-hynix-samsung-ewy)  
  <sub>Benzinga, 44 minutes ago</sub>  
  After a near 50% KOSPI collapse, Korea taps its stock market stabilization fund. SK Hynix jumps 11%, Samsung 7%, EWY rises premarket.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Asian equities advance broadly, tracking Wall Street’s AI-driven gains; Nikkei tops 60,000 and KOSPI surges nearly 5%](https://www.google.com/goto?url=CAES0wEBxCJF1z6Zqtz9uxYbBwz-5LyEiwNnOaeDcoQnGqtpiKl90DGJ4bb1TJA2GCNOW9iGZAr8uJkH1xdmz_T82y-iutYtjmt30VP0_dJm2fxXEwiVU-LUhrkyKBFOMUN_wGmE2ekczaiqVxOQa9HgG7ur0G8FIaLVoMM6D9cZsLPue6QYla_bCf0H1Vjpsnn_ZFxCNBGfNLGx7P7yVU7NOqzSlowoiDh2dd0tyJBkSDzggJCXsSpUqJuDM_Afm7DeWwI4-8_al9QLXHeNN7E45kxQRhvO&gsessionid=6mVU1IGNJU_-Iy1GxXpWUxMcE99LJOzgs6980U6KKD_y5oYE_-rw0g)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets advanced broadly on Monday, tracking Wall Street's post-Thanksgiving rally as renewed momentum in the artificial intelligence trade...
- [iShares MSCI South Korea ETF (EWY) Price Prediction: Rebound meets resistance as momentum stays mixed](https://www.google.com/goto?url=CAESoQEBxCJF17v9pSo5BQDPgddl5JjfuiOsH2UslrpqhwVuk4XXw8STGXxj8nIYLWIkhoqv8JbbuM15MOZ_FDkxPkWwHf6PGg1XbxWY6gZCFIdTvqFYNENNjKiZdNDEpP9eaL7YBHgsHJakY9sRRVwEZCSvDviIUmJi-DAf_iay1vA2AN1JKHn3p3rwPqOeL4AptOjXq4E2pGsFODAyjEvl0fxU1w&gsessionid=6mVU1IGNJU_-Iy1GxXpWUxMcE99LJOzgs6980U6KKD_y5oYE_-rw0g)  
  <sub>Blockchain News, 7 hours ago</sub>  
  iShares MSCI South Korea ETF (EWY) is trading at $143.96 after a 4.78% move over the last 24 hours, with price sitting above the 7-day and 20-day averages.
- [Direxion South Korea Bull 3X ETF (KORU) Price Prediction: Bounce Strength Improves, But the Trend Still Needs Confirmation](https://www.google.com/goto?url=CAESngEBxCJF17KdMKoqdwS9MJ1r5ARxzuA839YB19EYxlXj9TqbP0JaQaKeWGc8sqsw8xZydmyhn_4DWnTllu5AXwLgEJcDh-PGIEP8S8VNa_17C4ElCYsS7IYbMOfkxIBmwHCsnQPpre8c1a6yb4SzJjAP8C1tPOSdJwF8LOl645LQwdTbccdAEiH9QAnpP2woX_PIcl02EB4eH5LNZwNkIQ&gsessionid=6mVU1IGNJU_-Iy1GxXpWUxMcE99LJOzgs6980U6KKD_y5oYE_-rw0g)  
  <sub>Blockchain News, 7 hours ago</sub>  
  Direxion South Korea Bull 3X ETF (KORU) is trading at $7.13 after a 13.87% 24-hour gain, with price back above its 7-day, 20-day, and 12-day moving averages...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 143.52 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 139.31 (+3.0%), 50d 158.63 (-9.5%), 200d 164.50 (-12.8%); 50d below 200d
Momentum: RSI(14) 49.8 | MACD -6.410 vs signal -7.619 (histogram 1.210)
Returns: 1d +5.6% | 5d +16.4% | 1m -11.3% | 3m -20.6%
52-week range: 88.58 - 219.20 (now 42.1% of the way up)
Volatility: ATR(14) 7.83 (5.5% of price) | annualised 20d 84.5%
Volume: 0.22x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.36 | P/B 1.72 | P/S 1.66 | 3y earnings growth n/a
Yield: 1.3%
Three-year record: +32.7% a year | beta to the market 2.62
Cost and size: expense ratio 0.59% | net assets 22.30B
What it is made of: Stocks 98.7%, Cash 1.3%
Largest holdings: SK hynix Inc 23.8%, Samsung Electronics Co Ltd 23.0%, SK Square 3.0%, Samsung Electro-Mechanics Co Ltd 2.6%, KB Financial Group Inc 2.1%
Sector mix: Technology 52.7%, Industrials 15.4%, Financial services 14.9%, Consumer cyclical 4.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 5 largest holdings, 54.5% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: 000660.KQ, 005930.KQ, 402340.KQ, 009150.KQ, 105560.KQ
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 75.60M | fund size: 10.85B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: bullish analyst consensus and strong fundamentals are offset by a clear downtrend in price and neutral fund flows, with no macro surprise.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs, indicating downtrend
- Analyst consensus 100% buy with weighted price target +34% above current price
- Fund fundamentals: low P/E 10.65 and dividend yield 8.2%
- Fund flows flat over the past month, share count unchanged
- Macro environment neutral: yields up slightly, no surprise inflation or Fed data

<details><summary><b>News</b> — score +0.00</summary>

- [EZA Dec 2026 61.000 put (EZA261218P00061000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/EZA261218P00061000/chart/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Interactive Chart for EZA Dec 2026 61.000 put (EZA261218P00061000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 60.59 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 62.86 (-3.6%), 50d 63.80 (-5.0%), 200d 67.31 (-10.0%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD -1.507 vs signal -1.246 (histogram -0.262)
Returns: 1d -0.9% | 5d +7.7% | 1m -5.5% | 3m -14.1%
52-week range: 56.26 - 81.60 (now 17.1% of the way up)
Volatility: ATR(14) 1.81 (3.0% of price) | annualised 20d 43.1%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.35</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.65 | P/B 1.96 | P/S 1.68 | 3y earnings growth n/a
Yield: 8.2%
Three-year record: +21.2% a year | beta to the market 1.12
Cost and size: expense ratio 0.59% | net assets 438.81M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Anglogold Ashanti PLC 11.3%, Naspers Ltd Class N 8.4%, Gold Fields Ltd 8.2%, Firstrand Ltd 7.5%, Standard Bank Group Ltd 6.4%
Sector mix: Financial services 36.0%, Basic materials 35.9%, Consumer cyclical 13.0%, Communication services 7.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.0% above the current prices
Holdings read: AU, NPN.JO, GFI.JO, FSR.JO, SBK.JO
Recent rating changes among them:
  - AU: 2026-10-30 JP Morgan: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 7.90M | fund size: 478.66M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as there is no macro surprise or decisive technical break. Analyst view is modestly bullish (+0.25) but thin coverage, fund flows show notable outflows (-0.45) indicating bearish sentiment, and fundamentals are neutral (0.0). The mixed evidence leads to a neutral directional signal.

**Main reasons it gave:**
- Fund flows: -2.6% share count in 1 week (outflows)
- Technical: RSI 70.3 (overbought) and low volume (0.16x 20‑day avg)
- Analyst view: 100% buy rating on top holdings with +9.5% price target
- Macro: No policy or data surprise; yields up modestly, curve normal
- Record foreign inflows into Indian equities in November 2026 (positive sentiment)

<details><summary><b>News</b> — score +0.00</summary>

- [Technical Analysis of UBS (Irl) Fund Solutions PLC - UBS MSCI INDIA SF UCITS ETF Accum USD (SIX:INDA.USD)](https://www.tradingview.com/symbols/SIX-INDA.USD/technicals/)  
  <sub>TradingView, 5 hours ago</sub>  
  Which technical analysis tools can be used to analyze UBS (Irl) Fund Solutions PLC - UBS MSCI INDIA SF UCITS ETF Accum USD? Check out various oscillators,...
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 14 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...
- [Indian Stocks 2027 Outlook: Nifty Targets, FPI Flows, RBI](https://www.google.com/goto?url=CAESogEBxCJF19dEgddqqovexTsZzuq4DXakm1evtd3A8W3UCO-YK8RxZVY-kS0VQQktXdG0BcA0t-nNq-TARM1LJe9sQwLVmukzT7XwrCw2Np86GXvLI_mLkaCcbg2m7184T1gSTkY-pmzRUrB7A5TolUjWGJfdWULEEgBehonrj0uYOBpyCv4RJHWHoHLk-kPmpKzNZG3YUhTZdOnQ6CUWl1HVAqQ&gsessionid=4D2uzOW4MDtlXEADd7CLfUuCAK7IcYsbscCPt2TFrxq4Rfl_cLD5Ow)  
  <sub>Intellectia AI, 9 hours ago</sub>  
  Indian stocks drew record foreign inflows in November 2026. See 2027 Nifty targets from Goldman, JPMorgan and Citi, RBI hike risks and how US investors can...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 53.28 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 51.49 (+3.5%), 50d 48.85 (+9.1%), 200d 49.07 (+8.6%); 50d below 200d
Momentum: RSI(14) 70.3 | MACD 1.242 vs signal 1.169 (histogram 0.073)
Returns: 1d +1.0% | 5d +0.7% | 1m +12.4% | 3m +7.2%
52-week range: 45.42 - 54.71 (now 84.6% of the way up)
Volatility: ATR(14) 0.65 (1.2% of price) | annualised 20d 16.0%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: India Equity
What it holds: P/E 21.32 | P/B 2.99 | P/S 2.59 | 3y earnings growth n/a
Yield: n/a
Three-year record: +5.6% a year | beta to the market 0.61
Cost and size: expense ratio 0.61% | net assets 5.84B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: HDFC Bank Ltd 6.3%, ICICI Bank Ltd 5.9%, Reliance Industries Ltd 5.3%, Bharti Airtel Ltd 4.4%, Infosys Ltd 2.9%
Sector mix: Financial services 29.6%, Consumer cyclical 12.2%, Industrials 9.9%, Technology 8.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.25</summary>

```text
Rolled up from the 5 largest holdings, 24.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.40 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.5% above the current prices
Holdings read: HDFCBANK.NS, ICICIBANK.NS, RELIANCE.NS, BHARTIARTL.NS, INFY.NS
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.45</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.45</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.45</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.6% (-154.80M) over 7d | 1 month: -11.9% (-788.15M) over 30d
Shares outstanding: 109.64M | fund size: 5.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst coverage: 90.9% buy, +19.1% price target
- Fund flows flat (0% change over 1 month)
- Technical indicators mixed: price above 200‑day SMA but MACD negative, low volume
- Macro data unchanged: yields up slightly, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 82.20 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 82.45 (-0.3%), 50d 81.01 (+1.5%), 200d 82.07 (+0.2%); 50d below 200d
Momentum: RSI(14) 51.3 | MACD -0.019 vs signal 0.103 (histogram -0.122)
Returns: 1d -0.4% | 5d +4.6% | 1m +0.7% | 3m -3.5%
52-week range: 72.18 - 90.01 (now 56.2% of the way up)
Volatility: ATR(14) 1.71 (2.1% of price) | annualised 20d 29.5%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Industrials
What it holds: P/E 19.04 | P/B 4.01 | P/S 1.38 | 3y earnings growth n/a
Yield: 0.9%
Three-year record: +12.3% a year | beta to the market 1.24
Cost and size: expense ratio 0.37% | net assets 2.00B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Union Pacific Corp 18.7%, Uber Technologies Inc 13.8%, CSX Corp 10.0%, United Parcel Service Inc Class B 4.9%, Norfolk Southern Corp 4.8%
Sector mix: Industrials 85.3%, Technology 14.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 52.2% of the fund by weight
Ratings by weight: buy 90.9% | hold 9.1% | sell 0.0% (mean 1.87 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.1% above the current prices
Holdings read: UNP, UBER, CSX, UPS, NSC
Recent rating changes among them:
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
  - UBER: 2026-11-06 UBS: main, Buy -> Buy
  - CSX: 2026-10-27 Susquehanna: main, Positive -> Positive
  - UPS: 2026-10-28 UBS: main, Buy -> Buy
  - NSC: 2026-10-23 Citigroup: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 2.80M | fund size: 230.16M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: positive fund inflows are offset by bearish technicals, sector‑specific risk from recent bank failure, and a neutral analyst view with thin coverage. No macro surprise or decisive technical break is present.

**Main reasons it gave:**
- Positive fund flows: +11.5% share count increase over the past month
- Technical indicators bearish: price below 20‑day, 50‑day and 200‑day SMAs, RSI 43.7, MACD negative
- Sector news: recent US bank failure raises risk for regional banks
- Analyst view neutral: 100% hold rating, thin coverage (5.9% of fund weight)

<details><summary><b>News</b> — score +0.00</summary>

- [IAT Vs. KRE: Bank Size May Matter More In The Near Term (NYSEARCA:IAT)](https://seekingalpha.com/article/4973032-iat-vs-kre-bank-size-may-matter-more-in-the-near-term)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  iShares U.S. Regional Banks ETF (IAT) earns a Hold: larger banks offer capital cushions and diversified operations, but current uncertainty argues against...
- [Biggest US Bank Failure Since 2024 Exposes 'Extend and Pretend' Risk](https://www.benzinga.com/m-a/26/11/63697485/biggest-us-bank-failure-since-2024-exposes-extend-and-pretend-risk)  
  <sub>Benzinga, 1 hour ago</sub>  
  First Citizens BancShares, which bought Silicon Valley Bank, took on $4.5 billion in deposits and $3.1 billion in loans.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 69.97 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 71.53 (-2.2%), 50d 70.99 (-1.4%), 200d 71.14 (-1.6%); 50d below 200d
Momentum: RSI(14) 43.7 | MACD -0.576 vs signal -0.361 (histogram -0.215)
Returns: 1d -0.5% | 5d +2.4% | 1m -4.0% | 3m -4.9%
52-week range: 62.62 - 77.93 (now 48.0% of the way up)
Volatility: ATR(14) 1.34 (1.9% of price) | annualised 20d 20.9%
Volume: 0.20x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Financial
What it holds: P/E 12.17 | P/B 1.26 | P/S 3.63 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +20.0% a year | beta to the market 0.97
Cost and size: expense ratio 0.35% | net assets 4.01B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Glacier Bancorp Inc 1.2%, United Community Banks Inc 1.2%, Texas Capital Bancshares Inc 1.2%, Bank OZK 1.2%, Eastern Bankshares Inc Ordinary Shares 1.2%
Sector mix: Financial services 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 5 largest holdings, 5.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 0.0% | hold 100.0% | sell 0.0% (mean 2.62 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.3% above the current prices
Holdings read: GBCI, UCB, TXCP, OZK, EBC
Recent rating changes among them:
  - GBCI: 2026-10-26 Piper Sandler: main, Overweight -> Overweight
  - UCB: 2026-10-21 Stephens & Co.: main, Overweight -> Overweight
  - TXCP: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - OZK: 2026-10-30 Keefe, Bruyette & Woods: main, Market Perform -> Market Perform
  - EBC: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.40</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.8% (-32.46M) over 7d | 1 month: +11.5% (415.28M) over 30d
Shares outstanding: 57.32M | fund size: 4.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows mixed signals: bullish analyst coverage (+17.5% price target) is offset by net outflows of -5.6% over the past month, while technicals are indecisive and there is no macro surprise. Overall the view remains neutral.

**Main reasons it gave:**
- Fund flows: -5.6% net outflow over the past month
- Analyst view: 100% buy rating with a +17.5% price target
- Technicals: price just above 20-day SMA (+0.2%) but below 50-day SMA (-0.5%) and 200-day SMA (-5.9%)
- Macro: no significant data surprise; US inflation 3.7% and unemployment 4.1% in line with expectations

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 35.34 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 35.27 (+0.2%), 50d 35.52 (-0.5%), 200d 37.57 (-5.9%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -0.096 vs signal -0.086 (histogram -0.010)
Returns: 1d +1.3% | 5d +1.1% | 1m +2.6% | 3m -8.9%
52-week range: 33.69 - 40.63 (now 23.8% of the way up)
Volatility: ATR(14) 0.36 (1.0% of price) | annualised 20d 13.4%
Volume: 0.26x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.14 | P/B 1.71 | P/S 2.83 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: -1.1% a year | beta to the market 0.20
Cost and size: expense ratio 0.75% | net assets 556.97M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Al Rajhi Bank 14.1%, Saudi Arabian Oil Co 12.5%, Saudi National Bank 8.2%, Saudi Telecom Co 6.2%, Saudi Arabian Mining Co 4.3%
Sector mix: Financial services 41.3%, Energy 13.5%, Basic materials 12.7%, Communication services 8.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 45.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.5% above the current prices
Holdings read: 1120.SR, 2222.SR, 1180.SR, 7010.SR, 1211.SR
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.50</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +1.6% (8.92M) over 7d | 1 month: -5.6% (-33.68M) over 30d
Shares outstanding: 15.97M | fund size: 564.40M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 1 headline(s), none naming KSA)

### China (MCHI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as there is no material macro catalyst; technicals are bearish, flows show net outflows, but analyst coverage is strongly bullish and fundamentals are modestly positive.

**Main reasons it gave:**
- Price below 20‑day, 50‑day, and 200‑day SMAs (‑2.5% to ‑12.1%)
- Fund flows: +1.5% weekly share count but -2.6% monthly (net outflows)
- Analyst coverage: 100% buy, mean rating 1.39, price target +65.3% for top holdings (32.6% of fund)
- Macro: stable US Treasury yields, no policy surprise; VIX down 3 points to 23.6 (neutral)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 47.84 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 49.07 (-2.5%), 50d 50.44 (-5.2%), 200d 54.42 (-12.1%); 50d below 200d
Momentum: RSI(14) 42.4 | MACD -1.012 vs signal -0.931 (histogram -0.080)
Returns: 1d -0.3% | 5d +4.0% | 1m -2.3% | 3m -12.6%
52-week range: 46.02 - 64.26 (now 10.0% of the way up)
Volatility: ATR(14) 0.82 (1.7% of price) | annualised 20d 27.2%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Greater China Region
What it holds: P/E 11.09 | P/B 1.27 | P/S 1.27 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +6.3% a year | beta to the market 0.47
Cost and size: expense ratio 0.59% | net assets 5.49B
What it is made of: Stocks 99.5%, Cash 0.5%
Largest holdings: Tencent Holdings Ltd 13.2%, Alibaba Group Holding Ltd Ordinary Shares 9.1%, China Construction Bank Corp Class H 4.8%, Industrial And Commercial Bank Of China Ltd Class H 2.9%, Xiaomi Corp Class B 2.5%
Sector mix: Consumer cyclical 23.1%, Financial services 22.5%, Communication services 17.5%, Technology 9.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 32.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +65.3% above the current prices
Holdings read: 0700.HK, 9988.HK, 00939, 01398, 1810.HK
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.40</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +1.5% (82.20M) over 7d | 1 month: -2.6% (-153.49M) over 30d
Shares outstanding: 118.53M | fund size: 5.67B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> SMH trades below its short‑term averages, with low volume and modest RSI, indicating a weak technical outlook. Recent headlines are largely negative, highlighting a steep recent sell‑off in semiconductor ETFs. Analysts are overwhelmingly bullish (100% buy, +55% price target) covering roughly half the fund, but no new inflows have been observed and macro conditions (rising yields, stronger dollar) add slight pressure. No decisive macro surprise or technical breakout is present, so the overall stance remains neutral.

**Main reasons it gave:**
- Price $448.65, 3.9% below 20‑day SMA
- Recent news emphasize semiconductor sell‑off, SMH down ~15% Oct‑Nov
- Analyst ratings 100% buy (46.4% of fund), weighted price target +55%
- Fund flows flat: 0% share count change week‑and‑month
- US 10‑yr Treasury yield 4.95% (+0.03) and dollar index 104.43 (+0.62) indicating higher‑rate bias

<details><summary><b>News</b> — score -0.25</summary>

- [AI Stocks Just Suffered a Brutal Sell-Off. These 4 ETFs Could Be Big Winners by 2030.](https://www.theglobeandmail.com/investing/markets/stocks/SMH-Q/pressreleases/9050624/ai-stocks-just-suffered-a-brutal-sell-off-these-4-etfs-could-be-big-winners-by-2030/)  
  <sub>The Globe and Mail, 9 hours ago</sub>  
  Detailed price information for Vaneck Semiconductor ETF (SMH-Q) from The Globe and Mail including charting and trades.
- [Semiconductors Trading At 10x Forward P/E: Growth Sustainability Fears Are Overdone](https://seekingalpha.com/article/4973044-semiconductors-trading-at-10x-forward-pe-growth-sustainability-fears-are-overdone)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The bull case for semiconductors: sub-10x forward P/E fears are overdone, and SOXX is favored over SMH for lower concentration risk.
- [Tech and semiconductor ETFs lead with top 10-ye...](https://www.google.com/goto?url=CAESkwEBxCJF16BA7Zy7qv-NV8jlZcTExBOiMDNfEEwcKJDuONcnUjwHsWOsNk7kuXOgq0pqLhlZGx0KwVOjxHkdKCVCCiw8V772knHg06GWWTMKYVn-NsXsiT66F_QZmieBFzTfa2nKY8L_cypCQQ2lFGEqyj6V9Ayf9Y8aRX2SA6ISkxYx-lmBxKZG3P6fO9eyZVKq2NE&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>Pluang, 1 hour ago</sub>  
  Over the past decade, technology and semiconductor ETFs have delivered the strongest returns among major funds, driven by rising demand for AI chips,...
- [RSPT: A Lot Of SMH's Upside, A Fraction Of The Pain - Upgrade (NYSEARCA:RSPT)](https://www.google.com/goto?url=CAESnAEBxCJF15vfrt3C9SC2mkNiJ-oduyoFWHTXO2UKZQZKtLDg6L5PQG7cEvTex6flyP-qE4EsQXARg320YV2JChgPkyrwhrPvMOgttOoA3Mli96Qg7iGmNbACd5O2cwg0hbhQBOgTsQeh_321asYz9JEubVJ649IwcMb_77iJDCWPvcekmP0PGCuG5Fs3Gf5ZREhVyetUiSi7GiMxnz4&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>Seeking Alpha, 12 hours ago</sub>  
  Upgrade Invesco S&P 500 Equal Weight Technology ETF to Buy: its balanced exposure offers a measured way to accumulate AI and technology.
- [PHLX Semiconductor Index nears first back-to-ba...](https://www.google.com/goto?url=CAESkgEBxCJF17bukdQjg_lbUjsGRx-RPUFiAcFa9zTUHM1uMeVohray6M2t4Wrj_ZXnbfMbX9JLn5nsxp70jBcH-FJrmEpTDRKe6sEvHj3k8bHuFTDwZw3f-3JBGDpLkR8wQURqZL45NpeeRY55VhKLzF5wEAx1VTu2X0Gw8S0dfT8IKBgt87IM7L6gqPo_UdyOC7olag&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>Pluang, 55 minutes ago</sub>  
  The PHLX Semiconductor Index (SOX) fell 27.3% over October and November 2026, with November losses on pace to reach double digits for the second consecutive...
- [AI-related semiconductor ETFs have dropped but now offer attractive value and growth potential.](https://www.google.com/goto?url=CAESmQEBxCJF16-_kPe7GSYIVjmCFH6IWr8luraESP7DkQq4huEtZXB_HEYFfYa4YGdjRQd4e_A746JkWaAi8pXKqupExf5pgNlE6o0ffuZCCPXihVBQmKUDZ8xetPRnucfAgR84ikPxzGi6g4MSE4BsCQz8Of5VbuaCLNNBZ23QOOc4ItRiVS5XW_GJQ_5ZF4lmuGpgTdbxtEji_dM&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>Pluang, 14 hours ago</sub>  
  Several key AI-focused semiconductor ETFs like VanEck Semiconductor ETF and iShares Semiconductor ETF have recently experienced significant price drops,...
- [Chip Stocks Haven’t Done This Since the 2008 Crash](https://www.google.com/goto?url=CAESmAEBxCJF19oul5QlRtKhRIrCb7u39va_PW9leM74nkaHNovxJaUrrwTi9HJxv_jvKuUBn_5SF_8mWGUbQQIO6F-8FU098dl1UUJSBTGBmeIGFNuYrV8WEw8jk5_-taw3hb8BfLxB1NmC9I1nU6b-j1RxAib7GPsUeRYOyuQI3y0vRP1W9otfJvDvcB0lszyYw9C9WfTypIO8yg&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  SMH and SOXX plunged about 15% in both October and November, leaving chip ETFs on the brink of a 2008-style double-digit losing streak.
- [Dow, S&P 500, Nasdaq Futures Build On Thanksgiving Rally As Nvidia Hearing, Jobs Report Loom: TSLA, SPCX, MRK, JNJ, ABBV, MA Stocks In Focus](https://www.google.com/goto?url=CAES_AEBxCJF1_hYLQ3P8gDECKFUwbqbbwhTUVBhH4enJ0NxH83AwAzKAa7i33JnB2z5wGdMF-IFYX2KO7WJBzVFJaoA7k0CRJwruw33qDs3WTCjtjSZwrbM4POisEVFsGPVNspqMet8tYXPCsjFqzxxYLaDcgrZ_JYO-I-KHov9_hKQscIw62mqXeUrcLJxuDYVMRFmokACUEFXinWXYVMqDGtgvExgZnpxeKkxXegpsQzrNOcFVE8qs-AHUXfE4-mJkKHh4dZMLTKwu63jzcko4TI9NKZwK53SX7mT_03IpJI685jAjh0SfZda4crmkhdunpchHux1zdXZ3B4_Mbk&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>TradingView, 13 hours ago</sub>  
  U.S. stock futures climbed late on Sunday as markets followed last week's gains ahead of key economic releases this week.Meanwhile, Nvidia Corp.
- [VanEck Semiconductor ETF Rises 2.57% Below Key Averages](https://www.google.com/goto?url=CAESaQHEIkXXvDMSmc-DIHLh0VZ3U4nRtUl3xGiFs9EsQewkaB6hIs85LNoPmmUkqyhjMr9lKxhLTJFQXGFGGPczCVbEqAMbiGCwEJVMjIw8mNI_i8YRysGCBTemWrLfFcI_6xIS1KXvvM2Xtg&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  SMH reached $450.83 while remaining below its 20-day and 50-day averages, with trading volume at 0.47 times the five-day average.
- [VanEck Semiconductor ETF (SMH) Price Prediction: Semiconductor ETF bounces, but overhead supply is still heavy](https://www.google.com/goto?url=CAESowEBxCJF16281-yYoEFcNhCoOL48SqgoIldn6CNdKg4wh_jv7rydsmKSmnI-9-2hB6tAGfmuh-J0n2qPj0C3ROQpVLJVRi7cT92Gmpj-Slt1gjDZQgWoZ_ss8pqtHfIwHrzg4pwn2geH1nf5DqlTtc9Y2_wkktW5NAlHDZDagdwCC-Wr27jKhVO_7zKFdbD8w2mtpNpaXpmvUUWYnJZ8-xP6qutr&gsessionid=aqxSfxHJJbEX0qh82X06q5bIaV4ADTSz5eWQR8ozqZj7p0JRQQWG7g)  
  <sub>Blockchain News, 6 hours ago</sub>  
  VanEck Semiconductor ETF (SMH) rose 2.57% to $450.83, reclaiming the area around its 20-day average at $453.22 after trading between $438.02 and $452.96...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.25</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 448.65 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 466.82 (-3.9%), 50d 536.22 (-16.3%), 200d 525.99 (-14.7%); 50d above 200d
Momentum: RSI(14) 43.1 | MACD -28.287 vs signal -28.507 (histogram 0.220)
Returns: 1d +2.0% | 5d +12.1% | 1m -20.1% | 3m -19.4%
52-week range: 339.24 - 668.91 (now 33.2% of the way up)
Volatility: ATR(14) 28.12 (6.3% of price) | annualised 20d 93.3%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Technology
What it holds: P/E 28.22 | P/B 9.76 | P/S 11.19 | 3y earnings growth n/a
Yield: 0.2%
Three-year record: +40.2% a year | beta to the market 2.12
Cost and size: expense ratio 0.35% | net assets 66.44B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: NVIDIA Corp 20.2%, Taiwan Semiconductor Manufacturing Co Ltd ADR 9.6%, Texas Instruments Inc 5.7%, Broadcom Inc 5.6%, Advanced Micro Devices Inc 5.3%
Sector mix: Technology 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 46.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +55.1% above the current prices
Holdings read: NVDA, TSM, TXN, AVGO, AMD
Recent rating changes among them:
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - TSM: 2026-11-04 Bernstein: main, Outperform -> Outperform
  - TXN: 2026-10-22 Jefferies: main, Hold -> Hold
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 11.67M | fund size: 5.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: bearish technicals, bullish analyst coverage, flat fund flows, mixed fundamentals, and a modest dollar strength headwind. No macro surprise or decisive technical break, so overall neutral.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs with RSI 36.7 (bearish technicals)
- Analyst coverage of top 5 holdings (44.9% weight) shows 100% buy rating and +36.5% price target (bullish analyst view)
- Fund flows flat over past week and month (no net inflow/outflow)
- Fund fundamentals: low P/E 11.6, low P/B 1.01, but 3‑year record -4.1% per year (mixed fundamentals)
- US dollar index up 0.62% on the week (potential headwind for Turkish equities)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 29.40 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 30.82 (-4.6%), 50d 32.48 (-9.5%), 200d 38.05 (-22.8%); 50d below 200d
Momentum: RSI(14) 36.7 | MACD -0.847 vs signal -0.766 (histogram -0.081)
Returns: 1d -1.1% | 5d -0.6% | 1m -4.4% | 3m -27.1%
52-week range: 29.08 - 43.74 (now 2.1% of the way up)
Volatility: ATR(14) 0.64 (2.2% of price) | annualised 20d 33.5%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 11.63 | P/B 1.01 | P/S 0.62 | 3y earnings growth n/a
Yield: 2.8%
Three-year record: -4.1% a year | beta to the market 0.60
Cost and size: expense ratio 0.59% | net assets 146.42M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Aselsan Elektronik Sanayi Ve Ticaret AS 13.3%, Tupras-Turkiye Petrol Rafineleri AS 10.9%, Bim Birlesik Magazalar AS 9.8%, Akbank TAS 6.2%, Turk Hava Yollari AO 4.6%
Sector mix: Industrials 30.8%, Financial services 16.9%, Consumer defensive 12.9%, Energy 10.9%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 44.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +36.5% above the current prices
Holdings read: ASELS.IS, TUPRS.IS, BIMAS.IS, AKBNK.IS, THYAO.IS
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 15.65M | fund size: 460.03M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Analyst consensus is strongly bullish (100% buy, +15.5% price target) but fund flows are flat and technicals are mixed, while macro conditions show modest yield rises with no surprise data. Overall the signal remains neutral.

**Main reasons it gave:**
- Analyst consensus: 100% buy, weighted price target +15.5% above current price
- Fund flows flat over past month (no net creations/redemptions)
- Technical indicators mixed: price above 20d/50d/200d SMAs but MACD below signal, low volume
- Macro environment: Treasury yields up modestly, upward sloping curve, no rate surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 95.89 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 95.65 (+0.3%), 50d 93.04 (+3.1%), 200d 95.04 (+0.9%); 50d below 200d
Momentum: RSI(14) 55.6 | MACD 0.448 vs signal 0.527 (histogram -0.079)
Returns: 1d -0.4% | 5d +3.6% | 1m +2.2% | 3m -0.6%
52-week range: 87.00 - 100.95 (now 63.7% of the way up)
Volatility: ATR(14) 1.40 (1.5% of price) | annualised 20d 19.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Real Estate
What it holds: P/E 29.56 | P/B 2.43 | P/S 4.77 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +10.6% a year | beta to the market 0.92
Cost and size: expense ratio 0.13% | net assets 69.46B
What it is made of: Stocks 99.4%, Cash 0.3%, Other 0.3%
Largest holdings: Vanguard Real Estate II Index 14.6%, Welltower Inc 8.9%, Prologis Inc 6.5%, Equinix Inc 5.4%, American Tower Corp 4.8%
Sector mix: Real estate 99.5%, Communication services 0.4%, Energy 0.1%, Industrials 0.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 40.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.5% above the current prices
Holdings read: VRTPX, WELL, PLD, EQIX, AMT
Recent rating changes among them:
  - WELL: 2026-11-11 UBS: main, Buy -> Buy
  - PLD: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - EQIX: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - AMT: 2026-11-05 Argus Research: reit, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 370.18M | fund size: 35.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals modest, mixed fund flows, thin analyst coverage – no clear catalyst for a directional tilt.

**Main reasons it gave:**
- No macro surprise: yields rose modestly, VIX fell but remains elevated, no policy shift
- Technicals: price above 20‑day, 50‑day, and 200‑day SMAs with positive MACD, but volume is low (0.12× 20‑day avg)
- Fund flows mixed: +4.2% net inflow over month but -8% outflow over week, indicating uncertain demand
- Analyst coverage thin (9.5% of fund) with modest bullish rating (mean 2.07, 75% buy, 25% hold)

<details><summary><b>News</b> — score +0.00</summary>

- [Biotech Doubled the S&P 500's Gain by Repricing What a Buyer Would Pay](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0d8d8badf64ff3afea8c99b8fcdeea&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fbiotech-doubled-500-gain-repricing-buyer-pay-2611%2f&c=11529992453746300263&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  Biotech ETF XBI surged 13.1% vs. SPY's 5.6% in four days, driven by a 6.6% gain on Nov. 24 after Sanofi's $41B Insmed buyout.
- [Biotech stocks more than doubled the S&P 500’s gain — cancer data and a potential $350M payday lead the week ahead](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0d8d8badf64ff3afea8c99b8fcdeea&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fbiotech-stocks-more-than-doubled-the-s-p-500-s-gain-cancer-data-and-a-potential-350m-payday-lead-the-week-ahead%2far-AA2ivPxb&c=13622756595666629512&mkt=en-us)  
  <sub>Stocktwits on MSN, 17h ago</sub>  
  Sol-Gel’s Phase 3 results on Monday will show whether Patidegib gel reduced new facial skin tumors over a year in adults with Gorlin syndrome. ・CG Oncology will report one-year bladder cancer ...
- [Biotech's quiet correction: an opportunity hiding in plain sight](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0d8d8badf64ff3afea8c99b8fcdeea&url=https%3a%2f%2fwww.livewiremarkets.com%2fwires%2fbiotech-s-quiet-correction-an-opportunity-hiding-in-plain-sight&c=7166576653445238137&mkt=en-us)  
  <sub>Livewire Markets, 23h ago</sub>  
  Smaller biotechs are down 20% while the index barely moved. As fundamentals improve and Big Pharma buys, opportunity may be hiding.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 159.51 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 151.79 (+5.1%), 50d 152.67 (+4.5%), 200d 144.21 (+10.6%); 50d above 200d
Momentum: RSI(14) 59.2 | MACD 0.534 vs signal -0.772 (histogram 1.306)
Returns: 1d +0.6% | 5d +13.8% | 1m +1.1% | 3m -1.8%
52-week range: 118.46 - 169.55 (now 80.3% of the way up)
Volatility: ATR(14) 5.14 (3.2% of price) | annualised 20d 48.6%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.40</summary>

```text
Fund type: Health
What it holds: P/E n/a | P/B 0.21 | P/S 0.13 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +29.6% a year | beta to the market 1.01
Cost and size: expense ratio 0.35% | net assets 10.92B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Moderna Inc 2.4%, Natera Inc 1.8%, Halozyme Therapeutics Inc 1.8%, Twist Bioscience Corp 1.8%, Biogen Inc 1.7%
Sector mix: Healthcare 99.4%, Financial services 0.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.47</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.47</summary>

```text
Rolled up from the 5 largest holdings, 9.5% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 75.0% | hold 25.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +5.2% above the current prices
Holdings read: MRNA, NTRA, HALO, TWST, BIIB
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - NTRA: 2026-11-09 Baird: main, Outperform -> Outperform
  - HALO: 2026-11-11 Morgan Stanley: down, Overweight -> Equal-Weight
  - TWST: 2026-10-13 TD Cowen: main, Buy -> Buy
  - BIIB: 2026-11-09 Piper Sandler: reit, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -8.0% (-963.38M) over 7d | 1 month: +4.2% (450.09M) over 30d
Shares outstanding: 69.74M | fund size: 11.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst coverage thin (18.9% of fund) but 100% buy rating and +9.2% price target
- Fund flows net inflow over month (+9.0% / $135M) despite recent weekly outflow (-5.6% / $97M)
- Technical price near 200‑day SMA, slight bullish MACD, low volume, no decisive break
- Macro: yields up modestly, no surprise in inflation, unemployment, or Fed policy; normal upward yield curve

<details><summary><b>News</b> — score +0.00</summary>

- [XHB Dec 2026 101.500 put (XHB261204P00101500) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XHB261204P00101500/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest XHB Dec 2026 101.500 put (XHB261204P00101500) stock quote, history, news and other vital information to help you with your stock trading and...
- [Homebuilder Hovnanian Faces Earnings Test as Fed Eyes Hike](https://247wallst.com/investing/2026/11/30/homebuilder-hovnanian-faces-earnings-test-as-fed-eyes-hike/)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  Hovnanian reports earnings just days before the Fed decides on rates, and the homebuilder's recovery plan leans on one fragile assumption.
- [(XHB) Trading Advice (XHB:CA)](https://www.google.com/goto?url=CAESiAEBxCJF15FZf6OR_B5ig96oRIfjM61UhgnZk5y9Y32gqe6eEBy35mta8QNW3FaPmQSH1lqt-6RjRdS-T_RNXS9NxjQc_t9wA0gcPsrLej-F8ej7r_s59PNrY2H42mzIou1QCXMB1hadZwEfOcF3w09xfxq-31GahZF4Yy_HS-72OrrzdetyTbYe&gsessionid=IgZ13JQhpK6HmvZgipdTEMHrGLDUkVil98iJScahX-RmosWv-wNkHg)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Trading Advice for iShares Canadian HYBrid Corporate Bond Index ETF XHB including day trading swing trading and long term investing plans for XHB.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 103.74 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 102.21 (+1.5%), 50d 98.97 (+4.8%), 200d 103.97 (-0.2%); 50d below 200d
Momentum: RSI(14) 56.0 | MACD 0.763 vs signal 0.585 (histogram 0.178)
Returns: 1d -0.7% | 5d +7.4% | 1m +2.4% | 3m +0.9%
52-week range: 92.84 - 121.36 (now 38.2% of the way up)
Volatility: ATR(14) 2.84 (2.7% of price) | annualised 20d 40.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 18.48 | P/B 2.18 | P/S 1.27 | 3y earnings growth n/a
Yield: 1.2%
Three-year record: +9.2% a year | beta to the market 1.40
Cost and size: expense ratio 0.35% | net assets 1.63B
What it is made of: Stocks 100.9%, Cash -0.9%
Largest holdings: Allegion PLC 3.9%, SharkNinja Inc 3.9%, Masco Corp 3.7%, Wayfair Inc Class A 3.7%, Cavco Industries Inc 3.7%
Sector mix: Consumer cyclical 62.4%, Industrials 32.7%, Basic materials 3.5%, Real estate 1.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 5 largest holdings, 18.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.73 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.2% above the current prices
Holdings read: ALLE, SN, MAS, W, CVCO
Recent rating changes among them:
  - ALLE: 2026-11-03 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - MAS: 2026-11-05 Argus Research: main, Buy -> Buy
  - W: 2026-11-12 Argus Research: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -5.6% (-97.05M) over 7d | 1 month: +9.0% (135.19M) over 30d
Shares outstanding: 15.74M | fund size: 1.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; macro data in line with expectations, technicals show no decisive breakout, and fund flows are flat. Analyst coverage is strongly bullish but does not outweigh the neutral macro/technical backdrop.

**Main reasons it gave:**
- Inflation 3.7% and unemployment 4.1% in line with expectations, no macro surprise
- Price above 20‑, 50‑, 200‑day SMAs but low volume (0.12× 20‑day avg) and RSI 54.3, no decisive breakout
- Fund flows flat (0% change) over past month, indicating no new demand
- Analyst coverage 100% buy with +10.5% price target, but not enough to outweigh neutral macro/technical context

<details><summary><b>News</b> — score +0.00</summary>

- [XLB Dec 2026 51.500 put (XLB261224P00051500) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB261224P00051500/)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest XLB Dec 2026 51.500 put (XLB261224P00051500) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.98 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 51.69 (+0.6%), 50d 50.85 (+2.2%), 200d 51.20 (+1.5%); 50d below 200d
Momentum: RSI(14) 54.3 | MACD -0.116 vs signal -0.115 (histogram -0.000)
Returns: 1d -0.3% | 5d +7.5% | 1m -1.0% | 3m -1.3%
52-week range: 43.39 - 53.90 (now 81.7% of the way up)
Volatility: ATR(14) 1.04 (2.0% of price) | annualised 20d 28.1%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Natural Resources
What it holds: P/E 21.94 | P/B 2.74 | P/S 1.71 | 3y earnings growth n/a
Yield: 1.6%
Three-year record: +10.9% a year | beta to the market 0.76
Cost and size: expense ratio 0.08% | net assets 8.45B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Linde PLC 12.8%, Newmont Corp 6.1%, Vulcan Materials Co 5.1%, Ecolab Inc 5.1%, Air Products and Chemicals Inc 4.9%
Sector mix: Basic materials 82.3%, Consumer cyclical 17.7%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 34.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.5% above the current prices
Holdings read: LIN, NEM, VMC, ECL, APD
Recent rating changes among them:
  - LIN: 2026-10-31 UBS: main, Buy -> Buy
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - VMC: 2026-11-09 Stifel: main, Buy -> Buy
  - ECL: 2026-10-29 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - APD: 2026-11-09 Citigroup: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 71.92M | fund size: 3.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The XLE ETF shows mixed signals. Analyst coverage (59% of the fund) is unanimously bullish with a +13.5% price target, and the fund fundamentals (moderate valuation, 2.2% yield, strong three‑year performance) are solid. However macro data are unremarkable, there is no surprise in rates or inflation, and the technicals suggest a slight downside bias (price below the 20‑day and 50‑day SMAs, RSI 46.8, weak MACD). Energy inventories show a small crude build (bearish) and a large natural‑gas draw (bullish), while the EIA outlook projects a 13% drop in WTI over six months, adding bearish pressure. Fund flows are flat, indicating no fresh demand. With no decisive macro or technical catalyst, a neutral stance is warranted despite the bullish analyst view.

**Main reasons it gave:**
- OPEC+ holds output quotas steady through early 2027 (supply unchanged)
- U.S. natural‑gas inventories draw 24 BCF, bullish for gas prices
- EIA forecast expects WTI crude to fall ~13% over six months
- Analyst consensus covers 59% of XLE, 100% buy with price target +13.5%

<details><summary><b>News</b> — score +0.00</summary>

- [What Winter Gas Demand Means For Funds With Oil And Gas Exposure](https://finance.yahoo.com/energy/articles/winter-gas-demand-means-funds-141137467.html)  
  <sub>Yahoo Finance, 38 minutes ago</sub>  
  Oil and gas ETFs can look identical at a glance. You see similar names, similar tickers, and it feels safe to pick one and move on.
- [Should You Invest in the Strive U.S. Energy ETF (DRLL)?](https://www.cnhinews.com/news/article_46df8502-6b06-563c-a36c-4235a1b62c17.html)  
  <sub>cnhinews.com, 4 hours ago</sub>  
  Designed to provide broad exposure to the Energy - Broad segment of the equity market, the Strive U.S. Energy ETF (DRLL) is a passively managed exchange...
- [China Nov LNG imports seen dipping on high spot prices (XLE:NYSEARCA)](https://www.google.com/goto?url=CAESlwEBxCJF1wUwPwoJhPyJ1tvYCF2yR5qUXEVh1WWFXT2V9VjDTazHj_SxNtWZwh06GCtnyoJvxxvzxANHEbdtwVRn3sn84MWRyQnfy8VJtpmDYBWBzjkP7hAkxfOqW6S5eZFY3Im9eioUJB21R6qFsXC3t-CI1y_IbURb68LrmDGdLZzrqIYgDJwpznAq9HHwzIyumMLQN7Jz&gsessionid=3tepUMFxaeGak8Ntt7bCRf0-8plMx7wE7DPbh4_oaP1aQ26N-fJM7A)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  China may import about 5.9 million tons of LNG in November, down 15% year over year as high spot prices curb purchases.
- [Morning Market Note - Back to the Grind - 11/30/26](https://www.google.com/goto?url=CAESUgHEIkXX2-VTB-1PmXkC8rp07sx7wPiMa_-k9GA4MCEw17EfajjicWIVKBYGCUB6fNEDW5SuaGx6N1fkdWnf6hk8RIhqpZN31pwvPaGi7RQW2P8&gsessionid=3tepUMFxaeGak8Ntt7bCRf0-8plMx7wE7DPbh4_oaP1aQ26N-fJM7A)  
  <sub>Howl.Link, 1 hour ago</sub>  
  Truth is stranger than fiction, but it is because Fiction is obliged to stick to possibilities; Truth isn't.” – Mark Twain.
- [OPEC+ Warns On Attacks, Shipping Costs As Delegates Say Output Quotas Stay Flat](https://www.google.com/goto?url=CAESxQEBxCJF17USCaTHsOpVpt4UTBdwS4u1P0uvVpmB_TTo5-vGHUMnvoi121-oBcMLvJPJtVM2KLuJDbdpO8YVGEpXYv61U1MWFMfMeiCIYy6DBW_KGFA6IpdTIRpKOWPYL4e2iGlSdnk1XMD-HH_F_AILTaAQkfg9vR5Vha0ePiHmwl4r79BNJJuFkW_QUGE1RH_3MUaTnA3jltFgpJELC5z636iPuOU4m19i1Ysd38hhJeH3SovrWnr1ffK1ci0asxWNtfEBPA&gsessionid=3tepUMFxaeGak8Ntt7bCRf0-8plMx7wE7DPbh4_oaP1aQ26N-fJM7A)  
  <sub>Benzinga, 18 hours ago</sub>  
  OPEC+ holds output quotas steady through early 2027, delegates say, as seven members warn that attacks on energy sites and shipping costs threaten supply.
- [58 ETFs Add to ExxonMobil (XOM) Holdings on Nov. 25](https://www.google.com/goto?url=CAESkgEBxCJF166aeD-2vfSsg-7wnBwtbKZ_rHsvzjswNH_l_05jd4mLWCYj6dtofhjQiFMnJOmCq912Y_q_AD3WIj8WTVb2mBMgemvPtwE2WhTEPxwRuijioSd3R4mzukY9e__CdfkupESEph_WF_s1AjtAZvUCmyeUS6ULYbnjJ04QqaDYKv4zM70aRtWRKKVav_Ll2w&gsessionid=3tepUMFxaeGak8Ntt7bCRf0-8plMx7wE7DPbh4_oaP1aQ26N-fJM7A)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETFs bought a net $80.8 million of ExxonMobil (XOM) shares last Wednesday, with 58 funds adding and 17 trimming positions. The buying outweighed the prior...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 62.50 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 62.63 (-0.2%), 50d 64.34 (-2.9%), 200d 59.91 (+4.3%); 50d above 200d
Momentum: RSI(14) 46.8 | MACD -1.142 vs signal -1.079 (histogram -0.062)
Returns: 1d +1.3% | 5d +3.3% | 1m -9.0% | 3m -2.3%
52-week range: 43.81 - 70.02 (now 71.3% of the way up)
Volatility: ATR(14) 1.45 (2.3% of price) | annualised 20d 30.6%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

```text
Fund type: Equity Energy
What it holds: P/E 17.48 | P/B 2.46 | P/S 1.71 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +17.0% a year | beta to the market -0.22
Cost and size: expense ratio 0.08% | net assets 46.37B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ExxonMobil Holdings Corp 24.3%, Chevron Corp 18.3%, ConocoPhillips 7.3%, Marathon Petroleum Corp 4.6%, Phillips 66 4.5%
Sector mix: Energy 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.10</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Crude oil: 418.9 million barrels, +1.1 on the week (a build), 29% percentile over 52 weeks
  Petrol: 217.7 million barrels, +1.7 on the week (a build), 58% percentile over 52 weeks
  Diesel: 105.6 million barrels, +0.7 on the week (a build), 38% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 59.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.5% above the current prices
Holdings read: XOM, CVX, COP, MPC, PSX
Recent rating changes among them:
  - XOM: 2026-11-12 Bernstein: main, Outperform -> Outperform
  - CVX: 2026-11-12 Bernstein: main, Market Perform -> Market Perform
  - COP: 2026-11-12 Bernstein: down, Outperform -> Market Perform
  - MPC: 2026-11-05 Piper Sandler: main, Overweight -> Overweight
  - PSX: 2026-11-04 Citigroup: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 186.42M | fund size: 11.65B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> XLF shows no clear macro catalyst or decisive technical break. Treasury yields rose marginally and the yield curve remains upward sloping, indicating no policy surprise. Technicals are mixed: price is slightly below the 20‑day SMA, MACD histogram is negative, and volume is low despite price being above longer‑term averages. Analyst coverage is moderately bullish (70.7% buy rating and +8.3% price target for 43% of the fund), but this limited coverage does not outweigh the lack of material changes. Fund flows are flat, suggesting no new demand. With no significant data surprise or sector shift, a neutral stance is appropriate.

**Main reasons it gave:**
- Treasury yields up 0.03% on 10‑year and curve remains upward sloping (normal)
- Technical: price 57.16 slightly below 20‑day SMA, MACD histogram negative, volume 0.08× 20‑day average
- Analyst view: 70.7% buy rating, weighted price target +8.3% for 43.3% of fund weight
- Fund flows flat: share count unchanged (+0.0% weekly, +0.0% monthly)
- News: only a financial‑stock ranking listicle and general market rally; no material macro or sector news

<details><summary><b>News</b> — score +0.00</summary>

- [Top financial stocks in November: Fiserv, Rocket Companies, Flywire (XLF:NYSEARCA)](https://seekingalpha.com/news/4677229-top-financial-stocks-in-november-fiserv-rocket-companies-flywire)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Fiserv leads financial stocks in November with a 29.73% one-month gain, followed by Rocket Companies at 27.20% and Flywire at 26.01%.
- [Dow Jones Futures Rise After Big Market Rally. Tesla, SpaceX, Nvidia Are Early Movers.](https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-bullish-move-tesla-new-buys-nvidia-ceo-jensen-huang-congress/)  
  <sub>Investor's Business Daily, 1 hour ago</sub>  
  Dow Jones futures rose after a wild, powerful market week, A SpaceX-Tesla merger is close. Nvidia CEO Jensen Huang is heading to Congress.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 57.16 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 57.24 (-0.1%), 50d 55.89 (+2.3%), 200d 54.10 (+5.7%); 50d above 200d
Momentum: RSI(14) 53.1 | MACD 0.034 vs signal 0.143 (histogram -0.109)
Returns: 1d +0.0% | 5d +4.7% | 1m +0.4% | 3m -1.0%
52-week range: 47.81 - 59.20 (now 82.1% of the way up)
Volatility: ATR(14) 0.97 (1.7% of price) | annualised 20d 24.8%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Financial
What it holds: P/E 15.26 | P/B 2.28 | P/S 3.26 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +19.3% a year | beta to the market 0.68
Cost and size: expense ratio 0.08% | net assets 53.58B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Berkshire Hathaway Inc Class B 12.7%, JPMorgan Chase & Co 11.2%, Visa Inc Class A 8.8%, Mastercard Inc Class A 6.5%, Bank of America Corp 4.1%
Sector mix: Financial services 98.2%, Technology 1.6%, Industrials 0.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 43.3% of the fund by weight
Ratings by weight: buy 70.7% | hold 29.3% | sell 0.0% (mean 1.99 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.3% above the current prices
Holdings read: BRK-B, JPM, V, MA, BAC
Recent rating changes among them:
  - BRK-B: 2026-10-22 UBS: main, Buy -> Buy
  - JPM: 2026-11-02 UBS: main, Buy -> Buy
  - V: 2026-11-11 Bernstein: main, Outperform -> Outperform
  - MA: 2026-11-11 Bernstein: main, Outperform -> Outperform
  - BAC: 2026-11-02 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 883.44M | fund size: 50.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Flat fund flows (0% change) over past month
- Analyst coverage 24% of fund, 100% buy rating, +26% price target for top holdings
- Technicals: price above 20‑day SMA but below 50‑ and 200‑day SMAs, low volume, no decisive breakout
- Macro: inflation 3.7% and unemployment 4.1% in line with expectations, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Caterpillar stock: Is CAT underperforming the industrials sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0d8ddd07bc4f22aaee838df08e7e03&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcaterpillar-stock-is-cat-underperforming-the-industrials-sector%2far-AA2iys44&c=8675752548904874895&mkt=en-us)  
  <sub>Barchart on MSN, 11h ago</sub>  
  Caterpillar Inc. (CAT), headquartered in Irving, Texas, is a global manufacturer of construction and mining equipment, engines, industrial gas turbines, and diesel-electric locomotives. With a market ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 166.69 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 165.73 (+0.6%), 50d 167.39 (-0.4%), 200d 173.08 (-3.7%); 50d below 200d
Momentum: RSI(14) 51.6 | MACD -1.275 vs signal -1.408 (histogram 0.133)
Returns: 1d +0.7% | 5d +6.6% | 1m -2.0% | 3m -4.8%
52-week range: 151.44 - 186.51 (now 43.5% of the way up)
Volatility: ATR(14) 3.57 (2.1% of price) | annualised 20d 31.5%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Industrials
What it holds: P/E 26.85 | P/B 6.33 | P/S 2.84 | 3y earnings growth n/a
Yield: 1.1%
Three-year record: +17.7% a year | beta to the market 1.00
Cost and size: expense ratio 0.08% | net assets 31.20B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: GE Aerospace 5.9%, Caterpillar Inc 5.4%, RTX Corp 5.1%, GE Vernova Inc 4.3%, Union Pacific Corp 3.4%
Sector mix: Industrials 93.0%, Technology 6.5%, Basic materials 0.4%, Consumer cyclical 0.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.25</summary>

```text
Rolled up from the 5 largest holdings, 24.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.0% above the current prices
Holdings read: GE, CAT, RTX, GEV, UNP
Recent rating changes among them:
  - GE: 2026-10-21 UBS: main, Buy -> Buy
  - CAT: 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - RTX: 2026-10-21 UBS: main, Neutral -> Neutral
  - GEV: 2026-11-11 JP Morgan: main, Overweight -> Overweight
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 136.63M | fund size: 22.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, technical momentum limited, flat fund flows, and analyst coverage only spans ~42% of the fund.

**Main reasons it gave:**
- Treasury yields rose modestly, curve remains upward sloping, no policy surprise
- XLP near 52‑week high, MACD below signal, low volume, indicating limited upside momentum
- Flat share count over past month, indicating no net inflow or outflow
- Analyst view: 100% buy rating on top holdings with +4.6% price target, covering only 41.8% of fund

<details><summary><b>News</b> — score +0.00</summary>

- [3 ETFs That Hold Walmart In Very Different Ways](https://finance.yahoo.com/markets/stocks/articles/3-etfs-hold-walmart-very-130932163.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  You can own Walmart directly or hold it through a fund that owns a basket of businesses. Owning just Walmart leaves you carrying company specific issues on...
- [Why Walmart's Risks Could Look Smaller Inside 3 ETFs](https://simplywall.st/etfs/us/nysearca-xlp/news/why-walmarts-risks-could-look-smaller-inside-3-etfs)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  Owning Walmart directly means you carry its specific issues on your own. Simply Wall St points to a high level of debt and international online operations...
- [How to Buy GE HealthCare Stock (GEHC) & What to Know Beforehand](https://www.google.com/goto?url=CAESlQEBxCJF14cEUJrl6RlZEFPLyrqxraPyazJ6Yu_Lsg0VQrWPgMmRTJkiPDeXJ6pMRI62auMJIotk1Zvk_KueBvQ_LpKkOUBAiuxYl7MFSsOjazoYIxo91L6ehDutelpyOEk-9AyN3vGcZ69OPMQ-7ohm_yL-886bENVz3HjRe8KN4qxLJ9vfGu0CKZoa4DWu3hiMS4H8oQ&gsessionid=inTt4qWGzSvfMBwiyedNvSp9lbEdoydfohWg5HJ4YFVBv93XdOkdYA)  
  <sub>The Motley Fool, 12 hours ago</sub>  
  GE HealthCare (GEHC +1.55%) is a medical technology company that was formed in January 2023 after completing a spinoff from General Electric,...
- [This ETF Has Nearly Quadrupled the S&P 500's Return in 2026. Could Buying It Today Set You Up for Life?](https://www.google.com/goto?url=CAES9QEBxCJF100eIq_ippFoLn-NCk_yCWwNMZgQk4L7TV0KGiAodtAtsSAAccspY1bB7DMV5M-G28x9SGT2cqCIpqjY_oRSp7F-FjHJoafZLajdhxb8xVKRBnRogNrgO__fEfQVeHN5_tXU8eMqE-Co6iBaNBB8eMNovpyXV7vZzzpWsROUAU5D9fVDM1_pS_Rqp-1-0clVM_8Bk_nJ6LXVOuLWdsT5wATR7B97KraBUMIIw0g_8hYxo4smE_TlKxpawo-2BCiC1lkwBYvW89pAOZMehXxfZOhs2UhumdWUcnro8NFmDpDBJnY7ZN8cyFyVc5OZNyrgzA&gsessionid=inTt4qWGzSvfMBwiyedNvSp9lbEdoydfohWg5HJ4YFVBv93XdOkdYA)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  Key Points. Healthcare stocks have roared back this year as the AI trade has hit rough waters. XLV is a fantastic healthcare ETF that has performed well,...
- [Hedge funds buy U.S. stocks for first time in four weeks](https://www.google.com/goto?url=CAESsgEBxCJF1-is0OotPNnGwiW9d1_agNMjyqb1DAtB0su3d98gP5jqCovRPazSgNLGi523SWJvjTNbzS0RgJX5znfYiPHTiqcu0OAwsDaJqTY9Oxf--hNq5-veaIZRIUlMsE9Q0Cw3cc6wi_mjCSNJ0TtsthPlJsACzrYKnZmQU2eu77th4ATd8Hv3fPyEDQy-t08Rmr4m9vwoM6LnSmTK4HaA2TH5J2BPyqvx1RIIzZJ4vwS-&gsessionid=inTt4qWGzSvfMBwiyedNvSp9lbEdoydfohWg5HJ4YFVBv93XdOkdYA)  
  <sub>TradingView, 1 hour ago</sub>  
  Hedge funds returned to buying U.S. equities for the first time in four weeks during the week ended Nov. 26, with purchases concentrated in index and...
- [Ten healthcare stocks with the biggest gains over the past month (XLV:NYSEARCA)](https://www.google.com/goto?url=CAESogEBxCJF19ooH0VLI0dugNDVxKiar5TS3-TVtjRRNHYu2tydiBCprQpnb_iWcXLrB75XSpzAd8pKvCN2eQ8P80nlUVNiBu5fRcZCa4N6SwngZqgsrWIW7luKmuD45OhQJJKbQOcl3VY7Bx0VVpopx9EvepPMu4LB5ZsxJDS-t0lzk9Wm2pMeSPtNj1OwCXyb-sWXPLhBCrJw2JjJWkwFXgNB_Vs&gsessionid=inTt4qWGzSvfMBwiyedNvSp9lbEdoydfohWg5HJ4YFVBv93XdOkdYA)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Healthcare stocks: Insmed leads the top 10 monthly gainers with a 79.49% rise, and all 10 stocks on the list gained at least 41%.
- [Consumer ETFs Wrapped Up A Green Week As ANF, KSS, DKS Lead Gains: URBN, BJ, MTN Lag](https://www.google.com/goto?url=CAESyQEBxCJF15xo6c7LtjLZRmS6Ze3GAJOxa6b85tAaWjWRpNt8sMhCSrj3F6OYQjfgH4vckh1Iz65ovrrHWlOCUQncH84SzKHWHT7mOfhFngE8xwEjfLBoniIX4jJdx-gCFiqRmfL56yQM4Wy-iJHjudhIqpLTrG_8NyRAtZRJETbW0zWjzbiO2NrHixTtNI7hKBICsQESNvPPyoPgeoHemxRFYfce6Jm7J9IC32k3K_cIEoF7BxNCaFFynpu5zfbi48sGRXRXD2HjpPc&gsessionid=inTt4qWGzSvfMBwiyedNvSp9lbEdoydfohWg5HJ4YFVBv93XdOkdYA)  
  <sub>TradingView, 6 hours ago</sub>  
  Consumer stocks rallied last week as the broader market saw a strong Thanksgiving week. Abercrombie & Fitch (ANF), Kohl's (KSS) and Dick's Sporting Goods...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 91.68 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 91.22 (+0.5%), 50d 87.22 (+5.1%), 200d 85.12 (+7.7%); 50d above 200d
Momentum: RSI(14) 57.2 | MACD 1.157 vs signal 1.293 (histogram -0.137)
Returns: 1d -1.1% | 5d +1.3% | 1m +4.0% | 3m +7.9%
52-week range: 76.62 - 92.68 (now 93.8% of the way up)
Volatility: ATR(14) 1.42 (1.6% of price) | annualised 20d 20.5%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Consumer Defensive
What it holds: P/E 24.06 | P/B 4.52 | P/S 1.32 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +12.7% a year | beta to the market 0.39
Cost and size: expense ratio 0.08% | net assets 15.03B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Walmart Inc 11.1%, Costco Wholesale Corp 9.1%, Procter & Gamble Co 7.6%, Coca-Cola Co 7.4%, Philip Morris International Inc 6.6%
Sector mix: Consumer defensive 97.0%, Financial services 1.5%, Consumer cyclical 1.5%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.81 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.6% above the current prices
Holdings read: WMT, COST, PG, KO, PM
Recent rating changes among them:
  - WMT: 2026-11-12 BTIG: reit, Buy -> Buy
  - COST: 2026-11-11 Bernstein: main, Outperform -> Outperform
  - PG: 2026-10-26 Barclays: main, Equal-Weight -> Equal-Weight
  - KO: 2026-10-28 Freedom Broker: main, Hold -> Hold
  - PM: 2026-11-03 Stifel: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 210.17M | fund size: 19.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, technical picture mixed, fund flows flat, analyst view bullish but not a macro catalyst.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.04% 3‑month, +0.03% 10‑year) and VIX fell 3.0 points to 23.6, no macro surprise
- Price above 50‑day (+3.1%) and 200‑day (+13.6%) SMA but MACD histogram negative and volume at 0.11× 20‑day average
- Fund flows flat: share count unchanged over 1 week and 1 month
- Analyst ratings 100% buy, weighted price target +10.3% above current price

<details><summary><b>News</b> — score +0.00</summary>

- [This ETF Has Nearly Quadrupled the S&P 500's Return in 2026. Could Buying It Today Set You Up for Life?](https://www.fool.com/investing/2026/11/30/etf-xlv-nearly-quadrupled-sp-500-return-2026-buying-today-set-you-up-for-life/)  
  <sub>The Motley Fool, 3 hours ago</sub>  
  Who said artificial intelligence (AI) stocks were the only way to make money in this market? In fact, healthcare stocks are having a moment right now.
- [How to Buy GE HealthCare Stock (GEHC) & What to Know Beforehand](https://www.google.com/goto?url=CAESlQEBxCJF17Fuf7ycHpSyxCcmORc3g32noI5RtcrS2wBXH44mh-ANL0_pHvWglEPPli8RptNINCd7clffQsz4h6UQmKEewQB0FnWvlBhV4KxiusEH7pzK5QokYCIopci0OI9MvCmSGuOVEs-mM1_R91U7XhtNSlP7dgiMIL4gcy6sO-szt2C3cQgktuItTdny0_4f6CK44w&gsessionid=wTLILB8GK6xBbXYAylzaVxG1jFSiO1P_Q4MoV3Yiwftd2m39Y9Mvow)  
  <sub>The Motley Fool, 12 hours ago</sub>  
  GE HealthCare (GEHC +1.55%) is a medical technology company that was formed in January 2023 after completing a spinoff from General Electric,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 183.49 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 184.77 (-0.7%), 50d 178.00 (+3.1%), 200d 161.54 (+13.6%); 50d above 200d
Momentum: RSI(14) 52.8 | MACD 0.969 vs signal 1.618 (histogram -0.649)
Returns: 1d -0.4% | 5d +3.5% | 1m -0.3% | 3m +7.6%
52-week range: 142.84 - 189.66 (now 86.8% of the way up)
Volatility: ATR(14) 3.39 (1.8% of price) | annualised 20d 23.7%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Health
What it holds: P/E 30.14 | P/B 4.82 | P/S 1.66 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +14.1% a year | beta to the market 0.41
Cost and size: expense ratio 0.08% | net assets 49.10B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Eli Lilly and Co 16.9%, Johnson & Johnson 9.8%, AbbVie Inc 7.8%, Merck & Co Inc 5.5%, UnitedHealth Group Inc 5.4%
Sector mix: Healthcare 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 45.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.3% above the current prices
Holdings read: LLY, JNJ, ABBV, MRK, UNH
Recent rating changes among them:
  - LLY: 2026-11-09 Jefferies: main, Buy -> Buy
  - JNJ: 2026-10-16 Wells Fargo: main, Overweight -> Overweight
  - ABBV: 2026-11-02 UBS: main, Neutral -> Neutral
  - MRK: 2026-11-02 Freedom Broker: main, Hold -> Hold
  - UNH: 2026-10-27 Wells Fargo: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 10d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 197.42M | fund size: 36.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Spain pivots right, adding momentum to Europe's conservative shift (EWP:NYSEARCA)](https://seekingalpha.com/news/4677171-spain-pivots-right-adding-momentum-to-europes-conservative-shift)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Spain's right-wing parties are on track for 186 of 350 seats, potentially shifting EU policy on migration, deregulation and green-transition mandates.
- [Opinion: Spain's election is a political rupture, not a market one](https://invezz.com/au/news/2026/11/30/opinion-spains-election-is-a-political-rupture-not-a-market-one/)  
  <sub>Invezz, 4 hours ago</sub>  
  Sunday's election in Spain was a political rupture. The centre-right People's Party and far-right Vox together won a majority in Congress, Pedro Sánchez...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.19 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 58.02 (-1.4%), 50d 58.35 (-2.0%), 200d 58.17 (-1.7%); 50d above 200d
Momentum: RSI(14) 46.4 | MACD -0.477 vs signal -0.362 (histogram -0.115)
Returns: 1d -0.6% | 5d +3.2% | 1m +0.3% | 3m -8.3%
52-week range: 51.57 - 63.23 (now 48.2% of the way up)
Volatility: ATR(14) 0.99 (1.7% of price) | annualised 20d 27.6%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.25 | P/B 2.19 | P/S 1.75 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: +28.0% a year | beta to the market 0.91
Cost and size: expense ratio 0.50% | net assets 1.94B
What it is made of: Stocks 99.4%, Cash 0.6%
Largest holdings: Banco Santander SA 16.4%, Iberdrola SA 14.3%, Banco Bilbao Vizcaya Argentaria SA 12.6%, Repsol SA 5.3%, Industria De Diseno Textil SA Share From Split 4.6%
Sector mix: Financial services 40.5%, Utilities 22.9%, Industrials 14.9%, Technology 6.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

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
Rolled up from the 5 largest holdings, 53.1% of the fund by weight
Ratings by weight: buy 76.3% | hold 23.7% | sell 0.0% (mean 2.29 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.9% above the current prices
Holdings read: SAN.MC, IBE.MC, BBVA.MC, REP.MC, ITX.MC
Recent rating changes among them:
  - SAN.MC: 2023-11-08 JP Morgan: main, Neutral -> Neutral
  - REP.MC: 2020-01-29 RBC Capital: up, Underperform -> Outperform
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
Shares outstanding: 37.35M | fund size: 2.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [EWZ: The Trabuco Call (NYSEARCA:EWZ)](https://seekingalpha.com/article/4972864-ewz-the-trabuco-call)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  I rate the iShares MSCI Brazil ETF (EWZ) a buy as a short-term political trade on Trabuco restoring fiscal discipline and market confidence.
- [EWZ Dec 2026 31.500 put (EWZ261204P00031500) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/EWZ261204P00031500/)  
  <sub>Yahoo Finance Singapore, 4 hours ago</sub>  
  Find the latest EWZ Dec 2026 31.500 put (EWZ261204P00031500) stock quote, history, news and other vital information to help you with your stock trading and...
- [iShares MSCI Brazil ETF seen as a buy on hopes of fiscal discipline under Trabuco.](https://www.google.com/goto?url=CAESiwEBxCJF1wdPOk7XbTCvm98PVCohhVHJTeGPO8UqCr2_WZ00HY26u4URaWNAEF8eFc_K8byvWryHHUHeOPdJ0NRSsVH_bSgRKh75SeUjR96iRZsHgLKP1nk4FjuJ_USiLYXky1MO2Q23g0hcPVc81_WMT2j5khZNjwcABQBsEgCSWzCXWZl0sqz9LIjN&gsessionid=eOXH-cDAviMrEQXhp_CVfxOrtrT8auiRi5iiAoIomuxNg4JOrv_jug)  
  <sub>Pluang, 19 hours ago</sub>  
  The iShares MSCI Brazil ETF (EWZ) is rated a buy due to expectations that new leadership under Trabuco will restore fiscal discipline and boost market...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.36 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 31.32 (+6.5%), 50d 36.11 (-7.6%), 200d 36.65 (-9.0%); 50d below 200d
Momentum: RSI(14) 52.6 | MACD -1.368 vs signal -1.859 (histogram 0.492)
Returns: 1d +0.7% | 5d +16.9% | 1m +0.7% | 3m -7.4%
52-week range: 28.54 - 43.54 (now 32.1% of the way up)
Volatility: ATR(14) 1.18 (3.5% of price) | annualised 20d 47.7%
Volume: 0.22x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.38 | P/B 1.84 | P/S 1.40 | 3y earnings growth n/a
Yield: 4.5%
Three-year record: +5.3% a year | beta to the market 0.92
Cost and size: expense ratio 0.59% | net assets 9.62B
What it is made of: Stocks 98.0%, Cash 1.6%, Preferred 0.4%
Largest holdings: Vale SA 8.7%, Petroleo Brasileiro SA Petrobras 8.5%, Nu Holdings Ltd Ordinary Shares Class A 8.5%, Itau Unibanco Holding SA 8.0%, Weg SA 3.4%
Sector mix: Financial services 31.8%, Energy 21.4%, Basic materials 13.1%, Utilities 12.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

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
Rolled up from the 5 largest holdings, 37.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.82 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +35.4% above the current prices
Holdings read: VALE3.SA, PETR3.SA, NU, ITUB4, WEGE3.SA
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
Shares outstanding: 200.55M | fund size: 6.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Three communication services stocks surge more than 50% in November (XLC:NYSEARCA)](https://seekingalpha.com/news/4677244-three-communication-services-stocks-surge-more-than-50-in-november)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  As the month of November 2026 comes to a close, the broader stock market has exhibited a mix of late-autumn consolidation and selective sector rotation.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 107.57 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 105.23 (+2.2%), 50d 107.89 (-0.3%), 200d 111.75 (-3.7%); 50d below 200d
Momentum: RSI(14) 54.4 | MACD -0.414 vs signal -0.829 (histogram 0.416)
Returns: 1d +0.1% | 5d +7.5% | 1m +6.3% | 3m -3.5%
52-week range: 99.90 - 120.08 (now 38.0% of the way up)
Volatility: ATR(14) 2.39 (2.2% of price) | annualised 20d 27.6%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Communications
What it holds: P/E 15.87 | P/B 3.10 | P/S 2.22 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +16.4% a year | beta to the market 0.93
Cost and size: expense ratio 0.08% | net assets 21.45B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Meta Platforms Inc Class A 22.0%, Alphabet Inc Class A 11.1%, Alphabet Inc Class C 8.9%, The Walt Disney Co 5.6%, Comcast Corp Class A 4.9%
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
Rolled up from the 5 largest holdings, 52.5% of the fund by weight
Ratings by weight: buy 90.6% | hold 9.4% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +30.4% above the current prices
Holdings read: META, GOOGL, GOOG, DIS, CMCSA
Recent rating changes among them:
  - META: 2026-10-22 UBS: main, Buy -> Buy
  - GOOGL: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - GOOG: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - DIS: 2026-10-16 Citigroup: main, Buy -> Buy
  - CMCSA: 2026-10-26 Freedom Broker: main, Hold -> Hold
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
Share count change: 1 week: -2.5% (-558.15M) over 7d | 1 month: -6.4% (-1.50B) over 30d
Shares outstanding: 203.56M | fund size: 21.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [How to Buy Constellation Energy Stock (CEG)](https://www.fool.com/investing/how-to-invest/stocks/how-to-invest-in-constellation-energy-stock/)  
  <sub>The Motley Fool, 14 hours ago</sub>  
  Constellation Energy (CEG) is the leading provider of carbon-free energy in the U.S. Learn more about how to invest in Constellation Energy stock,...
- [Hedge funds buy U.S. stocks for first time in four weeks](https://seekingalpha.com/news/4677322-hedge-funds-buy-us-stocks-for-first-time-in-four-weeks)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Hedge funds return to net buying U.S. equities for the first time in four weeks, favoring index and ETF products as single stocks see slight buying.
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXX4XPohL5zQ-pcLIm9hhDZgkNpbdCS3N5-noAJDPVJkgAOVceZR8cNQWH8pBla9_G5uF1SHcnyp87FcXto4ZKLwwcE6fye4tyXgBWxk8QQlGN8dX1XPfIzPA&gsessionid=hEf4fWULr2W3LHXQSQ4w8DXFvj_5och2QSdFdTbrAmoF_Znl2ODJow)  
  <sub>Coingecko, 14 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...
- [Nottingham Forest vs Brighton: Total Goals](https://www.google.com/goto?url=CAESfwHEIkXX-AqVgJbXQM-yjMhXu6JekVa9xPUdCoOvp4t07fEXTQVl3_RD0pf2sm94ktEff_X7CErXbqW0FY1Bdwvp6GP3t9UO3fMYAXfVjbsODiGHXpJQWXCj3rPHhSGMhlALz23Fbb_1NEN00dvck7BzY24wmJ2Q2RGU7E5LEuE&gsessionid=hEf4fWULr2W3LHXQSQ4w8DXFvj_5och2QSdFdTbrAmoF_Znl2ODJow)  
  <sub>Coinbase, 15 hours ago</sub>  
  Make your prediction on Nottingham Forest vs Brighton: Total Goals. Trade on the future with Coinbase Predictions.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.69 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 43.54 (+0.3%), 50d 42.15 (+3.7%), 200d 44.32 (-1.4%); 50d below 200d
Momentum: RSI(14) 57.1 | MACD 0.279 vs signal 0.341 (histogram -0.062)
Returns: 1d -0.1% | 5d +2.3% | 1m +1.3% | 3m +3.5%
52-week range: 39.25 - 47.73 (now 52.4% of the way up)
Volatility: ATR(14) 0.57 (1.3% of price) | annualised 20d 12.3%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Utilities
What it holds: P/E 17.87 | P/B 2.03 | P/S 2.51 | 3y earnings growth n/a
Yield: 2.8%
Three-year record: +15.0% a year | beta to the market 0.34
Cost and size: expense ratio 0.08% | net assets 24.25B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: NextEra Energy Inc 12.8%, Southern Co 7.9%, Duke Energy Corp 7.3%, Constellation Energy Corp 6.3%, American Electric Power Co Inc 5.2%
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
Rolled up from the 5 largest holdings, 39.4% of the fund by weight
Ratings by weight: buy 80.0% | hold 20.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.8% above the current prices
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
Shares outstanding: 163.27M | fund size: 7.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — NEUTRAL, confidence 0.20

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows modestly bullish technical signals (price above the 20‑day SMA and a positive MACD histogram) but faces a heavy roll‑cost of –8.3% annually, which is a significant head‑wind for long exposure. Large speculators remain net long (16.3% of open interest) yet reduced their position by 0.7% week‑over‑week, adding a slight bearish tilt. Recent fund inflows (+15.8% share count over the past month) indicate demand but are not enough to outweigh the structural cost drag, leading to a neutral overall view.

**Main reasons it gave:**
- Price 11.36 above 20‑day SMA (10.97) (+3.6%)
- MACD histogram +0.077 indicating bullish momentum
- Roll cost –8.3% annualized, heavy drag on longs
- Large speculators net long 16.3% of OI, down –0.7% week‑over‑week
- Fund inflow +15.8% share count over past month

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 11.36 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 10.97 (+3.6%), 50d 11.48 (-1.1%), 200d 10.38 (+9.5%); 50d above 200d
Momentum: RSI(14) 54.9 | MACD -0.146 vs signal -0.223 (histogram 0.077)
Returns: 1d +0.1% | 5d +11.0% | 1m -3.1% | 3m +0.3%
52-week range: 9.02 - 12.47 (now 67.8% of the way up)
Volatility: ATR(14) 0.23 (2.1% of price) | annualised 20d 33.3%
Volume: 0.25x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.40</summary>

```text
Cost of holding this fund instead of sugar itself: -8.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +0.3%, commodity +6.2%, gap -5.8% | 6 months: fund +16.4%, commodity +30.9%, gap -14.5% | 12 months: fund +16.6%, commodity +24.9%, gap -8.3%
A commodity fund holds futures, not sugar, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.05</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.05</summary>

```text
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 16.3% of open interest (1,144,499 contracts)
Change on the week: -0.7% of open interest
Crowding: 82% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.05</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -6.3% (-4.09M) over 7d | 1 month: +15.8% (8.26M) over 30d
Shares outstanding: 5.33M | fund size: 60.56M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — NEUTRAL, confidence 0.20

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technicals show a clear down‑trend (price below 20/50/200‑day SMAs, RSI in oversold territory, negative MACD) but volume is very low and there is no decisive technical break. Macro data show higher yields and a stronger dollar, which is mildly bearish for copper, yet there are no surprise policy moves. The fund bears a heavy -5.2% annual cost‑of‑holding drag, a bearish fundamental factor, but recent inflows (+15.8% month) indicate demand for exposure. Positioning data show a modest net‑long (9.1% of OI) with a recent decrease and a crowded short, offering mixed signals. With no clear catalyst, the safest view is neutral.

**Main reasons it gave:**
- Positioning: net long 9.1% OI, -2.1% week change, crowded short at 2% percentile
- Fund flows: share count up +5.6% weekly and +15.8% monthly, indicating inflows
- Technicals: price below 20‑, 50‑ and 200‑day SMAs, RSI 29.9, MACD negative, volume only 10% of 20‑day average
- Cost of holding: -5.2% annual cost, heavy drag on long exposure

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 32.92 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 35.85 (-8.2%), 50d 38.27 (-14.0%), 200d 37.85 (-13.0%); 50d above 200d
Momentum: RSI(14) 29.9 | MACD -1.688 vs signal -1.410 (histogram -0.277)
Returns: 1d -1.0% | 5d +0.0% | 1m -17.1% | 3m -17.7%
52-week range: 32.14 - 41.43 (now 8.4% of the way up)
Volatility: ATR(14) 0.88 (2.7% of price) | annualised 20d 32.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.30</summary>

```text
Cost of holding this fund instead of copper itself: -5.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -17.7%, commodity -15.9%, gap -1.8% | 6 months: fund -17.6%, commodity -15.1%, gap -2.6% | 12 months: fund +3.4%, commodity +8.6%, gap -5.2%
A commodity fund holds futures, not copper, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 9.1% of open interest (314,991 contracts)
Change on the week: -2.1% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +5.6% (35.74M) over 7d | 1 month: +15.8% (92.67M) over 30d
Shares outstanding: 20.64M | fund size: 679.50M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — NEUTRAL, confidence 0.20

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Gold has been under pressure, with price near its lowest level since September and outflows rising, but there is no macro surprise, no policy shift, and the technical downside lacks a decisive break on strong volume. Positioning shows a modest reduction in net long exposure, and the fund’s cost of holding is essentially zero, indicating no structural bullish or bearish drag. Given the lack of a clear catalyst, the appropriate call is neutral with low conviction.

**Main reasons it gave:**
- Gold price down and GLD outflows climbing (Benzinga)
- Price below 20‑, 50‑ and 200‑day SMAs, RSI 37.6, MACD negative (technical)
- Large speculators net long fell by 2.5% of open interest this week (CFTC positioning)
- Cost of holding near zero, indicating no structural drag (cost of holding)

<details><summary><b>News</b> — score -0.30</summary>

- [Gold Price Under Pressure as GLD ETF Outflows Climb Despite Improving Catalysts](https://www.benzinga.com/news/26/11/63690262/gold-price-under-pressure-as-gld-etf-outflows-climb-despite-improving-catalysts)  
  <sub>Benzinga, 22 hours ago</sub>  
  Gold has dropped sharply in recent months and is hovering near its lowest level since September last year, even as some fundamentals remain supportive.
- [TMAD Commodities: Gold Faces Critical Support Test](https://t.co/IqtPJ2oOqO)  
  <sub>Howl.Link, 17 hours ago</sub>  
  USO $GLD $SLV.
- [GLD NTA 27-11-2026 $3.44648](https://www.google.com/goto?url=CAESgQEBxCJF11HkdW7g9U5dBXSTwzmNWqouWbVFHNR16l5gNcxArbt-sre3BX0xoSapv0el1sGiU2YVgdauTgiAvWvcbWDz4sQy-6W7wHmP6H4wvWrb1YDl4MbBiwyjA6nq11AXdstJkHUIaubAjKk_kS-j4sPwjb-qSl0QC6yaOTwmz3I&gsessionid=qEwPILiTZN6iyDhq7pptNDTpPav92LtV4s2V8qRTV-8_eut8ROdW4g)  
  <sub>BusinessDesk, 17 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 27-11-2026 $3.44648. Financial updates and company disclosures on BusinessDesk.
- [NIO Stock Climbs Ahead of Earnings: Will Results Support the Move?](https://www.google.com/goto?url=CAEStAEBxCJF16qJjooeBYoNN6-Q440FEteWS4wG7wqclrJ-YLsVTkUlbLvsSRVKBcTdGjDyZMNATeGoI_ZgseC1h8YXqb2fgW28TG9NIOonNhyL84B7ZodmIN2zHmGrGjirEchyxQY08GTRum0foYCcVLl0bOMrUuxOVU5qEuf1P9Evt3oRBvXkgDuXItTHgDqFpFylbt6Czc8R-qktl5CCjQdplyugleYI8EhHmI7fHY8l5UMEqHI&gsessionid=qEwPILiTZN6iyDhq7pptNDTpPav92LtV4s2V8qRTV-8_eut8ROdW4g)  
  <sub>Benzinga, 18 hours ago</sub>  
  NIO stock has risen for four consecutive days, reaching its highest level since November 13, with focus being its upcoming earnings.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.30</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 334.54 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 351.27 (-4.8%), 50d 368.43 (-9.2%), 200d 402.58 (-16.9%); 50d below 200d
Momentum: RSI(14) 37.6 | MACD -11.985 vs signal -10.603 (histogram -1.382)
Returns: 1d +0.0% | 5d +3.6% | 1m -9.2% | 3m -18.1%
52-week range: 322.87 - 495.90 (now 6.7% of the way up)
Volatility: ATR(14) 8.07 (2.4% of price) | annualised 20d 33.3%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

```text
Cost of holding this fund instead of gold itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -18.1%, commodity -18.5%, gap +0.4% | 6 months: fund -18.7%, commodity -19.0%, gap +0.3% | 12 months: fund -12.7%, commodity -12.3%, gap -0.4%
A commodity fund holds futures, not gold, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 25.2% of open interest (407,834 contracts)
Change on the week: -2.5% of open interest
Crowding: 30% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 260.30M | fund size: 87.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Wheat (WEAT) · Commodity — NEUTRAL, confidence 0.15

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The wheat ETF shows no clear macro catalyst – yields moved modestly, inflation and unemployment were near expectations, and the rate path remains unchanged. Technicals are slightly bearish with price well below the 50‑day and 200‑day SMAs and RSI below 50, but there is no decisive break. The fund faces a heavy roll cost (‑9.7% annual), which is a bearish tailwind for a short position, while the US crop condition is marginally worse than a year ago, a modest bullish factor. Positioning shows a modest reduction in net short exposure, and recent fund outflows indicate reduced demand. These mixed signals lead to a neutral stance with low conviction.

**Main reasons it gave:**
- Cost of holding: -9.7% annual roll cost (heavy)
- Positioning: net short 15.2% OI, weekly change -0.6% (reduced short)
- US wheat crop condition: 48% good/excellent, down 7 points YoY
- Fund flows: -13.7% share count over month (outflows)
- Technicals: price below 50‑day and 200‑day SMA, RSI 43.6 (bearish)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.25</summary>

```text
Last close 21.73 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 21.70 (+0.2%), 50d 23.21 (-6.4%), 200d 23.64 (-8.1%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.470 vs signal -0.573 (histogram 0.103)
Returns: 1d +1.1% | 5d +1.4% | 1m -2.0% | 3m -21.9%
52-week range: 19.88 - 28.00 (now 22.8% of the way up)
Volatility: ATR(14) 0.39 (1.8% of price) | annualised 20d 22.8%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.20</summary>

```text
Cost of holding this fund instead of wheat itself: -9.7% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -21.9%, commodity -20.8%, gap -1.1% | 6 months: fund -6.8%, commodity -1.5%, gap -5.3% | 12 months: fund +3.7%, commodity +13.3%, gap -9.7%
A commodity fund holds futures, not wheat, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.20</summary>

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

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 15.2% of open interest (558,414 contracts)
Change on the week: -0.6% of open interest
Crowding: 30% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.5% (1.29M) over 7d | 1 month: -13.7% (-37.84M) over 30d
Shares outstanding: 10.98M | fund size: 238.67M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro surprise: inflation 3.7% and Fed target unchanged at 4.00%
- Technicals: price below 50‑day and 200‑day SMA, RSI near 50, low volume – no decisive break
- Positioning: large speculators net short 1.7% of OI, down 0.6% week‑over‑week (slight bullish bias)
- Cost of holding: -9.9% annual roll cost, heavy drag on long exposure
- Fund flows: 16.8% share count decline over past month, indicating outflows

<details><summary><b>News</b> — score +0.00</summary>

- [CORN Jan 2027 17.000 put (CORN270115P00017000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/CORN270115P00017000/chart/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Interactive Chart for CORN Jan 2027 17.000 put (CORN270115P00017000), analyze all the data with a huge range of indicators.
- [CORN Jan 2027 17.000 put (CORN270115P00017000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/CORN270115P00017000/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Find the latest CORN Jan 2027 17.000 put (CORN270115P00017000) stock quote, history, news and other vital information to help you with your stock trading...
- [Invest in the Turkey, Soybeans and Corn Behind Your Holiday Table for Passive Income: $90,000 Across These 3 Farm Processors Pays More Than $2,800 a Year](https://www.google.com/goto?url=CAES-wEBxCJF1z2qJD4GKuHIxAQIaAkMyWtyXYOjvRe8Hofa6Fk9t_vJYiCfJkho5_WsKd-ltbf2qbdHNUeSC-BcJUfvc-fvzf47mh6t-zzps82OBmsKwBe50pfZWdnD2UxWTTPtbGIoqCyrpmRZJxHg8xEVjqyfSZdKdcfOxDr4-h_Vbvg22fuLPrMZK0ZP5jUGUxdrLNowVHpatfVTCCYSc-JeUsqgwf-i_VxX9IhP3NJ5WiZ6LrC9M30QxCMGsZpN0FS8CLwvDVy37gVHD8sS_KahV2UBQohsvpTPwDSvXO_wxa2b1WIi1DMI8e66Cy2fHtmYAgTJJ4crVXEa9A&gsessionid=HACLKp715-kzEEuEYnjyD2SU1NMuRoVqbgL1fTdJoEvKXxzoHhOXDg)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  Many retirees build their budgets around cash that arrives on a schedule, whatever the market does. Dividends from large food processors fit that pattern...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 17.34 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 17.19 (+0.9%), 50d 18.04 (-3.9%), 200d 18.16 (-4.5%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -0.201 vs signal -0.290 (histogram 0.089)
Returns: 1d -0.7% | 5d +2.6% | 1m -0.6% | 3m -13.6%
52-week range: 16.47 - 20.29 (now 22.8% of the way up)
Volatility: ATR(14) 0.24 (1.4% of price) | annualised 20d 16.4%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.40</summary>

```text
Cost of holding this fund instead of corn itself: -9.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -13.6%, commodity -10.7%, gap -2.9% | 6 months: fund -3.1%, commodity +3.6%, gap -6.7% | 12 months: fund -3.3%, commodity +6.5%, gap -9.9%
A commodity fund holds futures, not corn, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 1.7% of open interest (1,954,229 contracts)
Change on the week: -0.6% of open interest
Crowding: 30% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.1% (-1.17M) over 7d | 1 month: -16.8% (-21.74M) over 30d
Shares outstanding: 6.22M | fund size: 107.79M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- US Treasury yields rose modestly this week, no policy surprise
- Technical indicators show price well below 20‑day, 50‑day and 200‑day SMAs, RSI 34.9, but volume low and no decisive break
- CFTC positioning shows a crowded short and net long decreased by 2.1% of open interest, indicating bearish sentiment
- Fund flows are flat, indicating no net demand shift
- Cost of holding is -1.4% per year, a drag on returns

<details><summary><b>News</b> — score +0.00</summary>

- [Gold and Silver Funds With Over 25% CAGR, What Returns Hide](https://www.indmoney.com/blog/mutual-funds/gold-silver-fund-returns-cagr)  
  <sub>INDmoney, 4 hours ago</sub>  
  The eight schemes below include five silver funds and three gold funds. Each is an ETF fund of funds, or FoF, which means it invests primarily in an...
- [TMAD Commodities: Gold Faces Critical Support Test](https://t.co/IqtPJ2oOqO)  
  <sub>Howl.Link, 17 hours ago</sub>  
  USO $GLD $SLV.
- [Silver Rate Today 30 Nov 2026 - Live Silver Prices Per 10gm & kg](https://www.google.com/goto?url=CAESYgHEIkXXPkGPHsy-g5WtctzoPRk6ahd52a93S9pR9EJ3y7Z-3d8W5UY6Utp-PbVOmfi7i1m9hecLTut1lDrf4gaS5Iw0ReR7XdTqVJ3QwQIUGx6bUIJ2ocws1loRl3hMNnWc&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>Kotak Neo, 2 hours ago</sub>  
  Silver is an ideal investment option for people seeking an affordable entry into precious metals. To know more about their suitability, here's a quick look...
- [Silver Rate Today in Madhya Pradesh, 30 Nov 2026 - Live Silver Prices Per 10gm & kg](https://www.google.com/goto?url=CAEShgEBxCJF1-3Xa5Y6bCkhs0s7WrtnYh7RWdtLAGTA_YMltJSSPSZ36huyjaRqL30b8SRXCMLyvUODcDHIHn1Qjk10rl_Lg3sjr57zJ_rowd_nGvD_-tel6RjT_NapcM8gmDPyZ951qyZ8wkozGsgWoo5pF2ckRzhX7Nsqg9zn7ONdUUmzVw4GUg&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>Kotak Neo, 3 hours ago</sub>  
  Today's benchmark silver rate in Madhya Pradesh is ₹1,85,900 per kilogram. Prices can vary by city based on international silver markets, USD/INR movements...
- [SLV Dec 2026 50.500 put (SLV261224P00050500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXX381CZA61u6upQYyqUnKIC_uM0HD4R-UNCShBlG-Pwo8fgtYTlPv9_GBl2c_KrHqNBJkBmVjQTbHeV6dG_wAfX9jctBqy7o6rrma3zLXKKPB5P4PBKBEzd19qF5wL9gBIUyTWWT0jqr50bVAVvYwwSIaMPw&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Interactive Chart for SLV Dec 2026 50.500 put (SLV261224P00050500), analyze all the data with a huge range of indicators.
- [Amplify Junior Silver Miners ETF (SILJ) Options Chain](https://www.google.com/goto?url=CAESlAEBxCJF17avPfGsbB1PGCYC4UMkN0AN6LVMZqtHXjnVh4DzIKxwTPCfWIaZdVMPYTsQK1jrAfLk_4Rimyg2EJp5W7pIUyaipe_nRg9vl8TdDfkUmvgNnqpkskWM6n5NOZ_f07iL5S2LtsQXi_xdj_LLDlzhZNepoLda8f5uriF_KHOU1yy2lZPySrt7FTaS9nbM3qWc&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  View the basic SILJ option chain and compare options of Amplify Junior Silver Miners ETF on Yahoo Finance.
- [UBS Sets $65 Silver Target, Betting Fed's Rate-Hike Cycle Has Peaked](https://www.google.com/goto?url=CAESfwHEIkXX3UpTuuQtkE0HTJi3F1dz0aSy71tdzTRQEzK6bEn-6XJNze-cPpfk6TX6L66VIAW9BRT_X92VH1NT3dbiD2LFTDJ7oZ1gzEVQ_3-frL4ylKeV7C0ZhZicqacDpbK8EEsjdlPIKWoyPSQyWXGfEHYZseOyG3fOLRJKNSI&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>BigGo Finance, 4 hours ago</sub>  
  UBS has issued a bullish report on silver, setting a target price of $65 per ounce for September 2027—roughly two-thirds above the $39 level on…
- [5 Winning ETF Areas of the Past Five Days](https://www.google.com/goto?url=CAESnQEBxCJF17-5OcHddIh4VzmW8GENTlyY6vlnV_tiovsifn_XZMQcFg0VC7ww3GNe9QNtwKe9PfrvMO5BMDhR7cCU03gs4POMbLLohT2bL9cp26LOp_b-Llhho24804JJCRmN2uW53kSwxwz2ZIeBVFy5f2wnodxsIH6SeP8jhVVT6cFeuj1x8FWcPD_wefz6Zm8wLIWCuFcWzvZWeyTL&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>TradingView, 3 hours ago</sub>  
  Wall Street was upbeat last week. Despite midweek volatility, all three major U.S. stock indexes recorded solid weekly advances. U.S. equities rallied on...
- [SLV Feb 2027 26.000 call (SLV270219C00026000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXAo5FPlJRuta5-qQswDdYH7seAkZpfAKLuLWzlzlYkMYogUlAgiO5q--RIPm5kNEQYcRszICUcwvLVipGJwivw4ZuUOEscm-qxy5FGObkEkNyyTSZmWZ-ogkiKtnYNWhoHsRbpWrsvPfJFnysMQ&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest SLV Feb 2027 26.000 call (SLV270219C00026000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Silver price today: Silver rises, according to FXStreet data](https://www.google.com/goto?url=CAESuwEBxCJF1_65lCaRxclL32Q30iUTSAm0FKBMTd4hhQ7pLLLvD2Wq0outNVtSZrlSDg6pbRH1uut-I_-Ye-88ojijk-e7rLUPsW3wcAaLVxaZhJhKiU0XGIVofAmhH2dSF2kM-OvYSgTDc2gMg81FHzoOYmRydN2FzYFSmnWWp-FnviRaQXngyCXiOeTGuQc9lX8ldG3eL7UTT8SBCCYzN1rGQadkcdqPNf_jTeXxTWKgcA5b59rNOaSnEYKT&gsessionid=f44xZ-US9tvUdVZfr5tR09FXrc78TrdRZBD8hFIdiorIfZ2uV3a6mA)  
  <sub>www.tmgm.com, 5 hours ago</sub>  
  Silver prices (XAG/USD) rose on Monday, according to FXStreet data. Silver trades at $43.94 per troy ounce, up 1.05% from the $43.48 it cost on Friday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 38.77 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 42.76 (-9.3%), 50d 49.02 (-20.9%), 200d 60.21 (-35.6%); 50d below 200d
Momentum: RSI(14) 34.9 | MACD -3.262 vs signal -3.096 (histogram -0.166)
Returns: 1d -1.6% | 5d +4.9% | 1m -18.0% | 3m -35.5%
52-week range: 36.84 - 105.60 (now 2.8% of the way up)
Volatility: ATR(14) 1.82 (4.7% of price) | annualised 20d 57.3%
Volume: 0.29x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.20</summary>

```text
Cost of holding this fund instead of silver itself: -1.4% a year -- a steady drag
Measured: 3 months: fund -35.5%, commodity -34.9%, gap -0.6% | 6 months: fund -42.7%, commodity -42.5%, gap -0.2% | 12 months: fund -19.9%, commodity -18.5%, gap -1.4%
A commodity fund holds futures, not silver, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 1.0% of open interest (122,945 contracts)
Change on the week: -2.1% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 341.45M | fund size: 13.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Macro: yields up modestly, inflation 3.7% near expectations, no policy surprise
- Technicals: price above 20d/50d/200d SMA, RSI 60.9, MACD histogram +0.153, volume 0.54x 20‑day avg
- Positioning: net long 11.4% OI, down -0.7% week, 28th percentile crowding
- Fund flows: -12.8% share count over 30d indicating outflows
- Cost of holding: 1% annual roll cost, 3‑month gap -2.0%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.64 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 25.78 (+3.3%), 50d 26.60 (+0.1%), 200d 25.43 (+4.7%); 50d above 200d
Momentum: RSI(14) 60.9 | MACD -0.066 vs signal -0.219 (histogram 0.153)
Returns: 1d +0.4% | 5d +4.2% | 1m +2.0% | 3m -2.2%
52-week range: 21.71 - 28.14 (now 76.6% of the way up)
Volatility: ATR(14) 0.30 (1.1% of price) | annualised 20d 16.5%
Volume: 0.54x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.15</summary>

```text
Cost of holding this fund instead of soybeans itself: 1.0% a year -- the roll has been paying this fund
Measured: 3 months: fund -2.2%, commodity -0.2%, gap -2.0% | 6 months: fund +5.9%, commodity +7.8%, gap -1.8% | 12 months: fund +13.5%, commodity +12.5%, gap +1.0%
A commodity fund holds futures, not soybeans, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.05</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.05</summary>

```text
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 11.4% of open interest (997,948 contracts)
Change on the week: -0.7% of open interest
Crowding: 28% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.05</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.1% (-881.06K) over 7d | 1 month: -12.8% (-5.87M) over 30d
Shares outstanding: 1.51M | fund size: 40.13M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming SOYB)

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.59 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 9.93 (-3.4%), 50d 10.24 (-6.4%), 200d 10.86 (-11.7%); 50d below 200d
Momentum: RSI(14) 44.0 | MACD -0.014 vs signal -0.001 (histogram -0.013)
Returns: 1d -2.5% | 5d -9.2% | 1m +4.5% | 3m -9.0%
52-week range: 9.00 - 16.90 (now 7.5% of the way up)
Volatility: ATR(14) 0.44 (4.6% of price) | annualised 20d 58.0%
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
Cost of holding this fund instead of natural gas itself: -7.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -9.0%, commodity +16.7%, gap -25.7% | 6 months: fund -16.9%, commodity +7.7%, gap -24.6% | 12 months: fund -32.7%, commodity -24.9%, gap -7.8%
A commodity fund holds futures, not natural gas, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-11-17, published the following Friday)
Large speculators: net short 13.0% of open interest (1,630,218 contracts)
Change on the week: +0.7% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 12.08M | fund size: 115.89M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [USO Dec 2028 35.000 call (USO281215C00035000) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/USO281215C00035000/)  
  <sub>Yahoo Finance Singapore, 4 hours ago</sub>  
  Find the latest USO Dec 2028 35.000 call (USO281215C00035000) stock quote, history, news and other vital information to help you with your stock trading and...
- [US Destroys Iranian Vessel Trying to Lay Mines in Strait of Hormuz - United States Oil Fund (ARCA:USO)](https://www.benzinga.com/news/politics/26/11/63691761/us-destroys-iranian-vessel-mines-hormuz-strait-bessent-slams-rial-crude-oil-prices-rise)  
  <sub>Benzinga, 9 hours ago</sub>  
  CENTCOM says it struck an Iranian mine-laying vessel in Hormuz as tensions rise; Bessent blasts Iran's collapsing rial and U.S. blockade.
- [Dec market outlook](https://www.google.com/goto?url=CAESgwEBxCJF15645v3F-FDSs_FQ0yeKGeYjAHkXkHRclSt7kWvEscVLTcxSPoyHcl7_n9X11ZsfLp9A9RTMBIcp_2d3-7XjUdkW_meFkG_7I2ajtNxoZndI_ID7Oxj5DQ_z6R2Ouzds1LomBv_4mfBwBZq8Vg5yew6tHKMgD1LzGYL0ihNFXQ&gsessionid=C5eWimxrcz2oiQY2I5Wabe7BYc-45KYgdC23OBUn35vteTmTPH9NFw)  
  <sub>Moomoo, 15 hours ago</sub>  
  Wall Street just delivered one of its strongest weekly rallies in months. But here's the million-dollar question: Are we finally seeing a market recovery,...
- [USO Dec 2026 136.000 put (USO261202P00136000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXpNoAygj7duy6-VKhqgrKvOcLDSWzceVj4eI9AwnjsL4r4cfF12o8cT1MpfORgBI0I_Gtwp3ws7INRTE2P6jJOdb90DSwRJbENO6VL-_bSpDMAzHfpUmvWa7OkFdHguqFZbqeNHJDn0LcmHUkmhRT1UQv&gsessionid=C5eWimxrcz2oiQY2I5Wabe7BYc-45KYgdC23OBUn35vteTmTPH9NFw)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for USO Dec 2026 136.000 put (USO261202P00136000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.16% (+0.04 on the week) | 5-year 4.77% (+0.07 on the week) | 10-year 4.95% (+0.03 on the week) | 30-year 5.32% (+0.02 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.43 (+0.62 on the week)
Volatility (VIX): 23.60 (-3.0 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.61% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 139.54 (bar of 2026-11-30), from 500 daily bars
Trend: vs 20d SMA 142.72 (-2.2%), 50d 149.71 (-6.8%), 200d 130.68 (+6.8%); 50d above 200d
Momentum: RSI(14) 43.7 | MACD -4.266 vs signal -4.013 (histogram -0.253)
Returns: 1d +1.3% | 5d -0.1% | 1m -17.0% | 3m +4.4%
52-week range: 66.17 - 169.53 (now 71.0% of the way up)
Volatility: ATR(14) 4.83 (3.5% of price) | annualised 20d 50.7%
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
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Crude oil: 418.9 million barrels, +1.1 on the week (a build), 29% percentile over 52 weeks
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-11-17, published the following Friday)
Large speculators: net long 0.8% of open interest (1,869,789 contracts)
Change on the week: -0.5% of open interest
Crowding: 25% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 119.10M | fund size: 16.62B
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

