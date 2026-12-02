# Daily report

**02 Dec 2026, 17:43 Israel time (15:43 UTC)** · 80 names checked · 1 traded · 0 with a problem

**Answers with no explanation:** 12 of 57 (the model wrote only a label, like “NEUTRAL”, where its reason should be). Their main reasons are still shown.

**Run:** started by GitHub's schedule (via github-schedule), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 2 | 14 | 0 |
| Whole-market funds | 14 | 0 | 14 | 0 |
| Sector and country funds | 41 | 1 | 40 | 0 |
| Commodities | 9 | 0 | 9 | 0 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| US media and communication (XLC) · Sector or country | **Sold part.** Sold 22 of 66 shares at +1.23R, 44 still held. Stop-loss raised 104.67 → 105.84. |
| Caterpillar (CAT) · Company | **Stop raised.** At +0.45R, following the price. Stop-loss raised 528.74 → 535.47. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +0.07R, following the price. Stop-loss raised 655.55 → 659.01. |
| Canada (EWC) · Sector or country | **Stop raised.** At +0.38R, following the price. Stop-loss raised 56.22 → 56.40. |
| Japan (EWJ) · Sector or country | **Stop raised.** At +0.32R, following the price. Stop-loss raised 87.31 → 87.44. |
| Spain (EWP) · Sector or country | **Stop raised.** At +0.22R, following the price. Stop-loss raised 55.22 → 55.77. |
| Defence and aerospace (ITA) · Sector or country | **Stop raised.** At +0.49R, following the price. Stop-loss raised 67.83 → 68.93. |
| Royal Bank of Canada (RY) · Company | **Stop raised.** At +0.34R, following the price. Stop-loss raised 193.73 → 193.52. |
| US electricity and water (XLU) · Sector or country | **Stop raised.** At +0.46R, following the price. Stop-loss raised 42.55 → 43.05. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.13R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** +0.01R, holding 2 shares. Stop-loss 1198.41. |
| Brazil (EWZ) · Sector or country | **Holding.** -0.40R, holding 207 shares. Stop-loss 31.02. |
| HDFC Bank (HDB) · Company | **Holding.** +4.63R, holding 51 shares. Stop-loss 27.44. |
| JPMorgan Chase (JPM) · Company | **Holding.** +0.07R, holding 15 shares. Stop-loss 327.63. |
| Eli Lilly (LLY) · Company | **Holding.** +0.20R, holding 3 shares. Stop-loss 1338.90. |
| Nvidia (NVDA) · Company | **Holding.** +0.34R, holding 1 shares. Stop-loss 132.54. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.14R, holding 5 shares. Stop-loss 39.43. |
| Procter & Gamble (PG) · Company | **Holding.** +1.70R, holding 2 shares. Stop-loss 167.51. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** +0.13R, holding 1 shares. Stop-loss 37.16. |
| Toyota (TM) · Company | **Holding.** -0.11R, holding 1 shares. Stop-loss 205.44. |
| Natural gas (UNG) · Commodity | **Holding.** -0.03R, holding 401 shares. Stop-loss 10.42. |
| Oil (USO) · Commodity | **Holding.** -0.71R, holding 28 shares. Stop-loss 148.83. |
| Exxon Mobil (XOM) · Company | **Holding.** +0.25R, holding 30 shares. Stop-loss 156.60. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### Microsoft (MSFT) · Company — BEARISH, confidence 0.48

**Result:** ACCEPTED · 10 shares · submitted sell 10 MSFT @ ~470.75, stop 501.63

**In the model's own words:**

> Technicals show clear short‑term weakness (price below 20‑day/50‑day SMAs, low RSI, negative MACD, ultra‑low volume). News is mixed but the forecast of FY27 free cash flow down 36% and a $500 M Outlook outage weigh negative. Fundamentals remain strong (high margins, solid growth, moderate valuation) and earnings record is positive, but these are not immediate catalysts. Insider net buying is modest and analyst consensus is already priced in. Overall short‑term outlook tilts bearish.

**Main reasons it gave:**
- Technical indicators show bearish momentum: RSI 32.8, price below 20‑day and 50‑day SMAs, volume at 0.05× 20‑day average
- Negative news: FY27 free cash flow forecast down 36% due to $184 B CapEx and Outlook outage costing ~$500 M
- Strong fundamentals: high profit margins (41% operating margin), revenue growth +18.8% YoY, forward P/E 19.5
- Insider net buying of 273,156 shares (+3.3% of holdings) suggests modest confidence

<details><summary><b>News</b> — score -0.20</summary>

- [Microsoft (Securitize Tokenized Stock) Price: MSFT/USD Live Price Chart, Market Cap & News Today](https://www.coingecko.com/en/coins/microsoft-securitize-tokenized-stock)  
  <sub>Coingecko, 8 hours ago</sub>  
  Price of Microsoft (Securitize Tokenized Stock) (MSFT) today is $475.46 with a 24-hour trading volume of $0.00. Track Microsoft (Securitize Tokenized...
- [MSFT Dec 2026 435.000 call (MSFT261202C00435000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/MSFT261202C00435000/)  
  <sub>Yahoo Finance UK, 2 hours ago</sub>  
  Find the latest MSFT Dec 2026 435.000 call (MSFT261202C00435000) stock quote, history, news and other vital information to help you with your stock trading...
- [OpenAI Is Burning $45 Billion This Year, 80% More Than It Planned](https://www.google.com/goto?url=CAESygEBxCJF1zGGqTwerGJqgJrgbEkNKcWTkv5Cnidrxsg5_XuBKxnz_iz_w7lb_Rin8UN5a5S665S_Prxgk-f7BN8bgcj0j_LDZ8Bs3n-h2h07ojzdjPtWExnYMT9OOFFKLDam51MgbK5udfJcJNankGrqqosA2IJZuNaYySiwQ2ndxer-i0c6BMzRA0wLnpAZ8CHrOGsXMo2viyzXH12hbpGIxFafmhObWrOZCuiyHZu600rf3bzhveh8TQutnKC9SQBX0kVY16DUSCJ9&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>24/7 Wall St., 9 minutes ago</sub>  
  Microsoft (MSFT) stays insulated from OpenAI's cash crunch, with a 47% operating margin and $58 billion of quarterly operating cash flow absorbing any...
- [Microsoft Has A $184 Billion Problem Few Are Talking About (NASDAQ:MSFT)](https://www.google.com/goto?url=CAESngEBxCJF19MiKAF65TDF8_1y1_l6izpAMTTg4wTU9jolJ-tCYKc82QJdwxLKtmIR4aLS08-z1Yx6oaTidNjYmiOXCuZMQNuROv-oZMRT_bYKUL43e1Rp3V2Y3ioCCSTdzMQGWpJTW8MxCngY2Yx7kbHwIIR0KlU4rGfQY8c9WUw1TANLzxEA9mQQc83cUgO9cUIzq56B53UyszH9wEqtzA&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>Seeking Alpha, 8 hours ago</sub>  
  I forecast Microsoft's FY27 free cash flow of $43 billion, down 36%, as cash CapEx reaches $184 billion and short-lived assets dominate spending.
- [Why You Should Start Buying Microsoft Stock Now](https://www.google.com/goto?url=CAESlwEBxCJF18wWpubCARPzMNZXULU4hM4JicU1pPduv1N70umzteAqmD7FziD-TxCnjndo33nDN-Q1K_BEl5eC2MDgmvrp3JVqV0GZIOcWvHONaFrPSNVuJyLk4Q67d_02CafLwnmEu4TrenrM0XuL9TGrUO8--CoMPbxN2rFIxjXRyV1qMMeewSqedO9iu6Cr2NR-Anedo_vN&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>Barchart.com, 17 hours ago</sub>  
  Microsoft has come off its 2026 highs amid the selloff in tech stocks. Valuations appear reasonable enough to start buying MSFT stock.
- [MSFT Dec 2026 415.000 put (MSFT261211P00415000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXJ8v7lRFTmSOsAe6gW_eTTsLGLqjdjTTdn2Gz7ulvriUdgGxefMdN_zGaLC3SBrB1Ik7akmDVDFIk-U2EOMoQDcCE7QK7ZpOZU2RfAng9UQSSqXcI3z7OBsvrAuW0xZTsH1ObOGcgOXkk89ADva8&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Dec 2026 415.000 put (MSFT261211P00415000) stock quote, history, news and other vital information to help you with your stock trading...
- [Microsoft Stock Is Approaching a Potential 2027 Breakout](https://www.google.com/goto?url=CAESoAEBxCJF18oXhjmsJg3ehHfraBvQBLfI_mlQENj8cnK1EifIreg_nz44Ct8zPArOyhZdNIMkJMf_zJ8mN3Tl0KhsnSaIHsIom2iFWGRKjTRQvKoKTWFj0TSuB7RlyFmbLQyorhdwJ_FJLYuqalw6L2_7smlz5PEWM1_njQBAwTWa-48JvXoBvv3rCXuOO4GWY7UgFZN_O3xG6KMxx0Pnqhli&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>24/7 Wall St., 24 hours ago</sub>  
  Microsoft (MSFT) trades near its 2026 starting price, yet reaching $700 in 2027 would take a 46% gain, which the stock has topped five times since 2000.
- [Microsoft Outlook outage seen costing up to $500M (MSFT:NASDAQ)](https://www.google.com/goto?url=CAESkgEBxCJF1ym0d8bDzflJRAUxrywH4NbbndQGVYlMHp7KZ2qDmqnqSBWwuVevPKy0uVx8Td5krwFoIKtcosi0YKZ35KuKbU0HXt4BmQ7k8x22Aq2qji81VApSZNlpNATIGWLLfIldKIXj92Cup0zCwrfim2t1c7Q8awjEbQQMNgqekJ_JrhRYbmoKwYh7WhzpnK2Rvw&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  The nearly daylong outage in November that took down Microsoft's (MSFT) Outlook email service could cost the software maker nearly $500M in lost revenue.
- [MSFT Jan 2029 270.000 put (MSFT290119P00270000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXRVipouPv8U8g2_Xbms7wmHIav7V7jLdbbdtJ8DIb98yWOEMp5wujG270zGfZ3FJ_UbrHxkIEKyaz1JQQ72XDrq6ANWoZOIcCLN5euw6wgYctC9oX1bv98zWhfL8iFuAgff92lu8JO8xhN0vkmmw&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Find the latest MSFT Jan 2029 270.000 put (MSFT290119P00270000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 505.000 put (MSFT261211P00505000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXO04nI9WJwIG27crJDIey6QDf2iYfo_QzFZ_XNypTowN5vKu0ov3-HQ07tgGt-nxGMuUmZMeoeIlPI7dGYCnrtzkQ8SNmcIuVUe1DNbEfsbt0n-L1SC5d4vQ1SWOToLvRtHL4ZGH8ycO_6LjZkquUWyU4lRU&gsessionid=13V1mBW_c9q8_qrcHGNRuwvc4AL55FNO1iz_wHyDbXXxBz-PSmJiyw)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for MSFT Dec 2026 505.000 put (MSFT261211P00505000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.60</summary>

```text
Last close 471.14 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 509.46 (-7.5%), 50d 518.26 (-9.1%), 200d 446.50 (+5.5%); 50d above 200d
Momentum: RSI(14) 32.8 | MACD -12.066 vs signal -8.033 (histogram -4.033)
Returns: 1d -0.9% | 5d -5.0% | 1m -7.1% | 3m -5.2%
52-week range: 352.83 - 555.80 (now 58.3% of the way up)
Volatility: ATR(14) 15.25 (3.2% of price) | annualised 20d 36.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.50T
Valuation: trailing P/E 24.59 | forward P/E 19.47 | P/B 7.44 | PEG n/a
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.04 | short interest 0.9% of float
Next earnings: 2027-01-27
```

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.30</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 in line
  2026-09-30 in line | 2026-06-30 beat by 10% | 2026-03-31 beat by 3% | 2025-12-31 beat by 3%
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

<details><summary><b>What analysts and big funds say</b> — score +0.10</summary>

```text
Consensus: strong_buy (mean 1.34 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 14 strong buy, 41 buy, 3 hold, 0 sell, 0 strong sell
Price target: mean 636.18 (+35.0% vs last close), range 440.00 - 870.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

```text
Last 180 days: bought 518,348 shares in 17 transaction(s) | sold 245,192 shares in 10
Net: +273,156 shares (+3.3% of insider holdings) | insiders hold 8,614,385 shares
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

### Alphabet (Google) (GOOGL) · Company — BEARISH, confidence 0.40

**Result:** REJECTED · no room for equity GOOGL under its 5% cap or the sleeve budget limit: equity 98950.06, price 292.01, existing exposure 0.00, headroom 62.30

**In the model's own words:**

> Mixed signals: bullish AI spending catalyst and buy recommendation offset by weak earnings record, technical weakness and low volume. Overall tilt bearish with modest confidence.

**Main reasons it gave:**
- Anthropic AI spending plan $125B-$150B through 2031 (Seeking Alpha) – bullish catalyst
- Earnings record: 3 misses, 1 beat in last 4 quarters, recent miss 14% (2026-09-30) – bearish
- Technical: price below 50‑day and 200‑day SMA, volume 0.05× 20‑day avg – bearish
- Mixed news: AI rally and buy recommendation vs. concerns on capex, negative free cash flow – neutral

<details><summary><b>News</b> — score +0.30</summary>

- [Alphabet: Debt Fears Are Overblown](https://seekingalpha.com/article/4973974-alphabet-debt-fears-are-overblown)  
  <sub>Seeking Alpha, 11 minutes ago</sub>  
  Alphabet (GOOG) stock is a buy, as Anthropic plans $125B-$150B in TPU capacity spending through 2031; stakes in Anthropic and SpaceX total $273B vs.
- [Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis](https://www.investors.com/news/technology/alphabet-googl-stock-quotes-company-news-google-stock-chart-analysis/)  
  <sub>Investor's Business Daily, 21 hours ago</sub>  
  Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis · IBD STAFF · Updated 12:39 PM ET 12/01/2026. (GOOGL). Chart Error...
- [Google has an AI problem Wall Street can't ignore: Rising credit risk and falling profit estimates](https://www.google.com/goto?url=CAES3AEBxCJF16zI_YuPWOgOoz87ia3P2UpDi63zhKvt0E06XyNqZHxSOqfYQm3APP38Hr9b22auvA_XmsVewUtvJT70bV61Qyk21-H1Vz4aCLEcR86RMgj9phswu9pkZhK_GzRaCBQaQ72HyR8UP_ni41_3a5QvcqCz7e6dDpErakV95wRtI2tGUnvRJWP-zOs5OW5ierAI4McIYgpGgt5cMbOC-jjNZK7EyTfSsxb1ve3rOS8xGihKUJzqx4juNGrEbNWbRqTvlUR61Yay58HPKmL2mtTJQ-ipWVjUqi-E&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Alphabet stock has two key negatives going against it with one month left in 2026.
- [What Could Send Alphabet Stock Higher?](https://www.google.com/goto?url=CAESngEBxCJF19n86JpRqwBhu-qgF_j2BS2elfznQslz7Bz6rGJGqys9v4kelwnF2YwkATcaIxS0c19V_OSa7EdXgmRHngk0k1Hdt2UyfmTt9JCzp8Ze_4WxR18JjsbDCnuhaBCYaBSL6V4C2RB_7tKxzRoBWMu0jxiXyUBIRIQa23tqi2RfuAU4AI_Xm6p0EUQ-tp121O-dcZVuN9nKLJoDBA&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>Trefis, 21 hours ago</sub>  
  The best case for Alphabet stock from here rests on business it has already signed but not yet turned into sales. The stock closed at $295.16 on Monday,...
- [Nvidia, Alphabet, Oracle, and Meta Platforms Are Rattling Wall Street With This $20 Billion Warning](https://www.google.com/goto?url=CAES8wEBxCJF19wjUu8Dd80YQ3nQlheEgxuVanBdTlaMGd30hIkOEusCAS4AlY0YzBKTTR8_Y6NW6eqkRlTiAK-lnS4W6_WGeJ-TH7UVrk_jF37VH_kVMWM0dt4e7hmNfC0kDIwhnlrzq6xGjMKktez3Fyhtz01wVvnkczjwqEqzlASE6XUI8qVVd3TcaB20ukXRHxIAq63IbIpQjpNuKlQkHevd4rT0XjNUs7sJR1qHH5vn_3Pi-7nbU5-wcFPrvIRnQq1b1lv5aRHGiZaG6W5NfNhO4tkA8hJwtDK2ShzyNZtuX3hn4lhchg106S34O8v2L2I6MUU&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  No catalyst has been more foundational to the stock market's success than the evolution of artificial intelligence (AI). Insiders at these brand-name AI...
- [Is Google's Rally Getting Ahead of Reality?](https://www.google.com/goto?url=CAESkAEBxCJF18xdUdjs9z8JdjBPG-K-GCB3RWdAOrr3DThu2WywRXzbG3qc07Dh80pQEXcvhovUM0ypaKJEhzoV-41Ts9fqyUZkwDzgGxC8Ygk5qaefqyOiBQ5KF9qnPLjfJCwQc6J88apDenP522xjQevUAOp85Fq9acq2mCBiuLq3hMHR_yobKmL5z1nmmfcaPQY&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>The Motley Fool, 19 hours ago</sub>  
  Alphabet stock just had its best week in months. Underneath the rally, two numbers suggest Wall Street is getting more nervous about Google, not less.
- [GOOGL Stock News: AI Rally Lifts Alphabet as Capex Spending Concerns Remain](https://www.google.com/goto?url=CAESlgEBxCJF1w7x-78dwzVOU70FVSDI4OV2ezZPfJ_dBZyKBTPC0fmgTw00gGsqzBZkXiA6Lvz64isqptNN2VvHxmsKI18NQQbR-dbeRVLc2Yw3d6627-enp-te3SDkR5W5MmA824-HiEtjpUTP5h1oNLcEF3gzjii-yfBQjchwtjq1JsfuozJ9gcSsNQfDMFnY8cvxoeXWtkw&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>FXLeaders, 20 hours ago</sub>  
  Alphabet stock tops $300 after Monday's 7% AI rally. However, $51bn capex, negative free cash flow and legal risks remain in focus. Key GOOGL levels inside.
- [The nasty combination that's hurting Google's stock](https://www.google.com/goto?url=CAESmwEBxCJF19sjfCk30NKQtPJWSlm6rrK0sVHor2hG_90ejadGBmz-GAwrz-o5a3A_YjGWak86Zmxohv-V0rpRrPHBk2hT3c0YQ4ipNwitW_1rYJobSxtN70qLslbUGJ9Og5etyUPVHlW0nJyLxtfEqzVJQ_DHecWugVGXD-Ljcd1gg_6mzBq_-IWYZJkOoiUn_Cb2k3Lqc-bbPm7FNw&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  Yahoo Finance Executive Editor Brian Sozzi shares two charts that illustrate his main concerns about Alphabet's (GOOG, GOOGL) stock.
- [Ranking the "Magnificent Seven" From Most to Least Attractive, Based on Future Cash Flow](https://www.google.com/goto?url=CAES6QEBxCJF12gbyyDMqXdH5sl-B8Bz7NIg_vJZX6lPNYgh9Kn3Vh8uyYrx3glw3y5BGUU1WTaaU9LosdlZgVC_eet48IC6Nw-qcJUQtrsifPEFDCqGvb4p3HvwzQz00H7c2sJ11WseyqgdvoqstGYLlndlZDn-LmEj4kx65rHTCnBKG5Xue1P-JzoEwS37c85H5pszJwgm6qqMGYIWPixzqHS0IU1QVR1iDgIjkZayloWxaYgf8KqBAaGqJtUMeQ2kjWtOqxvRry_Yb2u7v1UcVJe6_4pfkr5RgUoIQNoVA4ihrC6xUKoU06cxbg&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [Is Gemini Neon Behind Alphabet's (NASDAQ:GOOGL) Sharp Share Gain?](https://www.google.com/goto?url=CAESqAEBxCJF1zqzGqDuxw4Fl4zHRfHbKUSD8cBr5_3V9VpDr5z_DFykz9UjvjbDcpCgabXvdBvGNTevvZ9PBQZ0MTyL3WAe9auUBMiO9lShAhZgFccunX9pvyf5KUlx8sah9wvdpdyHP_IasKLE7s6den6ruHBYkJrbwT6kC8Kkl-UNqqV32bggJi5R48jMVBaHl1CJgyPvvwVoT9ryt12SGtWALYV0sRNBdIk&gsessionid=wVduleJpj14sanxDGwA7A3gdh702qXeMLx1U6iFhbm5KzVQ-TTBHCg)  
  <sub>Kalkine Media, 7 hours ago</sub>  
  Alphabet shares post their sharpest daily gain since July as Gemini Neon puts Google's AI progress back in focus.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 295.93 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 285.22 (+3.8%), 50d 313.50 (-5.6%), 200d 336.01 (-11.9%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -6.177 vs signal -10.077 (histogram 3.900)
Returns: 1d -1.3% | 5d +6.0% | 1m +6.1% | 3m -12.2%
52-week range: 265.29 - 402.62 (now 22.3% of the way up)
Volatility: ATR(14) 11.43 (3.9% of price) | annualised 20d 47.0%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.64T
Valuation: trailing P/E 15.34 | forward P/E 19.19 | P/B 5.51 | PEG n/a
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -25.3%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.23 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 14% | 2026-06-30 missed by 4% | 2026-03-31 missed by 3% | 2025-12-31 beat by 4%
```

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

```text
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 394.33 (+33.3% vs last close), range 300.00 - 500.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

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

> Contradictory signals: analysts are bullish (buy consensus, +38.6% price target) while fundamentals (high leverage, negative free cash flow) and earnings record (3 misses, 1 beat) are bearish; technicals show price below medium‑ and long‑term averages with very low volume. No material catalyst in news. Resulting view is neutral with low conviction.

**Main reasons it gave:**
- Analyst consensus is buy with mean price target +38.6% vs last close
- Fundamentals show high leverage (debt/equity 197.4%) and negative free cash flow
- Earnings record: 3 misses and 1 beat in last 4 quarters
- Technical indicators: price below 50‑day and 200‑day SMA, low volume (0.02× 20‑day avg)
- Insider purchase of 124 shares by officer Marcelo on 2026‑06‑11

<details><summary><b>News</b> — score +0.00</summary>

- [MELI Dec 2026 1805.000 call (MELI261224C01805000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/MELI261224C01805000/)  
  <sub>Yahoo Finance UK, 2 hours ago</sub>  
  Find the latest MELI Dec 2026 1805.000 call (MELI261224C01805000) stock quote, history, news and other vital information to help you with your stock trading...
- [Coupang (CPNG) vs. AMZN and MELI: Is the Market Undervaluing a Scaled E-Commerce Platform After Its Data Breach?](https://finance.yahoo.com/markets/stocks/articles/coupang-cpng-vs-amzn-meli-093840472.html)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Is CPNG a good stock to buy? We came across a bullish thesis on Coupang, Inc. on r/ValueInvesting by u/raytoei. Since the thesis was published on August...
- [MELI Dec 2026 1445.000 call (MELI261224C01445000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXpp94kkMuofBQ4pvb8jRP061tmTbbWVpZ_7YM7ffoBYi4DnjbPQhu_2TBB8vIheNBVexctHLeYjIEt6TeCwzDBIM31nlKtz2RCSuIk9-x8dIPplnE4DT9JHMcCSvpO7yGl7-NNgmHQKunoMBgJP8&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 2 hours ago</sub>  
  Find the latest MELI Dec 2026 1445.000 call (MELI261224C01445000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1320.000 call (MELI261224C01320000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXbvx0t8gv74RqFqpRV-jhzYHf_Ts-jvm20_q1E_7nq8GYE2Uhbov2Xy82d0ELcHqMJgL7GxBvIJO9ELcv6ddBojtF7zyHzagfDky9WQghmamDoHZlkBmBe7TVdvmjJomeGX2N1shqzOKtqDGG9dw&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest MELI Dec 2026 1320.000 call (MELI261224C01320000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 2020.000 call (MELI261224C02020000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXJ2aV5bpz2ArmKSEMpvpvWArcDhzqVeYx629-2dCLxILtY91sG3m00ZvBDdVZZUBOgoVv3MGRCv-GE16OR5Y-3dnibo6LzW1Y9XVAejXO3ki7rqaX3QgzbMKcIEbwXTteVPudcmlXO0Wlhzq4YiE&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest MELI Dec 2026 2020.000 call (MELI261224C02020000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Mar 2027 1460.000 put (MELI270319P01460000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXROGZFVAoZL79BIrKhIhCwdjwA7SB_0mcnNa2vKqgQGZtByTR4s-vIvpc-tycj7-xJotiRdsyqFeqVuHd37jqUDlKJjw25nuLXRWqRfht61SYFHkEsg7w4JM5j77spU7xcI_jlnBD_HRGnJQcr0goFyafWuw&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for MELI Mar 2027 1460.000 put (MELI270319P01460000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 2450.000 call (MELI261204C02450000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXs7yVahdaa-YZ9m-_R_pVf_Vq3ZIKTnTOvIQJJYHYrvrQf0EKoxzT9-d9WEOuVOi0YWEGN48ypxT6jsFWyH6XFSAYHpqF1fExswTQUvMZZ3aSNPz3M8CuH8J-w45O9H-V23gEMWEuI1iRGzvvru0&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest MELI Dec 2026 2450.000 call (MELI261204C02450000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1410.000 call (MELI261204C01410000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXkn1-_5rq69-5mBZkF-vncM0ay544JdNEZREAuAmsiYaBrL30FO3zoqXdlc2m8Timo41Y4Hjl1ZWoPQXmBvwz1J2JBoSmtu9pCv3WVEQNSg7UY00R_JhQrxwXHcRbGiPRe8A9e2AgAKG5_qg2-bc&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest MELI Dec 2026 1410.000 call (MELI261204C01410000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Mar 2027 1460.000 put (MELI270319P01460000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXzRVW25VaAZ6ZC6aSB05EEAlZzAPl8oI1pdaX1vQHYHfkJurUqpU0mNwIhmXwK-NX5K5nZq5CPuV9at2YXOySby4izWz7N3-WrCqHe1tDhhZNKi6xg0Ug5nBWaKhbNfl7tl7iQqlpDxQpZYRKVdM&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest MELI Mar 2027 1460.000 put (MELI270319P01460000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2028 2700.000 call (MELI281215C02700000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXX_dMRVFrAJItaHzcv8eDLMeCYCEwpKCLLnvIJ49vNQE5kr1Yw_YgHGO6wqe9jAm_rkXWPt-9iJCfyKnRfjziOr0Zg7r5r9vGkZFRhcTnJsIw2y16qep67uW8mwZPXE7JypgST9xtDA__iE8-afoXO582Ltuo&gsessionid=iHZPIMJsvvCWcP8AZ43LtXEFNey9nv7GFYMhi6So1FEIEarxSLivDQ)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Interactive chart for MELI Dec 2028 2700.000 call (MELI281215C02700000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 1,550.00 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 1,491.64 (+3.9%), 50d 1,663.56 (-6.8%), 200d 1,748.91 (-11.4%); 50d below 200d
Momentum: RSI(14) 49.8 | MACD -44.235 vs signal -69.293 (histogram 25.059)
Returns: 1d -0.1% | 5d +6.9% | 1m -7.6% | 3m -22.8%
52-week range: 1,355.00 - 2,295.00 (now 20.7% of the way up)
Volatility: ATR(14) 56.72 (3.7% of price) | annualised 20d 59.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.50</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 78.58B
Valuation: trailing P/E 41.58 | forward P/E 29.26 | P/B 9.58 | PEG n/a
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
Next earnings: 2027-02-25
```

</details>

<details><summary><b>What this fund holds</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.50</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 8% | 2026-06-30 beat by 4% | 2026-03-31 missed by 7% | 2025-12-31 missed by 6%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,148.91 (+38.6% vs last close), range 1,600.00 - 2,700.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 3,535,594 shares
Distinct insiders: 1 buying, 0 selling
Open-market purchases — insiders spending their own money:
  - 2026-06-11 MELAMUD MARCELO (Officer): 124 shares, 200.00K
(4 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

_Not available today._

</details>

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Holding N.V. (ASML) Is a Trending Stock: Facts to Know Before Betting on It](https://finance.yahoo.com/markets/stocks/articles/asml-holding-n-v-asml-130005353.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Zacks.com users have recently been watching ASML (ASML) quite a bit. Thus, it is worth knowing the facts that could determine the stock's prospects.
- [Do Options Traders Know Something About ASML Stock We Don't?](https://www.zacks.com/stock/news/3038423/do-options-traders-know-something-about-asml-stock-we-dont)  
  <sub>Zacks Investment Research, 2 hours ago</sub>  
  Investors need to pay close attention to ASML stock based on the movements in the options market lately.
- [ASML vs. Taiwan Semiconductor: Which Chip Stock Is a Better Buy for 2027?](https://www.google.com/goto?url=CAEStwEBxCJF14QuHwdh_vNyZnaztF2xNVeDK51yMQ6yoQuJ3NiCvjtwkZ-jHwWsKBfEE3vkrMaWnbnzD9OMLC2_CsD68qQHlJVAWOj2th2astEeXqXv1oikNVuzSQRIdU7CXwkRAr_En2oUj0KRwhsa2S0Jm3khG--8_q-uWGIvPjG59ztDSLho6oVp15avD3-XZffw8UvivpDmRxJeKDA2HYvtcJvhGOKjG01l4dDCvQQhdLRGXK2HLoI&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>The Motley Fool, 20 hours ago</sub>  
  ASML's lithography monopoly and TSMC's foundry scale pull in opposite directions, and the right pick depends on which kind of chokepoint you want to own.
- [ASML (ASML) vs. AMAT and LRCX: Can the EUV Monopoly Keep Compounding Through the AI Chip Boom?](https://www.google.com/goto?url=CAESkwEBxCJF15G8sh5hxCIRn5-eGo1ocvA9tILy6yZE9P2xMhe0AvgY8dqvCmRypPxzUu8HeI5v2VfsyOXv-RTv-ZHEx2QYbhmLQIVPzW6q8EtcRdR_uFuHUwhQ65PUXzKu1V4I89WCEW3BbtqX5sAKyOzL4y5BFeZEOvV7_wGoXNN8QHNEJ3o7ICa4T9ZKrH2N8QRuTAw&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Is ASML a good stock to buy? We came across a bullish thesis on ASML Holding N.V. on The Cash Flow Compounder's Substack. Since the thesis was published on...
- [TSMC vs ASML: which chip stock offers better value](https://www.google.com/goto?url=CAESqwEBxCJF1wNT3jYXSelB3m_xcN3ykdNWWIItrBmWrEoy8Jc-WVrn-5pY0PLi-DGGTPinP52j3lx1cJ6xb6eo7V3Eh2DYBsrovOhzaMbmqyg5Nz-fyC6nuJj8_GJYKF6SqpDD3i3NKn3UG5zjRCZxoR5F6ThZuzcPr3eax7tpEaOhmE7w9YoHXXq4nsgoe5g7cOrrB23ujbvXRN4VufWGzuiSFcvwXW6UHz5u-HU&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>Investing.com, 18 hours ago</sub>  
  Investing.com -- On every valuation yardstick, Taiwan Semiconductor ADR (TSM) looks cheaper than ASML Holding NV ADR (ASML). That's despite TSM's faster...
- [Apple vs. ASML Holding: Apple Generates More Than 10 Times ASML's Revenue. But Which Tech Giant Is Growing Faster?](https://www.google.com/goto?url=CAES3AEBxCJF19v09JI8qorxje-Ex5LsDw2pHCQCe7MhxPTcORWZJCIMTRZqz2D2AX4d1lAQjLw7UQrL5Mwtvwqs48mZ3voh5EdExiojKOCU1w3xQG4xle5gFHjShoNRgCn2CkBEqaGa3CJ5PIcX8EWO5l4RPl-ff0cSQ2TEc4waqBPw4NviiG7fp47W_PvxsKhvNr-lJkWitquu3NTULD99h92J-EL29wStTY3WpoX-EPqZ4AWDmJYIyaXW6RUodF-kURfXgsVwoeqUaALZONhOCuT4BHkdLxNxjIJ_rhM2&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>The Motley Fool, 17 hours ago</sub>  
  Apple's quarterly revenue has outpaced ASML Holding's across the last eight quarters, though the gap is narrowing as chipmaker orders recover.
- [JPMorgan Sees the MATCH Act Cutting ASML’s 2028 Sales by 10%. Here’s What That Means for Its Estimates](https://www.google.com/goto?url=CAESxgEBxCJF1_-YfDuFefuOLLopUSdaRU8ojHSPvPs85v-cPYFRp58GW6To9dpWVrayuYwn26-PTTTnNBGJfwg1T7tPaZHRCh2doXTrmq22ktJgWMSmgjqPLqeQNAGRqEdM7FHZ1go3omAt3NVZzVruUntCqy9eFV6MqNfZ9qH21qiH6APNrJY2dKea6twS7hRUYAEO2OvEyxZ22w-JXxpNE-4LDM-dEHCT-OldagiHZnCycuNYuxRTCFQaZ2qUrfLGdSCUPXIexCw&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>TIKR.com, 23 hours ago</sub>  
  A real hit, and the stock already looks priced for it.
- [ASML beats Q3 estimates as Netherlands vows to resist US chip curbs](https://www.google.com/goto?url=CAEStwEBxCJF1wL6AKAND3s_xHSeq7mARGbdcdStwg9uxQpscekHyL-XSofIcR0RyxPmbAvpN0CBmUIqeBSmcICgVG3N5c0e25gMfCI1sFDwL3ZTU0K9-Sqs5GMEsqztvNes744wckXETItMumnrSrWXNclt0haV_m2BhzIZqa8iQq2A-CwcZa05qvTIME5Ku1HcJrWE7-DWqcBAnbVQ3LIlKUzBOFA-h8QlkRwhwLxLaersrDl4MJcj5_s&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>scanx.trade, 5 hours ago</sub>  
  ASML reported Q3FY26 sales of €11.7 billion, beating analyst estimates of $13.18 billion. Net income reached €5 billion, with EPS of €12.95 exceeding the...
- [ASML Jan 2029 1850.000 call (ASML290119C01850000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXOYBDWwjPY2PgPjAhIjKWBtvmYDhQIm4RL3xM5czQnA_cZtt0APSHHC5292AGSQF8CZFgiEYsUIQJh8l7hrZNNQRH8cGIBTBbp1gyxE-XSM9_WPHfH0Cs0pGY9TyPYFv-ykwwRfvOXeyzAgmwznwx5dokQmk&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  Interactive Chart for ASML Jan 2029 1850.000 call (ASML290119C01850000), analyze all the data with a huge range of indicators.
- [ASML Holding (ENXTAM:ASML) Could See A 10% Revenue Hit By 2028](https://www.google.com/goto?url=CAESmwEBxCJF14BvZDGTR74j4pW4D80ixxOE4KZ7Xl3lrar27p-0KQo9L8jzrN9PA00Eh859Uuy3KK20Ln6-B9Mv1TUnGefarpviD-AqJjTOfu7g4ZoXLP43lV2Mr__kTjGYPGAzTl3WRHgZcBoyo6kPebYazyQPjt4oivd-78frKOVnV6nLS4m64_NE4uyWjrbrbyMG5Tf67U7aRx1G6A&gsessionid=7d_gK4YlLSJoepqELnqYr__bPLJf0fsYgrVF1yNYB5Vm-sLK0QLGKA)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  ASML Holding (ENXTAM:ASML) faces a potential 10% revenue impact by 2028 from proposed U.S. export restrictions on China-bound tools.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,305.63 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 1,396.80 (-6.5%), 50d 1,580.05 (-17.4%), 200d 1,598.39 (-18.3%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -75.943 vs signal -75.947 (histogram 0.004)
Returns: 1d -2.0% | 5d -2.3% | 1m -14.4% | 3m -22.4%
52-week range: 1,015.43 - 1,989.44 (now 29.8% of the way up)
Volatility: ATR(14) 65.68 (5.0% of price) | annualised 20d 69.6%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 503.21B
Valuation: trailing P/E 32.13 | forward P/E 20.59 | P/B 1,121.08 | PEG n/a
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
Price target: mean 2,072.65 (+58.7% vs last close), range 840.18 - 2,855.58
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

- [Is Caterpillar Stock Paying You Enough For The Swings?](https://www.trefis.com/stock/cat/articles/630418/is-caterpillar-stock-paying-you-enough-for-the-swings/2026-12-02?.tsrc=rss)  
  <sub>Trefis, 60 minutes ago</sub>  
  For questions about this article or underlying research, email help@trefis.com.Caterpillar (CAT) shares lost about half their value between a late-June peak...
- [Caterpillar(CAT) Stock Price Today | Quotes & News](https://www.moomoo.com/stock/CAT-US?chain_id=Name1K9-3FXPhg.1lgu9q0&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A57%2C%22f%22%3A%22www.moomoo.com%2Fstock%2FCAT-US%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest Caterpillar(CAT) stock price, quotes, financial information, news and analyst rating on moomoo App for your stock trading and investing...
- [Unusual Machines Climbs 7% as CEO Buys 100,000 Shares Ahead of Investor Day; Red Cat and Ondas Slide 2%](https://www.google.com/goto?url=CAESywEBxCJF10w2MLOzZBTh5cCxUxzDgdimL_OH-eIj6YEZlfYjlzglTm3R6uIGLASAxj6A_PQ_ZHly1xPRH-mrERdVygCzRa-DwSCMmzkEO8FlghHnpSuG9cghdGdbSvv67eGklYF_ZfThqF0UoRu9CYjOSArP_gc4SJzgJhGkjcelFymeMM_O6FUe8mkFEwmfMUDwQ7SWjryv6OMVTHbJiFPe8eskpBdXc2lgONKpzZiqeHUXFoy8FCZ7jh1MBpHr-pI22CHv0TBso0pm3A&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>24/7 Wall St., 30 minutes ago</sub>  
  A personal stock purchase by the CEO of Unusual Machines (NYSEAMERICAN:UMAC) is setting the drone components maker apart from its sector ahead of the...
- [Red Cat Had a Nasty November, but It’s Up 10% Today. Is $2.50 the ‘Permanent Floor’ for RCAT Stock?](https://www.google.com/goto?url=CAESlgEBxCJF170h5xBWOQBv_MIjoxML26c8MUwFuNFz9ONKiAAXQ5a2LvEKGmnVs1Fr3RNEpUcXElj16gLcIz_8Yviz-U1LQHbjmZYfiboSJkV3Kj_xQI1fvNMlA2bSrPAi3RIdTyHSLCI8xH-ZidSovbXIId4yL-PRwoyy4mdMeqUN4c2c42n1OqeAuU6HxikC821XQZocIm4&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Red Cat shares just clawed back above a level that crumbled for two straight weeks, and a withdrawn revenue target still hangs over the stock.
- [Why Caterpillar (NYSE:CAT) Climbed: Data-Center Construction and Power Demand Lifted the Machinery Giant](https://www.google.com/goto?url=CAESxQEBxCJF13fxXAg3tT_oWUFmSbAa_0fEQ5MrPTlpRPS5JhmEcpSGfSx8Uhst1gVbMkPFoY256jF7lZZk66lN09hoATVrX4rPb0fWuTCvP1GJ3kse-PFmTMwI5iQ7uRhWxXmXn2jtr1m2RMS8qvo2h7bkihwoxqnyuZz7Ct669xEHYzu2j3aN9XmARdeuSOQTQZKmaR_ZZzv_qtGkrF7sQcjoHDXgxcEMlAG62vHPDsgQAAzIges0oq2_XTeMAhju0pYm1iN4Aw&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>kalkine.com, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Caterpillar Inc. stock outperforms competitors on strong trading day](https://www.google.com/goto?url=CAESzQEBxCJF1909QzT4DBun6IJUvht8QnRrV55rs0jH1PYVP1R9Uur15--OOnP-VJAmTxh8BcQbtWr5xxBPZ7UFDloxOQ0FPMgPoY8jnH9REjj0pHcSbH3hWRcGiriN9rREg6V1SJp5aulCPE_dxk8a6BjWWXAIYZtecM2eQbgddemI2gkdLX-L36LFIi5TWkQe_dGUreDuhO8oDXARa10M5zRIOf_K-liQ0QTYHXntfAaz5qym0oJZ2tbnHXSn3ewtVtRsH_QX5zBuuCS_xXWi&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>MarketWatch, 17 hours ago</sub>  
  rose 3.10% to $590.01 Tuesday, on what proved to be an all-around positive trading session for the stock market, with the S&P 500 Index.
- [Caterpillar stock rating reaffirmed by JPMorgan at $1,000 target amid selloff](https://www.google.com/goto?url=CAESxAEBxCJF16uF7cBQMUz9cZrGPWZ_FFYurIHmkKIrJPc4EV5m1SFwb2sQiX6fN0-yHJCJQIk9v5DhxZOq87S0kRz2b0ShSGSXxH81hJOJlyrOQ_04FizI5iwao2F3koVOku-4Pbpla86i2tDPT7whI8CcCvn0qdBfjl5zsZTwTc6vU4YV3LcpHZrqpIOq5Jdh0tUEaSRVK4STNYM4q6l-81PoMlOviMvLiJS2-CV1IheAiPKbNcJGh2apsl7QZiY60top0PjB&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>Investing.com Australia, 9 hours ago</sub>  
  Investing.com - JPMorgan reiterated an Overweight rating and a $1,000 price target on Caterpillar (NYSE:CAT) on Tuesday, maintaining its bullish stance...
- [Could Caterpillar Actually Climb 69%? Or Is J.P. Morgan Totally Wrong?](https://www.google.com/goto?url=CAESwQEBxCJF1670D6ttKtRQh_pe3AWgVjmR5zg37CcTfYqN5wamSWWBs8mmJzO_bteRqk11UN8ks5I8yC1gv3Ma8nfojmrLWTZi8T83jJgmi0sVGDPNYd-x3ZAM4tkw0a15509y7TKBaVdpEisqQVPkgYi2c4klDolgkG16ecQVzKYTvRI7dWIwzKnMp5qJkQqhFW0IlPF3mlTWvbHJzH2-JQtU7H9ZJ5PT7MSiP4Ipw8aaz9D49vUjpfThvKAjNIpaKNXt&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>TIKR.com, 48 minutes ago</sub>  
  J.P. Morgan kept its Overweight rating and $1,000 price target on Caterpillar on Dec. 1, 69% above that day's close, with the stock 45% below its 52-week...
- [Look What the Cat Dragged in! Wildlife Groups Examine Domestic Cat and Barn Owl Prey to Map Small Mammal Habitats](https://www.google.com/goto?url=CAESnwEBxCJF16ET4V4I392gv1ytrxGVNdyuh44o6B6O555rPmiA5xgENFvQGKxtM0sDlaVfryJcr3SEhpwbXB879ohNI4h63g_bxXj488xmJ95zPQJcgvEcKU_t_fvTEkRIjf3zSJAM1otB3OmMlMPnsWNZujhZDQ0P7g9Ou4tvGHJyjOgU1ApKCG3UEV9RlZohww1yIEK3dKfjwo16mmnta3w&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>People.com, 17 hours ago</sub>  
  The Mammal Society maps North East U.K. small mammals using owl pellets and cats' catches to track greater white-toothed shrews, an invasive species some...
- [Caterpillar: The AI Premium Is Gone, But It's Not A Bargain Yet (NYSE:CAT)](https://www.google.com/goto?url=CAESoAEBxCJF1yvU7sd-oDtoi9mH_W808FFGBccoK8m6KgE3EqOuBolUnrijxTBLRXCTlGfKCFGChcRcO_Ggi3aR2JZwCM9I901InVH4EgZzLkTm3uAWKkn8ZBDBGDRDk6IPlqpzt_dgipADl37sgZtzON2vbkd2cClQuW0yeFUW9uwekA2iOT2ZA40T4JsF9kQ3SWt4qba9gNht3_vJtSSJ848k&gsessionid=L5nlYtgw7YHQAn-cBS7pFRK2wldgY7r-tPWkKRbN6ygmf7ie8DE2VA)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  I rate Caterpillar Inc. Hold, with a $617.45 target and 9.0% expected total return, below my 10.7% cost of equity. CAT's decline reflects multiple...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 588.94 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 569.32 (+3.4%), 50d 681.45 (-13.6%), 200d 797.37 (-26.1%); 50d below 200d
Momentum: RSI(14) 46.5 | MACD -29.465 vs signal -40.167 (histogram 10.702)
Returns: 1d -0.2% | 5d +8.9% | 1m -4.0% | 3m -25.7%
52-week range: 510.45 - 1,064.90 (now 14.2% of the way up)
Volatility: ATR(14) 26.29 (4.5% of price) | annualised 20d 61.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 269.50B
Valuation: trailing P/E 22.42 | forward P/E 18.31 | P/B 12.54 | PEG n/a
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
Price target: mean 807.26 (+37.1% vs last close), range 575.00 - 1,027.00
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

- [T3 Defense unit’s platform featured in Elbit Systems drone demo By Investing.com](https://uk.investing.com/news/stock-market-news/t3-defense-units-platform-featured-in-elbit-systems-drone-demo-93CH-5013989)  
  <sub>Investing.com UK, 33 minutes ago</sub>  
  NEW YORK/NETANYA, Israel - T3 Defense Inc. (NASDAQ:DFNS) announced that a mobile counter-drone launch platform built by its subsidiary Rimon Agencies Ltd.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 706.23 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 694.40 (+1.7%), 50d 713.11 (-1.0%), 200d 785.48 (-10.1%); 50d below 200d
Momentum: RSI(14) 50.5 | MACD -9.043 vs signal -11.488 (histogram 2.446)
Returns: 1d -0.7% | 5d +6.9% | 1m -4.9% | 3m -0.4%
52-week range: 465.66 - 1,014.33 (now 43.8% of the way up)
Volatility: ATR(14) 23.94 (3.4% of price) | annualised 20d 60.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 33.11B
Valuation: trailing P/E 48.98 | forward P/E 34.67 | P/B 7.24 | PEG n/a
Profitability: profit margin 7.7% | operating margin 9.7% | ROE 15.8%
Growth (YoY): revenue +17.2% | earnings +32.1%
Balance sheet: debt/equity 22.6% | free cash flow 362.77M
Risk: beta -0.40 | short interest 0.9% of float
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
Consensus: hold (mean 2.67 on a 1=strong buy to 5=strong sell scale, 6 analysts)
Ratings: 0 strong buy, 1 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 837.33 (+18.6% vs last close), range 739.00 - 935.00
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

- [HDFC Bank Limited (HDB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/HDB/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  HDFC Bank Limited (HDB) · 2.50% · 27.37% · 19.70% · -22.48% · -20.29% · -14.78% · 3,796.55%. Key Events. Baseline. Advanced Chart. Loading chart...
- [Foreign investors massively sold off shares, causing the VN-Index to retreat to 1,669 points.](https://www.vietnam.vn/en/khoi-ngoai-o-at-ban-rong-vn-index-lui-ve-1-669-diem)  
  <sub>Vietnam.vn, 2 hours ago</sub>  
  The VN-Index continued its correction on December 2nd after failing to maintain its early gains. Selling pressure increased towards the end of the day,...
- [Earnings Calendar for:](https://www.google.com/goto?url=CAESkwEBxCJF10dDA2jilAWoMoptCBjE4QoefITqbDsUGskb6y-diA0x5i4HJfvVgu158JJ6P_wmWIr8_ftxc991mDKFr2aeR6XZetH3txE0Mz971Pik77191u3L5WhcLj6xFR67lwxOzaBPtk2Bmpfju3Hd4tQkQYCDbj-9roTKAY-SFIaaHqMM9ICjxMeouXk0Zq1m208&gsessionid=NL5QUEzT0uMjTO1091S_itOOLmKFWU9cl8RBtLyTm5Jq1NNfxWGjxg)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  Find earnings, economic, stock splits and IPO calendars to track upcoming financial events from Yahoo Finance.
- [RBI mandated listings haven’t delivered much for investors till now](https://www.google.com/goto?url=CAESvgEBxCJF10DCESN5nqzix6OljycTfhM0WAGOcJO9-9A-t7DNM6h2VjbdIcJ3pe148n17FYiAQEErDSC2IpjDWutn_DpHknmE-WrJ69ck0X3u-zuYTD5CBXAp8vC2H_AavlX2xtWxBVR98L5IQ5Coc9jt3P8x3WGev2SoIXudc9xCO70Vm2SRU2ILSBH8hKgElpfqV2vY5AH_h_-aNw88e-eUw71d5aNs65xsGgxjiPxs9XCq8Geip1TGmFr0QqMj&gsessionid=NL5QUEzT0uMjTO1091S_itOOLmKFWU9cl8RBtLyTm5Jq1NNfxWGjxg)  
  <sub>Moneycontrol.com, 12 hours ago</sub>  
  Citing examples such as Bajaj Housing, HDB Financial and Tata Capital and Tata Sons' unique positioning, many experts believe that listing should always be...
- [PHLX Semiconductor (^SOX) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXIhLR_ociE1YrYRJZvZ_Oh1FGe_AudNoMIhy93siQlAtUoeb7204DFGPp6Xc_tfq1Pm8Ipq61BguBBwUEDE0FcpmSLdofwEL6PZX6BBThryflDH-m1RaUKhbrq1U4kOv0sQpwJkkwLgWYq0XE&gsessionid=NL5QUEzT0uMjTO1091S_itOOLmKFWU9cl8RBtLyTm5Jq1NNfxWGjxg)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  Find the latest PHLX Semiconductor (^SOX) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [HDBank stock: HD Securities targets VND 4.737 trillion IPO](https://www.google.com/goto?url=CAESrwEBxCJF1zBF0Hw485qACP8evXLGa4cMUNhAhPAHahbVEc6mIqlG10FiBXgq_RxvqJkzO3SuQ_We2HbvwPTx4OUA9urCWXKkLi_J_-VMnM6oExfMo8H4OECoeiTJhXvBwG16TUG7o6XHs-C5nX6bjgJD25p6GO75cnOmT-WQonXZD6ggYYAqaXqi9mFqXUSWFwLMlYOGls5Gw3-Fn2MOKS1CRjXjPEQwMi8-WpQN3_3e&gsessionid=NL5QUEzT0uMjTO1091S_itOOLmKFWU9cl8RBtLyTm5Jq1NNfxWGjxg)  
  <sub>ad-hoc-news.de, 15 hours ago</sub>  
  HDBank stock is linked to HD Securities' planned Ho Chi Minh City listing. The securities arm reported VND 2.241 trillion in nine-month pretax profit.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.31 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 26.64 (+6.2%), 50d 24.16 (+17.1%), 200d 25.08 (+12.9%); 50d below 200d
Momentum: RSI(14) 74.0 | MACD 1.306 vs signal 1.182 (histogram 0.124)
Returns: 1d +0.2% | 5d +2.7% | 1m +24.7% | 3m +22.0%
52-week range: 21.36 - 36.54 (now 45.8% of the way up)
Volatility: ATR(14) 0.65 (2.3% of price) | annualised 20d 28.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 145.63B
Valuation: trailing P/E 18.50 | forward P/E 20.44 | P/B 11.27 | PEG n/a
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
Price target: mean 31.05 (+9.7% vs last close), range 26.20 - 33.00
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

- [Jamie Dimon Urges More Caution On Risk Amid 'Very Complex Environment' Of Wars, Oil, Deficits](https://www.tradingview.com/news/stocktwits:f72637b0a094b:0-jamie-dimon-urges-more-caution-on-risk-amid-very-complex-environment-of-wars-oil-deficits/)  
  <sub>TradingView, 52 minutes ago</sub>  
  JPMorgan Chase (JPM) CEO Jamie Dimon said on Wednesday that a combination of geopolitical conflicts, oil market uncertainty and government deficits is...
- [JPM: SEC Form FWP filed by JP Morgan Chase & Co.](https://www.quantisnow.com/insight/sec-form-fwp-filed-by-jp-morgan-chase-co-6812427)  
  <sub>Quantisnow, 3 hours ago</sub>  
  Quantisnow app users had this at 6:40:23 AM ET, 74 seconds after it was published. Follow JPM in the app and its next filing or release is on your phone...
- [Key facts: JPMorgan Loans Up; Burry Shorts Stock; Vote Program](https://www.google.com/goto?url=CAEStAEBxCJF12WGMda_Z5SdgusWCWavni-jxakoXsFW2OSfeCzcyvdeljE2NZkZ9FfkRgmOfdoSpt4K2fJn-20_YhRKPWQNn69m5GoLXozsHkJ8uSuQaHpn_HwnBRKhLpbcjaXmx5men9-YS_C1vb0lW5t7qpCrLTi3j080FcZ7BzX-tVtupVSnwGIyPjAPNg3cqncQktGiEGkw3cioL3LC3eXsq5J5U5PQK1Z6fPbom-ybDP1cetM&gsessionid=gX_4oSUIBbUcw9DT17xMb0meg4o5tNWSyamXreeJ6BqtFgp7yC0UjQ)  
  <sub>TradingView, 7 hours ago</sub>  
  JPMorgan's loans grew 10% as credit-loss reserves fell to 1.75% from 1.88%. Michael Burry estimates restoring the prior reserve ratio would cut pretax...
- [JP Morgan Chase & (JPM): JPMorgan notes tied to three indexes pay contingent monthly interest](https://www.google.com/goto?url=CAESigEBxCJF1_Wm49DNfLRLQoqgMZ8zcLCI_e1zhPzS8reHPb_aiis-1BPvZm5rKlYy_glqrCvudOIwRBKLkLdDDveYuLArwqyBvJSQ9LN62FOaqZTNseE527RXRd5hCSSvjnNPcOZmztBF62KP-X4H_CYBhFYxUDpdBGrNWJsuF820IN0yOeVZv1FdfFk&gsessionid=gX_4oSUIBbUcw9DT17xMb0meg4o5tNWSyamXreeJ6BqtFgp7yC0UjQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase Financial Company LLC filed a pricing term sheet for structured notes linked to the Nasdaq-100, Russell 2000 and S&P 500 indexes, maturing...
- [JP Morgan Chase & (JPM): JPMorgan notes tied to S&P 500 offer 1.07x upside with 25% barrier](https://www.google.com/goto?url=CAESigEBxCJF1-Blfeq_A4kGxUdT_vPaU6o95vkEaSkrX9cGrN-fGF-EuncKDxU38kwAUI5GEQwWH2Wy6OtwahrTmnzcV7XCAsV8BwukU4rCo6hc7PHausUODHO-ooG-1ZVFbMJ9pcmcqV8wfvvgOwj50p4n_p1LFMMiZMF1WgfzTKiBE45LWEUV0I3Gh_k&gsessionid=gX_4oSUIBbUcw9DT17xMb0meg4o5tNWSyamXreeJ6BqtFgp7yC0UjQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase Financial Company LLC is offering five-year notes linked to the S&P 500 Index, priced December 22, 2026 and maturing December 26, 2031.
- [JP Morgan Chase & (JPM): Structured notes tied to three indexes, 70% barrier, 1.5x upside](https://www.google.com/goto?url=CAESjgEBxCJF1_WscvDDBQ_SCi7hkVPVAV-l_luHbVabaVIPZge2ersxXRE8qnZ8DMMOgIDxMaI64tRGcW22z_lHhJlDlUlumKfffyOM7yOKieHRR-JeRnnrcXVNj7iH8OT7r5BSDWoi5EnCB5QrYWWlfSbXL_-uANv2cPvdevN7OAyDpdQ8Sy4q57BF4AZWpdtb&gsessionid=gX_4oSUIBbUcw9DT17xMb0meg4o5tNWSyamXreeJ6BqtFgp7yC0UjQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase Financial Company LLC is offering 3-year notes linked to the Nasdaq-100, Russell 2000 and S&P 500, guaranteed by JPMorgan Chase & Co.
- [JPM: SEC Form 424B3 filed by JP Morgan Chase & Co.](https://www.google.com/goto?url=CAESkAEBxCJF191ujYMfV2e0QDLwcgDUyxZ50XGFe3smBWtziB6UdFi_1_xtM1HNBI5_fhl0XAChdbN2k-orfoYKlLK2R_6LiRVYuzBuoj5YKOrjhBoMttsVF6UqUNxbNrn0YEXL23Y-2QLnfaaAdtShhq6FIKYZSl3vn2Qr-4gHP2X4LhqmHsWkJcjP93LMzOemBnI&gsessionid=gX_4oSUIBbUcw9DT17xMb0meg4o5tNWSyamXreeJ6BqtFgp7yC0UjQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase Financial Company LLC, guaranteed by JPMorgan Chase & Co. (JPM), filed a terms supplement for 5-year buffered notes linked to the MerQube US.
- [JP Morgan Chase & (JPM): Auto callable notes on Russell 2000 and S&P 500 with 70% barrier](https://www.google.com/goto?url=CAESigEBxCJF1-VhAI7ZCXLFHrCsrtsNH6N903HlYVoyZI4TjlG694T0BeCuKHFTSoG7SS4Y9N7KEwSBNlTlhld6ZeXXSvM4dkcX9I4_S9wb-OBlQ4Hxz3Q9D3XlCyOerZkXieW4NVeWk8F2OXY0eY5BM0WOtoqlZToaFyY9_PzOtp8iHYO1Q0S0_Gi-kmM&gsessionid=gX_4oSUIBbUcw9DT17xMb0meg4o5tNWSyamXreeJ6BqtFgp7yC0UjQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase Financial Company LLC, guaranteed by JPMorgan Chase & Co., is offering structured notes tied to the Russell 2000 and S&P 500 indexes, with a.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 325.47 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 330.44 (-1.5%), 50d 333.41 (-2.4%), 200d 325.49 (-0.0%); 50d above 200d
Momentum: RSI(14) 46.0 | MACD -4.585 vs signal -4.327 (histogram -0.258)
Returns: 1d +0.4% | 5d +2.6% | 1m -4.4% | 3m -8.6%
52-week range: 282.84 - 365.18 (now 51.8% of the way up)
Volatility: ATR(14) 7.14 (2.2% of price) | annualised 20d 31.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 864.33B
Valuation: trailing P/E 13.58 | forward P/E 12.67 | P/B 2.46 | PEG n/a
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
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 24 analysts)
Ratings: 5 strong buy, 11 buy, 11 hold, 0 sell, 0 strong sell
Price target: mean 374.12 (+14.9% vs last close), range 312.00 - 425.00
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

- [Eli Lilly (LLY) Funds New Treatments as Drug Demand Expands](https://finance.yahoo.com/healthcare/articles/eli-lilly-lly-funds-treatments-035652557.html)  
  <sub>Yahoo Finance, 11 hours ago</sub>  
  Eli Lilly and Company (NYSE:LLY) is seventh on our list of 10 Best Quality Stocks to Buy and Hold for the Next 10 Years. A company's ability to sustain...
- [Adding Lilly's drug to a two-year blood cancer regimen cut progression or death risk 45%.](https://www.stocktitan.net/news/LLY/lilly-showcases-growing-hematology-portfolio-with-new-results-for-6wj1vrrvjxbl.html)  
  <sub>Stock Titan, 3 hours ago</sub>  
  Eli Lilly (LLY) will present new Jaypirca and myelofibrosis study data at the American Society of Hematology annual meeting on Dec. 12–15.
- [Eli Lilly Is a Buy Before 2027. Here's Why.](https://www.google.com/goto?url=CAEStwEBxCJF16den3ZM555T29NS3CTSExoZn2Tc5nVe6zkbz_RxFyvDrkbnHbJDSW7R4BgCcUhHVbLIHnOWDLfbXgW6yQPYcuIzsRPD57Bx1AZdwy0HUTR1EQS1nCF7art43N67FZ9KzJTUQ4QNlSTeDTEhdLbAL82xiJEl83CcHRIm68ga1hNQbL0FnJD-nRZBgHeLoJdXorEoNVKCQWDAa-U5ec4MobPam1Yya752GLkjgR14kZiI6vY&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Eli Lilly and Company (LLY-N) from The Globe and Mail including charting and trades.
- [LLY Dec 2026 1450.000 call (LLY261204C01450000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXBOT4nhrjOclNY17sJcceBtp3NyaYaA55AhQGp_XmBk9JwO0g4eeyyaFI5EHBDrohH3BNgUt2jUUlZFTW-VnbF6RXdAKBr6WAylpxoVjQ5aObUKtBHNx-WK1HGftsy5WQeRAMdAUUtTjiF0doPGdrXlxo&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Interactive chart for LLY Dec 2026 1450.000 call (LLY261204C01450000) – analyse all of the data with a huge range of indicators.
- [LLY261224C01300000 Interactive Stock Chart | LLY Dec 2026 1300.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXXuLfonkyybH_0FM_Pr-CGPI9zAqiM9cDxAg4G9ykzCejyeK8OMTTwm8h0s9Qj8cgCDHi7EHSfxyL_J4TCvoUo2rud2h3J61sHW73mZheYY614XGvYCmXIbYfCYPZPqitep4B_cASFEjY&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [LLY Apr 2027 2040.000 call (LLY270416C02040000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXHzG31DJXg3WAbq9WpP2MhsHMdfHr_-X7FXTzQcr2YIDA2z_gTvHIfwRKO2_v8FwGHFg2vNE-GgsCCvwDyRGvrawhyJh0cPp-FuUknJfdsG1N9J-g8UT6dhHAiGT_hrn3DSRohiwEMBCkSEPMQyGXfBVq&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  Interactive Chart for LLY Apr 2027 2040.000 call (LLY270416C02040000), analyze all the data with a huge range of indicators.
- [LLY261204P01350000 Interactive Stock Chart | LLY Dec 2026 1350.000 put Stock](https://www.google.com/goto?url=CAESbQHEIkXX1Geh9oSrAp9p03iNAD_GYiQx23RoHTaDNVze326ZR9_8bNZX4oywNNoY9COy3EbZipacdn4ahFeXh3AVClsjLlvvhczVVtzWjrDqrD0iK548aTisyt26z9FOCUfrAPe-aMhImbZPoEw&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [LLY Jan 2029 2000.000 call (LLY290119C02000000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXXbVx8WiD6kW5U6R2JGYOHm4BEBnzHFAsPW73xJJY5EJmmXFwG2RH-9LgbjsDo-6x9BYgk_qj_kJMZCuqAn3lCKod-8Up9fQIbbyL0d_jiApgVcaoprIe8cpFf8fQ3ZIWnb41JxKe__iInBX5oIwFx1w4&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for LLY Jan 2029 2000.000 call (LLY290119C02000000), analyze all the data with a huge range of indicators.
- [LLY261231C01500000 Interactive Stock Chart | LLY Dec 2026 1500.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXXU9YbVrS2O8aI3B4ouGrOR3_KAqC36h1u6sAOJa8uYl6aLk8_Q4fjKuy-O5vSyV3ZjcgtDv1vLAqRwXwkBIDYkQmEoa7qqraS8gfRNrGH7eydWmVdS34jt6si5hkx29cyJZg4bqFB2Ds&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [LLY Jun 2028 1220.000 call (LLY280616C01220000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXD98dgKA6Li09z-x5XCMjpvwVrR7GdAIFDb3njvxtJYmdkztIdYYtkrjC1QSF80C2HPt5YH1vUrzAuGu6yHlJFCFOBun8C0ffsSaTIGpnCJmOES-6vR8cDaCJhWRZsI4aQe2imbpHsCMjvTmC&gsessionid=mPWFi4HCH1NcDHyg38Xkev__D5R75hqDIcBwa2mCXC3x4PhLiHSY6A)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Find the latest LLY Jun 2028 1220.000 call (LLY280616C01220000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,407.77 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 1,397.65 (+0.7%), 50d 1,300.58 (+8.2%), 200d 1,130.29 (+24.5%); 50d above 200d
Momentum: RSI(14) 58.1 | MACD 21.560 vs signal 28.925 (histogram -7.365)
Returns: 1d +2.2% | 5d +0.0% | 1m -0.2% | 3m +21.4%
52-week range: 851.21 - 1,443.50 (now 94.0% of the way up)
Volatility: ATR(14) 41.18 (2.9% of price) | annualised 20d 30.3%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.26T
Valuation: trailing P/E 46.31 | forward P/E 27.59 | P/B 31.19 | PEG n/a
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
Price target: mean 1,482.65 (+5.3% vs last close), range 940.00 - 1,720.00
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

- [Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?](https://www.nasdaq.com/articles/nvidia-nvda-stock-fell-again-and-its-fallen-34-over-past-3-months-it-finally-bargain)  
  <sub>Nasdaq, 4 hours ago</sub>  
  Jeepers. In a more normal situation, I'd be writing that shares of semiconductor giant Nvidia (NASDAQ:NVDA) are down because of a supply chain interruption,...
- [Nvidia’s Washington Problem Isn’t Over as the Stock Falls](https://www.google.com/goto?url=CAESgAEBxCJF1_TP6FivnG8RW-R7iX5ZauUjAAKphs5pmIjchtFYHoC-tUTpwvn79bh2W5IoWxO-Nb1h-dTU36c0E7q1OMxJYtdJinNSFf-RV68B0yih-Zyt9-B6G2-AaPwgyt2CZGgV37ga6fmX90hKxsE-21WvYajzifE9VbGRHIGOOw&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>Barron's, 48 minutes ago</sub>  
  shares were edging down early Wednesday. Lawmakers criticized CEO Jensen Huang after his appearances before Congress, suggesting the chip maker is still at...
- [Why Is NVIDIA Stock Falling Wednesday?](https://www.google.com/goto?url=CAESlQEBxCJF19F4q_KFgnwroIONYPYpyZIUbwrbZ_9B1wv6dr77gbkRFW1BQ7f1brTOqoUMvpLyUXfFAY9U817zGMVYALVIYxL0cI27-nqtNwNsqHJKpxSw-jMhgugfeIzcUVV67NksuSw57deGaGxDYmfvJNssULdn1XUWENKaXTNNDeXYKpeUq5UQgel-CYOcskc1mt_AIA&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>Benzinga, 4 hours ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock fell nearly 3% in Wednesday's premarket trading as investors assessed congressional scrutiny of CEO Jensen Huang,...
- [Analyst Reiterates Buy Rating for Nvidia Stock and Sets NVDA’s 12-month Price Target](https://www.google.com/goto?url=CAESqgEBxCJF1-8CBXC1R0_oFPtEThn16bvU66IZ3DGRCMMoyO0bft1VmLJrW-70bVAQC_TeRJJOYR6Qt4I230ISNNehk55wO5DFfeoW_oae-xr-nkEuUqCoonZW8TjMo1MZctrd8jyZHnGLgkEMD8aNUgfJN-OkYv-VEwxw-Ledr0pdO61cGX3p0-eFo9PB_VxnhzfyawfPTR8eGhraFFXvRnkQRiP89iMz7bNRlQ&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>Coinpedia, 16 hours ago</sub>  
  Even though Nvidia Corp. (NASDAQ: NVDA) stock has capitulated by more than 22% over the past 30 days, Dan Ives, a Wall Street analyst at Yorkville Ives,...
- [Can You Wait Years For Nvidia To Recover?](https://www.google.com/goto?url=CAESqgEBxCJF1xbgh9R741-1b7TOQxt8aL5oJ_JcCx7dxrmvdIjZ58lsX7UxdG3fISRvzbuatFyBG2GErlNUV7vkxMdA5NTVwXGvQ1V61HX4t4WHshCyMCs6uIXwn_PX5v1-pUzLJsZDkB9EeHm4910vo8njEHSLFwkF0b--v79Uuk38qh2rmMkPfjKLFV0OJs-bXhpevOL3FXes-Ou0jRqyOdVG7bYSJdJQ_pwHQw&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>Trefis, 1 hour ago</sub>  
  If you own Nvidia for its place in artificial intelligence, the fall since early October raises a plain question: has the stock been this far down before,...
- [Nvidia Shares Fall After Report of DOJ Subpoenas as Lawmakers Prepare Wider Chip Export Investigation](https://www.google.com/goto?url=CAESlQEBxCJF12OhGXPuSI-M64xuRnhxOk9De-3AeUCDcbWYMZ3R8kSwadQhf69_IS7yDrjuivmPqqw7SlF5_36rYa-UrkFFdIY5WnhOpgk-5Ijvn9UJF4Mw-wAd0tufOQ1BxHqRvpCkaKyDAvk5HG8BsveUvyGdzHO7sSYiPziiZ4qU3m-Q3WII2LghYiyvn_PVloOtIVIXoQ&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Nvidia (NASDAQ:NVDA) has reportedly received subpoenas from the US Department of Justice (DOJ) in connection with investigations into the alleged diversion...
- [NVIDIA Is Testing the $150 Floor. Could NVDA Stock Break Below the 52-Week Low of $124.50?](https://www.google.com/goto?url=CAESvgEBxCJF12ugarM8-tyDtJXY7gR27ObQzuGKGgK-yu_myOAUBOOawaa7g_aFrVK5l4NPADoAQrbdvoqPJDL8FAzCbrv_gXPupLxO5EqIPLBOCydIdWifmKPwAekVscVFjtlIVS6RxJHhm1dwKzGggB1475Ri1QJCiWaA1nhQ3xqldiEeuwSH4ZpIbZlIW1JxVfFWVHaMF_8Muy40dHwbNu9tuzNhc-ZKZ0rprDfRSvW0Ncb6CuzWW1Xa8MXGArwV&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  NVIDIA (NVDA) dipped below $150 twice before rebounding to $157, and a break could reopen the path to its $125 52-week low. Jensen Huang's House interview...
- [Trump Floats a Government Stake in Nvidia. What It Could Mean for Your Shares.](https://www.google.com/goto?url=CAESsgEBxCJF1_gK6plKFHnjbHnoEUVvKOSGmGagawf7ByFDxL4BPRUbBfKHjr6IP0tPeWrtNsPpzQFAuO2iH-KlaZZ6MIqnfu_k8ZN-iNf7mOYDRVab1V3VZ8h0Naq8K2Wohb26Dt_-AO3AtL9r1EHwiEg-vKwLx4oUPD9cs5DyiJIv7M0xGrPgYN7Jh3A5xyYZZ8R0zx-5q8BMxBbCXAsmJsHo6aWNnaloai61Z2ZUyW4EQGdm&gsessionid=vNFPtqJ-6faEHq8lwpnmkGNyoUdVWsHKNFW1A5M5Dg53RTXS6_nIiQ)  
  <sub>The Motley Fool, 2 hours ago</sub>  
  Nvidia's (NVDA +2.70%) shares jumped on Dec. 1, after a Semafor report that White House officials say President Donald Trump's comments about a government...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 151.21 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 161.67 (-6.5%), 50d 197.92 (-23.6%), 200d 202.20 (-25.2%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -13.836 vs signal -15.401 (histogram 1.565)
Returns: 1d -3.5% | 5d -2.7% | 1m -25.2% | 3m -32.6%
52-week range: 125.53 - 239.24 (now 22.6% of the way up)
Volatility: ATR(14) 11.64 (7.7% of price) | annualised 20d 138.6%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.65T
Valuation: trailing P/E 15.82 | forward P/E 9.11 | P/B 13.67 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.3% | free cash flow 99.24B
Risk: beta 2.25 | short interest 1.3% of float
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
Ratings: 10 strong buy, 39 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 239.11 (+58.1% vs last close), range 130.00 - 369.00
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
Distinct insiders: 0 buying, 2 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
  - 2026-09-18 STEVENS MARK A (Director): 1,366,000 shares, 300.15M
  - 2026-09-04 STEVENS MARK A (Director): 1,022,239 shares, 235.64M
(17 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [NVO Dec 2026 37.000 call (NVO261224C00037000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/NVO261224C00037000/chart/)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for NVO Dec 2026 37.000 call (NVO261224C00037000), analyze all the data with a huge range of indicators.
- [(NVO) Strategic Equity Report (NVO:CA)](https://news.stocktradersdaily.com/canada/nvo-strategic-equity-report_20261202_54c33a)  
  <sub>Stock Traders Daily, 7 hours ago</sub>  
  My Stocks · Stock Signals · Sentiment Table · Macroeconomics · Raw Data · Evitar Corte · Home. Proprietary Signals for NVO:CA. Stock Chart for NVO:CA.
- [Novo laying off workers at product strategy arm in Denmark](https://www.google.com/goto?url=CAESjwEBxCJF1-QxScLA_ooXAdlkgmW2PafdM7H3TF9O_JkFDnJKOqSfmLWqrc-xTC6x1496Y8LcOUTKiiYUvrba4ksR_dR400XxqLr59SQHAv8Y2VkgC1iiEW4fU5DflIsImJg2zUgvK1rTX5jQFawL0c5hZwvIwdJl3VikX-yXub2rt4dTL7rnGFNc8yr_e90GJg&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Novo Nordisk (NVO) is cutting jobs in its product and portfolio strategy arm in Denmark as it rebuilds its pipeline after losing ground in obesity.
- [Corgi NVO 2x Daily ETF (NVOC) interactive stock chart](https://www.google.com/goto?url=CAESaQHEIkXXq4mgoaHWRtCICCvJKDNOS1p0Bc2kY0NJhidEwseFmF595Q7btfzI1Bvv_UOGtNqim2oL5RCRJ4xkZyMiEfodSiJ5IvRIPjfGMPPqL1Zxh06r-W5Ig5oaOn9z041uhs5pljKjlA&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Interactive chart for Corgi NVO 2x Daily ETF (NVOC) – analyse all of the data with a huge range of indicators.
- [Noom, Novo in partnership to expand Wegovy access (NVO:NYSE)](https://www.google.com/goto?url=CAESpAEBxCJF1zVT5pmDKR2A6Wy2ugKqd29CoeNsAwkXulcwcXkbBn4Qbd5V9FkTi_fP4ooWD5-MDFkhbqnv1yaTiKhT_3pWwG-Qb0GzBtzVOpVtjwcknJYX6i27VMnssdbx3DnWMzxhUpIAvkQpe0VYNMvDTxnPVeuf0gd-ScGUEBXPTVT0xV8BwfJse1Nx_SKi_WYu6OHqTt_73YL-I2YPZByqR8OKnw&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Noom members will have easier access to Novo's (NVO) weight-loss medicine Wegovy (semaglutide) through a new partnership that allows individuals to get a...
- [Will Novo Nordisk stock hold above support amid consolidation near $40.25?](https://www.google.com/goto?url=CAESjAEBxCJF1xmx0VGHAfP6PwgcorMlF2xynWyVdY3wuO6X3Ty9ryOKdMAYb1GWUgwKVGbVvD2zO4TK2pHSuYZMvDr1irLUZdadSAbBzjtIgog64lmYUAGoadBjrm_3NB9aLwF9DtL0iQpKf_lQDreLDjvlHBiSfOH2zi_vfKy7ifQjKsDgesbL-eIBvB8DLw&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Traders Union, 24 hours ago</sub>  
  Novo Nordisk trades at $41.14 today with a modest 0.17% gain. See key support, resistance and technical levels for NVO.
- [Has Novo Nordisk (CPSE:NOVO B) Become Reasonable After Its 56% Slide?](https://www.google.com/goto?url=CAESlAEBxCJF17yh-vW6qDq99xODzx9iAKmmO7ywKKqXbYqFLXG7k3fUVeZWOOPUXeZyiIyTi8H1zjU6AYPRRX2hAflto5Gz62azRczbje1nlbKS4j_ig9aXabN-PIRKMWynyIdmkOJcpOPv9YW-ZcPgn_tVpBySerCTOgnKZzQ4wFZ9LeMcYda3D23nTUZmfTP06PkmU582&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Novo Nordisk has seen a sharp reset in its share price in recent years, and that leaves a clear question for investors who focus on earnings.
- [NVO Dec 2026 33.000 put (NVO261211P00033000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXX_Q672Lu6uzSsMoosK1TDmgw2besMhm2fBIsmKYUJcPiCSNu7XP15KkLPvZcnkcXn9fMe8L5wYK8q-ZgtyCzG8s4IVa2jTVWgz04iqkJmROQFfEC9jB2RKCXbicdUItdGtyYYcAhbezLN0YWY&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Find the latest NVO Dec 2026 33.000 put (NVO261211P00033000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Nov 2026 44.000 call (NVO261127C00044000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXYlS8g3jYJj7NaXp2Q9lnINNCALdtqPXzfLwhdUwzAr-Zac13xcVZ_iG6NAgkx9L51LaB8zMJ-vGTBaqQ7d5n7AtiyzSWHytp0mgKiveRiO1WfNL3lPje23seJnJndpx-7mENe0FkMG6LL8kY&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Find the latest NVO Nov 2026 44.000 call (NVO261127C00044000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Noom Adds Wegovy Prescriptions for Members, Affecting NVO Stock](https://www.google.com/goto?url=CAESoAEBxCJF1z_eiPnGM21l_gCMk__XGp1xVhOb9IdUWHuGyqXYoVJ8uW2T-ibtugsNJBbTkEjeSKzDrMiKZr2-jPV1CmPawCAfRMyPE6JysYKfg-RxRfxDcbKr2Z_SgviIRgOJJCgK2gZJDqh6Z0ShTBDRBi7L3dPHCtNJNPGWzBOM3lsElbfa7APkEGz6s8hLtr4INLRbQrh7KVPLNwtmt8wQ&gsessionid=P8c202aCTzfAQBsFaD-psyhwFMeZtHVjRd5-Yguh46fYawWgicG3bg)  
  <sub>GuruFocus, 23 hours ago</sub>  
  Noom announced that members can now obtain a Wegovy (semaglutide) prescription from a healthcare provider and fill it on the platform, a d.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.87 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 40.55 (+0.8%), 50d 39.41 (+3.7%), 200d 42.59 (-4.0%); 50d below 200d
Momentum: RSI(14) 53.7 | MACD 0.196 vs signal 0.113 (histogram 0.084)
Returns: 1d +0.2% | 5d +1.4% | 1m +1.0% | 3m -12.6%
52-week range: 35.29 - 63.98 (now 19.4% of the way up)
Volatility: ATR(14) 1.06 (2.6% of price) | annualised 20d 38.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 180.04B
Valuation: trailing P/E 10.29 | forward P/E 11.64 | P/B 5.51 | PEG n/a
Profitability: profit margin 33.9% | operating margin 50.8% | ROE 58.4%
Growth (YoY): revenue +5.6% | earnings -15.8%
Balance sheet: debt/equity 61.7% | free cash flow 32.75B
Risk: beta 0.37 | short interest 1.3% of float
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
Price target: mean 44.69 (+9.3% vs last close), range 38.97 - 63.33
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

- [PG Jan 2027 165.000 put (PG270108P00165000) interactive stock chart](https://uk.finance.yahoo.com/quote/PG270108P00165000/chart/)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Interactive chart for PG Jan 2027 165.000 put (PG270108P00165000) – analyse all of the data with a huge range of indicators.
- [Newell Brands stands out among competitors—RBC Capital](https://seekingalpha.com/news/4678593-newell-brands-stands-out-among-competitors?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  RBC Capital upgrades Newell Brands to Outperform from Sector Perform and raises its price target to $12, citing AI adoption and market-share gains.
- [Procter & Gamble at Morgan Stanley conference: share gains build By Investing.com](https://www.google.com/goto?url=CAEStgEBxCJF19Sz8gpcur8NIFYZk_1yxVmJMkvKesfLF3cUXuUmuiX8Wsk0-As0X6bcUKTo4ym-dqJBrt__mhx75U0Kny337FuYaMcJXqmVFG0DC2lAylW5nsqvWmVpr3a_0FGmMgApbrR_ANO5_eGiXYyfOZEe1OxI2UzSfHniDBc1NrqxQofoCcG52asQWIAcgNAueh-_p7d5jRIGOLo6pc-OL0nHBNkEdMMWJvwQTmslB4mBbyDPOQ&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>Investing.com Canada, 7 minutes ago</sub>  
  Wednesday, 02 December 2026 — Procter & Gamble (PG) used the Morgan Stanley Global Consumer & Retail Conference to outline a broad turnaround plan built on...
- [3 Dividend Stocks to Buy Before 2027](https://www.google.com/goto?url=CAESigEBxCJF16H0xGWSRMYzbaKABzVYdhCoABgr99MRd_GTL1zMyRnvtz7ynLT766zgUH7ewHKFpHynZT308l2XeQIXgqJKM1z27q3h98nanM6qbrnLKNNCj8phRR75iVM1tYyu4rvbtAumcKQ29Zd-Upvu8Yi5QPEW3MMSZVa05fssoIeE4V3fg8YAjHM&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>The Motley Fool, 22 hours ago</sub>  
  These three dividend stocks yield roughly 2.5% to 6%, and that income arrives no matter where the market goes in 2027.
- [2026-27 boys basketball area rosters](https://www.google.com/goto?url=CAEShwEBxCJF1-0lg34WUU10ewS4zqx0Uxygt3iLn-WiA9Aft0x_0F9O4dVIYljHhEWlqxZILTicKdI8vgOj7xsfc0wHl9NTEbBOD5fQe5QJawcLXj-5slKzNMPtz_NX0DAaloHg8ZkOVvpIdiggsSz6xV8ulqdHtWlY_o6uTCLJx9CLYtw4QJ-fV8M&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>News-Herald, 15 hours ago</sub>  
  Chardon. Coach: Shane Quin, second year. Last year: 13-10. OHSAA: Division III. Starters: Luke Galfidi*, 6-1, Sr., PG, Rocco Tarantino*, 5-11, Sr., SG,...
- [What Is Driving Procter & Gamble (NYSE:PG) Shares to a Yearly High?](https://www.google.com/goto?url=CAESpAEBxCJF15QtW9h-MOWNQl5stRCRJsO0n8SNoc__7BltWBslVQJb8eSjfyudt2LHdggf92xOCexc5xrDAxymTP46TB4Xpo3eOoJ6bplvKl0hW68V2NAWpNk62V-IyMpMjqODIUSuidAOTUuGo4VnkWfuhDFZNYF8C67lu5qBrgUrOwrXbYIxZUizDpQQlTMcEgp_hLtFeoxxsdAjSuEzOHIl4xs8FA&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>Kalkine Media, 7 hours ago</sub>  
  Procter & Gamble shares reach a yearly high after a TD Cowen upgrade and an Investor Day focused on AI and supply chain change.
- [PG Dec 2027 125.000 call (PG271217C00125000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScAHEIkXXoTIdaQVaxP2fYRfI2AS6ehl8FqxLg3yqbT52VzBVWSk04lk1R_gpqdm7V_hp31N3rRJXVwpObEwi6Q3WXbnUtFp6Y66tGxwkkzqZBv1BH9L-zGShiJJZVbhEJz11-jBvMXkoVGSTvoPuanU&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest PG Dec 2027 125.000 call (PG271217C00125000) stock quote, history, news and other vital information to help you with your stock trading and...
- [What Wes Moss’s Retire Sooner Method Says About Living Off Dividends](https://www.google.com/goto?url=CAESzgEBxCJF1yMkwBG6L83w3BII2piNmlJ_lxxjg18yzSCtgmIBqPUOw13v4N5h9gB48fFRwYrxGk06g62cShj-PF_tqaXFq1u-AI8l7O-oGlnlszX93CLk4q1wFdRZ0tjqEHpEG9peXFiIaz8c0d2L-D3utRoj_f3fUHripynRhNNtefnWfjQ4CBw3dPJORn2-iVAPZ3J2Dv9UZ0wtBX8z3VKcnbrzR0QJE9BMfSiwMXaukuV4qdWNOOkjJUq3fzMWoFxbUuMvppYMDXLIub8BFw&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Wes Moss says a dividend's growth matters more than its starting yield, because a raise every year beats inflation and builds retirement paychecks.
- [P&G Shares Get a Street-High $193 Target as TD Cowen Turns Buyer](https://www.google.com/goto?url=CAESfgHEIkXXIuFK-enj0qHvF6y2ErOJJEpfh_WkFwQJ6iGBIx575R98fgpkgHuUYN-rJ8U80XvMiF3ZVV0iauUUtdaKNzNsQDXiFfC2rIQr5kB7YEJvNFeMVFPzhYnG6W0UiA5JNHuv5DJzoMshICpHi_mx6HfolUpRjxGBrHio_Q&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>BigGo Finance, 23 hours ago</sub>  
  TD Cowen upgraded Procter & Gamble to Buy from Hold and raised its price target to $193 from $180, the highest on Wall Street, citing U.S. retail data…
- [Bengaluru woman shares how she manages life in the city on Rs 27,000 monthly budget](https://www.google.com/goto?url=CAES0wEBxCJF1xJd--5aVTvdylhKeqEI8fLMi-ckNLmqFY_RyLG9wgGJQ7_DrJVtXkbi8Ub44lEE6kYaSuzu06uAE16wqkeRVgebSgOpKiWiVzdmTeYfaUCi5XigshNX23laqp2GZyQczPKcH_lz6DH2WMqMMgMsvCgdH0yAn1VWCyeckIwFzknTLe6aIbvfb5NKGo7pEw5lvkA52Y6GkumOFHSvMamSIt-PgATQxz2ha_MxJgMN7mZZMltcbaGut-oDooJgptmGlrLjis1j4NuN2uu9v3p0&gsessionid=omegfoELFGa1tGdz_So47UEC-50jNjAi1Z4oTouZmv7FtCaPLnjQwQ)  
  <sub>India Today, 4 hours ago</sub>  
  Rashika Mane shared how her Bengaluru expenses reached around Rs 27000 in November. Her breakdown highlighted the impact of PG rent and Diwali travel...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 172.13 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 169.99 (+1.3%), 50d 160.39 (+7.3%), 200d 150.70 (+14.2%); 50d above 200d
Momentum: RSI(14) 63.1 | MACD 3.352 vs signal 3.692 (histogram -0.340)
Returns: 1d +0.1% | 5d -0.2% | 1m +5.2% | 3m +16.6%
52-week range: 138.04 - 173.23 (now 96.9% of the way up)
Volatility: ATR(14) 2.75 (1.6% of price) | annualised 20d 18.4%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 398.96B
Valuation: trailing P/E 26.08 | forward P/E 23.17 | P/B 7.34 | PEG n/a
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
Consensus: buy (mean 2.04 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 5 strong buy, 10 buy, 9 hold, 0 sell, 1 strong sell
Price target: mean 177.26 (+3.0% vs last close), range 151.00 - 197.00
Recent rating changes:
  - 2026-10-26 Barclays: main, Equal-Weight -> Equal-Weight
  - 2026-10-26 Piper Sandler: main, Neutral -> Neutral
  - 2026-10-23 Freedom Broker: up, Hold -> Buy
  - 2026-10-23 UBS: main, Buy -> Buy
  - 2026-10-23 Citigroup: main, Buy -> Buy
  - 2026-10-23 BNP Paribas: main, Outperform -> Outperform
Institutional ownership: 72.1%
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

- [RY Jan 2029 135.000 call (RY290119C00135000) interactive stock chart](https://uk.finance.yahoo.com/quote/RY290119C00135000/chart/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Interactive chart for RY Jan 2029 135.000 call (RY290119C00135000) – analyse all of the data with a huge range of indicators.
- [BCE Inc. (BCE.TO) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/BCE.TO/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest BCE Inc. (BCE.TO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [GBFH vs RY stock comparison - side by side](https://www.google.com/goto?url=CAESaQHEIkXXxc6ioGqWcAqpcJtxY0b-pXOBSiXKcDys9WGjHrhhCQUCKBz3AZNQ8t9KKWK4bBGAZpkTWU-aWretZBckVyXKL0ecbvK0Wzvj-NQpZhPmCwHYXxUHdN-mnxotnwT_EWD9C08sNw&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>Quantisnow, 13 hours ago</sub>  
  Compare GBFH and RY side by side: market cap, price performance, sector, SEC filings, analyst ratings and insider activity.
- [EPCOR Utilities Inc. completes C$300 million debt offering](https://www.google.com/goto?url=CAESygEBxCJF15LM0YhYYpDvY-QYZ02OA66_75rDBTqSeZhkuFKl7VMl-9iAKAQcSf9NuY-Ans3lDfDNq3DTyGELjzJTDJqvmirPVVVAQjB2zKXw_lWmy-CdjOCJgN6dlErk0XWn_I4WT1NOmSf4xH2fwsm_cQExZeYyq-Y-4uDXZ7vlTm7ict_MolcQJ4KnVfzqOpG_n0RJnGr-A_WdfCsG9FjwvEfrd-fr31veAFKL5bXUHjt1dSKtz_DE-uWa8IZm9ZJFqQIO4Gr3MucO&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>The Globe and Mail, 24 minutes ago</sub>  
  Detailed price information for Royal Bank of Canada (RY-T) from The Globe and Mail including charting and trades.
- [Why Bank of Montreal (TSX:BMO), Royal Bank of Canada (TSX:RY) and National Bank of Canada (TSX:NA) slipped on the S&P/TSX Composite ahead of the big banks' fourth-quarter earnings](https://www.google.com/goto?url=CAEShQIBxCJF1_AAfNQCtWHuG6DkhTg6A2Ei4Pq1r7k6UbNsKKM0ouvIiUQgjOY0PqnLgUxjPF3kRgkKEe_3Jd-xQaQvGmK9QgkzUfOJlcOag8M04wsmFSSPToVMX6qxIC7SdjgUG5C8x7i0775zl_tFXVE0ZjEXJslfFbZGiSLulZ-VJE4Rr9nu9Pc-IE0omPUTRsYuyH8-vlOxYJ6jHK5AvZeyvYqnwLky_HDPdt6G6RrEF_OBVB7qnHXYP0PG5Aqt3llOJjBfeamwHJ8HDyPBd4-4pgS5bQK8P8xGR-clVrekV7FJspxHKhsuf4ZxZ-z_UmoRiCm4NJ_oRhhboUOBjnSxMNMHbE4&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>kalkine.ca, 3 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [National Bank of Canada (NA.TO) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZQHEIkXXrEs-Lv_WQ92exb1q7pdPYtt0Dni_H3iu-KhBkJqKenyskKT1v4-SDT1u6hYBNu1RAM_wdI_3FjiuvbEs1eqT5mDiXMRgj8qTfimPlYOcB97tOeXR6PAjTQsI2GgwlCo1&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest National Bank of Canada (NA.TO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Royal Bank Of Canada (RY): RBC notes return 150% of Russell 2000 gain, 10% buffer](https://www.google.com/goto?url=CAESkQEBxCJF14qtCOz11XuGn6Sy_1ZAL_zcdCna9lGnnREXYTI6nN0_IIk3MdbxmUYN_A5aDdh8rhMQ2Yz9tt0LtfyPEgVjfLojYwzZ5ahxWpBGiEtHYjLdWOLypcfAcLq-ME60emyvNmWv5qe93b9w1BWnBJeb3sd54MPbRVLCSFkUo1sWhsvRdGxQ_akEajTO2CWi&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>Quantisnow, 13 hours ago</sub>  
  Royal Bank of Canada is offering notes due December 21, 2028 tied to the Russell 2000 Index. If the index finishes above its starting level, holders receive...
- [CIB commits $121 million towards housing-enabling infrastructure](https://www.google.com/goto?url=CAES0QEBxCJF10ICIvhm538EzbqeYFKlWjWyGAt3Ss3aUiu-Vv2YCudXJy7I8FJjRyOE2ZRccb777Lm89NoE92wSQDpXN4P0QPBT_BRTZkr1VDEBAuX5uqG8h982jxv8YkpUOB8EBc28zYyx2MK69IrN_B3CkKv7p9JEuiZxMskNFCs4n84YpYtQHkcTKIHpNMxnNrc9_XAhJlVPhP4hwRXkcetWLqnGVw4VZd-Lk-Y7VJk4PFgQONq4vgEjCS7C28eFa47XxBxuIurw33GPB2GpUr801A&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>The Globe and Mail, 31 minutes ago</sub>  
  Detailed price information for Royal Bank of Canada (RY-T) from The Globe and Mail including charting and trades.
- [RY270115C00175000 interactive stock chart | RY Jan 2027 175.000 call stock](https://www.google.com/goto?url=CAEScAHEIkXXkCwrCnWek-BKpiCaYysG8aSTi54i_CMgSuv44sFomfWj6RalfzCEatOJGai2lVMP6kUwa-HMjYd-obMPhvuRUAz4tbUUmTR9PszOjc_ipyVyGa98XsbDOOLUeNVls6rER4RPRLWahQFrFyU&gsessionid=StedqDFxjgWRbqdpbamna7xVF48AU9c9VWTzprHjOX7MrN5Xw8W-cw)  
  <sub>Yahoo Finance Australia, 19 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 186.61 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 195.15 (-4.4%), 50d 197.22 (-5.4%), 200d 192.13 (-2.9%); 50d above 200d
Momentum: RSI(14) 36.2 | MACD -3.932 vs signal -3.039 (histogram -0.893)
Returns: 1d +0.7% | 5d -1.3% | 1m -8.8% | 3m -10.2%
52-week range: 154.43 - 217.87 (now 50.7% of the way up)
Volatility: ATR(14) 3.64 (2.0% of price) | annualised 20d 25.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 258.35B
Valuation: trailing P/E 16.31 | forward P/E 14.65 | P/B 2.71 | PEG n/a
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
Consensus: buy (mean 2.21 on a 1=strong buy to 5=strong sell scale, 2 analysts)
Ratings: 4 strong buy, 4 buy, 5 hold, 0 sell, 1 strong sell
Price target: mean 204.01 (+9.3% vs last close), range 182.81 - 225.21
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

- [Teva Pharmaceutical Industries Limited (TEVA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TEVA/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA) · -1.68% · -6.60% · 13.48% · 25.95% · 47.12% · 380.56% · 4,237.66%. Key Events. Baseline. Advanced Chart. Loading...
- [Teva Pharmaceutical Industries Limited (TEVA.TA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TEVA.TA/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA.TA) · -3.84% · -2.29% · 37.42% · 26.66% · 46.21% · 384.09% · 63.74%. Key Events. Baseline. Advanced Chart.
- [Seagate’s CEO Is Selling $50 Million of Stock With Shares Down 48% From the High](https://www.google.com/goto?url=CAEStQEBxCJF1zn0sNh8PGz9R8cTD2g9MWzJHqQ2uSbCJjx2zKDy8FdsC0zmE4n3yQjAj6E_5CvuYPtuHY7QyaF6oGrQK2hnvTi_0X3oLUYj0nqMBwuCzaxWaZSF_hzf2AF_eehg5QpYFeRAoTTwSjrSDrYHBggo1LibX-gpJD6E4U5x-sFOgAEmEvsCxW63ghEqH8fzp5iRfPU4mjZfwWc2hIPoiQj-s7yacE0BZQ0X_EHyp6rjH015&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  Seagate Technology (NASDAQ:STX | STX Price Prediction) chair and CEO William D. “Dave” Mosley filed a Form 144 on Dec. 1, 2026. The notice covers a proposed...
- [Teva stock gets Overweight rating, $50 target from Morgan Stanley By Investing.com](https://www.google.com/goto?url=CAESuAEBxCJF15fa086J18q3bwLoEGxc98ZFVl2ghK7i9_xz47m7DO0HJR6U0eFWxq4jM-cVjcFevSal610pOnSMbtsgXGiFhFbqgEvyMbxKryYfMFkffabHPee-Pbx8bTwqwc5u9YubC-7hmm-FocJLlsDW7NCy3KQ7A3xpg1qZczHQi5NiKv4eyiNxSUWYhO4RmwPVpdtXGjV02KLinT4_BktncccDFfo5nyD54wQ1d-L-hfxwHfmohyUv&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>Investing.com Nigeria, 23 hours ago</sub>  
  Investing.com - Morgan Stanley resumed coverage of Teva Pharmaceutical Industries (NYSE:TEVA) with an Overweight rating and a price target of $50.00,...
- [Teva Pharmaceutical Industries Sees 2027 Growth Despite AUSTEDO Pricing Pressure](https://www.google.com/goto?url=CAESoQEBxCJF17V2kXoQivuRosK2zRoZoqoPLEkN16UOORuFVPyZBcUaxsaeFbHb34vLtKvQ0R5vqgUXc92uDAflrbnzTqatHAxdGvlwT9TqhmvWyQCpwTTz_VxJZjc9xocWNlJVFub0VSfCjtPeepLlmxe4eCImtYvYzsXdop5dCy5YwfjkThd3Nq_4nilTrBfXCvmwyf7l9Wg75TAsx83DgTySrg&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>Yahoo Finance, 1 hour ago</sub>  
  Interested in Teva Pharmaceutical Industries Ltd.? Here are five stocks we like better. Teva expects revenue to return to growth in 2027, though negotiated...
- [Teva Pharmaceutical Industries Maps Immunology Pipeline, Targets Wider WELTRUZA Access](https://www.google.com/goto?url=CAESzwEBxCJF1_X-2mAHhhs7v-PsL6ycCrt8odSPC6cYemzCzwZuNYjRA8KcPq7YuhVg9j5DFOUyHqCMFMScHUO7kx7Zi3B3ZjzHYLajcL0Yvl-jCSTD5OPLkzkRawr9kdRIoOuWnM9XgbEO767lxVMiyCnAU4847ntLLYHm1-BSQGlmeE3XHvFyLbRr5qn0O7_nT8xlT_r8HSyXOz3uugBQz3BMEAiibOPcxM8jOiuudwK131eiYQz7VvHmlGpkebCr3XgEv4k8fadrm41_rWn8mi0&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>TradingView, 23 hours ago</sub>  
  Teva Pharmaceutical Industries NYSE:TEVA is advancing a pipeline of experimental immunology medicines while working to expand access to its recently...
- [Morgan Stanley Initiates Coverage on Teva Pharmaceutical Industries (NYSE:TEVA)](https://www.google.com/goto?url=CAESyAEBxCJF1xaxan6-tQufSnK1b9eiDjGbSpFxGQr9zV5tYCOSDCiWG_p_vAklS5Rd4jxFAeXsTSFC6W7aAUTB6_lupo7FOmcLS4IDmUGk5tktXcZf49bUbTbgLyau0hV7VjXXuHsCBgE_0T5BTxRXn86oqdbfTydtB_HoeXZB6jC4xzFrZHCjnareYuTjRcAGQ_thc79cl_R0tDC1flenLwJV3AwxWaMNmgxDE4usfy-jd9dU93VQI-cjceLOmRs39Lr6c_ILi8l4GA&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>MarketBeat, 23 hours ago</sub>  
  Morgan Stanley started coverage on shares of Teva Pharmaceutical Industries (NYSE:TEVA - Get Free Report) in a research note issued to investors on Tuesday.
- [Teva at Citi annual global healthcare conference 2026: growth plan By Investing.com](https://www.google.com/goto?url=CAESugEBxCJF16aROCC_iymTHBih7JJwoz-zLL6aRn_rZEVdYx29VJ15RwS2hE0DKuBDun94wHSfQrfauveyqr35eiuPHXZGi1DtNH-Wrt-0PCWMKh_WAsBaW6VgxMqt95bUy1tMksfBva9N05m5P_HuljI6J1sEgkTMkLvR7pDzhJ10Zb651IcZR9ytasForro6pKJ-IlbKz7ybeR3uRnXbNj0IrN15p2mDlsI2eIc2xp-pLOdW-2PVzHCEnrQ&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>Investing.com India, 14 hours ago</sub>  
  Tuesday, 01 December 2026 — Teva Pharmaceutical Industries Ltd. (TEVA) used the Citi Annual Global Healthcare Conference 2026 to present a broad growth plan...
- [TEVA Dec 2026 37.000 put (TEVA261204P00037000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXdQCvwxnUHQ-0w2YbqgH2u_4Nor2J9MsFRatTgkYssFLezXZTRLNwptpseS3N0sdzM4AOhqytqic3n4xwfZK_g6LvVdZ7GoTjPOyW5Fjy2FIUmVwUHXlpr9rTXRgEVEdtmSlygQdyaLl3IbQ3bXnzCmlb7Qc&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for TEVA Dec 2026 37.000 put (TEVA261204P00037000) – analyse all of the data with a huge range of indicators.
- [TEVA Dec 2026 50.000 put (TEVA261204P00050000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXQExjnfkZ410mzLKth3q8foZMTpga9IqzM0WsLI6gJ3dyox_kfNoqKTdUgXOa80PrMRPWK9hMqBw6wK-LZ3xeoGitGm_TRUwsE-NZb1KWvHpc_C6sBnKkHpbg2L3wO5cmJNatjmUDWsqbREvWspM&gsessionid=FLQ-i5llomZhzDTLybaB903UHohZ-UL0kfWCrV2jp-HrSPx0eJnbdg)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest TEVA Dec 2026 50.000 put (TEVA261204P00050000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.72 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 41.36 (-4.0%), 50d 40.71 (-2.4%), 200d 35.44 (+12.1%); 50d above 200d
Momentum: RSI(14) 44.1 | MACD -0.381 vs signal -0.075 (histogram -0.306)
Returns: 1d +1.0% | 5d -0.9% | 1m -2.4% | 3m +5.9%
52-week range: 26.88 - 44.50 (now 72.9% of the way up)
Volatility: ATR(14) 1.36 (3.4% of price) | annualised 20d 40.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.35B
Valuation: trailing P/E 92.37 | forward P/E 12.69 | P/B 5.81 | PEG n/a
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
Consensus: buy (mean 1.56 on a 1=strong buy to 5=strong sell scale, 15 analysts)
Ratings: 5 strong buy, 9 buy, 2 hold, 0 sell, 0 strong sell
Price target: mean 50.47 (+27.1% vs last close), range 42.12 - 57.00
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
Distinct insiders: 0 buying, 10 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-20 FOX CHRISTINE (Officer): 28,229 shares, 1.10M
  - 2026-11-12 SABAG MARK (Officer): 44,710 shares, 1.97M
  - 2026-11-11 DANIELL RICHARD (Officer): 45,003 shares, 1.93M
  - 2026-11-10 FRANCIS RICHARD D (Chief Executive Officer): 250,000 shares, 10.56M
(16 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [TM Apr 2027 170.000 put (TM270416P00170000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/TM270416P00170000/chart/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Interactive Chart for TM Apr 2027 170.000 put (TM270416P00170000), analyze all the data with a huge range of indicators.
- [TM Apr 2027 185.000 put (TM270416P00185000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TM270416P00185000/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest TM Apr 2027 185.000 put (TM270416P00185000) stock quote, history, news and other vital information to help you with your stock trading and...
- [A drug-delivery company adopts an AI hub for investor updates in English, French and Spanish.](https://www.google.com/goto?url=CAESrwEBxCJF17EvNhwe7zCJ_Oq1mLAqWocSgPYVDA2KC3gKKpCLLbcxX5Mshk3rZsuEu2dahDWjqvO6pm5pfIrbd21NUboXtMnr_iiRJEhXjJx4GHsitVXddmrpHmQ-dr48ydMbnrhDBFMgPpqOOP1TvyGi5BuO-HcGZlg83T3gbiFmoXH2-shgpB2DFURKBPJf9rpuENTXYRFAC6s0lSJvRKDk14Qm9goUxm8buX5tyu3k&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Stock Titan, 8 minutes ago</sub>  
  Rapid Dose Therapeutics (RDTCF) adopted the AegisIQ Investor Relations Communications Hub, an AI-enabled platform for managing shareholder communications...
- [(SWIN) Daily Stock Insights (SWIN:CA)](https://www.google.com/goto?url=CAESjgEBxCJF1__JPdkqWtw4fJyz-Jklul1YXDrgLXc_v9onc5zNo8TjeHUS6LkmJcMe6pcuFPZprSMMfZlnd58hdJ5aq-pANOfbRA-6-C13gP04JdUoK7D-S9GxpbNCPhnbjwJ3OvWR6yQaeZkWDRQFHcQDnag7ctf23TT0Rbbi_3Kw52DUp5_w5Z8yTLIlA9vM&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Stock Traders Daily, 14 hours ago</sub>  
  Daily Stock Insights for HAMILTON CHAMPIONS TM Enhanced U.S. Dividend ETF (SWIN) Featuring Buy and Sell Signals.
- [Live maps help drones, vehicles and robots plan routes during missions](https://www.google.com/goto?url=CAESrgEBxCJF1zxgq834PsmtP4TuD_7-j8HuzBGif4fqRqOytMZaBW__yWkcsTt0X-H8otlDjSv80MlVxbm5Yrz5Ik6gM3lU0PuOJyyor-hYSN_Gy_S30xBJfDVYxDUA4-0LPna1xug7AKSl-XBrovOHS96GMZ62kCHxTHOWFBsEV5_ezsD-vMrNdUyuY8pKs9RX3ktnbmTnsbygRVsBOyXr0JTWRoiRIr3RlvlPR2zt0Xk&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Stock Titan, 19 minutes ago</sub>  
  MicroVision (MVIS) launched its MOVIA Air mapping bundles for customers who want to view 3D maps as aerial surveys are underway.
- [Aible Minimum Viable Agency(TM), Built on NVIDIA and Benchmarked Across Dell Technologies, HPE, and Independent Testing, Delivers 1,000 Times More Cost-Efficient AI Agents at Scale](https://www.google.com/goto?url=CAESmQEBxCJF157zZp_8MPwU7hHEvNJ1N9wt0VazqML1HmlR6AoJEaoRySAcLpe4l3YikdOZYXNBzfOOIIGmtc4hdpKNNTnJyhmQc35wIg0SmOwXCthdtXuebKTUOa1re-6bowu-W0eN4GX2mHF3zz86ZfNkD4JIr-OjJy05qYb_vZ7ShEf7I6DE3W5ZZRpu60Bt73tybJUMq6FvySA&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Unveiled at NVIDIA GTC Washington, D., benchmarks with NVIDIA, Dell Technologies, HPE, a US telco and independent analyst, Signal65, show MVA agents running...
- [Sensex Today Tanks 852 Points | Nifty Below 26,700 | 5 Reasons Why Indian Share Markets Are Falling](https://www.google.com/goto?url=CAESpAIBxCJF17_75MO85vgtgmAlsapBNSqWoVGb6N2Uicw-RM49JUg1coygUfxR2c1B6EKwTcHPpcopf1I_Bsg1BlDFEMmQ1rRd1FE8Y2MZ5xWbCn5l59fQhs5DCAgNkTIDsJsjRE-GRTPh0K7cRadDN7TDqKLZMzVkdMuoG-1UeEOZfU_egaPVxYA-9juCnhm1QqB1lya2sciX5LP0c-EecOqqAKaA4ewagvdtYyEy-DRSSAwjCT_NH7BXKHNqbtG_DaUnUD6vHAFmkWJXc555vJlTrfUJP3vgpQUuAW4eFwQfXPBCaLOESmwRIX7nuxJZ_1OohUFpwnvuIdKW0ZhYy-EuYRl64B539OqXz52tlIdNoh9-dje7yl8UsOsG1s3k6z0hYfcj&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The BSE Sensex ends 852 points lower, while Nifty ended 223 points lower, down at 25670.
- [When the Price of (SMVP) Talks, People Listen (SMVP:CA)](https://www.google.com/goto?url=CAESoAEBxCJF14z3-UXUjOd16femX7CDMoEkwz-M0Gpj-GC-gwnklw-tDNyabloG-ZzRB10b-aDSK3VGrFKtFbZ6ELYp86lTDf5nn8PIjYLTFSobLtp_JhaYa0wSgBJix2slsapqcMcWqdSJIU0oJa43P1-9JPLdamtpPFbbP7_yMpd9MVsE6ehhTfaTaSiqwfPDksK_E11P5PCjOKWlao-YUFro&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Stock Traders Daily, 14 hours ago</sub>  
  When the Price of HAMILTON CHAMPIONS TM U.S. Dividend Index ETF SMVP Talks, People Listen.
- [A heart stent for larger arteries gets its first U.S. use](https://www.google.com/goto?url=CAEStAEBxCJF16mNghQQzKrowFu_bzFZ0CxoMaBaSRYAFLV_worM6NdaSoxdgFuyZxVgc3lOpCKx__kHigI_uDzxD8TimNltyjOJe1LPQ_ci0VC_cTeHTSiM2Xp-6Wrr86qd6EOfRIRVkkD7CjJoKFgHSZdYm62vnkJSCylSDcaAj2g8QofJ706lWvCR9P-ZfdpA0jIVmIQoLf6mml1obwDeP36jjds1mGkwrsCmVIQmmqFwQAAEZfU&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Stock Titan, 3 hours ago</sub>
- [Sensex Today Tanks 916 Points | Nifty Below 25,700 | Nifty IT Index Down 1.8%](https://www.google.com/goto?url=CAESjAIBxCJF1z4-9gYp5WIbgXY-0CUwSbznvq67iRO4CVXVJPVr39vlWHxAtZ5vZkJq2NgA38zaY4NHedXmrT4lCJGf3NF4PUUtPWPz3xPZWKr7XlEvxZmNByWWQj5_ocEyNd3CAkfl6BuXX8HigvJFcvtu-H9yJ5oIgsJ3DoaeDarI7lCrBHZUxo5KmHhC4HAzVlSxrWBiqwQNX6qU2brjLigDIZRWouc7JF4KcVifwZpzhdR778GK43iwIb_DbQaWLpNNA-XCCgAZugNs4adHCnx5Hv3or7IF52MU5Dcxm2fPmMZN-kUN28RuAVNnjdTcJ-GMwkXyt0w4roVUIMspopE10AuyAy-5QRrqEqmM&gsessionid=lRh75HmRrq9Tb9DslihdcI95fm7NSKQ5GqaLpY10LvT82jHRa_zM4w)  
  <sub>Equitymaster, 10 hours ago</sub>  
  Asian markets traded higher on Wednesday, extending the rally for the fifth consecutive session, led by gains in technology stocks amid renewed confidence...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 213.05 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 212.49 (+0.3%), 50d 199.27 (+6.9%), 200d 196.28 (+8.5%); 50d above 200d
Momentum: RSI(14) 57.4 | MACD 3.737 vs signal 4.284 (histogram -0.548)
Returns: 1d -0.3% | 5d +1.5% | 1m +8.8% | 3m +7.4%
52-week range: 166.50 - 248.29 (now 56.9% of the way up)
Volatility: ATR(14) 4.03 (1.9% of price) | annualised 20d 40.5%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 250.04B
Valuation: trailing P/E 9.66 | forward P/E 13.50 | P/B 16.96 | PEG n/a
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

- [ExxonMobil: Growth As Promised](https://seekingalpha.com/article/4973878-exxonmobil-growth-as-promised)  
  <sub>Seeking Alpha, 21 minutes ago</sub>  
  ExxonMobil (XOM) stock is a strong buy, as it promises 10% production growth, supported by low-cost opportunities in Guyana and the Permian.
- [Does ExxonMobil’s Cash Really Cover Its Payout?](https://www.trefis.com/stock/xom/articles/630428/does-exxonmobil-s-cash-really-cover-its-payout/2026-12-02)  
  <sub>Trefis, 51 minutes ago</sub>  
  If you own Exxon Mobil for its dividend and its buybacks, the question behind its new outlook is whether the business makes enough cash to pay for both.
- [Fund Update: New $35.1M $XOM stock position opened by JOHNSON INVESTMENT COUNSEL INC](https://www.google.com/goto?url=CAEStgEBxCJF13VTbO7iG4lf8JRktTDI_5DrkAjoMV7UT4wcF_uHeQYwlOdcwXHT_4YuMPAWhsDcdRFpIhDicgonfu3D4kkYd2spaSELRZQgBe8Y9dGe54ohTal9Mwu8L59h46Ywvezk-thNxACQKFlrf58xVAxpzDiaME6Pnv7RoqgPgD1WqtDJd_zvs9GpK-170ML1TZIH8jEMr24EimxUvLVLhU7SEN4fCOZTU2NAmrajs9B1cg_Djg&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Quiver Quantitative, 3 hours ago</sub>  
  JOHNSON INVESTMENT COUNSEL INC has opened a new $35.1M position in $XOM, per a new SEC 13F filing. T.
- [ExxonMobil 2027 Ambitions Hinge on the 'Open' Strait of Hormuz](https://www.google.com/goto?url=CAEStAEBxCJF18JGta1avXH2SMEplr8jFLng0r_89gkci4oR9A62SeROC5o02JRKQTOZ7hQ8yuEvcNjGCQfsmzM9MVHeE2sSclAKpeNDpGJNY0AaFPSdRtRltAroo9d1b5lnU72oaQEb6JUxbUWHAVhEp7hwSDUnwm1GcouCNNxQGhHTMBsFs9r_PXBOck5oAG-LZNnmFq4S1OccUFhn8yIl3l_M9fcflchbUbdj6n1AELEGPvyYkyI&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Benzinga, 2 hours ago</sub>  
  ExxonMobil (NYSE:XOM) shares traded higher in Wednesday premarket trading after the energy giant outlined its 2027 production and capital investment plans...
- [XOM Sep 2027 230.000 call (XOM270917C00230000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXIEqZa8YJHVkEG3vpPN7kkJLqJLj5G83w07pxjVw4GiwymPD9QRbTSfSfAuSYkbjJdm6RXtoTvfXQVrmfJNkB-TgBMVB-FCARWtPO_Pq1vvCa9SmGY7KrJ8HiEHK57kHIaDbcA5qyd33mW8yX&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Find the latest XOM Sep 2027 230.000 call (XOM270917C00230000) stock quote, history, news and other vital information to help you with your stock trading...
- [ExxonMobil targets $25B earnings growth and $35B cash flow growth vs. 2024 by 2030, at constant prices and margins.](https://www.google.com/goto?url=CAESpgEBxCJF14eMQyoeQUhvtMcBRQZ1XpvrenJ7u-BuxdkaOSlE9CRggjlFEGE3X_-lRd5iMpBOx5I-J0MMqmT02tN6Rybc08ap4esFqG4P6tNizUS-cgUdAhJI8CNcembwupI-NXJvDFkEyEHv7XvZS30Pge6Jd9yZ0kUPYDC4AOFKOOHzGYXIQBrwCcNqCBjfuccXgSzV6nFh0LpayvqrMhPEQ0ILqNVb&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Stock Titan, 16 hours ago</sub>  
  The 2027 plan includes $28 billion to $30 billion in cash capital spending and $20 billion in share repurchases, subject to reasonable market conditions.
- [Is ExxonMobil Stock’s Next Growth Already Underway?](https://www.google.com/goto?url=CAESqQEBxCJF11OCayra5uMT7JXNQ5QnrV1JSJlddJjVTkJMvs15KrwLLsqbGu5lN-l6r_eMBdlpWFDV8kASzK1eFV9uv_AncLG1eLiwudTRSdmcDhobNF1XhGijF0o5X6WNEDZuJQmwI-wg6jYEXtm1l1uUrcCAVBeTYiZ65ZueLBWAY2ReL4wIzib-ztuJ3Qd_GWlmbjYwJbszj6G29uKUxeoKMeuYf5rqnRsB&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Trefis, 21 hours ago</sub>  
  Exxon Mobil stock closed at $161.50 on Monday, about 13% below its October 30 high, after a year in which it returned about 44% with dividends counted.
- [Exxon plans to boost oil production by ~10% to 5M bbl/day next year (XOM:NYSE)](https://www.google.com/goto?url=CAESoQEBxCJF1_d97GV9UFtJMvjMzMyV-i2EKiDCUnFbhGvhr-0BVRoaC9uZT_Ox_PRKw8xVP4WW_I_dCJtTCCsB4gRLEJJwICnZ-JCNANwDkuvJ0poU_jx70vNsuCKKzBCPYUIY7NT1KPqJxG3VV29gk1Rnpe6Gf46DTQwWk5lwIeqfhTqGPmDkyw1tt7mJMcvDLYQp8G_vH2SsM8cTwLHxfhkvmA&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  ExxonMobil said it ​expects to increase upstream production to 5M boe/day in 2027, ~10% higher than 2026, while reaffirming plans to deliver strong earnings...
- [XOM Apr 2027 105.000 put (XOM270416P00105000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXbUnfJggjVJFw5NQ-PuSbyeCjK-m1KjSaJGBZwMosh5rzQrZrRY2pKn8rkPpb23a1PW5eyQp-1_6ilg864v5vNIirh5rz5-YMq3qh6NqwuBJ4bxZCG6w0-tSk1MxUVa9Mmw4gPzh-NrTQfLHR&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest XOM Apr 2027 105.000 put (XOM270416P00105000) stock quote, history, news and other vital information to help you with your stock trading and...
- [XOM Dec 2026 190.000 call (XOM261211C00190000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXkqjmTz01tZ8-MzoLOcnM7BSFXbWgR7mJLZDQFcKVmyVCVOaKK3fRJoRULFn2IsihCm02apEMXVFg4sag_dEs52te2x5WjdMr4vEpkUSdEQvcgJLLU7K9BfrX9_vjLombrGM4UGvSu4T9hOHmlUbbBZE9&gsessionid=tgrvoCzarucaIsWKO51RhvRk-e8B-MocPuDj43Asv7Yoo9imBDkHzQ)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Interactive chart for XOM Dec 2026 190.000 call (XOM261211C00190000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 164.36 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 163.58 (+0.5%), 50d 168.93 (-2.7%), 200d 157.19 (+4.6%); 50d above 200d
Momentum: RSI(14) 48.0 | MACD -2.857 vs signal -2.948 (histogram 0.092)
Returns: 1d +1.4% | 5d +3.9% | 1m -8.5% | 3m +0.1%
52-week range: 114.68 - 187.25 (now 68.5% of the way up)
Volatility: ATR(14) 3.87 (2.4% of price) | annualised 20d 28.5%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 670.58B
Valuation: trailing P/E 16.84 | forward P/E 13.17 | P/B 2.52 | PEG n/a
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
Price target: mean 184.41 (+12.2% vs last close), range 162.00 - 213.00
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
Net: +7,724,899 shares (-282.1% of insider holdings) | insiders hold 4,976,651 shares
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

### Farm goods basket (DBA) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Flat fund flows (0% change) indicating no net demand
- Price above 20‑day SMA but below 50‑day and 200‑day SMAs, with volume at 2% of 20‑day average
- Macro data (inflation 3.7%, Fed target 4.0%) unchanged, no surprise
- Analyst view provides no rating or price target, resulting in neutral analyst_score
- Fund basics show strong 3‑year return (+10.2%/yr) and 3.4% yield, but high cash allocation, giving modest positive fundamental_score

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.85 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 26.35 (+1.9%), 50d 27.35 (-1.8%), 200d 27.44 (-2.1%); 50d below 200d
Momentum: RSI(14) 53.0 | MACD -0.185 vs signal -0.318 (histogram 0.132)
Returns: 1d +0.6% | 5d +2.2% | 1m +0.2% | 3m -8.3%
52-week range: 25.44 - 29.49 (now 34.8% of the way up)
Volatility: ATR(14) 0.25 (0.9% of price) | annualised 20d 11.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Commodities Focused
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +10.2% a year | beta to the market 0.37
Cost and size: expense ratio 0.85% | net assets 1.13B
What it is made of: Other 49.6%, Cash 47.9%, Bonds 2.5%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 40.2%, Invesco Short Term Treasury ETF 5.3%
Sector mix: Healthcare 16.8%, Industrials 15.2%, Financial services 13.7%, Consumer cyclical 11.8%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 27.60M | fund size: 741.06M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No clear macro surprise, no decisive technical break on heavy volume, and mixed fundamentals lead to a neutral stance.

**Main reasons it gave:**
- Yield curve +0.87 (upward) and dollar index up +0.97 – bearish for commodities
- Crude oil inventories +1.1 MMb (build) – bearish; natural gas inventories -24 Bcf (draw) – bullish
- EIA forecast WTI price down 11% over six months – bearish
- Fund flows: +15.7% share count increase over 34 days – positive demand

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 30.26 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 30.20 (+0.2%), 50d 31.94 (-5.3%), 200d 29.93 (+1.1%); 50d above 200d
Momentum: RSI(14) 44.5 | MACD -0.723 vs signal -0.805 (histogram 0.081)
Returns: 1d +1.1% | 5d +4.2% | 1m -6.8% | 3m -5.2%
52-week range: 22.36 - 34.10 (now 67.3% of the way up)
Volatility: ATR(14) 0.47 (1.6% of price) | annualised 20d 20.4%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.40</summary>

```text
Fund type: Commodities Broad Basket
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +11.9% a year | beta to the market 1.04
Cost and size: expense ratio 0.85% | net assets 1.94B
What it is made of: Other 50.0%, Cash 45.2%, Bonds 2.7%, Stocks 2.1%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 41.8%, Brent Crude Future Jan 27 11.0%, Invesco Short Term Treasury ETF 5.8%, Mini Ibovespa Future Dec 26 2.1%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.40</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Crude oil: 418.9 million barrels, +1.1 on the week (a build), 29% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.40</summary>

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

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.9% (-17.82M) over 7d | 1 month: +15.7% (271.86M) over 34d
Shares outstanding: 66.05M | fund size: 2.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, technicals are weak but lack a decisive break, modest inflows indicate some demand, fundamentals are decent but not strongly positive.

**Main reasons it gave:**
- US Treasury yields up modestly (10‑yr +0.18% week) and dollar index +0.97% week – no macro surprise
- Price below 20‑d, 50‑d, 200‑d SMAs; RSI 37.7; MACD negative; volume 0.08× 20‑d avg – weak technicals, no decisive break
- Net inflow +6.2% over 1 month (≈$780 M) – modest demand
- Fund yield 5.4% with mixed credit (BBB 33.9%, BB 25.6%, B 19.2%) and 3‑yr return +7.4%/yr – decent fundamentals

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 89.84 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 91.07 (-1.4%), 50d 91.27 (-1.6%), 200d 94.35 (-4.8%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -0.411 vs signal -0.334 (histogram -0.077)
Returns: 1d -0.1% | 5d -0.6% | 1m -2.1% | 3m -4.6%
52-week range: 89.84 - 97.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.53 (0.6% of price) | annualised 20d 8.6%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Emerging Markets Bond
Yield: 5.4%
Credit quality: BBB 33.9%, BB 25.6%, B 19.2%, A 17.3% | US government debt 87.8%
Three-year record: +7.4% a year | beta to the market 1.06
Cost and size: expense ratio 0.39% | net assets 13.57B
What it is made of: Bonds 99.2%, Cash 0.8%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.5%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.6% (-75.31M) over 7d | 1 month: +6.2% (780.23M) over 32d
Shares outstanding: 149.22M | fund size: 13.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, policy shift, or decisive technical break observed. Bullish fund inflows are offset by bearish technical momentum and rising Treasury yields, leading to a neutral stance.

**Main reasons it gave:**
- Fund flows: +6.6% share count increase over 1 month (bullish demand)
- Technicals: price below 20‑day, 50‑day, and 200‑day SMAs; RSI 35.7 (bearish momentum)
- Macro: Treasury yields rising (10‑year +0.18% week) and upward‑sloping curve (pressuring bond prices)

<details><summary><b>News</b> — score +0.00</summary>

- [Understanding Momentum Shifts in (HYG)](https://news.stocktradersdaily.com/news_release/11/Understanding_Momentum_Shifts_in_HYG_120126030802_1796155682.html)  
  <sub>Stock Traders Daily, 24 hours ago</sub>  
  Price-action only: Ishares Iboxx Usd High Yield Corporate Bond Etf (HYG) movements set the tone for institutional models. Understanding Momentum Shifts in...
- [HYG Jan 2029 76.000 put (HYG290119P00076000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXCMHDw7OY5d-m5C7tYxpQJ-tEIx1G5Uo7ww967XDxB669q_dsEuKjMB8lr4G8YAeBdHZa7yz2KEO6WI37wBvXAnzzcvA9I8QEyWL9lqhLZ7gRLpbzm4UseLUA9SajBJ_fa2AvZ2ycujMSJn4wNu36JarxtA&gsessionid=uFY4fpUpMvnagHmsuKM3Fc-daFoBYhounVzCo5kxb69_WMWtVf4X3w)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for HYG Jan 2029 76.000 put (HYG290119P00076000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 76.25 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 76.80 (-0.7%), 50d 77.06 (-1.1%), 200d 79.07 (-3.6%); 50d below 200d
Momentum: RSI(14) 35.7 | MACD -0.256 vs signal -0.231 (histogram -0.025)
Returns: 1d +0.0% | 5d -0.2% | 1m -0.8% | 3m -3.6%
52-week range: 76.24 - 81.18 (now 0.1% of the way up)
Volatility: ATR(14) 0.29 (0.4% of price) | annualised 20d 4.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: High Yield Bond
Yield: 6.1%
Credit quality: BB 59.6%, B 32.1%, Below B 7.2%, BBB 0.8%
Three-year record: +6.5% a year | beta to the market 0.65
Cost and size: expense ratio 0.49% | net assets 17.71B
What it is made of: Bonds 99.3%, Cash 0.5%, Preferred 0.2%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 1.1%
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

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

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
Share count change: 1 week: -0.1% (-17.79M) over 7d | 1 month: +6.6% (1.09B) over 34d
Shares outstanding: 231.07M | fund size: 17.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: bearish positioning (net short 38.9% of OI) vs. modest fund inflows and solid fundamentals; technicals are weak but no clear macro surprise.

**Main reasons it gave:**
- CFTC data shows net short 38.9% of open interest in 10-year note futures, indicating bearish sentiment
- One‑month fund inflows +4.1% (42.97B) suggest demand for bond exposure
- Fund basics: AA credit quality, 4.0% yield, low expense ratio 0.15%, solid fundamentals
- Technical trend: price below 20‑day, 50‑day, and 200‑day SMAs; RSI 42.8, MACD below signal, indicating bearish momentum

<details><summary><b>News</b> — score +0.00</summary>

- [29,010 iShares 7-10 Year Treasury Bond ETF $IEF Shares Sold by Diversify Wealth Management LLC](https://insurancenewsnet.com/oarticle/29010-ishares-7-10-year-treasury-bond-etf-ief-shares-sold-by-diversify-wealth-management-llc)  
  <sub>InsuranceNewsNet, 2 hours ago</sub>  
  This article is available to Insider Pro subscribers only. Sign in or register to be an Insider Pro and access ALL LOCKED articles.
- [iShares 7-10 Year Treasury Bond ETF (IEF) options chain](https://www.google.com/goto?url=CAESkwEBxCJF17QDXQh-F0rMWaWuJGxshdCnLsnYNXFnOITK3BAcnKI2AFgb4YngdoAzG6Q3ZDS5c2k09qxyKQ7f2q7FQwI--4sngJuiDvShKUupgWFt7CEg_f6fqvw1hO7_VptCAjfQkpACfhSgl2DOtC05UGmb_PAXUjXHVn2k0cXhCwDSwzcUDAws4e7Xn0RiwRA-2yA&gsessionid=6byyz5eoIKveIMX-g6iicjuMw9VuzxvkWZeUdH-kQDqdal3KxXdBbw)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  View the basic IEF option chain and compare options of iShares 7-10 Year Treasury Bond ETF on Yahoo Finance.
- [iShares 7-10 Year Treasury Bond ETF declares monthly distribution of $0.305785](https://www.google.com/goto?url=CAESyQEBxCJF141EXwDE8RJZw-uKKwW9pRsgpvK_ntMTRhfV6b621gJjlFxt61lmyYJfPnuSEhy3vtF9Tlh0hjGD0QtwP6UKJcfmRcQ-h2KtUFotnCAIcwQm1Dmie8l0ORdQhGh0wKVLkDg-pi3jfdHgwir8k_FhO5t2gFzaCSMFqLieUSp1JLWRD0v7-mnczUULIDH5Y_LXc470fim0uDktMpV_7_spd7g15pIAy4zAh7vWcZm9ZcmITA6JPTdaNDuHmt_yP2Ds7D6nHK8&gsessionid=6byyz5eoIKveIMX-g6iicjuMw9VuzxvkWZeUdH-kQDqdal3KxXdBbw)  
  <sub>TradingView, 20 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [iShares 7-10 Year Treasury ETF Sets $0.305785 December Distribution](https://www.google.com/goto?url=CAESagHEIkXXsOmsJ5T0PFEleI_QrnOLKLCHBDYp6AGp8h-HKwirAyl4m_h6xlz-qhGFCjdJfsoPu6gn6ukzPLC1HsbChqz6n2FhL2P5XamJ4cu5rQ4aKhxu2_YzD8N6GeZ_IuKD13-L7ToBeVc&gsessionid=6byyz5eoIKveIMX-g6iicjuMw9VuzxvkWZeUdH-kQDqdal3KxXdBbw)  
  <sub>www.tokenpost.com, 20 hours ago</sub>  
  The iShares 7-10 Year Treasury Bond ETF (IEF) set a $0.305785-per-share distribution for Dec. 4, establishing the fund's latest monthly payment schedule.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 90.45 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 91.14 (-0.8%), 50d 90.53 (-0.1%), 200d 93.32 (-3.1%); 50d below 200d
Momentum: RSI(14) 42.8 | MACD 0.075 vs signal 0.138 (histogram -0.063)
Returns: 1d -0.1% | 5d -1.3% | 1m -1.1% | 3m -1.9%
52-week range: 88.92 - 97.99 (now 16.9% of the way up)
Volatility: ATR(14) 0.51 (0.6% of price) | annualised 20d 7.9%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Long Government
Yield: 4.0%
Credit quality: AA 100.0% | US government debt 99.6%
Three-year record: +3.1% a year | beta to the market 1.17
Cost and size: expense ratio 0.15% | net assets 43.53B
What it is made of: Bonds 99.6%, Cash 0.4%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.40</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.40</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.0% (-1.96M) over 7d | 1 month: +4.1% (1.70B) over 34d
Shares outstanding: 475.12M | fund size: 42.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, mixed technicals, crowded long positioning, thin bullish analyst coverage, moderate fundamentals.

**Main reasons it gave:**
- Yield curve remains upward sloping (+0.87 points) – no rate surprise
- Price above 20‑day SMA (+0.7%) but below 50‑day SMA – mixed trend
- CFTC data shows net short 1.8% and 100% crowding percentile – crowded long
- Analyst view covers only 1.9% of fund, all buy with +12.1% price target – thin bullish coverage

<details><summary><b>News</b> — score +0.00</summary>

- [Should iShares Russell 2000 ETF (IWM) Be on Your Investing Radar?](https://finance.yahoo.com/markets/stocks/articles/ishares-russell-2000-etf-iwm-102002937.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  The iShares Russell 2000 ETF (IWM) was launched on May 22, 2000, and is a passively managed exchange traded fund designed to offer broad exposure to the...
- [Growth Leads Sectors In Tuesday Trading As Defensives Trail](https://www.benzinga.com/etfs/sector-etfs/26/12/63751978/growth-leads-sectors-in-tuesday-trading-as-defensives-trail)  
  <sub>Benzinga, 23 hours ago</sub>  
  Seven sectors are higher and four are lower in Tuesday's regular session, with growth sectors holding two of the top three positions.
- [Russell 2000 Today: What Small-Cap Investors Need to Know Before the Opening Bell](https://www.google.com/goto?url=CAESuAEBxCJF17s1pkE-CWWbWTAbgkXumrfAmDafjofTH36wFbzMFjOOjPoetobuwiwF3hjb_DDug3x1WngZi4FquijxoBa1EKO-m11NsExpjxTrJzetqRxZWVVJPtzGyNdKq-CITkqhwYLnSNrq5GNL_JZFdeOgJV3tfH1XMtVl8mUr5DAN3_l6rBhCmA62Rev4nPgQgTQvsmg00XKAC0LbC75MnMWkeLGYCxy33qnUDagYBGGLEakpSWXl&gsessionid=FoQRAYzgsLEIxR3RbMtG8hGFA4b82ZPD26c_0tuPt0GVkbezJzGl1A)  
  <sub>24/7 Wall St., 25 minutes ago</sub>  
  IWM holds near $276 after a 3% weekly rebound, and today's 2 p.m. Fed decision will set the Russell 2000's next move. Small caps still lead this year,...
- [15 Small-Cap Stocks Trade at Less Than Half the S&P 500's Sales Multiple: 2 ETFs to Watch](https://www.google.com/goto?url=CAES0AEBxCJF1-1iDk2X8FPIleDPdVMgbQd_ZInDNifeVsuThdyTU_PWKBnqQ11ixqxC8sfl6qjNLqdHm2voeXTNQuUntqs0NAQfNXzEJJvJWeSw_zzJb1Kg9_dCVS6r_krnQ3hvSuPXbjL2O2-1Goyf9D4fPac3HfWt5WOB6zW4NbXeihLDudDPjIVd_VCfMYFzFRW-VeXGEMESMlj0ieGnld-IEsooAfOh9TJ4OU_kgYuPUjYArB6thGv6zZwPBnbuyx9PnoeLSJNuq3PuKeCfqetL&gsessionid=FoQRAYzgsLEIxR3RbMtG8hGFA4b82ZPD26c_0tuPt0GVkbezJzGl1A)  
  <sub>TradingView, 18 hours ago</sub>  
  December has historically been one of the stronger months for smaller companies, putting small-cap ETFs in focus alongside a screen of low-valued stocks.
- [State Street SPDR S&P 500 ETF Trust (SPY) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXk0FCsi0o4-N3C_0o8p781y6CG5v2xtSjArQ6p-RT2_u8bR0imEaRQI022lTnLKVHdtx3ZUNWBbJVKDT_6DUT07wrFRvxVsxSi7YNX1TYhU2zsE9w8i45xFo3o2nuKw&gsessionid=FoQRAYzgsLEIxR3RbMtG8hGFA4b82ZPD26c_0tuPt0GVkbezJzGl1A)  
  <sub>Yahoo Finance Singapore, 5 hours ago</sub>  
  Find the latest State Street SPDR S&P 500 ETF Trust (SPY) stock quote, history, news and other vital information to help you with your stock trading and...
- [iShares IWM Premium Income+ ETF Sets $0.582874 Distribution](https://www.google.com/goto?url=CAESagHEIkXXD8VWzCkTvPqPN8i3sZM-UzNiwCc9smJRHlUYj_-bC2_pIhuonOC6lP43mwhE65PQSBRCYKQGLO_p5d0ntFgaGHqJLp1HlHl3WYQ9H_9eeROWW-tU3HZFUDfyvmgU0hv3v4aF38c&gsessionid=FoQRAYzgsLEIxR3RbMtG8hGFA4b82ZPD26c_0tuPt0GVkbezJzGl1A)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  The iShares IWM Premium Income+ ETF (IWMW) declared a monthly distribution of $0.582874, with payment scheduled for Dec. 7. The fund set Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 275.07 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 273.18 (+0.7%), 50d 276.27 (-0.4%), 200d 279.83 (-1.7%); 50d below 200d
Momentum: RSI(14) 51.4 | MACD -1.622 vs signal -2.455 (histogram 0.833)
Returns: 1d -0.2% | 5d +3.0% | 1m -1.5% | 3m -6.4%
52-week range: 239.61 - 305.09 (now 54.2% of the way up)
Volatility: ATR(14) 5.21 (1.9% of price) | annualised 20d 31.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Small Blend
What it holds: P/E 16.28 | P/B 1.99 | P/S 1.23 | 3y earnings growth n/a
Yield: 1.0%
Three-year record: +16.3% a year | beta to the market 1.26
Cost and size: expense ratio 0.19% | net assets 75.49B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Glaukos Corp 0.5%, BrightSpring Health Services Inc 0.4%, JFrog Ltd Ordinary Shares 0.3%, Twist Bioscience Corp 0.3%, Moog Inc Class A 0.3%
Sector mix: Healthcare 21.0%, Financial services 18.2%, Technology 14.0%, Industrials 12.7%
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 1.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.1% above the current prices
Holdings read: GKOS, BTSG, FROG, TWST, MOG-A
Recent rating changes among them:
  - GKOS: 2026-10-29 HC Wainwright & Co.: main, Buy -> Buy
  - BTSG: 2026-11-03 Guggenheim: main, Buy -> Buy
  - FROG: 2026-11-12 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - TWST: 2026-10-13 TD Cowen: main, Buy -> Buy
  - MOG-A: 2026-10-13 JP Morgan: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.8% of open interest (466,294 contracts)
Change on the week: +7.4% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 281.05M | fund size: 77.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, modest net inflows, technicals bearish but not decisive.

**Main reasons it gave:**
- 10-year Treasury yield rose 0.18% on the week to 5.08%
- LQD price 102.81 below 20‑day SMA (103.66) and 200‑day SMA (106.91)
- Monthly fund inflows +13.4% (3.74 B) indicate net demand
- Fed target unchanged at 4.00% with no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [ETF Asset Report of November](https://www.google.com/goto?url=CAESgQEBxCJF194CnPQ3dUpsRv0jHo95MuAlPFI4kSH0s0sJN_89kLSM04g4fx41j5uhgh01x0A7RM5ci2SHROZIE_N8rZZyyr2FhYTi1JKNhpaaIG68wxEMXMJzBqCCXSUqp5QQN3NsX2Qf6_ahREoHhjkhNGbW-bxrNBKgo_pwh6vOrJU&gsessionid=W99YFFZ51FUXD9vy44xTClvt5UlgtzS8Kemi5cj0iAe8eNbFb0hc-A)  
  <sub>Zacks Investment Research, 1 hour ago</sub>  
  U.S. equity and semiconductor ETFs attracted billions in November despite market turbulence, while income-focused and international funds also gained...
- [Saba Capital Management, L.P. Buys Oxford Lane Capital Corp (OXLC) -- Shares Look 53% Undervalued on GF Value](https://www.gurufocus.com/news/9234050/saba-capital-management-lp-buys-oxford-lane-capital-corp-oxlc-shares-look-53-undervalued-on-gf-value)  
  <sub>GuruFocus, 10 hours ago</sub>  
  A New Stake in a Structured Credit Specialist Saba Capital Management, L.P. (Trades, Portfolio) established a new position in Oxford Lane Capital Corp…
- [Saba Capital Management, L.P. Adds to Destiny Tech100 Inc (DXYZ) Stake With Modest 7,067-Share Purchase](https://www.google.com/goto?url=CAESxAEBxCJF18X7qaRD9PjrKs_Kj35Red9u-_qvP1zEtEchRwL9R1N8oWnk36OQxHS3W-4O82aIswHc0E-l-KwgRiKkXY0nPQDPfJWGcP7h-rhwEDfTb3la2Hwj8oJHu1cIOxpahVqi2qLO7lBoJdMlR-fvnBV7xT-OtWTU-Bl_sL5WzfsZgNLkZ7KIlDrcNIy270ypS7HFg_hWljPLLndNflggajzYaRjYcVem0nnEfTpv7ZNtyPAI9Dggqmzomj2LzDdLJx5_&gsessionid=W99YFFZ51FUXD9vy44xTClvt5UlgtzS8Kemi5cj0iAe8eNbFb0hc-A)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small but Telling Addition to a Concentrated Position Saba Capital Management, L.P. (Trades, Portfolio) disclosed an incremental purchase of Destiny…
- [Saba Capital Management, L.P. Trims PIMCO Dynamic Income Strategy Fund (PDX) Stake -- Shares Look 365% Overvalued on GF Value](https://www.google.com/goto?url=CAES2AEBxCJF124KqBAEu5sI6r0MacfX0-alWRF2ID8LcK-tz_BTjpPFOkeHZ4vVRPmCAppZkCyJhXs-YszgMqmiLp7V2q0RhOX_k2bBYu-GM3wS2nifIQ8DWU6RGD8n37RaTLQoYk8wh9NANjlFtIILMsOkiKFwMAeAt9mDUCIAc_RjLMZXBs1wcZxynjt3h5w1CVds8a1zZwM6-072Q3A09ezICFQiyNUANMa4_fF_D3zRXBX4GPZ7qskeAa1srwZWSrn71mNx-MwHAiSldjsVLS-HQdesYNYtVvs&gsessionid=W99YFFZ51FUXD9vy44xTClvt5UlgtzS8Kemi5cj0iAe8eNbFb0hc-A)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small Trim in a Large Closed-End Fund Position Saba Capital Management, L.P. (Trades, Portfolio) reported a modest reduction in its position in PIMCO…
- [Saba Capital Management, L.P. Adds to Mexico Fund Inc (MXF) Stake -- Shares Trade 34% Below GF Value](https://www.google.com/goto?url=CAESvwEBxCJF17d2xV8PEtuxFeiusDX2kM-EIbxc6vlZ4gsAD98NvvlJfzhW_jl1dgZoXSHDPnEFW0ij6a7mocwpG2KZlUH_N9vwWXUZ0QQ3mnncinBkW0U9AuNYp2nQQUZDajurB2eHskrYzEwyejvFThU7SdSaHgcGJOIiWSisDxS7w4vYhCzQEq_3H34UqQgwA5xETTBJLtwtye4kkd_e8lGg-IA0GWNveTozk2jjsLk_BZbkU3uSsVsVQItFftynBA&gsessionid=W99YFFZ51FUXD9vy44xTClvt5UlgtzS8Kemi5cj0iAe8eNbFb0hc-A)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Measured Add to an Established Closed-End Fund Position Saba Capital Management, L.P. (Trades, Portfolio) disclosed an incremental purchase of Mexico…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 102.81 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 103.66 (-0.8%), 50d 103.31 (-0.5%), 200d 106.91 (-3.8%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -0.087 vs signal -0.031 (histogram -0.056)
Returns: 1d -0.0% | 5d -0.9% | 1m -0.9% | 3m -2.4%
52-week range: 101.83 - 111.72 (now 9.9% of the way up)
Volatility: ATR(14) 0.54 (0.5% of price) | annualised 20d 7.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Corporate Bond
Yield: 4.8%
Credit quality: A 46.4%, BBB 40.8%, AA 11.7%, AAA 1.2%
Three-year record: +3.8% a year | beta to the market 1.32
Cost and size: expense ratio 0.14% | net assets 32.00B
What it is made of: Bonds 99.2%, Cash 0.8%, Convertible 0.0%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.5%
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
Share count change: 1 week: -0.1% (-35.74M) over 7d | 1 month: +13.4% (3.74B) over 34d
Shares outstanding: 307.70M | fund size: 31.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Positioning: large speculators net short 10.7% of open interest, short position increased 0.5% week‑over‑week
- Fund flows: net inflow over 1 month (+4.7% shares, +$4.51B) indicating demand
- Technical: price above 20‑day, 50‑day, 200‑day SMAs, MACD positive, but volume at 0.04× 20‑day average
- Macro: yields rose modestly, VIX down but still elevated, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Mirae Asset's London Subsidiary Enters UK Retail ETF Trading Network as Market Maker](https://finance.biggo.com/news/8287bd1c-0942-47bf-9e3d-ebc41c44c8ce)  
  <sub>BigGo Finance, 11 hours ago</sub>  
  MAPS UK, a subsidiary of South Korea's Mirae Asset Securities' London unit, has joined the Iress RSP Network—the UK retail investor trading network…
- [Mirae Asset’s MAPS UK enters British retail ETF market](https://www.newsarticleinsiders.com/news/articleView.html?idxno=4869)  
  <sub>The Korea News Plus, 7 hours ago</sub>  
  South Korea's Mirae Asset Securities announced on Dec. 2 that MAPS Trading Systems (MAPS UK) has joined the Iress Retail Service Provider (RSP) network as...
- [Mirae Asset Securities enters UK retail ETF market, expands liquidity provision](https://www.google.com/goto?url=CAEStwEBxCJF1x4Q4Beg0HJkcC3zUhjFqb3UJ-ydto0AIyBCFtKGF2Z-W0YbYy_Dkg8duLXIdKImNQw0nR4tfO85Mri-YH3-yawOTvgDL47K0j83anR8Ft8cKUPHyjhEfIL1Vg0udvywG79qnR65PceHbxpxUONOAnEYeZHm0feCi8_3Z8xtRgb0sMsdQmnDCoA1GCmtZcQz39CLPW6WwSkVsV55z32-up1rEUiAEbXop4J4_6FkDZgA2vA&gsessionid=NCxmsamt9QMd10JGUdQgy68pKESk0yQXfEAoijBbIteOZv05jX0M_Q)  
  <sub>디지털투데이, 13 hours ago</sub>  
  Mirae Asset Securities is expanding its exchange-traded fund (ETF) market-making business in Britain, which has focused on institutional investors,...
- [Equal-Weight S&P 500 vs Cap-Weighted: Is RSP Better Than SPY After the 2026 AI Sell-Off?](https://www.google.com/goto?url=CAESpQEBxCJF14ee3VccU69OKQmPn7G6bEZZwqyh6g9jlpTC7WvTsZiDFqiPcq0fNRJaX7Ugp_ui5jxWJonADqWN1Vn7oOVDtp-5RfG_-JcQ_O8yt1ApYLZTjs8VSj4U33diy2c-DD0sc-I-AXtaFOILHFDqFx5i98DuOCUaTtkprLEAqurXZ4Lng8CtYBS7BPjKaDhaByg2AejXFdW6rJoyYdBjXyr69Go&gsessionid=NCxmsamt9QMd10JGUdQgy68pKESk0yQXfEAoijBbIteOZv05jX0M_Q)  
  <sub>Intellectia AI, 7 hours ago</sub>  
  The equal-weight S&P 500 (RSP) leads SPY by about 6 points in 2026. Learn how equal weighting works, the 20-year record, costs, and how to blend RSP and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 219.09 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 217.40 (+0.8%), 50d 215.28 (+1.8%), 200d 209.72 (+4.5%); 50d above 200d
Momentum: RSI(14) 54.8 | MACD 0.144 vs signal -0.078 (histogram 0.222)
Returns: 1d +0.2% | 5d +2.4% | 1m -0.4% | 3m +0.2%
52-week range: 188.07 - 223.33 (now 88.0% of the way up)
Volatility: ATR(14) 3.08 (1.4% of price) | annualised 20d 22.5%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Large Blend
What it holds: P/E 19.93 | P/B 2.93 | P/S 1.83 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +15.5% a year | beta to the market 0.80
Cost and size: expense ratio 0.20% | net assets 100.66B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Moderna Inc 0.3%, PTC Inc 0.3%, Accenture PLC Class A 0.3%, Gartner Inc 0.3%, Hasbro Inc 0.3%
Sector mix: Technology 16.9%, Industrials 15.1%, Financial services 13.9%, Healthcare 12.9%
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

<details><summary><b>What analysts and big funds say</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.10</summary>

```text
Rolled up from the 5 largest holdings, 1.4% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 38.4% | hold 61.6% | sell 0.0% (mean 2.55 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -1.8% above the current prices
Holdings read: MRNA, PTC, ACN, IT, HAS
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - ACN: 2026-10-26 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - IT: 2026-11-06 Barclays: down, Equal-Weight -> Underweight
  - HAS: 2026-10-28 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 10.7% of open interest (2,177,354 contracts)
Change on the week: +0.5% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.3% (-2.36B) over 7d | 1 month: +4.7% (4.51B) over 34d
Shares outstanding: 462.31M | fund size: 101.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals show slight downtrend but no decisive break, positioning net short with high crowding, modest inflows.

**Main reasons it gave:**
- Yields across the curve rose modestly this week (10-year +0.18% on the week)
- Technical indicators show slight downtrend (price below 20d, 50d, 200d SMAs; RSI 38.3; MACD negative) but no decisive break
- CFTC positioning shows net short 27.4% of open interest with a small weekly increase (+1.5%) and high crowding (97th percentile)
- Fund flows show a 4.3% increase in share count over the past month, indicating inflows

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 1-3 Year Treasury Bond ETF declares monthly distribution of $0.2524](https://www.tradingview.com/news/seekingalpha:410b4637a094b:0-ishares-1-3-year-treasury-bond-etf-declares-monthly-distribution-of-0-2524/)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [BofA holds 2027 yield forecast at 4.75% for the US2Y and US10Y](https://www.google.com/goto?url=CAESugEBxCJF19DQry7w_Yxg7G22OUJq2OvHtJbpEddKYylIozg3es-u_aBSTByGB8QhBuA4LpSJk3VYBHTX7JAR9vKL1NvKiLdvhQBuJBfCHsztvwhV9B70WzhXvqMoTYDfXF5PQABLbb4CfP9GK7bouFCQ8Ejs_mXRBGcGm_nf3LIEnjxqixCt5Oc0pBjyix-mDu7JNQllYRPtQDuTrC3quiwaiB5EX3ADwXHzIQB-dyIW73hKLfvgkbNJpIY&gsessionid=4I5EcTWkAciHJph8CSL71mc3sxl0h-0R8fzLKzCdYGaIEGJkg0jBdw)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Bank of America is carrying its existing rate projections into 2027, with both the two-year and ten-year Treasury yields expected to finish the year at...
- [Economists see Friday's jobs report topping consensus figures](https://www.google.com/goto?url=CAESsQEBxCJF19LNabQA7pq96gug4kOYIqg7xAZm68rS2VmxFZbHTCuskrkKe_QTCRuH8iDy6T_w6OcYekWjNNoLrZmPC8sD0Ee1mYwDlcr0zw9FCtVqntYmn_okqTdkD9-dTePvy6PehEPY9NJvpQ7h6ogUlgCrfSpJnJdE4xXbAnLHT7mvZq0jkJEum65eYFX_bgBE3bYwCc60A_TYwegAlQ9afQwA-WZoiPLjtXC66WlbmQE&gsessionid=4I5EcTWkAciHJph8CSL71mc3sxl0h-0R8fzLKzCdYGaIEGJkg0jBdw)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Friday's U.S. jobs report: RSM and Pantheon project 125000 November payroll gains versus 86000 consensus. Learn more here.
- [Bitcoin ETF Outflows Approach Record As Investors Weather 25% Losses](https://www.google.com/goto?url=CAESnQEBxCJF1wlCiwlERmdcWYpXneZL_BCU_RgDBXYgsUh32JTNGi77hDmltfD10pFnb1MBHkUhXITAnT0YKTk4yvJCSWF-ITltOn2ycMNi65JqTh37vIm8kFxHvF-BBEPaIJT8WLkIVUOcRhzUe3ui0Uqqx7LSbniiYomEqzkGeRzrS3sgM05BWIDcR6SnaWazC5Q7_PkBJUxLuWojlWo1&gsessionid=4I5EcTWkAciHJph8CSL71mc3sxl0h-0R8fzLKzCdYGaIEGJkg0jBdw)  
  <sub>MENAFN.com, 5 hours ago</sub>  
  Bitcoin ETF Outflows Approach Record As Investors Weather 25% Losses. US-listed spot Bitcoin exchange-traded funds (ETFs) continued bleeding assets into...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 81.13 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 81.42 (-0.4%), 50d 81.34 (-0.3%), 200d 81.95 (-1.0%); 50d below 200d
Momentum: RSI(14) 38.3 | MACD -0.011 vs signal 0.016 (histogram -0.028)
Returns: 1d -0.0% | 5d -0.5% | 1m -0.4% | 3m -0.6%
52-week range: 81.05 - 83.18 (now 3.8% of the way up)
Volatility: ATR(14) 0.14 (0.2% of price) | annualised 20d 2.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Short Government
Yield: 3.6%
Credit quality: AA 100.0% | US government debt 99.8%
Three-year record: +3.8% a year | beta to the market 0.25
Cost and size: expense ratio 0.15% | net assets 27.44B
What it is made of: Bonds 99.8%, Cash 0.2%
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 27.4% of open interest (4,184,219 contracts)
Change on the week: +1.5% of open interest
Crowding: 97% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.0% (12.21M) over 7d | 1 month: +4.3% (1.13B) over 34d
Shares outstanding: 336.63M | fund size: 27.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise; technicals weak but low volume; modest bearish positioning; net inflow over month; stable fundamentals.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve; Fed target unchanged at 4.00% (no policy surprise)
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs; RSI 35.2; volume 0.02× 20‑day average
- CFTC positioning: net short 38.9% of OI, change +0.8% OI, crowding at 45th percentile (moderate bearish sentiment)
- Fund flows: net inflow over past month (+3.6% shares) indicating demand for TIPS exposure
- Fund basics: AA credit quality 100%, yield 4.4%, expense ratio 0.18% (stable fundamentals)

<details><summary><b>News</b> — score +0.00</summary>

- [009834 ETF Profile: Dividends, Returns (TWSE:009834)](https://www.tradingview.com/symbols/TWSE-009834/profile/)  
  <sub>TradingView, 3 hours ago</sub>  
  The Fund tracks the FTSE TIP Global Gold Index. It uses a fullreplication method and aims to replicate, as closely as possible, the performance of the...
- [iShares $ TIPS UCITS ETF EUR Hedged (Acc) (IBC5.F) Seasonal returns chart](https://uk.finance.yahoo.com/quote/IBC5.F/seasonality/)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  iShares $ TIPS UCITS ETF EUR Hedged (Acc) (IBC5.F) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Leverage Shares 5x Long TIPS Inflation Protected US Bond ETP Securities (TIB5.L) Seasonal returns chart](https://www.google.com/goto?url=CAEScQHEIkXXYX1P1Vn1yBBhj4yTV7PMU7sULBsic_Nr9cjjQP-QaLX5bj9IvJZPVzl42Avwl9thVHFY1aHPeh7i8AcHyhYAkhjfotBMzoQjMGIAAhGEwN0L-pzxy0dsukmCjczSMcXkwhnRdrER-IuKSAFM&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Leverage Shares 5x Long TIPS Inflation Protected US Bond ETP Securities (TIB5.L) seasonal returns chart provides the mean and median returns by month to...
- [iShares TIPS Bond ETF declares monthly distribution of $0.7493](https://www.google.com/goto?url=CAEStwEBxCJF19GG5b2C4rb1shAL1nJgItWqkxgJNsZwx9YnGjcV7W_NfPqgmzNgfD7gH-Pzu7ROTOqqKLNp_2hFKP7jY53V4fTeKtaK_NF4dfQySY0hkEuvWOqg4mWQd5aFDTeOP61xcxG50yO8GSO40ZNFCNB8pa-L-EMADBGpXRL3kfb5vBhX6435mJqZIN5DdSepVxZ7QB4jvwxVSlqVENBA_FvExFyKiYgafG8kQ4hXLWwkrm6pF-w&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [009834 ETF Price and Chart — TWSE:009834](https://www.google.com/goto?url=CAESawHEIkXXQ6YCEZexuBmE98oksH181tCsEhshT84EVzpx_vtAipgpSVr6qJGqal98mzUPcW65_PnHunTGw_vpezHdU6ElvnjYPPRCHfaCkb-37jhO--mWa7k-pFC1CLqYyMbqArngPVcZO2ln&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TradingView, 16 hours ago</sub>  
  The Fund tracks the FTSE TIP Global Gold Index. It uses a fullreplication method and aims to replicate, as closely as possible, the performance of the...
- [Market Maker Transactions in ISX30 ETF Reported by İş Yatırım](https://www.google.com/goto?url=CAESrAEBxCJF10TwPI2GMIGKWxp8o6RHr360CUGiPBjoEucXP0Ql4hjU-0tJPhQxs7SZCowmzDKNddm03BfMQf-PTuAUtEgMAFL5l8gZ6msL4Mvsi0_3W9Cl1rjN88iGv6onE12clvDlGlTKSp5Zg7iOh3TDIutPJOBZ-6KziGRHTZzcByQSB968eqxcrrkB3pQGVBuLY9-xEEJLNWcY71EqnUKQc04OteUTLG7YfeN0&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TipRanks, 5 hours ago</sub>  
  An announcement from Is Yatirim Menkul Degerler AS ( ($TR:ISMEN) ) is now available. İş Yatırım Menkul Değerler A.Ş. acts as a market maker for...
- [Beat Holdings Reports November 30 Bitcoin ETF Holdings](https://www.google.com/goto?url=CAESpQEBxCJF1xwdgkSJQOoc2d_AWX-JoyS9Cvhg8ksAX9IelBptggoUg2NnqiG0bXMrXojsPJvnigZLowV_65pQnBilNzY7h738aW2O3dJPA44BwKjpsyBgj7JwvkzPS-OwYsac-O2agamu8Y_RJSagMMnCvBF5ANlS9bJe6xtponJw-ooo9TBrDiDjK9zyWwXH6ComtYTts3DO7Ii1vOJSteAvBIRJyAs&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TipRanks, 6 hours ago</sub>  
  The latest update is out from Beat Holdings ( ($JP:9399) ). Beat Holdings is a global investment company headquartered in Hong Kong, with subsidiaries in...
- [Invesco USD AAA CLO UCITS ETF: 1 December 2026 Fund Data](https://www.google.com/goto?url=CAESpgEBxCJF1-RjX3R-XNQZ1yvJExx84HEzJaXpi-X6rs-IDFHopUpMT1mfRizDiyBgc5drbzatpYV-t_UhXMjbMbzGgruoiw5_Bw37EuPFHQMsbdKjMvd884IFaVPamOXwzUxoZNipPX-hI5Vks9X2wCrR3a_56vuwZq_HOFFAl91jacng8hxucTNP90i-KzuX7lv-D9PKQMLfGJx13t6b9gqtJe7BO7uJ&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TipRanks, 7 hours ago</sub>  
  Invesco Markets II PLC – Invesco USD AAA CLO UCITS ETF Hedged GBP ( ($GB:ICLG) ) just unveiled an announcement. Invesco Markets II PLC identifies the...
- [İş Yatırım Reports ISMDL Market-Maker Transactions](https://www.google.com/goto?url=CAESoQEBxCJF10SEfbKz9pqZ8ZcmyOug3GCwTa1J1AvDapXai296_rDW7vqzhVX36oEEdeGqUyIRuo4tQ4JMIS9YobFDaiCUM6f-_KF46Usosdg-FJL8rPoVO9xqfDfsmQEaGIkkJnaKqincGbe-sj4XTx2TR062oTxZ1RsriBhKYza1JqYoqmD3tpJNWSgfRQ2GXDDCbWyLmpjAT5sVRyoZq1v-3w&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TipRanks, 5 hours ago</sub>  
  The latest update is out from Is Yatirim Menkul Degerler AS ( ($TR:ISMEN) ). İş Yatırım Menkul Değerler A.Ş. conducts market-making activities for the ISMDL...
- [3 ETFs to Pay Attention to in December, According to AI Analyst](https://www.google.com/goto?url=CAESnwEBxCJF1yAT53dYaUG8cCmzIGJVnkdy6SMEqzlK8W0BE_ptp-3gxfh6EOlHw3i4zG3eMsSUGqaOwQZP4Q2fUKEH9I5gcOIZQsKi9Qmi1X96QxqCMyNiIObCWr7paKHqIokGwYR0TckdSmX5C3qT9bWFmhVk5DIUL1SB_cX9lCExhMCzyF7PQ5IUVAkGT1weTfFxy8ZkZqaQboGbdcC0zdM&gsessionid=KeX-b4i5POg6sUrXYf7Bh1SETmY1g6nP4WyZKLCC8Uqct_rxxFUqNg)  
  <sub>TipRanks, 18 hours ago</sub>  
  With December here, the search for growth opportunities in the market remains as the year winds down. Exchange-traded funds (ETFs) are one of the key...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 104.25 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 105.32 (-1.0%), 50d 105.20 (-0.9%), 200d 108.30 (-3.7%); 50d below 200d
Momentum: RSI(14) 35.2 | MACD -0.177 vs signal -0.087 (histogram -0.090)
Returns: 1d -0.1% | 5d -1.1% | 1m -2.0% | 3m -2.4%
52-week range: 103.98 - 111.88 (now 3.5% of the way up)
Volatility: ATR(14) 0.43 (0.4% of price) | annualised 20d 6.3%
Volume: 0.02x the 20-day average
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
Three-year record: +3.4% a year | beta to the market 0.73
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.1% (-13.56M) over 7d | 1 month: +3.6% (498.43M) over 34d
Shares outstanding: 138.73M | fund size: 14.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund has no analyst view, so analyst_score is null. Positioning shows large speculators net short 33.3% of open interest, increasing 2.3% week‑over‑week, indicating bearish pressure on the bond price (insider_score ≈ ‑0.4). Fund basics are stable (yield 4.8%, AA credit quality, 99.5% bonds) with no material change, so fundamental_score is neutral (0.0).

**Main reasons it gave:**
- Large speculators net short 33.3% of open interest, up 2.3% week‑over‑week
- 10‑year Treasury yield rose to 5.08% (+0.18% on the week)
- TLT price below 20‑day, 50‑day and 200‑day SMAs; RSI 43.1; MACD negative
- Fund basics: yield 4.8%, AA credit quality, 99.5% bonds

<details><summary><b>News</b> — score +0.00</summary>

- [Kazakhstan Stock Exchange : Suspension of trading in ETF US4642874329 (TLT KZ) iShares 20+ Year Treasury Bond ETF extended on KASE](https://www.marketscreener.com/news/kazakhstan-stock-exchange-suspension-of-trading-in-etf-us4642874329-tlt-kz-ishares-20-year-trea-ce7851dcdc8cff26)  
  <sub>www.marketscreener.com, 1 hour ago</sub>  
  Suspension of trading in ETF US4642874329 iShares 20+ Year Treasury Bond ETF extended on KASE /KASE, December 2, 2026/ - Kazakhstan Stock Exchange announces...
- [Daily ETF Flows: Outflows Hit DRAM](https://finance.yahoo.com/markets/options/articles/daily-etf-flows-outflows-hit-232608179.html)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  Top 10 Creations (All ETFs). Ticker. Name. Net Flows ($, mm). AUM ($, mm). AUM % Change. SOXX · iShares Semiconductor ETF. 2,689.95. 36,995.25. 7.27%.
- [TLTY ETF Holdings List — TRADEGATE:TLTY](https://www.google.com/goto?url=CAESdwHEIkXXGn7Vme7pIu1aztwGyprWN8FqeWKu1fm_b35vXdIDndfypYwIq8ZrDO6titft2itk1NppLz5veLVKTlKJPRVwyEAUK_GYrEQTFL7qV7QnKmv4Y9IoapFVvBAPm4worc4llnh-x4kkIgt_UFjdUU2wgUXe&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>TradingView, 13 hours ago</sub>  
  Explore IncomeShares 20+ Year Treasury (TLT) Options ETP holdings with weight, market value, and other helpful data to make more informed decisions for TLTY...
- [Banks Just Pulled $65 Billion From the Fed’s Standing Repo Facility in 2 Days](https://www.google.com/goto?url=CAESsgEBxCJF11aNVwAu-N9dwsn4IIG2AtaXQyYx6_KnO9dG3xX2zsvOP-X-jr6vAsh-ypOlChO_Vkuh4o_g-TcvgwH21BKd3ruMexeidrRi4gO6VXYndsuRj62DPMVbwJT7E05eEFlu8ET6hf2hhBFLdWUgIJb-m-ZQ6Q-lr9W8mwnamncLXhoxGF5nptes-Bo2ZC6pVNdGjOcHYyPHajJ-Uxzow9mQH1qriFLWHdOD69Q8PKIZ&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>24/7 Wall St., 18 hours ago</sub>  
  TLT barely budged, rising 0.3% Monday, because the $65 billion in repo loans were overnight and long Treasuries follow bigger forces.
- [The 10-Year Treasury Is Back Above 5%. Stocks Rallied Anyway](https://www.google.com/goto?url=CAESsgEBxCJF1yCDfnvDQR6ktUzqEB_YlExS6mfWtehElE8wIwDffICI6jOAaDhXclgTKNyNMBZzG3u988E54aKbED2yoN_eFURJf58-mMFyY8Qjwx42X2SYjE5k8SSPq0GQWnGyDsA1RpXQXd-U0KBKU7P2XtlM8gn5nIuKjS4tIhxrWWRFmGRIu-gVV0TwI-bWKGfqPRtuA4_wZySH0Vuvo41lYO5buUEsShcUaIZtY_Otmesq&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>Benzinga, 18 hours ago</sub>  
  The US Treasury's 10-year yield rose above 5% Tuesday as stocks rallied, reversing the market pattern seen during November's AI selloff.
- [iShares 20+ Year Treasury Bond ETF declares monthly distribution of $0.3253](https://www.google.com/goto?url=CAESxAEBxCJF13f0CMnStE378g6X3GNkd4pD6MwmVuR6hvraEL6PhVv4y85CrO9PFqPNPlenqB_Fmm7r1MKZXQJ9_v4FbPUaanUNofCIKKNXLrAZxscGJEPQKFx03aTCjpQdCkX9j5PzpXiJPkdzrnnEb8wFHzT0X9wCidFF-cD8DOap-Z823Sie4SpXJ1UPZZxvj-4a3GxcPK_zxcHBNBtby8HEqHHSQRpMTAk3DJUITsNHkufR_e223sEqwLOoTokoBIFRGaln&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>TradingView, 22 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [Traders Now See the Fed Hiking Rates in December and Again in January](https://www.google.com/goto?url=CAESrAEBxCJF12HLfaPB2azIFIUDUUbto2rqX9YlsEt5MTwECfbbSEz0dBclY5xAuRc3O26IjVvt89mUUzkKHnP5eweqD94_8otXgSS2zZwu013WoAXneIUkGHmXDIuHI_dHkvzpZSeEsnxLha9vNOSxSXLCk6yS4G2IT_JlMdoPS7cV9iswDaFWyfNQbQdtB9bkMqL7GuVp6n1dk1MqZ2wYxxFffMjc_cL9MA0bI8_x&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>24/7 Wall St., 24 hours ago</sub>  
  Bond traders have already moved past December and are now pricing the Fed's January meeting. The odds come from fed funds futures. As of late Monday,...
- [December Rate Hike By The Fed Would Be A ‘Big Mistake,’ Says Apollo’s Chief Economist](https://www.google.com/goto?url=CAESywEBxCJF11OEQEfz6TMUjZYVaISmtmsrG3QGiLn_-B8MDOx8gNKF4tKqMb-nNMbS5F-9S-xPSUc9Cybrky5Zm4HsZounGUZAYgKsW5n68db3dubNBo6XFo-hdEl7T2JB0A4aPZiRv76MzIDgTgEgSSHIb2Mc5ONP3Fo3-iDb9ApYsHl2PTjWFwQcI50kBOQTlJs1pDyCNYxxrpmWCdi7quCpsHFiFEBIHEHlyMTTKQUIQOy-8GpVuiBoauI64DRshDlycrA_3jyrbXfSFQ&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>TradingView, 21 hours ago</sub>  
  Federal Reserve policymakers should leave interest rates unchanged at their meeting next week rather than risk raising rates, Apollo Global Management Chief...
- [How to Buy Vanguard High Dividend Yield ETF (VYM)](https://www.google.com/goto?url=CAEShgEBxCJF1wd9DUJb9VpO7t2yQMTSaZIqxiZhtZQlAMSa8-eq2R4blFKzQRf-pAa3xomNWcB-J1lPqklDSI8J6VgJbTkXxnEaSWYeQj1QEiwL9W15EbGIovKgIUYORye66F6IHUmXmaacL_PLxL9PvEi4ytmO8CwwMg4IG0bfLhMsgbzGmG73sg&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>The Motley Fool, 21 hours ago</sub>  
  The Vanguard High Dividend Yield ETF (VYM +0.60%) is a well-diversified exchange-traded fund (ETF) managed by The Vanguard Group, a top asset management...
- [How a 67-Year-Old With $400,000 in VGLT Gave Up $117,400 in a Single Year](https://www.google.com/goto?url=CAESkAEBxCJF10iZZzz45AF8jbSGf2QO8QpXqJeo7syrIM-qlNA8-OH-v54pzFl_kEfWVXOgf-Bh0RrCaamBZHZAK1s53_Pp5WoUkKxcotSmFQ8XQnhndai2ydBS1iPJ85e4c5fVt4M6tGDlwDppGcqhniAWz2-gYAoK-tInGz2w18QDx5xKyG4DiZD1J5o1LSMBpkw&gsessionid=r9I_KFwAunCyNsXOksjMKbIN9L705dN8k71moYtX5sQ2dEoEmu-DDQ)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  VGLT lost 29% in 2022 as rates surged, proving Treasury bonds carry no default risk but still expose retirees to steep price losses.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 79.83 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 80.87 (-1.3%), 50d 80.05 (-0.3%), 200d 83.86 (-4.8%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD 0.040 vs signal 0.140 (histogram -0.100)
Returns: 1d -0.1% | 5d -2.0% | 1m -2.3% | 3m -2.6%
52-week range: 77.11 - 90.82 (now 19.8% of the way up)
Volatility: ATR(14) 0.82 (1.0% of price) | annualised 20d 13.5%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Long Government
Yield: 4.8%
Credit quality: AA 100.0% | US government debt 99.5%
Three-year record: +0.4% a year | beta to the market 2.30
Cost and size: expense ratio 0.15% | net assets 47.52B
What it is made of: Bonds 99.5%, Cash 0.5%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.40</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 33.3% of open interest (2,649,441 contracts)
Change on the week: +2.3% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.40</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 109.70M | fund size: 8.76B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- US dollar index up 0.97% on the week with no Fed policy surprise
- Technicals show price at 52‑week high, RSI 72.9 (overbought) and low volume (no decisive breakout)
- Positioning net short 1% of open interest, a modest increase (+1.2% week‑over‑week) indicating slight bearish bias
- Fund flows show a small weekly share decline (-0.1%) but strong monthly inflow (+8.7%) indicating mixed demand

<details><summary><b>News</b> — score +0.00</summary>

- [US Dollar ETF (UUP) Hits New 52-Week High](https://www.zacks.com/stock/news/3038668/us-dollar-etf-uup-hits-new-52-week-high)  
  <sub>Zacks Investment Research, 15 minutes ago</sub>  
  For investors seeking momentum, Invesco DB US Dollar Index Bullish ETF ( UUP Quick Quote UUP - Free Report) is probably on the radar now.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.92 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 29.49 (+1.5%), 50d 29.15 (+2.6%), 200d 28.20 (+6.1%); 50d above 200d
Momentum: RSI(14) 72.9 | MACD 0.228 vs signal 0.204 (histogram 0.024)
Returns: 1d +0.1% | 5d +1.0% | 1m +3.3% | 3m +6.2%
52-week range: 26.47 - 29.92 (now 100.0% of the way up)
Volatility: ATR(14) 0.12 (0.4% of price) | annualised 20d 5.8%
Volume: 0.06x the 20-day average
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.0% of open interest (53,875 contracts)
Change on the week: +1.2% of open interest
Crowding: 67% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.1% (-648.84K) over 7d | 1 month: +8.7% (38.78M) over 32d
Shares outstanding: 16.14M | fund size: 483.06M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, technicals not decisive, thin analyst coverage, slight bearish positioning, mixed fund flows.

**Main reasons it gave:**
- Eurozone inflation easing to 3.7% but no macro surprise
- Technical indicators below SMAs, no decisive break
- Analyst coverage thin (12% weight) despite bullish ratings
- CFTC positioning net long reduced by 2.2% week over week
- Fund flows mixed: net inflow over month but outflow over week

<details><summary><b>News</b> — score +0.00</summary>

- [European ETFs to Watch as Inflation Retreats From Three-Year High](https://www.zacks.com/stock/news/3038372/european-etfs-to-watch-as-inflation-retreats-from-three-year-high)  
  <sub>Zacks Investment Research, 2 hours ago</sub>  
  Eurozone inflation eased to 3.7% in November, but energy costs pose risks to European equities. Explore four ETFs positioned to capture the region's growth.
- [ETFs Investing in Skanska AB Class B Stocks](https://www.tradingview.com/symbols/HAM-SKNB/etfs/)  
  <sub>TradingView, 22 hours ago</sub>  
  Explore funds investing in SKNB in a single list with price, expense ratio, and more stats for an in-depth analysis of new opportunities.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 86.37 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 86.94 (-0.7%), 50d 86.94 (-0.7%), 200d 87.78 (-1.6%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -0.628 vs signal -0.586 (histogram -0.042)
Returns: 1d +0.9% | 5d +1.9% | 1m -1.9% | 3m -5.0%
52-week range: 79.18 - 93.19 (now 51.3% of the way up)
Volatility: ATR(14) 1.17 (1.4% of price) | annualised 20d 24.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Europe Stock
What it holds: P/E 16.72 | P/B 2.27 | P/S 1.51 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: +15.0% a year | beta to the market 0.88
Cost and size: expense ratio 0.06% | net assets 37.08B
What it is made of: Stocks 99.3%, Cash 0.5%, Other 0.2%
Largest holdings: ASML Holding NV 3.9%, Roche Holding AG Ordinary Shares new 2.2%, Shell PLC 2.0%, Novartis AG Registered Shares 1.9%, HSBC Holdings PLC 1.9%
Sector mix: Financial services 23.8%, Industrials 18.9%, Healthcare 13.5%, Technology 8.9%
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +27.7% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 2.2% of open interest (517,905 contracts)
Change on the week: -2.2% of open interest
Crowding: 80% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.1% (-413.98M) over 7d | 1 month: +1.8% (652.40M) over 34d
Shares outstanding: 434.79M | fund size: 37.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Technical: price above 20‑day SMA but below 50‑day and 200‑day SMAs, RSI 48.2 (neutral), low volume
- Analyst view: 100% buy rating on top holdings covering 22.6% of fund, weighted price target +54.6% above current
- Positioning: net short 1.6% of open interest decreasing by 1.6% week‑over‑week, indicating short covering
- Macro: no policy or data surprise, yields up modestly, dollar strong, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [Vanguard FTSE Emerging Markets ETF (VWO.MX) Seasonal returns chart](https://uk.finance.yahoo.com/quote/VWO.MX/seasonality/)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 54.81 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 54.69 (+0.2%), 50d 56.96 (-3.8%), 200d 58.08 (-5.6%); 50d below 200d
Momentum: RSI(14) 48.2 | MACD -0.763 vs signal -1.031 (histogram 0.268)
Returns: 1d -1.2% | 5d +3.7% | 1m -1.6% | 3m -9.8%
52-week range: 50.62 - 61.44 (now 38.7% of the way up)
Volatility: ATR(14) 1.16 (2.1% of price) | annualised 20d 37.1%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Diversified Emerging Mkts
What it holds: P/E 13.83 | P/B 2.03 | P/S 1.69 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +13.8% a year | beta to the market 0.78
Cost and size: expense ratio 0.06% | net assets 153.78B
What it is made of: Stocks 95.4%, Cash 4.2%, Other 0.4%, Preferred 0.0%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 15.3%, Tencent Holdings Ltd 2.7%, Alibaba Group Holding Ltd Ordinary Shares 2.1%, MediaTek Inc 1.5%, China Construction Bank Corp Class H 1.0%
Sector mix: Technology 32.4%, Financial services 20.5%, Consumer cyclical 9.5%, Industrials 7.4%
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
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.6% of open interest (1,152,948 contracts)
Change on the week: -1.6% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 1.42B | fund size: 77.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### US everyday goods (XLP) · Sector or country — BULLISH, confidence 0.30

**Result:** REJECTED · no room for focused fund XLP under its 7% cap or the stock-market (by beta) limit: equity 98950.60, price 91.45, existing exposure 0.00, headroom 71.42

**In the model's own words:**

> Overall bullish due to strong analyst support and solid fundamentals, tempered by neutral fund flows and mixed technical signals.

**Main reasons it gave:**
- Analyst view: 100% buy rating and +5.8% price target for top holdings
- Fund flows flat: share count unchanged over 1 week and 1 month
- Technicals: price above 50‑day and 200‑day SMA, near 52‑week high, MACD below signal, volume 0.10x 20‑day average
- Macro: upward‑sloping yield curve (+0.87), no rate surprise, VIX down 8.8 points to 19.47

<details><summary><b>News</b> — score +0.00</summary>

- [Which ETFs Hold Coca Cola As Buffett’s Berkshire Era Ends?](https://finance.yahoo.com/markets/stocks/articles/etfs-hold-coca-cola-buffett-131130992.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  If you like Coca-Cola and want it in your portfolio, owning only that single stock means living with its specific issues alone. Simply Wall St points out...
- [These 10 consumer staples stocks fell the most in November 2026 (XLP:NYSEARCA)](https://seekingalpha.com/news/4678067-these-10-consumer-staples-stocks-fell-the-most-in-november-2026)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  The 10 worst-performing consumer staples stocks fell in November, led by Central Garden & Pet at 19.28% and Archer-Daniels-Midland at 12.89%.
- [Sector Update: Consumer](https://www.google.com/goto?url=CAESfQHEIkXXcivepOMAv7FjwfYjGwxnxkeKXbQqQWw0luqYq1Ekem88YVnDDPuYoCxI7_8T1R4T8afyLWuafQNPB40Tkpnukk-2FReC_x2sx5vE6nCPtTa_kS93TtppJisOfDODHHlJM5jZ2ytFzDnTnFDCtjKYU15z5aRFw7xx&gsessionid=WRalsgKODEavJ_BQ8Jc1GutKvC3HbD2d3l2DeuZYXu0cSY9cc3wjfQ)  
  <sub>Moomoo, 20 hours ago</sub>  
  Consumerstocks were mixed Tuesday afternoon, with the State Street Consumer Staples Select Sector SPDR ETF (XLP) decreasing 0.9% and the State Street...
- [SCHD ETF is hovering near its record high as inflows surge: how high can it get?](https://www.google.com/goto?url=CAESsAEBxCJF10tYHlDgXq6TbKbVwqQHZk1LjFd4r_9FvyE59jA_IdOHmQedsbLoiJ2CFBUrAEeG5M29mYS1SLicZHy7FgnDM7E9cp6qsFS63vqe7r8B7tDqLRVm-VytpmFablLAa_Ufwk5c80flJXQy_3HVn4I3Rtvj--GFsQKCl5vEL9N_irnM1dHJg_3lPu6CPi-4ZqumPGe84QnXz3nqjiIDkHwoCgvHz775UMUf-HnI3g&gsessionid=WRalsgKODEavJ_BQ8Jc1GutKvC3HbD2d3l2DeuZYXu0cSY9cc3wjfQ)  
  <sub>Invezz, 22 hours ago</sub>  
  The Schwab US Dividend ETF (SCHD) is having a good year, with its inflows surging and its price surging to a record high.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 91.25 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 91.29 (-0.1%), 50d 87.55 (+4.2%), 200d 85.14 (+7.2%); 50d above 200d
Momentum: RSI(14) 54.7 | MACD 0.905 vs signal 1.160 (histogram -0.254)
Returns: 1d +0.8% | 5d -0.7% | 1m +0.5% | 3m +6.7%
52-week range: 76.62 - 92.68 (now 91.1% of the way up)
Volatility: ATR(14) 1.40 (1.5% of price) | annualised 20d 19.1%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Consumer Defensive
What it holds: P/E 24.06 | P/B 4.52 | P/S 1.32 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +11.9% a year | beta to the market 0.39
Cost and size: expense ratio 0.08% | net assets 15.03B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Walmart Inc 11.1%, Costco Wholesale Corp 9.1%, Procter & Gamble Co 7.6%, Coca-Cola Co 7.4%, Philip Morris International Inc 6.6%
Sector mix: Consumer defensive 97.0%, Financial services 1.5%, Consumer cyclical 1.5%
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +5.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 210.17M | fund size: 19.18B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, technicals lack decisive break, flows flat, analyst view bullish but not enough to shift call.

**Main reasons it gave:**
- Analyst view: 100% buy rating, weighted price target +26.7% above current
- Technicals: price 110.75 below 50‑day SMA (115.70) and 200‑day SMA (122.05), low volume (0.07x 20‑day avg)
- Fund flows: share count flat (0.0% change week/month), indicating neutral demand
- Macro: US Treasury yields up (10‑yr +0.18% week), dollar up +0.97% week, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Vectors Israel ETF (ISRA) Stock Price | Quotes & News](https://www.google.com/goto?url=CAES_gEBxCJF15ZG8PfZwmzul_jvo2ueTyxZcQytOy4ENAD9o7soSkw24LGxpH0kKIhX1TvVeMZewJY3_UdwcWw52rim-gRqPzYu7ulOXeHCxKxP-uG9eUuv3T2qnBcXKbMvDVVAp_P-lGw-Q7W29281e5Ju4PXV-SCioEBDHFYCEWmpvrwPOuGRyllpEsZobSpolrlqCpyMjH_Yn1uSIeV0UGFJb5RdTRF6m4Ey1TzGHH35pKEaWYOQqZFhIip4iDaOmDEkHuhS1DCZe2tyRNsoFl2CyIVgQgGxiETG8-4r96yIqjkjpeZm-ukKLO26b07SWxM2-C9NVqBeg8To9mpBqg&gsessionid=GJGjmchZfdr73G277TcR360hyrHd2qpxz3pNdBWKDZnP2Rf7_V7YEw)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest VanEck Vectors Israel ETF (ISRA) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Eczacibasi Filing Lists Three Affiliates and Ownership Ratios](https://www.tipranks.com/news/company-announcements/eczacibasi-filing-lists-three-affiliates-and-ownership-ratios)  
  <sub>TipRanks, 18 hours ago</sub>  
  Eczacibasi Yatirim Holding Ortakligi AS ( ($TR:ECZYT) ) just unveiled an update. The filing lists three affiliates of Eczacibasi Yatirim Holding Ortakligi...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 110.75 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 109.45 (+1.2%), 50d 115.70 (-4.3%), 200d 122.05 (-9.3%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -2.097 vs signal -2.880 (histogram 0.782)
Returns: 1d -2.0% | 5d +6.7% | 1m -2.2% | 3m -10.8%
52-week range: 101.51 - 137.69 (now 25.5% of the way up)
Volatility: ATR(14) 2.72 (2.5% of price) | annualised 20d 41.6%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.09 | P/B 2.45 | P/S 2.45 | 3y earnings growth n/a
Yield: 1.6%
Three-year record: +28.3% a year | beta to the market 0.98
Cost and size: expense ratio 0.59% | net assets 838.23M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Teva Pharmaceutical Industries Ltd 12.6%, Bank Leumi Le-Israel BM 8.6%, Bank Hapoalim BM 7.8%, Elbit Systems Ltd 5.6%, Tower Semiconductor Ltd 5.1%
Sector mix: Financial services 34.6%, Technology 18.0%, Healthcare 13.1%, Industrials 10.8%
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
Rolled up from the 5 largest holdings, 39.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 2.55M | fund size: 282.41M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise or decisive technical break despite bullish analyst view, strong inflows, and solid fundamentals.

**Main reasons it gave:**
- Analyst view: 57.7% buy rating, weighted price target +10.9% (ANALYST VIEW OF THE HOLDINGS)
- Fund flows: +34.3% share count increase over past month (FUND FLOWS)
- Fund fundamentals: P/E 13.39, three‑year return +29.6% per year (FUND BASICS)
- Technicals: price above 200‑day SMA, RSI 48.5 (neutral) (TECHNICALS)
- Macro: yields up modestly, no policy surprise; VIX down but still elevated (MACRO)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 42.28 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 42.51 (-0.5%), 50d 43.41 (-2.6%), 200d 40.92 (+3.3%); 50d above 200d
Momentum: RSI(14) 48.5 | MACD -0.639 vs signal -0.627 (histogram -0.012)
Returns: 1d +0.6% | 5d +3.4% | 1m -0.9% | 3m -4.2%
52-week range: 33.44 - 45.76 (now 71.8% of the way up)
Volatility: ATR(14) 0.83 (2.0% of price) | annualised 20d 33.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.35</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 5 largest holdings, 46.6% of the fund by weight
Ratings by weight: buy 57.7% | hold 42.3% | sell 0.0% (mean 2.24 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.9% above the current prices
Holdings read: PKO.WA, PKN.WA, PEO.WA, PZU.WA, ALE.WA
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.50</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +1.4% (14.37M) over 7d | 1 month: +34.3% (271.10M) over 32d
Shares outstanding: 25.09M | fund size: 1.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows mixed signals: analysts are bearish (42.6% sell, no buys, price target -8.6% below current), but recent fund flows indicate net inflows (+8.9% share count over 34 days) and fundamentals are modestly positive (P/E 20.37, yield 2.9%, three‑year return +11.3%/yr). No macro surprise or decisive technical break is present, so the overall stance remains neutral.

**Main reasons it gave:**
- Analyst rating: 42.6% sell, 57.4% hold, no buys
- Weighted price target -8.6% below current price
- Fund flows: +8.9% share count over 34 days (net inflow)
- Fund basics: P/E 20.37, yield 2.9%, three‑year return +11.3% per year

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 28.73 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 28.41 (+1.1%), 50d 28.63 (+0.3%), 200d 28.95 (-0.8%); 50d below 200d
Momentum: RSI(14) 54.5 | MACD -0.282 vs signal -0.337 (histogram 0.055)
Returns: 1d +1.7% | 5d +5.3% | 1m -2.4% | 3m -4.3%
52-week range: 25.58 - 30.43 (now 64.9% of the way up)
Volatility: ATR(14) 0.42 (1.5% of price) | annualised 20d 23.4%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 20.37 | P/B 2.63 | P/S 3.35 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: +11.3% a year | beta to the market 0.94
Cost and size: expense ratio 0.50% | net assets 1.25B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: BHP Group Ltd 14.3%, Commonwealth Bank of Australia 13.7%, National Australia Bank Ltd 6.3%, Westpac Banking Corp 6.2%, ANZ Group Holdings Ltd 6.0%
Sector mix: Financial services 43.9%, Basic materials 22.9%, Consumer cyclical 6.6%, Healthcare 6.0%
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

<details><summary><b>What analysts and big funds say</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score -0.40</summary>

```text
Rolled up from the 5 largest holdings, 46.5% of the fund by weight
Ratings by weight: buy 0.0% | hold 57.4% | sell 42.6% (mean 3.44 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -8.6% above the current prices
Holdings read: BHP.AX, CBA.AX, NAB.AX, WBC.AX, ANZ.AX
Recent rating changes among them: none reported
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
Share count change: 1 week: -2.9% (-38.12M) over 7d | 1 month: +8.9% (105.12M) over 34d
Shares outstanding: 44.72M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 5 headline(s), none naming EWA)

### Sweden (EWD) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Overall neutral as no material macro surprise or decisive technical break occurred; evidence is mixed.

**Main reasons it gave:**
- Analyst view: 100% buy rating on 29% of fund with +7.3% price target
- Fund flows: +16.3% share count increase over 1 month (net inflow)
- Technicals: price above 200‑day SMA but below 20‑day SMA, low volume (0.03× 20‑day avg)
- Macro: yields rose modestly across curve, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [ETFs Investing in Skanska AB Class B Stocks](https://www.tradingview.com/symbols/HAM-SKNB/etfs/)  
  <sub>TradingView, 23 hours ago</sub>  
  Explore funds investing in SKNB in a single list with price, expense ratio, and more stats for an in-depth analysis of new opportunities.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.47 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 51.58 (-0.2%), 50d 51.17 (+0.6%), 200d 51.40 (+0.2%); 50d below 200d
Momentum: RSI(14) 51.6 | MACD -0.210 vs signal -0.213 (histogram 0.003)
Returns: 1d +0.5% | 5d +3.0% | 1m -2.2% | 3m -2.1%
52-week range: 46.79 - 54.72 (now 59.1% of the way up)
Volatility: ATR(14) 0.81 (1.6% of price) | annualised 20d 28.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.53 | P/B 2.82 | P/S 2.81 | 3y earnings growth n/a
Yield: 3.5%
Three-year record: +16.1% a year | beta to the market 1.18
Cost and size: expense ratio 0.51% | net assets 1.10B
What it is made of: Stocks 99.2%, Cash 0.8%
Largest holdings: Spotify Technology SA 11.4%, Investor AB Class B 9.9%, Volvo AB Class B 6.4%, Atlas Copco AB Class A 6.2%, Sandvik AB 4.9%
Sector mix: Industrials 44.1%, Financial services 25.0%, Communication services 15.2%, Technology 6.9%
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 4 largest holdings, 29.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.3% above the current prices
Holdings read: SPOT, VOLV-B.ST, ATCO-A.ST, SAND.ST
Recent rating changes among them:
  - SPOT: 2026-10-23 Morgan Stanley: main, Overweight -> Overweight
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
Share count change: 1 week: -2.0% (-23.16M) over 7d | 1 month: +16.3% (155.76M) over 34d
Shares outstanding: 21.56M | fund size: 1.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No news, technicals show a downtrend with low volume, analyst view is bullish but only covers 45% of the fund, and fund flows are flat. No macro surprise or decisive technical break, so the overall call is neutral.

**Main reasons it gave:**
- No news in past 24 h
- Price below 20‑day, 50‑day, 200‑day SMAs; 50‑day SMA below 200‑day (downtrend)
- Low volume: 0.06× 20‑day average
- Analyst coverage 45%: 74.8% buy, price target +22.6% above current
- Flat fund flows: 0% change in share count over 1 week

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 40.63 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 41.45 (-2.0%), 50d 41.47 (-2.0%), 200d 42.01 (-3.3%); 50d below 200d
Momentum: RSI(14) 45.1 | MACD -0.467 vs signal -0.373 (histogram -0.094)
Returns: 1d +0.5% | 5d +1.4% | 1m -3.6% | 3m -6.6%
52-week range: 38.08 - 44.59 (now 39.2% of the way up)
Volatility: ATR(14) 0.64 (1.6% of price) | annualised 20d 27.8%
Volume: 0.06x the 20-day average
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
Three-year record: +14.6% a year | beta to the market 0.95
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 45.1% of the fund by weight
Ratings by weight: buy 74.8% | hold 25.2% | sell 0.0% (mean 2.02 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 79.50M | fund size: 3.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no macro surprise, technicals lack decisive break, and mixed but modestly positive signals from analysts, flows, and fundamentals.

**Main reasons it gave:**
- Analyst coverage: 90.8% buy rating, weighted price target +17.6% above current price
- Fund flows: +2.5% net inflow over 34 days, -0.9% outflow over 7 days
- Fund basics: P/E 14.58, yield 3.4%, three-year return +23% per year
- Technical: price 56.44 below 20‑day, 50‑day and 200‑day SMAs, RSI 50.2, low volume
- Macro: yields rising across curve, no policy surprise, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 56.44 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 56.70 (-0.4%), 50d 56.87 (-0.8%), 200d 58.23 (-3.1%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.466 vs signal -0.468 (histogram 0.002)
Returns: 1d +1.1% | 5d +2.9% | 1m +0.1% | 3m -8.0%
52-week range: 50.70 - 63.35 (now 45.4% of the way up)
Volatility: ATR(14) 0.95 (1.7% of price) | annualised 20d 31.9%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.58 | P/B 1.75 | P/S 1.42 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +23.0% a year | beta to the market 0.92
Cost and size: expense ratio 0.50% | net assets 1.19B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: UniCredit SpA 16.4%, Intesa Sanpaolo 13.8%, Enel SpA 11.7%, Eni SpA 5.5%, Generali 4.8%
Sector mix: Financial services 50.9%, Utilities 18.2%, Industrials 11.9%, Consumer cyclical 8.4%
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
Rolled up from the 5 largest holdings, 52.1% of the fund by weight
Ratings by weight: buy 90.8% | hold 9.2% | sell 0.0% (mean 2.11 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.6% above the current prices
Holdings read: UCG.MI, ISP.MI, ENEL.MI, ENI.MI, G.MI
Recent rating changes among them: none reported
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
Share count change: 1 week: -0.9% (-11.12M) over 7d | 1 month: +2.5% (29.27M) over 34d
Shares outstanding: 21.53M | fund size: 1.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall due to lack of macro surprise, mixed technicals, flat fund flows, and modest analyst optimism.

**Main reasons it gave:**
- Flat fund flows (0% change week/month) indicating no net demand
- Technical momentum neutral (RSI 51.2, MACD histogram -0.154)
- No macro surprise (yields modestly up, no rate or data shock)
- Analyst coverage 64.8% buy with only +2% price target

<details><summary><b>News</b> — score +0.00</summary>

- [EWO: Austria Offers Momentum With A Bank Risk (NYSEARCA:EWO)](https://seekingalpha.com/article/4973726-ewo-austria-offers-momentum-with-a-bank-risk)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The iShares MSCI Austria ETF is rated a "Hold," as recent outperformance and an expected ECB rate increase may support its bank-heavy portfolio.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.71 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 64.18 (-0.7%), 50d 62.52 (+1.9%), 200d 62.02 (+2.7%); 50d above 200d
Momentum: RSI(14) 51.2 | MACD 0.067 vs signal 0.220 (histogram -0.154)
Returns: 1d +1.0% | 5d +0.3% | 1m -2.0% | 3m +1.3%
52-week range: 56.31 - 66.56 (now 72.2% of the way up)
Volatility: ATR(14) 0.80 (1.3% of price) | annualised 20d 20.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 23.89 | P/B 4.18 | P/S 2.64 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +14.0% a year | beta to the market 0.82
Cost and size: expense ratio 0.50% | net assets 3.02B
What it is made of: Stocks 99.0%, Cash 1.0%
Largest holdings: Roche Holding AG Ordinary Shares new 15.0%, Novartis AG Registered Shares 12.9%, Nestle SA 11.4%, UBS Group AG Registered Shares 5.8%, Zurich Insurance Group AG 4.6%
Sector mix: Healthcare 40.1%, Financial services 19.2%, Consumer defensive 13.5%, Industrials 11.2%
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
Rolled up from the 5 largest holdings, 49.6% of the fund by weight
Ratings by weight: buy 64.8% | hold 35.2% | sell 0.0% (mean 2.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +2.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 28.62M | fund size: 1.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Price 61.23 below 20‑day SMA (62.54), 50‑day SMA (64.63), 200‑day SMA (65.10); RSI 43.1; volume 0.04× 20‑day average
- Treasury yields up: 3‑month +0.05, 5‑year +0.21, 10‑year +0.18; VIX 19.47 (down 8.8 on week) – no policy surprise
- Fund flows flat: 0% change week and month; shares unchanged at 5.55 M
- Analyst ratings 100% buy (42.3% coverage) with weighted price target +66.4% above current price

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 61.23 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 62.54 (-2.1%), 50d 64.63 (-5.3%), 200d 65.10 (-5.9%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD -1.230 vs signal -1.216 (histogram -0.013)
Returns: 1d +0.2% | 5d +1.5% | 1m -4.6% | 3m -10.0%
52-week range: 55.33 - 71.61 (now 36.2% of the way up)
Volatility: ATR(14) 1.17 (1.9% of price) | annualised 20d 33.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 42.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +66.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 5.55M | fund size: 339.83M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, mixed technicals, modest bullish analyst and flow signals offset by high valuation.

**Main reasons it gave:**
- Analyst coverage 37.7% of fund, all buy with +53.9% price target
- Fund flows net inflow over past month (+5.0% share count) but weekly outflow (-5.3%)
- Technicals mixed: price above 20‑day SMA but below 50‑day and 200‑day SMAs
- Macro unchanged: yields up modestly, no policy surprise, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [EWT Dec 2026 110.000 put (EWT261218P00110000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/EWT261218P00110000/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest EWT Dec 2026 110.000 put (EWT261218P00110000) stock quote, history, news and other vital information to help you with your stock trading and...
- [LONGPOINT ETF CORP SAVVYLONG 2X (ALPU.NE) Seasonal returns chart](https://uk.finance.yahoo.com/quote/ALPU.NE/seasonality/)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  LONGPOINT ETF CORP SAVVYLONG 2X (ALPU.NE) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [FIL ASIA ETF UNITS [FASI] (FASI.XA) holdings](https://www.google.com/goto?url=CAESbwHEIkXX20eCyg8cHLBr7V2cZw8QnXF0I9kXDG8aeSmrGWVhoSCF1J7W6L50u4z4HQr4xKAbStDCNci0i-VnFLHViIVB57e2_f4IisS5cY2JZLO-4WgIYhtkwJOMnsdhAmybI1rbCQk6pGZk2--cqA&gsessionid=vLFPujmmlbZk3CIyxumueWMiHZMDAuEFxv65LnlVhy5AZqqbkVbvWA)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  View top holdings and key holding information for FIL ASIA ETF UNITS [FASI] (FASI.XA).
- [JPMorgan ETFs (Ireland) ICAV - USD High Yield Bond Active UCITS ETF USD (dist) (JPUY.DE) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXNreZAMrrnGF3CmgDlbzhHjGNlTgO5KctygwW_UZbpex682ZNaOidaAT7h3XZy9W24SgDyTaPI3Hi46vGHYWE2RlZg0P9XvTUe-uAqCaXvrTXd6JRo83X2DEZ6RFZ3n2mglU_4RikBloXJHPTng&gsessionid=vLFPujmmlbZk3CIyxumueWMiHZMDAuEFxv65LnlVhy5AZqqbkVbvWA)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  JPMorgan ETFs (Ireland) ICAV - USD High Yield Bond Active UCITS ETF USD (dist) (JPUY.DE). 9.30 +0.01 (+0.14%). At close: 17:36:05 CET...
- [SSSPDR MSCI EMU UCITS ETF R (ZPRE.MU) performance history](https://www.google.com/goto?url=CAEScgHEIkXXhWLb3FYMDfQTfYOZVT4mWTwDmJ3uHBTquhtfwbw62SwJSyAN_H72w8QaMvTjTSLpx0_ORitS27k7XgSxZpmoYEW59-da4TVYd-oU9zi9f4k3YjK5vlpeVnewuGhd9UTXKTgUU3XD1c-k2gHnEw&gsessionid=vLFPujmmlbZk3CIyxumueWMiHZMDAuEFxv65LnlVhy5AZqqbkVbvWA)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  SSSPDR MSCI EMU UCITS ETF R (ZPRE.MU). 102.46 -0.22 (-0.21%). At close: 1 December at 8:14:36 CET. Trailing returns (%) vs. Benchmarks.
- [Global X Dow 30 Covered Call ETF (DJIA.MX) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXmBN-LBrRr0htzFrM1aiD9Fig06YFH86zR81NeUVmaPDyZqGhJzxWDCpRCRsDPjXjoLgVQs8_B6osRtZDRyl1gYB-yvIJyPmlttoFXzrYOBVA8_87_nhzkE3_-4GQcc5nMn1GmHBqXWhA0T6gJg&gsessionid=vLFPujmmlbZk3CIyxumueWMiHZMDAuEFxv65LnlVhy5AZqqbkVbvWA)  
  <sub>Yahoo Finance Australia, 16 hours ago</sub>  
  Global X Dow 30 Covered Call ETF (DJIA.MX). 420.07 0.00 (0.00%). At close: 5 November at 1:00:25 pm GMT-6. Historical seasonality.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 91.37 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 90.18 (+1.3%), 50d 102.16 (-10.6%), 200d 95.67 (-4.5%); 50d above 200d
Momentum: RSI(14) 47.8 | MACD -3.630 vs signal -4.733 (histogram 1.103)
Returns: 1d -2.9% | 5d +8.1% | 1m -9.2% | 3m -16.5%
52-week range: 60.03 - 118.00 (now 54.1% of the way up)
Volatility: ATR(14) 5.08 (5.6% of price) | annualised 20d 105.9%
Volume: 0.09x the 20-day average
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
Three-year record: +31.5% a year | beta to the market 1.35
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
Weighted price target: +53.9% above the current prices
Holdings read: 2330.TW, 2454.TW, 2317.TW, 3711.TW, 2308.TW
Recent rating changes among them: none reported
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
Share count change: 1 week: -5.3% (-612.54M) over 7d | 1 month: +5.0% (521.75M) over 34d
Shares outstanding: 120.37M | fund size: 11.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, mixed fund flows, modest bullish technicals with low volume, and a bullish analyst view limited to ~37% of the fund.

**Main reasons it gave:**
- Analyst consensus: 100% buy on top holdings with a weighted price target +15.2% above current prices
- Fund flows: net inflow of +3.2% over the past month but a -2.5% outflow in the past week, indicating mixed demand
- Technicals: price above 20‑, 50‑ and 200‑day SMAs with low volume and modest bullish momentum (RSI 54, MACD near zero)
- Macro: no policy or data surprise; yields rose modestly, VIX fell but remains elevated, and the yield curve stays upward sloping

<details><summary><b>News</b> — score +0.00</summary>

- [iShsIV-MSCI Eur.M-C E.W.U.ETF R (CEMT.HA) Performance History](https://ca.finance.yahoo.com/quote/CEMT.HA/performance/)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Current and Historical Performance Performance for iShsIV-MSCI Eur.M-C E.W.U.ETF R on Yahoo Finance.
- [CEMT.HA Interactive Stock Chart | iShsIV-MSCI Eur.M-C E.W.U.ETF R Stock](https://www.google.com/goto?url=CAESYwHEIkXXfKSQrODIr_LX7_5gAe13tMVOz3_a7R7Sld17Zptc74yropdW5VM35k2p6ttue_dQ6Jk5MCQP6jC_ELLRlskwnle3ZmY50E5DUyl59PChCVbpDWZsu0axF6sn5KHPmA&gsessionid=RkVAr4Vchi3n3-oUOSCgR8Wt3rA0F2PVmHNqGneoKQisaUd61MJq5w)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 47.44 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 46.99 (+0.9%), 50d 47.05 (+0.8%), 200d 47.06 (+0.8%); 50d below 200d
Momentum: RSI(14) 54.3 | MACD -0.220 vs signal -0.289 (histogram 0.069)
Returns: 1d +1.4% | 5d +3.4% | 1m -1.2% | 3m -1.6%
52-week range: 42.73 - 49.39 (now 70.6% of the way up)
Volatility: ATR(14) 0.65 (1.4% of price) | annualised 20d 24.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.62 | P/B 2.25 | P/S 1.41 | 3y earnings growth n/a
Yield: 3.1%
Three-year record: +17.4% a year | beta to the market 0.66
Cost and size: expense ratio 0.50% | net assets 3.73B
What it is made of: Stocks 98.5%, Other 1.0%, Cash 0.5%
Largest holdings: Shell PLC 9.9%, HSBC Holdings PLC 9.3%, AstraZeneca PLC 8.9%, Unilever PLC 4.4%, Rolls-Royce Holdings PLC 4.4%
Sector mix: Financial services 23.2%, Consumer defensive 15.3%, Energy 14.3%, Healthcare 13.9%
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
Rolled up from the 5 largest holdings, 36.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.2% above the current prices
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
Direction: money coming in (1 month)
Share count change: 1 week: -2.5% (-95.54M) over 7d | 1 month: +3.2% (117.80M) over 34d
Shares outstanding: 80.17M | fund size: 3.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as macro headwinds and weak technicals offset bullish fundamentals and analyst coverage.

**Main reasons it gave:**
- Analyst consensus 100% buy with +13.3% price target
- Fund flows flat: 0.0% share count change over 1 week
- Fund fundamentals: low P/E 12.23 and 3.3% yield indicating cheap valuation
- Technicals: price below 20d, 50d, 200d SMAs; RSI 46.4; low volume
- Macro: US Treasury yields up and dollar index +0.97% on the week, pressuring MXN assets

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 73.74 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 75.02 (-1.7%), 50d 74.10 (-0.5%), 200d 75.88 (-2.8%); 50d below 200d
Momentum: RSI(14) 46.4 | MACD -0.508 vs signal -0.295 (histogram -0.213)
Returns: 1d +0.7% | 5d +2.6% | 1m -2.8% | 3m -3.3%
52-week range: 67.45 - 81.23 (now 45.6% of the way up)
Volatility: ATR(14) 1.50 (2.0% of price) | annualised 20d 21.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 12.23 | P/B 1.88 | P/S 1.40 | 3y earnings growth n/a
Yield: 3.3%
Three-year record: +8.9% a year | beta to the market 0.99
Cost and size: expense ratio 0.50% | net assets 1.56B
What it is made of: Stocks 99.3%, Cash 0.7%
Largest holdings: Grupo Mexico SAB de CV Class B 14.9%, Grupo Financiero Banorte SAB de CV Class O 11.2%, Fomento Economico Mexicano SAB de CV Units Cons. Of 1 Shs-B- And 4 Shs-D- 8.9%, America Movil SAB de CV Ordinary Shares - Class B 7.9%, Cemex SAB de CV Cert Part Ord Repr 2 Shs-A- & 1 Shs-B- 4.6%
Sector mix: Consumer defensive 25.1%, Basic materials 24.7%, Financial services 18.1%, Industrials 12.7%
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 47.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 18.90M | fund size: 1.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: macro environment unchanged, technicals not decisive, fundamentals attractive but offset by high beta and tech exposure; flows show outflows but not enough to override.

**Main reasons it gave:**
- Fund flows show a -7.4% share count decline over the past month, indicating outflows
- Macro: US Treasury yields rising and dollar strengthening, potentially negative for Korean exports
- Technical: price below 50‑day and 200‑day SMA, low volume, no decisive break
- Fundamentals: low P/E (10.36) and strong 3‑year record (+35%/yr) but high beta (2.62) and tech‑heavy exposure

<details><summary><b>News</b> — score +0.00</summary>

- [iShares MSCI South Korea ETF (EWY.SN) Seasonal returns chart](https://uk.finance.yahoo.com/quote/EWY.SN/seasonality/)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  iShares MSCI South Korea ETF (EWY.SN) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [EWY Dec 2026 131.000 put (EWY261204P00131000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/EWY261204P00131000/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest EWY Dec 2026 131.000 put (EWY261204P00131000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 150.08 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 138.99 (+8.0%), 50d 157.00 (-4.4%), 200d 164.68 (-8.9%); 50d below 200d
Momentum: RSI(14) 54.0 | MACD -3.648 vs signal -6.377 (histogram 2.729)
Returns: 1d +0.7% | 5d +14.8% | 1m -1.0% | 3m -16.1%
52-week range: 88.58 - 219.20 (now 47.1% of the way up)
Volatility: ATR(14) 7.36 (4.9% of price) | annualised 20d 85.7%
Volume: 0.10x the 20-day average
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
Three-year record: +35.1% a year | beta to the market 2.62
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.40</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -7.4% (-1.83B) over 7d | 1 month: -7.4% (-1.84B) over 34d
Shares outstanding: 153.55M | fund size: 23.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise; technicals show a downtrend with weak momentum and very low volume; fund flows flat, indicating no net demand; analyst view is bullish but covers only 41.8% of the fund.

**Main reasons it gave:**
- Treasury yields up modestly, no policy surprise
- Price below 20d, 50d, and 200d SMAs (downtrend)
- RSI 46.5 and MACD near zero indicate weak momentum
- Fund flows flat (0% change) over 1 week and 1 month
- Analyst view: 100% buy on 41.8% of holdings, +32.6% price target

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 61.13 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 62.64 (-2.4%), 50d 63.48 (-3.7%), 200d 67.17 (-9.0%); 50d below 200d
Momentum: RSI(14) 46.5 | MACD -1.294 vs signal -1.285 (histogram -0.009)
Returns: 1d +1.2% | 5d +4.7% | 1m -2.9% | 3m -12.7%
52-week range: 56.26 - 81.60 (now 19.2% of the way up)
Volatility: ATR(14) 1.67 (2.7% of price) | annualised 20d 42.8%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.60</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.65 | P/B 1.96 | P/S 1.68 | 3y earnings growth n/a
Yield: 8.2%
Three-year record: +20.9% a year | beta to the market 1.12
Cost and size: expense ratio 0.59% | net assets 438.81M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Anglogold Ashanti PLC 11.3%, Naspers Ltd Class N 8.4%, Gold Fields Ltd 8.2%, Firstrand Ltd 7.5%, Standard Bank Group Ltd 6.4%
Sector mix: Financial services 36.0%, Basic materials 35.9%, Consumer cyclical 13.0%, Communication services 7.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.60</summary>

_Not available today._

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

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 7.90M | fund size: 482.93M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no material macro surprise or decisive technical break occurred; bullish analyst view and fundamentals are offset by strong outflows and macro headwinds.

**Main reasons it gave:**
- Fund flows show net outflows: -6.9% week, -5.3% month
- Analyst view covers 42% of fund with 100% buy rating and +20.9% price target
- Technical price above 20‑day SMA but below 50‑day and 200‑day SMA, low volume
- Macro: rising Treasury yields and stronger dollar pressure gold prices

<details><summary><b>News</b> — score +0.00</summary>

- [Options Whale Alert: $179K Bullish Short Put Opened on $GDXJ](https://www.moomoo.com/news/post/1006329217/options-whale-alert-179k-bullish-short-put-opened-on-gdxj)  
  <sub>Moomoo, 13 hours ago</sub>  
  VanEckJunior Gold Miners ETF(GDXJ.US)$ closed up 0.50% at $93.87. A trader sold 1009 Jan 15, 2027 $80.00 puts to open a Short Put.
- [YieldMax® ETFs Announces Weekly Distributions for Group 2 ETFs](https://www.globenewswire.com/news-release/2026/12/02/3413774/0/en/yieldmax-etfs-announces-weekly-distributions-for-group-2-etfs.html)  
  <sub>GlobeNewswire, 3 hours ago</sub>  
  CHICAGO and MILWAUKEE and NEW YORK, Dec. 02, 2026 (GLOBE NEWSWIRE) -- YieldMax® ETFs today announced distributions for the YieldMax® Group 2 weekly pay ETFs...
- [World’s major miners lose half-trillion dollars in value in four months as AI boom fades - FT](https://www.google.com/goto?url=CAESvgEBxCJF1xoVI0B9QQwIGG6bpI7ZSP7gK5b6hZs36H6GdaTL-SOnxvVcoSyNc7cT446cMv21znKVWnZwUs52kcx0QvTAraCOid6SwiT12d2bXgFbXHLxSxnd-ZMr4lp1g1B-Qowf7Njsgm2NvsbJjLniZaN-MuCbTnYCCQls0UuX_mgmbNJn6uak-z81Br1wd3ycDZFnZU1s-SrvaI-wJ4Qr6rF70jtkEkdjpY8s4k4-HfdfSulHt1nshTldGlJf&gsessionid=R4UUddN5hZWFQzy2ved5rl1-mXfnGb-pMgYhayLuUxWNqGSt-B6ISQ)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Nearly $500B has been wiped away from the value of the world's top mining companies in just four months, with the MSCI metals and mining index tumbling ~25%...
- [Gold price forecast: UBS cuts year-end target but keeps $5,000 call](https://www.google.com/goto?url=CAESqAEBxCJF17hj1V_gJAnuxPigNseQHQEa98JnxBzwqxdvNNO7owJL2kpawJ43zqRgssGJ6-2P87oW1IQbFNYIdaA8TlK79uY_IVmi28Qx9xdSFq08MURGR2NEt0m2v2jizJBhnrZyFhePkL3Us6tDgPyQ0lj8cW6RNJLefBmhXFMYEMTIiheVgkEXtrmg0U5wcojuWxmdDBYDtmH67-FEcuNhSIumUHdqU5w&gsessionid=R4UUddN5hZWFQzy2ved5rl1-mXfnGb-pMgYhayLuUxWNqGSt-B6ISQ)  
  <sub>Invezz, 4 hours ago</sub>  
  Gold price forecast: UBS cut its year-end 2026 gold target to $4250 from $4500 and its 2027 average to $4600, but kept its $5000 end-2027 call.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 79.88 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 79.58 (+0.4%), 50d 83.30 (-4.1%), 200d 88.17 (-9.4%); 50d below 200d
Momentum: RSI(14) 50.4 | MACD -2.048 vs signal -2.614 (histogram 0.566)
Returns: 1d +2.2% | 5d +11.9% | 1m +0.9% | 3m -18.2%
52-week range: 68.40 - 115.84 (now 24.2% of the way up)
Volatility: ATR(14) 3.55 (4.4% of price) | annualised 20d 68.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Equity Precious Metals
What it holds: P/E 12.25 | P/B 2.71 | P/S 3.99 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +37.1% a year | beta to the market 0.98
Cost and size: expense ratio 0.51% | net assets 23.82B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Newmont Corp 11.6%, Agnico Eagle Mines Ltd 11.3%, Barrick Mining Corp 8.2%, Wheaton Precious Metals Corp 5.5%, Franco-Nevada Corp 5.5%
Sector mix: Basic materials 100.0%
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 42.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.9% above the current prices
Holdings read: NEM, AEM.TO, ABX.TO, WPM.TO, FNV.TO
Recent rating changes among them:
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - AEM.TO: 2026-11-02 Freedom Broker: up, Hold -> Buy
  - ABX.TO: 2026-11-10 JP Morgan: main, Overweight -> Overweight
  - WPM.TO: 2026-10-08 UBS: main, Buy -> Buy
  - FNV.TO: 2026-11-12 HC Wainwright & Co.: reit, Buy -> Buy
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
Share count change: 1 week: -6.9% (-1.80B) over 7d | 1 month: -5.3% (-1.36B) over 32d
Shares outstanding: 304.99M | fund size: 24.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral call due to lack of macro catalyst, mixed technicals, flat flows, and high valuations despite strong analyst coverage

**Main reasons it gave:**
- Analyst coverage: 100% buy rating covering 42.2% of fund, price target +34.2% above current price
- Technical indicators mixed: price below 50‑day SMA, low volume (0.08× 20‑day avg), RSI 48.1, no decisive break
- Macro environment unchanged: yields up modestly (10‑yr +0.18% this week), inflation 3.7% above Fed target, no policy surprise
- Fund flows flat: share count unchanged (0% week/month), no net inflows/outflows

<details><summary><b>News</b> — score +0.60</summary>

- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price | Quotes & News](https://www.moomoo.com/stock/IGV-US?chain_id=Name1K9-3FXPhg.1lgurcg&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A57%2C%22f%22%3A%22www.moomoo.com%2Fstock%2FIFF-US%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest iShares Expanded Tech-Software Sector ETF (IGV) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF...
- [Daily ETF Flows: Outflows Hit DRAM](https://www.google.com/goto?url=CAESmgEBxCJF1waoCwYglra0QOuz224TDAC-yDLFfIfPtY3Uusp63QmMMqhOUupe3ofr6R_aCsWGW1R114JdorH5zp6J21gnj8WxyesxlyAlp5R_m5b2SZFJxJaRkzC6wqjjwViLzygd4xs7u0Yas7fsuRd3uHqadOGq4wSr6V7aPqK_jtVqJ3L0HZMCwE0wFqGyAIb4-P-ij8ktPLWJ&gsessionid=vRrZjGYrKlKd8YI3A4L4iqUK3jsszA5zuqW_4Z2_XCil2nptJ6vo1g)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  Top 10 Creations (All ETFs). Ticker. Name. Net Flows ($, mm). AUM ($, mm). AUM % Change. SOXX · iShares Semiconductor ETF. 2,689.95. 36,995.25. 7.27%.
- [KuCoin Futures Will List Multiple Stock Index Perpetual Contracts (2026-12-02)](https://www.google.com/goto?url=CAESrwEBxCJF12jUnBfoZtGIAaDZR_n8o__QoCyv2tfKNQBM6jmUH6zheBgTBO-aUvmcmpAwjZeywb_0jORFDvhYNNRRTCE1dkoW9nz8nuAawngEH-_YpyHuEKRBsoVM-GsHQEiiRK1uDXd4oeA_Ra-QTdpM0KlymaWj86tr8U7Su-52hY7UJcLwjjOfmcYKiYVzeT4Vpl6c9idMqXLGjB-g1o2dib5fxQNrfFK7fB9SMF5O&gsessionid=vRrZjGYrKlKd8YI3A4L4iqUK3jsszA5zuqW_4Z2_XCil2nptJ6vo1g)  
  <sub>KuCoin, 8 hours ago</sub>  
  KuCoin will officially launch Stock Index Perpetual Contracts for users in supported countries and regions. For more details about the product, please refer...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.60</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 99.28 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 98.43 (+0.9%), 50d 104.27 (-4.8%), 200d 94.93 (+4.6%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD -1.880 vs signal -2.430 (histogram 0.550)
Returns: 1d -0.5% | 5d +4.1% | 1m -2.6% | 3m -4.0%
52-week range: 74.67 - 112.67 (now 64.8% of the way up)
Volatility: ATR(14) 3.04 (3.1% of price) | annualised 20d 35.8%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.30</summary>

```text
Fund type: Technology
What it holds: P/E 30.79 | P/B 7.22 | P/S 8.03 | 3y earnings growth n/a
Yield: 0.0%
Three-year record: +8.0% a year | beta to the market 1.25
Cost and size: expense ratio 0.38% | net assets 13.46B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Palo Alto Networks Inc 9.1%, Palantir Technologies Inc Ordinary Shares - Class A 9.0%, Microsoft Corp 8.8%, CrowdStrike Holdings Inc Class A 8.6%, Oracle Corp 6.7%
Sector mix: Technology 94.4%, Communication services 3.6%, Financial services 1.7%, Consumer cyclical 0.2%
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 42.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 12.50M | fund size: 1.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: strong outflows (-11.6% month, -3% week) suggest bearish sentiment, while analyst coverage (100% buy on 24.8% of fund, +12.4% price target) is bullish but thin. Technicals are mixed (price above SMAs but MACD slightly bearish and very low volume). Macro backdrop shows no policy surprise, modest yield rises and a stronger dollar. Overall, the evidence does not justify a directional tilt.

**Main reasons it gave:**
- Fund flows: share count down 11.6% over the past month (-$750.9M)
- Analyst view: 100% buy rating on 24.8% of fund, price target +12.4% above current price
- Technical: price above 20-day, 50-day, 200-day SMAs but MACD histogram -0.017 (slightly bearish) and volume 0.07x 20-day average
- Macro: US Treasury yields up (10-year +0.18% on week) and dollar index up 0.97% on week, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [iShares Trust - iShares MSCI India ETF (INDA.SN) Seasonal returns chart](https://www.google.com/goto?url=CAEScwHEIkXX_yxGbOVrgNvICfT5wM_SgT_okQCgYwoYlbteQUniQbktsMGuUI5FdlBhvrJX1xu-x_E0hL3CQ-YnVNfDPBF-aSZEnohRhbY9JSmMMeAaqh6QoTZxz-BU5wEHcGsfltiY47U5jq2Xw-YG29VrYQs&gsessionid=_aTAQuyq7nRw6Km2QtN-AiSGKBCOH99X1rtmQQx5UFPeQPMrafucgQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  iShares Trust - iShares MSCI India ETF (INDA.SN) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [India's Growth Momentum Strengthens: 6 ETFs to Play Its Long-Term Potential](https://www.zacks.com/stock/news/3038091/indias-growth-momentum-strengthens-6-etfs-to-play-its-long-term-potential)  
  <sub>Zacks Investment Research, 24 hours ago</sub>  
  As investors diversify beyond AI-heavy markets, India's improving growth outlook is attracting attention. Explore six ETFs for exposure to the country's...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 52.72 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 51.92 (+1.5%), 50d 49.03 (+7.5%), 200d 49.07 (+7.4%); 50d below 200d
Momentum: RSI(14) 63.3 | MACD 1.160 vs signal 1.177 (histogram -0.017)
Returns: 1d -0.5% | 5d -0.0% | 1m +8.8% | 3m +5.5%
52-week range: 45.42 - 54.56 (now 79.8% of the way up)
Volatility: ATR(14) 0.64 (1.2% of price) | annualised 20d 16.8%
Volume: 0.07x the 20-day average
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
Three-year record: +5.4% a year | beta to the market 0.61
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 24.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.40 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.4% above the current prices
Holdings read: HDFCBANK.NS, ICICIBANK.NS, RELIANCE.NS, BHARTIARTL.NS, INFY.NS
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
Share count change: 1 week: -3.0% (-180.41M) over 7d | 1 month: -11.6% (-750.90M) over 32d
Shares outstanding: 108.94M | fund size: 5.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, data in line with expectations, technicals lack decisive break, mixed fund flows.

**Main reasons it gave:**
- Fed target unchanged at 4.0% with no rate surprise
- Macro data (inflation 3.7%, unemployment 4.1%) in line with expectations
- Technical indicators show price above SMAs but volume is 0.01x 20‑day average, no decisive break
- Fund flows mixed: +5.9% net inflow over month but -2.6% outflow over week, indicating limited conviction

<details><summary><b>News</b> — score +0.00</summary>

- [iShares U.S. Transportation ETF (IYT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IYT/)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  The fund generally will invest at least 80% of its assets in the component securities of its underlying index. The underlying index measures the performance of...
- [3 ETFs Are Raising Recession Concerns That Could Put Retirement Portfolios to the Test](https://financebuzz.com/news/etfs-recession-signals-retirement-portfolio)  
  <sub>FinanceBuzz, 4 hours ago</sub>  
  GDP grew 4.3% in Q3, but three ETFs tracking copper, transports, and quality stocks are flashing warning signs. Here is what that could mean for retirees.
- [Copper and Quality ETFs Slump as Transport Fund Stalls, U.S. Risks Rise](https://www.google.com/goto?url=CAESYQHEIkXXMz_IxRcPED1JAYVRAfcPqzKGrJ1YXI3WxY19_EFgwBdDnY_omSPV3h1JrFVkLG1cG2lN9_P_6bsQgd8wgc7WuaKB69OlRNnkfW8z07HLAFbrY6wUMJILia8YF3M&gsessionid=6g1siQuQuI1RwZT-7QlV2qq22EJGhR78Z-vrTxXHUS2O9dAGElp4aw)  
  <sub>매일경제, 14 hours ago</sub>  
  Although the U.S. economy posted its fastest growth in three years, some in financial markets are warning of a slowdown. ETFs investing in copper and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 84.15 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 82.57 (+1.9%), 50d 81.17 (+3.7%), 200d 82.11 (+2.5%); 50d below 200d
Momentum: RSI(14) 57.9 | MACD 0.294 vs signal 0.151 (histogram 0.144)
Returns: 1d +0.6% | 5d +4.6% | 1m +1.3% | 3m +1.0%
52-week range: 72.18 - 90.01 (now 67.2% of the way up)
Volatility: ATR(14) 1.65 (2.0% of price) | annualised 20d 29.1%
Volume: 0.01x the 20-day average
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
Three-year record: +11.7% a year | beta to the market 1.24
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
Weighted price target: +16.7% above the current prices
Holdings read: UNP, UBER, CSX, UPS, NSC
Recent rating changes among them:
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
  - UBER: 2026-11-06 UBS: main, Buy -> Buy
  - CSX: 2026-10-27 Susquehanna: main, Positive -> Positive
  - UPS: 2026-10-28 UBS: main, Buy -> Buy
  - NSC: 2026-10-23 Citigroup: main, Neutral -> Neutral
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
Share count change: 1 week: -2.6% (-53.98M) over 7d | 1 month: +5.9% (114.49M) over 34d
Shares outstanding: 24.31M | fund size: 2.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals weak but not decisive, analyst view neutral (100% hold), modest positive fundamentals, positive fund flows (+12.8% month) but overall no clear catalyst.

**Main reasons it gave:**
- Technical: price below 20‑day, 50‑day, 200‑day SMAs (‑2.8% to ‑2.5%)
- Momentum: RSI 40.2 and MACD negative (‑0.724 vs signal ‑0.492)
- Fund flows: share count +12.8% month (net inflows)
- Analyst view: 100% hold, mean rating 2.62, price target +17.1% above current

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 69.09 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 71.07 (-2.8%), 50d 70.88 (-2.5%), 200d 71.11 (-2.8%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -0.724 vs signal -0.492 (histogram -0.232)
Returns: 1d +0.3% | 5d -1.0% | 1m -6.3% | 3m -6.9%
52-week range: 62.62 - 77.93 (now 42.3% of the way up)
Volatility: ATR(14) 1.30 (1.9% of price) | annualised 20d 18.9%
Volume: 0.07x the 20-day average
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
Three-year record: +18.6% a year | beta to the market 0.97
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
Weighted price target: +17.1% above the current prices
Holdings read: GBCI, UCB, TXCP, OZK, EBC
Recent rating changes among them:
  - GBCI: 2026-10-26 Piper Sandler: main, Overweight -> Overweight
  - UCB: 2026-10-21 Stephens & Co.: main, Overweight -> Overweight
  - TXCP: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - OZK: 2026-10-30 Keefe, Bruyette & Woods: main, Market Perform -> Market Perform
  - EBC: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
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
Share count change: 1 week: +0.1% (2.41M) over 7d | 1 month: +12.8% (451.57M) over 32d
Shares outstanding: 57.70M | fund size: 3.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The analyst view is strongly bullish (100% buy, +16.7% price target) while fund flows show a clear outflow (-7.7% share count over the past month) and technicals are mixed (price above short‑term SMAs but below the 200‑day SMA, low volume). Macro conditions show no surprise, and fundamentals are neutral‑to‑slightly positive. The bullish analyst signal is offset by bearish flow and neutral technical/fundamental backdrop, leading to a neutral overall stance.

**Main reasons it gave:**
- Analyst coverage: 100% buy rating with +16.7% price target for top holdings
- Fund flows: 7.7% share count decline over past month indicating net outflows
- Technicals: price above 20‑day and 50‑day SMA but below 200‑day SMA, low volume, modest momentum
- Macro: no policy or data surprise; yields modestly higher, VIX down but still elevated
- Fundamentals: P/E 14.14, yield 3.0%, low beta 0.20, three‑year record slightly negative

<details><summary><b>News</b> — score +0.00</summary>

- [(KSA) Movement Within Algorithmic Entry Frameworks](https://news.stocktradersdaily.com/news_release/39/KSA_Movement_Within_Algorithmic_Entry_Frameworks_120226022401_1796196241.html)  
  <sub>Stock Traders Daily, 13 hours ago</sub>  
  Key findings for Ishares Msci Saudi Arabia Etf (NYSE: KSA). Near-Term Strong Sentiment Could Influence Neutral Mid and Long-Term Outlook...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 35.72 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 35.40 (+0.9%), 50d 35.46 (+0.7%), 200d 37.53 (-4.8%); 50d below 200d
Momentum: RSI(14) 56.7 | MACD -0.013 vs signal -0.065 (histogram 0.052)
Returns: 1d +0.5% | 5d +2.6% | 1m +4.2% | 3m -7.1%
52-week range: 33.69 - 40.63 (now 29.3% of the way up)
Volatility: ATR(14) 0.34 (1.0% of price) | annualised 20d 13.8%
Volume: 0.19x the 20-day average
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
Three-year record: -0.6% a year | beta to the market 0.20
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 45.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.7% above the current prices
Holdings read: 1120.SR, 2222.SR, 1180.SR, 7010.SR, 1211.SR
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.35</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.9% (-10.71M) over 7d | 1 month: -7.7% (-47.00M) over 32d
Shares outstanding: 15.71M | fund size: 561.25M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bearish technicals and outflows offset a strong analyst bullish view and attractive fundamentals.

**Main reasons it gave:**
- Fund flows show outflows: share count down 1.8% in the past week and 6.4% over the past month
- Technical indicators are bearish: price below 20‑day, 50‑day and 200‑day SMAs, RSI 41.6, MACD negative, and volume at 5% of 20‑day average
- Analyst coverage is strongly bullish: 100% buy rating and weighted price target 71.5% above current price
- Macro environment unchanged: yields modestly higher, VIX down but still elevated, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Responsive Playbooks and the MCHI Inflection](https://news.stocktradersdaily.com/news_release/78/Responsive_Playbooks_and_the_MCHI_Inflection_120226060802_1796209682.html)  
  <sub>Stock Traders Daily, 9 hours ago</sub>  
  Price-action only: Ishares Msci China Etf (MCHI) movements set the tone for institutional models. Responsive Playbooks and the MCHI Inflection.
- [MCHI May 2027 60.000 call (MCHI270521C00060000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXHGh2SLzkdB2_DNgVTG3jqlcNlkJEbCCm4fbw9gsXbS3oKPEbe6zGr-nmDoAXOw4EMNdyfMInlFu78rI2no_ZBofjbie18_chxdR21RBwPj0Qb4rlnoLZLmL4calK45fxZLrGSnuP2dR6YIVEhTI&gsessionid=YYlHgYrd5bcAv3gTZi2LfOoepzVnsmDwj1nqxCoUaoS4WWpTxBYu9Q)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest MCHI May 2027 60.000 call (MCHI270521C00060000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 47.69 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 48.88 (-2.4%), 50d 50.19 (-5.0%), 200d 54.29 (-12.2%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -0.902 vs signal -0.931 (histogram 0.029)
Returns: 1d -0.1% | 5d +2.3% | 1m -3.8% | 3m -12.6%
52-week range: 46.02 - 64.26 (now 9.1% of the way up)
Volatility: ATR(14) 0.75 (1.6% of price) | annualised 20d 26.8%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Greater China Region
What it holds: P/E 11.09 | P/B 1.27 | P/S 1.27 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +6.5% a year | beta to the market 0.47
Cost and size: expense ratio 0.59% | net assets 5.49B
What it is made of: Stocks 99.5%, Cash 0.5%
Largest holdings: Tencent Holdings Ltd 13.2%, Alibaba Group Holding Ltd Ordinary Shares 9.1%, China Construction Bank Corp Class H 4.8%, Industrial And Commercial Bank Of China Ltd Class H 2.9%, Xiaomi Corp Class B 2.5%
Sector mix: Consumer cyclical 23.1%, Financial services 22.5%, Communication services 17.5%, Technology 9.9%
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

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 32.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +71.5% above the current prices
Holdings read: 0700.HK, 9988.HK, 00939, 01398, 1810.HK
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
Share count change: 1 week: -1.8% (-97.27M) over 7d | 1 month: -6.4% (-372.42M) over 32d
Shares outstanding: 114.49M | fund size: 5.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no macro surprise, no decisive technical break, and mixed signals from fundamentals and technicals. Positive fund flows and bullish analyst consensus are offset by downtrend on price and high valuation in a rising-rate environment.

**Main reasons it gave:**
- Fund flows: +10.3% share count increase over 34 days indicating inflows
- Analyst view: 100% buy consensus with price target +50.5% above current price
- Technical: price below 20‑day, 50‑day and 200‑day SMAs, indicating downtrend
- Fund basics: high P/E 28.2 and beta 2.12, suggesting valuation pressure in a rising-rate environment
- Macro: Treasury yields up modestly, no policy surprise, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [SMH vs. SOXX: Nvidia is the Tiebreaker Right Now](https://www.fool.com/investing/2026/12/02/smh-vs-soxx-nvidia-is-tiebreaker-right-now/)  
  <sub>The Motley Fool, 33 minutes ago</sub>  
  Two of the industry's biggest semiconductor-related exchange-traded funds — the VanEck Semiconductor ETF (SMH +3.99%) and the iShares Semiconductor ETF...
- [SMH: Sell After A 17% Bounce (Rating Downgrade) (NASDAQ:SMH)](https://seekingalpha.com/article/4973860-smh-sell-after-a-17-percent-bounce-downgrade)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  SMH ETF bounced by around 17% due to the perceived Trump put on Nvidia and the broad AI capex beneficiary trade affecting all semiconductors.
- [VanEck Semiconductor ETF downgraded to Sell after 17% bounce](https://www.google.com/goto?url=CAEShAEBxCJF15cjAXgYhn3TFku9IVaT0ymR8Pr-ZPYfZCvuAvIrYYGusfQE5XhXOeGccmDpI9jFET-l4tmSln-cxFbojvntqW_FkTw8wTcKY7BUbFzf0_H4V4H5jQmlOhs3mjkdjslMYBVG7WmZc5PiYeP1CZCY2FRzEjic1YdLt8E6Q0o-O3E&gsessionid=m8gfiXP7Acj6re905R9GYbrRIRTf6uxqaTRpxU3eYK32TEJpkDZi0A)  
  <sub>Crypto Briefing, 3 hours ago</sub>  
  VanEck Semiconductor ETF downgraded to Sell after a 17% bounce, as analyst Tokic warns the selloff will resume amid weakening AI hardware demand.
- [VanEck Semiconductor ETF (SMH)](https://www.google.com/goto?url=CAESkwEBxCJF1-pjA8eMXrUlaoyPnsHg36pa0pnVJgDF4CYVk8z7NymsdFmcPogoL78zTOkOHEKBvdyYs27CRNgCmwBSpf5RTO8qg0C7stuyi2Y2mB-yymaRovHcuH_hU8eVI2tgPVzU4NOglvF9aE1yQCyr0IoDxbiZlsvcx2ZRH4bhVkiyAbDmb0jTUMByhfiIywf0mm4&gsessionid=m8gfiXP7Acj6re905R9GYbrRIRTf6uxqaTRpxU3eYK32TEJpkDZi0A)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  View the basic SMH option chain and compare options of VanEck Semiconductor ETF on Yahoo Finance.
- [Chip stocks carry the Nasdaq 100 higher as the average stock and health care lag](https://www.google.com/goto?url=CAESqAEBxCJF1zTHDPH6bdGAMqmQfG2-JwbrfSFuVaDWT5zzsVM9N6v_2Q9ONEdEedcIMD23O6FlKCD9tkH1ewxRqI1F4-htfT92tW9_uKHdZvfsatFyQDQcoK9rP22hYYl12ZahKtRzzJzPZsL8iFUQvpJuyC_l3EhtUL_WLUVe1qD8C-hrwyTNuJ36JsknzOog-hKyfJz1aZzyXdHFXLWaFkHFzKu-QpKJL3E&gsessionid=m8gfiXP7Acj6re905R9GYbrRIRTf6uxqaTRpxU3eYK32TEJpkDZi0A)  
  <sub>Quantisnow, 17 hours ago</sub>  
  On Dec. 1, 2026, the Nasdaq 100 fund QQQ rose 1.84% and the VanEck Semiconductor ETF rose 4.16%, while the equal-weight S&P 500 fund RSP gained 0.44%.
- [Cerebras Soars On Nvidia Deal: Barclays Buries Bear Case - Cerebras Systems (NASDAQ:CBRS)](https://www.google.com/goto?url=CAESvQEBxCJF1x2o27IEuFuXOHgT99mGrmC8BUq-AMTctRzqgxt66z1GQ27wa1x3iHso-gyeH3UmH705HH0eho8YPOL0IwIsjrNmzOyBb7DKBotTftE6_SRgQvJv_mJ3P3r4guFfOJwCSjAhfLPFbfXhjNuTBAagcmH0Jmk7mQE0urAlH89PgZ3tAXJHUM7cws9_fcBlIwJXsfWK2UUf1MXad0wRGNOozWeh3T78DmCpPgBw3n6QaMMsKGTw9IhLzSs&gsessionid=m8gfiXP7Acj6re905R9GYbrRIRTf6uxqaTRpxU3eYK32TEJpkDZi0A)  
  <sub>Benzinga, 23 hours ago</sub>  
  Cerebras (CBRS) soars on a multiyear Nvidia inference deal. Barclays says the tie-up buries the 'flash in the pan' bear case on its wafer-scale chips.
- [Damir Tokic Downgrades VanEck Semiconductor ETF After 17% Rebound](https://www.google.com/goto?url=CAESagHEIkXXjX79CJYvSf41U76WY3u-FhmSwfkGLfiSXeH03KggI80C4qbAs7R8uBsdKr_I-XqLcK-zyzAiEKTJTqpPIEasyKmTmANKGqeiV-yP-45itL0wa9DMqUf7anCbcp2zy3bSymSXtPU&gsessionid=m8gfiXP7Acj6re905R9GYbrRIRTf6uxqaTRpxU3eYK32TEJpkDZi0A)  
  <sub>www.tokenpost.com, 3 hours ago</sub>  
  Contributor Damir Tokic downgraded the VanEck Semiconductor ETF (SMH) to Sell on Dec. 2, citing his expectation that artificial intelligence-related capital...
- [S&P 500, Nasdaq Gain On Support From Revival In AI Trade — AMD, NVDA, TSLA, CBRS In Focus](https://www.google.com/goto?url=CAES1AEBxCJF1wjNq5sd-C-f3CPBQ2Uy-TjE-I09DhZstgR5DRJfbKtGicaGocxb9yB69-Z9YZBrsM_8Qa91E4dmSg43yDvo4jp708_dLc3gOT49sxOvsZWHABhSUEHPij71h-yHZ1mljl4gvGKI0Rtgz_msYKZALo0qUDWLtgEkx_38TKLSqdJl2-mGRNpiumngarS5n9YcUPfXKN2t2QHAiGlJcqtMHc_9GTIA03nvgpRH6Gh7L57JKDA86TZFfIhNZEGClwnJRZHcI9QbppG9gtUf-drcpw&gsessionid=m8gfiXP7Acj6re905R9GYbrRIRTf6uxqaTRpxU3eYK32TEJpkDZi0A)  
  <sub>Stocktwits, 16 hours ago</sub>  
  The S&P 500 and Nasdaq ended higher on Tuesday, driven by strong gains in AI and technology shares, while Nvidia (NVDA) stock rose after President Donald...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 458.85 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 461.81 (-0.6%), 50d 530.68 (-13.5%), 200d 526.55 (-12.9%); 50d above 200d
Momentum: RSI(14) 45.6 | MACD -22.708 vs signal -26.769 (histogram 4.061)
Returns: 1d -1.8% | 5d +7.5% | 1m -9.7% | 3m -16.6%
52-week range: 339.24 - 668.91 (now 36.3% of the way up)
Volatility: ATR(14) 26.67 (5.8% of price) | annualised 20d 94.1%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

```text
Fund type: Technology
What it holds: P/E 28.22 | P/B 9.76 | P/S 11.19 | 3y earnings growth n/a
Yield: 0.2%
Three-year record: +41.6% a year | beta to the market 2.12
Cost and size: expense ratio 0.35% | net assets 66.44B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: NVIDIA Corp 20.2%, Taiwan Semiconductor Manufacturing Co Ltd ADR 9.6%, Texas Instruments Inc 5.7%, Broadcom Inc 5.6%, Advanced Micro Devices Inc 5.3%
Sector mix: Technology 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.10</summary>

_Not available today._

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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 46.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +50.5% above the current prices
Holdings read: NVDA, TSM, TXN, AVGO, AMD
Recent rating changes among them:
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - TSM: 2026-11-04 Bernstein: main, Outperform -> Outperform
  - TXN: 2026-10-22 Jefferies: main, Hold -> Hold
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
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
Share count change: 1 week: +2.6% (1.70B) over 7d | 1 month: +10.3% (6.35B) over 34d
Shares outstanding: 148.06M | fund size: 67.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral call due to lack of macro catalyst, flat fund flows, and weak technicals despite strong analyst consensus.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs (trend negative)
- Flat fund flows: share count unchanged (+0.0% week, +0.0% month)
- Macro unchanged: Treasury yields up across curve, no policy surprise
- Analyst view: 100% buy rating, +34.7% price target

<details><summary><b>News</b> — score +0.00</summary>

- [Fitch Assigns Initial Credit Ratings to Vakıf Finansal Kiralama](https://www.tipranks.com/news/company-announcements/fitch-assigns-initial-credit-ratings-to-vakif-finansal-kiralama)  
  <sub>TipRanks, 7 hours ago</sub>  
  Vakif Finansal Kiralama AS ( ($TR:VAKFN) ) has issued an announcement. Fitch Ratings assigned initial credit ratings to Vakıf Finansal Kiralama A.Ş. in a...
- [Akbank Reports Completed Coupon Payment on USD 125 Million Bond](https://www.tipranks.com/news/company-announcements/akbank-reports-completed-coupon-payment-on-usd-125-million-bond)  
  <sub>TipRanks, 6 hours ago</sub>  
  Akbank TAS ( ($TR:AKBNK) ) has shared an update. Akbank TAS reported that the coupon payment dated Dec. 2, 2026, on its USD 125 million overseas bond (ISIN...
- [Lider Faktoring Reports TRY 10,411,000 Coupon Payment](https://www.google.com/goto?url=CAESowEBxCJF13gVrxRFYt0tN3qLiCB1J8w7fZ5X-Ppnpw9buBEZWwrDlR3Bnap3DK0hdmx7vJ7SRVdOkcHaLwvp9Oa-LN38ZXJXuPG5rhlAuoT3l2XGYITYX05VXxZnucoLapiCVDdFuh8ohmVW60j6qMhjnetQYSyOfIVPCn_-RTbYqYKexnDtvc1GSqPGIerDUditJdSF789J6c5rC3s1I4ovjCB3&gsessionid=02i8NpEQEgYC8fVbc8rmg0vZ_WTxXiWBI5xi2q2BaqxCW86BES0v3w)  
  <sub>TipRanks, 8 hours ago</sub>  
  Lider Faktoring Anonim Sirketi ( ($TR:LIDFA) ) has provided an announcement. Lider Faktoring A.Ş. disclosed a TRY 100 million debt instrument sold to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 29.75 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 30.79 (-3.4%), 50d 32.18 (-7.5%), 200d 37.93 (-21.6%); 50d below 200d
Momentum: RSI(14) 40.7 | MACD -0.780 vs signal -0.776 (histogram -0.004)
Returns: 1d -0.8% | 5d +1.1% | 1m -1.1% | 3m -24.8%
52-week range: 29.08 - 43.74 (now 4.6% of the way up)
Volatility: ATR(14) 0.63 (2.1% of price) | annualised 20d 34.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 11.63 | P/B 1.01 | P/S 0.62 | 3y earnings growth n/a
Yield: 2.8%
Three-year record: -3.9% a year | beta to the market 0.60
Cost and size: expense ratio 0.59% | net assets 146.42M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Aselsan Elektronik Sanayi Ve Ticaret AS 13.3%, Tupras-Turkiye Petrol Rafineleri AS 10.9%, Bim Birlesik Magazalar AS 9.8%, Akbank TAS 6.2%, Turk Hava Yollari AO 4.6%
Sector mix: Industrials 30.8%, Financial services 16.9%, Consumer defensive 12.9%, Energy 10.9%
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

<details><summary><b>What analysts and big funds say</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.70</summary>

```text
Rolled up from the 5 largest holdings, 44.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.65 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 15.65M | fund size: 465.59M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as there is no material macro surprise, technicals are mixed, and fund flows show mixed recent activity despite a bullish analyst view.

**Main reasons it gave:**
- Analyst coverage of top holdings is 100% buy with a +15.7% price target (40.2% weight)
- Fund flows show a recent weekly outflow of -1.6% (-$1.12B) despite a monthly inflow of +1.5% (+$1.04B)
- Technical indicators mixed: price above 50‑day SMA but 50‑day SMA below 200‑day SMA, MACD histogram negative
- Macro: Treasury yields rose modestly (10‑yr +0.18% to 5.08%) with no policy surprise, keeping REITs under pressure

<details><summary><b>News</b> — score +0.00</summary>

- [A Couple Has $40K to Invest in Rental Property. Experienced Landlords Say It May Not Be Enough](https://www.benzinga.com/real-estate/26/12/63787108/a-couple-has-40k-to-invest-in-rental-property-experienced-landlords-say-it-may-not-be-enough)  
  <sub>Benzinga, 34 minutes ago</sub>  
  Quick Read A couple with two young children and $40000 set aside for real estate is reconsidering buying a rental property after calculating the costs and...
- [How To Invest In Real Estate With Little Money: Best Platforms Compared](https://thecollegeinvestor.com/93306/how-to-invest-in-real-estate-with-little-money/)  
  <sub>The College Investor, 19 hours ago</sub>  
  Invest in real estate with as little as $10. Compare Arrived, Fundrise and REIT ETFs on minimums, fees and how fast you can get your money out.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 95.42 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 95.63 (-0.2%), 50d 93.09 (+2.5%), 200d 95.04 (+0.4%); 50d below 200d
Momentum: RSI(14) 53.3 | MACD 0.354 vs signal 0.457 (histogram -0.102)
Returns: 1d +0.5% | 5d +0.7% | 1m +0.4% | 3m -0.4%
52-week range: 87.00 - 100.95 (now 60.4% of the way up)
Volatility: ATR(14) 1.37 (1.4% of price) | annualised 20d 19.5%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

```text
Fund type: Real Estate
What it holds: P/E 29.56 | P/B 2.43 | P/S 4.77 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +9.4% a year | beta to the market 0.92
Cost and size: expense ratio 0.13% | net assets 69.46B
What it is made of: Stocks 99.4%, Cash 0.3%, Other 0.3%
Largest holdings: Vanguard Real Estate II Index 14.6%, Welltower Inc 8.9%, Prologis Inc 6.5%, Equinix Inc 5.4%, American Tower Corp 4.8%
Sector mix: Real estate 99.5%, Communication services 0.4%, Energy 0.1%, Industrials 0.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.10</summary>

_Not available today._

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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 40.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.51 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.7% above the current prices
Holdings read: VRTPX, WELL, PLD, EQIX, AMT
Recent rating changes among them:
  - WELL: 2026-11-11 UBS: main, Buy -> Buy
  - PLD: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - EQIX: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - AMT: 2026-11-05 Argus Research: reit, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.6% (-1.12B) over 7d | 1 month: +1.5% (1.04B) over 34d
Shares outstanding: 729.99M | fund size: 69.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral stance as no macro surprise, mixed fund flows, modest analyst view, and positive but not decisive fundamentals.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (+0.05% to +0.21%) with no surprise
- XBI price 12.5% above 200‑day SMA, but volume only 0.16× 20‑day average
- Analyst coverage thin (9.5% of fund) with 75% buy rating and +4.4% price target
- Fund flows mixed: -8.5% share count week vs +3.8% month

<details><summary><b>News</b> — score +0.00</summary>

- [State Street SPDR S&P Biotech ETF (XBI) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XBI/)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  State Street SPDR S&P Biotech ETF (XBI) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET,...
- [Biotech Stocks Are Beating the Market: Why IBB and XBI Are Surging](https://marketwise.com/money-megatrends/this-sector-is-making-investors-rich-are-you-one-of-them/)  
  <sub>MarketWise, 19 hours ago</sub>  
  Biotechnology stocks are outperforming the broader market. Here's why the IBB and XBI biotech ETFs could benefit from an overlooked growth trend.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 162.71 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 152.63 (+6.6%), 50d 152.74 (+6.5%), 200d 144.60 (+12.5%); 50d above 200d
Momentum: RSI(14) 62.4 | MACD 1.751 vs signal 0.047 (histogram 1.704)
Returns: 1d +1.5% | 5d +3.8% | 1m +7.0% | 3m -1.6%
52-week range: 118.46 - 169.55 (now 86.6% of the way up)
Volatility: ATR(14) 4.92 (3.0% of price) | annualised 20d 47.5%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Health
What it holds: P/E n/a | P/B 0.21 | P/S 0.13 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +28.8% a year | beta to the market 1.01
Cost and size: expense ratio 0.35% | net assets 10.92B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Moderna Inc 2.4%, Natera Inc 1.8%, Halozyme Therapeutics Inc 1.8%, Twist Bioscience Corp 1.8%, Biogen Inc 1.7%
Sector mix: Healthcare 99.4%, Financial services 0.6%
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 9.5% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 75.0% | hold 25.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.4% above the current prices
Holdings read: MRNA, NTRA, HALO, TWST, BIIB
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - NTRA: 2026-11-09 Baird: main, Outperform -> Outperform
  - HALO: 2026-11-11 Morgan Stanley: down, Overweight -> Equal-Weight
  - TWST: 2026-10-13 TD Cowen: main, Buy -> Buy
  - BIIB: 2026-11-09 Piper Sandler: reit, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -8.5% (-1.02B) over 7d | 1 month: +3.8% (404.26M) over 32d
Shares outstanding: 68.11M | fund size: 11.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Yield curve up 0.87 points, no rate surprise
- Price above 20‑day SMA (+0.3%) but below 200‑day SMA (-1.3%), low volume, no decisive break
- Analyst coverage thin (18.9% of fund), 100% buy rating, +7.4% price target
- Monthly net inflow +12.4% shares, weekly outflow -2.9%
- Housing supply news suggests price declines, but not a macro shock

<details><summary><b>News</b> — score +0.00</summary>

- [U.S. Housing: Supply Is Moving Ever Higher](https://seekingalpha.com/article/4973686-us-housing-supply-is-moving-ever-higher)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  Housing affordability should improve as home prices decline across many regions, rather than through sharply lower mortgage rates or significantly faster...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 102.40 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 102.05 (+0.3%), 50d 99.11 (+3.3%), 200d 103.78 (-1.3%); 50d below 200d
Momentum: RSI(14) 53.0 | MACD 0.677 vs signal 0.607 (histogram 0.070)
Returns: 1d +0.3% | 5d +1.1% | 1m -2.1% | 3m +1.2%
52-week range: 92.84 - 121.36 (now 33.5% of the way up)
Volatility: ATR(14) 2.68 (2.6% of price) | annualised 20d 37.6%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 18.48 | P/B 2.18 | P/S 1.27 | 3y earnings growth n/a
Yield: 1.2%
Three-year record: +8.3% a year | beta to the market 1.40
Cost and size: expense ratio 0.35% | net assets 1.63B
What it is made of: Stocks 100.9%, Cash -0.9%
Largest holdings: Allegion PLC 3.9%, SharkNinja Inc 3.9%, Masco Corp 3.7%, Wayfair Inc Class A 3.7%, Cavco Industries Inc 3.7%
Sector mix: Consumer cyclical 62.4%, Industrials 32.7%, Basic materials 3.5%, Real estate 1.5%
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
Rolled up from the 5 largest holdings, 18.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.4% above the current prices
Holdings read: ALLE, SN, MAS, W, CVCO
Recent rating changes among them:
  - ALLE: 2026-11-03 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - MAS: 2026-11-05 Argus Research: main, Buy -> Buy
  - W: 2026-11-12 Argus Research: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.35</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.9% (-49.27M) over 7d | 1 month: +12.4% (179.29M) over 32d
Shares outstanding: 15.88M | fund size: 1.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals lack decisive break, flat fund flows, limited analyst coverage despite bullish ratings.

**Main reasons it gave:**
- Macro: modest rise in Treasury yields (+0.05 to 3‑month, +0.18 to 10‑year) with no policy surprise
- Technical: price above 20‑, 50‑ and 200‑day SMAs but low volume (0.12x 20‑day avg) and neutral momentum (RSI 53.1, MACD near zero)
- Fund flows: flat share count (0.0% change week‑on‑week) indicating no net demand
- Analyst view: 100% buy rating on top holdings (34% weight) with +11.1% price target

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXCjb1ufJaZFFAaLPNEWkIqVKoo6ElRUEJsiZI-yEC7g9KazwPhpdHoNTLJByOSwWrYE-JQDXo1vhOspqv0jIsOjw8xbnYGszduGh6ypvA-eSkike6Xk9LeU_rwn-8VQ&gsessionid=7e_5C-XfNxVTDqK9yTPZJpIaDZKIjvE2-_csNVENTjNPZCPzFcx85w)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  State Street Materials Select Sector SPDR ETF (XLB) · 3.61% · -1.97% · 1.53% · 14.00% · 15.95% · 23.40% · 397.56%. Key Events. Baseline. Advanced Chart.
- [ValuEngine Market Strategy Note: Rotation To Value Continues - Which Values Remain?](https://seekingalpha.com/article/4973881-valuengine-market-strategy-note-rotation-to-value-continues-which-values-remain?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Although on low volume, Friday provided a rally following three major daily moves both up and down. The day after Thanksgiving saw a major gain for most...
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXyL-uHS1qzd_cOhHnGIr9pAEq3aekzT0vFeJSa5sgk2ruhc8fqbfOe14v774y8TAvWuLZWhUV2to8B2_pcmvg3Y1bgNI-BQnhc6SZ1SuJbqdqA_1FLD3komfISja-rg&gsessionid=7e_5C-XfNxVTDqK9yTPZJpIaDZKIjvE2-_csNVENTjNPZCPzFcx85w)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...
- [Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXlSimq0lNjm9ibgV3GlIMOqtnJ8DvimqYKgNnOeTp0vW6P05Q0Z7UfvQNK875qCdnRY1HpzwQbXr7KK6qKcUdP_czraab_sRr_hC5T2mkq_L0b-z-wDIs4yDKxP9y6g&gsessionid=7e_5C-XfNxVTDqK9yTPZJpIaDZKIjvE2-_csNVENTjNPZCPzFcx85w)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock trading and...
- [U.S. Housing: Supply Is Moving Ever Higher](https://www.google.com/goto?url=CAESjAEBxCJF17oik_PxD3VTghULplDUKV1_02R9ThVP3SEFn7vrPP6hyLhSZiYLXrugSbZb8cuasXb0ee6AnT3FkwWa0bWW9PZMpBq7aKMSXDZpW45L9XXRgg5xUn7GL-zsfGvFW0sqjS0najAY3QrE10fpngkeZvy24RYKT8qssaUS9Mpqr71Er5K_kWJ1Fg&gsessionid=7e_5C-XfNxVTDqK9yTPZJpIaDZKIjvE2-_csNVENTjNPZCPzFcx85w)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  Housing affordability should improve as home prices decline across many regions, rather than through sharply lower mortgage rates or significantly faster...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.78 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 51.54 (+0.5%), 50d 50.91 (+1.7%), 200d 51.18 (+1.2%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD -0.021 vs signal -0.091 (histogram 0.070)
Returns: 1d +0.2% | 5d +3.2% | 1m -3.5% | 3m -2.2%
52-week range: 43.39 - 53.90 (now 79.9% of the way up)
Volatility: ATR(14) 0.98 (1.9% of price) | annualised 20d 26.4%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Natural Resources
What it holds: P/E 21.94 | P/B 2.74 | P/S 1.71 | 3y earnings growth n/a
Yield: 1.6%
Three-year record: +10.0% a year | beta to the market 0.76
Cost and size: expense ratio 0.08% | net assets 8.45B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Linde PLC 12.8%, Newmont Corp 6.1%, Vulcan Materials Co 5.1%, Ecolab Inc 5.1%, Air Products and Chemicals Inc 4.9%
Sector mix: Basic materials 82.3%, Consumer cyclical 17.7%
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
Rolled up from the 5 largest holdings, 34.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 71.92M | fund size: 3.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: flat fund flows, bearish EIA price outlook, mixed inventory data, bullish analyst consensus but modest price target.

**Main reasons it gave:**
- Flat fund flows (share count unchanged)
- EIA price outlook forecasts ~11% decline in WTI over six months
- Energy inventories: crude oil build (+1.1M bbl) and natural gas draw (-24 Bcf)
- Analyst consensus: 100% buy with +12.1% price target

<details><summary><b>News</b> — score +0.00</summary>

- [The Case For The ERX ETF On The Correction (NYSEARCA:ERX)](https://seekingalpha.com/article/4973646-case-for-erx-etf-on-correction)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  I rate the Direxion Daily Energy Bull 2X ETF a Buy, upgrading from Hold, but only as a short-term trading tool. ERX benefits from an intact bullish...
- [Own Energy, But Make Room for Midstream/MLPs](https://etfdb.com/energy-infrastructure-content-hub/own-energy-make-room-midstream-mlps/)  
  <sub>ETF Database, 24 hours ago</sub>  
  VettaFi discusses why investors should own energy and how an energy allocation can be enhanced by including midstream/MLPs.
- [Canadian Imperial Bank of Commerce (CM): CIBC prices 14-month ARNs tied to XLE energy ETF](https://www.google.com/goto?url=CAESmwEBxCJF1_19OJJGGuQrugCYIMbXyox8jz_-heUWiu_hV79xprlCTQCYk3DKMubXgL3esztSOzv4kRRQKR4UvKguVMb7Vxgbst5e9nc2A40RnQbmgiMZhCgkP67fVPZD82qSOYSgalKbLZezqGBsB2vzxVtD3gMSOCQ0fKSGv8OLYn1A4lw1eVRe91aS4piP-A2OjSAOViYmgHH9zg&gsessionid=Qov_38gSgHRB9FvGcb4uQlNJY9ZcT-iPjvAW8C1TFxNJXKid3XRjQw)  
  <sub>Quantisnow, 20 hours ago</sub>  
  Canadian Imperial Bank of Commerce is offering Accelerated Return Notes linked to the State Street Energy Select Sector SPDR ETF (XLE), with a term of about...
- [Oil Prices Jump And Energy Stocks Follow Suit](https://www.google.com/goto?url=CAEShgEBxCJF1wF3N0e5lVqVE_xG92G1uJIlJ7-cMnPsaNJ1D7YnGrqS5k9DWU6OlU6SDnLYY8YEHaxTYs6evFh1ZmVKNk42oiuZpg3gFaj8OTXmzpNvSvDqmhvMn9BShkvqowtvy_kUYWlMn_oDwWcCAnUe_x0PNzMrLxMt_JauzkNs7bWJlRfHlA&gsessionid=Qov_38gSgHRB9FvGcb4uQlNJY9ZcT-iPjvAW8C1TFxNJXKid3XRjQw)  
  <sub>Finimize, 19 hours ago</sub>  
  WTI climbed to $85.15 a barrel and Brent to $93.65, while Reuters flagged a delay at Exxon and QatarEnergy's Golden Pass LNG project.
- [The 10-Year Treasury Is Back Above 5%. Stocks Rallied Anyway](https://www.google.com/goto?url=CAESswEBxCJF1-QRPrB-_BViQL_8KiCwiswYSNgJF_q3n9IokU3nfFqY7Zr3Syd24Bz59moIPhL4DwP1Vt-yyQB2XFbj0866zIZtk7aqFrBxKFYdcxbf5INYZP11BmjsUCvTPNhyBj9UbvmY5RTlGYnHyq_DS_M6D4Kk5IRr03M5E5Se3AqFqXkCY6wwUOPMj77FQkmKHxL5FofBD7GS2wpzptK4UJc9TYSkKjMT1WwWGe9Fh4S-0A&gsessionid=Qov_38gSgHRB9FvGcb4uQlNJY9ZcT-iPjvAW8C1TFxNJXKid3XRjQw)  
  <sub>Benzinga, 18 hours ago</sub>  
  The US Treasury's 10-year yield rose above 5% Tuesday as stocks rallied, reversing the market pattern seen during November's AI selloff.
- [Looking For a Sector That's Less Volatile Than Energy and Tech? Try This One.](https://www.google.com/goto?url=CAES3AEBxCJF1-41UZwUapNu8RasN-jSnjTS35U2k10v6pc69hgGAdBgfJYFoSiAIg4gCk3Z0NFMaJesVB8D1iwGzvjlFH7uLHFhnK0Tr6p8T-xSnHDZ-7rI4YJSr4EjMNu7kBk0lDXaN4i_-51b-T4AqlxrVSAxiG6uLf1OZZQULzsfUgs3npAJ_2OqGf2Aq-7R_RQyOLjG26idPuCvIy2ucO7_1byeX4yBK0ND-UwGopcMhlVmlLDUqeouaTFUs-hX5MFTnNmXfNG_481ULhWaWY941prejlg3RVk1hA-Y&gsessionid=Qov_38gSgHRB9FvGcb4uQlNJY9ZcT-iPjvAW8C1TFxNJXKid3XRjQw)  
  <sub>The Globe and Mail, 23 hours ago</sub>  
  Technology and energy stocks have both outperformed the broader market in 2026. But both groups of stocks have been highly volatile, especially in recent...
- [ValuEngine Market Strategy Note: Rotation To Value Continues - Which Values Remain?](https://www.google.com/goto?url=CAESyAEBxCJF12WU8-wIYwdpNyPIpPQllpN4geKJyZetws8szo2FS2uiNrx8_l-UInIgntAGR9t1LlzR_jqX6WMeWs_j49I61EFlGa8kVOq8PdtSTX2jzZ-ehmo6sVuc06EuvZrjTvyNbIyCOlMoySA2RAziVtpj1xyG1CFbMSQzTjXa36P07-hIrhax-NbngafromGTEWy0SNjdQdmoVjD2SYSjV0GvIw0crg6YLrjbzrNN0YXrw5Vex8BuwD2Y0zzlLDrYhLLDs4-g8Q&gsessionid=Qov_38gSgHRB9FvGcb4uQlNJY9ZcT-iPjvAW8C1TFxNJXKid3XRjQw)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Although on low volume, Friday provided a rally following three major daily moves both up and down. The day after Thanksgiving saw a major gain for most...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.76 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 62.26 (+2.4%), 50d 64.39 (-1.0%), 200d 60.01 (+6.3%); 50d above 200d
Momentum: RSI(14) 52.7 | MACD -0.782 vs signal -1.008 (histogram 0.226)
Returns: 1d +1.1% | 5d +5.5% | 1m -5.2% | 3m -2.1%
52-week range: 43.81 - 70.02 (now 76.1% of the way up)
Volatility: ATR(14) 1.43 (2.2% of price) | annualised 20d 28.5%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.30</summary>

```text
Fund type: Equity Energy
What it holds: P/E 17.48 | P/B 2.46 | P/S 1.71 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +17.4% a year | beta to the market -0.22
Cost and size: expense ratio 0.08% | net assets 46.37B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ExxonMobil Holdings Corp 24.3%, Chevron Corp 18.3%, ConocoPhillips 7.3%, Marathon Petroleum Corp 4.6%, Phillips 66 4.5%
Sector mix: Energy 100.0%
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
  Petrol: 217.7 million barrels, +1.7 on the week (a build), 58% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 59.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 186.42M | fund size: 11.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (10‑yr +0.18% on the week) with no rate surprise
- XLF price above 20‑day, 50‑day, and 200‑day SMAs but volume only 5% of 20‑day average
- Fund flows flat week‑on‑week, share count unchanged
- Analyst coverage 70.7% buy with weighted price target +8% above current price

<details><summary><b>News</b> — score +0.00</summary>

- [Crypto stocks Coinbase, Circle among November's worst-performing financial stocks (XLF:NYSEARCA)](https://seekingalpha.com/news/4678564-crypto-stocks-coinbase-circle-among-novembers-worst-performing-financial-stocks)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Circle Internet Group fell 31.73% and Coinbase dropped 23.65% in November, leading the 10 worst-performing financial stocks as the S&P 500 fell 3.7%.
- [AI Prompts Reshuffle of MSCI & S&P's GICS Industry Classifications](https://etfdb.com/sector-investing-content-hub/ai-prompts-reshuffle-gics-industry-classifications/)  
  <sub>ETF Database, 17 hours ago</sub>  
  S&P Dow Jones Indices and MSCI announce a 2028 GICS sector reshuffle driven by AI and crypto, impacting Select Sector SPDR ETFs like XLF and XLK.
- [Webcast: The 2027 Cryptocurrency Outlook | ETF Trends](https://www.google.com/goto?url=CAESpwEBxCJF15tZvq8epOVxBVzIz8dYrtjpvE7_s0FY9cUUYUlcCghQr9B-iPW_xTASRszlSNl6W-J_8qSUDmnSmgNLbSr_wEMhu6Sc-hOCBr_j0TPHvqTLPxRvdwVu20qhCKfC_Zvj0CoRXMFaBGiOHzCWMuBtSTLHsHPKsZjJFEzTMw5i8tew948GKf1_taRVrjVaAMoEPlrEyX2TKVZBMv4RwVIjpAu2eQ&gsessionid=hmEf0urLTvT_8zPEg5-iuok-08qbC0HbA7w_04fmdxJz9IH82hOJmA)  
  <sub>Advisor Perspectives, 19 hours ago</sub>  
  Join the experts at CoinShares for an educational webcast exploring what to expect from the crypto market in 2027 and how to best capture opportunity.
- [State Street SPDR S&P Biotech ETF (XBI) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXGYufvLdPOlOnFp44MvEtKOnsenSuSuaUhRkJBIn5DRA4INgV92S6Pfnlp__HKiiRI_K81-Fdw57YvzPe7rMLpn1F04cq1IHmj5AQ1IAHxgGp9jCqVr3LsRTtqfpl&gsessionid=hmEf0urLTvT_8zPEg5-iuok-08qbC0HbA7w_04fmdxJz9IH82hOJmA)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest State Street SPDR S&P Biotech ETF (XBI) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 57.40 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 57.20 (+0.3%), 50d 55.96 (+2.6%), 200d 54.15 (+6.0%); 50d above 200d
Momentum: RSI(14) 54.5 | MACD 0.077 vs signal 0.108 (histogram -0.031)
Returns: 1d +1.0% | 5d +2.3% | 1m -0.3% | 3m -0.5%
52-week range: 47.81 - 59.20 (now 84.2% of the way up)
Volatility: ATR(14) 0.92 (1.6% of price) | annualised 20d 24.1%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.50</summary>

```text
Fund type: Financial
What it holds: P/E 15.26 | P/B 2.28 | P/S 3.26 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +18.4% a year | beta to the market 0.68
Cost and size: expense ratio 0.08% | net assets 53.58B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Berkshire Hathaway Inc Class B 12.7%, JPMorgan Chase & Co 11.2%, Visa Inc Class A 8.8%, Mastercard Inc Class A 6.5%, Bank of America Corp 4.1%
Sector mix: Financial services 98.2%, Technology 1.6%, Industrials 0.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.70</summary>

```text
Rolled up from the 5 largest holdings, 43.3% of the fund by weight
Ratings by weight: buy 70.7% | hold 29.3% | sell 0.0% (mean 1.99 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 883.44M | fund size: 50.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, mixed technicals, flat fund flows, and only thin analyst coverage despite a bullish price target.

**Main reasons it gave:**
- Flat fund flows: 0% share count change over week and month
- Technical trend: price above 20‑day and 50‑day SMA but below 200‑day SMA, volume 0.06× 20‑day average
- Macro backdrop: yields up modestly, VIX down but still elevated, inflation and unemployment in line with expectations
- Analyst view: 100% buy rating on 24% of fund, weighted price target +22.1% above current

<details><summary><b>News</b> — score +0.00</summary>

- [Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXJ9dXAkdLLrxiZESG8tJROOrrFPZPiDL4roPCxdLezigaX80XxJQ_qF5Ann6IvzYDf__uZar7R6juTf3L58hZd7E4mgkUUo852dCd3KcCf-_ocHTQiczel_bhnFUBkw&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Industrial Select Sector SPDR ETF (XLI) · 4.65% · 1.57% · -1.38% · 9.61% · 12.27% · 71.10% · 632.75%. Key events. Baseline. Advanced chart. Loading chart...
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://au.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  State Street Industrial Select Sector SPDR ETF (XLI) · 4.65% · 1.57% · -1.38% · 9.61% · 12.27% · 71.10% · 632.75%. Key events. Baseline. Advanced chart.
- [ValuEngine Market Strategy Note: Rotation To Value Continues - Which Values Remain?](https://www.google.com/goto?url=CAES3wEBxCJF18yzNDwWaGuTQlLF-FJxsrzPpcImZKMMVi-NahCzRgrgrxUOfW8NERqVkRV6MN42uXfHUUjtffm24ykBXpwzOn2ABILPR-0VJEpErLuoI66ZsOC0Vw9KzTHVVPOBl6lwI5Q5fi0kdXLFEjVp8-wHD0kGZ2VRD3p3H7JFhbf56VnvagbxC2NLjd2uQh1e2k_xVBTGimRJvTrAYQ1mvwtE7zsMqBsDf4U4qjbKTMKen0NYY3WTF71pOeJw6EsC1EqcaJ_R0mSos9jH5GMTIzzA2tBEBSni5lCf0pme&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Although on low volume, Friday provided a rally following three major daily moves both up and down. The day after Thanksgiving saw a major gain for most...
- [Sector Rotation Leads the Market as XLI and ETN Shine, Marvell Earnings Miss](https://www.google.com/goto?url=CAESswEBxCJF11tFGK8Iq5tLI-k3sYaij0MkOdPKvz7gxqOwtYv0KmxMpN8aHLTkH8Zli-siiosr2oL7xsVufHBK_rPOc6UyhGt5HSwTba1dfePa711HUPOPwcIsBp5jTwH_9oMhOz407nWu_iDP0WBnNL_3qYsonix8U671m0oDtQBS_CR5OUUWe9NXEx2K3pbRIvA8eB1NVbW57dLz0XuhnaHBTPQOiT7UMissxFqBRj67Dp7vwQ&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Barchart.com, 15 hours ago</sub>  
  Great first day of the month. $XLI top sector and $ETN a big winner there. $XLK just behind with $MU $AMD $INTC $AVGO doing heavy lifting $QQQ.
- [Tech Companies Pay Dividends Too. This ETF Collects Them and Rose 14.62% Over the Past Year](https://www.google.com/goto?url=CAESxgEBxCJF1wt8uoiPkqo05x_Ba1rVY65Dg2LiCJOinbkyjzuCXf1QKUxwi6XS_rdQFhb8iZ1Ivq4Lw6K3gUDvMsol8QfQTuY6CH5CbPJUYD_8FJEBW9iG_y6nt6IR04Tnd_pYh3PLCDI6G0g_zj4uNs00eSbRDSR1NV2sakII4sKSdNXgTT9BRwW13wJ1pwWz5PJh-1uncDO7EsCi9TDBuSvbnsqy1R65s6sg55QI0mKvoGY05SxecnE9ueCzkknbG5MNjlauMfI&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Tech stocks that pay you to own them sound like a compromise. One fund screens for them, yet its quarterly checks swing wildly and its holdings keep...
- [ISM manufacturing PMI slips to 55.4% in November as prices index drops 5 points](https://www.google.com/goto?url=CAEShAEBxCJF17ZP2rIwc_UuXY6oOHxPv4-GKW0l1umZceOsVjOew8bizABTn9A9mV6-Hw1YV_0ysPh3l7BwKcgXu5PmduAM9y57NzzGnFjJb95ggJurSL8jtkLuB0S7CSPvfEF1Q0Xolb1qhinS_Jio0xrlABpzH60ngsmaAGEwiVuzUG6p_NU&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Mugglehead Investment Magazine, 21 hours ago</sub>  
  The ISM's November manufacturing PMI slipped to 55.4% while its prices index fell five points to 70.2%, below a 72.0 forecast reported by Reuters.
- [Westinghouse Air Brake Technologies Stock Outlook: Is Wall Street Bullish or Bearish?](https://www.google.com/goto?url=CAESuwEBxCJF13J4me8lX7UNHgfUhjv5zff8aWU5vypfWVOMUKoC2kBKNXTH6wawrOCrUmrzuGQwPRRvi_oLKRlCx8qTH6xFva4IwzuJ1Jza8OUn754On4Y_kxdzz1meKuit3YZCOtAAhBbgPnrLs3PlcokD9H9ZdqzhQJdtnIJpe6dcBr86AGEGze8G7e4acc0JYxBAwB0NU_b_w9N3rfcl2liZQEC4gbG04LcmeD-TuA1SFaE3RlZsLeX6ZoHe&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Barchart.com, 19 hours ago</sub>  
  Westinghouse Air Brake Technologies stock has significantly outperformed the broader market over the past year, while analysts remain fairly bullish.
- [Tech dividend ETF TDIV returned about 15% over the past year, near XLK and ahead of the S&P 500 fund IVV.](https://www.google.com/goto?url=CAEShgEBxCJF1yHgR1R_OkztJcKe0gpnY1Tm9SZz65P1TN5mYVfWOnt0775cdmDLZaDywo8NtwPPtBeP0bzQ539vtnWXCZD-1PsDUauo6CuzrERBUewieDs4fHhgVTX9CQryCGRPHC6bwzB7mWDlHB9QzdpDSPOrUQpmSFcxNlouPazFiS5O6rop7Q&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Pluang, 22 hours ago</sub>  
  The First Trust NASDAQ Technology Dividend Index Fund (TDIV) returned about 15% over the past year with distributions reinvested, roughly matching the broad...
- [Webcast: The 2027 Cryptocurrency Outlook | ETF Trends](https://www.google.com/goto?url=CAESqAEBxCJF16e4N-OCRZ3zpixfNJFxuEganhdLS_La-8XcOvJOoOasknQ2hqzKmWxPdZhCuH5eVjcJBugDHe8w0mcu1Ev_JdCgP2EoSxPpW5a9iHS-sNYcWtBqRzuxnftVZM9j-tjyx9Ah1JrhRupnVJNTwI3_jqpI_llQlH2axJG-WXF5tgd7EANdj15sURKsLv_rKam_Elio6W6RcuLEH9uz7L_wxklIcyE&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Advisor Perspectives, 19 hours ago</sub>  
  Join the experts at CoinShares for an educational webcast exploring what to expect from the crypto market in 2027 and how to best capture opportunity.
- [Growth Leads Sectors In Tuesday Trading As Defensives Trail](https://www.google.com/goto?url=CAESsAEBxCJF1zaAvsgd5af3qnV2JIcz4U-AgJbkC2adPXYDEuG8Dyj6WhvHzPWnCVTiLKGT5MSwLa2D9eezbJmrlwK9h0EO0htlnRltmitYUM-IrVP_IiIWy37W9UA9JPbr2zrCsivaDodJwc6hLGTRhu_K1kyXIh7OzBSeAS_8CnL8LVliM8HizRBsZkkdZ4gV5tFgUsJ-m2zSk3wn1J1MvDeF4xzmuqUcXdWkdb0Roo9z6Q&gsessionid=Arspt3GmIWc3_GInXsKfu6hOdi2zZKGWqglC0aXYdXe4jpmbvWPspQ)  
  <sub>Benzinga, 23 hours ago</sub>  
  Seven sectors are higher and four are lower in Tuesday's regular session, with growth sectors holding two of the top three positions.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 171.55 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 165.77 (+3.5%), 50d 167.42 (+2.5%), 200d 173.04 (-0.9%); 50d below 200d
Momentum: RSI(14) 59.0 | MACD -0.169 vs signal -1.047 (histogram 0.878)
Returns: 1d +0.9% | 5d +6.2% | 1m +1.1% | 3m -0.7%
52-week range: 152.76 - 186.51 (now 55.7% of the way up)
Volatility: ATR(14) 3.46 (2.0% of price) | annualised 20d 31.9%
Volume: 0.06x the 20-day average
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
Three-year record: +17.6% a year | beta to the market 1.00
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
Weighted price target: +22.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 136.63M | fund size: 23.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, mixed technicals, modest bullish flows and analyst view but not enough to outweigh macro/technical uncertainty.

**Main reasons it gave:**
- No macro surprise: inflation 3.7% in line with expectations
- Technical mix: price below 20‑day SMA, MACD above signal but volume 0.06× 20‑day avg
- Fund flows: +9% share count increase over past month
- Analyst view: 100% buy rating on 51.5% of fund, weighted price target +33% above current

<details><summary><b>News</b> — score +0.00</summary>

- [AI Prompts Reshuffle of MSCI & S&P's GICS Industry Classifications](https://www.google.com/goto?url=CAESngEBxCJF1wBVrW0banT-ahyOyTM_CrY0htqSY8O9WxSppLdoNAIqn-1eXJ4DuCp8IHnLOBIiTI-ICjMgQOb3BWhoTFBVj_o2yqWfIFn8rvbJqebCzF9REn3xCXDlPCthpKWspFMPnD9DxutHBG9KrHCbsG0M3ARUCRiw-T5ZNFUCBqhAaWaX1JdDzNJW03JzgEug9amc_wesVU0mEaI5vw&gsessionid=S-gjgJSrz96sT1pUvOq8UjHGc8GsrKp14Q2nJLrtuQCMFu4IT8xSBQ)  
  <sub>ETF Database, 17 hours ago</sub>  
  S&P Dow Jones Indices and MSCI announce a 2028 GICS sector reshuffle driven by AI and crypto, impacting Select Sector SPDR ETFs like XLF and XLK.
- [Tech Companies Pay Dividends Too. This ETF Collects Them and Rose 14.62% Over the Past Year](https://247wallst.com/investing/etf/2026/12/01/tech-companies-pay-dividends-too-this-etf-collects-them-and-rose-14-62-over-the-past-year/)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Tech stocks that pay you to own them sound like a compromise. One fund screens for them, yet its quarterly checks swing wildly and its holdings keep...
- [Growth Leads Sectors In Tuesday Trading As Defensives Trail](https://www.google.com/goto?url=CAESsAEBxCJF18Q610kvGpRsCtLOuepLl00dPWoalvvho1Iqc7ipEroEtwlijcRqCemxJ6LdsIofFmjiQo16xmH1q8CdW32YlrFkJXrrijirtzWHIANKDolbbs_O-0iGYJBPv5-_g5BlKbljYUj8-0F1BbZb49Kef5QAtzXwGp4KFrxm-F5xVrCAnnUd-cX5vQMoxtOJ1iyQKVpXGSaOgOiwpLnVu4Cj3cjb-ARLDG74qpExSA&gsessionid=S-gjgJSrz96sT1pUvOq8UjHGc8GsrKp14Q2nJLrtuQCMFu4IT8xSBQ)  
  <sub>Benzinga, 23 hours ago</sub>  
  Seven sectors are higher and four are lower in Tuesday's regular session, with growth sectors holding two of the top three positions.
- [Tech dividend ETF TDIV returned about 15% over the past year, near XLK and ahead of the S&P 500 fund IVV.](https://www.google.com/goto?url=CAEShgEBxCJF16O3WCIELNiza86o_SHXLzh4yjKmdVH3RyQQM39TtWMliFwGAFXCRRn98q1B4xoYP1K7f-KMsB27UeU5WA2YWvrizEUtFNBAA0KM6aBV9bYe3NZ8IhTvMFJEFBYdsJzd1z9SPIsIBIwvwvfHWw370q6mnFG0mlK3Se1zeKRNNNt7Cw&gsessionid=S-gjgJSrz96sT1pUvOq8UjHGc8GsrKp14Q2nJLrtuQCMFu4IT8xSBQ)  
  <sub>Pluang, 22 hours ago</sub>  
  The First Trust NASDAQ Technology Dividend Index Fund (TDIV) returned about 15% over the past year with distributions reinvested, roughly matching the broad...
- [Why Is Dell Stock Surging Tuesday?](https://www.google.com/goto?url=CAESmgEBxCJF17mDPamE_-1j57Sq7pgMheSf_ZSibjSI-6-FgG8TBMKoIy-9CODaBXJ7R9KrSEABQ91Rax1Z5K5oz_4b-kgNSWzhAqlCRoWGqmW1edLE8nw0S-Q6XymBDKda5VIbJ2X1aPIT598jBbxCLgD5hIUKawjktB1Pz_McvNja8inhyOXDDNf5dNIGaA8aDRD7TM4Gu38Fn8kH&gsessionid=S-gjgJSrz96sT1pUvOq8UjHGc8GsrKp14Q2nJLrtuQCMFu4IT8xSBQ)  
  <sub>Benzinga, 21 hours ago</sub>  
  DELL stock rallied 6.83% Tuesday alongside AI and chip stocks as investors digested Q3 revenue growth and key technical levels.
- [US Stocks Rise as Nvidia Gains Ahead of Jensen Huang’s Congressional Testimony](https://www.google.com/goto?url=CAESpAEBxCJF1xgghUCAp3fDAQWcoiaHnf4icNofX-L_NIt6ZJL3upnTCvhd_UFTzWh42ohAiAkJlb0_YqsDVB64_E1k8FqN2G4NBnvFoJgEI-p6-dYIyBeE_1Oyyd3IaOuNmR3IUlbFokaTu_xj_R0A9B8UNaBUXXu0KGjDVAFVu9zINc2ps_7satxHVXBeFlf238G49UmCFPwXfdK_WumCF_OOn_tCXw&gsessionid=S-gjgJSrz96sT1pUvOq8UjHGc8GsrKp14Q2nJLrtuQCMFu4IT8xSBQ)  
  <sub>SSBCrack, 18 hours ago</sub>  
  U.S. stocks advanced on Tuesday as technology shares rebounded and investors watched Nvidia chief executive Jensen Huang face questions from lawmakers over.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 163.84 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 164.50 (-0.4%), 50d 180.53 (-9.2%), 200d 171.99 (-4.7%); 50d above 200d
Momentum: RSI(14) 45.4 | MACD -5.346 vs signal -6.326 (histogram 0.980)
Returns: 1d -1.0% | 5d +4.3% | 1m -6.0% | 3m -10.8%
52-week range: 127.50 - 202.00 (now 48.8% of the way up)
Volatility: ATR(14) 6.17 (3.8% of price) | annualised 20d 59.7%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Technology
What it holds: P/E 31.66 | P/B 11.55 | P/S 8.87 | 3y earnings growth n/a
Yield: 0.5%
Three-year record: +21.2% a year | beta to the market 1.56
Cost and size: expense ratio 0.08% | net assets 118.67B
What it is made of: Stocks 100.0%, Cash 0.1%
Largest holdings: Apple Inc 15.3%, NVIDIA Corp 15.1%, Microsoft Corp 11.8%, Broadcom Inc 4.7%, Advanced Micro Devices Inc 4.5%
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 51.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +33.1% above the current prices
Holdings read: AAPL, NVDA, MSFT, AVGO, AMD
Recent rating changes among them:
  - AAPL: 2026-11-11 China Renaissance: up, Hold -> Buy
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - MSFT: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.35</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.2% (242.10M) over 7d | 1 month: +9.0% (9.94B) over 34d
Shares outstanding: 732.41M | fund size: 120.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, mixed technicals, modest bullish analyst view and fund inflows.

**Main reasons it gave:**
- Analyst view: 100% buy rating on top holdings with +9.4% price target
- Fund flows: net inflow of +10.6% share count over past month
- Technicals: price above 200‑day SMA but MACD histogram negative and volume 0.08× 20‑day average
- Macro: yields rose modestly across curve, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Caris Life Sciences leads 10 biggest healthcare stock losers in November 2026 (XLV:NYSEARCA)](https://seekingalpha.com/news/4678205-caris-life-sciences-leads-10-biggest-healthcare-stock-losers-in-november-2026)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  As November ended, the U.S. stock market faced renewed pressure, with the S&P 500 declining 3.7% over the past month amid shifting macroeconomic conditions,...
- [Healthcare stocks are up 19% in 2026 with lower volatility than the broader market, the article says.](https://pluang.com/en/news-feed/sektor-kesehatan-dinilai-lebih-stabil-dari-energi-dan-teknologi)  
  <sub>Pluang, 23 hours ago</sub>  
  Matthew Benjamin recommends healthcare stocks as a sector that has performed well in 2026 with lower volatility. The State Street Health Care ETF (XLV) was...
- [SCHD ETF is hovering near its record high as inflows surge: how high can it get?](https://www.google.com/goto?url=CAESswEBxCJF1_xFvXJsJNRtMpk3uG88mf0mth5yc5hF7vPpCYZpJAV5Ea5TgiFc1McHCH6rWEL_b56BWhYohJ_ktC4K22dZtfucIXfjATfriccIcV_lAcb_gal20E5_D3oJnNAZtXxkBptWEtcoTI1nq7OXm2i-o8vm7iYY3Xt_ve4se42800WzFxAq55qmpDXGy1UpRfnz_cUYv95UydhdMtDEWS-vS2Bxgi6JKiz-rph7Y10V_g&gsessionid=48imGQYeFJ4bVxusalFCdBZZFCb6armTKUm0wnZB0pUdBOuepbCiCg)  
  <sub>Invezz, 23 hours ago</sub>  
  The Schwab US Dividend ETF (SCHD) is having a good year, with its inflows surging and its price surging to a record high.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 184.47 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 184.59 (-0.1%), 50d 178.53 (+3.3%), 200d 161.79 (+14.0%); 50d above 200d
Momentum: RSI(14) 54.3 | MACD 0.768 vs signal 1.298 (histogram -0.529)
Returns: 1d +2.0% | 5d -0.1% | 1m -0.1% | 3m +6.7%
52-week range: 142.84 - 189.66 (now 88.9% of the way up)
Volatility: ATR(14) 3.51 (1.9% of price) | annualised 20d 25.3%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Health
What it holds: P/E 30.14 | P/B 4.82 | P/S 1.66 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +13.6% a year | beta to the market 0.41
Cost and size: expense ratio 0.08% | net assets 49.10B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Eli Lilly and Co 16.9%, Johnson & Johnson 9.8%, AbbVie Inc 7.8%, Merck & Co Inc 5.5%, UnitedHealth Group Inc 5.4%
Sector mix: Healthcare 100.0%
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
Rolled up from the 5 largest holdings, 45.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.4% above the current prices
Holdings read: LLY, JNJ, ABBV, MRK, UNH
Recent rating changes among them:
  - LLY: 2026-11-09 Jefferies: main, Buy -> Buy
  - JNJ: 2026-10-16 Wells Fargo: main, Overweight -> Overweight
  - ABBV: 2026-11-02 UBS: main, Neutral -> Neutral
  - MRK: 2026-11-02 Freedom Broker: main, Hold -> Hold
  - UNH: 2026-10-27 Wells Fargo: main, Overweight -> Overweight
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
Share count change: 1 week: -2.2% (-1.10B) over 7d | 1 month: +10.6% (4.72B) over 34d
Shares outstanding: 267.79M | fund size: 49.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals lack decisive break, mixed fund flows, bullish analyst view limited to ~54% of assets, fundamentals solid but valuations high.

**Main reasons it gave:**
- Yield curve remains upward sloping (+0.87 points)
- VIX down 8.8% to 19.47, still elevated
- Fund flows: week outflow -2.8% vs month inflow +1.0%
- Technicals: price above 20d, 50d, 200d SMAs but volume 0.07x 20‑day average
- Analyst view: 100% buy rating for 54.1% of fund, price target +12.3% above current

<details><summary><b>News</b> — score +0.00</summary>

- [ValuEngine Market Strategy Note: Rotation To Value Continues - Which Values Remain?](https://seekingalpha.com/article/4973881-valuengine-market-strategy-note-rotation-to-value-continues-which-values-remain?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Although on low volume, Friday provided a rally following three major daily moves both up and down. The day after Thanksgiving saw a major gain for most...
- [XLY Jan 2029 117.000 put (XLY290119P00117000) interactive stock chart](https://uk.finance.yahoo.com/quote/XLY290119P00117000/chart/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Interactive chart for XLY Jan 2029 117.000 put (XLY290119P00117000) – analyse all of the data with a huge range of indicators.
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXMUHHw5zCe-nl0HKUD0sEv1A8XjMjUjWuqh-CtgdpZJLZzOTq4t8Q943AT7sscgONL5bKRD6Nx8hl0mSGTNBbxInVQxt4vwphAvg9PigV8IQXr-SOTYfazSIebeKv6A&gsessionid=kmMupZn3NXyEAUBFtYLDxZLTb4TdQvF-BQwqKG9dbNz1xujaa7JSlw)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 121.58 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 118.96 (+2.2%), 50d 115.25 (+5.5%), 200d 115.42 (+5.3%); 50d below 200d
Momentum: RSI(14) 59.7 | MACD 1.156 vs signal 0.938 (histogram 0.218)
Returns: 1d +0.1% | 5d +3.3% | 1m +2.9% | 3m +5.9%
52-week range: 105.66 - 124.52 (now 84.4% of the way up)
Volatility: ATR(14) 2.54 (2.1% of price) | annualised 20d 33.7%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 24.15 | P/B 5.62 | P/S 2.30 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +13.5% a year | beta to the market 1.10
Cost and size: expense ratio 0.08% | net assets 22.40B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Amazon.com Inc 21.3%, Tesla Inc 18.8%, The Home Depot Inc 5.5%, McDonald's Corp 4.5%, TJX Companies Inc 4.1%
Sector mix: Consumer cyclical 98.8%, Technology 1.2%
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
Rolled up from the 5 largest holdings, 54.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.3% above the current prices
Holdings read: AMZN, TSLA, HD, MCD, TJX
Recent rating changes among them:
  - AMZN: 2026-11-03 Freedom Broker: main, Buy -> Buy
  - TSLA: 2026-11-05 GLJ Research: reit, Sell -> Sell
  - HD: 2026-11-10 Bernstein: main, Market Perform -> Market Perform
  - MCD: 2026-11-06 Argus Research: main, Buy -> Buy
  - TJX: 2026-11-10 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.8% (-655.24M) over 7d | 1 month: +1.0% (226.64M) over 34d
Shares outstanding: 186.15M | fund size: 22.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ARGT Apr 2027 80.000 call (ARGT270416C00080000) interactive stock chart](https://uk.finance.yahoo.com/quote/ARGT270416C00080000/chart/)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for ARGT Apr 2027 80.000 call (ARGT270416C00080000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.07 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 71.04 (+0.0%), 50d 80.04 (-11.2%), 200d 89.37 (-20.5%); 50d below 200d
Momentum: RSI(14) 42.5 | MACD -3.204 vs signal -3.976 (histogram 0.772)
Returns: 1d +0.5% | 5d +7.2% | 1m -9.1% | 3m -27.4%
52-week range: 64.56 - 102.94 (now 17.0% of the way up)
Volatility: ATR(14) 2.24 (3.2% of price) | annualised 20d 41.6%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.90 | P/B 1.59 | P/S 1.22 | 3y earnings growth n/a
Yield: 1.3%
Three-year record: +13.5% a year | beta to the market 0.44
Cost and size: expense ratio 0.59% | net assets 620.12M
What it is made of: Stocks 100.0%, Cash 0.1%
Largest holdings: MercadoLibre Inc 22.2%, YPF SA ADR 10.6%, Vista Energy SAB de CV ADR 8.2%, Grupo Financiero Galicia SA ADR 5.4%, Pampa Energia SA ADR 4.8%
Sector mix: Consumer cyclical 28.3%, Energy 22.6%, Financial services 13.7%, Basic materials 10.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 51.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.51 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +64.4% above the current prices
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
Share count change: 1 week: -5.2% (-33.74M) over 7d | 1 month: -0.9% (-5.54M) over 32d
Shares outstanding: 8.72M | fund size: 619.86M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.62 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 58.58 (+0.1%), 50d 59.34 (-1.2%), 200d 58.67 (-0.1%); 50d above 200d
Momentum: RSI(14) 50.1 | MACD -0.708 vs signal -0.775 (histogram 0.067)
Returns: 1d +1.3% | 5d +3.9% | 1m -3.6% | 3m -4.3%
52-week range: 52.14 - 62.64 (now 61.8% of the way up)
Volatility: ATR(14) 0.93 (1.6% of price) | annualised 20d 25.2%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.92 | P/B 2.74 | P/S 2.65 | 3y earnings growth n/a
Yield: 1.2%
Three-year record: +20.4% a year | beta to the market 0.73
Cost and size: expense ratio 0.50% | net assets 7.58B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Royal Bank of Canada 9.1%, The Toronto-Dominion Bank 6.7%, Shopify Inc Registered Shs -A- Subord Vtg 6.2%, Bank of Montreal 3.8%, Canadian Natural Resources Ltd 3.8%
Sector mix: Financial services 40.4%, Energy 18.5%, Basic materials 13.1%, Technology 9.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 29.5% of the fund by weight
Ratings by weight: buy 87.2% | hold 12.8% | sell 0.0% (mean 2.21 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.6% above the current prices
Holdings read: RY, TD, SHOP, BMO.TO, CNQ.TO
Recent rating changes among them:
  - RY: 2025-08-29 Argus Research: main, Buy -> Buy
  - TD: 2026-06-01 RBC Capital: main, Outperform -> Outperform
  - SHOP: 2026-11-05 Argus Research: reit, Buy -> Buy
  - BMO.TO: 2026-05-28 RBC Capital: main, Sector Perform -> Sector Perform
  - CNQ.TO: 2026-03-12 Goldman Sachs: main, Buy -> Buy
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
Share count change: 1 week: -2.7% (-216.26M) over 7d | 1 month: +14.1% (951.83M) over 34d
Shares outstanding: 131.19M | fund size: 7.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Which Sectors and Companies Shape the iShares MSCI Japan ETF (NYSE Arca:EWJ)?](https://kalkine.com.au/news/mutual-funds-etfs/which-sectors-and-companies-shape-the-ishares-msci-japan-etf-nyse-arcaewj)  
  <sub>Kalkine, 5 hours ago</sub>  
  Which Sectors and Companies Shape the iShares MSCI Japan ETF (NYSE Arca:EWJ)?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.22 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 89.33 (+2.1%), 50d 93.40 (-2.3%), 200d 92.00 (-0.8%); 50d above 200d
Momentum: RSI(14) 52.3 | MACD -1.112 vs signal -1.669 (histogram 0.557)
Returns: 1d +0.4% | 5d +5.3% | 1m -1.7% | 3m -5.0%
52-week range: 79.74 - 99.32 (now 58.6% of the way up)
Volatility: ATR(14) 1.76 (1.9% of price) | annualised 20d 37.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Japan Stock
What it holds: P/E 15.14 | P/B 1.95 | P/S 1.31 | 3y earnings growth n/a
Yield: 3.8%
Three-year record: +16.2% a year | beta to the market 0.86
Cost and size: expense ratio 0.49% | net assets 23.40B
What it is made of: Stocks 99.2%, Cash 0.8%
Largest holdings: Mitsubishi UFJ Financial Group Inc 4.5%, Toyota Motor Corp 3.6%, Advantest Corp 3.1%, Recruit Holdings Co Ltd 3.1%, Sumitomo Mitsui Financial Group Inc 2.9%
Sector mix: Industrials 22.4%, Technology 20.6%, Financial services 19.1%, Consumer cyclical 12.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 17.2% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.65 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.8% above the current prices
Holdings read: 8306.T, 7203.T, 6857.T, 6098.T, 8316.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 4.7% of open interest (27,002 contracts)
Change on the week: -8.3% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -3.3% (-813.41M) over 7d | 1 month: +5.0% (1.14B) over 34d
Shares outstanding: 259.59M | fund size: 23.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.65 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 58.07 (-0.7%), 50d 58.19 (-0.9%), 200d 58.19 (-0.9%); 50d above 200d
Momentum: RSI(14) 49.1 | MACD -0.385 vs signal -0.379 (histogram -0.006)
Returns: 1d +0.7% | 5d +1.9% | 1m +0.9% | 3m -6.9%
52-week range: 51.63 - 63.23 (now 51.9% of the way up)
Volatility: ATR(14) 0.95 (1.7% of price) | annualised 20d 27.2%
Volume: 0.04x the 20-day average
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
Three-year record: +27.5% a year | beta to the market 0.91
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
Weighted price target: +8.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 37.35M | fund size: 2.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.29 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 31.36 (+3.0%), 50d 35.88 (-10.0%), 200d 36.59 (-11.8%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -1.023 vs signal -1.583 (histogram 0.559)
Returns: 1d -1.0% | 5d +10.2% | 1m +0.4% | 3m -15.2%
52-week range: 28.54 - 43.54 (now 25.0% of the way up)
Volatility: ATR(14) 1.12 (3.5% of price) | annualised 20d 48.0%
Volume: 0.09x the 20-day average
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
Three-year record: +5.2% a year | beta to the market 0.92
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.85 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 200.55M | fund size: 6.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [The Biggest US Defense Contractors and ETFs](https://investingnews.com/top-defense-contractors/)  
  <sub>Investing News Network, 17 hours ago</sub>  
  Explore the rising global defense market with insights on top US defense stocks and ETFs amid geopolitical tensions and increased military spending.
- [Trump says Turkey agrees to drop Russian systems, opening path to F-35 sales (PPA:NYSEARCA)](https://seekingalpha.com/news/4678272-trump-says-turkey-agrees-to-drop-russian-systems-opening-path-to-fminus-35-sales)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  President Donald Trump said Tuesday that Turkey agreed to relinquish its Russian S-400 defenses, potentially unlocking F-35 purchases. "Turkey, as you know,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.04 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 70.19 (+4.1%), 50d 69.71 (+4.8%), 200d 75.44 (-3.2%); 50d below 200d
Momentum: RSI(14) 60.4 | MACD 0.248 vs signal -0.130 (histogram 0.378)
Returns: 1d +1.3% | 5d +7.2% | 1m +2.1% | 3m -1.9%
52-week range: 66.17 - 84.41 (now 37.6% of the way up)
Volatility: ATR(14) 1.72 (2.3% of price) | annualised 20d 33.2%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Industrials
What it holds: P/E 30.89 | P/B 5.67 | P/S 2.83 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +22.1% a year | beta to the market 1.03
Cost and size: expense ratio 0.37% | net assets 12.22B
What it is made of: Stocks 100.0%, Cash 0.1%
Largest holdings: GE Aerospace 20.0%, RTX Corp 17.2%, Boeing Co 6.8%, Lockheed Martin Corp 5.7%, Northrop Grumman Corp 5.1%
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
Rolled up from the 5 largest holdings, 54.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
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
Direction: money coming in (1 month)
Share count change: 1 week: -3.8% (-498.61M) over 7d | 1 month: +203.3% (8.40B) over 32d
Shares outstanding: 171.67M | fund size: 12.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [News Corp, Lumen among November's biggest communication stocks losers (XLC:NYSEARCA)](https://seekingalpha.com/news/4678613-news-corp-lumen-among-novembers-biggest-communication-stocks-losers?source=generic_rss)  
  <sub>Seeking Alpha, 59 minutes ago</sub>  
  Communication services stocks fell in November, led by AST SpaceMobile's 27.87% drop; News Corporation lost 11.57% and Lumen Technologies fell 15.57%.
- [ValuEngine Market Strategy Note: Rotation To Value Continues - Which Values Remain?](https://seekingalpha.com/article/4973881-valuengine-market-strategy-note-rotation-to-value-continues-which-values-remain?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Although on low volume, Friday provided a rally following three major daily moves both up and down. The day after Thanksgiving saw a major gain for most...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 110.64 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 106.31 (+4.1%), 50d 107.79 (+2.6%), 200d 111.72 (-1.0%); 50d below 200d
Momentum: RSI(14) 60.4 | MACD 0.465 vs signal -0.397 (histogram 0.861)
Returns: 1d -0.2% | 5d +5.9% | 1m +10.4% | 3m -1.6%
52-week range: 99.90 - 120.08 (now 53.2% of the way up)
Volatility: ATR(14) 2.39 (2.2% of price) | annualised 20d 28.2%
Volume: 0.05x the 20-day average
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
Three-year record: +17.5% a year | beta to the market 0.93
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
Ratings by weight: buy 90.6% | hold 9.4% | sell 0.0% (mean 1.53 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.3% above the current prices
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
Share count change: 1 week: -5.3% (-1.21B) over 7d | 1 month: -11.9% (-2.92B) over 32d
Shares outstanding: 196.17M | fund size: 21.70B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Which Quanta Services ETF Fits After Its Record Backlog?](https://finance.yahoo.com/markets/stocks/articles/quanta-services-etf-fits-record-141053471.html)  
  <sub>Yahoo Finance, 38 minutes ago</sub>  
  You can own Quanta Services outright and let its future ride directly on your shoulders, or you can hold it through a fund where other holdings share that...
- [ValuEngine Market Strategy Note: Rotation To Value Continues - Which Values Remain?](https://seekingalpha.com/article/4973881-valuengine-market-strategy-note-rotation-to-value-continues-which-values-remain?source=feed_sector_etf_portfolio_strategy)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Although on low volume, Friday provided a rally following three major daily moves both up and down. The day after Thanksgiving saw a major gain for most...
- [Webcast: The 2027 Cryptocurrency Outlook | ETF Trends](https://www.google.com/goto?url=CAESpwEBxCJF18TIdMAuBPvvI9ejeSrnIyVIDkfizktWqeEI-N52elQqXU6IaHg7dTZGoUIDAOP3ecTIw5kUGZNTzK7Pg8aSSTmzhWqtx9s1GDCwEE-xUqSZqGXFrbw7tL7q80pepYjWvIwuIv8pRiIBhloLkPNCOSF8n9xdkJMvuyF6QGv8hqGtMsaTMuFQjkvZjdvz6sDrlP7_hUThNZeCL6cqPIWiDQR44Q&gsessionid=czwMuZqDu5yKFZhCHa5wPolMN4ja1It6g6jDPX0iZACBlEh5MkjNig)  
  <sub>Advisor Perspectives, 19 hours ago</sub>  
  Join the experts at CoinShares for an educational webcast exploring what to expect from the crypto market in 2027 and how to best capture opportunity.
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXYt9hCameOHzb32TrYl8Wj97JEpOktsCPNsZ3VYwJZPu1Y7O-QD78IeCVIgUmpTDRABfWg_6JSN3IjE4wnUqaJAJRrHQj8mdzhUcJiuDckwvESgjdci5PMvpPWyMZ&gsessionid=czwMuZqDu5yKFZhCHa5wPolMN4ja1It6g6jDPX0iZACBlEh5MkjNig)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXMX7IHRGIljltjbPs0s2vBSH3V4drRXq8KLnHTjUmQ7Nvabxm9JZVeO1fyrzijHzv3SQei_k7ttSDj89sj6ES_5T2AiNiiKfMqbr45tmZXwh2Ihb7sgJM5VVoMmai&gsessionid=czwMuZqDu5yKFZhCHa5wPolMN4ja1It6g6jDPX0iZACBlEh5MkjNig)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.31 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 43.59 (+1.6%), 50d 42.29 (+4.8%), 200d 44.30 (+0.0%); 50d below 200d
Momentum: RSI(14) 63.1 | MACD 0.325 vs signal 0.327 (histogram -0.003)
Returns: 1d +1.0% | 5d +2.1% | 1m +1.5% | 3m +3.8%
52-week range: 39.25 - 47.73 (now 59.7% of the way up)
Volatility: ATR(14) 0.57 (1.3% of price) | annualised 20d 12.7%
Volume: 0.09x the 20-day average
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
Three-year record: +14.9% a year | beta to the market 0.34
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
Ratings by weight: buy 80.0% | hold 20.0% | sell 0.0% (mean 2.04 on a 1=strong buy to 5=strong sell scale)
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 163.27M | fund size: 7.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Inflation 3.7% and unemployment 4.1% in line with expectations (no macro surprise)
- Large speculators net long 13.8% of OI, down 2.6% week over week
- Fund share count up 14.8% over past month despite 6.3% weekly decline
- Cost of holding -7.2% annual, heavy negative roll cost

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 10.99 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 10.94 (+0.5%), 50d 11.48 (-4.2%), 200d 10.40 (+5.7%); 50d above 200d
Momentum: RSI(14) 47.2 | MACD -0.126 vs signal -0.190 (histogram 0.065)
Returns: 1d -0.4% | 5d +2.9% | 1m -4.1% | 3m -5.7%
52-week range: 9.02 - 12.47 (now 57.1% of the way up)
Volatility: ATR(14) 0.23 (2.1% of price) | annualised 20d 31.5%
Volume: 0.19x the 20-day average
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
Cost of holding this fund instead of sugar itself: -7.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -5.7%, commodity -3.1%, gap -2.6% | 6 months: fund +13.5%, commodity +27.2%, gap -13.7% | 12 months: fund +15.6%, commodity +22.8%, gap -7.2%
A commodity fund holds futures, not sugar, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 13.8% of open interest (1,121,092 contracts)
Change on the week: -2.6% of open interest
Crowding: 78% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -6.3% (-3.83M) over 7d | 1 month: +14.8% (7.38M) over 32d
Shares outstanding: 5.22M | fund size: 57.33M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Positioning: net short 4% of open interest, down 2.2% week-over-week
- Fund flows: share count down 16.8% over past month
- Cost of holding: -9.6% annualized, heavy roll cost
- Technicals: price above 20‑day SMA but below 50‑day and 200‑day SMA

<details><summary><b>News</b> — score +0.00</summary>

- [Teucrium 2x Daily Corn ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1032be0eb5478aa8cca02fb76e06af&url=https%3a%2f%2fmoney.usnews.com%2ffunds%2fetfs%2ftrading-leveraged-commodities%2fteucrium-2x-daily-corn-etf%2fcxrn&c=16489136203214029350&mkt=en-us)  
  <sub>U.S. News & World Report, 31h ago</sub>  
  The investment seeks daily investment results, before fees and expenses, that correspond to two times (2x) the daily price performance of corn. The fund is ETF that seeks to achieve its investment ...
- [TEUCRIUM 2X DAILY CORN ETF INTR (^CXRN-IV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1032be0eb5478aa8cca02fb76e06af&url=https%3a%2f%2fuk.finance.yahoo.com%2fquote%2f%255ECXRN-IV%2f&c=8113040994277469961&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Watch Yahoo Finance's streaming coverage for real-time market news, analysis, and expert commentary throughout the day to help you make smarter money decisions.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 17.62 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 17.21 (+2.4%), 50d 17.94 (-1.8%), 200d 18.16 (-3.0%); 50d below 200d
Momentum: RSI(14) 54.6 | MACD -0.131 vs signal -0.241 (histogram 0.110)
Returns: 1d +1.2% | 5d +3.6% | 1m +1.5% | 3m -12.9%
52-week range: 16.47 - 20.29 (now 30.1% of the way up)
Volatility: ATR(14) 0.25 (1.4% of price) | annualised 20d 17.1%
Volume: 0.28x the 20-day average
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
Cost of holding this fund instead of corn itself: -9.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -12.9%, commodity -9.9%, gap -3.0% | 6 months: fund +0.9%, commodity +8.3%, gap -7.5% | 12 months: fund -1.6%, commodity +8.0%, gap -9.6%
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
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 4.0% of open interest (1,843,184 contracts)
Change on the week: -2.2% of open interest
Crowding: 17% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.6% (-1.82M) over 7d | 1 month: -16.8% (-22.04M) over 32d
Shares outstanding: 6.20M | fund size: 109.32M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fund flows up 12.2% over month (money in)
- Positioning net long 8% of OI, down 1.1% week over week
- Cost of holding -4.2% per year (drag for longs)
- Technical indicators below SMAs and RSI 36.3 (bearish momentum)

<details><summary><b>News</b> — score +0.00</summary>

- [United States Copper Index (CPER) Seasonal returns chart](https://uk.finance.yahoo.com/quote/CPER/seasonality/)  
  <sub>Yahoo Finance UK, 20 hours ago</sub>  
  United States Copper Index (CPER) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Copper and Quality ETFs Slump as Transport Fund Stalls, U.S. Risks Rise](https://www.mk.co.kr/en/world/12223700)  
  <sub>매일경제, 14 hours ago</sub>  
  Although the U.S. economy posted its fastest growth in three years, some in financial markets are warning of a slowdown. ETFs investing in copper and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 33.67 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 35.30 (-4.6%), 50d 37.96 (-11.3%), 200d 37.83 (-11.0%); 50d above 200d
Momentum: RSI(14) 36.3 | MACD -1.556 vs signal -1.477 (histogram -0.080)
Returns: 1d +1.6% | 5d +3.6% | 1m -14.5% | 3m -14.8%
52-week range: 32.14 - 41.43 (now 16.5% of the way up)
Volatility: ATR(14) 0.84 (2.5% of price) | annualised 20d 33.2%
Volume: 0.04x the 20-day average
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
Cost of holding this fund instead of copper itself: -4.2% a year -- a steady drag
Measured: 3 months: fund -14.8%, commodity -12.9%, gap -1.9% | 6 months: fund -14.6%, commodity -12.7%, gap -1.9% | 12 months: fund +4.3%, commodity +8.5%, gap -4.2%
A commodity fund holds futures, not copper, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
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
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 8.0% of open interest (293,181 contracts)
Change on the week: -1.1% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +3.1% (20.16M) over 7d | 1 month: +12.2% (73.90M) over 32d
Shares outstanding: 20.15M | fund size: 678.51M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (+0.05 to +0.21) supporting a bearish backdrop for gold.
- GLD price remains well below its 20‑day, 50‑day and 200‑day moving averages, indicating a bearish trend.
- Large speculators net long 27% of open interest, up 1.9% week, showing only modest bullish positioning.
- Cost of holding the fund is near zero (-0.1% per year), providing no significant carry advantage.
- Fund flows are flat, indicating no new demand pressure.

<details><summary><b>News</b> — score +0.00</summary>

- [Daily ETF Flows: Outflows Hit DRAM](https://finance.yahoo.com/markets/options/articles/daily-etf-flows-outflows-hit-232608179.html)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  Top 10 Creations (All ETFs). Ticker. Name. Net Flows ($, mm). AUM ($, mm). AUM % Change. SOXX · iShares Semiconductor ETF. 2,689.95. 36,995.25. 7.27%.
- [GLD NTA 01-12-2026 $3.52051](https://www.businessdesk.co.nz/nzx-announcements/gld-etf-units/484861/)  
  <sub>BusinessDesk, 12 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 01-12-2026 $3.52051. Financial updates and company disclosures on BusinessDesk.
- [Options Whale Alert: $34.89M Bearish Long Put Opened on $GLD](https://www.google.com/goto?url=CAESmwEBxCJF1waTax53hw2Nst8DThb4VM2ZFdXVBSo67B5aYfPt4ONuyvpjMyNT2vB5C5O0jpi7i-rQgpmNgZh10S9HfDuJr5ym9kdpyyspodx3FN-zuemPhs7QWn-U-qEQUs1mB4Vayuzs8oBRljQGHmZdPmH4dEYV6i4m0HS4PfgZwRvvg2HPd2HirdADpP9k890lFjW85tWBdJH4yQ&gsessionid=5SE1ns9jEh6Ev8b-yMzcIdV-4D0TnpGaoLyVmpgIQYgpP6Wr1vJ3wQ)  
  <sub>富途牛牛, 14 hours ago</sub>  
  SPDRGold ETF(GLD.US)$ closed down 0.46% at $330.62. A trader bought 3700 Jan 15, 2027 $425.00 puts to open a Long Put. The position carries a net debit of $
- [Gold and Silver Prices Just Fell for a Third Straight Month](https://www.google.com/goto?url=CAESogEBxCJF1ztR_MKDxniknPCqX6BgPaGPIyvBtGezuVHACC7v48JCJI5Yi_8AfqUeh1P1CsTnfEYgn46JWOa2gh9ZjpotgeyjffOo5Qvy79mQpAsCvGqFPk_VOcNz6V9iedLrbGf_aVzzYtdywtc5rS2bIR283X5m94trcIxCroURa43TghpBfJjqeb8FPYh5A-LMEZO9wCJmPV0CLgxp3N53gg4&gsessionid=5SE1ns9jEh6Ev8b-yMzcIdV-4D0TnpGaoLyVmpgIQYgpP6Wr1vJ3wQ)  
  <sub>24/7 Wall St., 20 hours ago</sub>  
  Gold futures settled at $3,665.80 an ounce on November 30, 2026. That closed out a 5.98% November decline and gold's third straight monthly loss.
- [World’s major miners lose half-trillion dollars in value in four months as AI boom fades - FT](https://www.google.com/goto?url=CAESvgEBxCJF19ZrIiGVcWubvlyPlfp-Ouhd48288uztRPqx74dtV4kklKe2HlJVQawg5TufpSI9MgtYSZIDF1bsfupzmpEKfhWjINlPtULQCpfYQDv7_ZJnQ--cIVzj8Qc0tl04tcoCFa6oN8pzac6jWV4Cf3c5hGA6SJlRJii-jNKv9CRvaTyYQCzsZhm3u3Y-oZBAticTUkqs4V0XoRysrMwjvHjeyU4iMz9GLmXIx1QQbwc4mDjpkL-lmTHthw_G&gsessionid=5SE1ns9jEh6Ev8b-yMzcIdV-4D0TnpGaoLyVmpgIQYgpP6Wr1vJ3wQ)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Nearly $500B has been wiped away from the value of the world's top mining companies in just four months, with the MSCI metals and mining index tumbling ~25%...
- [Webcast: The 2027 Cryptocurrency Outlook | ETF Trends](https://www.google.com/goto?url=CAESpwEBxCJF11dUptGknwlNc_Tmf4X0-qkxwVuoKE6ir7JvEvtwMtpJfU-ZyfhgPnHKPucLhU_PxHuslim8ldQCnUBzkeEBm4rIL7K4s4g8-n3FbmZNFdT6G9M8Jzhbuiwx0XnYhjLCyMDID_Kgx51H7_yAT6xAfJYWzEmK9mauSbwQf9J3f1G4gRNOVieiYOSWWhOua9CheuySI6iWfU_QMs1Qj8ohtuzUPQ&gsessionid=5SE1ns9jEh6Ev8b-yMzcIdV-4D0TnpGaoLyVmpgIQYgpP6Wr1vJ3wQ)  
  <sub>Advisor Perspectives, 19 hours ago</sub>  
  Join the experts at CoinShares for an educational webcast exploring what to expect from the crypto market in 2027 and how to best capture opportunity.
- [another green day](https://www.google.com/goto?url=CAEScAHEIkXX8Q5ixX2OBvNNgc-wFhi92p5eZR1VJ1rt2b0ZwQ-G6zpo5pbgGaYd3PRoRH9WrA_EPy6JnoTLIz_fnBamQd1q2IxoeZdoa5u4W7eJMUAu5GxS90wbgmmMqkSUCRdXxBrEqFsN14MLrgu8U2w&gsessionid=5SE1ns9jEh6Ev8b-yMzcIdV-4D0TnpGaoLyVmpgIQYgpP6Wr1vJ3wQ)  
  <sub>Moomoo, 15 hours ago</sub>  
  Wall Street ended higher again on Tuesday, Dec 1, kicking off December with broad gains across major indexes Market Close (Dec 1): • Nasdaq: Clo...
- [Gold Price Forecast: XAU/USD Stalls at $3,630 Under $3,700 as Yields Hit 5%, $3,785 Target Still in Play](https://www.google.com/goto?url=CAESsAEBxCJF1yi5EtFDEC8E90WnAA7Zw3s05-ufAEO8XmPaDPEyNfo8iotubAgXVXAneBB3fhQCfr4hg1DXdXShzcxmdPxYHYBkmZ4aGk9Lnd-sOknZFxS1-rx8ey140T9Ltp9IRCkK_wSoeoy8A7k7JkL517BMyX63SmNQN_qUGUaMIxKAbnesPc-GJ0mqmG9irQ5dya8_Gu2sYasBSw8a-SPLe-TJy_SfDPWvEMruP2xxUA&gsessionid=5SE1ns9jEh6Ev8b-yMzcIdV-4D0TnpGaoLyVmpgIQYgpP6Wr1vJ3wQ)  
  <sub>TradingNEWS, 21 hours ago</sub>  
  Trading News Gold faded to $3630 from $3668 after 7.739M job openings lifted the 10-year to 5.028%, but ISM prices dropping to 70.2 keeps a $3700 break ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 335.26 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 348.39 (-3.8%), 50d 365.73 (-8.3%), 200d 401.35 (-16.5%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -11.291 vs signal -10.983 (histogram -0.308)
Returns: 1d +1.4% | 5d +3.0% | 1m -7.3% | 3m -16.8%
52-week range: 322.87 - 495.90 (now 7.2% of the way up)
Volatility: ATR(14) 7.68 (2.3% of price) | annualised 20d 33.1%
Volume: 0.13x the 20-day average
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
Cost of holding this fund instead of gold itself: -0.1% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.8%, commodity -16.6%, gap -0.2% | 6 months: fund -17.8%, commodity -17.6%, gap -0.2% | 12 months: fund -14.0%, commodity -13.9%, gap -0.1%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 27.1% of open interest (373,563 contracts)
Change on the week: +1.9% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d
Shares outstanding: 260.30M | fund size: 87.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- 10-year Treasury yield up 0.18% week, dollar index up 0.97% – no macro surprise
- SLV price 40.40 below 20d SMA 42.21, 50d SMA 48.20, 200d SMA 59.93 – still in downtrend
- CFTC: net short 0.8% of OI, down 1.8% week, crowded short (2% percentile) – mixed positioning
- Cost of holding 0.2% annual, near zero – neutral on fundamentals

<details><summary><b>News</b> — score +0.00</summary>

- [Where to Invest $10,000 Million Right Now](https://www.bloomberg.com/features/2026-how-to-invest-10k-q4/)  
  <sub>Bloomberg.com, 4 hours ago</sub>  
  Boring is starting to look beautiful. Nervousness about the AI trade has whipsawed high-profile tech and AI stocks lately: a flurry of events that included...
- [Current price of silver as of Wednesday, December 2, 2026](https://fortune.com/article/current-price-of-silver-12-2-2026/)  
  <sub>Fortune, 2 hours ago</sub>  
  If you're worried about increased inflation, adding precious metals like silver to your portfolio can be a smart choice.
- [10 Undervalued Silver Miners With Surging Operating Cash Flow](https://www.google.com/goto?url=CAESowEBxCJF1-ZpWN58npD2XiMpu2wyWiAIGVnpfzXL2ja8TaX4adx54clLzHYZc6jr3sxT4IFRcacafi1DlmtrRJeIDnliyXaYBRPo0rvcLNckp8Jq9V7ykvxWMUT3sdzgKT5FWZMvaC2NGDLCxiXPOoeB8Hst5C3tShKZDMGfha14eIQGW1NOcN9b-6ZBYS07wetgmozMxlr1Z6ziAJ0s--DkZHC7&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>Seeking Alpha, 13 hours ago</sub>  
  The bull case for silver miners: operating cash flow keeps growing despite silver's 2026 price correction and shares' crash after their 2025-26 rally.
- [Silver price today: Silver rises, according to FXStreet data](https://www.google.com/goto?url=CAESuwEBxCJF1wh7PCLbrskfb6PI9G9_Jjs2onBGClqZ-3S_0HTnBYIOgeXchX66n6j08zOXS3mTriXWf3BXYhw8XKkuLNgfad3Rw1QmnuQBIVWOq60Nl1O6BgSiW4zNLy5nRyzCapA1KaFvWvkKh-k-95De7FL8PIuobGiOoDxjFBOKGfm_9Ve_bqdInHf7CRJ1TL9EVjCieIR0m9Kymia4A5hCsNG_VTiWG8vzWc_WxNO8zxd2DBdH_LwiCPxv&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>www.tmgm.com, 5 hours ago</sub>  
  Silver prices (XAG/USD) rose on Wednesday, according to FXStreet data. Silver trades at $43.69 per troy ounce, up 1.09% from the $43.22 it cost on Tuesday.
- [Gold and Silver Prices Just Fell for a Third Straight Month](https://www.google.com/goto?url=CAESowEBxCJF14VtR2La9IRLkDC9nAWmzLX4F1XB1gAIL1Ai3b0NDMD5XNml18G5gTHhxSFLdXtLbvE4BGxxKARdRHPNXOIPErmSt3UEcnjowF7NXeag0gCCu9-NbX9cztMXi1rfMphFAmtTvqhp-Sqc2UwfpOeRYMBiuVPncRnA24wuheoKcKx-WszRQh8A3v59L6k3zmKGy8nfu3gab3_4zQ0icmaw&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>24/7 Wall St., 20 hours ago</sub>  
  Gold futures settled at $3,665.80 an ounce on November 30, 2026. That closed out a 5.98% November decline and gold's third straight monthly loss. Silver...
- [Endeavour Silver Corp. (EDR.TO) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZgHEIkXXinL5KSJKed5OOyGeCsWHzup7m5qvzSKCBrwwVbah2iLyGQ1ibvzdw__NeXLGn65T3H0bApS_gMejqF8i_ViRVKDHJJ0e9L6HlxsDhA8OuOe7pdw7Nhb6NGgxHwRBAGk4Lw&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Find the latest Endeavour Silver Corp. (EDR.TO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Gold or silver? Tata MF suggests 70:30 split for precious metals allocation](https://www.google.com/goto?url=CAES1gEBxCJF11AQ7mIeHnJissAcCecQnBs9Kdntrn0iNcDrTDVLMc_vxAxAHhbTe-iiqOGk49kGyTbMgTkiNOqEK6MOpL8hQlufCvZtim_kn-ZkvHFeCAUvrT7DFJmFXrZhHfbFFYcarpD2nBzCk9XL1Iic49vNpcpgBCma6BtOIN79GjLZMeowrIfKsS-6ViA6FDL0e2lB3YArTxK0GN8OXocrJuA11UHzfBaMjsS8rEVhYuJRIvtMZ4KQzb9GLEe8xJADtFJP7z18nfztzcEKlPFVi0FQi_vR&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>Business Standard, 11 hours ago</sub>  
  The sharp correction in gold and silver prices in November may offer investors an opportunity to build exposure to precious metals, but the latest...
- [Silver Price Forecast: Can improving near-term momentum offset persistent downside risks?](https://www.google.com/goto?url=CAESzQEBxCJF11nNFwk2HQevZX5du5PC1lWLgboADWDC0EVPt1F03PO3n-is3-BLGKSP7sxtuaGHfjcEJEua9eyJiWrq4S7ACd2xO15F5Jvk8-PaSzVMxrievrKI9qfilAzEL2VfQcE6dsLg4U6oq6NHBvOvLvyen-zxTG2_Vxz2z5xhiUYhRzUFG8NSn1n-9nnwoZYcoEpVTZpt0kQ1HQRyw0pjuD4d0chk7ztJguqD2PFbGxlyK1q2qSOgtJPswjJGME5aWjySZWo1ScIEWIvR&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>www.tmgm.com, 24 hours ago</sub>  
  Silver (XAG/USD) remains well supported on Tuesday, trading more than 2% higher on the day, but further upside proves elusive as the US Dollar (USD)...
- [Silver Price Forecast: XAG/USD remains stalled around $44.00 amid higher US yields](https://www.google.com/goto?url=CAES0QEBxCJF17g5KjC1qPShb-_B5K-LJ3T5ZryYBrZI0G0M3WSnl69X4Ts-H6UyrNj4ZZkeC_3olWZSKrwUQf7y6TZgmoS9pUiZrDKtzBP9ITX3Ue30xAJQSNNGmB3g9t1rJK1xoRgiTVZWG8yPfnnh3peYWgYXQReLpIQC9QeRGN2jhd08_pNI-OlOjF9nImkk9oTpRQJh77gYla3_VMdHQZwRMRaawWFMkFk-XKWXVflwZWV4zzT1-Me28AHMqzZm7yecvKvmPTmb4C9fmzXLNzHQOA&gsessionid=WE_xyTyztabcXok9ENa6Q5zAQ91VIXFhiuUdYDM8fXz1LGYHg05l1A)  
  <sub>www.tmgm.com, 6 hours ago</sub>  
  Silver (XAG/USD) nurses marginal gains on Wednesday but remains stalled within a tight range around $44.00 for the third consecutive day.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 40.40 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 42.21 (-4.3%), 50d 48.20 (-16.2%), 200d 59.93 (-32.6%); 50d below 200d
Momentum: RSI(14) 41.1 | MACD -2.862 vs signal -3.053 (histogram 0.190)
Returns: 1d +3.5% | 5d +9.7% | 1m -11.3% | 3m -31.6%
52-week range: 36.84 - 105.60 (now 5.2% of the way up)
Volatility: ATR(14) 1.74 (4.3% of price) | annualised 20d 58.3%
Volume: 0.25x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.10</summary>

```text
Cost of holding this fund instead of silver itself: 0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -31.6%, commodity -30.7%, gap -0.9% | 6 months: fund -39.0%, commodity -39.0%, gap +0.0% | 12 months: fund -23.1%, commodity -23.3%, gap +0.2%
A commodity fund holds futures, not silver, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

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

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 0.8% of open interest (116,578 contracts)
Change on the week: -1.8% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.7% (-705.40M) over 7d | 1 month: +2.6% (650.66M) over 34d
Shares outstanding: 639.16M | fund size: 25.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise or decisive technical break; modest net long positioning and low cost of holding, but recent outflows suggest limited conviction.

**Main reasons it gave:**
- Positioning: net long 12.6% of open interest, up 1.3% week‑over‑week (35th percentile crowding)
- Cost of holding: 0.2% annual, near zero indicating minimal roll cost
- Fund flows: share count down 14.4% over past month, indicating outflows
- Technicals: price above 20‑day, 50‑day, 200‑day SMAs; RSI 61.8; MACD positive

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.76 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 25.85 (+3.5%), 50d 26.54 (+0.8%), 200d 25.47 (+5.1%); 50d above 200d
Momentum: RSI(14) 61.8 | MACD 0.027 vs signal -0.143 (histogram 0.170)
Returns: 1d +0.5% | 5d +3.4% | 1m +3.7% | 3m -3.1%
52-week range: 21.71 - 28.14 (now 78.5% of the way up)
Volatility: ATR(14) 0.31 (1.1% of price) | annualised 20d 16.3%
Volume: 0.49x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.05</summary>

```text
Cost of holding this fund instead of soybeans itself: 0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -3.1%, commodity -1.4%, gap -1.7% | 6 months: fund +8.4%, commodity +11.2%, gap -2.8% | 12 months: fund +14.0%, commodity +13.8%, gap +0.2%
A commodity fund holds futures, not soybeans, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.05</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.05</summary>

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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 12.6% of open interest (1,010,173 contracts)
Change on the week: +1.3% of open interest
Crowding: 35% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.3% (-932.83K) over 7d | 1 month: -14.4% (-6.71M) over 32d
Shares outstanding: 1.49M | fund size: 39.74M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming SOYB)

### Wheat (WEAT) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise or decisive technical break; mixed fundamentals and positioning lead to a neutral stance.

**Main reasons it gave:**
- CFTC positioning: net short 17% of open interest, down 1.8% week-over-week (bullish change)
- Cost of holding: -8% annual roll cost (bearish for long)
- Fund flows: -14.8% share count over past month (money out, bearish)
- Crop condition: 48% good/excellent, down 7 points YoY (supply constraint bullish)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 21.86 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 21.64 (+1.0%), 50d 23.03 (-5.1%), 200d 23.65 (-7.6%); 50d below 200d
Momentum: RSI(14) 47.0 | MACD -0.404 vs signal -0.525 (histogram 0.121)
Returns: 1d +1.6% | 5d +2.4% | 1m -1.9% | 3m -21.5%
52-week range: 19.88 - 28.00 (now 24.4% of the way up)
Volatility: ATR(14) 0.40 (1.8% of price) | annualised 20d 22.6%
Volume: 0.26x the 20-day average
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
Cost of holding this fund instead of wheat itself: -8.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -21.5%, commodity -20.3%, gap -1.2% | 6 months: fund -3.6%, commodity +2.4%, gap -6.0% | 12 months: fund +5.4%, commodity +13.4%, gap -8.0%
A commodity fund holds futures, not wheat, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.40</summary>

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

<details><summary><b>Buying and selling by company insiders</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.20</summary>

```text
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 17.0% of open interest (482,420 contracts)
Change on the week: -1.8% of open interest
Crowding: 18% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.4% (1.03M) over 7d | 1 month: -14.8% (-41.51M) over 32d
Shares outstanding: 10.94M | fund size: 239.06M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.84 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 10.00 (-1.7%), 50d 10.21 (-3.7%), 200d 10.84 (-9.3%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -0.041 vs signal -0.015 (histogram -0.026)
Returns: 1d -0.3% | 5d -4.7% | 1m +9.3% | 3m -8.5%
52-week range: 9.00 - 16.90 (now 10.6% of the way up)
Volatility: ATR(14) 0.43 (4.4% of price) | annualised 20d 59.4%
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
Cost of holding this fund instead of natural gas itself: -6.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -8.5%, commodity +19.1%, gap -27.6% | 6 months: fund -16.0%, commodity +9.5%, gap -25.5% | 12 months: fund -35.3%, commodity -28.5%, gap -6.9%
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 15.3% of open interest (1,570,129 contracts)
Change on the week: -2.3% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +4.1% (20.44M) over 7d | 1 month: +9.2% (44.05M) over 34d
Shares outstanding: 53.04M | fund size: 521.66M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [USO Dec 2026 155.000 call (USO261231C00155000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/USO261231C00155000/)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Find the latest USO Dec 2026 155.000 call (USO261231C00155000) stock quote, history, news and other vital information to help you with your stock trading...
- [U.S. crude stockpiles fell 1.2M barrels last week, API says (USO:NYSEARCA)](https://seekingalpha.com/news/4678431-u-s-crude-stockpiles-fell-1_2m-barrels-last-week-api-says)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The American Petroleum Institute reportedly shows a draw of 1.19M barrels of oil in US commercial stockpiles for the week ending November 27.
- [Trump Says US No Longer Needs Iran Deal as Tehran Threatens ‘Greatest Economic Crisis’: ‘They Haven’t Liv](https://www.google.com/goto?url=CAES_wEBxCJF10DbUtFHdGlIIAyAmBb7KLcyn8xW1f3gD-Dinh05eRnnRDEApi0DRlvq_q-Xh3FhmMk1VgKneafGfn92623L2Y-rxyS_XFmJx5lj48IUzkyEk-xQouoXHlpu3bHy6kCEAkfATzsOdAAKQWvqVrloXl5NSAUQepUwgZ7RYskPRF6xGCXuj_WhAbXA4wPPNalXFIbiAfppOyGZYtRKebS-NuoWzg_z9UXDY4FoFSVkkBTVdKzr7LOaUVBL163ApJ8VakCgc_I97qBMpfGgd4xGnumPiIp17QBEHyQwi54gDMTiSgmwKU16szmLD9eUQrTw_uJRqDaIVqUomds&gsessionid=9fkAEuSOvWxsxvt7obLXwC9tnADgFe1FNWCnxMCIBchPtyJWDM9FiQ)  
  <sub>Benzinga, 9 hours ago</sub>  
  Trump rejects an Iran deal and praises the U.S. blockade as tensions rise, with Iranian missile strikes near Hormuz.
- [Crude climbs nearly 5% as Iran threatens oil infrastructure across Persian Gulf (USO:NYSEARCA)](https://www.google.com/goto?url=CAESrwEBxCJF1_pnJOS2oDhwQFgnbQmd-8sczbVxGEKNoQqzDtjpj5TGGdATg22N5ZuykiWDHkWzVJ57itU2LRSyN80QHnQ0bBWpk-4kz95o8HC66mrJEHVTI2dGJ0AkJHnsKTxtXKxuDMsOsK6Pb_AVpCReS_DXzcceYPnf56OlTto7DY3v6d6IP0-nMx2m3K6IZbRB4N2d_HPKhUbr0sgrM-AAcGvWfvnX4cw7wauK227q&gsessionid=9fkAEuSOvWxsxvt7obLXwC9tnADgFe1FNWCnxMCIBchPtyJWDM9FiQ)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  Crude oil rallied to its biggest single-day gain in nearly three months following fresh attacks by Iran on commercial ships transiting the Strait of Hormuz.
- [United States Oil Fund, LP (USO) Options Chain - Yahoo Finance](https://www.google.com/goto?url=CAESkgEBxCJF1576dujJ8srCDkbBohk3ZaBUoVf1n0NxmjPTsk86iaJ9RLn7V2DaQBRHKf4iooAlFBR4VUJVLfECtqGH4aDIPgX5KJqtm2h3ZyH_Ui1dr0_o-vMRcXcANX09o-10HxP_NEVxK95zj5SrLC4KYuIrxgLXgqSEpg5hG3Xz4YZLqFMdUzm2f8q8IVx5wcUMXA&gsessionid=9fkAEuSOvWxsxvt7obLXwC9tnADgFe1FNWCnxMCIBchPtyJWDM9FiQ)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  View the basic USO option chain and compare options of United States Oil Fund, LP on Yahoo Finance.
- [WRTH: Alternative Options Strategy Strangles The Market (NASDAQ:WRTH)](https://www.google.com/goto?url=CAESrQEBxCJF17lhXKixwNKohQciaeGuSQHOg7VcOgqxcXkBb2s_CavYrO4ivTftEfqqTqfkUNeR3QtKAuRj1TSlA95vKx82PF2drOWFTY9NDkDOOGvIoS5l1PXzJxf5UaUHVfL1-_ViHS0DZ720s0eNr8nNqbz-1HKqFtwCE8P4_BPc3m7p2013W7Hg2PKu36g_hcRCoV6yBWuw2aEOnIJuao8D4JxzdV-lPWDfXQ-NRg&gsessionid=9fkAEuSOvWxsxvt7obLXwC9tnADgFe1FNWCnxMCIBchPtyJWDM9FiQ)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Worth Charting Options Income ETF offers risk-seeking income investors an event-driven strategy of selling short-dated options after major price gaps.
- [A Cold November For Growth Stocks](https://www.google.com/goto?url=CAESlgEBxCJF19NgvkO3wOKlbTTcUWg0O6fENABTV_Q6Lt5-nlOZAYUVN-2Xskaw1NSZ40PLgCs0BEoB9GVDcBkHm3eUORMhikSuNMCxBlV6TXVCpBpNog_6nnh-n0irls_AImF0oAQsssBjJ13wD130lfF0MmILM10DesbnBlH8G8f91uvkMcKwIXOkMLpLua3EMkoqBHk1YRk&gsessionid=9fkAEuSOvWxsxvt7obLXwC9tnADgFe1FNWCnxMCIBchPtyJWDM9FiQ)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  S&P 500 Growth was the worst-performing major US index ETF in November with a drop of 5.2%.
- [Oil market risks massive glut in 2027, Rystad warns (CL1:COM:Commodity)](https://www.google.com/goto?url=CAESpgEBxCJF152raA1C05UTQ1q5Wb7kzEFqmlpYKrU5SrfLXlpU5eGFEswr65TPS8SWAAGejLDyQWhw-q-vnLcxlONjYbV1cJ5trQY-vhVS5F-ONChfH0yTa7dkiiQNYa_Mm91SKByh35B14B5nhMz-eoJ9INiMHWwqwygN-uKpuhiidKcnj8shlZyL7pzCRCscaXVYI1wDgK02315ACw8NZffuLprojfWF&gsessionid=9fkAEuSOvWxsxvt7obLXwC9tnADgFe1FNWCnxMCIBchPtyJWDM9FiQ)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  The oil market faces such a massive surplus next year that weakening prices may prompt OPEC+ to cut supply, consultancy Rystad Energy said.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.22% (+0.05 on the week) | 5-year 4.92% (+0.21 on the week) | 10-year 5.08% (+0.18 on the week) | 30-year 5.44% (+0.14 on the week)
Yield curve, 10-year minus 3-month: +0.87 points -- upward sloping (normal)
US dollar index: 104.78 (+0.97 on the week)
Volatility (VIX): 19.47 (-8.8 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.74% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 146.16 (bar of 2026-12-02), from 502 daily bars
Trend: vs 20d SMA 141.35 (+3.4%), 50d 149.62 (-2.3%), 200d 131.36 (+11.3%); 50d above 200d
Momentum: RSI(14) 52.1 | MACD -3.056 vs signal -3.809 (histogram 0.753)
Returns: 1d +1.8% | 5d +7.9% | 1m -6.8% | 3m +3.6%
52-week range: 66.17 - 169.53 (now 77.4% of the way up)
Volatility: ATR(14) 4.91 (3.4% of price) | annualised 20d 48.6%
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

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Petrol: 217.7 million barrels, +1.7 on the week (a build), 58% percentile over 52 weeks
  Diesel: 105.6 million barrels, +0.7 on the week (a build), 38% percentile over 52 weeks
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 0.7% of open interest (1,823,549 contracts)
Change on the week: -0.2% of open interest
Crowding: 22% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.8% (-58.98M) over 7d | 1 month: +37.2% (563.08M) over 34d
Shares outstanding: 14.20M | fund size: 2.08B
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

