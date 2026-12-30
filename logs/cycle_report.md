# Daily report

**30 Dec 2026, 16:48 Israel time (14:48 UTC)** · 80 names checked · 0 traded · 74 with a problem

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
| India (INDA) · Sector or country | **Stop raised.** At +1.29R, following the price. Stop-loss raised 52.42 → 52.19. |
| Argentina (ARGT) · Sector or country | **Holding.** -0.01R, holding 74 shares. Stop-loss 70.80. |
| ASML (ASML) · Company | **Holding.** +0.49R, holding 2 shares. Stop-loss 1288.35. |
| Elbit Systems (ESLT) · Company | **Holding.** +2.32R, holding 5 shares. Stop-loss 814.88. |
| Royal Bank of Canada (RY) · Company | **Holding.** +0.66R, holding 1 shares. Stop-loss 184.05. |
| US media and communication (XLC) · Sector or country | **Holding.** +2.27R, holding 44 shares. Stop-loss 113.48. |

## How to read this

Once a day the system looks at every name on the list. For each one it reads five kinds of evidence and gives each kind a score from -1.00 (bad) to +1.00 (good). Then it picks a side and says how sure it is, from 0.00 to 1.00.

The three sides: **BULLISH** = the model thinks the price will go up; **BEARISH** = the model thinks the price will go down; **NEUTRAL** = the model has no clear view.

Being sure is not enough on its own. A trade only happens when confidence reaches **0.30**. Below that the system writes down what it thought and does nothing. The size of a trade, the stop-loss and every limit are decided by plain code, not by the model.

Open positions are checked first, before any new trade. When a trade has earned back what it risked (+1R), a third of it is sold and the stop-loss moves up to the entry price, so it can no longer lose. At three times that (+3R) another third is sold and the stop moves up again. The last third stays open. Every day the stop-loss also follows the price up, so a position only ever closes when its stop is hit. The stop only ever moves up.

Under each name you will find the five scores. Click a grey line to open it and see the exact evidence behind that score. The words inside quotation marks are the model's own; nothing there has been rewritten.

## Companies

### ASML (ASML) · Company — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [SK Hynix Stock Rises Premarket After $7B ASML Order](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fsk-hynix-stock-rises-premarket-092427933.html&c=4185129000239987823&mkt=en-us)  
  <sub>Yahoo Finance, 13h ago</sub>  
  The South Korean memory chipmaker is buying deep ultraviolet (DUV) lithography equipment from the Dutch company.
