# Daily report

**29 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 74 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 3 | 13 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 3 | 38 |
| Commodities | 9 | 0 | 0 | 9 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| India (INDA) · Sector or country | **Stop raised.** Reached +1.10R; too small to split, so only the stop moved. Stop-loss raised 52.67 → 52.42. |
| Argentina (ARGT) · Sector or country | **Holding.** +0.32R, holding 74 shares. Stop-loss 70.80. |
| ASML (ASML) · Company | **Holding.** +0.58R, holding 2 shares. Stop-loss 1288.35. |
| Elbit Systems (ESLT) · Company | **Holding.** +2.30R, holding 5 shares. Stop-loss 814.88. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.74R, holding 1 shares. Stop-loss 184.05. |
| US media and communication (XLC) · Sector or country | **Holding.** +2.46R, holding 44 shares. Stop-loss 113.48. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Why ASML Holding Stock Triumphed Today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66c3d0e4013935ced1c90f0b93a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2fwhy-asml-holding-stock-triumphed-today%2far-AA2kvyLt&c=18410799143222364574&mkt=en-us)  
  <sub>The Motley Fool on MSN, 21h ago</sub>  
  A pronouncement by the President was enough to juice the stock and numerous peers in the semiconductor space.
- [ASML has more to lose in China than chipmaking equipment sales](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66c3d0e4013935ced1c90f0b93a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fasml-has-more-to-lose-in-china-than-chipmaking-equipment-sales%2far-AA2kx51P&c=12600541578209657133&mkt=en-us)  
  <sub>Barchart on MSN, 13h ago</sub>  
  The U.S. government's efforts to restrict the sale of artificial intelligence (AI) chips to China are causing some headaches for one of Europe's most important technology companies. President Donald ...
- [S&P 500, Nasdaq Futures Slip As Geopolitics Take Centerstage — BE, NVDA, ASML, AAPL, IONQ In Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66c3d0e4013935ced1c90f0b93a&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fs-and-p-500-nasdaq-futures-slip-as-geopolitics-take-centerstage-be-nvda-asml-aapl-ionq-in-focus%2fcNdwBrIRaaS&c=5100135119881174724&mkt=en-us)  
  <sub>Stocktwits, 22h ago</sub>  
  The S&P 500 and Nasdaq indices ended lower on Monday amid escalating trade tensions between the U.S. and China over chip exports, coupled with fresh risks arising from U.S. airstrikes on Cuba.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,391.96 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 1,341.69 (+3.7%), 50d 1,428.56 (-2.6%), 200d 1,591.91 (-12.6%); 50d below 200d
Momentum: RSI(14) 51.7 | MACD -8.646 vs signal -24.113 (histogram 15.467)
Returns: 1d -0.7% | 5d -1.2% | 1m +5.0% | 3m -24.1%
52-week range: 1,066.00 - 1,989.44 (now 35.3% of the way up)
Volatility: ATR(14) 54.03 (3.9% of price) | annualised 20d 50.3%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 536.49B
Valuation: trailing P/E 34.25 | forward P/E 21.73 | P/B 1,195.20 | PEG n/a
Profitability: profit margin 34.1% | operating margin 38.6% | ROE 65.6%
Growth (YoY): revenue +55.2% | earnings +135.9%
Balance sheet: debt/equity 8.9% | free cash flow 10.37B
Risk: beta 1.37 | short interest 0.8% of float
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
Consensus: strong_buy (mean 1.37 on a 1=strong buy to 5=strong sell scale, 17 analysts)
Ratings: 7 strong buy, 31 buy, 2 hold, 1 sell, 0 strong sell
Price target: mean 1,962.95 (+41.0% vs last close), range 826.27 - 2,807.40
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

