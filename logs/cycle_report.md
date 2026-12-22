# Daily report

**22 Dec 2026, 16:44 Israel time (14:44 UTC)** · 80 names checked · 0 traded · 73 with a problem

**Run:** started by the outside scheduler (via supabase-cron), on time (planned for 14:40 UTC).

| Group | Looked at | Took a side | No clear view | Problems |
| --- | --- | --- | --- | --- |
| Companies | 16 | 0 | 4 | 12 |
| Whole-market funds | 14 | 0 | 0 | 14 |
| Sector and country funds | 41 | 0 | 3 | 38 |
| Commodities | 9 | 0 | 0 | 9 |

## Open positions

Checked before any new trade. R is what the trade risked at entry; the ladder sells a third at +1R and another at +3R, the stop-loss follows the price up every day, and it only ever moves up.

| Position | What happened |
| --- | --- |
| Argentina (ARGT) · Sector or country | **Stop raised.** At +0.45R, following the price. Stop-loss raised 69.31 → 70.30. |
| India (INDA) · Sector or country | **Stop raised.** At +0.52R, following the price. Stop-loss raised 53.47 → 53.19. |
| ASML (ASML) · Company | **Holding.** +0.19R, holding 2 shares. Stop-loss 1288.35. |
| Elbit Systems (ESLT) · Company | **Holding.** +2.17R, holding 5 shares. Stop-loss 814.88. |
| HDFC Bank (HDB) · Company | **Holding.** +4.61R, holding 51 shares. Stop-loss 27.66. |
| Royal Bank of Canada (RY) · Company | **Holding.** +1.14R, holding 1 shares. Stop-loss 184.05. |
| US media and communication (XLC) · Sector or country | **Holding.** +2.25R, holding 44 shares. Stop-loss 110.95. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Stock Movers: ASML, Reckitt, Stellantis](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2fwww.bloomberg.com%2fnews%2faudio%2f2026-12-22%2fstock-movers-asml-reckitt-stellantis-podcast&c=9890802132968972051&mkt=en-us)  
  <sub>Bloomberg, 13h ago</sub>  
  Bloomberg journalists discuss today's biggest winners and losers in the stock market. Listen for analysis on the companies making news on Wall Street.
