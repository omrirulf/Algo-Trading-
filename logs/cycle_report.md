# Daily report

**03 Dec 2026, 17:51 Israel time (15:51 UTC)** · 80 names checked · 1 traded · 0 with a problem

**Answers with no explanation:** 15 of 57 (the model wrote only a label, like “NEUTRAL”, where its reason should be). Their main reasons are still shown.

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 1 | 15 | 0 |
| Whole-market funds | 14 | 1 | 13 | 0 |
| Sector and country funds | 41 | 1 | 40 | 0 |
| Commodities | 9 | 0 | 9 | 0 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| ASML (ASML) · Company | **Stop raised.** At +0.25R, following the price. Stop-loss raised 1198.41 → 1214.79. |
| Caterpillar (CAT) · Company | **Stop raised.** At +0.54R, following the price. Stop-loss raised 535.47 → 542.28. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +0.41R, following the price. Stop-loss raised 659.01 → 680.15. |
| Canada (EWC) · Sector or country | **Stop raised.** At +0.45R, following the price. Stop-loss raised 56.40 → 56.51. |
| Japan (EWJ) · Sector or country | **Stop raised.** At +0.40R, following the price. Stop-loss raised 87.44 → 87.88. |
| Defence and aerospace (ITA) · Sector or country | **Stop raised.** At +0.63R, following the price. Stop-loss raised 68.93 → 69.46. |
| Microsoft (MSFT) · Company | **Stop raised.** At +0.09R, following the price. Stop-loss raised 501.63 → 498.45. |
| Novo Nordisk (NVO) · Company | **Stop raised.** At +0.51R, following the price. Stop-loss raised 39.43 → 39.58. |
| Procter & Gamble (PG) · Company | **Stop raised.** At +1.90R, following the price. Stop-loss raised 167.51 → 168.01. |
| Teva Pharmaceutical (TEVA) · Company | **Stop raised.** At +0.39R, following the price. Stop-loss raised 37.16 → 37.59. |
| US electricity and water (XLU) · Sector or country | **Stop raised.** At +0.74R, following the price. Stop-loss raised 43.05 → 43.35. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.47R, holding 74 shares. Stop-loss 66.91. |
| Spain (EWP) · Sector or country | **Holding.** -0.02R, holding 120 shares. Stop-loss 55.77. |
| Brazil (EWZ) · Sector or country | **Holding.** -0.51R, holding 207 shares. Stop-loss 31.02. |
| HDFC Bank (HDB) · Company | **Holding.** +4.59R, holding 51 shares. Stop-loss 27.44. |
| Eli Lilly (LLY) · Company | **Holding.** +0.07R, holding 3 shares. Stop-loss 1338.90. |
| Nvidia (NVDA) · Company | **Holding.** +0.27R, holding 1 shares. Stop-loss 132.54. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.42R, holding 1 shares. Stop-loss 193.52. |
| Toyota (TM) · Company | **Holding.** -0.18R, holding 1 shares. Stop-loss 205.44. |
| Natural gas (UNG) · Commodity | **Holding.** -0.10R, holding 401 shares. Stop-loss 10.42. |
| Oil (USO) · Commodity | **Holding.** -0.29R, holding 28 shares. Stop-loss 148.83. |
| US media and communication (XLC) · Sector or country | **Holding.** +0.79R, holding 44 shares. Stop-loss 105.84. |
| Exxon Mobil (XOM) · Company | **Holding.** +0.05R, holding 30 shares. Stop-loss 156.60. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### Alphabet (Google) (GOOGL) · Company — BULLISH, confidence 0.48

**Result:** REJECTED · no room for equity GOOGL under its 5% cap or the sleeve budget limit: equity 98783.24, price 290.72, existing exposure 0.00, headroom 26.17

**In the model's own words:**

> The news flow is broadly positive (rating upgrade, AI chip partnership) and analyst consensus is strongly bullish with a high price target. However, earnings have been weak (3 of 4 quarters missed) and technicals show the stock below key moving averages with very low volume, tempering the upside. Fundamentals are mixed: cheap valuation and strong margins offset earnings decline and negative free cash flow. No insider buying activity provides no additional signal. Overall, a modest bullish bias with moderate conviction.

**Main reasons it gave:**
- Rating upgrade to Buy on Gemini 4 Neon AI chip monetization (Seeking Alpha)
- Analyst consensus strong buy; mean price target $394.39 (+35.9%) (54 analysts)
- Earnings record: 3 of last 4 quarters missed expectations (latest miss -14%)
- Technicals: price below 50‑day and 200‑day SMA; volume 0.07× 20‑day average (weak momentum)
- Revenue growth +24.7% YoY and trailing P/E 15.05 (cheap valuation with strong margins)

<details><summary><b>News</b> — score +0.40</summary>

