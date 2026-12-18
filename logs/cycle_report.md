# Daily report

**18 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 71 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 6 | 10 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 3 | 38 |
| Commodities | 9 | 0 | 0 | 9 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Argentina (ARGT) · Sector or country | **Stop raised.** At -0.02R, following the price. Stop-loss raised 66.93 → 68.07. |
| ASML (ASML) · Company | **Stop raised.** At +0.60R, following the price. Stop-loss raised 1266.42 → 1282.41. |
| Elbit Systems (ESLT) · Company | **Stop raised.** At +2.25R, following the price. Stop-loss raised 779.39 → 785.92. |
| US media and communication (XLC) · Sector or country | **Stop raised.** At +1.52R, following the price. Stop-loss raised 106.95 → 107.35. |
| HDFC Bank (HDB) · Company | **Holding.** +5.17R, holding 51 shares. Stop-loss 27.66. |
| India (INDA) · Sector or country | **Holding.** -0.08R, holding 2 shares. Stop-loss 53.73. |
| Microsoft (MSFT) · Company | **Holding.** +0.85R, holding 7 shares. Stop-loss 451.52. |
| Nvidia (NVDA) · Company | **Holding.** -0.23R, holding 1 shares. Stop-loss 141.22. |
| Royal Bank of Canada (RY) · Company | **Holding.** +1.31R, holding 1 shares. Stop-loss 184.05. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [ASML Holding N. V’s (ASML) Edge Lithography Monopoly Continues to Drive Growth](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f5dad74f42be4819cad95f302d&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fasml-holding-n-v-asml-165601233.html&c=8009923935090740662&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Sands Capital, an investment management company, released its “Global Growth Strategy” third-quarter 2026 investor letter. The letter can be downloaded here. Global Growth adopts a flexible approach ...
- [ASML Holding vs. Dell Technologies: Which AI-Driven Company Is Seeing Stronger Revenue Trends?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f5dad74f42be4819cad95f302d&url=https%3a%2f%2fwww.aol.com%2farticles%2fasml-holding-vs-dell-technologies-115001000.html&c=10724314880792868058&mkt=en-us)  
  <sub>AOL, 11h ago</sub>  
  ASML Holding's revenue the past two years peaked in the quarter ended Sept. 2026, while Dell Technologies has been on a different trajectory.
- [ASML Holding stock: Wells Fargo keeps Overweight, cuts target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f5dad74f42be4819cad95f302d&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fasml-holding-stock-wells-fargo-keeps-overweight-cuts-target%2f70683113&c=15674268774492366676&mkt=en-us)  
  <sub>Ad Hoc News, 30h ago</sub>  
  ASML Holding stock keeps Wells Fargo's Overweight view after the bank lowered its target. China exposure and AI spending remain key investor issues. The bank lowered its valuation target in a report ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,395.67 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 1,323.20 (+5.5%), 50d 1,466.49 (-4.8%), 200d 1,591.00 (-12.3%); 50d below 200d
Momentum: RSI(14) 52.4 | MACD -32.414 vs signal -51.354 (histogram 18.940)
Returns: 1d -0.0% | 5d +6.3% | 1m +0.0% | 3m -18.4%
52-week range: 1,036.31 - 1,989.44 (now 37.7% of the way up)
Volatility: ATR(14) 56.47 (4.0% of price) | annualised 20d 62.4%
Volume: 0.14x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 538.02B
Valuation: trailing P/E 34.45 | forward P/E 21.81 | P/B 1,198.62 | PEG n/a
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
Price target: mean 1,969.96 (+41.1% vs last close), range 826.63 - 2,808.60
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

- [Caterpillar vs. Eaton: Which Industrial Giant Is Enjoying the Better Revenue Trend?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fe5a2a4689bfaec1ab21644a6a&url=https%3a%2f%2fwww.aol.com%2farticles%2fcaterpillar-vs-eaton-industrial-giant-123002000.html&c=1799695934703059172&mkt=en-us)  
  <sub>AOL, 10h ago</sub>  
  Eaton's revenue rose in six of seven quarters sequentially, and the article looks at which of the two industrial names has the steadier recent sales record.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 571.47 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 557.16 (+2.6%), 50d 617.43 (-7.4%), 200d 785.95 (-27.3%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD -16.688 vs signal -22.154 (histogram 5.466)
Returns: 1d +0.3% | 5d +7.8% | 1m +2.3% | 3m -30.0%
52-week range: 510.45 - 1,064.90 (now 11.0% of the way up)
Volatility: ATR(14) 23.06 (4.0% of price) | annualised 20d 53.6%
Volume: 0.20x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 261.50B
Valuation: trailing P/E 22.43 | forward P/E 17.78 | P/B 12.17 | PEG n/a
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
Ratings: 3 strong buy, 15 buy, 10 hold, 1 sell, 0 strong sell
Price target: mean 778.18 (+36.2% vs last close), range 575.00 - 1,013.00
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

- [Elbit Systems Awarded Approximately $4.915 Billion in German Missile Contracts Over Four and 10 Years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545ff22924caea37e39af4ca51d62&url=https%3a%2f%2fwww.tipranks.com%2fnews%2fcompany-announcements%2felbit-systems-awarded-approximately-4-915-billion-in-german-missile-contracts-over-four-and-10-years&c=11722082416941070902&mkt=en-us)  
  <sub>TipRanks, 23h ago</sub>  
  An announcement from Elbit Systems ( ($IL:ESLT) ) is now available. On Dec. 17, 2026, Elbit Systems announced contracts totaling approximately $4.915 billion to ...
- [Elbit Systems stock: Germany awards $4.915 billion missile contracts](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545ff22924caea37e39af4ca51d62&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2felbit-systems-stock-germany-awards-4-915-billion-missile-contracts%2f70683180&c=2767933772675783007&mkt=en-us)  
  <sub>Ad Hoc News, 29h ago</sub>  
  Elbit Systems won contracts totaling 4.915 billion US dollars on Thursday, December 17, 2026, to supply surface-to-surface missiles to the German Armed Forces and establish a missile production line ...
- [Elbit's $4.9 Billion German Order Breaks Down to About $635 Million a Year](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545ff22924caea37e39af4ca51d62&url=https%3a%2f%2fwww.ainvest.com%2fnews%2felbits-4-point-9-billion-german-order-breaks-down-to-about-635-million-a-year-2612%2f&c=13943828285598602740&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  Elbit Systems disclosed two German missile contracts totaling about $4.915 billion, its largest order package to date.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 836.12 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 740.81 (+12.9%), 50d 731.73 (+14.3%), 200d 785.36 (+6.5%); 50d below 200d
Momentum: RSI(14) 70.7 | MACD 31.488 vs signal 18.351 (histogram 13.137)
Returns: 1d -0.8% | 5d +5.6% | 1m +19.7% | 3m +11.4%
52-week range: 541.16 - 1,014.33 (now 62.3% of the way up)
Volatility: ATR(14) 25.11 (3.0% of price) | annualised 20d 30.5%
Volume: 0.11x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 39.20B
Valuation: trailing P/E 57.39 | forward P/E 41.05 | P/B 8.57 | PEG n/a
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
Consensus: hold (mean 2.67 on a 1=strong buy to 5=strong sell scale, 6 analysts)
Ratings: 0 strong buy, 1 buy, 5 hold, 0 sell, 0 strong sell
Price target: mean 854.83 (+2.2% vs last close), range 739.00 - 945.00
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
Net: +0 shares | insiders hold 19,305,496 shares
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

- [Alphabet: Market's Pessimism Creates A Clear Mispricing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7c6b0414e8c24bb33fe1a30f9&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978774-alphabet-markets-pessimism-creates-a-clear-mispricing&c=18299542048474479546&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  AI and cloud growth support shares below 19x forward earnings, though agentic search threatens over half of revenue.
- [Apple’s Lead Over Alphabet Just Hit a Record $1.7 Trillion. Is It the Safest Big Tech Stock for 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7c6b0414e8c24bb33fe1a30f9&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fapples-lead-over-alphabet-just-hit-a-record-1-7-trillion-is-it-the-safest-big-tech-stock-for-2027%2f&c=10638613039267518859&mkt=en-us)  
  <sub>24/7 Wall St., 31h ago</sub>  
  While rivals pour billions into AI infrastructure, Apple is spending a fraction and still funding a massive buyback. But rising memory costs are squeezing margins, and analysts are already cutting ...
- [Why Alphabet stock is trading up today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7c6b0414e8c24bb33fe1a30f9&url=https%3a%2f%2fstockstory.org%2fus%2fstocks%2fnasdaq%2fgoogl%2fnews%2fwhy-up-down%2fwhy-alphabet-stock-is-trading-up-today-2&c=17173673146986051161&mkt=en-us)  
  <sub>stockstory, 29h ago</sub>  
  What happened? Shares of online advertising giant Alphabet (NASDAQ:GOOGL) jumped 4.7% in the afternoon session after buyers stepped back into technology and ...
- [Alphabet Just Unleashed New Gemini Minis -- Here's What It Means for Its Enterprise AI Push](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7c6b0414e8c24bb33fe1a30f9&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2falphabet-just-unleashed-new-gemini-minis-heres-what-it-means-for-its-enterprise-ai-push%2far-AA2jNdeN&c=9873402715633630607&mkt=en-us)  
  <sub>The Motley Fool on MSN, 30h ago</sub>  
  Alphabet's new Gemini minis bring autonomous, multi-model AI agents into Google Workspace to help drive its booming Google Cloud business.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 277.00 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 279.31 (-0.8%), 50d 297.38 (-6.9%), 200d 334.16 (-17.1%); 50d below 200d
Momentum: RSI(14) 46.0 | MACD -6.469 vs signal -6.925 (histogram 0.456)
Returns: 1d -1.0% | 5d +3.0% | 1m -1.9% | 3m -22.0%
52-week range: 262.57 - 402.62 (now 10.3% of the way up)
Volatility: ATR(14) 9.81 (3.5% of price) | annualised 20d 47.9%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.41T
Valuation: trailing P/E 14.46 | forward P/E 17.98 | P/B 5.16 | PEG n/a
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
Consensus: strong_buy (mean 1.41 on a 1=strong buy to 5=strong sell scale, 55 analysts)
Ratings: 11 strong buy, 43 buy, 7 hold, 0 sell, 0 strong sell
Price target: mean 391.43 (+41.3% vs last close), range 300.00 - 500.00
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

- [HDFC Bank stock: Bernstein raises target to INR 1,250](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa42564193b9bf13d9bc16e1c1&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fhdfc-bank-stock-bernstein-raises-target-to-inr-1-250%2f70682762&c=1463031987248926833&mkt=en-us)  
  <sub>Ad Hoc News, 31h ago</sub>  
  Bernstein retained its Outperform rating on HDFC Bank and raised its price target from INR 1,150 to INR 1,250 in a report dated Wednesday, December 16. The Economic Times said the lender remained the ...
- [21,622 Call Contracts Traded on HDFC Bank Ltd. as Stock Holds Near Rs 880 Strike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa42564193b9bf13d9bc16e1c1&url=https%3a%2f%2fwww.marketsmojo.com%2fnews%2fstocks-in-action%2fhdfc-bank-sees-robust-call-option-activity-signalling-bullish-market-sentiment-4298320&c=973350299945878887&mkt=en-us)  
  <sub>marketsmojo, 14h ago</sub>  
  On 18 Dec 2026, HDFC Bank Ltd. witnessed a surge of 21,622 call contracts traded at the Rs 880 strike price, closely aligned with the stock’s closing price of ...
- [P/E at 108 vs Industry's 22: What the Data Shows for HDFC Bank Ltd.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa42564193b9bf13d9bc16e1c1&url=https%3a%2f%2fwww.marketsmojo.com%2fnews%2fstocks-in-action%2fhdfc-bank-ltd-navigating-market-challenges-amidst-nifty-50-membership-4297620&c=15204928423952566922&mkt=en-us)  
  <sub>marketsmojo, 19h ago</sub>  
  A price-to-earnings ratio of 108 against an industry average of 22 represents a striking premium for HDFC Bank Ltd. Previously rated Hold bOJO, the ...
- [Stocks to buy: Aptus से CMS Info Systems तक, Jefferies ने दी खरीदने की सलाह, 54-77% रिटर्न का अनुमान](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa42564193b9bf13d9bc16e1c1&url=https%3a%2f%2fwww.msn.com%2fhi-in%2fnews%2fother%2fstocks-to-buy-aptus-%25E0%25A4%25B8%25E0%25A5%2587-cms-info-systems-%25E0%25A4%25A4%25E0%25A4%2595-jefferies-%25E0%25A4%25A8%25E0%25A5%2587-%25E0%25A4%25A6-%25E0%25A4%2596%25E0%25A4%25B0-%25E0%25A4%25A6%25E0%25A4%25A8%25E0%25A5%2587-%25E0%25A4%2595-%25E0%25A4%25B8%25E0%25A4%25B2-%25E0%25A4%25B9-54-77-%25E0%25A4%25B0-%25E0%25A4%259F%25E0%25A4%25B0%25E0%25A5%258D%25E0%25A4%25A8-%25E0%25A4%2595-%25E0%25A4%2585%25E0%25A4%25A8%25E0%25A5%2581%25E0%25A4%25AE-%25E0%25A4%25A8%2far-AA2jNnJV&c=7320472524789490021&mkt=en-us)  
  <sub>ETNow Swadesh on MSN, 30h ago</sub>  
  Stocks to Buy : शेयर बाजार में निवेश के लिए Jefferies ने चार शेयरों पर खरीदारी की सलाह दी है। ब्रोकरेज को Aptus, HDB Financial समेत इन शेयरों में 54-77 फीसदी तक तेजी की उम्मीद है। ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.81 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 28.32 (+1.7%), 50d 25.60 (+12.5%), 200d 24.87 (+15.8%); 50d above 200d
Momentum: RSI(14) 64.4 | MACD 0.834 vs signal 0.965 (histogram -0.131)
Returns: 1d +0.4% | 5d +0.8% | 1m +9.9% | 3m +21.8%
52-week range: 21.36 - 36.54 (now 49.0% of the way up)
Volatility: ATR(14) 0.58 (2.0% of price) | annualised 20d 28.1%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 148.21B
Valuation: trailing P/E 18.58 | forward P/E 20.03 | P/B 11.47 | PEG n/a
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
Price target: mean 31.80 (+10.4% vs last close), range 26.20 - 36.00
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

- [Jamie Dimon Reportedly Says JPMorgan Chase Is Targeting Post-Quantum Encryption By July 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7e5a542088ad2c65735518236&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fjamie-dimon-reportedly-says-jp-morgan-chase-is-targeting-post-quantum-encryption-by-july-2027%2fcNddFSKRa55&c=5391224625538989448&mkt=en-us)  
  <sub>Stocktwits, 10h ago</sub>  
  According to a Reuters report, JPMorgan CEO Jamie Dimon the bank’s target during a private meeting with other bank CEOs ...
- [JPMorgan, Bank of America help finance $21B Japan-backed U.S. chip project](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7e5a542088ad2c65735518236&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684350-jpmorgan-bank-of-america-help-finance-21b-japan-backed-us-chip-project&c=9326853220912948919&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  JPMorgan Chase and Bank of America join Japan's JBIC in about $412 million of first-round financing for two New York chip plants.
- [Delta Air, JPMorgan, Chubb and a tech stock on CNBC’s ‘Final Trades’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7e5a542088ad2c65735518236&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fdelta-air-jpmorgan-chubb-and-a-tech-stock-on-cnbc-s-final-trades%2far-AA2jRxIu&c=10658450412314408957&mkt=en-us)  
  <sub>Benzinga on MSN, 10h ago</sub>  
  On CNBC’s “Halftime Report Final Trades,” Joshua Brown, co-founder and CEO of Ritholtz Wealth Management, picked Delta Air Lines, Inc. (NYSE:DAL). TD Cowen analyst Tom Fitzgerald maintained a Buy ...
- [JPMorgan targets July 2027 for post-quantum encryption rollout: Report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7e5a542088ad2c65735518236&url=https%3a%2f%2fcryptobriefing.com%2fjpmorgan-post-quantum-encryption-2027%2f&c=17613428959221253906&mkt=en-us)  
  <sub>Crypto Briefing, 8h ago</sub>  
  JPMorgan plans to lead by adopting post-quantum encryption by 2027, pushing the financial sector ahead amid rising AI and quantum threats.
- [JPMorgan Chase & Co. Files Initial Substantial Holding Notice for Ingenia Communities Group at 5.10%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f7e5a542088ad2c65735518236&url=https%3a%2f%2fkalkine.com.au%2fnews%2fannouncements%2fjpmorgan-chase-co-files-initial-substantial-holding-notice-for-ingenia-communities-group-at-510&c=14503355121617277920&mkt=en-us)  
  <sub>kalkine, 12h ago</sub>  
  Ingenia Communities Group (ASX:INA) has received an initial substantial holding notice from JPMorgan Chase & Co. and its affiliates, disclosing a 5.10% voting interest in the company as of 15 December ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 302.71 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 310.97 (-2.7%), 50d 326.44 (-7.3%), 200d 325.69 (-7.1%); 50d above 200d
Momentum: RSI(14) 39.2 | MACD -8.994 vs signal -8.050 (histogram -0.944)
Returns: 1d +0.6% | 5d -0.1% | 1m -6.6% | 3m -14.0%
52-week range: 282.84 - 365.18 (now 24.1% of the way up)
Volatility: ATR(14) 7.23 (2.4% of price) | annualised 20d 25.7%
Volume: 0.26x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 803.88B
Valuation: trailing P/E 12.70 | forward P/E 11.81 | P/B 2.29 | PEG n/a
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
Price target: mean 371.83 (+22.8% vs last close), range 312.00 - 425.00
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

- [NVO Stock Advances After-Hours On Glemway FDA Nod, Intensifying Obesity Market Share Fight With Lilly](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa3f844d05be0aa0a1d64dc722&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2fnvo-stock-advances-hours-glemway-001316929.html&c=5856145584017435704&mkt=en-us)  
  <sub>Yahoo Finance, 22h ago</sub>  
  Glemway pairs semaglutide—the active ingredient in Wegovy and Ozempic—with cagrilintide, another compound that promotes satiety.
- [Eli Lilly is trying to disrupt its own business. Here's why that's great news for investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa3f844d05be0aa0a1d64dc722&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2feli-lilly-is-trying-to-disrupt-its-own-business-here-s-why-that-s-great-news-for-investors%2far-AA2jOCHp&c=9899853699079356131&mkt=en-us)  
  <sub>The Motley Fool on MSN, 25h ago</sub>  
  Can anyone seriously challenge Eli Lilly in its most important area?
- [Eli Lilly vs. Pfizer: Which Pharma Giant Is Seeing the Better Revenue Trend?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fa3f844d05be0aa0a1d64dc722&url=https%3a%2f%2fwww.aol.com%2farticles%2feli-lilly-vs-pfizer-pharma-182002000.html&c=17964603001522838811&mkt=en-us)  
  <sub>AOL, 28h ago</sub>  
  Pfizer's revenue peaked in the quarter ended December 2024, while Eli Lilly's climbed through most of the recent period.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,296.71 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 1,378.48 (-5.9%), 50d 1,350.43 (-4.0%), 200d 1,151.38 (+12.6%); 50d above 200d
Momentum: RSI(14) 35.2 | MACD -8.496 vs signal 6.182 (histogram -14.678)
Returns: 1d -2.1% | 5d -5.7% | 1m -6.2% | 3m +11.3%
52-week range: 851.21 - 1,443.50 (now 75.2% of the way up)
Volatility: ATR(14) 35.00 (2.7% of price) | annualised 20d 24.3%
Volume: 0.28x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.16T
Valuation: trailing P/E 42.09 | forward P/E 25.37 | P/B 28.70 | PEG n/a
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
Price target: mean 1,528.23 (+17.9% vs last close), range 960.00 - 1,795.00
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
Last 180 days: bought 40,725 shares in 40 transaction(s) | sold 294,887 shares in 7
Net: -254,162 shares (-12.8% of insider holdings) | insiders hold 1,728,045 shares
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

- [MercadoLibre Is Down More Than 35% From Its High. History Says This Is When to Buy.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254601bc384f82988c2f3796abb36f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmercadolibre-is-down-more-than-35-from-its-high-history-says-this-is-when-to-buy%2far-AA2jRHnP&c=14578686731364381278&mkt=en-us)  
  <sub>The Motley Fool on MSN, 9h ago</sub>  
  Heavy spending has squeezed MercadoLibre’s margins before, and the payoff came later.
- [MercadoLibre vs. Target: Which Stock Is a Better Buy for 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254601bc384f82988c2f3796abb36f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmercadolibre-vs-target-stock-better-181825555.html&c=1889045449518952462&mkt=en-us)  
  <sub>Yahoo Finance, 28h ago</sub>  
  Can MercadoLibre's fintech-fueled growth in Latin America outpace Target's omnichannel stability in the U.S. over the next few years?
- [MercadoLibre收涨1.9%，成交额7.02亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254601bc384f82988c2f3796abb36f&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvyv1346066.shtml&c=11924545312828940168&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，MercadoLibre（MELI）收涨1.9%，报1445.32美元，成交额7.02亿美元，市值732.73亿美元。 公司最新财报显示，季度营收107.5亿美元，同比增长45.09%；净利润4.48亿美元，同比增长6.41%。 公司简介 该公司的电子商务产品通过互联网平台实现零售和批发，旨在为用户提供一系列服务以促进商业交易。该公司的地理覆盖范围包括拉丁美洲的约18个国家。该公司的 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,444.46 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 1,461.77 (-1.2%), 50d 1,584.76 (-8.9%), 200d 1,725.24 (-16.3%); 50d below 200d
Momentum: RSI(14) 43.9 | MACD -36.674 vs signal -41.683 (histogram 5.010)
Returns: 1d -0.1% | 5d -0.8% | 1m +1.5% | 3m -20.7%
52-week range: 1,355.00 - 2,295.00 (now 9.5% of the way up)
Volatility: ATR(14) 52.71 (3.6% of price) | annualised 20d 34.6%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 73.23B
Valuation: trailing P/E 38.43 | forward P/E 27.27 | P/B 8.93 | PEG n/a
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
Price target: mean 2,129.68 (+47.4% vs last close), range 1,600.00 - 2,700.00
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

- [MSFT Stock In 2027: Is A Rebound To $625 Realistic?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f309014e8fa4bae7cd02ab7d44&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmsft-stock-2027-rebound-625-110259689.html&c=16451323877605205767&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Is this a bargain or a warning? Microsoft (MSFT) stock closed at $439.20 on December 17, 21% below its November 4 record close of $555.80 and about 9% below its 2025 year-end close of $483.62. Yet the ...
- [Microsoft stock is Morgan Stanley’s top software pick for 2027 and it’s a bold choice](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f309014e8fa4bae7cd02ab7d44&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fmicrosoft-stock-is-morgan-stanley-s-top-software-pick-for-2027-and-it-s-a-bold-choice%2far-AA2jMLuU&c=16808294006476316446&mkt=en-us)  
  <sub>Barron's on MSN, 31h ago</sub>  
  Microsoft stock is ending 2026 with a whimper but Morgan Stanley believes 2027 can be different.
- [Citi cuts Microsoft target on near-term headwinds, says shares attractive for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f309014e8fa4bae7cd02ab7d44&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fciti-cuts-microsoft-target-near-131514731.html&c=1626227519650888864&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Citi on Friday trimmed its price target on Microsoft to $650 from $680 on near-term headwinds, but it maintained a Buy rating on the stock, arguing that it remains attractive over the balance of 2027.
- [Why Microsoft stock is becoming a Wall Street favourite for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f309014e8fa4bae7cd02ab7d44&url=https%3a%2f%2finvezz.com%2fnews%2f2026%2f12%2f18%2fwhy-microsoft-stock-is-becoming-a-wall-street-favourite-for-2027%2f&c=15566171434145932984&mkt=en-us)  
  <sub>Invezz, 18h ago</sub>  
  Microsoft could outperform software peers as AI demand, Azure growth and cybersecurity opportunities support earnings despite sector risks.
- [Microsoft climbs with JPMorgan's focus list move amid rising institutional attention](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f309014e8fa4bae7cd02ab7d44&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4761488-microsoft-climbs-as-jpmorgan-adds%2f&c=6031923678333244620&mkt=en-us)  
  <sub>tradersunion, 26h ago</sub>  
  Microsoft rises after JPMorgan names it a focus stock, highlighting possible shifts in institutional sentiment and analyst outlook for shares.
- [Value Stocks to buy in 2027 that JPMorgan likes: Microsoft, Broadcom, CVS and more](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f309014e8fa4bae7cd02ab7d44&url=https%3a%2f%2finvezz.com%2fnews%2f2026%2f12%2f18%2fvalue-stocks-to-buy-in-2027-that-jpmorgan-likes-microsoft-broadcom-cvs-and-more%2f&c=613406498128818343&mkt=en-us)  
  <sub>Invezz, 14h ago</sub>  
  Value stocks have done well this year and are beating their growth counterparts. The Vanguard Russell 1000 Value ETF (VONV) jumped by 15% this year ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 444.58 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 462.18 (-3.8%), 50d 501.68 (-11.4%), 200d 449.36 (-1.1%); 50d above 200d
Momentum: RSI(14) 39.8 | MACD -20.293 vs signal -19.023 (histogram -1.270)
Returns: 1d +1.2% | 5d +1.1% | 1m -12.5% | 3m -11.4%
52-week range: 352.83 - 555.80 (now 45.2% of the way up)
Volatility: ATR(14) 14.93 (3.4% of price) | annualised 20d 37.5%
Volume: 0.23x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.30T
Valuation: trailing P/E 23.20 | forward P/E 18.37 | P/B 7.02 | PEG n/a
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
Price target: mean 634.70 (+42.8% vs last close), range 440.00 - 870.00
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

<details><summary><b>News</b> — score n/a</summary>

- [NVDA Stock Rebounds Nearly 12%: Is the China Chip Controversy Finally Fading?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fcoinpedia.org%2fstock-market-news%2fnvda-stock-rebounds-nearly-12-is-the-china-chip-controversy-finally-fading%2f&c=1429024781532243276&mkt=en-us)  
  <sub>Coinpedia, 11h ago</sub>  
  Nvidia stock rallied nearly 12% on Thursday after Commerce Secretary Howard Lutnick defended CEO Jensen Huang during a Senate hearing on alleged AI chip ...
- [Nvidia stock jumps 11% on cloud business model report as investors weigh Lutnick testimony, Micron earnings loom](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnvidia-stock-jumps-11-on-cloud-business-model-report-as-investors-weigh-lutnick-testimony-micron-earnings-loom%2far-AA2jN0nU&c=7355205896795709313&mkt=en-us)  
  <sub>Yahoo Finance on MSN, 27h ago</sub>  
  Chip stocks rallied on Thursday, with Nvidia leading the sector higher.
- [What Barchart options data says could come next for NVDA stock after Howard Lutnick’s testimony](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwhat-barchart-options-data-says-could-come-next-for-nvda-stock-after-howard-lutnick-s-testimony%2far-AA2jNSVa&c=3786826457709836042&mkt=en-us)  
  <sub>Barchart on MSN, 29h ago</sub>  
  Nvidia (NVDA) shares remain in focus on Thursday as U.S. Commerce Secretary Howard Lutnick faces tough questions from lawmakers over the alleged smuggling of advanced AI chips into China. The Senate ...
- [Nvidia reportedly puts finishing touches on chip rental plan — NVDA stock falls after Secretary Lutnick testimony, Micron results](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2fnvidia-reportedly-puts-finishing-touches-on-chip-rental-plan-nvda-stock-falls-after-secretary-lutnick-testimony-micron-results%2far-AA2jPf2Y&c=7654672026623545423&mkt=en-us)  
  <sub>Stocktwits on MSN, 18h ago</sub>  
  The chip rental model was first proposed by CEO Jensen Huang during his government hearing last week as a measure to prevent illegal export and use of Nvidia’s hardware. ・Details of Nvidia’s new ...
- [SpaceX Is Buying Only Nvidia Chips for Its Data Centers. Here's What That Means for Nvidia Stock.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fspacex-is-buying-only-nvidia-chips-for-its-data-centers-heres-what-that-means-for-nvidia-stock%2far-AA2jRxIH&c=14629845531595631564&mkt=en-us)  
  <sub>The Motley Fool on MSN, 9h ago</sub>  
  Space Exploration Technologies has big plans for Nvidia's processors both on Earth and in orbit.
- [Nvidia stock gains $300 billion in market value today: Why are NVDA shares rallying on December 17 after Lutnick's hearing? Here are key points investors need to know](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2feconomictimes.indiatimes.com%2fworld%2fbusiness%2fnvidia-stock-gains-300-billion-in-market-value-today-why-are-nvda-shares-rallying-on-december-17-after-lutnicks-hearing-here-are-key-points-investors-need-to-know%2farticleshow%2f136826939.cms&c=14320098756206312089&mkt=en-us)  
  <sub>The Economic Times, 30h ago</sub>  
  Nvidia (NVDA) shares surged nearly 9% after Commerce Secretary Howard Lutnick defended the company's chip distribution during a Senate hearing. Here are the key drivers behind the rally.
- [‘If the Stock Goes Up, He Stays,’ Says Jim Cramer of Jensen Huang. NVIDIA Just Jumped 8% as Washington Weighs Its China Chip Ties](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fif-the-stock-goes-up-he-stays-says-jim-cramer-of-jensen-huang-nvidia-just-jumped-8-as-washington-weighs-its-china-chip-ties%2f&c=8443355609075373669&mkt=en-us)  
  <sub>24/7 Wall St., 31h ago</sub>  
  Jensen Huang’s future at NVIDIA (NASDAQ:NVDA | NVDA Price Prediction) may come down to the share price, according to Jim Cramer. Former CNBC Closing Bell anchor Wilfred Frost asked him on The Master ...
- [Micron ‘Needed A Much Bigger Number, Buyback’, Jim Cramer Says As MU Stock Slides After Q1 Report And Drags NVDA, SNDK, DELL](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fmicron-needed-a-much-bigger-number-buyback-jim-cramer-says-as-mu-stock-slides-after-q1-report-and-drags-nvda-sndk-dell%2fcNddeGGRaPP&c=14311169270748092478&mkt=en-us)  
  <sub>Stocktwits, 20h ago</sub>  
  Micron's Q2 revenue forecast came only slightly beating Wall Street expectations and a sharp runup in shares ahead of the report weighed on MU stock.
- [Is Nvidia Stock a Bargain or a Falling Knife?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fis-nvidia-stock-a-bargain-or-a-falling-knife%2far-AA2jOSQd&c=15874067992292024021&mkt=en-us)  
  <sub>The Motley Fool on MSN, 23h ago</sub>  
  Nvidia's sell-off has pushed its valuation to remarkably low levels despite accelerating earnings growth.
- [Markets News, Dec. 17, 2026: Nasdaq Jumps 4%, S&P 500 Rises 3%, Dow Climbs More Than 1,000 Points as Nvidia Paces AI Rally](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f454204f878b8cb7470ccaed0b&url=https%3a%2f%2fwww.investopedia.com%2fstock-market-today-dow-jones-s-and-p-500-nasdaq-12172026-12388793&c=12057800522981080867&mkt=en-us)  
  <sub>Investopedia, 25h ago</sub>  
  The tech-heavy Nasdaq Composite was recently up 3.9%, while the benchmark S&P 500 rose 2.9%, and the Dow Jones Industrial Average added 1.9%, or 900 points. The major indexes closed sharply higher on ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 135.94 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 139.13 (-2.3%), 50d 174.03 (-21.9%), 200d 198.90 (-31.7%); 50d below 200d
Momentum: RSI(14) 42.9 | MACD -12.503 vs signal -14.368 (histogram 1.865)
Returns: 1d -1.3% | 5d +6.6% | 1m -9.9% | 3m -40.2%
52-week range: 119.22 - 239.24 (now 13.9% of the way up)
Volatility: ATR(14) 9.11 (6.7% of price) | annualised 20d 144.0%
Volume: 0.16x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.26T
Valuation: trailing P/E 14.60 | forward P/E 8.18 | P/B 12.27 | PEG n/a
Profitability: profit margin 62.5% | operating margin 66.1% | ROE 117.4%
Growth (YoY): revenue +103.2% | earnings +107.7%
Balance sheet: debt/equity 14.5% | free cash flow 77.34B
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
Price target: mean 232.07 (+70.7% vs last close), range 135.00 - 350.00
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
Last 180 days: bought 2,636,134 shares in 19 transaction(s) | sold 5,243,102 shares in 9
Net: -2,606,968 shares (-0.3% of insider holdings) | insiders hold 973,199,936 shares
Distinct insiders: 0 buying, 3 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-12-14 TETER TIMOTHY S (General Counsel): 30,463 shares, 3.92M
  - 2026-12-07 DABIRI JOHN O (Director): 439 shares, 56.95K
  - 2026-11-19 TETER TIMOTHY S (General Counsel): 30,000 shares, 4.54M
  - 2026-09-21 TETER TIMOTHY S (General Counsel): 30,460 shares, 6.79M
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Novo Nordisk (NVO) Stock May Be Below Fair Value On Earnings Power](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fccc0040bc98b2ebcda42d377e&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnovo-nordisk-nvo-stock-may-111009462.html&c=9590654646355718375&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Novo Nordisk has seen its share price fall over several timeframes, which naturally raises a question for investors about whether the current valuation still lines up with what its earnings can ...
- [Novo Nordisk (NVO) Stock Edges Up After FDA Approves Weekly Weight-Loss Drug Glemway](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fccc0040bc98b2ebcda42d377e&url=https%3a%2f%2fblockonomi.com%2fnovo-nordisk-nvo-stock-edges-up-after-fda-approves-weekly-weight-loss-drug-glemway%2f&c=2235608044210701252&mkt=en-us)  
  <sub>Blockonomi, 11h ago</sub>  
  Novo Nordisk (NVO) stock edged up after the FDA approved Glemway. See trial results, the $149 launch price, side effects and how it compares with Zepbound.
- [Novo Nordisk (NVO) Faces A Valuation Test, Is It Still 48% Below Fair Value?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fccc0040bc98b2ebcda42d377e&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnovo-nordisk-nvo-faces-valuation-121134281.html&c=13610060119191212053&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Novo Nordisk (NYSE:NVO) has drawn attention after recent trading left the stock down over the past month and past 3 months, with shares closing at US$40.21 on 18 December 2026. For context, Novo ...
- [NVO stock advances after-hours on Glemway FDA nod, intensifying obesity market share fight with Lilly](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fccc0040bc98b2ebcda42d377e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fnvo-stock-advances-after-hours-on-glemway-fda-nod-intensifying-obesity-market-share-fight-with-lilly%2far-AA2jOrkS&c=4656009013235735098&mkt=en-us)  
  <sub>Stocktwits on MSN, 22h ago</sub>  
  In the 68-week REDEFINE 1 trial involving 3,417 adults with obesity or overweight plus a weight-related condition, participants who remained on Glemway lost an average of 22.7% of body weight. ・The ...
- [Stock market today: Dow, S&P 500 futures mixed after Howard Lutnick faces scrutiny at Nvidia hearing — MU, SKE, NVO in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fccc0040bc98b2ebcda42d377e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fstock-market-today-dow-s-p-500-futures-mixed-after-howard-lutnick-faces-scrutiny-at-nvidia-hearing-mu-ske-nvo-in-focus%2far-AA2jQRNa&c=15048534884384251108&mkt=en-us)  
  <sub>Benzinga on MSN, 9h ago</sub>  
  Editor’s Note: The ETFs tracking benchmark indices, lede, economic data, and the headline were updated in the story. U.S. stocks were mixed on Friday, as the Dow Jones, S&P 500, and Nasdaq 100 indices ...
- [FDA Approves Novo Nordisk's Glemway, First GLP-1 And Amylin Combination For Weight Loss](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fccc0040bc98b2ebcda42d377e&url=https%3a%2f%2fwww.rttnews.com%2f3724306%2ffda-approves-novo-nordisk-s-glemway-first-glp-1-and-amylin-combination-for-weight-loss.aspx&c=11463341772841219218&mkt=en-us)  
  <sub>RTTNews, 16h ago</sub>  
  Novo Nordisk ( NVO) announced that the U.S. FDA has approved Glemway (CagriSema), a once-weekly injectable treatment for adults with obesity or overweight and at least one weight-related medical ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.08 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 40.40 (-3.2%), 50d 39.99 (-2.3%), 200d 42.57 (-8.2%); 50d below 200d
Momentum: RSI(14) 42.3 | MACD -0.142 vs signal 0.051 (histogram -0.193)
Returns: 1d -2.8% | 5d -3.9% | 1m -0.9% | 3m -1.8%
52-week range: 35.29 - 63.98 (now 13.2% of the way up)
Volatility: ATR(14) 1.01 (2.6% of price) | annualised 20d 29.1%
Volume: 0.18x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 172.09B
Valuation: trailing P/E 9.89 | forward P/E 11.13 | P/B 5.27 | PEG n/a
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
Price target: mean 44.66 (+14.3% vs last close), range 38.33 - 62.28
Recent rating changes:
  - 2026-10-12 BMO Capital: main, Market Perform -> Market Perform
  - 2026-09-11 Morgan Stanley: down, Equal-Weight -> Underweight
  - 2026-03-02 Goldman Sachs: down, Buy -> Neutral
  - 2026-02-24 JP Morgan: down, Overweight -> Neutral
  - 2026-01-09 CICC: init, ? -> Outperform
  - 2025-12-08 Argus Research: down, Buy -> Hold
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

- [Procter & Gamble vs. Starbucks: Which Stock Is a Better Buy for 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460238fd42aa9c1c89e52a0b096f&url=https%3a%2f%2fwww.aol.com%2farticles%2fprocter-gamble-vs-starbucks-stock-011001000.html&c=6079088993648820589&mkt=en-us)  
  <sub>AOL, 23h ago</sub>  
  Procter & Gamble's essentials and Starbucks' coffeehouse footprint carry very different risks, and the choice comes down to which one fits your portfolio.
- [Here's Where I Think Procter & Gamble Stock Will Be in 5 Years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460238fd42aa9c1c89e52a0b096f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fheres-where-i-think-procter-gamble-stock-will-be-in-5-years%2far-AA2jO37k&c=3773071547926697604&mkt=en-us)  
  <sub>The Motley Fool on MSN, 26h ago</sub>  
  The Tide maker's earnings have grown faster than its stock price for five years, and I expect that to continue.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 172.12 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 173.32 (-0.7%), 50d 166.95 (+3.1%), 200d 151.48 (+13.6%); 50d above 200d
Momentum: RSI(14) 53.2 | MACD 1.613 vs signal 2.489 (histogram -0.876)
Returns: 1d +0.1% | 5d -0.5% | 1m +1.1% | 3m +17.8%
52-week range: 138.04 - 177.08 (now 87.3% of the way up)
Volatility: ATR(14) 2.64 (1.5% of price) | annualised 20d 11.5%
Volume: 0.24x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 398.95B
Valuation: trailing P/E 25.92 | forward P/E 23.14 | P/B 7.34 | PEG n/a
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
Consensus: buy (mean 2.00 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 6 strong buy, 10 buy, 8 hold, 0 sell, 1 strong sell
Price target: mean 180.74 (+5.0% vs last close), range 151.00 - 205.00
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

- [Royal Bank of Canada stock launches prime brokerage expansion](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f877da44028346bfc708e8fdb8&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2froyal-bank-of-canada-stock-launches-prime-brokerage-expansion%2f70686352&c=7370953672880644648&mkt=en-us)  
  <sub>Ad Hoc News, 9h ago</sub>  
  Royal Bank of Canada is launching a prime brokerage business in the United States and Europe, according to a Reuters press digest carried by Fidelity on Friday, December 18, 2026, ...
- [Why Moderna Soared Today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f877da44028346bfc708e8fdb8&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fRY%2fpressreleases%2f9338147%2fwhy-moderna-soared-today%2f&c=9956746721512288499&mkt=en-us)  
  <sub>The Globe and Mail, 26h ago</sub>  
  Detailed price information for Royal Bank of Canada (RY-N) from The Globe and Mail including charting and trades.
- [Royal Bank Of Canada RY Stock Forecast & Price Target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f877da44028346bfc708e8fdb8&url=https%3a%2f%2ffinance.yahoo.com%2fresearch%2fstock-forecast%2fRY%2f&c=1455106616616585184&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  U.S. stocks are trading near record highs - but despite the strong performance, they are being bested by global emerging stocks. A leading industrialized global stock market index, the ETF EAFE (EFA), ...
- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f877da44028346bfc708e8fdb8&url=https%3a%2f%2fmarkets.financialcontent.com%2fstartribune%2fquote%2fny%3ary&c=17694635556520958713&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Royal Bank of Canada is publicly traded on the New York Stock Exchange. What exchange does Royal Bank of Canada trade on? Royal Bank of Canada trades on the New York Stock Exchange. What is the ...
- [Royal Bank of Canada stock rises Thursday, still underperforms market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f877da44028346bfc708e8fdb8&url=https%3a%2f%2fwww.marketwatch.com%2fdata-news%2froyal-bank-of-canada-stock-rises-thursday-still-underperforms-market-af7d4372-05175c2deb33&c=11671371990744748634&mkt=en-us)  
  <sub>MarketWatch, 25h ago</sub>  
  Royal Bank of Canada closed 15.9% short of its 52-week high of C$306.38, which the company reached on July 16th. Supported by world-class markets data from Dow Jones and FactSet, and partnering with ...
- [Royal Bank of Canada (RY.TO)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545f877da44028346bfc708e8fdb8&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fRY.TO%2fdividends%2f&c=10688776272728249828&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  Enhance your stock picks with dividend metrics like per-share dividends, yield, frequency, payout ratios, and more.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 178.61 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 184.83 (-3.4%), 50d 193.92 (-7.9%), 200d 192.96 (-7.4%); 50d above 200d
Momentum: RSI(14) 33.2 | MACD -4.731 vs signal -4.215 (histogram -0.516)
Returns: 1d -0.0% | 5d -2.0% | 1m -6.1% | 3m -13.4%
52-week range: 157.85 - 217.87 (now 34.6% of the way up)
Volatility: ATR(14) 3.48 (1.9% of price) | annualised 20d 22.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 245.75B
Valuation: trailing P/E 15.61 | forward P/E 14.02 | P/B 2.59 | PEG n/a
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
Ratings: 3 strong buy, 6 buy, 6 hold, 0 sell, 0 strong sell
Price target: mean 202.60 (+13.4% vs last close), range 179.95 - 220.43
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

- [TEVA Rejected at $40.03 Resistance, $36.31 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fd4d71405da63a1dbe60714132&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f91%2fThe_Technical_Signals_Behind_TEVA_That_Institutions_Follow_121726095202_1797519122.html&c=13945726928108047028&mkt=en-us)  
  <sub>Stock Traders Daily, 32h ago</sub>  
  TEVA was rejected at long-term resistance of $40.03 on Dec 3 and is moving toward support at $36.31. Mixed signals across timeframes. Dec 17 analysis.
- [Quality must be a daily discipline, not an inspection exercise: Nikhil Kumar Pushkarna, Sr Manager, Global Category, Direct Procurement – MG&S, Teva](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fd4d71405da63a1dbe60714132&url=https%3a%2f%2fwww.indianpharmapost.com%2finterviews%2fquality-must-be-a-daily-discipline-not-an-inspection-exercise-nikhil-kumar-pushkarna-sr-manager-global-category-direct-procurement-mgs-teva-94&c=13464409566428577896&mkt=en-us)  
  <sub>Indian Pharma Post, 23h ago</sub>  
  Strategic partner status is earned through consistent compliance and delivery, appropriate cost transparency, joint planning and a willingness to invest against credible demand ...
- [Biocodex Acquires Spasfon®, Vogalène®, and Vogalib® From Teva Santé](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2545fd4d71405da63a1dbe60714132&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2fbiocodex-acquires-spasfon-vogal-ne-160500110.html&c=14084627142918215415&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Biocodex, an independent French pharmaceutical company, announces an agreement to acquire the Spasfon®, Vogalène®, and Vogalib® brands in France from Teva Santé. The transaction, valued c. €100 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.22 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 39.26 (-0.1%), 50d 40.60 (-3.4%), 200d 35.77 (+9.7%); 50d above 200d
Momentum: RSI(14) 47.4 | MACD -0.536 vs signal -0.588 (histogram 0.052)
Returns: 1d -0.3% | 5d +5.3% | 1m -7.1% | 3m -2.1%
52-week range: 28.35 - 44.50 (now 67.3% of the way up)
Volatility: ATR(14) 1.27 (3.2% of price) | annualised 20d 27.9%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 45.76B
Valuation: trailing P/E 91.21 | forward P/E 12.55 | P/B 5.74 | PEG n/a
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
Price target: mean 50.54 (+28.9% vs last close), range 42.12 - 57.00
Recent rating changes:
  - 2026-11-12 Piper Sandler: main, Overweight -> Overweight
  - 2026-11-05 Leerink Partners: main, Outperform -> Outperform
  - 2026-11-04 TD Cowen: main, Buy -> Buy
  - 2026-11-04 HC Wainwright & Co.: main, Buy -> Buy
  - 2026-11-02 HC Wainwright & Co.: init, ? -> Buy
  - 2026-10-15 Barclays: main, Overweight -> Overweight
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

- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546000aab4d4ab6277cc68e9a2159&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares) stock price, chart, historical prices and key figures from Markets Insider.
- [Fund manager diary: Eric Burns](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546000aab4d4ab6277cc68e9a2159&url=https%3a%2f%2fportfolio-adviser.com%2ffund-manager-diary-eric-burns%2f&c=66238455123338495&mkt=en-us)  
  <sub>Portfolio Adviser, 13h ago</sub>  
  A week in the life of Eric Burns, lead manager of TM SDL UK Buffettology fund, week commencing 23 November ...
- [Tech Development At Toyota](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546000aab4d4ab6277cc68e9a2159&url=https%3a%2f%2fwww.miragenews.com%2ftech-development-at-toyota-1797437%2f&c=9523446486282030133&mkt=en-us)  
  <sub>Mirage News, 17h ago</sub>  
  On November 5, Toyota Motor Corporation (Toyota) announced its financial results for the second quarter of the fiscal year ending March 2027. In ...
- [Toyota Motor Corporation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546000aab4d4ab6277cc68e9a2159&url=https%3a%2f%2fwww.reuters.com%2fcompany%2ftoyota-motor-corporation%2f&c=11148445811504619487&mkt=en-us)  
  <sub>Reuters, 25h ago</sub>  
  A proposed US law banning Chinese vehicles promises to seal off American car factories and workers from the world’s most formidable auto-industry competition. Worldcategory· ago US House votes to ...
- [Toyota recalls 122,000 vehicles as owners await an engine fix](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546000aab4d4ab6277cc68e9a2159&url=https%3a%2f%2fwww.thestreet.com%2fautomotive%2ftoyota-recalls-122000-vehicles-as-owners-await-an-engine-fix&c=9822792192701688973&mkt=en-us)  
  <sub>TheStreet, 29h ago</sub>  
  The Japanese automaker has announced two engine-related recalls involving popular hybrid trucks and SUVs, leaving some customers waiting for a repair solution.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 204.60 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 210.49 (-2.8%), 50d 204.89 (-0.1%), 200d 194.54 (+5.2%); 50d above 200d
Momentum: RSI(14) 44.5 | MACD -0.464 vs signal 1.124 (histogram -1.588)
Returns: 1d +1.1% | 5d -2.3% | 1m -2.6% | 3m +6.3%
52-week range: 166.50 - 248.29 (now 46.6% of the way up)
Volatility: ATR(14) 3.88 (1.9% of price) | annualised 20d 24.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 240.06B
Valuation: trailing P/E 9.33 | forward P/E 12.97 | P/B 16.28 | PEG n/a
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
Price target: mean 238.08 (+16.4% vs last close), range 230.00 - 253.00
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

- [Exxon Mobil Holdings (XOM) Ascends But Remains Behind Market: Some Facts to Note](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254603587c4b8984e4ccc28145f562&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fexxon-mobil-holdings-xom-ascends-214504966.html&c=15892335714799387604&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  In the most recent trading session, Exxon Mobil Holdings (XOM) closed at $150.13, indicating a +2.2% shift from the previous trading day.
- [What Is Drawing Fresh Attention To ExxonMobil Holdings (XOM)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254603587c4b8984e4ccc28145f562&url=https%3a%2f%2ffinance.yahoo.com%2fenergy%2farticles%2fdrawing-fresh-attention-exxonmobil-holdings-160857202.html&c=5428360132349764454&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  ExxonMobil Holdings (XOM) just locked in a final investment decision for the Papua LNG project in Papua New Guinea, committing to a long lead liquefied natural gas development that targets a 2031 ...
- [Exxon Mobil Has Beaten the S&P 500 by More Than $1,000 Per $1,000 Invested Over Five Years, Even After Falling More Than 8% Since October](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254603587c4b8984e4ccc28145f562&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fexxon-mobil-has-beaten-the-sp-500-by-more-than-1000-per-1000-invested-over-five-years-even-after-falling-more-than-8-since-october%2f&c=13103772205598333531&mkt=en-us)  
  <sub>24/7 Wall St., 29h ago</sub>  
  Oil prices are sliding and Exxon has shed ground since October, yet one timeframe tells a very different story from the others. Before you judge the pullback, check which buyers are winning and which ...
- [Consensus ExxonMobil Holdings Corporation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254603587c4b8984e4ccc28145f562&url=https%3a%2f%2fwww.marketscreener.com%2fquote%2fstock%2fEXXONMOBIL-HOLDINGS-CORPO-4822%2fconsensus%2f&c=5009889830901200839&mkt=en-us)  
  <sub>MarketScreener, 8h ago</sub>  
  Dec. 11 ConocoPhillips, Exxon Mobil Among Energy Stocks Favored as Oil Momentum Cools, Morgan Stanley Says MT Dec. 11 Morgan Stanley Adjusts Price Target on Exxon Mobil to $182 From $187 MT Dec. 03 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 151.91 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 157.61 (-3.6%), 50d 167.16 (-9.1%), 200d 157.52 (-3.6%); 50d above 200d
Momentum: RSI(14) 37.3 | MACD -4.438 vs signal -3.624 (histogram -0.814)
Returns: 1d +1.2% | 5d -0.4% | 1m -5.4% | 3m -4.0%
52-week range: 116.54 - 187.25 (now 50.0% of the way up)
Volatility: ATR(14) 3.53 (2.3% of price) | annualised 20d 26.9%
Volume: 0.31x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 619.67B
Valuation: trailing P/E 15.63 | forward P/E 12.45 | P/B 2.33 | PEG n/a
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
Consensus: buy (mean 2.41 on a 1=strong buy to 5=strong sell scale, 23 analysts)
Ratings: 4 strong buy, 6 buy, 17 hold, 0 sell, 0 strong sell
Price target: mean 183.35 (+20.7% vs last close), range 162.00 - 213.00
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.25 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 26.31 (-0.2%), 50d 26.82 (-2.1%), 200d 27.45 (-4.3%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -0.197 vs signal -0.205 (histogram 0.008)
Returns: 1d +0.8% | 5d +0.7% | 1m +0.9% | 3m -8.5%
52-week range: 25.44 - 29.49 (now 20.1% of the way up)
Volatility: ATR(14) 0.22 (0.9% of price) | annualised 20d 10.4%
Volume: 0.08x the 20-day average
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
Three-year record: +9.8% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 724.64M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming DBA)

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DBC - Invesco DB Commodity Index Tracking Fund ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461f5fcd4affbff45f07ad7b501e&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fDBC%2fdividends%2fdividend-growth&c=12110796109242175452&mkt=en-us)  
  <sub>Seeking Alpha, 55h ago</sub>  
  Scan the QR code to download the mobile app.
- [商品指数ETF-PowerShares DB收涨2.03%，成交额1764.62万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461f5fcd4affbff45f07ad7b501e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepahy0652734.shtml&c=9055968818762782398&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，商品指数ETF-PowerShares DB（DBC）收涨2.03%，报29.19美元，成交额1764.62万美元，市值15.05亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.11 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 29.30 (-0.6%), 50d 31.12 (-6.5%), 200d 30.18 (-3.5%); 50d above 200d
Momentum: RSI(14) 41.2 | MACD -0.565 vs signal -0.621 (histogram 0.056)
Returns: 1d -0.3% | 5d +1.3% | 1m -1.3% | 3m -10.6%
52-week range: 22.36 - 34.10 (now 57.5% of the way up)
Volatility: ATR(14) 0.40 (1.4% of price) | annualised 20d 17.1%
Volume: 0.03x the 20-day average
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
Three-year record: +12.0% a year | beta to the market 1.09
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
US inventories, week ending 2026-12-11 (published the following Wednesday)
  Crude oil: 422.5 million barrels, -2.1 on the week (a draw), 40% percentile over 52 weeks
  Natural gas: 3,756.0 billion cubic feet, -55.0 on the week (a draw), 88% percentile over 52 weeks -- high for the time of year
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 111.40M | fund size: 3.24B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares JP Morgan USD emerging markets bond ETF declares monthly distribution of $0.4606](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461e9ea24bfaad83c3a566cbc284&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fishares-jp-morgan-usd-emerging-markets-bond-etf-declares-monthly-distribution-of-04606%2far-AA2jQR1z&c=287744257032069499&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 13h ago</sub>  
  Day SEC Yield of 6.76% as of Dec. 16. Payable Dec 23; for shareholders of record Dec 18; ex-div Dec 18. More on iShares JPMorgan USD Emerging Markets Bond ETF EMB: I Still Don't See A Bullish ...
- [iShares J.P. Morgan USD Emerging Markets Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461e9ea24bfaad83c3a566cbc284&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dEMB%3aNMQ%3aUSD&c=14444127834652429199&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the J.P. Morgan Emerging Markets Bond Index Global Diversified Core composed of U.S. dollar-denominated, emerging market bonds. The fund will ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.58 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 90.19 (-0.7%), 50d 91.00 (-1.6%), 200d 93.91 (-4.6%); 50d below 200d
Momentum: RSI(14) 36.8 | MACD -0.340 vs signal -0.351 (histogram 0.011)
Returns: 1d -0.5% | 5d -0.6% | 1m -1.3% | 3m -4.5%
52-week range: 89.58 - 97.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.39 (0.4% of price) | annualised 20d 6.5%
Volume: 0.02x the 20-day average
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
Share count change: 1 week: +0.2% (23.22M) over 7d | 1 month: -0.0% (-1.31M) over 30d | 3 months: -6.9% (-985.89M) over 90d
Shares outstanding: 149.25M | fund size: 13.37B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares iBoxx $ high yield corporate bond ETF declares monthly distribution of $0.4214](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461c32a546b98ef5b1f9fc990f8b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fishares-iboxx-high-yield-corporate-bond-etf-declares-monthly-distribution-of-0-4214%2far-AA2jRgu4&c=12761865816422659719&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 13h ago</sub>  
  Day SEC Yield of 7.68% as of Dec. 16. Payable Dec 23; for shareholders of record Dec 18; ex-div Dec 18. More on iShares iBoxx $ High Yield Corporate Bond ETF HYG Vs. HYGH: Hedging Works Here, Too ...
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461c32a546b98ef5b1f9fc990f8b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Interest Rate Hedged High Yield Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461c32a546b98ef5b1f9fc990f8b&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dHYGH%3aNYS&c=14268048453760237085&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.88 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 76.27 (-0.5%), 50d 76.77 (-1.2%), 200d 78.80 (-3.7%); 50d below 200d
Momentum: RSI(14) 36.2 | MACD -0.233 vs signal -0.241 (histogram 0.008)
Returns: 1d -0.5% | 5d -0.3% | 1m -1.0% | 3m -3.6%
52-week range: 75.88 - 81.18 (now 0.0% of the way up)
Volatility: ATR(14) 0.26 (0.3% of price) | annualised 20d 3.8%
Volume: 0.10x the 20-day average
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
Three-year record: +5.5% a year | beta to the market 0.58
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 195.60M | fund size: 14.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Buy The 10-Year U.S. Treasury Now, Thank Me Later](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254615d02549189ff6e0b35260d918&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978769-buy-10-year-us-treasury-now-thank-me-later&c=15162753076651541110&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  The bull case for 10-year US Treasuries: markets price two to three more hikes, while slowing growth raises the risk of a Fed panic cut in H2 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.89 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 91.34 (-0.5%), 50d 90.98 (-0.1%), 200d 92.97 (-2.2%); 50d below 200d
Momentum: RSI(14) 45.7 | MACD 0.127 vs signal 0.139 (histogram -0.012)
Returns: 1d -0.3% | 5d -0.9% | 1m +0.2% | 3m -0.3%
52-week range: 88.92 - 97.99 (now 21.7% of the way up)
Volatility: ATR(14) 0.47 (0.5% of price) | annualised 20d 7.5%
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
Three-year record: +2.2% a year | beta to the market 1.20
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 41.0% of open interest (6,305,549 contracts)
Change on the week: +0.5% of open interest
Crowding: 18% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 146.00M | fund size: 13.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Flow Focus | Big Tech Carried the Rally. Equal Weight and Small Caps Are the Next Test](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460a7fdf41fa92b7f1b42c822882&url=https%3a%2f%2fwww.moomoo.com%2fcommunity%2ffeed%2fflow-focus-big-tech-carried-the-rally-equal-weight-and-117806209826822&c=13464359961566671613&mkt=en-us)  
  <sub>Moomoo, 15h ago</sub>  
  NVIDIA (NVDA.US)$ jumped 11.8% on Thursday, helping lift the $NASDAQ 100 Index (.NDX.US)$ 4.4% and the $S&P 500 Index (.SPX.US)$ 3.2%. $VanEck Semiconductor ETF (SMH.US)$ gave back 2.1% after hours ...
- [Top 5 Drivers of Wednesday's Wall Street Lift for ASX Readers: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares Russell 2000 ETF (NYSEARCA:IWM), SPDR Dow Jones Industrial Average ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460a7fdf41fa92b7f1b42c822882&url=https%3a%2f%2fkalkine.com.au%2fnews%2fgeneral-news%2ftop-5-drivers-of-wednesdays-wall-street-lift-for-asx-readers-spdr-sp-500-etf-trust-nysearcaspy-ishares-russell-2000-etf-nysearcaiwm-spdr-dow-jones-industrial-average-etf-trust-nysearcadia-which-matters-most-right-now&c=710988126091223048&mkt=en-us)  
  <sub>kalkine, 20h ago</sub>  
  Top 5 Drivers of Wednesday's Wall Street Lift for ASX Readers: SPDR S&P 500 ETF Trust (NYSEARCA:SPY), iShares Russell 2000 ETF (NYSEARCA:IWM), SPDR Dow Jones Industrial Average ETF Trust (NYSEARCA:DIA ...
- [Twist Bioscience Joined the Russell 1000. Index Funds Sold More Than They Bought](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460a7fdf41fa92b7f1b42c822882&url=https%3a%2f%2fwww.ainvest.com%2fnews%2ftwist-bioscience-joined-the-russell-1000-index-funds-sold-more-than-they-bought-2612%2f&c=13856285493693145383&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  Twist Bioscience (NASDAQ: TWST) joined the Russell 1000 from the Russell 2000, a move that triggered net index-fund selling.
- [Direxion Daily Semiconductor Bull 3X Shares (NYSEARCA:SOXL): Chip Stocks Power a Leveraged Bounce](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460a7fdf41fa92b7f1b42c822882&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2ftop-3-funds-drawing-attention-which-of-direxion-daily-semiconductor-bull-3x-shares-nysearcasoxl-invesco-qqq-trust-nasdaqqqq-or-ishares-russell-2000-etf-nysearcaiwm-commands-the-most-interest&c=11207582098040120654&mkt=en-us)  
  <sub>kalkine, 20h ago</sub>  
  Which of Direxion Daily Semiconductor Bull 3X Shares (NYSEARCA:SOXL), Invesco QQQ Trust (NASDAQ:QQQ) or iShares Russell 2000 ETF (NYSEARCA:IWM) Commands the Most Interest?
- [Exclusive Analysis: Ninety One grows in Americas portfolios with emerging market equity and Latin American debt](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460a7fdf41fa92b7f1b42c822882&url=https%3a%2f%2fcitywire.com%2famericas%2fnews%2fexclusive-analysis-ninety-one-grows-in-americas-portfolios-with-emerging-market-equity-and-latin-american-debt%2fa2505865&c=3529435347736046711&mkt=en-us)  
  <sub>Citywire, 32h ago</sub>  
  Ninety One is one of the active managers that gained most ground in this year's IWM Awards, more than doubling its presence in model portfolios. Emerging markets are the reason.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 265.43 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 267.94 (-0.9%), 50d 273.06 (-2.8%), 200d 280.09 (-5.2%); 50d below 200d
Momentum: RSI(14) 45.5 | MACD -3.351 vs signal -2.825 (histogram -0.526)
Returns: 1d +0.2% | 5d +0.8% | 1m -1.7% | 3m -7.1%
52-week range: 239.61 - 305.09 (now 39.4% of the way up)
Volatility: ATR(14) 4.88 (1.8% of price) | annualised 20d 25.4%
Volume: 0.12x the 20-day average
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
Three-year record: +10.9% a year | beta to the market 1.28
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
Weighted price target: +12.4% above the current prices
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
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 5.1% of open interest (522,304 contracts)
Change on the week: +1.6% of open interest
Crowding: 92% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 74.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The year that AI tanked the corporate bond market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461b99194e50b851e0a971be00ab&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-year-that-ai-tanked-the-corporate-bond-market%2far-AA2jR6RG&c=14906970053033308305&mkt=en-us)  
  <sub>The Wall Street Journal on MSN, 12h ago</sub>  
  Analysts expect the torrent of AI bonds to intensify to over $400 billion next year, putting more pressure on big bond funds.
- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461b99194e50b851e0a971be00ab&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-lqd-investment-grade-12percent-target-income-etf-us0321083265&c=15589836093763450372&mkt=en-us)  
  <sub>Business Insider, 27h ago</sub>  
  Amplify LQD Investment Grade 12% Target Income ETF price chart Latest quote: 22.85-0.02 (-0.09%) No data available Try again later Snapshot Updated Dec 17, 2026 02:30:30 PM ET Historical Prices No ...
- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461b99194e50b851e0a971be00ab&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 14h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461b99194e50b851e0a971be00ab&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aASE&c=12206206231932164450&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares Interest Rate Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461b99194e50b851e0a971be00ab&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDH%3aASE&c=7341571321266390554&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [债券指数ETF-iShares iBoxx投资级公司债收跌0.19%，成交额38.76亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461b99194e50b851e0a971be00ab&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0750671.shtml&c=5420614450620760411&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收跌0.19%，报103.45美元，成交额38.76亿美元，市值345.32亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.05 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 103.58 (-0.5%), 50d 103.56 (-0.5%), 200d 106.44 (-3.2%); 50d below 200d
Momentum: RSI(14) 42.4 | MACD -0.019 vs signal -0.010 (histogram -0.009)
Returns: 1d -0.4% | 5d -0.7% | 1m -0.1% | 3m -1.9%
52-week range: 101.83 - 111.72 (now 12.3% of the way up)
Volatility: ATR(14) 0.49 (0.5% of price) | annualised 20d 5.8%
Volume: 0.07x the 20-day average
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
Three-year record: +2.3% a year | beta to the market 1.23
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 293.50M | fund size: 30.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is VOO still the best S&P 500 ETF? A breakdown of the top ETFs heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546058caf44d3bb1aef8ca10b9726&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-voo-still-the-best-s-p-500-etf-a-breakdown-of-the-top-etfs-heading-into-2027%2far-AA2jPtZZ&c=2320967117700364721&mkt=en-us)  
  <sub>The Motley Fool on MSN, 18h ago</sub>  
  VOO is still a fine core holding, but the fee gap between S&P 500 funds has nearly vanished. The bigger choice for 2027 is how the index is constructed.
- [Flow Focus | Big Tech Carried the Rally. Equal Weight and Small Caps Are the Next Test](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546058caf44d3bb1aef8ca10b9726&url=https%3a%2f%2fwww.moomoo.com%2fcommunity%2ffeed%2fflow-focus-big-tech-carried-the-rally-equal-weight-and-117806209826822&c=13464359961566671613&mkt=en-us)  
  <sub>Moomoo, 15h ago</sub>  
  NVIDIA (NVDA.US)$ jumped 11.8% on Thursday, helping lift the $NASDAQ 100 Index (.NDX.US)$ 4.4% and the $S&P 500 Index (.SPX.US)$ 3.2%. $VanEck Semiconductor ETF (SMH.US)$ gave back 2.1% after hours ...
- [Dow Jones Futures: Techs Fall On Micron Earnings After Nvidia-Led Rally; Palantir Among Five AI Buys](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546058caf44d3bb1aef8ca10b9726&url=https%3a%2f%2fwww.investors.com%2fmarket-trend%2fstock-market-today%2fdow-jones-futures-nasdaq-nvidia-palantir-micron-earnings%2f&c=8811661721211470869&mkt=en-us)  
  <sub>Investor's Business Daily, 25h ago</sub>  
  Dow Jones futures edged higher after hours, while S&P 500 futures and Nasdaq futures fell modestly. Micron sank late despite a beat-and-raise report, with Sandisk, Western Digital and other memory ...
- [Barron's writer Josh Schafer says buying the dip may not work this time](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546058caf44d3bb1aef8ca10b9726&url=https%3a%2f%2fwww.openingbelldailynews.com%2fp%2fjosh-schafer-barrons-buy-the-dip-nvidia-stock-picks-2027-full-signal&c=17290212659129434986&mkt=en-us)  
  <sub>openingbelldailynews.com, 26h ago</sub>  
  Phil Rosen talks to Barron's Josh Schafer on Full Signal about buying the dip, the sell rating on Nvidia, equal weight and stock picks for 2027.
- [Invesco S&P 500 Equal Weight ETF (RSP)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546058caf44d3bb1aef8ca10b9726&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fRSP%2fseasonality%2f&c=6947420566807144314&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [I Am Still Leery Of The Tech Sector](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546058caf44d3bb1aef8ca10b9726&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978971-i-am-still-leery-of-tech-sector&c=17424960587217227298&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Micron trades below 5x 2027 earnings yet looks close to fair value as growth slows; tech tops 40% of the S&P 500, and MAGS fell 1.8% in 2026.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 213.53 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 214.73 (-0.6%), 50d 216.20 (-1.2%), 200d 210.38 (+1.5%); 50d above 200d
Momentum: RSI(14) 47.4 | MACD -1.491 vs signal -0.951 (histogram -0.539)
Returns: 1d +0.5% | 5d +0.8% | 1m -0.9% | 3m +0.4%
52-week range: 188.07 - 223.33 (now 72.2% of the way up)
Volatility: ATR(14) 3.09 (1.4% of price) | annualised 20d 19.3%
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
Three-year record: +11.9% a year | beta to the market 0.75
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
Weighted price target: -2.2% above the current prices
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
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 6.3% of open interest (2,520,349 contracts)
Change on the week: +4.3% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 155.55M | fund size: 33.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Bitcoin’s 2027 Post-Quantum Reckoning: Developers, Treasury Companies and a $25 Billion Loss](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461382594522955ea24db47fd17a&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f501e610938ce4f6b&c=11708159968345285990&mkt=en-us)  
  <sub>finance.biggo, 10h ago</sub>  
  Bitcoin’s slide to roughly $40,800 in December 2026 is not another leverage-driven boom-bust. The selloff has exposed a harder problem: a crash ...
- [债券指数ETF-iShares Barclays 1-3年国收跌0.17%，成交额5.37亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461382594522955ea24db47fd17a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvzs3258454.shtml&c=11236494806694147995&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，债券指数ETF-iShares Barclays 1-3年国（SHY）收跌0.17%，报81.36美元，成交额5.37亿美元，市值266.13亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.10 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 81.38 (-0.3%), 50d 81.38 (-0.3%), 200d 81.85 (-0.9%); 50d below 200d
Momentum: RSI(14) 38.1 | MACD -0.018 vs signal -0.012 (histogram -0.006)
Returns: 1d -0.3% | 5d -0.4% | 1m -0.3% | 3m -0.2%
52-week range: 81.05 - 83.18 (now 2.2% of the way up)
Volatility: ATR(14) 0.14 (0.2% of price) | annualised 20d 2.7%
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
Three-year record: +3.6% a year | beta to the market 0.27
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 29.4% of open interest (3,995,991 contracts)
Change on the week: -1.1% of open interest
Crowding: 82% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 209.30M | fund size: 16.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares TIPS Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254619276241fcb5973e7ab348aa57&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2ftip&c=2757852324365612701&mkt=en-us)  
  <sub>Insider, 23h ago</sub>  
  Live iShares TIPS Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares iBonds 1-5 Year TIPS Ladder ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254619276241fcb5973e7ab348aa57&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-ibonds-1-5-year-tips-ladder-etf-us46438g5137&c=13214221100969213158&mkt=en-us)  
  <sub>Business Insider, 23h ago</sub>  
  iShares iBonds 1-5 Year TIPS Ladder ETF price chart Latest quote: 24.79-0.03 (-0.14%) No data available Try again later Snapshot Updated Dec 17, 2026 06:45:01 PM ET Historical Prices No data available ...
- [Amundi US TIPS UCITS ETF EUR Hedged Dist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254619276241fcb5973e7ab348aa57&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIPE%3aMIL%3aEUR&c=1967635344178531493&mkt=en-us)  
  <sub>FT Markets, 30h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [Amundi US TIPS UCITS ETF Dist](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254619276241fcb5973e7ab348aa57&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIPU%3aLSE%3aUSD&c=16255392730008745537&mkt=en-us)  
  <sub>Financial Times, 31h ago</sub>  
  The investment objective of the sub fund is to reflect the performance of the Barclays US Government Inflation-Linked Bond Index (the “Benchmark Index”) denominated in US Dollars, in order to offer an ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.22 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 104.88 (-0.6%), 50d 105.28 (-1.0%), 200d 107.89 (-3.4%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -0.185 vs signal -0.187 (histogram 0.002)
Returns: 1d -0.3% | 5d -0.6% | 1m -0.6% | 3m -1.4%
52-week range: 103.90 - 111.88 (now 4.0% of the way up)
Volatility: ATR(14) 0.38 (0.4% of price) | annualised 20d 6.3%
Volume: 0.02x the 20-day average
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
Three-year record: +2.6% a year | beta to the market 0.78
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 41.0% of open interest (6,305,549 contracts)
Change on the week: +0.5% of open interest
Crowding: 18% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 177.70M | fund size: 18.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Where are US bonds and interest rates heading in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254617b13b420fbd981bbe1750425c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fwhere-are-us-bonds-and-interest-rates-heading-in-2027%2far-AA2jO7Wt&c=12994282257174111830&mkt=en-us)  
  <sub>Barchart on MSN, 27h ago</sub>  
  The U.S. 30-year Treasury Bond futures fell 10.80% through Q3 2026. The long bond futures closed at 102-24 on September 30, 2026, and while they moved higher in December, they remain in a bearish long ...
- [Could a 10-Year Yield Close to 4.9% Be Dragging Down iShares 20+ Year Treasury Bond ETF (NASDAQ:TLT)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254617b13b420fbd981bbe1750425c&url=https%3a%2f%2fkalkine.com.au%2fnews%2feconomic-news%2fcould-a-10-year-yield-close-to-49-be-dragging-down-ishares-20-year-treasury-bond-etf-nasdaqtlt&c=11806167759468020826&mkt=en-us)  
  <sub>kalkine, 20h ago</sub>  
  25 basis point Fed increase on December 9 lifted the target band to 4.00% to 4.25%, and the median 4.6% projection for end-2027 points to two more moves.
- [Buy The 10-Year U.S. Treasury Now, Thank Me Later](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254617b13b420fbd981bbe1750425c&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978769-buy-10-year-us-treasury-now-thank-me-later&c=15162753076651541110&mkt=en-us)  
  <sub>Seeking Alpha, 25h ago</sub>  
  The bull case for 10-year US Treasuries: markets price two to three more hikes, while slowing growth raises the risk of a Fed panic cut in H2 2027.
- [债券20+美公债指数ETF-iShares Barcla开盘上涨0.04%，报80.29美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254617b13b420fbd981bbe1750425c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-18%2fdoc-inkeqqiz1137390.shtml&c=3274527067809612406&mkt=en-us)  
  <sub>新浪网, 14h ago</sub>  
  债券20+美公债指数ETF-iShares Barcla（TLT）周五美股开盘上涨0.04%，报80.29美元。债券20+美公债指数ETF-iShares Barcla当前市值约为506.84亿美元。 此前一个交易日，债券20+美公债指数ETF-iShares Barcla收盘 ...
- [债券20+美公债指数ETF-iShares Barcla收跌1.3%，成交额42.28亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254617b13b420fbd981bbe1750425c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvyw6184224.shtml&c=11627949304791083903&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，债券20+美公债指数ETF-iShares Barcla（TLT）收跌1.3%，报80.58美元，成交额42.28亿美元，市值508.54亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.25 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 81.11 (-1.1%), 50d 80.74 (-0.6%), 200d 83.35 (-3.7%); 50d below 200d
Momentum: RSI(14) 44.1 | MACD 0.125 vs signal 0.167 (histogram -0.042)
Returns: 1d -0.4% | 5d -1.9% | 1m +0.0% | 3m -1.9%
52-week range: 77.11 - 90.82 (now 22.9% of the way up)
Volatility: ATR(14) 0.76 (1.0% of price) | annualised 20d 13.3%
Volume: 0.10x the 20-day average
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
Three-year record: -2.2% a year | beta to the market 2.28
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
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 35.6% of open interest (2,494,159 contracts)
Change on the week: +0.4% of open interest
Crowding: 37% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.80B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [7 Ways to Profit From the Rising Dollar](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25465774ba4bb695f20de65f5cbba9&url=https%3a%2f%2fmoney.usnews.com%2finvesting%2farticles%2fhow-to-profit-from-rising-dollar&c=1057193577717756014&mkt=en-us)  
  <sub>U.S. News Money, 31h ago</sub>  
  In addition, there are several ways for investors to profit directly from the rising dollar. The Invesco DB US Dollar Index Bullish Fund ( UUP) invests in U.S. dollar index futures contracts and is ...
- [美元ETF-PowerShares DB收跌0.52%，成交额1.08亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25465774ba4bb695f20de65f5cbba9&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepaht1268889.shtml&c=12956268720545831978&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，美元ETF-PowerShares DB（UUP）收跌0.52%，报30.34美元，成交额1.08亿美元，市值5.96亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.44 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 30.01 (+1.5%), 50d 29.48 (+3.3%), 200d 28.38 (+7.3%); 50d above 200d
Momentum: RSI(14) 69.7 | MACD 0.274 vs signal 0.256 (histogram 0.019)
Returns: 1d +0.3% | 5d +0.9% | 1m +2.8% | 3m +6.9%
52-week range: 26.47 - 30.50 (now 98.6% of the way up)
Volatility: ATR(14) 0.14 (0.5% of price) | annualised 20d 6.8%
Volume: 0.06x the 20-day average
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
Three-year record: +6.4% a year | beta to the market -13.21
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
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 4.7% of open interest (52,999 contracts)
Change on the week: +11.8% of open interest
Crowding: 80% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.9% (-9.56M) over 7d | 1 month: -2.3% (-11.41M) over 30d | 3 months: +51.4% (164.54M) over 90d
Shares outstanding: 15.93M | fund size: 484.87M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The ECB Hiked and Its Real Rate Fell. Novo's New Drug Was Priced Below Its Old One.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460d07144340839ee22d6cbbdfe8&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-ecb-hiked-and-its-real-rate-fell-novos-new-drug-was-priced-below-its-old-one-2612%2f&c=16856168115476947996&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  The ECB raised its deposit rate 25 basis points to 2.75%, lifting its 2027 inflation forecast to 3.1% and leaving the real rate at minus 0.35%.
- [欧洲ETF-Vanguard MSCI收涨1.35%，成交额2.41亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25460d07144340839ee22d6cbbdfe8&url=https%3a%2f%2ffinance.sina.cn%2f2026-12-18%2fdetail-inkenvyv1350207.d.html%3fvt%3d4&c=10802294710247652845&mkt=en-us)  
  <sub>新浪财经, 16h ago</sub>  
  12月18日，欧洲ETF-Vanguard MSCI（VGK）收涨1.35%，报83.36美元，成交额2.41亿美元，市值288.33亿美元。行情数据• 开盘价：82.48美元• 最高价：83.39美元• 最低价：82.38美元• 成交量：289.73万股• ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 82.46 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 84.80 (-2.8%), 50d 86.39 (-4.6%), 200d 87.54 (-5.8%); 50d below 200d
Momentum: RSI(14) 36.1 | MACD -1.080 vs signal -0.782 (histogram -0.298)
Returns: 1d -1.1% | 5d -2.0% | 1m -4.0% | 3m -7.6%
52-week range: 79.18 - 93.19 (now 23.4% of the way up)
Volatility: ATR(14) 1.10 (1.3% of price) | annualised 20d 19.6%
Volume: 0.08x the 20-day average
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
Three-year record: +12.5% a year | beta to the market 0.85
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
Ratings by weight: buy 83.4% | hold 16.6% | sell 0.0% (mean 2.11 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.7% above the current prices
Holdings read: ASML.AS, ROP.SW, HSBA.L, NOVN.SW, SHEL.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 1.5% of open interest (584,781 contracts)
Change on the week: -2.6% of open interest
Crowding: 75% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 282.09M | fund size: 23.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [新兴市场ETF-Vanguard MSCI开盘下跌1.22%，报52.19美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461036004296a7731a4b27d0e5ef&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-18%2fdoc-inkeqqiz1136860.shtml&c=173755527023043809&mkt=en-us)  
  <sub>新浪财经, 14h ago</sub>  
  新兴市场ETF-Vanguard MSCI（VWO）周五美股开盘下跌1.22%，报52.19美元。新兴市场ETF-Vanguard MSCI当前市值约为1111.76亿美元。 此前一个交易日，新兴市场ETF-Vanguard MSCI收盘上涨2.47%，报53.83美元。过去5个交易日，新兴市场ETF-Vanguard MSCI累计上涨1.57%。年初至今，新兴市场ETF-Vanguard ...
- [新兴市场ETF-Vanguard MSCI收涨2.47%，成交额6.76亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25461036004296a7731a4b27d0e5ef&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvzs3253946.shtml&c=8567665888311010986&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，新兴市场ETF-Vanguard MSCI（VWO）收涨2.47%，报53.9美元，成交额6.76亿美元，市值1145.78亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.33 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 53.46 (-2.1%), 50d 55.40 (-5.5%), 200d 57.84 (-9.5%); 50d below 200d
Momentum: RSI(14) 42.2 | MACD -0.752 vs signal -0.760 (histogram 0.008)
Returns: 1d -2.9% | 5d -1.4% | 1m -2.7% | 3m -14.4%
52-week range: 50.62 - 61.44 (now 15.8% of the way up)
Volatility: ATR(14) 1.05 (2.0% of price) | annualised 20d 35.0%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Diversified Emerging Mkts
What it holds: P/E 4.68 | P/B 1.98 | P/S 1.51 | 3y earnings growth n/a
Yield: 2.2%
Three-year record: +11.7% a year | beta to the market 0.77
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.31 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +64.2% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 0.7% of open interest (1,289,611 contracts)
Change on the week: +0.4% of open interest
Crowding: 25% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 74.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b46dc04888aee95a7927585aa1&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fglobal-x-msci-argentina-etf-us37950e2596&c=11280950104682063543&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 72.20 +0.67 (+0.93%) No data available Try again later Snapshot Updated Dec 18, 2026 08:27:26 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.54 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 69.03 (+3.6%), 50d 75.64 (-5.4%), 200d 88.07 (-18.8%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -1.194 vs signal -2.005 (histogram 0.811)
Returns: 1d +0.0% | 5d +3.7% | 1m +3.4% | 3m -22.6%
52-week range: 64.56 - 102.94 (now 18.2% of the way up)
Volatility: ATR(14) 1.83 (2.6% of price) | annualised 20d 29.1%
Volume: 0.04x the 20-day average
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
Three-year record: +11.7% a year | beta to the market 0.13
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
Weighted price target: +59.7% above the current prices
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
Share count change: 1 week: -0.1% (-776.99K) over 7d | 1 month: -13.9% (-87.37M) over 30d | 3 months: -13.5% (-84.25M) over 90d
Shares outstanding: 7.55M | fund size: 539.85M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Israel's October 7 Inquiry Is the Easy Vote. The Budget Is the Hard One](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546870e7f4121aeab3386bdc92cdf&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fisraels-october-7-inquiry-is-the-easy-vote-the-budget-is-the-hard-one-2612%2f&c=15839510740825391502&mkt=en-us)  
  <sub>ainvest, 11h ago</sub>  
  Israel's cabinet ordered a state commission into the Oct. 7, 2023 Hamas attack, but the article argues the 2027 budget vote is decisive.
- [Bipartisan Law and Legal Risks Shape the Durability of TMC USA's Seabed Permits](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546870e7f4121aeab3386bdc92cdf&url=https%3a%2f%2fwww.briefs.co%2fnews%2fbipartisan-law-and-legal-risks-shape-the-durability-of-tmc-u%2f&c=10039285811191425733&mkt=en-us)  
  <sub>briefs, 21h ago</sub>  
  NOAA certified The Metals Company USA's USA-A application, moving it to EIS review; new law may make future permits harder to reverse.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 113.04 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 110.05 (+2.7%), 50d 113.47 (-0.4%), 200d 121.43 (-6.9%); 50d below 200d
Momentum: RSI(14) 52.8 | MACD -0.131 vs signal -0.613 (histogram 0.482)
Returns: 1d -0.2% | 5d +1.6% | 1m +4.5% | 3m -11.4%
52-week range: 101.51 - 137.69 (now 31.9% of the way up)
Volatility: ATR(14) 2.44 (2.2% of price) | annualised 20d 34.6%
Volume: 0.06x the 20-day average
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
Three-year record: +27.2% a year | beta to the market 0.90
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
Weighted price target: +21.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 288.25M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b27e644aeaa6ad926c23a61bd8&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-poland-etf-us46429b6065&c=14039527490846282493&mkt=en-us)  
  <sub>Business Insider, 54h ago</sub>  
  Copyright © 2026 Insider Inc. All rights reserved. Registration on or use of this site constitutes acceptance of our Terms of Service and Privacy Policy.
- [iShares MSCI Poland ETF (EPOL)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b27e644aeaa6ad926c23a61bd8&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEPOL%2fnews%2f&c=12159709946508865067&mkt=en-us)  
  <sub>Yahoo Finance, 38h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.12 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 40.48 (-3.4%), 50d 42.45 (-7.8%), 200d 41.08 (-4.8%); 50d above 200d
Momentum: RSI(14) 38.5 | MACD -1.058 vs signal -0.897 (histogram -0.161)
Returns: 1d -0.1% | 5d -0.9% | 1m -8.4% | 3m -14.4%
52-week range: 34.41 - 45.76 (now 41.5% of the way up)
Volatility: ATR(14) 0.81 (2.1% of price) | annualised 20d 36.7%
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
Three-year record: +25.2% a year | beta to the market 0.89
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
Ratings by weight: buy 84.7% | hold 15.3% | sell 0.0% (mean 2.16 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.4% above the current prices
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
Share count change: 1 week: +9.0% (107.97M) over 7d | 1 month: +42.7% (391.99M) over 30d | 3 months: +74.1% (557.88M) over 90d
Shares outstanding: 33.50M | fund size: 1.31B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Australia ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469b182b4a788550bab497db29ad&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-australia-etf-us4642861037&c=14460139732865322138&mkt=en-us)  
  <sub>Business Insider, 9h ago</sub>  
  Latest quote: 26.02-0.01 (-0.04%) No data available Try again later Snapshot Updated Dec 18, 2026 09:12:40 AM ET Historical Prices No data available Try again later ...
- [澳大利亚ETF-iShares MSCI收涨1.68%，成交额7842.8万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469b182b4a788550bab497db29ad&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepahy0656758.shtml&c=10527566903861025007&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，澳大利亚ETF-iShares MSCI（EWA）收涨1.68%，报26.03美元，成交额7842.8万美元，市值11.56亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.13 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 27.49 (-4.9%), 50d 28.40 (-8.0%), 200d 28.82 (-9.3%); 50d below 200d
Momentum: RSI(14) 32.2 | MACD -0.638 vs signal -0.420 (histogram -0.218)
Returns: 1d +0.4% | 5d -4.6% | 1m -5.9% | 3m -10.0%
52-week range: 25.60 - 30.43 (now 11.0% of the way up)
Volatility: ATR(14) 0.44 (1.7% of price) | annualised 20d 24.0%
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
Three-year record: +6.6% a year | beta to the market 0.96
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
Weighted price target: -3.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 63.60M | fund size: 1.66B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546992eac4daebf01b29cb8c3d8a6&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Business Insider, 33h ago</sub>  
  Latest quote: 55.86-0.21 (-0.37%) No data available Try again later Snapshot Updated Dec 18, 2026 07:03:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 56.22 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 57.19 (-1.7%), 50d 58.97 (-4.7%), 200d 58.67 (-4.2%); 50d above 200d
Momentum: RSI(14) 39.7 | MACD -0.781 vs signal -0.638 (histogram -0.143)
Returns: 1d +0.3% | 5d -1.4% | 1m -1.8% | 3m -7.0%
52-week range: 53.21 - 62.64 (now 31.9% of the way up)
Volatility: ATR(14) 0.83 (1.5% of price) | annualised 20d 20.6%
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
Three-year record: +18.0% a year | beta to the market 0.71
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
Weighted price target: +12.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 94.80M | fund size: 5.33B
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 48.68 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 50.26 (-3.2%), 50d 51.09 (-4.7%), 200d 51.20 (-4.9%); 50d below 200d
Momentum: RSI(14) 36.5 | MACD -0.730 vs signal -0.438 (histogram -0.291)
Returns: 1d +0.5% | 5d -2.7% | 1m -4.2% | 3m -6.0%
52-week range: 46.79 - 54.72 (now 23.8% of the way up)
Volatility: ATR(14) 0.74 (1.5% of price) | annualised 20d 23.7%
Volume: 0.12x the 20-day average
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
Three-year record: +10.8% a year | beta to the market 1.10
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.94 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 7.65M | fund size: 372.40M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [德国ETF-iShares MSCI收涨1.4%，成交额4722.94万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25468c58b948aa98e5a361bd2d6a24&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepahu6078772.shtml&c=7165261433822243313&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，德国ETF-iShares MSCI（EWG）收涨1.4%，报39.24美元，成交额4722.94万美元，市值18.84亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.31 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 39.96 (-1.6%), 50d 41.07 (-4.3%), 200d 41.80 (-5.9%); 50d below 200d
Momentum: RSI(14) 39.3 | MACD -0.606 vs signal -0.520 (histogram -0.086)
Returns: 1d +0.2% | 5d -0.2% | 1m -4.2% | 3m -7.7%
52-week range: 38.08 - 44.59 (now 19.0% of the way up)
Volatility: ATR(14) 0.55 (1.4% of price) | annualised 20d 20.1%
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
Three-year record: +12.0% a year | beta to the market 0.90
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
Weighted price target: +21.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 79.50M | fund size: 3.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Italy ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254692345e4c55997a6a6881d6687d&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fewi&c=10563642463261866545&mkt=en-us)  
  <sub>Barron's, 54h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [意大利ETF-iShares MSCI收涨1.87%，成交额1094.92万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254692345e4c55997a6a6881d6687d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepaiq3156475.shtml&c=11108005391099803472&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，意大利ETF-iShares MSCI（EWI）收涨1.87%，报53.48美元，成交额1094.92万美元，市值11.27亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 53.50 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 54.88 (-2.5%), 50d 55.96 (-4.4%), 200d 58.14 (-8.0%); 50d below 200d
Momentum: RSI(14) 39.8 | MACD -0.851 vs signal -0.643 (histogram -0.208)
Returns: 1d +0.0% | 5d -1.9% | 1m -4.3% | 3m -12.6%
52-week range: 50.70 - 63.35 (now 22.1% of the way up)
Volatility: ATR(14) 0.86 (1.6% of price) | annualised 20d 24.3%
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
Three-year record: +20.6% a year | beta to the market 0.89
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
Ratings by weight: buy 91.6% | hold 8.4% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +21.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 8.55M | fund size: 457.43M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254684961148d69b20267b2ffba7cf&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Bank of Japan Raises Interest Rates To Their Highest Level Since 1995 - Yen Still Weak?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254684961148d69b20267b2ffba7cf&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978967-bank-of-japan-raises-interest-rates-highest-level-since-1995-yen-still-weak&c=8013405911648890969&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  The Bank of Japan raised interest rates to 1.5%, the highest level since 1995, marking its third rate hike of 2026.
- [Asian markets mixed after BOJ hikes rate to 1.5%; U.S. futures dip on Micron outlook](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254684961148d69b20267b2ffba7cf&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684188-asian-markets-mixed-after-boj-hikes-rate-to-15-us-futures-dip-on-micron-outlook&c=3307322199296717558&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  Asian equities traded mixed on Friday following the Bank of Japan's rate hike and Japan's accelerating inflation print, while U.S. stock futures slipped after Micron Technology's disappointing revenue ...
- [Ueda Says Japan's Inflation Is Broad. The Yen Says Watch the Rate Gap.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254684961148d69b20267b2ffba7cf&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fueda-says-japans-inflation-is-broad-the-yen-says-watch-the-rate-gap-2612%2f&c=379178511977525176&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  The Bank of Japan raised its policy rate to 1.5%, the highest since 1995, but the yen's rally faded near 161.4 per dollar.
- [日本ETF-iShares MSCI收涨3.45%，成交额4.17亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254684961148d69b20267b2ffba7cf&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0753301.shtml&c=3738266975078655951&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，日本ETF-iShares MSCI（EWJ）收涨3.45%，报88.37美元，成交额4.17亿美元，市值223.36亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.29 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 88.25 (+0.0%), 50d 91.15 (-3.1%), 200d 91.87 (-3.9%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -1.062 vs signal -1.080 (histogram 0.019)
Returns: 1d -0.1% | 5d +1.2% | 1m +0.3% | 3m -9.9%
52-week range: 79.97 - 99.32 (now 43.0% of the way up)
Volatility: ATR(14) 1.55 (1.8% of price) | annualised 20d 30.9%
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
Three-year record: +14.0% a year | beta to the market 0.88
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
Weighted price target: +22.1% above the current prices
Holdings read: 8306.T, 7203.T, 6758.T, 6501.T, 6098.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 9.7% of open interest (20,909 contracts)
Change on the week: +15.4% of open interest
Crowding: 72% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 227.85M | fund size: 20.12B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25468ed108421da66ba0198dbcc656&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Insider, 13h ago</sub>  
  Live iShares MSCI Switzerland ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.94 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 62.58 (-2.6%), 50d 63.10 (-3.4%), 200d 61.91 (-1.6%); 50d above 200d
Momentum: RSI(14) 37.5 | MACD -0.738 vs signal -0.439 (histogram -0.300)
Returns: 1d +0.2% | 5d -1.0% | 1m -3.8% | 3m +0.2%
52-week range: 56.31 - 66.56 (now 45.1% of the way up)
Volatility: ATR(14) 0.71 (1.2% of price) | annualised 20d 16.8%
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
Three-year record: +11.0% a year | beta to the market 0.79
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
Weighted price target: +5.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 28.62M | fund size: 1.74B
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.79 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 60.43 (+0.6%), 50d 62.92 (-3.4%), 200d 65.00 (-6.5%); 50d below 200d
Momentum: RSI(14) 47.2 | MACD -0.857 vs signal -0.993 (histogram 0.137)
Returns: 1d -0.0% | 5d +1.7% | 1m -2.1% | 3m -10.4%
52-week range: 55.33 - 71.61 (now 33.5% of the way up)
Volatility: ATR(14) 1.01 (1.7% of price) | annualised 20d 29.0%
Volume: 0.03x the 20-day average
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
Three-year record: +13.2% a year | beta to the market 1.11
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
Weighted price target: +46.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 5.55M | fund size: 337.38M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [西班牙ETF-iShares MSCI收涨1.1%，成交额1116.3万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254695b4ad45f78109d6e00a05bab2&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepahy0649781.shtml&c=15069675392591477694&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，西班牙ETF-iShares MSCI（EWP）收涨1.1%，报54.08美元，成交额1116.3万美元，市值18.37亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.04 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 56.15 (-3.7%), 50d 57.33 (-5.7%), 200d 58.15 (-7.1%); 50d below 200d
Momentum: RSI(14) 34.2 | MACD -1.028 vs signal -0.725 (histogram -0.303)
Returns: 1d -0.1% | 5d -2.4% | 1m -6.1% | 3m -12.0%
52-week range: 51.63 - 63.23 (now 20.8% of the way up)
Volatility: ATR(14) 0.85 (1.6% of price) | annualised 20d 20.9%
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
Three-year record: +25.1% a year | beta to the market 0.80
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
Weighted price target: +15.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 37.35M | fund size: 2.02B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SPY, QQQ hold up amid tech rally, but this Asian market has come out on top](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a467824c6ab5bc3368469bdabd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fspy-qqq-hold-up-amid-tech-rally-but-this-asian-market-has-come-out-on-top%2far-AA2jQooh&c=17846073332907272604&mkt=en-us)  
  <sub>Stocktwits on MSN, 15h ago</sub>  
  U.S. Commerce Secretary Howard Lutnick testified before the Senate Banking Committee about Nvidia and defended CEO Jensen Huang. ・Taiwanese stocks were the best performers of the week, rebounding on ...
- [iShares MSCI Taiwan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a467824c6ab5bc3368469bdabd&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewt&c=16102284783825079396&mkt=en-us)  
  <sub>Insider, 31h ago</sub>  
  Live iShares MSCI Taiwan ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.06 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 84.35 (-7.5%), 50d 94.51 (-17.4%), 200d 96.21 (-18.9%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -4.669 vs signal -4.208 (histogram -0.460)
Returns: 1d -2.8% | 5d -5.3% | 1m -12.0% | 3m -32.5%
52-week range: 60.87 - 118.00 (now 30.1% of the way up)
Volatility: ATR(14) 4.60 (5.9% of price) | annualised 20d 106.2%
Volume: 0.15x the 20-day average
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
Three-year record: +22.8% a year | beta to the market 1.42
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 85.00M | fund size: 6.64B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [UK retail sales rebound in November as Black Friday boosts spending](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25468adaa14675a882c3fcca40eb0e&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684220-uk-retail-sales-rebound-in-november-as-black-friday-boosts-spending&c=8375724363711693998&mkt=en-us)  
  <sub>Seeking Alpha, 15h ago</sub>  
  UK retail sales volumes rose 0.3% M/M in November, following a revised 0.6% increase in October, versus expectations of a 0.3% decline.
- [英国ETF-iShares MSCI收涨1.22%，成交额4316.36万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25468adaa14675a882c3fcca40eb0e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvyw6202222.shtml&c=3643913415915257672&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，英国ETF-iShares MSCI（EWU）收涨1.22%，报44.78美元，成交额4316.36万美元，市值37.03亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 44.75 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 46.30 (-3.4%), 50d 47.00 (-4.8%), 200d 46.97 (-4.7%); 50d above 200d
Momentum: RSI(14) 36.3 | MACD -0.569 vs signal -0.296 (histogram -0.273)
Returns: 1d -0.1% | 5d -3.4% | 1m -2.9% | 3m -6.2%
52-week range: 43.13 - 49.39 (now 25.9% of the way up)
Volatility: ATR(14) 0.62 (1.4% of price) | annualised 20d 20.3%
Volume: 0.03x the 20-day average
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
Three-year record: +15.2% a year | beta to the market 0.68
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
Weighted price target: +21.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 67.80M | fund size: 3.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Mexico ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a8584f410294bafe3eddf19d01&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2feww&c=16494022228612693454&mkt=en-us)  
  <sub>Barron's, 54h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [iShares MSCI Mexico ETF (EWW)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a8584f410294bafe3eddf19d01&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWW%2flatest-news%2f&c=11875460064645588513&mkt=en-us)  
  <sub>Yahoo Finance, 48h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [墨西哥投资指数ETF-iShares MSCI收涨1.69%，成交额9647.42万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a8584f410294bafe3eddf19d01&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepaiq3153679.shtml&c=1257984530072499149&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，墨西哥投资指数ETF-iShares MSCI（EWW）收涨1.69%，报68.18美元，成交额9647.42万美元，市值13.7亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 67.81 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 71.41 (-5.0%), 50d 73.70 (-8.0%), 200d 75.34 (-10.0%); 50d below 200d
Momentum: RSI(14) 31.8 | MACD -1.746 vs signal -1.279 (histogram -0.467)
Returns: 1d -0.5% | 5d -3.5% | 1m -7.9% | 3m -8.0%
52-week range: 67.05 - 81.23 (now 5.4% of the way up)
Volatility: ATR(14) 1.37 (2.0% of price) | annualised 20d 22.0%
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
Three-year record: +3.9% a year | beta to the market 0.86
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.12 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 18.90M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a21fbf4a5ca5bed56c60647524&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Insider, 25h ago</sub>  
  Live iShares MSCI South Korea ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Korea's EV Tax Credit Is Real. The Discount Is Still a Maybe.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a21fbf4a5ca5bed56c60647524&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fkoreas-ev-tax-credit-is-real-the-discount-is-still-a-maybe-2612%2f&c=11117817664126046491&mkt=en-us)  
  <sub>ainvest, 11h ago</sub>  
  Korea has now put a production-linked tax credit into law for seven strategic sectors, with rates tunable by decree. That template can matter to battery, chip and robotics suppliers long after the EV ...
- [KOSPI escapes 'Black Friday' streak after 3 weeks as short-term supply-demand uncertainty remains key](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a21fbf4a5ca5bed56c60647524&url=https%3a%2f%2fwww.mt.co.kr%2fen%2fstock%2f2026%2f12%2f18%2f2026121816495121638&c=13249240949494468548&mkt=en-us)  
  <sub>Money Today, 19h ago</sub>  
  A screen displays closing stock prices at the dealing room of Hana Bank's headquarters in central Seoul on Friday. / News1 South Korea's stock market escaped its three-week run of ...
- [South Korea's KOSPI Nears End of Six-Month Correction; Samsung Electronics, SK Hynix Seen With 20% Rebound Potential, Target 6,000](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a21fbf4a5ca5bed56c60647524&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f1cd15b75-5c45-4844-b50f-a170c7cf0af1&c=10434276507986366928&mkt=en-us)  
  <sub>finance.biggo, 22h ago</sub>  
  Analysts say South Korea's KOSPI may be ending a roughly six-month slide and entering a rebound phase. Park Hyun-sang, a director at ...
- [韩国ETF-iShares MSCI收涨4.25%，成交额25.57亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a21fbf4a5ca5bed56c60647524&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvyv1352991.shtml&c=12752383265125605309&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，韩国ETF-iShares MSCI（EWY）收涨4.25%，报128.78美元，成交额25.57亿美元，市值190.59亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 124.45 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 138.12 (-9.9%), 50d 145.79 (-14.6%), 200d 164.58 (-24.4%); 50d below 200d
Momentum: RSI(14) 39.5 | MACD -5.083 vs signal -3.381 (histogram -1.702)
Returns: 1d -3.4% | 5d -12.6% | 1m -9.0% | 3m -34.2%
52-week range: 90.07 - 219.20 (now 26.6% of the way up)
Volatility: ATR(14) 7.08 (5.7% of price) | annualised 20d 89.9%
Volume: 0.15x the 20-day average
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
Three-year record: +33.1% a year | beta to the market 2.70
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 75.60M | fund size: 9.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Brazil’s Real Gains 1.7% as Dollar Slides](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a6b9814e1f86a6d255ec2826c4&url=https%3a%2f%2fwww.riotimesonline.com%2fbrazil-real-gains-dollar-slides-december-17-2026%2f&c=6807167816507385516&mkt=en-us)  
  <sub>The Rio Times, 31h ago</sub>  
  The dollar fell about 1.7% to R$5.68 on 17 December as the real rallied, even after Brazil’s central bank halved its 2027 growth forecast.
- [Cautela fiscal e recuo em NY e commodities jogam Ibovespa para baixo](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a6b9814e1f86a6d255ec2826c4&url=https%3a%2f%2feconomia.uol.com.br%2fnoticias%2festadao-conteudo%2f2026%2f12%2f18%2fcautela-fiscal-e-recuo-em-ny-e-commodities-jogam-ibovespa-para-baixo.htm&c=6140445675064789776&mkt=en-us)  
  <sub>UOL Economia, 8h ago</sub>  
  Após abrir na máxima 165.024,98 pontos (variação zero), o Ibovespa adotou uma série de mínimas, perdendo quase 1.300 pontos. Além da desvalorização no pré-mercado de ações de Nova York, o viés de baix ...
- [Cautela fiscal impacta Ibovespa em dia de perdas](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a6b9814e1f86a6d255ec2826c4&url=https%3a%2f%2fwww.tribunadoagreste.com.br%2fgeral%2f2026%2f12%2f18%2f1048500-cautela-fiscal-impacta-ibovespa-em-dia-de-perdas&c=10439483121247471614&mkt=en-us)  
  <sub>Tribuna do Agreste, 11h ago</sub>  
  No pregão anterior, o Ibovespa fechou com alta de 0,87%, aos 165.026,19 pontos, acumulando uma queda de 0,09% após uma desvalorização de 3% anteriormente. O minério de ferro registrou uma queda de ...
- [Ibovespa fecha em alta de quase 1% com blue chips e otimismo em NY; dólar recua 1,7% e vai a R$ 5,67](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a6b9814e1f86a6d255ec2826c4&url=https%3a%2f%2fwww.msn.com%2fpt-br%2fnoticias%2fnoticias%2fibovespa-reduz-ritmo-de-alta-apesar-de-humor-positivo-em-ny-d%25C3%25B3lar-cai-a-r-572%2far-AA2jKIRo&c=12306751201957834792&mkt=en-us)  
  <sub>Estadão on MSN, 32h ago</sub>  
  Relatório de Política Monetária, votação do Orçamento de 2027 e decisões sobre juros de dois bancos centrais europeus concentram as atenções dos investidoresd ...
- [巴西ETF-iShares MSCI收涨2.85%，成交额8.51亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a6b9814e1f86a6d255ec2826c4&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0762413.shtml&c=11964257013180740654&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，巴西ETF-iShares MSCI（EWZ）收涨2.85%，报29.6美元，成交额8.51亿美元，市值75.1亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [Ibovespa sobe com apetite ao risco no exterior; petróleo impulsiona Petrobras](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546a6b9814e1f86a6d255ec2826c4&url=https%3a%2f%2feconomia.uol.com.br%2fnoticias%2festadao-conteudo%2f2026%2f12%2f17%2fibovespa-sobe-com-apetite-ao-risco-no-exterior-petroleo-impulsiona-petrobras.htm&c=87107102768398418&mkt=en-us)  
  <sub>UOL Economia, 25h ago</sub>  
  A maior disposição dos investidores à tomada de risco no exterior deu fôlego ao Ibovespa nesta quinta-feira, 17, com a recuperação das ações de empresas ligadas à inteligência artificial (IA) impulsio ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.36 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 30.53 (-3.8%), 50d 33.77 (-13.1%), 200d 36.10 (-18.7%); 50d below 200d
Momentum: RSI(14) 38.8 | MACD -1.026 vs signal -1.027 (histogram 0.001)
Returns: 1d -0.8% | 5d -2.9% | 1m -2.4% | 3m -22.9%
52-week range: 28.54 - 43.54 (now 5.5% of the way up)
Volatility: ATR(14) 0.87 (3.0% of price) | annualised 20d 48.1%
Volume: 0.04x the 20-day average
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
Three-year record: +0.8% a year | beta to the market 0.76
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
Weighted price target: +36.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 5.89B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Africa ETF (EZA)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b0c4904e6b81ea21a51bf1a3bd&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEZA%2fnews%2f&c=9164443341393012271&mkt=en-us)  
  <sub>Yahoo Finance, 38h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.85 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 59.98 (-1.9%), 50d 62.56 (-5.9%), 200d 66.15 (-11.0%); 50d below 200d
Momentum: RSI(14) 41.6 | MACD -1.002 vs signal -0.926 (histogram -0.076)
Returns: 1d -0.7% | 5d -2.9% | 1m -1.2% | 3m -13.7%
52-week range: 56.26 - 81.60 (now 10.2% of the way up)
Volatility: ATR(14) 1.40 (2.4% of price) | annualised 20d 34.9%
Volume: 0.41x the 20-day average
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
Three-year record: +18.1% a year | beta to the market 1.15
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
Weighted price target: +32.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 464.91M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold bounces off two-week low on weaker dollar, short-covering](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254683b7e14a99b12afcfe94a57b18&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgold-bounces-off-two-week-low-on-weaker-dollar-short-covering%2far-AA2jOKLF&c=7200417750667538463&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures rebounded Thursday, with the dollar retreating from the previous session's 21-month high settlement, and likely aided by short-covering after the metal fell to a two-week low. The ...
- [What Does the VanEck Gold Miners ETF (ASX:GDX) Distribution Yield Mean for Income Holders?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254683b7e14a99b12afcfe94a57b18&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmining%2fwhat-does-the-vaneck-gold-miners-etf-asxgdx-distribution-yield-mean-for-income-holders&c=12549904595465867371&mkt=en-us)  
  <sub>kalkine, 24h ago</sub>  
  The VanEck Gold Miners ETF (ASX:GDX) is an exchange traded fund that invests in a basket of listed gold Mining companies from around the world. Units in ASX:GDX closed at A$103.94 in today's session, ...
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254683b7e14a99b12afcfe94a57b18&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.
- [VanEck Gold Miners ETF (GDX)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254683b7e14a99b12afcfe94a57b18&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fGDX%2fseasonality%2f&c=13186595136831654863&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [金矿指数ETF-Market Vectors 美交所收涨1.95%，成交额18.87亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254683b7e14a99b12afcfe94a57b18&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0752738.shtml&c=8448821896358243192&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，金矿指数ETF-Market Vectors 美交所（GDX）收涨1.95%，报77.26美元，成交额18.87亿美元，市值244.76亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [달러 '절하' 속...금값 · 은값 · 구릿값 '껑충', 엔화도 '절상'](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254683b7e14a99b12afcfe94a57b18&url=http%3a%2f%2fwww.choicenews.co.kr%2fnews%2farticleView.html%3fidxno%3d174134&c=4946239897620615155&mkt=en-us)  
  <sub>초이스경제, 15h ago</sub>  
  [초이스경제 김영미 기자] 17일(미국시간) 미국시장에서는 국제 유가가 크게 올랐지만 천연가스 가격은 추락하고 달러가치도 하락하면서 금값, 은값, 구릿값은 급등했다.미국 경제방송 CNBC에 따르면 이날 미국증시 마감 5분 전 기준(한국시각 18일 새벽 5시 55분 기준) 미국 상품시장에서 내년 2월물 국제 금값(GOLD)은 트로이온스당 3724.4 달러로 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.56 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 77.58 (-2.6%), 50d 80.98 (-6.7%), 200d 86.40 (-12.5%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD -1.120 vs signal -0.942 (histogram -0.177)
Returns: 1d -2.2% | 5d -4.2% | 1m +1.0% | 3m -20.0%
52-week range: 68.40 - 115.84 (now 15.1% of the way up)
Volatility: ATR(14) 3.08 (4.1% of price) | annualised 20d 55.3%
Volume: 0.09x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.65 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +25.8% above the current prices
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
Share count change: 1 week: +10.6% (2.34B) over 7d | 1 month: +7.2% (1.64B) over 30d | 3 months: -1.5% (-372.15M) over 90d
Shares outstanding: 323.88M | fund size: 24.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Cybersecurity, AI natives and vertical software could emerge as 2027 winners, says Wells Fargo — CRWD, PANW, ZS targets raised](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466e888047eabfb7397f18a78946&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fcybersecurity-ai-natives-and-vertical-software-could-emerge-as-2027-winners-says-wells-fargo-crwd-panw-zs-targets-raised%2far-AA2jRaW3&c=12692881109043017279&mkt=en-us)  
  <sub>Stocktwits on MSN, 10h ago</sub>  
  Wells Fargo's survey of 100 IT executives named Anthropic, Microsoft, CrowdStrike and Palo Alto Networks as the top expected net share gainers. ・Gartner expects worldwide AI software spending to rise ...
- [Oracle, ServiceNow and Snowflake Among Mizuho's Top Software Stock Picks for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466e888047eabfb7397f18a78946&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2farticles%2foracle-servicenow-snowflake-among-mizuhos-164353466.html&c=14250618855719766255&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Mizuho expects median revenue growth across its coverage of nearly 50 software companies to reach 18% to 19% this year, up four to five percentage points from 2025. Its current 2027 projection is ...
- [Michael Burry bet against Oracle. Larry Ellison just delivered a $1 billion revenue beat, but 2 red flags remain.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466e888047eabfb7397f18a78946&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fmichael-burry-bet-against-oracle-larry-ellison-just-delivered-a-1-billion-revenue-beat-but-2-red-flags-remain%2far-AA2jNyUk&c=15909080384901609265&mkt=en-us)  
  <sub>Barchart on MSN, 28h ago</sub>  
  In November 2025, Michael Burry called stretching the useful life of AI servers “one of the more common frauds of the modern era.” He named Oracle (ORCL) and said its earnings would be overstated by ...
- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466e888047eabfb7397f18a78946&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 23h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.97 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 98.50 (+5.6%), 50d 102.31 (+1.6%), 200d 95.99 (+8.3%); 50d above 200d
Momentum: RSI(14) 58.6 | MACD -0.252 vs signal -0.855 (histogram 0.603)
Returns: 1d +2.7% | 5d +7.1% | 1m +7.3% | 3m -2.9%
52-week range: 74.67 - 112.67 (now 77.1% of the way up)
Volatility: ATR(14) 3.11 (3.0% of price) | annualised 20d 37.4%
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
Three-year record: +6.8% a year | beta to the market 1.15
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
Weighted price target: +18.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Silver Rate Today In India: December 18, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fwww.forbes.com%2fadvisor%2fin%2finvesting%2fsilver%2fsilver-rate-today%2f&c=12277772936650074075&mkt=en-us)  
  <sub>Forbes, 13h ago</sub>  
  Silver has been a standard metal for trade globally like gold since the bronze age. Humans have refined silver much before they extracted iron from iron ore. It has still retained its intrinsic value ...
- [Indian investors are buying gold ETFs while US and Chinese markets see outflows: Should you be cautious in 2027 too?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2findian-investors-are-buying-gold-etfs-while-us-and-chinese-markets-see-outflows-should-you-be-cautious-in-2027-too%2far-AA2jQijv&c=7223648781071031817&mkt=en-us)  
  <sub>Mint on MSN, 13h ago</sub>  
  Indian gold ETFs attracted $1 billion in inflows in November, while the US and China recorded outflows of $1,191.9 million and $983.9 million, respectively. Here's what experts say about the ...
- [Gold ETF new rules: SEBI's revised framework to take effect from January 7, know what's changing](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fgold-etf-new-rules-sebis-revised-framework-to-take-effect-from-january-7-know-whats-changing%2far-AA2jP92r&c=4080816723235328505&mkt=en-us)  
  <sub>Newspoint on MSN, 20h ago</sub>  
  Gold ETF New Rules: Investors putting their money into Gold Exchange Traded Funds (ETFs) are set to witness an important regulatory change in the new year. The Securities and Exchange Board of India ...
- [Mirae Asset MF launches Nifty NBFC ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fcafemutual.com%2fnews%2findustry%2f39605-mirae-asset-mf-launches-nifty-nbfc-etf&c=3599867661541854155&mkt=en-us)  
  <sub>Cafemutual, 23h ago</sub>  
  Mirae Asset Mutual Fund has launched Mirae Asset Nifty NBFC ETF, an open-ended scheme tracking the Nifty NBFC TRI. The scheme aims to provide exposure to listed non-banking financial companies (NBFCs) ...
- [VanEck India Growth Leaders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-india-growth-leaders-etf-us92189f7675&c=10902000175910048850&mkt=en-us)  
  <sub>Business Insider, 27h ago</sub>  
  Latest quote: 48.42 +0.34 (+0.72%) No data available Try again later Snapshot Updated Dec 17, 2026 02:21:03 PM ET Historical Prices No data available Try again later ...
- [iShares MSCI India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-india-etf-us46429b5984&c=11751009680191422517&mkt=en-us)  
  <sub>Insider, 18h ago</sub>  
  Live iShares MSCI India ETF price, chart, historical prices and fund holdings from Markets Insider.
- [KOSPI Composite Index](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469f957745918c79be4b585c01f7&url=https%3a%2f%2fwww.indiainfoline.com%2fmarkets%2fglobal-indices%2fkospi-composite-index&c=1117314379697595373&mkt=en-us)  
  <sub>IndiaInfoline, 10h ago</sub>  
  Checkout the real-time performance of KOSPI Composite Index. Look at the technical chart and data to make wise decision, at India Infoline ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.83 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 52.91 (-0.2%), 50d 50.50 (+4.6%), 200d 49.13 (+7.5%); 50d above 200d
Momentum: RSI(14) 56.6 | MACD 0.617 vs signal 0.788 (histogram -0.171)
Returns: 1d -0.3% | 5d -0.9% | 1m +2.7% | 3m +8.9%
52-week range: 45.42 - 54.56 (now 81.1% of the way up)
Volatility: ATR(14) 0.52 (1.0% of price) | annualised 20d 14.7%
Volume: 0.33x the 20-day average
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
Three-year record: +3.3% a year | beta to the market 0.45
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
Weighted price target: +15.7% above the current prices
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
Share count change: 1 week: +0.5% (39.84M) over 7d | 1 month: +26.6% (1.60B) over 30d | 3 months: +1.7% (126.32M) over 90d
Shares outstanding: 144.05M | fund size: 7.61B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [ITA Airways promo codes, coupons, and deals for December 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546727749425bafdc7f053a88f606&url=https%3a%2f%2fwww.usatoday.com%2fdeals%2fita-airways&c=3433505390676177068&mkt=en-us)  
  <sub>USA Today, 22h ago</sub>  
  Our team of savvy editors independently handpicks all recommendations. If you make a purchase through our links, we may earn a commission. Deals and coupons were accurate at the time of publication ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.94 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 71.33 (+0.9%), 50d 70.37 (+2.2%), 200d 74.92 (-4.0%); 50d below 200d
Momentum: RSI(14) 52.1 | MACD 0.393 vs signal 0.524 (histogram -0.131)
Returns: 1d +0.6% | 5d -1.9% | 1m +3.7% | 3m -0.1%
52-week range: 66.17 - 84.41 (now 31.6% of the way up)
Volatility: ATR(14) 1.54 (2.1% of price) | annualised 20d 27.7%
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
Three-year record: +19.9% a year | beta to the market 0.99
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.72 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.6% above the current prices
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
Share count change: 1 week: +5.5% (629.37M) over 7d | 1 month: -5.0% (-625.04M) over 30d | 3 months: +163.4% (7.44B) over 90d
Shares outstanding: 166.76M | fund size: 12.00B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XTN: Optimistic EPS Forecasts Make This Transportation ETF Too Risky](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467328a24db6825c4d3a0fafe6d8&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978855-xtn-optimistic-eps-forecasts-make-this-transportation-etf-too-risky&c=18306060612689474334&mkt=en-us)  
  <sub>Seeking Alpha, 24h ago</sub>  
  XTN's cargo and airline overweights increase exposure to freight competition and unpredictable jet fuel costs.
- [Why UPS Risks Could Look Smaller Inside 3 ETFs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467328a24db6825c4d3a0fafe6d8&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwhy-ups-risks-could-look-180857354.html&c=3996728882253783858&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  Owning United Parcel Service directly means your money rises and falls with the company’s own issues. Simply Wall St flags that its 6.09% dividend is not well covered by earnings and that it carries a ...
- [iShares U.S. Transportation ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467328a24db6825c4d3a0fafe6d8&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-transportation-average-etf-us4642871929&c=5213877591395758126&mkt=en-us)  
  <sub>Business Insider, 12h ago</sub>  
  Latest quote: 77.56 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 18, 2026 05:20:01 AM ET Historical Prices No data available Try again later ...
- [运输指数ETF-iShares收涨1.61%，成交额7139.18万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467328a24db6825c4d3a0fafe6d8&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepahy0649342.shtml&c=10094143787436929497&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，运输指数ETF-iShares（IYT）收涨1.61%，报77.56美元，成交额7139.18万美元，市值18.85亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.00 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 80.62 (-3.2%), 50d 81.28 (-4.0%), 200d 82.02 (-4.9%); 50d below 200d
Momentum: RSI(14) 40.9 | MACD -1.225 vs signal -0.694 (histogram -0.530)
Returns: 1d +0.6% | 5d -2.3% | 1m -5.9% | 3m -2.3%
52-week range: 72.18 - 90.01 (now 32.6% of the way up)
Volatility: ATR(14) 1.63 (2.1% of price) | annualised 20d 25.4%
Volume: 0.01x the 20-day average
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
Three-year record: +6.1% a year | beta to the market 1.13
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
Weighted price target: +28.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 2.80M | fund size: 218.40M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [US bank stocks endure worst rout in decades as pitfalls multiply](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546621c9c4d2eba811df80f172c5b&url=https%3a%2f%2fwww.reuters.com%2fbusiness%2ffinance%2fus-bank-stocks-endure-worst-rout-decades-pitfalls-multiply-2026-12-17%2f&c=3071111821445294554&mkt=en-us)  
  <sub>Reuters, 30h ago</sub>  
  US bank stocks just suffered through their longest losing streak in at least two decades, vexed by nagging questions about cybersecurity, economic growth and the viability of the AI trade.
- [区域银行指数ETF-SPDR KBW收涨1.3%，成交额18.51亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546621c9c4d2eba811df80f172c5b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0773002.shtml&c=1496923225565234327&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，区域银行指数ETF-SPDR KBW（KRE）收涨1.3%，报61.33美元，成交额18.51亿美元，市值31.34亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.67 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 65.82 (-6.3%), 50d 69.25 (-11.0%), 200d 70.78 (-12.9%); 50d below 200d
Momentum: RSI(14) 26.7 | MACD -2.612 vs signal -2.152 (histogram -0.460)
Returns: 1d +0.6% | 5d -1.4% | 1m -12.5% | 3m -14.3%
52-week range: 60.24 - 77.93 (now 8.1% of the way up)
Volatility: ATR(14) 1.35 (2.2% of price) | annualised 20d 18.9%
Volume: 0.05x the 20-day average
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
Three-year record: +7.4% a year | beta to the market 0.90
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
Ratings by weight: buy 67.1% | hold 32.9% | sell 0.0% (mean 2.07 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +36.1% above the current prices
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
Share count change: 1 week: +7.5% (284.94M) over 7d | 1 month: +19.5% (666.91M) over 30d | 3 months: +20.3% (689.66M) over 90d
Shares outstanding: 66.29M | fund size: 4.09B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Arqaam Capital Upgrades Sabic Agri-Nutrients to Buy Rating, Lifts PT](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546ab2a344f59ae3d72641c1d40ba&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2farqaam-capital-upgrades-sabic-agri-nutrients-to-buy-rating-lifts-pt-ce7850d2d88af425&c=2636010430831245316&mkt=en-us)  
  <sub>MarketScreener, 9h ago</sub>  
  SABIC Agri-Nutrients Company SJSC is a Saudi Arabia-based company, engaged in the manufacturing of fertilizers. The Company operates in two segments: Petrochemicals and Agri-Nutri ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 34.02 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 34.95 (-2.7%), 50d 35.03 (-2.9%), 200d 37.36 (-8.9%); 50d below 200d
Momentum: RSI(14) 36.1 | MACD -0.367 vs signal -0.189 (histogram -0.178)
Returns: 1d +0.3% | 5d -3.3% | 1m -4.4% | 3m -8.4%
52-week range: 33.48 - 40.63 (now 7.6% of the way up)
Volatility: ATR(14) 0.35 (1.0% of price) | annualised 20d 15.3%
Volume: 0.04x the 20-day average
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
Weighted price target: +20.2% above the current prices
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
Share count change: 1 week: +5.1% (27.45M) over 7d | 1 month: +6.7% (35.44M) over 30d | 3 months: -2.5% (-14.62M) over 90d
Shares outstanding: 16.60M | fund size: 564.83M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI China ETF (MCHI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469d1c4d4d0cbe70011667f6887a&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fMCHI%2fseasonality%2f&c=8850008774580383959&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [中国ETF-iShares MSCI收涨0.83%，成交额8226.37万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25469d1c4d4d0cbe70011667f6887a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0766013.shtml&c=7047850382276426740&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，中国ETF-iShares MSCI（MCHI）收涨0.83%，报46.26美元，成交额8226.37万美元，市值52.83亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.11 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 46.87 (-1.6%), 50d 48.86 (-5.6%), 200d 53.53 (-13.9%); 50d below 200d
Momentum: RSI(14) 38.3 | MACD -0.783 vs signal -0.799 (histogram 0.015)
Returns: 1d -0.3% | 5d -2.8% | 1m -3.5% | 3m -14.6%
52-week range: 45.88 - 64.26 (now 1.3% of the way up)
Volatility: ATR(14) 0.65 (1.4% of price) | annualised 20d 21.9%
Volume: 0.05x the 20-day average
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
Three-year record: +6.8% a year | beta to the market 0.51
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
Weighted price target: +69.1% above the current prices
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
Share count change: 1 week: +2.5% (129.95M) over 7d | 1 month: +5.0% (257.17M) over 30d | 3 months: -2.4% (-135.64M) over 90d
Shares outstanding: 117.56M | fund size: 5.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [CHPY: Built To Catch The Semiconductor Recovery](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466c4a6846fea71e147e50d4e5d9&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978862-chpy-built-to-catch-the-semiconductor-recovery&c=8042530393639982114&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  The bull case for YieldMax Semiconductor Portfolio Option Income ETF: chip demand stays strong and its trailing yield exceeds 57%.
- [Have $10K to invest but anxious about AI stocks? Experts say you should look into the corners of the market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466c4a6846fea71e147e50d4e5d9&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2fhave-10k-to-invest-but-anxious-about-ai-stocks-experts-say-you-should-look-into-the-corners-of-the-market%2far-AA2jREdL&c=13568451491862947450&mkt=en-us)  
  <sub>Moneywise on MSN, 10h ago</sub>  
  Investors worried about an AI bubble may find better value elsewhere. Three pros see opportunities in precious metals, high-yielding bonds and overlooked chip stocks.
- [Tom Lee Says Wall Street’s Buyer Strike Is ‘Largely Over’ As Chip Stocks Post Best 2-Day Rally In 24 Years — Warns Against Playing Defense](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466c4a6846fea71e147e50d4e5d9&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2ftom-lee-buyer-strike-largely-over-chip-stocks-rally-warns-playing-defense%2fcNddI8bRaPc&c=13284494039433902496&mkt=en-us)  
  <sub>Stocktwits, 20h ago</sub>  
  Memory stocks gained 31% since Nov. 20, more than six times the Magnificent Seven’s 5% gain, according to Lee.
- [VanEck Semiconductor ETF (SMH)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466c4a6846fea71e147e50d4e5d9&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSMH%2fseasonality%2f&c=1162556414781899623&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 462.26 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 437.05 (+5.8%), 50d 487.57 (-5.2%), 200d 528.10 (-12.5%); 50d below 200d
Momentum: RSI(14) 52.0 | MACD -12.064 vs signal -18.574 (histogram 6.509)
Returns: 1d -1.3% | 5d +8.3% | 1m +0.6% | 3m -22.4%
52-week range: 347.25 - 668.91 (now 35.8% of the way up)
Volatility: ATR(14) 23.62 (5.1% of price) | annualised 20d 93.0%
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
Three-year record: +36.0% a year | beta to the market 2.32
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
Weighted price target: +51.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 11.67M | fund size: 5.39B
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.60 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 28.91 (-4.5%), 50d 30.60 (-9.8%), 200d 37.20 (-25.8%); 50d below 200d
Momentum: RSI(14) 34.4 | MACD -0.943 vs signal -0.868 (histogram -0.075)
Returns: 1d -0.2% | 5d -4.6% | 1m -11.4% | 3m -26.7%
52-week range: 27.06 - 43.74 (now 3.3% of the way up)
Volatility: ATR(14) 0.56 (2.0% of price) | annualised 20d 30.3%
Volume: 0.05x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.58 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +36.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 15.65M | fund size: 432.02M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 5 headline(s), none naming TUR)

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467ec5674cbdb07952b42a8070fe&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-real-estate-index-fund-etf-shares-us9229085538&c=9598478002496943441&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 95.51-0.40 (-0.42%) No data available Try again later Snapshot Updated Dec 18, 2026 07:07:01 AM ET Historical Prices No data available Try again later ...
- [Tax Loss Buying Opportunities Part 3: VICI Properties](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467ec5674cbdb07952b42a8070fe&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978066-tax-loss-buying-opportunities-part-3-vici-properties&c=9755561358658428643&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  VICI Properties offers a tax-loss-buying opportunity in largely irreplaceable Las Vegas real estate, with a 7.64% yield.
- [W. P. Carey: 3 Years After The Dividend Cut](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467ec5674cbdb07952b42a8070fe&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978072-wp-carey-3-years-after-the-dividend-cut&c=12740649410106884984&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  W. P. Carey has outperformed since cutting its dividend. Could the rebound for this REIT still be in the early stages?
- [不动产信托指数ETF-Vanguard收涨1.13%，成交额3.99亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467ec5674cbdb07952b42a8070fe&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0750087.shtml&c=8040068721323674786&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，不动产信托指数ETF-Vanguard（VNQ）收涨1.13%，报95.91美元，成交额3.99亿美元，市值388.34亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 96.13 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 95.24 (+0.9%), 50d 94.41 (+1.8%), 200d 95.07 (+1.1%); 50d below 200d
Momentum: RSI(14) 55.9 | MACD 0.212 vs signal 0.249 (histogram -0.037)
Returns: 1d +0.2% | 5d +1.3% | 1m +1.0% | 3m +2.5%
52-week range: 87.00 - 100.95 (now 65.4% of the way up)
Volatility: ATR(14) 1.31 (1.4% of price) | annualised 20d 13.1%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>What this fund holds</b> — score n/a</summary>

```text
Fund type: Real Estate
What it holds: P/E 28.94 | P/B 2.42 | P/S 4.88 | 3y earnings growth n/a
Yield: 3.6%
Three-year record: +6.5% a year | beta to the market 0.78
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.56 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +11.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 370.18M | fund size: 35.59B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Could a $10,000 investment in biotech stocks make you a millionaire? Here's what history says.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254666b85c4dd1ae6ae0d35263f71d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fcould-a-10-000-investment-in-biotech-stocks-make-you-a-millionaire-here-s-what-history-says%2far-AA2jQu5B&c=11951221937069664217&mkt=en-us)  
  <sub>The Motley Fool on MSN, 14h ago</sub>  
  Biotechs have a reputation for sometimes skyrocketing in value -- and frequently crashing.
- [Biotech-Aktien: 10.000 Euro investieren, Millionär werden ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254666b85c4dd1ae6ae0d35263f71d&url=https%3a%2f%2fwww.sharedeals.de%2fbiotech-aktien-10-000-euro-investieren-millionaer-werden%2f&c=7461479059555054902&mkt=en-us)  
  <sub>sharedeals.de, 14h ago</sub>  
  Biotechnologie gehört zu den spannendsten Wachstumssektoren an den internationalen Aktienmärkten. Bahnbrechende medizinische Innovationen, neue Gentherapien und erfolgreiche Medikamentenzulassungen kö ...
- [First Trust的FBT费率0.55%，在同类里算贵吗？](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254666b85c4dd1ae6ae0d35263f71d&url=https%3a%2f%2fcj.sina.com.cn%2farticles%2fview%2f9110257132%2f21f037dec07201znz3&c=13766138532916465881&mkt=en-us)  
  <sub>cj, 15h ago</sub>  
  先给个直接的判断：First Trust的FBT费率0.55%，放在美国生物科技ETF里不算最便宜的那一档，但也远谈不上贵，属于中等偏上的水平，具体值不值要看你买它的核心诉求是什么。 先看同类的横向对比。根据ETF Database截至2026年12月的统计，美国生物科技板块里，费率最低的产品是BBP，费率0.34%；规模较大的IBB费率0.44%；流动性较好的XBI费率0.35%。这么一比，FB ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.78 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 157.62 (+0.7%), 50d 153.88 (+3.2%), 200d 146.56 (+8.3%); 50d above 200d
Momentum: RSI(14) 53.6 | MACD 1.237 vs signal 1.459 (histogram -0.222)
Returns: 1d -1.1% | 5d +1.6% | 1m +9.5% | 3m +0.3%
52-week range: 118.78 - 169.55 (now 78.8% of the way up)
Volatility: ATR(14) 4.20 (2.6% of price) | annualised 20d 37.7%
Volume: 0.08x the 20-day average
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
Three-year record: +22.5% a year | beta to the market 0.87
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
Weighted price target: -1.6% above the current prices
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
Share count change: 1 week: +2.5% (265.85M) over 7d | 1 month: -7.3% (-867.63M) over 30d | 3 months: -6.2% (-733.78M) over 90d
Shares outstanding: 69.37M | fund size: 11.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254680361d4d0e8d0c3b977c6c92bd&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fxhb-stock&c=6905098400152254466&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live State Street SPDR S&P Homebuilders ETF stock price, chart, historical prices and key figures from Markets Insider.
- [Odds Of A Housing Bust In 2027 Are Increasing Rapidly](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254680361d4d0e8d0c3b977c6c92bd&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978794-odds-of-a-housing-bust-in-2027-are-increasing-rapidly&c=4400072786585879753&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Lennar guides to an 11% FY2027 gross margin and 70,000 deliveries; sellers outnumbered buyers by nearly 73% in November.
- [Housing Starts Fall 7% In November, Lower Than Expected](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254680361d4d0e8d0c3b977c6c92bd&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978850-housing-starts-fall-7-percent-in-november-lower-than-expected&c=4951543485437427164&mkt=en-us)  
  <sub>Seeking Alpha, 20h ago</sub>  
  Housing starts fell 7.1% in November to an annual rate of 1.191 million, coming in below the 1.260 million forecast.
- [房屋建筑商指数ETF-SPDR收涨0.54%，成交额1.81亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254680361d4d0e8d0c3b977c6c92bd&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkepaht1250816.shtml&c=9985274000860621475&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，房屋建筑商指数ETF-SPDR（XHB）收涨0.54%，报96.02美元，成交额1.81亿美元，市值15.46亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.98 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 100.39 (-4.4%), 50d 99.80 (-3.8%), 200d 102.85 (-6.7%); 50d below 200d
Momentum: RSI(14) 39.9 | MACD -1.184 vs signal -0.372 (histogram -0.811)
Returns: 1d -0.0% | 5d -4.6% | 1m -4.7% | 3m -1.0%
52-week range: 92.84 - 121.36 (now 11.0% of the way up)
Volatility: ATR(14) 2.50 (2.6% of price) | annualised 20d 28.4%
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
Three-year record: +1.1% a year | beta to the market 1.24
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
Weighted price target: +8.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +8.6% (122.74M) over 7d | 1 month: +0.3% (4.06M) over 30d | 3 months: +17.7% (233.81M) over 90d
Shares outstanding: 16.19M | fund size: 1.55B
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 48.47 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 50.39 (-3.8%), 50d 51.09 (-5.1%), 200d 51.02 (-5.0%); 50d above 200d
Momentum: RSI(14) 37.8 | MACD -0.783 vs signal -0.444 (histogram -0.339)
Returns: 1d -0.0% | 5d -2.8% | 1m -4.0% | 3m -2.5%
52-week range: 45.17 - 53.90 (now 37.7% of the way up)
Volatility: ATR(14) 0.97 (2.0% of price) | annualised 20d 27.1%
Volume: 0.10x the 20-day average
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
Three-year record: +6.0% a year | beta to the market 0.72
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
Weighted price target: +16.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 7 headline(s), none naming XLB)

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Communication Services Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466a0a2b45f9a537c47f25071f98&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-communication-services-select-sector-spdr-etf-us81369y8527&c=14034705741925362224&mkt=en-us)  
  <sub>Business Insider, 14h ago</sub>  
  State Street Communication Services Select Sector SPDR ETF price chart Latest quote: 111.12 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 18, 2026 08:26:11 AM ET Historical ...
- [How is Skydance’s stock performance compared to other communication services stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466a0a2b45f9a537c47f25071f98&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-skydance-s-stock-performance-compared-to-other-communication-services-stocks%2far-AA2jNQ7P&c=10917366745399710686&mkt=en-us)  
  <sub>Barchart on MSN, 30h ago</sub>  
  New York-based Skydance Corporation (SKYD) operates as a media and entertainment company. With a market cap of $38.5 billion, the company produces feature films, animation, media and video games, ...
- [These 10 communication services stocks have outperformed in 2026, led by Anterix](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466a0a2b45f9a537c47f25071f98&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4684344-these-10-communication-services-stocks-have-outperformed-in-2026-led-by-anterix&c=5103988578670456897&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  Anterix leads communication services stocks with a 400.32% year-to-date gain in 2026, ahead of Iridium at 178.83% and AMC at 133.97%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 112.02 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 108.53 (+3.2%), 50d 107.37 (+4.3%), 200d 111.30 (+0.6%); 50d below 200d
Momentum: RSI(14) 59.1 | MACD 1.040 vs signal 0.850 (histogram 0.190)
Returns: 1d +0.8% | 5d +0.9% | 1m +6.1% | 3m -2.4%
52-week range: 99.90 - 120.08 (now 60.1% of the way up)
Volatility: ATR(14) 2.31 (2.1% of price) | annualised 20d 25.8%
Volume: 0.05x the 20-day average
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
Three-year record: +16.6% a year | beta to the market 0.80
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
Weighted price target: +24.8% above the current prices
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
Share count change: 1 week: +2.3% (530.58M) over 7d | 1 month: +3.0% (673.31M) over 30d | 3 months: +4.2% (929.81M) over 90d
Shares outstanding: 206.83M | fund size: 23.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLE Trailed Exxon Over 20 Years, But Beat SLB](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254659112b485fa9a247e720942daf&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxle-trailed-exxon-over-20-153529332.html&c=1319311775759100883&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  In 20 years XLE returned 238%. Measured in Exxon, its biggest stock, it lost 10%. Measured in SLB, it gained 251%. The fund isn't the safer one. In its three worst falls, Exxon lost less each time.
- [Crude oil futures climb another 3% as Middle East shipping attacks threaten energy flows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254659112b485fa9a247e720942daf&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fcrude-oil-futures-climb-another-3-as-middle-east-shipping-attacks-threaten-energy-flows%2far-AA2jNrLF&c=1422611298484234772&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 31h ago</sub>  
  Crude oil futures rose sharply for the second straight session on Thursday as escalating attacks on merchant shipping in the Middle East threaten energy flows from the region. Iran struck at least ...
- [State Street Energy Select Sector SPDR ETF (XLE)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254659112b485fa9a247e720942daf&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLE%2fseasonality%2f&c=5448832387876734995&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [Crude oil caps biggest two-day gain in three months as Iran ramps up attacks on shipping](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254659112b485fa9a247e720942daf&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fcrude-oil-caps-biggest-two-day-gain-in-three-months-as-iran-ramps-up-attacks-on-shipping%2far-AA2jP5sL&c=16929920932872237434&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 22h ago</sub>  
  Crude oil futures surged 4% on Thursday, posting the biggest two-day percentage gain in more than three months, as escalating Iranian attacks on shipping in the Persian Gulf threaten flows out of the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.39 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 60.86 (-2.4%), 50d 63.81 (-6.9%), 200d 60.29 (-1.5%); 50d above 200d
Momentum: RSI(14) 41.4 | MACD -1.370 vs signal -1.110 (histogram -0.260)
Returns: 1d +1.2% | 5d +1.0% | 1m -3.1% | 3m -4.9%
52-week range: 44.13 - 70.02 (now 58.9% of the way up)
Volatility: ATR(14) 1.31 (2.2% of price) | annualised 20d 25.8%
Volume: 0.11x the 20-day average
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
Three-year record: +14.2% a year | beta to the market -0.04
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
US inventories, week ending 2026-12-11 (published the following Wednesday)
  Crude oil: 422.5 million barrels, -2.1 on the week (a draw), 40% percentile over 52 weeks
  Petrol: 226.3 million barrels, +3.1 on the week (a build), 65% percentile over 52 weeks
  Diesel: 113.3 million barrels, +0.6 on the week (a build), 69% percentile over 52 weeks
  Natural gas: 3,756.0 billion cubic feet, -55.0 on the week (a draw), 88% percentile over 52 weeks -- high for the time of year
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.10 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +20.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 11.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLF's Six Banks Could Cost $191,000 Per $1 Million](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466068d946ef8439d479a07f4812&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxlfs-six-banks-could-cost-133846363.html&c=18227480036839484054&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  JPMorgan, just ahead of Berkshire Hathaway. Take each stock's worst fall and ask what a repeat would cost. JPMorgan fell 73% from March 2000 to October 2002. It is $104,600 of each $1 million, so a ...
- [Wall Street is pricing in nearly 45% recession risk, far above economists’ 26% forecast, JPMorgan says — here's what bank stocks signal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466068d946ef8439d479a07f4812&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwall-street-is-pricing-in-nearly-45-recession-risk-far-above-economists-26-forecast-jpmorgan-says-here-s-what-bank-stocks-signal%2far-AA2jRvRB&c=12259903760310863043&mkt=en-us)  
  <sub>Benzinga on MSN, 9h ago</sub>  
  JPMorgan Chase & Co. (NYSE:JPM) analysts say battered cyclical stocks, banks and base metals indicate investors are already preparing for a potential U.S. recession. Analysts led by Nikolaos ...
- [JPMorgan Estimates 40-45% Recession Risk, Higher Than Blue Chip Survey Forecast](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466068d946ef8439d479a07f4812&url=https%3a%2f%2fwww.kucoin.com%2fnews%2fflash%2fjpmorgan-estimates-40-45-recession-risk-higher-than-blue-chip-survey-forecast&c=6985708325377604540&mkt=en-us)  
  <sub>kucoin, 17h ago</sub>  
  JPMorgan estimates that U.S. equities and base metals imply a recession probability of about 40% to 45%. The latest Blue Chip Survey consensus puts the probabil ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 54.56 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 55.51 (-1.7%), 50d 56.17 (-2.9%), 200d 54.34 (+0.4%); 50d above 200d
Momentum: RSI(14) 43.5 | MACD -0.748 vs signal -0.522 (histogram -0.226)
Returns: 1d +0.6% | 5d +0.5% | 1m -3.3% | 3m -2.4%
52-week range: 47.81 - 59.20 (now 59.3% of the way up)
Volatility: ATR(14) 0.90 (1.7% of price) | annualised 20d 19.4%
Volume: 0.06x the 20-day average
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
Three-year record: +14.2% a year | beta to the market 0.57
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
Weighted price target: +11.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 48.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How is Veralto’s stock performance compared to other industrial stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546708f3c49fc87bc77886ce46e85&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-veralto-s-stock-performance-compared-to-other-industrial-stocks%2far-AA2jQXEC&c=9720889371770395179&mkt=en-us)  
  <sub>Barchart on MSN, 12h ago</sub>  
  Waltham, Massachusetts-based Veralto Corporation (VLTO), with a market capitalization of approximately $27.9 billion, is a global technology company focused on providing essential solutions for water ...
- [Sterling Infrastructure climbs 8% amid broad market rally](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546708f3c49fc87bc77886ce46e85&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683894-sterling-infrastructure-climbs-8-percent-amid-broad-market-rally&c=11327373894262375212&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Sterling Infrastructure shares gain more than 8% to $324.47 amid a broad rally; SPY rises more than 2%, QQQ more than 3% and XLI almost 2%.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 164.65 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 164.89 (-0.1%), 50d 166.41 (-1.1%), 200d 172.38 (-4.5%); 50d below 200d
Momentum: RSI(14) 49.0 | MACD -1.128 vs signal -0.799 (histogram -0.330)
Returns: 1d +0.6% | 5d +0.7% | 1m -0.0% | 3m -3.1%
52-week range: 154.53 - 186.51 (now 31.6% of the way up)
Volatility: ATR(14) 3.17 (1.9% of price) | annualised 20d 29.0%
Volume: 0.07x the 20-day average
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
Three-year record: +13.9% a year | beta to the market 0.97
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
Weighted price target: +23.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 22.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [All 11 stock market sectors rallied. So why are seven of them still cooling off?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2finvestinglive.com%2fstocks%2fall-11-stock-market-sectors-rallied-so-why-are-seven-of-them-still-cooling-off%2f&c=13222211498060762989&mkt=en-us)  
  <sub>investinglive, 16h ago</sub>  
  Technology stocks are heating up as semiconductor ETFs attract billions. But beneath the US stock market rally, seven sectors are showing signs of weakness.
- [Tech sector on track for biggest two-day gain since April 2025](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683952-tech-sector-on-track-for-biggest-two-day-gain-since-april-2025&c=3157363860004445053&mkt=en-us)  
  <sub>Seeking Alpha, 30h ago</sub>  
  Technology Select Sector SPDR Fund (XLK) gains 7.1% in two days, its strongest advance since April 2025, as semiconductor shares drive a rebound.
- [Teledyne Technologies stock: Is TDY underperforming the technology sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fteledyne-technologies-stock-is-tdy-underperforming-the-technology-sector%2far-AA2jRQQE&c=3728945564852074910&mkt=en-us)  
  <sub>Barchart on MSN, 12h ago</sub>  
  Thousand Oaks, California-based Teledyne Technologies Incorporated (TDY), with a market capitalization of approximately $29.7 billion, is a global technology company specializing in precision sensors, ...
- [The Nasdaq Is Back in the Green for 2026, but Tech Stocks Are Still 22% Off Their High](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fthe-nasdaq-is-back-in-the-green-for-2026-but-tech-stocks-are-still-22-off-their-high%2f&c=17745530728800076561&mkt=en-us)  
  <sub>24/7 Wall St., 27h ago</sub>  
  A blockbuster Apple and Micron deal lit up chip stocks, yet it skips the one product driving the memory shortage. With Micron earnings due next, one price level will show whether the selloff is fading ...
- [Tyler Technologies Stock: Is TYL Underperforming the Technology Sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftyler-technologies-stock-tyl-underperforming-163125577.html&c=11695157543415365108&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Although Tyler Technologies has lagged behind the technology sector over the past year, Wall Street analysts maintain a strongly optimistic outlook on its prospects.
- [State Street Technology Select Sector SPDR ETF (XLK)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLK%2fseasonality%2f&c=7245594228584087693&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [Flow Focus | Big Tech Carried the Rally. Equal Weight and Small Caps Are the Next Test](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25466806ea4e699360639245913b8f&url=https%3a%2f%2fwww.moomoo.com%2fcommunity%2ffeed%2fflow-focus-big-tech-carried-the-rally-equal-weight-and-117806209826822&c=13464359961566671613&mkt=en-us)  
  <sub>Moomoo, 15h ago</sub>  
  NVIDIA (NVDA.US)$ jumped 11.8% on Thursday, helping lift the $NASDAQ 100 Index (.NDX.US)$ 4.4% and the $S&P 500 Index (.SPX.US)$ 3.2%. $VanEck Semiconductor ETF (SMH.US)$ gave back 2.1% after hours ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 165.43 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 159.22 (+3.9%), 50d 171.29 (-3.4%), 200d 173.13 (-4.4%); 50d below 200d
Momentum: RSI(14) 52.6 | MACD -2.881 vs signal -4.250 (histogram 1.369)
Returns: 1d -0.0% | 5d +6.0% | 1m +1.0% | 3m -15.1%
52-week range: 127.50 - 202.00 (now 50.9% of the way up)
Volatility: ATR(14) 5.48 (3.3% of price) | annualised 20d 57.4%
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
Three-year record: +18.5% a year | beta to the market 1.64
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
Weighted price target: +34.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 92d
Shares outstanding: 272.06M | fund size: 45.01B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLY Vs. Staples: 40% Ahead Over 10 Years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254678c0f840e8a4d3b905b17568cb&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxly-vs-staples-40-ahead-134055076.html&c=17296609419327003832&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Before Jun 24, 2002, XLY held "cyclical and transportation" companies, so those years are out. From that date, XLY is 55% ahead. But from the worst start, January 2005, ten years of XLY lost 15% ...
- [Procter & Gamble: The Safe-Haven Trade Has Run Ahead Of Earnings](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254678c0f840e8a4d3b905b17568cb&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978760-procter-and-gamble-the-safe-haven-trade-has-run-ahead-of-earnings&c=7929201403625452416&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  Procter & Gamble's 18.3% rise since September 30 appears to have priced in volume recovery; its 23.8x CY27 P/E exceeds the peer median by 33.1%.
- [S&P 500 Sector Outlook 2027: Stay Defensive In Staples And Health Care, Sell Energy](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254678c0f840e8a4d3b905b17568cb&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978926-s-and-p-500-outlook-2027-stay-defensive-in-staples-and-health-care-sell-energy&c=14496931800826578193&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  S&P 500 sectors face recession fears, with all but Staples and Health Care below 200-day averages; falling oil and steadier AI capex could ease risks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.31 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 90.57 (-2.5%), 50d 89.57 (-1.4%), 200d 85.25 (+3.6%); 50d above 200d
Momentum: RSI(14) 41.0 | MACD -0.456 vs signal 0.091 (histogram -0.548)
Returns: 1d +0.3% | 5d -1.1% | 1m -3.1% | 3m +7.8%
52-week range: 76.62 - 92.68 (now 72.8% of the way up)
Volatility: ATR(14) 1.34 (1.5% of price) | annualised 20d 14.1%
Volume: 0.06x the 20-day average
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
Three-year record: +10.1% a year | beta to the market 0.35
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.83 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +10.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLU: The Good And The Bad Of An AI Unwind](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467aab904a9e8646bbe19cfa757f&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4978858-xlu-the-good-and-the-bad-of-an-ai-unwind&c=6701465274023612223&mkt=en-us)  
  <sub>Seeking Alpha, 19h ago</sub>  
  XLU may only have a dividend yield of 2.89% but is still rate-sensitive (that's also partly due to the heavy debt loads of many utility companies). So the drop in yields due to the AI unwind has ...
- [How is CMS Energy’s stock performance compared to other utility stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467aab904a9e8646bbe19cfa757f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-cms-energy-s-stock-performance-compared-to-other-utility-stocks%2far-AA2jQNEz&c=8929238000478452493&mkt=en-us)  
  <sub>Barchart on MSN, 12h ago</sub>  
  CMS Energy Corporation (CMS), headquartered in Jackson, Michigan, is an energy company primarily operating through Consumers Energy, the state’s largest electric and natural gas utility. With a market ...
- [Grandma’s “Safe” Utility Stocks Became AI Rocket Ships. Now They’re Falling Like Them, Too](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467aab904a9e8646bbe19cfa757f&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f17%2fgrandmas-safe-utility-stocks-became-ai-rocket-ships-now-theyre-falling-like-them-too%2f&c=7111357173467803555&mkt=en-us)  
  <sub>24/7 Wall St., 27h ago</sub>  
  Retirees filed Vistra and Constellation under "safe" utilities, then watched them trade like tech stocks. A closer look at one $100,000 stake shows how a defensive label can hide a risk that hits ...
- [State Street Utilities Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b25467aab904a9e8646bbe19cfa757f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-utilities-select-sector-spdr-etf-us81369y8865&c=2952486274783004614&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live State Street Utilities Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 42.75 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 43.28 (-1.2%), 50d 43.03 (-0.7%), 200d 44.07 (-3.0%); 50d below 200d
Momentum: RSI(14) 46.6 | MACD -0.228 vs signal -0.051 (histogram -0.176)
Returns: 1d +0.1% | 5d +2.2% | 1m -1.8% | 3m +5.1%
52-week range: 39.25 - 47.73 (now 41.3% of the way up)
Volatility: ATR(14) 0.63 (1.5% of price) | annualised 20d 17.0%
Volume: 0.08x the 20-day average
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
Three-year record: +12.8% a year | beta to the market 0.31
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
Weighted price target: +14.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 6.98B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Lilly Made Nearly Half Of XLV's Gain Since 2021](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254664be9343cbb5396a27d07c202d&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2flilly-made-nearly-half-xlvs-132106688.html&c=3235689317070788732&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  XLV is a fund that holds the 59 health care companies in the S&P 500: drug makers, insurers, labs, makers of medical devices. At the end of 2021, $40,900 of each $1 million in it was Lilly. That stake ...
- [Healthcare on Sale: Why XLV Deserves a Look](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254664be9343cbb5396a27d07c202d&url=https%3a%2f%2fwww.barrons.com%2finvestor-circle%2fcommunity%2fhealthcare-on-sale-why-xlv-deserves-a-look-178&c=2484235343779885623&mkt=en-us)  
  <sub>Barron's, 30h ago</sub>  
  The 10% pullback in the State Street Health Care Select Sector SPDR ETF creates a potentially attractive entry point for investors seeking defensive ...
- [XHS Vs. XLV: Large Caps Is The Better Way To Own Healthcare In 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254664be9343cbb5396a27d07c202d&url=https%3a%2f%2fseekingalpha.com%2fmp%2f1454-etf-portfolio-mechanics%2farticles%2f6373506-xhs-vs-xlv-large-caps-is-the-better-way-to-own-healthcare-in-2027&c=2221233807172730999&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  Last month I shared some thoughts around why capital is rotating into the healthcare sector and said that the best risk-adjusted returns will probably ...
- [State Street Health Care Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254664be9343cbb5396a27d07c202d&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-health-care-select-sector-spdr-etf-us81369y2090&c=932635043513092811&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live State Street Health Care Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 176.31 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 181.16 (-2.7%), 50d 181.36 (-2.8%), 200d 163.17 (+8.1%); 50d above 200d
Momentum: RSI(14) 39.7 | MACD -1.337 vs signal -0.425 (histogram -0.912)
Returns: 1d -0.8% | 5d -1.8% | 1m -2.7% | 3m +4.3%
52-week range: 142.84 - 189.66 (now 71.5% of the way up)
Volatility: ATR(14) 3.06 (1.7% of price) | annualised 20d 19.3%
Volume: 0.06x the 20-day average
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
Three-year record: +11.4% a year | beta to the market 0.39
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
Weighted price target: +18.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 197.42M | fund size: 34.81B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLY Vs. Staples: 40% Ahead Over 10 Years](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254675c7994855a6521360ffbf26c4&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxly-vs-staples-40-ahead-134055076.html&c=17296609419327003832&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Before Jun 24, 2002, XLY held "cyclical and transportation" companies, so those years are out. From that date, XLY is 55% ahead. But from the worst start, January 2005, ten years of XLY lost 15% ...
- [How is Avery Dennison's stock performance compared to other consumer discretionary stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254675c7994855a6521360ffbf26c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-avery-dennison-s-stock-performance-compared-to-other-consumer-discretionary-stocks%2far-AA2jRrS5&c=1389342152561707141&mkt=en-us)  
  <sub>Barchart on MSN, 12h ago</sub>  
  Mentor, Ohio-based Avery Dennison Corporation (AVY) operates as a materials science and digital identification solutions company in North America and internationally. The company has a market cap of ...
- [How Is Deckers Outdoor Stock Performance Compared to Other Consumer Discretionary Stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254675c7994855a6521360ffbf26c4&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fdeckers-outdoor-stock-performance-compared-070947385.html&c=15733250150693090947&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  Deckers Outdoor stock has lagged behind other consumer discretionary stocks over the past year, and analysts are cautious about its prospects.
- [DraftKings ranks lowest in worst Momentum Grade stocks in mid-cap consumer discretionary sector](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b254675c7994855a6521360ffbf26c4&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4683988-draftkings-ranks-lowest-in-worst-momentum-grade-stocks-in-mid-cap-consumer-discretionary&c=9103593179656146141&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  DraftKings leads the weakest mid-cap consumer discretionary stocks, down over 53% year to date with a D Momentum Grade; three peers also score D.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 116.15 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 117.16 (-0.9%), 50d 116.70 (-0.5%), 200d 115.42 (+0.6%); 50d above 200d
Momentum: RSI(14) 48.3 | MACD -0.685 vs signal -0.257 (histogram -0.428)
Returns: 1d +0.7% | 5d +0.8% | 1m -2.6% | 3m +3.5%
52-week range: 105.66 - 124.52 (now 55.6% of the way up)
Volatility: ATR(14) 2.21 (1.9% of price) | annualised 20d 24.9%
Volume: 0.07x the 20-day average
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
Three-year record: +9.0% a year | beta to the market 0.97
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
Weighted price target: +15.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 120.25M | fund size: 13.97B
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.84 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 10.78 (+0.5%), 50d 11.25 (-3.7%), 200d 10.48 (+3.4%); 50d above 200d
Momentum: RSI(14) 49.0 | MACD -0.124 vs signal -0.149 (histogram 0.024)
Returns: 1d +0.4% | 5d +2.1% | 1m -0.2% | 3m -2.6%
52-week range: 9.02 - 12.47 (now 52.8% of the way up)
Volatility: ATR(14) 0.19 (1.7% of price) | annualised 20d 26.2%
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
Cost of holding this fund instead of sugar itself: -8.5% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -2.6%, commodity +2.7%, gap -5.4% | 6 months: fund +18.0%, commodity +34.5%, gap -16.6% | 12 months: fund +13.2%, commodity +21.7%, gap -8.5%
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
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 11.5% of open interest (1,128,880 contracts)
Change on the week: -0.8% of open interest
Crowding: 72% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +1.1% (435.76K) over 7d | 1 month: -31.2% (-18.15M) over 30d | 3 months: -27.7% (-15.33M) over 90d
Shares outstanding: 3.70M | fund size: 40.11M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.76 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 17.10 (-2.0%), 50d 17.39 (-3.6%), 200d 18.12 (-7.5%); 50d below 200d
Momentum: RSI(14) 38.1 | MACD -0.203 vs signal -0.172 (histogram -0.031)
Returns: 1d +0.2% | 5d -0.7% | 1m -0.7% | 3m -17.3%
52-week range: 16.47 - 20.29 (now 7.6% of the way up)
Volatility: ATR(14) 0.22 (1.3% of price) | annualised 20d 14.5%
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
Cost of holding this fund instead of corn itself: -5.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -17.3%, commodity -18.7%, gap +1.4% | 6 months: fund -0.1%, commodity +7.3%, gap -7.4% | 12 months: fund -5.4%, commodity +0.2%, gap -5.6%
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
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 8.1% of open interest (1,844,332 contracts)
Change on the week: -1.8% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +3.7% (4.89M) over 7d | 1 month: +30.4% (31.74M) over 30d | 3 months: -1.8% (-2.47M) over 90d
Shares outstanding: 8.12M | fund size: 136.01M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming CORN)

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Copper price forecast for 2027: Can the metals market's fading AI trade rally?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546bb4bbb4787b849da8fd7c540ba&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fmarkets%2fcopper-price-forecast-for-2027-can-the-metals-markets-fading-ai-trade-rally%2far-AA2jRPAh&c=10459879456165208075&mkt=en-us)  
  <sub>CNBC on MSN, 8h ago</sub>  
  Copper has been the metals market's artificial intelligence boom trade. The good times are over, and may not return in 2027, price forecasters say.
- [Copper Set for Weekly Gain as AI Trade Drives Profit-Taking](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546bb4bbb4787b849da8fd7c540ba&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fcopper-set-for-weekly-gain-as-ai-trade-drives-profit-taking-2612%2f&c=14020215649853471941&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Copper is set for a weekly gain after an AI-led sentiment rebound, with LME three-month up 3.2% to $12,010 a tonne Thursday.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.37 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 32.85 (-1.5%), 50d 36.22 (-10.6%), 200d 37.62 (-14.0%); 50d below 200d
Momentum: RSI(14) 38.7 | MACD -1.125 vs signal -1.239 (histogram 0.114)
Returns: 1d -0.8% | 5d -0.4% | 1m -5.1% | 3m -20.4%
52-week range: 31.47 - 41.43 (now 9.0% of the way up)
Volatility: ATR(14) 0.73 (2.2% of price) | annualised 20d 31.1%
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
Cost of holding this fund instead of copper itself: -4.0% a year -- a steady drag
Measured: 3 months: fund -20.4%, commodity -18.7%, gap -1.7% | 6 months: fund -16.6%, commodity -14.4%, gap -2.2% | 12 months: fund -2.6%, commodity +1.4%, gap -4.0%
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
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 7.9% of open interest (295,176 contracts)
Change on the week: -0.3% of open interest
Crowding: 3% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +6.9% (32.15M) over 7d | 1 month: -15.7% (-93.38M) over 30d | 3 months: -19.7% (-122.60M) over 90d
Shares outstanding: 15.45M | fund size: 499.97M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold's Recovery Fades as Rate-Hike Odds Hit 85%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b7ccd54e58832e3e5085b0f698&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fgolds-recovery-fades-rate-hike-133211162.html&c=8983509508951235827&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Federal Reserve rate expectations remain a major headwind, with traders pricing in an 85% probability of another interest rate hike in January, according to CME's FedWatch Tool. Higher rates make ...
- [In 2016, Billionaire Stanley Druckenmiller Said Gold Was His Largest Currency Bet. $100,000 in Gold Then Nearly Tripled and Held Up in the 2020 and 2022 Selloffs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b7ccd54e58832e3e5085b0f698&url=https%3a%2f%2f247wallst.com%2fpersonal-finance%2f2026%2f12%2f17%2fin-2016-billionaire-stanley-druckenmiller-said-gold-was-his-largest-currency-bet-100000-in-gold-then-nearly-tripled-and-held-up-in-the-2020-and-2022-selloffs%2f&c=4347196644260417506&mkt=en-us)  
  <sub>24/7 Wall St., 23h ago</sub>  
  Stanley Druckenmiller called gold a currency and his largest currency allocation in May 2016. $100,000 in gold that day held about $274,400 at the Dec. 14, 2026 close, well ahead of inflation and ...
- [Gold bounces off two-week low on weaker dollar, short-covering](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b7ccd54e58832e3e5085b0f698&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-bounces-off-two-week-low-on-weaker-dollar-short-covering%2far-AA2jOKLF&c=2418531054578080953&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures rebounded Thursday, with the dollar retreating from the previous session's 21-month high settlement, and likely aided by short-covering after the metal fell to a two-week low. The ...
- [GLD NTA 17-12-2026 $3.62222](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b7ccd54e58832e3e5085b0f698&url=https%3a%2f%2fwww.nzx.com%2fannouncements%2f485898&c=11700613715789657997&mkt=en-us)  
  <sub>NZX, New Zealand's Exchange, 32h ago</sub>  
  Friday, 18 December 2026 NTA & Allotment Notice Smartshares Ltd would like to report the Net Tangible Assets (NTA) and Units on Issue for each ETF in the Smart Exchange Traded Funds as at 17 December ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 332.70 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 336.76 (-1.2%), 50d 355.64 (-6.4%), 200d 393.45 (-15.4%); 50d below 200d
Momentum: RSI(14) 41.8 | MACD -4.860 vs signal -5.604 (histogram 0.744)
Returns: 1d -1.9% | 5d -2.4% | 1m -2.5% | 3m -16.5%
52-week range: 322.87 - 495.90 (now 5.7% of the way up)
Volatility: ATR(14) 7.46 (2.2% of price) | annualised 20d 31.8%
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
Cost of holding this fund instead of gold itself: -0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.5%, commodity -16.6%, gap +0.1% | 6 months: fund -13.5%, commodity -13.0%, gap -0.5% | 12 months: fund -16.7%, commodity -16.4%, gap -0.3%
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
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 29.5% of open interest (364,820 contracts)
Change on the week: +1.5% of open interest
Crowding: 70% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 86.60B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares Silver Trust (SLV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b92c204a02bf58e58f0237bf47&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSLV%2fseasonality%2f&c=526675487728867758&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [白银ETF-iShares收涨2.72%，成交额6.44亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b92c204a02bf58e58f0237bf47&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-18%2fdoc-inkenvza0753450.shtml&c=12910929533674710836&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月18日，白银ETF-iShares（SLV）收涨2.72%，报39.29美元，成交额6.44亿美元，市值216.09亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [银价自峰值暴跌近七成，白银巨头却豪掷26亿美元抢矿！ 产业资本重磅押注2027年白银大反攻？](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2546b92c204a02bf58e58f0237bf47&url=https%3a%2f%2ffeng.ifeng.com%2fc%2f8yvj4xly8nj&c=11006670282992072209&mkt=en-us)  
  <sub>feng.ifeng.com, 32h ago</sub>  
  智通财经APP获悉，在国际白银交易基准价格自历史峰值一度暴跌接近70%且全球投资者们对白银超级牛市能否重启分歧加剧之际，产业资本率先投下重磅信任票。加拿大白银矿业巨头First Majestic Silver (AG.US)宣布以约26亿美元换股收购同行Endeavour Silver (EXK.US)，剑指全球领先的原生白银生产商。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.19 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 39.27 (-2.8%), 50d 44.43 (-14.1%), 200d 57.67 (-33.8%); 50d below 200d
Momentum: RSI(14) 40.1 | MACD -1.574 vs signal -1.773 (histogram 0.199)
Returns: 1d -2.8% | 5d -2.9% | 1m -6.2% | 3m -36.0%
52-week range: 36.84 - 105.60 (now 2.0% of the way up)
Volatility: ATR(14) 1.61 (4.2% of price) | annualised 20d 61.1%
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
Cost of holding this fund instead of silver itself: -0.7% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -36.0%, commodity -35.5%, gap -0.4% | 6 months: fund -35.2%, commodity -35.2%, gap +0.0% | 12 months: fund -36.6%, commodity -35.9%, gap -0.7%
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
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 3.9% of open interest (114,162 contracts)
Change on the week: -0.9% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 341.45M | fund size: 13.04B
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
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.52 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 26.23 (+1.1%), 50d 26.24 (+1.1%), 200d 25.62 (+3.5%); 50d above 200d
Momentum: RSI(14) 56.4 | MACD 0.037 vs signal 0.020 (histogram 0.018)
Returns: 1d +0.4% | 5d +0.7% | 1m +3.7% | 3m -5.7%
52-week range: 21.71 - 28.14 (now 74.8% of the way up)
Volatility: ATR(14) 0.28 (1.0% of price) | annualised 20d 13.7%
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
Cost of holding this fund instead of soybeans itself: -0.2% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -5.7%, commodity -4.7%, gap -0.9% | 6 months: fund +9.0%, commodity +13.4%, gap -4.4% | 12 months: fund +19.3%, commodity +19.5%, gap -0.2%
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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net long 13.4% of open interest (1,028,519 contracts)
Change on the week: +0.0% of open interest
Crowding: 37% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +1.9% (733.85K) over 7d | 1 month: -4.3% (-1.72M) over 30d | 3 months: -12.4% (-5.43M) over 90d
Shares outstanding: 1.45M | fund size: 38.52M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming SOYB)

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.16 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 10.33 (-1.6%), 50d 10.17 (-0.0%), 200d 10.77 (-5.6%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD 0.152 vs signal 0.150 (histogram 0.002)
Returns: 1d -1.1% | 5d -9.7% | 1m -4.2% | 3m -0.9%
52-week range: 9.00 - 16.90 (now 14.7% of the way up)
Volatility: ATR(14) 0.45 (4.4% of price) | annualised 20d 62.6%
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
Cost of holding this fund instead of natural gas itself: -8.6% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -0.9%, commodity +26.3%, gap -27.3% | 6 months: fund -13.7%, commodity +10.1%, gap -23.8% | 12 months: fund -19.6%, commodity -11.0%, gap -8.6%
A commodity fund holds futures, not natural gas, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-12-11 (published the following Wednesday)
  Natural gas: 3,756.0 billion cubic feet, -55.0 on the week (a draw), 88% percentile over 52 weeks -- high for the time of year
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 16.1% of open interest (1,521,579 contracts)
Change on the week: +0.4% of open interest
Crowding: 3% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 12.08M | fund size: 122.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming UNG)

### Oil (USO) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 136.49 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 136.41 (+0.1%), 50d 146.58 (-6.9%), 200d 134.39 (+1.6%); 50d above 200d
Momentum: RSI(14) 47.4 | MACD -3.318 vs signal -3.655 (histogram 0.337)
Returns: 1d +0.3% | 5d +5.9% | 1m +0.3% | 3m -7.9%
52-week range: 67.19 - 169.53 (now 67.7% of the way up)
Volatility: ATR(14) 4.22 (3.1% of price) | annualised 20d 42.4%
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

_Not available today._

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

```text
US inventories, week ending 2026-12-11 (published the following Wednesday)
  Crude oil: 422.5 million barrels, -2.1 on the week (a draw), 40% percentile over 52 weeks
  Petrol: 226.3 million barrels, +3.1 on the week (a build), 65% percentile over 52 weeks
  Diesel: 113.3 million barrels, +0.6 on the week (a build), 69% percentile over 52 weeks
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 0.4% of open interest (1,846,367 contracts)
Change on the week: -0.1% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 13d | 1 month: +0.0% (0.00) over 30d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 119.10M | fund size: 16.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.29% (+0.04 on the week) | 5-year 4.82% (+0.09 on the week) | 10-year 4.98% (+0.10 on the week) | 30-year 5.38% (+0.11 on the week)
Yield curve, 10-year minus 3-month: +0.70 points -- upward sloping (normal)
US dollar index: 106.28 (+0.77 on the week)
Volatility (VIX): 20.19 (-3.1 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.71% vs Fed target 4.00-4.25% -- the bond market prices about 2 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 19.99 (bar of 2026-12-18), from 502 daily bars
Trend: vs 20d SMA 20.93 (-4.5%), 50d 21.94 (-8.9%), 200d 23.57 (-15.2%); 50d below 200d
Momentum: RSI(14) 28.1 | MACD -0.567 vs signal -0.515 (histogram -0.052)
Returns: 1d -0.2% | 5d -2.1% | 1m -5.6% | 3m -24.0%
52-week range: 19.88 - 28.00 (now 1.4% of the way up)
Volatility: ATR(14) 0.34 (1.7% of price) | annualised 20d 14.5%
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
Cost of holding this fund instead of wheat itself: -7.8% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -24.0%, commodity -24.5%, gap +0.5% | 6 months: fund -12.1%, commodity -8.2%, gap -3.9% | 12 months: fund +0.6%, commodity +8.3%, gap -7.8%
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
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-12-14, published the following Friday)
Large speculators: net short 14.1% of open interest (534,171 contracts)
Change on the week: +0.8% of open interest
Crowding: 40% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +3.6% (7.35M) over 7d | 1 month: -2.2% (-4.74M) over 30d | 3 months: -22.7% (-62.29M) over 90d
Shares outstanding: 10.61M | fund size: 212.01M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 9 headline(s), none naming WEAT)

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