- [ASML says MATCH Act could disrupt chip supply chains as shares fall after House vote](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fasml-says-match-act-could-disrupt-chip-supply-chains-as-shares-fall-after-house-vote%2far-AA2k6PhT&c=8010912592733603225&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 11h ago</sub>  
  ASML said the congressional vote does not immediately change its operations, adding that implementation is complex and involves negotiations between governments.
- [ASML Stock: MATCH Act Puts China Sales at Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2fadmiralmarkets.com%2fanalytics%2ftraders-blog%2fasml-stock-match-act&c=17642097100747447431&mkt=en-us)  
  <sub>Admiral Markets, 11h ago</sub>  
  Congress passed the bill on 21 December 2026 and it awaits signature. China sales, servicing rules and scenarios.
- [Von der Leyen Pushes Back as Match Act Sends ASML Stock Down 4.5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2farticles%2fvon-der-leyen-pushes-back-112555479.html&c=12517991145602891943&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  The EU and the Dutch government said they would fight the chip-tool curbs, and ASML warned of risks to its China servicing ...
- [Nvidia and ASML stock fall after Congress passes the Match Act. Why Beijing may hold its fire.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fnvidia-and-asml-stock-fall-after-congress-passes-the-match-act-why-beijing-may-hold-its-fire%2far-AA2k6Piz&c=12780056956888336036&mkt=en-us)  
  <sub>MarketWatch on MSN, 12h ago</sub>  
  Semiconductor stocks are slumping Tuesday in premarket trade in the wake of the House following the Senate in passing export restriction laws, though analysts say China may wait before retaliating.
- [ASML stock falls nearly 3% as US chip export curbs threaten China sales](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2finvezz.com%2fnews%2f2026%2f12%2f22%2fasml-stock-falls-nearly-3-as-us-chip-export-curbs-threaten-china-sales%2f&c=3273691356116658158&mkt=en-us)  
  <sub>Invezz, 18h ago</sub>  
  ASML stock falls as US Congress passes the MATCH Act, threatening China sales and servicing while analysts weigh export risks against AI growth.
- [3 Artificial Intelligence (AI) Stocks That Could Be Worth More Than Nvidia 10 Years From Now](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f22%2f3-artificial-intelligence-ai-stocks-that-could-be-worth-more-than-nvidia-10-years-from-now%2f&c=13684844128415871185&mkt=en-us)  
  <sub>The Motley Fool, 13h ago</sub>  
  Nvidia leads AI chips today, but AMD, TSMC, and ASML each have a path to close the gap if their growth holds up over the next decade.
- [US Chip Export Bill Passes 331-0: Nvidia and ASML in Focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8befcad44f929b3515e0980a5ceb&url=https%3a%2f%2fadmiralmarkets.com%2fanalytics%2ftraders-blog%2fus-chip-export-bill-nvidia-asml&c=1486191233182672052&mkt=en-us)  
  <sub>Admiral Markets, 13h ago</sub>  
  US chip export bill cleared Congress on 21 December 2026. See the vote timeline, the key limits and the exposure of Nvidia, ASML and Asian chip stocks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,335.06 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 1,329.82 (+0.4%), 50d 1,451.52 (-8.0%), 200d 1,591.66 (-16.1%); 50d below 200d
Momentum: RSI(14) 46.4 | MACD -21.619 vs signal -40.291 (histogram 18.672)
Returns: 1d -5.2% | 5d +5.0% | 1m +5.4% | 3m -23.5%
52-week range: 1,056.98 - 1,989.44 (now 29.8% of the way up)
Volatility: ATR(14) 60.45 (4.5% of price) | annualised 20d 51.8%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 514.56B
Valuation: trailing P/E 32.95 | forward P/E 20.86 | P/B 1,146.35 | PEG n/a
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
Price target: mean 1,967.38 (+47.4% vs last close), range 828.49 - 2,814.91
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

- [Caterpillar’s AI-driven rally nearly evaporates as data center spending concerns mount](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf988f64ab8ac8acbf6fb4293d4&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2fcaterpillar-s-ai-driven-rally-nearly-evaporates-as-data-center-spending-concerns-mount%2far-AA2k7HAQ&c=17839710495776977042&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 9h ago</sub>  
  Caterpillar (CAT) is on course for its weakest annual stock performance since 2018 as mounting concerns about the sustainability of artificial intelligence infrastructure spending overshadow continued ...
- [Who Is Adir Shiffman? The Catapult (ASX:CAT) Chair Whose Cyber-Risk Comments Drew a Crowd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf988f64ab8ac8acbf6fb4293d4&url=https%3a%2f%2fkalkine.com.au%2fnews%2ftechnology%2fwho-is-adir-shiffman-the-catapult-asxcat-chair-whose-cyber-risk-comments-drew-a-crowd&c=13080915431586003587&mkt=en-us)  
  <sub>kalkine, 27h ago</sub>  
  Catapult identifies Dr Adir Shiffman as its executive chairman with extensive experience in technology businesses and corporate leadership. Shiffman established and sold several technology ventures, ...
- [Malaysia Construction Equipment Market Report 2026-2031: Infrastructure, Data Centre and Manufacturing Investment Drive Demand, Profiling Caterpillar, Komatsu, Volvo CE & Other ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf988f64ab8ac8acbf6fb4293d4&url=https%3a%2f%2ffinance.yahoo.com%2freal-estate%2farticles%2fmalaysia-construction-equipment-market-report-201400338.html&c=928354081632881773&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  Earthmoving equipment held about 52% of the market in 2025, as construction work completed reached RM47.8 billion in Q2 2026 and approved investments hit RM218.5 billion in 1H 2026.Dublin, Dec. 21, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 572.01 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 561.94 (+1.8%), 50d 608.49 (-6.0%), 200d 784.79 (-27.1%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -11.562 vs signal -18.653 (histogram 7.092)
Returns: 1d -1.6% | 5d +8.2% | 1m +12.1% | 3m -29.6%
52-week range: 510.45 - 1,064.90 (now 11.1% of the way up)
Volatility: ATR(14) 21.94 (3.8% of price) | annualised 20d 44.2%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 261.64B
Valuation: trailing P/E 22.44 | forward P/E 17.76 | P/B 12.18 | PEG n/a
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
Price target: mean 774.76 (+35.4% vs last close), range 575.00 - 1,013.00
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

- [ESLT Holds $758.41 Support, Eyes $878.16 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfa53ac4b33a4501acc6b89186f&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f17%2fTechnical_Reactions_to_ESLT_Trends_in_Macro_Strategies_122126011801_1797877082.html&c=7996942115789513217&mkt=en-us)  
  <sub>Stock Traders Daily, 28h ago</sub>  
  ESLT held long-term support at $758.41 on Dec 10 and is moving toward resistance at $878.16. Mixed signals across timeframes. Dec 21 analysis.
- [Elbit Systems Ltd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfa53ac4b33a4501acc6b89186f&url=https%3a%2f%2f247wallst.com%2fcompanies%2feslt%2fprice-prediction%2f&c=13985047916096011344&mkt=en-us)  
  <sub>24/7 Wall St, 29h ago</sub>  
  Looking ahead to 2030, our model projects ESLT could trade at an average price of $1,189.24, with a potential range between $891.93 and $1,486.55. This represents a potential 40.3% return from today’s ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 832.54 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 759.54 (+9.6%), 50d 739.55 (+12.6%), 200d 784.67 (+6.1%); 50d below 200d
Momentum: RSI(14) 66.3 | MACD 35.386 vs signal 24.599 (histogram 10.787)
Returns: 1d -2.8% | 5d +1.8% | 1m +26.9% | 3m +12.1%
52-week range: 571.09 - 1,014.33 (now 59.0% of the way up)
Volatility: ATR(14) 25.34 (3.0% of price) | annualised 20d 27.4%
Volume: 0.13x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 39.04B
Valuation: trailing P/E 57.14 | forward P/E 40.87 | P/B 8.54 | PEG n/a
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
Price target: mean 854.83 (+2.7% vs last close), range 739.00 - 945.00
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

- [How to Buy Alphabet (Google) Stock in 2026: GOOGL vs. GOOG, Best Brokers, and Risks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2fwww.thestockdork.com%2fhow-to-buy-alphabet%2f&c=2117803103709297523&mkt=en-us)  
  <sub>The Stock Dork, 12h ago</sub>  
  Want to invest in Google stock? Discover where to buy Alphabet shares, the differences between GOOG and GOOGL, stock valuation, AI growth potential, and risks.
- [Wall Street Is Piling Into Alphabet Stock: Up 10.5% in 4 Days on Gemini Helium](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwall-street-piling-alphabet-stock-140716787.html&c=15152845100481894134&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Most of Alphabet's four-day surge landed before Google's cheaper AI model even launched, and a rival topped its benchmark score within days. Meanwhile, the cash burn behind Google's AI push keeps ...
- [Stock Market Today, Dec. 21: Google Parent Alphabet Rises on Praise for Gemini Helium AI Model](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2fwww.fool.com%2fcoverage%2fstock-market-today%2f2026%2f12%2f21%2fstock-market-today-dec-21-google-parent-alphabet-rises-on-praise-for-gemini-helium-ai-model%2f&c=16289408457604808859&mkt=en-us)  
  <sub>The Motley Fool, 25h ago</sub>  
  Alphabet's rally ties to fresh AI momentum as investors watch whether cloud demand keeps pace, today, Dec. 21, 2026.
- [Google Jumps On Helium Release. Anthropic Hits Air Pocket](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fgoogle-jumps-on-helium-release-anthropic-hits-air-pocket%2far-AA2k3MWc&c=4656286049512706986&mkt=en-us)  
  <sub>Investor's Business Daily on MSN, 30h ago</sub>  
  Google-parent Alphabet (GOOGL) jumped to a key technical level on Monday morning on positive reviews for its new workhorse AI model Gemini Helium. The new model's cheaper price points ratcheted up ...
- [Alphabet's Shares Are Down 16% in 2026, but 1 Analyst Thinks the Stock Has 27% Upside. Time to Buy?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2falphabets-shares-are-down-16-in-2026-but-1-analyst-thinks-the-stock-has-27-upside-time-to-buy%2far-AA2k3vlo&c=9984164164261785942&mkt=en-us)  
  <sub>The Motley Fool on MSN, 31h ago</sub>  
  Alphabet's AI ambitions are already paying off.
- [Alphabet Shares Rise as Address Autocomplete Market Growth Expected](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2fnews.jkn.co.kr%2feditions%2fenglish%2fpost%2f1184152&c=3526876839831510773&mkt=en-us)  
  <sub>JKN News, 31h ago</sub>  
  Alphabet Inc. shares rose 3.92% to close at $293.56 on December 21, 2026, following positive growth forecasts for the address autocomplete ...
- [Why Alphabet Stock Rallied on Monday](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf07ef2472993d4e9693f7759f7&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f21%2fwhy-alphabet-stock-rallied-on-monday%2f&c=12277076731007737156&mkt=en-us)  
  <sub>The Motley Fool, 30h ago</sub>  
  Shares of Alphabet ( GOOGL +4.66%) ( GOOG +4.57%) charged higher Monday, gaining as much as 5%. As of 11:12 a.m. ET, the stock was still up 4.3%. The catalyst that sent the artificial intelligence (AI ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 287.36 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 281.09 (+2.2%), 50d 294.95 (-2.6%), 200d 334.05 (-14.0%); 50d below 200d
Momentum: RSI(14) 52.2 | MACD -3.509 vs signal -5.801 (histogram 2.292)
Returns: 1d -1.0% | 5d +9.4% | 1m +8.3% | 3m -14.9%
52-week range: 262.57 - 402.62 (now 17.7% of the way up)
Volatility: ATR(14) 9.84 (3.4% of price) | annualised 20d 42.1%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.53T
Valuation: trailing P/E 14.86 | forward P/E 18.65 | P/B 5.35 | PEG n/a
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
Price target: mean 391.76 (+36.3% vs last close), range 300.00 - 500.00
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

- [Trading Systems Reacting to (HDB) Volatility](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf41e0f432290155301a89e5c48&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f141%2fTrading_Systems_Reacting_to_HDB_Volatility_122226042802_1797931683.html&c=15046914972667463644&mkt=en-us)  
  <sub>Stock Traders Daily, 13h ago</sub>  
  Hdfc Bank Limited (HDB) movements set the tone for institutional models. Trading Systems Reacting to (HDB) Volatility ...
- [HDFC Bank slips as sellers dominate](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf41e0f432290155301a89e5c48&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2fstock-markets%2fhdfc-bank-slips-as-sellers-dominate%2farticle71844428.ece&c=11983309174138367270&mkt=en-us)  
  <sub>The Hindu BusinessLine, 20h ago</sub>  
  HDFC Bank shares slide as sellers outweigh buyers amid 1.81 crore traded, with rising fixed deposits and new independent directors announced.
- [HDFC Bank to announce Q3 results on this date. Should you buy the stock after a 13% drop in 2026?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf41e0f432290155301a89e5c48&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fstocks%2fnews%2fhdfc-bank-to-announce-q3-results-on-this-date-should-you-buy-the-stock-after-a-13-drop-in-2026%2farticleshow%2f136942097.cms&c=1864617619296764111&mkt=en-us)  
  <sub>The Economic Times, 16h ago</sub>  
  HDFC Bank will announce its Q3 FY27 results on January 16, with investors looking for a recovery after the stock fell 13% in 2026. Brokerages remain bullish, with Bernstein, Jefferies, ICICI Direct ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.22 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 28.42 (-0.7%), 50d 25.84 (+9.2%), 200d 24.86 (+13.5%); 50d above 200d
Momentum: RSI(14) 57.0 | MACD 0.699 vs signal 0.879 (histogram -0.181)
Returns: 1d -1.2% | 5d -2.2% | 1m +2.9% | 3m +23.8%
52-week range: 21.36 - 36.54 (now 45.2% of the way up)
Volatility: ATR(14) 0.58 (2.1% of price) | annualised 20d 24.0%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 145.20B
Valuation: trailing P/E 18.21 | forward P/E 19.50 | P/B 11.23 | PEG n/a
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
Price target: mean 31.80 (+12.7% vs last close), range 26.20 - 36.00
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

- [JPMorgan Chase Series GG Preferreds: Attractive Income From A Strong Credit Profile](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf1d0994dc289d3046d299be686&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979565-jpmorgan-chase-series-gg-preferreds-attractive-income-from-a-strong-credit-profile&c=17092283437852866049&mkt=en-us)  
  <sub>Seeking Alpha, 19h ago</sub>  
  JPMorgan Chase ( JPM) Series GG ( JPM.PR.J) is a fixed-rate preferred issue from JPMorgan, which trades at approximately a 30% discount to par value, presently at ~$17.47. The coupon rate at par is ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 305.29 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 310.25 (-1.6%), 50d 325.35 (-6.2%), 200d 325.86 (-6.3%); 50d below 200d
Momentum: RSI(14) 42.1 | MACD -7.500 vs signal -7.937 (histogram 0.437)
Returns: 1d -0.2% | 5d +5.1% | 1m -1.7% | 3m -9.6%
52-week range: 282.84 - 365.18 (now 27.3% of the way up)
Volatility: ATR(14) 6.71 (2.2% of price) | annualised 20d 22.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 810.73B
Valuation: trailing P/E 12.81 | forward P/E 11.92 | P/B 2.31 | PEG n/a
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
Price target: mean 369.96 (+21.2% vs last close), range 312.00 - 425.00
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
Last 180 days: bought 1,583 shares in 6 transaction(s) | sold 5,000 shares in 2
Net: -3,417 shares (+0.0% of insider holdings) | insiders hold 11,180,116 shares
Distinct insiders: 0 buying, 1 selling
Sales — weak evidence on their own; often scheduled 10b5-1 plans, tax on vesting, or diversification:
  - 2026-09-10 LEOPOLD ROBIN (Officer): 2,500 shares, 882.03K
  - 2026-08-11 LEOPOLD ROBIN (Officer): 2,500 shares, 903.52K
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

- [Truist Sees 30% Upside in Eli Lilly, and the Reason Has Nothing to Do With Next Year](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf548df43f6968aceb4722b9842&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftruist-sees-30-upside-eli-070437833.html&c=3620817799466470642&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  Key TakeawaysTruist raised its Eli Lilly price target to $1,708 from $1,612 on Dec. 21 and kept its Buy rating, 30% above that day’s close.
- [Eli Lilly (LLY) Won the Vote Overwhelmingly. Why Did It Still Lose?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf548df43f6968aceb4722b9842&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feli-lilly-lly-won-vote-171601950.html&c=2438104034331233228&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  We just published a list of the Who Really Owns 10 of America’s Biggest Companies? and Eli Lilly and Company (NYSE:LLY) ranked 10th on this list. You might already own part of America’s biggest ...
- [AbbVie Inks $2 Billion Dollar GLP-1 Deal To Take On Novo, Lilly; Viking Dives](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf548df43f6968aceb4722b9842&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fabbvie-inks-2-billion-dollar-glp-1-deal-to-take-on-novo-lilly-viking-dives%2far-AA2k3sHE&c=15326975957744385799&mkt=en-us)  
  <sub>Investor's Business Daily on MSN, 30h ago</sub>  
  AbbVie stock: The drugmaker says it's paying up to $2.2 billion to license licensing Raynovent's experimental GLP-1/GIP weight-loss drug.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,321.06 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 1,375.58 (-4.0%), 50d 1,356.26 (-2.6%), 200d 1,154.66 (+14.4%); 50d above 200d
Momentum: RSI(14) 39.9 | MACD -11.938 vs signal 0.132 (histogram -12.070)
Returns: 1d +0.5% | 5d -2.0% | 1m -1.9% | 3m +14.8%
52-week range: 851.21 - 1,443.50 (now 79.3% of the way up)
Volatility: ATR(14) 34.53 (2.6% of price) | annualised 20d 22.8%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.18T
Valuation: trailing P/E 42.88 | forward P/E 25.96 | P/B 29.24 | PEG n/a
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
Price target: mean 1,531.43 (+15.9% vs last close), range 960.00 - 1,795.00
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

- [Nasdaq Composite Stock in Focus: Scalable Demand Defines the Latest Look at MercadoLibre (NASDAQ:MELI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfcc9bf4c6a8944bdce16e2511e&url=https%3a%2f%2fkalkinemedia.com%2fus%2fstocks%2fgrowth%2fnasdaq-composite-stock-in-focus-scalable-demand-defines-the-latest-look-at-mercadolibre-nasdaqmeli&c=12226516598825705208&mkt=en-us)  
  <sub>Kalkine Media, 15h ago</sub>  
  MercadoLibre (NASDAQ:MELI) is viewed through scalable demand and operating delivery here, in plain terms written for growth stocks audiences.
- [MercadoLibre Trades Under 2x Sales Despite a Record Growth Streak. Here’s Why](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfcc9bf4c6a8944bdce16e2511e&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmercadolibre-trades-under-2x-sales-063613864.html&c=6825109981024368626&mkt=en-us)  
  <sub>Yahoo Finance, 16h ago</sub>  
  MercadoLibre trades at 1.5x forward sales, against a five-year average of 3.9x, even after 31 straight quarters of revenue growth above 30%. Analysts expect revenue to more than double between 2025 ...
- [GameStop vs. MercadoLibre: Which Company Has the Superior Revenue Trend?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfcc9bf4c6a8944bdce16e2511e&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fgamestop-vs-mercadolibre-company-superior-175501995.html&c=10023276621802356222&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  The first thing to normally note when examining a company's revenue trend is seasonality: some times of the year have stronger buying patterns than others. For most stocks, compare revenue year over ...
- [MELI's Argentina Loyalty Expansion Tests Its Free Shipping Playbook](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfcc9bf4c6a8944bdce16e2511e&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fAMZN%2fpressreleases%2f9382313%2fmelis-argentina-loyalty-expansion-tests-its-free-shipping-playbook%2f&c=4036229982343729636&mkt=en-us)  
  <sub>The Globe and Mail, 29h ago</sub>  
  MELI expanded free and fast shipping benefits for MELI+ loyalty members in Argentina in September 2026 to encourage more frequent shopping. The initiative extended coverage for lower-priced products ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,512.89 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 1,473.46 (+2.7%), 50d 1,569.39 (-3.6%), 200d 1,722.52 (-12.2%); 50d below 200d
Momentum: RSI(14) 53.1 | MACD -23.123 vs signal -35.965 (histogram 12.842)
Returns: 1d +1.6% | 5d +8.5% | 1m +11.7% | 3m -15.9%
52-week range: 1,355.00 - 2,295.00 (now 16.8% of the way up)
Volatility: ATR(14) 51.48 (3.4% of price) | annualised 20d 30.9%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 76.70B
Valuation: trailing P/E 39.92 | forward P/E 28.75 | P/B 9.35 | PEG n/a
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
Price target: mean 2,129.68 (+40.8% vs last close), range 1,600.00 - 2,700.00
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

- [Will Microsoft Stock Recover? Its Bounces Say Wait](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmicrosoft-stock-recover-bounces-wait-173018274.html&c=249886089461211336&mkt=en-us)  
  <sub>Yahoo Finance, 29h ago</sub>  
  If you put $1 million into Microsoft five years ago, it was worth about $1.46 million at Friday's close, down from almost $1.8 million at the stock's record close on Nov 4. Will it recover again?
- [Is Microsoft stock a buy after its best 4-day run since August?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-microsoft-stock-a-buy-after-its-best-4-day-run-since-august%2far-AA2k6JnF&c=7486980668735770461&mkt=en-us)  
  <sub>The Motley Fool on MSN, 14h ago</sub>  
  The software giant's enormous backlog sheds some light on how fast the business could grow from here.
- [Microsoft Investors Lost 10% in a Month. One Analyst Predicts a 57% Surge From Here](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f22%2fmicrosoft-investors-lost-10-in-a-month-one-analyst-predicts-a-57-surge-from-here%2f&c=6264648466584992501&mkt=en-us)  
  <sub>24/7 Wall St., 11h ago</sub>  
  Reports of an OpenAI revenue miss rattled Microsoft shares just as a record backlog and rising earnings estimates piled up. Is the market pricing in a real threat to Azure, or punishing the stock for ...
- [How to Buy Microsoft Stock (MSFT) in 2026: Best Brokers, Step-by-Step Guide, and Risks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2fwww.thestockdork.com%2fhow-to-buy-microsoft-stock%2f&c=3229072576259722930&mkt=en-us)  
  <sub>The Stock Dork, 12h ago</sub>  
  Learn how to buy Microsoft stock (MSFT) in 2026, compare online brokers, purchase fractional shares, and explore its valuation, dividends, growth, and risks.
- [Why Apple Stock Beat Nvidia And Microsoft, And What Comes Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwhy-apple-stock-beat-nvidia-131046919.html&c=14444479705914752853&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Apple (NASDAQ: AAPL) is outperforming the other large AI stocks by a wide margin in 2026. As of 14, Apple had returned 22.8%, while Nvidia (NVDA) lost 33.5%, Microsoft (MSFT) lost 10.7%, and Alphabet ...
- [Microsoft stock trades up, here is why](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2fstockstory.org%2fus%2fstocks%2fnasdaq%2fmsft%2fnews%2fwhy-up-down%2fmicrosoft-stock-trades-up-here-is-why&c=10217632202582043798&mkt=en-us)  
  <sub>stockstory, 30h ago</sub>  
  What happened? Shares of technology giant Microsoft (NASDAQ:MSFT) jumped 2.8% in the morning session after technology stocks extended a broader market ...
- [Microsoft stock forecast: Rebound stalls at $465 resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4810064-microsoft-stock-forecast-rebound-stalls%2f&c=1002929884199655088&mkt=en-us)  
  <sub>tradersunion, 29h ago</sub>  
  Microsoft gained 2.95% on Friday on volume of about 63 million shares, compared with 36 million on Thursday. On Monday, the stock gapped higher at the open and held above Friday’s high of $453.76.
- [US markets today: Why did Anthropic stock plunge 4% while Nvidia, Broadcom and other AI stocks rallied? Explained](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fus-markets-today-why-did-anthropic-stock-plunge-4-while-nvidia-broadcom-and-other-ai-stocks-rallied-explained%2far-AA2k5Aum&c=2839756507333650281&mkt=en-us)  
  <sub>Mint on MSN, 20h ago</sub>  
  US markets today: Nvidia stock edged higher, while Broadcom, Alphabet and Meta also advanced. Alphabet stock gained nearly 4%, Meta stock rose 2.7%, and Microsoft stock climbed 2.4%, reflecting ...
- [1 "Magnificent Seven" Stock to Buy Confidently in 2027, and 2 to Avoid](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2f1-magnificent-seven-stock-to-buy-confidently-in-2027-and-2-to-avoid%2far-AA2k7bLW&c=8959507812702662550&mkt=en-us)  
  <sub>The Motley Fool on MSN, 12h ago</sub>  
  Among Apple, Alphabet, Nvidia, Microsoft, Amazon, Meta Platforms, and Tesla, there’s one seemingly surefire winner in 2027 and two historically expensive brand-name stocks.
- [Microsoft’s Voluntary Buyout Offer Closes; At Least 3,000 Employees Might Leave The Company](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bece0064acab872f7532fc64358&url=https%3a%2f%2fwww.oneindia.com%2finternational%2fmicrosoft-s-voluntary-buyout-offer-closes-at-least-3-000-employees-might-leave-the-company-8296603.html&c=13704045336186929846&mkt=en-us)  
  <sub>Oneindia, 8h ago</sub>  
  The Microsoft’s Voluntary buyout offer has closed and at least 3,000 employees are expected to accept the offer and leave the company which now ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 458.92 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 459.59 (-0.1%), 50d 498.66 (-8.0%), 200d 449.89 (+2.0%); 50d above 200d
Momentum: RSI(14) 46.1 | MACD -15.414 vs signal -17.966 (histogram 2.552)
Returns: 1d +0.0% | 5d +8.7% | 1m -5.3% | 3m -8.3%
52-week range: 352.83 - 555.80 (now 52.3% of the way up)
Volatility: ATR(14) 14.51 (3.2% of price) | annualised 20d 38.0%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.41T
Valuation: trailing P/E 23.95 | forward P/E 18.94 | P/B 7.24 | PEG n/a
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
Price target: mean 634.14 (+38.2% vs last close), range 440.00 - 870.00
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [NVDA stock alert: How to play Nvidia as New York AG launches an investigation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fwww.msn.com%2fen-us%2ftechnology%2ftech-companies%2fnvda-stock-alert-how-to-play-nvidia-as-new-york-ag-launches-an-investigation%2far-AA2k3XTg&c=1774018465011636550&mkt=en-us)  
  <sub>Barchart on MSN, 30h ago</sub>  
  Nvidia (NVDA) is facing another major setback as New York Attorney General Letitia James launches a civil investigation into the company’s board. The investigation is seeking information about what ...
- [Why is NVIDIA stock falling Tuesday?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwhy-is-nvidia-stock-falling-tuesday%2far-AA2k8txa&c=4641851302360309426&mkt=en-us)  
  <sub>Benzinga on MSN, 10h ago</sub>  
  NVIDIA Corp. (NASDAQ:NVDA) stock fell more than 5% in Tuesday’s premarket trading as investors weighed fresh concerns about the chipmaker’s software advantage, tighter U.S. export controls and growing ...
- [Michael Burry Exits Nvidia Completely In Less Than A Week, Re-Shorts Palantir Over ‘Laughable’ Valuation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fmichael-burry-exits-nvidia-completely-in-less-than-a-week-re-shorts-palantir-over-laughable-valuation%2fcNdQ8NDRaEl&c=17870302408992196915&mkt=en-us)  
  <sub>Stocktwits, 23h ago</sub>  
  The investor also said that he has added to his shorts in cybersecurity firms CrowdStrike and Palo Alto Networks, which he termed a “well-dressed solitary point of failure.” ...
- [‘I Let You Down,’ Jensen Huang Just Told Nvidia Employees. The Same Day, Investors Got a Warning From Washington. The First 5 Times Chip Export Rules Tightened, the Stock ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2farticles%2flet-down-jensen-huang-just-125200593.html&c=11897502900728059503&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Jensen Huang told Nvidia employees 'I let you down' on the day the House passed a chip export control bill 331 to 0. What the bill does, what the stock did after the first five crackdowns, and the ...
- [Nvidia And Palantir Face Selling From ARK – But Cathie Wood Is Doubling Down On This Beaten-Down Air-Taxi Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fcathie-wood-ark-buys-achr-stock-sells-nvda-meta-pltr-amzn%2fcNdhTuaRaEw&c=15774836601685664850&mkt=en-us)  
  <sub>Stocktwits, 19h ago</sub>  
  Through its ARK Innovation ETF, Cathie Wood’s asset management firm purchased 570,260 shares in Archer Aviation worth $1.7 million on Monday.
- [Nvidia Stock: Bargain or Governance Trap?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnvidia-stock-bargain-governance-trap-125359506.html&c=6178394410744388782&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Nvidia's (NVDA) revenue more than doubled, yet the stock fell 24.3% in 2026 through December 18, the weakest of the Magnificent Seven. A $10,000 investment on January 1 was worth about $7,600.
- [Michael Burry Dumped His Nvidia Calls in Under a Week and Is Shorting Palantir Again](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f22%2fmichael-burry-dumped-his-nvidia-calls-in-under-a-week-and-is-shorting-palantir-again%2f&c=3458499011053037604&mkt=en-us)  
  <sub>24/7 Wall St., 10h ago</sub>  
  Michael Burry bought Nvidia protection on Tuesday and was out by Monday, then turned his sights on a stock whose revenue nearly doubled. What does he see in Palantir that the growth numbers hide?
- [Is Nvidia Stock Heading Below $100? Here's My Honest Answer.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fis-nvidia-stock-heading-below-100-heres-my-honest-answer%2far-AA2k3D1d&c=3560056499853700245&mkt=en-us)  
  <sub>The Motley Fool on MSN, 31h ago</sub>  
  Nvidia's stock is being driven by headlines, not the business.
- [Nvidia: The Bottom Is Likely In](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979638-nvidia-the-bottom-is-likely-in&c=13299785588267339066&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  The bull case for Nvidia: robust AI demand and Vera Rubin's 2027 ramp support growth, while shares trade at roughly 8.5x FY2028 earnings.
- [Michael Burry Switches to Nvidia Calls as NVDA Stock Rebounds Nearly 20%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bee77e14c41bad8c85e2d1a0c02&url=https%3a%2f%2fcoinpaper.com%2f41009%2fmichael-burry-switches-to-nvidia-calls-as-nvda-stock-rebounds-nearly-20&c=5549774123574985265&mkt=en-us)  
  <sub>coinpaper.com, 32h ago</sub>  
  Nvidia stock rebounds nearly 20% as Michael Burry shifts from puts to calls, while the chipmaker faces $518 billion in future commitments.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 135.10 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 138.69 (-2.6%), 50d 170.56 (-20.8%), 200d 198.51 (-31.9%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -9.885 vs signal -12.820 (histogram 2.935)
Returns: 1d -4.5% | 5d +13.3% | 1m +7.6% | 3m -40.1%
52-week range: 119.22 - 239.24 (now 13.2% of the way up)
Volatility: ATR(14) 9.07 (6.7% of price) | annualised 20d 71.3%
Volume: 0.15x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.24T
Valuation: trailing P/E 14.51 | forward P/E 8.13 | P/B 12.19 | PEG n/a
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
Price target: mean 231.21 (+71.1% vs last close), range 135.00 - 350.00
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
Last 180 days: bought 2,236,134 shares in 18 transaction(s) | sold 5,243,102 shares in 9
Net: -3,006,968 shares (-0.3% of insider holdings) | insiders hold 973,199,936 shares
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

- [Novo Nordisk Stock at 11 Times Earnings vs. Eli Lilly at 43: Which Is the Better Buy?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf63b6b4a9fa15c0c13b4e42fd8&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f21%2fnovo-nordisk-stock-at-11-times-earnings-vs-eli-lilly-at-43-which-is-the-better-buy%2f&c=2787387876332924140&mkt=en-us)  
  <sub>24/7 Wall St., 25h ago</sub>  
  Novo Nordisk looks dirt cheap next to Lilly, yet its low multiple hides a one-time accounting boost, a losing head-to-head trial, and a 2027 price cut. Is the bargain real, or is it a trap?
- [Novo Nordisk Is Down 40% From Its January High. Will $35 Hold?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf63b6b4a9fa15c0c13b4e42fd8&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnovo-nordisk-down-40-january-190702890.html&c=18143013512574199929&mkt=en-us)  
  <sub>Yahoo Finance, 28h ago</sub>  
  Key TakeawaysNovo Nordisk is down 40% from its January high after a weak 2026 pricing outlook, one failed heart-drug trial, two more halted ones and 2030 targets of only mid-single-digit sales growth.
- [AbbVie Inks $2 Billion Dollar GLP-1 Deal To Take On Novo, Lilly; Viking Dives](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf63b6b4a9fa15c0c13b4e42fd8&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fabbvie-inks-2-billion-dollar-glp-1-deal-to-take-on-novo-lilly-viking-dives%2far-AA2k3sHE&c=15326975957744385799&mkt=en-us)  
  <sub>Investor's Business Daily on MSN, 30h ago</sub>  
  AbbVie stock: The drugmaker says it's paying up to $2.2 billion to license licensing Raynovent's experimental GLP-1/GIP weight-loss drug.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 38.76 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 40.36 (-4.0%), 50d 39.97 (-3.0%), 200d 42.56 (-8.9%); 50d below 200d
Momentum: RSI(14) 42.3 | MACD -0.385 vs signal -0.103 (histogram -0.282)
Returns: 1d +1.6% | 5d -2.8% | 1m +2.5% | 3m +1.5%
52-week range: 35.29 - 63.98 (now 12.1% of the way up)
Volatility: ATR(14) 1.01 (2.6% of price) | annualised 20d 27.8%
Volume: 0.21x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 170.64B
Valuation: trailing P/E 9.81 | forward P/E 11.03 | P/B 5.22 | PEG n/a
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
Price target: mean 44.93 (+15.9% vs last close), range 38.41 - 62.42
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

- [Can Fabric & Home Care Keep PG's Growth Engine Running?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfe99864fa3aac7619f6351c520&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ffabric-home-care-keep-pgs-162600451.html&c=9454150588972190203&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Procter & Gamble's Fabric & Home Care business drives growth through innovation, premium products and market share gains.
- [Buy, sell or hold: Bank of Maharashtra, Belrise Industries, Ujjivan SFB, Oravel Stays & more — Ask Profit](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfe99864fa3aac7619f6351c520&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2fother%2fbuy-sell-or-hold-bank-of-maharashtra-belrise-industries-ujjivan-sfb-oravel-stays-more-ask-profit%2far-AA2k3IQA&c=6828119883743714690&mkt=en-us)  
  <sub>NDTV Profit on MSN, 29h ago</sub>  
  Market experts shared their insights on fundamentals and technical levels for key stocks like Bank of Maharashtra, PG Electroplast, Oravel Stays, Belrise Industries and more.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 174.45 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 173.85 (+0.3%), 50d 167.86 (+3.9%), 200d 151.68 (+15.0%); 50d above 200d
Momentum: RSI(14) 58.3 | MACD 1.603 vs signal 2.197 (histogram -0.594)
Returns: 1d +0.8% | 5d +1.5% | 1m +3.0% | 3m +18.4%
52-week range: 138.04 - 177.08 (now 93.3% of the way up)
Volatility: ATR(14) 2.70 (1.5% of price) | annualised 20d 12.7%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 404.33B
Valuation: trailing P/E 26.27 | forward P/E 23.45 | P/B 7.44 | PEG n/a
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
Price target: mean 181.39 (+4.0% vs last close), range 151.00 - 205.00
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

- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf302d44172addd41ad75bf117a&url=https%3a%2f%2fmarkets.financialcontent.com%2fstartribune%2fquote%2fny%3ary&c=17694635556520958713&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Royal Bank of Canada is publicly traded on the New York Stock Exchange. What exchange does Royal Bank of Canada trade on? Royal Bank of Canada trades on the New York Stock Exchange. What is the ...
- [Royal Bank of Canada stock rises Monday, still underperforms market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf302d44172addd41ad75bf117a&url=https%3a%2f%2fwww.marketwatch.com%2fdata-news%2froyal-bank-of-canada-stock-rises-monday-still-underperforms-market-6d33b584-64fe52c69dc0&c=10002740500985395384&mkt=en-us)  
  <sub>MarketWatch, 25h ago</sub>  
  Royal Bank of Canada closed 15.5% short of its 52-week high of C$306.38, which the company reached on July 16th. Supported by world-class markets data from Dow Jones and FactSet, and partnering with ...
- [RY:CA - Royal Bank of Canada Dividend Yield](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf302d44172addd41ad75bf117a&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fRY%3aCA%2fdividends%2fyield&c=10459320434720990683&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 180.01 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 184.25 (-2.3%), 50d 193.43 (-6.9%), 200d 193.13 (-6.8%); 50d above 200d
Momentum: RSI(14) 36.6 | MACD -4.335 vs signal -4.289 (histogram -0.047)
Returns: 1d +0.0% | 5d +1.4% | 1m -1.9% | 3m -9.7%
52-week range: 157.85 - 217.87 (now 36.9% of the way up)
Volatility: ATR(14) 3.24 (1.8% of price) | annualised 20d 18.4%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 247.67B
Valuation: trailing P/E 15.73 | forward P/E 12.92 | P/B 2.61 | PEG n/a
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
Price target: mean 201.88 (+12.2% vs last close), range 181.34 - 222.14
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

- [Teva- Pharmaceutical Industries Ltd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf869994392b2b7f25e624a8a50&url=https%3a%2f%2f247wallst.com%2fcompanies%2fteva%2fprice-prediction%2f&c=794072516609112509&mkt=en-us)  
  <sub>24/7 Wall St, 27h ago</sub>  
  Looking ahead to 2030, our model projects TEVA could trade at an average price of $73.66, with a potential range between $55.24 and $92.07. This represents a potential 85.0% return from today’s price.
- [Teva Pharmaceutical Industries Limited (TEVA)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf869994392b2b7f25e624a8a50&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fTEVA%2fearnings-calls%2f&c=2646209257417279590&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [以色列股市ETF前十大重仓股占比53.5431%，第一大重仓股为Teva Pharmaceutical Industries Limited ORD](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bf869994392b2b7f25e624a8a50&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fetfzcg%2f2026-12-22%2fdoc-inkeyatx7294733.shtml&c=16506754133319907484&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  数据显示，以色列股市ETF前十大重仓股合计占基金资产的53.5431%。 其中，第一大重仓股为Teva Pharmaceutical Industries Limited ORD，持仓占比11.9203%；第二大重仓股为Bank Leumi Le Israel BM ORD，占比8.4025%；第三大重仓股为Bank Hapoalim B.M. ORD，占比7.4671%。 此外，前十大重仓股还包 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.76 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 39.30 (+1.2%), 50d 40.55 (-2.0%), 200d 35.85 (+10.9%); 50d above 200d
Momentum: RSI(14) 50.6 | MACD -0.337 vs signal -0.503 (histogram 0.166)
Returns: 1d +0.1% | 5d +2.1% | 1m +1.3% | 3m +1.9%
52-week range: 28.35 - 44.50 (now 70.6% of the way up)
Volatility: ATR(14) 1.20 (3.0% of price) | annualised 20d 26.6%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.39B
Valuation: trailing P/E 90.35 | forward P/E 12.73 | P/B 5.81 | PEG n/a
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
Price target: mean 50.54 (+27.1% vs last close), range 42.12 - 57.00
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

- [Toyota Soars 5% as Goldman Sachs Names Toyota Its Top Global Auto Pick](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfb326349e6af5df7b080892db4&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2ftoyota-soars-5-goldman-sachs-220744461.html&c=17088854430182564352&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  Key TakeawaysToyota shares rose 5% today after Goldman Sachs named it the bank’s top pick in global autos. Goldman expects global auto operating profits to rise 20% in 2027, mostly on recovering ...
- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfb326349e6af5df7b080892db4&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares) stock price, chart, historical prices and key figures from Markets Insider.
- [Toyota Motor Corporation](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8bfb326349e6af5df7b080892db4&url=https%3a%2f%2f247wallst.com%2fcompanies%2ftm%2fprice-prediction%2f&c=4569927733816091165&mkt=en-us)  
  <sub>24/7 Wall St, 30h ago</sub>  
  Looking ahead to 2030, our model projects TM could trade at an average price of $402.30, with a potential range between $301.73 and $502.88. This represents a potential 95.1% return from today’s price ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 220.99 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 211.52 (+4.5%), 50d 206.30 (+7.1%), 200d 194.55 (+13.6%); 50d above 200d
Momentum: RSI(14) 63.2 | MACD 1.332 vs signal 1.074 (histogram 0.257)
Returns: 1d +1.6% | 5d +5.7% | 1m +6.5% | 3m +16.1%
52-week range: 166.50 - 248.29 (now 66.6% of the way up)
Volatility: ATR(14) 4.52 (2.0% of price) | annualised 20d 31.0%
Volume: 0.26x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 259.29B
Valuation: trailing P/E 10.08 | forward P/E 14.00 | P/B 17.59 | PEG n/a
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
Price target: mean 238.08 (+7.7% vs last close), range 230.00 - 253.00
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

- [Exxon vs. Chevron: Which Oil Stock Offers Better Value in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0021e44781b085cc680c45e73c&url=https%3a%2f%2ffinance.yahoo.com%2fenergy%2farticles%2fexxon-vs-chevron-oil-stock-131000894.html&c=18260531249911008495&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Compare XOM and CVX as 2027 approaches: production growth, debt, valuation and dividend coverage point to different strengths.
- [The 1099 for the $400,000 of Exxon Stock Your Father Left You May Show No Cost Basis at All. Here’s How Heirs Prove the Step-Up Before the IRS Taxes Every Dollar](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0021e44781b085cc680c45e73c&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2f1099-400-000-exxon-stock-091134361.html&c=7413210318453172463&mkt=en-us)  
  <sub>Yahoo Finance, 14h ago</sub>  
  Her father's Exxon shares were worth $400,000 when he died, yet the 1099-B she receives treats the entire sale as profit. One blank box invites a huge tax bill, and only a single page of records can ...
- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0021e44781b085cc680c45e73c&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 30h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 158.66 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 157.62 (+0.7%), 50d 166.68 (-4.8%), 200d 157.59 (+0.7%); 50d above 200d
Momentum: RSI(14) 49.5 | MACD -3.260 vs signal -3.561 (histogram 0.301)
Returns: 1d +1.8% | 5d +8.2% | 1m -0.8% | 3m -1.6%
52-week range: 118.15 - 187.25 (now 58.6% of the way up)
Volatility: ATR(14) 3.56 (2.2% of price) | annualised 20d 28.6%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 647.23B
Valuation: trailing P/E 15.72 | forward P/E 13.02 | P/B 2.44 | PEG n/a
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
Price target: mean 183.57 (+15.7% vs last close), range 162.00 - 213.00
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

- [Alle-Catt begins testing of 76-turbine wind farm in Cattaraugus, Allegany counties](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c2ae9df4bcfb8d4e1f2ab3de4db&url=https%3a%2f%2foleanstar.com%2falle-catt-begins-testing-of-76-turbine-wind-farm-in-cattaraugus-allegany-counties%2f&c=15130519774926621234&mkt=en-us)  
  <sub>oleanstar, 25h ago</sub>  
  By RICK MILLER Olean Star Alle-Catt Wind Energy has begun to test its 76-turbine wind farm in northern Cattaraugus and Allegany counties in southern Wyoming County. The wind farm, which was first ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.81 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 26.27 (-1.8%), 50d 26.72 (-3.4%), 200d 27.44 (-5.9%); 50d below 200d
Momentum: RSI(14) 37.3 | MACD -0.224 vs signal -0.211 (histogram -0.013)
Returns: 1d +0.1% | 5d -0.6% | 1m -1.3% | 3m -9.6%
52-week range: 25.44 - 29.49 (now 9.1% of the way up)
Volatility: ATR(14) 0.25 (1.0% of price) | annualised 20d 12.0%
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
Three-year record: +10.2% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 712.29M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [DBC - Invesco DB Commodity Index Tracking Fund ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c25b08447759f6446a3839a3433&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fDBC%2fdividends%2fdividend-growth&c=12110796109242175452&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [商品指数ETF-PowerShares DB收涨0.55%，成交额1450.63万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c25b08447759f6446a3839a3433&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyauh0951470.shtml&c=3701916915325021248&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，商品指数ETF-PowerShares DB（DBC）收涨0.55%，报28.46美元，成交额1450.63万美元，市值14.57亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.67 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 29.24 (-1.9%), 50d 30.94 (-7.3%), 200d 30.19 (-5.0%); 50d above 200d
Momentum: RSI(14) 38.1 | MACD -0.561 vs signal -0.601 (histogram 0.040)
Returns: 1d +0.7% | 5d +1.0% | 1m -2.2% | 3m -12.8%
52-week range: 22.36 - 34.10 (now 53.7% of the way up)
Volatility: ATR(14) 0.43 (1.5% of price) | annualised 20d 18.9%
Volume: 0.02x the 20-day average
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
Three-year record: +12.7% a year | beta to the market 1.09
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
Direction: money going out (1 month)
Share count change: 1 week: +0.9% (13.96M) over 10d | 1 month: -16.0% (-300.39M) over 31d | 3 months: +1.3% (20.05M) over 90d
Shares outstanding: 55.15M | fund size: 1.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EMB Holds $89.08 Support, Eyes $90.93 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c248a3a470fb3c8a30e9fe6ad02&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f52%2fLiquidity_Mapping_Around_EMB_Price_Events_122126111801_1797869882.html&c=2016989213665787075&mkt=en-us)  
  <sub>Stock Traders Daily, 30h ago</sub>  
  EMB held long-term support at $89.08 on Dec 3 and is moving toward resistance at $90.93. Mixed signals across timeframes. Dec 21 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.80 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 90.14 (-0.4%), 50d 90.94 (-1.3%), 200d 93.85 (-4.3%); 50d below 200d
Momentum: RSI(14) 40.3 | MACD -0.330 vs signal -0.343 (histogram 0.013)
Returns: 1d +0.1% | 5d -0.3% | 1m -0.1% | 3m -3.1%
52-week range: 89.69 - 97.74 (now 1.4% of the way up)
Volatility: ATR(14) 0.36 (0.4% of price) | annualised 20d 5.3%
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
Share count change: 1 week: +0.2% (28.27M) over 7d | 1 month: -0.5% (-64.19M) over 31d | 3 months: -6.6% (-953.29M) over 90d
Shares outstanding: 149.29M | fund size: 13.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [HYGM - Amplify HYG High Yield 10% Target Income ETF Dividend History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c229a9d4a3f8c8956dbbc728e53&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fHYGM%2fdividends%2fhistory&c=16425976477863512748&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c229a9d4a3f8c8956dbbc728e53&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [HYG Holds $75.54 Support, Eyes $76.52 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c229a9d4a3f8c8956dbbc728e53&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f20%2fPrice-Driven_Insight_from_HYG_for_Rule-Based_Strategy_122226072001_1797942002.html&c=8890211595012064741&mkt=en-us)  
  <sub>Stock Traders Daily, 10h ago</sub>  
  HYG held long-term support at $75.54 on Dec 17 and is moving toward resistance at $76.52. Mixed signals across timeframes. Dec 21 analysis.
- [iShares Interest Rate Hedged High Yield Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c229a9d4a3f8c8956dbbc728e53&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dHYGH%3aNYS&c=14268048453760237085&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [债券指数ETF-iShares iBoxx高收益公司债收涨0.16%，成交额25.89亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c229a9d4a3f8c8956dbbc728e53&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwnh2769308.shtml&c=13712400818295475374&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，债券指数ETF-iShares iBoxx高收益公司债（HYG）收涨0.16%，报76.16美元，成交额25.89亿美元，市值179.81亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.10 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 76.25 (-0.2%), 50d 76.73 (-0.8%), 200d 78.77 (-3.4%); 50d below 200d
Momentum: RSI(14) 41.5 | MACD -0.199 vs signal -0.225 (histogram 0.027)
Returns: 1d -0.1% | 5d +0.0% | 1m -0.3% | 3m -2.6%
52-week range: 75.95 - 81.18 (now 2.8% of the way up)
Volatility: ATR(14) 0.25 (0.3% of price) | annualised 20d 3.4%
Volume: 0.03x the 20-day average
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
Share count change: 1 week: -0.1% (-21.60M) over 10d | 1 month: -1.3% (-231.01M) over 31d | 3 months: +10.7% (1.67B) over 90d
Shares outstanding: 228.38M | fund size: 17.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [IEF Rejected at $91.40 Resistance, $90.00 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c18cb644331bea00f259fb06b83&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f150%2fIEF_and_the_Role_of_Price-Sensitive_Allocations_122226092002_1797949203.html&c=11876343348993530202&mkt=en-us)  
  <sub>Stock Traders Daily, 8h ago</sub>  
  IEF was rejected at long-term resistance of $91.40 on Dec 16 and is moving toward support at $90.00. Mixed signals across timeframes. Dec 21 analysis.
- [债券指数ETF-iShares Barclays 7-10年收跌0.25%，成交额7.34亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c18cb644331bea00f259fb06b83&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwnk1039908.shtml&c=8803016853346593794&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，债券指数ETF-iShares Barclays 7-10年（IEF）收跌0.25%，报90.72美元，成交额7.34亿美元，市值452.6亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.77 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 91.26 (-0.5%), 50d 91.03 (-0.3%), 200d 92.91 (-2.3%); 50d below 200d
Momentum: RSI(14) 44.5 | MACD 0.025 vs signal 0.106 (histogram -0.081)
Returns: 1d +0.1% | 5d -1.5% | 1m -1.0% | 3m +0.6%
52-week range: 88.92 - 97.99 (now 20.4% of the way up)
Volatility: ATR(14) 0.43 (0.5% of price) | annualised 20d 6.7%
Volume: 0.03x the 20-day average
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
Three-year record: +2.0% a year | beta to the market 1.20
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 40.2% of open interest (6,315,217 contracts)
Change on the week: +0.8% of open interest
Crowding: 22% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +0.4% (171.30M) over 10d | 1 month: +4.3% (1.89B) over 31d | 3 months: +8.5% (3.57B) over 90d
Shares outstanding: 500.11M | fund size: 45.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Exclusive Analysis: Jupiter's Amadeo Alentorn is the only AAA name as equities lean on trackers](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0816494bba874891f91eb99253&url=https%3a%2f%2fcitywire.com%2famericas%2fnews%2fexclusive-analysis-jupiters-amadeo-alentorn-is-the-only-aaa-name-as-equities-lean-on-trackers%2fa2506105&c=9578917445802389827&mkt=en-us)  
  <sub>Citywire, 27h ago</sub>  
  Only one AAA-rated manager appears outside fixed income in this year's IWM Awards portfolios. The AA names cluster in Europe and emerging markets, not in the US ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 266.02 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 268.58 (-1.0%), 50d 272.63 (-2.4%), 200d 280.24 (-5.1%); 50d below 200d
Momentum: RSI(14) 46.3 | MACD -2.633 vs signal -2.776 (histogram 0.143)
Returns: 1d -0.6% | 5d +3.7% | 1m +3.7% | 3m -5.6%
52-week range: 239.61 - 305.09 (now 40.3% of the way up)
Volatility: ATR(14) 4.65 (1.7% of price) | annualised 20d 19.5%
Volume: 0.07x the 20-day average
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
Three-year record: +11.8% a year | beta to the market 1.28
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
Weighted price target: +12.9% above the current prices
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
Contract: RUSSELL E-MINI - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 1.5% of open interest (546,907 contracts)
Change on the week: +3.6% of open interest
Crowding: 100% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 74.76B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c207733493fa613e94635e9e72c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-lqd-investment-grade-12percent-target-income-etf-us0321083265&c=15589836093763450372&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live Amplify LQD Investment Grade 12% Target Income ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c207733493fa613e94635e9e72c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c207733493fa613e94635e9e72c&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aASE&c=12206206231932164450&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [iShares Interest Rate Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c207733493fa613e94635e9e72c&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDH%3aPCQ%3aUSD&c=12530598095093284228&mkt=en-us)  
  <sub>Financial Times, 26h ago</sub>  
  The investment seeks to track the investment results of the BlackRock Interest Rate Hedged Corporate Bond Index. The index is designed to minimize the interest-rate risk exposure of a portfolio ...
- [债券指数ETF-iShares iBoxx投资级公司债收跌0.22%，成交额25.66亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c207733493fa613e94635e9e72c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwne8416960.shtml&c=4392579516667533375&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，债券指数ETF-iShares iBoxx投资级公司债（LQD）收跌0.22%，报102.97美元，成交额25.66亿美元，市值349.27亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.93 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 103.50 (-0.5%), 50d 103.58 (-0.6%), 200d 106.36 (-3.2%); 50d below 200d
Momentum: RSI(14) 40.8 | MACD -0.092 vs signal -0.031 (histogram -0.060)
Returns: 1d -0.0% | 5d -1.1% | 1m -0.7% | 3m -0.9%
52-week range: 101.83 - 111.72 (now 11.2% of the way up)
Volatility: ATR(14) 0.45 (0.4% of price) | annualised 20d 5.2%
Volume: 0.12x the 20-day average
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
Direction: money coming in (1 month)
Share count change: 1 week: +0.4% (146.21M) over 10d | 1 month: +4.6% (1.47B) over 31d | 3 months: +5.9% (1.87B) over 90d
Shares outstanding: 324.51M | fund size: 33.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is VOO still the best S&P 500 ETF to own in 2027? Here's my honest assessment.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c014bc74eb6a5d85465aa322275&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fis-voo-still-the-best-s-p-500-etf-to-own-in-2027-here-s-my-honest-assessment%2far-AA2k76ZY&c=4870781708804812471&mkt=en-us)  
  <sub>The Motley Fool on MSN, 12h ago</sub>  
  VOO has long been the go-to S&P 500 ETF, but it may no longer be the best fit for everyone.
- [The S&P 500 is flashing a stock market warning. Here's where I'd put my money in 2027.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c014bc74eb6a5d85465aa322275&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fthe-s-p-500-is-flashing-a-stock-market-warning-here-s-where-i-d-put-my-money-in-2027%2far-AA2k6ldA&c=16529617462744882732&mkt=en-us)  
  <sub>The Motley Fool on MSN, 15h ago</sub>  
  Even after the recent correction, S&P 500 concentration is still a risk. Here's how to invest to counter it in 2027.
- [The Tax-Loss Harvest Is Narrower Than the Selloff](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c014bc74eb6a5d85465aa322275&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-tax-loss-harvest-is-narrower-than-the-selloff-2612%2f&c=13132774818834314344&mkt=en-us)  
  <sub>ainvest, 20h ago</sub>  
  The 2026 selloff was concentrated in AI and technology, making tax-loss harvesting narrower than the headline S&P 500 decline suggests. At Dec.
- [Invesco S&P 500 Equal Weight ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c014bc74eb6a5d85465aa322275&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2finvesco-sp-500-equal-weight-etf-us46137v3574&c=5894999161258811497&mkt=en-us)  
  <sub>Insider, 22h ago</sub>  
  Live Invesco S&P 500 Equal Weight ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Monday’s Charts – The S&P 500 Stops Just Short of Its 200-DMA as the VIX Falls to Its Lowest Since Early November](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c014bc74eb6a5d85465aa322275&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2fmondays-charts-the-sp-500-stops-just-short-of-its-200-dma-as-the-vix-falls-to-its-lowest-since-early-november&c=9840966204337726437&mkt=en-us)  
  <sub>TheStreet Pro, 24h ago</sub>  
  The Nasdaq Composite and Nasdaq-100 closed above their 50-DMAs for the first time since October, while the S&P 500 stopped just short of its 200-DMA. The VIX fell to its lowest close since November 4, ...
- [A Fourth Straight Gain Erases the S&P 500’s December Loss as Megacaps Take the Lead](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c014bc74eb6a5d85465aa322275&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2fa-fourth-straight-gain-erases-the-sp-500s-december-loss-as-megacaps-take-the-lead&c=4448983103239754447&mkt=en-us)  
  <sub>TheStreet Pro, 24h ago</sub>  
  The S&P 500 rose 0.7% to turn positive for the month, with 10 of 11 sectors higher, as Alphabet and other megacaps offset a drop in chip-equipment stocks.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 214.48 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 215.26 (-0.4%), 50d 216.30 (-0.8%), 200d 210.55 (+1.9%); 50d above 200d
Momentum: RSI(14) 49.2 | MACD -1.013 vs signal -0.982 (histogram -0.031)
Returns: 1d -0.1% | 5d +3.4% | 1m +3.4% | 3m +1.5%
52-week range: 188.07 - 223.33 (now 74.9% of the way up)
Volatility: ATR(14) 2.98 (1.4% of price) | annualised 20d 15.8%
Volume: 0.05x the 20-day average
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
Three-year record: +12.6% a year | beta to the market 0.75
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
Ratings by weight: buy 55.1% | hold 44.9% | sell 0.0% (mean 2.42 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -5.3% above the current prices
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
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 6.7% of open interest (2,648,405 contracts)
Change on the week: -0.4% of open interest
Crowding: 98% percentile over 52 weeks -- a crowded long by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: -0.1% (-143.13M) over 10d | 1 month: +2.7% (2.78B) over 31d | 3 months: +2.8% (2.86B) over 90d
Shares outstanding: 488.42M | fund size: 104.75B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares 1-3 Year Treasury Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c15056b41c69c5ebccba98224ae&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-1-3-year-treasury-bond-etf-us4642874576&c=10462755531876775137&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live iShares 1-3 Year Treasury Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [债券指数ETF-iShares Barclays 1-3年国收跌0.07%，成交额2.86亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c15056b41c69c5ebccba98224ae&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwne8418636.shtml&c=2946633675266768900&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，债券指数ETF-iShares Barclays 1-3年国（SHY）收跌0.07%，报81.05美元，成交额2.86亿美元，市值264.95亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.07 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 81.33 (-0.3%), 50d 81.38 (-0.4%), 200d 81.84 (-0.9%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -0.054 vs signal -0.025 (histogram -0.029)
Returns: 1d +0.0% | 5d -0.5% | 1m -0.7% | 3m -0.1%
52-week range: 81.05 - 83.18 (now 0.9% of the way up)
Volatility: ATR(14) 0.12 (0.2% of price) | annualised 20d 2.4%
Volume: 0.02x the 20-day average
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
Contract: UST 2Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 31.5% of open interest (3,991,698 contracts)
Change on the week: -2.1% of open interest
Crowding: 70% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.0% (-1.89M) over 10d | 1 month: -1.4% (-382.03M) over 31d | 3 months: +4.2% (1.09B) over 90d
Shares outstanding: 332.45M | fund size: 26.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Invesco 0-5 yr US TIPS ETF declares quarterly distribution of $0.3979](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1ee5dc473e908435ca7e2f1afb&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2finvesco-0-5-yr-us-tips-etf-declares-quarterly-distribution-of-03979%2far-AA2k4c50&c=14907340437129150097&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 29h ago</sub>  
  Payable Dec 28; for shareholders of record Dec 21; ex-div Dec 21. More on Invesco 0-5 Yr US TIPS ETF Seeking Alpha’s Quant Rating on Invesco 0-5 Yr US TIPS ETF Dividend scorecard for Invesco 0-5 Yr US ...
- [State Street SPDR Portfolio TIPS Index ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1ee5dc473e908435ca7e2f1afb&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-spdr-portfolio-tips-index-etf-us78464a6560&c=8679476136650955556&mkt=en-us)  
  <sub>Business Insider, 20h ago</sub>  
  Latest quote: 24.36-0.03 (-0.12%) No data available Try again later Snapshot Updated Dec 21, 2026 09:40:22 PM ET Historical Prices No data available Try again later ...
- [Corgi FTSE U.S. TIPS Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1ee5dc473e908435ca7e2f1afb&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fcorgi-ftse-us-tips-bond-etf-us21874m6545&c=7918340744047989990&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Latest quote: 24.80-0.03 (-0.12%) No data available Try again later Snapshot Updated Dec 21, 2026 04:25:07 PM ET Historical Prices No data available Try again later ...
- [iShares $ TIPS UCITS ETF USD (Acc)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1ee5dc473e908435ca7e2f1afb&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dIDTP%3aLSE%3aUSD&c=746593439453282799&mkt=en-us)  
  <sub>Financial Times, 30h ago</sub>  
  The investment objective of this Fund is to provide investors with a total return, taking into account both capital and income returns, which reflects the return of the Bloomberg US Government ...
- [How to start investing: 8 tips every millennial should know](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1ee5dc473e908435ca7e2f1afb&url=https%3a%2f%2fwww.msn.com%2fen-ae%2fmoney%2finvestment%2fhow-to-start-investing-8-tips-every-millennial-should-know%2far-AA2k4CKj&c=16912939576408421217&mkt=en-us)  
  <sub>Arabian Post on MSN, 25h ago</sub>  
  Millennials are no longer the young generation. Those born between 1981 and 1996 turn 30 to 45 in 2026, which puts them in a particularly demanding period of their financial lives: rent or a mortgage, ...
- [Amundi US TIPS UCITS ETF Acc](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1ee5dc473e908435ca7e2f1afb&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIPA%3aLSE%3aUSD&c=9503055235564820786&mkt=en-us)  
  <sub>FT Markets, 9h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.18 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 104.73 (-0.5%), 50d 105.27 (-1.0%), 200d 107.82 (-3.4%); 50d below 200d
Momentum: RSI(14) 39.3 | MACD -0.242 vs signal -0.204 (histogram -0.038)
Returns: 1d +0.1% | 5d -0.9% | 1m -1.5% | 3m -0.6%
52-week range: 103.90 - 111.88 (now 3.4% of the way up)
Volatility: ATR(14) 0.35 (0.3% of price) | annualised 20d 5.7%
Volume: 0.07x the 20-day average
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 40.2% of open interest (6,315,217 contracts)
Change on the week: +0.8% of open interest
Crowding: 22% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.4% (57.96M) over 10d | 1 month: -1.9% (-280.76M) over 31d | 3 months: -4.0% (-600.05M) over 90d
Shares outstanding: 136.84M | fund size: 14.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify TLT U.S. Treasury 12% Option Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1a56e34590a706869447ce9448&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-tlt-us-treasury-12percent-option-income-etf-us0321085161&c=9348989439065450400&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Amplify TLT U.S. Treasury 12% Option Income ETF price chart Latest quote: 19.09-0.07 (-0.37%) No data available Try again later Snapshot Updated Dec 21, 2026 04:30:00 PM ET Historical Prices No data ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.01 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 80.96 (-1.2%), 50d 80.82 (-1.0%), 200d 83.26 (-3.9%); 50d below 200d
Momentum: RSI(14) 42.6 | MACD -0.045 vs signal 0.104 (histogram -0.149)
Returns: 1d +0.0% | 5d -2.8% | 1m -1.8% | 3m -0.6%
52-week range: 77.11 - 90.82 (now 21.2% of the way up)
Volatility: ATR(14) 0.70 (0.9% of price) | annualised 20d 12.2%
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
Contract: ULTRA UST BOND - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 36.1% of open interest (2,514,347 contracts)
Change on the week: -0.5% of open interest
Crowding: 33% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.78B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [美元ETF-PowerShares DB收跌0.29%，成交额7482.82万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c2c6ae248389cc611d0bc648e33&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyaua8342854.shtml&c=20976858350252470&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，美元ETF-PowerShares DB（UUP）收跌0.29%，报29.69美元，成交额7482.82万美元，市值5.88亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.66 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 30.01 (-1.2%), 50d 29.50 (+0.5%), 200d 28.40 (+4.4%); 50d above 200d
Momentum: RSI(14) 44.5 | MACD 0.164 vs signal 0.232 (histogram -0.068)
Returns: 1d -0.1% | 5d -2.0% | 1m +0.1% | 3m +3.5%
52-week range: 26.47 - 30.50 (now 79.2% of the way up)
Volatility: ATR(14) 0.19 (0.6% of price) | annualised 20d 11.8%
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
Three-year record: +6.2% a year | beta to the market -13.21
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
Contract: USD INDEX - ICE FUTURES U.S. (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 2.6% of open interest (53,870 contracts)
Change on the week: -2.1% of open interest
Crowding: 73% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.4% (-2.04M) over 7d | 1 month: -1.4% (-6.51M) over 31d | 3 months: +52.2% (162.84M) over 90d
Shares outstanding: 16.02M | fund size: 475.02M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Global equity fund flows reveal a shift: Investors are looking beyond US stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0c638f4e06b69660135b2e1e97&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fglobal-equity-fund-flows-reveal-a-shift-investors-are-looking-beyond-us-stocks%2far-AA2k5c23&c=6778663727088925220&mkt=en-us)  
  <sub>Benzinga on MSN, 26h ago</sub>  
  Global equity investors are showing signs of broadening their exposure beyond Wall Street, with European stocks attracting substantial fresh capital even as U.S. equity funds recorded withdrawals in ...
- [Stoxx 600 Up 0.52%: Europe's Rally Is Real, Just Not in Dollars](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0c638f4e06b69660135b2e1e97&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fstoxx-600-up-0-point-52-percent-europes-rally-is-real-just-not-in-dollars-2612%2f&c=3650521510109984084&mkt=en-us)  
  <sub>ainvest, 29h ago</sub>  
  Stoxx Europe 600 rose 0.52% to 647.11, up 9% in 2026 euros, but the euro's 9% drop erased unhedged U.S. gains.
- [欧洲ETF-Vanguard MSCI收涨1.11%，成交额2.72亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c0c638f4e06b69660135b2e1e97&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwnk1042413.shtml&c=18287282680766282105&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，欧洲ETF-Vanguard MSCI（VGK）收涨1.11%，报83.54美元，成交额2.72亿美元，市值288.97亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 83.75 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 84.81 (-1.3%), 50d 86.30 (-3.0%), 200d 87.53 (-4.3%); 50d below 200d
Momentum: RSI(14) 43.3 | MACD -0.975 vs signal -0.859 (histogram -0.116)
Returns: 1d +0.2% | 5d +1.5% | 1m +1.4% | 3m -4.8%
52-week range: 79.18 - 93.19 (now 32.6% of the way up)
Volatility: ATR(14) 1.03 (1.2% of price) | annualised 20d 16.0%
Volume: 0.05x the 20-day average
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
Three-year record: +13.0% a year | beta to the market 0.85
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
Weighted price target: +25.1% above the current prices
Holdings read: ASML.AS, ROP.SW, HSBA.L, NOVN.SW, SHEL.L
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EAFE  - ICE FUTURES U.S. (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 0.8% of open interest (608,780 contracts)
Change on the week: -0.7% of open interest
Crowding: 70% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +1.1% (404.14M) over 10d | 1 month: -0.6% (-205.36M) over 31d | 3 months: -1.2% (-445.50M) over 90d
Shares outstanding: 436.55M | fund size: 36.56B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1107eb4367875de9bdf9adfafe&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 20h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.
- [新兴市场ETF-Vanguard MSCI收涨0.53%，成交额11.34亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c1107eb4367875de9bdf9adfafe&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwnh2763136.shtml&c=17814429012599162213&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，新兴市场ETF-Vanguard MSCI（VWO）收涨0.53%，报52.92美元，成交额11.34亿美元，市值1124.95亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.07 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 53.51 (-2.7%), 50d 55.12 (-5.5%), 200d 57.82 (-9.9%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -0.737 vs signal -0.743 (histogram 0.006)
Returns: 1d -1.6% | 5d +0.4% | 1m +2.9% | 3m -13.4%
52-week range: 50.62 - 61.44 (now 13.4% of the way up)
Volatility: ATR(14) 0.99 (1.9% of price) | annualised 20d 24.0%
Volume: 0.08x the 20-day average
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
Three-year record: +12.6% a year | beta to the market 0.77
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
Weighted price target: +62.3% above the current prices
Holdings read: 2330.TW, 0700.HK, 9988.HK, 2454.TW, 00939
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: MSCI EM INDEX - ICE FUTURES U.S. (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 1.4% of open interest (1,413,590 contracts)
Change on the week: -2.1% of open interest
Crowding: 8% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 73.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb34ca3407b966e9b8800184de2&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fglobal-x-msci-argentina-etf-us37950e2596&c=11280950104682063543&mkt=en-us)  
  <sub>Business Insider, 30h ago</sub>  
  Latest quote: 72.60 +0.56 (+0.78%) No data available Try again later Snapshot Updated Dec 21, 2026 11:59:01 AM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 73.94 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 69.82 (+5.9%), 50d 75.04 (-1.5%), 200d 87.94 (-15.9%); 50d below 200d
Momentum: RSI(14) 59.4 | MACD -0.474 vs signal -1.502 (histogram 1.028)
Returns: 1d +0.9% | 5d +6.2% | 1m +14.5% | 3m -18.8%
52-week range: 64.56 - 102.94 (now 24.4% of the way up)
Volatility: ATR(14) 1.79 (2.4% of price) | annualised 20d 22.6%
Volume: 0.09x the 20-day average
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
Three-year record: +12.8% a year | beta to the market 0.13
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
Weighted price target: +53.5% above the current prices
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
Share count change: 1 week: -3.7% (-20.97M) over 7d | 1 month: -21.3% (-146.49M) over 31d | 3 months: -16.9% (-109.97M) over 90d
Shares outstanding: 7.33M | fund size: 541.77M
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.45 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 110.91 (+0.5%), 50d 113.25 (-1.6%), 200d 121.30 (-8.1%); 50d below 200d
Momentum: RSI(14) 49.5 | MACD -0.051 vs signal -0.405 (histogram 0.354)
Returns: 1d -0.6% | 5d +1.9% | 1m +9.8% | 3m -10.7%
52-week range: 101.51 - 137.69 (now 27.5% of the way up)
Volatility: ATR(14) 2.30 (2.1% of price) | annualised 20d 31.6%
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
Three-year record: +28.2% a year | beta to the market 0.90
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
Weighted price target: +31.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 284.20M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming EIS)

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EPOL Breaks Below $40.81 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb09f854aeb9435301a32bd9635&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f39%2fPrecision_Trading_with_Ishares_Msci_Poland_Etf_EPOL_Risk_Zones_122126122402_1797873842.html&c=7131947839475269601&mkt=en-us)  
  <sub>Stock Traders Daily, 29h ago</sub>  
  EPOL broke below long-term support at $40.81 on Dec 8; that level now acts as resistance. Mixed signals across timeframes. Dec 21 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.56 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 40.38 (-2.0%), 50d 42.28 (-6.4%), 200d 41.12 (-3.8%); 50d above 200d
Momentum: RSI(14) 42.1 | MACD -0.925 vs signal -0.915 (histogram -0.009)
Returns: 1d -0.5% | 5d +3.0% | 1m -0.7% | 3m -11.2%
52-week range: 34.48 - 45.76 (now 45.1% of the way up)
Volatility: ATR(14) 0.77 (2.0% of price) | annualised 20d 28.5%
Volume: 0.02x the 20-day average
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
Three-year record: +26.5% a year | beta to the market 0.89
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
Weighted price target: +14.0% above the current prices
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
Share count change: 1 week: +1.4% (18.00M) over 7d | 1 month: +33.3% (321.78M) over 31d | 3 months: +70.6% (532.79M) over 90d
Shares outstanding: 32.55M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [澳大利亚ETF-iShares MSCI收涨1.18%，成交额1.08亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c8c51f34b9d9fa8f9a61a8e3c1b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyauh0955014.shtml&c=6803399307343850229&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，澳大利亚ETF-iShares MSCI（EWA）收涨1.18%，报26.48美元，成交额1.08亿美元，市值11.76亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.58 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 27.44 (-3.1%), 50d 28.31 (-6.1%), 200d 28.80 (-7.7%); 50d below 200d
Momentum: RSI(14) 38.9 | MACD -0.603 vs signal -0.489 (histogram -0.114)
Returns: 1d +0.4% | 5d +2.4% | 1m -0.6% | 3m -6.3%
52-week range: 25.60 - 30.43 (now 20.3% of the way up)
Volatility: ATR(14) 0.42 (1.6% of price) | annualised 20d 22.9%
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
Three-year record: +7.2% a year | beta to the market 0.96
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
Weighted price target: -4.7% above the current prices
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
Share count change: 1 week: +6.2% (72.67M) over 10d | 1 month: +2.5% (30.14M) over 31d | 3 months: +1.9% (23.36M) over 90d
Shares outstanding: 47.05M | fund size: 1.25B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Canada ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c895e004b6db2d9b7aa7d5b79cb&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-canada-etf-us4642865095&c=5831857821723746335&mkt=en-us)  
  <sub>Business Insider, 26h ago</sub>  
  Latest quote: 56.93 +0.39 (+0.68%) No data available Try again later Snapshot Updated Dec 21, 2026 03:34:01 PM ET Historical Prices No data available Try again later ...
- [EWC Breaks Below $57.36 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c895e004b6db2d9b7aa7d5b79cb&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f9%2fBehavioral_Patterns_of_EWC_and_Institutional_Flows_122126021601_1797880562.html&c=2813456206301836837&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWC broke below long-term support at $57.36 on Dec 10; that level now acts as resistance. Mixed signals across timeframes. Dec 21 analysis.
- [World Markets Watchlist: December 21, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c895e004b6db2d9b7aa7d5b79cb&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979573-world-markets-watchlist-december-21-2026&c=15466618605917123499&mkt=en-us)  
  <sub>Seeking Alpha, 19h ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the United States, the TSX from Canada, the FTSE 100 from England, the ...
- [加拿大ETF-iShares MSCI开盘上涨0.30%，报56.71美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c895e004b6db2d9b7aa7d5b79cb&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-21%2fdoc-inkexfqn8589498.shtml&c=909844870073519279&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  加拿大ETF-iShares MSCI（EWC）周一美股开盘上涨0.30%，报56.71美元。加拿大ETF-iShares MSCI当前市值约为73.86亿美元。 此前一个交易日，加拿大ETF-iShares MSCI收盘上涨0.86%，报56.54美元。过去5个交易日，加拿大ETF-iShares MSCI累计上涨1.24%。年初至今，加拿大ETF-iShares MSCI累计上涨5.76%。
- [加拿大ETF-iShares MSCI收涨0.74%，成交额1.11亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c895e004b6db2d9b7aa7d5b79cb&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyaua8299233.shtml&c=14516024770005727936&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，加拿大ETF-iShares MSCI（EWC）收涨0.74%，报56.96美元，成交额1.11亿美元，市值74.33亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 57.11 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 57.35 (-0.4%), 50d 58.89 (-3.0%), 200d 58.67 (-2.7%); 50d above 200d
Momentum: RSI(14) 46.4 | MACD -0.624 vs signal -0.641 (histogram 0.016)
Returns: 1d +0.3% | 5d +2.7% | 1m +4.0% | 3m -4.3%
52-week range: 53.21 - 62.64 (now 41.4% of the way up)
Volatility: ATR(14) 0.81 (1.4% of price) | annualised 20d 16.9%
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
Three-year record: +18.5% a year | beta to the market 0.71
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
Weighted price target: +11.1% above the current prices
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
Share count change: 1 week: +1.9% (144.72M) over 10d | 1 month: +0.6% (45.13M) over 31d | 3 months: +19.2% (1.24B) over 90d
Shares outstanding: 135.49M | fund size: 7.74B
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.97 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 50.35 (-0.8%), 50d 51.07 (-2.2%), 200d 51.18 (-2.4%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -0.566 vs signal -0.491 (histogram -0.075)
Returns: 1d +0.2% | 5d +3.6% | 1m +3.1% | 3m -2.6%
52-week range: 46.79 - 54.72 (now 40.1% of the way up)
Volatility: ATR(14) 0.74 (1.5% of price) | annualised 20d 19.5%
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
Three-year record: +11.1% a year | beta to the market 1.10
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
Weighted price target: +7.1% above the current prices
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
Share count change: 1 week: +3.3% (47.81M) over 10d | 1 month: +34.1% (375.64M) over 31d | 3 months: +99.5% (737.08M) over 90d
Shares outstanding: 29.58M | fund size: 1.48B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWG Holds $39.35 Support, Eyes $41.69 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c74b6544f42b5c294fbd68fa0c5&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f11%2fEWG_Volatility_Zones_as_Tactical_Triggers_122126022002_1797880803.html&c=11344726158069470677&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWG held long-term support at $39.35 on Dec 18 and is moving toward resistance at $41.69. Bullish signals across all timeframes. Dec 21 analysis.
- [德国ETF-iShares MSCI收涨1.52%，成交额2185.44万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c74b6544f42b5c294fbd68fa0c5&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyaua8322104.shtml&c=2462603026325032028&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，德国ETF-iShares MSCI（EWG）收涨1.52%，报39.96美元，成交额2185.44万美元，市值19.18亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.19 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 40.01 (+0.5%), 50d 41.04 (-2.1%), 200d 41.79 (-3.8%); 50d below 200d
Momentum: RSI(14) 49.3 | MACD -0.455 vs signal -0.509 (histogram 0.054)
Returns: 1d +0.6% | 5d +3.5% | 1m +2.6% | 3m -4.0%
52-week range: 38.08 - 44.59 (now 32.5% of the way up)
Volatility: ATR(14) 0.55 (1.4% of price) | annualised 20d 16.8%
Volume: 0.03x the 20-day average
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
Three-year record: +12.5% a year | beta to the market 0.90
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
Weighted price target: +19.3% above the current prices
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
Shares outstanding: 79.50M | fund size: 3.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [意大利ETF-iShares MSCI收涨1.89%，成交额876.92万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c7e74fa4f849d5caaa63836ccac&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyaue2671815.shtml&c=18126000194926740700&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，意大利ETF-iShares MSCI（EWI）收涨1.89%，报54.57美元，成交额876.92万美元，市值11.5亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.01 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 54.91 (+0.2%), 50d 55.90 (-1.6%), 200d 58.16 (-5.4%); 50d below 200d
Momentum: RSI(14) 49.2 | MACD -0.655 vs signal -0.664 (histogram 0.009)
Returns: 1d +0.8% | 5d +4.0% | 1m +2.1% | 3m -8.3%
52-week range: 50.70 - 63.35 (now 34.1% of the way up)
Volatility: ATR(14) 0.87 (1.6% of price) | annualised 20d 22.3%
Volume: 0.03x the 20-day average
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
Three-year record: +21.4% a year | beta to the market 0.89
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
Share count change: 1 week: +2.6% (26.80M) over 10d | 1 month: -10.1% (-119.40M) over 31d | 3 months: +2.9% (30.49M) over 90d
Shares outstanding: 19.39M | fund size: 1.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Is WisdomTree Japan Hedged Equity ETF (DXJ) a strong ETF right now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-wisdomtree-japan-hedged-equity-etf-dxj-a-strong-etf-right-now%2far-AA2k7n5b&c=14428865736634222057&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The WisdomTree Japan Hedged Equity ETF (DXJ) made its debut on 06/16/2006, and is a smart beta exchange traded fund that provides broad exposure to the Asia-Pacific (Developed) ETFs category of the ...
- [Japan's $22 Billion FX Windfall Is a Currency Carry Trade, and It Is Shrinking](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapans-22-billion-fx-windfall-is-a-currency-carry-trade-and-it-is-shrinking-2612%2f&c=10860510654907224553&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Japan's foreign-exchange special account is likely to produce about ¥3.5 trillion of surplus this fiscal year — roughly $21.6 billion at ¥161.7 to the dollar — Bloomberg reported, citing people ...
- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 19h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Japan Inc's $160bn Bond Binge Is Not the Yen Bet It Looks Like](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjapan-incs-160bn-bond-binge-is-not-the-yen-bet-it-looks-like-2612%2f&c=18015603570729504369&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  Japan's record $160.4B foreign-currency bond sales in 2026 are mostly bank funding, not a clear unhedged yen bet, with the swap share undisclosed.
- [Asia equities mostly lower as investors weigh RBA minutes, China growth upgrade; US PCE eyed](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685545-asia-equities-mostly-lower-as-investors-weigh-rba-minutes-china-growth-upgrade-us-pce-eyed&c=3663491642434281295&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  Asian equities traded mostly lower on Tuesday as investors digested hawkish signals from the Reserve Bank of Australia and awaited key U.S. inflation data. Japan’s Nikkei 225 (NKY:IND) fell 0.47% to ...
- [EWJ Breaks Above $88.91 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f14%2fEWJ_Movement_Within_Algorithmic_Entry_Frameworks_122126022402_1797881043.html&c=10099637979798335183&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWJ broke above long-term resistance at $88.91; that level now acts as support. Mixed signals across timeframes. Dec 21 analysis.
- [日本ETF-iShares MSCI收涨0.91%，成交额2.43亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6aa4e9485c8b39a134df419b7a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwne8419491.shtml&c=10251755783465323330&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，日本ETF-iShares MSCI（EWJ）收涨0.91%，报89.44美元，成交额2.43亿美元，市值226.06亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.31 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 88.69 (+0.7%), 50d 90.83 (-1.7%), 200d 91.92 (-2.8%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -0.683 vs signal -0.958 (histogram 0.276)
Returns: 1d -0.1% | 5d +5.1% | 1m +7.0% | 3m -8.0%
52-week range: 80.46 - 99.32 (now 46.9% of the way up)
Volatility: ATR(14) 1.46 (1.6% of price) | annualised 20d 22.6%
Volume: 0.07x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.63 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +18.5% above the current prices
Holdings read: 8306.T, 7203.T, 6758.T, 6501.T, 6098.T
Recent rating changes among them: none reported
```

</details>

<details><summary><b>Buying and selling by company insiders</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

```text
Contract: NIKKEI STOCK AVERAGE YEN DENOM - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 9.3% of open interest (21,442 contracts)
Change on the week: -0.5% of open interest
Crowding: 70% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.6% (-373.07M) over 10d | 1 month: -2.4% (-582.66M) over 31d | 3 months: +12.3% (2.58B) over 90d
Shares outstanding: 263.15M | fund size: 23.50B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c78e99d4b9b98df2968b6c6b71b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Business Insider, 20h ago</sub>  
  Latest quote: 61.27-0.27 (-0.44%) No data available Try again later Snapshot Updated Dec 21, 2026 09:15:08 PM ET Historical Prices No data available Try again later ...
- [EWL Holds $60.48 Support, Eyes $63.25 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c78e99d4b9b98df2968b6c6b71b&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f17%2fWhy_EWL_Price_Action_Is_Critical_for_Tactical_Trading_122126023001_1797881402.html&c=4893977344766577647&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWL held long-term support at $60.48 on Dec 16 and is moving toward resistance at $63.25. Mixed signals across timeframes. Dec 21 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.08 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 62.53 (-0.7%), 50d 63.18 (-1.7%), 200d 61.92 (+0.3%); 50d above 200d
Momentum: RSI(14) 47.4 | MACD -0.613 vs signal -0.514 (histogram -0.099)
Returns: 1d +0.9% | 5d +2.6% | 1m +0.4% | 3m +2.8%
52-week range: 56.31 - 66.56 (now 56.3% of the way up)
Volatility: ATR(14) 0.71 (1.1% of price) | annualised 20d 15.9%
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
Three-year record: +11.2% a year | beta to the market 0.79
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
Weighted price target: +3.8% above the current prices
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.27 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 60.60 (+1.1%), 50d 62.82 (-2.5%), 200d 65.02 (-5.8%); 50d below 200d
Momentum: RSI(14) 49.7 | MACD -0.695 vs signal -0.928 (histogram 0.233)
Returns: 1d +0.1% | 5d +3.4% | 1m +0.8% | 3m -10.7%
52-week range: 55.33 - 71.61 (now 36.5% of the way up)
Volatility: ATR(14) 1.02 (1.7% of price) | annualised 20d 24.7%
Volume: 0.18x the 20-day average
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
Three-year record: +14.1% a year | beta to the market 1.11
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
Weighted price target: +48.6% above the current prices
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
Shares outstanding: 5.55M | fund size: 340.05M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWP Breaks Below $55.80 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c82aa90465792cc0c9334c56589&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f22%2fEWP_Price_Dynamics_and_Execution-Aware_Positioning_122126023602_1797881763.html&c=230324022434129605&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWP broke below long-term support at $55.80 on Dec 10; that level now acts as resistance. Mixed signals across timeframes. Dec 21 analysis.
- [西班牙ETF-iShares MSCI收涨1.44%，成交额1441.88万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c82aa90465792cc0c9334c56589&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyatx7273154.shtml&c=679890777522300970&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，西班牙ETF-iShares MSCI（EWP）收涨1.44%，报54.8美元，成交额1441.88万美元，市值18.62亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.16 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 56.05 (-1.6%), 50d 57.21 (-3.6%), 200d 58.17 (-5.2%); 50d below 200d
Momentum: RSI(14) 43.1 | MACD -0.921 vs signal -0.807 (histogram -0.113)
Returns: 1d +0.7% | 5d +2.5% | 1m -0.5% | 3m -8.6%
52-week range: 51.63 - 63.23 (now 30.4% of the way up)
Volatility: ATR(14) 0.83 (1.5% of price) | annualised 20d 19.7%
Volume: 0.12x the 20-day average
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
Three-year record: +25.5% a year | beta to the market 0.80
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
Ratings by weight: buy 43.2% | hold 56.8% | sell 0.0% (mean 2.27 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +12.8% above the current prices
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
Shares outstanding: 37.35M | fund size: 2.06B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWT Breaks Below $84.13 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9a301d4d239dc6f697d9beb03d&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f34%2fPrecision_Trading_with_Ishares_Msci_Taiwan_Etf_EWT_Risk_Zones_122126024201_1797882122.html&c=3742185075288693259&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWT broke below long-term support at $84.13 on Dec 4; that level now acts as resistance. Mixed signals across timeframes. Dec 21 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.46 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 83.96 (-10.1%), 50d 93.04 (-18.9%), 200d 96.28 (-21.6%); 50d below 200d
Momentum: RSI(14) 39.2 | MACD -4.601 vs signal -4.324 (histogram -0.276)
Returns: 1d -4.6% | 5d +6.4% | 1m +0.9% | 3m -32.9%
52-week range: 61.98 - 118.00 (now 24.1% of the way up)
Volatility: ATR(14) 4.34 (5.7% of price) | annualised 20d 74.5%
Volume: 0.09x the 20-day average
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
Three-year record: +25.5% a year | beta to the market 1.42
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
Weighted price target: +62.4% above the current prices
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
Share count change: 1 week: +4.3% (339.28M) over 10d | 1 month: -17.0% (-1.69B) over 31d | 3 months: +3.6% (283.85M) over 90d
Shares outstanding: 109.01M | fund size: 8.23B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [UK House Prices Set to Drop, Youth Jobs Crisis to Persist Through 2027: CEOs](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c72533f480fa0b750761490ccfb&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fuk-house-prices-set-to-drop-youth-jobs-crisis-to-persist-through-2027-ceos-2612%2f&c=1182040002059641547&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  CEOs of major UK companies expect lower house prices and persistent youth unemployment through 2027, but the article argues these are separate risks; ...
- [World Markets Watchlist: December 21, 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c72533f480fa0b750761490ccfb&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979573-world-markets-watchlist-december-21-2026&c=15466618605917123499&mkt=en-us)  
  <sub>Seeking Alpha, 19h ago</sub>  
  Our global markets watchlist tracks nine prominent indexes from economies around the world. The list includes the S&P 500 from the United States, the TSX from Canada, the FTSE 100 from England, the ...
- [英国ETF-iShares MSCI收涨0.94%，成交额5244.97万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c72533f480fa0b750761490ccfb&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyaua8311118.shtml&c=6558334490626138646&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，英国ETF-iShares MSCI（EWU）收涨0.94%，报45.32美元，成交额5244.97万美元，市值37.48亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 45.52 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 46.34 (-1.8%), 50d 46.95 (-3.0%), 200d 46.96 (-3.1%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.532 vs signal -0.384 (histogram -0.149)
Returns: 1d +0.4% | 5d +1.8% | 1m +1.7% | 3m -3.3%
52-week range: 43.79 - 49.39 (now 30.9% of the way up)
Volatility: ATR(14) 0.61 (1.3% of price) | annualised 20d 18.8%
Volume: 0.04x the 20-day average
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
Three-year record: +15.7% a year | beta to the market 0.68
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
Weighted price target: +19.4% above the current prices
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
Share count change: 1 week: +4.2% (149.46M) over 10d | 1 month: -2.1% (-77.90M) over 31d | 3 months: +0.8% (29.76M) over 90d
Shares outstanding: 80.58M | fund size: 3.67B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Mexico ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ca143ee498da0efca89aa745c26&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2feww&c=16494022228612693454&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [EWW Breaks Below $69.36 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ca143ee498da0efca89aa745c26&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f40%2fTechnical_Reactions_to_EWW_Trends_in_Macro_Strategies_122126025001_1797882602.html&c=10612405642333441485&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWW broke below long-term support at $69.36; that level now acts as resistance. Mixed signals across timeframes. Dec 21 analysis.
- [墨西哥投资指数ETF-iShares MSCI收涨1.03%，成交额6507.28万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ca143ee498da0efca89aa745c26&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyaue2669394.shtml&c=1624961335000378047&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，墨西哥投资指数ETF-iShares MSCI（EWW）收涨1.03%，报69.59美元，成交额6507.28万美元，市值13.99亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 69.65 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 71.18 (-2.1%), 50d 73.61 (-5.4%), 200d 75.30 (-7.5%); 50d below 200d
Momentum: RSI(14) 41.1 | MACD -1.479 vs signal -1.355 (histogram -0.124)
Returns: 1d +0.1% | 5d +2.6% | 1m -3.5% | 3m -5.1%
52-week range: 67.05 - 81.23 (now 18.4% of the way up)
Volatility: ATR(14) 1.36 (1.9% of price) | annualised 20d 22.7%
Volume: 0.07x the 20-day average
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
Three-year record: +4.4% a year | beta to the market 0.86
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 18.90M | fund size: 1.32B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [EWY: The Opportunity To Buy The Memory Market Thesis At A Discount](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979511-ewy-the-opportunity-to-buy-the-memory-market-thesis-at-a-discount&c=10795394793664391593&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  EWY's main competitor is the Franklin FTSE South Korea ETF ( FLKR ). FLKR has $1.7 billion in assets under management and a 0.09% expense ratio. The overlap is high, 81%; however, EWY has more ...
- [KORU: Why South Korea Stocks Could Stabilize In 2027 (Rating Upgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979507-koru-why-south-korea-stocks-could-stabilize-in-2027-upgrade&c=12301498823215256903&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  KORU's 66% slide and the KOSPI's 3x earnings valuation may support 2027 stabilization, while cyclical earnings and 3x daily leverage pose risks.
- [BlackRock's Korea-focused ETF selling adds to won volatility](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2fwww.koreaherald.com%2farticle%2f10976149&c=14030429001403086650&mkt=en-us)  
  <sub>The Korea Herald, 32h ago</sub>  
  BlackRock's sales of South Korean shares to fund year-end distributions of about $2.35 billion from its Korea-focused exchange-traded fund have increased pressu ...
- [iShares MSCI South Korea ETF (EWY)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWY%2fseasonality%2f&c=12377422800850194325&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live iShares MSCI South Korea ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Seoul's year-end menu widens, chips still the main course](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2fwww.ajupress.com%2fview%2f20261222170538342&c=13156646939874589445&mkt=en-us)  
  <sub>Aju Press, 19h ago</sub>  
  More stocks rose than fell on South Korea’s main bourse Tuesday. But two of the losers were Samsung Electronics and SK hynix, and the benchmark KOSPI sank 2.21 percent.Investors are developing a taste ...
- [EWY Breaks Below $127.20 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c96dfae4919bc01c8969f81a415&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f43%2fEWY_Risk_Channels_and_Responsive_Allocation_122126025202_1797882723.html&c=16296201327334025391&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWY broke below long-term support at $127.20; that level now acts as resistance. Mixed signals across timeframes. Dec 21 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 123.43 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 137.76 (-10.4%), 50d 143.88 (-14.2%), 200d 164.53 (-25.0%); 50d below 200d
Momentum: RSI(14) 39.4 | MACD -5.603 vs signal -4.107 (histogram -1.496)
Returns: 1d -3.1% | 5d +3.4% | 1m +0.1% | 3m -33.5%
52-week range: 91.75 - 219.20 (now 24.9% of the way up)
Volatility: ATR(14) 6.59 (5.3% of price) | annualised 20d 76.6%
Volume: 0.08x the 20-day average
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
Three-year record: +34.9% a year | beta to the market 2.70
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
Share count change: 1 week: +11.5% (2.10B) over 10d | 1 month: -0.9% (-184.41M) over 31d | 3 months: +8.5% (1.60B) over 90d
Shares outstanding: 165.34M | fund size: 20.41B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Brazil ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9dffc64f7683dff8651adc8234&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-brazil-etf-us4642864007&c=13141490501046829478&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 29.68-0.45 (-1.49%) No data available Try again later Snapshot Updated Dec 22, 2026 09:07:01 AM ET Historical Prices No data available Try again later ...
- [EWZ Breaks Above $30.00 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9dffc64f7683dff8651adc8234&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f52%2fDiscipline_and_Rules-Based_Execution_in_EWZ_Response_122126025401_1797882842.html&c=9512228085978584798&mkt=en-us)  
  <sub>Stock Traders Daily, 27h ago</sub>  
  EWZ broke above long-term resistance at $30.00; that level now acts as support. Bullish signals across all timeframes. Dec 21 analysis.
- [Reforma tributária pode consumir até 32% da folga fiscal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9dffc64f7683dff8651adc8234&url=https%3a%2f%2fwww.spacemoney.com.br%2feconomia%2fmacroeconomia%2freforma-tributaria-adiamento-margem-fiscal-2027%2f&c=10256886095698691972&mkt=en-us)  
  <sub>SpaceMoney, 10h ago</sub>  
  O adiamento para 1º de março de uma nova etapa da Reforma Tributária pode comprometer entre 25% e 32% da margem fiscal disponível para o governo Lula em 2027. Segundo o Monitor do Mercado, a postergaç ...
- [巴西ETF-iShares MSCI收涨1.52%，成交额5.92亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9dffc64f7683dff8651adc8234&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyatx7252210.shtml&c=11926779226426696184&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，巴西ETF-iShares MSCI（EWZ）收涨1.52%，报30.13美元，成交额5.92亿美元，市值75.91亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [Ibovespa sobe com blue chips e exterior favorável, apesar de giro fraco](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9dffc64f7683dff8651adc8234&url=https%3a%2f%2feconomia.uol.com.br%2fnoticias%2festadao-conteudo%2f2026%2f12%2f21%2fibovespa-sobe-com-blue-chips-e-exterior-favoravel-apesar-de-giro-fraco.htm&c=11676974081425236335&mkt=en-us)  
  <sub>UOL Economia, 25h ago</sub>  
  O Ibovespa fechou o pregão desta segunda-feira, 21, perto das máximas do dia, acima dos 167 mil pontos (+1,41%, aos 167.388,40 pontos), impulsionado pela valorização de ações de maior peso no índice, ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.86 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 30.65 (-2.6%), 50d 33.24 (-10.1%), 200d 36.03 (-17.1%); 50d below 200d
Momentum: RSI(14) 42.3 | MACD -0.869 vs signal -0.975 (histogram 0.106)
Returns: 1d -0.9% | 5d +4.0% | 1m +4.6% | 3m -20.1%
52-week range: 28.54 - 43.54 (now 8.8% of the way up)
Volatility: ATR(14) 0.83 (2.8% of price) | annualised 20d 46.0%
Volume: 0.05x the 20-day average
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
Three-year record: +1.8% a year | beta to the market 0.76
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 5.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Africa ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cac9f0f4478a63f3013c61be7c5&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-south-africa-etf-us4642867802&c=6489756991578953506&mkt=en-us)  
  <sub>Insider, 31h ago</sub>  
  Live iShares MSCI South Africa ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.72 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 60.23 (-0.8%), 50d 62.41 (-4.3%), 200d 66.04 (-9.6%); 50d below 200d
Momentum: RSI(14) 45.1 | MACD -0.826 vs signal -0.891 (histogram 0.065)
Returns: 1d -0.6% | 5d +1.5% | 1m +6.2% | 3m -10.1%
52-week range: 56.26 - 81.60 (now 13.7% of the way up)
Volatility: ATR(14) 1.32 (2.2% of price) | annualised 20d 28.1%
Volume: 0.01x the 20-day average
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
Three-year record: +18.7% a year | beta to the market 1.15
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.96 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +29.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 471.79M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [GDX - VanEck Gold Miners ETF Dividend History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6782d14bffa830981723e2252c&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fGDX%2fdividends%2fhistory&c=1740111522567894580&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [He moved half his IRA into gold at 66. The allocation, not the gold price, was the mistake.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6782d14bffa830981723e2252c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fhe-moved-half-his-ira-into-gold-at-66-the-allocation-not-the-gold-price-was-the-mistake%2far-AA2k3dsJ&c=12713547076345408528&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 32h ago</sub>  
  Quick ReadGLD and IAU have each dropped about 16% this year, and a 50% gold stake forces a retiree to sell metal that pays no income.Newmont leads GDX at 12%, but miners add operating, debt and ...
- [Gold drops again as US 10-year Treasury yield rises to near two-week high](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6782d14bffa830981723e2252c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-drops-again-as-us-10-year-treasury-yield-rises-to-near-two-week-high%2far-AA2k4tai&c=5651561199864579242&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 24h ago</sub>  
  Gold futures fell Monday to the lowest since December 1 as the benchmark 10-year U.S. Treasury yield climbed back above 5% on bets the Federal Reserve will raise interest rates next year to tame ...
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6782d14bffa830981723e2252c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Gold Down As Global Rate Hikes Continue](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6782d14bffa830981723e2252c&url=https%3a%2f%2fwww.canadianminingreport.com%2fnews%2fcustom%2fgold-down-as-global-rate-hikes-continue&c=13213807728535689268&mkt=en-us)  
  <sub>canadianminingreport, 32h ago</sub>  
  Gold declined -1.8% to US$3,678/oz, as central bank hikes, an oil jump, strong US employment and import prices and a hawkish Fed raised concerns over inflation and rising rates, boosting the US$ and ...
- [Gold's trap: Less Fed pain, little Fed gain](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c6782d14bffa830981723e2252c&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685605-golds-trap-less-fed-pain-little-fed-gain&c=208190490884606957&mkt=en-us)  
  <sub>Seeking Alpha, 13h ago</sub>  
  Robin J. Brooks expects gold to recover modestly to $4,000 by end-2027; stronger risk appetite could embolden the Fed to hike rates three times.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.21 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 78.23 (-2.6%), 50d 80.51 (-5.3%), 200d 86.15 (-11.5%); 50d below 200d
Momentum: RSI(14) 44.3 | MACD -1.095 vs signal -0.975 (histogram -0.121)
Returns: 1d -0.3% | 5d -0.3% | 1m +11.4% | 3m -18.5%
52-week range: 68.40 - 115.84 (now 16.5% of the way up)
Volatility: ATR(14) 2.89 (3.8% of price) | annualised 20d 46.1%
Volume: 0.06x the 20-day average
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
Three-year record: +37.2% a year | beta to the market 0.94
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
Weighted price target: +22.5% above the current prices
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
Share count change: 1 week: +1.8% (436.72M) over 7d | 1 month: -4.1% (-1.02B) over 31d | 3 months: -0.5% (-123.03M) over 90d
Shares outstanding: 317.64M | fund size: 24.21B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [This e-commerce software stock is emerging as an unlikely AI winner](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c49e7504474b3d6ef5c10002cf0&url=https%3a%2f%2fwww.cnbc.com%2f2026%2f12%2f21%2fthis-e-commerce-software-stock-is-emerging-as-an-unlikely-ai-winner.html&c=12666315908125818851&mkt=en-us)  
  <sub>CNBC, 28h ago</sub>  
  Shopify is benefiting from AI-driven shopping and strong revenue growth as its stock approaches a potential technical breakout.
- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c49e7504474b3d6ef5c10002cf0&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 25h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 103.42 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 99.58 (+3.9%), 50d 102.00 (+1.4%), 200d 96.15 (+7.6%); 50d above 200d
Momentum: RSI(14) 56.7 | MACD 0.425 vs signal -0.426 (histogram 0.851)
Returns: 1d -1.1% | 5d +7.1% | 1m +12.8% | 3m -4.3%
52-week range: 74.67 - 112.67 (now 75.7% of the way up)
Volatility: ATR(14) 2.94 (2.8% of price) | annualised 20d 31.0%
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
Three-year record: +8.0% a year | beta to the market 1.15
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
Weighted price target: +19.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.29B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [What is a gold ETF, inflows hit ₹90.8 billion as demand shifts](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9370364edcac1d25bef4786bf3&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2feconomy%2fwhat-is-a-gold-etf-inflows-hit-90-8-billion-as-demand-shifts%2far-AA2k7nUd&c=4479818683174304738&mkt=en-us)  
  <sub>Newspoint on MSN, 14h ago</sub>  
  For generations, buying gold in India meant walking into a family jeweller’s showroom, inspecting bangles or coins, and bargaining over craftsmanship. That habit is steadily shifting. According to ...
- [VanEck India Growth Leaders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9370364edcac1d25bef4786bf3&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fglin&c=6673481507309444894&mkt=en-us)  
  <sub>Barron's, 25h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [Ethereum Price Today: ETH Holds Near $1,460 as Selling Pressure Persists](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9370364edcac1d25bef4786bf3&url=https%3a%2f%2fwww.cryptotimes.io%2f2026%2f12%2f22%2fethereum-price-today-eth-holds-near-1460-as-selling-pressure-persists%2f&c=1141320212780190249&mkt=en-us)  
  <sub>The Crypto Times, 17h ago</sub>  
  Ethereum trades near $1,460 as sellers hold control, Bitmine reaches 5% of ETH supply, and India's premium stands at 7.98% on December 22.
- [iShares MSCI India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9370364edcac1d25bef4786bf3&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-india-etf-us46429b5984&c=11751009680191422517&mkt=en-us)  
  <sub>Insider, 30h ago</sub>  
  Live iShares MSCI India ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Franklin FTSE India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c9370364edcac1d25bef4786bf3&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2ffranklin-ftse-india-etf-us35473p7693&c=9012242258267407008&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live Franklin FTSE India ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.13 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 52.91 (-1.5%), 50d 50.75 (+2.7%), 200d 49.15 (+6.1%); 50d above 200d
Momentum: RSI(14) 48.6 | MACD 0.456 vs signal 0.686 (histogram -0.230)
Returns: 1d -1.0% | 5d -2.1% | 1m -1.5% | 3m +8.5%
52-week range: 45.42 - 54.56 (now 73.4% of the way up)
Volatility: ATR(14) 0.53 (1.0% of price) | annualised 20d 12.9%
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
Three-year record: +3.4% a year | beta to the market 0.45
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
Weighted price target: +16.6% above the current prices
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
Share count change: 1 week: -1.2% (-93.95M) over 7d | 1 month: +27.6% (1.62B) over 31d | 3 months: +2.6% (192.84M) over 90d
Shares outstanding: 143.64M | fund size: 7.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the Select STOXX Europe Aerospace & Defense ETF (EUAD)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c4fb4ad476dacbcba040dcfd53d&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-select-stoxx-europe-aerospace-defense-etf-euad%2far-AA2k7n5c&c=2940762168538325716&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The Select STOXX Europe Aerospace & Defense ETF (EUAD) was launched on October 22, 2024, and is a passively managed exchange traded fund designed to offer broad exposure to the Industrials - Aerospace ...
- [iShares U.S. Aerospace & Defense ETF (ITA)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c4fb4ad476dacbcba040dcfd53d&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fITA%2fseasonality%2f&c=4927901233891336915&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 74.36 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 72.11 (+3.1%), 50d 70.63 (+5.3%), 200d 74.86 (-0.7%); 50d below 200d
Momentum: RSI(14) 58.8 | MACD 0.781 vs signal 0.613 (histogram 0.167)
Returns: 1d -0.4% | 5d +4.4% | 1m +12.4% | 3m +4.3%
52-week range: 66.17 - 84.41 (now 44.9% of the way up)
Volatility: ATR(14) 1.55 (2.1% of price) | annualised 20d 24.3%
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
Three-year record: +20.7% a year | beta to the market 0.99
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
Weighted price target: +13.5% above the current prices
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
Share count change: 1 week: +1.3% (158.12M) over 7d | 1 month: -8.6% (-1.15B) over 31d | 3 months: +156.8% (7.43B) over 90d
Shares outstanding: 163.65M | fund size: 12.17B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Transportation ETF (IYT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c51f6da4648a347a7c03d46766b&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fIYT%2fseasonality%2f&c=9881260513525589487&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [运输指数ETF-iShares收涨0.55%，成交额3177.31万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c51f6da4648a347a7c03d46766b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyauh0946098.shtml&c=4944496504324547362&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，运输指数ETF-iShares（IYT）收涨0.55%，报78.81美元，成交额3177.31万美元，市值19.54亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 78.70 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 80.57 (-2.3%), 50d 81.24 (-3.1%), 200d 82.05 (-4.1%); 50d below 200d
Momentum: RSI(14) 43.8 | MACD -1.094 vs signal -0.842 (histogram -0.252)
Returns: 1d -0.1% | 5d +2.6% | 1m +0.1% | 3m -1.3%
52-week range: 72.18 - 90.01 (now 36.6% of the way up)
Volatility: ATR(14) 1.52 (1.9% of price) | annualised 20d 22.4%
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
Three-year record: +6.7% a year | beta to the market 1.13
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
Weighted price target: +25.7% above the current prices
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
Share count change: 1 week: +1.4% (27.69M) over 10d | 1 month: +4.1% (79.26M) over 31d | 3 months: -6.1% (-131.84M) over 90d
Shares outstanding: 25.79M | fund size: 2.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the State Street SPDR S&P regional banking ETF (KRE)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c37660a4b4aaacf137c4a30b8c5&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fother%2fshould-you-invest-in-the-state-street-spdr-s-p-regional-banking-etf-kre%2far-AA2k7zkl&c=8631555927549899711&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Launched on June 19, 2006, the State Street SPDR S&P Regional Banking ETF (KRE) is a passively managed exchange traded fund designed to provide a broad exposure to the Financials - Regional Banks ...
- [Markets have discounted bad news for bank stocks, creating attractive entry point – KBW’s Tom Michaud](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c37660a4b4aaacf137c4a30b8c5&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fmarkets-have-discounted-bad-news-for-bank-stocks-creating-attractive-entry-point-kbw-s-tom-michaud%2far-AA2k3NfP&c=12169272305413101744&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 30h ago</sub>  
  Bank stocks (KBE) have suffered a historic sell-off amid mounting concerns over AI-driven cyber attacks, but KBW CEO Tom Michaud believes the downturn presents a compelling buying opportunity. The ...
- [区域银行指数ETF-SPDR KBW收跌0.03%，成交额11.75亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c37660a4b4aaacf137c4a30b8c5&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyauh0931836.shtml&c=2979006106034307226&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，区域银行指数ETF-SPDR KBW（KRE）收跌0.03%，报60.7美元，成交额11.75亿美元，市值45.31亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.40 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 64.96 (-7.0%), 50d 68.89 (-12.3%), 200d 70.73 (-14.6%); 50d below 200d
Momentum: RSI(14) 21.9 | MACD -2.666 vs signal -2.342 (histogram -0.324)
Returns: 1d -0.5% | 5d +0.3% | 1m -11.6% | 3m -14.2%
52-week range: 60.24 - 77.93 (now 0.9% of the way up)
Volatility: ATR(14) 1.31 (2.2% of price) | annualised 20d 16.0%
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
Three-year record: +7.9% a year | beta to the market 0.90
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
Weighted price target: +36.2% above the current prices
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
Share count change: 1 week: +2.2% (83.72M) over 7d | 1 month: +13.4% (466.45M) over 31d | 3 months: +18.8% (626.29M) over 90d
Shares outstanding: 65.51M | fund size: 3.96B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Saudi Arabia Pumps More Crude Than in January but Exports Less.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ca5f310463cb0bf30c8838f46b4&url=https%3a%2f%2fwww.baystreet.ca%2fcommodities%2f9183%2fSaudi-Arabia-Pumps-More-Crude-Than-in-January-but-Exports-Less&c=7182853038625429951&mkt=en-us)  
  <sub>Baystreet.ca, 10h ago</sub>  
  Saudi Arabia pumped more crude in October than in January, before the Iran war, but exported less of it. Production rose about 26% from September to 10.56 million bpd, above January's 10.10 million ...
- [CI Capital Cuts East Pipes Integrated PT, Keeps Overweight Rating](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ca5f310463cb0bf30c8838f46b4&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fci-capital-cuts-east-pipes-integrated-pt-keeps-overweight-rating-ce7850d3d08af023&c=14060120697866128238&mkt=en-us)  
  <sub>MarketScreener, 9h ago</sub>  
  East Pipes Integrated Company for Industry Enters Multiple Contracts with Saudi Arabian Oil Co. for Manufacturing of Steel Pipes, Double Jointing, and External Coating Works CI Dec. 01 East Pipes ...
- [Oil prices fall as Saudi exports rise 16.5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ca5f310463cb0bf30c8838f46b4&url=https%3a%2f%2fgrafa.com%2fen%2fnews%2funited-states%2foil-prices-fall-saudi-crude-exports-rise-16-5-percent&c=4380911644596974390&mkt=en-us)  
  <sub>Grafa, 14h ago</sub>  
  Oil prices decline as Saudi crude exports rise 16.5% to 6.27 million barrels per day, while Middle East tensions maintain supply uncertainty.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 34.04 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 34.87 (-2.4%), 50d 34.95 (-2.6%), 200d 37.32 (-8.8%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -0.384 vs signal -0.258 (histogram -0.127)
Returns: 1d +0.2% | 5d +1.4% | 1m -2.6% | 3m -8.5%
52-week range: 33.48 - 40.63 (now 7.9% of the way up)
Volatility: ATR(14) 0.34 (1.0% of price) | annualised 20d 15.5%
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
Three-year record: -3.0% a year | beta to the market 0.11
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
Weighted price target: +19.6% above the current prices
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
Share count change: 1 week: +4.2% (22.75M) over 7d | 1 month: +4.8% (25.54M) over 31d | 3 months: -3.2% (-18.77M) over 90d
Shares outstanding: 16.47M | fund size: 560.66M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [World Bank raises China’s 2026 GDP growth forecast to 4.5%, keeps 2027–2028 unchanged](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c90927744b693da1f401c52864d&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685547-world-bank-raises-chinas-2026-gdp-growth-forecast-to-45-keeps-20272028-unchanged&c=14190232870570401599&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  The World Bank raises China's 2026 GDP growth forecast to 4.5% from 4.4%, citing high-tech investment and strong exports.
- [Asia equities mostly lower as investors weigh RBA minutes, China growth upgrade; US PCE eyed](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c90927744b693da1f401c52864d&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685545-asia-equities-mostly-lower-as-investors-weigh-rba-minutes-china-growth-upgrade-us-pce-eyed&c=3663491642434281295&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  Asian equities traded mostly lower on Tuesday as investors digested hawkish signals from the Reserve Bank of Australia and awaited key U.S. inflation data. Japan’s Nikkei 225 (NKY:IND) fell 0.47% to ...
- [中国ETF-iShares MSCI收涨0.75%，成交额9407.25万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c90927744b693da1f401c52864d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyauh0928156.shtml&c=5313229892066456338&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，中国ETF-iShares MSCI（MCHI）收涨0.75%，报46.76美元，成交额9407.25万美元，市值53.4亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [A China vai ultrapassar os Estados Unidos? O que dizem os números](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c90927744b693da1f401c52864d&url=https%3a%2f%2finvestidorsardinha.r7.com%2faprender%2fchina-vai-ultrapassar-os-estados-unidos%2f&c=17008698987195108664&mkt=en-us)  
  <sub>Investidor Sardinha, 26h ago</sub>  
  A China vai ultrapassar os Estados Unidos? Em poder de compra, já passou; em dólar, o FMI não projeta isso até 2031. E o que muda para quem investe.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.67 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 46.90 (-0.5%), 50d 48.64 (-4.1%), 200d 53.43 (-12.6%); 50d below 200d
Momentum: RSI(14) 43.3 | MACD -0.650 vs signal -0.750 (histogram 0.100)
Returns: 1d -0.2% | 5d +1.7% | 1m +1.4% | 3m -12.2%
52-week range: 45.88 - 64.26 (now 4.3% of the way up)
Volatility: ATR(14) 0.63 (1.4% of price) | annualised 20d 19.0%
Volume: 0.08x the 20-day average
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
Three-year record: +7.1% a year | beta to the market 0.51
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.40 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +67.0% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.2% (8.63M) over 7d | 1 month: -0.2% (-12.35M) over 31d | 3 months: -2.1% (-115.87M) over 90d
Shares outstanding: 116.54M | fund size: 5.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Chip curbs could become headwind to market growth, JP Morgan strategist says — flags longer Fed hiking cycle as key risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c4724434769b36b5001d5331840&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fchip-curbs-could-become-headwind-to-market-growth-jp-morgan-strategist-says-flags-longer-fed-hiking-cycle-as-key-risk%2far-AA2k8ehF&c=11898979836315331432&mkt=en-us)  
  <sub>Stocktwits on MSN, 9h ago</sub>  
  Parker said policies that inhibit the semiconductor sector could become a “potential headwind to overall growth in the market.” ・A longer Federal Reserve hiking cycle is the biggest near-term risk to ...
- [VanEck Semiconductor ETF (SMH)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c4724434769b36b5001d5331840&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSMH%2fseasonality%2f&c=1162556414781899623&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 442.03 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 439.86 (+0.5%), 50d 482.01 (-8.3%), 200d 528.81 (-16.4%); 50d below 200d
Momentum: RSI(14) 47.2 | MACD -8.235 vs signal -14.827 (histogram 6.591)
Returns: 1d -5.1% | 5d +7.9% | 1m +10.5% | 3m -26.5%
52-week range: 359.70 - 668.91 (now 26.6% of the way up)
Volatility: ATR(14) 23.48 (5.3% of price) | annualised 20d 67.4%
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
Three-year record: +39.7% a year | beta to the market 2.32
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
Weighted price target: +54.4% above the current prices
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
Share count change: 1 week: -11.6% (-7.46B) over 10d | 1 month: -13.5% (-8.85B) over 31d | 3 months: +8.6% (4.48B) over 90d
Shares outstanding: 128.47M | fund size: 56.79B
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.49 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 28.72 (-4.3%), 50d 30.36 (-9.4%), 200d 37.10 (-25.9%); 50d below 200d
Momentum: RSI(14) 35.0 | MACD -0.891 vs signal -0.873 (histogram -0.018)
Returns: 1d -1.7% | 5d +0.1% | 1m -7.1% | 3m -26.7%
52-week range: 27.06 - 43.74 (now 2.6% of the way up)
Volatility: ATR(14) 0.55 (2.0% of price) | annualised 20d 28.6%
Volume: 0.02x the 20-day average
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
Three-year record: -3.7% a year | beta to the market 0.59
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
Weighted price target: +35.4% above the current prices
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
Shares outstanding: 15.65M | fund size: 430.22M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 1 headline(s), none naming TUR)

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate Index Fund ETF Shares (VNQ)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c602b834212a77bcfaa9d60bdcc&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fVNQ%2fseasonality%2f&c=3902560766301086658&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Citi expects REITs to deliver 10%-15% returns in 2027, names top picks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c602b834212a77bcfaa9d60bdcc&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685702-citi-expects-reits-to-deliver-10-15-returns-in-2027-names-top-picks&c=11745822297374011561&mkt=en-us)  
  <sub>Seeking Alpha, 8h ago</sub>  
  Citi expects REITs to return 10%-15% in 2027, with around 7% earnings growth and an approximately 4% dividend yield.
- [不动产信托指数ETF-Vanguard收涨0.29%，成交额3.25亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c602b834212a77bcfaa9d60bdcc&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwnk1040767.shtml&c=3913977784857409&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，不动产信托指数ETF-Vanguard（VNQ）收涨0.29%，报95.44美元，成交额3.25亿美元，市值385.96亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 95.76 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 95.48 (+0.3%), 50d 94.59 (+1.2%), 200d 95.09 (+0.7%); 50d below 200d
Momentum: RSI(14) 53.5 | MACD 0.204 vs signal 0.228 (histogram -0.024)
Returns: 1d +0.3% | 5d +1.2% | 1m +3.5% | 3m +4.7%
52-week range: 87.00 - 100.95 (now 62.8% of the way up)
Volatility: ATR(14) 1.29 (1.3% of price) | annualised 20d 12.1%
Volume: 0.08x the 20-day average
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
Three-year record: +6.9% a year | beta to the market 0.78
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
Weighted price target: +11.2% above the current prices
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
Direction: money going out (1 month)
Share count change: 1 week: -1.5% (-1.07B) over 10d | 1 month: -1.3% (-894.21M) over 31d | 3 months: -3.7% (-2.70B) over 90d
Shares outstanding: 733.77M | fund size: 70.27B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Biotechs ETFs Beyond IBB After The FDA Trial Speedup](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3e69ca4dd9b55799f46287be1e&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2fbiotechs-etfs-beyond-ibb-fda-130908487.html&c=14732562537526259857&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Biotech ETFs often look interchangeable from their tickers, yet what sits inside them can point your money at very different bets. Pick one on name alone and you might end up leaning on late stage ...
- [Healthcare And Biotech In 2027: M&A Is On The Menu](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3e69ca4dd9b55799f46287be1e&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979615-healthcare-and-biotech-in-2027-m-and-a-is-on-the-menu&c=11435554966595310123&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  The bull case for biotech: roughly $500 billion in pharma sales face patent expirations through 2033, and Sanofi bids $175 a share for Insmed.
- [State Street SPDR S&P Biotech ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3e69ca4dd9b55799f46287be1e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fspdr-sp-biotech-etf-us78464a8707&c=11712111735741111465&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live State Street SPDR S&P Biotech ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 157.30 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 159.01 (-1.1%), 50d 154.08 (+2.1%), 200d 146.88 (+7.1%); 50d above 200d
Momentum: RSI(14) 51.1 | MACD 1.011 vs signal 1.315 (histogram -0.304)
Returns: 1d -0.5% | 5d +1.5% | 1m +12.2% | 3m +1.4%
52-week range: 118.78 - 169.55 (now 75.9% of the way up)
Volatility: ATR(14) 3.89 (2.5% of price) | annualised 20d 32.3%
Volume: 0.04x the 20-day average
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
Three-year record: +23.5% a year | beta to the market 0.87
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
Weighted price target: -2.6% above the current prices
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
Share count change: 1 week: -2.5% (-278.07M) over 7d | 1 month: -10.7% (-1.27B) over 31d | 3 months: -7.0% (-797.96M) over 90d
Shares outstanding: 67.70M | fund size: 10.65B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Homebuilders ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c642daa499981ddd4ed116f4d6a&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2fxhb-stock&c=6905098400152254466&mkt=en-us)  
  <sub>Business Insider, 10h ago</sub>  
  Latest quote: 95.50 +0.57 (+0.60%) No data available Try again later Snapshot Updated Dec 22, 2026 07:22:16 AM ET Historical Prices No data available Try again later Key Figures No data available Try ...
- [房屋建筑商指数ETF-SPDR收跌0.84%，成交额1.8亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c642daa499981ddd4ed116f4d6a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkeyatx7275604.shtml&c=5826890888201786366&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，房屋建筑商指数ETF-SPDR（XHB）收跌0.84%，报94.93美元，成交额1.8亿美元，市值15.57亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.63 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 100.05 (-5.4%), 50d 99.82 (-5.2%), 200d 102.75 (-7.9%); 50d below 200d
Momentum: RSI(14) 37.2 | MACD -1.555 vs signal -0.772 (histogram -0.783)
Returns: 1d -0.3% | 5d -1.2% | 1m -2.0% | 3m -2.5%
52-week range: 92.84 - 121.36 (now 6.3% of the way up)
Volatility: ATR(14) 2.33 (2.5% of price) | annualised 20d 25.4%
Volume: 0.02x the 20-day average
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
Three-year record: +1.3% a year | beta to the market 1.24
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
Weighted price target: +8.5% above the current prices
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
Share count change: 1 week: +4.8% (70.09M) over 7d | 1 month: -3.4% (-53.57M) over 31d | 3 months: +16.5% (216.37M) over 90d
Shares outstanding: 16.10M | fund size: 1.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How is Amcor’s stock performance compared to other materials stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c5dcb5c479a84138c7a119656a4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-amcor-s-stock-performance-compared-to-other-materials-stocks%2far-AA2k6ZEu&c=2176881564012293096&mkt=en-us)  
  <sub>Barchart on MSN, 14h ago</sub>  
  Amcor plc (AMCR), headquartered in Zurich, Switzerland, develops, produces, and sells packaging for food, beverage, pharmaceutical, medical, home and personal care, and other products. Valued at $18.7 ...
- [State Street Materials Select Sector SPDR ETF (XLB)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c5dcb5c479a84138c7a119656a4&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLB%2fseasonality%2f&c=10959888856859361094&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 48.97 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 50.40 (-2.8%), 50d 51.08 (-4.1%), 200d 51.02 (-4.0%); 50d above 200d
Momentum: RSI(14) 41.7 | MACD -0.736 vs signal -0.546 (histogram -0.190)
Returns: 1d +0.3% | 5d +2.0% | 1m +1.3% | 3m -2.6%
52-week range: 45.35 - 53.90 (now 42.4% of the way up)
Volatility: ATR(14) 0.94 (1.9% of price) | annualised 20d 23.4%
Volume: 0.23x the 20-day average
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
Three-year record: +6.4% a year | beta to the market 0.72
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
Weighted price target: +13.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Communication Services Select Sector SPDR Fund declares quarterly distribution of $0.3690](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c431b414b13a8676611b1cb44a8&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fcommunication-services-select-sector-spdr-fund-declares-quarterly-distribution-of-0-3690%2far-AA2k3Txf&c=7724643380689755283&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Day SEC Yield of 1.16% as of Dec. 17. Payable 12/23/2026; for shareholders of record 12/21/2026; ex-div 12/21/2026. More on Communication Services Select Sector SPDR Fund Roth Conversions: A 2026 Year ...
- [SPDR通信服务ETF收涨1.42%，成交额12.06亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c431b414b13a8676611b1cb44a8&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-22%2fdoc-inkexwnk1043664.shtml&c=13952497527306047048&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月22日，SPDR通信服务ETF（XLC）收涨1.42%，报115.23美元，成交额12.06亿美元，市值233.51亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 115.43 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 109.98 (+5.0%), 50d 107.58 (+7.3%), 200d 111.29 (+3.7%); 50d below 200d
Momentum: RSI(14) 65.3 | MACD 1.775 vs signal 1.163 (histogram 0.612)
Returns: 1d +0.2% | 5d +6.9% | 1m +15.4% | 3m +2.5%
52-week range: 99.90 - 120.08 (now 77.0% of the way up)
Volatility: ATR(14) 2.31 (2.0% of price) | annualised 20d 21.7%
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
Three-year record: +17.4% a year | beta to the market 0.80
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
Weighted price target: +20.3% above the current prices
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
Share count change: 1 week: -1.4% (-341.47M) over 7d | 1 month: -3.0% (-716.95M) over 31d | 3 months: +0.1% (27.08M) over 90d
Shares outstanding: 202.54M | fund size: 23.38B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [After XLE's Best Years, 8 Of 14 Lost Money](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c2eea4747129b0ed636eac98b44&url=https%3a%2f%2ffinance.yahoo.com%2fenergy%2farticles%2fxles-best-years-8-14-194004434.html&c=13530624717590087165&mkt=en-us)  
  <sub>Yahoo Finance, 27h ago</sub>  
  The big energy fund XLE returned 40% in the year to Dec 18, dividends included, yet closed Friday 14.2% below its Oct 30 high as US crude fell 27.7%. After its past years of 30% or more, the next ...
- [How is EQT Corporation's stock performance compared to other energy stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c2eea4747129b0ed636eac98b44&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-eqt-corporation-s-stock-performance-compared-to-other-energy-stocks%2far-AA2k81k7&c=15570381163673699686&mkt=en-us)  
  <sub>Barchart on MSN, 11h ago</sub>  
  EQT Corporation (EQT), with a market cap of $29.4 billion, produces, gathers, and transmits natural gas. Founded in 1888, the Pittsburgh, Pennsylvania-based company sells natural gas and natural gas ...
- [Iraq's Oil War Has Reached the Loading Dock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c2eea4747129b0ed636eac98b44&url=https%3a%2f%2fwww.ainvest.com%2fnews%2firaqs-oil-war-has-reached-the-loading-dock-2612%2f&c=14789038445485768872&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Drone attacks hit tankers in Basra's export zone three times in six days, prompting a precautionary halt in crude pumping.
- [Oil Rose on Eight Struck Tankers. The Gulf's Own Barrel Got Cheaper.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c2eea4747129b0ed636eac98b44&url=https%3a%2f%2fwww.ainvest.com%2fnews%2foil-rose-on-eight-struck-tankers-the-gulfs-own-barrel-got-cheaper-2612%2f&c=7832977575553773291&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Brent jumped 6.2% to $90.02 after Iran struck eight tankers, but physical Dubai crude lagged near $85, signaling a risk premium rather than shortage.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.51 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 60.98 (+0.9%), 50d 63.64 (-3.4%), 200d 60.34 (+1.9%); 50d above 200d
Momentum: RSI(14) 51.0 | MACD -0.965 vs signal -1.084 (histogram 0.118)
Returns: 1d +1.6% | 5d +8.0% | 1m +1.6% | 3m -1.4%
52-week range: 44.20 - 70.02 (now 67.0% of the way up)
Volatility: ATR(14) 1.32 (2.1% of price) | annualised 20d 27.2%
Volume: 0.29x the 20-day average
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
Three-year record: +15.2% a year | beta to the market -0.04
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.06 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +15.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 11.47B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the First Trust Financials AlphaDEX ETF (FXO)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c34c1ec46f99e8dfe1abf301e20&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fshould-you-invest-in-the-first-trust-financials-alphadex-etf-fxo%2far-AA2k7tGX&c=3396696108644202326&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  If you're interested in broad exposure to the Financials - Broad segment of the equity market, look no further than the First Trust Financials AlphaDEX ETF (FXO), a passively managed exchange traded ...
- [Everest Group stock: Is EG outperforming the financial sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c34c1ec46f99e8dfe1abf301e20&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2feverest-group-stock-is-eg-outperforming-the-financial-sector%2far-AA2k3KHE&c=13942494456726836497&mkt=en-us)  
  <sub>Barchart on MSN, 32h ago</sub>  
  Hamilton, Bermuda-based Everest Group, Ltd. (EG) provides reinsurance and insurance products in the United States and internationally. The company has a market cap of $14.4 billion and operates ...
- [Jefferies Rallied 4.4% With No News Behind It. The Chart Still Needs $43.80](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c34c1ec46f99e8dfe1abf301e20&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fjefferies-rallied-4-point-4-percent-with-no-news-behind-it-the-chart-still-needs-43-point-80-2612%2f&c=2043220093582046980&mkt=en-us)  
  <sub>ainvest, 18h ago</sub>  
  Jefferies Financial Group rose 4.4% on Monday, Dec. 21, to close at $42.24, and neither the company nor the sector explained it. Morgan Stanley gained 0.1%, Goldman Sachs slipped 0.3%, and the ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.15 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 55.52 (-0.7%), 50d 56.19 (-1.8%), 200d 54.39 (+1.4%); 50d above 200d
Momentum: RSI(14) 47.6 | MACD -0.579 vs signal -0.551 (histogram -0.028)
Returns: 1d +0.4% | 5d +4.4% | 1m +1.1% | 3m +1.1%
52-week range: 47.81 - 59.20 (now 64.4% of the way up)
Volatility: ATR(14) 0.87 (1.6% of price) | annualised 20d 17.3%
Volume: 0.10x the 20-day average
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
Three-year record: +15.0% a year | beta to the market 0.57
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
Weighted price target: +9.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 48.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [How Is Nordson Stock Performance Compared to Other Industrial Stocks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c4c9cfc47dbb6ec68900d4e53e6&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fhow-is-nordson-stock-performance-compared-to-other-industrial-stocks%2far-AA2k7rPJ&c=16461369459108429398&mkt=en-us)  
  <sub>Barchart on MSN, 12h ago</sub>  
  Nordson Corporation (NDSN) is a global precision manufacturing technology company headquartered in Westlake, Ohio. It develops equipment for dispensing, coating, fluid management, and inspection, ...
- [Boeing stock is ready for takeoff: The bull case for a powerful rebound](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c4c9cfc47dbb6ec68900d4e53e6&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fboeing-stock-is-ready-for-takeoff-the-bull-case-for-a-powerful-rebound%2far-AA2k4oPT&c=9333531388452767410&mkt=en-us)  
  <sub>Barron's on MSN, 29h ago</sub>  
  Boeing’s weekly and monthly charts suggest the aerospace stock could be setting up for a significant recovery in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 166.21 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 165.66 (+0.3%), 50d 166.33 (-0.1%), 200d 172.35 (-3.6%); 50d below 200d
Momentum: RSI(14) 51.4 | MACD -0.564 vs signal -0.730 (histogram 0.166)
Returns: 1d -0.3% | 5d +4.4% | 1m +6.3% | 3m -2.3%
52-week range: 155.12 - 186.51 (now 35.3% of the way up)
Volatility: ATR(14) 3.01 (1.8% of price) | annualised 20d 23.1%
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
Three-year record: +14.7% a year | beta to the market 0.97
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
Weighted price target: +20.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 22.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Jabil stock: Is JBL outperforming the technology sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c40dfac4685af28692ce1009157&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fjabil-stock-is-jbl-outperforming-the-technology-sector%2far-AA2k7nY6&c=17959641256606129606&mkt=en-us)  
  <sub>Barchart on MSN, 14h ago</sub>  
  Saint Petersburg, Florida-based Jabil Inc. (JBL) provides manufacturing services and solutions. With a market cap of $32.1 billion, the company offers digital prototyping, printed electronics, device ...
- [How Is Flex's Stock Performance Compared to Other Technology Stocks?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c40dfac4685af28692ce1009157&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fflexs-stock-performance-compared-other-073735964.html&c=14644852832896166565&mkt=en-us)  
  <sub>Yahoo Finance, 15h ago</sub>  
  As Flex has outpaced its peers over the past year, Wall Street analysts maintain a strongly optimistic outlook on its prospects.
- [Nvidia shareholders reportedly push for easier director removal, greater lobbying disclosure amid board scrutiny](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c40dfac4685af28692ce1009157&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fnvidia-shareholders-reportedly-push-for-easier-director-removal-greater-lobbying-disclosure-amid-board-scrutiny%2far-AA2k73DU&c=17440916016188246400&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 13h ago</sub>  
  Nvidia is expected to face several more shareholder proposals before the January 12 filing deadline, including one tied to data center financing, Reuters reported.
- [State Street Technology Select Sector SPDR ETF (XLK)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c40dfac4685af28692ce1009157&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLK%2fseasonality%2f&c=7245594228584087693&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [From Apple to Nvidia: 16 technology stocks earn A+ dividend growth grades](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c40dfac4685af28692ce1009157&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685626-from-apple-to-nvidia-16-technology-stocks-earn-a-dividend-growth-grades&c=11072268942211515705&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  Seeking Alpha gives 16 technology stocks, including Apple, Nvidia and Microsoft, an A+ dividend growth grade based on dividend increase records.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 164.32 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 160.43 (+2.4%), 50d 170.10 (-3.4%), 200d 173.42 (-5.2%); 50d below 200d
Momentum: RSI(14) 50.7 | MACD -1.438 vs signal -3.266 (histogram 1.828)
Returns: 1d -2.5% | 5d +8.1% | 1m +10.3% | 3m -15.9%
52-week range: 127.50 - 202.00 (now 49.4% of the way up)
Volatility: ATR(14) 5.40 (3.3% of price) | annualised 20d 40.7%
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
Three-year record: +20.7% a year | beta to the market 1.64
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
Weighted price target: +33.0% above the current prices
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
Share count change: 1 week: -6.8% (-7.92B) over 10d | 1 month: -9.9% (-12.01B) over 31d | 3 months: +3.9% (4.13B) over 90d
Shares outstanding: 665.30M | fund size: 109.32B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [XLP Fell Less In All Nine Big Market Falls](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fxlp-fell-less-nine-big-113010282.html&c=17073630262033954579&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Since June 2002 the S&P 500 fund has fallen 10% or more nine times, and XLP, the fund of groceries and household goods, fell less every time, including 28.5% against 55.2% in 2007-09. The softening ...
- [Should you invest in the Vanguard Consumer Staples Index Fund ETF shares (VDC)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-vanguard-consumer-staples-index-fund-etf-shares-vdc%2far-AA2k85Fd&c=602032668571734511&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The Vanguard Consumer Staples Index Fund ETF Shares (VDC) was launched on January 26, 2004, and is a passively managed exchange traded fund designed to offer broad exposure to the Consumer Staples - ...
- [Staples Just Lagged the Market by 9.6 Points in a Month. The Bottom 1% of History Offers No All-Clear.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fstaples-just-lagged-the-market-by-9-point-6-points-in-a-month-the-bottom-1-percent-of-history-offers-no-all-clear-2612%2f&c=6220748053490964008&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Consumer Staples Select Sector SPDR (XLP) fell 3.5% while SPY rose 6.0% over 20 trading days, a 9.6-point lag.
- [Is Invesco S&P 500 Equal Weight Consumer Staples ETF (RSPS) a strong ETF right now?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fis-invesco-s-p-500-equal-weight-consumer-staples-etf-rsps-a-strong-etf-right-now%2far-AA2k7Llo&c=1980810856590209792&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Designed to provide broad exposure to the Consumer Staples ETFs category of the market, the Invesco S&P 500 Equal Weight Consumer Staples ETF (RSPS) is a smart beta exchange traded fund launched on 11 ...
- [Where Cautious Investors Can Hide In 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979590-where-cautious-investors-can-hide-in-2027&c=4735890719175188650&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  Consumer staples offer a defensive 2027 sleeve, with VDC holdings projected to grow EPS 7.6% and the fund yielding about 2.5%; valuations pose risks.
- [Celsius Holdings retreats 6% as beverage peers and staples stocks decline](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685396-celsius-holdings-retreats-6-percent-as-beverage-peers-and-staples-stocks-decline&c=11368177300256081155&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Celsius Holdings shares fall 6% to $33.52 today as beverage peers and consumer staples stocks decline, while SPY edges higher.
- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c572ccc429b827b0d5889e3f5b3&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 28h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 88.24 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 90.35 (-2.3%), 50d 89.74 (-1.7%), 200d 85.27 (+3.5%); 50d above 200d
Momentum: RSI(14) 43.5 | MACD -0.581 vs signal -0.136 (histogram -0.444)
Returns: 1d +1.1% | 5d +0.4% | 1m -2.5% | 3m +7.0%
52-week range: 76.62 - 92.68 (now 72.4% of the way up)
Volatility: ATR(14) 1.48 (1.7% of price) | annualised 20d 16.9%
Volume: 0.22x the 20-day average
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
Three-year record: +10.2% a year | beta to the market 0.35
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
Weighted price target: +9.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.55B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vistra jumped nearly 7% on a 20-year Amazon nuclear deal. The stock makes up about 3% of the utilities ETF XLU](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c5ae8274cb88f05669345e912b0&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fvistra-jumped-nearly-7-on-a-20-year-amazon-nuclear-deal-the-stock-makes-up-about-3-of-the-utilities-etf-xlu%2far-AA2k4OJc&c=15690898731533443614&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 28h ago</sub>  
  Quick ReadVistra surged 7% on an Amazon nuclear partnership, yet at about 3% of XLU, it lifted the utilities fund only a fraction.XLU stays dominated by regulated giants like NextEra and Southern Co., ...
- [State Street Utilities Select Sector SPDR ETF (XLU)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c5ae8274cb88f05669345e912b0&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLU%2fseasonality%2f&c=16926787392340763329&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Utilities Select Sector SPDR ETF declares quarterly distribution of $0.3500](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c5ae8274cb88f05669345e912b0&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2futilities-select-sector-spdr-etf-declares-quarterly-distribution-of-0-3500%2far-AA2k3dk8&c=9470463388355146742&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Day SEC Yield of 2.90% as of Dec. 17. Payable 12/23/2026; for shareholders of record 12/21/2026; ex-div 12/21/2026. More on State Street Utilities Select Sector SPDR ETF I'm Betting Big On A Major ...
- [State Street Utilities Select Sector SPDR Premium Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c5ae8274cb88f05669345e912b0&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fxlui&c=16712594523643417219&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.08 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 43.28 (-0.5%), 50d 43.09 (-0.0%), 200d 44.03 (-2.1%); 50d below 200d
Momentum: RSI(14) 50.3 | MACD -0.164 vs signal -0.095 (histogram -0.069)
Returns: 1d +0.6% | 5d +2.9% | 1m +0.9% | 3m +8.4%
52-week range: 39.25 - 47.73 (now 45.2% of the way up)
Volatility: ATR(14) 0.61 (1.4% of price) | annualised 20d 16.2%
Volume: 0.04x the 20-day average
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
Three-year record: +13.4% a year | beta to the market 0.31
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
Weighted price target: +12.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 7.03B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [UnitedHealth Fell Most In 4 Of XLV's 8 Falls](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3ade7f4c21bc82f60ac95c070c&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2funitedhealth-fell-most-4-xlvs-145012907.html&c=13151654627185888673&mkt=en-us)  
  <sub>Yahoo Finance, 32h ago</sub>  
  Of XLV's ten largest stocks today, UnitedHealth fell the most in four of the fund's eight falls of 15% or more since June 2002, including a 47% drop in the last one. It is now 41% below its November ...
- [Revvity stock: Is RVTY outperforming the healthcare sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3ade7f4c21bc82f60ac95c070c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2frevvity-stock-is-rvty-outperforming-the-healthcare-sector%2far-AA2k6pmq&c=6748061801144969584&mkt=en-us)  
  <sub>Barchart on MSN, 13h ago</sub>  
  Revvity, Inc. (RVTY), with a market capitalization of approximately $17.6 billion, is a global life sciences and diagnostics company providing scientific instruments, reagents, software, and services.
- [Labcorp Holdings stock: Is LH outperforming the health care sector?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3ade7f4c21bc82f60ac95c070c&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2flabcorp-holdings-stock-is-lh-outperforming-the-health-care-sector%2far-AA2k4hsL&c=17390238973346015663&mkt=en-us)  
  <sub>Barchart on MSN, 30h ago</sub>  
  Labcorp Holdings Inc. (LH), headquartered in Burlington, North Carolina, provides laboratory services. Valued at $30.9 billion by market cap, the company specializes in providing clinical lab tests ...
- [A Majority Now Wants Government-Run Health Care. Humana Is Up 69%.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3ade7f4c21bc82f60ac95c070c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fa-majority-now-wants-government-run-health-care-humana-is-up-69-percent-2612%2f&c=14562078642159566353&mkt=en-us)  
  <sub>ainvest, 15h ago</sub>  
  The 53% is a price revolt, not a law. The money moved on rate notices, not votes.
- [State Street Health Care Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3ade7f4c21bc82f60ac95c070c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-health-care-select-sector-spdr-etf-us81369y2090&c=932635043513092811&mkt=en-us)  
  <sub>Insider, 11h ago</sub>  
  Live State Street Health Care Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [These healthcare stocks earn top A+ dividend growth grades heading into 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c3ade7f4c21bc82f60ac95c070c&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4685613-these-healthcare-stocks-earn-top-a-dividend-growth-grades-heading-into-2027&c=5213084888979741060&mkt=en-us)  
  <sub>Seeking Alpha, 12h ago</sub>  
  Seeking Alpha awards eight healthcare stocks, including Chemed, Gilead Sciences and Johnson & Johnson, its top A+ dividend growth grade.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 179.73 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 181.30 (-0.9%), 50d 181.70 (-1.1%), 200d 163.43 (+10.0%); 50d above 200d
Momentum: RSI(14) 47.8 | MACD -1.118 vs signal -0.676 (histogram -0.442)
Returns: 1d +0.9% | 5d +2.2% | 1m +1.4% | 3m +6.5%
52-week range: 142.84 - 189.66 (now 78.8% of the way up)
Volatility: ATR(14) 3.06 (1.7% of price) | annualised 20d 18.8%
Volume: 0.15x the 20-day average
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
Three-year record: +11.7% a year | beta to the market 0.39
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
Weighted price target: +15.7% above the current prices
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
Share count change: 1 week: +1.1% (502.29M) over 10d | 1 month: -3.7% (-1.85B) over 31d | 3 months: +2.2% (1.04B) over 90d
Shares outstanding: 266.40M | fund size: 47.88B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should You Invest in the State Street Consumer Discretionary Select Sector SPDR ETF (XLY)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c54d0ce45d5b08a9db4442e71c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fshould-you-invest-in-the-state-street-consumer-discretionary-select-sector-spdr-etf-xly%2far-AA2k7cCp&c=10292044998806855215&mkt=en-us)  
  <sub>Zacks.com on MSN, 12h ago</sub>  
  Designed to provide broad exposure to the Consumer Discretionary - Broad segment of the equity market, the State Street Consumer Discretionary Select Sector SPDR ETF (XLY) is a passively managed ...
- [XLY vs. RSPD: Why ETF weighting matters for consumer discretionary investors](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c54d0ce45d5b08a9db4442e71c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fxly-vs-rspd-why-etf-weighting-matters-for-consumer-discretionary-investors%2far-AA2k46No&c=1676714737571383261&mkt=en-us)  
  <sub>Benzinga on MSN, 31h ago</sub>  
  The consumer discretionary sector saw an uptick last week, but not every ETF tracking the space participated in the rally. While the Consumer Discretionary Select Sector SPDR Fund (NYSE:XLY) and ...
- [Consumer Discretionary Select Sector SPDR ETF declares quarterly distribution of $0.2722](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8c54d0ce45d5b08a9db4442e71c4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fconsumer-discretionary-select-sector-spdr-etf-declares-quarterly-distribution-of-0-2722%2far-AA2k3xIa&c=15148247280192462709&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 32h ago</sub>  
  Day SEC Yield of 0.87% as of Dec. 17. Payable 12/23/2026; for shareholders of record 12/21/2026; ex-div 12/21/2026. More on State Street® Consumer Discretionary Select Sector SPDR® ETF I'm Betting Big ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 117.69 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 117.53 (+0.1%), 50d 116.93 (+0.6%), 200d 115.46 (+1.9%); 50d above 200d
Momentum: RSI(14) 52.5 | MACD -0.289 vs signal -0.274 (histogram -0.015)
Returns: 1d +0.1% | 5d +3.5% | 1m +4.7% | 3m +6.4%
52-week range: 105.66 - 124.52 (now 63.8% of the way up)
Volatility: ATR(14) 2.15 (1.8% of price) | annualised 20d 18.5%
Volume: 0.04x the 20-day average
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
Three-year record: +9.7% a year | beta to the market 0.97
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
Weighted price target: +13.4% above the current prices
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
Share count change: 1 week: -0.9% (-206.45M) over 10d | 1 month: +3.5% (796.87M) over 31d | 3 months: -2.3% (-560.81M) over 90d
Shares outstanding: 200.07M | fund size: 23.55B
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.68 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 10.82 (-1.2%), 50d 11.19 (-4.6%), 200d 10.49 (+1.8%); 50d above 200d
Momentum: RSI(14) 44.7 | MACD -0.114 vs signal -0.137 (histogram 0.023)
Returns: 1d -0.3% | 5d +1.5% | 1m +4.4% | 3m -6.1%
52-week range: 9.02 - 12.47 (now 48.1% of the way up)
Volatility: ATR(14) 0.17 (1.6% of price) | annualised 20d 24.2%
Volume: 0.01x the 20-day average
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
Cost of holding this fund instead of sugar itself: -7.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.1%, commodity -1.3%, gap -4.8% | 6 months: fund +14.8%, commodity +30.6%, gap -15.7% | 12 months: fund +11.0%, commodity +18.2%, gap -7.2%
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
Contract: SUGAR NO. 11 - ICE FUTURES U.S. (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 11.4% of open interest (1,113,939 contracts)
Change on the week: -0.2% of open interest
Crowding: 70% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -1.7% (-654.03K) over 7d | 1 month: -36.0% (-21.85M) over 31d | 3 months: -30.7% (-17.27M) over 90d
Shares outstanding: 3.65M | fund size: 38.93M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 3 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Teucrium 2x Daily Corn ETF (CXRN)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cc7fb394fd1ac7c4f015a5718b2&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fCXRN%2fchart%2f&c=17664942192543092489&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [CBOT corn may edge down into $4.44-3/4 to $4.45-1/2 range](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cc7fb394fd1ac7c4f015a5718b2&url=https%3a%2f%2fwww.tradingview.com%2fnews%2freuters.com%2c2026%3anewsml_L1N47X02I%3a0-cbot-corn-may-edge-down-into-4-44-3-4-to-4-45-1-2-range%2f&c=255197724209974546&mkt=en-us)  
  <sub>TradingView, 23h ago</sub>  
  ZC1! may edge down into a range of $4.44-3/4 to $4.45-1/2 per bushel, after failing to break a resistance at $4.50-3/4.The failure, along with the subsequent fall, signals a completion of a wave c ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.99 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 17.11 (-0.7%), 50d 17.34 (-2.0%), 200d 18.10 (-6.2%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.156 vs signal -0.168 (histogram 0.012)
Returns: 1d -0.6% | 5d +1.2% | 1m +0.5% | 3m -14.0%
52-week range: 16.47 - 20.29 (now 13.5% of the way up)
Volatility: ATR(14) 0.23 (1.3% of price) | annualised 20d 15.4%
Volume: 0.02x the 20-day average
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
Cost of holding this fund instead of corn itself: -4.5% a year -- a steady drag
Measured: 3 months: fund -14.0%, commodity -16.1%, gap +2.1% | 6 months: fund +2.2%, commodity +9.0%, gap -6.8% | 12 months: fund -4.5%, commodity +0.0%, gap -4.5%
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
Contract: CORN - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 10.1% of open interest (1,850,368 contracts)
Change on the week: -2.0% of open interest
Crowding: 2% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money coming in (1 month)
Share count change: 1 week: +1.3% (1.72M) over 7d | 1 month: +28.1% (29.94M) over 31d | 3 months: -3.9% (-5.60M) over 90d
Shares outstanding: 8.05M | fund size: 136.68M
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.45 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 32.77 (-1.0%), 50d 35.90 (-9.6%), 200d 37.59 (-13.7%); 50d below 200d
Momentum: RSI(14) 39.9 | MACD -0.976 vs signal -1.154 (histogram 0.179)
Returns: 1d -0.6% | 5d +3.0% | 1m -1.4% | 3m -20.1%
52-week range: 31.47 - 41.43 (now 9.8% of the way up)
Volatility: ATR(14) 0.67 (2.1% of price) | annualised 20d 28.3%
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
Cost of holding this fund instead of copper itself: -3.6% a year -- a steady drag
Measured: 3 months: fund -20.1%, commodity -18.4%, gap -1.7% | 6 months: fund -10.6%, commodity -8.3%, gap -2.4% | 12 months: fund -3.4%, commodity +0.2%, gap -3.6%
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
Contract: COPPER- #1 - COMMODITY EXCHANGE INC. (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 7.4% of open interest (297,642 contracts)
Change on the week: -0.5% of open interest
Crowding: 3% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: -0.4% (-1.83M) over 7d | 1 month: -23.8% (-150.75M) over 31d | 3 months: -20.3% (-123.22M) over 90d
Shares outstanding: 14.91M | fund size: 483.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 2 headline(s), none naming CPER)

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Daily ETF Flows: Investors Buy The Dip In GLD](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2foptions%2farticles%2fdaily-etf-flows-investors-buy-230505485.html&c=17433658627819491520&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  Disclaimer: All data as of 6 a.m. Eastern time the date the article is published. Data is believed to be accurate; however, transient market data is often subject to subsequent revision and correction ...
- [Apparently, The Safe Haven Was Cash](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4979529-apparently-safe-haven-was-cash&c=1334429097096980123&mkt=en-us)  
  <sub>Seeking Alpha, 24h ago</sub>  
  GLD is down 15.7% YTD, while the WSJ Dollar Index is up 4.9%; global gold ETFs have attracted $41.4 billion, mostly outside North America.
- [A 44-year-old bought $10,000 of gold the day it became as easy to buy as a stock in 2004. Now 66, she has about $76,400 and saw it rise in 2008 as stocks sank](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fa-44-year-old-bought-10000-of-gold-the-day-it-became-as-easy-to-buy-as-a-stock-in-2004-now-66-she-has-about-76400-and-saw-it-rise-in-2008-as-stocks-sank%2far-AA2k4XJ7&c=2720599075935255136&mkt=en-us)  
  <sub>24/7 Wall St. on MSN, 23h ago</sub>  
  Quick ReadSPDR Gold Shares (GLD) began trading on Nov. 18, 2004, and let savers buy gold like a stock in a brokerage account or IRA.$10,000 at its first close of $44.38 was worth about $76,400 as of ...
- [Dow, S&P 500 futures climb, Nasdaq futures slip overnight as markets hope for Santa Claus rally — SPCX, PLTR, GLD, SKHY in focus](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fdow-s-p-500-futures-climb-nasdaq-futures-slip-overnight-as-markets-hope-for-santa-claus-rally-spcx-pltr-gld-skhy-in-focus%2far-AA2k5Tpz&c=16999738519130568603&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 17h ago</sub>  
  Technology stocks led Wall Street on Monday, extending gains from last week after steep losses and tax-related selloffs earlier in the month.
- [GLD - SPDR Gold Shares ETF Momentum Grade & Price Performance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fGLD%2fmomentum%2fperformance&c=4663962305404745519&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  SPDR Gold Shares ETF (GLD) stock price is 331.29 and SPDR Gold Shares ETF (GLD) 10-day simple moving average is 339.03. SPDR Gold Shares ETF (GLD) stock price is 331.29 and SPDR Gold Shares ETF (GLD) ...
- [Veteran Economist Flags Major Hurdle for Gold Rally](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fcommodities%2farticles%2fveteran-economist-flags-major-hurdle-112045002.html&c=11272736158423127651&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Gold investors hoping for a major comeback in 2027 may need to temper their expectations. Veteran economist Robin Brooks sees gold climbing back to $4,000 per ounce by the end of 2027, but warns that ...
- [Gold Up or Down in 15 Minutes: The Fee Is the Only Reliable Edge](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-up-or-down-in-15-minutes-the-fee-is-the-only-reliable-edge-2612%2f&c=3674474398863363310&mkt=en-us)  
  <sub>ainvest, 9h ago</sub>  
  A study of 3,956 settled Kalshi KXGOLD15M gold contracts found no reliable 15-minute edge; the 1.75-cent taker fee is the dependable cost.
- [The Dollar's Breakout Was Invalidated. Miners Noticed First](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fwww.investorideas.com%2fnews%2f2026%2fmining%2f12214-the-dollars-breakout-was-invalidated-miners-noticed-first.asp&c=14831566407683597527&mkt=en-us)  
  <sub>Investorideas.com, 30h ago</sub>  
  P.K. Radomski: the USD Index futures' breakout was invalidated, a sell signal for the dollar, while gold miners, FCX, silver and copper showed strength.
- [Gold Fell Below $3,600. Against Silver and Oil, It Still Isn't Cheap](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb6f1764789af38cb36c85bae46&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-fell-below-3-600-against-silver-and-oil-it-still-is-not-cheap-2612%2f&c=6254073368673342639&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Spot gold closed in New York on Monday at $3,619.04 an ounce, down 1.06%, then slipped to $3,599.82 in Asian trading on Tuesday — down 0.52% on the session and back under the $3,600 line for the first ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 330.18 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 337.10 (-2.1%), 50d 353.56 (-6.6%), 200d 392.04 (-15.8%); 50d below 200d
Momentum: RSI(14) 40.2 | MACD -5.240 vs signal -5.423 (histogram 0.183)
Returns: 1d -0.3% | 5d -2.6% | 1m +2.3% | 3m -16.0%
52-week range: 322.87 - 495.90 (now 4.2% of the way up)
Volatility: ATR(14) 6.83 (2.1% of price) | annualised 20d 26.4%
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
Cost of holding this fund instead of gold itself: 0.5% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -16.0%, commodity -16.4%, gap +0.5% | 6 months: fund -9.8%, commodity -10.0%, gap +0.2% | 12 months: fund -17.3%, commodity -17.7%, gap +0.5%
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
Contract: GOLD - COMMODITY EXCHANGE INC. (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 29.3% of open interest (365,321 contracts)
Change on the week: -0.2% of open interest
Crowding: 68% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 31d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 85.95B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold Fell Below $3,600. Against Silver and Oil, It Still Isn't Cheap](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cb925f74095989de7d3a2c50ba3&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-fell-below-3-600-against-silver-and-oil-it-still-is-not-cheap-2612%2f&c=6254073368673342639&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Spot gold closed in New York on Monday at $3,619.04 an ounce, down 1.06%, then slipped to $3,599.82 in Asian trading on Tuesday — down 0.52% on the session and back under the $3,600 line for the first ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.41 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 39.25 (-4.7%), 50d 43.76 (-14.5%), 200d 57.28 (-34.7%); 50d below 200d
Momentum: RSI(14) 37.8 | MACD -1.574 vs signal -1.695 (histogram 0.120)
Returns: 1d -1.3% | 5d -3.0% | 1m +1.2% | 3m -35.7%
52-week range: 36.84 - 105.60 (now 0.8% of the way up)
Volatility: ATR(14) 1.50 (4.0% of price) | annualised 20d 52.6%
Volume: 0.21x the 20-day average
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
Cost of holding this fund instead of silver itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -35.7%, commodity -35.8%, gap +0.1% | 6 months: fund -27.8%, commodity -28.8%, gap +1.0% | 12 months: fund -38.6%, commodity -38.2%, gap -0.4%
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
Contract: SILVER - COMMODITY EXCHANGE INC. (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 2.9% of open interest (112,728 contracts)
Change on the week: +1.0% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +5.5% (1.10B) over 10d | 1 month: -8.9% (-2.06B) over 31d | 3 months: -1.4% (-294.70M) over 90d
Shares outstanding: 564.91M | fund size: 21.13B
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.15 (bar of 2026-12-21), from 500 daily bars
Trend: vs 20d SMA 26.32 (+3.1%), 50d 26.23 (+3.5%), 200d 25.64 (+5.9%); 50d above 200d
Momentum: RSI(14) 65.6 | MACD 0.116 vs signal 0.041 (histogram 0.075)
Returns: 1d +1.8% | 5d +3.9% | 1m +6.7% | 3m -3.3%
52-week range: 21.71 - 28.14 (now 84.6% of the way up)
Volatility: ATR(14) 0.30 (1.1% of price) | annualised 20d 15.0%
Volume: 0.78x the 20-day average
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
Cost of holding this fund instead of soybeans itself: 0.3% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -3.3%, commodity -2.3%, gap -1.0% | 6 months: fund +11.9%, commodity +16.1%, gap -4.3% | 12 months: fund +23.0%, commodity +22.7%, gap +0.3%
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
Contract: SOYBEANS - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net long 12.4% of open interest (1,001,737 contracts)
Change on the week: -1.0% of open interest
Crowding: 28% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.3% (128.13K) over 7d | 1 month: -7.4% (-3.08M) over 31d | 3 months: -14.9% (-6.77M) over 90d
Shares outstanding: 1.43M | fund size: 38.72M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming SOYB)

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Natural Gas Is Above Its Five-Year Maximum. That Explains the 7.4% Selloff.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cc3ccdb4710b2b03eab280c4309&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-is-above-its-five-year-maximum-that-explains-the-7-point-4-percent-selloff-2612%2f&c=2607989717931114614&mkt=en-us)  
  <sub>ainvest, 8h ago</sub>  
  January 2027 natural gas futures fell 7.4% to $3.607/MMBtu after EIA reported a 55 Bcf withdrawal, above expectations but below the 105 Bcf ...
- [European natural gas prices plunge to four-month lows as supply crunch fears ease](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8cc3ccdb4710b2b03eab280c4309&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2feuropean-natural-gas-prices-plunge-to-four-month-lows-as-supply-crunch-fears-ease%2far-AA2k47oP&c=15845558532482720206&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 29h ago</sub>  
  European benchmark natural gas prices (NG1:COM) fell as much as 8% Monday to ~€66/MWh, the lowest since the end of August, as milder than expected winter weather, weaker than expected demand from Asia ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.44 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 10.34 (+1.0%), 50d 10.14 (+2.9%), 200d 10.74 (-2.9%); 50d below 200d
Momentum: RSI(14) 51.4 | MACD 0.105 vs signal 0.136 (histogram -0.031)
Returns: 1d +2.6% | 5d -3.8% | 1m -1.2% | 3m -4.0%
52-week range: 9.00 - 16.90 (now 18.2% of the way up)
Volatility: ATR(14) 0.42 (4.1% of price) | annualised 20d 57.2%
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
Cost of holding this fund instead of natural gas itself: -4.2% a year -- a steady drag
Measured: 3 months: fund -4.0%, commodity +18.3%, gap -22.3% | 6 months: fund -11.0%, commodity +11.1%, gap -22.1% | 12 months: fund -14.4%, commodity -10.2%, gap -4.2%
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
Contract: NAT GAS NYME - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 15.8% of open interest (1,511,518 contracts)
Change on the week: +0.3% of open interest
Crowding: 5% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +9.2% (39.40M) over 10d | 1 month: -8.5% (-43.18M) over 31d | 3 months: -19.4% (-112.26M) over 90d
Shares outstanding: 44.65M | fund size: 465.93M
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
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 141.54 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 136.74 (+3.5%), 50d 146.19 (-3.2%), 200d 134.72 (+5.1%); 50d above 200d
Momentum: RSI(14) 54.1 | MACD -2.117 vs signal -3.212 (histogram 1.095)
Returns: 1d +2.6% | 5d +11.1% | 1m +1.4% | 3m -4.9%
52-week range: 67.79 - 169.53 (now 72.5% of the way up)
Volatility: ATR(14) 4.11 (2.9% of price) | annualised 20d 39.9%
Volume: 0.26x the 20-day average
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
Contract: WTI-PHYSICAL - NEW YORK MERCANTILE EXCHANGE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 0.0% of open interest (1,832,155 contracts)
Change on the week: +0.4% of open interest
Crowding: 12% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +0.4% (7.69M) over 10d | 1 month: -0.9% (-17.72M) over 31d | 3 months: +14.6% (253.91M) over 90d
Shares outstanding: 14.08M | fund size: 1.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming USO)

### Wheat (WEAT) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Teucrium 2x Daily Wheat ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ccaf4d64e8ba2acfb59c4b72fdf&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fteucrium-2x-daily-wheat-etf-us53656g2820&c=2204406895958917261&mkt=en-us)  
  <sub>Business Insider, 28h ago</sub>  
  Latest quote: 13.49 +0.36 (+2.70%) No data available Try again later Snapshot Updated Dec 21, 2026 01:51:01 PM ET Historical Prices No data available Try again later ...
- [CBOT wheat may retrace into $5.50 to $5.52-1/4 range](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b2a8ccaf4d64e8ba2acfb59c4b72fdf&url=https%3a%2f%2fwww.tradingview.com%2fnews%2freuters.com%2c2026%3anewsml_L1N47X02K%3a0-cbot-wheat-may-retrace-into-5-50-to-5-52-1-4-range%2f&c=9712077276696469157&mkt=en-us)  
  <sub>TradingView, 23h ago</sub>  
  ZW1! may retrace into a range of $5.50 to $5.52-1/4 per bushel, as a bounce from $5.40-3/4 may have been completed.The bounce could be divided into three small waves, a structure indicating a ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.33% (+0.06 on the week) | 5-year 4.86% (+0.19 on the week) | 10-year 5.02% (+0.18 on the week) | 30-year 5.41% (+0.16 on the week)
Yield curve, 10-year minus 3-month: +0.69 points -- upward sloping (normal)
US dollar index: 106.08 (+0.36 on the week)
Volatility (VIX): 17.54 (-7.9 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-12)
Policy and expectations: Fed target 4.25% | market expects 2.1% inflation over 10 years
Rate path: 2-year Treasury 4.81% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.33 (bar of 2026-12-22), from 501 daily bars
Trend: vs 20d SMA 20.82 (-2.4%), 50d 21.78 (-6.7%), 200d 23.54 (-13.6%); 50d below 200d
Momentum: RSI(14) 36.2 | MACD -0.503 vs signal -0.514 (histogram 0.011)
Returns: 1d -0.1% | 5d -0.1% | 1m -5.2% | 3m -20.8%
52-week range: 19.88 - 28.00 (now 5.5% of the way up)
Volatility: ATR(14) 0.33 (1.6% of price) | annualised 20d 15.5%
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
Cost of holding this fund instead of wheat itself: -7.5% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -20.8%, commodity -21.4%, gap +0.6% | 6 months: fund -9.1%, commodity -5.0%, gap -4.1% | 12 months: fund +1.8%, commodity +9.2%, gap -7.5%
A commodity fund holds futures, not wheat, and must sell each expiring contract to buy the next one. Where the next month costs more, that roll loses money every month. This gap is what the structure has actually cost, fees included -- it is history rather than a forecast, and it is not a direction: heavy carry is a reason to want a larger move to justify a long, and a tailwind for a short.
```

</details>

<details><summary><b>How much oil and gas is in storage</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>How the crop is growing</b> — score n/a</summary>

```text
Wheat rated good or excellent: 48% of the US crop (week 47 of 2026)
Direction over 1 weeks: not enough readings to say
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
Contract: WHEAT-SRW - CHICAGO BOARD OF TRADE (positions as of 2026-12-16, published the following Friday)
Large speculators: net short 14.8% of open interest (549,926 contracts)
Change on the week: -0.7% of open interest
Crowding: 32% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: money going out (1 month)
Share count change: 1 week: +3.0% (6.15M) over 7d | 1 month: -3.8% (-8.38M) over 31d | 3 months: -24.9% (-71.01M) over 90d
Shares outstanding: 10.51M | fund size: 213.70M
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

