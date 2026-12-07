# Daily report

**07 Dec 2026, 17:12 Israel time (15:12 UTC)** · 80 names checked · 1 traded · 39 with a problem

**Answers with no explanation:** 5 of 17 (the model wrote only a label, like “NEUTRAL”, where its reason should be). Their main reasons are still shown.

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 3 | 13 | 0 |
| Whole-market funds | 14 | 0 | 14 | 0 |
| Sector and country funds | 41 | 0 | 9 | 32 |
| Commodities | 9 | 0 | 2 | 7 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Toyota (TM) · Company | **Stop raised.** At +0.48R, following the price. Stop-loss raised 210.30 → 210.49. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.53R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** +0.04R, holding 2 shares. Stop-loss 1214.79. |
| Caterpillar (CAT) · Company | **Holding.** +0.09R, holding 1 shares. Stop-loss 542.28. |
| Elbit Systems (ESLT) · Company | **Holding.** +0.31R, holding 7 shares. Stop-loss 694.12. |
| Canada (EWC) · Sector or country | **Holding.** +0.71R, holding 119 shares. Stop-loss 57.36. |
| Japan (EWJ) · Sector or country | **Holding.** -0.01R, holding 76 shares. Stop-loss 87.99. |
| Spain (EWP) · Sector or country | **Holding.** +0.06R, holding 120 shares. Stop-loss 55.77. |
| Brazil (EWZ) · Sector or country | **Holding.** -0.63R, holding 207 shares. Stop-loss 31.02. |
| HDFC Bank (HDB) · Company | **Holding.** +5.08R, holding 51 shares. Stop-loss 27.44. |
| US government bonds, 7-10 years (IEF) · Index fund | **Holding.** -0.40R, holding 108 shares. Stop-loss 91.43. |
| India (INDA) · Sector or country | **Holding.** -0.13R, holding 2 shares. Stop-loss 53.93. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.45R, holding 97 shares. Stop-loss 70.73. |
| Eli Lilly (LLY) · Company | **Holding.** +0.22R, holding 3 shares. Stop-loss 1338.90. |
| Microsoft (MSFT) · Company | **Holding.** +0.40R, holding 10 shares. Stop-loss 484.11. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.21R, holding 5 shares. Stop-loss 39.99. |
| Procter & Gamble (PG) · Company | **Holding.** +2.56R, holding 2 shares. Stop-loss 171.94. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.03R, holding 1 shares. Stop-loss 193.52. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** +0.24R, holding 1 shares. Stop-loss 37.59. |
| Natural gas (UNG) · Commodity | **Holding.** +0.01R, holding 401 shares. Stop-loss 10.42. |
| Oil (USO) · Commodity | **Holding.** -0.03R, holding 28 shares. Stop-loss 147.00. |
| US media and communication (XLC) · Sector or country | **Holding.** +1.23R, holding 44 shares. Stop-loss 105.84. |
| US electricity and water (XLU) · Sector or country | **Holding.** +0.54R, holding 158 shares. Stop-loss 43.59. |
| Exxon Mobil (XOM) · Company | **Holding.** +0.17R, holding 30 shares. Stop-loss 156.60. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### JPMorgan Chase (JPM) · Company — BULLISH, confidence 0.55

**Result:** REJECTED · no room for equity JPM under its 5% cap or the sleeve budget limit: equity 98939.84, price 315.81, existing exposure 0.00, headroom 124.40

**In the model's own words:**

> Fundamentals are solid and cheap, earnings record is positive, analyst consensus is bullish, but technicals are weak and a Basel III capital increase could be a downside. Net view is modestly bullish.

**Main reasons it gave:**
- Fundamentals: trailing P/E 13.27 and forward P/E 12.33 indicate cheap valuation
- Earnings record: 3 beats and 1 miss in last 4 quarters suggests earnings upside
- Technical: price below 20‑day, 50‑day, and 200‑day SMAs with RSI 38.5 and low volume
- News: Basel III finalization could increase CET1 capital by 4% (potential downside)
- Analyst consensus: buy rating with mean price target +18% above current price

<details><summary><b>News</b> — score -0.20</summary>