- [David Tepper and 11 Other Big Funds Bought ASML Last Quarter. It’s Down 24% Since. Time to Buy?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fdavid-tepper-11-other-big-102049640.html&c=1838561387539671710&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Key TakeawaysDavid Tepper’s Appaloosa and 11 other big funds opened or added to ASML stakes in the third quarter, and the stock has fallen 24% since Sept. 30.
- [SK Hynix’s ASML Deal Isn’t Micron’s Only Problem](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2fwww.barrons.com%2farticles%2fmicron-stock-sk-hynix-asml-chips-7608b374&c=15988024146758606172&mkt=en-us)  
  <sub>Barron's, 11h ago</sub>  
  SK Hynic plans to spend $7 billion on chip-making equipment from ASML over the next two years.
- [Why ASML Holding Stock Triumphed Today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2fwhy-asml-holding-stock-triumphed-today%2far-AA2kvyLt&c=18410799143222364574&mkt=en-us)  
  <sub>The Motley Fool on MSN, 26h ago</sub>  
  A pronouncement by the President was enough to juice the stock and numerous peers in the semiconductor space.
- [SK Hynix stock rises as $6.94B ASML DUV equipment deal boosts AI capacity](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2finvezz.com%2fnews%2f2026%2f12%2f30%2fsk-hynix-stock-rises-as-6-94b-asml-duv-equipment-deal-boosts-ai-capacity%2f&c=11962650057867933523&mkt=en-us)  
  <sub>Invezz, 16h ago</sub>  
  SK Hynix stock rises after a $6.94 billion ASML DUV equipment deal as the chipmaker expands memory production to meet AI demand.
- [Here's Why ASML (ASML) Fell More Than Broader Market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fhere-s-why-asml-asml-fell-more-than-broader-market%2far-AA2kzveO&c=362369585187620535&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 25h ago</sub>  
  In the latest trading session, ASML (ASML) closed at $1,375.28, marking a -1.91% move from the previous day. The stock's change was less than the S&P 500's daily loss of 0.35%. At the same time, the ...
- [(37) ASML stock analysis: market drop, Trump tariffs, & NVIDIA impact (April 2025)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2f37-asml-stock-analysis-market-drop-trump-tariffs-nvidia-impact-april-2025%2fvi-AA2kzUDJ&c=5419704875607579127&mkt=en-us)  
  <sub>YouTube on MSN, 22h ago</sub>  
  ASML stock dropped 5% after earnings. Analysis of revenue, net income, and the impact of Trump's tariffs and the AI boom. Is the stock a good buy?
- [SK Hynix and ASML: DUV Spend Lights Up AI Memory](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ea84ea4acf9b458a2b3255f9f2&url=https%3a%2f%2fnai500.com%2fblog%2f2026%2f12%2fsk-hynix-and-asml-duv-spend-lights-up-ai-memory%2f&c=16907186834862087733&mkt=en-us)  
  <sub>NAI500, 14h ago</sub>  
  Memory chips are still the market’s favorite excuse to spend like a drunken sovereign wealth fund, and SK Hynix just handed ASML another fat order to prove it.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,377.76 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 1,343.12 (+2.6%), 50d 1,422.84 (-3.2%), 200d 1,591.84 (-13.4%); 50d below 200d
Momentum: RSI(14) 50.3 | MACD -8.021 vs signal -21.108 (histogram 13.087)
Returns: 1d +0.2% | 5d +2.1% | 1m +4.7% | 3m -24.0%
52-week range: 1,069.86 - 1,989.44 (now 33.5% of the way up)
Volatility: ATR(14) 52.10 (3.8% of price) | annualised 20d 50.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductor Equipment & Materials | market cap 530.84B
Valuation: trailing P/E 33.89 | forward P/E 21.50 | P/B 1,182.63 | PEG n/a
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
Price target: mean 1,952.52 (+41.7% vs last close), range 821.88 - 2,792.48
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

- [Caterpillar Is Down 45% From Its June High. What Will It Take to Get Back to $1,050?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f703eb49c8839530c14308ddc5&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fcaterpillar-down-45-june-high-163656713.html&c=11691513743327267665&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Key TakeawaysCaterpillar is down 45% from its June 30 high. GE Vernova and Vertiv fell too as investors pulled back from AI-power stocks.
- [Catapult Sports (ASX:CAT) Expands Integrated Sports Analytics as Contracted Revenue Grows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f703eb49c8839530c14308ddc5&url=https%3a%2f%2fkalkine.com.au%2fstock-analysis%2ftechnology%2fcatapult-sports-asxcat-expands-integrated-sports-analytics-as-contracted-revenue-grows&c=15904703285792271236&mkt=en-us)  
  <sub>kalkine, 16h ago</sub>  
  Catapult Sports Limited develops sports performance monitoring, video analysis and athlete management technology for professional sporting organisations. On 30 December 2026, Catapult Sports (ASX:CAT) ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 581.66 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 567.99 (+2.4%), 50d 592.81 (-1.9%), 200d 781.85 (-25.6%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -2.293 vs signal -8.964 (histogram 6.671)
Returns: 1d -0.4% | 5d +1.3% | 1m +1.6% | 3m -28.3%
52-week range: 510.45 - 1,064.90 (now 12.8% of the way up)
Volatility: ATR(14) 17.39 (3.0% of price) | annualised 20d 41.0%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Farm & Heavy Construction Machinery | market cap 266.16B
Valuation: trailing P/E 22.83 | forward P/E 18.07 | P/B 12.39 | PEG n/a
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
Price target: mean 774.76 (+33.2% vs last close), range 575.00 - 1,013.00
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

- [ESLT Gains 18.2% in the Past Month. Can Its Earnings Rise Further?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f9652d43e0b8e658c4efc3c3dd&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feslt-gains-18-2-past-130400403.html&c=2573344180739607209&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Elbit Systems' rally puts earnings growth and a swelling backlog in focus, while delivery risks test its momentum.
- [Is ESLT Worth Buying as Earnings Growth Tests Its Rich Valuation?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f9652d43e0b8e658c4efc3c3dd&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feslt-worth-buying-earnings-growth-130700747.html&c=10935488027968438022&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  Elbit Systems' rising earnings outlook and defense backlog meet a rich valuation, putting cash generation and contract execution in focus.
- [Elbit Systems CEO sells shares for NIS 323m gain](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f9652d43e0b8e658c4efc3c3dd&url=https%3a%2f%2fen.globes.co.il%2fen%2farticle-elbit-systems-ceo-sells-shares-for-nis-323m-gain-1001569472&c=1236653237409024249&mkt=en-us)  
  <sub>Globes, 29h ago</sub>  
  Seven other executives sold shares for a combined gain of NIS 260 million. Israeli defense giant Elbit Systems (TASE: ELST; Nasdaq: ELST) CEO Bezalel Machlis has reaped the rewards on the surge in the ...
- [埃尔比特系统收涨0.62%，成交额8136.26万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f9652d43e0b8e658c4efc3c3dd&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5277172.shtml&c=4505258694798471476&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，埃尔比特系统（ESLT）收涨0.62%，报840.85美元，成交额8136.26万美元，市值393.93亿美元。 公司最新财报显示，季度营收22.52亿美元，同比增长17.2%；净利润1.78亿美元，同比增长33.39%。 公司简介 该公司开发并提供一系列用于国防、国土安全和商业航空应用的空中、陆地和海军系统及产品。该公司的系统和产品安装在新平台上，同时也执行平台现代化项目。此外，该 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 840.06 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 799.04 (+5.1%), 50d 751.23 (+11.8%), 200d 783.87 (+7.2%); 50d below 200d
Momentum: RSI(14) 67.2 | MACD 32.803 vs signal 31.254 (histogram 1.549)
Returns: 1d -0.1% | 5d -0.9% | 1m +20.0% | 3m +23.2%
52-week range: 577.71 - 1,014.33 (now 60.1% of the way up)
Volatility: ATR(14) 21.55 (2.6% of price) | annualised 20d 23.2%
Volume: 0.08x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Industrials / Aerospace & Defense | market cap 39.39B
Valuation: trailing P/E 57.66 | forward P/E 41.24 | P/B 8.61 | PEG n/a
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
Price target: mean 863.80 (+2.8% vs last close), range 739.00 - 945.00
Recent rating changes:
  - 2026-10-05 Jefferies: main, Hold -> Hold
  - 2026-08-19 JP Morgan: main, Neutral -> Neutral
  - 2026-06-24 Jefferies: main, Hold -> Hold
  - 2026-05-27 Jefferies: main, Hold -> Hold
  - 2026-05-27 JP Morgan: main, Neutral -> Neutral
  - 2026-04-13 JP Morgan: main, Neutral -> Neutral
Institutional ownership: 26.4%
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

- [GOOGL stock alert: What to know after a hacker stole code from Gemini AI models](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ec4ed74436a8bd86d45b78942a&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fgoogl-stock-alert-what-to-know-after-a-hacker-stole-code-from-gemini-ai-models%2far-AA2kzxB7&c=12788533516182810725&mkt=en-us)  
  <sub>Barchart on MSN, 26h ago</sub>  
  Alphabet (GOOGL)(GOOG) shares came under pressure Tuesday after the tech giant confirmed a hacker stole proprietary code from two of its widely available artificial intelligence (AI) models. The ...
- [Alphabet Stock Price Prediction: What Could GOOGL Be Worth by 2030?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ec4ed74436a8bd86d45b78942a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2falphabet-stock-price-prediction-could-154506318.html&c=15316020280049422922&mkt=en-us)  
  <sub>Yahoo Finance, 31h ago</sub>  
  Quick Read Alphabet stock could reach $450 to $550 by 2030 in a base-case scenario, representing roughly 54% to 88% upside from its Dec. 24, 2026, closing price of $292.91. The forecast depends on ...
- [Google’s New Gemini Helium AI Model Cuts Coding Costs Up to 30% and Impresses Elon Musk. Here’s What That Means for GOOGL Stock.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ec4ed74436a8bd86d45b78942a&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2fgoogle-gemini-helium-ai-model-203851174.html&c=18086101941996809271&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  Helium is now available in the Gemini app, the AI Mode in Search for paying subscribers, and Google's tools for developers. It's not the most powerful model, but its purpose is to help with everyday ...
- [Google Finds ‘No Signs Of Model Tampering’ After Hacker Copies Code From 2 Gemini Models, Calls For ‘Collective Defense’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ec4ed74436a8bd86d45b78942a&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fgoogle-finds-no-signs-of-model-tampering-after-hacker-copies-code-from-2-gemini-models-calls-for-collective-defense%2fcNdwzReRafb&c=8722881727193066435&mkt=en-us)  
  <sub>Stocktwits, 30h ago</sub>  
  Alphabet’s Google (GOOG, GOOGL) said in a blog post on Tuesday that it found no signs of tampering with two of its Gemini AI models after a hacker accessed a standalone cloud testing environment and ...
- [Sundar Pichai's GSU Vesting on Dec 25, 2026: 3,674 Shares Converted and Tax Withholding Details](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ec4ed74436a8bd86d45b78942a&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2fsundar-pichais-gsu-vesting-on-dec-25-2026-3674-shares-converted-and-tax-withholding-details&c=1187168503243245367&mkt=en-us)  
  <sub>Kalkine Media, 20h ago</sub>  
  Alphabet Inc. CEO Sundar Pichai disclosed a GSU vesting event on December 25, 2026, involving the conversion of 3,674 units to Class C Capital Stock and the withholding of 3,708 units at $289.20 per ...
- [Alphabet Reveals December 2026 Cyberattack Resulting in Gemini AI Model Code Theft](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ec4ed74436a8bd86d45b78942a&url=https%3a%2f%2fkalkinemedia.com%2fus%2fnews%2fannouncements%2falphabet-reveals-december-2026-cyberattack-resulting-in-gemini-ai-model-code-theft&c=17727719083162370550&mkt=en-us)  
  <sub>Kalkine Media, 30h ago</sub>  
  Alphabet Reports Breach in Google Cloud Testing Environment Affecting Gemini 4 AI Model Code Alphabet Inc. NASDAQ:GOOGL GOOGL (NASDAQ:GOOGL) filed a Form 8-K under Item 1.05 (Material Cybersecurity ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 284.05 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 282.21 (+0.7%), 50d 289.14 (-1.8%), 200d 333.64 (-14.9%); 50d below 200d
Momentum: RSI(14) 48.8 | MACD -0.578 vs signal -2.507 (histogram 1.929)
Returns: 1d -0.5% | 5d -2.0% | 1m -3.8% | 3m -17.4%
52-week range: 262.57 - 402.62 (now 15.3% of the way up)
Volatility: ATR(14) 8.15 (2.9% of price) | annualised 20d 31.4%
Volume: 0.06x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Communication Services / Internet Content & Information | market cap 3.49T
Valuation: trailing P/E 14.83 | forward P/E 18.37 | P/B 5.29 | PEG n/a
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
Price target: mean 393.44 (+38.5% vs last close), range 300.00 - 500.00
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

- [HDB Financial Services Ltd Breaches 52-Week Low, Touches New All-Time Low at Rs 486.9](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f2adb34a4aaa99c0c66ecac28b&url=https%3a%2f%2fwww.marketsmojo.com%2fnews%2fstocks-in-action%2fhdb-financial-services-ltd-hits-all-time-low-amidst-prolonged-downtrend-4310051&c=7230399712739447105&mkt=en-us)  
  <sub>marketsmojo, 19h ago</sub>  
  The pace of decline in HDB Financial Services Ltd accelerated sharply as the stock hit a fresh all-time low of Rs 486.9 on 30 Dec 2026, extending its ...
- [HDFC Bank stock faces US class action after Achmea appointment](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f2adb34a4aaa99c0c66ecac28b&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2fhdfc-bank-stock-faces-us-class-action-after-achmea-appointment%2f70711153&c=8314383008467400794&mkt=en-us)  
  <sub>Ad Hoc News, 13h ago</sub>  
  HDFC Bank stock faces a US securities case after a court selected Achmea as lead plaintiff. The lender rejects the allegations and will defend itself. A New York court selected Achmea as lead ...
- [HDFC Bank shares dip around 2%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f2adb34a4aaa99c0c66ecac28b&url=https%3a%2f%2fwww.thehindubusinessline.com%2fmarkets%2fstock-markets%2fhdfc-bank-shares-dip-around-2%2farticle71871943.ece&c=6191211039636000311&mkt=en-us)  
  <sub>The Hindu BusinessLine, 21h ago</sub>  
  HDFC Bank stock slides near 2% as court case and target raise shuffle trading, with mixed weekly and yearly performance indicators.
- [Banking Stocks to Buy: Nuvama prefers banks over NBFCs, bets on ICICI Bank, HDFC Bank and Kotak Bank | Here's why](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f2adb34a4aaa99c0c66ecac28b&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fbanking-stocks-to-buy-nuvama-prefers-banks-over-nbfcs-bets-on-icici-bank-hdfc-bank-and-kotak-bank-heres-why%2far-AA2kBcHe&c=9028224388970347102&mkt=en-us)  
  <sub>Mint on MSN, 12h ago</sub>  
  Nuvama says global investors are showing renewed interest in Indian financial stocks, favouring large private banks over NBFCs. It cites stronger growth, margins, asset quality and valuations.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.37 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 28.34 (-3.4%), 50d 26.32 (+4.0%), 200d 24.84 (+10.2%); 50d above 200d
Momentum: RSI(14) 45.1 | MACD 0.338 vs signal 0.603 (histogram -0.264)
Returns: 1d -2.0% | 5d -3.2% | 1m -4.8% | 3m +22.5%
52-week range: 21.36 - 36.54 (now 39.6% of the way up)
Volatility: ATR(14) 0.55 (2.0% of price) | annualised 20d 20.9%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Regional | market cap 140.83B
Valuation: trailing P/E 17.66 | forward P/E 18.91 | P/B 10.90 | PEG n/a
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
Price target: mean 31.80 (+16.2% vs last close), range 26.20 - 36.00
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

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 310.92 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 307.90 (+1.0%), 50d 322.97 (-3.7%), 200d 326.50 (-4.8%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -3.602 vs signal -5.686 (histogram 2.084)
Returns: 1d -0.1% | 5d +1.1% | 1m -3.5% | 3m -6.0%
52-week range: 282.84 - 365.18 (now 34.1% of the way up)
Volatility: ATR(14) 5.40 (1.7% of price) | annualised 20d 21.7%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 825.68B
Valuation: trailing P/E 13.04 | forward P/E 12.14 | P/B 2.35 | PEG n/a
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
Price target: mean 369.96 (+19.0% vs last close), range 312.00 - 425.00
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
(2 grant/option/gift transaction(s) excluded — compensation, not a view on the price)
```

</details>

<details><summary><b>Who is positioned how</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

_Not available today._

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 10 headline(s), none naming JPM)

### Eli Lilly (LLY) · Company — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Own Eli Lilly? Its Supply Quiet Is Good News](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f3e4e54c0fba0e6f912c9127ab&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fown-eli-lilly-supply-quiet-121539800.html&c=14064381076008584927&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  At Tuesday's close, Eli Lilly stock cost about 44 times the company's earnings over the past year, roughly twice the S&P 500's 22 times. At that price, you want to know what management thinks you are ...
- [What Are Eli Lilly Stock Holders Overlooking?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f3e4e54c0fba0e6f912c9127ab&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feli-lilly-stock-holders-overlooking-202740300.html&c=762484720364459327&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The number that should worry an Eli Lilly holder is the price Lilly gets for its drugs in the US. Once a one-time adjustment to its rebate estimates is left out, those prices fell 10% in the quarter ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,359.51 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 1,364.20 (-0.3%), 50d 1,368.50 (-0.7%), 200d 1,163.57 (+16.8%); 50d above 200d
Momentum: RSI(14) 51.0 | MACD -7.540 vs signal -6.443 (histogram -1.097)
Returns: 1d +0.7% | 5d +2.9% | 1m -2.5% | 3m +17.5%
52-week range: 851.21 - 1,443.50 (now 85.8% of the way up)
Volatility: ATR(14) 28.78 (2.1% of price) | annualised 20d 20.0%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 1.21T
Valuation: trailing P/E 44.11 | forward P/E 26.71 | P/B 30.08 | PEG n/a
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
Price target: mean 1,531.43 (+12.6% vs last close), range 960.00 - 1,795.00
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

- [MercadoLibre Stock Is 42% Off Its High, and an Insider Is Buying](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fc696e405cbd1302fce0af649a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmercadolibre-stock-42-off-high-161233680.html&c=14503298072117917722&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  A director put $5 million of his own money into MercadoLibre, then watched it sink underwater within days. Brazil's new tax law, a thinning margin, and a swelling loan book now decide whether his bet ...
- [MercadoLibre Is Down 36% From Its January High. What Will It Take to Get Back to $2,300?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fc696e405cbd1302fce0af649a&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fmercadolibre-down-36-january-high-132048476.html&c=13494064726364091271&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  Key TakeawaysMercadoLibre is down 36% from its January high. It missed on profit twice, Brazil’s election also swung Nu Holdings, and Brazil passed a new 5% digital tax.
- [MercadoLibre收跌1.45%，成交额4.29亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fc696e405cbd1302fce0af649a&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9427700.shtml&c=7039758246074348830&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，MercadoLibre（MELI）收跌1.45%，报1493.68美元，成交额4.29亿美元，市值757.25亿美元。 公司最新财报显示，季度营收107.5亿美元，同比增长45.09%；净利润4.48亿美元，同比增长6.41%。 公司简介 该公司的电子商务产品通过互联网平台实现零售和批发，旨在为用户提供一系列服务以促进商业交易。该公司的地理覆盖范围包括拉丁美洲的约18个国家。该公司 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 1,481.74 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 1,472.99 (+0.6%), 50d 1,535.16 (-3.5%), 200d 1,717.24 (-13.7%); 50d below 200d
Momentum: RSI(14) 47.9 | MACD -6.661 vs signal -17.829 (histogram 11.168)
Returns: 1d -0.8% | 5d -1.8% | 1m -3.9% | 3m -14.3%
52-week range: 1,355.00 - 2,295.00 (now 13.5% of the way up)
Volatility: ATR(14) 43.28 (2.9% of price) | annualised 20d 26.1%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Internet Retail | market cap 75.12B
Valuation: trailing P/E 39.10 | forward P/E 28.15 | P/B 9.16 | PEG n/a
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
Price target: mean 2,120.07 (+43.1% vs last close), range 1,600.00 - 2,700.00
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

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Microsoft Stock Could Be the Top Dow Name to Bet on for a Bounce in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fwhy-microsoft-stock-could-top-165004382.html&c=16499453253173949682&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Microsoft (MSFT) closed at $466.63 on Dec. 24, up about 10% from its Dec. 15 low near $422, after one of its weakest weekly stretches in years. The stock has been up only two of the past 10 weeks. The ...
- [Microsoft Stock Is Approaching a Potential Turning Point. Here’s What Comes Next.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f29%2fmicrosoft-stock-is-approaching-a-potential-turning-point-heres-what-comes-next%2f&c=14573867244577878606&mkt=en-us)  
  <sub>24/7 Wall St., 30h ago</sub>  
  Azure just crossed $100 billion and Copilot has 30 million paid seats, yet Microsoft shares are slightly negative for the year. Wall Street sees a big rebound ahead, but a rich valuation and a $170 ...
- [Should You Buy Microsoft Stock Before Jan. 27?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f30%2fshould-you-buy-microsoft-stock-before-jan-27%2f&c=3069555054560129761&mkt=en-us)  
  <sub>The Motley Fool, 11h ago</sub>  
  The market's responses to the tech giant's last few quarterly reports offer a pretty good indicator of how it will respond to the next one.
- [Microsoft's Valuation Has Compressed For Good Reason](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4981073-microsofts-valuation-has-compressed-for-good-reason&c=650961657954764124&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Microsoft's near-50% Azure growth is set against free cash flow falling from $60B to under $27B after finance leases and stock-based compensation.
- [Microsoft: Still A Quality Growth Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4981013-microsoft-still-a-quality-growth-stock&c=13271316105205855770&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  Q1 revenue rose 19% and Copilot credit customers grew over 75% sequentially, while AI efficiencies could expand margins.
- [Microsoft's Own Leaders Are Worried About AI. Should Stock Investors Be?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2ffinance.yahoo.com%2ftechnology%2fai%2farticles%2fmicrosofts-own-leaders-worried-ai-042838272.html&c=5308501770421715423&mkt=en-us)  
  <sub>Yahoo Finance, 18h ago</sub>  
  Neither leader is turning against AI. For Microsoft shareholders, the bigger risk may be whether growth keeps pace with that spending. Mustafa Suleyman, who runs Microsoft AI, published 15 predictions ...
- [Microsoft Turned $1,000 Into More Than $7,300 in 10 Years Before Counting Dividends](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e6979a4a4ab2a4271bd5b62b1c&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f29%2fmicrosoft-turned-1000-into-more-than-7300-in-10-years-before-counting-dividends%2f&c=12242550172500488207&mkt=en-us)  
  <sub>24/7 Wall St., 28h ago</sub>  
  Microsoft rebuilt itself around the cloud and AI, and long-term holders cashed in. Yet the past year has punished new buyers while a $170 billion spending plan raises a nagging question about who ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 462.02 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 453.24 (+1.9%), 50d 491.37 (-6.0%), 200d 451.42 (+2.3%); 50d above 200d
Momentum: RSI(14) 47.6 | MACD -7.691 vs signal -12.375 (histogram 4.685)
Returns: 1d +0.0% | 5d +0.7% | 1m -5.2% | 3m -9.9%
52-week range: 352.83 - 555.80 (now 53.8% of the way up)
Volatility: ATR(14) 11.80 (2.6% of price) | annualised 20d 37.1%
Volume: 0.03x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Software - Infrastructure | market cap 3.43T
Valuation: trailing P/E 24.11 | forward P/E 19.07 | P/B 7.29 | PEG n/a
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
Price target: mean 635.32 (+37.5% vs last close), range 440.00 - 870.00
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

- [‘Everyone Has a Tax Loss,’ Says Jim Cramer of NVIDIA. The Stock Has Tumbled 24% This Year. Here’s What It Means for a 65-Year-Old With $200,000 in NVDA](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2feveryone-tax-loss-says-jim-170229310.html&c=2102076999089683893&mkt=en-us)  
  <sub>Yahoo Finance, 30h ago</sub>  
  Revenue doubled, guidance keeps climbing, and still NVIDIA holders are staring at red ink while rival chip stocks soar. Two investors with the same 1,417 shares face opposite tax problems before ...
- [Dan Ives flags 'black cloud' over NVDA stock ahead of CES 2027 — sees more probes into Blackwell's path to China](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fdan-ives-flags-black-cloud-over-nvda-stock-ahead-of-ces-2027-sees-more-probes-into-blackwell-s-path-to-china%2far-AA2kzrwk&c=2390111988845160806&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 18h ago</sub>  
  Ives called Megaspeed the “elephant in the room” as Jensen Huang prepares to demonstrate his leadership of Nvidia and the broader tech industry heading into 2027.
- [What's going on with Nvidia stock on Wednesday?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fwhat-s-going-on-with-nvidia-stock-on-wednesday%2far-AA2kCJ8x&c=8208879068069007155&mkt=en-us)  
  <sub>Benzinga on MSN, 9h ago</sub>  
  Nvidia Corp. (NASDAQ:NVDA) stock ticked higher in Wednesday’s premarket session, as risk appetite stayed steady for large technology companies. At the same time, Nasdaq futures are down 0.09% and S&P ...
- [Nvidia Stock Is Still Down 25% in 2026, and Now Its Distributors Are Seeing Cancellations](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fnvidia-stock-still-down-25-133734587.html&c=12780912219224461749&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  A single unnamed executive says buyers are pulling back at the edge of Nvidia's sales channel, just as the chipmaker has $390 billion in supply promises to honor. Does the weakest Magnificent Seven ...
- [Nvidia Bull vs. Bear: What Has to Go Right (or Wrong) for the Stock in 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fwww.fool.com%2finvesting%2f2026%2f12%2f29%2fnvidia-bull-vs-bear-what-has-to-go-right-or-wrong-for-the-stock-in-2027%2f&c=10676783640288075402&mkt=en-us)  
  <sub>The Motley Fool, 30h ago</sub>  
  While Nvidia has recently faced substantial downside volatility, the stock actually has a lot going for it. For starters, that big pullback means the company's valuation multiples have been pushed ...
- [Ed Yardeni Sees NVDA Posing A New Threat To OpenAI And Anthropic — Says Wall Street’s Bearish Mood Is Bullish For 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fed-yardeni-nvda-new-threat-openai-anthropic-wall-street-bearish-mood-bullish-2027%2fcNdypb9Rafv&c=10754148085349046591&mkt=en-us)  
  <sub>Stocktwits, 17h ago</sub>  
  Yardeni sees persistent investor pessimism as a contrarian bullish signal and warned that following “perma bears” could leave investors missing market rebounds.
- [$10,000 in Nvidia Stock vs. $10,000 in Broadcom: Which Could Be Worth More by 2030?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f29%2f10000-in-nvidia-stock-vs-10000-in-broadcom-which-could-be-worth-more-by-2030%2f&c=4456755477819338405&mkt=en-us)  
  <sub>24/7 Wall St., 29h ago</sub>  
  One AI chip giant is sinking this year while the other keeps climbing, yet a five-year price model sees a surprising gap between them. A CEO exit, export curbs, and a custom chip surge complicate ...
- [NVDA, BE, GEV, EOSE In Focus As Trump’s AI Ambitions Hit A Power Snag — America’s Largest Grid Operator Flags 2027 Risks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fstocktwits.com%2fnews-articles%2fmarkets%2fequity%2fnvda-be-gev-eose-trump-ai-ambitions-power-snag-america-largest-grid-operator-2027-risks%2fcNdyoEgRaft&c=10486941798668485576&mkt=en-us)  
  <sub>Stocktwits, 17h ago</sub>  
  PJM said even 4 gigawatts of new generating capacity in 2026 won’t keep pace with rising electricity demand, challenging Trump’s AI ambitions.
- [Nvidia: Why I'm Finally Leaning Bullish - With Reservations (Rating Upgrade)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980903-nvidia-why-im-finally-leaning-bullish-with-reservations-rating-upgrade&c=12438859987218782056&mkt=en-us)  
  <sub>Seeking Alpha, 29h ago</sub>  
  The bull case for Nvidia Corporation: its moat could stay wide for at least 3-5 more years, and AI spending meeting expectations could support today's price.
- [The Best AI Stock to Buy Right Now With $1,000 (Hint: It's Down More Than 40%)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517e8eac044c982318f0ff1eb458b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-best-ai-stock-to-buy-right-now-with-1000-hint-its-down-more-than-40%2far-AA2kxXLQ&c=2379411332341673432&mkt=en-us)  
  <sub>The Motley Fool on MSN, 31h ago</sub>  
  Nvidia's growth will push it to new heights in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 137.18 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 135.55 (+1.2%), 50d 162.62 (-15.6%), 200d 197.43 (-30.5%); 50d below 200d
Momentum: RSI(14) 44.1 | MACD -5.672 vs signal -8.660 (histogram 2.989)
Returns: 1d -2.1% | 5d +1.7% | 1m -10.1% | 3m -39.9%
52-week range: 119.22 - 239.24 (now 15.0% of the way up)
Volatility: ATR(14) 7.67 (5.6% of price) | annualised 20d 69.1%
Volume: 0.07x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Technology / Semiconductors | market cap 3.29T
Valuation: trailing P/E 14.73 | forward P/E 8.24 | P/B 12.37 | PEG n/a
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
Price target: mean 231.90 (+69.1% vs last close), range 135.00 - 360.00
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
Last 180 days: bought 3,193,235 shares in 11 transaction(s) | sold 4,358,102 shares in 8
Net: -1,164,867 shares (-0.1% of insider holdings) | insiders hold 973,199,936 shares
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

- [Pricing pressure at Novo Nordisk, flagpole formation at Singulus and Lahontan Gold poised for a rebound?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f44def4df4b5fa965a1124c677&url=https%3a%2f%2fwww.msn.com%2fen-ca%2fnews%2fother%2fpricing-pressure-at-novo-nordisk-flagpole-formation-at-singulus-and-lahontan-gold-poised-for-a-rebound%2far-AA2kAaLu&c=18160095136962292796&mkt=en-us)  
  <sub>Stockhouse on MSN, 18h ago</sub>  
  The Market Leader Is Forced to Cut Prices Even a pharmaceutical giant is not spared headwinds when rivals such as Eli Lilly set the pace. US list prices for Wegovy will fall by around 50% to USD 675 ...
- [Biotech rally 2027: Who will make history? Bayer, BioNxt, Eli Lilly, Evotec and Novo Nordisk in the spotlight](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f44def4df4b5fa965a1124c677&url=https%3a%2f%2fwww.msn.com%2fen-ca%2fmoney%2fgeneral%2fbiotech-rally-2027-who-will-make-history-bayer-bionxt-eli-lilly-evotec-and-novo-nordisk-in-the-spotlight%2far-AA2kA6pc&c=17743371298872833071&mkt=en-us)  
  <sub>Stockhouse on MSN, 18h ago</sub>  
  Bayer: Moving Beyond the Glyphosate Shock, Shifting into Pharma Growth Gear Bayer shares end the 2026 stock market year as one of the DAX winners. With prices above EUR 55, the Leverkusen fan base is ...
- [Novo Nordisk stock consolidates as buyers show support near key levels](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f44def4df4b5fa965a1124c677&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4897529-novo-nordisk-slides-0-91percent-to%2f&c=5015060344208287315&mkt=en-us)  
  <sub>tradersunion, 32h ago</sub>  
  Novo Nordisk stock trades at $40.18 today, down 0.91%. NVO remains above key short-term moving averages but below long-term resistance.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.42 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 40.16 (+0.6%), 50d 40.12 (+0.7%), 200d 42.60 (-5.1%); 50d below 200d
Momentum: RSI(14) 52.7 | MACD -0.118 vs signal -0.185 (histogram 0.067)
Returns: 1d +0.3% | 5d +4.3% | 1m -1.8% | 3m +6.6%
52-week range: 35.29 - 63.98 (now 17.9% of the way up)
Volatility: ATR(14) 0.88 (2.2% of price) | annualised 20d 26.8%
Volume: 0.05x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - General | market cap 177.91B
Valuation: trailing P/E 10.23 | forward P/E 11.51 | P/B 5.45 | PEG n/a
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
Price target: mean 44.71 (+10.6% vs last close), range 38.11 - 61.93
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

- [Nike vs. Procter & Gamble: Should Investors Bet on a Turnaround or Play It Safe in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fd7543491aaeaf05aa3286e645&url=https%3a%2f%2fwww.fool.com%2fcoverage%2fbetter-buy%2f2026%2f12%2f30%2fnike-vs-procter-and-gamble-should-investors-bet-on-a-turnaround-or-play-it-safe-in-2027%2f&c=17460065322484389654&mkt=en-us)  
  <sub>The Motley Fool, 13h ago</sub>  
  One company is fighting to restore its former strength, while the other offers dependable profits and cash flow, creating two very different opportunities for investors in 2027.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 175.82 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 174.56 (+0.7%), 50d 169.74 (+3.6%), 200d 152.26 (+15.5%); 50d above 200d
Momentum: RSI(14) 60.2 | MACD 1.617 vs signal 1.818 (histogram -0.201)
Returns: 1d +0.3% | 5d +1.1% | 1m +1.7% | 3m +21.0%
52-week range: 138.04 - 177.08 (now 96.8% of the way up)
Volatility: ATR(14) 2.29 (1.3% of price) | annualised 20d 11.6%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Defensive / Household & Personal Products | market cap 407.44B
Valuation: trailing P/E 26.47 | forward P/E 23.63 | P/B 7.50 | PEG n/a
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
Price target: mean 181.48 (+3.2% vs last close), range 151.00 - 205.00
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

- [Royal Bank of Canada stock forecast: Price likely to consolidate below C$264.48 resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f046054230866b7288847bd126&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4897373-royal-bank-of-canada-rises%2f&c=16191313875700797026&mkt=en-us)  
  <sub>tradersunion, 32h ago</sub>  
  Royal Bank of Canada stock is up 0.29% today, trading at C$263.14, with intraday momentum favoring buyers amid low volatility.
- [Royal Bank of Canada stock files Nasdaq-100 buffer notes](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f046054230866b7288847bd126&url=https%3a%2f%2fwww.ad-hoc-news.de%2fboerse%2fnews%2fcorporate-news%2froyal-bank-of-canada-stock-files-nasdaq-100-buffer-notes%2f70711722&c=9602288115759769896&mkt=en-us)  
  <sub>Ad Hoc News, 9h ago</sub>  
  Royal Bank of Canada filed a preliminary pricing supplement with the SEC for Capped Return Buffer Notes linked to the Nasdaq-100 Index. The filing is dated December 28, 2026, and lists December 30, ...
- [Royal Bank of Canada](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f046054230866b7288847bd126&url=https%3a%2f%2fmarkets.financialcontent.com%2fstartribune%2fquote%2fny%3ary&c=17694635556520958713&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Royal Bank of Canada is publicly traded on the New York Stock Exchange. What exchange does Royal Bank of Canada trade on? Royal Bank of Canada trades on the New York Stock Exchange. What is the ...
- [Royal Bank of Canada stock rises Tuesday, outperforms market](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f046054230866b7288847bd126&url=https%3a%2f%2fwww.marketwatch.com%2fdata-news%2froyal-bank-of-canada-stock-rises-tuesday-outperforms-market-63e83db6-322f039e035d&c=12707802849185698844&mkt=en-us)  
  <sub>MarketWatch, 25h ago</sub>  
  Royal Bank of Canada closed 13.7% short of its 52-week high of C$306.38, which the company reached on July 16th. Supported by world-class markets data from Dow Jones and FactSet, and partnering with ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 183.79 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 183.05 (+0.4%), 50d 192.18 (-4.4%), 200d 193.62 (-5.1%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -2.477 vs signal -3.412 (histogram 0.935)
Returns: 1d +0.3% | 5d +1.4% | 1m -2.1% | 3m -6.5%
52-week range: 157.85 - 217.87 (now 43.2% of the way up)
Volatility: ATR(14) 2.62 (1.4% of price) | annualised 20d 18.3%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Financial Services / Banks - Diversified | market cap 252.88B
Valuation: trailing P/E 16.07 | forward P/E 13.19 | P/B 2.67 | PEG n/a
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
Price target: mean 200.80 (+9.3% vs last close), range 180.36 - 220.94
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

- [Teva- Pharmaceutical Industries Ltd](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f669214f65be65816cc694cad1&url=https%3a%2f%2f247wallst.com%2fcompanies%2fteva%2fprice-prediction%2f&c=794072516609112509&mkt=en-us)  
  <sub>24/7 Wall St, 26h ago</sub>  
  Looking ahead to 2030, our model projects TEVA could trade at an average price of $73.50, with a potential range between $55.13 and $91.88. This represents a potential 83.3% return from today’s price.
- [Teva Pharmaceutical Industries Limited Ordinary Shares](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517f669214f65be65816cc694cad1&url=https%3a%2f%2fmarkets.financialcontent.com%2fprnews.pre%2fquote%2fny%3ateva&c=14309239860418300266&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Teva Pharmaceutical Industries Limited Ordinary Shares is publicly traded on the New York Stock Exchange. What exchange does Teva Pharmaceutical Industries Limited Ordinary Shares trade on? Teva ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 39.76 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 39.44 (+0.8%), 50d 40.48 (-1.8%), 200d 36.12 (+10.1%); 50d above 200d
Momentum: RSI(14) 49.1 | MACD -0.030 vs signal -0.187 (histogram 0.157)
Returns: 1d -0.1% | 5d -2.7% | 1m -0.9% | 3m +0.4%
52-week range: 28.35 - 44.50 (now 70.7% of the way up)
Volatility: ATR(14) 1.08 (2.7% of price) | annualised 20d 28.7%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Healthcare / Drug Manufacturers - Specialty & Generic | market cap 46.39B
Valuation: trailing P/E 92.47 | forward P/E 12.72 | P/B 5.81 | PEG n/a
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

- [Toyota Motor Corporation American Depositary Shares (Each representing ten Ordinary Shares)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fa67fc47058d183985fa5635ec&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fstocks%2ftm-stock&c=6334363446814354662&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 222.02 +2.16 (+0.98%) No data available Try again later Founded in 1937, Toyota is one of the world's largest automakers, with 11.3 million units sold at retail in fiscal 2026, including ...
- [Toyota Motor Corporation Common Stock](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fa67fc47058d183985fa5635ec&url=https%3a%2f%2fmarkets.financialcontent.com%2fprnews.pressre%2fquote%2fny%3atm&c=12039001676800066601&mkt=en-us)  
  <sub>markets.financialcontent, 26h ago</sub>  
  Yes. Toyota Motor Corporation Common Stock is publicly traded on the New York Stock Exchange. What exchange does Toyota Motor Corporation Common Stock trade on? Toyota Motor Corporation Common Stock ...
- [YieldMax(TM) RBLX Option Income Strategy ETF (RBLY)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517fa67fc47058d183985fa5635ec&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fRBLY%2fchart%2f&c=18427245070121303409&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 223.15 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 213.46 (+4.5%), 50d 209.25 (+6.6%), 200d 194.66 (+14.6%); 50d above 200d
Momentum: RSI(14) 63.6 | MACD 3.358 vs signal 2.303 (histogram 1.056)
Returns: 1d +1.5% | 5d +0.9% | 1m +5.0% | 3m +21.9%
52-week range: 166.50 - 248.29 (now 69.3% of the way up)
Volatility: ATR(14) 4.06 (1.8% of price) | annualised 20d 29.6%
Volume: 0.04x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Consumer Cyclical / Auto Manufacturers | market cap 261.82B
Valuation: trailing P/E 10.18 | forward P/E 14.14 | P/B 17.76 | PEG n/a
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
Price target: mean 238.08 (+6.7% vs last close), range 230.00 - 253.00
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

- [Unusual ExxonMobil call option activity today - investors bullish on XOM](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ff2c3d4a5ca08e921e9cd2287f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2funusual-exxonmobil-call-option-activity-today-investors-bullish-on-xom%2far-AA2kz7HZ&c=4135631691944778483&mkt=en-us)  
  <sub>Barchart on MSN, 28h ago</sub>  
  Today's heavy call option activity in ExxonMobil Holdings Corp. (XOM) call options expiring in just over two weeks shows investors are bullish on XOM. I wrote about this in a prior Barchart article on ...
- [XOM stock heads for best year since 2022 — why this analyst cut its price target](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ff2c3d4a5ca08e921e9cd2287f&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftop-stocks%2fxom-stock-heads-for-best-year-since-2022-why-this-analyst-cut-its-price-target%2far-AA2kzDRS&c=7923770674519543370&mkt=en-us)  
  <sub>Stocktwits on MSN, 20h ago</sub>  
  The company’s shares have gained nearly 39% year-to-date. ・TD Cowen lowered the price target on ExxonMobil to $189 from $193 and maintained a ‘Buy’ rating. ・The firm cited an update in the company’s ...
- [John D. Rockefeller Told a Priest to ‘Buy Standard Oil’ When the Supreme Court Broke Up His Company. A Quarter of Exxon Mobil’s Dividend Is Now More Than $4 Billion a ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ff2c3d4a5ca08e921e9cd2287f&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fjohn-d-rockefeller-told-priest-024700113.html&c=16559639796151416733&mkt=en-us)  
  <sub>Yahoo Finance, 20h ago</sub>  
  John D. Rockefeller kept his quarter of Standard Oil when the Supreme Court broke it up in 1911, and his fortune tripled. The same share of Exxon Mobil's dividends today would be more than $4 billion ...
- [Exxon Mobil Is Up 30% This Year and CNBC’s Jim Lebenthal Thinks the Energy Bull Market Is Just Beginning](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ff2c3d4a5ca08e921e9cd2287f&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f29%2fexxon-mobil-is-up-30-this-year-and-cnbcs-jim-lebenthal-thinks-the-energy-bull-market-is-just-beginning%2f&c=16541513908882250579&mkt=en-us)  
  <sub>24/7 Wall St., 32h ago</sub>  
  A Cerity Partners portfolio manager says energy has shed its boom-and-bust label, and he blames something bigger than the war with Iran. One LNG exporter shows his case at work, but price swings could ...
- [Exxon Mobil (XOM) share price](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3517ff2c3d4a5ca08e921e9cd2287f&url=https%3a%2f%2feconomictimes.indiatimes.com%2fmarkets%2fus-stocks%2fexxonmobil-holdings-corporation%2fxom&c=7725295780730614059&mkt=en-us)  
  <sub>The Economic Times, 9h ago</sub>  
  Exxon Mobil Corporation, stylized as ExxonMobil, is an American multinational oil and gas corporation headquartered in Irving, Texas. It is the largest direct descendant of John D. Rockefeller's ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

_Not available today._

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 161.84 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 157.88 (+2.5%), 50d 165.13 (-2.0%), 200d 157.79 (+2.6%); 50d above 200d
Momentum: RSI(14) 54.3 | MACD -0.740 vs signal -2.153 (histogram 1.413)
Returns: 1d -0.6% | 5d +2.0% | 1m +0.2% | 3m -0.6%
52-week range: 118.49 - 187.25 (now 63.0% of the way up)
Volatility: ATR(14) 3.00 (1.9% of price) | annualised 20d 28.4%
Volume: 0.02x the 20-day average
```

</details>

<details><summary><b>Company numbers</b> — score n/a</summary>

```text
Sector: Energy / Oil & Gas Integrated | market cap 660.16B
Valuation: trailing P/E 16.65 | forward P/E 13.29 | P/B 2.48 | PEG n/a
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
Price target: mean 183.39 (+13.3% vs last close), range 162.00 - 213.00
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

- [DBA Breaks Below $25.66 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35185627cb4585b95f31bf3d2f2ee1&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f52%2fDBA_Movement_as_an_Input_in_Quant_Signal_Sets_122926063001_1798587003.html&c=15176567593118322474&mkt=en-us)  
  <sub>Stock Traders Daily, 23h ago</sub>  
  DBA broke below long-term support at $25.66 on Dec 28; that level now acts as resistance. Mixed signals across timeframes. Dec 29 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 25.38 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 26.03 (-2.5%), 50d 26.45 (-4.0%), 200d 27.41 (-7.4%); 50d below 200d
Momentum: RSI(14) 32.8 | MACD -0.291 vs signal -0.250 (histogram -0.041)
Returns: 1d -0.3% | 5d -0.8% | 1m -4.1% | 3m -9.8%
52-week range: 25.38 - 29.49 (now 0.0% of the way up)
Volatility: ATR(14) 0.24 (1.0% of price) | annualised 20d 10.4%
Volume: 0.05x the 20-day average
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
Three-year record: +10.5% a year | beta to the market 0.35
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 27.60M | fund size: 700.49M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Commodities basket (DBC) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Wells Fargo sees a commodity comeback in 2027: 3 ETFs to watch as supply risks mount](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182d41494905b3c8db0c91f13914&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fwells-fargo-sees-a-commodity-comeback-in-2027-3-etfs-to-watch-as-supply-risks-mount%2far-AA2kzfcA&c=12189428172950916348&mkt=en-us)  
  <sub>Benzinga on MSN, 27h ago</sub>  
  Unresolved geopolitical tensions leave markets vulnerable to further supply shocks, according to Wells Fargo global real assets analyst Mason Mendez. The U.S.-Iran conflict, for example, disrupted ...
- [DBC - Invesco DB Commodity Index Tracking Fund ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182d41494905b3c8db0c91f13914&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fDBC%2fdividends%2fdividend-growth&c=12110796109242175452&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [商品指数ETF-PowerShares DB收跌0.96%，成交额1549.1万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182d41494905b3c8db0c91f13914&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5306713.shtml&c=13259000807523198855&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，商品指数ETF-PowerShares DB（DBC）收跌0.96%，报27.8美元，成交额1549.1万美元，市值14.25亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.56 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 28.89 (-4.6%), 50d 30.39 (-9.3%), 200d 30.18 (-8.7%); 50d above 200d
Momentum: RSI(14) 28.4 | MACD -0.649 vs signal -0.605 (histogram -0.044)
Returns: 1d -0.9% | 5d -3.8% | 1m -6.2% | 3m -14.7%
52-week range: 22.36 - 34.10 (now 44.3% of the way up)
Volatility: ATR(14) 0.40 (1.4% of price) | annualised 20d 16.8%
Volume: 0.14x the 20-day average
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
Three-year record: +12.4% a year | beta to the market 1.09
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 111.40M | fund size: 3.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Developing country bonds (EMB) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Why Look at iShares EMB (NASDAQ:EMB) for Emerging Market Dollar Debt?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182b2fb54f4ab7895711c7ab8739&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fwhy-look-at-ishares-emb-nasdaqemb-for-emerging-market-dollar-debt&c=7383436774751848208&mkt=en-us)  
  <sub>kalkine, 14h ago</sub>  
  iShares J.P. Morgan USD Emerging Markets Bond ETF (NASDAQ:EMB) holds Debt from developing economies that is denominated in US dollars. It is aimed at investors seeking higher yields and a way to ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.64 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 89.95 (-0.3%), 50d 90.79 (-1.3%), 200d 93.72 (-4.4%); 50d below 200d
Momentum: RSI(14) 38.4 | MACD -0.277 vs signal -0.302 (histogram 0.024)
Returns: 1d -0.1% | 5d -0.2% | 1m -1.3% | 3m -1.3%
52-week range: 89.64 - 97.74 (now 0.0% of the way up)
Volatility: ATR(14) 0.31 (0.4% of price) | annualised 20d 2.9%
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
Three-year record: +5.6% a year | beta to the market 1.02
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
Share count change: 1 week: +0.3% (33.73M) over 7d | 1 month: -0.4% (-55.44M) over 32d | 3 months: -8.4% (-1.23B) over 90d
Shares outstanding: 149.66M | fund size: 13.42B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, riskier (HYG) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Who Has the Most to Lose From the Cuba Strike and 5% Yields: American Airlines (NASDAQ:AAL), iShares iBoxx High Yield Corporate Bond ETF (NYSEARCA:HYG) or SPDR S&P 500 ETF ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182991e541d48b73a8e49c91e4ce&url=https%3a%2f%2fkalkine.com.au%2fnews%2fgeneral-news%2fwho-has-the-most-to-lose-from-the-cuba-strike-and-5-yields-american-airlines-nasdaqaal-ishares-iboxx-high-yield-corporate-bond-etf-nysearcahyg-or-spdr-sp-500-etf-nysearcaspy&c=1602513156090908448&mkt=en-us)  
  <sub>kalkine, 17h ago</sub>  
  American Airlines (NASDAQ:AAL), iShares iBoxx High Yield Corporate Bond ETF (NYSEARCA:HYG) or SPDR S&P 500 ETF (NYSEARCA:SPY)?
- [US 7-year notes draw weakest demand in years at the final 2026 coupon auction](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182991e541d48b73a8e49c91e4ce&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fus-7-year-notes-draw-weakest-demand-in-years-at-the-final-2026-coupon-auction%2far-AA2kzmA7&c=6058254908648659963&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 27h ago</sub>  
  The Treasury’s last coupon auction of 2026 met softer-than-usual interest. On Tuesday the department sold $44 billion of 7-year notes at a high yield of 4.985%, up sharply from 4.708% at the prior ...
- [iShares iBoxx $ High Yield Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182991e541d48b73a8e49c91e4ce&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-high-yield-corporate-bond-etf-us4642885135&c=11187015671166576047&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live iShares iBoxx $ High Yield Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares Interest Rate Hedged High Yield Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182991e541d48b73a8e49c91e4ce&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dHYGH%3aNYS&c=14268048453760237085&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [债券指数ETF-iShares iBoxx高收益公司债收跌0.01%，成交额12.08亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182991e541d48b73a8e49c91e4ce&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqw1488353.shtml&c=5219044767841538386&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，债券指数ETF-iShares iBoxx高收益公司债（HYG）收跌0.01%，报76.28美元，成交额12.08亿美元，市值191.84亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.28 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 76.20 (+0.1%), 50d 76.66 (-0.5%), 200d 78.69 (-3.1%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -0.107 vs signal -0.162 (histogram 0.055)
Returns: 1d -0.0% | 5d +0.2% | 1m -0.5% | 3m -1.2%
52-week range: 75.95 - 81.18 (now 6.2% of the way up)
Volatility: ATR(14) 0.21 (0.3% of price) | annualised 20d 3.0%
Volume: 0.01x the 20-day average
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 195.60M | fund size: 14.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 7-10 years (IEF) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [US Treasury yields hit near four-week high amid Cuba, Middle East tensions — but options traders bet on a reversal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2fus-treasury-yields-hit-near-four-week-high-amid-cuba-middle-east-tensions-but-options-traders-bet-on-a-reversal%2far-AA2kAlvL&c=7666387910026164313&mkt=en-us)  
  <sub>Stocktwits on MSN, 17h ago</sub>  
  Fresh attacks in the Strait of Hormuz and U.S. military action in Cuba have renewed concerns among investors about the potential impact of the conflicts on the U.S. fiscal position. ・Thin trading ...
- [STRC vs. Credit ETFs: Michael Saylor Shares One-Year Performance Data](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2fcryptopotato.com%2fstrc-vs-credit-etfs-michael-saylor-shares-one-year-performance-data%2f&c=13805523378603020889&mkt=en-us)  
  <sub>CryptoPotato, 27h ago</sub>  
  Treasury bills, often treated as the place to park cash, beat every other fund on the list during a year that left most of them in the red.
- [The 7-Year Auction's Weak Demand Was a Price Signal, Not a Buyers' Strike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-7-year-auctions-weak-demand-was-a-price-signal-not-a-buyers-strike-2612%2f&c=18348944609245806834&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Treasury's $44B seven-year auction cleared at 4.985% with 2.30 bid-to-cover, weakest since Dec. 2021, as indirect bidders fell to 50.5%.
- [U.S.-Cuba Conflict Fears Drive Global Bond Selloff as Bitcoin and Gold Fall](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2fwww.binance.com%2fen%2fsquare%2fpost%2f12-30-2026-u-s-cuba-conflict-fears-drive-global-bond-selloff-as-bitcoin-and-gold-fall-404337278504793&c=10038122749147791200&mkt=en-us)  
  <sub>Binance, 18h ago</sub>  
  Fears that possible U.S. military action against Cuba could develop into a prolonged conflict have fueled a global bond selloff and pushed U.S. Treasury yields higher. According to Odaily, Bitcoin fel ...
- [U.S. 7-year notes draw weakest demand in years at the final 2026 coupon auction](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687340-u-s-7-year-notes-draw-weakest-demand-in-years-at-final-2026-coupon-auction&c=5291745089439439344&mkt=en-us)  
  <sub>Seeking Alpha, 27h ago</sub>  
  The Treasury's 7-year auction cleared at 4.985%, with bid-to-cover at a five-year low and indirect bidders' share at its lowest since February 2021.
- [Treasury options activity heats up on bets for 20-bp yield drop - report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687315-treasury-options-activity-heats-up-on-bets-for-20-bp-yield-drop---report&c=9330100019640050729&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Bloomberg reports traders bought nearly 50,000 February 2027 10-year Treasury calls in a $9.4 million bet on a roughly 20-basis-point yield drop.
- [债券指数ETF-iShares Barclays 7-10年收跌0.23%，成交额6.5亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181e88a34ffb8769801fdc5a70e6&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9429453.shtml&c=12877726872250422722&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，债券指数ETF-iShares Barclays 7-10年（IEF）收跌0.23%，报90.51美元，成交额6.5亿美元，市值446.67亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.58 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 91.05 (-0.5%), 50d 91.10 (-0.6%), 200d 92.78 (-2.4%); 50d below 200d
Momentum: RSI(14) 42.2 | MACD -0.123 vs signal -0.021 (histogram -0.103)
Returns: 1d +0.1% | 5d -0.2% | 1m -1.1% | 3m +1.4%
52-week range: 88.92 - 97.99 (now 18.3% of the way up)
Volatility: ATR(14) 0.36 (0.4% of price) | annualised 20d 4.6%
Volume: 0.11x the 20-day average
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
Three-year record: +1.7% a year | beta to the market 1.20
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 146.00M | fund size: 13.22B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US small companies (IWM) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Small-Cap Value ETFs Beat the Market in 2026. Can They Keep Winning in 2027?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180a385440608952a6a01436abca&url=https%3a%2f%2f247wallst.com%2finvesting%2fetf%2f2026%2f12%2f30%2fsmall-cap-value-etfs-beat-the-market-in-2026-can-they-keep-winning-in-2027%2f&c=5356939703506010803&mkt=en-us)  
  <sub>24/7 Wall St., 12h ago</sub>  
  After a decade of watching large-cap growth dominate, small-cap value finally got its moment. But the popular Russell 2000 Value fund may be the wrong way to own it, and two rivals add a quality ...
- [Exclusive Analysis: Amundi goes from the margins to the shortlist, from US Pioneer to its ETF range](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180a385440608952a6a01436abca&url=https%3a%2f%2fcitywire.com%2famericas%2fnews%2fexclusive-analysis-amundi-goes-from-the-margins-to-the-shortlist-from-us-pioneer-to-its-etf-range%2fa2506296&c=13945279386110179408&mkt=en-us)  
  <sub>Citywire, 10h ago</sub>  
  Amundi barely featured in last year's IWM Awards portfolios. This year it appears in close to one in ten, across a wide range of strategies and markets ...
- [Can US Small Caps Stay Ahead for 2026 After Nine Sessions of Lagging Left the Russell 2000 at 2,692.19 (NYSEARCA:IWM)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180a385440608952a6a01436abca&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fcan-us-small-caps-stay-ahead-for-2026-after-nine-sessions-of-lagging-left-the-russell-2000-at-269219-nysearcaiwm&c=9521635059606233032&mkt=en-us)  
  <sub>kalkine, 17h ago</sub>  
  Can US Small Caps Stay Ahead for 2026 After Nine Sessions of Lagging Left the Russell 2000 at 2,692.19 (NYSEARCA:IWM)?
- [Small-cap financials screen: Pathward leads on value and buybacks](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180a385440608952a6a01436abca&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fsmall-cap-financials-screen-pathward-230935056.html&c=2041946254730258777&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  Sentiment toward small-cap financials is shaky. Financials have struggled since the sector ETF’s weekly-close high on Nov 14, 2026. Commentary cites cybersecurity scares and talk of capping credit ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 265.89 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 267.33 (-0.5%), 50d 272.01 (-2.3%), 200d 280.66 (-5.3%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -1.621 vs signal -2.152 (histogram 0.531)
Returns: 1d -0.3% | 5d +0.1% | 1m -2.8% | 3m -4.3%
52-week range: 239.61 - 305.09 (now 40.1% of the way up)
Volatility: ATR(14) 3.83 (1.4% of price) | annualised 20d 18.0%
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
Three-year record: +10.6% a year | beta to the market 1.28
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
Weighted price target: +11.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 281.05M | fund size: 74.73B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US company bonds, safer (LQD) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Amplify LQD Investment Grade 12% Target Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351827e98a4e90a7c6a09a66959b66&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2famplify-lqd-investment-grade-12percent-target-income-etf-us0321083265&c=15589836093763450372&mkt=en-us)  
  <sub>Business Insider, 23h ago</sub>  
  Amplify LQD Investment Grade 12% Target Income ETF price chart Latest quote: 22.84-0.01 (-0.05%) No data available Try again later Snapshot Updated Dec 29, 2026 06:45:05 PM ET Historical Prices No ...
- [LQDM - Amplify LQD Investment Grade 12% Target Income ETF Dividend History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351827e98a4e90a7c6a09a66959b66&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fLQDM%2fdividends%2fhistory&c=13635547539788331988&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [iShares iBoxx $ Investment Grade Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351827e98a4e90a7c6a09a66959b66&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-iboxx-investment-grade-corporate-bond-etf-us4642872422&c=7135113393734162226&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live iShares iBoxx $ Investment Grade Corporate Bond ETF price, chart, historical prices and fund holdings from Markets Insider.
- [LQD Holds $102.40 Support, Eyes $103.84 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351827e98a4e90a7c6a09a66959b66&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f20%2fWhy_LQD_Price_Action_Is_Critical_for_Tactical_Trading_123026120801_1798607282.html&c=11514610327947586423&mkt=en-us)  
  <sub>Stock Traders Daily, 18h ago</sub>  
  LQD held long-term support at $102.40 on Dec 8 and is moving toward resistance at $103.84. Mixed signals across timeframes. Dec 29 analysis.
- [Who Has the Most to Lose From the Cuba Strike and 5% Yields: American Airlines (NASDAQ:AAL), iShares iBoxx High Yield Corporate Bond ETF (NYSEARCA:HYG) or SPDR S&P 500 ETF ...](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351827e98a4e90a7c6a09a66959b66&url=https%3a%2f%2fkalkine.com.au%2fnews%2fgeneral-news%2fwho-has-the-most-to-lose-from-the-cuba-strike-and-5-yields-american-airlines-nasdaqaal-ishares-iboxx-high-yield-corporate-bond-etf-nysearcahyg-or-spdr-sp-500-etf-nysearcaspy&c=1602513156090908448&mkt=en-us)  
  <sub>kalkine, 17h ago</sub>  
  American Airlines (NASDAQ:AAL), iShares iBoxx High Yield Corporate Bond ETF (NYSEARCA:HYG) or SPDR S&P 500 ETF (NYSEARCA:SPY)?
- [iShares Inflation Hedged Corporate Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351827e98a4e90a7c6a09a66959b66&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dLQDI%3aASE&c=12206206231932164450&mkt=en-us)  
  <sub>FT Markets, 26h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 102.89 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 103.28 (-0.4%), 50d 103.58 (-0.7%), 200d 106.21 (-3.1%); 50d below 200d
Momentum: RSI(14) 41.4 | MACD -0.182 vs signal -0.116 (histogram -0.066)
Returns: 1d +0.1% | 5d -0.0% | 1m -1.0% | 3m +0.7%
52-week range: 101.83 - 111.72 (now 10.7% of the way up)
Volatility: ATR(14) 0.40 (0.4% of price) | annualised 20d 3.0%
Volume: 0.09x the 20-day average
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
Three-year record: +2.0% a year | beta to the market 1.23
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 293.50M | fund size: 30.20B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### S&P 500, equal weight (RSP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Dow Jones Futures Rise, No. 1 Cybersecurity Group Keeps Running; SpaceX, Amazon, Meta Near Buy Points](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518001d0144c49fe8bb4af5868ac3&url=https%3a%2f%2fwww.investors.com%2fmarket-trend%2fstock-market-today%2fdow-jones-futures-sp500-spacex-amazon-meta-buy-points%2f&c=228703293790273253&mkt=en-us)  
  <sub>Investor's Business Daily, 25h ago</sub>  
  The stock market fell slightly to modestly Tuesday, with the S&P 500 index just undercutting support. Overall, the market has been pausing at key levels for a few sessions after a strong move. That ...
- [The season that beat estimates and still went nowhere](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518001d0144c49fe8bb4af5868ac3&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-season-that-beat-estimates-and-still-went-nowhere-2612%2f&c=15413617736131776225&mkt=en-us)  
  <sub>ainvest, 11h ago</sub>  
  Q3 2026 delivered 33.4% blended S&P 500 earnings growth and an 85% beat rate, yet SPY fell 3.5% while equal-weight RSP rose 4.5% and QQQ dropped 8.8%.
- [Pre-Christmas Rally Soothes Jolted Nerves For Now](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518001d0144c49fe8bb4af5868ac3&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4981011-pre-christmas-rally-soothes-jolted-nerves-for-now&c=285027792560369530&mkt=en-us)  
  <sub>Seeking Alpha, 13h ago</sub>  
  After an autumn selloff and mid-December turbulence, buyers staged a broad and decisive pre-holiday comeback. DJIA (+5.2% YTD), S&P 500 (+8.6% YTD) and Nasdaq Composite (+8.6% YTD) did well.
- [Tuesday’s Charts – A Death Cross for the S&P 500, but Its Daily MACD Pushes to ‘Go Long’](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518001d0144c49fe8bb4af5868ac3&url=https%3a%2f%2fpro.thestreet.com%2fmarket-commentary%2ftuesdays-charts-a-death-cross-for-the-sp-500-but-its-daily-macd-pushes-to-go-long&c=6187902258826542259&mkt=en-us)  
  <sub>TheStreet Pro, 24h ago</sub>  
  The S&P 500 and DJIA both got their first death crosses since April 2025, although the S&P 500’s MACD turned to “go long.” The dollar closed at its highest since February 2025 and Treasury yields rose ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 217.52 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 215.37 (+1.0%), 50d 216.67 (+0.4%), 200d 211.11 (+3.0%); 50d above 200d
Momentum: RSI(14) 55.2 | MACD 0.208 vs signal -0.392 (histogram 0.600)
Returns: 1d +0.1% | 5d +1.4% | 1m -0.1% | 3m +4.6%
52-week range: 188.07 - 223.33 (now 83.5% of the way up)
Volatility: ATR(14) 2.44 (1.1% of price) | annualised 20d 15.1%
Volume: 0.04x the 20-day average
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
Three-year record: +13.0% a year | beta to the market 0.75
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
Weighted price target: -7.3% above the current prices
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
Contract: E-MINI S&P 500 - CHICAGO MERCANTILE EXCHANGE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 20.1% of open interest (1,873,642 contracts)
Change on the week: -13.4% of open interest
Crowding: 38% percentile over 52 weeks -- within its normal range
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 155.55M | fund size: 33.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 1-3 years (SHY) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The 7-Year Auction's Weak Demand Was a Price Signal, Not a Buyers' Strike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181baf3641b891fc20f390e06e52&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-7-year-auctions-weak-demand-was-a-price-signal-not-a-buyers-strike-2612%2f&c=18348944609245806834&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Treasury's $44B seven-year auction cleared at 4.985% with 2.30 bid-to-cover, weakest since Dec. 2021, as indirect bidders fell to 50.5%.
- [债券指数ETF-iShares Barclays 1-3年国收跌0.01%，成交额3.61亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181baf3641b891fc20f390e06e52&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqu0905606.shtml&c=15628759404518608592&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，债券指数ETF-iShares Barclays 1-3年国（SHY）收跌0.01%，报81.11美元，成交额3.61亿美元，市值261.99亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 81.15 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 81.23 (-0.1%), 50d 81.36 (-0.3%), 200d 81.80 (-0.8%); 50d below 200d
Momentum: RSI(14) 43.6 | MACD -0.070 vs signal -0.055 (histogram -0.015)
Returns: 1d +0.1% | 5d +0.1% | 1m -0.5% | 3m -0.1%
52-week range: 81.05 - 83.18 (now 4.9% of the way up)
Volatility: ATR(14) 0.10 (0.1% of price) | annualised 20d 1.6%
Volume: 0.06x the 20-day average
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 209.30M | fund size: 16.99B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US inflation-linked bonds (TIP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Corgi FTSE U.S. TIPS Bond ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351823d2a54f169f33dcc4b853cf6a&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2ftttt&c=6960252901472227271&mkt=en-us)  
  <sub>Barron's, 31h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [State Street SPDR Bloomberg 1-10 Year TIPS ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351823d2a54f169f33dcc4b853cf6a&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-spdr-bloomberg-1-10-year-tips-etf-us78468r8613&c=9051636560344281816&mkt=en-us)  
  <sub>Insider, 31h ago</sub>  
  Live State Street SPDR Bloomberg 1-10 Year TIPS ETF price, chart, historical prices and fund holdings from Markets Insider.
- [iShares $ TIPS UCITS ETF USD (Acc)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351823d2a54f169f33dcc4b853cf6a&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dIDTP%3aLSE%3aUSD&c=746593439453282799&mkt=en-us)  
  <sub>Financial Times, 10h ago</sub>  
  The investment objective of this Fund is to provide investors with a total return, taking into account both capital and income returns, which reflects the return of the Bloomberg US Government ...
- [Amundi US TIPS UCITS ETF Acc](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351823d2a54f169f33dcc4b853cf6a&url=https%3a%2f%2fmarkets.ft.com%2fdata%2fetfs%2ftearsheet%2fsummary%3fs%3dTIPA%3aLSE%3aUSD&c=9503055235564820786&mkt=en-us)  
  <sub>FT Markets, 32h ago</sub>  
  Pricing for ETFs is the latest price and not "real time". Share price information may be rounded up/down and therefore not entirely accurate. FT is not responsible for any use of content by you ...
- [PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351823d2a54f169f33dcc4b853cf6a&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fpimco-15-year-us-tips-index-exchange-traded-fund-us72201r3049&c=13138878103676909192&mkt=en-us)  
  <sub>Insider, 10h ago</sub>  
  Live PIMCO 15+ Year U.S. TIPS Index Exchange-Traded Fund price, chart, historical prices and fund holdings from Markets Insider.
- [今日最夯 ETF／PCB 族群跌深反彈 009828 放量大漲6.5%](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351823d2a54f169f33dcc4b853cf6a&url=https%3a%2f%2fmoney.udn.com%2fmoney%2fstory%2f5618%2f9969426&c=2870584504908990995&mkt=en-us)  
  <sub>經濟日報, 26h ago</sub>  
  009828追蹤NYSE TIP 台日韓PCB指數，在9月2日掛牌之後，歷經風風雨雨，參與AI族群這波急漲及暴跌，在10月7日最高衝到11.51元，隨後一路下殺，最低跌到11月23日的5.66元，在一個半月內從價格快速腰斬，12月4日急速反彈到8元以上，但之後又陷入震盪整理；規模同樣大起大落，最新規模來到104.9億元。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 104.07 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 104.42 (-0.3%), 50d 105.17 (-1.1%), 200d 107.64 (-3.3%); 50d below 200d
Momentum: RSI(14) 38.8 | MACD -0.276 vs signal -0.247 (histogram -0.030)
Returns: 1d +0.0% | 5d -0.1% | 1m -1.5% | 3m +0.0%
52-week range: 103.90 - 111.88 (now 2.1% of the way up)
Volatility: ATR(14) 0.31 (0.3% of price) | annualised 20d 3.2%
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
Contract: UST 10Y NOTE - CHICAGO BOARD OF TRADE (positions as of 2026-12-21, published the following Friday)
Large speculators: net short 41.4% of open interest (6,300,708 contracts)
Change on the week: -1.2% of open interest
Crowding: 10% percentile over 52 weeks -- a crowded short by the standards of the past year
Read this as crowding, not as a forecast: an extreme is as often the end of a move as the middle of one.
```

</details>

<details><summary><b>Money going into and out of this fund</b> — score n/a</summary>

```text
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 177.70M | fund size: 18.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US government bonds, 20+ years (TLT) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [US Treasury yields hit near four-week high amid Cuba, Middle East tensions — but options traders bet on a reversal](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182066384642aaf1121cfc1931aa&url=https%3a%2f%2fwww.msn.com%2fen-in%2fnews%2fother%2fus-treasury-yields-hit-near-four-week-high-amid-cuba-middle-east-tensions-but-options-traders-bet-on-a-reversal%2far-AA2kA6y8&c=9089399801137895236&mkt=en-us)  
  <sub>Asianet Newsable on MSN, 17h ago</sub>  
  The yield on the benchmark 10-year U.S. Treasury note was hovering around 5.068% at the time of writing, after briefly climbing to 5.105% on Tuesday, according to LSEG data.
- [The 7-Year Auction's Weak Demand Was a Price Signal, Not a Buyers' Strike](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182066384642aaf1121cfc1931aa&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-7-year-auctions-weak-demand-was-a-price-signal-not-a-buyers-strike-2612%2f&c=18348944609245806834&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Treasury's $44B seven-year auction cleared at 4.985% with 2.30 bid-to-cover, weakest since Dec. 2021, as indirect bidders fell to 50.5%.
- [TLT Holds $79.19 Support, Eyes $81.37 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182066384642aaf1121cfc1931aa&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f14%2fTrading_Systems_Reacting_to_TLT_Volatility_123026071202_1798632723.html&c=8769637381552146970&mkt=en-us)  
  <sub>Stock Traders Daily, 10h ago</sub>  
  TLT held long-term support at $79.19 and is moving toward resistance at $81.37. Mixed signals across timeframes. Dec 29 analysis.
- [Treasury options activity heats up on bets for 20-bp yield drop - report](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35182066384642aaf1121cfc1931aa&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687315-treasury-options-activity-heats-up-on-bets-for-20-bp-yield-drop---report&c=9330100019640050729&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Bloomberg reports traders bought nearly 50,000 February 2027 10-year Treasury calls in a $9.4 million bet on a roughly 20-basis-point yield drop.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 79.38 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 80.54 (-1.4%), 50d 80.84 (-1.8%), 200d 83.07 (-4.4%); 50d below 200d
Momentum: RSI(14) 37.7 | MACD -0.344 vs signal -0.144 (histogram -0.200)
Returns: 1d -0.1% | 5d -0.6% | 1m -2.6% | 3m +2.1%
52-week range: 77.11 - 90.82 (now 16.5% of the way up)
Volatility: ATR(14) 0.60 (0.8% of price) | annualised 20d 8.3%
Volume: 0.08x the 20-day average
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
Three-year record: -3.1% a year | beta to the market 2.28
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 109.70M | fund size: 8.71B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US dollar (UUP) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Slow and steady wins the race? Dollar bulls vs. chip bulls](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351858764041e98e6911c56af10c5e&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687555-slow-and-steady-wins-the-race-dollar-bulls-vs-chip-bulls&c=7788034171634563457&mkt=en-us)  
  <sub>Seeking Alpha, 9h ago</sub>  
  Dollar fund UUP rose from roughly $27 to $29.92 in 2026; semiconductor ETF SOXL fell roughly 11% to $37.20 from its 2025 year-end close.
- [美元ETF-PowerShares DB收涨0.47%，成交额4589.12万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351858764041e98e6911c56af10c5e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9473425.shtml&c=14203419956673140171&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，美元ETF-PowerShares DB（UUP）收涨0.47%，报29.92美元，成交额4589.12万美元，市值5.94亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 29.91 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 30.03 (-0.4%), 50d 29.58 (+1.1%), 200d 28.45 (+5.1%); 50d above 200d
Momentum: RSI(14) 51.5 | MACD 0.059 vs signal 0.128 (histogram -0.068)
Returns: 1d -0.1% | 5d +0.8% | 1m +0.3% | 3m +3.9%
52-week range: 26.47 - 30.50 (now 85.2% of the way up)
Volatility: ATR(14) 0.16 (0.5% of price) | annualised 20d 11.7%
Volume: 0.02x the 20-day average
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
Three-year record: +6.0% a year | beta to the market -13.21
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
Direction: flat (1 month)
Share count change: 1 week: +1.9% (9.17M) over 7d | 1 month: +0.3% (1.62M) over 32d | 3 months: +56.8% (176.75M) over 90d
Shares outstanding: 16.32M | fund size: 488.11M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Europe (VGK) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [5 Best-Performing Country ETFs of Q4 2026](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180fc0244dfead6afe1beb1714dc&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fworld-indices%2farticles%2f5-best-performing-country-etfs-130000150.html&c=1814705095292223666&mkt=en-us)  
  <sub>Yahoo Finance, 10h ago</sub>  
  International equities have given a moderate performance this year, with Europe and China underperforming among the key economies. iShares China Large-Cap ETF FXI is off 21% this year and fell in Q4 ...
- [欧洲ETF-Vanguard MSCI开盘下跌0.26%，报85.00美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180fc0244dfead6afe1beb1714dc&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-29%2fdoc-inkfvnte1702138.shtml&c=2296095714851925773&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  欧洲ETF-Vanguard MSCI（VGK）周二美股开盘下跌0.26%，报85.00美元。欧洲ETF-Vanguard MSCI当前市值约为298.94亿美元。 此前一个交易日，欧洲ETF-Vanguard MSCI收盘下跌0.46%，报83.64美元。过去5个交易日，欧洲ETF-Vanguard MSCI累计上涨2.05%。年初至今，欧洲ETF-Vanguard MSCI累计上涨0.80%。
- [欧洲ETF-Vanguard MSCI收跌0.57%，成交额1.49亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35180fc0244dfead6afe1beb1714dc&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5278584.shtml&c=9112186405257611904&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，欧洲ETF-Vanguard MSCI（VGK）收跌0.57%，报84.73美元，成交额1.49亿美元，市值298.03亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 84.80 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 84.74 (+0.1%), 50d 86.14 (-1.6%), 200d 87.57 (-3.2%); 50d below 200d
Momentum: RSI(14) 48.8 | MACD -0.412 vs signal -0.640 (histogram 0.228)
Returns: 1d +0.1% | 5d +0.9% | 1m -0.8% | 3m -2.3%
52-week range: 79.18 - 93.19 (now 40.1% of the way up)
Volatility: ATR(14) 0.92 (1.1% of price) | annualised 20d 16.4%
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
Three-year record: +13.4% a year | beta to the market 0.85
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
Weighted price target: +22.1% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 282.09M | fund size: 23.92B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Emerging markets (VWO) · Index fund — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard FTSE Emerging Markets ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181558644021a41e2ff43922a419&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-ftse-emerging-markets-index-fund-etf-shares-us9220428588&c=16767634429554103983&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live Vanguard FTSE Emerging Markets ETF price, chart, historical prices and fund holdings from Markets Insider.
- [新兴市场ETF-Vanguard MSCI收跌0.13%，成交额7.8亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35181558644021a41e2ff43922a419&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqu0899890.shtml&c=12636132303320065672&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，新兴市场ETF-Vanguard MSCI（VWO）收跌0.13%，报52.23美元，成交额7.8亿美元，市值1131.93亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 52.39 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 53.11 (-1.4%), 50d 54.49 (-3.9%), 200d 57.75 (-9.3%); 50d below 200d
Momentum: RSI(14) 43.2 | MACD -0.661 vs signal -0.703 (histogram 0.041)
Returns: 1d +0.3% | 5d +0.1% | 1m -4.8% | 3m -11.7%
52-week range: 50.62 - 61.44 (now 16.4% of the way up)
Volatility: ATR(14) 0.81 (1.5% of price) | annualised 20d 19.9%
Volume: 0.03x the 20-day average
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
Three-year record: +11.5% a year | beta to the market 0.77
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
Weighted price target: +60.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 1.42B | fund size: 74.30B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

## Sector and country funds

### Argentina (ARGT) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [Global X MSCI Argentina ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35193e30104d7db426329d6e5a6662&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fglobal-x-msci-argentina-etf-us37950e2596&c=11280950104682063543&mkt=en-us)  
  <sub>Business Insider, 31h ago</sub>  
  Latest quote: 73.61 +0.38 (+0.52%) No data available Try again later Snapshot Updated Dec 29, 2026 10:43:01 AM ET Historical Prices No data available Try again later ...
- [Global X MSCI Argentina ETF (ARGT)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35193e30104d7db426329d6e5a6662&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fARGT%2fnews%2f&c=12213296638074623026&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 72.26 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 70.85 (+2.0%), 50d 73.59 (-1.8%), 200d 87.59 (-17.5%); 50d below 200d
Momentum: RSI(14) 50.8 | MACD 0.161 vs signal -0.444 (histogram 0.605)
Returns: 1d -1.1% | 5d -2.4% | 1m +1.7% | 3m -16.2%
52-week range: 64.56 - 102.94 (now 20.1% of the way up)
Volatility: ATR(14) 1.61 (2.2% of price) | annualised 20d 18.2%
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
Three-year record: +13.5% a year | beta to the market 0.13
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
Weighted price target: +55.0% above the current prices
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
Share count change: 1 week: -2.7% (-14.10M) over 7d | 1 month: -22.5% (-149.47M) over 32d | 3 months: -24.3% (-165.12M) over 90d
Shares outstanding: 7.13M | fund size: 515.36M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Israel (EIS) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Israel ETF (EIS)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518dbc7a4438ebfceb8b8c17b361b&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEIS%2fnews%2f&c=6986584866186102777&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 111.96 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 112.19 (-0.2%), 50d 112.61 (-0.6%), 200d 121.13 (-7.6%); 50d below 200d
Momentum: RSI(14) 49.8 | MACD 0.212 vs signal 0.024 (histogram 0.188)
Returns: 1d -0.5% | 5d -0.2% | 1m +1.9% | 3m -7.7%
52-week range: 101.51 - 137.69 (now 28.9% of the way up)
Volatility: ATR(14) 1.94 (1.7% of price) | annualised 20d 25.9%
Volume: 0.05x the 20-day average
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
Three-year record: +26.3% a year | beta to the market 0.90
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
Weighted price target: +29.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 2.55M | fund size: 285.50M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Poland (EPOL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Poland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351938b07b40a8820cc646445ac188&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-poland-etf-us46429b6065&c=14039527490846282493&mkt=en-us)  
  <sub>Business Insider, 25h ago</sub>  
  Latest quote: 40.93 +0.44 (+1.09%) No data available Try again later Snapshot Updated Dec 29, 2026 04:30:00 PM ET Historical Prices No data available Try again later ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.79 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 40.25 (+1.3%), 50d 41.91 (-2.7%), 200d 41.25 (-1.1%); 50d above 200d
Momentum: RSI(14) 50.7 | MACD -0.399 vs signal -0.673 (histogram 0.273)
Returns: 1d -0.3% | 5d +2.8% | 1m -0.4% | 3m -8.0%
52-week range: 34.48 - 45.76 (now 55.9% of the way up)
Volatility: ATR(14) 0.66 (1.6% of price) | annualised 20d 26.8%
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
Three-year record: +26.3% a year | beta to the market 0.89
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
Share count change: 1 week: -3.8% (-50.31M) over 7d | 1 month: +22.4% (234.17M) over 32d | 3 months: +64.4% (500.50M) over 90d
Shares outstanding: 31.32M | fund size: 1.28B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Australia (EWA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [What You Own When You Buy Australia](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351905c6d6407a8f56a7a76a635caf&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fwhat-you-own-when-you-buy-australia-2612%2f&c=13066504501633970282&mkt=en-us)  
  <sub>ainvest, 13h ago</sub>  
  Australia’s ASX 200 nears record highs despite an 8.5% housing slump, as banks 861045-- and miners dominate the index. CBA trades at 3.7 times book and 25.1 times earnings, buoyed by compulsory ...
- [iShares MSCI Australia ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351905c6d6407a8f56a7a76a635caf&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-australia-etf-us4642861037&c=14460139732865322138&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live iShares MSCI Australia ETF price, chart, historical prices and fund holdings from Markets Insider.
- [EWA Breaks Below $26.87 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351905c6d6407a8f56a7a76a635caf&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f1%2fEWA_Movement_Within_Algorithmic_Entry_Frameworks_122926081202_1798593123.html&c=5460261254160970851&mkt=en-us)  
  <sub>Stock Traders Daily, 22h ago</sub>  
  EWA broke below long-term support at $26.87; that level now acts as resistance. Mixed signals across timeframes. Dec 29 analysis.
- [澳大利亚ETF-iShares MSCI收跌0.11%，成交额6139.02万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351905c6d6407a8f56a7a76a635caf&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9462244.shtml&c=1523725516495894800&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，澳大利亚ETF-iShares MSCI（EWA）收跌0.11%，报27.14美元，成交额6139.02万美元，市值11.72亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 27.12 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 27.29 (-0.7%), 50d 28.15 (-3.7%), 200d 28.76 (-5.7%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -0.335 vs signal -0.433 (histogram 0.098)
Returns: 1d -0.1% | 5d +1.7% | 1m -2.9% | 3m -4.2%
52-week range: 25.60 - 30.43 (now 31.4% of the way up)
Volatility: ATR(14) 0.36 (1.3% of price) | annualised 20d 22.0%
Volume: 0.06x the 20-day average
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
Three-year record: +7.1% a year | beta to the market 0.96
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
Weighted price target: -6.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 63.60M | fund size: 1.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Canada (EWC) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [加拿大ETF-iShares MSCI收跌0.14%，成交额1.62亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190118864f74a29ffb7c4da9dc0e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5288144.shtml&c=13027943228202072648&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，加拿大ETF-iShares MSCI（EWC）收跌0.14%，报57.95美元，成交额1.62亿美元，市值75.62亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 58.10 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 57.52 (+1.0%), 50d 58.68 (-1.0%), 200d 58.72 (-1.1%); 50d below 200d
Momentum: RSI(14) 53.5 | MACD -0.156 vs signal -0.397 (histogram 0.241)
Returns: 1d +0.3% | 5d +1.6% | 1m +0.8% | 3m -0.5%
52-week range: 53.21 - 62.64 (now 51.9% of the way up)
Volatility: ATR(14) 0.69 (1.2% of price) | annualised 20d 16.1%
Volume: 0.02x the 20-day average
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
Weighted price target: +7.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 94.80M | fund size: 5.51B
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
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 50.53 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 50.40 (+0.3%), 50d 51.07 (-1.0%), 200d 51.19 (-1.3%); 50d below 200d
Momentum: RSI(14) 50.0 | MACD -0.122 vs signal -0.290 (histogram 0.167)
Returns: 1d -0.1% | 5d +0.7% | 1m -1.2% | 3m +1.1%
52-week range: 46.79 - 54.72 (now 47.2% of the way up)
Volatility: ATR(14) 0.73 (1.4% of price) | annualised 20d 21.1%
Volume: 0.00x the 20-day average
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
Three-year record: +11.6% a year | beta to the market 1.10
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
Weighted price target: +5.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 7.65M | fund size: 386.59M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWD)

### Germany (EWG) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [European markets hold gains, Stoxx 600 on course for strongest month since April](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518e4f8fb40028464e3909328baf7&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687415-european-markets-hold-gains-stoxx-600-on-course-for-strongest-month-since-april&c=11353562783831533449&mkt=en-us)  
  <sub>Seeking Alpha, 14h ago</sub>  
  European stocks edge higher, with the Stoxx 600 up 0.20% to 662.7; London, Germany and France gain, while 10-year yields are mixed.
- [德国ETF-iShares MSCI收跌0.39%，成交额2328.12万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518e4f8fb40028464e3909328baf7&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5302326.shtml&c=11011510294399692000&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，德国ETF-iShares MSCI（EWG）收跌0.39%，报40.76美元，成交额2328.12万美元，市值19.56亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 40.95 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 40.17 (+1.9%), 50d 41.01 (-0.1%), 200d 41.80 (-2.0%); 50d below 200d
Momentum: RSI(14) 55.3 | MACD -0.028 vs signal -0.252 (histogram 0.224)
Returns: 1d +0.5% | 5d +1.6% | 1m +1.8% | 3m -0.9%
52-week range: 38.08 - 44.59 (now 44.1% of the way up)
Volatility: ATR(14) 0.51 (1.2% of price) | annualised 20d 17.6%
Volume: 0.02x the 20-day average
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
Three-year record: +13.6% a year | beta to the market 0.90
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
Weighted price target: +15.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 79.50M | fund size: 3.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Italy (EWI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Italy's 95.0 Confidence Rebound Is a Services Story. EWI Is Mostly a Bank Bet.](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518f1bbfa4738a974ad79abc47d8c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fitalys-95-point-0-confidence-rebound-is-a-services-story-ewi-is-mostly-a-bank-bet-2612%2f&c=410909847997218983&mkt=en-us)  
  <sub>ainvest, 9h ago</sub>  
  The iShares MSCI Italy ETF EWI -- (EWI) is 45.4% banks 861045-- and 16.6% utilities/energy, limiting its exposure to the services rebound. Italy's 2027 budget lifts the deficit to 3.4% of GDP, while ...
- [iShares MSCI Italy ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518f1bbfa4738a974ad79abc47d8c&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fewi&c=10563642463261866545&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...
- [意大利ETF-iShares MSCI收跌0.23%，成交额550.48万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518f1bbfa4738a974ad79abc47d8c&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5309435.shtml&c=96487500750967017&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，意大利ETF-iShares MSCI（EWI）收跌0.23%，报55.63美元，成交额550.48万美元，市值11.72亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.62 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 55.05 (+1.0%), 50d 55.87 (-0.4%), 200d 58.23 (-4.5%); 50d below 200d
Momentum: RSI(14) 51.7 | MACD -0.118 vs signal -0.372 (histogram 0.253)
Returns: 1d -0.0% | 5d +0.9% | 1m +0.3% | 3m -5.3%
52-week range: 50.70 - 63.35 (now 38.9% of the way up)
Volatility: ATR(14) 0.77 (1.4% of price) | annualised 20d 22.0%
Volume: 0.00x the 20-day average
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
Three-year record: +22.2% a year | beta to the market 0.89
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
Weighted price target: +16.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 8.55M | fund size: 475.55M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Japan (EWJ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Japan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d4c2f8483f80ecc8957b3330ac&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-japan-etf-us46434g8226&c=13681968954991906737&mkt=en-us)  
  <sub>Insider, 9h ago</sub>  
  Live iShares MSCI Japan ETF price, chart, historical prices and fund holdings from Markets Insider.
- [日本ETF-iShares MSCI收涨0.18%，成交额2.18亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d4c2f8483f80ecc8957b3330ac&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9433208.shtml&c=14260484588651836347&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，日本ETF-iShares MSCI（EWJ）收涨0.18%，报89.66美元，成交额2.18亿美元，市值225亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 90.12 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 88.96 (+1.3%), 50d 90.24 (-0.1%), 200d 92.04 (-2.1%); 50d below 200d
Momentum: RSI(14) 53.9 | MACD -0.093 vs signal -0.477 (histogram 0.384)
Returns: 1d +0.5% | 5d +0.7% | 1m +0.2% | 3m -7.5%
52-week range: 80.74 - 99.32 (now 50.5% of the way up)
Volatility: ATR(14) 1.23 (1.4% of price) | annualised 20d 20.8%
Volume: 0.05x the 20-day average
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
Three-year record: +14.7% a year | beta to the market 0.88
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
Weighted price target: +17.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 227.85M | fund size: 20.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Switzerland (EWL) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Switzerland ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518e9a764492c9fca3ee563f97d5f&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-switzerland-etf-us4642867497&c=8741580649413279556&mkt=en-us)  
  <sub>Insider, 8h ago</sub>  
  Live iShares MSCI Switzerland ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.63 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 62.32 (+0.5%), 50d 63.33 (-1.1%), 200d 62.00 (+1.0%); 50d above 200d
Momentum: RSI(14) 50.8 | MACD -0.171 vs signal -0.345 (histogram 0.174)
Returns: 1d +0.1% | 5d +0.7% | 1m -1.3% | 3m +5.9%
52-week range: 56.31 - 66.56 (now 61.7% of the way up)
Volatility: ATR(14) 0.67 (1.1% of price) | annualised 20d 15.9%
Volume: 0.01x the 20-day average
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
Three-year record: +11.7% a year | beta to the market 0.79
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
Weighted price target: +2.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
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
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 61.53 (bar of 2026-12-29), from 501 daily bars
Trend: vs 20d SMA 60.85 (+1.1%), 50d 62.44 (-1.5%), 200d 65.07 (-5.4%); 50d below 200d
Momentum: RSI(14) 50.9 | MACD -0.207 vs signal -0.535 (histogram 0.329)
Returns: 1d -0.7% | 5d +0.4% | 1m +0.9% | 3m -10.3%
52-week range: 55.33 - 71.61 (now 38.1% of the way up)
Volatility: ATR(14) 0.89 (1.4% of price) | annualised 20d 18.6%
Volume: 0.11x the 20-day average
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
Three-year record: +14.6% a year | beta to the market 1.11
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.53 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +44.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 5.55M | fund size: 341.49M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming EWN)

### Spain (EWP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Spanish Inflation Hits Nine-Month Low in Final 2026 Estimate](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518f796224d29af0a18b329942433&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fspanish-inflation-hits-nine-month-low-in-final-2026-estimate-2612%2f&c=8690265147114015136&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  Spain's December flash CPI rose 3.5% YoY, down from 4.0% and below the 3.7% forecast, with EU-harmonised inflation at 3.4%, a nine-month low.
- [西班牙ETF-iShares MSCI收跌0.5%，成交额1383.49万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518f796224d29af0a18b329942433&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqs5302604.shtml&c=17729564812153222421&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，西班牙ETF-iShares MSCI（EWP）收跌0.5%，报55.58美元，成交额1383.49万美元，市值18.88亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.49 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 55.77 (-0.5%), 50d 56.99 (-2.6%), 200d 58.23 (-4.7%); 50d below 200d
Momentum: RSI(14) 45.7 | MACD -0.492 vs signal -0.652 (histogram 0.160)
Returns: 1d -0.2% | 5d +0.1% | 1m -3.1% | 3m -6.3%
52-week range: 51.63 - 63.23 (now 33.3% of the way up)
Volatility: ATR(14) 0.76 (1.4% of price) | annualised 20d 18.6%
Volume: 0.05x the 20-day average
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
Three-year record: +26.3% a year | beta to the market 0.80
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 37.35M | fund size: 2.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Taiwan (EWT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Taiwan Shines as Global Stocks Slip: SPY, QQQ, DIA Fall Amid Fading Santa Rally Hopes](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351919cc20435ab63f9f496ac73df5&url=https%3a%2f%2ffinance.biggo.com%2fnews%2f62ae446e-2808-45e3-981e-a29344ce1353&c=1102086704183372953&mkt=en-us)  
  <sub>finance.biggo, 16h ago</sub>  
  U.S. equity benchmarks are headed for a weekly loss as geopolitical shocks, rising Treasury yields and a chip-export bill extinguish Santa Claus ...
- [iShares MSCI Taiwan ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351919cc20435ab63f9f496ac73df5&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-taiwan-etf-us46434g7723&c=16339008689548415216&mkt=en-us)  
  <sub>Insider, 16h ago</sub>  
  Live iShares MSCI Taiwan ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 76.68 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 80.98 (-5.3%), 50d 89.70 (-14.5%), 200d 96.41 (-20.5%); 50d below 200d
Momentum: RSI(14) 41.3 | MACD -4.142 vs signal -4.375 (histogram 0.232)
Returns: 1d +0.1% | 5d +1.0% | 1m -15.7% | 3m -32.1%
52-week range: 63.53 - 118.00 (now 24.1% of the way up)
Volatility: ATR(14) 3.45 (4.5% of price) | annualised 20d 67.1%
Volume: 0.04x the 20-day average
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
Three-year record: +25.3% a year | beta to the market 1.42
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.32 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +61.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 85.00M | fund size: 6.52B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### United Kingdom (EWU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI United Kingdom ETF (EWU)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518e00b7d482d86aa90e64548bace&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWU%2fchart%2f&c=7926136263903755575&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [英国ETF-iShares MSCI开盘下跌0.49%，报46.26美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518e00b7d482d86aa90e64548bace&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2fkpgg%2f2026-12-29%2fdoc-inkfvnte1704007.shtml&c=6530402307537165933&mkt=en-us)  
  <sub>新浪财经, 24h ago</sub>  
  英国ETF-iShares MSCI（EWU）周二美股开盘下跌0.49%，报46.26美元。英国ETF-iShares MSCI当前市值约为38.17亿美元。 此前一个交易日，英国ETF-iShares MSCI收盘下跌0.09%，报46.49美元。过去5个交易日，英国ETF-iShares MSCI累计上涨2.58%。年初至今，英国ETF-iShares MSCI累计上涨7.46%。
- [英国ETF-iShares MSCI收跌0.75%，成交额5172.3万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518e00b7d482d86aa90e64548bace&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9447694.shtml&c=1534054208554517430&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，英国ETF-iShares MSCI（EWU）收跌0.75%，报46.14美元，成交额5172.3万美元，市值38.3亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 46.12 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 46.31 (-0.4%), 50d 46.85 (-1.5%), 200d 46.97 (-1.8%); 50d below 200d
Momentum: RSI(14) 48.5 | MACD -0.226 vs signal -0.321 (histogram 0.095)
Returns: 1d -0.0% | 5d +1.0% | 1m -1.1% | 3m -0.9%
52-week range: 43.85 - 49.39 (now 41.0% of the way up)
Volatility: ATR(14) 0.54 (1.2% of price) | annualised 20d 18.5%
Volume: 0.01x the 20-day average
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
Three-year record: +16.1% a year | beta to the market 0.68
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
Weighted price target: +17.3% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 67.80M | fund size: 3.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Mexico (EWW) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI Mexico ETF (EWW)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351922259e40599e622c779865ff0d&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWW%2flatest-news%2f&c=11875460064645588513&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [墨西哥投资指数ETF-iShares MSCI收跌0.24%，成交额5200.18万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351922259e40599e622c779865ff0d&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqw1513664.shtml&c=17066648948017912595&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，墨西哥投资指数ETF-iShares MSCI（EWW）收跌0.24%，报71.18美元，成交额5200.18万美元，市值13.95亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 71.00 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 70.73 (+0.4%), 50d 73.34 (-3.2%), 200d 75.26 (-5.7%); 50d below 200d
Momentum: RSI(14) 47.5 | MACD -0.684 vs signal -1.020 (histogram 0.336)
Returns: 1d -0.3% | 5d +0.5% | 1m -3.4% | 3m -0.1%
52-week range: 67.05 - 81.23 (now 27.9% of the way up)
Volatility: ATR(14) 1.20 (1.7% of price) | annualised 20d 21.9%
Volume: 0.03x the 20-day average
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 2.05 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +14.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 18.90M | fund size: 1.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Korea (EWY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI South Korea ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35191364fd44ae82600d41a656604e&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fewy&c=790452059397338268&mkt=en-us)  
  <sub>Business Insider, 14h ago</sub>  
  Latest quote: 126.03 +1.17 (+0.94%) No data available Try again later Snapshot Updated Dec 30, 2026 08:37:01 AM ET Historical Prices No data available Try again later ...
- [iShares MSCI South Korea ETF (EWY)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35191364fd44ae82600d41a656604e&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fEWY%2flatest-news%2f&c=9665331078479750015&mkt=en-us)  
  <sub>Yahoo Finance, 23h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [韩国ETF-iShares MSCI收跌0.08%，成交额11.89亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35191364fd44ae82600d41a656604e&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9434637.shtml&c=3151272295487973166&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，韩国ETF-iShares MSCI（EWY）收跌0.08%，报124.86美元，成交额11.89亿美元，市值184.98亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 125.55 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 134.82 (-6.9%), 50d 140.69 (-10.8%), 200d 164.47 (-23.7%); 50d below 200d
Momentum: RSI(14) 41.5 | MACD -5.327 vs signal -4.984 (histogram -0.343)
Returns: 1d +0.6% | 5d +0.8% | 1m -13.3% | 3m -31.3%
52-week range: 97.22 - 219.20 (now 23.2% of the way up)
Volatility: ATR(14) 5.29 (4.2% of price) | annualised 20d 67.4%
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
Three-year record: +31.1% a year | beta to the market 2.70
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 75.60M | fund size: 9.49B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Brazil (EWZ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [巴西ETF-iShares MSCI收涨0.43%，成交额5.7亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35191dbeb343afa2184a406c3f1e75&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9441003.shtml&c=16949877893242354704&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，巴西ETF-iShares MSCI（EWZ）收涨0.43%，报30.25美元，成交额5.7亿美元，市值75.28亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。
- [Caged e ata do Federal Reserve fecham semana antes do Ano Novo; Ibovespa em dólar sobe hoje (30)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35191dbeb343afa2184a406c3f1e75&url=https%3a%2f%2fwww.moneytimes.com.br%2fcaged-e-ata-do-federal-reserve-fecham-semana-antes-do-ano-novo-ibovespa-em-dolar-sobe-hoje-30-rens%2f&c=8912976592292365701&mkt=en-us)  
  <sub>Money Times, 15h ago</sub>  
  No último pregão da B3 de 2026, os investidores devem aguardar até a tarde para encarar os últimos indicadores do ano nesta quarta-feira (30). Por aqui, ...
- [Estados Unidos — Brasil: Ibovespa fecha quase estável com dólar em alta e agenda concentrada em desemprego e contas públicas](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35191dbeb343afa2184a406c3f1e75&url=https%3a%2f%2fprensamercosur.org%2f2026%2f12%2f29%2festados-unidos-brasil-ibovespa-fecha-quase-estavel-com-dolar-em-alta-e-agenda-concentrada-em-desemprego-e-contas-publicas%2f&c=12710675888304204547&mkt=en-us)  
  <sub>prensamercosur, 25h ago</sub>  
  O Ibovespa encerrou a segunda-feira (28) praticamente estável, com alta de 0,01%, aos 166.996,88 pontos, depois de passar boa parte do pregão no vermelho. Já o dólar à vista subiu 0,57%, cotado a R$ 5 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 30.34 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 30.30 (+0.1%), 50d 32.05 (-5.3%), 200d 35.87 (-15.4%); 50d below 200d
Momentum: RSI(14) 46.2 | MACD -0.535 vs signal -0.742 (histogram 0.207)
Returns: 1d +0.3% | 5d +1.3% | 1m -8.8% | 3m -18.6%
52-week range: 28.54 - 43.54 (now 12.0% of the way up)
Volatility: ATR(14) 0.66 (2.2% of price) | annualised 20d 25.7%
Volume: 0.03x the 20-day average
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
Three-year record: +0.7% a year | beta to the market 0.76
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.78 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +32.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 200.55M | fund size: 6.08B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### South Africa (EZA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [South Africa Seeks Additional $715 Million for Student Funding](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351933d48f43328ad9d52ab89ad17c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsouth-africa-seeks-additional-715-million-for-student-funding-2612%2f&c=16317089306129609000&mkt=en-us)  
  <sub>ainvest, 14h ago</sub>  
  South Africa's government needs an additional R12.8B ($715M) for NSFAS's 2027 academic year, with ministers agreeing in principle, Bloomberg reported.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 59.91 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 60.40 (-0.8%), 50d 62.02 (-3.4%), 200d 65.81 (-9.0%); 50d below 200d
Momentum: RSI(14) 45.9 | MACD -0.447 vs signal -0.619 (histogram 0.173)
Returns: 1d -0.2% | 5d +0.0% | 1m -1.1% | 3m -6.4%
52-week range: 56.26 - 81.60 (now 14.4% of the way up)
Volatility: ATR(14) 1.17 (2.0% of price) | annualised 20d 25.4%
Volume: 0.02x the 20-day average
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
Three-year record: +20.0% a year | beta to the market 1.15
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
Weighted price target: +29.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 7.90M | fund size: 473.29M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold mining companies (GDX) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [5 Reasons to Buy Gold, Silver and Copper in 2027, Plus 6 Top Metal Funds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d1321548bfa87c958ff198d0a9&url=https%3a%2f%2fweissratings.com%2fen%2fweiss-ratings-daily%2f5-reasons-to-buy-gold-silver-and-copper-in-2027-plus-6-top-metal-funds&c=12006016592171091622&mkt=en-us)  
  <sub>weissratings, 19h ago</sub>  
  If economic growth cools in 2027 or inflation eases enough for the Fed to pivot, even a modest dip in 10-year Treasury yields could quickly light a fire under gold and silver. Ballooning sovereign ...
- [VanEck Gold Miners ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d1321548bfa87c958ff198d0a9&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvaneck-gold-miners-etf-us92189f1066&c=3954378611205053520&mkt=en-us)  
  <sub>Insider, 12h ago</sub>  
  Live VanEck Gold Miners ETF price, chart, historical prices and fund holdings from Markets Insider.
- [GDX Rejected at $77.91 Resistance, $66.79 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d1321548bfa87c958ff198d0a9&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f149%2fGDX_as_a_Liquidity_Pulse_for_Institutional_Tactics_122926091801_1798597082.html&c=2546033034317833371&mkt=en-us)  
  <sub>Stock Traders Daily, 20h ago</sub>  
  GDX was rejected at long-term resistance of $77.91 on Dec 11 and is moving toward support at $66.79. Mixed signals across timeframes. Dec 29 analysis.
- [Gold Mining Shares Sit Behind the VanEck GDX Payout Figure (ASX:GDX)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d1321548bfa87c958ff198d0a9&url=https%3a%2f%2fkalkine.com.au%2fnews%2ffinancial%2fgold-mining-shares-sit-behind-the-vaneck-gdx-payout-figure-asxgdx&c=7901524435563223155&mkt=en-us)  
  <sub>kalkine, 23h ago</sub>  
  Canada and the United States are the largest country weights.
- [Gold's worst year since 2013: What history says happens when the Fed stops hiking](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d1321548bfa87c958ff198d0a9&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fpersonalfinance%2fgold-s-worst-year-since-2013-what-history-says-happens-when-the-fed-stops-hiking%2far-AA2ky33e&c=7676563185062911875&mkt=en-us)  
  <sub>Benzinga on MSN, 32h ago</sub>  
  The common rule of thumb on Wall Street is that gold suffers during Fed hiking cycles. History has rarely been that simple. In seven of the past 10 cycles, gold was actually higher a year after the ...
- [金矿指数ETF-Market Vectors 美交所收跌1.84%，成交额11.38亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518d1321548bfa87c958ff198d0a9&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqu0906022.shtml&c=11015148196811460484&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，金矿指数ETF-Market Vectors 美交所（GDX）收跌1.84%，报75.25美元，成交额11.38亿美元，市值240.99亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.50 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 78.31 (-3.6%), 50d 79.52 (-5.1%), 200d 85.61 (-11.8%); 50d below 200d
Momentum: RSI(14) 43.4 | MACD -1.094 vs signal -1.012 (histogram -0.082)
Returns: 1d +0.3% | 5d -0.7% | 1m -3.2% | 3m -14.0%
52-week range: 68.40 - 115.84 (now 15.0% of the way up)
Volatility: ATR(14) 2.47 (3.3% of price) | annualised 20d 36.4%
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
Three-year record: +36.3% a year | beta to the market 0.94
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
Weighted price target: +22.4% above the current prices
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
Share count change: 1 week: +0.6% (153.01M) over 7d | 1 month: -1.1% (-266.99M) over 32d | 3 months: -7.7% (-2.02B) over 90d
Shares outstanding: 319.67M | fund size: 24.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Software (IGV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Which ETFs Hold Palo Alto Networks As Software Stocks Slip?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a8e33e40c8b7ab133ac7740b26&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2fetfs-hold-palo-alto-networks-140939172.html&c=16900082472764433550&mkt=en-us)  
  <sub>Yahoo Finance, 9h ago</sub>  
  You can own Palo Alto Networks directly and let that single stock drive more of your portfolio’s ups and downs. Or you can own it inside a fund, where its results are blended with other companies.
- [Should you invest in the iShares expanded tech-software sector ETF (IGV)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a8e33e40c8b7ab133ac7740b26&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2ftechnology%2fshould-you-invest-in-the-ishares-expanded-tech-software-sector-etf-igv%2far-AA2kC3SN&c=12210034536466025268&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Designed to provide broad exposure to the Technology - Software segment of the equity market, the iShares Expanded Tech-Software Sector ETF (IGV) is a passively managed exchange traded fund launched ...
- [A stealth SaaSpocalypse is hammering Salesforce and ServiceNow: Chart of the day](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a8e33e40c8b7ab133ac7740b26&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fa-stealth-saaspocalypse-is-hammering-salesforce-and-servicenow-chart-of-the-day%2far-AA2kBGFM&c=10640437047703043670&mkt=en-us)  
  <sub>Yahoo Finance on MSN, 12h ago</sub>  
  Software stocks look like they did fine this year — until you take out the cybersecurity winners.
- [The SaaSpocalypse isn't over. It's just gone into stealth mode](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a8e33e40c8b7ab133ac7740b26&url=https%3a%2f%2ffinance.yahoo.com%2fvideo%2fthe-saaspocalypse-isnt-over-its-just-gone-into-stealth-mode-214633576.html&c=15253891558086477275&mkt=en-us)  
  <sub>Yahoo Finance, 25h ago</sub>  
  Yahoo Finance Markets and Data Editor joins Deirdre Bosa Live to break down the ongoing "stealth SaaSpocalypse," which software companies are still feeling the pain, and why the sector's struggles ...
- [iShares Expanded Tech-Software Sector ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a8e33e40c8b7ab133ac7740b26&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-expanded-tech-software-sector-etf-us4642875151&c=7297180070538033476&mkt=en-us)  
  <sub>Insider, 14h ago</sub>  
  Live iShares Expanded Tech-Software Sector ETF price, chart, historical prices and fund holdings from Markets Insider.
- [一场隐蔽的“SaaS 崩盘”正在冲击Salesforce和ServiceNow](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a8e33e40c8b7ab133ac7740b26&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fc%2f2026-12-30%2fdoc-inkfxmiy9321756.shtml%3ffinpagefr%3dp_108&c=5783067972130683349&mkt=en-us)  
  <sub>新浪财经, 10h ago</sub>  
  今年 2 月，投资者看了一眼 Anthropic 推出的办公 AI，便纷纷抛售软件股。而自 8 月下旬以来，他们则在悄悄离场。 你可能没有注意到这一点。软件 ETF（IGV）今年仅下跌约 1%。但据雅虎财经计算，如果剔除其中十几只网络安全股，其余成分股下跌约 20%。 第一轮抛售被称为 “SaaSpocalypse”。SaaS 是指通过订阅方式租用的软件。交易员不分好坏地抛售，软件股在一周内下跌约 ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 106.84 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 101.47 (+5.3%), 50d 101.71 (+5.0%), 200d 96.65 (+10.5%); 50d above 200d
Momentum: RSI(14) 63.0 | MACD 1.364 vs signal 0.574 (histogram 0.789)
Returns: 1d +2.1% | 5d +3.2% | 1m +8.2% | 3m +0.3%
52-week range: 74.67 - 112.67 (now 84.7% of the way up)
Volatility: ATR(14) 2.56 (2.4% of price) | annualised 20d 30.5%
Volume: 0.03x the 20-day average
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
Three-year record: +8.5% a year | beta to the market 1.15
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
Weighted price target: +14.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 12.50M | fund size: 1.34B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### India (INDA) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [SBI Mutual Fund's new ETF FoF: NFO dates, minimum investment and other details](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2fwww.cnbctv18.com%2fpersonal-finance%2fsbi-mutual-fund-new-etf-fof-nfo-minimum-investment-details-20062812.htm&c=8898016921185363335&mkt=en-us)  
  <sub>CNBCTV18, 14h ago</sub>  
  SBI Mutual Fund has launched the SBI MSCI India ETF Fund of Fund, with the NFO opening on January 1, 2027. Discover investment details, asset allocation, and ri ...
- [SBI Mutual Fund opens SBI MSCI India ETF FoF NFO](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2fwww.newsbytesapp.com%2fnews%2fbusiness%2fsbi-mutual-fund-opens-sbi-msci-india-etf-fof-nfo%2ftldr&c=4818732930768635076&mkt=en-us)  
  <sub>NewsBytes, 22h ago</sub>  
  SBI Mutual Fund has launched the SBI MSCI India ETF Fund of Fund, with the NFO running from January 1 to January 14, 2027. The minimum investment during this period is ₹5,000.
- [Investing in 2027? 5 investment options Indian investors should watch - from mutual funds to gold ETFs; list](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2fwww.msn.com%2fen-in%2fmoney%2finvestment%2finvesting-in-2027-5-investment-options-indian-investors-should-watch-from-mutual-funds-to-gold-etfs-list%2far-AA2ky7VT&c=11914895920948257042&mkt=en-us)  
  <sub>Mint on MSN, 31h ago</sub>  
  The company expects 2027 to offer investment opportunities across different asset classes. It has stressed the importance of diversifying portfolios and following disciplined investment strategies to ...
- [Rigetti Climbs 7% as India’s C-DAC Accepts Its 108-Qubit Quantum Computer, but the Stock Is Still Down 50% This Year](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2f247wallst.com%2finvesting%2f2026%2f12%2f29%2frigetti-climbs-7-as-indias-c-dac-accepts-its-108-qubit-quantum-computer-but-the-stock-is-still-down-50-this-year%2f&c=2838522532745287070&mkt=en-us)  
  <sub>24/7 Wall St., 31h ago</sub>  
  A government customer in India has formally accepted a quantum computer built by Rigetti Computing (NASDAQ:RGTI), which gives the company a commercial win at the end of a punishing year. Rigetti stock ...
- [How Can Investors Track the Nifty 50 Through the Global X India Nifty 50 ETF (ASX:NDIA)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fhow-can-investors-track-the-nifty-50-through-the-global-x-india-nifty-50-etf-asxndia&c=15911454559446502928&mkt=en-us)  
  <sub>kalkine, 22h ago</sub>  
  A: The Global X India Nifty 50 ETF provides index exposure to large Indian companies. It trades on the ASX under the code NDIA and is classed in the Equity World Other category.
- [iShares MSCI India ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-msci-india-etf-us46429b5984&c=11751009680191422517&mkt=en-us)  
  <sub>Insider, 17h ago</sub>  
  Live iShares MSCI India ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Invesco India Nifty Bank ETF-Growth](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2feconomictimes.indiatimes.com%2finvesco-india-nifty-bank-etf%2fmffactsheet%2fschemeid-46133.cms&c=8146410701658479285&mkt=en-us)  
  <sub>Indiatimes, 27h ago</sub>  
  1. Current NAV: The Current Net Asset Value of the Invesco India Nifty Bank ETF as of Dec 28, 2026 is Rs 63.32 for Growth option of its Regular plan. 2. Returns: Its trailing returns over different ...
- [India’s equity investors look beyond blue chips for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190e9be1424b94edfc33166c0537&url=https%3a%2f%2ftradersunion.com%2fnews%2fstocks%2fshow%2f4903190-india-equity-investors-blue-chips-2027%2f&c=14580148547243554712&mkt=en-us)  
  <sub>tradersunion, 23h ago</sub>  
  India’s equity investors look beyond blue chips for 2027 after a turbulent 2026: drugmakers led gains, while AI hardware outpaced software exporters in India.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 51.18 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 52.59 (-2.7%), 50d 51.18 (+0.0%), 200d 49.22 (+4.0%); 50d above 200d
Momentum: RSI(14) 38.6 | MACD 0.024 vs signal 0.341 (histogram -0.316)
Returns: 1d -0.7% | 5d -2.1% | 1m -4.2% | 3m +9.6%
52-week range: 45.42 - 54.56 (now 63.0% of the way up)
Volatility: ATR(14) 0.50 (1.0% of price) | annualised 20d 10.0%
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
Three-year record: +2.1% a year | beta to the market 0.45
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.51 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +19.0% above the current prices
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
Share count change: 1 week: +2.5% (180.43M) over 7d | 1 month: +34.2% (1.92B) over 32d | 3 months: +2.5% (187.19M) over 90d
Shares outstanding: 147.16M | fund size: 7.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Defence and aerospace (ITA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Aerospace & Defense ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518b09b4a4465ad257a6d1e34ba27&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fita&c=6720567841939987611&mkt=en-us)  
  <sub>Insider, 16h ago</sub>  
  Live iShares U.S. Aerospace & Defense ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 75.21 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 73.43 (+2.4%), 50d 71.28 (+5.5%), 200d 74.79 (+0.6%); 50d below 200d
Momentum: RSI(14) 59.6 | MACD 1.177 vs signal 0.958 (histogram 0.219)
Returns: 1d +0.2% | 5d +1.2% | 1m +5.6% | 3m +8.9%
52-week range: 66.17 - 84.41 (now 49.6% of the way up)
Volatility: ATR(14) 1.33 (1.8% of price) | annualised 20d 23.1%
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
Three-year record: +22.2% a year | beta to the market 0.99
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
Weighted price target: +11.7% above the current prices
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
Share count change: 1 week: -5.3% (-658.25M) over 7d | 1 month: -12.9% (-1.72B) over 32d | 3 months: +137.8% (6.75B) over 90d
Shares outstanding: 154.89M | fund size: 11.65B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Transport and delivery (IYT) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares U.S. Transportation ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518b3b2b9443c8b1fd6e35e8cba3b&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fishares-transportation-average-etf-us4642871929&c=5213877591395758126&mkt=en-us)  
  <sub>Business Insider, 66h ago</sub>  
  Latest quote: 72.59-8.03 (-9.96%) No data available Try again later Snapshot Updated Dec 27, 2026 11:20:01 PM ET Historical Prices No data available Try again later ...
- [运输指数ETF-iShares收跌0.59%，成交额3017.38万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518b3b2b9443c8b1fd6e35e8cba3b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9455275.shtml&c=702015028406179238&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，运输指数ETF-iShares（IYT）收跌0.59%，报80.35美元，成交额3017.38万美元，市值19.4亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 80.60 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 80.16 (+0.5%), 50d 81.30 (-0.9%), 200d 82.20 (-1.9%); 50d below 200d
Momentum: RSI(14) 51.2 | MACD -0.385 vs signal -0.652 (histogram 0.267)
Returns: 1d +0.3% | 5d +1.9% | 1m -2.3% | 3m +2.6%
52-week range: 72.18 - 90.01 (now 47.2% of the way up)
Volatility: ATR(14) 1.27 (1.6% of price) | annualised 20d 21.4%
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.77 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +24.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 2.80M | fund size: 225.68M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US regional banks (KRE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [KRE Breaks Below $65.05 Support](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189070414c1bb8fa16d8c67f6e37&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f150%2fKRE_Risk_Channels_and_Responsive_Allocation_122926114401_1798605842.html&c=12484789791738621039&mkt=en-us)  
  <sub>Stock Traders Daily, 18h ago</sub>  
  KRE broke below long-term support at $65.05 on Dec 9; that level now acts as resistance. Bearish signals across all timeframes. Dec 29 analysis.
- [区域银行指数ETF-SPDR KBW收跌0.49%，成交额5.58亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189070414c1bb8fa16d8c67f6e37&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqw1502405.shtml&c=8760441317574861225&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，区域银行指数ETF-SPDR KBW（KRE）收跌0.49%，报61.18美元，成交额5.58亿美元，市值36.01亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 60.76 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 62.86 (-3.3%), 50d 68.09 (-10.8%), 200d 70.67 (-14.0%); 50d below 200d
Momentum: RSI(14) 27.4 | MACD -2.153 vs signal -2.311 (histogram 0.159)
Returns: 1d -0.7% | 5d +0.3% | 1m -12.5% | 3m -12.5%
52-week range: 60.24 - 77.93 (now 3.0% of the way up)
Volatility: ATR(14) 1.07 (1.8% of price) | annualised 20d 16.3%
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
Three-year record: +7.7% a year | beta to the market 0.90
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.79 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +35.2% above the current prices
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
Share count change: 1 week: -0.3% (-12.98M) over 7d | 1 month: +13.9% (484.52M) over 32d | 3 months: +14.9% (513.51M) over 90d
Shares outstanding: 65.29M | fund size: 3.97B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Saudi Arabia (KSA) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Seven Saudi Ports Told to Evacuate: The Price Effect Is in Freight, Not Barrels](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3519281ec04a0b803a81b40567172c&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fseven-saudi-ports-told-to-evacuate-the-price-effect-is-in-freight-not-barrels-2612%2f&c=8576621004335874876&mkt=en-us)  
  <sub>ainvest, 17h ago</sub>  
  Reuters' reporting on the December 18 wave of Houthi claims — two refineries, two power stations and the Hawiyah gas plant — concluded that no disruption to Saudi oil production or exports from those ...
- [Nabors: Saudi Delays Are Flattering The Cash Flow Upgrade](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3519281ec04a0b803a81b40567172c&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980872-nabors-saudi-delays-are-flattering-the-cash-flow-upgrade&c=11028358003609152967&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Nabors raises its free cash flow outlook by $80 million, partly reflecting delayed Saudi rig payments and customer invoice sales amid substantial debt.
- [Saudi Court Suspends Order for Jazadco to Pay Saudi Industrial Development Fund](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3519281ec04a0b803a81b40567172c&url=https%3a%2f%2fwww.marketscreener.com%2fnews%2fsaudi-court-suspends-order-for-jazadco-to-pay-saudi-industrial-development-fund-ce7959d8d18af727&c=10176922630965090126&mkt=en-us)  
  <sub>MarketScreener, 10h ago</sub>  
  Jazadco Ordered to Pay SAR101 Million Over Loan to Al-Reef Sugar Refining MT Dec. 21 Jazan Development And Investment Company Receives Enforcement Order From Saudi Industrial Development Fund CI Nov.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 33.60 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 34.49 (-2.6%), 50d 34.79 (-3.4%), 200d 37.21 (-9.7%); 50d below 200d
Momentum: RSI(14) 34.4 | MACD -0.461 vs signal -0.383 (histogram -0.078)
Returns: 1d +0.4% | 5d -1.3% | 1m -5.2% | 3m -7.5%
52-week range: 33.47 - 40.63 (now 1.8% of the way up)
Volatility: ATR(14) 0.29 (0.9% of price) | annualised 20d 14.4%
Volume: 0.12x the 20-day average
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
Three-year record: -4.5% a year | beta to the market 0.11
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
Weighted price target: +19.8% above the current prices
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
Share count change: 1 week: +1.1% (5.86M) over 7d | 1 month: +4.2% (22.59M) over 32d | 3 months: -3.7% (-21.61M) over 90d
Shares outstanding: 16.64M | fund size: 559.19M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### China (MCHI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [iShares MSCI China ETF (MCHI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190b3a48451d8cd45f353e14fe6b&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fMCHI%2fsec-filing%2f&c=14814221313659703824&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Asian stocks diverge amid fresh U.S.-China tech restrictions and steady U.S. futures](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190b3a48451d8cd45f353e14fe6b&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687374-asian-stocks-diverge-amid-fresh-us-china-tech-restrictions-steady-us-futures&c=3111076825831073368&mkt=en-us)  
  <sub>Seeking Alpha, 17h ago</sub>  
  Asian equity markets traded mixed on Wednesday as renewed U.S.-China trade tensions weighed on sentiment. President Donald Trump said he would allow legislation tightening restrictions on China's acce ...
- [中国ETF-iShares MSCI收跌0.55%，成交额6218.65万美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35190b3a48451d8cd45f353e14fe6b&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqu0917156.shtml&c=4871411075002915573&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，中国ETF-iShares MSCI（MCHI）收跌0.55%，报46.63美元，成交额6218.65万美元，市值53.25亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 47.23 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 46.87 (+0.8%), 50d 48.21 (-2.0%), 200d 53.15 (-11.1%); 50d below 200d
Momentum: RSI(14) 49.1 | MACD -0.348 vs signal -0.521 (histogram 0.173)
Returns: 1d +1.3% | 5d +0.7% | 1m -1.1% | 3m -9.5%
52-week range: 45.88 - 64.26 (now 7.3% of the way up)
Volatility: ATR(14) 0.64 (1.3% of price) | annualised 20d 16.3%
Volume: 0.06x the 20-day average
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
Three-year record: +7.3% a year | beta to the market 0.51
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
Weighted price target: +66.3% above the current prices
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
Share count change: 1 week: -0.9% (-48.98M) over 7d | 1 month: -2.5% (-142.64M) over 32d | 3 months: -4.0% (-225.33M) over 90d
Shares outstanding: 115.51M | fund size: 5.46B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Chip makers (SMH) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [SMH at a Critical Juncture: This Level Must Hold to Prevent Another Leg Lower](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a56ea54af1b73741e8c383884e&url=https%3a%2f%2fwww.barrons.com%2finvestor-circle%2fcommunity%2fsmh-at-a-critical-juncture-this-level-must-hold-to-prevent-another-leg-lower-191&c=7109172901583139876&mkt=en-us)  
  <sub>Barron's, 30h ago</sub>  
  The semiconductors continue to trend lower, with the VanEck Semiconductor ETF 33% below its 52 week high showing weakness across the sector. One ...
- [VanEck Semiconductor ETF (SMH)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a56ea54af1b73741e8c383884e&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fSMH%2fpress-releases%2f&c=7086357262105356235&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [The 5 Best Semiconductor ETFs for 2027](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a56ea54af1b73741e8c383884e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fthe-5-best-semiconductor-etfs-for-2027%2far-AA2kyNYr&c=2307852963029287616&mkt=en-us)  
  <sub>The Motley Fool on MSN, 27h ago</sub>  
  The next phase of the AI revolution could create a new set of semiconductor winners in 2027.
- [Prediction: The Semiconductor ETF Will Close Out 2027 Near This Price After 4 Straight Years of Beating the S&P 500](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a56ea54af1b73741e8c383884e&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2fprediction-the-semiconductor-etf-will-close-out-2027-near-this-price-after-4-straight-years-of-beating-the-s-p-500%2far-AA2kAasi&c=5312820840178899272&mkt=en-us)  
  <sub>The Motley Fool on MSN, 19h ago</sub>  
  Another year of impressive earnings growth for chipmakers could translate to a surprisingly modest gain for the fund.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 442.75 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 441.61 (+0.3%), 50d 470.83 (-6.0%), 200d 530.17 (-16.5%); 50d below 200d
Momentum: RSI(14) 47.1 | MACD -5.158 vs signal -8.611 (histogram 3.453)
Returns: 1d -0.3% | 5d -0.2% | 1m -1.4% | 3m -27.3%
52-week range: 360.13 - 668.91 (now 26.8% of the way up)
Volatility: ATR(14) 19.57 (4.4% of price) | annualised 20d 58.0%
Volume: 0.05x the 20-day average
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
Three-year record: +37.4% a year | beta to the market 2.32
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
Weighted price target: +52.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 11.67M | fund size: 5.17B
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
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 28.70 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 28.38 (+1.1%), 50d 29.86 (-3.9%), 200d 36.82 (-22.1%); 50d below 200d
Momentum: RSI(14) 48.4 | MACD -0.586 vs signal -0.771 (histogram 0.185)
Returns: 1d -0.1% | 5d +4.2% | 1m -2.1% | 3m -15.1%
52-week range: 27.06 - 43.74 (now 9.8% of the way up)
Volatility: ATR(14) 0.49 (1.7% of price) | annualised 20d 28.3%
Volume: 0.01x the 20-day average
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
Three-year record: -1.1% a year | beta to the market 0.59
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.80 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +29.1% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 15.65M | fund size: 449.16M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 5 headline(s), none naming TUR)

### US real estate (VNQ) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Vanguard Real Estate ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c84f7d45b6ba79dc979b29efba&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fvanguard-real-estate-index-fund-etf-shares-us9229085538&c=9598478002496943441&mkt=en-us)  
  <sub>Business Insider, 11h ago</sub>  
  Latest quote: 97.78 +0.34 (+0.35%) No data available Try again later Snapshot Updated Dec 30, 2026 07:02:01 AM ET Historical Prices No data available Try again later ...
- [Five REIT ETFs worth tracking: yields, returns, and costs compared](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c84f7d45b6ba79dc979b29efba&url=https%3a%2f%2ffinance.yahoo.com%2freal-estate%2farticles%2ffive-reit-etfs-worth-tracking-230905873.html&c=13290635085965120528&mkt=en-us)  
  <sub>Yahoo Finance, 24h ago</sub>  
  A screen of REIT and real estate ETFs returned a clear pattern. Four of the five picks below are US-focused, and one adds global reach. Prices and returns are index snapshots and may lag live quotes.
- [CSRE: An Actively Managed REIT Refuge From The AI Trend](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c84f7d45b6ba79dc979b29efba&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980940-csre-an-actively-managed-reit-refuge-from-the-ai-trend&c=16610661828526894468&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  The bull case for CSRE: it beat active and passive REIT ETF peers, and its recent negative correlation with AI stocks may hedge concentration.
- [不动产信托指数ETF-Vanguard收跌0.65%，成交额2.31亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c84f7d45b6ba79dc979b29efba&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqq9429978.shtml&c=5797067170835905019&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，不动产信托指数ETF-Vanguard（VNQ）收跌0.65%，报97.44美元，成交额2.31亿美元，市值394.67亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 97.36 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 96.05 (+1.4%), 50d 95.25 (+2.2%), 200d 95.21 (+2.3%); 50d above 200d
Momentum: RSI(14) 59.2 | MACD 0.667 vs signal 0.469 (histogram 0.198)
Returns: 1d -0.1% | 5d +1.3% | 1m +2.3% | 3m +8.6%
52-week range: 87.00 - 100.95 (now 74.2% of the way up)
Volatility: ATR(14) 1.11 (1.1% of price) | annualised 20d 11.4%
Volume: 0.05x the 20-day average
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
Three-year record: +7.1% a year | beta to the market 0.78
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
Ratings by weight: buy 100.0% | hold 0.0% | sell 0.0% (mean 1.61 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +9.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 370.18M | fund size: 36.04B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Biotech (XBI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street SPDR S&P Biotech ETF (XBI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189938d24d36b23225efe8589f68&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXBI%2fseasonality%2f&c=13154069266911196819&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [State Street SPDR S&P Biotech ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189938d24d36b23225efe8589f68&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fspdr-sp-biotech-etf-us78464a8707&c=11712111735741111465&mkt=en-us)  
  <sub>Insider, 15h ago</sub>  
  Live State Street SPDR S&P Biotech ETF price, chart, historical prices and fund holdings from Markets Insider.
- [XBI Rejected at $163.36 Resistance, $151.34 Support Next](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189938d24d36b23225efe8589f68&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f78%2fTechnical_Reactions_to_XBI_Trends_in_Macro_Strategies_122926014401_1798569842.html&c=10184052977651133829&mkt=en-us)  
  <sub>Stock Traders Daily, 28h ago</sub>  
  XBI was rejected at long-term resistance of $163.36 on Dec 3 and is moving toward support at $151.34. Neutral signals across all timeframes. Dec 29 analysis.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 154.95 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 158.26 (-2.1%), 50d 154.92 (+0.0%), 200d 147.66 (+4.9%); 50d above 200d
Momentum: RSI(14) 47.1 | MACD 0.087 vs signal 0.672 (histogram -0.585)
Returns: 1d +0.1% | 5d -0.4% | 1m -3.3% | 3m -1.7%
52-week range: 118.78 - 169.55 (now 71.2% of the way up)
Volatility: ATR(14) 3.44 (2.2% of price) | annualised 20d 23.0%
Volume: 0.06x the 20-day average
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
Three-year record: +19.8% a year | beta to the market 0.87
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
Ratings by weight: buy 58.1% | hold 41.9% | sell 0.0% (mean 2.20 on a 1=strong buy to 5=strong sell scale)
Weighted price target: -3.3% above the current prices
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
Direction: flat (1 month)
Share count change: 1 week: +3.3% (345.95M) over 7d | 1 month: +0.3% (29.37M) over 32d | 3 months: -4.0% (-449.86M) over 90d
Shares outstanding: 69.93M | fund size: 10.84B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US house builders (XHB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [FHFA House Price Index Retreats From Record High In October](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518cdb9b64bb2a84ed7c285f66ede&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980920-fhfa-house-price-index-retreats-from-record-high-october&c=1452193636961761013&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  The Federal Housing Finance Agency House Price Index unexpectedly fell in October. The index was down 0.6% to 441.9, missing the forecast of 0.1% monthly growth.
- [S&P Cotality Case-Shiller Index: Price Growth Losing Momentum](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518cdb9b64bb2a84ed7c285f66ede&url=https%3a%2f%2fseekingalpha.com%2farticle%2f4980923-sp-cotality-case-shiller-index-price-growth-losing-momentum&c=2766274697990967262&mkt=en-us)  
  <sub>Seeking Alpha, 28h ago</sub>  
  Home prices rose for the 6th month, according to the S&P Cotality Case-Shiller index, but inflation continued to impact real housing returns. Seasonally adjusted, the index was up 0.1% MoM.
- [房屋建筑商指数ETF-SPDR收跌0.54%，成交额1.18亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518cdb9b64bb2a84ed7c285f66ede&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqu0931614.shtml&c=4838210134989434267&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，房屋建筑商指数ETF-SPDR（XHB）收跌0.54%，报95.21美元，成交额1.18亿美元，市值15.61亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 94.74 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 98.19 (-3.5%), 50d 99.92 (-5.2%), 200d 102.59 (-7.6%); 50d below 200d
Momentum: RSI(14) 38.2 | MACD -1.601 vs signal -1.316 (histogram -0.285)
Returns: 1d -0.5% | 5d -0.1% | 1m -7.8% | 3m -1.3%
52-week range: 92.84 - 121.36 (now 6.7% of the way up)
Volatility: ATR(14) 1.89 (2.0% of price) | annualised 20d 22.0%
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
Three-year record: +0.7% a year | beta to the market 1.24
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
Ratings by weight: buy 67.7% | hold 32.3% | sell 0.0% (mean 1.90 on a 1=strong buy to 5=strong sell scale)
Weighted price target: +7.8% above the current prices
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
Share count change: 1 week: +0.3% (3.93M) over 7d | 1 month: +2.6% (38.93M) over 32d | 3 months: +17.9% (232.48M) over 90d
Shares outstanding: 16.15M | fund size: 1.53B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US materials and chemicals (XLB) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the State Street Materials Select Sector SPDR ETF (XLB)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c4bcc14cb5971cdb9f98a7fb9b&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fshould-you-invest-in-the-state-street-materials-select-sector-spdr-etf-xlb%2far-AA2kClce&c=17951608768815406439&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  Designed to provide broad exposure to the Materials - Broad segment of the equity market, the State Street Materials Select Sector SPDR ETF (XLB) is a passively managed exchange traded fund launched ...
- [XLB - State Street Materials Select Sector SPDR ETF Dividend Growth History](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c4bcc14cb5971cdb9f98a7fb9b&url=https%3a%2f%2fseekingalpha.com%2fsymbol%2fXLB%2fdividends%2fdividend-growth&c=2386194145729632190&mkt=en-us)  
  <sub>Seeking Alpha, 31h ago</sub>  
  Scan the QR code to download the mobile app.
- [(XLB) Pivots Trading Plans and Risk Controls](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c4bcc14cb5971cdb9f98a7fb9b&url=https%3a%2f%2fnews.stocktradersdaily.com%2fcanada%2fxlb-pivots-trading-plans-and-risk-controls_20261229_e11dd8&c=3684861294628770155&mkt=en-us)  
  <sub>Stock Traders Daily, 20h ago</sub>  
  Pivot Points for iShares Core Canadian Long Term Bond Index ETF XLB that help investors see where to buy and sell XLB_ ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 49.82 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 49.98 (-0.3%), 50d 51.01 (-2.3%), 200d 51.02 (-2.3%); 50d below 200d
Momentum: RSI(14) 48.0 | MACD -0.408 vs signal -0.524 (histogram 0.116)
Returns: 1d -0.3% | 5d +1.9% | 1m -3.9% | 3m +2.3%
52-week range: 45.35 - 53.90 (now 52.3% of the way up)
Volatility: ATR(14) 0.76 (1.5% of price) | annualised 20d 21.2%
Volume: 0.08x the 20-day average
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
Weighted price target: +12.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 71.92M | fund size: 3.58B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US media and communication (XLC) · Sector or country — no answer, no confidence given

<details><summary><b>News</b> — score n/a</summary>

- [State Street Communication Services Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a14c0f447dacb3a9cb6e4aa4bd&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-communication-services-select-sector-spdr-etf-us81369y8527&c=14034705741925362224&mkt=en-us)  
  <sub>Business Insider, 12h ago</sub>  
  State Street Communication Services Select Sector SPDR ETF price chart Latest quote: 116.02 0.00 (0.00%) No data available Try again later Snapshot Updated Dec 30, 2026 08:34:47 AM ET Historical ...
- [Disney-Heavy ETFs to Watch Amid Q1 Earnings & CEO Change](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a14c0f447dacb3a9cb6e4aa4bd&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fIXP-A%2fpressreleases%2f23662%2fdisney-heavy-etfs-to-watch-amid-q1-earnings-ceo-change%2f&c=7675741868858368740&mkt=en-us)  
  <sub>The Globe and Mail, 19h ago</sub>  
  Detailed price information for Global Telecom Ishares ETF (IXP-A) from The Globe and Mail including charting and trades.
- [Alphabet slips on Gemini hack, cyber stocks rally: Stock market today](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a14c0f447dacb3a9cb6e4aa4bd&url=https%3a%2f%2fwww.msn.com%2fen-us%2fnews%2fother%2falphabet-slips-on-gemini-hack-cyber-stocks-rally-stock-market-today%2far-AA2kyIIo&c=6451574548417572508&mkt=en-us)  
  <sub>Benzinga on MSN, 29h ago</sub>  
  Wall Street edged lower Tuesday after Alphabet Inc. (NASDAQ:GOOGL) disclosed that a hacker copied code from two of its Gemini artificial intelligence models over Christmas — a breach that pushed ...
- [State Street Communication Services Select Sector SPDR ETF (XLC)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a14c0f447dacb3a9cb6e4aa4bd&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLC%2flatest-news%2f&c=11878545278332018129&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Roblox, Liftoff Mobile lead 10 communication services stocks with highest RSI readings](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a14c0f447dacb3a9cb6e4aa4bd&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687449-roblox-liftoff-mobile-lead-10-communication-services-stocks-with-highest-rsi-readings&c=15176939025292008376&mkt=en-us)  
  <sub>Seeking Alpha, 10h ago</sub>  
  Roblox and Liftoff Mobile lead communication services stock RSI rankings at 75, ahead of Verizon at 74; readings above 70 are generally overbought.
- [SPDR通信服务ETF收跌0.84%，成交额5.57亿美元](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518a14c0f447dacb3a9cb6e4aa4bd&url=https%3a%2f%2ffinance.sina.com.cn%2fstock%2fusstock%2fnotice%2f2026-12-30%2fdoc-inkfwcqw1486671.shtml&c=13621343283209916064&mkt=en-us)  
  <sub>新浪财经, 23h ago</sub>  
  12月30日，SPDR通信服务ETF（XLC）收跌0.84%，报116.02美元，成交额5.57亿美元，市值240.28亿美元。 声明：市场有风险，投资需谨慎。本文基于第三方数据库发布，不代表新浪财经观点，任何在本文出现的信息均只作为参考，不构成个人投资建议。如有出入请以实际公告为准。如有疑问，请联系biz@staff.sina.com.cn。

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 115.71 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 112.32 (+3.0%), 50d 108.15 (+7.0%), 200d 111.32 (+3.9%); 50d below 200d
Momentum: RSI(14) 61.4 | MACD 2.428 vs signal 2.007 (histogram 0.422)
Returns: 1d -0.3% | 5d -0.4% | 1m +5.9% | 3m +4.3%
52-week range: 99.90 - 120.08 (now 78.3% of the way up)
Volatility: ATR(14) 1.97 (1.7% of price) | annualised 20d 21.2%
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
Three-year record: +18.4% a year | beta to the market 0.80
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
Weighted price target: +21.3% above the current prices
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
Share count change: 1 week: -5.0% (-1.17B) over 7d | 1 month: -5.5% (-1.29B) over 32d | 3 months: -4.6% (-1.08B) over 90d
Shares outstanding: 192.41M | fund size: 22.26B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US energy companies (XLE) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should you invest in the State Street Energy Select Sector SPDR ETF (XLE)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35185b78904ef8b4bb834f277f5cb4&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fshould-you-invest-in-the-state-street-energy-select-sector-spdr-etf-xle%2far-AA2kBK1A&c=160918140988291408&mkt=en-us)  
  <sub>Zacks Investment Research on MSN, 12h ago</sub>  
  The State Street Energy Select Sector SPDR ETF (XLE) was launched on December 16, 1998, and is a passively managed exchange traded fund designed to offer broad exposure to the Energy - Broad segment ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 62.77 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 61.15 (+2.7%), 50d 63.13 (-0.6%), 200d 60.47 (+3.8%); 50d above 200d
Momentum: RSI(14) 56.1 | MACD -0.091 vs signal -0.593 (histogram 0.501)
Returns: 1d -0.5% | 5d +2.1% | 1m +0.9% | 3m +2.1%
52-week range: 44.71 - 70.02 (now 71.4% of the way up)
Volatility: ATR(14) 1.12 (1.8% of price) | annualised 20d 26.5%
Volume: 0.12x the 20-day average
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
Three-year record: +17.6% a year | beta to the market -0.04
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
Weighted price target: +12.5% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 186.42M | fund size: 11.70B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US banks and finance (XLF) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Weekly ETFs: Eight of 11 sectors record inflows; financial sector leads outflows](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35188c2e98486498e901f8745afc09&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2finvestment%2fweekly-etfs-eight-of-11-sectors-record-inflows-financial-sector-leads-outflows%2far-AA2kxTkI&c=8770144472967536979&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 30h ago</sub>  
  The world's largest exchange-traded fund, SPDR S&P 500 ETF Trust (SPY), saw inflows of $21.37B for the week ended December 25, while its price performance increased by 1.20% during the period. SPDR ...
- [Navigating the Prospects for Bank ETFs as Q2 Earnings Season Kicks Off](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35188c2e98486498e901f8745afc09&url=https%3a%2f%2fwww.theglobeandmail.com%2finvesting%2fmarkets%2fstocks%2fIYF-A%2fpressreleases%2f3148278%2fnavigating-the-prospects-for-bank-etfs-as-q2-earnings-season-kicks-off%2f&c=5619489224579013523&mkt=en-us)  
  <sub>The Globe and Mail, 13h ago</sub>  
  Detailed price information for US Financials Ishares ETF (IYF-A) from The Globe and Mail including charting and trades.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 55.96 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 55.33 (+1.1%), 50d 56.27 (-0.6%), 200d 54.56 (+2.6%); 50d above 200d
Momentum: RSI(14) 53.1 | MACD -0.127 vs signal -0.344 (histogram 0.217)
Returns: 1d -0.0% | 5d +1.3% | 1m -1.6% | 3m +4.8%
52-week range: 47.81 - 59.20 (now 71.5% of the way up)
Volatility: ATR(14) 0.69 (1.2% of price) | annualised 20d 16.8%
Volume: 0.03x the 20-day average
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
Three-year record: +15.8% a year | beta to the market 0.57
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
Weighted price target: +7.8% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 883.44M | fund size: 49.44B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US industry (XLI) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Industrial Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518ac9ddc4fb0afebfdac782ca9f6&url=https%3a%2f%2fwww.wsj.com%2fmarket-data%2fquotes%2fetf%2fMX%2fXMEX%2fXLI&c=2285515538034916727&mkt=en-us)  
  <sub>Wall Street Journal, 23h ago</sub>  
  No news for XLI in the past two years. Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed ...
- [State Street Industrial Select Sector SPDR ETF (XLI)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518ac9ddc4fb0afebfdac782ca9f6&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLI%2fseasonality%2f&c=12205450349785082477&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 169.27 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 166.63 (+1.6%), 50d 166.50 (+1.7%), 200d 172.40 (-1.8%); 50d below 200d
Momentum: RSI(14) 56.3 | MACD 0.712 vs signal 0.046 (histogram 0.666)
Returns: 1d +0.1% | 5d +1.7% | 1m +1.4% | 3m +1.4%
52-week range: 155.12 - 186.51 (now 45.1% of the way up)
Volatility: ATR(14) 2.46 (1.5% of price) | annualised 20d 21.6%
Volume: 0.05x the 20-day average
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
Three-year record: +15.6% a year | beta to the market 0.97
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
Weighted price target: +18.2% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 136.63M | fund size: 23.13B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US technology (XLK) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [The Year-End 'Overbought Tech' List Is Really a Networking and Security Trade](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189d3a2545869594e40335df3d70&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fthe-year-end-overbought-tech-list-is-really-a-networking-and-security-trade-2612%2f&c=4693835652058822034&mkt=en-us)  
  <sub>ainvest, 10h ago</sub>  
  Ten technology stocks closed Tuesday with 14-day RSI above 70, all in cybersecurity, networking, or content delivery, not mega-cap tech.
- [State Street Technology Select Sector SPDR ETF (XLK)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189d3a2545869594e40335df3d70&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLK%2fseasonality%2f&c=7245594228584087693&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [XLK Holds $164.52 Support, Eyes $186.40 Resistance](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189d3a2545869594e40335df3d70&url=https%3a%2f%2fnews.stocktradersdaily.com%2fnews_release%2f98%2fBehavioral_Patterns_of_XLK_and_Institutional_Flows_123026090601_1798639562.html&c=15098525299288215854&mkt=en-us)  
  <sub>Stock Traders Daily, 9h ago</sub>  
  XLK held long-term support at $164.52 on Dec 18 and is moving toward resistance at $186.40. Mixed signals across timeframes. Dec 29 analysis.
- [These 10 technology stocks are trading in overbought territory at year-end](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35189d3a2545869594e40335df3d70&url=https%3a%2f%2fseekingalpha.com%2fnews%2f4687433-these-10-technology-stocks-are-trading-in-overbought-territory-at-year-end&c=4156762747449556799&mkt=en-us)  
  <sub>Seeking Alpha, 11h ago</sub>  
  Technology stocks show year-end overbought momentum, led by A10 Networks at RSI 79 and SentinelOne at 78; all 10 exceed the 70 threshold.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 166.87 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 162.18 (+2.9%), 50d 167.90 (-0.6%), 200d 174.13 (-4.2%); 50d below 200d
Momentum: RSI(14) 53.0 | MACD 0.248 vs signal -1.148 (histogram 1.397)
Returns: 1d +0.3% | 5d +1.3% | 1m +3.1% | 3m -14.8%
52-week range: 127.50 - 202.00 (now 52.8% of the way up)
Volatility: ATR(14) 4.40 (2.6% of price) | annualised 20d 36.5%
Volume: 0.04x the 20-day average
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
Three-year record: +20.9% a year | beta to the market 1.64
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
Weighted price target: +31.7% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 272.06M | fund size: 45.40B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US everyday goods (XLP) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Consumer Staples Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518bb5aef47b99cd9b239bd3e168c&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-consumer-staples-select-sector-spdr-etf-us81369y3080&c=16616874451488262208&mkt=en-us)  
  <sub>Insider, 31h ago</sub>  
  Live State Street Consumer Staples Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 89.05 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 89.65 (-0.7%), 50d 90.00 (-1.1%), 200d 85.37 (+4.3%); 50d above 200d
Momentum: RSI(14) 47.8 | MACD -0.395 vs signal -0.363 (histogram -0.032)
Returns: 1d -0.2% | 5d +1.2% | 1m -2.4% | 3m +10.5%
52-week range: 76.62 - 92.68 (now 77.4% of the way up)
Volatility: ATR(14) 1.18 (1.3% of price) | annualised 20d 14.5%
Volume: 0.03x the 20-day average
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
Three-year record: +10.5% a year | beta to the market 0.35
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
Weighted price target: +7.9% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 210.17M | fund size: 18.72B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US electricity and water (XLU) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [State Street Utilities Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c0ae2c470bb2eae4e26d12e477&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-utilities-select-sector-spdr-etf-us81369y8865&c=2952486274783004614&mkt=en-us)  
  <sub>Insider, 14h ago</sub>  
  Live State Street Utilities Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.
- [Talen Energy leads utilities stocks with the highest RSI readings](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c0ae2c470bb2eae4e26d12e477&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2fgeneral%2ftalen-energy-leads-utilities-stocks-with-the-highest-rsi-readings%2far-AA2kCyrP&c=7453711231754130739&mkt=en-us)  
  <sub>Seeking Alpha on MSN, 9h ago</sub>  
  As 2026 draws to a close, Talen Energy Corporation (TLN) leads the utilities sector in relative strength, with an RSI reading of 72, placing it in overbought territory. Fervo Energy Company (FRVO) ...
- [State Street Utilities Select Sector SPDR Premium Income ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518c0ae2c470bb2eae4e26d12e477&url=https%3a%2f%2fwww.barrons.com%2fmarket-data%2ffunds%2fxlui&c=16712594523643417219&mkt=en-us)  
  <sub>Barron's, 22h ago</sub>  
  Stocks: Real-time U.S. stock quotes reflect trades reported through Nasdaq only; comprehensive quotes and volume reflect trading in all markets and are delayed at least 15 minutes. International stock ...

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 43.56 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 43.26 (+0.7%), 50d 43.27 (+0.7%), 200d 43.95 (-0.9%); 50d below 200d
Momentum: RSI(14) 54.7 | MACD 0.057 vs signal -0.029 (histogram 0.086)
Returns: 1d -0.1% | 5d +1.1% | 1m -0.0% | 3m +10.4%
52-week range: 39.25 - 47.73 (now 50.8% of the way up)
Volatility: ATR(14) 0.52 (1.2% of price) | annualised 20d 16.2%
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
Three-year record: +14.5% a year | beta to the market 0.31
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
Weighted price target: +11.0% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 163.27M | fund size: 7.11B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US health care (XLV) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Should You Invest in the State Street Health Care Select Sector SPDR ETF ETF (XLV)?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351895d4ad43b3a11679ec11900610&url=https%3a%2f%2ffinance.yahoo.com%2fhealthcare%2farticles%2finvest-state-street-health-care-102002369.html&c=12568910824161813854&mkt=en-us)  
  <sub>Yahoo Finance, 12h ago</sub>  
  Launched on December 16, 1998, the State Street Health Care Select Sector SPDR ETF ETF (XLV) is a passively managed exchange traded fund designed to provide a broad exposure to the Healthcare - Broad ...
- [State Street Health Care Select Sector SPDR ETF (XLV)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351895d4ad43b3a11679ec11900610&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fXLV%2fseasonality%2f&c=913410627063503730&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  The above button links to Coinbase. Yahoo Finance is not a broker-dealer or investment adviser and does not offer securities or cryptocurrencies for sale or facilitate trading. Coinbase pays us for ...
- [State Street Health Care Select Sector SPDR ETF](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351895d4ad43b3a11679ec11900610&url=https%3a%2f%2fwww.businessinsider.com%2fmarkets%2fetfs%2fstate-street-health-care-select-sector-spdr-etf-us81369y2090&c=932635043513092811&mkt=en-us)  
  <sub>Insider, 17h ago</sub>  
  Live State Street Health Care Select Sector SPDR ETF price, chart, historical prices and fund holdings from Markets Insider.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 182.70 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 180.76 (+1.1%), 50d 182.35 (+0.2%), 200d 164.18 (+11.3%); 50d above 200d
Momentum: RSI(14) 56.0 | MACD -0.214 vs signal -0.597 (histogram 0.383)
Returns: 1d +0.5% | 5d +2.3% | 1m -0.3% | 3m +8.5%
52-week range: 142.84 - 189.66 (now 85.1% of the way up)
Volatility: ATR(14) 2.53 (1.4% of price) | annualised 20d 14.7%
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
Three-year record: +11.8% a year | beta to the market 0.39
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
Weighted price target: +13.6% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 197.42M | fund size: 36.07B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### US shopping and leisure (XLY) · Sector or country — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [$1 Million In Consumer Fund XLY Fell To $410,000 By 2009. It Healed Before The S&P 500](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3518b7eabb4758b8f314ccc669f1e6&url=https%3a%2f%2ffinance.yahoo.com%2fmarkets%2fstocks%2farticles%2f1-million-consumer-fund-xly-120512066.html&c=10728115798244981761&mkt=en-us)  
  <sub>Yahoo Finance, 11h ago</sub>  
  Say you had $1 million in XLY in June 2007. It holds companies that sell what people choose to buy. Its latest list, updated December 29, has Amazon, Tesla, Home Depot and McDonald's.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 118.59 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 117.35 (+1.1%), 50d 117.52 (+0.9%), 200d 115.61 (+2.6%); 50d above 200d
Momentum: RSI(14) 54.7 | MACD 0.287 vs signal 0.025 (histogram 0.262)
Returns: 1d +0.1% | 5d +0.4% | 1m -1.4% | 3m +9.0%
52-week range: 105.66 - 124.52 (now 68.6% of the way up)
Volatility: ATR(14) 1.75 (1.5% of price) | annualised 20d 16.5%
Volume: 0.06x the 20-day average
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
Three-year record: +10.5% a year | beta to the market 0.97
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
Weighted price target: +12.4% above the current prices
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
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 120.25M | fund size: 14.26B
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
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 10.50 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 10.69 (-1.8%), 50d 11.02 (-4.7%), 200d 10.52 (-0.2%); 50d above 200d
Momentum: RSI(14) 41.1 | MACD -0.120 vs signal -0.120 (histogram -0.000)
Returns: 1d -0.0% | 5d -1.3% | 1m -7.0% | 3m -6.8%
52-week range: 9.02 - 12.47 (now 42.8% of the way up)
Volatility: ATR(14) 0.17 (1.6% of price) | annualised 20d 18.2%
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
Cost of holding this fund instead of sugar itself: -6.4% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -6.8%, commodity -2.6%, gap -4.2% | 6 months: fund +6.6%, commodity +14.5%, gap -8.0% | 12 months: fund +6.1%, commodity +12.5%, gap -6.4%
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
Share count change: 1 week: +2.6% (996.39K) over 7d | 1 month: -29.8% (-16.70M) over 32d | 3 months: -27.8% (-15.08M) over 90d
Shares outstanding: 3.74M | fund size: 39.26M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 0 headline(s), none naming CANE)

### Corn (CORN) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

_No news found for this one today._

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 16.99 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 17.03 (-0.2%), 50d 17.20 (-1.2%), 200d 18.07 (-6.0%); 50d below 200d
Momentum: RSI(14) 47.7 | MACD -0.111 vs signal -0.138 (histogram 0.027)
Returns: 1d +0.2% | 5d +0.2% | 1m -1.6% | 3m -10.8%
52-week range: 16.47 - 20.29 (now 13.6% of the way up)
Volatility: ATR(14) 0.22 (1.3% of price) | annualised 20d 15.3%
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
Cost of holding this fund instead of corn itself: -5.2% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -10.8%, commodity -11.2%, gap +0.4% | 6 months: fund +0.2%, commodity +5.6%, gap -5.4% | 12 months: fund -4.7%, commodity +0.6%, gap -5.2%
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
Share count change: 1 week: +0.1% (117.66K) over 7d | 1 month: +29.6% (31.21M) over 32d | 3 months: -4.4% (-6.35M) over 90d
Shares outstanding: 8.05M | fund size: 136.82M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 4 headline(s), none naming CORN)

### Copper (CPER) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Trump's Shield of the Americas Can't Fix Copper's Real Shortage](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b3519484739449c9693214b627340a8&url=https%3a%2f%2fwww.ainvest.com%2fnews%2ftrumps-shield-of-the-americas-can-not-fix-coppers-real-shortage-2612%2f&c=5208454228256150028&mkt=en-us)  
  <sub>ainvest, 19h ago</sub>  
  Trump's Shield of the Americas cannot fix copper's real shortage, which is in concentrate, not refined metal, the article argues.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 32.83 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 32.70 (+0.4%), 50d 35.19 (-6.7%), 200d 37.52 (-12.5%); 50d below 200d
Momentum: RSI(14) 45.1 | MACD -0.657 vs signal -0.881 (histogram 0.224)
Returns: 1d +1.6% | 5d +0.9% | 1m -0.5% | 3m -17.5%
52-week range: 31.47 - 41.43 (now 13.7% of the way up)
Volatility: ATR(14) 0.60 (1.8% of price) | annualised 20d 24.0%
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

```text
Cost of holding this fund instead of copper itself: -4.5% a year -- a steady drag
Measured: 3 months: fund -17.5%, commodity -15.8%, gap -1.6% | 6 months: fund -11.8%, commodity -9.8%, gap -1.9% | 12 months: fund -3.9%, commodity +0.6%, gap -4.5%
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
Share count change: 1 week: +0.4% (2.07M) over 7d | 1 month: -27.5% (-186.09M) over 32d | 3 months: -20.6% (-127.24M) over 90d
Shares outstanding: 14.97M | fund size: 491.55M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Gold (GLD) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Gold price today, Wednesday, December 30, 2026: Gold prices dip below $3,600 on strong dollar, Fed expectations](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2ffinance.yahoo.com%2fpersonal-finance%2finvesting%2farticle%2fgold-price-today-wednesday-december-30-2026-gold-prices-dip-below-3600-on-strong-dollar-fed-expectations-144026133.html&c=16644241207415159562&mkt=en-us)  
  <sub>Yahoo Finance, 8h ago</sub>  
  Gold (GC=F) February futures opened at $3,558.70 per troy ounce on Wednesday, December 30, 2026, down 1.4% from the previous day for the second day in a row. Gold prices are edging even lower this ...
- [5 Reasons to Buy Gold, Silver and Copper in 2027, Plus 6 Top Metal Funds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2fweissratings.com%2fen%2fweiss-ratings-daily%2f5-reasons-to-buy-gold-silver-and-copper-in-2027-plus-6-top-metal-funds&c=12006016592171091622&mkt=en-us)  
  <sub>weissratings, 19h ago</sub>  
  If economic growth cools in 2027 or inflation eases enough for the Fed to pivot, even a modest dip in 10-year Treasury yields could quickly light a fire under gold and silver. Ballooning sovereign ...
- [Gold faces worst year since 2013 — Mohamed El-Erian calls it 'attractive' as history hints at a 2027 comeback](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2fwww.msn.com%2fen-us%2fmoney%2feconomy%2fgold-faces-worst-year-since-2013-mohamed-el-erian-calls-it-attractive-as-history-hints-at-a-2027-comeback%2far-AA2kA7o7&c=10543487242606661667&mkt=en-us)  
  <sub>Stocktwits on MSN, 21h ago</sub>  
  Geopolitical pressures, Fed rate hikes, a stronger dollar and soaring Treasury yields have weighed on the yellow metal. ・However, Allianz Chief Economic Adviser Mohamed El-Erian sees longer-term ...
- [Wall Street's Gold Comeback Bet Hinges on One Big Risk](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2fuk.finance.yahoo.com%2fnews%2fwall-streets-gold-comeback-bet-214251430.html&c=18028600600510870474&mkt=en-us)  
  <sub>Yahoo Finance UK, 30h ago</sub>  
  Essentially, the very technology trade that has dominated Wall Street in recent years could become an unexpected tailwind for bullion if it starts unraveling. However, the Federal Reserve remains a ...
- [Gold Fell a Third From Its Record While Central Banks Kept Buying](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fgold-fell-a-third-from-its-record-while-central-banks-kept-buying-2612%2f&c=1617598220829730937&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  Spot gold fell about 17% in 2026 to near $3,590/oz, 36% below January's record $5,594.82, its worst year since 2013.
- [Gold Faces $5 Billion Rebalancing Wave in January as Rate Risks Loom](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2ffinance.biggo.com%2fnews%2fea8bea18-fbb1-4c84-b769-d52133f50c8e&c=470126388826728996&mkt=en-us)  
  <sub>finance.biggo, 21h ago</sub>  
  Gold could attract up to $5 billion in buying during the January 8-14 index rebalancing window as commodity funds restore allocations, according ...
- [What 675 Tonnes of Central-Bank Buying Couldn't Do for Gold](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194260e64b90856ad2dd11087578&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fwhat-675-tonnes-of-central-bank-buying-could-not-do-for-gold-2612%2f&c=6653030759207056191&mkt=en-us)  
  <sub>ainvest, 29h ago</sub>  
  Gold's 2026 "deficit" was a 17.7% price decline, not a metal shortage or Cuba-strike effect, despite 675 tonnes of central-bank buying in nine months.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 324.78 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 336.66 (-3.5%), 50d 348.34 (-6.8%), 200d 388.53 (-16.4%); 50d below 200d
Momentum: RSI(14) 37.5 | MACD -5.893 vs signal -5.506 (histogram -0.387)
Returns: 1d +0.2% | 5d -1.5% | 1m -2.2% | 3m -14.7%
52-week range: 322.87 - 495.90 (now 1.1% of the way up)
Volatility: ATR(14) 5.86 (1.8% of price) | annualised 20d 24.5%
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
Cost of holding this fund instead of gold itself: -0.4% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -14.7%, commodity -15.1%, gap +0.4% | 6 months: fund -12.4%, commodity -12.9%, gap +0.6% | 12 months: fund -18.5%, commodity -18.2%, gap -0.4%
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
Share count change: 1 week: +0.0% (0.00) over 7d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 90d
Shares outstanding: 260.30M | fund size: 84.54B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Silver (SLV) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [5 Reasons to Buy Gold, Silver and Copper in 2027, Plus 6 Top Metal Funds](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194535f3438fb0408e4e8271dea4&url=https%3a%2f%2fweissratings.com%2fen%2fweiss-ratings-daily%2f5-reasons-to-buy-gold-silver-and-copper-in-2027-plus-6-top-metal-funds&c=12006016592171091622&mkt=en-us)  
  <sub>weissratings, 19h ago</sub>  
  If economic growth cools in 2027 or inflation eases enough for the Fed to pivot, even a modest dip in 10-year Treasury yields could quickly light a fire under gold and silver. Ballooning sovereign ...
- [Why Is iShares Silver Trust (NYSEARCA:SLV) Tied to the Price of Silver?](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194535f3438fb0408e4e8271dea4&url=https%3a%2f%2fkalkine.com.au%2fnews%2fmutual-funds-etfs%2fwhy-is-ishares-silver-trust-nysearcaslv-tied-to-the-price-of-silver&c=1707330700232444241&mkt=en-us)  
  <sub>kalkine, 15h ago</sub>  
  iShares Silver Trust (NYSEARCA:SLV) seeks to track the price of silver bullion, allowing Market Participants to gain exposure without buying bars or coins. On 29 December 2026 its NAV was US$38.22, ...
- [Silver’s Historic Unwind May Be Far From Over](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35194535f3438fb0408e4e8271dea4&url=https%3a%2f%2fseekingalpha.com%2finstablog%2f26750043-mott-capital-management%2f6377047-silver-s-historic-unwind-may-be-far-from-over&c=8860658788442731482&mkt=en-us)  
  <sub>Seeking Alpha, 26h ago</sub>  
  Remember, silver’s rally was supposedly signaling the end of fiat currencies. So much for that. This report contains independent commentary to be used for informational and educational purposes only.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 37.16 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 39.10 (-5.0%), 50d 42.35 (-12.3%), 200d 56.32 (-34.0%); 50d below 200d
Momentum: RSI(14) 38.4 | MACD -1.418 vs signal -1.526 (histogram 0.108)
Returns: 1d +0.2% | 5d -0.7% | 1m -4.2% | 3m -31.8%
52-week range: 36.84 - 105.60 (now 0.5% of the way up)
Volatility: ATR(14) 1.29 (3.5% of price) | annualised 20d 44.0%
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
Cost of holding this fund instead of silver itself: -2.9% a year -- a steady drag
Measured: 3 months: fund -31.8%, commodity -31.2%, gap -0.6% | 6 months: fund -30.6%, commodity -31.2%, gap +0.5% | 12 months: fund -43.7%, commodity -40.8%, gap -2.9%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 341.45M | fund size: 12.69B
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Soybeans (SOYB) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [Soybeans Rise on the Last of China's 25-Million-Tonne Quota](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b351997b0c34aa79d2dc99837d0dbae&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fsoybeans-rise-on-the-last-of-chinas-25-million-tonne-quota-2612%2f&c=2647719298328186392&mkt=en-us)  
  <sub>ainvest, 16h ago</sub>  
  January 2027 soybean futures rose 9 cents to $12.65¾ a bushel after Reuters reported China bought over 700,000 tonnes of U.S.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 26.43 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 26.45 (-0.1%), 50d 26.17 (+1.0%), 200d 25.70 (+2.8%); 50d above 200d
Momentum: RSI(14) 50.5 | MACD 0.105 vs signal 0.106 (histogram -0.001)
Returns: 1d -0.1% | 5d -0.5% | 1m +0.3% | 3m -3.9%
52-week range: 21.71 - 28.14 (now 73.4% of the way up)
Volatility: ATR(14) 0.30 (1.1% of price) | annualised 20d 17.1%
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
Cost of holding this fund instead of soybeans itself: -1.0% a year -- close to nothing, as a physically backed fund should be
Measured: 3 months: fund -3.9%, commodity -2.5%, gap -1.5% | 6 months: fund +7.8%, commodity +12.0%, gap -4.2% | 12 months: fund +19.2%, commodity +20.2%, gap -1.0%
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
Share count change: 1 week: +0.2% (60.10K) over 7d | 1 month: -5.2% (-2.07M) over 32d | 3 months: -15.6% (-6.99M) over 90d
Shares outstanding: 1.43M | fund size: 37.75M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

### Natural gas (UNG) · Commodity — no answer, no confidence given

**This one did not finish:** https://api.deepinfra.com/v1/openai/chat/completions returned HTTP 402: {"error":{"message":"You need positive balance to do inference. Please add balance manually or setup top-up","type":"invalid_request_error","param":null,"code":null}} (gave up after 1 attempt(s))

<details><summary><b>News</b> — score n/a</summary>

- [UNG Plunged 12% in One Day - Here’s the Hidden Danger in Leveraged Natural Gas ETFs Like BOIL](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35198b4995446c9a5a58a07e8a9357&url=https%3a%2f%2ffinancebuzz.com%2fnews%2fung-boil-natural-gas-etfs&c=8029334332849278598&mkt=en-us)  
  <sub>FinanceBuzz, 12h ago</sub>  
  Natural gas prices fell sharply on a warm forecast. Here's how UNG and the leveraged BOIL fund work, and why their losses can grow faster than you might expect.
- [Natural Gas Up or Down in 15 Minutes? The Tape Says Coin Flip](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35198b4995446c9a5a58a07e8a9357&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-up-or-down-in-15-minutes-the-tape-says-coin-flip-2612%2f&c=577764873026524750&mkt=en-us)  
  <sub>ainvest, 9h ago</sub>  
  The article argues 15-minute natural gas moves are a coin flip, with 124 up and 116 down across 248 bars. It says the Dec.
- [United States Natural Gas Fund, LP (UNG)](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35198b4995446c9a5a58a07e8a9357&url=https%3a%2f%2ffinance.yahoo.com%2fquote%2fUNG%2fseasonality%2f&c=14656683815309697402&mkt=en-us)  
  <sub>Yahoo Finance, 26h ago</sub>  
  This price reflects trading activity during the overnight session on the Blue Ocean ATS, available 8 PM to 4 AM ET, Sunday through Thursday, when regular markets are closed. The above button links to ...
- [Natural Gas in 15 Minutes Is a Coin Flip. The Storage Surplus Is Where the Information Is](http://www.bing.com/news/apiclick.aspx?ref=FexRss&aid=&tid=6b35198b4995446c9a5a58a07e8a9357&url=https%3a%2f%2fwww.ainvest.com%2fnews%2fnatural-gas-in-15-minutes-is-a-coin-flip-the-storage-surplus-is-where-the-information-is-2612%2f&c=16779215813509234044&mkt=en-us)  
  <sub>ainvest, 12h ago</sub>  
  Kalshi's 15-minute natural gas contracts settled "up" in 49% of the last 96 windows, reflecting a near coin-flip market.

</details>

<details><summary><b>Interest rates, the dollar and market nerves</b> — score n/a</summary>

```text
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 8.95 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 10.21 (-12.3%), 50d 9.99 (-10.4%), 200d 10.67 (-16.0%); 50d below 200d
Momentum: RSI(14) 35.1 | MACD -0.217 vs signal -0.019 (histogram -0.198)
Returns: 1d -1.2% | 5d -13.1% | 1m -5.9% | 3m -13.6%
52-week range: 8.95 - 16.90 (now 0.0% of the way up)
Volatility: ATR(14) 0.43 (4.8% of price) | annualised 20d 64.6%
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
Cost of holding this fund instead of natural gas itself: 9.6% a year -- the roll has been paying this fund
Measured: 3 months: fund -13.6%, commodity -8.6%, gap -5.1% | 6 months: fund -22.3%, commodity -14.1%, gap -8.2% | 12 months: fund -31.4%, commodity -41.0%, gap +9.6%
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 12.08M | fund size: 108.22M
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
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 129.86 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 135.69 (-4.3%), 50d 143.92 (-9.8%), 200d 135.25 (-4.0%); 50d above 200d
Momentum: RSI(14) 39.6 | MACD -2.152 vs signal -2.304 (histogram 0.152)
Returns: 1d -2.5% | 5d -8.9% | 1m -5.5% | 3m -10.8%
52-week range: 67.79 - 169.53 (now 61.0% of the way up)
Volatility: ATR(14) 3.92 (3.0% of price) | annualised 20d 38.3%
Volume: 0.31x the 20-day average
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
Direction: flat (1 month)
Share count change: 1 week: +0.0% (0.00) over 11d | 1 month: +0.0% (0.00) over 32d | 3 months: +0.0% (0.00) over 91d
Shares outstanding: 119.10M | fund size: 15.47B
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
US Treasury yields: 3-month 4.32% (-0.01 on the week) | 5-year 4.90% (+0.05 on the week) | 10-year 5.08% (+0.07 on the week) | 30-year 5.48% (+0.07 on the week)
Yield curve, 10-year minus 3-month: +0.76 points -- upward sloping (normal)
US dollar index: 106.86 (+0.75 on the week)
Volatility (VIX): 15.63 (-1.7 on the week) -- elevated
Latest US data: inflation 3.7% (2026-11-01) | unemployment 4.0% (2026-11-01) | jobless claims 181k (2026-12-19)
Policy and expectations: Fed target 4.25% | market expects 2.2% inflation over 10 years
Rate path: 2-year Treasury 4.85% vs Fed target 4.00-4.25% -- the bond market prices about 3 quarter-point hikes over the next two years (a rough read: the 2-year also carries a term premium)
```

</details>

<details><summary><b>Price and chart</b> — score n/a</summary>

```text
Last close 20.11 (bar of 2026-12-30), from 502 daily bars
Trend: vs 20d SMA 20.48 (-1.8%), 50d 21.37 (-5.9%), 200d 23.46 (-14.3%); 50d below 200d
Momentum: RSI(14) 39.0 | MACD -0.446 vs signal -0.485 (histogram 0.039)
Returns: 1d +0.2% | 5d -0.0% | 1m -6.0% | 3m -18.2%
52-week range: 19.74 - 28.00 (now 4.5% of the way up)
Volatility: ATR(14) 0.34 (1.7% of price) | annualised 20d 18.4%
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
Cost of holding this fund instead of wheat itself: -7.7% a year -- heavy: rolling contracts costs this fund real money
Measured: 3 months: fund -18.2%, commodity -18.6%, gap +0.5% | 6 months: fund -10.2%, commodity -7.1%, gap -3.1% | 12 months: fund -0.4%, commodity +7.2%, gap -7.7%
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
Share count change: 1 week: +1.5% (3.15M) over 7d | 1 month: -2.9% (-6.34M) over 32d | 3 months: -26.4% (-77.10M) over 90d
Shares outstanding: 10.67M | fund size: 214.54M
Creations and redemptions are settled money, not an opinion -- but they follow demand for the exposure, so read them as conviction rather than as a forecast of price.
```

</details>

**Data that was missing** (counted as 0.00, never guessed):
- news unavailable: Bright Data HTTP 401: Invalid credentials (Bing's feed, direct: 5 headline(s), none naming WEAT)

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

