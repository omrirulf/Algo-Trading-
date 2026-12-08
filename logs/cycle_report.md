# Daily report

**08 Dec 2026, 17:00 Israel time (15:00 UTC)** · 80 names checked · 0 traded · 56 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 13 | 3 |
| Whole-market funds | 14 | 0 | 1 | 13 |
| Sector and country funds | 41 | 0 | 8 | 33 |
| Commodities | 9 | 0 | 2 | 7 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| ASML (ASML) · Company | **Stop raised.** At +0.25R, following the price. Stop-loss raised 1214.79 → 1223.31. |
| Eli Lilly (LLY) · Company | **Stop raised.** At +0.63R, following the price. Stop-loss raised 1338.90 → 1367.29. |
| Nvidia (NVDA) · Company | **Stop raised.** At -0.04R, following the price. Stop-loss raised 153.87 → 153.52. |
| Oil (USO) · Commodity | **Stop raised.** At +0.26R, following the price. Stop-loss raised 147.00 → 145.06. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +1.37R, following the price. Stop-loss raised 105.84 → 106.48. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.78R, holding 74 shares. Stop-loss 66.91. |
| Caterpillar (CAT) · Company | **Holding.** -0.04R, holding 1 shares. Stop-loss 542.28. |
| Elbit Systems (ESLT) · Company | **Holding.** +0.51R, holding 7 shares. Stop-loss 694.12. |
| Canada (EWC) · Sector or country | **Holding.** +0.55R, holding 119 shares. Stop-loss 57.36. |
| Japan (EWJ) · Sector or country | **Holding.** -0.02R, holding 76 shares. Stop-loss 87.99. |
| Spain (EWP) · Sector or country | **Holding.** +0.21R, holding 120 shares. Stop-loss 55.77. |
| HDFC Bank (HDB) · Company | **Holding.** +4.96R, holding 51 shares. Stop-loss 27.44. |
| US government bonds, 7-10 years (IEF) · Index fund | **Holding.** -0.61R, holding 108 shares. Stop-loss 91.43. |
| India (INDA) · Sector or country | **Holding.** -0.37R, holding 2 shares. Stop-loss 53.93. |
| Defence and aerospace (ITA) · Sector or country | **Holding.** +0.24R, holding 97 shares. Stop-loss 70.73. |
| Microsoft (MSFT) · Company | **Holding.** +0.05R, holding 10 shares. Stop-loss 484.11. |
| Novo Nordisk (NVO) · Company | **Holding.** +0.29R, holding 5 shares. Stop-loss 39.99. |
| Procter & Gamble (PG) · Company | **Holding.** +2.40R, holding 2 shares. Stop-loss 171.94. |
| Royal Bank of Canada (RY) · Company | **Holding.** -0.02R, holding 1 shares. Stop-loss 193.52. |
| Teva Pharmaceutical (TEVA) · Company | **Holding.** -0.09R, holding 1 shares. Stop-loss 37.59. |
| Toyota (TM) · Company | **Holding.** -0.17R, holding 1 shares. Stop-loss 210.49. |
| Natural gas (UNG) · Commodity | **Holding.** -0.28R, holding 401 shares. Stop-loss 10.42. |
| US electricity and water (XLU) · Sector or country | **Holding.** +0.16R, holding 158 shares. Stop-loss 43.59. |
| Exxon Mobil (XOM) · Company | **Holding.** +0.10R, holding 30 shares. Stop-loss 156.60. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML (ENXTAM:ASML) Stock Could Be 21% Overvalued After Export Curbs Threaten China Sales](https://finance.yahoo.com/markets/stocks/articles/asml-enxtam-asml-stock-could-121505984.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  ASML Holding has climbed 93.7% over the past 5 years, which puts fresh focus on a simple question for anyone looking at the stock today.
- [ASML, Onto, Teradyne in focus as GF highlights trio despite chip equipment concerns](https://seekingalpha.com/news/4680302-asml-onto-teradyne-in-focus-as-gf-highlights-trio-despite-chip-equipment-concerns)  
  <sub>Seeking Alpha, 2 hours ago</sub>  
  GF Securities sees chip equipment in a late-cycle phase into 2027 and forecasts $164bn WFE in 2026, favoring Onto Innovation over ASML and Teradyne.
- [ASML261224C01590000 Interactive Stock Chart | ASML Dec 2026 1590.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXXaE5BAkFkTvBQLXLapec1p8bn2VKTie1lruft8pQP9hmTmqStJQDWPp5LOaFWkC4nDo-Pi_1UpwM1IAUgg7QmHbvM3cchPHdquA4uZ9z7K9I6v-Mj7NJTF1LGJNZddfo9E1QDfup8stR2&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [ASML Jul 2027 1080.000 put (ASML270716P01080000) Interactive Stock Chart](https://www.google.com/goto?url=CAESdQHEIkXX8hwL4c8OZ0P-SNGzYCzpxEM9p24UoavlA3OCXfoOPsbm42wzKITxwolXMsqXLuUKk6Jzvc6wwh9X0ki6dQVQi6oJZHnYYy9X2-xdhKqOaTwvUMpadZaitSKKFEiR3b-klFseXU9NVhpPoHWPogQONw&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance, 11 hours ago</sub>  
  Interactive Chart for ASML Jul 2027 1080.000 put (ASML270716P01080000), analyze all the data with a huge range of indicators.
- [ASML261211C01565000 Interactive Stock Chart | ASML Dec 2026 1565.000 call Stock](https://www.google.com/goto?url=CAESbgHEIkXX27wk7CVnO-xuvKrcrMt-zw-OdXL8o7gza1HcGZp31_6jbYdxgbhmlW-LBjiG19r8ehRYIJjj0VK7PN_UVYoqfmZkur8WGQLuGujCOMlFvk_Fs_JJwjqo3Zb8HRFMvVLBOzmdtcI-ESVB&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance, 7 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [ASML Dec 2026 1645.000 put (ASML261211P01645000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXKkH6CInu6I4TLJw81QLKTliFzd7RHAtHyA3QZRBHYoyXZoFFnKq_u--2U8PscU5FsR_zJDBibmnZqu91gW_yDd4mAHosoH-efPunBcaAYbAwIgXsuZecAL9EZaq-iXHuI5KOKKjM0E36yCnR1nK0Ni-BJQ&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  Interactive Chart for ASML Dec 2026 1645.000 put (ASML261211P01645000), analyze all the data with a huge range of indicators.
- [ASML (ASML) Faces a Capacity Test as Chipmaking Demand Outruns Supply](https://www.google.com/goto?url=CAESmQEBxCJF14NPC9aNnLwFwauoX8LDn6pCBZru_-IWB7fbRpBCFBDttIAiKWD3AH7Wp9w81mNe9a_x5T9mb0sfVr0bimXUBHae10JjZuHGaUJeUG3MI0ijxc53VutQEjD0AlCX5BRSl1xtgMFyXjAeLCUebz_BIcAluZVCJnye4G7HEk3759RVlgrf40JpDlRPgqVJxrW1Sw-qbF4&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  ASML Holding N.V. (NASDAQ:ASML) ranks tenth on our list of 10 Most Popular Undervalued Stocks Among Hedge Funds. The S&P 500's 5.6% gain in the week ended...
- [ASML Dec 2026 1440.000 call (ASML261211C01440000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX3nqpvo8D-hLaK1fvLZ26rQ4ThdUJHCtwp6wSCi4UZlrspyV7SMyi5zDbuVtrJvAhEDjLZWFdooahQvQYnnadxtPgTOGFEu0RHg02WLHdSaOxx89blVTrg5YpnUpA88M6__e9evAOtnH2tYiUAU_sbna98w&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance UK, 10 hours ago</sub>  
  Interactive chart for ASML Dec 2026 1440.000 call (ASML261211C01440000) – analyse all of the data with a huge range of indicators.
- [ASML270108P01310000 Interactive Stock Chart | ASML Jan 2027 1310.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXX7Hm0thfhx1VVORYMkLeVwJLD3i6ne4Yq8H1bYKxHj0k7qrToglHdcpRzjy3MIpcEnEz2bx9xIy8uUTkls6a3bj-epF2A-849i-7fbJmZEhJ_6ceH-4JM4DnJO7TgWzMDAewaRlBoFIXk&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [ASML261211C01020000 Interactive Stock Chart | ASML Dec 2026 1020.000 call Stock](https://www.google.com/goto?url=CAESbwHEIkXXNDhFC5c70wIclCHkQF9UZXFihw5H5NkjQHlLn7PKj9TfHBArN_3Myp0X-uyyyNYvyHPgMLFc7k0aN-rsaiU6IXpWLPswwFLz-DNUFX6MnVmOu8hWu8uiXud8umMKmew_kKpcen5mnMd_bw&gsessionid=_ksUi2ipyHF0IGkkiyQ0845B7iIr2V2NX-zm6-VjYdMnV4wDE5tqzw)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,343.40 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 1,375.97 (-2.4%), 50d 1,547.89 (-13.2%), 200d 1,595.85 (-15.8%); 50d below 200d
Momentum: RSI(14) 42.9 | MACD -59.012 vs signal -68.563 (histogram 9.551)
Returns: 1d +0.7% | 5d +0.8% | 1m -5.7% | 3m -22.3%
52-week range: 1,015.43 - 1,989.44 (now 33.7% of the way up)
Volatility: ATR(14) 60.16 (4.5% of price) | annualised 20d 56.0%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 517.87B
Valuation: trailing P/E 33.06 | forward P/E 20.99 | P/B 1,153.74 | PEG n/a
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
Price target: mean 2,078.83 (+54.7% vs last close), range 840.64 - 2,857.14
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

- [Would You Love To Own Caterpillar Stock At A Discount?](https://www.trefis.com/stock/cat/articles/632107/would-you-love-to-own-caterpillar-stock-at-a-discount/2026-12-08?from=home_actionable)  
  <sub>Trefis, 1 hour ago</sub>  
  For questions about this article or underlying research, email help@trefis.com.Caterpillar (CAT) shares have lost nearly half their value since the end of...
- [Is Catena (OM:CATE) Priced About Right After Its Five Year Slide?](https://finance.yahoo.com/markets/stocks/articles/catena-om-cate-priced-five-061259112.html)  
  <sub>Yahoo Finance, 9 hours ago</sub>  
  Catena has delivered a mixed ride for shareholders, with the stock edging up over the past year but still showing a decline over five years.
- [Caterpillar: Healthy Backlog, Strong Earnings Growth And A Compelling Valuation (NYSE:CAT)](https://www.google.com/goto?url=CAEStQEBxCJF1xBhRgeHkKDuEPkWVjWeGXFdE5DI-PF2xJoKdL3pYpy5rnp4HrToA__LSW5UA4PoDaPAdx2X8uL681tZiB4BHqMj3-c0Lsp8xYcMLSTa6LdQp2ShXabDdMgpz32bm89oJ-cXvv4NXN3J86xMB6NqFWyFngTPYh60Dl3uz46nAALOLimm1t1lglhuah0rsJhdXHLiPMPwcKMmF2HmM5G4jwX8Pl3BjeXgswsBlpZiPpyt&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Seeking Alpha, 11 hours ago</sub>  
  The bull case for Caterpillar: its $78.1 billion backlog and power-generation expansion support earnings growth at a discount to historical valuation.
- [Caterpillar Inc. (CAT) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXvkjLoNQ9H4C2qAjlNhU5AdUb0IxZMHS7tIBWhzAtRqzhXXqiOFV1zM6AlRAUKggsuorQ5A-Yl0KweoKRwCngNGh169BIzch-_nujfGKUz00zig3mq2gaxnQicLTt&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Yahoo Finance Australia, 21 hours ago</sub>  
  Caterpillar Inc. (CAT) · -1.50% · 0.91% · -37.66% · -1.60% · -6.55% · 175.66% · 35,039.11%. Key events. Baseline. Advanced chart. Loading...
- [Caterpillar (NYSE:CAT) Share Price, Forecast & Analysis](https://www.google.com/goto?url=CAESawHEIkXXIRx24LFgJEa-98OYs9n_2kGkkU-ASsqtk20MwkZq-kuCaLk2SSSssE3-I45HHvekaXKp6QM730ZFx-Vz4Rg6E6F3a8R7LC_SvUFdRbnfc5joEM0qVw8SWl34JuU5J8M9pRiUjoP6&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Stocks Down Under, 18 hours ago</sub>  
  Explore Caterpillar (NYSE:CAT) share price, stock analysis, financial performance, valuation and analyst price targets on Stocks Down Under.
- [Token Cat Limited (TC) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYQHEIkXXT7a8_281w4c7bzuggHdLnnHoVSq7xHkTHSqQT539K-XMaupwUE-mo0OZQG_-FVMdm9XHofQmLjvQPpKiSFLEaYRN3PszsH_kiNFLBeLk9iIU1WV2PNL6-RnLD78&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Token Cat Limited (TC) · 7.50% · -11.93% · -91.79% · -89.50% · -95.90% · -99.91% · -99.99%. Key Events. Baseline. Advanced...
- [CAT Dec 2026 770.000 call (CAT261224C00770000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXEAjuRMb93im0Ch840D05c8sLaocFNGZaR0YBA8UnPYhYZ27MuvFBGNSa1r9q12ihx48dLQ-q79EP9hhnyOzd7A3K26PJUDQ_JuamBf1kD8aN7uYNlKs5QzMS051MJbkMSuQy2Eo3Mv6T1iLyySfsNqFr&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Interactive Chart for CAT Dec 2026 770.000 call (CAT261224C00770000), analyze all the data with a huge range of indicators.
- [CAT Dec 2026 980.000 put (CAT261211P00980000) Stock Historical Prices & Data - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXXmeD9bU-kzM9gWH-Cp3SRlfaNgFNiCdK7h7JnF-u7Jr0tDN0Xecw320NSAmcyQmPQVUzhwuaTqAtPzjPLHVexk7beX_3ayePrQdrCB48HORzXkFQQkINuPgNH_kjXiPad82XyA3QfToiUpA9qOOW_d7M3C5A&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Discover historical prices for CAT261211P00980000 stock on Yahoo Finance. View daily, weekly or monthly format back to when CAT Dec 2026 980.000 put stock...
- [CAT Dec 2026 390.000 put (CAT261211P00390000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXC51A7oj2AMrx1UVhNK7CJV0OPS_o7Ao4OSmAuNKNFhnBhHhqnOzOyaYyKUNor7Xu-w4_VtySNO2gVSS9DRa9PDpLZYSvbtei_wlogqgBdGiDac9cLftcOWf0-agakyFxPHw2bnKpYFOtkgP9&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest CAT Dec 2026 390.000 put (CAT261211P00390000) stock quote, history, news and other vital information to help you with your stock trading and...
- [CAT Dec 2026 585.000 put (CAT261231P00585000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXC036mOYmTFM-tQwsPEWVkxrtHecwi2_ufRLUGWG-dZEMJdvQShzVUX6hWNr-8J8J_-YN0GZMjkaj1Y_6jwU3cI_2KiB9Vqdt3JhAKMkhGTz6fLaqo213FzHlUTEDAkY_e6rcffjmSXct6GOh&gsessionid=gAal1E7Vz45ntrvzaLiVGWEyAN9fKDdh19nES-0jjiTvWJddyKS8xQ)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest CAT Dec 2026 585.000 put (CAT261231P00585000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 558.80 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 569.31 (-1.8%), 50d 662.32 (-15.6%), 200d 793.74 (-29.6%); 50d below 200d
Momentum: RSI(14) 40.3 | MACD -21.588 vs signal -29.806 (histogram 8.218)
Returns: 1d -0.9% | 5d -5.3% | 1m +0.0% | 3m -31.5%
52-week range: 510.45 - 1,064.90 (now 8.7% of the way up)
Volatility: ATR(14) 24.84 (4.4% of price) | annualised 20d 49.0%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 255.70B
Valuation: trailing P/E 21.93 | forward P/E 17.38 | P/B 11.90 | PEG n/a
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
Price target: mean 807.26 (+44.5% vs last close), range 575.00 - 1,027.00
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
  <sub>Yahoo! Finance Canada, 14 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 1.26% · 5.51% · -12.53% · 24.39% · 48.62% · 360.21% · 17,905.75%. Key Events. Baseline. Advanced Chart. Loading chart for...
- [Why Is Elbit Systems Stock Trading Higher Today? - Elbit Systems (NASDAQ:ESLT)](https://www.benzinga.com/trading-ideas/movers/26/12/63945587/elbit-systems-lands-150-million-deal-to-advance-battlefield-connectivity)  
  <sub>Benzinga, 3 hours ago</sub>  
  Elbit Systems Ltd. (NASDAQ:ESLT) stock is trading higher in Tuesday's premarket trading after the Israeli defense technology company secured contracts worth...
- [Elbit Systems Ltd. (ESLT) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXRpb4o1E03e_YZXV8pmhFgQhx6E6g5-IoTe7JsYhNanFpddlSRqNtYZggojH9BTDp6SzsrE3uPyQkvVKXlPjBB5v_28jgVfIILRu2D7ObjHUkY4XwxWvPpa_LAPykjA&gsessionid=OGQtA01WxEUWLWLHp5_OOyHxEYpbNc99DnlwInDszdl8ObAUXzdziw)  
  <sub>Yahoo Finance UK, 17 hours ago</sub>  
  Elbit Systems Ltd. (ESLT) · 2.87% · 5.51% · -12.53% · 24.39% · 48.62% · 371.85% · 17,905.75%. Key events. Baseline. Advanced chart. Loading chart for...
- [About $150 million in contracts cover radios for battlefield communications](https://www.google.com/goto?url=CAESsQEBxCJF10AxT7MKPg-OfZxy4W5LKVtEDBt6IOol4PBHfiXOHbfB301yGQxJ221Cyda3vMSdP7cqF4E44E0WSWWCtL3UHk7TozbjqXXSTW9l5DwHcLVQDKGkb_NtyEOmWfSV0MhG4BxbcnHJUGh2q1RjOfqB_Vu_BNaJitSZDjc0kjiouLrY-yqutVBoCzZU2uJUq2RSmYt3Psb7q70YJ6neOLQg2-gBST3YgyxMSUaUtX8&gsessionid=OGQtA01WxEUWLWLHp5_OOyHxEYpbNc99DnlwInDszdl8ObAUXzdziw)  
  <sub>Stock Titan, 7 hours ago</sub>  
  Elbit Systems (ESLT) was awarded tactical communications contracts worth approximately $150 million in total to supply an international customer.
- [Elbit Systems awarded $150M to supply advanced tactical communications solutions](https://www.google.com/goto?url=CAESvQEBxCJF14jaQFS2XRaYheAG7KbEPSptitZ7byUl7zGGIKWMziNeUNiRTsmuZzYwYwh2z-XFhMa0U4iZx0lg8xfMvupmwVIV7TUCt6vYlS2C9tyFWZzUVOrTmr-P9wq2GZ5gY3M5xsS9D9xYuAdECAgF-d7N8jGnAp68NYUpGtfkpyOvpXGa12NrljM48iDl6XRwLdMgbOGvMNEwtD7tNv1_BwkbY3YZVaY0PjlSUnXsdQGGGzA1oQuktP_Bblo&gsessionid=OGQtA01WxEUWLWLHp5_OOyHxEYpbNc99DnlwInDszdl8ObAUXzdziw)  
  <sub>TipRanks, 4 hours ago</sub>  
  Elbit Systems (ESLT) announced that it was awarded contracts in an aggregate amount of approximately $150M to supply advanced tactical communications...
- [Elbit Systems Wins $150M Contracts — CEO Sees Role In Shaping Future Of Battlefield Connectivity](https://www.google.com/goto?url=CAESnQEBxCJF1z5BP0Yahij1eSrxs-GGWDiyiVNbvKr3xY-def9eShl7L3vbmLc-ZL6FQqorPoy6tkZNaqHZYQpcRY-d8f2oszM0s0QSyIINxU-bj75dyXx8MHli0KafCUnH6Bwn2QoSFrMK9670OEqpc_70mMObXDFxv90vX2vba7LlOPEEbLesCJveym5EnVTDjSmFu1j0ChCmZA9SE5s1&gsessionid=OGQtA01WxEUWLWLHp5_OOyHxEYpbNc99DnlwInDszdl8ObAUXzdziw)  
  <sub>Yahoo Finance, 3 hours ago</sub>  
  The company will supply its E-LynX software-defined radio (SDR) solutions and a next-generation High-Capacity Line-of-Sight (HCLOS) radio system based on...
- [Elbit Systems stock wins $150 million communications contracts](https://www.google.com/goto?url=CAEStwEBxCJF1_EeKHScH_Jcv7bdOlL8Vhd1b5ai9T13U-56farhMP_N10_Q90UW0jJfL2fLCFUHn-AoTEe4rEXaayJFtz2xMSd1tMMBHyjYygzAb6qmTnRQXHTlmT8TTPsmFmXa-MOUJhg38zoi5AAdMvF-6Xhg0Ms2ybNzOlDegR-9PNLblGDoBlXuTUW0iKpIwcDMX6p6nshHxlOua742Fou5FKGOJsB4fPaSBnkCSy32YZLos3l5KH0&gsessionid=OGQtA01WxEUWLWLHp5_OOyHxEYpbNc99DnlwInDszdl8ObAUXzdziw)  
  <sub>ad-hoc-news.de, 5 hours ago</sub>  
  Elbit Systems stock secured a major tactical communications award from an international customer. The work spans five years and includes advanced radio...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 734.54 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 703.13 (+4.5%), 50d 713.36 (+3.0%), 200d 785.60 (-6.5%); 50d below 200d
Momentum: RSI(14) 55.5 | MACD 1.668 vs signal -5.034 (histogram 6.702)
Returns: 1d +2.0% | 5d +3.3% | 1m +7.6% | 3m +2.8%
52-week range: 485.24 - 1,014.33 (now 47.1% of the way up)
Volatility: ATR(14) 22.53 (3.1% of price) | annualised 20d 42.0%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 34.44B
Valuation: trailing P/E 51.76 | forward P/E 36.06 | P/B 7.53 | PEG n/a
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
Price target: mean 837.33 (+14.0% vs last close), range 739.00 - 935.00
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

### Alphabet (Google) (GOOGL) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Google Is Securing Anthropic’s Rent. Why Anthropic Is So Important to Google... and GOOGL Stock.](https://www.barchart.com/story/news/9184439/google-is-securing-anthropics-rent-why-anthropic-is-so-important-to-google-and-googl-stock)  
  <sub>Barchart.com, 2 hours ago</sub>  
  Google's partner TeraWulf will issue bonds worth $5 billion for a data center to be leased to Anthropic.
- [Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis](https://www.investors.com/news/technology/alphabet-googl-stock-quotes-company-news-google-stock-chart-analysis/)  
  <sub>Investor's Business Daily, 20 hours ago</sub>  
  Alphabet (GOOGL) Stock Quotes, Company News And Chart Analysis · IBD STAFF · Updated 01:39 PM ET 12/07/2026. Alphabet Cl A (GOOGL).
- [Why Meta stock is beating Apple, Amazon, and Google as investors rethink the AI trade](https://www.google.com/goto?url=CAESyAEBxCJF16Zi7kqmSLZLbS9TXR48vp9NLQ_4CjAcYNxDrWirxMyf755vIwbyzDmIFU2Jip-sAj8MS2X2B2Jp95X75CZlGAtCe6miB4oXC_WpBX9PWSprF2nedHOfLI8vdh4UjhBRGFmSQlmfvvuj3EmqAob6zTt2HkjW6QtHP3H285JVZEzEzCg52zM3_8a_0Zmr5wNneSkLbCR9MDVEh3bW5a5ZomMSRyuMBqWfL650Taw0L2B40Bn7BFbRLDLdotgnbZm2u44sLA&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  It looks like Meta (META) is the year-end trade to make if you are still an artificial intelligence bull. While investors have spent recent weeks obsessing...
- [Alphabet (GOOGL) Stock Chart & Technical Analysis](https://www.google.com/goto?url=CAESYwHEIkXXkqE1Nfe_nLA_sRuYKaV_Cfi21jprVt1_Sx4c_YnrzWjymeuS5fYWcHuPCeHTdrZTrXVEyOt_xPJSM6KpGX6TwXviwWNmIzm_-GEAjtRjmoSUOXiLHHH5M8rEiGhPAQ&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Stock Titan, 3 hours ago</sub>  
  Alphabet (GOOGL) stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [Alphabet Stock Moves Higher: What's Happening?](https://www.google.com/goto?url=CAESowEBxCJF14sQ1TvulhV-24_II5UB3KrcASirEb02WTRl_hzGuzpULT9vyXjctEUnkEyBO-uCJpVqQtWV9p6k4Vu6i7LqJksp86M68XoTPdXtOnokGlby8fQVFHGBUPwY3I36BHMlD1pgrczRT91CiR6hc68mhJNNPZVlCo4SDPmH2Dn7HUiWeF6JBMQWQpp_OIgojqNSKMrol9hQSH2K-CynR4LD&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Benzinga, 21 hours ago</sub>  
  Alphabet Inc. (NASDAQ:GOOG) shares are rising Monday. The company's drone arm, Wing, is expanding its DoorDash partnership to more U.S. cities next year.
- [Alphabet (NASDAQ:GOOGL) Stock: Google Cloud Surges 103% as USD 0.22 Payout Nears Its December 7 Ex-Date](https://www.google.com/goto?url=CAESxQEBxCJF18xIZqCkTv-BbsjD8oSs4-wPkBNQZYvo0raVB7HmxNeE_xiCq9CSloEwXUP7x7GPPIWulsvGhbkV6cUNg3ttLAMhwdpf2-pOP4tffvUoql27xM9tEUq-41-xKQV6HzrnK2s8vSH31zXShpl-P8ZoNP9LmwHBNQZvdRXZ3tNVLgz-r86SXkwtJNhP09Ep6Wm1L2ImQolVJeo-3XrLu1H_EZiOeBTWVxWNNWxOTLqc6rUiGUI8tlL0h5T7SnaM7lXJdw&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>kalkine.ca, 24 hours ago</sub>  
  Alphabet (NASDAQ:GOOGL) Stock: Google Cloud Surges 103% as USD 0.22 Payout Nears Its December 7 Ex-Date.
- [GOOGL Dec 2026 292.500 put (GOOGL261209P00292500) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeQHEIkXX1Pz5P4uAd3qXxTJyn4hZkeqBFfOoFsARcbm0BlPd7SsPWFJyJ4qi7uF-srTaygXfPg1dgeMUa2c2YGNjtQw7Q9_QYgtCAJ4xba-SbcC1vj4lx2QOvvPcI8Ck6CkWZSr0jd01HCq8HlRHOW7rDfF9qZ79x5k&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Yahoo! Finance Canada, 6 hours ago</sub>  
  Interactive Chart for GOOGL Dec 2026 292.500 put (GOOGL261209P00292500), analyze all the data with a huge range of indicators.
- [GOOGL Dec 2026 272.500 put (GOOGL261216P00272500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXkN7rIaKW_wpod7DYGJxiPsLWZ3J47Fx0uz9JipvZX8V7CGIUT2obLTjUU9PPBPmx9Pq20BQtZHt9A0tNV6AiEewqnFERVFiagZJXmbqQxUuGyevdR_2QsikeGyUdjbgbl39HgyrEvhRV9MLjQHc&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Find the latest GOOGL Dec 2026 272.500 put (GOOGL261216P00272500) stock quote, history, news and other vital information to help you with your stock trading...
- [GOOGL Dec 2026 275.000 put (GOOGL261209P00275000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXY_FZOrLN-Xmupd0r0hb1CWbo09NKP0zas75X-yixM58pTnhDGaJZiUy6k8Tq_jr3CHp6m8jrhQeEV47sz0vEpqng3dJqDOme_bUnAb1wJ4meQaGsAXDso9VZHpcGMMLWD5mrOQjm2lFYKZtX1kU&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest GOOGL Dec 2026 275.000 put (GOOGL261209P00275000) stock quote, history, news and other vital information to help you with your stock trading...
- [GOOGL Apr 2027 335.000 put (GOOGL270416P00335000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXAfx5ubitWxa1pRThQaZannKbfohOjajDFOE_sRMEVLFJu9oQUXAnKa5-EUCeBJjphyiu3EDopFrzTpLn8NBbGKu8cr2MxJiPsGsUdFAfaAVte5Ma-76f-0PZvL8S-Hk1TtpIWFR_IToMY3VIC18&gsessionid=qq8cjRKaDvbafU1KmoLl2gKkRWqWFxmvUTIYbWhz-Lxq_kZortlFYg)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Find the latest GOOGL Apr 2027 335.000 put (GOOGL270416P00335000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 288.70 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 285.46 (+1.1%), 50d 309.15 (-6.6%), 200d 335.59 (-14.0%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -4.384 vs signal -7.071 (histogram 2.686)
Returns: 1d +0.3% | 5d -3.8% | 1m +1.4% | 3m -12.7%
52-week range: 265.29 - 402.62 (now 17.0% of the way up)
Volatility: ATR(14) 10.27 (3.6% of price) | annualised 20d 46.5%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.55T
Valuation: trailing P/E 15.08 | forward P/E 18.88 | P/B 5.38 | PEG n/a
Profitability: profit margin 50.0% | operating margin 33.3% | ROE 44.3%
Growth (YoY): revenue +24.7% | earnings -26.2%
Balance sheet: debt/equity 22.2% | free cash flow -1.16B
Risk: beta 1.20 | short interest 1.3% of float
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
Consensus: strong_buy (mean 1.39 on a 1=strong buy to 5=strong sell scale, 54 analysts)
Ratings: 11 strong buy, 42 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 394.39 (+36.6% vs last close), range 300.00 - 500.00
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

- [HDFC Bank Limited (HDB) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/HDB/)  
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  HDFC Bank Limited (HDB) · 0.85% · 13.33% · 21.70% · -21.82% · -20.24% · -15.33% · 3,829.66%. Key Events. Baseline. Advanced Chart. Loading chart...
- [HDFC Bank Limited Reports Change in Senior Management Personnel](https://www.nasdaq.com/articles/hdfc-bank-limited-reports-change-senior-management-personnel)  
  <sub>Nasdaq, 2 hours ago</sub>  
  HDFC Bank Limited announced that Mr. Rakesh Singh, a member of Senior Management of the Bank, tendered his resignation to pursue other interests.
- [HDFC Bank Limited (HDB) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXUfDZ8sLOGSkdPK3BszljkKbdy0elaZb5RL_n4fPCeinJZwUO8PLdqeUD4qphATPKN3bhYl5awpIVOoKX8E5mUeRV7DY6zalAWz7ZpcbmEn3SNM7EDFYGxE5Wxi-R&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>Yahoo Finance Australia, 11 hours ago</sub>  
  HDFC Bank Limited (HDB) · 0.85% · 13.33% · 21.70% · -21.82% · -20.24% · -15.33% · 3,829.66%. Key events. Baseline. Advanced chart. Loading chart...
- [A member of senior management at HDFC Bank (HDB) has tendered his resignation, effective Feb. 28, 2027.](https://www.google.com/goto?url=CAESpwEBxCJF19jXHqDW__mxd4VJ1bVjEh7gqifPEzuLhhhMKUQ2_F7XtRQKmxrhLEaE7XROKCRG4WWUCy2vtISRFN8etpiC0yxiKFTyn2t8KCfDflnIHQUDY5H5PhhpMAGMz65OfopkVRrNRGr8gMAbrjZYSC_nA5icStaj00_45H_dO8flWnA-UKv-V6vFxeuhkfzoargccKPXhnupRc-V7jbSWqoIxSRGfg&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>Stock Titan, 4 hours ago</sub>  
  The bank said Singh is leaving to pursue other interests. His resignation from senior management takes effect on February 28, 2027.
- [HDFC Bank (HDB): Senior executive Rakesh Singh to resign effective February 28, 2027](https://www.google.com/goto?url=CAESiQEBxCJF1xVFPLH-9a0HXYOndLoTnjlOaRP7OZ0sPHEtlNTfq1x4DqwivrhRzB0sNnk0DIB3ydm6X_7HsJfnq6OgCFvk3vISJbrwcL24mHXPbjz218sXMG-g886ijlK0bMKc3514pTUZENUMyuHZwHtP3Ui5Z7zngqk0XHLmw-Uxuf9LVc662jDfCw&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>Quantisnow, 3 hours ago</sub>  
  Exhibit 99. December 7, 2026. New York Stock Exchange. 11, Wall Street,. New York,. NY 10005. USA. Dear Sir,. Sub: Change in Senior Management Personnel.
- [HDB Financial Services to host analyst meet on December 15](https://www.google.com/goto?url=CAESqAEBxCJF1-jfO0o6_E9dhKLXyExIJseOkkLZ5B_9ELlr2tMWeRnfv7VX72Koz1AdGGdsyJLqFxmfBYcBaIGW91_kRqrNXJHK_R5glMS8ULFyG9TVbR7KZlC1QSFsOZy9iTzb0VZScK8IMZD12D0P2rrvgKEib6w5592teDWfP9nSfs8leuok5eHqXDydkGVJ08M050e0e73ZlS6c83NnTnjGfEtDliZ6N-0&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>scanx.trade, 3 hours ago</sub>  
  HDB Financial Services Limited will host an analyst and institutional investor meeting on December 15, 2026. The company filed an intimation with stock...
- [HDFC Bank Limited (HDB) Faces Margin and Leadership Challenges: Can India’s Banking Giant Regain Investor Confidence?](https://www.google.com/goto?url=CAESlwEBxCJF15-KWYuzD5CTKfN6CtRdnLHh0yHJJayI1a-uTee-i1sCPNtWhs9asOxlH2t_I9krnuMikp838kp6o4GuMnWhOHaGgHJ5NQc1NyknT3ati031K2WcozlN30hej7iut5ahpet4057oXmSLsPF23H6ICWnFh5wCzbbAghAJ1HmvZE7BRLmmOaMgwNcAcINaACmxBwBJ&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>Yahoo Finance, 23 hours ago</sub>  
  Sustainable Growth Advisers (SGA), an investment management company, released its third-quarter 2026 investor letter for its “International Growth Strategy.
- [David Driscoll’s Top Picks for Dec. 7, 2026](https://www.google.com/goto?url=CAESkwEBxCJF11fJgKmXs_UNMg_qqb9ryWQwfsWHLdkIYPuJsYgAP38T2RJLJd7kq99ZEyQuId0XQiwzeyCvFTGDZddTV84jdiQ01q234KyOKLrQqit5v3A1WKlfInuY-D9PZhzkcSODgmLJ2coTzn3DjphJViSgPJkLBBQA8EYmYMWU8pvVIrwH1zi-1ZL9kXU4KbVRsng&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>BNN Bloomberg, 20 hours ago</sub>  
  Top Picks from David Driscoll, Founder, President, CEO & Chief Investment Officer, Liberty International Investment Management.
- [HDB Fairly Valued by DCF at $30](https://www.google.com/goto?url=CAESgAEBxCJF1-Apceov9q9UGxSLjd37s54lCMzCUjN19G5EA388wWfN7o325Q7CP5X6o6dliv0TKvo6FC5VvDzjyLMxiM03SmivAcUOmtHsh1TjLW7D0uTIZ1qtSdCPxZItrBa8ZneQRZ9J1-pC7sh7uw4pLgCU-oAoPWtaYBOBx1zDKA&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>GuruFocus, 2 hours ago</sub>  
  We ran a discounted cash flow (DCF) analysis on HDFC Bank Ltd (HDB), which trades at $28.49 with a market capitalization of $144682M. The.
- [India Avenue Equity Fund Active ETF (IAEF.XA) stock price, news, quote and history](https://www.google.com/goto?url=CAESZgHEIkXXYNy8HdSzp1Zx2TXOaSMy0Z-tEk39htff7JfWQsQxLuGE-m2L6bZni0n6uGs2kbzKIBWG-mNgjPUqd94bPFA_NMdXbdop4jQTAty7SVnruz0FM1Jk0t4ZXj7cl3ceknYFMQ&gsessionid=jYFQKsMFfbI9nMDpYjDITowIIneZYOp4qCTXKK5MCzdqMsldHk2SKg)  
  <sub>Yahoo Finance Australia, 17 hours ago</sub>  
  Find the latest India Avenue Equity Fund Active ETF (IAEF.XA) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.58 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 27.33 (+4.6%), 50d 24.62 (+16.1%), 200d 24.99 (+14.4%); 50d below 200d
Momentum: RSI(14) 70.2 | MACD 1.187 vs signal 1.207 (histogram -0.020)
Returns: 1d +0.3% | 5d +1.2% | 1m +13.7% | 3m +29.5%
52-week range: 21.36 - 36.54 (now 47.6% of the way up)
Volatility: ATR(14) 0.63 (2.2% of price) | annualised 20d 24.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 147.07B
Valuation: trailing P/E 18.44 | forward P/E 19.88 | P/B 11.38 | PEG n/a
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
Price target: mean 31.80 (+11.2% vs last close), range 26.20 - 36.00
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

- [JPMorgan (JPM) Stock Could Be A Bargain As Settlement Questions Linger](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fjpmorgan-jpm-stock-could-bargain-101153324.html&c=16528560830842585359&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  JPMorgan Chase has delivered a powerful long term run for shareholders, and with fresh headlines around legal settlements, AI lending exposure and a planned CFO change, the key question is whether ...
- [JPMorgan’s Stock Needs Its Returns “to Last for Good.” Here’s What Happens if They Slip Back to 2022’s Level](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fjpmorgan-stock-needs-returns-last-133526035.html&c=1184801645999795745&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Key TakeawaysThe Fed is expected to raise rates on Wednesday, and an r/ValueInvesting post argues that JPMorgan’s price needs a return on equity of about 17. 3% “to last for good.
- [Morgan Stanley cut its JPMorgan target - if JPM is in your retirement portfolio, pay attention](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmorgan-stanley-cut-its-jpmorgan-target-if-jpm-is-in-your-retirement-portfolio-pay-attention%2far-AA2j6uXL&c=3682998809355050057&mkt=en-us)  
  <sub>FinanceBuzz on MSN, 12h ago</sub>  
  Morgan Stanley lowered its JPMorgan price target to $367 and cooled on big banks. Here's what slower growth could mean for your dividend and retirement plan.
- [JPMorgan Chase raised its dividend 10% in September. Should you buy the stock 13% below its high?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fjpmorgan-chase-raised-its-dividend-10-in-september-should-you-buy-the-stock-13-below-its-high%2far-AA2j2QkO&c=3770462741139754208&mkt=en-us)  
  <sub>The Motley Fool on MSN, 30h ago</sub>  
  There have now been 16 straight years of dividend increases for JPMorgan Chase.
- [Is a Financial Bubble Coming? Analyzing Whether Now Is the Time to Buy US Financial Stocks, Which Have Fallen Up to 30% from Their Highs, Using Data from GS, JPM, BAC, and BLK](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2fnote.com%2fgood_swan8421%2fn%2fn0b0aac34fe56%3fhl%3den&c=3660683210371134475&mkt=en-us)  
  <sub>note, 31h ago</sub>  
  Discussions about an AI bubble are concentrated on semiconductors and data centers. However, there is always a "side that provided the money" behind a bubble. The banks and asset management firms that ...
- [JPMorgan Chase Drops Below 5% Substantial Holding Threshold in Clarity Pharmaceuticals](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2fkalkine.com.au%2fnews%2fannouncements%2fjpmorgan-chase-drops-below-5-substantial-holding-threshold-in-clarity-pharmaceuticals&c=9368639983054678339&mkt=en-us)  
  <sub>kalkine, 17h ago</sub>  
  Clarity Pharmaceuticals (ASX:CU6) has received a substantial holder notice from JPMorgan Chase & Co. and its affiliates disclosing that the financial institution has ceased to be a substantial holder ...
- [Prediction: This Will Be Nvidia's Stock Price by Year-End 2027 (Hint: It Implies a Big Move)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b18172b046140a78d289cf447b933b3&url=https%3a%2f%2fwww.aol.com%2farticles%2fprediction-nvidias-stock-price-end-094601000.html&c=12757502983863921414&mkt=en-us)  
  <sub>AOL, 13h ago</sub>  
  Importantly, Wall Street has repeatedly raised its expectations for AI spending. JPMorgan Chase reports that consensus 2027 capital expenditure (capex) spending forecasts for the five largest U.S.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 312.89 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 325.45 (-3.9%), 50d 331.61 (-5.6%), 200d 325.70 (-3.9%); 50d above 200d
Momentum: RSI(14) 35.9 | MACD -5.357 vs signal -4.720 (histogram -0.637)
Returns: 1d -0.6% | 5d -3.5% | 1m -6.5% | 3m -11.8%
52-week range: 282.84 - 365.18 (now 36.5% of the way up)
Volatility: ATR(14) 6.83 (2.2% of price) | annualised 20d 21.4%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 830.91B
Valuation: trailing P/E 13.12 | forward P/E 12.19 | P/B 2.37 | PEG n/a
Profitability: profit margin 34.6% | operating margin 44.8% | ROE 18.0%
Growth (YoY): revenue +10.2% | earnings +9.9%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 1.03 | short interest 0.9% of float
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
Price target: mean 373.12 (+19.3% vs last close), range 312.00 - 425.00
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

- [Is Trending Stock Eli Lilly and Company (LLY) a Buy Now?](https://ca.finance.yahoo.com/news/trending-stock-eli-lilly-company-130005073.html)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  Recently, Zacks.com users have been paying close attention to Lilly (LLY). This makes it worthwhile to examine what the stock has in store.
- [Eli Lilly Stock: The $100 Billion Question Every Investor Should Be Asking](https://247wallst.com/investing/2026/12/08/eli-lilly-stock-the-100-billion-question-every-investor-should-be-asking/)  
  <sub>24/7 Wall St., 56 minutes ago</sub>  
  Eli Lilly (LLY) earns a BUY with a $1,590 price target, 12% above its current price, as analysts expect revenue to top $100 billion in 2027.
- [Eli Lilly Raises Dividend 15% As Profits Soar](https://www.google.com/goto?url=CAESpAEBxCJF157CkoJrABCvSLiMcRUZukMK1B_RGKVC8YC_0UAPHstwGIEq_Wq2BABa_3dUnKdeLk0zGjfa2b_bDR3foAatCe8S279jAN9Hsg52GGw0irNTpTPRzguDAk8RgEXnxPb58RSU5DSV0hOFu3hgokor7_6_V6I5ms-dDDgPkNajp5KmR5_ondbtfBoYDlZWgCrzd8m5u8n3VWruzY1ylor2Cw&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>TradingView, 47 minutes ago</sub>  
  Pharmaceutical giant Eli Lilly (LLY) is raising its quarterly dividend by 15% as profits from sales of the company's weight-loss drugs soar.
- [ETFs Are Buying Eli Lilly (LLY) on Dec. 4](https://www.google.com/goto?url=CAESiQEBxCJF1xnal8hwgoGArnXUD0HEuS5xtuYsHHijEV_Ss6f_TrPoPa1wSDOHG-QT69y_6huY8ZaYLXFMZVPxoNthtRubWnwejOyJExlRJo8VptY-82ePUK1lUmvzePjUAavZ_yz0tRegy7FzmgYg4PdLpiFnsea9fN4kPwWacg3tWHZdmKHPImuf9A&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>GuruFocus, 3 hours ago</sub>  
  SPY led the move, as ETF activity turned to net buying of $40.8 million in Eli Lilly (LLY) last Friday. Fifty ETFs were buyers against 14 sellers. That…
- [Stock Split Watch: Will Eli Lilly, Trading at More Than $1,400, Make the Move in 2027?](https://www.google.com/goto?url=CAESuwEBxCJF185b_cvJqlTGFDj0fybmbEK4073H9fDYw0VOubMzddGBGI3MBEtuum5S9oa7n0se5LdMElVS9ZQSN9RFclpGKko1QStCRuuvYfQcLeCnRgddf_8L0G1zNo01bEhKvRRJGXQ3e2Gr31GwfHzwMwuZmbLu90mzx5QkNjbB1hIXyh8HZv5369Z9vt7p-1ryr888jS97TZL1Szliyj_jSHfU1V40Jak8GLExT3FuxoghPJXW-n9cAiu0&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>The Motley Fool, 4 hours ago</sub>  
  Investors looking for safety and those looking for growth have turned to the same stock in recent times: Eli Lilly (LLY +0.31%).
- [Eli Lilly Stock Nears Recent Highs: What's Next for LLY? - Eli Lilly (NYSE:LLY)](https://www.google.com/goto?url=CAES0QEBxCJF1z5AuaI9KqubCpNsAVfy7V2J_c_iUuZa4h7HPDUlp2Yjm_Z-W6H2c7BYz7N9fbIEs6SwWzxTuO9WCftEdXVl_1_JRDB6O5FrtuPmPwmBgXnJDB217_Ei5gQ-A17CkYN34bYuYqXBw78q0TZby4eXCs-6JdpB6m-y_fiLM06t8XobGcygl-ikUeCUzfkR8CLc9LUV50ajSC7qeuHs3dkIuj2152gpvjGa5gSOgPTjGqLNBH0D4Adx3nUyQ-t6GNL15po1cXUawqzhq2Ulmw&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>Benzinga, 20 hours ago</sub>  
  William Blair initiates coverage on Eli Lilly with an Outperform rating, highlighting its expanding obesity platform and diverse drug pipeline.
- [LLY Stock Wins Analyst Support With Retatrutide’s ‘Triple Threat’ Potential After It Beats Zepbound in Late-Stage Trial](https://www.google.com/goto?url=CAES8gEBxCJF17llBTH8onb3KHbAEUOBSn_BJeaXcfaXoJpVsOYy7xHSTma8Vruv3by9d4COw21mkIOBuPmzTvbSbW_2chycEstqlkxXGYYHCKbn72uproauEWA5AHXpS7PDvVaH-1eoLJdW54piipRBkAaJFmi0YSyUUO1lPrCHUhNuVAB49FnGvbJHv6CppJ2gHalsog3fSEBMMeff66rNDyWOfGZxCTc_495JJijN0J5eF8ROv5tH32fZ-AXVmi-1lNj0sQt4cMEulYWQYO-SJGGS3M2hAo6VvKzZQAuQOMaOmXHmB-kVs5Rp-UZOslTUF2hD4g&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>Stocktwits, 22 hours ago</sub>  
  BMO Capital Markets highlighted the superior weight loss of retatrutide versus Zepbound in obesity and Type 2 diabetes, saying it reinforces the drug's...
- [LLY Dec 2026 1100.000 put (LLY261211P01100000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXRjU261TTaCYxUcVYLE7HoNw7zwzml1Ij1TyFSeZXu2RpGFbuT5XZPa8XKp1ljAK8hrV7mz7wlwbp4y5r_cUun-CGTbUYGh19u1PIx96S4nWs2xy_NKurjlzdnBVxwwTJFOD0P-eE-EYcPlah4w&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>Yahoo! Finance Canada, 5 hours ago</sub>  
  Find the latest LLY Dec 2026 1100.000 put (LLY261211P01100000) stock quote, history, news and other vital information to help you with your stock trading...
- [LLY Jan 2028 840.000 put (LLY280121P00840000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXR0OlM_CvwaEGxaQ95zh_OihFkXxZwwdoP06WOtDfvQk1JLWmG_Xfe9IZnM16t_M3CYr2pL9wraYb0hXIV53XdtVCw-PBL4wnAfzLqqMqsFt1mrZwBEkcL4-_UBVa9QPBJqeRbJykFX4WPJeBI_WTTCYZsA&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>Yahoo! Finance Canada, 4 hours ago</sub>  
  Interactive Chart for LLY Jan 2028 840.000 put (LLY280121P00840000), analyze all the data with a huge range of indicators.
- [LLY Dec 2026 1430.000 put (LLY261211P01430000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXRVdYVTcA6-O1Ur3u3_WSRau3D6sr1ozazASOV2LBGBKSH0BtojagBKh9NQit7fUYCdOahMbTpmNft3ZZWFiOghu_n2qlVG3BM5TwPI8xCQYLeN1BRMmG8pC4slaKaciY2FjIsklZGzEPj1gICQ&gsessionid=emEr7LfBVpepyosiyRAE_BndtWDScKAlOBz8V-q5HqDdBNDPP8U2JQ)  
  <sub>Yahoo Finance UK, 7 hours ago</sub>  
  Find the latest LLY Dec 2026 1430.000 put (LLY261211P01430000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,448.51 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 1,404.96 (+3.1%), 50d 1,320.46 (+9.7%), 200d 1,138.21 (+27.3%); 50d above 200d
Momentum: RSI(14) 63.2 | MACD 24.510 vs signal 25.147 (histogram -0.637)
Returns: 1d +1.4% | 5d +5.2% | 1m +7.0% | 3m +28.8%
52-week range: 851.21 - 1,448.51 (now 100.0% of the way up)
Volatility: ATR(14) 39.84 (2.8% of price) | annualised 20d 24.8%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.29T
Valuation: trailing P/E 47.02 | forward P/E 28.51 | P/B 32.06 | PEG n/a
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
Consensus: buy (mean 1.62 on a 1=strong buy to 5=strong sell scale, 29 analysts)
Ratings: 5 strong buy, 21 buy, 4 hold, 1 sell, 1 strong sell
Price target: mean 1,491.92 (+3.0% vs last close), range 940.00 - 1,720.00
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

- [MercadoLibre (MELI) Stock for the Next 3 Years: Buy, Hold, or Avoid?](https://www.nasdaq.com/articles/mercadolibre-meli-stock-next-3-years-buy-hold-or-avoid)  
  <sub>Nasdaq, 17 hours ago</sub>  
  MercadoLibre's (NASDAQ:MELI) stock closed at its record high of $2,613.63 per share on June 30, 2025. But today, it trades at about $1,470 per share.
- [Meliá Hotels International (BME:MEL) Stock Looks Below Fair Value On Its 124% Run](https://www.google.com/goto?url=CAESnQEBxCJF18I3P53jwjVnjtenHjSJlRKzkeEoR9Saa2NX8dCSOyWQ_9WRDF1WKQQURmkwLujl5-LOrKzbUZ-ijMfFakf-Epy-8Z0jtllwQ-79WthxnYVfDUmfN7cX1o-0rXiwF57PKJ8bTatJWOweeC_IH-QRJIKEiaAwl6eyaX9ZU29-YBR-yBpBVDfhv593LHSbhIIv1Uwmu1azdF--&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  Meliá Hotels International has seen its share price climb over multiple timeframes, which naturally puts the spotlight on whether today's valuation is...
- [MELI261211P01330000 Interactive Stock Chart | MELI Dec 2026 1330.000 put Stock](https://www.google.com/goto?url=CAESbwHEIkXXOf8pI8W-2Lxca1DtQPRE7uLA2EmYzFJyOKEHRggf9pAtSO3yr7mWYiq85-PDckHkvU3Ilae04IKM58DYUG-tuLq16trq6-7r-OuxRtNRsrrbTpMyEX1phJBAzkz3wdhA2KjYVMCxe4tGRQ&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI Dec 2026 1390.000 call (MELI261204C01390000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESeAHEIkXXrww3PiQl8GC4UlJufgX4EeDRaOgfLfLc4IJ65DlX7vvxV_vHLA_OwITM-x_TFJp7JYTXAYAAjqLOjsp-aijH557FghH9wT4UktxOUDfISPRSj5M8ueAaC44MbJV3K2-3QufeJCP1gIGwj60adw3r3jANBQ&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Interactive Chart for MELI Dec 2026 1390.000 call (MELI261204C01390000), analyze all the data with a huge range of indicators.
- [MELI Sep 2027 1320.000 put (MELI270917P01320000) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXX2fvFfohDd_Ulid9rCyfq9Wi_Tz2amlrmp5_GXwpAQiQ1Cd8MPBcEk294B2SO59z9gh2uRWoLdNcWfipFK-H9APQjkf80Tppia4wW-X8xbtGUYbNQlChrRtRXkou0mshSbEDEplC_5SE_9i-TwZKxlHwN6w&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo Finance UK, 8 hours ago</sub>  
  Interactive chart for MELI Sep 2027 1320.000 put (MELI270917P01320000) – analyse all of the data with a huge range of indicators.
- [MELI261211P01475000 Interactive Stock Chart | MELI Dec 2026 1475.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXXrunWctkngGz3pPkJJgR1Olf5nvS9wNQY1xRTxFjJdOZl1B4W7SyJ54mCVe5znAueGM5rPuIBUtkc38VdpaFlo_doxDohBROL8-D0ZdQTy-Jrhgsuv8g7qPkjV9jtuiqpTH6hXJXwhFlN&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI261204P01900000 Interactive Stock Chart | MELI Dec 2026 1900.000 put Stock](https://www.google.com/goto?url=CAESbgHEIkXXuKyupmhI_fFPx-uGsvZnXAIHY1w7eWQrt2kMCC6I6fhfqZ6LCqVscUbai6J80mrEeCPiG4h_OZazil3WJHpHNXPyY7DyaPlgYcCfERINt1UQzQlCASsnSWLFWKDxYXQxz--yrgnYN5Yt&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [MELI Dec 2026 2030.000 call (MELI261224C02030000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXcAdSBfe9sibsa_untlLTEdzkdvLAwI9mq0PBehXk2a3NsiKdHYkLx_iFhpByij7z-nSNvjItb79qlcQukm1p1Wr08o88PEx00afCZqLLLRqVIy4EWpxvkbyJVu3I8NH9CMqxqAZFv7khKcoZkQ&gsessionid=NfC6tdOSvuz9VMYWclJpqMXpwl-ZDhyhgRSvzjZZ6o2-077GHlPMRQ)  
  <sub>Yahoo Finance UK, 13 hours ago</sub>  
  Find the latest MELI Dec 2026 2030.000 call (MELI261224C02030000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,458.73 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 1,469.80 (-0.8%), 50d 1,640.71 (-11.1%), 200d 1,738.96 (-16.1%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -40.228 vs signal -52.813 (histogram 12.585)
Returns: 1d -0.6% | 5d -6.0% | 1m -3.4% | 3m -22.3%
52-week range: 1,355.00 - 2,295.00 (now 11.0% of the way up)
Volatility: ATR(14) 54.26 (3.7% of price) | annualised 20d 37.7%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 74.10B
Valuation: trailing P/E 39.21 | forward P/E 27.60 | P/B 9.04 | PEG n/a
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.4% of float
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
Price target: mean 2,148.91 (+47.3% vs last close), range 1,600.00 - 2,700.00
Recent rating changes:
  - 2026-11-11 UBS: main, Neutral -> Neutral
  - 2026-11-09 JP Morgan: main, Neutral -> Neutral
  - 2026-11-05 Scotiabank: main, Sector Outperform -> Sector Outperform
  - 2026-11-05 StoneX: main, Buy -> Buy
  - 2026-11-05 Cantor Fitzgerald: main, Overweight -> Overweight
  - 2026-11-05 BTIG: main, Buy -> Buy
Institutional ownership: 81.3%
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
  - 2026-06-11 MELAMUD MARCELO (Officer): 124 shares, 200.00K
(3 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [MSFT Dec 2026 412.500 put (MSFT261209P00412500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXpol7U15R6Bk8DV40PDejTi_JhtSanNlAIZhKPrUHWuS9gAnvoba5ikyAKDRna0xq51L_6xDtUUntHE3VyWXTxoa6lW15cSs3orSmCuXs_IdzSy7YDlJF_yP-ViD1WzyGHDE9fMJAta0QD0TEvu4&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  Find the latest MSFT Dec 2026 412.500 put (MSFT261209P00412500) stock quote, history, news and other vital information to help you with your stock trading...
- [Microsoft: The Market Is Dumping An OpenAI Proxy That No Longer Exists](https://seekingalpha.com/article/4975642-microsoft-stock-market-dumping-openai-proxy-that-no-longer-exists)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  The bull case for Microsoft: Azure grew 48% despite delayed capacity, Foundry revenue more than tripled, and its valuation uses 25x fiscal 2028 consensus.
- [Microsoft President Brad Smith Says ‘AI Is Evading Human Control’ – Proposes Limits On Development And Use Of ‘Dangerous AI Capabilities’](https://www.google.com/goto?url=CAES_QEBxCJF13awqEoct1F-9_VugAsQBq4MJlvD-agTEihXYByMGWjWFOk0ejFclLtswwPuGIOIwMhqPpxxR6crhsuxuB_EcOo8xdfL5Oe_X5JScdfYvSCpR_Wt6s_gKMrNaJEhMsYc0npiB8cgxTNCzrYzAKe_QtjHedm0ACM4TiS5VGVl3W_nznTsH_SX9sXZqrVjVm6q0NDc64742JphZRSk6I4Bsnp70DyludIQ1_DmQSPd_E-IGSKz58TyCdC1nvtRAIEgBzO2fN7MPzNSQ76Q4zMcvKhguJDMkb4vmrYU3khwZCLYVFBL9J7OeQnAMwyKV31DH6l4D6ikr_KP&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>TradingView, 39 minutes ago</sub>  
  Microsoft (MSFT) President Brad Smith on Tuesday called for sweeping AI safety legislation in the U.S., warning that the technology is advancing faster than...
- [MSFT Nov 2027 350.000 call (MSFT271119C00350000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXxACJGVwF5vuU6g0nkA42yF0uUtRBYpnvl7jVXT6rEW_-PtLpU5sFG-yVISDha95om_DydtMqCPWPNtB2hspCTr5g3Hcl61Y_G8jhn2HJ_jESOdZ4YgHBhS0T85-0KTk_NQLxYip2L1ekrai-nhc&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo! Finance Canada, 8 hours ago</sub>  
  Find the latest MSFT Nov 2027 350.000 call (MSFT271119C00350000) stock quote, history, news and other vital information to help you with your stock trading...
- [How OpenAI Growth Concerns Will Impact Microsoft (MSFT) Investors](https://www.google.com/goto?url=CAESpAEBxCJF1z6wMfbgYAsH6q6W8GxUt239SxZ14EYleHC-WDfWHhr_ad1ubSRTeTBUXVKEVvD_ybveeEKQVgdHcd-aNZjXr8sL0htSPxmKV4_DOuEOXPf18H-PPxcTPmBJsogVv0QovCNWeTR_Dt0V2RRAr9DaavRxccs72wgGTsmy7xnilT3f78v5R47zu_VIRAJYQ29F6N5iRM8Gm_c7VLlQA3nXuQ&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo Finance, 13 hours ago</sub>  
  Recent reporting highlights investor concern that OpenAI's slower revenue growth and large share of Microsoft's commercial backlog could weigh on Azure...
- [MSFT Dec 2026 540.000 call (MSFT261216C00540000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScwHEIkXXxQfbqheXjc8Z6UCArTwjxMkT__-ZlZDBrV_0jEBNfu-eBCrz8nNYdfklEucGVVVgF0Gt-XZYVWjX8f2XIrsPSzvBReFyHZuIk8E7L3j_O_9jfP5uVpAGuuqfNURoVj0yobdVLXaZQ_vlE4hOn9I&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo! Finance Canada, 12 hours ago</sub>  
  Find the latest MSFT Dec 2026 540.000 call (MSFT261216C00540000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 400.000 call (MSFT261207C00400000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX4EwUXVAX-YJP43T2k51ZIbtwH3-WPvrQu0z5u3I73DcweplJgrSFAJI8PXnTsGKai0pSMsX85YX1uxqYou0EaRdDnSKiVM_kG0fUxfp4K9t9JjvUrfob3IQDYTUioa1YXWkqMVjFVIgozQ_QQkM&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo Finance UK, 9 hours ago</sub>  
  Find the latest MSFT Dec 2026 400.000 call (MSFT261207C00400000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 437.500 put (MSFT261209P00437500) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXrfvOHMJj033XpbqPFWC40OZckakHzTYsbijoiyCtCK9K5X6IUah88SWEOLPKzApedzBWNYOcnUHnN0bbddF7QhqFGLOcUaIFtcgwL3q4MKfr7TTe-Ne9f1f4WP8xgO5C1VWG8pUzCjfSs0zwi7E&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo Finance Singapore, 7 hours ago</sub>  
  Find the latest MSFT Dec 2026 437.500 put (MSFT261209P00437500) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 525.000 call (MSFT261207C00525000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXXmZXMLlkaQD9-VomBtbkC0FqHOcVSX77BzUl22_I2H_6ROQSmn4vvDhYE-RkPuCBCPKl-9c4ijrJPEKAO1ubKu7r4dyfuNfidk7UEgVWexxPxGkqa4LHEJmdS45fV37l8vCP8krYFrg_3YkvVtPA&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo Finance UK, 11 hours ago</sub>  
  Find the latest MSFT Dec 2026 525.000 call (MSFT261207C00525000) stock quote, history, news and other vital information to help you with your stock trading...
- [MSFT Dec 2026 480.000 call (MSFT261224C00480000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScwHEIkXX_RhEHKY_lyOEHktCT1-z8YQTTS0cTFTbIQMtvVf9GGnFI96VBQ0xDpd7esaLmKxjQvvoeOrQwyoOVQTP27uLl7ZJ2WfKC8MpacbuPRdQ_Jhe057oOE18D8hPcXK9zjMubXXEJ2Bi0hXj7H_xJds&gsessionid=H_ivhZjq1GD7p99rd4LzDKNFqNYC8V3PSF7vtoI7v3ZtXitostb0aQ)  
  <sub>Yahoo Finance UK, 12 hours ago</sub>  
  Find the latest MSFT Dec 2026 480.000 call (MSFT261224C00480000) stock quote, history, news and other vital information to help you with your stock trading...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 469.56 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 493.62 (-4.9%), 50d 514.80 (-8.8%), 200d 447.85 (+4.8%); 50d above 200d
Momentum: RSI(14) 38.7 | MACD -15.578 vs signal -12.175 (histogram -3.404)
Returns: 1d +2.4% | 5d -1.2% | 1m -11.5% | 3m -4.5%
52-week range: 352.83 - 555.80 (now 57.5% of the way up)
Volatility: ATR(14) 15.05 (3.2% of price) | annualised 20d 27.4%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.49T
Valuation: trailing P/E 24.51 | forward P/E 19.38 | P/B 7.41 | PEG n/a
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
Price target: mean 636.18 (+35.5% vs last close), range 440.00 - 870.00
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
  <sub>Yahoo! Finance Canada, 17 hours ago</sub>  
  NVIDIA Corporation (NVDA) · -14.21% · -29.88% · -36.19% · -29.83% · -28.26% · 303.58% · 299,031.42%. Key Events. Baseline. Advanced Chart. Loading...
- [A Historically Bad Month For Nvidia. It Was The Most Bought Stock.](https://www.investors.com/news/nvidia-stock-historically-bad-november-most-bought-stock/)  
  <sub>Investor's Business Daily, 3 hours ago</sub>  
  Investors dumped the largest technology stocks in November, Schwab data showed. But they "bought the dip" in Nvidia stock.
- [Prediction: This Will Be Nvidia's Stock Price by Year-End 2027 (Hint: It Implies a Big Move)](https://www.google.com/goto?url=CAESqAEBxCJF18B_ReOfvpqNlMy4OsKyB3ybh4jg8foHdEkc1g_7m-FZFNTVFH62xgiC3w6fqe_dOHQ0h_sh81xUAAr6uYfYlfOMJTEh3FjWPckmW8m5P-pXsd_2O-c68sSdwV7PUYRhG7cT24fnfvwiD4l7fROM2pd5zf29tJe9s5SgERUeXWlPAXYw6IJtBRxtXjKGdPy7Gc30u2Wts9ksHvc0Qgahs7fnK7w&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>Nasdaq, 5 hours ago</sub>  
  Key PointsNvidia's full-stack strategy affords the company a durable competitive advantage by allowing it to optimize performance and efficiency across the...
- [Why Nvidia Stock Is Finding Overnight Trading a New Catalyst](https://www.google.com/goto?url=CAESjAEBxCJF1xFd8DoblngGE0Q4vlm042urudC_mBIDdst8hyGEoGZEeq_tSYUyygUlzHxOq9bS4J1DvejBzu5sGCqz0OpWuhyCxUpfhWcWwO0YehognIriqn_zd8RFMXgpL-nk0xUu_mpHnwtWJ2t-pyMDYGUjV03I6ko-MyFT_zzOzYqfkqf78CmRYrthGA&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>Barron's, 5 hours ago</sub>  
  Already it's clear that people are taking advantage of the new seven-hour window to trade Nvidia stock.
- [NVIDIA Stock Is Gaining Tuesday: What's Going On?](https://www.google.com/goto?url=CAESngEBxCJF12lSXDGZUmEJfaPT5f6Qz9gtMSdmkiLzGQLcI8YtWDmF--Tu4xJlyhkGoGN9YKCPwClGHBT-WtbxbBy1F4TtJNcrML5fu15nfWgql8XPGCjBNtNYLgjtegXjjlh-P4w-ZD-g0HSeiV4KQIOUkOpbYV8-W2cUm38hg3L6CN-kd30itZVuJyIb9_tAjpuPGKMMY9vXQKXUi-p1yA&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>Benzinga, 2 hours ago</sub>  
  NVIDIA (NVDA) stock rebounds ~2% premarket amid congressional testimony over export controls, a delayed 10-Q filing, and analyst updates.
- [Is NVDA stock a buy?](https://www.google.com/goto?url=CAEScAHEIkXXP-_pMhX-iuvbbPkLupL28_Klm4x7CPEuaNQvd1zh_mOdhpvmDlvbOrZMikZ65hTQkDszRV-sjUhJBYfhKGLcJ40a4YvB36RhVmJ2WqNnelGuZ3yeZfYShFbu43MzTGxkZ1cBJc7LcurJxDw&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>investingLive, 15 hours ago</sub>  
  When others are fearful, some sharks will be looking at this attractive valuation and realizing it's hard to ignore. Is NVDA stock a buy?
- [Stock Market Today: Nvidia's (NVDA) Slide Deepens and Tesla (TSLA) Loses Its SpaceX (SPCX) Lifeline as Chips Drag the Nasdaq Lower](https://www.google.com/goto?url=CAESwwEBxCJF11GUI2PixBTW7n8ond3aSq4aK7A-fxQptZdNfYYISTAhgRqNZcCaaLGNFUBsljroeMk31alxP4H5IU1V6zuO40_PE_IL6xVjB_vW-js425TK4FyALqcAoRCXBx11mPHp4P0ChDQK2Es7mZzDpamFOUPLjjjWSYNk0MXsBiLU-wIIyEQbMlUAn3ntiMkVJ2JfBVTrAfLeKlz1eK8QUDQ5OSdyfCNy2k6H0BbzuGXAu3XazP4HOw24P9e8G-L4BrM&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>ChartMill, 4 hours ago</sub>  
  A fresh wave of chip selling pushed the Nasdaq down 1.5% as Nvidia's governance troubles deepened. Tesla tumbled after merger talks with SpaceX collapsed,...
- [Trump faced up to $104 million in Nvidia-linked stock losses before helping reinstate Jensen Huang](https://www.google.com/goto?url=CAESiwEBxCJF1-fGe6lPtQmp-WxLFC8Cr3ef0VxdsBNILcfKIKJ_1hbMfsjARhqAwssXHgri85ShunlR28denQnNlEoXm0gpVZpUZBKWuD4BOHqG1OptcjxBix62rdE0Peyy-YITiEeU_La34aRIQ0ZqcIgE8z3gbiDvtuhAi81CqiTDTz7uoHNLzte3bY59&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>CNBC, 4 hours ago</sub>  
  A CNBC analysis finds Trump stood to lose up to $104 million in Nvidia-linked stocks, while his sons have financial ties to the chipmaker through AI...
- [Nvidia Stock Has Lost About 45% Since Its October Record. Here's Why I'm Staying on the Sidelines.](https://www.google.com/goto?url=CAESqwEBxCJF1y63aFKIzFyRPrFmqNUFh8qoyJQhbVg8GxkSoa_Vlu6zbIt6YU8XzDb8CtcT699Y1Im6rYFr4Dv5_Ps7is5BOIPlGHb7m4JBfRh7yXh_xktkaOFptikBHeTYo9Ltsb-_DIyOaYgTEBKqH5woyzPL8pprQkehjfC_fAE7cLfSMGbUa05yrANjuZwJaSpaxN4MF-zS365x5AM8w78iliFL11nqJRhqfO4&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>Nasdaq, 14 hours ago</sub>  
  Nvidia (NASDAQ:NVDA) shares traded around $131 as of this writing on Monday, Dec. 7, about 45% below where it closed Oct. 6, at a record $239.24.
- [Where Will Nvidia Stock Be in 5 Years?](https://www.google.com/goto?url=CAESiwEBxCJF1zZKQggNGzvRkk_Y-tQcBkgmOND4UGbMfrWMKIzRO-ApKfkWnhSRLAOY-sR3XGwKqUqlb5RhBrklMjnigG1Zp1aYOJcVw4zWJLNdJtfGWIBLYPt-7D_EyQbVHzdQzSx_v0igh42lPAV8iz4Wz2Vjlah94F1L5KXFxlhNEX8sTptIC9NVKBdU&gsessionid=Uhkavj-IWAD1EoBxavUrWelJLMP1STA47kPN6zcp-Cia7ZXSMmyRfg)  
  <sub>The Motley Fool, 9 hours ago</sub>  
  Nvidia (NVDA -5.72%) has been one of the biggest winners of the artificial intelligence (AI) boom, and its latest earnings report, released Nov.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 131.82 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 151.95 (-13.2%), 50d 190.89 (-30.9%), 200d 201.18 (-34.5%); 50d below 200d
Momentum: RSI(14) 32.5 | MACD -14.643 vs signal -14.610 (histogram -0.033)
Returns: 1d +0.7% | 5d -15.9% | 1m -29.4% | 3m -41.1%
52-week range: 125.53 - 239.24 (now 5.5% of the way up)
Volatility: ATR(14) 10.94 (8.3% of price) | annualised 20d 137.3%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.18T
Valuation: trailing P/E 14.15 | forward P/E 7.93 | P/B 11.91 | PEG n/a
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
Ratings: 11 strong buy, 39 buy, 12 hold, 2 sell, 0 strong sell
Price target: mean 236.59 (+79.5% vs last close), range 130.00 - 369.00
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

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Novo Nordisk (NVO) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [NVO Dec 2026 28.000 put (NVO261211P00028000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/NVO261211P00028000/)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest NVO Dec 2026 28.000 put (NVO261211P00028000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 25.000 call (NVO261211C00025000) stock price, news, quote and history](https://uk.finance.yahoo.com/quote/NVO261211C00025000/)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest NVO Dec 2026 25.000 call (NVO261211C00025000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 34.000 put (NVO261211P00034000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXDLKoFiFR11SYMURINTaq-5icB9MXw5RO0kTPp-yZR4YwH622VSJ5MtgFOTOmUIOUUMRqq1p1J4qAIIqPzpgbuyRRtXQHULkGTebB-K2V-oRJNZ2e3_0LWBnPh6fqaMh5LNL42E7fjJ05C6lsKg&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest NVO Dec 2026 34.000 put (NVO261211P00034000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 47.000 call (NVO261211C00047000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScgHEIkXXQfm0H3TwqwqLGO46w204Cercu-0Sh6Sx6atOyh9SyggSNUVcJvFLTaqtU0htIr0Oiy0j6lvnjCOAJdBsc2kvl9ZSfxabZ1yG-hwc72sSXTtgW3xcqsjwStWTCMiG1km9N12Tr2s2H1utLArhUA&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo Finance UK, 16 hours ago</sub>  
  Find the latest NVO Dec 2026 47.000 call (NVO261211C00047000) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 39.500 put (NVO261211P00039500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXDqSS7FqltXsaWM72B2mNRd0WeVl86DNb7i7T07kD7K5oAqp_-9yxhN8oBj979C9Za5E4zHdv-WRoDMMUDttP4NU8M1csL-pzYVoEStei5QDKYZldSwkT4YrpB1xkCu07B4Y85svBqXAmEIRPKw&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest NVO Dec 2026 39.500 put (NVO261211P00039500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 36.500 put (NVO261211P00036500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXJrFFLVRKh5-OCk_KZuVpGb3Hqxb2NzwS7SAjXFOrzz1yFyHRUk4DMJoz9MocV18iILucofCbDN6Th4HkdruiQOiykC2xeL6J9yNgBQD8SivWxnhHaBPzqtll4jnZcGuNRgW0o_DXNLUSX5nJBA&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest NVO Dec 2026 36.500 put (NVO261211P00036500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 41.500 call (NVO261211C00041500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXjhA1U3Ruh1zqt_oK2EyTjymTGnYEdCTrdeI_j1ap-LEg9XfbVeph_wXrlSECmpwlbzaMh_ZH9-dQEyhfuoTOhpEJXgsy1C0XLsN-Bc1EsHSna7LAaVbxPU2JbNLam2e7zEXA0YuLYWJBXogJlw&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest NVO Dec 2026 41.500 call (NVO261211C00041500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Dec 2026 37.500 call (NVO261211C00037500) interactive stock chart](https://www.google.com/goto?url=CAESeAHEIkXXFLbWX_0IavIvIMoOBAPwq1A26UKHXOq0Gwpzzv36Si61INohq31Eii2dPYDfl4PmFvUWWX5UVxp9sf1NmwhwaqvS-po6I9GsUAWW510tQukhglKkXrGgYOVsrA-V4S_-GdQzXC3RGGbI_9eh0McNPJDBAg&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo Finance UK, 15 hours ago</sub>  
  Interactive chart for NVO Dec 2026 37.500 call (NVO261211C00037500) – analyse all of the data with a huge range of indicators.
- [NVO Dec 2026 38.500 call (NVO261211C00038500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXWkPA05qOGneA7yRzb_ewWsTJ3HE1D4z22wdOQyvjv3nRcDB6zSwDtA14UpJETuaUxWDtUpCYaGTBPDCllhxO_pItgEL7KF7t2AkVngIB3vwPhPmT_WfMeXWFz3lkNALHlX_TngQ52tJvPp-llg&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest NVO Dec 2026 38.500 call (NVO261211C00038500) stock quote, history, news and other vital information to help you with your stock trading and...
- [NVO Jan 2027 43.000 call (NVO270108C00043000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScgHEIkXXS8ccrJnuqFawysHnReftee-jgR4n9JgxD27t6Q9EQ-wiWMt2pLxw1kIVZYfYrdWckzSi5kHCNhC-brZLf22udsKbKagD6T73diRrTIxOHclEe6WqeikoAzbVzzZDYlTtEt9nB6b0u07AwbbaGg&gsessionid=oVPuRjIxTp7rzqjbQXwcFmVBtpRmjuZ6LfbceMONGF71G-tTjxcw4w)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  Find the latest NVO Jan 2027 43.000 call (NVO270108C00043000) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.16 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 40.60 (+1.4%), 50d 39.62 (+3.9%), 200d 42.49 (-3.1%); 50d below 200d
Momentum: RSI(14) 54.3 | MACD 0.306 vs signal 0.227 (histogram 0.079)
Returns: 1d +0.6% | 5d +0.9% | 1m +2.1% | 3m -7.6%
52-week range: 35.29 - 63.98 (now 20.5% of the way up)
Volatility: ATR(14) 1.00 (2.4% of price) | annualised 20d 28.8%
Volume: 0.10x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 181.27B
Valuation: trailing P/E 10.39 | forward P/E 11.72 | P/B 5.54 | PEG n/a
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
Price target: mean 44.71 (+8.6% vs last close), range 38.97 - 63.33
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

- [The Procter & Gamble Company (PG) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/PG/)  
  <sub>Yahoo! Finance Canada, 18 hours ago</sub>  
  The Procter & Gamble Company (PG) · 2.20% · 6.87% · 20.63% · 23.35% · 23.23% · 16.49% · 12,332.18%. Key Events. Baseline. Advanced Chart. Loading chart for...
- [Analysts Offer Insights on Consumer Goods Companies: The Hershey Company (HSY), Bj’s Wholesale Club Holdings (BJ) and Procter & Gamble (PG)](https://www.theglobeandmail.com/investing/markets/stocks/PG-N/pressreleases/9181363/analysts-offer-insights-on-consumer-goods-companies-the-hershey-company-hsy-bjs-wholesale-club-holdings-bj-and-procter-gamble-pg/)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Detailed price information for Procter & Gamble (PG-N) from The Globe and Mail including charting and trades.
- [Procter & Gamble (PG) Breaks to a New Annual High at $176.77](https://www.google.com/goto?url=CAESjAEBxCJF13PF4fs6JqoFTL4i8GpV47kF_XviQVYMYx8zX_PEBGmuVogOIH11IbxFC9uHN8_ofOoOc4OXse4BsvpS9XHbj4LB8dk4Bh_2OijbEUGgMSuyJ313cjNlSIqdCr9A-vyetuWWAVW7u6QT25RNyE5xxHp4L6EbSnqZLsIvurU6VXwJ749wF-I0yA&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>24/7 Wall St., 11 hours ago</sub>  
  A defensive staples name setting a fresh high at $176.77, just three days after its last peak, says money is still rotating toward safety.
- [Lloyd Doggett reports Procter & Gamble stock purchase By Investing.com](https://www.google.com/goto?url=CAESrAEBxCJF1631eoeJFSDhcd3CnJLzGtWglyDPclNQiZ0_JTWtVDc_wyfxfwvVp933LPLbjYitnHwVjxuA9LmTJppxC6jLc48hkOM3USijIwslLSU8AbtxnE_49dLLH_BRSIFwsVfX873qku3xXxwfDyEwShOX6EUCO2NdTaRm8HbE170zgg3QZJpPWmUTZSt_0toGtvFgwOrm6ALdAdoGh9ryPtUv4emgEWIipUMv&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>Investing.com South Africa, 11 hours ago</sub>  
  Rep. Lloyd Doggett of Texas' 37th congressional district reported purchasing Procter & Gamble Company stock (NYSE:PG) valued between $1,001 and $15,000.
- [How Apple’s stock earned the title of ‘super’ staple within your portfolio, according to an analyst](https://www.google.com/goto?url=CAESxgEBxCJF1zk7YfvUErzU7_9GxZhgWe19oaKcZhwASUY3f_8gpK6hm8Ct26KUI_KoY1ziz2PfYRVF3jxc9EDSvg9cGoNUVLPcemLukT-JchGaIcP5dQYQEXDMa1s4yErs0C-iBlEfE0lyE9_F5l4zjOvqb3EQpIiYuC7Q0PY_2aOiSJV-dnl29NBUYIPXRsxZObBkb5htI1c_qlufW7oPouE3XRDTVs-tI14oQtOz-NAghTW0s0wgU0LaVhSio25Iu4urZPLQUnc&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>MarketWatch, 14 hours ago</sub>  
  Apple is winning over investors with its steady upgrade cycle and share buybacks while the rest of Big Tech spends on AI.
- [PG Dec 2026 185.000 put (PG261211P00185000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScAHEIkXXKz4IgJunX0L3EiU-CUltX2t-L4R4-nJRNs8MlVcaXANgUMphnHjJ9TsMOWdjffTO_Q0OmW0Yd-udpySY9kJTjHpedv-FD9I5M8ZiaRxahecMvaL5uBIys0uHx2z2Jbk90kIZfDW5xjnL_oQ&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>Yahoo! Finance Canada, 9 hours ago</sub>  
  Find the latest PG Dec 2026 185.000 put (PG261211P00185000) stock quote, history, news and other vital information to help you with your stock trading and...
- [Blue-Chip Stocks Offer Both Growth and Income Amid Fed Rate Hikes](https://www.google.com/goto?url=CAESnQEBxCJF12cow-1gr9ClG2iYhxdmV70Zcxu3dmwlIisVU8VezhLiZe5OeJ-MKILGPQz9Hbk0LyTCfB8qQ73YP-BwA9OpRGCR04vo2a2OI-zSMabcdNz9COVtDx9nJqjnHZ6qOrfBLde5N1lXAbLWhkpkyUTzB52NN38TNMbX2j8K4o_kkYplEFX1uit1dxyBsZua5Nb2x7r4OQckDuKT&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>NAI500, 26 minutes ago</sub>  
  The Federal Reserve is expected to raise interest rates at least twice more this year, which may not seem like a good time to buy dividend stocks.
- [Procter & Gamble Company (PG) Stock Chart](https://www.google.com/goto?url=CAESYAHEIkXXrHT7Ch97_OcNVvQAjLMZcD_La6HDS_8Aj6N5Nr9iQvLKOqCeKZijHVYPpcBzQ2yFePf4xb_GnIvqxbVLtBC0HqIL_N2sEjo_coW1b2O0l0or-RI9Nfd7Z_WtoQ&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>Stock Titan, 23 hours ago</sub>  
  PG stock chart with daily price action, support and resistance, gaps, momentum indicators, and StockTitan technical chart context.
- [The 2 Best Dividend Stocks to Buy Now and Hold Forever](https://www.google.com/goto?url=CAESnAEBxCJF13mAOF3N0QJQPg9MXUg7mJ-CN3kQgLFLOLjiyttmHy6k6rvRafmxAr5wlu-ZM7PIUIxhO3tLnrtMOin6kSBEhZJ1OwBJ6-s1TZ5m23FW2OFwW3UFjEMMzfvz0jwf0eZNlTfQxXXgzKFdfINao7N_ZJnhu-A4kO1Q5_p9kmKsU8acAB9biVHl7AKsAB3Hg_SUZ9RXM5zZA1I&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>The Motley Fool, 19 hours ago</sub>  
  Procter & Gamble and Costco offer a reliable blend of growth and income.
- [Noteworthy ETF Inflows: VIG, ABBV, PG, MRK](https://www.google.com/goto?url=CAESgQEBxCJF1weG6gBiB02E7RPtDg45YgdfDBHp8QD3o274VCRFkLnXsnhFAw_Mm6S82MF9whoNZ6aC2Pd6zYcZuyk0dutWjQWYIIKxwgxU0y-lSv_xR4AK0a5oAWCkU3PkWNS6Vqt-MmkVjweqNXIAduNT_IxuIQjfXeROXjOJBu-94F0&gsessionid=cZLHnp3rqtWW8U_o4m9F36HrYJDCYPdy_uSpyykrHYFBdXoV1Rb-Pw)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the Vanguard Dividend...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.31 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 171.90 (+2.6%), 50d 162.75 (+8.3%), 200d 151.03 (+16.7%); 50d above 200d
Momentum: RSI(14) 69.0 | MACD 3.655 vs signal 3.674 (histogram -0.019)
Returns: 1d -0.3% | 5d +2.5% | 1m +6.6% | 3m +23.6%
52-week range: 138.04 - 176.77 (now 98.8% of the way up)
Volatility: ATR(14) 2.71 (1.5% of price) | annualised 20d 13.7%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 408.65B
Valuation: trailing P/E 26.55 | forward P/E 23.71 | P/B 7.52 | PEG n/a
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
Price target: mean 177.96 (+0.9% vs last close), range 151.00 - 197.00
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

- [RBC joins BMO in removing some trading fees to attract more retail clients](https://ca.finance.yahoo.com/news/rbc-joins-bmo-removing-trading-130006703.html)  
  <sub>Yahoo! Finance Canada, 2 hours ago</sub>  
  TORONTO — Another major Canadian bank is eliminating trading fees on its self-directed investing platform.
- [Royal Bank of Canada (RY) Stock Chart & Technical Analysis](https://www.stocktitan.net/charts/RY/)  
  <sub>Stock Titan, 8 hours ago</sub>  
  Royal Bank of Canada (RY) stock chart with technical analysis: support and resistance levels, price gaps, trend, moving averages, RSI, MACD and volume.
- [Royal Bank Lifts Dividend by 7%: Can It Sustain Shareholder Returns?](https://www.google.com/goto?url=CAES0gEBxCJF11UGankSKILobrxE4cc35AKtP4rA3ID8A2K8-dC-R1mZvir3IiRPqEKhSMRz3PtJaGd43ZEpXUIHhG0W97KuUVCIXdRRVLrzPMIVME5cjgrcQXs6UrLy6bElBscC_i6PBkAg5HUniRpKsH37fwh6uvNK60AsWV6Sq_NnCT33Lyh9nNEshvnUZEJfkpKbN3r6fNyd8M9kb86SOVgLWOQfF2oDCJuddeFp0YLSBGmV-A8b2Z4wWcnIECGZKW7kUr2PH2tIlkcpp9s9m2chLD4&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>The Globe and Mail, 7 hours ago</sub>  
  Royal Bank of Canada RY continues to reward shareholders through a disciplined capital allocation strategy. The bank's board of directors recently declared...
- [RY Jul 2027 170.000 put (RY270716P00170000) stock price, news, quote and history](https://www.google.com/goto?url=CAEScAHEIkXXyKmAhe5Y5xPy9_ViWMxharb8wMFoluphRUXwNimv6AzDn83qPiYaW3VfKY-74Hind1DJOEACT9hyNmkgl9TGiHdLrIz92J9xI9ak7hCuY4BmK3S_21dlibRO76wsFMzSIIQqnhJXV5Pm3jo&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>Yahoo Finance Australia, 3 hours ago</sub>  
  Find the latest RY Jul 2027 170.000 put (RY270716P00170000) stock quote, history, news and other vital information to help you with your stock trading and...
- [RY: SEC Form FWP filed by Royal Bank Of Canada](https://www.google.com/goto?url=CAESkAEBxCJF17bmvEpzS7Q0t6L__1HGdS-WjwYNorYzcj0dc-tA8hvOFpp1UNdEUHuutord5yCT0a9GnUb3jj2cbkpTo1oe6NfG1GgUbZXqty9itRVK4NPCttiw5hZCELL7PYIHSiz3wICZ2LW4AAt8TTaK4RBNqRmEvLTbJfpqtHrBm5KwAgkVyflxX1wv6JBdOCI&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>Quantisnow, 19 hours ago</sub>  
  Quantisnow app users had this at 2:16:30 PM ET. Follow RY in the app and its next filing or release is on your phone seconds after it posts, often before...
- [3 of the Best Canadian Stocks to Buy and Hold in a TFSA](https://www.google.com/goto?url=CAESlAEBxCJF1-0YW4vhV7h_5AvonR5a7cc_AWm43csh1oukSMpHBqcaumFIqh69hYYNIQuONAOxzeaiskaQLeMHS60zeqYIsMV8fhyVVGH7kRB_aPaqqBVosxcivb79a_942dz1Kua4AVlrXdQohy33OjNM5hoJ4AHfp4dAqYUv3ac760pI7NC5tGRIOztgrX1IKCKyCnla&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>Moomoo, 17 hours ago</sub>  
  Whatare three of the best Canadian stocks to buy and hold in a Tax-Free Savings Account (TFSA)? My picks would be Brookfield Infrastructure Partners (TSX:...
- [Scotiabank Has Lowered Expectations for Royal Bank of Canada (TSE:RY) Stock Price](https://www.google.com/goto?url=CAESyQEBxCJF11OX97zZudDAzce0fnedzV7EbvMZ-oI_WQai8_SBKsq8kUR56labni9JS6myY93_2O2mD9UkJNpyzb2hShh_9qeIfvZ0bIl0jp7qx5gTTNasct2DZkPzZOnqi5c2a4cO7aQHSydICptnPCFBbu7zlHHHwUPZui1UMYduETrLkxit7khXDBtpXCpyEkSaLbwb94o6NxTCRMg-garh5F-N7dcMzl6984VWuRKnFuUDENObwUSQqTRng7lLy7VzS8YVmzJLssI&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>MarketBeat, 19 hours ago</sub>  
  Scotiabank reduced their price objective on Royal Bank of Canada from C$313.00 to C$312.00 and set a "sector outperform" rating for the company in a...
- [Royal Bank of Canada (TSX:RY): What Has Put This Large cap Value Stock on the S&P/TSX Composite Index Radar?](https://www.google.com/goto?url=CAESwwEBxCJF1yYb9cttI0YJ198OKt5aEanKRtrwsz28qp3xKyqml-MGSv8E6Dz82hCHnBczj1odarR9ICX_j6XSjGU1R_el58wv-Kh58Xz67cFTKQi0nazEn8ehIY36qxuS5_iPtnpx4PMw_lg7iz1vW4SsmgnvB7eVzVr5hud4xeFidSaPArd1aYTugr6dElVqU0nRXHHroXNB_YdXTWHmD7WG3nueIz1LqOv1-KO27cA2b3rhLgKDmhTL0-vsK-aFFWjpiRY&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  Royal Bank of Canada (TSX:RY): What Has Put This Large cap Value Stock on the S&P/TSX Composite Index Radar?
- [Royal Bank of Canada (RY:CA) Analysts Update Coverage after Earnings](https://www.google.com/goto?url=CAES0gEBxCJF10CCLDW4si4_Kq_3UeBYco-I4BCVEGcQfKp_Ik3zQXG8MtC7UKCrI1C1hWElaqGq_VPEmzQoRqM4cNL-Ap_JTtBPVubGb92wAzr6_Hc0GE7hdGE6R8tzNsoh2yiIgHWshK9XthHiIHyihR6izZ4gbExxpFes644XrUbmmEFtKSrIvsYGuzRPPSXPMhGv2v49azKol1MxU7R61LeIUVEkwpLEHGN7UFz635mu7i48WYpmkQZyaJW9K9QB8W1TQN4ojgfXSdEs6ugFRFFac8o&gsessionid=2iGVOkAxafPD2hye183OIDfRe8yLVlWUbE9EMRUZPkwIPJgyOf2D5g)  
  <sub>The Globe and Mail, 9 hours ago</sub>  
  National Bank recently kept its “Outperform” rating and cut its RBC target price to C$311.00 from C$314.00. Barclays Capital kept their “Overweight” rating...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 188.93 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 192.00 (-1.6%), 50d 196.29 (-3.8%), 200d 192.48 (-1.8%); 50d above 200d
Momentum: RSI(14) 42.4 | MACD -3.190 vs signal -3.244 (histogram 0.054)
Returns: 1d +0.5% | 5d +1.9% | 1m -6.1% | 3m -8.6%
52-week range: 157.85 - 217.87 (now 51.8% of the way up)
Volatility: ATR(14) 3.78 (2.0% of price) | annualised 20d 21.2%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 259.94B
Valuation: trailing P/E 16.51 | forward P/E 13.56 | P/B 2.74 | PEG n/a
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
Price target: mean 206.00 (+9.0% vs last close), range 184.87 - 223.15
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

- [Teva Pharmaceutical Industries Limited (TEVA) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/TEVA/)  
  <sub>Yahoo! Finance Canada, 7 hours ago</sub>  
  Teva Pharmaceutical Industries Limited (TEVA) · -0.61% · -8.31% · 17.47% · 25.18% · 37.91% · 361.82% · 4,211.17%. Key Events. Baseline. Advanced Chart. Loading...
- [Is Teva Pharmaceutical Industries (TEVA) Trading At A Discount After New Biosimilar Approvals?](https://finance.yahoo.com/healthcare/articles/teva-pharmaceutical-industries-teva-trading-070821525.html)  
  <sub>Yahoo Finance, 8 hours ago</sub>  
  Teva Pharmaceutical Industries has delivered very strong long term share price gains, yet recent pullbacks and fresh product approvals now put the focus...
- [FDA Approves Aflibercept-Cyyn, Interchangeable Biosimilar to Eylea](https://www.google.com/goto?url=CAESlgEBxCJF1ys2PWGlRian9eqDkpJjDEobtrZQ8juz4hQxPX40GXnB65NUmVHJJFze2LUqxJIb7awfb5ptRDntgRY1Ajv_L8IHpFgTFnD2jho0FwDFx-VtGUYRn2HbEFwvL9Hd8c3GNZwON_-yLAC2wbFtWQKPKDt7Ki-5DS_m7WFadaNT7Yl5tCiDl_tOmT9MCWxy6PVPpNM&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>AJMC, 19 hours ago</sub>  
  Developed by Alvotech and marketed by Teva, aflibercept-cyyn can be substituted for Eylea 2 mg at the pharmacy level where state law allows.
- [(TEVA) as a Liquidity Pulse for Institutional Tactics](https://www.google.com/goto?url=CAESvwEBxCJF1xFSAaX6wyUMZpCXpL_1k1lUpkQBBG2Psjpj2h-B6xSV5Wf4WPtXaR4YW06RPbdRh3LBJjC1bBOcf74jdVVvl6Ak4IvJ54k7V1mghv27rpQXimIcs-YL65o1Q2jHsTOA_ZGLLe3TrvSxHpY8kU_igtDJzw4U1oEmjTZpVhOVTh_KkcFYjQr8FmGNd33UQEoRjuV9sYIN0W_PH-ORxB-j54qxCJ1venpRPmoDpPxPtMcCwtnpDeF1SpVcDw&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Stock Traders Daily, 17 hours ago</sub>  
  Price-action only: Teva Pharmaceutical Industries Limited American Depositary Shares (TEVA) movements set the tone for institutional models.
- [Form 4 TEVA PHARMACEUTICAL INDUSTRIES LTD: David Gardiner (Transition Lead, Global R&D) For: 3 December](https://www.google.com/goto?url=CAES2gEBxCJF1xk5VQKFXvlHw7kJZuuzmRvSCDhCyNY65DifIBwGMQbnTfuyOyvGliDoj4Xsvilr9N7AWwSKDk3sTMHoPDrLY3l_Wl2Hyo4rT_T1HYsp6BGjdLUp9UjTiGOodsMbckIKEmNnew3nUFQMuZ9-eNu7NtdAxWfQQbfQNFYdCgTB5qQYtRDtRiMHjUcMTBJTYUuhs8RqPDc9LS6dPBIsfRNtEku49qa5AcA4BHoxPrxT1WnaX21kQjb1kLthnekfGIbhsyF_IBpb3h3t98bccDpZr-yj0cDljg&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Investing.com India, 6 hours ago</sub>  
  Form 4 TEVA PHARMACEUTICAL INDUSTRIES LTD: David Gardiner (Transition Lead, Global R&D) For: 3 December.
- [Teva Pharmaceutical Industries Limited (TEVA) stock price, news, quote and history](https://www.google.com/goto?url=CAESbwHEIkXXla4GGo7UMFVeOzXF0O1Htz5PzQ41HCZX5tjyPI4TrQbKTvEu8SygE8f7iFI1HYT6Wi9FIjT67lnfukUPhxC-tUtz0iEGNo56kj2Z1RMB4-9qZBIbqIfQBNStT7p-8jYA5USd2KKi-Wre5g&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  Teva Pharmaceutical Industries (TEVA) Earnings Put Its Turnaround Valuation Back In Focus.
- [Teva Pharmaceutical Industries Ltd (NYSE:TEVA) Share Price, Forecast & Analysis](https://www.google.com/goto?url=CAESggEBxCJF18dVTMCKUhmBTtyKSdR69pjkjkZpIrc7AS6TtOm9asrJQ7wLK42uH1J0qDLfei8kFE2sfzWnyMhh6OPXAnPJT_nP7Vy827A7SXEctEYkbAStbc6MXvlIOJBvrWIqWkMol5n-bcBz3vBY2Zn9qi1J__h2kL0sNhWymvEr7Ex2&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Stocks Down Under, 18 hours ago</sub>  
  Explore Teva Pharmaceutical Industries Ltd (NYSE:TEVA) share price, stock analysis, financial performance, valuation and analyst price targets on Stocks…
- [Alvotech Stock Gains 19.3% on Three FDA Biosimilar Approvals](https://www.google.com/goto?url=CAESngEBxCJF1-XwkkQ7kj3JjN3iAn6mjj-hlo47oyzSzZ1m4Wn6K5zmXQG_UFyL1LOjTuHWyyz064HJgtcEyQxIIUHR1d1cWbcFVGPCkCnqXbPk9MFfijyeArniut1TGagoDhdoysPOe--xk2Dwl5mfobfRN8FWhnyWi0UVQACdcnUKEK5plz1V9kgcUleBYalCWF3IKcTTjFSPIDSMaEk5BA&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Zacks Investment Research, 24 hours ago</sub>  
  ALVO share price jumped 19.3% after securing three FDA biosimilar approvals for the first time in one day. Partnerships with Teva & Dr. Reddy's create...
- [Teva (TEVA) Is Closing Its Kfar Saba R&D Operations](https://www.google.com/goto?url=CAESkwEBxCJF109VRvcW85G5yyROsVRoJumyx4wk66GNVcIns4Cd996LmC-4x5jznOcOlmWS1wWzIKgHO7Jy-qcB6yr5Sru7nIwenm91S7hcK3ZlgGoHcY-Uht0MEdyYhTFyWkvd1ZhKX_7H_TPpFL9FkIK9wz9beHuait5SCoGqtM57ImhhfHsBTR7M8FGefFxoiQTylto&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  Teva Pharmaceutical Industries (NYSE:TEVA) is shutting its Kfar Saba generic R&D operations, triggering an internal labor dispute in Israel.
- [Can Teva Pharmaceutical Industries (TEVA) Justify Its Valuation After The Israel Labor Dispute?](https://www.google.com/goto?url=CAESowEBxCJF16r8uXXWUPkOSy9bvNQ9T02-LAYG3YIvb809YbSfQLiUfMSFjXBsOW8ZwvEeX8mQxgH9_F1q1L_Qa6M79moK-bxFr-s0sGD1kl7O_qaHdEacq99VmZtX29OgUoqyAgfKYQqV3Qi4qtzQayD3N1OrX5rYyIFm1lgnGZTtFzQSjlFhjYOE63p2Xsd61MrbV8E7HMNiz0SvaIji3pCH1r8G&gsessionid=L8IcnxNNeWqfjIDON9LO9iOEU8fqQrf8P8ka9HsvyTrHSjuEadGstw)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Teva Pharmaceutical Industries (NYSE:TEVA) is in the spotlight after workers at its Kfar Saba plant in Israel declared a labor dispute in response to plans...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.88 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 40.82 (-4.7%), 50d 40.74 (-4.5%), 200d 35.55 (+9.4%); 50d above 200d
Momentum: RSI(14) 41.1 | MACD -0.485 vs signal -0.276 (histogram -0.209)
Returns: 1d -0.5% | 5d -1.1% | 1m -8.7% | 3m +5.5%
52-week range: 28.33 - 44.50 (now 65.3% of the way up)
Volatility: ATR(14) 1.38 (3.6% of price) | annualised 20d 41.7%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 45.37B
Valuation: trailing P/E 90.43 | forward P/E 12.42 | P/B 5.69 | PEG n/a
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
Price target: mean 50.47 (+29.8% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
Institutional ownership: 74.7%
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

- [Toyota Motor Corporation Announces Results of Tender Offer for Own Shares](https://www.nasdaq.com/articles/toyota-motor-corporation-announces-results-tender-offer-own-shares)  
  <sub>Nasdaq, 2 hours ago</sub>  
  Toyota Motor Corporation announced the results of its tender offer for own shares, which was conducted from Friday, November 6, 2026 to Monday, December 7,...
- [TM: Toyota completes tender offer for own shares on December 7, 2026](https://www.quantisnow.com/insight/sec-form-6-k-filed-by-toyota-motor-corporation-6819852)  
  <sub>Quantisnow, 3 hours ago</sub>  
  Toyota completed its tender offer for own shares on Dec 7, 2026, buying back stock from cross-shareholders such as Mitsui Sumitomo…
- [TM Apr 2027 210.000 call (TM270416C00210000) Interactive Stock Chart - Yahoo Finance](https://www.google.com/goto?url=CAESdwHEIkXXCKEovLiamOFBZ7UGNDE5hiIl_mTMX7XPGAyZ6TzJpEq0HpBPgbwdr7oLMVKYK7MY3lk5DAvu002kyjgACfnOfSPVLVVHiXujqdY0jYZ0l7z22XBE-_-vrm04pQ3R24D5QMPYAJ-UjiHxOHJmCTNFKh-y&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Yahoo! Finance Canada, 16 hours ago</sub>  
  Interactive Chart for TM Apr 2027 210.000 call (TM270416C00210000), analyze all the data with a huge range of indicators.
- [Shareholders offered to sell nearly 275M shares back to Toyota (TM) at ¥2,725 apiece.](https://www.google.com/goto?url=CAESqwEBxCJF15U35aMle4kc4sM8MnHhefQH3O1c4aPUd2lxKJof0EXsDyixgvgLB8Du8vNjk7bmdA4uqHeWNoQgpC1_VRVa2Fe243rpp6Im5TEMHZTNQrKjR7_yq3cELUSzKZ1BvoFhmogrZQci2CZlJJIFipgFxvpoyWGOFttCoqSX5mTimMnIfc8BWB9oZoGwcfCw1yZjfaKIQ71FYW3hZTvXjKPq0J2-J29cf2A&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Stock Titan, 4 hours ago</sub>  
  Purchases were allocated pro rata. The board authorized buybacks of up to 610 million shares for up to ¥1.3 trillion through Aug. 4, 2027.
- [TM Jul 2027 180.000 put (TM270716P00180000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXX_zlHMFtZx2ugYWiHOd-OkIahI6ZQKDJS5OgN5j5ajLnT8TmLBp5_2GJOot_5cXl74GjN9Gww7NZPwnS3MHvdYvg4z6KT3cJJRlf6rHlCcQpExwMvD_GOBPaq2m35gXFKrzr9r11xh24GHODL&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest TM Jul 2027 180.000 put (TM270716P00180000) stock quote, history, news and other vital information to help you with your stock trading and...
- [(AMAX) Advanced Equity Analysis (AMAX:CA)](https://www.google.com/goto?url=CAESkwEBxCJF1yHwtKUBu5RbHPnnyuL8qiDf4Zr-ZEphA4w0xSOlc2On6cMoJo1vVfQzwxKJorudnU4MKS1SBfwIGUAP6YN7ycCVCoDK8-Cl5RQiCNOX2rgVYs1cfUQfEOWspQ6f6JMV_YRw8NRhc695wW7DKJo3MY9hqJko2wZTEYPjPkHPAi3-vF9hKfUPUyDhc9GKQm0&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Stock Traders Daily, 6 hours ago</sub>  
  Advanced Equity Analysis for Hamilton Gold Producer YIELD MAXIMIZER TM ETF (AMAX) with Buy and Sell Signals.
- [Trucks, Sedans and Hybrids Parked on Your Street: $90,000 Across These 3 Automakers Pays More Than $2,900 a Year](https://www.google.com/goto?url=CAES0wEBxCJF1yLBmrdRRBIDL8GTlTBGatOUBMkDPTYdtvNkUCkqrIWk3WNrA1ltiqyRU9jcBhOun6H3MtwN92Nyw-7kJ_HDwVG-vo0TcRIDY_tAIY9qAaZo5O2AXqtBBM2MKTwFa1rQrZG2hT_9h38NDkyLQVZYwIggv1qDnqcA9xteHhKeV9kyL7BI3d16vdr4q12d69jH-f_WVvY-Q-ZYq8Ae-iXtke7yBlbAwGofOwq6nAAcO1ugnjKeCt2gXPsL7IqmBtzmPBiNMKe38IseBNkN6JfO&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>24/7 Wall St., 24 hours ago</sub>  
  Most vehicles on American roads come from a short list of automakers, and three of those names also pay dividends. For retirees on a fixed budget,...
- [Gartner predicts preemptive cybersecurity will account for half of IT security spending by 2030.](https://www.google.com/goto?url=CAESqAEBxCJF15vN4nlpBxR3UlgGGew-3f7ij5cgdBMFYwI5xU6UvcMbG_93Q4unOP8YMKIlRNFXeHXD13TogrI_yUVGzyOEdQ3UVz7jdEMj0pXkG7mgPIHIzweW2vjwArCuqyUAO0I4j3aUFgydabheZpAgsbPEZ6-PQNu2EipSvew1KxnHjTIWB1Ks6Y-11OqZ9ReUIqBYvjgL5jdBA1EmPCR5UziGY_TaSxY&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Stock Titan, 1 hour ago</sub>  
  Preemptive cybersecurity solution to stop ransomware before its deployed. SCOTTSDALE, Ariz., Dec. 08, 2026 (GLOBE NEWSWIRE) -- CISO Global, Inc. (Nasdaq:...
- [TMPV Share Price, TMPV Stock Price, Tata Motors Passenger Vehicles Ltd. Stock Price, Share Price, Live BSE/NSE, Tata Motors Passenger Vehicles Ltd. Bids Offers. Buy/Sell Tata Motors Passenger Vehicles Ltd. news & tips, & F&O Quotes, NSE/BSE Forecas](https://www.google.com/goto?url=CAESqQEBxCJF159GO6JmREAa72AypwS4imJIu5KVf6jujH3Bo0cAFbpveLOXAlRzKb2P4Z0uzXKcNKnYG-FoKUc9-hrmSvPtYG5-FPojB-5zrMby3BAxnimNfKtN93_7zZNJcY95ruWKPEf8yriTVZB0Qe7oZZP6XVA9ZivY1bjMjRZP19uvINJdfe8e2CCI2HauwaiNq9oCLf4e8RN1VOwsC20DeWFGanceurAt&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Moneycontrol.com, 5 hours ago</sub>  
  TMPV Share Price: Find the latest news on TMPV Stock Price. Get all the information on TMPV with historic price charts for NSE / BSE.
- [James Hardie Brands TimberTech® and StruXure® Expand Outdoor Living Portfolios with New Products for 2027](https://www.google.com/goto?url=CAESswEBxCJF1wskbNtFIgptGHiiWWclODCCdqEA9cs0L6PlJHKlPqCwhK_IzDZwlUY5TW1wf3auxCZR5aVQqmr3Alps6AIlmT7PQdV-QTHJ9fIrUZJgS8KOhkhtGTZ2QeRzU6xnu5Ry_KGOp8JCN46Gi5GveG85atFs199ULKmcQLQwHvoeG_RCAG_DcuXP_17IqXghI6PhFqISVglUCCzxIjuig1gkqmJLyZ9MffFyieUmvtvR4g&gsessionid=Z9fA8if_yWgryHfggCZAvSTDWxHzR1B2Oo75M5ZT390x2Qo9ZES5YA)  
  <sub>Quantisnow, 24 minutes ago</sub>  
  New TimberTech<sup>TM</sup> Low-Profile Aluminum Framing and Decorative Panels for Impression Privacy Screen, along with new StruXure<sup>®</sup> Shade, give contractors and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 211.61 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 212.72 (-0.5%), 50d 201.29 (+5.1%), 200d 195.75 (+8.1%); 50d above 200d
Momentum: RSI(14) 52.8 | MACD 3.207 vs signal 3.772 (histogram -0.565)
Returns: 1d -2.4% | 5d -1.0% | 1m -2.1% | 3m +10.8%
52-week range: 166.50 - 248.29 (now 55.2% of the way up)
Volatility: ATR(14) 4.11 (1.9% of price) | annualised 20d 23.2%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 248.35B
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

- [ExxonMobil Holdings Corporation (XOM) Is a Trending Stock: Facts to Know Before Betting on It](https://finance.yahoo.com/markets/stocks/articles/exxonmobil-holdings-corporation-xom-trending-130003823.html)  
  <sub>Yahoo Finance, 2 hours ago</sub>  
  Exxon (XOM) has been one of the stocks most watched by Zacks.com users lately. So, it is worth exploring what lies ahead for the stock.
- [Exxon to exit Indonesia's Cepu oil and gas block, upstream regulator says (XOM:NYSE)](https://seekingalpha.com/news/4680328-exxon-to-exit-indonesias-cepu-oil-and-gas-block-upstream-regulator-says)  
  <sub>Seeking Alpha, 1 hour ago</sub>  
  ExxonMobil will divest from its 45% stake in Indonesia's Cepu oil and gas block, the chief ​of the country's upstream regulator said.
- [Analysts Have Conflicting Sentiments on These Energy Companies: Baytex Energy (BTE) and Exxon Mobil (XOM)](https://www.google.com/goto?url=CAES8QEBxCJF1wAnf7CQJA2E4RzyT7oFNo64wyjE12jR8ILzJbTud-QOZyApGUWFREDmMNyUXTtFXP1QMWC0-plKzCQgao8qBRKvjUXM83koos_B3H41ex3biRi8fdu-V-034U2Yanmv5ln8cCR6abPmoqhklWvhW2dV7R1d1Jgg8th4EzTTRymjCoczsX0eWtWpOi5NPcGph4qivaLn1-itNT4QY10Prcl7Z1eIcYlyzfLU-l6WUWx6Nhjo0wpdW82JUmX04Oq2wGhuvyipb03OthEe-o3S5hTqjT0LKA3v98KyOT7xFPuH2KjtASoqNtmFsYdn&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>The Globe and Mail, 5 hours ago</sub>  
  Companies in the Energy sector have received a lot of coverage today as analysts weigh in on Baytex Energy (BTE) and Exxon Mobil (XOM). Baytex Energy (BTE).
- [RBC Says Shell Could Raise Its Dividend 20% and Restore Its Pre-Pandemic Payout](https://www.google.com/goto?url=CAEStQEBxCJF19fWENk0mN8w7d-cNjjYXJRoUsrpeGJrtU85AJNJj71ZXYRFbqcLux5yrlsz875O1SSZF6smRTAA-2SCPFPuv-Y2rQul5Qp5CBYTJ4iBP6aQ3L8qwSXYRiW64IKYS2hA559aa6rFrnsJycs5n8ihAe4LoOYI87nd2V6zYhGLtNyr8isz_mON-8QhBSzNQk6exwMcHlN5x6t3CeT8-wedZbpFFZ34N1PSQvQlgoYrE3D0&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>24/7 Wall St., 2 hours ago</sub>  
  RBC upgraded Shell (SHEL) to Outperform, projecting a 20% dividend hike that would restore the payout to pre-pandemic levels.
- [ExxonMobil Reportedly Considers Selling $10 Billion Indonesia Oil Asset](https://www.google.com/goto?url=CAESvAEBxCJF1-kqXP2a4LeihxKvFdth_6ZKF6FR2fAQW5feuhtX5WL6ksS4I4gEc4A1oMBp6kn7cDUlmHbhxrwyJkF6Smw3XRlGgYbCOZPlaRWRO6cXvmIwZI8JxfGxAs9Y_6h5lHUmsqQdEFT3mAeHilbzZpjv1rpMtqpS-O0wpZcr6t1nj21P98BvWtr3jlZaDzBzxh2Ab12Z1tv3bfsZWHvb4Rd86-Hw5wdFXLNgQSPfviK-rZ6Y0DxhibsjMg&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>Benzinga, 2 hours ago</sub>  
  ExxonMobil Holdings (NYSE:XOM) is reportedly considering divesting its stake in Indonesia's Cepu oil and gas block, according to Reuters.
- [XOM Sep 2027 185.000 put (XOM270917P00185000) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXh2lsy1xwLYdiJh3hTBDvrib3cuQSHeD4u-dD1xlItG2GzRCq45qTUeQrkxISfewUdXMS8oXCTOuf1CDI0rj-PNsA-lEUMLCuQ8q7mEl-Wl7pJqn-7TFtEG6tIB36GvFSg4OCAVFWD5NmbY6p&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>Yahoo! Finance Canada, 13 hours ago</sub>  
  Find the latest XOM Sep 2027 185.000 put (XOM270917P00185000) stock quote, history, news and other vital information to help you with your stock trading and...
- [A 70-Year-Old Living on Social Security and $900 a Month From His IRA Will Sell $130,000 of Exxon Stock He's Held Since 1994 and Trigger a Tax Torpedo](https://www.google.com/goto?url=CAESgQIBxCJF1xkZM_4Nf8v7ncoZfFXWQV3mZWB-mgHTwN7j8l5HziYtPK9yN4Pou8EyvKvjZAompwcRmafhh8jHcsJt-Qc2yuyhrf6SPNirmWRz2NtToOkrdycjLDQ91aapLlXO0pFwa7LBgriRLnI7cduene9re5rQ3zBFAJPbW523v-IOQ_hxwPlh7OEEJlN6ZvOPjhJbEDEBkHeDq1K6RrMeLXZxLAZOfqweR4l6xW8cUk1ejdu_UwAl6WHHZj24vmSxWYBvAkbAkkS0n-x6vt_E2BX1qXcGJiO6apjU7aSjBqMK8Kg9mpQGP1VZvjxe2gp6zZOIJqkJD4LtRIFBPR06wg&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  He bought Exxon Mobil (NYSE:XOM | XOM Price Prediction) shares in 1994 and has never sold them, and he recently turned 70. He lives on Social Security plus...
- [XOM270122C00185000 Interactive Stock Chart | XOM Jan 2027 185.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXXZLdXWqwkfYNbxTb8TVx_Qm4ke-n2tK9V_lT4QRZwbaXT3ou9FyJbIHm7dKHzs0oNZqIhaVOyAGERMBI_XsVhGld2y5PMyaJyzrK5U26Kkt_e8K9V873SL1qpIoc2nJCTAaErtp1t6DU&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>Yahoo Finance, 14 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...
- [XOM Dec 2026 152.500 put (XOM261218P00152500) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAEScQHEIkXXikJbEz_Tbp-APldNRyCKhutD1yDvcGd9XvmpPYbfI0fgLdSqZBneIJOmVob4KKJPGQpRu7tOQ9r8gGsNSPqCFX1g9M8B63vvePlbrRH35qDdvvOLvcr8aeOn4NTLBNx5LohnJZwtoRe9URKR&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Find the latest XOM Dec 2026 152.500 put (XOM261218P00152500) stock quote, history, news and other vital information to help you with your stock trading and...
- [XOM261211C00245000 Interactive Stock Chart | XOM Dec 2026 245.000 call Stock](https://www.google.com/goto?url=CAESbQHEIkXX9--FPr_D0W0h3SGbfV0KvV4l-NofkDHiA_1aU-iuXaIjt4hvo3CH1n7dwdMNvKdyQ91VvCQbN01Fc_iIDNWvToaz-VbeCA_vu-vX78MRecFgWm3KrRSv71WWZUXyeI0gikscoNmU3Uk&gsessionid=ElZtdH78duOy5V_bIy94opl_osjgZub9MS7yQiPsB1GVzaUG_0IC9g)  
  <sub>Yahoo Finance, 15 hours ago</sub>  
  At Yahoo Finance, you get free stock quotes, up-to-date news, portfolio management resources, international market data, social interaction and mortgage...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 162.85 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 162.69 (+0.1%), 50d 168.95 (-3.6%), 200d 157.43 (+3.4%); 50d above 200d
Momentum: RSI(14) 46.1 | MACD -2.170 vs signal -2.655 (histogram 0.484)
Returns: 1d +0.4% | 5d +0.5% | 1m -1.8% | 3m -0.8%
52-week range: 114.68 - 187.25 (now 66.4% of the way up)
Volatility: ATR(14) 3.42 (2.1% of price) | annualised 20d 22.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 664.30B
Valuation: trailing P/E 16.77 | forward P/E 13.04 | P/B 2.50 | PEG n/a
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
Price target: mean 184.55 (+13.3% vs last close), range 162.00 - 213.00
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.41 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 26.40 (+0.1%), 50d 27.19 (-2.8%), 200d 27.45 (-3.8%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD -0.154 vs signal -0.228 (histogram 0.073)
Returns: 1d -0.1% | 5d -1.1% | 1m +1.2% | 3m -8.9%
52-week range: 25.44 - 29.49 (now 24.0% of the way up)
Volatility: ATR(14) 0.23 (0.9% of price) | annualised 20d 10.9%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 27.60M | fund size: 729.00M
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.48 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 29.86 (-1.3%), 50d 31.69 (-7.0%), 200d 30.04 (-1.9%); 50d above 200d
Momentum: RSI(14) 36.4 | MACD -0.601 vs signal -0.699 (histogram 0.097)
Returns: 1d +0.2% | 5d -1.5% | 1m -6.5% | 3m -10.3%
52-week range: 22.36 - 34.10 (now 60.6% of the way up)
Volatility: ATR(14) 0.43 (1.5% of price) | annualised 20d 15.5%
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
Three-year record: +12.8% a year | beta to the market 1.09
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
US inventories, week ending 2026-11-27 (published the following Wednesday)
  Crude oil: 422.2 million barrels, +3.3 on the week (a build), 37% percentile over 52 weeks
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
Share count change: 1 week: -17.6% (-340.92M) over 7d | 1 month: -12.2% (-221.72M) over 31d
Shares outstanding: 54.13M | fund size: 1.60B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.11 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 90.62 (-0.6%), 50d 91.10 (-1.1%), 200d 94.20 (-4.3%); 50d below 200d
Momentum: RSI(14) 42.2 | MACD -0.435 vs signal -0.399 (histogram -0.036)
Returns: 1d +0.2% | 5d +0.2% | 1m -2.0% | 3m -4.3%
52-week range: 89.72 - 97.74 (now 4.8% of the way up)
Volatility: ATR(14) 0.47 (0.5% of price) | annualised 20d 7.3%
Volume: 0.06x the 20-day average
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
Three-year record: +7.0% a year | beta to the market 1.02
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
Share count change: 1 week: +0.2% (27.44M) over 7d | 1 month: +1.3% (169.22M) over 31d
Shares outstanding: 149.42M | fund size: 13.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ High Yield Corporate Bond ETF (HYG)](https://ca.finance.yahoo.com/quote/HYG/options/?date=1794528000&straddle=true)  
  <sub>Yahoo! Finance Canada, 11 hours ago</sub>  
  View the basic HYG option chain and compare options of iShares iBoxx $ High Yield Corporate Bond ETF on Yahoo Finance.
- [Ishares Iboxx $ High Yield Corporate Bond Etf (HYG) Stock Price | Quotes & News](https://www.moomoo.com/etfs/HYG-US?chain_id=Name1K9-3FXPhg.1lf7c00&global_content=%7B%22promote_id%22%3A13764,%22sub_promote_id%22%3A64,%22f%22%3A%22www.moomoo.com%2Fcommunity%2Fprofile%2F102684281%2Fpost%2Fall%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest Ishares Iboxx $ High Yield Corporate Bond Etf (HYG) price, quotes, financial information, news, and analyst ratings on moomoo App for your...
- [Tuesday's big stock stories: What’s likely to move the market in the next trading session](https://www.google.com/goto?url=CAESmgEBxCJF11Ky7dR4PnaxbhGPKO4oRrcuzC19mPlTUX64QaYq-sd7oO61KYnCnddvl-RkioyH3hlUi08pLZTHEhwuSmnMSzOWSgf7W-21N5mr3S7Qm28pLgiWEHV1vT5mpqwQXXlGVr3f8cPSxfOyXwCZiVsI85jBSdOoLwljsTI6XTBqfWrKZ_mioSsQLtZENrAUtEVr7pFi-RLX&gsessionid=P81y10KRTjGj0-h_BeDSnLlYutsvc0tnpPKHSX0kT0cBRKpQOkSXaQ)  
  <sub>CNBC, 15 hours ago</sub>  
  ... and Financial News, Stock Quotes, and Market Data and Analysis. Market Data Terms of Use and Disclaimers. Data also provided by Reuters logo.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.22 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 76.58 (-0.5%), 50d 76.93 (-0.9%), 200d 78.98 (-3.5%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.253 vs signal -0.242 (histogram -0.011)
Returns: 1d +0.1% | 5d -0.0% | 1m -1.3% | 3m -3.5%
52-week range: 76.16 - 81.18 (now 1.3% of the way up)
Volatility: ATR(14) 0.27 (0.3% of price) | annualised 20d 3.5%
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
Three-year record: +6.4% a year | beta to the market 0.58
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
Share count change: 1 week: -1.4% (-251.42M) over 7d | 1 month: -0.8% (-134.34M) over 31d
Shares outstanding: 228.09M | fund size: 17.39B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://kalkine.ca/by-topic/mutual-funds-etfs/what-lies-behind-the-12-nav-gap-at-gabelli-dividend-income-trust-nysegdv)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Top Tokenized ETFs by Market Cap](https://www.google.com/goto?url=CAESXQHEIkXXDa-zl3lkLqw-jXR8pTEjhCP4lfYMJGsW-f6vukwGlqNsQEgOVLlzt-52-Y2g2xwAIRhR8-7CdpHtS0XNw0BnbWLrdEOLH2ws3qZlMSTGv5oCVP-bkzTdLw&gsessionid=wlBx18uicOboaPaNL9KxtzWVf9dR8xxVsM60zFbZ17BeASFtX0x6Yw)  
  <sub>Coingecko, 3 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAES0AEBxCJF1-FBHd2Bdu5Nz6i3qZz8zdroxGZX-CcvS9kwT68k8XsKCoJMeiRNR5qIvTiiTtdKy_NlWIoXnmgeGWKl0V4ZYOfBIUcy2oLFgDJwuOwilkYVHQqKUcUS4g5vTVzgtH6_nhM7-qdGAw9GpBMHBJMmFE1TBed0HcZ_ghjALIQvX0OndxeaQQtLWgUcIR4kXvG0J2Kz-yAxerS_zPZWYd4wTHGDtKzoe05bc-iUxmh5EGO9tSde3TzzGVs4wEr3qOj8vgFoyoSvxJCi-lVZ&gsessionid=wlBx18uicOboaPaNL9KxtzWVf9dR8xxVsM60zFbZ17BeASFtX0x6Yw)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 91.03 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 90.94 (+0.1%), 50d 90.60 (+0.5%), 200d 93.19 (-2.3%); 50d below 200d
Momentum: RSI(14) 50.6 | MACD 0.002 vs signal 0.057 (histogram -0.055)
Returns: 1d +0.1% | 5d +0.6% | 1m -0.9% | 3m -1.0%
52-week range: 88.92 - 97.99 (now 23.2% of the way up)
Volatility: ATR(14) 0.46 (0.5% of price) | annualised 20d 7.8%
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
Share count change: 1 week: +5.6% (2.44B) over 7d | 1 month: +6.0% (2.60B) over 31d
Shares outstanding: 501.83M | fund size: 45.68B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Inside the Ticker: AVSC vs. TMSL](https://etfdb.com/equity-etf-content-hub/inside-ticker-avsc-vs-tmsl/)  
  <sub>ETF Database, 48 minutes ago</sub>  
  In 2026, the iShares Russell 2000 ETF (IWM A-) was one of the rare out-of-favor ETFs. However, investors have embraced some actively managed small-cap ETFs.
- [Is Invesco Russell 2000 Dynamic Multifactor ETF (OMFS) a Strong ETF Right Now?](https://finance.yahoo.com/markets/stocks/articles/invesco-russell-2000-dynamic-multifactor-102002034.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Designed to provide broad exposure to the Style Box - Small Cap Blend category of the market, the Invesco Russell 2000 Dynamic Multifactor ETF (OMFS) is a...
- [Russell 2000 Today: What Small-Cap Investors Need to Know Before the Opening Bell](https://www.google.com/goto?url=CAESuQEBxCJF12TXKqnDBzfPFASzpdZOgUgf6j1h_1zbUHG9Zek145JjmwfehOWXOULAYxwyKQQ9qajfzHfkiyDpqjnGrN1gnAuOB2tDpCn6MvPieJOtayoTI87JMUHTohIPVl5YXeXQpJA_lojGOGApt2IFfNubzQkOA-VU53hOZSJgP5perBbkhhwK84ZFFZsAK314He4HPZL9RgiDPvHUmzrIEfOE_0nViKucBkIY1khp_NV2z-tZ_9I25w&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>24/7 Wall St., 29 minutes ago</sub>  
  IWM, the Russell 2000 proxy, faces a Fed hike with 95% odds, and small caps carry more floating-rate debt that resets faster. Small caps rose Friday while...
- [Stock Market Today: Dow, S&P 500, and Nasdaq in Focus at the Opening Bell](https://www.google.com/goto?url=CAESrgEBxCJF1-PE_DY9kPUW_G1o23C563HSQ63PlM-UcNTzJTforov-dWqWtF1KOjz-LnUNRU8yYuYt_km3e6tEC81_cGvwS_gduCSMGZ1JVtuAc-RPleqitNn0Dn9q6EA5lfkFqT0cCJf19ekn4A7Ec7PZmyHVXaKSFaYk-O1x6D8hiwfLYcQssFYrcvy5PBTD5mhjCtwz_3L279wWfC-bHb0xxuHVhPls3XiY76SgGDs&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>24/7 Wall St., 30 minutes ago</sub>  
  S&P 500 futures are pointing to a modest rebound after NVIDIA (NASDAQ:NVDA | NVDA Price Prediction) led a tech selloff on Monday.
- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXXrHAXg7rQ2V2PzN20iKi_hUovo5ErW_P0mM6ulD9bx-u5r5wFURXI28EZ0C7iaHwi_B9HwD7BvaOJz5Bv8ngpLdAd8UTM6pwIfxVp5J9xEHA45kJ1xsNnoa3zUA5H&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Find the latest Invesco S&P 500 Equal Weight ETF (RSP) stock quote, history, news and other vital information to help you with your stock trading and...
- [Poor Markets Don’t Scare You Out, They Wear You Out](https://www.google.com/goto?url=CAESngEBxCJF104zXXa-VaQsBCyM2j92Bap2tihmI8WnJ_TR51evxOBmqwBH8GkUXmV2qGo71rLhsp0ljLcvzqY1sxJHW1bWjYdXQAvTX-cBNPtNXuEQ-zCxR3-3r6bu_-hyMAugzFVsBtZcsvUZbu4Zm46FqilBD_fPA5ZrYGsaBUIdas5foNMKkoLKGm7jgTH15EgQ9gUp3-63CEjDtuagyg&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>RealMoney Pro, 17 hours ago</sub>  
  Monday's action was ugly, but what was most notable was the steady selling. There were no major spikes in either direction. It was a slow grind lower,...
- [Form 4 iShares Russell 2000 ETF For: 7 December By Investing.com](https://www.google.com/goto?url=CAESpgEBxCJF15O7mKqsDXpDx_R4v8Lbd2VfYf47PYEfp3GeMjc6MfENMRIt3VwUDjFruhCo0MXueSDaya2mNjKoRRFPLkDN9JobLMiHmzi96jtusW8mflmgFSlowgooYDkID7ZJ2kGcqsYHEz5GELXqhnZPukaRG9KjtMbRVrapk7pmfX6LPXQu5FvHlTUfYU4QVHXkF4uloZ1CVPIRYW-oWt_IDFMao0pn&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>Investing.com UK, 21 hours ago</sub>  
  •The Contingent Income Issuer Callable Yield Notes Linked to the Least Performing of the Nasdaq-100 Index <sup>®</sup>, the S&P 500 <sup>®</sup> Index and the iShares <sup>®</sup> Russell...
- [ETFs que Investem em Ações de Edgewise Therapeutics, Inc.](https://www.google.com/goto?url=CAESfwHEIkXXBPCDRazaJe3ZKkf-ww5nWPTiZludkcfAD9wxeTocibnDVTyMHy0MuhyJ64et7ufjKHdUFc1U7YvR-2p4Q7crQg4O93u033qCF-zW-p_ZNFxMj9YVvBtlMUGOa9rNhKW4Pv7iCLNhGTebopqMu1MAZLMV7jbQ811z35E&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>TradingView, 17 hours ago</sub>  
  Explore fundos que investem em EWTX em uma única lista com preço, índice de despesas e mais estatísticas para uma análise aprofundada de novas...
- [S&P 500 Today: What Investors Need to Know Before the Stock Market Opens](https://www.google.com/goto?url=CAESrwEBxCJF10L6LojmKPcy3BR06XKrU30aJ97ND4iIFTXu_SSIxRWsMmUBtlOtkm8FZxQIIcEUYKpf7WFgrkw8ubpTeH8KjKOXzbeFS_KnW_531PLwzhmpuZtekIi_tl7VsrU0Pnhh-YjZ80aOUeO9BT8TtXjy8HJns1RES6L7z8HTwjiO7RNekjCPSxv4S627LOXHJrgPLaR1NhN4YhHZdCBM7EWfsWEUNb7_q2NgjW77&gsessionid=PLTyWO6cuxa3bSWSaDv_lMLbNLxojTlaxNtXy2GUHD_VCEqgwuQIIA)  
  <sub>24/7 Wall St., 24 minutes ago</sub>  
  The S&P 500 is pointing to a slightly higher open Tuesday as policymakers at the central bank gather for a two-day meeting. Traders broadly expect it to end...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 269.79 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 272.40 (-1.0%), 50d 275.67 (-2.1%), 200d 280.04 (-3.7%); 50d below 200d
Momentum: RSI(14) 44.7 | MACD -1.042 vs signal -1.532 (histogram 0.490)
Returns: 1d -0.6% | 5d -2.1% | 1m -1.4% | 3m -7.2%
52-week range: 239.61 - 305.09 (now 46.1% of the way up)
Volatility: ATR(14) 4.85 (1.8% of price) | annualised 20d 23.5%
Volume: 0.08x the 20-day average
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
Three-year record: +15.1% a year | beta to the market 1.28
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.36 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 281.05M | fund size: 75.82B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [December 21st Options Now Available For iShares Trust - iShares iBoxx Investment Grade Corporate Bond ETF (LQD)](https://www.nasdaq.com/articles/december-21st-options-now-available-ishares-trust-ishares-iboxx-investment-grade-corporate)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in iShares Trust - iShares iBoxx Investment Grade Corporate Bond ETF (Symbol: LQD) saw new options become available today, for the December 21st...
- [AI-driven debt surge upends 40-year structure of U.S. bond market: Investment-grade corporate bonds surpass mortgage-backed securities](https://news.futunn.com/en/post/1006698479/ai-driven-debt-surge-upends-40-year-structure-of-us)  
  <sub>富途牛牛, 17 hours ago</sub>  
  Withinthe Bloomberg U.S. Aggregate Index, the face value of investment-grade corporate bonds has risen to approximately $8.2 trillion, while mortgage-backed...
- [Saba Capital Management, L.P. Adds to Highland Opportunities and Income Fund (HFRO) Stake With Small Open-Market Purchase](https://www.google.com/goto?url=CAES1gEBxCJF1xnZ2uVlCMp0VP04OOejNJRcE2lL2YoBZlatthl9zRNV1e3mrE3cZCBRZWduESno0b7EAS1fc0z4yw03OGloyMYQtkp6iml-pJ9xWUI3xmMZ87gQkjeVboWTws5o3P7huAWi6tQF8KrVSWiPDntCFGh9bEG392OAHM_fZxu8TS-IHNOrVr87sy_MeatpdmoAHIdXZI_ahKWRcO5SXFw_7f6Z7kocUW2RuGIicee5XwBPXhuluipR_9cSWP4bQX-UU9fiE7arDyAoJSPETYFXKb9q&gsessionid=unzkArQYocI9EJcRRuRu_6ORQ1usZA7A80FhWqPBUGbx0j5-Rlxq5g)  
  <sub>GuruFocus, 11 hours ago</sub>  
  A Modest Add to an Already Substantial Position Saba Capital Management, L.P. (Trades, Portfolio) reported an incremental purchase of Highland…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.41 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 103.39 (+0.0%), 50d 103.32 (+0.1%), 200d 106.74 (-3.1%); 50d below 200d
Momentum: RSI(14) 48.8 | MACD -0.114 vs signal -0.083 (histogram -0.032)
Returns: 1d +0.2% | 5d +0.5% | 1m -1.1% | 3m -1.8%
52-week range: 101.83 - 111.72 (now 16.0% of the way up)
Volatility: ATR(14) 0.50 (0.5% of price) | annualised 20d 6.8%
Volume: 0.08x the 20-day average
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
Share count change: 1 week: +5.4% (1.72B) over 7d | 1 month: +6.1% (1.93B) over 31d
Shares outstanding: 324.77M | fund size: 33.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is Invesco S&P 500 Equal Weight ETF (RSP) a Strong ETF Right Now?](https://finance.yahoo.com/markets/stocks/articles/invesco-p-500-equal-weight-102002136.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Making its debut on 04/24/2003, smart beta exchange traded fund Invesco S&P 500 Equal Weight ETF (RSP) provides investors broad exposure to the Style Box...
- [RSP, MTD, CCL, ALLE: Large Inflows Detected at ETF](https://www.google.com/goto?url=CAEShwEBxCJF15ly_r1BctcPPQwbPU8SLPj1kUQnxf7da4XYpnRT7zlgF_ZwpD5bflB5wqO3-MTIrFnt9iJXAsCRrBGjcn7qR69kFDV2HfUImN7sWSMqU-03SYuL6x_mAQGWzP668ucb4eHIxlRCCjRdDHc8y7rDPzMokUGRY_IQP33jOaTs947iHMA&gsessionid=Rkx7yeljd7G5Xa6tTfmzTVq3VtN4JRrhuApTqq9OqxopBUqiKPubOg)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Looking today at week-over-week shares outstanding changes among the universe of ETFs covered at ETF Channel, one standout is the Invesco S&P 500 Equal...
- [Cboe Global Markets, iShares Bitcoin Trust And More On CNBC’s ‘Final Trades’](https://www.google.com/goto?url=CAESuAEBxCJF1z2PJyIFBCxxk95xpiKI1Y_oeCiJaXYUYYTfnSw070p0VUiLmqZjzlzpIt34Z4VlZLA4Ca6WnXGkyB3NVpd5GeOc64R6OXm9DMAL-nOEoixJymlfnyKWwY7C02QwYTSjiih1oHSVp86u6G3zSTF-4EzSSngGNgyoulWK3AC8DmMcU2U4TA_K4pDCurL_xmVeSsVduH8iJ_Etr-_qC1AnkPcOo5tpAilErvIKyPbQDj-vcCHn&gsessionid=Rkx7yeljd7G5Xa6tTfmzTVq3VtN4JRrhuApTqq9OqxopBUqiKPubOg)  
  <sub>Benzinga, 3 hours ago</sub>  
  CNBC Final Trades: Snipe picked RSP, Weiss chose IBIT, Terranova selected CBOE, and Brown chose LOHA; Bitcoin fell 1.2% to $47669.
- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXX0BGl5XcXKBqAbe97IAmPvUw4FktSqVVRNd89-SIkDO9eF7paerkW09OKv-7gWLpu1ME26QamRGTQIAfC89_dQFffr0NbsVilkQW1E-W3pqDWJCDnQF7pmkyiFSBryg&gsessionid=Rkx7yeljd7G5Xa6tTfmzTVq3VtN4JRrhuApTqq9OqxopBUqiKPubOg)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Invesco S&P 500 Equal Weight ETF (RSP) · 0.04% · 0.80% · 4.79% · 12.72% · 13.43% · 38.90% · 762.50%. Key events. Baseline. Advanced chart. Loading chart...
- [ETF Inflows Near $2 Trillion as Investors Diversify](https://www.google.com/goto?url=CAESmQEBxCJF18VvBlXYPykb0lfJ8aBg7cH7yJOXtIBmjmNXn2DnQCSn3WR1RbYDY4m1KHP0_BS9MB2DfPw37XZtPjz0NL63tlxQRKwSrevjt8wDCmtLxawbnm52tCHmJobf24ypKCfhk-zzOl0l4IZj9VJlx_KuONTKOzlaJMZc-AGJh0LSGJ-djIgWLpBaRy0UdIf61jPsEL-ZNKY&gsessionid=Rkx7yeljd7G5Xa6tTfmzTVq3VtN4JRrhuApTqq9OqxopBUqiKPubOg)  
  <sub>ETF.com, 20 hours ago</sub>  
  ETFs took in $27.4 billion last week, putting year-to-date inflows within a hair of $2 trillion.
- [The Magnificent Seven Are No Longer Leading Wall Street's Recovery. Here's Where the Money Is Going.](https://www.google.com/goto?url=CAESzQEBxCJF1-X1-KgETu0soGmmsetlmFKuI9_YVXQ5PW5ztC4qWcib1EgaRRWUEEzdZKnL3IjwrPKpp87Q3JiZGtg-C9gOB7aZl4PNhlrbDA_QnOqToGaoST8FaWS0Dw_m2QZpeao0jXJuCs-YuyZ60R6XOPdMXR7_2-6tYSkjteZpY0arXASIQkDXNoChOOAHz3Iqs_7ktiUUkXyAB-BcgdOEP6VcMHDlWkn38BoKHZ5ywYtuIv3MDUR1ikNEGPd92oev9XGAr7Y83E0gkr0V&gsessionid=Rkx7yeljd7G5Xa6tTfmzTVq3VtN4JRrhuApTqq9OqxopBUqiKPubOg)  
  <sub>24/7 Wall St., 23 hours ago</sub>  
  Owning the Roundhill Magnificent Seven ETF (CBOE:MAGS) means you bought a simple idea: one ticker that holds the seven companies that drove the AI boom.
- [Investors Put Nearly $2 Trillion into ETFs in a Year: Which Funds Attract Money While Cryptocurrencies Lose Billions](https://www.google.com/goto?url=CAES6QEBxCJF172ZpZ-hlIhcISTlJR1RLqdRUjgUBR3kuo_xusCI7b9_K5KXgDYUNz5lC0qqQS_QopdNL-yQIL1SnJGMssYJ2mbXooSHVuTMJo_9l4FlHa8Mu08IRYQuioXOcK_RqCo5KnLDdySuiGt7IUzSYI4tvBn9FZcII7vt4kDT5TY-SIT_WMoSqF5RynVi_pIFKhcVNGcfFVQ6i036XUQpOCD4SQMfKQz8d_usk3Fu8vtKkUpZ6fbOrePcuQZj_VUPlU6Rhk1nS7vuv-OjmTzRnuOFxRgZiZHfeZD9yYJdvMm0GewB3Sm0pA&gsessionid=Rkx7yeljd7G5Xa6tTfmzTVq3VtN4JRrhuApTqq9OqxopBUqiKPubOg)  
  <sub>WEEX, 4 hours ago</sub>  
  The global market for exchange-traded funds (ETFs) is approaching a new record. According to Bloombe.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 217.69 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 217.33 (+0.2%), 50d 215.94 (+0.8%), 200d 210.04 (+3.6%); 50d above 200d
Momentum: RSI(14) 51.1 | MACD 0.485 vs signal 0.269 (histogram 0.216)
Returns: 1d -0.0% | 5d -0.4% | 1m +0.8% | 3m +1.4%
52-week range: 188.07 - 223.33 (now 84.0% of the way up)
Volatility: ATR(14) 2.85 (1.3% of price) | annualised 20d 17.1%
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
Three-year record: +15.3% a year | beta to the market 0.75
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
Weighted price target: -5.0% above the current prices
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
Share count change: 1 week: +2.3% (2.36B) over 7d | 1 month: +1.7% (1.73B) over 31d
Shares outstanding: 472.09M | fund size: 102.77B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Top Tokenized ETFs by Market Cap](https://www.coingecko.com/en/etfs)  
  <sub>Coingecko, 3 hours ago</sub>  
  Discover the top ETFs (exchange-traded funds) by tokenized market cap. Track ETF prices alongside their tokenized prices, market cap,...
- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://www.google.com/goto?url=CAESsQEBxCJF1-0icnUaQsSfVwviKvkK5VdunZX9J7WzafKzx2Xh_ffnyyZS8qYfjcENecR3oaoNAV77rM89_ThKZGGZXt9JoxT8b4ZLCqkDvaq0HNP7xvRid3Cshunmnv2RqcElcCpxWGi2snH2xIPSI0fPUJ2UY6XyGCpZrSz-1zZlQ53Mmvsme_CgHy2PM7GVh4v9Eq_uA9c9zPbowh7DiUuO-r7cUFXDvIf-z2EC4w5yJnk&gsessionid=yZgDw2p-UA38pk7vpJvkICRt1mCv5aGeZoD7ydQbvcYbZ9z2nNDtHg)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAESzwEBxCJF19O6Ypu8crNahzlavZFK8XHPo2Nl4v3zfwqrH5T2f-Eh0mnPCIuOXbkE0is3i5GOzgya7bkmGwtrjSVZuiWK7nfncg07FTpYKdq1neIfBkNk3RpTSXpsjgiMZA78j1jh8CttpY013V1ykphpIdjGQ7GOrrv6vMRsY6snIS5OIGgSOadd4sVvUriM9qDN0x6ypocx8k1IP4QkW8TwEBMZkQj7pbrJyVg999mJd1Bw-pNZbH-3ZYSWDff5LPLF1kOGbqTpJBN1wXQugkM&gsessionid=yZgDw2p-UA38pk7vpJvkICRt1mCv5aGeZoD7ydQbvcYbZ9z2nNDtHg)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.26 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 81.34 (-0.1%), 50d 81.34 (-0.1%), 200d 81.92 (-0.8%); 50d below 200d
Momentum: RSI(14) 45.2 | MACD -0.046 vs signal -0.019 (histogram -0.027)
Returns: 1d +0.0% | 5d +0.2% | 1m -0.5% | 3m -0.5%
52-week range: 81.05 - 83.18 (now 9.8% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.7%
Volume: 0.03x the 20-day average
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
Share count change: 1 week: -1.1% (-288.87M) over 7d | 1 month: -0.9% (-256.97M) over 31d
Shares outstanding: 332.91M | fund size: 27.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Nvidia Board Sued After Alleged Jensen Huang Lies and Affair Scandal as SOXX ETF Slides Nearly 40% Off Its Peak](https://www.tipranks.com/news/nvidia-board-sued-after-alleged-jensen-huang-lies-and-affair-scandal-as-soxx-etf-slides-nearly-40-off-its-peak)  
  <sub>TipRanks, 46 minutes ago</sub>  
  A shareholder lawsuit accusing Nvidia's ($NVDA) board of bringing CEO Jensen Huang back before finishing an affair probe has helped pull the chipmaker down...
- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Cathie Wood Buys $3.6M of CoreWeave Stock (CRWV) as Shares Rebound. Here’s What Else She Traded](https://www.google.com/goto?url=CAEStAEBxCJF14y1hFeHDhpz_U1N_vagxiMaX0GBl5Gl9Ni-AVUmm8LmpVqce-WHgThFaaQfHZojKXhihioee85tfCCcvB4TFoTQF4iASY-_VSQzTr5dQGq-FP-NijQ8_zB7Znw5ClPXd_ilBQhObbO5TPxyL25HSwfmFsA3_Q6t23_Ses8UDCEWDTgHZGGiZwj-hnV0p6BX2ANq2kfHOUgTvQhLfFVgnJOQshwmHTuJzyvLO1-z15w&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>TipRanks, 2 hours ago</sub>  
  Cathie Wood's ARK Invest bought more CoreWeave ($CRWV) shares on Monday, December 7. The firm added 79427 shares worth about $3.6 million through its ARK...
- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://www.google.com/goto?url=CAESsgEBxCJF1yxPWwhze_4W-wo1Qm7FAUmLo8tZhApdwvCKV1vROEJwsWcTA2sFOiBxlgjqe2773ea_sCjuRc-CKrzmHXFGbIPouZSIKDxS1TxdzUs9rKce5bGdaXGuIvaDjubBLM6c5A8RPzVwHD6G2_PrUNUrI_4wSjjwDptF5hVc9dc-CHHWDQgDOnky-zxFc_jL6aAiPtvFNHjn9TPb3t8KQZq18eVrY0SYNW10fZCtYnSe&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Cathie Wood Buys the Dip in SPCX and AMD Stocks, Sells $8.3M of META](https://www.google.com/goto?url=CAESnAEBxCJF11RoTqXDoc4M9WtglpwR5-npYUy8vcTETF3BeKkheE3VuusAswKXHludc21TTinROO5-Rxq4S7haroeuSYhOzQFZt-v3OwlWPM9c2wJ9kSK08AazIDLDTJtFIEjLZC4_4RxMSSrknwdJuCoU0lvPEd8qs_nhrT6JYESIXs_oVqXfvZ9sHG03dPUoaigVH-HlE5wI2Bk9wcs&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>TipRanks, 3 hours ago</sub>  
  Cathie Wood's ARK Invest made notable adjustments to its portfolio on Monday, December 7. According to ARK's daily fund disclosures, the firm bought the dip...
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAES0AEBxCJF1z1cbNsjJ6qYxTw1iuYD9N8-xfQ1Abdp9xJbC4BTWLLpi5xMJfV-5PfnCHvPhJf5U7ekRCphu7RQBA7cnypFhTM645BV6DDgOKUv7Bs_YfmsMIcmMK2deCpAegSehzHrGPPRevB-QTnBeQu1oN3yRuPMFNaI23FVmoINrBL1QzBCCfUv3tcwx8snZbQAKw1gakqa3pjC_qaXRjQ1ZumcCzvX5uUpfpVD0tkTpiw77JU0Zr0sOE2WaPatDft3Z5xdRLgHrS12TTNAxFKS&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [3 Penny Stocks with Highest Dollar Volume to Watch Today](https://www.google.com/goto?url=CAESkgEBxCJF11o-esaYuS_QgjUd2F_KqnhyJSa16ZgI1mwamBJt9KV2HzHEzeZtL8lBtNgdbYFLmCPL9PyphUzQxCq_g3TdBPVZ7T0cahhQT1XPRtcV_v78gQcwOF5N6k0QxEatGY1NOqQuGFdek0VMxY1-NU-zF07k-nzjz6aasdYvHCZEboyDh8Cl_3K1JSCnVCPW1w&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>TipRanks, 40 minutes ago</sub>  
  WF Holding Ltd. ($WFF), Julong Holding Limited ($JLHL), and Veea Inc. ($VEEA) are among the penny stocks to watch on December 8 according to TipRanks' Pen.
- [New Disney Price Target as Stock Soars to 4-Year High](https://www.google.com/goto?url=CAESjwEBxCJF18nL9djngsbmrHe2OPlNfY6OnvvUUMcaC-28CXb1dNykUs_QPCKxlkP2_xl--w9MH0wx1fjPcXwVLO3EQcL1DmY2GyWmuUYoA9wsNWRfcWxiPMszz-401Cbiv-WW5eBp-3Hp4_sawkM-ns7YMliMekZl5IboscpjKjZLchZFVsmGtyxSwFwClK9sVw&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>TipRanks, 17 minutes ago</sub>  
  There are many well-known brands, but how many can we truly call iconic? For millions of people around the world, all it takes is a glimpse of a familiar...
- [Why Is Penny Stock authID (AUID) UP 74% Today?](https://www.google.com/goto?url=CAEShAEBxCJF16fwHv_PFETvBnmhsrYqP7V-x66VEQvhNDq2w-s-P2ZdY2FeR8ri-R224pbp2qNbPzAFf9sslaJrI_ubct9EF5KCNzirj1OKl8aTs4Zm4UPXC_hNCuAbzR_15LaPTL6xkMy_cYYgIclzn5NfjY-TUXjGesf8GvJK0eEQE-UcSy4&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>TipRanks, 22 minutes ago</sub>  
  authID stock rallied over 73% on Tuesday after the company announced that authID Quantum Signature will launch in January 2027.
- [SpaceX Stock (SPCX) Rises Amid Legal Threat from NYT — Here’s Why](https://www.google.com/goto?url=CAESlgEBxCJF17_XvNo7HANnoec7UEAg6kJ6tlxPvwYha3Phmz1AQheIt6w66e9TRXu_HWIZESaEOcI0i_2PY57xp4wlQaJFkYuDf30H04lUnMTokhvZmiaTev9AEk0JwtfO68R1c1_UQyiVqi6ORxWKUx7VpnMEA1u39ewyBV4JDS6y23gSwxn_5xeOSLjOwRxGgMzEpevDEeQ&gsessionid=PwB7Yn9r4iigG1rl4RmkDDqWiUup8rhSTJeu3J6tFgDEIgRXFxzOog)  
  <sub>TipRanks, 3 hours ago</sub>  
  Shares of U.S. aerospace and rocket company SpaceX ($SPCX) rose 2% to about $130 on Tuesday morning. This came even after media giant The New York Times...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.45 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 104.92 (-0.5%), 50d 105.18 (-0.7%), 200d 108.16 (-3.4%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.326 vs signal -0.223 (histogram -0.104)
Returns: 1d +0.1% | 5d +0.1% | 1m -1.7% | 3m -2.2%
52-week range: 103.90 - 111.88 (now 6.9% of the way up)
Volatility: ATR(14) 0.39 (0.4% of price) | annualised 20d 6.5%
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
Direction: flat (1 month)
Share count change: 1 week: -1.1% (-162.15M) over 7d | 1 month: -0.5% (-68.84M) over 31d
Shares outstanding: 137.27M | fund size: 14.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Higher Rates Now, Emergency Cuts Later (NASDAQ:TLT)](https://seekingalpha.com/article/4975790-higher-rates-now-emergency-cuts-later)  
  <sub>Seeking Alpha, 43 minutes ago</sub>  
  The Fed's expected Wednesday hike, driven by Trump's push for cuts, comes amid weakening labor and could damage the economy and force 2027 stimulus.
- [Wednesday’s Fed Rate Hike Could Be Bigger Than Wall Street Expects. Here’s Why](https://www.google.com/goto?url=CAESswEBxCJF19y-WUivBWWyl8rkqcOht_ghU04RZwzdvEvReDXv1amLM3KXuzncssPtQ0maxhpvfJoZap0o_SQOFnWy2i2PQNxNg1dAJzh4X6I1FJbI_UeXULqnY6BMmvsKNGT2fwUZagHc5Vhhjl8sGuX_VK4f1YQqxwtQcnQ3lnqSutMIAWrkqPIiTL3NN7-dGgTIOsGYv6xQWr3lRc8KuA1R_GTvLUYv_JaYG8sppq7GxxiTMQ&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>24/7 Wall St., 3 hours ago</sub>  
  SPY fell 1% while TLT edged up, and SPY's 35% tech weighting leaves it more exposed than TLT to a hawkish Fed. Goldman Sachs and Deutsche Bank both expect a...
- [My Research](https://www.google.com/goto?url=CAESqQEBxCJF1wHHeQYQ4gkTjxp1rgNre7OlFlcGsvjxYisWgFBgtbsQxRV6-UaDAlnuxT0tkxlRwLoDuQeB4GWc1oicpYG8osHlx79d3-d0TwcVtnFPmZncwGY1kXZgmkTj_gleH_7lX1Vns59s5yPQ18gmP10WnGA7cja0Tw7Ch8YUW_Ps3NbmPI-GvCzpUvTMbxhWStcF7P05Lut7bLHItUHZoIW82iqInTsS&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>Bespoke Investment Group, 21 hours ago</sub>  
  Back on 1/10/2024, eleven spot Bitcoin ETFs were granted approval to begin trading, so all of them did on the following day (1/11/24).
- [Investors Put Nearly $2 Trillion into ETFs in a Year: Which Funds Attract Money While Cryptocurrencies Lose Billions](https://www.google.com/goto?url=CAES6QEBxCJF12Y4Iop8DPFzoqjoe9sy0EVctqTKVuvU_4Tn7Nz2QQS3h-EJZXzSkTUCbeD0XgWpi52C1QrfRI0qjJx9WnVFEuDqqRI3JkzhepUSa4wpRNi2dywFODfg_gdMHGlepuyQTPwLzYrSj-BGroaKinVeHY24PCqR0L3MlHYafSkbRtMKTPKzH0q3Qo-MhI0BipCfMiS-W2pfgQi3KlaafLS0Yd3SRCKvlPvkA8kBn4sEAqPypEyWo2XFL-_YmklfOFQjVtPR6NHpHQWnOOSMHjT0rI6mmjZyfJuAmC4lxL8otwgNm3IuYg&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>WEEX, 4 hours ago</sub>  
  The global market for exchange-traded funds (ETFs) is approaching a new record. According to Bloombe.
- [CLOZ: Monthly Income Will Rise As Rate Hikes Show Up (NYSEARCA:CLOZ)](https://www.google.com/goto?url=CAESwwEBxCJF108FMh07TG4ZOXu20T64lE723ghwolHSg0ydVu5eQVfs523KrXk2sT9kW7PhKX_zD_CFqERberxaMJgtPnCR8aUsjLhHdelZhffNkvoP4AtfpYoaQfQEO2Bx10w6nMMUhfBv1MvKi0uMwmK7zZGLC8nzCgpQCab2tEj1-3CpX_4HdySfWQaN2GlfQKeasZjNMsILEWrI8GNWcNITnuTREHjdijR2kHrcM9EC_zNBu-m_-dZZHvuGIfA9BHqs0Og&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Eldridge BBB-B CLO ETF remains a buy for defensive income and capital preservation amid elevated rates. CLOZ's floating-rate debt supports higher payouts as...
- [Bitcoin ETF Trades Below First-Day Close](https://www.google.com/goto?url=CAESjQEBxCJF15LQZh-DxIjs4VjFsgPe0vyuogcSowQ_KNf66BPb2kMkaddAwS-D46Mea1MlHdy0Ukl06AxcWYj9hcYVDv9PElwcEfhoB6YFFhvmYcHoPJR2Zl3opR4V4Om--M36SzTkGeKP3Ch3r9nTcucgIht_qDJRh165RlP6APDW4Z7kwdRfrdQqKiFoIQw&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  IBIT closed at $26.63/share on 1/11/24. It rallied to a record high of $71.29 on 10/6/25. We've seen a full round-trip of that gain as IBIT traded below its...
- [Fed Unlikely To Deliver Supersized Half-Point Hike As Latest Jobs Report 'Closes The Door,' Says Morningstar's Caldwell](https://www.google.com/goto?url=CAES7gEBxCJF18HcZsdwanx1ptT2bEapDXU8TtBbUsZrhYJS6WKk0bXQedh6BKgraQ2yrhJLkSqmk09d7dzbcH4ZbEyAzHgjVlexmCTCEclL740SOcYUlKErSMrhp6xprj7H9v2TyM0VhrAoDVpBsOvo8P1F-nHH76xATml6Lg7VAFRdSiVop6gEBWDVqIECiwvfeWuWrYSId5TLQdkCd6nk3OtvU7t1-Ru_NEK__Z6Y2Gf6Kso-lubIlMO64B5t5Og_Rqy_wdKi45Ou_13oL1tfNbQ9WeH8YG-rdk0dBEu4gshkWaL5sDBTy7hIDhu5rI7L&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>TradingView, 3 hours ago</sub>  
  KPMG's Diane Swonk expects the updated dot plot to show a higher median forecast for 2027 hikes. Saxo said inflation remains the Fed's main concern,...
- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://www.google.com/goto?url=CAES1wEBxCJF14hCCVEm6d6fhxn0t9ojfh67qVVE0QITM4763DhbGJSGKs0ED7NenbkTyvZfZJ42YodhuLiW42tUVrBDgAFCeK_JZ-K_2O3VbtHL0XKRQgHYwnh5EoKwMcjBIJR5AeOq8-Zy10mOZyHDYDW3iXEJlabK60gEyrg4n8aLCnZ-OoxKjybLLumTTzOIxzcnV5Pdapay_xhI4VfAdy39f0e6cU9TQ6golDWCQw3LYiu_lnqz-lx1EOmJ2S_yrwktylaEj01oKp3jOdWuH6A5u5RG82YCbQ&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Fed December Decision: David Rosenberg Warns Rate Hike Would Come Amid Weakest Job Growth In 30 Years, While James Thorne Backs Trump’s Call For A Cut](https://www.google.com/goto?url=CAESjgIBxCJF10zHxICyLIgv1CzA28b-xKinK70XCtjRt8rQjPeq-9X0N4sXR91LH6VkXxiAwXjHVM0Ad_65VeeO7waTYmKYPO8M_2moMXgRjZqk0NEAMUL-gqfIJ7ztXSzignQC4N587MG5grz8dE_FklX9CBJKFXIWP4FwX1nUbH16THyzI2nu9qWcWrtlKE3F5VYuK0hXHmpPA1BE_d9_8mpqRmXvcceTTe_4iOluj6dmUooVJvzT7rRBYG5FallAl0pn5QicDoHauM0jzWE2BQ-dX82vfUsqfTwfloMiTlXOAhiK3zcblOfjZV15n27_QLigfEDWqA7qXjFZkgdDq9PXddj-0tVj2JzsrutYAoY&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>TradingView, 8 hours ago</sub>  
  David Rosenberg, Founder and President of Rosenberg Research & Associates, said that if the central bank hikes rates, it will do so against the weakest...
- [Dow, S&P 500 Futures, Nasdaq Futures Slip As Fed Rate Decision, 23-Hour Trading Launch, Nvidia Fallout Set Week’s Agenda: MSTR, GLXY, IONQ, USO In Focus](https://www.google.com/goto?url=CAESiQIBxCJF12GMAs0D13nFJnOM2oMJZZNJF7IkK7E6EwZblVEnTB2oXIcVinoSy1TRQlHedVjU2PkZlRKJNcf9r-c_t78b_CUiP6YjV2m7szRM18gJXmgw8JcGYjRqlMZm4WpMUw7neVBMKVcc6UFydxPGYSiY1ti8R2f-9g8ApvLiGheDruJoTh2OzauCCViXvWDjfQkUg9ESPbUvMY-7hq6o-ZYFo3sgYGTJDm83Icir07BGxxGrTkaQX7vNVSikW9fxriMjfXJiFt9rMpp4ZKrTkNH5NDCfUWivj4KfSx-MoLhWCcIR7BilagN9jg3oHIiDE4PuVAqbmI0LL710Q0Z0BjtLun3fxVUb&gsessionid=FRLVqNzFsK36NyZT03UPKKUFvcFFEdjt7sJitOpcYuGMY-s62acKDw)  
  <sub>TradingView, 6 hours ago</sub>  
  U.S. stock futures were trading lower late Sunday as five major U.S. exchanges began a 23-hour, five-day trading schedule at 9 p.m. ET.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.82 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 80.58 (+0.3%), 50d 80.13 (+0.9%), 200d 83.68 (-3.4%); 50d below 200d
Momentum: RSI(14) 51.3 | MACD -0.022 vs signal 0.036 (histogram -0.059)
Returns: 1d +0.2% | 5d +1.2% | 1m -1.3% | 3m -1.1%
52-week range: 77.11 - 90.82 (now 27.1% of the way up)
Volatility: ATR(14) 0.76 (0.9% of price) | annualised 20d 13.6%
Volume: 0.07x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 109.70M | fund size: 8.87B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.97 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 29.69 (+0.9%), 50d 29.26 (+2.4%), 200d 28.26 (+6.1%); 50d above 200d
Momentum: RSI(14) 69.4 | MACD 0.234 vs signal 0.225 (histogram 0.009)
Returns: 1d +0.1% | 5d +0.2% | 1m +2.9% | 3m +7.1%
52-week range: 26.47 - 30.04 (now 98.0% of the way up)
Volatility: ATR(14) 0.11 (0.4% of price) | annualised 20d 4.7%
Volume: 0.04x the 20-day average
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
Share count change: 1 week: +0.1% (328.75K) over 7d | 1 month: -2.6% (-12.94M) over 31d
Shares outstanding: 16.21M | fund size: 485.91M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 86.43 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 86.44 (-0.0%), 50d 86.81 (-0.4%), 200d 87.72 (-1.5%); 50d below 200d
Momentum: RSI(14) 49.3 | MACD -0.323 vs signal -0.478 (histogram 0.154)
Returns: 1d -0.5% | 5d +0.9% | 1m -1.0% | 3m -4.2%
52-week range: 79.18 - 93.19 (now 51.7% of the way up)
Volatility: ATR(14) 1.04 (1.2% of price) | annualised 20d 16.6%
Volume: 0.05x the 20-day average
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
Weighted price target: +26.6% above the current prices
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
Share count change: 1 week: -2.0% (-742.76M) over 7d | 1 month: +0.9% (310.23M) over 31d
Shares outstanding: 423.86M | fund size: 36.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.72 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 54.40 (-1.3%), 50d 56.49 (-4.9%), 200d 58.01 (-7.4%); 50d below 200d
Momentum: RSI(14) 43.7 | MACD -0.642 vs signal -0.795 (histogram 0.152)
Returns: 1d +0.4% | 5d -3.1% | 1m -2.8% | 3m -11.7%
52-week range: 50.62 - 61.44 (now 28.7% of the way up)
Volatility: ATR(14) 1.04 (1.9% of price) | annualised 20d 32.8%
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
Weighted price target: +63.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 1.42B | fund size: 76.18B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 68.41 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 69.70 (-1.8%), 50d 78.41 (-12.8%), 200d 88.87 (-23.0%); 50d below 200d
Momentum: RSI(14) 36.6 | MACD -2.700 vs signal -3.317 (histogram 0.617)
Returns: 1d -0.3% | 5d -3.3% | 1m -7.1% | 3m -28.8%
52-week range: 64.56 - 102.94 (now 10.0% of the way up)
Volatility: ATR(14) 2.03 (3.0% of price) | annualised 20d 35.9%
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
Weighted price target: +72.4% above the current prices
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
Share count change: 1 week: -14.7% (-89.45M) over 7d | 1 month: -9.4% (-53.87M) over 31d
Shares outstanding: 7.58M | fund size: 518.32M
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 113.89 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 109.91 (+3.6%), 50d 114.95 (-0.9%), 200d 121.88 (-6.6%); 50d below 200d
Momentum: RSI(14) 53.6 | MACD -0.606 vs signal -1.721 (histogram 1.116)
Returns: 1d +2.7% | 5d +0.8% | 1m +2.2% | 3m -8.8%
52-week range: 101.51 - 137.69 (now 34.2% of the way up)
Volatility: ATR(14) 2.75 (2.4% of price) | annualised 20d 36.4%
Volume: 0.09x the 20-day average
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
Weighted price target: +22.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 2.55M | fund size: 290.42M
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.15 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 42.11 (-2.3%), 50d 43.16 (-4.6%), 200d 40.99 (+0.4%); 50d above 200d
Momentum: RSI(14) 42.9 | MACD -0.546 vs signal -0.594 (histogram 0.048)
Returns: 1d -2.2% | 5d -2.1% | 1m -3.8% | 3m -9.6%
52-week range: 33.51 - 45.76 (now 62.4% of the way up)
Volatility: ATR(14) 0.81 (2.0% of price) | annualised 20d 30.9%
Volume: 0.03x the 20-day average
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
Weighted price target: +12.7% above the current prices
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
Share count change: 1 week: +22.0% (227.05M) over 7d | 1 month: +30.0% (290.42M) over 31d
Shares outstanding: 30.61M | fund size: 1.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Australia’s RBA holds rates steady as inflation clouds outlook (EWA:NYSEARCA)](https://seekingalpha.com/news/4680193-rba-holds-rates-at-485-as-inflation-clouds-outlook)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  The Reserve Bank of Australia ((RBA)) kept its cash rate unchanged at 4.85% on Tuesday, with policymakers maintaining a restrictive monetary policy stance...
- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://www.google.com/goto?url=CAESsgEBxCJF16MJX9XAAwWiGGEMmDNEZa_o8O6ZvsNhefoR2eU8jNMcSq4Gxa8kWOhYySs7GdFqApOcjB9TpfT-lwNGB11ijIVYcJt6NLRs-oILS9RX2IcFUY5GMwC9L30fXLDmFx0L7FXOE6Bjfx0b_Jf7hi-1Czw1Sw891NrRbOFxLwF3g7AL_Lwx_WWsD9Y8W1uhS4IVC0G9ikOIhVVGnP2BgZY-RZMkyVjZATsVD4p7Bm9Q&gsessionid=ORbHPEtaQBuD7s1e_h2IDFEWxgn-QWHpGnAe68M_LQf9Xgtech3h5Q)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAES0AEBxCJF13oDNyHo_jH-9ODOA71ijMLjBw7Uhc7x6ClrdiHVEtJscVVFDJqXVGUBm5hs05LbJ1GaQXi509iq-zGDU5mt3yuNiZVnmR5FAvTCehFUTvY8Al-oNucNv-hNBXo-WPEBZv3jU9dBu5P0RjfgGvIxzYeDwYJy4Jyr5CiIHpT4RH2SDKQOihsfGl4gHkiHlttO7Km4EpuPwzplQWDYo1s-izZQ8nyM71lHaT8IbAPHcBnB0n-HDnYc2ElW5XGvupi2AAfSKUG3Rf9GOPnZ&gsessionid=ORbHPEtaQBuD7s1e_h2IDFEWxgn-QWHpGnAe68M_LQf9Xgtech3h5Q)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.42 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 28.23 (+0.6%), 50d 28.65 (-0.8%), 200d 28.93 (-1.8%); 50d below 200d
Momentum: RSI(14) 49.7 | MACD -0.096 vs signal -0.217 (histogram 0.120)
Returns: 1d -0.8% | 5d +0.5% | 1m -2.6% | 3m -4.1%
52-week range: 25.58 - 30.43 (now 58.5% of the way up)
Volatility: ATR(14) 0.37 (1.3% of price) | annualised 20d 18.9%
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
Weighted price target: -10.5% above the current prices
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
Share count change: 1 week: -4.8% (-60.52M) over 7d | 1 month: -0.2% (-2.54M) over 31d
Shares outstanding: 42.66M | fund size: 1.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [World Markets Watchlist: December 7, 2026](https://etfdb.com/china-insights-content-hub/world-markets-watchlist-december-7-2026/)  
  <sub>ETF Database, 3 hours ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.65 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 58.17 (+0.8%), 50d 59.28 (-1.1%), 200d 58.71 (-0.1%); 50d above 200d
Momentum: RSI(14) 50.2 | MACD -0.346 vs signal -0.573 (histogram 0.227)
Returns: 1d +0.3% | 5d +1.3% | 1m -2.2% | 3m -3.8%
52-week range: 52.81 - 62.64 (now 59.4% of the way up)
Volatility: ATR(14) 0.85 (1.4% of price) | annualised 20d 20.3%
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
Weighted price target: +11.3% above the current prices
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
Share count change: 1 week: -1.6% (-123.94M) over 7d | 1 month: +2.4% (178.89M) over 31d
Shares outstanding: 129.02M | fund size: 7.57B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Sweden (EWD) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Xtrackers MSCI All China Equity ETF (CN) Seasonal returns chart - Yahoo Finance](https://sg.finance.yahoo.com/quote/CN/seasonality/)  
  <sub>Yahoo Finance Singapore, 20 hours ago</sub>  
  Xtrackers MSCI All China Equity ETF (CN) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [ISHARES TRUST (^DMXF) Seasonal returns chart](https://uk.finance.yahoo.com/quote/%5EDMXF/seasonality/)  
  <sub>Yahoo Finance UK, 19 hours ago</sub>  
  Nasdaq GIDS - Free Realtime Quote • USD. ISHARES TRUST (^DMXF). 80.76 -0.33 (-0.41%). As of 15:13:39 GMT-5. Market open. Seasonality data is currently...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.74 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 51.30 (+0.9%), 50d 51.20 (+1.1%), 200d 51.36 (+0.8%); 50d below 200d
Momentum: RSI(14) 53.5 | MACD -0.026 vs signal -0.139 (histogram 0.113)
Returns: 1d -0.1% | 5d +1.0% | 1m -0.1% | 3m -1.2%
52-week range: 46.79 - 54.72 (now 62.5% of the way up)
Volatility: ATR(14) 0.70 (1.4% of price) | annualised 20d 20.3%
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
Weighted price target: +4.6% above the current prices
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
Share count change: 1 week: +29.7% (331.19M) over 7d | 1 month: +33.5% (362.73M) over 31d
Shares outstanding: 27.92M | fund size: 1.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://kalkine.ca/by-topic/mutual-funds-etfs/what-lies-behind-the-12-nav-gap-at-gabelli-dividend-income-trust-nysegdv)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAESzwEBxCJF11J-R1lo9gJCB3iJm3KIQiYvBtUK-WhjkCQZL4PY_Je1c9UaYIdp2gpzTxi7SAWl5S8PWy6kvy3SybIfER2H52-fwIC7MJQ3T9m2cF6f8Rlo_SLBa9ULdRNeP5ahmhgq8iswMBwA2FRVQrj5tHK6gIO0Y5AdV9QNlMyZmQGUC18nUjc5q2FRoG9RuKrSXxJ1SozqdJxuy_8Pyg9q5uKKWUBt9iCLH71Ob6FbekR9KLyJDoPI815SvONWQQZ7WFs-Vc_2quaJ-EWs3og&gsessionid=ins_eBZypg3gJpn2Q5bWO2bl-y-ZWSiYdajERpiO37DxAlNMwPWvDQ)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.65 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 41.03 (-0.9%), 50d 41.36 (-1.7%), 200d 41.94 (-3.1%); 50d below 200d
Momentum: RSI(14) 45.8 | MACD -0.351 vs signal -0.384 (histogram 0.033)
Returns: 1d -0.5% | 5d +0.6% | 1m -2.2% | 3m -5.6%
52-week range: 38.08 - 44.59 (now 39.5% of the way up)
Volatility: ATR(14) 0.56 (1.4% of price) | annualised 20d 18.0%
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
Ratings by weight: buy 72.5% | hold 27.5% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 79.50M | fund size: 3.23B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.85 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 56.25 (-0.7%), 50d 56.52 (-1.2%), 200d 58.22 (-4.1%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -0.374 vs signal -0.437 (histogram 0.063)
Returns: 1d -0.2% | 5d +0.0% | 1m -1.2% | 3m -8.8%
52-week range: 50.70 - 63.35 (now 40.8% of the way up)
Volatility: ATR(14) 0.85 (1.5% of price) | annualised 20d 19.7%
Volume: 0.25x the 20-day average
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
Weighted price target: +19.2% above the current prices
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
Share count change: 1 week: -12.7% (-152.30M) over 7d | 1 month: -10.3% (-120.21M) over 31d
Shares outstanding: 18.68M | fund size: 1.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Japan’s GDP misses estimates as falling exports deepen economic weakness (EWJ:NYSEARCA)](https://seekingalpha.com/news/4680190-japans-gdp-misses-estimates-as-falling-exports-deepen-economic-weakness)  
  <sub>Seeking Alpha, 10 hours ago</sub>  
  Japan's economy contracted 0.2% Q/Q in Q3, missing preliminary estimates of stagnation and reversing 0.6% growth in Q2, as weaker private consumption and...
- [1 IBIT to THB: Live Exchange Rate](https://www.weex.com/tokens/ishares-bitcoin-trust-etf-derivatives/to-thb)  
  <sub>WEEX, 5 hours ago</sub>  
  1 IBIT = 963.69 THB. Real-time iShares Bitcoin Trust ETF (Derivatives) to Thai Baht calculator: Track live IBIT to THB rates and historical charts to...
- [Asia indexes in green as U.S. futures rebound (EWJ:NYSEARCA)](https://www.google.com/goto?url=CAESjQEBxCJF14crx-LMSHFaM58k_kZ666A6Z-ZoSI0Lo7i6EP-Mp7sxjAvETGXFjh7ey_A9McoWOhcl05r16UCbXcl2dqkSULW_aZHPByyBlluTXrgtxlOUtF806ytDlnAPZUtGaDNWnb0Ie04u8GjdfX91BE73yO4GUiY8xCWI9MFX0hYtTtSKX2rU5QtN1GQ&gsessionid=3iKe-Z48_669-eomBD2-H81chY1jlCm3bypjLwAPvZ9V6Rou3LpIFw)  
  <sub>Seeking Alpha, 9 hours ago</sub>  
  Asian equity markets traded mostly higher on Tuesday, led by gains in Hong Kong and South Korea, while U.S. futures edged higher following Wall Street's...
- [1 IGV to CNY: Live Exchange Rate](https://www.google.com/goto?url=CAESjQEBxCJF11Ojvw9yH9U7TsVsYN03AuhGkrLZfZH5pnmy8Pa82Rlxvf3DDpjkkVHJ6zvQHn-iSaYdYLbNzeZf1-gFGZV_riwRiQith5pTD2-Ubpuig03cCr5f2pjTUK2Oauj1daixeojBT2dC7-oYHWUJY2M2j99eI-JB3mSt6vPeFdDfG9FJX1BUP46Zsos&gsessionid=3iKe-Z48_669-eomBD2-H81chY1jlCm3bypjLwAPvZ9V6Rou3LpIFw)  
  <sub>WEEX, 18 hours ago</sub>  
  1 IGV = 663.31 CNY. Real-time iShares Expanded Tech-Software ETF (Derivatives) to Chinese Yuan Renminbi calculator: Track live IGV to CNY rates and...
- [The market’s on sale right now, says J.P. Morgan’s Kriti Gupta (XLK:NYSEARCA)](https://www.google.com/goto?url=CAESngEBxCJF1wjkuvou77NB310NLlrRtCi8exz6ahhPh6qtjBXHuW4frdGHIyEf__B6FUw6NR-1lxgfTlRV68ExjxBNdvQeAjmH5hBpjz_1gwzSFqcDc53YHyHxZ1w19rbKM9kSuBCscHfFaDRGNyTCj-MkEjLehLGnQ41bu8Y4NUpFNbC6Gov7fqR0efgWEMRhzONmrwJpbu7QU_y4STY02Q&gsessionid=3iKe-Z48_669-eomBD2-H81chY1jlCm3bypjLwAPvZ9V6Rou3LpIFw)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  J.P. Morgan strategist Kriti Gupta sees tech stocks at a discount to the S&P 500, with AI still driving a third of U.S..
- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://www.google.com/goto?url=CAESsQEBxCJF1xQgQgg3OCOnPww5EOXBZzuyu6hkS8WuITHXkSleQcQmM2T0yHeZ5D1wseIOLvi6qdq6GLfiY6tV-IPSSJ5CblivTiRNuaTaoOZZz672j429LqzBZw5WGeCqgSKCXrZ7-mJaQfK_H_IHuEkyUhoOE5YJuplQ6mDnLlxBj4Pz4K02IaqObL9ixugbCbYlD3rAhWygxhE7uOEMq-n0pFUnIEqdQRPB-_yZTkb13ug&gsessionid=3iKe-Z48_669-eomBD2-H81chY1jlCm3bypjLwAPvZ9V6Rou3LpIFw)  
  <sub>Stocktwits, 24 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.57 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 89.32 (+0.3%), 50d 92.88 (-3.6%), 200d 91.98 (-2.6%); 50d above 200d
Momentum: RSI(14) 46.8 | MACD -0.629 vs signal -1.086 (histogram 0.457)
Returns: 1d +0.1% | 5d -1.5% | 1m +1.5% | 3m -7.7%
52-week range: 79.74 - 99.32 (now 50.2% of the way up)
Volatility: ATR(14) 1.56 (1.7% of price) | annualised 20d 27.9%
Volume: 0.04x the 20-day average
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
Weighted price target: +18.2% above the current prices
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
Share count change: 1 week: -2.5% (-579.29M) over 7d | 1 month: -3.0% (-709.35M) over 31d
Shares outstanding: 256.68M | fund size: 22.99B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 63.28 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 63.79 (-0.8%), 50d 62.78 (+0.8%), 200d 62.00 (+2.1%); 50d above 200d
Momentum: RSI(14) 47.9 | MACD 0.039 vs signal 0.129 (histogram -0.090)
Returns: 1d -0.8% | 5d +0.3% | 1m -2.1% | 3m +4.1%
52-week range: 56.31 - 66.56 (now 68.0% of the way up)
Volatility: ATR(14) 0.73 (1.1% of price) | annualised 20d 13.9%
Volume: 0.07x the 20-day average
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
Weighted price target: +1.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 28.62M | fund size: 1.81B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.43 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 61.94 (-0.8%), 50d 64.12 (-4.2%), 200d 65.07 (-5.6%); 50d below 200d
Momentum: RSI(14) 44.7 | MACD -0.901 vs signal -1.085 (histogram 0.185)
Returns: 1d -0.0% | 5d +0.6% | 1m -3.1% | 3m -10.3%
52-week range: 55.33 - 71.61 (now 37.5% of the way up)
Volatility: ATR(14) 1.00 (1.6% of price) | annualised 20d 27.4%
Volume: 0.00x the 20-day average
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
Weighted price target: +54.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 5.55M | fund size: 340.94M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Spain (EWP) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.22 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 57.74 (-0.9%), 50d 57.92 (-1.2%), 200d 58.20 (-1.7%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -0.302 vs signal -0.348 (histogram 0.047)
Returns: 1d -0.7% | 5d -0.1% | 1m -1.1% | 3m -7.1%
52-week range: 51.63 - 63.23 (now 48.2% of the way up)
Volatility: ATR(14) 0.88 (1.5% of price) | annualised 20d 18.3%
Volume: 0.01x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 37.35M | fund size: 2.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 Funds With Semiconductor Exposure After China Approves US Gallium Shipment](https://sg.finance.yahoo.com/news/3-funds-semiconductor-exposure-china-121126061.html)  
  <sub>Yahoo Finance Singapore, 3 hours ago</sub>  
  One quick surprise when you line up these funds: Almost all of SOXX is tied directly to chip makers, while a big share of EWT sits in banks, insurers and...
- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://www.google.com/goto?url=CAESsQEBxCJF16kUR5MDu__VqLJOGZKNb4FSYtCi_1Jp2EPVEztvXdlX3nz3NJNiJk3R-p3_eLipPkenZEr8NfITgAYCqtvtmYiJ2GhE8caQyfa0bYCkb00FY-4GWO1CrMr9XmlEnNKLH7xLL0lOTBmgL2pPMiOu1qCz17ufapwK41VRc45FsnVWNsJhVu290VRamLvtUa0yo9zMALR3j4zdYGijCvLjmzgIqlTPTDOwF_O7h2k&gsessionid=wkOWq5FKgFRuRjE0cPo0cDUfE7bSsuj8eB3glrWSV8kBo7ZmVGXtAw)  
  <sub>Stocktwits, 24 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 86.20 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 89.51 (-3.7%), 50d 100.16 (-13.9%), 200d 95.98 (-10.2%); 50d above 200d
Momentum: RSI(14) 43.5 | MACD -3.079 vs signal -3.719 (histogram 0.640)
Returns: 1d +1.6% | 5d -8.4% | 1m -3.4% | 3m -22.9%
52-week range: 60.03 - 118.00 (now 45.1% of the way up)
Volatility: ATR(14) 4.75 (5.5% of price) | annualised 20d 96.4%
Volume: 0.12x the 20-day average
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
Direction: money going out (1 month)
Share count change: 1 week: -24.1% (-2.63B) over 7d | 1 month: -24.2% (-2.64B) over 31d
Shares outstanding: 96.28M | fund size: 8.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWU: British Stocks Delivered This Year, And The Gains Can Continue (NYSEARCA:EWU)](https://seekingalpha.com/article/4975698-ewu-british-stocks-delivered-this-year-and-the-gains-can-continue)  
  <sub>Seeking Alpha, 5 hours ago</sub>  
  The bull case for EWU: British stocks have outperformed, consumer spending has held up amid inflation risk, and the index is attractively priced vs.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.54 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 46.89 (+1.4%), 50d 47.08 (+1.0%), 200d 47.05 (+1.0%); 50d above 200d
Momentum: RSI(14) 54.4 | MACD 0.045 vs signal -0.131 (histogram 0.176)
Returns: 1d -0.4% | 5d +1.7% | 1m +0.7% | 3m -0.6%
52-week range: 42.73 - 49.39 (now 72.2% of the way up)
Volatility: ATR(14) 0.58 (1.2% of price) | annualised 20d 16.5%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.05 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.4% above the current prices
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
Share count change: 1 week: -4.9% (-186.57M) over 7d | 1 month: -2.9% (-105.88M) over 31d
Shares outstanding: 75.84M | fund size: 3.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The market’s on sale right now, says J.P. Morgan’s Kriti Gupta (XLK:NYSEARCA)](https://seekingalpha.com/news/4680100-the-market-s-on-sale-right-now-says-j-p-morgan-s-kriti-gupta)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  J.P. Morgan strategist Kriti Gupta sees tech stocks at a discount to the S&P 500, with AI still driving a third of U.S..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.17 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 74.20 (-2.7%), 50d 74.08 (-2.6%), 200d 75.72 (-4.7%); 50d below 200d
Momentum: RSI(14) 40.0 | MACD -0.690 vs signal -0.482 (histogram -0.208)
Returns: 1d +0.1% | 5d -1.5% | 1m -6.0% | 3m -5.7%
52-week range: 67.45 - 81.23 (now 34.3% of the way up)
Volatility: ATR(14) 1.41 (1.9% of price) | annualised 20d 20.3%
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
Weighted price target: +15.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 18.90M | fund size: 1.36B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Why South Korea's KOSPI is suddenly roaring back after a brutal sell-off](https://invezz.com/au/news/2026/12/08/why-south-koreas-kospi-is-suddenly-roaring-back-after-a-brutal-sell-off/)  
  <sub>Invezz, 9 hours ago</sub>  
  South Korean shares staged a sharp reversal on Tuesday as institutional and corporate buyers absorbed heavy foreign selling, helping the KOSPI defy another...
- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://www.google.com/goto?url=CAESsQEBxCJF17iKeGdFb2Cvi1VnRF_zn59P07cjlalFDpjnpnXbTEu3-o9v_mxlQkh9nKosFaGY9Kbvm_0h4s1UtZ5uQtT8pF5F7ek18Uozd3JknIqx3lduVjxeoHR_51BBGAJU0dd7PYn6SiWngpvaj5wrkabg7g-b7K8UqQSSin4S2a63BFXCcYqm0rvpOyBgIohGYVNn7jgjXMSuMxZG-P5-ys1j9nuk11rTQwU_myzUJ54&gsessionid=OCbS9_M5M45F7vnvfmONVhx5-OIPqWWCs6GRK9eFeHZ_bu3q2Q3WfQ)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAESzwEBxCJF10jXtKYekdUGxrHZsqqiGtFqRoCoGNIhLBzannPM9UJDNy4IfHOSTuC_ufWlRM7fneKXxifDMSnSUVXcflZ-oPlnoKoUHnuNUTKNv8CkYizeBlHx3A49RHDGE3GDAvwbCs3sCjyno0gj7Kxq1GgwawQaI-PjNnIQxOQKONRmIVO8FoFOYjTXv3WeyYJ2fl59Arhkl0w-hnf44FDMGY2ilho4X1pGBwNZen86Xv5KUrAcH9l2o8wAnMzCKyT5i8eD0NeXC7-YaVQNHzo&gsessionid=OCbS9_M5M45F7vnvfmONVhx5-OIPqWWCs6GRK9eFeHZ_bu3q2Q3WfQ)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://www.google.com/goto?url=CAESsAEBxCJF11Bcpa1NuvMzEp5K0tWr0nsyPe5c8F2zGYa5E8cxIOWgXxZinBZSkNKxQlH2h0y18cLeK55mo1BJH7EpmbQPkYD6FX4Zvg-b495SCxuFKdx4jbYptZ9ZfV87UqdZK5M_ewprJeQiIJr61tKWOESPA7OhlnsceyY8kAt6KD1HSRlDq9FTKiRSUf_u1iE3d74uHw5osX-8__GDe5WjXZXWSFijODD2aJfWx8vzwA&gsessionid=OCbS9_M5M45F7vnvfmONVhx5-OIPqWWCs6GRK9eFeHZ_bu3q2Q3WfQ)  
  <sub>Stocktwits, 24 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 146.58 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 140.46 (+4.4%), 50d 154.07 (-4.9%), 200d 164.90 (-11.1%); 50d below 200d
Momentum: RSI(14) 50.8 | MACD -1.197 vs signal -3.570 (histogram 2.373)
Returns: 1d +1.7% | 5d -1.7% | 1m +7.0% | 3m -23.2%
52-week range: 88.58 - 219.20 (now 44.4% of the way up)
Volatility: ATR(14) 7.04 (4.8% of price) | annualised 20d 71.9%
Volume: 0.11x the 20-day average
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
Direction: money going out (1 month)
Share count change: 1 week: -12.1% (-2.91B) over 7d | 1 month: -13.7% (-3.35B) over 31d
Shares outstanding: 144.11M | fund size: 21.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.48 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 31.13 (-2.1%), 50d 35.41 (-13.9%), 200d 36.44 (-16.4%); 50d below 200d
Momentum: RSI(14) 39.7 | MACD -0.919 vs signal -1.198 (histogram 0.279)
Returns: 1d -1.7% | 5d -6.5% | 1m -4.7% | 3m -19.9%
52-week range: 28.54 - 43.54 (now 12.9% of the way up)
Volatility: ATR(14) 1.03 (3.4% of price) | annualised 20d 48.1%
Volume: 0.16x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.88 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +36.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 200.55M | fund size: 6.11B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.49 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 61.49 (+0.0%), 50d 63.13 (-2.6%), 200d 66.87 (-8.0%); 50d below 200d
Momentum: RSI(14) 47.8 | MACD -0.803 vs signal -1.082 (histogram 0.279)
Returns: 1d -0.1% | 5d +1.8% | 1m -8.3% | 3m -13.8%
52-week range: 56.26 - 81.60 (now 20.7% of the way up)
Volatility: ATR(14) 1.39 (2.3% of price) | annualised 20d 36.6%
Volume: 0.03x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.03 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +26.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 7.90M | fund size: 485.81M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VanEck Gold Miners Equity ETF (GDX) Stock Price | Quotes & News](https://www.moomoo.com/stock/GDX-US?chain_id=Name1K9-3FXPhg.1lf4nk0&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A57%2C%22f%22%3A%22www.moomoo.com%2Fstock%2FAV1O-AU%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest VanEck Gold Miners Equity ETF (GDX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [What Should Readers Know About VanEck Gold Miners ETF (ASX:GDX)?](https://kalkine.com.au/news/mining/what-should-readers-know-about-vaneck-gold-miners-etf-asxgdx)  
  <sub>Kalkine, 3 hours ago</sub>  
  What Should Readers Know About VanEck Gold Miners ETF (ASX:GDX)?
- [VanEck Vectors Junior Gold Miners ETF (GDXJ) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXX_Cfw4Yx12zFmFZO0En4-2eW7gkaS4OsKqNFT3z8nOimiF4gQ3RMOXgw9uYXH1c6VoRDfjCQyeIcwqeiquU5gmGZoeM9AH152IDMztQ-Ya1wFZU_y-BQExj3ABRPQ3g&gsessionid=u4ttXczQUkZ-gRu7F3goVS0lZpg2l8hauOElvm-2rLwfSaY13pVEEA)  
  <sub>Yahoo Finance UK, 21 hours ago</sub>  
  VanEck Vectors Junior Gold Miners ETF (GDXJ) · 6.34% · -7.82% · -1.26% · -12.71% · -6.90% · 137.84% · -4.50%. Key events.
- [Global X Gold Explorers ETF (GOEX) Stock Price | Quotes & News](https://www.google.com/goto?url=CAES_AEBxCJF167932Ul4Ca0H3nF2vXMzUagnh7ziznc12bLUXleimSzv1h-BSks4HWsiJhqTck_sEvLDeybf1d__ZqduJ_EcanMZHHCYOagzQRiBRUYCNRUs6rQgj4Lf7vpqEkgpzIE3OGEOBZTmJmV9Sc_fLSbTzVK2i5E1ViXBkHTymVSc1HhUeavvIfJN845CnCCP0Oo_YMihF9KjQ6rvorWg_0jK542BRL0MkoGcgTTVGP0Y8wvHgdCF1B1vtxTB7UzrJCKBar8prtHBSGRVYOsQYGdDXIP79-NZMdY1OrdGbQZLCHczwQ2QIfKA50AUdjXB_5ZSomOazPqzJk&gsessionid=u4ttXczQUkZ-gRu7F3goVS0lZpg2l8hauOElvm-2rLwfSaY13pVEEA)  
  <sub>Moomoo, 20 hours ago</sub>  
  Track the latest Global X Gold Explorers ETF (GOEX) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Has gold bottomed out? Gold mining stocks have risen twice as much as the metal itself.](https://www.google.com/goto?url=CAESnwEBxCJF14JHSySqYP1ToNret_6XoeC2blTPb3q7HBck_0DK98Nh6ZZt8Qg7v-mHgnyaVzNTzcK58kTMX_z9jSt5I8UDpMvfjiimz8ouU3QifSVFwXuE8yltGARoOB8sn4UO5_ricri58iDwYT6-e9QM-XlTseKg3Sq4u11KKNUcFs4Q9zCXNzfHN-M_KS94mj0wr-GeDu00uHySh3SIiew&gsessionid=u4ttXczQUkZ-gRu7F3goVS0lZpg2l8hauOElvm-2rLwfSaY13pVEEA)  
  <sub>富途牛牛, 21 minutes ago</sub>  
  Goldprices have rebounded roughly 10% from recent lows, while U.S. gold-mining stocks have surged about 20%. Trend‑following funds' short positions are near...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.92 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 78.50 (+4.4%), 50d 82.52 (-0.7%), 200d 87.69 (-6.6%); 50d below 200d
Momentum: RSI(14) 53.2 | MACD -0.482 vs signal -1.598 (histogram 1.116)
Returns: 1d -0.3% | 5d +4.8% | 1m -6.5% | 3m -17.6%
52-week range: 68.40 - 115.84 (now 28.5% of the way up)
Volatility: ATR(14) 3.25 (4.0% of price) | annualised 20d 57.9%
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
Weighted price target: +17.8% above the current prices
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
Share count change: 1 week: -1.8% (-445.46M) over 7d | 1 month: +6.9% (1.57B) over 31d
Shares outstanding: 296.50M | fund size: 24.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://ca.finance.yahoo.com/quote/IGV/)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  iShares Expanded Tech-Software Sector ETF (IGV) ... This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4...
- [Palantir stock versus a software ETF: concentration and valuation risk](https://resident.com/business-and-finance-resources/2026/12/07/palantir-stock-versus-a-software-etf-concentration-and-valuation-risk)  
  <sub>Resident™ Magazine, 20 hours ago</sub>  
  Explore the risks of owning Palantir stock directly versus through a software ETF, including concentration and valuation challenges.
- [1 IGV to CNY: Live Exchange Rate](https://www.google.com/goto?url=CAESjAEBxCJF16WegWDDsmgiq1fP4BwsGRrpNIEix54Owfiifpdx15L4-1_swMEn-cg4oim0T0wZWV8kxqMYyhzFAtB_FBGz6HdCP_o2F3KmFbJ7ruhbUsMufhLtG2kU6MYafCX6ge024C51pNeTrzrSUiE5ZifFCZY83MYty0Y1_MReS7mv2DClwWZujdiIPg&gsessionid=5lprL76xL-ROvQJTWSyLqni8bG7iQb57kvTXzbcPccWwknhFWpWAmA)  
  <sub>WEEX, 18 hours ago</sub>  
  1 IGV = 663.31 CNY. Real-time iShares Expanded Tech-Software ETF (Derivatives) to Chinese Yuan Renminbi calculator: Track live IGV to CNY rates and...
- [White House seeks cyber threat sharing across key sectors amid AI risks - report (AIQ:NASDAQ)](https://www.google.com/goto?url=CAESsQEBxCJF1wUNzbMoDYO5EwW_l5P5WgmWPS2jUDp3Qtame2wc3FhyROq9ygL8EHFlLn8a_ZS4sIzTV51aCTGzOLipbyb8e2UN-ywulTEOTWIVGsb1kYamwa2tj92BAaEKxOJHS6PZgtZNGmkGFmkOfCUI46y35zMpzokB88zNE_cQVI76bnXU9Pneq12Kvzv_nYZ0BwlFUSmE2NrRKbxj1KHHbk3C0Ws-pP1SphEPuuNknXM&gsessionid=5lprL76xL-ROvQJTWSyLqni8bG7iQb57kvTXzbcPccWwknhFWpWAmA)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  The White House has issued a memo urging private-sector companies in critical sectors to share information about cyber threats with the federal government,...
- [First Trust NASDAQ Cybersecurity ETF (CIBR) stock price, news, quote and history](https://www.google.com/goto?url=CAESYwHEIkXXzfXr9BU-MxzAl3Z49lFr3McBE-fvBrAFk6OlPi0enZyYxsiTXOn6CdQDW68W77KNO1UQWqD9-Y-hKvblmXQQXDyDVVAg8tXqKdpYW_QZ7v3W-1M91LqzSfF2VsYiCw&gsessionid=5lprL76xL-ROvQJTWSyLqni8bG7iQb57kvTXzbcPccWwknhFWpWAmA)  
  <sub>Yahoo Finance Australia, 12 hours ago</sub>  
  Find the latest First Trust NASDAQ Cybersecurity ETF (CIBR) stock quote, history, news and other vital information to help you with your stock trading and...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.40 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 98.55 (+3.9%), 50d 103.84 (-1.4%), 200d 95.35 (+7.4%); 50d above 200d
Momentum: RSI(14) 54.3 | MACD -0.690 vs signal -1.565 (histogram 0.875)
Returns: 1d +3.7% | 5d +2.6% | 1m +3.6% | 3m +0.6%
52-week range: 74.67 - 112.67 (now 73.0% of the way up)
Volatility: ATR(14) 3.15 (3.1% of price) | annualised 20d 35.2%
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
Weighted price target: +30.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 12.50M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [INDA December 2027 Options Begin Trading](https://www.nasdaq.com/articles/inda-december-2027-options-begin-trading)  
  <sub>Nasdaq, 23 hours ago</sub>  
  Investors in Ishares Msci India Etf (Symbol: INDA) saw new options begin trading today, for the December 2027 expiration. One of the key inputs that goes...
- [World Markets Watchlist: December 7, 2026](https://etfdb.com/china-insights-content-hub/world-markets-watchlist-december-7-2026/)  
  <sub>ETF Database, 3 hours ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the U.S..
- [Indian Stock Market Sees Data Patterns Jump 12% on AMCA Win](https://www.google.com/goto?url=CAESigEBxCJF15VUroIKq1jN38Hd2ZkOI7vPy6wiIeNjW_AZDUF2Oib-TREZ6S2qDCj0DEOjlqANL5Z8TV8nyQn1psFOD4Qc1ZrA7LSpy9YR6UUZ6bzx0Ofdx32h00MW1phOYEWDAz0WZFrNGA9k0fYZELwlFFGZyec3x076yitB_tFgx8fMChY6QnBZEaA&gsessionid=qm_VBeufMKWz-5M5isC3hr9rVVW5Gj2Xn5y1YXwvSN51ExEXGEmAbw)  
  <sub>Gotrade, 4 hours ago</sub>  
  Data Patterns surged 12.4% after a Bharat Forge-led consortium with BEML won India's ₹15000 crore AMCA fighter prototype project.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.13 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 52.37 (+1.5%), 50d 49.44 (+7.5%), 200d 49.07 (+8.3%); 50d above 200d
Momentum: RSI(14) 65.3 | MACD 0.962 vs signal 1.075 (histogram -0.113)
Returns: 1d +0.3% | 5d +0.3% | 1m +4.4% | 3m +9.2%
52-week range: 45.42 - 54.56 (now 84.4% of the way up)
Volatility: ATR(14) 0.56 (1.1% of price) | annualised 20d 13.3%
Volume: 0.08x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.47 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.1% above the current prices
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
Share count change: 1 week: +30.3% (1.79B) over 7d | 1 month: +23.9% (1.48B) over 31d
Shares outstanding: 144.70M | fund size: 7.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [5 New ETPs for Dividend and Options Income](https://www.tradingview.com/news/leverage_shares:ccade030c094b:0-5-new-etps-for-dividend-and-options-income/)  
  <sub>TradingView, 15 hours ago</sub>  
  IncomeShares has launched five exchange-traded products (ETPs) that aim to earn dividend and options income. They cover several markets that investors said...
- [Pentagon set to halt Ukraine aid, pull troops from Europe if government shuts down](https://www.google.com/goto?url=CAESswEBxCJF19Q8fdk9yaFvpPbETxVO4YYyOlbf1HqjeWhJ5nHClH0yniJrtCIiKsCbW_0EvGXJzw1dIDGnddn57yyLsGib12A2vKM8vMiqqrdFZwQvodgQgZbR9JhcMgOhJ016NvcxhRoBrAZnr2uEF_s0JarMsRVn4ROcBp8aNapUrCIL1QJ-PI5aEMonp11f1K4ItmKZDmJ2x6MwUEgdbaS013Xoq-NAMWVqkXhgpvBF8odNpw&gsessionid=ayD7FUlU2Ly1mRpZjiFngSBGKhXGHo3GEJ1yiPuvP5GFasiQdXphKw)  
  <sub>Seeking Alpha, 4 hours ago</sub>  
  Hegseth plans moves if lawmakers don't reach a budget deal by Friday. Read more.
- [State Street SPDR S&P Aerospace & Defense ETF (XAR) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYwHEIkXXsrhpMJNRxPfNJeOlo6o5LWoiOUPdqbYkBBgU6I45bc08UgdkIEoL8gFbCkC_GUKiNxxORpGxzLAmnKbWJqyaLdVGyMHcLEWQprGsGWatJg_3nhnyyD8da-d9PsgVnw&gsessionid=ayD7FUlU2Ly1mRpZjiFngSBGKhXGHo3GEJ1yiPuvP5GFasiQdXphKw)  
  <sub>Yahoo! Finance Canada, 23 hours ago</sub>  
  Find the latest State Street SPDR S&P Aerospace & Defense ETF (XAR) stock quote, history, news and other vital information to help you with your stock...
- [Bitcoin Price Today Under Pressure Around IDR 870 Million, BTC Plummets 21 Percent in a Week](https://www.google.com/goto?url=CAEShAEBxCJF19BL3KUQhL7u2nOebHMbsaeRe_kByQ3zLF1tVBx8CgwTf2P10wiOI9pBSqZpSo2OXZO8zQTOYh6ZQcY1N2pq2uyJSWJI0jdMm8ZVM_CfsfV_BskHW5ERQlR1xhPcapmh0z9ZkZxqOtgemZMgv6_j9XCBCTaJBqyaSjEZwVE1ncw&gsessionid=ayD7FUlU2Ly1mRpZjiFngSBGKhXGHo3GEJ1yiPuvP5GFasiQdXphKw)  
  <sub>Aktualita.co, 3 hours ago</sub>  
  JAKARTA, Aktualita.co - The price of Bitcoin (BTC) today, Tuesday, December 8, 2026, continues to move under pressure after experiencing a sharp decline in...
- [Aerospace Stocks 2027 Outlook: Boeing, GE, RTX and Howmet](https://www.google.com/goto?url=CAESswEBxCJF1-dzf9KJ-lFkJO6_KgXh4-qz28sCAejSZ3FXzkywxMN60szcUflcQiNuF8OUAtRMRbCzwayvCR1Iy7JbwFi7W04AeIT5fJZJH5gJlQw4Go42YBGIP8-hv7VgJR8ducrrhxoe76BbTal3qeQZjf6RpEQialbAH1rtrg8y01KX1xmg9ibS5O5ksMvb0IZqrtdOxK5AedHUbgb3Z7L7nWEg6gwY7w7OVA3fmUPdyyzytQ&gsessionid=ayD7FUlU2Ly1mRpZjiFngSBGKhXGHo3GEJ1yiPuvP5GFasiQdXphKw)  
  <sub>Intellectia AI, 23 hours ago</sub>  
  Aerospace stocks face record backlogs but falling air traffic. Compare Boeing, GE Aerospace, RTX, Howmet, TransDigm and HEICO for 2027, plus key risks...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.51 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 70.70 (+1.1%), 50d 69.84 (+2.4%), 200d 75.28 (-5.0%); 50d below 200d
Momentum: RSI(14) 52.9 | MACD 0.592 vs signal 0.291 (histogram 0.301)
Returns: 1d -0.6% | 5d -0.9% | 1m +3.7% | 3m -2.2%
52-week range: 66.17 - 84.41 (now 29.3% of the way up)
Volatility: ATR(14) 1.63 (2.3% of price) | annualised 20d 26.5%
Volume: 0.04x the 20-day average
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
Weighted price target: +16.7% above the current prices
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
Share count change: 1 week: -8.1% (-1.01B) over 7d | 1 month: -11.0% (-1.41B) over 31d
Shares outstanding: 159.79M | fund size: 11.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [3 ETFs Are Raising Recession Concerns That Could Put Retirement Portfolios to the Test](https://financebuzz.com/news/etfs-recession-signals-retirement-portfolio)  
  <sub>FinanceBuzz, 16 hours ago</sub>  
  GDP grew 4.3% in Q3, but three ETFs tracking copper, transports, and quality stocks are flashing warning signs. Here is what that could mean for retirees.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.36 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 82.57 (-1.5%), 50d 81.46 (-0.1%), 200d 82.14 (-0.9%); 50d below 200d
Momentum: RSI(14) 46.1 | MACD 0.250 vs signal 0.280 (histogram -0.030)
Returns: 1d -1.0% | 5d -2.7% | 1m +0.5% | 3m -0.4%
52-week range: 72.18 - 90.01 (now 51.5% of the way up)
Volatility: ATR(14) 1.59 (2.0% of price) | annualised 20d 21.8%
Volume: 0.02x the 20-day average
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
Weighted price target: +22.9% above the current prices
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
Direction: money going out (1 month)
Share count change: 1 week: -1.9% (-38.08M) over 7d | 1 month: -2.5% (-49.22M) over 31d
Shares outstanding: 23.83M | fund size: 1.94B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [In a Bear Market, Only the Best Oversold Conditions Are Worth Buying](https://pro.thestreet.com/trade-ideas/in-a-bear-market-only-the-best-oversold-conditions-are-worth-buying)  
  <sub>RealMoney Pro, 15 hours ago</sub>  
  Stocks were overbought just last week. Now, following two down days, we're not yet oversold. When we get there, here's what I'm watching to see if stocks...
- [Where Does the 8.50% Payout at Eaton Vance Tax-Managed Global Diversified Equity Income Fund (NYSE:EXG) Come From?](https://kalkine.ca/by-topic/mutual-funds-etfs/where-does-the-850-payout-at-eaton-vance-tax-managed-global-diversified-equity-income-fund-nyseexg-come-from)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Lies Behind the 12% NAV Gap at Gabelli Dividend & Income Trust (NYSE:GDV)?](https://www.google.com/goto?url=CAESsQEBxCJF1xb85undkKDON8H8_cBm0SHprWeti71JY7NSXT5MMvQk09Uk3ZWSIi6hi4UUonHDyyxA95B9Uu0YP1WtsPnfHCGUtiH_OTXh5yV0sFysOfefCdoEIhcLXTWJHGZjbsChYJo4WcRahtuhEDxZLMCPFzE-NE4NCJ1adZIaFwzVLAttWXofVxbeEFTQxQ_xmVV5tmKwpkGu7AN4sPnAkXk7BXGUWJJEZ2Fg8dYUf0I&gsessionid=-gLweHGxpbFjJqcpuRnG0ABcQM1VLRtLpWPcfXOa8ZDGeTGFOGWwoA)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.
- [What Sits Behind the 8.80% Yield at Eaton Vance Tax-Managed Global Buy-Write Opportunities Fund (NYSE:ETW)?](https://www.google.com/goto?url=CAESzwEBxCJF14sYM3dfmpRJI6OUW6_gCHr8FNhpNuZwyS2eR2nffZMX-z2-TzsJep-DckfZZXeMIosWN4sMQTw4pLBprJb4iAARiiGfFIYQ_7foIti9h-PKZIWzF1sRuNKza5d6UkPlTrDaZVz3Llw-9gdWJBS2uBe7-qOTUKN43O8LqTiFCSdSrw3OP5h5gtxOhXJ1F4v_ddC32_k24sCaEUweTN5D4cajhGa2sO03cina1qQBVcK3Jw84SgPlHIX_UmdStafHNRPYTgP3lxuCt6Q&gsessionid=-gLweHGxpbFjJqcpuRnG0ABcQM1VLRtLpWPcfXOa8ZDGeTGFOGWwoA)  
  <sub>kalkine.ca, 21 hours ago</sub>  
  You are reading a free article with opinions that may differ from the recommendation given by Kalkine in its paid research reports.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 65.32 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 69.68 (-6.3%), 50d 70.49 (-7.3%), 200d 71.02 (-8.0%); 50d below 200d
Momentum: RSI(14) 26.5 | MACD -1.432 vs signal -0.932 (histogram -0.500)
Returns: 1d -0.6% | 5d -5.2% | 1m -9.5% | 3m -11.1%
52-week range: 62.62 - 77.93 (now 17.6% of the way up)
Volatility: ATR(14) 1.40 (2.1% of price) | annualised 20d 15.1%
Volume: 0.08x the 20-day average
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
Weighted price target: +27.1% above the current prices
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
Share count change: 1 week: +5.4% (202.43M) over 7d | 1 month: +8.5% (307.10M) over 31d
Shares outstanding: 60.06M | fund size: 3.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XASB ETF Holdings List — XETR:XASB](https://www.tradingview.com/symbols/XETR-XASB/holdings/)  
  <sub>TradingView, 20 hours ago</sub>  
  Explore Xtrackers II SICAV - Xtrackers II Salam USD Global Aggregate Sukuk UCITS ETF -1D- Distribution holdings with weight, market value, and other helpful...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 35.47 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 35.50 (-0.1%), 50d 35.34 (+0.4%), 200d 37.47 (-5.3%); 50d below 200d
Momentum: RSI(14) 51.3 | MACD 0.049 vs signal -0.001 (histogram 0.050)
Returns: 1d -0.2% | 5d -0.2% | 1m +1.3% | 3m -7.4%
52-week range: 33.69 - 40.63 (now 25.7% of the way up)
Volatility: ATR(14) 0.30 (0.8% of price) | annualised 20d 10.4%
Volume: 0.03x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.7% above the current prices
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
Share count change: 1 week: -2.3% (-13.16M) over 7d | 1 month: -1.1% (-6.34M) over 31d
Shares outstanding: 15.64M | fund size: 554.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Hang Seng TECH Expands to 50 Stocks With Just 10.4% New Weight as China Keeps 2027 Stimulus Unquantified](https://www.ctol.digital/news/china-2027-stimulus-hang-seng-tech-50-hard-tech-passive-flows/)  
  <sub>CTOL Digital Solutions, 19 hours ago</sub>  
  Hang Seng TECH's 20 new constituents carry only 10.4% of indicative index weight—roughly HK$25 billion in modelled exposure—while China's Politburo kept...
- [Passport Portfolio: Wall Street Weathers Nvidia Fallout This Week As Korean Stocks Lead Asian Peers Amid AI Frenzy](https://stocktwits.com/news-articles/markets/equity/spy-qqq-dia-asian-markets-south-korea-leads-ai-frenzy/cN54nVtR9r0)  
  <sub>Stocktwits, 24 hours ago</sub>  
  South Korea led gains among Asian peers, with the iShares MSCI South Korea ETF up more than 14% this week. The iShares MSCI China ETF was the only ETF to...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.19 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 47.92 (-1.5%), 50d 49.72 (-5.1%), 200d 54.01 (-12.6%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -0.853 vs signal -0.905 (histogram 0.052)
Returns: 1d +0.4% | 5d -1.1% | 1m -9.1% | 3m -11.5%
52-week range: 46.02 - 64.26 (now 6.4% of the way up)
Volatility: ATR(14) 0.70 (1.5% of price) | annualised 20d 21.3%
Volume: 0.41x the 20-day average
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
Weighted price target: +70.3% above the current prices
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
Share count change: 1 week: +1.3% (67.85M) over 7d | 1 month: +9.1% (456.82M) over 31d
Shares outstanding: 116.05M | fund size: 5.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Venta masiva de acciones de semiconductores en 2026: perspectivas de largo plazo | VanEck Mexico](https://www.vaneck.com/mx/en/news-and-insights/blogs/thematic-investing/2026-semiconductor-stock-selloff-the-long-term-outlook/)  
  <sub>6 hours ago</sub>  
  VanEck es un gestor de inversiones global con oficinas en todo el mundo. Para ayudarle a encontrar el contenido adecuado a sus necesidades de inversión,....
- [Semiconductor Stocks in Focus: Keep an Eye on How Far This ETF Could Drop](https://www.barrons.com/articles/semiconductor-stocks-vaneck-etf-770ba7cc)  
  <sub>18 hours ago</sub>  
  Amid broader ups and downs in technology, semiconductor stocks could be reaching a crucial level. Beware these signs..
- [Analyst upgrades SMH to Hold as Nvidia’s delayed 10-Q nears](https://www.google.com/goto?url=CAESewHEIkXXRHjUBXKHMvbd6y9lT1Yu4lW04zrnKdj4DT91QvQztiGRSLUr1XqvBWdBFOom4ZTyglHa1eSzwHnwpHE_lvfu4dbmwqMzTfb1hNEiXM8XX-g8QxWfXfVv7zl3AfBJlXTmzNl6KNrh1hvHND1cycGh-2koxgxgqA&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>3 hours ago</sub>  
  Damir Tokic upgrades the VanEck Semiconductor ETF (SMH) to Hold, calling Nvidia's delayed 10-Q filing a potential clearing event for chips..
- [SMH and SOXX outflows spike as chip stocks drop: opportunity or warning sign?](https://www.google.com/goto?url=CAES0wEBxCJF1z3WNvxiLKwpnR1kFtUrCAkdGVrT2Y1PjZJIhmjmpBxrCKz8bQ592Q_4oyyMDUKony8jlOQP4tSK8GcIltv93wkdGZ7c37yMlRIlxK321WjIWuaiaLr10pkh5fAj_JVKms73dDISBz52xe1TiOzgFjvP7wyYVosN0O4zUl4yLQoXlhs2ZeqVIGAuC6GKKg17lEvTNk9-sSt0VP7UcZ0Lbpo9NQFQZTxsifjk2ZCpYn2uDDLKubwUO8YH1iFT9luKmpEP1ma9VlwL1UYUr9MM&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>21 hours ago</sub>  
  Semiconductor ETFs have continued to fall this month as the industry's top companies plunged. The iShares Semiconductor ETF (SOXX) has dropped 38% from its....
- [SMH: Nvidia's Delayed 10-Q Release Could Be A Clearing Event (Rating Upgrade) (NASDAQ:SMH)](https://www.google.com/goto?url=CAESnQEBxCJF1yJlH8PF5CCO0AlD1KiF8MIuR1mvGbnMAx_49Mbno7HBzOp9qmUUv0dckvOAAY-ibm8mAWcEaWab0-Yp7hxVpr1mhlqNRWBbG-yZS1CuRmpg87zue3yYlqO_YiyrMvO1Kxk9317f3zSi6RVN82uvRRCPe_wfYWtf7y8mC73OVRFfNf0ZlhY1AitvYc5U-BdzDZfIybPGsyDc&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>7 hours ago</sub>  
  SMH ETF's bull case: Nvidia's delayed 10-Q could ease concerns if its triple beat holds and no irregularities emerge; the LLM Token Price index rose 25%..
- [Prediction: Here's What a $5,000 Stake in the Semiconductor ETF Could Grow Into by 2030](https://www.google.com/goto?url=CAES5wEBxCJF167TH52UZ5v5nmKq3IEPzmCdy7z2_ilGqDSzkVEMErfFxHyS7CiKefBp03S4QGT3QUZTX8dbFGm24W_77JJCn8JzWsOZ-keGiRnceKvqSgDLz5hguBn8ToOIWF_gL5p0gALWp2_UfIqmY5qoBgl8Go4qAs1HSpqv6Q1CP3WuItJjU3xg8lKRYOaqQEKC2vZwtEfHpW0g1kq6k8aTjEosUFcnMYQS_ta1gAiKPAOe6_2w_O1cKLpwa562RgnjE4qNA-YQ3mO4ggQrgVzHNjhhEjEJwr6_lqyMJqppap7vGTH_1XA&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>16 hours ago</sub>  
  Detailed price information for VanEck Semiconductor ETF (SMH-Q) from The Globe and Mail including charting and trades..
- [Options Whale Alert: $3.40M Bearish Long Put Opened on $SMH](https://www.google.com/goto?url=CAESmgEBxCJF12kGVwOvYCAMsQ4TvsxETA6Tk5A6TyCA1iux14Lpt10DUHCqb0y8YitGUQSmJU2AnNEvlYYHs9adq8gM11y3SCeKOedBPYtrXWVUMD8nnTzIJiSHygsihNOaeCIaeQoSHbnR6jYXb8sSEhfR5cQ-uShVeVManinkeiELPyd01TCDuVS_1EcVpyrEBphIXuejyJIPvdko&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>12 hours ago</sub>  
  VanEckSemiconductor ETF(SMH.US)$ closed down 3.96% at $423.32. A trader bought 2300 Mar 19, 2027 $340.00 puts to open a Long Put..
- [Trading Systems Reacting to (SMH) Volatility](https://www.google.com/goto?url=CAEStQEBxCJF110Whghz6YDhfc5SoulXEW6k-VTvEx-A2wsFs7jgfPT_0f0pIK56tCCqA2zKFpPtHLsviRC5VXQRRxfKLRTRBwEwlw9CN3OPY0F9yAHgozVphCU8L9-hygWb3JXPINcDkfOtZAhy4cs6NE1a1kjwgMVulowfU6BM0PWrmv2ARV0OUNUnYeDYE0q4n3aElBXi9DCT7EiFkqmY_faeA6QnihokkApczcl0dJItHbeGfJTw&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>11 hours ago</sub>  
  Price-action only: Vaneck Vectors Semiconductor Etf (SMH) movements set the tone for institutional models. Trading Systems Reacting to (SMH) Volatility..
- [The Chip Panic Is Overdone Heading Into 2027 (NASDAQ:SMH)](https://www.google.com/goto?url=CAESjAEBxCJF1788LmoQdoLmibp4Sxy_L9qjgGczem2-edkeVyNFuc4bFpqTl4Gx7hfj2scHYVPYOU3Dni_P1awOwzWeimL3jFFIjEVGFV022soLFE4dGT_ZOBsMMHc37Ug2271jq_1tvStnZ05iOdvr5zdZRJHLqrcv0LPAVOFVKCMK6A5UYDyBIj4j5SUtrQ&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>18 hours ago</sub>  
  The VanEck Semiconductor ETF offers an accumulation opportunity, as the chip selloff has exceeded what fundamentals justify. SMH trades at 14.2x forward....
- [I’m Buying AI While Payrolls Fall By 6,000 (NASDAQ:SMH)](https://www.google.com/goto?url=CAESjAEBxCJF1yoHPUimkFITA_AnLtsnL1Is2yNgpUF2XrkW20PGYQG7ht__eY9X9nvP70kuL8x3sdAxXPeV6k-iu87Cs5Fa_Rc8RFhtR7rCSkzhF4BrjJevfAaV9pGbOtEDPo7sK_PNAc6yxtX5weV0p-tIrEDaCvyCLmtTfPYF2rAJ-Jx_ul9W9dnKJzJZug&gsessionid=eWkAH5JlIXOvbtTKwA94M-NHQY6Kk6UuVUW5CgLAibvHzLu7a4Bc7A)  
  <sub>20 hours ago</sub>  
  The bull case for QQQ: its 13.9% pullback from the October 6 high creates value for growth, with AI revenue doubts and 2027 Fed hikes as risks..

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 427.50 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 454.51 (-5.9%), 50d 517.65 (-17.4%), 200d 527.08 (-18.9%); 50d below 200d
Momentum: RSI(14) 40.8 | MACD -21.071 vs signal -23.142 (histogram 2.070)
Returns: 1d +1.0% | 5d -8.5% | 1m -7.9% | 3m -25.6%
52-week range: 339.24 - 668.91 (now 26.8% of the way up)
Volatility: ATR(14) 25.42 (5.9% of price) | annualised 20d 86.2%
Volume: 0.07x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.60 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +65.1% above the current prices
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
Share count change: 1 week: -9.8% (-6.36B) over 7d | 1 month: -8.4% (-5.36B) over 31d
Shares outstanding: 136.39M | fund size: 58.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Turkey (TUR) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.54 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 30.30 (-5.8%), 50d 31.57 (-9.6%), 200d 37.67 (-24.2%); 50d below 200d
Momentum: RSI(14) 33.7 | MACD -0.857 vs signal -0.803 (histogram -0.054)
Returns: 1d -0.5% | 5d -4.8% | 1m -8.6% | 3m -30.0%
52-week range: 28.54 - 43.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.57 (2.0% of price) | annualised 20d 22.8%
Volume: 0.11x the 20-day average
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
Weighted price target: +40.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 15.65M | fund size: 446.65M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate ETF (VNQ) ETF Price and Holdings](https://www.businessinsider.com/markets/etfs/vanguard-real-estate-index-fund-etf-shares-us9229085538)  
  <sub>Business Insider, 17 hours ago</sub>  
  Live Vanguard Real Estate ETF price, chart, historical prices and fund holdings from Markets Insider.
- [5 New ETPs for Dividend and Options Income](https://www.tradingview.com/news/leverage_shares:ccade030c094b:0-5-new-etps-for-dividend-and-options-income/)  
  <sub>TradingView, 15 hours ago</sub>  
  IncomeShares has launched five exchange-traded products (ETPs) that aim to earn dividend and options income. They cover several markets that investors said...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.73 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 95.48 (+0.3%), 50d 93.49 (+2.4%), 200d 95.07 (+0.7%); 50d below 200d
Momentum: RSI(14) 53.5 | MACD 0.470 vs signal 0.458 (histogram 0.013)
Returns: 1d -0.5% | 5d +0.8% | 1m +0.0% | 3m +0.8%
52-week range: 87.00 - 100.95 (now 62.6% of the way up)
Volatility: ATR(14) 1.29 (1.3% of price) | annualised 20d 13.5%
Volume: 0.09x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.59 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.8% above the current prices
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
Share count change: 1 week: +0.6% (408.42M) over 7d | 1 month: +2.7% (1.80B) over 31d
Shares outstanding: 726.37M | fund size: 69.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Biotechnology ETF (IBB) Stock Price | Quotes & News](https://www.moomoo.com/stock/IBB-US?chain_id=Name1K9-3FXPhg.1lhfang&global_content=%7B%22promote_id%22%3A13764%2C%22sub_promote_id%22%3A107%2C%22f%22%3A%22www.moomoo.com%2Fetfs%2FXBI-US%22%7D)  
  <sub>Moomoo, 18 hours ago</sub>  
  Track the latest iShares Biotechnology ETF (IBB) price, quotes, financial information, news, and analyst ratings on moomoo App for your ETF trading and...
- [Chart of the Day: Buy This Biotech ETF on Any Pullback](https://www.barrons.com/articles/ishares-biotechnology-etf-buy-pullback-bebf56b1)  
  <sub>Barron's, 23 hours ago</sub>  
  Technical support should kick in around $211 for the iShares Biotechnology ETF.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.04 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 154.32 (+2.4%), 50d 153.29 (+3.1%), 200d 145.33 (+8.7%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD 2.663 vs signal 1.650 (histogram 1.013)
Returns: 1d -2.2% | 5d -1.4% | 1m +3.8% | 3m -0.8%
52-week range: 118.78 - 169.55 (now 77.3% of the way up)
Volatility: ATR(14) 4.68 (3.0% of price) | annualised 20d 39.1%
Volume: 0.15x the 20-day average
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
Weighted price target: -4.7% above the current prices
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
Share count change: 1 week: -4.2% (-459.53M) over 7d | 1 month: -10.1% (-1.18B) over 31d
Shares outstanding: 66.05M | fund size: 10.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Tech Futures Rise; Market Nears Bearish Signal](https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-nasdaq-bearish-signal-tesla-nvidia-anthropic-crowdstrike-big-losers/)  
  <sub>Investor's Business Daily, 2 hours ago</sub>  
  Dow Jones futures: The Nasdaq nearly triggered a bearish stock market signal. Tesla, Nvidia, Anthropic and CrowdStrike led big losers.
- [How Is Carrier Global's Stock Performance Compared to Other Homebuilders Stocks?](https://finance.yahoo.com/markets/stocks/articles/carrier-globals-stock-performance-compared-145258644.html)  
  <sub>Yahoo Finance, 24 hours ago</sub>  
  Carrier Global Corporation (CARR), headquartered in Palm Beach Gardens, Florida, provides heating, ventilating, air conditioning, refrigeration, fire,...
- [(XHB) Advanced Equity Analysis (XHB:CA)](https://www.google.com/goto?url=CAESkQEBxCJF19gqEj2xqCFDhA9EOVGOTpU2S0Uf7rJ9UsGQv2oOyCtBYt-ZuTEYCHs6SBrJnsEsbSqhZz8W2ZoqoVNe7liSpNsvoGUGdkR9zb0_bl0jMDY4kcsckw8FkIjhIcPh2bIOzJ0rTGZ3upnJZOdTShEeW_V2B4MiL_GHB9dRoEmcysGwih_Seg5SnCetSJHj&gsessionid=9WFboAZ1nbp4dyDaAkelP9bLKLVJSy_MPj3X6zeA8aVSgn57kL5TwA)  
  <sub>Stock Traders Daily, 1 hour ago</sub>  
  Advanced Equity Analysis for iShares Canadian HYBrid Corporate Bond Index ETF (XHB) with Buy and Sell Signals.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 100.56 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 101.50 (-0.9%), 50d 99.49 (+1.1%), 200d 103.45 (-2.8%); 50d below 200d
Momentum: RSI(14) 47.9 | MACD 0.514 vs signal 0.630 (histogram -0.117)
Returns: 1d -1.5% | 5d -1.5% | 1m -1.7% | 3m +1.3%
52-week range: 92.84 - 121.36 (now 27.1% of the way up)
Volatility: ATR(14) 2.52 (2.5% of price) | annualised 20d 26.4%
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
Weighted price target: +1.7% above the current prices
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
Share count change: 1 week: -3.8% (-59.44M) over 7d | 1 month: -4.4% (-69.63M) over 31d
Shares outstanding: 15.02M | fund size: 1.51B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF1w8btYTkyDDg0AnoR4mhqc96lXrCsNNVpQ7PfSoBUiVCOAPAPlG0VJngVvDxMfa9OljTlJE5r32uuDw1jFBBZbBysJ8LjUgRAW1EC3hnHBdTryzqKOTbAdO1lhfyv6sNsXgOhqu_tmmCYS2b8qZqdLEWgfjqm02V9HTILDBOaAVePSVG&gsessionid=eexIOxkw8miCF-CKGTFuhahtOwoR-_B-F-k1ExUf0GMu6BP6FqhfAQ)  
  <sub>Seeking Alpha, 32 minutes ago</sub>  
  US equities were mixed this week, with modest gains across several sectors, while broader benchmarks showed limited movement. The NASDAQ 100 ETF rose 0.54%,...
- [Tesla and SpaceX Called Off Merger Talks. The Two Stocks Make Up 22% of Cathie Wood's ARKK](https://247wallst.com/investing/etf/2026/12/07/tesla-and-spacex-called-off-merger-talks-the-two-stocks-make-up-22-of-cathie-woods-arkk/)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  One Monday headline hit two Musk companies very differently, and your ETF may be carrying more of the damage than you think. Check how the same stock can...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.33 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 51.37 (-0.1%), 50d 51.08 (+0.5%), 200d 51.16 (+0.3%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD 0.098 vs signal 0.022 (histogram 0.076)
Returns: 1d -0.8% | 5d -0.7% | 1m -1.2% | 3m -0.1%
52-week range: 43.39 - 53.90 (now 75.5% of the way up)
Volatility: ATR(14) 0.94 (1.8% of price) | annualised 20d 22.7%
Volume: 0.13x the 20-day average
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
Weighted price target: +10.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 71.92M | fund size: 3.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Why Is AT&T Stock Trading Lower Today? - AT&T (NYSE:T)](https://www.benzinga.com/trading-ideas/movers/26/12/63944997/att-targets-4-million-customer-additions-in-2026)  
  <sub>Benzinga, 3 hours ago</sub>  
  AT&T raised its 2026 adjusted EBITDA growth forecast to 4% or better while maintaining its broader financial outlook and capital allocation plans.
- [Mor.St.Inv.-Euro Strategic Bd A (MSJA.DU) Latest Stock News & Headlines - Yahoo Finance](https://www.google.com/goto?url=CAESbAHEIkXXL2mEyrLjXxsEVWgjRj0ypxrtHnwHUhodbXtNtcWvnVFcAaK-I6jWEOYe0Y_3MXV-wXP8stNfPHmVic7IxQfxCvbJQ5TJbMGEdt4ipKJyRUGSRiiTKGRUvW7b5sz4_KLj8PX-BqZUog&gsessionid=HxO4WybrEVX3JoRGaF6YyHW42Uq5-yff6w-bfPjyf7t_pJmQl799ZA)  
  <sub>Yahoo! Finance Canada, 19 hours ago</sub>  
  Mor.St.Inv.-Euro Strategic Bd A (MSJA.DU). 47.20 +0.06 (+0.13%). At close: 9:45:02 p.m. GMT+1. Related ETF News. Stock Market News for Dec 7, 2026.
- [Tesla and Micron downgrades lead a broad selloff as the S&P 500 falls 0.97%](https://www.google.com/goto?url=CAESnQEBxCJF169iuzFZYNe894tnEPjlp6Ghw7teqZYZHZU3-r1XnfEudFsPLgCbr3MQRBLC8hscV9WKRFVyboB6dBhGJ5woaMNkL7-AAnxI1klUhWEj9cGfrar2Mkyjd0f6mSy7_TRR9TP7RgQlFO2Tg9GuoK8IM4MYR4UYU8mWdilDdujQHd23bWKRkFMcr57i-xvWBzYmdCgSpe9IgX1G&gsessionid=HxO4WybrEVX3JoRGaF6YyHW42Uq5-yff6w-bfPjyf7t_pJmQl799ZA)  
  <sub>Quantisnow, 17 hours ago</sub>  
  Baird cut Tesla and Bernstein cut Micron on Dec 7, and the equal-weight S&P 500 fell almost as much as the cap-weighted index.
- [Defensives Lead Sectors In Monday Trading As Growth Trails](https://www.google.com/goto?url=CAESrwEBxCJF1-fYAgGFF4MYJ7kYCjL59Lr7eYqMMfNK1F1sK1AUOsSf974ZOygaKSdtTJZHwKB8Rxf9Bl5I4paBAJVz09h8Jzr1E9Cj32twKH0snzjuNUo5ITOO37DFu5csMsMmxPmDKeIy1ToVCTgpuOwIyZffe2QVvjOT8XkTy-LADqdNuYLwYlxqkXbF5U6OD4-M9qL14tULh1AXfCFYeTDcJw3CzVSdLF92yDCN30Nm&gsessionid=HxO4WybrEVX3JoRGaF6YyHW42Uq5-yff6w-bfPjyf7t_pJmQl799ZA)  
  <sub>Benzinga, 23 hours ago</sub>  
  Five sectors are higher and six are lower in Monday's regular session, with defensive sectors holding two of the top three positions.
- [AIS-Am.Core USD Corporate BondN (PR1P.HM) interactive stock chart](https://www.google.com/goto?url=CAESbQHEIkXXtCwZNGeybFsH164vHUolSQN2k7vZNFVUCsaj5FTmp4-4rp9eVDXyBg04yYLAaKfS3HCSVf1RZlvVzRCEeiGfT-sNM98V_t0OAnrCi0KJLL6QgNkcsotisSF9bePmjMoHyQ3Nf2B8acQ&gsessionid=HxO4WybrEVX3JoRGaF6YyHW42Uq5-yff6w-bfPjyf7t_pJmQl799ZA)  
  <sub>Yahoo Finance Australia, 7 hours ago</sub>  
  Interactive chart for AIS-Am.Core USD Corporate BondN (PR1P.HM) – analyse all of the data with a huge range of indicators.
- [SanDisk Stock Drops 12% Today — And Why Some Strategists See 25% Rebound](https://www.google.com/goto?url=CAEStQEBxCJF1_rfeaBOmOQBa8tldPv1mb1n4t0QsUm6GhKi-Xxl_1qui2hecBxhoXPiK29jBnnDOi_wagBWN5q8-3ul2KhqC8XYMCOk8aOVlSfS9dI7qRlozKKKjH9eESFRSB12c3H40s9__mDdBberURbKNFKCX9idv8bd6lPOgKyUnjrmp907l_OcOVBJH-0It3f3KJyVfEgVEjn_vF1Lw34Y7bBSUQboR7_GbVv9nlVThOWeNgcO&gsessionid=HxO4WybrEVX3JoRGaF6YyHW42Uq5-yff6w-bfPjyf7t_pJmQl799ZA)  
  <sub>Benzinga, 22 hours ago</sub>  
  SanDisk stock falls on Monday amid AI spending concerns and rising Chinese NAND competition. See what Wall Street strategists expect next.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.44 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 107.14 (+4.0%), 50d 107.53 (+3.6%), 200d 111.60 (-0.1%); 50d below 200d
Momentum: RSI(14) 60.5 | MACD 0.936 vs signal 0.263 (histogram 0.673)
Returns: 1d +1.4% | 5d +0.5% | 1m +6.3% | 3m +0.6%
52-week range: 99.90 - 120.08 (now 57.2% of the way up)
Volatility: ATR(14) 2.42 (2.2% of price) | annualised 20d 26.5%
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
Weighted price target: +26.0% above the current prices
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
Share count change: 1 week: +4.3% (964.65M) over 7d | 1 month: +1.4% (311.59M) over 31d
Shares outstanding: 208.31M | fund size: 23.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Turn Energy Volatility Into Income With XLEI](https://etfdb.com/sector-investing-content-hub/turn-energy-volatility-income-xlei/)  
  <sub>ETF Database, 24 hours ago</sub>  
  Equity income funds are becoming more and more popular, but sector-specific approaches may still be flying under the radar right now.
- [What's Going On With BP Stock Monday?](https://www.benzinga.com/markets/large-cap/26/12/63921410/whats-going-on-with-bp-stock-monday)  
  <sub>Benzinga, 22 hours ago</sub>  
  BP stock rises nearly 1% to $44.60, bucking a broader tech sell-off as investors rotate into energy stocks.
- [SanDisk Stock Drops 12% Today — And Why Some Strategists See 25% Rebound](https://www.google.com/goto?url=CAEStQEBxCJF1_5VK_EPhKPdmpNWWZz_SaWVcmDAwLTeDDq-dZtCT1l5kBOtd1xJGStDqEtpTQRFjK8MCSm7HnMeBrwvfQXr2gQuNV5FpE3M1XwHWzgzf7szzsgndudLI77qLspxNyzJ05wvJJpu8VIwYkLVCqLbAJ5orN8X06K1i2wRimPfVo4QvHSSLbwSVu9fi0e7pD42KMxILybgUWnKF4iroB6yYcMi4uYkBW9m_RaKAvgFAe1o&gsessionid=8HzziXsVmUqGDQgP4rnb8ePLhqheR7nd6IeRoypeDNeZw9WqTbquhQ)  
  <sub>Benzinga, 22 hours ago</sub>  
  SanDisk stock falls on Monday amid AI spending concerns and rising Chinese NAND competition. See what Wall Street strategists expect next.
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAESiAEBxCJF11bLkQ1Z__DePBgPlubU968vwSWDRUncVyAFjc_bRcyFWDUxUpk0GwfaR2OICW0jE_0hnGFhHc_URJZA_TW_23ETghAayxyfwV2MwMquRSF78o67mAcl9_o4hgJ5ZsP_GmJQouL-1FdGVpbVUyXOX-ErlNmuykfgZrB8EU9NoHnqSsXd&gsessionid=8HzziXsVmUqGDQgP4rnb8ePLhqheR7nd6IeRoypeDNeZw9WqTbquhQ)  
  <sub>Seeking Alpha, 28 minutes ago</sub>  
  US equities were mixed this week, with modest gains across several sectors, while broader benchmarks showed limited movement. The NASDAQ 100 ETF rose 0.54%,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.68 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 62.37 (+0.5%), 50d 64.42 (-2.7%), 200d 60.16 (+4.2%); 50d above 200d
Momentum: RSI(14) 47.8 | MACD -0.505 vs signal -0.753 (histogram 0.248)
Returns: 1d +0.3% | 5d -0.6% | 1m +1.7% | 3m -4.0%
52-week range: 43.81 - 70.02 (now 72.0% of the way up)
Volatility: ATR(14) 1.28 (2.0% of price) | annualised 20d 20.7%
Volume: 0.08x the 20-day average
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
Weighted price target: +14.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 186.42M | fund size: 11.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLF 261207 57.50C (XLF261207C57500) Stock Options Chain | Quotes & News](https://www.moomoo.com/options/XLF261207C57500-US?chain_id=Name1K9-3FXPhg.1l9epo0&global_content=%7B%22promote_id%22%3A%2211927%22,%22sub_promote_id%22%3A%2282%22,%22f%22%3A%22www.moomoo.com%2Fau%2Flearn%2Fdetail-ai-etf-asx-117362-251053126%22%7D)  
  <sub>Moomoo, 24 hours ago</sub>  
  Stock Market · Options Market · Futures Market · ETF Market · Forex Market. Technical Tools. Stock Screener · Heat Map · Earnings Calendar...
- [3 ETFs That Put Warren Buffett's Timeless Investing Lessons to Work](https://www.google.com/goto?url=CAESowEBxCJF1-9CoIf_TOpuVS48h5YCQ86bdlZWA-TWCu1KZa5ysh8MMh4gHR-VTV4hFRSOglD28cGFbwuEELM3EiFWgm3D6qiKMM1mw_YoaXICGJwIDZum4AvZX3YhrmqEA5b9d25IJcXTZ15awdySjJ8_XUYSXLXJA8EigTHN5HcjrTwS3wHP-7WjYyNGz0GSkAhJBFWffL9FPEiC3YpT9aQ6W0j1&gsessionid=-2UeNyPXYfHrZnqcuSxkQPiWdXbMSNA67R9CfN5KpLU1TBN_LoWV_w)  
  <sub>MarketBeat, 1 hour ago</sub>  
  After Warren Buffett's death renewed interest in his strategy, three ETFs stand out: MOAT for wide-moat stocks, DSTL for low-debt value picks, and XLF for...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.15 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 56.87 (-1.3%), 50d 56.10 (+0.1%), 200d 54.23 (+3.5%); 50d above 200d
Momentum: RSI(14) 46.3 | MACD -0.059 vs signal 0.034 (histogram -0.093)
Returns: 1d -0.2% | 5d -1.2% | 1m -1.8% | 3m -1.6%
52-week range: 47.81 - 59.20 (now 73.2% of the way up)
Volatility: ATR(14) 0.88 (1.6% of price) | annualised 20d 16.7%
Volume: 0.07x the 20-day average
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
Weighted price target: +9.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 883.44M | fund size: 49.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Technology Select Sector SPDR ETF (XLK) ETF Price and Holdings](https://www.businessinsider.com/markets/etfs/state-street-technology-select-sector-spdr-etf-us81369y8030)  
  <sub>Business Insider, 5 hours ago</sub>  
  Live State Street Technology Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [ValuEngine Weekly Market Commentary](https://seekingalpha.com/article/4975815-valuengine-weekly-market-commentary)  
  <sub>Seeking Alpha, 30 minutes ago</sub>  
  US equities were mixed this week, with modest gains across several sectors, while broader benchmarks showed limited movement. The NASDAQ 100 ETF rose 0.54%,...
- [Why Owning Broadcom In ETFs Could Make Sense This Week](https://www.google.com/goto?url=CAESmgEBxCJF16q4FujAidUC7hmm9xNLUcvJtvAUxgi1syOFB6IVNvfM_Pfvf_PvFi1A09-RoaVVftcjY--mGGNOzRqfLZ5F9SMdO7E6o-0zFJ-kOR9HWmwfLOY3r-U6r8d9OYBCK2s4noEzjVyiK4G-iOdvInI9CXirAcTo99jhA54Tj0nNKuj4Z5BTw0LrJx2duQ-87vOl9Y3hsOCM&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  You can own Broadcom directly or hold it inside a fund. Holding a single stock means you carry its specific issues by yourself. Simply Wall St flags that...
- [Why Broadcom’s Risks May Look Different Inside 3 ETFs](https://www.google.com/goto?url=CAESuAEBxCJF16ZjcxxoqMFONIQQQOmHclsPgs74Oj9X5d7oIg3k2bJj9VKeL0Ad7WTWuhldykPZfc0FLQleoZ-q8uGWHmXhNZXbDdLRneRgNMVsuMTLRi1ETc0Oy3zg-h3YJvxKUzP_AnMslTRJZUOAiWR-8MbUZG3w2HWCYdDuhfNnm8cmYEnz0PbmNSnlouwH6nJQTj4X2BisW96YEmABFguHfwOfQLObhpF8Zt21CRj7orJwnFLeUnOE&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Simply Wall St, 20 hours ago</sub>  
  When you look at Broadcom, you can either own the single stock or hold it inside a fund. Owning just one business leaves you carrying its specific issues...
- [iShares Expanded Tech-Software Sector ETF (IGV) Stock Price, News, Quote & History](https://www.google.com/goto?url=CAESYgHEIkXXZm3kPk0epuusqHNUusE8MtCj-ZPFZWBOWZbOMfIWT5D0W8g8a44G51vvmTlFOcGf_cRc9G_bY2y9ibdnyuSeUerOBa3f5V_ueHfNZn-IAw3tnFM1rjGwi_zNvp8P&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Yahoo! Finance Canada, 15 hours ago</sub>  
  Find the latest iShares Expanded Tech-Software Sector ETF (IGV) stock quote, history, news and other vital information to help you with your stock trading...
- [The market’s on sale right now, says J.P. Morgan’s Kriti Gupta (XLK:NYSEARCA)](https://www.google.com/goto?url=CAESnQEBxCJF13ZYBPsjeUVte4UN3DaMaTmfeyPYXLARJi918vZzG--2nCOKlZTi32YF4wfCnSkJ3e97wOgN4BLNs9W9L5fgl6zFvrZBezvOROxsrPvUr7wEnuCAkssVKsfsk7IBmQEr4aocI7lZDvxFeWCkw5rJufSMVTmT1YPuGXP-KWNka0bxiWhfMs-MjHsv2bidZ1B0hF5cdf22zGGz&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Tech stocks (XLK) may be struggling, but Kriti Gupta, global investment strategist at J.P. Morgan Private Bank, sees opportunity in the downturn.
- [Invesco S&P 500 Equal Weight ETF (RSP) stock price, news, quote and history](https://www.google.com/goto?url=CAESYgHEIkXX_XCG6muNVw0_qjYRaRyjhh6QY44I0z9gSap06k-BdPfht7_cJp3klAhRGs0jHyIk-t_YqAEikf_RhVYSbDFCRzZOBtGmnTQGPKfozUJ9h7jB2qnaI5yVyDTWXVM5&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Yahoo Finance UK, 24 hours ago</sub>  
  Find the latest Invesco S&P 500 Equal Weight ETF (RSP) stock quote, history, news and other vital information to help you with your stock trading and...
- [Beyond Tech, 4 ETF Areas Hovering Around a 52-Week High](https://www.google.com/goto?url=CAESjwEBxCJF15DcZ6WXCuBZU9MKmLxktaCJBf3jVBgyxqYnOFHmwr5Xu2IIAcTpSYhk6cGzDnz2jBiMpaVJP826vpFe7OCvJ_Lbe4XqQvHa6ACUDHMjD2zGAN2N-zXNI-_ghWKnhzZPRNY-1BB8WCkgUVZboUP2QKt8dYwQK1KWtmwO43MTtEHS9xhqwU0vDDTB_g&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Nasdaq, 24 hours ago</sub>  
  Tech stocks are losing steam as AI concerns mount. Explore four ETF areas gaining ground as investors seek fresh growth and defensive opportunities.
- [Tesla and Micron downgrades lead a broad selloff as the S&P 500 falls 0.97%](https://www.google.com/goto?url=CAESnAEBxCJF12Svb5Ydu9-F0gbuirVqIS5A29Uw8BkAMHrZkoMjaBIMB-XdoKDXisDrBny0wqJCaKYYjXuWaeugM5-ynUuhIP5hVQ7QAzpbb9E23VecLXtq7KhG9moOJQsH-uREe1HdAgGminpD1IsBF8LKrtMLv5hP1vDIMSL1Mq-AfkSIdtk9rYCiv1MOf9qbmXOq_ipKD5Vk_79AP_A&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Quantisnow, 17 hours ago</sub>  
  Baird cut Tesla and Bernstein cut Micron on Dec 7, and the equal-weight S&P 500 fell almost as much as the cap-weighted index.
- [GE Vernova Stock: Is GEV Outperforming the Industrial Sector?](https://www.google.com/goto?url=CAESngEBxCJF12gaq1x_rK4tHcPz-vMWNdlDZZDKOufzHQI2QBdm3dVYq1sQXdxiuAq3kBzOdyT8KjSMQbvCeocJLA-CPOVQ4NMnRWgp19fLXlXnzaEPA9KdGJaWmo_meboQSXNlmCL5cElFoassFD8TDovjCHxuyZSAjbr4v0HfSt-zgdn87cili-dmnwwI2Y2z01L-4swEEcLNEU5luo2IFQ&gsessionid=36b-ObGdRvV0dK3bdAjAbGaSQlXpn896XxbUdbNjihKEXTx8Iopm1A)  
  <sub>Yahoo Finance, 10 hours ago</sub>  
  With a market cap of $207.8 billion, GE Vernova Inc. (GEV) is a global energy company operating across Power, Electrification, and Wind, with a legacy of...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 165.92 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 166.35 (-0.3%), 50d 167.36 (-0.9%), 200d 172.90 (-4.0%); 50d below 200d
Momentum: RSI(14) 47.9 | MACD 0.279 vs signal -0.209 (histogram 0.487)
Returns: 1d -0.6% | 5d -2.4% | 1m +2.0% | 3m -3.4%
52-week range: 153.26 - 186.51 (now 38.1% of the way up)
Volatility: ATR(14) 3.28 (2.0% of price) | annualised 20d 25.7%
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
Weighted price target: +26.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 136.63M | fund size: 22.67B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Technology Select Sector SPDR ETF (XLK) ETF Price and Holdings](https://www.businessinsider.com/markets/etfs/state-street-technology-select-sector-spdr-etf-us81369y8030)  
  <sub>Business Insider, 5 hours ago</sub>  
  Live State Street Technology Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Why Owning Broadcom In ETFs Could Make Sense This Week](https://finance.yahoo.com/markets/stocks/articles/why-owning-broadcom-etfs-could-171234008.html)  
  <sub>Yahoo Finance, 22 hours ago</sub>  
  You can own Broadcom directly or hold it inside a fund. Holding a single stock means you carry its specific issues by yourself. Simply Wall St flags that...
- [The market’s on sale right now, says J.P. Morgan’s Kriti Gupta (XLK:NYSEARCA)](https://www.google.com/goto?url=CAESnQEBxCJF16vcYoXTlrOv6wrWLl41auS9kgbq4RVbYD076K30QqgZIt7YYpT0LgdS2PTNdIRv9632waLEbAUDJkV3JpyuPAVyyDXEd6SdFI8dv7uThIW6PG_xkBR7ViQVUfohJti1vSZeQCP_JUtdmLzsc5UM1Gs8VbRgCw-WEk6yqPTDEtxgT2EmpbLn68am6g6SJ5adhhyf0JuNQQtS&gsessionid=tha3Z65flrhzopcbv-kVCFbYH3mMDnPAdTRSxIw9Obc42DB7Y8lGDA)  
  <sub>Seeking Alpha, 18 hours ago</sub>  
  Tech stocks (XLK) may be struggling, but Kriti Gupta, global investment strategist at J.P. Morgan Private Bank, sees opportunity in the downturn.
- [Why Broadcom’s Risks May Look Different Inside 3 ETFs](https://www.google.com/goto?url=CAESuAEBxCJF15h4MU7-XsBu9PLH2b-mCaV6yXD1Lz1tMRtM5Wzzi1UAmcdtYEU_P0IvqpMlPSwAKaeYpKc3I-xESQj62KfO8oEYCZo8yP7pl96m4tYo5WFtr9PSQXjHh3EjiKpn19Mpl4nsgSz-OY34B7kPAYKCjLo3vGH-2eM-BTyKqOjy-zGHgbwj6puttRQSW8YXkPu5wQgrMQk80NpiELlgOB2LjKQAlPRotqrNB8MYVXEppjmm5frs&gsessionid=tha3Z65flrhzopcbv-kVCFbYH3mMDnPAdTRSxIw9Obc42DB7Y8lGDA)  
  <sub>Simply Wall St, 20 hours ago</sub>  
  When you look at Broadcom, you can either own the single stock or hold it inside a fund. Owning just one business leaves you carrying its specific issues...
- [Beyond Tech, 4 ETF Areas Hovering Around a 52-Week High](https://www.google.com/goto?url=CAESqQEBxCJF18X255-5RhIaYktYesNM5F0oytnfdPJQxD4NkSmEqGkcdGOlL9deeMNVcTqVDPFA1KSzu5bnY_46rJ4SVcInaHl2f7mgSTFNMtbbdyRJ2yequ03GZ6RzXnCAB5Djg-VmsKJ7bgwfKyGdHtRhxo_0m79VSs9kqlnQX0yryPuyYUBBhnq8-Y--W7lu504MnYbMaa8Vq6pA9Hx2D7Nw1hbzSxWn_n9u&gsessionid=tha3Z65flrhzopcbv-kVCFbYH3mMDnPAdTRSxIw9Obc42DB7Y8lGDA)  
  <sub>TradingView, 24 hours ago</sub>  
  The artificial intelligence (AI)-driven tech boom we have seen for three years has faltered this year, mainly in the second half.
- [Sound and Fury Signifying Nothing](https://www.google.com/goto?url=CAESeQHEIkXXLKs-A_O_ZqlUMORMuK_dHHvJGvHLEj2ZPR2bAMSDxWpyqH84Xzgkc5NtyP2uo7A8CjoQn2XWMGUPVj8iX2B2-nULppWm_W6OeegKTdCivJ0VL5yCicI2Ev-btxxCBWpQqm8QKbQGmCvfvi6jheSxzqAKcFA&gsessionid=tha3Z65flrhzopcbv-kVCFbYH3mMDnPAdTRSxIw9Obc42DB7Y8lGDA)  
  <sub>Money & Markets, 20 hours ago</sub>  
  While tech's ups and downs have grabbed most of the headlines, "old economy" stocks have been quietly racking up gains.
- [I’m Buying AI While Payrolls Fall By 6,000 (NASDAQ:SMH)](https://www.google.com/goto?url=CAESjAEBxCJF15zKtgt1Rgu-e0ErmiYHnVD8SwBYySn0jJmwxUaEvTJm6GnXp5WGGtlA9oXf9lXleIJoXCXOh-eGjMoqqTLg87BHM35Dyid3yqWLDheykjqkEP6oY5Fo2-AloW6-fohAxsDPrSnQGYoYBB3m0hjmQ7WSOgwmIgeZ9z1xrRUoaevtDxJ8dcqbcA&gsessionid=tha3Z65flrhzopcbv-kVCFbYH3mMDnPAdTRSxIw9Obc42DB7Y8lGDA)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The bull case for QQQ: its 13.9% pullback from the October 6 high creates value for growth, with AI revenue doubts and 2027 Fed hikes as risks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 159.51 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 163.02 (-2.2%), 50d 177.81 (-10.3%), 200d 172.41 (-7.5%); 50d above 200d
Momentum: RSI(14) 42.9 | MACD -4.495 vs signal -5.272 (histogram 0.777)
Returns: 1d +1.5% | 5d -3.6% | 1m -3.2% | 3m -15.1%
52-week range: 127.50 - 202.00 (now 43.0% of the way up)
Volatility: ATR(14) 5.80 (3.6% of price) | annualised 20d 53.2%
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
Weighted price target: +38.2% above the current prices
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
Share count change: 1 week: -7.7% (-9.15B) over 7d | 1 month: -6.4% (-7.49B) over 31d
Shares outstanding: 684.21M | fund size: 109.14B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [I’m Buying AI While Payrolls Fall By 6,000 (NASDAQ:SMH)](https://seekingalpha.com/article/4975512-im-buying-ai-while-payrolls-fall-by-6000)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The bull case for QQQ: its 13.9% pullback from the October 6 high creates value for growth, with AI revenue doubts and 2027 Fed hikes as risks.
- [Consumer Staples Lead as AI Trade Unwinds, Echoing 2000 Dot-Com Bust](https://www.tradingview.com/news/binance_news:2cb837949094b:0-consumer-staples-lead-as-ai-trade-unwinds-echoing-2000-dot-com-bust/)  
  <sub>TradingView, 21 hours ago</sub>  
  Consumer staples are leading as investors unwind AI-linked trades, echoing the sector rotation at the start of the 2000 dot-com bust.
- [Consumer Staples Outperform Tech by 39.5% in Seven Weeks](https://www.google.com/goto?url=CAESlAEBxCJF13sqvxn9B_JMvAAXXpszlJaX1GdU7QkEQA2_I6_Vy4SiqmlFDSR-Eb8-QpSKSvfaitjcJMSQDG3gq3h4yuKFLsRKUw3hETw2jKeoU_hJh0Q9trvpixBV0i0EvnlMehn_yy83dcMozhHo5eegQXtWIbl7gpEsTxg1iOyU66T7z6vbX3A-1CQft7XwTEiUrgzn&gsessionid=32qbr4n85MFOhpRx_qlAkI3ElEGfxBFa-ESjYoABj5D30FdC6iucPg)  
  <sub>KuCoin, 20 hours ago</sub>  
  Consumer Staples outperformed Tech by 39.5% in seven weeks, with ETF inflows into the sector rising sharply. The Consumer Staples Select Sector SPDR ETF...
- [AI Trade Unwind Crowns One Winning Sector Just Like the 2000 Dot-Com Bust Did](https://www.google.com/goto?url=CAESdQHEIkXXefJb27TKhrUFIZIJ4FMS8Yu3_vYMwVh0gxXcbmlGdIwOLVDkJLynnl2jPbHRxbJodiFvhSwaXYNFIVRMZoOkk9pr5zq1gf-tBXoWVamW3bB7aXAYoaZLjXaLoMgB3aApPIX1xyItSqbP8tsARrtwsg&gsessionid=32qbr4n85MFOhpRx_qlAkI3ElEGfxBFa-ESjYoABj5D30FdC6iucPg)  
  <sub>BeInCrypto, 11 hours ago</sub>  
  Consumer staples are crushing tech as the AI trade unwinds, just like 2000. One number shows whether the run can last.
- [Coca-Cola (KO) Sees $30.4 Million in Net ETF Selling on Dec. 4](https://www.google.com/goto?url=CAESmgEBxCJF14iZasnkXKduO_0RZLeuZNPWg0xKaGCp04xr7dyb7CPIZSZDAvJ3TVY0Glw_egChSp4nNFWmPj8BIx03ry9qFzGCxMc2uDKJ5xcuIRf4A1INksGM_OS3bNNKf7tTkryLxDGnfBPC6aJ20onEincHobzQYCPaWAQiEtf6jAET7IPdU0j81CY0gD7fb5Qv8BEn1N4ZQJn9&gsessionid=32qbr4n85MFOhpRx_qlAkI3ElEGfxBFa-ESjYoABj5D30FdC6iucPg)  
  <sub>GuruFocus, 3 hours ago</sub>  
  ETFs sold $30.4 million in Coca-Cola (KO) shares on Friday, Dec. 4, a net outflow that came even though more funds traded the other way. Forty-five ETFs…
- [Target (TGT) Sees $18.5 Million in Net ETF Selling on Friday](https://www.google.com/goto?url=CAESmgEBxCJF17odulA_Ye_6LBC3s0irq78OqeMQyHFhY98pRn9nFFiwLtjAs4hvInAx-cuLZHUY_SUkyw_4wU7KhFMTq0EAJRoc9qnl6quG5UXaGWoU79OpwErNXITSoobTJYJvFbhLz0lvcNWN8yi0OVVR7Jc5Ave3BpHi8MixypYPsF807MboqOpTTqUfdh9M_dtCyiG0kqolZMZX&gsessionid=32qbr4n85MFOhpRx_qlAkI3ElEGfxBFa-ESjYoABj5D30FdC6iucPg)  
  <sub>GuruFocus, 3 hours ago</sub>  
  Thirty-six ETFs were buying Target (TGT) shares in Friday's session versus 15 selling, yet the larger sellers won out by dollar value, producing $18.5…
- [ETFs Are Net Sellers of Costco (COST) on Friday](https://www.google.com/goto?url=CAESjwEBxCJF10xIXZI40g3UJqZJl3B_jFxaynQfWYZZa7Q9OAbOyNkKJTVuouhqwWLlMsjwnUXnFvz4fguQEiiX2LagKAugWBX4dE7BhVwA47laLuL87rW5a6xdRi87iM1pQXVHOj-Tlg9-Ae38iyCO5979AHRhVM5kpeAV_BuLyfB5TIF3zDVrfOcBmkN6-SeGyw&gsessionid=32qbr4n85MFOhpRx_qlAkI3ElEGfxBFa-ESjYoABj5D30FdC6iucPg)  
  <sub>GuruFocus, 3 hours ago</sub>  
  Costco (COST) saw a net $38.0 million in ETF selling in Friday's session, with 18 ETFs reducing holdings against 45 that added shares. More funds traded…

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 92.03 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 91.54 (+0.5%), 50d 88.37 (+4.1%), 200d 85.22 (+8.0%); 50d above 200d
Momentum: RSI(14) 56.6 | MACD 0.902 vs signal 1.022 (histogram -0.120)
Returns: 1d -0.5% | 5d +1.7% | 1m +2.2% | 3m +10.8%
52-week range: 76.62 - 92.68 (now 95.9% of the way up)
Volatility: ATR(14) 1.40 (1.5% of price) | annualised 20d 14.4%
Volume: 0.08x the 20-day average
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
Weighted price target: +5.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 210.17M | fund size: 19.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [3 Water ETFs Gained Up to 38.42% Over Five Years. Here’s How They Differ](https://247wallst.com/investing/etf/2026/12/07/3-water-etfs-gained-up-to-38-42-over-five-years-heres-how-they-differ/)  
  <sub>24/7 Wall St., 16 hours ago</sub>  
  Three water ETFs chase the same theme but own startlingly different portfolios, from a U.S. industrial tilt to a global utility mix.
- [3 Funds With Electric Utilities Exposure After Data Center Tariff Doubts](https://finance.yahoo.com/energy/articles/3-funds-electric-utilities-exposure-211225038.html)  
  <sub>Yahoo Finance, 18 hours ago</sub>  
  Electric utility funds can look interchangeable from the ticker list. Pick one without checking what sits inside and you might end up with a very different...
- [ValuEngine Weekly Market Commentary](https://www.google.com/goto?url=CAEShwEBxCJF12_srR5sPV2IjaLeatFfOtMy3O9lyhNke3e-Ux1U8NRg8o1xLo6bulWAPOU-4fu1ioHq7A9XrXsK1rF1jWatMK5P1cgdV2AycLzZc3O3sRYgie4Ab8eHQY0-OtueDWg2v__EmZQ4QIXg8R9CBVHFyE1TQOQIv_W97-Qwe6o0mF3m-fI&gsessionid=PwuLxriHC-hIgTTyq8srvK7LHoppWGbmuCUyEsQwXAGhpQDeJJd-7g)  
  <sub>Seeking Alpha, 31 minutes ago</sub>  
  US equities were mixed this week, with modest gains across several sectors, while broader benchmarks showed limited movement. The NASDAQ 100 ETF rose 0.54%,...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.83 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 43.76 (+0.2%), 50d 42.68 (+2.7%), 200d 44.26 (-1.0%); 50d below 200d
Momentum: RSI(14) 53.7 | MACD 0.359 vs signal 0.363 (histogram -0.004)
Returns: 1d -0.7% | 5d -0.1% | 1m +1.6% | 3m +2.1%
52-week range: 39.25 - 47.73 (now 54.1% of the way up)
Volatility: ATR(14) 0.57 (1.3% of price) | annualised 20d 12.4%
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
Weighted price target: +11.5% above the current prices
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
Shares outstanding: 163.27M | fund size: 7.16B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should You Invest in the Invesco S&P SmallCap Health Care ETF (PSCH)?](https://finance.yahoo.com/healthcare/articles/invest-invesco-p-smallcap-health-102002104.html)  
  <sub>Yahoo Finance, 4 hours ago</sub>  
  Looking for broad exposure to the Healthcare - Broad segment of the equity market? You should consider the Invesco S&P SmallCap Health Care ETF (PSCH),...
- [Sector Update: Healthcare Stocks Lower in Afternoon Trading](https://www.moomoo.com/news/post/1006883703/sector-update-healthcare-stocks-lower-in-afternoon-trading)  
  <sub>Moomoo, 20 hours ago</sub>  
  Healthcarestocks were softer Monday afternoon, with the NYSE Healthcare Index easing 0.1% and the State Street Health Care Select Sector SPDR ETF (XLV) down...
- [I’m Buying AI While Payrolls Fall By 6,000 (NASDAQ:SMH)](https://www.google.com/goto?url=CAESjAEBxCJF17YOv_to-i6NmpotRRoYTdd11_-mNSi5CyOGTP8QuC6wLe3TlqLqK9w4l8f9RsjeuJ5SMH0Ch2UWBvfTyJ5rl0E0HmVrNjyoR7UOgZy_g3EltLuhYt3GBohMq7F_S3vh3Xr-_8ZJWCo4AG2GnLNSYG7G8y2PVvwTJGvQEkX7W3TNRnrUo_A1aA&gsessionid=9zGdkPYQosvg8MiBGnEheZDT_peESNWhw8haRxsypYFRG1kbXYVSIw)  
  <sub>Seeking Alpha, 20 hours ago</sub>  
  The bull case for QQQ: its 13.9% pullback from the October 6 high creates value for growth, with AI revenue doubts and 2027 Fed hikes as risks.
- [Form 4 iShares Russell 1000 Growth ETF For: 7 December By Investing.com](https://www.google.com/goto?url=CAESrQEBxCJF1484Uydx07ZKfLfT3_kBCo4ZYrMurWtw8qMQXWwFBgD4Wzrgnt3-QPaXea3QB4_5ZyhzVPQdFegh69KK_OeLRs123Y4zQt29SgY9tWzxt8tLSEMDizUZIk1inKFFoYt53lVbYpQDrNdx8Gste1rAZgdN-BZwP2pm5EQcmfneXlMlGIaILhUUk9hYd64PHzZGu-_P-E-v50JuPwircQFPu6TcoWpu3WP59w&gsessionid=9zGdkPYQosvg8MiBGnEheZDT_peESNWhw8haRxsypYFRG1kbXYVSIw)  
  <sub>Investing.com Australia, 16 hours ago</sub>  
  This pricing supplement, which is not complete and may be changed, relates to an effective Registration Statement under the Securities Act of 1933.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 185.45 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 184.11 (+0.7%), 50d 179.68 (+3.2%), 200d 162.33 (+14.2%); 50d above 200d
Momentum: RSI(14) 55.8 | MACD 0.963 vs signal 1.025 (histogram -0.062)
Returns: 1d +0.1% | 5d +2.6% | 1m +0.4% | 3m +11.3%
52-week range: 142.84 - 189.66 (now 91.0% of the way up)
Volatility: ATR(14) 3.24 (1.7% of price) | annualised 20d 20.1%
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
Weighted price target: +8.8% above the current prices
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
Share count change: 1 week: -4.3% (-2.13B) over 7d | 1 month: -3.8% (-1.88B) over 31d
Shares outstanding: 255.41M | fund size: 47.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Tesla and SpaceX Called Off Merger Talks. The Two Stocks Make Up 22% of Cathie Wood's ARKK](https://247wallst.com/investing/etf/2026/12/07/tesla-and-spacex-called-off-merger-talks-the-two-stocks-make-up-22-of-cathie-woods-arkk/)  
  <sub>24/7 Wall St., 22 hours ago</sub>  
  One Monday headline hit two Musk companies very differently, and your ETF may be carrying more of the damage than you think. Check how the same stock can...
- [Tesla tumbles, and these 10 ETFs have taken notice](https://seekingalpha.com/news/4680025-tesla-tumbles-and-these-10-etfs-have-taken-notice)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  Tesla (TSLA) shares came under significant selling pressure on Monday, tumbling -11.1% after the electric vehicle maker ended discussions to acquire SpaceX...
- [Tesla-SpaceX Deal Collapse Exposes Risks of Musk-Linked Stock ETFs - ARK Innovation ETF (BATS:ARKK)](https://www.google.com/goto?url=CAESwgEBxCJF138E1gV-sQzu9D_KIPTuAibQQaxIAGhVbre47whu0T-S2EAvHU7WJIJzRTwmk6KadzhmZE1r5FB4_S6JIqL9uUDGJa0fO1j640BhtR6CQW-seK82ytaaWvIHKJFViGEZ2L8EYujwS7zEQH2V1oLOxSTmwCscVdWkpnntGNgLro2aitDBuHqZeVq5KBAkOJ4Z-tQmxiF4pb0hDn7FlEdaJ0c7zTWrzpCaIS_WnKLj3y7BAUi_6LI1jJcqVWeWYw&gsessionid=ejekjdOPQVp6TrnwppdR493vhu3U8Md9k-8rQwPMj1ASOAaFo1HVQg)  
  <sub>Benzinga, 18 hours ago</sub>  
  The Tesla-SpaceX merger collapse exposes overlapping portfolio bets across several ETFs, including ARKK, ARKQ, ARKW and ARKX.
- [Retail Therapy: Consumer ETFs Slip But JMIA, SG, CELH Buck The Trend — M, STLA, DKS Stocks Drag](https://www.google.com/goto?url=CAES1QEBxCJF17iEiJ3BQo4GDlBXDNhMEX5FXLapzylkqSzmgyQjqHOV8_OzBOm4gjGwrDxuBoZLh5AxQxDiyNX6g2op7jGm9U1Q-D0FiAojBLgSNHTVVDQLXFmLrdL8i_0iPngaitvz4xcEi2Mn_-ITr_P44tWTfOGJ-PwHuXlrHjBdOmcGILTiNGC8D-fvM8c0TBX6DJwqVzvm2_OPKkViA45BGMZIgBT7WLzKD0rW7D8uBD1zHgQF_B5TgE4OMhgsfbcElz8Raw7FwnF_tafBpVTUDQJ8szY&gsessionid=ejekjdOPQVp6TrnwppdR493vhu3U8Md9k-8rQwPMj1ASOAaFo1HVQg)  
  <sub>Stocktwits, 18 hours ago</sub>  
  XLP slipped 0.06%, and XLY eased 0.02% in a week when SPY also edged lower. Jumia, Sweetgreen and Celsius Holdings posted double-digit weekly gains.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.18 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 118.78 (-1.3%), 50d 115.94 (+1.1%), 200d 115.47 (+1.5%); 50d above 200d
Momentum: RSI(14) 47.5 | MACD 0.677 vs signal 0.931 (histogram -0.253)
Returns: 1d -0.1% | 5d -3.5% | 1m -0.3% | 3m +4.2%
52-week range: 105.66 - 124.52 (now 61.1% of the way up)
Volatility: ATR(14) 2.39 (2.0% of price) | annualised 20d 25.7%
Volume: 0.12x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.79 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.5% above the current prices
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
Share count change: 1 week: +3.0% (652.90M) over 7d | 1 month: +1.1% (235.27M) over 31d
Shares outstanding: 192.37M | fund size: 22.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Commodities

### Sugar (CANE) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [These were the Nvidia dip buyers](https://www.axios.com/2026/12/07/schwab-retail-investors-november)  
  <sub>Axios, 15 hours ago</sub>  
  New Charles Schwab data indicates that certain AI stocks are finding pockets of support.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.58 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 10.88 (-2.7%), 50d 11.44 (-7.5%), 200d 10.43 (+1.5%); 50d above 200d
Momentum: RSI(14) 39.0 | MACD -0.147 vs signal -0.155 (histogram 0.008)
Returns: 1d -0.9% | 5d -4.1% | 1m -4.0% | 3m -8.9%
52-week range: 9.02 - 12.47 (now 45.2% of the way up)
Volatility: ATR(14) 0.21 (2.0% of price) | annualised 20d 32.3%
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
Cost of holding this fund instead of sugar itself: -7.5% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -8.9%, commodity -5.1%, gap -3.8% | 6 months: fund +10.4%, commodity +24.1%, gap -13.6% | 12 months: fund +10.6%, commodity +18.0%, gap -7.5%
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
Share count change: 1 week: -31.1% (-17.13M) over 7d | 1 month: -32.0% (-17.85M) over 31d
Shares outstanding: 3.58M | fund size: 37.90M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Touchstone ETF Trust - Touchstone Dynamic International ETF: Array Digital Infrastructure to Sell Spectrum Assets to Verizon for $1.5 billion](https://www.nasdaq.com/articles/touchstone-etf-trust-touchstone-dynamic-international-etf-array-digital-infrastructure)  
  <sub>Nasdaq, 23 hours ago</sub>  
  On December 4, 2026, a subsidiary of Telephone and Data Systems, Inc., Array Digital Infrastructure, Inc., and certain of its subsidiaries entered into a...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.26 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 17.24 (+0.1%), 50d 17.75 (-2.8%), 200d 18.16 (-4.9%); 50d below 200d
Momentum: RSI(14) 45.6 | MACD -0.084 vs signal -0.151 (histogram 0.067)
Returns: 1d -0.3% | 5d -0.9% | 1m +0.4% | 3m -13.0%
52-week range: 16.47 - 20.29 (now 20.7% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 16.2%
Volume: 0.13x the 20-day average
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
Measured: 3 months: fund -13.0%, commodity -9.8%, gap -3.1% | 6 months: fund +1.3%, commodity +9.1%, gap -7.8% | 12 months: fund -3.3%, commodity +4.8%, gap -8.1%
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
Share count change: 1 week: +26.4% (27.92M) over 7d | 1 month: +24.0% (25.90M) over 31d
Shares outstanding: 7.75M | fund size: 133.71M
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.11 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 34.37 (-3.7%), 50d 37.40 (-11.5%), 200d 37.78 (-12.4%); 50d below 200d
Momentum: RSI(14) 33.7 | MACD -1.304 vs signal -1.410 (histogram 0.105)
Returns: 1d +0.1% | 5d -0.1% | 1m -12.1% | 3m -19.3%
52-week range: 32.35 - 41.43 (now 8.4% of the way up)
Volatility: ATR(14) 0.72 (2.2% of price) | annualised 20d 30.0%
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
Cost of holding this fund instead of copper itself: -4.2% a year -- a steady drag
Measured: 3 months: fund -19.3%, commodity -18.1%, gap -1.2% | 6 months: fund -14.2%, commodity -11.6%, gap -2.6% | 12 months: fund -0.7%, commodity +3.5%, gap -4.2%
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
Share count change: 1 week: -27.5% (-181.88M) over 7d | 1 month: -17.7% (-102.96M) over 31d
Shares outstanding: 14.47M | fund size: 478.97M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Will Gold Get Back to $5,000 in 2027?](https://finance.yahoo.com/markets/commodities/articles/gold-back-5-000-2027-092012922.html)  
  <sub>Yahoo Finance, 6 hours ago</sub>  
  Volatile market conditions could prompt investors to seek safe-haven assets such as gold next year.
- [Largest gold ETFs by market cap: fees, returns and key differences](https://www.investing.com/news/stock-market-news/largest-gold-etfs-by-market-cap-fees-returns-and-key-differences-93CH-5074019)  
  <sub>Investing.com, 13 minutes ago</sub>  
  Investing.com -- One fund dominates. SPDR Gold Shares (GLD) holds about $125.3B in market cap, more than twice the next fund. iShares Gold Trust (IAU) comes...
- [GLD 261207 346.00P (GLD261207P346000) Stock Options Chain | Quotes & News](https://www.google.com/goto?url=CAESbgHEIkXXAL_ZWvd5m3h2HiBGy7UDgBDjiK08Lb9EkckxP_rUZ_4NmRLN5kgfvHO7G_QLhVaaUYvoYkoB_gGzFZ9fmkyNGaEEXm4jm5cXN2Sq6X18smK7i1yiqt_dG3J4-HTozupBoHNncTpmVTb-&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>Moomoo, 18 hours ago</sub>  
  Stock Market · Options Market · Futures Market · ETF Market · Forex Market. Technical Tools. Stock Screener · Heat Map · Earnings Calendar...
- [Silver: The Fundamentals Beyond Short-Term Fluctuations](https://www.google.com/goto?url=CAESigEBxCJF1w-ijd0mCQYHugFmN-lafA8MMDcYbXe2bnBet_YtxM-SZQRmjyp2c50qkzNe3gWy2i8NN0K0ZRXdYGyL8bEXDqO0ie_jP2MH9LdhYsg5rxcg5S2jmm_g0TMvO4Ky2e5fhdirjAY8H9JNYKzuia2egUIm5nGqXD-DD1MCS2E3OrO_h9tH8SM&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>GoldBroker, 18 minutes ago</sub>  
  Silver surged to $120 an ounce last year before entering a prolonged period of decline and returning to its starting point. From a technical analysis…
- [GLD NTA 07-12-2026 $3.70577](https://www.google.com/goto?url=CAESggEBxCJF155AL61JiPydge3p04bl_m8v1Tgfhn5jRz996E9ZsOQMHXl2ocBAvpk5dML-LLaPKi357kF9jOqjmL8Kay8Mr0_u6X7Re-EcBhzkFBXRAsiZ_QDTNZXihUTtq7LNMjmLMxYq8kLCtFUlP4-3Ker4uS53t7JSbGhxQYwl4Hfb&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>BusinessDesk, 18 hours ago</sub>  
  View the full NZX announcement for Smart Gold ETF (GLD): GLD NTA 07-12-2026 $3.70577. Financial updates and company disclosures on BusinessDesk.
- [China extends gold buying streak to 25 months as bullion prices slide (GLD:NYSEARCA)](https://www.google.com/goto?url=CAESpwEBxCJF111a12-iIO83OumQhtXOLcekUI-a8PBWtxW9SKE3ZqwSRbI8VLr5XAm1ZohGr0ef8ygg-QGcPc6G1e1Yo_TLw9jWkZB0s6gRIG2jGnJZfoAT99v05ZyYjeMSd5TBGRtFRZ9jUkjRyzYRwqSv4MD1DTyko9r2C-4e8RYgy-m9jzn7btKfE9rgM-UFLEBntP1SOlzpFF49StFe4FcQ4pnASZt2BQ&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>Seeking Alpha, 16 hours ago</sub>  
  The People's Bank of China added more gold to its reserves in November, extending its buying streak to 25 straight months, while bullion prices fell to...
- [Markets turn cautious ahead of the Federal Reserve's decision, with gold edging lower.](https://www.google.com/goto?url=CAESpQEBxCJF1xvx4RSPCF39xzz6WcJg2ELBH7Xq-6InszOma3hRmlTqP5iLpY6tkc7xmqlxYblDN_j9VfPS0WIieYl3_moptYJweGXUsfgZyPPZ1wvi1rFWSuoHzcpP5mmrjU7Z76z5Tc2QDBZbyCbGsxhepMs2AP0JHPRyESNsibpbwoCWX4q2bBEK5BT24YfyvgQrHQERRdFawdLwxIOubexA7V_RHiA&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>Moomoo, 11 hours ago</sub>  
  Duringthe Asian session on Tuesday, spot gold traded near $3780, halting a three-day winning streak as prices retreated from two-week highs,...
- [Gold And Silver Pull Back As The Fed’s Next Move Looms](https://www.google.com/goto?url=CAESjgEBxCJF18Sk_bt-yvOEj3mfXpEK-BZqYp_u8htI2wYLcd6CUkddC-CfOvP7G1PzTfsPtfMsQWESicfV39aQ_X5f0rU9W94IpW2VjbaHGpYNvaYW6y-HmmftvQX2cFQazu-AjirdbaPCQFxnYk_pVNW5CDamwfYIZ2dUXRjciZMDkxbb15cwxBbAr5T_j3ST&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  Gold and silver gave back part of last week's gains early Monday as investors turned their attention to the Federal Reserve. For now, traders still expect...
- [Gold And The Macro Into FOMC, & Into 2027 (NYSEARCA:GLD)](https://www.google.com/goto?url=CAESjwEBxCJF12c7pf0vzzeankMgyJPWrFo7WGzUVOUINu44YhfWoMMjtrmKkUg7HjdOOrII3S4GMvxWcYOtflMCSxY03dLYoRnzZtih9n2UfOFjqAjcmCe9o4yvQj2RrZ1PhawiGUPFqQyv4lR7wi93N3zAaagyFeFXpUhiYk2mMSRQ0bOgdvJR3URftpnqAihHMw&gsessionid=oewPLQrST1hSf64lwbow2AfZ1x3O1AkWtX91pO6MLYGy_Vr8Nq-OwQ)  
  <sub>Seeking Alpha, 24 hours ago</sub>  
  The Fed and Treasury appear to be flattening the yield curve, setting the stage for a potential return to inflationary policy in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 346.96 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 342.55 (+1.3%), 50d 362.28 (-4.2%), 200d 398.92 (-13.0%); 50d below 200d
Momentum: RSI(14) 48.7 | MACD -6.377 vs signal -9.088 (histogram 2.711)
Returns: 1d +0.2% | 5d +4.9% | 1m -6.9% | 3m -14.0%
52-week range: 322.87 - 495.90 (now 13.9% of the way up)
Volatility: ATR(14) 7.20 (2.1% of price) | annualised 20d 30.3%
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
Cost of holding this fund instead of gold itself: 0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -14.0%, commodity -14.8%, gap +0.8% | 6 months: fund -11.2%, commodity -11.3%, gap +0.1% | 12 months: fund -10.2%, commodity -10.4%, gap +0.2%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d
Shares outstanding: 260.30M | fund size: 90.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold & Silver ETFs Decline as IT, Defence Funds Rise](https://hdfcsky.com/news/gold-silver-etfs-slip-on-tuesday-it-defence-funds-gain-dec-8-2026)  
  <sub>HDFC Sky, 8 hours ago</sub>  
  Gold and silver ETFs fell on Tuesday, with most bullion funds in the red, while all IT and defence ETFs gained and liquid ETFs remained steady.
- [Silver Rate Today 08 Dec 2026 - Live Silver Prices Per 10gm & kg](https://www.kotakneo.com/silver-rates/)  
  <sub>Kotak Neo, 2 hours ago</sub>  
  Silver is an ideal investment option for people seeking an affordable entry into precious metals. To know more about their suitability, here's a quick look...
- [Gold and Silver Rise Again... What Will It Take for a Long-Term Rebound?](https://www.google.com/goto?url=CAEScQHEIkXXgg8E9r9dOL7KnB87qJQGOW3cnHnz8BDgpv2MmMK94l5VjWaeVOrOTBcP4P4qY6otpfphMMtvN0rs6oLmgB_AlnmLvbw6L3paeDNvBe92jENcIIDwEmK5mTn0wcPR16CVojydpeTNanYJrULd&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>아시아경제, 17 hours ago</sub>  
  Silver ETFs rise 6%, gold ETFs around 2% U.S. employment data falls short, lowering rate-hike odds "Room for a medium- to long-term rebound if tightening...
- [Silver Rate Today in Jammu (08 Dec 2026)](https://www.google.com/goto?url=CAESfAHEIkXXoBnMlB2TP_T1GSZ846bGlm03BwC8Ts2rjbtJfNvmNc1L2Fn8QoMcULZFedSlwjeQiCkX_qaZoOGrZEjuCQxoUh5qtC-e6qU706K5t-3lOvF3i0Rmx03fQfuQ1HYnRtFdQoR8eYZYjphgpwkrbQyCVr6AY8HgLYc&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>Kotak Neo, 7 hours ago</sub>  
  Today's silver price in Jammu is ₹1,91,900/kg or ₹1,919/10g. Retail rates can vary with purity, market movements, demand, GST, and dealer charges.
- [Will Silver Get Back to $100 in 2027?](https://www.google.com/goto?url=CAESlQEBxCJF1_WGF_PJaRWlEwK5tZtAmVt0iRcvqORawR0uYg8dtjDofaMQNN0xa_vibinLezTc2LbAPyvLcPubmgViQZ8VYSQbtfPmNEzKTwgZ0PhJxtRNtFkp6pOyqR8J_36HPrLzspDgbOgQ6DbkswwGYaFQWKcp1v9XUTC1khfZQOqinfoXInaPXb9BGM-9uKHcxhsFOA&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>Yahoo Finance, 5 hours ago</sub>  
  Silver started 2026 on a tear, reaching record highs. However, that didn't last long, as it began to free-fall in late January.
- [iShares Silver Trust (SLV) options chain](https://www.google.com/goto?url=CAESkgEBxCJF19758QfkgRpeVBW7pbzm8R6LSdRYskV-x2tksb-y9RMSzoykyAzfMSzaFid6HrRfpqZxAMlA5X-33l7j1yEQ-Jxk2NrMSSih-ERNw039u5CpxRmbpZ3ujsNMxhS3nvTYxFDrk9jWAOaJ5Khk2HnXC0ip0-ZpgQJ_j4GIJKGGVjsMWzLOmQ5rm_PHNz_pDQ&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>Yahoo Finance Australia, 19 hours ago</sub>  
  Contract name, Last trade date (GMT-5), Strike, Last price, Bid, Ask, Change, % change, Volume, Open interest, Implied volatility...
- [Silver Bow Mining Appoints Anne Hayes as CFO](https://www.google.com/goto?url=CAESmwEBxCJF1_S-VaczFGb9z0bxE2O9WrIPT2lyO71PRM9STtx_HzOzWulVwo9NPBrrHm6Qwo2zeBLzhTKzkIx537VgIzoCGqPuhoPWEiRfp0AwNg6LTQqGE3SrizCBooVO5p-Rgm-t9EDXY8Ws_zfZrbv52RNCezhsvkW_Rj62LApWx0Z0b4VZYDkX7gGrqowrVrkxpIrXLplWj0LT6Q&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>TipRanks, 16 hours ago</sub>  
  An announcement from Silver Bow Mining Corp. ( ($SBMT) ) is now available. Silver Bow Mining is advancing exploration efforts in Butte, Montana,...
- [Adonis Assigned Earn-In Rights for Sala Silver-Zinc Project in Sweden](https://www.google.com/goto?url=CAEStAEBxCJF1zMwJ8n-hmfAtEuSGPeo0eBra6fcmjDKIlKx3dv4NkBa6SRUa9DJcki7omFQW7mGiKPXaK9GGK7htEzWqB3ODeWf-9sMMlALELgXhcIfgnASr3q5FwR-wqB_jtkH9DdoKBhTSqP8MXdjQYhSUnTslYBvDSc66dKDzcAqji3leUdA2RWduVsE5KEg8zsvgPpG7QRDErKaTxrP33K6yGobKvP7UOun8QyVZLCIu35vtfw&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>TipRanks, 16 hours ago</sub>  
  The latest announcement is out from Adonis Minerals Corp. ( ($TSE:ADON) ). Adonis Minerals Corp. is party to an earn-in arrangement for the Sala silver-zinc...
- [Gold and Silver](https://www.google.com/goto?url=CAESbwHEIkXXpAqrKK6i1d99QVXBtlOv5feNU59XJ0X-IzFPdYah9o30W0ftR3NbdBAFg7KUL72s4O_zpTqbuESnDh4bQ-Arxyn2ijMxKpEe2RVnqg1BH2j7MooN7O8QMuF4xUrTezYFQrZCRiWoTv3Xyg&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>Gold Eagle, 9 hours ago</sub>  
  Global central banks added a net 321 metric tons of gold in Q3 2026—up 42% year-over-year and marking their fastest quarterly buying pace since late 2024,...
- [Silver at $45.67: TD Securities Maps a 2027 Detour Through $40 Before a $60 Finish](https://www.google.com/goto?url=CAES0gEBxCJF1-BfUrkop3r1ZxnbD72W8LZ3Y7i-unkUkBeHK6nA9kQohBkWd48ksZNLuAPpl0k0t8BiRr5a3L3dQndnYp6nAyEV7i1ee27fKtPmiLMgC4AkYFtRxntRWHlIYNnbRwTCUp3B1l-s8x2CS1QQGuxDD81cpXS6pAMyc0287JlTN_wFyiZXLwdneAFkIFE7AY_HZSK4YiOKxavSDHEWIVK5XfUvxUwm-Vw7zsA_Dt4SEvmESnr5Ncn2HBnKN9NP_G7bKEwCLCe2quzxA7BVHPw&gsessionid=T-g5OJbzt4WM1aTvYNtaNZXiP6cqWU_Rq4RD7FcxTStZ2hqs4dbifQ)  
  <sub>ad-hoc-news.de, 3 hours ago</sub>  
  TD Securities forecasts silver dipping to $40 in H1 2027 before a rally to $60, with ETF inflows of at least 45 million ounces driving the rebound.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.94 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 41.01 (-0.2%), 50d 46.92 (-12.8%), 200d 59.26 (-30.9%); 50d below 200d
Momentum: RSI(14) 43.5 | MACD -1.875 vs signal -2.504 (histogram 0.629)
Returns: 1d +0.1% | 5d +4.9% | 1m -12.7% | 3m -32.6%
52-week range: 36.84 - 105.60 (now 6.0% of the way up)
Volatility: ATR(14) 1.62 (4.0% of price) | annualised 20d 54.8%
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
Cost of holding this fund instead of silver itself: -0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -32.6%, commodity -33.3%, gap +0.7% | 6 months: fund -30.6%, commodity -30.4%, gap -0.2% | 12 months: fund -22.7%, commodity -22.4%, gap -0.3%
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
Share count change: 1 week: -12.0% (-3.11B) over 7d | 1 month: +5.6% (1.21B) over 31d
Shares outstanding: 557.89M | fund size: 22.84B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.21 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 26.03 (+0.7%), 50d 26.42 (-0.8%), 200d 25.52 (+2.7%); 50d above 200d
Momentum: RSI(14) 50.7 | MACD 0.034 vs signal -0.038 (histogram 0.073)
Returns: 1d -0.1% | 5d -1.5% | 1m +3.5% | 3m -5.2%
52-week range: 21.71 - 28.14 (now 70.0% of the way up)
Volatility: ATR(14) 0.29 (1.1% of price) | annualised 20d 16.4%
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
Cost of holding this fund instead of soybeans itself: -0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -5.2%, commodity -2.7%, gap -2.5% | 6 months: fund +8.8%, commodity +13.2%, gap -4.4% | 12 months: fund +13.8%, commodity +14.0%, gap -0.2%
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
Share count change: 1 week: -3.5% (-1.34M) over 7d | 1 month: -7.8% (-3.17M) over 31d
Shares outstanding: 1.43M | fund size: 37.45M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [My Research](https://www.bespokepremium.com/interactive/posts/think-big-blog/bitcoin-etf-ibit-trades-below-first-day-close)  
  <sub>Bespoke Investment Group, 22 hours ago</sub>  
  Back on 1/10/2024, eleven spot Bitcoin ETFs were granted approval to begin trading, so all of them did on the following day (1/11/24).
- [Bitcoin ETF Trades Below First-Day Close](https://seekingalpha.com/article/4975556-bitcoin-etf-trades-below-first-day-close)  
  <sub>Seeking Alpha, 19 hours ago</sub>  
  IBIT closed at $26.63/share on 1/11/24. It rallied to a record high of $71.29 on 10/6/25. We've seen a full round-trip of that gain as IBIT traded below its...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.13 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 10.12 (+0.1%), 50d 10.13 (-0.0%), 200d 10.81 (-6.3%); 50d below 200d
Momentum: RSI(14) 51.3 | MACD -0.014 vs signal -0.015 (histogram 0.001)
Returns: 1d +3.2% | 5d +2.7% | 1m +8.3% | 3m +0.4%
52-week range: 9.00 - 16.90 (now 14.3% of the way up)
Volatility: ATR(14) 0.43 (4.3% of price) | annualised 20d 57.4%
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
Cost of holding this fund instead of natural gas itself: -6.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund +0.4%, commodity +27.9%, gap -27.5% | 6 months: fund -11.1%, commodity +15.0%, gap -26.0% | 12 months: fund -38.1%, commodity -31.7%, gap -6.4%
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
Share count change: 1 week: -11.8% (-61.55M) over 7d | 1 month: -16.5% (-90.83M) over 31d
Shares outstanding: 45.34M | fund size: 459.22M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Dow, S&P 500 Futures, Nasdaq Futures Slip As Fed Rate Decision, 23-Hour Trading Launch, Nvidia Fallout Set Week’s Agenda: MSTR, GLXY, IONQ, USO In Focus](https://de.tradingview.com/news/stocktwits:7300417a9094b:0-dow-s-p-500-futures-nasdaq-futures-slip-as-fed-rate-decision-23-hour-trading-launch-nvidia-fallout-set-week-s-agenda-mstr-glxy-ionq-uso-in-focus/)  
  <sub>TradingView, 6 hours ago</sub>  
  U.S. stock futures were trading lower late Sunday as five major U.S. exchanges began a 23-hour, five-day trading schedule at 9 p.m. ET.
- [Crude oil falls for third straight session as resilient supply outweighs attacks on shipping](https://seekingalpha.com/news/4680173-crude-oil-falls-for-third-straight-session-as-resilient-supply-outweighs-attacks-on-shipping)  
  <sub>Seeking Alpha, 14 hours ago</sub>  
  Crude oil fell nearly 2%, settling lower for the third consecutive session, as resilient oil exports from the Middle East continued to outweigh escalating...
- [USO Feb 2027 235.000 put (USO270219P00235000) Seasonal returns chart](https://www.google.com/goto?url=CAESfgHEIkXX5Kr56-4Nk0GH0eHL_Dx6sXYryblNum8EFaOzwh0ZtphoQ05pVYkvlOX_Q8OmtsTcsi1AEtdthlrpCBsFqeH3EqbJXKYJca5Fxjrw76rx859bjURXaQCpf7KTKzIJdQLc5ZDXaXQEW-wiEwpm3rFfO464zndah9sYcA&gsessionid=DvF66nlnKWVYnIgrD5eMojDNEbsaHzvwe-xO917CIs2-5-_FQbDkZQ)  
  <sub>Yahoo Finance UK, 23 hours ago</sub>  
  USO Feb 2027 235.000 put (USO270219P00235000) seasonal returns chart provides the mean and median returns by month to inform your investment strategy.
- [U.S. diesel prices drop below $5.50/gal for first time since August (USO:NYSEARCA)](https://www.google.com/goto?url=CAESowEBxCJF1_LQfTPFIJq1VJZohOfmnUhM3wEi7sy3TEOGiytAIYAfiQRFeD2Qb9h9cGgYxaQSb6_TFmEDt8xGg4elrh17jhH3EQRPjaI6iOv0fq78TFCsJU-jGTVmnJFD5yLL1JTE6trOwssvtxgnleQ0yDl109QijptLePWUU9sr7C_xOUjn_PweI2TTqSTN6KARv1OoeLtt18Q8nDkjHjUvYf6v&gsessionid=DvF66nlnKWVYnIgrD5eMojDNEbsaHzvwe-xO917CIs2-5-_FQbDkZQ)  
  <sub>Seeking Alpha, 23 hours ago</sub>  
  US retail diesel prices fell below $5.50/gal for the first time since August, down more than $1 from the all-time high set in September, although still well...
- [‘No to More Death. No to Higher Gas Prices’: Rashida Tlaib Slams $1.5 Trillion Iran War Ask as Trump Thre](https://www.google.com/goto?url=CAES-gEBxCJF18U9xKLeSMiu3sEHr6VykFYybqq2vCz9VzxTeOCPMsXGeNKzBPmZEBAxIt_Z-EzXNx7FW3uTegqeTiYSRoGqNAA92itoZFy23wTCCmX0aXD0fky6iz3-ctgAqqCXMec7s-9UqmZN5DhvsIjqD_8d43TkxF7W56hdacjQ5VfdKVzuav4CFUuwadoaj8TyUDVMxwA7aRf-LuZDxp_WE0bMmv69_qLOOy9g7e_m7Yb4htOtvQcA21vlrU5y2Ai2tRRupC2at7KN_KyWza0E6B5E-08h2nxMVQ14qZAGs__Q295i0WlINU3G3LbpT6X5yQFI7MZHxJci&gsessionid=DvF66nlnKWVYnIgrD5eMojDNEbsaHzvwe-xO917CIs2-5-_FQbDkZQ)  
  <sub>Benzinga, 9 hours ago</sub>  
  Rashida Tlaib rejects Trump's $1.5T Iran war funding, citing elevated gas costs and other issues faced by Americans.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 136.44 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 139.61 (-2.3%), 50d 148.61 (-8.2%), 200d 132.50 (+3.0%); 50d above 200d
Momentum: RSI(14) 41.9 | MACD -3.164 vs signal -3.376 (histogram 0.212)
Returns: 1d +0.7% | 5d -5.0% | 1m -8.1% | 3m -9.0%
52-week range: 66.17 - 169.53 (now 68.0% of the way up)
Volatility: ATR(14) 4.58 (3.4% of price) | annualised 20d 38.9%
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
Direction: money coming in (1 month)
Share count change: 1 week: -1.4% (-26.11M) over 7d | 1 month: +5.7% (102.95M) over 31d
Shares outstanding: 13.89M | fund size: 1.90B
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
US Treasury yields: 3-month 4.26% (+0.05 on the week) | 5-year 4.82% (-0.06 on the week) | 10-year 4.98% (-0.07 on the week) | 30-year 5.34% (-0.08 on the week)
Yield curve, 10-year minus 3-month: +0.73 points -- upward sloping (normal)
US dollar index: 104.74 (+0.02 on the week)
Volatility (VIX): 22.46 (+3.2 on the week) -- elevated
Latest US data: inflation 3.7% (2026-09-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-11-28)
Policy and expectations: Fed target 4.00% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.79% vs Fed target 3.75-4.00% -- the bond market prices about 4 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 21.06 (bar of 2026-12-08), from 501 daily bars
Trend: vs 20d SMA 21.50 (-2.1%), 50d 22.69 (-7.2%), 200d 23.64 (-10.9%); 50d below 200d
Momentum: RSI(14) 35.1 | MACD -0.401 vs signal -0.452 (histogram 0.051)
Returns: 1d +0.0% | 5d -2.1% | 1m -3.1% | 3m -19.9%
52-week range: 19.88 - 28.00 (now 14.5% of the way up)
Volatility: ATR(14) 0.37 (1.8% of price) | annualised 20d 22.3%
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
Cost of holding this fund instead of wheat itself: -6.3% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -19.9%, commodity -18.4%, gap -1.5% | 6 months: fund -5.9%, commodity -0.8%, gap -5.1% | 12 months: fund +1.7%, commodity +8.0%, gap -6.3%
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
Share count change: 1 week: -9.2% (-21.05M) over 7d | 1 month: -7.3% (-16.40M) over 31d
Shares outstanding: 9.92M | fund size: 208.90M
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