- [J.P. Morgan says investors may need to shift between public and private markets](https://www.stocktitan.net/news/JPM/j-p-morgan-releases-2027-alternative-investments-outlook-4q1hpiz8h06y.html)  
  <sub>12 minutes ago</sub>  
  J.P. Morgan Asset Management (JPM) released its 2027 Alternative Investments Outlook, assessing opportunities across alternative asset classes as public and....
- [Fed Nears Basel III Finalization: Will JPM Face Capital Pressure?](https://www.google.com/goto?url=CAESowEBxCJF1wjM8WmzJvSVmj-TCQlhIQAiwGkxt9K0mpW1Vf_M1ZLBLXH5Kxp0oQMg9VJPyDcgocAJwkpVgZMOMj9gK4fYtUVnT_fcYtULOVkTioLuUkWemTLMR0CvVYsqMvYh0PUgvkbJC_haodTsrvt0sLeqRsmQa5oZaot-MbZH31_Le9ezApAeWd49qpwiu1FvEuH1HPkDBENVY_3Mbq2i34Jq&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>9 minutes ago</sub>  
  JPM's revised Basel III requirements could increase its required CET1 capital by 4%. A lower proposed G-SIB surcharge of 5.2% partially offsets the 6%....
- [J.P. Morgan turns cautious on Renk as battlefield technology shifts; stock down 5%](https://www.google.com/goto?url=CAESwwEBxCJF11EGjlcWSKY-TBlXLfItzmKQfWYmo9xQwnehWj9Ua2rwHMcXe0e7vYHAAmpOPOISdO-yDwAeOkKN2DVlKx74oKHAqAGIcdfHY_vwjL5DAV3Lg7-14b76Bvm_9M_y77-pceLSF_WFM0CeABu39ZGYrakAbEbE1pxqOgGwWMELP9bQsefjCyUk8LvD5C11GeD6Nvcqf_o3EpWAr0tsnmAC85MNayY-MlRmpkcnyQs8zbiadRwHtXGtLhBk9wDsS9g&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>5 hours ago</sub>  
  Investing.com -- Shares of German defence group Renk Group AG (ETR:R3NK) fell more than 5% after J.P. Morgan cut its rating to "neutral" from "overweight"....
- [J.P. Morgan Securities Admits Erroneous Order That Sent 16 Taiwan Weighted Stocks to Limit-Down in After-Hours Odd-Lot Trading, Absorbs NT$19.8 Million Loss](https://www.google.com/goto?url=CAESfgHEIkXXs65BHiUTiMzv8o4Edn7hGxhiAQtm2JmOv5PvI0aLQerRxERAbmM4K8ezBVdPVljrIMFO4Yy9sYJ11j4tB_rg9XpOb2M1nQkpiAb2CeYIOmjckZMyYrX8eg69HLa-3Gmq0suKAPx2NPhHFXCxn3VD0a66Z-sZqcLoJQ&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>17 minutes ago</sub>  
  Taiwan's stock market plunged 1079.63 points on December 4, yet after-hours odd-lot trading that day saw 16 weighted stocks—including United….
- [JPM Sep 2027 440.000 call (JPM270917C00440000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXLWgsfRIdjr_rWHm-CvrfQajgbwCsTLjtVuMCzzie7d7Ep1tP9haR4vPgp3Dh5cztWtixDPF7-ZnUpVsxA5Po3a6V2kBELkhzX0pcDFHPav0JTRrGWfIH1LxqGe0ZxeVXff6sJSXkR7Do8AIK&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>10 hours ago</sub>  
  Find the latest JPM Sep 2027 440.000 call (JPM270917C00440000) stock quote, history, news and other vital information to help you with your stock trading....
- [Commvault Systems and eToro have been highlighted as Zacks Bull and Bear of the Day](https://www.google.com/goto?url=CAESxgEBxCJF1zkfL4cErb-ZrzfUcpAxVUOgMnoCzPuNSjgxC3wFkhKGfCydN4HnOABJjyXU-i_aAPAsttdr8NUnznCXfcoyEvwF4-_dJMeaiE_uThQkIPf4rUQFJTlwrSZTYgDHcSg_tszIQ5d9L2YMYfIAyHJzC4yC_kI71A0a1uSrGS5szY1q-6B3-TM-wwXkcpnTziOxKVL7ieNo1uDzbG0RlfmdeKKZakEj9Lsk5qwPuJzr55C5wkwPY0R4Lea--4uiVkDlJNA&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>8 hours ago</sub>  
  For Immediate ReleaseChicago, IL – December 7, 2026 – Zacks Equity Research shares Commvault Systems CVLT as the Bull of the Day and eToro Group Ltd. ETOR....
- [PUK: Prudential buys back 412,081 shares on 30 November](https://www.google.com/goto?url=CAESnQEBxCJF17brz66oOzYhSVoXLg_CdUNe28QrrnrjTuUOWEm4KyH07H-JVW-gBxReB4TA422yuxbImgOC4HbTlF8QvTVTuTz0UHNVpTxczxJZdr6VSUIDNgv8oJBErNGgeAVPo7otF2n4w8_1PF5d2gd-JvyoucQF7NANb0E9d7rsjM2tsIwBD_v-PzgQUDXpjqryyIN2RUb0oLuAdD4P&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>3 hours ago</sub>  
  Prudential plc bought back ordinary shares from JP Morgan Securities across three trading days from 30 November to 4 December 2026, under buy-back authority....
- [JPMorgan Chase & Co. (JPM) Stock Chart](https://www.google.com/goto?url=CAESYQHEIkXXYN9l_b2_WTQs-5mcuNMbG50rr8KhOAdmXgaA5WXxL7wNO5VrtFomnMWJMcN9Cjerv1hAXD7Mod5B-rOLfGwFdtc13W9WNlR2HrsRw9uAGhSlQEeoysKGjOoZxbg&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>9 hours ago</sub>  
  JPM stock chart with daily price action, support and resistance, gaps, momentum indicators, and StockTitan technical chart context..
- [JPM Dec 2026 205.000 put (JPM261224P00205000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX7by4aIOYy2T87UyEpjK3mtrX9VYAzCck7Re-Z088PbNJO3F_Lk9N6t-0c5H6cFF34Ic-D9ufl8NjhQzTyZvAEjw58Mh0EWZ6cK-aIlwvPeMZB_tirfhhjy5RwAq0AbXShcpjRVCvGoBdprJa&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>13 hours ago</sub>  
  Find the latest JPM Dec 2026 205.000 put (JPM261224P00205000) stock quote, history, news and other vital information to help you with your stock trading and....
- [JPM Says M4 Model of MINIMAX-W Helps Alleviate Investor Concerns, Maintains Neutral Rating](https://www.google.com/goto?url=CAESgwEBxCJF12nmu1SR0wIwGdmNZmf_E4H6K06USmEVs-3ltmdOO_C8GWisQG-Nu_b13KRBLvhuVzMvcRb7-OC9Z104WYN0YoYwAfvRHc51_76qphAJZZfrkAYkOkfSnVaJCI3pNFKdO_j6r6C1ooiZbnJfq6hckcJdqWdbZERL2jTSAjRWIQ&gsessionid=DQU-m6VmJANS4ixIX_meovjIJJzaa6WDbokcDk043sMBARIwSrnUsA)  
  <sub>11 hours ago</sub>  
  JPMorgan published a research report on MINIMAX-W (00100.HK), which launched M4 last Thursday (3rd), driving the stock price to spike 19% on the day a....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.60</summary>

```text
Last close 316.45 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 326.99 (-3.2%), 50d 332.12 (-4.7%), 200d 325.63 (-2.8%); 50d above 200d
Momentum: RSI(14) 38.5 | MACD -4.888 vs signal -4.534 (histogram -0.354)
Returns: 1d -0.4% | 5d -1.8% | 1m -6.2% | 3m -10.5%
52-week range: 282.84 - 365.18 (now 40.8% of the way up)
Volatility: ATR(14) 6.96 (2.2% of price) | annualised 20d 23.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 840.37B
Valuation: trailing P/E 13.27 | forward P/E 12.33 | P/B 2.39 | PEG 1.32
Profitability: profit margin 34.6% | operating margin 44.8% | ROE 18.0%
Growth (YoY): revenue +10.2% | earnings +9.9%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 1.03 | short interest 0.9% of float
Next earnings: 2027-01-14
```

</details>

<details><summary><b>What this fund holds</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.60</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 missed
  2026-09-30 missed by 7% | 2026-06-30 beat by 4% | 2026-03-31 beat by 8% | 2025-12-31 beat by 3%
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

```text
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 24 analysts)
Ratings: 5 strong buy, 11 buy, 11 hold, 0 sell, 0 strong sell
Price target: mean 373.12 (+17.9% vs last close), range 312.00 - 425.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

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

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

_Not available today._

</details>

### MercadoLibre (MELI) · Company — BEARISH, confidence 0.45

**Result:** REJECTED · no room for equity MELI under its 5% cap or the sleeve budget limit: equity 98938.30, price 1502.40, existing exposure 0.00, headroom 124.01

**In the model's own words:**

> Technical downtrend, weak earnings record, high leverage, and modest insider buying suggest short‑term downside despite some growth news.

**Main reasons it gave:**
- Technical: price below 50‑day and 200‑day SMA with low volume
- Earnings record: 1 beat, 3 misses in last 4 quarters
- Insider purchase: officer bought 124 shares on 2026‑06‑11
- Fundamentals: high debt/equity (197%) and negative free cash flow

<details><summary><b>News</b> — score +0.20</summary>

- [MELI Dec 2026 1685.000 call (MELI261211C01685000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/MELI261211C01685000/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Find the latest MELI Dec 2026 1685.000 call (MELI261211C01685000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1410.000 call (MELI261211C01410000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXqIt0KRaYG9v9Hb5f2igzCToeJtVKnCyDdHN4dDfOSngjB3icZbaQw49dS1talOS6rfZD2szauE4quUAc6pgWRJG02HJr762iKyQAOyKxqktoFSm1uIhq9rM_orsamKwE5UY0ErVLglOBV5999A&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Find the latest MELI Dec 2026 1410.000 call (MELI261211C01410000) stock quote, history, news and other vital information to help you with your stock trading...
- [Where Could MercadoLibre Stock Be in 5 Years? Start With the Money It Lends.](https://www.google.com/goto?url=CAES3AEBxCJF14OckcxiD0TYb3B_ozEPCEuKdZbFl-aM26p45NoqO8WuP-xubyN4mno3VG3FmUGYkE58LUIERBrzdIWVHEpGBd15ZyUuLzPVlJnPwcw24P2jPIghBnjK3X8kgumRmjq8WQDnonaMNLgr9XNJ0U55cptD7ABaG-diNBdkBfW0d3K00-Fp12-HsGa_e4O2eRiqnk_8D_eZVMhXRLyfFDs2QnDt7oJwlwEYvGsgcL07PexYAxUO7Fm_qCc5cuc3XDCGYCVpFR9UPjTKTVHTROHx4iaadL4t5kkS&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>The Globe and Mail, 23 hours ago</sub>  
  MercadoLibre's marketplace provides a way to reach shoppers and merchants who may also need financial services. The credit portfolio reached almost $18...
- [MELI Mar 2027 980.000 call (MELI270319C00980000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXLhJJlyDgKtE3ChaqmqaPnnDSUH_ghaLGqFjvL0wR9uGAQotnKuCTNKxecTKLV56qeLNQQCz4cmj0iJ3SH6CYoh9U9NTrTNJR4ZoANZ5N_hTInABaj-K_elHoNI8zeC1P9PL_0kre27e3cxVim29RjG056g&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for MELI Mar 2027 980.000 call (MELI270319C00980000) – analyse all of the data with a huge range of indicators.
- [MELI261211P01285000 Interactive Stock Chart | MELI Dec 2026 1285.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXX2fzw0ccSyhpHSkKdHwyUfQFJq4v1dw9XLHU_dPhVT74quBOTtOdk9lvolb3IdnRqXI7F-OCyaF97io9olEB21dONZNZlLDMfITJ4hV2TGrjNTR1TDu2FtXNbxlBouWbt2Yb1PrHPgm_5&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo Finance, 12 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI Dec 2026 1440.000 call (MELI261231C01440000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXrqb68FBu6noezzRPPZEnjdziugkJuk6Sj_gxgQL8sFoJBBcWaZN9jILX4rvGa6JcqoagXWldykfMB5uRXa-Ty8NkZecV0pyd55ak5LaQsE77uWCHGGL6Hqu-xwKTD1EltvL8TDtMfzcP80pEdvNxUYSQaQ&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Interactive Chart for MELI Dec 2026 1440.000 call (MELI261231C01440000), analyze all the data with a huge range of indicators.
- [MELI Jan 2028 2540.000 call (MELI280121C02540000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXSbuDhvIx5-loIQDzpIxUpa3aXrK5kBmm1Zahd_EIJvaT2JDx2H9jqXTGzodMYzM3Y10NrwcLdgBGGkPmLsqZYJUDKOkKIU_rvImDDp9hlR4_PoGJlgOr8CBeRiPw3UPzbPOD8F94saAWXNM_KQ&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo Finance UK, 18 hours ago</sub>  
  Find the latest MELI Jan 2028 2540.000 call (MELI280121C02540000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1540.000 call (MELI261224C01540000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXlD8hnE64sPENkc5EbFmJzSuxex9FXCfaN2IxJ6byVoZUthjkgLmtDEVWSFGk7gKFOJtIykPhv8YJ8NSkC0NQ9FVhJQLPGV6Q3ZBk5M8YV2jnHXIaNlQOkcAaaJOUdZRonag9jOMwbqAgIh6Ba_8MZYyeOg&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1540.000 call (MELI261224C01540000) – analyse all of the data with a huge range of indicators.
- [MELI261211P01780000 Interactive Stock Chart | MELI Dec 2026 1780.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXX1aL1Y_maoR1EhKD7COYA-ZkN_C156FhyjmTeQiVXEDRs1HKHH_MJ2DJjsruPPF3MxlhevdcmP1dacxovsmmn3Bi3Q_hqqrD3erVbK596z--cZezHHzyS2IMIX7lK3hBiRa_BSehsy6Zc&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI Dec 2026 1140.000 call (MELI261218C01140000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXD_7E3DPGzWyd8LXEvAKOcLApM1Agh9ZiXZAv1uYwPFQyHtNZaCPtHUhfSicqySF1UGR9k4HTumDzb_zYadiJbyisfSv-nYdqpx1_JvMIoqVco0kxa6lo5tJ5lS06Wkeu0fN1V1kzT7aKsoPbTWnHvXWyxg&gsessionid=KE7wuM5it8n3ApTdp4VFEI0qQVu5zqOtFrg1jvj5Bv7e_Jl_zX2Osw)  
  <sub>Yahoo Finance UK, 22 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1140.000 call (MELI261218C01140000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.50</summary>

```text
Last close 1,484.29 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 1,474.35 (+0.7%), 50d 1,646.13 (-9.8%), 200d 1,741.07 (-14.7%); 50d below 200d
Momentum: RSI(14) 43.2 | MACD -39.266 vs signal -55.685 (histogram 16.419)
Returns: 1d +0.3% | 5d -3.7% | 1m -3.0% | 3m -22.9%
52-week range: 1,355.00 - 2,295.00 (now 13.8% of the way up)
Volatility: ATR(14) 53.47 (3.6% of price) | annualised 20d 38.1%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 75.25B
Valuation: trailing P/E 39.81 | forward P/E 28.02 | P/B 9.18 | PEG 0.74
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
Next earnings: 2027-02-25
```

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.10</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 8% | 2026-06-30 beat by 4% | 2026-03-31 missed by 7% | 2025-12-31 missed by 6%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score -0.20</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,148.91 (+44.8% vs last close), range 1,600.00 - 2,700.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score -0.20</summary>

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

### Nvidia (NVDA) · Company — BEARISH, confidence 0.45

**Result:** ACCEPTED · 1 shares · submitted sell 1 NVDA @ ~130.65, stop 153.87

**In the model's own words:**

> Negative news and technical downtrend outweigh strong fundamentals and earnings record for the short‑term horizon.

**Main reasons it gave:**
- Citi cuts price target 20% due to governance worries and AI chip curbs
- Jim Cramer recommends selling NVDA
- Technical downtrend: price ~36% below 200‑day SMA, RSI 31.1 (oversold)
- Strong fundamentals: trailing P/E 13.8, forward P/E 7.74, profit margin 62.5%
- Four consecutive earnings beats

<details><summary><b>News</b> — score -0.90</summary>

- [NVIDIA Corporation (NVDA) stock price, news, quote and history](https://au.finance.yahoo.com/quote/NVDA/)  
  <sub>Yahoo Finance Australia, 6 hours ago</sub>  
  NVIDIA Corporation (NVDA) · -7.76% · -30.64% · -36.52% · -25.57% · -24.30% · 352.25% · 317,180.00%. Key events. Baseline. Advanced chart. Loading...
- [Nvidia Stock Is Historically Cheap, but It Has a Problem That Neither AI Nor Jensen Huang Can Easily Fix](https://www.nasdaq.com/articles/nvidia-stock-historically-cheap-it-has-problem-neither-ai-nor-jensen-huang-can-easily-fix)  
  <sub>Nasdaq, 2 hours ago</sub>  
  Key PointsThe artificial intelligence (AI) revolution is an estimated $22.5 trillion addressable opportunity through 2031, and Nvidia is at the center of...
- [Why Is NVIDIA Stock Sinking Monday?](https://www.google.com/goto?url=CAESkgEBxCJF1yX1GCFf-j5j0glPaMf_ksHauB0JcYYCFRNbqAxs5jVRe1If_yEkspa3ZfG0PWcxE9Ajltt-TNEAUA3Mh8e5P0TjRD0fOXS1Z2u8tEZIG4CMSdeQMSeDVL-HeVbVoHHh9xRy5WyzJXCl7qllwC92r_OZ4NtvLKtNHgQbNo6h917sYuNigvq7PpRWMVc2jg&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>Benzinga, 55 minutes ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock plunged nearly 12% in Monday's premarket trading as investors assessed renewed scrutiny of CEO Jensen Huang,...
- [Nvidia Shares Extend Losses as Accounts, Huang Future in Focus](https://www.google.com/goto?url=CAESpAEBxCJF111Ggg3eOnjr80Ijvd4nTDKo1Y9We2x_cs_QoPEiCrsKg6sEtwEL4o_eROh6z5FXQkhCzjKEACOZgkyPNpko1TH5bBSkUHGE10h5vcG-ez8ONKEeFtwR0fn764bKrpTq2g9qNZjD9JMV0Yy8zNPrxU9b9fR36_kpAKEbZQ1BAsZEIPbuYA_mpCw50pZRWGyAfArffyK6nwF0WvIA7b8dmQ&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>WSJ, 3 hours ago</sub>  
  Nvidia NVDA -7.81%decrease; down pointing triangle stock fell sharply in early extended trade, deepening losses from Friday's selloff as investors...
- [Nvidia Stock Falls Again. Jensen Huang’s Return Is Getting Costlier.](https://www.google.com/goto?url=CAEShAEBxCJF15HOkSgA8RNIjZxvX2PUujRBuGLuf6rvlOzfIoz2U2FbfTBvBVl-sBHRnOzz1jq5XN4rEz8-RxIH_PQ2b1SABswNVjRfWnLnsm7eNRxIH_aJ1B-q79O02RTKnt8rFZAYmokGS7wMfRlvRsNmXQedjzWHS0oQA5P3zu0kBtkGA0k&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>Barron's, 2 hours ago</sub>  
  shareholders hoped the reinstatement of Jensen Huang as CEO would steady the stock, it has been a major disappointment. The chip maker was slipping again...
- [Jim Cramer Says Sell Nvidia Stock and Calls AMD "Such a Buy Here"](https://www.google.com/goto?url=CAESpgEBxCJF13mCFJUoCcQwR4CXhP5bN9UMFsf7W7iDyjHiezGhwOiPLP0H7tmVfW1XJvXN8wu0Dyh3ZKP15WvYtXD_jQn1enwPdhtO89aTseGgRU3tzfiFJTrPekX-j1TY0hqzk39Nk1uJt9zYThgS7ZgxA92UMhg2Sht7WAt_JB85myfTZ9whRVoBOfgXCtp4pUvz2kOLYUPJJ-T8-m6raL-9BmVoe-iE&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  Jim Cramer flipped on NVIDIA, saying it's "still worth selling a lot of right here if you can," while calling AMD "such a buy here." Cramer says he has...
- [Prediction: Dec. 17 Will Be a Crucial Moment for Nvidia Stock](https://www.google.com/goto?url=CAESoQEBxCJF13Tli7cDP5MvjbcDJteDCrLkGsUwoqMNKlR1mgzrXpo0FyMiu6hc8-v9hhOI4e1g9RLL-6NAX6bF2-sTXXun58gv9p4RivnCPhKc3bccerB25x8jpsT32ktw2FclqNQ6wgG8bWN0cFSRC4D-J2R6AAU_IhaWCiNZx1whGv7_laFQk4W2csFBPKdx3w12UzqW7cXT2SNQq_9-prXqxg&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>The Motley Fool, 6 hours ago</sub>  
  The past several weeks have been a roller coaster ride for Nvidia (NVDA -7.81%) shareholders. This top artificial intelligence (AI) stock fell amid...
- [Nvidia Stock Price Prediction Ahead of December 9 SEC Reporting Deadline](https://www.google.com/goto?url=CAESoQEBxCJF1xqdZU698WW_lEVtofYrY0DliDz6RO-dahrsQeeVcAtBn1SLGvmIs5QaH63Vc7gGfe1S2BxDTjVqUlW2y5tud0wdHIHf-ZwtY3cglHnyabOWtuHtdtchiwQI4OM9xpxMEDH3n1CYdOr9WtZ6CKmBrhDWucAhjDoURnp56LKM6DvioIIMdREBDAdtx1FLFl19Gn6JW5OrglSoOsU1IA&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>CoinGape, 3 hours ago</sub>  
  Nvidia (NASDAQ: NVDA) stock price was down 4% in pre-market trading at the time of writing. The drop comes ahead of the December 9 deadline for the company...
- [Nvidia stock warning: Citi cuts price target 20% on governance worries and AI chip curbs](https://www.google.com/goto?url=CAES0gEBxCJF17Nyi3ArW9us8AH_Mosh0U2EozbElElCFH8LRwArNvCRRrQKtespJGtRSF61YKcX3X5egXw0y99Fj2eQo5onRGvT7N2nPrRzMJk6uKwUbpdqKvvtz2VBGQtFo5Ez74aKtWUEJsZkttrwaQKbKsSEXXxnHajfE2oC6B9u_gdRA3f9iew5M5fxZE6VqjBz4QEygzA_B8mgRBkrU9_LI-J3ERQnMFgStxaKcY4DPlGMiXwP39kqt5MGRtGruja4PBWcF8zDEQe68_zXGx--Wjs&gsessionid=nuIQ60X4kCXCmDkym3jlR5j8eRJKw6IceQ5DJGb2hpFCzI9rOw6K1A)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Cracks are emerging in Wall Street's confidence in Nvidia (NVDA). Citigroup analyst Atif Malik cut his price target on the AI chipmaker to $190 from $240 on...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.90</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.50</summary>

```text
Last close 128.45 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 154.17 (-16.7%), 50d 192.78 (-33.4%), 200d 201.47 (-36.2%); 50d below 200d
Momentum: RSI(14) 31.1 | MACD -14.493 vs signal -14.641 (histogram 0.148)
Returns: 1d -7.5% | 5d -15.8% | 1m -29.3% | 3m -43.1%
52-week range: 125.53 - 239.24 (now 2.6% of the way up)
Volatility: ATR(14) 11.61 (9.0% of price) | annualised 20d 138.3%
Volume: 0.21x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.90</summary>

```text
Sector: Technology / Semiconductors | market cap 3.10T
Valuation: trailing P/E 13.80 | forward P/E 7.74 | P/B 11.61 | PEG 0.15
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.3% | free cash flow 99.24B
Risk: beta 2.32 | short interest 1.3% of float
Next earnings: 2027-02-24
```

</details>

<details><summary><b>What this fund holds</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.90</summary>

```text
Earnings record, last 4 quarters: 4 beats
  2026-12-31 beat by 6% | 2026-09-30 beat by 4% | 2026-06-30 beat by 4% | 2026-03-31 beat by 4%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

```text
Consensus: buy (mean 1.67 on a 1=strong buy to 5=strong sell scale, 58 analysts)
Ratings: 10 strong buy, 39 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 238.25 (+85.5% vs last close), range 130.00 - 369.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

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

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

_Not available today._

</details>

### Alphabet (Google) (GOOGL) · Company — NEUTRAL, confidence 0.35

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals across dimensions: news is generic with no material catalyst, technicals show a downtrend and thin volume, fundamentals are strong but earnings growth is negative, earnings record is weak (3 misses, 1 beat), and analyst consensus is bullish but already priced in. The net effect is a low‑conviction neutral stance.

**Main reasons it gave:**
- Mixed news: AI stock sell‑off and AI expansion commentary, no material catalyst
- Technical downtrend (price below 50‑day/200‑day SMA) and thin volume
- Strong fundamentals: low trailing P/E 15.1, high profit margin 50% and ROE 44.3%
- Earnings record: three consecutive misses and one beat in the last four quarters

<details><summary><b>News</b> — score -0.10</summary>

- [Is Trending Stock Alphabet Inc. (GOOG) a Buy Now?](https://finance.yahoo.com/markets/stocks/articles/trending-stock-alphabet-inc-goog-130003422.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Recently, Zacks.com users have been paying close attention to Alphabet (GOOG). This makes it worthwhile to examine what the stock has in store.
- [Alphabet (NASDAQ: GOOGL) stock performance following Brin’s AI expansion](https://www.google.com/goto?url=CAESmgEBxCJF10Km4u4i5g-kS2t0tjOdrr1cSM6WxYjaoZJnVuAcGy1T0GG0fCiUW-zmimBz76mG0da3hPfXxooYGuPEuEVHZFsN2tGiSszFRoSPlOmaQGfs6WOhOTrGlrTOJqBwCKWJ-dlqR73UhPNmApi-KoFsvJHphA5opL077CKHQfc_BmXluWQRltVKnWjLY0Tjt_Y9RYxMPwac&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Beinsure, 2 hours ago</sub>  
  Alphabet's stock performance in 2026 has been increasingly influenced by the financial cost of competing in generative AI, the pace of Gemini development...
- [Alphabet Inc. Class C Capital Stock (GOOG) Stock Price and Data](https://www.google.com/goto?url=CAESdAHEIkXXL7_fHP8tXG6ZxpIR0NwX9sQCp8dTBxM6DyhieG6oaYu2kp3TmObXB8GWt7bBfZWeBkX2tV06D9IszSlaOjVPVsCTgmTXADo9T1iFMjLsnuY86USjwsGVsGGtogHnHODVbyHly37uBg9qMEODsjY0&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Business Insider, 10 minutes ago</sub>  
  Live Alphabet Inc. Class C Capital Stock stock price, chart, historical prices and key figures from Markets Insider.
- [Google Stock (GOOGL) Falls 2.2% as AI Stocks Slide (Dec 4)](https://www.google.com/goto?url=CAEShgEBxCJF14sgTUtrsKL8ME_Fy-aofUuV8GmDDBD7k7TiX6wEOBha4LmnmdDSMAIn62ukI1sXPrBdDimWm2OXXKtSGN8C0geKaxNrtSY6FaNHzUTBKr927VCMA6tAucpg4xnTyl79MtB99fh2grAf9aB5A2HAuWg2ngv_Sji7SdMj1n6bXaw4Zw&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Gotrade, 10 hours ago</sub>  
  Google stock news: GOOGL fell 2.17% to $285.39 on Dec 4 as an AI-stock sell-off hit tech shares after a report on OpenAI's revenue.
- [Google Wants to Know You "Extremely Well." That's Alphabet's Biggest Moat in the AI Agent Race.](https://www.google.com/goto?url=CAES6wEBxCJF1_c-quBfYj22vGo0wFfjrIzRUkTE_PIcdmJhCmJuzxlYLb8j0Fw9OY75mlHBzZHQ0so7xl8JBkcVk9hVSVpsW3VclypxD4m3PPNCwTlxq7YOOgbu8yuUolbNdlDjahRyPrvMACHLZZoqG1FLmUpe4yiInKZdQ5ugHHjs51vwbXMPeO2WteAci-KyWmYy0AFRpUKglenTIpgdHiqsA2gpUmT-ljUGh1zV3PM6Pui-VP5zwi3gYzBE_fmazrDSah-EecgOK1_vdHAg8w4VgJE6R2PT7uMwBSQp6SCFusZOws_CkSSrA25_&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [1 Reason Alphabet Could Be the Best Quantum Computing Stock to Buy Before 2027](https://www.google.com/goto?url=CAEStAEBxCJF1_83QoCJeHErzGZ60mn45twTJCDoiOylH8kJ9GeU3w2VTLPS7jtf9b3-zHojtFqQDjIkG9NkmrouJR2r-uHGmVeO6Pb-F-wtQzKUuNJhEm16ijNOnQ1wRJ66LMYCp6Ib9TlwwccXt2uR-epTJR8vH-Y-4yK5GM5cnGa-e17GT724zMhMKRdwOMXUqDZrMTCqfupSmQ5j4QBbXVwgU7Tezt9R3OLepVSq7lZRnBQR5vk&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>The Motley Fool, 17 hours ago</sub>  
  Google's quantum team keeps producing some of the field's biggest results, and the rest of Alphabet foots the bill.
- [Google, Mozilla move away from P-256 encryption after NSA warning (GOOG:NASDAQ)](https://www.google.com/goto?url=CAESoQEBxCJF12IdytE1EosEZktk_lztXWU2bl454ws0nC-InYeWQkBrvQiH_Fz_eJdSMrswkZPACMzWmuoxbDW855Ns6GoDZ2SPieeK9n8tNvZu42n2S-PbSFhu5dd90rpqPrOQETbzZvdz4kYRjH3CfUVVdooaO6Tu1fN29EQ49wqr5ytyQWiAPW5Qv9L-N04stqOHEYB5bv2-lF2yaohnvE2a8Q&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Google will stop trusting P-256 certificates in Chrome on March 15, 2027, while Mozilla is also replacing browser components using algorithms derived from.
- [GOOGL Jan 2027 410.000 call (GOOGL270122C00410000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXDKMVzx4QzZLWqhGi80OO4WK-wEj4tFFDB3rD4airHoeF39IdWecgeq6166a-xAnz1CU_CBrfQXc1oZXHb7KDzR_bHuddtYGkbchdlCq0qSbtnLwWMS5dPcWERmtUTlD5zINVCjl8dF84tDgvlmc&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest GOOGL Jan 2027 410.000 call (GOOGL270122C00410000) stock quote, history, news and other vital information to help you with your stock...
- [What Is Alphabet (GOOGL) Turning Google Search Into By 2027?](https://www.google.com/goto?url=CAESnwEBxCJF1_XQrhSuXsIzHa_rVRud6XxwQP3gQ88MmaNPjoB9BjHxPPSC0Pg2FwR0yRzrS6bYtup0LuJDG33fIdzptUKNGrShgj8SQtrsBJy8GuuTlklu8y-4gBPHpve77R1DUU0cTsZD9AXnhmNpAFarlUNEtR2sgRaE38baATCkEmV2rLTEHhJ-bZ0qF2qtwR5wbe4uLuN-8kM7fGC2weI&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  Alphabet (NasdaqGS:GOOGL) is preparing to turn Google Search into a personal AI agent from 2027, moving beyond basic query responses.
- [GOOGL Dec 2026 282.500 put (GOOGL261216P00282500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXltKQROEu1xNQuhkUWJysDWK6OhTlZpR1WP0nijNYFNQGkvfRVEyLk6dfCT-TnQJIDvWOCe_gQJoHgP63koiPWadsqREVVQHVLmWSTX6m2XdIjdx4YwzUwqoHNuH3k93cqzreS4tgPthPhlzAZiQ&gsessionid=JEcOLPS3GjdFP-kBI_V8DKWU7KOeBgNyAuCaTLYztA19fkKQ2RRB7g)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Find the latest GOOGL Dec 2026 282.500 put (GOOGL261216P00282500) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 289.42 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 285.51 (+1.4%), 50d 310.26 (-6.7%), 200d 335.71 (-13.8%); 50d below 200d
Momentum: RSI(14) 48.1 | MACD -4.744 vs signal -7.716 (histogram 2.972)
Returns: 1d +1.4% | 5d -1.9% | 1m +2.4% | 3m -14.5%
52-week range: 265.29 - 402.62 (now 17.6% of the way up)
Volatility: ATR(14) 10.83 (3.7% of price) | annualised 20d 46.8%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.56T
Valuation: trailing P/E 15.11 | forward P/E 18.92 | P/B 5.39 | PEG 0.94
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -26.2%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.20 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.30</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 14% | 2026-06-30 missed by 4% | 2026-03-31 missed by 3% | 2025-12-31 beat by 4%
```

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

```text
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 394.39 (+36.3% vs last close), range 300.00 - 500.00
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

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Apple vs. ASML: Which Stock Is a Better Buy for 2027?](https://www.fool.com/coverage/better-buy/2026/12/06/apple-vs-asml-which-stock-is-a-better-buy-for-2027/)  
  <sub>The Motley Fool, 20 hours ago</sub>  
  Apple's ecosystem and ASML's chipmaking machines make very different bets on the chip economy, and valuation may settle which fits your 2027 portfolio.
- [TSMC’s CEO Says Toolmakers “Did Not Give Us Enough Tools.” That’s Good News for ASML](https://www.tikr.com/blog/tsmcs-ceo-says-toolmakers-did-not-give-us-enough-tools-thats-good-news-for-asml?ref=tikrblog)  
  <sub>TIKR.com, 3 hours ago</sub>  
  TSMC CEO C.C. Wei said on Dec. 4 that toolmakers, including ASML, Applied Materials and Lam Research, didn't deliver enough tools for TSMC to make more...
- [ASML Dec 2026 1300.000 call (ASML261211C01300000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX-cmXh-nXQNNNRg5UWPqplrA3yPUgMO84-Gy9P4KO1ufGqc-K5SUEmxDbwv6C-P0KCVnxJO0j8sMefTs5ZvmHuwVkPDr2A0HLelP2QQJaeoQFtLStGbJR9po-xdVlEKh3ymABPV4Xh0o42tk5Em0&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1300.000 call (ASML261211C01300000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1030.000 put (ASML261211P01030000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXvT8e99dYyNhfNuuXbGaHrYTkvEdYvWCfjXuJ7bm0kpXkm2haejOOC6DFS2qQPWTme2qNI3pybrmnvFVm1Ea4nTbinLh4GWs9li0yOBNXlW5NJsFVtOBckGIQtTvDmORluMW5jFMsNNPIPMzlVE8&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1030.000 put (ASML261211P01030000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1465.000 call (ASML261211C01465000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXDbOdc7zNgq_hAuw1hIjvuXewGyT7F44msu5HIlT4BbmRADR9L9-fz81u3CtXeEDWxFcjHMRnN8mkvqk3z2TKKP97sVNHirlT--c1FJ49lrn-Z-TiiMNMkthRNHJKCA-KKENl0Z-HXL0MtVSf-YE&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1465.000 call (ASML261211C01465000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1575.000 call (ASML261211C01575000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX5CKYHtp5gxiSZvvc7LzAFoO7dD1SWNnMzNd4Gglr6oHvXFm6iZEWstmadRvfpCsY1UIeK7lOdIT601lRUtyXlamnOqcbWJcVwOW5if3kcJXvE0omSRg3nE1kmSF8NTcn2f9r2F1GyHYD-OH81Jo&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1575.000 call (ASML261211C01575000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1235.000 put (ASML261211P01235000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXnSqOZsd_yV-EqDhcceYhUu9BQNB7zNDbuxQMndt6Ze2C6jDUgwc4jTrrEGlbScfZCrJ05PB_c2rKh0LTFokVdS8z2cw7vnRgMM1doyuTBdIeqIF_WwkwkuzAx6QhjVoJt3mtMzKXMN-kSz3G7X0&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1235.000 put (ASML261211P01235000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1665.000 put (ASML261211P01665000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXqaM2vAHfa51AI8POfj0mJLTeVH4QcF7DIg2KTUt8A9MtCX6JWPOE-CriSIzhUZ5YcgvbTy8SOMQktGDcZPC-XJ4M_ASWaOrJbWXJrF4CprbkeAtlYTHQqwPcWgtcZBK7XhAm9P1RH8RKdkusa10&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest ASML Dec 2026 1665.000 put (ASML261211P01665000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 980.000 put (ASML261211P00980000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXMyrxE2W55xAuIe2MfYw3aE6b3hMVY1GHLsX-HRUnUN6ZC8z9h_PJGWzHe23meDp5uQTBkqUZDXr01DCvDI4DBFMHjZki5wNI77uPY5cB8vq8dL-Pm59WpT_ZoDiDAQ2mTxkKdSVIOZEIs4z0__c&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest ASML Dec 2026 980.000 put (ASML261211P00980000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1820.000 call (ASML261211C01820000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX8zMVvDaGJcnuNJhiLES52qJJfnQ3KQtbyaqFh6DhK6iCg3WxD4emAr0Zj6eIwqnnyQZxSmE2ZTFUIXNxjFnVdQ_Slhhc1RB5uh3Nr3_KYtuexz68bXuF5z0ZjCWqtJFtzsDFBgS1LzHlzAx1wpk&gsessionid=iI7tS7dKtZfZh6U3ceTeGeP-9Uf0Hs1XpiTzuKCeaKst79P8s8Qa4A)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest ASML Dec 2026 1820.000 call (ASML261211C01820000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,315.62 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 1,383.57 (-4.9%), 50d 1,556.09 (-15.5%), 200d 1,596.47 (-17.6%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -64.616 vs signal -71.238 (histogram 6.621)
Returns: 1d -0.6% | 5d -0.0% | 1m -3.0% | 3m -25.5%
52-week range: 1,015.43 - 1,989.44 (now 30.8% of the way up)
Volatility: ATR(14) 62.28 (4.7% of price) | annualised 20d 60.7%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 507.06B
Valuation: trailing P/E 32.37 | forward P/E 20.55 | P/B 1,129.66 | PEG 0.73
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
Price target: mean 2,078.83 (+58.0% vs last close), range 840.64 - 2,857.14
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

- [CAT Dec 2026 557.500 put (CAT261211P00557500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXDp9AEHI787BpXSNuw-d7yewVXG9cfOTeKW2ChCDg7rPxBaXfDJZpajbD2tKTGQuRba5gDrmFuF2o77NF0uoD5qA2uOg847qbGKsACVa3nw1f6eNm36nMQD91ZM4FOFjWdflVOzN8ALMhiW-5&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest CAT Dec 2026 557.500 put (CAT261211P00557500) stock quote, history, news and other vital information to help you with your stock trading and...
- [Form 4 Caterpillar: Jason Kaiser (Group President) For: 25 November By Investing.com](https://www.google.com/goto?url=CAEStwEBxCJF1xi8j8tR7c24Q_sbj4b6Hd64hoaniNA92oh1pQXzapO9OZa4yP6Aiueb_n5MEGlcbp0gpUMrk4ujp_Q9j5pOLwhQct6axofHvC_p6UA1g7qJzJZ41PPYp-RO-D-iWHxCTaDxUwBQY5K8U82v7SZX8pNPlByNOwnsIjkcT2PVgyBarHc9YSkMNFfAcFnSpLnudKBfjZO_OVZcxcJ8I79COz-Nuhh32eBtcj43btRogoKG8Ng&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Investing.com Canada, 33 minutes ago</sub>  
  FORM 4, UNITED STATES SECURITIES AND EXCHANGE COMMISSION Washington, D.C. 20549. STATEMENT OF CHANGES IN BENEFICIAL OWNERSHIP
- [CAT Jan 2027 540.000 put (CAT270115P00540000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXVlgA5p30pu8g9OiaxNdmQxeDj3gAOZAMBJ6knwogZDXmgiexYDYS83wJyhWuOAAIdWIG0ggMUKAWqcbJjI31ZAC1aONPbKpLVJC5WiCXnFxPFlvK5qXMpbsOMdT2MkKcxdgdysRiCn4MAQtoDjOw3tGC&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Interactive Chart for CAT Jan 2027 540.000 put (CAT270115P00540000), analyze all the data with a huge range of indicators.
- [Token Cat (TC) Stock Chart](https://www.google.com/goto?url=CAESYAHEIkXXojm-M-k-IDUMkwPJrSPb0zKo6cuT9gUYwWWGMxIwoileTod4XrtCGiN_i9mHCuzkO4W4nnOYx1WbwYfz709l2uIobXkfNDUZ3oeGcX5Qqt-D9Nk0k09Hak-9Sw&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Stock Titan, 11 hours ago</sub>  
  TC stock chart with daily price action, support and resistance, gaps, momentum indicators, and StockTitan technical chart context.
- [CAT Dec 2026 480.000 put (CAT261231P00480000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXW9wVfdQhWG9dE1z26bYIbGbbMlQo92tm_yPGHE4rj-Q2jp7aK2WBqGC-joZkrvGannUYaAZGtgRxnxmM9V2UwEus2bwXWXDh4LcHf5vb6JjjhH4hofx8IXHuDq2NLiKkLOg1lga2ef-LLMj_&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest CAT Dec 2026 480.000 put (CAT261231P00480000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Is PACCAR Stock Outperforming the Nasdaq?](https://www.google.com/goto?url=CAESnQEBxCJF18HKWgQ_IZUG7U3MJPJngLssUIlQoWIorolf-51DmzA-veoMdAa5dBk5trBTBDKCVzXcArRRB8rmZpKle7RE5jQlHdj4t3cX0JBRNwxwGxms03Y_Vg3hXXMC6u5iOlJrN5zm3ZK3coew0FqtKe8zJuxi8rWuTzENrANVHNki4PYUS76O_AMsLRitKcxX5EeCgb2B7Lhugt74&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  Though PACCAR has outpaced the broader Nasdaq Composite over the past year, Wall Street analysts remain cautiously optimistic about the stock's prospects.
- [CAT Dec 2026 525.000 call (CAT261211C00525000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXy04A4fS4R3w_Ae56R8ErauSNES-7cbhWYRT2YfuknYyFsEPfw6g02PvWDHqFJvPyCY7niLvJinaiaymUoQlL2NjEH4JssKTTmPGxB6Lny2U4n3Z6SdIHxiUixVgpDqwzJNW2bRObbpShaO9UWCfv7g1w&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Interactive chart for CAT Dec 2026 525.000 call (CAT261211C00525000) – analyse all of the data with a huge range of indicators.
- [CAT Dec 2026 640.000 call (CAT261231C00640000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXX_XF_gF7imshcxsKhFsDs57XL3hVGnOgOs5qt4tEcn5GlERTFkTtpbFqWYARTRzBw1wZN9gNfnnY9IEUyuxwoqBbSPkWL-_L9GLcE1M9gAv0krT3Pmvrg_KlM8SoG-fxovHDEAkiYuJW1Kh53&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Find the latest CAT Dec 2026 640.000 call (CAT261231C00640000) stock quote, history, news and other vital information to help you with your stock trading...
- [CAT261231P00680000 Interactive Stock Chart | CAT Dec 2026 680.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXXlML-xiFaQadNLOBCv8IB-sw9um1L5r23PwRmqxERA0fnHTcKXlSNJ27seQApi1Cfpra05kXhwf4kPfHoU1gfvyncWZqstq1El1VL8Z9nWpLIw4cnreya-3NWHImuP0Xy_a1QxCLtQGrv&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [CAT Dec 2026 397.500 put (CAT261211P00397500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXCISTtZgvB9lyVTAD7cAlMHah-LiMq8RG6OlzvY9JyFnzuEl1yJhnXZgE774Ut-hW-rS8njRCqPYnm7dWZeNT19iP_5zTiqSBMoGzDYLijxA-HLCkZl6plYtwRSAAO-ya2WWsPAsUqyfXxYTTZk1DRNEe&gsessionid=s5iXaRM4NknVlOhs6Ixmn29hHnrzW-pwtCpP17pZX-3M2LSZ3wa--g)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 397.500 put (CAT261211P00397500), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 569.55 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 571.60 (-0.4%), 50d 667.66 (-14.7%), 200d 794.76 (-28.3%); 50d below 200d
Momentum: RSI(14) 42.5 | MACD -21.499 vs signal -31.767 (histogram 10.268)
Returns: 1d -2.9% | 5d -0.5% | 1m +2.9% | 3m -30.8%
52-week range: 510.45 - 1,064.90 (now 10.7% of the way up)
Volatility: ATR(14) 25.54 (4.5% of price) | annualised 20d 54.9%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 260.62B
Valuation: trailing P/E 22.35 | forward P/E 17.71 | P/B 12.13 | PEG 0.96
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
Price target: mean 807.26 (+41.7% vs last close), range 575.00 - 1,027.00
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

- [Bitcoin (BTC) Price Today | Quotes & News](https://www.moomoo.com/stock/BTC-CC?chain_id=Name1K9-3FXPhg.1lhc4p0&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A57%2C%22f%22%3A%22www.moomoo.com%2Fstock%2FESLT-US%22%7D)  
  <sub>Moomoo, 13 hours ago</sub>  
  Featured Tech Stocks represent leading technology companies with strong market presence, influential in their industries, and notable for robust innovation...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 721.11 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 702.54 (+2.6%), 50d 712.77 (+1.2%), 200d 785.66 (-8.2%); 50d below 200d
Momentum: RSI(14) 52.7 | MACD -0.345 vs signal -6.695 (histogram 6.351)
Returns: 1d -1.7% | 5d +3.0% | 1m +10.7% | 3m +1.8%
52-week range: 484.60 - 1,014.33 (now 44.6% of the way up)
Volatility: ATR(14) 22.66 (3.1% of price) | annualised 20d 46.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 33.81B
Valuation: trailing P/E 50.82 | forward P/E 35.40 | P/B 7.39 | PEG n/a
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
Price target: mean 837.33 (+16.1% vs last close), range 739.00 - 935.00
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

- [Stock market on December 7th: Low liquidity, bright spot from foreign investor transactions.](https://www.vietnam.vn/en/chung-khoan-phien-7-12-thanh-khoan-heo-hut-diem-sang-tu-giao-dich-khoi-ngoai)  
  <sub>Vietnam.vn, 5 hours ago</sub>  
  Amidst cautious domestic capital flows, foreign investor activity continues to be a bright spot, maintaining a net buying position.
- [Thien Long shares surged to the ceiling price amid a high bid from a Japanese partner.](https://www.vietnam.vn/en/co-phieu-thien-long-tang-tran-giua-luc-doi-tac-nhat-chao-mua-gia-cao)  
  <sub>Vietnam.vn, 5 hours ago</sub>  
  (Dan Tri Newspaper) - TLG shares surged to the ceiling price during a VN-Index decline, after the Kokuyo group registered a tender offer for nearly 17.6...
- [KLB shares continue to rise sharply.](https://www.google.com/goto?url=CAESdQHEIkXXRTzMFRGZox5Crs66E-Rc9SplD8Dr-Tsd6SFA-SrxDl5pFOQr5tGIAI1FypvwZMByIFOajHNA_H3qnrlLEWVrs9imt_gFGAHnNELZ6LUSWR0d8Sd_ld3koIWTIDr_MGl-d0b7PpgCxO2qHA7dOLRytA&gsessionid=-UD7l_fikcwwIHhFxbxcQ8TlgqzZZH6rYABKsWIQAjvUumxKgMc8Gg)  
  <sub>Vietnam.vn, 7 hours ago</sub>  
  KLB bank shares continued their strong upward trend, extending their streak to nine consecutive days of gains.
- [OYO IPO at 30% discount to unlisted price: Why pre-IPO investors face a costly reality check](https://www.google.com/goto?url=CAES3wEBxCJF17-yew6VbGaOyD8fPnyxCsaVPpj4eeKs3PB_fORwiXzpSDfWe7y88NClQBal5v4SmVj-Xiaqkz88YUYvxUMHuGj9GCS3tuHlBsUVB-l8SIz-ilULHPWAgnRfPks2Fcpagt-wwbveUr5PodN_k-hMjaCq7S1zEeeSMvBuWFtSx-Ja87S1ouYHaDRtrea-cVU30LQlNlk5DuVpUr6ycNjJZxY2kovIuPqNftAhEh2NDoYKjK6rz8o6lMHouKF8mwBHgOf3v4O5XnFqlowatHTSk9l359_5Tzj1mCiP&gsessionid=-UD7l_fikcwwIHhFxbxcQ8TlgqzZZH6rYABKsWIQAjvUumxKgMc8Gg)  
  <sub>The Economic Times, 54 minutes ago</sub>  
  OYO parent PRISM has priced its IPO at Rs 12-13 per share, nearly 30% below unlisted market quotes. The pricing highlights growing risks in India's unlisted...
- [HDFC Bank stock faces leadership reshuffle as executives retire](https://www.google.com/goto?url=CAESugEBxCJF16ddyJH87SEgwzKAQ4aecP-s8SWNH4u7-hYmsH4-FATQHbZY5rUOgrzoU8eLR5njv9bHmB8MYTcgFD2Pl4Jih3kPmks9ZWu_2vM82_nhfpN-vF6cvYTYihqPfPhXU68cfbl3_ArGIT1JXUCxEMdIA6yyLQ-2JArZdJOX7KBa0PoCcEhFJwmFt1MiXPilr91e0fEg-SqOBNpFO3NnhLb_-h7AgE6pJ_QbHT4ptghXUBzUVrKbA00&gsessionid=-UD7l_fikcwwIHhFxbxcQ8TlgqzZZH6rYABKsWIQAjvUumxKgMc8Gg)  
  <sub>AD HOC NEWS, 6 hours ago</sub>  
  HDFC Bank stock could see senior departures and role changes before the next fiscal year. The report points to retirements and a leaner management...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.70 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 27.21 (+5.5%), 50d 24.50 (+17.2%), 200d 25.01 (+14.8%); 50d below 200d
Momentum: RSI(14) 71.9 | MACD 1.236 vs signal 1.215 (histogram 0.021)
Returns: 1d +0.3% | 5d -0.2% | 1m +16.2% | 3m +27.7%
52-week range: 21.36 - 36.54 (now 48.4% of the way up)
Volatility: ATR(14) 0.64 (2.2% of price) | annualised 20d 25.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 147.69B
Valuation: trailing P/E 18.52 | forward P/E 19.96 | P/B 11.43 | PEG n/a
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
Price target: mean 31.80 (+10.8% vs last close), range 26.20 - 36.00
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

### Eli Lilly (LLY) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [LLY Stock Gets A Wall Street Boost: Why William Blair Sees More Room For Eli Lilly In Obesity And Alzheimer’s](https://www.tradingview.com/news/stocktwits:c8d2233f3094b:0-lly-stock-gets-a-wall-street-boost-why-william-blair-sees-more-room-for-eli-lilly-in-obesity-and-alzheimer-s/)  
  <sub>TradingView, 2 hours ago</sub>  
  William Blair initiated coverage of Eli Lilly (LLY) on Monday, saying the drugmaker is well-positioned to maintain its leadership in chronic weight...
- [Eli Lilly and Company (LLY) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/LLY/latest-news/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Bank of America Names Eli Lilly, ASML and Shell Among the World's Most Important Stocks.
- [Eli Lilly could test $1,443.50 high after 2.38% advance](https://www.google.com/goto?url=CAESlgEBxCJF18wWVSZM9_1YpnWLwxm0mDYgAyzJ0bBeFKgI4jwiDk-kIZyXiIdA3nA-Sqk2A7KTr6cXN0yqBIfuTCW13vJ1SPGY6IkuhQ38SQx5txwaJ5VYQ2OvnCqMDrubtrQmh65uX5_Xm7_zHg6EUJs-_eEWyRKQhMOspFveaRqSB54v79Rhl9oa3zdhW5fBcFuAxbIanjc&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>JournalArta, 1 hour ago</sub>  
  Eli Lilly (LLY) shares could soon test their 52-week high at $1,443.50 if buyers build on defensive healthcare flows and fresh clinical momentum.
- [4 stocks to watch on Monday: LLY, AMC, TSLA, and BBWI (SPX:)](https://www.google.com/goto?url=CAESkgEBxCJF16RFtnCJxdANQMP2MsbYF0NBj38zww-n_3Izu7M9p8J53M3AplTsuCpnVvCirjGsUwxMiY0ijRysewzOyj5dtOZv4lLWDWK8g2OS5Lz8k5WpydHu3WZ9fDprpd5Ts70vClzKvC0s2FG88SRr0XFBB28pYS3zYD943JsyDOq20fBefINKhOn1Pw37J0q2jA&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Stock index futures were largely lower on Monday as Tesla shares dropped 8% after the electric vehicle maker ended talks to acquire SpaceX, with traders...
- [Four Lilly medicines are in late-stage testing, with programs spanning 30-plus conditions.](https://www.google.com/goto?url=CAESsgEBxCJF10VqAcFDHrVrHMdSC9lpF-KwZqrFraVqHJd3e_hfodxkkeAjyeq71TbBsGFolY8ugpNZXGFvb9mM9gTM0FODYkt3NUxKvtNtjOHQFz3ZgVCl4LKt2ARe-4uvQ3CyqaxfZbf5GrJYzgAx9nr2UW9IBVkKgmezPD7Cl9-q_y_YXIyor3M1T_DdIexvdcGvbXjx05C_T0qF4mFFq1bJt66b94KMLhU-xsgl8sjJXmph&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>Stock Titan, 3 hours ago</sub>  
  Eli Lilly (LLY) will outline its clinical pipeline and growth strategy at Innovation Day 2026, with obesity treatments among the main topics.
- [Eli Lilly (LLY) Stock Climbs 2.38% (December 4, 2026): Up 2.3% in Five Sessions](https://www.google.com/goto?url=CAESqQEBxCJF13JFEq6DZK9CdiRwEKLchiTMaSaaN3r6PQFXjer4pVRgHrNv3IZiBB_zBnSr9Nk0Tiyw3JFa4j8ePreBU5b0yHak93pG6EmTjn8qbXuWq-lHtFLZ1ZceGq1zLrP0ueDpiXUehof_0wtmlXrhMcTzh8DJJLDoDcC8c2xyFf3OeYNLCt8i9qh2CsQS9MPlzY0WkMx7Io3HTr6SSkvWkoAs7dCJRU7w&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>JournalArta, 3 hours ago</sub>  
  Technical analysis of LLY stock on December 4, 2026: price 1424.07 USD, trend sideways, RSI 59.9, support 1347.11, resistance 1443.50.
- [LLY Dec 2026 1410.000 put (LLY261224P01410000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXX69Qh9YjBsuZZlVJ_jEHEZKXDmGYUwE3QczU1W6SdTsk0iHVfy0MvINuN6dEGfZSHZcfk7hAjyAYsDR-n-ph7PngWCI667rZ3L-ybn_ZXmw0HwXqHKbSAQR0F1ydGU4NBHVfQSCxVBqMthumq&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest LLY Dec 2026 1410.000 put (LLY261224P01410000) stock quote, history, news and other vital information to help you with your stock trading...
- [Weekly Recap: China Orforglipron launch and Inluriyo survival results](https://www.google.com/goto?url=CAESvgEBxCJF1xZoeUJrdFoBfRc_EKQokHDQSg1Y5laZIDxOVt57ES7kaSL6mpQuRuQNaKBOEJq-65uoENZ-Fh4ZLj3S4TjePn2s8b9GLP2UdGDSR78YwIfvL-e36rfZ7bnkldz-FF9QtS8OIrOZxRf1znSu3ubShBCUZrAJFgyL-rVTwmW4uFVwPvkeESNw6Us4ejOCGrWZl-r-mWLpNco8TG0618cm-YSK-FK7gy9I_CjKTBNigUjl9qq8UQc9_6HQ&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>TradingView, 4 hours ago</sub>  
  Eli Lilly and Company (NYSE:LLY) launched orforglipron in China, where it is the country's first authorized GLP-1 weight-loss pill.
- [MSFT,GOOGL,NVDA,META,AAPL,AVGO,LLY,AMZN,TSM,WMT | Stock Prices | Quote Comparison - Yahoo Finance](https://www.google.com/goto?url=CAESjwEBxCJF1yP9W2tJTQvwk8VQ09WjJDcqAdiD9vo5X91cqRsrQhOomAE71n4xQn-lKkBLZKTiAH8DWVRSDb8R_aNaB-WNYhtjxM0JY2RjMgnOhzgKh2Ojji-ElAQoIFe6BmGIHzm3BRL3k6t17w10e3VdISR7JN2UqyDOc4VYiCvkBhREsvBDSf6rCda7dsJMxQ&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  View and compare MSFT,GOOGL,NVDA,META,AAPL,AVGO,LLY,AMZN,TSM,WMT on Yahoo Finance.
- [LLY Dec 2026 1045.000 put (LLY261211P01045000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXaQNAC6hPY7_qEy12jar5eYsaujMxD6TYn15h8YSrj0-Jy-NNIUU0cB3pN7gQ7cj-CM32y9zJeRwR1Zs9gMeXWR2Xr_8OfObNbpDSU7gzzQfE7KIE2Y4Hyn36914WNogtdVlh8VdBgG27DXyDhKD8NVr3&gsessionid=xM93vHHbOkmcOu7qlTSN09B_q6ZqyGKpszU2IonF1TQPbkAUySmyEA)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Interactive Chart for LLY Dec 2026 1045.000 put (LLY261211P01045000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,416.02 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 1,402.51 (+1.0%), 50d 1,314.93 (+7.7%), 200d 1,136.20 (+24.6%); 50d above 200d
Momentum: RSI(14) 57.9 | MACD 21.372 vs signal 25.106 (histogram -3.735)
Returns: 1d -0.6% | 5d +1.6% | 1m +3.8% | 3m +26.0%
52-week range: 851.21 - 1,443.50 (now 95.4% of the way up)
Volatility: ATR(14) 41.07 (2.9% of price) | annualised 20d 28.7%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.26T
Valuation: trailing P/E 45.96 | forward P/E 27.86 | P/B 31.34 | PEG 1.25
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
Consensus: buy (mean 1.65 on a 1=strong buy to 5=strong sell scale, 29 analysts)
Ratings: 5 strong buy, 20 buy, 4 hold, 1 sell, 1 strong sell
Price target: mean 1,491.92 (+5.4% vs last close), range 940.00 - 1,720.00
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
Distinct insiders: 0 buying, 4 selling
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

### Microsoft (MSFT) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Here is What to Know Beyond Why Microsoft Corporation (MSFT) is a Trending Stock](https://finance.yahoo.com/markets/stocks/articles/know-beyond-why-microsoft-corporation-130004690.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Microsoft (MSFT) is one of the stocks most watched by Zacks.com visitors lately. So, it might be a good idea to review some of the factors that might affect...
- [Microsoft Stock Just Had Its Worst Week Since 2020 as Nadella Posts AI Essay](https://247wallst.com/investing/2026/12/07/microsoft-stock-just-had-its-worst-week-since-2020-as-nadella-posts-ai-essay/)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  Microsoft (MSFT) suffered its worst week since March 2020, sliding 9% to sit 19% below its record, as Nadella argued cheaper intelligence will get used more...
- [MSFT Suffers Worst Week In Over 6 Years: CEO Satya Nadella Pushes For Affordable AI](https://www.google.com/goto?url=CAESywEBxCJF1yUwkifvPwRQAfju9FaNGExZCEoQJTPjMBWr8Xq12G7NucsNYFQ5QuWFUf0p4sGwM1ujK1vMn1uoLIyHwVQTDYJlHC4025pO_OjxFA3upfm3inFeeXU2NirS7RFyBCuXzAqWwZK-s82x0n5lwqt3eVnEErmZ7IPTjBwutCgGZKJ_P52Jwwneq7ZQPu_7Cbo023DHLGeKGwQW0mpPw_h3_6U9i9tzRjdfB5liPVdFe9WQmGc0jnoBczZ-8H2eU4142g75CjXiHQ&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>TradingView, 9 hours ago</sub>  
  Fresh off a sharp stock selloff, Microsoft CEO Satya Nadella said the next AI race is about making intelligence useful and affordable, not simply building...
- [MSFT Dec 2026 455.000 put (MSFT261211P00455000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXHXGivmeFGN40lGLCwPRHqO1OygPZWknTQ4zedvQeGoiPjhCv1vApVFxIypTot5H30V-qwJACi890sUgC2f6HAa9oU522lNnCugOUBrScI65hRwg_7goowM2Gk-U2QFXINQVzag23nel4DQxerw&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>Yahoo Finance UK, 2 hours ago</sub>  
  Find the latest MSFT Dec 2026 455.000 put (MSFT261211P00455000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 330.000 put (MSFT261207P00330000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXqhWYw6FD4hFgf1t2v7wz0U0NoQbsTw016BjT3iw0yoVqkRBAMBINxEoI_LxtfFFtGSWSfkScm4LAsU-v_oIR9obz5fT1Z69gnkf8x2JvnHVFGOnkB9RGJhJLDgofS3G2FPWkXib5HRT1iAansw&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest MSFT Dec 2026 330.000 put (MSFT261207P00330000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 447.500 call (MSFT261202C00447500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXaBvnWi9vw8bN2jEqUoWX2DORaTOezEd4SrhAb5lLSStWaWP6Bj5SGyJ-0GMZ1rp7-ZxXCg5DSSOrJMLLXqMgGeGq05B-Y-j-WII044XkPx94Y0dE38TF7HcD7yn7jzrIqJkObFZINJpF5UXJj8Tkv7XDwg&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Interactive Chart for MSFT Dec 2026 447.500 call (MSFT261202C00447500), analyze all the data with a huge range of indicators.
- [MSFT Dec 2026 520.000 put (MSFT261207P00520000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXbrC-cBdA6knwIc6DF5kHY4BQFhYFjFxbXk0VC6bzVPEM3H1R81sAEFSohpJMCFzuNPXhpb1CMhan_BlIMxuCQwbOtDTNVx26Df52HotUkjN24OA9NOdOaiz3ZC2iDtUzeE9GgnRj57vcYq_k7g&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Dec 2026 520.000 put (MSFT261207P00520000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 335.000 put (MSFT261207P00335000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXLWmxfvjsUVlZlqcU-_I_B25p52POZ3DKmjIRd8LMSDxtBdKFoeWcbPA7nZ70OKuUQ4v5_abxtyzvzmPlyENXaDbkUYhnCNMYFopSiy_PGL3oO3N9M7ylt5HtZgfjOWvyxFOrhuEcNhC3r-_zSQ&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Dec 2026 335.000 put (MSFT261207P00335000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 417.500 put (MSFT261207P00417500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX-xe1J7MBMTW27Ma_Q2aoCPBe_h3-36Z2FxEBn5mb2hBkUJJd12tEcfwQ2uLEDcQI9y8f_Qq4bSYaEXt1hyF0U6jpsO4PKBX95EGsdp_kfgaxzRKp4Pws9Yu8qzRO40ebArSlTnoqF3hgmMg3Dg&gsessionid=s7xSNZVpFeVvzZZmv7V75mEryRK5GtMfxWa3iqVW8FRE1SJsHKJ8gg)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest MSFT Dec 2026 417.500 put (MSFT261207P00417500) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 457.64 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 497.35 (-8.0%), 50d 515.57 (-11.2%), 200d 447.42 (+2.3%); 50d above 200d
Momentum: RSI(14) 31.9 | MACD -16.030 vs signal -11.339 (histogram -4.692)
Returns: 1d +1.7% | 5d -6.1% | 1m -14.6% | 3m -7.3%
52-week range: 352.83 - 555.80 (now 51.6% of the way up)
Volatility: ATR(14) 15.18 (3.3% of price) | annualised 20d 27.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.40T
Valuation: trailing P/E 23.90 | forward P/E 18.90 | P/B 7.23 | PEG 1.43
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
Price target: mean 636.18 (+39.0% vs last close), range 440.00 - 870.00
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
Last 180 days: bought 518,348 shares in 17 transaction(s) | sold 245,192 shares in 10
Net: +273,156 shares (+3.3% of insider holdings) | insiders hold 8,614,385 shares
Distinct insiders: 0 buying, 4 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-10 NUMOTO TAKESHI (Officer): 5,000 shares, 2.65M
  - 2026-11-09 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-10-13 HOOD AMY E (Chief Financial Officer): 7,305 shares, 3.98M
  - 2026-09-14 HOOD AMY E (Chief Financial Officer): 41,674 shares, 20.76M
(12 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Novo Nordisk A/S (NOVO-B.CO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/NOVO-B.CO/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest Novo Nordisk A/S (NOVO-B.CO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [NVO Down 19% Year to Date: How Should Investors Approach the Stock?](https://www.google.com/goto?url=CAESpAEBxCJF13lE4z-gu5ZophkGJH5mRZXf6fkTeJDoY_Auwfg2VaZLmxh4SsNpt_PpGysNqmBSB2wOPhYKEJ3qfNU63aQ2CCsvrO0AZinwjOUFqDfM1mB3EjExJqAP1uzTI2RceOF4SUciavoOEMek0JxBS6ml10_0rodHfbtwfy6wtZshPiGNdV3he3L4j_lynh9QdW51OT1ffTjCwFey92zbWUvxtQ&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Zacks Investment Research, 40 minutes ago</sub>  
  NVO shares are down 19% year to date as pricing pressures, competition and clinical setbacks weigh. Novo's latest 2026 outlook implies broadly flat adjusted...
- [Novo Nordisk A/S (NVO) is Attracting Investor Attention: Here is What You Should Know](https://www.google.com/goto?url=CAESoAEBxCJF1_TMJ4IMKenJtxQnLEaFmosVv8_00PHcfIWd5v8hewh_u1_kd3WqVaIiiPzKvlYQCyMX8tfXr-RqCvl0N4YcLAEqKpdZp_U9p__UABUJcTFuE6VPAahC42a4qkl6oM-XRDzvok23ymIks04OYboQmqVCTL7j0rggHuGuGBaO8AExM194Q1ZC14G6yp3K6o3LniJ4FSj4tF6WOSrJ&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Novo Nordisk (NVO) is one of the stocks most watched by Zacks.com visitors lately. So, it might be a good idea to review some of the factors that might...
- [Novo Nordisk (NVO) has bought back 47 million B shares since February under a plan capped at DKK 15B.](https://www.google.com/goto?url=CAESqgEBxCJF1wpH3aIdwNzgzGm6wfEAx5puhpI6wDhWuNIZ50J4ikoSX4WNcHAnyFRh8Jfjqbk6x93NvAATR7peIudwDj_sjH3RJSF2Xgp0Yf5rZFdsl5LCaWmhvHPmy4Ed6qhjxlX_QC--ooIkqpbTQJq3xv3t55t1Knl7P6CEVxufsmhja9nJgh6nob2ACQFyq1sa333jOLvbt-B_r9AZWJTmH_EJqpVm2PcomA&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Stock Titan, 2 hours ago</sub>  
  The May program accounted for 32.3 million B shares repurchased for DKK 9.24 billion. It allows up to DKK 11.2 billion in buybacks through Feb. 1, 2027.
- [2 Healthcare Stocks That Keep Raising Guidance — and Why Many Investors Keep Ignoring Them](https://www.google.com/goto?url=CAES6gEBxCJF17HfLIuxHfdqDM030C13Yzwf47FYLu6Hf7QE2mbiJayjTzmGtjw57hmqS_vTtLXNL6Gx8ZG8GwLiE4oOPM2Tt4taTFZGbLV-skbPb80gZt_h4CpOOGc9_0GHRFcyYCGjdkKR9acGjQsPszkTSgqwg0CXKm4eR_hCbuR3H4Crrqb0QpSSLL93ll59YJtl8EVYhmaps29IUsZcvVvWPV8KbGtdT3H_U9JJ3F3VYUB7RJ2p3PEBrlyVxWbjIxJnm_Epwiz5FLto2WwWLH62O9CH-VVSKJzZcadQe2s0k_lfyintZ_eYkiI&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>The Globe and Mail, 19 hours ago</sub>  
  Wall Street has taken a dim view of Novo Nordisk(NYSE:NVO) and Pfizer(NYSE:PFE). The stocks have fallen dramatically from their highs, with Pfizer off 50%...
- [NVO Dec 2026 41.500 put (NVO261211P00041500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXfcJxBIZiooeha1yo4dSkkkiN9RHE8nxvEVca4WYEKEi8B_YGHmXVT5S0HU47WhbAIk3pAgpogboMnJWEtnDJkb4ZO8F4FIG6f_pBt3SudtryhklpPfHGLLS_euziJUNePYIvWydHXkN4UrJJ&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Find the latest NVO Dec 2026 41.500 put (NVO261211P00041500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO DCF Analysis: Intrinsic Value $99 vs Price $41](https://www.google.com/goto?url=CAESkQEBxCJF1w2H0Qs-FAna7sjZIx-O1I5xSU-HPcumEOHtIOGZSqcWJkz5dbOYBtwA75p_3UB62pFpZtXrlMD6BaKREDZRit5GGhhHCu8SLITc7i8vcTF2ux63ShQnREp6NmJ84Z-pEQpFrMMl87nl2LyjzN1271qrYaGV4Xbhlmat2b7CgCd7cC4IHvIy1B9J3lhk&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>GuruFocus, 2 hours ago</sub>  
  We ran a discounted cash flow (DCF) analysis on Novo Nordisk AS (NVO), which trades at $41.23 with a market capitalization of $183207 mil.
- [MU Stock Upgraded By Goldman Sachs After Pullback, Analyst Sees Tight DRAM Supply Supporting 2027 Outlook](https://www.google.com/goto?url=CAES5AEBxCJF14jKgiDqOFStF7PxudKNoTjIzP5WuL1Ppi_loB6N_tALjfzKATx6dZQlY0RxXaXxJGY2VUG4vRGvjmBNpVDNsnJ99NpXMtcTymPxM-BstRujaM4yfb3c9S1j0z_nDaa3XVWNu5JwXkDiN1fZ84867MdxXt4JSLanWfaqml3cJN8uQYrBmz5lDGiKVl6mnSGVzD9q3Eu8WKu9TnJ8C7HAVOeUmG0S5GDiOzaa-OHlJ19ZB1IYae8bvqDWz-7O6LTeSBXBWIaEi-kOymOVGyy64jiC3-6b33nrID85nISa9Wk&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Stocktwits, 23 hours ago</sub>  
  Micron Technology (MU) drew a bullish call from Goldman Sachs on Thursday, with the firm citing the stock's recent pullback and expectations of tight DRAM...
- [Novo Nordisk (CPSE:NOVO B) Wins FDA Approval For 25 Mg Ozempic Pill](https://www.google.com/goto?url=CAESkAEBxCJF1wUbtSq_ce-TVFX8dIIt-RdJxwGDrPO5l4ZZP-WE_srgbqPb9_EBNt2_9kogaSJGuOzeNfzfvfAaIvywwtbttyATDUfjHzLenJ6oi4ItFiVccgsAxmJ8fz6VPjpQQvkmLxnRwCjtgjqW9Tvav5C9vpxmxQnZz3c0lqSHxtHpVjsQiU2mep6_YSlz-iQ&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Novo Nordisk (CPSE:NOVO B) received FDA approval for a 25 mg oral Ozempic dose for type 2 diabetes and cardiovascular risk reduction. The newly cleared 25...
- [Novo Nordisk’s Biggest Growth Engine Could Become Its Biggest Risk, Morgan Stanley Warns](https://www.google.com/goto?url=CAES3AEBxCJF11y2F1Wv02wVli3w-urZYUaodeOkVKOsbBjVjb0lkhmQ1L8uwwM7tM9dwUfv3YUxLUjyaDGGKZ1sr9SwyIVbWQLkN10MpXTOVti04G4oZJ-U10RokTM_Q8VOVSt_8CNiLxEX8sBbTfMYB-UFE_pZJweqPh2qOeyrJwCViRmmMpJnlNmAiQRTA7pUOX0sHBSyiUR_uvsoPKfIIWxJUTxfaAwY8kyptHUrKoMZAgBt3Xad-9JL2oXIIj7r17n7VMJ8CMX0RANiLgas-ViobwDTpempJuqcRb8s&gsessionid=SP_gHSA3Aned4T0RWzSK_h1zT3tBCmb22q3Z58Of03CdAms9-TK0wg)  
  <sub>Stocktwits, 22 hours ago</sub>  
  NVO Stock: Why Morgan Stanley Is Bearish On Novo Nordisk Despite Its Weight-Loss Drug Opportunity. Morgan Stanley downgraded Novo to 'Underweight' from 'Equal...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.13 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 40.62 (+1.3%), 50d 39.58 (+3.9%), 200d 42.48 (-3.2%); 50d below 200d
Momentum: RSI(14) 54.3 | MACD 0.317 vs signal 0.211 (histogram 0.106)
Returns: 1d -0.2% | 5d -0.0% | 1m +2.1% | 3m -8.9%
52-week range: 35.29 - 63.98 (now 20.4% of the way up)
Volatility: ATR(14) 1.01 (2.5% of price) | annualised 20d 30.1%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 181.18B
Valuation: trailing P/E 10.39 | forward P/E 11.71 | P/B 5.54 | PEG 3.96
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
Price target: mean 44.73 (+8.8% vs last close), range 38.99 - 63.36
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

- [PG Dec 2026 90.000 put (PG261224P00090000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/PG261224P00090000/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest PG Dec 2026 90.000 put (PG261224P00090000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Is PG&E Corporation Stock Underperforming the Dow?](https://www.google.com/goto?url=CAESmAEBxCJF16Qifb2IqA6JCyKfuRxqBEme9t-eNyCyrwhuew4pV8Zk_2knVu8aH190ciVF-bliG9eYkOvRfzODScNRhnDW8Y2RTZNZa2uct3634c4M08o1YtOGqR6Qkhoo6S4CIYhz7iYbgEptAQpmU1TrQIYBzTNznsKzx7G4Hah2ZSnYa36rNQ396O-lqXUfrpqoQqdug5SeiQ&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>Barchart.com, 4 hours ago</sub>  
  PG&E Corporation has underperformed the Dow over the past year, and analysts remain somewhat bullish on the stock.
- [The Best 3 ETFs to Buy for 2027 That Don't Lean on AI Stocks](https://www.google.com/goto?url=CAESogEBxCJF14UkwBrkYluDlKWXR7zdECdUEYDry39R53aB88pPRrgOdkxWmtqEV-s-twPCt8c9P7nbTXfo3HVgxsk8MN4Lp8gsBSLX0J4OlFydV9ofKgMXdT5Nkh0-MeTabGy45EzSiQMY29Hsx5PQCOU6mVP4em08iouO2Qg07GUJP-K8bqNqzJSvQ8ctiBBICCuQQLLWdUuqlV7R_wpUrV05vSM&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>The Motley Fool, 14 hours ago</sub>  
  As of Dec. 3, the Vanguard S&P 500 ETF (VOO -1.49%) had returned around 9% in 2026, including dividends. Three other exchange-traded funds (ETFs) did far...
- [RBC Raises Price Target on Procter & Gamble to $195 From $181, Keeps Outperform Rating](https://www.google.com/goto?url=CAESwgEBxCJF1yoKhCGsKOLXZYtUVKMhYzgsYjF5UJMCEU12YdQCm6fsA3qj-0Z9N41LnvkDrK9-SncOXZXs3SyYtRNySb4UrBRpC9VmuSWcEdaYFhSc2GBPenizv1PJE5NpZS-IOpyR_rRLPpJyE8DfDjQAt6UPiQNKFLNVpkO_7p9qL5-cySVQRedS4L6Ewpm8gQNzqDVreHPnkZ8XAv9gswGoboZboqyj2VJAnVBc0_RKo_U53BiDTCKPec05pigztbzTew&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>marketscreener.com, 2 hours ago</sub>  
  Procter & Gamble has an average rating of overweight and mean price target of $178.67, according to analysts polled by FactSet. -December 07, 2026 at 07:17...
- [PG Dec 2026 155.000 call (PG261211C00155000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScAHEIkXX9_8i9In3rbQvkYGx0tiGUxcN-MHIfWsBmIr4G8RDDdeouE-4b5QKBrHRdXngSftGkMNUQGIq3B3O7ahkJd3gxiwPvDbE_fjg1x3SJh4btCNVDCqysOTGkgD_Qo2GSYplOI7tOnvVbnTZbpo&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Find the latest PG Dec 2026 155.000 call (PG261211C00155000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Democrats vs Republicans: House stock trades compared](https://www.google.com/goto?url=CAESdwHEIkXXZpfHws9cCA5-Nez2Xx_RtQTGGUYGS28y0r1FJJZfM7uenL5RYcF0JnaHq5IzGFiURUuEUY_KjHq7PE5UDxaWzsAW1Po4db8Sy5n2jU5xucB5pKdk6XhpNTnM6EmOaax-pzxUMSD8zYfC5Wp7GZWVNP73&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>Quantisnow, 5 hours ago</sub>  
  How many stock trades House Democrats and Republicans report, who trades most, what they buy and sell, and how many reports come in after the 45-day...
- [Pantene and Alix and Ashtin Earle Unveil “Hair Hangover Fix,” a Playful New Campaign for Hair Recovery](https://www.google.com/goto?url=CAES0gEBxCJF19QNMaH3ctQ1egF6Dugk8bMmxY73hZgPL7T-nkRCdKa3-54Kc6OrJHCC4Zbenh5P6RCHBK60oyPk5YSz21wU33-wVQ7P2VG-8QuxV69vesHdYNrBOYFugREU6TNHj62FJHatlxeuYJRdiWBIu8NsgWNvfgqYQ66vzNwvXade3duxp5Qb_sr6aMTASotvLWOjieYThbdixHsQ4ckPnovt9UW8nfEjm8UY9onUqY2-qKgQtRM2wkdzjJEuqFuFqSpHzAAYL1mu9doWMxoWtqs&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>www.marketscreener.com, 22 minutes ago</sub>  
  The sisters star together for the first time in a Pantene campaign, with a simple answer to hair's post-night-out needs: It's Actually Pantene -December 07,...
- [Waste Management, Inc. (WM) Stock Price Today: $244.42](https://www.google.com/goto?url=CAESZwHEIkXXlLAundaLy9xKY7XzvPDy_ioLWU-H2KseADOcqvGI1f72zBiZ6BFh1IMeI11ASRaxg8C7RLmszA_W8ERivDA12f7AZocgs1nM24s5f2lGf9J1wlGayFV0JZR7C-QTA3o3y8I&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>Pluang, 8 hours ago</sub>  
  Buy and sell Waste Management, Inc. stock securely on Pluang with real-time prices, live charts, and detailed market trend information.
- [PG Dec 2026 85.000 call (PG261211C00085000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScAHEIkXX48-GadDebyqlv2miytdJrLBm1bk_OKoZnP_CRR8lAmNqZ6rYOthLixiSRLjUgfMTEB9UOggumEcx0d32TM0P0W_Dbr_n5651dGkj0BhstETLn7sraVDZpysABzDSkXrOVNelDKp7YHGwJWs&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest PG Dec 2026 85.000 call (PG261211C00085000) stock quote, history, news and other vital information to help you with your stock trading and...
- [India's P&G Hygiene and Health CFO Srinivasan to step down; P&G veteran to succeed her](https://www.google.com/goto?url=CAESqAEBxCJF17-0NtHSnofUePDlQEqLC3_TdJRQlxLgwt9-4zY1MYLiRJjMKNSIyyAey099Cy8312nQFZsrX6d-t7Z8ijh2qC9NAZev50jd07WJncO98NbSAKE62ylcgixY-IN6SCpok6vUF6hCoobTkRCQY1LToeg00W7YpjL_Vu7XeA85Z_exO6q4p0hlqUBszSce4c-8UNwdCVlEqf42dCj43FU4p_pKWiA&gsessionid=ZlNRUkv5raMghN_5UILcU0WeTCoLLyFwPONk_GL3787hOg0SLnemPw)  
  <sub>www.marketscreener.com, 9 hours ago</sub>  
  Dec 7 - India's Procter & Gamble Hygiene and Health Care said on Monday that its finance chief, Srividya Srinivasan, is stepping down effective January 31,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 177.40 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 171.53 (+3.4%), 50d 162.22 (+9.4%), 200d 150.98 (+17.5%); 50d above 200d
Momentum: RSI(14) 71.7 | MACD 3.731 vs signal 3.689 (histogram 0.042)
Returns: 1d +0.9% | 5d +2.6% | 1m +6.2% | 3m +21.9%
52-week range: 138.04 - 177.40 (now 100.0% of the way up)
Volatility: ATR(14) 2.79 (1.6% of price) | annualised 20d 14.7%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 411.17B
Valuation: trailing P/E 26.72 | forward P/E 23.85 | P/B 7.57 | PEG 4.35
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
Price target: mean 177.96 (+0.3% vs last close), range 151.00 - 197.00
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

- [Banco Bilbao Vizcaya Argentaria, S.A. (BBVA) latest stock news and headlines](https://www.google.com/goto?url=CAESaAHEIkXXhubXgK3UfX0vdyIzgIAUftYxuTc-BqpvGDifLvts8ehnAkq3Uhw96VRJmPdudgq99CD9iskU9ZQ12kziKanR5tnrh2-AXkVPfjB9rqnr-JzF2_sr9FQv04qRLi59dKJqSjpm&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Get the latest Banco Bilbao Vizcaya Argentaria, S.A. (BBVA) stock news and headlines to help you in your trading and investment decisions.
- [Royal Bank of Canada (RY) Stock Chart](https://www.google.com/goto?url=CAESYAHEIkXXoFJiSSUevS98X6Fd7GF3oVMD4SojmoyQCFY8uGIyXoaEbky40EXZAIZ3rqMAuldeyNLkTIjNZrti0ScPgu0hoA3Gnq1ULrDhkKn7YyjrBO4vr86PIvdbmUtjyw&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Stock Titan, 14 hours ago</sub>  
  RY stock chart with daily price action, support and resistance, gaps, momentum indicators, and StockTitan technical chart context.
- [Weekly Recap: 2027 earnings growth outlook and higher analyst price targets](https://www.google.com/goto?url=CAESxAEBxCJF1wk5IYtji9S8xZSJjJuF-EteQNzZs1MbCYz0laXSpjngYs2sfRTKAdlu-Dq-IfobwPd2g7p-BSZkzBoYZgLy32MBkpI5VQ-OmSGsHSFytV2hL1LL3JXprrliwowQEQwwloOTyctb9NngxuNQQ7JReafRuAvf6jmiUq4jke4GqAQ3CL-BeiOLgwsjSc01nj4mkkLFQs9qCNtZ26KfV8Tsq08WIc9CtdexFSIzFnhoT6lbhWc3bb97IZbpgk2eORN3&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>TradingView, 4 hours ago</sub>  
  Royal Bank of Canada (TSX:RY) expects fiscal 2027 net income growth in the high single digits, return on equity of at least 18% and net interest income...
- [RY Jan 2028 230.000 call (RY280121C00230000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScAHEIkXXwB4TTEbm9pGaS6WPPliVFColUehLQN3ohhU75cVB-EDeKGkV03dBt-Krz6L5mbrvv83W0OzzZxIllG2cZxbL4gtnAWrGR6g7A_lYgjGnx7sNz-UQED0odkzp1e_lZAiVMvyns1RxDPGq_eE&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest RY Jan 2028 230.000 call (RY280121C00230000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Royal Bank of Canada stock outlook: Consolidation expected near key moving averages](https://www.google.com/goto?url=CAESiAEBxCJF1yh6KfzTgY78Wm5Ruw9eotIkM_LmHB49D0TQMkvTJAeSAyjL8WRp_aE3CS-7jRUyoA674CCUaUTaJeCNTCrpxASjA1tS5vuCZTmjs2yinHpwgLvXn2rIYER9JryfotTi9rL9oBo28bat0aTyWOXK4XT-33sB4JePRxe8bSInV5k7aAsp&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Traders Union, 11 minutes ago</sub>  
  Royal Bank of Canada (RY) stock is trading at C$269.23 after a slight retreat today. The price remains positioned above its key short- and medium-term...
- [Royal Bank: 3 Key Takeaways for Long-Term Investors](https://www.google.com/goto?url=CAESlgEBxCJF19O5PcYe1JPEooySQEIjKsaNPYUKyOrFtjkq7pp543gWyLDXmuIyVnsCc0ACYEcTqKZg5Mxomtt5mPAKmG2kBieAYzc7fEQX7Qg_89Bilum8UeP6tiED1HgKrnoVUr2uZYhgHvlOKScN5BT26Ps9zxELvy8NDj3T5Bk7QDDFpnHaZ9rR51h3lLyW-xLRSjnSLNU&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  On its fourth-quarter fiscal 2026 earnings call, held on Dec. 3, Royal Bank (NYSE:RY) said it expects a return on equity (ROE, the profit it earns on each...
- [RBC (TSX:RY) Closes Record Year With Higher Dividend](https://www.google.com/goto?url=CAESmQEBxCJF1-LlbBBYxn0-5lS7CM0Wkr1yRmXYW8BMaYuQLUxAgRthIzvOB_LFktzpAPvGI1W8pfYEjVwznLT-XVOrGFufdv8iFnnCRcu4vn3bkxdxDe8Rj5tgTZ-Mi9w0mBuaa_4aMplg8JeDoQ-zU-AEOMdbsNH_F8531UiWlF0Hpdcrrn95tBW0CoZIJnbj2_Ko48v5qP6YSeA&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Kalkine Media, 17 hours ago</sub>  
  Highlights. Royal Bank of Canada reported higher fourth-quarter and full-year net figures; The bank raised its quarterly dividend by about seven percent...
- [Royal Bank expects fiscal 2027 ROE of at least 18%, while costs outpaced revenue in the fourth quarter.](https://www.google.com/goto?url=CAESiAEBxCJF1yvz2UJ4qDj9XOPosTmYCWtf1okiRY5o6XTg9y85NtOx7H-g6xE9o07uKvMooU6Iayzx9oxCGze-uE6cFq_bLzHW-HHIrxZ3vq22rjkECNAeuV39eb6yV5q_Y3k9F9iRzlwh9KTWKAwvX8SXaJ8lRPrbLJF0nHgnQQeEOeTH9nHme2ox&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>Pluang, 21 hours ago</sub>  
  Royal Bank expects return on equity of at least 18% in fiscal 2027, after ROE reached 17.4% in fiscal 2026; management expects net income to grow in the...
- [RY DCF Analysis: Intrinsic Value $176 vs Price $190](https://www.google.com/goto?url=CAESkgEBxCJF13l5v-TK2UjqTrsUk4sM7F-O4QFX5W0AMoztIF2oDwOsR-CApKc9xFXLxuwTiDs0msy_wKGfEsbwdNeMplifHVlEQB9Ay4c_TwZUZZCAXo8j2-7WLhQIxlzWf4cOO-NCK_2XJENerq8xlRzS00voOAvaXg6vhxKui4OsJSwQSjxP56xSYoxVAZ1ODd7rpQ&gsessionid=9F3iTp3p9JQowVq_v2tgcrPyQmIJsjTsiS6sIn9NZxiLQPyLmC1D9A)  
  <sub>GuruFocus, 2 hours ago</sub>  
  Our discounted cash flow analysis of Royal Bank of Canada (RY) produces a split verdict. The earnings-based model puts intrinsic value nea.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 188.77 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 192.79 (-2.1%), 50d 196.55 (-4.0%), 200d 192.40 (-1.9%); 50d above 200d
Momentum: RSI(14) 41.6 | MACD -3.330 vs signal -3.246 (histogram -0.084)
Returns: 1d -0.4% | 5d +0.5% | 1m -7.4% | 3m -9.7%
52-week range: 157.85 - 217.87 (now 51.5% of the way up)
Volatility: ATR(14) 3.84 (2.0% of price) | annualised 20d 22.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 259.73B
Valuation: trailing P/E 16.50 | forward P/E 13.55 | P/B 2.74 | PEG 1.76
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
Price target: mean 206.63 (+9.5% vs last close), range 185.43 - 223.83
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

- [Atlassian’s CEO Keeps Buying the Stock, But Co-Founder Scott Farquhar Just Sold](https://www.google.com/goto?url=CAEStAEBxCJF1_MoVwsx0P-UGce1HrBTw-RChjGnKvvXKjVCiM-hV10gJDwAsldNRLmwQrP2sBx0xqmlkH4g_9Pw8vy60sYy4Js0hAHnMTvqdeZPfge4z3sLv-gmhW7OZN_VcC7BDiv3uv5x3dzF3S5YHjVi5_rhBFqK0TX4rH3j5CuPP3NmAQdAE0TCuTnNZJJPwqkA2iDuIycCl7hYxSa6LPnmcJVgLO0o3KM7N3eUM_ZbhzmGu2w&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>24/7 Wall St., 3 hours ago</sub>  
  Atlassian (TEAM) CEO Mike Cannon-Brookes bought 13,400 shares for 16 straight trading days, about $31 million total, yet the stock sits below 15 of his...
- [Teva Pharmaceutical Industries (TEVA) Stock Chart](https://www.stocktitan.net/charts/TEVA/)  
  <sub>Stock Titan, 11 hours ago</sub>  
  TEVA stock chart with daily price action, support and resistance, gaps, momentum indicators, and StockTitan technical chart context.
- [Alvotech: Jyelei's Potential With Teva (NASDAQ:ALVO)](https://www.google.com/goto?url=CAESiAEBxCJF12Lg_933aO5oBrd88cwXfNXY53ffU-1wb8k5bY3UvZVlkhWFcUKRZp8RdtHPB_NtvWpqfdRYKm1L1ykl-kZUdNLX00NZmhHeY1vLszP_kBeqEcMl5unqlN1CJ6RASv6as3w7WmWWlTXZcMUtu4GezHAHJfGd-SCkP9hJIgIqLy8w1w85&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  ALVO's Jyelei is an interchangeable biosimilar to Eylea. This asset gives Teva a route into the US market for standard-dose Eylea, even as patients shift to...
- [TEVA Dec 2026 41.500 call (TEVA261211C00041500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXUl5cKKj85ts4Ucv-Ah1Snv3Jwj2vCIntSuJWqGGCKdkwhbA9z8UdRl0ubohUBM848gOpP1I_8uyrd11CTTArC4zd7iZF29p4bhxerMeTa-Pxj3TEvUGZWOsKededYuCunVo3JeU_81Uhz0hr8w&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Find the latest TEVA Dec 2026 41.500 call (TEVA261211C00041500) stock quote, history, news and other vital information to help you with your stock trading...
- [ANI Pharma downgraded by Barclays with a new price target](https://www.google.com/goto?url=CAESmwEBxCJF15xHeXnTGApteAqGjiXD3WvQZXPY79iGLeIND1-TjtF4j3jCow3_ZEN6X4aI23PHcBa0V_rR3DvICMjT2oE1kNWVhixvcB9i-ZtTRst9If2-JIFQpqnrHM3d7mKrYQ59A1zblBaSQ1P2MkIWdXlk3m7TXjpLXHnv7Kwx5AebJLxvneYG8a-Ho-hfpqMTm8H6kVpjEc0FyQ&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>Quantisnow, 2 hours ago</sub>  
  Barclays downgraded ANI Pharma from Overweight to Equal Weight and set a new price target of $80.00 Real-time ANIP news, filings and analyst ratings on...
- [TEVA Dec 2026 43.000 call (TEVA261211C00043000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXh1PHzjLSWCK4gt-B7ICCEw5RD0SmZ4lA8GQG5A29kXPTc2J8SNE7WgXW6XEZPMTq4KX7iv2cm-xQ3CJi8g4AUu278WLZiw7njT_FqQlmwyRiXRA-cxBwg-UWLFHa9cZ5XFxM6B72gkkFksfC3Irg6rmmrQ&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Interactive Chart for TEVA Dec 2026 43.000 call (TEVA261211C00043000), analyze all the data with a huge range of indicators.
- [Alvotech downgraded by Barclays with a new price target](https://www.google.com/goto?url=CAESnQEBxCJF17fwqpJaQkf7tM-hCR2MWA-BtvDa6rM4dg86BkwYHNY5rWsjhsjvqhsah8TpN8dF751e_RyXRvejORtL87lVjH8W-6_zcZMxv7DhrrNbFWOEI_6r66ZbPWYdGCidw9KA0r_NEOR3OtxGv_d4VPMgiF8RpjdzVD5Zycoo9HTezhrWgoxGSWCPTDnFu3fURSFYV_6ya5_g6uR6&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>Quantisnow, 2 hours ago</sub>  
  Barclays downgraded Alvotech from Overweight to Underweight and set a new price target of $4.50 Real-time ALVO news, filings and analyst ratings on...
- [TEVA270617P00042000 interactive stock chart | TEVA Jun 2027 42.000 put stock](https://www.google.com/goto?url=CAEScQHEIkXXrbMB5Xch8n8YrFfLjFaP3L-Ht2y_g1lY8wD08HM0lbtZjHANCFZBrcPZhxezX_TthNXz2q0yxorPhbINgEKKWwgvpoX4J8efsxBXT6Y9zT4TfDOtocUfr_f9d_HsgoOZ7-f3iHLdXFyRbTS6&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Weekly Recap: AUSTEDO sales outlook and FDA approval of biosimilars](https://www.google.com/goto?url=CAESvAEBxCJF1-UIRAdUNY8_fWWXu0fM51StFpTPAMlsGsG6P3DHp2o-0ZHWIkNqlp104HCxb3Yx0JwsxcLHBtQXW_xUpMgprY_hTPT-4DaGWNL9i_OnQDEdkBNybVu1b0PMH3M_AU0wV5UXtwsHCVtyUQ6s_ir1NNDaK0RWJ0xBRaVRdp-q6yQRepUFB7IKqspAe5LR2jBFTXkG7aWZNC2VECkm_bz1bu3AnhFCW0WaiKBbZISIKttTmBt0vINgMA&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>TradingView, 4 hours ago</sub>  
  Teva Pharmaceutical Industries Ltd (NYSE:TEVA) expects AUSTEDO sales to top $2.5 billion in 2026, potentially reaching $2.6 billion, and announced U.S. FDA...
- [Wall Street moves to 23-hour trading. How does this affect your money?](https://www.google.com/goto?url=CAESiwEBxCJF18yxbUwHQfvQTCoTj4DR_qihjAMKPUiMW4N4xnpXcGfN53NdJULPtPfFjMhO0Pv18UVCCg1Yu_94i5_dxHy8mmC7uIWdzptTxjdSgnafM5GDWyp7CaRgIrvFzJVu02vdEVIwB1_rRTWWcf7LToD0OB5y74CnMFD_RCt0Zruy3Dj1l3qHAHbD&gsessionid=MTO7kcT5tRCIcY8G6X2vGm4uZquZrt6_-eUpc894r25kZLAvo91BXQ)  
  <sub>The Jerusalem Post, 5 hours ago</sub>  
  Stock trading in the United States opened on Monday for its first session on a 23-hour-a-day schedule, a move marking the beginning of a new era of...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.79 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 41.06 (-3.1%), 50d 40.75 (-2.4%), 200d 35.53 (+12.0%); 50d above 200d
Momentum: RSI(14) 45.3 | MACD -0.361 vs signal -0.212 (histogram -0.149)
Returns: 1d -1.4% | 5d -0.8% | 1m -4.8% | 3m +8.2%
52-week range: 28.33 - 44.50 (now 70.9% of the way up)
Volatility: ATR(14) 1.37 (3.4% of price) | annualised 20d 40.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.43B
Valuation: trailing P/E 92.53 | forward P/E 12.71 | P/B 5.82 | PEG 0.95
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
Price target: mean 50.47 (+26.9% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 74.6%
Largest holders: Blackrock Inc. (5.4%), Phoenix Financial Ltd. (3.6%), WCM Investment Management, LLC (3.6%), Clal Insurance Enterprises Holdings Ltd (3.6%), Migdal Insurance & Financial Holdings Ltd. (3.4%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 43,476 shares in 3 transaction(s) | sold 29,021 shares in 4
Net: +14,455 shares (+0.3% of insider holdings) | insiders hold 5,204,047 shares
Distinct insiders: 0 buying, 10 selling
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

<details><summary><b>News</b> — score n/a</summary>

- [Zomedica Introduces the Next Generation of Gold Standard Electrohydraulic Shock Wave Therapy with the Launch of the PulseVet PRO(TM) Shock Wave System](https://finance.yahoo.com/healthcare/articles/zomedica-introduces-next-generation-gold-110000612.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Next-generation design provides the trusted shock wave therapeutic performance veterinarians rely upon and delivers improved clinician experience and...
- [Form 8K TOYOTA MOTOR CREDIT CORPORATION For: 7 December By Investing.com](https://in.investing.com/news/stock-market-news/form-8k-toyota-motor-credit-corporation-for-7-december-93CH-5744005)  
  <sub>Investing.com India, 18 minutes ago</sub>  
  Date of Report (Date of earliest event reported):. December 4, 2026. TOYOTA MOTOR CREDIT CORPORATION. (Exact Name of Registrant as Specified in its Charter)...
- [BTS Jimin — Shares ‘Happy’ Feelings After 3 Bangkok Concerts](https://www.google.com/goto?url=CAESdgHEIkXXOq8kDvP_Cqi3RyN7KGVywf8mkeWlqgJT25txTYivBWl3DScu45MEBrWx9FZESUijDgvcQUfYVgxMK6BpihQCX5vj8fLUHl42P9sjZGgmwjkMk032NUxsDe7_KLUdbMn2k0YwnkJ7WV1zsMo0xiDtZ5w&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>The Korea Daily, 9 hours ago</sub>  
  BTS member Jimin expressed his happiness after successfully wrapping up three concert dates in Bangkok as part of the Arirang world tour.
- [Tata Motors Passenger Vehicles Ltd.](https://www.google.com/goto?url=CAESqQEBxCJF11mrNWpP6TV3CeOwP5HDSCtqlMqhYsHaz5ytQDD1jkwhjdu7jfx_8JUn0FzkkK1jKDCw8gICZCEXVUAdxSpfRT_cuFRw2fxL49Fi-GkNp7zgirsULJ88Y0JeBxC8-zdglGm4p4jEXKmwUwn9ECNIcFonszbQutmyhcQqamLDN4SCdKggOsXl0xr__v2G2dSXiKYK6sT2eGwHUhv1_vp5IIgPrNah&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>Moneycontrol.com, 4 hours ago</sub>  
  TMPV Share Price: Find the latest news on TMPV Stock Price. Get all the information on TMPV with historic price charts for NSE / BSE.
- [Sensex Today Rallies 681 Points | Nifty Above 25,900 | Delta Corp Up 10%](https://www.google.com/goto?url=CAESiQIBxCJF19isI-dlxGMheS2fJzfeSX0U0T5Ldp7_G2PJ35xY4wOYVH3Aqth8JdMw058EffUno17YfkC3LwyuFe1YmgHsnNFWrsvPqrB_oW_V10v51ff-OXmG0FWeGMAQ1wBHEu5HEBiq7HWbERkjH5OUJkM0mmR8HkD6dPrOmcIOugnJl6UfXliXETlcRCmJ_8piDIpiC7mJBA5QJbNJKvKZMZbIZj4qsAjZ60E6oHv4JzCd7ByFaO0Na_Rd8t81u73jH53jvmBa1_wqX4zJa4ceky47075RnGP850XXHeU-dmTRBIa3NSYJZDcARs4UzgO4z7WfPmfwvKlZzc7Fuhj_PUCW8_rexXY4&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The BSE Sensex ends 681 points higher, while Nifty ended 222 points higher, up at 25921.
- [Promising Toy Stocks To Consider - December 6th](https://www.google.com/goto?url=CAESpAEBxCJF14_Urs0HPuX8nNru9CSgtplityUx3M9XO-V2O9W61YeQkILfO-T7mJ44i0WOKD4CaSCmpda8xlbAM4Xfec6W0jxOgufgzSsaYLhtwf55wTLtF7UHB6BLzPvtVCtKf7DcRtgbG2woIaI_X7e7YstTQZR9suJj0_lmWwUgfY5QBgW-VzOWtGoSypnf9tN-BUdMBS8taSTsoSwN0cJMsyhHGA&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>MarketBeat, 20 hours ago</sub>  
  Hasbro, Toyota Motor, Mattel, MINISO Group, and JAKKS Pacific are the five Toy stocks to watch today, according to MarketBeat's stock screener tool.
- [Sensex Today Trades Marginally Higher | Nifty Above 25,700 | Nifty IT Index Up 3.57%](https://www.google.com/goto?url=CAESngIBxCJF1xWIdK2qbezaRMaiHRoiJKEnYqTAxfo6CUWj8G1rG7Kw2lHPVZQNprlU5elT_5SdmfYiyxfAgBhZo2U4JE67g8IHj44t0SJkXfBZEP3-Kitk7GVOBQFwC1jeVlI333hg6ARbmDtEUDQnNVZBoHL45gXMpQr4Yd0ojfzE57dllneMCKt2f9o-WW1vCvgSki_VTQ7cdWgrGz6NrOZoNY5E7WgiVgrFOfrMwYPiCpaexW6oTGk94kGykLFEMxeYTdLfLOLT0YlDMhMnUSmYCAWE4zBXPz46edRFzQGOVCgTIHvxST933MFdNl1aHOBcMlvs4IX6PcgFfMGTkFT1TlHJZEwMtggtUp0_bKTkqs23jb_q48CCkvqh_lkg&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>Equitymaster, 10 hours ago</sub>  
  Indian share markets are trading marginally higher with Sensex trading 67 points higher, and Nifty is trading 26 points higher.
- [VIP Industries Plans Major Rights Issue | Inox India Plans Space Equipment Manufacturing | Top Buzzing Stocks Today](https://www.google.com/goto?url=CAEStgIBxCJF1xrQqxhL98e7bvp1285sf6O_vlWDE6J0q_ibkaYEMZECOmTPaTLNO4tRGtkuauVtHel_Y8Vl_gLevg1oaQTtEpsA4aVj-tabFMhnb2EMHczqlgyeAbQ6T0fDv8JjeXJUMV6gWHOtSCbxmJc9x41pMK17JkXRZQiu8Smzy3Ymso1B6Mhff4L1WqM_tqiGw7yvYyFP4D1q9n2lFe-dvf6uHPGL0UYgLu8gKqYBfRmvh3D9fORgwB_NUpygBGgA19Z2vjxUmT7kIBGjo0xiJ8wqiULNxgy6qOt2tueW-kKd22ubzvabbumXIuUwSlKt-LoowzCJxVuvyZhsatx19rYlK7eGt59M4zbN0BZNNMDaclVUBBzIDyzHVtRHjbMkdjyrihuQn4RLJMV-pwenFYm5tHxp&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>Equitymaster, 14 hours ago</sub>  
  Top cues to track in today's stock market session.
- [Full Hoodie Design - Empty Multiplication Chart Printable](https://www.google.com/goto?url=CAESZAHEIkXXDYZUzWQrmSC4PYPgu-LNIlWUemQRgp77x2RPqVR60holAZh2wZC6Q6dmSVxG8KLf9jvXWsVR6nN6bSxMAs4gFth6o1VmkuoWTZoj65TbdiLOq83Up0xLgi0yLZ-ppSc&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>tmnotizie.com, 6 hours ago</sub>  
  Cheap Full Hoodie Design, #9251360, Empty Multiplication Chart Printable, Full Half Full Or Empty Worksheet, Natural Full Rainbow, Full waist Black and...
- [Russell And Bromley Old Stock - Russell Westbrook s big night fuels Kings gritty comeback win NBC Sports Bay Area California](https://www.google.com/goto?url=CAESZAHEIkXXkrfl3ZzfhxQgN-QXUQpbMF1cqlwJuES2o5Btmsj9hG76LViSHgtj-xtYqSi16Ogj6fqtRTec6SsMrHJ_5udwGW3ENIaiI3bmJKYX8-Wy7AptiXK9J6l1JrMZ9PTlrFM&gsessionid=fZsMPHGw_VZ6AujAl9HCDSnArRuuI_WVT8OoLkAh7a2YpPANWwFt7A)  
  <sub>tmnotizie.com, 6 hours ago</sub>  
  Shop Russell And Bromley Old Stock, #9361360, Russell Westbrook s big night fuels Kings gritty comeback win NBC Sports Bay Area California, Russell Crowe...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 217.87 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 213.11 (+2.2%), 50d 200.84 (+8.5%), 200d 195.89 (+11.2%); 50d above 200d
Momentum: RSI(14) 62.7 | MACD 3.704 vs signal 3.931 (histogram -0.227)
Returns: 1d +0.3% | 5d +2.5% | 1m -0.1% | 3m +13.8%
52-week range: 166.50 - 248.29 (now 62.8% of the way up)
Volatility: ATR(14) 3.95 (1.8% of price) | annualised 20d 22.0%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 255.70B
Valuation: trailing P/E 9.93 | forward P/E 13.81 | P/B 17.34 | PEG 19.39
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
Price target: mean 238.08 (+9.3% vs last close), range 230.00 - 253.00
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

- [Oil Fell 21%, Exxon Stock 9%. What’s Priced In?](https://www.google.com/goto?url=CAESogEBxCJF105P7qHsN9URftE0NTfEaIc6b1FeUSNiD2MRKCBudEYoQvBjjxicx1diMqvH_oIUjcozHnw8W72jrXMLz6ELg-OaP-HNxnLSvCUL5CQPlhtkrWdPm3JZZoLWyZJkazaqFi6ljqB3aMGkH3zq0_wwTQiCCBK0qH8jy8Rjdtl5XLluXSTN_LGnqL-lCdwnHS1X7Mq-k_1zeE5WI3pcfYs&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>Trefis, 7 hours ago</sub>  
  Today's big story: Broadcom Stock At $317 Before Its Wednesday Report Oil has fallen 21% from its Oct 19 high. US crude, known as WTI, was $86.72 a barrel...
- [XOM Dec 2026 160.000 put (XOM261211P00160000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/XOM261211P00160000/)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest XOM Dec 2026 160.000 put (XOM261211P00160000) stock quote, history, news and other vital information to help you with your stock trading and...
- [XOM Dec 2026 162.500 put (XOM261211P00162500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXP-n1SLqZLKwFiWS8O6RvxEc8R9f_1uLFpvUF_-n7kiriw2uTcwrREjSETQimp7Ar8TXM0m92yA7QvUtMS8FE2T7akuF5ze_N4_THyfZ_wMPiHp1gXbRYZcdlw3lNLGck5H3x2nlX9vtK0iWg5A&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest XOM Dec 2026 162.500 put (XOM261211P00162500) stock quote, history, news and other vital information to help you with your stock trading and...
- [How Retirees Can Turn $250,000 Into Passive Income With These 4 Dividend Stocks](https://www.google.com/goto?url=CAEStQEBxCJF17o7zEB2q9hQFUKO7QEr_aqW31d1cjk4O5NxKfu7DosKXpFPTgweQ0FsE7P68FjrE7VTxOYVkVNwK5W6W2X9IajhX2AUmj72_PaWwgGoeGr_xBXpV2aSW1Sz00jpzWncQ2gKSR4WdJ_1I1rs2z7ZQBO5_XSDcGTdp1fclIs_Dsf-tC-hxOk0DCNa_X7VgJ9SsAvuR_UamqcUza3o6r8WxaB_odGLWQ_c9l5KjOA3CRFS&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  Retirement changes how money has to work. The paycheck stops while the bills keep arriving on schedule, and selling shares during a downturn to cover them...
- [XOM Dec 2026 162.500 call (XOM261211C00162500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXGlXD0hMLn89TA3wsvOIi0udyAbqun4gxYWEInwE8zrjuEhcuqXbnHF5hd7MBmmqy2VhshNBKL0pUhKHCfg0n3gveqs5hcUh5k0-A9mJWauht8erK8_hbg4enin-s8Wk4KxgVVcVcqoXZQvqFeQ&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Find the latest XOM Dec 2026 162.500 call (XOM261211C00162500) stock quote, history, news and other vital information to help you with your stock trading...
- [ExxonMobil tours Venezuelan oil project with China stake](https://www.google.com/goto?url=CAESrgEBxCJF1-21gewUORkwxzL_EfNy0eYv5_JfJKAIq9krsD_ajsWO39anB-0ZBIw5jeOwFEj6T_ky0VM5H8RR25UyCJAK--GKL_HR9zWDGBQS1sizCLYgrh41fcHQ8YaGpJjaXcgdYtS7AyqfUw0ApJIk2icmnrLZeH4osFuUcTzRceyUcWzzpOXLUU12HIgTc4vS-32hOTzcET-6z3sSlLJJif66Dj7nyK-Cq4kNrPo&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>scanx.trade, 4 hours ago</sub>  
  ExxonMobil toured a Venezuelan heavy oil project following an MOU signing. The inspected site is a key project where China holds a stake.
- [Oil Stocks To Follow Now - December 6th](https://www.google.com/goto?url=CAESnAEBxCJF17WONBxI-FM9vrkKkzZKnPBK9JKScfmht4onYxfe3wy4TBnf9w3FpVwa14_qSrsfhsR1XRkn71T9zGT0QQyLwvOjPvrv5WT5s5ynqRiJqDxU5nOF2WZmiiaO1qgwDb8_DXMIJel9ZnjQas-nOYzdnbG0ylCgOui5qRzg0VBLPtLUauKMEELSZuWtbg7xwZ3pnjTpRBfxldc&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>MarketBeat, 21 hours ago</sub>  
  ExxonMobil, Chevron, Cheniere Energy, Valero Energy, Marathon Petroleum, ConocoPhillips, and Williams Companies are the seven Oil stocks to watch today,...
- [EOG Resources, Inc. (EOG) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXPcVaM4ruWiih6fxdI9oBJguHAHl_ap8SEA02AIDKd_AP52h2iUWMyh9RK6HisuqlAKlclEdtvfIjh8Rpe-nCC6gH5vI3ryLxtEaQxmIho6fXMAdcjPVs5NOHzvkiJQ&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest EOG Resources, Inc. (EOG) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [XOM Dec 2026 210.000 call (XOM261211C00210000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXMgawFn-K-jOB6A3SXxmiBItupZzVfewzpuBEzqu4C7E4Qksv1JfkOXW2X6LevrUh10oy_ZZZ5O0tNVGKXXGkjZI2jTtt5xhmiV4HCXT7HXtsSC2-a0U3bKB7oDJbAfF6UZZTvKmUa6fMbQYfwg&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>Yahoo Finance UK, 19 hours ago</sub>  
  Find the latest XOM Dec 2026 210.000 call (XOM261211C00210000) stock quote, history, news and other vital information to help you with your stock trading...
- [Tesla Futures Margins](https://www.google.com/goto?url=CAEShQEBxCJF10p0127l7kbJhJwLYJnoQTZCnbfSB4kVE_e9xE-_vAkAK7SwgDt9KvkAAdcj0pV6rwjakvh9c5Y3kozmAG_BThQy6QXdk2Cb1FXxahb67MKTgOzngt5A-0-Yc05cgmv6AKExrEbamPU1nh5IRMsGl43K95oPxyrM20nJwtsV5_r5&gsessionid=iYc5oEuKMCv8fsXD267STO8bA51CefQ5Qj5_9I4AhkzZFeZvrtvLlQ)  
  <sub>CME Group, 22 hours ago</sub>  
  Exchange, Asset Class, Product, Product Code, Start Period, End Period, Maintenance, Main. Vol. Scan. CME, CME SECURITY FUTURES, TESLA INC STOCK FUT, STSLA...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.67 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 162.86 (+0.5%), 50d 168.98 (-3.1%), 200d 157.38 (+4.0%); 50d above 200d
Momentum: RSI(14) 47.7 | MACD -2.282 vs signal -2.752 (histogram 0.470)
Returns: 1d +0.8% | 5d +1.3% | 1m -1.0% | 3m +1.9%
52-week range: 114.68 - 187.25 (now 67.5% of the way up)
Volatility: ATR(14) 3.53 (2.2% of price) | annualised 20d 22.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 667.65B
Valuation: trailing P/E 16.84 | forward P/E 13.11 | P/B 2.51 | PEG 1.24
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
Price target: mean 184.77 (+12.9% vs last close), range 162.00 - 213.00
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

### Farm goods basket (DBA) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Price below 50‑day SMA (27.22) and 200‑day SMA (27.45)
- Low volume (0.04x 20‑day average)
- Flat fund flows (0% change over 1 week and 1 month)
- No macro surprise: yields up modestly, inflation 3.7% near target

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.43 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 26.38 (+0.2%), 50d 27.22 (-2.9%), 200d 27.45 (-3.7%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.160 vs signal -0.246 (histogram 0.086)
Returns: 1d -0.2% | 5d -0.1% | 1m +1.1% | 3m -9.3%
52-week range: 25.44 - 29.49 (now 24.6% of the way up)
Volatility: ATR(14) 0.24 (0.9% of price) | annualised 20d 10.9%
Volume: 0.04x the 20-day average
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
Three-year record: +10.8% a year | beta to the market 0.35
Cost and size: expense ratio 0.85% | net assets 1.02B
What it is made of: Other 49.6%, Cash 47.9%, Bonds 2.5%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 40.1%, Invesco Short Term Treasury ETF 5.8%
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
Rolled up from the 2 largest holdings, 45.9% of the fund by weight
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
Shares outstanding: 27.60M | fund size: 729.61M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material news, technicals show no decisive break, macro data unchanged, and fund flows flat; fundamentals slightly bearish but not enough for a directional call.

**Main reasons it gave:**
- No news items found in the past 24h
- Technical indicators show price below SMAs and no decisive break on volume
- Macro data (yields, inflation, unemployment) unchanged, no surprise
- Fund flows flat, indicating no net demand shift

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.68 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 29.95 (-0.9%), 50d 31.76 (-6.5%), 200d 30.01 (-1.1%); 50d above 200d
Momentum: RSI(14) 37.9 | MACD -0.601 vs signal -0.719 (histogram 0.119)
Returns: 1d -0.3% | 5d +1.1% | 1m -5.7% | 3m -8.4%
52-week range: 22.36 - 34.10 (now 62.4% of the way up)
Volatility: ATR(14) 0.44 (1.5% of price) | annualised 20d 16.1%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.25</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.25</summary>

```text
Fund type: Commodities Broad Basket
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +12.8% a year | beta to the market 1.09
Cost and size: expense ratio 0.85% | net assets 1.61B
What it is made of: Cash 48.8%, Other 48.4%, Bonds 2.8%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 37.9%, Invesco Short Term Treasury ETF 6.5%, Brent Crude Future Feb 27 6.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.25</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.25</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.25</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Natural gas: 3,834.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 3 largest holdings, 50.8% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX, TBLL, BRNJ27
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
Shares outstanding: 111.40M | fund size: 3.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technical weakness without decisive break, modest net inflow but recent outflow, fundamentals neutral.

**Main reasons it gave:**
- Fund flows: +6% share count over month (net inflow) but -0.3% over week (slight outflow)
- Technical: price below 20‑day, 50‑day, 200‑day SMAs; RSI 40.3; low volume; no decisive break
- Macro: US Treasury yields up modestly, upward‑sloping curve, no policy surprise; inflation 3.7% not a surprise
- Fund basics: yield 5.4% with mixed credit quality (BBB 33.9%, BB 25.6%, B 19.2%) and moderate performance (+7% annualized over 3 years)

<details><summary><b>News</b> — score +0.00</summary>

- [How Does the iShares J.P. Morgan USD Emerging Markets Bond ETF (NASDAQ:EMB) Provide Access to EM Debt?](https://www.google.com/goto?url=CAESywEBxCJF1xWCcKLWoM4rZ9j7-Ly7VAO1VtFMydT2C35uvWQO7ELtVYxb6cP30-CzWYLWcJH8XCtlct1N69I217aWm2vEXlnR56aN_MN6ygW7iyGhqkdhkpx1YNnPuoa2sOKj6OlLT0h12qbgHCQRzOEDpXbeLslo2-dhl0UM3TRr5X-STMktY-PSApzMp08KBC0xQsd-gZEBEmu1bz63NdAtgDgdBZ9Zoxuv52Xf3bKFXetbK3gbSwSxtoqUI7MSHYkhIPzRg_t6BSgb1w&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  How Does the iShares J.P. Morgan USD Emerging Markets Bond ETF (NASDAQ:EMB) Provide Access to EM Debt?
- [How Can Investors Access Broad Emerging Market Equities Through the iShares MSCI Emerging Markets ETF (NYSE Arca:EEM)?](https://kalkine.com.au/news/mutual-funds-etfs/how-can-investors-access-broad-emerging-market-equities-through-the-ishares-msci-emerging-markets-etf-nyse-arcaeem)  
  <sub>Kalkine, 4 hours ago</sub>  
  How Can Investors Access Broad Emerging Market Equities Through the iShares MSCI Emerging Markets ETF (NYSE Arca:EEM)?
- [How Does the iShares J.P. Morgan EM High Yield Bond ETF (Cboe BZX:EMHY) Access Emerging Market Debt?](https://www.google.com/goto?url=CAESyQEBxCJF1-X5gSqt-_kJAGn80ez60XEcBc9jPPMyBqizWxnJHbdBwHIP9iX1AxAqc7kc9ZAFgsZ5xYqheDDNbRLwVSKSyrmvsldU_nXCtrTeDfm_P3c1iK8DYQbvZUkwVOXbx_vh0HbB2K50vedeCnbAI8VrWKmZSIei8a_vnKNdrLLuQtEK7AatxQ4QhHF9kLjNQ42uSaLWVTSiP7X6EzE5xUJwH8CoXCLVh2YU6x7BTI68DDi5xchCJQ5UdsvhblBYACRt1CagPYI&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does the iShares MSCI Emerging Markets Asia ETF Cover the Asian Growth Story?](https://www.google.com/goto?url=CAESugEBxCJF19xEDCAzSH__ZTQsc6qWmQvVQm4PGIb7RWRplAMqMs6_Wb6sSjyPr0b_VK4EE8R1xh3RebawbO5MaWk3jJElJYEAawhRBImQWfmp6qanAg48DrU6TAObvNsUZV_z4iWfp7SDnKCdgpi8sM0HJF-7Bo8NEMeDNxi3sL1QmiP10icxkuAST662zGjdohla3J_95lNPl1iENl4GDBepZ4EvkIQvUz0YS2DcjwxtDleRq3zC_O6SYdo&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Does the iShares MSCI Emerging Markets ex China ETF (NASDAQ:EMXC) Offer Investors?](https://www.google.com/goto?url=CAESvgEBxCJF154cWmduNSHmHXhj_Gp3O-IYYs8jpl5Nb5zALxqAWlAUjjGLnH9Kwf71Ow3EJ84cgSd88oBVMjqbl1ru8iydkUmgbntEFBiCJ1WP47RxvpzQrXDgtmXBf-BQNYrppV0QKfZWzQYwmF_Nwj6MQPk7Z1HZcf5KumkjGSPIYQz_X6WvZZM26SMMeUM5T_n1nHKOKUt7db_pf6PzuC2720mH1LOl7AGDwjUsT_faxrA__jh3_4YM5al66vfP&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does the iShares MSCI Chile ETF Capture the Chilean Equity Landscape?](https://www.google.com/goto?url=CAESsgEBxCJF1zwMe076gpDk40Dsu4_wgVVIWC1U1qpLRF4pVWdCu_BtJJlfXtLW6zjxv50AMPgbYDv-El81x8DtV3DzMBMTe3-leGbNmhruntiRcNAlrhG-NTXyDm72ozU9MyxEtKr2mzLTskzUF5zEH2yR64R64OcFIzyMpK7NV2bDV8Ekm0DS9Y-K_x0CC2HcJ509MMWXAYItgwkKwbDur-5J0TFjk3xXhkGm47_5a3qPXvDv&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Sets the iShares International Country Rotation Active ETF Apart From Passive Funds?](https://www.google.com/goto?url=CAESwwEBxCJF16Yf6eFsCCrmt5gIuoob9hhlSMXglV56FDnx0jlOn3hv8BoDc-npnXxAcncjvh1I78OYghsmweFNvzT8m1vTrPSsjfWjAXL5D58KoiYRDcgyFhnAA9Eou89djSHPQRJX8EQnB2lM5Ctzyg0DdKjrg1-BlIAhmYxytZLNWkpJTW_w5CVOc8611YT3KLaivEriKihNWKlCYlvCuh6rOPOJZWRvl0S4PFqwsKMs9ojYZzUtFg0SOV61IQTuVyGTYUw&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does the iShares MSCI Indonesia ETF Offer Exposure to Indonesian Equities?](https://www.google.com/goto?url=CAEStwEBxCJF102AjszzoMKEBC4WtiK_gmai31WAoteSJ0--1qUKWzGB_x0M60pHk3vrCQhioi0yEj_E05NPDDIu76U3c1s4L6kYKEy_QD7rKEePEoWsJJwzYsmxjfck6FZ4EsUb7t1sNu6UEZ6K9LY6agDQS4VlZGzq-Z3rsMhTX77VNpdbQvGQlQot0Me4_XR_Dxi4g1noTdU4vIgOXFIfrNlHObrnaJuTGPRABzaJrZ0H0YfUOxyXiGM&gsessionid=lhJey4oBoUZIC2Rl9Fh6kSnu31a7iLdCriavqhGLYKDtNzEDq6FhTA)  
  <sub>Kalkine, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 89.97 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 90.74 (-0.8%), 50d 91.12 (-1.3%), 200d 94.24 (-4.5%); 50d below 200d
Momentum: RSI(14) 40.3 | MACD -0.449 vs signal -0.389 (histogram -0.059)
Returns: 1d -0.1% | 5d -0.9% | 1m -2.2% | 3m -4.7%
52-week range: 89.72 - 97.74 (now 3.1% of the way up)
Volatility: ATR(14) 0.48 (0.5% of price) | annualised 20d 7.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Emerging Markets Bond
Yield: 5.4%
Credit quality: BBB 33.9%, BB 25.6%, B 19.2%, A 17.3% | US government debt 87.9%
Three-year record: +7.0% a year | beta to the market 1.02
Cost and size: expense ratio 0.39% | net assets 13.44B
What it is made of: Bonds 99.3%, Cash 0.7%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.4%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.3% (-42.03M) over 7d | 1 month: +6.0% (761.21M) over 30d
Shares outstanding: 149.81M | fund size: 13.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Price 76.31 below 20‑day (76.65), 50‑day (76.96), and 200‑day (79.01) SMAs
- RSI 37.8 indicating weak momentum
- Fund flows flat: 0.0% change over 1 week and 1 month
- US Treasury yields rose modestly (10‑yr +0.09% week‑on‑week) with no rate surprise

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 76.31 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 76.65 (-0.5%), 50d 76.96 (-0.9%), 200d 79.01 (-3.4%); 50d below 200d
Momentum: RSI(14) 37.8 | MACD -0.242 vs signal -0.237 (histogram -0.005)
Returns: 1d -0.1% | 5d -0.4% | 1m -1.3% | 3m -3.6%
52-week range: 76.24 - 81.18 (now 1.4% of the way up)
Volatility: ATR(14) 0.27 (0.4% of price) | annualised 20d 3.8%
Volume: 0.04x the 20-day average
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
Three-year record: +6.4% a year | beta to the market 0.58
Cost and size: expense ratio 0.49% | net assets 17.38B
What it is made of: Bonds 99.0%, Cash 0.8%, Other 0.2%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.7%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 195.60M | fund size: 14.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals mixed, positioning shows modest bullish shift but still net short, analyst coverage thin despite all‑buy rating, fundamentals moderate.

**Main reasons it gave:**
- Yield curve remains upward sloping (+0.78 spread) – no rate surprise
- CFTC net short reduced by 5.1% week over week – modest bullish shift
- Analyst coverage thin (2.1% of fund) despite all‑buy rating
- Price above 20‑day SMA (+0.7%) but below 50‑day SMA – mixed trend
- Technical momentum mixed: MACD above signal but low volume

<details><summary><b>News</b> — score +0.00</summary>

- [AI Is Still a Mess, but Rotation Is Picking Up the Slack](https://pro.thestreet.com/market-commentary/ai-is-still-a-mess-but-rotation-is-picking-up-the-slack)  
  <sub>RealMoney Pro, 3 hours ago</sub>  
  AI is still undergoing extreme volatility and uncertainty as investors try to sort out the situation at Nvidia (NVDA) and what it means for the rest of the...
- [Market Outlook: S&P 500 To Rise About 10% In 2027](https://seekingalpha.com/article/4975364-the-s-and-p-500-outlook-for-fiscal-year-2027)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The bull case for the S&P 500 in fiscal 2027 rests on the presidential cycle, though an aging bull market points to a potential recession.
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXHaLY7jqOs9ZdbZ0GIdO-WixujKURujvttKBZv5wcyuH7-qg8TTkdVEHOPWdaPZerHJjKEh01e0OzV-MAjC2PJzhOLKmj-3_BldzGQ8xUVEVBnYgrFRSL&gsessionid=jdXX4SIoI7-qLRPJ3jhaswXyTMphQkF7_LX3o6V0Dc83kc4S20Yk9g)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXI9x-Px_1YV9ZdtDpca6grwsUj4X_d4_hV7vGL1CemT0rpI1ZYDuwENEQJrqNiT9ShTADiw4NmNBZPAVG9aDotYNEiuhVJhyh7MGMGlhf1_r52IEKpZxRNyz0WsN5&gsessionid=jdXX4SIoI7-qLRPJ3jhaswXyTMphQkF7_LX3o6V0Dc83kc4S20Yk9g)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [2026 In Review - Mr. Market 'I'll Stay With You'](https://www.google.com/goto?url=CAESqgEBxCJF15Ju9pxe32YigC_FyvTYViAAqhRv4cgDqVI0FdCdW7iFhsdU_1ylEoKLy5olVvQYdiXyyXMTIk8uyu4coowvu1g0qE5RE3oTgr2Y2eZWBc6VGTs5GfbNJuSzKHkgC6Kt7VpzVT3x9h5WkP5TVFoe1dIrrekruSMnfYQOBnzK_N2OVIBVmWJdv_pVcy1OCc-mLRzn5fvVI-Rf5GxGUsR8oqWAtG9k6g&gsessionid=jdXX4SIoI7-qLRPJ3jhaswXyTMphQkF7_LX3o6V0Dc83kc4S20Yk9g)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The bull case for US equities: resilience through corrections and a tech bear market, with inflation and oil risks supporting energy exposure into 2027.
- [12/07/2026 Trading Recap and Outlook](https://www.google.com/goto?url=CAESUgHEIkXXAw13qHs5ldTjcYkuU7fwj4P3yygvYy2I5poQg6c1P797YPk99EKkby6wnSUVPTnDKoVzHSbCBA6EBXxn6-Iju_fenaGVis1a7xCk_pI&gsessionid=jdXX4SIoI7-qLRPJ3jhaswXyTMphQkF7_LX3o6V0Dc83kc4S20Yk9g)  
  <sub>Howl.Link, 2 hours ago</sub>  
  Commodities were still our main trading focus last week. When GC first touched 3,800, we took profits to lock in our gains and stay clear of the volatility...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 275.15 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 273.22 (+0.7%), 50d 275.95 (-0.3%), 200d 280.01 (-1.7%); 50d below 200d
Momentum: RSI(14) 51.1 | MACD -0.538 vs signal -1.595 (histogram 1.057)
Returns: 1d -0.2% | 5d +0.6% | 1m +1.5% | 3m -6.6%
52-week range: 239.61 - 305.09 (now 54.3% of the way up)
Volatility: ATR(14) 4.82 (1.8% of price) | annualised 20d 25.8%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Small Blend
What it holds: P/E 14.35 | P/B 1.96 | P/S 1.19 | 3y earnings growth n/a
Yield: 1.0%
Three-year record: +15.1% a year | beta to the market 1.28
Cost and size: expense ratio 0.19% | net assets 76.07B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Glaukos Corp 0.5%, JFrog Ltd Ordinary Shares 0.4%, BrightSpring Health Services Inc 0.4%, Bright Horizon Energy Corp 0.4%, Kymera Therapeutics Inc Ordinary Shares 0.4%
Sector mix: Healthcare 21.9%, Financial services 18.1%, Technology 13.6%, Industrials 12.8%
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

<details><summary><b>What analysts and big funds say</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.25</summary>

```text
Rolled up from the 5 largest holdings, 2.1% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.37 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +6.6% above the current prices
Holdings read: GKOS, FROG, BTSG, HZN, KYMR
Recent rating changes among them:
  - GKOS: 2026-10-29 HC Wainwright & Co.: main, Buy -> Buy
  - FROG: 2026-11-12 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - BTSG: 2026-11-03 Guggenheim: main, Buy -> Buy
  - HZN: 2026-09-21 B of A Securities: main, Buy -> Buy
  - KYMR: 2026-11-02 Barclays: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 6.9% of open interest (452,051 contracts)
Change on the week: -5.1% of open interest
Crowding: 88% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 281.05M | fund size: 77.33B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, flat fund flows, modestly strong fundamentals, and technicals showing a downtrend without decisive break.

**Main reasons it gave:**
- US Treasury yields rose modestly (+0.08 to +0.09% weekly) with normal upward curve
- LQD price below 20‑day, 50‑day, and 200‑day SMAs, indicating a downtrend but no decisive break
- Fund flows flat (0% net change) over the past month
- Fund basics show high credit quality (A 46.4%, BBB 40.8%) and low expense ratio (0.14%)
- No macro surprise: inflation 3.7% and unemployment 4.0% in line with expectations

<details><summary><b>News</b> — score +0.00</summary>

- [When Stocks Fell Nearly 20% in 2022, JEPI's Monthly Check Rose More Than 50%. XYLD's and LQD's Rose Less](https://www.google.com/goto?url=CAESzgEBxCJF1-xxn9v_D5qTlkSIoFB5oZudOunWQPh-YnnbQ5ynVuapds0hTglAgEoRLjeZa9gUCCdrl1fQ53BtHfggldGx1me0mmWote0y3Frwrx3UsHc-z3viS7Vkr0CQQCt_aDnPZQHeVWIUjXVNm1TaL2d44kbGhq_-X6p_4W4uJhQ9_Do9wf4x6AiyMO3nLmuujbnhlAi0-ME1DSsfwmhBimrFckSEVv3QzJhtdqCFP_hw-a7qi6REGdvPtWCVy5j8dRtM4-mCmclGE1Yzng&gsessionid=x6eOiEPtzaB2x_ZfPTbbr0ey5xVGbeocE8mhWNHJDY_wyKsYOJPFqA)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  Three monthly-income funds kept the checks coming through a brutal market, but each one hid a different trade-off. Before you count on that deposit in...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 103.16 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 103.45 (-0.3%), 50d 103.30 (-0.1%), 200d 106.78 (-3.4%); 50d below 200d
Momentum: RSI(14) 45.5 | MACD -0.131 vs signal -0.075 (histogram -0.056)
Returns: 1d -0.1% | 5d -0.8% | 1m -1.4% | 3m -2.2%
52-week range: 101.83 - 111.72 (now 13.4% of the way up)
Volatility: ATR(14) 0.51 (0.5% of price) | annualised 20d 6.8%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 293.50M | fund size: 30.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Treasury yields rose 0.08-0.09% across curve, no policy surprise
- Price above 20d, 50d, 200d SMAs; RSI 56, MACD positive; volume 0.09x 20d avg, no decisive breakout
- Analyst coverage 1.5% of fund weight, 55% buy, price target +6% above price
- CFTC: net short 11.9% of OI, down 1.2% week-over-week, crowding 97th percentile

<details><summary><b>News</b> — score +0.00</summary>

- [Smart Beta Is Not Dead: Fundamental Index ETFs Roar Back in 2026](https://etfdb.com/smart-beta-content-hub/fundamental-index-etfs-roar-back-2026/)  
  <sub>ETF Database, 31 minutes ago</sub>  
  Regardless of the years of chatter declaring that factor investing is obsolete, smart beta is very much alive.
- [Should You Invest in the Invesco S&P 500 Equal Weight Technology ETF (RSPT)?](https://www.google.com/goto?url=CAESlgEBxCJF1xDjhLokuIn5xDgl7cHhkh8I3WX2baH2JhugJIQ_LYp69FhCQRxlGhtyOIZbKpySi93XDGgFh6nXXTHghG_OKnRERGK7NOu_bALm3DVR_zwD7EFxACHm_oqQG-x84c8DsD7bbArCkF2Huah29wBeQyXuxIMesEoIm0W_S6VQhU-FByAIgkalJW2y0BVo2zpxgrw&gsessionid=IIV59lh7ueDNLYamK5rZTHoNCblMxJMxhqWCCZFQm_L_BOLbhMpY8A)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Launched on November 1, 2006, the Invesco S&P 500 Equal Weight Technology ETF (RSPT) is a passively managed exchange traded fund designed to provide a broad...
- [Best online brokerage & trading platform in Singapore [December 2026]](https://www.google.com/goto?url=CAESdQHEIkXXRXFjFQebTFZuvzaHDNS-oTs16yRRsb3mFsu2-ZPALggCTjofMghcBWVbG8-P_I6KaxUxO1g5OYQWtE0y-MKXsfbPjAicOeWR6fFydm-9a6JLs77lt0bgZ9vqpYjfXLAbGQRYb8J_Rl79SfTqR2gr9w&gsessionid=IIV59lh7ueDNLYamK5rZTHoNCblMxJMxhqWCCZFQm_L_BOLbhMpY8A)  
  <sub>Beansprout, 4 hours ago</sub>  
  Compare the best online brokerages and trading platform in Singapore for stocks and ETFs. Explore fees, market access, CDP options, CPF/SRS support and...
- [The Best 3 ETFs to Buy for 2027 That Don't Lean on AI Stocks](https://www.google.com/goto?url=CAESgwEBxCJF113DBnLHReJCGZkBgwM5ZRIThqHG49UfaXLULhFjOQprMFt1r4mtwCgE1c1_cOAT1GUgH1AT1_sbP50mMqjiTvMtvsJQOd32C_84vLksYhq1i83-zHnje_6ivZTrjNQ54Hf-76zLMAvAjO6k38UQVXdspVEurdANWtzNs26LCw&gsessionid=IIV59lh7ueDNLYamK5rZTHoNCblMxJMxhqWCCZFQm_L_BOLbhMpY8A)  
  <sub>Nasdaq, 13 hours ago</sub>  
  As of Dec. 3, the Vanguard S&P 500 ETF (NYSEMKT:VOO) had returned around 9% in 2026, including dividends. Three other exchange-traded funds (ETFs) did far...
- [Should Invesco S&P 100 Equal Weight ETF (EQWL) Be on Your Investing Radar?](https://www.google.com/goto?url=CAESlgEBxCJF13OPpE1WjJdVMrhTO_Mb8Q_X8DuYJwKojyamvkGkEJdQWh1Y2qMBvfEfY-vLJNS9zwFv74o2p79x-fZtKt58aisYy-2GtND7M0nztmPHVtsMIfPdQ0_PL8IA9o5C8xKlxUBSgDLykz3YWRmcSaCNBqGycjzeVGIySE5YJoA0nRkZm_SLYlkUoX45ClgD6Kt4uoI&gsessionid=IIV59lh7ueDNLYamK5rZTHoNCblMxJMxhqWCCZFQm_L_BOLbhMpY8A)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  If you're interested in broad exposure to the Large Cap Blend segment of the US equity market, look no further than the Invesco S&P 100 Equal Weight ETF...
- [Chip stocks fall 6% before Nvidia says its 10-Q will be late, while the average stock holds flat](https://www.google.com/goto?url=CAESrAEBxCJF17tZn_GUnid_DEuRZyLmHREhaPwaZmFCpFv_RTXSuj83SBHfXpVvteIDP0wu4BS7ewaaVQ3R_O4fs4dZMRvhcr5fX64Ju1Dji84eh1NSFeMIxUjbG8nhcmwnnSfl27m_qcY9P5pl-aiC3K8Rt8wtMM1sy90B1WDCphU67nbeg-ejpKslnmOMC0OS59-iEhwE-0eFgDkM2oR2jLMY_Y3xJDhX7HxqeO14&gsessionid=IIV59lh7ueDNLYamK5rZTHoNCblMxJMxhqWCCZFQm_L_BOLbhMpY8A)  
  <sub>Quantisnow, 17 minutes ago</sub>  
  On Dec. 4, 2026, the VanEck Semiconductor ETF fell 6.10% and the Nasdaq 100 fund QQQ fell 2.61%, while the equal-weight S&P 500 fund RSP slipped only 0.05%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 219.83 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 217.60 (+1.0%), 50d 215.83 (+1.9%), 200d 209.97 (+4.7%); 50d above 200d
Momentum: RSI(14) 56.0 | MACD 0.694 vs signal 0.247 (histogram 0.446)
Returns: 1d +0.0% | 5d +1.0% | 1m +1.4% | 3m +1.4%
52-week range: 188.07 - 223.33 (now 90.1% of the way up)
Volatility: ATR(14) 2.90 (1.3% of price) | annualised 20d 18.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Large Blend
What it holds: P/E 20.31 | P/B 3.04 | P/S 1.88 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +15.3% a year | beta to the market 0.75
Cost and size: expense ratio 0.20% | net assets 103.81B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Moderna Inc 0.4%, PTC Inc 0.3%, IDEXX Laboratories Inc 0.3%, Accenture PLC Class A 0.3%, AppLovin Corp Ordinary Shares - Class A 0.3%
Sector mix: Technology 16.1%, Industrials 15.3%, Financial services 14.0%, Healthcare 13.1%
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
Rolled up from the 5 largest holdings, 1.5% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 55.1% | hold 44.9% | sell 0.0% (mean 2.45 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -6.1% above the current prices
Holdings read: MRNA, PTC, IDXX, ACN, APP
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - IDXX: 2026-11-03 Morgan Stanley: main, Overweight -> Overweight
  - ACN: 2026-10-26 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - APP: 2026-11-06 Wells Fargo: main, Equal-Weight -> Equal-Weight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 11.9% of open interest (2,093,279 contracts)
Change on the week: -1.2% of open interest
Crowding: 97% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 155.55M | fund size: 34.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; modest bullish tilt from reduced net short and solid fundamentals, but no clear macro or technical catalyst.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.08 to +0.09) this week
- Large speculators net short 29.3% of open interest, down 1.9% week-over-week
- Price below 20‑day, 50‑day, and 200‑day SMAs; RSI 44.1 indicating slight downtrend
- Fund flows flat; share count unchanged over the past month

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXSVfell5bncF-jwOXI53dPMNheKdAHt0i59AthY_zop9ZLLpZIHJJZlkVoDfbBfjcsJpq9tWwV08pQbxElIW1SHrjT0E0ZWwcRq4i1gDjCl-_DNJIzNZ7G4uDpS53&gsessionid=_Rm_JmPPUSFo1yrVtnf353xCRvehOfFJWaXOQT-XzdTQSu2bze2gVg)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 81.24 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 81.36 (-0.2%), 50d 81.34 (-0.1%), 200d 81.93 (-0.8%); 50d below 200d
Momentum: RSI(14) 44.1 | MACD -0.046 vs signal -0.012 (histogram -0.034)
Returns: 1d -0.0% | 5d -0.4% | 1m -0.5% | 3m -0.5%
52-week range: 81.05 - 83.18 (now 8.7% of the way up)
Volatility: ATR(14) 0.13 (0.2% of price) | annualised 20d 2.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Short Government
Yield: 3.6%
Credit quality: AA 100.0% | US government debt 99.4%
Three-year record: +3.7% a year | beta to the market 0.27
Cost and size: expense ratio 0.15% | net assets 27.04B
What it is made of: Bonds 99.4%, Cash 0.6%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 29.3% of open interest (4,014,936 contracts)
Change on the week: -1.9% of open interest
Crowding: 85% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 209.30M | fund size: 17.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, modest bearish positioning, stable fundamentals, and no decisive technical break.

**Main reasons it gave:**
- Large speculators net short 39.5% of open interest in 10‑year TIPS (moderate bearish positioning)
- Fund fundamentals: AA credit quality, 4.3% yield, 99.3% government bonds – stable and high‑quality composition
- Technicals: price below 20‑day, 50‑day and 200‑day SMAs, RSI 36.7, MACD negative – no decisive breakout
- Macro: Treasury yields rose across the curve (+0.08 to +0.09% weekly) and VIX elevated, but no surprise data or policy shift

<details><summary><b>News</b> — score +0.00</summary>

- [Milwaukee vs Utah: Assists](https://www.coinbase.com/predictions/event/KXNBAASTPROT-26DEC06MILUTA)  
  <sub>Coinbase, 16 hours ago</sub>  
  If Tyler Herro records 6+ assists in the Milwaukee vs Utah Pro Basketball game originally scheduled for Dec 6, 2026, then the market resolves to Yes.
- [Bitcoin Trades Below $47,000 After Breaking Cathie Wood’s Bottom Call as Analysts Warn of a $20,000 Low](https://www.tipranks.com/news/bitcoin-trades-below-47000-after-breaking-cathie-woods-bottom-call-as-analysts-warn-of-a-20000-low)  
  <sub>TipRanks, 10 minutes ago</sub>  
  Bitcoin (BTC-USD) edged up 0.58% to near $46662 on Monday yet stayed below its average holder cost basis after breaking ARK Invest CEO Cathie Wood's bottom...
- [SpaceX Stock (SPCX) Rises Even as Amazon, Nvidia Help Blue Origin Reach $140B+ Valuation](https://www.google.com/goto?url=CAESrQEBxCJF11JXlW7ACMNzAiaR5jqYDnApwZKcK22cokvNH4HKCxd9cyE454j-gWgR9MrPuAJlZHE4IhR86bNIxFz5uVUnAlC1RHth8T4M5pZVMCudBgMCGY77oMlfHECFcDBQIcNoAbG1x85gXc7IVLamCViJF90vidtll4Gs0eAKBdD4BDZqfssBX6rLUmCSHarJR-SXQQoAthlpfwksK6BJ6PK9Bri6B1dRoY5uaw&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 3 hours ago</sub>  
  Shares of U.S. rocket giant SpaceX ($SPCX) gained early Monday. This came even after its rival Blue Origin said in a statement that it has raised more than...
- [Nvidia (NVDA) Is a Strong Business, but Its Stock Isn’t for the Fainthearted](https://www.google.com/goto?url=CAESqgEBxCJF18ieX7hH4PiXU2_0EyZmrv-iCT682_EtTSAl6nWxJr5HFO_Fypp_jdsUq0IUViqqSlWmPQY3F1k95ahC7r2y2thDPDVUbUi64yGYnJ1bCsOrkVarcA8YhFF1mv2BsoEvHsUtUVGjPV2j9iJiKTP9QJ0S6kc-i3NAwHyztOGn0LAOmCQW8D3Kz5MQyRJuyMmaq9bqA7CJW30Hp-fu8JJb7fwg-nQHIQ&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 1 hour ago</sub>  
  Nvidia ($NVDA) is a strong business, but its stock isn't for the fainthearted investor. The world's leading artificial intelligence (AI) chip designer...
- [Jeff Bezos’ Blue Origin Rockets to $140B Valuation After First External Funding Round](https://www.google.com/goto?url=CAESrQEBxCJF1_LcODc0ruM2ux8MeGFLuGVXpWbTofMXkL8JVijlnP2AJJ0TBNr874py3m_QqfE5ZSJwZPKUU6_ascqsKjzK4ECB08EPV7oTC2piyAebkscnHJ6FcMiiH4kUmc7zB-wgDdrtZP_EPDtz1f2IkWzEIdN9YCYeCfhiiQCrIv4bpoYIa0Ht4x9aVnSRiI-rZ5bfKVDBEkOaJbrI0wlffqR-x6ogv71-4iywPw&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 1 hour ago</sub>  
  Jeff Bezos-founded aerospace company Blue Origin is now worth over $140 billion after a new, oversubscribed funding round. Nvidia and OpenAI Invest Blue...
- [Tesla Tumbles 9.5%; Merger Collapse Leaves TSLA Facing $26 Unwind and SPCX Facing Lockup Wall](https://www.google.com/goto?url=CAEStAEBxCJF18rHXcqY2pRL1-tCYKjHEHnkS6Wi3dN1DSTpmWu-7ONx0BN7gamxKVnfM07HsRtXBmSKG-WNrQ1iSFJSomyX_aRerBot6BTsfTSRao4s014uXJqaszxe8EJo3zEeMWCGsrQ7WWXL8VfHiguESO_b567JcQaxfjVDFE4YTFlu6SLESWCjT-T4n0fWigbUIPMTgz8Zym0lavZbeft28w8lEcFC9ljD1uVSkHR-OnTlkxE&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 1 hour ago</sub>  
  Tesla ($TSLA) tumbled 9.5% to $371.79 in Monday premarket trading while SpaceX ($SPCX) rose 2.3% to $135.09 after both Elon Musk-led companies ended merger...
- [Nasdaq Futures Slump as Tesla Falls After Calling Off SpaceX Merger Talks; Nvidia Stock Continues to Decline](https://www.google.com/goto?url=CAESxgEBxCJF11A0xJXekdrKdhIfalLNPdCvSfW_k_lLAFHNEENWK8Nil_BIBDhckDHpYNSkzm0EMvLi0gnEBygUz_GuRHayGEZaxBTSBLFNDwHEqsaDdd65QQ-IrOh5oZR8SMkUAXPagLQ_MM6X0QZMknuON7J91-VwA0JlChCuN351vDrAQRj3tNpIPazqsthHQvpjq6c_NLsFB3LZcpnKFXoTTdYW6rBV8J0XQlhrgWOcBdrce_R2lAGnC0PvY6pirtXyipT6NY4&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 1 hour ago</sub>  
  Nasdaq futures fell Monday morning after Elon Musk-led electric vehicle (EV) maker Tesla ($TSLA) announced that it had terminated merger talks with SpaceX...
- [Micron Stock Falls as 5-Star Analyst Sees Solid Earnings Despite Memory Market Concerns](https://www.google.com/goto?url=CAESsQEBxCJF19ABlqd5mgZ0yFJkiqZrInwVJZA-UaYTJyDPIo_SaQmbk645Ps76TP28_mJWzzpvdwdhXlVDcLlkZ0HyRDE_1w4mwB67ILSXhU_V980oyH4zcByXtKOgl1QDkuRn75C3wE9r_zGBuYQw4izz5yLCgNzV7mEn8e8Q7VqjcDzOT0bWJvHgNbWNrqHjDj43gDo52FZQit2GrfdQsUtdlBR5StSAKOBA34Ab-jdf6l8&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 2 hours ago</sub>  
  TD Cowen analyst Krish Sankar expects Micron Technology ($MU) to report solid earnings, despite growing concerns about a slowdown in the memory market.
- [Dan Ives Urges Nvidia to File 10-Q Soon as Reporting Delay Weighs on Stock](https://www.google.com/goto?url=CAESpAEBxCJF1z-lXKoDiE6PDfdl57kzw2rDef0tquZF3batGfbZsDu0lITRtVexSQZ6XIQFcq-9VB0ydi5A3scRZIm6Ru1UyvhxBRQSa0PriS3aQ21kLEiWDEqdpbhwpXCogbSSR-cuA-jF7oz7QnrbJn1JR7cgJ2fu9Ohj-8Rn294RLmhn3Y2TtQ9ox_z-PFFkLeQe0WM5oivaw9zdqA4AgThm63zNCg&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 2 hours ago</sub>  
  Yorkville Ives analyst Daniel Ives has urged Nvidia ($NVDA) to file its delayed quarterly report soon, warning that further delays could add to investor...
- [Quantum Stocks Rally as OpenAI and Anthropic Race to Adopt Quantum-Safe Encryption by 2027](https://www.google.com/goto?url=CAEStAEBxCJF16wPibRjUWeE03pDt25wA3y-ffNHrSzmzQpCRLK-ucLn2kkwR4_NvHEwo35FHmZNT6L69zEavUsLvlcw_2SmCQOZ9bvV4cpxZTfLXMJ6VUsGYrnZGVG1--A3yNKenOLLSy8h0WvLyfJ5yf5eLnPTluaRFACSGmddCM1lH2rXRA-PbXvpr3WaK1u50GCdWCD5lMDEeLqFluBCLEjxCYcciUKVHFOPoCsE1ULPxZK05GQ&gsessionid=hQJpEoU9hyveIdoezobaSlTi0jH2roL9JBBGQVMeYl2EXqaBwNLotw)  
  <sub>TipRanks, 2 hours ago</sub>  
  Quantum computing stocks are bouncing back in pre-market trading on Monday after OpenAI and Anthropic ($ANT) announced plans to speed up their transition to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 104.14 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 104.99 (-0.8%), 50d 105.17 (-1.0%), 200d 108.19 (-3.7%); 50d below 200d
Momentum: RSI(14) 36.7 | MACD -0.344 vs signal -0.200 (histogram -0.144)
Returns: 1d -0.1% | 5d -1.4% | 1m -2.0% | 3m -2.7%
52-week range: 103.90 - 111.88 (now 3.0% of the way up)
Volatility: ATR(14) 0.40 (0.4% of price) | annualised 20d 6.4%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Inflation-Protected Bond
Yield: 4.3%
Credit quality: AA 100.0% | US government debt 99.3%
Three-year record: +3.2% a year | beta to the market 0.78
Cost and size: expense ratio 0.18% | net assets 14.30B
What it is made of: Bonds 99.3%, Cash 0.7%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 39.5% of open interest (6,256,437 contracts)
Change on the week: -0.5% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 177.70M | fund size: 18.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals show weak momentum but no decisive break, positioning unchanged, fundamentals mixed.

**Main reasons it gave:**
- 10-year Treasury yield up 0.09% on the week to 5.01%
- RSI 47.5 and MACD negative indicating weak momentum
- Large speculators net short 35.5% of OI, down 2.3% week over week
- Fund basics: yield 4.8%, credit quality AA, three-year return -0.4% per year

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  iShares 20+ Year Treasury Bond ETF (TLT) · -0.94% · -0.74% · -5.84% · -8.37% · -9.60% · -47.84% · -1.52%.
- [Dow, S&P 500 Futures, Nasdaq Futures Slip As Fed Rate Decision, 23-Hour Trading Launch, Nvidia Fallout Set Week’s Agenda: MSTR, GLXY, INOQ, USO In Focus](https://www.tradingview.com/news/stocktwits:7300417a9094b:0-dow-s-p-500-futures-nasdaq-futures-slip-as-fed-rate-decision-23-hour-trading-launch-nvidia-fallout-set-week-s-agenda-mstr-glxy-inoq-uso-in-focus/)  
  <sub>TradingView, 11 hours ago</sub>  
  U.S. stock futures were trading lower late Sunday as five major U.S. exchanges began a 23-hour, five-day trading schedule at 9 p.m. ET.
- [Trump Says US Economy Needs ‘A Giant Rate Cut’ – But Markets See Another Fed Hike Coming This Week](https://www.google.com/goto?url=CAES1wEBxCJF15bQmol3JTkZdBEfXmcN5XcLfSsB8TfQVM16knJBAAseygF3RNa-ovNaXsCu9Gai3Rv1pTX-Z58ohJ6Y-5KzCK3yWZVAtSudu-aYtvpyZ2y9w3NVByEjSi2VgYf0pLlFDCWwpq6wytzZ4QPABJr0ck9JkaWV6BSaSi6Y0tj3ua__xFmm5olBmq57hAR_AJUsHESCJsU-6J3ESNCvtkwLjGbOCMDSW6GHvOFVHBLECManG0F-fdvHvumJOD46x6mxgWZM2DTmVQ0v0KqJJYu_8-R4Ow&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>TradingView, 13 hours ago</sub>  
  U.S. President Donald Trump said on Sunday that the benchmark interest rates in the country are “far too high” and urged the Federal Reserve to “act quickly...
- [AI Is Still a Mess, but Rotation Is Picking Up the Slack](https://www.google.com/goto?url=CAESngEBxCJF17RPbNxsnvwi_UU8jEn0lY5ATFHvauwWm_pgMpa8jUIVHe6fNIz7t0aQprKOYIibHIHQQCYnN5y0RedRVBK5rurEfGFxt7YbL4CEoXj-Hq9LbSjKkcfsk-bc07B_sJCjG0DxoFscajgxgLeRIcVZj5on6TQocE9fI_via84iz8KImY2oPpwC7T8-Q2vnxLAIheO4C_lVesvzJQ&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>RealMoney Pro, 3 hours ago</sub>  
  AI is still undergoing extreme volatility and uncertainty as investors try to sort out the situation at Nvidia (NVDA) and what it means for the rest of the...
- [Apollo’s Slok Says Inflation Has Peaked and a Fed Rate Hike Would Be a “Big Mistake”](https://www.google.com/goto?url=CAESuAEBxCJF11qrfVEnicrdwSlf1v52LewqLEi-u26Qw_HdhLiIkqDXHQ66u6i7gyDoYbQc5cRCcoWUb4jGL96TYsSYjUOuwpIkxTLaY16syGSC087wNYJxGq1s5kh1TAlm1IeICPGbFTiYtsDLE6JfOy9OKWgtLAR0zn9HGw9knOV4yBTofPcMx611j9Mo2xuL7B9zI1sh9OdAeJuERPnE6SkmwVymqvseiHgdkKhqrNOP2cFyB-ni681N&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  The Federal Reserve announces its decision Wednesday, December 9, at 2 p.m. ET, and futures traders expect a hike. At 9:06 a.m. ET Friday, CME FedWatch put...
- [Goldman Sachs: A Dovish Fed Pivot, Not an AI Revival, Is the Cheapest Route to 2027 Stock Gains](https://www.google.com/goto?url=CAESfgHEIkXXfhLt2IXzmY9ca0yX12Z1LowVe01_lVsKETd34jjIOF75mWh_k30c82yiz0OWLukd4AK7tnW-3OHZ8i8WhWSeImbTjRpIzUmS5j4VOiZuyOGJkOKWYUl1KYPODz05JfFgfsfXYf1odELO0L3B4oX3pZzRz5IwRR708g&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>BigGo Finance, 2 hours ago</sub>  
  Goldman Sachs strategist Andrea Ferrario argues that a dovish Federal Reserve pivot is the most accessible catalyst for additional equity gains in…
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXbzu4mFFKYri_lgir-kqID3n2_RROv-i573t-4HaIANnKhTnpxRx6Yxd3n1F0plsxKLRhvo37LtULVCAcGVd9R108B866q2DuAbNaXkigjflkXb1qzEJ4&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Fed Pivot Could Lift Stocks In 2027 Even Without AI Optimism Rebound, Says Goldman Sachs](https://www.google.com/goto?url=CAES0AEBxCJF18aFmLZCycuNoMiF7vgpKmbRi9vYwEG9qqKyKCFN5mP3irE5SixCCzKyQ-K6Dc3MFcU3rqjpagM0E8LiaGo6-N0cXkCAAAfmOuzLe7j_lLTq9gnZgYJYs4pIrzlBWsyF6sZVDDq7G05W-QkUSXDnu0An4RKP7JmKGvE6KESLzCyZUjWec90aD9_XE3PVSbiQSqbpOn1EVDasFB4ke31oaZgQaEt83hycYqY4hGKo2Bn-momX75VW0bodqE_lU0CXCj1zmMPYkKCeg3Tf&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>TradingView, 2 hours ago</sub>  
  The firm favors calls on the STOXX 600, MSCI EAFE and S&P 500 Equal Weight to position for a dovish Fed pivot. Goldman said faster earnings growth in China...
- [Wall Street Is Entering A New Era Of 23-Hour Trading – But The Fed And Nvidia May Set The Tone This Week](https://www.google.com/goto?url=CAESswEBxCJF1zXG_f3_rxuX1gZTDZLb3Aj3f_VSPo56vFn4N7g5VvMZfTO_7-tHMXShKWqDdQM7cKERnUIb-QjwbD0IPlSHoFUhDf83O6BwGogXX5W_X00sRRdXYPhbbqWRpW2HutlB4GI_Dwo1SVpc-M4KJ8tyR0t7BNq2Szm34-tlvZSJc03TOgQaij02TQcHYIdjpsCoaVbjRxdtycXKBlcM_TTvgh72HoG4C0LQzPhcOlt-Cw&gsessionid=K2ASbqzA7kW-yiWmsWNyS90bbz1zlB25fulQdgA9NKyz8OYftdMHQw)  
  <sub>Stocktwits, 11 hours ago</sub>  
  The biggest event in U.S. markets the following week will be the Federal Reserve's December policy decision, with markets overwhelmingly pricing in a rate...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 80.33 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 80.62 (-0.4%), 50d 80.08 (+0.3%), 200d 83.72 (-4.1%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -0.065 vs signal 0.046 (histogram -0.111)
Returns: 1d -0.2% | 5d -1.4% | 1m -2.0% | 3m -2.3%
52-week range: 77.11 - 90.82 (now 23.5% of the way up)
Volatility: ATR(14) 0.77 (1.0% of price) | annualised 20d 13.5%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Long Government
Yield: 4.8%
Credit quality: AA 100.0% | US government debt 99.6%
Three-year record: -0.4% a year | beta to the market 2.28
Cost and size: expense ratio 0.15% | net assets 49.06B
What it is made of: Bonds 99.6%, Cash 0.4%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 35.5% of open interest (2,481,921 contracts)
Change on the week: -2.3% of open interest
Crowding: 37% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 109.70M | fund size: 8.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- CFTC data shows net short decreased by 1.9% of open interest, reducing bearish bets
- Fund flows show share count up 8.9% over the month, indicating net inflows
- Price near 52‑week high (96.8% of range) with RSI 67.9 and low volume, no decisive breakout
- Macro: yields up modestly, VIX up modestly, no surprise inflation or policy data

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.92 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 29.64 (+1.0%), 50d 29.24 (+2.4%), 200d 28.24 (+6.0%); 50d above 200d
Momentum: RSI(14) 67.9 | MACD 0.238 vs signal 0.223 (histogram 0.016)
Returns: 1d -0.3% | 5d +0.3% | 1m +3.5% | 3m +6.9%
52-week range: 26.47 - 30.04 (now 96.8% of the way up)
Volatility: ATR(14) 0.12 (0.4% of price) | annualised 20d 5.4%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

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
Rolled up from the 1 largest holdings, 49.8% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: AGPXX
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 2.9% of open interest (52,686 contracts)
Change on the week: -1.9% of open interest
Crowding: 62% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.4% (-2.12M) over 7d | 1 month: +8.9% (39.80M) over 30d
Shares outstanding: 16.20M | fund size: 484.69M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error captcha or protection page found) (Bing's feed, direct: 3 headline(s), none naming UUP)

### Europe (VGK) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, technicals lack decisive break, fundamentals unchanged, analyst view bullish but thin, positioning crowded long with modest increase.

**Main reasons it gave:**
- Analyst coverage of top holdings (12% weight) is 83.8% buy with +27.8% price target
- CFTC speculators net long 4% of open interest, up 1.9% week over week, crowded long (90th percentile)
- Technicals show price below 200‑day SMA, low volume, no decisive break
- Macro: yields rising, dollar stronger, VIX elevated, no surprise data

<details><summary><b>News</b> — score +0.00</summary>

- [IGG Stock Price and Chart — BX:IGG](https://www.tradingview.com/symbols/BX-IGG/)  
  <sub>TradingView, 4 hours ago</sub>  
  Track IG Group Holdings plc stock price today with the live chart. Find IGG news, trading ideas, forecasts, financials, and more.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 86.64 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 86.61 (+0.0%), 50d 86.84 (-0.2%), 200d 87.74 (-1.2%); 50d below 200d
Momentum: RSI(14) 50.5 | MACD -0.389 vs signal -0.520 (histogram 0.131)
Returns: 1d +0.5% | 5d +1.4% | 1m -2.0% | 3m -5.0%
52-week range: 79.18 - 93.19 (now 53.3% of the way up)
Volatility: ATR(14) 1.06 (1.2% of price) | annualised 20d 20.1%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Europe Stock
What it holds: P/E 16.72 | P/B 2.27 | P/S 1.51 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: +15.2% a year | beta to the market 0.85
Cost and size: expense ratio 0.06% | net assets 36.55B
What it is made of: Stocks 99.3%, Cash 0.5%, Other 0.2%
Largest holdings: ASML Holding NV 3.9%, Roche Holding AG Ordinary Shares new 2.2%, Shell PLC 2.0%, Novartis AG Registered Shares 1.9%, HSBC Holdings PLC 1.9%
Sector mix: Financial services 23.8%, Industrials 18.9%, Healthcare 13.5%, Technology 8.9%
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
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +27.8% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net long 4.0% of open interest (517,972 contracts)
Change on the week: +1.9% of open interest
Crowding: 90% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 282.09M | fund size: 24.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro surprise this week (inflation 3.7% in line with expectations)
- Analyst coverage thin (22.6% weight) but 100% buy rating with +64% price target
- CFTC speculators net short 2.4% of OI, down 0.8% week, indicating slight reduction in bearish bets
- Price below 20‑day, 50‑day, 200‑day SMAs; RSI 42.7; MACD histogram positive; volume 0.04× 20‑day average

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 53.56 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 54.55 (-1.8%), 50d 56.62 (-5.4%), 200d 58.03 (-7.7%); 50d below 200d
Momentum: RSI(14) 42.7 | MACD -0.636 vs signal -0.831 (histogram 0.195)
Returns: 1d -1.3% | 5d -2.7% | 1m -1.3% | 3m -12.5%
52-week range: 50.62 - 61.44 (now 27.1% of the way up)
Volatility: ATR(14) 1.09 (2.0% of price) | annualised 20d 33.9%
Volume: 0.04x the 20-day average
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
Three-year record: +13.4% a year | beta to the market 0.77
Cost and size: expense ratio 0.06% | net assets 153.57B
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

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 5 largest holdings, 22.6% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +64.3% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-01, published the following Friday)
Large speculators: net short 2.4% of open interest (1,127,153 contracts)
Change on the week: -0.8% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 1.42B | fund size: 75.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [IEF Dec 2026 90.000 call (IEF261224C00090000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IEF261224C00090000/)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Find the latest IEF Dec 2026 90.000 call (IEF261224C00090000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Goldman Sachs: A Dovish Fed Pivot, Not an AI Revival, Is the Cheapest Route to 2027 Stock Gains](https://finance.biggo.com/news/a2df982d-ec60-4628-a111-24a039489ab7)  
  <sub>BigGo Finance, 2 hours ago</sub>  
  Goldman Sachs strategist Andrea Ferrario argues that a dovish Federal Reserve pivot is the most accessible catalyst for additional equity gains in…
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXik_VQ-FFhc_r2NEOQE1_OM08i9-1GmXpFyiWrOYzUXQsDziqlQnwD7WClPaUCI9ggevfuEdQbpHz-c9D-Q9XiX2Oy6onbwKuiT4AIqj9ZNU9lLWMX7APDT4Aovf6&gsessionid=TMSHBMOVGbEdMm01DtIrddUkhtKJHwRp-bgvQmeNXBpHSdrfg8S8DA)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [SWC (CH) IEF Japan Responsible ST (0P0001PYAW.T) Seasonal Returns Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXgzhlHth3Ptoa_S0xp8dGCQdVH0SXVTDh8nYEloHudOXzGFSOUZvJvHSQKyGf2jCq9YkV9Ev3tPlCz-qT7iwj8S_JGf7-ZE9wkq2tT0nWcqztu1dJoOkLiNwpc3_IeUMxmM8C_OK6pgrZ189iQlkSZWJU&gsessionid=TMSHBMOVGbEdMm01DtIrddUkhtKJHwRp-bgvQmeNXBpHSdrfg8S8DA)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  SWC (CH) IEF Japan Responsible ST (0P0001PYAW.T) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Fed Pivot Could Lift Stocks In 2027 Even Without AI Optimism Rebound, Says Goldman Sachs](https://www.google.com/goto?url=CAES0wEBxCJF17e2E3wFKMlmDTQPYF26uFZlVOquCMxmbb1hgizc4S3rs9es43JK68WeEuzpXTMAudeFpaiPmapsSAfImxPgdNTObdj4eS3MiY3W88ycQxC0bk7fGyN_M7-aJnzHoaLzA2V8qZCtc9vMEbKvObykod-qtIilh7zA1hXSULKShkijItMA96UmVBACTslJHzrmDIifzPsBcPFIiYEdCKFitaT2sIlxJFGHMNPIP5T40KaC5fw7FDYiLoWEQq9LEAdLYTk3Onfm8oY31sStFhH8&gsessionid=TMSHBMOVGbEdMm01DtIrddUkhtKJHwRp-bgvQmeNXBpHSdrfg8S8DA)  
  <sub>Stocktwits, 2 hours ago</sub>  
  Goldman Sachs said a dovish Federal Reserve policy pivot could support stock market gains in 2027 even without a recovery in artificial intelligence (AI)...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.82 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 90.97 (-0.2%), 50d 90.57 (+0.3%), 200d 93.22 (-2.6%); 50d below 200d
Momentum: RSI(14) 48.1 | MACD -0.013 vs signal 0.069 (histogram -0.082)
Returns: 1d -0.1% | 5d -0.9% | 1m -1.2% | 3m -1.4%
52-week range: 88.92 - 97.99 (now 21.0% of the way up)
Volatility: ATR(14) 0.48 (0.5% of price) | annualised 20d 7.8%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 146.00M | fund size: 13.26B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.60 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 70.09 (-0.7%), 50d 78.79 (-11.7%), 200d 89.00 (-21.8%); 50d below 200d
Momentum: RSI(14) 39.8 | MACD -2.733 vs signal -3.456 (histogram 0.723)
Returns: 1d +0.5% | 5d -2.1% | 1m -6.0% | 3m -27.5%
52-week range: 64.56 - 102.94 (now 13.1% of the way up)
Volatility: ATR(14) 2.09 (3.0% of price) | annualised 20d 37.2%
Volume: 0.17x the 20-day average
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
Three-year record: +13.1% a year | beta to the market 0.13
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
Weighted price target: +68.3% above the current prices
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
Share count change: 1 week: -17.4% (-111.65M) over 7d | 1 month: -17.1% (-109.37M) over 30d
Shares outstanding: 7.60M | fund size: 528.71M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Israel's Eisenkot forms new government to challenge Netanyahu (IZRL:BATS)](https://www.google.com/goto?url=CAESnwEBxCJF11VXKSChE7RScpKApZJNT3uZWkzJ_8pqHnNA84ynsjb54Rvn9VtL1yb59nNNh0BpSaGhw_jCWkDGC_A78iaS2wlUbSL5WPkvOggYngIZKJATFt3tQwi_t1rT2_0q-g5agW6xcPS0YG2KMBiUII7haEO-o9Dy9XAcgCTFbMUTY4ISl3KXBQDZSr-VwGo8imHcQhHpDGTQtd2Yoro&gsessionid=FyOpaJiOwKAge8w2S2mpDyJiEx4uZTjNOVayHC_mnw_SgBNqAAx_OA)  
  <sub>Seeking Alpha, 7 hours ago</sub>  
  Gadi Eisenkot announces an Israeli government bid with partners holding 47 seats, below the 61 needed for a majority, ahead of a Knesset vote.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.70 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 109.96 (+1.6%), 50d 115.11 (-3.0%), 200d 121.92 (-8.4%); 50d below 200d
Momentum: RSI(14) 50.0 | MACD -0.873 vs signal -1.987 (histogram 1.115)
Returns: 1d -1.4% | 5d +1.6% | 1m +4.5% | 3m -10.9%
52-week range: 101.51 - 137.69 (now 28.2% of the way up)
Volatility: ATR(14) 2.66 (2.4% of price) | annualised 20d 35.8%
Volume: 0.14x the 20-day average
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
Three-year record: +29.1% a year | beta to the market 0.90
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
Weighted price target: +25.1% above the current prices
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
Shares outstanding: 2.55M | fund size: 284.84M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.86 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 42.23 (-0.9%), 50d 43.22 (-3.1%), 200d 40.98 (+2.2%); 50d above 200d
Momentum: RSI(14) 46.7 | MACD -0.553 vs signal -0.610 (histogram 0.057)
Returns: 1d +1.0% | 5d +2.2% | 1m -3.5% | 3m -8.5%
52-week range: 33.44 - 45.76 (now 68.3% of the way up)
Volatility: ATR(14) 0.78 (1.9% of price) | annualised 20d 31.0%
Volume: 0.05x the 20-day average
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
Three-year record: +28.7% a year | beta to the market 0.89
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
Ratings by weight: buy 63.4% | hold 36.6% | sell 0.0% (mean 2.16 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.5% above the current prices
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
Share count change: 1 week: +19.8% (211.80M) over 7d | 1 month: +57.4% (467.89M) over 30d
Shares outstanding: 30.64M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Hong Kong ETF (EWH) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXWJP9mbvvZFwfQlOXKoiwD5WsxHV7prLe20e9e84onLMnLYLNVrHXo5WVX5-YfG0gb9sTybeS5nkBB1xNfNC_K4xsSLPWNFFDBxYuvRbEzP_YiT8pggMcNAjQQsE_&gsessionid=ydNr7Iw6YmY9kEllWRyNosmyZhCNsCT60tFSIDhH5bWZ09NmjwJ4lA)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [iShares MSCI Hong Kong ETF (EWH) stock price, news, quote and history](https://au.finance.yahoo.com/quote/EWH/)  
  <sub>Yahoo Finance Australia, 14 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.68 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 28.30 (+1.4%), 50d 28.65 (+0.1%), 200d 28.94 (-0.9%); 50d below 200d
Momentum: RSI(14) 53.8 | MACD -0.110 vs signal -0.246 (histogram 0.136)
Returns: 1d +0.0% | 5d +2.7% | 1m -1.9% | 3m -4.4%
52-week range: 25.58 - 30.43 (now 63.9% of the way up)
Volatility: ATR(14) 0.38 (1.3% of price) | annualised 20d 19.9%
Volume: 0.03x the 20-day average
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
Three-year record: +12.1% a year | beta to the market 0.96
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
Weighted price target: -10.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 63.60M | fund size: 1.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Canada Unemployment Falls Back To 6.4% In November](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c9e23cc247f1ab30f8bbe808eb95&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4975249-canada-unemployment-falls-back-to-6-4-percent-in-november&c=12007968926766709446&mkt=en-us)  
  <sub>Seeking Alpha, 19h ago</sub>  
  Canada added 24,000 jobs in November, but job growth in trade-sensitive industries since 2025 has turned negative again.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.13 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 58.32 (+1.4%), 50d 59.31 (-0.3%), 200d 58.70 (+0.7%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD -0.360 vs signal -0.619 (histogram 0.259)
Returns: 1d +0.5% | 5d +2.6% | 1m -1.7% | 3m -3.8%
52-week range: 52.81 - 62.64 (now 64.3% of the way up)
Volatility: ATR(14) 0.86 (1.5% of price) | annualised 20d 21.3%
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
Three-year record: +20.8% a year | beta to the market 0.71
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
Weighted price target: +10.7% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 94.80M | fund size: 5.61B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.79 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 51.39 (+0.8%), 50d 51.18 (+1.2%), 200d 51.36 (+0.8%); 50d below 200d
Momentum: RSI(14) 54.0 | MACD -0.073 vs signal -0.168 (histogram 0.094)
Returns: 1d +1.0% | 5d +1.3% | 1m -1.3% | 3m -2.3%
52-week range: 46.79 - 54.72 (now 63.1% of the way up)
Volatility: ATR(14) 0.74 (1.4% of price) | annualised 20d 23.9%
Volume: 0.01x the 20-day average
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
Three-year record: +15.7% a year | beta to the market 1.10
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.91 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.4% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 7.65M | fund size: 396.23M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Hong Kong ETF (EWH) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EWH/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [iShares MSCI Hong Kong ETF (EWH) stock price, news, quote and history](https://au.finance.yahoo.com/quote/EWH/)  
  <sub>Yahoo Finance Australia, 14 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.78 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 41.14 (-0.9%), 50d 41.38 (-1.4%), 200d 41.96 (-2.8%); 50d below 200d
Momentum: RSI(14) 47.0 | MACD -0.382 vs signal -0.394 (histogram 0.011)
Returns: 1d +0.6% | 5d +1.4% | 1m -4.6% | 3m -6.4%
52-week range: 38.08 - 44.59 (now 41.6% of the way up)
Volatility: ATR(14) 0.58 (1.4% of price) | annualised 20d 22.1%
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
Three-year record: +14.6% a year | beta to the market 0.90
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
Ratings by weight: buy 72.5% | hold 27.5% | sell 0.0% (mean 2.05 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.7% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.24B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.85 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 56.41 (-1.0%), 50d 56.60 (-1.3%), 200d 58.22 (-4.1%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -0.416 vs signal -0.454 (histogram 0.038)
Returns: 1d +0.8% | 5d +0.8% | 1m -2.5% | 3m -9.1%
52-week range: 50.70 - 63.35 (now 40.7% of the way up)
Volatility: ATR(14) 0.89 (1.6% of price) | annualised 20d 26.7%
Volume: 0.02x the 20-day average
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
Three-year record: +22.9% a year | beta to the market 0.89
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
Weighted price target: +20.1% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 8.55M | fund size: 477.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Is WisdomTree Japan SmallCap Dividend ETF (DFJ) a strong ETF right now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c9363c70427780f7220d5a0cac84&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-wisdomtree-japan-smallcap-dividend-etf-dfj-a-strong-etf-right-now%2far-AA2j1BCj&c=3344376780549390891&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 13h ago</sub>  
  Making its debut on 06/16/2006, smart beta exchange traded fund WisdomTree Japan SmallCap Dividend ETF (DFJ) provides investors broad exposure to the Asia-Pacific (Developed) ETFs category of the ...
- [Japan's Leading Index Rose. Inventories Did the Lifting.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c9363c70427780f7220d5a0cac84&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapans-leading-index-rose-inventories-did-the-lifting-2612%2f&c=15022861169127413813&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Japan's leading index rose 0.4 points to 117.3 in October, its first gain in two months, but two inventory ratios added 1.06 points.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.81 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 89.43 (+0.4%), 50d 93.03 (-3.5%), 200d 91.99 (-2.4%); 50d above 200d
Momentum: RSI(14) 47.5 | MACD -0.634 vs signal -1.196 (histogram 0.561)
Returns: 1d -1.0% | 5d -0.1% | 1m +1.8% | 3m -8.3%
52-week range: 79.74 - 99.32 (now 51.4% of the way up)
Volatility: ATR(14) 1.64 (1.8% of price) | annualised 20d 30.7%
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
Three-year record: +16.7% a year | beta to the market 0.88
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
Weighted price target: +18.1% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 227.85M | fund size: 20.46B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 63.92 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 63.92 (-0.0%), 50d 62.72 (+1.9%), 200d 62.01 (+3.1%); 50d above 200d
Momentum: RSI(14) 52.5 | MACD 0.086 vs signal 0.153 (histogram -0.067)
Returns: 1d +0.5% | 5d +0.7% | 1m -2.3% | 3m +3.8%
52-week range: 56.31 - 66.56 (now 74.2% of the way up)
Volatility: ATR(14) 0.74 (1.2% of price) | annualised 20d 15.3%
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
Three-year record: +13.7% a year | beta to the market 0.79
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
Ratings by weight: buy 65.9% | hold 34.1% | sell 0.0% (mean 2.47 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +1.1% above the current prices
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
Shares outstanding: 28.62M | fund size: 1.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gráficos, datos y noticias de S&P 500 EQUAL WEIGHTED (^SPXEW)](https://www.google.com/goto?url=CAESaAHEIkXXq3P-FxeN-Q4Yj6OF49MTB2O_jyzEXlGrFCbCe8AmQZxBQsEGTKBW09zMfFrV4YSZFQ35Gv1hI1I-5P2uCbjA16G0O_lmPY3lAE2fNEepjDmObSwK68SJguBanY_qBAA635Mm&gsessionid=Rk71cWUr_13NUuGB2_BN2q7PYkngePusLOdRYdTMNJbhtakpwTCu8w)  
  <sub>Yahoo, 10 hours ago</sub>  
  EWN.MX iShares MSCI Netherlands ETF. 1163,15 0,00%. FUSE-USD Fuse USD. 0,01 +2,03%. D1OC34.SA DocuSign, Inc. 25,35 +11,62%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.29 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 62.14 (-1.4%), 50d 64.25 (-4.6%), 200d 65.08 (-5.8%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -0.989 vs signal -1.134 (histogram 0.145)
Returns: 1d +0.2% | 5d +0.8% | 1m -3.0% | 3m -11.5%
52-week range: 55.33 - 71.61 (now 36.6% of the way up)
Volatility: ATR(14) 1.05 (1.7% of price) | annualised 20d 30.9%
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
Three-year record: +16.4% a year | beta to the market 1.11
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
Weighted price target: +57.4% above the current prices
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
Shares outstanding: 5.55M | fund size: 340.16M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.56 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 57.89 (-0.6%), 50d 57.98 (-0.7%), 200d 58.20 (-1.1%); 50d below 200d
Momentum: RSI(14) 49.2 | MACD -0.318 vs signal -0.361 (histogram 0.043)
Returns: 1d +1.1% | 5d +0.5% | 1m -1.8% | 3m -7.5%
52-week range: 51.63 - 63.23 (now 51.1% of the way up)
Volatility: ATR(14) 0.92 (1.6% of price) | annualised 20d 23.7%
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
Three-year record: +27.0% a year | beta to the market 0.80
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 37.35M | fund size: 2.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Taiwan stocks are crashing 5% as Nvidia’s crisis takes a dangerous turn](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca25980649f5834aa31527f8701a&url=https%3a%2f%2finvezz.com%2fnews%2f2026%2f12%2f07%2fwhy-taiwan-stocks-crashed-nvidia-chip-export-crisis%2f&c=14653245863648782884&mkt=en-us)  
  <sub>Invezz, 22h ago</sub>  
  Taiwan stocks plunge 5% as Nvidia's accounting control weaknesses and shipment review raise fears over the global AI supply chain.
- [Taiwan shares slide as Nvidia shipment review deepens AI concerns](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca25980649f5834aa31527f8701a&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4679812-taiwan-shares-slide-as-nvidia-shipment-review-deepens-ai-concerns&c=11257458271568490177&mkt=en-us)  
  <sub>Seeking Alpha, 22h ago</sub>  
  Taiwan’s stock market fell sharply Monday as Nvidia’s ( NVDA) review of certain chip shipments added regulatory uncertainty to an already fragile outlook for artificial intelligence stocks. The Taiex ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.61 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 89.97 (-6.0%), 50d 100.72 (-16.0%), 200d 95.91 (-11.8%); 50d above 200d
Momentum: RSI(14) 41.7 | MACD -3.074 vs signal -3.883 (histogram 0.808)
Returns: 1d -5.8% | 5d -6.9% | 1m -1.5% | 3m -24.1%
52-week range: 60.03 - 118.00 (now 42.4% of the way up)
Volatility: ATR(14) 4.99 (5.9% of price) | annualised 20d 100.1%
Volume: 0.16x the 20-day average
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
Three-year record: +31.4% a year | beta to the market 1.42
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
Weighted price target: +63.6% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 85.00M | fund size: 7.19B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.85 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 46.94 (+1.9%), 50d 47.08 (+1.6%), 200d 47.05 (+1.7%); 50d above 200d
Momentum: RSI(14) 57.3 | MACD 0.014 vs signal -0.173 (histogram 0.187)
Returns: 1d +0.4% | 5d +2.6% | 1m -0.1% | 3m -1.0%
52-week range: 42.73 - 49.39 (now 76.8% of the way up)
Volatility: ATR(14) 0.60 (1.3% of price) | annualised 20d 18.5%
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
Three-year record: +18.0% a year | beta to the market 0.68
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 67.80M | fund size: 3.24B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.06 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 74.52 (-2.0%), 50d 74.10 (-1.4%), 200d 75.77 (-3.6%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -0.563 vs signal -0.414 (histogram -0.149)
Returns: 1d +0.6% | 5d -0.6% | 1m -3.9% | 3m -4.7%
52-week range: 67.45 - 81.23 (now 40.7% of the way up)
Volatility: ATR(14) 1.42 (1.9% of price) | annualised 20d 21.0%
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
Three-year record: +8.7% a year | beta to the market 0.86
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
Weighted price target: +14.6% above the current prices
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
Shares outstanding: 18.90M | fund size: 1.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming EWW)

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWY Dec 2026 112.000 put (EWY261211P00112000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EWY261211P00112000/)  
  <sub>12 hours ago</sub>  
  Find the latest EWY Dec 2026 112.000 put (EWY261211P00112000) stock quote, history, news and other vital information to help you with your stock trading and....
- [Asian stocks mostly lower as AI jitters linger; eyes on China trade and inflation data](https://seekingalpha.com/news/4679819-asian-stocks-mostly-lower-as-ai-jitters-linger-eyes-on-china-trade-and-inflation-data)  
  <sub>8 hours ago</sub>  
  Asia-Pacific equity markets traded mostly lower on Monday, tracking Friday's pullback on Wall Street and softer U.S. equity futures as weaker-than-expected....
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXd0io_L4qv4iprWqND6oaYr1XuLMsFnKm7mbdb4EFBqMQNc9kisGR3In072Ezw9y1VzgpOCipATDea2KB3RfoKM3975Cjlh_BASYMGDNjYDIdx2twlmthUA&gsessionid=_inCFMRe1DP-Bgwa0JmJhJaLJFCkplfoa1vjK-MsRrbkk7O1MI-dpA)  
  <sub>13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 143.55 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 140.20 (+2.4%), 50d 154.80 (-7.3%), 200d 164.86 (-12.9%); 50d below 200d
Momentum: RSI(14) 48.7 | MACD -1.597 vs signal -4.173 (histogram 2.577)
Returns: 1d -3.1% | 5d -0.8% | 1m +9.0% | 3m -24.4%
52-week range: 88.58 - 219.20 (now 42.1% of the way up)
Volatility: ATR(14) 7.37 (5.1% of price) | annualised 20d 73.0%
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
Three-year record: +36.9% a year | beta to the market 2.70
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 75.60M | fund size: 10.85B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Bolsonaro's Sentence Could Fall by Five Years. Brazil's Market Fell 14% in a Day.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca29654c4bcc9237bf3322335e18&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fbolsonaros-sentence-could-fall-by-five-years-brazils-market-fell-14-percent-in-a-day-2612%2f&c=13533101878627146523&mkt=en-us)  
  <sub>ainvest, 28h ago</sub>  
  Brazil's Supreme Court upheld Law 15.402/2026, potentially cutting Bolsonaro's 27-year, 3-month sentence by 2 years 5 months to 5 years 2 months, ...
- [Ibovespa sobe com expectativa por ajuste fiscal e Superquarta; dólar recua a R$ 5,68](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca29654c4bcc9237bf3322335e18&url=https%3a%2f%2fwww.msn.com%2fpt-br%2fdinheiro%2feconomia%2fibovespa-entra-na-semana-da-superquarta-em-meio-%25C3%25A0-preocupa%25C3%25A7%25C3%25A3o-fiscal-d%25C3%25B3lar-tem-leve-baixa%2far-AA2j0AC2&c=17064820387549792234&mkt=en-us)  
  <sub>Estadão on MSN, 9h ago</sub>  
  Após cair 3,56% na semana anterior, Bolsa aguarda avanços no pacote fiscal do governo e sinalizações sobre os juros no Brasil e nos EUA ...
- [Brazília olcsó, de nem a gyenge idegzetű befektetőknek való](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca29654c4bcc9237bf3322335e18&url=https%3a%2f%2fprivatbankar.hu%2fcikkek%2freszveny%2fbrazilia-olcso-de-nem-a-gyenge-idegzetu-befektetoknek-valo.html&c=5786499082912054964&mkt=en-us)  
  <sub>Privátbankár.hu, 12h ago</sub>  
  A brazil tőzsdeindex hatalmasat ugrott az első választási forduló után, majd három hét múlva, a második kör után 21 százalékot zuhant. Az ország részvénypiaca olcsónak számít, de okkal, az ország súly ...
- [Novo pacote fiscal mexe com os mercados às vésperas da última Super Quarta; Ibovespa em dólar sobe nesta segunda-feira (7)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca29654c4bcc9237bf3322335e18&url=https%3a%2f%2fwww.moneytimes.com.br%2fnovo-pacote-fiscal-mexe-com-os-mercados-as-vesperas-da-ultima-super-quarta-ibovespa-em-dolar-sobe-nesta-segunda-feira-7-jcav%2f&c=5748946826469675627&mkt=en-us)  
  <sub>Money Times, 15h ago</sub>  
  O Ibovespa inicia a primeira semana cheia de dezembro em busca de reverter uma série de quatro pregões seguidos em queda. No acumulado da semana passada, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.62 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 31.27 (+1.2%), 50d 35.54 (-11.0%), 200d 36.48 (-13.3%); 50d below 200d
Momentum: RSI(14) 45.4 | MACD -0.861 vs signal -1.258 (histogram 0.398)
Returns: 1d +1.5% | 5d -4.9% | 1m -0.4% | 3m -18.1%
52-week range: 28.54 - 43.54 (now 20.6% of the way up)
Volatility: ATR(14) 1.04 (3.3% of price) | annualised 20d 48.7%
Volume: 0.28x the 20-day average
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
Three-year record: +3.3% a year | beta to the market 0.76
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.97 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.8% above the current prices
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
Shares outstanding: 200.55M | fund size: 6.34B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.68 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 61.89 (-0.3%), 50d 63.20 (-2.4%), 200d 66.95 (-7.9%); 50d below 200d
Momentum: RSI(14) 48.6 | MACD -0.893 vs signal -1.149 (histogram 0.256)
Returns: 1d +0.3% | 5d +1.8% | 1m -7.8% | 3m -13.5%
52-week range: 56.26 - 81.60 (now 21.4% of the way up)
Volatility: ATR(14) 1.47 (2.4% of price) | annualised 20d 38.9%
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
Three-year record: +21.7% a year | beta to the market 1.15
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
Ratings by weight: buy 78.5% | hold 21.5% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.2% above the current prices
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
Shares outstanding: 7.90M | fund size: 487.27M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 ETFs For Owning Franco Nevada Without A Single Stock Bet](https://simplywall.st/etfs/us/nysearca-auau/news/3-etfs-for-owning-franco-nevada-without-a-single-stock-bet)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  You can own Franco-Nevada directly or hold it inside a fund. Owning the stock alone leaves you carrying the full weight of its reliance on high gold prices...
- [(12/07/26) GDXJ: Why You Should Trade the Gold Miners Here](https://www.moneyshow.com/articles/tradingidea-65674/gdxj-why-you-should-trade-the-gold-miners-here/)  
  <sub>www.moneyshow.com, 10 hours ago</sub>  
  The death of gold has been greatly exaggerated. And by that, I mean gold is starting to rally when everyone has given up on it. There's an easy way for any...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 83.19 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 79.02 (+5.3%), 50d 82.66 (+0.6%), 200d 87.84 (-5.3%); 50d below 200d
Momentum: RSI(14) 55.4 | MACD -0.672 vs signal -1.861 (histogram 1.189)
Returns: 1d +0.4% | 5d +6.7% | 1m -3.0% | 3m -15.5%
52-week range: 68.40 - 115.84 (now 31.2% of the way up)
Volatility: ATR(14) 3.34 (4.0% of price) | annualised 20d 60.5%
Volume: 0.08x the 20-day average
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
Three-year record: +40.4% a year | beta to the market 0.94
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
Weighted price target: +15.7% above the current prices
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
Direction: money going out (1 month)
Share count change: 1 week: -6.4% (-1.72B) over 7d | 1 month: -10.6% (-2.99B) over 30d
Shares outstanding: 302.53M | fund size: 25.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Guidewire Lost $1 Billion on a $9 Million Cut. The 200-Day Rejection Is the Tell.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c89159dc415da4f41f03df38218d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fguidewire-lost-1-billion-on-a-9-million-cut-the-200-day-rejection-is-the-tell-2612%2f&c=3859057659834135318&mkt=en-us)  
  <sub>ainvest, 31h ago</sub>  
  Guidewire Software (NYSE: GWRE) beat guidance but fell 7.9% to $139.09, erasing about $990 million after cutting its fiscal 2027 revenue midpoint by ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 100.98 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 98.62 (+2.4%), 50d 103.95 (-2.9%), 200d 95.23 (+6.0%); 50d above 200d
Momentum: RSI(14) 51.5 | MACD -0.851 vs signal -1.749 (histogram 0.897)
Returns: 1d +0.1% | 5d +2.3% | 1m +2.0% | 3m -1.6%
52-week range: 74.67 - 112.67 (now 69.2% of the way up)
Volatility: ATR(14) 2.94 (2.9% of price) | annualised 20d 32.9%
Volume: 0.10x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.1% above the current prices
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
Shares outstanding: 12.50M | fund size: 1.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Regional allocation shifting towards India, but long-only selling persists - Elara explains](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca1712e9437bbd49d6571e00eadc&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fregional-allocation-shifting-towards-india-but-long-only-selling-persists-elara-explains%2far-AA2j0KlY&c=16726187490951300547&mkt=en-us)  
  <sub>ET Now on MSN, 16h ago</sub>  
  Foreign money is returning to India, but the buying is being driven by ETFs while long-only investors continue to pull out. The shift reflects changing regional allocations across Asian markets.
- [Mirae Asset MF launches capital markets ETF and FOF: NFO dates, minimum investment](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca1712e9437bbd49d6571e00eadc&url=https%3a%2f%2fwww.cnbctv18.com%2fpersonal-finance%2fmirae-asset-mf-launches-capital-markets-etf-fof-nfo-dates-minimum-investment-20049487.htm&c=12631287459675783166&mkt=en-us)  
  <sub>CNBCTV18, 16h ago</sub>  
  Mirae Asset Mutual Fund has launched two new capital markets schemes focusing on India's financial ecosystem. Discover NFO details and investment options.
- [Individual NRIs, overseas citizens can now invest in more categories of debt instruments](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca1712e9437bbd49d6571e00eadc&url=https%3a%2f%2fwww.thehindubusinessline.com%2fbooks%2freviews%2fbusiness-economy%2findividual-nris-overseas-citizens-can-now-invest-in-more-categories-of-debt-instruments%2farticle71786995.ece&c=5285948215442956024&mkt=en-us)  
  <sub>The Hindu BusinessLine, 17h ago</sub>  
  Individual non-resident investors, including NRIs (Non-Resident Indians) and OCIs (Overseas Citizens of India), can now directly invest in a broader range of Indian debt securities, including eligible ...
- [Stocks: India's 10-minute closing auction starts today: what traders should watch](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca1712e9437bbd49d6571e00eadc&url=https%3a%2f%2finvestinglive.com%2fstock-market-update%2fstocks-india-s-10-minute-closing-auction-starts-today-what-traders-should-watch%2f&c=5844915603032019844&mkt=en-us)  
  <sub>investinglive, 22h ago</sub>  
  India's revamped closing auction took effect on Monday, with the auction now running 3:30-3:40 pm local time and SEBI returning F&O expiry settlement to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.99 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 52.28 (+1.3%), 50d 49.32 (+7.4%), 200d 49.06 (+8.0%); 50d above 200d
Momentum: RSI(14) 64.3 | MACD 0.988 vs signal 1.104 (histogram -0.116)
Returns: 1d +0.8% | 5d -0.8% | 1m +5.9% | 3m +7.9%
52-week range: 45.42 - 54.56 (now 82.8% of the way up)
Volatility: ATR(14) 0.58 (1.1% of price) | annualised 20d 13.6%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.45 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.9% above the current prices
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
Share count change: 1 week: +32.3% (1.88B) over 7d | 1 month: +21.5% (1.36B) over 30d
Shares outstanding: 145.08M | fund size: 7.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.44 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 70.74 (+2.4%), 50d 69.82 (+3.8%), 200d 75.33 (-3.8%); 50d below 200d
Momentum: RSI(14) 56.6 | MACD 0.666 vs signal 0.224 (histogram 0.443)
Returns: 1d -1.0% | 5d +1.8% | 1m +6.4% | 3m -2.8%
52-week range: 66.17 - 84.41 (now 34.4% of the way up)
Volatility: ATR(14) 1.64 (2.3% of price) | annualised 20d 29.3%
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
Three-year record: +22.4% a year | beta to the market 0.99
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.73 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.9% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: -10.8% (-1.40B) over 7d | 1 month: +182.7% (7.42B) over 30d
Shares outstanding: 158.51M | fund size: 11.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [12/07/2026 Trading Recap and Outlook](https://t.co/OwflC9x02z)  
  <sub>Howl.Link, 2 hours ago</sub>  
  Commodities were still our main trading focus last week. When GC first touched 3,800, we took profits to lock in our gains and stay clear of the volatility...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 83.30 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 82.75 (+0.7%), 50d 81.44 (+2.3%), 200d 82.14 (+1.4%); 50d below 200d
Momentum: RSI(14) 53.6 | MACD 0.481 vs signal 0.305 (histogram 0.176)
Returns: 1d -0.7% | 5d +1.0% | 1m +1.6% | 3m +0.4%
52-week range: 72.18 - 90.01 (now 62.4% of the way up)
Volatility: ATR(14) 1.56 (1.9% of price) | annualised 20d 23.7%
Volume: 0.10x the 20-day average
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
Three-year record: +11.0% a year | beta to the market 1.13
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.72 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 2.80M | fund size: 233.24M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [12/07/2026 Trading Recap and Outlook](https://t.co/OwflC9x02z)  
  <sub>Howl.Link, 2 hours ago</sub>  
  Commodities were still our main trading focus last week. When GC first touched 3,800, we took profits to lock in our gains and stay clear of the volatility...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 66.52 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 70.12 (-5.1%), 50d 70.61 (-5.8%), 200d 71.04 (-6.4%); 50d below 200d
Momentum: RSI(14) 30.1 | MACD -1.207 vs signal -0.794 (histogram -0.413)
Returns: 1d -0.4% | 5d -4.2% | 1m -8.0% | 3m -10.5%
52-week range: 62.62 - 77.93 (now 25.5% of the way up)
Volatility: ATR(14) 1.36 (2.1% of price) | annualised 20d 16.7%
Volume: 0.10x the 20-day average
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
Three-year record: +14.6% a year | beta to the market 0.90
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
Weighted price target: +24.4% above the current prices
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
Share count change: 1 week: +4.5% (170.69M) over 7d | 1 month: +16.9% (577.10M) over 30d
Shares outstanding: 59.89M | fund size: 3.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [CSOP Brings Hong Kong SAR-Listed Emerging AI Leaders to Malaysia with Secondary Listing of CSOP Hang Seng Pioneer Technology Index ETF](https://www.google.com/goto?url=CAESgAIBxCJF104G_T7ClJTeVNAQQ9_n_MGZkRw5jN1FGRKSxz2YeYmvQeKxuu_kk_SiJmlBnLsrwPuIi28y-KzOGE0jibOBhoLS_fUK4wKWi2_U36cwcAYUX4YVCENsa3t2dJ-a4Ory5NzJy-wkGnuL7ytjWHOsmTIbALyufyDnHSscOZOZbTPZ4wZ09C7gvN4BWPDxgoDGm2n3ganw2RFUuV6FFPt2YGY6KJYJhd9AjG11CtsO5Lfz2Bcc23AIf6ZhE4jl8HesZw1lPJgUruBVo_3bfK26H9nT2UMDO4qjvklD9e1ODTwsnVSTQAfyeCOqVUx3DLP-4Jt6YSiMwz4fZ_P5&gsessionid=wsv66v_zPZ1ACHsElCDSZfIgtkVxYbak9Xyx6XsY5R7LUONt-F5yxQ)  
  <sub>TradingView, 8 hours ago</sub>  
  HONG KONG, Dec. 7, 2026 /PRNewswire/ -- CSOP Hang Seng Pioneer Technology Index ETF (HKEX:3149.HK; Bursa Malaysia: 0843EA) has been secondarily listed on...
- [CSOP Asset Management Limited Lists ETF in Malaysia With Approx. RM212M Initial Size](https://www.tradingview.com/news/tradingview:8c333d2453ad7:0-csop-asset-management-limited-lists-etf-in-malaysia-with-approx-rm212m-initial-size/)  
  <sub>TradingView, 8 hours ago</sub>  
  CSOP Hang Seng Pioneer Technology Index ETF began secondary listing on Bursa Malaysia on Dec. 7, 2026, with an initial size of approximately RM212M,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 35.57 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 35.50 (+0.2%), 50d 35.37 (+0.6%), 200d 37.49 (-5.1%); 50d below 200d
Momentum: RSI(14) 53.3 | MACD 0.052 vs signal -0.013 (histogram 0.065)
Returns: 1d -0.3% | 5d +0.4% | 1m +1.8% | 3m -7.5%
52-week range: 33.69 - 40.63 (now 27.1% of the way up)
Volatility: ATR(14) 0.31 (0.9% of price) | annualised 20d 11.2%
Volume: 0.11x the 20-day average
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
Three-year record: -0.7% a year | beta to the market 0.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.7% above the current prices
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
Share count change: 1 week: -2.3% (-13.02M) over 7d | 1 month: -8.7% (-52.60M) over 30d
Shares outstanding: 15.60M | fund size: 555.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Asian stocks mostly lower as AI jitters linger; eyes on China trade and inflation data](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca127b1e4af6a83c1c10865b3d4e&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4679819-asian-stocks-mostly-lower-as-ai-jitters-linger-eyes-on-china-trade-and-inflation-data&c=8264423626629678783&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  Asia-Pacific equity markets traded mostly lower on Monday, tracking Friday’s pullback on Wall Street and softer U.S. equity futures as weaker-than-expected U.S. jobs data and renewed uncertainty surro ...
- [China's Technocrats Are Gone. Its Growth Machine Isn't.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca127b1e4af6a83c1c10865b3d4e&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fchinas-technocrats-are-gone-its-growth-machine-is-not-2612%2f&c=17997226601201625472&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  The first is a China fund. MCHI, FXI FXI-- or KWEB, the tickers of the main index and internet funds, is a bet on the allocation system, not on Chinese growth. The past decade is the evidence: an ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.06 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 48.14 (-2.3%), 50d 49.83 (-5.6%), 200d 54.08 (-13.0%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -0.892 vs signal -0.917 (histogram 0.025)
Returns: 1d +1.0% | 5d -1.5% | 1m -9.6% | 3m -12.8%
52-week range: 46.02 - 64.26 (now 5.7% of the way up)
Volatility: ATR(14) 0.74 (1.6% of price) | annualised 20d 21.2%
Volume: 0.30x the 20-day average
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
Three-year record: +6.5% a year | beta to the market 0.51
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
Weighted price target: +74.7% above the current prices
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
Direction: money going out (1 month)
Share count change: 1 week: -3.1% (-174.55M) over 7d | 1 month: -5.2% (-296.91M) over 30d
Shares outstanding: 114.82M | fund size: 5.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VVSMF: Less Concentration Risks Than SMH, While Owning Nvidia](https://seekingalpha.com/article/4975353-vvsmf-less-concentration-risks-than-smh-while-owning-nvidia?source=feed_all_articles)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  VanEck Semiconductor UCITS ETF offers less concentration than SMH, with Nvidia at 10.36% versus 20.2% and a 9.29x earnings multiple versus 11.6x.
- [Chip stocks fall 6% before Nvidia says its 10-Q will be late, while the average stock holds flat](https://www.quantisnow.com/articles/nvidia-late-10-q-notice-followed-dec-4-chip-selloff-that-spared-average-stock)  
  <sub>Quantisnow, 24 minutes ago</sub>  
  On Dec. 4, 2026, the VanEck Semiconductor ETF fell 6.10% and the Nasdaq 100 fund QQQ fell 2.61%, while the equal-weight S&P 500 fund RSP slipped only 0.05%.
- [The Undervalued Side Of AI Is Being Missed (NYSEARCA:XLC)](https://www.google.com/goto?url=CAESjwEBxCJF10aSw_cFRtCf9EwYE3FizleVPOID1o4gXHj-mp79UUenCw39-P8JIkttqay_4uUEVQkBlCWZwr1eNDjj2tshkPp9WVc7YPupJkY4RsLr_SKTlK1T1wehFUMvN0eDbyUZ26v-QtSFuLqJm4wgeXVPpAWzd9fnBNRstBEHnO-Xf_JhrqmCVBcu6ZAVzw&gsessionid=PfaOTU6Np9B4TrHlSJAwJggwBx-utfOBEBAJv21wn70F4SXd5xlHNg)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  State Street Communication Services Select Sector SPDR ETF offers a buy opportunity as discounted valuations and distorted earnings expectations obscure...
- [This Week's Market Watch (December 7 - December 11)](https://www.google.com/goto?url=CAESoQEBxCJF14lIRreWLZLY7YEm68GuOgNQ8U2RcfNJPdBgA2-sIk7c8vSlSXhAHqtM0-60g1biUOPBr9YHbdF_B4mzf_aKiUmA8jTy2FNYjmrMUGuGqctHaxZzEjcRfBARRojv_DY-ZQ_ShlX6PEwGUKm9GmWxBoEtfLwFC-NyB-9-Qi7nXMBDpq1WSMP0XqM7O1sg7HOQVoEJcVGvMXq6cseMcw&gsessionid=PfaOTU6Np9B4TrHlSJAwJggwBx-utfOBEBAJv21wn70F4SXd5xlHNg)  
  <sub>Moomoo, 7 hours ago</sub>  
  Can markets stabilize this week? Nvidia's disclosures test investor confidence, while the Fed and CPI shape the rate outlook. Bitcoin needs returning...
- [DRAM ETF Heads For Longest Weekly Losing Streak Since Inception, Roundhill CEO Says ‘Investor Sentiment Has Turned’](https://www.google.com/goto?url=CAESzQEBxCJF1w6JoDBwl2YZNfOG3RiW5CudGAopZ-d8xIA3v90x8XKDxcFy6l3joF9zkfnUgCJxdd1fpcoMMSrUMddkcWZR10ZUaU6AHOUW0rOwPD9PRrtjOwUrDQiJPpIKdYLxHASQ7HBVpkwrIfd9bRz2YwAXWuVMbBcCYEWU6Hx7Rhv1D2SQuSU-zpNA7VKIoN8QLX4ae9LREjOiiYyGQ12vyImFlxp-gKdgBkfsfjrvuTJAkQ-tOovq6Ad6aES5WpqtuWU1BPTp5P77mZh5&gsessionid=PfaOTU6Np9B4TrHlSJAwJggwBx-utfOBEBAJv21wn70F4SXd5xlHNg)  
  <sub>Stocktwits, 23 hours ago</sub>  
  The Roundhill Memory ETF (DRAM) was on track for its longest losing streak since inception on Thursday, even as Round Hill Investments CEO Dave Maza said...
- [Intel stock crashes 60% from its 2026 peak: will falling PC demand push it lower?](https://www.google.com/goto?url=CAESuAEBxCJF186fGNuZzTGWoOwQp1J_QginDzIWB6kBb7IWdPhkZ9I8YqMfpciqFEyl1XqMoU9VkeWgfojeozQfm15Aj5Bf227sb6BF5BHHE1_gpEjYDsHJmDx0I_6GMLqNNizfvt_4DXq0onk_svSHigJIMVcgGHPVHlZGdhLYKvp42ei7TTpWnGAKwAciYf-QKLO-K6CL4aLJYd-b6KE47vDw9d_AZk11hyU8wYucWJPFRdVowmwcyKe6&gsessionid=PfaOTU6Np9B4TrHlSJAwJggwBx-utfOBEBAJv21wn70F4SXd5xlHNg)  
  <sub>Invezz, 59 minutes ago</sub>  
  Intel stock has plunged into a bear market, falling from its year-to-date high of $142 in June to $58 today.
- [Fed Decision, Broadcom Earnings, Bitcoin's Losing Streak: 3 Charts To Watch This Week](https://www.google.com/goto?url=CAESzwEBxCJF1zNkoeaNgcm7LUm9b7FPI6_XFhZ9UIHikoW14bF8wdezDm-g5z7Owjv4gwKczdnqvD9yKbkSfsE9HCaAT63IaZS0HrCEQocqtt-TI0KvJItJqYUlKX975AdA7RhLyqblVavpiI5BnHMkiOVHKMrr67hr0AQq5e0HFWBiipLpm-8zGa_EC_gZwCjrX7PPvpjRReOpb9r7--26bDUsDOfDoRGxSJ--SW9zpyAkoMNmER7GRUEfW11rrGGObC5YqOMUI8BdgsTabA9Vsa0&gsessionid=PfaOTU6Np9B4TrHlSJAwJggwBx-utfOBEBAJv21wn70F4SXd5xlHNg)  
  <sub>Stocktwits, 3 hours ago</sub>  
  U.S. markets were mixed in premarket trading on Monday, with Dow futures higher and S&P 500 futures little changed, while Nasdaq futures slipped.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 419.48 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 457.31 (-8.3%), 50d 521.03 (-19.5%), 200d 526.99 (-20.4%); 50d below 200d
Momentum: RSI(14) 39.2 | MACD -21.173 vs signal -23.721 (histogram 2.548)
Returns: 1d -4.8% | 5d -6.6% | 1m -6.3% | 3m -26.9%
52-week range: 339.24 - 668.91 (now 24.3% of the way up)
Volatility: ATR(14) 26.79 (6.4% of price) | annualised 20d 88.8%
Volume: 0.13x the 20-day average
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
Three-year record: +41.2% a year | beta to the market 2.32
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
Weighted price target: +68.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 11.67M | fund size: 4.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Indonesia ETF (EIDO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EIDO/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest iShares MSCI Indonesia ETF (EIDO) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.66 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 30.48 (-6.0%), 50d 31.71 (-9.6%), 200d 37.74 (-24.1%); 50d below 200d
Momentum: RSI(14) 34.4 | MACD -0.829 vs signal -0.790 (histogram -0.039)
Returns: 1d -1.7% | 5d -2.3% | 1m -6.0% | 3m -29.2%
52-week range: 28.66 - 43.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.60 (2.1% of price) | annualised 20d 26.6%
Volume: 0.35x the 20-day average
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
Weighted price target: +40.1% above the current prices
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
Shares outstanding: 15.65M | fund size: 448.53M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ETFs Investing in SITE Centers Corp. Stocks](https://www.tradingview.com/symbols/OTC-SITC/etfs/)  
  <sub>TradingView, 23 hours ago</sub>  
  Explore funds investing in SITC in a single list with price, expense ratio, and more stats for an in-depth analysis of new opportunities.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 97.42 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 95.62 (+1.9%), 50d 93.41 (+4.3%), 200d 95.07 (+2.5%); 50d below 200d
Momentum: RSI(14) 61.6 | MACD 0.587 vs signal 0.473 (histogram 0.113)
Returns: 1d +0.8% | 5d +2.4% | 1m +1.2% | 3m +1.6%
52-week range: 87.00 - 100.95 (now 74.7% of the way up)
Volatility: ATR(14) 1.30 (1.3% of price) | annualised 20d 14.8%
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
Three-year record: +8.8% a year | beta to the market 0.78
Cost and size: expense ratio 0.13% | net assets 70.20B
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.59 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.5% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 370.18M | fund size: 36.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Biotech stocks open December strong — Arrowhead’s obesity bet, Lilly’s cancer test and Vanda’s FDA deadline are up next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c840ce3a42c4850d62e393d96ccd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fbiotech-stocks-open-december-strong-arrowhead-s-obesity-bet-lilly-s-cancer-test-and-vanda-s-fda-deadline-are-up-next%2far-AA2iZMGF&c=825573425356886056&mkt=en-us)  
  <sub>Stocktwits on MSN, 20h ago</sub>  
  In Arrowhead’s small trial, patients lost about 11% of their weight over 24 weeks with the combination, versus 5% on Tirzepatide alone. ・Eupraxia will report whether swallowing got easier, and Bright ...
- [Owning Viking Stock Means Owning Its Trial Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c840ce3a42c4850d62e393d96ccd&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2fowning-viking-stock-means-owning-124055888.html&c=9152569039984652280&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  If you're weighing Viking Therapeutics at about $34 a share, start with what you would actually own. The stock trades on Viking's own obesity drug and on the mood around biotech stocks, and much less ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 162.39 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 154.30 (+5.2%), 50d 153.28 (+5.9%), 200d 145.18 (+11.9%); 50d above 200d
Momentum: RSI(14) 60.1 | MACD 2.995 vs signal 1.409 (histogram 1.585)
Returns: 1d -1.3% | 5d +1.3% | 1m +9.4% | 3m +0.3%
52-week range: 118.78 - 169.55 (now 85.9% of the way up)
Volatility: ATR(14) 4.66 (2.9% of price) | annualised 20d 39.2%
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
Three-year record: +27.9% a year | beta to the market 0.87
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
Ratings by weight: buy 54.6% | hold 45.4% | sell 0.0% (mean 2.17 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -7.1% above the current prices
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
Share count change: 1 week: -5.3% (-601.19M) over 7d | 1 month: -1.3% (-141.10M) over 30d
Shares outstanding: 66.04M | fund size: 10.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [FOMC Meeting Wednesday, November CPI Release Thursday, Corporate Earnings For This Week, And Nvidia](https://seekingalpha.com/article/4975272-fomc-meeting-wednesday-november-cpi-release-thursday-corporate-earnings-this-week-nvidia?source=feed_all_articles)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  FOMC is raising the Fed funds rate 25 bps this coming Wednesday, December 9 to a range of 4-4.25% (midpoint of 4.125%), up from the current FOMC target...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.17 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 101.82 (+1.3%), 50d 99.45 (+3.7%), 200d 103.54 (-0.4%); 50d below 200d
Momentum: RSI(14) 54.7 | MACD 0.774 vs signal 0.676 (histogram 0.098)
Returns: 1d +0.2% | 5d +0.4% | 1m -0.7% | 3m +2.4%
52-week range: 92.84 - 121.36 (now 36.2% of the way up)
Volatility: ATR(14) 2.52 (2.4% of price) | annualised 20d 29.0%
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
Three-year record: +7.1% a year | beta to the market 1.24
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
Weighted price target: -1.2% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: -4.6% (-74.63M) over 7d | 1 month: +7.0% (101.37M) over 30d
Shares outstanding: 15.01M | fund size: 1.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Retail Therapy: Consumer ETFs Slip But JMIA, SG, CELH Buck The Trend — M, STLA, DKS Stocks Drag](https://www.tradingview.com/news/stocktwits:cd97d61e4094b:0-retail-therapy-consumer-etfs-slip-but-jmia-sg-celh-buck-the-trend-m-stla-dks-stocks-drag/)  
  <sub>TradingView, 6 hours ago</sub>  
  Inflation continued to cloud the consumer picture as retail ETFs ended last week slightly lower. However, Jumia Technologies (JMIA), Sweetgreen (SG) and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.35 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 51.48 (+1.7%), 50d 51.05 (+2.5%), 200d 51.17 (+2.3%); 50d below 200d
Momentum: RSI(14) 55.8 | MACD 0.180 vs signal 0.013 (histogram 0.167)
Returns: 1d -0.5% | 5d +1.0% | 1m +0.0% | 3m +0.8%
52-week range: 43.39 - 53.90 (now 85.2% of the way up)
Volatility: ATR(14) 0.94 (1.8% of price) | annualised 20d 23.0%
Volume: 0.20x the 20-day average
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
Three-year record: +10.6% a year | beta to the market 0.72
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
Weighted price target: +8.2% above the current prices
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
Shares outstanding: 71.92M | fund size: 3.76B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [The Undervalued Side Of AI Is Being Missed (NYSEARCA:XLC)](https://seekingalpha.com/article/4975355-the-undervalued-side-of-ai-is-being-missed)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  State Street Communication Services Select Sector SPDR ETF offers a buy opportunity as discounted valuations and distorted earnings expectations obscure...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 110.04 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 106.94 (+2.9%), 50d 107.53 (+2.3%), 200d 111.62 (-1.4%); 50d below 200d
Momentum: RSI(14) 57.6 | MACD 0.714 vs signal 0.097 (histogram 0.617)
Returns: 1d +1.9% | 5d +0.7% | 1m +5.5% | 3m -1.3%
52-week range: 99.90 - 120.08 (now 50.2% of the way up)
Volatility: ATR(14) 2.47 (2.2% of price) | annualised 20d 27.5%
Volume: 0.15x the 20-day average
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
Three-year record: +17.3% a year | beta to the market 0.80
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
Weighted price target: +28.0% above the current prices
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
Share count change: 1 week: +1.8% (396.48M) over 7d | 1 month: -6.7% (-1.63B) over 30d
Shares outstanding: 207.16M | fund size: 22.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 63.44 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 62.38 (+1.7%), 50d 64.43 (-1.5%), 200d 60.13 (+5.5%); 50d above 200d
Momentum: RSI(14) 51.4 | MACD -0.486 vs signal -0.800 (histogram 0.314)
Returns: 1d +0.8% | 5d +2.0% | 1m +2.9% | 3m -2.1%
52-week range: 43.81 - 70.02 (now 74.9% of the way up)
Volatility: ATR(14) 1.31 (2.1% of price) | annualised 20d 20.7%
Volume: 0.18x the 20-day average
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
Three-year record: +17.8% a year | beta to the market -0.04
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
Weighted price target: +13.0% above the current prices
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
Shares outstanding: 186.42M | fund size: 11.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 504: <html>
<head><title>504 Gateway Time-out</title></head>
<body>
<center><h1>504 Gateway Time-out</h1></center>
</body>
</html>
 (Bing's feed, direct: 4 headline(s), none naming XLE)

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [From CBOE's 14% rally to COIN's 35% rout: November's financial gainers and detractors](https://www.tradingview.com/news/seekingalpha:1cbe0a906094b:0-from-cboe-s-14-rally-to-coin-s-35-rout-november-s-financial-gainers-and-detractors/)  
  <sub>TradingView, 19 hours ago</sub>  
  The State Street Financial Select Sector SPDR ETF AMEX:XLF showed relative resilience in November, falling 1.20% compared with a 2.61% decline in the S&P...
- [XLF Jan 2028 57.000 call (XLF280121C00057000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLF280121C00057000/)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Find the latest XLF Jan 2028 57.000 call (XLF280121C00057000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.72 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 56.99 (-0.5%), 50d 56.07 (+1.2%), 200d 54.21 (+4.6%); 50d above 200d
Momentum: RSI(14) 50.3 | MACD 0.016 vs signal 0.065 (histogram -0.049)
Returns: 1d +0.5% | 5d -0.3% | 1m -1.3% | 3m -1.0%
52-week range: 47.81 - 59.20 (now 78.3% of the way up)
Volatility: ATR(14) 0.91 (1.6% of price) | annualised 20d 17.7%
Volume: 0.11x the 20-day average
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
Weighted price target: +8.5% above the current prices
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
Shares outstanding: 883.44M | fund size: 50.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [BTIG: Sell the Strength as Semiconductors Flash a Death Cross and Hyperscaler Credit Spreads Widen](https://thedarksideoftheboom.substack.com/p/btig-sell-the-strength-as-semiconductors)  
  <sub>The Dark Side Of The Boom, 9 hours ago</sub>  
  BTIG's latest technical work suggests the equity rebound remains a countertrend recovery rather than confirmation that the broader correction has ended.
- [Tech sector extends losses in November as chip stocks tumble (XLK:NYSEARCA)](https://seekingalpha.com/news/4679573-tech-sector-extends-losses-in-november-as-chip-stocks-tumble)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The technology sector (XLK) slipped nearly 9.84% in November, extending a broader tech correction that began in October, amid Nvidia's (NVDA) leadership...
- [12/07/2026 Trading Recap and Outlook](https://www.google.com/goto?url=CAESUwHEIkXXvf2wImCw6CQPqEtaCMHdWOtchMGkVnaTitOongBj3fFhwmizLOdtu_lq8l4E_n-lWqRC34SpX1LFog6dUVVz8ND3aMH6_EvaIuUDAKBu&gsessionid=OPE3itM-AQwp0EtXtPWZXS83-BX8HJzgwCUA5aj8gsAruZfnhCzP0w)  
  <sub>Howl.Link, 2 hours ago</sub>  
  Commodities were still our main trading focus last week. When GC first touched 3,800, we took profits to lock in our gains and stay clear of the volatility...
- [DRAM ETF Heads For Longest Weekly Losing Streak Since Inception, Roundhill CEO Says ‘Investor Sentiment Has Turned’](https://www.google.com/goto?url=CAESzQEBxCJF14WHBhl5iknzyDvc7s2vfvqIfhpQkRedHt0Deb-PDmSAZbCD0oWEBsjhAW12XfTgsRi6xWUAkWVDgd8OYvZUGk8aOm48lGt6cFXvEwNSUp55OTWbA-iRYAMgSrPAzUotuO6cBaPYzlrLudhdXcrkaBdddtYZOBttZwbXvOzN98J4S1Z-Jy1oX2aiAqWSxsC6LFvho6oM3BToFwP-zWioYxlWlhioxMefxwS3g-ryjbgHMwZFbtfPUHxHNUTZDzksnfaSWVi6RRMy&gsessionid=OPE3itM-AQwp0EtXtPWZXS83-BX8HJzgwCUA5aj8gsAruZfnhCzP0w)  
  <sub>Stocktwits, 23 hours ago</sub>  
  The Roundhill Memory ETF (DRAM) was on track for its longest losing streak since inception on Thursday, even as Round Hill Investments CEO Dave Maza said...
- [Automatic Data Processing (ADP) Sees $25.7 Million in Net ETF Buying on Dec. 3](https://www.google.com/goto?url=CAESrAEBxCJF19GB3xiAGrcEgQcl5qdm8h9SQ9PQPmB3GtTcSByEUg6F3d0DrMLs7_Y1PuZBHWDkxorFDuWJg0MlBxpbUCly2WJYSb0B0nM3AR2KZ1rtBUm9lASQOCbsnp1IuZ8DLTscD5wLWXdMLEWUQkn3PEGkHe6WQP-lZ0S-9CxnrzxjMEWK9iJeIe2lRNjgA2-H6LHRIjX57PWaddoS-tPfsF6PSYuktUUrT0VG&gsessionid=OPE3itM-AQwp0EtXtPWZXS83-BX8HJzgwCUA5aj8gsAruZfnhCzP0w)  
  <sub>GuruFocus, 2 hours ago</sub>  
  In Thursday's session, 51 ETFs were buying Automatic Data Processing (ADP) shares versus 13 selling, producing a net inflow of $25.7 million by dollar…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 168.21 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 166.56 (+1.0%), 50d 167.44 (+0.5%), 200d 172.95 (-2.7%); 50d below 200d
Momentum: RSI(14) 51.8 | MACD 0.545 vs signal -0.310 (histogram 0.855)
Returns: 1d -1.4% | 5d +0.8% | 1m +3.5% | 3m -3.6%
52-week range: 153.26 - 186.51 (now 45.0% of the way up)
Volatility: ATR(14) 3.31 (2.0% of price) | annualised 20d 28.4%
Volume: 0.19x the 20-day average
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
Three-year record: +17.8% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.75 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.0% above the current prices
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
Shares outstanding: 136.63M | fund size: 22.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Tech sector extends losses in November as chip stocks tumble (XLK:NYSEARCA)](https://seekingalpha.com/news/4679573-tech-sector-extends-losses-in-november-as-chip-stocks-tumble)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The technology sector (XLK) slipped nearly 9.84% in November, extending a broader tech correction that began in October, amid Nvidia's (NVDA) leadership...
- [DRAM ETF Heads For Longest Weekly Losing Streak Since Inception, Roundhill CEO Says ‘Investor Sentiment Has Turned’](https://stocktwits.com/news-articles/markets/equity/dram-etf-record-weekly-losing-streak-roundhill-ceo-investor-sentiment-has-turned/cZxhcl7RBrQ)  
  <sub>Stocktwits, 23 hours ago</sub>  
  The Roundhill Memory ETF (DRAM) was on track for its longest losing streak since inception on Thursday, even as Round Hill Investments CEO Dave Maza said...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 156.97 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 163.57 (-4.0%), 50d 178.51 (-12.1%), 200d 172.31 (-8.9%); 50d above 200d
Momentum: RSI(14) 40.3 | MACD -4.641 vs signal -5.471 (histogram 0.830)
Returns: 1d -2.4% | 5d -3.0% | 1m -3.3% | 3m -16.4%
52-week range: 127.50 - 202.00 (now 39.6% of the way up)
Volatility: ATR(14) 6.05 (3.9% of price) | annualised 20d 54.9%
Volume: 0.11x the 20-day average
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
Three-year record: +21.4% a year | beta to the market 1.64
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
Weighted price target: +41.1% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 272.06M | fund size: 42.70B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Clorox Company is the top gainer among consumer staples in November; Philip Morris is biggest drag](https://www.google.com/goto?url=CAES4AEBxCJF13DnhV7VyTa1q_uReHzTmMVqe56nBLD_VJLenDzRmKugOtib9nX2OiB-Bz8F0tiMTM3q8xqUIqMfNnXqHO3vDQme9Dx379T-_ttBBD_juvtOPa0UvGWP-Gsw4oz-b9WR_u-OV-3R9eFBTVedTM4Lsl2Vr9keqIyhNioSq4AsVeKBei4fNFwidOb6typapah8Ul-QIPd-zsSma-tLFQcmwRu1zWeK1zGhyFRVqJzQE_X-6WpPwlQsHmBqKclCD0ZVoKfLvtJ-3AF4LYCnRFMAhvWEVH4y7a-BcTdOdQ&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>TradingView, 23 hours ago</sub>  
  The State Street Consumer Staples Select Sector SPDR ETF AMEX:XLP gained 2% in November, compared to S&P 500's 2.61% decline. The sector's modest gains last...
- [CHART OF THE DAY: Long Healthcare $XLV and Staples $XLP vs. Short Tech $XLK Is Pure Alpha](https://app.hedgeye.com/insights/190704-chart-of-the-day-if-you-re-long-healthcare-xlv-and-staples-xlp-vs?type=macro%2Cmarket-insights)  
  <sub>Hedgeye, 2 hours ago</sub>  
  Below is the "Chart of the Day" from today's Early Look written by Keith McCullough.
- [Retail Therapy: Consumer ETFs Slip But JMIA, SG, CELH Buck The Trend — M, STLA, DKS Stocks Drag](https://www.google.com/goto?url=CAESnQEBxCJF12xGsqFFlTI_JMx7MLnx0Fl3ftTs_Kn0GFHuqc5gxd7bSQoHiK0cr_04j200kmUnf1ZuQ6z42nIzbKDIB-8WMtLDJINWD3mkEeiblPg7jv1Q7PoR91jq1dQu8xRRPzDpY2nYJO3k6CZkdbIIKtnRXgPKeybT9t7AGfcS_2U2GjmI_Tcek7hLeVN3O1ubyN5xrOLT3XXJ-Arr&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  Inflation continued to cloud the consumer picture as retail ETFs ended last week slightly lower. However, Jumia Technologies (JMIA), Sweetgreen (SG) and...
- [Vanguard MSCI International Small Companies Index ETF (VISM.AX) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXcWm_okGeMdXMxXLDEum405L-hNt9lZq4_Jv7K2xLUpRlczOYd65uPDxgLDH1ptGp2Rs8brC92wwpUTN1_aIJYBW7Oh6c0SCr7ea9zVfbfbXZ2VtbofeJ-edTuRlKB3FUxS9s3Ke5nFu4ohR7Vg&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Vanguard MSCI International Small Companies Index ETF (VISM.AX). 77.83 +0.33 (+0.43%). At close: 15:55:33 GMT+11. Historical seasonality.
- [OSSIAM SHILLER BARCLAYS CAPE US (CAPUM.XC) Seasonal returns chart](https://www.google.com/goto?url=CAEScwHEIkXXTTR-MgLY_xn9l1EAz9MiaugIYQonR4NP6FBJ5cR3J2GaF7Jn0TvBEenN6LyiTdy0OB5cCjpSXPKg6EDQsef5ne3NW8j3zqxzLKgRCg1Roy0s82zVtOptBJA86PlkU5RreP45frwTo4NiL3H60uk&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  OSSIAM SHILLER BARCLAYS CAPE US (CAPUM.XC) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [META_TITLE_QUOTE](https://www.google.com/goto?url=CAEScgHEIkXXuzFk6FA1wlU-k7vBmrR83HxAXDPelz4_gWRAUAWNdqSga5c-Wxhhjd6zc9M6kXwncQ0EeabX-LLQZKWGe6o9k1Y65DzkN4wxB_6OsKBjRIKj2t4F8Jox-k5zQTGa1IJyF9Lje184MIISmn7lug&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>Yahoo Finance UK, 22 hours ago</sub>  
  Hamburg - Delayed Quote • EUR. HAC Quant MEGATRENDS dynamisch global (ANTX.HM). 35.16 +0.14 (+0.39%). MARKET_TIME_NOTICE_CLOSED_SHORT.
- [NORTHLAND SECURITIES, INC.'s State Street Consumer Staples Select Sector SPDR ETF(XLP) Holding History](https://www.google.com/goto?url=CAEShgEBxCJF14M0S121Ws5hw_uEDXqTnEHoyo9Jd6cyEszgtnVYZTrxzHbHFI6BxxEhM9UKBPkenc7CU3NkTGq48hzeHXReCMWWiCIDky6UzEer9lofLjvWwNcGZH3PC6HL4jLHMGglKAOAwHC8NGjT4Pm5YnwSVLzHzaW6KmNzHHpxv7hlK878MA&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>GuruFocus, 9 hours ago</sub>  
  State Street Consumer Staples Select Sector SPDR ETF(XLP) Buys and Sells Made by NORTHLAND SECURITIES, INC.. Latest and Historical Data and Chart.
- [Clorox Leads November Consumer Staples Gains as Philip Morris Falls](https://www.google.com/goto?url=CAESaQHEIkXXtCfH4Y0BS_8-t7ESImwcl7D66KGtl6EaYm9zcgf7-P2IbmrsedQPCliqp0gGVRUNY-hWBPPxIJWq74GxdkidwISg7gZ_fRSjPGm_4N4tsSLn-wMeTb3oo_1hadePUm7y6uLJZQ&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>www.tokenpost.com, 23 hours ago</sub>  
  Clorox rose 25.92% while Philip Morris fell 12.25%. The sector ETF gained 2% as the S&P 500 declined 2.61%.
- [ETFs Are Buying Mondelez (MDLZ) on Dec. 3](https://www.google.com/goto?url=CAESiAEBxCJF10pHr5XVXN2zJ8jgOaxxQJX2DXqVoGTGAx_jwfpj74YsEjGvNcI3_AL0viTpdnTkCQPwqK2kq3B1ao8eAV_GNI1NS6BEH5t29qKGq_QR4G-3a3m8pi5uWZXURd54Y9MQl8yWoqJGFLSRwWmnBTgtVPuh6vZuPjuXY8imp0SqLRpLDSlZ&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>GuruFocus, 2 hours ago</sub>  
  ETF flows turned positive for Mondelez on last Thursday, snapping a two-day run of net selling. ETFs bought a net $30.3 million of the stock, with 49…
- [ETFs Bought $26.8 Million of Monster Beverage (MNST) on Dec. 3](https://www.google.com/goto?url=CAESmwEBxCJF1_q4BKOqv1f50MPi8U0vrO5xKNGXdgp95Vmg8s_NwLWoQemUYSmgAgS7iglYmkLqU1yLls9R7uv8vzIx76XBsdVZfbYs_lFrMCxRbFHUb7HNnPAZFC3xjv0pYhV94AkpZmdgaVm_PHVM5sOnp1weq45NdbLiV0AUZcBQnc7ynziGZMW2uWrwbdgPG1wZLF7_necJFv5Ewg&gsessionid=8Gi9XPZuW0rHd7YYVB0YG06ppmcTqsnZ4i2jIGiz53gqySIn4IC91w)  
  <sub>GuruFocus, 2 hours ago</sub>  
  ETF flows turned positive for Monster Beverage (MNST) last Thursday, ending a two-day streak of net selling. ETFs bought a net $26.8 million of the stock…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 93.39 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 91.53 (+2.0%), 50d 88.19 (+5.9%), 200d 85.21 (+9.6%); 50d above 200d
Momentum: RSI(14) 62.7 | MACD 1.019 vs signal 1.067 (histogram -0.048)
Returns: 1d +0.8% | 5d +2.4% | 1m +2.3% | 3m +11.2%
52-week range: 76.62 - 93.39 (now 100.0% of the way up)
Volatility: ATR(14) 1.44 (1.5% of price) | annualised 20d 14.7%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.76 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.1% above the current prices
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
Shares outstanding: 210.17M | fund size: 19.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the Invesco S&P 500 equal weight utilities ETF (RSPU)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16c8e17f28472cbdd2dc39d40aa58f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-invesco-s-p-500-equal-weight-utilities-etf-rspu%2far-AA2j2pqN&c=16983281316242899430&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 13h ago</sub>  
  Launched on November 1, 2006, the Invesco S&P 500 Equal Weight Utilities ETF (RSPU) is a passively managed exchange traded fund designed to provide a broad exposure to the Utilities - Broad segment of ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.35 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 43.77 (+1.3%), 50d 42.59 (+4.1%), 200d 44.27 (+0.2%); 50d below 200d
Momentum: RSI(14) 61.2 | MACD 0.414 vs signal 0.367 (histogram 0.046)
Returns: 1d -0.1% | 5d +1.8% | 1m +2.4% | 3m +2.1%
52-week range: 39.25 - 47.73 (now 60.1% of the way up)
Volatility: ATR(14) 0.56 (1.3% of price) | annualised 20d 12.9%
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
Three-year record: +15.3% a year | beta to the market 0.31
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
Weighted price target: +10.1% above the current prices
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
Shares outstanding: 163.27M | fund size: 7.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [CHART OF THE DAY: Long Healthcare $XLV and Staples $XLP vs. Short Tech $XLK Is Pure Alpha](https://www.google.com/goto?url=CAESwwEBxCJF19xpuXODn0xDe1QNrGyhz3CDwwZ38yFgAQaKaT1YHDba8HugW33co0l5QNm9TY4mXgxfxUsLclNNV6uk_bHJNeLIrRDunK5PODtZIpUN8zOOldejT0puiFNbNjHg92KFN4ZqybbntDX970_obUpdEN6toGzQYlYWQvG7078aN04Hpt8guByjbh2-30_03aMxkFgfNg8OafBnqi7bKzcHyXM5uUhAQZde2nCBcddn3J3TD0hiWcgM1reLerGZ3M0&gsessionid=xrEqzVcDX48UxxkTHIyi07zDCgp5HVl-bu4aCRBay8hQyEN_mPADJg)  
  <sub>Hedgeye, 2 hours ago</sub>  
  Below is the "Chart of the Day" from today's Early Look written by Keith McCullough.
- [The CIO at $1.6 trillion TIAA shares 4 top market opportunities to capitalize on in 2027](https://www.businessinsider.com/top-investing-opportunities-for-2027-stocks-tiaa-cio-2026-12)  
  <sub>Business Insider, 5 hours ago</sub>  
  TIAA CIO Neel Mukherjee recently shared with Business Insider the top opportunities he sees heading into 2027.
- [Biotech Stocks Open December Strong — Arrowhead’s Obesity Bet, Lilly’s Cancer Test And Vanda’s FDA Deadline Are Up Next](https://www.google.com/goto?url=CAES7gEBxCJF1zwD0h8c-VtqlKjvf1not4RQmvCB-gUHncT4znszkBzEPr7N96f6zzdu6MP63bpOfcnAgx4z5WFxA2MufSkHxgeXIdorsVoZIgiRmjsZhA0cmXpJvHvclo58hhl3CNRwM2dVDcisrkiVJIiDQcHAGb-vHD0rmjuQcCwH2CobtQp6eBFn-4NIZQp_38GyAsRz9TUuwL0P5aeKhZCg9QkpUZ0uDmovMrxFoi5YlIzAxXOx9H9I_PWlN2843nVqYwbKTYwIDwET_ib7L4TTjWWpPRfX96UP0c7BdUUQ_uMgJKiN8de6LiXi0eje&gsessionid=xrEqzVcDX48UxxkTHIyi07zDCgp5HVl-bu4aCRBay8hQyEN_mPADJg)  
  <sub>TradingView, 12 hours ago</sub>  
  Biotech stocks opened December ahead of the broader market. Now Arrowhead will explain how its experimental drug helped patients lose more weight on Eli...
- [HSBC Bloomberg Global ESG Aggregate 1-3 Year Bond UCITS ETF USD Acc (HAGG.L) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXfBeqNIdQpZpKiKpwwfKHAWSFuj1NSsLdTh7lWGsKJOdjNkjAYOF2PLxs0JHZ4DL12btcl-mC6-A1BU-0RCxilCcazthBJPMKvcOYb5VsziPHuOQXSY-8ugL60uOqbFDRTJDGcxAKnAxylajxxQ&gsessionid=xrEqzVcDX48UxxkTHIyi07zDCgp5HVl-bu4aCRBay8hQyEN_mPADJg)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  HSBC Bloomberg Global ESG Aggregate 1-3 Year Bond UCITS ETF USD Acc (HAGG.L) seasonal returns chart provides the mean and median returns by month to inform...
- [Biotech ETFs Beat The Broader Market: ARWR, LLY, VNDA, And Two More Stock Catalysts To Watch This Week](https://www.google.com/goto?url=CAES2wEBxCJF113-TgEy-ePHDTS3XbrjxGV-s0Yv1mk37NO2aHHnua_nr-W7_xS_geEYSEMTo1VRgke8t_fXFKPwRTlumlMM3IcMsAVCyuj0_4LHAAKKk05wJNwlkb3h9gqDO05IyfWKP1Js-mPX9z-GngW94xUK2t880qwpqZwvGqwiVqyEiRMzOwBPkzr3rn1QwTgBxdqpfsczC1dI7wVp4mFLM4fbHJ-7A2kFSq1z2AlmXNDE2F-RqcQsuY0OZ-gXcv-n7rCNeWmPPdx3K9FPMsDB3ou_yCN31Xh2gcg&gsessionid=xrEqzVcDX48UxxkTHIyi07zDCgp5HVl-bu4aCRBay8hQyEN_mPADJg)  
  <sub>Stocktwits, 12 hours ago</sub>  
  J&J will outline its growth plans, and Sanofi will update investors after agreeing to buy Insmed for $41 billion.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 185.82 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 184.28 (+0.8%), 50d 179.40 (+3.6%), 200d 162.20 (+14.6%); 50d above 200d
Momentum: RSI(14) 56.4 | MACD 0.920 vs signal 1.048 (histogram -0.128)
Returns: 1d +0.2% | 5d +1.4% | 1m +0.5% | 3m +11.2%
52-week range: 142.84 - 189.66 (now 91.8% of the way up)
Volatility: ATR(14) 3.36 (1.8% of price) | annualised 20d 21.3%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 197.42M | fund size: 36.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Retail Therapy: Consumer ETFs Slip But JMIA, SG, CELH Buck The Trend — M, STLA, DKS Stocks Drag](https://finance.yahoo.com/markets/stocks/articles/retail-therapy-consumer-etfs-slip-091805077.html)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  Inflation continued to cloud the consumer picture as retail ETFs ended last week slightly lower. However, Jumia Technologies (JMIA), Sweetgreen (SG) and...
- [ETFs Are Net Sellers of TJX (TJX) on Dec. 3](https://www.google.com/goto?url=CAESiwEBxCJF156rTQ57TzZrY-9mdCcyo5qiX3enrFlB5VbUAY67zKfNQT2d-lXU4CtObVH4k-3AHxVWVwLMeGRXHmfNU96Thzm2HEbdKf_DQV52uYsE4aHqYhRzn5C2N3Iq5jwetlhDT3gVn9RPPXyw5uTUprQ2m8Et2yVp_14j3qNIhQbMIGhLxxox5GT6&gsessionid=-MgYXVXTpSeO-OIzHzhmLiYiZQhZwVnZhQmsk2_wSDOrAkzCN1Ilzw)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETFs sold a net $42.4 million of TJX Cos. (TJX) on Thursday, as 13 funds trimmed positions against 49 that added shares. More ETFs traded the other way…
- [ETFs Are Net Sellers of Tesla (TSLA) on Thursday](https://www.google.com/goto?url=CAESkQEBxCJF1xWHMHSpZ32z-RO_Qax1dOjFyA4LgsQMg8ZaZqMjDOAlAPRVA8Lw0d8MHhd_Uc02tt8hrZlV5vUATQIp9XvPl0oZnMBCfqa1NCtQ8Zzh0l1MjVEclKYRfbOetYxg5SxU-fwOpHpJsEEL_1jJeBKarlh96upWapnYfz3aFzbuAypKpHVYPCfOb_dOQXnH&gsessionid=-MgYXVXTpSeO-OIzHzhmLiYiZQhZwVnZhQmsk2_wSDOrAkzCN1Ilzw)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETF flows have leaned toward selling Tesla for three straight sessions, and Thursday's session extended that run with a net $58.1 million sold. More funds…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.75 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 119.00 (-1.0%), 50d 115.78 (+1.7%), 200d 115.46 (+2.0%); 50d above 200d
Momentum: RSI(14) 48.8 | MACD 0.931 vs signal 1.001 (histogram -0.070)
Returns: 1d -1.8% | 5d -2.1% | 1m +0.1% | 3m +3.3%
52-week range: 105.66 - 124.52 (now 64.1% of the way up)
Volatility: ATR(14) 2.45 (2.1% of price) | annualised 20d 27.6%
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
Three-year record: +13.0% a year | beta to the market 0.97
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.0% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 120.25M | fund size: 14.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [These were the Nvidia dip buyers](https://www.axios.com/2026/12/07/schwab-retail-investors-november)  
  <sub>Axios, 2 hours ago</sub>  
  Doubts about the durability of the AI boom rattled investors last month. Yet many retail investors put their money into heavily sold stocks like Anthropic,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.82 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 10.91 (-0.7%), 50d 11.45 (-5.5%), 200d 10.42 (+3.9%); 50d above 200d
Momentum: RSI(14) 43.7 | MACD -0.118 vs signal -0.155 (histogram 0.037)
Returns: 1d -1.0% | 5d -4.0% | 1m -3.0% | 3m -5.9%
52-week range: 9.02 - 12.47 (now 52.3% of the way up)
Volatility: ATR(14) 0.21 (2.0% of price) | annualised 20d 31.3%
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
Cost of holding this fund instead of sugar itself: -7.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -5.9%, commodity -1.0%, gap -4.9% | 6 months: fund +12.3%, commodity +26.9%, gap -14.6% | 12 months: fund +12.6%, commodity +20.4%, gap -7.8%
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
Share count change: 1 week: -33.0% (-19.04M) over 7d | 1 month: -25.5% (-13.23M) over 30d
Shares outstanding: 3.57M | fund size: 38.68M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bayer CropScience H1 PBT rises 15% despite revenue decline](https://www.multibagg.ai/market-pulse/articles/bayer-cropscience-h1-profit-rise-ppt-cmxd3hc7m000a2nnkho1p4j2w)  
  <sub>Multibagg AI, 5 hours ago</sub>  
  Bayer CropScience lifted H1 FY 2026-27 PBT 15% to Rs 613.50 crore while revenue declined 11% to Rs 3085.70 crore.
- [Bayer CropScience H1 revenue drops 11% amid monsoon deficit](https://www.multibagg.ai/market-pulse/articles/bayer-cropscience-h1-monsoon-impact-ppt-cmxd3h9c700092nnkeh22oj3j)  
  <sub>Multibagg AI, 5 hours ago</sub>  
  Bayer CropScience reported H1 FY 2026-27 revenue of Rs 3085.70 crore, down 11%, as a 12.6% monsoon deficit disrupted crop-protection demand.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.35 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 17.23 (+0.7%), 50d 17.80 (-2.5%), 200d 18.16 (-4.5%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -0.082 vs signal -0.167 (histogram 0.085)
Returns: 1d -0.1% | 5d +0.5% | 1m +1.2% | 3m -13.1%
52-week range: 16.47 - 20.29 (now 23.0% of the way up)
Volatility: ATR(14) 0.24 (1.4% of price) | annualised 20d 16.1%
Volume: 0.18x the 20-day average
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
Cost of holding this fund instead of corn itself: -7.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -13.1%, commodity -10.2%, gap -2.9% | 6 months: fund +1.9%, commodity +9.6%, gap -7.6% | 12 months: fund -3.0%, commodity +4.8%, gap -7.8%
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
Share count change: 1 week: +23.5% (25.30M) over 7d | 1 month: +1.4% (1.86M) over 30d
Shares outstanding: 7.67M | fund size: 133.14M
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.04 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 34.63 (-4.6%), 50d 37.53 (-12.0%), 200d 37.79 (-12.6%); 50d below 200d
Momentum: RSI(14) 33.3 | MACD -1.355 vs signal -1.437 (histogram 0.082)
Returns: 1d -1.5% | 5d +0.2% | 1m -11.6% | 3m -18.6%
52-week range: 32.35 - 41.43 (now 7.6% of the way up)
Volatility: ATR(14) 0.77 (2.3% of price) | annualised 20d 31.5%
Volume: 0.16x the 20-day average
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
Cost of holding this fund instead of copper itself: -4.7% a year -- a steady drag
Measured: 3 months: fund -18.6%, commodity -17.3%, gap -1.3% | 6 months: fund -14.3%, commodity -12.0%, gap -2.3% | 12 months: fund +0.6%, commodity +5.3%, gap -4.7%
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
Share count change: 1 week: -30.4% (-207.33M) over 7d | 1 month: -22.4% (-137.06M) over 30d
Shares outstanding: 14.37M | fund size: 474.64M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Time To Start Adding SGDJ Off Its Lows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4975350-time-to-start-adding-sgdj-off-its-lows&c=17642872361470636251&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  The bull case for SGDJ: the junior gold and silver miners ETF beat GLD, SLV, GDXJ and SILJ year to date, with a 9.17% yield and potential 2027 recovery.
- [Gold price outlook: GLD inflows rise ahead of CPI as Trump urges rate cuts](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-price-outlook-gld-inflows-rise-ahead-of-cpi-as-trump-urges-rate-cuts%2far-AA2iZ27V&c=6049988909734268072&mkt=en-us)  
  <sub>Benzinga on MSN, 27h ago</sub>  
  Gold price has bounced back in the past few days, moving from this month’s low of $3,434 to the current $3,794. This rebound accelerated after the US published a weak non-farm payrolls (NFP) report.
- [Gold and Silver Have Beaten Stocks Over the Past 5 Years. Is It Time to Buy the Dip?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f06%2fgold-and-silver-have-beaten-stocks-over-the-past-5-years-is-it-time-to-buy-the-dip%2f&c=14793594193304565467&mkt=en-us)  
  <sub>The Motley Fool, 29h ago</sub>  
  Gold and silver have plunged from their record highs, yet both have still outperformed the S&P 500 over the past five years. Is the recent sell-off a buying opportunity?
- [Gold: The Next Big Squeeze](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4975371-gold-the-next-big-squeeze&c=1695829969390757528&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  The bull case for gold: a nearly 35% correction from January highs, sustained central bank buying, and potential CTA short covering could fuel a rally.
- [Gold Climbs for Fourth Session as Traders Bet on Slower Fed Hikes Before Year-End Meeting](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2ffinance.biggo.com%2fnews%2fc9a4762a-fa59-49ae-83a6-cc8449a76738&c=5712220159918051447&mkt=en-us)  
  <sub>finance.biggo, 17h ago</sub>  
  Gold rose for a fourth consecutive session, with spot bullion up as much as 0.6% to about $3,819.56 an ounce after gaining nearly 4% last week.
- [Gold and Silver Prices Drop Ahead of Fed's Final 2026 Rate Decision](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fgold-and-silver-prices-drop-ahead-of-fed-s-final-2026-rate-decision&c=14397605417193903874&mkt=en-us)  
  <sub>kucoin, 11h ago</sub>  
  Gold declined more than 1% to $3,755 per troy ounce overnight on Sunday. Silver fell to $45.871 per ounce. The declines continued ahead of the Federal Reserve's ...
- [Why Gold Is Rising Into a Fed Rate Hike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca56937243a793aa7c5b4150f76d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fwhy-gold-is-rising-into-a-fed-rate-hike-2612%2f&c=3014781870582239641&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  The gold/silver ratio is the cleanest internal check on a gold move, because both metals share monetary demand while silver also carries an industrial one. On Friday the ratio closed at 82.1, up from ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 346.20 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 344.17 (+0.6%), 50d 362.89 (-4.6%), 200d 399.60 (-13.4%); 50d below 200d
Momentum: RSI(14) 48.1 | MACD -7.440 vs signal -9.768 (histogram 2.329)
Returns: 1d -0.2% | 5d +4.2% | 1m -7.8% | 3m -13.4%
52-week range: 322.87 - 495.90 (now 13.5% of the way up)
Volatility: ATR(14) 7.49 (2.2% of price) | annualised 20d 31.3%
Volume: 0.16x the 20-day average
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
Measured: 3 months: fund -13.4%, commodity -14.4%, gap +1.0% | 6 months: fund -12.9%, commodity -12.9%, gap +0.0% | 12 months: fund -10.6%, commodity -10.4%, gap -0.2%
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
Shares outstanding: 260.30M | fund size: 90.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Time To Start Adding SGDJ Off Its Lows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca5bc5a84360bc6851ac91c6e7fc&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4975350-time-to-start-adding-sgdj-off-its-lows&c=17642872361470636251&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  The bull case for SGDJ: the junior gold and silver miners ETF beat GLD, SLV, GDXJ and SILJ year to date, with a 9.17% yield and potential 2027 recovery.
- [Gold and Silver Have Beaten Stocks Over the Past 5 Years. Is It Time to Buy the Dip?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca5bc5a84360bc6851ac91c6e7fc&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f06%2fgold-and-silver-have-beaten-stocks-over-the-past-5-years-is-it-time-to-buy-the-dip%2f&c=14793594193304565467&mkt=en-us)  
  <sub>The Motley Fool, 29h ago</sub>  
  Gold and silver have plunged from their record highs, yet both have still outperformed the S&P 500 over the past five years. Is the recent sell-off a buying opportunity?
- [Gold, silver crash before Fed meeting: Peter Schiff says 'If all the air is coming out of the Bitcoin bubble...'](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca5bc5a84360bc6851ac91c6e7fc&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgold-silver-crash-before-fed-meeting-peter-schiff-says-if-all-the-air-is-coming-out-of-the-bitcoin-bubble%2far-AA2j0ryw&c=1654999336762569924&mkt=en-us)  
  <sub>Benzinga on MSN, 19h ago</sub>  
  Gold and silver prices extended their decline heading into a crucial week for the U.S. economy, with the Federal Reserve set to announce its last rate decision of 2026. Gold, Silver Prices See Red ...
- [Gold and Silver Prices Drop Ahead of Fed's Final 2026 Rate Decision](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca5bc5a84360bc6851ac91c6e7fc&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fgold-and-silver-prices-drop-ahead-of-fed-s-final-2026-rate-decision&c=14397605417193903874&mkt=en-us)  
  <sub>kucoin, 11h ago</sub>  
  Gold declined more than 1% to $3,755 per troy ounce overnight on Sunday. Silver fell to $45.871 per ounce. The declines continued ahead of the Federal Reserve's ...
- [Why Gold Is Rising Into a Fed Rate Hike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca5bc5a84360bc6851ac91c6e7fc&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fwhy-gold-is-rising-into-a-fed-rate-hike-2612%2f&c=3014781870582239641&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  The gold/silver ratio is the cleanest internal check on a gold move, because both metals share monetary demand while silver also carries an industrial one. On Friday the ratio closed at 82.1, up from ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.92 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 41.37 (-1.1%), 50d 47.21 (-13.3%), 200d 59.46 (-31.2%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD -2.052 vs signal -2.661 (histogram 0.609)
Returns: 1d -1.9% | 5d +5.5% | 1m -12.8% | 3m -31.1%
52-week range: 36.84 - 105.60 (now 5.9% of the way up)
Volatility: ATR(14) 1.69 (4.1% of price) | annualised 20d 56.1%
Volume: 0.18x the 20-day average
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
Cost of holding this fund instead of silver itself: -0.7% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -31.1%, commodity -31.6%, gap +0.5% | 6 months: fund -33.5%, commodity -33.7%, gap +0.2% | 12 months: fund -20.9%, commodity -20.2%, gap -0.7%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 341.45M | fund size: 13.97B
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
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.25 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 25.98 (+1.0%), 50d 26.44 (-0.7%), 200d 25.51 (+2.9%); 50d above 200d
Momentum: RSI(14) 51.5 | MACD 0.039 vs signal -0.056 (histogram 0.095)
Returns: 1d -0.2% | 5d -0.4% | 1m +3.8% | 3m -5.6%
52-week range: 21.71 - 28.14 (now 70.6% of the way up)
Volatility: ATR(14) 0.29 (1.1% of price) | annualised 20d 16.5%
Volume: 0.23x the 20-day average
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
Cost of holding this fund instead of soybeans itself: 1.1% a year -- the roll has been paying this fund
Measured: 3 months: fund -5.6%, commodity -4.1%, gap -1.5% | 6 months: fund +8.8%, commodity +11.9%, gap -3.2% | 12 months: fund +12.7%, commodity +11.6%, gap +1.1%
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
Share count change: 1 week: -5.7% (-2.24M) over 7d | 1 month: -19.4% (-9.01M) over 30d
Shares outstanding: 1.42M | fund size: 37.31M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error captcha or protection page found) (Bing's feed, direct: 0 headline(s), none naming SOYB)

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.80 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 10.12 (-3.1%), 50d 10.15 (-3.4%), 200d 10.81 (-9.4%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -0.028 vs signal -0.016 (histogram -0.012)
Returns: 1d -2.0% | 5d +2.9% | 1m +5.7% | 3m -6.3%
52-week range: 9.00 - 16.90 (now 10.1% of the way up)
Volatility: ATR(14) 0.44 (4.5% of price) | annualised 20d 62.8%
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
Cost of holding this fund instead of natural gas itself: -6.5% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.3%, commodity +20.0%, gap -26.3% | 6 months: fund -13.8%, commodity +11.2%, gap -25.0% | 12 months: fund -37.4%, commodity -30.9%, gap -6.5%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 12.08M | fund size: 118.43M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 10 headline(s), none naming UNG)

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 138.66 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 140.08 (-1.0%), 50d 148.95 (-6.9%), 200d 132.24 (+4.9%); 50d above 200d
Momentum: RSI(14) 43.8 | MACD -2.871 vs signal -3.378 (histogram 0.507)
Returns: 1d +0.1% | 5d +0.9% | 1m -6.4% | 3m -5.0%
52-week range: 66.17 - 169.53 (now 70.1% of the way up)
Volatility: ATR(14) 4.62 (3.3% of price) | annualised 20d 40.3%
Volume: 0.16x the 20-day average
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 119.10M | fund size: 16.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wheat slips towards multi-month lows on ample supply, strong dollar](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b16ca820b424031b4aaab308760745e&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fwheat-slips-towards-multi-month-lows-on-ample-supply-strong-dollar-ce7851d2d08df126&c=9666056757527479637&mkt=en-us)  
  <sub>MarketScreener, 21h ago</sub>  
  CANBERRA, Dec 7 - Chicago wheat futures slipped on Monday towards November's five-month low, as Southern Hemisphere suppliers Australia and Argentina entered their peak export season, while a ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.23% (+0.08 on the week) | 5-year 4.84% (+0.08 on the week) | 10-year 5.01% (+0.09 on the week) | 30-year 5.37% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.78 points -- upward sloping (normal)
US dollar index: 104.68 (+0.29 on the week)
Volatility (VIX): 23.16 (+1.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 21.11 (bar of 2026-12-07), from 500 daily bars
Trend: vs 20d SMA 21.53 (-2.0%), 50d 22.76 (-7.3%), 200d 23.64 (-10.7%); 50d below 200d
Momentum: RSI(14) 35.6 | MACD -0.396 vs signal -0.464 (histogram 0.068)
Returns: 1d -0.5% | 5d -1.3% | 1m -3.7% | 3m -21.7%
52-week range: 19.88 - 28.00 (now 15.1% of the way up)
Volatility: ATR(14) 0.37 (1.8% of price) | annualised 20d 22.3%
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
Cost of holding this fund instead of wheat itself: -6.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -21.7%, commodity -20.5%, gap -1.2% | 6 months: fund -5.5%, commodity -0.5%, gap -5.1% | 12 months: fund +1.2%, commodity +7.3%, gap -6.2%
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
Share count change: 1 week: -10.5% (-24.29M) over 7d | 1 month: -24.0% (-65.57M) over 30d
Shares outstanding: 9.83M | fund size: 207.57M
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