- [Alphabet (GOOGL) Stock Looks Reasonable Given Its Cash Flow Outlook](https://finance.yahoo.com/markets/stocks/articles/alphabet-googl-stock-looks-reasonable-043158678.html)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  Alphabet has had a strong multi year share price run alongside heavy spending on AI infrastructure. This puts the spotlight squarely on whether the cash it...
- [Google Just Said It Expects More Partners to Sell Its AI Chips. Here's What I Think of Alphabet Stock Now.](https://www.fool.com/investing/2026/12/03/google-just-said-it-expects-more-partners-to-sell-its-ai-chips-here-s-what-i-think-of-alphabet-stock-now/)  
  <sub>The Motley Fool, 6 hours ago</sub>  
  One of the search giant's chip partners has up to $10 billion in backing from Alphabet itself.
- [Alphabet: Gemini 4 Neon Makes The Bull Case More Concrete (Rating Upgrade)](https://www.google.com/goto?url=CAESnAEBxCJF13r_IG1ljqZR_Mw06tSEWJ1-Da9vr4nP47tnkBvyFXqy8IgsHkqf7eKbX1_UrE0zpkdn8VAFY8vl4n-QvF9IYGfCEfwC5KVbr85gnqna6r9dc1RXc-fzgeYKyro7XE2bnnTsziIbkGNr47lfpgTrMwKKi316-FWKMKByALAODjQCB2xKuLjRUu3cgyPYyL0kv1kdzhscRa0&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>Seeking Alpha, 6 hours ago</sub>  
  Alphabet (GOOGL) stock is a buy, as Gemini 4 Neon could monetize AI through existing channels; a fiscal 2028 scenario assumes $700 billion in revenue.
- [Alphabet Stock (GOOGL) Looks Attractive Heading into 2027](https://www.google.com/goto?url=CAESoQEBxCJF19QZPDiWCTtcN2CnIfTOR4ivfDkY0TmUHiUr0yzKOqXJF8o8NJFayrJeGbLsVCH2griyh1kpjf3H9kK9guOr2zAHVi3pIwSdykf7g8LowSMMpso2_TIFhRIDZMrlu8kSGmWKNzhoj2oLSVgbgpCwIEaoXp7MXntUgNvcuQMIl3uq9ecZq5RmFAhI-nNihki-4FyIYMTFnRvVC0URlA&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  Alphabet (GOOGL) stock looks attractive heading into 2027, with strong growth and a relatively modest valuation supporting the bull case.
- [Google stock short volume hits two-week highs as GOOGL gains 13% from November lows](https://www.google.com/goto?url=CAESaAHEIkXXWD8KXXnSrQzOSxDjFCCiDQCrn3DnvnvTVQsXLBzNzgiFyDrAE5PHEbekwBxgAyfdeKwtLUTRqumRxwTu9gvxw5ip0foAsSLfQFcBsMICyRLnvq4bVwGvBhmHr1kv95WZumZv&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>Cryptonews.net, 19 hours ago</sub>  
  Google (NASDAQ: GOOGL) stock's strong 13.07% recovery from thelows recorded on November 20 was accompanied by a significant uptick in the prevalence of...
- [Alphabet Stock Forecast: AI Spending Weighs on GOOGL](https://www.google.com/goto?url=CAESmwEBxCJF16S14Nu8CBAcJMUyvi59oRxJaM19sfaedA_OWwAIyiTKZ1cLSKedtphSmJCY2Dc0sIc9vAw2UFJDdopllrNUCbfErC5JpROAzbLSevwKxHRcyvOTTC1DAFk_rl1Fl17gUcdhjILftzgb0CVQdQv2kEgmnyw28YWh9v67Ylmzi01x3kNyVO5O8gXgR5q8RfQd-SjSyyQR8A&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>www.equiti.com, 13 hours ago</sub>  
  The initial post-earnings decline was driven by cash burn, the advertising miss and plans to increase spending again next year. The Democratic sweep in the...
- [If I Could Only Buy 1 Quantum Computing Stock for 2027, This Would be It (Hint: It's Not IonQ)](https://www.google.com/goto?url=CAES6wEBxCJF17pg4RuT6fkU25-014QIpdw_TfG2z5X3JuNvaHGKqEEOK7xLlOpy7AQIUX7aMVgYuqY2tnJJ3Iptwd8kvl4AAVS-cZePb0mIzyelUxr4uLM8MFGYEuHpWewhBniHcxqt9yeJmGk5tzEPSh7uVje-hRFwn6MESaeA_s0qUOdbFO7SFvc6TwujIBdMvFg9LDkqBZaKIypXLG0IHLCURzEnb77rMNLpLgFijm5Q6Vl2zh-JijPyd-3dZIIIEe6-v6cVf2uHKJLV9NH2Mv2jvNnyDlOyUJJjCnRfivmXpxp4RK0leGTVSMiP&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Alphabet Cl A (GOOGL-Q) from The Globe and Mail including charting and trades.
- [How much Alphabet stock does Google founder Sergey Brin actually own?](https://www.google.com/goto?url=CAESmwEBxCJF1z16SCXgIRr1dyoF_V1q2H5h6OTQiF8GBKUT1N7RgmdX4I4YI7EGukPlVawIY9P5A6BU_29sx9Nl9xK8Ak3lsDsMjJarsFgvwO1mzWlb96y2sa2NJpwh6hmVQpUXTB1CmkbUs4J5vjz98rlw4xWIM0POh-_FoqQcRendD4fHT__hD3cBKEb3OurUnDv6bU5aYe4HRXnW_A&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Sergey Brin and Larry Page founded Google in 1998, near the height of the internet boom, and its name soon became synonymous with search.
- [GOOGL Dec 2026 252.500 put (GOOGL261202P00252500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXZ7rKAzut4Xsx06rVPtOidKIwfr-n2RK2Y84cCbM4flXdosLNYjTA0e4NtT4WH68CSkiYIRGW6-7nNxSYKPCwBKOHyfH1NPweckYfaBuyoVhafBHZOCRVRZ96W4lPTnrPbDupePFW01u0LOGxW34&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest GOOGL Dec 2026 252.500 put (GOOGL261202P00252500) stock quote, history, news and other vital information to help you with your stock trading...
- [GOOGL Dec 2026 250.000 put (GOOGL261231P00250000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXn-C7jpf72gN5ExJM4BdOq32wnbw0i_SMJem7ssnyuK3nyGDQOBtak1SOHnFXm6l1mYCaiWvo4Dx2RSuQ2_OdpqhWsewAPT8ywGPLHyLkc4QQRqXPJCEm2_pctejlG0gcUKB76Z2CBibkeAB1Fzc&gsessionid=cfMz9gD2bBy2GeGtkVz_wLmLB1teraklXkOjjMuOgvLAzHG0aqV0-A)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest GOOGL Dec 2026 250.000 put (GOOGL261231P00250000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 290.17 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 285.06 (+1.8%), 50d 312.46 (-7.1%), 200d 335.92 (-13.6%); 50d below 200d
Momentum: RSI(14) 48.2 | MACD -5.734 vs signal -9.263 (histogram 3.529)
Returns: 1d -0.5% | 5d +6.2% | 1m +3.6% | 3m -15.3%
52-week range: 265.29 - 402.62 (now 18.1% of the way up)
Volatility: ATR(14) 11.14 (3.8% of price) | annualised 20d 46.7%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.25</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.57T
Valuation: trailing P/E 15.05 | forward P/E 18.83 | P/B 5.41 | PEG n/a
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -25.3%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.23 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.25</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 14% | 2026-06-30 missed by 4% | 2026-03-31 missed by 3% | 2025-12-31 beat by 4%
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

```text
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 394.39 (+35.9% vs last close), range 300.00 - 500.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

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

### JPMorgan Chase (JPM) · Company — NEUTRAL, confidence 0.35

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Contradictory signals: strong fundamentals and earnings record versus bearish short‑term technicals; no material news catalyst.

**Main reasons it gave:**
- Fundamentals: low trailing P/E 13.46 and strong profit margin 34.6%
- Earnings record: 3 of last 4 quarters beat expectations
- Technical: price below 20‑day SMA (-2.5%) and RSI 42, with volume at 0.07× 20‑day average
- Analyst consensus: buy rating with mean price target 374.12 (+16.6% vs last close)

<details><summary><b>News</b> — score +0.00</summary>

- [JPM Stock Quote Price and Forecast](https://www.cnn.com/markets/stocks/JPM)  
  <sub>4 hours ago</sub>  
  JPMorgan Chase & Co. ... JPM is trading in the middle of its 52-week range and near its 200-day simple moving average. Price change. The price of JPM shares has....
- [JPMorgan Chase & Co. (NYSE:JPM) Stock Sale Disclosed by Rep. William R. Keating](https://www.marketbeat.com/instant-alerts/congress-jpmorgan-chase-co-nyse-jpm-stock-sale-disclosed-by-rep-william-r-keating-2026-12-03/)  
  <sub>8 hours ago</sub>  
  Representative William R. Keating (Democratic-Massachusetts) recently sold shares of JPMorgan Chase & Co. (NYSE:JPM). In a filing disclosed on December 1st,....
- [GS vs JPM stock comparison - side by side](https://www.google.com/goto?url=CAESaAHEIkXX0Yvl-7hsLMwtrajy-lQj60eoRH0QbmTkqnfjbovjcMvAFZUP7mBqxyUx8b6b2YRQwFm97W2h_Pi78IOHApI9L00Ym5fK1_tB-ZGtnCZsrb7eBOlDUJBOTx0luo-DoaPt7jj6&gsessionid=cJYgw4_asGcY1toqGO8Etu2zv548E5fVMr7D75J4DtijQyl0zBiyCg)  
  <sub>12 hours ago</sub>  
  Compare GS and JPM side by side: market cap, price performance, sector, SEC filings, analyst ratings and insider activity..
- [ESXB vs JPM stock comparison - side by side](https://www.google.com/goto?url=CAESagHEIkXXskOUqSOfCGJZZ4nYMr3r5aBJLD4_OCO-v5sDYFaz9TLHr4XvBTrknS7ApNQh9pX5HM2iV6i0b6q9R-OXbIPauWtmvpurj7EbXkLhucplwAa16cL6nA3ND_ygShi-muAldpq7J5M&gsessionid=cJYgw4_asGcY1toqGO8Etu2zv548E5fVMr7D75J4DtijQyl0zBiyCg)  
  <sub>13 hours ago</sub>  
  Compare ESXB and JPM side by side: market cap, price performance, sector, SEC filings, analyst ratings and insider activity..
- [JPM: SEC Form FWP filed by JP Morgan Chase & Co.](https://www.google.com/goto?url=CAESjwEBxCJF17F4Dez3UgpQfMdXd-JuKmflksZvb8uq__9FQmP4ArFc_R5AZw1bfA8Ql6Ec77SsgEPRwFDN632lbs0YCuJ8TSMVukgsP3WzOZtMCexJk1ElwkWI-ysSQcbJJhzU0MtMajFhBdmL71QW4NLgoqZYYXZh56JqwnBB3r2iAlUUABNOQ4xbpxXVY9ot8g&gsessionid=cJYgw4_asGcY1toqGO8Etu2zv548E5fVMr7D75J4DtijQyl0zBiyCg)  
  <sub>18 hours ago</sub>  
  JPMorgan Chase Financial files $1,000 note linked to Costco stock, 7.25% contingent rate, matures Dec 13, 2028, 70% trigger. Free alerts on JPM..
- [JP Morgan Chase & (JPM): Two-year S&P 500 buffered note offering, up to 24.25% capped return](https://www.google.com/goto?url=CAESjwEBxCJF173CZun7XRC3S3mBhQQ3Qo5VFbOuU6C4R24ND3s7VOcUbBXN5Pq5i-qOWg3YKB0YzlcF_GXVhLt4oqf4EUqajIIyRAjrs6U7acqgINpTba6LoH8WWZJlk1Ft63R8sbrYBgWegjEnwgV-30qZgumLFnl3CmhPOOMs1UNSK09nODyWuYi2PAETJCu1LA&gsessionid=cJYgw4_asGcY1toqGO8Etu2zv548E5fVMr7D75J4DtijQyl0zBiyCg)  
  <sub>15 hours ago</sub>  
  JPMorgan Chase Financial Company LLC is offering two-year notes tied to the S&P 500 Index, guaranteed by JPMorgan Chase & Co..
- [JP Morgan Chase & (JPM): Fact sheet for 2-year callable notes tied to three indices](https://www.google.com/goto?url=CAESjwEBxCJF10j9gTVUpVBotRgGDaceEPyJ600Ggjcw6vAjSbgiK_HV0GORySQLmntBu-8gN0Iphvu5yaIeKL7oZ6Dl1GYBPWlH_rxGgDaUZv4r8mbLncP7k5LvweCDCqwnyY_e6pslpw9JD8JcNG87xRyn71J5qmux_wD5hKG_xlDoD3DBtqWpe97V4rBV85dAzA&gsessionid=cJYgw4_asGcY1toqGO8Etu2zv548E5fVMr7D75J4DtijQyl0zBiyCg)  
  <sub>23 hours ago</sub>  
  JPMorgan Chase Financial Company LLC filed a fact sheet for a 2-year structured note tied to the worst performer of the EURO STOXX 50, S&P 500 and Russell..
- [JP Morgan Chase & (JPM): Structured note tied to S&P 500 with 10% buffer, maturing March 2028](https://www.google.com/goto?url=CAESjwEBxCJF19BdblSYOukOoDfukFZBVxhG_KWPlDlXTxUzJW92BxHdGnjdWArlpFQ4ulawF148zlp1V2eudB8BHs3a9HE2iNSv6ndGXLEJK5Km9bWH0vxigziUuT8wr69o597tKNpn8Err-NAXdE6Bnc6GKEBLwNsyTQhRLjSNluMzu8x-JLY2uZ6LHyyKWg2OWw&gsessionid=cJYgw4_asGcY1toqGO8Etu2zv548E5fVMr7D75J4DtijQyl0zBiyCg)  
  <sub>20 hours ago</sub>  
  JPMorgan Chase Financial Company LLC filed pricing terms for notes tied to the S&P 500 index, maturing March 27, 2028, with a 2.00 upside leverage factor....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.60</summary>

```text
Last close 320.80 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 328.86 (-2.5%), 50d 333.06 (-3.7%), 200d 325.55 (-1.5%); 50d above 200d
Momentum: RSI(14) 42.0 | MACD -4.570 vs signal -4.380 (histogram -0.190)
Returns: 1d -1.3% | 5d +1.3% | 1m -5.1% | 3m -11.4%
52-week range: 282.84 - 365.18 (now 46.1% of the way up)
Volatility: ATR(14) 7.43 (2.3% of price) | annualised 20d 27.1%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 851.92B
Valuation: trailing P/E 13.46 | forward P/E 12.49 | P/B 2.42 | PEG n/a
Profitability: profit margin 34.6% | operating margin 44.8% | ROE 18.0%
Growth (YoY): revenue +10.2% | earnings +9.9%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 1.02 | short interest 0.9% of float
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

```text
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 24 analysts)
Ratings: 5 strong buy, 11 buy, 11 hold, 0 sell, 0 strong sell
Price target: mean 374.12 (+16.6% vs last close), range 312.00 - 425.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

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

### MercadoLibre (MELI) · Company — NEUTRAL, confidence 0.35

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Contradictory signals: analyst consensus strongly bullish with a high price target, but technicals show price below medium‑ and long‑term SMAs with very low volume, fundamentals reveal high leverage and negative free cash flow, and earnings record shows three misses out of four quarters. Insider activity is minimal (single small purchase). Overall the dimensions conflict, leading to a neutral view with low conviction.

**Main reasons it gave:**
- Analyst consensus strong buy with mean price target +43% vs current price
- Technical: price below 50‑day and 200‑day SMAs, volume 0.04× 20‑day average
- Fundamentals: debt/equity 197% and negative free cash flow -2.57B
- Earnings record: 3 of last 4 quarters missed consensus

<details><summary><b>News</b> — score -0.20</summary>

- [MELI Dec 2026 1685.000 call (MELI261224C01685000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/MELI261224C01685000/)  
  <sub>Yahoo! Finance Canada, 3 hours ago</sub>  
  Find the latest MELI Dec 2026 1685.000 call (MELI261224C01685000) stock quote, history, news and other vital information to help you with your stock trading...
- [What Makes MercadoLibre (MELI) A Latin American Wealth Creating Stock?](https://finance.yahoo.com/markets/stocks/articles/makes-mercadolibre-meli-latin-american-211306094.html)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  MercadoLibre (NasdaqGS: MELI) is drawing fresh attention as a Latin American wealth-creating stock through its integrated e-commerce and financial services...
- [MELI Jan 2027 1120.000 put (MELI270108P01120000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXgNIGYBe1q6cQq8M8DGTDXYc92cchSRofnuVm8Hb4FAhdaK0E7oBNV0yxMEHgWe74yfsFTpoccHZPqBTFXA3GYJnRovEnOs2DSIecAPep8GH4W1muo7vnSfHh9YUhhrgGJ7065K-Z5Yjm4zD1L7M&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest MELI Jan 2027 1120.000 put (MELI270108P01120000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1385.000 call (MELI261204C01385000) interactive stock chart](https://www.google.com/goto?url=CAESeQHEIkXXbVVWMrq37fsJQ3h3eepeQC5O8-C4v3jXZYGWFwF632dJwQXJNWWr0R_nMeEd-Lw6ZqEnBo3qksZraB8ceFICUD5BOyE76NSCZKBHfstToXEMBe7SidrHuO3LP_srgcWf1GZc-dYs15ihy0Y7no73L-EDEzc&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1385.000 call (MELI261204C01385000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 2200.000 call (MELI261224C02200000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXwm4KHGHZeLmGO3gJxlGD_ZbjbWcstNqXOJLejC7pOM7IgTAgU11qPsH3ZXtR-LBxkLluLU_cmAFjpw5A7hm04VqhTO4HQgDcDr3MONOAddWVTgSI91R52fWV60JfRMNnbDf55heCO922PF06xV8&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>Yahoo Finance UK, 22 hours ago</sub>  
  Find the latest MELI Dec 2026 2200.000 call (MELI261224C02200000) stock quote, history, news and other vital information to help you with your stock trading...
- [Five Below vs. MercadoLibre: Which Consumer Stock Is a Better Buy for 2027?](https://www.google.com/goto?url=CAESuQEBxCJF1xSJ5UQSgpXrEuL3a_rNL0TSOqcyktWFcYwrbx8D1oR-HdGm_rTR2PmX5dJUib01uCEAzEFC7gcxjJsjCbFew_xqqEYvEOTkPRLqeBjXWiLTuIl8sXydVd47gWRpt8Y78PzVHNbUXvbdBpg1JS4t03Fh-ZFZ1KkoqIJaudCBnW2j69-A8zxhQa2A0N1Lk51_byQuWAwUGfkb4kmQD8iGc8xlzCZ8y5oPWIIaCBTEldV_oAklLw&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>The Motley Fool, 9 minutes ago</sub>  
  Five Below (FIVE -2.80%) and MercadoLibre (MELI -1.74%) offer investors distinct ways to tap into consumer spending trends. Both companies have demonstrated...
- [MELI Mar 2027 1930.000 call (MELI270319C01930000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXH-1UotcBUKt999Azx6n79LAjDdQCJK7h1JrkPlG-yY4KXPtthKqK-ecEm8dZAFaEe8bv4sNNGV6aJ8XEuH_aCvs1L8VXwRbFSAxG9bRbxkn9KBKtCXaEk-ZIKLJm7G3-Od6PLXXt_kpKs7Q1el0&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  Find the latest MELI Mar 2027 1930.000 call (MELI270319C01930000) stock quote, history, news and other vital information to help you with your stock trading...
- [JournalArta](https://www.google.com/goto?url=CAESnQEBxCJF17pe1fX61GVhHvGsBOEt8YGXPNo4H0ct-u4u9CeLcl53Vfr2VcHQQlIzDNAbPj0LceaKrst15b7GCmYttYVtLOBjM_jAsZ8Ak_QJNJ3ypwdF6R6tBg6IC-atjNAKwj_hExqIDttN0jirG8L0nMEl0CDJ923k85VzcxZzqHHejM_bdzUh3Vbf9R4OucqUMlBdgvvzA2Q4LfcC&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>JournalArta, 14 hours ago</sub>  
  MercadoLibre shares closed at $1524.04, down 1.74%, as the stock lagged the S&P 500 and remained below its 50-day average. MercadoLibre's rebound may face…
- [Mercado Libre stock slips 1.74% to $1,524.04 below 50-day line](https://www.google.com/goto?url=CAESpQEBxCJF14Rcdz-r82WflgRXVV-4gBIBvLUecTQLdaTK25snYYXXnJRl8X1BAHjM5CIlQsFlHLGQsydq7EUvzJDlifjAq-FyoxdLdrzvwT1Gs4GLtNDvd5U0NoejMCXIdvXSeEfTYtoTLVUpIpBcmmiuYy3gWmPvv773slblSoXg0N5ZcBRvwzo0cv_GLeyXew3lpqqOhmJpBcRAaXbFqZ3zB1jXPm0&gsessionid=pwZIfgxCeO0CnggBz9ytNz6B8xb8tGSOueTCOBE3fLcAmib3gorYRA)  
  <sub>JournalArta, 6 hours ago</sub>  
  MercadoLibre (MELI) slipped 1.74% to $1524.04 on Dec. 2, trading 8.36% below its $1663.04 50-day average as margin pressures test its recovery.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 1,499.85 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 1,478.34 (+1.5%), 50d 1,657.05 (-9.5%), 200d 1,746.24 (-14.1%); 50d below 200d
Momentum: RSI(14) 44.6 | MACD -42.815 vs signal -64.329 (histogram 21.514)
Returns: 1d -1.6% | 5d +2.2% | 1m -9.8% | 3m -24.7%
52-week range: 1,355.00 - 2,295.00 (now 15.4% of the way up)
Volatility: ATR(14) 56.97 (3.8% of price) | annualised 20d 57.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 76.04B
Valuation: trailing P/E 40.23 | forward P/E 28.32 | P/B 9.27 | PEG n/a
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
Next earnings: 2027-02-25
```

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 8% | 2026-06-30 beat by 4% | 2026-03-31 missed by 7% | 2025-12-31 missed by 6%
```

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

<details><summary><b>What analysts and big funds say</b> — score +0.70</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,148.91 (+43.3% vs last close), range 1,600.00 - 2,700.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 3,535,594 shares
Distinct insiders: 1 buying, 0 selling
Open-market purchases — insiders spending their own money:
  - 2026-06-11 MELAMUD MARCELO (Officer): 124 shares, 200.00K
(4 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

_Not available today._

</details>

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Holding (NasdaqGS:ASML) After Micron Capex Buzz And The Valuation Debate](https://finance.yahoo.com/markets/stocks/articles/asml-holding-nasdaqgs-asml-micron-061154140.html)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  Why Micron's Spending Plans Matter For ASML Holding Conversation around Micron's future capital spending is rippling into ASML Holding (NasdaqGS:ASML).
- [ASML vs. Intel: Which Semiconductor Stock Is a Better Buy for 2027?](https://www.fool.com/coverage/better-buy/2026/12/02/asml-vs-intel-which-semiconductor-stock-is-a-better-buy-for-2027/)  
  <sub>The Motley Fool, 18 hours ago</sub>  
  ASML sells the only machines that make the world's most advanced chips, while Intel is betting its future on manufacturing for outside customers.
- [Is ASML Holding (NasdaqGS:ASML) Getting Too Rich On Cash Flow?](https://www.google.com/goto?url=CAESngEBxCJF11Vv-D8q99xflMEuTtM6WDjiTzWZP9XJVOqkEa5lCld1LTho-DrGhbtId_6X0yQbBGDSu62uoDj8o2T4jE7Nb1y0Yl3JPH_QwIhfRJ-GZS9GzoDXI7x-VaSBOIuWfST5PdhQWPUhD6Hbvk5CKmyg7fyvA2G7vw9P25GNiGVYLkAkVUJ-TVOTlsJA1yG7CXhU8vrqZf3Ky8UtgA&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  ASML Holding has given long term shareholders a powerful ride, yet the recent pullback raises a simple question for anyone looking at the stock today.
- [ASML Dec 2026 1865.000 put (ASML261204P01865000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXIk6JDWnIQh_3oZ3DzRG8mcT3-6QMANh1aT7BxDVe3gr7JH26eheeN9GtVw0zZ494E_QluMSBxTOUkz93T4PzuO6QDfne5pUNlTwzJX3Of12c0aKm02-3QmscD5ZJsyT4IhvI2ulAJjMHNwjIkg&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1865.000 put (ASML261204P01865000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1350.000 put (ASML261224P01350000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXmh094wiCFBFyivE5IW4NHw9seQFhhK3qihm2C6S_0KK9PyJ-w3po695xvR7esGm0RV0vnIpGc48U7mcOjGy3_4pFso0bS519wNg8E4rUi3vpvkL230Ps71iPEEwrI3m-2OVJGWJKMdFbPrS42g&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest ASML Dec 2026 1350.000 put (ASML261224P01350000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1105.000 put (ASML261204P01105000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXAl2A84LO9_XxC9vcWVXmyIxnpxzkj3OmhXkqzgNpx59a4YUpApP-syEtvOhOep6RpwCMDPW7jLG1sA5xH2YknVPK7d6VLcmLpg2_P2DF89sgOh1SB3Fip1a2ZjC5R5SCB1v0Ve4Vn-yChbE2s5_N7ykC-w&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1105.000 put (ASML261204P01105000), analyze all the data with a huge range of indicators.
- [ASML Apr 2027 1240.000 put (ASML270416P01240000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXA3Nm2hAhHAR7HxvEued-yZDysUXAT-z9ciyDTw5J4iwSqS7qR0g3z3wj3JNWW7Amv4_WV4UNtlXDw5T5FXGuEBFrKF9Xwk7qc-xstTj1bCkNRCkMNBBd-KUj8IGZRGhdAQL0l09ojIe--N4YYA&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest ASML Apr 2027 1240.000 put (ASML270416P01240000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 1155.000 put (ASML261204P01155000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXQSwg5nhc1FRfNP7rajppZ1CXtZGlNCuasNZ8W1YNah1YGJ9TceWixBT0xWXao6M_Lga-e0300cHx18JqwWQHwQ-AclYqcPbBQCLMCdROqw3F4wAKz8SBQmkmNz1wnCYqgaGvaV8RbWPOPiTnTyahWDvvPw&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Interactive chart for ASML Dec 2026 1155.000 put (ASML261204P01155000) – analyse all of the data with a huge range of indicators.
- [ASML Apr 2027 1220.000 call (ASML270416C01220000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXGu3VFwV6AZZ_ogSGZ7mDaRHZvZpgdyxIyDvMuMZpYKKXqnWT2_4lH5MCFFLH6KBqmmrl7Z69khtfCY-NRuNivFgbhQPUUdWWa_fM-OQkSxlDibageuX4a_rzgMtPBMq8e224gqYqXPJMXhUh8A&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest ASML Apr 2027 1220.000 call (ASML270416C01220000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Dec 2026 980.000 put (ASML261204P00980000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXFMoG1n98h9cJJNBKP6n0dLr9AVxPOUeTuIWF70GNd0lhMrS2PKtg1587RPo8Cf3p95RdCT20_BrX3nbgJ5Ch2j31fKXYen5D2pkq1sd5rBPnECL36jNi-LR_HFKRGRxOHewXsbtfFiYE9EwO1NUV8jnXpg&gsessionid=ttkLePdDL9zzHvfcwWCleOI3LWMPZ7YGG8apOGlQWcItnO6tAF7xMg)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 980.000 put (ASML261204P00980000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,346.29 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 1,389.60 (-3.1%), 50d 1,572.20 (-14.4%), 200d 1,597.81 (-15.7%); 50d below 200d
Momentum: RSI(14) 41.9 | MACD -70.678 vs signal -74.818 (histogram 4.141)
Returns: 1d +2.7% | 5d +3.3% | 1m -13.3% | 3m -18.2%
52-week range: 1,015.43 - 1,989.44 (now 34.0% of the way up)
Volatility: ATR(14) 64.56 (4.8% of price) | annualised 20d 69.6%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 518.90B
Valuation: trailing P/E 33.13 | forward P/E 21.24 | P/B 1,156.03 | PEG n/a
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
Price target: mean 2,068.94 (+53.7% vs last close), range 836.64 - 2,843.54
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

- [Caterpillar Inc. (CAT) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/CAT/)  
  <sub>Yahoo Finance Singapore, 4 hours ago</sub>  
  Caterpillar Inc. (CAT) · 8.42% · -4.48% · -35.57% · 2.32% · 0.63% · 197.86% · 36,439.83%. Key events. Baseline. Advanced chart. Loading chart for...
- [Caterpillar vs. Honeywell Technologies: Which Stock Is a Better Buy for 2027?](https://www.nasdaq.com/articles/caterpillar-vs-honeywell-technologies-which-stock-better-buy-2027)  
  <sub>Nasdaq, 29 minutes ago</sub>  
  Caterpillar leverages an massive independent dealer network to maintain its global leadership in heavy machinery and construction equipment.
- [Analysts Offer Insights on Industrial Goods Companies: Caterpillar (CAT), Textron (TXT) and Fluor (FLR)](https://www.google.com/goto?url=CAES8QEBxCJF1wJGp7Z1UL42kqmJVTTZzLvRCmFNX_fsWtXunizYpLTD-wKWQTCnTkZ2-SyhVIB94YS4AgfAEQDEYV5EhwSzwzH7ed5AD6Fp8W6SmWPzG4930JTBna2PUHRFGzbQRdObw9djgfbjOI9Say4RypZZxeQKC_DnrREh4CDgoffxYH_BRIRsK3x5bkChtvhPFeEaz_ZLNmZWOpGHVq-2jHf2uV55-qUGc9MiYYf5k8ZoymxhmHNLV7tWE-vQkoGTXmWGtLyUZziDq-ssI4EUutup9rmFOB8qbBG_vByQ7i7BXeNWfWkxQU2DF3P2r0HA&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Caterpillar Inc (CAT-N) from The Globe and Mail including charting and trades.
- [Here's How Much $100 Invested In Caterpillar 10 Years Ago Would Be Worth Today](https://www.google.com/goto?url=CAESsgEBxCJF15avVHFnM00foA0n8E_-nWm0ruiwgIfBV8xVw3J5V2EEQegRLu4lKDAyZGbmjeOKFvTcIzYCsfD7jYNW-scOsL82meNwoxJkxcPUc_c_NDn85w7Qt64LNikO4IlW3r8y-fil-13vhNbS5n9yfDbFCx1iiypHGByzr4mKvk7UNCQ-YWQjJ53X_TLDKpjqW5NxjbpfI6asll-QgmS0EkDMcuW5MABj_UDZ163pyYDt&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>Benzinga, 16 hours ago</sub>  
  Caterpillar (NYSE:CAT) has outperformed the market over the past 10 years by 7.14% on an annualized basis producing an average annual return of 19.93%.
- [AeroVironment Just Gained 15% in a Week. Is $100 the ‘Final Floor’ for AVAV Stock?](https://www.google.com/goto?url=CAESswEBxCJF10GgcYeLupZcnOQ5RtoYwpyffq-rUpz_Gcy-UzJQsB93kvhiAugpCXCeJA-cy_L9PWZSQQ_LmnpgkB6ffB-KKEi7iUk-VA-k3kkLFOm8ON-TTiOXsNIIfjNhsUEr4it-a96hkxPLnYXXDGYocQEKyaN3wgNjKKVticgcy7KL1nYnEA6Gwbko2f5eDWMRngaSizmBZ5OdvVPTCjzX1BWnKwwiBzjvp5RqpweJG5Uw_w&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>24/7 Wall St., 20 hours ago</sub>  
  A sharp bounce has lifted AeroVironment (NASDAQ:AVAV | AVAV Price Prediction) off its lows, and the open question is whether the stock has found a durable...
- [Is Red Cat Holdings (RCAT) Undervalued As Its Drone And Maritime Narrative Gains Attention?](https://www.google.com/goto?url=CAESnQEBxCJF1zAxIG4_1MnU87hdG9jh8h8DP1TYRMzzLDxg9xQk4Dqe_C9j3axkEpYncAuAoMp5YT6dpGml7z4rJddX9LSbQ0wxCyqJ6KXLVfwdyDvaLFyo-6x4rGiGz_1uoQ-5RnWLmE1xGe4yQVotaz8OJSXqLToKiswX_aS4VIBWWYTVS7dka-NCML6CCe9AccP1ZNxInimR7Beks3NB&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Recent trading in Red Cat Holdings (RCAT) has been volatile, with the stock up 8.6% on the day and 46.1% over the past week, yet down sharply over the past...
- [Could Caterpillar Actually Climb 69%? Or Is J.P. Morgan Totally Wrong?](https://www.google.com/goto?url=CAESlwEBxCJF1870WzQFL1nY9qFu-Ynlr5i-8IlEX-iGxk0nMl_5z3w8vIdjVw5LXIbyp2Kos6PZq4vmc-UPU9Q5WHTgBdjJyrNRadj45w8nH6ajJYU80RRussDD41L5QOvpeiEE3nrwjyTBvPkN5fAf8Sj199dlQeiSEjJ39-nv8cN1yGf0UIVZMn5PgvRDjVu37Ns798Rx4LQo&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>TIKR.com, 19 hours ago</sub>  
  J.P. Morgan kept its Overweight rating and $1,000 price target on Caterpillar on Dec. 1, 69% above that day's close, with the stock 45% below its 52-week...
- [Is Red Cat Holdings (RCAT) Trading At A Premium To Sales?](https://www.google.com/goto?url=CAESmQEBxCJF1w6ueUj2Oy1krU4FvvunwnBdszLEbLumefwwK6bNdU77zgRFwWn8JCMEHXOZirSwxAVFVrqX06kubkfXwUFq-LyhlQ4tuIk5r8Qf3ldtOCp7CyNnre0u-VnawD39fbBIDbQYZr1PXs3khcQIj2YeeEmCUEAXiZfQs1iuPkhLEfuuQaHpWm2WZ3d3nTQ4xmKn-g2u-mU&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Red Cat Holdings has seen its share price swing sharply in recent years, which naturally puts the focus on whether its current US$2.52 level lines up with...
- [CAT Dec 2026 520.000 put (CAT261218P00520000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdAHEIkXXdOmbel8i0clqZc-vcOUc5G0cmr0iCpIhyu-SdvnKWgYQ13n-kV6hYxe9FFWQXOZiGMNDmClwtFciusavRLXVQ1pDm5QBc075F_MrNhN1WL8FnT5INR_y10EyE1judn0NiAM5K-GTCRcFq0HKEnx7&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 520.000 put (CAT261218P00520000), analyze all the data with a huge range of indicators.
- [The Dow Posts a Seventh Straight Gain, Its Longest Run Since May 2025](https://www.google.com/goto?url=CAES1gEBxCJF1wkccF0vMadS831f61ady_sZ9AL37xw-iuFLJ-yQRi1tr1gd_Lafa47dXxK7nLyIaaEtYpJxfdZNnSwYrZyI8URSTjNvQ-B0ltPnkqj_MZ1p-BijMOp-xJNtqatEWliJg_WoxyBCVKH98ZkK1jD2gptTdmGcIDCi_VP0sLlzu3SimT5e25mjTCevy3qeCoYzZSF3GqUT_88b_9HLyF4gNrmksZGqhPLNvg3U3PpksFJuHbganRNP9uSVEdg8WyWrwndr9a82cF0GE0Ih_-2ByONy&gsessionid=bmbIkR4zGm-HEMmJEww3W84TyNp53wi4Z0DQTi43jAio767M-wGUaw)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Caterpillar Inc (CAT-N) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 593.14 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 569.27 (+4.2%), 50d 677.02 (-12.4%), 200d 796.56 (-25.5%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -25.696 vs signal -37.308 (histogram 11.612)
Returns: 1d +1.2% | 5d +9.1% | 1m -4.9% | 3m -25.9%
52-week range: 510.45 - 1,064.90 (now 14.9% of the way up)
Volatility: ATR(14) 25.84 (4.4% of price) | annualised 20d 58.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 271.49B
Valuation: trailing P/E 23.28 | forward P/E 18.45 | P/B 12.64 | PEG n/a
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
Price target: mean 807.26 (+36.1% vs last close), range 575.00 - 1,027.00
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

- [Elbit Systems Ltd. (ESLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 8.51% · -8.04% · -16.44% · 23.84% · 57.61% · 391.59% · 17,825.75%. Key Events. Baseline. Advanced Chart. Loading chart...
- [Elbit Systems Ltd. (ESLT) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 8.31% · -3.43% · -15.56% · 23.84% · 53.98% · 382.69% · 17,825.75%. Key events. Baseline. Advanced chart. Loading chart...
- [Elbit Systems stock forms Morocco holding with AL NASR](https://www.google.com/goto?url=CAESsAEBxCJF10mOxg7_lxI0GDmwU1wh1YM71M_XuREy_GMpNU_K4OsObBN-XVEhyEkMUtM9iFfQzUEj--0MWhxis1-JsP7PpI9K5tCvPDGbGXi--GBg9MFmTSn_D7aukCyRkCbe1v6dlNVvM6IU4FAQXxdAr2buAzdZhqbdFqVZe0HQxtCQkqV3GN_-KJ23gwnJpuatpASvzYrku1wPm3nt6Do2XIhrYdC4wFyqLDqNk7EiBw&gsessionid=N-u2mutPINEuI8hD1lvTuFP2lXIGD9Y2k40TAvht-eXssU4-cykEng)  
  <sub>AD HOC NEWS, 5 hours ago</sub>  
  Elbit Systems stock is in focus after the company formed a Moroccan holding with AL NASR. The partners will assess defense ventures across regional markets.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 723.58 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 695.95 (+4.0%), 50d 712.95 (+1.5%), 200d 785.60 (-7.9%); 50d below 200d
Momentum: RSI(14) 54.0 | MACD -5.365 vs signal -10.126 (histogram 4.761)
Returns: 1d +0.9% | 5d +9.3% | 1m -4.4% | 3m +3.2%
52-week range: 480.11 - 1,014.33 (now 45.6% of the way up)
Volatility: ATR(14) 23.45 (3.2% of price) | annualised 20d 55.4%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 33.92B
Valuation: trailing P/E 50.18 | forward P/E 35.52 | P/B 7.42 | PEG n/a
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
Price target: mean 837.33 (+15.7% vs last close), range 739.00 - 935.00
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

- [HDB Apr 2027 27.500 call (HDB270416C00027500) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/HDB270416C00027500/chart/)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Interactive Chart for HDB Apr 2027 27.500 call (HDB270416C00027500), analyze all the data with a huge range of indicators.
- [Earnings Calendar for:](https://finance.yahoo.com/calendar/earnings?from=2026-12-26&to=2027-01-24&day=2027-01-16)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Find earnings, economic, stock splits and IPO calendars to track upcoming financial events from Yahoo Finance.
- [HDB Financial Services Share Price Falls 2.89%; Analysis](https://www.google.com/goto?url=CAESjAEBxCJF13TBdnBAnoMuc6_EWJnhU9tNYrUf_H2VY0bYz6N1LQzImxjzZRw_S_rl6BSP2oAM2U7a8p1B8YXp2eYHu2ue4mtHydgIJTQpPHgLecZ-cNeuVK1xJdBNDzth1E_BouCeszYJXNOCHesLh35JM0g52MlZnBom5W2rLJQOveJ-SWF7y7V55uuuLw&gsessionid=XcovjL6_zlfdqRpSWvZSaacOTHH9p3E-AXwLVONM5atrMqMZZNahKg)  
  <sub>Univest, 8 hours ago</sub>  
  Why Investors Are Watching HDB Financial Services · HDB Financial Services Share Price is down 2.89% today, keeping the stock on the market watchlist. · The...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.20 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 26.84 (+5.1%), 50d 24.27 (+16.2%), 200d 25.05 (+12.6%); 50d below 200d
Momentum: RSI(14) 70.8 | MACD 1.278 vs signal 1.203 (histogram 0.075)
Returns: 1d -1.0% | 5d -0.5% | 1m +22.4% | 3m +21.2%
52-week range: 21.36 - 36.54 (now 45.1% of the way up)
Volatility: ATR(14) 0.65 (2.3% of price) | annualised 20d 24.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 145.11B
Valuation: trailing P/E 18.20 | forward P/E 20.37 | P/B 11.23 | PEG n/a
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
Price target: mean 31.05 (+10.1% vs last close), range 26.20 - 33.00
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

- [LLY261204P00985000 Interactive Stock Chart | LLY Dec 2026 985.000 put Stock](https://finance.yahoo.com/chart/LLY261204P00985000)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Eli Lilly's Neuroscience Portfolio Provides Growing Top-Line Support](https://www.zacks.com/stock/news/3039037/eli-lillys-neuroscience-portfolio-provides-growing-top-line-support)  
  <sub>Zacks Investment Research, 4 hours ago</sub>  
  LLY's neuroscience revenues rose around 35% year over year to $1.25B in the first nine months of 2026. Kisunla sales more than tripled to $484M in the first...
- [Management Raised the Bar For Eli Lilly Stock; Does The Chart Agree?](https://www.google.com/goto?url=CAESvAEBxCJF1z3h5eBUO2ku-yqQI11QxGsI6vtl8SP9EPFpn5oovYwrglUOqDnBwBtzmcvF0leTdad39E2wAeyR_8HgNGlA02XI-w73_6jdXQvzGIKphIPyh7WkgYAZrTmZHgifb0CPhGZnQtcaxSC4e_0rEuQA9o6ZwB-xJ1LXvr8OVzYGArp7nideVKKQ4JbivyWgjGkJGjUWOzhoCu3gjx5VTDijFHmtVgxp7WN8UTixlhMmVeVVk9hhSqNSnA&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>Trefis, 24 hours ago</sub>  
  For questions about this article or underlying research, email help@trefis.com.Eli Lilly (LLY) raised its 2026 sales forecast on October 29, and its shares...
- [Eli Lilly Stocks Rise 2.34% as UBS Lifts Target to $1,720](https://www.google.com/goto?url=CAESrgEBxCJF10IDHbZyBdL6HiDL0quajWG0s8cSqiWOo54dgzUxMuTtnME4R2xlZT-5nJh5YMopb2-oJ1sbk-nEMR_fL6UFOBf_fBc64Ji7KWFxM0Lk8T8sv1V8Q7TX7MUidS1wlPsXflBwjejkOlNW2IeDTcmIXM5Cdki_GWhZzhJzrOCwU65xihLy_1kzMAOpLc-d-eUDm8TPEMkbkEOxrzkjejqFRWBx2-N4YRKwqLM&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>TradingView, 21 hours ago</sub>  
  Eli Lilly NYSE:LLY shares rose 2.34% to $1409.10 at 9:55 a.m. ET on Wednesday, December 2, in regular trading, after UBS raised its price target to $1720...
- [Most and least shorted mid- to mega-cap healthcare stocks at the end of November](https://www.google.com/goto?url=CAESsAEBxCJF1_GPCgxCuPbibDQLCSWH1LN635KjchKdjcqhyq3DLIOCGXQtZCHi2lkLv5ENziGiQVh0hXqT70YZjzlDn6lRRHk9U_89GfgVZZbGkmEc_4QvLuy7oxiqgoMzRgJVdZwqyF9vhJB9vfRXaaDmERq4azL8yc8c2EbIcH5C9efxCyFICqmwN9xQs1W-FJzKBp2HHD5S9Glmo84mQ2GN1VTRf3j6HbX40fQYUvajxg&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Short interest data as of November 30, 2026, highlights deeply divided investor sentiment across the healthcare sector. Strong bearish bets remain heavily...
- [LLY261204P00750000 Interactive Stock Chart | LLY Dec 2026 750.000 put Stock](https://www.google.com/goto?url=CAESbQHEIkXXciaBHxsgSLMUvYyLE3E1zp3M-69MStgFfn6-sha-iHvfXg2f-ZPn2JmL38JpUgoFH4PB1nR2555GZxvZdXvyPITl2Wd4l2L6pAfpSJkCq6uQr8m29obsuuwoun8NSBLYMIOE7NMbYds&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Redwire vs. Rocket Lab: Which Space Infrastructure Is a Better Buy for 2027?](https://www.google.com/goto?url=CAES2wEBxCJF1w7R_WoBH6MEAfNQlCFZ9r0FIWlzBOGc17GegY8WAqqIjZKDGOyacbZn9h9NDzKkdfXFhLlJq4Vaky-X67zpTYeuwBUvt7jc_7vwmRd6h2beQKPW1VLOWdaYoYCqSXtOgXOx2qjMVwnRXgo4LEY9jJiBoCvamU7wp4cQf2Xb-1Hpc3VDbo3Km0Qi50NBsz3rHcFaO5N2Gb6rRqMXHF4xNTotZC_2C6BYLWygMdQAJNuPIZfXuG_2MSjDipkGPVLLSxl42OdrhoUc0ilnuvXEzxQjM4MpA3E&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>The Globe and Mail, 16 hours ago</sub>  
  Detailed price information for Eli Lilly and Company (LLY-N) from The Globe and Mail including charting and trades.
- [LLY moves higher as oversold conditions and upward momentum limit selling pressure](https://www.google.com/goto?url=CAESjAEBxCJF19Ts1U3ttMJFRuT3-TR2IWFFMDeu8lCYDEKnoxtkF2n5CHwdyN8xIWxHE1ZxT_hdlOaLk5nm1meRd787AS706AaCkTuqrtJgqFNpDgztZLFP_NZ6epT1DWSpQpIikxfVqAjt2W1EcrvBNTqbEc_bWritslWxCjvtPvkVMc3w9AhLOFwlt4dxwA&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>Traders Union, 22 hours ago</sub>  
  Eli Lilly stock rises 3.11% today to $1419.70, showing strength above key averages as volatility drives LLY price action.
- [LLY261204C01920000 Interactive Stock Chart | LLY Dec 2026 1920.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXXjq1fW4EYMr0NRobSmXVbmmDCRX25b41RuHbfy5W3DL65UxciL7EWBZZpsLi6Fw0KcyQ9dB-4e36o5wxOOVbRUAlrVB-GYe3j2rxR6ANEli5eTa2brlzJ5_LG1PxLZhTenYrmaVSKn30&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [AMGN Stock Jumps 38% in 6 Months: Time to Buy or Book Profits?](https://www.google.com/goto?url=CAESywEBxCJF15Bz8EjGl8FnyqiIlwgtwEGQzOco2pSFf63RvK4WPwlaSGNlMd8dvZxM_BQgepz1FooLhapHuj1kcvIAC9sT6X9mWbPmHlhq46Nm2ug6JS8AO3-PTQV53cJy6bp5wtEDP-xWgV6JbIYg-1Vc24k_-qSJgyKbYhQXp4bHy8-LnzvW2ZwApT9JFxeRVlXWyfiVJYyt2gKi0XmRK1z6yXluKB7dQ_xb4K7hkqPw8Xfl5i4sAPVBd7redTp-XX74x13Vm4fLBGoovA&gsessionid=x2AD3nevkh5XKTiDJNMMSYP-7D0sIsTzYoHfManQivuEkAqDYkenpw)  
  <sub>The Globe and Mail, 23 hours ago</sub>  
  Detailed price information for Eli Lilly and Company (LLY-N) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,399.00 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 1,396.84 (+0.2%), 50d 1,305.60 (+7.2%), 200d 1,132.20 (+23.6%); 50d above 200d
Momentum: RSI(14) 56.0 | MACD 20.828 vs signal 27.341 (histogram -6.513)
Returns: 1d -0.8% | 5d +0.5% | 1m -0.7% | 3m +20.6%
52-week range: 851.21 - 1,443.50 (now 92.5% of the way up)
Volatility: ATR(14) 40.17 (2.9% of price) | annualised 20d 30.6%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.25T
Valuation: trailing P/E 45.41 | forward P/E 27.39 | P/B 30.96 | PEG n/a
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
Price target: mean 1,482.65 (+6.0% vs last close), range 940.00 - 1,720.00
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

### Microsoft (MSFT) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?](https://www.investors.com/research/microsoft-msft-stock-buy-now-december-2026/)  
  <sub>Investor's Business Daily, 22 hours ago</sub>  
  Microsoft (MSFT) stock headed lower Wednesday, at risk of roundtripping recent gains after a broader tech sell-off in November.
- [Could Microsoft Stock Fall To $340 In A Year?](https://www.trefis.com/stock/msft/articles/630505/could-microsoft-stock-fall-to-340-in-a-year/2026-12-02)  
  <sub>Trefis, 24 hours ago</sub>  
  For questions about this article or underlying research, email help@trefis.com.Microsoft (MSFT) is pouring money into AI data centers and still can't build...
- [Microsoft Corporation (MSFT) Stock Forecasts](https://www.google.com/goto?url=CAESjQEBxCJF15LOLIFcFfm-TpkbxSFnA_Ec9R3eqTi0u6uL8Ta7fBPEp9l9yFoapOjM5huScQ47DkPX-P3rTFwPYCcYGDDjcGPSmt53HPgtVQ9wjaof4c_ATtFdOOxaYsnG8zJk0yvW4tEuUDyCrMfw9idRhf6BrqUHnLgeQvgOYwDG4O89bTBE7W68OiV1nO0&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Microsoft Analysis - Is MSFT Going Lower? - Microsoft (NASDAQ:MSFT)](https://www.google.com/goto?url=CAEStwEBxCJF12Worenw7DTb7paojo4nqTrgG1tg-NlGXMOaiVZlHQqETjFenJrCdDytQNKSn87AQaQ7zFfVb8aKuJEfOWuPZnlnZQlguNcNPdO0q9PTKXgztlgkd0eJbOzTVRtrzNy10ZGEaNveRiq7kW4X-x9CzWWHaUUAQpXSe-UQhrOjJISN5vwFLuwDADG5hnrZ1PlaR1Rzj_oSUb5jl4aejFG5cE_acSIZNB3nmo68ORg90vLl5r8&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>Benzinga, 22 hours ago</sub>  
  Trading in Microsoft Corporation (NASDAQ:MSFT) is quiet Wednesday. The shares are testing a support level. If this support breaks, they could head...
- [MSFT Tests $470 Support as Targets Signal 33% Upside](https://www.google.com/goto?url=CAESlgEBxCJF13sBjKgj9Hk3AcswRX01KPe0OcMl_B1rbe3NMnnH1HbgXN33EybuqHwQM62QqzmgtT_mxyPORbouch8XYCxMJYhzF6AtidhJT7Go0babRSYUk9XP6bffQSUaV7dMfj5bhnnYHaekP9Ee5ioVpoUN7L7OvhdC5lQO5fnqZFOvr_wTayLEJTtsBxEk3M_b5YZtFVg&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>TradingPedia, 4 hours ago</sub>  
  Brian McColl. Brian McColl is a fundamental and technical analysis expert and mentor. Brian has been a part of the Forex and stock markets for more than ten...
- [Chip, Chip, Hooray: 3 Reasons to Buy AMD in December](https://www.google.com/goto?url=CAESwgEBxCJF12OtqZr9c6-sdh328_KwMQMOCsTTlJArucP-KUdQzSuxEefdoiPtYwLODpYxwG-27r0Lmi8v2x3MbfveBSJ5qF8ZcPm4wdKBA-SjjSszUGsM91N2K2PWOcVU8aLPyFvShUlnt4nrOJELloZl1OMzMdErIoHDjvbo6V9ANNbnPXvhWHE9JUBvcUol3WUcZ7ndkRB-Fg4EO4WiRKFMCAGrKzVSamBh8mOinIcPaH5qkmV3tC4y1GheArua7TKI2Q&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>The Globe and Mail, 2 hours ago</sub>  
  Detailed price information for Microsoft Corp (MSFT-Q) from The Globe and Mail including charting and trades.
- [Microsoft announces quarterly dividend](https://www.google.com/goto?url=CAESjAEBxCJF10o_yYtGB2AfmgD7GAt5OsegJL2YSCSEndAGWr6nwy2YecD1EQMY0nCMXgtUAXtXP-HIs8YfgZuwdkBuBLQu_AbERaflQjlzPWDcOy0FQtFqd8ma5taiyoqA_cayPJ0zhu9LRs0-cnOmElm8kMVuSXpCln0Zkrk45gDpfrCXQKDZupYsTGW0fw&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>Quantisnow, 11 hours ago</sub>  
  REDMOND, Wash., Dec. 2, 2026 /PRNewswire/ -- Microsoft Corp. on Wednesday announced that its board of directors declared a quarterly dividend of $0.98 per.
- [Microsoft Stock Leads Large Cap Growth Picks As Rate Fears Return](https://www.google.com/goto?url=CAESvAEBxCJF1zoyF3LHfVavYAgFzO1ce-qtlDGaZDAs84rIxpc7WayVamNCdfnoxLwiMYVxvn0DZThb9jqNkqgyS8zaKjD6dVHI0I5gKoezWclclcgD7Bl5rjbajRqNOrCguBB-_u0B29OOq5aUYi4NsExejkGzOw6uZKPx2ZKS_GS_26CRfsQEC4Rba1GZ6Nk2MsWHIIEAqRDW9-RelcQjhfuzL0up1wu6BahFo9f_22xd1_djUIDbQoUOs_E3Mg&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>Simply Wall St, 17 hours ago</sub>  
  Bond yields in the U.S. and Europe are climbing, rate hikes are back in focus and yet large-cap growth equities are still capturing attention as investors...
- [MSFT Dec 2026 482.500 call (MSFT261202C00482500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXR7LbzFc82iJreEqOD_SMwjvl8UtXx5b3eer8dl7f9b_EaVqVyiiE8rGzgWzUSZUXdYZ9mRWRg0coEV5hEXckaIJyEBWlB8JwEvBiVjp_mxq13tP-MvIRdU6ShMAmbtaEKcS3gHjAoCPBg6Y4Nw&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest MSFT Dec 2026 482.500 call (MSFT261202C00482500) stock quote, history, news and other vital information to help you with your stock trading...
- [These Analysts Boost Their Forecasts On Snowflake Following Q3 Results](https://www.google.com/goto?url=CAESzQEBxCJF1ygTZqM-iWREVQ19QiNWcg8CxSMmlNyA9xlhhGNuXRyDU1-ccszgXjWE7dO2si-Lbr1NAbCCnJSmz36dcLcpPPdW7TdbpHr9ooCWXmNW4gCoQ0UWIqrNy3nildKMnBoAiGQfEg5b76i58EJLySxnn6iYErZ-Av87lIZgJi6qK8vqI4LIechI3aNBwu_Jy3yBortEE0gd5SW0B0p3nvZItkSN4d9MvDvcdE_MpWntIhpNyh8xkGAn22YdNKmXjwMkjPSxpGCltrB9&gsessionid=j9g8OCH5wTuFKxoBGTVkgukzrExvQ72p8iEw_yyI0wc7fThOoV7rog)  
  <sub>Benzinga, 2 hours ago</sub>  
  Snowflake beats Q3 revenue estimates but misses EPS; raises Q4 outlook, expands Microsoft AI partnership, names new CFO. Shares rise 5%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 467.83 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 505.33 (-7.4%), 50d 517.71 (-9.6%), 200d 446.86 (+4.7%); 50d above 200d
Momentum: RSI(14) 32.0 | MACD -12.831 vs signal -8.924 (histogram -3.908)
Returns: 1d -1.8% | 5d -4.5% | 1m -10.2% | 3m -8.3%
52-week range: 352.83 - 555.80 (now 56.7% of the way up)
Volatility: ATR(14) 15.25 (3.3% of price) | annualised 20d 26.0%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.47T
Valuation: trailing P/E 24.41 | forward P/E 19.33 | P/B 7.38 | PEG n/a
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.04 | short interest 0.9% of float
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
Price target: mean 636.18 (+36.0% vs last close), range 440.00 - 870.00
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

### Nvidia (NVDA) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [NVIDIA Corporation (NVDA) stock price, news, quote and history](https://au.finance.yahoo.com/quote/NVDA/)  
  <sub>Yahoo Finance Australia, 14 hours ago</sub>  
  NVIDIA Corporation (NVDA) · -2.36% · -24.91% · -31.91% · -18.65% · -16.39% · 372.27% · 346,688.60%. Key events. Baseline. Advanced chart. Loading...
- [Buy, Sell Or Hold Nvidia Stock At $152?](https://www.trefis.com/stock/nvda/articles/629552/buy-sell-or-hold-nvidia-stock-at-152/2026-12-03)  
  <sub>Trefis, 5 hours ago</sub>  
  Nvidia closed at $151.72 on Wednesday, Dec 2, down 3.2%, on the day its general counsel met House investigators. Chief executive Jensen Huang testifies in...
- [Prediction: A $5,000 Investment in Nvidia Made Now Will Be Worth This Much by the End of 2029](https://www.google.com/goto?url=CAESwgEBxCJF1040MbniNVsXoyVsTl26ZuC494Fgtx9Bz8FrTkF5T0OUo7NRzl7lfy8_0vHNcvTXNBgL6V0xInHMldrDXdXv0yxFqxGH9dQ7TROVJduCLDDRLcjtHQXVzn0-d9Lk-AIK_-lDOiwy8FGBUj1TzH_blyDXdbF7UMVQg_c9fwYb0rQBIIPGDPfgKuKllw_85yK-Kh5_IYjmv8Du7CFlxFNBV8H05NAfZkyairActfeaC9NqHZaJkz0JNnllldnE2A&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>The Motley Fool, 3 hours ago</sub>  
  It has been a wild ride for Nvidia (NVDA -3.00%) stock recently, following the controversial resignation and return of founder Jensen Huang as CEO.
- [Nvidia Is Down 35% From Its High. History Suggests a $5,000 Investment Made Now Will Be Worth This Much by 2027.](https://www.google.com/goto?url=CAEStAEBxCJF1_lZoQ83HsTkAo1L3DK3Fa-tbvGwdgz488S6lNCLFOq7h0IMcez-Rg5AzI_FItjys6lOhXf-BrP8RghCFAxCGff6aJIkPvkq3G_LnKADrsck6ismNedug4jAkYcrIo1XZPpzJKLo77NUlZTLyFdesID72AmTUkMyTNpzKgQK9CPpHX_OkRRq-Wc9RyTmkjReF0Hwt_JUocj3MCSaiDHuo0fRNzUKK0Mp8rRY1dsVseU&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>Nasdaq, 14 hours ago</sub>  
  Key PointsNvidia's stock has massive upside ahead if the market changes its outlook.
- [The Stock Market Has a New AI Threat It Can’t Ignore](https://www.google.com/goto?url=CAEShgEBxCJF1xuLO3kNSDYkAHPRoEcGZgNTdGjTDT1TwkEBAKGwElwXB9V3C6qdxxIXCokrTU3UhyZHBW1g9yPgWQTWbwlTocS9hz4l2ros3y1eYW0HcyPmtzTQflvojxLqhTR5GmSqa3xK9LtYtRgzKpa58w4LfqkFVOxG1icwdszU2QnIthF99A&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>Barron's, 2 hours ago</sub>  
  Encryption panic disrupts the stock market, and more things to know today.
- [Trump Is Serious About a U.S. Government Stake in Nvidia. Earnings Are Still Driving NVDA Stock for Now, Not Washington.](https://www.google.com/goto?url=CAES3AEBxCJF12gMxgYmcVywRp490izAVPyjWAAcsJy0PULmrYyHaaXTHD26WW1QdQ3QARNCLQyR-6Y0dyk8B4g7EVeMpgmna_lzHkaN0jap6kTH7Nej0aYLC5b0JFNy25f7PB1lU7a7q2YvFQQASBogHLw7cWy0M0boh68YkeKMovF2YgMI4D3eKECzRQxgArFjJt5EiWtfEbM8vVdkQebm0UU9TDNY2vkL5W8aH7NFz-QCDz3BnfLJhWHumKW3Jtg3Gb9TK_BYXHeWEwTwSBPuFR6rv5z4Hh8TZmtyCRwp&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>Barchart.com, 1 hour ago</sub>  
  Few stocks have had a month like Nvidia's (NVDA), the $3.68 trillion AI chip giant. Its CEO resigned, then came back. When Jensen Huang returned on Nov.
- [Nvidia Falls As Jensen Huang Makes Surprise Appearance At Event](https://www.google.com/goto?url=CAESnwEBxCJF17pPDv9_uNg0ydh4LMc9rKsARasCWQNZHw8aZlT8uqBr7sbCJcSNrWZF24i-khw4ucMfPGZ-XjXG6ZnzBlNOzr9TMMCE8Lhs3RYKxBJE1qQMtDbaMIIuDwfcAp68tO34mU3RjMnskymzeczx7NKe84jChD3HQLZdghlmi-W_A6ffbVFiJYeGO0fFYh56p-SPSdYsHYkWyGD7lVk&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>Investor's Business Daily, 17 hours ago</sub>  
  Nvidia stock fell as Chief Executive Jensen Huang made a surprise appearance at the GTC event in Washington D.C..
- [Nvidia: A U.S. Government Stake Could Be Next (NASDAQ:NVDA)](https://www.google.com/goto?url=CAESjgEBxCJF10MAF3C3jHC5VzvZLXjIEd8Wqf4Zss1wShggHsEybLxXrp1FTCH2yTvTIyniiPDZ3UKdxetLdROeA6XiDg79nwOCgmuuDGZZxtV4ky3sU_lfTkU9Iubwwwv9WtFOPHUMnP7DPEoQ74vlrZ71y8TDUJ3Nhc2ySeBA-XD4xbQY7R-i_rDA8bhMRR7y&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>Seeking Alpha, 27 minutes ago</sub>  
  Expect heightened volatility today as Nvidia Corporation CEO Jensen Huang testifies before the Senate Banking Committee in a high-stakes public hearing...
- [NVIDIA Falls 3% Ahead of Jensen Huang's Senate Hearing as Cathie Wood Trims Stake; Broadcom Holds Steady, AMD Little Changed](https://www.google.com/goto?url=CAES4AEBxCJF12Gwzz0-r_7vn_y99aGD0AGpefOnHQRvvVYcmW1vGXbcQhZU4sVOwqCUyjhZkLhiuPxmHmwJI66ovMKWYUXwlX0elWGrtasgP9zxzn4_fAg2urrfef84BuXA9o6kfXsaXOxAoxLLoNA9bGRzZ5klPoPinm4Hp3q0XJI5NCV1VmEpj9pSD9ELlXGTE4OQjEFrx1P_fTfBa8AW-fBMxQBGhY98RItoYx0ZJng2iX4j7pRG6IAJrS_y1Y8iCScJepNdsTj6LGEH3mtDfld1DjXZ3iSCG-SP_vF8--xzjw&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>24/7 Wall St., 30 minutes ago</sub>  
  NVIDIA slid 3% to $148 ahead of Jensen Huang's Senate testimony, while AMD edged up, pointing to Washington risk rather than sector weakness.
- [Nvidia AI Supply Chain Hits Wall, Server Shipments Grind To a Halt](https://www.google.com/goto?url=CAESlwEBxCJF10LWMkHGTWVPByLTXxRGYMiZ1kYjRt2-uqZJUeZ8Xi819go5jiko93sk12hJAQtUmLt2oEeFCkj8y4WO7AnVowwSy-fPlvyT7RXBOpoUD6FLZ5SiFVkYCmchVEbMuaViYsd7K2dCnYHXevTI-o_wTsfQVmv-Fg-mmCoNyADRn0saZPPLeL7bygupYpKFY_DDmiVz&gsessionid=p-IKyWaZ21NL2S5FbgVyLsAzQfmWtF6kVPHcH0Tz5lhmoG5b1E2HIA)  
  <sub>Benzinga, 26 minutes ago</sub>  
  Nvidia Corp. (NASDAQ:NVDA) has ordered its server suppliers and manufacturing partners to stop all server shipments immediately, according to Nikkei Asia...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 149.07 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 159.14 (-6.3%), 50d 196.40 (-24.1%), 200d 202.01 (-26.2%); 50d below 200d
Momentum: RSI(14) 38.6 | MACD -13.340 vs signal -14.982 (histogram 1.642)
Returns: 1d -1.7% | 5d -0.2% | 1m -27.9% | 3m -34.7%
52-week range: 125.53 - 239.24 (now 20.7% of the way up)
Volatility: ATR(14) 11.32 (7.6% of price) | annualised 20d 138.3%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.60T
Valuation: trailing P/E 16.00 | forward P/E 8.97 | P/B 13.46 | PEG n/a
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
Price target: mean 239.11 (+60.4% vs last close), range 130.00 - 369.00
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

- [NVO Stock Set To Test This Key Resistance For First Time In 3 Months – Here’s What Investors Are Watching](https://www.tradingview.com/news/stocktwits:184b538d0094b:0-nvo-stock-set-to-test-this-key-resistance-for-first-time-in-3-months-here-s-what-investors-are-watching/)  
  <sub>TradingView, 3 hours ago</sub>  
  Shares of Novo Nordisk (NVO) climbed nearly 4% in pre-market trading on Thursday, as investors cheered two positive developments concerning the...
- [Novo plans to bring a stronger Ozempic pill to pharmacies in January](https://www.stocktitan.net/articles/ozempic-pill-25-mg-fda-approval-lilly-foundayo-comparison-2026)  
  <sub>Stock Titan, 3 hours ago</sub>  
  FDA approves the 25 mg Ozempic pill for type 2 diabetes: what it adds over 9 mg, side effects, the planned January launch and how it compares with Lilly's.
- [NVO Dec 2026 25.000 put (NVO261204P00025000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXm4JbsYCTMKYg34SkQQSjBoqWFQ46cBOHh60J4RcFErDIZcrmLKwVrA5p6o4H7iXViGb2gg4R4BaQ_rNZqpuYLcsvCWsyG6WvuDbEecOwwQLhUx-oEfjEDuiwGahApON3ZEtFqDDTKUaKwuDt&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  Find the latest NVO Dec 2026 25.000 put (NVO261204P00025000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 46.000 put (NVO261204P00046000) Stock Historical Prices & Data - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXQSkvx3cVRVEG3YqmsdH3LTAle5v5Id5K6Qdm9BKtnmx-JGqo0NLKCVZru_gCpyrD61MYG5-dovGRPFzsbUTmpq3Yzwn0YD6GAP35KhrE6l3Bq-N8bEcId1fW2nwyeFc4YSQ5hXuOzD9zQFLjqUJykfgzLe0&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>Yahoo! Finance Canada, 21 hours ago</sub>  
  Discover historical prices for NVO261204P00046000 stock on Yahoo Finance. View daily, weekly or monthly format back to when NVO Dec 2026 46.000 put stock...
- [Novo Nordisk (NVO) Expands Boston Presence With $250 Mln Research Facility; Launches Novo Horizon](https://www.google.com/goto?url=CAESswEBxCJF1wZ0OkQkWMRqjJvLHY9BLA1_xpxofKxhEbL-L1jmgUaEXGQ-yABPgihhNh9EQ0aSiFgaZ5PRAl02zxyX888cXBkc0KexidRJRFiY7Mb0Mmcs8ngGDirwivl0dL8CNL5P-gGh8sa1EVN8gINPshQafhMCF2r_Y1VYmidBBch-02q9KPd6QYzMmXpokuQu7UZ4-Yl9zGiqFtVkX55ntB6LC_sNkqX4M4XgkjKp-7iPhQ&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>Nasdaq, 7 hours ago</sub>  
  (RTTNews) - Novo Nordisk A/S (NVO) announced the opening of a new $250 million Research & Development facility in Waltham, Massachusetts, to accelerate...
- [Novo Nordisk gets FDA nod for 25 mg Ozempic oral dose (NVO:NYSE)](https://www.google.com/goto?url=CAESlgEBxCJF1-vP2AxLqMLJ1JzhNChDw9EPYEa9jX87jL1I7OZ8GgJclmfbsJKiphZJhyowsKvry5HIAqKBpcZtSFu6wmkv-mAtZUGTI9e1QJgiyWsyFp1qPRX1Fk1nwNLrGUXh6gujPDoQjCigJbP8V8o0-8kHJ_5EzG0sBGhf2sD3nnNZYmg9X13VBNWJtUQSHr8WkHRirmQ&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  Danish drugmaker Novo Nordisk (NVO) Wednesday said that the U.S. Food and Drug Administration (FDA) has approved Ozempic (semaglutide) tablets 25 mg for use...
- [Novo Nordisk Expands Diabetes Portfolio With Highest-Dose Ozempic Pill](https://www.google.com/goto?url=CAESsgEBxCJF18_XVr3GSi15m95JYdJSqjF5wRPVeEhKWGRxxv1vcDJN-Ca22g2qlQXhEYwMAQOpmuv-6FMT2q5eyymPF3gGdz1PlnftnSHuUeQcTDjYsZBS_OHgiw3Z4FS5IiZY4Vv2j7ejPZ99GcZCMTr4DICZBpA2BdD8kkQqZDrQxkYFXHTKXYBfuc4Jjy3e8i5QeKKqOUZP37g8Y67FHcFCIebxwBoS-Em9t8XpsvJkHZ_R&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>Benzinga, 4 hours ago</sub>  
  Novo Nordisk A/S (NYSE:NVO) on Wednesday secured U.S. Food and Drug Administration approval for its 25 mg Ozempic (semaglutide) tablets, expanding oral...
- [AbbVie vs. Novo Nordisk: Which Pharmaceutical Stock Is a Better Buy for 2027?](https://www.google.com/goto?url=CAES2gEBxCJF19iJDqEiqwWG1pG2Rl0Pgr4bjAj7bytaFOEQSBNKozk5PLiFLBbgyNCqA909UBcox38diRUIyb_qGTgeSpxG5f_h3yPwzl_c8nESTWgCPHYZgamNmpufFBx4Kw9isUaBk-VQOIhoWj5ZAuSxF68A0C0JVWUeZQ-47zwmslKj587_pwcieZyoT-FWUHzm_cTByVcTycGELqtW6bmyXeawqVtXllJ1HZbikbY8eLg8QNY94Gnm4QxOgctFYZr5mz40pnlUZ201-B_f7yownHPfB2vAi1b3AA&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>The Globe and Mail, 22 hours ago</sub>  
  Detailed price information for Novo Nordisk A/S ADR (NVO-N) from The Globe and Mail including charting and trades.
- [Good News For Novo Nordisk Stock Investors](https://www.google.com/goto?url=CAESoQEBxCJF1y1sJTW6xli0yRGA0hVgrtkMST6ynP7cYe8UDiJRP5VPa_5efXbojPQLcC4yoZ_LcNDNUrs_RxYou-9ZyJMvLeNO3A4Wz_CeFyIRR6DgmqKAA5E8RJSJUxddyAzCB8uwMtH6pL3CsgfJRdg2cTXwrRbYuAjR46ZQ1uriOSsBEWR4FwgyB3h6nWELeEIXt-jDvP3df2aiS0qoOMvu-g&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>TradingView, 3 hours ago</sub>  
  Novo Nordisk NYSE:NVO has won U.S. regulatory clearance for a stronger version of its Ozempic pill, according to a Wednesday press release.
- [Novo Nordisk just got a major FDA win. The Ozempic pill could get even bigger](https://www.google.com/goto?url=CAESyAEBxCJF1waTxWbdob0ai2msE11UrqEl3Wut9M320-2rF-7wt-VvjGqbkrTJyxj3wSf1OYrL_U90aJHgJ5xi2Z2FFIBbKP1iI_6X3Q6xoB3DrLXRI8nup9U130vgmlIaSXP5_zDSnRQMvPkhcrE6Zw5dfvelAY2wCJC6HSatEX3_Zfy9VeSjSa4FigKEmZN6YCl_H6fhjPyt5QUDGeSHDz2vE-M85vrZ2873mgrtcgKMMRlrSAvt3fJk5I5jq-yNAcCam5xfy9Ezhw&gsessionid=9ibPgASkzc3bEcPTfmy0gYuuhsC0-YJq4OfkkWPkAoVDsvoBXGYlpg)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Novo Nordisk (NVO) just landed another important FDA win in its increasingly high-stakes fight to reclaim ground in the booming weight-loss and diabetes...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.80 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 40.54 (+3.1%), 50d 39.49 (+5.9%), 200d 42.55 (-1.8%); 50d below 200d
Momentum: RSI(14) 58.4 | MACD 0.308 vs signal 0.156 (histogram 0.152)
Returns: 1d +1.4% | 5d +2.0% | 1m +4.0% | 3m -12.0%
52-week range: 35.29 - 63.98 (now 22.7% of the way up)
Volatility: ATR(14) 1.08 (2.6% of price) | annualised 20d 34.4%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 184.13B
Valuation: trailing P/E 10.53 | forward P/E 11.90 | P/B 5.63 | PEG n/a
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
Price target: mean 44.51 (+6.5% vs last close), range 38.80 - 63.05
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

- [NBA Fantasy: Stock risers in points leagues](https://www.nba.com/news/nba-fantasy-stock-risers-in-points-leagues)  
  <sub>NBA.com, 17 hours ago</sub>  
  Which players have increased in value in fantasy basketball points leagues through the first seven weeks of the NBA season.
- [25 S&P 500 Stocks Just Made New 52-Week Highs](https://www.trefis.com/stock/spy/articles/630846/25-sp-500-stocks-just-made-new-52-week-highs/2026-12-03)  
  <sub>Trefis, 6 hours ago</sub>  
  As of Wednesday, December 2, there are 25 S&P 500 stocks trading at their 52-week highs.Procter & Gamble (PG), with a market value of about $405.1 billion,...
- [Procter & Gamble (NYSE:PG) Stock Unloaded by Rep. William R. Keating](https://www.google.com/goto?url=CAESuAEBxCJF1zFLP8afAaAvM5cfwVNyNNJUKP_1GLQ6zqvWn5DYR0ofB7ufCzgzAgl6MKOx0lUd1TU7KtY0il9F64tSxysGRbvSsHYOVvpfVw5bL7yVN7QBr7NERtJX3Oucz8s7skXauLNSd0USegs2MTD29ltpvgWyJ5J39ecqRagAhonZgO5l9uzfBaulzZZ_O8Hi4cKaoyuaJhRPhkNJZKw8g9hkkEr0iI5GFuy37aYpAtUnl0MW64-H&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>MarketBeat, 8 hours ago</sub>  
  Representative William R. Keating (Democratic-Massachusetts) recently sold shares of Procter & Gamble Company (The) (NYSE:PG).
- [If I Could Only Buy 1 Dividend ETF And 1 Dividend Stock](https://www.google.com/goto?url=CAESlwEBxCJF1ynbNG1ePsU7LjDjxOgcnMPZVJXPLXa-EGb90ZLY08v8Y989tXbQwOk5m9vPFcutQhfHpuV4k5vK9oHL6nz5HrY1mzLGTYK1EPCXZ-Lxwgln_ZsCffEcZLy5K9w172rLZjtzFocRC8vAYn-GeQBUaJyJqVdGoLy9JyWqiFPgmWeFmV1ACeSnGjkZGqUkuLxyloTY&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  The bull case for a one-ETF, one-stock dividend portfolio: a dividend ETF and stock could combine diversification with dividend growth, despite risks.
- [PG Dec 2026 110.000 call (PG261204C00110000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScAHEIkXXsWNTNcTQ6eMZ6I3KpqT4fvt1cNJWPicMi7-U5DjV-KUZuHbFcH4FuM2SRnKSfwL0XCSPKnl11uAEJ0vaSlvpjZ6qgNdDXgvM5RYNm18v06jk-bs0QimCUUyd3syX4WntecukdTIXBE1GhCg&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>Yahoo Finance Australia, 12 hours ago</sub>  
  Find the latest PG Dec 2026 110.000 call (PG261204C00110000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Rep. David Taylor Sells Procter & Gamble Stake Again, Selling Up To $15,000 Of PG](https://www.google.com/goto?url=CAESvQEBxCJF19R0vieUvIpUJ3X6V7Q94LQ4nEvQC2Tg6l0TzgteldXLIgU__HT_NBQ_Oy3Df9HklpKlsse7OAez_uo1INppmFEOpnlBdw1cHrdnJv0ALd7CGOc7vWCZeJlnQIvo1VdgnI4i4ujAEGwSakzLE5pZhNXrzEBUDEp-b7An0z5Lz-k1GNgcAegV00IyCcLI_lUELQAagjH4h7FEq3LNBa6ghi2JMgwAwrzuW_seW1Jkbc_L3XlU1FoEg_s&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>Benzinga, 21 hours ago</sub>  
  Rep. David Taylor, R-Ohio, sold $1001 – $15000 of Procter & Gamble Co. (NYSE:PG) on Nov. 24. The disclosure was filed Sunday, with a five-day reporting lag.
- [17 Large Cap Stocks Just Made New 52-Week Highs](https://www.google.com/goto?url=CAESqAEBxCJF12lPzrUPg8KBSthO8sGGwC11qZOAHHvmZ0tBzSRhC8ueqsHyJQXmM4z0fja3NtT2ftMjLIhmZwraLDAVPZVIcUny2asD8BOnWE-WF9UplLzVGoZ7SoAUaz3ldEXHRDc92t56WDQ9wGvNxee1jWs029-2kUoG7BpG1R4y8DMBm96CbBMRcBTq40W091rf5T-OmqIKa-gzz6VcqImBKftvH5-K9PY&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>Trefis, 6 hours ago</sub>  
  As of Wednesday, December 2, there are 17 Large Cap US and Canada-listed stocks in the Trefis coverage universe trading at their 52-week highs.
- [S&P 500 Most Active Stocks on Dec. 2: Ford Falls While PG&E, AT&T, and Norwegian Cruise Line Rise](https://www.google.com/goto?url=CAESyQEBxCJF1xi28_D-bgs53bPGsAEd6ll5fzHng5uYujXdVFZk3nMKLiccZP6meNlqXWgPRkKJO-SZzrtYr8bMjaij3m2kJcHCLxzcsAXniIDhk3A-6k4dkFrlWU8QdEKbjoNUOKiMLMwS0Opz26zSrqmuw4O84jo6eCSeUBU3UUjDBvZlfGY3cxQ-LofyKsYnQqE4tvNSb5KY-OvyyCmKvpfM6nsftJNSrMuaW8OPFKEik4XGCeQODjPTIKFB0HBGUlfQmNLlhhJVlHc&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>ChartMill, 20 hours ago</sub>  
  On Dec. 2, the S&P 500 names below drew the heaviest trading volume, with Ford posting the steepest decline among the group while PG&E, AT&T, and Norwegian...
- [3 Dividend Stocks to Gift Yourself This Holiday Season and Hold Forever](https://www.google.com/goto?url=CAES1gEBxCJF1zlbR7fZMU5itXbP875EEvikJ5Z6tqN1so1Xribuzwz-RtxAzoWINFRtxxOISvqbL5WUrLRTJ3Ho7tumVaZex6U26Q52ODJmUukA0fRF7k5JE4iZCJvkD1kfweLb-DwG5AG82cKB9-_rvm7QflUoGbIjotueV1B1aAekeU4GoFIPXmhq-_dRKO2eQPnZ-NReV4yh6riJXj5eQUu73Zf29_TsEjdHSsh0_KhCjH1IOq6OclkalEG4-WaU5lbV9ef86HPCxzkHt7sjgHiazYwn4bWd&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>The Globe and Mail, 20 hours ago</sub>  
  Detailed price information for Procter & Gamble (PG-N) from The Globe and Mail including charting and trades.
- [Procter & Gamble (NYSE:PG): Congressional Disclosure Puts Stock in Focus](https://www.google.com/goto?url=CAESqQEBxCJF13yNGZw-qtP43T6Y3BVhUSV4RcFTn7jyWVH3UMBe0Csi1AHYUnv7i2teuOoJULvS0jf_HiKWJlsBk2IRWn0pkwgjiK_sI3J1sefwR_YGnbaLLNIOqCeFEDCjojyWHmmQLNNnPkUOm_Cfs7iP1DWJZ_JxppTlXfJEXQ82YRule4uNqxIiMC5behB9yR_FPvfn1duTA96YanpG8_wpwnp9t-7xYNoT&gsessionid=uldTYN0O5DM5-flA0B_2B_Mn3cNT-Wer0s25n7Y3dL4msP9QdodNLw)  
  <sub>Kalkine Media, 7 hours ago</sub>  
  Procter & Gamble's congressional disclosure and quarterly results bring attention to its consumer brands, global operations, dividend distributions and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 173.33 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 170.40 (+1.7%), 50d 160.95 (+7.7%), 200d 150.80 (+14.9%); 50d above 200d
Momentum: RSI(14) 63.7 | MACD 3.420 vs signal 3.666 (histogram -0.246)
Returns: 1d -0.6% | 5d +0.1% | 1m +7.0% | 3m +18.0%
52-week range: 138.04 - 174.32 (now 97.3% of the way up)
Volatility: ATR(14) 2.76 (1.6% of price) | annualised 20d 15.6%
Volume: 0.24x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 401.74B
Valuation: trailing P/E 25.91 | forward P/E 23.33 | P/B 7.39 | PEG n/a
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
Price target: mean 177.26 (+2.3% vs last close), range 151.00 - 197.00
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

- [Royal Bank of Canada stock drops as FQ4 earnings fall sequentially, capital markets hit revenue](https://seekingalpha.com/news/4679088-royal-bank-of-canada-stock-drops-as-fq4-earnings-fall-sequentially-capital-markets-hit-revenue)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Royal Bank of Canada (RY) was trading lower after the company's fiscal fourth-quarter earnings reported sequential declines, while Capital Markets hit...
- [Royal Bank (RY) Q4 Earnings Beat Estimates](https://finance.yahoo.com/markets/stocks/articles/royal-bank-ry-q4-earnings-112002439.html)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Royal Bank (RY) delivered earnings and revenue surprises of +0.34% and -1.29%, respectively, for the quarter ended October 2026. Do the numbers hold clues...
- [RBC quarterly profit jumps on lower loan loss funds](https://www.google.com/goto?url=CAESmAEBxCJF1z3hbOvKH-NVIb7wUZvWbXl3jPoIPbnqMzcCUlr_RlediTJZAptQn2mJd84aBC_CD5GPV0ShwRKqm2P4ANlQ33P80QUYkQ0BVzHRBPQ3YqW6Ja23nxn5FYaXRKTsWkfXF0GVEHcsGXWXRMgrH11l_qia-68P_dZKcsJQFQJ1EBlFDOH5zT4Nr0o7zGh_iQv9NgR1aw&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>Reuters, 4 hours ago</sub>  
  Royal Bank of Canada reported a jump in ​fourth-quarter profit on Thursday as ‌it set aside lesser rainy day funds to cover for potentially souring ​loans.
- [RY: Revenue grew 8.4% and net income 13.4%, despite rising impaired loans and uncertainty](https://www.google.com/goto?url=CAES5AEBxCJF1-IzEke9TOyLeUj0yCpMzX522ZUymwzSb9FxI4qlAIlfqZoCAqJH7iRpfQTejKfE9xcK-9LyMGp0fLYD-VNrnpp_iwb0aSHQnj8GP90i-IPpsSoNmWTnrww56qjfWWcZdpLaMR_iwshauWSb5-r_QWxJUH56zMvYGXRNQEgnFlv6yu9z-sJSPzqN5pdgPagNHdVTTAdjKm1K9Zwq8yZcAuikpPQYR0ofl6GFXMxN5WG88jCR5OLiDQZ-EiZZt2TMjZ6l0ypdu6rFiaQVXvyMBJ1H5DZqs2bOwolI6Uv-_oM&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>TradingView, 4 hours ago</sub>  
  FY2026 net income rose 13.4% to $23.1B as revenue grew 8.4% to $72.2B, with broad segment gains and $16B returned to shareholders. Impaired loans increased...
- [Royal Bank Of Canada (TSX:RY) Expands In Australia With Asset Management Acquisition](https://www.google.com/goto?url=CAESlAEBxCJF1yPLEtjcC2czfWIrStwwBb0fpQ-e2m5Ut9YDsZ7FgE_kVHiWdCRC5aFlAssxyT-ht4B0tQbmaUX-PgO2OJQWRZNSKwA-qVhbE04Nycx2i_igWRepKyH-nMqLlRT13zcqODwJpxQFK2MjQZ5lAcwPLkG-i1GPu7hruvBlm6jE6yh83PSyFKz09wYpO9LeEWPQ&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Royal Bank of Canada (TSX:RY) agreed to acquire Australian asset manager Yarra Capital Management to expand its funds business in Australia.
- [Royal Bank Of Canada (TSX:RY) Posts Strong Earnings, Is The Stock Still Cheap?](https://www.google.com/goto?url=CAESxgEBxCJF18nWZc3zI1Wf5jBZkaSKETi2oPYCMBR5NgERBs3ctpzVYLWSDisCEPdd47B2k9au1zSl5yAioi9_sdBDssCTb-3CZGY5nI751tj3GHMXLJ705tIigWfLKImIUKww0Wqcg2wg_z95K4CizWbXWKrRxmenMmyxyZasQvACMgF9GATrKHOCCdqVRFNX-sfZ1dVtB7r53xgp2zCupdJb4wkIAKP1IHxFfBQAURJxZxFikyLM06mLitcyz7L5DtBKQ4KWd6M&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>Simply Wall St, 29 minutes ago</sub>  
  Royal Bank of Canada (TSX:RY) has put fresh numbers on the table, with fourth quarter 2026 results showing net income of CA$5783 million and diluted...
- [Earnings Flash (RY) Royal Bank of Canada Posts Fiscal Q4 Revenue CA$18.25B, vs. FactSet Est of CA$18.46B](https://www.google.com/goto?url=CAES0QEBxCJF1xAoJlu2KZ9Xj9irblYqhfHzpLpFQCjmYILbnpfjiMeOPnCUHd8NmrUVqlrIzoQW-ZZhr21PlqPfjsS1apzwP85Cs3VrbglHTsJj1_pXH5JwAwpSwS0mRKvHV930FYzWSQzdXk-ayQQb5U0s4v78QeC9pdrRb6XPlGvssEInkXC0h9casJL81MTgZM-1yeYACudcdVgzyf8znIqsMAcoZf8G8MWfuvFKVhLub8RbqjsMELKpY3e2bFsv1tCWKYU8Qk4nX3iVCKvCwOYuhg&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>www.marketscreener.com, 4 hours ago</sub>  
  December 03, 2026 at 06:09 am EST - MarketScreener.
- [RY: SEC Form 6-K filed by Royal Bank Of Canada](https://www.google.com/goto?url=CAESkAEBxCJF17RUsGI7b5Y4pQtKM9dCg9UMPH1eln0ooYEZECxMD9I3sokfBonEmklQuOLJxmdgDLwkSvAs_zKoJXC_5WpLo1eP59XeiRq1G8iZLjOeZ4DOwa0LTdHK8mUPoiJ5AENvJ28GcqcRTtBSoXiz2PhUwpQ84thzDjPfLIfMLz1rqiJUjOv3ReaLi6PflZY&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>Quantisnow, 3 hours ago</sub>  
  RY: SEC Form 6-K filed by Royal Bank Of Canada. Royal Bank Of Canada (RY) filed it with the SEC on Dec 3, 2026. Real-time RY news, filings and analyst...
- [ROYAL BANK OF CANADA Current Report (Foreign Issuer)](https://www.google.com/goto?url=CAESrQEBxCJF1zO1y7p_lxzSqnQ-NCM_kjzzFXYgWK8hu52DNIwuXzmTfFTZ6BTsgVua00vxyv1TTQ5Dg_1mhsRTG-zDnSP29zxy-EBh7xfL-9dDF3d_795uIzxJ65Z-xvqcA2k2lGMu2fAUfC1dARNfhdCigSMyrpqoMD9A-09YvjD6zxxZcpyEOiSKqU1BpfEQAZG0XIfeAML6nmwX1rqO8BausLJZ3SpXGM-IjQQReQ&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>Stock Titan, 3 hours ago</sub>  
  ROYAL BANK OF CANADA Current Report (Foreign Issuer). This Form 6-K for RY was filed with the SEC on Dec 3, 2026, and you can read the full text on Stock...
- [RY: FY26 net income rose 13%, with $16B returned to shareholders](https://www.google.com/goto?url=CAESywEBxCJF14H-1KY9oFUndifqcoCci03HV0vnCL3s1KdUEOM2ku5A_AyUk8LxzqUZiMvHqP_gyiYpvoOZO-_wQRDVC_dOCJ6q9Uk3_VFeh1x3Pay3zLniEOFl7vLkGgJGNEUhMaGAeL6Yy8wD-lQJhOO6lmcmdjrkHGGzrTMGfpni6C8DQrSflmgHtMRRfuyWJ3m-pzL77n-WUJwVnFzhZasKVeZ2uFmkcKY8Xm2swrzRJ0fsvyREFKJOxSWgV6sHidF-1k6ZEgoox6NsQA&gsessionid=DBpNZNzvAWJFC2wc23OPvnCyKbtuujLdg_rGyYa8hPWvGEUm9c3NkQ)  
  <sub>TradingView, 3 hours ago</sub>  
  FY26 net income rose 13% to $23.1B, with adjusted net income up 12%. Earnings grew across four of five segments, and $16B was returned to shareholders.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 186.29 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 194.06 (-4.0%), 50d 196.99 (-5.4%), 200d 192.21 (-3.1%); 50d above 200d
Momentum: RSI(14) 37.2 | MACD -3.837 vs signal -3.175 (histogram -0.662)
Returns: 1d -1.1% | 5d -1.7% | 1m -8.5% | 3m -12.2%
52-week range: 156.68 - 217.87 (now 48.4% of the way up)
Volatility: ATR(14) 3.97 (2.1% of price) | annualised 20d 23.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 257.91B
Valuation: trailing P/E 16.28 | forward P/E 14.62 | P/B 2.70 | PEG n/a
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
Consensus: buy (mean 2.21 on a 1=strong buy to 5=strong sell scale, 2 analysts)
Ratings: 4 strong buy, 4 buy, 5 hold, 0 sell, 1 strong sell
Price target: mean 203.56 (+9.3% vs last close), range 182.41 - 224.71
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

- [TEVA Dec 2026 51.000 call (TEVA261204C00051000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/TEVA261204C00051000/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest TEVA Dec 2026 51.000 call (TEVA261204C00051000) stock quote, history, news and other vital information to help you with your stock trading...
- [Is Teva Pharmaceutical Industries (TEVA) Undervalued As Pipeline Progress And Launch Plans Draw Focus?](https://simplywall.st/stocks/us/pharmaceuticals-biotech/nyse-teva/teva-pharmaceutical-industries/news/is-teva-pharmaceutical-industries-teva-undervalued-as-pipeli/amp)  
  <sub>Simply Wall St, 5 hours ago</sub>  
  Teva Pharmaceutical Industries (NYSE:TEVA) is back in front of investors, with CEO Richard Francis presenting at three healthcare conferences as management...
- [TEVA Dec 2026 29.000 call (TEVA261204C00029000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX2bZpDnkrWWCp9-X_p1HbSEsvT8hVOskuAQ13EZPyRoG8O1ALjARXWe4spc0myYh1LHei8K25oLxwTYwaXIlqpJHqj0uiNMs62bOhzvHDhczL46r1-Mh1Nlt2u06rxrzDuMVc5n8ZthPTS6qgHxE&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest TEVA Dec 2026 29.000 call (TEVA261204C00029000) stock quote, history, news and other vital information to help you with your stock trading...
- [TEVA Dec 2026 43.500 call (TEVA261204C00043500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX_CZPrMj_foPAtcRG-F5VXoiBjvMdf8BzytGmivYcYbkyRn3qKaBNQRariLVDl16aTL9yKcuGSBC4Llohu0nx36ZuvtC5zCIXk0Y5LAeP0rT9CthvhnXZ9hdnSFQtYdpxTuVIRC147doeIymeO38&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Find the latest TEVA Dec 2026 43.500 call (TEVA261204C00043500) stock quote, history, news and other vital information to help you with your stock trading...
- [Eli Lilly's Neuroscience Portfolio Provides Growing Top-Line Support](https://www.google.com/goto?url=CAESuAEBxCJF13drrDMiCQEqeXuYHcQchL0CSoAk6fa0L3DHKJQWSJuP0XjUUZTW4EKqoDHfSP7o-H6xxvca2yngLlwOXH9RRQl--hEk6e9xqjXwgTYoeHj2Dm0syLR35UBQOrUsgTYKRoV1p8zsX3jZB9m-0AIpM5TcZ5YeyTTY8BKT2znNVc4mx2rxxkfSPRApmhq_MQOMAQFz-09m-gGUfclOqHh5B076KVeAtw9XJiKLtx1Y31eEovqk&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>TradingView, 5 hours ago</sub>  
  Eli Lilly and Company LLY has witnessed exceptional revenue growth over the past few years, driven primarily by strong demand for its blockbuster...
- [TEVA Dec 2026 41.000 call (TEVA261204C00041000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX6iIKjZiImWfUi-GXpksfO2V5XQzxjehSlGNWZ3gdJpK7oqbEouOKlhHql_CgUSQbtrcikNlZFtwWSViU8X7XeSxV9qzITkD_l3ADdqoe_HvM7PhFB-IBoFZ5vIrCQM1_ya8LVCMo-3Cox_V5x-0&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest TEVA Dec 2026 41.000 call (TEVA261204C00041000) stock quote, history, news and other vital information to help you with your stock trading...
- [TEVA Dec 2026 39.500 put (TEVA261204P00039500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX1D4WqzdGmCn5-Pn1BRFXCI1Duir-nRwV3MJHcEO7yNfA0ay9dVrPts8ZrzFaJLKWCQPjuRBVCMnVIsBZknEJ_hrR80YNsGiOF0phMJZkp2sLRCGw0mpcXL7IvtrUPULu3BvO_VV7l7NUkpo-A3E&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>Yahoo Finance Australia, 10 hours ago</sub>  
  Find the latest TEVA Dec 2026 39.500 put (TEVA261204P00039500) stock quote, history, news and other vital information to help you with your stock trading...
- [TEVA Dec 2026 47.000 call (TEVA261231C00047000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXB8yH5O87BDWpYjsfN0tD4W-Dw7TnquWFhJoottlbcS4gg05FMgZIgjYHrr5H_EP2KW_K46-Zj4p1Ya7xze97nELCtjhf6u7M3FCl0bk3LwnJztiKBnRvq9QboDbjk4I6efcmWMA0qn-fwPhu0P8&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest TEVA Dec 2026 47.000 call (TEVA261231C00047000) stock quote, history, news and other vital information to help you with your stock trading...
- [TEVA Dec 2026 39.500 call (TEVA261204C00039500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXQXPungEn0rXb8A3NxkthDo6jNNN2JTREtgckmWEf_I3TIf7Y8tNQO4ytD_3QIsELeHXW3SMeYHB0pmKmDSLDnh8caB6X9Wi_MxQ3L_MonY73LWHPEE6m52T1Xld6wwQ0E-vkAtImFEYP4hYs71U&gsessionid=OP-MQEdRuEs11IVocdbMu9vl-4tp7PBRUUlZYEoI3lASQFF1dJyi9g)  
  <sub>Yahoo Finance Australia, 14 hours ago</sub>  
  Find the latest TEVA Dec 2026 39.500 call (TEVA261204C00039500) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.37 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 41.30 (-2.3%), 50d 40.75 (-0.9%), 200d 35.48 (+13.8%); 50d above 200d
Momentum: RSI(14) 47.9 | MACD -0.330 vs signal -0.121 (histogram -0.208)
Returns: 1d +0.8% | 5d +1.3% | 1m -3.7% | 3m +10.2%
52-week range: 27.83 - 44.50 (now 75.2% of the way up)
Volatility: ATR(14) 1.36 (3.4% of price) | annualised 20d 40.9%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 47.10B
Valuation: trailing P/E 93.87 | forward P/E 12.89 | P/B 5.90 | PEG n/a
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
Price target: mean 50.47 (+25.0% vs last close), range 42.12 - 57.00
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

- [Toyota Motor Corporation Reports Status of Common Stock Repurchase for November 2026](https://www.nasdaq.com/articles/toyota-motor-corporation-reports-status-common-stock-repurchase-november-2026)  
  <sub>Nasdaq, 45 minutes ago</sub>  
  Toyota Motor Corporation announced the status of the repurchase of shares of its common stock conducted in November pursuant to Article 156 of the Companies...
- [TM: Toyota bought no shares in November under its buyback](https://www.quantisnow.com/insight/sec-form-6-k-filed-by-toyota-motor-corporation-6814425)  
  <sub>Quantisnow, 3 hours ago</sub>  
  Toyota Motor Corporation reported that it repurchased zero shares between November 1 and November 30, 2026, spending nothing under the program.
- [A Toyota holiday ad follows a father and daughter for 20 years.](https://www.google.com/goto?url=CAESpwEBxCJF1y5uA8OEMR-pzYVrfHVX4KOoka5A-h1-TN224sTaIe2Q6oCxFNeHJ-zo8BF4afYS4SOk4UldvHfEE2EaBvysmqhqL_J3Zy0-TGrb04vfyxGfPDWUGcpjYKznl5_wErDJm-PNFnPNMi6OFUsEQGqQ0IrjnQ7cK87UWgMYy2gSfJtzvnQJJYcDBzBfoS9b1EsJuWw-aJANiW7NRe2ouNKBWkwlhQ&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Stock Titan, 41 minutes ago</sub>  
  Toyota (TM) launched its holiday campaign with two new ads that aired during Rockefeller Center Christmas specials on December 2.
- [TM270115C00195000 Interactive Stock Chart | TM Jan 2027 195.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXXwr2qbE2XMyr_ZAUzNnDPz4V3SWO-zkNHc6-s_VJRlqjlWb2NuUVNBQ50Y8AaNegOS0JkNQyzWkZkToeWH6gOMXNXdjvwxWgJy6IPZqkiBajBZGjrkWN8HkxERwBre9dbFI1X4UVxWlA&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Toyota (TM) bought back no shares in November. Its buyback authorization allows up to ¥1.3 trillion.](https://www.google.com/goto?url=CAESqwEBxCJF1wCT5It-R6VNpV407j0wYWyXxxOipH0gpLCjbPSGybgJClexI1Af8_ghv0GDTzQfaLG7FcXaG38UfUTAM3urMK7BUdFWCqI_8YZRHzP4neu4e9SIGAwWTx5HOhrOHHJXCEDaBI3PCTIGyZSF8WGXxXhPrMWwNSATlhYwON1oRg7SuDHx4A97bQG08izgDPxUyT_hq6qTgjC9O9RF50pCAeh00P0ybts&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Stock Titan, 3 hours ago</sub>  
  A separate reference table lists 108933600 shares repurchased. The authorization covers up to 610 million shares through August 4, 2027.
- [RACE TEST: 2026 TM 85 U.S. RACE EDITION MINI-CYCLE](https://www.google.com/goto?url=CAESggEBxCJF13sif8J5OWOYIJPMVCnzd9r7InwzwmTcjlPbAATLHKmsEGOmqr0TbA7qOBsgWCwDLYmPFY21g5q09Wkwzow5OWOBqu-aqUrfMdLLDcaEBU8S1RGWMmt_mJtdzG0c_iQ9RHst1pGdob90nIbTjLXUMOnCbr2GfQ0bzMtYi-X7&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Motocross Action Magazine, 23 hours ago</sub>  
  The 2026 TM 85 U.S. Race Edition delivers factory-level performance, premium components and serious racing potential for aggressive mini riders and future...
- [STXE xUSDo TM Small I (02LG.Z) interactive stock chart](https://www.google.com/goto?url=CAESbAHEIkXX9jgKQbzB8Nrkt8w-VW_Aw-Cpc38R7L5IWlRBsTCz1N2wIZ9O3sdHTORCwd8SMrAIv81FyYHY1sPrcK1G_puiwytgGMQ5vfws8unM2lo2ClPdq_mv63Elcq6l5RJ5N9ZO89D_IW3Cag&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Yahoo Finance UK, 22 hours ago</sub>  
  Interactive chart for STXE xUSDo TM Small I (02LG.Z) – analyse all of the data with a huge range of indicators.
- [TM Jun 2027 290.000 call (TM270617C00290000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXrQ6Zwk4nnzJs4lnzia94X3ruXRaeQu6y1-rmeFQemsWKYevAkEiHCEXT_ynTJLnI4hlckMN4s35ByQIN4umQQCADk8gKcsswG1GdYtlaw9Wr6vTLwm6g9Ot-IR5BCW3VsEtqDa2q91pTTtB_&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest TM Jun 2027 290.000 call (TM270617C00290000) stock quote, history, news and other vital information to help you with your stock trading and...
- [TM270416P00220000 Interactive Stock Chart | TM Apr 2027 220.000 put Stock](https://www.google.com/goto?url=CAESbQHEIkXXwJcUebBSstxogYKnnPUMbsuh69yx-Hu5sagmm1iYQpmoQHh0bmp90EfL14QBTFOQHiSsgyajjApHLxbGy4s0XGd1VPxCvaNOlc5umEZdzHhhQlP1_Eqq0UptzbzuiI-e5dwFrukOMOQ&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Loop Industries Signs Pre-FEED Engineering Contract for the First European Infinite Loop(TM) Facility](https://www.google.com/goto?url=CAEStAEBxCJF11uz9_FHd27qo1vuFYNjz1Sq6FxaG8lXRMEb3i6d46QR1jLc5ToENHqa-OT0JJg6zWX5skLDzc3Dym4_RzMkeR4B4kWXVW_KUpwiYgeBFRWkRglkbInRoyVUOgMz8lfwkCmYiuYrsCfgZ_md8n83JMgxmRrN3Fyo-sY4Yl9psmFEQqbaXcFuQKworgc5I0oJ9-85t7lWjSPTZiaCrZ4ucX0WAucqFuogKqc2-Sn0dTw&gsessionid=Gy2FCPM_ITm_iHu9mMkiuzh6FOYsyKUaRb_D8EFIl4j1VD73eDzFMw)  
  <sub>Stock Titan, 17 hours ago</sub>  
  Pre-FEED is expected to take about six months; the facility is targeted to operate by 2031. Licensing revenue is expected after a final investment decision.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 211.64 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 213.05 (-0.7%), 50d 199.67 (+6.0%), 200d 196.12 (+7.9%); 50d above 200d
Momentum: RSI(14) 55.2 | MACD 3.359 vs signal 4.086 (histogram -0.727)
Returns: 1d -0.2% | 5d -1.9% | 1m +9.7% | 3m +5.9%
52-week range: 166.50 - 248.29 (now 55.2% of the way up)
Volatility: ATR(14) 3.90 (1.8% of price) | annualised 20d 39.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 248.38B
Valuation: trailing P/E 9.65 | forward P/E 13.41 | P/B 16.84 | PEG n/a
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
Price target: mean 238.08 (+12.5% vs last close), range 230.00 - 253.00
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

- [XOM Stock Quote Price and Forecast](https://www.cnn.com/markets/stocks/XOM)  
  <sub>CNN, 4 hours ago</sub>  
  Exxonmobil Holdings Corporation ... XOM is trading in the middle of its 52-week range and above its 200-day simple moving average. Price change. The price of XOM...
- [How Big Could ExxonMobil’s Next Fall Be?](https://www.trefis.com/stock/xom/articles/630938/how-big-could-exxonmobil-s-next-fall-be/2026-12-03?.tsrc=rss)  
  <sub>Trefis, 3 hours ago</sub>  
  If you own Exxon Mobil, the stock returned about 44% with dividends over the past year, against about 10% for the S&P 500. It closed Wednesday about 12%...
- [XOM Dec 2026 130.000 call (XOM261204C00130000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXX3YtcpsVxxoaRI4mLsNl8v2jx_IT7tlvU9zNbbsrC4ZUnxwUdBELA00K27gX_Tk958amOr5kRNlQldlW63ZYUuv8vWURgmt_nNby2lqg2kSnO4wfGl9AVe_vDmR0CUl_MYgv3Wuk_L_sKnwfeQ&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Find the latest XOM Dec 2026 130.000 call (XOM261204C00130000) stock quote, history, news and other vital information to help you with your stock trading...
- [ExxonMobil Stocks Rise 1.56% on 2027 Target of 5 Million Barrels a Day](https://www.google.com/goto?url=CAESvgEBxCJF17mZTfZJG1VoRRZO7uSA8E8pix0maKIb6_nQ9xjnizFpYWK74P71yPrt2AEBkuKozusnWQnk342YHoP_WTJETf_ApLe5ZLQBg1FaaZrPGIcVWZkZ7R7RY4akL5mCdD5_hs8zkGAxAjctQQ0JKS1_N9HvBzW1VSBcOxyr-Ttt-yw3wegRf8vyeqQxfXcyPaazQyAbu1OUDN8AZz2iy_Lpd7pFc8Nen0udZEQa4ka6a_Se-djGH4H_pWz-&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>TradingView, 3 hours ago</sub>  
  ExxonMobil NYSE:XOM shares rose 1.56% to $164.64 at 10:09 a.m. ET on Wednesday, December 2, in regular trading, after the oil major guided 2027 production...
- [ExxonMobil Stock Gains 39% in a Year: Time to Take a Position?](https://www.google.com/goto?url=CAESoAEBxCJF18VjhLMqciwFqn65QhGGpW3w-CGpxn2i_YMdMktS1H_y2rTqlUDPI7Kvp8NZZaY4j5NgeNGJp5XAt0uc6_4IwY_XW7LEM8EVeANicZNcfQIzR4BavneaefiYOCRdbPAb_3TEzKOWJjum_b9Bh8yxX3mCspUCEVfGxH814CDMoeChOHZnO1_SS_hHK_4UHt0tHmCfnwV0B1vSRqca&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>Zacks Investment Research, 39 minutes ago</sub>  
  XOM's 39% gain, high oil prices, refinery upgrades and LNG expansion support its outlook, while a premium valuation may give investors pause.
- [Exxon inspects Venezuela oil project partially owned by Russian firm - Reuters (XOM:NYSE)](https://www.google.com/goto?url=CAESsAEBxCJF17auNzodPuG9tynagTzgdq6gKUg6dN2SG6AZ8gU6ukIgR8s2QF-X2O1WVi8417MRFaCXZgbmVhEbHFEX6q3oZJnljLl9N1rsthXnjwkmiKDLwzMCPiGhtMRzi2Fp62GMn9pnDkBYhCVgnjj6Wte6C7W0QEfmzmayySOzT4MZfOxb67acFAGsHLq05egxGKtUUBnRyV2SccNptTPEbx8EQpxH5EkVN00ipEd-MA&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  A delegation from ExxonMobil (XOM) inspected a large Venezuelan oil project this week in which a Russian state ‌firm owns a minority stake, Reuters reported...
- [SHEL vs XOM stock comparison - side by side](https://www.google.com/goto?url=CAESagHEIkXXkRMz20v6GH6EmfZ504b0iQXW8qvVCgAaaNGiWv1xKlDR--fhczT7A2YaP_FhMViYLChde9SFYUsQANMJhRRUin0ZjMQK38g-cCtXNwqWoI4pHiHjVDw2fqbKg6qS-cemvxpJZmY&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>Quantisnow, 12 hours ago</sub>  
  Compare SHEL and XOM side by side: market cap, price performance, sector, SEC filings, analyst ratings and insider activity.
- [Chevron vs. ExxonMobil: Which Oil Giant's Stock Is a Better Buy for 2027?](https://www.google.com/goto?url=CAES1gEBxCJF18LMllfW1aZiAFKHMcS50t9kJwDRzd32I06dvMfJUMBuPsi21n4NC-CY46yMlPHbrKTr3OW_hIIB1j4ghVmIYxcd6ORCp8ckJK6S8-JzzmF1wjd911sDGKxu-0ZAzO7exqG8ralRZfD8rOGZoOVAd6SmfL99DU3V5beUiOXnJyUWYYZHir4nL9tJWS1qc39IJpAu1ElIaPxqQaclKfq93q9Va2FQPsQ71K1iGkFwReZCsnZKI4J1U7bdlTvegjLY-Yl-_4eIlLZPB426iNPoiqej&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>The Globe and Mail, 15 hours ago</sub>  
  Detailed price information for Exxonmobil Holdings Corp (XOM-N) from The Globe and Mail including charting and trades.
- [XOM Dec 2026 167.500 put (XOM261204P00167500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXUvC-W_B6BGvuwAMIXYTilkerUPnw2o9GTEw8d-e_WGIwMgSeP3FJouHdNSWhUQd0FQcoJ5fyUqO8GtNyzGUeHYaEj6fJOXslIpazgDJSI4d12pXwaq93W5AA7Cns3xUXI1GZ5CMAmQhNFsvtzA&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest XOM Dec 2026 167.500 put (XOM261204P00167500) stock quote, history, news and other vital information to help you with your stock trading and...
- [Is ExxonMobil’s Next Big Thing Already Here?](https://www.google.com/goto?url=CAESowEBxCJF1zaDyqoC3AprvZbzaOIUTld0SxRUTy_vu27w6hEmJzNQzWFd4f92pwqPRZcSu1omzxr33yQe16J-yameCi4lB7C_m960qNSHfTEYBQHOBTRcTAMTU6Xdbkf8jprG2uM7en_jndis1hYsdXTFrv7mroJUJnI-2n-ry7M8gAecwFFufFp6WR3PxCurkMLOXCulSF2n8aTLS_WOIzH4iYcC&gsessionid=YHFgHbAOSfOdNdyMzTeyjuRKAEJWjZzwWLNa4HpSNpFILgkbEelIJA)  
  <sub>Trefis, 24 hours ago</sub>  
  If you own Exxon Mobil, you've had a very good year. It came in a stretch when short supplies of diesel and gasoline pushed fuel prices up, as management...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 162.65 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 163.19 (-0.3%), 50d 168.94 (-3.7%), 200d 157.24 (+3.4%); 50d above 200d
Momentum: RSI(14) 44.8 | MACD -2.713 vs signal -2.918 (histogram 0.205)
Returns: 1d -0.3% | 5d +2.9% | 1m -8.3% | 3m +0.3%
52-week range: 114.68 - 187.25 (now 66.1% of the way up)
Volatility: ATR(14) 3.75 (2.3% of price) | annualised 20d 23.1%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 663.47B
Valuation: trailing P/E 16.73 | forward P/E 13.03 | P/B 2.50 | PEG n/a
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
Price target: mean 184.41 (+13.4% vs last close), range 162.00 - 213.00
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

### US government bonds, 7-10 years (IEF) · Index fund — BEARISH, confidence 0.30

**Result:** ACCEPTED · 108 shares · submitted sell 108 IEF @ ~90.46, stop 91.43

**In the model's own words:**

> Rising yields, net short positioning, bearish technicals, flat flows

**Main reasons it gave:**
- 10-year Treasury yield up 0.21% on the week, indicating higher rates
- CFTC data shows large speculators net short 38.9% of 10-year note contracts, up 0.8% week
- IEF price below 200‑day SMA (90.54 vs 93.29) and MACD histogram negative
- Fund flows flat, no net inflows to support demand

<details><summary><b>News</b> — score -0.20</summary>

- [VRIG ETF: Duration Risk Limitation Amid Monetary Policy Flip (NASDAQ:VRIG)](https://seekingalpha.com/article/4974198-vrig-etf-duration-risk-limitation-amid-monetary-policy-flip)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  The Invesco Variable Rate Investment Grade ETF uses floating-rate bonds, which help limit interest-rate risk amid economic headwinds and geopolitical...
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXFPxKmoWaqMRYacpYxq4-5GYHrb7dCrLQIlg2U3VVU5EB4c3jGVIgec59yVOCCkLIAFVrV6Yt0vlX3Jw_jepvSBZLnc6C-x4nPQxBh9SlZQ8M-gfwAuiH&gsessionid=u8ZnM5yakMMALZt9LZPagp4JxgDzIz_z8z2SNgx84L_5evq1Fpl1qw)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.20</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 90.54 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 91.09 (-0.6%), 50d 90.53 (+0.0%), 200d 93.29 (-2.9%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD 0.021 vs signal 0.114 (histogram -0.093)
Returns: 1d +0.1% | 5d -1.7% | 1m -0.7% | 3m -1.9%
52-week range: 88.92 - 97.99 (now 17.9% of the way up)
Volatility: ATR(14) 0.48 (0.5% of price) | annualised 20d 7.7%
Volume: 0.04x the 20-day average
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
Three-year record: +2.5% a year | beta to the market 1.17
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 146.00M | fund size: 13.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Farm goods basket (DBA) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral – no macro surprise, flat fund flows, technicals not decisive, analyst view provides no rating.

**Main reasons it gave:**
- Flat fund flows: 0.0% change week over week
- Price below 50‑day SMA (27.31) and 200‑day SMA (27.44), low volume (0.05× 20‑day avg)
- No macro surprise: yields up modestly (10‑yr +0.21% week), inflation 3.7% near target, Fed unchanged at 4.0%
- Analyst view provides no rating (n/a)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.58 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 26.35 (+0.9%), 50d 27.31 (-2.6%), 200d 27.44 (-3.1%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -0.180 vs signal -0.293 (histogram 0.113)
Returns: 1d -0.2% | 5d +0.9% | 1m +0.2% | 3m -8.6%
52-week range: 25.44 - 29.49 (now 28.3% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 11.6%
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
Three-year record: +11.0% a year | beta to the market 0.37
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
Shares outstanding: 27.60M | fund size: 733.75M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.05 to +0.23) with no surprise
- Oil inventories built 3.3 million barrels (bearish) while gas inventories drew 24 BCF (bullish)
- EIA forecasts WTI price down ~11% over six months (bearish for oil exposure)
- Price above 200‑day SMA (+0.1%) but below 20‑day SMA (‑0.4%); MACD histogram positive

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 30.00 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 30.13 (-0.4%), 50d 31.89 (-5.9%), 200d 29.96 (+0.1%); 50d above 200d
Momentum: RSI(14) 41.4 | MACD -0.666 vs signal -0.778 (histogram 0.112)
Returns: 1d -0.7% | 5d +2.5% | 1m -7.5% | 3m -6.1%
52-week range: 22.36 - 34.10 (now 65.1% of the way up)
Volatility: ATR(14) 0.46 (1.5% of price) | annualised 20d 16.4%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

```text
Fund type: Commodities Broad Basket
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +12.8% a year | beta to the market 1.04
Cost and size: expense ratio 0.85% | net assets 1.94B
What it is made of: Other 50.0%, Cash 45.2%, Bonds 2.7%, Stocks 2.1%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 41.8%, Brent Crude Future Jan 27 11.0%, Invesco Short Term Treasury ETF 5.8%, Mini Ibovespa Future Dec 26 2.1%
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
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.10</summary>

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
Share count change: 1 week: +0.0% (0.00) over 15d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 111.40M | fund size: 3.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise or decisive technical break, but positive fund flows and decent fundamentals offset a bearish technical picture.

**Main reasons it gave:**
- Fund flows positive (+7.2% month, +0.4% week) indicating demand
- Technical downtrend (price below 20‑day/50‑day/200‑day SMAs, RSI 37.4, MACD negative)
- Macro unchanged (no rate surprise, yields modestly higher, dollar stronger) provides no clear catalyst

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 89.80 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 90.94 (-1.3%), 50d 91.21 (-1.5%), 200d 94.31 (-4.8%); 50d below 200d
Momentum: RSI(14) 37.4 | MACD -0.441 vs signal -0.355 (histogram -0.086)
Returns: 1d -0.1% | 5d -1.0% | 1m -1.9% | 3m -4.9%
52-week range: 89.80 - 97.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.51 (0.6% of price) | annualised 20d 7.6%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Emerging Markets Bond
Yield: 5.4%
Credit quality: BBB 33.9%, BB 25.6%, B 19.2%, A 17.3% | US government debt 87.8%
Three-year record: +6.6% a year | beta to the market 1.06
Cost and size: expense ratio 0.39% | net assets 13.57B
What it is made of: Bonds 99.2%, Cash 0.8%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.4% (57.52M) over 7d | 1 month: +7.2% (911.21M) over 30d
Shares outstanding: 150.80M | fund size: 13.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Flat fund flows: 0% share count change over the past week and month
- Price $76.29 near 52‑week low and below 20‑, 50‑, and 200‑day SMAs
- RSI 37.3 and MACD slightly negative indicate weak technical momentum
- Upward‑sloping yield curve (+0.85) and market pricing for additional Fed hikes suggest pressure on high‑yield bonds

<details><summary><b>News</b> — score +0.00</summary>

- [Centerline Wealth Advisors, LLC's iShares iBoxx USD High Yield Corporate Bond ETF(HYG) Holding History](https://www.gurufocus.com/guru-portfolio/Centerline%20Wealth%20Advisors,%20LLC/HYG)  
  <sub>GuruFocus, 23 hours ago</sub>  
  iShares iBoxx USD High Yield Corporate Bond ETF(HYG) Buys and Sells Made by Centerline Wealth Advisors, LLC. Latest and Historical Data and Chart.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 76.29 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 76.74 (-0.6%), 50d 77.02 (-1.0%), 200d 79.05 (-3.5%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.253 vs signal -0.234 (histogram -0.019)
Returns: 1d -0.1% | 5d -0.3% | 1m -0.9% | 3m -3.7%
52-week range: 76.24 - 81.18 (now 0.9% of the way up)
Volatility: ATR(14) 0.29 (0.4% of price) | annualised 20d 3.8%
Volume: 0.11x the 20-day average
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
Three-year record: +6.2% a year | beta to the market 0.65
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 195.60M | fund size: 14.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.05 to +0.23% this week) with an upward sloping curve (+0.85 points)
- Technical indicators show price above 20‑day SMA but below 50‑day and 200‑day SMA, RSI near 50, and volume at 0.12× the 20‑day average
- Analyst coverage of the fund's largest holdings is thin (1.9% of fund weight) despite 100% buy rating and +8.3% price target
- CFTC positioning shows net short of 1.8% of open interest, increasing by 7.4% this week, with crowding at the 100th percentile (crowded long historically)
- Fund fundamentals remain stable: P/E 16.28, P/B 1.99, 3‑year return 15.5% per year, expense ratio 0.19%

<details><summary><b>News</b> — score +0.00</summary>

- [The Rotation the Bulls Needed to See](https://realmoney.thestreet.com/market-commentary/the-rotation-the-bulls-needed-to-see)  
  <sub>RealMoney Pro, 17 hours ago</sub>  
  Chips pulled back, but small-caps, health care and biotechnology gained and new highs topped new lows.
- [8 Of 11 Sectors Rise Wednesday As Defensives Lead](https://www.benzinga.com/etfs/sector-etfs/26/12/63796229/8-of-11-sectors-rise-wednesday-as-defensives-lead)  
  <sub>Benzinga, 23 hours ago</sub>  
  Eight of 11 sectors are higher in Wednesday's regular session, with defensive sectors holding two of the top three positions. The leaders are separated...
- [BofA's screen of SMID-cap stocks leading on AI productivity mentions (SMMD:BATS)](https://www.google.com/goto?url=CAESpQEBxCJF1_jMm4iNsc6prbpkoTyV60v2UgSRiqLgabP0t73QVXbZhq1kSk_yqHI_pzfB0hGbkgrOSxHPNrr44nFMDi469zA1s5OIYaOdSzp3a3tqRFLXOXh7ro3BTb7aoE8F8edPoykszFiUrBBX0YIi6MZ5VFO0M-X8bk24JFWpFQxMcz0qFIUO1rxlR0k8PeyhcWIFvPctd_XG6--PoUkTb45HDx8&gsessionid=JBXXIozwelNbvt5DAKMdhN6A9dBr3nvYbOHMy8i2if_mjPq1eNSUAA)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Small-cap stocks (IWM) have yet to reap the AI-driven productivity boom enjoyed by larger peers, but their labor-intensive models and thin margins leave...
- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXwHhgZbeyf04aLiXHx4MrI3FBlz8KxF01wObbHJO7XwDdedZZrzUHxtgNFrl_UzqGj8H49lmPh2q1vZtv_VjC-MMP9frH483fYW2qjItK3xyYcJzGZladDsk4K5UZPw&gsessionid=JBXXIozwelNbvt5DAKMdhN6A9dBr3nvYbOHMy8i2if_mjPq1eNSUAA)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [ดูข้อมูลราคา Options หุ้นสหรัฐฯ แบบเรียลไทม์ล่าสุดวันนี้](https://www.google.com/goto?url=CAESmAIBxCJF10lAzNb2nSvfWj1nj1xjY-3C2BSqSlhoRGwDLFT2TeavKAYu5J3Pm35a_tnBidDBhXHtEDhdfHrU4fCPRKazogt7OjsRESLvZBTZ4bQ3IGqKdfn3StrVayMycWHYtZ19YAiaQClOlWDoY6Wc6egm2hGjL9Kg_1S07b26kA2yw5Rjm7a08yEfg06XdfXo2BOXWyX5fgNslhVu4VerRxI6av05HDjfPSetkbnDPSpeE3H8oH6xgrY--Nt6vGRNd4JtHjlEbdzZ47qduiGLk70QWrnahLR6vSwxD2UHna0mK9AMugEHwqyQqXWPDlNud7rbE9NMZbliL_4A36_DiA8V79y5sWSc428CIA0STssk4aEIiPTx&gsessionid=JBXXIozwelNbvt5DAKMdhN6A9dBr3nvYbOHMy8i2if_mjPq1eNSUAA)  
  <sub>Moomoo, 9 hours ago</sub>  
  Featured Tech Stocks represent leading technology companies with strong market presence, influential in their industries, and notable for robust innovation...
- [SPY: we tested fading gap streaks — it failed after costs for AMEX:SPY by quantsignals_alpha](https://www.google.com/goto?url=CAESogEBxCJF1-345iNZ6sr3F3xOrjS6-8YsTPorRXnzuTfkDyIlRwSeTdtrko7Ge7D3dhBmyBPDVHJUnzPhQhLEqVjJj98o4qDHV8izjTMIR0IYxxfSngn5ovNy5YLFTva-3AP6VGiBpPb5iIoZdBNvtPntpelloIgRtM-Ibab_8KZN05VRP4KD35cZkY_lfbh9kEwD-qPeoiaY-67esODuQYt3KCA&gsessionid=JBXXIozwelNbvt5DAKMdhN6A9dBr3nvYbOHMy8i2if_mjPq1eNSUAA)  
  <sub>TradingView, 15 hours ago</sub>  
  ... The question: after three or more overnight gaps up (or down) in a row on SPY and IWM, does the next gap flip? How it was tested: rules fixed in...
- [The Simplest Way To Defer Capital Gains Until 2027 (NYSEARCA:SH)](https://www.google.com/goto?url=CAESlwEBxCJF16AvIpYpr67O1Yo-34s1WWjX7wRMII1Ys0EMB-1wlcLTB0IeM291eR60DBIHrxFgvLjDtAeqQXJrOoHPG9yjGXGPxpvNezuRJtgG-W0zRdsjQigvR8GdBpRvisM8Lp3ou_fP3b6jkLGw5YIx0xAm_zljjR00n5sQoH3gZOLvc3tsWGka5XeICvweDaf_x6mKqwSE&gsessionid=JBXXIozwelNbvt5DAKMdhN6A9dBr3nvYbOHMy8i2if_mjPq1eNSUAA)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  I favor the ProShares Short S&P 500 ETF as a tactical hedge against a major market pullback and a potential year-end tax bridge. SH targets the S&P 500's...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 273.69 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 272.75 (+0.3%), 50d 276.15 (-0.9%), 200d 279.88 (-2.2%); 50d below 200d
Momentum: RSI(14) 49.6 | MACD -1.259 vs signal -2.191 (histogram 0.932)
Returns: 1d -1.2% | 5d +1.8% | 1m -2.2% | 3m -7.3%
52-week range: 239.61 - 305.09 (now 52.0% of the way up)
Volatility: ATR(14) 5.21 (1.9% of price) | annualised 20d 31.1%
Volume: 0.12x the 20-day average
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
Three-year record: +15.5% a year | beta to the market 1.26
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

<details><summary><b>What analysts and big funds say</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.10</summary>

```text
Rolled up from the 5 largest holdings, 1.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.3% above the current prices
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
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.8% of open interest (466,294 contracts)
Change on the week: +7.4% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 281.05M | fund size: 76.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Flat fund flows (0% change over 1 week and 1 month)
- Technicals show price below 20‑day, 50‑day and 200‑day SMAs, low volume, RSI 43.3, MACD slightly negative
- No macro surprise: yields modestly higher, inflation stable at 3.7%, VIX down 6.6% week‑over‑week

<details><summary><b>News</b> — score +0.00</summary>

- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b11810f20954ae086a524b71e3dedb0&url=https%3a%2f%2fmarkets.businessinsider.com%2fetfs%2famplify-lqd-investment-grade-12percent-target-income-etf-us0321083265&c=10437315567263521082&mkt=en-us)  
  <sub>Business Insider, 28h ago</sub>  
  Historical Prices for Amplify LQD Investment Grade 12% Target Income ETF Loading.. Sustainability Rating Investment Policy Copyright © 2026 Insider Inc and finanzen ...
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b11810f20954ae086a524b71e3dedb0&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aNYS&c=14029472308531570695&mkt=en-us)  
  <sub>FT Markets, 27h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares Interest Rate Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b11810f20954ae086a524b71e3dedb0&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDH%3aPCQ%3aUSD&c=12530598095093284228&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the BlackRock Interest Rate Hedged Corporate Bond Index. The index is designed to minimize the interest-rate risk exposure of a portfolio ...
- [债券指数ETF-iShares iBoxx投资级公司债收涨0.06%，成交额32.17亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b11810f20954ae086a524b71e3dedb0&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-03%2fdoc-inkauxhs9092685.shtml&c=7810824632277380968&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月3日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收涨0.06%，报102.91美元，成交额32.17亿美元，市值331.78亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 103.01 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 103.59 (-0.6%), 50d 103.30 (-0.3%), 200d 106.87 (-3.6%); 50d below 200d
Momentum: RSI(14) 43.3 | MACD -0.112 vs signal -0.046 (histogram -0.067)
Returns: 1d +0.1% | 5d -1.2% | 1m -0.7% | 3m -2.4%
52-week range: 101.83 - 111.72 (now 11.9% of the way up)
Volatility: ATR(14) 0.52 (0.5% of price) | annualised 20d 6.7%
Volume: 0.11x the 20-day average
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
Three-year record: +3.2% a year | beta to the market 1.32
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 293.50M | fund size: 30.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (+0.05 to +0.23)
- Technical indicators neutral (RSI 52.8, MACD slightly positive)
- Analyst ratings split 47% buy vs 53% hold, thin coverage (1.4% of fund)
- CFTC data shows net short 10.7% with minimal weekly change (+0.5%)

<details><summary><b>News</b> — score +0.00</summary>

- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://au.finance.yahoo.com/quote/RSP/)  
  <sub>Yahoo Finance Australia, 7 hours ago</sub>  
  Invesco S&P 500 Equal Weight ETF (RSP) · 2.65% · 0.60% · 4.56% · 13.67% · 15.46% · 44.79% · 769.78%. Key events. Baseline. Advanced chart. Loading chart...
- [RSP Has Nearly Doubled VOO's 2026 Gain. Should You Switch?](https://www.fool.com/investing/2026/12/02/rsp-has-nearly-doubled-voo-s-2026-gain-should-you-switch/)  
  <sub>The Motley Fool, 15 hours ago</sub>  
  The Vanguard S&P 500 ETF (VOO -0.02%) and the Invesco S&P 500 Equal Weight ETF (RSP +0.47%) own essentially the same stocks. The two S&P 500 (^GSPC -0.04%)...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 218.25 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 217.18 (+0.5%), 50d 215.43 (+1.3%), 200d 209.80 (+4.0%); 50d above 200d
Momentum: RSI(14) 52.8 | MACD 0.277 vs signal -0.000 (histogram 0.277)
Returns: 1d -0.6% | 5d +1.2% | 1m -0.5% | 3m -0.8%
52-week range: 188.07 - 223.33 (now 85.6% of the way up)
Volatility: ATR(14) 3.08 (1.4% of price) | annualised 20d 21.6%
Volume: 0.10x the 20-day average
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
Three-year record: +15.1% a year | beta to the market 0.80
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

<details><summary><b>What analysts and big funds say</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.15</summary>

```text
Rolled up from the 5 largest holdings, 1.4% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 47.1% | hold 52.9% | sell 0.0% (mean 2.45 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -1.1% above the current prices
Holdings read: MRNA, PTC, ACN, IT, HAS
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - ACN: 2026-10-26 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - IT: 2026-11-06 Barclays: down, Equal-Weight -> Underweight
  - HAS: 2026-10-28 UBS: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.15</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 10.7% of open interest (2,177,354 contracts)
Change on the week: +0.5% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.15</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 155.55M | fund size: 33.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, modest yield rise, flat fund flows, and technicals show no decisive break; insider positioning is net short but not extreme.

**Main reasons it gave:**
- CFTC data shows large speculators net short 27.4% of open interest, crowding at 97th percentile (bearish sentiment)
- US Treasury yields rose modestly across the curve (3‑month +0.05, 5‑year +0.23, 10‑year +0.21) with no policy surprise
- Technical indicators show price slightly below 20‑day SMA, RSI 39.5, MACD slightly negative, no decisive break
- Fund basics unchanged: yield 3.6%, AA credit quality, flat fund flows

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest iShares 20+ Year Treasury Bond ETF (TLT) stock quote, history, news and other vital information to help you with your stock trading and...
- [Bitcoin Gains But Stays Shy of $60,000 -- Market Talk](https://www.moomoo.com/news/post/1006497243/bitcoin-gains-but-stays-shy-of-60000-market-talk)  
  <sub>Moomoo, 12 hours ago</sub>  
  0215GMT - Bitcoin rises in early trade, but stays below $60000 as pressure from a strong dollar and higher interest-rate expectations limits its upside.
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXZ-oZqcltFu2-B05Ix7vlFBP8rZMuPrfO9szmsw2P4aVcz7Rx9OFYmlU5qI7Z6O1y0_vt2ch8HkzZxgnuXtNNC2yQj4GdpOT8lRaPkH5n__4Vtf-nax9p&gsessionid=Yf4xiVbxq1xNNuNWEnIRKoebI3m4thKSXvzBY264Wenj20r_RMfAog)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 81.14 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 81.40 (-0.3%), 50d 81.34 (-0.2%), 200d 81.94 (-1.0%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -0.032 vs signal 0.006 (histogram -0.038)
Returns: 1d +0.0% | 5d -0.6% | 1m -0.3% | 3m -0.7%
52-week range: 81.05 - 83.18 (now 4.5% of the way up)
Volatility: ATR(14) 0.13 (0.2% of price) | annualised 20d 2.7%
Volume: 0.11x the 20-day average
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
Three-year record: +3.6% a year | beta to the market 0.25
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.40</summary>

```text
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 27.4% of open interest (4,184,219 contracts)
Change on the week: +1.5% of open interest
Crowding: 97% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.40</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 209.30M | fund size: 16.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise or fund‑specific catalyst; fundamentals unchanged; technicals show modest downside momentum but without a decisive breakout on volume; positioning shows a small net‑short bias; overall evidence points to a neutral stance.

**Main reasons it gave:**
- Technical: price below 20‑day (105.21), 50‑day (105.18) and 200‑day (108.26) SMAs; RSI 33.6; MACD negative
- CFTC positioning: large speculators net short 38.9% of OI, up 0.8% week‑over‑week
- Macro: Treasury yields up modestly across curve; USD index up 1.36% on the week; VIX down 6.6% to 20.15
- Fund flows: flat over past month (0.0% share change)
- News: jobless claims rose above forecast but no major macro surprise

<details><summary><b>News</b> — score -0.10</summary>

- [Tamburi Investment Partners Reports Purchase of 3,000 Dexelance Shares](https://www.tipranks.com/news/company-announcements/tamburi-investment-partners-reports-purchase-of-3000-dexelance-shares)  
  <sub>TipRanks, 3 hours ago</sub>  
  The latest announcement is out from Tamburi Investment Partners Spa ( ($IT:TIP) ). Tamburi Investment Partners S.p.A., a legal entity closely associated...
- [CAD/NZD Jumps 0.35%](https://www.tipranks.com/news/company-announcements/cad-nzd-jumps-0-35)  
  <sub>TipRanks, 47 minutes ago</sub>  
  CAD/NZD rose 0.35% since the previous close. The pair was at 1.29888, up from 1.2943 at the previous close. RSI(14), the 50-day moving average and the...
- [USD/PLN Rises 0.36%](https://www.google.com/goto?url=CAESgwEBxCJF1w53TZTcrL1dFboa2y3vcs25cvJbXBYMnjO17kZOF9PJ_r1yGcYNdcnQ5sajVjJIgdPVJlq1ad603fOojnPWSEAIz43HSfF0yh_qWvtyfxVcTDuTf81eTzr9g_7_PE_MIQbHjr912C_A7Zg7toAklWJ81BfD9Cyaojxatpqrew&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 47 minutes ago</sub>  
  USD/PLN rose 0.36% from the previous close. The current price is 4.10027, compared with a previous close of 4.08538. RSI(14) is 82.35294, with a Sell signal...
- [MXN/USD Slides 0.65%](https://www.google.com/goto?url=CAESggEBxCJF1zEK3u5KV1eFPavQCDTeIpfevIwI5g-9QRFopKL0KCpRkS-pmgbgjwTubFG6N7a6wDKnOohD8eBSb9KYquHmgMcbzDSZcIJMayhLg88PowTTg_Bb3vfzXpB31rQOwzucfTjSWpqu18lIAvjqrce-jRsGVqcSSFMjTG8AmgBO&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 47 minutes ago</sub>  
  MXN/USD declined 0.65% from the previous close. The pair was quoted at 0.05087, down from 0.0512 at the previous close. Price Movement: MXN/USD was at...
- [USA Continuing Jobless Claims Rises to 1730 K, USD Pairs in Focus](https://www.google.com/goto?url=CAESrwEBxCJF1_Hly21-qET0JkFe5DP5NrDFA6YeETVLEzNOxt0BQMtLXFFuLES13kSTmYu3mzYnVa4XghBqHdCRAtDrtfFEGDb09eVqcZq2tcWwlGH17rNraHQQIZ0Crv39cMhzi5YgCYge81XWu0sBVCn54vov1bq7fJ4A_N-XSr3qwPm3p2U-2BaBFEQsDI94CF-nXw1jUKniNaGObATV3j2MwXr_4M9e7zsXceDAzZTI&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 56 minutes ago</sub>  
  Story Highlights Continuing Jobless Claims came in at 1730 K, above the forecast. USD/MXN rose 0.70%, measured since the previous daily close (5 PM ET),...
- [Bitcoin ETF Feels the Chill as Investors Pull $555,196 Amid BTC’s Slide](https://www.google.com/goto?url=CAESrgEBxCJF112xMola9adMrpi-yZKJnDa7AafMSq41_boOy8P7hxRCDe24ztHClFb0QhG6fY5H4aa1IdbrWCEKFplnK0XdCvehS-sfHgUrmcdqLg8r0ABZDOnr0LQsYs4Cf7wH_9APW20OhoofRPTUG0YwjNxDMGIpJLDs-B38Dv8GpBLGD92IJ0dfuJdSUj5WO1iEGu1RP4CS9NLZv0_Uba6DStLrpeyQvDlfhFikKls&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 5 hours ago</sub>  
  Nicholas Bitcoin Tail ETF saw a $555196 outflow on November 24, 2026, sending 3.15% of its assets out of BHDG. The fund's assets under management now stand...
- [Ether ETF Draws Fresh Cash as ETH Battles a Three-Month Slide](https://www.google.com/goto?url=CAESpwEBxCJF14LWUqQG2meoGFuubTB8hSTC29aHqjEUHmVd8OesiT11Ul1umMEPyGOzRcHztbTuUUSvsEYQMfQxH9NXqKP5uuwTp66x0b0SPDjGmOrDCqGUhow2Eq2bfdNm7R7rP6t_lQugEP4uo_wq-8sHcSqflCFc4UJ7njRCo41c5Zfial1CKEIH4fMoAm_laEebWEW6y7PhyPdsZbftNDeLfVrz00CY1w&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 5 hours ago</sub>  
  ProShares Ultra Ether ETF saw a $657940 inflow on December 1, 2026, lifting its assets under management to $129.68 million. The move represented 0.51% of...
- [BRL/USD Slides 0.44%](https://www.google.com/goto?url=CAESggEBxCJF16k5H9fpGycoKwCEQkDUIo-KaY5ibpj7b_JpFoIgsWMIzP5Ar2onhldxbt17tYhlhmrNP0mGPo2ZNNOJ2w27ViaqmQ-LHX7hXoucIuLNlhdR9D5Sdyu23iH02tSgzByx4aC4sbWGVN95uq3P7SdxewB5N_9LhD62-V-9Nr0s&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 2 hours ago</sub>  
  BRL/USD is at 0.17802, down 0.44% from the previous close. The daily RSI(14) is 50, signaling Neutral momentum. Price Movement: BRL/USD is trading at...
- [Australian Dollar ETF Loses $3.3 Million as Currency Weakness Deepens](https://www.google.com/goto?url=CAESrgEBxCJF10HL_zBAYNIq0SKyPAMsDmAAuJlvxSp0wjP1ZvgAsaMgcLtqiRkknVYvrU2urRoJFsC4mUch2Ajw-Vp1DVESwwOYUGQYzKKFDKf_388QJlkLKs9ngf1r6qYxkDm2OTwcaPRNiihY5go-bHA3yG74ulrIKJtK8YXNGgzLhXroDSQpW4qjf-iUVImxdxkIyeUmcpI57spEbZXdwOg3wMQ5VUVJtFz7AaIUqoQ&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 5 hours ago</sub>  
  Invesco CurrencyShares Australian Dollar Trust saw $3.281 million leave FXA on November 24, 2026, trimming investor exposure by 3.84% of its $85.41 million...
- [CAD/BRL Rises 0.49%](https://www.google.com/goto?url=CAESgQEBxCJF1xvXJvLsfTs2DNL4NeZjo5Oc9Ya677Rpx5Vp_ZAEpsWhs55Cgq8P8VXDZwtFd9yJU4yvbqBJPJmPNfbBNlwNjP4jwGdVV7KcCqsLQwGed4yjlbf4ITvlykS_VkxOI6mKl6ug1a0nk7UkOqI66CLWLSJ9SJ8NgSw2eI7ggnc&gsessionid=Otj1MRUECsRv5BmuyuQzgSot_SCO_SoOfPt9HXpr2ew3QOc-6OBEdw)  
  <sub>TipRanks, 2 hours ago</sub>  
  CAD/BRL is at 3.94569, up 0.49% from the previous close. RSI(14) is 51.05422, signaling Neutral momentum. Price Movement: CAD/BRL is trading at 3.94569,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.10</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.45</summary>

```text
Last close 104.07 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 105.21 (-1.1%), 50d 105.18 (-1.1%), 200d 108.26 (-3.9%); 50d below 200d
Momentum: RSI(14) 33.6 | MACD -0.262 vs signal -0.125 (histogram -0.138)
Returns: 1d +0.0% | 5d -1.7% | 1m -1.9% | 3m -2.7%
52-week range: 103.98 - 111.88 (now 1.1% of the way up)
Volatility: ATR(14) 0.41 (0.4% of price) | annualised 20d 6.4%
Volume: 0.06x the 20-day average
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
Three-year record: +3.1% a year | beta to the market 0.73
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 177.70M | fund size: 18.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral stance based on mixed macro, technical, and positioning signals with no clear catalyst.

**Main reasons it gave:**
- 10-year Treasury yield rose to 5.06% (+0.21% on the week)
- Large speculators net short 33.3% of open interest, up 2.3% week-over-week
- TLT price below 20‑day, 50‑day, and 200‑day SMAs; RSI 44.4, MACD negative
- Fund basics unchanged: yield 4.8%, AA credit quality, net assets $47.5B

<details><summary><b>News</b> — score +0.00</summary>

- [iShares 20+ Year Treasury Bond ETF (TLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TLT/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  iShares 20+ Year Treasury Bond ETF (TLT) · -2.07% · -2.49% · -6.83% · -9.17% · -10.10% · -47.62% · -2.39%.
- [ETFs Knock on Door of $2 Trillion in Flows After November Equity Surge](https://etfdb.com/equity-etf-content-hub/etfs-near-2-trillion-flows-after-november-equity-surge/)  
  <sub>ETF Database, 20 hours ago</sub>  
  We are so close to a major ETF milestone: $2 trillion in calendar-year inflows. November may have delivered 2026's second worst monthly performance and the...
- [The 10-Year Treasury Yield Is Back Above 5%, and That’s a Warning Sign for Stocks](https://www.google.com/goto?url=CAEStgEBxCJF11JcZIhlxvftbhEvmvkzJEhOTSlxLIA3b3MAQDvJio0jEPTqs_xEaeiP39pZceZ6A4eMBpo_lPgTYpw7rom9lhDmS2EnL8do9xnP6KTjfObRS2nG7CqCQj3eJLOEofdbWk88aCgtnZjVL87t8hQkeX1nUbr-zUjQ4bmToh-YnXzg2CBHbTwYeGI1WP6kuajd5-Yl8cKjIVDgp4nX4RL1Rn-awiUc34NLen--EtY3fdPknA&gsessionid=BSYlW9Z8P6krLcx1gsNeiWgQKwIsifyx6EkhamkRK-Um2PsDKldYRA)  
  <sub>24/7 Wall St., 18 hours ago</sub>  
  The ten-year Treasury yield closed at 5.054% on Tuesday, December 1, on the Cboe ten-year yield index at the 3 p.m. ET bond close.
- [TLT 261204 79.00P (TLT261204P79000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbQHEIkXX5lDfEDLyegvzVLlKTWR7MgkBbybxQMTLp6tsJyPlTHzs-W_TXEuUzlLv1romrn9eQRshkvnwHdLGljgY8OCzHgzJh4B9uM_mtFtlHJfYaTubMEXw7PbqCRtc2cez3zbIp9AA7MItbb4&gsessionid=BSYlW9Z8P6krLcx1gsNeiWgQKwIsifyx6EkhamkRK-Um2PsDKldYRA)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track real-time TLT 261204 79.00P (TLT261204P79000) stock options chain data and pricing information and news on moomoo App for your options trading and...
- [S&P 500: Hedged Bonds Look Even Better In Present Market Conditions (TBF)](https://www.google.com/goto?url=CAESqwEBxCJF14nCageI3NfJsKsvK0Cq7vYt0ciGpCQxWEiplrs6LqzvH75dSvZSfHsxdRefmg_zm_7Y8pX8Uh1jGbnOD93prrXZy1FepG9l1To-u1zTSm5Gyvxm6GPecIeVfPMpmL8HUewOW3QQm8XbVondiT9VWGBt4b8Xosif5YVI3mpCj3_-yTnk16Z0vUIb_260_pwh31cSrJ3xQWkSb5TQonzEVIOSXjn1xTE&gsessionid=BSYlW9Z8P6krLcx1gsNeiWgQKwIsifyx6EkhamkRK-Um2PsDKldYRA)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  The bear case on the S&P 500: AI concentration recalls the dot-com meltup; ~5% Treasury yields offer a baseline, with rate-hedge upside.
- [Economist Steve Hanke Warns Fed Tightening Could Burst AI Bubble And Slow Economy, CIBC’s Chris Harvey Sees Less Hawkish Tone](https://www.google.com/goto?url=CAES9gEBxCJF1-19xLosrVabMkUmm5ddzMfwi0wAPVT9FcNFe2f3LRkYTHcwI34Fc4xrMapgoDroVbF6r6u7QpvkbSXK-PA5G3MiaZeAQmueNcViSkWz3nUgFP8p8pKw5HTglYBfyRe0g0GMIS__DqPjsjDmZPJ5XPCvBm-WVevgAVO4fncT2Ivo5S505fSrX2Zj-WCIYQ0BS8soyMcjhoL0CxHNbJ5Kwe_16qTZdzMbedni-LfY4NENB1YY-YcCHDeayX1yIkj-dLcEMpBrIR3H6z2ErjCB6tv_M1-nA2K9XJlgz3-Rvm5JLTeKMuxv5R53huAsioJMw5A&gsessionid=BSYlW9Z8P6krLcx1gsNeiWgQKwIsifyx6EkhamkRK-Um2PsDKldYRA)  
  <sub>TradingView, 10 hours ago</sub>  
  The Federal Reserve's December policy decision, about a week away, is expected to heavily influence markets toward year-end.While investors have already...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 79.97 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 80.78 (-1.0%), 50d 80.04 (-0.1%), 200d 83.81 (-4.6%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -0.030 vs signal 0.106 (histogram -0.136)
Returns: 1d +0.2% | 5d -2.8% | 1m -1.4% | 3m -2.6%
52-week range: 77.11 - 90.82 (now 20.9% of the way up)
Volatility: ATR(14) 0.79 (1.0% of price) | annualised 20d 13.2%
Volume: 0.10x the 20-day average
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
Three-year record: -0.7% a year | beta to the market 2.30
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.30</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 33.3% of open interest (2,649,441 contracts)
Change on the week: +2.3% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 109.70M | fund size: 8.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Dollar index up 1.36% on the week
- RSI 75.3 and price at 52‑week high (overbought)
- CFTC net short 1% of open interest, up 1.2% week‑over‑week
- Fund flows: 8.2% share count increase over past month

<details><summary><b>News</b> — score +0.00</summary>

- [Invest Like Warren Buffett With These Stocks & ETFs](https://www.zacks.com/stock/news/3038433/invest-like-warren-buffett-with-these-stocks-etfs)  
  <sub>Zacks Investment Research, 22 hours ago</sub>  
  Warren Buffett's investment legacy lives on through ETFs offering exposure to his favorite stocks across technology, consumer staples and financials.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 30.03 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 29.54 (+1.6%), 50d 29.18 (+2.9%), 200d 28.22 (+6.4%); 50d above 200d
Momentum: RSI(14) 75.3 | MACD 0.241 vs signal 0.212 (histogram 0.029)
Returns: 1d +0.2% | 5d +1.4% | 1m +3.5% | 3m +7.2%
52-week range: 26.47 - 30.03 (now 100.0% of the way up)
Volatility: ATR(14) 0.12 (0.4% of price) | annualised 20d 5.4%
Volume: 0.03x the 20-day average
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
Three-year record: +5.6% a year | beta to the market -7.93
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.0% of open interest (53,875 contracts)
Change on the week: +1.2% of open interest
Crowding: 67% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.0% (-4.73M) over 7d | 1 month: +8.2% (36.68M) over 30d
Shares outstanding: 16.09M | fund size: 483.08M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no policy or rate surprise, thin analyst coverage despite bullish ratings, slight bearish shift in CFTC positioning, technicals near neutral.

**Main reasons it gave:**
- Fed target unchanged at 4.00% (no policy surprise)
- Analyst coverage thin (12% of fund) despite 83.8% buy rating and +27.1% price target
- CFTC net long decreased by 2.2% of open interest (small bearish shift)
- Price below 20‑day (86.73), 50‑day (86.91) and 200‑day (87.77) SMAs; RSI 47.5, MACD near zero (neutral technicals)

<details><summary><b>News</b> — score +0.00</summary>

- [How to diversify away from AI and Technology stocks](https://www.myownadvisor.ca/how-to-diversify-away-from-ai-and-technology-stocks/)  
  <sub>My Own Advisor, 1 hour ago</sub>  
  Early retiree thanks to DIY investing in stocks and ETFs. We own AI and tech stocks too. How to diversify away from AI and Technology stocks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 86.02 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 86.73 (-0.8%), 50d 86.91 (-1.0%), 200d 87.77 (-2.0%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -0.563 vs signal -0.579 (histogram 0.016)
Returns: 1d -0.6% | 5d +1.3% | 1m -1.7% | 3m -6.2%
52-week range: 79.18 - 93.19 (now 48.8% of the way up)
Volatility: ATR(14) 1.14 (1.3% of price) | annualised 20d 21.6%
Volume: 0.02x the 20-day average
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
Three-year record: +14.8% a year | beta to the market 0.88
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

<details><summary><b>What analysts and big funds say</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.25</summary>

```text
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +27.1% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 2.2% of open interest (517,905 contracts)
Change on the week: -2.2% of open interest
Crowding: 80% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 282.09M | fund size: 24.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals lack a decisive break, analyst coverage thin, and positioning shows only a small net short with flat flows.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (10‑yr +0.21% week) with no surprise
- VWO price below 50‑day (56.86) and 200‑day (58.07) SMAs, no decisive technical break
- Analyst coverage thin (22.6% of fund) despite 100% buy rating for top holdings
- CFTC positioning shows small net short (1.6% OI) and flat fund flows

<details><summary><b>News</b> — score +0.00</summary>

- [SPEM: Less AI Than EEM, Shares Are Inexpensive Too](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1180a7b7e9482ea369d01278a8d06f&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4974175-spem-less-ai-than-eem-shares-are-inexpensive-too&c=15984707303766054383&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  State Street SPDR Portfolio Emerging Markets ETF trades at 12.2x earnings, charges 7 basis points annually, and yields 2.69% on a trailing 12-month basis. I rate SPEM ETF as Buy.
- [新兴市场ETF-Vanguard MSCI收跌0.74%，成交额8.21亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b1180a7b7e9482ea369d01278a8d06f&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-03%2fdoc-inkauxhn6499308.shtml&c=9050873695764093751&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月3日，新兴市场ETF-Vanguard MSCI（VWO）收跌0.74%，报55.04美元，成交额8.21亿美元，市值1169.92亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 54.86 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 54.63 (+0.4%), 50d 56.86 (-3.5%), 200d 58.07 (-5.5%); 50d below 200d
Momentum: RSI(14) 48.4 | MACD -0.652 vs signal -0.952 (histogram 0.300)
Returns: 1d -0.3% | 5d +3.9% | 1m -0.9% | 3m -10.1%
52-week range: 50.62 - 61.44 (now 39.2% of the way up)
Volatility: ATR(14) 1.10 (2.0% of price) | annualised 20d 36.4%
Volume: 0.08x the 20-day average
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
Three-year record: +13.9% a year | beta to the market 0.78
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 22.6% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +54.5% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.6% of open interest (1,152,948 contracts)
Change on the week: -1.6% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 1.42B | fund size: 77.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### US banks and finance (XLF) · Sector or country — BULLISH, confidence 0.35

**Result:** REJECTED · no room for focused fund XLF under its 7% cap or the sleeve budget limit: equity 98784.11, price 56.24, existing exposure 0.00, headroom 51.55

**In the model's own words:**

> Analyst consensus: 70.7% buy rating, price target +9.9% above current; Fund fundamentals: P/E 15.26, 3‑year return +18.1% per year, yield 1.5%; Macro: upward‑sloping yield curve (+0.85) and market pricing of four Fed hikes, supportive for banks; Technical: price above 50‑day and 200‑day SMA, RSI 47.4, MACD slightly below signal

**Main reasons it gave:**
- Analyst consensus: 70.7% buy rating, price target +9.9% above current
- Fund fundamentals: P/E 15.26, 3‑year return +18.1% per year, yield 1.5%
- Macro: upward‑sloping yield curve (+0.85) and market pricing of four Fed hikes, supportive for banks
- Technical: price above 50‑day and 200‑day SMA, RSI 47.4, MACD slightly below signal

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Financial Select Sector SPDR ETF (XLF) stock price, news, quote and history](https://au.finance.yahoo.com/quote/XLF/)  
  <sub>Yahoo Finance Australia, 20 hours ago</sub>  
  State Street Financial Select Sector SPDR ETF (XLF) · 1.96% · -0.61% · 11.17% · 4.45% · 8.27% · 47.98% · 200.28%. Key events. Baseline. Advanced chart.
- [Warren Buffett & Berkshire Hathaway’s 16-Year XLF Climb](https://etfdb.com/sector-investing-content-hub/warren-buffett-berkshire-hathaway-16-year-xlf-climb/)  
  <sub>ETF Database, 19 hours ago</sub>  
  Warren Buffett, who died Tuesday at 96, built Berkshire, now XLF's largest holding. Its place in the fund began with a 2010 stock split.
- [State Street Financial Sel Sec SPDR ETF (Derivatives) to VND (XLF/VND) Today | 1 XLF to VND Live Rate & Calculator](https://www.google.com/goto?url=CAESlgEBxCJF1xggT-5CXh2m44-h5ehdQHf1aqAhDCG9FSEtho0Ab19TsW97FAIpL4AhdyZ3UihpeIugZ3HJLqiOc-bEv5L45H2260iP_uysiNvZFlJr5sHPwOLlM2PuxB_qKDMuBEAtmTYGrT_n6xuacZeelllu2E6lyfoWwHoGWYBMEvh7640ymX7tNzQl1z52ny5vi4SYY-U&gsessionid=zK6Tcmg9QMhjp5DLZ65Qp9egYPLPZNhcuol4sFKQVFNrJbik9mAErA)  
  <sub>Binance, 7 hours ago</sub>  
  Check the live XLF to VND rate today on Binance. 1 XLF = ₫1.5M, up 0.12% in the last 24h. Track the latest XLF price in VND (XLF/VND) using our crypto...
- [Property & Casualty Insurance ETF Outperforms Financial Sector in November](https://www.google.com/goto?url=CAESlwEBxCJF12O29Lldjdmk55g7wMvQi9E0oCpyW-J3OnQslO3CNCwCux8uT2nnW-o_zmCfo2BGV11XYQ-NYlBG-BNWC2WRjEzmeQDoXfE15ZclivN0RrZSEw-ytscjjLN0hoS9te7-JSSscUscE_CZVdB73NGkbpK8CDX6-SNHOKkgcT2woh6SeM6iUbVVGwSMRHpDKQhzJSRM&gsessionid=zK6Tcmg9QMhjp5DLZ65Qp9egYPLPZNhcuol4sFKQVFNrJbik9mAErA)  
  <sub>ETF Database, 19 hours ago</sub>  
  Discover how the Porter & Company property & casualty insurance ETF rose 1.9% in November, outperforming XLF and the S&P 500.
- [State Street Financial Sel Sec SPDR ETF (Derivatives) Price Today | Live XLF Price, Chart & Market Data](https://www.google.com/goto?url=CAESkgEBxCJF1wvEOU7c4eak8YvkMR_ZpdrBo7NziUdYSs7QuK1pnwCCeDoJEKLkgVw25J7xS3ZmfbGkkdcGTIczGkbWxou3zOIcRKmjpWEd81BQs1UcWpw4sClo68BvF0HCAthIiS0thxdw_qt3MF2l3CG2ZqhjM8qtT6Rim4vK3BxrRlAPda3ca1jet7J8mphpkWVS0A&gsessionid=zK6Tcmg9QMhjp5DLZ65Qp9egYPLPZNhcuol4sFKQVFNrJbik9mAErA)  
  <sub>Binance, 7 hours ago</sub>  
  1 State Street Financial Sel Sec SPDR ETF (Derivatives) currently costs $57.15, up 0.12% in the last 24h. Track the live XLF price, market cap,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 56.28 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 57.05 (-1.4%), 50d 55.99 (+0.5%), 200d 54.17 (+3.9%); 50d above 200d
Momentum: RSI(14) 47.4 | MACD 0.017 vs signal 0.087 (histogram -0.070)
Returns: 1d -1.6% | 5d -0.4% | 1m -1.6% | 3m -3.9%
52-week range: 47.81 - 59.20 (now 74.3% of the way up)
Volatility: ATR(14) 0.95 (1.7% of price) | annualised 20d 20.7%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.35</summary>

```text
Fund type: Financial
What it holds: P/E 15.26 | P/B 2.28 | P/S 3.26 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +18.1% a year | beta to the market 0.68
Cost and size: expense ratio 0.08% | net assets 53.58B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Berkshire Hathaway Inc Class B 12.7%, JPMorgan Chase & Co 11.2%, Visa Inc Class A 8.8%, Mastercard Inc Class A 6.5%, Bank of America Corp 4.1%
Sector mix: Financial services 98.2%, Technology 1.6%, Industrials 0.3%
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 43.3% of the fund by weight
Ratings by weight: buy 70.7% | hold 29.3% | sell 0.0% (mean 1.99 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.9% above the current prices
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
Shares outstanding: 883.44M | fund size: 49.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, mixed technicals, flat flows, moderate fundamentals, bullish analyst view not enough to shift call.

**Main reasons it gave:**
- Fund flows flat: share count unchanged (+0.0% week, +0.0% month)
- Macro unchanged: yields rose modestly, inflation 3.7% near target, no policy surprise
- Technicals mixed: price above 20‑day SMA (+4.4%) but below 50‑day SMA, low volume (0.1× 20‑day avg)
- Analyst view bullish: 100% buy rating, +23.9% price target for 39.6% of fund

<details><summary><b>News</b> — score +0.00</summary>

- [70 Jahre im Eis?: Polizei sucht Hinweise zu Leiche vom Hufi-Gletscher](https://www.n-tv.de/panorama/Polizei-sucht-Hinweise-zu-Leiche-vom-Hufi-Gletscher-id31605393.html)  
  <sub>n-tv.de, 6 hours ago</sub>  
  Ein roter Schal, ein rätselhafter Goldring, ein Leben, das im Eis verschwand: Der Hufi-Gletscher gibt einen Bergsteiger frei, der dort vermutlich seit...
- [Der Tag: Minus 11 bis plus 7 Grad: Eis-Grenze teilt Deutschland](https://www.n-tv.de/der_tag/Minus-11-bis-plus-7-Grad-Eis-Grenze-teilt-Deutschland-id31605344.html)  
  <sub>n-tv.de, 7 hours ago</sub>  
  Während im Osten Bayerns minus 11 Grad gemessen werden, steigt das Thermometer im Emsland auf plus 7 Grad. Dazwischen droht gefrierender Regen.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 114.44 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 109.60 (+4.4%), 50d 115.51 (-0.9%), 200d 122.02 (-6.2%); 50d below 200d
Momentum: RSI(14) 55.2 | MACD -1.450 vs signal -2.582 (histogram 1.132)
Returns: 1d +2.4% | 5d +10.1% | 1m +0.7% | 3m -9.2%
52-week range: 101.51 - 137.69 (now 35.8% of the way up)
Volatility: ATR(14) 2.73 (2.4% of price) | annualised 20d 41.9%
Volume: 0.10x the 20-day average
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
Three-year record: +29.1% a year | beta to the market 0.98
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 39.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.9% above the current prices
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
Shares outstanding: 2.55M | fund size: 291.83M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, mixed technicals, modest positive analyst view limited to 46.6% of holdings, net inflow over month but recent outflow, fundamentals stable.

**Main reasons it gave:**
- No macro surprise: yields up modestly, dollar stronger, VIX down but no shock data
- Technical: price below short-term SMAs, RSI neutral, low volume, no decisive break
- Analyst view: 57.7% buy, 0% sell, price target +12.5% for 46.6% of holdings
- Fund flows: +27.6% share count over month indicating net inflow, but -2.8% in last week
- Fundamentals: low P/E 13.4, yield 3.4%, stable performance, no major change

<details><summary><b>News</b> — score +0.00</summary>

- [iShares MSCI Poland ETF (EPOL) options chain](https://uk.finance.yahoo.com/quote/EPOL/options/?date=1805414400&straddle=false&type=all)  
  <sub>Yahoo Finance UK, 22 hours ago</sub>  
  View the basic EPOL option chain and compare options of iShares MSCI Poland ETF on Yahoo Finance.
- [Country ETF Winners And Losers Since 2024 Election And Iran War](https://seekingalpha.com/article/4974112-country-etf-winners-and-losers-since-2024-election-iran-war)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Here we take a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year...
- [My Research](https://www.google.com/goto?url=CAESugEBxCJF11_0z1NB9Nf_obkFOAaRQI30TVYgLjiZuNGCbfqhNjgS1qw2cu6RGNjBaFwnA_l2IlnwhEWCP-EEMsNS_jwdy9FwPU5d5bedupGjOu1i5qkjGUtSSvCltYXyWEdZXr0XB7H1H3golNp0bPxcJpOpO8NBBerd8LiaMHoU9MtIPTlPsgZfefL01xSdlNGc_o0r7kDSCz1KkNJOtXx7kgzNnXwsrwqGgbSMnyVIZOhoZ7yuhyiGduc&gsessionid=cu2OmcgSPeKcmUdvF6DeVRCqQvMAgQByJrfGWjCdhPb3FIX_5RhWAg)  
  <sub>Bespoke Investment Group, 24 hours ago</sub>  
  Below is a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year at...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 41.32 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 42.37 (-2.5%), 50d 43.34 (-4.7%), 200d 40.94 (+0.9%); 50d above 200d
Momentum: RSI(14) 43.2 | MACD -0.642 vs signal -0.631 (histogram -0.011)
Returns: 1d -2.0% | 5d +1.9% | 1m -3.2% | 3m -7.3%
52-week range: 33.44 - 45.76 (now 64.0% of the way up)
Volatility: ATR(14) 0.83 (2.0% of price) | annualised 20d 31.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.39 | P/B 2.08 | P/S 1.40 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +29.1% a year | beta to the market 0.85
Cost and size: expense ratio 0.59% | net assets 1.03B
What it is made of: Stocks 99.4%, Cash 0.6%
Largest holdings: PKO Bank Polski SA 15.0%, Orlen SA 12.8%, Bank Polska Kasa Opieki SA 7.0%, Powszechny Zaklad Ubezpieczen SA 6.1%, Allegro.EU SA Ordinary Shares 5.7%
Sector mix: Financial services 45.2%, Consumer cyclical 14.9%, Energy 13.2%, Basic materials 5.6%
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
Rolled up from the 5 largest holdings, 46.6% of the fund by weight
Ratings by weight: buy 57.7% | hold 42.3% | sell 0.0% (mean 2.24 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.5% above the current prices
Holdings read: PKO.WA, PKN.WA, PEO.WA, PZU.WA, ALE.WA
Recent rating changes among them: none reported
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
Share count change: 1 week: -2.8% (-29.60M) over 7d | 1 month: +27.6% (219.09M) over 30d
Shares outstanding: 24.50M | fund size: 1.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, flat fund flows, mixed technicals, slight bearish analyst view, modest fundamentals.

**Main reasons it gave:**
- Analyst view: mean rating 3.44 (sell‑leaning) and -10.2% price target
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technical indicators mixed: price above 20‑day SMA, below 200‑day SMA, MACD bullish but volume 0.04× 20‑day average
- Macro unchanged: yields modestly higher, no policy surprise, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 28.63 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 28.35 (+1.0%), 50d 28.64 (-0.0%), 200d 28.94 (-1.1%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD -0.216 vs signal -0.312 (histogram 0.097)
Returns: 1d -0.4% | 5d +4.6% | 1m -1.5% | 3m -5.7%
52-week range: 25.58 - 30.43 (now 62.9% of the way up)
Volatility: ATR(14) 0.41 (1.4% of price) | annualised 20d 21.1%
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
Three-year record: +10.9% a year | beta to the market 0.94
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

<details><summary><b>What analysts and big funds say</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score -0.30</summary>

```text
Rolled up from the 5 largest holdings, 46.5% of the fund by weight
Ratings by weight: buy 0.0% | hold 57.4% | sell 42.6% (mean 3.44 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -10.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 63.60M | fund size: 1.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral – no macro surprise, mixed technicals, flat fund flows, modest bullish analyst view covering only 29% of the fund, and fundamentals that are neither strongly positive nor negative.

**Main reasons it gave:**
- Flat fund flows (0% change) indicating no net demand
- Technical indicators mixed: price near 20‑day SMA, 50‑day SMA above 200‑day SMA, RSI 50.5, MACD slightly bullish but low volume
- No macro surprise: yields modestly higher, upward‑sloping curve, dollar up, VIX down but still elevated
- Analyst view bullish (+6.8% price target) but only covers 29% of fund weight

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.31 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 51.44 (-0.2%), 50d 51.17 (+0.3%), 200d 51.39 (-0.1%); 50d below 200d
Momentum: RSI(14) 50.5 | MACD -0.179 vs signal -0.207 (histogram 0.028)
Returns: 1d -0.1% | 5d +1.9% | 1m -2.4% | 3m -3.9%
52-week range: 46.79 - 54.72 (now 57.0% of the way up)
Volatility: ATR(14) 0.77 (1.5% of price) | annualised 20d 25.9%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Focused Region
What it holds: P/E 14.53 | P/B 2.82 | P/S 2.81 | 3y earnings growth n/a
Yield: 3.5%
Three-year record: +15.4% a year | beta to the market 1.18
Cost and size: expense ratio 0.51% | net assets 1.10B
What it is made of: Stocks 99.2%, Cash 0.8%
Largest holdings: Spotify Technology SA 11.4%, Investor AB Class B 9.9%, Volvo AB Class B 6.4%, Atlas Copco AB Class A 6.2%, Sandvik AB 4.9%
Sector mix: Industrials 44.1%, Financial services 25.0%, Communication services 15.2%, Technology 6.9%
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 4 largest holdings, 29.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +6.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 7.65M | fund size: 392.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall call; bearish technicals offset by bullish analyst outlook and solid fundamentals, but no macro surprise or net flow pressure.

**Main reasons it gave:**
- Price below 20‑day SMA (41.29) and 50‑day SMA (41.44), indicating bearish trend
- Analyst ratings 74.8% buy, weighted price target +22.3% for 45.1% of fund, showing bullish outlook but limited coverage
- Fund flows flat (0% change in share count over 1 week and 1 month), indicating no net demand
- US Treasury yields up modestly, no rate surprise; dollar up, VIX down but elevated, no macro catalyst

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 40.38 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 41.29 (-2.2%), 50d 41.44 (-2.5%), 200d 41.99 (-3.8%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD -0.463 vs signal -0.392 (histogram -0.071)
Returns: 1d -0.4% | 5d +0.7% | 1m -4.0% | 3m -8.1%
52-week range: 38.08 - 44.59 (now 35.3% of the way up)
Volatility: ATR(14) 0.62 (1.5% of price) | annualised 20d 24.3%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 17.50 | P/B 1.87 | P/S 1.23 | 3y earnings growth n/a
Yield: 2.0%
Three-year record: +14.3% a year | beta to the market 0.95
Cost and size: expense ratio 0.49% | net assets 1.57B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: SAP SE 12.7%, Siemens AG 11.4%, Allianz SE 9.9%, Siemens Energy AG Ordinary Shares 5.8%, Deutsche Telekom AG 5.3%
Sector mix: Industrials 27.2%, Financial services 23.5%, Technology 16.9%, Healthcare 7.6%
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
Rolled up from the 5 largest holdings, 45.1% of the fund by weight
Ratings by weight: buy 74.8% | hold 25.2% | sell 0.0% (mean 2.02 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.3% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; technicals are bearish, analyst coverage is bullish, but fund flows are flat and macro shows no surprise.

**Main reasons it gave:**
- Price below 20‑day (56.53), 50‑day (56.78) and 200‑day (58.23) SMAs; RSI 45.6; volume 0.03× 20‑day avg
- Analyst coverage 90.8% buy on 52.1% of fund; weighted price target +19.5% above current price
- Fund flows flat: share count unchanged (+0.0% week, +0.0% month)
- Macro: Treasury yields rose modestly (10‑yr +0.21% on week), curve upward (+0.85), VIX down but still elevated (20.15)

<details><summary><b>News</b> — score +0.00</summary>

- [My Research](https://www.bespokepremium.com/interactive/posts/think-big-blog/country-etf-winners-and-losers-since-2024-election-and-iran-war)  
  <sub>Bespoke Investment Group, 24 hours ago</sub>  
  Below is a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year at...
- [Country ETF Winners And Losers Since 2024 Election And Iran War](https://seekingalpha.com/article/4974112-country-etf-winners-and-losers-since-2024-election-iran-war)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Here we take a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 55.53 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 56.53 (-1.8%), 50d 56.78 (-2.2%), 200d 58.23 (-4.6%); 50d below 200d
Momentum: RSI(14) 45.6 | MACD -0.465 vs signal -0.469 (histogram 0.003)
Returns: 1d -1.5% | 5d +1.8% | 1m -1.5% | 3m -10.5%
52-week range: 50.70 - 63.35 (now 38.2% of the way up)
Volatility: ATR(14) 0.95 (1.7% of price) | annualised 20d 28.2%
Volume: 0.03x the 20-day average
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
Three-year record: +23.1% a year | beta to the market 0.92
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

<details><summary><b>What analysts and big funds say</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.70</summary>

```text
Rolled up from the 5 largest holdings, 52.1% of the fund by weight
Ratings by weight: buy 90.8% | hold 9.2% | sell 0.0% (mean 2.11 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 8.55M | fund size: 474.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals mixed with no decisive break, flat fund flows, modest analyst optimism.

**Main reasons it gave:**
- Fund flows flat (0% change week and month)
- Analyst coverage 49.6% with 64.8% buy rating and +1.9% price target
- Technicals mixed: price above 50‑day/200‑day SMA but below 20‑day SMA, MACD negative, low volume
- Macro unchanged: yields up modestly, no surprise data

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.58 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 64.04 (-0.7%), 50d 62.59 (+1.6%), 200d 62.02 (+2.5%); 50d above 200d
Momentum: RSI(14) 50.2 | MACD 0.073 vs signal 0.194 (histogram -0.120)
Returns: 1d -0.6% | 5d -0.7% | 1m -1.1% | 3m +0.1%
52-week range: 56.31 - 66.56 (now 71.0% of the way up)
Volatility: ATR(14) 0.79 (1.3% of price) | annualised 20d 16.7%
Volume: 0.03x the 20-day average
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
Three-year record: +13.4% a year | beta to the market 0.82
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 49.6% of the fund by weight
Ratings by weight: buy 64.8% | hold 35.2% | sell 0.0% (mean 2.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +1.9% above the current prices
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
Shares outstanding: 28.62M | fund size: 1.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows mixed signals: bullish analyst coverage (+63.8% price target for 42.3% of weight) and strong fundamentals (3‑year record +16.2%/yr, 4.4% yield) are offset by weak technicals (price below 20‑, 50‑ and 200‑day SMAs, low volume) and flat fund flows. Macro conditions are stable with modest yield rises and no data surprises. The net effect is a neutral stance.

**Main reasons it gave:**
- Analyst view: 100% buy rating, price target +63.8% for 42.3% of fund weight
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technical trend below 20‑, 50‑, 200‑day SMAs, RSI 43.4, low volume, no decisive break
- Macro: modest yield rises, VIX down 6.6% week, no data surprise
- Fund basics: strong 3‑year record (+16.2%/yr) with moderate valuation (P/E 18.38) and 4.4% yield

<details><summary><b>News</b> — score +0.00</summary>

- [Ninety One launches two actively managed equity ETFs as markets wobble](https://www.ewn.co.za/ninety-one-launches-two-actively-managed-equity-etfs-as-markets-wobble/)  
  <sub>EWN, 23 hours ago</sub>  
  Trinisha Chanka, Ninety One's actively managed ETF strategy lead, says the timing of the launch, just a week after US tech shares took a hammering,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 61.29 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 62.33 (-1.7%), 50d 64.51 (-5.0%), 200d 65.09 (-5.8%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD -1.151 vs signal -1.204 (histogram 0.053)
Returns: 1d +0.2% | 5d +2.4% | 1m -4.7% | 3m -10.0%
52-week range: 55.33 - 71.61 (now 36.6% of the way up)
Volatility: ATR(14) 1.12 (1.8% of price) | annualised 20d 32.9%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.60</summary>

```text
Fund type: Focused Region
What it holds: P/E 18.38 | P/B 2.46 | P/S 1.73 | 3y earnings growth n/a
Yield: 4.4%
Three-year record: +16.2% a year | beta to the market 1.13
Cost and size: expense ratio 0.50% | net assets 597.52M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ASML Holding NV 21.9%, ING Groep NV 8.6%, Prosus NV Ordinary Shares - Class N 4.7%, ASM International NV 3.8%, Nebius Group NV Shs Class-A- 3.4%
Sector mix: Technology 30.4%, Financial services 21.1%, Consumer defensive 11.8%, Industrials 11.0%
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
Rolled up from the 5 largest holdings, 42.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +63.8% above the current prices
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
Shares outstanding: 5.55M | fund size: 340.16M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, mixed technicals, flat fund flows, and a bullish analyst view limited to ~38% of the fund lead to a neutral overall stance.

**Main reasons it gave:**
- Analyst ratings: 100% buy on top 5 holdings (37.7% weight) with a +51.2% price target
- Technical indicators mixed: price above 20‑day SMA (+2.9%) but below 50‑day and 200‑day SMAs; RSI 49.1 (neutral); MACD line above signal; volume at 0.11× 20‑day average
- Fund flows flat over the past month (no net creations/redemptions), indicating no strong conviction
- Macro backdrop: Treasury yields rose across the curve, dollar index up +1.36% on the week, VIX down but still elevated; no surprise data releases

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 92.56 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 89.95 (+2.9%), 50d 101.76 (-9.0%), 200d 95.77 (-3.4%); 50d above 200d
Momentum: RSI(14) 49.1 | MACD -3.134 vs signal -4.415 (histogram 1.281)
Returns: 1d +1.5% | 5d +10.9% | 1m -5.8% | 3m -16.0%
52-week range: 60.03 - 118.00 (now 56.1% of the way up)
Volatility: ATR(14) 4.86 (5.2% of price) | annualised 20d 106.0%
Volume: 0.11x the 20-day average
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
Three-year record: +32.7% a year | beta to the market 1.35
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

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 37.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.33 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +51.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 85.00M | fund size: 7.87B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; bullish analyst view offset by flat fund flows, modest technicals, and no macro surprise.

**Main reasons it gave:**
- Analyst view: 100% buy rating on top holdings with +15.4% price target
- Fund flows flat: share count unchanged over week and month
- Technicals: price above 20d, 50d, 200d SMAs but low volume
- Macro: yields up and rate hikes expected, no surprise data

<details><summary><b>News</b> — score +0.00</summary>

- [EWU: Decent Macro Backdrop, But No Compelling Incentive To Pursue Otherwise (NYSEARCA:EWU)](https://seekingalpha.com/article/4974345-ewu-decent-macro-backdrop-but-no-compelling-incentive-to-pursue-otherwise)  
  <sub>6 hours ago</sub>  
  EWU ETF's UK GDP growth is expected at 1.5%-1.6% in 2026, set against 3.6% inflation and possible 2027 rate hikes; it trades at roughly 12x earnings..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.10</summary>

```text
Last close 47.32 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 46.92 (+0.9%), 50d 47.06 (+0.6%), 200d 47.05 (+0.6%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD -0.149 vs signal -0.260 (histogram 0.112)
Returns: 1d -0.4% | 5d +2.6% | 1m +0.0% | 3m -2.8%
52-week range: 42.73 - 49.39 (now 68.9% of the way up)
Volatility: ATR(14) 0.64 (1.3% of price) | annualised 20d 20.5%
Volume: 0.05x the 20-day average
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
Three-year record: +16.9% a year | beta to the market 0.66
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 36.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 67.80M | fund size: 3.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, flat fund flows, technicals weak, but analyst view bullish without decisive catalyst.

**Main reasons it gave:**
- Fund flows flat: share count unchanged (+0.0% week, +0.0% month)
- Price below 20‑day, 50‑day, and 200‑day SMAs (73.54 vs 74.90, 74.12, 75.85)
- No macro surprise: yields up modestly, inflation 3.7% near target, VIX 20.15
- Analyst consensus 100% buy with +13.5% price target, but technicals remain weak

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 73.54 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 74.90 (-1.8%), 50d 74.12 (-0.8%), 200d 75.85 (-3.0%); 50d below 200d
Momentum: RSI(14) 45.6 | MACD -0.465 vs signal -0.323 (histogram -0.142)
Returns: 1d -0.9% | 5d +0.3% | 1m -1.6% | 3m -4.5%
52-week range: 67.45 - 81.23 (now 44.2% of the way up)
Volatility: ATR(14) 1.49 (2.0% of price) | annualised 20d 20.7%
Volume: 0.07x the 20-day average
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
Three-year record: +8.5% a year | beta to the market 0.99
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.5% above the current prices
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
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technicals: price above 20‑day SMA (+10.1%) but below 50‑day and 200‑day SMA, low volume (0.19× 20‑day avg)
- Macro: US yields rose modestly, dollar up 1.36% on the week, VIX down but no surprise
- Fundamentals: low P/E 10.36, strong 3‑yr record (+36.3%/yr) but high beta 2.62

<details><summary><b>News</b> — score +0.00</summary>

- [Country ETF Winners And Losers Since 2024 Election And Iran War](https://seekingalpha.com/article/4974112-country-etf-winners-and-losers-since-2024-election-iran-war)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Here we take a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year...
- [Franklin FTSE South Korea ETF (FLKR) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/FLKR/)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest Franklin FTSE South Korea ETF (FLKR) stock quote, history, news and other vital information to help you with your stock trading and...
- [My Research](https://www.google.com/goto?url=CAESuwEBxCJF10kEHdkYZmbL7NGOOgaiC1dYzQLqXEs3SpVrSC74rrsz0uHeGdAsyDNzBl1sa7DT-JxNKPDKEIeBQMPtDUVf5cFcAYjEFN6I_okfoHjNH1QAvt5Q8X8_V3rXrip1KnpyoAiHRR0Fal-ybwLwMfS3s_KGZ72FfpE6v6luwfL3zGadnL6qfefF1hOiwpB9YGKW9h3lzxLD0R4LSdXqRfxf8uYe_4pT07GZe_SjYDXpc2hQuNWPU0NH&gsessionid=VzUnQ-uLdiVr4W4CtNqgsfuByT2yM-Gj4otQQTW5xDiP9Zxt0h03tg)  
  <sub>Bespoke Investment Group, 24 hours ago</sub>  
  Below is a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year at...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXx0XDkPVx3GL8uogk2ZJRVMs6wPct9Cfmew0mdhUf9b8COf4OqY74nkuHDzSbTA5ZGBmMKL29pNyTd96C0xysO6YBiOT19CP-9Z7wr6TkSpST1MlkguDCqQ&gsessionid=VzUnQ-uLdiVr4W4CtNqgsfuByT2yM-Gj4otQQTW5xDiP9Zxt0h03tg)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Asian equities mixed amid regional services PMI releases; gold slips below $3,650, and Bitcoin extends drop](https://www.google.com/goto?url=CAES3QEBxCJF13wkKlNU9i9_eyOf-nHAcc96NacuM3AQ9eafo2i7Lpgq-KiVieckgPuMio1skC2tldA0P-NnIzXMCRmi7qLa2Dj3ZtrYVgMTPZJtkyjOQ6HzWkldIehSypQGdcJ4gg_ORpX4Hx5-hB4dWYupIjSktxvt2Ll0vhqs1hoBIfAUVWKcYRSqvl256eWbU5mlleqiLnN9_QrlXJAne0LbQOh2PAErPYEBz2o9UDFTVbXSjgnihZdxBsn3hScQK5ts0T21IM1-4IE8T_kWUduOOPBWcUF-f5yvmlMbVA&gsessionid=VzUnQ-uLdiVr4W4CtNqgsfuByT2yM-Gj4otQQTW5xDiP9Zxt0h03tg)  
  <sub>Seeking Alpha, 8 hours ago</sub>  
  Asian equity markets traded mixed on Thursday, with strong gains in Japan, South Korea, and Australia offsetting modest declines across Greater China.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 152.95 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 138.94 (+10.1%), 50d 156.31 (-2.2%), 200d 164.77 (-7.2%); 50d below 200d
Momentum: RSI(14) 55.9 | MACD -2.509 vs signal -5.626 (histogram 3.117)
Returns: 1d +3.1% | 5d +18.4% | 1m -1.4% | 3m -15.3%
52-week range: 88.58 - 219.20 (now 49.3% of the way up)
Volatility: ATR(14) 7.21 (4.7% of price) | annualised 20d 86.1%
Volume: 0.19x the 20-day average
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
Three-year record: +36.3% a year | beta to the market 2.62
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 75.60M | fund size: 11.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall due to flat fund flows, no macro surprise, technicals below all SMAs, and limited analyst coverage despite bullish ratings.

**Main reasons it gave:**
- Analyst coverage: 41.8% of fund, 100% buy rating, price target +32% above current
- Fund flows: flat (0% change week and month)
- Technicals: price below 20‑day, 50‑day, and 200‑day SMAs, low volume (0.06x 20‑day avg)
- Macro: yields up modestly (3‑month +0.05%, 5‑year +0.23% this week), no surprise data

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 61.12 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 62.42 (-2.1%), 50d 63.38 (-3.6%), 200d 67.09 (-8.9%); 50d below 200d
Momentum: RSI(14) 46.5 | MACD -1.173 vs signal -1.263 (histogram 0.089)
Returns: 1d +0.0% | 5d +3.5% | 1m -3.0% | 3m -14.9%
52-week range: 56.26 - 81.60 (now 19.2% of the way up)
Volatility: ATR(14) 1.62 (2.6% of price) | annualised 20d 39.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.65 | P/B 1.96 | P/S 1.68 | 3y earnings growth n/a
Yield: 8.2%
Three-year record: +20.5% a year | beta to the market 1.12
Cost and size: expense ratio 0.59% | net assets 438.81M
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Anglogold Ashanti PLC 11.3%, Naspers Ltd Class N 8.4%, Gold Fields Ltd 8.2%, Firstrand Ltd 7.5%, Standard Bank Group Ltd 6.4%
Sector mix: Financial services 36.0%, Basic materials 35.9%, Consumer cyclical 13.0%, Communication services 7.2%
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
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.2% above the current prices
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
Shares outstanding: 7.90M | fund size: 482.85M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed evidence: strong analyst buy rating (+17% price target) versus significant outflows (-10% share count in a month) and macro headwinds (rising yields, stronger dollar). Technicals show short‑term upside but price remains below 50‑day and 200‑day SMA with low volume, suggesting no decisive break.

**Main reasons it gave:**
- Analyst coverage of top holdings (42% weight) shows 100% buy rating and +17% price target
- Fund flows: -10% share count over past month indicating net redemptions
- Technicals: price above 20‑day SMA but below 50‑day and 200‑day SMA, MACD histogram positive, volume 0.21× 20‑day average
- Macro: Treasury yields up (10‑yr +0.21% on week) and dollar index +1.36% on week, both negative for gold price

<details><summary><b>News</b> — score +0.00</summary>

- [GDX: Beware The Value Trap (NYSEARCA:GDX)](https://seekingalpha.com/article/4974217-gdx-beware-the-value-trap)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  VanEck Gold Miners ETF looks cheap at 6x EV/EBITDA and 12x earnings, but trailing profits reflect peak gold prices and cheaper energy. GDX risks a...
- [Gold Miners ETF Climbs 16% in Under Two Weeks as Precious Metals Rebound](https://www.tradingview.com/news/prnewswire:b285555eff3d9:0-gold-miners-etf-climbs-16-in-under-two-weeks-as-precious-metals-rebound/)  
  <sub>TradingView, 1 hour ago</sub>  
  TORONTO, Dec. 3, 2026 /CNW/ -- Canada News Group News Commentary - Precious metals miners have bounced back hard since late November. The VanEck Gold Miners...
- [GDXY: Eroding Rapidly, And The Underlying Faces A Tough Year Ahead](https://www.google.com/goto?url=CAESzAEBxCJF1_A1jMQkuTBQvV5oQF4kOsa1oHxUFi0MpV2uTIDQ5HmFygA0XDJbIOGHvVROqRnTIPIzApEsAaBhQuAUwtSTwTYPLMFOd-VNZ9yYUAR6HVgCuC5B5kU_rCLnxCGPKEa2euUuwGbl6CE_LpF9W2X09Zo2a3toetZuy7uDJx75JWniuuunu4U_JePL-uGCMTR5th2VTTSwBRjcp1O2IO33WZ0704umoBXouENFmbisvsdsEZhxvIN68RwuumBzdCSMiR5LJ1R2uFM&gsessionid=R2n7W3_ZSACGfw-bpmNMFBGNCoIDP75Cs8dwhNGMbPjbi5eJCMREaw)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  YieldMax Gold Miners Option Income Strategy ETF's NAV has fallen 58% since launch despite GDX gaining 110%. I rate the GDXY ETF as Strong Sell.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 82.23 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 79.45 (+3.5%), 50d 83.07 (-1.0%), 200d 88.07 (-6.6%); 50d below 200d
Momentum: RSI(14) 53.9 | MACD -1.532 vs signal -2.401 (histogram 0.869)
Returns: 1d +3.3% | 5d +11.3% | 1m +6.0% | 3m -19.0%
52-week range: 68.40 - 115.84 (now 29.1% of the way up)
Volatility: ATR(14) 3.51 (4.3% of price) | annualised 20d 61.5%
Volume: 0.21x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.40</summary>

```text
Fund type: Equity Precious Metals
What it holds: P/E 12.25 | P/B 2.71 | P/S 3.99 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +36.5% a year | beta to the market 0.98
Cost and size: expense ratio 0.51% | net assets 23.82B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Newmont Corp 11.6%, Agnico Eagle Mines Ltd 11.3%, Barrick Mining Corp 8.2%, Wheaton Precious Metals Corp 5.5%, Franco-Nevada Corp 5.5%
Sector mix: Basic materials 100.0%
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 42.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.68 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.0% above the current prices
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
Share count change: 1 week: -8.6% (-2.35B) over 7d | 1 month: -10.3% (-2.88B) over 30d
Shares outstanding: 304.60M | fund size: 25.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Treasury yields rose modestly (+0.05 to +0.23) with no policy surprise
- MACD positive (+0.794) but volume 0.07x 20‑day average, no decisive break
- Fund flows flat (share count change 0% week/month)
- Analyst consensus 100% buy with +29% price target, but no macro catalyst

<details><summary><b>News</b> — score +0.00</summary>

- [iShares Expanded Tech-Software ETF (Derivatives) to THB (IGV/THB) Today | 1 IGV to THB Live Rate & Calculator](https://www.binance.com/en-UZ/price/ishares-expanded-tech-software-etf-derivatives/THB)  
  <sub>Binance, 7 hours ago</sub>  
  Check the live IGV to THB rate today on Binance. 1 IGV = ฿ 3.4K, up 1.94% in the last 24h. Track the latest IGV price in THB (IGV/THB) using our crypto...
- [The NSA Warning Could Send Software Exposure Down Very Different ETF Paths](https://simplywall.st/etfs/us/bats-igv/news/the-nsa-warning-could-send-software-exposure-down-very-diffe)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Three funds, one theme, very different portfolios. That is the question you are really answering when you compare how IGV, HACK and XLK give you software...
- [What Does the iShares Expanded Tech-Software Sector ETF (BATS:IGV) Hold Among Software Companies?](https://www.google.com/goto?url=CAESxwEBxCJF16vk9xHCxT54u-v8R_ieQVJgEbUYZR1Ya-5eBhiWUMFPXGs31oXod_KKC1NxgyN4j3ETEnS_SDAQ5jsW7tFD4cC3wz6sL87ypcqxRdJ8CeDoxI1dWbXqEQWujtx5ffT7M1-iHr7JgbN7X6VWl9R7FbLNcVwatmNgYvpkKNOll5alb4tN3W_-G-lEVGCr7uxaffGzR7_wHfBxT5CufOV4OZpy8zPqQMfX-zj0sebj3Dl1g88cDm7q4Vq4HbMzziWGsKIj&gsessionid=0AWGkX85_7tckrtUMdFLe0wBNxs1jjuPXvPGUe3vNfdhW4-5FsEz6A)  
  <sub>Kalkine, 8 hours ago</sub>  
  What Does the iShares Expanded Tech-Software Sector ETF (BATS:IGV) Hold Among Software Companies?
- [Noteworthy ETF Outflows: IGV, ADBE, NOW, CDNS](https://www.google.com/goto?url=CAEShAEBxCJF18buIeJnlPZqRSjcvoCGJS95wfrxwdIwVQ58xcNA0azlx7XIsD6i7OVKu_YvZGcupNeoGcRn4Zvp6dsJkZQ0EjD7VITO6lEK91PFngFMXoMcwLqWC4tmEKVV_gl7yaV2GZxE6QDtAQ3TZBnHoQeL-P_VIdAEgkyp9oed-Rrqy9E&gsessionid=0AWGkX85_7tckrtUMdFLe0wBNxs1jjuPXvPGUe3vNfdhW4-5FsEz6A)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the iShares Expanded...
- [iShares Expanded Tech-Software ETF (Derivatives) Price Today | Live IGV Price, Chart & Market Data](https://www.google.com/goto?url=CAESjQEBxCJF12sOTH7Vt5DBt8uW5x2ZARhfTJ9E14D-5hHeCrqId3vJD0mWHOn_f1ysrREDMXEoX5N50Y0M3FXcyYjIO2QLoknP-mU2o5eeLd3_LWyBgygheONyMLf-H-opI7PF033euuEd8EenrHUsIt32tavDrY3KNy00qFlnQJU-LOdouC4CPrueFOSMGgY&gsessionid=0AWGkX85_7tckrtUMdFLe0wBNxs1jjuPXvPGUe3vNfdhW4-5FsEz6A)  
  <sub>Binance, 7 hours ago</sub>  
  1 iShares Expanded Tech-Software ETF (Derivatives) currently costs $100.49, up 1.92% in the last 24h. Track the live IGV price, market cap, historical chart...
- [BlackBerry Stock Rallies 40%, Leaving Software Giants Far Behind](https://www.google.com/goto?url=CAEStgEBxCJF178DHTTJEArW23PPJ5gManJd-LdhBfnzeva3boXXVMN2sy1_m_3X_DFZQphI5l3ixKQ-iSw76ovx1OFrUnBcM3V-yzF6or9XtYBR6f7kvgFEp7sCgOm5NZV1P62Fu72JdGi1dkBor-qfZaH__DVFXMdw4lCOa0zN9lFK3qCxJRcYITb-jajTO3DOYzANjKC-l91Xt4Dcjq1vzDAZNVdixrJytHBhoaKk8eeazjlLncsoRg&gsessionid=0AWGkX85_7tckrtUMdFLe0wBNxs1jjuPXvPGUe3vNfdhW4-5FsEz6A)  
  <sub>Benzinga, 18 hours ago</sub>  
  BlackBerry shares surged 39% as QNX won an unnamed Japanese automaker deal, outperforming software stocks ahead of Dec. 18 earnings.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 101.22 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 98.37 (+2.9%), 50d 104.15 (-2.8%), 200d 95.03 (+6.5%); 50d above 200d
Momentum: RSI(14) 52.4 | MACD -1.420 vs signal -2.214 (histogram 0.794)
Returns: 1d +0.8% | 5d +6.5% | 1m -1.4% | 3m -5.4%
52-week range: 74.67 - 112.67 (now 69.9% of the way up)
Volatility: ATR(14) 3.02 (3.0% of price) | annualised 20d 35.9%
Volume: 0.07x the 20-day average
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
Three-year record: +7.9% a year | beta to the market 1.25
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 42.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +29.1% above the current prices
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
Shares outstanding: 12.50M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; mixed signals from macro, technicals, flows, and analyst coverage.

**Main reasons it gave:**
- Fund flows: -9.7% outflow over 1 month
- Macro: upward sloping yield curve (+0.85) and US dollar index up 1.36% on the week
- Technical: price above 20d, 50d, 200d SMAs but low volume (0.10x 20‑day avg) and MACD histogram negative
- Analyst view: 100% buy rating on top holdings with +12.7% price target, covering only 24.8% of fund

<details><summary><b>News</b> — score +0.00</summary>

- [Technical Analysis of UBS (Irl) Fund Solutions PLC - UBS MSCI INDIA SF UCITS ETF Accum USD (SIX:INDA)](https://www.tradingview.com/symbols/SIX-INDA/technicals/)  
  <sub>TradingView, 15 hours ago</sub>  
  Which technical analysis tools can be used to analyze UBS (Irl) Fund Solutions PLC - UBS MSCI INDIA SF UCITS ETF Accum USD? Check out various oscillators,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 52.44 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 52.05 (+0.7%), 50d 49.12 (+6.8%), 200d 49.06 (+6.9%); 50d above 200d
Momentum: RSI(14) 60.3 | MACD 1.082 vs signal 1.159 (histogram -0.077)
Returns: 1d -0.7% | 5d -1.4% | 1m +7.7% | 3m +5.0%
52-week range: 45.42 - 54.56 (now 76.8% of the way up)
Volatility: ATR(14) 0.62 (1.2% of price) | annualised 20d 14.7%
Volume: 0.10x the 20-day average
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
Three-year record: +4.8% a year | beta to the market 0.61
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 24.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.7% above the current prices
Holdings read: HDFCBANK.NS, ICICIBANK.NS, RELIANCE.NS, BHARTIARTL.NS, INFY.NS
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
Share count change: 1 week: -0.6% (-36.82M) over 7d | 1 month: -9.7% (-623.15M) over 30d
Shares outstanding: 110.64M | fund size: 5.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, mixed technicals, flat fund flows, and solid but not decisive fundamentals. Analyst coverage is strongly bullish but not enough to outweigh the lack of demand and mixed technical signals.

**Main reasons it gave:**
- Analyst coverage: 90.9% buy rating, weighted price target +18.1% above current price
- Fund flows: share count unchanged (0% change) over the past week and month
- Technicals: price above 20‑day, 50‑day, and 200‑day SMAs, but 50‑day SMA below 200‑day SMA; volume 0.05× 20‑day average
- Macro: Treasury yields rose across the curve (+0.05% to 3‑month, +0.23% to 5‑year, +0.21% to 10‑year); VIX at 20.15, still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [11 Highly Rated Stocks in a Red-hot Sector That Often Gets Overlooked](https://www.moomoo.com/news/post/1006458805/11-highly-rated-stocks-in-a-red-hot-sector-that)  
  <sub>Moomoo, 20 hours ago</sub>  
  ByPhilip van Doorn and Tomi Kilgore Investors are moving toward a group of slower-growing companies whose profit margins are expected to improve greatly...
- [Transportation stocks are having a banner year. These 11 stocks get high marks from analysts.](https://www.marketwatch.com/story/11-highly-rated-stocks-in-a-red-hot-sector-that-often-gets-overlooked-2a2a4290)  
  <sub>MarketWatch, 20 hours ago</sub>  
  Investors are moving toward a group of slower-growing companies whose profit margins are expected to improve greatly over the next two years amid signs the...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 83.57 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 82.49 (+1.3%), 50d 81.24 (+2.9%), 200d 82.11 (+1.8%); 50d below 200d
Momentum: RSI(14) 55.4 | MACD 0.358 vs signal 0.191 (histogram 0.167)
Returns: 1d -0.6% | 5d +2.2% | 1m +1.1% | 3m -0.0%
52-week range: 72.18 - 90.01 (now 63.9% of the way up)
Volatility: ATR(14) 1.62 (1.9% of price) | annualised 20d 27.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Industrials
What it holds: P/E 19.04 | P/B 4.01 | P/S 1.38 | 3y earnings growth n/a
Yield: 0.9%
Three-year record: +11.2% a year | beta to the market 1.24
Cost and size: expense ratio 0.37% | net assets 2.00B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Union Pacific Corp 18.7%, Uber Technologies Inc 13.8%, CSX Corp 10.0%, United Parcel Service Inc Class B 4.9%, Norfolk Southern Corp 4.8%
Sector mix: Industrials 85.3%, Technology 14.7%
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
Rolled up from the 5 largest holdings, 52.2% of the fund by weight
Ratings by weight: buy 90.9% | hold 9.1% | sell 0.0% (mean 1.87 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 15d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 2.80M | fund size: 234.01M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, technicals bearish but no decisive break, modest bullish signals from flows and fundamentals not enough to tilt.

**Main reasons it gave:**
- No macro surprise: yields rose modestly, inflation 3.7% in line with expectations
- Technical downtrend: price below 20d/50d/200d SMAs, RSI 29.7, but no decisive break on heavy volume
- Fund flows show strong inflows (+12.4% share count in month) indicating demand
- Analyst view thin (5.9% coverage) with neutral hold rating and +21% price target
- Fund fundamentals: low P/E 12.17, P/B 1.26 suggest modest attractiveness

<details><summary><b>News</b> — score +0.00</summary>

- [Rising Rates Favor Banks? KRE Usually Lagged The Market](https://www.trefis.com/stock/usb/articles/630567/rising-rates-favor-banks-kre-usually-lagged-the-market/2026-12-02)  
  <sub>Trefis, 23 hours ago</sub>  
  If you own a regional bank fund because short-term interest rates are climbing again, the record does not back that reason. The 2-year Treasury yield rose...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 66.33 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 70.65 (-6.1%), 50d 70.78 (-6.3%), 200d 71.08 (-6.7%); 50d below 200d
Momentum: RSI(14) 29.7 | MACD -1.000 vs signal -0.602 (histogram -0.398)
Returns: 1d -3.1% | 5d -5.0% | 1m -9.0% | 3m -11.4%
52-week range: 62.62 - 77.93 (now 24.3% of the way up)
Volatility: ATR(14) 1.40 (2.1% of price) | annualised 20d 19.7%
Volume: 1.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.25</summary>

```text
Fund type: Financial
What it holds: P/E 12.17 | P/B 1.26 | P/S 3.63 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +16.3% a year | beta to the market 0.97
Cost and size: expense ratio 0.35% | net assets 4.01B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Glacier Bancorp Inc 1.2%, United Community Banks Inc 1.2%, Texas Capital Bancshares Inc 1.2%, Bank OZK 1.2%, Eastern Bankshares Inc Ordinary Shares 1.2%
Sector mix: Financial services 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.25</summary>

_Not available today._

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

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.15</summary>

```text
Rolled up from the 5 largest holdings, 5.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 0.0% | hold 100.0% | sell 0.0% (mean 2.62 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.0% above the current prices
Holdings read: GBCI, UCB, TXCP, OZK, EBC
Recent rating changes among them:
  - GBCI: 2026-10-26 Piper Sandler: main, Overweight -> Overweight
  - UCB: 2026-10-21 Stephens & Co.: main, Overweight -> Overweight
  - TXCP: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - OZK: 2026-10-30 Keefe, Bruyette & Woods: main, Market Perform -> Market Perform
  - EBC: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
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
Share count change: 1 week: +1.3% (48.55M) over 7d | 1 month: +12.4% (424.97M) over 30d
Shares outstanding: 58.15M | fund size: 3.86B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: analyst coverage is bullish but limited to ~45% of holdings, while recent fund outflows are sizable and technicals show a longer‑term downtrend. Macro data show no surprise, and no decisive technical break on volume.

**Main reasons it gave:**
- Fund flows: -8.0% share count over 1 month (outflows)
- Analyst coverage: 100% buy rating on 45.3% of holdings, price target +16.7% above current price
- Technicals: price below 200‑day SMA (35.76 vs 37.52) and 50‑day SMA below 200‑day SMA, indicating downtrend
- Macro: US Treasury yields up across curve, 10‑year at 5.06% (+0.21% week)

<details><summary><b>News</b> — score +0.00</summary>

- [XASB ETF Holdings List — FWB:XASB](https://www.tradingview.com/symbols/FWB-XASB/holdings/)  
  <sub>TradingView, 2 hours ago</sub>  
  Explore Xtrackers II SICAV - Xtrackers II Salam USD Global Aggregate Sukuk UCITS ETF -1D- Distribution holdings with weight, market value, and other helpful...
- [My Research](https://www.bespokepremium.com/interactive/posts/think-big-blog/country-etf-winners-and-losers-since-2024-election-and-iran-war)  
  <sub>Bespoke Investment Group, 24 hours ago</sub>  
  Below is a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year at...
- [Country ETF Winners And Losers Since 2024 Election And Iran War](https://www.google.com/goto?url=CAESoAEBxCJF196SDCotZ83MmUMfqVdyrRLBWxyxwfVzK4G1TXCXEc67G2ti_Zq3SJXFac9q0LDLeT8zEQObKL0NzhBs_joEKrEsbSKC8p1PUkSM2fVviBWHDXxkxXNIsC8q6e9Iqrj98s1MIUo2NGGQvYLOGNJwRU88n-Qcd4mjsRYnrmjAjgtrmgAMfA3PULS3nslBfc-ZHYBfACXa9WfMknHK&gsessionid=N-eNccWZ4XM4oNx6nFE4AF1dB_z9wdVScfeWTKok6qAE7yS9waJReA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Here we take a look at total returns for 40+ country ETFs over two time frames: since the 2024 Presidential Election and since the Iran War began this year...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 35.76 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 35.43 (+0.9%), 50d 35.43 (+1.0%), 200d 37.52 (-4.7%); 50d below 200d
Momentum: RSI(14) 57.4 | MACD 0.022 vs signal -0.048 (histogram 0.071)
Returns: 1d +0.2% | 5d +2.4% | 1m +4.2% | 3m -7.2%
52-week range: 33.69 - 40.63 (now 29.9% of the way up)
Volatility: ATR(14) 0.33 (0.9% of price) | annualised 20d 11.2%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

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
Rolled up from the 5 largest holdings, 45.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.7% above the current prices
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
Share count change: 1 week: -1.7% (-9.57M) over 7d | 1 month: -8.0% (-48.58M) over 30d
Shares outstanding: 15.70M | fund size: 561.65M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; bearish technicals and outflows offset bullish analyst view and attractive fundamentals.

**Main reasons it gave:**
- Technical: price below 20-day, 50-day and 200-day SMAs, RSI 37.7, low volume
- Fund flows: net outflows of -2.8% in one week and -6.3% in one month
- Analyst view: 100% buy rating on top holdings with +73% price target, covering 32.6% of fund
- Fundamentals: low valuation (P/E 11.09) and modest yield 2.2%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 47.00 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 48.65 (-3.4%), 50d 50.06 (-6.1%), 200d 54.22 (-13.3%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -0.902 vs signal -0.925 (histogram 0.023)
Returns: 1d -1.4% | 5d +1.2% | 1m -4.9% | 3m -13.6%
52-week range: 46.02 - 64.26 (now 5.4% of the way up)
Volatility: ATR(14) 0.76 (1.6% of price) | annualised 20d 21.1%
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
Three-year record: +6.8% a year | beta to the market 0.47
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 32.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +73.0% above the current prices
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
Share count change: 1 week: -2.8% (-157.67M) over 7d | 1 month: -6.3% (-363.42M) over 30d
Shares outstanding: 114.77M | fund size: 5.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: strong bullish analyst coverage is offset by mixed technicals, flat fund flows, and high valuation fundamentals in a macro environment with rising yields and elevated volatility.

**Main reasons it gave:**
- Analyst coverage: 100% buy rating and +51% price target (covers 46.4% of fund)
- Technicals: price below 50‑day (527.80) and 200‑day (526.77) SMA, low volume (0.07× 20‑day avg), RSI 46.2
- Macro: Treasury yields rose across the curve (+0.05 to +0.23), VIX at 20.15, no policy surprise
- Fund flows: share count flat over past month (0% change), indicating no net inflows
- Fundamentals: high valuation multiples (P/E 28.22, P/B 9.76) and strong three‑year record (+43.2% annualized)

<details><summary><b>News</b> — score +0.00</summary>

- [Top Semiconductor ETFs to Buy Before 2026 Ends](https://www.tradingview.com/news/zacks:442029c90094b:0-top-semiconductor-etfs-to-buy-before-2026-ends/)  
  <sub>TradingView, 3 hours ago</sub>  
  The semiconductor industry has delivered a wild ride for stock market investors in 2026. After a blistering start that saw the Philadelphia Semiconductor...
- [The Market Has Bounced, The AI Infrastructure Trade Hasn't - The Real Recovery Could Still Be Ahead](https://seekingalpha.com/article/4974371-the-market-has-bounced-the-ai-infrastructure-trade-hasnt)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  The bull case for SMH ETF's AI infrastructure recovery: funded demand and earnings support catch-up after it regained only a quarter of its pullback.
- [SMH vs. SOXX: Nvidia is the Tiebreaker Right Now](https://www.google.com/goto?url=CAESwQEBxCJF1-grj4zs1stDRQwQ2lPZhdW3IM9pZ9HbpKxXPhFm2Lh0Zb9xTE75SUZi-sfetUrfcHRGskPjg4swSlsSbfvLqSAeoQsc571UCLdGrqiUdwKqMqOCnFRvlUJigOSOnBodqjZPC6G4Ton2ZYtAzJKyMWcIdI9RLrMjslx0nmfFmlLrnggpH28VfQBwwLrVoxCeZq8WSsijthJ4IvtpX639AcyOQCuxjl7zYSb8FRJGv4ov1j-kwtZCtqBM4MfP&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>The Globe and Mail, 17 hours ago</sub>  
  Two of the industry's biggest semiconductor-related exchange-traded funds — the VanEck Semiconductor ETF(NASDAQ:SMH) and the iShares Semiconductor...
- [SMH Just Had Its Longest Losing Streak of 2026. Here's Why I'm Treating It as the Best Sale of the Year.](https://www.google.com/goto?url=CAESzgEBxCJF17BHGUSKFjWtrijSv7I3KrSJmMP5wkzg3jbKKsAsG9TKXcYON8NwGfeK9VSXDP1Vh4shgq1_GtUhNA4SD9DO0E1QZkv7gl3mEc1apuR9qX7yWWZ7iNMgZ3rP9lNM_6zxRzr-TKlll08VBXe-vKoFU6Z8niFIr5J5VDINzx99GqSa8CuszjZOP5rORjQ0XMGK1W6fXChWMWXJzgBB-sLoodmNygKdbY7LVGxr2CsgwVSAR46cH5JolLCtxHuaFHqJDe8aOLsDEUWksg&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>The Motley Fool, 15 hours ago</sub>  
  Few ETFs have better long-term performance than this one.
- [Options Whale Alert: $1.58M Bullish Long Call Opened on $SMH](https://www.google.com/goto?url=CAESnQEBxCJF18PP0doYY6LuAs1cLwolhW7AaLW5xrB9hoFAUXS4lVZvylGEHGszi3ql7ZjwW3HEQv-8F8s4HJphDMlbN_yswj5HtuR5ywn608kAdA6RPLSiMCXwU9JEhueTgsWPjBnf8Acyvc51cCbsOZ5y23U69_eZE9vhIZn5vpEHRCq9CuEO7SfjA0dXaVnjXx_Mz9o1xYI_6exse-HO&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>Moomoo, 15 hours ago</sub>  
  VanEckSemiconductor ETF(SMH.US)$ closed down 2.51% at $455.42. A trader bought 1221 Sep 17, 2027 $690.00 calls to open a Long Call.
- [Chip Stocks Just Had Their Best Start to December Since 1997](https://www.google.com/goto?url=CAESpAEBxCJF1-sSrPEl9yYp7B5cZ4pl0KjZRr6QJ-vtmUzHr5QkYXWRtNP7PT44I0b0Bxy10yTKxfau-94cXoB77cZioIbbgcEj8fQ3gTL4bHvyKnDE1DwBt8fW8VgTtWtqi2nkjz6KOuS0RDuP6gwKVOoCygy-_YCb8gvx-8QrLoXltEP6oUGfE_ZNnWhASVfHqX_PqloVFbHww1FqowVSzQE1_97EMQ&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  SOXX jumped 5% and SMH 4% as chip stocks posted their best first December session since 1997, rebounding from steep October and November losses.
- [VanEck’s semiconductor ETF has fallen 27% since October but has averaged a 25.7% annualized return over 15 years.](https://www.google.com/goto?url=CAEShAEBxCJF15WYxwOOMA5nwXUKOj0ui6etIecf-HPxiaPub-mbKeXgHE3K0ytEkGk3F7FB6gTc3CSb6GtUTt3bMW9H-clN89IljnXsH-kPGFNU5R9Gsx4prUxeqv5Cfrb3DyuEPQyRtdd59VHPUiEMl36DBhH_6rW4OV10jnjXkUyzkXQMlno&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>Pluang, 15 hours ago</sub>  
  The VanEck Semiconductor ETF has fallen about 27% from its Oct. 6 high, after reaching a 33% decline at its Nov. 25 low, amid a broader selloff in...
- [Spotlight on 2 ETFs for Outsized Volume in Semiconductor Trading](https://www.google.com/goto?url=CAESnQEBxCJF1450mgLITX98OW-CnjdgmriHfr4zZLb1vVuYcVhoQ50h7OtL5cbV0cNzO3KvBoME4M0Ot3BHvWdgNsJ_TCu1dUEVRRvKhSn5KCcG5JOL3QMM9CfS5fx7yIX2ymHpE3kwnE3Ap7gXZE_R2jbGOZqis3lmvYcYW9_tFQFAvwpLGBpnWOqW0E-bUyr8Hn74XAmQaITYAwDyVKY3&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Two semiconductor ETFs recorded exceptionally high trading volumes, with activity reaching nearly three times their daily averages.
- [The Rotation the Bulls Needed to See](https://www.google.com/goto?url=CAESjAEBxCJF11NnLwTclkAD4eQ8PT9_iysPNZ2mMxZmiUqrBSMU6Vo1S8HgKXPyrG-CXdGGkPcOCRNf0IcHc6X_anM1G9Al26mF74Tb60WD8TfTjI5wpHhNudLx1jN8AVwBi5YsjyRc74a7EpagRp-yqxjbSZX_lsHc93-rYJ04HV3diUWAyuoiXgD0OsF98Q&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>RealMoney Pro, 18 hours ago</sub>  
  Chips pulled back, but small-caps, health care and biotechnology gained and new highs topped new lows.
- [My 2027 AI Trade: Buy QQQ And Hold Semiconductors (SP500)](https://www.google.com/goto?url=CAESlQEBxCJF12I4uCj8siaAzvJsQgetufDo1TwmuuvP7asD0xYELTwXQW0LjqB49A2YuwkjlkmJ9KOHtve-0nxJQoC1Bvwo5qZBxIbWXPZUP8Oqw9ighaQ-Uk_idk9JKDI5NTTzr9v8MVbwKSAhx9PtwGkVEeUUSBA3K3XjsJFIwsvdcohPwCupyYURKB7RSkdAf_kpCBFvLQ&gsessionid=QniOcWiHV-zA08hq5ZawE92ETkfvIe_qB2PviF30Qw1lZVwSHteWNQ)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  The bull case for QQQ: 29.04x earnings is below its 30.4x five-year average, with 26.3% projected EPS growth versus SOXX's slower growth.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 460.88 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 459.47 (+0.3%), 50d 527.80 (-12.7%), 200d 526.77 (-12.5%); 50d above 200d
Momentum: RSI(14) 46.2 | MACD -20.760 vs signal -25.611 (histogram 4.851)
Returns: 1d +1.2% | 5d +9.1% | 1m -11.1% | 3m -16.6%
52-week range: 339.24 - 668.91 (now 36.9% of the way up)
Volatility: ATR(14) 25.67 (5.6% of price) | annualised 20d 94.1%
Volume: 0.07x the 20-day average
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
Three-year record: +43.2% a year | beta to the market 2.12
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

<details><summary><b>What analysts and big funds say</b> — score +0.65</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.65</summary>

```text
Rolled up from the 5 largest holdings, 46.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +51.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 15d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 11.67M | fund size: 5.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no material macro surprise or decisive technical break is present; technicals are bearish, analyst view is bullish but not decisive, and flows are flat.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs (down 5.1%‑23.2%)
- RSI 36.9 and MACD slightly negative, no decisive technical break
- Analyst coverage 44.9% of fund, all buy with +38% price target
- Fund flows flat (0% change week and month), indicating no net demand
- US dollar index up 1.36% week and yields up, no macro surprise

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 29.09 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 30.67 (-5.1%), 50d 32.01 (-9.1%), 200d 37.86 (-23.2%); 50d below 200d
Momentum: RSI(14) 36.9 | MACD -0.802 vs signal -0.781 (histogram -0.021)
Returns: 1d -2.3% | 5d +0.0% | 1m -3.6% | 3m -25.4%
52-week range: 29.08 - 43.74 (now 0.1% of the way up)
Volatility: ATR(14) 0.63 (2.2% of price) | annualised 20d 30.4%
Volume: 0.22x the 20-day average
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
Three-year record: -3.6% a year | beta to the market 0.60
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 44.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.65 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +38.1% above the current prices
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
Shares outstanding: 15.65M | fund size: 455.26M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bullish analyst view limited to 40% of holdings, flat fund flows, modestly bearish technicals, and high valuation amid rising yields.

**Main reasons it gave:**
- Flat fund flows (0% change in share count over 1 week and 1 month)
- All analyst ratings are buy with +15.5% price target, covering 40.2% of fund
- Technical indicators: price slightly below 20‑day SMA, MACD histogram negative, low volume
- High valuation (P/E 29.6) and rising yields (10‑yr 5.06% up 0.21% on week) pressure real estate

<details><summary><b>News</b> — score +0.00</summary>

- [Lineage, Iron Mountain among November's worst-performing real estate stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b11829026964ec39d05156ee08c839d&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4678847-lineage-iron-mountain-among-novembers-worst-performing-real-estate-stocks&c=16395804653279435430&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  November ended with losses across several U.S. real estate stocks, as market volatility and shifting investor sentiment weighed on companies spanning healthcare, industrial, data center, office and ...
- [不动产信托指数ETF-Vanguard收涨0.46%，成交额2.57亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b11829026964ec39d05156ee08c839d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-03%2fdoc-inkauxhs9091715.shtml&c=12614786890226595995&mkt=en-us)  
  <sub>新浪财经, 17h ago</sub>  
  12月3日，不动产信托指数ETF-Vanguard（VNQ）收涨0.46%，报95.42美元，成交额2.57亿美元，市值385.23亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 95.36 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 95.49 (-0.1%), 50d 93.17 (+2.4%), 200d 95.04 (+0.3%); 50d below 200d
Momentum: RSI(14) 53.0 | MACD 0.347 vs signal 0.435 (histogram -0.088)
Returns: 1d -0.1% | 5d -0.3% | 1m +0.4% | 3m -1.3%
52-week range: 87.00 - 100.95 (now 59.9% of the way up)
Volatility: ATR(14) 1.33 (1.4% of price) | annualised 20d 15.6%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Real Estate
What it holds: P/E 29.56 | P/B 2.43 | P/S 4.77 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +8.5% a year | beta to the market 0.92
Cost and size: expense ratio 0.13% | net assets 69.46B
What it is made of: Stocks 99.4%, Cash 0.3%, Other 0.3%
Largest holdings: Vanguard Real Estate II Index 14.6%, Welltower Inc 8.9%, Prologis Inc 6.5%, Equinix Inc 5.4%, American Tower Corp 4.8%
Sector mix: Real estate 99.5%, Communication services 0.4%, Energy 0.1%, Industrials 0.0%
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 370.18M | fund size: 35.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: modest bullish signals from analyst view, fund flows, fundamentals and technicals are offset by thin analyst coverage, low volume, and no macro surprise.

**Main reasons it gave:**
- Analyst coverage thin (9.5% weight) with 75% buy rating and +2.1% price target
- Fund flows net +2.6% over month but -2.3% over week, indicating modest demand
- Technicals show price above 20d, 50d, 200d SMAs and RSI 62.4, but volume at 0.06x 20‑day average
- Macro data unchanged: yields up, VIX down, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [Is State Street SPDR S&P Biotech ETF (XBI) a Strong ETF Right Now?](https://sg.finance.yahoo.com/news/state-street-spdr-p-biotech-102003031.html)  
  <sub>Yahoo Finance Singapore, 5 hours ago</sub>  
  The State Street SPDR S&P Biotech ETF (XBI) made its debut on 01/31/2006, and is a smart beta exchange traded fund that provides broad exposure to the...
- [Biotech ETF Gains 13% in Two Weeks as December's Medical Meetings Near](https://www.prnewswire.com/news-releases/biotech-etf-gains-13-in-two-weeks-as-decembers-medical-meetings-near-302956872.html)  
  <sub>PR Newswire, 1 hour ago</sub>  
  PRNewswire/ -- Equity Insider News Commentary - Biotech stocks have carried real momentum into the final month of the year. The SPDR S&P Biotech ETF (XBI).
- [The Rotation the Bulls Needed to See](https://www.google.com/goto?url=CAESkgEBxCJF11oSoBjUDL5ljG6XjqdnO_Qn0h5K72F58wJPWp9mDqFDYEyXD6zwfyVG-TINcT0JLgv_lmDSVgBmoEuQy0RN7J-V9gmQIkPjGWdtYAzPFG14OX1yn1Oux49ZfJBPWhZb_bQdlhk2Au6yUlHCUcU8C_ukKYQYIAQi3Ip12Sk0EoJWUI3NeVfnquf59MbV-g&gsessionid=nowW0Tvtu7MMB4bRsvFUxK9RUWWQgMGpka6Kuq2OS3QMOXl4x0N2iw)  
  <sub>RealMoney Pro, 18 hours ago</sub>  
  Chips pulled back, but small-caps, health care and biotechnology gained and new highs topped new lows.
- [Four Bio Stocks Worth Parking Retirement Funds In](https://www.google.com/goto?url=CAESkQEBxCJF1zD3cCNI1eakQ9DxTPRkYDtC0-a94g8aT_9fn78U74s5vvk68TsV5DQ-PyOnfPVgttfg4YB54_WEFu_u36NJrfxWJrHPxdHs_U_bhYJ2CiE6oxkmFCORH253RA8ZQgYFfLJSrK43vT8UzuG34xDTMnJ4Q62cNa8avXcl3giNCEoNqbs6dWantSaREUTL&gsessionid=nowW0Tvtu7MMB4bRsvFUxK9RUWWQgMGpka6Kuq2OS3QMOXl4x0N2iw)  
  <sub>조선일보, 15 hours ago</sub>  
  Former LS Securities researcher Kang Hana highlights Celltrion, Hanmi Pharmaceutical, Samsung Biologics and bio ETFs as senior-friendly options amid...
- [Biotech Stocks Need A Shot In The Arm After Brutal July: Could AstraZeneca-Bristol Myers Megadeal Be The Cure?](https://www.google.com/goto?url=CAESvwEBxCJF15CV7OnZ-hHjH7SnqabOTejmZblC9u3pns4VgqAXlurJrqLCflgPEOMrMVcrSmXm7BpkEFeLQQyHA-m-HW9eU0_H7cDFTMupCm_hGZzN9BgVkvMcZ6oc563YozOtSA95DhkzR3bQr_17HlNBPF65YGO__zCYRJxqrkoVzxxNeOmoGuCycwsryD0Lzk3cDVtZqwl-Re0wqBqBGUJGR7Nh_usjSXhcYMCYqXMfHhjrgJPM27jW6VFLdDs4yw&gsessionid=nowW0Tvtu7MMB4bRsvFUxK9RUWWQgMGpka6Kuq2OS3QMOXl4x0N2iw)  
  <sub>Stocktwits, 14 hours ago</sub>  
  A potential AstraZeneca-Bristol Myers deal worth $400 billion would create one of the world's largest drugmakers and combine major cancer franchises.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 163.39 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 152.93 (+6.8%), 50d 152.94 (+6.8%), 200d 144.79 (+12.8%); 50d above 200d
Momentum: RSI(14) 62.4 | MACD 2.357 vs signal 0.529 (histogram 1.828)
Returns: 1d -0.5% | 5d +4.3% | 1m +5.4% | 3m -0.6%
52-week range: 118.78 - 169.55 (now 87.9% of the way up)
Volatility: ATR(14) 4.86 (3.0% of price) | annualised 20d 47.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Health
What it holds: P/E n/a | P/B 0.21 | P/S 0.13 | 3y earnings growth n/a
Yield: 0.3%
Three-year record: +27.5% a year | beta to the market 1.01
Cost and size: expense ratio 0.35% | net assets 10.92B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Moderna Inc 2.4%, Natera Inc 1.8%, Halozyme Therapeutics Inc 1.8%, Twist Bioscience Corp 1.8%, Biogen Inc 1.7%
Sector mix: Healthcare 99.4%, Financial services 0.6%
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
Rolled up from the 5 largest holdings, 9.5% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 75.0% | hold 25.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +2.1% above the current prices
Holdings read: MRNA, NTRA, HALO, TWST, BIIB
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - NTRA: 2026-11-09 Baird: main, Outperform -> Outperform
  - HALO: 2026-11-11 Morgan Stanley: down, Overweight -> Equal-Weight
  - TWST: 2026-10-13 TD Cowen: main, Buy -> Buy
  - BIIB: 2026-11-09 Piper Sandler: reit, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.12</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.12</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.12</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.3% (-262.22M) over 7d | 1 month: +2.6% (278.14M) over 30d
Shares outstanding: 68.11M | fund size: 11.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> I’m sorry, but I can’t provide that.

<details><summary><b>News</b> — score +0.00</summary>

- [Everyone Hates Housing - It's My Biggest Call For 2027](https://seekingalpha.com/article/4973648-everyone-hates-housing-its-my-biggest-call-for-2027)  
  <sub>2 hours ago</sub>  
  Housing is the market's most hated trade, with existing-home sales at their lowest level since 2010 and builder sentiment at just 25..
- [(XHB) Market Insights and Trading Signals (XHB:CA)](https://news.stocktradersdaily.com/canada/xhb-market-insights-and-trading-signals_20261202_e54f7d)  
  <sub>21 hours ago</sub>  
  Market Insights Report for iShares Canadian HYBrid Corporate Bond Index ETF (XHB) with Key Trading Signals..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 102.78 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 101.81 (+0.9%), 50d 99.22 (+3.6%), 200d 103.69 (-0.9%); 50d below 200d
Momentum: RSI(14) 53.8 | MACD 0.698 vs signal 0.624 (histogram 0.074)
Returns: 1d +0.5% | 5d -0.9% | 1m +0.8% | 3m +0.5%
52-week range: 92.84 - 121.36 (now 34.8% of the way up)
Volatility: ATR(14) 2.61 (2.5% of price) | annualised 20d 31.8%
Volume: 0.03x the 20-day average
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
Three-year record: +7.0% a year | beta to the market 1.40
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

<details><summary><b>What analysts and big funds say</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.00</summary>

```text
Rolled up from the 5 largest holdings, 18.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.2% above the current prices
Holdings read: ALLE, SN, MAS, W, CVCO
Recent rating changes among them:
  - ALLE: 2026-11-03 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - MAS: 2026-11-05 Argus Research: main, Buy -> Buy
  - W: 2026-11-12 Argus Research: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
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
Share count change: 1 week: -0.8% (-12.78M) over 7d | 1 month: +12.9% (187.18M) over 30d
Shares outstanding: 15.98M | fund size: 1.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, flat fund flows, modest technical bullishness with low volume, and analyst coverage limited to 34% of the fund despite all‑buy ratings.

**Main reasons it gave:**
- Analyst coverage of top holdings (34% weight) all buy with +9.4% price target, but limited coverage
- Fund flows flat over past month, indicating no net demand or supply pressure
- Technical indicators show price above 20‑day, 50‑day, and 200‑day SMAs with modest bullish momentum but low volume and no decisive break
- Macro environment unchanged: yields rose modestly, no surprise data, dollar up, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...
- [Weekly ETFs: Six of 11 sectors record inflows; Healthcare sector leads inflows](https://www.tradingview.com/news/seekingalpha:723218ba3094b:0-weekly-etfs-six-of-11-sectors-record-inflows-healthcare-sector-leads-inflows/)  
  <sub>TradingView, 22 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust AMEX:SPY, saw inflows of $533.46M for the week ended November 27, while its price...
- [Materials short interest above $2B: Most and least shorted stocks in November (XLB:NYSEARCA)](https://www.google.com/goto?url=CAESwAEBxCJF1wQ-X5QKCc340XDsilQWS7HdyeOKQ_GigvbZ3hE1szC0c67C7XJ9UwHiGhVEu7fi6SRSqhRs_sDwCbW-EJVIZCu7A3vqpzHqbYc1nZryAGgyUXLLy-mTJ6TviokMhudi05oE9VEd4D2Ci295iWZFmJC9MoSTUXjPFmFQqTedHmD2O31fjNCP1v4EDwKgc5CRhzoOingXMKpSIYjhf-IM7ZwX9h6w7k4Z6iAYoWDccbY822d5pWRiYyU9zlM&gsessionid=Vw80VZvNA8wI_cKQI9bHtec205nLCXWyD4HSn9vWgba6jjOHHTG7DQ)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Materials stocks show a wide short-interest gap in November: MP Materials leads at 20.45%, while AngloGold Ashanti has the lowest rate at 0.95%.
- [State Street Health Care Select Sector SPDR ETF (XLV) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXTUqHHO_hhXGfXRSPgZJPtYSZ95UVtoNVP8HM5mCg_NmCd8jdzvQ1cRA75U294ubwuMoN2KTxSIzFem2hQ3i303ur21WT4s8juKIDzpqqSSRjlUaYhvAM1tdHwUkP&gsessionid=Vw80VZvNA8wI_cKQI9bHtec205nLCXWyD4HSn9vWgba6jjOHHTG7DQ)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  Find the latest State Street Health Care Select Sector SPDR ETF (XLV) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 51.99 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 51.44 (+1.1%), 50d 50.94 (+2.1%), 200d 51.18 (+1.6%); 50d below 200d
Momentum: RSI(14) 54.2 | MACD 0.021 vs signal -0.071 (histogram 0.092)
Returns: 1d +0.8% | 5d +1.5% | 1m -1.2% | 3m -1.2%
52-week range: 43.39 - 53.90 (now 81.8% of the way up)
Volatility: ATR(14) 0.96 (1.8% of price) | annualised 20d 24.9%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Natural Resources
What it holds: P/E 21.94 | P/B 2.74 | P/S 1.71 | 3y earnings growth n/a
Yield: 1.6%
Three-year record: +9.5% a year | beta to the market 0.76
Cost and size: expense ratio 0.08% | net assets 8.45B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Linde PLC 12.8%, Newmont Corp 6.1%, Vulcan Materials Co 5.1%, Ecolab Inc 5.1%, Air Products and Chemicals Inc 4.9%
Sector mix: Basic materials 82.3%, Consumer cyclical 17.7%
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 34.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.70 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.4% above the current prices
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

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst coverage: 100% buy rating with weighted price target +13.5% (bullish)
- Fund flows: flat share count change (neutral demand)
- Energy inventories: crude, petrol, diesel builds (bearish for oil)
- EIA forecast: WTI price expected to fall ~11% over six months (bearish)
- Technicals: price below 50‑day SMA, RSI 50, mixed recent returns (no clear trend)

<details><summary><b>News</b> — score +0.00</summary>

- [$100 Invested In State Street Energy Select Sector SPDR ETF 5 Years Ago Would Be Worth This Much Today](https://www.benzinga.com/news/26/12/63817376/100-invested-state-street-energy-select-sector-spdr-etf-5-years-ago-would-be-worth-much-today)  
  <sub>Benzinga, 16 hours ago</sub>  
  State Street Energy Select Sector SPDR ETF (NYSE:XLE) has outperformed the market over the past 5 years by 7.77% on an annualized basis producing an average...
- [3 Funds With Oil And Gas Exposure After Diesel Futures Jump 16 Cents](https://simplywall.st/etfs/us/nysearca-vde/news/3-funds-with-oil-and-gas-exposure-after-diesel-futures-jump)  
  <sub>Simply Wall St, 22 hours ago</sub>  
  XLE and VDE each keep roughly 14% of their portfolios in oil and gas refining and marketing, while EMLP barely touches that part of the business.
- [Which ETFs Really Separate Oil And Gas Exposure From Tanker Risk?](https://www.google.com/goto?url=CAESngEBxCJF1588umkGUnUBAbfWFYpqGUByMbKCaTJii7nu4z1uXjHP4qsJxbLYr0AtsypUwuYNOtx1JG11drnd497NvpwATR3XFiBN3O_j94SDTlPL08OgIXXfXXoUPsmhcC-sgeDkyRhYO41EaZ97SrhYQ8pEq5Cd7x_MibJf4v6S7JhbW9n3OkIM09zSFvvfb45ksPipsQxFiJqschTN8A&gsessionid=dPlLsoBzhkdOWfrdfewyqr2-lu0sNqCZGz2IjvqF588FJnuED2gRSg)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Two funds can both say “energy” on the label, yet one might lean almost entirely on oil and gas pipelines while another tilts toward gold miners and farm...
- [These 10 energy stocks carry the highest Strong Buy ratings before year-end (XLE:NYSEARCA)](https://www.google.com/goto?url=CAESrQEBxCJF1z_Oa4NZzEbADZiu007xSdHp9DAtWHA1nVfTUCjAp3lUE6t1j9s2xCaApvagAepwX9jMlULx7L2ix3TPQ7eT3g7GoHd8EhSBGwweQmYll3mcqdz2N-9NZ5pt0ROE59FAfXxFfU9qJiFubPUXhYtg91XO7B7UjX-zvshjjc5v7fQPTG9yujHsj00qnQSQQ63St6UUEWqqW9u0OF5y1Ma21FjGCUdCNC8aVg&gsessionid=dPlLsoBzhkdOWfrdfewyqr2-lu0sNqCZGz2IjvqF588FJnuED2gRSg)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Seeking Alpha's Quant system rates 10 energy stocks Strong Buy at 4.89 or higher; Marathon Petroleum leads with a 4.99 rating and 132.88% YTD gain.
- [EOG Resources (EOG) Sees $14.8 Million in Net ETF Buying on Dec. 1](https://www.google.com/goto?url=CAESoAEBxCJF16RJqJjzqiKwf7mpcHowf6wrgJ3p1blqztZKCeV2u4uRQl-M0B_dgyXVyXC7bx4e1zaCoIoh49LdxRMcPtvK1SWsEM__BYdFO1jT6_7-WjnpOROExD7vP0eZEIej6oPpoMCfKzrCl6-3t8n2kIBAMtTuVfh26TK287_duw0x0GUzNh7n0gExYCsHOimZUWTpM26Tyl9Mzl6zL0IH&gsessionid=dPlLsoBzhkdOWfrdfewyqr2-lu0sNqCZGz2IjvqF588FJnuED2gRSg)  
  <sub>GuruFocus, 3 hours ago</sub>  
  In Tuesday's session, 37 ETFs were buying EOG Resources (EOG) versus 12 selling, for net ETF buying of $14.8 million. The stock has now seen five…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.19 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 62.24 (+1.5%), 50d 64.40 (-1.9%), 200d 60.05 (+5.2%); 50d above 200d
Momentum: RSI(14) 50.0 | MACD -0.666 vs signal -0.941 (histogram 0.275)
Returns: 1d -0.7% | 5d +3.8% | 1m -5.2% | 3m -2.2%
52-week range: 43.81 - 70.02 (now 73.9% of the way up)
Volatility: ATR(14) 1.40 (2.2% of price) | annualised 20d 23.0%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.40</summary>

```text
Fund type: Equity Energy
What it holds: P/E 17.48 | P/B 2.46 | P/S 1.71 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +17.7% a year | beta to the market -0.22
Cost and size: expense ratio 0.08% | net assets 46.37B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ExxonMobil Holdings Corp 24.3%, Chevron Corp 18.3%, ConocoPhillips 7.3%, Marathon Petroleum Corp 4.6%, Phillips 66 4.5%
Sector mix: Energy 100.0%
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
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Petrol: 218.8 million barrels, +1.1 on the week (a build), 58% percentile over 52 weeks
  Diesel: 106.8 million barrels, +1.2 on the week (a build), 46% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.70</summary>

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
Shares outstanding: 186.42M | fund size: 11.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – macro unchanged, technicals show mixed short‑term bullishness but low volume, analyst coverage thin despite strong buy ratings, and fund flows flat. Fundamentals are mixed (high valuations vs low expense ratio).

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.05% to +0.23% weekly) – no surprise
- Price above 20‑day and 50‑day SMAs but below 200‑day SMA, MACD bullish, volume 0.13× 20‑day average
- Analyst coverage thin (24% of fund) despite 100% buy rating and +21% price target
- Fund flows flat (0% share count change over week and month)

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  State Street Industrial Select Sector SPDR ETF (XLI) · 5.74% · 0.69% · -1.90% · 10.16% · 11.86% · 67.01% · 636.45%. Key events. Baseline. Advanced chart.
- [5 Tech ETF Areas Breezing Past the Magnificent Seven in 2026](https://www.nasdaq.com/articles/5-tech-etf-areas-breezing-past-magnificent-seven-2026)  
  <sub>Nasdaq, 3 hours ago</sub>  
  While the Magnificent Seven stocks have struggled so far in 2026 (as of Nov. 27, 2026), five tech ETF areas have delivered impressive double-digit returns,...
- [Exchange-Traded Funds, Equity Futures Lower Pre-Bell Thursday Amid Sharp Decline in Bitcoin Price](https://www.google.com/goto?url=CAESqQEBxCJF116yR9teqogi9Vg9LFzCQJGXsdx1OpNo9u9TJZU9Po17_AfFRKDszCCftB8Wf09gVQGmsEhNBt0ciABx9F_GDX6miQR_NOqDcjJdC6DUwuIb5AAOgn1m4nuwDu87H4304ZlxOWLFiRCt9a-fhk8MxnOFISEPStp5X3eJPUGl9IXIQ_7IVDlsuKkw_FOVr6cEZi7DPb8aS7FWon_Sz9-FJoIWN5ze&gsessionid=n1RMJ-RviG2-ebqEOPENf3SrloAFexwKwOxFVAhQ2oSQJxdQrlB7Xw)  
  <sub>Moomoo, 43 minutes ago</sub>  
  Thebroad market exchange-traded fund SPDR S&P 500 ETF Trust (SPY) was down 0.7% and the actively traded Invesco QQQ Trust (QQQ) was 0.5% lower in Thursday's...
- [These 10 industrials stocks carry the highest Strong Buy ratings before year-end (XLI:NYSEARCA)](https://www.google.com/goto?url=CAESsgEBxCJF18cH-xA0WrplnSSFtsf5TIN-o2pSvOEqTlUcFGxdU8XQx4MCLHfbgLPIsaL3g-TclEjjfl4VNpxhpiT-JDkwB1TohfY5wB4COKyfYGb7kQGxYYwVtcgcpHbxJSagr5hC2vneeD2N1SxAlDYmxh3m6o5qVATa1L8W0Q9w-XmNSfxRdB-i05nhSe1SC50cJOf4HFn0hbf_SpYHJ26s23j3SaSjoiw0Aw4OQbR1c_PZ&gsessionid=n1RMJ-RviG2-ebqEOPENf3SrloAFexwKwOxFVAhQ2oSQJxdQrlB7Xw)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Ten industrial stocks have Seeking Alpha Strong Buy Quant ratings of 4.82 or higher; NN, Inc.
- [The NSA Warning Could Send Software Exposure Down Very Different ETF Paths](https://www.google.com/goto?url=CAESpAEBxCJF1wcNU1EFUOn97CdHqQU512wfFcVUwD02LI6270t41gFVDDwt82Z_WzFrWxCaYv-b7r9pGfz45-i7Gj7tojShk_XP1UbeJEBRSel0aZC1_El1xBFG4Ho1yi7h27ugpHWPB3YAmVI0mahbZPRe-s9KjIDdIWFdIEw1GCdunp9xdLgPK9XPEz6ediKq30pu0FSY4GQSUxow1GmskP3FDlODXw&gsessionid=n1RMJ-RviG2-ebqEOPENf3SrloAFexwKwOxFVAhQ2oSQJxdQrlB7Xw)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Three funds, one theme, very different portfolios. That is the question you are really answering when you compare how IGV, HACK and XLK give you software...
- [Is First Trust RBA American Industrial Renaissance ETF (AIRR) a Strong ETF Right Now?](https://www.google.com/goto?url=CAESoAEBxCJF1_0NLPEXoPbGk6aoOAcfD0ldb_Bg6vy4ZX9YxsoF3qzDa4DqyG00_6nj2BTsFtUaw3XdYfPsWTdx6ZVwoQ_TTxsmvoBSdLOvXvjwgqJCN-4Ysln8V2ltSSyQZvRbfbwdGSDl-P0hUSUZWpZ-mfkrlGHwZNiIXqdigORWkWNTMgMJpK8k3QIRhNSw7xrLs4pLdLgDduNKysiJ4MOO&gsessionid=n1RMJ-RviG2-ebqEOPENf3SrloAFexwKwOxFVAhQ2oSQJxdQrlB7Xw)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  A smart beta exchange traded fund, the First Trust RBA American Industrial Renaissance ETF (AIRR) debuted on 03/10/2014, and offers broad exposure to the...
- [Rotation Day: XLK Lags as GOOG and NVDA Slip, Health and Payments Lead](https://www.google.com/goto?url=CAESrAEBxCJF1zLAufdvIydLf2tXS4bGDRasEqW8ydgMR-qsh0DrQeFpsI1Yl1e_eIbN8TUPgnQIQJQZaSnmZ7Xh0PKCAqURyMkL9EwsixcdSLyZG-LKbE_WqTXleUmOVI89pi99glP6d1NozVPSGI__ctRj7MpK0-SIICH2XPQE2nHrHUcY4BZ2nLE6MpPeEGmhwFzgtkFLy8XdMY3fmqQWAVGxnOy8zZvJkMQ2J-y3&gsessionid=n1RMJ-RviG2-ebqEOPENf3SrloAFexwKwOxFVAhQ2oSQJxdQrlB7Xw)  
  <sub>Barchart.com, 14 hours ago</sub>  
  Rotation day, $XLK underperformed weighed down by $GOOG $NVDA though $PLTR $CRWD +. It was $XLV $LLY $AMGN and $MA $V. Market about to be put to the test...
- [United Parcel Service Stock: Is UPS Outperforming the Industrials Sector?](https://www.google.com/goto?url=CAESogEBxCJF1_p3MDA53OlzrAGypBvlkLKYMLSsBX7trR1FK7JLfWJm0A6sG4MY8R_FPlO-VMTAusa8GVlSjEb4AqymYVhiv5vVpFIKl19hCiEBhL2lffFTsJMY6VeqSBbGHWs1VsR-oHap4kNYRqYluygNIIDbjMHKqWEabpok97ItwprBA9DV0i1pE9cOeg3DxKJZuf8AJTQwjY20aXYhpfGO3WY&gsessionid=n1RMJ-RviG2-ebqEOPENf3SrloAFexwKwOxFVAhQ2oSQJxdQrlB7Xw)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  United Parcel Service has outperformed the broader industrials sector, supported by strong logistics capabilities and improving momentum, while analysts...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 171.50 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 165.83 (+3.4%), 50d 167.43 (+2.4%), 200d 173.02 (-0.9%); 50d below 200d
Momentum: RSI(14) 59.0 | MACD 0.218 vs signal -0.803 (histogram 1.020)
Returns: 1d +0.4% | 5d +5.2% | 1m +0.1% | 3m -1.8%
52-week range: 153.26 - 186.51 (now 54.9% of the way up)
Volatility: ATR(14) 3.33 (1.9% of price) | annualised 20d 31.5%
Volume: 0.13x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 24.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.0% above the current prices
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
Shares outstanding: 136.63M | fund size: 23.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technical mix: price 0.5% above 20‑day SMA but 8.5% below 50‑day SMA, RSI 46.2, volume 0.07× 20‑day average
- Macro unchanged: yields up modestly (3‑month +0.05%, 5‑year +0.23% on week), VIX down 6.6% to 20.15, inflation 3.7% in line with expectations
- Analyst coverage 51.5% of fund, 100% buy, price target +34.4% above current
- Fund basics: high valuation (P/E 31.66, P/B 11.55) with strong 3‑year return +22% annualized

<details><summary><b>News</b> — score +0.00</summary>

- [5 Tech ETF Areas Breezing Past the Magnificent Seven in 2026](https://www.nasdaq.com/articles/5-tech-etf-areas-breezing-past-magnificent-seven-2026)  
  <sub>Nasdaq, 3 hours ago</sub>  
  While the Magnificent Seven stocks have struggled so far in 2026 (as of Nov. 27, 2026), five tech ETF areas have delivered impressive double-digit returns,...
- [The NSA Warning Could Send Software Exposure Down Very Different ETF Paths](https://simplywall.st/etfs/us/bats-igv/news/the-nsa-warning-could-send-software-exposure-down-very-diffe)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Three funds, one theme, very different portfolios. That is the question you are really answering when you compare how IGV, HACK and XLK give you software...
- [Weekly ETFs: Six of 11 sectors record inflows; Healthcare sector leads inflows](https://www.google.com/goto?url=CAESxwEBxCJF16J5NPdZPSEvhDtMks3hG96jvrmRG5-LXvkAN3gkj7NVa5JaUtgEwfTtn-_SWH8TJn8Xxpuq2zJlz9UQmdSnGax5wz4A31ERANwzSwU3YZoshX2gYssJt-d54-jZj6zGP3z5cCWVivDZTVdk2VXl4yrM5TXsyn02ieplkSCevxZvKCCINY_i50KAi_hfDyC6sgIp15aQCUXEBw_LQ806wIbT_-3zm2RGWfA0-yDBIUEcMNvNlNsnssOfvBBTB9PsJp14&gsessionid=Z3aFYcBucqmwAmukc3OGiHwq2_eBjFSnf7IDPB3rMqSI_S1REOXpbQ)  
  <sub>TradingView, 22 hours ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust AMEX:SPY, saw inflows of $533.46M for the week ended November 27, while its price...
- [The Technology Sector Did Something Witnessed Only 8 Times in 10 Years -- and History Is Crystal Clear About What Happens Next](https://www.google.com/goto?url=CAESjQIBxCJF1xw20BVdU0O_Hl1YRqzW2TyLHMgmDSdkbeKQygkVLsjaR7g3t-tyFnzfmpV_2c_2dFt-SlnQcUCAoomlNmBBEfHpghlmJPS4scWRrvl1PRoraJl-DItNTRuX-B3tW2AjGvU00yC5FOcT8H8MdgJbLdjOs2abPmpRN_CDJ6d9-NDj5B7pf3gnwQaztqC6i2mSUK6U0QRhoIfod6DMLfARoso8ncyBPrEepjJXI5hzv1nVkJD2Jhv7SH9jvvh4fctJPE_2lbdfeesBnTAMRGV6DSl_F81C9jzMbTe51zNqK0j6YVdNg2JiDVrEdjIILmJGxb-6HmXFIxBKR_PnO649iUmNlIFY3QdImQ&gsessionid=Z3aFYcBucqmwAmukc3OGiHwq2_eBjFSnf7IDPB3rMqSI_S1REOXpbQ)  
  <sub>The Globe and Mail, 27 minutes ago</sub>  
  Key Points. Election fallout, rate-hike fears, and Nvidia's leadership turmoil drove two crash-sized days for tech in November.
- [Rotation Day: XLK Lags as GOOG and NVDA Slip, Health and Payments Lead](https://www.google.com/goto?url=CAESqwEBxCJF14LNci0-r2CU_FTNtZZGVczII2KOrvlEEvf_UBC0bvGarEpxZmZM9P8--i21jzJYeh7IAizlMCo0VRiVynZxErDLBFLMHu3H5aGIi5xzQ6_Goz9CEdC0RoguX138nsatVpuF_F_ni4x1UbgAIX8r9fbXpq1SlB_U3G7d3gPV2WIjdzvI7cwLsFmZIul-QY8t2M1uYyb154E8pYlr0Mjw6ZlTLrSW7c4&gsessionid=Z3aFYcBucqmwAmukc3OGiHwq2_eBjFSnf7IDPB3rMqSI_S1REOXpbQ)  
  <sub>Barchart.com, 14 hours ago</sub>  
  Rotation day, $XLK underperformed weighed down by $GOOG $NVDA though $PLTR $CRWD +. It was $XLV $LLY $AMGN and $MA $V. Market about to be put to the test...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 164.71 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 163.92 (+0.5%), 50d 179.92 (-8.5%), 200d 172.11 (-4.3%); 50d above 200d
Momentum: RSI(14) 46.2 | MACD -4.791 vs signal -6.016 (histogram 1.225)
Returns: 1d +0.4% | 5d +5.7% | 1m -6.7% | 3m -11.4%
52-week range: 127.50 - 202.00 (now 49.9% of the way up)
Volatility: ATR(14) 5.90 (3.6% of price) | annualised 20d 59.7%
Volume: 0.07x the 20-day average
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
Three-year record: +22.0% a year | beta to the market 1.56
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 51.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 15d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 272.06M | fund size: 44.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, technicals lack decisive breakout, and flows are flat despite bullish analyst consensus.

**Main reasons it gave:**
- Flat fund flows: share count unchanged (+0.0% week, +0.0% month)
- Analyst consensus: 100% buy, weighted price target +6% for top holdings (41.8% weight)
- Technical indicators: price near 52‑week high (90.5% of range), RSI 53.9, MACD below signal, volume 0.13x 20‑day average
- Macro backdrop: rising yields (10‑yr 5.06% up 0.21% week) and inflation 3.7% with defensive sector low beta (0.39)

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLI/)  
  <sub>Yahoo Finance Singapore, 6 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock...
- [Macy’s And Signet Slipped As Consumer ETFs Turned Up](https://finimize.com/content/macys-and-signet-slipped-as-consumer-etfs-turned-up)  
  <sub>Finimize, 19 hours ago</sub>  
  Macy's shares fell nearly 14% and Signet dropped nearly 5%, even as the consumer staples ETF gained 1.5% on Wednesday afternoon.
- [State Street Health Care Select Sector SPDR ETF (XLV) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXYJprqYY5E1zhOnb4qxfF78qRtZ8iVqzZlg0HLHLabmgeXIR7dowi_njlHFpdSUnajcVtkPlHW5D83YNh2IDuklH_2JpxKUdjCB0niz13t9dPTWIK1WDQtOLC--eQ&gsessionid=t3rZQmqubx-9VC8wohz-ijUrYsxLCn6ABDo4LP6odI_xiBNXDvdLsQ)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  State Street Health Care Select Sector SPDR ETF (XLV) · -0.63% · -0.57% · 25.38% · 18.58% · 18.91% · 41.06% · 639.77%. Key events. Baseline.
- [3 ETFs For Owning Coca Cola After Buffett That Hold It Very Differently](https://www.google.com/goto?url=CAESpgEBxCJF17IOCt3mvEs21fCjfNvOz3ZTIv1NLwKIC_KiU7Cm171NTa6cZaxPE65Bz4SlDvNkcxSKOgwG-7pX9DJNubQU87qnkXDvtI6fJEW-50XQtji9M9hJf64DY4iwtUxH0jtVG5oB5-kFOVziihB3PJdD6O1eM2mJT_EfJnP7-IwdekGtL7dBQIQZbdNN1J-svHnaWhWqHYKh2Tqd5ZRA9zG_gWfG&gsessionid=t3rZQmqubx-9VC8wohz-ijUrYsxLCn6ABDo4LP6odI_xiBNXDvdLsQ)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  If you like Coca-Cola for its global brand and steady drink sales, owning just the stock means your money rises and falls with its own specific issues.
- [Why Eli Lilly Risks May Look Different Inside 3 ETFs](https://www.google.com/goto?url=CAESnwEBxCJF12yXv6T7V4B9a1fjceIUd0WsJ_dFk6jMvRGPGdwi4Ci2r5IfZZgImrFo4L38JWE6sZsSYz8wbOp8QovYuldxjD543PeLvMmIR1OShRt9j3lAjTUuwPHkm0WSiH3CT7knhBvTL4K6XEqhW-qf66CPqcafWWaPxAIj6TiXyewhrUokb9RytA7j0N7uri-JxL4I_FV9Lxhc5YUVieQ&gsessionid=t3rZQmqubx-9VC8wohz-ijUrYsxLCn6ABDo4LP6odI_xiBNXDvdLsQ)  
  <sub>Simply Wall St, 22 hours ago</sub>  
  Owning Eli Lilly directly means your results lean heavily on what happens to that single business. Simply Wall St flags that Eli Lilly has a high level of...
- [Exchange-Traded Funds, Equity Futures Lower Pre-Bell Thursday Amid Sharp Decline in Bitcoin Price](https://www.google.com/goto?url=CAESqAEBxCJF138nKOycAPchbbB8lxugMyNi3BZTjYbktfDzguOnmqU4pUizIxgdnSFezYZPZ8aJxDTS7NiFElH4He9DyBdC0QWEGyHMxDHe5ZGp54-rJljnQuhd8vypCBkyITI79VVnB4_LT2SlZbrWRRwDUpi8lTzQeUrvGJ5-5n4uI67FWiQ3kkEFVL1uTwu6oUOOqHIi5zgomXj80TGcryunrMuX4-Cg9Jo&gsessionid=t3rZQmqubx-9VC8wohz-ijUrYsxLCn6ABDo4LP6odI_xiBNXDvdLsQ)  
  <sub>Moomoo, 44 minutes ago</sub>  
  Thebroad market exchange-traded fund SPDR S&P 500 ETF Trust (SPY) was down 0.7% and the actively traded Invesco QQQ Trust (QQQ) was 0.5% lower in Thursday's...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 91.16 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 91.27 (-0.1%), 50d 87.74 (+3.9%), 200d 85.16 (+7.1%); 50d above 200d
Momentum: RSI(14) 53.9 | MACD 0.861 vs signal 1.105 (histogram -0.244)
Returns: 1d -0.6% | 5d -1.2% | 1m +2.5% | 3m +6.9%
52-week range: 76.62 - 92.68 (now 90.5% of the way up)
Volatility: ATR(14) 1.42 (1.6% of price) | annualised 20d 15.4%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Consumer Defensive
What it holds: P/E 24.06 | P/B 4.52 | P/S 1.32 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +11.4% a year | beta to the market 0.39
Cost and size: expense ratio 0.08% | net assets 15.03B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Walmart Inc 11.1%, Costco Wholesale Corp 9.1%, Procter & Gamble Co 7.6%, Coca-Cola Co 7.4%, Philip Morris International Inc 6.6%
Sector mix: Consumer defensive 97.0%, Financial services 1.5%, Consumer cyclical 1.5%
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
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +6.0% above the current prices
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
Shares outstanding: 210.17M | fund size: 19.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, flat fund flows, mixed technicals, strong but limited analyst coverage.

**Main reasons it gave:**
- Flat fund flows (0% change) indicating no net inflow/outflow
- Analyst coverage 45.4% of fund, 100% buy rating with +10.3% price target
- Technical indicators show short‑term weakness (price below 20‑day SMA, MACD below signal)
- Macro environment unchanged: modest yield increases, no surprise data, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Health Care Select Sector SPDR ETF (XLV) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/XLV/)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  State Street Health Care Select Sector SPDR ETF (XLV) · -0.63% · -0.57% · 25.38% · 18.58% · 18.91% · 41.06% · 639.77%. Key events. Baseline.
- [8 Of 11 Sectors Rise Wednesday As Defensives Lead](https://www.benzinga.com/etfs/sector-etfs/26/12/63796229/8-of-11-sectors-rise-wednesday-as-defensives-lead)  
  <sub>Benzinga, 23 hours ago</sub>  
  Eight of 11 sectors are higher in Wednesday's regular session, with defensive sectors holding two of the top three positions. The leaders are separated...
- [Why Eli Lilly Risks May Look Different Inside 3 ETFs](https://www.google.com/goto?url=CAESoAEBxCJF1_EJ6IUybD_euz5ogxWc6CMLG9LPk0_Lz_3EwvwmJcYDVE6xOHvkHLLdtUm-xy0C-30zj3iBpJYQ-3owEy8T2bPdMWwmcE2_kKUnyzNX_Ba2UMtwHy5qeN5XApycsJ_h2w3wJkVV9cYoxKH3fcQ_9itei-GRjM2fgsSn37_f9IGX4Y2O06KGE_JLZRNJNSCNUjQ-9c4OjTb-av7q&gsessionid=0gKqpsG0S3I6ab-RvH-BC8BXwXTAg6lEF6QIdRzj0gZfaiw1uNhEiA)  
  <sub>Simply Wall St, 22 hours ago</sub>  
  Owning Eli Lilly directly means your results lean heavily on what happens to that single business. Simply Wall St flags that Eli Lilly has a high level of...
- [IHE: Concentrated Bet In Pharma Companies (NYSEARCA:IHE)](https://www.google.com/goto?url=CAESkQEBxCJF10J52Iv76sBVBlTrwJQXxpg_6s3dlqBaqMNcE5ODLUcP_D39Dd8_e9A4dIMky1LyqDWGmpZztQN1mtMMvNLh21PJVQQNNk4Z37QsxgLCikZslR1ayW0RQCVO1tiSMC8INtB1MrXn_iJFURfmZPVHc8MZ10eCF8BZzzrF9z6-oqlWwRe6L3He36NWrGqX&gsessionid=0gKqpsG0S3I6ab-RvH-BC8BXwXTAg6lEF6QIdRzj0gZfaiw1uNhEiA)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  The iShares US Pharmaceuticals ETF offers liquid, concentrated pharmaceutical exposure suitable for long-term or tactical allocations.
- [Why ETFs Could Make Sense For Eli Lilly Investors Now](https://www.google.com/goto?url=CAESlQEBxCJF115KZJ1B1xAbPFKriCpEEiY1WEh1M2-CBrEYkf06prdv_kO1jl-UKi52gKF59NmDCLqTrqtLKV5_pXznkIKivq3ImjkMeS2lahIrLbOdcDkQADkOApxAtLsnmbu1ESC0hizdF0_S31PTpnJV1VqMgkbRNjquM3_gCfIugePWZ8ajt54jhhxjZLNuLL50xIRKNg&gsessionid=0gKqpsG0S3I6ab-RvH-BC8BXwXTAg6lEF6QIdRzj0gZfaiw1uNhEiA)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  If you like Eli Lilly for its treatments in areas like diabetes or cancer, owning the stock directly means all of its company specific quirks affect your...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 182.86 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 184.22 (-0.7%), 50d 178.80 (+2.3%), 200d 161.92 (+12.9%); 50d above 200d
Momentum: RSI(14) 51.3 | MACD 0.654 vs signal 1.161 (histogram -0.507)
Returns: 1d -0.5% | 5d -0.4% | 1m -0.6% | 3m +5.5%
52-week range: 142.84 - 189.66 (now 85.5% of the way up)
Volatility: ATR(14) 3.40 (1.9% of price) | annualised 20d 22.2%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.45</summary>

```text
Fund type: Health
What it holds: P/E 30.14 | P/B 4.82 | P/S 1.66 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +13.0% a year | beta to the market 0.41
Cost and size: expense ratio 0.08% | net assets 49.10B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Eli Lilly and Co 16.9%, Johnson & Johnson 9.8%, AbbVie Inc 7.8%, Merck & Co Inc 5.5%, UnitedHealth Group Inc 5.4%
Sector mix: Healthcare 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.65</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.65</summary>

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
Share count change: 1 week: +0.0% (0.00) over 15d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 197.42M | fund size: 36.10B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro catalyst or decisive technical break; analyst view is bullish but limited to 54% coverage, fundamentals are solid but not compelling enough to outweigh neutral macro backdrop; fund flows are flat.

**Main reasons it gave:**
- Analyst coverage of top holdings (54.1% weight) all buy with +13.3% price target
- Fund flows flat: no net creations or redemptions in past week/month
- Technicals: price above SMAs, RSI 56, MACD positive, but volume 0.1× 20‑day average and price near 52‑week high
- Macro: yields rising across curve, dollar stronger, no surprise inflation or employment data

<details><summary><b>News</b> — score +0.00</summary>

- [Macy’s Fell 14% After Raising Its Outlook. Here’s How Much the Selloff Mattered to XRT](https://247wallst.com/investing/etf/2026/12/02/macys-fell-14-after-raising-its-outlook-heres-how-much-the-selloff-mattered-to-xrt/)  
  <sub>19 hours ago</sub>  
  Macy's lifted its guidance for the third time this year and still got punished by Wall Street. Retail ETF holders face a different question: does one ugly....
- [Exchange-Traded Funds, Equity Futures Lower Pre-Bell Thursday Amid Sharp Decline in Bitcoin Price](https://www.moomoo.com/news/post/1006573516/exchange-traded-funds-equity-futures-lower-pre-bell-thursday-amid)  
  <sub>44 minutes ago</sub>  
  Thebroad market exchange-traded fund SPDR S&P 500 ETF Trust (SPY) was down 0.7% and the actively traded Invesco QQQ Trust (QQQ) was 0.5% lower in Thursday's....
- [State Street Industrial Select Sector SPDR ETF (XLI) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXZSILKJQ3d24mtFBb6QFuG16F_QWsJjflR5586e6gMTBcuPXBow1AyJgUe_31VINvyewI2-lZmcZ91yPAVCbc3sj0s2i2yM9uEJ4QDnlotWCM8_QC0Zbcf4rubNF92g&gsessionid=Xhra-1ZvMBXMailbiAnbHZrrXZ3KQlH_3zDPPU8BArmofXR1Nj2ZUQ)  
  <sub>6 hours ago</sub>  
  Find the latest State Street Industrial Select Sector SPDR ETF (XLI) stock quote, history, news and other vital information to help you with your stock....
- [Macy’s And Signet Slipped As Consumer ETFs Turned Up](https://www.google.com/goto?url=CAESjAEBxCJF14iJQ6nMLkNxODHTJEp30bw9-dnxATIugbE-XgBjhjIAUQrr4EGNRmE53HPbauimIQaS4oLmKydT2CZGypbaapBKMjJzESdejkcGmDKOpMjzVcDqkSTCLB-ngBnb9nA8P4zJBxjeKPJPk07Kq_9fy00qyxqrWaextXMAVqdYUpudD_CPJ706yg&gsessionid=Xhra-1ZvMBXMailbiAnbHZrrXZ3KQlH_3zDPPU8BArmofXR1Nj2ZUQ)  
  <sub>19 hours ago</sub>  
  Macy's shares fell nearly 14% and Signet dropped nearly 5%, even as the consumer staples ETF gained 1.5% on Wednesday afternoon..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 120.33 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 118.85 (+1.2%), 50d 115.44 (+4.2%), 200d 115.44 (+4.2%); 50d below 200d
Momentum: RSI(14) 56.2 | MACD 1.154 vs signal 0.978 (histogram 0.176)
Returns: 1d -0.8% | 5d +2.4% | 1m +2.6% | 3m +3.3%
52-week range: 105.66 - 124.52 (now 77.8% of the way up)
Volatility: ATR(14) 2.50 (2.1% of price) | annualised 20d 30.2%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.25</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 24.15 | P/B 5.62 | P/S 2.30 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +13.3% a year | beta to the market 1.10
Cost and size: expense ratio 0.08% | net assets 22.40B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Amazon.com Inc 21.3%, Tesla Inc 18.8%, The Home Depot Inc 5.5%, McDonald's Corp 4.5%, TJX Companies Inc 4.1%
Sector mix: Consumer cyclical 98.8%, Technology 1.2%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.25</summary>

_Not available today._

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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 54.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 15d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 120.25M | fund size: 14.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.24 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 70.54 (-1.8%), 50d 79.58 (-13.0%), 200d 89.25 (-22.4%); 50d below 200d
Momentum: RSI(14) 38.2 | MACD -3.094 vs signal -3.810 (histogram 0.716)
Returns: 1d -1.5% | 5d +2.6% | 1m -11.6% | 3m -28.5%
52-week range: 64.56 - 102.94 (now 12.2% of the way up)
Volatility: ATR(14) 2.19 (3.2% of price) | annualised 20d 41.5%
Volume: 0.04x the 20-day average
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
Three-year record: +13.2% a year | beta to the market 0.44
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
Weighted price target: +70.2% above the current prices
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
Share count change: 1 week: -6.2% (-39.80M) over 7d | 1 month: -3.5% (-22.28M) over 30d
Shares outstanding: 8.75M | fund size: 605.77M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Resilient REIT Ltd (R1LA.DU) performance history](https://uk.finance.yahoo.com/quote/R1LA.DU/performance/)  
  <sub>Yahoo Finance UK, 20 hours ago</sub>  
  Dusseldorf - Delayed Quote • EUR. Resilient REIT Ltd (R1LA.DU). 3.6600 +0.0400 (+1.10%). As of 2 December at 19:30:08 CET. Market open.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.46 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 58.42 (+0.1%), 50d 59.32 (-1.5%), 200d 58.68 (-0.4%); 50d above 200d
Momentum: RSI(14) 49.1 | MACD -0.602 vs signal -0.739 (histogram 0.137)
Returns: 1d -0.5% | 5d +2.8% | 1m -2.9% | 3m -6.4%
52-week range: 52.47 - 62.64 (now 58.8% of the way up)
Volatility: ATR(14) 0.92 (1.6% of price) | annualised 20d 23.1%
Volume: 0.06x the 20-day average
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
Three-year record: +20.0% a year | beta to the market 0.73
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
Weighted price target: +12.7% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 94.80M | fund size: 5.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [EWJ: Reiterating My Buy Rating Due To Solid Fundamentals And Low Valuations (NYSEARCA:EWJ)](https://seekingalpha.com/article/4974067-ewj-reiterating-my-buy-rating-due-to-solid-fundamentals-and-low-valuations)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  The iShares MSCI Japan ETF is rated a Buy, as 15.7x earnings and 14.0% long-term EPS growth support value, with shares below a declining 200-day average.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.29 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 89.20 (+2.3%), 50d 93.28 (-2.1%), 200d 92.00 (-0.8%); 50d above 200d
Momentum: RSI(14) 52.5 | MACD -0.872 vs signal -1.509 (histogram 0.638)
Returns: 1d +0.1% | 5d +4.6% | 1m -1.4% | 3m -6.8%
52-week range: 79.74 - 99.32 (now 59.0% of the way up)
Volatility: ATR(14) 1.67 (1.8% of price) | annualised 20d 37.1%
Volume: 0.11x the 20-day average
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
Weighted price target: +22.5% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 227.85M | fund size: 20.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.10 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 57.98 (-1.5%), 50d 58.13 (-1.8%), 200d 58.19 (-1.9%); 50d below 200d
Momentum: RSI(14) 46.0 | MACD -0.370 vs signal -0.376 (histogram 0.006)
Returns: 1d -1.2% | 5d +1.5% | 1m +0.3% | 3m -8.8%
52-week range: 51.63 - 63.23 (now 47.2% of the way up)
Volatility: ATR(14) 0.96 (1.7% of price) | annualised 20d 23.9%
Volume: 0.01x the 20-day average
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
Three-year record: +27.2% a year | beta to the market 0.91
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
Ratings by weight: buy 76.3% | hold 23.7% | sell 0.0% (mean 2.28 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.0% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ดูข้อมูลราคา Options หุ้นสหรัฐฯ แบบเรียลไทม์ล่าสุดวันนี้](https://www.moomoo.com/th/quote/options-us/total-volume/stock?chain_id=Name1K9-3FXPhg.1lgt6l0&global_content=%7B%22promote_id%22%3A20742,%22sub_promote_id%22%3A16,%22f%22%3A%22www.moomoo.com%2Fth%2Fstock%2FPLTR-US%22%7D)  
  <sub>Moomoo, 9 hours ago</sub>  
  Featured Tech Stocks represent leading technology companies with strong market presence, influential in their industries, and notable for robust innovation...
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 13 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...
- [No Official BRICS Currency Exists: 3 Ways to Invest in BRICS Markets](https://www.google.com/goto?url=CAESbgHEIkXXg0Ap_5kGfYvEwoxcUUnLAwxJWQjsW20-yhG8fKWWeoHJiwtiGCQi3YRjaT2zXtzSMyulRtqNZJWuXOTLQKichAWk8Y9Uz-sH-aWCdTmK1N084RdyPWs9zaKTucdIpk3qTzy2_dipgmrI&gsessionid=pE4hS7r8Tg3Bg5Aqlo4Owd-tNBSObIThLYoAxzkAOS5MNVPGI78Vqw)  
  <sub>EBC Financial Group, 6 hours ago</sub>  
  No official BRICS currency exists. Discover 3 ways to invest in BRICS markets through national currencies, local-currency bonds and equity ETFs.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.90 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 31.34 (+1.8%), 50d 35.77 (-10.8%), 200d 36.56 (-12.7%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.932 vs signal -1.454 (histogram 0.522)
Returns: 1d -1.0% | 5d +5.8% | 1m +0.5% | 3m -16.3%
52-week range: 28.54 - 43.54 (now 22.4% of the way up)
Volatility: ATR(14) 1.06 (3.3% of price) | annualised 20d 47.9%
Volume: 0.06x the 20-day average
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
Three-year record: +4.1% a year | beta to the market 0.92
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
Weighted price target: +36.5% above the current prices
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
Shares outstanding: 200.55M | fund size: 6.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Best Defense ETFs Compared: ITA vs PPA vs XAR](https://envantermedya.com/en/best-defense-etfs-ita-vs-ppa-vs-xar/)  
  <sub>Envanter Medya, 10 hours ago</sub>  
  Best defense ETFs compared: ITA vs PPA vs XAR expense ratios, net assets, index weighting and top holdings from iShares, Invesco and SPDR data.
- [Iranian strikes batter ships, U.S. drones in Hormuz - report (ITA:BATS)](https://seekingalpha.com/news/4678912-iranian-strikes-batter-ships-u-s-drones-in-hormuz-report)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  Iranian drones and missiles hit at least 15 commercial vessels under U.S. escort in November, while Iran downed eight U.S..
- [China’s space weapon test highlights growing military competition in orbit (PPA:NYSEARCA)](https://www.google.com/goto?url=CAESrAEBxCJF15xKfkIFgApkm4eSIOE_rRqw2cIeIDZfVDfcOoLeJ1pIwJ2TYFFq1AQHVMWln-4Nm1grnMClmZb8jYM5GpmvkrmIe8LGWQUrnWxGc0NmqwTu7FvkSECmPQ2zPmwB19zqkaPkKwVswwHb5mt0WgKP4LDgWYscwSJUE2di29mjSYNugBNPTuqJKJSC8mPrXln4Ipb8p6HNSp5z_Geg0ruDYbzL3GkF6GdQ&gsessionid=o0w65zKl4eLKFMXjpmbvpn_0FRMfM2bwWJSqxcpe9EeLoFWTv9tJRA)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  The Pentagon confirms China tested a space weapon; Reuters reports it can attack satellites, while CBO projects the wider effort could cost over $700...
- [KTOS Stock News Today: Latest Updates & Live Price | MEXC](https://www.google.com/goto?url=CAESYQHEIkXXKbwTOI-vQKfs_vdl9fZUaIXNzuQjqvDL0l-hs0VnozbeOmYY8SJ0a1mEV_AN2dNohAjR_VZnPQGC-F1jtqifRFSX2jHvUC6XVEiYG1TdqXEiYUKUohKnyADO8UA&gsessionid=o0w65zKl4eLKFMXjpmbvpn_0FRMfM2bwWJSqxcpe9EeLoFWTv9tJRA)  
  <sub>MEXC, 13 hours ago</sub>  
  Get the latest Kratos Defense & Security Solutions, Inc. (KTOS) news, earnings updates, and market-moving headlines alongside the live KTOS price.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.00 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 70.27 (+3.9%), 50d 69.74 (+4.7%), 200d 75.41 (-3.2%); 50d below 200d
Momentum: RSI(14) 60.4 | MACD 0.413 vs signal -0.025 (histogram 0.438)
Returns: 1d +0.4% | 5d +6.1% | 1m +1.3% | 3m -3.1%
52-week range: 66.17 - 84.41 (now 37.4% of the way up)
Volatility: ATR(14) 1.65 (2.3% of price) | annualised 20d 32.5%
Volume: 0.07x the 20-day average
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
Weighted price target: +14.2% above the current prices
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
Share count change: 1 week: -5.6% (-732.01M) over 7d | 1 month: +192.9% (8.15B) over 30d
Shares outstanding: 169.54M | fund size: 12.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [What's Going On With Meta Platforms Stock Wednesday?](https://www.benzinga.com/markets/tech/26/12/63795344/whats-going-on-with-meta-platforms-stock-wednesday-6)  
  <sub>Benzinga, 23 hours ago</sub>  
  META shares dip amid tech weakness following the $299 Muse Charm launch, while Evercore projects $45B in new AI revenue.
- [ETFs Are Net Sellers of Alphabet (GOOG) on Dec. 1](https://www.gurufocus.com/news/9237215/etfs-are-net-sellers-of-alphabet-goog-on-dec-1)  
  <sub>GuruFocus, 4 hours ago</sub>  
  On Tuesday, 36 ETFs were buying Alphabet (GOOG) shares versus 15 selling, yet ETF flows were net negative because the sellers traded in larger amounts…
- [ETFs Are Net Sellers of Meta Platforms (META) on Dec. 1](https://www.google.com/goto?url=CAESlwEBxCJF13JPVDdTyTEMt4VTdNo_6twEM-D40ReLmTB5rcb0he2ls3falZ0P4go99CFk3V71nBHGjoWhTv2hhGu7B_yaqD2NSBU68hao32q8dw5wx17vrfYzepvZqpcG67DU-INDhbGYLCGgao2sDZYvOXvfDAAIPWQWydD20Ya9yV4LjGwIwDwOrz9W8ZpSaPOgH2QWV_Ss&gsessionid=57wCZno3Dv5IcggtgrSeDlF6pqbZcGr70wIczfzAJEz7ELp0TUiQHw)  
  <sub>GuruFocus, 4 hours ago</sub>  
  ETFs sold a net $163.2 million of Meta Platforms (META) on Tuesday, with 18 funds selling and 43 buying. Because more funds traded the other way but in…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 108.79 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 106.50 (+2.2%), 50d 107.71 (+1.0%), 200d 111.69 (-2.6%); 50d below 200d
Momentum: RSI(14) 55.0 | MACD 0.554 vs signal -0.207 (histogram 0.761)
Returns: 1d -1.6% | 5d +3.2% | 1m +7.2% | 3m -4.0%
52-week range: 99.90 - 120.08 (now 44.1% of the way up)
Volatility: ATR(14) 2.40 (2.2% of price) | annualised 20d 26.7%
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
Three-year record: +18.0% a year | beta to the market 0.93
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
Weighted price target: +29.2% above the current prices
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
Share count change: 1 week: -5.8% (-1.30B) over 7d | 1 month: -14.2% (-3.49B) over 30d
Shares outstanding: 193.44M | fund size: 21.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [10 utilities stocks that fell the most in November 2026 (XLU:NYSEARCA)](https://seekingalpha.com/news/4678843-10-utilities-stocks-that-fell-the-most-in-november-2026)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The 10 worst-performing U.S. utilities stocks fell in November 2026, led by Otter Tail down 14.11%, UGI down 11.59% and Oklo down 8.67%.
- [State Street Health Care Select Sector SPDR ETF (XLV) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/XLV/)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  Find the latest State Street Health Care Select Sector SPDR ETF (XLV) stock quote, history, news and other vital information to help you with your stock...
- [State Street Financial Select Sector SPDR ETF (XLF) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXfuE0Cj0cDF6faDojzKncQQ3D3I8TgAu9ZJxMCPtgwNXOxe4oDo4omQ8Djl9VNcsuqRdtqwA_kXFyNWn5ZhKJujzuDGllBhX24ng49-7AaZDy5pc_HJWaqYA9IuZXnQ&gsessionid=2YCI_tkGmaNAD3d80v6iGqtGoRfE5u5K0fXsz2cTODU2tKGU7MZLEA)  
  <sub>Yahoo Finance Australia, 20 hours ago</sub>  
  Find the latest State Street Financial Select Sector SPDR ETF (XLF) stock quote, history, news and other vital information to help you with your stock...
- [Otter Tail Fell Most Among 10 Utility Stocks Tracked in November](https://www.google.com/goto?url=CAESagHEIkXXpVWDoQF5BWQNRPoxPPdMDOfsr7y2lMh_UcjaJRhGwldsabbpd6pIJXgc8qir7SqnfsApdnSCltHUsERmnEnwqSmJ9T_YejywkI-83AaASkLm29IUAxvtbbwzdvGFiM2zrF90Tos&gsessionid=2YCI_tkGmaNAD3d80v6iGqtGoRfE5u5K0fXsz2cTODU2tKGU7MZLEA)  
  <sub>www.tokenpost.com, 20 hours ago</sub>  
  Otter Tail declined 14.11%, followed by UGI at 11.59% and Oklo at 8.67% as volatility weighed on U.S. electric and gas utility companies.
- [32 ETFs Add to Southern Company (SO) on Tuesday](https://www.google.com/goto?url=CAESkAEBxCJF18SpBCnnuFaEsLph_nKQZ73JhBp0bwrGLY6PisWGjZIUaW62GpzMaFNirZ7zRQiY6rSLuhdnqvLoYwf1SiA704Bb7kRkbXaJkmCdOA6E8eB4JITo7i6fdkHdmyhPUahGQmS4I36rjTRLk1avQApQHd3_XUMp8v3VcLDEMmEaEBg7fKagZhxP2iwkttI&gsessionid=2YCI_tkGmaNAD3d80v6iGqtGoRfE5u5K0fXsz2cTODU2tKGU7MZLEA)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETF flows turned positive for The Southern Company on Tuesday, Dec. 1, ending a one-day stretch of net selling. ETFs bought a net $19.0 million of the…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.71 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 43.66 (+2.4%), 50d 42.39 (+5.5%), 200d 44.29 (+0.9%); 50d below 200d
Momentum: RSI(14) 66.5 | MACD 0.397 vs signal 0.344 (histogram 0.053)
Returns: 1d +0.5% | 5d +2.5% | 1m +3.0% | 3m +3.9%
52-week range: 39.25 - 47.73 (now 64.4% of the way up)
Volatility: ATR(14) 0.58 (1.3% of price) | annualised 20d 13.2%
Volume: 0.11x the 20-day average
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
Three-year record: +14.7% a year | beta to the market 0.34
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
Weighted price target: +8.6% above the current prices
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
Shares outstanding: 163.27M | fund size: 7.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Positioning: net long down 2.6% week, indicating slight bearish pressure
- Technical: price above 20‑day SMA but below 50‑day SMA, RSI 47.6 (neutral)
- Macro: no surprise in rates or inflation; yields rose modestly, dollar up, VIX down
- Cost of holding: -6.3% annual roll cost, tailwind for short but not decisive

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 11.00 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 10.93 (+0.6%), 50d 11.47 (-4.1%), 200d 10.41 (+5.7%); 50d above 200d
Momentum: RSI(14) 47.6 | MACD -0.117 vs signal -0.176 (histogram 0.059)
Returns: 1d +0.5% | 5d -0.6% | 1m -0.5% | 3m -3.4%
52-week range: 9.02 - 12.47 (now 57.4% of the way up)
Volatility: ATR(14) 0.22 (2.0% of price) | annualised 20d 31.6%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.10</summary>

```text
Cost of holding this fund instead of sugar itself: -6.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -3.4%, commodity +0.0%, gap -3.4% | 6 months: fund +13.4%, commodity +26.6%, gap -13.2% | 12 months: fund +14.3%, commodity +20.6%, gap -6.3%
A commodity fund holds futures, not sugar, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.10</summary>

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
Share count change: 1 week: -3.4% (-2.08M) over 7d | 1 month: +16.9% (8.46M) over 30d
Shares outstanding: 5.33M | fund size: 58.61M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro surprise: yields up modestly, Fed target unchanged
- Technicals neutral: price above 20‑day SMA but below 50‑day and 200‑day SMAs, low volume
- Positioning shows net short 4% with weekly reduction of 2.2% OI, not extreme
- Cost of holding fund is -8.9% annual, heavy roll cost penalizing longs

<details><summary><b>News</b> — score +0.00</summary>

- [Corn Bulls Push Back into the Wednesday Close](https://www.barchart.com/story/news/9119412/corn-bulls-push-back-into-the-wednesday-close)  
  <sub>Barchart.com, 1 hour ago</sub>  
  Corn prices are fading back on Thursday morning, with losses of 2 to 3 cents Futures posted Wednesday gains of 3 to 6 ¼ cents across the board on Wednesday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 17.44 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 17.21 (+1.3%), 50d 17.89 (-2.5%), 200d 18.16 (-4.0%); 50d below 200d
Momentum: RSI(14) 50.1 | MACD -0.110 vs signal -0.215 (histogram 0.105)
Returns: 1d -0.9% | 5d +1.3% | 1m +1.5% | 3m -13.5%
52-week range: 16.47 - 20.29 (now 25.4% of the way up)
Volatility: ATR(14) 0.25 (1.4% of price) | annualised 20d 16.9%
Volume: 0.13x the 20-day average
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
Cost of holding this fund instead of corn itself: -8.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -13.5%, commodity -10.3%, gap -3.2% | 6 months: fund +1.2%, commodity +8.8%, gap -7.6% | 12 months: fund -3.4%, commodity +5.5%, gap -8.9%
A commodity fund holds futures, not corn, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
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
Share count change: 1 week: -2.1% (-2.31M) over 7d | 1 month: -17.9% (-23.40M) over 30d
Shares outstanding: 6.16M | fund size: 107.44M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro surprise: yields rose modestly, no policy shift
- Technicals: price below 20d/50d SMAs, RSI 35.7, volume 0.06x 20d avg, no decisive break
- Positioning: net long down 1.1% OI, crowding short at 2% percentile
- Cost of holding: -5.2% annual roll cost, heavy but historical

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 33.58 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 35.05 (-4.2%), 50d 37.82 (-11.2%), 200d 37.82 (-11.2%); 50d above 200d
Momentum: RSI(14) 35.7 | MACD -1.477 vs signal -1.477 (histogram -0.000)
Returns: 1d -0.2% | 5d +3.3% | 1m -12.8% | 3m -15.9%
52-week range: 32.35 - 41.43 (now 13.5% of the way up)
Volatility: ATR(14) 0.79 (2.3% of price) | annualised 20d 33.0%
Volume: 0.06x the 20-day average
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
Cost of holding this fund instead of copper itself: -5.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -15.9%, commodity -13.9%, gap -1.9% | 6 months: fund -15.5%, commodity -13.1%, gap -2.4% | 12 months: fund +4.5%, commodity +9.7%, gap -5.2%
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
Share count change: 1 week: -2.6% (-17.61M) over 7d | 1 month: +9.4% (57.75M) over 30d
Shares outstanding: 20.00M | fund size: 671.74M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Macro: modest rise in Treasury yields and dollar index, VIX down but still elevated, no surprise data
- Technical: GLD price below 20‑day, 50‑day and 200‑day SMAs, indicating a downtrend; low volume
- Positioning: large speculators net long 27.1% of OI, up 1.9% week‑over‑week, crowding at 58th percentile
- Fund flows: flat over the past month, share count unchanged
- Cost of holding: near‑zero annual cost (-0.8%), physically backed, no significant drag

<details><summary><b>News</b> — score +0.00</summary>

- [SPDR Gold Shares Tokenized ETF (Derivatives) to EUR (GLD/EUR) Today | 1 GLD to EUR Live Rate & Calculator](https://www.binance.com/en-UZ/price/spdr-gold-shares-tokenized-etf-derivatives/EUR)  
  <sub>Binance, 4 hours ago</sub>  
  Check the live GLD to EUR rate today on Binance. 1 GLD = €315.92, up 2.89% in the last 24h. Track the latest GLD price in EUR (GLD/EUR) using our crypto...
- [GLD NTA 02-12-2026 $3.50512](https://www.businessdesk.co.nz/nzx-announcements/gld-etf-units/484938/)  
  <sub>BusinessDesk, 12 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 02-12-2026 $3.50512. Financial updates and company disclosures on BusinessDesk.
- [GDX: Beware The Value Trap (NYSEARCA:GDX)](https://www.google.com/goto?url=CAESfQHEIkXXoNp7wuL7m5qE4wo1AvwQ6e7zzH_JoN8hGSO-fI9DQ38RBWMkHkYxc-R0IJdBDoj7cTIX-wIuX0PrSB1uG_fQToRE9WrRx6wCI_pc8IVtaveFPpKBrWqYNUBhF6oqBt8eOVJf-dBx0MMN4k1rsAU2zOPqfuPfRARn&gsessionid=Rk_a7gBmLV_Ri0Wt-Ri2Oszw26hFhMzWquZj_NhvTaZy6YbFJMk8VA)  
  <sub>Seeking Alpha, 17 hours ago</sub>  
  VanEck Gold Miners ETF looks cheap at 6x EV/EBITDA and 12x earnings, but trailing profits reflect peak gold prices and cheaper energy.
- [SPDR Gold Shares Tokenized ETF (Derivatives) Price Today | Live GLD Price, Chart & Market Data](https://www.google.com/goto?url=CAESiQEBxCJF15--Yc1QjRTqv02sRwNh-hIAhXSFWa-sNusRxQ_g8pyvPjZu-jEO3NgTDAZ_rtkapQADScsOIRIeypPt4qqVmc7AYTGwnBatp92e8m3DfxDY_Ylt39GL8nsqqSS1-YZ0XsyE7T2YkQb0vMrT7I8aJFUiQOxWWvK4gRvLmIwG_0B_F3j9YA&gsessionid=Rk_a7gBmLV_Ri0Wt-Ri2Oszw26hFhMzWquZj_NhvTaZy6YbFJMk8VA)  
  <sub>Binance, 4 hours ago</sub>  
  1 SPDR Gold Shares Tokenized ETF (Derivatives) currently costs $342.2, up 2.89% in the last 24h. Track the live GLD price, market cap, historical chart,...
- [Gold Miners ETF Climbs 16% in Under Two Weeks as Precious Metals Rebound](https://www.google.com/goto?url=CAESwAEBxCJF1-xrOO1MHiEKRMTJJiP0wOb_acqm72kqOnbxLadYAuUAjXcf8RlURmjlKX2xs7OcxmalpIOJDvnlnf4EGTmbuXl3OtLz4Mgi_TUSfH1foKTnjnowR1Q_1FpTR12NqqXBHHP9QJ-_La300QBsWYVCujub5gJpfBC9PDjX3rqD8BinWk6BWho9NFtvzG8Ha0PhsutBVh4kZ2gX8700R4kp0tcWsANQ7Kym_Epuglg927B30SmwukRp9uqUnAM&gsessionid=Rk_a7gBmLV_Ri0Wt-Ri2Oszw26hFhMzWquZj_NhvTaZy6YbFJMk8VA)  
  <sub>TradingView, 2 hours ago</sub>  
  TORONTO, Dec. 3, 2026 /CNW/ -- Canada News Group News Commentary - Precious metals miners have bounced back hard since late November. The VanEck Gold Miners...
- [Gold could fall to low $3,000s as dollar continues to rally, Forex.com analyst says (GLD:NYSEARCA)](https://www.google.com/goto?url=CAESsAEBxCJF13mUdN-gTNJvonSSY8CEdsiHzmbRKO85hAgWtW73JsmCm0cWjRnlM_4mfSsoEZ5hvl_oeD9QnWPt-ye1kZFEUNvCbYnlyKU9QDc-ayc0dJNInn_hHbGZrREfswuUCTXqd_-zRZIyks6CRes7vBg2qjbCt8qX_1P523etLbiJvpMQGVrhzMMm7G83dNfzNTCnckT1Q8ywObm4ds5f1o5IIRKBtRZn97MZswlFww&gsessionid=Rk_a7gBmLV_Ri0Wt-Ri2Oszw26hFhMzWquZj_NhvTaZy6YbFJMk8VA)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold prices could continue to slide toward the low $3000s, as it looks too soon to call a top in the US dollar, Forex.com analyst Fawad Razaqzada said.
- [Gold is on pace for its worst year since 2013, while Bitcoin is near a two-year low; ETFs offer brokerage access.](https://www.google.com/goto?url=CAESmgEBxCJF1xoVhgOE8H9D-qFd58Zm3NFHBBDMZV1_sDphQvSTgdAOqNL5GEGCNhMgRjYCoTZLzKU2M6UgGtFABvA7GPLGkWWHbGFBL8QllWAdmTjQu-36VzxVNonE2HziohCnPPWfOYzxnDYGn2x1KoARK2iSEiCc0T4iuA59o5-He15wkdV6SBILFrNvfjp4ICZeJesg-78Ax_9X&gsessionid=Rk_a7gBmLV_Ri0Wt-Ri2Oszw26hFhMzWquZj_NhvTaZy6YbFJMk8VA)  
  <sub>Pluang, 4 hours ago</sub>  
  As of Dec. 3, 2026, the S&P 500 was up 8.2% for the year, while gold was down 16% and Bitcoin had fallen 32.6%. The article says gold is on pace for its...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 344.80 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 347.02 (-0.6%), 50d 364.77 (-5.5%), 200d 400.78 (-14.0%); 50d below 200d
Momentum: RSI(14) 47.0 | MACD -9.864 vs signal -10.757 (histogram 0.893)
Returns: 1d +2.8% | 5d +5.3% | 1m -4.0% | 3m -15.9%
52-week range: 322.87 - 495.90 (now 12.7% of the way up)
Volatility: ATR(14) 7.86 (2.3% of price) | annualised 20d 31.8%
Volume: 0.30x the 20-day average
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
Cost of holding this fund instead of gold itself: -0.8% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -15.9%, commodity -16.5%, gap +0.6% | 6 months: fund -16.2%, commodity -15.9%, gap -0.3% | 12 months: fund -11.0%, commodity -10.2%, gap -0.8%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 260.30M | fund size: 89.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Positioning: net short fell 1.8% of open interest this week, now 0.8% of OI
- Cost of holding: -1.5% annual drag on fund versus physical silver
- Macro: no policy or data surprise; yields rose modestly, VIX down but still elevated
- Technicals: price below 20‑day, 50‑day and 200‑day SMAs, indicating downtrend

<details><summary><b>News</b> — score +0.00</summary>

- [Gold Miners ETF Climbs 16% in Under Two Weeks as Precious Metals Rebound](https://www.tradingview.com/news/prnewswire:b285555eff3d9:0-gold-miners-etf-climbs-16-in-under-two-weeks-as-precious-metals-rebound/)  
  <sub>TradingView, 2 hours ago</sub>  
  TORONTO, Dec. 3, 2026 /CNW/ -- Canada News Group News Commentary - Precious metals miners have bounced back hard since late November. The VanEck Gold Miners...
- [Gold or Silver: Which Precious Metal Is the Better Buy in 2027?](https://finance.yahoo.com/markets/commodities/articles/gold-silver-precious-metal-better-212101906.html)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  Back in late January, gold and silver reached their all-time highs of roughly $5,589 and $122 per troy ounce, respectively. At the time, expectations for...
- [Nippon Silver ETF Share Price Gains Nearly 4% as Silver Rallies Ahead of US Jobs Data and Fed Decision](https://www.google.com/goto?url=CAESzQEBxCJF18TH4fOkZpsfkyCM0LcTR91rOaPxjaSqhUcsLamr2vcN5pdnysqCnm2bYiUW8xgSqYHo2_32ebwiXp9vLhQ5cO98Z6h6cvB12t-2VKngs1s9fTo-lpa4Tv0TKb0tIkykf-txjacPbQ2dryGn9SYvs3zFJ_ZrUYvNTHrVwSHupMHLM5l8IRbnj1xi_mnw8swxEjg1a86qDDDbQsDqh2q1VniltOiSJmagSdeVY-rD8PbJKyMdAqaWc7b24hd-KtPrMeGrdfI8tX-Q&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>Kotak Neo, 4 hours ago</sub>  
  Nippon India Silver ETF closed 3.66% higher at ₹149.94 on December 3 as silver prices rallied following weaker-than-expected US employment data.
- [Silver ETFs Jump Over 3%; Gold, Defence Also Rise](https://www.google.com/goto?url=CAESpgEBxCJF15WPIDS6Y4HPdvI1DrWlPhmFOPV2oCq0IWQsZrZnyAAEhlNciudIwnVNBMYJSP3nMIYvfdgKP5WUtV9O7JJid9uxLitAFnCKz_ZYbElPR6hM9WVUviecioJP7yPB9dFc0POYlZwu9AqV5hLC_kagLazGninDJ6rep024IK8wP5tG-aflOTg96eBgMgvdWoGiuTZ46hhzVk-Hwt-yQtyx7jSf&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>HDFC Sky, 9 hours ago</sub>  
  Mumbai, Dec 3: Gold and silver exchange-traded funds (ETFs) are higher in trade on Thursday, with all 26 gold funds and all 20 silver funds in the green.
- [Angel One Silver ETF — Holdings, SmartScore & Key Metrics](https://www.google.com/goto?url=CAESZwHEIkXX_VJfU193qgbTc0DDs8AcfeBJfY19z0ipv4hpMsviGhgMAw3AXJnsuUV3taX9uRS3koPjgNMfujLqbCg_RoAZ8WO8_NXBjpdIurei-OwUnXBdlcp2Iw9qIlQZm8-8VH4-S6w&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>Smartkarma, 22 hours ago</sub>  
  Angel One Silver ETF: top holdings, sector & country allocations, SmartScore, P/E, dividend yield, price momentum and beta. Managed by Angel One Asset...
- [Gold Falls 17% and Silver 39% as Saxo Weighs Potential Precious Metals Rebound](https://www.google.com/goto?url=CAESkAEBxCJF14plfaW1p3xsqgZ2GNR-NThpZzR6yqWQdeA2uJJ-zSVdjuILuV8T29zLCORTzcdgdJeebwCBwh19k3CHtjgz7X-dR86r_8u3UALJLkFLQTfqDxoRktNENhx4cQHCWZBHl9O5nZRHXPBAV89jEfdwRZ80oNXrgnrOAR6PMEN8L_gm6qZRglstCv_mg3E&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>CEO Magazyn, 19 hours ago</sub>  
  Gold has fallen 17% in 2026, silver 39% and platinum 37%, according to market analysis by Ole Hansen, head of commodity strategy at Saxo Bank.
- [Current price of silver as of Thursday, December 3, 2026](https://www.google.com/goto?url=CAESeQHEIkXXCfe5iCfKTb6zEx1eu_I95IzgVhJnmw3lPdF6FGBxo04mb1J6ULDEt49qeGIBMSZul3enGJto5IoXq8eRSgMzo1jMjutVyrq0K8yHR3cPIF91o7_6drElTc1R5Q6TOLjkYunQUNLyg4unjgm-NzMuo0NRE2U&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>Fortune, 2 hours ago</sub>  
  If you're worried about increased inflation, adding precious metals like silver to your portfolio can be a smart choice.
- [Professional Investors See Silver as a Major Buying Opportunity, New Research Reveals](https://www.google.com/goto?url=CAESawHEIkXX0yzk8rOv82Kwd5yW4uYiCMOj8W4qlSMrAKO3olwZ9hCZjkHqjLr_1L7GLQCHB7mGoDjQeC_2jI6tkvrGsqzFbxENcg8JzE2S8dsTFUOOhXutx7jbGuTW403ZOiWAlz5HRX-FXfNS&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>AZoMining, 8 hours ago</sub>  
  Institutional investors and wealth managers are confident in the future price movements of silver in the current market, new research from ST0x,...
- [Silver price today: Silver rises, according to FXStreet data](https://www.google.com/goto?url=CAESugEBxCJF15qZ4kIC3syLvodQpUU9JrdzQs2sMU8alUAhvtxhUo6HID1ALAGk-FJMPcQT4e73qK9zmgcHxupH3dxu9EAWzOCvdxydBP3DgSVB4Amcv8aXa0EyvojHUlh8Kgweegx928__AM7U6CxcXMbg5XmV6TfvTj6W081Fl94yiDMc6PIM1ss9zwVuieGojXk92JFUhDbmwZ5T_vdTS4xX__E_D2x6iH-4x9WIaPsw3KXVy8o4HC2F9Go&gsessionid=kxox07Kg1IzdmeHRdCrhZm_WsQq4JvNZmaiHK3xAS7uYEVUwfpXo8Q)  
  <sub>www.tmgm.com, 5 hours ago</sub>  
  Silver prices (XAG/USD) rose on Thursday, according to FXStreet data. Silver trades at $45.34 per troy ounce, up 1.64% from the $44.61 it cost on Wednesday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 41.78 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 41.94 (-0.4%), 50d 47.87 (-12.7%), 200d 59.79 (-30.1%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -2.528 vs signal -2.950 (histogram 0.422)
Returns: 1d +3.8% | 5d +12.6% | 1m -6.8% | 3m -31.0%
52-week range: 36.84 - 105.60 (now 7.2% of the way up)
Volatility: ATR(14) 1.73 (4.1% of price) | annualised 20d 56.4%
Volume: 0.32x the 20-day average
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
Cost of holding this fund instead of silver itself: -1.5% a year -- a steady drag
Measured: 3 months: fund -31.0%, commodity -30.6%, gap -0.4% | 6 months: fund -37.6%, commodity -37.0%, gap -0.6% | 12 months: fund -21.4%, commodity -19.9%, gap -1.5%
A commodity fund holds futures, not silver, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 341.45M | fund size: 14.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, no decisive technical break, modest bullish positioning but strong outflows and low volume; overall neutral stance.

**Main reasons it gave:**
- Positioning: net long 12.6% of open interest, +1.3% change week
- Fund flows: share count down -14.9% over month (outflows)
- Technicals: price above 20‑day, 50‑day, 200‑day SMAs; RSI 58; MACD positive; volume 0.13× 20‑day average
- Macro: yields up across curve, dollar up 1.36% week, VIX down to 20.15 (still elevated); no surprise data
- Cost of holding: 0.6% a year, close to zero (low drag)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.10</summary>

```text
Last close 26.58 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 25.90 (+2.6%), 50d 26.51 (+0.2%), 200d 25.48 (+4.3%); 50d above 200d
Momentum: RSI(14) 58.1 | MACD 0.052 vs signal -0.105 (histogram 0.157)
Returns: 1d -0.4% | 5d +2.3% | 1m +3.2% | 3m -4.4%
52-week range: 21.71 - 28.14 (now 75.7% of the way up)
Volatility: ATR(14) 0.30 (1.1% of price) | annualised 20d 16.1%
Volume: 0.13x the 20-day average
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
Cost of holding this fund instead of soybeans itself: 0.6% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -4.4%, commodity -2.8%, gap -1.5% | 6 months: fund +9.9%, commodity +12.4%, gap -2.5% | 12 months: fund +13.4%, commodity +12.8%, gap +0.6%
A commodity fund holds futures, not soybeans, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 12.6% of open interest (1,010,173 contracts)
Change on the week: +1.3% of open interest
Crowding: 35% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.20</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.4% (-960.98K) over 7d | 1 month: -14.9% (-6.89M) over 30d
Shares outstanding: 1.48M | fund size: 39.24M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Wheat (WEAT) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral call due to lack of material macro surprise, no decisive technical break, and mixed behavioural signals.

**Main reasons it gave:**
- Macro: yields up modestly, inflation 3.7% in line with expectations, no policy surprise
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs; RSI 41.6; volume 0.06× 20‑day avg; no decisive break
- Positioning: large speculators net short 17% of OI, down 1.8% week‑over‑week (low crowding)
- Fund flows: share count down 14.8% over past month, indicating net outflows

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 21.55 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 21.61 (-0.3%), 50d 22.94 (-6.1%), 200d 23.65 (-8.9%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -0.391 vs signal -0.501 (histogram 0.110)
Returns: 1d -0.5% | 5d +1.2% | 1m -1.7% | 3m -20.5%
52-week range: 19.88 - 28.00 (now 20.6% of the way up)
Volatility: ATR(14) 0.39 (1.8% of price) | annualised 20d 22.0%
Volume: 0.06x the 20-day average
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
Cost of holding this fund instead of wheat itself: -7.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -20.5%, commodity -19.3%, gap -1.3% | 6 months: fund -4.1%, commodity +2.1%, gap -6.2% | 12 months: fund +3.1%, commodity +10.5%, gap -7.4%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.35</summary>

```text
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 17.0% of open interest (482,420 contracts)
Change on the week: -1.8% of open interest
Crowding: 18% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.35</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.7% (-1.59M) over 7d | 1 month: -14.8% (-40.89M) over 30d
Shares outstanding: 10.91M | fund size: 235.02M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [UNG Trailed Natural Gas Prices by $154,470 on $300,000. Futures Rolls Are a Big Reason Why](https://247wallst.com/investing/etf/2026/12/02/ung-trailed-natural-gas-prices-by-154470-on-300000-futures-rolls-are-a-big-reason-why/)  
  <sub>24/7 Wall St., 15 hours ago</sub>  
  Natural gas fell hard over five years, yet a fund built to follow it fell far harder. The culprit sits in how the fund holds gas, and most investors never...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.95 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 10.04 (-0.9%), 50d 10.20 (-2.4%), 200d 10.83 (-8.1%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -0.038 vs signal -0.019 (histogram -0.019)
Returns: 1d +0.8% | 5d -3.4% | 1m +9.0% | 3m -5.1%
52-week range: 9.00 - 16.90 (now 12.0% of the way up)
Volatility: ATR(14) 0.43 (4.4% of price) | annualised 20d 59.2%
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
Cost of holding this fund instead of natural gas itself: -6.9% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -5.1%, commodity +22.0%, gap -27.2% | 6 months: fund -17.9%, commodity +6.5%, gap -24.4% | 12 months: fund -33.5%, commodity -26.6%, gap -6.9%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 12.08M | fund size: 120.24M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Crude oil takes a breather from rally as Persian Gulf attacks slow, U.S. inventories increase](https://seekingalpha.com/news/4678946-crude-oil-takes-a-breather-from-rally-as-persian-gulf-attacks-slow-us-inventories-increase)  
  <sub>14 hours ago</sub>  
  Oil futures rose modestly as the market took a breather following the latest US data showing a bigger-than-expected weekly build in commercial crude oil....
- [Crude inventory rises by 3.3M barrels for the week ended November 27 – EIA](https://www.tradingview.com/news/seekingalpha:1f166b15f094b:0-crude-inventory-rises-by-3-3m-barrels-for-the-week-ended-november-27-eia/)  
  <sub>24 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is....
- [ZEC el 3 de diciembre de 2026: señales de debilidad pese a entradas en ETF](https://www.google.com/goto?url=CAESrQEBxCJF16JAwPKQv1rWUOWmXUkx2r_jXARfKSyuO8Ty4oOArn6cjz0rKjK67rcSjBFwawWRh2nKTnLNdGqhn_xL-nGci2LTotn5lcZUjgHEFz-eggS4r11k64iZtVAOrGyNu2anc9MDjjGG9-0USAFsv4kbrAoOOJf4nuIOLS6ndeK5owTq2lJo_fKnnso-5mxwTVMETY7ri8h2jF94-xNZYC55gzEJJSlwlCYwdw&gsessionid=fVsGAjkjnZympx09pzeXZTdaUAFyjL83uthTkjyizQ1tMnt7ixQUUg)  
  <sub>9 hours ago</sub>  
  ZEC cotiza en USD $757,75, con una variación reportada de -0,62% en 24 horas y una caída de 37,39% frente a su precio de hace 30 días..
- [Amadeus: las perspectivas de crecimiento se frenan](https://www.google.com/goto?url=CAESowEBxCJF1wgxkXHTgjqUMgRz8O-iGRbOS5XI9VAi_9j3994TpsnTMmuzU4yMonAkoatv56zU5-TSXYhVEWX066j7b6SofVn8XvC0HU0DAPeX7406Wsazcct4VhJMRyb52fvsO36ej84A3iKoSz_qIFdwvnmlHQDC363rNlRgjYtr_ibwgV3_WwSzzdZ0P08ie4j9n9Xurw_ZaSK12QfeRlPhgVf5&gsessionid=fVsGAjkjnZympx09pzeXZTdaUAFyjL83uthTkjyizQ1tMnt7ixQUUg)  
  <sub>3 hours ago</sub>  
  Las inversiones en turismo para mejorar el uso de la tecnología en aerolíneas y hoteles siguen impulsando sus ingresos. Sin embargo, el encarecimiento del....
- [El bitcoin se hunde tras descubrir la IA nuevas grietas en la seguridad criptográfica](https://www.google.com/goto?url=CAESowEBxCJF19Y3j3XND8BvN_vlSQv-1joQkGbQz1fKNV_5AvPeoQJgdURtoOLQX9DrW_FqZ9SHur76CW5zspWD8A6Mwswm9sJWxGoQgDZSgEnsX4beImjdrMh7Jv9h1yO9BAQNH9fi5UMX3p3BR5Yy9WjxVTQgqbaIKxxh5ETiF1XPPElIFFqYgGDaG5gA-kpaK4jAR9lElesysuQl7hS_PPRrSKVM&gsessionid=fVsGAjkjnZympx09pzeXZTdaUAFyjL83uthTkjyizQ1tMnt7ixQUUg)  
  <sub>2 hours ago</sub>  
  El bitcoin se desploma un 13,8% y cae por debajo de los 51.000 dólares ante el temor a que los avances en inteligencia artificial y la computación cuántica....
- [Cómo hacer rendir el aguinaldo en diciembre de 2026: opciones de inversión en pesos y dólares](https://www.google.com/goto?url=CAESvQEBxCJF1w13fzQ7dX3klce5nnB7aBozgEkCWOcv448-RFuzPCpBAWetb6TVbINAB2Z_OV1AD7MgtgmEM_rt22xb_Ya2g6zUy_iHmlga6JJVpjo9OJUcJpiINfsfBrD5wfqIDP79VBKd9G4c7jjx2E0V9gW1j5iGD8QmmGR68gJn7S8UIN0AhAAr_Hx-6V8XE3GYBTx-1k_3mX972uqH8QY-lX-ItCcZit67BuK4f8DbstLO6wVf0hYfhgs0Zd4&gsessionid=fVsGAjkjnZympx09pzeXZTdaUAFyjL83uthTkjyizQ1tMnt7ixQUUg)  
  <sub>19 hours ago</sub>  
  Expertos recomiendan distribuir el aguinaldo de diciembre de 2026 en instrumentos como obligaciones negociables, bonos CER, fondos comunes y Cedears,....
- [BME impulsa la expansión de los ETF en España ante el crecimiento del mercado europeo](https://www.google.com/goto?url=CAESnQEBxCJF19-ghApQRd18SWXXY7Yfc4kL8X2vVDZyoQ5yvcyKNg6Qz_1wPcKC5Mjj4xeOHlnuxbg3mQN96bPIvj4CXNJTJSTqgcgCEmIZJU7NUmZweTG1i8xPLE6Qtrufv3Cbm3Q0f0-fVu006uhinDAZK5CBbEDXKloyOPFy1_s3D2GZysszS_5VYhAisNWpdT8UlWC_7_VKPNcsvySp&gsessionid=fVsGAjkjnZympx09pzeXZTdaUAFyjL83uthTkjyizQ1tMnt7ixQUUg)  
  <sub>21 hours ago</sub>  
  El mercado español de ETF busca ganar escala mientras crece el interés institucional y minorista por estos productos en Europa. La Bolsa de Madrid reúne a....

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.20% (+0.05 on the week) | 5-year 4.89% (+0.23 on the week) | 10-year 5.06% (+0.21 on the week) | 30-year 5.41% (+0.18 on the week)
Yield curve, 10-year minus 3-month: +0.85 points -- upward sloping (normal)
US dollar index: 105.03 (+1.36 on the week)
Volatility (VIX): 20.15 (-6.6 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.84% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 140.85 (bar of 2026-12-03), from 502 daily bars
Trend: vs 20d SMA 141.09 (-0.2%), 50d 149.45 (-5.8%), 200d 131.66 (+7.0%); 50d above 200d
Momentum: RSI(14) 46.0 | MACD -2.905 vs signal -3.637 (histogram 0.732)
Returns: 1d -3.2% | 5d +0.7% | 1m -11.0% | 3m -0.9%
52-week range: 66.17 - 169.53 (now 72.3% of the way up)
Volatility: ATR(14) 4.91 (3.5% of price) | annualised 20d 40.5%
Volume: 0.29x the 20-day average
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 0.7% of open interest (1,823,549 contracts)
Change on the week: -0.2% of open interest
Crowding: 22% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 33d
Shares outstanding: 119.10M | fund size: 16.78B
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