- [Why Caterpillar Is More Than A Data-Center Power Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c676a1eb46aca4539907798aa492&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwhy-caterpillar-more-data-center-131016679.html&c=865836129211555314&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  It's easy to think of Caterpillar today as a maker of power equipment for data centers, and that is what management talked up on its October 29 call. Sales of its power-generation equipment to end ...
- [Caterpillar just got a painful reminder of the risks of the AI boom](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c676a1eb46aca4539907798aa492&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fcaterpillar-just-got-a-painful-reminder-of-the-risks-of-the-ai-boom%2far-AA2ktRsY&c=18237478377723696669&mkt=en-us)  
  <sub>The Motley Fool on MSN, 28h ago</sub>  
  This is a perfect example of what investors need to consider with their investing thesis.
- [Should You Pick Caterpillar Stock Over Its Competitors?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c676a1eb46aca4539907798aa492&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fpick-caterpillar-stock-over-competitors-171735726.html&c=6383324283296196996&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  Caterpillar keeps more of each sales dollar as operating profit than five other equipment makers, and only one of them grew sales faster. Yet its shares cost less per dollar of earnings than Deere's ...
- [Caterpillar CFO Kyle Epley Adds 24 Phantom Stock Units on December 24, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c676a1eb46aca4539907798aa492&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2fcaterpillar-cfo-kyle-epley-adds-24-phantom-stock-units-on-december-24-2026&c=8516053332519688718&mkt=en-us)  
  <sub>Kalkine Media, 28h ago</sub>  
  On December 28, 2026, Kyle Joseph Epley, Chief Financial Officer of Caterpillar Inc., submitted a Form 4 revealing his acquisition of phantom stock units on December 24, 2026, as part of the company's ...
- [Jefferies' Stephen Volkmann on the road ahead for Caterpillar](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c676a1eb46aca4539907798aa492&url=https%3a%2f%2fwww.cnbc.com%2fvideo%2f2026%2f12%2f28%2fjefferies-stephen-volkmann-on-the-road-ahead-for-caterpillar.html&c=5648501196763629765&mkt=en-us)  
  <sub>CNBC, 25h ago</sub>  
  Overtime' to discuss Caterpillar shares and if the stock is offering an opportunity or a warning of what's to come.
- [Caterpillar Shares Decline as Market Evaluates Recent Industrial Trends](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c676a1eb46aca4539907798aa492&url=https%3a%2f%2fnews.jkn.co.kr%2feditions%2fenglish%2fpost%2f1205045&c=9183217854657517664&mkt=en-us)  
  <sub>JKN News, 29h ago</sub>  
  Caterpillar shares fell by 0.98% to close at $583.03 as investors scrutinized the sustainability of the company's growth and its investments in automation.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 585.49 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 568.49 (+3.0%), 50d 595.72 (-1.7%), 200d 782.44 (-25.2%); 50d below 200d
Momentum: RSI(14) 52.6 | MACD -3.015 vs signal -10.608 (histogram 7.593)
Returns: 1d -0.1% | 5d +0.7% | 1m +4.2% | 3m -29.2%
52-week range: 510.45 - 1,064.90 (now 13.5% of the way up)
Volatility: ATR(14) 18.31 (3.1% of price) | annualised 20d 42.4%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 267.92B
Valuation: trailing P/E 22.98 | forward P/E 18.19 | P/B 12.47 | PEG n/a
Profitability: profit margin 15.2% | operating margin 18.8% | ROE 56.1%
Growth (YoY): revenue +17.3% | earnings +46.1%
Balance sheet: debt/equity 210.4% | free cash flow 3.97B
Risk: beta 1.65 | short interest 2.6% of float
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
Ratings: 3 strong buy, 15 buy, 10 hold, 1 sell, 0 strong sell
Price target: mean 774.76 (+32.3% vs last close), range 575.00 - 1,013.00
Recent rating changes:
  - 2026-11-18 DA Davidson: main, Neutral -> Neutral
  - 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - 2026-11-02 Freedom Broker: main, Buy -> Buy
  - 2026-11-02 DA Davidson: main, Neutral -> Neutral
  - 2026-10-30 JP Morgan: main, Overweight -> Overweight
  - 2026-10-30 Citigroup: main, Buy -> Buy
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

- [KTOS vs. ESLT: Which Defense Stock Offers Better Growth Potential?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6788ed34c959ef11958758c5d87&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fktos-vs-eslt-defense-stock-113000556.html&c=6645396121653177868&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Kratos Defense and Elbit Systems pursue defense growth through unmanned technologies and global military modernization, with contrasting valuations and profitability.
- [Elbit Systems stock: SCD selected for NIS 220 million photonics center](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6788ed34c959ef11958758c5d87&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2felbit-systems-stock-scd-selected-for-nis-220-million-photonics-center%2f70706488&c=15877937903040898618&mkt=en-us)  
  <sub>Ad Hoc News, 29h ago</sub>  
  Elbit Systems stock drew investor attention on December 28 after Semiconductor Devices (SCD), jointly owned by Elbit Systems and Rafael Advanced Defense Systems, was selected to operate Israel's ...
- [埃尔比特系统收涨0.21%，成交额7659.05万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6788ed34c959ef11958758c5d87&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuis9947305.shtml&c=14040733327645091085&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，埃尔比特系统（ESLT）收涨0.21%，报835.7美元，成交额7659.05万美元，市值391.51亿美元。 公司最新财报显示，季度营收22.52亿美元，同比增长17.2%；净利润1.78亿美元，同比增长33.39%。 公司简介 该公司开发并提供一系列用于国防、国土安全和商业航空应用的空中、陆地和海军系统及产品。该公司的系统和产品安装在新平台上，同时也执行平台现代化项目。此外，该公 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 838.85 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 792.50 (+5.8%), 50d 749.58 (+11.9%), 200d 784.04 (+7.0%); 50d below 200d
Momentum: RSI(14) 67.1 | MACD 33.744 vs signal 30.835 (histogram 2.908)
Returns: 1d +0.4% | 5d -2.1% | 1m +22.4% | 3m +19.3%
52-week range: 577.71 - 1,014.33 (now 59.8% of the way up)
Volatility: ATR(14) 22.12 (2.6% of price) | annualised 20d 23.1%
Volume: 0.09x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 39.33B
Valuation: trailing P/E 59.12 | forward P/E 41.18 | P/B 8.60 | PEG n/a
Profitability: profit margin 7.7% | operating margin 9.7% | ROE 15.8%
Growth (YoY): revenue +17.2% | earnings +32.1%
Balance sheet: debt/equity 22.6% | free cash flow 362.77M
Risk: beta -0.38 | short interest 1.0% of float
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
Consensus: hold (mean 2.60 on a 1=strong buy to 5=strong sell scale, 5 analysts)
Ratings: 0 strong buy, 1 buy, 4 hold, 0 sell, 0 strong sell
Price target: mean 863.80 (+3.0% vs last close), range 739.00 - 945.00
Recent rating changes:
  - 2026-11-18 JP Morgan: main, Neutral -> Neutral
  - 2026-10-05 Jefferies: main, Hold -> Hold
  - 2026-08-19 JP Morgan: main, Neutral -> Neutral
  - 2026-06-24 Jefferies: main, Hold -> Hold
  - 2026-05-27 Jefferies: main, Hold -> Hold
  - 2026-05-27 JP Morgan: main, Neutral -> Neutral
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
Net: +0 shares | insiders hold 19,297,530 shares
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

- [Somebody just bought a ton of GOOGL call options - an unusual 2-year bet](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66de06a4b1b84234ec0535f4c0e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fsomebody-just-bought-a-ton-of-googl-call-options-an-unusual-2-year-bet%2far-AA2kup7u&c=5600548639083175201&mkt=en-us)  
  <sub>Barchart on MSN, 28h ago</sub>  
  An institutional investor just spent over $6.1 million on Alphabet, Inc. (GOOGL) call options with a 77.5% exercise price expiring in two years. That is a massive bullish bet on GOOGL. Will it work?
- [What's going on with Alphabet stock Monday?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66de06a4b1b84234ec0535f4c0e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwhats-going-on-with-alphabet-stock-monday%2far-AA2kuoce&c=6830849105275457612&mkt=en-us)  
  <sub>Benzinga on MSN, 30h ago</sub>  
  Alphabet Inc. (NASDAQ:GOOGL) (NASDAQ:GOOG) stock fell Monday as looming U.S. chip export restrictions and concerns about returns on artificial intelligence spending weighed on technology stocks. The ...
- [Alphabet Inc. Class A Common Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66de06a4b1b84234ec0535f4c0e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fgoogl-stock&c=5687806610981663614&mkt=en-us)  
  <sub>Business Insider, 8h ago</sub>  
  Latest quote: 289.77-0.39 (-0.13%) No data available Try again later Alphabet is a holding company that wholly owns internet giant Google. The California-based company derives slightly more than three ...
- [Google AI Catches Up With OpenAI and Anthropic Again: Can It Regain Wall Street’s Favor in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66de06a4b1b84234ec0535f4c0e&url=https%3a%2f%2fwww.tradingkey.com%2fanalysis%2fstocks%2fus-stocks%2f262363845-alphabet-closes-ai-gap-openai-anthropic-googl-goog-tradingkey&c=3214530834133294341&mkt=en-us)  
  <sub>tradingkey, 15h ago</sub>  
  TradingKey - Following delays in AI model releases, the loss of core technical talent, and slowing growth in its search business, Google parent company Alphabet (GOOGL) reasserted strong AI ...
- [The Best Quantum Computing Stock to Buy With $500 Right Now](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66de06a4b1b84234ec0535f4c0e&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f28%2fthe-best-quantum-computing-stock-to-buy-with-500-right-now%2f&c=4493993077117955227&mkt=en-us)  
  <sub>The Motley Fool, 31h ago</sub>  
  Pure-play quantum stocks can swing wildly, but I think $500 in Alphabet buys a stake in a leading quantum research effort backed by one of the most profitable businesses in tech.
- [Alphabet vs. Microsoft: Here's the Better Artificial Intelligence (AI) Stock to Buy With $10,000 Right Now](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66de06a4b1b84234ec0535f4c0e&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2falphabet-vs-microsoft-here-s-the-better-artificial-intelligence-ai-stock-to-buy-with-10-000-right-now%2far-AA2kxkST&c=18220189363491535429&mkt=en-us)  
  <sub>The Motley Fool on MSN, 11h ago</sub>  
  Alphabet and Microsoft are leading the AI race, and the winner comes down to whether you value growth or cash flow.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 289.25 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 283.19 (+2.1%), 50d 290.42 (-0.4%), 200d 333.77 (-13.3%); 50d below 200d
Momentum: RSI(14) 52.9 | MACD -0.267 vs signal -2.931 (histogram 2.664)
Returns: 1d -0.3% | 5d -0.3% | 1m +5.2% | 3m -15.2%
52-week range: 262.57 - 402.62 (now 19.0% of the way up)
Volatility: ATR(14) 8.28 (2.9% of price) | annualised 20d 31.6%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.56T
Valuation: trailing P/E 15.12 | forward P/E 18.70 | P/B 5.39 | PEG n/a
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
Consensus: strong_buy (mean 1.41 on a 1=strong buy to 5=strong sell scale, 56 analysts)
Ratings: 11 strong buy, 43 buy, 7 hold, 0 sell, 0 strong sell
Price target: mean 393.44 (+36.0% vs last close), range 300.00 - 500.00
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [HDFC Group Stock Shows Signs of Bearish Momentum as Descending Triangle Signals Breakdown](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2ftradebrains.in%2fpremium%2fhdfc-group-stock-shows-signs-of-bearish-momentum-as-descending-triangle-signals-breakdown-12960443&c=9372576281188414861&mkt=en-us)  
  <sub>Trade Brains, 10h ago</sub>  
  Financial Services stock breaks below Rs. 495, forming a descending triangle breakdown and trades below key moving averages, indicating ongoing selling pressure.
- [Ashok Leyland, Tata Motors PV, Indus Towers, Coal India hit 52-week lows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.business-standard.com%2fmarkets%2fnews%2fashok-leyland-tata-motors-pv-indus-tower-coal-india-hit-52-week-lows-126122900610_1.html&c=17180410084593048250&mkt=en-us)  
  <sub>Business Standard, 12h ago</sub>  
  Bata India, Cochin Shipyard, Container Corporation, NMDC, HDB Financial, Godfrey Phillips, Hindustan Copper, IRB Infra were among 17 stocks from the BSE 500 index to hit 52-week lows on Tuesday.
- [Markets Rise, But HDB Financial Services Ltd Slides to All-Time Low Amid Stock-Specific Sell-Off](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.marketsmojo.com%2fnews%2fstocks-in-action%2fhdb-financial-services-ltd-hits-all-time-low-amidst-prolonged-downtrend-4308780&c=3296545825775737844&mkt=en-us)  
  <sub>marketsmojo, 18h ago</sub>  
  Despite a broadly positive market environment, HDB Financial Services Ltd has succumbed to a sharp decline, hitting a fresh all-time low of Rs 491.5 on 29 Dec ...
- [HDFC Bank: US court appoints Dutch fund as lead plaintiff in class action suit](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2fother%2fhdfc-bank-us-court-appoints-dutch-fund-as-lead-plaintiff-in-class-action-suit%2far-AA2kxdia&c=17517072204726920459&mkt=en-us)  
  <sub>Business Today on MSN, 11h ago</sub>  
  HDFC Bank has rejected the allegations in the US lawsuit, describing the case as without merit and saying it intends to defend itself.
- [HDFC Bank US case: Dutch investment fund Achmea to lead securities fraud case](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fhdfc-bank-us-case-dutch-investment-fund-achmea-to-lead-securities-fraud-case%2far-AA2kxCxM&c=16137333220254906996&mkt=en-us)  
  <sub>ET Now on MSN, 10h ago</sub>  
  HDFC bank US case::A US bank gave a ruling on Decemeber 29, that Dutch investment fund Achmea would lead securities fraud case against HDFC bank.
- [India new issue-HDB Financial to issue near 2-year bonds, bankers say](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2findia-new-issue-hdb-financial-to-issue-near-2-year-bonds-bankers-say-ce7959d8d881f525&c=15874479410043292965&mkt=en-us)  
  <sub>MarketScreener, 12h ago</sub>  
  India new issue-REC to issue 5-year and 15-year bonds, bankers say RE Dec. 15 India new issue - Exim Bank accepts bids for over 5-year bonds, bankers say RE Dec. 15 India new issue-Edelweiss Rural to ...
- [HDFC Bank falls, annual streak at risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2fstock-markets%2fhdfc-bank-falls-annual-streak-at-risk%2farticle71867749.ece&c=2443307175300406017&mkt=en-us)  
  <sub>The Hindu BusinessLine, 10h ago</sub>  
  HDFC Bank shares fell 0.71% to ₹851.50 at noon on Tuesday on the National Stock Exchange (NSE), down ₹6.05 from the previous close of ₹857.55.
- [HDFC Bank shares fall over 14% so far in 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6716ffd4b61a1a86c50deee57aa&url=https%3a%2f%2fwww.newsbytesapp.com%2fnews%2fbusiness%2fhdfc-bank-shares-fall-over-14-so-far-in-2026%2ftldr&c=12406306890093199778&mkt=en-us)  
  <sub>NewsBytes, 10h ago</sub>  
  HDFC Bank shares dropped 0.71% to ₹851.50, risking a 12-year positive return streak as investor concerns mount over leadership and governance issues.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.60 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 28.36 (-2.7%), 50d 26.23 (+5.2%), 200d 24.84 (+11.1%); 50d above 200d
Momentum: RSI(14) 48.2 | MACD 0.415 vs signal 0.664 (histogram -0.248)
Returns: 1d -1.7% | 5d -3.4% | 1m -3.3% | 3m +21.9%
52-week range: 21.36 - 36.54 (now 41.1% of the way up)
Volatility: ATR(14) 0.54 (2.0% of price) | annualised 20d 21.4%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 142.02B
Valuation: trailing P/E 17.81 | forward P/E 19.07 | P/B 10.99 | PEG n/a
Profitability: profit margin 26.5% | operating margin 36.6% | ROE 11.0%
Growth (YoY): revenue +80.8% | earnings +21.3%
Balance sheet: debt/equity n/a | free cash flow n/a
Risk: beta 0.34 | short interest 0.8% of float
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
Price target: mean 31.80 (+15.2% vs last close), range 26.20 - 36.00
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

- [JPMorgan Prices Auto Callable Contingent Interest Notes Linked to Palantir Stock on Dec 31, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66e85c5473084f0de213752540f&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2fjpmorgan-prices-auto-callable-contingent-interest-notes-linked-to-palantir-stock-on-dec-31-2026&c=354826755179677975&mkt=en-us)  
  <sub>Kalkine Media, 25h ago</sub>  
  On December 28, 2026, JPMorgan Chase Financial Company LLC filed a Free Writing Prospectus revealing the key terms of Auto Callable Contingent Interest Notes tied to Palantir Technologies Inc.'s Class ...
- [AI-driven megadeals push global M&A above $5tn](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66e85c5473084f0de213752540f&url=https%3a%2f%2fwww.ft.com%2fcontent%2f42597b8f-3f5a-413d-ab12-3b95c2cda3ad%3fsyn-25a6b1a6%3d1&c=7781181489855642724&mkt=en-us)  
  <sub>Financial Times, 17h ago</sub>  
  Ben Wilson, co-head of North America M&A at JPMorgan Chase, said larger companies benefited from a “scale premium” in the eyes of investors, encouraging boards and management to think about growing by ...
- [JPMorgan Chase & Co. Files Initial Substantial Holding Notice in Bannerman Energy with 5.03% Stake](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66e85c5473084f0de213752540f&url=https%3a%2f%2fkalkine.com.au%2fnews%2fannouncements%2fjpmorgan-chase-co-files-initial-substantial-holding-notice-in-bannerman-energy-with-503-stake&c=14403593363167128470&mkt=en-us)  
  <sub>kalkine, 12h ago</sub>  
  Bannerman Energy Ltd (ASX:BMN) has received an initial substantial holding notice from JPMorgan Chase & Co. and its affiliates, disclosing a relevant interest of 12,017,611 votes, representing 5.03% ...
- [JPMorgan Chase & Co. Cuts Elsight Stake to 5.27% in Substantial Holder Change](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66e85c5473084f0de213752540f&url=https%3a%2f%2fkalkine.com.au%2fnews%2fannouncements%2fjpmorgan-chase-co-cuts-elsight-stake-to-527-in-substantial-holder-change&c=13076980618001481456&mkt=en-us)  
  <sub>kalkine, 12h ago</sub>  
  Elsight Ltd (ASX:ELS) has received a substantial holder notice from JPMorgan Chase & Co. and its affiliates disclosing that their voting power in the company has changed from 6.41% to 5.27%, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 311.31 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 308.57 (+0.9%), 50d 323.42 (-3.7%), 200d 326.38 (-4.6%); 50d below 200d
Momentum: RSI(14) 48.4 | MACD -4.126 vs signal -6.205 (histogram 2.078)
Returns: 1d -0.0% | 5d +1.8% | 1m -3.6% | 3m -7.1%
52-week range: 282.84 - 365.18 (now 34.6% of the way up)
Volatility: ATR(14) 5.64 (1.8% of price) | annualised 20d 21.9%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 826.72B
Valuation: trailing P/E 13.06 | forward P/E 12.16 | P/B 2.35 | PEG n/a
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
Price target: mean 369.96 (+18.8% vs last close), range 312.00 - 425.00
Recent rating changes:
  - 2026-12-08 Wells Fargo: main, Overweight -> Overweight
  - 2026-12-01 Jefferies: main, Hold -> Hold
  - 2026-11-30 Rothschild & Co: init, ? -> Buy
  - 2026-11-02 UBS: main, Buy -> Buy
  - 2026-10-15 Citigroup: main, Neutral -> Neutral
  - 2026-10-14 Truist Securities: main, Hold -> Hold
Institutional ownership: 75.6%
Largest holders: Blackrock Inc. (7.7%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.7%), Vanguard Portfolio Management LLC (2.7%), Morgan Stanley (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 1,583 shares in 6 transaction(s) | sold 5,000 shares in 2
Net: -3,417 shares (+0.0% of insider holdings) | insiders hold 11,180,116 shares
Distinct insiders: 0 buying, 1 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-09-10 LEOPOLD ROBIN (Officer): 2,500 shares, 882.03K
  - 2026-08-11 LEOPOLD ROBIN (Officer): 2,500 shares, 903.52K
(2 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Eli Lilly Is Probably “the Most Important Non-AI Stock.” Only About 10% of Eligible Americans Get Obesity Care, CEO Says](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6732858452481d901c396ee4928&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2feli-lilly-probably-most-important-112921214.html&c=4539191073062405625&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Key TakeawaysJim Cramer said Lilly CEO Dave Ricks told him in October that only about 10% of Americans eligible for obesity care were getting it, and as little as 3% worldwide. Analysts expect Lilly’s ...
- [Great news for Eli Lilly investors heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6732858452481d901c396ee4928&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fgreat-news-for-eli-lilly-investors-heading-into-2027%2far-AA2kxAxX&c=312600218070308694&mkt=en-us)  
  <sub>The Motley Fool on MSN, 10h ago</sub>  
  The company dominates the weight-loss drug space.
- [Eli Lilly poised for a 10th straight winning year: Here’s what happened in year 11 last time](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6732858452481d901c396ee4928&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2feli-lilly-poised-for-a-10th-straight-winning-year-here-s-what-happened-in-year-11-last-time%2far-AA2kv8kg&c=8196055798806560064&mkt=en-us)  
  <sub>Benzinga on MSN, 26h ago</sub>  
  Eli Lilly and Co. (NYSE:LLY) stock has not had a losing year since 2016. Unless it drops 20% by Thursday, it will close its 10th winning year in a row. The stock last enjoyed a similar run a ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,346.39 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 1,364.87 (-1.4%), 50d 1,366.03 (-1.4%), 200d 1,161.70 (+15.9%); 50d above 200d
Momentum: RSI(14) 47.3 | MACD -9.569 vs signal -6.232 (histogram -3.337)
Returns: 1d +0.0% | 5d +2.4% | 1m -3.3% | 3m +13.7%
52-week range: 851.21 - 1,443.50 (now 83.6% of the way up)
Volatility: ATR(14) 29.73 (2.2% of price) | annualised 20d 20.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.20T
Valuation: trailing P/E 43.70 | forward P/E 26.46 | P/B 29.80 | PEG n/a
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
Consensus: buy (mean 1.62 on a 1=strong buy to 5=strong sell scale, 30 analysts)
Ratings: 5 strong buy, 21 buy, 4 hold, 1 sell, 1 strong sell
Price target: mean 1,531.43 (+13.7% vs last close), range 960.00 - 1,795.00
Recent rating changes:
  - 2026-12-08 JP Morgan: main, Overweight -> Overweight
  - 2026-12-08 TD Cowen: main, Buy -> Buy
  - 2026-12-07 William Blair: init, ? -> Outperform
  - 2026-12-04 Guggenheim: main, Buy -> Buy
  - 2026-11-30 UBS: main, Buy -> Buy
  - 2026-11-17 RBC Capital: reit, Outperform -> Outperform
Institutional ownership: 85.7%
Largest holders: Lilly Endowment, Inc (9.6%), Blackrock Inc. (7.2%), Vanguard Capital Management LLC (5.7%), PNC Financial Services Group, Inc. (5.5%), State Street Corporation (3.9%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 40,757 shares in 44 transaction(s) | sold 294,887 shares in 7
Net: -254,130 shares (-12.8% of insider holdings) | insiders hold 1,728,045 shares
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

- [MercadoLibre (MELI) Stock Still Looks Below Fair Value As Shares Fell 24%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67a747d422b8dbd779321602072&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmercadolibre-meli-stock-still-looks-180542984.html&c=2372355985744946387&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  MercadoLibre has seen a sharp swing in sentiment over the past year, with the share price under pressure even as investors focus on the strength and durability of its cash flows. That disconnect ...
- [Can MELI's Credit Card Cohorts Unlock Stronger Lending Returns?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67a747d422b8dbd779321602072&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fAMZN%2fpressreleases%2f9465416%2fcan-melis-credit-card-cohorts-unlock-stronger-lending-returns%2f&c=6094490442228600451&mkt=en-us)  
  <sub>The Globe and Mail, 8h ago</sub>  
  MercadoLibre, Inc.MELI is seeing encouraging signs of improving credit card economics as its older customer cohorts mature. The company's credit portfolio expanded 62% year over year to $17.9 billion ...
- [MercadoLibre Inc (MELI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67a747d422b8dbd779321602072&url=https%3a%2f%2fwww.fidelity.co.uk%2ffactsheet-data%2ffactsheet%2fUS58733R1023-mercadolibre-inc%2fkey-statistics&c=13397433692983812207&mkt=en-us)  
  <sub>Fidelity International, 16h ago</sub>  
  MercadoLibre is the largest e-commerce marketplace in Latin America, with more than 120 million unique active buyers and 1 million active sellers at the end of 2025. The company is roughly split ...
- [MercadoLibre收跌0.93%，成交额3.46亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67a747d422b8dbd779321602072&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuiw1418599.shtml&c=8721160437427370603&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，MercadoLibre（MELI）收跌0.93%，报1515.59美元，成交额3.46亿美元，市值768.36亿美元。 公司最新财报显示，季度营收107.5亿美元，同比增长45.09%；净利润4.48亿美元，同比增长6.41%。 公司简介 该公司的电子商务产品通过互联网平台实现零售和批发，旨在为用户提供一系列服务以促进商业交易。该公司的地理覆盖范围包括拉丁美洲的约18个国家。该公司 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,505.45 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 1,477.04 (+1.9%), 50d 1,542.56 (-2.4%), 200d 1,718.55 (-12.4%); 50d below 200d
Momentum: RSI(14) 51.4 | MACD -5.772 vs signal -20.433 (histogram 14.661)
Returns: 1d -0.7% | 5d +1.1% | 1m -1.8% | 3m -12.7%
52-week range: 1,355.00 - 2,295.00 (now 16.0% of the way up)
Volatility: ATR(14) 44.05 (2.9% of price) | annualised 20d 25.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 76.32B
Valuation: trailing P/E 40.05 | forward P/E 28.42 | P/B 9.31 | PEG n/a
Profitability: profit margin 4.9% | operating margin 7.4% | ROE 26.2%
Growth (YoY): revenue +45.1% | earnings +6.3%
Balance sheet: debt/equity 197.4% | free cash flow -2.57B
Risk: beta 1.39 | short interest 2.5% of float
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
Price target: mean 2,120.07 (+40.8% vs last close), range 1,600.00 - 2,700.00
Recent rating changes:
  - 2026-11-19 B of A Securities: main, Buy -> Buy
  - 2026-11-11 UBS: main, Neutral -> Neutral
  - 2026-11-09 JP Morgan: main, Neutral -> Neutral
  - 2026-11-05 Scotiabank: main, Sector Outperform -> Sector Outperform
  - 2026-11-05 StoneX: main, Buy -> Buy
  - 2026-11-05 Cantor Fitzgerald: main, Overweight -> Overweight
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Microsoft stock dips amid SpaceX spending forecast: What's going on?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6692d694df3a3a8de460c6b338b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fmicrosoft-stock-dips-amid-spacex-spending-forecast-what-s-going-on%2far-AA2kuLR5&c=7252091211232271013&mkt=en-us)  
  <sub>Benzinga on MSN, 27h ago</sub>  
  Microsoft Corp. MSFT shares are edging lower Monday. Forecasts cited in a Morgan Stanley research note suggest Elon Musk‘s Space Exploration Technologies Corp. SPCX could surpass Microsoft in U.S.
- [Alphabet vs. Microsoft: Here's the Better Artificial Intelligence (AI) Stock to Buy With $10,000 Right Now](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6692d694df3a3a8de460c6b338b&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2falphabet-vs-microsoft-here-s-the-better-artificial-intelligence-ai-stock-to-buy-with-10-000-right-now%2far-AA2kxkST&c=18220189363491535429&mkt=en-us)  
  <sub>The Motley Fool on MSN, 11h ago</sub>  
  Alphabet and Microsoft are leading the AI race, and the winner comes down to whether you value growth or cash flow.
- [Microsoft fell by 10% in 3 months: Wells Fargo expects 60% growth from here](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6692d694df3a3a8de460c6b338b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmicrosoft-fell-by-10-in-3-months-wells-fargo-expects-60-growth-from-here%2far-AA2kxMbR&c=7009847683439794389&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 10h ago</sub>  
  Quick ReadMicrosoft (MSFT) trades near $464, and Wells Fargo's Michael Turrin sets a Street-high $750 target, implying roughly 62% upside despite earnings beats.Heavy AI capex, about $170 billion this ...
- [Using MSFU During Price Weakness In 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6692d694df3a3a8de460c6b338b&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980648-using-msfu-during-price-weakness-in-2027&c=1302606888475892498&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Microsoft corrections have historically preceded new highs, while wide annual ranges may create 2027 opportunities.
- [Microsoft vs. Alibaba: Which AI Cloud Stock Has an Edge Right Now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6692d694df3a3a8de460c6b338b&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fMSFT%2fpressreleases%2f9455167%2fmicrosoft-vs-alibaba-which-ai-cloud-stock-has-an-edge-right-now%2f&c=15622775046408825270&mkt=en-us)  
  <sub>The Globe and Mail, 30h ago</sub>  
  Microsoft MSFT and AlibabaBABA sit at the center of the global artificial intelligence (AI) cloud build-out. Microsoft runs Azure, Foundry and Copilot, while Alibaba combines Alibaba Cloud, Qwen ...
- [MSFT Stock Price Prediction](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6692d694df3a3a8de460c6b338b&url=https%3a%2f%2f247wallst.com%2fcompanies%2fmsft%2fprice-prediction&c=18314697011003337487&mkt=en-us)  
  <sub>24/7 Wall St, 29h ago</sub>  
  Looking ahead to 2030, our model projects MSFT could trade at an average price of $849.38, with a potential range between $637.03 and $1,061.72. This represents a potential 111.4% return from today's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 462.79 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 453.96 (+1.9%), 50d 492.82 (-6.1%), 200d 451.12 (+2.6%); 50d above 200d
Momentum: RSI(14) 47.9 | MACD -8.653 vs signal -13.531 (histogram 4.878)
Returns: 1d -0.2% | 5d +0.9% | 1m -6.1% | 3m -9.1%
52-week range: 352.83 - 555.80 (now 54.2% of the way up)
Volatility: ATR(14) 12.29 (2.7% of price) | annualised 20d 38.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.44T
Valuation: trailing P/E 24.15 | forward P/E 19.06 | P/B 7.31 | PEG n/a
Profitability: profit margin 41.2% | operating margin 47.1% | ROE 34.2%
Growth (YoY): revenue +18.8% | earnings +32.3%
Balance sheet: debt/equity 28.5% | free cash flow 2.99B
Risk: beta 1.06 | short interest 1.0% of float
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
Price target: mean 635.32 (+37.3% vs last close), range 440.00 - 870.00
Recent rating changes:
  - 2026-12-08 Tigress Financial: main, Buy -> Buy
  - 2026-11-20 RBC Capital: reit, Outperform -> Outperform
  - 2026-11-18 TD Cowen: reit, Buy -> Buy
  - 2026-10-29 Bernstein: main, Outperform -> Outperform
  - 2026-10-29 RBC Capital: reit, Outperform -> Outperform
  - 2026-10-29 Citigroup: main, Buy -> Buy
Institutional ownership: 77.0%
Largest holders: Blackrock Inc. (8.2%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.3%), FMR, LLC (2.7%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 513,293 shares in 15 transaction(s) | sold 238,192 shares in 8
Net: +275,101 shares (+3.3% of insider holdings) | insiders hold 8,614,385 shares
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What's going on with NVIDIA stock Tuesday?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwhats-going-on-with-nvidia-stock-tuesday%2far-AA2kwQgT&c=3148306362297465361&mkt=en-us)  
  <sub>Benzinga on MSN, 11h ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock edged lower in Tuesday’s premarket trading as investors weighed the potential benefits of its AI chip rental strategy against mounting export risks. The stock closed ...
- [Nvidia Stock to $100? Here’s the Warning Factor You Can’t Ignore.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnvidia-stock-100-warning-factor-151856445.html&c=4872463512615042353&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  While it may seem like a very low probability event, technical precedent suggests that NVDA stock may not be out of the woods.
- [Jim Cramer: Nvidia Is the Rare Stock Where “Everyone Has a Tax Loss.” That Selling Ends December 31st](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fjim-cramer-nvidia-rare-stock-125040234.html&c=1296427014169052594&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Key TakeawaysJim Cramer says Nvidia is a rare stock where everyone has a tax loss, and investors have until Dec. 31 to book losses for 2026.
- [Nvidia Stock Could Hit $400 by 2028. Here's What Has to Happen.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnvidia-stock-could-hit-400-by-2028-heres-what-has-to-happen%2far-AA2kx5QD&c=362401748718095947&mkt=en-us)  
  <sub>The Motley Fool on MSN, 9h ago</sub>  
  A $400 stock isn't out of the question.
- [Nvidia Stock Is Down 41% From Its Peak. Here's the Price I'd Start Buying More.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f28%2fnvidia-stock-is-down-41-from-its-peak-here-s-the-price-i-d-start-buying-more%2f&c=246508866237232079&mkt=en-us)  
  <sub>The Motley Fool, 26h ago</sub>  
  Nvidia's recent slide has made the stock attractive, especially considering that the demand for its AI chips remains robust.
- [Nvidia stock: Wall Street sees 61% upside from here as valuation looks attractive](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fnvidia-stock-wall-street-sees-61-upside-from-here-as-valuation-looks-attractive%2far-AA2kujgU&c=1215937766580438906&mkt=en-us)  
  <sub>Barchart on MSN, 30h ago</sub>  
  Nvidia (NVDA) stock is under pressure amid concerns about corporate governance and uncertainty around financing for AI infrastructure. Despite these near-term challenges, NVDA’s fundamentals remain ...
- [Nvidia Stock Faces Fresh China Chip Restrictions: Is More Downside Ahead?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fcoinpedia.org%2fstock-market-news%2fnvidia-stock-faces-fresh-china-chip-restrictions-is-more-downside-ahead%2f&c=4077331078150180204&mkt=en-us)  
  <sub>Coinpedia, 9h ago</sub>  
  Nvidia (NASDAQ: NVDA) is facing another regulatory challenge as Washington prepares to tighten restrictions on advanced semiconductor exports to China.
- [Elon Musk Says SpaceX Pays the Same Price for Nvidia Chips as Everyone Else, Yet a $10.48 Billion Rebate Bill Tests NVDA Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fwww.tipranks.com%2fnews%2felon-musk-says-spacex-pays-full-price-for-nvidia-chips-yet-a-10-48-billion-rebate-bill-tests-nvda-stock&c=5722425169546199066&mkt=en-us)  
  <sub>TipRanks, 10h ago</sub>  
  CEO Elon Musk said Tuesday on X that his company pays the same price as other buyers for Nvidia ($NVDA) chips, while Nvidia’s $10.48 billion balance ...
- [Nvidia Replaced Enron In The S&P 500 - That's Not All They Have In Common (Rating Upgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980602-nvidia-replaced-enron-in-the-sp-500-thats-not-all-they-have-in-common&c=10630213351733830318&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Nvidia's chip demand contrasts with governance concerns after a delayed filing; it says control weaknesses caused no prior financial-statement errors.
- [Nvidia: Governance Issues And Political Scrutiny Create A Turbulent '27 (Downgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c66b6e1b4767863dd756903f9986&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980676-nvidia-governance-issues-and-political-scrutiny-create-a-turbulent-27-downgrade&c=14078513214383664171&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  Nvidia Corporation's AI exposure and low valuation contrast with control flaws that may take quarters or a year to fix; scrutiny could persist into 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 142.11 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 136.63 (+4.0%), 50d 164.26 (-13.5%), 200d 197.67 (-28.1%); 50d below 200d
Momentum: RSI(14) 47.6 | MACD -5.876 vs signal -9.376 (histogram 3.500)
Returns: 1d +0.2% | 5d +0.5% | 1m -5.6% | 3m -37.5%
52-week range: 119.22 - 239.24 (now 19.1% of the way up)
Volatility: ATR(14) 7.84 (5.5% of price) | annualised 20d 69.8%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.41T
Valuation: trailing P/E 15.26 | forward P/E 8.54 | P/B 12.82 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.5% | free cash flow 77.34B
Risk: beta 2.32 | short interest 1.6% of float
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
Price target: mean 233.39 (+64.2% vs last close), range 135.00 - 360.00
Recent rating changes:
  - 2026-12-09 Canaccord Genuity: init, ? -> Buy
  - 2026-12-08 Argus Research: main, Buy -> Buy
  - 2026-12-07 UBS: main, Buy -> Buy
  - 2026-12-07 Citigroup: main, Buy -> Buy
  - 2026-12-07 Baird: main, Neutral -> Neutral
  - 2026-11-24 StoneX: up, Hold -> Buy
Institutional ownership: 71.9%
Largest holders: Blackrock Inc. (8.1%), Vanguard Capital Management LLC (6.4%), State Street Corporation (4.3%), FMR, LLC (3.9%), Geode Capital Management, LLC (2.6%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 3,204,134 shares in 20 transaction(s) | sold 4,358,102 shares in 8
Net: -1,153,968 shares (-0.1% of insider holdings) | insiders hold 973,199,936 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-14 TETER TIMOTHY S (General Counsel): 30,463 shares, 3.92M
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
(10 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

### Novo Nordisk (NVO) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Obesity-Drug Race Just Got Reset. Here's Where Lilly, Novo, Viking, and Pfizer Stand Heading Into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6748431444ba12fada8403fe3c5&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f28%2fthe-obesity-drug-race-just-got-reset-heres-where-lilly-novo-viking-and-pfizer-stand-heading-into-2027%2f&c=1266411998526890869&mkt=en-us)  
  <sub>The Motley Fool, 26h ago</sub>  
  After winning the most recent round of the fight for the anti-obesity drugs market, Eli Lilly is getting ready to win the next round in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.06 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 40.17 (-0.3%), 50d 40.08 (-0.0%), 200d 42.59 (-5.9%); 50d below 200d
Momentum: RSI(14) 50.5 | MACD -0.200 vs signal -0.205 (histogram 0.005)
Returns: 1d -1.2% | 5d +5.0% | 1m -2.5% | 3m +4.6%
52-week range: 35.29 - 63.98 (now 16.6% of the way up)
Volatility: ATR(14) 0.93 (2.3% of price) | annualised 20d 27.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 176.32B
Valuation: trailing P/E 10.12 | forward P/E 11.49 | P/B 5.40 | PEG n/a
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
Price target: mean 44.95 (+12.2% vs last close), range 38.32 - 62.26
Recent rating changes:
  - 2026-12-01 B of A Securities: down, Neutral -> Underperform
  - 2026-11-30 Scotiabank: init, ? -> Sector Outperform
  - 2026-10-12 BMO Capital: main, Market Perform -> Market Perform
  - 2026-09-11 Morgan Stanley: down, Equal-Weight -> Underweight
  - 2026-03-02 Goldman Sachs: down, Buy -> Neutral
  - 2026-02-24 JP Morgan: down, Overweight -> Neutral
Institutional ownership: 10.3%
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [PG Electroplast inches up on starting production of refrigerator, AC compressors at new facilities](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67b51294cf8b2e0d99159378367&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2fgeneral%2fpg-electroplast-inches-up-on-starting-production-of-refrigerator-ac-compressors-at-new-facilities%2far-AA2kvR9A&c=10398268690536984824&mkt=en-us)  
  <sub>Newspoint on MSN, 18h ago</sub>  
  AI-generated illustrative image Mumbai, December 29 (Udaipur Kiran): PG Electroplast is currently trading at Rs. 541.30, up by 1.50points or 0.28% from its previous closing of Rs. 539.80 on the BSE.
- [GRI accepts CUET (PG) -2027 scores](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67b51294cf8b2e0d99159378367&url=https%3a%2f%2fwww.thehindu.com%2fnews%2fcities%2fMadurai%2fgri-accepts-cuet-pg-2027-scores%2farticle71869231.ece&c=1827026431050433824&mkt=en-us)  
  <sub>The Hindu, 9h ago</sub>  
  The Gandhigram Rural Institute-Deemed to be University (GRI-DTBU) will be accepting the Common University Entrance Test CUET (PG) - 2027 scores conducted by the National Testing Agency (NTA) for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 174.46 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 174.32 (+0.1%), 50d 169.36 (+3.0%), 200d 152.14 (+14.7%); 50d above 200d
Momentum: RSI(14) 55.9 | MACD 1.560 vs signal 1.855 (histogram -0.295)
Returns: 1d -0.5% | 5d +0.8% | 1m +0.9% | 3m +17.6%
52-week range: 138.04 - 177.08 (now 93.3% of the way up)
Volatility: ATR(14) 2.39 (1.4% of price) | annualised 20d 11.9%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 404.35B
Valuation: trailing P/E 26.27 | forward P/E 23.45 | P/B 7.44 | PEG n/a
Profitability: profit margin 18.2% | operating margin 24.9% | ROE 29.6%
Growth (YoY): revenue +4.0% | earnings +0.8%
Balance sheet: debt/equity 70.3% | free cash flow 12.65B
Risk: beta 0.33 | short interest 1.4% of float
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
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 6 strong buy, 10 buy, 8 hold, 0 sell, 1 strong sell
Price target: mean 181.48 (+4.0% vs last close), range 151.00 - 205.00
Recent rating changes:
  - 2026-11-30 TD Cowen: up, Hold -> Buy
  - 2026-11-23 B of A Securities: main, Buy -> Buy
  - 2026-11-23 Morgan Stanley: main, Overweight -> Overweight
  - 2026-11-20 Citigroup: main, Buy -> Buy
  - 2026-11-20 TD Cowen: main, Hold -> Hold
  - 2026-11-18 Wells Fargo: main, Overweight -> Overweight
Institutional ownership: 72.2%
Largest holders: Blackrock Inc. (8.4%), Vanguard Capital Management LLC (6.6%), State Street Corporation (4.4%), Geode Capital Management, LLC (2.9%), Vanguard Portfolio Management LLC (2.8%)
```

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

```text
Last 180 days: bought 321,936 shares in 54 transaction(s) | sold 233,622 shares in 27
Net: +88,314 shares (+3.2% of insider holdings) | insiders hold 2,804,517 shares
Distinct insiders: 0 buying, 10 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-11-12 ABD EL HAK HESHAM (Officer): 2,250 shares, 379.06K
  - 2026-11-05 SCHULTEN ANDRE (Chief Financial Officer): 30,677 shares, 5.18M
  - 2026-11-04 SCHULTEN ANDRE (Chief Financial Officer): 33,624 shares, 5.55M
  - 2026-11-03 JANZARUK MATTHEW W. (Officer and Director): 9,479 shares, 1.55M
(52 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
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

- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c670872049a9949f90e96230e6e9&url=https%3a%2f%2fmarkets.financialcontent.com%2fstartribune%2fquote%2fny%3ary&c=17694635556520958713&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Royal Bank of Canada is publicly traded on the New York Stock Exchange. What exchange does Royal Bank of Canada trade on? Royal Bank of Canada trades on the New York Stock Exchange. What is the ...
- [Royal Bank of Canada stock: RBC files S&P 500-linked notes](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c670872049a9949f90e96230e6e9&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2froyal-bank-of-canada-stock-rbc-files-s-und-p-500-linked-notes%2f70706249&c=16790131866453964318&mkt=en-us)  
  <sub>Ad Hoc News, 30h ago</sub>  
  Royal Bank of Canada filed a preliminary pricing supplement with the U.S. Securities and Exchange Commission on December 28, 2026, for digital notes linked to the S&P 500 Index. The supplement itself ...
- [RY Elliott Wave forecast: Blue Box reversal targets 228.8 – 245.2](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c670872049a9949f90e96230e6e9&url=https%3a%2f%2fwww.fxstreet.com%2fnews%2fry-elliott-wave-forecast-blue-box-reversal-targets-2288-2452-202612291208&c=12870027848512144&mkt=en-us)  
  <sub>FXStreet, 11h ago</sub>  
  Our Royal Bank of Canada., (RY) stock forecast remains bullish targeting $228.79 – $245.18 area from the blue box area. Elliott Wave analysis suggests the wave (1) is in progress and expect higher, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 183.10 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 183.12 (-0.0%), 50d 192.43 (-4.8%), 200d 193.52 (-5.4%); 50d below 200d
Momentum: RSI(14) 44.4 | MACD -2.820 vs signal -3.649 (histogram 0.830)
Returns: 1d +0.1% | 5d +1.7% | 1m -3.3% | 3m -8.4%
52-week range: 157.85 - 217.87 (now 42.1% of the way up)
Volatility: ATR(14) 2.78 (1.5% of price) | annualised 20d 18.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 251.92B
Valuation: trailing P/E 16.01 | forward P/E 14.37 | P/B 2.66 | PEG n/a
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
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 3 analysts)
Ratings: 3 strong buy, 6 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 201.34 (+10.0% vs last close), range 180.85 - 221.54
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

- [Teva Pharmaceutical Industries Limited Ordinary Shares](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c675c4204d34a2a4f608571dab3e&url=https%3a%2f%2fmarkets.financialcontent.com%2fprnews.pre%2fquote%2fny%3ateva&c=14309239860418300266&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Teva Pharmaceutical Industries Limited Ordinary Shares is publicly traded on the New York Stock Exchange. What exchange does Teva Pharmaceutical Industries Limited Ordinary Shares trade on? Teva ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.87 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 39.42 (+1.1%), 50d 40.51 (-1.6%), 200d 36.07 (+10.5%); 50d above 200d
Momentum: RSI(14) 49.8 | MACD -0.016 vs signal -0.225 (histogram 0.209)
Returns: 1d -0.5% | 5d +0.4% | 1m -0.2% | 3m +0.2%
52-week range: 28.35 - 44.50 (now 71.3% of the way up)
Volatility: ATR(14) 1.12 (2.8% of price) | annualised 20d 29.6%
Volume: 0.01x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.52B
Valuation: trailing P/E 90.61 | forward P/E 12.77 | P/B 5.83 | PEG n/a
Profitability: profit margin 2.9% | operating margin 19.8% | ROE 6.7%
Growth (YoY): revenue -1.9% | earnings -46.0%
Balance sheet: debt/equity 212.9% | free cash flow 1.49B
Risk: beta 0.86 | short interest 2.6% of float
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
Price target: mean 50.54 (+26.8% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-19 Barclays: main, Overweight -> Overweight
  - 2026-11-17 Argus Research: main, Buy -> Buy
  - 2026-11-17 HC Wainwright & Co.: reit, Buy -> Buy
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
Institutional ownership: 75.3%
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

- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67938584e93bbcdeda7e42f7c35&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 218.80-0.28 (-0.13%) No data available Try again later Founded in 1937, Toyota is one of the world's largest automakers, with 11.3 million units sold at retail in fiscal 2026, including ...
- [Toyota Motor Corporation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67938584e93bbcdeda7e42f7c35&url=https%3a%2f%2f247wallst.com%2fcompanies%2ftm%2fprice-prediction%2f&c=4569927733816091165&mkt=en-us)  
  <sub>24/7 Wall St, 16h ago</sub>  
  Looking ahead to 2030, our model projects TM could trade at an average price of $417.41, with a potential range between $313.05 and $521.76. This represents a potential 88.5% return from today’s price ...
- [9 SUVs With More Dealer Stock Than a Toyota RAV4](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67938584e93bbcdeda7e42f7c35&url=https%3a%2f%2fdaxstreet.com%2fcars%2f460913%2f9-suvs-with-more-dealer-stock-than-a-toyota-rav4%2f&c=14220206324805806742&mkt=en-us)  
  <sub>DAX Street, 23h ago</sub>  
  The Toyota RAV4 has earned a strong reputation among American SUV shoppers, thanks to its practical design, fuel economy, comfortable cabin, and dependable ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 219.01 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 212.94 (+2.9%), 50d 208.65 (+5.0%), 200d 194.61 (+12.5%); 50d above 200d
Momentum: RSI(14) 59.3 | MACD 2.922 vs signal 2.025 (histogram 0.897)
Returns: 1d -0.0% | 5d +0.7% | 1m +1.9% | 3m +17.3%
52-week range: 166.50 - 248.29 (now 64.2% of the way up)
Volatility: ATR(14) 4.06 (1.9% of price) | annualised 20d 29.2%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 256.97B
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
Ratings: 2 strong buy, 1 buy, 1 hold, 0 sell, 0 strong sell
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67d5bbc40fd96f8e8a506ef61a6&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 9h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 162.14 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 157.86 (+2.7%), 50d 165.44 (-2.0%), 200d 157.76 (+2.8%); 50d above 200d
Momentum: RSI(14) 55.3 | MACD -1.163 vs signal -2.518 (histogram 1.355)
Returns: 1d +0.5% | 5d +4.0% | 1m +1.2% | 3m +0.5%
52-week range: 118.49 - 187.25 (now 63.5% of the way up)
Volatility: ATR(14) 3.05 (1.9% of price) | annualised 20d 28.2%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 661.41B
Valuation: trailing P/E 16.80 | forward P/E 13.32 | P/B 2.49 | PEG n/a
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
Consensus: buy (mean 2.33 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 4 strong buy, 7 buy, 16 hold, 0 sell, 0 strong sell
Price target: mean 183.57 (+13.2% vs last close), range 162.00 - 213.00
Recent rating changes:
  - 2026-12-04 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - 2026-12-03 Piper Sandler: main, Neutral -> Neutral
  - 2026-11-13 Barclays: main, Overweight -> Overweight
  - 2026-11-12 Bernstein: main, Outperform -> Outperform
  - 2026-11-07 Freedom Broker: main, Hold -> Hold
  - 2026-11-04 Citigroup: main, Neutral -> Neutral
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
Net: +7,729,899 shares (-281.1% of insider holdings) | insiders hold 4,976,651 shares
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.56 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 26.10 (-2.1%), 50d 26.51 (-3.6%), 200d 27.42 (-6.8%); 50d below 200d
Momentum: RSI(14) 36.3 | MACD -0.267 vs signal -0.238 (histogram -0.030)
Returns: 1d +0.2% | 5d -0.9% | 1m -4.5% | 3m -9.5%
52-week range: 25.49 - 29.49 (now 1.6% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 11.2%
Volume: 0.06x the 20-day average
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
Three-year record: +11.2% a year | beta to the market 0.35
Cost and size: expense ratio 0.85% | net assets 1.02B
What it is made of: Other 49.6%, Cash 47.8%, Bonds 2.5%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 705.32M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming DBA)

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [商品指数ETF-PowerShares DB收跌0.81%，成交额2476.16万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c69da385470a9813065f62c4f087&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrq9847637.shtml&c=11714588129550685222&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，商品指数ETF-PowerShares DB（DBC）收跌0.81%，报28.07美元，成交额2476.16万美元，市值14.39亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.06 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 29.02 (-3.3%), 50d 30.52 (-8.1%), 200d 30.19 (-7.0%); 50d above 200d
Momentum: RSI(14) 32.5 | MACD -0.594 vs signal -0.590 (histogram -0.004)
Returns: 1d -0.0% | 5d -1.4% | 1m -5.0% | 3m -12.3%
52-week range: 22.36 - 34.10 (now 48.6% of the way up)
Volatility: ATR(14) 0.39 (1.4% of price) | annualised 20d 18.4%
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
Three-year record: +12.6% a year | beta to the market 1.09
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
US inventories, week ending 2026-12-18 (published the following Wednesday)
  Crude oil: 423.3 million barrels, +0.8 on the week (a build), 44% percentile over 52 weeks
  Natural gas: 3,655.0 billion cubic feet, -101.0 on the week (a draw), 85% percentile over 52 weeks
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
Share count change: 1 week: +3.0% (45.87M) over 7d | 1 month: -15.0% (-281.05M) over 33d | 3 months: +2.6% (40.58M) over 95d
Shares outstanding: 56.79M | fund size: 1.59B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.73 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 89.96 (-0.3%), 50d 90.82 (-1.2%), 200d 93.74 (-4.3%); 50d below 200d
Momentum: RSI(14) 39.8 | MACD -0.273 vs signal -0.307 (histogram 0.035)
Returns: 1d -0.2% | 5d +0.0% | 1m -1.5% | 3m -1.7%
52-week range: 89.69 - 97.74 (now 0.5% of the way up)
Volatility: ATR(14) 0.32 (0.4% of price) | annualised 20d 4.6%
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
Credit quality: BBB 34.1%, BB 25.5%, B 20.0%, A 17.6% | US government debt 87.9%
Three-year record: +5.8% a year | beta to the market 1.02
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
Direction: flat (1 month)
Share count change: 1 week: +0.3% (39.34M) over 7d | 1 month: -0.4% (-49.93M) over 31d | 3 months: -7.7% (-1.11B) over 90d
Shares outstanding: 149.73M | fund size: 13.43B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming EMB)

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [PDI: The 19% Yield That Lost To A Plain Junk Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c69a820243e1a76426139508a0b6&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980781-pdi-the-19-percent-yield-that-lost-to-a-plain-junk-bond-etf&c=3189236482495800120&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  The bear case on PDI: its 19.6% yield masks a 12% five-year return, and fiscal 2026 net investment income covered about 70% of the distribution.
- [Amplify HYG High Yield 10% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c69a820243e1a76426139508a0b6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-hyg-high-yield-10percent-target-income-etf-us0321083349&c=17270067421371766432&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Amplify HYG High Yield 10% Target Income ETF price chart Latest quote: 23.51-0.01 (-0.02%) No data available Try again later Snapshot Updated Dec 28, 2026 04:25:04 PM ET Historical Prices No data ...
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c69a820243e1a76426139508a0b6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 17h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares iBoxx $ High Yield Corporate Bond ETF (HYG)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c69a820243e1a76426139508a0b6&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fHYG%2flatest-news%2f&c=11037364201643345797&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.24 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 76.20 (+0.0%), 50d 76.67 (-0.6%), 200d 78.70 (-3.1%); 50d below 200d
Momentum: RSI(14) 46.0 | MACD -0.123 vs signal -0.176 (histogram 0.053)
Returns: 1d -0.1% | 5d +0.1% | 1m -0.5% | 3m -1.5%
52-week range: 75.95 - 81.18 (now 5.4% of the way up)
Volatility: ATR(14) 0.22 (0.3% of price) | annualised 20d 3.5%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: High Yield Bond
Yield: 6.1%
Credit quality: BB 60.2%, B 31.9%, Below B 7.1%, BBB 0.5%
Three-year record: +5.6% a year | beta to the market 0.58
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
Share count change: 1 week: +0.0% (741.11K) over 7d | 1 month: -1.6% (-279.01M) over 33d | 3 months: +10.9% (1.71B) over 95d
Shares outstanding: 228.39M | fund size: 17.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Billionaire Ken Fisher’s firm went from $3.8 million to $4.6 billion in this Treasury ETF in just 3 months](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c691847140b8b6e915542c41b95e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fbillionaire-ken-fisher-s-firm-went-from-3-8-million-to-4-6-billion-in-this-treasury-etf-in-just-3-months%2far-AA2ku1IR&c=2364684969326742489&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 28h ago</sub>  
  Quick ReadKen Fisher's firm lifted its TLT stake from $4 million to $4.6 billion in one quarter while trimming IEF by about 22%.TLT's duration of about 15 years versus IEF's 7 means the shift made ...
- [IEF - iShares 7-10 Year Treasury Bond ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c691847140b8b6e915542c41b95e&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fIEF%2fdividends%2fdividend-growth&c=3282545584341317562&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [Direxion Daily 7-10 Yr Trs Bull 3X ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c691847140b8b6e915542c41b95e&url=https%3a%2f%2fmoney.usnews.com%2ffunds%2fetfs%2ftrading-leveraged-debt%2fdirexion-daily-7-10-yr-trs-bull-3x-etf%2ftyd&c=16626431588653390805&mkt=en-us)  
  <sub>U.S. News Money, 31h ago</sub>  
  The investment seeks daily investment results, before fees and expenses, of 300% of the daily performance of the ICE U.S. Treasury 7-10 Year Bond Index. The fund invests at least 80% of its net assets ...
- [[ETF 특징주] '채권 큰손' 된 켄 피셔…TLT 물량 1337배 늘렸다, 왜](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c691847140b8b6e915542c41b95e&url=https%3a%2f%2fwww.newspim.com%2fnews%2fview%2f20261229000996&c=4741887083123463254&mkt=en-us)  
  <sub>뉴스핌, 21h ago</sub>  
  [서울=뉴스핌] 황숙혜 기자 = 억만장자 투자자 켄 피셔가 이끄는 피셔 인베스트먼트가 미국의 대표적인 장기물 채권 상장지수펀드(ETF)인 TLT(iShares 20+ Year Treasury Bond ETF)를 대량 사들여 관심을 모은다.미국 증권거래위원회(SEC)의 ...
- [债券指数ETF-iShares Barclays 7-10年收跌0.01%，成交额5.71亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c691847140b8b6e915542c41b95e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuiu5794047.shtml&c=12943064544261712726&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，债券指数ETF-iShares Barclays 7-10年（IEF）收跌0.01%，报90.72美元，成交额5.71亿美元，市值447.98亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.54 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 91.04 (-0.5%), 50d 91.09 (-0.6%), 200d 92.80 (-2.4%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.100 vs signal 0.006 (histogram -0.106)
Returns: 1d -0.2% | 5d -0.2% | 1m -1.2% | 3m +1.2%
52-week range: 88.92 - 97.99 (now 17.9% of the way up)
Volatility: ATR(14) 0.38 (0.4% of price) | annualised 20d 6.3%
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
Three-year record: +1.9% a year | beta to the market 1.20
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 41.4% of open interest (6,300,708 contracts)
Change on the week: -1.2% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.5% (244.30M) over 7d | 1 month: +5.8% (2.51B) over 33d | 3 months: +9.6% (3.97B) over 95d
Shares outstanding: 502.81M | fund size: 45.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should iShares MSCI USA Small-Cap ETF (MSML) Be on Your Investing Radar?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c683e6844404ad0b1adc18313fd3&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fishares-msci-usa-small-cap-102002665.html&c=669910521743541067&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  If you're interested in broad exposure to the Small Cap Blend segment of the US equity market, look no further than the iShares MSCI USA Small-Cap ETF (MSML), a passively managed exchange traded fund ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 267.18 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 267.85 (-0.2%), 50d 272.13 (-1.8%), 200d 280.58 (-4.8%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -1.650 vs signal -2.275 (histogram 0.625)
Returns: 1d -0.0% | 5d -0.2% | 1m -2.4% | 3m -4.2%
52-week range: 239.61 - 305.09 (now 42.1% of the way up)
Volatility: ATR(14) 3.98 (1.5% of price) | annualised 20d 18.3%
Volume: 0.05x the 20-day average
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
Three-year record: +11.2% a year | beta to the market 1.28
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
Weighted price target: +12.7% above the current prices
Holdings read: GKOS, FROG, BTSG, HZN, KYMR
Recent rating changes among them:
  - GKOS: 2026-12-09 Citigroup: main, Buy -> Buy
  - FROG: 2026-12-04 Keybanc: main, Overweight -> Overweight
  - BTSG: 2026-11-18 BMO Capital: main, Outperform -> Outperform
  - HZN: 2026-12-01 Wells Fargo: init, ? -> Overweight
  - KYMR: 2026-12-02 B of A Securities: main, Buy -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 6.7% of open interest (391,612 contracts)
Change on the week: -5.2% of open interest
Crowding: 87% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 75.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [LQD - iShares iBoxx $ Inv Grade Corporate Bond ETF Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6989fd9473fbf340be34318326e&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fLQD%2frisk&c=18254645657097103596&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  **NM signifies a non meaningful value. A dash signifies the data is not available.
- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6989fd9473fbf340be34318326e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-lqd-investment-grade-12percent-target-income-etf-us0321083265&c=15589836093763450372&mkt=en-us)  
  <sub>Business Insider, 21h ago</sub>  
  Amplify LQD Investment Grade 12% Target Income ETF price chart Latest quote: 22.85-0.02 (-0.09%) No data available Try again later Snapshot Updated Dec 28, 2026 08:15:05 PM ET Historical Prices No ...
- [债券指数ETF-iShares iBoxx投资级公司债收跌0.12%，成交额14.24亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6989fd9473fbf340be34318326e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuiw1420938.shtml&c=14699981473004982129&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收跌0.12%，报102.92美元，成交额14.24亿美元，市值352.09亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.74 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 103.28 (-0.5%), 50d 103.58 (-0.8%), 200d 106.24 (-3.3%); 50d below 200d
Momentum: RSI(14) 38.3 | MACD -0.177 vs signal -0.100 (histogram -0.076)
Returns: 1d -0.2% | 5d -0.2% | 1m -1.2% | 3m +0.3%
52-week range: 101.83 - 111.72 (now 9.2% of the way up)
Volatility: ATR(14) 0.41 (0.4% of price) | annualised 20d 4.8%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Corporate Bond
Yield: 4.8%
Credit quality: A 46.5%, BBB 40.1%, AA 12.1%, AAA 1.3%
Three-year record: +2.4% a year | beta to the market 1.23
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
Share count change: 1 week: +0.4% (133.13M) over 7d | 1 month: +5.6% (1.78B) over 33d | 3 months: +6.8% (2.13B) over 95d
Shares outstanding: 325.80M | fund size: 33.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SPY vs. RSP: Are You Really Diversified Heading Into 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67e371941e6a8d5f0c10e630c87&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fspy-vs-rsp-really-diversified-150002049.html&c=9087250338120850591&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Owning 500 stocks doesn't necessarily mean your investment is evenly diversified. SPY and RSP own essentially the same companies but offer considerably different market exposure. Could a shift in ...
- [Invesco S&P 500 Equal Weight ETF (RSP)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67e371941e6a8d5f0c10e630c87&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fRSP%2flatest-news%2f&c=14115763877402355153&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Invesco S&P 500 Equal Weight ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67e371941e6a8d5f0c10e630c87&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2finvesco-sp-500-equal-weight-etf-us46137v3574&c=5894999161258811497&mkt=en-us)  
  <sub>Insider, 31h ago</sub>  
  Live Invesco S&P 500 Equal Weight ETF price, chart, historical prices and fund holdings from Markets Insider.
- [The “Magnificent Seven” Could See Slower Earnings Growth Than the Rest of the Market in 2027. Here's the ETF to Buy.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67e371941e6a8d5f0c10e630c87&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f29%2fthe-magnificent-seven-could-see-slower-earnings-growth-than-the-rest-of-the-market-in-2027-heres-the-etf-to-buy%2f&c=12742883516964631841&mkt=en-us)  
  <sub>The Motley Fool, 11h ago</sub>  
  The "Magnificent Seven" are set to grow earnings faster than the rest of the index for the fourth straight year. 2027 could see broader earnings growth from the rest of the companies in the S&P 500.
- [Seeking Alpha readers called the 2026 S&P 500 to the decimal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67e371941e6a8d5f0c10e630c87&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687141-seeking-alpha-readers-called-the-2026-s-and-p-500-to-the-decimal&c=8642581546547243242&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  Seeking Alpha readers forecast an 8.5% 2026 S&P 500 return, close to its 8.4% YTD gain, as energy led and gold, software and crypto fell.
- [Wells Fargo sets S&P 500 target at 8,200–8,400 for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c67e371941e6a8d5f0c10e630c87&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686966-wells-fargo-sets-sp-500-target-at-82008400-for-2027&c=11376031581247317928&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  Wells Fargo Investment Institute has established a 2027 target range of 8,200 to 8,400 for the S&P 500 Index (SP500). Learn more here.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 217.40 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 215.42 (+0.9%), 50d 216.59 (+0.4%), 200d 210.99 (+3.0%); 50d above 200d
Momentum: RSI(14) 54.9 | MACD 0.054 vs signal -0.541 (histogram 0.595)
Returns: 1d -0.1% | 5d +1.2% | 1m -0.4% | 3m +3.8%
52-week range: 188.07 - 223.33 (now 83.2% of the way up)
Volatility: ATR(14) 2.56 (1.2% of price) | annualised 20d 15.2%
Volume: 0.03x the 20-day average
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
Three-year record: +13.3% a year | beta to the market 0.75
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
Ratings by weight: buy 55.1% | hold 44.9% | sell 0.0% (mean 2.43 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -5.8% above the current prices
Holdings read: MRNA, PTC, IDXX, ACN, APP
Recent rating changes among them:
  - MRNA: 2026-12-03 Deutsche Bank: down, Hold -> Sell
  - PTC: 2026-11-12 Wolfe Research: down, Outperform -> Peer Perform
  - IDXX: 2026-12-07 Barclays: down, Overweight -> Equal-Weight
  - ACN: 2026-12-09 TD Cowen: main, Hold -> Hold
  - APP: 2026-12-08 Stifel: init, ? -> Buy
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 20.1% of open interest (1,873,642 contracts)
Change on the week: -13.4% of open interest
Crowding: 38% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -2.4% (-2.57B) over 7d | 1 month: +1.3% (1.31B) over 33d | 3 months: +0.5% (540.16M) over 95d
Shares outstanding: 476.60M | fund size: 103.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VGSH: Short-Term Treasury ETFs Still Have Duration Risk, So Stick With VBIL In 2027 As Rates Rise](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c68f90a84e81b5f84734075277fa&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980745-vgsh-short-term-treasury-etfs-still-have-duration-risk-so-stick-with-vbil-in-2027-as-rates-rise&c=614330575894922486&mkt=en-us)  
  <sub>Seeking Alpha, 15h ago</sub>  
  The bear case on VGSH: it lagged VBIL by about 2 percentage points in 2026, with 2027 expected to bring between one cut and one hike.
- [7 Best Cryptocurrency ETFs to Buy](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c68f90a84e81b5f84734075277fa&url=https%3a%2f%2fmoney.usnews.com%2finvesting%2farticles%2fbest-cryptocurrency-etfs-to-buy&c=7235448848364021807&mkt=en-us)  
  <sub>U.S. News & World Report, 31h ago</sub>  
  The latest cryptocurrency bear market has meant a prolonged stretch of losses for the various digital asset treasury companies that proliferated in 2025. These companies generally raise capital by ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.12 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 81.23 (-0.1%), 50d 81.36 (-0.3%), 200d 81.81 (-0.8%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.072 vs signal -0.051 (histogram -0.021)
Returns: 1d +0.0% | 5d +0.1% | 1m -0.6% | 3m -0.0%
52-week range: 81.05 - 83.18 (now 3.5% of the way up)
Volatility: ATR(14) 0.10 (0.1% of price) | annualised 20d 2.4%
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
Three-year record: +3.5% a year | beta to the market 0.27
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 29.6% of open interest (3,976,427 contracts)
Change on the week: +1.9% of open interest
Crowding: 80% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.3% (81.62M) over 7d | 1 month: -0.9% (-247.68M) over 33d | 3 months: +4.6% (1.19B) over 95d
Shares outstanding: 333.46M | fund size: 27.05B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [WisdomTree Efficient TIPS Plus Gold Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c696e5bd4883a6a77281d3404a8f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fwisdomtree-efficient-tips-plus-gold-fund-us97717y2871&c=15096495858462566300&mkt=en-us)  
  <sub>Business Insider, 26h ago</sub>  
  Latest quote: 29.15-0.31 (-1.04%) No data available Try again later Snapshot Updated Dec 28, 2026 04:10:39 PM ET Historical Prices No data available Try again later ...
- [iShares TIPS Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c696e5bd4883a6a77281d3404a8f&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIP&c=9593655703374961899&mkt=en-us)  
  <sub>FT Markets, 29h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c696e5bd4883a6a77281d3404a8f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fpimco-15-year-us-tips-index-exchange-traded-fund-us72201r3049&c=13138878103676909192&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund price, chart, historical prices and fund holdings from Markets Insider.
- [今日最夯 ETF／PCB 族群跌深反彈 009828 放量大漲6.5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c696e5bd4883a6a77281d3404a8f&url=https%3a%2f%2fmoney.udn.com%2fmoney%2fstory%2f5618%2f9969426&c=2870584504908990995&mkt=en-us)  
  <sub>經濟日報, 16h ago</sub>  
  009828追蹤NYSE TIP 台日韓PCB指數，在9月2日掛牌之後，歷經風風雨雨，參與AI族群這波急漲及暴跌，在10月7日最高衝到11.51元，隨後一路下殺，最低跌到11月23日的5.66元，在一個半月內從價格快速腰斬，12月4日急速反彈到8元以上，但之後又陷入震盪整理；規模同樣大起大落，最新規模來到104.9億元。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.11 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 104.43 (-0.3%), 50d 105.20 (-1.0%), 200d 107.68 (-3.3%); 50d below 200d
Momentum: RSI(14) 39.2 | MACD -0.267 vs signal -0.238 (histogram -0.029)
Returns: 1d -0.1% | 5d +0.0% | 1m -1.5% | 3m +0.1%
52-week range: 103.90 - 111.88 (now 2.7% of the way up)
Volatility: ATR(14) 0.32 (0.3% of price) | annualised 20d 5.5%
Volume: 0.10x the 20-day average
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
Three-year record: +2.5% a year | beta to the market 0.78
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 41.4% of open interest (6,300,708 contracts)
Change on the week: -1.2% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.4% (62.93M) over 7d | 1 month: -1.1% (-162.33M) over 33d | 3 months: -3.4% (-496.40M) over 95d
Shares outstanding: 137.44M | fund size: 14.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Billionaire Ken Fisher’s firm went from $3.8 million to $4.6 billion in this Treasury ETF in just 3 months](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c694ef4b45908be1632c44aa3a76&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fbillionaire-ken-fisher-s-firm-went-from-3-8-million-to-4-6-billion-in-this-treasury-etf-in-just-3-months%2far-AA2ku1IR&c=2364684969326742489&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 28h ago</sub>  
  Quick ReadKen Fisher's firm lifted its TLT stake from $4 million to $4.6 billion in one quarter while trimming IEF by about 22%.TLT's duration of about 15 years versus IEF's 7 means the shift made ...
- [Long-Term Treasuries Yield Nearly Twice as Much as Utility Stocks but There’s a Trade-Off](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c694ef4b45908be1632c44aa3a76&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f28%2flong-term-treasuries-yield-nearly-twice-as-much-as-utility-stocks-but-theres-a-trade-off%2f&c=17062613909351696503&mkt=en-us)  
  <sub>24/7 Wall St., 30h ago</sub>  
  A bigger yield looks like an easy win until you check which payment can be cut, which one never rises, and what your state does with each check. For retirees weighing bonds against utilities, the ...
- [A 30-Year Treasury Pays Nearly Twice the Utility Sector's Dividend. Even After Inflation, It Pays More.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c694ef4b45908be1632c44aa3a76&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fa-30-year-treasury-pays-nearly-twice-the-utility-sectors-dividend-even-after-inflation-it-pays-more-2612%2f&c=7055769757986607053&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  The 30-year Treasury yields 5.44%, nearly double Utilities Select Sector SPDR (XLU) 2.85% dividend yield, while 30-year TIPS yield 3.27% real.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.39 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 80.56 (-1.5%), 50d 80.84 (-1.8%), 200d 83.11 (-4.5%); 50d below 200d
Momentum: RSI(14) 37.8 | MACD -0.303 vs signal -0.095 (histogram -0.208)
Returns: 1d -0.4% | 5d -0.7% | 1m -2.3% | 3m +1.5%
52-week range: 77.11 - 90.82 (now 16.6% of the way up)
Volatility: ATR(14) 0.63 (0.8% of price) | annualised 20d 10.9%
Volume: 0.13x the 20-day average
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
Three-year record: -2.7% a year | beta to the market 2.28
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
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 35.5% of open interest (2,502,749 contracts)
Change on the week: +0.7% of open interest
Crowding: 43% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [FX weekly: Greenback holds firm amid global policy divergence](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6b9c81646bd96be1cf1b8ef8ab6&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4686956-fx-weekly-greenback-holds-firm-amid-global-policy-divergence&c=5547245119558670504&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  The US dollar index was unchanged over the week on Fed tightening expectations; the yen fell for a fifth straight week amid fiscal concerns.
- [美元ETF-PowerShares DB收涨0.34%，成交额5676.08万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6b9c81646bd96be1cf1b8ef8ab6&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrp4806408.shtml&c=16359003960317557823&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，美元ETF-PowerShares DB（UUP）收涨0.34%，报29.78美元，成交额5676.08万美元，市值5.91亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.78 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 30.02 (-0.8%), 50d 29.56 (+0.7%), 200d 28.44 (+4.7%); 50d above 200d
Momentum: RSI(14) 48.1 | MACD 0.055 vs signal 0.143 (histogram -0.088)
Returns: 1d +0.0% | 5d +0.3% | 1m +0.2% | 3m +3.6%
52-week range: 26.47 - 30.50 (now 82.1% of the way up)
Volatility: ATR(14) 0.16 (0.5% of price) | annualised 20d 11.6%
Volume: 0.03x the 20-day average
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
Three-year record: +5.7% a year | beta to the market -13.21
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
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 11.7% of open interest (50,343 contracts)
Change on the week: +9.1% of open interest
Crowding: 95% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +2.3% (10.93M) over 7d | 1 month: +0.7% (3.41M) over 31d | 3 months: +57.0% (177.05M) over 90d
Shares outstanding: 16.38M | fund size: 487.87M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Europe Is Near a Record. Cuba Didn't Put It There](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c687de4c4a2d80209368bac60b7d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2feurope-is-near-a-record-cuba-did-not-put-it-there-2612%2f&c=17930687644346638271&mkt=en-us)  
  <sub>ainvest, 12h ago</sub>  
  European equities stayed near records after the U.S. strike on Cuba, with the STOXX 600 up 0.2% to 663.13. The strike removed no oil or European revenue; Brent fell 0.7% to $90.15 as Cuba imported ...
- [EUDG's $0.1707 Dividend Is Smaller Than Its Annual Fee](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c687de4c4a2d80209368bac60b7d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2feudgs-0-point-1707-dividend-is-smaller-than-its-annual-fee-2612%2f&c=13267019680165482203&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  WisdomTree Europe Quality Dividend Growth Fund (EUDG) declared a $0.17068 quarterly distribution, payable Dec. 30 to holders of record Dec. 28.
- [Vanguard FTSE Europe ETF (VGK)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c687de4c4a2d80209368bac60b7d&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fVGK%2fseasonality%2f&c=1539997947084051104&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [欧洲ETF-Vanguard MSCI开盘下跌0.86%，报84.87美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c687de4c4a2d80209368bac60b7d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-28%2fdoc-inkftcna6012117.shtml&c=18114210313327767170&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  欧洲ETF-Vanguard MSCI（VGK）周一美股开盘下跌0.86%，报84.87美元。欧洲ETF-Vanguard MSCI当前市值约为298.63亿美元。 此前一个交易日，欧洲ETF-Vanguard MSCI收盘上涨1.17%，报84.03美元。过去5个交易日，欧洲ETF-Vanguard MSCI累计上涨3.69%。年初至今，欧洲ETF-Vanguard MSCI累计上涨1.27%。
- [欧洲ETF-Vanguard MSCI收跌0.46%，成交额1.49亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c687de4c4a2d80209368bac60b7d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuiu5795324.shtml&c=17703511602416705592&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，欧洲ETF-Vanguard MSCI（VGK）收跌0.46%，报85.22美元，成交额1.49亿美元，市值299.75亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.90 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 84.79 (+0.1%), 50d 86.18 (-1.5%), 200d 87.56 (-3.0%); 50d below 200d
Momentum: RSI(14) 49.3 | MACD -0.456 vs signal -0.694 (histogram 0.238)
Returns: 1d -0.4% | 5d +1.6% | 1m -1.2% | 3m -3.4%
52-week range: 79.18 - 93.19 (now 40.8% of the way up)
Volatility: ATR(14) 0.96 (1.1% of price) | annualised 20d 16.3%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Europe Stock
What it holds: P/E 16.03 | P/B 2.25 | P/S 1.50 | 3y earnings growth n/a
Yield: 3.0%
Three-year record: +13.8% a year | beta to the market 0.85
Cost and size: expense ratio 0.06% | net assets 36.32B
What it is made of: Stocks 99.1%, Cash 0.6%, Other 0.3%
Largest holdings: ASML Holding NV 3.4%, Roche Holding AG Ordinary Shares new 2.2%, HSBC Holdings PLC 1.9%, Novartis AG Registered Shares 1.9%, Shell PLC 1.8%
Sector mix: Financial services 24.4%, Industrials 18.9%, Healthcare 13.9%, Consumer defensive 8.3%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 11.2% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 83.4% | hold 16.6% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +22.4% above the current prices
Holdings read: ASML.AS, ROP.SW, HSBA.L, NOVN.SW, SHEL.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 2.2% of open interest (487,714 contracts)
Change on the week: +1.4% of open interest
Crowding: 77% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -2.3% (-853.03M) over 7d | 1 month: -2.7% (-995.16M) over 33d | 3 months: -2.5% (-947.40M) over 95d
Shares outstanding: 426.51M | fund size: 36.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VWO - Vanguard FTSE Emerging Markets ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c68b0c564523904a4bd094b5b04f&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fVWO%2fdividends%2fdividend-growth&c=3198029145497017735&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c68b0c564523904a4bd094b5b04f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.
- [新兴市场ETF-Vanguard MSCI收跌0.44%，成交额9.75亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c68b0c564523904a4bd094b5b04f&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuis9944528.shtml&c=16231236215964036471&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，新兴市场ETF-Vanguard MSCI（VWO）收跌0.44%，报52.3美元，成交额9.75亿美元，市值1133.45亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.37 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 53.27 (-1.7%), 50d 54.61 (-4.1%), 200d 57.77 (-9.3%); 50d below 200d
Momentum: RSI(14) 42.9 | MACD -0.676 vs signal -0.711 (histogram 0.035)
Returns: 1d +0.1% | 5d -1.0% | 1m -3.2% | 3m -12.2%
52-week range: 50.62 - 61.44 (now 16.2% of the way up)
Volatility: ATR(14) 0.84 (1.6% of price) | annualised 20d 20.2%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Diversified Emerging Mkts
What it holds: P/E 4.68 | P/B 1.98 | P/S 1.65 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +12.3% a year | beta to the market 0.77
Cost and size: expense ratio 0.06% | net assets 153.36B
What it is made of: Stocks 95.1%, Cash 4.4%, Other 0.4%, Preferred 0.0%
Largest holdings: Taiwan Semiconductor Manufacturing Co Ltd 14.9%, Tencent Holdings Ltd 2.5%, Alibaba Group Holding Ltd Ordinary Shares 1.9%, MediaTek Inc 1.6%, China Construction Bank Corp Class H 1.0%
Sector mix: Technology 30.7%, Financial services 21.3%, Consumer cyclical 9.7%, Industrials 7.6%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 21.9% of the fund by weight  -- thin, so read this as a fact about that slice rather than the fund
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.32 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +62.9% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 2.5% of open interest (1,065,944 contracts)
Change on the week: +3.9% of open interest
Crowding: 47% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 74.27B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.54 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 70.80 (+3.9%), 50d 73.89 (-0.5%), 200d 87.66 (-16.1%); 50d below 200d
Momentum: RSI(14) 56.6 | MACD 0.207 vs signal -0.587 (histogram 0.794)
Returns: 1d +0.4% | 5d +0.4% | 1m +5.3% | 3m -14.6%
52-week range: 64.56 - 102.94 (now 23.4% of the way up)
Volatility: ATR(14) 1.61 (2.2% of price) | annualised 20d 17.7%
Volume: 0.19x the 20-day average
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
Three-year record: +13.3% a year | beta to the market 0.13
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
Weighted price target: +53.7% above the current prices
Holdings read: MELI, YPF, VIST, GGAL, PAM
Recent rating changes among them:
  - MELI: 2026-11-19 B of A Securities: main, Buy -> Buy
  - YPF: 2026-12-01 UBS: up, Neutral -> Buy
  - VIST: 2026-11-18 UBS: main, Buy -> Buy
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
Share count change: 1 week: -3.2% (-17.11M) over 7d | 1 month: -22.9% (-154.88M) over 31d | 3 months: -22.8% (-154.25M) over 90d
Shares outstanding: 7.09M | fund size: 521.73M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming ARGT)

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 112.87 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 112.26 (+0.5%), 50d 112.78 (+0.1%), 200d 121.17 (-6.8%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD 0.286 vs signal -0.017 (histogram 0.303)
Returns: 1d +0.5% | 5d +0.6% | 1m +4.3% | 3m -7.1%
52-week range: 101.51 - 137.69 (now 31.4% of the way up)
Volatility: ATR(14) 2.04 (1.8% of price) | annualised 20d 27.8%
Volume: 0.07x the 20-day average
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
Three-year record: +26.7% a year | beta to the market 0.90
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.00 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.8% above the current prices
Holdings read: TEVA.TA, LUMI.TA, POLI.TA, ESLT.TA, TSEM.TA
Recent rating changes among them:
  - TEVA.TA: 2026-11-19 Barclays: main, Overweight -> Overweight
  - ESLT.TA: 2026-11-18 JP Morgan: main, Neutral -> Neutral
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 287.83M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming EIS)

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF (EPOL)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c735ee2e4032bb3bd3d5b79920fb&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEPOL%2fnews%2f&c=12159709946508865067&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 41.14 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 40.33 (+2.0%), 50d 41.98 (-2.0%), 200d 41.23 (-0.2%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD -0.469 vs signal -0.738 (histogram 0.269)
Returns: 1d +1.6% | 5d +3.5% | 1m +0.3% | 3m -6.9%
52-week range: 34.48 - 45.76 (now 59.0% of the way up)
Volatility: ATR(14) 0.70 (1.7% of price) | annualised 20d 28.8%
Volume: 0.01x the 20-day average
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
Three-year record: +26.7% a year | beta to the market 0.89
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.12 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.6% above the current prices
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
Share count change: 1 week: -3.3% (-44.81M) over 7d | 1 month: +23.0% (242.12M) over 31d | 3 months: +65.8% (513.77M) over 90d
Shares outstanding: 31.46M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Australia ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71722004e4a9e6cf0cbdbef84ee&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-australia-etf-us4642861037&c=14460139732865322138&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 27.20 +0.03 (+0.09%) No data available Try again later Snapshot Updated Dec 29, 2026 08:38:52 AM ET Historical Prices No data available Try again later ...
- [澳大利亚ETF-iShares MSCI收跌0.15%，成交额7872.65万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71722004e4a9e6cf0cbdbef84ee&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrp4795543.shtml&c=17351343301999279153&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，澳大利亚ETF-iShares MSCI（EWA）收跌0.15%，报27.17美元，成交额7872.65万美元，市值11.74亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.20 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 27.35 (-0.5%), 50d 28.19 (-3.5%), 200d 28.77 (-5.4%); 50d below 200d
Momentum: RSI(14) 47.4 | MACD -0.368 vs signal -0.457 (histogram 0.088)
Returns: 1d +0.1% | 5d +2.7% | 1m -2.4% | 3m -4.1%
52-week range: 25.60 - 30.43 (now 33.2% of the way up)
Volatility: ATR(14) 0.37 (1.4% of price) | annualised 20d 22.5%
Volume: 0.05x the 20-day average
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
Three-year record: +7.5% a year | beta to the market 0.96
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
Ratings by weight: buy 30.6% | hold 25.3% | sell 44.1% (mean 3.46 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -6.5% above the current prices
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
Direction: money going out (1 month)
Share count change: 1 week: -4.0% (-50.79M) over 7d | 1 month: -1.2% (-15.05M) over 33d | 3 months: -1.4% (-17.39M) over 95d
Shares outstanding: 45.18M | fund size: 1.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Cuba Was the Easy Test for Canada, Brazil and Mexico. January Is the Hard One](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71529914f68ac619dc91396a983&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcuba-was-the-easy-test-for-canada-brazil-and-mexico-january-is-the-hard-one-2612%2f&c=3361640225227825514&mkt=en-us)  
  <sub>ainvest, 18h ago</sub>  
  The December 28 U.S. strike on Havana was a contained test for the Canada-Brazil-Mexico framework, not a supply shock.
- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71529914f68ac619dc91396a983&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Insider, 30h ago</sub>  
  Live iShares MSCI Canada ETF price, chart, historical prices and fund holdings from Markets Insider.
- [加拿大ETF-iShares MSCI收跌0.1%，成交额2.39亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71529914f68ac619dc91396a983&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuir4905224.shtml&c=2823175730496389168&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，加拿大ETF-iShares MSCI（EWC）收跌0.1%，报58.03美元，成交额2.39亿美元，市值75.73亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.88 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 57.50 (+0.7%), 50d 58.72 (-1.4%), 200d 58.71 (-1.4%); 50d above 200d
Momentum: RSI(14) 51.7 | MACD -0.232 vs signal -0.459 (histogram 0.227)
Returns: 1d -0.2% | 5d +1.6% | 1m +0.2% | 3m -1.8%
52-week range: 53.21 - 62.64 (now 49.6% of the way up)
Volatility: ATR(14) 0.72 (1.2% of price) | annualised 20d 16.2%
Volume: 0.21x the 20-day average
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
Three-year record: +18.8% a year | beta to the market 0.71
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
Weighted price target: +9.0% above the current prices
Holdings read: RY, TD, SHOP, BMO.TO, ENB.TO
Recent rating changes among them:
  - RY: 2025-08-29 Argus Research: main, Buy -> Buy
  - TD: 2026-06-01 RBC Capital: main, Outperform -> Outperform
  - SHOP: 2026-12-01 Guggenheim: init, ? -> Neutral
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
Direction: money going out (1 month)
Share count change: 1 week: -3.5% (-275.20M) over 7d | 1 month: -2.7% (-211.98M) over 33d | 3 months: +16.0% (1.04B) over 95d
Shares outstanding: 130.73M | fund size: 7.57B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.58 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 50.43 (+0.3%), 50d 51.08 (-1.0%), 200d 51.19 (-1.2%); 50d below 200d
Momentum: RSI(14) 50.3 | MACD -0.149 vs signal -0.332 (histogram 0.183)
Returns: 1d -0.4% | 5d +1.5% | 1m -1.2% | 3m -0.1%
52-week range: 46.79 - 54.72 (now 47.7% of the way up)
Volatility: ATR(14) 0.76 (1.5% of price) | annualised 20d 21.1%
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
Three-year record: +12.6% a year | beta to the market 1.10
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.98 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +6.0% above the current prices
Holdings read: SPOT, VOLV-B.ST, ATCO-A.ST, ASSA-B.ST
Recent rating changes among them:
  - SPOT: 2026-12-08 Stifel: init, ? -> Buy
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
Share count change: 1 week: -5.2% (-77.51M) over 7d | 1 month: +27.1% (302.77M) over 33d | 3 months: +93.2% (684.13M) over 95d
Shares outstanding: 28.04M | fund size: 1.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Germany ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c702eca74b31a8c92af588d41b64&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-germany-etf-us4642868065&c=5476985165490740358&mkt=en-us)  
  <sub>Insider, 26h ago</sub>  
  Live iShares MSCI Germany ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Europe markets extend gains in subdued trading as oil prices and yields rise](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c702eca74b31a8c92af588d41b64&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687082-europe-markets-extend-gains-in-subdued-trading-as-oil-prices-and-yields-rise&c=5577636865408143517&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  European stocks edged higher, with the Stoxx 600 up 0.09% to 659.2; Germany's DAX gained 0.30% and France's CAC 0.14%.
- [德国ETF-iShares MSCI收跌0.78%，成交额6531.43万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c702eca74b31a8c92af588d41b64&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrq9842593.shtml&c=652319313717286790&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，德国ETF-iShares MSCI（EWG）收跌0.78%，报40.92美元，成交额6531.43万美元，市值19.64亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.90 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 40.15 (+1.9%), 50d 41.01 (-0.3%), 200d 41.80 (-2.1%); 50d below 200d
Momentum: RSI(14) 55.0 | MACD -0.072 vs signal -0.306 (histogram 0.234)
Returns: 1d -0.0% | 5d +2.4% | 1m +1.0% | 3m -2.4%
52-week range: 38.08 - 44.59 (now 43.4% of the way up)
Volatility: ATR(14) 0.51 (1.3% of price) | annualised 20d 17.5%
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
Three-year record: +14.1% a year | beta to the market 0.90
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
Ratings by weight: buy 76.0% | hold 24.0% | sell 0.0% (mean 2.01 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 79.50M | fund size: 3.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [意大利ETF-iShares MSCI收跌1.38%，成交额1091.58万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c70b01d74fa3b1791566c5263e5d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrq9850519.shtml&c=15989103723217533878&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，意大利ETF-iShares MSCI（EWI）收跌1.38%，报55.76美元，成交额1091.58万美元，市值11.75亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.69 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 55.07 (+1.1%), 50d 55.86 (-0.3%), 200d 58.22 (-4.3%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD -0.163 vs signal -0.434 (histogram 0.271)
Returns: 1d -0.1% | 5d +2.1% | 1m -0.2% | 3m -6.5%
52-week range: 50.70 - 63.35 (now 39.5% of the way up)
Volatility: ATR(14) 0.81 (1.5% of price) | annualised 20d 22.2%
Volume: 0.01x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.93 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +16.8% above the current prices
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
Share count change: 1 week: -4.7% (-50.81M) over 7d | 1 month: -15.3% (-186.10M) over 33d | 3 months: -1.2% (-12.22M) over 95d
Shares outstanding: 18.48M | fund size: 1.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f989b5455ca7877e7684398ad1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 16h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares MSCI Japan ETF (EWJ)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f989b5455ca7877e7684398ad1&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWJ%2flatest-news%2f&c=2141268834422774823&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [Forget Cuba, The Biggest Risk Heading Into 2027 Is Japan](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f989b5455ca7877e7684398ad1&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980662-forget-cuba-biggest-risk-heading-into-2027-is-japan&c=17940405939812091355&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  The bear case on Nasdaq: hot CPI could lift USD/JPY, risking currency intervention; Japan's US T-bill holdings fell almost 80% YTD through October.
- [币安将为 13 种 ETF 对应的 bStocks 发放潜在年末追加分配](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f989b5455ca7877e7684398ad1&url=https%3a%2f%2ftw.tradingview.com%2fnews%2fpanews%3a82ce063b2acdf%3a0%2f&c=15849390354126864486&mkt=en-us)  
  <sub>tw.tradingview, 17h ago</sub>  
  PANews 12月29日消息，币安发布公告称，将通过 bStocks 向符合条件的用户发放 EWY、EWZ、EWZS、EWT、EWJ、IWM、SOXX、IGV、ARTY、SQQQ、TQQQ、UVXY 和 SPY 对应 ETF 的年末追加分配（如有）。公告称，追加分配在扣除适用的预扣税、手续费、成本及其他费用后，净额将再投资于相同标的证券的额外单位或零碎份额，符合条件的用户将以对应的 bStock ...
- [日本ETF-iShares MSCI收跌0.41%，成交额1.65亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f989b5455ca7877e7684398ad1&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuiw1422687.shtml&c=3872534469496936437&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，日本ETF-iShares MSCI（EWJ）收跌0.41%，报89.5美元，成交额1.65亿美元，市值224.6亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.71 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 89.00 (+0.8%), 50d 90.34 (-0.7%), 200d 92.01 (-2.5%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD -0.193 vs signal -0.573 (histogram 0.380)
Returns: 1d +0.2% | 5d +0.3% | 1m +0.7% | 3m -7.1%
52-week range: 80.74 - 99.32 (now 48.3% of the way up)
Volatility: ATR(14) 1.28 (1.4% of price) | annualised 20d 21.1%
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
Three-year record: +15.3% a year | beta to the market 0.88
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.60 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.4% above the current prices
Holdings read: 8306.T, 7203.T, 6758.T, 6501.T, 6098.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 1.3% of open interest (20,591 contracts)
Change on the week: -8.0% of open interest
Crowding: 30% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.3% (-302.29M) over 7d | 1 month: -4.1% (-985.66M) over 33d | 3 months: +13.1% (2.69B) over 95d
Shares outstanding: 259.78M | fund size: 23.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c706248040d6895616193efdf1d4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live iShares MSCI Switzerland ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares MSCI Switzerland ETF (EWL)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c706248040d6895616193efdf1d4&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWL%2fnews%2f&c=6370352441420844284&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.51 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 62.34 (+0.3%), 50d 63.32 (-1.3%), 200d 61.99 (+0.8%); 50d above 200d
Momentum: RSI(14) 49.9 | MACD -0.216 vs signal -0.389 (histogram 0.173)
Returns: 1d -0.7% | 5d +1.6% | 1m -2.4% | 3m +4.2%
52-week range: 56.31 - 66.56 (now 60.5% of the way up)
Volatility: ATR(14) 0.69 (1.1% of price) | annualised 20d 16.0%
Volume: 0.02x the 20-day average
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
Ratings by weight: buy 65.9% | hold 34.1% | sell 0.0% (mean 2.44 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +2.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 28.62M | fund size: 1.79B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.94 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 60.82 (+1.8%), 50d 62.51 (-0.9%), 200d 65.06 (-4.8%); 50d below 200d
Momentum: RSI(14) 53.6 | MACD -0.261 vs signal -0.617 (histogram 0.357)
Returns: 1d -0.0% | 5d +1.2% | 1m +3.5% | 3m -9.0%
52-week range: 55.33 - 71.61 (now 40.6% of the way up)
Volatility: ATR(14) 0.92 (1.5% of price) | annualised 20d 18.5%
Volume: 0.15x the 20-day average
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
Three-year record: +14.9% a year | beta to the market 1.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.55 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +44.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 5.55M | fund size: 343.77M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Spain's 5.2 Million November Tax Payments Were One-Off. The Consumer Slowdown May Not Be](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c70ef3b2411abf34c81e641b89cf&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fspains-5-point-2-million-november-tax-payments-were-one-off-the-consumer-slowdown-may-not-be-2612%2f&c=7853125460697379468&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  An estimated 5.2 million Spanish taxpayers faced a Nov. 5 payment of the remaining 40% of their 2025 income-tax bill.
- [西班牙ETF-iShares MSCI收跌0.82%，成交额835.16万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c70ef3b2411abf34c81e641b89cf&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrq9842857.shtml&c=6751051836809201649&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，西班牙ETF-iShares MSCI（EWP）收跌0.82%，报55.86美元，成交额835.16万美元，市值18.98亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.76 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 55.86 (-0.2%), 50d 57.03 (-2.2%), 200d 58.22 (-4.2%); 50d below 200d
Momentum: RSI(14) 47.4 | MACD -0.513 vs signal -0.689 (histogram 0.176)
Returns: 1d -0.2% | 5d +1.8% | 1m -3.1% | 3m -7.1%
52-week range: 51.63 - 63.23 (now 35.6% of the way up)
Volatility: ATR(14) 0.78 (1.4% of price) | annualised 20d 18.6%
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
Three-year record: +26.7% a year | beta to the market 0.80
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
Ratings by weight: buy 55.5% | hold 44.5% | sell 0.0% (mean 2.21 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 37.35M | fund size: 2.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Taiwan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7239157472584726b6b46e70a51&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewt&c=16102284783825079396&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 76.60 +0.72 (+0.95%) No data available Try again later Snapshot Updated Dec 29, 2026 07:59:01 AM ET Historical Prices No data available Try again later ...
- [Taiwan pushes back at Trump over China claims, says 'America's AI ambitions need Taiwan'](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7239157472584726b6b46e70a51&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687130-taiwan-pushes-back-at-trump-over-china-claims-says-americas-ai-ambitions-need-taiwan&c=10787589747871039890&mkt=en-us)  
  <sub>Seeking Alpha, 12h ago</sub>  
  Taiwan pushed back against U.S. President Donald Trump's repeated suggestions that the self-governed island is part of China, saying his remarks undermine cooperation with Washington to maintain ...
- [币安将为 13 种 ETF 对应的 bStocks 发放潜在年末追加分配](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7239157472584726b6b46e70a51&url=https%3a%2f%2ftw.tradingview.com%2fnews%2fpanews%3a82ce063b2acdf%3a0%2f&c=15849390354126864486&mkt=en-us)  
  <sub>tw.tradingview, 17h ago</sub>  
  PANews 12月29日消息，币安发布公告称，将通过 bStocks 向符合条件的用户发放 EWY、EWZ、EWZS、EWT、EWJ、IWM、SOXX、IGV、ARTY、SQQQ、TQQQ、UVXY 和 SPY 对应 ETF 的年末追加分配（如有）。公告称，追加分配在扣除适用的预扣税、手续费、成本及其他费用后，净额将再投资于相同标的证券的额外单位或零碎份额，符合条件的用户将以对应的 bStock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.89 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 81.86 (-6.1%), 50d 90.31 (-14.9%), 200d 96.39 (-20.2%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -4.322 vs signal -4.428 (histogram 0.106)
Returns: 1d +1.3% | 5d -2.8% | 1m -11.3% | 3m -32.6%
52-week range: 63.33 - 118.00 (now 24.8% of the way up)
Volatility: ATR(14) 3.67 (4.8% of price) | annualised 20d 68.9%
Volume: 0.05x the 20-day average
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
Three-year record: +26.5% a year | beta to the market 1.42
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
Weighted price target: +62.8% above the current prices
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
Share count change: 1 week: +6.2% (517.61M) over 7d | 1 month: -11.2% (-1.13B) over 33d | 3 months: +13.8% (1.08B) over 95d
Shares outstanding: 115.74M | fund size: 8.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [英国ETF-iShares MSCI收跌0.09%，成交额7049.07万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c700aa2146ee9616d66fddfc2554&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuir4911810.shtml&c=16395999329297993213&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，英国ETF-iShares MSCI（EWU）收跌0.09%，报46.49美元，成交额7049.07万美元，市值38.45亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.13 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 46.34 (-0.4%), 50d 46.87 (-1.6%), 200d 46.97 (-1.8%); 50d below 200d
Momentum: RSI(14) 48.6 | MACD -0.253 vs signal -0.345 (histogram 0.091)
Returns: 1d -0.8% | 5d +1.8% | 1m -1.5% | 3m -1.5%
52-week range: 43.85 - 49.39 (now 41.2% of the way up)
Volatility: ATR(14) 0.57 (1.2% of price) | annualised 20d 18.6%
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
Three-year record: +16.3% a year | beta to the market 0.68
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.01 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +17.2% above the current prices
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
Share count change: 1 week: -3.2% (-117.52M) over 7d | 1 month: -4.2% (-157.17M) over 33d | 3 months: -2.3% (-85.10M) over 95d
Shares outstanding: 78.03M | fund size: 3.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Cuba Was the Easy Test for Canada, Brazil and Mexico. January Is the Hard One](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72894544312bcf8c01c3ded665d&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcuba-was-the-easy-test-for-canada-brazil-and-mexico-january-is-the-hard-one-2612%2f&c=3361640225227825514&mkt=en-us)  
  <sub>ainvest, 18h ago</sub>  
  The December 28 U.S. strike on Havana was a contained test for the Canada-Brazil-Mexico framework, not a supply shock.
- [iShares MSCI Mexico ETF (EWW)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72894544312bcf8c01c3ded665d&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWW%2flatest-news%2f&c=11875460064645588513&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.29 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 70.85 (+0.6%), 50d 73.43 (-2.9%), 200d 75.27 (-5.3%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -0.763 vs signal -1.102 (histogram 0.339)
Returns: 1d -0.1% | 5d +2.4% | 1m -3.3% | 3m -1.1%
52-week range: 67.05 - 81.23 (now 29.9% of the way up)
Volatility: ATR(14) 1.26 (1.8% of price) | annualised 20d 21.9%
Volume: 0.05x the 20-day average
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
Three-year record: +5.4% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +13.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 18.90M | fund size: 1.35B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7208a824f56a8fd3e8e3fcd46ae&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Business Insider, 13h ago</sub>  
  Latest quote: 126.83 +1.87 (+1.50%) No data available Try again later Snapshot Updated Dec 29, 2026 08:36:01 AM ET Historical Prices No data available Try again later ...
- [Japan and Korea closed higher. Their index levels describe a handful of stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7208a824f56a8fd3e8e3fcd46ae&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapan-and-korea-closed-higher-their-index-levels-describe-a-handful-of-stocks-2612%2f&c=1582868673323221680&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  KOSPI and Nikkei gains were driven by a handful of chip stocks, with KOSPI up 1.93% to 5,238.44 and Nikkei up 1.35% to 60,755.81.
- [South Korea plans income tax cuts to ease cost-of-living pressures](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7208a824f56a8fd3e8e3fcd46ae&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687073-south-korea-plans-income-tax-cuts-to-ease-cost-of-living-pressures&c=11127925867854194835&mkt=en-us)  
  <sub>Seeking Alpha, 15h ago</sub>  
  South Korea proposes higher income-tax thresholds and a 250,000-won monthly meal exemption, with about 2.6T won less revenue projected in 2027.
- [IShares, Inc. - iShares MSCI South Korea ETF Announces Special Dividend for iShares MSCI South Korea ETF, Effective 15 December 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7208a824f56a8fd3e8e3fcd46ae&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fishares-inc-ishares-msci-south-korea-etf-announces-special-dividend-for-ishares-msci-south-korea-ce7959d8d88fff23&c=17915790846742550849&mkt=en-us)  
  <sub>MarketScreener, 14h ago</sub>  
  Shares, Inc. - iShares MSCI South Korea ETF announced that there has been a special dividend for iShares MSCI South Korea ETF of USD 10.099875 per share. The effective date of this Corporate Action ...
- [Kospi Index Surges 22% Despite AI Selloff in 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7208a824f56a8fd3e8e3fcd46ae&url=https%3a%2f%2faskfuzz.ai%2fdiscover%2fnews%2fglobal%2fkospi-index-surges-22-despite-ai-selloff-in-2026&c=2175010175733277098&mkt=en-us)  
  <sub>askfuzz.ai, 23h ago</sub>  
  South Korea's Kospi index surged over 22% in 2026, initially reaching record highs before a global AI selloff eroded gains. The rally was primarily driven by semiconductor giants Samsung ...
- [币安将为 13 种 ETF 对应的 bStocks 发放潜在年末追加分配](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7208a824f56a8fd3e8e3fcd46ae&url=https%3a%2f%2ftw.tradingview.com%2fnews%2fpanews%3a82ce063b2acdf%3a0%2f&c=15849390354126864486&mkt=en-us)  
  <sub>tw.tradingview, 17h ago</sub>  
  PANews 12月29日消息，币安发布公告称，将通过 bStocks 向符合条件的用户发放 EWY、EWZ、EWZS、EWT、EWJ、IWM、SOXX、IGV、ARTY、SQQQ、TQQQ、UVXY 和 SPY 对应 ETF 的年末追加分配（如有）。公告称，追加分配在扣除适用的预扣税、手续费、成本及其他费用后，净额将再投资于相同标的证券的额外单位或零碎份额，符合条件的用户将以对应的 bStock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 126.96 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 136.10 (-6.7%), 50d 141.36 (-10.2%), 200d 164.52 (-22.8%); 50d below 200d
Momentum: RSI(14) 42.8 | MACD -5.292 vs signal -4.865 (histogram -0.427)
Returns: 1d +1.6% | 5d -0.4% | 1m -6.6% | 3m -32.1%
52-week range: 97.22 - 219.20 (now 24.4% of the way up)
Volatility: ATR(14) 5.59 (4.4% of price) | annualised 20d 69.0%
Volume: 0.07x the 20-day average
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
Three-year record: +33.0% a year | beta to the market 2.70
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
Share count change: 1 week: +1.1% (241.28M) over 7d | 1 month: -1.2% (-258.31M) over 33d | 3 months: +15.4% (2.83B) over 95d
Shares outstanding: 167.24M | fund size: 21.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Brazil ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-brazil-etf-us4642864007&c=13141490501046829478&mkt=en-us)  
  <sub>Business Insider, 24h ago</sub>  
  Latest quote: 30.14 +0.02 (+0.07%) No data available Try again later Snapshot Updated Dec 29, 2026 12:38:12 AM ET Historical Prices No data available Try again later ...
- [Cuba Was the Easy Test for Canada, Brazil and Mexico. January Is the Hard One](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcuba-was-the-easy-test-for-canada-brazil-and-mexico-january-is-the-hard-one-2612%2f&c=3361640225227825514&mkt=en-us)  
  <sub>ainvest, 18h ago</sub>  
  The December 28 U.S. strike on Havana was a contained test for the Canada-Brazil-Mexico framework, not a supply shock.
- [China's JD.com in talks to acquire minority stake in Brazil's Magazine Luiza - report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687069-chinas-jdcom-in-talks-to-acquire-minority-stake-in-brazils-magazine-luiza---report&c=8818748102484348577&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  Valor Economico reports JD.com is in talks to acquire a minority stake in Brazil's Magazine Luiza; shareholders removed a 20% takeover rule.
- [Trump’s Cuba Strike Tests Bloc Backed by Carney, Lula, Sheinbaum](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2fwww.ainvest.com%2fnews%2ftrumps-cuba-strike-tests-bloc-backed-by-carney-lula-sheinbaum-2612%2f&c=17312283911964008988&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  It was the first major test of the trilateral cooperation framework that Mark Carney, Luiz Inácio Lula da Silva and Claudia Sheinbaum launched at the G20 in Florida two weeks earlier. The test ...
- [币安将为 13 种 ETF 对应的 bStocks 发放潜在年末追加分配](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2ftw.tradingview.com%2fnews%2fpanews%3a82ce063b2acdf%3a0%2f&c=15849390354126864486&mkt=en-us)  
  <sub>tw.tradingview, 17h ago</sub>  
  PANews 12月29日消息，币安发布公告称，将通过 bStocks 向符合条件的用户发放 EWY、EWZ、EWZS、EWT、EWJ、IWM、SOXX、IGV、ARTY、SQQQ、TQQQ、UVXY 和 SPY 对应 ETF 的年末追加分配（如有）。公告称，追加分配在扣除适用的预扣税、手续费、成本及其他费用后，净额将再投资于相同标的证券的额外单位或零碎份额，符合条件的用户将以对应的 bStock ...
- [Cuba e chips pressionam NY; Ibovespa futuro cai 1,29%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2fwww.spacemoney.com.br%2feconomia%2fexterior%2fcuba-chips-bolsas-focus-ibovespa%2f&c=7156136071015806758&mkt=en-us)  
  <sub>SpaceMoney, 31h ago</sub>  
  Os mercados retomam a semana após o feriado de Natal em tom de cautela, com o Ibovespa futuro recuando 1,29%, aos 167.630 pontos, e o dólar futuro subindo 0,41%, a R$ 5,675, às 9h21. O EWZ, principal ...
- [Pnad e estatísticas fiscais do Banco Central são destaque do dia; Ibovespa em dólar sobe hoje (29)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72579f34a0db3df884defc3b90e&url=https%3a%2f%2fwww.moneytimes.com.br%2fpnad-e-estatisticas-fiscais-do-banco-central-sao-destaque-do-dia-ibovespa-em-dolar-sobe-hoje-29-rens%2f&c=16424079349463346013&mkt=en-us)  
  <sub>Money Times, 16h ago</sub>  
  A baixa liquidez da última semana de 2026 continua afetando os mercados nesta terça-feira (29). Lá fora, os investidores acompanham com maior proximidade ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.19 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 30.41 (-0.7%), 50d 32.28 (-6.5%), 200d 35.90 (-15.9%); 50d below 200d
Momentum: RSI(14) 44.9 | MACD -0.601 vs signal -0.795 (histogram 0.194)
Returns: 1d +0.2% | 5d +0.2% | 1m -8.8% | 3m -17.2%
52-week range: 28.54 - 43.54 (now 11.0% of the way up)
Volatility: ATR(14) 0.69 (2.3% of price) | annualised 20d 26.2%
Volume: 0.06x the 20-day average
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
Three-year record: +1.3% a year | beta to the market 0.76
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
Weighted price target: +32.4% above the current prices
Holdings read: NU, ITUB4, VALE3.SA, PETR3.SA, B3SA3.SA
Recent rating changes among them:
  - NU: 2026-11-30 B of A Securities: main, Underperform -> Underperform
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 6.05B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.52 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 60.45 (+0.1%), 50d 62.13 (-2.6%), 200d 65.86 (-8.1%); 50d below 200d
Momentum: RSI(14) 48.5 | MACD -0.410 vs signal -0.654 (histogram 0.245)
Returns: 1d -0.1% | 5d +0.8% | 1m -1.0% | 3m -6.7%
52-week range: 56.26 - 81.60 (now 16.8% of the way up)
Volatility: ATR(14) 1.19 (2.0% of price) | annualised 20d 25.2%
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
Three-year record: +20.6% a year | beta to the market 1.15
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.84 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +28.5% above the current prices
Holdings read: AU, GFI.JO, NPN.JO, FSR.JO, MTN.JO
Recent rating changes among them:
  - AU: 2026-12-03 JP Morgan: main, Overweight -> Overweight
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 478.11M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming EZA)

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [VanEck Gold Miners ETF (GDX)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fGDX%2fseasonality%2f&c=13186595136831654863&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [At 61, He Put $80,000 Into Wheaton Precious Metals, a Company That Buys Gold From Other People’s Mines. Now 70, He Has About $510,100 and a Dividend Twice as Big](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2f247wallst.com%2fpersonal-finance%2f2026%2f12%2f28%2fat-61-he-put-80000-into-wheaton-precious-metals-a-company-that-buys-gold-from-other-peoples-mines-now-70-he-has-about-510100-and-a-dividend-twice-as-big%2f&c=15922988802363469775&mkt=en-us)  
  <sub>24/7 Wall St., 23h ago</sub>  
  At 61, a retiree put $80,000 into Wheaton Precious Metals and took every dividend in cash. Now 70, his shares are worth about $510,100 and his yearly dividends have more than doubled.
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 15h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Canada's Export Record Is Mostly Gold — and the Pipe Is Full](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcanadas-export-record-is-mostly-gold-and-the-pipe-is-full-2612%2f&c=6470828723455600532&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  Canada's record non-US export share is largely a gold-price and tariff-exemption artifact, not broad diversification, the article argues.
- [Gold Fell on the Cuba Strike. The Market Read the Arithmetic.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-fell-on-the-cuba-strike-the-market-read-the-arithmetic-2612%2f&c=12900716366198456313&mkt=en-us)  
  <sub>ainvest, 20h ago</sub>  
  The U.S. strike on a Cuban naval shipyard produced a muted market reaction, as it changed no global supply, cash-flow or discount-rate channel.
- [vaneck gold miners etf - GDX](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2fwww.foxbusiness.com%2fquote%3fstockTicker%3dGDX&c=8764090738694950015&mkt=en-us)  
  <sub>Fox Business, 31h ago</sub>  
  Check out the latest Vaneck Gold Miners Etf (GDX) stock quote and chart. View real-time stock prices & the company’s financial overview to help with your trading & investment.
- [#160: Gold-Puts verkaufen 2027: So handle ich Rohstoffoptionen](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f7ef7447c4a341265899d0d678&url=https%3a%2f%2fplus.rtl.de%2feichhorn-coaching-der-podcast-fur-optionen-und-borse-p_14844%2faudio%2f160-gold-puts-verkaufen-2027-so-handle-ich-rohstoffoptionen-c_2286607&c=4599719790006740092&mkt=en-us)  
  <sub>plus.rtl, 23h ago</sub>  
  #160: Gold-Puts verkaufen 2027: So handle ich Rohstoffoptionen aus Eichhorn Coaching - Der Podcast für Optionen und Börse ► Alle Folgen auf RTL+ Podcast!

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.25 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 78.49 (-2.8%), 50d 79.76 (-4.4%), 200d 85.71 (-11.0%); 50d below 200d
Momentum: RSI(14) 44.8 | MACD -0.968 vs signal -0.976 (histogram 0.007)
Returns: 1d -0.5% | 5d -0.3% | 1m -3.7% | 3m -14.4%
52-week range: 68.40 - 115.84 (now 16.6% of the way up)
Volatility: ATR(14) 2.55 (3.3% of price) | annualised 20d 35.9%
Volume: 0.05x the 20-day average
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
Three-year record: +36.4% a year | beta to the market 0.94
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.60 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.4% above the current prices
Holdings read: AEM.TO, NEM, ABX.TO, FNV.TO, WPM.TO
Recent rating changes among them:
  - AEM.TO: 2026-11-02 Freedom Broker: up, Hold -> Buy
  - NEM: 2026-12-07 UBS: main, Buy -> Buy
  - ABX.TO: 2026-12-07 UBS: main, Buy -> Buy
  - FNV.TO: 2026-12-07 UBS: main, Buy -> Buy
  - WPM.TO: 2026-12-07 UBS: main, Buy -> Buy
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
Share count change: 1 week: -0.5% (-109.19M) over 7d | 1 month: -2.2% (-533.39M) over 31d | 3 months: -3.9% (-974.39M) over 90d
Shares outstanding: 316.21M | fund size: 24.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Two AI Software Stocks I'd Own With Treasuries Yielding 5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6dddc604905a893cde951a34b57&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980762-two-ai-software-stocks-id-own-with-treasuries-yielding-5-percent&c=1920068061886708533&mkt=en-us)  
  <sub>Seeking Alpha, 13h ago</sub>  
  The bull case for ServiceNow and Adobe: cash generation supports both, with ServiceNow's sticky workflows and Adobe's non-creative growth.
- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6dddc604905a893cde951a34b57&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 26h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.
- [币安将为 13 种 ETF 对应的 bStocks 发放潜在年末追加分配](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6dddc604905a893cde951a34b57&url=https%3a%2f%2ftw.tradingview.com%2fnews%2fpanews%3a82ce063b2acdf%3a0%2f&c=15849390354126864486&mkt=en-us)  
  <sub>tw.tradingview, 17h ago</sub>  
  PANews 12月29日消息，币安发布公告称，将通过 bStocks 向符合条件的用户发放 EWY、EWZ、EWZS、EWT、EWJ、IWM、SOXX、IGV、ARTY、SQQQ、TQQQ、UVXY 和 SPY 对应 ETF 的年末追加分配（如有）。公告称，追加分配在扣除适用的预扣税、手续费、成本及其他费用后，净额将再投资于相同标的证券的额外单位或零碎份额，符合条件的用户将以对应的 bStock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.98 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 101.14 (+3.8%), 50d 101.70 (+3.2%), 200d 96.54 (+8.7%); 50d above 200d
Momentum: RSI(14) 59.3 | MACD 1.131 vs signal 0.382 (histogram 0.749)
Returns: 1d +0.7% | 5d +0.4% | 1m +7.6% | 3m -0.2%
52-week range: 74.67 - 112.67 (now 79.8% of the way up)
Volatility: ATR(14) 2.58 (2.5% of price) | annualised 20d 29.9%
Volume: 0.02x the 20-day average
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
Three-year record: +8.8% a year | beta to the market 1.15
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
Weighted price target: +16.6% above the current prices
Holdings read: PANW, PLTR, MSFT, CRWD, ORCL
Recent rating changes among them:
  - PANW: 2026-12-08 Wedbush: reit, Outperform -> Outperform
  - PLTR: 2026-12-01 Stifel: init, ? -> Buy
  - MSFT: 2026-12-08 Tigress Financial: main, Buy -> Buy
  - CRWD: 2026-12-08 Wedbush: main, Outperform -> Outperform
  - ORCL: 2026-12-09 Oppenheimer: main, Outperform -> Outperform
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [How Can Investors Track the Nifty 50 Through the Global X India Nifty 50 ETF (ASX:NDIA)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71c9682454d949909c5f4aacc82&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-can-investors-track-the-nifty-50-through-the-global-x-india-nifty-50-etf-asxndia&c=15911454559446502928&mkt=en-us)  
  <sub>kalkine, 12h ago</sub>  
  A: The Global X India Nifty 50 ETF provides index exposure to large Indian companies. It trades on the ASX under the code NDIA and is classed in the Equity World Other category.
- [India Gold Imports Jump 140% as Trade Deficit Hits Record](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71c9682454d949909c5f4aacc82&url=https%3a%2f%2fdiscoveryalert.com%2fnews%2findia-gold-imports-trade-deficit-december-2026%2f&c=2694754961366977701&mkt=en-us)  
  <sub>discoveryalert.com, 23h ago</sub>  
  India gold imports hit US$9.68bn in November, yet April-November is still down 23.9%. See why oil weighed far more on the record trade deficit.
- [Global X India Active ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71c9682454d949909c5f4aacc82&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fglobal-x-india-active-etf-us37960a5526&c=9062134344013519812&mkt=en-us)  
  <sub>Business Insider, 26h ago</sub>  
  Latest quote: 28.93-0.09 (-0.31%) No data available Try again later Snapshot Updated Dec 28, 2026 03:54:01 PM ET Historical Prices No data available Try again later ...
- [How Do Global Events Impact Your Portfolio? Oil, Currency, Interest Rates and Gold Explained](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71c9682454d949909c5f4aacc82&url=https%3a%2f%2fhdfcsky.com%2fnews%2fglobal-market-shocks-impact-on-investments-oil-currency-interest-rates-gold&c=5755657176896815378&mkt=en-us)  
  <sub>hdfcsky, 19h ago</sub>  
  Explore how rising crude oil prices, rupee depreciation, higher gold import duties and RBI rate hikes impacted Indian financial markets in 2026.
- [Best low-brokerage trading platforms in India](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71c9682454d949909c5f4aacc82&url=https%3a%2f%2fwww.adgully.com%2fpost%2f25509%2fbest-low-brokerage-trading-platforms-in-india&c=2389004219491854561&mkt=en-us)  
  <sub>Adgully, 23h ago</sub>  
  Brokerage charges are an important factor when choosing an online trading platform in India. Whether investors trade occasionally or execute ...
- [Year Ender 2026 | How 2026 Rewrote The Rules Of Investment Risk And Return](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71c9682454d949909c5f4aacc82&url=https%3a%2f%2fwww.outlookbusiness.com%2fmarkets%2fyear-ender-2026-how-2026-rewrote-the-rules-of-investment-risk-and-return&c=1941992168357008100&mkt=en-us)  
  <sub>Outlook Business, 20h ago</sub>  
  As geopolitical tensions, rising interest rates, and shifting capital flows are reshaping investment returns, Indian investors are navigating a landscape where conventional assumptions about risk and ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.43 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 52.67 (-2.4%), 50d 51.10 (+0.6%), 200d 49.21 (+4.5%); 50d above 200d
Momentum: RSI(14) 41.1 | MACD 0.115 vs signal 0.418 (histogram -0.302)
Returns: 1d -0.6% | 5d -2.3% | 1m -2.5% | 3m +9.6%
52-week range: 45.42 - 54.56 (now 65.8% of the way up)
Volatility: ATR(14) 0.49 (1.0% of price) | annualised 20d 10.2%
Volume: 0.03x the 20-day average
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
Three-year record: +2.7% a year | beta to the market 0.45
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
Weighted price target: +17.7% above the current prices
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
Share count change: 1 week: +2.3% (173.46M) over 7d | 1 month: +34.1% (1.92B) over 31d | 3 months: +4.4% (320.21M) over 90d
Shares outstanding: 147.01M | fund size: 7.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Aerospace & Defense ETF (ITA)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e2e75148dd8585b047ec7ffead&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fITA%2fpress-releases%2f&c=6430363524933450650&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [iShares U.S. Aerospace & Defense ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e2e75148dd8585b047ec7ffead&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fita&c=6720567841939987611&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares U.S. Aerospace & Defense ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.42 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 73.29 (+2.9%), 50d 71.17 (+6.0%), 200d 74.80 (+0.8%); 50d below 200d
Momentum: RSI(14) 60.8 | MACD 1.199 vs signal 0.909 (histogram 0.290)
Returns: 1d -0.1% | 5d +1.0% | 1m +7.2% | 3m +8.1%
52-week range: 66.17 - 84.41 (now 50.7% of the way up)
Volatility: ATR(14) 1.37 (1.8% of price) | annualised 20d 23.3%
Volume: 0.03x the 20-day average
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
Three-year record: +22.6% a year | beta to the market 0.99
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.74 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.5% above the current prices
Holdings read: GE, RTX, BA, LMT, NOC
Recent rating changes among them:
  - GE: 2026-12-09 Evercore ISI Group: init, ? -> Outperform
  - RTX: 2026-11-24 Bernstein: main, Market Perform -> Market Perform
  - BA: 2026-12-08 TD Cowen: reit, Buy -> Buy
  - LMT: 2026-11-24 Mizuho: init, ? -> Outperform
  - NOC: 2026-11-24 Mizuho: init, ? -> Outperform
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
Share count change: 1 week: -5.8% (-715.34M) over 7d | 1 month: -13.3% (-1.78B) over 31d | 3 months: +141.8% (6.82B) over 90d
Shares outstanding: 154.16M | fund size: 11.63B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Transportation ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e5c299488a893ae36ddfb72f93&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-us-transportation-etf-us4642871929&c=18106177392216732318&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Latest quote: 80.83 +0.21 (+0.26%) No data available Try again later Snapshot Updated Dec 28, 2026 04:30:00 PM ET Historical Prices No data available Try again later ...
- [运输指数ETF-iShares收涨0.26%，成交额3179.24万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e5c299488a893ae36ddfb72f93&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyrp4787647.shtml&c=10531942061120991616&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，运输指数ETF-iShares（IYT）收涨0.26%，报80.83美元，成交额3179.24万美元，市值19.56亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.61 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 80.33 (+0.4%), 50d 81.28 (-0.8%), 200d 82.17 (-1.9%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -0.463 vs signal -0.715 (histogram 0.252)
Returns: 1d -0.3% | 5d +2.3% | 1m -2.4% | 3m +1.4%
52-week range: 72.18 - 90.01 (now 47.3% of the way up)
Volatility: ATR(14) 1.31 (1.6% of price) | annualised 20d 22.0%
Volume: 0.00x the 20-day average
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
Three-year record: +8.0% a year | beta to the market 1.13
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.81 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +23.6% above the current prices
Holdings read: UNP, UBER, CSX, UPS, DAL
Recent rating changes among them:
  - UNP: 2026-11-05 Baird: down, Outperform -> Neutral
  - UBER: 2026-12-08 MoffettNathanson: down, Buy -> Neutral
  - CSX: 2026-12-08 Jefferies: down, Buy -> Hold
  - UPS: 2026-12-08 Stifel: main, Buy -> Buy
  - DAL: 2026-12-08 TD Cowen: main, Buy -> Buy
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
Share count change: 1 week: -3.8% (-80.03M) over 7d | 1 month: -0.5% (-9.04M) over 33d | 3 months: -9.8% (-217.69M) over 95d
Shares outstanding: 24.80M | fund size: 2.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [区域银行指数ETF-SPDR KBW收跌0.1%，成交额5.67亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6cf0d424852aad4acc231057144&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuir4912516.shtml&c=11207147529134144266&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，区域银行指数ETF-SPDR KBW（KRE）收跌0.1%，报61.48美元，成交额5.67亿美元，市值36.18亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.22 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 63.27 (-3.2%), 50d 68.26 (-10.3%), 200d 70.68 (-13.4%); 50d below 200d
Momentum: RSI(14) 29.1 | MACD -2.220 vs signal -2.350 (histogram 0.130)
Returns: 1d -0.4% | 5d +0.8% | 1m -13.0% | 3m -12.3%
52-week range: 60.24 - 77.93 (now 5.5% of the way up)
Volatility: ATR(14) 1.11 (1.8% of price) | annualised 20d 16.3%
Volume: 0.03x the 20-day average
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
Three-year record: +8.4% a year | beta to the market 0.90
Cost and size: expense ratio 0.35% | net assets 4.01B
What it is made of: Stocks 99.8%, Cash 0.2%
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
Ratings by weight: buy 80.2% | hold 19.8% | sell 0.0% (mean 2.01 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +33.6% above the current prices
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
Share count change: 1 week: -0.4% (-16.33M) over 7d | 1 month: +13.8% (484.84M) over 31d | 3 months: +16.3% (558.90M) over 90d
Shares outstanding: 65.24M | fund size: 3.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Saudi Prince Alwaleed's firm sells $2B of global stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c72b3ff64816bd7278e3033b1002&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687131-saudi-prince-alwaleeds-firm-sells-2b-of-global-stocks&c=11056675551518019246&mkt=en-us)  
  <sub>Seeking Alpha, 13h ago</sub>  
  Kingdom Holding sells about $2B in stakes across more than 10 international investments through open-market trades from Nov. 18 to Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.54 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 34.59 (-3.0%), 50d 34.82 (-3.7%), 200d 37.24 (-9.9%); 50d below 200d
Momentum: RSI(14) 32.4 | MACD -0.456 vs signal -0.362 (histogram -0.093)
Returns: 1d +0.1% | 5d -1.3% | 1m -3.9% | 3m -7.9%
52-week range: 33.48 - 40.63 (now 0.8% of the way up)
Volatility: ATR(14) 0.30 (0.9% of price) | annualised 20d 14.4%
Volume: 0.05x the 20-day average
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
Three-year record: -3.4% a year | beta to the market 0.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.13 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.0% above the current prices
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
Share count change: 1 week: +0.1% (682.68K) over 7d | 1 month: +3.2% (17.38M) over 31d | 3 months: -4.4% (-25.68M) over 90d
Shares outstanding: 16.49M | fund size: 553.03M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [China to cut import tariffs on 936 goods starting Jan. 1, 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71adabe4365a4fd4a21c0f7d37e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fchina-to-cut-import-tariffs-on-936-goods-starting-jan-1-2027%2far-AA2kvF50&c=14702965186128930911&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 17h ago</sub>  
  China will adjust import tariff rates and tariff lines starting January 1, 2027, applying interim rates below most-favored-nation (MFN) levels to 936 commodities, the Customs Tariff Commission of the ...
- [Asia markets advance on chipmaker rebound, easing Cuba tensions ahead of China PMI](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71adabe4365a4fd4a21c0f7d37e&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687063-asia-markets-advance-on-chipmaker-rebound-eased-cuba-tensions-ahead-of-china-pmi&c=654834185795966772&mkt=en-us)  
  <sub>Seeking Alpha, 16h ago</sub>  
  Asian equities advanced on Tuesday as concerns over a wider U.S.-Cuba conflict eased after Havana stopped short of immediate retaliation following Monday's U.S. airstrikes, despite condemning the ...
- [中国ETF-iShares MSCI收跌1.49%，成交额7570.81万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c71adabe4365a4fd4a21c0f7d37e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuir4908417.shtml&c=16013040391160604878&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，中国ETF-iShares MSCI（MCHI）收跌1.49%，报46.89美元，成交额7570.81万美元，市值53.55亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.90 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 46.91 (-0.0%), 50d 48.29 (-2.9%), 200d 53.21 (-11.9%); 50d below 200d
Momentum: RSI(14) 45.7 | MACD -0.384 vs signal -0.560 (histogram 0.176)
Returns: 1d +0.0% | 5d +0.3% | 1m -2.3% | 3m -10.0%
52-week range: 45.88 - 64.26 (now 5.5% of the way up)
Volatility: ATR(14) 0.61 (1.3% of price) | annualised 20d 15.4%
Volume: 0.04x the 20-day average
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
Three-year record: +8.9% a year | beta to the market 0.51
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.35 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +67.9% above the current prices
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
Share count change: 1 week: -2.3% (-127.63M) over 7d | 1 month: -4.0% (-220.63M) over 31d | 3 months: -5.0% (-282.72M) over 90d
Shares outstanding: 113.82M | fund size: 5.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Chip stocks stumble, but semiconductor ETFs deliver up to 41% returns](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6dbd6584cd382fb9c4bb900c33a&url=https%3a%2f%2fwww.financialexpress.com%2fmarket%2fglobal-markets%2f3-chip-stock-etfs-that-delivered-despite-volatility-in-individual-stocks%2f4421534%2f&c=1297576425147086183&mkt=en-us)  
  <sub>The Financial Express, 10h ago</sub>  
  The returns show it. As of December 24, 2026, SOXX had delivered a year-to-date return of around 41.6%, ahead of XSD at 34.4% and SMH at 24.9%. The difference reflects how their portfolios are built ...
- [Trading the close market recap - 12/28/2026: Santa Claus rally holds amid geopolitical risks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6dbd6584cd382fb9c4bb900c33a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2ftrading-the-close-market-recap-12-28-2026-santa-claus-rally-holds-amid-geopolitical-risks%2far-AA2kuFTN&c=6236444335463648402&mkt=en-us)  
  <sub>Verified Investing on MSN, 25h ago</sub>  
  Analyze the market's reaction to geopolitical shocks, semiconductor restrictions, and the Santa Claus rally, with key technical levels for the S&P 500, Nasdaq, gold, silver, oil, and Bitcoin.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 449.36 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 443.10 (+1.4%), 50d 473.05 (-5.0%), 200d 529.95 (-15.2%); 50d below 200d
Momentum: RSI(14) 48.9 | MACD -4.795 vs signal -9.390 (histogram 4.594)
Returns: 1d -0.6% | 5d -3.6% | 1m +2.1% | 3m -26.0%
52-week range: 360.13 - 668.91 (now 28.9% of the way up)
Volatility: ATR(14) 20.30 (4.5% of price) | annualised 20d 59.6%
Volume: 0.03x the 20-day average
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
Three-year record: +37.8% a year | beta to the market 2.32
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.55 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +49.7% above the current prices
Holdings read: NVDA, TSM, AVGO, TXN, AMD
Recent rating changes among them:
  - NVDA: 2026-12-09 Canaccord Genuity: init, ? -> Buy
  - TSM: 2026-11-04 Bernstein: main, Outperform -> Outperform
  - AVGO: 2026-12-02 Mizuho: main, Outperform -> Outperform
  - TXN: 2026-12-03 Goldman Sachs: up, Sell -> Neutral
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
Share count change: 1 week: +4.3% (2.51B) over 7d | 1 month: -13.8% (-9.62B) over 33d | 3 months: +20.2% (10.11B) over 95d
Shares outstanding: 134.05M | fund size: 60.24B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.69 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 28.44 (+0.9%), 50d 29.92 (-4.1%), 200d 36.87 (-22.2%); 50d below 200d
Momentum: RSI(14) 48.3 | MACD -0.684 vs signal -0.817 (histogram 0.134)
Returns: 1d +3.4% | 5d +2.6% | 1m -3.4% | 3m -17.4%
52-week range: 27.06 - 43.74 (now 9.8% of the way up)
Volatility: ATR(14) 0.52 (1.8% of price) | annualised 20d 29.5%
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
Three-year record: -2.0% a year | beta to the market 0.59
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +29.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 15.65M | fund size: 449.03M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 6 headline(s), none naming TUR)

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate Index Fund ETF Shares](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f19963453d852624f7e2f3d774&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dVNQ%3aPCQ%3aUSD&c=7190859202643527403&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to provide a high level of income and moderate long-term capital appreciation by tracking the performance of the MSCI U.S. Investable Market Real Estate 25/50 Index that measures ...
- [不动产信托指数ETF-Vanguard收涨0.04%，成交额2.21亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f19963453d852624f7e2f3d774&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuis9947227.shtml&c=156061907283663091&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，不动产信托指数ETF-Vanguard（VNQ）收涨0.04%，报98.08美元，成交额2.21亿美元，市值397.26亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 97.64 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 95.94 (+1.8%), 50d 95.12 (+2.6%), 200d 95.19 (+2.6%); 50d below 200d
Momentum: RSI(14) 61.2 | MACD 0.666 vs signal 0.422 (histogram 0.244)
Returns: 1d -0.5% | 5d +2.3% | 1m +1.4% | 3m +7.8%
52-week range: 87.00 - 100.95 (now 76.2% of the way up)
Volatility: ATR(14) 1.15 (1.2% of price) | annualised 20d 11.3%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Real Estate
What it holds: P/E 28.99 | P/B 2.42 | P/S 4.89 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +7.8% a year | beta to the market 0.78
Cost and size: expense ratio 0.13% | net assets 70.35B
What it is made of: Stocks 99.2%, Cash 0.5%, Other 0.3%
Largest holdings: Vanguard Real Estate II Index 14.6%, Welltower Inc 9.3%, Prologis Inc 6.4%, Equinix Inc 5.2%, American Tower Corp 4.6%
Sector mix: Real estate 99.5%, Communication services 0.3%, Energy 0.1%, Industrials 0.0%
```

</details>

<details><summary><b>Does this company beat its own forecasts</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What holding this fund costs you</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts and big funds say</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What analysts say about what this fund holds</b> — score n/a</summary>

```text
Rolled up from the 5 largest holdings, 40.0% of the fund by weight
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.58 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +8.6% above the current prices
Holdings read: VRTPX, WELL, PLD, EQIX, AMT
Recent rating changes among them:
  - WELL: 2026-12-01 Barclays: main, Equal-Weight -> Equal-Weight
  - PLD: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - EQIX: 2026-12-08 TD Cowen: main, Buy -> Buy
  - AMT: 2026-12-04 Barclays: main, Overweight -> Overweight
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
Share count change: 1 week: -2.2% (-1.56B) over 7d | 1 month: -2.1% (-1.47B) over 33d | 3 months: -5.1% (-3.77B) over 95d
Shares outstanding: 717.75M | fund size: 70.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Biotech ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d4642f422ca63243545b15145e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fspdr-sp-biotech-etf-us78464a8707&c=11712111735741111465&mkt=en-us)  
  <sub>Insider, 15h ago</sub>  
  Live State Street SPDR S&P Biotech ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 155.94 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 158.59 (-1.7%), 50d 154.80 (+0.7%), 200d 147.51 (+5.7%); 50d above 200d
Momentum: RSI(14) 48.8 | MACD 0.344 vs signal 0.838 (histogram -0.494)
Returns: 1d +0.4% | 5d -1.4% | 1m -1.6% | 3m -0.6%
52-week range: 118.78 - 169.55 (now 73.2% of the way up)
Volatility: ATR(14) 3.57 (2.3% of price) | annualised 20d 23.0%
Volume: 0.03x the 20-day average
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
Three-year record: +21.7% a year | beta to the market 0.87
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
Ratings by weight: buy 54.6% | hold 45.4% | sell 0.0% (mean 2.22 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -2.1% above the current prices
Holdings read: MRNA, INSM, TGTX, KYMR, BIIB
Recent rating changes among them:
  - MRNA: 2026-12-03 Deutsche Bank: down, Hold -> Sell
  - INSM: 2026-12-08 Evercore ISI Group: down, Outperform -> In-Line
  - TGTX: 2026-11-10 Evercore ISI Group: main, Outperform -> Outperform
  - KYMR: 2026-12-02 B of A Securities: main, Buy -> Buy
  - BIIB: 2026-12-09 HC Wainwright & Co.: main, Buy -> Buy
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
Share count change: 1 week: +2.1% (223.86M) over 7d | 1 month: -0.9% (-94.75M) over 31d | 3 months: -6.1% (-698.41M) over 90d
Shares outstanding: 69.13M | fund size: 10.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f4cb764dceafdb14080ca578e1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fxhb-stock&c=6905098400152254466&mkt=en-us)  
  <sub>Business Insider, 14h ago</sub>  
  Latest quote: 95.73 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 29, 2026 03:41:40 AM ET Historical Prices No data available Try again later Key Figures No data available Try ...
- [房屋建筑商指数ETF-SPDR收跌0.09%，成交额1.77亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6f4cb764dceafdb14080ca578e1&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftyru1319355.shtml&c=13805764774901705914&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，房屋建筑商指数ETF-SPDR（XHB）收跌0.09%，报95.73美元，成交额1.77亿美元，市值15.7亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.07 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 98.55 (-3.5%), 50d 99.90 (-4.8%), 200d 102.62 (-7.4%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -1.585 vs signal -1.247 (histogram -0.338)
Returns: 1d -0.7% | 5d +0.1% | 1m -9.0% | 3m -2.0%
52-week range: 92.84 - 121.36 (now 7.8% of the way up)
Volatility: ATR(14) 1.96 (2.1% of price) | annualised 20d 22.0%
Volume: 0.04x the 20-day average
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
Three-year record: +0.9% a year | beta to the market 1.24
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
Weighted price target: +8.1% above the current prices
Holdings read: SN, CVCO, ALLE, MAS, CSL
Recent rating changes among them:
  - SN: 2026-11-09 Guggenheim: main, Buy -> Buy
  - CVCO: 2026-11-02 Oppenheimer: reit, Outperform -> Outperform
  - ALLE: 2026-12-07 JP Morgan: main, Neutral -> Neutral
  - MAS: 2026-12-09 Wells Fargo: main, Overweight -> Overweight
  - CSL: 2026-12-02 JP Morgan: main, Overweight -> Overweight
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
Share count change: 1 week: +0.2% (3.36M) over 7d | 1 month: +2.6% (38.48M) over 31d | 3 months: +19.2% (247.20M) over 90d
Shares outstanding: 16.14M | fund size: 1.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.88 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 50.06 (-0.4%), 50d 51.03 (-2.3%), 200d 51.02 (-2.2%); 50d above 200d
Momentum: RSI(14) 48.5 | MACD -0.469 vs signal -0.554 (histogram 0.086)
Returns: 1d +0.0% | 5d +2.1% | 1m -4.4% | 3m +1.6%
52-week range: 45.35 - 53.90 (now 53.0% of the way up)
Volatility: ATR(14) 0.79 (1.6% of price) | annualised 20d 21.2%
Volume: 0.07x the 20-day average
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
Three-year record: +7.2% a year | beta to the market 0.72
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.68 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.7% above the current prices
Holdings read: LIN, NEM, VMC, ECL, SHW
Recent rating changes among them:
  - LIN: 2026-10-31 UBS: main, Buy -> Buy
  - NEM: 2026-12-07 UBS: main, Buy -> Buy
  - VMC: 2026-12-02 Argus Research: main, Buy -> Buy
  - ECL: 2026-12-08 Evercore ISI Group: main, Outperform -> Outperform
  - SHW: 2026-11-18 Argus Research: reit, Buy -> Buy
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.59B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 7 headline(s), none naming XLB)

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Wells Fargo's 2 favorite sectors for 2027 aren't tech — but both are AI plays](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d9abbf4e458c552393c7497abd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwells-fargos-2-favorite-sectors-for-2027-arent-tech-but-both-are-ai-plays%2far-AA2kx34K&c=10872784426513302557&mkt=en-us)  
  <sub>Benzinga on MSN, 9h ago</sub>  
  Wells Fargo Investment Institute favors two sectors for the next phase of the artificial intelligence boom: Communication Services and Industrials. However, in its 2027 investment outlook, the bank’s ...
- [State Street Communication Services Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d9abbf4e458c552393c7497abd&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-communication-services-select-sector-spdr-etf-us81369y8527&c=14034705741925362224&mkt=en-us)  
  <sub>Business Insider, 16h ago</sub>  
  State Street Communication Services Select Sector SPDR ETF price chart Latest quote: 116.97-0.03 (-0.03%) No data available Try again later Snapshot Updated Dec 29, 2026 09:12:01 AM ET Historical ...
- [Morgan Stanley says Disney is safe from AI. Why DIS stock just hit a 52-week high.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d9abbf4e458c552393c7497abd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmorgan-stanley-says-disney-is-safe-from-ai-why-dis-stock-just-hit-a-52-week-high%2far-AA2kuOe8&c=8825548604167021898&mkt=en-us)  
  <sub>Barchart on MSN, 27h ago</sub>  
  Disney (DIS) just got a label that most media companies would love right now. In a note on Dec. 22, Morgan Stanley called it a rare “AI-safe” stock and kept its “Overweight” rating and $153 price ...
- [SPDR通信服务ETF收跌0.87%，成交额5.47亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d9abbf4e458c552393c7497abd&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuis9949097.shtml&c=5075659773676559846&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，SPDR通信服务ETF（XLC）收跌0.87%，报117美元，成交额5.47亿美元，市值242.31亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.71 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 112.11 (+4.1%), 50d 108.05 (+8.0%), 200d 111.32 (+4.8%); 50d below 200d
Momentum: RSI(14) 64.9 | MACD 2.547 vs signal 1.912 (histogram 0.635)
Returns: 1d -0.2% | 5d +1.3% | 1m +8.6% | 3m +4.7%
52-week range: 99.90 - 120.08 (now 83.3% of the way up)
Volatility: ATR(14) 2.03 (1.7% of price) | annualised 20d 21.3%
Volume: 0.06x the 20-day average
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
Three-year record: +19.0% a year | beta to the market 0.80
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
Weighted price target: +19.7% above the current prices
Holdings read: META, GOOGL, GOOG, APP, DIS
Recent rating changes among them:
  - META: 2026-12-08 Stifel: init, ? -> Buy
  - GOOGL: 2026-11-02 Wells Fargo: main, Overweight -> Overweight
  - GOOG: 2026-10-29 JP Morgan: main, Overweight -> Overweight
  - APP: 2026-12-08 Stifel: init, ? -> Buy
  - DIS: 2026-11-19 Morgan Stanley: main, Overweight -> Overweight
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
Share count change: 1 week: -5.8% (-1.37B) over 7d | 1 month: -6.3% (-1.49B) over 31d | 3 months: -3.9% (-910.17M) over 90d
Shares outstanding: 190.82M | fund size: 22.27B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.54 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 61.13 (+2.3%), 50d 63.22 (-1.1%), 200d 60.45 (+3.5%); 50d above 200d
Momentum: RSI(14) 55.6 | MACD -0.273 vs signal -0.727 (histogram 0.454)
Returns: 1d +0.4% | 5d +3.3% | 1m +1.4% | 3m +1.6%
52-week range: 44.62 - 70.02 (now 70.6% of the way up)
Volatility: ATR(14) 1.14 (1.8% of price) | annualised 20d 26.5%
Volume: 0.09x the 20-day average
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
Three-year record: +17.0% a year | beta to the market -0.04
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
US inventories, week ending 2026-12-18 (published the following Wednesday)
  Crude oil: 423.3 million barrels, +0.8 on the week (a build), 44% percentile over 52 weeks
  Petrol: 227.2 million barrels, +0.9 on the week (a build), 67% percentile over 52 weeks
  Diesel: 115.0 million barrels, +1.7 on the week (a build), 73% percentile over 52 weeks
  Natural gas: 3,655.0 billion cubic feet, -101.0 on the week (a draw), 85% percentile over 52 weeks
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.7% above the current prices
Holdings read: XOM, CVX, COP, PSX, MPC
Recent rating changes among them:
  - XOM: 2026-12-04 Wells Fargo: main, Equal-Weight -> Equal-Weight
  - CVX: 2026-12-04 Wells Fargo: main, Overweight -> Overweight
  - COP: 2026-12-03 Piper Sandler: main, Neutral -> Neutral
  - PSX: 2026-12-02 Goldman Sachs: up, Neutral -> Buy
  - MPC: 2026-12-03 TD Cowen: main, Buy -> Buy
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 11.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming XLE)

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the Invesco KBW high dividend yield financial ETF (KBWD)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ccad0a4f02addf42028711b788&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-invesco-kbw-high-dividend-yield-financial-etf-kbwd%2far-AA2kwY2B&c=16335238927086758246&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  If you're interested in broad exposure to the Financials - Broad segment of the equity market, look no further than the Invesco KBW High Dividend Yield Financial ETF (KBWD), a passively managed ...
- [Why I Think Financials Can Outperform In 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ccad0a4f02addf42028711b788&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980675-why-i-think-financials-can-outperform-in-2027&c=14147957449526627372&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  Financials look attractive as lower valuations, healthy lending, and low delinquencies create an opportunity despite market anxiety over higher rates. U.S. bank loans and ...
- [State Street Financial Select Sector SPDR ETF (XLF)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ccad0a4f02addf42028711b788&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLF%2fseasonality%2f&c=13678945513324054970&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.00 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 55.37 (+1.1%), 50d 56.26 (-0.5%), 200d 54.52 (+2.7%); 50d above 200d
Momentum: RSI(14) 53.5 | MACD -0.184 vs signal -0.398 (histogram 0.214)
Returns: 1d +0.0% | 5d +1.9% | 1m -2.0% | 3m +3.7%
52-week range: 47.81 - 59.20 (now 71.9% of the way up)
Volatility: ATR(14) 0.72 (1.3% of price) | annualised 20d 16.8%
Volume: 0.04x the 20-day average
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
Three-year record: +16.3% a year | beta to the market 0.57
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.67 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.9% above the current prices
Holdings read: BRK-B, JPM, V, MA, BAC
Recent rating changes among them:
  - BRK-B: 2026-11-20 Argus Research: down, Buy -> Hold
  - JPM: 2026-12-08 Wells Fargo: main, Overweight -> Overweight
  - V: 2026-12-03 Keefe, Bruyette & Woods: main, Outperform -> Outperform
  - MA: 2026-12-07 TD Cowen: main, Buy -> Buy
  - BAC: 2026-12-08 Wells Fargo: main, Overweight -> Overweight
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 49.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wells Fargo's 2 favorite sectors for 2027 aren't tech — but both are AI plays](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e0b0714c0695b9581ef1a41789&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fwells-fargos-2-favorite-sectors-for-2027-arent-tech-but-both-are-ai-plays%2far-AA2kx34K&c=10872784426513302557&mkt=en-us)  
  <sub>Benzinga on MSN, 9h ago</sub>  
  Wells Fargo Investment Institute favors two sectors for the next phase of the artificial intelligence boom: Communication Services and Industrials. However, in its 2027 investment outlook, the bank’s ...
- [Should you invest in the First Trust Industrials/Producer Durables AlphaDEX ETF (FXR)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e0b0714c0695b9581ef1a41789&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fshould-you-invest-in-the-first-trust-industrials-producer-durables-alphadex-etf-fxr%2far-AA2kxJVy&c=11443652278185172091&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Designed to provide broad exposure to the Industrials - Broad segment of the equity market, the First Trust Industrials/Producer Durables AlphaDEX ETF (FXR) is a passively managed exchange traded fund ...
- [Industrials Select Sector SPDR Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e0b0714c0695b9581ef1a41789&url=https%3a%2f%2f247wallst.com%2fcompanies%2fxli%2f&c=6064617087243279947&mkt=en-us)  
  <sub>24/7 Wall St, 28h ago</sub>  
  Cuba Strike, Chip Export Controls and the 2027 Market Playbook Panel waved off the Cuba strike as noise, calling US-China export controls the real market risk Nvidia still a buy to the committee ...
- [State Street Industrial Select Sector SPDR ETF (XLI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e0b0714c0695b9581ef1a41789&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLI%2fseasonality%2f&c=12205450349785082477&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 169.27 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 166.68 (+1.6%), 50d 166.45 (+1.7%), 200d 172.39 (-1.8%); 50d below 200d
Momentum: RSI(14) 56.3 | MACD 0.588 vs signal -0.119 (histogram 0.706)
Returns: 1d -0.2% | 5d +1.5% | 1m +2.2% | 3m +0.1%
52-week range: 155.12 - 186.51 (now 45.1% of the way up)
Volatility: ATR(14) 2.56 (1.5% of price) | annualised 20d 22.6%
Volume: 0.06x the 20-day average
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
Three-year record: +16.0% a year | beta to the market 0.97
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
Weighted price target: +18.0% above the current prices
Holdings read: GE, RTX, CAT, GEV, UNP
Recent rating changes among them:
  - GE: 2026-12-09 Evercore ISI Group: init, ? -> Outperform
  - RTX: 2026-11-24 Bernstein: main, Market Perform -> Market Perform
  - CAT: 2026-11-18 DA Davidson: main, Neutral -> Neutral
  - GEV: 2026-12-07 JP Morgan: down, Overweight -> Neutral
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 23.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [2026 Wrap: AI Pros And Cons (So Far ...) And Advice For 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d67dc44746a2ebea913703df84&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980698-2026-wrap-ai-pros-and-cons-advice-for-2027&c=17588005267328721580&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  AI's productivity gains are weighed against job displacement, utility costs and cyber risks; Alphabet and Broadcom are positioned for 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 167.55 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 162.17 (+3.3%), 50d 168.31 (-0.5%), 200d 174.00 (-3.7%); 50d below 200d
Momentum: RSI(14) 53.9 | MACD 0.158 vs signal -1.478 (histogram 1.636)
Returns: 1d +0.1% | 5d -0.6% | 1m +4.6% | 3m -13.9%
52-week range: 127.50 - 202.00 (now 53.8% of the way up)
Volatility: ATR(14) 4.59 (2.7% of price) | annualised 20d 37.3%
Volume: 0.05x the 20-day average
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
Three-year record: +21.1% a year | beta to the market 1.64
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
Weighted price target: +30.1% above the current prices
Holdings read: AAPL, NVDA, MSFT, AVGO, AMD
Recent rating changes among them:
  - AAPL: 2026-11-11 China Renaissance: up, Hold -> Buy
  - NVDA: 2026-12-09 Canaccord Genuity: init, ? -> Buy
  - MSFT: 2026-12-08 Tigress Financial: main, Buy -> Buy
  - AVGO: 2026-12-02 Mizuho: main, Outperform -> Outperform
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
Share count change: 1 week: -1.2% (-1.39B) over 7d | 1 month: -13.1% (-16.53B) over 33d | 3 months: +6.2% (6.41B) over 95d
Shares outstanding: 657.03M | fund size: 110.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [If the AI bubble pops, these 2 defensive sector ETFs are what I’d invest in](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ea341f4e9b8955e0dd5129c5df&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fif-the-ai-bubble-pops-these-2-defensive-sector-etfs-are-what-i-d-invest-in%2far-AA2ktzoC&c=9632763156658943522&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 32h ago</sub>  
  XLU's historical drawdowns and volatility have been comparable to SPY's, while data center electricity demand has become an important driver of utility sector growth expectations.Consumer staples ...
- [Should You Invest in the iShares U.S. Consumer Staples ETF (IYK)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ea341f4e9b8955e0dd5129c5df&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fshould-you-invest-in-the-ishares-u-s-consumer-staples-etf-iyk-2612%2f&c=7147079825344973374&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Launched on June 12, 2000, the iShares U.S. Consumer Staples ETF (IYK) is a passively managed exchange traded fund designed to provide a broad exposure to the Consumer Staples - Broad segment of the ...
- [Wall Street's Consumer Staples Trade Takes a Surprising Turn](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ea341f4e9b8955e0dd5129c5df&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwall-streets-consumer-staples-trade-165434641.html&c=14863913225310901265&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Meanwhile, the Consumer Staples Select Sector SPDR ETF ( XLP) gained 2% in November, outperforming the S&P 500, which declined 3.1% during the same period. That relative strength suggests defensive ...
- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ea341f4e9b8955e0dd5129c5df&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 26h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.84 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 89.70 (-1.0%), 50d 89.96 (-1.2%), 200d 85.35 (+4.1%); 50d above 200d
Momentum: RSI(14) 46.8 | MACD -0.461 vs signal -0.361 (histogram -0.100)
Returns: 1d -0.5% | 5d +1.8% | 1m -4.1% | 3m +8.5%
52-week range: 76.62 - 92.68 (now 76.1% of the way up)
Volatility: ATR(14) 1.24 (1.4% of price) | annualised 20d 14.7%
Volume: 0.04x the 20-day average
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
Three-year record: +10.8% a year | beta to the market 0.35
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
Weighted price target: +8.2% above the current prices
Holdings read: WMT, COST, PG, KO, PM
Recent rating changes among them:
  - WMT: 2026-11-23 Guggenheim: main, Buy -> Buy
  - COST: 2026-12-08 Evercore ISI Group: main, Outperform -> Outperform
  - PG: 2026-11-30 TD Cowen: up, Hold -> Buy
  - KO: 2026-12-07 Morgan Stanley: main, Overweight -> Overweight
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.67B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [If the AI bubble pops, these 2 defensive sector ETFs are what I’d invest in](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ecf77b4926a97e2eec5856727f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fif-the-ai-bubble-pops-these-2-defensive-sector-etfs-are-what-i-d-invest-in%2far-AA2ktzoC&c=17171290477503110511&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 32h ago</sub>  
  XLU's historical drawdowns and volatility have been comparable to SPY's, while data center electricity demand has become an important driver of utility sector growth expectations.Consumer staples ...
- [Long-Term Treasuries Yield Nearly Twice as Much as Utility Stocks but There’s a Trade-Off](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ecf77b4926a97e2eec5856727f&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f28%2flong-term-treasuries-yield-nearly-twice-as-much-as-utility-stocks-but-theres-a-trade-off%2f&c=17062613909351696503&mkt=en-us)  
  <sub>24/7 Wall St., 30h ago</sub>  
  A bigger yield looks like an easy win until you check which payment can be cut, which one never rises, and what your state does with each check. For retirees weighing bonds against utilities, the ...
- [A 30-Year Treasury Pays Nearly Twice the Utility Sector's Dividend. Even After Inflation, It Pays More.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ecf77b4926a97e2eec5856727f&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fa-30-year-treasury-pays-nearly-twice-the-utility-sectors-dividend-even-after-inflation-it-pays-more-2612%2f&c=7055769757986607053&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  The 30-year Treasury yields 5.44%, nearly double Utilities Select Sector SPDR (XLU) 2.85% dividend yield, while 30-year TIPS yield 3.27% real.
- [3 Power Companies Caused Over Half Of Utility Fund XLU's Loss When Stocks Fell In 2025](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ecf77b4926a97e2eec5856727f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2f3-power-companies-caused-over-110021735.html&c=9187730858757848522&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Say you put $1 million of your savings in XLU to have something calm beside your other stocks. It's a fund that owns the big US power, gas and water companies.
- [Three Power Stocks Drove 156% of XLU's Loss on One 2025 Down Day](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6ecf77b4926a97e2eec5856727f&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthree-power-stocks-drove-156-percent-of-xlus-loss-on-one-2025-down-day-2612%2f&c=17460648496038886193&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Utilities Select Sector SPDR Fund (XLU) fell 2.31% to $77.65 on Jan. 27, 2025, despite 21 of 31 holdings rising and a 2.0% median gain.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.36 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 43.27 (+0.2%), 50d 43.22 (+0.3%), 200d 43.97 (-1.4%); 50d below 200d
Momentum: RSI(14) 52.3 | MACD 0.015 vs signal -0.054 (histogram 0.069)
Returns: 1d -0.6% | 5d +1.2% | 1m -0.9% | 3m +9.2%
52-week range: 39.25 - 47.73 (now 48.4% of the way up)
Volatility: ATR(14) 0.54 (1.2% of price) | annualised 20d 16.5%
Volume: 0.05x the 20-day average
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
Three-year record: +15.1% a year | beta to the market 0.31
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
Ratings by weight: buy 79.7% | hold 20.3% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.4% above the current prices
Holdings read: NEE, SO, DUK, CEG, AEP
Recent rating changes among them:
  - NEE: 2026-12-09 BMO Capital: main, Outperform -> Outperform
  - SO: 2026-12-09 Keybanc: main, Underweight -> Underweight
  - DUK: 2026-11-25 Truist Securities: main, Buy -> Buy
  - CEG: 2026-12-09 Keybanc: main, Overweight -> Overweight
  - AEP: 2026-11-23 Morgan Stanley: main, Overweight -> Overweight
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 7.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is First Trust Health Care AlphaDEX ETF (FXH) a strong ETF right now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d1ff174b9b9fc2b5db5c32a67f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fhealth%2fgeneral%2fis-first-trust-health-care-alphadex-etf-fxh-a-strong-etf-right-now%2far-AA2kxTo0&c=12428145015560586013&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The First Trust Health Care AlphaDEX ETF (FXH) made its debut on 05/08/2007, and is a smart beta exchange traded fund that provides broad exposure to the Health Care ETFs category of the market. What ...
- [State Street Health Care Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6d1ff174b9b9fc2b5db5c32a67f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-health-care-select-sector-spdr-etf-us81369y2090&c=932635043513092811&mkt=en-us)  
  <sub>Insider, 16h ago</sub>  
  Live State Street Health Care Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 181.18 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 180.64 (+0.3%), 50d 182.20 (-0.6%), 200d 164.02 (+10.5%); 50d above 200d
Momentum: RSI(14) 51.8 | MACD -0.489 vs signal -0.701 (histogram 0.212)
Returns: 1d -0.1% | 5d +1.8% | 1m -1.6% | 3m +6.1%
52-week range: 142.84 - 189.66 (now 81.9% of the way up)
Volatility: ATR(14) 2.59 (1.4% of price) | annualised 20d 15.4%
Volume: 0.05x the 20-day average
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
Three-year record: +12.2% a year | beta to the market 0.39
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.72 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.4% above the current prices
Holdings read: LLY, JNJ, ABBV, MRK, UNH
Recent rating changes among them:
  - LLY: 2026-12-08 JP Morgan: main, Overweight -> Overweight
  - JNJ: 2026-12-09 JP Morgan: main, Neutral -> Neutral
  - ABBV: 2026-12-08 Evercore ISI Group: main, Outperform -> Outperform
  - MRK: 2026-11-02 Freedom Broker: main, Hold -> Hold
  - UNH: 2026-12-03 Raymond James: up, Outperform -> Strong Buy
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
Share count change: 1 week: -2.0% (-977.71M) over 7d | 1 month: -1.9% (-896.45M) over 33d | 3 months: +1.0% (455.51M) over 95d
Shares outstanding: 261.01M | fund size: 47.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Retail Outlook 2027: Robust Consumer Economy And Sector Rotation Offer Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c6e70b9d446cb4b57c2c200d335f&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980672-retail-outlook-2027-robust-consumer-economy-and-sector-rotation-offer-support&c=18004857855442503855&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  The bull case for XRT: healthy retail sales, lower inflation expectations, and attractive ETF multiples support 2027, though shocks pose risk.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 118.60 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 117.50 (+0.9%), 50d 117.44 (+1.0%), 200d 115.58 (+2.6%); 50d above 200d
Momentum: RSI(14) 54.7 | MACD 0.240 vs signal -0.038 (histogram 0.278)
Returns: 1d +0.1% | 5d +0.9% | 1m -1.1% | 3m +8.7%
52-week range: 105.66 - 124.52 (now 68.6% of the way up)
Volatility: ATR(14) 1.82 (1.5% of price) | annualised 20d 16.9%
Volume: 0.05x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.83 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.3% above the current prices
Holdings read: AMZN, TSLA, HD, MCD, TJX
Recent rating changes among them:
  - AMZN: 2026-12-08 Stifel: init, ? -> Buy
  - TSLA: 2026-12-08 BNP Paribas: down, Neutral -> Underperform
  - HD: 2026-12-04 TD Cowen: main, Buy -> Buy
  - MCD: 2026-12-02 Tigress Financial: main, Buy -> Buy
  - TJX: 2026-12-07 Wells Fargo: main, Equal-Weight -> Equal-Weight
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
Share count change: 1 week: -3.1% (-740.59M) over 7d | 1 month: +1.8% (417.19M) over 33d | 3 months: -4.3% (-1.03B) over 95d
Shares outstanding: 193.83M | fund size: 22.99B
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
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.60 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 10.72 (-1.1%), 50d 11.05 (-4.1%), 200d 10.51 (+0.8%); 50d above 200d
Momentum: RSI(14) 44.4 | MACD -0.107 vs signal -0.118 (histogram 0.011)
Returns: 1d +1.2% | 5d -1.0% | 1m -6.6% | 3m -6.7%
52-week range: 9.02 - 12.47 (now 45.8% of the way up)
Volatility: ATR(14) 0.18 (1.7% of price) | annualised 20d 20.2%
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
Cost of holding this fund instead of sugar itself: -7.1% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.7%, commodity -2.3%, gap -4.4% | 6 months: fund +8.3%, commodity +21.4%, gap -13.1% | 12 months: fund +7.6%, commodity +14.8%, gap -7.1%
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
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 11.6% of open interest (1,109,433 contracts)
Change on the week: +0.2% of open interest
Crowding: 72% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.4% (152.22K) over 7d | 1 month: -31.4% (-17.72M) over 31d | 3 months: -29.4% (-16.16M) over 90d
Shares outstanding: 3.66M | fund size: 38.80M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Soybeans Slide as U.S. Chip Limits Raise Trade Risk with China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c74926b940ffa84533433cbbb896&url=https%3a%2f%2fwww.briefs.co%2fnews%2fsoybeans-slide-as-u-s-chip-limits-raise-trade-risk-with-chin%2f&c=4768321537935198036&mkt=en-us)  
  <sub>briefs, 31h ago</sub>  
  U.S. limits on AI chips raise risk of Chinese retaliation, sending soybean, wheat and corn futures lower and jeopardizing U.S. farm export deals.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 17.00 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 17.05 (-0.3%), 50d 17.23 (-1.3%), 200d 18.07 (-5.9%); 50d below 200d
Momentum: RSI(14) 47.8 | MACD -0.121 vs signal -0.144 (histogram 0.024)
Returns: 1d +1.7% | 5d -0.5% | 1m -2.7% | 3m -12.8%
52-week range: 16.47 - 20.29 (now 13.9% of the way up)
Volatility: ATR(14) 0.24 (1.4% of price) | annualised 20d 16.0%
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
Cost of holding this fund instead of corn itself: -4.6% a year -- a steady drag
Measured: 3 months: fund -12.8%, commodity -15.1%, gap +2.3% | 6 months: fund +1.5%, commodity +7.4%, gap -5.9% | 12 months: fund -6.1%, commodity -1.5%, gap -4.6%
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
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 11.0% of open interest (1,866,259 contracts)
Change on the week: -1.0% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -1.8% (-2.45M) over 7d | 1 month: +27.1% (28.66M) over 31d | 3 months: -5.4% (-7.72M) over 90d
Shares outstanding: 7.90M | fund size: 134.33M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [United States Copper Index Fund, LP (CPER)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c7410c7f405cba6335da9e5c15e6&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fCPER%2fnews%2f&c=9153044867511611605&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.54 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 32.73 (-0.6%), 50d 35.33 (-7.9%), 200d 37.53 (-13.3%); 50d below 200d
Momentum: RSI(14) 41.0 | MACD -0.713 vs signal -0.934 (histogram 0.220)
Returns: 1d -0.1% | 5d -0.3% | 1m -2.2% | 3m -18.5%
52-week range: 31.47 - 41.43 (now 10.8% of the way up)
Volatility: ATR(14) 0.58 (1.8% of price) | annualised 20d 23.1%
Volume: 0.05x the 20-day average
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
Cost of holding this fund instead of copper itself: -4.1% a year -- a steady drag
Measured: 3 months: fund -18.5%, commodity -16.3%, gap -2.2% | 6 months: fund -13.8%, commodity -11.5%, gap -2.2% | 12 months: fund -9.1%, commodity -5.0%, gap -4.1%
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
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 8.1% of open interest (296,535 contracts)
Change on the week: +0.8% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.6% (-3.03M) over 7d | 1 month: -28.2% (-189.54M) over 31d | 3 months: -19.9% (-119.48M) over 90d
Shares outstanding: 14.82M | fund size: 482.14M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold Up or Down in 15 Minutes? Inside 925 Coin Flips](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c73c687f4f60b8ce8551bbce74b0&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-up-or-down-in-15-minutes-inside-925-coin-flips-2612%2f&c=12068356777190525545&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  SPDR Gold Shares ETF (GLD) rose in 47.4% of 925 15-minute windows over nine weeks, a near coin flip with a 95% confidence band of 44%-51%.
- [Gold's Worst Year Since 2013 Didn't Make It Cheap: The 2027 Test Is the Real Yield](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c73c687f4f60b8ce8551bbce74b0&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgolds-worst-year-since-2013-did-not-make-it-cheap-the-2027-test-is-the-real-yield-2612%2f&c=4720130964888408355&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Gold fell 35% from its record to $3,630/oz, with SPDR Gold Shares GLD+0.27% (GLD) down 17% in 2026, worst since 2013. The 10-year TIPS real yield rose to 2.87%, near a two-decade high, raising gold's ...
- [SPDR Gold Shares (GLD)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c73c687f4f60b8ce8551bbce74b0&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fGLD%2fseasonality%2f&c=10323298728293924202&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [금 ETF GLD, 보유량 0.57톤 줄어 1036톤대](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c73c687f4f60b8ce8551bbce74b0&url=https%3a%2f%2fwww.tokenpost.kr%2fnews%2feconomy%2f461525&c=14187089316353905445&mkt=en-us)  
  <sub>토큰포스트, 14h ago</sub>  
  바이낸스 뉴스 (Binance News)는 진스데이터 집계를 인용해 SPDR 골드 트러스트 (SPDR Gold Trust·GLD)의 금 보유량이 전일보다 0.57톤 줄어 1036.356톤으로 집계됐다고 전했다.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 327.70 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 337.13 (-2.8%), 50d 349.51 (-6.2%), 200d 389.23 (-15.8%); 50d below 200d
Momentum: RSI(14) 39.1 | MACD -5.407 vs signal -5.354 (histogram -0.052)
Returns: 1d -0.4% | 5d -1.1% | 1m -2.0% | 3m -14.4%
52-week range: 322.87 - 495.90 (now 2.8% of the way up)
Volatility: ATR(14) 5.99 (1.8% of price) | annualised 20d 24.0%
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
Cost of holding this fund instead of gold itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -14.4%, commodity -13.9%, gap -0.6% | 6 months: fund -11.0%, commodity -10.9%, gap -0.2% | 12 months: fund -21.4%, commodity -20.9%, gap -0.4%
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
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 28.5% of open interest (370,718 contracts)
Change on the week: -0.8% of open interest
Crowding: 63% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 85.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Silver Trust (SLV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c73ef8614cb1befd79d148ae8ba0&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSLV%2fseasonality%2f&c=526675487728867758&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [白银ETF-iShares收跌1.51%，成交额4.99亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c73ef8614cb1befd79d148ae8ba0&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-29%2fdoc-inkftuis9949669.shtml&c=13752784120530428286&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月29日，白银ETF-iShares（SLV）收跌1.51%，报37.72美元，成交额4.99亿美元，市值210.87亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.81 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 39.23 (-3.6%), 50d 42.65 (-11.3%), 200d 56.50 (-33.1%); 50d below 200d
Momentum: RSI(14) 40.5 | MACD -1.375 vs signal -1.541 (histogram 0.166)
Returns: 1d +0.3% | 5d -0.2% | 1m -4.0% | 3m -31.8%
52-week range: 36.84 - 105.60 (now 1.4% of the way up)
Volatility: ATR(14) 1.31 (3.5% of price) | annualised 20d 43.7%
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
Cost of holding this fund instead of silver itself: -2.2% a year -- a steady drag
Measured: 3 months: fund -31.8%, commodity -30.2%, gap -1.6% | 6 months: fund -29.3%, commodity -28.8%, gap -0.5% | 12 months: fund -46.8%, commodity -44.6%, gap -2.2%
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
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 2.7% of open interest (113,162 contracts)
Change on the week: +0.2% of open interest
Crowding: 7% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +1.8% (377.55M) over 7d | 1 month: -12.5% (-3.12B) over 33d | 3 months: -1.7% (-383.68M) over 95d
Shares outstanding: 574.90M | fund size: 21.74B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Soybean Bears Don't Need the Chip Bill to Land](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c750c0bb42dba483a18e535ac825&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsoybean-bears-do-not-need-the-chip-bill-to-land-2612%2f&c=12659222224983202762&mkt=en-us)  
  <sub>ainvest, 12h ago</sub>  
  The author expects CBOT March 2027 soybean futures to settle below $12.00 a bushel by Feb. 10, 2027, from $12.53¾ on Dec.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.39 (bar of 2026-12-28), from 500 daily bars
Trend: vs 20d SMA 26.45 (-0.2%), 50d 26.19 (+0.8%), 200d 25.68 (+2.8%); 50d above 200d
Momentum: RSI(14) 49.9 | MACD 0.139 vs signal 0.102 (histogram 0.036)
Returns: 1d -1.6% | 5d -1.1% | 1m +1.6% | 3m -3.5%
52-week range: 21.71 - 28.14 (now 72.8% of the way up)
Volatility: ATR(14) 0.33 (1.3% of price) | annualised 20d 17.6%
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
Cost of holding this fund instead of soybeans itself: -1.2% a year -- a steady drag
Measured: 3 months: fund -3.5%, commodity -2.8%, gap -0.7% | 6 months: fund +9.0%, commodity +13.0%, gap -4.0% | 12 months: fund +17.9%, commodity +19.1%, gap -1.2%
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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 14.1% of open interest (976,610 contracts)
Change on the week: +1.7% of open interest
Crowding: 40% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.5% (-583.08K) over 7d | 1 month: -6.8% (-2.71M) over 31d | 3 months: -15.5% (-6.77M) over 90d
Shares outstanding: 1.40M | fund size: 37.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Wall Street's go-to natural gas ETF just hit an all-time low in the dead of winter](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c746cf704b67baf94fd52f6e4d23&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fwhy-wall-street-s-go-to-natural-gas-etf-just-hit-an-all-time-low-in-the-dead-of-winter%2far-AA2kuO6b&c=6353095590389744363&mkt=en-us)  
  <sub>Benzinga on MSN, 27h ago</sub>  
  Late December is when natural gas investors count on the cold. This year, the forecast has taken it away. The United States Natural Gas Fund LP (NYSE:UNG), the ETF many investors use to bet on gas ...
- [Natural Gas Fell 13%. The 15-Minute Bet Is Still a Coin Flip.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c746cf704b67baf94fd52f6e4d23&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-fell-13-percent-the-15-minute-bet-is-still-a-coin-flip-2612%2f&c=15288366274699256608&mkt=en-us)  
  <sub>ainvest, 12h ago</sub>  
  January natural gas fell 45.7 cents, or 13.3%, to an eight-week low; United States Natural Gas Fund (UNG) dropped 11.45% to $8.97. Warm U.S.
- [Refiners Doubled While Gas Producers Fell. The Spreads Explain Why.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c746cf704b67baf94fd52f6e4d23&url=https%3a%2f%2fwww.ainvest.com%2fnews%2frefiners-doubled-while-gas-producers-fell-the-spreads-explain-why-2612%2f&c=14587512271621726963&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  Brent rose 47.6% and natural gas fell 35.8% in 2026; Valero (VLO) and Marathon Petroleum (MPC) each returned about 125%, while EQT fell 12%.
- [한겨울에 사상 최저치 찍은 천연가스 ETF···월가 대표 상품에 무슨 일이?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c746cf704b67baf94fd52f6e4d23&url=https%3a%2f%2fkr.benzinga.com%2fnews%2fusa%2fothermarkets%2f%25ed%2595%259c%25ea%25b2%25a8%25ec%259a%25b8%25ec%2597%2590-%25ec%2582%25ac%25ec%2583%2581-%25ec%25b5%259c%25ec%25a0%2580%25ec%25b9%2598-%25ec%25b0%258d%25ec%259d%2580-%25ec%25b2%259c%25ec%2597%25b0%25ea%25b0%2580%25ec%258a%25a4-etf%25ec%259b%2594%25ea%25b0%2580-%25eb%258c%2580%25ed%2591%259c%2f&c=6841410168942090877&mkt=en-us)  
  <sub>kr.benzinga, 19h ago</sub>  
  12월 말은 천연가스 투자자들이 추위를 기대하는 시기다. 하지만 올해 예보에 따르면 그 기대가 무산되었다.많은 투자자들이 천연가스 가격 상승에 베팅하기 위해 활용하는 ETF인 미국 천연가스 펀드 LP(NYSE:UNG)는 월요일 정규장에서 11.45% 급락했다. 이 펀드는 역분할을 반영한 가격 기준으로 2007년 4월 상장 이후 최저치인 8.87달러까지 떨어 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 9.05 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 10.25 (-11.8%), 50d 10.02 (-9.7%), 200d 10.68 (-15.3%); 50d below 200d
Momentum: RSI(14) 35.8 | MACD -0.147 vs signal 0.031 (histogram -0.177)
Returns: 1d +0.8% | 5d -11.1% | 1m -8.1% | 3m -12.6%
52-week range: 8.97 - 16.90 (now 0.9% of the way up)
Volatility: ATR(14) 0.45 (5.0% of price) | annualised 20d 66.0%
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
Cost of holding this fund instead of natural gas itself: 6.9% a year -- the roll has been paying this fund
Measured: 3 months: fund -12.6%, commodity -7.6%, gap -5.0% | 6 months: fund -22.8%, commodity -15.0%, gap -7.8% | 12 months: fund -29.4%, commodity -36.3%, gap +6.9%
A commodity fund holds futures, not natural gas, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-12-18 (published the following Wednesday)
  Natural gas: 3,655.0 billion cubic feet, -101.0 on the week (a draw), 85% percentile over 52 weeks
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 14.2% of open interest (1,493,902 contracts)
Change on the week: +1.6% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.6% (2.43M) over 7d | 1 month: -8.4% (-37.02M) over 33d | 3 months: -16.9% (-82.82M) over 95d
Shares outstanding: 44.92M | fund size: 406.29M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Oil (USO) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 135.12 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 136.47 (-1.0%), 50d 144.57 (-6.5%), 200d 135.18 (-0.0%); 50d above 200d
Momentum: RSI(14) 45.7 | MACD -1.648 vs signal -2.310 (histogram 0.662)
Returns: 1d -0.3% | 5d -2.0% | 1m -1.9% | 3m -5.7%
52-week range: 67.79 - 169.53 (now 66.2% of the way up)
Volatility: ATR(14) 3.79 (2.8% of price) | annualised 20d 40.8%
Volume: 0.19x the 20-day average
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
US inventories, week ending 2026-12-18 (published the following Wednesday)
  Crude oil: 423.3 million barrels, +0.8 on the week (a build), 44% percentile over 52 weeks
  Petrol: 227.2 million barrels, +0.9 on the week (a build), 67% percentile over 52 weeks
  Diesel: 115.0 million barrels, +1.7 on the week (a build), 73% percentile over 52 weeks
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-21, published the following Friday)
Large speculators: net long 0.5% of open interest (1,826,935 contracts)
Change on the week: +0.6% of open interest
Crowding: 17% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.1% (-1.61M) over 7d | 1 month: -1.4% (-26.78M) over 33d | 3 months: +7.9% (139.35M) over 95d
Shares outstanding: 14.07M | fund size: 1.90B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Soybeans Slide as U.S. Chip Limits Raise Trade Risk with China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b33c74c6e5540fa9796f6de05ce8313&url=https%3a%2f%2fwww.briefs.co%2fnews%2fsoybeans-slide-as-u-s-chip-limits-raise-trade-risk-with-chin%2f&c=4768321537935198036&mkt=en-us)  
  <sub>briefs, 31h ago</sub>  
  U.S. limits on AI chips raise risk of Chinese retaliation, sending soybean, wheat and corn futures lower and jeopardizing U.S. farm export deals.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.34% (+0.04 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.06% (+0.05 on the week) | 30-year 5.47% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.72 points -- upward sloping (normal)
US dollar index: 106.36 (+0.20 on the week)
Volatility (VIX): 15.70 (-1.3 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.17 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 20.56 (-1.9%), 50d 21.45 (-6.0%), 200d 23.48 (-14.1%); 50d below 200d
Momentum: RSI(14) 40.0 | MACD -0.462 vs signal -0.493 (histogram 0.032)
Returns: 1d +2.2% | 5d -0.9% | 1m -6.2% | 3m -19.5%
52-week range: 19.74 - 28.00 (now 5.1% of the way up)
Volatility: ATR(14) 0.36 (1.8% of price) | annualised 20d 19.4%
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
Cost of holding this fund instead of wheat itself: -7.0% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -19.5%, commodity -20.8%, gap +1.3% | 6 months: fund -8.5%, commodity -5.6%, gap -2.9% | 12 months: fund -1.3%, commodity +5.7%, gap -7.0%
A commodity fund holds futures, not wheat, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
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
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 14.2% of open interest (553,986 contracts)
Change on the week: +0.6% of open interest
Crowding: 38% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.5% (-1.15M) over 7d | 1 month: -4.8% (-10.66M) over 31d | 3 months: -26.5% (-76.11M) over 90d
Shares outstanding: 10.45M | fund size: 210.81M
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

