# Daily report

**01 Dec 2026, 18:16 Israel time (16:16 UTC)** · 80 names checked · 1 traded · 0 with a problem

**Answers with no explanation:** 10 of 58 (the model wrote only a label, like “NEUTRAL”, where its reason should be). Their main reasons are still shown.

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 1 | 15 | 0 |
| Whole-market funds | 14 | 0 | 14 | 0 |
| Sector and country funds | 41 | 1 | 40 | 0 |
| Commodities | 9 | 0 | 9 | 0 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Caterpillar (CAT) · Company | **Stop raised.** At +0.37R, following the price. Stop-loss raised 519.73 → 528.74. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +0.05R, following the price. Stop-loss raised 643.56 → 655.55. |
| Canada (EWC) · Sector or country | **Stop raised.** At +0.32R, following the price. Stop-loss raised 55.57 → 56.22. |
| Japan (EWJ) · Sector or country | **Stop raised.** At +0.34R, following the price. Stop-loss raised 85.97 → 87.31. |
| Defence and aerospace (ITA) · Sector or country | **Stop raised.** At +0.20R, following the price. Stop-loss raised 66.90 → 67.83. |
| Eli Lilly (LLY) · Company | **Stop raised.** At +0.30R, following the price. Stop-loss raised 1320.29 → 1338.90. |
| Nvidia (NVDA) · Company | **Stop raised.** At +0.54R, following the price. Stop-loss raised 123.17 → 132.54. |
| Novo Nordisk (NVO) · Company | **Stop raised.** At +0.45R, following the price. Stop-loss raised 38.38 → 39.43. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +1.00R, following the price. Stop-loss raised 102.82 → 104.67. |
| US electricity and water (XLU) · Sector or country | **Stop raised.** At +0.03R, following the price. Stop-loss raised 42.49 → 42.55. |
| Exxon Mobil (XOM) · Company | **Stop raised.** At +0.27R, following the price. Stop-loss raised 155.11 → 156.60. |
| ASML (ASML) · Company | **Holding.** -0.02R, holding 2 shares. Stop-loss 1198.41. |
| Spain (EWP) · Sector or country | **Holding.** -0.18R, holding 120 shares. Stop-loss 55.22. |
| Brazil (EWZ) · Sector or country | **Holding.** -0.08R, holding 207 shares. Stop-loss 31.02. |
| HDFC Bank (HDB) · Company | **Holding.** +4.68R, holding 51 shares. Stop-loss 27.44. |
| JPMorgan Chase (JPM) · Company | **Holding.** +0.12R, holding 15 shares. Stop-loss 327.63. |
| Procter & Gamble (PG) · Company | **Holding.** +1.74R, holding 2 shares. Stop-loss 167.51. |
| Royal Bank of Canada (RY) · Company | **Holding.** -0.03R, holding 1 shares. Stop-loss 193.73. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** +0.15R, holding 1 shares. Stop-loss 37.16. |
| Toyota (TM) · Company | **Holding.** -0.03R, holding 1 shares. Stop-loss 205.44. |
| Natural gas (UNG) · Commodity | **Holding.** -0.18R, holding 401 shares. Stop-loss 10.42. |
| Oil (USO) · Commodity | **Holding.** -0.44R, holding 28 shares. Stop-loss 148.83. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### Microsoft (MSFT) · Company — BULLISH, confidence 0.65

**Result:** REJECTED · no room under the sleeve budget limit

**In the model's own words:**

> Strong fundamentals, bullish analyst consensus, and a material Azure revenue surge outweigh short‑term technical weakness and mixed news.

**Main reasons it gave:**
- Azure revenue jumped 48% in FY2027 Q1 (news)
- Strong fundamentals: profit margin 41.2%, revenue growth 18.8% YoY (fundamentals)
- Analyst consensus strong buy with mean target $636 (+32.6%) (analyst view)
- Technical downside: price below 20‑day/50‑day SMA, RSI 35.5, thin volume (technical)

<details><summary><b>News</b> — score +0.40</summary>

- [Can Microsoft Stock Hit $680?](https://www.trefis.com/stock/msft/articles/630066/can-microsoft-stock-hit-680/2026-12-01)  
  <sub>Trefis, 2 hours ago</sub>  
  For questions about this article or underlying research, email help@trefis.com.Microsoft's shares barely moved over the past year and closed at $487.20 on...
- [Zacks.com featured highlights include Micron, NVIDIA and Microsoft](https://www.theglobeandmail.com/investing/markets/stocks/MSFT/pressreleases/9070718/zackscom-featured-highlights-include-micron-nvidia-and-microsoft/)  
  <sub>The Globe and Mail, 6 hours ago</sub>  
  Chicago, IL – December 1, 2026 – Stocks in this week's article are Micron Technology, Inc. MU, NVIDIA Corp. NVDA and Microsoft Corp. MSFT.
- [Big Tech's November hangover: Nvidia, AI stocks among Wall Street's biggest losers](https://www.google.com/goto?url=CAESrwEBxCJF19T_2eryJYjCQ1A3CF1ZdkuH88MrbWy8d3vnCuv8dct5WFM7hSsUSrrvB9zK3mmYM6kSBoNqwfeOADh_87opMhBaXYJODxk45C4r6DsFg-Bv4sXI-E46FdSel7sTdWAfXam5-Iodsgy1ttfvySHDuxEJfeY50VnkC971m_5StVDXahE-C8K8jqtHin8_U3laSzWs_0yDBwajgUyYO_W1lajfUhQJ_zbn_tkj&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>Seeking Alpha, 7 hours ago</sub>  
  Nvidia shares fell about 25% in November, their worst month since April 2022, as investors reassessed AI valuations and data-center spending.
- [Amazon Takes On Microsoft Office With AI Document and Spreadsheet Apps. That’s a Risk for Microsoft’s Premium Multiple](https://www.google.com/goto?url=CAES8gEBxCJF1wk-ua8b_nBmRxD_neEs9B9Y8hkx7jlNGng-ZmQdzGGt4cSnBq4OeXohNstDumBt12LnkeD9B_Ooz8S45D_NS5O6K2OjFf1LUZiIzzzXBphZ4e6KT-xCwyBnDmetGYbiwxsXnicCHpQK9Xoc4iJpb5MDDPJ1HRqNTTOdij6ZHX7xgld-HEUuy6Wf-3EliJ6VN7Wlg8xUjuSTGHBnmd7u1i6axXLXo2XAEV-vbYUbLcptNfH_cDf-k-Bbjq57NNyyYypgjN9mrayT-hvT3_2WQk9vh1-Mv-a6u0kTtPwei5zZ3dtlmFgSy5p_AyPLAg&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>TIKR.com, 3 hours ago</sub>  
  Amazon unveiled AI office apps priced from $3 to $40 per user a month. A fast hit to Microsoft's revenue is unlikely, but a cheap rival gives customers...
- [Micron & 2 Profitable AI Stocks With Huge Upside Potential](https://www.google.com/goto?url=CAESqwEBxCJF1z3LxCff1BBim4rfhWCV0QSBu-kziiV_-MqqMWKnmMIr81NMkA15QaiucACue9ZeZEk1rXzKaO0G2QJaJFxTI-J0xV6ook8_Mmf27yqaMGz5RtufV8pIQgIyUoJeEaupX8TvJ-zExIO789MDM3gDApz4AfigtQQl5cskIWNSk9KSrI4kVU93MlT6Q5ra7S4rv-ZEt9q9-5BHAwCtw5iYS9acZ8Ng_z4&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>TradingView, 20 hours ago</sub>  
  Investors generally prefer companies that generate strong returns after accounting for all operating and non-operating expenses.
- [December Bargain Bin: 10 Big Tech Stocks Investors Dumped Too Fast?](https://www.google.com/goto?url=CAESmQEBxCJF1wxaxSJAAOZlBzCnt22DHFq_mDUkN90pO1Sl-EpBMCVtbmN-YcJMqEThGdzYPoft7W_q5MLyZpYL5-yKNBaixaY4ZHcgj8rtyfoZS6LbgqfImj23Inyo-9wFM65gLKH8KXZ_8uFnqlgWIBldCSwIDuRBln4xHpQyxD3uwKUnl-fFUkTQnshY2t5cA1-PbpFE7KywJCI&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>Benzinga, 21 hours ago</sub>  
  Nasdaq 100 tech stocks have faced heavy selling: MSTR and INTU are oversold, while chip and cloud names may offer December rebound.
- [Azure Surges 48% As Microsoft (NASDAQ: MSFT) Locks In Third Place In Hedge Fund Rankings](https://www.google.com/goto?url=CAESwQEBxCJF12TUogtfREwWA3GOyL-ZgUM6GP_mPMe8FH-WT0lB69o1jGv5SXhJ2JhRb3hfs-qZuCqHKf5NloyexwJ6PHr64OFZE06eQ3NZvzMEYK-FIaQM4DAtDlt3I0fVDhwETkVKdyEgPoBQKGO55dUeVGY1eRT4CgRVZ4hM8iygppMR4F0ZTsT8Rm5whqvq2-4mo9Fv7L815olARCbPiWq2iiWh_B7V7YGf-7FWGDKlwbMFd6vc6j9-bUgmM6x44uTw&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>Foreign Policy Journal, 21 hours ago</sub>  
  Microsoft Corporation (NASDAQ: MSFT) posted a 48% jump in Azure revenue during its fiscal first quarter of 2027, underscoring why institutional investors.
- [Prediction: This Is Where Nvidia Stock Will Go From Here](https://www.google.com/goto?url=CAESyAEBxCJF1644kEgrPTLIA6PG43QkMtiFX9GezkkQufyydORgOj9IiyMdFjYs8JzcELquMcUNBRpDLbtfiHp5ELPtbcTBELGVNtjftk-pbQCrxGOl_PcuVB6fTJblZDOSxr8EAW0SpnglNNLis9SFKvhK46bVhKPGkNNz9EFdEISpU1TCFJDVfn8OIKGNgWPzZj7sU0qi8TtXN8IuN-IKK1Ng3yv5uatXz6cPisiGljR-_ZJbisnAlegKg27582XGlltZWumqTtF_CQ&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Microsoft Corp (MSFT-Q) from The Globe and Mail including charting and trades.
- [Microsoft Has Grown Its Dividend Over 650% Since 2009. These 3 Tech Stocks Keep Paying More](https://www.google.com/goto?url=CAESwQEBxCJF179hhqMxxXoRkzErrXXgYNnI99cn3WOBmDY3RwOv6QoWCPxf5VGb-TvAUTvxuoo9GxOKOQWPxZkeNdyjAQ-BV1Z-BfSbf1iBcoX9zEcBIEzoqE7pmGR_iuHv1STAUNAFX4tGbXfYopyit9IZLyfOLNwQVubF___yC3OqTdkpKfClsWh6uk9i6i_ijPDeWnUwAPwWmnQ2CP46Bac3CZSE2ensdh7zSDcVWG_ZqiDtH7vOxW5LFo5M5Zj4eYdv&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  Microsoft and Apple pay tiny yields but cover dividends easily, with free cash flow covering Microsoft's payout 2.4 times and Apple's nearly 9 times.
- [Microsoft Stocks Edge Lower as Amazon Takes Aim at Office](https://www.google.com/goto?url=CAESsAEBxCJF17bwVv_6dwTbHd31TNPwgVH_xD9BKXw-H0PksTTL8zmSBYWaczVOsJDijsaoD1EkuOcHf9r0XIZLu_u3vsmo4TQR5WdGDGGPMFClVNsReH8Z9WmHHBZ14B0YUnfyEviU5INT7qXEZm63srkpzDCJNTq0Gj86dS5QSqpLIsqmIm78ZrO3lv51qwcBAJYEJcgpD83wFUcwiFyuF5pRBpi5-RDTHlfR80AOqDRKPA&gsessionid=249bLP2wTA56mzwov79j1rZhcdNMTVyHWVLjTHOj6LnuBuWRws36bg)  
  <sub>TradingView, 21 hours ago</sub>  
  Microsoft NASDAQ:MSFT shares edged lower 0.15% to $492.13 at 9:52 a.m. ET in regular trading on November 30, after Amazon Web Services launched AI-native...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.60</summary>

```text
Last close 479.60 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 512.16 (-6.4%), 50d 518.88 (-7.6%), 200d 446.15 (+7.5%); 50d above 200d
Momentum: RSI(14) 35.5 | MACD -10.496 vs signal -6.959 (histogram -3.538)
Returns: 1d -1.6% | 5d -2.6% | 1m -8.1% | 3m -4.3%
52-week range: 352.83 - 555.80 (now 62.5% of the way up)
Volatility: ATR(14) 15.49 (3.2% of price) | annualised 20d 38.1%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.70</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.56T
Valuation: trailing P/E 25.03 | forward P/E 19.80 | P/B 7.57 | PEG 1.43
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.04 | short interest 0.9% of float
Next earnings: 2027-01-27
```

</details>

<details><summary><b>What this fund holds</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.70</summary>

```text
Earnings record, last 4 quarters: 3 beats, 1 in line
  2026-09-30 in line | 2026-06-30 beat by 10% | 2026-03-31 beat by 3% | 2025-12-31 beat by 3%
```

</details>

<details><summary><b>What holding this fund costs you</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score +0.70</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

```text
Consensus: strong_buy (mean 1.34 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 14 strong buy, 41 buy, 3 hold, 0 sell, 0 strong sell
Price target: mean 636.18 (+32.6% vs last close), range 440.00 - 870.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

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

### Alphabet (Google) (GOOGL) · Company — NEUTRAL, confidence 0.35

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Contradictory signals: strong AI‑related news catalyst (bullish) versus weak technicals, poor earnings record and mixed fundamentals (bearish). Overall view is neutral with low conviction.

**Main reasons it gave:**
- AI-related news: Google plans to make Search a 'personal knowledge agent', driving a 7% stock jump
- Technical weakness: price below 50‑day and 200‑day SMA, volume at 0.1× 20‑day average
- Earnings record: 3 of last 4 quarters missed consensus
- Fundamentals: strong profitability and revenue growth but earnings down 25% YoY and negative free cash flow

<details><summary><b>News</b> — score +0.90</summary>

- [Google stock jumps amid plan to make Search a 'personal knowledge agent'](https://finance.yahoo.com/technology/article/google-stock-jumps-amid-plan-to-make-search-a-personal-knowledge-agent-171646969.html)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  Google stock was outpacing the rest of the "Magnificent Seven" on Monday as tech stocks rebounded.
- [Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis](https://www.investors.com/news/technology/alphabet-googl-stock-quotes-company-news-google-stock-chart-analysis/)  
  <sub>Investor's Business Daily, 19 hours ago</sub>  
  Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis · IBD STAFF · Updated 02:53 PM ET 11/30/2026. (GOOGL). Chart Error...
- [Why Did Alphabet Stock Jump 7% On Monday?](https://www.google.com/goto?url=CAESoAEBxCJF1_mCKWRHDx79Vbq4_BrpodHoXBTR20XaiZWPbbxRohWJGMpQy45JYN7Ju4m70JKi2Y0sJyVQ2XCpBm0pVCzSe7Ux1C4IvELKeUQ3DSNjM06cxlCt8pa2uT5llauLNsxPWqYAb7al-CtpI-lAr97X5OEZqaJXGuPNVSziRzegiPv_8JLhrC-pmZOt6h5LMKzloTgh6L3XG3RzW6xw&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>Trefis, 6 hours ago</sub>  
  Today's big story: Nvidia Stock At $153: Can Congress Sink It? Alphabet stock closed at $295.16 on Monday, Nov 30. It rose 7.35% from $274.96, adding about...
- [Why Alphabet Stock Popped Today (And Why It Could Win Out in an AI-Related Shakeout)](https://www.google.com/goto?url=CAESuAEBxCJF1_6-U5Uq9ABlKnHL5_eEgCqk9dOn-pf__tcBjYuGsHo878aaMI57B5qZavBGRpKHI0zIkjur4pkQX54FuAisUdthN4EIqeb5BixyMRyChxUL5Ijsda8aFHP8bdSpOX5aCQ7SY7-G_Bj7kOMMqQQhJltTexJL2EUYQG6FMzz9x2Uy2wz2Emw7TEZl4SuV6tpw0q26aR8uWF5Nsv4dwEep8dCvhGEHLo9TSexo6XJ4o9YTG1Pt&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>The Motley Fool, 19 hours ago</sub>  
  Alphabet (GOOG +7.10%) (GOOGL +7.35%) stock was up more than 6% at 1 p.m. today, as the AI-related sector continued to bounce back from recent pressure.
- [U.S. Stock Market Moves | Google (GOOGL.US) Rises Over 4% as Gemini Nano Model User Engagement Poised to Hit Record High](https://www.google.com/goto?url=CAESmwEBxCJF1yKGQQgYgwdPapZ-m7GMaacRQ9cfsGCHz9hUg_LjV2U6cdRN9NL21d68a9-FEfO8J0afv4LN61dBcjS2QpDFowcXghKAzeTFIUzRZnrc3td0CQSuHJl9VJueYRFmQZXOQ2BpSeMtUQfHfxAw0075tjcK-3MswK0YSYQpHqJ_H-KF8GaKNT5xEjW79Th5r5y8uiyIrb7FGA&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>Moomoo, 23 hours ago</sub>  
  Zhitong Finance APP learned that on Monday, Google (GOOGL.US) rose more than 4% to $287.35. On the news front, Google recently unveiled four Gemini large...
- [Alphabet Stock Rallies 6%: What's Driving the Gains?](https://www.google.com/goto?url=CAESqAEBxCJF13Har4qvMMabHNz7Ofn7CqC7ZpBBlxkmkBW5tdsAD-tYF0qxKqM33cKLoFlRqyKfOqdKrFq-eAYo1BK_clgsXxKLV6CLq7C_-zoZbEu9SYvLmcBNSCdDzbIpZ5qJY2eInkahh9iGUVhnuVz9tG3lUZ13xBhCuhaE16RcVAxnnhvJlxmYK6KIlyAZLbkzDFrhyd4aZN11oIpxgXap-aIRzkSZBcA&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>Benzinga, 20 hours ago</sub>  
  Alphabet Inc. (NASDAQ: GOOG) shares are trading higher on Monday as strength in mega-cap technology stocks lifts market sentiment.
- [GOOGL: Alphabet Stock Soars 7.4% as Wall Street Bets the AI Selloff Is Over](https://www.google.com/goto?url=CAESwwEBxCJF13C37lwmNndO6-6pLJH4INifZxquej1YbezIVwzGe83K3KSN6_eqIyHw5S3_CofhcxsuRRbMN_Xq8wYMeUeA89L9rCQdOsyUmCohjADhSG61e3fjCHb6MyHugO7vXBYG9O-pq9x1mZjCWZ00s6Jtxb07nbBLXBPOO_8iBjrP_5IQoht09CG_gbt92lKhqnXt_mmm7SDQtZdaSGddIc-JCG_o0GzPUI9hRKeDSE6JM9zCYqoLpHGLwx7OJfq_WtA&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>TradingView, 7 hours ago</sub>  
  Morgan Stanley puts Google's parent on its list of top investment ideas as traders pile back into artificial intelligence stocks.
- [Why is Alphabet stock surging today?](https://www.google.com/goto?url=CAESnAEBxCJF14re6cJy2Eb_7cm4tMK-6ljyHXdV-MZRZL0_y3bYdv8QaMJNYT2JcH0xM0TI9I1tczi4VGkqIYb-NmZgU6D27uEoJSw4uTZ17ePgVkHOEW3Ao3ZiHvJfQeYujx0NJd221T-v8oWUxCXjAsYRxkfiPCsuqL5mPzRly34tp3TyfwF_reRL0DFNQb43SmzS3oN2oVMHvSBXMiE&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>Investing.com, 20 hours ago</sub>  
  Investing.com -- Alphabet stock surged +6.0% in mid-day trading as a confluence of AI-specific catalysts reignited investor enthusiasm for the company's...
- [Google Stock (GOOGL) Rises 7.3% as AI Stocks Rebound (Nov 30)](https://www.google.com/goto?url=CAEShgEBxCJF16RltzQOdhdaQTW-hJaS5AaBtIAD0bSLwx1kxLKKY29jaNiaCBD4FYywyOA9dQuL-CFB0qohvEutiCdHpHA5Od5KYwuZ13ODGP3ivDQk0Rrj0ikEd7H4dTIp9b9x2mcgh3jXGePd3kuPa7W1R0d_jmtfriMHj2IWWDvd9erwudMavA&gsessionid=N6ObcDFsfAu1HtremctM7Tzu-hmXJaJKfEi4OJMfu6M4-WYocHVRaA)  
  <sub>Gotrade, 10 hours ago</sub>  
  GOOGL closed at $295.16 on Nov 30, up 7.35%, as AI-related stocks rebounded and Musk said Google wants more SpaceX compute. What moved Google stock.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.90</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 297.08 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 284.28 (+4.5%), 50d 314.55 (-5.6%), 200d 336.02 (-11.6%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD -7.808 vs signal -11.098 (histogram 3.290)
Returns: 1d +0.6% | 5d +5.3% | 1m +6.2% | 3m -11.3%
52-week range: 265.29 - 402.62 (now 23.1% of the way up)
Volatility: ATR(14) 11.65 (3.9% of price) | annualised 20d 46.4%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.50</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.65T
Valuation: trailing P/E 15.51 | forward P/E 19.42 | P/B 5.54 | PEG 0.94
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -25.3%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.23 | short interest 1.3% of float
Next earnings: 2027-02-03
```

</details>

<details><summary><b>What this fund holds</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.50</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 14% | 2026-06-30 missed by 4% | 2026-03-31 missed by 3% | 2025-12-31 beat by 4%
```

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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

```text
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 394.33 (+32.7% vs last close), range 300.00 - 500.00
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

> Mixed signals: modestly bullish fundamentals and analyst view, but bearish technicals, high leverage, negative cash flow, and a weak earnings record offset any upside from recent fund interest. No clear, material catalyst; therefore a neutral stance with low conviction.

**Main reasons it gave:**
- Debt/Equity ratio 197% and negative free cash flow
- Earnings record: 1 beat, 3 misses in last 4 quarters
- Technical weakness: price below 50‑day and 200‑day SMA, volume 0.04× 20‑day average
- Analyst consensus: buy rating with mean price target 39.8% above current price

<details><summary><b>News</b> — score +0.10</summary>

- [MercadoLibre, Inc. (MELI) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/MELI/)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  MercadoLibre, Inc. (MELI) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through...
- [Should Fresh Fund Buying Require Action From MercadoLibre (MELI) Investors?](https://simplywall.st/stocks/us/retail/nasdaq-meli/mercadolibre/news/should-fresh-fund-buying-require-action-from-mercadolibre-me)  
  <sub>Simply Wall St, 2 hours ago</sub>  
  MercadoLibre has drawn fresh attention from heavyweight investors, with Michael Burry and several large funds increasing positions as the company continues...
- [MELI261204P01670000 Interactive Stock Chart | MELI Dec 2026 1670.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXXOMWNedK4-4niOwFo0aAi-7k6T9yF9taji2wdMtfUhBaadzqF459DYYnMSXCZQt3ZhehRiWMtudFTbk4KIV6hRmHpsEhgDBbxhkTpFt1kjV0NdbBXf92rE4g4j52RDasyHDhS-Pbo9CCr&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MercadoLibre (MELI) Could Be One of Latin America’s Biggest Wealth-Creating Stocks. Here’s Why.](https://www.google.com/goto?url=CAESnQEBxCJF1zCH3KSaoigFNEa29Iny7Ldye5GgoRBwl8TuzoeO2zIbkY0TNo8YCKgpbUT-re1Ti4rxmmQ6MJlH7M726yFJlvKQn1eW4mYW-hTZd6BQiYRWN9urks4BfH_lzGZYPi8c3fjnt_8WNO5mttGM0NVrwQS7ZqmZexPjwluwB7ebyah4HJu0WUhKkUZKrDRQE3PR4vqzTeMTo5r4&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  We just published the list of the 10 Stocks That Will Make You Rich in 10 Years, and MercadoLibre, Inc. (NASDAQ:MELI) ranked 6th on this list.
- [MELI Dec 2026 1570.000 put (MELI261204P01570000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX6WyF5RVpNPq9n7TdCFTtt8QMwbCjRqQ-ooiG_4GKH8lRY3XyysPBVpcEJuOmBdUMGbXjzzoauhYRg0_QdszxwDquRO1Mjjf-mHDn4uV8EkMvBIdkJd2tzvKiXiHyYP10iA1CsqDMigOfUmbgBGSeNhwCbw&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance Australia, 5 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1570.000 put (MELI261204P01570000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1680.000 put (MELI261211P01680000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX2ATjbFA8at1Y2MKUUmDH2ApglCLghbkqTIV0Ys1Q3l2chNzBEZMCFu4eZfhCjXNi43y0ZqrBZwFTlShQLYGAEePdI6a2WWcdGwc2MuacGsBn_QVuzzFsVJ5DX0S7KcIuFqwxEHsbpCb-mT2uEEWoGv9uYQ&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for MELI Dec 2026 1680.000 put (MELI261211P01680000) – analyse all of the data with a huge range of indicators.
- [MELI Dec 2026 1575.000 call (MELI261204C01575000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXZV2t89rRSDvIjuW97foewWQJJ1zV7RKTdAP29PQyQ7sc4fUo6PjYla0VzDslzWNEM28FKprvLIiT0utIyz2eyRdUQpzFNATsjxbdpiJtQuDDapdxJxBDH_fyPLhL-r3AqhakcrrU9Az-a_fqTxqMA92cGA&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Interactive Chart for MELI Dec 2026 1575.000 call (MELI261204C01575000), analyze all the data with a huge range of indicators.
- [MELI261211P01535000 Interactive Stock Chart | MELI Dec 2026 1535.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXXcnvitrmukW42friNW4U7z4wvPbUPyk9O7DBya0m8vf4pXaamvfLO2-pHKOptBHeDuM0pDuD3S-NX1lGD9yR3JTMDogS-SH66uB8AJRrpTLuspyIepzORzymKRTPnP5fFAK_rCfqcfCAX&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI290119C01400000 Interactive Stock Chart | MELI Jan 2029 1400.000 call Stock](https://www.google.com/goto?url=CAESbwHEIkXXec3v1qpfK0n6TlBWDRxXO_H9Qct1_HPojIQLLWHSDF8BO-BcMt9IR-GtZPN1uhG23LKsd8Fq32AgUVxbgR7As4hjrOy26xPpy7XzGbSRSBSE-wwDzHHokevPC5kesqCDEacmbIhTEM7W0w&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI261224P01650000 Interactive Stock Chart | MELI Dec 2026 1650.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXX4BLawRJcJtu83ooms9cbG5JTQp5UekNnIMQESX29c27GhyO8g3l0K5YAdkbXrczPs4Y6jldSv4UqUjHnx9CJSfviOAfnK5nJ5Wdf_82yKKr4UBtc-Dp02-UaDWAfuxVpTwY008xd1YD2&gsessionid=pjF2T7ygkVhoY8-WNcMJ5lUgPmmAEWMK_QcQA8cg2aGe2dZraKPpRQ)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 1,536.70 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 1,496.54 (+2.7%), 50d 1,668.80 (-7.9%), 200d 1,750.97 (-12.2%); 50d below 200d
Momentum: RSI(14) 48.4 | MACD -53.694 vs signal -75.787 (histogram 22.093)
Returns: 1d -0.3% | 5d +7.8% | 1m -5.4% | 3m -21.7%
52-week range: 1,355.00 - 2,295.00 (now 19.3% of the way up)
Volatility: ATR(14) 59.27 (3.9% of price) | annualised 20d 59.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 77.91B
Valuation: trailing P/E 41.22 | forward P/E 29.01 | P/B 9.50 | PEG 0.74
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
Next earnings: 2027-02-25
```

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score +0.20</summary>

```text
Earnings record, last 4 quarters: 1 beat, 3 missed
  2026-09-30 missed by 8% | 2026-06-30 beat by 4% | 2026-03-31 missed by 7% | 2025-12-31 missed by 6%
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

<details><summary><b>What analysts and big funds say</b> — score +0.20</summary>

```text
Consensus: buy (mean 1.52 on a 1=strong buy to 5=strong sell scale, 26 analysts)
Ratings: 5 strong buy, 16 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 2,148.91 (+39.8% vs last close), range 1,600.00 - 2,700.00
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

<details><summary><b>What analysts say about what this fund holds</b> — score +0.20</summary>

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

- [ASML Stock Quote Price and Forecast](https://www.cnn.com/markets/stocks/ASML)  
  <sub>CNN, 3 hours ago</sub>  
  ASML Holding NV Sponsored ADR ... ASML is trading near the bottom of its 52-week range and below its 200-day simple moving average. Price change. The price of...
- [ASML Holding N.V. (ASML) is Officially the #23 Stock Among Hedge Funds](https://finance.yahoo.com/markets/stocks/articles/asml-holding-n-v-asml-224936550.html)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  We just published our quarterly rankings of the 30 Most Popular Stocks Among Hedge Funds and ASML Holding N.V. (ASML) ranks #23. Crushing the stock market...
- [New Buy Rating for ASML Holding NV (0QB8), the Technology Giant](https://www.google.com/goto?url=CAES0AEBxCJF10NpcjlOT2DD8uAlS8M8zJsmPXp6nHsQLlogxt1CSd6TJjN4K_wQYJE9MRU2wPX-ja_LywbvJSN0WuMYgeq7oEeBBFwub5KmPfdlCD_kcvjRfgWWX4oI2hDgSBC-aLhtvV0WrTIuUC9F3AsHTSGaP3Wk-6wkmY6tgWB5OLYxmlw6EyInYemzy5mQ0105RBY6LN0PCyMmwT7XmWmoSowTMq5UwhWZubpdkUtg1Y2RqWFwKgnRr6AGBGvgcTF_kcW3nf_KoOsDSsz3Grb9&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>The Globe and Mail, 8 hours ago</sub>  
  Detailed price information for ASML Holding NV (ASML-Q) from The Globe and Mail including charting and trades.
- [JPMorgan Sees the MATCH Act Cutting ASML’s 2028 Sales by 10%. Here’s What That Means for Its Estimates](https://www.google.com/goto?url=CAES4gEBxCJF1wFgWOgl8rC-MZs7kFaorNjtHhKu9SXZVlhVPtdY_vhpPTWs8zx-dM6usLPe8xRUkY-NZImSxuA77JfY5D4OHy2REXDx0MPykfbI4oHsJuFnakZeivLBEbw17XrHrM4W3nKLIfLFvKU2v3zF2gdwB20szPnmeyDFBLevEhv8GmaTP2ckboquUf2eAWDU6-ST-80vAvUp41iKw8z9LSYzzymg4YExFvT1pRCVwGt1USR7sdus-YXhTZBgjgzoOCAPRZvVV1IdI9jxSx8kKLkQKa6X9OkZeeZsyDpO7ASY&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>TIKR.com, 6 minutes ago</sub>  
  A real hit, and the stock already looks priced for it.
- [ASML Jul 2027 1350.000 put (ASML270716P01350000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdgHEIkXXjNKxvAyzu18XOfpRn-1gPIehWSAsTQULJ3p9B-kC9JZhefRYxkaTWstDEhXH_Uo-dkGhvI_ODaO9G60MvPAYo9jLisu2HgmPhZwqh0Uv03t5e5kpmfrchTvc95KYFAD1teR18bi99q3_6pkA8IrrYTU&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Interactive Chart for ASML Jul 2027 1350.000 put (ASML270716P01350000), analyze all the data with a huge range of indicators.
- [ASML (ASML) Sees Strong Demand Visibility Through 2028 as AI Drives Chip Investment](https://www.google.com/goto?url=CAESmQEBxCJF1_INCOz619VLAgIOHqGDi2kwLbSCmRxpqoLUlWca3wHPLEFbUwVI67R5Rb61DiDRcmXK6Acxfpi-oqnpghHZfy8Qax8t2PDTuJxr2YQQkxe1mUo4VLCxJ8eYaUfq-1sFPOuxHBavA6GVf807iUnbUG-4ESDuKLPrjp3CGxyz1Ux2tMQLEAJOMw9FsPEHSF1fBGGfDOM&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  TCW Funds, an investment management firm, published its third-quarter 2026 investor letter for the “TCW Concentrated Large Cap Growth Fund”.
- [ASML Could Lose 10% of Projected 2028 Revenue Under New U.S. Export Curbs, JPMorgan Warns](https://www.google.com/goto?url=CAESmQEBxCJF14gO9GHSc3XG8bv9XyRvoIZq8WQYMk6CJal4Bu-pUEHVoDAaLXHTh4Bz138_Jybl3HR-bIF-JrJcriUVjsuac9Xo6Kv2dHRAFi_OhCsQmM4uqL1AblqEioUAU7Qob4DmUClirbvwv-Aohbhc86BCxruNOVm3dl8O4O-fE9hCnYdyAZB8zoQOrhRqhe_KT0a8ZEQsowA&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  ASML Holding (ASML) could see its 2028 revenue come in about 10% below current projections if proposed U.S. restrictions on chipmaking equipment exports to...
- [ASML270716P01270000 Interactive Stock Chart | ASML Jul 2027 1270.000 put Stock](https://www.google.com/goto?url=CAEScAHEIkXXW-DOSxFXP9BWWPP6FLq017H4AjiEFMELPPH7Dbbl7t5EI_qSaVgQzylmuMW0bpyQQ2ItlJjBN8lkEfc_qSU4C-PP9O-GdE59vb3HlgPRSeZ339El4TH2Wwqu57oYIdmLTN7TcNBelYPfy4Q&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [ASML Dec 2026 1355.000 call (ASML261218C01355000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXf_2kNgo7uhjdF018wiW4i82ThQ7qLCVHJJfOqb3K5kTVDbNmtz2Dz9FpeYfrgMQPq0MTZ7LVmrXj1c8YZ9odpJ24qS1-4QntoRAberRBBdwvW_z3D44GJbj92WMex1WF2FxDZSHITqzTCqxXji4&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Find the latest ASML Dec 2026 1355.000 call (ASML261218C01355000) stock quote, history, news and other vital information to help you with your stock trading...
- [ASML Jul 2027 1270.000 put (ASML270716P01270000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdgHEIkXXMRwNCYx_ILIHMQjF50wKlz_M9znQJgSkHBFtYhfq8Cwx2CtG_ibJaxAYQJX3NPXQ2505KWCv1v4bDF_r22vN2jGL5NPab1AiL07UDarl9tDIR12vDJ4qN_Kbbc5x4NOAaAb_JKSvW-Xcqw8zy9Iv6CY&gsessionid=LWKhzdgqADNroRB7Xk7h3vhtq0V7j7FxwuOHDVtxHYsOOi6QtFUOHw)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  Interactive Chart for ASML Jul 2027 1270.000 put (ASML270716P01270000), analyze all the data with a huge range of indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,300.40 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 1,407.53 (-7.6%), 50d 1,588.26 (-18.1%), 200d 1,598.80 (-18.7%); 50d below 200d
Momentum: RSI(14) 36.8 | MACD -79.522 vs signal -76.460 (histogram -3.062)
Returns: 1d -1.2% | 5d -6.0% | 1m -17.0% | 3m -21.9%
52-week range: 1,015.43 - 1,989.44 (now 29.3% of the way up)
Volatility: ATR(14) 67.20 (5.2% of price) | annualised 20d 69.6%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 501.20B
Valuation: trailing P/E 31.45 | forward P/E 20.33 | P/B 1,116.59 | PEG 0.73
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
Price target: mean 2,078.97 (+59.9% vs last close), range 842.75 - 2,864.29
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

- [Will Caterpillar stock break $604.01 resistance amid short-term buyer control?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edd2ab439448aa32cdd9a18f377c1&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4474774-caterpillar-gains-3-38percent-to-usd580-74%2f&c=15095213437886948596&mkt=en-us)  
  <sub>tradersunion, 30h ago</sub>  
  Caterpillar trades at $580.74, up 3.38% today. See the latest technical levels and outlook for CAT as momentum remains strong.
- [Caterpillar CFO Kyle Epley Purchases 26 Phantom Stock Units on November 25, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edd2ab439448aa32cdd9a18f377c1&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2fcaterpillar-cfo-kyle-epley-purchases-26-phantom-stock-units-on-november-25-2026&c=17442164643116143222&mkt=en-us)  
  <sub>Kalkine Media, 29h ago</sub>  
  On November 25, 2026, Caterpillar Inc. CFO Kyle Joseph Epley acquired 26 phantom stock units under the company’s deferred compensation plan at $543.69 per unit. This acquisition increased his direct ...
- [Dow Jones Industrial Average: Blue-Chip Stocks Look to Rebound After a Rough November](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edd2ab439448aa32cdd9a18f377c1&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f01%2fdow-jones-industrial-average-blue-chip-stocks-look-to-rebound-after-a-rough-november%2f&c=6777968730947582260&mkt=en-us)  
  <sub>24/7 Wall St., 8h ago</sub>  
  Goldman Sachs and Caterpillar lifted the Dow while Nike and Walmart dragged, and a looming Fed decision threatens to complicate the picture. Which side wins when Friday's jobs report lands?
- [Caterpillar CEO Joseph E. Creed Adds 29 Phantom Stock Units Under Deferred Compensation Plan](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edd2ab439448aa32cdd9a18f377c1&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2fcaterpillar-ceo-joseph-e-creed-adds-29-phantom-stock-units-under-deferred-compensation-plan&c=16269039923419730140&mkt=en-us)  
  <sub>Kalkine Media, 29h ago</sub>  
  Caterpillar Inc. CEO Joseph E. Creed disclosed acquiring 29 phantom stock units on November 25, 2026, at $543.69 per unit for the credited portion, increasing his total beneficial ownership to 11,545 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 586.73 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 570.90 (+2.8%), 50d 685.77 (-14.4%), 200d 798.23 (-26.5%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -33.900 vs signal -42.894 (histogram 8.995)
Returns: 1d +2.5% | 5d +7.3% | 1m -5.8% | 3m -24.7%
52-week range: 510.45 - 1,064.90 (now 13.8% of the way up)
Volatility: ATR(14) 27.56 (4.7% of price) | annualised 20d 61.0%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 268.49B
Valuation: trailing P/E 23.03 | forward P/E 18.24 | P/B 12.50 | PEG 0.96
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
Price target: mean 807.26 (+37.6% vs last close), range 575.00 - 1,027.00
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

- [ESLT Dec 2026 770.000 put (ESLT261218P00770000) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/ESLT261218P00770000/)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  Find the latest ESLT Dec 2026 770.000 put (ESLT261218P00770000) stock quote, history, news and other vital information to help you with your stock trading...
- [(ESLT) Risk Channels and Responsive Allocation](https://news.stocktradersdaily.com/news_release/151/ESLT_Risk_Channels_and_Responsive_Allocation_113026085802_1796090282.html)  
  <sub>Stock Traders Daily, 18 hours ago</sub>  
  Key findings for Elbit Systems Ltd. (NASDAQ: ESLT). Divergent Sentiment Readings Across Horizons Indicate Choppiness; Breakdown is underway.
- [ESLT Dec 2026 560.000 call (ESLT261218C00560000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXgk4X86bz4SdVNUVzLpN4SvVxJoSNObXjT4wDrCuaeg9MjetR-d8vnAcVrIPSoqIEKhdhqWrUjrtQOwNNyzRhaPCdb46aLIOJzEaQqTmZVuUHROdX2ccpOz8_RqlPRH77l7wVJwx41_tWO9FpwNs&gsessionid=1nAE5EPfM5NYx9NAuIj53uT0-h_HxZd8_FgleCOJyUKteAxxxwv_Tg)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest ESLT Dec 2026 560.000 call (ESLT261218C00560000) stock quote, history, news and other vital information to help you with your stock trading...
- [ESLT Dec 2026 770.000 put (ESLT261218P00770000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXmPS73Z5rCJfUBvXRtz4XAa6f2zBDmpoz4nJ2pARKNHfLfF0GN2Xo_7vi5tGeo-w72sD3WIwPBtZTU7VozN4eC1ImBHVNVK2I9GvbXHVMfZtsWfDFpfMM1prOPDLkG32wXU2sr3lYlJ_cUMhsmJOU5hvqrYU&gsessionid=1nAE5EPfM5NYx9NAuIj53uT0-h_HxZd8_FgleCOJyUKteAxxxwv_Tg)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Interactive Chart for ESLT Dec 2026 770.000 put (ESLT261218P00770000), analyze all the data with a huge range of indicators.
- [QXL Stock News Today: Latest Updates & Live Price | MEXC](https://www.google.com/goto?url=CAESYAHEIkXXktgPjJtdqPCriQvxVYqhIVielfXHeNXhg9YvZo3pBuJP7A7wmHANkT4v3wejVihMmpdkvSW3qk9Fk_Qca91pf0dvFEHKjX5CCGM2sy8yRuLn6jVkfUx6C4-d7Q&gsessionid=1nAE5EPfM5NYx9NAuIj53uT0-h_HxZd8_FgleCOJyUKteAxxxwv_Tg)  
  <sub>MEXC, 8 hours ago</sub>  
  Get the latest Quantum X Labs Inc. (QXL) news, earnings updates, and market-moving headlines alongside the live QXL price. Trade QXL on MEXC.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 705.38 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 696.62 (+1.3%), 50d 713.76 (-1.2%), 200d 785.39 (-10.2%); 50d below 200d
Momentum: RSI(14) 50.5 | MACD -11.462 vs signal -12.194 (histogram 0.732)
Returns: 1d +0.7% | 5d +5.3% | 1m -9.5% | 3m -0.5%
52-week range: 454.95 - 1,014.33 (now 44.8% of the way up)
Volatility: ATR(14) 24.92 (3.5% of price) | annualised 20d 61.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 33.07B
Valuation: trailing P/E 49.71 | forward P/E 34.63 | P/B 7.23 | PEG n/a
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
Price target: mean 837.33 (+18.7% vs last close), range 739.00 - 935.00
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
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  HDFC Bank Limited (HDB) · 4.85% · 31.88% · 20.90% · -21.10% · -21.92% · -14.37% · 3,865.52%. Key Events. Baseline. Advanced Chart. Loading chart...
- [After eight years at HDFC Bank (HDB), CFO Srinivasan Vaidyanathan retires.](https://www.stocktitan.net/sec-filings/HDB/6-k-hdfc-bank-ltd-current-report-foreign-issuer-5fa57b192c85.html)  
  <sub>Stock Titan, 4 hours ago</sub>  
  Vaidyanathan retired at the close of business Nov. 30. As CFO, he oversaw finance, tax, strategy and M&A, investor relations and corporate communications.
- [Ho Chi Minh City Development Joint Stock Commercial Bank Announces Relocation of Yen Phu Transaction Office](https://www.google.com/goto?url=CAES1QEBxCJF1zv1-4lrUrfJTFPt_iiWU5hPt8JaHQYwGERTozdYbTgoVWu8LxEYrjnUh6hhVugoTuajoP9AEvsP7ul1izE1uEmQxdvcIs9QDJKxCfmKLSaz5OZRcw2aUxMA5ppUC8WYPAf1mEPnrSczizeSmJ5glAuBHz8hOGuJvqg5e9KRVsMWui_7EWf8MLaIIJa9MSyPgUnStTWzqjPzQVXIuoa1n3dXsJm4Hk1-e4lkWQRv5dW2zGfc2v7QPHciNWCR2WHVeEZ8zAULZwp4JdcKQY827iY&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>www.marketscreener.com, 14 minutes ago</sub>  
  Ho Chi Minh City Development Joint Stock Commercial Bank announced the CEO's Notice No. 639/2026/TB-TGD dated November 27, 2026 on the relocation of Yen Phu...
- [HDFC Bank (HDB): CFO Srinivasan Vaidyanathan retires; Puneet Sharma takes over Dec 1](https://www.google.com/goto?url=CAESjQEBxCJF13VIjBsyJAC4D9pXmuyM27Zb5ty6Lts5lRIaFi4YqDSxi3aYsWI_STOMpVb3cegT_w4_MpmGzvwVB9G_5cH4XetVNMi89m6rmsCNgeQQGnvsmcKvGU0Fzl9diwOzOfNYUKLUKBb0Jkg0BiDYXH5aNio_Oouu9dqx5-X6xI3zHcXTf165cRKLdK0&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>Quantisnow, 4 hours ago</sub>  
  HDFC Bank's Chief Financial Officer, Srinivasan Vaidyanathan, retired at the close of business on November 30, 2026, after eight years with the bank.
- [FY2027 Earnings Estimate for HDFC Bank Issued By Dbs Bank](https://www.google.com/goto?url=CAEStAEBxCJF18IEAjpxiMpdPFy2uH57Y-l-ZfwfsXR17Y6SQWoRpZAR6RXBL5m2O-V82k_xkJIudOSTpcKClIvp8jOTfi9TFkDEv14w9zYGRkFSu3W7eaOgqXAq7bFAkLgD_8FCvib7AVMaMSNDEHs_3y6sZVvY6pJM8xT94tIq0w8X2og9-S-9zOoI8kCQZAqVyYDkKWTENJSqHyTqgG0c_FNIqtJdiO4euywaNJ8EBmxnecrgbmo&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>MarketBeat, 2 hours ago</sub>  
  HDFC Bank Limited (NYSE:HDB - Free Report) - Equities researchers at Dbs Bank issued their FY2027 EPS estimates for HDFC Bank in a research note issued on...
- [HDB jumbo flat owners could find it harder to sell their homes under new tighter rules, analysts say](https://www.google.com/goto?url=CAESzgEBxCJF1ygIWUy8r7smjhR7FN98Cy6CAYyFoRHOfpqqa7xoGWL3VOPKY5Icu_Kts8hF0LCcABK3xvzgz8moZl89gHBqvUY_opbEAefi6ie5tEr_-uJKJTD0xoBNOjnMe5W1hoSeBC6Qv9XsDYyxC6MITpM6n0P-2q8HsvKWCYa_XxsIgXhRqhJ39s3q4BXtDIQ4GbEKxMe7MOJ6EG4PwaS_Z5-aubrhygVwKvWNN5hQWnpK9ix4pfLPGbQpgYVGvvGVW5q09NAc_Sq0i0RClw&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>The Straits Times, 4 hours ago</sub>  
  However, the change is unlikely to have a major impact on HDB prices, said analysts. Read more at straitstimes.com.
- [Young couple jailed for running illegal mahjong games in HDB flat](https://www.google.com/goto?url=CAESoQEBxCJF10XkZlWMxIHR4aBBuASU_DQF9vhLanxX2eTqYpYZURhbvSdw4vy1l5moqXP1eraDtlmp3I8xXxqcOqiJ0c8AsIu4X1RkXD5Ckx92eilcCfOyHZ9hoVvWa0Q7-qAIyoNRLr2tN063HeGoDJhBN5omHwq9tsC3xtjjTCmx-T2QhdjW_yZgkBlLO9CgSMh_zdsjguKW9E8A_N2A8KMICw&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>联合早报, 3 hours ago</sub>  
  A young couple who ran illegal mahjong games in an HDB flat and recruited gamblers through online groups collected more than $30000 in fees over more than a...
- [Financial sector stocks boosted VN-Index by over 23 points.](https://www.google.com/goto?url=CAESiQEBxCJF17SkRpn4B7vSeXHSsa66YCa_Kb9tVZTP4BEBWhy7Cr46MlPex4wmF8f4Jw4KYSVQS76WZWTxFEFWxavaFmXYBXDOgsiETbwOfp92-CG_B5oShuTA0IggLZ6eZTooMLcAcWVid2eKflyWKcl1swBxEkPuqsjpRiGGvxYxeJtD7kMgZBRH5A&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>Vietnam.vn, 3 hours ago</sub>  
  Despite pressure in the energy and technology sectors, strong demand for banking and real estate stocks pushed the VN-Index higher on December 1st.
- [Fire breaks out in Pasir Ris HDB flat; 60 people evacuated, 1 taken to hospital, Singapore News](https://www.google.com/goto?url=CAESfgHEIkXXY88T9OkL2RjFnXSumpx3s3_7aIpFUvCO75iMuP9QGAIi0kwDZj4fLl3ZKiHQCvBBEeXQaIKiTj3Jj80ieEiv9VfjEMMqy-38k_Zemsvv0g-A4Fa_zcSqH77nZkpOmBUAyBP9ueKb8N52Jlj0RuYVXZyq7h4npHD7VQ&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>AsiaOne.com, 13 hours ago</sub>  
  One person was taken to the hospital after a fire broke out in a Housing and Development Board (HDB) flat in Pasir Ris on Monday (Nov 30) evening.
- [HDB tightens eligibility for converted flats; analysts see limited impact on overall resale market](https://www.google.com/goto?url=CAESwgEBxCJF16HEB8lcqzu9RTNFgbq-Je1rU-y01bHcqzl-jJbhHYhpVm3or0H6212-ul01uL7oiU8_Ivozxkexa196gZTr-kjQTpIGcgeDeGSIkyhYQLqJs_qkWp5yWBEFTHVTt3gbbgjqaagQAFCDOO8lG6P7UYLwE-H_cqXAkDI7rD5YyuGCcJQr93dnY9kok2tQILJfSyTnjn4QymSWDeA3e7qnA3QmX3ubT3LnfO5ZoluqJHkTGqa9dKbtCt-Yrj-IUw&gsessionid=f3gul0XhQz6e-PrKjQffUT3hC354UwaLYdZPgOlsyL-RkrPIZoHv3A)  
  <sub>联合早报, 6 hours ago</sub>  
  HDB has tightened eligibility conditions for converted flats, with analysts expecting a limited impact on Singapore's overall resale market.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.33 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 26.38 (+7.4%), 50d 24.07 (+17.7%), 200d 25.10 (+12.8%); 50d below 200d
Momentum: RSI(14) 74.7 | MACD 1.332 vs signal 1.152 (histogram 0.180)
Returns: 1d -1.5% | 5d +4.4% | 1m +27.7% | 3m +23.4%
52-week range: 21.36 - 36.54 (now 45.9% of the way up)
Volatility: ATR(14) 0.66 (2.3% of price) | annualised 20d 28.4%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 145.73B
Valuation: trailing P/E 18.27 | forward P/E 20.45 | P/B 11.28 | PEG n/a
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
Price target: mean 31.05 (+9.6% vs last close), range 26.20 - 33.00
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

- [JPMorgan Chase & Co. (JPM) is Officially the #15 Stock Among Hedge Funds](https://finance.yahoo.com/markets/stocks/articles/jpmorgan-chase-co-jpm-officially-224616709.html)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  We just published our quarterly rankings of the 30 Most Popular Stocks Among Hedge Funds and JPMorgan Chase & Co. (JPM) ranks #15. Crushing the stock market...
- [JPMorgan Tops FSB's G-SIB List: What Does It Mean for Investors?](https://www.tradingview.com/news/zacks:a5da80756094b:0-jpmorgan-tops-fsb-s-g-sib-list-what-does-it-mean-for-investors/)  
  <sub>TradingView, 4 hours ago</sub>  
  JPMorgan JPM has retained its position as the world's most systemically important bank, per the Financial Stability Board's (“FSB”) 2026 list of global...
- [JP Morgan Chase & (JPM): JPMorgan launches voluntary program for standing proxy votes](https://www.google.com/goto?url=CAESjgEBxCJF17WbXo9tIZgm8PAZgMzlNCOJYDL_csjBTPSNUpcMi9nFUjJFhMRhgfzficfkmqiNhUKXTvJsnLpU4dHerwBliGFVPvb9HoJDoj0hQjDoPRH0rZI3vqJTV9wAk0I_L_Z58jA1jTkXiG9LiNU40iW_qFh2cC2k1O8jri1VAFLdauNoo4eWq78DOQqt&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase launched a Voluntary Investor Voting Program on December 1, 2026, letting eligible shareholders enroll to have their shares voted at future.
- [JPMorgan Chase (JPM) Issues Fresh Bonds, Is The Stock Still Undervalued?](https://www.google.com/goto?url=CAESmwEBxCJF14mYape_EY0RgWL9RsPbuLGyVqzez02r7r_ecVgFW4ib2V5RaEXYhhxpjmCToW8I2Xn4DlqdRMRLZWWxsJbmNXci9821lixv5igsaPaP_IymmhzOjXg_JwzR1-IPPdZfx9Lr8ldmDMxRP9ueXb9qprRvs7W0eJYXgfmH3Y5rR8tz8QX34c4p1VTmcGJZB6lmUvEpWOmSvg&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  JPMorgan Chase (JPM) has been active in the bond market, recently issuing a series of fixed income securities with coupons between 5.65% and 6.55%,...
- [JPMorgan Launches Voluntary Investor Voting Program](https://www.google.com/goto?url=CAESowEBxCJF145ylHkf3IVNoScIzYHpT_6akcQerwXLiCLqCrIcw1sO8AMLzoUkP9-mF-FbvDNMcL0OlggZmI_g_5WMfb6FlSBz5wSjQT8oH8EV7Dl32XvIoLK6aH_nATTSRZN9k9YFGUhBM2Pzr8z2PNEPaLzkE7DxxshXegqD_jg5SfzOBGUb4aCnC-uDqRZBPT_kOIVqmrel9ylrGk92dTjWTxji&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>marketscreener.com, 3 hours ago</sub>  
  JPMorgan Chase has introduced a voluntary investor voting program that allows eligible shareholders to have their shares voted in line with the board's...
- [153,827 Shares in JPMorgan Chase & Co. $JPM Acquired by Innovator Capital Management LLC](https://www.google.com/goto?url=CAESzAEBxCJF15UGuQfCnqE2GNLPlIfvitBPCJtKkJFoNSiM2Qqk8qDNKZupfwWXk2JsoUD6C5JB_Dujn5zYVbMoA_bkr0X6AustePXI3YoutKG-DJVO3urmCMfRaKyIuEJmkx0PgfuV19t5_qXcdcRm8iU7s2JXnUORKtzz-3jC3r1McmCLb6ySwS-cFweFPShYMvmP2vUEbXZcAiTJcUD05-54LwtNwPoOdMi7QlTXoRR6eMxsJcG6RZ_P0_Jt4N951kCHouvQL3PUFKLN6K8&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>MarketBeat, 3 hours ago</sub>  
  Innovator Capital Management LLC purchased a new position in JPMorgan Chase & Co. (NYSE:JPM - Free Report) during the 3rd quarter, according to its most...
- [JPMorgan Shares Trade at a Premium: Is the Valuation Justified?](https://www.google.com/goto?url=CAESzQEBxCJF1_Aj8nChbRtr96-99ZMOV_fNki_7jIgPxDNqt1qjq4e4y266lJLSqVwnSonRgyP97LCY3VpZSLn9y749xHm58p7bZUf9O9pKx1qi8EmpbH9sWEE8zmrIK9GiM5y1i6BwJ5RT5iYLCB3hwOh2xTcHkhpljuiCRl4-FeiiAMiPfAhOb-PZ-deTa-np1Zyf2chclttRR0aus_Bl_0tK9-mXlyXILvOoPdDWkzERSoSgTPuIMBR9eqlAbYcjljItbIGzLpKyIuACbHHX&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>The Globe and Mail, 24 hours ago</sub>  
  Detailed price information for JP Morgan Chase & Company (JPM-N) from The Globe and Mail including charting and trades.
- [JPM: SEC Form FWP filed by JP Morgan Chase & Co.](https://www.google.com/goto?url=CAESigEBxCJF17oevZ83Qz6WVknBrlyKuHNxpjFhvZllEdXhj_p_U1uIm62i1Th6Em9ExcUtV8rbaO45rIiu2dFj9G5rm-B6LSUqWaFn0Y1fHrPsYWduMbUe-injm29UhNMpcdlHbk2uvhFN2gtDVif4QthzvnDAB_m9vcbtcMMdII_WzDsK7YoXFhvFm1M&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase Financial Company LLC filed a fact sheet for structured notes tied to the Nasdaq-100, Dow Jones Industrial Average and Russell 2000 indices.
- [JPM Dec 2026 205.000 put (JPM261231P00205000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXByMiq_NJ9X6u5Viylbvy16YmGsy5srQPmfQAT1Wo_W4XyaAE6fjvQtuEpd-C8tfu9HqWkhtps9lxT25x2h68kXqtWzbEvVYtuECKvgEMpeuIUGSh-s4dh8vkSCYxKBBuisKcuDftyCHOFRq9meHJEDrw&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>Yahoo! Finance Canada, 10 hours ago</sub>  
  Interactive Chart for JPM Dec 2026 205.000 put (JPM261231P00205000), analyze all the data with a huge range of indicators.
- [JP Morgan Chase & (JPM): JPMorgan amends call feature on callable notes due 2056](https://www.google.com/goto?url=CAESjAEBxCJF14gkTjMzb-ahsmmrFb1BVZOdgwapJCt3LDjClMnoHoqmhOOR4AU5SwoYNJ1p2PG8R3Akq6HidouPsgzSDCYGMiC5QA-ikd0GeGY9QSU5_UpxPcb8aAfRNNxxDGRe4qxTXeztKrhwJQYRLGnGWGV_MXlDTeB57LAFOkmIScr-4bbVo6gY0IK7GQ&gsessionid=QLShI3Zg2gt3agzJ99FdisAb1jibdbMylptJLzolvedkjfvfjcVD-Q)  
  <sub>Quantisnow, 3 hours ago</sub>  
  JPMorgan Chase & Co. restated the call feature of its Callable Fixed Rate Notes due July 21, 2056.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 324.33 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 331.08 (-2.0%), 50d 333.70 (-2.8%), 200d 325.40 (-0.3%); 50d above 200d
Momentum: RSI(14) 44.8 | MACD -5.024 vs signal -4.259 (histogram -0.765)
Returns: 1d +0.6% | 5d +2.4% | 1m -3.8% | 3m -8.6%
52-week range: 282.84 - 365.18 (now 50.4% of the way up)
Volatility: ATR(14) 7.50 (2.3% of price) | annualised 20d 31.5%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 861.29B
Valuation: trailing P/E 13.60 | forward P/E 12.63 | P/B 2.45 | PEG 1.32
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
Price target: mean 374.12 (+15.4% vs last close), range 312.00 - 425.00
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

- [Eli Lilly and Company (LLY) is Officially the #17 Stock Among Hedge Funds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edcd991844fa2b0e14430a0f48af8&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feli-lilly-company-lly-officially-224757883.html&c=10018218474635552672&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  We just published our quarterly rankings of the 30 Most Popular Stocks Among Hedge Funds and Eli Lilly and Company (LLY) ranks #17. Crushing the stock market consistently is the ultimate challenge in ...
- [Eli Lilly (LLY) Stock Price Prediction: Lilly holds above key support as analysts still see room higher](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edcd991844fa2b0e14430a0f48af8&url=https%3a%2f%2fblockchain.news%2fnews%2f20261201-price-prediction-lly-lilly-holds-above-key-support-as&c=14924523327806248931&mkt=en-us)  
  <sub>Blockchain News, 14h ago</sub>  
  Eli Lilly (LLY) was last quoted at $1,392.07, roughly flat on the session, with price sitting just below the 7-day and 20-day moving averages and above ...
- [New Analyst Forecast: $LLY Given $1720 Price Target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edcd991844fa2b0e14430a0f48af8&url=https%3a%2f%2fwww.quiverquant.com%2fnews%2fNew%2bAnalyst%2bForecast%253A%2b%2524LLY%2bGiven%2b%25241720%2bPrice%2bTarget&c=8660157176802911009&mkt=en-us)  
  <sub>quiverquant, 26h ago</sub>  
  Multiple analysts have issued price targets for $LLY recently. We have seen 19 analysts offer price targets for $LLY in the last 6 months, with a median target of $1550.0. Here are some recent targets ...
- [Eli Lilly stock: UBS raises price target to USD 1,720](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0edcd991844fa2b0e14430a0f48af8&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2feli-lilly-stock-ubs-raises-price-target-to-usd-1-720%2f70572136&c=7941210435597610732&mkt=en-us)  
  <sub>Ad Hoc News, 9h ago</sub>  
  Eli Lilly stock gains a fresh UBS target as the drugmaker heads toward a broader pipeline focus. The update keeps investors focused on long-term growth. UBS retained its Buy rating alongside the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,414.64 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 1,399.62 (+1.1%), 50d 1,296.58 (+9.1%), 200d 1,128.62 (+25.3%); 50d above 200d
Momentum: RSI(14) 59.9 | MACD 24.514 vs signal 31.368 (histogram -6.854)
Returns: 1d +1.5% | 5d +3.7% | 1m -0.2% | 3m +22.0%
52-week range: 851.21 - 1,443.50 (now 95.1% of the way up)
Volatility: ATR(14) 39.68 (2.8% of price) | annualised 20d 29.4%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.26T
Valuation: trailing P/E 45.91 | forward P/E 27.70 | P/B 31.31 | PEG 1.25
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
Price target: mean 1,482.65 (+4.8% vs last close), range 940.00 - 1,720.00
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

- [NVDA Stock Surges 3% as Nvidia Teams Up With SpaceX to Bring AI Supercomputers to Space](https://www.benzinga.com/markets/tech/26/12/63735672/nvda-stock-surges-3-as-nvidia-teams-up-with-spacex-to-bring-ai-supercomputers-to-space)  
  <sub>Benzinga, 4 hours ago</sub>  
  Nvidia and SpaceX unveil Kyber Galaxy, a Vera Rubin-powered orbital AI platform targeting satellite data centers in 2027 despite hurdles.
- [NVIDIA Falls 19% YTD: Why Investors Should Hold NVDA Stock for Now](https://ca.finance.yahoo.com/news/nvidia-falls-19-ytd-why-125800260.html)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  NVIDIA Corporation NVDA has had a disappointing run in the stock market this year. Year to date (YTD), NVDA shares have declined 18.7%, underperforming the...
- [Is Nvidia Stock a Buy After Its Latest Pullback? (Hint: The Valuation Says Yes)](https://www.google.com/goto?url=CAESsQEBxCJF188WOQMeFf8Ns2LD92yAQAO-MFdadEh8Pma3_tbJBYKpZ59pO6YhFCNaROIsBDEJqtvDiDlBhzgWbFyU5MXTvVs-LXWR4Stqr0_hXfjETreTRR4m29kAR8N-Ied7CqaaMablnyJpcSXrv8qMQDHVTKgtwmobHWWIWxuATNmBYjLEQbGkNLXFIB82YAkunlbN9bCe7sFer1GfMGwYQghqlXyKpujoTlITUaikGZc&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>The Motley Fool, 3 hours ago</sub>  
  Nvidia (NVDA +1.37%) has been one of the most up-and-down stocks in the entire market over the past few weeks. There are two major reasons why it has been...
- [Bernstein Sees Bargains in Chip Rout, Puts Nvidia on Top of 5-Stock List](https://www.google.com/goto?url=CAESfgHEIkXXrn1y8h9Pf9_xIoixt1pNu4TOcWCnNmECDaYmlhXTtS8Nvg_yeyF1x17QF3J5pqIs-AeC1ohVz1E3avHp3X8nxZj5695Ja-Y6mQRJ0iTE-5Q__9xZc4q4turhPKfMbaVmx8jFidxFzDmMsYE-9Xvb5XjMS5LSQ-mWQw&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>BigGo Finance, 1 hour ago</sub>  
  Bernstein analyst Stacy Rasgon identified Nvidia, Broadcom, NXP Semiconductors, Applied Materials and Lam Research as the chip stocks that still look…
- [Anthropic, Nvidia, Bloom, Marvell, and More Stocks That Explain Today’s Market](https://www.google.com/goto?url=CAEScQHEIkXXqloOskrUC4PlZVYGRHagHS_XZws9FA_n81mIDh10BLEuhWsed71oUTcD5q7xw2lCKyvx3vL1-0ts8mRBt38O2dxIetPLbDGhWcnzzo4kbyObsmUwf1m7JuTapkyU3NLtP_7Tf_IJ2FL-hv7g&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>Barron's, 3 hours ago</sub>  
  Coherent, Marvell, and other AI stocks rally, with Bloom Energy leading the way after a report says SpaceX will use its fuel-cell systems to power a data...
- [Nvidia Stock At $153: Can Congress Sink It?](https://www.google.com/goto?url=CAESoAEBxCJF10Ic27dVFwB2KLq2ujsg2Y-2wE-G_35Zlc52t7ZeGOvNGRTTY3R5YIKaROVZ2qXoDl4f3vmOLG-CdSTL96fjRapD1Noac-swP8aDn-RrJ3SgV-sUjkAXg3mqPh_KQUCHfbUwMRPh_s4g2bXBm6wr_7T9CAuZLoNVGvB1TomvkXShwbYH4hrJKjOV-IDEubOAfjDfW1qa1IWzu0g5&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>Trefis, 6 hours ago</sub>  
  Nvidia CEO Jensen Huang goes before two House committees behind closed doors today, Tuesday, Dec 1. Nvidia stock closed at $152.55 on Monday, Nov 30.
- [Trump Reportedly ‘Serious’ About US Stake In Nvidia Ahead Of Jensen Huang’s Capitol Hill Appearance](https://www.google.com/goto?url=CAESnQEBxCJF19ma78q4WMtl9C2YxYSGylkrmlH0LAu4tLkb8WlcdXTbOtkpAUdShcQ4l1LoECvMiHiTzmIJHlufC2R16cvWihgmw7VHTSnOZiQ-Tk3NTF4BpQc0bN3Zmey7mfq7Ylm_bT65fOnPshsmgRz8CXih4CchaMyp-NiPcmRRXNgG67ORKE-HnL04ok7algkeW9Pn6oZ_xTK5dkKB&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  According to Semafor, President Donald Trump has not yet discussed the idea directly with Nvidia.
- [Why Is NVIDIA Stock Surging Tuesday?](https://www.google.com/goto?url=CAESkwEBxCJF1_ffJXYiY4stRv5vgT3euh6hS2yixDjspXcKuq6NcO8Q6Lo-62OrpgaWLQXlvz1ULmxhE8OXTm6PgwXaamniLkWhUEv1sEIyIgg39n_oSfCCQpMXH5OXnK8CfMqnk-MTDaFgWlrRmAlcWfLYXq9PDtUKHvvCgVpFXbIhZbWbRi9WFfNM2x8M-WZdKb9RXEg&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>Benzinga, 3 hours ago</sub>  
  NVIDIA (NVDA) stock climbs 4.6% premarket on reports of a potential U.S. government stake and major AI, space, and quantum deals.
- [Nvidia Stock: Is It a No-Brainer Buy at $150?](https://www.google.com/goto?url=CAESkAEBxCJF15fC5KFKkjlj9Z_yAyp_E9oD2xaHb3YW7INZU8SenmxKZp2NaZFECNVf3_PSCBeqFabfW8sr9cvNERDLw7BLTS86o8GKviNsKZixgF20_FjACstFiBw5LBwUQfBqvZKW_JXeB9PYF7dPYpTX_zOSdX3jg8lq_IDZRLZNyJkGovQISZH-4M3pj4LmSOg&gsessionid=icHZ-kuuMJfDwa8LxJLeLBi2L3lzOb2fgA9w4Y28jZ1TOHve2SWOfQ)  
  <sub>The Motley Fool, 4 hours ago</sub>  
  Nvidia (NVDA +1.37%) appears to be much more stable since Jensen Huang was reinstated as CEO last week. While questions remain about his involvement with a...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 156.33 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 164.43 (-4.9%), 50d 199.46 (-21.6%), 200d 202.37 (-22.8%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -14.473 vs signal -15.797 (histogram 1.324)
Returns: 1d +2.5% | 5d -5.3% | 1m -23.6% | 3m -28.1%
52-week range: 125.53 - 239.24 (now 27.1% of the way up)
Volatility: ATR(14) 12.00 (7.7% of price) | annualised 20d 138.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.77T
Valuation: trailing P/E 16.79 | forward P/E 9.41 | P/B 14.13 | PEG 0.15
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
Price target: mean 239.11 (+53.0% vs last close), range 130.00 - 369.00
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

- [Novo Nordisk A/S downgraded by BofA Securities](https://www.quantisnow.com/insight/novo-nordisk-as-downgraded-by-bofa-securities-6810687)  
  <sub>Quantisnow, 2 hours ago</sub>  
  BofA Securities downgraded Novo Nordisk A/S from Neutral to Underperform Real-time NVO news, filings and analyst ratings on Quantisnow.
- [Corgi NVO 2x Daily ETF NVOC Stock Forecast & Price Target](https://finance.yahoo.com/research/stock-forecast/NVOC/)  
  <sub>Yahoo Finance, 16 hours ago</sub>  
  Find the latest Corgi NVO 2x Daily ETF NVOC analyst stock forecast, price target, and recommendation trends with in-depth analysis from research reports.
- [NVO Dec 2026 40.500 call (NVO261204C00040500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXP0b645RS-QD0KgMeC_0qvZ6313BE_SYvZp7AeQYL0fV0URlHePrIfX7rHeAp6W6wX-bLcUOFGhkNgjueQjsq5rc34guh-oyIuqjVh2sPGWiHDAONUM7-OFNxN6jt0sfT-v4Ibt3YWOpeIFU8Cg&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>Yahoo! Finance Canada, 22 hours ago</sub>  
  Find the latest NVO Dec 2026 40.500 call (NVO261204C00040500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 47.000 call (NVO261218C00047000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXdO4hK8CFRpBc7QOQXrdeUWFbya47IdZSl_hB07sbJ5Ys-MrqZjvkOY90aS4g2__Q5PaWkcH6Icf2Z84JQN_PFZIF11AEgs3wkr4ZkxoBuQ36l0HGAk4nbPXyRLSA5RlQNgyfU45g_ozY63meeQ&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>Yahoo Finance Australia, 9 hours ago</sub>  
  Find the latest NVO Dec 2026 47.000 call (NVO261218C00047000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Novo Nordisk (NVO) Stock Price Prediction: Bulls still have trend support, but selling pressure is testing the pivot](https://www.google.com/goto?url=CAESmQEBxCJF1xv70X8mtGpOfA-z_hqPHASeNgiXXYVXPWgOpOhfB-OhxCcl2HQDPK8KC_HeP4BK1xAO0Ipo2eyBkwnPhO930mOlPs_VU4pEi0-K6LbzblQoLyGMTPG0B1QTqSz3ZHqCsYcR1ANxzFYDmYNrfDMSOWo4Cp7OQgjVQ0LsxGs2LfyTGtQtNIysHA2vBL2khwkhbQDsZnk&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>Blockchain News, 4 hours ago</sub>  
  Novo Nordisk (NVO) is holding just above its pivot at $40.84, with the shares down 0.05% on the session to $40.90 and trading inside a tight 24-hour range.
- [Noom Adds Novo Nordisk's Wegovy to Clinician-Supervised Program: NVO Dividend Case](https://www.google.com/goto?url=CAESsgEBxCJF11bXigJbtrBA4KLSaY9h7nelO8IVGVhiMxSDtG1V1aoZXqZ7NyhL5riuo1ew2PdG-x6HQjLNxTP2PXoYhddSLaB6ZCkomfsdWIub8Bd9W0LnQU4Cwqcjke6cDgPiCVxtIA6KB7UJQwACrfz41E_ITkZhspyd-SbMTUsfCN6JrRFKAmz_mSEk7U5x9nnQAhCIfcKWATe7TI_D68URbX5bSeRZbbyazPMhplk59gjq&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>GuruFocus, 23 minutes ago</sub>  
  Digital weight-management provider Noom announced an agreement to make Novo Nordisk (NVO) Wegovy available through its clinician-supervise.
- [Novo Nordisk Reports November Share Repurchases](https://www.google.com/goto?url=CAESnwEBxCJF16W2m5o-Box4IXSmZnTY_Nk6zKC7Kq3gpUfSnaRJ2iiIzZEy2kCSQ4KPqXRs6PV6E2SqT7njVF9Kl9OtRtIjkTXqT0DT8utlsuK25-lWjd0iWaSkmzNgQ34iN6ZGqA-S-UwwQhOnfZAJVglUPTJuwnUsroHyR8HWpyUqqHrEFsOaEC-mdJpQmTyiWLiF4G7dapfZniwHJ6-zsjw&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>TipRanks, 23 hours ago</sub>  
  Novo Nordisk ( ($NVO) ) has provided an announcement. Novo Nordisk is a global healthcare company that develops treatments and support, works to prevent...
- [NVO Initiated by Scotiabank at Sector Outperform](https://www.google.com/goto?url=CAESkwEBxCJF1zQSUoQ8FD3UZGWFgYnQqUm6c6hrSWLLfAlYgzzUGaEEvY7f6CuxxTFEpctVCoKWUS7PzpifCdt2WVpS26a4rhvJ1IaSfNmCWy3oQahs70usmd63hsJbx011JeH1gj0pM-avSKyculbE2pIFqdu-smsQzT2LgW0S3OQ2hzXCxVMkFfz73ULc33L4VlFzvAU&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>GuruFocus, 23 hours ago</sub>  
  Scotiabank initiated coverage of Novo Nordisk (NVO) with a Sector Outperform rating, though no price target was reported. At a share price.
- [UnitedHealth Group (UNH) Stock Price Prediction: Bulls defend the floor, but momentum still needs confirmation](https://www.google.com/goto?url=CAESmgEBxCJF13c5ieUxtryHpPubr0P3IPqwMJO1QChmE0dwcDSx9s2v88aeaW6hi3mrILUOMKKEV4qACgRixlHnpt3FPfXfpt0BKDTwT0wbU8_wlNPZ-qxSEE6t1WYZzjiMmQr0MacZB5DvAwnMl5gJuEwiFEnXHYWlHHVbOw6Fh-AMB6Cnna7slMlYJt2ofDdxQ9QQCxN2PX4JuaZp&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>blockchain.news, 4 hours ago</sub>  
  UnitedHealth Group (UNH) is trading at $355.63, up 0.79% on the day, but still below its 20-day and 50-day moving averages. The latest Wells Fargo call,...
- [NVO Downgraded by B of A Securities to Underperform](https://www.google.com/goto?url=CAESlgEBxCJF101q0F8qlm7o3MMMzFh1JQLu3FdaD5Ph9z6QUniwO5TwZcBR9QhVxEDLkjP0uLYbJMSTdZmRkdgybCVajQtV5NezzqU330XAR97t6z5vX_jWj2fSELu257ePnTcNIcQlI5y4_hsk6KiYgl_1efIyIRrGX3ZpFfkIuA8b-zgo74KrdIqXo1INP8UqK2D_Zu0kQh8&gsessionid=Z7XAryRXH8elJxMvQI_3AHovpC0f6_Q8LohOoNod4i2Hc-G3OZO3HA)  
  <sub>GuruFocus, 23 minutes ago</sub>  
  B of A Securities downgraded Novo Nordisk (NVO) to Underperform from Neutral, with analyst Sachin Jain issuing the change without a price t.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.58 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 40.55 (+2.5%), 50d 39.39 (+5.6%), 200d 42.63 (-2.5%); 50d below 200d
Momentum: RSI(14) 57.5 | MACD 0.236 vs signal 0.105 (histogram 0.132)
Returns: 1d +1.1% | 5d +6.2% | 1m +4.0% | 3m -7.8%
52-week range: 35.29 - 63.98 (now 21.9% of the way up)
Volatility: ATR(14) 1.08 (2.6% of price) | annualised 20d 38.3%
Volume: 0.12x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 183.17B
Valuation: trailing P/E 10.50 | forward P/E 11.84 | P/B 5.60 | PEG 3.96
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
Consensus: hold (mean 2.79 on a 1=strong buy to 5=strong sell scale, 13 analysts)
Ratings: 1 strong buy, 2 buy, 9 hold, 1 sell, 1 strong sell
Price target: mean 44.82 (+7.8% vs last close), range 39.08 - 63.51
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

- [PG Stock Quote Price and Forecast](https://www.cnn.com/markets/stocks/PG)  
  <sub>CNN, 4 hours ago</sub>  
  Procter & Gamble Company ... PG is trading near the top of its 52-week range and above its 200-day simple moving average. Price change. The price of PG shares has...
- [Baby Boomers: These 4 Dividend Stocks Have Raised Payouts Every Year Since the 1970s](https://247wallst.com/investing/2026/12/01/baby-boomers-these-4-dividend-stocks-have-raised-payouts-every-year-since-the-1970s/)  
  <sub>24/7 Wall St., 1 hour ago</sub>  
  Retirees who held on through stagflation, the dot-com bust and 2008 learned which companies kept their dividend checks growing anyway.
- [PG261204P00130000 Interactive Stock Chart | PG Dec 2026 130.000 put Stock](https://www.google.com/goto?url=CAESbAHEIkXX85fST3ffHK7BWAUUhYcYqUBLpNz6wwEplECXzI8cF1Yx3D5oAcXY8M5ecV4-kj_XD0olXDKixpuRUf8Ipsn1XIJtidzI8MJluvWJFhG6a4ye56itJzUIGTAU_0B2R8PSYansutDzVQ&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Home Depot sale by David Taylor disclosed in 401(k) filing](https://www.google.com/goto?url=CAESrAEBxCJF19gV8uzK-cL8n-8DnyHTz6Y49Li17Pu46EncgOTVQDSaLIpzNU31FF-te-w35tUC4ANZLWA6tgbPjZ8_BSxxGENTT0Krig2rZFtjNm-kVBpVOFEkC6wsfSxgQMDJbIexM7sfIhRY-kL50GdVlZlhzjUKmtHgov9Y1k53uscuxE833V1GIMAV8OfePQhJNI2yDn3o140A0VpQ3CYHFzvKa7jVi4MBZW4H&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>Investing.com, 11 hours ago</sub>  
  Rep. David J. Taylor of Ohio's 2nd congressional district reported selling shares of Home Depot, Inc. (NYSE:HD) on Nov. 24, with the transaction valued...
- [Will P&G's Innovation Push Defend Share Against Private Labels?](https://www.google.com/goto?url=CAESsQEBxCJF14Q2oqo1z9-DEEDthHa45ApcZOv5Qqgk7tTvQwihI_ocN09-TZQT-vmoUmfQE9JDy_cWi-kOHe8n4AJZyTQ_8itVXkDme_MzevP-pSfHNxzQCHo0eMnGR9KDcVBLjfnft7qFCaOaYNhqoZkWlbrpEkuMr5tXL_2W57FzXuwHP7c5bUKtPC3mTBoDa_2NOAsQ4M2mTDD3gzVlydYiIJZT75wWPJziwrPsdwgllBo&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>TradingView, 23 hours ago</sub>  
  The Procter & Gamble Company PG, also known as P&G, is strengthening its innovation-led growth strategy as affordability concerns and intense competition...
- [Innovator Capital Management LLC Acquires New Holdings in Procter & Gamble Company (The) $PG](https://www.google.com/goto?url=CAES0AEBxCJF1-NdkHLKQtnBLOQ8f1s0cL1CmUOlSo2wQRepovemkyJRvodFs7PAWYI4xQpfQBykS-M8CmIz2u-JNqRDWAdYxC9NxV9BzGbbbGwA0aPeniyabw7BmC-MWNjchr6DSWTFgLaaoiVdssmu8YS5_swIJ018s6Ou8KFjH2D3FqOk5Cng94IzhxrKuyGDtiZl0ScVJOENV49Nr2AtPG0lKDRWaIrm_PWep3s78x8Ef8RAAIfytgKjEWjKRRdmAMN8cZsoOH0VPVh_UX_FHas_&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>MarketBeat, 3 hours ago</sub>  
  Innovator Capital Management LLC acquired a new position in shares of Procter & Gamble Company (The) (NYSE:PG - Free Report) in the third quarter,...
- [PG261204P00147000 Interactive Stock Chart | PG Dec 2026 147.000 put Stock](https://www.google.com/goto?url=CAESbAHEIkXX1hbegkqA6oZ1UKH1P3Qdm-ZhprxCTOoD-297QUHaxr5VK6uNP8nijw-1_waSgLcY6ShQVrjNvrvYQxj4HVu9cun85jS1HbIJV5iZ81dOxYVOsYxTgTLAIb3HYjlSADwB0YLSAstzLg&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>Yahoo Finance, 21 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [Can Procter & Gamble (NYSE:PG) Turn Productivity Savings Into Growth?](https://www.google.com/goto?url=CAESpgEBxCJF13KfI7eCLMWp77W2kS63IoUNJUyrkqint8M1qo2PC2dXJOGwbrEZqaamoOOb-bTMmO1KvdJ2J3liClLxajRu_TWPe8dwLOmw_oxg9yJSlhWw3D4LEntlIoZkahrNBOgkWZKRBiVd0ZTQdVkQBpMYoJefuTmUM1Cbsd36jid6nGjTcdEThXhH5vpyNpDvd2DM5AajhsGoyF_KZtabb_YccCTr&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>Kalkine Media, 13 hours ago</sub>  
  Procter & Gamble sets a multi-year productivity savings target and plans product supply workforce cuts as shares hit a yearly high.
- [What Procter & Gamble Doubters Overlooked](https://www.google.com/goto?url=CAESqAEBxCJF11kjzEXx8soPk3ld9l1Z4_XUouekj7-DVOB30nX1MMkGwvL_tSMgiwDeqQaYf7T6Y9VC6eEUyt7hyN5HYlC40USoEHi3pJ8z7efCxDIKqxJadEOeClWG4_Siy2aAQv4fa7UiODOs1bdoxfbh2j-XAvagQgERHmVw9n6rCbcgMK-HXYcpBEaLhfh9zJpVZzisQ4piUhkP6V34y2WxG2ILkMmsheo&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>Simply Wall St, 23 hours ago</sub>  
  If Procter & Gamble sat on your watchlist instead of in your portfolio, the recent move in the share price may feel like a missed call.
- [Rep. David Taylor Sells Shares of Procter & Gamble Company (The) (NYSE:PG)](https://www.google.com/goto?url=CAESvgEBxCJF1-5ddYr0RS-3rCbc9kW7fLReHPOEQPFpqxPG9pIk_QN9PalpYTwlJJWKQnNit0NNY0POlQt2IkTXY0pc5xjRyP3PlSooe1JbP4hBHOIaQtqjfb1CRpNbgYy-kXwIvkb-7OyuwrKGWcgdO6_1ZV3aqOWsUs4EYAZNDpEJF-U_sdFfTCXzleDJtRPL688YfnUA0e3dtyHKUEi3eGYTfwEIe_f75pPlyxqghvtz_mYLWGYPc__Mw44EbUUA&gsessionid=DJEfm2L-bt0q1GFAh_DYf1MlP4Uo8wEZXmGfavRc07AFhpZ6XPV2jw)  
  <sub>MarketBeat, 8 hours ago</sub>  
  Representative David Taylor (Republican-Ohio) recently sold shares of Procter & Gamble Company (The) (NYSE:PG). In a filing disclosed on November 29th,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 172.53 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 169.51 (+1.8%), 50d 159.92 (+7.9%), 200d 150.64 (+14.5%); 50d above 200d
Momentum: RSI(14) 64.5 | MACD 3.551 vs signal 3.786 (histogram -0.235)
Returns: 1d -0.2% | 5d +1.7% | 1m +6.8% | 3m +18.0%
52-week range: 138.04 - 173.23 (now 98.0% of the way up)
Volatility: ATR(14) 2.82 (1.6% of price) | annualised 20d 18.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 399.89B
Valuation: trailing P/E 26.02 | forward P/E 23.23 | P/B 7.36 | PEG 4.35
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
Price target: mean 177.26 (+2.7% vs last close), range 151.00 - 197.00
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

- [Royal Bank of Canada (RY) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/RY/)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  3,166.09% · Previous Close 189.33 · Open 188.25 · Bid -- · Ask -- · Day's Range 187.60 - 190.32 · 52 Week Range 152.51 - 218.57 · Volume 931,552 · Avg. Volume...
- [Royal Bank Of Canada (RY): RBC sets 15% buffer, 21%+ cap on S&P 500 notes due 2028](https://www.quantisnow.com/insight/sec-form-fwp-filed-by-royal-bank-of-canada-6810451)  
  <sub>Quantisnow, 4 hours ago</sub>  
  Royal Bank of Canada is offering notes tied to the S&P 500 Index that mature December 21, 2028. Holders get 100% of any index gain up to a cap of at least.
- [Over 24,000 RBC employees volunteered more than 368,000 hours last year. The charity day spans 27 offices.](https://www.google.com/goto?url=CAEStAEBxCJF1xol3uTTtMJIXc_IlmA7C8MLi-vGxFBBTSvcac-Jzaiem5HquIryfU1aDxmuP_ydOjyKqxxDJJLDdVx4YpBF2jIncn3hqTOfeFXqyc-LR7lOrnVrNpHltdW9vwapZV0zk8IPsgergdo72eo3SzSEcTLiehYLpIeDMy1YPEWi1K0-La4SqcJefdKfwqRvXeR3mJzj5t9bVq94bAIx_df7iNdGFT00iyEdUlDGntZl25w&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>Stock Titan, 3 hours ago</sub>  
  Launched on a New York trading floor in 2015, Charity Day has supported over 200 youth charities. RBC will offer employee donation matching on Giving...
- [The Toronto-Dominion Bank (TD.TO) stock price, news, quote and history](https://www.google.com/goto?url=CAESZAHEIkXXDzONChdZgWRi2J3urk2YbJ6xPIj-KV6QtkBrI_Yuf2Q9uLYmYrKHwgDRd68l_TFqgGxz-L0z3k3caMdFwKGmDTawewWnrzi97rErctutb_XasewfMCUlSBvUBsuFXSw&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>  
  Find the latest The Toronto-Dominion Bank (TD.TO) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Canada's big banks expected to wrap year on soft note amid trade uncertainty, rate challenges](https://www.google.com/goto?url=CAESzQEBxCJF1zfSqRZPZW3t0R9JVuFzfE8ojTZCeNrfo9Pqk5eo6dQvZcIZSKpsUMGhIjChEWqXF9cbfMcKmB_6dpKELPCWnpsXUKjXVsaaY9f35w-TWg4T8Xd8gHPKSXJQB4ZXCEjFKSyOSuV-5WY7zqsogBAWeCt4neqsumJ2iCDPRAjhqVDQktDfKYnMyq9OGHEOEoIDt8gTe0dOnhHqRvDx2O1NVWdyeg5McJqBgJA04Pgq6_lzQIdsJE3ngmwW8IyJplcf-jvn4ug25-dr&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>marketscreener.com, 4 hours ago</sub>  
  TORONTO, Dec 1 - Canada's big banks are expected to show the burden of trade uncertainty, higher interest rates and weaker capital markets income on their...
- [(RY) Trading Performance and Risk Management (RY:CA)](https://www.google.com/goto?url=CAESnwEBxCJF11XLMdmYSI30JixYOqcqp-yytd0QkcuzIyu8xR74kNIBNKECxUkt8FF7WbQ9EfPw7R28ysPt9gOXMahvQ_V1ZPlbZjTJesmP5gOX58qXGURDtc_kM19gsuWE414XIct4FTvjul3e0QiSZvR_0E9are_aUytOzYtF-V51cOF4Z5HM8C0TEb_yEQeVfapK69g28_TghDU-9dBbk9M&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>Stock Traders Daily, 19 hours ago</sub>  
  Check the time stamp on this data. Updated Proprietary Signals for Royal Bank of Canada (RY:CA) available here (RY:CA stock signals).
- [Why Did Royal Bank of Canada (TSX:RY) Rise 0.295% on November 30, 2026?](https://www.google.com/goto?url=CAESnQEBxCJF1_OI-v3ejYAJ6ekiLuDDvHu0OQw6paiPn4g0dbQ_Ifnd0rGNG1uPLv6JNsyRXdVA2g6N3nxWh2wyt21EnZK1v6UxE9YpaWZRzlKEAMHg9zxwA9I1Q43YoUIMPITffEqXpnxdIwtEYyaQrof2iByPPvRbFXrK6y7zv6NW6LUg7xEO6mnslp7Rr0ffbYgZBt7kgis1J-3v4wR4&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>kalkine.ca, 4 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [The Toronto-Dominion Bank (TD) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYQHEIkXXXFVqckQ8Rz1ykoFayYWBIxzXuU3NoE3oYxE-FsIMwfdKMPhkwlt3syL8q_FDLNwVTOy9BNeRARRMd_SnSnjHajnN4DmTBSlKoRi5VEFoEPXUv1IrUF7Orpg9Yok&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest The Toronto-Dominion Bank (TD) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [RY: Royal Bank of Canada prices SpaceX-linked notes due December 2029](https://www.google.com/goto?url=CAESjAEBxCJF187BUnDOjtB-tO5xu77BPPNlvdo1WepyesIVkaoeeo5M7WOI8QZ1oDhDFcGwUwefNz2bfDaSM-VOl7aEj8SFbSN-eSqerKHXtSX-Jqo7WOBzJkFgZkOum3kDR4VCOGa9MnGGQmJ92yRH-RC_zLYjoESYCZRGttmQljO5NvzMPDM54y8K2l2LxQ&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>Quantisnow, 14 hours ago</sub>  
  Royal Bank of Canada is offering securities tied to the Class A common stock of Space Exploration Technologies Corp., with pricing on December 16, 2026 and.
- [The Toronto-Dominion Bank (TD.TO) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZAHEIkXX66TnYu_vcejQw_OzNgvQt62xJJjK1sWfGDidTuOQfnv_xF_idaVn9hCbS_PuMbCmCgj9mntlya7jN4Z0w4lZtFXkZQEfPLZE65RIVWENcBqckdxzYGlAfVWzllLl8sE&gsessionid=f4bXPCQQqwwmOK1dcHEXnIktAKdltouLAn_fej2uqXNibjkS1lCEZQ)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest The Toronto-Dominion Bank (TD.TO) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 189.25 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 196.19 (-3.5%), 50d 197.64 (-4.2%), 200d 192.06 (-1.5%); 50d above 200d
Momentum: RSI(14) 39.4 | MACD -3.577 vs signal -2.753 (histogram -0.824)
Returns: 1d +0.8% | 5d +0.6% | 1m -6.8% | 3m -7.0%
52-week range: 152.89 - 217.87 (now 56.0% of the way up)
Volatility: ATR(14) 3.60 (1.9% of price) | annualised 20d 25.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 262.00B
Valuation: trailing P/E 16.54 | forward P/E 14.86 | P/B 2.75 | PEG 1.76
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
Price target: mean 203.86 (+7.7% vs last close), range 182.68 - 225.05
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

- [Teva stock gets Overweight rating, $50 target from Morgan Stanley](https://www.investing.com/news/analyst-ratings/teva-stock-gets-overweight-rating-50-target-from-morgan-stanley-93CH-5057590)  
  <sub>Investing.com, 7 hours ago</sub>  
  Investing.com - Morgan Stanley resumed coverage of Teva Pharmaceutical Industries (NYSE:TEVA) with an Overweight rating and a price target of $50.00,...
- [Teva’s CEO Just Sold Another 250,000 Shares After a 54% Run in Teva Stock](https://finance.yahoo.com/markets/stocks/articles/teva-ceo-just-sold-another-145229724.html)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Teva CEO Richard Francis sold 250,000 shares for about $10 million, cutting his direct stake by 42% across two sales under a June trading plan.
- [HSE Under Pressure As Petition Launched To Curb Use Of Israeli TEVA Pharmaceuticals](https://www.google.com/goto?url=CAESqAEBxCJF11d2i2a4wnVkh8vmOHk_lteZI_mIlFo-j9xcozlkpqZM--29i_g9pEPdWes9wSX6UnLg1f9Jktvf9E3mPiJ8O2sL1FN0RZGPPOM0IHQ_h0rYnBD7iok_t0MHNgMsPieUWth4h1QqfkwaipkcdG1MzBujr76Ra3QpxADp8EYpWSYxhy4eazh9oaRTYhfpye9Y8goYdIcY2ug_QArl94Oz8Hcdeww&gsessionid=3MWjD7icc86WhheaTa8MXcu1SUoxgYGn0hXaybYxx08vCx0zNQiOtA)  
  <sub>Aontacht Media, 3 hours ago</sub>  
  A petition to the FFG Minister for Health Jennifer Carroll MacNeill, the Health Service Executive (HSE) and Children's Health Ireland has been launched to...
- [FDA Approval for TESTOSTERONE issued to ACTAVIS LABS UT INC](https://www.google.com/goto?url=CAESoQEBxCJF1wiKTg3a5GI7LODObz_NtOJ1sr2jyea8sHWbMwAqibAWuLz1LBMQqs9JXWXsEHZTa8eDpBuKN3MS8FV6as7NtdDmdStIGS-VFmXV3Hg-FiXvKcZcNPXfw-24LeuZFcbDlsBX2XWUWkM787EHeeRNlJ76-KBRBDyuzgD8THsHE9mGwizaSfAj3PikKsotWVpFgTEW8zdlBgrA2kq5Yw&gsessionid=3MWjD7icc86WhheaTa8MXcu1SUoxgYGn0hXaybYxx08vCx0zNQiOtA)  
  <sub>Quantisnow, 5 hours ago</sub>  
  Submission status for ACTAVIS LABS UT INC's drug TESTOSTERONE (SUPPL-7) with active ingredient TESTOSTERONE has changed to 'Approval' on 11/30/2026.
- [Teva Pharmaceutical Industries Raises 2030 Innovative Drug Sales Target to $6 Billion–$7 Billion](https://www.google.com/goto?url=CAESogEBxCJF13wRgeC9B28H1dMRGOwKtCWc42C0qtYNGCLdnjIzsFsp8nnztTkBPs_xOn_9_Qzv92xnBVLxU5MBS5rpMKfHI7QweJ0bX7O7G7xc97PI6PoAP6orOBCjqvD526EAVsVNYgqdiRIbmhRlxaTlHGJ28nz3GhhQ1n_sSqCo23QxzYBpt9MvHZbTiK9yKPsa6VWFyjD-8EKjG1_LXaB1SBU&gsessionid=3MWjD7icc86WhheaTa8MXcu1SUoxgYGn0hXaybYxx08vCx0zNQiOtA)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  Interested in Teva Pharmaceutical Industries Ltd.? Here are five stocks we like better. Teva raised its 2030 annual sales target for innovative medicines to...
- [Teva at piper sandler healthcare conference: pipeline and launches in focus](https://www.google.com/goto?url=CAESwwEBxCJF15offeWZl7WUlYmfh7gvemUgi8whjmfwSXrtGqMFTQGXrBVIld5Jm25ptmVBxrFE04unJrYuKY4_7l_mMD-lIhQP8cliEfXlxfFhnXijnQyxyc3DEakBd6U4Z9zr67GehNYwuNwt1RLMz8SXxfM5kdPEevC6w6-sWigEabik_LXNGw3YfDEyFcqGL_p5ghjLwuhkvR4sSY9fX6-WsJNyue1yqiUwD7eAMmK_lwWeCd9QhiScouJXaE7-_BCdIfc&gsessionid=3MWjD7icc86WhheaTa8MXcu1SUoxgYGn0hXaybYxx08vCx0zNQiOtA)  
  <sub>Investing.com UK, 37 minutes ago</sub>  
  Teva Pharmaceutical Industries Ltd. (TEVA) used Tuesday, 01 December 2026, at the Piper Sandler 38th Annual Healthcare Conference to lay out a strategy...
- [Teva Raises Drug Sales Target as Pharma Sector Gains Momentum](https://www.google.com/goto?url=CAESbAHEIkXXKncKhKH5aiVtAnAZ4xf8DseSsrOc0peYxJL-heuvjNPWGHuw1bkfUj2fElM7UMuGMhs58cD_R1WNw-a_Uvh2X9uJmPlJMUib6AgOny7-G_L8sNEWGgo9ErnQb18XQfzc-osmq6kilw&gsessionid=3MWjD7icc86WhheaTa8MXcu1SUoxgYGn0hXaybYxx08vCx0zNQiOtA)  
  <sub>cwibc.co.id, 12 hours ago</sub>  
  Teva raises its 2030 innovative medicine sales target to $6 billion–$7 billion, while pharmaceutical ETFs post gains and Santen expands workplace AI...
- [Teva CEO sold 250,000 shares worth $9.94M amid 54% stock value rise in 2026](https://www.google.com/goto?url=CAESmwEBxCJF14wE4F-kZJEKz4-rPr4pEjvotFiBpbU4jBy3pjxtyV8q-v9RvNDdS7cHEiJEEAW5NN9t2A7fwVNscudANDyC5jNn3bq_Aimzsll6M6FEXq8WwZCV7mZ7DKGZWqMFRV9vjtNLnCYKhhV2tMky50DjdKdoEiWK-w2s3ao98r1uAmB_9Xz0UbLNSy_FESlaGvihDb0ScLi5lQ&gsessionid=3MWjD7icc86WhheaTa8MXcu1SUoxgYGn0hXaybYxx08vCx0zNQiOtA)  
  <sub>Pluang, 24 hours ago</sub>  
  Teva Pharmaceutical Industries' CEO Richard Francis sold 250000 shares on November 25, 2026, for about $9.94 million, following a similar sale earlier in...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.53 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 41.48 (-4.7%), 50d 40.71 (-2.9%), 200d 35.42 (+11.6%); 50d above 200d
Momentum: RSI(14) 42.5 | MACD -0.331 vs signal 0.005 (histogram -0.336)
Returns: 1d -1.5% | 5d -1.1% | 1m -6.1% | 3m +9.2%
52-week range: 26.72 - 44.50 (now 72.0% of the way up)
Volatility: ATR(14) 1.37 (3.5% of price) | annualised 20d 41.4%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.12B
Valuation: trailing P/E 91.93 | forward P/E 12.63 | P/B 5.78 | PEG 0.95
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
Consensus: buy (mean 1.53 on a 1=strong buy to 5=strong sell scale, 15 analysts)
Ratings: 5 strong buy, 9 buy, 2 hold, 0 sell, 0 strong sell
Price target: mean 50.47 (+27.7% vs last close), range 42.12 - 57.00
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

- [VPR Brands Expands Next Generation Intellectual Property Portfolio and Launches TRBM(TM) Corporate Co-Development Initiative](https://finance.yahoo.com/technology/articles/vpr-brands-expands-next-generation-130000089.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Technology Development Targets Product Safety, Authentication, Thermal Performance and Manufacturing Efficiency; Company Invites Strategic Corporate...
- [TM..B Stock Price and Chart — BCBA:TM..B](https://www.tradingview.com/symbols/BCBA-TM..B/)  
  <sub>TradingView, 15 hours ago</sub>  
  An easy way to get Toyota Motor Corp ADR Cert Deposito Arg Repr 0.06666667 ADRs real-time prices. View live TM..B depositary receipt chart, financials,...
- [TGI Solar Power Group Announces Pre-Launch of TGI GRIDNEXUS(TM), a Two-Sided Verified B2B Marketplace for Power Generation, Energy Storage and Infrastructure Sourcing](https://www.google.com/goto?url=CAESlgIBxCJF15Jbea7MeHr5XAq8F2YRNoV2UvGksjs7c5ru_QVm3LQg0Kdr9X3lhh_euogc0ZOtgyY8N2-MafQgrYiBl4Pdr7ztkyq8hClzyfpEcmxZzcYkullY4X6PmCFwF14D-UqonbqHpXspXvMGYlOReTU7xTp0tQNZwAPs6Mip23QJND3636au4kmhg6r7graBMzNxrqe6hSShlPyD5ekLyioZ3XAsdV10Tdv7IQKdQ-B40HXrlGMzuIQrZCebdhEJj53dllH0yGpYo5GG0t5H1ew_Ygtfdx_zMn8lTfo7CvnbMp9u1BRXjNkvqgVKs69gK0coD23B8Z8mqMb3XhdwOjGJn3nPMMaC2hiZOSgRuHadLZIbfw&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Morningstar, 17 hours ago</sub>  
  MIAMI, FL / ACCESS Newswire / November 30, 2026 / TGI Solar Power Group Inc. (OTCID:TSPG) ("TGI" or the "Company") today announced the pre-launch of TGI...
- [55% of leaders needed data their organizations had deleted or made inaccessible. Those deletions delayed AI adoption.](https://www.google.com/goto?url=CAESsgEBxCJF19O8LnOsUcSHVxkNWSUz9Y17o2hVfytvQXV2hqHmH6jr64o2B4HuwFHxIUeG-2bs-FYopKlS3ThKk5zf6vqTh9RZf_o4nXM2jWQr0-GWb7J-ifULNpvr-vW-d8RLBgj_j2-hv870Dh3_s66aG-qZ-bkQI44kTZMOXgqiamTaqbch-3DE1FD_Gtzn5eVE1COkyaX94J0PxgVMAXKsKhJtKO-5NU9l6Um0dZhNeV-1&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Stock Titan, 5 hours ago</sub>  
  Recon Analytics surveyed 2537 enterprise decision-makers for Seagate: 83% cited cost- or capacity-related retention changes; 92% say data value rose.
- [TM Jan 2027 85.000 call (TM270115C00085000) interactive stock chart](https://www.google.com/goto?url=CAESdwHEIkXXme1YrMEN6cRzg-4ZbpH92IWoR7y-2bNznyllnU5z916z7g9oO1oDimxFN7Cf15r_T282nEzTVozqBDfle0ZJY4dFka5UXmpWXI9nDpn1rudUC2q9SRq7OXut8c22kCXhLGiD_8WhTW69CscgJsY-KHzI&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  Interactive chart for TM Jan 2027 85.000 call (TM270115C00085000) – analyse all of the data with a huge range of indicators.
- [Sensex Today Tanks 538 Points | Nifty Below 26,000 | Nifty Auto Index Down 1.96%](https://www.google.com/goto?url=CAESkAIBxCJF15rTqtAK1UUWddoM_kNb9IIGjaY_IMloRoem1IdxEfkhTq8EHr9jAylGZuIEvJtsKjTP3afuq89vCkCu3gkO8VwPyqLroYejCoza5Syw_Etq8KM0Y94y8qDKM_lk6WytdzVgqnAP8De-Cw5BH9P5jcwC5M4u9lcrq9KvzJEXzEQ5bm_EYDKqem1MiVKO5cs_hxzjsjYaclaU_PlpP1HLD_Fqk8Ar2gUUfAxkkGwPUPhPe3hnvBxADEq9Nl6wgA3DF7cLRCxWzxdC4xu52VvGLshDAcS3TbB_cr6JBlyuZXhsWqMJ2QeMsjkKuu5MIsRMoclrGwCL-O3HW7dRieZl-lvPD74srKE5KMtR-A&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Equitymaster, 4 hours ago</sub>  
  The BSE Sensex ends 538 points lower, while Nifty ended 257 points lower, down at 25893.
- [Toy Stocks To Watch Now - November 30th](https://www.google.com/goto?url=CAESnAEBxCJF13K_IW0NPywKEo7A7511Xmdt-mf6GsOHBXJie7vdQIsIanVyBRRDxPJ6k-2aGVDt3GRZMgYdgVeEKk71AmNsWOceyH1d3ONi7mQcHwkmcs2NsiU0FBxlUBRmyvzZ6lKN0xV5_K4gk5AgEk6KEiz5ANuI4GofdtkLAxPxEwxfW22RLcvkyr3wAJ0sr7DA_qUT5xvAXEUacZg&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>MarketBeat, 19 hours ago</sub>  
  Hasbro, Toyota Motor, Mattel, MINISO Group, JAKKS Pacific, TOYO, and Tron are the seven Toy stocks to watch today, according to MarketBeat's stock screener...
- [Hospitals can get 24/7 remote help for high-risk pregnancies](https://www.google.com/goto?url=CAESsQEBxCJF1wGVJv2IQ0DchoXDQiMHEToVHHPoqzarw4hSrgu2Ec5nzb1ivZh46-PAoUvW2XnFLEsH5vGv8eilksyLDIUAqz6x-_413BpAAJl-4JDJJgwa8_32JPjlV12aA3J86FfFxh6EKK9paX-WWjBs4IT8JXuoa6zZAeOtk4knBJehqoKh10pAwIc4HAYZhjLTwqbf4ow9Zd7r3BD__PBQO5XaknVfa4IgU4-JVgB-MmQ&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Stock Titan, 3 hours ago</sub>  
  Hospitals and clinics can add remote maternal-fetal medicine coverage or fetal ultrasound readings, separately or together and without an on-site...
- [How Toyota (NYSE:TM) Is Navigating Diverging Global Auto Markets?](https://www.google.com/goto?url=CAESpwEBxCJF19sVBaynIVUfJS_-SJi-JA0fTC7P4k0XHE6PsRr2_GxWk6Mpe5IjHVEy5lBTunft50tMtHK3V9j9RAK79-ktUQ1j9sSeC46JyJAcT7se8L4UFaOqL6AkmBK7CGfWlqQw1dRFkJJVyjivIbmzeXbPhmbzUZKcEKPXrSzE4UAtl7f7HmlyGN_Atz9t1-irNg2ByRbHz5p31TPtzITFxBxBlEm87Q&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Kalkine Media, 13 hours ago</sub>  
  How Toyota (NYSE:TM) Is Navigating Diverging Global Auto Markets.
- [UY5J.Z Interactive Stock Chart | STX BE TM I Stock - Yahoo Finance](https://www.google.com/goto?url=CAESZQHEIkXXgnVR2qEYgGmEaxIneymd7WMQ0OMqHkxezgx05yLnjAqV746il7ZXRT1SNVYGn2KF2inAjx9QNE-nyIDVilq_1FH2JWe-v1-IEYXUUQj8p-cp1Ez6gG59aO26NtxH458B&gsessionid=qTJ-PTfUiCFpn-HcckEu1IRGs3Yvm4-Rw0GjeWE9_g5WPBP7UNNKdg)  
  <sub>Yahoo! Finance Canada, 20 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 213.68 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 211.49 (+1.0%), 50d 198.85 (+7.5%), 200d 196.44 (+8.8%); 50d above 200d
Momentum: RSI(14) 58.4 | MACD 3.943 vs signal 4.422 (histogram -0.479)
Returns: 1d +0.5% | 5d +0.7% | 1m +9.2% | 3m +7.9%
52-week range: 166.50 - 248.29 (now 57.7% of the way up)
Volatility: ATR(14) 4.22 (2.0% of price) | annualised 20d 41.0%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 250.77B
Valuation: trailing P/E 9.74 | forward P/E 13.54 | P/B 17.01 | PEG 19.39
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
Price target: mean 238.08 (+11.4% vs last close), range 230.00 - 253.00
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

- [ExxonMobil Holdings (XOM) Gains On Oil And Dividend Strength, Is The Stock Still Cheap?](https://finance.yahoo.com/markets/stocks/articles/exxonmobil-holdings-xom-gains-oil-141231270.html)  
  <sub>Yahoo Finance, 33 minutes ago</sub>  
  ExxonMobil Holdings (XOM) is back in focus after a cluster of developments that all point in the same direction. Higher oil prices tied to geopolitical risk...
- [ExxonMobil (XOM) Stock May Be 26% Undervalued After Angola Block 15 Approval](https://simplywall.st/stocks/us/energy/nyse-xom/exxonmobil-holdings/news/exxonmobil-xom-stock-may-be-26-undervalued-after-angola-bloc)  
  <sub>Simply Wall St, 34 minutes ago</sub>  
  ExxonMobil Holdings has delivered a powerful run over the past several years, yet the sharper swings in recent weeks raise a simpler question for you as a...
- [Where Is ExxonMobil’s Next Growth Coming From?](https://www.google.com/goto?url=CAESpAEBxCJF1-oiowID3-sS9NWP5Hrg45wXD3dWWYRashjv08pv_zhKTdBmimCvaBZIqx8F084MTI7cjcxlrqOhOAeL34l0c6WsjTSFSM8pmxm_3GkaF-WmBcRBzUEGLxCtdGg9Se2xPjSX33BweBV1fR6FXkQLXRqCMfaQ4vX0uzBjW0wCZ4zZ_gji6KPKkTaiK3kP6xZ9ugNoe1LhzNmmNxymS8EQsA&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>Trefis, 19 hours ago</sub>  
  Today's big story: Will The Nasdaq Jump Before Dec 31? Exxon Mobil stock closed at $160.18 on Friday. That is 14.5% below its highest close of the past year...
- [Petrobras: Potential 12% To 15% Yield, Plus 65% Upside (NYSE:PBR)](https://www.google.com/goto?url=CAESswEBxCJF10R58L9VFJHgfMkqWqozpjlvdhycpaVpL7hW-4JaA_5jxp6YwPps_tYrwzU8OFFEHRZ_WEm23Fk7oAHalPZ1hXosYC2a6zXURjjjQQXLmgWULwWR-whoBwYwmCrU9uhzri_I7zxrnaqgtRWofDrbZJvfua1rDpb1sAhn4zJwh0W395HMx5irMlfRc54SpZtx3jKSwZJ9qwoJQVAkEKIXdCSmsQPENOt6No2wGu5YHQ&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Petrobras (PBR) stock is a buy at 3.5x forward earnings; its ADR could rise 34% to about $20, plus nearly 19% in dividends by 2028.
- [This 3 Stock Combination Pays Dividends Nearly Every Month](https://www.google.com/goto?url=CAESngEBxCJF1zGXTeizUwA2flpFNg6NVU2yPcapOzYpMdSF3o-zMvpmmwCLwYLLtcKLKNH0s-tI9ujHSndfL975mS1d0E3b91xFsNk2DHmFFMeMy4ryI8PPsjqotfyW6WPBwK9c52oucmzCRSQOfiRPNKUE0jywYOl9RWRfGfQ0_CdgQFey7mh0Tn1f4ZEonw0fsAvCLscV0TsF0dWsIa-jYQ&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>Zacks Investment Research, 14 hours ago</sub>  
  While most stocks pay quarterly dividends, investors can still construct a portfolio that allows them to get paid nearly monthly.
- [ExxonMobil Corporation $XOM Shares Purchased by Integrated Wealth Concepts LLC](https://www.google.com/goto?url=CAESxgEBxCJF1zrH4WoL5DhfCWKAlrFTm4jvT6AwTcmikZi-hoYw7LSxF6E9HKYlW7n8ZHeKhDEulJPMADZAiowbikDLu5YUofMih8A6WMgW5ucl-ok_FGrBmnRegYEetk12AgUlAO8bNYmhOJPjX7m1xhQrQPFGH2PFHvuCARWtuEC23fqlQuoKbQxZfoJkVgr-s3CYzfn9HFwlAO_D_XOrzInPMyb6Bndp7UadtUa5P47WMe2EdipRxBss9laWazGkVoiJWoPaHUs&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>MarketBeat, 3 hours ago</sub>  
  Integrated Wealth Concepts LLC lifted its stake in shares of ExxonMobil Corporation (NYSE:XOM - Free Report) by 239.5% during the third quarter,...
- [After gifting 5,000 shares, ExxonMobil (XOM) executive Jack P. Williams Jr. held over 1.1M shares directly.](https://www.google.com/goto?url=CAESsQEBxCJF1wSAox70xn5Y87pvCWRHjOFvidhB6Ncas5dBGtfuUMjkw15ktk7AnbPTyPFhsyTbVkzlUzi9FhChQBEBKUP3sYQWQWWpw-aqC-eG2PT1b7Q-DwteKdkLlSK2mbwdpaiBMq4heqQpx-MpbHclo9_wX0GJJNkul3Wm2gOR_uBxPDx4MLrKz7ur0OFKYBUTK1TZROmQ6eBkVQWhUmNexX0_fTm6QVFgPzb1vUbKAYc&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>Stock Titan, 16 hours ago</sub>  
  Jack P. Williams Jr., Senior Vice President of ExxonMobil Holdings Corp (XOM), reported a gift disposition of 5,000 common shares on November 30, 2026;...
- [Gjervik Staale: 3,798 XOM Shares Withheld Nov 26](https://www.google.com/goto?url=CAESkAEBxCJF1zljq9pQnc-CwgWSx8EE6O_goDJMt7Xuk1MWcTgZQa_8QsKRwwVzc0IiFMsbXbfUMKFlZUyAEHPw1dGh5QopxOYHfG8mpHgpXu98G0JYNQuofnCkh0vyKK5lP6r8y_Q9vBJqduK7iK4ClwDKMwrRan59iD32wjHJMvwPPJmM9sQ4rfEmqxo7ukli3KI&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>kalkine.com, 19 hours ago</sub>  
  Executive Officer Staale Gjervik filed a Form 4 with the SEC on November 30, 2026, reporting that 3798 shares of ExxonMobil Common Stock were withheld by...
- [Fund Update: New $13.1M $XOM stock position opened by NewEdge Wealth, LLC](https://www.google.com/goto?url=CAESrQEBxCJF17iM_kOrrjM77GTXzkr9orzf5BQL4ViCELYYF1c4i8Z5ahe7l6-VZAi2L5LwJZGBggR4GE2ym42y5YH8TWPxSXPQm0pfn0Qpc1z58IeTFSA9AyDATmTzo-ermZRdgmicbZ-RIVfePayszTvqRWm8Re6P9hnsQ0zNig2zJ4xJDNQul7rGevIJcLVhGG1eQ8fo5WFCnr1OnO0UQ4txP8Fuirj3aygABS7MyA&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>Quiver Quantitative, 24 hours ago</sub>  
  NewEdge Wealth, LLC has opened a new $13.1M position in $XOM, per a new SEC 13F filing. This disclos.
- [4 Rock-Solid Energy Dividend Stocks Built to Fund Your Retirement](https://www.google.com/goto?url=CAESqAEBxCJF1-qpKLjhYqZL8YhdEmI2FW_5Yudec4oqwwmSjGabt9x9-iGUBtrKKkvonejyHA189hWVkucLgArSLz3Yiu7ZHbX6gAndpMNgASNZK49HHL1VWJJ26ufWX5ujNPmyCD4tU_M8UXxfKSCfSAoAu2mxJLGS63TQOrzKpqjp4opVeLH8FSfeftrPoUBO7-ZdFUaVWx5Hq4boB86fcp4pDA0vt2BtZ2o&gsessionid=0Tvhx3aaPW0YV3uPSYI3Zj9MtanLrc6-pANGQWtRALadf3PbxQB2Ng)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  Exxon has raised its dividend 44 straight years, and its free cash flow yield tops its dividend yield, so cash covers the payout.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 163.93 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 164.33 (-0.2%), 50d 168.86 (-2.9%), 200d 157.11 (+4.3%); 50d above 200d
Momentum: RSI(14) 46.9 | MACD -3.131 vs signal -2.942 (histogram -0.188)
Returns: 1d +1.5% | 5d +4.5% | 1m -12.5% | 3m -0.4%
52-week range: 114.68 - 187.25 (now 67.9% of the way up)
Volatility: ATR(14) 3.91 (2.4% of price) | annualised 20d 28.6%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 668.73B
Valuation: trailing P/E 16.87 | forward P/E 13.13 | P/B 2.52 | PEG 1.24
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
Price target: mean 184.41 (+12.5% vs last close), range 162.00 - 213.00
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

### Farm goods basket (DBA) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Yield curve unchanged, no policy surprise (yields up 0.06‑0.09% weekly)
- Price above 20‑day SMA (+1.4%) but below 50‑day and 200‑day SMAs, low volume (0.05× avg)
- Fund flows flat: 0% share count change over 1 week and 1 month
- Analyst view neutral: no ratings or price targets for holdings
- Fund basics: 3.4% yield, 11.8% annual return, expense ratio 0.85%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 26.71 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 26.34 (+1.4%), 50d 27.39 (-2.5%), 200d 27.43 (-2.6%); 50d below 200d
Momentum: RSI(14) 49.9 | MACD -0.233 vs signal -0.351 (histogram 0.118)
Returns: 1d +0.9% | 5d +1.8% | 1m -0.7% | 3m -9.4%
52-week range: 25.44 - 29.49 (now 31.4% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 12.2%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 27.60M | fund size: 737.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technicals show slight bearish momentum (price below short‑term SMAs, RSI low), while fundamentals are bearish due to EIA price forecasts and a modest crude inventory build; however recent strong fund inflows (+15% month‑over‑month) and neutral news suggest no clear macro catalyst, leading to a neutral stance.

**Main reasons it gave:**
- Crude oil inventories up 1.1M barrels (weekly build) – bearish for oil
- EIA forecasts WTI price down ~11% over six months
- Fund inflows +15% month‑over‑month (258M shares added) – bullish demand
- Price below 20‑day (30.31) and 50‑day (31.99) SMAs; RSI 39.5 – modest bearish momentum
- Strong dollar (104.41) and rising yields – generally unfavorable for commodities

<details><summary><b>News</b> — score +0.00</summary>

- [Moving Averages of the Ivy Portfolio and S&P 500: November 2026](https://www.advisorperspectives.com/dshort/updates/2026/11/30/moving-averages-of-the-ivy-portfolio-and-s-p-500-november-2026)  
  <sub>Advisor Perspectives, 11 hours ago</sub>  
  Valid until the market close on December 31, 2026 This article provides an update on the monthly moving averages we track for the S&P 500 and the Ivy...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 29.93 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 30.31 (-1.2%), 50d 31.99 (-6.4%), 200d 29.90 (+0.1%); 50d above 200d
Momentum: RSI(14) 39.5 | MACD -0.816 vs signal -0.825 (histogram 0.009)
Returns: 1d +1.9% | 5d +2.8% | 1m -10.9% | 3m -6.3%
52-week range: 22.36 - 34.10 (now 64.5% of the way up)
Volatility: ATR(14) 0.48 (1.6% of price) | annualised 20d 19.7%
Volume: 0.84x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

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

<details><summary><b>Does this company beat its own forecasts</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.20</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Crude oil: 418.9 million barrels, +1.1 on the week (a build), 29% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.20</summary>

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

<details><summary><b>Buying and selling by company insiders</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.50</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.9% (-17.44M) over 7d | 1 month: +15.1% (258.20M) over 33d
Shares outstanding: 65.70M | fund size: 1.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fund flows positive: +6.1% share count over 1 month
- Price below 20-day, 50-day, and 200-day SMAs indicating downtrend
- RSI 39.5 and MACD negative showing weak momentum
- US Treasury yields rose across the curve (10-year +0.08%) with no macro surprise

<details><summary><b>News</b> — score +0.00</summary>

- [iShares J.P. Morgan USD Emerging Markets Bond ETF declares monthly distribution of $0.4409](https://www.tradingview.com/news/seekingalpha:7f45accc3094b:0-ishares-j-p-morgan-usd-emerging-markets-bond-etf-declares-monthly-distribution-of-0-4409/)  
  <sub>TradingView, 3 hours ago</sub>  
  Content provided by Seeking Alpha is intended for information purposes only, and that Seeking Alpha does not offer any personalist investment advice and is...
- [Liquidity Mapping Around (EMB) Price Events](https://news.stocktradersdaily.com/news_release/20/Liquidity_Mapping_Around_EMB_Price_Events_113026065602_1796082962.html)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Price-action only: Ishares J.p. Morgan Usd Emerging Markets Bond Etf (EMB) movements set the tone for institutional models. Liquidity Mapping Around (EMB)...
- [SigFig Wealth Management, LLC 13F holdings Q2 2026](https://www.google.com/goto?url=CAESdwHEIkXXEsMg8fGjyJdrAEKQgLGM4Q23pKE8_3FXYAdf0TOg9vWYEWAbbbEBUIX4O4OMbx5LWOVWQYWoivC0KNwrUscAzUxGnsUiAaFMKRuX6ABmsh12j4eORtK209djzaFy3F8VBfO4JyDFHMQrsEqB_gmMNzff&gsessionid=mYe6IFouOaRUrYAL7DwSWjhqi21WltqP-r-Ok5z77z1jUHmBGvRTyw)  
  <sub>Quantisnow, 10 hours ago</sub>  
  SigFig Wealth Management, LLC reported $3.8B across 142 holdings in its 13F for Q2 2026. Top positions: iShares Core S&P Total U.s..
- [iShares EMB Sets $0.4409 Monthly Distribution for Dec. 4](https://www.google.com/goto?url=CAESaQHEIkXXhkFTO4eTt_77o4C7_8vWAURSqXx8dCDAODKuNhswNYitPfquekiB_ayaFzwqUVmvuh6UhwICV4pwXHl7dPxUYBm-il5Wuarh7XSEFJ9TvO_8DVHtKlhSHm1iVK0s7hrufVaVYg&gsessionid=mYe6IFouOaRUrYAL7DwSWjhqi21WltqP-r-Ok5z77z1jUHmBGvRTyw)  
  <sub>www.tokenpost.com, 3 hours ago</sub>  
  The iShares J.P. Morgan USD Emerging Markets Bond ETF (EMB) declared a monthly distribution of $0.4409 per share, with payment scheduled for Dec. 4.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 90.10 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 91.16 (-1.2%), 50d 91.35 (-1.4%), 200d 94.39 (-4.6%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -0.351 vs signal -0.312 (histogram -0.039)
Returns: 1d -0.8% | 5d -0.7% | 1m -2.1% | 3m -4.2%
52-week range: 89.92 - 97.74 (now 2.2% of the way up)
Volatility: ATR(14) 0.54 (0.6% of price) | annualised 20d 8.4%
Volume: 0.05x the 20-day average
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
Share count change: 1 week: -1.1% (-146.47M) over 7d | 1 month: +6.1% (773.12M) over 31d
Shares outstanding: 149.12M | fund size: 13.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: moderate bullish fund inflows are offset by bearish technicals and mixed fundamentals; no macro surprise or decisive technical break.

**Main reasons it gave:**
- Fund flows: +6.7% net inflow over the past month (1.11B) indicating moderate bullish demand
- Technical trend: price below 20‑day, 50‑day, and 200‑day SMAs; RSI 35.8; MACD slightly negative; volume 0.11× 20‑day average
- Fund fundamentals: 6.1% yield with credit quality mainly BB (59.6%) and B (32.1%); macro yields rising modestly
- Macro: Treasury yields up modestly across the curve; no policy surprise; VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [Options Whale Alert: $300K Bullish Short Put Opened on $HYG](https://www.moomoo.com/news/post/1006182135/options-whale-alert-300k-bullish-short-put-opened-on-hyg)  
  <sub>Moomoo, 14 hours ago</sub>  
  IsharesIboxx $ High Yield Corporate Bond Etf(HYG.US)$ closed up 0.01% at $76.62. A trader sold 10000 Apr 16, 2027 $70.00 puts to open a Short Put.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Fed Risks 2011-style error by hiking on backward-looking inflation data, Apollo says](https://www.google.com/goto?url=CAEStAEBxCJF18JJtnI2co7UuvHd7kFt7WVPeW4kPNzjnz8zvhZWzdunVlXDXyA_nvV9HdB13S3W5oBIfrUX6Ve7orbCD8HzPbj5EvwBKtJRS1l_u1tmg2s8yd2qiBryByDj4_TJhy4_pXkQMpl-KBJrX1DUbmTN7hV9zwh0hzE8OwcLSQYr1MgkYlig8-Iz0rokXZ5D_8Af8BHc1Y3GJIe1JdbYfOntvoc1CZgPEd9NqP8QOuYDEsk&gsessionid=Qw_biVx8wk9HjbPyqBbXPfAlgRXkel0zLUelIhmcDMpqA8Wa1862iQ)  
  <sub>Seeking Alpha, 28 minutes ago</sub>  
  Apollo Global Management chief economist Torsten Slok cautions that the Federal Reserve is at risk of repeating the European Central Bank's 2011 misstep.
- [Real-Time Stock News, SEC Filings & Alerts](https://www.google.com/goto?url=CAESXAHEIkXXZU7RsyKpE0JQlT3OYQkXoUXB4BIVg4drdjPSnzbxBIVkc4Ioe-pd5QRUeciGAGsI1WkX3MHY_ETqF8GbW56cNkk6RMx1EK1Y7WVu1LZ_Dg__04mdBP7h&gsessionid=Qw_biVx8wk9HjbPyqBbXPfAlgRXkel0zLUelIhmcDMpqA8Wa1862iQ)  
  <sub>Quantisnow, 14 hours ago</sub>  
  US-listed exchange-traded funds with tickers starting with H.
- [DHF Vs. DHY: DHF Remains The Better High-Yield Option](https://www.google.com/goto?url=CAESlwEBxCJF13SMxhJq_r-6VcT9u-dbJjNXMXlfJyYr3PondnFlCichyDRqBE6nMwyuuznBxBtLAccga3_uDRfATS-e7gM1pNnVjo_OcVkWftCBonLxFHBFcVs-19owS37Ov7A1arYKHej-bYrJNehTBOwDnlTebciXdlEsnYsVE9Wp_NENWwTJZWXBgWXOV_hq_EtYUGxHJ0K3&gsessionid=Qw_biVx8wk9HjbPyqBbXPfAlgRXkel0zLUelIhmcDMpqA8Wa1862iQ)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  BNY Mellon High Yield Strategies Fund remains my preferred high-yield CEF over DHY, supported by credit quality and distribution coverage.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 76.26 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 76.84 (-0.8%), 50d 77.11 (-1.1%), 200d 79.10 (-3.6%); 50d below 200d
Momentum: RSI(14) 35.8 | MACD -0.244 vs signal -0.224 (histogram -0.020)
Returns: 1d -0.5% | 5d -0.3% | 1m -1.5% | 3m -3.6%
52-week range: 76.26 - 81.18 (now 0.0% of the way up)
Volatility: ATR(14) 0.31 (0.4% of price) | annualised 20d 4.7%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.30</summary>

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
Share count change: 1 week: -0.4% (-71.81M) over 7d | 1 month: +6.7% (1.11B) over 33d
Shares outstanding: 231.39M | fund size: 17.65B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, technicals show price near low but no decisive break, positioning shows moderate net short, fund inflows modestly positive.

**Main reasons it gave:**
- 10‑year Treasury yield rose 8 bps this week to 5.00%
- Large speculators net short 38.9% of open interest, up 0.8% week‑over‑week
- IEF price at $90.98, near 52‑week low (88.92) and below 200‑day SMA (93.36)
- Fund inflows +4.1% over past month (1.71B) indicating demand

<details><summary><b>News</b> — score +0.00</summary>

- [Moving Averages of the Ivy Portfolio and S&P 500: November 2026](https://www.advisorperspectives.com/dshort/updates/2026/11/30/moving-averages-of-the-ivy-portfolio-and-s-p-500-november-2026?topic=real-estate)  
  <sub>Advisor Perspectives, 17 hours ago</sub>  
  Valid until the market close on December 31, 2026 This article provides an update on the monthly moving averages we track for the S&P 500 and the Ivy...
- [Fed Risks 2011-style error by hiking on backward-looking inflation data, Apollo says](https://seekingalpha.com/news/4677939-fed-risks-2011-style-error-by-hiking-on-backward-looking-inflation-data-apollo-says)  
  <sub>Seeking Alpha, 27 minutes ago</sub>  
  Apollo Global Management chief economist Torsten Slok cautions that the Federal Reserve is at risk of repeating the European Central Bank's 2011 misstep.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 90.98 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 91.20 (-0.2%), 50d 90.55 (+0.5%), 200d 93.36 (-2.5%); 50d below 200d
Momentum: RSI(14) 48.3 | MACD 0.186 vs signal 0.161 (histogram 0.025)
Returns: 1d -0.7% | 5d -0.7% | 1m -0.9% | 3m -1.2%
52-week range: 88.92 - 97.99 (now 22.7% of the way up)
Volatility: ATR(14) 0.50 (0.6% of price) | annualised 20d 7.2%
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
Direction: money coming in (1 month)
Share count change: 1 week: -0.0% (-18.43M) over 7d | 1 month: +4.1% (1.71B) over 33d
Shares outstanding: 475.08M | fund size: 43.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, technicals show no decisive break, positioning only a slight bearish tilt, analyst view thin and modestly bullish, fundamentals unchanged.

**Main reasons it gave:**
- Macro: yields rose modestly, VIX fell, no surprise data releases
- Technical: price below 50‑day and 200‑day SMA, low volume, no decisive break
- Positioning: net short 1.8% of open interest, weekly increase of 7.4% OI indicating slight bearish tilt
- Analyst view: thin coverage (1.9% weight) but all buy with +10.5% price target, limited impact

<details><summary><b>News</b> — score +0.00</summary>

- [iShares Russell 2000 ETF (IWM) Stock Price | Quotes & News](https://www.moomoo.com/stock/IWM-US?chain_id=Name1K9-3FXPhg.1lgrhtg&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A107%2C%22f%22%3A%22www.moomoo.com%2Fetfs%2FTECS-US%22%7D)  
  <sub>Moomoo, 19 hours ago</sub>  
  Track the latest iShares Russell 2000 ETF (IWM) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Bought a Fund at 65 Without Realizing It Was Leveraged? These 3 ETFs Give You the Same Market Without the Daily Reset](https://247wallst.com/investing/etf/2026/11/30/bought-a-fund-at-65-without-realizing-it-was-leveraged-these-3-etfs-give-you-the-same-market-without-the-daily-reset/)  
  <sub>24/7 Wall St., 16 hours ago</sub>  
  That familiar index name on your fund may be hiding a daily reset that quietly drains returns, even when the market ends up flat.
- [Three ETFs offer index exposure without leveraged daily resets, avoiding volatility decay for long-term investors.](https://www.google.com/goto?url=CAESggEBxCJF13WhjofPC6iKArNSc6jODRt3_1krmrnNcWzKnYANLf-I6DGlHaPZ2WUu8gVOq19sW1pYXYH3ZUlqy9yXWZbhG3dZSZwLmGWLeh85pAHQuxotS_Daz92qnNFjxxHlK1CCe-vAGuNpNrpt0HVg5y_uC88hIGUNY8GeOdfHW8FV&gsessionid=d8O-Zfy3-dQ6qRMnAlNSdIpoJ1maQosACXpulKf1zWKbBIn4vj3lOw)  
  <sub>Pluang, 16 hours ago</sub>  
  Many investors mistakenly buy leveraged ETFs that reset daily, causing returns to diverge from the index over time due to volatility decay. Three ETFs—State...
- [Growth Leads Sectors In Monday Trading As Defensives Trail](https://www.google.com/goto?url=CAESrwEBxCJF10m1i2flBLrGIvibZYTJgogrmM_PJiVMumnmUIIUhZspYObbeb6fpIJDyEOY5NjElRJua6p_2A7zk_VOpQkGi72kAhMXpcjt8VLeN7B29VPQbzDfi-iSgDpE0cQ9abBPycPSCTv-rCP7H2MSxveAbq8BR7Ej9_XBNHW-rpgbgHz5Xg-jbJV1jURqtevhC2cGijpZgW_0_soU4iBgiuXtQ8wD4RQeA0ba9BsS&gsessionid=d8O-Zfy3-dQ6qRMnAlNSdIpoJ1maQosACXpulKf1zWKbBIn4vj3lOw)  
  <sub>Benzinga, 23 hours ago</sub>  
  Four sectors are higher and seven are lower in Monday's regular session, with growth sectors holding two of the top three positions.
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXRLHNSZA3QvbmVaWYNH6FMGBkTpuZL3_bO3WsNk1rEAAW4K21ZW_8McsYyHOcNyB6bpq-g8hC96vsSGBPTM-2747rN--7HIV_ul9VewHzVJSv3TuAc_NWWg&gsessionid=d8O-Zfy3-dQ6qRMnAlNSdIpoJ1maQosACXpulKf1zWKbBIn4vj3lOw)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [The Russell 2000 Is Splitting in Two, and Wall Street’s Top Strategists Are Picking Sides](https://www.google.com/goto?url=CAESwAEBxCJF17r13W7mmEVnBxMkvnHZ0_Kqe1nma-Jt4oniuE0Me4nHGwZprTXSpNTDRCpA19mmlyNIu8I73IdFzYihbY4Q1RUJnjF-ieM5M_2l1ZvnJdRBW-t6xfupugkKUEepFW01a-2-dAVOVtW-Mh2yi5UX4GQNNg8J3zbKbmXZIAtqWnQZc9rUB-ll1vt3OMO--XiodL1QMgOpanWTW1H2M-Gjz-0M87qSTk0KzK3GQ3-hWPMtpQ76X6VPO4tcBA4&gsessionid=d8O-Zfy3-dQ6qRMnAlNSdIpoJ1maQosACXpulKf1zWKbBIn4vj3lOw)  
  <sub>24/7 Wall St., 19 hours ago</sub>  
  Profitable small caps are pulling away: Cavco Industries (CVCO) grew revenue 18% last quarter and its shares are up about 20% this year.
- [iShares Russell 2000 ETF (IWM) Price Prediction: Small-cap ETF holds above key averages, but sellers still lean on rallies](https://www.google.com/goto?url=CAESlAEBxCJF1-dndspHpz_dKH-U0jt7ehkZnF5BO8Cjx5REIJh6E6sqpXH7jvajAUborbrQtKbyP2mqkCfKCUA4AoUuZZ09Xioq52UOJzgzBFFjexgnkzoYVTkWiwj-F-uoSgP7QsfxMJG3ahhG4CRUD5TgrCYkTQsOow_w2xoRgNn157T99RpHV_naOQiRJFTt7hCb4Ks1&gsessionid=d8O-Zfy3-dQ6qRMnAlNSdIpoJ1maQosACXpulKf1zWKbBIn4vj3lOw)  
  <sub>Blockchain News, 6 hours ago</sub>  
  iShares Russell 2000 ETF (IWM) is trading at $275.24, just below the session high and slightly above its 7-, 20- and 50-day moving average cluster.
- [SanDisk (SNDK) Stock Price Prediction: Oversold bounce attempt meets heavy resistance after sharp pullback](https://www.google.com/goto?url=CAESpgEBxCJF13bRkXC9L3KUMIg8X4NayhRrQjY1I6a5h3kKxIFXSrVz1pIuQjSuffOOmlljDrfiMFZ-k9oWMO8oQjWjJrMovHmgFVonMEJSmsVjsr-Y2a-gRoBDHaCyxJtEq857u8NJx58bMhtPkwDoXu35u4t1Oc1HL9qWjBqG6WEpuIFhgM3cgKiINFUr6L7_3oivQKBYqJq4nzf6HodYPxoSW0A5jrwa&gsessionid=d8O-Zfy3-dQ6qRMnAlNSdIpoJ1maQosACXpulKf1zWKbBIn4vj3lOw)  
  <sub>Blockchain News, 6 hours ago</sub>  
  SanDisk (SNDK) is trading at $89.18 after a 2.92% daily decline, with the tape showing an oversold technical setup but still capped by nearby resistance at.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 274.45 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 273.36 (+0.4%), 50d 276.49 (-0.7%), 200d 279.76 (-1.9%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -2.138 vs signal -2.680 (histogram 0.541)
Returns: 1d +0.3% | 5d +3.3% | 1m -1.7% | 3m -5.5%
52-week range: 239.61 - 305.09 (now 53.2% of the way up)
Volatility: ATR(14) 5.31 (1.9% of price) | annualised 20d 31.2%
Volume: 0.06x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 1.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 281.05M | fund size: 77.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals weak but not decisive, modest fund inflows, fundamentals stable.

**Main reasons it gave:**
- Fed target unchanged at 4.00% with market pricing ~3 quarter-point hikes, no surprise
- LQD price below 20‑day, 50‑day, and 200‑day SMAs, indicating weak technicals
- Monthly fund inflows +13.6% but weekly outflow -0.2%, modest demand not decisive
- Fund fundamentals stable: 4.8% yield, credit quality A/B, low expense ratio 0.14%

<details><summary><b>News</b> — score +0.00</summary>

- [How Does the iShares Flexible Income Active ETF (NYSE:BINC) Manage $17.30 Billion Across Global Bonds?](https://kalkine.com.au/news/mutual-funds-etfs/how-does-the-ishares-flexible-income-active-etf-nysebinc-manage-1730-billion-across-global-bonds)  
  <sub>Kalkine, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Fed Risks 2011-style error by hiking on backward-looking inflation data, Apollo says](https://seekingalpha.com/news/4677939-fed-risks-2011-style-error-by-hiking-on-backward-looking-inflation-data-apollo-says)  
  <sub>Seeking Alpha, 28 minutes ago</sub>  
  Apollo Global Management chief economist Torsten Slok cautions that the Federal Reserve is at risk of repeating the European Central Bank's 2011 misstep.
- [Saba Capital Management, L.P. Adds to Mexico Fund Inc (MXF) Stake -- Shares Trade 34% Below GF Value](https://www.google.com/goto?url=CAESvgEBxCJF15LTnopy3DVlxdsvHWAkpuOXl6rlpPHW_zvqKgYNHphf9i_pG_ptBarBNNf8cXnlui3snBPYf2wyHO85g5wdB7QUWnQSRkrREQCQ_CBvCanHsOLZzpq5EmTXi9NhVAplSxtwuu8fqs8K4kFbTzJYAQTmAJjf-iu7RzXLOE-mpxKU-p_3kwvZyq4GMGVRZEXQxLCsoBrmYtJbkF-oIf6ZrYkG6ZQi-xWY9V4jYt8Eqmkf5ny6T08BjsMF&gsessionid=JQn8_4B6yjEIm21apVXx2rwWH5iKVnQ7CymVOdXJLniIw8EuGjmMuA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small Add to an Already Substantial Position Saba Capital Management, L.P. (Trades, Portfolio) reported an incremental purchase of shares in The Mexico…
- [Saba Capital Management, L.P. Adds to NEW GERMANY FUND INC (GF) Position](https://www.google.com/goto?url=CAESpQEBxCJF16QRiSQcE9aZ0i-QEvantFgaCex7Qf1lGyXJBurUypWrIJs3If5CuHBnISy8lRx-RWAOaSXtvG_0nx3KTIJl7oRxM2WOoEeSmE21VtrKomvTUkYAGuCCkkM-kw2KeMOYo2kG8P-U1DmWI701AMjXGMHjBPSZ-JOghrAwdsmSEke9AKeoVHdVZ5vE9VOTMrfiRZTLkV9DKJDNFgoi8Alsyi4&gsessionid=JQn8_4B6yjEIm21apVXx2rwWH5iKVnQ7CymVOdXJLniIw8EuGjmMuA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small Incremental Purchase in a Closed-End Fund Saba Capital Management, L.P. (Trades, Portfolio) executed an add transaction in NEW GERMANY FUND INC…
- [Saba Capital Management, L.P. Trims PIMCO Dynamic Income Strategy Fund (PDX) Stake -- Shares Look 368% Overvalued on GF Value](https://www.google.com/goto?url=CAES1wEBxCJF12cCVxM09bs7vh5JcJNh6qLt8APUBoqNSDZCEySEA50uIB2a4ssk3NS7rJWhqMfZAV1Pcnn5HFwSt95ZbuSdLRwprkqyUFzsq_6tj_4Ctwz0pyOXCTBETJ9sVi-LjtVh30R-nyPGocj7f1vyBoRzEknuAop88mzkHarZRep7BOaqhzz_bXTuxzKDXtHLIuwCZ_Tj4mnaqMilAYCvmsZN8Iuoha_IscW7I13YdpLwxgJ_UBamWowAUuglcCmJ_Te5nPLPomwH-FvywTuqd0Ujx8PQ-A&gsessionid=JQn8_4B6yjEIm21apVXx2rwWH5iKVnQ7CymVOdXJLniIw8EuGjmMuA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  A Small Trim in a Large Position Saba Capital Management, L.P. (Trades, Portfolio) reported a modest reduction in its stake in PIMCO Dynamic Income…
- [Saba Capital Management, L.P. Adds 700 Shares of Destiny Tech100 Inc (DXYZ) to Existing Stake](https://www.google.com/goto?url=CAESugEBxCJF1xBVFD2w_mAdlZc1wH7ebQ3mDbFXO-5JRQgLKUYEULBgxUpyzCgZYZ7HdXkPj13fjvcfiyKr_k_ufBIETOeA-NtG0ztUWzATyJ2sHWr-TUXJ4mZMci8xnXVrgDA0UVYnxzyYiCB9QWbZSsLPhkiXy-5ORGYQg72K99N_s4bhjMLE47umQ8aIvg6nBkORft-mF2x8SDDDZVTpVM67s74h8v2wD8aNUtDCzsFTdXo0mANNt0HOfV0&gsessionid=JQn8_4B6yjEIm21apVXx2rwWH5iKVnQ7CymVOdXJLniIw8EuGjmMuA)  
  <sub>GuruFocus, 12 hours ago</sub>  
  Saba Capital Management, L.P. (Trades, Portfolio) has disclosed a modest incremental purchase of Destiny Tech100 Inc (DXYZ) shares, according to a…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 103.18 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 103.72 (-0.5%), 50d 103.37 (-0.2%), 200d 106.96 (-3.5%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD 0.002 vs signal -0.011 (histogram 0.014)
Returns: 1d -0.8% | 5d -0.7% | 1m -1.0% | 3m -1.9%
52-week range: 101.83 - 111.72 (now 13.7% of the way up)
Volatility: ATR(14) 0.54 (0.5% of price) | annualised 20d 6.8%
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
Three-year record: +4.1% a year | beta to the market 1.32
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
Share count change: 1 week: -0.2% (-59.72M) over 7d | 1 month: +13.6% (3.80B) over 33d
Shares outstanding: 308.12M | fund size: 31.79B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise; technicals modestly bullish but no decisive break; positioning shows net short bias; recent fund outflow; analyst coverage thin with slight buy bias.

**Main reasons it gave:**
- Inflation 3.7% and unemployment 4.1% in line with expectations
- Price above 20‑day (+0.5%), 50‑day (+1.6%) and 200‑day (+4.2%) SMAs
- CFTC large speculators net short 10.7% of open interest, up 0.5% week‑over‑week
- Fund share count down 5% in the last week (‑5.0% / ‑5.26B)
- Analyst coverage thin (1.4% of fund weight) with 38% buy, 62% hold

<details><summary><b>News</b> — score +0.00</summary>

- [Should Invesco S&P 500 Equal Weight ETF (RSP) Be on Your Investing Radar?](https://finance.yahoo.com/markets/stocks/articles/invesco-p-500-equal-weight-102004576.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Style Box ETF report for RSP.
- [If the Stock Market Crashes, This Is the Very First Investing Move I'm Making Without Hesitation](https://www.theglobeandmail.com/investing/markets/stocks/AVGO-Q/pressreleases/9058384/if-the-stock-market-crashes-this-is-the-very-first-investing-move-i-m-making-without-hesitation/)  
  <sub>The Globe and Mail, 24 hours ago</sub>  
  Detailed price information for Broadcom Ltd (AVGO-Q) from The Globe and Mail including charting and trades.
- [Invesco S&P 500 Equal Weight ETF offers less te...](https://www.google.com/goto?url=CAESmwEBxCJF15rMKTPbXSPdcBxEaXry1gCcdyPEWNaRMOFpScrHId9sVnjDTngPed1uVAL9GZAhmH-y4GJxV64s6Doyc0IUgmt7n4I6Bsu-4B8tcFZFgGx1PhgUsa5RmC7Y6vUqSspKAWAdOf_ei7Ppe0cr6c7_u8CRKiQeC_kOE4a6CTqr6sQDB-0s2f55Uj1mGDKbp9PiHeVGGb-esw&gsessionid=H286JcfqoRD5Mc9tCvVyuCUbjK85UohYx2GWbzIV6MqjTzDPhFLIQA)  
  <sub>Pluang, 24 hours ago</sub>  
  The Invesco S&P 500 Equal Weight ETF (RSP) distributes investment evenly across S&P 500 companies, reducing exposure to large tech stocks compared to the...
- [MAPS Trading Systems Joins the Iress UK Retail Service Provider Network](https://www.google.com/goto?url=CAESqwEBxCJF196piGveHDW4zDJX8vpQihzu8B7z8hoouy6FfA1WlACFrQW12hBzUISKiktShW4Cy3PT8iY09wvghtsd5F-nvUgiTpclKDLZt_NmdWHcl9mNMfSJmpWQ8hNqHIKmElAU3EXo3Ft05IJVdVZxTY9MuNH8DdRcNyyOQJ0RTn2LeT7aA-Lz97f5g1eXP1RsGOQIqSyY8IdbXilAxa2fl6TNzl8autifNIU&gsessionid=H286JcfqoRD5Mc9tCvVyuCUbjK85UohYx2GWbzIV6MqjTzDPhFLIQA)  
  <sub>Financial IT, 23 hours ago</sub>  
  Iress has today announced that MAPS Trading Systems (UK) LLP (“MAPS”), a specialist exchange-traded product (ETP) and exchange-traded fund (ETF) market...
- [MAPS Joins Iress UK RSP Network That Moved £30bn in March](https://www.google.com/goto?url=CAESoAEBxCJF1wIAmZUObRe9aOX0ZEdX7Zds88u7Eg9L_uSQR4QpE5PU_jIXYWq3sO_OgKEOUKuVKLPndtLGpfoYGqzkP503m1hQPbST9uInKIAJELZLSV-ERpq3TTAqqlYkX_0AcpuQVqtkfx-ds_eMOfW1MlMPS-3G2ZRveytwMJUGBpqUwUOIloTw3Q45odXMtcwTd6oFn87z6MjOlB5q_7XP&gsessionid=H286JcfqoRD5Mc9tCvVyuCUbjK85UohYx2GWbzIV6MqjTzDPhFLIQA)  
  <sub>FinanceFeeds, 22 hours ago</sub>  
  UK retail brokers on Iress can now request ETF and ETP quotes from MAPS Trading Systems. Iress says it handles 80%+ of UK RSP flow: 2.8M trades in March.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.10</summary>

```text
Last close 218.51 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 217.41 (+0.5%), 50d 215.15 (+1.6%), 200d 209.64 (+4.2%); 50d above 200d
Momentum: RSI(14) 53.8 | MACD -0.078 vs signal -0.135 (histogram 0.057)
Returns: 1d +0.4% | 5d +2.7% | 1m +0.1% | 3m +0.4%
52-week range: 188.07 - 223.33 (now 86.3% of the way up)
Volatility: ATR(14) 3.22 (1.5% of price) | annualised 20d 22.5%
Volume: 0.08x the 20-day average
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
Three-year record: +16.1% a year | beta to the market 0.80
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
Weighted price target: -1.7% above the current prices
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
Share count change: 1 week: -5.0% (-5.26B) over 7d | 1 month: +4.4% (4.26B) over 33d
Shares outstanding: 461.26M | fund size: 100.79B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No clear macro catalyst, technicals weak, modest bearish positioning, but positive fund flows keep outlook neutral.

**Main reasons it gave:**
- Positioning: large speculators net short 27.4% of open interest, up 1.5% week‑over‑week
- Technicals: price below 20‑day, 50‑day, and 200‑day SMAs; RSI 41.5; negative returns 1‑day to 3‑month
- Macro: Treasury yields rose modestly (3‑month +6 bps, 10‑year +8 bps) and dollar index up 0.09
- Fund flows: net inflows of 4.3% over past month, flat week‑over‑week

<details><summary><b>News</b> — score +0.00</summary>

- [Fed Risks 2011-style error by hiking on backward-looking inflation data, Apollo says](https://seekingalpha.com/news/4677939-fed-risks-2011-style-error-by-hiking-on-backward-looking-inflation-data-apollo-says)  
  <sub>Seeking Alpha, 27 minutes ago</sub>  
  Apollo Global Management chief economist Torsten Slok cautions that the Federal Reserve is at risk of repeating the European Central Bank's 2011 misstep.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...
- [Taiwan Stocks Surge More Than 1,000 Points Intraday Before Pulling Back; Yuanta Taiwan Top 50 ETF Falls 0.2 Yuan Short of NT$100 Mark, Hon Hai Turns Negative](https://www.google.com/goto?url=CAESfwHEIkXXFyPzuGbvy4azhJHpoedZtjNNe3hiztaMrmgRFs8WGO2voP3WGtIOuFYbgGYHkiw6MieH061itw0f0FwZi67Y2ptdokIV-prS57xDnmKVZoGF6eF3tvAfYPAqVvLYxNOitRK16saf1glxu26DV252moqPZGVJF6PKzCo&gsessionid=Mk6zls0TXnmwV35-wKF5UxRqwPaUrczZOGSoeHeTYJEo1KaUPaw8JQ)  
  <sub>BigGo Finance, 8 hours ago</sub>  
  Taiwan's stock market extended its rebound on December 1, surging as much as 1171.65 points intraday to 42291.20 and reclaiming the 42000 level,…
- [The Weekly Spread: What Shaped US Treasury Yields And The Dollar This Week](https://www.google.com/goto?url=CAESyAEBxCJF11qJSN87sS2WuZxZXxVlzB-8y1F1W9pSGRDwednpcuz-o77MKDBm4wuf2zgZsTrtTfim-D68tYloeXyPtSELP7lzqfH4R_5cEA4Id-7MeAjs0Up_zOmPOlAg7j1leLPJnstI_mCFwaxp1ZxyvoGByVuUlzqDw7YxvSs5fqwo8fR0ASQm7ZuRXpjIKzy90t96FrWTdeXHuGzBIvh8wUW-8uaMNDfUxQk8qOQEz7c27XPzmNN28mLOZHqrtTtWTzvDRPO0sQ&gsessionid=Mk6zls0TXnmwV35-wKF5UxRqwPaUrczZOGSoeHeTYJEo1KaUPaw8JQ)  
  <sub>Stocktwits, 14 hours ago</sub>  
  U.S. Treasury prices slipped as trading resumed following the Thanksgiving holiday during the week ending November 27, 2026, as a recovery in equities...
- [Dollar Nears 20-Month High as Euro Drops Below $1.09 and Yen Holds Shy of 160](https://www.google.com/goto?url=CAESpgEBxCJF11TP63FhkA5e6pUZ5bD0ARHXaKAT36LWu2CzJHQI_hVPWwerw3yQ5sqZfUFNez073j5N9eYr0bq8eD-aB-qF76_dVjRz929O3kjudk-77rDEX9G-DSCLUw5UNBwZ-uh0IBbYwn1Uu3PH0YW0i18Rxu05n59u65Bgazgn24x-2QekhllWzrnsfhZYjzAXd20EzN3GNNPeMdXc6gbCP8eO34ya&gsessionid=Mk6zls0TXnmwV35-wKF5UxRqwPaUrczZOGSoeHeTYJEo1KaUPaw8JQ)  
  <sub>TipRanks, 22 hours ago</sub>  
  Currency traders bid up the U.S. dollar on Monday morning ahead of Friday's U.S. jobs report and next week's Federal Reserve meeting. The U.S. Dollar Index...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 81.24 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 81.44 (-0.3%), 50d 81.34 (-0.1%), 200d 81.96 (-0.9%); 50d below 200d
Momentum: RSI(14) 41.5 | MACD 0.023 vs signal 0.025 (histogram -0.002)
Returns: 1d -0.4% | 5d -0.4% | 1m -0.6% | 3m -0.4%
52-week range: 81.05 - 83.18 (now 8.7% of the way up)
Volatility: ATR(14) 0.14 (0.2% of price) | annualised 20d 2.5%
Volume: 0.15x the 20-day average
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 27.4% of open interest (4,184,219 contracts)
Change on the week: +1.5% of open interest
Crowding: 97% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.30</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.0% (11.92M) over 7d | 1 month: +4.3% (1.12B) over 33d
Shares outstanding: 336.47M | fund size: 27.33B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, moderate net short position, yields rising modestly, technicals show no decisive break, fund fundamentals stable.

**Main reasons it gave:**
- Large speculators net short 38.9% of open interest, up 0.8% week over week
- US Treasury yields rose modestly (10-year +0.08% week) indicating higher rates
- TIP price below 20d, 50d, 200d SMAs, RSI 39, no decisive technical break
- Fund basics: AA-rated TIPS, 4.4% yield, high credit quality, stable expense ratio
- BlackRock notes yields high enough to limit downside, implying limited further bond price declines

<details><summary><b>News</b> — score +0.00</summary>

- [BlackRock’s 2027 Outlook: U.S. Treasury yields are now high enough to “adequately compensate for risk,” limiting further downside potential; short-to-medium-term bonds offer more attractive value.](https://news.futunn.com/en/post/1006117285/blackrock-s-2027-outlook-us-treasury-yields-are-now-high)  
  <sub>富途牛牛, 1 hour ago</sub>  
  The Zhitong Finance APP learned that Blackrock, the world's largest asset management firm, stated that U.S. Treasury yields have currently risen to...
- [Real-Time Stock News, SEC Filings & Alerts](https://www.quantisnow.com/etfs/t)  
  <sub>Quantisnow, 9 hours ago</sub>  
  US-listed exchange-traded funds with tickers starting with T.
- [What to Invest In for Retirement – Low-Cost Index Funds First, Extras Kept Small](https://www.google.com/goto?url=CAESfQHEIkXXydzL_d9CFl50OP6RZBYJENxxglSjYeA1yjeFjCxKAqpti9AFMtlRDQMqs0mXtMA11jZQoirq5YRkE-k9__enV5PTsipi8wzrfMKKHjG6ttK1U3Z-r_PELs4smc2eV-O0mfcLCeX9E7pfTdOwxzeVfA3U4VETIVE-&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>Money Crashers, 20 hours ago</sub>  
  Put nearly all your retirement money in low-cost stock & bond index funds or one target-date fund, and keep extras small. Learn which account suits each.
- [Taishin's 009837 Targets Japan's Robotics Supply Chain; Subscription Opens Dec. 14 at NT$10 per Unit](https://www.google.com/goto?url=CAESfwHEIkXXyxWdle8D076MowgeG3UAq32j6f2jVBrMBaQF--DaziDNkW2lXZct6C1hweI1778HuMDoWg6SxDWrNutYQjbVwMpVycVS9pL7r2hueXynUDYFZ9XVj9bwv-Tqx5w1JR9_aKa4cy-ZBLnjakfQRjsgrMjgHLlauPO3aEk&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>BigGo Finance, 19 hours ago</sub>  
  Taishin Securities Investment Trust has launched the Taishin Japan AI Robotics ETF (009837), Taiwan's first ETF to focus 100% on Japan and the only…
- [Teaminvest to acquire Intelligent Investor](https://www.google.com/goto?url=CAESnQEBxCJF11tjWdjf7RkTsffUJpHIACoqNp2r2LGmNxYHj-5J4hley1gxMhKKZuwMll56ncEwewVcxQZjWor1GcJtv_IXFwY2Ld1rsmrE4Mg4H7KWpx-kNJjm88Ii03iym4NmF_rsyEsvW6j1Yz09nzlKxeykHHC2S04WQh6kDTT9xu_AJpGY9-rWQUTwY-IiSGhnSBFHsy86pUfXxZ0k&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>Money Management, 20 hours ago</sub>  
  Teaminvest Group is set to acquire Intelligent Investor for $13.5 million, adding four ETFs and a research platform with over 270000 users to its business.
- [ETFs or funds: Are advisers asking the wrong question?](https://www.google.com/goto?url=CAESkgEBxCJF16qfqFbrIOhU_ezN_z2_sGMceD0XwM8EIIx6rRzZQMD_ukm2KSWjiL5mLpAYQajCgWrhB-F-T_Yy8wCBc_o5JIOre7aiFuRoJSOxKv5r2-VpAH6x4rqtvko2OftCfXZyxf-y1HRslmgHgIbHOWC193koR52YnnPHIxs_C2RAyo9SRgTLG8xntOdpEWZEkQ&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>Professional Adviser, 24 hours ago</sub>  
  Choosing between ETFs, index funds and active funds is really two decisions, not one. Separate them and the role for ETFs becomes much clearer, says Raymond...
- [ISX30 ETF Market-Making Transactions Disclosed by İş Yatırım](https://www.google.com/goto?url=CAESrAEBxCJF10W2Fg2KzQY-T7-0RBilwK8iOJLM5HaaDsqqJ96jFQzcKwvTFRkPAZB-aHXLvooZu3FgW0grmTfVfDR81l5BVWxwcKZAOT79bw7BFtqkLzTigapF5Ooz7JihvpOFhMup18vD0R3WVLeUc9UE9Wmno99Q_AHb_hLw-4o9Oy4fmmVNDcJDjDPGwNU79tBEfx6hLAwTPkY7-sxOzvXDgrRrCq4PddakKXsF&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>TipRanks, 5 hours ago</sub>  
  Is Yatirim Menkul Degerler AS ( ($TR:ISMEN) ) has shared an update. İş Yatırım Menkul Değerler A.Ş. is the market maker for the ISX30 exchange-traded fund...
- [Solana ETF Hit by $5.7 Million Outflow as SOL Slides Further](https://www.google.com/goto?url=CAESpgEBxCJF1-mxzsozohcRGaKp4oqmYMQLicX3qWzOBPgZG92JvrIwRF8iDIXoxPdiNT_PAr-tXEdwAcfaGSE67VQVU_2u2EZgI0v8wSD5G6KsMiPd5RpXTNR-c62hXBTgUcW7fFALFun3_AjGc9E2w1MgFythvv_1EXP51IyAYvpnvqBxGzkZWpKxMn5Sb_2bucl465EIwqoTNY4udRvPBjBGzzGKCX3j&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>TipRanks, 5 hours ago</sub>  
  Solana ETF saw $5.71 million flow out of SOLZ on November 25, 2026, reducing investor exposure by 8.45% of its $67.58 million in assets under management.
- [XRP’s Leveraged ETF Feels the Chill as Investors Pull $756,000](https://www.google.com/goto?url=CAESpgEBxCJF10otLT9XnCTYbmNcsqR7JWJXRC-ymwwCYUKf_GfNnQbRvzY7Tl6EO9b5rBn03DmVyVn-bI9xT1Ht5e9r_4ONVzQDQ-Z75fOa1gOBrDxIDtATjK_TCjAC1buW51Hrj9dVKifzrRJ1FwYliqM-doiuNLxa9q72wFIm8se6rj0lFGfZ4PtRMmq3g2J7Q0YejWBbLKUpfV2yFLjFk8NMdDmIESXM&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>TipRanks, 5 hours ago</sub>  
  Teucrium 2x Long Daily XRP ETF recorded a $755664 outflow on November 27, 2026, sending 1.09% of its assets out of the fund. The ETF, XXRP, ended the period...
- [Solana ETF Draws $8.4 Million as Token’s Three-Month Slide Deepens](https://www.google.com/goto?url=CAESqwEBxCJF18eD1FCFPJ2IKBTjTJxOzHxzyWElgwKBn9gkG8r50ysU4NyHSAARQm2lIxSUyILeksQ7vQGVZ62joXHxLT-dfePPL47AqdLGpcnFiP6xTrGAfUBLm3VxRA6hNNnChG5P4lRl5T-dhZBuPg7-UxfbfWPCkzdGrHoXTTV3hp9LSTDBTR6sIr6XzQSBgHzFkNFPn0C28-9aio2k5tPWujND4trLm_vnRVw&gsessionid=7sWA22TqkBfzMKXjWW2HoTdZ6GYaBTH9IKb5PDzyifv71jyPGuR96g)  
  <sub>TipRanks, 5 hours ago</sub>  
  The 2x Solana ETF (SOLT) attracted an $8.43 million inflow on November 27, 2026, lifting its assets under management to $96.33 million.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 104.66 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 105.43 (-0.7%), 50d 105.23 (-0.5%), 200d 108.34 (-3.4%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -0.073 vs signal -0.059 (histogram -0.013)
Returns: 1d -1.0% | 5d -0.9% | 1m -1.9% | 3m -2.0%
52-week range: 103.98 - 111.88 (now 8.6% of the way up)
Volatility: ATR(14) 0.42 (0.4% of price) | annualised 20d 5.6%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.10</summary>

```text
Fund type: Inflation-Protected Bond
Yield: 4.4%
Credit quality: AA 100.0% | US government debt 99.8%
Three-year record: +3.7% a year | beta to the market 0.73
Cost and size: expense ratio 0.18% | net assets 14.65B
What it is made of: Bonds 99.8%, Cash 0.2%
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

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.15</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.15</summary>

```text
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 38.9% of open interest (6,595,402 contracts)
Change on the week: +0.8% of open interest
Crowding: 45% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.15</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.1% (9.05M) over 7d | 1 month: +3.6% (510.72M) over 33d
Shares outstanding: 138.83M | fund size: 14.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, technicals lack decisive break, and positioning shows modest bearish bias but not enough for a directional call.

**Main reasons it gave:**
- 10-year Treasury yield rose 8 bps this week, indicating higher rates and pressure on bond prices
- CFTC data shows large speculators net short 33.3% of open interest, with short positions increasing 2.3% week over week
- TLT price is below its 20‑day SMA and the 50‑day SMA is below the 200‑day SMA, indicating a downtrend
- No policy surprise or macro data outlier this week; Fed target unchanged at 4.00% and inflation at 3.7% in line with expectations

<details><summary><b>News</b> — score +0.00</summary>

- [Fed Risks 2011-style error by hiking on backward-looking inflation data, Apollo says](https://seekingalpha.com/news/4677939-fed-risks-2011-style-error-by-hiking-on-backward-looking-inflation-data-apollo-says)  
  <sub>Seeking Alpha, 27 minutes ago</sub>  
  Apollo Global Management chief economist Torsten Slok cautions that the Federal Reserve is at risk of repeating the European Central Bank's 2011 misstep.
- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [AI Bubble Burst And Tax-Loss Harvesting: Just Pay The Tax](https://www.google.com/goto?url=CAESnQEBxCJF1_ur1gcK2dhd7sCIM8ynRwONg4MLUF6yj_wrRXY4aOlHpPKiB-PhuSCaZvnP-wH6vjYkH1kLR4JGTe0VRcJGPHPn0yP3i9h3mm-QMCdLtPTwqTjUs9Up6-3XyxY5u7-OVNO1Veft7ul_gHW4ELc0kBp67mgbSO4botdhx-9jqKF1YKmiK8pURnLL_1ZJP1GFnZptLQjZ7Mn5&gsessionid=TqAv22V_lB0Y9aHR-0EdnuD4FmdPU9aKupG9O1T5FdmvhMg9Zjic9Q)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  The bear case on Nvidia: the AI bubble likely started bursting in 2026, so investors may be better off paying tax than risk gains evaporating.
- [New York Stocks Rebound as AI Fears Ease; Anthropic Jumps 16%, Bloom Energy 18%](https://www.google.com/goto?url=CAESfwHEIkXXtgrhVOP_1NdT1O0FiywhnccAQ6M8MmRkZQm-uEGDprG9FTc3j_5StFlFKcmObLYvHmcCHC_tkodEiGW72A7YVjGiOUsGZcyWR4uE58aBWe_RyWUe8YG0d6q2TRvTWwP5wPlkX_dHHV1_4TN3KsP2oWK0TTVV-MhYHRk&gsessionid=TqAv22V_lB0Y9aHR-0EdnuD4FmdPU9aKupG9O1T5FdmvhMg9Zjic9Q)  
  <sub>BigGo Finance, 16 hours ago</sub>  
  New York's three major indexes rose across the board as investor sentiment on AI-related stocks recovered. Anthropic surged 15.86% to reclaim the $100…
- [TMV: Incoming Data May Favour It, But It's Still Risky (NYSEARCA:TMV)](https://www.google.com/goto?url=CAESmAEBxCJF1zLdvgXASc5B0bB4FZNW9tkWFzpy_3pCuoOg82go-VyW4E9uET4lGc3cl-qtTQHJrRMFLVXLNVq62PqxgvL_ppGXoVL8v_v6z4qgHHvJmfZzUX23hjXNNcDUOzr0nEs-1_QbA5ht40i9xSQ8MeqqQj2jJPAfNlFiZ-cVToXJX7tmjgDeLqDojxtkDk8hagXIt5Am0w&gsessionid=TqAv22V_lB0Y9aHR-0EdnuD4FmdPU9aKupG9O1T5FdmvhMg9Zjic9Q)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  Direxion Daily 20+ Year Treasury Bear 3X ETF has long-yield drivers that are ambiguous, and leveraged exposure is highly sensitive to an already sensitive...
- [The Weekly Spread: What Shaped US Treasury Yields And The Dollar This Week](https://www.google.com/goto?url=CAESyAEBxCJF177rEhkGCFIOPw-4eBCwuKIvHDvbWMbDw-DRtQWpT_bqf_l5Z04K8y3B0WDcqYqhRizd2t0Bjez3yZ9NRlfgQwUbloMgLxya0IQZRGz99m-OxHh12q9Y5goI_fRj7zxERXfA9XCG8E0OAVkDZpo6hZVtRqI5tD_h8w7dVZdlSddIwcklXqU-dQGl79igcHvxInvqQGu9L8f4QvoOfL5-r7WP6WyS-L0jHDLobS3jZaVwVM_mnVZ6XXGqv9VrchYS2amjGg&gsessionid=TqAv22V_lB0Y9aHR-0EdnuD4FmdPU9aKupG9O1T5FdmvhMg9Zjic9Q)  
  <sub>Stocktwits, 14 hours ago</sub>  
  U.S. Treasury prices slipped as trading resumed following the Thanksgiving holiday during the week ending November 27, 2026, as a recovery in equities...
- [Dow, S&P 500, Nasdaq Futures Climb After November Rout, AI Stocks Face A Test As Huang Heads To Congress: BE, LULU, IBRX, RBRK Stocks In Focus](https://www.google.com/goto?url=CAESxwEBxCJF10SkrU143iysIiBxXeGcporgp0qiOqDft4_u1PtsqyYR1Lp5LGC3yZ6YTKGmxb-67UjuydlzMWNZewn4xeo_LOpUZD-rzj3a12Js0gWeBZvm9NQkxGeS-yApRHNk03Kp3cOWulS88MsarrNOyUWNTbabKes_FYdtMZrfPuOVwPh4yL0p2JanrC2ZA0RA9gq-agWaFnij8bCe5hmDVHoToUlsyOj59cp2HMRXwCg7aaMqXrveh2Rww8zdwg3S0ahpCGEu&gsessionid=TqAv22V_lB0Y9aHR-0EdnuD4FmdPU9aKupG9O1T5FdmvhMg9Zjic9Q)  
  <sub>Stocktwits, 11 hours ago</sub>  
  The Dow, S&P 500 and Nasdaq clocked negative returns in November as uncertainty around Nvidia's leadership and widespread volatility in tech names weighed...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 80.50 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 80.96 (-0.6%), 50d 80.10 (+0.5%), 200d 83.92 (-4.1%); 50d below 200d
Momentum: RSI(14) 47.3 | MACD 0.190 vs signal 0.175 (histogram 0.015)
Returns: 1d -1.2% | 5d -1.5% | 1m -1.6% | 3m -1.7%
52-week range: 77.11 - 90.82 (now 24.7% of the way up)
Volatility: ATR(14) 0.83 (1.0% of price) | annualised 20d 12.6%
Volume: 0.18x the 20-day average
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.45</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.45</summary>

```text
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-11-24, published the following Friday)
Large speculators: net short 33.3% of open interest (2,649,441 contracts)
Change on the week: +2.3% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.45</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 109.70M | fund size: 8.83B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise; technicals overbought but low volume; positioning shows slight net short increase; fundamentals unchanged

**Main reasons it gave:**
- US yields up modestly and dollar index up 0.09% week
- Price at 52‑week high, RSI 71 (overbought) with low volume
- CFTC: net short 1% of OI, short increased 1.2% week‑over‑week (small bearish bias)
- Fund basics unchanged: 3.2% yield, 5.4% annual return over 3 years, cash 100%

<details><summary><b>News</b> — score +0.00</summary>

- [Taiwan Leads a 5-Day Nation ETF Sweep as SPY Tests Its 200-Day and the Anti-AI Trade Takes Over](https://www.barchart.com/story/news/9062653/taiwan-leads-a-5-day-nation-etf-sweep-as-spy-tests-its-200-day-and-the-anti-ai-trade-takes-over)  
  <sub>Barchart.com, 19 hours ago</sub>  
  ETF Market Strategist & Derivatives Trader | CMT | Author, Physical Over Digital Alpha | Featured Author, Barchart | 500+ Institutional Subscribers.
- [If the AI Boom Turns to Bust, What Happens Next?](https://ca.investing.com/analysis/if-the-ai-boom-turns-to-bust-what-happens-next-200629616)  
  <sub>Investing.com Canada, 2 hours ago</sub>  
  Market Analysis by Charles-Henry Monchau covering: Gold Spot US Dollar, S&P 500, NVIDIA Corporation, Waste Management Inc. Read Charles-Henry Monchau's...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 29.84 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 29.44 (+1.4%), 50d 29.12 (+2.5%), 200d 28.18 (+5.9%); 50d above 200d
Momentum: RSI(14) 71.0 | MACD 0.216 vs signal 0.197 (histogram 0.020)
Returns: 1d +0.1% | 5d +0.2% | 1m +2.9% | 3m +5.8%
52-week range: 26.47 - 29.84 (now 100.0% of the way up)
Volatility: ATR(14) 0.12 (0.4% of price) | annualised 20d 5.8%
Volume: 0.21x the 20-day average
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
Share count change: 1 week: -0.3% (-1.47M) over 7d | 1 month: +9.1% (40.46M) over 31d
Shares outstanding: 16.20M | fund size: 483.55M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Technical trend below 20‑day, 50‑day, and 200‑day SMAs, indicating a downtrend
- Analyst coverage thin (12% of fund) with bullish rating but limited impact
- CFTC positioning net long only 2.2% and decreased by 2.2% week‑over‑week
- No macro surprise; yields up modestly, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [Estonia shuts land border with Russia over alleged sabotage](https://seekingalpha.com/news/4677682-estonia-shuts-land-border-with-russia)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Estonia shuts its land border crossings with Russia for at least six months, citing attacks on its defense sector that it blames on Moscow.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 85.69 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 87.00 (-1.5%), 50d 87.01 (-1.5%), 200d 87.80 (-2.4%); 50d below 200d
Momentum: RSI(14) 45.8 | MACD -0.721 vs signal -0.575 (histogram -0.146)
Returns: 1d +0.3% | 5d +1.3% | 1m -2.1% | 3m -5.5%
52-week range: 79.18 - 93.19 (now 46.5% of the way up)
Volatility: ATR(14) 1.18 (1.4% of price) | annualised 20d 24.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.25</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.25</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 12.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.8% | hold 16.2% | sell 0.0% (mean 2.08 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.6% above the current prices
Holdings read: ASML.AS, ROP.SW, SHEL.L, NOVN.SW, HSBA.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.20</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 2.2% of open interest (517,905 contracts)
Change on the week: -2.2% of open interest
Crowding: 80% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.20</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -3.8% (-1.48B) over 7d | 1 month: +1.2% (447.40M) over 33d
Shares outstanding: 432.45M | fund size: 37.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- No macro or news surprises this week
- Technicals: price above 20‑day SMA but below 50‑ and 200‑day SMAs, RSI neutral
- Analyst coverage thin (22.6% of fund) despite 100% buy rating and +54.9% price target
- Positioning shows small net short (1.6% OI) with slight reduction, crowding low

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 55.40 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 54.71 (+1.3%), 50d 57.08 (-2.9%), 200d 58.10 (-4.6%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -0.872 vs signal -1.098 (histogram 0.227)
Returns: 1d +0.7% | 5d +3.5% | 1m -0.2% | 3m -8.7%
52-week range: 50.62 - 61.44 (now 44.2% of the way up)
Volatility: ATR(14) 1.19 (2.1% of price) | annualised 20d 36.9%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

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
Rolled up from the 5 largest holdings, 22.6% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +54.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 1.42B | fund size: 78.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — BULLISH, confidence 0.40

**Result:** ACCEPTED · 74 shares · submitted buy 74 ARGT @ ~71.50, stop 66.91

**In the model's own words:**

> Analyst coverage of the fund’s largest holdings is overwhelmingly positive – all BUY ratings and a weighted price target ~62% above current levels – indicating strong upside. The ETF also shows modest technical strength, trading just above its 20‑day SMA and with a positive MACD histogram, while recent one‑month fund flows are net positive, suggesting demand. Macro data are unchanged and fundamentals are neutral, so the overall view is modestly bullish.

**Main reasons it gave:**
- Analyst consensus: 100% buy with mean rating 1.55 covering 51.1% of fund
- Weighted price target +62.3% above current levels
- Technical momentum: price above 20‑day SMA and MACD histogram positive
- 1‑month net inflow of shares (+1.0% / +$6 M) indicating demand

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 71.70 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 71.45 (+0.3%), 50d 80.49 (-10.9%), 200d 89.47 (-19.9%); 50d below 200d
Momentum: RSI(14) 44.0 | MACD -3.471 vs signal -4.154 (histogram 0.683)
Returns: 1d +0.9% | 5d +6.4% | 1m -9.4% | 3m -24.9%
52-week range: 64.56 - 102.94 (now 18.6% of the way up)
Volatility: ATR(14) 2.29 (3.2% of price) | annualised 20d 41.8%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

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
Rolled up from the 5 largest holdings, 51.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.55 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +62.3% above the current prices
Holdings read: MELI, YPF, VIST, GGAL, PAM
Recent rating changes among them:
  - MELI: 2026-11-11 UBS: main, Neutral -> Neutral
  - YPF: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - VIST: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - GGAL: 2026-10-13 UBS: main, Neutral -> Neutral
  - PAM: 2026-11-02 JP Morgan: main, Neutral -> Neutral
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -6.9% (-46.93M) over 7d | 1 month: +1.0% (6.06M) over 31d
Shares outstanding: 8.88M | fund size: 637.00M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals mixed, flat fund flows, strong analyst bullishness not enough to outweigh neutral macro and technicals.

**Main reasons it gave:**
- US Treasury yields rose modestly, no policy or rate surprise
- Technical indicators mixed: price above 20‑day SMA but below 50‑day and 200‑day SMA, low volume
- Fund flows flat over past month, indicating no net demand
- Analyst consensus 100% buy with +25% price target, but macro environment neutral

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Vectors Israel ETF (ISRA) Stock Price | Quotes & News](https://www.moomoo.com/stock/ISRA-US?chain_id=Name1K9-3FXPhg.1lgsah0&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A107%2C%22f%22%3A%22www.moomoo.com%2Fetfs%2FISRA-US%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest VanEck Vectors Israel ETF (ISRA) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Formula Systems: Too Good To Be True Usually Is, Tread Carefully (NASDAQ:FORTY)](https://seekingalpha.com/article/4973194-formula-systems-too-good-to-be-true-usually-is-tread-carefully)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  Formula Systems (1985) Ltd.'s Q3 revenue rose 22% to $851 million, while diluted GAAP EPS climbed 58% to $1.71. I rate FORTY stock as Hold.
- [Avoiding Lag: Real-Time Signals in (EIS) Movement](https://www.google.com/goto?url=CAESvQEBxCJF12Atn3BC3m6f1WrEmqUU-fiQjzhT3e8ZFDMY8IaTWGB999F-l-yABbgjX0Vl1s3yisFRnR7RtwIcX7pwhukIprULEbHZnR6A_jhIfO3Mals2REEXKgdbAXgPnF2hyBPhmxtrj5WQzYUMUaSLgp2I9Jnc0KdsVxQArxkwzAMud8hPoLoe65erWGqIbSDsLXBiTKS-4aPPfy93_8kTPSKNEGW8mFT4f7uBfltYYGeQMTT4IghL5EpeK58&gsessionid=TKCK7cC95Jrkl_lMgsifkP6asstuyFYQeymPeYizg2mmO3gBxPNj0A)  
  <sub>Stock Traders Daily, 20 hours ago</sub>  
  Key findings for Ishares Msci Israel Etf (NYSE: EIS). Divergent Sentiment Readings Across Horizons Indicate Choppiness; No clear price positioning signal...
- [Eczacibasi Yatirim Holding Discloses Three Associate Investments](https://www.google.com/goto?url=CAESsAEBxCJF1zydtw6d7HyYFVydE7LUSKeM5RvBCgrnOM2wv_J8aIhDtaw0oygFvTB55YtBg9HO7Fwu3aVbq0CMV94RrUl5gigjbDiKVV35vKSNcQmcp-6B1bXSpoDaHHbjiAnX3NmkiQxYwZ1xMbIoEhsQDhafK1gP47_porT1KzDCwShmIbudEmheqxNO6CHss-GicnzzU6VDU589rLZO85FyOxvBrdR0MLJ8XXP66xBFHQ&gsessionid=TKCK7cC95Jrkl_lMgsifkP6asstuyFYQeymPeYizg2mmO3gBxPNj0A)  
  <sub>TipRanks, 20 hours ago</sub>  
  Eczacibasi Yatirim Holding Ortakligi AS ( ($TR:ECZYT) ) has provided an update. The disclosure lists three associates of Eczacibasi Yatirim Holding.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 112.62 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 109.58 (+2.8%), 50d 116.02 (-2.9%), 200d 122.11 (-7.8%); 50d below 200d
Momentum: RSI(14) 52.4 | MACD -2.469 vs signal -3.081 (histogram 0.612)
Returns: 1d +2.5% | 5d +7.0% | 1m -2.3% | 3m -7.1%
52-week range: 101.51 - 137.69 (now 30.7% of the way up)
Volatility: ATR(14) 2.70 (2.4% of price) | annualised 20d 40.8%
Volume: 0.22x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.50</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +1.00</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +1.00</summary>

```text
Rolled up from the 5 largest holdings, 39.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 2.55M | fund size: 287.19M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no material macro surprise, policy shift, or decisive technical breakout occurred despite positive analyst, flow, and fundamentals signals.

**Main reasons it gave:**
- Analyst coverage of top 5 holdings (46.6% weight) shows 57.7% buy rating and +11.7% price target
- Fund flows show net inflow of +34.3% over past month, but a recent weekly outflow of -2.6%
- Technicals: price above 200‑day SMA (+2.5%) but below 20‑day SMA (-1.4%) and 50‑day SMA (-3.6%); RSI 46.2, MACD negative
- Macro: Treasury yields up modestly, curve remains upward sloping, no policy surprise; VIX down but still elevated
- Fund basics: low P/E 13.39, 3‑year annualized return 29.6% per year, yield 3.4%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 41.91 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 42.52 (-1.4%), 50d 43.47 (-3.6%), 200d 40.90 (+2.5%); 50d above 200d
Momentum: RSI(14) 46.2 | MACD -0.742 vs signal -0.625 (histogram -0.117)
Returns: 1d +2.3% | 5d +0.7% | 1m -3.4% | 3m -4.3%
52-week range: 33.44 - 45.76 (now 68.8% of the way up)
Volatility: ATR(14) 0.87 (2.1% of price) | annualised 20d 33.0%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.40</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.38</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.38</summary>

```text
Rolled up from the 5 largest holdings, 46.6% of the fund by weight
Ratings by weight: buy 57.7% | hold 42.3% | sell 0.0% (mean 2.24 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.7% above the current prices
Holdings read: PKO.WA, PKN.WA, PEO.WA, PZU.WA, ALE.WA
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.45</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.6% (-27.98M) over 7d | 1 month: +34.3% (268.72M) over 31d
Shares outstanding: 25.09M | fund size: 1.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 1 headline(s), none naming EPOL)

### Australia (EWA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals lack a decisive break, analyst view modestly bearish but not decisive, flows mixed with net inflow over month but recent outflow, fundamentals solid but not overwhelmingly bullish.

**Main reasons it gave:**
- Analyst coverage: 57.4% hold, 42.6% sell, weighted price target -7.3% (moderate bearish)
- Fund flows: +9.1% net inflow over past month but -4.2% outflow over past week (mixed demand)
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs, RSI 49.9, low volume (no decisive break)
- Macro backdrop: modest yield increases, VIX down but still elevated, no surprise data (neutral macro)

<details><summary><b>News</b> — score +0.00</summary>

- [Ice Code Games Lists Shareholders With At Least 5% of Meeting Votes](https://www.tipranks.com/news/company-announcements/ice-code-games-lists-shareholders-with-at-least-5-of-meeting-votes)  
  <sub>TipRanks, 2 hours ago</sub>  
  ICE CODE GAMES SA ( ($PL:ICG) ) has shared an announcement. At the Extraordinary General Meeting held on November 30, 2026, three shareholder groups held at...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 28.35 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 28.43 (-0.3%), 50d 28.64 (-1.0%), 200d 28.95 (-2.1%); 50d below 200d
Momentum: RSI(14) 49.9 | MACD -0.363 vs signal -0.349 (histogram -0.014)
Returns: 1d +1.5% | 5d +4.2% | 1m -4.0% | 3m -4.5%
52-week range: 25.58 - 30.43 (now 57.1% of the way up)
Volatility: ATR(14) 0.42 (1.5% of price) | annualised 20d 23.1%
Volume: 0.07x the 20-day average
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
Three-year record: +11.5% a year | beta to the market 0.94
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
Weighted price target: -7.3% above the current prices
Holdings read: BHP.AX, CBA.AX, NAB.AX, WBC.AX, ANZ.AX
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
Share count change: 1 week: -4.2% (-55.38M) over 7d | 1 month: +9.1% (105.59M) over 33d
Shares outstanding: 44.79M | fund size: 1.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (+0.06 to +0.09) with no surprise
- ETF price below 20‑day, 50‑day, and 200‑day SMAs, indicating a bearish trend
- Fund flows positive over the month (+16.1% share count) but weekly outflow (-5.3%)
- Analyst coverage of top holdings shows strong buy ratings (+8.8% price target) but covers only 29% of the fund

<details><summary><b>News</b> — score +0.00</summary>

- [(EWD) Volatility Zones as Tactical Triggers](https://news.stocktradersdaily.com/news_release/132/EWD_Volatility_Zones_as_Tactical_Triggers_113026095801_1796093881.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Ishares Msci Sweden Etf (EWD) movements set the tone for institutional models. (EWD) Volatility Zones as Tactical Triggers.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.08 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 51.62 (-1.1%), 50d 51.18 (-0.2%), 200d 51.41 (-0.6%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD -0.283 vs signal -0.216 (histogram -0.068)
Returns: 1d -0.1% | 5d +2.2% | 1m -2.1% | 3m -2.5%
52-week range: 46.79 - 54.72 (now 54.1% of the way up)
Volatility: ATR(14) 0.83 (1.6% of price) | annualised 20d 28.0%
Volume: 0.06x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.35</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.35</summary>

```text
Rolled up from the 4 largest holdings, 29.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.8% above the current prices
Holdings read: SPOT, VOLV-B.ST, ATCO-A.ST, SAND.ST
Recent rating changes among them:
  - SPOT: 2026-10-23 Morgan Stanley: main, Overweight -> Overweight
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.45</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -5.3% (-62.07M) over 7d | 1 month: +16.1% (152.52M) over 33d
Shares outstanding: 21.52M | fund size: 1.10B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; bullish analyst view offset by flat flows and bearish technicals, with no macro surprise.

**Main reasons it gave:**
- Analyst view: 78% buy, 0% sell, weighted price target +23.9% (covers 45% of fund weight)
- Fund flows: flat (0% change) over 1 week and 1 month
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs; RSI 43; MACD negative; volume 0.05× 20‑day average
- Macro: Treasury yields up across curve (+0.06 to +0.09); VIX at 21.04 (elevated) and inflation 3.7%

<details><summary><b>News</b> — score +0.00</summary>

- [Liquidity Mapping Around (EWG) Price Events](https://news.stocktradersdaily.com/news_release/134/Liquidity_Mapping_Around_EWG_Price_Events_113026100001_1796094001.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Key findings for Ishares Msci Germany Etf (NYSE: EWG). Divergent Sentiment Readings Across Horizons Indicate Choppiness; Support is being tested.
- [iShares MSCI Hong Kong ETF (EWH) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/EWH?p=EWH&.tsrc=fin-srch)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest iShares MSCI Hong Kong ETF (EWH) stock quote, history, news and other vital information to help you with your stock trading and investing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 40.40 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 41.52 (-2.7%), 50d 41.51 (-2.7%), 200d 42.03 (-3.9%); 50d below 200d
Momentum: RSI(14) 43.0 | MACD -0.499 vs signal -0.350 (histogram -0.150)
Returns: 1d +0.4% | 5d +0.8% | 1m -3.5% | 3m -7.0%
52-week range: 38.08 - 44.59 (now 35.6% of the way up)
Volatility: ATR(14) 0.67 (1.7% of price) | annualised 20d 27.7%
Volume: 0.05x the 20-day average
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
Three-year record: +15.2% a year | beta to the market 0.95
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 45.1% of the fund by weight
Ratings by weight: buy 78.0% | hold 22.0% | sell 0.0% (mean 1.99 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 79.50M | fund size: 3.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technical downtrend, mixed fund flows, analyst view bullish but not enough to outweigh other dimensions.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (3‑month +0.06, 5‑year +0.09, 10‑year +0.08) – no policy surprise
- Price below 20‑day SMA (56.70), 50‑day SMA (56.96) and 200‑day SMA (58.23) – downtrend
- Weekly share count fell 3.4% (-41.91M) while monthly share count rose 1.9% (+22.12M) – mixed flows
- Analyst coverage 90.8% buy with +19.3% price target – bullish but not enough to outweigh technical and macro

<details><summary><b>News</b> — score +0.00</summary>

- [(EWI) Movement Within Algorithmic Entry Frameworks](https://news.stocktradersdaily.com/news_release/139/EWI_Movement_Within_Algorithmic_Entry_Frameworks_113026100202_1796094122.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Ishares Msci Italy Etf (EWI) movements set the tone for institutional models. (EWI) Movement Within Algorithmic Entry Frameworks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 55.98 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 56.70 (-1.3%), 50d 56.96 (-1.7%), 200d 58.23 (-3.9%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -0.548 vs signal -0.467 (histogram -0.082)
Returns: 1d +1.0% | 5d +1.7% | 1m +0.2% | 3m -8.5%
52-week range: 50.70 - 63.35 (now 41.7% of the way up)
Volatility: ATR(14) 0.97 (1.7% of price) | annualised 20d 31.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.40</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 52.1% of the fund by weight
Ratings by weight: buy 90.8% | hold 9.2% | sell 0.0% (mean 2.11 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.3% above the current prices
Holdings read: UCG.MI, ISP.MI, ENEL.MI, ENI.MI, G.MI
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.10</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -3.4% (-41.91M) over 7d | 1 month: +1.9% (22.12M) over 33d
Shares outstanding: 21.40M | fund size: 1.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “Neutral”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Flat fund flows (0% change) indicating no net demand
- Mixed technicals: price above 200‑day SMA but below 20‑day SMA, MACD below signal
- Analyst coverage shows modest bullish bias (64.8% buy, price target +2.5%) but not decisive
- Fundamentals show high valuations (P/E 23.9, P/B 4.18) offset by strong 3‑year performance (+14.7%/yr)
- Macro data unchanged: yields up modestly, VIX down but still elevated, no surprise

<details><summary><b>News</b> — score +0.00</summary>

- [EWL: Swiss Quality, Timely Tactical Play (NYSEARCA:EWL)](https://seekingalpha.com/article/4973178-ewl-swiss-quality-timely-tactical-play)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  iShares MSCI Switzerland ETF is a "Buy" for tech-light diversification and unhedged exposure to the safe-haven Swiss franc.
- [iShares MSCI Switzerland ETF outperforms S&P 50...](https://pluang.com/en/news-feed/ewl-kualitas-swiss-pilihan-taktis-tepat-waktu)  
  <sub>Pluang, 20 hours ago</sub>  
  The iShares MSCI Switzerland ETF (EWL) has outperformed the S&P 500 by 17% since January 2025, providing investors with exposure to Switzerland's wealthy,...
- [How (EWL) Movements Inform Risk Allocation Models](https://www.google.com/goto?url=CAESvAEBxCJF15b4XOwplfqEVkSdQQzdyPgFlHopH3IS_Topa3Ecv4OZzW7PijzS7yTj90douoo0xY-swAGMuICHVdC71qzTZ2WbhYlavErPHyMuApimnVGCbsXv26e47OQrkKAqiycnOV-VFr2zCkkxvmDJpjqZkUVxV5ybLAUR_4IJLm_mSQMjUdqJ_3peK6qFbcyVwJKY_iyn5fQcHYLfcqy0G_MmmFVFTs9oDW_b-t1264inJ29Q8cSxD49wnw&gsessionid=_z3H_W3-1Nnw7yrVNsSGK7Rtd1MDZr_trHVbSmG-n5NznrSYN-PP-Q)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Key findings for Ishares Msci Switzerland Etf (NYSE: EWL). Divergent Sentiment Readings Across Horizons Indicate Choppiness; Breakdown is underway.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.26 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 64.22 (-1.5%), 50d 62.47 (+1.3%), 200d 62.02 (+2.0%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD 0.076 vs signal 0.261 (histogram -0.185)
Returns: 1d -0.3% | 5d +0.6% | 1m -1.7% | 3m +1.2%
52-week range: 56.31 - 66.56 (now 67.8% of the way up)
Volatility: ATR(14) 0.79 (1.2% of price) | annualised 20d 20.8%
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
Three-year record: +14.7% a year | beta to the market 0.82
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 49.6% of the fund by weight
Ratings by weight: buy 64.8% | hold 35.2% | sell 0.0% (mean 2.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +2.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 28.62M | fund size: 1.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Netherlands (EWN) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall call due to lack of material macro or policy surprise, flat fund flows, weak technicals, and moderate fundamentals. Analyst view is bullish but limited to 42.3% of the fund, providing only a modest positive contribution.

**Main reasons it gave:**
- Flat fund flows (0% change in share count over week and month) indicating no net demand
- Technical indicators show price below 20d, 50d, and 200d SMAs, RSI 41.7, and negative MACD
- Macro environment unchanged: modest rise in US Treasury yields, no policy surprise, VIX at 21.04
- Analyst view covers only 42.3% of fund despite 100% buy rating, limiting bullish impact

<details><summary><b>News</b> — score +0.00</summary>

- [Equity-Focused Actively Managed ETFs: What it means for South African investors](https://www.ewn.co.za/2026/12/01/equity-focused-actively-managed-etfs-what-it-means-for-south-african-investors)  
  <sub>EWN, 6 hours ago</sub>  
  Ninety One now offers two new equity-focused actively managed ETFs, following the introduction of its income funds.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 60.95 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 62.69 (-2.8%), 50d 64.77 (-5.9%), 200d 65.10 (-6.4%); 50d below 200d
Momentum: RSI(14) 41.7 | MACD -1.321 vs signal -1.215 (histogram -0.106)
Returns: 1d +0.3% | 5d +0.2% | 1m -5.3% | 3m -9.5%
52-week range: 55.33 - 71.61 (now 34.5% of the way up)
Volatility: ATR(14) 1.21 (2.0% of price) | annualised 20d 33.7%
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 42.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.57 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +66.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 5.55M | fund size: 338.27M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, mixed technicals, modest fund flows, strong analyst optimism but limited coverage, and high valuation offset by strong recent performance.

**Main reasons it gave:**
- Analyst view: 100% buy rating and +52.8% price target for top holdings (37.7% of fund)
- Fund flows: net inflow of +10.6% over past month, despite weekly outflow of -3.5%
- Technical: price above 20‑day SMA and MACD crossing upward, but below 50‑day and 200‑day SMA with low volume
- Macro: no surprise in rates or data; yields modestly higher, VIX down but still elevated
- Fundamentals: high valuation (P/E 27.3, P/B 4.22) but strong 3‑year record (+30% per year) and low expense ratio (0.59%)

<details><summary><b>News</b> — score +0.00</summary>

- [(EWT) as a Liquidity Pulse for Institutional Tactics](https://news.stocktradersdaily.com/news_release/12/EWT_as_a_Liquidity_Pulse_for_Institutional_Tactics_113026102202_1796095322.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Key findings for Ishares Msci Taiwan Etf (NYSE: EWT). Positive Near-Term Sentiment May Erode Mid-Term Weak Bias Within Long-Term Strength Context...
- [Raiffeisen-ESG-Global-Rent I (RK1M.HM) Seasonal returns chart - Yahoo Finance](https://sg.finance.yahoo.com/quote/RK1M.HM/seasonality/)  
  <sub>Yahoo Finance Singapore, 24 hours ago</sub>  
  Seasonality data is currently unavailable for RK1M.HM. Related tickers. EWT iShares MSCI Taiwan ETF. 90.90 +4.86%. FLTW Franklin FTSE Taiwan ETF.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 93.41 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 90.49 (+3.2%), 50d 102.62 (-9.0%), 200d 95.58 (-2.3%); 50d above 200d
Momentum: RSI(14) 49.8 | MACD -4.153 vs signal -5.019 (histogram 0.866)
Returns: 1d +2.7% | 5d +5.9% | 1m -7.6% | 3m -14.9%
52-week range: 60.03 - 118.00 (now 57.6% of the way up)
Volatility: ATR(14) 5.17 (5.5% of price) | annualised 20d 105.4%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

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
Rolled up from the 5 largest holdings, 37.7% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.33 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +52.8% above the current prices
Holdings read: 2330.TW, 2454.TW, 2317.TW, 3711.TW, 2308.TW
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
Share count change: 1 week: -3.5% (-430.23M) over 7d | 1 month: +10.6% (1.13B) over 33d
Shares outstanding: 126.80M | fund size: 11.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; no material macro surprise, technicals are indecisive, and mixed fund flows offset bullish analyst coverage of only a portion of the fund.

**Main reasons it gave:**
- Technical: price slightly below 20‑day SMA, RSI neutral (50.2), low volume (0.02× 20‑day average)
- Macro: modest rise in US Treasury yields, no surprise data, VIX down but still elevated
- Fund flows: recent week outflow of -4.6% versus month inflow of +2.7% indicates mixed investor sentiment
- Analyst view: 100% buy rating for top holdings with +16.8% price target, covering only 36.9% of the fund

<details><summary><b>News</b> — score +0.00</summary>

- [iShsIV-MSCI Eur.M-C E.W.U.ETF R (CEMT.HA)](https://ca.finance.yahoo.com/quote/CEMT.HA/risk/)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>
- [iShsIV-MSCI Eur.M-C E.W.U.ETF R (CEMT.HA) Options Chain - Yahoo Finance](https://ca.finance.yahoo.com/quote/CEMT.HA/options/)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>
- [How Ishares Msci United Kingdom Etf (EWU) Affects Rotational Strategy Timing](https://www.google.com/goto?url=CAES1wEBxCJF15xeDsXnQ-ZeA4Dx3jPIrKEy9kz7O-mkhId40cf828Fewew7ZaQjjoUOYnLxvuDxKJwzaLsgxXifJYWdJhgg1Besi5LcsGAvNEefsRI7RwTLmAupaaHAiYaJD2HF8yKa_g9WIjQP6paCCkwzUp3GE5DVOxE4WwGHZY0am4eH3RiQ6bW1C-lfgmHpLR-REsf7NYJAmRBz3bdkcHLhM0P85ybh1WEQ7xUbf3ZDyUQIp17YwofnFLZ02VMc4ex7JvOuUqAZB7q1fJBYOPFi-5-2NGsXWQ&gsessionid=rNCLatv7-pEmpzcVYPdXRYtYUWhs9DoA-nvXBmaclXBl3XXm8bHqTQ)  
  <sub>Stock Traders Daily, 16 hours ago</sub>  
  Key findings for Ishares Msci United Kingdom Etf (NYSE: EWU). Divergent Sentiment Readings Across Horizons Indicate Choppiness; Breakdown is underway.
- [iShsIV-MSCI Eur.M-C E.W.U.ETF R (CEMT.HA) risk](https://www.google.com/goto?url=CAESbAHEIkXX1znFTJiwmmaPZEZ8-vRDGsvXezARYj9mkt0wbuscYY9AChZPVf9au1sJ_gpM-pThVkJBVBtul630vfwCN5RrYSKrwGXRY42qDDYrF0CcSjylnrGEHLZarZ2XmfNsrE95f9zu_x_djQ&gsessionid=rNCLatv7-pEmpzcVYPdXRYtYUWhs9DoA-nvXBmaclXBl3XXm8bHqTQ)  
  <sub>Yahoo Finance Australia, 14 hours ago</sub>
- [Which ETFs Give You Shell Without Tying You To One Risk?](https://www.google.com/goto?url=CAESiQEBxCJF10wce_y0uIS0u3j_kp7Rsk3pExmc7RcZxVwTxD3T-TnwgS-ewnL_Sr9V3uLU8gOb4dygKpnf86NdSd925HkuYqWh1x59t95_bZ_Yby79APWYGBeBEylnkNL2dqeXgKA1FobDQTtk2hwn0CbdBnjjtenXOkAe1vHW_Ia0c09GxoXzMIgdKA&gsessionid=rNCLatv7-pEmpzcVYPdXRYtYUWhs9DoA-nvXBmaclXBl3XXm8bHqTQ)  
  <sub>Yahoo Finance UK, 3 hours ago</sub>

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 46.90 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 46.99 (-0.2%), 50d 47.06 (-0.3%), 200d 47.06 (-0.3%); 50d above 200d
Momentum: RSI(14) 50.2 | MACD -0.303 vs signal -0.304 (histogram 0.001)
Returns: 1d +0.6% | 5d +3.0% | 1m -1.9% | 3m -2.7%
52-week range: 42.73 - 49.39 (now 62.7% of the way up)
Volatility: ATR(14) 0.65 (1.4% of price) | annualised 20d 24.1%
Volume: 0.02x the 20-day average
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
Three-year record: +17.6% a year | beta to the market 0.66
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 36.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.8% above the current prices
Holdings read: SHEL.L, HSBA.L, AZN.L, ULVR.L, RR.L
Recent rating changes among them:
  - AZN.L: 2026-08-24 CICC: init, ? -> Outperform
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
Share count change: 1 week: -4.6% (-181.48M) over 7d | 1 month: +2.7% (97.59M) over 33d
Shares outstanding: 79.77M | fund size: 3.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The overall view is neutral. Recent news reports a neutral sentiment with no clear price positioning. Technical indicators show the price slightly below short‑term moving averages and a negative MACD, indicating mild bearish pressure, but the low volume and lack of a decisive break keep the view from turning bearish. Fundamentals are modest – low valuation multiples and a modest dividend yield – offering no strong bullish or bearish catalyst. Analyst coverage of the five biggest holdings (covering 47.5% of the fund) is uniformly positive, but the coverage is limited and does not outweigh the other signals. Fund flows are flat, indicating no change in investor demand. With no macro surprise or decisive technical break, the best position is neutral.

**Main reasons it gave:**
- Recent news notes neutral sentiment and no clear price positioning signal
- Price below 20‑day SMA (-1.5%) and 200‑day SMA (-2.5%); MACD negative
- Flat fund flows (0.0% share count change) indicating no net inflow or outflow
- Analyst coverage of top 5 holdings (47.5% of fund) is 100% buy with +12.9% price target

<details><summary><b>News</b> — score +0.00</summary>

- [(EWW) Risk Channels and Responsive Allocation](https://news.stocktradersdaily.com/news_release/17/EWW_Risk_Channels_and_Responsive_Allocation_113026103002_1796095802.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Key findings for Ishares Msci Mexico Etf (NYSE: EWW). Neutral Sentiment in Near Term Could Moderate Mid-Term Weakness; No clear price positioning signal...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.40</summary>

```text
Last close 74.02 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 75.11 (-1.5%), 50d 74.13 (-0.2%), 200d 75.92 (-2.5%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -0.475 vs signal -0.229 (histogram -0.246)
Returns: 1d +0.7% | 5d +1.8% | 1m -0.6% | 3m -2.2%
52-week range: 67.45 - 81.23 (now 47.7% of the way up)
Volatility: ATR(14) 1.55 (2.1% of price) | annualised 20d 22.3%
Volume: 0.05x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 47.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 18.90M | fund size: 1.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall due to mixed signals: strong outflows offset by positive news and modest technical support.

**Main reasons it gave:**
- 1‑week share count down 8.8% (-$2.35B) indicating net outflows
- SK Hynix surged 11%, lifting the ETF's largest holding
- Technical: price above 20‑day SMA, MACD histogram positive, but volume at 15% of average
- Macro: US yields rose modestly, VIX fell but remains elevated; no major data surprise

<details><summary><b>News</b> — score +0.00</summary>

- [SK Hynix Jumped 11% in Seoul. Roughly One-Fifth of This South Korea ETF Is Riding on the Stock](https://247wallst.com/investing/etf/2026/11/30/sk-hynix-jumped-11-in-seoul-roughly-one-fifth-of-this-south-korea-etf-is-riding-on-the-stock/)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  A government rescue fund and an AI memory bet sent Korean stocks soaring, but a popular country ETF may hand your retirement account far more exposure to...
- [iShares MSCI South Korea ETF (EWY) Price Prediction: Rally Pauses Near Resistance as Positioning and Volume Diverge](https://www.google.com/goto?url=CAESoQEBxCJF11u3Hle8t1GC7ikrhWrykFDVR0s1lvBiZEzTtZPUkVbtyhdu-oNvfL7Ijt8nVenpe0Nx55y7cxe6Gno-r7upvMaSagMHazCyYkthqChpLsL7AXp8dKVpYUYS5SKbLjYWzlHA0nVNHNLMBhi27NQ_neOIm2cLiInWHOn3FRqXlolitfdXz85ki8hxFfcbuueJOlWf3POjRXHRgzgFOg&gsessionid=YjUZsR9E2-Rdsb5R3bLTkE0L0dJriPnAfL0w-_Da6hDF-HRQhTN3DQ)  
  <sub>Blockchain News, 7 hours ago</sub>  
  iShares MSCI South Korea ETF (EWY) is trading at $146.58, up 1.88% on the session, after rebounding from the low $142s and pushing back toward the upper end...
- [Direxion South Korea Bull 3X ETF (KORU) Price Prediction: Bulls Have Momentum, But Resistance Is Still Doing the Work](https://www.google.com/goto?url=CAESnAEBxCJF169L2AfVZ-yvL7lS8imPWLcjUa9Ws-G091STi-rTL1SQGl8j810ygF8MuM0O3kCwRO636A8GQgFIm4Zjd3EBaGOJowkJSkA88i0Eq-0aHQIDgS0-3bqzfDIvWFyGCcWxfRYre8O1f9XPiBH46wyYxd8BemlawrKtuuwGrmUStIIqa55pmBi01du7ZHU9VMs23XNmVUfQWS0&gsessionid=YjUZsR9E2-Rdsb5R3bLTkE0L0dJriPnAfL0w-_Da6hDF-HRQhTN3DQ)  
  <sub>Blockchain News, 7 hours ago</sub>  
  Direxion South Korea Bull 3X ETF (KORU) is trading at $7.50 after a 5.25% 24-hour gain, with price now hovering above short-term moving averages but still.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 147.67 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 139.17 (+6.1%), 50d 157.83 (-6.4%), 200d 164.58 (-10.3%); 50d below 200d
Momentum: RSI(14) 52.5 | MACD -5.005 vs signal -7.081 (histogram 2.076)
Returns: 1d +2.0% | 5d +8.8% | 1m -3.4% | 3m -16.0%
52-week range: 88.58 - 219.20 (now 45.2% of the way up)
Volatility: ATR(14) 7.63 (5.2% of price) | annualised 20d 85.7%
Volume: 0.15x the 20-day average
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.50</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.50</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -8.8% (-2.35B) over 7d | 1 month: -1.1% (-272.35M) over 33d
Shares outstanding: 163.96M | fund size: 24.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: strong analyst bullishness is offset by flat fund flows, modestly bearish technicals, and no macro catalyst.

**Main reasons it gave:**
- Analyst view: 100% buy rating with +33.5% price target (bullish)
- Fund flows: flat share count (+0.0% week, +0.0% month) indicating no net demand
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs; RSI 44.2; MACD negative (bearish momentum)
- Macro: US Treasury yields rose modestly (10‑yr +0.08% week) with no policy surprise; VIX down but still elevated (21.0) – no catalyst

<details><summary><b>News</b> — score +0.00</summary>

- [Price-Driven Insight from (EZA) for Rule-Based Strategy](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0ee169c32645c099b253c0ba9fb214&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f43%2fPrice-Driven_Insight_from_EZA_for_Rule-Based_Strategy_113026105202_1796097122.html&c=3464153144260522913&mkt=en-us)  
  <sub>Stock Traders Daily, 19h ago</sub>  
  Ishares Msci South Africa Etf (EZA) movements set the tone for institutional models. Price-Driven Insight from (EZA) for Rule-Based Strategy ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 60.49 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 62.74 (-3.6%), 50d 63.65 (-5.0%), 200d 67.23 (-10.0%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -1.423 vs signal -1.281 (histogram -0.141)
Returns: 1d -0.1% | 5d +2.4% | 1m -2.1% | 3m -13.0%
52-week range: 56.26 - 81.60 (now 16.7% of the way up)
Volatility: ATR(14) 1.72 (2.8% of price) | annualised 20d 42.5%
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
Three-year record: +21.2% a year | beta to the market 1.12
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
Weighted price target: +33.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 7.90M | fund size: 477.87M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no material macro surprise, no decisive technical break, and mixed signals from flows (bearish) vs analyst view and fundamentals (bullish).

**Main reasons it gave:**
- Fund flows: -13.2% share count in 1 week (significant outflows)
- Analyst coverage: 100% buy rating with +22.6% price target
- Technical trend: price below 20d, 50d, 200d SMAs (downtrend)
- Macro: no policy surprise, yields up modestly, VIX down but elevated

<details><summary><b>News</b> — score +0.00</summary>

- [What Does the Listed Yield Mean for the VanEck Gold Miners ETF (ASX:GDX)?](https://kalkine.com.au/education/funds-management/what-does-the-listed-yield-mean-for-the-vaneck-gold-miners-etf-asxgdx)  
  <sub>Kalkine, 2 hours ago</sub>  
  What Does the Listed Yield Mean for the VanEck Gold Miners ETF (ASX:GDX)?
- [Form 4 VanEck Gold Miners ETF For: 1 December By Investing.com](https://ca.investing.com/news/stock-market-news/form-4-vaneck-gold-miners-etf-for-1-december-93CH-4987251)  
  <sub>Investing.com Canada, 5 hours ago</sub>  
  The information in this preliminary pricing supplement is not complete and may be changed. We may not sell these Notes until the pricing supplement,...
- [Bearish Fatigue](https://www.google.com/goto?url=CAEShQEBxCJF11Sn-do-Fm6Do1ICWLYZ-H3AttTWPalWmKe6S8gZ5VLJxA268012z26h2dZYuHtjMo8tLjQpMPIbvwgjsud6MOR0GeWX-ZvkOZXP7dIfrbJ-3qjyMTTMse14gZl4EzIAXYFmBd-zoIu0X4mU8V-V4pt_hm7eqfRRBsC1b7GdWkvU&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Streetwise Reports, 4 hours ago</sub>  
  Michael Ballanger of GGM Advisory Inc. shares his thoughts on the current state of the market, taking a close look at gold and silver.
- [Gold futures finish third straight down month, but bulls still see long-term favorable factors](https://www.google.com/goto?url=CAESwAEBxCJF1-KAg8VjuIIsrQg8-AuqB3rStwsnuthkH1FtAeox6p0pHXx1mOuoE74vx2LoNohK4DSZ5STvq60HWkKzzEqI-Qhrsmw1pipjZc05UdKIKo2gMTztNxIHsiBjkyqBMoe9Su1c2HdRmNy4ImD6oTqU0kqnCbaoaQsVI73n51Y__zlUB9sRQzF9DSOgiALgFq9TGuDFaTSVuEv43QQQbw7YeRWfCHzz6J0HppyBTeqFOHS8Cxs0y7bOcjyqtUM&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  Gold futures edged lower and closed with a third ‌straight monthly decline, but several analysts continued to see strong longer-term prospects for the...
- [GS: Goldman units offer 200% upside on gold miners ETF to 2028](https://www.google.com/goto?url=CAESlAEBxCJF1wB_WzDBJuPP68Des-GrosJkksLSpl2nZUl83oJELgtm2vUTwrH_EhG5927GF7bRy6Qqd2RFHPkZD7YU2xND190BPJlrzVJdCC0N_qTT3_-rfiBnECyuRSNEmQ0ANM060Mdhgg8aqW7JiJ4V6gP0kQd6jSZ52Uy26Mp4kTVX66Wypwy3CE_-aIZ4w9uYgfFt&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Quantisnow, 23 hours ago</sub>  
  GS Finance Corp., guaranteed by The Goldman Sachs Group, is offering Trigger PLUS notes linked to the VanEck Gold Miners ETF (GDX), maturing July 6, 2028,...
- [How Does the Unhedged ClearBridge Global Infrastructure Value Active ETF (ASX:CUIV) Pay Distributions?](https://www.google.com/goto?url=CAES0QEBxCJF1zmjxBbjhrHjI4JU22uuwpNTCvoQmXcDgMuBTGra90VJjx78XqMNJPoxDXhjPeofsTHNVXessZbQ3-lTcS2JgrDdo0rDn2aJu0RXWBl1DCpYB7dYVvPnl0MKC8mYcUSvWVh5biqh-Xy4eBUSwRACUvHl1RI_ByYA9aIysW0s5NukDtTiSLZtE472u9KJALG36Bz_SMXbXI_u2GOsDG-fbJYbVJijAF4exgRBPf73wDZLqfHV2ujspl5kH7zryaBtG_F8AGPFEqUCpsJxow&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Kalkine, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Does the December Distribution Listing for iShares Enhanced Cash ETF (ASX:ISEC) Show?](https://www.google.com/goto?url=CAESxQEBxCJF12hOVuVTXELLLNP96C-FieI4JGk9ClGmix92JKZznAeKrpWUvinpI6iwbe5xX-599gjEbJQvNDdGRgKHLtu8TINa-2WqpvVex_zNr9dsA03JiXQZYYBJFKq1mH3v_Ulfka8d6XdZts7DoM-FUqGbnUP6IFb_NtT-RaTwURQK6aJAMOfX0Az2ABebXoJ6yYfsXOoDntbE6NCWtQjJ4Q3o5T1P_tHEkSvl8aQ0r-Um6e8iVYW7D33xTcnopEPpKhSYlA&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Kalkine, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [How Does GQG Partners (ASX:GQG) Set Its Quarterly Dividend?](https://www.google.com/goto?url=CAESpQEBxCJF1wlJJ6Vep65Gh6t2U2MkzILEMAFETHxiBfNGcuI66fDq81VB-Ln9rhSdy1mJEdE0FBYNX4tQxqxKch3rNTezxchn24xnEdgUN1Sd-2eyqptdRFKzuS0EzIB0z2AeJbW1yWKX7wTtAfBtUdP3VUm6jxLq6Y8DSBW5gZOERI14Fpj17m0g2MP8laVx_c18tSB-DqqmkZ_RjqY0kXUdTGgF5i0&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Kalkine, 2 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [VanEck Investments Issues Replacement PDS Covering 24 ETFs Dated 1 December 2026](https://www.google.com/goto?url=CAEStgEBxCJF13ftr9ZNqG_UBTTfc9BE2yvH7SSr4biOUH3rRxQwUW0tcTD1SxB61hI1p2NhVDE3wJ5DX4JBsjViHk5f8HBza8VC1YdEg3Xeg8bBdwvCRnSRWDPSuKYPfILM58o4Xq1QIq4SWE3Ol5CGkUr2E1g8AGX0lDpjxP4M5K3mzr4coBsfRnEaybgGJ4jZR-5zUcFJ1Fj0SCxpH8V0QtBbpzgyfmVArsek3TYSObQLZ12JDVuZDQ&gsessionid=FHwHKVHX9DM6BhPzV8veL3yADXrryLgZu7N1PNSi7LdrFDA4YbA1sw)  
  <sub>Kalkine, 16 hours ago</sub>  
  VanEck Investments Limited (ASX:EMK) has issued a Replacement Product Disclosure Statement dated 1 December 2026, covering 24 of its exchange traded funds...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 78.95 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 79.50 (-0.7%), 50d 83.68 (-5.7%), 200d 88.27 (-10.6%); 50d below 200d
Momentum: RSI(14) 48.9 | MACD -2.397 vs signal -2.742 (histogram 0.345)
Returns: 1d +1.2% | 5d +8.4% | 1m +2.4% | 3m -16.6%
52-week range: 68.40 - 115.84 (now 22.2% of the way up)
Volatility: ATR(14) 3.63 (4.6% of price) | annualised 20d 68.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.60</summary>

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
Rolled up from the 5 largest holdings, 42.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.6% above the current prices
Holdings read: NEM, AEM.TO, ABX.TO, WPM.TO, FNV.TO
Recent rating changes among them:
  - NEM: 2026-10-27 Scotiabank: main, Sector Outperform -> Sector Outperform
  - AEM.TO: 2026-11-02 Freedom Broker: up, Hold -> Buy
  - ABX.TO: 2026-11-10 JP Morgan: main, Overweight -> Overweight
  - WPM.TO: 2026-10-08 UBS: main, Buy -> Buy
  - FNV.TO: 2026-11-12 HC Wainwright & Co.: reit, Buy -> Buy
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
Share count change: 1 week: -13.2% (-3.63B) over 7d | 1 month: -6.2% (-1.59B) over 31d
Shares outstanding: 301.94M | fund size: 23.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals mixed with no decisive break, fund flows flat, analyst coverage limited to 42% of fund weight despite bullish ratings.

**Main reasons it gave:**
- Analyst coverage: 100% buy rating on 42.2% of fund weight with +32.3% price target
- Fund flows flat: 0% share count change over past week
- Technical indicators mixed: price above 20‑day SMA and 200‑day SMA, below 50‑day SMA, RSI 48.1, MACD bullish but low volume
- Macro environment unchanged: modest yield increases, no policy surprise, VIX down but still elevated

<details><summary><b>News</b> — score +0.00</summary>

- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IGV/)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  iShares Expanded Tech-Software Sector ETF (IGV) · 7.74% · -5.31% · -2.86% · -7.70% · -5.13% · 15.76% · 872.91%. Key Events.
- [iShares Expanded Tech-Software Sector ETF (IGV): Price, Holdings and Outlook](https://www.vtmarkets.com/discover/ishares-expanded-tech-software-etf-igv/)  
  <sub>VT Markets, 11 hours ago</sub>  
  The iShares Expanded Tech-Software Sector ETF (IGV) is one of the most widely used ways for retail investors to get exposure to enterprise and cybersecurity...
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXAHEIkXXrK9R7ZzPHtekCTwDqTzLSWPgC3pMVfTauqxA92XLCm8SzY1ddNcZuDeu7FtF3uVeSqnfUz60aEJMpyqvBxx3WN9qL1yUvsUUjoYNyCyjvYbSBAK6akAz&gsessionid=AvQFI0ctc666Kxhbi9Rc0O_RbZwdWxsC2uQVkOgXE7dCGpI3q84qQQ)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap, and volume on...
- [Anthropic's blockbuster IPO adds to OpenAI's $20B fundraising woes: report](https://www.google.com/goto?url=CAESswEBxCJF15o2xvKOUaxHv8cy170g3cqaONHkkCYQnJ7vYENVrhQdmCG8_6a6V8Qz47k1p1KUSHhBFCL-byfyrBO2YpPrUGNCu-i2L-yCtdx909DWAmOILWSh_kQaAG0K7am2f0zuF9MLQu6EYJB3--wKllhWMmrnlViKQpKMSpnJtBdnyx-l7FiuRheZrkgB_PdERa_OUiM0ToUeNORkEpbBBmK74CsUw8CXSIiGU09C6jNA6w&gsessionid=AvQFI0ctc666Kxhbi9Rc0O_RbZwdWxsC2uQVkOgXE7dCGpI3q84qQQ)  
  <sub>Invezz, 1 hour ago</sub>  
  OpenAI faces difficulties raising $20 billion as Anthropic's blockbuster IPO, mounting losses and infrastructure spending raise investor doubts.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 99.28 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 98.57 (+0.7%), 50d 104.41 (-4.9%), 200d 94.83 (+4.7%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD -2.196 vs signal -2.576 (histogram 0.380)
Returns: 1d +0.5% | 5d +4.2% | 1m -4.8% | 3m -6.5%
52-week range: 74.67 - 112.67 (now 64.8% of the way up)
Volatility: ATR(14) 3.13 (3.2% of price) | annualised 20d 35.7%
Volume: 0.13x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.45</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.45</summary>

```text
Rolled up from the 5 largest holdings, 42.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 12.50M | fund size: 1.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: no macro surprise, modest fundamentals, thin analyst coverage, and net outflow in fund flows offset by bullish technicals but without decisive volume break.

**Main reasons it gave:**
- Fund flows: -9.8% share count decline over past month (net outflow)
- Analyst coverage: 24.8% of fund, rating strong buy, price target +11.1% above current
- Macro: No policy or rate surprise; yields up modestly, VIX down but elevated
- Technical: Price above 20d, 50d, 200d SMAs; RSI 67.8; volume 0.11x 20d average (no heavy volume break)

<details><summary><b>News</b> — score +0.00</summary>

- [India ETF Eyes Best Monthly Inflow Since 2023 on AI Turmoil](https://www.bloomberg.com/news/articles/2026-11-30/india-etf-eyes-best-monthly-inflow-since-2023-on-ai-turmoil)  
  <sub>Bloomberg.com, 23 hours ago</sub>  
  Investors plowed cash into exchange-traded funds buying Indian stocks in November at the fastest clip in nearly three years as the artificial intelligence...
- [World Markets Watchlist: November 30, 2026](https://www.etftrends.com/china-insights-content-hub/world-markets-watchlist-november-30-2026/)  
  <sub>ETF Trends, 16 hours ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the U.S..
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXzKMyGo9mAmqEQ7u7okIVhQ9zgZJCBPr6mo70dtC8EZ1g9a9SnCh7oowCA793NeqtabQWn9W8NonHEcEYON7SHqvFXrkqPD1QXrmj97NV9i6EdBE6n5JoNw&gsessionid=F6P3smK-EnySL5ay6onhcdLqNzVapSXHkz1bdolzeaOyacyXIWj96g)  
  <sub>Coingecko, 1 hour ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 53.15 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 51.73 (+2.7%), 50d 48.94 (+8.6%), 200d 49.07 (+8.3%); 50d below 200d
Momentum: RSI(14) 67.8 | MACD 1.235 vs signal 1.184 (histogram 0.050)
Returns: 1d -0.5% | 5d +1.9% | 1m +11.4% | 3m +7.2%
52-week range: 45.42 - 54.56 (now 84.5% of the way up)
Volatility: ATR(14) 0.63 (1.2% of price) | annualised 20d 16.2%
Volume: 0.11x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 24.8% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.40 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.1% above the current prices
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
Share count change: 1 week: +0.4% (23.43M) over 7d | 1 month: -9.8% (-644.67M) over 31d
Shares outstanding: 111.05M | fund size: 5.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Given the lack of any macro data surprise, modestly bearish technical signals with low volume, a generic recession‑warning headline, and mixed fund‑flow activity, there is no clear catalyst to take a directional view on IYT. Analyst coverage is bullish but only covers about half of the fund, and the modestly attractive fundamentals do not outweigh the overall uncertainty, so a neutral stance is appropriate.

**Main reasons it gave:**
- Macro: no policy or data surprise; yields up modestly, curve normal
- Technical: price below 20‑day SMA and MACD negative, volume 0.05× 20‑day average
- News: article flags possible recession for sector ETFs
- Analyst coverage: 90.9% buy rating on top holdings, weighted price target +18.9%
- Fund flows: +5.9% net inflow over month but -4.6% outflow last week

<details><summary><b>News</b> — score -0.35</summary>

- [3 ETFs Flashing Recession Warning Signs Right Now](https://www.barchart.com/story/news/9062534/3-etfs-flashing-recession-warning-signs-right-now)  
  <sub>Barchart.com, 19 hours ago</sub>  
  While many ETFs look unattractive right now, these three speak loudly about a potential recession brewing.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.35</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 82.15 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 82.42 (-0.3%), 50d 81.06 (+1.4%), 200d 82.08 (+0.1%); 50d below 200d
Momentum: RSI(14) 51.1 | MACD 0.026 vs signal 0.091 (histogram -0.065)
Returns: 1d -0.4% | 5d +2.3% | 1m +0.7% | 3m -0.9%
52-week range: 72.18 - 90.01 (now 55.9% of the way up)
Volatility: ATR(14) 1.64 (2.0% of price) | annualised 20d 28.7%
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
Three-year record: +12.3% a year | beta to the market 1.24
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

<details><summary><b>What analysts and big funds say</b> — score +0.85</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.85</summary>

```text
Rolled up from the 5 largest holdings, 52.2% of the fund by weight
Ratings by weight: buy 90.9% | hold 9.1% | sell 0.0% (mean 1.87 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.9% above the current prices
Holdings read: UNP, UBER, CSX, UPS, NSC
Recent rating changes among them:
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
  - UBER: 2026-11-06 UBS: main, Buy -> Buy
  - CSX: 2026-10-27 Susquehanna: main, Positive -> Positive
  - UPS: 2026-10-28 UBS: main, Buy -> Buy
  - NSC: 2026-10-23 Citigroup: main, Neutral -> Neutral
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
Share count change: 1 week: -4.6% (-96.99M) over 7d | 1 month: +5.9% (110.53M) over 33d
Shares outstanding: 24.29M | fund size: 2.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; sector news and technicals are bearish, but fund flows and fundamentals are modestly supportive.

**Main reasons it gave:**
- Bank failure of $5.9B on Black Friday (negative sector news)
- ETF trading below 20‑day, 50‑day, and 200‑day SMAs (downtrend)
- Fund flows net +11.3% over the past month (inflow)
- Analyst coverage 100% hold with price target +16.4% (neutral rating)

<details><summary><b>News</b> — score +0.00</summary>

- [A $5.9 Billion Bank Failed on Black Friday, the Biggest U.S. Bank Failure Since 2024](https://247wallst.com/investing/2026/11/30/a-5-9-billion-bank-failed-on-black-friday-the-biggest-u-s-bank-failure-since-2024/)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Regulators closed a bank with $5.9 billion in assets on the evening of Friday, November 27, 2026. By the next morning, its branches carried the name of the...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 69.18 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 71.27 (-2.9%), 50d 70.92 (-2.5%), 200d 71.12 (-2.7%); 50d below 200d
Momentum: RSI(14) 40.1 | MACD -0.669 vs signal -0.430 (histogram -0.239)
Returns: 1d -0.4% | 5d -0.5% | 1m -3.9% | 3m -4.7%
52-week range: 62.62 - 77.93 (now 42.8% of the way up)
Volatility: ATR(14) 1.32 (1.9% of price) | annualised 20d 19.0%
Volume: 0.11x the 20-day average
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
Weighted price target: +16.4% above the current prices
Holdings read: GBCI, UCB, TXCP, OZK, EBC
Recent rating changes among them:
  - GBCI: 2026-10-26 Piper Sandler: main, Overweight -> Overweight
  - UCB: 2026-10-21 Stephens & Co.: main, Overweight -> Overweight
  - TXCP: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
  - OZK: 2026-10-30 Keefe, Bruyette & Woods: main, Market Perform -> Market Perform
  - EBC: 2026-11-03 Barclays: main, Equal-Weight -> Equal-Weight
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
Share count change: 1 week: -2.8% (-115.30M) over 7d | 1 month: +11.3% (401.09M) over 31d
Shares outstanding: 56.96M | fund size: 3.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; mixed signals with no material macro surprise or decisive technical break.

**Main reasons it gave:**
- US Treasury yields rose modestly across the curve (+0.06% to +0.08% weekly) with no macro surprise
- Analyst ratings: 100% buy on top 5 holdings (45.3% weight) with +17.5% price target
- Fund flows: -6.0% net outflow over the past month indicating bearish demand
- Technicals: price above 20‑day SMA (+0.5%) and 50‑day SMA (+0.1%) but below 200‑day SMA (-5.4%) with low volume (0.22× 20‑day avg)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 35.52 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 35.33 (+0.5%), 50d 35.49 (+0.1%), 200d 37.55 (-5.4%); 50d below 200d
Momentum: RSI(14) 53.7 | MACD -0.056 vs signal -0.079 (histogram 0.023)
Returns: 1d +0.2% | 5d +1.6% | 1m +3.8% | 3m -8.0%
52-week range: 33.69 - 40.63 (now 26.4% of the way up)
Volatility: ATR(14) 0.35 (1.0% of price) | annualised 20d 13.7%
Volume: 0.22x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 45.3% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.5% above the current prices
Holdings read: 1120.SR, 2222.SR, 1180.SR, 7010.SR, 1211.SR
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
Share count change: 1 week: +1.6% (9.19M) over 7d | 1 month: -6.0% (-36.14M) over 31d
Shares outstanding: 16.01M | fund size: 568.71M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 1 headline(s), none naming KSA)

### China (MCHI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed signals: strong analyst bullishness on top holdings (+69.3% price target) but limited coverage (32.6% weight) versus net outflows of -6.3% over the past month and weak technicals (price below 20‑, 50‑, and 200‑day SMAs, low volume). Fundamentals are modestly attractive (low P/E, P/B, 2.2% yield) but unchanged, and macro data show no surprise. Overall the evidence does not justify a directional tilt.

**Main reasons it gave:**
- Analyst view: 100% buy rating and +69.3% price target for top holdings (32.6% weight)
- Fund flows: share count down -6.3% over 1 month, indicating net outflows
- Technicals: price below 20‑day, 50‑day, and 200‑day SMAs; RSI 42.8; volume 0.06× 20‑day average
- Fundamentals: low P/E 11.09, P/B 1.27, dividend yield 2.2%

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 47.86 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 48.98 (-2.3%), 50d 50.32 (-4.9%), 200d 54.35 (-11.9%); 50d below 200d
Momentum: RSI(14) 42.8 | MACD -0.946 vs signal -0.936 (histogram -0.011)
Returns: 1d +0.2% | 5d +1.7% | 1m -2.5% | 3m -12.0%
52-week range: 46.02 - 64.26 (now 10.1% of the way up)
Volatility: ATR(14) 0.78 (1.6% of price) | annualised 20d 26.9%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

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
Rolled up from the 5 largest holdings, 32.6% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.39 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +69.3% above the current prices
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
Share count change: 1 week: -4.2% (-240.51M) over 7d | 1 month: -6.3% (-367.90M) over 31d
Shares outstanding: 114.61M | fund size: 5.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Mixed evidence across macro, technicals, flows, analyst view and fundamentals leads to a neutral stance.

**Main reasons it gave:**
- No macro surprise: yields up slightly, inflation 3.7% near target, Fed unchanged
- Technical mix: price below 20‑day SMA, MACD bullish crossover, low volume
- Fund flows mixed: net monthly inflow +12.7% (7.86 B) but weekly outflow -9% (‑6.92 B)
- Analyst view bullish (+48% price target) covering only 46.4% of fund
- High valuations (P/E 28.22, P/B 9.76) in a risk‑off macro environment

<details><summary><b>News</b> — score +0.00</summary>

- [VanEck Semiconductor ETF (SMH) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/SMH/)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  VanEck Semiconductor ETF (SMH) · 12.29% · -14.02% · -25.00% · 23.65% · 27.52% · 188.50% · 821.48%. Key Events. Baseline. Advanced Chart. Loading chart for...
- [VanEck Semiconductor ETF Just Had Its Worst Month of 2026. Here's Why I See It as the Best Buying Opportunity of the Year.](https://www.fool.com/investing/2026/11/30/vaneck-semiconductor-etf-just-had-its-worst-month-of-2026-here-s-why-i-see-it-as-the-best-buying-opportunity-of-the-year/)  
  <sub>The Motley Fool, 12 hours ago</sub>  
  The VanEck Semiconductor ETF just shed nearly a quarter of its value in a single month. Here's why patient investors might want to start scaling in,...
- [VanEck Semiconductor ETF falls 24% in November, hitting a 33% discount from its 52-week high.](https://www.google.com/goto?url=CAESnAEBxCJF13JtZ0lRyVBvYpZvtZAb19j_4JX8Bc5g6JOJMwXLOSdRJLHOZpTf_jwx6-qgEaW-b3FX7Ju_hPLvR6pz6P6QKORg6hfp0LJVbW55DUqxZt4wFNPZu675eR4t40GF9sZEl8tNWR-0UufTtcnA0Dao0RxoafGb3-LYwfs_5HQXlgzcFa2IO26B5v-bpGicMJxkN2axMZ0yMUo&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>Pluang, 12 hours ago</sub>  
  The VanEck Semiconductor ETF (SMH) dropped about 24% in November 2026, marking its worst monthly performance of the year and trading around 33% below its...
- [Nvidia’s Cost Warning Changes How 3 Funds With Semiconductor Exposure Look](https://www.google.com/goto?url=CAESpgEBxCJF15uYHn5ETeFs8R2h--uHrSKJish8anhsOEtLUUumEs7BciuWuOGnIoO3EWkC1iy6v9frwXTAQ0WEu4TVxfNYX7ioz0SzxvNIDkfql5EMB4gTMJ5Lu7rDBk3Mhg4pHQc-JewRfJXiXp9XH0lS16n-Gt27KvVkMGsrdeFDyBQxymOAhVAQM7i6ewM20_SpRIZqkvGdYUJc_Leo8CnCdHA-Up3_&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>Simply Wall St, 21 hours ago</sub>  
  Semiconductor funds can look almost identical on a screener. You see a ticker, a tech-flavoured name and it is easy to assume they all give you the same bet...
- [Chip Stocks Just Fell More Than 10% for a Second Straight Month, a First Since 2008](https://www.google.com/goto?url=CAESuAEBxCJF109jxPBiL2gEqRSnvTcmrWtcf6_h2FO1BspG0BtP5lwWS77-UCbBISxmT6vmNfV3qMDWMOjKY3ZRw7NNyTCf1iahJVfiodc3A-nfT2EB544Qp0OlQz6Vr2jsCg9QdBx-lHtWFGKl_OZzCQOZzbKvhjtxA-GPZ8suy1YJdh-hkvv4AOOfK384v9IUIXDfuAtcL5vkt_FHXg49g9VjdjG9ReGcJ1j-fQTTZRAMjDXnUke5qg9R&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>24/7 Wall St., 24 minutes ago</sub>  
  The PHLX Semiconductor Index, or SOX, closed at 9,438.71 on Monday, November 30, 2026, after rising 2.74% on the day. The index still ended November down...
- [SK Hynix Jumped 11% in Seoul. Roughly One-Fifth of This South Korea ETF Is Riding on the Stock](https://www.google.com/goto?url=CAESyAEBxCJF1zdux2YBVuNcQOwxArKsKHHcKsOmjb-NZD-KAbnjHFmdqjmJFmVfqF5AfTW-vjeLpW8lAyTyGNd9ICdaLOiX3Gr8dE0puHdQ03y_m6byglbZtLNMyyQBuI2Q3o-RNAVLlINMAB03G-AXeqKGN_P59upl0pIfBOo5qeHuG_R1V4vYQ8QMqq84-X9i8QHOuOELlENLIYAHCpieutu4os-qZmoPE2b8wZ4UYQAlWYIPI1hBo95UEGCq_7RYDz7fXPrbm5nKIw&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>24/7 Wall St., 21 hours ago</sub>  
  A government rescue fund and an AI memory bet sent Korean stocks soaring, but a popular country ETF may hand your retirement account far more exposure to...
- [SMH Holdings 2026: VanEck Semiconductor ETF Top 25 Holdings and Weights](https://www.google.com/goto?url=CAESkwEBxCJF1ykRk1DTXqYxMmN6jqbMrFF77wpT7dZUtjkOTU331bR771Db5rFxIZ4pfDHcDVGZ7sIFamLM_22Jmbvr3X62jrA8TRgIECaxrv1DXMjPwn0xcthcXHkrljUGhEdUP-4ntdtvpSPSqDzO65tkuVuLjKJdtgQDNvXyBDg313XTsvLPnOOGDYDn-zOZwz4zQJI&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>MEXC, 7 hours ago</sub>  
  The VanEck Semiconductor ETF (SMH) holds 25 semiconductor stocks plus a small cash line, chosen and weighted by the MVIS US Listed Semiconductor 25 Index.
- [VanEck Semiconductor ETF Rebound Stays Below 50-Day Average](https://www.google.com/goto?url=CAESaQHEIkXXJQtvi9tQUHZ8e5eJu5TS_JRLxUg7KSbNc0gswk_fApJkXJYDJFeLiGwLoqbhhoi23mY6H_RoiyHrLyeXlEt6XcHkLjYKTQWf9RsHdt-eX6jNkXpjkOGuMBNjA_KONgRPSLt6jw&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>www.tokenpost.com, 6 hours ago</sub>  
  SMH rose 0.78% to $453.14 on Dec. 1, but volume was 0.70 times its five-day average and the fund remained below several longer-term trend measures.
- [VanEck Semiconductor ETF (SMH) Price Prediction: Momentum Firms Up, but the 50-Day Overhang Still Defines the Trade](https://www.google.com/goto?url=CAESkgEBxCJF10iyGFh-Z8xUDG96zN7nfVVMb_xXvNb7b8LucDeT0H2kVO3Ws0zHLAx7Y5mUD1HObfhyVXNGa2itCZTSpixwCryy4gr87RRdxU9m8vuSg3XZ5NGFWNeeNCB55iNpi8qelGlmAtrb6atgGGQs5BMpC-Lgzp-38fOtNvW63jVBwpq2lJvWwkDpA884n5296g&gsessionid=KdZvGPg88xku6OOvnJTzCbspFeDEVNL4y0723F-fQ3LoXiIKWI1GmA)  
  <sub>Blockchain News, 6 hours ago</sub>  
  VanEck Semiconductor ETF (SMH) is trading at $453.14, just above its 20-day moving average of $451.25 and slightly above the pivot at $452.48, after a 0.78%...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 460.65 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 464.47 (-0.8%), 50d 533.52 (-13.7%), 200d 526.26 (-12.5%); 50d above 200d
Momentum: RSI(14) 45.8 | MACD -25.445 vs signal -27.887 (histogram 2.443)
Returns: 1d +2.5% | 5d +0.1% | 1m -11.8% | 3m -15.5%
52-week range: 339.24 - 668.91 (now 36.8% of the way up)
Volatility: ATR(14) 27.22 (5.9% of price) | annualised 20d 93.6%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.20</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 46.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +48.1% above the current prices
Holdings read: NVDA, TSM, TXN, AVGO, AMD
Recent rating changes among them:
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - TSM: 2026-11-04 Bernstein: main, Outperform -> Outperform
  - TXN: 2026-10-22 Jefferies: main, Hold -> Hold
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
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
Share count change: 1 week: -9.0% (-6.92B) over 7d | 1 month: +12.7% (7.86B) over 33d
Shares outstanding: 151.27M | fund size: 69.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Overall neutral as no macro surprise, no decisive technical break, flat fund flows, mixed fundamentals, and analyst view bullish but limited coverage.

**Main reasons it gave:**
- Analyst coverage: 100% buy rating with +34.9% price target (44.9% of fund weight)
- Fund flows flat: 0% change in share count over week and month
- Technicals: price below 20‑day, 50‑day, 200‑day SMAs, RSI 41.4, low volume, no decisive break
- Macro: no surprise in US yields, dollar, or VIX this week

<details><summary><b>News</b> — score +0.00</summary>

- [iShares MSCI Turkey ETF (TUR)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0ee162daf64ee49b982c1f424d1635&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fTUR%2fseasonality%2f&c=869825512356193432&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 29.89 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 30.80 (-3.0%), 50d 32.33 (-7.5%), 200d 37.99 (-21.3%); 50d below 200d
Momentum: RSI(14) 41.4 | MACD -0.814 vs signal -0.777 (histogram -0.038)
Returns: 1d +1.9% | 5d -0.4% | 1m +1.2% | 3m -24.9%
52-week range: 29.08 - 43.74 (now 5.5% of the way up)
Volatility: ATR(14) 0.64 (2.1% of price) | annualised 20d 33.7%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.20</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.20</summary>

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
Rolled up from the 5 largest holdings, 44.9% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.54 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +34.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 15.65M | fund size: 467.78M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall: bullish analyst view offset by modestly bearish fundamentals and mixed fund flows.

**Main reasons it gave:**
- Analyst coverage shows 100% buy rating with +17.1% price target
- Weekly share outflow of -3.8% (‑2.70B) suggests slight negative sentiment
- Technical indicators: price below 20‑day and 200‑day SMA, MACD histogram negative
- Rising Treasury yields (10‑yr at 5.00% up 0.08) pressure REIT valuations

<details><summary><b>News</b> — score +0.00</summary>

- [Moving Averages of the Ivy Portfolio and S&P 500: November 2026](https://www.advisorperspectives.com/dshort/updates/2026/11/30/moving-averages-of-the-ivy-portfolio-and-s-p-500-november-2026)  
  <sub>Advisor Perspectives, 11 hours ago</sub>  
  Valid until the market close on December 31, 2026 This article provides an update on the monthly moving averages we track for the S&P 500 and the Ivy...
- [Ten best-performing real estate stocks over the past month (VNQ:NYSEARCA)](https://seekingalpha.com/news/4677380-ten-best-performing-real-estate-stocks-over-the-past-month)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Jones Lang LaSalle leads real estate stocks with a 25.44% one-month gain; Janus Living gains 22.99% and American Healthcare REIT 18.10%.
- [Real Estate Stocks Defy November’s Global Market Sell-Off as Most Assets Fall](https://www.google.com/goto?url=CAESsgEBxCJF18a-8r0GMW_a_nuORGvypJeSUu8P6tS4hC0PM1CoMyGssQ6B7PsFITk9XAJC5CsBXWTRV3FFO5FFp7k2pnhlpA5xbmUq34PTeTD0qCkOzCTJyBgV2kH5RXFb6ST0QJNjtFQG5xuRMtpqWmv7HXmjfUnPhazLOJG3n0zJZUbwlcX3qKaa8OjltIUKq3vbZQQ5VoCqYeuPZ2nrX30RKd_qcM_EWOwHtMj_9AfZQoLh&gsessionid=JWp_E7hHrsM_RNhqY19l4zm4_BO2U8vwj8zfI9Qx9rLFCDsGczdEmA)  
  <sub>Investing.com UK, 1 hour ago</sub>  
  Market Analysis by James Picerno covering: Gold Spot US Dollar, iShares S&P GSCI Commodity-Indexed Trust, Vanguard Morningstar Total Stock Market ETF,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 94.79 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 95.60 (-0.8%), 50d 93.05 (+1.9%), 200d 95.04 (-0.3%); 50d below 200d
Momentum: RSI(14) 50.6 | MACD 0.337 vs signal 0.479 (histogram -0.142)
Returns: 1d -0.4% | 5d +1.2% | 1m +0.9% | 3m -1.6%
52-week range: 87.00 - 100.95 (now 55.9% of the way up)
Volatility: ATR(14) 1.41 (1.5% of price) | annualised 20d 19.5%
Volume: 0.17x the 20-day average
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
Three-year record: +10.6% a year | beta to the market 0.92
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 40.2% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.1% above the current prices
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
Share count change: 1 week: -3.8% (-2.70B) over 7d | 1 month: +0.4% (289.79M) over 33d
Shares outstanding: 722.10M | fund size: 68.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall; modest bullish analyst view offset by recent weekly outflows and low‑volume technicals, with no macro surprise.

**Main reasons it gave:**
- Analyst coverage of top holdings shows 75% buy rating and a modest +3.8% price target (thin coverage)
- Weekly fund outflows of -11.4% indicate bearish investor demand
- Technicals show price above 20‑day, 50‑day, 200‑day SMAs with positive momentum but low volume, suggesting weak conviction
- Macro data (yields, inflation, VIX) show no surprise, providing a neutral backdrop

<details><summary><b>News</b> — score +0.00</summary>

- [Protara Therapeutics (TARA) reports STARBORN-1 interim data](https://mugglehead.com/protara-therapeutics-tara-002-starborn-1-lymphatic-malformations-interim/)  
  <sub>Mugglehead Investment Magazine, 22 hours ago</sub>  
  Protara Therapeutics says 14 of 14 evaluable patients reached clinical success on TARA-002 and expects to start a rolling BLA in the second half of 2027.
- [Zenas BioPharma (ZBIO) lupus trial misses primary endpoint](https://mugglehead.com/zenas-biopharma-obexelimab-sunstone-lupus-phase-2-topline/)  
  <sub>Mugglehead Investment Magazine, 22 hours ago</sub>  
  Zenas BioPharma's 190-patient SunStone trial of obexelimab missed BICLA at week 24; its IgG4-RD FDA target date is May 27, 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 160.58 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 152.26 (+5.5%), 50d 152.73 (+5.1%), 200d 144.41 (+11.2%); 50d above 200d
Momentum: RSI(14) 60.2 | MACD 1.162 vs signal -0.376 (histogram 1.538)
Returns: 1d +0.2% | 5d +9.1% | 1m +2.9% | 3m -1.7%
52-week range: 118.46 - 169.55 (now 82.4% of the way up)
Volatility: ATR(14) 5.00 (3.1% of price) | annualised 20d 47.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.00</summary>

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
Rolled up from the 5 largest holdings, 9.5% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 75.0% | hold 25.0% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +3.8% above the current prices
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
Share count change: 1 week: -11.4% (-1.43B) over 7d | 1 month: +5.1% (534.24M) over 31d
Shares outstanding: 68.96M | fund size: 11.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> The fund shows modest bullish signals from analyst coverage (100% buy on 18.9% of holdings, price target +8.9%) and net inflows (+10.5% over the month), but technicals are mixed (price above short‑term SMAs but below the 200‑day SMA) and macro conditions (inflation 3.7% and modest yield rises) do not present a clear catalyst. Overall the balance points to a neutral stance.

**Main reasons it gave:**
- Fund flows net +10.5% over month indicating inflows
- Analyst view: 100% buy on 18.9% coverage, price target +8.9% above current
- Technicals: price above 20‑day (+0.5%) and 50‑day (+3.6%) SMAs but below 200‑day SMA (-1.2%)
- Macro: inflation 3.7% and Treasury yields up (10‑yr +0.08% week‑over‑week)

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 102.60 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 102.06 (+0.5%), 50d 99.06 (+3.6%), 200d 103.87 (-1.2%); 50d below 200d
Momentum: RSI(14) 53.5 | MACD 0.712 vs signal 0.598 (histogram 0.114)
Returns: 1d -0.1% | 5d +2.9% | 1m +1.6% | 3m +2.0%
52-week range: 92.84 - 121.36 (now 34.2% of the way up)
Volatility: ATR(14) 2.80 (2.7% of price) | annualised 20d 38.6%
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

<details><summary><b>What analysts and big funds say</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.30</summary>

```text
Rolled up from the 5 largest holdings, 18.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.69 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.9% above the current prices
Holdings read: ALLE, SN, MAS, W, CVCO
Recent rating changes among them:
  - ALLE: 2026-11-03 Morgan Stanley: main, Equal-Weight -> Equal-Weight
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - MAS: 2026-11-05 Argus Research: main, Buy -> Buy
  - W: 2026-11-12 Argus Research: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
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
Share count change: 1 week: -7.6% (-131.65M) over 7d | 1 month: +10.5% (152.12M) over 31d
Shares outstanding: 15.61M | fund size: 1.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technical indicators mixed with no decisive break, flat fund flows, analyst view bullish but not enough to shift overall view.

**Main reasons it gave:**
- US Treasury yields rose modestly, no rate surprise
- Technical: price above SMAs but 50‑day SMA below 200‑day SMA, low volume
- Fund flows flat, share count unchanged
- Analyst coverage 100% buy with +11.2% price target, but not enough to shift overall view

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/XLB/)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  State Street Materials Select Sector SPDR ETF (XLB) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to...
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLY/)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  State Street Consumer Discretionary Select Sector SPDR ETF (XLY) · 6.96% · 4.26% · -0.48% · 0.74% · 1.74% · 17.68% · 850.44%. Key events. Baseline. Advanced...
- [Record Holiday Sales Could Boost This Retail ETF](https://www.google.com/goto?url=CAESmwEBxCJF19NlkpTd-Fcu4DvMkZeRuvO2JZiOnyTKU3oaXFexFifajxgSLfbVAbX0fKsQwCCI7QhnRh4GdQ8Qx7772KluXRYrb0Ut0elQUZxQ3WWXrKPlwOB-yZsHmxjDF0smtzrAtvDSOt_l4CI9J7SdhVadbGfIMtaq-_NQUcNdAr69v3RAuNZYujEaCobYfOncGCalZvqIyCpNfQ&gsessionid=YCkmHHeeVimTOMWrERQVRj6ctyhGsPfSFZv7ncT51EAJM-XwwzFRZA)  
  <sub>ETF Database, 24 hours ago</sub>  
  Investors looking to take advantage of the sky-high holiday shopping season may want to consider doing so through a targeted sector fund.
- [11/30/2026 ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESvQEBxCJF14mw0TmLE4175gpB0RSCZR-r8yWlS1Vvc8Zt2Hgz7QzqosRsjg7JiVS_T_QR61eluEVwM1Nf95vhhA3P0q071cM66x4bIehwGTIyl_-1sN_GZJGgRe17yCtRuv7TlHCbcpMsQyFesPZMdFyaR1utHPxn5VcWwcBvfqENhTkDvKlznQNBWLG4VM4wwOrIkSFK0S_jbm5HDDCTmKXvjrhuoBpJ71qgZIQDYOitnf_sysh85LOjQqbm6aY&gsessionid=YCkmHHeeVimTOMWrERQVRj6ctyhGsPfSFZv7ncT51EAJM-XwwzFRZA)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Applovin Corp Cl A (APP-Q) from The Globe and Mail including charting and trades.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF1x1GNAOjvpReoggWZsuKbhvaEVvRrL18nEEvMeBUFPgSGs3Tuj4J043tTUqfbgkCXNlVblkgAWLzIp1oGYxHCBzCW4Van5fpKc_Y63h6OQiKiHaqkmkY7NaSK8EALBD4jt-Eml76k-U4t4XR4_I-9VShKB_PS1i5z-H2VTKbqaM2sDet&gsessionid=YCkmHHeeVimTOMWrERQVRj6ctyhGsPfSFZv7ncT51EAJM-XwwzFRZA)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  US equity markets staged a strong recovery following the previous week's sharp selloff, with gains across most major ETFs and sector benchmarks.
- [(XLB) Financial Trading Report (XLB:CA)](https://www.google.com/goto?url=CAESkgEBxCJF10yHwHOH5MvRC5j8eMrOhg-Gmmkmn2Yjs6qCVoGxYNNqiriCllakn7OTsoqPdL_Hu200esadlRwKFcC3USwi5ikMH1Ju34TdIm2UkJgNEFrfuZ1Ll26r0tZMnHBT1HDThC2eboK2s5h9R0UDeXJzf97jZNyWDt04__Hs_6ixJbje6liK9SOby8GYulbW2Q&gsessionid=YCkmHHeeVimTOMWrERQVRj6ctyhGsPfSFZv7ncT51EAJM-XwwzFRZA)  
  <sub>Stock Traders Daily, 15 hours ago</sub>  
  Financial Trading Report for iShares Core Canadian Long Term Bond Index ETF (XLB) with Buy and Sell Indicators.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 51.77 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 51.59 (+0.4%), 50d 50.89 (+1.7%), 200d 51.19 (+1.1%); 50d below 200d
Momentum: RSI(14) 53.0 | MACD -0.066 vs signal -0.107 (histogram 0.041)
Returns: 1d -0.1% | 5d +3.7% | 1m -1.8% | 3m -0.6%
52-week range: 43.39 - 53.90 (now 79.7% of the way up)
Volatility: ATR(14) 0.99 (1.9% of price) | annualised 20d 27.3%
Volume: 0.11x the 20-day average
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
Three-year record: +10.9% a year | beta to the market 0.76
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 34.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 71.92M | fund size: 3.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst view: 100% buy rating with +12.8% price target (59% weight) – bullish
- Energy inventories: crude and refined product builds (bearish)
- EIA price outlook: WTI forecast down 11% over six months – bearish
- Technicals: price above 20‑day and 200‑day SMA but below 50‑day SMA – mixed
- Fund flows: flat share count – neutral

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Energy Select Sector SPDR ETF (XLE)](https://ca.finance.yahoo.com/quote/XLE/options/?date=1795996800&straddle=false&type=all)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  View the basic XLE option chain and compare options of State Street Energy Select Sector SPDR ETF on Yahoo Finance.
- [Oil’s $100 War Premium Is Fading. What are Investors Doing With USO and XLE?](https://www.benzinga.com/etfs/sector-etfs/26/11/63710509/oils-100-war-premium-is-fading-what-are-investors-doing-with-uso-and-xle)  
  <sub>Benzinga, 22 hours ago</sub>  
  Oil prices are plunging despite the U.S.-Iran conflict. Here's how investors are positioning in USO and XLE ETFs as supply glut fears mount.
- [Oil Prices Jump And Energy Stocks Follow Suit](https://www.google.com/goto?url=CAEShgEBxCJF1-2NiS1RPrrytR3pKBSqHXnjhYdl40EyTiGCOMeTe074YyOAzrA1WHCtSbaG7H63xQrb1q3LrDPpoPBj7gmnzBSpJJ_YF9O-DkUevTcmszrWiBlIm8WPfjrxoD8tq7Vll4-3GK5dpk5N-hvVHvc8H6ERovAnaDg03HDAVjdr4m0JhQ&gsessionid=1R6ueqCC5oqQgwxBZimvxo33v27z-IO3UrvI8VJnVslfeeekZTdOHg)  
  <sub>Finimize, 45 minutes ago</sub>  
  WTI climbed to $85.15 a barrel and Brent to $93.65, while Reuters flagged a delay at Exxon and QatarEnergy's Golden Pass LNG project.
- [Ten worst-performing energy stocks in November as CVR Energy leads losses (XLE:NYSEARCA)](https://www.google.com/goto?url=CAESvwEBxCJF1-wtLBfidFE1GpXQl4tVJ9m_FK93TXiI-v84rzM3b3n-MvhnmmGVXvjfK2KewpUOquQc2x5yUxaHui0Vi3FNvGohLd5tGbwrto4KUoZ37X0RxA9PQprOv4HMSk5mc3XDbdkw3Qg5D4fJnC0ftsPV7SRORWsSXdPObWwmxOBGsv56aGdHCjU4pRM3f5NWzh1MgAj1mVTXZ_QJ8tW1ugT7J7tNpQoi2HpCEdWlZ_C8DUmSYg9C0gXvfxQmLg&gsessionid=1R6ueqCC5oqQgwxBZimvxo33v27z-IO3UrvI8VJnVslfeeekZTdOHg)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  As November 2026 ends, the broader stock market has come under pressure, with the S&P 500 declining 3.7% over the past month amid shifting macroeconomic...
- [11/30/2026 ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESvQEBxCJF10-uJNQXK9L9EowPobgi0wlR7FY_ta6Jc5v9m2-nEH7j8140kBTqTW8pLvyPySaCqadLk7VYE_7zEgtWFqgWZkQelOYqexbcbJFtKpBN16TRXGHFM8l-8y-RjaEexGKfxJ0qJ696UY31Le5qpLbkXGA5CiyYHD-2-wz203kfMGtrdjB1uxLsAjE28NUBk8yePPTjiIsWdxRYCXAXqB-TMzduMML-RSxTG0SaB8WHNMEaxmF0al9lBYA&gsessionid=1R6ueqCC5oqQgwxBZimvxo33v27z-IO3UrvI8VJnVslfeeekZTdOHg)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Detailed price information for Applovin Corp Cl A (APP-Q) from The Globe and Mail including charting and trades.
- [AMLP: A Compelling Income Play Now Yielding Over 8% (NYSEARCA:AMLP)](https://www.google.com/goto?url=CAESngEBxCJF1ww0B_MhExBNTa8ogJMTawVqqzALkZvZzQDGW5q1wlosP5_c6nUgq8LuZm8__bCC-qNmuYavv89l1fvVwTT1T8lQuxwxWh8YHi-YVQN7QVl2d8EpyEsvswyEgRldqCyNL6tsQjuZ3NfD5xKWz42VnTegTLv-SrYmRDRg8NwyEqwhpVciDm4i3SkcpJmfRiQe6BfaBOlX0GrezA&gsessionid=1R6ueqCC5oqQgwxBZimvxo33v27z-IO3UrvI8VJnVslfeeekZTdOHg)  
  <sub>Seeking Alpha, 21 hours ago</sub>  
  Analyst rates Alerian MLP ETF a cautious Buy: its 8.35% yield and sub-9x EV/EBITDA offer income, while taxes and fees limit upside.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 63.25 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 62.42 (+1.3%), 50d 64.35 (-1.7%), 200d 59.96 (+5.5%); 50d above 200d
Momentum: RSI(14) 50.4 | MACD -0.973 vs signal -1.062 (histogram 0.088)
Returns: 1d +1.7% | 5d +5.6% | 1m -9.7% | 3m -2.3%
52-week range: 43.81 - 70.02 (now 74.2% of the way up)
Volatility: ATR(14) 1.47 (2.3% of price) | annualised 20d 28.4%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.60</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.60</summary>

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

<details><summary><b>Does this company beat its own forecasts</b> — score -0.60</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.60</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.60</summary>

```text
US inventories, week ending 2026-11-20 (published the following Wednesday)
  Crude oil: 418.9 million barrels, +1.1 on the week (a build), 29% percentile over 52 weeks
  Petrol: 217.7 million barrels, +1.7 on the week (a build), 58% percentile over 52 weeks
  Diesel: 105.6 million barrels, +0.7 on the week (a build), 38% percentile over 52 weeks
  Natural gas: 3,858.0 billion cubic feet, -24.0 on the week (a draw), 94% percentile over 52 weeks -- high for the time of year
A build is more supply than demand and a draw is the reverse, so a build reads bearish and a draw bullish -- as a rule of thumb, not a law. Weigh the change and how unusual the level is above the level itself, and remember the market has already seen this number.
```

</details>

<details><summary><b>How the crop is growing</b> — score -0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 59.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 186.42M | fund size: 11.79B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Analyst coverage of top holdings 70.7% buy, mean rating 1.99 (bullish)
- Fund flows flat over past week (neutral)
- Technical indicators mixed: price above 50‑day SMA but MACD histogram negative, RSI 53 (neutral)
- Macro yields up modestly, no policy surprise; VIX down but still elevated (neutral)
- Fundamentals moderate: P/E 15.3, yield 1.5%, three‑year return +19.3% per year (slightly bullish)

<details><summary><b>News</b> — score +0.00</summary>

- [OCC head asks Congress to take three actions to aid in supervising financial institutions (XLF:NYSEARCA)](https://seekingalpha.com/news/4677882-occ-head-asks-congress-to-take-three-actions-to-aid-in-supervising-financial-institutions?source=generic_rss)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  OCC chief Jonathan Gould will ask Congress to clarify enforcement powers, affirm oversight of bank service providers and pass the FIRM Act.
- [11/30/2026 ValuEngine Weekly Market Commentary](https://www.theglobeandmail.com/investing/markets/stocks/APP/pressreleases/9067824/11302026-valuengine-weekly-market-commentary/)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Detailed price information for Applovin Corp Cl A (APP-Q) from The Globe and Mail including charting and trades.
- [JPMorgan’s Security Push Kept Financials In A Tight Range](https://www.google.com/goto?url=CAESkAEBxCJF12SAxY1E9aUJK8-4AOFyNlieFxJL1FE-n_UEQTQPmLkQ_UaxefjHDTh6b2YnggaevWe4hqXXnXXWYeD97sjtg_kTPQs2cSaj8GMTg2_8jKwtm7TC70LG8pe9ieaPxvq1pFsh_Tyaft6KxCEMh8Nqc4AswKIg3BaBAPd6zTujyjgbFnveCGYtIusXCG0&gsessionid=9Nsy5C04sKyYaKUrd1wJJ2hMBjGW4vhP4kXu_nN79rkxxQRm5Q2Dww)  
  <sub>Finimize, 18 hours ago</sub>  
  JPMorgan has put $10 billion into UK defense financing while US financial and real estate ETFs dipped and bitcoin slid 3.3%.
- [Billionaire Investor Made Unum a Top Bet Right Before Its Disability-Claims Shock](https://www.google.com/goto?url=CAESxwEBxCJF1ywtQM9QDjjpDwEnXGUteQsRMWk7n8mNdnkWMkBy4q6xg1Ut9uoHXQwT3po4c3MwEwCXWIrjuG6zxdBBt35gtrfp8L-Xt8HBoNO54eaNIHaqTXUy7xZN0o7Lg7Q7gIZjsKOMrf24GApWB7jtkEVMt9oUSIX9b4xtXvqFowLg9lPBUGelf-Tk5SPRcs24mC89EsFHLn-rq-BNidx6kN85x5Z483t6KHfwMlAGBOTLMGyQu2OOYtdnvu2vw8Go_sfY9EhN&gsessionid=9Nsy5C04sKyYaKUrd1wJJ2hMBjGW4vhP4kXu_nN79rkxxQRm5Q2Dww)  
  <sub>Benzinga, 22 hours ago</sub>  
  Billionaire Daniel Loeb's Third Point acquired 5 million Unum shares worth $438.7 million in the third quarter, making it the fund's second-largest holding.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAEShwEBxCJF12MW5iTRMQplsUlf0VfoGE02XlHzpEYeumWIYB7k3gEXz-_QYbVr76po6tx9XW7fGHiB6ELk6J9IeeGjNI1Gh4jerL8Ot_QyLz1Q6TRreAvDnBE1IXeiGZutPbLnw10zw58UZ_sW3mHRkaq-5f7SD4wDPjNL-u7Kzf9dXJU_fMZ4zdk&gsessionid=9Nsy5C04sKyYaKUrd1wJJ2hMBjGW4vhP4kXu_nN79rkxxQRm5Q2Dww)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  US equity markets staged a strong recovery following the previous week's sharp selloff, with gains across most major ETFs and sector benchmarks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 57.16 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 57.21 (-0.1%), 50d 55.91 (+2.2%), 200d 54.12 (+5.6%); 50d above 200d
Momentum: RSI(14) 53.0 | MACD 0.049 vs signal 0.121 (histogram -0.072)
Returns: 1d +0.5% | 5d +2.7% | 1m +1.2% | 3m -0.1%
52-week range: 47.81 - 59.20 (now 82.1% of the way up)
Volatility: ATR(14) 0.94 (1.6% of price) | annualised 20d 24.0%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.30</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.30</summary>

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
Rolled up from the 5 largest holdings, 43.3% of the fund by weight
Ratings by weight: buy 70.7% | hold 29.3% | sell 0.0% (mean 1.99 on a 1=strong buy to 5=strong sell scale)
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 883.44M | fund size: 50.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no policy or data surprise, technicals show modest short‑term upside but remain below long‑term trend and volume is low, fund flows are flat, and analyst coverage is thin despite a strong buy rating.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve (+0.06 to +0.09) with no policy surprise
- Technicals: price above 20‑day SMA (+1.4%) but below 200‑day SMA, RSI 53.7 (neutral), volume 0.07× 20‑day average
- Fund flows flat over the past month (0% net creation/redemption)
- Analyst coverage thin (24% of fund) despite 100% buy rating for top holdings

<details><summary><b>News</b> — score +0.00</summary>

- [10 industrials stocks that suffered the biggest losses in November 2026 (XLI:NYSEARCA)](https://seekingalpha.com/news/4677843-10-industrials-stocks-that-suffered-the-biggest-losses-in-november-2026?source=feed_tag_us)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  Ten Industrials stocks lost 19.25% to 46.05% in November 2026, led by Icahn Enterprises with a 46.05% decline.
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLY/)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Find the latest State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock quote, history, news and other vital information to help you with...
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF1ylRSSaBVTQAiwskGiLkMHR5G3fgoCwDUbJtxJD-cTxWbkNb93xCRowa-A0e4mNybE0H1SyJnRkdaBdQPXgAo1MA4M6-qQXgtqvXv-NUnO8mDMimFAO_Ewb4lQ2yp8GI1LChHveg731uSHVAltalKw_VSw-ciB2rzBe33iFLV43T9eWp&gsessionid=IcSZ5KvAnZbooz03_RlkHnPKoJ61y_u9mu6bL86BKtbEvhuz9Wf4Hw)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  US equity markets staged a strong recovery following the previous week's sharp selloff, with gains across most major ETFs and sector benchmarks.
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXX5wDduqWl-IQtdS4mOdN8V7dcxeqJce788E5l_QyveVya9_H8sfOJu0DmhX7h_RnC45Gg21ahqFXOyKQkv12ygNc8wlVfDtpLkMXiqxNxUJunE_u4a5SIs2C8m7oD_w&gsessionid=IcSZ5KvAnZbooz03_RlkHnPKoJ61y_u9mu6bL86BKtbEvhuz9Wf4Hw)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [Black Friday Record Meets Record VOO, QQQ Inflows - Vanguard S&P 500 ETF (ARCA:VOO)](https://www.google.com/goto?url=CAESuwEBxCJF18t22EyXqI4pmgpX0wYgjGNSr43ppNK9_v4JVTuJkbNMGihtCrsnngeCrWO_SGt7aWn8S97k8fTq1PapiWsWZmrZzDTtxrs-uWGKwvF_Df5rb3kR4z-Tg2j9EcQCvmRPpwH90GCTZvOeK2WAJz4-Cv0S3yn_8FjaMZQYK6LBOpSFBCaGvijaueCt2TvdskoOLVw7jtlYg608ubL_guR_g2GWvXQj37VW4Taxie4hyG7QqvMu6Ocg&gsessionid=IcSZ5KvAnZbooz03_RlkHnPKoJ61y_u9mu6bL86BKtbEvhuz9Wf4Hw)  
  <sub>Benzinga, 22 hours ago</sub>  
  Black Friday online sales hit a record $13.1 billion as investors poured a record $45 billion into VOO in November, treating the stock selloff like a sale.
- [Growth Leads Sectors In Monday Trading As Defensives Trail](https://www.google.com/goto?url=CAESrwEBxCJF1wErpDuRfGHHri4WRuCDVm4cccdpvr2t2Usi22TAFWxTGWG6dxQImkXzxBkm1GkMAWqrdzdH_vJ7Q6DsmT-Pq7ZhQJ_kWRGBuQtZca4Iryg9ed-N56ASMUW4csQgjqqNbe3U_grRcSx06E3oRI7OgGOV2yIO_5LgDxSlhg9r7W8Dj4KOK7ofSjkB-ey-wqa7A471t2nfRR6dDxFHZZuvQ2vmcMw1rPMfGLyO&gsessionid=IcSZ5KvAnZbooz03_RlkHnPKoJ61y_u9mu6bL86BKtbEvhuz9Wf4Hw)  
  <sub>Benzinga, 23 hours ago</sub>  
  Four sectors are higher and seven are lower in Monday's regular session, with growth sectors holding two of the top three positions.
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXKaAcfhWnenYEyiqMS7J7DczBsVg797ntDVgc3BecudI6trcnr4NtwETeGlQoCmZtbAGQs6QFDzreb11i5fFxZro40qxtQH_ZiH5RWRI-ug9VKPRUd94aI8rbxG5nFQ&gsessionid=IcSZ5KvAnZbooz03_RlkHnPKoJ61y_u9mu6bL86BKtbEvhuz9Wf4Hw)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...
- [Dallas Fed Manufacturing: Improved Business Conditions In November](https://www.google.com/goto?url=CAESpgEBxCJF11i5CHkcKdFYkcWmCXMigS55a7koce1KuaaoAq1L7lETFb6jZvWAJ1QVmlyyIVAztycnVPDjgoIV-2H73IxgDtDmf8jTI1sP4MWD2B9lDD4zEUhXxCd7F3P4yEiU-2jmQBWv1dXJ9H9UY4gsSgv4vbCJAqEpT-uzCMRB17OCCv6_f9Ajcaxwc1IghXWSdYWGtQzylmXIQp2H_FV7Bo-72wm4&gsessionid=IcSZ5KvAnZbooz03_RlkHnPKoJ61y_u9mu6bL86BKtbEvhuz9Wf4Hw)  
  <sub>Seeking Alpha, 12 hours ago</sub>  
  The general business activity index fell 6.6 points to 6.8, indicating improved business conditions perceptions albeit to a lesser extent.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 167.93 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 165.65 (+1.4%), 50d 167.35 (+0.3%), 200d 173.05 (-3.0%); 50d below 200d
Momentum: RSI(14) 53.7 | MACD -0.886 vs signal -1.300 (histogram 0.414)
Returns: 1d +0.6% | 5d +3.4% | 1m +0.3% | 3m -2.8%
52-week range: 151.44 - 186.51 (now 47.0% of the way up)
Volatility: ATR(14) 3.43 (2.0% of price) | annualised 20d 31.2%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.10</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.10</summary>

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
Rolled up from the 5 largest holdings, 24.0% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 136.63M | fund size: 22.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall – no macro surprise, technicals lack a decisive break, and fund flows are mixed. Analyst coverage is bullish but not enough to outweigh the neutral macro/technical backdrop.

**Main reasons it gave:**
- Treasury yields rose modestly across the curve, no policy surprise
- XLK price below 20‑day and 50‑day SMAs, low volume, MACD only modestly positive
- Fund flows mixed: +10.4% net inflow over 1 month, -6.9% outflow over 1 week
- Analyst coverage 100% buy with +31% price target, but NVDA rating downgraded to hold

<details><summary><b>News</b> — score +0.00</summary>

- [Why Is Palo Alto Networks Stock Surging on Monday?](https://www.benzinga.com/trading-ideas/movers/26/11/63720250/why-is-palo-alto-networks-stock-surging-on-monday-2)  
  <sub>Benzinga, 20 hours ago</sub>  
  Palo Alto Networks Inc. (NASDAQ: PANW) stock rises roughly 7% on Monday amid broader tech gains, AI platform interest, and a recovery from last week's...
- [Black Friday Record Meets Record VOO, QQQ Inflows - Vanguard S&P 500 ETF (ARCA:VOO)](https://www.benzinga.com/etfs/broad-u-s-equity-etfs/26/11/63713220/black-friday-record-wall-street-shopping-voo-qqq-xlk-inflows)  
  <sub>Benzinga, 22 hours ago</sub>  
  Black Friday online sales hit a record $13.1 billion as investors poured a record $45 billion into VOO in November, treating the stock selloff like a sale.
- [Growth Leads Sectors In Monday Trading As Defensives Trail](https://www.google.com/goto?url=CAESrgEBxCJF14CcMukE2YtdoYo4IU94r_P6HTok7v6BpCRD4U-lLSbLaKjM8QAjz0E8LJmCOXo3gQ0qNoyciX2S9jNMO3oZewOdNhmd_Jx7DbXOy4LkOl5DJhQxLQJnhOBm17xR0zjm_QvcRXR7ofkmtn1qvzY60ji9akFOn0UVkGsvn6Pgg4jdqFGu8n0Knw-RMcL-O_oO-mM70yZ6Vu0Po5m_HDfHtvx1qGla15YIcao&gsessionid=krZr1bld6k4w8L1GoIn-hwd-it0NBk7Y-YXk7DqZYb5T6PTRQkrOlg)  
  <sub>Benzinga, 23 hours ago</sub>  
  Four sectors are higher and seven are lower in Monday's regular session, with growth sectors holding two of the top three positions.
- [The Zacks Analyst Blog Highlights Themes Humanoid Robotics ETF, Global X Robotics and Artificial Intelligence ETF and NVIDIA](https://www.google.com/goto?url=CAESjAIBxCJF16E7A2NOubqrtgjUe-KBIgLUgafYM27eBAjQi_X4N-8h1-1zt1LYo_jYIZxcgWVZs6LzEXjBmr_yk5G29wbuMrSKyvifgWpZwtlQsHkRugaXQMelCPepTwHJTWz7cEWIrvsaTkF27AZqL0LIv_vfabdtcvJJ4b-U2C20QGL79Mq1J1fjrWLX850NWMG4-vdB-Qpp8rNSkArqZngE6CDCQmmmgJzZEgerrneFm4oXHctluxqgolbcG_QAIkZ9ZCvJBdBhs2T_pVIu9hyZeZ666Q0WvqTlxhElN0N7Tn-2HKaUO5HfxPmYLr9XOmASy0ZavpRGQ-bJgFHi9PvFV7yKjJr8dj7augkG&gsessionid=krZr1bld6k4w8L1GoIn-hwd-it0NBk7Y-YXk7DqZYb5T6PTRQkrOlg)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Nvidia Corp (NVDA-Q) from The Globe and Mail including charting and trades.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAEShwEBxCJF16xTuUNxf44zN6tiMuY3xVft_IwdYRGL5kMKLVsEa9ImVoAR9rfJhekM2Fpo88DjRUE8zquOhhjbJfEwiDriovWiIagKMwAtM9HRYI-He5Se_-CsxDv0Ozkds1ZOwbqx8Gsj_oCLO8H2ila3ZQW14HfzkIJpOvpZ5CUDv2RiEzmEBUs&gsessionid=krZr1bld6k4w8L1GoIn-hwd-it0NBk7Y-YXk7DqZYb5T6PTRQkrOlg)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  US equity markets staged a strong recovery following the previous week's sharp selloff, with gains across most major ETFs and sector benchmarks.
- [Palo Alto Networks Stock Surges 11.44% Amid Legal Recovery and AI Platform Enthusiasm](https://www.google.com/goto?url=CAESsQEBxCJF14B_ZYSENT5PIHhHNdxnCMc82iHWFfYmhBAybnrAptWTtDIKjtJPe3UppwON3C8hCslVgBgQs6lpVO1D2o4q8tg49DMGqfYqgZUOF2f8UnbymbVYEKvdyGyMxQk1CbfGAoBC90o4cTYsUxKmARwE-Px2BBPq6e_3wlVOBm5xtuM41I3r5tPNDyhMPeelkZpAZXMv4qNSkQPPgD1fUBpP52myvYvOZ1PcQZB5CTc&gsessionid=krZr1bld6k4w8L1GoIn-hwd-it0NBk7Y-YXk7DqZYb5T6PTRQkrOlg)  
  <sub>KuCoin, 19 hours ago</sub>  
  Palo Alto Networks shares gained 11.44% to $408.71 on Monday at publication time. Cybersecurity sector strength, recovery from last week's lawsuit-related...
- [How We'll Know Chip Stocks Bottomed In 2027 (NASDAQ:SOXX)](https://www.google.com/goto?url=CAESjgEBxCJF15-3PaNDCPE7Z-9wr9AW9O4akSvm7DMdDW-mfzfnV5z-97O2KSyz_79QkzSxdS4pZubu2ZmOYNRYiW7j6yTpkTdYyqah585-kMTqkGdtKqyWZdWH5J1RYwVoEZ2_vAP8xAqiCtZ180Hj7CbPCNNVlQgBavlvBol8Lr7JCSxvi82PvUWP-5TB7EVs&gsessionid=krZr1bld6k4w8L1GoIn-hwd-it0NBk7Y-YXk7DqZYb5T6PTRQkrOlg)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The iShares Semiconductor ETF (SOXX) is nearing a potential bottom; steady accumulation makes sense as sentiment, rather than fundamentals,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.10</summary>

```text
Last close 164.05 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 165.06 (-0.6%), 50d 181.15 (-9.4%), 200d 171.86 (-4.5%); 50d above 200d
Momentum: RSI(14) 45.4 | MACD -5.989 vs signal -6.594 (histogram 0.605)
Returns: 1d +1.4% | 5d +1.0% | 1m -8.6% | 3m -10.7%
52-week range: 127.50 - 202.00 (now 49.1% of the way up)
Volatility: ATR(14) 6.32 (3.9% of price) | annualised 20d 59.5%
Volume: 0.08x the 20-day average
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
Three-year record: +21.0% a year | beta to the market 1.56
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

<details><summary><b>What analysts and big funds say</b> — score +0.50</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.50</summary>

```text
Rolled up from the 5 largest holdings, 51.5% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +31.1% above the current prices
Holdings read: AAPL, NVDA, MSFT, AVGO, AMD
Recent rating changes among them:
  - AAPL: 2026-11-11 China Renaissance: up, Hold -> Buy
  - NVDA: 2026-11-12 Melius Research: down, Buy -> Hold
  - MSFT: 2026-10-29 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-10-27 Rosenblatt: main, Buy -> Buy
  - AMD: 2026-11-12 B of A Securities: main, Buy -> Buy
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
Share count change: 1 week: -6.9% (-9.01B) over 7d | 1 month: +10.4% (11.46B) over 33d
Shares outstanding: 741.59M | fund size: 121.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No macro surprise, technicals show no decisive break, analyst coverage bullish but limited, flows flat.

**Main reasons it gave:**
- Treasury yields up modestly (+0.06 to +0.09) and VIX down to 21.0, no macro surprise
- Price at 90.94 near 52‑week high, slightly below 20‑day SMA, MACD histogram negative, volume 0.14× 20‑day avg – no decisive technical break
- Analyst coverage 41.8% of fund, 100% buy rating, weighted price target +5.9% above current price
- Fund flows flat (share count change 0% week/month) indicating no net demand shift

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Trims U.S. Equities, Favors Healthcare](https://etfdb.com/sector-investing-content-hub/state-street-trims-us-equities-favors-healthcare/)  
  <sub>ETF Database, 23 hours ago</sub>  
  State Street's tactical model swapped a slight stock overweight for an underweight and added aggregate bonds. Healthcare remained the favored sector,...
- [Record Holiday Sales Could Boost This Retail ETF](https://etfdb.com/sector-investing-content-hub/record-holiday-sales-could-boost-retail-etf-xly/)  
  <sub>ETF Database, 24 hours ago</sub>  
  Investors looking to take advantage of the sky-high holiday shopping season may want to consider doing so through a targeted sector fund.
- [Healthcare stocks rally as AI trade cools, but political risks may impact long-term gains for XLV ETF.](https://www.google.com/goto?url=CAESjAEBxCJF1w69aQm9n_1lDT17G2trBMTNU1vSlfr1HHTI66tlSC84rQsYbKxgLSintQ1vcXfOH4_IcXbUoasa0BNpo-omKnlkOt8RazkUK6roe9lQgpOEKDck2AFUk_3PIuoxnCdMiF-tWmbWu1KH_YhPQIkgsRdiHJK2UswcuUBzd0OcuwVDmtdispqYiw&gsessionid=jCy25NtWwgwj3Y98ruJw_EB7ETkGIc1JPR52kp8S-YTbxSW9Sx_v9w)  
  <sub>Pluang, 16 hours ago</sub>  
  Healthcare stocks, led by the State Street Health Care Select Sector SPDR ETF (XLV), have surged 19% year-to-date, outperforming the S&P 500 amid a market...
- [Is AI Frenzy Pushing Investors Toward Consumer Staples? See Via ETF Lens](https://www.google.com/goto?url=CAES1wEBxCJF16X_8vecfpQc4PaHBM3TIYltHmSvyO1MsZrpceCVpKC_18yE6dryyB7Yp3ecIKIMasFgAe-G0XvOi8p7cc2uUupj96TqLnRS43p979f4ijTaKO8d8Cuq8mCtQV9EcttwHo3UMhYSGJLIJEtO1XP2573uJnSaLW3flq7IkliSCaiOeGiflD57Paf0K5t_4b2Zm-lmupq853VNPuoYofTx29uOFM9a4jsxkmPs6vIgeqOFSsS9irQWCV4mjh_NbipE1AL3-svsh0kmc4jTIFISfEzQNQ&gsessionid=jCy25NtWwgwj3Y98ruJw_EB7ETkGIc1JPR52kp8S-YTbxSW9Sx_v9w)  
  <sub>The Globe and Mail, 23 hours ago</sub>  
  Detailed price information for Coca-Cola Company (KO-N) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 90.94 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 91.20 (-0.3%), 50d 87.39 (+4.1%), 200d 85.12 (+6.8%); 50d above 200d
Momentum: RSI(14) 53.7 | MACD 1.007 vs signal 1.230 (histogram -0.223)
Returns: 1d -0.3% | 5d +0.6% | 1m +1.7% | 3m +6.7%
52-week range: 76.62 - 92.68 (now 89.2% of the way up)
Volatility: ATR(14) 1.40 (1.5% of price) | annualised 20d 20.3%
Volume: 0.14x the 20-day average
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

<details><summary><b>What analysts and big funds say</b> — score +0.60</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.60</summary>

```text
Rolled up from the 5 largest holdings, 41.8% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +5.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 210.17M | fund size: 19.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral overall as no macro surprise, mixed technicals, and balanced fund flows despite bullish analyst view.

**Main reasons it gave:**
- Macro: 10-year Treasury yield up 0.08% on the week, no policy surprise
- Technical: MACD (0.939) below signal (1.480), RSI 53.6, volume 0.09x 20‑day avg
- Fund flows: +10.2% share count increase over 33 days, but -3.7% over 7 days
- Analyst view: 100% buy rating, weighted price target +9.6% above current

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Trims U.S. Equities, Favors Healthcare](https://etfdb.com/sector-investing-content-hub/state-street-trims-us-equities-favors-healthcare/)  
  <sub>ETF Database, 23 hours ago</sub>  
  State Street's tactical model swapped a slight stock overweight for an underweight and added aggregate bonds. Healthcare remained the favored sector,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 183.93 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 184.72 (-0.4%), 50d 178.30 (+3.2%), 200d 161.67 (+13.8%); 50d above 200d
Momentum: RSI(14) 53.6 | MACD 0.939 vs signal 1.480 (histogram -0.540)
Returns: 1d +0.3% | 5d +2.5% | 1m -0.5% | 3m +7.1%
52-week range: 142.84 - 189.66 (now 87.8% of the way up)
Volatility: ATR(14) 3.30 (1.8% of price) | annualised 20d 23.7%
Volume: 0.09x the 20-day average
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
Three-year record: +14.1% a year | beta to the market 0.41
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

<details><summary><b>What analysts and big funds say</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.40</summary>

```text
Rolled up from the 5 largest holdings, 45.4% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.6% above the current prices
Holdings read: LLY, JNJ, ABBV, MRK, UNH
Recent rating changes among them:
  - LLY: 2026-11-09 Jefferies: main, Buy -> Buy
  - JNJ: 2026-10-16 Wells Fargo: main, Overweight -> Overweight
  - ABBV: 2026-11-02 UBS: main, Neutral -> Neutral
  - MRK: 2026-11-02 Freedom Broker: main, Hold -> Hold
  - UNH: 2026-10-27 Wells Fargo: main, Overweight -> Overweight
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
Share count change: 1 week: -3.7% (-1.89B) over 7d | 1 month: +10.2% (4.54B) over 33d
Shares outstanding: 266.88M | fund size: 49.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Overall neutral as no macro surprise or decisive technical break is present; bullish analyst view and fundamentals are offset by recent net outflow.

**Main reasons it gave:**
- 1-week fund outflow of -6.2% ($1.49B) indicating net redemption
- Analyst coverage 100% buy with +13.9% price target for top holdings
- ETF price above 20d, 50d, 200d SMAs with RSI 56.9 and modest MACD positive
- Macro data unchanged: yields up modestly, VIX down, no policy surprise

<details><summary><b>News</b> — score +0.00</summary>

- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLY/)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  State Street Consumer Discretionary Select Sector SPDR ETF (XLY) · 6.96% · 4.26% · -0.48% · 0.74% · 1.74% · 17.68% · 850.44%. Key events. Baseline. Advanced...
- [Record Holiday Sales Could Boost This Retail ETF](https://etfdb.com/sector-investing-content-hub/record-holiday-sales-could-boost-retail-etf-xly/)  
  <sub>ETF Database, 24 hours ago</sub>  
  Investors looking to take advantage of the sky-high holiday shopping season may want to consider doing so through a targeted sector fund.
- [These 10 consumer discretionary stocks fell the most in November 2026 (XLY:NYSEARCA)](https://www.google.com/goto?url=CAESpwEBxCJF1wdoORMQBcwLu-zZCxj2Ns2MUa_DRYupD6PN1FG7z825-ctiyejCMY3fBHW47CuPLPPFVxX5jgw08G1IQlyjrP8qsMMQOX-fsiMluu9ZLW-8j3C1Za62t1kBzAGSxVLlrB7o3hsqmRPzTrb6ZIS2mTxWWArzfm8cEJ18RDna-CL_SC_in4qSqlHUb2tXl5nCjzVYoLvlGp--KH0r_UIr4dEX5w&gsessionid=2u4w9Ew9PesI8SHcM187wGbNkqlMwpyTrY4j11k9u61xsKBjD0ZAeA)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Ten consumer discretionary stocks fell 11.68% to 25.85% in November 2026, led by Grand Canyon Education; two carried Seeking Alpha Quant Buy ratings.
- [Cyber Monday sales rise 9.5% on strong tech gadget demand (IBUY:NYSEARCA)](https://www.google.com/goto?url=CAESmQEBxCJF1wM-bY8UMOOOpEuK6iAw9ylVd1isC-pDPX0OMTkyFgFjFlI4_4wrrOwjpHNhr4ODLEW-ABiNd0ag2mDhYsZkdzLn-Vv1coHEJczfRmuzbKdNYAZhIDpybELR2HBkZtTocxnCMQWrzplzgKYB1PfftztfkXmxak97YXbUKLMEZO6y6b-x3zHNdm5RlQUEkT4E0X33HCI&gsessionid=2u4w9Ew9PesI8SHcM187wGbNkqlMwpyTrY4j11k9u61xsKBjD0ZAeA)  
  <sub>Seeking Alpha, 3 hours ago</sub>  
  Adobe reported that online spending on Cyber Monday was up 9.5% year over year to $15.6B to top the initial forecast. Overall Cyber Week online spending...
- [Retail Sector Outlook: Expecting Strong Holiday Season Despite Higher Prices (NYSEARCA:XRT)](https://www.google.com/goto?url=CAESsAEBxCJF18-t-0bmyyOVoNnKn3qdWYvjBDcxgvG1nlUet_ay6Mp-jSATE3onrTjyQn-M1PFTlMvIP0GPfq1sRrcIHI0fORItN9eRyUOLX7Zh4Mn3oIYFEjxleJmkUK0hU0P1b1sZE7u-gwoNn0BWUV7W5lZTtdlsPTxqF4neVGtI4Z2EU2D0GP-aS4wP-tEwQPQZDhIMjnibItJc_3WuRtvoitbPyReQ30M5DtGqXks3ag&gsessionid=2u4w9Ew9PesI8SHcM187wGbNkqlMwpyTrY4j11k9u61xsKBjD0ZAeA)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  NRF expects holiday sales to grow just over 4% year over year, half from higher prices, favoring off-price and resale.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 120.17 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 118.69 (+1.2%), 50d 115.04 (+4.5%), 200d 115.39 (+4.1%); 50d below 200d
Momentum: RSI(14) 56.9 | MACD 0.898 vs signal 0.863 (histogram 0.034)
Returns: 1d -0.1% | 5d +2.8% | 1m +4.2% | 3m +4.9%
52-week range: 105.66 - 124.52 (now 76.9% of the way up)
Volatility: ATR(14) 2.58 (2.2% of price) | annualised 20d 33.7%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score +0.40</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score +0.40</summary>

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

<details><summary><b>What analysts and big funds say</b> — score +0.80</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score +0.80</summary>

```text
Rolled up from the 5 largest holdings, 54.1% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.9% above the current prices
Holdings read: AMZN, TSLA, HD, MCD, TJX
Recent rating changes among them:
  - AMZN: 2026-11-03 Freedom Broker: main, Buy -> Buy
  - TSLA: 2026-11-05 GLJ Research: reit, Sell -> Sell
  - HD: 2026-11-10 Bernstein: main, Market Perform -> Market Perform
  - MCD: 2026-11-06 Argus Research: main, Buy -> Buy
  - TJX: 2026-11-10 UBS: main, Buy -> Buy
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
Direction: money coming in (1 month)
Share count change: 1 week: -6.2% (-1.49B) over 7d | 1 month: +1.4% (302.26M) over 33d
Shares outstanding: 186.80M | fund size: 22.45B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [World Markets Watchlist: November 30, 2026](https://www.etftrends.com/china-insights-content-hub/world-markets-watchlist-november-30-2026/)  
  <sub>ETF Trends, 16 hours ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the U.S..
- [Responsive Playbooks and the EWC Inflection](https://news.stocktradersdaily.com/news_release/101/Responsive_Playbooks_and_the_EWC_Inflection_113026095602_1796093762.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Ishares Msci Canada Etf (EWC) movements set the tone for institutional models. Responsive Playbooks and the EWC Inflection.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.23 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 58.68 (-0.8%), 50d 59.39 (-2.0%), 200d 58.66 (-0.7%); 50d above 200d
Momentum: RSI(14) 47.6 | MACD -0.815 vs signal -0.786 (histogram -0.029)
Returns: 1d +1.0% | 5d +3.6% | 1m -3.9% | 3m -3.9%
52-week range: 52.14 - 62.64 (now 58.0% of the way up)
Volatility: ATR(14) 0.95 (1.6% of price) | annualised 20d 25.2%
Volume: 0.13x the 20-day average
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
Three-year record: +21.1% a year | beta to the market 0.73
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
Weighted price target: +11.4% above the current prices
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
Share count change: 1 week: -5.1% (-409.48M) over 7d | 1 month: +14.1% (942.59M) over 33d
Shares outstanding: 131.14M | fund size: 7.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [3 ETFs That Give You Mitsubishi UFJ In Very Different Ways](https://finance.yahoo.com/markets/stocks/articles/3-etfs-mitsubishi-ufj-very-201019768.html)  
  <sub>Yahoo Finance, 19 hours ago</sub>  
  Owning Mitsubishi UFJ Financial Group directly means your money rides on its specific issues alone. Simply Wall St flags that it has a low allowance for bad...
- [Which ETFs Give You Mitsubishi UFJ Without Just Banking On One Risk?](https://simplywall.st/stocks/jp/banks/tse-8306/mitsubishi-ufj-financial-group-shares/news/which-etfs-give-you-mitsubishi-ufj-without-just-banking-on-o)  
  <sub>Simply Wall St, 3 hours ago</sub>  
  When you own Mitsubishi UFJ Financial Group directly, any hit from its own issues lands squarely on your portfolio. Simply Wall St flags that it currently...
- [Understanding the Setup: (EWJ) and Scalable Risk](https://www.google.com/goto?url=CAESuwEBxCJF18YlEMkTeQ5DI1j9C4VVRYWznsKLMUECz3dh2PTnX1kvk33tH0RsOvq4PiH9Shpo9uRdkgonb27xeowshB_Uy9HS9Gse8yA1xXIBm33o9UmyX9JocAmEY7vWNAk9VNLZZJKFo6-esvZ6XNObqqeAehjp7BrKQvGD-8ZHYi2Ny-8k3UC0cGMgP87tWYOhG8S9yCZGGRzxyPK_fGSXO32COEneNUhsbqsYtQoyXZsVmI8FIJC6vqKq&gsessionid=xqK4gVUYuxGd2UEl91SiHGlXaYvivGsFmFVinH-6iHJr26lQI8ZJyg)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Key findings for Ishares Msci Japan Etf (NYSE: EWJ). Positive Near-Term Sentiment May Erode Mid-Term Weak Bias Within Long-Term Strength Context...
- [1 RUB to IGVB | Convert Russian Rubles to iShares Expanded Tech-Software Sector ETF Tokenized bStocks](https://www.google.com/goto?url=CAESnAEBxCJF1154Jvc1J4d9FWZU_YSBlqkBFsdAgP1jn7VnY2hWDpfoAACAkm2Yv0ta6q6kUsbECTRXkmIDarNrL4ZO06Dv4LavhCLGoCxz1q2-Ulw2Bere8J4jMDf3kJ-7jvsOyr9x66YwsrbF9R1HflZBiSnAEOHkj6hWcs22ycwBuT_mM08Oht9-NtMxr08IN-4TckXjwofZj8cPlUo&gsessionid=xqK4gVUYuxGd2UEl91SiHGlXaYvivGsFmFVinH-6iHJr26lQI8ZJyg)  
  <sub>WEEX, 4 hours ago</sub>  
  1 RUB = 0.0001221 IGVB. Real-time Russian Rubles to iShares Expanded Tech-Software Sector ETF Tokenized bStocks calculator: Track live RUB to IGVB rates and...
- [1 TRY to ARTYB | Convert to iShares Future AI & Tech ETF Tokenized bStocks](https://www.google.com/goto?url=CAESjQEBxCJF16_1d1boN4qX8heYlT-LAlbY3EnuDCMKKrZhDDiuQJWLWQxcIiHmwjDPRqTaqmUPmzU_8qVprhjYydMhE7ziA4COUGqcB9hJCWoZ1SWI0kymU-KzRhCNiJB5-sBhAoZBw5yTsp9a2Bsp0vFHUq3i_pVfiyhLVyTFIU2QC-2e344GG9XPRGezUIU&gsessionid=xqK4gVUYuxGd2UEl91SiHGlXaYvivGsFmFVinH-6iHJr26lQI8ZJyg)  
  <sub>WEEX, 4 hours ago</sub>  
  1 TRY = 0.0003203 ARTYB. Real-time to iShares Future AI & Tech ETF Tokenized bStocks calculator: Track live TRY to ARTYB rates and historical charts to...
- [1 UAH to ARTYB: Live Exchange Rate](https://www.google.com/goto?url=CAESjQEBxCJF1z6dzRv9Q6bec3_UcrG9wURmJJNA7q4WJXKxqnlK51iVhuseSZoCd-1gR6Dx9qQhKuER9dO101_pdd0U3XXRDDf2m79W7a-qNN7ftDbPQQF3klVD6rUauiQVSFZwk0JR_jBYxBKXerXiLwYjXSoprxz2zim-0HzfKkiio9h3k3NW0RcyZLy60gw&gsessionid=xqK4gVUYuxGd2UEl91SiHGlXaYvivGsFmFVinH-6iHJr26lQI8ZJyg)  
  <sub>WEEX, 4 hours ago</sub>  
  Today's UAH to iShares Future AI & Tech ETF Tokenized bStocks exchange rate is ⁦0.0003605⁩iShares Future AI & Tech ETF Tokenized bStocks per UAH.
- [1 ARTYB to AED | Convert iShares Future AI & Tech ETF Tokenized bStocks to Saudi Arabian Riyal](https://www.google.com/goto?url=CAESiwEBxCJF16H91_YsrFfeD3QONGqD6giG9HgHttP1NERYFBuyeKCXoPRNZw3AJFYoJUjdLWgPnjDHS3i4NSMlzmu-AQULUJu8qE41sOgQCWFyyn5Omk98GclwMgV29vAz0u4GCayrZUiLd18hDbY98VJTcq5tKBz6YRjgbeDPK-C1URmYX1fPNMejBm5H&gsessionid=xqK4gVUYuxGd2UEl91SiHGlXaYvivGsFmFVinH-6iHJr26lQI8ZJyg)  
  <sub>WEEX, 4 hours ago</sub>  
  The highest iShares Future AI & Tech ETF Tokenized bStocks to Saudi Arabian Riyal exchange rate value in the past 30 days was ⁦61.88⁩ AED on ⁦12/01/2026⁩.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.22 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 89.41 (+2.0%), 50d 93.56 (-2.5%), 200d 92.01 (-0.8%); 50d above 200d
Momentum: RSI(14) 52.2 | MACD -1.368 vs signal -1.803 (histogram 0.434)
Returns: 1d +1.4% | 5d +5.0% | 1m -1.8% | 3m -4.2%
52-week range: 79.74 - 99.32 (now 58.7% of the way up)
Volatility: ATR(14) 1.85 (2.0% of price) | annualised 20d 37.6%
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
Three-year record: +15.8% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.66 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.1% above the current prices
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
Share count change: 1 week: -6.2% (-1.59B) over 7d | 1 month: +6.5% (1.46B) over 33d
Shares outstanding: 263.14M | fund size: 24.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Understanding Momentum Shifts in (EWP)](https://news.stocktradersdaily.com/news_release/9/Understanding_Momentum_Shifts_in_EWP_113026101601_1796094961.html)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Ishares Msci Spain Etf (EWP) movements set the tone for institutional models. Understanding Momentum Shifts in (EWP)

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.47 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 58.04 (-1.0%), 50d 58.27 (-1.4%), 200d 58.18 (-1.2%); 50d above 200d
Momentum: RSI(14) 47.9 | MACD -0.426 vs signal -0.374 (histogram -0.052)
Returns: 1d +0.3% | 5d +1.8% | 1m +2.0% | 3m -6.7%
52-week range: 51.57 - 63.23 (now 50.6% of the way up)
Volatility: ATR(14) 0.97 (1.7% of price) | annualised 20d 27.2%
Volume: 0.03x the 20-day average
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
Weighted price target: +9.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 37.35M | fund size: 2.15B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [EWZ 261204 33.00P (EWZ261204P33000) Stock Options Chain | Quotes & News](https://www.moomoo.com/options/EWZ261204P33000-US)  
  <sub>Moomoo, 22 hours ago</sub>  
  WHAT A CRAZY DAY!!!!! up down and all around. Market Update (October 28, 2026) Market Indexes & Volatility: • SPY (S&P 500 ETF): Closed higher at...
- [Brazil ETFs face risks from currency, volatilit...](https://pluang.com/en/news-feed/skeptisisme-tidak-pernah-ketinggalan-zaman-di-brazil)  
  <sub>Pluang, 17 hours ago</sub>  
  The iShares MSCI Brazil ETF and Franklin FTSE Brazil ETF are considered hold investments due to significant risks including currency fluctuations,...
- [Skepticism Never Goes Out Of Style In Brazil (NYSEARCA:EWZ)](https://www.google.com/goto?url=CAESkAEBxCJF1zYNQrZROO334mglZ9DviJczts7WS9BTbQfjDQyLiSVi2ci-Y4dJ9SUoTvAtohhvxUqxzVcb1WvHCaYLzaag7LG5aVnq5BznvyoR0QV0Yf47AiURjachLBzWard0_YqA-Ha6t_wD8tgEOadG9-lFB9EHAct4zpToF23EToYMZjjI4bQuX6SQzcUKYKs&gsessionid=Z4Mh1zv1VS7azPWlup9EzUE0J-1BoQRY3-33oPtgz7Y4tEJ4cM-7lA)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Analyst keeps iShares MSCI Brazil ETF and Franklin FTSE Brazil ETF at Hold: EWZ's 10x valuation leaves a re-rating uncertain amid FX, volatility and fiscal...
- [EWZ 261204 29.50P (EWZ261204P29500) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbAHEIkXXOjcplTL_ZDaeBAIccE9wftKETnWES6_5YK3bcRIseT2mYr9XsYipxKzk2X-LzOGAv6J-o2vXWHI0-_U2KJNJ9UpUBFCBKf-17c3AwQ3fw2FizyR6YrTVtAkPeSuzWZboXPD46-Br3g&gsessionid=Z4Mh1zv1VS7azPWlup9EzUE0J-1BoQRY3-33oPtgz7Y4tEJ4cM-7lA)  
  <sub>Moomoo, 19 hours ago</sub>  
  WHAT A CRAZY DAY!!!!! up down and all around. Market Update (October 28, 2026) Market Indexes & Volatility: • SPY (S&P 500 ETF): Closed higher at...
- [(EWZ) and the Role of Price-Sensitive Allocations](https://www.google.com/goto?url=CAESugEBxCJF1yoItNYxW1oRikynSMRVwiXwFl9lIEBDbclNEaTDxtzD6neCo9N8WJAFrvWEpRwNAmPrz6L-NNsIXY8K3NMaGazZoU-ueJmIhwoZ4MLmvt4POJQTnOPG5-ziqEfYuwOWe7kte6ER86GAmzt8roaFehF3qxpnon5U5aqrG2nvi98Qs5RO9yWtWHbEb3WtwWNLF8YzNjEOxxJ5gepgN4pJ5GBrWyJXm3HTlMGrD2TmE840nqFtiSM&gsessionid=Z4Mh1zv1VS7azPWlup9EzUE0J-1BoQRY3-33oPtgz7Y4tEJ4cM-7lA)  
  <sub>Stock Traders Daily, 16 hours ago</sub>  
  Key findings for Ishares Msci Brazil Etf (NYSE: EWZ). Divergent Sentiment Readings Across Horizons Indicate Choppiness; A mid-channel oscillation pattern is...
- [EWZ 261204 31.00P (EWZ261204P31000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbAHEIkXXTg7mvRK-8t63G9Il0PfWno9NHOuLk-j4BDspvqkbySYDmsjD2ScdPYr2T1A36q98gog2rZBEuAAAmvaGEUnGl6Smb7bekKG__my-R6rkSh5D8XlwauwbxmIJRQuO5xEm-2jbY7dSpg&gsessionid=Z4Mh1zv1VS7azPWlup9EzUE0J-1BoQRY3-33oPtgz7Y4tEJ4cM-7lA)  
  <sub>Moomoo, 22 hours ago</sub>  
  WHAT A CRAZY DAY!!!!! up down and all around. Market Update (October 28, 2026) Market Indexes & Volatility: • SPY (S&P 500 ETF): Closed higher at...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.07 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 31.36 (+5.5%), 50d 36.01 (-8.2%), 200d 36.62 (-9.7%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -1.134 vs signal -1.715 (histogram 0.581)
Returns: 1d -0.6% | 5d +13.1% | 1m +1.9% | 3m -9.6%
52-week range: 28.54 - 43.54 (now 30.2% of the way up)
Volatility: ATR(14) 1.14 (3.5% of price) | annualised 20d 47.6%
Volume: 0.15x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.85 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +33.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 200.55M | fund size: 6.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Aerospace and defense stocks rally, but BofA targets show uneven upside](https://seekingalpha.com/news/4677377-aerospace-and-defense-stocks-rally-but-bofa-targets-show-uneven-upside)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Aerospace and defense stocks posted a 7.4% median gain during Thanksgiving week; BofA targets imply 41% upside for Boeing and L3Harris, 2% for Lockheed.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.42 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 70.10 (+1.9%), 50d 69.66 (+2.5%), 200d 75.47 (-5.4%); 50d below 200d
Momentum: RSI(14) 55.7 | MACD -0.052 vs signal -0.236 (histogram 0.183)
Returns: 1d +0.3% | 5d +4.3% | 1m +2.2% | 3m -5.0%
52-week range: 66.17 - 84.41 (now 28.8% of the way up)
Volatility: ATR(14) 1.71 (2.4% of price) | annualised 20d 32.7%
Volume: 0.08x the 20-day average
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
Three-year record: +22.3% a year | beta to the market 1.03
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
Weighted price target: +16.5% above the current prices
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
Share count change: 1 week: -5.8% (-765.78M) over 7d | 1 month: +207.2% (8.38B) over 31d
Shares outstanding: 173.89M | fund size: 12.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Why Owning Meta Through ETFs Changes The Risk You Carry](https://simplywall.st/etfs/us/nysearca-ivw/news/why-owning-meta-through-etfs-changes-the-risk-you-carry)  
  <sub>Simply Wall St, 38 minutes ago</sub>  
  If you like Meta Platforms and its products, owning the stock directly means living with its specific risks on your own. Simply Wall St flags Meta's high...
- [Which ETFs Give You Meta As Its AI Usage Surprises?](https://finance.yahoo.com/markets/stocks/articles/etfs-meta-ai-usage-surprises-190956505.html)  
  <sub>Yahoo Finance, 20 hours ago</sub>  
  You can own Meta Platforms directly, or you can own it inside a fund that holds a mix of businesses. Holding only Meta means you carry company specific...
- [11/30/2026 ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESvQEBxCJF10OFWe1QSBsC7gHvpfkLZ6DpD8AeIfhff_3WMYOE-JivnCo6KJrY8D7fMhcQO9hFRa-7fxv0YyHPPRq4hZzQEBWlYXCiuC4GSgqbTI9mhWUt9dDwUdPZIL3TuD2J8UV7qzVsTbMFoAlUrMk50DVdX-_YhBfowmvhmqfbjfDttHEzUU5mosRakpnY9H6Wl1s4i3utYfLV4_KYFYuur70vL66fVbgnd2ZFpDQzqLMQvx-milcARiQItDY&gsessionid=GOitcY56-_qCVE_-npDcjIwQkOEfDZgBsi8PuV6VNJKvsg0MJO6aJA)  
  <sub>The Globe and Mail, 4 hours ago</sub>  
  Detailed price information for Applovin Corp Cl A (APP-Q) from The Globe and Mail including charting and trades.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF133t0ocbdpzcmN17KMqGH3XSbBwUJ_GGfMtUgR2vgr2qQoSNbZhH-OJqG_lLBUTgsenpCgSqx55zBBAGYcrpbYIMvccp3NEXSyj5IsiMUBTLzNYHKaMQgSd-3QznlHO1eNr8KBY2FVdYhcA14lXTTrWPkIV1fSj5PRDE85PmrmK3lp-O&gsessionid=GOitcY56-_qCVE_-npDcjIwQkOEfDZgBsi8PuV6VNJKvsg0MJO6aJA)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  US equity markets staged a strong recovery following the previous week's sharp selloff, with gains across most major ETFs and sector benchmarks.
- [Walt Disney Stock: Is DIS Outperforming the Communication Services Sector?](https://www.google.com/goto?url=CAESoAEBxCJF14s1SfERTSsaXEad0Wjhml48WxB7JAiDnashrNC9P-fwHYjKJfMMExrz9ZMobTKVIowZOj3xGRZ0rd5kaz6Tz_9C91eI2DIgjaaJnWrupcVpP9k2uGMynDkMSyo2oiNYx1JPgxzGv7P4ZkRKYYFyYlxbwKQ0tXYNqmw1HyEbcblS4v5kQuSUpsAUInBY650ioW0wUxOyu-54jziE&gsessionid=GOitcY56-_qCVE_-npDcjIwQkOEfDZgBsi8PuV6VNJKvsg0MJO6aJA)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  Burbank, California-based The Walt Disney Company (DIS) operates as an entertainment company worldwide. Valued at $217.3 billion by market cap,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 109.92 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 105.80 (+3.9%), 50d 107.83 (+1.9%), 200d 111.74 (-1.6%); 50d below 200d
Momentum: RSI(14) 59.3 | MACD 0.073 vs signal -0.627 (histogram 0.700)
Returns: 1d +0.6% | 5d +6.1% | 1m +10.0% | 3m -0.9%
52-week range: 99.90 - 120.08 (now 49.7% of the way up)
Volatility: ATR(14) 2.41 (2.2% of price) | annualised 20d 27.9%
Volume: 0.14x the 20-day average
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
Weighted price target: +26.7% above the current prices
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
Share count change: 1 week: -6.9% (-1.64B) over 7d | 1 month: -10.3% (-2.52B) over 31d
Shares outstanding: 199.65M | fund size: 21.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Top utilities stocks in November: Fervo Energy, PG&E, Essential Utilities (XLU:NYSEARCA)](https://seekingalpha.com/news/4677358-top-utilities-stocks-in-november-fervo-energy-pge-essential-utilities)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  Fervo Energy tops November utilities stocks with a 17.97% monthly gain, followed by PG&E at 11.34% and Essential Utilities at 9.38%.
- [State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock price, news, quote and history](https://sg.finance.yahoo.com/quote/XLY/)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Find the latest State Street Consumer Discretionary Select Sector SPDR ETF (XLY) stock quote, history, news and other vital information to help you with...
- [State Street Materials Select Sector SPDR ETF (XLB) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXcJkl212mUypgJQnBKkrajL-aoTMnNC4AMZzWO-jbstHYAniqylz8Ih0BNWClOqR8yzz6K47fVgnw9s6Oo8iG5YyiJQxf8EBBTkhiCTWqOdd-Er-ssEmKL6md6rxF&gsessionid=pva5Ly43FQ3lmhJR7vlg5whka-1eX7JbxMTp-xvKGXYZTnYA-n8W2w)  
  <sub>Yahoo! Finance Canada, 24 hours ago</sub>  
  Find the latest State Street Materials Select Sector SPDR ETF (XLB) stock quote, history, news and other vital information to help you with your stock...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.67 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 43.54 (+0.3%), 50d 42.21 (+3.5%), 200d 44.31 (-1.4%); 50d below 200d
Momentum: RSI(14) 56.6 | MACD 0.266 vs signal 0.324 (histogram -0.058)
Returns: 1d +0.3% | 5d +0.8% | 1m +0.6% | 3m +2.6%
52-week range: 39.25 - 47.73 (now 52.2% of the way up)
Volatility: ATR(14) 0.56 (1.3% of price) | annualised 20d 12.3%
Volume: 0.08x the 20-day average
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
Ratings by weight: buy 80.0% | hold 20.0% | sell 0.0% (mean 2.04 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 163.27M | fund size: 7.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Copper (CPER) · Commodity — NEUTRAL, confidence 0.25

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technical indicators show a clear downtrend—price is below the 20‑day, 50‑day and 200‑day averages, RSI is low at 34.2 and MACD remains bearish—yet there is no macro surprise and the cost‑of‑holding drag of –4.8% annually weighs against the long side. Positioning reveals a modest net long (8% of OI) with a small weekly reduction and a crowded short, while fund flows over the past month are positive (+11.2%). With no decisive price‑action catalyst, the appropriate stance is neutral.

**Main reasons it gave:**
- Price below 20‑day, 50‑day and 200‑day SMAs (downtrend)
- RSI 34.2 and MACD below signal indicate weak momentum
- Cost of holding drag of -4.8% annualised (negative for long)
- Positioning: net long 8% OI, down 1.1% week‑over‑week, crowded short at 2% percentile
- Fund flows: +11.2% share increase over 1 month (net inflow)

<details><summary><b>News</b> — score -0.15</summary>

- [Copper price bounces after suffering worst month in 15 years (CPER:NYSEARCA)](https://seekingalpha.com/news/4677887-copper-price-bounces-after-suffering-worst-month-in-15-years)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  Copper futures jumped on the London Metal Exchange as activity picked up in AI-related trades. Copper plunged more than 15% in November, its worst month...
- [3 ETFs Flashing Recession Warning Signs Right Now](https://www.barchart.com/story/news/9062534/3-etfs-flashing-recession-warning-signs-right-now)  
  <sub>Barchart.com, 20 hours ago</sub>  
  While many ETFs look unattractive right now, these three speak loudly about a potential recession brewing.
- [United States Commodity Index Funds Trust releases monthly account statements](https://www.google.com/goto?url=CAESxgEBxCJF10EtTLQ1EfKcZfjUkLI6UTbuf5gsxqPzIGXablKOvxImp3cylQG3lHlPXJDlu6mI-cr6alIFVvKIWlewMKnpRirK5soo6hoH8RHjEStGOVPnUIj1iAs263ztXtUVI_yP5eumTuJ-Ff1H7SXXR2WGuno3aLGx-k68pRqUJraKwsUp-VObh3Plzl933H7zMyCDmwdFsLDCm1N4ZXsQm0aDFGUPS5d06J61fW1rbX4BZWAo1eQEBy1TEnPtYbUQqUDyNH4&gsessionid=s1pazTapHAyeDUXa7YeCTxWannKxOZKclASIyFUVxGKYbDHe0kDPkA)  
  <sub>Investing.com Canada, 18 hours ago</sub>  
  United States Commodity Index Funds Trust (NYSEARCA:USCI) and United States Copper Index Fund (NYSEARCA:CPER), both series of the United States Commodity...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score -0.15</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.60</summary>

```text
Last close 33.45 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 35.56 (-5.9%), 50d 38.12 (-12.3%), 200d 37.84 (-11.6%); 50d above 200d
Momentum: RSI(14) 34.2 | MACD -1.622 vs signal -1.452 (histogram -0.170)
Returns: 1d +1.4% | 5d -1.1% | 1m -14.2% | 3m -14.4%
52-week range: 32.14 - 41.43 (now 14.1% of the way up)
Volatility: ATR(14) 0.86 (2.6% of price) | annualised 20d 33.1%
Volume: 0.11x the 20-day average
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
Cost of holding this fund instead of copper itself: -4.8% a year -- a steady drag
Measured: 3 months: fund -14.4%, commodity -13.6%, gap -0.8% | 6 months: fund -17.6%, commodity -15.5%, gap -2.1% | 12 months: fund +3.6%, commodity +8.4%, gap -4.8%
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
Share count change: 1 week: -0.6% (-4.00M) over 7d | 1 month: +11.2% (67.06M) over 31d
Shares outstanding: 19.96M | fund size: 667.63M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — NEUTRAL, confidence 0.15

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> SOYB shows modest bullish technicals with price above the 20‑day (25.80) and 200‑day (25.45) moving averages and a positive MACD histogram, but volume is very low (0.03× 20‑day average) and the 50‑day average still sits slightly above price. There is no macro catalyst: yields rose modestly, inflation and unemployment are near expectations, and the rate path shows no surprise. CFTC data show a moderate net long of 12.6% of open interest, up 1.3% week‑over‑week, which is not extreme. However, fund flows are strongly negative, with a 14.7% reduction in shares over the past month, indicating bearish demand for the exposure. Cost of holding is low (0.6% annual), suggesting no structural bias. The mixed signals and lack of a clear catalyst lead to a neutral stance with low conviction.

**Main reasons it gave:**
- CFTC net long 12.6% of open interest (+1.3% week‑over‑week)
- Share outflows -14.7% over the past month
- Price 26.50 above 20‑day SMA (25.80) and 200‑day SMA (25.45)
- MACD histogram +0.147 indicating modest bullish momentum
- Cost of holding low at 0.6% annual

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.20</summary>

```text
Last close 26.50 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 25.80 (+2.7%), 50d 26.56 (-0.2%), 200d 25.45 (+4.1%); 50d above 200d
Momentum: RSI(14) 57.9 | MACD -0.040 vs signal -0.187 (histogram 0.147)
Returns: 1d +0.6% | 5d +3.0% | 1m +1.4% | 3m -4.6%
52-week range: 21.71 - 28.14 (now 74.5% of the way up)
Volatility: ATR(14) 0.32 (1.2% of price) | annualised 20d 16.0%
Volume: 0.03x the 20-day average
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
Measured: 3 months: fund -4.6%, commodity -2.8%, gap -1.9% | 6 months: fund +6.3%, commodity +9.1%, gap -2.8% | 12 months: fund +12.3%, commodity +11.7%, gap +0.6%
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
Share count change: 1 week: -3.2% (-1.30M) over 7d | 1 month: -14.7% (-6.78M) over 31d
Shares outstanding: 1.48M | fund size: 39.22M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming SOYB)

### Wheat (WEAT) · Commodity — NEUTRAL, confidence 0.15

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Technicals show the price below the 50‑day and 200‑day moving averages with RSI under 50, indicating a downtrend, while the fund carries a heavy –8.3% annual roll cost that drags long exposure. Large speculators are net short but reduced their short position by 1.8% this week, and fund flows show sizable outflows, suggesting reduced demand. Crop condition is slightly weaker than a year ago, providing a modest bullish offset. With no macro surprise, the mixed signals lead to a neutral stance.

**Main reasons it gave:**
- Large speculators net short 17% of OI, weekly short reduced by 1.8%
- Price below 50‑day (23.12) and 200‑day (23.64) SMAs, RSI 44.2 – bearish technicals
- Cost of holding fund –8.3% annualised, heavy negative carry
- Fund shares down 14.9% over past month, indicating outflows

<details><summary><b>News</b> — score +0.00</summary>

- [Teucrium 2x Daily Wheat ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0ee1ee63b249d2b7e271294b428cc6&url=https%3a%2f%2fmarkets.businessinsider.com%2fetfs%2fteucrium-2x-daily-wheat-etf-us53656g2820&c=2324053413144968507&mkt=en-us)  
  <sub>Business Insider, 357h ago</sub>  
  Copyright © 2026 Insider Inc and finanzen.net GmbH (Imprint). All rights reserved. Registration on or use of this site constitutes acceptance of our Terms of Service ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.25</summary>

```text
Last close 21.72 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 21.65 (+0.3%), 50d 23.12 (-6.0%), 200d 23.64 (-8.1%); 50d below 200d
Momentum: RSI(14) 44.2 | MACD -0.447 vs signal -0.552 (histogram 0.105)
Returns: 1d +1.5% | 5d +0.9% | 1m -2.2% | 3m -22.4%
52-week range: 19.88 - 28.00 (now 22.7% of the way up)
Volatility: ATR(14) 0.40 (1.8% of price) | annualised 20d 23.1%
Volume: 0.10x the 20-day average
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
Cost of holding this fund instead of wheat itself: -8.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -22.4%, commodity -21.8%, gap -0.6% | 6 months: fund -6.2%, commodity -0.9%, gap -5.3% | 12 months: fund +4.2%, commodity +12.5%, gap -8.3%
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
Share count change: 1 week: -0.3% (-608.97K) over 7d | 1 month: -14.9% (-41.62M) over 31d
Shares outstanding: 10.92M | fund size: 237.15M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sugar (CANE) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> Neutral stance due to lack of macro surprise, no decisive technical breakout, slight bearish tilt in positioning, and heavy negative cost of holding.

**Main reasons it gave:**
- Positioning: net long 13.8% of OI, down 2.6% week-over-week (slight bearish tilt)
- Cost of holding: -7.8% annual cost versus sugar (heavy negative roll)
- Technicals: RSI 49.5 (neutral), MACD near zero, price below 50‑day SMA (no decisive breakout)
- Macro: No policy or data surprise; yields modestly up, VIX down, inflation and unemployment in line with expectations

<details><summary><b>News</b> — score +0.00</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 11.11 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 10.94 (+1.5%), 50d 11.48 (-3.2%), 200d 10.39 (+7.0%); 50d above 200d
Momentum: RSI(14) 49.5 | MACD -0.130 vs signal -0.205 (histogram 0.075)
Returns: 1d -1.5% | 5d +5.4% | 1m -4.6% | 3m -4.0%
52-week range: 9.02 - 12.47 (now 60.6% of the way up)
Volatility: ATR(14) 0.24 (2.1% of price) | annualised 20d 33.3%
Volume: 0.11x the 20-day average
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
Cost of holding this fund instead of sugar itself: -7.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -4.0%, commodity +0.8%, gap -4.7% | 6 months: fund +13.6%, commodity +28.7%, gap -15.1% | 12 months: fund +13.8%, commodity +21.6%, gap -7.8%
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

<details><summary><b>Buying and selling by company insiders</b> — score -0.10</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score -0.10</summary>

```text
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 13.8% of open interest (1,121,092 contracts)
Change on the week: -2.6% of open interest
Crowding: 78% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score -0.10</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -9.6% (-6.16M) over 7d | 1 month: +14.5% (7.30M) over 31d
Shares outstanding: 5.20M | fund size: 57.79M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data returned an empty body with its 200; nothing to parse (Bright Data said: x-brd-status-code 502; x-brd-error redirect location was rejected) (Bing's feed, direct: 0 headline(s), none naming CANE)

### Corn (CORN) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:**

> No material macro surprise, no decisive technical break, and mixed behavioural signals.

**Main reasons it gave:**
- Positioning: net short fell by 2.2% of open interest, reducing bearish pressure
- Cost of holding: -9.1% annual drag, heavy roll cost for long exposure
- Fund flows: 1-month outflows of -17.8% (-23.12M shares) indicating demand weakness
- Technicals: price below 50-day and 200-day SMA, trend still bearish
- Macro: no surprise in inflation or Fed policy; yields up modestly, VIX down

<details><summary><b>News</b> — score +0.00</summary>

- [Corn Corrects Back Lower on Monday as Exports Slip](https://www.barchart.com/story/news/9065787/corn-corrects-back-lower-on-monday-as-exports-slip)  
  <sub>Barchart.com, 16 hours ago</sub>  
  Corn bears woke up from their post-Thanksgiving nap on Monday, with contracts down 4 ½ to 6 ¼ cents across most months. There were 315 delivery notices...
- [Corn Facing a Monday Correction](https://www.barchart.com/story/news/9061663/corn-facing-a-monday-correction)  
  <sub>Barchart.com, 21 hours ago</sub>  
  Corn bears are back from the Thanksgiving holiday, with futures down 4 to 6 cents across the front months on Monday. There were 315 delivery notices against...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.20</summary>

```text
Last close 17.43 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 17.19 (+1.4%), 50d 17.99 (-3.1%), 200d 18.16 (-4.0%); 50d below 200d
Momentum: RSI(14) 50.2 | MACD -0.173 vs signal -0.268 (histogram 0.095)
Returns: 1d +1.0% | 5d +2.6% | 1m +0.5% | 3m -14.1%
52-week range: 16.47 - 20.29 (now 25.1% of the way up)
Volatility: ATR(14) 0.25 (1.4% of price) | annualised 20d 17.1%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score -0.35</summary>

```text
Cost of holding this fund instead of corn itself: -9.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -14.1%, commodity -11.4%, gap -2.7% | 6 months: fund -1.6%, commodity +4.9%, gap -6.5% | 12 months: fund -3.0%, commodity +6.1%, gap -9.1%
A commodity fund holds futures, not corn, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score -0.35</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score -0.35</summary>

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
Share count change: 1 week: -3.1% (-3.42M) over 7d | 1 month: -17.8% (-23.12M) over 31d
Shares outstanding: 6.13M | fund size: 106.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Net long 27.1% of open interest, up 1.9% week-over-week
- Fund flows flat (share count unchanged)
- Cost of holding -0.3% per year, near zero
- RSI 37.3 and price below 20d, 50d, 200d SMAs indicating downtrend

<details><summary><b>News</b> — score +0.00</summary>

- [4 reasons to buy gold ETFs despite Fed rate hike worries](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0ee17cce424a28a0ca1a2ec98e770b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2f4-reasons-to-buy-gold-etfs-despite-fed-rate-hike-worries%2far-AA2iDayh&c=16446960910979647266&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 11h ago</sub>  
  Gold bullion ETF SPDR Gold Trust GLD is off 16% so far this year. The metal was crushed during the last AI-driven market rout, partly because investors liquidated bullion positions to raise cash and ...
- [Gold futures finish third straight down month, but bulls still see long-term favorable factors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b0ee17cce424a28a0ca1a2ec98e770b&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4677554-gold-futures-finish-third-straight-down-month-but-bulls-still-see-long-term-favorable-factors&c=14482003309561117149&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  Gold futures edged lower and closed with a third ‌straight monthly decline, but several analysts continued to see strong longer-term prospects for the metal.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score +0.00</summary>

```text
Last close 333.22 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 349.73 (-4.7%), 50d 367.08 (-9.2%), 200d 401.92 (-17.1%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -11.756 vs signal -10.864 (histogram -0.892)
Returns: 1d +0.3% | 5d +0.1% | 1m -6.3% | 3m -16.0%
52-week range: 322.87 - 495.90 (now 6.0% of the way up)
Volatility: ATR(14) 7.68 (2.3% of price) | annualised 20d 32.6%
Volume: 0.11x the 20-day average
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
Cost of holding this fund instead of gold itself: -0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.0%, commodity -16.5%, gap +0.5% | 6 months: fund -19.1%, commodity -18.8%, gap -0.3% | 12 months: fund -14.1%, commodity -13.8%, gap -0.3%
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

<details><summary><b>Buying and selling by company insiders</b> — score +0.00</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score +0.00</summary>

```text
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-11-24, published the following Friday)
Large speculators: net long 27.1% of open interest (373,563 contracts)
Change on the week: +1.9% of open interest
Crowding: 58% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score +0.00</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 260.30M | fund size: 86.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — NEUTRAL, confidence 0.00

**Result:** REJECTED · bias is NEUTRAL; no trade

**In the model's own words:** no explanation. It wrote only “NEUTRAL”, so the main reasons below are all it gave.

**Main reasons it gave:**
- Fed target unchanged at 4.0% and yields rose modestly, no policy surprise
- Price 39.33 is 34.5% below 200-day SMA, RSI 37, low volume, no decisive break
- Large speculators net short 0.8% of OI, down 1.8% week-over-week, indicating reduced bearish pressure
- Share count fell 3.8% in the last week despite a 1.7% rise over the past month, showing recent outflow

<details><summary><b>News</b> — score +0.00</summary>

- [Silver Mining's $124M Fundraising Rebound Opens Room for 2027 Asset Growth](https://www.cruxinvestor.com/posts/silver-minings-124m-fundraising-rebound-opens-room-for-2027-asset-growth)  
  <sub>Crux Investor, 7 hours ago</sub>  
  Renewed silver investment demand, stronger mining margins, and rising exploration budgets support capital deployment toward future mine capacity in 2027.
- [How Does the iShares Silver Trust (NYSE:SLV) Provide Exposure to Physical Silver?](https://kalkine.com.au/news/mutual-funds-etfs/how-does-the-ishares-silver-trust-nyseslv-provide-exposure-to-physical-silver)  
  <sub>Kalkine, 7 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Gold (XAUUSD) & Silver Price Forecast: WGC Calls Dollar Stretched, Can Gold Clear $3,690?](https://www.google.com/goto?url=CAESwAEBxCJF103zC9oVSBphtMZxyf36euHhkPsPu-kvbKdT3b_XJAkuX3egqjT7b9r3ash5W_KUoskSFNxc-05bxM9Qm_OaYvR6BE6xuJlEjCVHTGxYCQ33Eeb1oIvJ5ZBw7nUn4xs4D6xpeFKTddOUs2mdf_lESXb2FBUaCf2z3aTExgbXUxgB2aUod2PYcLR28jYIybKZCnwj22SxE23Mi3zTTHSFb-rKtQot1wL5djGMA34Xbbtoj5MROnXsPs5fI1o&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>FXEmpire, 9 hours ago</sub>  
  Gold (XAUUSD) and silver price forecast: the WGC calls the dollar stretched as gold stalls below the $3690 pivot and silver stays under $44.40.
- [What $10,000 in Silver Would Be Worth Today if You’d Bought 5 Years Ago](https://www.google.com/goto?url=CAES2QEBxCJF14s8hE8wIc_1JydTLQW8e2j2NUcThp1yv8egO4-dCTQP5pQ7jwFThJZrn0z5ufr4FA_buIbMQCceiwVbtwtf09X3WlB4zbdCr87EB_G2wcIAcMW_04HHncsPyp7-C2UXOJwdlNCReskVyLYscTxcziiZ56tNn64SF5pocd91_CETbJR_zAyyOC0m_KaN3azn3BQdkDUtfyy35g0FPcL9CdN38bHcO94aFtnjcKm6Ur972PidlK785nrUdRuMNJfMlDTGf75E-u69TqOlCTpf88UODa40&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>The Globe and Mail, 18 hours ago</sub>  
  Five years ago, silver traded at $22.81 per troy ounce. Today, it trades at $43.22 per troy ounce, so a $10,000 investment would have grown to roughly...
- [KSLV: Silver Bullet Addition To My 21% Yielding Portfolio Watchlist (BATS:KSLV)](https://www.google.com/goto?url=CAESrgEBxCJF17TbUG_IgM_KiIhW1LJP9bgR35jeA_4ed-O5kRoX_bOoJTTJBfOZRfN0j-G7C4ct-ZEBqk66y0_3m1UzBwAsXp8SOvjnNAFYBBbAxHUTT_cwwpuIsvQT2EKKomNkG9ynQhR-a-zKtZ22in_ECqJhcjRG9qlwUqDNlvBPh6q0DKnBI_qZ36j1MeP_zGEjI7emCJZZ5-YWj_spPjxNgUaqJdkGgkF-uFgcsng&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  I am adding Kurv Silver Enhanced Income ETF (KSLV) to my watchlist for income diversification, but expect further silver weakness in the interim.
- [Gold and silver ETFs post three consecutive months of losses in November 2026: Check scheme returns over 1, 3, 5 years](https://www.google.com/goto?url=CAES9AEBxCJF1yZNrFNs287cmAzgrFmVhTFD4meUaCrVX3jmc3YhXyzbKByMiopp0bB3HDo_BYgTzw2T7T8Hzneh0M5vz2pbVfsDgl5_X5nNA_5p1ttN8UzugAonjiiMrAR8LolUX2cpnHgTslN6fNHjAI_FoVKbmAXjUIrA_C74sMemeCj6gXj45zckwdpnWJKh-J0E3tTS8q7jl2izqGKyfFtQQl15vKJMbCnlTKKAA4Ce4_0wBDvKO4OR1lT5-HCpKCNdoIb6fIUUswMBxkWkzn0WjUhZNe63X9Ou9TaPD7IVLwi6T4mTKHnEcIDqPzibT7FWxvhc&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>Livemint, 6 hours ago</sub>  
  Gold and silver ETFs extended their losses for the third consecutive month in November 2026. While one-year returns remain negative, check which schemes...
- [Silver falls 16 per cent as Fed rate fears weigh](https://www.google.com/goto?url=CAESogEBxCJF10W4vvjB8fGu8lsaPq_FS5GHHwKGfxvnX3RxTFXAosMp41orZyZDHuEIBEpFfAb0kjLIvea3_yTrv4Po7b3jklKou5nn5J8Ux-aK32l-NR481EopNOkCIzaVBJwT5Z4U1vOa7JE5Pgd3HzzuOQNqRnZA_SMoKLiyz5Mp20ZghWxgtSz64dFGUorBdB9JPwt59XOWrGHJ35UTYI33Qt0&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>The New Indian Express, 13 hours ago</sub>  
  Technology stock volatility and concerns over returns from AI and data centre investments have added to selling pressure.
- [Current price of silver as of Tuesday, December 1, 2026](https://www.google.com/goto?url=CAESegHEIkXXmnc5HeIT6iBaTA3dfniN6UDQ9PF8ahAsZsQ7P3IWvDk-tR2_xjxVP9qLVD60k8CmiyB0y54YDpjSTUykD8tJB8c5njFPBtjdfUy_FJAXzklo7eHE0rBz65qXvmw4-xHn9U0AoGoEgdaZF8qwffQfrp_YD-WU&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>Fortune, 3 hours ago</sub>  
  If you're worried about increased inflation, adding precious metals like silver to your portfolio can be a smart choice.
- [Pan American Silver Corp. (PAAS) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESZAHEIkXX8G-dh3HOyi9CNZoe2JEs6lZdeihDNT12naTUA828bwp32K4ijdOhRzLc3K5pZd_90QaKpgSsXT_YfkcA4AeMIN-_EirPvq_QFseunynzahZrWsNHQ9ghrYkoBnFKGgU&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Find the latest Pan American Silver Corp. (PAAS) stock quote, history, news and other vital information to help you with your stock trading and investing.
- [Why Ex-China Rare Earths Are a Long-Term Portfolio Play](https://www.google.com/goto?url=CAESngEBxCJF1xNKBs4dFK7bJg9qQ30NPHlzXX-yIOri2xq2BgHPYV7NQToJk1qbpOtBEsz1Pheeamce3eYjNx8kNQkPp3HwzBA2UbGABpHSdvCQpB0i7GP49vtvD--Ks7QNtky6U4XNbqp7_NnRQUUw2XR2mgswZ0alufC3TxoIYED2OxtPrnVzi5e0ErarfyjyWOQahHilgSslkwVDyvdtKA&gsessionid=KY29_qgWbxTSGX6ek3GM5fM68BPy3RkQDim5u8CJG33fv0kixEoasQ)  
  <sub>ETF Database, 20 hours ago</sub>  
  With rare earths becoming increasingly crucial and countries seeking to de-couple from China, could ex-China companies see long-term growth?

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score +0.00</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score -0.30</summary>

```text
Last close 39.33 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 42.45 (-7.4%), 50d 48.62 (-19.1%), 200d 60.06 (-34.5%); 50d below 200d
Momentum: RSI(14) 37.0 | MACD -3.094 vs signal -3.095 (histogram 0.002)
Returns: 1d +1.4% | 5d +1.1% | 1m -11.8% | 3m -32.1%
52-week range: 36.84 - 105.60 (now 3.6% of the way up)
Volatility: ATR(14) 1.75 (4.5% of price) | annualised 20d 56.8%
Volume: 0.28x the 20-day average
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
Cost of holding this fund instead of silver itself: -1.1% a year -- a steady drag
Measured: 3 months: fund -32.1%, commodity -31.9%, gap -0.1% | 6 months: fund -42.2%, commodity -41.6%, gap -0.5% | 12 months: fund -23.2%, commodity -22.1%, gap -1.1%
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
Direction: money coming in (1 month)
Share count change: 1 week: -3.8% (-983.71M) over 7d | 1 month: +1.7% (426.80M) over 33d
Shares outstanding: 633.91M | fund size: 24.93B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.00 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 9.97 (+0.3%), 50d 10.24 (-2.3%), 200d 10.85 (-7.8%); 50d below 200d
Momentum: RSI(14) 49.5 | MACD -0.020 vs signal -0.006 (histogram -0.014)
Returns: 1d +5.0% | 5d +1.4% | 1m +10.1% | 3m -5.5%
52-week range: 9.00 - 16.90 (now 12.7% of the way up)
Volatility: ATR(14) 0.45 (4.5% of price) | annualised 20d 60.7%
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
Cost of holding this fund instead of natural gas itself: -5.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -5.5%, commodity +22.3%, gap -27.8% | 6 months: fund -12.8%, commodity +12.2%, gap -25.0% | 12 months: fund -32.1%, commodity -26.7%, gap -5.4%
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
Share count change: 1 week: +7.3% (35.05M) over 7d | 1 month: +5.9% (28.54M) over 33d
Shares outstanding: 51.42M | fund size: 514.18M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Oil’s $100 War Premium Is Fading. What are Investors Doing With USO and XLE?](https://www.benzinga.com/etfs/sector-etfs/26/11/63710509/oils-100-war-premium-is-fading-what-are-investors-doing-with-uso-and-xle)  
  <sub>Benzinga, 23 hours ago</sub>  
  Oil prices are plunging despite the U.S.-Iran conflict. Here's how investors are positioning in USO and XLE ETFs as supply glut fears mount.
- [U.S. crude oil ends with largest monthly loss since March 2020 (USO:NYSEARCA)](https://seekingalpha.com/news/4677580-u-s-crude-oil-ends-with-largest-monthly-loss-since-march-2020)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  U.S. crude oil ticked lower Monday to end November with its biggest monthly loss in more than six-and-a-half years, as traders weighed the decision by OPEC+...
- [Saudi Aramco can boost oil output to 12M bbl/day within 10 days, CEO says (CL1:COM:Commodity)](https://www.google.com/goto?url=CAESqQEBxCJF11PPMrrAi1oNb4pA-SJP1RL5mmwQwdBwQG_BfCGZqiEJAe5kMdza2y5RF_KZ3FgKnGEsFbs8CIS5y0dhS9V9WWO5UDaQjWo9Tf6DfQfgRs24zXpYwBntjanNMd34WuS-c4FJMCXdfPoL3DzsbNr6CYUIiKLuTthUSLKYGbO9QfLIUXtHw8pZDLe-WOzYppxp1DY9mAHVhIKqNoCTmokzRwBvO178&gsessionid=tmLwVAiV2jqaVvCEWP_iXxvB2p-4dPGoi1XQMUrVUPLrNgSeNV5Nqw)  
  <sub>Seeking Alpha, 22 hours ago</sub>  
  Saudi Aramco can ramp up oil production to 12M bbl/day within 10 days, CEO Amin Nasser said in the latest sign of recovery for Saudi oil flows after...
- [United States Oil Fund Reports October Net Asset Growth](https://www.google.com/goto?url=CAESpgEBxCJF11XzydgssPM3Yco--VjZWfBvn6VprifxpPpY7pl_z64KPFD1r0ZSMQrMe8Rkvd-Dt8jG4ZmRKxTpGcBiEs-o2F48EuSwdu4Lsn_oq4Nzt97mS-vq-i7hfzMe9jApXX_HpTEQTlUgth3ZgA11N0diMBJmXzsuQWa_NY4aRTv0ip3rKqIg7lbaBGIKd7fz6tXgE88AbWcGwQU_tV_8frC7CqBi&gsessionid=tmLwVAiV2jqaVvCEWP_iXxvB2p-4dPGoi1XQMUrVUPLrNgSeNV5Nqw)  
  <sub>TipRanks, 18 hours ago</sub>  
  An update from United States Oil Fund LP ( ($USO) ) is now available. On November 30, 2026, United States Oil Fund, LP issued a monthly account statement...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.21% (+0.06 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 5.00% (+0.08 on the week) | 30-year 5.37% (+0.08 on the week)
Yield curve, 10-year minus 3-month: +0.79 points -- upward sloping (normal)
US dollar index: 104.41 (+0.09 on the week)
Volatility (VIX): 21.04 (-5.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.1% (2026-10-01) | jobless claims 189k (2026-11-21)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.69% vs Fed target 3.75-4.00% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 144.06 (bar of 2026-12-01), from 501 daily bars
Trend: vs 20d SMA 141.98 (+1.5%), 50d 149.59 (-3.7%), 200d 131.01 (+10.0%); 50d above 200d
Momentum: RSI(14) 49.6 | MACD -3.761 vs signal -3.989 (histogram 0.228)
Returns: 1d +4.8% | 5d +8.0% | 1m -14.7% | 3m +2.2%
52-week range: 66.17 - 169.53 (now 75.4% of the way up)
Volatility: ATR(14) 5.02 (3.5% of price) | annualised 20d 48.6%
Volume: 0.28x the 20-day average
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
Share count change: 1 week: +0.3% (6.79M) over 7d | 1 month: +36.2% (538.75M) over 33d
Shares outstanding: 14.08M | fund size: 2.03B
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

