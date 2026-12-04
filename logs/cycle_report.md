# Daily report

**04 Dec 2026, 17:24 Israel time (15:24 UTC)** · 80 names checked · 1 traded · 0 with a problem

**Answers with no explanation:** 10 of 56 (the model wrote only a label, like “NEUTRAL”, where its reason should be). Their main reasons are still shown.

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 2 | 14 | 0 |
| Whole-market funds | 14 | 0 | 14 | 0 |
| Sector and country funds | 41 | 1 | 40 | 0 |
| Commodities | 9 | 1 | 8 | 0 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +0.63R, following the price. Stop-loss raised 680.15 → 694.12. |
| Canada (EWC) · Sector or country | **Stop raised.** At +0.86R, following the price. Stop-loss raised 56.51 → 57.36. |
| Japan (EWJ) · Sector or country | **Stop raised.** At +0.41R, following the price. Stop-loss raised 87.88 → 87.99. |
| Defence and aerospace (ITA) · Sector or country | **Stop raised.** At +0.97R, following the price. Stop-loss raised 69.46 → 70.73. |
| Microsoft (MSFT) · Company | **Stop raised.** At +0.55R, following the price. Stop-loss raised 498.45 → 484.11. |
| Novo Nordisk (NVO) · Company | **Stop raised.** At +0.69R, following the price. Stop-loss raised 39.58 → 39.99. |
| Procter & Gamble (PG) · Company | **Stop raised.** At +2.59R, following the price. Stop-loss raised 168.01 → 171.94. |
| Toyota (TM) · Company | **Stop raised.** At +0.50R, following the price. Stop-loss raised 205.44 → 210.30. |
| Oil (USO) · Commodity | **Stop raised.** At +0.13R, following the price. Stop-loss raised 148.83 → 147.00. |
| US electricity and water (XLU) · Sector or country | **Stop raised.** At +0.92R, following the price. Stop-loss raised 43.35 → 43.59. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.80R, holding 74 shares. Stop-loss 66.91. |
| ASML (ASML) · Company | **Holding.** +0.17R, holding 2 shares. Stop-loss 1214.79. |
| Caterpillar (CAT) · Company | **Holding.** +0.39R, holding 1 shares. Stop-loss 542.28. |
| Spain (EWP) · Sector or country | **Holding.** +0.10R, holding 120 shares. Stop-loss 55.77. |
| Brazil (EWZ) · Sector or country | **Holding.** -0.76R, holding 207 shares. Stop-loss 31.02. |
| HDFC Bank (HDB) · Company | **Holding.** +4.84R, holding 51 shares. Stop-loss 27.44. |
| US government bonds, 7-10 years (IEF) · Index fund | **Holding.** -0.37R, holding 108 shares. Stop-loss 91.43. |
| Eli Lilly (LLY) · Company | **Holding.** +0.32R, holding 3 shares. Stop-loss 1338.90. |
| Nvidia (NVDA) · Company | **Holding.** -0.10R, holding 1 shares. Stop-loss 132.54. |
| Royal Bank of Canada (RY) · Company | **Holding.** -0.25R, holding 1 shares. Stop-loss 193.52. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** +0.39R, holding 1 shares. Stop-loss 37.59. |
| Natural gas (UNG) · Commodity | **Holding.** -0.41R, holding 401 shares. Stop-loss 10.42. |
| US media and communication (XLC) · Sector or country | **Holding.** +1.16R, holding 44 shares. Stop-loss 105.84. |
| Exxon Mobil (XOM) · Company | **Holding.** -0.10R, holding 30 shares. Stop-loss 156.60. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### Alphabet (Google) (GOOGL) · Company — BULLISH, confidence 0.60

**Result:** REJECTED · no room for equity GOOGL under its 5% cap or the sleeve budget limit: equity 98851.78, price 287.04, existing exposure 0.00, headroom 111.19

**In the model's own words:**

> Strong, ticker‑specific AI and cloud catalyst news (TPU anchor tenant, Google‑SpaceX deal, Gemini 4 Neon launch) outweighs mixed technicals (price below 50‑day/200‑day SMA, low volume) and a recent earnings record of three misses. Fundamentals remain solid (cheap trailing P/E 15.19, high margins, strong revenue growth) and analyst consensus is strongly bullish. No insider activity to shift view.

**Main reasons it gave:**
- TPU anchor tenant announced, could boost Cloud revenue (Seeking Alpha)
- Google‑SpaceX deal revives stock (FXLeaders)
- Gemini 4 Neon AI model launch (Simply Wall St)
- Trailing P/E 15.19 indicates cheap valuation (Fundamentals)
- Strong analyst consensus strong_buy (Analyst & Institutional View)

<details><summary><b>News</b> — score +0.80</summary>

- [Alphabet: TPUs Just Found Their Anchor Tenant (NASDAQ:GOOG)](https://seekingalpha.com/article/4974748-alphabet-stock-tpus-just-found-their-anchor-tenant?source=google_editors_picks)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Alphabet (GOOG) stock is a buy, as doubled prices on two Gemini models could lift Cloud revenue; Meta's unsigned TPU deals may ease Crux risk.
- [What Changed In Alphabet’s Story?](https://www.trefis.com/stock/googl/articles/631409/alphabet-no-longer-talks-about-reengineering-its-costs/2026-12-04)  
  <sub>Trefis, 2 hours ago</sub>  
  If you own Alphabet, you are paying about 7.6 times the company's sales over the past year, against 3.1 times for the S&P 500. A price like that assumes the...
- [Nvidia at $145 or Alphabet at $285: Which AI Stock Could Turn $1,000 Into More Money by 2036?](https://www.google.com/goto?url=CAESyQEBxCJF11cN-iem48PVRqoIMQX4sZMSwVjTx-bcFIzfyF1Z_FDHZm4ztcsfdr9LA2_MaedxmFm8TYgKQk-nYUUU59a9IzTiiCUUFPJiECHGW-wZWKu80OhdnjDNjoDmOGcE4KxsxTZJhmpv6FTlk-kh8UzqSWUioZ6sjhFuNlGZP8TAauOFFGZgOe06TFIPBWXiFCCtDSucgCPeBbbNtZJCHIJcAeEfFThQlu3GwQKGdBlw8mGC4E9zrKUhE_NXOBanSmGPKChj97U&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>The Motley Fool, 21 hours ago</sub>  
  I own both Nvidia (NVDA -0.76%) and Alphabet (GOOGL +0.03%)(GOOG -0.26%), but not in equal amounts. Alphabet is a much bigger position for me,...
- [1 Stat That Makes Apple Hard to Ignore This December](https://www.google.com/goto?url=CAESyQEBxCJF11WfmAWXj6Uzzblb9Tg2yw01QPmcpHFU1QBpeZB91QzC_UrYWzpY-oMPET1uOwjLJum77c5EkawpR2R96himdq3WyezKjPXn_B5q-VbVeCozKsl0C9_VGSAOGFof_lywifbGzsyGTi9o6icX89TfTCVlYmRyjHHMcS252wl0sA4aiQagi01MUXZltXKuiHVzH0VbpDIremveD1kdGCKfZWkqXd0W7enomjTa60bK0Ay4JJDOyrEEhz3J0znKTRWxAuOVjcQ&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Apple spent only $9 billion on capital expenditures in fiscal 2026, lifting free cash flow 38% to $136.1 billion. The stock is priced well above the market,...
- [MS and Jefferies Support Alphabet as Google-SpaceX Deal Revives GOOG Stock](https://www.google.com/goto?url=CAESsQEBxCJF1-qOziC6Q-ORmSubC2YroaqneHsmDiujkaSpbfmwFX2BJinV4p7q4h9g02hyKJiQXgKWKNQdsGtIcuDR6sgUtXi6oo_UKFl23mZNSzD6mIqbPfhedmZEYb_M4B-gqx4zUaCGF8ouJeF17EUblj8sb0UkCL1gTxjqQgwIjXkdY1-bXcMK3U1NXYWRcj_e6JrdUFWtg2o1YwcAp9IbUiUXR481P4A0CQAdFmUBJ38&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>FXLeaders, 9 hours ago</sub>  
  Alphabet (GOOGL) stock is attempting to recover above $300 after a sharp correction, supported by bullish analyst calls from Jefferies and Morgan Stanley,...
- [Meta’s Google Chip Deals Could Be Bad News for Nvidia Stock](https://www.google.com/goto?url=CAESogEBxCJF11vXmbrMJ2RRID8VvCmjld3KA2t8433i_CrCCfbYALOVXiLXVWwh2yt7JdKkj7UyjGyqVIYBXsGvSnb0KnQSVFyuojedTpqsjP3wK5RYbBeGMKJbVjPim-CcbaMPzo49zEn4Nvx5tBwyIpLvSFyVYTWNE0JVIgIMvv7WoiY3q2Yj6nl_XZpHuFNAJD8BR7GqhUQ4mawg3ms2Xk7zGPg&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>24/7 Wall St., 24 hours ago</sub>  
  Meta Platforms (NASDAQ:META | META Price Prediction) is close to two separate deals, each worth tens of billions of dollars, to lease computing capacity...
- [Alphabet (GOOGL) Unveils Gemini 4 Neon, Is The Stock Overvalued?](https://www.google.com/goto?url=CAESuQEBxCJF19lxVUdaMKneroq0DyBMt64j5AYV32ofy9GJbGUITNwP5_Y0WjC68ik4_C_YVP_GZBd2vqGR2gQteeLlQLeeu7TM7oXibGMw0lIw1DgibRbQ_Ybcoa4LdVYakVRuNjEGuRRBma368gKXI_eoWlMu2X0VQW8cDKCv0PEqzzVJeDrKBJuVcG77w1NyrHBBCFKaQCQrkdAuhiReQEiwAxyynnvYgA4gDLHmikFAx9T67HN-5FzMkA&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>Simply Wall St, 19 hours ago</sub>  
  Alphabet (GOOGL) just rolled out Gemini 4 Neon, a new AI model that topped an independent accounting benchmark with 91.1% task accuracy, further clarifying...
- [Stocks Ex-Dividend December 7](https://www.google.com/goto?url=CAEShQEBxCJF18w1UHrmzcICNk3yhC1UHOEOU26DYr_C7oOs3IUAOhZeT6IG0Hv-NqoqzC3ky-kwbrTFXAzb5lMGZu7atyqMT9P5pglBkvxfMV2lP3nGY0FlP3qvLqBBBIttuBmh7XroUnOnufVKgWJ9tfI3Sk4i4nAi5jHKgZz-EU8Pf_wChpXh&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>Moomoo, 18 hours ago</sub>  
  CompanySymbol Yield(%) Amount abrdn Incm Credit Strat ACP ... 1:4 Reverse Split Alphabet Cl A GOOGL 0.3 0.22 Alphabet Cl C GOOG 0.3 0.22 Analog Devices ADI...
- [Alphabet: Stock to Avoid or Once-in-a-Decade Buying Opportunity?](https://www.google.com/goto?url=CAES0AEBxCJF19y7WE7Ny9TkDMku1tXWggBVqQh8rxv17RFDRgsIqEX0TIqp4zQBuvh94aB9dYtqbVAQc9zzfLpRFA523fqZH4VwTR-hSCuIJidaEZbgso0KwPyE8Rrl1S3KVKHSoNQa6B_Mx3fZhdodM4L1DTK4tOTfj4PVjMdZajNtvMrdt4bn2HqT5tGwOUL7qjtLikahwrOzgu_wF2U51xAU8yKLRPm1qPAmJsVi1_-QNBOUxSk6L4A3qSVcJgn_Zuo-Xjvy2eI8-1JVs4yBThat&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>The Globe and Mail, 18 hours ago</sub>  
  Detailed price information for Alphabet Cl C (GOOG-Q) from The Globe and Mail including charting and trades.
- [Google stock price forecast: Recovery hinges on clearing $300](https://www.google.com/goto?url=CAESkwEBxCJF10a4Ot-e6Mxe8lnTOqQ_GbmL3_OFgIGrKVPBmF2-MiJL5D7D4T6A2i9F1gwu83qc0GCJVGpsCXXNSvxwZxCXPC7izEyAya2h87ErdYej-WVz8174gXQ6RgFPLOq5Z3Wo3aLeFfkTgc9qNkkJ7-5djJm1KXgSuPu97AjyLWuTfw13dAxopmeRJALlZBGW20o&gsessionid=LRxMk9c1ElE0LFZ-vI5tz0Zx8KgiguzDipWnNwRNeryh0nYyli3tTw)  
  <sub>Traders Union, 22 hours ago</sub>  
  GOOGL trades near $290.83. Above resistance, shares could reach $320–330. Downside risk extends to $270–260.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 292.90 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 285.66 (+2.5%), 50d 311.50 (-6.0%), 200d 335.88 (-12.8%); 50d below 200d
Momentum: RSI(14) 49.7 | MACD -4.740 vs signal -8.339 (histogram 3.599)
Returns: 1d +0.4% | 5d +6.5% | 1m +1.4% | 3m -13.5%
52-week range: 265.29 - 402.62 (now 20.1% of the way up)
Volatility: ATR(14) 10.76 (3.7% of price) | annualised 20d 45.9%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.60T
Valuation: trailing P/E 15.19 | forward P/E 19.01 | P/B 5.46 | PEG n/a
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -26.2%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.20 | short interest 1.3% of float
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
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 394.39 (+34.6% vs last close), range 300.00 - 500.00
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

### JPMorgan Chase (JPM) · Company — BULLISH, confidence 0.55

**Result:** REJECTED · no room for equity JPM under its 5% cap or the sleeve budget limit: equity 98851.94, price 319.12, existing exposure 0.00, headroom 111.67

**In the model's own words:**

> The company shows solid fundamentals and a positive earnings record, offset by weak technicals and a minor negative news event. Overall, the net scores lean bullish, supporting a BUY signal with moderate conviction.

**Main reasons it gave:**
- Strong fundamentals: trailing P/E 13.44, ROE 18%, profit margin 34.6%
- Technical weakness: price below 20‑day/50‑day/200‑day SMAs, RSI 41.7, volume 0.05× 20‑day average
- Earnings record: 3 beats, 1 miss (7% miss Sep 2026)
- News: cyber incident delayed payments, slight negative sentiment

<details><summary><b>News</b> — score -0.20</summary>

- [JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts](https://finance.yahoo.com/markets/stocks/articles/jpmorgan-chase-co-jpm-stock-214502662.html)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  In the latest trading session, JPMorgan Chase & Co. (JPM) closed at $320.91, marking a -1.29% move from the previous day.
- [Banking groups drop lawsuit challenging Fed's stress test (JPM:NYSE)](https://seekingalpha.com/news/4679494-banking-groups-drop-lawsuit-challenging-feds-stress-test?source=generic_rss)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  A group of banking associations have moved to dismiss a lawsuit challenging the Federal Reserve's stress testing framework.
- [Anthropic Stock (ANT) Pops 5% Before the Bell, Chasing New All-Time High](https://www.google.com/goto?url=CAES1QEBxCJF15EGNo8xKs4Licj5DAyWVIvpDNvAPBnVlEeo3GSKsjKeP22fbOGqG3CGkczkxakvCTaQ9A1CFLpY3a7_TfFL84BaZ8Z8-RLA0nie3Unh7Kju2RmCUMrqJp8MA02b0XWfu8GN9jvASYlnWukeV8MZ_sNZRy3yqmYxSpxrTjVaNpfrevIJc84SUola3hcE1Hnt-PQL9v-CDQpiF_TuOj3RPgMbQPkepJI2lWVCQo_PnWg0h_pHe584N6VVBlzejfltwxvC1gIlcoU6L7xpRSPpEP4&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>The Globe and Mail, 3 hours ago</sub>  
  Detailed price information for JP Morgan Chase & Company (JPM-N) from The Globe and Mail including charting and trades.
- [JPMorgan (JPM) Has Been Hard to Ignore as Hedge Funds Remained Keen on Dow Jones Stocks](https://www.google.com/goto?url=CAESmwEBxCJF15DlmVcxpENmq2t3jUphhTgEjKkDlnrI_Ab3Xl-2PzprLjL9LpfrdGKYAt1e8ztiVnqB_JyCtX5U9h2A0-yrZBOwv5rtDLBwN-A73UwaVubV6lGCl5OLrjtJ6NGOF2SNwcbM1xkYvgj6-QFvrH4SLVr9t6hdoWYIIskk88mPWQv9fOPUpU2YxBJZoAyQucifrpr8V9gVdQ&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  We just published the list of the 10 Best Dow Jones Stocks To Buy Right Now and JPMorgan Chase & Co. (NYSE:JPM) ranked 7th on this list. For much of 2026,...
- [JPMorgan Chase (NYSE:JPM) Stock Dips After Bank Taps Bregje de Best as Next Finance Chief](https://www.google.com/goto?url=CAESuAEBxCJF18P0ObpGi_S3QzRmhodh6t8m4cn0hVFf1qthw_FPEEZYmFTLpxLw1USF-yNDex1YG_uVQQ0B6aG-a81b83yokihFMY4AXxWzKFFEFuAUrPfD6BsHNNtyDep2fn2z8qJ5JrlD-fe8DQ4tiCByffKj43wUfMKOGoNwc9Ke2AB94YHKEfAHDC4yn-3xsZD4mdvqUTq3NQ7G18TJKxo_PuSHQBQ_d7cBiu1TljWS7jnOlsDPsCud&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>Kalkine, 19 hours ago</sub>  
  Key Highlights. JPM has shed 1.06% to $321.66 today. Jeremy Barnum hands the CFO role to Bregje de Best after first-quarter 2027 reporting.
- [REG - JPMorgan ETFs (Ire.) JPM (Ire) ICAV UST$ - Dividend Declaration](https://www.google.com/goto?url=CAESxAEBxCJF17eD41CMgnkcWdrLgzK9YZZ2PYMF2u_pWsDwEtYW993glytfFlHl3gCJ0iREjkAmC4Q09mN5pzn83UuV4GyTCWsKPia50mrLRz8kZwBXtvanOnnvEFuQWefQ5H82hi7IqaWm0IVFXLn99GiGK6Pa_j2BFBmkzrGiwl64Hj4yDNiCk7CPGfj0WYc3reQBSXknbd8j-vwJwsN9DmQKfoWckz1-jpVISCC1zThjW3BYXidHKkO_c0mG5GQ5Mb9AZIwb&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>TradingView, 24 hours ago</sub>  
  RNS Number : 8489F JPMorgan ETFs (Ireland) ICAV 03 December 2026 This information is provided by RNS, the news service of the London Stock Exchange.
- [Rep. William Keating Sells JPMorgan Chase & Stake, Selling Up To $50,000 Of JPM](https://www.google.com/goto?url=CAESuwEBxCJF18W4tTiQawD2AJskTxMDWmxHQp6ywvqcfwyz9D4UwV4ACG1prpHqS5cbOaNkfKNKwglTQz9_1Jtb2Clu70FspNbjZbnyF8ZbMXEat9QEEVZYWe6fazxju8eaHidMie98xEoTFwloRTx32YtBAsNIwWn9hZahe0Hy8wFTOra8VgE-PbewfK1qJPcbzRzruBsXQvXbV-krM9A2IZalY1na2jP1oWMzFmZUVic9WFoBKtfKA495W_3A&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>Benzinga, 24 hours ago</sub>  
  Rep. William Keating, D-Mass., sold $15001 – $50000 of JPMorgan Chase & Co. (NYSE:JPM) on Nov. 6. The disclosure was filed Tuesday, with a 25-day reporting...
- [JPMorgan Chase (JPM) Hit By Cyber Incident That Delayed Payments And Disrupted Banking](https://www.google.com/goto?url=CAESmAEBxCJF1zsvql0bx-Q6e6fi_twyPpedSHT0ZSf6_Ezxx3LvGcxseMCL3rHoLFocPEqfh29wrW0_anB26XcSAjuD20RtcNwdf67lW7YV5ZHSyRBXKCE6Z_mLr9agNyKkQ7FmloAwhU3xccQUObUzATRN6KBNnHOvHEydIzfPArumAIIDFk_BsSopVPIIW6ex_kj_jkf3_P95Vw&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  JPMorgan Chase (NYSE:JPM) reported a cybersecurity related technical incident that caused transaction delays and service disruptions for some customers.
- [JPM Dec 2026 360.000 put (JPM261204P00360000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXga2veaFqLCIu6vRWCG9P-6mh9cV97H7ZoXbr1PKb6dVR2L3ksxhvg-TF0S3ywkZb_ZAAdJ3gODNtjB3KOqbpLs2fs4Shnrw81at88Y5WheqLdT_cY5CN4_scLCZE8Mi3k8alaB6zYkev6RfizToTtYzbcQ&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Interactive chart for JPM Dec 2026 360.000 put (JPM261204P00360000) – analyse all of the data with a huge range of indicators.
- [JPM Dec 2026 305.000 put (JPM261211P00305000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXxIVJBYaNrPUrwz7dxR9QZ50vcFWDZ0grPDUUvuY8Xns_xtadA5LA-932wKXZFeDCygNt1a8eGKlFzfrnjfF1Fgz7yCuimECpd5p6n_3JPCj7uRg-_U_L6xZt4KDKF7GJQO-iLyuU5UCrULvHdwANsismrg&gsessionid=0ruQ4BfB82wLWq5MMIRqFu8c0qvI8aZ7G6LqD6vlejQIgIvQEGE6Iw)  
  <sub>Yahoo Finance UK, 14 hours ago</sub>  
  Interactive chart for JPM Dec 2026 305.000 put (JPM261211P00305000) – analyse all of the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.50</summary>

```text
Last close 320.45 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 328.02 (-2.3%), 50d 332.70 (-3.7%), 200d 325.61 (-1.6%); 50d above 200d
Momentum: RSI(14) 41.7 | MACD -4.505 vs signal -4.404 (histogram -0.101)
Returns: 1d -0.1% | 5d -0.8% | 1m -9.0% | 3m -10.6%
52-week range: 282.84 - 365.18 (now 45.7% of the way up)
Volatility: ATR(14) 7.07 (2.2% of price) | annualised 20d 23.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 850.99B
Valuation: trailing P/E 13.44 | forward P/E 12.48 | P/B 2.42 | PEG n/a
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

```text
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 24 analysts)
Ratings: 5 strong buy, 11 buy, 11 hold, 0 sell, 0 strong sell
Price target: mean 373.12 (+16.4% vs last close), range 312.00 - 425.00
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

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

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

_Not available today._

</details>

### MercadoLibre (MELI) · Company — NEUTRAL, confidence 0.30

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The inputs are mixed: bullish news about strong revenue growth and a high analyst price target are offset by weak technicals (price below 50‑day/200‑day SMA, low volume), a poor earnings record (1 beat, 3 misses), and mixed fundamentals (high growth but high leverage and negative free cash flow). With no clear, material catalyst, the safest view is neutral with low conviction.

**Main reasons it gave:**
- Revenue grew 45% YoY but stock down 35% from 52‑week high (news)
- Price below 50‑day and 200‑day SMA, volume at 5% of 20‑day average (technical)
- Earnings record: 1 beat, 3 misses in last four quarters (earnings)
- Analyst consensus buy with mean price target +45% vs last close (analyst)

<details><summary><b>News</b> — score +0.20</summary>

- [MELI Mar 2027 1750.000 put (MELI270319P01750000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/MELI270319P01750000/)  
  <sub>Yahoo Finance UK, 4 hours ago</sub>  
  Find the latest MELI Mar 2027 1750.000 put (MELI270319P01750000) stock quote, history, news and other vital information to help you with your stock trading...
- [My Top Growth Stock to Buy for 2027 Just Got 32% Cheaper](https://www.nasdaq.com/articles/my-top-growth-stock-buy-2027-just-got-32-cheaper)  
  <sub>Nasdaq, 22 hours ago</sub>  
  Revenue at MercadoLibre (NASDAQ:MELI) grew 45% in the third quarter, yet the stock is down almost 35% from its 52-week high. That gap seems to come from two...
- [MELI Dec 2026 1400.000 put (MELI261204P01400000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXiKumgS1SmqLeTkjjoplKimCuJiOTnescdzySEHyz4CGYTFsn9U2AcciyyOk8C97jyL2VcxKY4WUnmAHdT1GY2-Nz2GM47UcM9G0v2MN06urLnqUN-cB7DYdghFZk6tXlmJhydeSr6Vu5BN6zF4MO0mPYMA&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1400.000 put (MELI261204P01400000) – analyse all of the data with a huge range of indicators.
- [MELI Jan 2028 2170.000 put (MELI280121P02170000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXS3y2RRxeR4tQM12ludaASuNL5YUhQlnFBW2_wX6IIF2csc5qQ4XkL_t6RbArXqMdI0i-AJldlbeIK_WN5uG5ePwuX_JLEhP8NurAcKOFGs8-X03QD-3dsDNE7poR5-Bva0UWgVxNEV-AmqCjK67tAN90-A&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for MELI Jan 2028 2170.000 put (MELI280121P02170000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1200.000 call (MELI261231C01200000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdQHEIkXXZ_KTeQVKWyqeA60szQ3z75_r_4RjR_PPgVJBGyBy0o4Mu3o7x8Ryo-fmq_-fjkUljfxrhQj3aBPA2iQEnU6zBIsf-NoZghFqrwCr54QSIzv_VlU3pgmKEbwhpxtm_ljzZWmofMGkDg0TcZuORYkY0g&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  Interactive Chart for MELI Dec 2026 1200.000 call (MELI261231C01200000), analyze all the data with a huge range of indicators.
- [MELI Jan 2027 1530.000 call (MELI270115C01530000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXQUphjKIeBmjkKqR_UHoGEtdXCocHZfneO_epqFk-aeY5YvA703zZ1rrOo7AggCpcqoMeEdTSrBTgw8guOURi5-ThoQ2QnJ0hbAAPOrhMqXPuLGVC9Z2qEnFbjL8rmDf1Q2-iYtonYvpSk1dTVXzw_9F2mg&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Interactive chart for MELI Jan 2027 1530.000 call (MELI270115C01530000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1650.000 put (MELI261204P01650000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXBkuzr0cVg50T8e_9w4Wcbegm8rB_x8DXXYDFWsz3GwFU2f3S5dVwLkon0ZYIxJYzjLGcdv3gtODq-3fJMkkr4r1bp9MYD-kyga1zkbJDK4tQtsyypHn4Usz8RHrmpswqXGnGTCJct1mjH1K1MQ&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance UK, 18 hours ago</sub>  
  Find the latest MELI Dec 2026 1650.000 put (MELI261204P01650000) stock quote, history, news and other vital information to help you with your stock trading...
- [MELI Dec 2026 1505.000 put (MELI261204P01505000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX3KCmX-Dxxv0gy4X42vHX5qpuHW-N3FLJLEW73VsrMKeYlFZcJdeFKROdhijZcJt-NaHXYanN_y3VD-36nxpUsbhe0IPKo1yunMLuCdhg2mh5odATlJVdv0bjSoi4QzOVs8kwHuURul_brP05Pfzkmzf0Gw&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1505.000 put (MELI261204P01505000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1380.000 call (MELI261204C01380000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXCcWfeawo7PsmbD-g1BaLZ-bP8AtKmzEfJb8rN2ohRArNM9c5Xx1CJn66Grp_jlkskjRYPZ2GTQPkIvHPk4kj9LIb8-J8fsZvQwLNRTjFckNv8k50oS40XhNEKtD8SIOUAVB3Lnk54nsI4vTYsw&gsessionid=CybypmcrGrldiJznIlcE-lbFw7Qey5rz-fGqI-t0nS54DmA7SrxmzA)  
  <sub>Yahoo Finance UK, 18 hours ago</sub>  
  Find the latest MELI Dec 2026 1380.000 call (MELI261204C01380000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 1,479.59 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 1,475.64 (+0.3%), 50d 1,651.49 (-10.4%), 200d 1,743.64 (-15.1%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -41.416 vs signal -59.789 (histogram 18.373)
Returns: 1d -1.1% | 5d -3.5% | 1m -15.0% | 3m -25.2%
52-week range: 1,355.00 - 2,295.00 (now 13.3% of the way up)
Volatility: ATR(14) 54.97 (3.7% of price) | annualised 20d 38.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 75.01B
Valuation: trailing P/E 39.69 | forward P/E 27.94 | P/B 9.15 | PEG n/a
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,148.91 (+45.2% vs last close), range 1,600.00 - 2,700.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

```text
Last 180 days: bought 0 shares in 0 transaction(s) | sold n/a shares in 0
Net: +0 shares | insiders hold 3,535,594 shares
Distinct insiders: 1 buying, 0 selling
Open-market purchases — insiders spending their own money:
  - 2026-06-11 MELAMUD MARCELO (Officer): 124 shares, 200.00K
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

- [ASML Holding (NasdaqGS:ASML) Is Investing €1.3 Billion To Expand Into AI](https://finance.yahoo.com/technology/ai/articles/asml-holding-nasdaqgs-asml-investing-081208665.html)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  ASML Holding (NasdaqGS:ASML) is being highlighted as a key beneficiary of an AI driven memory market boom. The chip equipment group is expanding directly...
- [Bank of America Names Eli Lilly, ASML and Shell Among the World's Most Important Stocks](https://www.tradingview.com/news/gurufocus:741139466094b:0-bank-of-america-names-eli-lilly-asml-and-shell-among-the-world-s-most-important-stocks/)  
  <sub>TradingView, 2 hours ago</sub>  
  Bank of America's global stock screen places a drugmaker, a chip-equipment supplier and an energy producer at the top, reflecting different strengths in...
- [ASML Holding N.V. : Deutsche Bank reiterates its Buy rating](https://www.google.com/goto?url=CAESqAEBxCJF16tyq3yBRjDnPmbkgPNGvdN4IOp5OFeFA76jzwUAzMxujKDPakfh-LbVkzGIMBBA22K7YKtK-a19S9RbbX0uCS5WSNtrqx0KHpwZIHNGSWzbbY7AQ0NGnYNnlwisjfW4AxZ3C3fOiYKamjszUjjbPrPMx79qHixD3Inh5ZsbX_esmINlsKpEvUngjCKALzucugnVSR2bSA6J_jLBUhNBokcWa4c&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>marketscreener.com, 42 minutes ago</sub>  
  Already positive, the research from Deutsche Bank and its analyst Robert Sanders still consider the stock as a Buy opportunity. The target price is lowered...
- [ASML falls 4% as OpenAI revenue report hits Europe's chip stocks](https://www.google.com/goto?url=CAESjgEBxCJF13nU_5i6lgezh56M69fNkdRWutQiBFWyJWdRJtbo1pp7_-HL_wAa9CzHh3ZJ2D6vqmrSTcJgDHr-H6IdozkLRTjgPJgNWXccRTMcAa0ZwaaYfaZcNrh5O2xSX31dmHBI751g5ZoNZX445KhRMUQ7juOkOunmvpHWi9-3-yyF73fqqIoYCU6RB437&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>MLQ.ai, 6 hours ago</sub>  
  ASML fell 4.0% in early trading on Friday, Dec. 4, after a report that OpenAI's revenue is behind target. Other European chip stocks also dropped,...
- [ASML revises Dutch job cut plan down to 441 from 1,300](https://www.google.com/goto?url=CAESrgEBxCJF155lnlRVoHDZGbNnQFkE_erJB8sBYBFiUGosMBLOSdTHUgUzYcjZcEJQ0T-QmYRxZio2u2oT_kCRVvJwr1zRERIwcVTnS0_ZGYiXeLR7yMVb96gZ95WLVu_2lvKLq2n9a0f53N5oILFwYkR2Qdh0kHH-CR8ObPwiPYD7MzpxQeS75-Ps8VjB4kKT9PLQcVyybKxkEi50bfr9vaqpHFe7Gmeptew8qsK2Ocs&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>Investing.com, 13 hours ago</sub>  
  Investing.com -- ASML (AS:ASML), the world's largest supplier of semiconductor lithography equipment, has revised its earlier job reduction plan for its...
- [ASML Apr 2027 1690.000 call (ASML270416C01690000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXX0o0b6umqSeUuXQSj_OLflJygDu2SqLPKUkcIoH6hcy4VMgMApsZ9oAyBeIPcvTa3jSWEcSYYj8i5DEXQaiN6kMw1W8q9RPiludNDW9wK9ECCUPc6Nn7CDOxKqrIUABURummOYEziANOmC0vNKA&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Find the latest ASML Apr 2027 1690.000 call (ASML270416C01690000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML rises as China curbs risk appears less severe and AI demand stays firm](https://www.google.com/goto?url=CAESpwEBxCJF1z0VvO117PRDniPImyMGqh0mJVoxsrQ8_DqkDSMcAa4vH0B6mwFswwod3yK9XuySSZUvquRA38tkRE3icESjtS9z64o3wEut9M4xRysRRiVdVZie53QFspxghhk254hs0ZxrQpOwgwX0MbmiNrFJk135viM_KDANBvvRoIGExtIdE0PCNsTicsArx4d7Lg8aJol7YPK-XemNSI_pw5etl0t-ww&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>Quiver Quantitative, 22 hours ago</sub>  
  ASML Holding N.V. (ASML) is up 4.2% today. Here is some analysis on what might have caused this pric.
- [Deutsche Bank Research Cuts ASML PT, Keeps Buy Rating](https://www.google.com/goto?url=CAESpAEBxCJF19zrju0s08j090Y8vVdVd-J3RboHfKwHMFPYqP6fNkfeqEr0l1Vnm8TXy6Ggj-nf0gEEcKi7VuZtaSJOYt3JLBqiXPd9Xr8hfZnjC279qXuX_Tf47UUOGakgxoa4DASoLXBbXodxBkVjUJl6Y-zuEhLyZZUQiAFz2arJjFsHDZAgtraP-mzlRoAUkEaEtxT30j2pLhv1mXkucB7rSi5LlQ&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>www.marketscreener.com, 1 hour ago</sub>  
  Deutsche Bank Research on Friday reduced its price target for semiconductor equipment maker ASML to 1750 euros from 2150 euros, with an unchanged buy rating...
- [AI stocks sink on OpenAI report: Kospi falls 5%, ASML 4%](https://www.google.com/goto?url=CAESkQEBxCJF15bprRiJ6eUmsYJCsQaJJPkBtQebueCKx3YAYxkASvjt-fqokrQHrjDi_Jo93Dj7cN-laHS8Z-RKAjIqSE1VYIdzba1epBs6UEzWjcyzkwtUD4JzsHjBWrqlobF6w7Jz-fjhAG7KM1YNxHvUbsVSmZdCbssNxf5jrDclgA8JGS2oy_r7gLNazuhhhZRE&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>MLQ.ai, 6 hours ago</sub>  
  South Korea's Kospi closed down 5% and Japan's Nikkei 225 fell 2.7% on Friday, Dec. 4, after a report that OpenAI's revenue has stalled.
- [ASML Reduces Job Cuts to 441 From 1,300](https://www.google.com/goto?url=CAESlwEBxCJF17Z7Q75NPF4I_e3HwQGPtpf6BmSI6DXDtfnLm_yrSJP9eSrk70KXIDI29FuIzKsAC1DZDWbED2MO9_Op7MIfsMSyEEMr371NXAsjfgG7XvagukGpB4zfzLZ3dabE1DB05-h_rWNTX02Vviqg9d-Jphq6jVpUClPgo6O_QrWK3pFRzQ2vjJ3F0dG3Dz80kCjZKRp3&gsessionid=E-lY_gFF-R2I6yqcruzIl2oeHQEGkip2G0v7JuLU8QymFv_9DmS2sQ)  
  <sub>marketscreener.com, 6 hours ago</sub>  
  ASML is cutting only 441 jobs instead of the 1300 previously announced, Reuters reported Thursday, citing the company. Out of the 441 jobs to be cut,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,332.75 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 1,389.50 (-4.1%), 50d 1,564.85 (-14.8%), 200d 1,597.29 (-16.6%); 50d below 200d
Momentum: RSI(14) 41.4 | MACD -65.840 vs signal -72.743 (histogram 6.903)
Returns: 1d -2.6% | 5d +0.5% | 1m -10.9% | 3m -22.3%
52-week range: 1,015.43 - 1,989.44 (now 32.6% of the way up)
Volatility: ATR(14) 64.78 (4.9% of price) | annualised 20d 63.1%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 513.70B
Valuation: trailing P/E 32.80 | forward P/E 21.02 | P/B 1,144.43 | PEG n/a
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
Price target: mean 2,072.53 (+55.5% vs last close), range 838.09 - 2,848.47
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

- [Demon Bikini Team Going Super Cat Racing For 2027 Season](https://speedonthewater.com/demon-bikini-team-going-super-cat-racing-for-2027-season/)  
  <sub>Speed on the Water, 3 hours ago</sub>  
  A Super Stock duo since 2024, Demon Bikini team owner/throttleman Chad Havens and driver Leanna Shadlow are moving into the Super Cat ranks for the 2027...
- [Can AI Demand Strengthen Caterpillar's Power & Energy Growth?](https://finance.yahoo.com/energy/articles/ai-demand-strengthen-caterpillars-power-131800562.html)  
  <sub>Yahoo Finance, 1 hour ago</sub>  
  CAT's Power & Energy sales are rising as AI data centers spur demand for dependable onsite power and capacity expansion.
- [CAT 261204 575.00P (CAT261204P575000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESlQIBxCJF16K7RnU9h9MOY26NrKB5TXYfzGBi78WAvV5PgjuCZLK288MbvGugcp4_2yj_Hpt1dDzN7_enWQ9SBlQWIskl6nG6-PXTR4OQbhl4Aa4j9zk5dCcH1gESNnqkxlXOUT60ekGuDXmNAzpKNvxKTacZLI7K-PjqpksqcGcvtuRw-eqxINzKUFi62P8DWl_hMzGNIZVW7Ye_lAvzOtxc75_OnMP0Lm2doQ0m89o08MlYpBkkQRMznFDy4KV6aeabr_nC_xIaTrwuY72p6KRYSU1m2eaue6mMfaIa_JDEzjyvRQujcvem9FGtmdYMIJkwNWkYl9mENdtYjyglw76eri9RLvK0LDAdgSjEckqAcG3MIoSL&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>Moomoo, 19 hours ago</sub>  
  Track real-time CAT 261204 575.00P (CAT261204P575000) stock options chain data and pricing information and news on moomoo App for your options trading and...
- [17 awesome gifts for people who love cats](https://www.google.com/goto?url=CAESjAEBxCJF149u2cBw7Bv3ZkU177XSESTgSGY23CnnjcLaZ8x5s0DnJ1ZVhrFdWQaMmIxgdg3daN5LTojNoyQZkolKy6W5pylL7pdExUegYqGdRHW9gdPWPw-eWvWphvCOkF-tvIxeEsHaRndArg_FiBfYA3_yQE0fzVvEHxsf-k_NXsQy6a3J9xGE5F1QQA&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>The Mercury News, 1 hour ago</sub>  
  Whether they're serious or quirky, you can find a unique gift for every cat lover in your life. Check out these 17 awesome gifts for people who love cats.
- [Steyr Motors CEO Sees Defence Growth Amid Red Cat Takeover Move](https://www.google.com/goto?url=CAESnAEBxCJF17xI3QVZunXWHAZEprTMMysUMd4JNY5S6zgIog6ecjrf4R0k15_anoyZ8o37iWvqaDkPpGQYDRmiz1bEwQFrTG9EMex8tmEm6HIwVmdCuVOO44DvEb-LSe0q1KAad5PVc3n9nTQRNEohKI4DSAmjV-3xyIz90SnHGJqs04NrRzx-hTgVS2wNOM6bOVRtKD8P13v2WmXs78I&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>Global Banking & Finance Review, 2 hours ago</sub>  
  Steyr Motors expects defence to reach 80% of revenue after Red Cat's €200m takeover, with increased engine production and strategic market access.
- [Fat Cat Friday: Everything but the kitchen sink!](https://www.google.com/goto?url=CAESogEBxCJF10Axsb7EkxEtEep8TLTmGav796aQMwEiw4OrXip0ymX883TwfzgMtjStfSbvv_vPXdyBFWQraDkooOE6DbxUqrMbSatOkjSYHalF9wTUVq_JHHX8kPjz5ElhLXBeIIGXfdUZe-BLcnAG7k-w_E9yUJ8wcLjiVdgs6ZUV6iVICfaa3Veyad1e5fVkZWmy-zMoacUz5omIiiwet8cuw4o&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>247Sports, 8 hours ago</sub>  
  It's time again for Scarlet Nation's feature built in the mold of the famed Rutgers sandwich.
- [Ondas Gains 5% as It Unveils Palantir-Backed AI Battle Planning Platform; Red Cat Climbs 7%, Unusual Machines Rises 6%](https://www.google.com/goto?url=CAES2QEBxCJF1_EedkSjwC4u3Q3V5VcC7VZWgvxYWiE49374otyOyy19YzvgJK13wMdNtKfVRfxrvJNfIWTjKFAzLeBq3Spcal6-25UPlpBDBN3MWFFogUqqrpFTe8FxYscoWN88lsaSZqNAhiI3dJguGvy3a8VAiAU73O-U2aqvMykym5NqBcrvFpmrgxLXYZC6zrKrQhdOYmblyM8VJrvPCq8wkKBGfCU9IRaZO9cRB-69x-4w8pleDvzSXu8TXKr85fO8mjg4qWXrR401pKnqIR_s_7GG8Bg_SxkN&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  Ondas jumped 5% on a Palantir-integrated AI battle planning launch, while smaller rival Red Cat climbed 7%, though both remain deeply down this year.
- [Advanced Energy, Ichor Holdings, FuelCell Energy, Plug Power, and Red Cat Holdings stocks trade up, what you need to know](https://www.google.com/goto?url=CAES7gEBxCJF15GD1hsa2JyFTaWnAyEnz43217rT09iiWBbN9jV598ojrgockclfZVpvq8mskVQAXec16Qh3tJZ7r6VCaWksBKXzz2xGNhRgqn-IkQA4PBt7pg4lm8fvDn5vuWWun8-WlMvyhh8VYEveTihKePd_ohjkFNZwAaDi_Mh3iNH5yTyidbFkeKo3AwW5OtnKDTq1fGNcZ-yJq0QwBW5CzxSBdqBUTa3QsrTeKYnXQdoDFvA8giQEhBAX_8wNqshSURiw4lLJpyigZ65Lxewp4dMuS4sdP4dhXD6u61ufIACBqWrHz5wgL2k0OZ-3&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>StockStory, 18 hours ago</sub>  
  What happened? A number of stocks jumped in the morning session after new orders for U.S. manufactured goods rose 1.0% in October 2026, marking a fourth...
- [Texas company says long-acting rapamycin injection could treat chronic inflammatory disease in cats](https://www.google.com/goto?url=CAESugEBxCJF10c4Ly4PbdvuQyl8RB_CvoOLC4d6ZAbhAqxAY4wKZzwQC_xjpK73h_Rgg2k_AlkiG-xdG0t90CRBDP2FcfVoQWL0sM8t9IsCnhd10QF1eJkkAmNMpW_s9y5sGRfU7YvZ1aBH5ziveVtmznf5R716c-V4muPOEB0_sHDfM9OpStpGHuDE6pqLc-BYAEQ90S1wdhynsLCXbk1O1VHg3P2HCu6nbBIXkLHPCQV4ugT-7wuudenuu08&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>DVM360, 16 hours ago</sub>  
  A Texas animal health company says it has developed a rapamycin injection for cats that releases the drug over 2 weeks, aimed at chronic immune-mediated and...
- [Contractor dies after falling during roof repair at Cleveland-Cliffs in Middletown](https://www.google.com/goto?url=CAESuQEBxCJF19WoinfaY8MGERVp5UbhjtgO6H6nyBDDiS9uRkQp5lXhqWLOrUAZlsb14PAvfCsxYZDxylHD1emuixQHSO9w8-9EvsXg8tt-yJ1e46DUG-IfYHamSVPMYFkky2n4tVMpYKCvEQoFH6lne58O6J89HsPc3UCpz7VDaOrq20u-wBKsNngenssWwOTQX-5UJALqCkjH6A9dJKxyby-6dph8uSDoeBvWMG949xAyk6WD_fCbafqpMA&gsessionid=Vgagf59rmKV64AWx-eRm7CW1VTbhGzBQf3621GOtSp2_WuhKTkxSSQ)  
  <sub>WHIO TV, 20 hours ago</sub>  
  A man died after being injured while working at a Cleveland-Cliffs facility in Middletown on Thursday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 588.92 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 571.18 (+3.1%), 50d 672.75 (-12.5%), 200d 795.72 (-26.0%); 50d below 200d
Momentum: RSI(14) 46.7 | MACD -22.429 vs signal -34.294 (histogram 11.865)
Returns: 1d -1.2% | 5d +4.8% | 1m -0.4% | 3m -27.6%
52-week range: 510.45 - 1,064.90 (now 14.2% of the way up)
Volatility: ATR(14) 25.71 (4.4% of price) | annualised 20d 53.5%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 269.49B
Valuation: trailing P/E 23.11 | forward P/E 18.31 | P/B 12.54 | PEG n/a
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

- [Elbit Systems Ltd. (ESLT) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 10.95% · -1.07% · -13.50% · 26.86% · 57.74% · 394.46% · 18,263.00%. Key Events. Baseline. Advanced Chart. Loading chart...
- [Elbit Systems Ltd. (ESLT) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/ESLT/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 7.17% · -2.92% · -11.48% · 26.86% · 52.92% · 399.03% · 18,263.00%. Key events. Baseline. Advanced chart. Loading chart...
- [Twenty-Six Defense Maritime names Trey Kanaman president and CEO](https://www.google.com/goto?url=CAESogEBxCJF13huHv7tKFuiWYd8gLgSf2cUm9IzOjGwJTzA9aSQJ2v2X_6GcqF7Nvtpv-OpgT6rqUm9wbFrj86DzPrzhPzihkd3cxJVLgZj3MPL1rrP8MFDF6fV_P0-AMaJYLyWlioNY8Q2ttYLdspeta4xGwfbpB3oBmnvllxvLG8yBZXe1WHrby4kmUwpFmqr3jF5A77VKfeTzO-yQbB7fCdVroU&gsessionid=POdVpOP7YM_7lt-PwwvZDQNqZ1_fwtd0vjKcVoE7HI0eUz-f8FX6kg)  
  <sub>Quantisnow, 22 hours ago</sub>  
  DE LEON SPRINGS, Fla., Dec. 3, 2026 /PRNewswire/ -- The Proxy Board of Directors for Twenty-Six Defense Maritime has confirmed the appointment of Trey...
- [ESLT270319C00710000 Interactive Stock Chart | ESLT Mar 2027 710.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXX3DWW6Fc_MtjUWyJ4deplbhAQwmrByXiCS0WIMjLY2cAXJDSCtrdQACFhkEhFlPjmlW9lixyFbxBQszQRm6k1XDIuUtttJnyPPg95MRaU6DpMQFAtAK349rWT94yu37b66rdyzVacRJ27&gsessionid=POdVpOP7YM_7lt-PwwvZDQNqZ1_fwtd0vjKcVoE7HI0eUz-f8FX6kg)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 740.05 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 700.93 (+5.6%), 50d 713.18 (+3.8%), 200d 785.71 (-5.8%); 50d below 200d
Momentum: RSI(14) 57.0 | MACD -1.110 vs signal -8.183 (histogram 7.073)
Returns: 1d +0.8% | 5d +8.0% | 1m +5.2% | 3m +5.2%
52-week range: 480.11 - 1,014.33 (now 48.7% of the way up)
Volatility: ATR(14) 22.97 (3.1% of price) | annualised 20d 47.9%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 34.70B
Valuation: trailing P/E 51.32 | forward P/E 36.33 | P/B 7.59 | PEG n/a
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
Price target: mean 837.33 (+13.1% vs last close), range 739.00 - 935.00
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
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  HDFC Bank Limited (HDB) · -1.96% · 21.34% · 18.77% · -23.24% · -22.02% · -15.59% · 3,757.93%. Key Events. Baseline. Advanced Chart. Loading...
- [HDFC Bank Limited (HDB) stock price, news, quote and history](https://au.finance.yahoo.com/quote/HDB/)  
  <sub>Yahoo Finance Australia, 12 hours ago</sub>  
  HDFC Bank Limited (HDB) · -1.96% · 21.34% · 18.77% · -23.24% · -22.02% · -15.59% · 3,757.93%. Key events. Baseline. Advanced chart. Loading...
- [Stocks recover, foreign investors return to accumulate shares.](https://www.google.com/goto?url=CAESjAEBxCJF12SQNkd-E_a8gtobVzklavlUQkW5ImGhrK46l26ewTwuCyCRzdVJ9Sm8HAq9uSePC43Mh5Rjn0XoQ_EItdtAz30JMxVMTu4CE1U48hhgFVoqJbGHYp7h8CDHCKk2N1SSWsLK4RUGxLPxShHVqCt-Itgv74Wa3Np3GfKIJBTCZaYn9SUkKfkGXw&gsessionid=X460BIer1gkGYw4SkXh5l06yVgu_Ubuw6vAHhkT2NpUoOTQ4Yp2cMw)  
  <sub>Vietnam.vn, 3 hours ago</sub>  
  Increased buying pressure in the afternoon session helped the VN-Index reverse its downward trend and gain nearly 10 points, while foreign investors...
- [Stocks cannot recover due to lack of support](https://www.google.com/goto?url=CAESlwEBxCJF108BLrT0jYWgAADmxJ8W3VpnLdvqlvruHuvkKWfZuL8ZyVRLvSe0e53uw1PeXMEg7b8uWfeCYsY7EoDv0g4jR2JigH8xuMP8vL7cn9YnoJBUXqw3-K0S0M_8eiARNyzAK5Umt1n5R5So1k6kexks5wJ5UW-I3LzczeEyx0SxyyR_SalIzyLpVp4HYypyoX_C2OSM&gsessionid=X460BIer1gkGYw4SkXh5l06yVgu_Ubuw6vAHhkT2NpUoOTQ4Yp2cMw)  
  <sub>Laodong.vn, 8 hours ago</sub>  
  The stock market continues to trade in a quiet state as cash flow has not found a leading industry group.
- [HDB Financial Services Q2FY27 Results: Net profit up 34% YoY, disbursements rise 18%](https://www.google.com/goto?url=CAEStQEBxCJF1wUOaZPW6YiSTwGtb8i7yKiUYWHovxY-2h9X5l-hU0oPoF_dCSYADPD1byGfFcFB4WtLlvi9fXHy6T5JXVbEvqZiehgcsagSKWpdUf7A8iIDwVYD1fc5aYWW-kaISKu3CpUEVjtyqCySPLhj1fN0QfN9KJALkccPwXAO1nLO9_FYZHQ-VN2kIoCOoAVU3j88-gvwmLvCk7F8eAjfvfgMHb3OjLYOFBEVU9RnzTt1zaGq&gsessionid=X460BIer1gkGYw4SkXh5l06yVgu_Ubuw6vAHhkT2NpUoOTQ4Yp2cMw)  
  <sub>scanx.trade, 22 hours ago</sub>  
  Net profit rose 34% YoY to ₹780 crore, missing analyst estimates of ₹8.13 billion. Revenue from operations increased to ₹5000 crore from ₹4545 crore YoY...
- [Banks, NBFCs begin to deploy AI bots for debt collection](https://www.google.com/goto?url=CAESvQEBxCJF13mXlizG70e27SY4cGyJPt3Ua8thqKEBhl6SELQUV7OPJBWit-yY1Nu5qxllVMRzsaovXtTc0PEroZYNo36xApZduzJ6eJl4f7_m3u4b5aoDjM-qAReAZEWDXediAXka-6xOm4ajzuofd6XjTmL6bKlloKUPKGL-8y4_9sZt5BWDNOYhV4xtUAH-4_mQyqwFJtpjekB1tDnzqjKqSZ18NHIStyE3xlBhkU3KP0Ako7_3uQn_s3nmVLg&gsessionid=X460BIer1gkGYw4SkXh5l06yVgu_Ubuw6vAHhkT2NpUoOTQ4Yp2cMw)  
  <sub>The Economic Times, 14 hours ago</sub>  
  In a significant trend within the financial services sector, banks and non-banking financial institutions are embracing AI technology to streamline debt...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.44 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 27.02 (+5.3%), 50d 24.38 (+16.6%), 200d 25.03 (+13.6%); 50d below 200d
Momentum: RSI(14) 70.5 | MACD 1.236 vs signal 1.207 (histogram 0.029)
Returns: 1d +1.7% | 5d -0.3% | 1m +16.9% | 3m +22.7%
52-week range: 21.36 - 36.54 (now 46.6% of the way up)
Volatility: ATR(14) 0.65 (2.3% of price) | annualised 20d 25.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 146.32B
Valuation: trailing P/E 18.35 | forward P/E 20.54 | P/B 11.32 | PEG n/a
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
Price target: mean 31.05 (+9.2% vs last close), range 26.20 - 33.00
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

- [Eli Lilly Stock Trades Above 50- and 200-Day SMAs: Buy, Sell or Hold?](https://www.tradingview.com/news/zacks:73943d34d094b:0-eli-lilly-stock-trades-above-50-and-200-day-smas-buy-sell-or-hold/)  
  <sub>TradingView, 4 hours ago</sub>  
  Eli Lilly and Company's LLY stock has been trading above its 50-day SMA since mid-October and its 200-day SMA since mid-April, reflecting sustained investor...
- [Eli Lilly (NYSE:LLY) Stock: Shares Slide After Lifting 2026 Revenue Forecast to $91 Billion to $92 Billion](https://kalkine.com.au/news/healthcare/eli-lilly-nyselly-stock-shares-slide-after-lifting-2026-revenue-forecast-to-91-billion-to-92-billion)  
  <sub>Kalkine, 19 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [The Zacks Analyst Blog Highlights Eli Lilly, Mastercard, Marvell and Spruce Power](https://www.google.com/goto?url=CAESpwEBxCJF1-Px-OAJbp4q-SVNvhdgPHdSu7QGXBy1zGpMJ5FczkUO7NEdD0uiTPLYkt0q_K9in0gjLMXhqJBFaHYBo6nVBqybnWV-WkVlJT7n3cFVYwvqJPR8D7YPSzWzlTReYvBkQ46fr98iKapOdSd-Zi2wVlkwuG2XwVOlbOMj6eTxK_iTg_KbqyZ2fQNHs4xvXa9joBFAXZcWpEcxr_omBeCGmx-22g&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>Nasdaq, 8 hours ago</sub>  
  LLY, MA, MRVL and SPRU feature in new analyst reports, highlighting growth drivers, strategic opportunities and key business risks.
- [LLY261211C01340000 Interactive Stock Chart | LLY Dec 2026 1340.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXXtkxf-4QS5V1Qmr9lfGzigOy8Bqg8VBefzoB29lc8wbu_pAphsP0G-7dJgrd2zy8qC7Ocuv0r3DYvEF9L6DrYyt_Zm5XMzc0RLeLA6b1dk4Xcr7wGhozMTL5A69_hjhXOoOLwL_nbkmRT&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [My Top 5 “Safe” Stocks to Buy Before 2027](https://www.google.com/goto?url=CAESuQEBxCJF1_0lJX-yD_8_XDEm47JAGYO99py-GZLehtIdRORwszxHuWUBldgHpvF4Yxs_WX9sUVt1_S2W8L3WPeD9sFt-a1onZNzASkt7elyglT_a692E_ISG5yRqdQk0xRp93Lw3XYBjzZfHBUFiBWDAQmsD5EeEnM3TZUmBq09GPr5lbkmgd76INL0SZNKxjkKqSv0hqur3ZIm6-hUuIopZjCnVUkZhMo5OrSfRQg1U4SSBitbvliSKbA&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Eli Lilly and Company (LLY-N) from The Globe and Mail including charting and trades.
- [Eli Lilly (NYSE:LLY) Stock Eases as Revenue Jumps 39% and Full-Year Guidance Reaches $91 Billion to $92 Billion](https://www.google.com/goto?url=CAESyQEBxCJF15LBrArdfcu2w0egLnglUohOag3Q88FQD7yw4D3WGXxfen0tzxACsAAsfNT0zgEywJRurZYdTU_4NOeDvQYavfNl9DvuNlVBEqCi932Uhk-EMFimslt0Fw9z-2F9WyJhEUtLxR0FEsINuPVsa3KbIJuxg-sYNKMlN8wjGpRuYkTdyX2GrRe91P6yuYevXHVcG1EnstHjKCG3O66fUnGNCSQ3II9mX_d4JdG0Vy5nsL1KICXhS6LMiHhBZOKV5yCe-TENHY4&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>kalkine.ca, 19 hours ago</sub>  
  Eli Lilly (NYSE:LLY) Stock Eases as Revenue Jumps 39% and Full-Year Guidance Reaches $91 Billion to $92 Billion.
- [VTI is down 0.2% today, on LLY stock price movement](https://www.google.com/goto?url=CAESlAEBxCJF17t63ir8sJAB4DjYknH7Z2MCPNdMkXVF1sii04RGAF16zZsQLMZ8VQxNjgxOkXBx6nAjY09N0nPqNua4FW5PpWCRUjdAkdvUkCCtb0lqqH7Q4lz9bz-XVaC5f8pqUq9v0T0cL7Q8aO5UioyKic4kCVAPgI2VIchVaHP8DFrzhX1yO-pc77er6omtMdqT8jtC&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>Quiver Quantitative, 22 hours ago</sub>  
  $VTI stock has fallen 0.2% today, according to our price data from Polygon. It has been dragged by LLY stock falling 2.5%.
- [$100 Invested In Eli Lilly 20 Years Ago Would Be Worth This Much Today](https://www.google.com/goto?url=CAESpgEBxCJF16VuWt1RM2JhVOigzzD8_JE2LCWo-x3zh5tWaTEBKqcCTTS5ytPSGj-oj5fPA2B3hgPnTSQT0qR5Ay8mrj2rFboGOQb3RU5Pb7k1jnq28TXKanQUEL9TDOUhZ-ch_enENYbZsaBsPOVbkvPY_pmFtHSi5Rh4EWkOw-fSdQNwcSHDy1DAgpIQvXHOJVyDn3B7dojWzi8QtccTbwQrvaM3L4wk&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>Benzinga, 22 hours ago</sub>  
  Eli Lilly (NYSE:LLY) has outperformed the market over the past 20 years by 9.0% on an annualized basis producing an average annual return of 17.6%.
- [What Eli Lilly Bulls Got Right](https://www.google.com/goto?url=CAESrAEBxCJF1wwbNOPdq5bWFRXM-YQ9StrMfJRWNfb7VERSGUwpSdFyVzmpk_04A9iW49wRycHNN_r-PFZkcYY6fBryZzGgg2ceEDP9XIm64-5wfAMEv3mytZD3sDN8bJr6AkWz9P-Sz0CJEPD8f1nhin1pXYLiSm3FBVOigfr7YWK47nh8n51oSzUeJondvzEZqQsll31E7Ht7CRZ-AgkIVcEBySrbToefLCMldvCb&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>Simply Wall St, 14 hours ago</sub>  
  If you had been weighing Eli Lilly in late 2025, the story looked powerful but crowded with execution and pricing risks. Holding Eli Lilly over the past...
- [LLY271217C01980000 Interactive Stock Chart | LLY Dec 2027 1980.000 call Stock](https://www.google.com/goto?url=CAESbwHEIkXXaeVg4d_PJ2-92dwdJBO07N1_UKVA6H7UXsgi0qw9_qH46UrRIykUzEKnKEm25D2nqpIyrGB40cE35YvN3Hog5QGN6-U3zgfKSegaFNgodNjMDIO30DrZhcdZcybI1-_HPBdEIT_Fr9i2qg&gsessionid=oNqqL2-x7fApQ5JG_U5htf887pLHfqyc2DR8C0-bFxqVPEJwW8XqJQ)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,413.95 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 1,398.90 (+1.1%), 50d 1,310.08 (+7.9%), 200d 1,134.11 (+24.7%); 50d above 200d
Momentum: RSI(14) 58.1 | MACD 20.540 vs signal 25.878 (histogram -5.338)
Returns: 1d +1.7% | 5d +1.5% | 1m -0.3% | 3m +23.0%
52-week range: 851.21 - 1,443.50 (now 95.0% of the way up)
Volatility: ATR(14) 41.21 (2.9% of price) | annualised 20d 28.2%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.26T
Valuation: trailing P/E 45.89 | forward P/E 27.68 | P/B 31.29 | PEG n/a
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
Price target: mean 1,482.65 (+4.9% vs last close), range 940.00 - 1,720.00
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

- [Microsoft (MSFT) Stock Sinks As Market Gains: What You Should Know](https://finance.yahoo.com/markets/stocks/articles/microsoft-msft-stock-sinks-market-214503735.html)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  In the most recent trading session, Microsoft (MSFT) closed at $467.11, indicating a -1.98% shift from the previous trading day.
- [Microsoft, Oracle, Nvidia, Anthropic, and More Stocks That Explain Today’s Market](https://www.barrons.com/articles/stock-movers-33adc248)  
  <sub>Barron's, 2 hours ago</sub>  
  Microsoft, Oracle, and CoreWeave stocks drop after The Wall Street Journal reports OpenAI may miss its fourth-quarter revenue targets.
- [Own Microsoft? Falls This Deep Usually End Within Months](https://www.google.com/goto?url=CAESrwEBxCJF18V6KU1Y8Lm21HB39k1ZjOe4vMxw7waoXWNPQrt4-yOG2KEJqj77UKaQUiDZfkfESBaKr5-Qimu7ePt9eI3Gc2nAtEeNO5-LzS-xteqHx4B7uEI3KMhi7of--1_Ru-gRQzb2-In6K0Bv_r-H9HGAax06wJU0ssgrxwcHFpP7AnVLmt9nq2NOGsuo_yrkHggvq6lKJxwvZLU3yj_ryP8JMKjY51g9pWJd-Ctq&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>Trefis, 4 hours ago</sub>  
  If you own Microsoft, Thursday's close put the stock about 16% below its record from early November, the first time it has closed that far down in this fall...
- [Microsoft Stocks Fall 1.9% Despite Snowflake's Multi-Billion-Dollar Azure Commitment](https://www.google.com/goto?url=CAESywEBxCJF11uWmewHF5G_waaj_KP18L8zjGkgBJxWSurcngi-HCOXkKSz9ozKrMA8rzaTVpKzHcaQt4Zy3n3jaaA-E1RqodQk75IXOU12RRqiy76RfhdwOWTJFS0i-mz1qla3udp6VX_0A0hd8f9yvrWnrWOyGxjMDtQLxDHQKMyXJTruVLvY3SlB5SsCUjgIH3pkdjNoFmHADIX651KUqy5p_sL2YL9za9zlE1l69MH7tgOMF74vLAEDSi5SfzC4bvn3qbx1By1ezNROBQ&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>TradingView, 2 hours ago</sub>  
  Microsoft NASDAQ:MSFT shares fell 1.9% to $467.48 as of 10:10 a.m. ET on December 3 in regular trading (delayed quote), a day after Snowflake committed to a...
- [Microsoft Stock (MSFT) Falls 2.0% as NSA Warning Hits Tech (Dec 3)](https://www.google.com/goto?url=CAESiAEBxCJF1wZBbcR9GG5hu_3Mt7m6La2Muy6ASJNF3kF6mAP0bgrOBSKd0veSgF_imdqj-urHp9NcDIQcdTuyon50XbZ9Aub6fVPvE-3m6F3-BIeRBfSW3zT7BCZenlymBmTlDzUXaPoR5ofupRjPcjkolKmyMZ0UFgrkOBpPEqe8grhbIAYtcAlj&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>Gotrade, 12 hours ago</sub>  
  Microsoft (MSFT) fell 1.98% to $467.11 on Dec 3 as tech stocks slid after an NSA warning on AI risks to encryption. Here is what drove the move.
- [Bill Gates urges Congress to make AI its highest priority (MSFT:NASDAQ)](https://www.google.com/goto?url=CAESmgEBxCJF19dIUzVEvnGM-JJcW7F0K65zfdZAirhZgQCuCWsDtVzsRzifewLwNF0VUYbEO-KgsSqZmorb89oJhJkB6UUoMqsipPgYwVovKC579qJedCYggfO1pOvkb5SuXsGMmE9HD0Zw_-w8IQ5gMwffsuOlGBx-p8LIOfXmIokwhXaEtd937PJxEe9VG9lo-C9tmOzeS4Mo_muU&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Bill Gates calls on Congress to prioritize AI policy, with a seven-point agenda on worker protections, child safety and model safety disclosures.
- [Billionaire Bill Ackman Has 38% of His New $5 Billion Portfolio Invested in Just 3 Stocks](https://www.google.com/goto?url=CAES6gEBxCJF13XP9sIaYEUgB050MvxzCdwq3eIty8jr4-VaHCZvAXBZtEPLkwCCx-6WXYO_1UH2BKrF_ZJ6csVCEomRKKwLpZJ7XN7CnVbxVC8Csgw4DqOHHuoAKaH62XGxM6Xv3PZq4mMURRNiAcTXFB2lSSaq_0ZRB0RKrhjTv6T0_AONy0uJEbmgvG6Il7hBF1gDGwFFq6-5dRKJC45b_BbwUNMezuk46dzEczPSg28YK5KtxEppDkwhk0bzI7qPV3A3SVricYnC6UCibr1nmcRkXz4ECPpqEIKCkOU2r-1YXm073Uv-kJnZJMI&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>The Globe and Mail, 1 hour ago</sub>  
  Detailed price information for Microsoft Corp (MSFT-Q) from The Globe and Mail including charting and trades.
- [Why is Microsoft stock sliding today?](https://www.google.com/goto?url=CAESnQEBxCJF14ODdKtwgU0Si7iTSovQbwnjoVdBNMxgvRgEfwbJB4UUw4s2XyjLMmf9K-WB8Rs850MfhPUMb9yTdNVv8gjBLiIUY7HPioQWK8M3vcMb-mZp45iI9aTgRF8y9Ig8P-e3SSJNaRK14lpEnYxlnKXkHsJvZORf7bfOhoEIIBUbu2e2dHUUZlll-MysZh2M50iTXj0U0SuPz7cC&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>Investing.com, 23 hours ago</sub>  
  Investing.com -- Microsoft stock fell 2.0% in morning trading as the market continued to price in a damaging combination of near-term revenue headwinds and...
- [If I Had $9,000 to Invest Today, These Are the 3 Stocks I’d Consider](https://www.google.com/goto?url=CAESpwEBxCJF1xfuj-8i2js9yeGJ_18g_c39qRhCP1zfq64wlunQlh5sBa51dX0uMtR5zibtOu9wNt7jV3zYyEIxHImLIDFHoOzlp317yPmjNQKwvjFUMqh9lyc9VR8YiOfE_Uo89YjUsOnu9zvFJnf9uDIJU3RB5mOL2j-SOmdDFtqHQNadXk3rWMp6FiyzxNT3KRvIoVa2vHlIOaFOrUisJW2deJhFkinQbg&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Splitting $9,000 across Microsoft and Alphabet could grow to about $11,426 by 2027 in the base case, with all three stocks trading below year-start.
- [Bytes Technology Group (LSE:BYIT) Stock Looks Discounted Despite Its 24% One Year Run](https://www.google.com/goto?url=CAESmwEBxCJF15a9rIdzVvzcTQ_IwnC9dligQdDsrn-XJYKZB3E0VimbEVwsvxEl4-3WN73XCZM0npVFgvO90DsTxp5GVaiG9N99MAGQJZnOF3oO7BOO8YEkh3ITaBLFhUa7uMc3EnDe_p0MYj2AHBQPseql-jraT_cCwkSxQ8rNdArOEomLujHNYWDEv575wifi8iUEXxQ_VpbWnKFHAw&gsessionid=nl0RvmnzzYu34dQISxNOKn0G3V-VPuWyYDaVfjgmOzdBw_h18YgaIA)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  Bytes Technology Group has delivered a 23.9% gain over the past year, even after a softer recent patch, which puts fresh attention on whether the current...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 454.54 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 501.23 (-9.3%), 50d 516.83 (-12.1%), 200d 447.14 (+1.7%); 50d above 200d
Momentum: RSI(14) 28.2 | MACD -14.726 vs signal -10.093 (histogram -4.633)
Returns: 1d -2.7% | 5d -7.8% | 1m -18.2% | 3m -9.0%
52-week range: 352.83 - 555.80 (now 50.1% of the way up)
Volatility: ATR(14) 15.15 (3.3% of price) | annualised 20d 25.0%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.38T
Valuation: trailing P/E 23.72 | forward P/E 18.78 | P/B 7.17 | PEG n/a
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
Price target: mean 636.18 (+40.0% vs last close), range 440.00 - 870.00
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

- [NVIDIA Corporation (NVDA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/NVDA/)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  344,060.03% · Previous Close 151.72 · Open 146.12 · Bid 149.88 x 100 · Ask 153.00 x 400 · Day's Range 146.10 - 152.33 · 52 Week Range 124.50 - 243.37 · Volume...
- [NVIDIA Corporation (NVDA) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/NVDA/)  
  <sub>Yahoo Finance UK, 6 hours ago</sub>  
  344,060.03% · Previous close 151.72 · Open 146.12 · Bid 149.88 x 100 · Ask 153.00 x 400 · Day's range 146.10 - 152.33 · 52-week range 124.50 - 243.37 · Volume...
- [Nvidia's Top Lawyer Testifies Against His Own CEO as NVDA Stock Falls 3%](https://www.google.com/goto?url=CAESfgHEIkXXcOTF-sDoYEXFr_mRC9lTJDPmkhMSpYuznmWiTI0_L6ovApDwHphjtxnrYeH_evyoxYFL2Wea7NmsJDI6145CXeyKrnhkDA08bNSgKlO9IGLK0EMIWcfFDxeBkV2iGFq1Y3EJMifAyPbWsecrK26TkshEZq89CkFQAQ&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>BigGo Finance, 4 hours ago</sub>  
  Nvidia general counsel Tim Teter told House investigators that responsibility for export-control compliance did not rest with him, contradicting CEO…
- [Microsoft, Oracle, Nvidia, Anthropic, and More Stocks That Explain Today’s Market](https://www.google.com/goto?url=CAEScQHEIkXXn4KjQkbOtCthCdAeW2_bNCTIIDCueC0SkkeOPtRl7gxhitdByJflbYTJCALcuEiet-u7QmOFReMrVkZdLKKWAzj5kSJIEeupVG9odPfYZN1N11q0aakqoJEj2QUrWTz4D3ImxR2K023aR5XM&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>Barron's, 2 hours ago</sub>  
  Microsoft, Oracle, and CoreWeave stocks drop after The Wall Street Journal reports OpenAI may miss its fourth-quarter revenue targets.
- [Nvidia: The Huang Handicap Is Now 9.2x](https://www.google.com/goto?url=CAESiQEBxCJF124ISOn8z4JTskxtnGJjDrO16xvUeXvdp39wEKdDSlfwrgr2ZGvfqsvTYmAA6LzVZLUb9N93-5O1waFhpj7G5KV_3fMssqCyqVRnJlUHrwKFmUD4WqphY1tmhyD7efC3I5dJ665MZ8Gs19kpFWO7b28u6tQYATwGHlxkS-cdQuH11Z9mmg&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Nvidia Corporation (NVDA) stock is a strong buy, as cloud customers' $2.5 trillion backlog supports management's roughly 75% fiscal 2028 growth outlook.
- [Elon Musk Says Nvidia Fixed Its Mistake. Is Nvidia Stock a Buy Now?](https://www.google.com/goto?url=CAESlwEBxCJF19JA7ggank6aVdR_fGqqr3I0YiZocfgijALJdbOgIvhdvQaqVwVz816oq6YCOr-WJq1EP49fCU1nJrpJarLPgXv9WxrEAMwCPl5n5GNfoQLTsRiOQ_yYf-aHMoXcetOG4gnKKX8DOz1vqZPYcizPfOJ6tUJyR44gWGmu73ejTev6szW6vU-h1_3mOsCfj87rF7mc&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>Nasdaq, 1 hour ago</sub>  
  Key PointsElon Musk believes Jensen Huang's departure was a mistake that was corrected by his reinstatement.
- [After Jensen Huang’s Testimony Before Congress, Is Nvidia a Bargain Buy or a Stock to Avoid?](https://www.google.com/goto?url=CAES6gEBxCJF11NKXkPuieVPa2uec_2Wgu-6uKiaV4TXRR993wZSxwRbAzN4FFhojGDXz0IoU0-p1GzH9y-GTRUf6ClGtQ-K6OnuXa0K16oA_e3yuDwCHLbjROJiHmhunSkpyTPN0_2W9bysS04y96JRs7d-XV3LWJiIGo8Mq-LD-nXWmphQFm-IRNT7J3MV-QHHZF2ZmaI9wc_IV5-LecLKNBOxxI90w6QktDYucVgmS0YbJlOHl-0DkmOzKB1531Nio7gvy4NW7m-GkMxcVPjx44RtnfPuYsqWGhWu95MwxQC4OQiyMLGNDQHcSCM&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>The Globe and Mail, 22 minutes ago</sub>  
  Nvidia(NASDAQ:NVDA) stock has sent many portfolios soaring in recent years, and this is thanks to the company's dominance in the artificial intelligence...
- [Nvidia Reportedly Delays 10-Q Filing After Huang's Congressional Grilling](https://www.google.com/goto?url=CAESlQEBxCJF12iJgxLpK2jhXJkz4JJ5t-aXjgLgC4cSc_9kxuPPz9aKaEp5GeHsYy1Gybnu5Ye87h2zO1ZV1FuGFwfVMF_t5onvJlp_Bu3_ISnz_Z2ehvl6AdRuirdrKKZ8549J75fpVWvSkE71q8bbJO0cb3_Rc3V7aYHXTPC8i-xx9gtrBh6AAosrd5Yu6r10M59zs_kzBQ&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>Investor's Business Daily, 18 minutes ago</sub>  
  Nvidia (NVDA) stock plummeted early Friday on reports the company was delaying its 10-Q filing. The news comes as Congress grills Chief Executive Jensen...
- [What’s Next With Nvidia Stock?](https://www.google.com/goto?url=CAESlQEBxCJF10GG7lRlUADkeaWvnLnoQzKn5V-GEijxCeMZW_tFr_5Fh4cMIsKH6w1LUg9kPqTIG0BwCdBqn0GIcHeFCxRL-jhFDTyhPuTUi0009ik1r5gyU6D4jFaBZs0FyzIQQOuwFVACqwy24Kut5hIcG8vDz94cjryhrwQLaiS_C_9yRqK0Fk6ao4K-lkMCUS-07-82Ww&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>Trefis, 5 hours ago</sub>  
  Nvidia's chief executive is under fire in Washington, but its business is not. Nvidia's sales just doubled in a year. In our view, what happens to the stock...
- [Nvidia (NASDAQ: NVDA) stock price forecast after Jensen Huang’s Senate hearing](https://www.google.com/goto?url=CAESjQEBxCJF1wZbgt0PsYaoDrHT40cFBaw2IYXVqxCyYvYPFk3LzH1OQHV8iLysA5IWkqkKf85LhjJ7SV3tu3R5HuJw8o8hkg1Tc0xt67KXisTyPchQZ1KjYpZCluy9KlqA8Kj6f7uqVU2F6dvQNi3Tc1xx7bUwrsNKvEBD5gXeGlfeo7CoFzIsICkJ6niUkG4&gsessionid=LaxfDTzoqvMAGIq6i2qE5Ya2COhWp7yv6oWF_gziopklVmYHAlwPKA)  
  <sub>Beinsure, 18 hours ago</sub>  
  Nvidia (NASDAQ: NVDA) shares recovered from early losses on December 3, 2026, following CEO Jensen Huang's testimony before the Senate Banking Committee.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 139.43 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 157.11 (-11.3%), 50d 194.72 (-28.4%), 200d 201.78 (-30.9%); 50d below 200d
Momentum: RSI(14) 34.8 | MACD -13.507 vs signal -14.668 (histogram 1.160)
Returns: 1d -7.4% | 5d -7.3% | 1m -30.3% | 3m -39.5%
52-week range: 125.53 - 239.24 (now 12.2% of the way up)
Volatility: ATR(14) 11.40 (8.2% of price) | annualised 20d 137.0%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.37T
Valuation: trailing P/E 14.98 | forward P/E 8.40 | P/B 12.60 | PEG n/a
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
Ratings: 10 strong buy, 39 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 239.11 (+71.5% vs last close), range 130.00 - 369.00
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
Last 180 days: bought 2,305,743 shares in 17 transaction(s) | sold 5,227,700 shares in 8
Net: -2,921,957 shares (-0.3% of insider holdings) | insiders hold 972,918,080 shares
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

- [Novo Nordisk (NVO) Stock Could Be Undervalued Despite Its 55% Slump](https://finance.yahoo.com/markets/stocks/articles/novo-nordisk-nvo-stock-could-201205355.html)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Novo Nordisk has had a rough few years on the market, and the question now is whether the current share price still lines up with what its earnings can...
- [NVO Stock Set To Test This Key Resistance For First Time In 3 Months – Here’s What Investors Are Watching](https://stocktwits.com/news-articles/markets/equity/nvo-stock-test-200dma-resistance-for-first-time-in-3-months-wegovy-ozempic-updates/cN55n6FR9qD)  
  <sub>Stocktwits, 24 hours ago</sub>  
  Shares of Novo Nordisk (NVO) climbed nearly 4% in pre-market trading on Thursday, as investors cheered two positive developments concerning the...
- [Novo Nordisk Announces Fresh Job Cuts in Denmark Amid Intensifying GLP-1 Competition. How to Play NVO Stock Here.](https://www.google.com/goto?url=CAES1wEBxCJF18jx5-w2rx2waTj6ht6ZpYUS1g_ZTcq5_fwGH2_j9IZoJPJ10U4AHiUq4i03kd93ukXbhM6843w-p_0tFvkx7mC5oy6MxBLmKdujGVTJzdY_i0dTCNY2Ib6eClhwTPtToLRtKFQTxOt3foQFGJCKAgS_W3mLjISjTXZSfL7fDq8pjixfMVHE-FzpXBOZo7fwHTFiPHizoskp1NZA2_rIp2MYCk3sjKCPZC5FSfX3yKoTpDk8Pnwz4Ws0Wc6ui8ffsEmAPqdH_yPhWLVYL6w-zcy6fQ&gsessionid=4CUIsxZ3p_CaDcRdSxgJz0qxcA4y7E1I2YNgLknY1hKP3bRrH6pgJg)  
  <sub>Barchart.com, 23 hours ago</sub>  
  Novo Nordisk is facing renewed pressure in the GLP-1 market after losing ground to Eli Lilly, prompting further workforce reductions as it seeks to restore...
- [Novo Nordisk (NVO) After The Downgrade Is The Obesity Story Still Mispriced](https://www.google.com/goto?url=CAESmgEBxCJF139xjBtNu4V3qtP88L6Ruw169f2Z326sT7PiXs17A9WBSpqbV0CbEb-v_O__-XHmnZxqG2Y5bf6r8ULBf4nUY41EF_s8rp_bcrZqdj96Rc8lXSKZLai7jKhBwci4f4OVe3t1y3-GL2v701CcZSvB8emXCCYBTNQJhnHYEtZ_E4wqbGsJUFWzRdky9Grzw7oYg_CbljqZ&gsessionid=4CUIsxZ3p_CaDcRdSxgJz0qxcA4y7E1I2YNgLknY1hKP3bRrH6pgJg)  
  <sub>Yahoo Finance, 17 hours ago</sub>  
  Novo Nordisk downgrade puts recent slump under a harsher spotlight Bank of America's downgrade of Novo Nordisk (NYSE:NVO) to Underperform, tied to GLP-1...
- [Prediction: Novo Stock Will Be Worth This Much by 2030](https://www.google.com/goto?url=CAESxwEBxCJF11EUPTOghpp4MstBxttXpHR_L_k4_4Ml4-CxIUsrl3ZRNARH1Gr2trqYWCZd28mTeOAv72la1zb7oSzn84oGRfO4LW1W4CiuY0XwdMisKjEmP_lQQ60y_aqmHtgUa2lqJ6G3I7auXp1Pm9a9eldRFiavvWVmWnEQlZa3Q25XFzJ09_a0sPFCsH9eUpF908DPzSvxchxTNZCotYvmHCd6SsA1oEvtQyO8T4p_gwYsztYyXvy9vGbcNSuFdkgnEbG3QGjQ&gsessionid=4CUIsxZ3p_CaDcRdSxgJz0qxcA4y7E1I2YNgLknY1hKP3bRrH6pgJg)  
  <sub>The Globe and Mail, 14 hours ago</sub>  
  Novo Nordisk(NYSE:NVO) has had a rough past three years. The company started this decade on a strong note by helping pioneer the use of GLP-1 medicines for...
- [Novo Nordisk Stock Is 72% Below Its Record. Does the New Ozempic Pill Make It a Buy?](https://www.google.com/goto?url=CAESkwEBxCJF1zdHrP17BglWsg0t76YjLWNvoiMf4x_oAmtVSlWL8Qo-2wwCD2G9aQTBNVwZDqY2e52UWKU-7YfYHNvcvfFIxtI3xqlztzx9rO2zDJcjj3e_lMuXZFtP_BHPQyAdScdynb6vu81YJqctCBs7vtGD8AdRFtfhtibMQmcGQPK3_0kAtPjqt_CSPOQLTzaO6PY&gsessionid=4CUIsxZ3p_CaDcRdSxgJz0qxcA4y7E1I2YNgLknY1hKP3bRrH6pgJg)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Novo Nordisk (NVO) trades 72% below its record despite the FDA's 25 mg Ozempic pill approval, as single-digit revenue growth explains the discount.
- [FDA Approval for RYBELSUS issued to NOVO](https://www.google.com/goto?url=CAESigEBxCJF10MwOuCTmSkc6NJQuDDDSrn3jYNFR2t3AdFyoBL4mWGraBpdtgiQetP4j5I8T56pHOMfXrSNbfi4sQ-NhnCzE2KLGoD9SOW1bw0aia8krjP86f6VMnsHUH9x5_E28PtXxJCwyjn1XZVt6WZWRqGWb9SIU8wR0qmcJAQzS_VTU6pXX3t0fW0&gsessionid=4CUIsxZ3p_CaDcRdSxgJz0qxcA4y7E1I2YNgLknY1hKP3bRrH6pgJg)  
  <sub>Quantisnow, 5 hours ago</sub>  
  Submission status for NOVO's drug RYBELSUS (SUPPL-35) with active ingredient SEMAGLUTIDE has changed to 'Approval' on 12/02/2026.
- [FDA Approval for OZEMPIC issued to NOVO](https://www.google.com/goto?url=CAESjQEBxCJF19AJmETeUxGvYXe4pxQ--6ObunHc9wiJaaKw6_KeP1q6tSRDniPNs59WyWtMDaJo-3jdRahdImYvzXljWfOVJ5BGiYNZRzGqF4BEDg0ODKZbKj6c8eIBtR-sLJNUP6_U9H-0olMurKb_KKpb-6mVgbZbARUyfREjv9SNOph6iv1L087jGCBQwe0&gsessionid=4CUIsxZ3p_CaDcRdSxgJz0qxcA4y7E1I2YNgLknY1hKP3bRrH6pgJg)  
  <sub>Quantisnow, 5 hours ago</sub>  
  Submission status for NOVO's drug OZEMPIC (SUPPL-35) with active ingredient SEMAGLUTIDE has changed to 'Approval' on 12/02/2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 42.02 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 40.62 (+3.4%), 50d 39.55 (+6.2%), 200d 42.52 (-1.2%); 50d below 200d
Momentum: RSI(14) 59.6 | MACD 0.375 vs signal 0.197 (histogram 0.178)
Returns: 1d +1.1% | 5d +2.3% | 1m -0.4% | 3m -9.8%
52-week range: 35.29 - 63.98 (now 23.5% of the way up)
Volatility: ATR(14) 1.06 (2.5% of price) | annualised 20d 30.0%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 185.15B
Valuation: trailing P/E 10.59 | forward P/E 11.97 | P/B 5.66 | PEG n/a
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
Price target: mean 44.59 (+6.1% vs last close), range 38.88 - 63.17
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

- [Terry Smith Is Cutting Big Tech. Why Is He Still Betting on Procter and Gamble (PG)?](https://finance.yahoo.com/markets/stocks/articles/terry-smith-cutting-big-tech-231202084.html)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  We just published Terry Smith Is Fleeing Big Tech—and Betting on These 10 Stocks, and The Procter & Gamble Company (NYSE:PG) ranked 10th on this list.
- [PG Dec 2026 165.000 put (PG261224P00165000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/PG261224P00165000/)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Find the latest PG Dec 2026 165.000 put (PG261224P00165000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Conagra and Kraft Heinz lead most-shorted consumer staples stocks above $2B (KO:NYSE)](https://www.google.com/goto?url=CAESrAEBxCJF1-OTefE2ou_YCdA6HhWc2RH3ySj3DITGY0xkJyDuoYv-U10H2RQdBDQd-1X0wDkpdb6ovU_vjx2Tvo7S0Q0OGKFJaTTNWr00-N-z7_V2oHcT5G_5kWqWViy3bg1-NJTp5PCLHhsXL2jnDzXyiZDD-4grunHbBS8UQ5zzG5KgZFmDmbbc0FqS7WpY0bq2KgL6x2IT_c1-y_v7_mrwtpzY9DAArqyoOHly&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Conagra Brands led November short interest among large-cap consumer staples at 9.66% of shares outstanding; Philip Morris International had the lowest at...
- [Procter & Gamble (NYSE:PG) Reaches New 52-Week High - Here's What Happened](https://www.google.com/goto?url=CAESuwEBxCJF16kg5YDMQVnU4sF-Rbyw0M5fjRFt19lOx83-y_7EQ1TXfU0HivMESvltXQQBBhfLc9S9_MJTNmyoKoVQULASnYGAQP8qK5f067NUnDIKKNzgCpR95FnBc4Qn13T2ihWZpovYGi0GU9P3YdMKuqRnnoQK1AbXjaAJfpy3RXqj5pecqsjshvoeTnLQi7LGsU8aV51esAm27mFsxQC5gYprzYhS0ABVkNkFcFV9WqIIr-j8PbW4VlLO&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>MarketBeat, 19 hours ago</sub>  
  Procter & Gamble Company (The) (NYSE:PG - Get Free Report)'s stock price reached a new 52-week high during mid-day trading on Thursday. The stock traded as...
- [PG Dec 2026 152.500 put (PG261211P00152500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXNWuVhS5JPpSaKCx6RlcQ-_-8W2LJ8acML1VRE31zWj6dGw1T-S0MGnKXxeT_dfwvaXXiNIK_T50BZnx3neRtfRpwlhYgG-6uLPmQjZcsWdkK44gIU0HeCkHVSC-tEn_TXW4sTwsE20hNspLeukby8igk&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  Interactive Chart for PG Dec 2026 152.500 put (PG261211P00152500), analyze all the data with a huge range of indicators.
- [Procter & Gamble (NYSE:PG) Targets Bigger Savings With An AI Push](https://www.google.com/goto?url=CAESpAEBxCJF11B0pftqrO_-tk2mbPjYhOas0AjdGUgq2XhOx9Oi13La3g-gvcf85KMYQZCtofg9N88vdGSjW4vxidnIZSXvPiFMycHTMeN_x0zVFTzumLnCR7UJ_LUwW9D7TyHCLMNoSEZ124bifcf1PIHdUOkgncmiRx8QEJpDH-lanpzJCb3rMkK7vFs43wPJQ-3WNDwcsjKVepyDEUgUoIxTnUltUQ&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>Kalkine Media, 22 hours ago</sub>  
  Procter & Gamble outlined a multiyear savings target, supply chain automation and leaner manufacturing staffing at its Market Day, putting AI at the core.
- [PG Dec 2026 90.000 call (PG261204C00090000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXLW0h-j1BwgClcaLqbSejK-rNMaFjivN_HejZ58ZN21uSNDmN2-sDJ40llMlQaMFI335-QyPdS1I0bJJ4Cl74j6-STP-JbPHhJXIqSevS9JXmfaZ6oGuwYKaRgpFVqKuYkzYEgjj33bdsTtIG_s_RjB-V&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Interactive chart for PG Dec 2026 90.000 call (PG261204C00090000) – analyse all of the data with a huge range of indicators.
- [PG Dec 2027 150.000 put (PG271217P00150000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScQHEIkXXppV3hO08cKvsKMYKEWompxPu23M8iyhrl55g_A3_vDhpcFSGILyt2MLHIx1LfjbxRhs0W0AOPtvCzLgWV5G1-QZFXrTsMWK7m9b9M9koVMXFBYH3u9YdaID5xasaO30Jr2OyInINKws_cR0_&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Find the latest PG Dec 2027 150.000 put (PG271217P00150000) stock quote, history, news and other vital information to help you with your stock trading and...
- [20 S&P 500 Stocks Hit 52-Week Highs On Thursday](https://www.google.com/goto?url=CAESpgEBxCJF14Ri4iIvcDXJVFQtJHLaIDSymRLevP9IgLHMvT1LIdm5gkDFMSUPznBARCuiioaJuuVS4yf_T4NnBFFcIC8DrF3jKNEdcNSqQgJYFpKq7yJlss3wS91pzBNUDyiExJW7cLNszfrWuTOnQTMnvqwipZGzBBSwJQYZT82ye2M5uEhOrkyrXd1ykJ1Av7wQn20J-0KFrZLkjX56_DyI5Urcuziu&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>Trefis, 6 hours ago</sub>  
  As of Thursday, December 3, there are 20 S&P 500 stocks trading at their 52-week highs.Procter & Gamble (PG), with a market value of about $407.0 billion,...
- [Forget Chasing 8% Yields. These 5 Dividend Stocks Offer Something Different](https://www.google.com/goto?url=CAESsQEBxCJF135mWy79HapDFZtAQMrQG8Wo4Zqx43p7hTdPwGpS5gIU1SGOcNORVCk09MhXVmdUgsnvm-v7f5aBqdzTAGumDp9ROqyVioYk_4EfQGT0nkz43zWvDuc4hTmBemhKLy693NuUpcdp8VhoEVNgBHDWkxovtTGeTxe18wegzqFBAoorG3KsN1hahghk8fJfPyS5sUoRaxIGiEi5Q0zjjW92jIGNmA8f8Wcz3P02NVU&gsessionid=hf7OIv-4OCQQAWCVRi9tXg8MkwEt_cGo9uoqufxH4M0vDjpyyF08tQ)  
  <sub>24/7 Wall St., 41 minutes ago</sub>  
  An 8% yield looks great on a screener until the cut comes and the income goes with it. These five stocks pay less up front. But they provide security.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 177.14 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 170.99 (+3.6%), 50d 161.62 (+9.6%), 200d 150.90 (+17.4%); 50d above 200d
Momentum: RSI(14) 71.2 | MACD 3.714 vs signal 3.699 (histogram 0.015)
Returns: 1d +1.1% | 5d +2.5% | 1m +5.9% | 3m +21.0%
52-week range: 138.04 - 177.14 (now 100.0% of the way up)
Volatility: ATR(14) 2.85 (1.6% of price) | annualised 20d 15.6%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 410.57B
Valuation: trailing P/E 26.56 | forward P/E 23.82 | P/B 7.55 | PEG n/a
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
Price target: mean 177.96 (+0.5% vs last close), range 151.00 - 197.00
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

- [Royal Bank Of Canada (TSX:RY) Stock Price Faces Q4 Results Credit Risk](https://finance.yahoo.com/markets/stocks/articles/royal-bank-canada-tsx-ry-231831612.html)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  Royal Bank of Canada came into today on the back foot, with the share price down about 8% over the past three months, yet Q4 2026 results told a more...
- [Royal Bank of Canada Stocks Fall 1.11% Despite 7% Dividend Increase](https://www.tradingview.com/news/gurufocus:8ed37ec14094b:0-royal-bank-of-canada-stocks-fall-1-11-despite-7-dividend-increase/)  
  <sub>TradingView, 2 hours ago</sub>  
  Royal Bank of Canada NYSE:RY shares fell 1.11% to $186.31 as of 10:09 a.m. ET on December 3 in regular New York trading (delayed quote), after Canada's...
- [Royal Bank (RY) Q4 2026 Earnings Call Transcript](https://www.google.com/goto?url=CAESpAEBxCJF171rREqK0SZRWH6P0n1fQeq0FZNMsP70HJmFrOBcCpiU-U9RDWpVrzmK9SXQM55K8fUAgJUEL7oJNgK_zhTqqSmQDygEu1aZqF_U54_asEPZ82HAsFUhqS1PbhEsOwKyoltEaNGQsBYNbKsxJTpTxuYLIZDyZVsPbLx1KONB-lOXGlJuLZ5f_4KO5YpOiXlluSD5hDMCs-UNQED4lV2nIQ&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>The Motley Fool, 18 hours ago</sub>  
  Fourth-quarter records and an AI push frame the fiscal 2027 outlook.
- [Royal Bank Of Canada (RY) Stock Forecasts](https://www.google.com/goto?url=CAESjwEBxCJF10bZnZh7cr0GUYScuxBHHbxui_DnVOp4dT23QSlHtO8YI7gZdwPOY8u1rF9MfZooF8UDUUuaegqyy9dNNyb9_Vz__7gvEeb5_L-V8ERUJ0kLBIGj6TNC2xEpg38xd-lt-Au0jPnZG7ATFyygvZyiwnDn-jzhwH6QfYblULSzu-0NW4Gzzvg17sj9vQ&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Royal Bank Of Canada (RY): Notes tied to Cloudflare stock offer a call at 133% or capped gains](https://www.google.com/goto?url=CAESkAEBxCJF18ywzdeCsyiKq4RdxWKYz7YP_lhYz8x4OKiSdy03zuHhKcMG4FRrRAv2Vqo4vysEpk_T4Z7qzaO0G-vOmj-m0QxeREUTvJwP4T4bWQCg0Z9D5nYyg6tuTqblJf75MjZpZhbxIenIpGNWkTqmqV-yIjlYViVzgmV-EAT2IRr8Gxyp36ED1EvtMPcKUkg&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>Quantisnow, 17 hours ago</sub>  
  Royal Bank of Canada is offering senior notes due December 31, 2029 linked to the Class A common stock of Cloudflare (NET).
- [(RY) Trading Advice (RY:CA)](https://www.google.com/goto?url=CAEShgEBxCJF1zACWkoZ8cHw8-ftCIWXNRGnRfS-hbL0YgXRQX-2rDj1fJjva2PVaktifx7w9aRMqGX-m87yB-Wj2Y861ZRRKZ2OC5KeY7dno4lm-r5nIUvqQuF4dUkOyIOR9yA-yUN6UwxBb4JCTHeHLzunjCTPuACC9hXlF5-TfFpaw5LcNpF9QQ&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>Stock Traders Daily, 21 hours ago</sub>  
  Trading Advice for Royal Bank of Canada RY including day trading swing trading and long term investing plans for RY.
- [RY Jan 2028 190.000 call (RY280121C00190000) interactive stock chart](https://www.google.com/goto?url=CAESdgHEIkXXd9OFHz6GUSPpu3DPrN6-4K26aJ_0c5xChV1jPQh0i_NDcgrDYiUss8XZPwSAPsjNWQUt1JF8IO2gIPhbILr_NW3FIrsTJqg-KEwrq4nDZYMIds62IITcCbRUo0IHzU-ex2075EXAT9WyvhoSYRrCjtU&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Interactive chart for RY Jan 2028 190.000 call (RY280121C00190000) – analyse all of the data with a huge range of indicators.
- [RY: High-single-digit earnings growth and at least 18% ROE targeted for fiscal 2027](https://www.google.com/goto?url=CAES5AEBxCJF1y7Hgr3eGHSuIKudXA1Hyu-SSyzQgQaXG65-SRGSu7f845pB6_3j_wSBr8c-NUDpvHx4Q7666CpO5QPGIBcKHoyzIU3WMg62b7mQm9IHzUausSQve-MCspz4-sSEehqoLI5kuwnQXQ1GmyVqjdYgAmpLboslJYjpKt45vEQPkkFhMGBOKa3iLYeJ_oUT6lv9BYQCPGvv0WThWbmm-gjvzFgMXNQ_s0ohLtwMhJZAUO16Dw_bLnRsoXCnfiEZgle3MMYZcRh_gtWGhaEVuoaEjeZwmc3pxC9h2Ca7vLMZ1Ig&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>TradingView, 23 hours ago</sub>  
  Q4 earnings reached $5.8B, with adjusted ROE of 17.1% and records across key businesses. Fiscal 2027 guidance calls for high-single-digit net income growth...
- [RY: SEC Form FWP filed by Royal Bank Of Canada](https://www.google.com/goto?url=CAESjAEBxCJF10Htv7fUQCZYnCYNRPu1CmguSnjMKhZOpv5pC04lE4zu7PGdtIbFKAScSue6Jj8zPJH-JN_ax6MqlMm5w3mhVlNOVicX4Vf5AJXHpzOtXJWzW7Cgk3y98nHr7E4FgqHevr-15wIi1BiRx0M7HkkPvcqqJDgZp4PE_YavQqncWgf0zp5F59lkDg&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>Quantisnow, 17 hours ago</sub>  
  Royal Bank of Canada is offering notes due December 31, 2029 whose returns depend on the weaker of two stocks, Blackstone and Goldman Sachs.
- [RY Jan 2028 190.000 call (RY280121C00190000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScAHEIkXXNbkN8Lkk587-0ur1AKJ9i2bfzUr45mx6F9CyKDBCL9KycEQNvWr6bZyhzqRVX9yy0O-K1uHLnSUuLLfM7lrloI-8w-HMoHY4K0KHXJ3K68rUU_zsY_jVDs_XdPbYUWYfVs7SNvI4_pwKwr8&gsessionid=qRx0Iv4hKmfE9wUBWa2ZmLZEAErMyQso9LXKxm_vJYuORCd7lXEJIQ)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest RY Jan 2028 190.000 call (RY280121C00190000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 190.71 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 193.47 (-1.4%), 50d 196.84 (-3.1%), 200d 192.32 (-0.8%); 50d above 200d
Momentum: RSI(14) 44.9 | MACD -3.404 vs signal -3.206 (histogram -0.198)
Returns: 1d +1.7% | 5d +0.7% | 1m -9.1% | 3m -9.4%
52-week range: 157.85 - 217.87 (now 54.8% of the way up)
Volatility: ATR(14) 3.97 (2.1% of price) | annualised 20d 22.9%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 262.40B
Valuation: trailing P/E 16.67 | forward P/E 14.97 | P/B 2.77 | PEG n/a
Profitability: profit margin 33.9% | operating margin 45.7% | ROE 16.2%
Growth (YoY): revenue +8.9% | earnings +12.8%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 0.92 | short interest n/a of float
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
Consensus: buy (mean 2.07 on a 1=strong buy to 5=strong sell scale, 2 analysts)
Ratings: 4 strong buy, 5 buy, 4 hold, 0 sell, 1 strong sell
Price target: mean 205.81 (+7.9% vs last close), range 185.82 - 225.80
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

- [Teva Pharmaceutical Industries Limited (TEVA) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/TEVA/latest-news/)  
  <sub>Yahoo Finance UK, 19 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 p.m. to 4...
- [FDA Approves Jyelei As Interchangeable Biosimilar to Eylea](https://www.pharmexec.com/view/fda-approves-jyelei-interchangeable-biosimilar-eylea)  
  <sub>Pharmaceutical Executive, 29 minutes ago</sub>  
  FDA has approved Alvotech's AVT06 as Jyelei (aflibercept-cyyn), an interchangeable biosimilar to Eylea 2 mg (aflibercept).
- [Alvotech's(ALVO) AVT06 Receives FDA Approval; U.S. Launch Preparations Underway With Teva](https://www.google.com/goto?url=CAESqgEBxCJF1xNHWbn5ekaY9M-y98PEmvanVFwD9l-62bzZkAG0PQBMu57nASIvmdJZ6MnhJpsoFR0hwZRTSYFJrO_UIfSlxJbVOJOxmE9kUOQJMyXJP0_XiPbZhJC3mtNGzRvX-yhz6r-LVjQwIFSzIwWXnm0MWJUxMBDqCAdB_6zQRMqPsZDJkYixxBa33Dw2Kg_jEq6x7AkGE5QA2ZYr-F_JY9RkbKXhBkXf_g&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Nasdaq, 4 hours ago</sub>  
  (RTTNews) - Alvotech (ALVO) announced that the U.S. Food and Drug Administration (FDA) has approved its drug AVT06, which will be marketed as JYELEI.
- [New Medicine Launch Plans Might Change The Case For Investing In Teva (TEVA)](https://www.google.com/goto?url=CAES3wEBxCJF16Kys_zw2aqTwBN1wh8pi66VrtLSYu5cV3EH4EIOEJ-Ixl1jK64UE2khaSeifG0hrtWTs1Kze1jltH7CLGoFCQtp8lmU04G9ap-NPB7i6_6X1H9YCyA8QN89PkwGn8TlSgwjLNie-Nz2ul3421eWMpwnVTMYS5wC9eKfloo5BURPHLntjKMnkkaQhhieRwHX9_EaCl_6vUx17ZcAfUq-ygoQXXGX19UEg86F7s7FhE47-8xIfqCnL2oC4khu1Go5H9vZC-qmWXuNqXGnf-kiMuA3QNhweOs924eA&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Simply Wall St, 31 minutes ago</sub>  
  Teva Pharmaceutical Industries used a trio of late November and early December healthcare conferences to reinforce its focus on higher value medicines,...
- [Motorola’s CEO and CFO Sold $31 Million of Stock Right Before a 52-Week High](https://www.google.com/goto?url=CAESsgEBxCJF1_zg3iJvTCPvHgxotlw4YIVZTjBoxHsLS4xBex84ILmycYP72VOY6HVA4sm-t4R3bQ4WEPoK2apL5yu-v_EaZ4yviATn5vrquGjD3SjABfc3Aspat7jgq0_rSUaDNXfkbfmtiT-ThiD3JIixSE2NteFgVOxbeLSAJQDx5QBVD6tDYxLuHnL0ugviWonmmFBv0mQcLUJ7-zKIFshi9LxQYcfqYhxNHVY71nd0YmIq&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Two Motorola Solutions (NYSE:MSI | MSI Price Prediction) executives sold stock on Monday, Nov. 30, 2026, and the stock has risen since.
- [TEVA Dec 2026 47.000 call (TEVA261204C00047000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXIsJ9aBaO9wDIp2RNquYU767ANiEuYuFwh1ko3smTEketuL6OUlKKh914g04xue9W26p8TI6vBKJLaJCQ_YJrj8_8oorw8aHMydPlI4agc2mrv0jIhVfC_PegU4ADyqOjS0St9G8tF3FKt4taZDxAlFiXytg&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Interactive Chart for TEVA Dec 2026 47.000 call (TEVA261204C00047000), analyze all the data with a huge range of indicators.
- [TEVA261204C00040500 Interactive Stock Chart | TEVA Dec 2026 40.500 call Stock](https://www.google.com/goto?url=CAESbwHEIkXXy2zSNIPXwhoJoyKx45-kUoqQyK8jV7T5FOVn1cKqOJj8jdfmSXujlLn5uQ_gRffsjub5umt9g2rNen63-k0A65E8nPNGLQrUxgwyXYk4QX89aqRFhaB-nov3dWR7SgQbcU1AFBAJIn6qGQ&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [TEVA Dec 2026 42.500 put (TEVA261204P00042500) Stock Historical Prices & Data - Yahoo Finance](https://www.google.com/goto?url=CAESfwHEIkXXk8vf-bqyiVrQboNhl-4KkVWZ4GD3oYLNVEgeMNsGWdcGptJt7HJ0rImOy6kRn78_Xr55N7lOc90TJW_F-PHdPU7tbD4YEQzsqpEZwDzipPy6QRcSzJaBLXzQYL7aWYY3S3IWSebuTF2W0ZPbLehENmK2S9AUXlmZrcM&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Discover historical prices for TEVA261204P00042500 stock on Yahoo Finance. View daily, weekly or monthly format back to when TEVA Dec 2026 42.500 put stock...
- [TEVA Jun 2027 30.000 put (TEVA270617P00030000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXKm-UktZMmPc-b32rZ15w4Kfl7BmoBQPVqfUqg3ZbCFdmZ82bPXnnR8n8U8O4PZitRyrMtAHvc7zhk9sbbXOHhDdGEhNwil4beYAmGb0Vp60C2IlqX3qZs1B_qgjirM92Aok6bdXWEh6Cla05dAg&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest TEVA Jun 2027 30.000 put (TEVA270617P00030000) stock quote, history, news and other vital information to help you with your stock trading...
- [Alvotech stock jumps after FDA approves JYELEI as interchangeable biosimilar](https://www.google.com/goto?url=CAESwgEBxCJF18DShs5qf_kk6pAgW3FRyNoXytDXJ43bu2KUh8hu7uuMtnVciTLZEUh_XYSzJKKoXKMnVG9ykf3dZ2Pc9LRaxEw5PnQLdjKHxvTp0pqYBxMhpFYKrG0_ss5Q3OIMYbNd9iEa3uzRXKnPFE0Ug22juTzyz9CQndjK1jDG-R1TU_blHGfwmz_tx8bJ64dpjmVROdLB3Xg4Jruz_0UH9Hpr2l15B1zu7SHNBMBbefcrpvWSYbKhfAHEOjq8rjup5g&gsessionid=D2eejVT6pTIFUB44klE4AaXJT1TAYcDy_Kwtzh2mHsCn2Tl4pWiysQ)  
  <sub>Investing.com, 1 hour ago</sub>  
  Investing.com -- Alvotech SA (NASDAQ:ALVO) stock rose 15.6% in premarket trading Friday after the U.S. Food and Drug Administration approved the company's...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.53 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 41.21 (-1.6%), 50d 40.74 (-0.5%), 200d 35.51 (+14.2%); 50d above 200d
Momentum: RSI(14) 49.3 | MACD -0.333 vs signal -0.172 (histogram -0.161)
Returns: 1d +2.0% | 5d +1.5% | 1m -3.2% | 3m +11.5%
52-week range: 28.33 - 44.50 (now 75.4% of the way up)
Volatility: ATR(14) 1.38 (3.4% of price) | annualised 20d 41.6%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 47.29B
Valuation: trailing P/E 94.26 | forward P/E 12.94 | P/B 5.93 | PEG n/a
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
Price target: mean 50.47 (+24.5% vs last close), range 42.12 - 57.00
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

- [REG - iShares V PLC - iShres iBnds 26 Tm € Italy Gvt Bnd UCITS ETF EUR D](https://www.tradingview.com/news/reuters.com,2026-12-04:newsml_RSD0346Ga:0-reg-ishares-v-plc-ishres-ibnds-26-tm-italy-gvt-bnd-ucits-etf-eur-d/)  
  <sub>TradingView, 2 hours ago</sub>  
  RNS Number : 0346G iShares V PLC 04 December 2026 RNS ANNOUNCEMENTiShares V Public Limited Company04 December 2026The Directors of iShares V plc wish to...
- [LASE Corp. Presents Quantum Bullet(TM) at Counter UAS Conference](https://finance.yahoo.com/technology/articles/lase-corp-presents-quantum-bullet-111000015.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  "Quantum Bullet Is The Cost Effective Solution to The Small Drone Threat"ORLANDO, FL / ACCESS Newswire / December 4, 2026 / . (NASDAQ:LASE), an emerging...
- [A crawler-mounted anti-drone platform was featured, but it still needs testing before sale.](https://www.google.com/goto?url=CAESpQEBxCJF142LRYHVcazJ6z1uTbCTkfddg0ouboeBSz4knz50NzYD3Gs_6OUGcwgT82mw2zIbCKPkU49VTSWXeY2OpB91pckEg3NN4K9X-CaMF4fo9Pqimd1kggcacHjlIKH6dc-j1bOYiJdCtGTe3xKEqqtYpnUdmZoDxloeAzxdYtzZ3fr2vKaXpTKTU1ty23vIXfgRKQZJYq0CdpPhmNNyq3rzUOo&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>Stock Titan, 4 hours ago</sub>  
  At the Nov. 30 presentation, Nikitin called it cost-effective against small drones; cost is expected to be modular and depend on customer configuration.
- [(TM) and the Role of Price-Sensitive Allocations](https://www.google.com/goto?url=CAESuQEBxCJF16tVgoHbAOBujFs0k_896KfgLZkBE_4hFb_y1xfUCHmhxjmanQ9S8wbC8RZ5oDSloS-qGtk3z6o2Q7rdkrNtwgNDLjR8o6y5vO9HxRUd8pCXBbvIkysfDPCHPH5xnMm6BQ-nIIbazIOQwfZKSbFvSLEmOMadt7TiI87AYwTQ0dQbh5lUuIcKc4rmEKQc1q6s4LkBPKXC2TFP7OGbMyjFb5sw9ucBCkwJKQ6xgQt-fDhpeAhc8Q&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>Stock Traders Daily, 22 hours ago</sub>  
  Key findings for Toyota Motor Corporation (NYSE: TM). Stable Neutral Readings in Shorter Horizons Could Signal Easing of Long-Term Weak Bias...
- [Tesla Short Interest Falls As Bears Retreat From August Peak](https://www.google.com/goto?url=CAESuQEBxCJF12MnX_uP_P3as-7hkk0_VVb_RWe94rsywPAEzSHmY88Hmb9GPrEp7SUDGHFh3pm08COI8wU8ue4dmU4aHtFQGdy_z1mjB9mHES16sY17uMofn1FO0M9_DDdCx_wsS6XCRTTq8bzwerK8HXy5vr-uxYiFuqcs2Y3fpC078VVoFSOvYH9HzCsxncRtSXXAubWURcQURFC-3dPyFmsqzm0Xgpsujv6juUBlT8Q-1b-MQgwfluJJHQ&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>Benzinga, 24 hours ago</sub>  
  Tesla Inc. (NASDAQ:TSLA) short sellers pulled back from their positions.Short interest fell 3.50% to 63.65 million shares as of the Nov.
- [STOXX China A-shares TM I (7SJ4.Z) historical data](https://www.google.com/goto?url=CAESbQHEIkXXS0rPwX4F5VOGZET1Xbu275Jy-fFr_fHsaMzibDQwJ49I4QQzmz3LjInzHw0grztkyqtG7V2-aYjMsGgxmoBEdQ5cmP-wuedZxU732SVgRl6rygfo8F1JM1h7pYaZbD5UuEzru3dji38&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Get historical data for the STOXX China A-shares TM I (7SJ4.Z) on Yahoo Finance. View and download daily, weekly or monthly data to help with your...
- [Best Toy Stocks To Watch Today - December 3rd](https://www.google.com/goto?url=CAESoQEBxCJF13N_3z4Cb811KoPv5BKMRbzOVr6Ml_3iMm4L0S40K-bmhiekJ098ZDMxB1-j_kO9sX_Zqx3yQ2sSX3sjTWp6wW2VnrzgUuIHjO5mnMsIu-QjsIxPFDwp-E9Q56TWmW7AvVRr8UlN9tSyhVpPGTtna9EtWpcIo4Ef1RQJ18iVAtbrQj9wfVaPxguswBUsC5PyWsjMqKqi2973U6dN2g&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>MarketBeat, 19 hours ago</sub>  
  Hasbro, Mattel, Toyota Motor, MINISO Group, JAKKS Pacific, TOYO, and Tron are the seven Toy stocks to watch today, according to MarketBeat's stock screener...
- [Toyota Motor (NYSE:TM) Puts Hybrid Strategy At The Centre of Growth](https://www.google.com/goto?url=CAESqQEBxCJF14IQPKfzvWlbwUZ4s0N62K6uvcL5nRRdUQCilxFD2vRMwmOocRNxEXku_T2G_UI6dSY0I-Tmt-DDX8NnM7rGmNiFJIVuRJyGmDGKMqq9uvGBNGzDStqz0ZuDY_lVmYBrNm2wKldDZbAPNyWl685y0uKx_cToOVOKFuCBLMqQiyTzFsGyrG2Cb80q8-bds8UH5-PyIxlfYSLTZ5wsjWwJcQG0GUmP&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>Kalkine Media, 17 hours ago</sub>  
  The hybrid version of Toyota's compact crossover outsold the Camry, while San Antonio-built Tundra and Sequoia models posted declines.
- [AI assistants can face malicious instructions in email. Check Point protects them before they encounter the content.](https://www.google.com/goto?url=CAEStgEBxCJF16b23wjK9yjhR9xWWANpva8h7b-JYaN7OWGkVzjTUQpaIhrh7uMuDjy7DVa85PtODWqTFmooP5LsgfsVeStskX1jOrGSk442mSeDe1xq0ooa8Te8mWDK2kIQhBCfFkARSc2neuaKF5nDLY18UxxqcDKgcohuzbZ1IWLI0OakL3deQtK9q9RadAkVX6oUBqeuCoNn09Bf6_Um-GCvz4S9MxmZwfNt495bcVN9ZC9hlIL5ZA&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>Stock Titan, 22 hours ago</sub>  
  Impersonation detection reduces phishing threats by up to 99.2%; Check Point also shared the top score in Gartner's core email protection use case.
- [Foremost Clean Energy and Anixa Biosciences Interviews to Air Nationally on the RedChip Small Stocks, Big Money(TM) Show on CNBC and Bloomberg TV](https://www.google.com/goto?url=CAES9QEBxCJF16VAkxb1ot2gDj1CFyY1-NtfahN_fwNlVzgEzRX53hQ7vyxf7JgSyvprT1VbQlGWzKbBLWvCq-_QD2yfJyHpK047zKff74iVjA97-YJ4T-iSGJVdGbrvtTy5DTNd3BJhgFWxSVGOaf_cGxibeCbF31yjimGC3oBdgcK3N12Eokb9pK3BLz_GDR6VKhEWC6Eg_FthD1z5rCPGc3ujBr1pE_lqWxfkq4MpIDMptYcQX88c6-qzFpOTH_fKxml-UNj4gHh92uW0F380O5r2cbM-JBVVmON5dhTd_KQQDNddv-SGPdQOeIcyO8eU2VC46-S0Ng&gsessionid=A0VHbxtCYeqQxSYRMBQOsreoXoTO2nfHdF9f_Tr3J2j4kgffFBWU8Q)  
  <sub>The Joplin Globe, 41 minutes ago</sub>  
  ORLANDO, FL / ACCESS Newswire / December 4, 2026 / RedChip Companies will air interviews with Foremost Clean Energy Ltd. (NASDAQ:FMST)(CSE:FAT) and Anixa...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 219.05 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 213.12 (+2.8%), 50d 200.33 (+9.3%), 200d 196.01 (+11.8%); 50d above 200d
Momentum: RSI(14) 63.8 | MACD 3.708 vs signal 4.016 (histogram -0.309)
Returns: 1d +3.3% | 5d +1.9% | 1m +9.8% | 3m +11.1%
52-week range: 166.50 - 248.29 (now 64.2% of the way up)
Volatility: ATR(14) 4.16 (1.9% of price) | annualised 20d 23.6%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 257.08B
Valuation: trailing P/E 9.99 | forward P/E 13.88 | P/B 17.43 | PEG n/a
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
Price target: mean 238.08 (+8.7% vs last close), range 230.00 - 253.00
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

- [ExxonMobil Stock Gains 39% in a Year: Time to Take a Position?](https://www.theglobeandmail.com/investing/markets/stocks/XOM-N/pressreleases/9123480/exxonmobil-stock-gains-39-in-a-year-time-to-take-a-position/)  
  <sub>The Globe and Mail, 10 hours ago</sub>  
  ExxonMobil Holdings Corporation XOM stock has jumped 39.2% over the past year, outpacing the industry's 33.4% growth. BP plcBP and ChevronCVX, belonging to...
- [XOM Dec 2026 150.000 call (XOM261204C00150000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/XOM261204C00150000/chart/)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Interactive Chart for XOM Dec 2026 150.000 call (XOM261204C00150000), analyze all the data with a huge range of indicators.
- [XOM's Strong Balance Sheet Offers a Cushion Against Oil Volatility](https://www.google.com/goto?url=CAESpQEBxCJF1xEBsed77B6B_IiHusETXhUJUmz-d12cJBojh_lz7ohcooCZxY3JPst-EicLI4ICf2_oyFUV33pBDujN7lfGTtfch65tj9xvlX7_SnpbHvPzFeAh3nrgdCmKsPsn-rhV70YHN-a4Ys0bja0DpDdEiH2baIQjoC8DMC4rr2K2rjH6dgcGMNR0pRcHFbsdlulaldfWD_bGXpqHmZyTlpNU5h0&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>Zacks Investment Research, 12 minutes ago</sub>  
  XOM's low debt-to-capitalization ratio of 13.73% provides a cushion against falling oil and gas prices. XOM's strong financials enable favorable borrowing...
- [Inflation Fell All 8 Times Gas Price Gains Faded](https://www.google.com/goto?url=CAESpwEBxCJF1x3DqjRnJTIog0G8xhOPkOisbftHXeFJqcyzZFRGljgMYuSa5oHBo33DdlbYK_JhRilbAusK-NHdnRtoq0e-aDrC9hEbeFhR71JakeSOc7tWb79g5AI2lKLMyTGTMU2tZJqTKj0WhV5v-J6VCgvTw4Ju6q9F6PsJGKulWyy9mGthT7yMdo8x-2u14MB3-_tUOj6AqQjPlPcKx-6isPNKSYejfQ&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>Trefis, 5 hours ago</sub>  
  Today's big story: What's Next With Nvidia Stock? You feel inflation at the pump first. A gallon of gasoline averaged $4.48 in May and $3.82 in November.
- [EQNR vs XOM stock comparison - side by side](https://www.google.com/goto?url=CAESaQHEIkXX2GcKeCJQIyWF0BcZm2Yl4rnx9ZwOLPbQycMCMRNs4RD8SF4Q6Y77x3oPozoPkebK9mbSzBb4NaDvNAr8AiFQ7us6C58jQh-HGbJTsUAExkc7s_ZhpXQ5QNYIwfy05DLTB8FhSQ&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>Quantisnow, 14 hours ago</sub>  
  Compare EQNR and XOM side by side: market cap, price performance, sector, SEC filings, analyst ratings and insider activity.
- [ExxonMobil (NYSE:XOM) Stock Price Down 1% - What's Next?](https://www.google.com/goto?url=CAESqAEBxCJF19xY8NEdwDjEti2XQIVQHPA21nI-v0GFiAz1pqNUFmJx1Jk8Q3x-2DihAyC5IlVhmJPe04qry9EA5eSH9gXr9-JafxQmcDXM-K35I3IU90QSbQ4IS_he_dAd2ZBhff8n3FswTST43U3b9_yR6WmU2kQetKzn3ORRHIHrqIlaVH8Uwr866Q6P5U7IUzZL1y0jExM7SzWABTpxy0y3fKNQ1_7yYMA&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>MarketBeat, 16 hours ago</sub>  
  ExxonMobil (NYSE:XOM) Stock Falls 1% - Time to Sell?
- [XOM Sep 2027 140.000 put (XOM270917P00140000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXa4_4-GnfbyTIN7_G4Gl37rb-m9k6YVXPerVOTcX5CJ-39pyZ5fXjO7ZzIk9wt0JtepryC7ZYu2NVgpUHvf_lrAw7G-tswEoDwUEAplJ2aL2aZmxURHswXPi452x6gdfT878O_lznhQB8HO-fccDSMTfx&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Interactive Chart for XOM Sep 2027 140.000 put (XOM270917P00140000), analyze all the data with a huge range of indicators.
- [Bank of America Warns of 3 Rate Hikes: 4 High-Yield Energy Stocks Built to Profit Right Now](https://www.google.com/goto?url=CAESwgEBxCJF11zS6Hw96rFOi_5vVYPgnOAwAKuL156bj4JaaKZ1POf097XQ-Cip_wdyls_Myv800-ApkGazu5g2ffN_E_IGU-VDi_uGj13looUsUElL1yr1W5tMgAJVdOatjknVaqL-np2t6hIG_qhrNsaHO7bin16D5MiEthPs8xw9UWcT9t-2ULNOSQvtulK-RJ_rbvfra9cT3ccBhFuZqypWfSun4tOG4a1e68wEG4PiUJLtyheSRFo_0yPoJkDkG_O0PA&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>24/7 Wall St., 18 hours ago</sub>  
  Three Fed hikes could hit dividend stocks hard, yet some energy payers have the cash flow and debt profile to shrug them off.
- [Why Oil Stocks Will Be the Anti-Tech Trade in 2027](https://www.google.com/goto?url=CAESjQEBxCJF10KCGoc62ab28BVmpdF1X8Z3izltKX5Bytgm2MSWvFKbvnKx_1mqCgTonP1Rx16qkNAYPiF0DSek-sbX_v4H7y_Shj4xgKr40kjk_muVbMNyXXuym4YKsm3U7rIGqI7582jJm_1oX2Ih7PrXBu44Gbt-LoPBeYiwHGlwGgiLzZzgu7-90QGCs2k&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>Barron's, 22 hours ago</sub>  
  Investors should consider oil stocks as a hedge against sizable tech holdings. Energy companies' strong cash flows are effectively the antithesis of...
- [New Analyst Forecast: $XOM Given $194 Price Target](https://www.google.com/goto?url=CAESlAEBxCJF1zxhBC4v2XKfZNwPwM1I_YxbFT4fDiLobx4780wySMsbz0noUkzyTswtXNdp0KkrDDrxZkikE4RZngqNeFLSMjOkmvf6-JFn5lUIA9yjmduqtbWRgApx6H-9T2y2dIaJr_3oZzAFYZ1pLbCGvPxJ69vtplhXq0pW-APvCK9DCgr31YJp0yfhb_Kqfk3fejHs&gsessionid=VIhFFgrScN5p6Eg1yZaEJ4FwjZ7GcIjVlvFIyYnE489mWLcmHNb1aQ)  
  <sub>Quiver Quantitative, 20 hours ago</sub>  
  We just received data on a new analyst forecast for $XOM. John Royall from Piper Sandler set a price.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 161.33 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 162.92 (-1.0%), 50d 168.90 (-4.5%), 200d 157.29 (+2.6%); 50d above 200d
Momentum: RSI(14) 42.7 | MACD -2.671 vs signal -2.885 (histogram 0.214)
Returns: 1d -0.0% | 5d +0.7% | 1m -4.7% | 3m +1.2%
52-week range: 114.68 - 187.25 (now 64.3% of the way up)
Volatility: ATR(14) 3.58 (2.2% of price) | annualised 20d 21.9%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 658.10B
Valuation: trailing P/E 16.60 | forward P/E 12.92 | P/B 2.48 | PEG n/a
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
Price target: mean 184.77 (+14.5% vs last close), range 162.00 - 213.00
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

**In the model's own words:**

> Neutral – no macro surprise, flat fund flows, no analyst coverage, and technicals show no decisive break.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.06% to +0.13% weekly), no rate surprise
- Fund flows flat (share count unchanged) over the past month, indicating no net demand
- No analyst coverage or rating for holdings (analyst view absent)
- Technicals: price just above 20‑day SMA (+0.9%), RSI 48, low volume (0.01× 20‑day avg), no decisive break

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.62 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 26.37 (+0.9%), 50d 27.27 (-2.4%), 200d 27.44 (-3.0%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -0.156 vs signal -0.265 (histogram 0.109)
Returns: 1d +0.1% | 5d -0.5% | 1m +0.6% | 3m -7.7%
52-week range: 25.44 - 29.49 (now 29.1% of the way up)
Volatility: ATR(14) 0.24 (0.9% of price) | annualised 20d 10.8%
Volume: 0.01x the 20-day average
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
Three-year record: +10.9% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 27.60M | fund size: 734.71M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fed target unchanged at 4.00% (no policy surprise)
- Treasury yields rose modestly across curve (3M +0.06, 10Y +0.10)
- Technical indicators show price below SMAs and low RSI (RSI 37.6, price 29.64 < 20d SMA 30.04)
- EIA forecasts WTI price to fall 11% over six months (bearish outlook)
- Fund flows flat (share count unchanged over week and month)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.64 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 30.04 (-1.3%), 50d 31.81 (-6.8%), 200d 29.99 (-1.2%); 50d above 200d
Momentum: RSI(14) 37.6 | MACD -0.641 vs signal -0.751 (histogram 0.110)
Returns: 1d -1.1% | 5d +0.3% | 1m -5.3% | 3m -7.1%
52-week range: 22.36 - 34.10 (now 62.0% of the way up)
Volatility: ATR(14) 0.46 (1.5% of price) | annualised 20d 16.4%
Volume: 0.19x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Commodities Broad Basket
What it holds: P/E n/a | P/B 0.00 | P/S 0.00 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +13.1% a year | beta to the market 1.09
Cost and size: expense ratio 0.85% | net assets 1.61B
What it is made of: Cash 48.8%, Other 48.4%, Bonds 2.8%
Largest holdings: Invesco Shrt-Trm Inv Gov&Agcy Instl 37.9%, Invesco Short Term Treasury ETF 6.5%, Brent Crude Future Feb 27 6.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.00</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Natural gas: 3,834.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score +0.00</summary>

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
Share count change: 1 week: +0.0% (0.00) over 16d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 111.40M | fund size: 3.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals show slight bearishness, but fund flows are positive, offsetting the technical bias.

**Main reasons it gave:**
- 1‑month fund inflows +7.1% (81.5M shares) indicating demand
- Price below 20‑day, 50‑day, 200‑day SMAs; RSI 42.5, MACD -0.437 (slight bearish technicals)
- US Treasury yields rose across curve; VIX down to 19.9 (moderate volatility) – no macro surprise

<details><summary><b>News</b> — score +0.00</summary>

- [EMLC: Emerging Market Bonds With Currency Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b12d224af4e45c89429855f3d2eb36a&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4974623-emlc-emerging-market-bonds-with-currency-risk&c=8417786130050911407&mkt=en-us)  
  <sub>Seeking Alpha, 24h ago</sub>  
  The VanEck JP Morgan EM Local Currency Bond ETF offers liquid emerging-market debt exposure suited to tactical allocation.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 90.18 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 90.85 (-0.7%), 50d 91.17 (-1.1%), 200d 94.27 (-4.3%); 50d below 200d
Momentum: RSI(14) 42.5 | MACD -0.437 vs signal -0.373 (histogram -0.065)
Returns: 1d +0.5% | 5d -1.1% | 1m -2.4% | 3m -4.5%
52-week range: 89.72 - 97.74 (now 5.7% of the way up)
Volatility: ATR(14) 0.51 (0.6% of price) | annualised 20d 7.8%
Volume: 0.09x the 20-day average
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
Three-year record: +6.6% a year | beta to the market 1.02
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.40</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.6% (81.54M) over 8d | 1 month: +7.1% (908.78M) over 30d
Shares outstanding: 151.06M | fund size: 13.62B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material policy surprise, macro data in line with expectations, technicals show downtrend but no decisive break, fund flows flat, fundamentals unchanged.

**Main reasons it gave:**
- Treasury yields rose on the week (10‑yr +0.10%) but slid after payrolls data, no policy surprise
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs; RSI 40.1; no decisive break on volume
- Fund flows flat (0% change over 1 month), indicating no new conviction
- Fund fundamentals unchanged: 6.1% yield, credit quality BB/B dominant, 3‑yr record +6.3%/yr

<details><summary><b>News</b> — score +0.00</summary>

- [EDGAR Filing Documents for 0001133228-26-014862](https://www.sec.gov/Archives/edgar/data/1633061/000113322826014862/0001133228-26-014862-index.htm)  
  <sub>SEC.gov, 3 hours ago</sub>  
  Seq, Description, Document, Type, Size. 1, AMPLIFY ETF TRUST - N-CSR, aet-efp28907_ncsr.htm iXBRL, N-CSR, 19942141.
- [HYG Dec 2026 78.500 call (HYG261204C00078500) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/HYG261204C00078500/chart/)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Interactive Chart for HYG Dec 2026 78.500 call (HYG261204C00078500), analyze all the data with a huge range of indicators.
- [Treasury yields slide across the curve in response to the latest payrolls data](https://www.google.com/goto?url=CAESsAEBxCJF1w3Po1luDKPNefZCL1jPMlZPE8aE9RBT-lyyPm8t3IHGXEXqVVqmH8mzTxNgm2mecr8QKSrXEzsVch1IpdaeAWG_5u9ZnGT54pSIEHuviDvmwniCU3YfMkivYHUWA9HGJN-JHSx4wVtxECFI7sBQdOl8B640SKAjFCuLMAzYCMUlMubDmB5QeAe3qvwy8cSoTr-doOvKyY_19o_fNkPxfycIjiU02vKWPUxm0A&gsessionid=yW71u203MxleeAPCI3L979sUMaB6W1BXsVdJC0yC-C4RfpOmwWGKPw)  
  <sub>Seeking Alpha, 39 minutes ago</sub>  
  U.S. Treasury yields moved lower Friday morning as investors reacted to November employment data. Learn more here.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 76.39 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 76.70 (-0.4%), 50d 76.99 (-0.8%), 200d 79.03 (-3.3%); 50d below 200d
Momentum: RSI(14) 40.1 | MACD -0.241 vs signal -0.235 (histogram -0.006)
Returns: 1d +0.1% | 5d -0.3% | 1m -1.5% | 3m -3.5%
52-week range: 76.24 - 81.18 (now 3.1% of the way up)
Volatility: ATR(14) 0.28 (0.4% of price) | annualised 20d 3.8%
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
Three-year record: +6.3% a year | beta to the market 0.58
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 195.60M | fund size: 14.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Treasury yields up modestly, VIX down, no policy surprise
- Price above 20‑d and 50‑d SMA but below 200‑d SMA, low volume
- CFTC shows net short 1.8% of OI, weekly increase +7.4% OI
- Analyst coverage thin (2.1% weight) despite 100% buy rating and +5.8% price target

<details><summary><b>News</b> — score +0.00</summary>

- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/RSP/)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest Invesco S&P 500 Equal Weight ETF (RSP) stock quote, history, news and other vital information to help you with your stock trading and...
- [ETFs to Consider for Broader U.S. Market Exposure in 2027](https://www.tradingview.com/news/zacks:5302162e6094b:0-etfs-to-consider-for-broader-u-s-market-exposure-in-2027/)  
  <sub>TradingView, 23 hours ago</sub>  
  The U.S. stock market's performance in 2026 has been largely shaped by the AI trade and the broader technology sector. The two have moved closely in tandem,...
- [Anthropic Is Starting to Act Like a Leader](https://www.google.com/goto?url=CAESiwEBxCJF14bDFSEjsg_TRGbIto-FmANE8zPeFADt7NIbuONkGBbNo0JSH-i1O7QYJMY9aUFJI5dTypTb-KOmtCQA1cunAIHyS3dS7lXVJXuoep_NJjkIrI6RJ6C2FKS9iPWu6NLxoISi7Xeaek9pqtxT0YRuGVog7s15UoaHSjJL3LN0FR9tjBuDBBmd&gsessionid=fvo6y2hSXARplo61vHVzusFElTwa2eeS-Twc3gco_XCy42SNmLnW4Q)  
  <sub>RealMoney Pro, 22 hours ago</sub>  
  It is chaotic trading Thursday, with an intense focus on the Jensen Huang circus in the Senate. That, combined with the concerns about AI security,...
- [8 Of 11 Sectors Fall Thursday As Cyclicals Lead](https://www.google.com/goto?url=CAESowEBxCJF1wmqw1HTVKFP4cdG7x1sD_h3CfiZfOsXXtus2KNCgIBS3DNUqj-B8H3kP-dAlK8VA07JzCB-n6-Fq69Yc-y9hmp6cvJjXFnlclkstnkziNgeQJ7Jv8opy9vNxA9lzTg62RwB7b_6y8auN-76pc7ln0lwZ5lltaXuMJDX3dSANUQ1l8NLR7eBoeH6Eo55cXPETGe-ykFAz73QgMjFLG5Z&gsessionid=fvo6y2hSXARplo61vHVzusFElTwa2eeS-Twc3gco_XCy42SNmLnW4Q)  
  <sub>Benzinga, 23 hours ago</sub>  
  Three sectors are higher and eight lower in Thursday's regular session, with cyclical sectors holding two of the top three positions.
- [Form FWP Citigroup Global Markets Filed by: Citigroup Global Markets Holdings Inc.](https://www.google.com/goto?url=CAESyAEBxCJF10ZHqb1DOmNqcwAPUC74T56YGlpvwy0XxksJaGF1276hCSiCIEZB4FyToRLfD1XLxftsq72gLMClMMGOEhUkEwYzdZjR1NEq_Njxndi90wZQS9dkJpS_LISg2d8GgGSxXvPAlT31kKSKX0WLSEWewDU-b8uW7tj6c6QpcfZwdvx1KZ6D6YGOEKiOIlq55kwdkotw-okUAUcWJOae4P4937O5fLudqYrtCUVdkNbYJT9moZSDtxlwQjRkyH6LL5o6PlC1GQ&gsessionid=fvo6y2hSXARplo61vHVzusFElTwa2eeS-Twc3gco_XCy42SNmLnW4Q)  
  <sub>StreetInsider, 4 hours ago</sub>  
  Citigroup Global Markets Holdings Inc. Guaranteed by Citigroup Inc. Hypothetical Interim Payment per Security. Hypothetical Worst Underlying Return on...
- [Bitcoin Sideways: IWM TBO Signal, Silver Bullish Divergence, Dollar at 0.786 Fib - News and Statistics](https://www.google.com/goto?url=CAESvAEBxCJF12ZFrahGwackY4mI7zxtwwpdGUqoKjxc26mhCYehByODZ72o_-gVWAquGiL-H9q4KSxiA4KvhIgXWxcBZ3luLmC1v_e9pE8EOpLbE9qltVxbspmHMK-tmoU3vzxZu-RvsUGyaT2mIgQKSoKe0KIZeRGX4tyF3TajTpSzF9rgZXSDp9kPEvB8aZ7bQayUkKlt81s_5vperVMMz3etSrUtSRy_I3vOYo7WsMxFRxROSginWpePYv0K-A&gsessionid=fvo6y2hSXARplo61vHVzusFElTwa2eeS-Twc3gco_XCy42SNmLnW4Q)  
  <sub>IndexBox, 22 hours ago</sub>  
  Bitcoin is stuck in a tight range while IWM prints a daily TBO Close Short, silver confirms a bullish divergence and reaches its TBO Fast line,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 278.02 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 273.26 (+1.7%), 50d 276.13 (+0.7%), 200d 279.97 (-0.7%); 50d below 200d
Momentum: RSI(14) 54.7 | MACD -0.548 vs signal -1.824 (histogram 1.276)
Returns: 1d +0.5% | 5d +1.5% | 1m -2.1% | 3m -6.1%
52-week range: 239.61 - 305.09 (now 58.7% of the way up)
Volatility: ATR(14) 4.95 (1.8% of price) | annualised 20d 26.0%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Small Blend
What it holds: P/E 14.35 | P/B 1.96 | P/S 1.19 | 3y earnings growth n/a
Yield: 1.0%
Three-year record: +15.7% a year | beta to the market 1.28
Cost and size: expense ratio 0.19% | net assets 76.07B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Glaukos Corp 0.5%, JFrog Ltd Ordinary Shares 0.4%, BrightSpring Health Services Inc 0.4%, Bright Horizon Energy Corp 0.4%, Kymera Therapeutics Inc Ordinary Shares 0.4%
Sector mix: Healthcare 21.9%, Financial services 18.1%, Technology 13.6%, Industrials 12.8%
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
Rolled up from the 5 largest holdings, 2.1% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.35 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +5.8% above the current prices
Holdings read: GKOS, FROG, BTSG, HZN, KYMR
Recent rating changes among them:
  - GKOS: 2026-10-29 HC Wainwright & Co.: main, Buy -> Buy
  - FROG: 2026-11-12 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - BTSG: 2026-11-03 Guggenheim: main, Buy -> Buy
  - HZN: 2026-10-15 Jefferies: init, ? -> Buy
  - KYMR: 2026-11-02 Barclays: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 1.8% of open interest (466,294 contracts)
Change on the week: +7.4% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 281.05M | fund size: 78.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- US Treasury yields rose 0.06-0.13% on the week across the curve
- LQD fund flows flat: 0.0% net change in share count over 1 month
- Fund basics unchanged: yield 4.8%, credit quality A 46.4%/BBB 40.8%, expense ratio 0.14%
- Technical indicators show no decisive break: RSI 49.2, MACD -0.103 vs signal -0.058, volume 0.05x 20‑day average

<details><summary><b>News</b> — score +0.00</summary>

- [EDGAR Filing Documents for 0001133228-26-014862](https://www.sec.gov/Archives/edgar/data/1633061/000113322826014862/0001133228-26-014862-index.htm)  
  <sub>SEC.gov, 3 hours ago</sub>  
  Seq, Description, Document, Type, Size. 1, AMPLIFY ETF TRUST - N-CSR, aet-efp28907_ncsr.htm iXBRL, N-CSR, 19942141.
- [Microsectors 3x Long Investment Grade Corporate Bond (LQD) ETNs (LQDU) performance history](https://uk.finance.yahoo.com/quote/LQDU/performance/)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  ETF summary. The index is a total return index that tracks the performance of the iShares® iBoxx $Investment Grade Corporate Bond ETF and is designed to...
- [Treasury yields slide across the curve in response to the latest payrolls data](https://www.google.com/goto?url=CAESsAEBxCJF1xCokeobzCPuqssSUZbRc_hFiqXvW5JcY1D3jDcrMep1QXlWysXIv1o1Bs62NSwpx12kqdJpVTYArXw2wxxyMvGmonnImckShK6LBYcM-LKRbk71Otq8GiSxAtNpIKy6mn7fKnh4CiOeY7YztEz6Q0JEcmmPJZmT8spxa77MdYXMxrYRKMsdE8zUYpRvBv475_wV0qXfhyi9CJXiagjfG1RSZix4L0ivYScD0A&gsessionid=uG61TY1SNR6IdKHhP9WjQRteZ0C6XoYsydnCj_ICF1M_nIVFMsH7UA)  
  <sub>Seeking Alpha, 39 minutes ago</sub>  
  U.S. Treasury yields moved lower Friday morning as investors reacted to November employment data. Learn more here.
- [Saba Capital Management, L.P. Adds to NEW GERMANY FUND INC (GF) Stake With 5,532-Share Purchase](https://www.google.com/goto?url=CAESuwEBxCJF17VS-rDjHG0o0oR1ukarQjV8NH_LChtZDRHBswXM8ILuH3ycQ1Kedztwo4-vLt3-bAr-GVMu6P-M7MaaB3vVo6UZIE9JeBDyspycYtRdOx7lE0BO2fUEXrg8JdfrdVPhyNiLU1x_pOMfRnahBgPKBePY1S1xOHnswwEZHFobDh10b2R7e_ckhNqLKbNQB8FBJnwPQNsoGwvoygygGhb0t2RBQZ5Xq67qQ0AzGQU_2-xvP99Oc4qr&gsessionid=uG61TY1SNR6IdKHhP9WjQRteZ0C6XoYsydnCj_ICF1M_nIVFMsH7UA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Modest Incremental Add to a Substantial Position Saba Capital Management, L.P. (Trades, Portfolio) executed a purchase of 5532 shares in NEW GERMANY…
- [Saba Capital Management, L.P. Adds to Destiny Tech100 Inc (DXYZ) Position](https://www.google.com/goto?url=CAESpwEBxCJF12MwrWC7t3Hqwz-9sKpK4L-SQoHyrUyEdkPi9CVAM4Kp7jogIAo93dr4NAX0Ziw6-41mnn3bRG4myWp3oi45paShXGLVPjDE-nmbs64Ca13WSsHFKXxuZcUw1p5oCaL1zBjz1WeB_5uvsVHqIaDz3dmW8SOc5GibhfXAmUIM1RZEdfijX-HRjF1MT8vloW1xow91LBBphVZSi0BLAa95fJJ0TA&gsessionid=uG61TY1SNR6IdKHhP9WjQRteZ0C6XoYsydnCj_ICF1M_nIVFMsH7UA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Closer Look at the Recent DXYZ Purchase Saba Capital Management, L.P. (Trades, Portfolio) has recently expanded its stake in Destiny Tech100 Inc (DXYZ)…
- [Saba Capital Management, L.P. Adds to Mexico Fund Inc (MXF) Stake -- Shares Trade 34% Below GF Value](https://www.google.com/goto?url=CAESvwEBxCJF1wwOb6L3xFKhOEm1q45gtGntKg6o7BNvf-zSSv_hkKMacWNo5VETI5NfWfWACjaKnsd03REy7QqeP-Sfk8NWob-AMsAhl08hZAg2mFZ5xF3WIiFxtLiR7Xqxhlffzoq-bllEqOEhd_949J0CfgoeY8r8HtvN0jC1Pq44JYahRZp5-VcR0-IrsLCYEWZj37Z1JIu5z7h0cPhH_TtzgBLNPWdAwvbYPnuu0W7pOm0Rx89VLtFcXmgJpY9aWw&gsessionid=uG61TY1SNR6IdKHhP9WjQRteZ0C6XoYsydnCj_ICF1M_nIVFMsH7UA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  Saba Capital Management, L.P. (Trades, Portfolio) disclosed a modest addition to its position in The Mexico Fund Inc (MXF), acquiring 3768 additional…
- [Saba Capital Management, L.P. Adds to Gabelli Healthcare & Wellness Trust (GRX) -- Shares Look 11% Overvalued on GF Value](https://www.google.com/goto?url=CAES0gEBxCJF16r8jBsTGYus77pkJGHS5OiVhC1g4Go-IgUXDzebKeh_exKfbo9C_yJnO4z2lQpHhawik9fVBSB6vIEVTi63E34W2eXo7vtuqD5I6bD-uDjrAdSi2IhTM6hg8VLnCWeWz3AJphhFOcaG8OUiWdeEuOOe_8LdeqPBTsDzliYTLq0qvqvC52U3sWdhtT9yv7v-N4MfM5N8pNmRLlJ5hqn1O1PUZEGMXCItK3jE8RM8vWOfCuoNm7UcpILXCQ4ZJCMDCmzwrdkzE92lT6oYlco&gsessionid=uG61TY1SNR6IdKHhP9WjQRteZ0C6XoYsydnCj_ICF1M_nIVFMsH7UA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small Add to a Sizeable Closed-End Fund Stake Saba Capital Management, L.P. (Trades, Portfolio) disclosed an incremental purchase of shares in Gabelli…
- [Saba Capital Management, L.P. Trims PIMCO Dynamic Income Strategy Fund (PDX) Stake -- Shares Look 373% Overvalued on GF Value](https://www.google.com/goto?url=CAES2AEBxCJF1xC-fJW9oMct4PTzxdzwZxouWD6ETYaMWOcuiGNKPnzb1vjDdUmLP_sRlhcKmXVkcDTap2IDTTiEokN7uvnZh64PPC53cRsnNW0OP3Dg0ctZTpftXuraeoAaokVhG82TJY37ITxIXO5XduTfeSgIQ8CJljPq7IJmhB6M1jhEHTJsmS6qnVpAOx217rB4y7acMqydUtz5M8efRjZH6W6vCejWZiM0WudafKnrfGt__LR4KOrbP2FwZJj6l5B8VhaWQZB0m8iQUSMSYnx5JskQIYyvFpo&gsessionid=uG61TY1SNR6IdKHhP9WjQRteZ0C6XoYsydnCj_ICF1M_nIVFMsH7UA)  
  <sub>GuruFocus, 14 hours ago</sub>  
  A Modest Trim in a Closed-End Credit Fund Saba Capital Management, L.P. (Trades, Portfolio) reported a reduction in its position in PIMCO Dynamic Income…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 103.47 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 103.53 (-0.1%), 50d 103.30 (+0.2%), 200d 106.83 (-3.1%); 50d below 200d
Momentum: RSI(14) 49.2 | MACD -0.103 vs signal -0.058 (histogram -0.045)
Returns: 1d +0.5% | 5d -0.5% | 1m -1.0% | 3m -1.9%
52-week range: 101.83 - 111.72 (now 16.6% of the way up)
Volatility: ATR(14) 0.53 (0.5% of price) | annualised 20d 7.0%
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
Three-year record: +3.2% a year | beta to the market 1.23
Cost and size: expense ratio 0.14% | net assets 33.53B
What it is made of: Bonds 99.0%, Cash 1.0%, Convertible 0.0%
Largest holdings: BlackRock Cash Funds Treasury SL Agency 0.8%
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 293.50M | fund size: 30.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Macro: yields rose modestly, inflation and unemployment in line with expectations, no policy surprise
- Technical: price above 20‑day, 50‑day and 200‑day SMAs but low volume and RSI only 58, no decisive breakout
- Positioning: large speculators net short 10.7% of open interest with only a 0.5% weekly increase, indicating slight bearish bias
- Analyst view: thin coverage (1.5% of fund) with 55% buy, 45% hold, modest bullish tilt

<details><summary><b>News</b> — score +0.00</summary>

- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/RSP/)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Invesco S&P 500 Equal Weight ETF (RSP) · 1.95% · -0.02% · 5.11% · 13.83% · 15.73% · 41.58% · 771.05%. Key events. Baseline. Advanced chart. Loading...
- [VettaFi Discussed Strong November ETF Flows on Schwab Network](https://www.etftrends.com/smart-beta-content-hub/vettafi-discussed-strong-november-etf-flows-schwab-network/)  
  <sub>ETF Trends, 17 hours ago</sub>  
  Cinthia Murphy, TMX VettaFi director of research, spoke to the record demand for ETFs during market volatility in November on Schwab Network.
- [ETFs to Consider for Broader U.S. Market Exposure in 2027](https://www.google.com/goto?url=CAESqwEBxCJF1wNmPPmt6pGdQgJcD1SfBjkdwdNUlm5XwJJ6EhvbOoDv9depsYB0HgrzIoDt5xOBp-O7RlRJwgOOmpCmALx3yrtjBsMYKET8InTR_IVYJ1GLBUS_4GDm1S_x-8jG-ilNkIrxJRJEBaCOxDPM-y5fI5QYAJhm10MR8FseahZQ7yiCgPzmmZbSEWxKKUF_tORnH301cYFpue97vExqVXT2koyGlfPl6fo&gsessionid=R2RaOTul3J3vYwGSPkf0DiPfhqyldxCRqOyna4PKu3eAfEPRqjg1Zw)  
  <sub>TradingView, 23 hours ago</sub>  
  The U.S. stock market's performance in 2026 has been largely shaped by the AI trade and the broader technology sector. The two have moved closely in tandem,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 221.09 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 217.47 (+1.7%), 50d 215.68 (+2.5%), 200d 209.90 (+5.3%); 50d above 200d
Momentum: RSI(14) 58.3 | MACD 0.676 vs signal 0.157 (histogram 0.519)
Returns: 1d +0.5% | 5d +1.2% | 1m -1.0% | 3m +1.0%
52-week range: 188.07 - 223.33 (now 93.6% of the way up)
Volatility: ATR(14) 2.98 (1.3% of price) | annualised 20d 18.8%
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
Weighted price target: -6.5% above the current prices
Holdings read: MRNA, PTC, IDXX, ACN, APP
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - IDXX: 2026-11-03 Morgan Stanley: main, Overweight -> Overweight
  - ACN: 2026-10-26 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - APP: 2026-11-06 Wells Fargo: main, Equal-Weight -> Equal-Weight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 10.7% of open interest (2,177,354 contracts)
Change on the week: +0.5% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 155.55M | fund size: 34.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals show no decisive break, fundamentals unchanged, insider positioning only mildly bearish.

**Main reasons it gave:**
- Net short 27.4% of open interest in 2‑year note (speculators bearish but change small)
- Crowding at 97th percentile (high crowding risk but no clear directional signal)
- Treasury yields slid modestly after payroll data (no macro surprise)
- Technical indicators show no decisive break (RSI 44.5, MACD near zero)

<details><summary><b>News</b> — score +0.00</summary>

- [FTF: Destructive Distributions And Inflation Make It Difficult To Recommend This CEF](https://seekingalpha.com/article/4974678-ftf-destructive-distributions-and-inflation-make-it-difficult-to-recommend-this-cef?source=feed_all_articles)  
  <sub>Seeking Alpha, 11 hours ago</sub>  
  The bear case on Franklin Limited Duration Income Trust: $4.41 million earned in the first half of 2026 versus $14.91 million distributed.
- [Treasury yields slide across the curve in response to the latest payrolls data](https://seekingalpha.com/news/4679528-treasury-yields-slide-across-the-curve-in-response-to-the-latest-payrolls-data)  
  <sub>Seeking Alpha, 38 minutes ago</sub>  
  U.S. Treasury yields moved lower Friday morning as investors reacted to November employment data. Learn more here.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 81.25 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 81.38 (-0.2%), 50d 81.34 (-0.1%), 200d 81.93 (-0.8%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD -0.041 vs signal -0.004 (histogram -0.037)
Returns: 1d +0.2% | 5d -0.5% | 1m -0.3% | 3m -0.5%
52-week range: 81.05 - 83.18 (now 9.2% of the way up)
Volatility: ATR(14) 0.14 (0.2% of price) | annualised 20d 2.7%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Short Government
Yield: 3.6%
Credit quality: AA 100.0% | US government debt 99.4%
Three-year record: +3.6% a year | beta to the market 0.27
Cost and size: expense ratio 0.15% | net assets 27.04B
What it is made of: Bonds 99.4%, Cash 0.6%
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 27.4% of open interest (4,184,219 contracts)
Change on the week: +1.5% of open interest
Crowding: 97% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 209.30M | fund size: 17.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, modest yield rise, net short position moderate, technical indicators bearish but no decisive break, flat fund flows.

**Main reasons it gave:**
- 10-year Treasury yield up 0.10% week-over-week
- Large speculators net short 38.9% of open interest, +0.8% change week-over-week
- TIP below 20‑day, 50‑day, and 200‑day SMAs; RSI 38.6; volume 0.05× 20‑day average, no decisive technical break
- Fund flows flat over the past month
- No macro surprise: inflation 3.7% in line with expectations, Fed target unchanged at 4.00%

<details><summary><b>News</b> — score +0.00</summary>

- [iShares $ TIPS UCITS ETF USD (Dist) (ITPD.MI) Seasonal Returns Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/ITPD.MI/seasonality/)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  iShares $ TIPS UCITS ETF USD (Dist) (ITPD.MI) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [J.P. Morgan Personal Advisors Review – A Team of Advisors for 0.6% From $25,000](https://www.moneycrashers.com/jp-morgan-personal-advisors-review/)  
  <sub>Money Crashers, 18 hours ago</sub>  
  J.P. Morgan Personal Advisors charges 0.6% a year from $25000 for a managed portfolio, a financial plan, and a team of advisors. Find out who it suits best.
- [Start Investing in Crypto Small – Set Your Budget, Coins & Schedule Before You Buy](https://www.google.com/goto?url=CAESdwHEIkXXmZ6VPmWmp53t3wGtHPEtuj3amFGpRNbvrbgkP7BmeN4sZIga5awYwoGsIPt4xlPF6W1awkiB25SysC1-zVTd_HHDL_POrn3NhvYJ7D9Ze-3OpCkyDyhAZs9s0rPkUvm70wSjC04P6W6acfxmBegiTQrN&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>Money Crashers, 18 hours ago</sub>  
  Buying crypto for the first time? Set a small budget, start with bitcoin or ether, and buy on a schedule. Learn how to write a plan you'll stick to in a...
- [Understanding Momentum Shifts in (TIP)](https://www.google.com/goto?url=CAESrwEBxCJF10xYErPe6MA-ibCi0QEML87bmvboGGTXRhiZcca4KsgGrFUuDNKRRKDvsMQpX1t1SQ46tQRfNPRxRNoXRS1XI9U0r_ka-ftbVZkdduucirsj3CN_lo-pmluETYVJGqJium-9jbSBjtmJJ_f6C3AHgmoqUJ9z9fgql0GuaUuF5XqHG5CxLOIcR8hduiJEWH9UmSjkIes9nRAX3Vae-IIJrszC8rNFoQu1Pte-&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>Stock Traders Daily, 23 hours ago</sub>  
  Price-action only: Ishares Tips Bond Etf (TIP) movements set the tone for institutional models. Understanding Momentum Shifts in (TIP)
- [CAD/TRY Rises 0.59%](https://www.google.com/goto?url=CAESggEBxCJF1zJ79-5kiiGV8zmbz_tFQJAw3XXasYMDjTJ-5gj8B2_GncpHV-1k10WEbq9xJkPlPP4zeYClKZEsXQTdh-YdS_aba5SDFtZwFb4uyhYHAKCSbCKlI2zu-P6aODyoeAn9R8fuACQaCqiEtXIPtndPzs4BvmxOvj6rk18o0Ioa&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>TipRanks, 44 minutes ago</sub>  
  Story Highlights: CAD/TRY rose 0.59% since the previous close. The pair was at 35.95488, up from 35.74297. The daily RSI(14) was 72.02574 with a Sell signal...
- [BRL/USD Slides 0.65%](https://www.google.com/goto?url=CAESgwEBxCJF15FT40RyQgrbdtGQcb4bOB6inuOBUKcAzxGexx8JL7qFQfF4Xlt8Fvge-ViIurpXU37A_46BAXVTdYe8_0EjT7lGHCPqnOsLKeOcxB3AIEkItwa8YZS5-zj_5W_0iXfi3U_KcxgJ5jlW4g9v6sVEi92C2itD_rAF4zCNS6ik5A&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>TipRanks, 44 minutes ago</sub>  
  BRL/USD fell 0.65% since the previous close. The pair was at 0.17552, compared with a previous close of 0.17667. The daily RSI(14) was 50, signaling Neutral...
- [AUD/JPY Slides 0.76%](https://www.google.com/goto?url=CAESgwEBxCJF18BCIGGL-IQz2QVWry_ip6d9AA1mXwYcy5d-vpUTsAl1xNiJBaMlV14a7KE-DSjpU6baAIz91w-LsP6lr_E0w9yjVWkgFwVhuxy7oQHoJgWUIyCHi6PhTspSNvw11fGlgS04czn6ZslSq5F7xUNtZeYHYD7HIPFy8cEBZhW9Rw&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>TipRanks, 44 minutes ago</sub>  
  AUD/JPY fell 0.76% from the previous close. The current price is below both the 50-day and 200-day moving averages. The daily RSI(14) is 42.05045,...
- [CAD/BRL Rises 1.30%](https://www.google.com/goto?url=CAESggEBxCJF19lU3FWuhaykn52az_8uX6fZ9BqBv1Ht01MAEgfqgqB2U0UHm2oqkqcLtl3Aot3B6bnPOio75VJ_KrHXKkIqlNu_fhUH6EkHksZPjlup5SuRcryTrxu3-iKcfiEkk1zCtBIYzQL3yz9drJ6HN9y3xwStzejSWvwHzQV7h7P-&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>TipRanks, 45 minutes ago</sub>  
  CAD/BRL rose 1.30% from the previous close. The pair reached a current price of 4.01945, up from 3.96796. Daily RSI(14) was 55.12957, signaling Neutral...
- [PLTR, COIN, CRCL: Cathie Wood Buys $26M in Crypto Stocks, Calls Bitcoin Moment ‘Cathartic’](https://www.google.com/goto?url=CAESrQEBxCJF1zPvnWf7d-Um5P6EcZNa4TzBDggxyInvFB7C0cm0xt8EykWxGlQgdI_FOJX9W9nZf0v4AACZKgUDtiQgLplNwkHFVuTvl8HHOz2SZcAYEfgR_TPZbwWamwzm4CLYEtGQG4BPuht77HfWthhXAiYgWmCxGXXXe5tnlZTuaV1mNv2gfmaf0gkLK6Rn3knv1b9t03ycjc_Mh2u291qK2jmePfp62EdsWijAow&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>TipRanks, 3 hours ago</sub>  
  Cathie Wood-led ARK Investment Management bought more shares of Coinbase Global ($COIN) and Circle Internet ($CRCL) on December 3, even as crypto stocks...
- [Duolingo (DUOL) Pays the Price of Ad Push as Shareholders Sue Over Losses](https://www.google.com/goto?url=CAESoQEBxCJF19ziCM10zys4ZpnlZer_UL4uqcOOFnElOAh2FXEziZrXEQ8sp3TLNIImfhAwibHkQjrNmweRKf74Qhkq_Ll6PVkccFMC5xHneDG8YZxA1pKMsxoMoyZYtRqiSFs82-0BDvpQ0VrUCTiW7OcyYfHBxT13EE2avvhXEh7agNWftE5o_lGh3Nm-q_tp8akv5gpozaafcnbiwryuXRuj_w&gsessionid=ByDU5UdbJJUw9Sc2kSKoJtgzKer4HVAsQckIDNdYzIoGqU58YFTWqA)  
  <sub>TipRanks, 45 minutes ago</sub>  
  A class action lawsuit has been filed against educational technology firm Duolingo ($DUOL). Plaintiffs in the federal securities lawsuit allege that they...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 104.29 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 105.10 (-0.8%), 50d 105.18 (-0.8%), 200d 108.23 (-3.6%); 50d below 200d
Momentum: RSI(14) 38.6 | MACD -0.307 vs signal -0.163 (histogram -0.144)
Returns: 1d +0.4% | 5d -1.3% | 1m -1.7% | 3m -2.5%
52-week range: 103.90 - 111.88 (now 4.8% of the way up)
Volatility: ATR(14) 0.42 (0.4% of price) | annualised 20d 6.5%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Inflation-Protected Bond
Yield: 4.3%
Credit quality: AA 100.0% | US government debt 99.3%
Three-year record: +3.0% a year | beta to the market 0.78
Cost and size: expense ratio 0.18% | net assets 14.30B
What it is made of: Bonds 99.3%, Cash 0.7%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 177.70M | fund size: 18.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Large speculators net short 33.3% of open interest, up 2.3% week over week (POSITIONING)
- 10-year Treasury yield rose 10 bps this week to 5.04% (MACRO)
- RSI 49.3 and MACD negative, indicating weak momentum (TECHNICALS)
- Fund flows flat, no net inflow/outflow (FUND FLOWS)

<details><summary><b>News</b> — score +0.00</summary>

- [Worried About What Comes Next for the Stock Market? The TLT ETF Is a Great ‘Shock Absorber.’](https://www.barchart.com/story/news/9138416/worried-about-what-comes-next-for-the-stock-market-the-tlt-etf-is-a-great-shock-absorber)  
  <sub>Barchart.com, 2 hours ago</sub>  
  We are about to find out just how chaotic these financial markets can get. We are at crunch time.
- [TLT 261204 83.00C (TLT261204C83000) Stock Options Chain | Quotes & News](https://www.moomoo.com/options/TLT261204C83000-US)  
  <sub>Moomoo, 24 hours ago</sub>  
  Track real-time TLT 261204 83.00C (TLT261204C83000) stock options chain data and pricing information and news on moomoo App for your options trading and...
- [IncomeShares 20+ Year Treasury (TLT) Options ETP (TLTI.L) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXX0tlFI2qMHb5fO5UniYoSx2AKBVAxw4NwtejLoBa_dgKRi7ctJSayNhklPQnuPZiAe_wdHRuwJkLBXqEto7vCYEO_Dc_dWQVslLfNCCVUAdALSvfQUakhnVQmDtAW8ULZ4IRFPpoqm6jZKfaSvg&gsessionid=g2AuLmULArvQuL_nFyrhj-lYv3IltMmhkFRvGsBS4D070BmFRpoNMw)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  IncomeShares 20+ Year Treasury (TLT) Options ETP (TLTI.L) seasonal returns chart provides the mean and median returns by month to inform your investment...
- [Dow, S&P 500, Nasdaq Futures Slip Amid Cybersecurity Risks Ahead Of Key Jobs Report: QQQ, SPY, MU, SNDK In Focus](https://www.google.com/goto?url=CAES5AEBxCJF10xJs1W10M6UVe-Ifo_huY20SLcZumv8qGBdnwSdmiVHdFOI4C-E1PcBqIjD5XIRXInaWIV5KYNV4OTYHG746XDUKWS-zTu59FaJmrc_8c-Liyv8-74Yb4ypLuY6H_4gAYhySJZBcJcD0UYb-q_6Wv6xh8a6FoJGHNbiNmd59cyIXgs63UegFj02cEco20pkk7IoxwcZWdW_rVTs1l4hFIbYnHgWGWOBjJsxSmZ47CLK-qA1cYUWtDHkdxfy444jgjW7VSxCm9TPqtcW3J5XVYhoqwi2NEREZGbDE_haekU&gsessionid=g2AuLmULArvQuL_nFyrhj-lYv3IltMmhkFRvGsBS4D070BmFRpoNMw)  
  <sub>TradingView, 10 hours ago</sub>  
  U.S. stock futures were trading lower late on Thursday as markets weighed potential cybersecurity risks from AI ahead of the November jobs report expected...
- [Theralase Establishes Up-to-C$25 Million At-the-Market Offering](https://www.google.com/goto?url=CAESrgEBxCJF1yA474pwrZilmv4FvSPUlFEHB7bCPKeaSlshquDEv3ZlKraKwXk_rfwjFRdJ9LqA49-M_fJFTppoI2shM56sLNtWYWyUYMzeOClx2pU4Vy6p_8QZ04rB0iFj57XCQwqbN0M3vstvw_heznm22y8hYVByLn_WFsA1VvaCIiAs30cHTMbqltoXCR1eBthQcoMKEIjosBjhPyF8AS6tbcwfu0P7ZfdH5IfRrPg&gsessionid=g2AuLmULArvQuL_nFyrhj-lYv3IltMmhkFRvGsBS4D070BmFRpoNMw)  
  <sub>TipRanks, 12 hours ago</sub>  
  Theralase Technologies ( ($TSE:TLT) ) has shared an announcement. Theralase Technologies is a clinical-stage pharmaceutical company focused on researching...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 80.58 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 80.70 (-0.2%), 50d 80.06 (+0.6%), 200d 83.77 (-3.8%); 50d below 200d
Momentum: RSI(14) 49.3 | MACD -0.040 vs signal 0.075 (histogram -0.115)
Returns: 1d +0.9% | 5d -0.8% | 1m -1.4% | 3m -2.0%
52-week range: 77.11 - 90.82 (now 25.3% of the way up)
Volatility: ATR(14) 0.80 (1.0% of price) | annualised 20d 13.6%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.15</summary>

```text
Fund type: Long Government
Yield: 4.8%
Credit quality: AA 100.0% | US government debt 99.6%
Three-year record: -0.8% a year | beta to the market 2.28
Cost and size: expense ratio 0.15% | net assets 49.06B
What it is made of: Bonds 99.6%, Cash 0.4%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.15</summary>

_Not available today._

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

<details><summary><b>Buying and selling by company insiders</b> — score -0.25</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.25</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 33.3% of open interest (2,649,441 contracts)
Change on the week: +2.3% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.25</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 109.70M | fund size: 8.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: macro supports a stronger dollar, technicals show bullish trend but overbought and low volume, positioning indicates slight net short, and flows show recent inflows. No clear policy surprise or decisive technical break.

**Main reasons it gave:**
- US dollar index up 0.93% on the week
- Treasury yields rose across the curve (10‑year +0.10% week)
- RSI 71.2 indicating overbought conditions
- CFTC positioning shows net short 1% of open interest, up 1.2% week‑over‑week
- Fund flows show 8% share‑count increase over the month

<details><summary><b>News</b> — score +0.00</summary>

- [BTCI: Why I'm Accumulating Through Bitcoin's Selloff (BATS:BTCI)](https://seekingalpha.com/article/4974573-btci-why-im-accumulating-through-bitcoins-selloff)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The bull case for NEOS Bitcoin High Income ETF: BTCI's 39% trailing yield and 47% YTD drop frame its risk, while easing pressures could aid recovery.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.97 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 29.60 (+1.3%), 50d 29.21 (+2.6%), 200d 28.23 (+6.2%); 50d above 200d
Momentum: RSI(14) 71.2 | MACD 0.242 vs signal 0.218 (histogram 0.024)
Returns: 1d -0.2% | 5d +0.9% | 1m +3.7% | 3m +6.7%
52-week range: 26.47 - 30.04 (now 98.2% of the way up)
Volatility: ATR(14) 0.12 (0.4% of price) | annualised 20d 5.6%
Volume: 0.09x the 20-day average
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
Three-year record: +5.7% a year | beta to the market -13.21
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
Share count change: 1 week: -1.1% (-5.20M) over 8d | 1 month: +8.0% (35.67M) over 30d
Shares outstanding: 16.07M | fund size: 481.76M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; macro unchanged, technicals ambiguous, slight bearish positioning, modest bullish analyst view limited to 12% of fund weight.

**Main reasons it gave:**
- US Treasury 10‑year yield up 0.10% on the week, no policy surprise
- VGK price 86.82 is 0.2% above 20‑day SMA, MACD line above signal, but volume 0.03× 20‑day average
- CFTC data: large speculators net long 2.2% of OI, down 2.2% week‑over‑week
- Analyst view: 83.8% buy rating, +25.6% price target, covering only 12% of fund weight

<details><summary><b>News</b> — score +0.00</summary>

- [VGK Mar 2027 70.000 put (VGK270319P00070000) interactive stock chart](https://uk.finance.yahoo.com/quote/VGK270319P00070000/chart/)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  Interactive chart for VGK Mar 2027 70.000 put (VGK270319P00070000) – analyse all of the data with a huge range of indicators.
- [Understanding Momentum Shifts in (VGK)](https://news.stocktradersdaily.com/news_release/98/Understanding_Momentum_Shifts_in_VGK_120326110601_1796357161.html)  
  <sub>Stock Traders Daily, 16 hours ago</sub>  
  Key findings for Vanguard Ftse Europe Etf (NYSE: VGK). Divergent Sentiment Readings Across Horizons Indicate Choppiness; A mid-channel oscillation pattern...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 86.82 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 86.67 (+0.2%), 50d 86.89 (-0.1%), 200d 87.76 (-1.1%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -0.426 vs signal -0.543 (histogram 0.118)
Returns: 1d +0.5% | 5d +1.1% | 1m -3.8% | 3m -5.4%
52-week range: 79.18 - 93.19 (now 54.6% of the way up)
Volatility: ATR(14) 1.09 (1.3% of price) | annualised 20d 20.6%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.6% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.15</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 2.2% of open interest (517,905 contracts)
Change on the week: -2.2% of open interest
Crowding: 80% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.15</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 282.09M | fund size: 24.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst coverage thin (22.6% of fund) with 100% buy rating and +58.4% price target
- CFTC net short 1.6% of open interest, decreasing by 1.6% points week over week
- Fund fundamentals moderate: P/E 13.83, 3-year annualized return 13.6%, expense ratio 0.06%
- Macro: US Treasury yields up modestly, dollar stronger, VIX lower; no major surprise data
- Technicals: price below 20d, 50d, 200d SMAs; RSI 46.3, MACD negative; volume 0.04x 20‑day average

<details><summary><b>News</b> — score +0.00</summary>

- [Understanding Momentum Shifts in (VWO)](https://news.stocktradersdaily.com/news_release/21/Understanding_Momentum_Shifts_in_VWO_120426021002_1796368202.html)  
  <sub>Stock Traders Daily, 13 hours ago</sub>  
  Price-action only: Vanguard Ftse Emerging Markets Etf (VWO) movements set the tone for institutional models. Understanding Momentum Shifts in (VWO)

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 54.42 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 54.65 (-0.4%), 50d 56.75 (-4.1%), 200d 58.05 (-6.3%); 50d below 200d
Momentum: RSI(14) 46.3 | MACD -0.594 vs signal -0.877 (histogram 0.283)
Returns: 1d -1.2% | 5d +0.6% | 1m -3.3% | 3m -11.4%
52-week range: 50.62 - 61.44 (now 35.1% of the way up)
Volatility: ATR(14) 1.09 (2.0% of price) | annualised 20d 34.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.15</summary>

```text
Fund type: Diversified Emerging Mkts
What it holds: P/E 13.83 | P/B 2.03 | P/S 1.69 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +13.6% a year | beta to the market 0.77
Cost and size: expense ratio 0.06% | net assets 153.57B
What it is made of: Stocks 95.4%, Cash 4.2%, Other 0.4%, Preferred 0.0%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 15.3%, Tencent Holdings Ltd 2.7%, Alibaba Group Holding Ltd Ordinary Shares 2.1%, MediaTek Inc 1.5%, China Construction Bank Corp Class H 1.0%
Sector mix: Technology 32.4%, Financial services 20.5%, Consumer cyclical 9.5%, Industrials 7.4%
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 22.6% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +58.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 1.42B | fund size: 77.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Treasury yields slide across the curve in response to the latest payrolls data](https://seekingalpha.com/news/4679528-treasury-yields-slide-across-the-curve-in-response-to-the-latest-payrolls-data)  
  <sub>Seeking Alpha, 38 minutes ago</sub>  
  U.S. Treasury yields moved lower Friday morning as investors reacted to November employment data. Learn more here.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.87 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 91.02 (-0.2%), 50d 90.56 (+0.3%), 200d 93.26 (-2.6%); 50d below 200d
Momentum: RSI(14) 48.6 | MACD -0.002 vs signal 0.089 (histogram -0.091)
Returns: 1d +0.5% | 5d -0.9% | 1m -0.9% | 3m -1.5%
52-week range: 88.92 - 97.99 (now 21.5% of the way up)
Volatility: ATR(14) 0.49 (0.5% of price) | annualised 20d 7.8%
Volume: 0.04x the 20-day average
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 146.00M | fund size: 13.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### India (INDA) · Sector or country — BEARISH, confidence 0.40

**Result:** ACCEPTED · 2 shares · submitted sell 2 INDA @ ~52.74, stop 53.93

**In the model's own words:**

> The fund faces a material macro catalyst (India's 50‑bp rate hike) that likely pressures equities, strong outflows indicating bearish investor sentiment, mixed technical signals with low volume near a 52‑week high, and a stronger dollar weighing on emerging‑market assets. Analyst coverage is bullish but outweighed by flow and macro factors.

**Main reasons it gave:**
- India central bank raised repo rate 50 bps to 6% (policy surprise, likely equity headwind)
- Fund outflows: -8.1% share count in 1 month (~$514M) indicating bearish investor sentiment
- Technicals: ETF near 52‑week high with low volume (0.06x 20‑day avg) and MACD below signal
- US dollar index up 0.93% on week, pressure on emerging market equities

<details><summary><b>News</b> — score -0.60</summary>

- [iShares MSCI India ETF (INDA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/INDA/)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  iShares MSCI India ETF (INDA) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday...
- [India surprises with 50-bp rate hike as inflation risks 'more entrenched'](https://seekingalpha.com/news/4679430-reserve-bank-of-india-rate-hike-inflation?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  India's central bank raises the repo rate 50 bps to 6% after October inflation breaches 6%, projecting it near or above that level for three quarters.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.60</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 52.74 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 52.19 (+1.0%), 50d 49.22 (+7.1%), 200d 49.07 (+7.5%); 50d above 200d
Momentum: RSI(14) 62.6 | MACD 1.033 vs signal 1.135 (histogram -0.102)
Returns: 1d +0.4% | 5d -0.1% | 1m +5.4% | 3m +5.7%
52-week range: 45.42 - 54.56 (now 80.0% of the way up)
Volatility: ATR(14) 0.60 (1.1% of price) | annualised 20d 14.6%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: India Equity
What it holds: P/E 22.83 | P/B 3.22 | P/S 2.69 | 3y earnings growth n/a
Yield: n/a
Three-year record: +4.7% a year | beta to the market 0.45
Cost and size: expense ratio 0.61% | net assets 7.60B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: HDFC Bank Ltd 7.0%, ICICI Bank Ltd 6.3%, Reliance Industries Ltd 5.6%, Bharti Airtel Ltd 4.2%, Infosys Ltd 2.5%
Sector mix: Financial services 31.1%, Consumer cyclical 12.2%, Industrials 9.7%, Technology 8.4%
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 25.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.45 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.2% above the current prices
Holdings read: HDFCBANK.NS, ICICIBANK.NS, RELIANCE.NS, BHARTIARTL.NS, INFY.NS
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.80</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.80</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.80</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.5% (-32.11M) over 8d | 1 month: -8.1% (-513.72M) over 30d
Shares outstanding: 110.73M | fund size: 5.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall call; no material macro surprise, flat fund flows, mixed technicals, and a modest bullish analyst view limited to ~38% of the fund.

**Main reasons it gave:**
- Weighted price target +23.6% above current price (analyst view covering 38.5% of fund)
- Fund flows flat (no net inflow/outflow) indicating neutral demand
- Technical indicators mixed: price above 20‑day SMA but below 50‑day SMA, RSI 53.8, MACD negative but histogram positive
- Macro backdrop unchanged: modest yield rises, VIX 19.9, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 113.81 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 109.98 (+3.5%), 50d 115.35 (-1.3%), 200d 121.98 (-6.7%); 50d below 200d
Momentum: RSI(14) 53.8 | MACD -1.003 vs signal -2.259 (histogram 1.256)
Returns: 1d -1.0% | 5d +5.1% | 1m +1.2% | 3m -9.9%
52-week range: 101.51 - 137.69 (now 34.0% of the way up)
Volatility: ATR(14) 2.69 (2.4% of price) | annualised 20d 38.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.72 | P/B 2.31 | P/S 2.31 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +28.7% a year | beta to the market 0.90
Cost and size: expense ratio 0.59% | net assets 773.35M
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Teva Pharmaceutical Industries Ltd 12.5%, Bank Leumi Le-Israel BM 8.8%, Bank Hapoalim BM 7.7%, Elbit Systems Ltd 5.4%, Tower Semiconductor Ltd 4.1%
Sector mix: Financial services 34.0%, Technology 17.4%, Healthcare 13.1%, Industrials 11.0%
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
Rolled up from the 5 largest holdings, 38.5% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 2.55M | fund size: 290.22M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral stance as no macro surprise, technical weakness, but modest bullish signals from analysts and fund flows.

**Main reasons it gave:**
- No macro surprise: yields up modestly (3‑month +0.06, 5‑year +0.13), VIX down 3.9% but still elevated at 19.9
- Technical: price below 20‑day SMA (42.29) and 50‑day SMA (43.28), RSI 44.9, low volume (0.03× 20‑day avg)
- Analyst view: 63.4% buy, 0% sell, weighted price target +10.9% above current price
- Fund flows: +25.4% net inflow over month (206 M), weekly outflow -3.2% (33.85 M) indicating mixed demand
- Fund basics: low P/E 11.26, 3‑year record +29.2%/yr, yield 3.6%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 41.63 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 42.29 (-1.6%), 50d 43.28 (-3.8%), 200d 40.96 (+1.6%); 50d above 200d
Momentum: RSI(14) 44.9 | MACD -0.592 vs signal -0.621 (histogram 0.029)
Returns: 1d +0.2% | 5d +1.5% | 1m -5.5% | 3m -7.7%
52-week range: 33.44 - 45.76 (now 66.5% of the way up)
Volatility: ATR(14) 0.79 (1.9% of price) | annualised 20d 31.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 11.26 | P/B 1.98 | P/S 1.33 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +29.2% a year | beta to the market 0.89
Cost and size: expense ratio 0.59% | net assets 1.27B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: PKO Bank Polski SA 14.1%, Orlen SA 9.9%, Allegro.EU SA Ordinary Shares 8.1%, Bank Polska Kasa Opieki SA 5.8%, Powszechny Zaklad Ubezpieczen SA 5.0%
Sector mix: Financial services 41.2%, Consumer cyclical 18.4%, Energy 10.4%, Basic materials 7.0%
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
Rolled up from the 5 largest holdings, 42.8% of the fund by weight
Ratings by weight: buy 63.4% | hold 36.6% | sell 0.0% (mean 2.16 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.9% above the current prices
Holdings read: PKO.WA, PKN.WA, ALE.WA, PEO.WA, PZU.WA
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
Share count change: 1 week: -3.2% (-33.85M) over 8d | 1 month: +25.4% (206.00M) over 30d
Shares outstanding: 24.41M | fund size: 1.02B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; analyst view is bearish, but fund flows are flat and fundamentals are solid, with no macro surprise.

**Main reasons it gave:**
- Analyst ratings: 44.1% sell, weighted price target -10.7% vs current price
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technicals: price above 20‑day SMA (28.32) but below 200‑day SMA (28.94); RSI 54.7, MACD negative
- Macro: Treasury yields up modestly, no policy surprise; VIX down to 19.92

<details><summary><b>News</b> — score +0.00</summary>

- [iShares MSCI Hong Kong ETF (EWH) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EWH?p=EWH&.tsrc=fin-srch)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 28.75 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 28.32 (+1.5%), 50d 28.65 (+0.4%), 200d 28.94 (-0.7%); 50d below 200d
Momentum: RSI(14) 54.7 | MACD -0.150 vs signal -0.279 (histogram 0.129)
Returns: 1d +0.2% | 5d +3.1% | 1m -3.7% | 3m -4.9%
52-week range: 25.58 - 30.43 (now 65.4% of the way up)
Volatility: ATR(14) 0.39 (1.4% of price) | annualised 20d 20.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 20.12 | P/B 2.82 | P/S 3.29 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: +11.6% a year | beta to the market 0.96
Cost and size: expense ratio 0.50% | net assets 1.22B
What it is made of: Stocks 99.4%, Cash 0.6%
Largest holdings: Commonwealth Bank of Australia 14.0%, BHP Group Ltd 13.9%, Westpac Banking Corp 6.1%, ANZ Group Holdings Ltd 5.8%, National Australia Bank Ltd 5.7%
Sector mix: Financial services 43.6%, Basic materials 23.0%, Consumer cyclical 6.8%, Healthcare 6.1%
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

<details><summary><b>What analysts and big funds say</b> — score -0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score -0.40</summary>

```text
Rolled up from the 5 largest holdings, 45.5% of the fund by weight
Ratings by weight: buy 0.0% | hold 55.9% | sell 44.1% (mean 3.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -10.7% above the current prices
Holdings read: CBA.AX, BHP.AX, WBC.AX, ANZ.AX, NAB.AX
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 63.60M | fund size: 1.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no material macro surprise, no decisive technical break, and flat fund flows. Analyst view is positive but limited to ~30% of holdings; fundamentals are solid but not compelling enough to shift direction.

**Main reasons it gave:**
- Analyst coverage: 100% buy on top holdings (30.8% weight) with +4.5% price target
- Fund flows flat: 0% share count change over 1 week and 1 month
- Technical: price above 20‑day, 50‑day, 200‑day SMAs, bullish MACD cross, but volume 0.01× 20‑day average
- Macro: yields rose modestly, no policy surprise; VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.67 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 51.40 (+0.5%), 50d 51.18 (+0.9%), 200d 51.38 (+0.6%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD -0.107 vs signal -0.185 (histogram 0.078)
Returns: 1d +0.4% | 5d +0.9% | 1m -4.4% | 3m -2.8%
52-week range: 46.79 - 54.72 (now 61.5% of the way up)
Volatility: ATR(14) 0.74 (1.4% of price) | annualised 20d 24.1%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 16.08 | P/B 2.82 | P/S 2.95 | 3y earnings growth n/a
Yield: 3.5%
Three-year record: +15.5% a year | beta to the market 1.10
Cost and size: expense ratio 0.51% | net assets 1.43B
What it is made of: Stocks 99.3%, Cash 0.7%
Largest holdings: Spotify Technology SA 12.5%, Investor AB Class B 9.7%, Volvo AB Class B 6.8%, Atlas Copco AB Class A 6.4%, Assa Abloy AB Class B 5.1%
Sector mix: Industrials 44.2%, Financial services 24.9%, Communication services 15.3%, Technology 6.8%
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
Rolled up from the 4 largest holdings, 30.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.92 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.5% above the current prices
Holdings read: SPOT, VOLV-B.ST, ATCO-A.ST, ASSA-B.ST
Recent rating changes among them:
  - SPOT: 2026-10-23 Morgan Stanley: main, Overweight -> Overweight
  - ASSA-B.ST: 2015-12-09 Barclays: main, ? -> Equal-Weight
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 7.65M | fund size: 395.28M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, technicals not decisive, flat fund flows, fundamentals stable, while analysts are bullish but not enough to outweigh other factors.

**Main reasons it gave:**
- Analyst coverage: 72.5% buy, weighted price target +20.2% above current price
- Technical trend: price below 20‑day, 50‑day, 200‑day SMAs; RSI 46.2; low volume
- Fund flows: flat over week and month, no net creations or redemptions
- Macro: modest rise in US yields, stronger dollar, no surprise data

<details><summary><b>News</b> — score +0.00</summary>

- [iShares MSCI Hong Kong ETF (EWH) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EWH?p=EWH&.tsrc=fin-srch)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 40.72 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 41.19 (-1.1%), 50d 41.42 (-1.7%), 200d 41.98 (-3.0%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -0.411 vs signal -0.394 (histogram -0.017)
Returns: 1d +0.4% | 5d +0.5% | 1m -6.4% | 3m -7.2%
52-week range: 38.08 - 44.59 (now 40.6% of the way up)
Volatility: ATR(14) 0.60 (1.5% of price) | annualised 20d 23.9%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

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
Rolled up from the 5 largest holdings, 43.8% of the fund by weight
Ratings by weight: buy 72.5% | hold 27.5% | sell 0.0% (mean 2.05 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 79.50M | fund size: 3.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, flat fund flows, modestly bullish analyst coverage, slight technical weakness, and moderate fundamentals lead to a neutral stance.

**Main reasons it gave:**
- Analyst view: 91.6% buy rating covering 54.1% of fund
- Fund flows: flat share count change (0% over 1 week and 1 month)
- Technical trend: price below 20‑day, 50‑day and 200‑day SMAs, RSI 46.8
- Macro: normal upward‑sloping yield curve, no rate surprise
- Fundamentals: moderate valuations (P/E 13.37) and strong 3‑year record (+23.5% per year)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 55.77 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 56.46 (-1.2%), 50d 56.70 (-1.6%), 200d 58.23 (-4.2%); 50d below 200d
Momentum: RSI(14) 46.8 | MACD -0.426 vs signal -0.458 (histogram 0.032)
Returns: 1d +0.1% | 5d -0.1% | 1m -5.0% | 3m -9.8%
52-week range: 50.70 - 63.35 (now 40.1% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 26.8%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.37 | P/B 1.71 | P/S 1.43 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +23.5% a year | beta to the market 0.89
Cost and size: expense ratio 0.50% | net assets 1.04B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: UniCredit SpA 19.6%, Intesa Sanpaolo 13.4%, Enel SpA 12.2%, Generali 4.5%, Eni SpA 4.4%
Sector mix: Financial services 53.2%, Utilities 18.7%, Industrials 12.0%, Consumer cyclical 7.6%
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
Rolled up from the 5 largest holdings, 54.1% of the fund by weight
Ratings by weight: buy 91.6% | hold 8.4% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.6% above the current prices
Holdings read: UCG.MI, ISP.MI, ENEL.MI, G.MI, ENI.MI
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 8.55M | fund size: 476.83M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fund flows flat: 0% share count change over 1 week and 1 month
- Macro data unchanged: inflation 3.7% and unemployment 4.0% in line with expectations
- Technicals mixed: price above 50‑day SMA (+2%) but MACD below signal and volume 0.04× 20‑day average
- Analyst consensus modestly bullish: weighted price target +1% above current price

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.89 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 63.97 (-0.1%), 50d 62.66 (+2.0%), 200d 62.01 (+3.0%); 50d above 200d
Momentum: RSI(14) 52.2 | MACD 0.093 vs signal 0.175 (histogram -0.082)
Returns: 1d +0.3% | 5d -0.2% | 1m -4.0% | 3m +1.2%
52-week range: 56.31 - 66.56 (now 74.0% of the way up)
Volatility: ATR(14) 0.76 (1.2% of price) | annualised 20d 15.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 26.89 | P/B 4.56 | P/S 2.95 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +13.9% a year | beta to the market 0.79
Cost and size: expense ratio 0.50% | net assets 3.13B
What it is made of: Stocks 99.1%, Cash 0.9%
Largest holdings: Roche Holding AG Ordinary Shares new 14.9%, Novartis AG Registered Shares 12.1%, Nestle SA 11.6%, UBS Group AG Registered Shares 5.5%, Zurich Insurance Group AG 4.5%
Sector mix: Healthcare 39.5%, Financial services 18.6%, Consumer defensive 13.7%, Industrials 11.5%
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
Rolled up from the 5 largest holdings, 48.7% of the fund by weight
Ratings by weight: buy 65.9% | hold 34.1% | sell 0.0% (mean 2.47 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +1.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 28.62M | fund size: 1.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals show no decisive break, fund flows flat, analyst view bullish but limited coverage

**Main reasons it gave:**
- No macro surprise: yields up modestly, no policy shift
- Technical indicators: price below 20‑day, 50‑day, 200‑day SMAs, low volume
- Fund flows flat: no net creations or redemptions
- Analyst view bullish but only covers 41.6% of fund

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 61.68 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 62.27 (-0.9%), 50d 64.40 (-4.2%), 200d 65.09 (-5.2%); 50d below 200d
Momentum: RSI(14) 45.4 | MACD -1.019 vs signal -1.162 (histogram 0.143)
Returns: 1d +0.0% | 5d +1.2% | 1m -5.8% | 3m -10.8%
52-week range: 55.33 - 71.61 (now 39.0% of the way up)
Volatility: ATR(14) 1.09 (1.8% of price) | annualised 20d 30.8%
Volume: 0.00x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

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
Rolled up from the 5 largest holdings, 41.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.63 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +53.9% above the current prices
Holdings read: ASML.AS, INGA.AS, PRX.AS, AD.AS, ASM.AS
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 5.55M | fund size: 342.32M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, flat fund flows, mixed technicals, and analyst coverage limited to 39% of the fund keep the overall view neutral.

**Main reasons it gave:**
- Flat fund flows (0% share count change) indicating no net demand shift
- US Treasury yields rose modestly (10‑yr +0.10% on week) and dollar index up (+0.93% on week)
- Technical: price below 20‑day SMA (90.20), low volume (0.08× 20‑day avg), RSI 46.4 (neutral)
- Analyst view bullish (+55% price target) but covers only 39% of fund
- Fund heavily weighted to technology (74%) which is sensitive to higher rates

<details><summary><b>News</b> — score +0.00</summary>

- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://www.tradingview.com/news/stocktwits:0353c50bc094b:0-passport-portfolio-wall-street-weathers-nvidia-fallout-this-week-as-korean-stocks-lead-asian-peers-amid-ai-frenzy/)  
  <sub>TradingView, 8 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...
- [iShs DL Co.Bd In.Ra.Hgd U.ETF R (IS3F.DU) performance history](https://uk.finance.yahoo.com/quote/IS3F.DU/performance/)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Current and historical performance for iShs DL Co.Bd In.Ra.Hgd U.ETF R on Yahoo Finance.
- [X Nifty 50 Swap ETF 1C (XNI.PA) Seasonal returns chart](https://www.google.com/goto?url=CAEScgHEIkXXM1vEfg6pbcORaqICqGNZyQKy4ae-a59wT9gjG4jcZ-cEHlkZ0slaIB85aWdC5R0llQLSNlotuSN_w1S0bD8HuNiyMt3-uHvIaE7kmXAemYLBcTPKVy406zPf4hgqxSE1Zn_0fZfvlJyHEC-aPw&gsessionid=YV3BsjpdwfvqDdZCaNxf8VlieTJY5OE4h0ztMY77RGOGCIuP76-mJw)  
  <sub>Yahoo Finance Australia, 22 hours ago</sub>  
  Seasonality data is currently unavailable for XNI.PA. Related tickers. FITE State Street SPDR S&P Kensho Future Security ETF. 116.61 +5.89%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 89.85 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 90.20 (-0.4%), 50d 101.32 (-11.3%), 200d 95.86 (-6.3%); 50d above 200d
Momentum: RSI(14) 46.4 | MACD -2.841 vs signal -4.085 (histogram 1.243)
Returns: 1d -4.2% | 5d +3.6% | 1m -7.5% | 3m -19.9%
52-week range: 60.03 - 118.00 (now 51.4% of the way up)
Volatility: ATR(14) 4.91 (5.5% of price) | annualised 20d 98.7%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Greater China Region
What it holds: P/E 21.61 | P/B 3.56 | P/S 2.02 | 3y earnings growth n/a
Yield: 1.1%
Three-year record: +31.3% a year | beta to the market 1.42
Cost and size: expense ratio 0.59% | net assets 8.70B
What it is made of: Stocks 99.3%, Cash 0.7%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 23.0%, MediaTek Inc 6.9%, Hon Hai Precision Industry Co Ltd 3.5%, Delta Electronics Inc 2.9%, ASE Technology Holding Co Ltd 2.8%
Sector mix: Technology 74.0%, Financial services 15.3%, Industrials 3.0%, Consumer cyclical 2.0%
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
Rolled up from the 5 largest holdings, 39.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.33 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +55.0% above the current prices
Holdings read: 2330.TW, 2454.TW, 2317.TW, 2308.TW, 3711.TW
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 85.00M | fund size: 7.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, flat fund flows, modestly bullish technicals with low volume, and a positive analyst view that is not enough to outweigh the neutral macro backdrop.

**Main reasons it gave:**
- Flat fund flows: 0% share count change over 1 week and 1 month
- No macro surprise: Treasury yields rose modestly, inflation 3.7% in line with expectations
- Technicals modestly bullish but low volume: price above 20d/50d/200d SMAs (+1.5% to +1.9%) with volume 0.04x 20‑day average
- Analyst view positive: 100% buy rating, weighted price target +14.3% above current price

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 47.80 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 46.91 (+1.9%), 50d 47.07 (+1.5%), 200d 47.06 (+1.6%); 50d above 200d
Momentum: RSI(14) 56.9 | MACD -0.052 vs signal -0.218 (histogram 0.166)
Returns: 1d +0.9% | 5d +2.1% | 1m -2.3% | 3m -1.6%
52-week range: 42.73 - 49.39 (now 76.2% of the way up)
Volatility: ATR(14) 0.63 (1.3% of price) | annualised 20d 19.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 12.97 | P/B 2.27 | P/S 1.45 | 3y earnings growth n/a
Yield: 3.2%
Three-year record: +17.5% a year | beta to the market 0.68
Cost and size: expense ratio 0.50% | net assets 3.60B
What it is made of: Stocks 98.2%, Other 1.1%, Cash 0.6%
Largest holdings: HSBC Holdings PLC 9.2%, Shell PLC 9.0%, AstraZeneca PLC 8.9%, Rolls-Royce Holdings PLC 4.7%, Unilever PLC 4.6%
Sector mix: Financial services 23.3%, Consumer defensive 15.5%, Healthcare 14.2%, Industrials 13.7%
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
Rolled up from the 5 largest holdings, 36.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.3% above the current prices
Holdings read: HSBA.L, SHEL.L, AZN.L, RR.L, ULVR.L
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 67.80M | fund size: 3.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall due to lack of macro surprise, weak technicals, flat fund flows, and modest fundamentals despite bullish analyst coverage.

**Main reasons it gave:**
- Technicals: price below 20d, 50d, 200d SMAs and negative momentum (RSI 43.5, MACD negative)
- Macro: no surprise in rates or data; yields modestly higher, normal upward sloping curve
- Fund flows flat, indicating no net demand or supply pressure
- Analyst view: 100% buy rating on 46.3% of holdings with weighted price target +13.9% above current

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 73.05 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 74.73 (-2.2%), 50d 74.12 (-1.4%), 200d 75.81 (-3.6%); 50d below 200d
Momentum: RSI(14) 43.5 | MACD -0.527 vs signal -0.370 (histogram -0.157)
Returns: 1d +0.0% | 5d -1.0% | 1m -4.3% | 3m -4.7%
52-week range: 67.45 - 81.23 (now 40.6% of the way up)
Volatility: ATR(14) 1.44 (2.0% of price) | annualised 20d 21.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 12.78 | P/B 2.06 | P/S 1.63 | 3y earnings growth n/a
Yield: 3.4%
Three-year record: +9.0% a year | beta to the market 0.86
Cost and size: expense ratio 0.50% | net assets 1.52B
What it is made of: Stocks 99.7%, Cash 0.3%
Largest holdings: Grupo Mexico SAB de CV Class B 13.0%, Grupo Financiero Banorte SAB de CV Class O 11.2%, Fomento Economico Mexicano SAB de CV Units Cons. Of 1 Shs-B- And 4 Shs-D- 9.3%, America Movil SAB de CV Ordinary Shares - Class B 8.1%, Cemex SAB de CV Cert Part Ord Repr 2 Shs-A- & 1 Shs-B- 4.7%
Sector mix: Consumer defensive 26.1%, Basic materials 22.5%, Financial services 18.1%, Industrials 13.6%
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
Rolled up from the 5 largest holdings, 46.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 18.90M | fund size: 1.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, flat fund flows, neutral analyst view, mixed technicals.

**Main reasons it gave:**
- Flat fund flows: 0.0% share count change over 1 week and 1 month
- Analyst view neutral: no ratings or price targets for top holdings
- Technical momentum mixed: price down 4.9% today, RSI 51.5 (neutral), MACD histogram positive but volume only 0.24x 20‑day average
- Macro backdrop stable: Treasury yields rose modestly, no policy surprise, VIX down 3.9 points but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [Why is iShares MSCI South Korea ETF stock sliding today?](https://www.investing.com/news/stock-market-news/why-is-ishares-msci-south-korea-etf-stock-sliding-today-93CH-5067184)  
  <sub>Investing.com, 2 hours ago</sub>  
  Investing.com -- The iShares MSCI South Korea ETF fell 5.0% in pre-open trading after a Wall Street Journal report published late Thursday revealed that...
- [EWY: An Appealing Alternative For A Semiconductor Recovery (NYSEARCA:EWY)](https://seekingalpha.com/article/4974594-ewy-an-appealing-alternative-for-semiconductor-recovery?source=generic_rss)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  The iShares MSCI South Korea ETF offers an AI infrastructure play, with 46% in Samsung Electronics and SK Hynix. EWY is slightly more appealing than SOXX...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 147.63 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 139.85 (+5.6%), 50d 155.66 (-5.2%), 200d 164.85 (-10.4%); 50d below 200d
Momentum: RSI(14) 51.5 | MACD -1.763 vs signal -4.825 (histogram 3.062)
Returns: 1d -4.9% | 5d +8.7% | 1m -3.0% | 3m -21.8%
52-week range: 88.58 - 219.20 (now 45.2% of the way up)
Volatility: ATR(14) 7.44 (5.0% of price) | annualised 20d 73.3%
Volume: 0.24x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Focused Region
What it holds: P/E 6.77 | P/B 1.40 | P/S 1.14 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +36.0% a year | beta to the market 2.70
Cost and size: expense ratio 0.59% | net assets 21.19B
What it is made of: Stocks 98.4%, Cash 1.6%
Largest holdings: SK hynix Inc 22.8%, Samsung Electronics Co Ltd 21.1%, SK Square 2.8%, KB Financial Group Inc 2.2%, Samsung Electro-Mechanics Co Ltd 2.2%
Sector mix: Technology 49.7%, Industrials 16.2%, Financial services 15.4%, Consumer cyclical 5.1%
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
Rolled up from the 5 largest holdings, 51.0% of the fund by weight
Ratings by weight: buy n/a | hold n/a | sell n/a (mean n/a on a 1=strong buy to 5=strong sell scale)
Weighted price target: n/a above the current prices
Holdings read: 000660.KQ, 005930.KQ, 402340.KQ, 105560.KQ, 009150.KQ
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 75.60M | fund size: 11.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bullish analyst view (+27.8% price target) is offset by weak technicals (price below 20‑, 50‑, 200‑day SMAs, RSI 48, MACD negative), flat fund flows (0% change) indicating no net demand, and macro backdrop of rising yields and a stronger dollar with no policy surprise. No decisive catalyst justifies a directional tilt.

**Main reasons it gave:**
- Analyst ratings: 78.5% buy, weighted price target +27.8% (covers 44.6% of fund)
- Technical trend: price below 20‑day, 50‑day, 200‑day SMAs; RSI 48, MACD negative
- Fund flows: flat share count (0% change) indicating no net demand
- Macro: yields up (10‑yr +0.10% week) and dollar index up (+0.93% week) with no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Africa Index ETF (AFK) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/AFK/)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest VanEck Africa Index ETF (AFK) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 61.54 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 62.16 (-1.0%), 50d 63.29 (-2.8%), 200d 67.03 (-8.2%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -1.023 vs signal -1.213 (histogram 0.190)
Returns: 1d +0.5% | 5d +0.6% | 1m -6.1% | 3m -14.1%
52-week range: 56.26 - 81.60 (now 20.8% of the way up)
Volatility: ATR(14) 1.54 (2.5% of price) | annualised 20d 38.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Focused Region
What it holds: P/E 10.24 | P/B 2.01 | P/S 1.67 | 3y earnings growth n/a
Yield: 8.3%
Three-year record: +20.9% a year | beta to the market 1.15
Cost and size: expense ratio 0.59% | net assets 437.24M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Anglogold Ashanti PLC 12.2%, Gold Fields Ltd 9.6%, Naspers Ltd Class N 8.1%, Firstrand Ltd 7.8%, MTN Group Ltd 6.8%
Sector mix: Basic materials 38.6%, Financial services 34.1%, Consumer cyclical 11.3%, Communication services 9.2%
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
Rolled up from the 5 largest holdings, 44.6% of the fund by weight
Ratings by weight: buy 78.5% | hold 21.5% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +27.8% above the current prices
Holdings read: AU, GFI.JO, NPN.JO, FSR.JO, MTN.JO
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 7.90M | fund size: 486.17M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows mixed signals: analyst coverage (43.2% of holdings) is uniformly bullish with a +17.1% price target, but recent fund flows indicate a ~10% share count decline over the past week, suggesting outflows. Technicals show the price below the 200‑day SMA and a 50‑day SMA still under the 200‑day SMA, indicating a long‑term downtrend, while macro data (rising Treasury yields and a stronger dollar) pressure gold prices despite a short‑term gold rally. Overall, the bullish analyst view is offset by bearish flow and technical trends, leading to a neutral stance.

**Main reasons it gave:**
- Fund flows show ~10% share count decline over 1 week, indicating outflows
- Analyst coverage of 43.2% of fund is all buy with +17.1% price target
- Gold rally and safe‑haven demand supporting miners ETF
- Technicals: price below 200‑day SMA and 50‑day SMA below 200‑day SMA, indicating long‑term downtrend
- Macro: rising Treasury yields and stronger dollar pressure gold prices

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Gold Miners ETF (GDX) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/GDX/)  
  <sub>Yahoo Finance Singapore, 16 hours ago</sub>  
  VanEck Gold Miners ETF (GDX) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 p.m. to 4 a.m. ET, Sunday...
- [Miners Shine: Gold Equities Rally Lifts the VanEck Gold Miners ETF (ASX:GDX)](https://kalkinemedia.com/au/stocks/etf/miners-shine-gold-equities-rally-lifts-the-vaneck-gold-miners-etf-asxgdx)  
  <sub>Kalkine Media, 9 hours ago</sub>  
  Gold miners led the ASX on Friday. We look at what the rally means for the GDX ETF, its holdings and operating leverage.
- [Options Whale Alert: $154K Bearish Long Put Opened on $GDXJ](https://www.google.com/goto?url=CAESoAEBxCJF1-RQBlGt4W_zMlMaEiOl0SxgcdySeeY2SLMepFv3rly3LCrcq3EFwWFJ4vuvf2BbTxcAHo9xaETOruvA5OeQYjIFgQd6G5LJ19ZGWf-Hm-4OAqC3A6-l2J-4ha6086139sS87foAUIBzxzniBgFYaEVqDFhTyIdsqinbhN7khl14WY_4kKZ4sVVAyhoGEP8CpE4cTQ_X0VWzY4-D&gsessionid=TEUNVGe1t9DWsr3lxryb6-jc3kd6uc8AiiIOUBuB9CNRKAPkX30svg)  
  <sub>Moomoo, 15 hours ago</sub>  
  VanEckJunior Gold Miners ETF(GDXJ.US)$ closed up 1.90% at $97.63. A trader bought 423 May 21, 2027 $75.00 puts to open a Long Put.
- [ISM services PMI rises to 55.8% in November as new orders index hits highest since 2021](https://www.google.com/goto?url=CAESfQHEIkXXazRH_DXi8UNWQCnD2M0FL4oV5EwR2izl2OIzv7R5zF72f0DTVb4lMyEZke-rCuOE6PI-FK6HbQrjacKBJ1YhL7sX7g6Av2zzq0FQ0Hqrsx2PkAJXQ0NBrhnLVAI4niFFYUF3_8a9y1gQRA7ra-Hu-kjah2TRUZRi&gsessionid=TEUNVGe1t9DWsr3lxryb6-jc3kd6uc8AiiIOUBuB9CNRKAPkX30svg)  
  <sub>Mugglehead Investment Magazine, 19 hours ago</sub>  
  Services employment contracted for the first time in three months, and the Labor Department said weekly jobless claims fell to 181,000.
- [Gold rallies as cryptocurrencies slump, oil prices slide (GLD:NYSEARCA)](https://www.google.com/goto?url=CAESmQEBxCJF16WLBE1d4kDop0dpND5eSPOeHWnevugVYeW1Bn1KVhifLNXQ5tOANpcCHkYT9EP6Yb6jSPY03Jc4MpKb3SE676OscZPR947Ekn4B_gIApDUNNd-aTwL51I417JA2hYAmHuXX_xdzBovG-1_L02RmPpZtxqJ4T54st97LAetd13Z4CD7g4CC8qTRelpZg2twJV0iaZ8k&gsessionid=TEUNVGe1t9DWsr3lxryb6-jc3kd6uc8AiiIOUBuB9CNRKAPkX30svg)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold futures jumped, extending earlier gains as a slump in cryptocurrencies sparked safe-haven flows into bullion and lower oil prices eased some concerns...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 81.64 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 79.18 (+3.1%), 50d 82.83 (-1.4%), 200d 87.95 (-7.2%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD -1.210 vs signal -2.178 (histogram 0.968)
Returns: 1d +0.7% | 5d +3.1% | 1m -3.5% | 3m -17.8%
52-week range: 68.40 - 115.84 (now 27.9% of the way up)
Volatility: ATR(14) 3.41 (4.2% of price) | annualised 20d 60.5%
Volume: 0.21x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

```text
Fund type: Equity Precious Metals
What it holds: P/E 12.30 | P/B 2.75 | P/S 4.06 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +37.3% a year | beta to the market 0.94
Cost and size: expense ratio 0.51% | net assets 24.55B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Agnico Eagle Mines Ltd 11.6%, Newmont Corp 11.4%, Barrick Mining Corp 7.9%, Franco-Nevada Corp 6.2%, Wheaton Precious Metals Corp 6.0%
Sector mix: Basic materials 100.0%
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 43.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.1% above the current prices
Holdings read: AEM.TO, NEM, ABX.TO, FNV.TO, WPM.TO
Recent rating changes among them:
  - AEM.TO: 2026-11-02 Freedom Broker: up, Hold -> Buy
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - ABX.TO: 2026-11-10 JP Morgan: main, Overweight -> Overweight
  - FNV.TO: 2026-11-12 HC Wainwright & Co.: reit, Buy -> Buy
  - WPM.TO: 2026-10-08 UBS: main, Buy -> Buy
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
Share count change: 1 week: -10.0% (-2.71B) over 8d | 1 month: -9.7% (-2.64B) over 30d
Shares outstanding: 299.93M | fund size: 24.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, technicals lack decisive break, flat fund flows, and bullish analyst view limited to ~43% of holdings.

**Main reasons it gave:**
- Fund flows flat (0% change in share count over 1 week and 1 month)
- Technicals: price above 20‑day SMA (+3.3%) but below 50‑day SMA (‑2.1%), low volume (0.06× 20‑day avg)
- Macro: yields up modestly, VIX down to 19.9 but still elevated, no policy surprise
- Analyst view: 100% buy rating, +30.6% price target for top holdings (42.9% weight) but limited coverage

<details><summary><b>News</b> — score +0.00</summary>

- [iShares Semiconductor ETF (SOXX) stock price, news, quote and history](https://au.finance.yahoo.com/quote/SOXX/)  
  <sub>Yahoo Finance Australia, 9 hours ago</sub>  
  Find the latest iShares Semiconductor ETF (SOXX) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [As the Stock Market Heads Towards Overbought, Let’s Review the Indicators](https://pro.thestreet.com/trade-ideas/as-the-stock-market-heads-towards-overbought-lets-review-the-indicators)  
  <sub>RealMoney Pro, 15 hours ago</sub>  
  Here's what I'm watching to see if the stock market will tread water or give back some of its gains.
- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXdkNl1Q4pA_GGI_oAz8ri0zqs7lNw5UcYe3H2lmz98A0u9ToUMWB06Yt3MYjmYlELxnTwn07baO-lRxkU6qd-ztqndCDwwINIfzfhpQpNmoUzFwPvWvQG8GWJYfgL&gsessionid=WUafv-Etozf7KmSKofqIJnXiao4pfPy12H1gp-DJ03woWOPOQzSFHg)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest Invesco S&P 500 Equal Weight ETF (RSP) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 101.85 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 98.56 (+3.3%), 50d 104.07 (-2.1%), 200d 95.14 (+7.1%); 50d above 200d
Momentum: RSI(14) 53.6 | MACD -1.000 vs signal -1.958 (histogram 0.958)
Returns: 1d -0.4% | 5d +4.4% | 1m -1.7% | 3m -2.6%
52-week range: 74.67 - 112.67 (now 71.5% of the way up)
Volatility: ATR(14) 3.00 (2.9% of price) | annualised 20d 32.6%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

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
Rolled up from the 5 largest holdings, 42.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +30.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 12.50M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; bullish analyst view and technicals are offset by flat fund flows, low volume, and no macro surprise.

**Main reasons it gave:**
- Analyst view: 100% buy rating, weighted price target +18.7% above current price
- Technicals: price above 20‑, 50‑, 200‑day SMAs; MACD positive; volume 0.06× 20‑day average
- Macro: yields rose modestly (3‑month +0.06%, 5‑year +0.13%, 10‑year +0.10%); no policy surprise; VIX down 3.9 points to 19.92
- Fund flows: share count unchanged (0% change) over 1 week and 1 month

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 84.39 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 82.65 (+2.1%), 50d 81.37 (+3.7%), 200d 82.13 (+2.7%); 50d below 200d
Momentum: RSI(14) 58.6 | MACD 0.525 vs signal 0.269 (histogram 0.256)
Returns: 1d -0.0% | 5d +2.2% | 1m -0.7% | 3m +0.3%
52-week range: 72.18 - 90.01 (now 68.5% of the way up)
Volatility: ATR(14) 1.57 (1.9% of price) | annualised 20d 23.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Industrials
What it holds: P/E 22.16 | P/B 3.99 | P/S 1.36 | 3y earnings growth n/a
Yield: 0.9%
Three-year record: +11.4% a year | beta to the market 1.13
Cost and size: expense ratio 0.37% | net assets 2.00B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Union Pacific Corp 18.3%, Uber Technologies Inc 13.8%, CSX Corp 9.8%, United Parcel Service Inc Class B 5.1%, Delta Air Lines Inc 4.7%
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 51.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.76 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.7% above the current prices
Holdings read: UNP, UBER, CSX, UPS, DAL
Recent rating changes among them:
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
  - UBER: 2026-11-06 UBS: main, Buy -> Buy
  - CSX: 2026-10-27 Susquehanna: main, Positive -> Positive
  - UPS: 2026-10-28 UBS: main, Buy -> Buy
  - DAL: 2026-10-12 UBS: main, Buy -> Buy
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
Share count change: 1 week: +0.0% (0.00) over 16d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 2.80M | fund size: 236.28M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no macro surprise, no decisive technical break, and mixed bullish (flows, analyst view) vs bearish (technical momentum) factors.

**Main reasons it gave:**
- Fund flows: +15.7% share count increase over 1 month (534M shares)
- Technical momentum: RSI 32.6 (oversold) and price below 20d, 50d, 200d SMAs
- Analyst coverage thin: only 5.9% of fund, rating 100% buy with +22.8% price target
- Macro: No rate or data surprise; yields up modestly, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 67.13 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 70.42 (-4.7%), 50d 70.72 (-5.1%), 200d 71.07 (-5.5%); 50d below 200d
Momentum: RSI(14) 32.6 | MACD -1.059 vs signal -0.685 (histogram -0.375)
Returns: 1d +0.2% | 5d -4.6% | 1m -9.4% | 3m -10.8%
52-week range: 62.62 - 77.93 (now 29.5% of the way up)
Volatility: ATR(14) 1.37 (2.0% of price) | annualised 20d 16.8%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Financial
What it holds: P/E 11.75 | P/B 1.22 | P/S 3.48 | 3y earnings growth n/a
Yield: 2.3%
Three-year record: +16.1% a year | beta to the market 0.90
Cost and size: expense ratio 0.35% | net assets 4.01B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Valley National Bancorp 1.2%, United Community Banks Inc 1.2%, Eastern Bankshares Inc Ordinary Shares 1.2%, Glacier Bancorp Inc 1.2%, Bank OZK 1.2%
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

```text
Rolled up from the 5 largest holdings, 5.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.8% above the current prices
Holdings read: VLY, UCB, EBC, GBCI, OZK
Recent rating changes among them:
  - VLY: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - UCB: 2026-10-21 Stephens & Co.: main, Overweight -> Overweight
  - EBC: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - GBCI: 2026-10-26 Piper Sandler: main, Overweight -> Overweight
  - OZK: 2026-10-30 Keefe, Bruyette & Woods: main, Market Perform -> Market Perform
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
Share count change: 1 week: +2.0% (75.20M) over 8d | 1 month: +15.7% (534.08M) over 30d
Shares outstanding: 58.54M | fund size: 3.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bullish analyst coverage (+16.9% price target) is offset by significant outflows and modest technical weakness; macro data shows no surprise catalyst.

**Main reasons it gave:**
- Analyst view: 100% buy rating and +16.9% price target for top holdings covering 46.1% of the fund
- Fund flows: net outflows of -8.8% over the past month (share count down 8.8%)
- Technicals: price above 20‑day and 50‑day SMAs but below 200‑day SMA, low volume, moderate momentum
- Macro: no surprise data; yields rose modestly, dollar up, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [Invesco MSCI Saudi Arabia ETF (MSAP.L) Seasonal returns chart](https://uk.finance.yahoo.com/quote/MSAP.L/seasonality/)  
  <sub>Yahoo Finance UK, 19 hours ago</sub>  
  Invesco MSCI Saudi Arabia ETF (MSAP.L) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [XASB ETF Holdings List — LSE:XASB](https://www.tradingview.com/symbols/LSE-XASB/holdings/)  
  <sub>TradingView, 23 hours ago</sub>  
  Explore Xtrackers II SICAV - Xtrackers II Salam USD Global Aggregate Sukuk UCITS ETF -1D- Distribution holdings with weight, market value, and other helpful...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 35.65 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 35.47 (+0.5%), 50d 35.40 (+0.7%), 200d 37.50 (-4.9%); 50d below 200d
Momentum: RSI(14) 55.0 | MACD 0.043 vs signal -0.030 (histogram 0.072)
Returns: 1d -0.4% | 5d +2.1% | 1m +1.5% | 3m -7.4%
52-week range: 33.69 - 40.63 (now 28.2% of the way up)
Volatility: ATR(14) 0.32 (0.9% of price) | annualised 20d 11.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 13.75 | P/B 1.80 | P/S 2.80 | 3y earnings growth n/a
Yield: 2.9%
Three-year record: -0.5% a year | beta to the market 0.11
Cost and size: expense ratio 0.75% | net assets 558.30M
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Al Rajhi Bank 14.8%, Saudi Arabian Oil Co 13.2%, Saudi National Bank 9.0%, Saudi Arabian Mining Co 4.6%, Saudi Telecom Co 4.5%
Sector mix: Financial services 42.9%, Energy 13.7%, Basic materials 13.5%, Communication services 7.1%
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

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 5 largest holdings, 46.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.9% above the current prices
Holdings read: 1120.SR, 2222.SR, 1180.SR, 1211.SR, 7010.SR
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.55</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.55</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.55</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.3% (-13.19M) over 8d | 1 month: -8.8% (-53.51M) over 30d
Shares outstanding: 15.60M | fund size: 556.19M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; bullish analyst view limited to 32% of holdings, but net outflows and technical weakness offset it.

**Main reasons it gave:**
- Analyst coverage of top holdings all buy with +76.8% price target (32% weight)
- Fund flows show net outflows of -2.6% in a week and -4.7% in a month
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs; RSI 36.6 (oversold)
- Macro: US Treasury yields up, dollar stronger, VIX at 19.9

<details><summary><b>News</b> — score +0.00</summary>

- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://www.tradingview.com/news/stocktwits:0353c50bc094b:0-passport-portfolio-wall-street-weathers-nvidia-fallout-this-week-as-korean-stocks-lead-asian-peers-amid-ai-frenzy/)  
  <sub>TradingView, 8 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...
- [iShares MSCI India ETF (INDA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/INDA/)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest iShares MSCI India ETF (INDA) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Amazon Reportedly Eyes Samsung And SKHY For Trainium4 — Analyst Sees TSMC Moment In Memory’s Next Downturn](https://www.google.com/goto?url=CAES5QEBxCJF13PpHRLTZQtEc0ahljgGfkVwA43IqQZNliHc0GnXA5s8MU49i6LAqygwn0LF0Bhk13NPIina2jhCVacQJ4JDJDlF7MlBCgXyAI-nKhwvWmIdWBmcp380RiE3dzTtHXLH5BnsWY4fGYxHNYXe1H3yOgDj2DitRVl1FfZMKb0Mt0ItNAZ_ZTTzcqKfL-pSKPX9s4Lyk7aCd6z9W_Eo9n8Tj-N20TKqaiQlNGhoURH1jTZdFWdPUCHhYTsuYSDIqirwp7_yO59vAZer9PYbWhNz7my3ZNR2teWKt5jYsMSSIwGF&gsessionid=W_bc4fZuD_O4BG-mbUqOoHD428-U-2EWLnXfZcaDVm2Bmty8kaS8hQ)  
  <sub>Stocktwits, 1 hour ago</sub>  
  Amazon announced several AI agent updates at its re:Invest conference currently underway in Las Vegas. The memory tie-up comes amid a volatile period for...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 46.81 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 48.40 (-3.3%), 50d 49.94 (-6.3%), 200d 54.15 (-13.6%); 50d below 200d
Momentum: RSI(14) 36.6 | MACD -0.903 vs signal -0.920 (histogram 0.017)
Returns: 1d -0.6% | 5d -2.5% | 1m -9.2% | 3m -14.8%
52-week range: 46.02 - 64.26 (now 4.3% of the way up)
Volatility: ATR(14) 0.73 (1.6% of price) | annualised 20d 20.4%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Greater China Region
What it holds: P/E 11.07 | P/B 1.25 | P/S 1.25 | 3y earnings growth n/a
Yield: 2.3%
Three-year record: +6.8% a year | beta to the market 0.51
Cost and size: expense ratio 0.59% | net assets 5.41B
What it is made of: Stocks 99.6%, Cash 0.4%
Largest holdings: Tencent Holdings Ltd 12.7%, Alibaba Group Holding Ltd Ordinary Shares 8.9%, China Construction Bank Corp Class H 4.9%, Industrial And Commercial Bank Of China Ltd Class H 2.9%, Xiaomi Corp Class B 2.6%
Sector mix: Financial services 23.0%, Consumer cyclical 23.0%, Communication services 16.8%, Technology 10.6%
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

<details><summary><b>What analysts and big funds say</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.90</summary>

```text
Rolled up from the 5 largest holdings, 32.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +76.8% above the current prices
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
Share count change: 1 week: -2.6% (-141.62M) over 8d | 1 month: -4.7% (-264.12M) over 30d
Shares outstanding: 115.10M | fund size: 5.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, weak technicals, flat flows, and mixed analyst sentiment.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve, Fed target unchanged (no policy surprise)
- SMH down 22% over 3 months, price below 20‑day, 50‑day, and 200‑day SMAs (weak technical trend)
- Fund flows flat over past month (no net inflows/outflows)
- Analyst consensus 100% buy with +58.5% price target, but NVDA rating downgraded to Hold (mixed analyst signal)

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Semiconductor ETF (SMH) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/SMH/)  
  <sub>Yahoo Finance Singapore, 14 hours ago</sub>  
  VanEck Semiconductor ETF (SMH) · 11.06% · -7.70% · -26.45% · 29.14% · 30.53% · 208.05% · 862.40%. Key events. Baseline. Advanced chart. Loading chart for...
- [Flow Focus | AI’s Rally Unraveled Overnight. The Fed and CPI Are Still Ahead](https://www.moomoo.com/community/feed/flow-focus-ai-s-rally-unraveled-overnight-the-fed-and-117727030280198)  
  <sub>Moomoo, 7 hours ago</sub>  
  The AI rebound lost most of its gains overnight. The Wall Street Journal reported that OpenAI's annualized revenue was roughly $50 billion at the end ...
- [S&P 500, Nasdaq End Higher As Investors Digest Jensen Huang’s Public Testimony — NVDA, COIN, AI, TSLA In Focus](https://www.google.com/goto?url=CAES4QEBxCJF1xmR4svCPLjqJZHorLyGDD5yHXb1j8tsfOR7ZF1WIVw5J4sZtSRFBTQOi9PXLkUa3x10c9wKsteTonW0Qbg2EG_LSBpBF8dQBuNSd5hXRtMsyEBv7k2BeHAatgH5wmIgvDd5w7SMp-29spKK9EmotXMfTRb2CBddtwcIixWsgNUBgms8hmEOvMKOISAW_z0uE2t42NgfGruzcChUoZTwkFJsToM2gBYo1bVKzdJL7SHxVVGqRElPmbGmkqYKKRVyCSiNje95To8MBGroI4nkQRWggiFvNFsl-i2S5c8&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>TradingView, 16 hours ago</sub>  
  The S&P 500 and Nasdaq ended higher on Thursday, driven by gains in a few chipmaker stocks, while Nvidia (NVDA) fell following Jensen Huang's...
- [ETF diversification and hedging strategies to offset chip sector concentration](https://www.google.com/goto?url=CAESyAEBxCJF11HC6BjHgLz_bSGWRmoCqSrSm-3dVTxrZCYJbX-Mqqkyt8XDOB_R33lVWrfpx8wPOl-rTFhBVUiv8AT_3iUVnjKOmrT2FAiXs-MSlkZy4gYhkDSr9tnTTcGXIlMCp0AA_Zna6bQqXe9Fed2-OAiJ6tshY0iZYffu-v5jNKRj6JKvbobRrBc5zaJnaiEAdBYCSHAny7IE7WDYxnrwmwsu_XiLeWwXYng3LVj_dNdSBadsi_oyQu0kuuYWC8TVIy8kFiJzEw&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>Investing.com, 18 hours ago</sub>  
  Investing.com -- The chip selloff has two causes. One is export-license rules for AI chips going to several countries, covered in an iShares Semiconductor...
- [VanEck Semiconductor ETF (SMH) latest stock news and headlines – Yahoo Finance](https://www.google.com/goto?url=CAESZwHEIkXXocFKA76oOjvLxQayBhYHoSiHl-DAiXw5FwfOjK7Mn7-BWZoNIsmeEgYWQZLTdNCX1TLD27QkVGRK5-rR3Xt_djxWM13c9zCz2lB2A_s6aJKv1tlPwz749kxij8qmFwO5cmw&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>Yahoo Finance Singapore, 17 hours ago</sub>  
  VanEck Semiconductor ETF (SMH).
- [IBM leads quantum computing stocks by Quant rating as sector rallies (SMH:NASDAQ)](https://www.google.com/goto?url=CAESpQEBxCJF18Ferg6b-KvqFPSbAfbGfGinQrqgsl1-f-rTsB0ikaz8BBYOf4-xvaHG3zKE8v119TINlgidQgU6KzX3q2VZnBx1our8_O9TLbmd3BGzz7G3d2TqtkGCIQf1nZAwNykJv3J6-7-rSdwH13WKLQhXQLGx61O-T72Id7CKdyZT3hxDyg5x39BXb8zn_7YM_WYYd37ja-jo2JEDMIJ1uOCQqOg&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Quantum computing stocks rally after a post-quantum standards call; International Business Machines leads Seeking Alpha's Quant list at 3.26.
- [Best-Performing Leveraged ETFs of November](https://www.google.com/goto?url=CAESnQEBxCJF1-atZfstNYX8mOdaZzosDHzI6hvgU4iJs9-OLp1_XI8yZ8gyjDoEWnPJAMjYqjX8pbhuJfs8e5EuX7ZR3O3HlWLDpHhBQpgO_NwOyMgErIYDXMPk0Fg7fOG_rFrrFrKGRV5LGVHqc9VB8u0MwIRXx3gZW8jFPjlYizMtCji0qFATqAQvG1Jbeo30ijsthQiop20VTJOEAnrj&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>TradingView, 24 hours ago</sub>  
  Wall Street was downbeat in November, with the S&P 500 losing 3.1% (and logging its third losing month), the Nasdaq plunging 3.8% and the Dow Jones falling...
- [Chip Equipment Stocks Just Got a Big 2027 Forecast From Applied Materials](https://www.google.com/goto?url=CAESsAEBxCJF19KzBP0J91EFp4K7IwSyk3RRsYW2BPnqEYm8cekL8mlQ2laB2DTND-2am3JeLLccb6-7NY8nlifRS_KNtYkbx1IK5PIXQ19m5a4huapC4JDXdJ1LUTUxqyEsh6RsoXdBUEUjZXZoH0obo32CwfzOMytZHbvGl96WSHdtzNf5qKCLnhuFr7AkNT0ouGTjfrZeEy7nJLpamvvmBT82-WVpM4YER6DNTTXjeUDK_w&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  Applied Materials CEO Gary Dickerson says "we're planning for a higher number" than the 30%-plus 2027 wafer fab equipment growth he forecasts publicly.
- [PIVT: A Core Portfolio With Thematic Tilts](https://www.google.com/goto?url=CAESiwEBxCJF10y6vB_wDHR1DBpuqw3Un_8HIYhbaqX-Rz3fTzjgE5rlzQEeoK06l-zq3-DfUod3RD4nd3HQBQHvYTL9NX5XUxwwx5upLdnMVbYNWNOvkFwg3PIcPLVW2xeS4E2cD1Vbp5WM_QOv0636pPs_LLUv7C-ydIvEiLnAsYVQ_3bg1g-kuq3JYhm0&gsessionid=61aDXfxg4nidDHP1V5IAEj0DzOcjSTimLjFREMCFItSpD1vrA3urzw)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Traditional equity allocations may offer limited exposure to some of the structural trends reshaping global markets, from AI infrastructure to digital...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 441.95 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 459.59 (-3.8%), 50d 524.79 (-15.8%), 200d 526.97 (-16.1%); 50d below 200d
Momentum: RSI(14) 42.9 | MACD -19.782 vs signal -24.339 (histogram 4.557)
Returns: 1d -5.8% | 5d +0.4% | 1m -12.4% | 3m -22.1%
52-week range: 339.24 - 668.91 (now 31.2% of the way up)
Volatility: ATR(14) 26.62 (6.0% of price) | annualised 20d 88.0%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Technology
What it holds: P/E 28.61 | P/B 9.58 | P/S 10.90 | 3y earnings growth n/a
Yield: 0.2%
Three-year record: +42.0% a year | beta to the market 2.32
Cost and size: expense ratio 0.35% | net assets 60.13B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: NVIDIA Corp 17.7%, Taiwan Semiconductor Manufacturing Co Ltd ADR 9.9%, Broadcom Inc 6.4%, Texas Instruments Inc 6.4%, Advanced Micro Devices Inc 5.3%
Sector mix: Technology 100.0%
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
Rolled up from the 5 largest holdings, 45.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.59 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +58.5% above the current prices
Holdings read: NVDA, TSM, AVGO, TXN, AMD
Recent rating changes among them:
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - TSM: 2026-11-04 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - TXN: 2026-10-22 Jefferies: main, Hold -> Hold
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
Share count change: 1 week: +0.0% (0.00) over 16d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 11.67M | fund size: 5.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as macro unchanged, technicals bearish but no decisive break, analyst view bullish but limited coverage, and flat fund flows.

**Main reasons it gave:**
- Price 29.17, below 20‑day SMA 30.61
- Analyst ratings 100% buy for top holdings (44.8% weight)
- Share count unchanged (0.0% change week/month)
- US dollar index 104.94, up 0.93% on week
- Fed target unchanged at 4.00%, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Vietnam ETF (VNM) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/VNM/)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest VanEck Vietnam ETF (VNM) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Avoiding Lag: Real-Time Signals in (TUR) Movement](https://news.stocktradersdaily.com/news_release/8/Avoiding_Lag:_Real-Time_Signals_in_TUR_Movement_120326063802_1796341082.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Ishares Msci Turkey Etf (TUR) movements set the tone for institutional models. Avoiding Lag: Real-Time Signals in (TUR) Movement.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 29.17 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 30.61 (-4.7%), 50d 31.87 (-8.5%), 200d 37.80 (-22.8%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.792 vs signal -0.780 (histogram -0.011)
Returns: 1d -0.4% | 5d -1.8% | 1m -7.5% | 3m -25.6%
52-week range: 29.08 - 43.74 (now 0.6% of the way up)
Volatility: ATR(14) 0.60 (2.0% of price) | annualised 20d 27.9%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

```text
Fund type: Focused Region
What it holds: P/E 9.50 | P/B 0.90 | P/S 0.47 | 3y earnings growth n/a
Yield: 2.8%
Three-year record: -3.8% a year | beta to the market 0.59
Cost and size: expense ratio 0.59% | net assets 158.80M
What it is made of: Stocks 100.3%, Cash -0.3%
Largest holdings: Aselsan Elektronik Sanayi Ve Ticaret AS 13.5%, Tupras-Turkiye Petrol Rafineleri AS 11.5%, Bim Birlesik Magazalar AS 10.4%, Koc Holding AS 4.9%, Turk Hava Yollari AO 4.6%
Sector mix: Industrials 32.8%, Consumer defensive 13.7%, Financial services 11.7%, Basic materials 11.6%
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
Rolled up from the 5 largest holdings, 44.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.58 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +38.4% above the current prices
Holdings read: ASELS.IS, TUPRS.IS, BIMAS.IS, KCHOL.IS, THYAO.IS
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 15.65M | fund size: 456.51M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bullish analyst consensus (+14.7% price target) is offset by modest technical momentum, flat fund flows, rising Treasury yields that pressure real‑estate, and low trading volume.

**Main reasons it gave:**
- Analyst consensus 100% buy with +14.7% price target
- Price above 20‑day, 50‑day, and 200‑day SMAs; MACD just above signal
- Flat fund flows (0% change week/month) indicate no net demand
- 10‑year Treasury yield up 0.10% on the week, pressure on real estate
- Volume at 0.12× 20‑day average, low trading activity

<details><summary><b>News</b> — score +0.00</summary>

- [(VNQ) Volatility Zones as Tactical Triggers](https://news.stocktradersdaily.com/news_release/101/VNQ_Volatility_Zones_as_Tactical_Triggers_120426122001_1796361601.html)  
  <sub>Stock Traders Daily, 14 hours ago</sub>  
  Price-action only: Vanguard Real Estate Index Fund Etf (VNQ) movements set the tone for institutional models. (VNQ) Volatility Zones as Tactical Triggers.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 96.44 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 95.52 (+1.0%), 50d 93.28 (+3.4%), 200d 95.06 (+1.5%); 50d below 200d
Momentum: RSI(14) 57.8 | MACD 0.446 vs signal 0.442 (histogram 0.005)
Returns: 1d +0.8% | 5d +0.2% | 1m -1.6% | 3m +0.4%
52-week range: 87.00 - 100.95 (now 67.7% of the way up)
Volatility: ATR(14) 1.32 (1.4% of price) | annualised 20d 14.5%
Volume: 0.12x the 20-day average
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
Three-year record: +8.6% a year | beta to the market 0.78
Cost and size: expense ratio 0.13% | net assets 70.20B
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

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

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

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 370.18M | fund size: 35.70B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bullish technicals and fundamentals are offset by moderate net outflows and thin analyst coverage.

**Main reasons it gave:**
- Fund flows show net outflows of -4.6% in a week and -2.4% in a month
- Technical indicators show price above 20‑day, 50‑day, and 200‑day SMAs with RSI 65.5
- Analyst coverage of top holdings (9.7% of fund) is 54.6% buy, 45.4% hold, no sells
- Fund basics show low P/B 0.21 and strong 3‑year record of +28.5% per year

<details><summary><b>News</b> — score +0.00</summary>

- [How to Invest in SPDR S&P Biotech ETF (XBI)](https://www.fool.com/investing/how-to-invest/etfs/how-to-invest-in-xbi-etf/)  
  <sub>The Motley Fool, 23 hours ago</sub>  
  Key Points. SPDR S&P Biotech ETF (XBI) holds over 160 biotech stocks; you can buy shares through a brokerage account. Its annual fee is 0.35% ($35 per $10,000...
- [Is State Street SPDR S&P Semiconductor ETF (XSD) a Strong ETF Right Now?](https://finance.yahoo.com/markets/stocks/articles/state-street-spdr-p-semiconductor-102002013.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  The State Street SPDR S&P Semiconductor ETF (XSD) made its debut on 01/31/2006, and is a smart beta exchange traded fund that provides broad exposure to the...
- [Biogen Just Catapulted 19% On A Clinical Miss. Here's Why.](https://www.google.com/goto?url=CAESggEBxCJF1xZDnNh3WtihUZxCtnOWLStRlZiZ8VjG0T4aai8K6szaO6fZbg1rIfNWW7lBDAVofX3yXdtBSMa7ijsqChYe1TaaB3CyBcT_s7cxGxCHD9NFYDBQQn_YM0JPlrsg_WwftjOu7aBcsbiIgn2uMTSlNqlIDAYCQkZhktK2tEqz&gsessionid=UHOTbp-Ug_xP6O7kpiwJdBuyWJRy6x0b5H7CZHWUhv_BKD_P0DJItw)  
  <sub>Investor's Business Daily, 18 hours ago</sub>  
  Biogen stock surged early Thursday despite mixed test results for its experimental lupus treatment, litifilimab.
- [XBI Dec 2026 157.000 put (XBI261204P00157000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXmLOkeVIdcBb-NfWBn5-TnNzEErfdmbuMJHv1Rom8etWl2bXXW5gI0Ps-lULtzaR99rBi2_Sr1dbHC0EnvZfCM525aOfaBsaNORWbtzgovSaA4Qf3LYX4MPWw38wjvzgIyaTQicnPPSOwd0g6&gsessionid=UHOTbp-Ug_xP6O7kpiwJdBuyWJRy6x0b5H7CZHWUhv_BKD_P0DJItw)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest XBI Dec 2026 157.000 put (XBI261204P00157000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.40</summary>

```text
Last close 166.06 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 153.87 (+7.9%), 50d 153.16 (+8.4%), 200d 145.00 (+14.5%); 50d above 200d
Momentum: RSI(14) 65.5 | MACD 2.995 vs signal 1.038 (histogram 1.957)
Returns: 1d +0.9% | 5d +4.8% | 1m +4.4% | 3m +1.4%
52-week range: 118.78 - 169.55 (now 93.1% of the way up)
Volatility: ATR(14) 4.71 (2.8% of price) | annualised 20d 39.4%
Volume: 0.07x the 20-day average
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
Three-year record: +28.5% a year | beta to the market 0.87
Cost and size: expense ratio 0.35% | net assets 10.86B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Moderna Inc 2.5%, Insmed Inc 1.9%, TG Therapeutics Inc 1.8%, Kymera Therapeutics Inc Ordinary Shares 1.8%, Biogen Inc 1.7%
Sector mix: Healthcare 99.6%, Financial services 0.4%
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
Rolled up from the 5 largest holdings, 9.7% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 54.6% | hold 45.4% | sell 0.0% (mean 2.18 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -9.5% above the current prices
Holdings read: MRNA, INSM, TGTX, KYMR, BIIB
Recent rating changes among them:
  - MRNA: 2026-11-09 Goldman Sachs: main, Neutral -> Neutral
  - INSM: 2026-11-02 Guggenheim: main, Buy -> Buy
  - TGTX: 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - KYMR: 2026-11-02 Barclays: main, Overweight -> Overweight
  - BIIB: 2026-11-09 Piper Sandler: reit, Overweight -> Overweight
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
Share count change: 1 week: -4.6% (-531.16M) over 8d | 1 month: -2.4% (-266.87M) over 30d
Shares outstanding: 66.51M | fund size: 11.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: analyst view is bullish but thin (20% coverage), strong inflows suggest demand but technicals show modest momentum with low volume, and macro data show no surprise in rates or economic releases.

**Main reasons it gave:**
- Analyst view: 100% buy rating for top holdings (mean rating 1.89, price target +1.3% above current price)
- Fund flows: +16.6% share count increase over past month indicating strong inflows
- Mortgage rates unchanged, purchase applications increased (macro news)
- Technicals: price above 20‑day, 50‑day, 200‑day SMAs but volume only 6% of 20‑day average

<details><summary><b>News</b> — score +0.00</summary>

- [How (XHB) Movements Inform Risk Allocation Models](https://news.stocktradersdaily.com/news_release/101/How_XHB_Movements_Inform_Risk_Allocation_Models_120426050801_1796378881.html)  
  <sub>Stock Traders Daily, 10 hours ago</sub>  
  Price-action only: Spdr Homebuilders Etf (XHB) movements set the tone for institutional models. How (XHB) Movements Inform Risk Allocation Models.
- [Long-term mortgage rates hold steady (XLRE:NYSEARCA)](https://seekingalpha.com/news/4679237-long-term-mortgage-rates-hold-steady)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Long-term mortgage rates were unchanged this week, but purchase applications increased even as refinancing activities slid.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 104.06 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 101.83 (+2.2%), 50d 99.37 (+4.7%), 200d 103.62 (+0.4%); 50d below 200d
Momentum: RSI(14) 56.5 | MACD 0.832 vs signal 0.669 (histogram 0.163)
Returns: 1d +1.0% | 5d -0.4% | 1m -3.2% | 3m +0.8%
52-week range: 92.84 - 121.36 (now 39.3% of the way up)
Volatility: ATR(14) 2.54 (2.4% of price) | annualised 20d 29.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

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
Rolled up from the 5 largest holdings, 20.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.89 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -1.3% above the current prices
Holdings read: SN, CVCO, ALLE, MAS, CSL
Recent rating changes among them:
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
  - ALLE: 2026-11-03 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - MAS: 2026-11-05 Argus Research: main, Buy -> Buy
  - CSL: 2026-10-13 Baird: main, Outperform -> Outperform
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
Share count change: 1 week: -1.0% (-16.61M) over 8d | 1 month: +16.6% (236.04M) over 30d
Shares outstanding: 15.95M | fund size: 1.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, flat fund flows, technicals not decisive, analyst view bullish but limited to 35.6% of fund.

**Main reasons it gave:**
- Fund flows flat: share count unchanged (+0.0% week, +0.0% month)
- No macro surprise: Treasury yields rose modestly (3‑month +0.06, 5‑year +0.13, 10‑year +0.10) and Fed target unchanged at 4.00%
- Technical indicators: price near 52‑week high (87.3% of range), RSI 57.5, MACD positive, volume 0.12× 20‑day average
- Analyst consensus: 100% buy on top holdings covering 35.6% of fund, weighted price target +7.9% above current price

<details><summary><b>News</b> — score +0.00</summary>

- [Notable ETF Inflow Detected - XLY, MCD, LOW, HLT](https://www.nasdaq.com/articles/notable-etf-inflow-detected-xly-mcd-low-hlt)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the State Street Consumer...
- [When the Price of (XLB) Talks, People Listen (XLB:CA)](https://news.stocktradersdaily.com/canada/when-the-price-of-xlb-talks,-people-listen_20261203_bf06f1)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  When the Price of iShares Core Canadian Long Term Bond Index ETF XLB Talks, People Listen.
- [3 ETFs That Hold Tesla In Very Different Ways](https://www.google.com/goto?url=CAESkwEBxCJF114VH3Q_XLkH7iPTPjcLqeqruzJefr3eGIYghydiGwwjqtCEHt_SkxS3MJTOIKajXvq_AG1Ef9XoXLHsRjxE_KlNhaqYLeNdpHp1id6lalysnMzzeNWpm83i2Wfa6lr6o7A4b6hxWGIei8xMcn9Jdf1DFjTYrkeeGVzM9YWVmyz1DCDZ28_VYpvaSacabw8&gsessionid=VFMFKqWeIogJEn3pd8tM7TmS8dq1_GPavr4oEtRai58Uj15dToa01g)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Owning Tesla directly means living with its full swings. Simply Wall St flags risks like weaker than expected deliveries in key markets and lower profit...
- [Which 3 ETFs Change How Much Tesla You Really Own?](https://www.google.com/goto?url=CAESnQEBxCJF1yMfhiizHt2OXBw9sYkiR-HdzjMFtXXXTPHDJuUQxMAPW_drhJ6ZEdXy7u7HxDSBheJ10rngPS9FM-tsTZlEV4cxsK_Tdb36KjgW_vCvSavfNo1PDoB4uIBMle4pncyugqH_2IRmRBOtZPzMw7WCeh4JJcsARx0nra-e362DZJ8u1ZXRspFOhuaPyOubHK3xytq7t0uIZ5Zk&gsessionid=VFMFKqWeIogJEn3pd8tM7TmS8dq1_GPavr4oEtRai58Uj15dToa01g)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Owning Tesla directly means all of Tesla's own issues hit your portfolio without a cushion. Simply Wall St flags several, including weaker than expected...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 52.57 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 51.46 (+2.2%), 50d 51.00 (+3.1%), 200d 51.18 (+2.7%); 50d below 200d
Momentum: RSI(14) 57.5 | MACD 0.128 vs signal -0.029 (histogram 0.157)
Returns: 1d +0.7% | 5d +0.8% | 1m -2.5% | 3m +0.2%
52-week range: 43.39 - 53.90 (now 87.3% of the way up)
Volatility: ATR(14) 0.94 (1.8% of price) | annualised 20d 23.1%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Natural Resources
What it holds: P/E 23.49 | P/B 2.81 | P/S 1.81 | 3y earnings growth n/a
Yield: 1.7%
Three-year record: +9.4% a year | beta to the market 0.72
Cost and size: expense ratio 0.08% | net assets 8.00B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: Linde PLC 13.5%, Newmont Corp 6.1%, Vulcan Materials Co 5.4%, Ecolab Inc 5.3%, Sherwin-Williams Co 5.2%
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 35.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.73 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.9% above the current prices
Holdings read: LIN, NEM, VMC, ECL, SHW
Recent rating changes among them:
  - LIN: 2026-10-31 UBS: main, Buy -> Buy
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - VMC: 2026-11-09 Stifel: main, Buy -> Buy
  - ECL: 2026-10-29 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - SHW: 2026-10-29 RBC Capital: main, Outperform -> Outperform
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 71.92M | fund size: 3.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: strong analyst bullishness, bearish fundamentals, neutral flows and technicals.

**Main reasons it gave:**
- EIA forecast predicts WTI crude price to fall ~11% over six months (bearish)
- U.S. crude inventories built +3.3M barrels week over week (bearish)
- Analyst consensus 100% buy with +14.4% price target (bullish)
- Technical MACD above signal but price below 50‑day SMA and low volume (mixed)
- Rising Treasury yields and stronger dollar (bearish for energy commodities)

<details><summary><b>News</b> — score +0.00</summary>

- [USO Doesn't Hold Oil. Here's What Investors Actually Own and Whether the ETF Fits Your Portfolio](https://247wallst.com/investing/etf/2026/12/04/uso-doesnt-hold-oil-heres-what-investors-actually-own-and-whether-the-etf-fits-your-portfolio/)  
  <sub>24/7 Wall St., 42 minutes ago</sub>  
  USO has crushed spot oil over the past year, yet the reason has little to do with crude itself. A monthly mechanical quirk drives the gap.
- [VDE: Still A 'Hold,' Remains In Bullish Trend (NYSEARCA:VDE)](https://seekingalpha.com/article/4974567-vde-still-a-hold-remains-in-bullish-trend?source=generic_rss)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The Vanguard Energy ETF remains a "Hold" after its correction, with oil and related assets still in bullish trends.
- [ETFs Felt the Sting of Nvidia’s Volatility in November](https://www.google.com/goto?url=CAESiAEBxCJF19NgO1JfcmTmHyHC5XySpWeCnxg_P1iaIUoTUFNyX2HgFeS1QTAQExvfL-2DQNUnfgBfKDoF-1QfMajNn_uFoTL7z_XAdwGvpwIMLU54S8ZLup_r8xX8TGIr-TIi1PLsvxmisZyY5Z_mZV3qM_YnnqL9VX29P57OyYPrLU3dieNmgUgB&gsessionid=0ASJ0PBvrJWXQ5Iy2P436vlc1_cwxFWr6zReF1ARvvLf79C_Y_SyNQ)  
  <sub>Morningstar, 17 hours ago</sub>  
  US ETF inflows surpassed $205.5 billion in November, despite digital asset ETFs losing more than $7.7 billion.
- [Dow Jones Futures Rise But Techs Tumble As OpenAI News Hit Anthropic, Nvidia, Other AI Stocks](https://www.google.com/goto?url=CAESzAEBxCJF117f4jSm6Vipiv8GVKWD_wZiXQI0eJnx3c5wwnIjJxVuAlIkAzlQ6_Xrm2EJM3CDGSXTdle96jhDAqrp4sDhSG0zRdp8EG8OBwsg4rzXvL-o17HIniI09ujyWfj7OnLyCl6dgNdBPmPDkly6-THEUiFcmbVXiHdP_298Wysg4QsJC1HKxo52bGb4DcWzHSbScAp_0PKv9vKe_H9X0VZTa60n-xHt6-VMzmsoDNSkeSp3Qfwv16KN05sSRYrNQ-M4BEPAlKJRBzQ&gsessionid=0ASJ0PBvrJWXQ5Iy2P436vlc1_cwxFWr6zReF1ARvvLf79C_Y_SyNQ)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures rose slightly early Friday, while S&P 500 futures fell and Nasdaq futures tumbled. OpenAI revenue reportedly is falling short of internal...
- [VanEck Semiconductor ETF (SMH) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXX2AezsDQwan8KGEFbx8qeCwpNiMA2eQStT61xM3-NwkPc6xGcFktgjx90d4jWo40kWHVq1QUmxvN60ChPRMAGYWv0NIU24HnXGansKt__toLVT6aGnGw6Mwk53pKt&gsessionid=0ASJ0PBvrJWXQ5Iy2P436vlc1_cwxFWr6zReF1ARvvLf79C_Y_SyNQ)  
  <sub>Yahoo Finance Singapore, 14 hours ago</sub>  
  Find the latest VanEck Semiconductor ETF (SMH) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [C: SEC Form FWP filed by Citigroup Inc.](https://www.google.com/goto?url=CAESiQEBxCJF19yhbY8ceIW5lGOHBHtpLhwPKq_7XgGsDfROUWZBm948iJ2asBXOs8z5YRVvUOL8TmVaCnJWdwmjsYXZD4duuGwCgCkEg2CL4L3lWuQESKQTgc4UsUxYEYuShkHv5DVL_i1J0jnvotsoOo8mONB2izdaO1FdMeJI_8VOZATnptSv5JjsJA&gsessionid=0ASJ0PBvrJWXQ5Iy2P436vlc1_cwxFWr6zReF1ARvvLf79C_Y_SyNQ)  
  <sub>Quantisnow, 24 hours ago</sub>  
  Citigroup Global Markets Holdings Inc., guaranteed by Citigroup Inc., has filed preliminary terms for 1.5-year autocallable contingent coupon securities...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 62.69 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 62.28 (+0.7%), 50d 64.39 (-2.6%), 200d 60.08 (+4.3%); 50d above 200d
Momentum: RSI(14) 47.7 | MACD -0.623 vs signal -0.882 (histogram 0.259)
Returns: 1d -0.2% | 5d +1.7% | 1m -1.3% | 3m -2.1%
52-week range: 43.81 - 70.02 (now 72.0% of the way up)
Volatility: ATR(14) 1.34 (2.1% of price) | annualised 20d 20.6%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.50</summary>

```text
Fund type: Equity Energy
What it holds: P/E 13.71 | P/B 2.40 | P/S 1.58 | 3y earnings growth n/a
Yield: 2.5%
Three-year record: +18.0% a year | beta to the market -0.04
Cost and size: expense ratio 0.08% | net assets 39.19B
What it is made of: Stocks 99.8%, Cash 0.2%
Largest holdings: ExxonMobil Holdings Corp 23.6%, Chevron Corp 18.5%, ConocoPhillips 7.4%, Phillips 66 4.4%, Marathon Petroleum Corp 4.4%
Sector mix: Energy 100.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.50</summary>

```text
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
  Petrol: 218.8 million barrels, +1.1 on the week (a build), 58% percentile over 52 weeks
  Diesel: 106.8 million barrels, +1.2 on the week (a build), 46% percentile over 52 weeks
  Natural gas: 3,834.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 58.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.09 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.4% above the current prices
Holdings read: XOM, CVX, COP, PSX, MPC
Recent rating changes among them:
  - XOM: 2026-11-12 Bernstein: main, Outperform -> Outperform
  - CVX: 2026-11-12 Bernstein: main, Market Perform -> Market Perform
  - COP: 2026-11-12 Bernstein: down, Outperform -> Market Perform
  - PSX: 2026-11-04 Citigroup: main, Neutral -> Neutral
  - MPC: 2026-11-05 Piper Sandler: main, Overweight -> Overweight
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 186.42M | fund size: 11.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, flat fund flows, modest analyst bullishness, mixed technicals with low volume.

**Main reasons it gave:**
- Flat fund flows (0% net creation/redemption) indicating no new demand
- Analyst coverage: 69.5% buy rating, +8.4% price target for top holdings
- Technical trend: price above 50‑day and 200‑day SMA, low volume, RSI 51, MACD histogram negative
- Macro data unchanged: yields up modestly, no surprise inflation or employment data

<details><summary><b>News</b> — score +0.00</summary>

- [XLF January 2027 Options Begin Trading](https://www.nasdaq.com/articles/xlf-january-2027-options-begin-trading)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Financial Select Sector SPDR ETF (Symbol: XLF) saw new options become available today, for the January...
- [Property And Casualty Insurance ETF Outperforms Financial Sector In November](https://seekingalpha.com/article/4974478-property-casualty-insurance-etf-outperforms-financial-sector-in-november?source=generic_rss)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The Porter & Company Property & Casualty Index ETF gained 1.9% in November, outperforming the State Street Financial Select Sector SPDR Fund's 0.6% return...
- [Webcast: From Permits to Purchase Orders: The 2027 Nuclear Outlook | ETF Trends](https://www.google.com/goto?url=CAESzAEBxCJF18Vp33UfWVJTxeaOzPidPf8v_uaAwRA3yJvtljmvzUFLuFtaZM9BA7jCoG8Q5dkaKF1cU4tHYarGpn3_dv2qA1jA18osLysi1D4GkdZNLusK25BaihQiuJd8Uirkd23Vi9i557n1R4yDcVqxJmhid4Hip2lAH9lgqSrylspgcCwiTqJMfreQ7CdGwF-vsgbwQv3rvuspOSljHltWxwIjTvIdnByvOTdvp9N7iBza2IFDDcdGNNJwAjeaQfoHkpH533KBKA4lgUk&gsessionid=ZQu1SKXcycErlvfef7lQLEeEpW4dD95m1yk-V4rUFgGTXVUAJU0e_g)  
  <sub>Advisor Perspectives, 23 hours ago</sub>  
  While nuclear equities took a breather in 2026, the sector saw strong fundamental momentum marked by regulatory reform, licensing progress,...
- [These 10 financials stocks carry the highest Strong Buy ratings before year-end (XLF:NYSEARCA)](https://www.google.com/goto?url=CAESsAEBxCJF15xT0_rOOr2jzCkBbojH9p_HuI3ijJJzxN9JPRiafbJvx6M1oJGV712gzyc_N5edK6wVN7xZEC5FtWS6w8I1E9o8n7wIgc0hm8Tul_ZIpEumCuF25v15IfJhkl2A4921NwSyb3w7b3k6ZSKSUmwQOjaPd6nf3tliHJ4cgtJipjHIJFH6dtdAvq4VyQgNz81QkqKqkgjYnN-8JX4DvuM4JLMzlu8lDVXxV0lGpQ&gsessionid=ZQu1SKXcycErlvfef7lQLEeEpW4dD95m1yk-V4rUFgGTXVUAJU0e_g)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Seeking Alpha's 10-stock ranking gives every company a Quant Strong Buy rating of 4.80 or higher; Sezzle leads with a 146.82% year-to-date gain.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 56.85 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 57.03 (-0.3%), 50d 56.04 (+1.5%), 200d 54.19 (+4.9%); 50d above 200d
Momentum: RSI(14) 51.0 | MACD 0.048 vs signal 0.084 (histogram -0.035)
Returns: 1d +0.5% | 5d -0.5% | 1m -4.0% | 3m -2.1%
52-week range: 47.81 - 59.20 (now 79.4% of the way up)
Volatility: ATR(14) 0.92 (1.6% of price) | annualised 20d 17.8%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Financial
What it holds: P/E 16.15 | P/B 2.41 | P/S 3.40 | 3y earnings growth n/a
Yield: 1.5%
Three-year record: +18.3% a year | beta to the market 0.57
Cost and size: expense ratio 0.08% | net assets 53.62B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Berkshire Hathaway Inc Class B 13.3%, JPMorgan Chase & Co 10.7%, Visa Inc Class A 9.1%, Mastercard Inc Class A 6.7%, Bank of America Corp 3.9%
Sector mix: Financial services 98.1%, Technology 1.6%, Industrials 0.3%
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
Rolled up from the 5 largest holdings, 43.8% of the fund by weight
Ratings by weight: buy 69.5% | hold 30.5% | sell 0.0% (mean 2.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 883.44M | fund size: 50.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, technicals mixed, flat fund flows, and analyst coverage thin despite bullish ratings.

**Main reasons it gave:**
- Analyst coverage thin (23.8% weight) but all buy with +21.6% price target
- Fund flows flat over past month (0% net change in share count)
- Macro data unchanged: yields up modestly, inflation and unemployment near expectations, no policy surprise
- Technicals show price above 20‑day and 50‑day SMAs but below 200‑day SMA, mixed momentum, low volume

<details><summary><b>News</b> — score +0.00</summary>

- [Exchange-Traded Funds Lower, Equity Futures Mixed Pre-Bell Friday as OpenAI Revenue Concerns Pressure Tech](https://www.moomoo.com/news/post/1006715793/exchange-traded-funds-lower-equity-futures-mixed-pre-bell-friday)  
  <sub>Moomoo, 29 minutes ago</sub>  
  Thebroad market exchange-traded fund SPDR S&P 500 ETF Trust (SPY) was down 0.3% and the actively traded Invesco QQQ Trust (QQQ) was 1.3% lower in Friday's...
- [XLI Dec 2026 115.000 put (XLI261218P00115000) Seasonal returns chart](https://uk.finance.yahoo.com/quote/XLI261218P00115000/seasonality/)  
  <sub>Yahoo Finance UK, 5 hours ago</sub>  
  XLI Dec 2026 115.000 put (XLI261218P00115000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Grab These 4 ETFs to Own Apple Like Warren Buffett](https://www.google.com/goto?url=CAESpgEBxCJF1ytX4Tx6Z3h5m_qV6NYPmUtSaeTbnsi9EzVYa41ls0oLzUdwhnZdaIY-V4xTuKZyMVtdfCJQZ6GgdpNIIWV11rm8avpRj3AmEbQLyrV_tFspxs_nv58mfF5clkw0ETYblT2E5T5cPA2o8JHhV7nBFgXHtoEhcoH1EdGeqoNVCsqBj1YABY9JMsbbpe167eV4F5y28bzRTJZnJeqjBpypqyUU&gsessionid=bVDK3QAm7VTA4bZrBj6Wn4cT1eGYcH9V-l91XbvLF72JxFWN6siXuA)  
  <sub>TradingView, 4 hours ago</sub>  
  Warren Buffett, who passed away on Dec. 1, 2026, at age 96, leaves behind a legacy defined by concentrated bets on businesses he understood and trusted.
- [XLK Vs. IXN: Why Global Tech Could Pay Off In 2027 (NYSEARCA:XLK)](https://www.google.com/goto?url=CAESlQEBxCJF1-q93WRremuLTH1ojONF5QSNpNpdSlv-g3pK85uBo8435PV-d8B6sS2AmfBZTCp9LPxW1tovLWrGgWTxSZqJ4MvUVIA0w9NEI-nvxuNpmjlMW7DdXyA8k0rgKY32DEWalko7Y92QbqgZsHKhWiolZOPr12k6NlwAi7Cer6YV9IVu3k8sL1V7UiOHqe2C9gPqzg&gsessionid=bVDK3QAm7VTA4bZrBj6Wn4cT1eGYcH9V-l91XbvLF72JxFWN6siXuA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  The iShares Global Tech ETF offers compelling global AI supply-chain exposure and potential outperformance versus the Technology Select Sector SPDR ETF.
- [Webcast: From Permits to Purchase Orders: The 2027 Nuclear Outlook | ETF Trends](https://www.google.com/goto?url=CAESzQEBxCJF17nkzGvc5KiO_YvQGa2S3SB3m5P8RxvesnFSSsYyDO56PUc0ObQPCsa20gzzj2jZR68yvezahbICIG1tSAdf6eWqKgMxNRI2veNKnKH-g7ZvqRthWS1BaSSxjAyi1gEdBkjihprTqwm52MWcsOgZgXHLsQnPm8JS7K87TYYXaZi3WTf2Jt-B5PeNHuqtBZiFiWAxaY66TBT4JqZJUc8EylwlZiUPWcIsHEabrToS93j0Pd0F3ySEC_XAEPSPdpffTNRcvK8bsghR&gsessionid=bVDK3QAm7VTA4bZrBj6Wn4cT1eGYcH9V-l91XbvLF72JxFWN6siXuA)  
  <sub>Advisor Perspectives, 23 hours ago</sub>  
  While nuclear equities took a breather in 2026, the sector saw strong fundamental momentum marked by regulatory reform, licensing progress,...
- [8 Of 11 Sectors Fall Thursday As Cyclicals Lead](https://www.google.com/goto?url=CAESpAEBxCJF16j2wlLfwFvq_PU_zPgto0HbaQveenZFdnfqmlNZFumy_6lZE7a0mSJNFscrLx6qLYAWtrDmVfIQXViuqX3PBZYEynd3oF9dkpDZ7I8uUh48OLFE7cd6JSnUOi8Pde87f9ndw4ji04yXtO1Da2g5Yre2ak9pNvhg9BmxU7mr1Nz1XQoTHIo55TmJOGA96Qyhe8A_tETNOIE622dGQ0zV_Q&gsessionid=bVDK3QAm7VTA4bZrBj6Wn4cT1eGYcH9V-l91XbvLF72JxFWN6siXuA)  
  <sub>Benzinga, 23 hours ago</sub>  
  Three sectors are higher and eight lower in Thursday's regular session, with cyclical sectors holding two of the top three positions.
- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXuMf75B5TlTIH21uDVh_qPAwvKPdZC3CpybO7jvZEe-BaVvZ7GXg587FO3p3AmchPVboMw650JrkvP6izkdDPOuzAHB3jxePCxHxACGvYSdzYb70KrbzkbZqtXVJumA&gsessionid=bVDK3QAm7VTA4bZrBj6Wn4cT1eGYcH9V-l91XbvLF72JxFWN6siXuA)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Find the latest Invesco S&P 500 Equal Weight ETF (RSP) stock quote, history, news and other vital information to help you with your stock trading and...
- [Jefferies cuts WAB stock rating to Hold on valuation concerns](https://www.google.com/goto?url=CAEStQEBxCJF15pL1qL9BWoB2KSO2Al5_X0-RI0Tf5RhZK_C6OdiGG3KRzGfCSfzWUfuV3dqyQg6g86ipSY5qRRqYA2NNK33-V_lrpJd_3a2DjaIrUVoDsm4mp5kIU5xzz3-253sMdDyzwiQC27XpFvJbZtTpKPiJpz_461NTmQ-U0v6hTEJcBS_G21C6ndh45B_ekUswqPZeVg3rN7Y6zTI8JCjLEmuS8JDJPIZwC-31I-nBqNmbOqT&gsessionid=bVDK3QAm7VTA4bZrBj6Wn4cT1eGYcH9V-l91XbvLF72JxFWN6siXuA)  
  <sub>Investing.com, 4 hours ago</sub>  
  Investing.com - Jefferies downgraded Westinghouse Air Brake (NYSE:WAB) from Buy to Hold on Friday, also cutting its price target to $320 from $350,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 171.96 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 166.35 (+3.4%), 50d 167.51 (+2.7%), 200d 173.00 (-0.6%); 50d below 200d
Momentum: RSI(14) 59.4 | MACD 0.646 vs signal -0.503 (histogram 1.149)
Returns: 1d -0.2% | 5d +3.9% | 1m +1.5% | 3m -1.9%
52-week range: 153.26 - 186.51 (now 56.2% of the way up)
Volatility: ATR(14) 3.25 (1.9% of price) | annualised 20d 27.4%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Industrials
What it holds: P/E 26.34 | P/B 6.32 | P/S 2.85 | 3y earnings growth n/a
Yield: 1.1%
Three-year record: +17.9% a year | beta to the market 0.97
Cost and size: expense ratio 0.08% | net assets 30.36B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: GE Aerospace 6.5%, RTX Corp 5.1%, Caterpillar Inc 5.0%, GE Vernova Inc 3.9%, Union Pacific Corp 3.4%
Sector mix: Industrials 92.7%, Technology 6.7%, Basic materials 0.4%, Consumer cyclical 0.2%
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
Rolled up from the 5 largest holdings, 23.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.6% above the current prices
Holdings read: GE, RTX, CAT, GEV, UNP
Recent rating changes among them:
  - GE: 2026-10-21 UBS: main, Buy -> Buy
  - RTX: 2026-10-21 UBS: main, Neutral -> Neutral
  - CAT: 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 136.63M | fund size: 23.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows mixed signals: analysts are strongly bullish (100% buy, +36.7% price target), but fund flows are flat, technicals are weak (price below key SMAs, RSI 43.6, low volume), and fundamentals are mixed (strong 3‑year record but high valuations). Macro data show modest yield increases and elevated VIX with no surprise releases. Overall, the evidence balances out, leading to a neutral directional call.

**Main reasons it gave:**
- Analyst consensus: 100% buy with +36.7% price target
- Fund flows flat: 0% change in share count over 1 week and 1 month
- Technical indicators: price below 20‑day, 50‑day, 200‑day SMAs; RSI 43.6; volume 0.11× 20‑day average
- Fundamentals: 3‑year record +21.7%/yr, high valuations (P/E 24.93, P/B 9.29)
- Macro: yields up modestly (3‑month +0.06, 5‑year +0.13, 10‑year +0.10), VIX 19.92 (elevated), no surprise data

<details><summary><b>News</b> — score +0.00</summary>

- [Grab These 4 ETFs to Own Apple Like Warren Buffett](https://www.tradingview.com/news/zacks:95a4c0a96094b:0-grab-these-4-etfs-to-own-apple-like-warren-buffett/)  
  <sub>TradingView, 4 hours ago</sub>  
  Warren Buffett, who passed away on Dec. 1, 2026, at age 96, leaves behind a legacy defined by concentrated bets on businesses he understood and trusted.
- [XLK Vs. IXN: Why Global Tech Could Pay Off In 2027 (NYSEARCA:XLK)](https://seekingalpha.com/article/4974556-xlk-vs-ixn-why-global-tech-could-pay-off-in-2027?source=feed_tag_etf_analysis)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  The iShares Global Tech ETF offers compelling global AI supply-chain exposure and potential outperformance versus the Technology Select Sector SPDR ETF.
- [8 Of 11 Sectors Fall Thursday As Cyclicals Lead](https://www.google.com/goto?url=CAESpAEBxCJF1569P5niyMFK3vMatQTBrJ7e1sVjOHXofdKBvSEvbRAx9jSOx756BqBd8M_xofULDmK-8G1-NBuWuXqSCf_9boUWk-N1CM_NOmU53Q9beIVp7SV-6PpJMlZkpaAkfqhCPlKqThLh6tDzt3u0gDUb7bakSEfzMz3cDSZ4VGF37FSUHNlr5YInxhiGdZiYxIGEqA6VZb2EsSTl5dsA9w_unQ&gsessionid=gDr6Kne7vGTIeI1YYXPPPdY9PJuUx_ZBLYd-v7Uw4j_VVw-Wt9yNCg)  
  <sub>Benzinga, 23 hours ago</sub>  
  Three sectors are higher and eight lower in Thursday's regular session, with cyclical sectors holding two of the top three positions.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 161.38 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 163.99 (-1.6%), 50d 179.31 (-10.0%), 200d 172.23 (-6.3%); 50d above 200d
Momentum: RSI(14) 43.6 | MACD -4.435 vs signal -5.669 (histogram 1.234)
Returns: 1d -3.4% | 5d +0.8% | 1m -8.6% | 3m -13.8%
52-week range: 127.50 - 202.00 (now 45.5% of the way up)
Volatility: ATR(14) 6.08 (3.8% of price) | annualised 20d 54.2%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

```text
Fund type: Technology
What it holds: P/E 24.93 | P/B 9.29 | P/S 7.19 | 3y earnings growth n/a
Yield: 0.5%
Three-year record: +21.7% a year | beta to the market 1.64
Cost and size: expense ratio 0.08% | net assets 110.05B
What it is made of: Stocks 100.0%, Cash 0.0%
Largest holdings: Apple Inc 17.4%, NVIDIA Corp 12.4%, Microsoft Corp 12.2%, Broadcom Inc 5.2%, Advanced Micro Devices Inc 4.3%
Sector mix: Technology 100.0%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 16d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 272.06M | fund size: 43.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no macro surprise, technicals lack decisive break, flows flat, modest analyst bullishness.

**Main reasons it gave:**
- US Treasury yields up modestly across the curve; VIX down but still elevated
- XLP price at 52-week high (93.00) with volume 0.10x 20-day average and MACD below signal
- Fund flows flat: share count unchanged (+0.0% week, +0.0% month)
- Analyst coverage 42.2% of fund, all buy ratings, weighted price target +4.2% above current

<details><summary><b>News</b> — score +0.00</summary>

- [Exchange-Traded Funds Lower, Equity Futures Mixed Pre-Bell Friday as OpenAI Revenue Concerns Pressure Tech](https://www.moomoo.com/news/post/1006715793/exchange-traded-funds-lower-equity-futures-mixed-pre-bell-friday)  
  <sub>Moomoo, 29 minutes ago</sub>  
  Thebroad market exchange-traded fund SPDR S&P 500 ETF Trust (SPY) was down 0.3% and the actively traded Invesco QQQ Trust (QQQ) was 1.3% lower in Friday's...
- [Notable ETF Inflow Detected - XLY, MCD, LOW, HLT](https://www.nasdaq.com/articles/notable-etf-inflow-detected-xly-mcd-low-hlt)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the State Street Consumer...
- [Which 3 ETFs Change How Much Tesla You Really Own?](https://www.google.com/goto?url=CAESnAEBxCJF11CWRXVqVOBSbxniBKY9KbELh6HulPO2VdKmEZ9UiVrjxSn3UE44-VLKfrBtSC7m2Yzdxg1tJRY0bqWw5P30juqjjpaUmZbbjT8RO6lyFahOEc2l0mEexB_N7TLPIVeIYCSI0U9U8ilEpv5ERwDAUk6J1DUri3RchYnUzi-78xlcRBK-rn8GFvPJBcEIaHBl3FXByy1t4Ek&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Owning Tesla directly means all of Tesla's own issues hit your portfolio without a cushion. Simply Wall St flags several, including weaker than expected...
- [DRFT ETF Holdings List — AMEX:DRFT](https://www.google.com/goto?url=CAEScgHEIkXX95_M4nT-ZvVOYXoxvxwU612rtkTT09OiIgWw4_lsYca6q-rDDinpub4aI0uE-g0PABq-TK5Cq0sChhvx2f9KVaAzoi_18pJKM6lo_3O6FISHNY-lK5_wRrj_HIxroFqLRocPpgxT2NoDxWDe3g&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>TradingView, 18 hours ago</sub>  
  Explore Sector Rotation Long/Short ETF holdings with weight, market value, and other helpful data to make more informed decisions for DRFT trading.
- [Ten consumer staples stocks with Strong Buy ratings before year-end (XLP:NYSEARCA)](https://www.google.com/goto?url=CAESpAEBxCJF1zFEWwBQVcC3TlG0jip6yV2qYv_Wc0-n_ux-F_7PGHyH80QbZ3yGxWHjKG3zzDgcfgNGlE8XZTC97-A_GkMFfP2P029IppB0iQ4ZaQQRqpJBoxCF3wcET5Eu7B7LAspGKhuNWDjQ50zElSUSQD_LfXXWAR4Mujm60hmWKiFUzETKT5augoD7oXg_L1SC6VZ-YJmKEAT5yanKD0494Z7kYw&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Seeking Alpha Quant rates 10 consumer staples stocks Strong Buy, led by Coty at 4.78; The Honest Company leads year-to-date gains at 77.91%.
- [January 2027 Options Now Available For Select Sector SPDR Trust - State Street Health Care Select Sector SPDR ETF (XLV)](https://www.google.com/goto?url=CAESrwEBxCJF1zoyCEPQjIyTlupGNMBvGPP_f81L-wnTC_31mKz5GX7Pcp2GY1uCe5jIwv4tCa3flaHsv9r39OJqFZjW9CL_cMCYq_PLc3av9xCrHSpZmQTkOMvINALQylCPf-nkZ9CIHuJVTAKdXCafBLfjZx34mNH7F1Nc5sInb4jCoRUYvAiApkDH3JPLzsbKzMQ7z6mFgZ9nvzHjx_5dIIj42JYl6Q04WpgB2udFQAxC&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Health Care Select Sector SPDR ETF (Symbol: XLV) saw new options become available today,...
- [3 ETFs That Hold Tesla In Very Different Ways](https://www.google.com/goto?url=CAESkgEBxCJF16MaI96RVXKDsmzqCCwx_M4cjHrvnnJ88t9pCuk-BOoyVxfoX4rYHKO2E4Sm0Vl6b-2BkD_tYemUAL1Itj1KDjLVQCbrVFaq0aB5zJIIRHeFOMMvBrg_CAidjNg4keeUsSmBZucR8LREif6R5NBIpnxx_1mRwdh7dK49Kx1ARCGevCaHPg_oFt_hh5fg_Q&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Owning Tesla directly means living with its full swings. Simply Wall St flags risks like weaker than expected deliveries in key markets and lower profit...
- [Webcast: From Permits to Purchase Orders: The 2027 Nuclear Outlook | ETF Trends](https://www.google.com/goto?url=CAESzAEBxCJF19-oOSnC7GkRZYTa8-HvWMD2YMTGYb4V5e5HkvRRZ4fR6A8U74ypjZK_xJk96DUVRbseiNUL3A5uRfJF8wEzFZlZ9hq6NzqSAN8dhcmn2r2TUGkUxyoO4JN1n2rQOCQH36eSwShke9EyXX4jiBd5u4wchO_L-jmHAN4Up6QZuBxxfpA9MWNJD5Mk_tyrL9a_huTkofOP7vGhAzS3d3mWwZO8VJyoOtcGt2_6VgvYHkJtNszuc8j__06RJMCbGYw_-xuHh8A03-U&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Advisor Perspectives, 23 hours ago</sub>  
  While nuclear equities took a breather in 2026, the sector saw strong fundamental momentum marked by regulatory reform, licensing progress,...
- [How Is Colgate-Palmolive's Stock Performance Compared to Other Consumer Defensive Stocks](https://www.google.com/goto?url=CAESqQEBxCJF1zIpBHveIoAoIOtDMiPPdJiwm9PWfwQ0dFQ5O4iiowKzdZPo8SFGOQfzx00H1K6vpiqELksd0Ld4QQLgKel1BozjZvHqhhuMqdBtlH2wD2Hhi0a4DhFUCgpeJeWLQRW3laTxZWfe88JJq6ep4pwUZp3EJs31FGciHzZSVLqBj0WrkPyfWsCJ8ZTCoeykVjE5jlm4bl8htRvh8i5AvAD63Wlgbq96&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Colgate-Palmolive has outperformed other defensive consumer stocks over the past year, and analysts remain moderately bullish on the stock.
- [These 10 healthcare stocks carry the highest Strong Buy ratings before year-end (XLV:NYSEARCA)](https://www.google.com/goto?url=CAES0AEBxCJF1yspBye4GuoLYPQ9G8VVgigzraKXsaBeZlsMdRQwYB2ngWEN0mdi_6KfBxG_sicIlxrvXeQi9d4pHzEl88qaXp0t_PTnDU2_Rs0urLvaz_DCfSd1lK-ENzOff-rCRP3FdvLCmcqRgwyhnfWrmUMD1dlQcunEv0o-Hyx1cZYWjUGEe9WsxzFVAN45WaeTYK68meddaMwptwg0L9Fug1H5O2oTPEOg90Er-dqzK0XzWcgpSiZl2no3QglFx76PGXeIy7ktax8rkj7b_qlV&gsessionid=O9egGY43KsOZtO-QNKZWAi47gkhmY6XKt4jbIA5ks6QQ4Byo4q0arA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Ten health care stocks top Seeking Alpha's Strong Buy rankings, led by Eton Pharmaceuticals at 4.99; Moderna is up 756.80% year to date.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 93.00 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 91.39 (+1.8%), 50d 87.97 (+5.7%), 200d 85.18 (+9.2%); 50d above 200d
Momentum: RSI(14) 61.3 | MACD 0.971 vs signal 1.085 (histogram -0.115)
Returns: 1d +1.4% | 5d +0.4% | 1m +1.2% | 3m +10.0%
52-week range: 76.62 - 93.00 (now 100.0% of the way up)
Volatility: ATR(14) 1.42 (1.5% of price) | annualised 20d 15.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.15</summary>

```text
Fund type: Consumer Defensive
What it holds: P/E 26.18 | P/B 4.97 | P/S 1.45 | 3y earnings growth n/a
Yield: 2.4%
Three-year record: +11.9% a year | beta to the market 0.35
Cost and size: expense ratio 0.08% | net assets 16.07B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Walmart Inc 11.5%, Costco Wholesale Corp 9.5%, Procter & Gamble Co 8.0%, Coca-Cola Co 7.4%, Philip Morris International Inc 5.7%
Sector mix: Consumer defensive 97.2%, Consumer cyclical 1.5%, Financial services 1.4%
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

<details><summary><b>What analysts and big funds say</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.25</summary>

```text
Rolled up from the 5 largest holdings, 42.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.76 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +4.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 210.17M | fund size: 19.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The analyst view is strongly bullish (100% buy rating and +8.7% price target) but there is no macro catalyst; fundamentals are solid (3‑year annual return +13.6% and low beta 0.39) while technicals show an uptrend but mixed momentum; fund flows are flat, indicating no net demand. Overall the signal remains neutral with modest bullish bias from analyst coverage and fundamentals.

**Main reasons it gave:**
- Analyst coverage: 100% buy rating and +8.7% price target
- Fund fundamentals: 3‑year annual return +13.6% and low beta 0.39
- Technical trend: price above 20‑day, 50‑day, 200‑day SMAs, up 14.4% YTD
- Macro: yields rising (10‑yr +0.10% week) and upward slope (+0.83 points)
- Fund flows flat: share count unchanged over 1 week and 1 month

<details><summary><b>News</b> — score +0.00</summary>

- [January 2027 Options Now Available For Select Sector SPDR Trust - State Street Health Care Select Sector SPDR ETF (XLV)](https://www.nasdaq.com/articles/january-2027-options-now-available-select-sector-spdr-trust-state-street-health-care)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Select Sector SPDR Trust - State Street Health Care Select Sector SPDR ETF (Symbol: XLV) saw new options become available today,...
- [DRFT ETF Holdings List — AMEX:DRFT](https://www.tradingview.com/symbols/AMEX-DRFT/holdings/)  
  <sub>TradingView, 18 hours ago</sub>  
  Explore Sector Rotation Long/Short ETF holdings with weight, market value, and other helpful data to make more informed decisions for DRFT trading.
- [Sector Update: Healthcare](https://www.google.com/goto?url=CAESfwHEIkXXWvVhsNfVmIutHS1LkgBf17k5jQJlgIDPIjkAv6DtI9K-whKfmFxL4sgbb8Tl5BPohir1LxvpmFY19Mpd9OI9gZl3gb6bWqiWsqjjvZ9TmfAPploq_bNDL0WhG7vR1_9N8nmQgm-w986JyTLkbpoGSxHLP7cnUa1pKGY&gsessionid=suLU4ZxrVNwB2koKKgP7k-VLBw0RK2FHKMS_xLzNeg4wWL5cn7aqqQ)  
  <sub>Moomoo, 17 hours ago</sub>  
  Healthcarestocks declined Thursday afternoon, with the NYSE Healthcare Index falling 1% and the State Street Health Care Select Sector SPDR ETF (XLV)...
- [These 10 healthcare stocks carry the highest Strong Buy ratings before year-end (XLV:NYSEARCA)](https://www.google.com/goto?url=CAESsAEBxCJF168XAkSHGSCypQSwj9sOrcp2tJRLdTvTNOpicMmUAXMQfMeLBF7jZUcgmp6cEWNYnoa4RqqewF_PIiLh2BmH3K8lHQzzRTh95anYWCyfLdrM5wmohARx7CLffOc_LIKCnnOe4yDk-4DutzyQXOlzvaIkdcrBxD_Ik-MY8NK3lNrvmBJDod4jht8sDg4svwPBXKYDuT1ePmh-TERd-98wu7Y35ne_RB5Lgc6byw&gsessionid=suLU4ZxrVNwB2koKKgP7k-VLBw0RK2FHKMS_xLzNeg4wWL5cn7aqqQ)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Ten health care stocks top Seeking Alpha's Strong Buy rankings, led by Eton Pharmaceuticals at 4.99; Moderna is up 756.80% year to date.
- [ETF diversification and hedging strategies to offset chip sector concentration](https://www.google.com/goto?url=CAESxwEBxCJF14KncXG62cuO9ABfq3JF4w3qVK3M1AoI6--Fpq257gjWpH9WKHHL9GYTxrZdtIeJh30zBpStQ7FejbXxgwyolvd3Aw5iuod-cCkphizTX-707uCgBa2jSz0SG1CHPy9LyiXjWGyYGu0vtOOto90j_E_Hqb9NEbnzouZ1wz1pulOB8VNOxUctQt5R9Irb7-HwUhaIGi_BO7mZoELQ--vxrQt17JGg4Os9c89AOVHTQdNmzPS2iaV1fe3axVxeaxUX1Gyq&gsessionid=suLU4ZxrVNwB2koKKgP7k-VLBw0RK2FHKMS_xLzNeg4wWL5cn7aqqQ)  
  <sub>Investing.com India, 18 hours ago</sub>  
  Investing.com -- The chip selloff has two causes. One is export-license rules for AI chips going to several countries, covered in an iShares Semiconductor...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 185.45 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 184.23 (+0.7%), 50d 179.10 (+3.5%), 200d 162.05 (+14.4%); 50d above 200d
Momentum: RSI(14) 55.8 | MACD 0.782 vs signal 1.081 (histogram -0.299)
Returns: 1d +1.6% | 5d +0.7% | 1m -2.2% | 3m +8.2%
52-week range: 142.84 - 189.66 (now 91.0% of the way up)
Volatility: ATR(14) 3.47 (1.9% of price) | annualised 20d 21.3%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

```text
Fund type: Health
What it holds: P/E 31.36 | P/B 5.05 | P/S 1.77 | 3y earnings growth n/a
Yield: 1.4%
Three-year record: +13.6% a year | beta to the market 0.39
Cost and size: expense ratio 0.08% | net assets 47.36B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Eli Lilly and Co 16.8%, Johnson & Johnson 9.8%, AbbVie Inc 7.7%, Merck & Co Inc 5.3%, UnitedHealth Group Inc 4.8%
Sector mix: Healthcare 100.0%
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
Rolled up from the 5 largest holdings, 44.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 16d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 197.42M | fund size: 36.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, no decisive technical breakout, flat fund flows, and only a moderate bullish analyst view covering just over half the fund. Overall call remains neutral.

**Main reasons it gave:**
- Macro: Treasury yields rose modestly, curve remains upward sloping, no policy surprise
- Technical: price above 20‑day, 50‑day, 200‑day SMAs but volume only 0.11× 20‑day average, no decisive breakout
- Fund flows: share count unchanged over the past week and month, indicating flat demand
- Analyst view: 100% buy rating covering 54.8% of weight, price target +13.7% above current

<details><summary><b>News</b> — score +0.00</summary>

- [Notable ETF Inflow Detected - XLY, MCD, LOW, HLT](https://www.nasdaq.com/articles/notable-etf-inflow-detected-xly-mcd-low-hlt)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the State Street Consumer...
- [3 ETFs That Hold Tesla In Very Different Ways](https://finance.yahoo.com/markets/stocks/articles/3-etfs-hold-tesla-very-121241820.html)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  Owning Tesla directly means living with its full swings. Simply Wall St flags risks like weaker than expected deliveries in key markets and lower profit...
- [Exchange-Traded Funds Lower, Equity Futures Mixed Pre-Bell Friday as OpenAI Revenue Concerns Pressure Tech](https://www.google.com/goto?url=CAESpwEBxCJF16H0Kq-nJ5fQ5VqAV7qr-MoIKEQt4_8r_p1ne6h4WWWqisY4t94RtiRer9DNT1WD8fMXI6QTFtvHO_2_cdZH3N7FKV5MA1N1l_Lc-EkC0U_5kwuO6jJg-iohbpSEOKeVZPwSrratBPGVD5cysUJgrdtaU52kqE3r5RWqJ-Z8CPuSF0tHMQQzwZjTz1lXq0cvtx-mLxzhC3jO1LhhpXNJRl5ZpA&gsessionid=F80SmKS_cbrqzbpUcpLgPRs-0Zw_xxJ_UJkuqpCJ6Hm2ZMx00u6eoQ)  
  <sub>Moomoo, 29 minutes ago</sub>  
  Thebroad market exchange-traded fund SPDR S&P 500 ETF Trust (SPY) was down 0.3% and the actively traded Invesco QQQ Trust (QQQ) was 1.3% lower in Friday's...
- [Which 3 ETFs Change How Much Tesla You Really Own?](https://www.google.com/goto?url=CAESnAEBxCJF16iwwoLdO4ZmJxHSVNdfpoIdj2eBxFTHvYl1Fzrfh-eZejyxDWmQr7UQQiI9X6yXmiVLTMSZlOr8a8cFBC021S0xn2UzhPd4uyVmP5ArK3HvgZjYWy5P_u2mfxre_AjcNBbRAvtk6jUgrAGxpv-TUvVsGuRONnFiiakhPrZ5pB4KEHMdadfSUkxq_jxCDmXqr0F6ptpfEXA&gsessionid=F80SmKS_cbrqzbpUcpLgPRs-0Zw_xxJ_UJkuqpCJ6Hm2ZMx00u6eoQ)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  Owning Tesla directly means all of Tesla's own issues hit your portfolio without a cushion. Simply Wall St flags several, including weaker than expected...
- [Firearm background checks soared after the Democrats' midterm election win](https://www.google.com/goto?url=CAESvgEBxCJF15UoSVD6132vMMgBDLfSHJQIT2fys0kri85LrlBgE9p1mGjU9UvnY8cTCHa5Qp0co0zOYDkV1_OtIaDjlGExImK-9LZfZXc9di4GsJkDmcakBhzMFob1k8RQVbgGwyGxYDh2Bm-TvU_MpEUWcFMjKSvDk1L9ZcguUm3sZYLeQqJyji8cQb_BlllKCGiuTR5xP-66y34B6GCrwMXMxhsYEJNRSw03JbvhjTUL9DgYFGRC2RbnCudyScoE&gsessionid=F80SmKS_cbrqzbpUcpLgPRs-0Zw_xxJ_UJkuqpCJ6Hm2ZMx00u6eoQ)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  U.S. firearm checks rose 24.9% year over year to 2504482 in November; analysts cite Democrats' midterm gains amid a 29% rise in adjusted checks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 120.72 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 119.03 (+1.4%), 50d 115.65 (+4.4%), 200d 115.46 (+4.6%); 50d above 200d
Momentum: RSI(14) 57.3 | MACD 1.211 vs signal 1.030 (histogram 0.181)
Returns: 1d -0.0% | 5d +0.6% | 1m -1.3% | 3m +5.1%
52-week range: 105.66 - 124.52 (now 79.9% of the way up)
Volatility: ATR(14) 2.39 (2.0% of price) | annualised 20d 26.6%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

```text
Fund type: Consumer Cyclical
What it holds: P/E 25.16 | P/B 5.69 | P/S 2.53 | 3y earnings growth n/a
Yield: 0.8%
Three-year record: +13.3% a year | beta to the market 0.97
Cost and size: expense ratio 0.08% | net assets 23.08B
What it is made of: Stocks 99.9%, Cash 0.1%
Largest holdings: Amazon.com Inc 22.0%, Tesla Inc 18.7%, The Home Depot Inc 5.7%, McDonald's Corp 4.6%, TJX Companies Inc 3.9%
Sector mix: Consumer cyclical 98.8%, Technology 1.2%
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
Rolled up from the 5 largest holdings, 54.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 16d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 120.25M | fund size: 14.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 68.04 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 70.23 (-3.1%), 50d 79.15 (-14.0%), 200d 89.12 (-23.6%); 50d below 200d
Momentum: RSI(14) 35.8 | MACD -3.028 vs signal -3.656 (histogram 0.628)
Returns: 1d -1.5% | 5d -2.6% | 1m -13.3% | 3m -29.4%
52-week range: 64.56 - 102.94 (now 9.1% of the way up)
Volatility: ATR(14) 2.15 (3.2% of price) | annualised 20d 37.3%
Volume: 0.02x the 20-day average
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
Three-year record: +13.0% a year | beta to the market 0.13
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
Weighted price target: +72.0% above the current prices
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
Share count change: 1 week: -5.4% (-34.37M) over 8d | 1 month: -3.8% (-23.77M) over 30d
Shares outstanding: 8.82M | fund size: 600.06M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.08 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 58.37 (+1.2%), 50d 59.32 (-0.4%), 200d 58.69 (+0.7%); 50d above 200d
Momentum: RSI(14) 52.8 | MACD -0.458 vs signal -0.680 (histogram 0.222)
Returns: 1d +0.8% | 5d +2.3% | 1m -4.5% | 3m -4.8%
52-week range: 52.81 - 62.64 (now 63.8% of the way up)
Volatility: ATR(14) 0.90 (1.5% of price) | annualised 20d 21.4%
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
Three-year record: +20.5% a year | beta to the market 0.71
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
Weighted price target: +12.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 94.80M | fund size: 5.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [What Does the iShares MSCI Japan ETF (NYSE Arca:EWJ) Offer as a Single-Country Japan Play?](https://kalkine.com.au/news/mutual-funds-etfs/what-does-the-ishares-msci-japan-etf-nyse-arcaewj-offer-as-a-single-country-japan-play)  
  <sub>Kalkine, 6 hours ago</sub>  
  What Does the iShares MSCI Japan ETF (NYSE Arca:EWJ) Offer as a Single-Country Japan Play?
- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://www.tradingview.com/news/stocktwits:0353c50bc094b:0-passport-portfolio-wall-street-weathers-nvidia-fallout-this-week-as-korean-stocks-lead-asian-peers-amid-ai-frenzy/)  
  <sub>TradingView, 8 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...
- [How Does the iShares MSCI EAFE ETF (NYSE Arca:EFA) Serve as a Cornerstone for International Diversification?](https://www.google.com/goto?url=CAES0wEBxCJF12PHHg2gOv3Au8bJzRYbD1LpEX3HqmN2nuj6dfrhzo2quOty4GIcoQtaU6Xl3hZlYWRzIGfDaVvbHneebxM1BcAFAjvXqZ_0XhctGSyqgsG1kLat4B7lpTsPJjR3CbqvUqJSUJJmQ3YJw3H8Cq09Jbnt1dY1uoCa4lK2Zu2vHWNc6nAfncOAtWkt7rEn8iWiWdT7hLVY-kq1sAUhbVvIXJ15oxNdl_yKlNBdhF4axl-AX47iLjlmCVkaSIj5_Y21hobATpF9JaV7sSluIEOG&gsessionid=HSw5xHpLUKrWAafMiVGkxlhzZo826lXVBT8lPAMjyuSpfeQN1KX25A)  
  <sub>Kalkine, 6 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does the iShares MSCI ACWI ex U.S. ETF (NASDAQ:ACWX) Cover Developed and Emerging Markets?](https://www.google.com/goto?url=CAESwwEBxCJF1-2FTFasCPeqwp7VSkaKu_ZX9R5DH5SgrWeIR-bB53SbjBByotlOET3H8yOZmFauGcMXLiVPRZnGG3RdQBsd--fnqYou26_-487B4XMhi5wWFguCFSXkUbvn5E6DSzpeKjysUwUWxykvYHWOuw9rVhLVCdqiCdOc-QZoRmLdeV2yiBIH9mB3nCfAet3A3WP_Rtg-SVMHm7rT2oi0yDLIh5FOj30hfEVrlB-ywnS9NVQINhanNS2j4NCdPSYFAWk&gsessionid=HSw5xHpLUKrWAafMiVGkxlhzZo826lXVBT8lPAMjyuSpfeQN1KX25A)  
  <sub>Kalkine, 6 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Growth Characteristics Does the iShares MSCI EAFE Growth ETF (Cboe BZX:EFG) Target in International Markets?](https://www.google.com/goto?url=CAES2AEBxCJF175Cg4JxvtZodxhm-JGDTckQZAn9DMCSb8oafU4rchVA25yrjy80S_EMPLK3Kg6iVywrlHh6R8B2GsS71SHHNnzIejZN02ml2QRQOIUem4EiKNqCC6nvs8kSmD6VjKjci88ii_I0gug4L8j-V2CvgXO4gKcpzNnOxUn3D8nom_HOlYPJBhUsmbIztshtHOuK3iYKx--crWOgPIqyvGoo7eleypfoUCMCS50DrHCZhUHMjnSvn9fWSbhyAbyO82DbEy35hqpmdUMyq6X4Cbmnyur3IFQ&gsessionid=HSw5xHpLUKrWAafMiVGkxlhzZo826lXVBT8lPAMjyuSpfeQN1KX25A)  
  <sub>Kalkine, 6 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does the iShares MSCI ACWI ETF (NASDAQ:ACWI) Capture the Global Stock Market in a Single Fund?](https://www.google.com/goto?url=CAESyQEBxCJF10pFxIKhiEkMvpniRu3RkmNUqSSDkAwSBYtt-wHZGAUVahQE01vf4WH_GgVumGuda04Sl0O1mpZDyEeKTmMxtYUw2MarazoGoI0nzawJGoCBfTMjDeijxHmNAZwOklm5fu06uR04Gx2Vcy9UcG6era4kFsqJGGLx5tC2FBpt_IbCXfkzHfzMZdy1FxuwRAmkKjpuZIIF9h-x3hwp2LV9Ix9MzREkoaPRGm-fNakG7MRfCQ4EiX_PRQIWnlfTHYYDvJHSvb4&gsessionid=HSw5xHpLUKrWAafMiVGkxlhzZo826lXVBT8lPAMjyuSpfeQN1KX25A)  
  <sub>Kalkine, 6 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does the iShares MSCI Emerging Markets ETF (NYSE Arca:EEM) Provide Access to Developing Economies?](https://www.google.com/goto?url=CAESzQEBxCJF13gdqfTc7xVlMfJ3xj-w-kHcU65I7FOQA1m4Rp1BkzoucJoxtmmepKLmp86iCS9QGzY8YczeUySra8hHt5S7ch-HY4N7-b95a8o41xEL4unBRiWuOLmH9wp7x0YWn5BYKN_xikQz2Rvl0Of_oBVrv_lUTI76mXGRmu9xXoByZqeTTpAQc2CtlXawGSMtVodjJgjYsfqdqpwEUGr8R4V-MvIvzk1helQA1yPr7sgGudpKW-DvaghTrSrEMHubuEHrpFUEoh99wjNI&gsessionid=HSw5xHpLUKrWAafMiVGkxlhzZo826lXVBT8lPAMjyuSpfeQN1KX25A)  
  <sub>Kalkine, 6 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.04 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 89.37 (+1.9%), 50d 93.20 (-2.3%), 200d 92.00 (-1.1%); 50d above 200d
Momentum: RSI(14) 51.3 | MACD -0.658 vs signal -1.332 (histogram 0.674)
Returns: 1d -0.9% | 5d +2.2% | 1m -3.0% | 3m -7.4%
52-week range: 79.74 - 99.32 (now 57.7% of the way up)
Volatility: ATR(14) 1.64 (1.8% of price) | annualised 20d 30.3%
Volume: 0.03x the 20-day average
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
Three-year record: +16.4% a year | beta to the market 0.88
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
Weighted price target: +16.9% above the current prices
Holdings read: 8306.T, 7203.T, 6758.T, 6501.T, 6098.T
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 227.85M | fund size: 20.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.37 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 57.92 (-1.0%), 50d 58.07 (-1.2%), 200d 58.20 (-1.4%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -0.331 vs signal -0.365 (histogram 0.034)
Returns: 1d +0.2% | 5d -0.3% | 1m -2.8% | 3m -8.6%
52-week range: 51.63 - 63.23 (now 49.5% of the way up)
Volatility: ATR(14) 0.90 (1.6% of price) | annualised 20d 23.7%
Volume: 0.17x the 20-day average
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
Ratings by weight: buy 68.2% | hold 31.8% | sell 0.0% (mean 2.30 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 37.35M | fund size: 2.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Opinion: There are now enough ‘buy’ signals to bet on a stock market rally — but there’s one problem](https://www.marketwatch.com/story/there-are-now-enough-buy-signals-to-bet-on-a-stock-market-rally-but-theres-one-problem-f33f1283)  
  <sub>MarketWatch, 5 minutes ago</sub>  
  Some recommendations to take advantage of the “buy” signals for the S&P 500 and other stocks using options.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 3 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 31.27 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 31.29 (-0.0%), 50d 35.64 (-12.3%), 200d 36.52 (-14.4%); 50d below 200d
Momentum: RSI(14) 43.2 | MACD -0.928 vs signal -1.356 (histogram 0.427)
Returns: 1d -0.3% | 5d -5.6% | 1m -3.0% | 3m -17.4%
52-week range: 28.54 - 43.54 (now 18.2% of the way up)
Volatility: ATR(14) 1.05 (3.4% of price) | annualised 20d 48.4%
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
Three-year record: +3.7% a year | beta to the market 0.76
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
Weighted price target: +36.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 200.55M | fund size: 6.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Russia not serious about Ukraine peace deal, Rubio tells NATO - report](https://seekingalpha.com/news/4679431-russia-not-serious-about-ukraine-peace-deal-rubio-tells-nato?utm_source=feed_news_all&utm_medium=referral&feed_item_type=news)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Marco Rubio told NATO diplomats Russia isn't serious about peace talks with Ukraine, The Wall Street Journal reports, citing officials.
- [Bitcoin Price Plummets 12 Percent to IDR 963 Million Today, BTC Pressured by Quantum Security Concerns](https://aktualita.co/en/economy/bitcoin-price-drops-quantum-security-concerns)  
  <sub>Aktualita.co, 13 hours ago</sub>  
  Bitcoin's price fell 12 percent today to IDR 963 million per coin, pressured by quantum security concerns, crypto market liquidations, and ETF flows.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.11 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 70.61 (+5.0%), 50d 69.81 (+6.2%), 200d 75.38 (-1.7%); 50d below 200d
Momentum: RSI(14) 63.4 | MACD 0.693 vs signal 0.128 (histogram 0.565)
Returns: 1d +0.5% | 5d +5.3% | 1m +4.5% | 3m -1.4%
52-week range: 66.17 - 84.41 (now 43.6% of the way up)
Volatility: ATR(14) 1.62 (2.2% of price) | annualised 20d 28.8%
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
Three-year record: +22.5% a year | beta to the market 0.99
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
Weighted price target: +12.4% above the current prices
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
Share count change: 1 week: -6.4% (-846.83M) over 8d | 1 month: +197.5% (8.27B) over 30d
Shares outstanding: 168.14M | fund size: 12.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Meta Brings $299 Muse Charm Device To Retail Stores, Limits Availability To US Adults](https://www.tradingview.com/news/stocktwits:cd0487e50094b:0-meta-brings-299-muse-charm-device-to-retail-stores-limits-availability-to-us-adults/?mobileapp_new=true)  
  <sub>TradingView, 23 hours ago</sub>  
  Meta Platforms (META) on Thursday brought its $299 Muse Charm to Meta Lab stores, marking the retail debut of its first dedicated device for the Muse...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 109.49 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 106.75 (+2.6%), 50d 107.62 (+1.7%), 200d 111.66 (-1.9%); 50d below 200d
Momentum: RSI(14) 56.5 | MACD 0.668 vs signal -0.034 (histogram 0.702)
Returns: 1d +0.8% | 5d +1.9% | 1m +4.3% | 3m -2.3%
52-week range: 99.90 - 120.08 (now 47.5% of the way up)
Volatility: ATR(14) 2.37 (2.2% of price) | annualised 20d 26.8%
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
Three-year record: +17.9% a year | beta to the market 0.80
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
Weighted price target: +28.3% above the current prices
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
Share count change: 1 week: -5.5% (-1.24B) over 8d | 1 month: -13.6% (-3.35B) over 30d
Shares outstanding: 194.06M | fund size: 21.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Utilities Select Sector SPDR ETF (XLU) options chain](https://au.finance.yahoo.com/quote/XLU/options/?date=1860451200&straddle=false&type=all)  
  <sub>Yahoo Finance Australia, 24 hours ago</sub>  
  View the basic XLU option chain and compare options of State Street Utilities Select Sector SPDR ETF on Yahoo Finance.
- [Cadiz heads most-shorted utilities under $2B market cap (XLU:NYSEARCA)](https://seekingalpha.com/news/4679249-cadiz-heads-most-shorted-utilities-under-2b-market-cap?source=generic_rss)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Renewable electric utilities were the most shorted in the utility sector below the $2B market cap category in November, with two out of the top five being...
- [Oklo tops most-shorted utilities over $2B market cap (XLU:NYSEARCA)](https://www.google.com/goto?url=CAESlQEBxCJF10j9qLVSta9apYfot52W7oR8Zo40KJhsa-8Skw-n-mJzhwtNKU5XmXV8YfgSYHWvhO4StxDc_oNF13DZTsHWiOjxZiToO5RaYkCHJEO88tlAW6B-vRWpbihL-ovOxVjqKMEXLGjxMqPeydDu8yCKH69dC-gmg5nXAkYDkie4oGDf1pC8ZrQOe9FZQHWXqL9jIA&gsessionid=Ae16GWET4V8k7bdC-ajP5NdTCBluerR8U15mo-__lur3cuCvm87_dg)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Oklo leads utilities above $2B in market cap for November short interest at 20.72%, followed by Brookfield Renewable at 12.03%.
- [ETF diversification and hedging strategies to offset chip sector concentration By Investing.com](https://www.google.com/goto?url=CAESyAEBxCJF165skDN06h4JA35fED1SofWUaO-5qgbEzrY_MS0-aCvMd8ptnyqGXDaXyfSyhhzsQ3M4E_pRPDUfERKUxBJQVKtn0iHPPOiiteGFHLMpN71gZaq7WftiuHlw61BQt-bvT3-y2bjW8-E6qrQzSrXJR3Cbi9PuHnPD31FALtQk1KpMh0ZJi3sVsGnuw-U4wo0_w8nESHHpOTYcLP5RpJxA-DRCs74KQhQSOxsl5PcOH4mIABH5hv-0VbWgRSPwEG5-2tJIxQ&gsessionid=Ae16GWET4V8k7bdC-ajP5NdTCBluerR8U15mo-__lur3cuCvm87_dg)  
  <sub>Investing.com Australia, 18 hours ago</sub>  
  Investing.com -- The chip selloff has two causes. One is export-license rules for AI chips going to several countries, covered in an iShares Semiconductor...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.73 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 43.73 (+2.3%), 50d 42.50 (+5.3%), 200d 44.29 (+1.0%); 50d below 200d
Momentum: RSI(14) 66.7 | MACD 0.435 vs signal 0.361 (histogram 0.074)
Returns: 1d +0.2% | 5d +2.3% | 1m +2.6% | 3m +3.8%
52-week range: 39.25 - 47.73 (now 64.6% of the way up)
Volatility: ATR(14) 0.57 (1.3% of price) | annualised 20d 12.8%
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
Weighted price target: +8.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 163.27M | fund size: 7.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Gold (GLD) · Commodity — BULLISH, confidence 0.30

**Result:** REJECTED · no room for commodity fund GLD under its 4% cap or the sleeve budget limit: equity 98851.56, price 340.23, existing exposure 0.00, headroom 42.93

**In the model's own words:** no explanation. It wrote only “BULLISH”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Inflation 3.7% YoY, well above market's 10‑year inflation expectation of 2.1% (material surprise)
- CFTC data shows net long 27.1% of open interest, up 1.9% week‑over‑week (modest bullish positioning)
- Cost of holding near zero (-0.2% annual) indicates minimal drag (neutral to bullish)

<details><summary><b>News</b> — score +0.00</summary>

- [Buy Gold Now? What $1 Million In GLD Became](https://finance.yahoo.com/markets/commodities/articles/buy-gold-now-1-million-110457216.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Is now a good time to buy gold? Nobody can tell you where gold goes next, but 20 years of history show what owning it actually feels like, and that is the...
- [Gold, Silver Prices Rebound Amid Bitcoin Crash: Peter Schiff Says 'Markets Are Finally Acting Rationally Again'](https://www.tradingview.com/news/stocktwits:424bd621a094b:0-gold-silver-prices-rebound-amid-bitcoin-crash-peter-schiff-says-markets-are-finally-acting-rationally-again/)  
  <sub>TradingView, 13 hours ago</sub>  
  The precious metals trade is picking up steam again as investors flock to safe-haven assets amid a massive selloff in cryptocurrencies.
- [GLD NTA 03-12-2026 $3.55731](https://www.google.com/goto?url=CAESggEBxCJF13wkpWA5ZsEfT8qlxH0HwlRyATl4V70OJ5eXt4JtKA_90h6X91kz6-7Iz_ZuuGS6vMSzMSEW4zzkT_125AnjB9_rrtnLXBswmFwZA8Rv8XnZA8qFA-d33SyM70CTAi7Cv0PElb5uEPP4i7BXRMeKTKPzN163oH0jlwRkNusi&gsessionid=izP1muHXnRXM1ZnoeEaCSKM08deSY0KJJsYaoDv4sxww6fSWehUPIA)  
  <sub>BusinessDesk, 12 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 03-12-2026 $3.55731. Financial updates and company disclosures on BusinessDesk.
- [Gold rallies as cryptocurrencies slump, oil prices slide (GLD:NYSEARCA)](https://www.google.com/goto?url=CAESmQEBxCJF1zC5c9_qeA6wFVyDNWO9Xv5yb76NDNtYsKaKOgoV782nlCZO0jo0q90GFpbu-htM4ww2k1NcHJLmFgwMM5D5UCqbwZ4dPmYo_DnOSrdhHo3Iw4NtkYdNZkTNvvjX6Nz7_tVVK7rzYTPiNF-7e3VJTjN1BeTothIxn6cqsI47xWUzOASwHFq_VpsmkotTGHAJEbhskqk&gsessionid=izP1muHXnRXM1ZnoeEaCSKM08deSY0KJJsYaoDv4sxww6fSWehUPIA)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold futures jumped, extending earlier gains as a slump in cryptocurrencies sparked safe-haven flows into bullion and lower oil prices eased some concerns...
- [VanEck Gold Miners ETF (GDX) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXX6Oy0YJhFc2aRfAd1Vy9o9Y6Jl10HxKuE10V74_oVgvklXLQycfMnCWFi_T17co7P2-uGBoGBaamAhMnRf4dk-MsW-6ZGccUrYwAdjEo3T26ezzynfZ2gdtXAfamGLw&gsessionid=izP1muHXnRXM1ZnoeEaCSKM08deSY0KJJsYaoDv4sxww6fSWehUPIA)  
  <sub>Yahoo Finance Singapore, 16 hours ago</sub>  
  Find the latest VanEck Gold Miners ETF (GDX) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [JPMorgan says bitcoin short covering has begun after 'extreme' bearish positioning](https://www.google.com/goto?url=CAEStAEBxCJF18p7nyn6XhkbIifGELhL3yJrBYDEJZk5Tn9yPjYpP-GYoqBLBKaMrGoH_lkdo2sjcLJqz90COHw5Sl1qGrWaSHLoomaa3bXjg1AIxg8q7rizOP0hKPdRTVTqNSeJIz7twrV3UOc2W00b7WfHh4lpeuMZqHapZpG6BGI0n9IbLjMwJqupoS005flK3iUMhUBi9Hgiswmj1i-gMwdbFihRf-JWcDWNZjdgWCL9MRg6Ij0&gsessionid=izP1muHXnRXM1ZnoeEaCSKM08deSY0KJJsYaoDv4sxww6fSWehUPIA)  
  <sub>The Block, 18 hours ago</sub>  
  JPMorgan said short covering and signs of easing ETF outflows could help bitcoin and gold recover in the near term.
- [With Gold Suffering, Its 4th Biggest Drop Since Bretton Woods, What Are The Next Steps?](https://www.google.com/goto?url=CAEStQEBxCJF199VCdrZ3JR9w-e3VYblp-nMBeQC6OCaNyQiszx4IPhdQSOX4WoV6QCX3uN2O6mOUxediHx9K1Fj74UqGVu5NJX05KFG8kdo4Kv46QKmZDypTBU-reR11TCi4cpGxnq6m3ITcyOV9FWP7dKJQ_8XwEYhnm6NOkOJmgcgiEyKpiuD-2Qr1iDBZ2S_DxprjBjpJ8xjW5i3-dcPSgC7CXznFDLyljTTqEwfQiM9tRC0c1wq&gsessionid=izP1muHXnRXM1ZnoeEaCSKM08deSY0KJJsYaoDv4sxww6fSWehUPIA)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Gold's decline of more than 34% in 2026 presents an attractive long-term asymmetry, with structural fundamentals strengthening despite weak prices.
- [JPMorgan Sees Short-Covering Support for Bitcoin and Gold Rebound](https://www.google.com/goto?url=CAESagHEIkXXLgenp0_fZ0xysfTr5_dutkztLyp6PFR79T6qUOv4CKiZpT9qw6ivuP4P7UUG4Xwm_BqpZh3qoxOyz7EjNktrWxuqDNiUniGtNTkIXjth_qPE2F5cKusqB3fu75F7iQ49CZuVYpY&gsessionid=izP1muHXnRXM1ZnoeEaCSKM08deSY0KJJsYaoDv4sxww6fSWehUPIA)  
  <sub>www.tokenpost.com, 18 hours ago</sub>  
  JPMorgan said short covering and steadier exchange-traded fund flows may support a short-term rebound in Bitcoin (BTC) and gold after momentum traders built...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 341.83 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 345.24 (-1.0%), 50d 363.74 (-6.0%), 200d 400.18 (-14.6%); 50d below 200d
Momentum: RSI(14) 45.0 | MACD -9.003 vs signal -10.432 (histogram 1.429)
Returns: 1d -0.3% | 5d +2.2% | 1m -8.2% | 3m -16.0%
52-week range: 322.87 - 495.90 (now 11.0% of the way up)
Volatility: ATR(14) 7.49 (2.2% of price) | annualised 20d 30.8%
Volume: 0.17x the 20-day average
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
Cost of holding this fund instead of gold itself: -0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.0%, commodity -16.2%, gap +0.3% | 6 months: fund -13.7%, commodity -14.1%, gap +0.4% | 12 months: fund -11.6%, commodity -11.4%, gap -0.2%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

```text
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 27.1% of open interest (373,563 contracts)
Change on the week: +1.9% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 8d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 260.30M | fund size: 88.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sugar (CANE) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Positioning: net long 13.8% of OI, down 2.6% week-over-week
- Cost of holding: -7.0% annual cost (heavy roll cost)
- Fund flows: 1‑month inflows +16.4% (share count up 8.35M)
- Macro: yields up, dollar index +0.93% week, inflation 3.7% (above target)
- Technical: price above 20‑day SMA (+0.8%) but below 50‑day SMA (-4.0%); RSI 47.8; MACD negative

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 11.01 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 10.92 (+0.8%), 50d 11.46 (-4.0%), 200d 10.42 (+5.7%); 50d above 200d
Momentum: RSI(14) 47.8 | MACD -0.109 vs signal -0.163 (histogram 0.054)
Returns: 1d +0.4% | 5d -3.0% | 1m -0.8% | 3m -3.6%
52-week range: 9.02 - 12.47 (now 57.6% of the way up)
Volatility: ATR(14) 0.21 (1.9% of price) | annualised 20d 31.5%
Volume: 0.05x the 20-day average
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
Cost of holding this fund instead of sugar itself: -7.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -3.6%, commodity +0.6%, gap -4.2% | 6 months: fund +14.2%, commodity +28.5%, gap -14.3% | 12 months: fund +14.7%, commodity +21.7%, gap -7.0%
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
Share count change: 1 week: -2.5% (-1.54M) over 8d | 1 month: +16.4% (8.35M) over 30d
Shares outstanding: 5.38M | fund size: 59.19M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals weak but no decisive break, heavy cost of holding and large outflows suggest bearish pressure but not a material catalyst; overall timing call remains neutral.

**Main reasons it gave:**
- Fund flows: -18.4% share count over past month
- Cost of holding: -9.4% annual cost vs corn
- Technicals: price below 50‑day (17.85) and 200‑day (18.16) SMA, low volume (0.04× 20‑day avg)
- Positioning: net short 4% of OI, down 2.2% week‑over‑week

<details><summary><b>News</b> — score +0.00</summary>

- [Corn Slipping Back to Start Friday](https://www.barchart.com/story/news/9140244/corn-slipping-back-to-start-friday)  
  <sub>Barchart.com, 1 hour ago</sub>  
  Corn prices are down 1 to 2 cents early on Friday morning. Futures saw firmer trade on Thursday, with most contracts closing within a penny of unchanged.
- [CXRN Price History for Teucrium 2X Daily Corn ETF](https://www.barchart.com/etfs-funds/quotes/CXRN/price-history)  
  <sub>Barchart.com, 17 hours ago</sub>  
  The historical data and Price History for Teucrium 2X Daily Corn ETF (CXRN) with Intraday, Daily, Weekly, Monthly, and Quarterly data available for...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 17.52 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 17.23 (+1.7%), 50d 17.85 (-1.8%), 200d 18.16 (-3.5%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD -0.078 vs signal -0.186 (histogram 0.108)
Returns: 1d -0.2% | 5d +0.3% | 1m +0.7% | 3m -12.7%
52-week range: 16.47 - 20.29 (now 27.5% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 15.7%
Volume: 0.04x the 20-day average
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
Cost of holding this fund instead of corn itself: -9.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -12.7%, commodity -9.2%, gap -3.5% | 6 months: fund +2.7%, commodity +11.4%, gap -8.7% | 12 months: fund -1.6%, commodity +7.8%, gap -9.4%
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
Share count change: 1 week: -3.1% (-3.37M) over 8d | 1 month: -18.4% (-24.17M) over 30d
Shares outstanding: 6.10M | fund size: 106.87M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro surprise: inflation 3.7% in line with expectations, Fed target unchanged
- Positioning: net long decreased 1.1% week, short side crowded (2% percentile) indicating modest bearish sentiment
- Cost of holding: -5% annual drag, penalizing long exposure
- Technical: price below 20‑, 50‑ and 200‑day SMAs, low volume, no decisive break

<details><summary><b>News</b> — score +0.00</summary>

- [WisdomTree Launches Efficient Copper Plus Copper Miners Fund (CPMN)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b12d44964914c459692b5e543ebd16c&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fwisdomtree-launches-efficient-copper-plus-110000607.html&c=11086768653095232885&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  The launch of CPMN builds on WisdomTree's commitment to developing capital-efficient ETFs that give investors new ways to access established markets. Read more about the WisdomTree Efficient Copper ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 33.39 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 34.86 (-4.2%), 50d 37.68 (-11.4%), 200d 37.81 (-11.7%); 50d below 200d
Momentum: RSI(14) 35.1 | MACD -1.401 vs signal -1.460 (histogram 0.058)
Returns: 1d -1.1% | 5d +0.4% | 1m -13.5% | 3m -16.4%
52-week range: 32.35 - 41.43 (now 11.5% of the way up)
Volatility: ATR(14) 0.78 (2.3% of price) | annualised 20d 31.8%
Volume: 0.04x the 20-day average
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
Cost of holding this fund instead of copper itself: -5.0% a year -- a steady drag
Measured: 3 months: fund -16.4%, commodity -14.7%, gap -1.7% | 6 months: fund -12.3%, commodity -10.1%, gap -2.2% | 12 months: fund +1.1%, commodity +6.0%, gap -5.0%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 8.0% of open interest (293,181 contracts)
Change on the week: -1.1% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -4.0% (-27.43M) over 8d | 1 month: +9.2% (55.41M) over 30d
Shares outstanding: 19.71M | fund size: 658.02M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material policy surprise, data release, or decisive technical break; macro and technical indicators are mixed, leading to a neutral stance.

**Main reasons it gave:**
- Silver ETFs fell up to 7% as stronger dollar pressured metal prices (News)
- Price below 20‑day, 50‑day and 200‑day SMAs indicating downtrend (Technical)
- US dollar index up 0.93% on the week, supporting higher yields (Macro)
- CFTC data: net short 0.8% of OI, short positions decreased 1.8% (Positioning)
- Cost of holding fund is -1.4% annual drag versus physical silver (Cost of Holding)

<details><summary><b>News</b> — score +0.00</summary>

- [Gold and silver ETFs tumble up to 7% as metal prices resume their decline. What should investors do?](https://economictimes.indiatimes.com/mf/mf-news/gold-and-silver-etfs-tumble-up-to-7-as-metal-prices-resume-their-decline-what-should-investors-do/articleshow/136446987.cms?UTM_Source=Google_Newsstand&UTM_Campaign=RSS_Feed&UTM_Medium=Referral)  
  <sub>The Economic Times, 6 hours ago</sub>  
  Gold and silver ETFs fell up to 7% as a stronger dollar and profit booking dragged bullion prices lower. Experts weigh in on the correction, precious metal...
- [Silver Rate Today in Saran (04 Dec 2026)](https://www.kotakneo.com/silver-rates/silver-rate-today-in-saran/)  
  <sub>Kotak Neo, 5 hours ago</sub>  
  Today's silver price in Saran is ₹1,94,100/kg or ₹1,941/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [Silver ETFs plunge over 4%, gold ETFs fall nearly 1% as bullion prices tumble ahead of US jobs data](https://www.google.com/goto?url=CAES3QEBxCJF19kZER0eMVoakgLxuwmh_lz6PGPu4Gygvj-ALWdkOdZ5Yvd6HFo9OQErMZnqQ8ptTYsnBeeJMloF2hoVTPGG1t2h_N_c1krV6vSr2DbuHfhXQ_iUvM6RXBfbA6rfTjygcY_xOGokUmJZK1v5OsGNTYT04UOoMcxloXQnM4aDwsPFpO1SHNVvcc-CYEPyRSB0m962Nr0VMDyo_jWSyssTUMD5jzAnlbgGkLzWtzHp5NiT5G95_vtoqU_wPTPwCPoACD3k609wlXFuu4zfTpuWjNlb4L6SSYO2yQ&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Moneycontrol.com, 6 hours ago</sub>  
  Gold and silver exchange-traded funds (ETFs) came under selling pressure on Friday, as international precious metal prices declined sharply amid renewed...
- [Nippon India Silver ETF FOF - IDCW Payout](https://www.google.com/goto?url=CAESlgEBxCJF12UMq2vk-8ehekz3D-xEza61talhINoo3g2I70RS6nYoTVWc5i5BVgtte0CL3oQk0OaikYAbhxj3OoSS91vBGt62sC8qCQAHn-0P0MOW2WBKxNUBEIWrevrpBU4Sn0ebNecnOTUtnQWblE1xHr9czqceKVM6TLqYUFZlnHmvZjnjdX9eWhOjopjVVkJqjcB-C04&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Alice Blue, 20 hours ago</sub>  
  Nippon India Silver ETF FOF - IDCW Payout expense ratio, returns portfolio and risk level. Invest online with Alice Blue.
- [Gold, Silver Prices Rebound Amid Bitcoin Crash: Peter Schiff Says 'Markets Are Finally Acting Rationally Again'](https://www.google.com/goto?url=CAES5AEBxCJF1wSjiJoQmzuT1aonoTTcoLm2fQwWWHFhv2smmhV84NklOkST4flENtUE5pCP6ZitYrdfxsFXtm5HZZvYZO4yxT5x_Yn7O3tWAAn1o3T_NQAa8PHybZ7bFAfcY-o37WDOJIwZQPN-gSwAmCkbApxPLWRA-5duufmKnFxHugon4W2e8alNs2Pz6XDPVoCu83YOSN5as6MfgaZ47ydAiuOBUFeYObSWNoj_LQAKUrMsb9a3-isgwsR1n8QPdWnHh2LP2UIs8ObfTyqJWuVpaPyOlk9eCFBQhqlKv2KQcOrM9qE&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>TradingView, 13 hours ago</sub>  
  The precious metals trade is picking up steam again as investors flock to safe-haven assets amid a massive selloff in cryptocurrencies.
- [VanEck Gold Miners ETF (GDX) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXCNWhVbZxaA2p7uUYbWth9DVbBbuvwjvOfTbdNL09QcIsAASitzm1LuZ-SV-NEHhgXjO0obnMkhWzWOAML-TZgYQlH7SHsNcYZGI5TRg5b9Y8YBtLR5X_UtBLTLGM&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Yahoo Finance Singapore, 16 hours ago</sub>  
  Find the latest VanEck Gold Miners ETF (GDX) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Silver Elephant Mining Corp. (ELEF.TO) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZgHEIkXXtkbU7IcreqAvYFK1x1edaQsDyyzsdCBsqlmiqB23RVJOsiE1JeIPqf2Y5qgWVDc3DPjqs1jD8W53uLDZJBnPoPuAxJx-7V08whPiynCKS6ml2BAInyE15uFYhUWwbls9NA&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest Silver Elephant Mining Corp. (ELEF.TO) stock quote, history, news and other vital information to help you with your stock trading and...
- [Tata Silver ETF (TATSILV.NS) Seasonal returns chart](https://www.google.com/goto?url=CAESdQHEIkXXqDMEUPtpiKzrPqkyyMLL8tvJyAk88YiPF7r_R89AW4iE7NzHVGdT4IFR4mheHK3JiDz3gz8RpGfsmOJMnDcC0nBm2g1cFliYHewmvRpiIG3QbtsmJZWomJvHjefjjiYNAytvTkMiNCqMWLqft2qL7g&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Yahoo Finance Australia, 23 hours ago</sub>  
  Tata Silver ETF (TATSILV.NS) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [Rich TV: Gold, silver and AI stocks to watch in December | 2026-12-03 | Investing News](https://www.google.com/goto?url=CAESpQEBxCJF13aTexA53Jh1aaUlqA4hT9pUIYd0wnySjsFc3yxgNjLnXE9aEWcusGVdKvnSXY3jklTkwKFFER0UzbDrE4NzB7fW2aTZJ71pd3YsQQg3lFKnyd60fMKSqDBxD3L8vUhSfWBx39NWbU-qeoCSiJUaSwf27EvxJwICOZWycZlxmB57zUUr1_KESc2csnEkv_xMSfdSYI8bbXdS_CxOfgqxNY0&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Stockhouse, 19 hours ago</sub>  
  Rich TV host Richard De Sousa is watching six precious metals stocks and a leveraged gold miners ETF as gold and silver show signs of recovery.
- [Silver ETFs tumble over 4% as strong dollar, AI concerns weigh on precious metals](https://www.google.com/goto?url=CAESzQEBxCJF13pfPQTRHIXD7nmvFprbFYTbpZ3NF6Ccf07HDTEj3w-ZWiM2SETWGYr2xZ0X7Fzmdz1bUT-5wcQgud9yTepWEJDXtf55BdmsRPoWPiyYlvMjYXLuhUKOu_ZXeIQhIBauD4plpsDCzwaNL3NL4zqPMKzgsURd1bklMvRr9nLDTusx2Jij8cRQ9yG_0Vc6V7WVzZPyN5qbsX6dZx0ZL9_A0yJJfKyWDnoO_m0kTBaSwgJi73DFSE6CEku_MNBzryIgq74oiPtooRkw&gsessionid=ydoc1VeOH4U15CjWrI8-UwqU712Uu8MRx4Tl8mbyRpQy06iBtWkVMw)  
  <sub>Business Today, 4 hours ago</sub>  
  Among silver ETFs, SBI Silver ETF plunged 4.2% to Rs 147.2, while Tata Silver ETF declined 4.1% to Rs 14.6. Nippon India Silver ETF (SilverBeES) also lost...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 40.99 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 41.63 (-1.5%), 50d 47.54 (-13.8%), 200d 59.63 (-31.3%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -2.307 vs signal -2.824 (histogram 0.517)
Returns: 1d -1.3% | 5d +4.0% | 1m -13.1% | 3m -31.5%
52-week range: 36.84 - 105.60 (now 6.0% of the way up)
Volatility: ATR(14) 1.69 (4.1% of price) | annualised 20d 55.9%
Volume: 0.24x the 20-day average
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
Measured: 3 months: fund -31.5%, commodity -31.1%, gap -0.4% | 6 months: fund -33.4%, commodity -34.0%, gap +0.5% | 12 months: fund -22.8%, commodity -21.4%, gap -1.4%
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 341.45M | fund size: 14.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, mixed technicals, modest bullish positioning but significant outflows, low cost of holding.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (+0.06 to +0.13) and dollar index up +0.93% week, typically bearish for commodities
- Technical indicators mixed: price above 20‑day SMA (+1.5%) but below 50‑day SMA (‑0.5%), RSI 53, MACD slightly positive
- CFTC large speculators net long 12.6% of open interest, up 1.3% week, indicating modest bullish positioning
- Fund flows negative: share count down 16.2% over month, indicating outflows

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.33 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 25.94 (+1.5%), 50d 26.47 (-0.5%), 200d 25.49 (+3.3%); 50d above 200d
Momentum: RSI(14) 53.1 | MACD 0.039 vs signal -0.079 (histogram 0.119)
Returns: 1d +0.2% | 5d -0.7% | 1m +3.0% | 3m -4.8%
52-week range: 21.71 - 28.14 (now 71.9% of the way up)
Volatility: ATR(14) 0.30 (1.1% of price) | annualised 20d 16.4%
Volume: 0.07x the 20-day average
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
Cost of holding this fund instead of soybeans itself: 0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -4.8%, commodity -2.8%, gap -2.0% | 6 months: fund +8.9%, commodity +12.1%, gap -3.3% | 12 months: fund +13.1%, commodity +12.7%, gap +0.4%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.15</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.15</summary>

```text
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 12.6% of open interest (1,010,173 contracts)
Change on the week: +1.3% of open interest
Crowding: 35% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.15</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.7% (-1.06M) over 8d | 1 month: -16.2% (-7.47M) over 30d
Shares outstanding: 1.47M | fund size: 38.77M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Wheat (WEAT) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals not decisive, positioning slight bullish shift but net short moderate, heavy roll cost offset by modestly bullish crop condition.

**Main reasons it gave:**
- Macro: yields up (10y +0.10% week), dollar up (+0.93% week), no policy surprise
- Technicals: price 21.47 below 20d SMA 21.58, RSI 40.5, no breakout
- Positioning: net short 17% of OI, down 1.8% week over week
- Cost of holding: -7.1% annual roll cost (heavy carry) and crop condition: 48% good/excellent, -7 pts YoY

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 21.47 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 21.58 (-0.5%), 50d 22.86 (-6.1%), 200d 23.65 (-9.2%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -0.375 vs signal -0.477 (histogram 0.102)
Returns: 1d +0.1% | 5d -0.1% | 1m -2.4% | 3m -19.0%
52-week range: 19.88 - 28.00 (now 19.5% of the way up)
Volatility: ATR(14) 0.37 (1.7% of price) | annualised 20d 22.1%
Volume: 0.20x the 20-day average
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
Cost of holding this fund instead of wheat itself: -7.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -19.0%, commodity -17.3%, gap -1.7% | 6 months: fund -3.7%, commodity +2.1%, gap -5.7% | 12 months: fund +2.9%, commodity +10.1%, gap -7.1%
A commodity fund holds futures, not wheat, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.30</summary>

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
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 17.0% of open interest (482,420 contracts)
Change on the week: -1.8% of open interest
Crowding: 18% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.0% (-2.38M) over 8d | 1 month: -14.9% (-40.69M) over 30d
Shares outstanding: 10.87M | fund size: 233.30M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [UNG Dec 2026 5.000 call (UNG261202C00005000) Interactive Stock Chart - Yahoo Finance](https://ca.finance.yahoo.com/quote/UNG261202C00005000/chart/)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Interactive Chart for UNG Dec 2026 5.000 call (UNG261202C00005000), analyze all the data with a huge range of indicators.
- [European power tops €900/MW as wind production plunges, drawing on gas stockpiles (UNG:NYSEARCA)](https://seekingalpha.com/news/4679211-european-power-tops-900-mw-as-wind-production-plunges-drawing-on-gas-stockpiles)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  European electricity prices surged across parts of Europe, exceeding €900/MW in Germany, as plunging wind generation and freezing temperatures forced...
- [U.S. natural gas inventory net change of -24 Bcf for week ended November 27 – EIA](https://www.google.com/goto?url=CAESyQEBxCJF11KDASmipZTUuQmTQGbJHdtpRxhhnxUOwWA2F2fEtSAncxyQZpRr7i-GlgMKAYkdS-lW623RPSq8D0r96-RQNxxr4a20ejn91rg90UY3dVCCeZ1HqJzzZ8GBywKvXq116r3GcYUw5safdu7Lbi3cN1vN7NL5obvUq5RmairUGMlUEHHN128-ekUqvDSZ00CRiEEbvJnGh2t4D6qGdpBT3uFIv8yd3wsZaskFOYki1kEH9mTuvb90YU7zBKXwm7dDUgmhdEg&gsessionid=iAJDV8vwRdF94OzSJClqxwBDAwvOJTc6Lc5kh9KXO2Kz_s1gJOFdNg)  
  <sub>TradingView, 23 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.21 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 10.10 (+1.0%), 50d 10.18 (+0.3%), 200d 10.83 (-5.7%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD 0.006 vs signal -0.009 (histogram 0.015)
Returns: 1d -1.0% | 5d +3.7% | 1m +10.1% | 3m -3.3%
52-week range: 9.00 - 16.90 (now 15.3% of the way up)
Volatility: ATR(14) 0.44 (4.3% of price) | annualised 20d 61.2%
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
Cost of holding this fund instead of natural gas itself: -6.7% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -3.3%, commodity +22.1%, gap -25.4% | 6 months: fund -12.5%, commodity +12.5%, gap -25.0% | 12 months: fund -34.0%, commodity -27.3%, gap -6.7%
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 12.08M | fund size: 123.35M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [USO Doesn't Hold Oil. Here's What Investors Actually Own and Whether the ETF Fits Your Portfolio](https://247wallst.com/investing/etf/2026/12/04/uso-doesnt-hold-oil-heres-what-investors-actually-own-and-whether-the-etf-fits-your-portfolio/)  
  <sub>24/7 Wall St., 50 minutes ago</sub>  
  USO has crushed spot oil over the past year, yet the reason has little to do with crude itself. A monthly mechanical quirk drives the gap.
- [Crude Oil Prices Today: What’s Driving WTI and What Investors Should Watch Next](https://247wallst.com/investing/2026/12/04/crude-oil-prices-today-whats-driving-wti-and-what-investors-should-watch-next/)  
  <sub>24/7 Wall St., 31 minutes ago</sub>  
  West Texas Intermediate (WTI) crude futures (CL=F) are slipping again Friday morning, with the United States Oil Fund (NYSEARCA:USO) down about 2% in...
- [Bitcoin, la NSA y los ETF: claves de la semana cripto](https://www.google.com/goto?url=CAESlAEBxCJF1_FU5gqn-jJAm-qJfYOtvsAqfShb_T4xIzW9dZdp1YGubtycVCV44GNUdSXfordbML73edx_oxY-3K1aFotWFMm-ZkD2KVFxjG3VUb4ys7Ac8Pu9OpyvMZb-EJcmrKMbqUw6m7eA_1w9nMS3qr86fqyBPhm9axfXWAH49xSQjWru5dimadAR5HDjKrREwGd8&gsessionid=mlIDSBKNKD7cxXfxL5IPnKvt5MSiVXesKxxn6imLK9j2-NML4lD-uA)  
  <sub>Observatorio Blockchain, 9 hours ago</sub>  
  Bitcoin cae a 51.000 dólares tras el aviso de la NSA, los ETF cortan diez sesiones de salidas y la EBA deja sin uso dos tercios de las stablecoins MiCA.
- [Bitcoin cae a su precio más bajo en dos años por temores sobre IA y computación cuántica; dónde comprar más barato en Argentina](https://www.google.com/goto?url=CAES2QEBxCJF16Hk0rfApKtHb5qqW4I0DsOFeDAjYSCoPv1IiBSY1HxGyJAjNl73ARyVyDkCwbIgAlCsvPPba_r2KtfKohbe9Suow_f4qI3Aco-4kHU0Pi6lMoersbWyJBvtX4zXfnXHD5pNufiSYe8bceydq_yMPl5_aGTpRtuWi1qxGe_msHp9Ktwlc-No_o79Imy8mLdMsiVi9gOBAsz8RFpRqneu4DzOb6ChKaPwXsOOBPXH75qWbkWxKOY1E-kIqu7cqSFoYCx0wSp1e5E27gGlaXoLIc4onafA&gsessionid=mlIDSBKNKD7cxXfxL5IPnKvt5MSiVXesKxxn6imLK9j2-NML4lD-uA)  
  <sub>Rosario Finanzas, 19 hours ago</sub>  
  Bitcoin ha retrocedido a su nivel más bajo en dos años, cotizando por debajo de los US$52.300, impulsado por la incertidumbre generada por los avances en...
- [Bitcoin cae a 51.000 dólares y el mercado pierde 2 billones](https://www.google.com/goto?url=CAESjwEBxCJF1x3IG_DYEd0w4mtXIAOtdnqkiKtzhCgMYo0oZEYr0K0hbAJq2D1bYZbntMYEgaF4v9rVkjbV-r1sS2t5dvA4lHOi7FwBPU0l7kPc762zElBE4qf8UmH2ZCFdj6cbK2hJCyqfeR5eDz3qRrTYO5yz6SWku9Gh6A-LCwEpyOGOunpGnPZaxeX_Rd7D2A&gsessionid=mlIDSBKNKD7cxXfxL5IPnKvt5MSiVXesKxxn6imLK9j2-NML4lD-uA)  
  <sub>Observatorio Blockchain, 7 hours ago</sub>  
  Bitcoin marcó un mínimo de dos años, el mercado cripto perdió los dos billones y las liquidaciones superaron los 1.860 millones en una sola jornada.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.88% (+0.13 on the week) | 10-year 5.04% (+0.10 on the week) | 30-year 5.39% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.83 points -- upward sloping (normal)
US dollar index: 104.94 (+0.93 on the week)
Volatility (VIX): 19.92 (-3.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.86% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 137.34 (bar of 2026-12-04), from 502 daily bars
Trend: vs 20d SMA 140.51 (-2.3%), 50d 149.12 (-7.9%), 200d 131.94 (+4.1%); 50d above 200d
Momentum: RSI(14) 42.4 | MACD -3.030 vs signal -3.524 (histogram 0.494)
Returns: 1d -2.0% | 5d -0.3% | 1m -5.5% | 3m -3.3%
52-week range: 66.17 - 169.53 (now 68.9% of the way up)
Volatility: ATR(14) 4.84 (3.5% of price) | annualised 20d 40.7%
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
Share count change: 1 week: +0.0% (0.00) over 14d | 1 month: +0.0% (0.00) over 30d
Shares outstanding: 119.10M | fund size: 16.36B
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

